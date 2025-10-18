# PyTorch 优化器不够快。试试这些替代方案

> 原文：[`towardsdatascience.com/pytorch-optimizers-arent-fast-enough-try-these-instead-61a1350e3eac`](https://towardsdatascience.com/pytorch-optimizers-arent-fast-enough-try-these-instead-61a1350e3eac)

![来源：图片由作者提供](img/e0e05cfbabcc59bbe6b3e4255f4f45ba.png)

来源：图片由作者提供

如果你一直在从事深度学习工作，你可能对 PyTorch 中的常用优化器非常熟悉——`[SGD](https://pytorch.org/docs/stable/generated/torch.optim.SGD.html)`、`[Adam](https://pytorch.org/docs/stable/generated/torch.optim.Adam.html)`，甚至可能是`[AdamW](https://pytorch.org/docs/stable/generated/torch.optim.AdamW.html)`。*这些是每个机器学习工程师工具箱中的必备工具*。

> 但如果我说，有许多强大的优化算法，它们不是标准 PyTorch 包的一部分呢？

不仅如此，这些算法有时可以**优于 Adam**在特定任务上，并帮助你解决那些你一直在努力优化的难题！

> 如果这引起了你的注意，那太好了！

在这篇文章中，我们将探讨一些***高级优化技术***，你可能听说过也可能没有听说过，并看看**我们如何将它们应用于深度学习**。

具体来说，我们将讨论序列最小二乘规划`[SLSQP](https://docs.scipy.org/doc/scipy/reference/optimize.minimize-slsqp.html)`、粒子群优化 `[PSO](https://pyswarms.readthedocs.io/en/latest/)`、协方差矩阵自适应进化策略`[CMA-ES](https://arxiv.org/pdf/1604.00772)`和模拟退火 `[SA](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.dual_annealing.html#scipy.optimize.dual_annealing)`。

### 为什么使用这些算法？

> 它们有几个关键优势：

1.  **它们都是无梯度优化技术**，这意味着**你的代码****甚至不需要可微**！所以，你可以处理非可微操作，如采样、舍入、步函数和组合选项，以及超参数，这些参数对性能有复杂的影响，难以理解。

1.  **你** **只需要计算正向传递**就可以使它们工作，因此这些方法可以**更快且需要更少的 GPU 内存**。无需实现[自定义反向函数和直通估计器（STEs）](https://medium.com/gitconnected/did-you-know-you-can-quantize-neural-networks-during-training-8b231809cf56)。

1.  其中大多数是**全局优化方法**，这意味着即使你陷入许多次优局部最小值，这些算法也不会困惑，并且会*找到最佳全局最小值*。（给定足够的时间）。

### 一个注意事项：

我们将要探讨的方法**最适合优化少量参数**；大约在 100-1000 个参数以下是合理的。*超过这个数量，这些算法可能会遇到错误或者根本无法收敛*。

因此，最好用它来优化关键参数，例如预测头、每层的特殊参数或超参数。

> 话虽如此，如果你的问题符合这些特征，或者你只是想通过你的神经网络获得额外的优势。这些优化算法可能是**当传统方法不足时你需要的正是这些**。

* * *

## 在我们开始之前

让我们先设置我们的导入、辅助函数和常用变量。我们将在后续大量使用它们。

### 导入和辅助函数

> 你可能正在对自己说：“他不能直接跳到算法吗？”。
> 
> 嗯，不行。

我希望这篇文章在**完整性**方面是完整的，也就是说，它将为你提供：

1.  **可用的代码**，你可以复制，并且它将**直接运行**。

1.  **重现我的结果**的能力。

* * *

> *回到无聊的导入*。

在这里，我们想要导入一些我们将用于优化、数据处理、日志记录和可视化优化过程的库。

我们还设置了**可重复性的种子**。
