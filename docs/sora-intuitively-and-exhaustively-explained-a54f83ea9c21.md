# Sora – Intuitively and Exhaustively Explained

> 原文：[`towardsdatascience.com/sora-intuitively-and-exhaustively-explained-a54f83ea9c21`](https://towardsdatascience.com/sora-intuitively-and-exhaustively-explained-a54f83ea9c21)

### 视频生成 | 多模态建模 | OpenAI

!["Patchmaster" 由 Daniel Warfield 使用 MidJourney 创作。除非另有说明，所有图片均为作者所有。](img/72aae6ef7d57b2947c7a484436d7d1b4.png)

"Patchmaster" 由 Daniel Warfield 使用 MidJourney 创作。除非另有说明，所有图片均为作者所有。

在这篇帖子中，我们将讨论 OpenAI 的新一代视频生成模型 Sora。我们将从描述 Sora 构建的基础机器学习技术开始，然后讨论关于 Sora 本身的信息，包括 OpenAI 的技术报告及其相关推测。到文章结束时，你将有一个扎实的理解，了解 Sora（可能）是如何工作的。

![Sora 能够产生的视频质量示例。遗憾的是，由于版权问题，我无法包含实际的 Sora 生成的视频。此外，由于 Medium 的文件大小限制，我无论如何也无法包含高质量的视频。因此，我将提供 OpenAI 网站上视频的链接。此视频来自[这里](https://openai.com/sora?video=amalfi-coast)，实际代表的 Sora 视频可以在这里找到。](../Images/92a19948862f72a061330ead140e0642.png)

Sora 能够产生的视频质量示例。遗憾的是，由于版权问题，我无法包含实际的 Sora 生成的视频。此外，由于 Medium 的文件大小限制，我无论如何也无法包含高质量的视频。因此，我将提供 OpenAI 网站上视频的链接。此视频来自[这里](https://openai.com/sora?video=amalfi-coast)[(https://www.pexels.com/video/drone-footage-of-isola-del-garda-8441006/)](https://www.pexels.com/video/drone-footage-of-isola-del-garda-8441006/)，实际代表的 Sora 视频可以在这里找到。

**这对谁有用？** 对任何对生成式 AI 感兴趣的人。

**这篇帖子有多先进？** 这不是一篇复杂的帖子，但其中包含了很多概念，因此这篇文章可能会让经验不足的数据科学家感到 daunting。

**先决条件：** 没有先决条件，但一些机器学习经验可能会有所帮助。如果你感到困惑，可以自由地参考链接文章，或者文章末尾的推荐阅读。

## 定义 Sora

在我们深入理论之前，让我们从高层次上定义 Sora。

Sora 是一个生成文本到视频的模型。基本上，它是一个接受文本并输出视频的机器学习模型。

![Sora 所做概念图的示例。它接受文本并输出视频。此示例受实际 Sora 生成的视频启发，该视频可以在[这里](https://openai.com/sora?video=suv-in-the-dust)找到。](../Images/4f8a598a5f370ac37d4378207ff22878.png)

Sora 所做概念图的示例。它接受文本并输出视频。此示例受实际 Sora 生成的视频启发，该视频可以在[这里](https://openai.com/sora?video=suv-in-the-dust)找到。

我们必须首先解决理解 Sora 的第一个重要概念，即“扩散模型”，所以让我们从这方面开始。

## 扩散模型

为了创建扩散模型，AI 研究人员收集了大量图像并创建了它们的多个版本，每个版本都逐渐增加了更多的噪声。

![添加噪声的米老鼠图片。米老鼠的原始“蒸汽船威尔士”版本属于公有领域，因为它在 1929 年 1 月 1 日之前出版（或在美国版权局注册）。来源。](img/707ee7081d795fd8d4eeab7ab13d7175.png)

添加噪声的米老鼠图片。米老鼠的原始“蒸汽船威尔士”版本属于公有领域，因为它在 1929 年 1 月 1 日之前出版（或在美国版权局注册）。[来源](https://en.wikipedia.org/wiki/File:Steamboat_Willie_(1928)_by_Walt_Disney.webm)。

研究人员随后使用那些模糊的图像作为训练集，并试图构建可以去除研究人员添加的噪声的模型。

![扩散模型的建模目标；去除图像中的噪声。](img/0f26ad02ec32a11da570303c79725725.png)

扩散模型的建模目标是去除图像中的噪声。

一旦模型学会将噪声转换为图像，就可以使用它根据随机噪声生成新的图像。

![扩散模型被训练以生成多个图像的概念图。](img/de1cf3cf9275618b81e823a58ebee487.png)

扩散模型被训练以生成多个图像的概念图。

与仅处理图像不同，扩散模型是在带标题的图像上训练的。我们使图像逐渐变得模糊，告诉模型标题，并训练模型根据标题生成原始图像。

![扩散模型被训练根据标题生成图像的概念图。](img/e6baa934b43b8f0099db14b0bd0750e4.png)

扩散模型被训练根据标题生成图像的概念图。

这训练扩散模型根据文本生成新图像，允许用户输入自己的文本以生成定制图像。

![扩散模型生成新艺术作品的示意图。在经过训练后，这是由 MidJourney 生成的，它是在多种风格的大量图像上训练的。扩散模型输出的质量与其训练过的图像类型有很大关系。](img/36f67a4b326cc39a8670c4e3ef564f02.png)

扩散模型生成新艺术作品的示意图。在经过训练后，这是由 MidJourney 生成的，它是在多种风格的大量图像上训练的。扩散模型输出的质量与其训练过的图像类型有很大关系。

所以这就是扩散模型的核心思想；它们接收文本，并使用该文本将噪声转换为图像。Sora 使用一种名为“扩散变压器”的扩散模型变体，我们将在下一节中对其进行分解。

## 扩散变压器

扩散变压器是一种使用特定架构将噪声实际转换为图像的扩散模型。正如其名称所暗示的，它们使用“变压器”架构。

变压器最初被引入作为英语到法语翻译的语言模型，并从此迅速扩展到几乎所有的机器学习领域。

![变压器图。来源。我在另一篇文章中直观且详尽地介绍了变压器。](img/b72b247c09e9d18e401b11956fbcb551.png)

变压器图。[来源](https://arxiv.org/pdf/1706.03762.pdf)。我在另一篇文章中直观且详尽地介绍了变压器。[另一篇文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)。

GPT（即 ChatGPT）开创了“仅解码器”的变压器，这是对原始变压器的修改，有点像过滤器。你放进去东西，就得到东西。它是通过使用原始变压器的一个子组件，多次堆叠在一起来实现的。

![整个 GPT-1 模型。12 个解码层堆叠在一起。本质上，GPT 取变压器的一部分，将其变成一个大而复杂的过滤器，使其能够对输入进行复杂处理，并生成一些输出。来自我的 GPT 文章。来源](img/1a35c3ca33cfa3918ba3aa6d54c39b9b.png)

整个 GPT-1 模型。12 个解码层堆叠在一起。本质上，GPT 取变压器的一部分，将其变成一个大而复杂的过滤器，使其能够对输入进行复杂处理，并生成一些输出。[来自我的 GPT 文章](https://medium.com/towards-data-science/gpt-intuitively-and-exhaustively-explained-c70c38e87491)。[来源](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

在 GPT 成功之后，人们开始思考仅解码器变压器还能做什么。结果证明，答案有很多。变压器在许多不同的事情上都非常擅长。自然地，随着变压器成功，人们想知道如果尝试将它们用于扩散会发生什么。

![扩散变压器的概念图。可以将其视为一个非常复杂的过滤器，将噪声转换为图像。来源](img/3da3392cb6fb77e85ec759d8078d6b73.png)

扩散变压器的概念图。使用变压器，可以将其视为一个非常复杂的过滤器，将噪声转换为图像。[来源](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

结果令人震惊地好，使我们进入了稳定扩散和 MidJourney 等大规模和性能良好的图像生成工具的时代。

![作者使用 MidJourney 生成的各种图像](img/c9d0c6c59a1ec118a1820847fb237dbc.png)

作者使用 MidJourney 生成的各种图像

要理解扩散 Transformer，必须了解像 GPT 这样的仅解码器 Transformer。了解这一点将让我们对 Sora 的工作原理有所了解。让我们深入探讨。

## 仅解码器 Transformer（GPT）

仅解码器 Transformer 是扩散 Transformer 的关键前辈之一。

如果我们真的想了解关于 Transformer 的所有内容，我们会回到 [Attention Is All You Need](https://arxiv.org/pdf/1706.03762.pdf) 论文。我在另一篇文章中介绍了这篇论文：

> [**Transformer – 直观且详尽地解释**](https://towardsdatascience.com/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)

为了本文的目的，我们可以稍微跳前一点，看看 Transformer 的直接继任者：“生成预训练 Transformer”，该模型在论文《通过生成预训练改进语言理解》（[Improving Language Understanding by Generative Pre-Training](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)）中提出。我在本文中介绍了生成预训练 Transformer：

> [**GPT – 直观且详尽地解释**](https://towardsdatascience.com/gpt-intuitively-and-exhaustively-explained-c70c38e87491)

GPT 模型的基本思想是使用一部分 Transformer 来仅进行下一个单词的预测。真的，真的非常好。

![GPT 等模型的工作原理的概念图。它们基本上只是重复进行下一个单词的预测，以此来生成文本。](img/260b6863af887c31b6cb96c859f52274.png)

GPT 等模型的工作原理的概念图。它们基本上只是重复进行下一个单词的预测，以此来生成文本。

让我们从高层次上看看 GPT 的架构，以了解其内部工作原理。

首先，输入单词被“嵌入”和“编码”。基本上：

1.  **嵌入**：单词难以进行数学运算，但数字向量容易进行数学运算。因此，每个单词都被转换成表示该单词的一些向量。

1.  **编码**：Transformer 有时会混淆输入，因此通常会在向量中添加一些额外的信息，以便 Transformer 可以跟踪单词的顺序。这被称为“位置编码”。

![GPT 输入嵌入的概念图。每个单词有两个向量，一个用于单词本身，一个用于位置，这两个向量相加来表示每个单词。这些用于构建模型的输入。来源：我的 GPT 文章。](img/b17b76fd56f6e5ce36951cfc7cb98652.png)

GPT 输入嵌入的概念图。每个单词有两个向量，一个用于单词本身，一个用于位置，这两个向量相加来表示每个单词。这些用于构建模型的输入。[来源](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf) 来自我的 [关于 GPT 的文章](https://medium.com/towards-data-science/gpt-intuitively-and-exhaustively-explained-c70c38e87491)。

在输入设置完成后，真正的魔法发生了；自注意力。自注意力是一种机制，其中输入中的单词与其他输入中的单词相关联，允许模型构建整个输入的高度上下文化和抽象表示。

![多头自注意力，简而言之。该机制从数学上组合不同单词的向量，创建一个矩阵，该矩阵编码了整个输入的更深层次意义。来自我的关于 Transformer 的文章和来源](img/84a52e0f80375c98b380fcf38ae78745.png)

多头自注意力，简而言之。该机制从数学上组合不同单词的向量，创建一个矩阵，该矩阵编码了整个输入的更深层次意义。来自 [我的关于 Transformer 的文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb) 和 [来源](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

发生了一些其他的事情来保持事情的可教练性（我们稍后会介绍层归一化），然后这个过程一遍又一遍地发生。

![整个 GPT-1 模型。12 个这样的自注意力块堆叠在一起。来自我的 GPT 文章和来源](img/43800b218929be945c786aeb2b973ed4.png)

整个 GPT-1 模型。12 个这些自注意力块堆叠在一起。[来自我的 GPT 文章](https://medium.com/towards-data-science/gpt-intuitively-and-exhaustively-explained-c70c38e87491) 和 [来源](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

实际上，GPT 模型（这是一个仅解码器的 Transformer）通过在超级大的模型中一次又一次地与自己比较输入，非常擅长创建非常复杂的输入表示。

在 GPT 中是用来预测下一个单词的，但当然在 Sora 中我们关注的是图像。让我们看看视觉 Transformer，以了解这个过程是如何被采用来处理图像的。

## 视觉 Transformer (ViT)

视觉 Transformer 的核心思想实际上一旦你理解了 GPT 就非常简单。基本上，你不再提供单词作为输入，而是提供图像块作为输入。你不再要求模型预测下一个单词，而是要求它根据图像预测某些内容。

![视觉 Transformer 的概念图。它们被设计用来根据图像做某事。来源](img/5361fe9e4568234494e972a1086e9c91.png)

视觉 Transformer 的概念图。它们被设计用来根据图像执行某些操作。[来源](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

这个想法来源于里程碑论文[一张图片等于 16×16 个单词](https://arxiv.org/pdf/2010.11929.pdf)，该论文介绍了图像 Transformer 的一般概念。在那篇论文中，他们使用 Transformer 来观察图像并预测它们是狗、椅子还是其他什么。

![来自 Image is Worth 16x16 Words 论文的视觉 Transformer 的概念图。本质上，他们训练了一个 Transformer 来接收图像并预测图像中的内容。来源](img/624c5d0ceb0cfaf70706c73ad49a8924.png)

来自[Image is Worth 16×16 Words](https://arxiv.org/pdf/2010.11929.pdf)论文的视觉 Transformer 的概念图。本质上，他们训练了一个 Transformer 来接收图像并预测图像中的内容。[来源](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

在那篇论文中，他们基本上只是做了以下几步：

1.  将图像分割成块

1.  将这些块展平成向量

1.  添加了一些关于图像块来源的信息（位置编码）

1.  将这些向量通过一个 Transformer

1.  将输出放入密集神经网络，并预测图像中的内容。

![将上述步骤概念性地分解成图表。来源](img/15e5d6d350ec73ddbc238c0482f14dff.png)

将上述步骤概念性地分解成图表。[来源](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

当然，还有一些细节我略过了，我非常期待在某个时候单独介绍视觉 Transformer，但现在让我们看看视觉 Transformer 是如何从图像分类转变为在扩散环境中生成图像的。[来源](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

## 扩散 Transformer 背后的架构

现在我们已经了解了什么是 Transformer，以及图像是如何通过视觉 Transformer 应用于 Transformer 的，我们可以开始深入研究扩散 Transformer 的细节。

![扩散 Transformer。来源。](img/ef8941ce574b2b129cb0cc3752d4abe6.png)

扩散 Transformer。[来源](https://arxiv.org/pdf/2212.09748.pdf).

论文[可扩展的扩散模型与 Transformer](https://arxiv.org/pdf/2212.09748.pdf)是标志着 Transformer 在扩散模型中普及的里程碑论文。从最高层次来看，这篇论文结合了现有的视觉 Transformer 和扩散模型的思想，共同构建了一个利用 Transformer 的扩散模型。

![将扩散（在左侧）和 Transformer（在右侧）结合起来以创建扩散 Transformer。来源 1，来源 2](img/ef1671ac66f7f5345b08eb3b4ccdbb50.png)

将扩散（在左侧）和 Transformer（在右侧）结合起来，以创建扩散 Transformer。[来源 1](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)，[来源 2](https://arxiv.org/pdf/2212.09748.pdf)

从高层次思考这个问题，出现了两个关键问题：

1.  我们如何将提示信息输入到 Transformer 中，以便告诉 Transformer 我们想要它生成什么图像？

1.  我们如何让模型输出一个更不嘈杂的图像？

我计划在未来的文章中单独介绍扩散 Transformer。现在，让我们从高层次来探讨这些问题，以便我们能够建立理解 Sora 所需的直觉。

### 我们如何将提示信息输入到 Transformer 中，以便告诉 Transformer 我们想要它生成什么图像？

在将提示信息注入 Transformer 方面，有各种可能的方法，它们都有相同的目标；以某种方式将一些文本，如“一张有猫脸的冰棍图片”注入到模型中，以便我们得到相应的图像。

![使用文本控制扩散 Transformer 的概念图。在文献中这被称为“分类器指导”](img/344c6a04df4afde4c485da16303a5cf0.png)

使用文本控制扩散 Transformer 的概念图。在文献中这被称为“分类器指导”

[可扩展的 Transformer 扩散模型](https://arxiv.org/pdf/2212.09748.pdf)这篇论文涵盖了三种将文本注入扩散过程的方法：

![将图像和文本混合的三个可能方法，以允许扩散 Transformer 基于噪声生成图像。来源。](img/7375efd9269b0d98fe22a9a2a0d8e079.png)

将图像和文本混合的三个可能方法，以允许扩散 Transformer 基于噪声生成图像。[来源](https://arxiv.org/pdf/2212.09748.pdf)。

显然，我们可以直接将图像数据和文本数据都表示为一系列向量。我们可以将所有这些作为输入传递，并尝试让模型输出一个更不嘈杂的图像。

![DiT 块与上下文条件概念图。即仅将文本和图像信息在输入处组合在一起。](img/63b26563580b50cf430ab92c7582d3af.png)

DiT 块与上下文条件概念图。即仅将文本和图像信息在输入处组合在一起。

这是最简单的方法，但性能也最差。在各个领域的研究表明，在模型的各个层次上混合重要信息比仅仅将所有内容都放在开始处并希望模型自行整理要好。

另一种方法，它受到其他多模态问题灵感的启发，是在各种步骤中逐步使用交叉注意力将文本条件注入视觉 Transformer。

![DiT 与交叉注意力概念图](img/7af0d9afa57669884c8eed78f047f0fe.png)

DiT 与交叉注意的概念图

我们不会深入探讨交叉注意的工作原理（我在[Flamingo](https://medium.com/towards-data-science/flamingo-intuitively-and-exhaustively-explained-bf745611238b)的文章中深入探讨了交叉注意，该文章还涉及对齐图像和文本）。基本上，与自注意力中输入与自身相关联不同，交叉注意使用两个不同的输入做同样的事情，允许模型根据两个输入创建一个高度情境化和抽象的表示。

这是一个完全可接受的策略，允许文本和图像信息在模型的各个点亲密互动。这也非常昂贵；注意力机制并不便宜，虽然这是一个高性能的策略，但它需要高昂的成本。

第三个选项，[Scalable Diffusion Models with Transformers](https://arxiv.org/pdf/2212.09748.pdf) 论文中使用的是 adaLN-Zero。

![adaLN-Zero 扩散变换器的概念图](img/ef04164c4577f262d7eb699be643fd9f.png)

adaLN-Zero 扩散变换器的概念图

adaLN-Zero 允许文本以非常高效的方式与图像信息互动，仅利用少量参数来控制图像和文本数据之间的交互。

在变换器内部有这些被称为“层归一化”的块。我在我的[变换器文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)中详细讨论了它们。对于我们来说，我们可以简单地认为它们是偶尔取变换器内值的幅度，并将它们恢复到合理的水平。

![层归一化（或，层归一化）的概念图。它将变换器内部的抽象值，这些值可能已经偏离到一些奇怪的分布中，并恢复到平均值为零和标准差为 1。](img/a04d5a9f00afe5d7573621705dd741b0.png)

层归一化（或，层归一化）的概念图。它将变换器内部的抽象值，这些值可能已经偏离到一些奇怪的分布中，恢复到平均值为零和标准差为 1。

在机器学习中，拥有超级大和超级小的值以及疯狂的分布可能会带来问题，我在我的[关于梯度的文章](https://medium.com/towards-data-science/what-are-gradients-and-why-do-they-explode-add23264d24b)中谈到了这一点。层归一化通过做两件事帮助将事物恢复到合理的阈值：将平均值恢复到零，并将标准差恢复到 1。

adaLN 的想法是，如果某些分布不返回零均值或一标准差怎么办？如果模型能够以某种方式控制 c 分布的宽度或狭窄度呢？这正是 adaLN 所做的；它允许模型根据文本输入学习控制模型内值分布。AdaLN 还有一个缩放因子，允许 adaLN 控制某些块的影响程度。

![adaLN 允许文本从变压器内部控制分布的概念图](img/f3b7c04d2d6285b826d7f546f6d295f0.png)

adaLN 允许文本从变压器内部控制分布的概念图

因此，adaLN 不像交叉注意力那样使用大量的参数，而是使用三个：均值、标准差和缩放（以及文本编码器中的参数）。

变压器使用跳跃连接，这允许将旧数据与新数据结合；这是一种已被证明可以提高大型模型性能的策略。通过允许文本在添加跳跃连接之前调整信息的重要性，adaLN 有效地让文本决定某个操作对数据贡献多少。

![来自我的关于变压器的文章。跳跃连接将新信息与旧信息结合。变压器执行很多复杂的操作。重新引入旧数据以引入更旧和更不抽象的数据可能很有用。当然，在 Sora 中，这些向量并不对应于单词，而是对应于图像中的块。adaLN 中的缩放因子允许模型控制这种混合发生的程度。](img/e0611392f4f60905e47ecc0fbbc684cb.png)

来自我的[关于变压器的文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)。跳跃连接将新信息与旧信息结合。变压器执行很多复杂的操作。重新引入旧数据以引入更旧和更不抽象的数据可能很有用。当然，在 Sora 中，这些向量并不对应于单词，而是对应于图像中的块。adaLN 中的缩放因子允许模型控制这种混合发生的程度。

[可扩展的 Transformer 扩散模型](https://arxiv.org/pdf/2212.09748.pdf) 这篇论文不推荐 adaLN，而是推荐 "adaLN-Zero"。这里唯一的真正区别在于初始化。一些研究表明，在训练开始时将某些关键值设置为零可以提高性能。

在这个例子中，所有参数的缩放值都初始化为零，这意味着在训练开始时，模型什么都不做。唯一允许数据通过的是跳跃连接。

![当 adLN-Zero 开始训练时，尺度参数α（alpha）被初始化为零。实际上，这会禁用所有模块，意味着变换器在训练开始时直接将输入传递到输出。](img/d8551ffa50cc0615af8bbdd94c1d2545.png)

当 adLN-Zero 开始训练时，尺度参数α（alpha）被初始化为零。实际上，这会禁用所有模块，意味着变换器在训练开始时直接将输入传递到输出。

这实际上阻止了模型做任何事情，意味着模型必须学习激活某些模块可以提高性能。这是一种温和的方式，让模型慢慢学习微妙的关系，而不是立即被大量的噪声淹没。我的[关于 flamingo 的文章](https://medium.com/towards-data-science/flamingo-intuitively-and-exhaustively-explained-bf745611238b)，它定义了视觉语言建模的当前最佳状态，讨论了与图像对齐的类似概念。

将这一点回到本文的主题 Sora；OpenAI 在他们的模型细节上变得越来越神秘。无法确定他们采用了这三种方法中的哪一种，或者是否使用了某种新的方法，或者方法的混合。根据学术界现有的知识，他们可能使用类似于 adaLN-Zero 的东西，也许还有一些交叉注意力。

![adaLN-Zero 在基于可扩展扩散模型与变换器的论文中优于所有其他策略。](img/5508f64de8fdd48ea4a2ed97c318b8b1.png)

根据可扩展扩散模型与变换器的论文，adaLN-Zero 优于所有其他策略。

### 我们如何让模型输出一个不那么嘈杂的图像？

好的，现在我们了解了视觉变换器如何让文本影响模型。但视觉变换器实际上是如何减少图像中的噪声的呢？

![扩散变换器（DiT）的示意图。来源。](img/c924aed77edcd9293ac62e59bea16521.png)

扩散变换器（DiT）的示意图。[来源](https://arxiv.org/pdf/2212.09748.pdf)。

天真地讲，如果你在构建类似扩散变换器的东西，你可能会要求它每次都去除一点噪声。

![训练扩散变换器的一种天真方法。输入一个噪声图像，并期望得到一个稍微不那么嘈杂的输出。](img/e50e23d353a2f46a5f38509b547d0266.png)

训练扩散变换器的一种天真方法。输入一个噪声图像，并期望得到一个稍微不那么嘈杂的输出。

然后，你可以不断地将图像传递进去，以制作一个不那么嘈杂的图像。

![如果扩散变换器被天真地训练，它可能会如何对去噪图像进行操作。](img/ef3bae143b70dc7574d4798b2350190a.png)

如果一个扩散变换器被天真地训练，它可能会如何对去噪图像进行操作。

从本质上讲，这正是扩散变换器所做的事情，但在实际尖端扩散变换器中采用了这种方法的一些微妙的变化。

首先，扩散变换器在图像中不起作用，而是在“潜在图像嵌入”中工作。基本上，如果你尝试直接对像素进行扩散，这将非常昂贵。

![很容易忘记单张图像中包含的信息量有多大。在现代图像中，你必须放大很多才能看到单个像素。这张图像本身就包含了总共 5,468,400 个像素。考虑到大型模型，其训练成本高达数百万美元，但参数量仍然以万亿计，拥有 540 亿参数的输入似乎是一个很大的要求。此外，请注意，当你放大到像素级别时，图像中有大量的冗余信息。](img/f5a3082bebd2fe30a01624432f081ab8.png)

很容易忘记单张图像中包含的信息量有多大。在现代图像中，你必须放大很多才能看到单个像素。这张图像本身就包含了总共 5,468,400 个像素。考虑到大型模型，其训练成本高达数百万美元，但参数量仍然以万亿计，拥有 540 亿参数的输入似乎是一个很大的要求。此外，请注意，当你放大到像素级别时，图像中有大量的冗余信息。

如果我们能够通过将图像压缩成一个包含所有重要信息的表示来消除图像中的冗余信息，那会怎么样？然后我们可能以某种方式对那个压缩进行扩散，然后解压缩以生成最终的模型。

![一个扩散变换器在压缩前和压缩后的概念图。](img/623ede70d2892c65a8cf99de687e7e39.png)

一个扩散变换器在压缩前和压缩后的概念图。

这正是“潜在扩散模型”中发生的事情，Sora 几乎可以肯定就是这样的。潜在扩散模型使用一种称为自动编码器的模型，这些网络被训练在通过信息瓶颈后压缩并重建图像，以尽可能少的信息损失。基本上，自动编码器被迫将输入拟合到一个很小的空间，然后重新构建那个小东西回到原始状态。将输入转换为压缩的东西称为“编码器”，将压缩转换为输出的东西称为“解码器”。

![一个自动编码器的概念图。它们被给了一堆图像，并训练以尽可能少的信息损失来编码和解码这些图像。因此，自动编码器被训练来压缩和解压缩图像。](img/724c5182e4f97023140c9d915dbab98b.png)

自动编码器的一个概念图。它们被给了一堆图像，并训练以尽可能少的信息损失来编码和解码这些图像。因此，自动编码器被训练以压缩和解压缩图像。

扩散模型实际上是在图像的压缩表示上工作的，而不是在图像本身上做扩散。一旦完成去噪，它就只是解压缩图像。这种图像的压缩版本通常被称为“潜在”，这就是为什么扩散变换器的图示中用“潜在”而不是“图像”作为输入和输出的原因。

扩散变换器还有很多细节。扩散变换器的输出“Σ”是什么？为什么图中的输出说是“噪声”而不是“图像”？等等。我将在专门的文章中介绍扩散变换器，但现在我们已经了解了足够多的内容，可以最终探索 Sora。

## Sora 架构（可能是）

一旦你对扩散变换器有了扎实的理解，Sora 的核心思想就相当简单。我们对 Sora 的了解并不多，除了 OpenAI 发布的那些，但我们可以看看一些类似的论文来尝试理解底层可能发生的事情。

基本上，Sora 不是像传统的扩散变换器那样输入噪声图像并输出图像，而是输入噪声视频并输出视频。

![Sora 的概念图。它接收一系列噪声图像，并输出一系列图像作为视频。](img/d1f8d51fee2054cafd8f4a228b998ad2.png)

Sora 的概念图。它接收一系列噪声图像，并输出一系列图像作为视频。

我相信 OpenAI 的团队在其中加入了一些秘密配方，但从基本层面来看，图像或视频上的扩散之间的唯一重大区别在于补丁处理。它不是将图像转换为一系列向量，而是

![文章早期的一个补丁处理的概念图。回想一下，每个补丁都添加了位置信息，这样变换器就知道补丁来自哪里。](img/dd3d86410a964d2f9045b750f0c146d5.png)

文章早期的一个补丁处理的概念图。回想一下，每个补丁都添加了位置信息，这样变换器就知道补丁来自哪里。

Sora 将视频转换为一系列向量

![Sora 处理视频的概念图。从高层次来看，它与扩散变换器处理图像的方式非常相似，只是多了一个需要考虑的额外维度。灵感来源于 Sora 网站上的图。](img/ba9980a40585c0d8a7d4ef7271dc11cb.png)

Sora 处理视频的概念图。从高层次来看，它与扩散变换器处理图像的方式非常相似，只是多了一个需要考虑的额外维度。灵感来源于 Sora 网站上的一张[图](https://images.openai.com/blob/1d2955dd-9d05-4f33-b346-be531d2a7737/figure-patches.png?trim=0,0,0,0&width=2000)。

实际上，他们可能需要做一些额外的工作才能使这真正工作。回想一下，我们需要将空间信息注入到图像中，这样扩散变换器就不会失去信息来源的跟踪。Sora 可能需要在每个补丁上添加另一个向量，该向量描述了补丁在视频中的存在时间，以及图像中的位置。

![Sora 似乎需要将不仅图像位置，还要时间信息注入到每一张图像中。实际上，这可能是通过添加一些位置向量类似地完成的，Sora 可能只是使用两个向量而不是一个。](img/0761ccaa499cce4dbcff5815efd86c82.png)

Sora 似乎需要将不仅图像位置，还要时间信息注入到每一张图像中。实际上，这可能是通过添加一些位置向量类似地完成的，Sora 可能只是使用两个向量而不是一个。

他们可能还必须使用一种特殊的编码策略，该策略适用于多个宽高比。正如他们在 Sora 技术报告中提到的，裁剪不是训练模型的好方法，因为模型会学习生成奇怪的区域。

![当 Sora 在任意裁剪的视频上训练时，它会学习到奇怪的构图，导致视频输出质量差。受到一个例子启发，其中 Sora 的一个版本是在裁剪的视频上训练的（[链接](https://cdn.openai.com/tmp/s/sampling_4.mp4)），以及一个在训练过程中没有裁剪视频的例子（链接）。](../Images/a81cdd02b60e9651f3f122e51b3c7438.png)

当 Sora 在任意裁剪的视频上训练时，它会学习到奇怪的构图，导致视频输出质量差。受到一个例子启发，其中 Sora 的一个版本是在裁剪的视频上训练的（[链接](https://cdn.openai.com/tmp/s/sampling_4.mp4)），以及一个在训练过程中没有裁剪视频的例子（链接）。

因此，他们可能进行了一些特殊操作，使潜在编码器和解码器对宽高比具有鲁棒性。具体他们是如何做到的，我不确定，但他们可能可以利用一些现有的解决方案。查看我的[Flamingo 文章](https://medium.com/towards-data-science/flamingo-intuitively-and-exhaustively-explained-bf745611238b)，其中描述了“Preceiver Resampler”，这是一种旨在将任意大小的输入压缩到固定输入大小的注意力机制。

![一个感知器重采样器在作用中的概念图。感知器重采样器使用图像来过滤固定数量的标记。可能也会进行类似的操作，以使不同宽高比的视频工作。来自我的 Flamingo 文章。图片来源。](img/3138566f29692e13f7baaf5c8f55084a.png)

一个感知器重采样器作用的概念图。感知器重采样器使用图像来过滤固定数量的标记。可能还会进行类似操作，以使不同宽高比的视频工作。请参阅我的[关于 Flamingo 的文章](https://medium.com/towards-data-science/flamingo-intuitively-and-exhaustively-explained-bf745611238b)。图像[来源](https://arxiv.org/pdf/2204.14198.pdf)。

在新颖性方面，Sora 并不是唯一尝试以这种方式解决视频生成的模型。[Lumiere，由 Google](https://lumiere-video.github.io/)，使用卷积网络做类似的事情。

![由 Lumiere 生成的视频。来源](img/864931787638bc438da187cbb96d9817.png)

由 Lumiere 生成的视频。[来源](https://lumiere-video.github.io/)

以及[Google 的 W.A.L.T](https://arxiv.org/pdf/2312.06662v1.pdf)，使用变压器做类似的事情。

![由 W.A.L.T 生成的视频。来源](img/910f83c5e78665e4dd2fd7b5eb57a25f.png)

由 W.A.L.T 生成的视频。[来源](https://walt-video-diffusion.github.io/)

## 那么，他们是如何做到所有那些酷炫的事情的？

在 Sora 演示中发生了一些相当酷的事情。他们是如何仅使用普通的变压器实现这些尖端效果的？

OpenAI 的团队展示了 Sora 在几种类型的用例中运行。让我们看看一些示例，了解 Sora 如何通过巧妙的输入条件实现各种酷炫的功能。当然，我们不知道 Sora 是否确实是这样工作的；这只是一个有根据的猜测。

### 视频生成

这是我们整篇文章一直在讨论的用例。您给模型提供一堆噪声，描述您想要的某些视频，然后 Sora 尝试构建该视频。

![](img/c64f531ec148cfcbc11663aa1a2d1929.png)

### 动画图像

您不必向 Sora 提供一堆噪声，您也可以向 Sora 提供一个图像，然后是一堆噪声。

![](img/a4d2a72de2590f098c4f003e7144187f.png)

然后，如果您要求 Sora 去除噪声，并保留整个扩散过程中的第一张图像，后续帧将自然会尝试尊重第一帧中的信息。因此，Sora 能够通过其工作方式产生动画图像，这基本上是一个副产品。

在这里可以看到一个示例 [这里](https://openai.com/research/video-generation-models-as-world-simulators#:~:text=Animating%20DALL%C2%B7E%20images,images.).

### 扩展视频

与前面的示例类似，您可以将一系列图像放入模型的输入中，周围有噪声

![](img/8c3398ab6bc0aec4388462e1426f8a6e.png)

然后，与图像动画类似，该模型将自然会尝试解决噪声，以便与提供的输入视频一起工作。视频不必在开头。视频可以在开头、结尾或中间的某个地方，周围有噪声。以下是一个视频结论的多个生成开头的示例：

在这里可以看到一个示例 [这里](https://openai.com/research/video-generation-models-as-world-simulators#:~:text=Extending%20generated%20videos,the%20same%20ending.).

### 连接视频

如果我们在两个视频之间添加噪声，模型将自然会尝试重建一个尊重所有周围视频的视频。

![](img/0f56154fed4c9db29329a9a222db8a33.png)

这允许有各种各样的酷炫用例，比如无限循环和混合视频。

在这里可以看到一个示例 [这里](http://Connecting) 连接视频 我们还可以使用 Sora 在两个输入视频之间逐渐插值，在主题和场景构图完全不同的视频之间创建无缝过渡。在下面的示例中，中间的视频在左侧和右侧的对应视频之间进行插值。

### 图像生成

你只需要求模型构建一个包含一个帧的视频，从而有效地将模型转变为典型的图像生成模型。

![](img/5d8552ad56b2668a23ffeb039113d82b.png)

在这里可以看到一个示例 [这里](https://openai.com/research/video-generation-models-as-world-simulators#:~:text=Image%20generation%20capabilities,to%202048x2048%20resolution.).

### 模拟

作为理解事件随时间推移的自然产物，Sora 表现出模拟复杂过程的能力，比如玩游戏或与世界互动。这似乎是拥有一个庞大的模型理解大量视频的涌现现象，这是有道理的。

在这里可以看到一个示例 [这里](https://openai.com/research/video-generation-models-as-world-simulators#:~:text=Emerging%20simulation%20capabilities,three%2Ddimensional%20space.).

## 结论

就这样！首先，我们从高层次上介绍了 Sora 的理念。然后我们探讨了 Sora 的关键组件，并最终形成了对基于变换器的扩散模型的工作理解。然后我们探讨了 Sora 很可能如何利用基于变换器的扩散模型的思想来使其适用于视频；主要是通过添加时间作为维度，以及空间。最后，我们回顾了一些 Sora 的演示，并探讨了它们在底层可能的工作方式。

请继续关注未来的文章。我最近经历了一次职业转变，希望这能让我更频繁地发布内容。我非常期待很快就能更深入地探讨扩散变换器。

## 关注更多！

我描述了机器学习领域的论文和概念，着重于实用和直观的解释。

> [**每当丹尼尔·沃菲尔德发布时获取电子邮件**](https://medium.com/@danielwarfield1/subscribe)

![意料之外，总是感激。通过捐赠，您让我能够将更多的时间和资源投入到更频繁、更高品质的文章中。了解更多](img/863a3e49c88c8c9aa5c77d0f24d3b84d.png)

没有预料到，总是受到赞赏。通过捐赠，您让我能够将更多的时间和资源投入到更频繁、更高品质的文章中。[了解更多](https://www.buymeacoffee.com/danielwarfield)

**归属权：** 本文档中的所有图像均由 Daniel Warfield 创作，除非另有说明。您可以在非商业用途中使用本帖中的任何图像，只要您引用本文，[`danielwarfield.dev`](https://danielwarfield.dev/)，或两者都引用。如有需要，我还提供了我的作品的许可证。

## 进一步阅读

按照与本文内容的关联性和重要性排序。

> [**Transformer – 直观且全面解释**](https://towardsdatascience.com/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)
> 
> 在这篇帖子中，您将了解 Transformer 架构，这是几乎所有尖端大型语言模型架构的核心。我们将从一些相关自然语言处理概念的简要历史开始，然后逐步介绍 Transformer，揭示其工作原理。
> 
> [**GPT – 直观且全面解释**](https://towardsdatascience.com/gpt-intuitively-and-exhaustively-explained-c70c38e87491)
> 
> 在本文中，我们将探讨 OpenAI 的 GPT 模型的演变。我们将简要介绍 Transformer，描述导致第一个 GPT 模型的 Transformer 变体，然后我们将逐步介绍 GPT1、GPT2、GPT3 和 GPT4，以构建对最先进技术的完整概念理解。
> 
> [**Flamingo – 直观且全面解释**](https://towardsdatascience.com/flamingo-intuitively-and-exhaustively-explained-bf745611238b)
> 
> 在本文中，我们将讨论 Flamingo，这是“多模态建模”领域的里程碑论文。
> 
> 首先，我们将定义“多模态模型”为一种能够理解多种类型数据的机器学习模型类别。然后，我们将简要探讨图像分类和文本生成领域的里程碑论文，接着描述 Flamingo 如何结合这些技术，在包含图像和文本的使用案例中实现最先进的性能。
