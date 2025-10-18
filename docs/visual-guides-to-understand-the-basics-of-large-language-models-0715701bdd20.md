# 图解理解大型语言模型的基础知识

> 原文：[`towardsdatascience.com/visual-guides-to-understand-the-basics-of-large-language-models-0715701bdd20`](https://towardsdatascience.com/visual-guides-to-understand-the-basics-of-large-language-models-0715701bdd20)
> 
> 这是一个活文档，将会持续更新。
> 
> 最后更新：2024 年 8 月 10 日。添加了 Transformer 解释器

现在，世界对大型语言模型（LLM）的关注度很高。没有一天不是新的语言模型的发布，这加剧了在 AI 领域错失良机的恐惧。然而，许多人仍在努力理解 LLM 的基本概念，这使得跟上技术进步变得具有挑战性。本文旨在帮助那些想要深入了解这些 AI 模型内部工作原理的人，以便对主题有一个扎实的掌握。考虑到这一点，我提供了一些工具和文章，可以帮助巩固概念，并简化 LLM 的概念，使其易于理解。

* * *

## 目录

· 1. Jay Alammar 的《Transformer 图解》 · 2. Jay Alammar 的《GPT-2 图解》 · 3. Transformer 解释器：文本生成模型的交互式学习 · 4. Brendan Bycroft 的 LLM 可视化 · 5. 由于 Transformer，生成式 AI 存在 – 金融时报 · 6. OpenAI 的分词工具 · 7. Simon Willison 对 GPT 分词器的理解 · 8. Greg Kamradt 的 Chunkviz · 9. 机器学习模型是记忆还是泛化？ - PAIR 的可探索性 · 10. 色彩编码的文本生成 · 结论

* * *

## 1. Jay Alammar 的《Transformer 图解》

![由作者创建的 GIF，基于 Jay Alammar 的《Transformer 图解》](img/00aa4452580b066971ddac69d3bc521d.png)

由作者创建的 GIF，基于 **[Jay Alammar 的《Transformer 图解》](https://jalammar.github.io/illustrated-transformer/)**

我相信你们中的许多人已经熟悉这篇文章了。Jay 是最早使用强大可视化来撰写技术文章的先驱之一。快速浏览这个博客网站会让你明白我试图表达的意思。多年来，他激励了许多作家效仿，教程的概念也从简单的文本和代码转变为沉浸式的可视化。无论如何，回到图解 Transformer。Transformer 架构是所有具有 Transformer 的语言模型（LLM）的基本构建块。因此，理解其基础知识至关重要，这正是 Jay 做得非常出色的地方。博客涵盖了关键概念，如：

1.  高层次视角下的 Transformer 模型

1.  探索 Transformer 的编码和解码组件

1.  自注意力

1.  自注意力的矩阵计算

1.  多头注意力的概念

1.  位置编码

1.  Transformer 架构中的残差

1.  解码器的最终线性层和 Softmax 层

1.  模型训练中的损失函数

他还制作了一个"[有声 Transformer](https://youtu.be/-QH8fRhqFHM)"视频，这是一种更温和的介绍该主题的方法。完成这篇博客文章后，阅读[Attention Is All You Need](https://arxiv.org/abs/1706.03762)论文和官方[Transformer 博客文章](https://ai.googleblog.com/2017/08/transformer-novel-neural-network.html)将是非常好的补充。

**链接：[`jalammar.github.io/illustrated-transformer/`](https://jalammar.github.io/illustrated-transformer/)**

* * *

## 2. Jay Alammar 的**《图解 GPT-2》**

![由作者创建的 GIF，基于 Jay Alammar 的《图解 GPT-2》](img/87210cfb1c46699b252a094deec9bebd.png)

由作者创建的 GIF，基于 Jay Alammar 的**《图解 GPT-2》**

来自 Jay Alammar 的另一篇精彩文章——**《图解 GPT-2》**。它是**《图解 Transformer》**博客的补充，包含更多可视化元素，以解释 Transformer 的内部工作原理以及它们自原始论文发布以来的演变。它还设有专门的部分，介绍 Transformer 在语言模型之外的用途。

**🔗：[`jalammar.github.io/illustrated-gpt2/`](https://jalammar.github.io/illustrated-gpt2/)**

* * *

## 3. Transformer Explainer：文本生成模型的交互式学习

![由 https://poloclub.github.io/transformer-explainer/提供的 Transformer 解释器截图 | 作者截图](img/f5215948d7aaf1160b904940f253f65e.png)

Transformer 解释器由[`poloclub.github.io/transformer-explainer/`](https://poloclub.github.io/transformer-explainer/)提供 | 作者截图

Transformer Explainer 是一个交互式可视化工具，旨在让非专业人士通过 GPT-2 模型了解 Transformer。它直接在用户的浏览器中运行一个实时 GPT-2 实例，使用户能够通过自己的输入进行实验，并实时看到 Transformer 的内部组件和参数如何预测下一个标记。该工具无需安装或特殊硬件，使现代生成式 AI 技术对每个人更加可访问。

**🔗：[`poloclub.github.io/transformer-explainer/`](https://poloclub.github.io/transformer-explainer/)**

## 4. Brendan Bycroft 的 LLM 可视化

![由作者创建的 GIF，基于 Brendan Bycroft 的 LLM 可视化](img/15e6e2e9c4f2e6ba10cc43e12fb09904.png)

由作者创建的 GIF，基于[Brendan Bycroft 的 LLM 可视化](https://bbycroft.net/llm)

LLM 可视化项目提供了 OpenAI 的 ChatGPT 背后 LLM 算法的详细说明。这是一个探索算法的绝佳资源，可以深入了解运行单个标记推理所需的每个步骤，并看到整个过程在实际操作中的运行。

该项目包含一个网页，其中包含类似于 ChatGPT 所使用的 LLM 的 3D 可视化效果。这个工具提供了一个逐步指南，通过单个标记推理，并具有交互式元素，以提供动手体验。截至目前，以下架构的可视化可用：

+   GPT-2(小型)

+   Nano GPT

+   GPT-2(XL)

+   GPT-3

**🔗 : [`bbycroft.net/llm`](https://bbycroft.net/llm)**

* * *

## 5. 生成式 AI 的存在得益于 Transformer - 金融时报

![作者创建的 GIF，基于生成式 AI 的存在得益于 Transformer - 金融时报(FT) | 本作品在 FT 的共享政策下分发。](img/8f2b4cb1c6e9b3008982b53fa898a7b8.png)

作者创建的 GIF，基于[生成式 AI 的存在得益于 Transformer - 金融时报](https://ig.ft.com/generative-ai/)(FT) | 本作品在 FT 的共享政策下分发。

金融时报的[视觉叙事团队](https://www.ft.com/visual-and-data-journalism)和**[Madhumita Murgia](https://www.ft.com/madhumita-murgia)**在运用视觉解释 LLM 的**功能**方面做得很好，特别强调**自注意力机制**和**Transformer 架构**。

🔗 **[`ig.ft.com/generative-ai/`](https://t.co/MbPgFwc1DA)**

* * *

## 6. OpenAI 的标记化工具

![](img/f7a7559f162ccebab32bc5e59198f968.png)![作者截图 | 来源：OpenAI 的标记化工具文档](img/94b7b21590ff68ef8b9c0acdc6e3c437.png)

作者截图 | 来源：[OpenAI 的标记化工具文档](https://platform.openai.com/tokenizer)

大型语言模型使用**标记（tokens）-数字序列**来处理文本。标记化器将文本转换为标记。OpenAI 的[标记化工具](https://platform.openai.com/tokenizer)提供了一种测试特定字符串并查看它们如何转换为标记的有用方式。您可以使用此工具了解文本片段可能如何被语言模型标记化，以及该文本片段中标记的总数。

链接：[`platform.openai.com/tokenizer`](https://platform.openai.com/tokenizer)

* * *

## 7. 理解 GPT 标记化器 - Simon Willison

![作者创建的 GIF，基于理解 GPT 标记化器 - Simon Willison](img/48a915e400958f550d09ae6f9765ee20.png)

作者创建的 GIF，基于[Understanding GPT tokenizers by Simon Willison](https://lnkd.in/eXTcia8Z) Willison

虽然我们已提到 OpenAI 提供标记化工具来探索标记的工作方式，但 Simon Willison 已构建了自己的标记化工具，这稍微有趣一些。它作为[Observable 笔记本](https://observablehq.com/@simonw/gpt-tokenizer)的工具提供。该笔记本将文本转换为标记，将标记转换为文本，并对完整的标记表进行搜索。

Simon 分析的一些关键见解包括：• 最常见的英语单词分配了单个标记。• 一些单词的标记以空格开头，这有助于更有效地编码完整句子。• 非英语语言的标记化可能效率较低。• **故障标记**可能导致意外的行为。

🔗 **[`lnkd.in/eXTcia8Z`](https://lnkd.in/eXTcia8Z)**

* * *

## 8. Greg Kamradt 的 Chunkviz

![作者基于 Chunkviz 应用制作的 GIF，可共享的 MIT 许可](img/328a277e025b2f6b966ebb4c6416158d.png)

作者基于可共享的 MIT 许可下的[Chunkviz 应用](https://chunkviz.up.railway.app/)制作的 GIF。

分块是一种策略，涉及在构建 LLM 应用时将大段文本分解成更小的部分。这样做很重要，这样你就可以将你的文档适应到模型的环境窗口中。环境窗口指的是语言模型一次可以处理的最大文本长度。但是，有各种分块策略，这正是这个工具发光的地方。你可以从各种分块策略中选择，并查看它对文本的影响。目前，你可以从四个不同的[LangChainAI](https://python.langchain.com/docs/modules/data_connection/document_transformers/)分割器中可视化文本分割与分块策略。功能

🔗 **[`chunkviz.up.railway.app/`](https://chunkviz.up.railway.app/)**

* * *

## 9. Do Machine Learning Models Memorize or Generalize? - PAIR 的一个可探索性

![作者基于 Do Machine Learning Models Memorize or Generalize?可探索性制作的 GIF，可共享的 MIT 许可](img/4fbfe00a923bbdea55a5bdfa29ac8aac.png)

作者基于[Do Machine Learning Models Memorize or Generalize?](https://pair.withgoogle.com/explorables/grokking/)可探索性制作的 GIF，可共享的 MIT 许可。

可探索性是由 Google 的**PAIR**团队制作的交互式论文，试图通过交互式媒介简化复杂的 AI 相关主题。这篇特定的可探索性深入探讨了泛化和记忆的概念，探讨了一个关键问题——**大型语言模型（LLMs）是否真正理解世界，或者它们只是从大量的训练数据中回忆信息？**

在这篇互动文章中，作者们通过调查一个微型模型的训练动态进行了一次探究之旅。他们逆向工程了他们找到的解决方案，为机制可解释性的新兴领域提供了精彩的说明。

**🔗 [`pair.withgoogle.com/explorables/grokking/`](https://pair.withgoogle.com/explorables/grokking/)**

* * *

## 10. 颜色编码的文本生成

![颜色编码的文本生成 | 作者图片](img/7901253c389e15cfcafae2f83d7f10e8.png)

颜色编码的文本生成 | 作者图片

**颜色编码的文本生成**工具在文本生成过程中可视化每个生成的标记的概率。该工具计算生成序列的过渡分数，这些分数代表在每个生成步骤中每个标记被选中的可能性或概率。然后，使用这些信息对生成的输出进行颜色编码，不同的颜色代表不同的概率范围（例如，绿色代表高概率，黄色代表中等，红色代表低概率）。

这种方法为用户提供了快速理解和分析文本生成过程中模型决策过程的一种便捷方式。该工具依赖于 HuggingFace Transformers 库（版本 4.26.0）中引入的`[compute_transition_scores](https://huggingface.co/docs/transformers/main/en/main_classes/text_generation#transformers.GenerationMixin.compute_transition_scores)`函数。

**🔗** [`huggingface.co/spaces/joaogante/color-coded-text-generation`](https://huggingface.co/spaces/joaogante/color-coded-text-generation)

* * *

## 结论

我们探讨了几个非常有价值的工具和文章，它们试图将复杂的科技术语简化成易于理解的形式。我非常支持以互动、视觉化的方式来撰写和展示技术概念。这让我想起了我之前的一篇文章，该文章专注于介绍那些对标准机器学习概念提供直观解释的工具。

> [**Learn Machine Learning Concepts Interactively**](https://towardsdatascience.com/learn-machine-learning-concepts-interactively-6c3f64518da2)

本文突出显示的文章和工具旨在降低初学者和爱好者入门的门槛，使学习更加有趣和易于接触。我计划随着发现更多此类资源，不断更新这篇文章。此外，我欢迎并期待读者的建议。

* * *

访问我的 GitHub 仓库，可以方便地访问所有我的博客及其相应的代码。

> [**GitHub – parulnith/Data-Science-Articles: A collection of my blogs on Data Science and Machine…**](https://github.com/parulnith/Data-Science-Articles/tree/main?tab=readme-ov-file#tips--tricks)
