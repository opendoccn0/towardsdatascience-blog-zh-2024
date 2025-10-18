# 在 Rust 中编写 LLM：寻找高效的矩阵乘法

> 原文：[`towardsdatascience.com/writing-llms-in-rust-looking-for-an-efficient-matrix-multiplication-e9539b0cb9d3`](https://towardsdatascience.com/writing-llms-in-rust-looking-for-an-efficient-matrix-multiplication-e9539b0cb9d3)

### 从 Karpathy 的`llm.c`开始，我开始想：“我能否用 Rust 编写这个？”以下是我学到的经验和我是如何编写`llm.rust.`的。在这第一篇文章中，让我们解决矩阵乘法问题。

![GoogleDeepMind 在 Unsplash 上的图片](img/dd9698fa361a4c95cb020cfdaaf696d5.png)

图片由[GoogleDeepMind](https://unsplash.com/@googledeepmind)在[Unsplash](https://unsplash.com/photos/a-bonsai-tree-growing-out-of-a-concrete-block-K2V_fqM2RY8)提供

矩阵乘法可能是机器学习中最重要的操作。我还记得当我是一名工程学生时，在一次最初的线性代数课程中，老师开始解释矩阵、特征向量、基和正交基。我非常困惑，我的大脑花了一段时间才开始理解我们为什么要如此关注矩阵和基集，以及一个好的基对我们世界意味着什么。从那时起，我一直觉得线性代数非常迷人，而且，从纯计算机科学的角度来看，所有那些试图在处理矩阵方面越来越高效的算法是多么令人惊叹。

尤其是当我们知道矩阵-向量乘积相当简单时，但当我们有矩阵-矩阵或张量-张量乘积时，事情变得越来越复杂。从这里，已经实施了许多方法来优化矩阵乘法。例如，很久以前我发布过关于[DeepMind 矩阵乘法方法和 Strassen 算法](https://medium.com/towards-data-science/understanding-deepmind-matrix-multiplication-c8dc49687ce7)的文章。这个问题仍然让我非常着迷，看到[Karpathy](https://github.com/karpathy/llm.c)的`llm.c`代码时，我感到非常愉快和高兴。

实际上，注意力算法的核心部分——好吧，是所有机器学习算法的核心部分——当然是矩阵乘法。对于我的项目，我从 Karpathy 仓库的非常早期的提交（这里是指矩阵乘法）开始。大部分时间都花在这个函数上，因此优化这个计算肯定有助于我们降低 LLM 的训练成本。公式 1 显示了我们在 LLM 中处理的表达式：

![公式 1：注意力矩阵乘法公式](img/05a9c9b08d8e7c1af90a2224505a7791.png)

公式 1：注意力矩阵乘法公式。

我们有一个输出张量 *out*，其维度为 *B*，批索引，定义为从 *0* 到 *B-1*，时间步 *t*，定义为从 *0* 到 *T-1*，以及输出通道 *o*，从 *0* 到 *OC-1*。输出定义为偏置的总和，以及输入嵌入和模型权重 *w* 的张量积。在注意力机制中，矩阵乘法在 *Q, K* 和 *V* 的计算中起作用。给定一个嵌入输入 *X*，有一个线性变换将嵌入投影到查询 *Q*、键 *K* 和值 *V* 向量：

![公式 2：注意力算法中的 Q、K、V](img/74e8b41c28bbb05dbb97e68e4121c60a.png)

公式 2：注意力算法中的 Q、K、V

其中，*W* 代表查询（下划线 Q）、键（下划线 K）和值（下划线 V）权重，而 *b* 是相关的偏置。

同样，矩阵乘法在反向传播步骤中存在，其中我们执行反向矩阵乘法。反向矩阵乘法计算相对于输入、权重和偏置的梯度，返回损失相对于输出的梯度。

![公式 3：反向矩阵。首先，我们计算损失相对于输入的梯度，dinp；其次，计算损失相对于权重的梯度；最后，计算损失相对于任何偏置的梯度。](img/b71752a2409aef5b837819f9d563ca0e.png)

公式 3：反向矩阵。首先，我们计算损失相对于输入的梯度，即 dinp；其次，计算损失相对于权重的梯度；最后，计算损失相对于任何偏置的梯度。

公式 3 总结了反向矩阵乘法。`dinp` 是损失相对于输入嵌入的梯度，`inp` 在公式 1 中。此方程通过累积来自输出的梯度和它们相应的权重来更新 `dinp`。然后，我们计算损失相对于权重的梯度，累积来自输出和相应输入的梯度乘积。最后，如果有任何偏置，我们计算损失相对于偏置的梯度，将来自所有批次的梯度求和，并乘以每个输出通道 *OC* 的步骤 *T*。

在这个令人惊叹的代码片段面前，我想知道我是否能在 Rust 中做类似的事情，以帮助我更多地学习这门编程语言，并在我的 MacBook 上尝试进行某种训练。**引用此文章的代码可以在[这里](https://github.com/Steboss/llm.rust/tree/matmul)找到**。请注意，*代码仍在开发中*，因此它可能会日复一日地发生变化。

**这篇文章不想比较实现速度，因为这取决于多个变量**（我们可能使用 GPU、数据分片、向量化、量化、蒸馏）。我想要做的是找到在 Rust 的 LLM 实现中使用的最佳方法，并尝试在我的 MacBook M2 上运行我的训练 LLM 的代码。

* * *

## TLDR：我选择的 Rust 实现 – 跳过代码细节

如果你赶时间，这里是我为在 MacBook M2 Pro 上运行类似 GPT-2 的 LLM 训练的最佳 Rust 实现的选择。

表 1 比较了 C 语言（使用 OpenMP 在 8 个线程上运行）、`C OpenMp`、Rust 的基础实现 `Rust base`、使用 Rayon 的 Rust 实现 `Rust Rayon` 和 Rust 的 Blas 实现之间的平均性能时间（以秒为单位）。输入维度为 B = 64, T = 1024, C = 768, OC = 768，对应于大小为 50’331’648 个元素的输入和输出张量。

总体来说，正如预期的那样，Blas 实现平均需要 0.05 秒来执行前向矩阵乘法。同样，后向矩阵乘法在 Rust 中使用 Blas 时表现最佳，为 0.19 秒。
