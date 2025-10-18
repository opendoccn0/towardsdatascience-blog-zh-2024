# Seamless：深入解析 Meta 的新开源翻译模型套件

> 原文：[`towardsdatascience.com/seamless-in-depth-walkthrough-of-metas-new-open-source-suite-of-translation-models-b3f22fd2834b`](https://towardsdatascience.com/seamless-in-depth-walkthrough-of-metas-new-open-source-suite-of-translation-models-b3f22fd2834b)

*本文与 Rafael Guedes 共同撰写。*

## 简介

一个组织的增长并不局限于其国家边界。有些组织只在外部市场销售或运营。这种全球化带来了几个挑战，其中之一是如何处理不同的语言，并使从产品标签到促销材料的变化成本更低。最近的人工智能发展非常方便，因为它们不仅允许快速且成本低廉的文本翻译，还包括音频材料的翻译。

将人工智能融入日常活动的组织总是比竞争对手领先一步，尤其是在为新市场准备好产品周围的所有组件时。时机与产品质量或服务质量一样重要；因此，能够成为第一个到达的人至关重要，而像语音到语音和文本到文本翻译这样的技术将帮助您缩短进入新市场所需的时间。

在本文中，我们探讨了 Seamless，这是由 Meta 开发的三模型家族，旨在解锁跨多语言通信。我们详细解释了每个模型的架构以及它们的工作原理。最后，我们通过 Python 使用 HuggingFace 🤗进行实际实现，并展示如何克服它们的一些局限性。

![图 1：Seamless，一个能理解超过 100 种语言的模型家族（作者与 DALL-E 共同创作）](img/83b09a0cad85b792d1c063ada59e85a1.png)

图 1：Seamless，一个能理解超过 100 种语言的模型家族（作者与 DALL-E 共同创作）

如往常一样，代码可在我们的[GitHub](https://github.com/zaai-ai/lab)上找到。

## Seamless：一个解锁跨语言通信的模型家族

Seamless [1] 是第一个试图消除语言障碍并实时解锁跨语言表达的系统。它由多个 Seamless 家族模型组成，例如 SeamlessM4T v2 [1]、SeamlessExpressive [1] 和 SeamlessStreaming [1]，这些模型允许在 101 种输入语言和 36 种输出语言之间进行语音到语音和文本到文本翻译。每个模型将在以下章节中详细解释。

## SeamlessM4T v2：Seamless 家族的基础模型

SeamlessM4T [2] 是一个**大规模**多语言和多模态**机器翻译**模型，支持语音到语音（S2ST）、语音到文本（S2TT）、文本到语音（T2ST）、文本到文本翻译（T2TT）和自动语音识别（ASR）。

其架构由以下部分组成：

**1.** **w2v-BERT 2.0[3]**是由 Google 创建的语音编码器模型，它学习如何通过嵌入表示语音。

架构如下：

1.  **语音编码器**由两个 2D 卷积层组成，从给定的原始声学输入中提取潜在的语音表示。然后，这个潜在表示被随机掩码并通过一个线性投影层传递，以产生由**对比模块（CM**）和**掩码预测模块（MPM**）使用的上下文向量。同时，它经过量化过程，生成量化向量和它们的 token ID，这些将成为 CM 和 MPM 的目标。

1.  **对比模块**学习如何从一组*K*干扰项中识别给定上下文的量化向量，即一组量化向量，其中只有一个是由给定上下文向量生成的真实量化向量。通过最小化这个对比损失，语音编码器可以提高产生的嵌入质量。

1.  **掩码预测模块**是模型的另一个可学习部分。基于上下文向量，它学习如何预测掩码 token ID，从而有助于提高产生的语音嵌入的质量。

w2v-BERT 被训练同时解决两个自监督任务。要最小化的最终训练损失由对比损失和掩码预测损失的加权和定义。

![图 2：使用 w2v-BERT 训练语音编码器（作者提供）](img/8c08eafe29d7d9f45e65940c466b7c02.png)

图 2：使用 w2v-BERT 训练语音编码器（作者提供）

w2v-BERT 的 Feature Encoder 在 SeamlessM4T 中随后被用来创建语音嵌入，这些嵌入被输入到解码器中以生成翻译。然而，预训练文本解码器期望接收的输入与预训练语音编码器可以产生的输入之间存在差距。为了弥合语音和文本之间的模态差距以改善翻译，作者使用了一个长度适配器[4]，一个基于 Transformer 的模块，来适配语音表示以适应文本，这会缩短语音序列并产生用于语音到文本翻译的特征，通过建模语音序列的全局和局部依赖关系。其架构包括一个语音编码器，后面跟着长度适配器和文本解码器，目标是使生成的文本与实际文本之间的差异最小化。

![图 3：长度适配器训练过程（作者提供）](img/3c9d3bf51dbd8a5caf0194055e0fa9ea.png)

图 3：长度适配器训练过程（作者提供）

**2.** **NLLB 编码器[5]**是一个基于编码器-解码器 Transformer 架构的序列到序列多语言机器翻译模型的编码器，它给定一个文本序列和源语言，产生一个嵌入序列。

![图 4：NLLB 编码器（作者提供）](img/d18f1ee93bd0db5fa00f66d348c82bd7.png)

图 4：NLLB 编码器（作者提供）

**3.** **NLLB 解码器 [5]** 是与同一模型相同的解码器，它接受 NLLB 编码器生成的嵌入和目标语言，生成翻译文本。对于 SeamlessM4T 的具体情况，NLLB 解码器还可以接收由 w2v-BERT 生成的语音嵌入，如图 5 所示。

![图 5：NLLB 解码器可以接收来自 w2v-BERT 或 NLLB 编码器的嵌入并将其翻译成目标语言（图片由作者提供）](img/b742268ac194a5b671add0028897fe40.png)

图 5：NLLB 解码器可以接收来自 w2v-BERT 或 NLLB 编码器的嵌入并将其翻译成目标语言（图片由作者提供）

**4.** **文本到单元 (T2U) [6]** 是一个多语言编码器-解码器 Transformer 模型，经过训练可以将文本转换为离散声学单元，这些单元可以被单元声码器模型消费以生成目标语言中的最终语音。

SeamlessM4T v1 和 v2 之间的区别在于这个模型。作者试图解决当离散声学单元和文本标记之间存在长度不匹配时出现的幻觉和输出截断问题。为此，他们实现了一个非自回归的 T2U 解码器来执行字符到单元的对齐，并基于输出长度进行解耦生成，这不仅解决了问题，还通过 3 倍提高了推理时间，实现了实时翻译。

T2U 编码器接收 NLLB 文本解码器的输出并将其编码为子词长度的嵌入。问题是这种嵌入表示不包含解码到离散声学单元所需的所有必要的声学细节。因此，作者将表示上采样到字符长度，然后到单元长度。在子词到字符上采样之后，编码器模型接收字符长度的序列并预测每个声学单元的持续时间，以便与 T2U 解码器一起使用单元长度嵌入来生成最终的离散声学单元。

![图 6：文本到单元，从文本到离散声学单元（图片由作者提供）](img/10e9efb843c6f8bd8d52de62aa430d44.png)

图 6：文本到单元，从文本到离散声学单元（图片由作者提供）

**5.** **HiFi-GAN [7]**，正如其名所示，是一个具有生成器和判别器的生成对抗网络，包含两个模块。

生成器是一个卷积神经网络，它以离散的声音信息单元作为输入。一旦它接收这些声音单元，它就会执行一系列称为转置卷积的操作。这些方法允许它增加输入数据的大小，这个过程称为上采样。这种上采样的目的是确保生成器产生的最终输出与原始音频信号的详细时间结构相匹配，通常称为时间分辨率。这确保了生成的音频与自然声波的复杂性和细微差别非常接近。

HiFi-GAN 有两个损失函数：一个是通过更新样本质量以被分类为真实来欺骗判别器，另一个是 Mel 频谱波形生成的波形与真实波形之间的距离。

多周期判别器用于评估周期性信号，多尺度判别器用于评估生成器产生的音频的连续模式和长期依赖性。

![图 7：SeamlessM4T 中 HiFi-GAN 的训练过程，除了声学单元外，模型还接收目标语言（作者图片）](img/958031fd6684ed7a11e3c3c20b8e0c88.png)

图 7：SeamlessM4T 中 HiFi-GAN 的训练过程，除了声学单元外，模型还接收目标语言（作者图片）

这 5 个组件如图 8 所示连接在一起。该模型可以通过 w2v-BERT 或 NLLB 编码器接收音频或转换为语音嵌入的文字。NLLB 解码器接收这些语音或文字嵌入。它将原始输入翻译成目标语言的文字，实现了语音到文字和文字到文字的翻译，正如所承诺的那样。至于语音到语音和文字到语音的翻译，翻译后的文字被发送到 T2U，经过**PRETSSEL**编码，预测并调整每个单元的时长，然后解码 HiFi-GAN 的输入声学单元以生成最终的音频。

![图 8：SeamlessM4T v2 架构（作者图片）](img/14038dabbe58e106616a5b023aa1481c.png)

图 8：SeamlessM4T v2 架构（作者图片）

## SeamlessExpressive

SeamlessExpressive 的创建是为了模拟韵律，因为其在人类交流中的重要性。人们说话的方式可以改变相同句子的含义；例如，语音的响度和持续时间被人类用来在不同情况下表达自己。

SeamlessExpressive 的基础模型是 SeamlessM4T v2，以实现高质量的翻译。然而，它对原始模型进行了两项修改。T2U 模型增加了一个**表达性编码器**，以节奏、说话速度和停顿来引导声学单元的生成。HiFi-GAN 语音合成器在通过**PRETSSEL**后接收 T2U 的输出。**PRETSSEL**是一个受源语音条件限制的表达性单元到语音生成器，用于将音调、情感表达和语音风格转移到波形生成。SeamlessExpressive 仅在 6 种语言（英语、法语、西班牙语、德语、普通话和意大利语）中可用。

**Prosody T2U**中的表达性编码器接收源语言的原始语音作为输入****，并将其编码成一个包含高级副语言表示的 512 维嵌入向量。这个表达性嵌入向量被连接到子词长度嵌入之前，如图 9 所示。

![图 9：SeamlessM4T v2 的 T2U 与 SeamlessExpressive 的韵律 T2U 之间的差异（图片由作者提供）](img/949a3abfaf50402ea5f539edcfcc9b5d.png)

图 9：SeamlessM4T v2 的 T2U 与 SeamlessExpressive 的韵律 T2U 之间的差异（图片由作者提供）

**PRETSSEL** 根据 Prosody T2U 的输出和表达性嵌入向量生成要输入 HiFi-GAN 的离散声学单元。这两个输入由一个无文本声学模型处理，该模型是一个具有四个组件的非自回归 Transformer 模型。**内容编码器** 从 Prosody T2U 输出中提取高级上下文表示。**局部韵律编码器** 使用表达性嵌入向量预测局部韵律特征和能量轮廓，并将它们添加到上下文编码器输出中。

之后，采用 **高斯上采样器** 将单元级别上采样到帧级别，使用单元持续时间。最后，**梅尔解码器** 从上采样序列生成梅尔滤波器组特征。梅尔滤波器组是一种信号处理概念，尤其在语音和音频处理中应用广泛。它由模拟人类耳朵基于梅尔音阶（一种反映听众感知音高差异的感知音高尺度）的声响应的滤波器组成。这种方法比线性频带更好地匹配人类听觉，因此在声音特征提取方面非常有效。随后，PostNet 处理这些生成的特征，通过补偿解码器无法捕捉的残留信号，预测更自然的梅尔滤波器组。

![图 10：PRETSSEL 架构和 SeamlessExpressive 架构的全貌（图片由作者制作）](img/4198c6fc7e7c497861aeeb761ec0cbf7.png)

图 10：PRETSSEL 架构和 SeamlessExpressive 架构的全貌（图片由作者制作）

## SeamlessStreaming

SeamlessStreaming 在 SeamlessM4T v2 的基础上增加了实时语音到语音和语音到文本翻译功能。它保留了 SeamlessM4T v2 的核心架构，但对文本解码器组件进行了重大更新：引入了高效的单调多头注意力（EMMA）。EMMA 结合了 Transformer 模型的先进处理能力，同时关注保持翻译的序列完整性。

作者采用 **EMMA** 作为他们的 **同时策略**，负责决定是否预测下一个标记或暂停预测以获取更多上下文。换句话说，它是一个逐步概率函数，给定部分输入和部分输出，预测生成下一个工作预测或暂停以接收更多上下文的概率。

![图 11：使用 EMMA 作为文本解码器中的同时策略的 SeamlessStreaming 架构，文本解码器仅接收语音嵌入（图片由作者提供）](img/5b99cba6c5319dc31b61289e0cd7ce9b.png)

图 11：SeamlessStreaming 架构，其中 EMMA 在文本解码器中用作同时策略，而文本解码器只接收语音嵌入（图片由作者提供）

## Seamless S2ST：自动翻译您的视频广告

在本节中，我们将实现 SeamlessM4T v2 用于语音到语音翻译。我们录制了一段关于[ZAAI](https://zaai.ai/)（我们的 AI 咨询公司）的英文视频，并希望将其翻译成葡萄牙语。

> [**ZAAI：用 AI 塑造商业的未来**](https://youtube.com/shorts/0M0fqKhovwA)

我们首先导入库并设置`DEVICE`为 cuda，如果可用：

```py
from IPython.display import Audio
from moviepy.video.io.ffmpeg_tools import ffmpeg_extract_subclip
import utils
from transformers import AutoProcessor, pipeline, SeamlessM4Tv2Model 
import torchaudio
import torch
import numpy as np
import scipy
DEVICE = "cuda:0" if torch.cuda.is_available() else "cpu"
```

之后，我们从 HuggingFace 🤗 (HF) 加载 SeamlessM4T v2 模型及其数据处理器："`facebook/seamless-m4t-v2-large`:"

```py
processor = AutoProcessor.from_pretrained("facebook/seamless-m4t-v2-large")
model = SeamlessM4Tv2Model.from_pretrained("facebook/seamless-m4t-v2-large").to(DEVICE)
```

理想情况下，我们会加载视频的音频，将其采样率转换为 16 kHz 以匹配训练数据的采样率，然后通过 2 行代码执行 S2ST。

问题在于模型没有准备好接收长输入音频，正如您在我们的示例中看到的，它将 30 秒的音频转换成了 11 秒的翻译音频，其中时间减少并不是由于缺少语音。

```py
# convert video to wav
utils.convert_to_wav("data/ZAAI_intro.mp4")
# load audio
audio, orig_freq = torchaudio.load("data/ZAAI_intro.wav")
# convert into 16 kHz waveform array to match the training data
audio = torchaudio.functional.resample(audio, orig_freq=orig_freq, new_freq=16_000)
# encode the speech into a speech embedding
audio_inputs = processor(audios=audio, sampling_rate=16000, return_tensors="pt").to(DEVICE)
# translate the audio from english to portuguese and generate a new waveform array
audio_array_from_audio = model.generate(**audio_inputs, tgt_lang="por", speaker_id=2)[0].cpu().numpy().squeeze()
```

为了克服这个问题，我们决定创建 10 秒的块，应用 S2ST，并在最后将所有 NumPy 数组连接起来。虽然结果好多了，但还不是完美的，如下所示。问题是我们在创建块时没有考虑音频是否在句子中间，这可能会降低最终结果。理想情况下，我们会根据语音停顿来创建块。

```py
final_array = []

for i in range(0, 30, 10):
    # cut the video in chunks of 5 seconds and convert the audio into wav format
    # the division of the video in chunks is due to a model limitation that cannot handle long audio inputs
    ffmpeg_extract_subclip("data/ZAAI_intro.mp4", 0 + i, 10 + i, targetname="data/chunk.mp4")
    utils.convert_to_wav("data/chunk.mp4")
    # load audio
    audio, orig_freq = torchaudio.load("data/chunk.wav")
    # convert into 16 kHz waveform array to match the training data
    audio = torchaudio.functional.resample(audio, orig_freq=orig_freq, new_freq=16_000)
    # encode the speech into a speech embedding
    audio_inputs = processor(
        audios=audio,
        sampling_rate=16000,
        return_tensors="pt",
    ).to(DEVICE)
    # translate the audio from english to portuguese and generate a new waveform array
    audio_array_from_audio = (
        model.generate(**audio_inputs, tgt_lang="por", speaker_id=2)[0]
        .cpu()
        .numpy()
        .squeeze()
    )
    # append the different chunks
    final_array.append(audio_array_from_audio)
    torch.cuda.empty_cache()
```

## Seamless4MT v2 和 Whisper 用于 S2ST

Seamless4MT v2 对于 S2ST 还不是完美的。因此，我们决定通过使用 T2ST 来改进结果。我们使用了 Whisper，一个多语言音频转录模型，将音频转换为文本（如果您想了解更多关于 Whisper 的细节，您可以查看我们的[文章](https://medium.com/towards-data-science/revolutionizing-language-barriers-mastering-multilingual-audio-transcription-and-semantic-search-5540f038778d))。然后，我们使用 Seamless4MT v2 将英文转录翻译成葡萄牙语并生成最终的语音。

我们从 HF 的`open/whisper-medium`加载 Whisper 管道，并将`chunk_length_s`设置为 30 秒。这很重要，因为 Whisper 是使用 30 秒的块进行训练的，所以如果你有一个更大的音频文件并且不调整这个参数，你的转录将被截断。

```py
pipe = pipeline(
  "automatic-speech-recognition",
  model="openai/whisper-medium",
  chunk_length_s=30,
  device=DEVICE,
)
```

Whisper 可以自动将转录从英语翻译成葡萄牙语，但由于我们希望 SeamlessM4T v2 执行翻译，我们通过将`pipe.model.config.forced_decoder_ids`设置为`None`来避免它。

```py
# to avoid direct translation
pipe.model.config.forced_decoder_ids = None
```

最后，我们只需运行这三行代码即可获得转录：

```py
# same as before, convert the sample rate to 16000
audio, orig_freq = torchaudio.load("data/ZAAI_intro.wav")
audio = torchaudio.functional.resample(audio, orig_freq=orig_freq, new_freq=16_000) # must be a 16 kHz waveform array

# perform the transcription
prediction = pipe(audio.numpy()[0], batch_size=8)["text"]
```

使用英语转录，我们原本期望将此文本作为输入传递给 SeamlessM4T v2，并得到完美的 T2ST，但事实并非如此。正如之前一样，SeamlessM4T v2 尚未准备好处理大量输入文本；因此，为了克服这一缺陷，我们遍历文本中的所有句子，并将它们逐个传递给 SeamlessM4T v2 以执行 T2ST。

```py
# T2ST
audio_array = []
for i in prediction.split('.'):
  text_inputs = processor(text=i, src_lang="eng", return_tensors="pt").to(DEVICE)
  audio_array_from_text = model.generate(**text_inputs, tgt_lang="por")[0].cpu().numpy().squeeze()
  audio_array.append(audio_array_from_text)

audio_array = np.concatenate(audio_array)
# you can also check the translated test by running this
for i in prediction.split('.'):
  text_inputs = processor(text=i, src_lang="eng", return_tensors="pt").to(DEVICE)
  output_tokens = model.generate(**text_inputs, tgt_lang="por", generate_speech=False)
  translated_text_from_text = processor.decode(output_tokens[0].tolist()[0], skip_special_tokens=True)
  print(translated_text_from_text)
```

> *大家好，我是路易斯，Zai 的创始人兼股东。我们正站在人工智能创新和技术的最前沿。我们专注于两个主要领域：首先，我们为客户企业构建高度复杂的咨询项目，通过生成式 AI、时间序列预测、推荐系统、营销模型等，释放真实价值；其次，我们投资于核心 AI 初创公司，帮助他们开发技术，同时也协助他们在市场上的发布策略。*

正如您所看到的，通过在我们的笔记本中运行代码并收听输出的音频文件，结果会更好。

## 结论

经济全球化意味着商品和服务的跨境贸易，这给公司带来了新的挑战，例如理解不同的文化和能够在不同的语言中进行沟通。

在这篇文章中，我们展示了公司如何通过使用 AI 和开源解决方案翻译广告来节省财务资源。尽管由于无法处理大量音频和文本序列，这篇文章的核心模型 SeamlessM4T v2 没有完美工作，但我们通过结合 Whisper 进行转录和 SeamlessM4T v2 进行文本到语音翻译，成功地解决了这些缺陷。对于公司来说，另一种可能性，但涉及更多成本和时间，将是基于之前的广告对 SeamlessM4T v2 进行语音到语音翻译的微调。

总的来说，像 Meta 和 OpenAI 这样的公司似乎专注于尽可能多地消除语言障碍，以进一步将我们今天所生活的这个不断连接的世界聚集在一起。我们将继续我们的使命，分享这些倡议，并展示它们如何通过在实用案例中实施来解决日常问题。

## 关于我

作为 AI 领域的连续创业者和领导者，我为企业开发 AI 产品，并投资于专注于 AI 的初创公司。

[ZAAI 创始人](http://zaai.ai/) | [领英](https://www.linkedin.com/in/luisbrasroque/) | [X/Twitter](https://x.com/luisbrasroque)

## 参考文献

[1] Loïc Barrault, Yu-An Chung, Mariano Coria Meglioli, David Dale, Ning Dong, Mark Duppenthaler, Paul-Ambroise Duquenne, Brian Ellis, Hady Elsahar, Justin Haaheim, John Hoffman, Min-Jae Hwang, Hirofumi Inaguma, Christopher Klaiber, Ilia Kulikov, Pengwei Li, Daniel Licht, Jean Maillard, Ruslan Mavlyutov, Alice Rakotoarison, Kaushik Ram Sadagopan, Abinesh Ramakrishnan, Tuan Tran, Guillaume Wenzek, Yilin Yang, Ethan Ye, Ivan Evtimov, Pierre Fernandez, Cynthia Gao, Prangthip Hansanti, Elahe Kalbassi, Amanda Kallet, Artyom Kozhevnikov, Gabriel Mejia Gonzalez, Robin San Roman, Christophe Touret, Corinne Wong, Carleigh Wood, Bokai Yu, Pierre Andrews, Can Balioglu, Peng-Jen Chen, Marta R. Costa-jussà, Maha Elbayad, Hongyu Gong, Francisco Guzmán, Kevin Heffernan, Somya Jain, Justine Kao, Ann Lee, Xutai Ma, Alex Mourachko, Benjamin Peloquin, Juan Pino, Sravya Popuri, Christophe Ropers, Safiyyah Saleem, Holger Schwenk, Anna Sun, Paden Tomasello, Changhan Wang, Jeff Wang, Skyler Wang, Mary Williamson. Seamless: 多语言表达和流式语音翻译. arXiv:2312.05187, 2023.

[2] Loïc Barrault, Yu-An Chung, Mariano Cora Meglioli, David Dale, Ning Dong, Paul-Ambroise Duquenne, Hady Elsahar, Hongyu Gong, Kevin Heffernan, John Hoffman, Christopher Klaiber, Pengwei Li, Daniel Licht, Jean Maillard, Alice Rakotoarison, Kaushik Ram Sadagopan, Guillaume Wenzek, Ethan Ye, Bapi Akula, Peng-Jen Chen, Naji El Hachem, Brian Ellis, Gabriel Mejia Gonzalez, Justin Haaheim, Prangthip Hansanti, Russ Howes, Bernie Huang, Min-Jae Hwang, Hirofumi Inaguma, Somya Jain, Elahe Kalbassi, Amanda Kallet, Ilia Kulikov, Janice Lam, Daniel Li, Xutai Ma, Ruslan Mavlyutov, Benjamin Peloquin, Mohamed Ramadan, Abinesh Ramakrishnan, Anna Sun, Kevin Tran, Tuan Tran, Igor Tufanov, Vish Vogeti, Carleigh Wood, Yilin Yang, Bokai Yu, Pierre Andrews, Can Balioglu, Marta R. Costa-jussà, Onur Celebi, Maha Elbayad, Cynthia Gao, Francisco Guzmán, Justine Kao, Ann Lee, Alexandre Mourachko, Juan Pino, Sravya Popuri, Christophe Ropers, Safiyyah Saleem, Holger Schwenk, Paden Tomasello, Changhan Wang, Jeff Wang, Skyler Wang. SeamlessM4T: 大规模多语言和多模态机器翻译. arXiv:2308.11596, 2023.

[3] Yu-An Chung, Yu Zhang, Wei Han, Chung-Cheng Chiu, James Qin, Ruoming Pang, Yonghui Wu. W2v-BERT: 结合对比学习和掩码语言模型进行自监督语音预训练. arXiv:2108.06209, 2021.

[4] Jinming Zhao, Hao Yang, Ehsan Shareghi, Gholamreza Haffari. **M-Adapter: 用于端到端语音到文本翻译的模态自适应. arXiv:2207.00952, 2022.**

[5] 科斯塔-朱萨（Marta R. Costa-jussà）、詹姆斯·克罗斯（James Cross）、奥努尔·切莱比（Onur Çelebi）、玛哈·埃尔巴亚德（Maha Elbayad）、肯尼斯·希菲尔德（Kenneth Heafield）、凯文·赫弗南（Kevin Heffernan）、卡拉巴西（Elahe Kalbassi）、詹妮斯·兰姆（Janice Lam）、丹尼尔·利希特（Daniel Licht）、让·马利尔（Jean Maillard）、安娜·孙（Anna Sun）、斯凯勒·王（Skyler Wang）、瓜伊勒姆·文泽克（Guillaume Wenzek）、扬·扬布卢德（Al Youngblood）、阿库拉（Bapi Akula）、洛里克·巴拉鲁（Loic Barrault）、梅西亚·冈萨雷斯（Gabriel Mejia Gonzalez）、普拉恩蒂普·汉桑蒂（Prangthip Hansanti）、约翰·霍夫曼（John Hoffman）、塞马尔利·贾雷特（Semarley Jarrett）、拉姆·萨达戈潘（Kaushik Ram Sadagopan）、德里克·罗（Dirk Rowe）、香农·斯普里特（Shannon Spruit）、周恩（Chau Tran）、皮埃尔·安德鲁斯（Pierre Andrews）、内齐普·法齐尔·阿扬（Necip Fazil Ayan）、舒鲁蒂·博萨莱（Shruti Bhosale）、谢尔盖·埃杜诺夫（Sergey Edunov）、范安吉拉（Angela Fan）、高辛迪（Cynthia Gao）、戈斯瓦米（Vedanuj Goswami）、古兹曼（Francisco Guzmán）、科恩（Philipp Koehn）、莫拉奇科（Alexandre Mourachko）、罗佩斯（Christophe Ropers）、萨菲亚·萨利姆（Safiyyah Saleem）、施文克（Holger Schwenk）、王杰夫（Jeff Wang）。不让任何语言落后：扩展以人为本的机器翻译。arXiv:2207.04672，2022。

[6] 岛仓博文（Hirofumi Inaguma）、波普里（Sravya Popuri）、库利科夫（Ilia Kulikov）、陈鹏建（Peng-Jen Chen）、王长汉（Changhan Wang）、钟安（Yu-An Chung）、唐云（Yun Tang）、李安（Ann Lee）、渡边伸治（Shinji Watanabe）、皮诺（Juan Pino）。UnitY：使用离散单元的两遍直接语音到语音翻译。arXiv:2212.08055，2023。

[7] 金钟吉（Jungil Kong）、金在贤（Jaehyeon Kim）、白杰亨（Jaekyoung Bae）。HiFi-GAN：用于高效和高保真语音合成的生成对抗网络。arXiv:2010.05646，2020。
