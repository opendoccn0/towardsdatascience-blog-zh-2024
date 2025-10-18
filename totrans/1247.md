# 视觉曼巴：像视觉 Transformer 但更优秀

> 原文：[`towardsdatascience.com/vision-mamba-like-a-vision-transformer-but-better-3b2660c35848`](https://towardsdatascience.com/vision-mamba-like-a-vision-transformer-but-better-3b2660c35848)

![Sascha Kirch 提供的图片](img/bdf770b18d99f88a5494370ed1399b75.png)

图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供。

> 这是我新的多部分系列的第四部分 [🐍 向曼巴状态空间模型迈进：图像、视频和时间序列](https://medium.com/@SaschaKirch/list/mamba-state-space-models-for-images-videos-and-timeseries-861ae0ad08fb)。

计算机视觉领域近年来取得了令人难以置信的进步。这一发展的关键推动力无疑是 Transformer 的引入。虽然 Transformer 彻底改变了自然语言处理，但将它的能力转移到视觉领域花费了我们数年时间。最突出的论文可能是 [视觉 Transformer (ViT)](https://arxiv.org/abs/2010.11929)，这是一个在许多现代架构中仍被用作骨干的网络。

正是 Transformer 的 *O(L²)* 复杂度限制了它在图像分辨率增长时的应用。装备了 [曼巴选择性状态空间模型](https://medium.com/towards-data-science/here-comes-mamba-the-selective-state-space-model-435e5d17a451?sk=602b692eda48c19b2b2f4b0a7198bbcb)，我们现在能够让历史重演，并将 SSMs 在序列数据上的成功转移到非序列数据：图像。

❗ 提示：视觉曼巴比 DeiT 快 2.8 倍，并在高分辨率图像（1248×1248）上节省了 86.8%的 GPU 内存。在这篇文章中，你将看到这是如何实现的。

> [**图像、视频和时间序列的曼巴状态空间模型**](https://medium.com/@SaschaKirch/list/861ae0ad08fb)

* * *

## 概述

1.  第三部分结束时的内容

1.  历史重演：从视觉 Transformer 到视觉曼巴 2.1 ViT 的图像为什么值 16×16 个单词？ 2.2 为什么不使用像素而不是块？ 2.3 曼巴如何融入所有这些？ 2.4 双向前进 2.5 注意力和选择性基本上不是同一个吗？

1.  视觉曼巴的架构 3.1 视觉曼巴编码器块 3.2 最佳双向设计是什么？ 3.3 位置嵌入：为什么以及在哪里放置它们？ 3.4\. 使用了什么类型的位置嵌入？

1.  实验：视觉曼巴与 Transformer 的比较 4.1 性能：分类、检测和分割 4.2 资源：速度和内存占用

1.  总结视觉曼巴 5.1 摘要 5.2 继续阅读第五部分

1.  进一步阅读和资源

* * *

## 第三部分结束时的内容

> [**曼巴：选择性状态空间模型**](https://towardsdatascience.com/here-comes-mamba-the-selective-state-space-model-435e5d17a451)

在第三部分中，我们介绍了 Mamba 作为一种新的通用架构，类似于 Transformer 解码器中的多头注意力。它将选择性引入状态空间模型，将其转化为时变系统。

在性能方面，我们取得了很大的进步，但失去了 LTI 系统的二重性，其中循环系统可以表示为卷积。

因此，Mamba 在推理时间上仍然很快，但必须开发一种新技术来使训练快速高效：选择性扫描算法。

该算法结合了关联并行扫描、核融合、梯度的重新计算，并精心设计了 CUDA 实现，在性能上与 Transformer 竞争，在速度上超越它。

* * *

## 2. 历史重演：从视觉 Transformer 到视觉 Mamba

在 2017 年，A. Vaswani 等人发表了[Attention Is All You Need](https://arxiv.org/abs/1706.03762)论文，介绍了 transformer 架构，这对深度学习来说是一个重要的日子。这个新的模型架构不仅允许并行化训练过程，而且基本上没有内在偏差，看起来你投入的数据越多，它的性能就越好。

几乎所有与序列相关的工作都是使用 Transformer 完成的，这为 NLP 带来了革命性的时代，如[BERT](https://arxiv.org/abs/1810.04805)、[GPT](https://arxiv.org/abs/2005.14165)或[T5](https://arxiv.org/abs/1910.10683)等突出架构。

人们迫切希望从 Transformer 的性能和其扩展定律中受益，以便用于除了文本之外的其他数据模态，但直到 2020 年，A. Dosovitskiy 等人的另一篇重要论文发布，才最终将 Transformer 应用于图像：[一张图片胜过 16×16 个单词：大规模图像识别的 Transformer](https://arxiv.org/abs/2010.11929)。

现在是 2024 年，我们迎来了一个新且有潜力的架构，即 Mamba，之前仅应用于文本和模拟信号等序列类数据。下一步会是什么呢？🤔

确实，只需将视觉 Transformer 论文中所有出现的“Transformer”一词替换为“Mamba”，我们就完成了！

![图 1：比较 ViT-Vision Transformer 和 ViM-Vision Mamba 模型。图片来自 A. Dosovitskiy 等和 L. Zhu 等，由 Sascha Kirch 标注。](img/d6f1ce780ef0dbc732121e57fe1120c7.png)

图 1：比较 ViT-Vision Transformer 和 ViM-Vision Mamba 模型。图片来自[A. Dosovitskiy 等](https://arxiv.org/abs/2010.11929)和[L. Zhu 等](https://arxiv.org/abs/2401.09417)，由[Sascha Kirch](https://medium.com/@SaschaKirch)标注。

好吧，这并不是一个很好的笑话。当然，事情并没有那么简单，还有更多。

**❓ 那么，为什么我们一开始就想用 Mamba 替换 Transformer 来处理图像呢？**

### 2.1 为什么 ViT 的图像值 16×16 个单词？

这话听起来很奇怪……实际上相当简单：Transformer 起源于自然语言处理，它被应用于单词序列。

在 ViT 中，为了利用 Transformer 在计算机视觉中的力量，图像被分割成 16×16 的块，并且每个块都被作为输入输入到 Transformer 中。之前被当作单词的东西现在变成了单独的图像块。

![图 2：比较用于图像分类和语言建模的 Transformer 架构。图片由 Sascha Kirch 提供。](img/7a17916767f674315274158b9f0ed58f.png)

图 2：比较用于图像分类和语言建模的 Transformer 架构。图片由[Sascha Kirch](https://medium.com/@SaschaKirch)提供。

从这个观察中，我们可以得出一个相当有趣的结论：Transformer 块本身与数据模态无关，也与实际任务无关。它只是输入一组向量并输出一组向量。数据的准备方式取决于手头的数据模态，而我们想要解决的问题取决于我们对这些输出向量的处理方式。

回到 ViT：我们说过图像被分割成 16×16 的块。然而，整个图像在训练期间只有 224×224 像素的分辨率（微调期间为 384），这意味着每个块的大小为 14×14 像素。

### 2.2 为什么不使用像素而不是块？

即使对于那个低分辨率和相对较大的块大小，计算需求也已经相当大。原因是 Transformer 的工作复杂度与序列长度 L 的平方成正比，通常描述为*O(L²)*。这是注意力机制的直接后果，对于每个 L 个标记，它计算它对 L 个其他标记的关注程度。对于 2D 图像块，这甚至比 1D 序列数据更糟糕。如果你将分辨率加倍（比如说*448×448*），你最终会有 4 倍的块，即*32×32=1024*，而不是之前的*16×16=256*。

**❗ 因此，使用 Transformer 实现高分辨率图像相当复杂。**

> 许多研究都集中在使注意力机制更快（例如[Linformer](https://arxiv.org/abs/2006.04768)和[FlashAttention](https://arxiv.org/abs/2205.14135)）或者能够处理更高分辨率的图像，例如[Swin Transformer](https://arxiv.org/abs/2103.14030)

为了对这一点有所了解，让我们看看如果我们保持块大小不变，将图像高度和宽度加倍，图像块的数量会如何变化：

![图 3：在保持块分辨率不变的情况下，加倍图像分辨率时块数量的增加。图片由 Sascha Kirch 提供。](img/a9803b0beda6b93201d3db766efd7bcc.png)

图 3：在保持块分辨率不变的情况下，加倍图像分辨率时块数量的增加。图片由[Sascha Kirch](https://medium.com/@SaschaKirch)提供。

现在让我们看看如果我们保持图像的分辨率不变，仅仅减小块的大小会发生什么：

![图 4：在保持图像分辨率不变的同时，将块分辨率除以 2 的情况下，块数量的增加。图片由 Sascha Kirch 提供。](img/27b068fdc9f80cdb91140006ff0441ee.png)

图 4：在保持图像分辨率不变的同时，将块分辨率除以 2 的情况下，块数量的增加。图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供。

在这两种情况下，块的数量增加了 4 倍。请注意，我们只讨论了序列长度 *L* 的增加。对于 Transformer 中的注意力机制，其工作复杂度为 *O(L²)*，这意味着计算和内存需求将增加 4*²=16 倍。

顺便考虑一下块大小对性能的影响：块越大，处理图像中较小对象就越困难。减小块的大小与增加图像分辨率有相同的效果，并迅速增加块的数量。

**❗ 小块也相当复杂，使用标准的 Transformer 架构来实现。**

我想你现在应该对在极端情况下使用 4k 图像（其像素为 3840×2160）并使用 1×1 块大小会发生什么有了很好的直觉。这将导致序列长度为 8,294,400。不说是使用如此小的块是一个好主意，但你应该明白了。🤓

> [**每当 Sascha Kirch 发布时都收到电子邮件 🚀** _ 每当 Sascha Kirch 发布时都收到电子邮件 🚀 想了解更多关于深度学习或只是保持最新信息…medium.com](https://medium.com/@SaschaKirch/subscribe)

### 2.3 Mamba 如何融入所有这些？

在本系列的先前部分，我们介绍了 [状态空间模型](https://medium.com/towards-data-science/structured-state-space-models-visually-explained-86cfe2757386) 以及 [Mamba](https://medium.com/towards-data-science/here-comes-mamba-the-selective-state-space-model-435e5d17a451)，作为 Transformer 架构的替代方案，它承诺在序列长度增加时，计算和内存需求方面具有更好的扩展性。

> [**迈向图像、视频和时序的 Mamba 状态空间模型**](https://towardsdatascience.com/towards-mamba-state-space-models-for-images-videos-and-time-series-1e0bfdb5933a)

到目前为止，Mamba 一直是为具有序列性质的数据（如时间信号或文本）设计和应用的。图像的挑战在于，它们本质上是非序列的，并包含诸如局部纹理和全局结构之类的空间信息。

图像被分割成块，这些块被展开成序列，但将图像块展开成序列的方法有很多。那么，我们应该使用哪一种呢？

![图 5：将 2D 块网格展开成 1D 块序列的各种方法。图片由 Sascha Kirch 提供。](img/ee490340d1647318b78f2c582033f134.png)

图 5：将 2D 块网格展开成 1D 块序列的各种方法。图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供。

回想一下，Mamba 是一个状态空间模型。它通过从先前的状态和新输入中递归更新其状态。因此，输入的顺序非常重要！在基于注意力的视觉 Transformer 中，我们实际上并不需要关心这一点，因为注意力机制可以随时访问序列中的所有其他标记。只要我们添加位置编码来关联补丁与其空间位置，我们就可以正常工作。

让我们考虑以下示例，比较状态空间模型与基于注意力的模型，其中输入的信息在它们不同位置的状态中是可用的：

![图 6：状态空间模型与注意力：模型在不同序列位置的状态中包含多少信息。图片由 Sascha Kirch 提供。](img/87f8a547cda779e4ec1a23b6392a64ca.png)

图 6：状态空间模型与注意力：模型在不同序列位置的状态中包含多少信息。图片由[Sascha Kirch](https://medium.com/@SaschaKirch)提供。

注意，在状态空间模型的情况下，由于它们的递归性质，序列开始处的状态比序列末尾的状态信息较少。在基于注意力的模型中，每个状态都由序列中所有其他输入同等程度地提供信息，无论它们的位置如何。

❓ **问题是，当使用 SSM 对图像进行处理时，我们如何将序列中后期补丁的信息添加到早期补丁中？**

### 2.4 双向运行

好吧，添加信息的一种方法是将 SSM 运行两次：一次正向运行，一次反向运行。之后，我们将它们各自的结果结合起来（在第三部分后面我们将看到在深入研究架构时如何进行这种操作）。

![图 7：序列的双向扫描如何影响 SSM 在不同序列位置的状态中包含的信息。图片由 Sascha Kirch 提供。](img/210d20618b0713663f5f5a84d26382dc.png)

图 7：序列的双向扫描如何影响 SSM 在不同序列位置的状态中包含的信息。图片由[Sascha Kirch](https://medium.com/@SaschaKirch)提供。

我们在这里可以做一些有趣的观察：

1.  如果我们正在查看序列中间的某个状态 *h*，比如说 *h[3]*，最终状态是由正向和反向传递提供信息的。

1.  在序列末尾的状态（无论是 *h[8]* 还是 *h[0]*），主要是由两个扫描方向中的一个贡献。

1.  正向扫描和反向扫描是通过两个不同的 SSM 实现的！这也意味着它们的状态更新不包含关于其他状态的信息。是那些从这些状态构建的输出在之后被结合起来！

第 3 点非常有趣。其他论文，如[VMamba](https://arxiv.org/abs/2401.10166)（与 VisionMamba 类似的并行工作，比 VisionMamba 晚一天发布）和[MambaMixer](https://medium.com/towards-data-science/towards-mamba-state-space-models-for-images-videos-and-time-series-1e0bfdb5933a?sk=8aaecd0fc979e1e95ac2a8e62946064b#efef)（更多细节在本系列的第六部分），增加了更多的扫描方向（即由交叉扫描定义的 4），并且架构略有不同。尽管如此，多个 SSMs 用于多个扫描。

### 2.5. 注意力和选择性基本上是同一件事吗？

这是一个有趣但也很难回答的问题。实际上，一些工作正是关注这一点：表明在某些情况下，Mamba 的选择性基本上与注意力相同。有*[Mamba 模型的隐藏注意力](https://arxiv.org/abs/2403.01590)*，还有*[Mamba-2](https://medium.com/towards-data-science/towards-mamba-state-space-models-for-images-videos-and-time-series-1e0bfdb5933a?sk=8aaecd0fc979e1e95ac2a8e62946064b#1708)*（我们将在本系列的第七部分中深入探讨）。

总的来说，这两个模型都旨在在提供的数据中找到需要关注的区域和需要忽略的区域。

![图 8：图像上的选择性和注意力。图片由 Sascha Kirch 提供。](img/bac565ff84960ae0057247cf295b120d.png)

图 8：图像上的选择性和注意力。图片由[Sascha Kirch](https://medium.com/@SaschaKirch)提供。

在大多数论文中提到的，在绘制选择性和注意力之间的联系时的限制是，SSMs 表现得像自回归采样中的因果注意力。换句话说，我们只能关注序列中的过去样本，因为未来样本在注意力掩码中被遮蔽。突然间，这种双重性感觉稍微自然一些，对吧？两种方法之间的区别在于，SSMs 有一个压缩状态来表示过去，而注意力根本不压缩其状态，在任何时候都可以访问所有样本。

当在 NLP 任务中生成新文本时，Transformer 解码器通常用作自回归模型，但对于图像，我们不对这些相同的限制进行强制，在 Transformer 编码器中也不这样做。Transformer 可以在任何时间关注任何补丁。我们在使用 SSMs 进行图像处理（尤其是速度和内存消耗）上获得了很大好处，但直观上感觉它不应该像注意力那样表现良好，对吧？

事实上，正如我们将在第 3.2 节中看到的那样，当我们旨在找到最佳的 bidirectional 设计时，我们将看到联合正向和反向扫描模式对视觉 Mamba 性能的重要性。因此，显然没有必要让一切像 Transformer 那样关注一切，至少在所提出的对象检测和图像分割任务中不是这样。

* * *

## 3. **视觉 Mamba**的**架构**

在对 Mamba 如何适合图像数据有一些直觉之后，让我们回顾一下视觉 Mamba 的架构：

![图 9：Vision Mamba（Vim）的顶层架构。图片由 L. Zhu 等人提供，由 Sascha Kirch 标注。](img/a617d75f48e6a7dbc640efdfe655bbc2.png)

图 9：Vision Mamba（Vim）的顶层架构。图片由[L. Zhu 等人](https://arxiv.org/abs/2401.09417)提供，由[Sascha Kirch](https://medium.com/@SaschaKirch)标注。

与 ViT 相比，Vision Mamba 有两个明显的不同点：我们使用 Mamba 编码器块而不是 Transformer 编码器块，并且在序列中间插入 CLS 标记而不是在开头。

> 在 arXiv 上，你可以找到两个版本的 Vision Mamba：[v1](https://arxiv.org/abs/2401.09417v1)和[[v2](https://arxiv.org/abs/2401.09417v2)](https://arxiv.org/abs/2401.09417v2)。在 v2 中，他们主要澄清了 CLS 标记的位置，为图像分类添加了微调过程，更新了图像，并增加了一个关于 CLS 标记不同位置的额外消融研究。

### 3.1 Vision Mamba 编码器块

在看到架构的顶层示意图后，让我们放大以更好地理解编码器块内部发生的情况。

> 注意，维度和模块的名称与[Vision Mamba 模型官方代码实现](https://github.com/hustvl/Vim/blob/b9cf48f1d6d1693308407b304222cfdcd863297b/vim/models_mamba.py#L229-L552)中的名称相同，以便更好地理解其配置方式和发生的情况。

![图 10：Vision Mamba 中使用的 Mamba-Block 的详细框图。在此示例中：L=4，d_model=3，expand=2，d_inner=6。图片由 Sascha Kirch 提供。](img/7acb0ce95e64ae3b57deb95b1790c64e.png)

图 10：Vision Mamba 中使用的 Mamba-Block 的详细框图。在此示例中：L=4，d_model=3，expand=2，d_inner=6。图片由[Sascha Kirch](https://medium.com/@SaschaKirch)提供。

这里有很多事情在进行中，所以让我们一步一步地过一遍。

让我们从**输入和输出**开始。每个块从前一层的`hidden_states`和`residuals`作为输入。这些在编码器的开始处添加，而不是像顶层图像中显示的那样在末尾。此外，他们添加了一个 drop path 正则化，偶尔会丢弃整个`hidden_states`。该块将新的`hidden_states`和`residual`输出到下一个块。请注意，输入和输出具有相同的张量维度。

继续介绍**主要块**，就像在[该 Mamba 块](https://medium.com/towards-data-science/here-comes-mamba-the-selective-state-space-model-435e5d17a451#fac5)中一样，我们首先使用 RMS 层归一化输入，然后将它从`d_model`维度线性投影到`2*d_inner`维度，其中`d_inner`定义为`expand*d_model`。在代码中，`expand`默认为 2。`in_proj`的输出然后被分成两个不同的路径，这两个路径现在都是维度为 `[L, d_inner]`。

当一条路径用作跳过连接时，另一条路径再次被分割并输入到**两个独立的 SSM**中，它们各自有一套参数、自己的 1D 卷积和自己的状态。与顶级架构中所示不同，这些不是前向和反向 SSM，而是两个 SSM 向前运行，但反向路径只是简单地翻转序列。

**在选择性 SSM 块之后**，两条路径被合并，并从`d_inner`投影回`d_model`以形成最终输出。

> [**Sascha Kirch 的论文解读**](https://medium.com/@SaschaKirch/list/89c7847da8e2)

### 3.2 最佳双向设计是什么？

在他们的消融研究中，他们尝试了 3 种不同的双向层设计选择：

![图 11：将双向性纳入状态空间模型的各种设计。图片由 Sascha Kirch 提供。](img/83580baf7ea4fa588a3a89d15b8f9acd.png)

图 11：将双向性纳入状态空间模型的各种设计。图片由[Sascha Kirch](https://medium.com/@SaschaKirch)提供。

他们的最终选择是**双向 SSM + Conv1D**，其中每个扫描方向都拥有自己的 SSM（包括`x_proj`和`dt_proj`投影），以及自己的 Conv1D。_[查看他们的代码。](https://github.com/hustvl/Vim/blob/b9cf48f1d6d1693308407b304222cfdcd863297b/mamba-1p1p1/mamba_ssm/modules/mamba_simple.py#L139-L165)_

**双向层**采用两个简单的 Mamba 块，但其中一个块使用翻转的输入序列作为输入。结果`hidden_states`和`residuals`简单地相加以形成最终输出。_[查看他们的代码。](https://github.com/hustvl/Vim/blob/b9cf48f1d6d1693308407b304222cfdcd863297b/vim/models_mamba.py#L486-L501)_

最后，**双向 SSM**，为反向扫描添加第二个 SSM，但重用了 SSM 内部构建矩阵*B*和*Δ*的前向卷积和输入投影。因此，只有状态矩阵 A 被学习。_[查看他们的代码。](https://github.com/hustvl/Vim/blob/b9cf48f1d6d1693308407b304222cfdcd863297b/mamba-1p1p1/mamba_ssm/modules/mamba_simple.py#L130-L138)_

这里是他们针对 ImageNet 图像分类和 ADE20k 语义分割的消融研究的结果。

![图 12：不同双向设计消融结果的比较，对比了 arxiv 论文的 v1 和 v2 版本。表格由 L. Zhu 等人提供，由 Sascha Kirch 标注。](img/54588425ef887f840a0b9ff8f2f71eff.png)

图 12：不同双向设计消融结果的比较，对比了 arxiv 论文的 v1 和 v2 版本。表格由[L. Zhu 等人](https://arxiv.org/abs/2401.09417)提供，由[Sascha Kirch](https://medium.com/@SaschaKirch)标注。

有趣的是，这些指标在不同的论文版本之间发生了变化。看起来他们花了一些额外的努力来改进他们之前的结果。尽管如此，只有他们提出的解决方案的指标发生了变化，这有点可疑，让我们希望这不是确认偏差 🤭 在版本 1 中，看起来不需要双向扫描就可以进行全局图像分类，但对于密集预测任务如语义分割来说，它变得更加重要。

### 3.3 位置嵌入：为什么以及在哪里放置它们？

第一次（甚至第二次和第三次 😅 ）阅读 Vision Mamba 论文后，我留下了两个大问号：

1.  为什么我们甚至需要位置嵌入，我们有一个循环序列模型？

1.  为什么我们要在中间添加它们，最后一个状态不是由于状态的顺序更新而最有信息量的吗？

**❓ 那么，我们为什么一开始就需要位置嵌入呢？**

这是 Transformer 的创造者对这一点所说的话：

"由于我们的模型不包含**循环**和**卷积**，为了使模型能够利用序列的顺序，我们**必须注入一些关于标记在序列中的相对或绝对位置**的信息。" – [A. Vaswani 等人，Attention is all you need.](https://arxiv.org/abs/1706.03762)*

这很有趣，因为 Mamba 是一个选择性的 SSM，其循环性是其使用的主要动机之一。我们通过将新输入与先前状态结合来顺序更新状态，所以直观上模型应该知道标记属于哪个位置。

Vision Mamba 的作者没有深入探讨为什么我们需要位置嵌入，但如果你仔细观察，你会发现两个小提示：

*"[…] 用于数据依赖的全局视觉上下文建模的 SSM 和**位置嵌入用于位置感知视觉识别**。[…][Vim 块中的] **位置嵌入提供了对空间信息的感知**，这使得 Vim 在密集预测任务中更加鲁棒。"

我理解的是，位置嵌入更多的是为了在空间上下文中定位标记，而不是在序列的位置。正如我们之前学到的，二维图像是一种非序列数据表示。虽然这听起来有些道理，但我们仍然有一个循环的 SSM，如果我们每次都以相同的顺序提供图像块，我们应该能够推断出空间位置，对吧？至少这是我的直觉。

❗ 我个人的推测性观点是，为什么添加位置嵌入仍然可能是一个好主意：*(如果你同意这个观点或者有其他直觉，请在评论中告诉我！)*

1.  这不是深度学习的一个很深奥的事情吗？如果你不确定它是否有效，就让模型决定它是否有用。模型在训练过程中会相应地调整权重。如果有用，它就会被使用。如果没有，模型会学会忽略它。

1.  虽然 SSM 本身可能是一个循环模型，但它仍然被一些其他层（如线性投影和卷积）所包裹。这些层可能从额外的信息中受益，无论是准备在将其馈入 SSM 之前的数据，还是根据补丁的位置纠正 SSM 的输出。

1.  这也是对模型的一种偏见：如果我们知道它并可以告诉模型，为什么还要浪费资源让模型找出哪个补丁属于哪个位置？进一步注意，通过跳跃连接，这些信息在所有编码器块的输入处都是可用的。

**❓ 为什么我们应该在中间添加位置嵌入？**

首先，让我们看看他们的消融结果以及不同的策略如何可视化：

![图 13：比较不同的分类策略和 CLS 标记的位置。表格来自 L. Zhu 等人，图片由 Sascha Kirch 提供。](img/bcc03f8fc7280343f7b4b698410077b5.png)

图 13：比较不同的分类策略和 CLS 标记的位置。表格来自 [L. Zhu 等人](https://arxiv.org/abs/2401.09417)，图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供。

我觉得相当有趣的是，他们为什么没有测试带有“尾部 CLS 标记”的 a，或者简单地取最后一个标记的输出，因为在循环更新中，这将是从最有信息的状态构建的？

因此，感觉有点奇怪，表现最好的选项是使用中间的 cls 标记。作者并没有非常具体地说明他们认为这是最佳选项的原因。

❗ 因此，这是我对这个问题的个人推测性观点：（请在评论中告诉我你认为可能是什么解释！）

首先，让我们欣赏一下，添加 CLS 标记总体上提高了分类性能，所以让我们忘记均值池和最大池配置。

此外，记住他们已经在编码器块中实现了前向和后向 SSM，因此，在序列的不同位置，每个扫描都看到了图像的不同部分。

![图 14：每个扫描在输入序列各种位置看到的补丁的相对数量。图片由 Sascha Kirch 提供。](img/9bdcf850894dd1b771824122c86315b9.png)

图 14：每个扫描在输入序列各种位置看到的补丁的相对数量。图片由 [Sascha Kirch](https://medium.com/@SaschaKirch) 提供。

考虑到这一点，让我们回顾一下不同的 CLS 标记类型：

**头部 CLS 标记** – 它的得分是第二高的。我猜这来自于向后扫描的最终状态位于序列的头部，这意味着它是最有信息的状态。另一方面，前向扫描到目前为止还没有看到任何样本。前向扫描将在序列的尾部最有信息。所以，我猜头部 CLS 标记的性能将与尾部 CLS 标记相似（他们没有测试）。头部和尾部这两种标记类型的主要贡献分别来自向后扫描和前向扫描。

**双 CLS 标记** – 它略逊于头部 CLS 标记。我猜这又是由于对于外部标记，正向或反向扫描在预测中占主导地位。由于状态没有耦合，而是相互独立，它们可能不会达成一致，并在它们的选择性状态更新中关注不同的事情。

**中间 CLS 标记** – 表现最好的选项。请注意，序列的中间部分对应于图像的中心块。此外，还有一种叫做“摄影师偏差”的东西，在大多数照片中，感兴趣的对象都位于图像的中心。由于 SSM 具有压缩状态，它必须在更新状态时决定保留什么和忘记什么。因此，在我看来，中间 CLS 标记表现良好的一个原因可能是摄影师偏差与中心块对应的相应状态尚未为了新的输入而忘记优先信息相结合。

### 3.4 使用了哪种位置嵌入？

如你所知，有众多方法可以编码标记的位置，而这些技术各有优缺点。你可以使用绝对位置，比如索引或评估正弦函数，你也可以使用标记之间的相对距离，或者更复杂的方法，例如[旋转位置嵌入（RoPE）](https://arxiv.org/abs/2104.09864)，就像在 Meta 的 LLaMa 或 Google 的[PaLM](https://arxiv.org/pdf/2204.02311)等现代 LLM 中使用的那样。

因此，为了完整性，尽管他们在论文中没有提及，但[从他们的代码中我们可以看到](https://github.com/hustvl/Vim/blob/b9cf48f1d6d1693308407b304222cfdcd863297b/vim/models_mamba.py#L300)，他们学习了绝对位置嵌入。

> 注意：在 VisionMamba 的代码中，你可以找到一个[旋转位置嵌入（RoPE）](https://arxiv.org/abs/2104.09864)的实现。显然，他们的模型中没有激活这些功能，而且论文中也没有提及。所以，要么它没有正常工作，要么它非常好，他们目前正在撰写一篇新的论文*😁*

* * *

## 4. 实验结果：Vision Mamba 与 Transformer 的比较

让我们简要看看 Vision Mamba 与基于 Transformer 的前辈 DeiT 相比的表现如何。

我们主要关注两个方面：它在各种下游任务中的性能以及从推理速度和 GPU 内存占用方面所需的资源。

### 4.1 性能：分类、检测和分割

论文为我们提供了针对 4 个不同下游任务的实验，分别是：

1.  ImageNet-1k 上的图像分类

1.  ADE20k 上的语义分割

1.  COCO 上的目标检测

1.  COCO 上的实例分割

![图 15：VisionMAmba（ViM）与 DeiT 的性能比较。图表和数值来自 L. Zhu 等人，由 Sascha Kirch 绘制。](img/c128b2296653849b1354828a4a50c8f8.png)

图 15：VisionMAmba（ViM）和 DeiT 的性能比较。图表和数值取自[L. Zhu 等人](https://arxiv.org/abs/2401.09417)，由[Sascha Kirch](https://medium.com/@SaschaKirch)展示。

我们可以看到，Vim 在处理大型物体方面表现特别出色。直观地说，大型物体在图像上占据更多空间，因此出现在更多的图像块中，这意味着在输入序列中跨越更大的范围。

### 4.2 资源：速度和内存占用

为了比较每个模型架构的资源需求，他们在具有 80GB 内存的 GPU 上对视觉骨干进行了批量推理。

![图 16：比较 VisionMAmba（ViM）和 DeiT 在各种图像分辨率下的推理速度和内存需求。图片由 L. Zhu 等人提供，由 Sascha Kirch 标注。](img/6d4a43401c4bb14b76f661a165863426.png)

图 16：比较 VisionMAmba（ViM）和 DeiT 在各种图像分辨率下的推理速度和内存需求。图片由[L. Zhu 等人](https://arxiv.org/abs/2401.09417)提供，由[Sascha Kirch](https://medium.com/@SaschaKirch)标注。

我们看到，由于 Mamba 架构的次二次方缩放特性，特别是高分辨率图像从 Vision Mamba 架构中受益。

有趣的是，直到 738 分辨率，推理速度相当相似。可能是因为我们必须移动更多的数据，需要进行更多的计算，从那个点开始，我们不能再像以前那样高效地使用硬件资源（例如，更多的内存读取，没有归约内存访问，超出共享内存的大小，需要访问全局内存等），但这只是我的另一个可能错误的假设。

* * *

## 5. 总结 Vision Mamba

### 5.1 摘要

Vision Mamba 在图像上应用了类似 Mamba 的状态空间模型。与基于 Transformer 的对应模型相比，类似 Mamba 的状态空间模型的次二次方缩放定律特别适合于高分辨率图像上的密集预测任务。

我们从 Vision Mamba 和 Vision Transformer 的顶层架构中看到，它们可能看起来相当相似。它们在如何将序列纳入其状态表示方面的基本差异，迫使我们重新审视 Vision Transformer 的初始设计选择，并不得不假设为什么以及如何将它们转移到 Vision Mamba。

我们现在拥有一个能够高效处理非常长序列的模型，并且能够处理非序列数据，如图像。**❓ 那么，处理非常长的非序列数据序列的数据模态是什么呢？**

视频，正是！所以，这就是我们接下来要深入探讨的内容。

### 感谢！

> *🤝* 我想感谢**您**，我的故事的读者，**对您持续的支持**，**关注**我的故事，并**跟随**我，永不错过我的最新文章。正是您激励我继续写作，深入研究复杂主题，并通过写作成为更好的工程师/研究人员。**您太棒了**！

### 5.2 继续阅读第五部分

> **VideoMamba – 理解视频***🔜* 我目前正在撰写系列的第五部分。一旦发布，我会在这里粘贴链接！

在第五部分，我们将了解视频的深度学习，然后我们将用它来激发为什么基于 Mamba 的模型可能是有益的。有了这种直觉，我们将更深入地研究 VideoMamba 模型架构，以及它是如何从 VisionMamba 演变而来，以处理时间上的长距离依赖，同时仍然能够检测短期动作。

我们还将看到如何将 VideoMamba 与文本结合，从而形成一个现代的多模态模型。

最后，我们将通过比较其性能与之前基于 Transformer 和卷积的方法来结束第五部分。

* * *

## 6. 进一步阅读与资源

> [**Sascha Kirch 的论文概述**](https://medium.com/@SaschaKirch/list/89c7847da8e2)
> 
> [**Mamba 状态空间模型用于图像、视频和时间序列**](https://medium.com/@SaschaKirch/list/861ae0ad08fb)

### 博客文章

+   [第一部分]: [迈向图像、视频和时间序列的 Mamba 状态空间模型](https://towardsdatascience.com/towards-mamba-state-space-models-for-images-videos-and-time-series-1e0bfdb5933a?sk=8aaecd0fc979e1e95ac2a8e62946064b)

+   [第二部分]: [结构化状态空间模型可视化解释](https://towardsdatascience.com/structured-state-space-models-visually-explained-86cfe2757386?sk=479768bd75ecf8d410f902b7ad8c0836)

+   [第三部分]: [Mamba 的到来：选择性状态空间模型](https://medium.com/towards-data-science/here-comes-mamba-the-selective-state-space-model-435e5d17a451?sk=602b692eda48c19b2b2f4b0a7198bbcb)

### 论文：

+   [Mamba：使用选择性状态空间的线性时间序列建模](https://arxiv.org/abs/2312.00752) by A. Gu 等人，2023 年 12 月 1 日

+   [Vision Mamba：使用双向状态空间模型的效率视觉表示学习](https://arxiv.org/abs/2401.09417) by L. Zhu 等人，2024 年 1 月 17 日

+   [VMamba：视觉状态空间模型](https://arxiv.org/abs/2401.10166) by Y. Liu 等人，2024 年 1 月 28 日

+   [[Transformer] 需要所有注意力：A. Vaswani 等人，2017 年 6 月 12 日](https://arxiv.org/abs/1706.03762)

+   [[DeiT] 训练数据高效的图像 Transformer 和通过注意力的蒸馏](https://arxiv.org/abs/2012.12877) by H. Touvron 等人，2020 年 12 月 23 日

+   [[ViT] 一张图片等于 16×16 个词：用于大规模图像识别的 Transformer](https://arxiv.org/abs/2010.11929) by A. Dosovitskiy 等人，2020 年 10 月 22 日

+   [Mamba 模型的隐藏注意力](https://arxiv.org/abs/2403.01590) by A. Ali 等人，2024 年 3 月 3 日

+   [Mamba-2：Transformer 是 SSM：通过结构化状态空间二重性推广模型和高效算法](https://arxiv.org/abs/2405.21060) by A. Gu 等人，2024 年 5 月 31 日

### 代码

+   [Vision Mamba 的官方代码仓库](https://github.com/hustvl/Vim)
