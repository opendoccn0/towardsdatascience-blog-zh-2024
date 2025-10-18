# 向 Mamba 状态空间模型迈进：针对图像、视频和时间序列

> 原文：[`towardsdatascience.com/towards-mamba-state-space-models-for-images-videos-and-time-series-1e0bfdb5933a`](https://towardsdatascience.com/towards-mamba-state-space-models-for-images-videos-and-time-series-1e0bfdb5933a)

![图片由 Sascha Kirch 提供](img/347108a027162c8cda1dc38937b5affa.png)

图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供

> 这是我的新多部分系列 [🐍 向 Mamba 状态空间模型迈进：针对图像、视频和时间序列](https://medium.com/@SaschaKirch/list/mamba-state-space-models-for-images-videos-and-timeseries-861ae0ad08fb) 的第一部分。

Mamba 是否是你所需要的全部？当然，人们长期以来一直认为，2017 年由 A. Vaswani 等人提出的 Transformer 架构[《注意力即一切》（Attention is all you need）](https://arxiv.org/abs/1706.03762) 是如此。毫无疑问，Transformer 多次彻底改变了深度学习领域。其通用架构可以轻松适应各种数据模态，如文本、图像、视频和时间序列，而且似乎你向 Transformer 投入的计算资源越多，它的性能就越好。

然而，Transformer 的注意力机制有一个主要的缺点：它的复杂度为 *O(N²)*，这意味着它与序列长度成二次方关系。这意味着输入序列越大，所需的计算资源就越多，使得处理长序列往往变得不可行。

❓ 问题是：我们能否做得更好？有没有一种方法可以在保持性能的同时减少 *O(N²)* 的复杂度？这个新架构会是什么样子？

🏊‍♂️ 加入我，一起参与这个关于 Mamba 状态空间模型的系列深入探讨，我们将发现为什么 Mamba 是许多应用和数据模态的一个有趣的新通用方法。

* * *

## 概述

1.  这个系列是关于什么的？

1.  我们为什么需要一个新模型？

1.  结构化状态空间模型

1.  Mamba 即将到来

1.  视觉 Mamba – Mamba 在图像上的应用

1.  VideoMamba – 理解视频

1.  MambaMixer – 为通道添加选择性

1.  Mamba-2 – 缩小注意力和 SSMs 之间的差距

1.  结论

1.  进一步阅读和资源

* * *

## **1. 这个系列是关于什么的？**

显然，它全部关于 Mamba，这个据说要取代强大的 Transformer 的模型！但是它是如何工作的？论文中没有提到的细节是什么？以及你是如何处理所有不同类型的数据模态的？在这个系列的文章中，你将找到对这些问题的答案。

明确地说，在 **第一部分** 中，我们将通过理解 RNN 和 Transformer 的优缺点来启动这个系列，以激发对新架构的需求。此外，我还将介绍这个系列的所有后续部分，介绍许多基于 Mamba 成功的最近的研究论文。

在 **第二部分** 中，我们将探讨结构化状态空间模型 (SSM)，它们为 Mamba 提供了基础。我们将发现，虽然它们解决了 *O(N²)* 复杂性问题，但其他障碍也随之出现，例如如何处理长距离依赖以及如何提高它们的性能。我们在 **第三部分** 中介绍 Mamba，并看看它如何形成一个训练快、推理快且在某些应用中甚至优于强大 Transformer 的新通用架构。

**在未来的道路上**，我们将深入研究像 [Vision Mamba](https://arxiv.org/abs/2401.09417)、[VideoMamba](https://arxiv.org/abs/2403.06977)、[MambaMixer](https://arxiv.org/abs/2403.19888v1) 和 [Mamba-2](https://arxiv.org/abs/2405.21060) 这样的最新研究论文，看看 Mamba 如何扩展到各种数据模态，如图像、视频和时间信号，以及它是如何不断改进的。

> [**图像、视频和时间序列的 Mamba 状态空间模型**](https://medium.com/@SaschaKirch/list/861ae0ad08fb)

* * *

## 2. 为什么我们需要一个新的模型？

为了理解新模型架构的需求，让我们快速看一下我们最近拥有的两个最突出的序列模型：Transformer 和循环神经网络 (RNN)：

![Image 1：Transformer、RNN 和我们希望找到的新模型架构的特性。图片由 Sascha Kirch 提供](img/1e3348fb99168cbba0ed098c59079a5b.png)

Image 1：Transformer、RNN 和我们希望找到的新模型架构的特性。图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供。

最终，我们的目标是拥有一个训练速度快、推理速度快、内存占用小且能够访问序列中其他样本的所有相关数据的模型（不是更多也不是更少）。

让我们在非常高的层面上比较一下 RNN 和 Transformer：

![Image 2：RNN 和 Transformer 的高层次抽象工作方式的比较。图片由 Sascha Kirch 提供](img/40f98628f259a7437d14398882f5e6a4.png)

Image 2：RNN 和 Transformer 的高层次抽象工作方式的比较。图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供。

### 2.1 深入了解 RNN

在 RNN 中，输入 *x* 通过隐藏状态 *h* 传播以获得输出 *y*。请注意，输出 *y[t]* 只依赖于隐藏状态 *h[t]* 和当前输入 *x[t]*，并且进一步注意当前隐藏状态 *h[t]* 依赖于前一个隐藏状态 *h[t-1]* 和当前输入 *x[t]*。这有以下含义：

1.  过去输入样本只能通过压缩过去数据点信息的隐藏状态访问，并且必须使用新的输入更新每个新样本。

1.  我们只能访问过去的样本。

1.  无论输入长度如何，每个输出的计算次数保持不变，总计算量与输入序列长度成线性比例。

RNNs 由于 **3** 而在推理时速度快，但由于 **1** 和 **2** 无法在训练期间并行化。特别是状态的高压缩可能会限制 RNN 相比 Transformer 的性能。由于压缩，当考虑到长序列以及状态需要通过基于梯度的算法进行训练时，可能会丢失有价值的信息，这可能导致梯度消失等困难。

### 2.2 关于 Transformer 的思考？

在 Transformer 中，输入序列中的每个样本直接关注自身以及序列中的其他所有样本。在一个包含 *N* 个样本的序列中，每个样本都会计算一个分数，表示它关注其他样本的程度，这就是 *O(N²)* 复杂性的原因。这意味着（对于标准的注意力机制）：

1.  不同样本之间完全没有压缩，状态的大小为 *NxN*。

1.  每个样本可以同时关注先前和未来的样本。

1.  如果我们进行自回归采样（例如，预测下一个单词），我们需要重新计算所有注意力图以考虑新的样本。

尤其是第 **2** 点是我们能够在训练期间很好地并行化 Transformer 的原因，而第 **1** 点则是其预测性能如此之好的原因。你可以通过这种蛮力方法来解决几乎每一个问题，即让所有事物都关注所有事物，让 Transformer 找出它应该关注什么以提升其性能。由于没有压缩，不难想象我们也会浪费大量资源去计算一些无关紧要的事情。

**❓ 问题在于我们如何才能兼得鱼与熊掌？快速训练、快速采样以及内存效率。**

🤔Mamba 是否有可能实现这一点？

## 3. 结构化状态空间模型

> 本系列第二部分的入门指南

让我们从基础知识开始。Mamba 建立在利用状态空间模型进行深度学习理念之上。状态空间模型，正如在系统理论中所知，描述了输入信号通过具有状态的系统传播与产生的输出信号之间的关系。

![图像 3：连续时间状态空间模型的框图。图片由 Sascha Kirch 提供。](img/199fa793601562dc676f84c29e98bf7a.png)

图像 3：连续时间状态空间模型的框图。图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供。

由于在计算机上我们处理的是离散数据，我们需要对状态空间模型进行离散化。拥有离散状态空间模型后，我们可以揭示两种不同的表示：循环表示和卷积表示。这两种表示是相等的，因为标准的 SSM 是线性时不变（LTI）系统。

![图像 4：状态空间模型的不同表示。图片由 Sascha Kirch 提供。](img/b8e552f8bacb5943542562fde1f398d4.png)

图像 4：状态空间模型的不同表示。图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供。

我们可以利用这种对偶性，可以使用循环表示进行推理，使用卷积表示进行训练。这意味着推理时间与序列长度成线性关系，而我们可以利用现代硬件加速器高效地训练模型。

> *👉* 第二部分将包含的内容：
> 
> 我们将更深入地探讨状态空间模型的公式化和状态方程。我们将继续进行离散化，揭示 SSM 的不同表示。然后我们转换方向，发现如何使用 HiPPO 框架解决长距离依赖，最后达到 S4 模型，即结构化状态空间序列模型，这是通往 Mamba 的重要里程碑。我们还将讨论为什么我们甚至关心涉及矩阵的结构。
> 
> [**结构化状态空间模型可视化解释**](https://towardsdatascience.com/structured-state-space-models-visually-explained-86cfe2757386)

* * *

## 4. 马 amba 的到来

> 本系列第三部分的入门指南

使用 S4（结构化状态空间序列模型），我们最终得到了一个可训练的状态空间模型，其推理时间与输入序列的长度成线性关系，并且可以利用卷积表示高效地进行训练。不仅如此，它还显示出与强大的 Transformer（至少在所展示的实验中）相比的优越性能。

S4 是一个线性系统，我们利用它来在表示之间切换，但这也是它的最大弱点。由于矩阵是时间不变的，每个输入样本都被同等对待。这是一个很大的限制，因为我们可能希望对重要的输入进行不同的处理，或者可能忽略不相关的输入。

![图像 5：选择性状态空间模型中涉及的矩阵的详细视图。图片由 Sascha Kirch 提供。](img/4f5bfd6f3e83390eb0e899edc8f4504a.png)

图像 5：选择性状态空间模型中涉及的矩阵的详细视图。图片由[Sascha Kirch](https://medium.com/@SaschaKirch)提供。

Mamba 正是这样做的：它使涉及的矩阵变得时间可变，以引入我们想要的选择性。因此，我们现在有一个时变系统，我们不能再使用卷积表示了，因此我们失去了快速高效训练的可能性。

Mamba 通过进一步引入选择性并行扫描来解决这一问题，这是一种结合内核融合、并行关联扫描和梯度重计算的技术，以加快模型的训练速度。

它进一步展示了一个通用架构，即 Mamba 块，就像 Transformer 块一样，可以堆叠在一起构建深度网络。

![图像 6：Mamba-Block 的详细框图。图片由 Sascha Kirch 提供。](img/571664c5c71c3ed845b9bb4863256dc9.png)

图像 6：Mamba-Block 的详细框图。图片由[Sascha Kirch](https://medium.com/@SaschaKirch)提供。

> *👉* 第三部分将包含的内容：
> 
> 我们将讨论 Mamba 的选择机制，并看看这对涉及矩阵的维度有何影响。我们还将深入了解选择并行扫描，揭示内核融合、并行关联扫描和梯度重新计算背后的原理。此外，我们将了解 Mamba 块，并展示模型实际训练的权重隐藏在哪里以及它们具有哪些维度（坦白说，这让我花了不少时间才理解）。
> 
> [**Mamba 即将到来：选择性状态空间模型**](https://towardsdatascience.com/here-comes-mamba-the-selective-state-space-model-435e5d17a451)
> 
> [**每当 Sascha Kirch 发布时都收到电子邮件 🚀** _ 每当 Sascha Kirch 发布时都收到电子邮件 🚀 想了解更多关于深度学习或只是保持最新…medium.com](https://medium.com/@SaschaKirch/subscribe)

* * *

## 5. 视觉 Mamba – 将 Mamba 应用于图像

> 本系列第四部分的入门指南

由于有了新的序列建模通用架构 Mamba 块，历史开始重演。就像通过引入 [视觉变换器 (ViT)](https://arxiv.org/abs/2010.11929) 将 Transformer 应用于图像一样，Mamba 被应用于图像，产生了视觉 Mamba（Vim）。

![图 7：比较 ViT-视觉变换器和 ViM-视觉 Mamba 模型。图片来自 A. Dosovitskiy 等人和 L. Zhu 等人，由 Sascha Kirch 注释。](img/d6f1ce780ef0dbc732121e57fe1120c7.png)

图 7：比较 ViT-视觉变换器和 ViM-视觉 Mamba 模型。图片来自 [A. Dosovitskiy 等人](https://arxiv.org/abs/2010.11929) 和 [L. Zhu 等人](https://arxiv.org/abs/2401.09417)，由 [Sascha Kirch](https://medium.com/@SaschaKirch) 注释。

视觉 Mamba 旨在使用 Mamba 状态空间模型定义一个新的通用视觉骨干。

要将图像表示为序列，因为毕竟 Mamba 仍然是一个序列到序列的模型，它被分割成块，展开后进行线性投影，并结合位置编码，然后输入到一串 Mamba 编码器块中。Mamba 的线性缩放法则对于高分辨率图像特别有趣。因为像 ViT 中引入的图像分块一样，分块图像是 Transformer 中注意力块 *O(N²)* 复杂性的直接后果。由于 Mamba 具有复杂度 *O(N)*，可以处理更小的块或更高的分辨率，只需一小部分计算资源。实际上，在没有涉及任何注意力机制的情况下，视觉 Mamba 比 [DeiT](https://arxiv.org/abs/2012.12877)（数据高效视觉变换器）快 2.8 倍，并且在 1024×1024 分辨率的图像上节省了高达 86.8% 的 GPU 内存。

与大多数时间信号不同，其中每个新的样本与其过去的样本都有因果关系，图像不具有这种属性。在图像中，我们确实在当前像素之前和之后的像素位置之间存在长距离依赖关系。为了处理这种非因果表示，Vision Mamba 引入了一个双向编码器块，其中包括两个 SSM：一个是从正常序列中推断出来的，另一个是从反转序列中推断出来的。

![图像 8：ViM – Vision Mamba 编码器模型中使用的 Mamba-Block 的详细框图。图片由 Sascha Kirch 提供。](img/a4a5da22dbf6bfd22a9516ad95eb1e6b.png)

图像 8：ViM – Vision Mamba 编码器模型中使用的 Mamba-Block 的详细框图。图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供。

> *👉* 第四部分将包含的内容：
> 
> 我们将更详细地探讨如何将图像转换为序列。我们将讨论 patchification 的主要动机，并检查 Mamba 如何处理较小的补丁。我们还将回顾位置嵌入和 CLS 标记的插入。最后，我们将讨论双向 MambaBlock 的意图及其实现方式。我们将在第四部分结束时通过解释实验来了解它与先前方法的比较。
> 
> [**Vision Mamba：像视觉 Transformer 但更好**](https://towardsdatascience.com/vision-mamba-like-a-vision-transformer-but-better-3b2660c35848)

* * *

## 6. VideoMamba – 理解视频

> 本系列第五部分的入门指南

Mamba 必须迅速赶上深度学习的最新发展。拥有比以往任何时候都多的计算资源、数据和基础模型，深度学习正在处理以前认为过于复杂而难以处理的数据模态。因此，Mamba 处理视频的时间只是一个时间问题（这次是在 ViM 在 arXiv 上发布后不到 2 个月）。

VideoMamba 是 Vision Mamba 的扩展，但应用于视频。它对视频进行分类而不是对图像进行分类。

![图像 9：VideoMamba 的架构。图片由 K. Li 等人提供，由 Sascha Kirch 注释。](img/165944277a7f287ca53be24bfb33eec6.png)

图像 9：VideoMamba 的架构。图片由 [K. Li 等人](https://arxiv.org/abs/2403.06977) 提供，由 [Sascha Kirch](https://medium.com/@SaschaKirch) 注释。

视频为输入数据添加了一个额外的时序维度。以前的方法使用 3D 卷积或 Transformer 来处理视频，但两者在计算和内存使用方面都非常昂贵。视频不仅通过时间引入了长距离依赖关系，而且视频也非常冗余，因为帧与帧之间，像素往往没有变化或只略有变化（想象一个包含蓝色天空的场景）。处理这些冗余的一个技巧是关键帧提取，以减少需要处理的帧数。再次，Mamba 以其线性复杂度 *O(N)* 适时出现。

VideoMamba 的架构与 Vision Mamba 非常相似。它将输入 patchify，进行线性投影，并在将其输入到 Mamba 块之前添加位置编码。现在让我们更仔细地看看位置嵌入。对于补丁的空间位置嵌入索引，每帧重置一次，并且每帧都获得一个额外的临时位置嵌入，该嵌入对于帧内的所有补丁都是恒定的。

记住，对于 Vision Mamba，双向块被引入来处理给定帧内像素的非因果关系。正如你可以想象的那样，当添加额外的时维时，这变得更加复杂。在他们的实验中，他们展示了先扫描空间维度然后再处理时维效果更好。

> *👉* 第五部分你将找到的内容：
> 
> 我们从第五部分开始，概述模型架构及其从 Vision Mamba 的演变。然后我们更详细地研究位置嵌入和时空输入的不同扫描方向。我们将讨论 VideoMamba 如何通过自我蒸馏机制避免过拟合，以及我们将了解短期动作和长期依赖是如何得到改善的。
> 
> [**Sascha Kirch 的论文解读**](https://medium.com/@SaschaKirch/list/89c7847da8e2)

* * *

## 7. MambaMixer – 为通道添加选择性

> 本系列第六部分的入门指南

在本文中我们尚未提及的一个小细节：Mamba 及其变体将 SSM 应用于每个通道单独。这意味着信息不能从一个通道流向另一个通道。或者换句话说：没有通道之间的选择，这限制了 Mamba 在多维数据（例如具有 3 个颜色通道的图像）或多变量时间信号中寻找关系的能力。

MambaMixer 通过一个小巧的技巧解决这个问题：在将其通过第二个 SSM 之前，它首先转置特征图：

![图像 10：转置输入矩阵的效果。图片由 A. Behrouz 等人提供，由 Sascha Kirch 标注。](img/6df5950e54d3e8ae6f668529fe012177.png)

图像 10：转置输入矩阵的效果。图片由[A. Behrouz 等人](https://arxiv.org/abs/2403.19888)提供，由[Sascha Kirch](https://medium.com/@SaschaKirch)标注。

这样，SSM 首先应用于 token 轴，然后应用于 channel 轴。单独的块分别称为 TokenMixer 和 ChannelMixer。TokenMixer 和 ChannelMixer 的组合构成了 MambaMixer 块。

![图像 11：MambaMixer 块的通用架构。图片由 A. Behrouz 等人提供，由 Sascha Kirch 标注。](img/217fb25e1d8e460f9d974322f5ec5b59.png)

图像 11：MambaMixer 块的通用架构。图片由[A. Behrouz 等人](https://arxiv.org/abs/2403.19888)提供，由[Sascha Kirch](https://medium.com/@SaschaKirch)标注。

理论上，每个块可以有多个 SMMs，用于对输入补丁的不同扫描方向。多个 MambaMixerBlocks 堆叠以构建 MambaMixer。为了进一步提高性能和训练稳定性，通过学习加权平均将先前 TokenMixer 和 ChannelMixer 块的输出相结合。

在论文中，他们构建了两个使用 MambaMixer 块的模型：视觉 MambaMixer（ViM2）和时间序列 MambaMixer（TSM2）。正如名称所暗示的，ViM2 应用于图像，而 TSM2 应用于多变量时间序列。

![图 12：ViM2（视觉 MambaMixer）和 TSM2（时间序列 MambaMixer）的架构。图片由 A. Behrouz 等人提供，由 Sascha Kirch 标注。](img/8a1ef581db6ff2508f54435b0c33994c.png)

图 12：ViM2（视觉 MambaMixer）和 TSM2（时间序列 MambaMixer）的架构。图片由[A. Behrouz 等人](https://arxiv.org/abs/2403.19888)提供，由[Sascha Kirch](https://medium.com/@SaschaKirch)标注。

这篇论文深受 MLP Mixer 论文的启发，该论文旨在简化视觉 Transformer（ViT）的架构。以下是我简要介绍 MLP Mixer 的链接：

> [**MLP Mixer 概述**](https://towardsdatascience.com/mlp-mixer-in-a-nutshell-eccffb68e4fc)
> 
> *👉* 第六部分将包含的内容：
> 
> 我们从第六部分开始，讨论不同通道之间不交换信息的问题。然后，我们更详细地研究实现 token 和通道选择性的通用架构。之后，我们检查了使用 MambaMixer 提出的两种实现，这导致了 ViM2 和 TSM2 架构。

* * *

## 8. Mamba-2 – 缩小注意力和 SSMs 之间的差距

> 本系列第七部分的入门指南

到目前为止，Mamba 在各种应用和数据模态上已经取得了非常成功的应用。它已经成为 Transformer 架构的强大竞争对手，在某些任务和基准测试中超越了 Transformer。尽管如此，SSMs 仍存在一些缺点：它们面临着专门针对 Transformer 及其注意力机制的深度学习基础设施。此外，Mamba 的选择性并行扫描没有利用现代 GPU 的矩阵乘法单元。

Mamba-2 旨在重新表述 SSM，以展示与注意力机制的对称性，以利用这个优化的生态系统，并利用现代硬件加速器的快速矩阵乘法单元。

具体来说，如果将 SSM（自监督学习模型）用*TxT*半分离矩阵来表述，就可以实现这一点。

![图 13：SSMs 作为半分离矩阵。图片由 Sascha Kirch 提供。](img/56c3e0490c8f09666b9a7a8fc5c15287.png)

图 13：SSMs 作为半分离矩阵。图片由[Sascha Kirch](https://medium.com/@SaschaKirch)提供。

输出*Y*的计算成为输入*X*和 SSM 的矩阵乘法，SSM 由矩阵*A*、*B*和*C*定义，这些矩阵形成一个半可分矩阵。拥有这样的矩阵允许块分解，这意味着可以将矩阵划分为*QxQ*维度的子矩阵。

结果在主对角线上的块是三角形矩阵。这些块之间没有共享相同的条目，这意味着它们都可以并行计算。非对角线块可以进一步使用低秩分解简化。请注意，相同的因子出现在多个块中，这意味着它们只需要计算一次，然后可以重复使用，从而进一步加速。

通过定义这种状态空间对偶性（SSD），作者们能够

+   展示 SSMs 与注意力之间的联系，

+   使用半可分矩阵变换重新公理 SSM，这反过来又允许实现一个更快、占用更少内存的算法，并利用 GPU 的专用矩阵乘法核心，

+   设计新的 Mamba-2 块，同时也允许应用现代并行化技术，如张量并行或序列并行，

+   将 Transformers 中突出的多头模式的各种类似概念引入到 SSMs 中，例如多头 SSM（MHS）。

总结来说，SSD 框架最终具有更小的内存占用，比 SSM 小 2x-8x，因为它在其公式的核心使用矩阵乘法。

> *👉* 第七部分将包含的内容：
> 
> 在第七部分，我们将重新审视为什么半可分矩阵可以提高速度和内存占用。我们还将看到，低秩分解可以解释为状态空间模型，以及我们如何利用现代硬件加速器。我们还将进一步了解 Mamba-2 块，以及它是如何实现显著的并行化技术的。当然，你还将了解可以实现的多头模式。

* * *

## 9. 结论

Mamba 状态空间模型是 Transformers 和 RNNs 的有希望替代品，可以构建新一代通用架构，该架构可以应用于任何数据模态。

在很短的时间内，Mamba-like 模型已经成功应用于深度学习中的许多问题。

与系统理论的紧密联系、涉及的高级代数以及现代深度学习生态系统针对 Transformer 量身定制的事实，可能成为研究人员采用这一新系列模型的一个障碍。但多亏了一些研究人员的辛勤工作和奉献，Mamba-like 模型在现代化硬件加速器上变得越来越快、效率越来越高，并且其集成到标准深度学习层使得将其纳入自己的项目变得越来越容易。

### 感谢！

> *🤝* 我想要感谢，**感谢**我的故事读者，感谢你们的持续支持，为我的故事鼓掌，并跟随我，永不错过我的最新文章。正是你们激励我继续写作，深入研究复杂主题，并通过写作成为更好的工程师/研究人员。你们太棒了！

### 继续阅读第二部分

> [**结构化状态空间模型可视化解释**](https://towardsdatascience.com/structured-state-space-models-visually-explained-86cfe2757386)

* * *

## 进一步阅读与资源

> [**Mamba 状态空间模型用于图像、视频和时间序列**](https://medium.com/@SaschaKirch/list/861ae0ad08fb)
> 
> [**Sascha Kirch 的论文解读**](https://medium.com/@SaschaKirch/list/89c7847da8e2)

### 博客文章

+   [Mamba 和状态空间模型的视觉指南](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mamba-and-state)

+   [注释 S4](https://srush.github.io/annotated-s4/#part-2-implementing-s4)

+   [HiPPO：具有最优多项式投影的循环记忆](https://hazyresearch.stanford.edu/blog/2020-12-05-hippo)

+   [使用 CUDA 的并行前缀和（扫描）](https://developer.nvidia.com/gpugems/gpugems3/part-vi-gpu-computing/chapter-39-parallel-prefix-sum-scan-cuda)

### 论文：

+   [S4：使用结构化状态空间高效建模长序列](https://arxiv.org/abs/2111.00396) by A. Gu et.al., 31 Oct. 2021

+   [Mamba：使用选择性状态空间的线性时间序列建模](https://arxiv.org/abs/2312.00752) by A. Gu et.al., 1 Dec. 2023

+   [Vision Mamba：使用双向状态空间模型的效率视觉表示学习](https://arxiv.org/abs/2401.09417) by L. Zhu et.al., 17 Jan. 2024

+   [VideoMamba：高效视频理解的状态空间模型](https://arxiv.org/abs/2403.06977) by K. Li et.al., 11 Mar. 2024

+   [MambaMixer：具有双重标记和通道选择的效率选择性状态空间模型](https://arxiv.org/abs/2403.19888) by A. Behrouz et.al., 29 Mar. 2024

+   [Mamba-2：通过结构化状态空间对偶性推广模型和高效算法：Transformers 是 SSMs](https://arxiv.org/abs/2405.21060) by A. Gu et.al., 31 May 2024

+   [S5：简化状态空间层进行序列建模](https://arxiv.org/abs/2208.04933) by J. Smith et.al., 9 Aug. 2022

+   [HiPPO：具有最优多项式投影的循环记忆](https://arxiv.org/abs/2008.07669) by A. Gu et.al., 17 Aug. 2020

+   [LSSL：结合循环、卷积和连续时间模型与线性状态空间层](https://arxiv.org/abs/2110.13985) by A. Gu et.al., 26 Oct. 2021

+   [DSS：对角状态空间与结构化状态空间一样有效](https://arxiv.org/abs/2203.14343) by A. Gupta et.al., 27 Mar. 2022

+   [S4D：关于对角状态空间模型参数化和初始化的研究](https://arxiv.org/abs/2206.11893) by A. Gu et.al., 23 Jun. 2022

+   [Mamba 模型的隐藏注意力](https://arxiv.org/abs/2403.01590) by A. Ali et.al., 3 Mar 2024
