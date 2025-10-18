# 一个周末的 AI 项目：为视障人士制作视觉助手

> 原文：[`towardsdatascience.com/a-weekend-ai-project-making-a-visual-assistant-for-people-with-vision-impairments-df0b9f0b8c23`](https://towardsdatascience.com/a-weekend-ai-project-making-a-visual-assistant-for-people-with-vision-impairments-df0b9f0b8c23)

![图片由 Enoc Valenzuela 提供，Unsplash](img/1cc7911f844ab877bb905926d9904603.png)

图片由 Enoc Valenzuela 提供，[Unsplash](https://unsplash.com/photos/tilt-shift-photography-of-eyeglasses-with-silver-colored-frames-WJolaNbXt90)

现代大型多模态模型（LMMs）不仅可以处理文本，还可以处理不同类型的数据。事实上，“一图胜千言”，在与现实世界的互动中，这种功能可能至关重要。在这个“周末项目”中，我将使用一个免费的 [LLaVA](https://llava-vl.github.io) (大型语言和视觉助手) 模型、一个摄像头和一个语音合成器；我们将制作一个可以帮助视障人士的人工智能助手。与之前的部分一样，所有组件都将完全离线运行，无需任何云费用。

不再拖延，让我们开始吧！

### 组件

在这个项目中，我将使用几个组件：

+   一个 [LLaVA](https://llava-vl.github.io) 模型，它通过一个特殊的投影矩阵结合了一个大型语言模型和一个视觉编码器。这使得模型不仅能理解文本，还能理解图像提示。我将使用 [LlamaCpp](https://github.com/abetlen/llama-cpp-python) 库来运行该模型（尽管其名称如此，它不仅可以运行 LLaMA 模型，还可以运行 LLaVA 模型）。

+   [Streamlit](https://streamlit.io) Python 库，允许我们创建交互式 UI。使用摄像头，我们可以拍照，并就图片向 LMM 提出不同的问题（例如，我们可以要求模型描述图片）。

+   一个 [TTS](https://huggingface.co/tasks/text-to-speech) (语音合成) 模型会将 LMM 的答案转换为语音，这样视障人士就可以听到了。对于文本转换，我将使用 Facebook 制作的 [MMS-TTS](https://huggingface.co/facebook/mms-tts-eng) (大规模多语言语音 TTS) 模型。

如承诺的那样，所有列出的组件都可以免费使用，不需要任何云 API，并且可以完全离线工作。从硬件角度来看，该模型可以在任何 Windows 或 Linux 笔记本电脑或平板电脑上运行（建议使用 8GB GPU，但不是强制性的），UI 可以在任何浏览器上运行，甚至在智能手机上也可以。

让我们开始吧。

### LLaVA

[LLaVA](https://github.com/haotian-liu/LLaVA) (大型语言和视觉助手) 是一个开源的大型多模态模型，它结合了一个视觉编码器和 LLM 以实现视觉和语言理解。正如之前提到的，我将使用 [LlamaCpp](https://github.com/abetlen/llama-cpp-python) 来加载模型。这个库非常适合在不同的硬件上使用语言模型；它支持量化，并且可以在任何地方运行，在 CPU、CUDA 和 Mac Silicon 上。

作为第一步，让我们从 HuggingFace 下载模型：

```py
7B
huggingface-cli download jartine/llava-v1.5-7B-GGUF llava-v1.5-7b-Q4_K.gguf --local-dir . --local-dir-use-symlinks False
huggingface-cli download jartine/llava-v1.5-7B-GGUF llava-v1.5-7b-mmproj-f16.gguf --local-dir . --local-dir-use-symlinks False

13B
huggingface-cli download PsiPi/liuhaotian_llava-v1.5-13b-GGUF llava-v1.5-13b-Q5_K_M.gguf --local-dir . --local-dir-use-symlinks False
huggingface-cli download PsiPi/liuhaotian_llava-v1.5-13b-GGUF mmproj-model-f16.gguf --local-dir . --local-dir-use-symlinks False
```

在这里，我们可以根据我们的硬件能力选择 7B 或 13B 模型。在撰写本文时，HuggingFace 上有大约 350 个“LLaVA”模型，所以选择很多，读者可以欢迎在自己的设备上测试其他模型。

当下载准备就绪时，让我们加载模型及其投影矩阵：

```py
from llama_cpp import Llama
from llama_cpp.llama_chat_format import Llava15ChatHandler

model_file = "llava-v1.5-7b-Q4_K.gguf"
model_mmproj_file = "llava-v1.5-7b-mmproj-f16.gguf"
chat_handler = Llava15ChatHandler(clip_model_path=model_mmproj_file)
model = Llama(
        model_path=model_file,
        chat_handler=chat_handler,
        n_ctx=2048,
        n_gpu_layers=-1,  # Set to 0 if you don't have a GPU
        verbose=True,
        logits_all=True,
    )
```

我还将创建一个辅助工具，将图像转换为 base64 格式：

```py
from PIL import Image
from io import BytesIO

def image_b64encode(img: Image) -> str:
    """ Convert image to a base64 format """
    buffered = BytesIO()
    img.save(buffered, format="JPEG")
    return base64.b64encode(buffered.getvalue()).decode("utf-8")
```

现在我们已经准备好向我们的模型提出关于任何图像的任何问题：

```py
def model_inference(model: Any, request: str, image: Image) -> str:
    """ Ask model a question """
    image_b64 = image_b64encode(image)
    out_stream = model.create_chat_completion(
      messages = [
          {
              "role": "system",
              "content": "You are an assistant who perfectly describes images."
          },
          {
              "role": "user",
              "content": [
                  {"type": "image_url",
                   "image_url": {"url": f"data:image/jpeg;base64,{image_b64}"}},
                  {"type" : "text",
                   "text": request}
              ]
          }
      ],
      stream=True,
      temperature=0.2
    )

    # Get characters from stream
    output = ""
    for r in out_stream:
        data = r["choices"][0]["delta"]
        if "content" in data:
            print(data["content"], end="")
            sys.stdout.flush()
            output += data["content"]

    return output
```

在这里，我也使用了流式传输，这更有利于调试；我们可以在控制台上看到输出。作为一个测试，让我们让模型描述这张图片：

![Image by Raoul Droog, Unsplash](img/f056d1551da1d42d562084e0e9ed939e.png)

图片由 Raoul Droog 提供，[Unsplash](https://unsplash.com/photos/russian-blue-cat-wearing-yellow-sunglasses-yMSecCHsIBc)

要做到这一点，我们只需要两行代码：

```py
img = Image.open('cat.jpg')
model_inference(model, "Please describe the image", img)

#> The image features a gray cat wearing sunglasses, giving it an adorable
#> and stylish appearance. The cat is sitting on a table or countertop,
#> with its eyes peering through the yellow lenses of the sunglasses. The 
#> scene appears to be indoors, possibly in a living room or kitchen area.
```

对于一个免费的开源模型来说，结果还不错！这部分工作正常，我们可以更进一步。

### 文本到语音（TTS）

接收到模型输出的文本后，我们希望将其作为音频播放。为了从文本生成音频，我将使用 Facebook 的 MMS-TTS（大规模多语言语音）项目。要使用 HuggingFace [Transformers](https://huggingface.co/docs/transformers/en/index)库中的此模型，我们只需要几行代码：

```py
from transformers import VitsModel, VitsTokenizer

model = VitsModel.from_pretrained("facebook/mms-tts-eng")
tokenizer = VitsTokenizer.from_pretrained("facebook/mms-tts-eng")

text = "Hello World"
inputs = tokenizer(text, return_tensors="pt")
with torch.no_grad():
    data = model(**inputs).waveform.cpu().numpy() 
```

此代码生成 16,000 KHz 采样率的原始音频数据。要在网页浏览器中播放它，我们需要将此数据转换为 WAV 格式：

```py
from io import BytesIO
import scipy

buffer = BytesIO()
data_int16 = (data * np.iinfo(np.int16).max).astype(np.int16)
scipy.io.wavfile.write(buffer, rate=sample_rate, data=data_int16.squeeze())
data_wav = buffer.getbuffer().tobytes()
```

实际上，这个模型对我们的任务效果很好。我还尝试了来自[Suno](https://github.com/suno-ai/bark)的[Bark TTS 模型](https://huggingface.co/suno/bark-small)。它提供了更好的质量（24,000 vs. 16,000 KHz 采样率），但模型文件大 10 倍（1.5 GB 而不是 150 MB），音频生成时间也长了几倍。

### Streamlit

[Streamlit](https://github.com/streamlit/streamlit)是一个 Python 库，它允许我们轻松创建交互式 Web 应用程序。一开始，让我们创建两个辅助方法来加载和缓存模型：

```py
import streamlit as st

# LLaVA Model
model_mmproj_file = "llava-v1.5-7b-mmproj-f16.gguf"
model_file = "llava-v1.5-7b-Q4_K.gguf"

@st.cache_resource
def load_chat_handler():
    """ Load LLAVA chat handler """
    return Llava15ChatHandler(clip_model_path=model_mmproj_file)

@st.cache_resource
def load_model():
    """ Load model """
    chat_handler = load_chat_handler()
    return Llama(
        model_path=model_file,
        chat_handler=chat_handler,
        n_ctx=2048,
        n_gpu_layers=-1,  # Set to 0 if you don't have a GPU,
        verbose=True,
        logits_all=True,
    )
```

在这里，需要一个`cache_resource`装饰器来避免用户在浏览器中按下“刷新”按钮时重新加载模型。Streamlit 已经支持[相机输入](https://docs.streamlit.io/library/api-reference/widgets/st.camera_input)，因此我们不需要为其编写很多代码。我只需要创建辅助方法，从图像生成文本和音频：

```py
def st_describe(model: Any, tts: Any, prompt: str, image: Image) -> str:
    """ Describe image with a prompt in browser """
    with st.spinner('Describing the image...'):
        response = model_inference(model, prompt, image)
    st_generate_audio(tts, response)

def st_generate_audio(tts: Any, text: str):
    """ Generate and play the audio"""
    with st.spinner('Generating the audio...'):
        wav_data = tts.generate_audio(text)    
    st_autoplay(wav_data)

def st_autoplay(wav: bytes):
    """ Create an audio control in browser """
    b64 = base64.b64encode(wav).decode()
    md = f"""
         <audio controls autoplay="true">
         <source src="data:audio/mp3;base64,{b64}" type="audio/wav">
         </audio>
         """
    st.markdown(md, unsafe_allow_html=True)
```

在这里，我使用了一个启用自动播放的 HTML "audio"控件，因此生成完成后声音会自动开始。

之后，程序逻辑可以写成不到 20 行代码：

```py
def main():
    """ Main app """
    st.title('LLAVA AI Assistant')

    with st.spinner('Loading the models, please wait'):
        model = load_model()
        tts = load_tts_model()

    img_file_buffer = st.camera_input("Take a picture")
    if img_file_buffer:
        cam_image = Image.open(img_file_buffer)
        if st.button('Describe the image'):
            st_describe(model, tts, "Please describe the image.", cam_image)
        if st.button('Read the label'):
            st_describe(model, tts, "Read the text on the image. If there is no text, write that the text cannot be found.", cam_image)
```

在这里，我向用户界面添加了两个按钮——第一个按钮将描述一张图片，第二个按钮将读取图片上的文本（作为提醒，这个原型是为有视觉障碍的人设计的）。LLaVA 模型可以做更多的事情；例如，我们可以尝试询问从照片中的杂货中可以做出什么样的餐点。读者也可以在自己的设备上进行更多实验。

作为最终结果，我们得到了一个可以在桌面甚至智能手机上运行的 Web 应用程序：

![LLaVA 结果，图片由作者提供](img/46be69ea736b840610bbb2e427159a32.png)

LLaVA 结果，图片由作者提供

作为一个额外的说明，为了在本地网络上的 Google Chrome 中进行测试，服务器地址必须添加到“不安全来源视为安全”的列表中；否则，没有 HTTPS，网络摄像头将无法工作。

### 结论

在这篇文章中，我们制作了一个系统原型，可以帮助有视觉障碍的人。通过 LLaVA 模型、摄像头和语音合成器，我们可以分析现实世界的图像，并就其上下文提出不同的问题。模型和 Web 服务器可以在 PC 或笔记本电脑上完全离线免费运行。它也可以托管在云上，因此智能手机可能是一个更便携的解决方案。在这种情况下，一个带有语音识别和按说话按钮的定制设备可能更好；完全失明的人可以使用语音与模型交互，并通过语音合成器获得答案。

显然，运行云 GPU 实例不是免费的，而且就我个人而言，我不喜欢付费 API 和订阅。然而，LLaVA 模型计算成本很高；它至少需要一个 8GB 的 GPU 才能顺畅运行。在这种情况下，低成本设备和云 API 可能比能够本地运行相同模型的高端硬件更便宜。所以，从技术和成本优化的角度来看，有很多选项可以考虑。另一方面，所有现代智能手机似乎很快就能运行 ML 模型。已经有适用于 Android 和 iOS 的[PyTorch](https://pytorch.org/mobile/android/)版本，尽管我不确定它是否能够运行真正的大型模型。无论如何，这个领域的进展非常快，我希望 AI 解决方案能够使人们的生活变得更好。

感谢阅读。如果您喜欢这个故事，请随意[订阅](https://medium.com/@dmitryelj/membership)Medium，您将在我新文章发布时收到通知，以及访问其他作者数千篇文章的完整权限。您也可以通过[LinkedIn](https://www.linkedin.com/in/dmitrii-eliuseev/)与我建立联系。如果您想获取这篇文章和其他文章的完整源代码，请随意访问我的[Patreon 页面](https://www.patreon.com/deliuseev)。

对使用语言模型和自然语言处理感兴趣的人也可以阅读其他文章：

+   [周末 AI 项目（第二部分）：在 Raspberry Pi 上使用语音识别、PTT 和大型动作模型](https://towardsdatascience.com/a-weekend-ai-project-using-speech-recognition-ptt-and-a-large-action-model-on-a-raspberry-pi-ac8d839d078a)

+   [周末 AI 项目（第一部分）：在 Raspberry Pi 上运行语音识别和 LLaMA-2 GPT](https://towardsdatascience.com/a-weekend-ai-project-running-speech-recognition-and-a-llama-2-gpt-on-a-raspberry-pi-5298d6edf812)

+   [面向所有人的 LLMs：在 Google Colab 中运行 LangChain 和 MistralAI 7B 模型](https://towardsdatascience.com/llms-for-everyone-running-langchain-and-a-mistralai-7b-model-in-google-colab-246ca94d7c4d)

+   [面向所有人的 LLMs：在 Google Colab 中运行 LLaMA-13B 模型和 LangChain](https://towardsdatascience.com/llms-for-everyone-running-the-llama-13b-model-and-langchain-in-google-colab-68d88021cf0b)

+   [面向所有人的 LLMs：在 Google Colab 中运行 HuggingFace 文本生成推理](https://towardsdatascience.com/llms-for-everyone-running-the-huggingface-text-generation-inference-in-google-colab-5adb3218a137)

+   [16 位、8 位和 4 位浮点数格式 – 它是如何工作的？](https://towardsdatascience.com/16-8-and-4-bit-floating-point-formats-how-does-it-work-d157a31ef2ef)
