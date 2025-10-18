# 从 NLP 到计算机视觉的 Transformer

> 原文：[`towardsdatascience.com/transformers-from-nlp-to-computer-vision-4f237386610c`](https://towardsdatascience.com/transformers-from-nlp-to-computer-vision-4f237386610c)

![由 kyler trautner 在 Unsplash 上的照片](img/4efa10c7cca4908fdbd07b522a8bf467.png)

由[kyler trautner](https://unsplash.com/@kylertrautner?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

## 简介

2017 年，论文“Attention is all you need” [1] 在 NLP 研究界引起了轰动。到目前为止，已被引用超过 10 万次，其 Transformer 已成为当今大多数主要 NLP 架构的基石。要了解 Transformer 在 NLP 中的杰出工作，您可以查看我之前的帖子。

> [**BERT 与 GPT：比较 NLP 巨头**](https://towardsdatascience.com/bert-vs-gpt-comparing-the-nlp-giants-329d105e34ec)

同时，由于计算机视觉（CV）长期以来一直由 CNN 主导，Transformer 在该领域的应用直到最近才有所限制。在这篇文章中，我们将讨论将 Transformer 应用于计算机视觉的挑战以及 CV 研究人员如何适应它们。

## 挑战

### 标记化

文本序列的标记化一直是研究的热点，使用各种优化来泛化和适应未见过的文本。然而，所有这些努力都依赖于将字符和术语视为单元的想法。

对于图像，事情并不那么简单。一种简单的方法是将每个像素作为一个标记。通过应用自注意力机制，每个像素都需要关注所有其他像素。这对于高分辨率图像来说计算量太大。如果不是像素，那么什么将是一个好的“标记”单元？

### 归纳偏差

与 CNN 相比，Transformer 结构缺乏一些重要的归纳偏差，例如局部性和平移等变性 [2]。

+   **局部性**：CNN 假设彼此靠近的像素是相关的。相反，当两个像素相距较远时，它们可能共享很少的共同信息。然而，自注意力机制允许每个标记全局关注其他标记，局部性很少被使用。

+   **平移等变性**：与文本不同，当对图像应用一些通用变换，如旋转和移动时，输出通常应保持不变或与原始输出略有相关性。例如，香蕉的图像及其翻转版本都应被分类为“水果”。换句话说，如果我们的学习模型被表示为一个函数**f**，并且我们对输入图像**x**应用变换**g**，我们期望**f**学习到**f(g(x)) = f(x)**。这被称为“平移不变性”。CNN 通过确保**f(g(x)) = g(f(x))**，使我们更接近理想状态。这被称为“平移等变性”。

## 视觉 Transformer

首先，我们将介绍视觉 Transformer (ViT) [3]，这是将 Transformer 技术应用于 CV 的最显著的尝试之一，尽可能紧密地遵循原始 Transformer 的工作 [1]。

与使用像素单元不同，每个图像被分割成更小的补丁并展平成一个 1D 序列。原始图像大小为 (H, W, C)，其中 H 是高度，W 是宽度，C 是通道数，补丁大小为 (P, P, C)。然后，它可以表示为一个 H*W/P*P 长度的序列。

每个标记位置也由一个嵌入表示。作者比较了 1D 和 2D 感知位置嵌入的性能，但发现 2D 版本没有显著改进。因此，他们坚持使用 1D 位置嵌入。类似于 NLP，ViT 也为每个序列添加了一个分类标记 [CLS]，以表示后续的整个序列。

![ViT 模型概述 [3]](../Images/3cce6f9bd0dd5e7e0cf9b2af5959d88f.png)

ViT 模型概述 [3]

对于微调，已知使用比预训练更高分辨率的图像会更好。ViT 使用相同的补丁大小 P，这意味着我们有更长的序列，而预训练的 1D 位置嵌入现在已无意义。因此，他们应用 2D 插值 [4] 来根据预训练图像推断微调补丁位置。

由于缺乏归纳偏差，ViT 初始性能相对于 SOTA 表现不佳。然而，随着预训练规模的增加，ViT 表现优异，并在多个图像识别基准测试中取得了有希望的结果。

![比较 ViT 在流行的图像分类基准测试中的表现与最先进技术 [3]](../Images/6936d652a2ad8d7d1c2ea7b5201b0d9a.png)

*比较 ViT 在流行的图像分类基准测试中的表现与最先进技术 [3]*

然而，ViT 的固定补丁大小 P 有一个缺点：P 需要足够大以有效地执行全局注意力，但同时也需要足够小以适应小尺寸视觉实体。Swin-Transformer [5] 通过使用分层 Transformer 和移动窗口来应对这些挑战。

## Swin Transformer

虽然 ViT 展示了将 Transformer 应用于 CV 的有希望的结果，但 Swin-Transformer 对技术进行了几项优化以更好地适应。

### 分层 Transformer

除了使用 ViT 补丁外，Swin-Transformer 将图像分割成 "窗口"，每个窗口由 M*M 个补丁组成，其中 M 是窗口大小。模型最初在第一层使用较小的补丁大小 P，并在每个窗口内执行全局注意力。由于 M 是常数，尽管 P 很小，但注意力的时间复杂度仍然是线性的。我们将其命名为 "窗口多头自注意力" (W-MSA)。

然后，我们在更深层的 Transformer 层中逐渐合并相邻的区域。例如，从 P=4 和嵌入大小 C 开始，我们有 H/4 *W/4 个标记。每个标记映射到一个嵌入维度 C。在下一阶段的区域合并中，连续的 2×2 区域被合并，因此区域数量减少，变为 H/8 * W/8。2×2 区域嵌入被连接成一个 4C 维度的嵌入，并输入到一个输出维度为 2C 的线性层。这就是我们得到新的表示 H/8 *W/8* 2C 的方式。

![Swin Transformer 的架构 [5]](../Images/4a66da06dfd3c61e6245a551cf5fee05.png)

*Swin Transformer 的架构 [5]*

### 移位窗口

在 Swin-Transformer 架构的图像中，我们可以看到每个阶段都有 2 个 Swin Transformer 块。一个是常规的 W-MSA，另一个是移位 SW-MSA。那么，SW-MSA 是什么，为什么我们需要它？

W-MSA 使我们能够有效地关注小区域，但它缺乏不同窗口中相邻区域之间的交互。因此，作者引入了“移位窗口多头自注意力”（SW-MHA）。这连接了窗口之间的区域，从而增强了 Swin Transformer 的建模能力。

给定一个大小为 M*M 个区域的窗口（M=4），我们将窗口移位到(M/2, M/2)以形成一组新的窗口，并在其中执行自注意力。如图所示，这种移位导致窗口数量增加。也就是说，W-MSA 分区有 H/M * H/M 个窗口，而 WS-MSA 有(H/M+1) * (W/M+1)个窗口。

![窗口移位 [5]](../Images/82488136da529c8b654decae69def67c.png)

窗口移位 [5]

这可能会引入额外的时间复杂度，尤其是在 H/M 和 W/M 较小的情况下。此外，一些新形成的窗口不是全尺寸的，例如角落窗口。因此，作者进一步将“不完整”的窗口合并成一个“完整”的窗口。在这些“完整”的窗口中，非相邻区域之间的注意力被相应地掩蔽，以避免无关的注意力。

![移位窗口分区中自注意力的有效批量计算方法 [5]](../Images/32dac515367ea29e87e3f320b31879a9.png)

*移位窗口分区中自注意力的有效批量计算方法 [5]*

### 相对位置偏差

本工作中另一个有趣的优化是相对位置偏差[6]。如上所述，ViT 使用 1 维位置嵌入，表示序列中每个图像区域的绝对位置。另一方面，Swin-Transformer 使用同一窗口中区域的相对位置来改进自注意力机制。

下面的图像直观地解释了 1 维序列中的相对位置。例如，从 P2 到 P1 的边缘值是-1，而从 P2 到 P_n 是 n-2。因此，所有相对位置偏差都可以通过表 B 表示，关键值范围从-n+1（从 P_n 到 P1）到 n-1（从 P1 到 P_n）。

![相对位置示例边缘（图片由作者提供）](img/1ce494f026c3e6e6ba590bfa8ed27e7e.png)

相对位置示例边缘（图片由作者提供）

对于图像，边缘是基于两个轴（高度和宽度）计算的，但遵循相似的图案。原始工作的作者 [6] 也指出，我们可以剪辑最大距离值以帮助模型泛化到新的序列长度。在我们的情况下，M 远小于文本序列长度，因此我们不会深入探讨这个因素。

对于 Swin-Transformer，在自注意力步骤中，将相对位置偏差添加到补丁之间的注意力分数中，以获得更多局部信息。作者还认为这可以引入平移不变性，这对通用视觉建模任务有益。

![相对位置偏差（图片由作者提供）](img/ddba75b5c36e43ae0ad3a4942232a4bf.png)

相对位置偏差（图片由作者提供）

## 参考文献

[1] Vaswani, Ashish, 等人. "你需要的就是注意力." *神经信息处理系统进展* 30 (2017).

[2] [`en.wikipedia.org/wiki/Convolutional_neural_network`](https://en.wikipedia.org/wiki/Convolutional_neural_network)

[3] Dosovitskiy, Alexey, 等人. "一张图片等于 16×16 个词：用于大规模图像识别的 Transformer." *arXiv 预印本 arXiv:2010.11929* (2020).

[4] [`en.wikipedia.org/wiki/Interpolation`](https://en.wikipedia.org/wiki/Interpolation)

[5] Liu, Ze, 等人. "Swin transformer：使用平移窗口的分层视觉 Transformer." *IEEE/CVF 国际计算机视觉会议论文集* 2021.

[6] Shaw, Peter, Jakob Uszkoreit, 和 Ashish Vaswani. "带有相对位置表示的自注意力." *arXiv 预印本 arXiv:1803.02155* (2018).
