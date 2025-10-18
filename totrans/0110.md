# 人工智能在疾病检测中新兴的角色：从人类语音中检测

> 原文：[`towardsdatascience.com/ais-emerging-role-in-disease-detection-from-human-speech-f24e6d49d25c`](https://towardsdatascience.com/ais-emerging-role-in-disease-detection-from-human-speech-f24e6d49d25c)

### |人工智能| 医疗保健| 语音|

![由 Volodymyr Hryshchenko 在 Unsplash 提供的图片](img/c782c8ac5fe167372b340a07f5ed57e4.png)

图片由 [Volodymyr Hryshchenko](https://unsplash.com/@lunarts?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

> 身体语言和语调——而不是言语——是我们最强大的评估工具。 ——克里斯托弗·沃斯

**未来的医学将允许在没有侵入性检查和远程患者监测的情况下进行诊断。** 人工智能是这一未来不可或缺的组成部分。

当人们想到人工智能辅助的诊断时，会想到 [医学影像](https://en.wikipedia.org/wiki/Medical_imaging)。一个例子是使用手机拍摄的照片，通过人工智能算法分析来诊断潜在的 [癌性痣](https://www.sciencedirect.com/science/article/pii/S0022202X23029640)。人类主要通过声音进行交流。在人类的声音中，有一个信息宝库，其内容远超言语本身。

> 如何分析这个隐藏的信息？如何将其用于诊断目的？

**本文将详细讨论这一点。** 我们将讨论为什么它很重要，为什么它很难，已经做了什么，以及遇到了哪些挑战。同样，我们还将讨论最近的发展以及未来将如何发展。参考文献列表在文末。

## 医疗保健中人工智能的新前沿

![由 Markus Spiske 在 Unsplash 提供的图片](img/b2c40e80579400a9bbd41d539ebcff35.png)

图片由 [Markus Spiske](https://unsplash.com/@markusspiske?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

随着人工智能模型的改进，研究者的目光转向了潜在的应用影响。一些关注点放在了潜在的医学应用上。这既是由于潜在的经济和社会影响，也是因为数据的丰富。确实，在医疗调查过程中，不仅会产生医疗记录，还会产生诊断结果，如医学影像 ([X 光](https://www.bbc.com/news/articles/ckdpg5p820xo), [CT 扫描](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10177423/), 等等) 和实验室测试 ([基因组测序](https://en.wikipedia.org/wiki/Whole_genome_sequencing), 血液分析，等等)。**然而，这些数据复杂，可接受的误差范围很小，因此延迟了在医院的应用。**

对人工智能感兴趣的另一个原因是，它可以在无需侵入性诊断测试的情况下帮助诊断。事实上，血液检查或其他医疗测试仍然对病人构成风险。此外，病人必须去医院或其他专业中心。

**在无需侵入性检查的情况下分析患者数据的人工智能模型的发展中，我们可以突出两个主要阶段**。第一阶段利用[卷积网络](https://en.wikipedia.org/wiki/Convolutional_neural_network)分析从患者那里获得的照片。例如，谷歌和其他研究小组专注于眼部照片或眼底照片来诊断各种疾病。

> [**透过镜子，谷歌在眼中发现了什么**](https://towardsdatascience.com/through-the-looking-glass-and-what-google-find-there-in-the-eye-e7a836eb9571)

第二阶段利用[大型语言模型](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20a%20Large%20Language%20Model%20(LLM)%3F)（LLMs）在分析人类语言方面的成功，从而能够从文本问题中诊断患者或对病历进行推理。

> [**Google Med-PaLM：人工智能临床医生**](https://towardsdatascience.com/google-med-palm-the-ai-clinician-a4482143d60e)
> 
> 如果男性通过声音进行交流，为什么不利用言语数据呢？

**确实，[言语](https://en.wikipedia.org/wiki/Speech)是数据丰富的来源**：它不仅包含语义内容，还有情感的传递、发音、共鸣和声带振动。对于诊断调查，不仅有**语义内容**（其转录仍可进行分析），还有**丰富的声学成分**，这些成分信息量很大。

**这些信号对于获得诊断非常重要**，例如医生利用儿童咳嗽中的巨大声音来诊断百日咳。此外，使用手机或其他低成本设备也可以记录言语或咳嗽。这有可能使低收入国家或医疗保健资源有限的农村地区也能进行诊断。然而，**这些数据难以处理，需要[特定的预处理](https://ieeexplore.ieee.org/iel7/9764877/9764959/09765043.pdf)**，这可能导致信息丢失。

尽管如此，**也有一些利用患者产生的声学元素开发的诊断模型示例**。例如[这里](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0162128)，研究人员开发了一种检测百日咳（如果不治疗，每年会导致 20 万人死亡）的算法。研究人员的模型能够从音频记录中诊断该疾病，而不会出现任何误诊。预处理后，一个[逻辑回归](https://en.wikipedia.org/wiki/Logistic_regression)模型使得识别百日咳的犬吠声成为可能。

![一个示例，展示了犬吠声检测的输出，红色线条显示参考犬吠声帧，蓝色线条显示检测到的犬吠声帧。图片来源[这里](https://creativecommons.org/licenses/by/4.0/)，许可信息在此]

"一个示例，展示了犬吠声检测的输出，红色线条显示参考犬吠声帧，蓝色线条显示检测到的犬吠声帧。"图片来源[这里](https://creativecommons.org/licenses/by/4.0/)[(https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0162128)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0162128)，许可信息[在此](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0162128)

这导致研究人员将研究领域扩展到各种呼吸系统疾病，例如[结核病](https://www.weforum.org/agenda/2022/09/how-ai-can-help-fight-tuberculosis/)、[COVID-19](https://pubmed.ncbi.nlm.nih.gov/34607548/)、[哮喘](https://pubmed.ncbi.nlm.nih.gov/37902681/)、[支气管炎](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8241767/)以及许多其他疾病。此外，随着深度学习的出现，人们发现**可以从语音数据中提取复杂的表示和有意义的特征**。这项工作的大部分是基于利用[频谱图上的卷积网络](https://ieeexplore.ieee.org/document/8024472)。这种方法在各种应用中已经显示出几个成功案例。

![COVID-19 判别器概述架构，以咳嗽录音作为输入，以 COVID-19 诊断和纵向显著性图作为输出。图片来源[这里](https://creativecommons.org/licenses/by/4.0/)。许可信息在此]

"COVID-19 判别器概述架构，以咳嗽录音作为输入，以 COVID-19 诊断和纵向显著性图作为输出。"图片来源[这里](https://creativecommons.org/licenses/by/4.0/)[(https://ieeexplore.ieee.org/document/9208795)](https://ieeexplore.ieee.org/document/9208795)，许可信息在此

虽然这看起来不那么明显，但这些模型已经被利用来检测患者声音中的早期退化症状。例如，[在这项研究中](https://www.frontiersin.org/articles/10.3389/fcomp.2021.624694/full)，他们展示了如何从患者的声音录音中诊断出阿尔茨海默病的症状。再次，作者在患者声音录音上应用了卷积网络。

这些结果非常有希望，因为像阿尔茨海默病这样的疾病需要昂贵的测试，如[正电子发射断层扫描（PET）脑部扫描](https://radiology.ucsf.edu/patient-care/services/specialty-imaging/alzheimer)或 MRI。此外，这些诊断很困难，并且只能在死后真正得到证实。

这些模型的主要问题是它们是特定于任务的，并且无法泛化[分布外](https://paperswithcode.com/task/ood-detection)。事实上，这些数据集通常在小型数据集上训练，当在不同环境中应用时，它们会失败得非常惨烈。**获取医疗数据集既昂贵，而且[标注](https://www.v7labs.com/blog/medical-image-annotation-guide)本身也很费力，需要专业的医疗人员。**

例如，在一个医院获得的数据上训练的模型，当应用于另一个医院获得的数据时，通常会失败。收集协议、设备和工作人员的护理方式都不同。这使得研究获得的结果无法重复，模型需要重新训练。

![在医学基因组学中，当将模型应用于来自训练集不同来源的数据时，线性模型的欠指定。图片来源：这里](img/c985a163a3489d948645128fd57cebfa.png)

在医学基因组学中，当将模型应用于来自训练集不同来源的数据时，线性模型的欠指定。图片来源：[这里](https://arxiv.org/pdf/2011.03395.pdf)

近年来，**[自监督学习](https://en.wikipedia.org/wiki/Self-supervised_learning)**（SSL）在用大量未标记数据源（即 transformer）训练时，在学习数据的通用表示方面取得了成功。transformer 的成功在于学习数据的通用表示，如图像或文本。因此，可以将相同的原理应用于模型（transformer 或其他模型）在大量数据上无监督地进行训练。**那么为什么不能对语音也这样做呢？**

> [**对 Transformer 的挽歌？**](https://towardsdatascience.com/a-requiem-for-the-transformer-297e6f14e189)

当然，存在两个主要问题：

+   找到足够的数据来训练模型。

+   创建一个任务，以便能够以无监督的方式训练模型。

## 语音疾病检测的基础模型

![由 Possessed Photography 在 Unsplash 上的照片](img/041b7b8ef1ed94636d625dacad9ae39b.png)

图片由[Possessed Photography](https://unsplash.com/@possessedphotography?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上拍摄

**将 SSL 应用于音频注册已经在先前的研究中得到测试**。该研究的[作者](https://arxiv.org/abs/2110.04621)表明，可以通过利用模型来提取特征（数据的表示）。然而，对于图像和文本，作者指出主要限制是缺乏大型、通用的数据集。这损害了其泛化到未见任务和在生命科学中潜在应用的能力。

最近，[谷歌研究人员](https://arxiv.org/abs/2403.02522)介绍了一个在大量人类记录上无监督训练的模型，并且可以更好地泛化到新的分布和新数据。

![图片来源：此处](img/6864d50af4bc1035084f2d3451872e20.png)

图片来源：[此处](https://arxiv.org/pdf/2403.02522.pdf)

虽然之前看到的大多数模型都是在数据和它们的标签上训练的（[监督学习](https://cloud.google.com/discover/what-is-supervised-learning)），但这个模型却是在大量声音语料库上训练的。相反，**谷歌收集并提取了 3 亿个短声音剪辑**（2 秒）的咳嗽、呼吸、喉咙清音和其他人类声音，这些声音来自 YouTube 上的视频。作者从平台上的视频中提取了总计超过 174k 的人类声音注册。

![图片来源：此处](img/c4d04d9bd11f8bc69ed8ed101a507ebd.png)

图片来源：[此处](https://arxiv.org/pdf/2403.02522.pdf)

显然，这样的任务手动完成是不可能的，所以他们构建了一个作者称之为健康声学事件检测器的系统。取一个音频剪辑，将其声音转换成频谱图。然后，一个多标签分类[卷积神经网络（CNN）](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20a%20Convolutional%20Neural%20Network%20(CNN)%3F)识别是否有感兴趣的声波存在（咳嗽、婴儿咳嗽、呼吸、喉咙清音、笑声和说话）。

![声音频谱图的示例。图片来源：此处](img/39e18ee4bb23c042d5e9f38b398bcc91.png)

声音频谱图的示例。图片来源：[此处](https://it.wikipedia.org/wiki/Spettrogramma)

**系统随后使用 SSL 进行训练**。现在，对于一个[大型语言模型（LLM）](https://www.cloudflare.com/learning/ai/what-is-large-language-model/)，我们训练一个模型来预测一系列单词中的下一个单词（语言建模）。LLM 预测下一个单词时，它学习语言的通用规则和每个单词的语义意义（如果你有足够的数据来提取通用规则）。**我们如何将此应用于声音？**

**该系统被训练来预测频谱图的下一部分。**更详细地说，给定一个频谱图，一部分被遮挡，模型必须预测缺失的部分。类似于 LLM 的训练，模型正在学习语音中的隐藏规则。

> [**学习如何学习：人工智能和人类如何学习**](https://levelup.gitconnected.com/learning-to-learn-how-ai-and-humans-learn-8825fded0a7b)

一旦系统获得了其滤液，它就利用音频编码器将其转换为向量表示（一个[嵌入](https://en.wikipedia.org/wiki/Embedding)）。这是通过一个可以学习声音表示的 transformer 来完成的。一旦获得了声音的这种表示，作者就利用线性或逻辑回归进行下游任务。

**换句话说，模型以无监督的方式学习人类声音的表示。**这种表示可以用于下游任务。模型提取特征，然后使用线性探测（在这些特征上的线性模型）进行特定任务。

事实上，作者收集了特定的数据集来评估他们的模型。这些数据集包含不同疾病（如 COVID-19 或肺结核）个体的记录，但它们也可以用于其他任务，如识别吸烟状况和 BMI。

![图片来源：此处](img/f5c3dd185614935e9e2afb08604eeea4.png)

图片来源：[此处](https://arxiv.org/pdf/2403.02522.pdf)

作者设置了不同类型的任务：

+   13 个不同的健康音频检测任务。

+   14 个咳嗽推断任务，包括 X 射线中异常的存在、Covid-19 的诊断、生活方式因素（吸烟状况、性别、年龄、BMI）的识别。

+   6 个肺功能测试任务，例如最大呼气量估计和总呼气持续时间。

**值得注意的是，这些既是分类任务，也是回归任务。**此外，其中一些通常是使用特定仪器获得的数值（例如，肺功能测试任务），而在这里，作者只使用了录音。

作者将他们获得的系统（HeAR）与最先进的音频编码器模型进行了比较。特别是在咳嗽和肺功能测试任务中，该模型的表现远优于其他模型。请注意，0.5 代表随机猜测，因此之前的模型，即某些健康相关任务中的最先进模型，表现非常糟糕。

![图片来源：此处](img/5a83e240a5f2803685d32361bf37037d.png)

图片来源：[此处](https://arxiv.org/pdf/2403.02522.pdf)

![图片来源：此处](img/24f9d974f77d0dc6399b2c67a302e7a0.png)

图片来源：[此处](https://arxiv.org/pdf/2403.02522.pdf)

## 离别感言

音频与视频无疑是今年新的前沿。一方面，[OpenAI Sora](https://levelup.gitconnected.com/openai-sora-welcome-to-a-simulated-world-1e88c6844dd2) 展示了生成视频的模型变得越来越有能力。另一方面，对语音分析的兴趣也重新焕发。到目前为止，这些类型的数据在 SSL 革命中落后，因为它们更难分析，需要复杂的预处理，但现在这种情况正在改变。

到目前为止，模型在语音分析中的应用仅限于特定任务。此外，这些模型泛化能力不佳，限制了它们的应用。在[最新论文](https://arxiv.org/abs/2403.02522)中，谷歌展示了如何通过使用 SSL 获得能够泛化到未见任务的模型。这是可能的，因为谷歌使用了大量数据，使 SSL 变得高效。

**这项工作开辟了一些非常有趣的视角。** 首先，它表明即使数据很少（在健康研究中很常见），模型也能泛化任务。事实上，迁移学习或基础模型的使用已经改变了医学影像研究。语音的基础模型可能产生相同的影响。

其次，音频记录不是侵入性检查，甚至可以用简单的设备，如手机在任何地方收集。这将允许即使是在偏远地区或发展中国家也能获得诊断。

> "声学科学已经存在了几十年。不同的是，现在，随着人工智能和机器学习的出现，我们有了同时收集和分析大量数据的方法。这不仅对诊断，而且对筛查都存在着巨大的潜力。我们不可能每周都重复扫描或活检。这就是为什么声音成为疾病监测的一个非常重要的生物标志物。它不是侵入性的，而且成本较低。[资源](https://www.nature.com/articles/d41586-024-00869-0)" – 探索声音作为生物标志物的联盟负责人伊姆兰，来源

无创诊断将是医学的一个突破，允许对患者的快速和连续分析，即使他们身处偏远地区。此外，听力设备可以在疾病发生之前捕捉到致命疾病的早期症状，给患者及时治疗的时间（如呼吸危机、心脏病发作等）。**然而，这一切都需要人工智能。**

* * *

## 如果你对此感兴趣：

*你可以查找我的其他文章，你还可以在**[LinkedIn](https://www.linkedin.com/in/salvatore-raieli/)**上联系或找到我。查看包含每周更新的 ML & AI 新闻的**[这个仓库](https://github.com/SalvatoreRa/ML-news-of-the-week)**。**我愿意参与合作和项目**，你可以在 LinkedIn 上联系我。你还可以**免费订阅**以获取我发布新故事的提醒。*

> [**每当 Salvatore Raieli 发布文章时，都会收到电子邮件通知。**](https://salvatore-raieli.medium.com/subscribe)

*以下是我 GitHub 仓库的链接，我在那里收集与机器学习、人工智能等相关代码和资源。*

> [**GitHub – SalvatoreRa/tutorial: 机器学习、人工智能、数据科学等教程**](https://github.com/SalvatoreRa/tutorial)

*或者你可能对我的最近一篇文章感兴趣：*

> [**真的存在超长上下文 LLMs 吗**](https://levelup.gitconnected.com/do-really-long-context-llms-exist-e928a179a5d5)
> 
> [**Tabula Rasa: 用于表格数据的大型语言模型**](https://levelup.gitconnected.com/tabula-rasa-large-language-models-for-tabular-data-e1fd781946fa)
> 
> [**余弦相似度和嵌入仍然相爱吗？**](https://levelup.gitconnected.com/cosine-similarity-and-embeddings-are-still-in-love-f9aec98396a4)
> 
> [**思考后再说话：研究人员如何给 AI 一个内心独白**](https://levelup.gitconnected.com/think-then-speak-how-researchers-gave-ai-an-inner-monologue-f9bc5eb60139)

## 参考文献

这是我在撰写本文时参考的主要参考文献列表，仅引用了文章的第一作者名。

1.  Shor, 2021, 使用自监督 Conformers 的通用非语言语音表示，[链接](https://arxiv.org/abs/2110.04621)

1.  Pramono, 2016, 基于咳嗽的自动诊断百日咳算法，[链接](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0162128)

1.  Laguarta, 仅使用咳嗽录音进行 COVID-19 人工智能诊断，2020，[链接](https://ieeexplore.ieee.org/document/9208795)

1.  Laguarta, 2021, 用于自动检测阿尔茨海默病的纵向语音生物标志物，[链接](https://www.frontiersin.org/articles/10.3389/fcomp.2021.624694/full)

1.  D’amour, 2022, 不完全指定对现代机器学习中的可信度构成挑战，[链接](https://arxiv.org/pdf/2011.03395.pdf)

1.  Baur, 2024, HeAR – 健康声学表示，[链接](https://arxiv.org/abs/2403.02522)

1.  De la Fuerte Garcia, 2020, 人工智能、语音和语言处理方法在阿尔茨海默病监测中的应用：系统综述，[链接](https://content.iospress.com/articles/journal-of-alzheimers-disease/jad200888)

1.  Haridas, 2018, 对语音识别技术进行批判性回顾和分析：未来的道路，[链接](https://dl.acm.org/doi/abs/10.3233/KES-180374)
