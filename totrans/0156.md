# 时间反向传播 – RNN 是如何学习的

> 原文：[`towardsdatascience.com/backpropagation-through-time-how-rnns-learn-e5bc03ad1f0a`](https://towardsdatascience.com/backpropagation-through-time-how-rnns-learn-e5bc03ad1f0a)

![`www.flaticon.com/free-icons/neural-network 标题：“神经网络图标”由 pojok d – Flaticon 创建。`](img/dc81bca4908cb0cfdfb989d928489326.png)

“[`www.flaticon.com/free-icons/neural-network`](https://www.flaticon.com/free-icons/neural-network)” 标题：“神经网络图标”由 pojok d – Flaticon 创建。

* * *

循环神经网络（RNN）是处理基于序列数据（如时间序列和自然语言）的常规前馈神经网络变体。

它们通过添加一个“循环”神经元来实现这一点，允许信息从过去的输入和输出传递到下一步。下面的图展示了传统的 RNN：

![RNN 的示例架构。图由作者绘制。](img/b1f0dc0d610404c9441f4cd1aa705834.png)

RNN 的示例架构。图由作者绘制。

左边是一个循环神经元，右边是经过时间展开的循环神经元。注意 __ 之前的执行是如何传递到后续计算的。

这在系统中添加了一些固有的“记忆”，有助于模型捕捉之前发生的历史模式。

当预测 _**Y_1**_ 时，循环神经元使用* **X_1**_ 的输入和前一时间步的输出* **Y_0**_。这意味着* **Y_0**_ 对* **Y_1**_ 的影响是直接的，它也间接影响了* **Y_2**_。

如果你想了解 RNN 的完整介绍和一些示例，请查看我之前的帖子。

> [**循环神经网络 – 序列建模简介**](https://contributor.insightmediagroup.io/recurrent-neural-networks-an-introduction-to-sequence-modelling-478e0e07c4ec)

然而，在这篇文章中，我们将详细讲解 RNN 是如何使用所谓的**时间反向传播（BPTT）**来学习的！

## 什么是反向传播？

在深入探讨 BPTT 之前，回顾一下正常的[反向传播](https://contributor.insightmediagroup.io/forward-pass-backpropagation-neural-networks-101-3a75996ada3b)。反向传播是用于训练常规前馈神经网络的算法。

反向传播的本质是根据损失函数调整神经网络中的每个参数，目的是最小化误差。这种调整是通过偏导数和链式法则来进行的。

让我通过[计算图](https://www.tutorialspoint.com/python_deep_learning/python_deep_learning_computational_graphs.htm)给你一个简单的例子，这些图与神经网络非常相似。

考虑以下函数：

![由作者在 LaTeX 中生成的方程式。](img/33f6c96f866cf14b16a84c3cc3fa57d4.png)

由作者在 LaTeX 中生成的方程式。

我们可以将其绘制为计算图，这仅仅是一种可视化函数的方法：

![计算图示例。图由作者绘制。](img/4c0d36f59c7345904a2dd137cb80f275.png)

计算图示例。图由作者绘制。

现在我们输入一些随机数字：

![带有数字的计算图示例。图由作者绘制。](img/bca9fd7065bc254f42c7b07080ccc93c.png)

带数字的计算图示例。图由作者绘制。

使用微积分可以计算 ***f(x,y,z)*** 的最小值。值得注意的是，我们需要知道 ***f(x,y,z)*** 关于其所有三个变量：***x, y*** 和 ***z*** 的偏导数。

我们可以先计算 ***p=x-y*** 和 ***f=pz*** 的偏导数：

![作者在 LaTeX 中生成的方程](img/571ac3b9c5ee8a31c42199bab94a6380.png)

作者在 LaTeX 中生成的方程。

但是，我们如何得到？

![作者在 LaTeX 中生成的方程](img/4ce64acdaa4c3e863555c1100e9750a4.png)

作者在 LaTeX 中生成的方程。

嗯，我们使用 _**[链式法则！](https://en.wikipedia.org/wiki/Chain_rule)**_ 这是一个关于 **x** 的例子：

![作者在 LaTeX 中生成的方程](img/cb262a55c1d02e78d93890135e28320c.png)

作者在 LaTeX 中生成的方程。

通过组合不同的偏导数，我们可以得到我们想要的表达式。所以，对于上面的例子：

![作者在 LaTeX 中生成的方程](img/ca650f79ecf40a8a070a97670d32681b.png)

作者在 LaTeX 中生成的方程。

输出 ***f*** 关于 ***x*** 的梯度是 ***z***。这很有意义，因为 ***z*** 是我们唯一乘以 ***x*** 的值。

对 ***y*** 和 ***z*** 重复操作：

![作者在 LaTeX 中生成的方程](img/1afc38eb4de3bb277d522266cb2b31d8.png)

作者在 LaTeX 中生成的方程。

我们可以在计算图上写下这些梯度和它们相应的值：

![带有数字和梯度的计算图示例。图由作者绘制。](img/5fe5ccf1f81de2143e9462eaf7efa235.png)

带有数字和梯度的计算图示例。图由作者绘制。

[梯度下降](https://contributor.insightmediagroup.io/why-gradient-descent-is-so-common-in-data-science-def3e6515c5c) 通过更新值（***x,y,z***）在梯度的相反方向上以小量进行更新来工作。梯度下降的目标是尝试最小化输出函数。例如，对于 ***x***：

![作者在 LaTeX 中生成的方程](img/eae5698db0fe0ab79007fca16ff1ae78.png)

作者在 LaTeX 中生成的方程。

其中 ***h*** 被称为[学习率](https://deepchecks.com/glossary/learning-rate-in-machine-learning/#:~:text=The%20learning%20rate%2C%20denoted%20by,network%20concerning%20the%20loss%20gradient%3E.)，它决定了参数将更新多少。在这个例子中，让我们定义 ***h=0.1***，所以 ***x=3.7***。

现在的输出是什么？

![执行梯度下降后带有数字和梯度的计算图示例。图由作者绘制。](img/041d12a718711c9e7b90f00b5384b1c6.png)

执行梯度下降后的计算图示例，包含数字和梯度。图由作者绘制。

输出变小了，换句话说，它正在被最小化！

我希望这能给你一些关于反向传播是如何工作的直观理解。它基本上就是梯度下降，但它使用链式法则来传递上游梯度。

我有一篇关于反向传播的完整文章，如果你想要进一步阅读的话。

> [**神经网络中的前向传播与反向传播**](https://contributor.insightmediagroup.io/forward-pass-backpropagation-neural-networks-101-3a75996ada3b)

## 什么是时间反向传播？

### 概述

因此，我们刚刚看到反向传播实际上是梯度下降，但我们是在每个网络层反向传播误差（导数）。

BPTT 通过在每个时间点进行反向传播来扩展这个定义。让我们通过一个例子来了解一下。

![带有相关权重矩阵的 RNN。图由作者绘制。](img/c9013ece0944c463c17ba6ae40ee58f8.png)

带有相关权重矩阵的 RNN。图由作者绘制。

在这个图中：

+   ***Y*** 是输出向量

+   ***X*** 是特征的输入向量

+   ***h*** 是隐藏状态

+   ***V*** 是输出的加权矩阵

+   ***U*** 是输入的加权矩阵

+   ***W*** 是隐藏状态的加权矩阵

> 为了简化，我省略了偏置项。

对于任何时间 ***t***，以下是被计算出的输出：

![一般 RNN 方程。由作者在 LaTeX 中生成。](img/72850d43f21d6b5a757a4313fc2704a8.png)

一般 RNN 方程。由作者在 LaTeX 中生成。

在这里，***σ*** 是一个 [激活函数](https://contributor.insightmediagroup.io/activation-functions-non-linearity-neural-networks-101-ab0036a2e701)，通常是 *tanh* 或 *sigmoid*。

假设我们的损失函数是均方误差：

![RNN 的损失函数。由作者在 LaTeX 中生成。](img/bea866e869eb4a3ac26fa179f7b09bd0.png)

RNN 的损失函数。由作者在 LaTeX 中生成。

其中 _**A_t**_ 是我们希望预测值等于的实际值。

### 时间反向传播

现在，在设置完这个问题之后，我们可以开始进行 BPTT。

记住，反向传播的目标是调整我们模型的权重和参数以最小化误差。这是通过取权重和参数对误差的偏导数来完成的。

让我们从计算第 3 个时间步的更新开始。

**对于 V 加权矩阵：**

![由作者在 LaTeX 中生成的方程。](img/05e39e0aaa88bb4f5c1511a2c5e504bd.png)

作者在 LaTeX 中生成的方程。

这一点相当直接，_**E_3** 是 **Y_3** 的函数，因此我们对 E_***3** 对 Y_***3** 求导，对 Y_***3** 对 V 求导。这里没有发生什么复杂的事情。

**对于 W 加权矩阵：**

![由作者在 LaTeX 中生成的方程。](img/a5236f9f3f94e461499061d58225249e.png)

作者在 LaTeX 中生成的方程。

现在事情变得有点复杂了！

表达式中的第一个项相对简单 _**。E_3** 是 ***Y_3*** 的函数，* **Y_3** 是 ***h_3*** 的函数，* **h_3** 是 ***W** 中的一个元素。* 这是我们之前看到的 ***V**_ 矩阵的相同过程。

然而，我们不能就此停止，因为矩阵 ***W*** 也用于先前步骤中的 _**h_2** 和 **h_1**，因此我们必须对这些过去步骤进行微分。

我们需要考虑 ***W*** 在所有时间步长的效应，因为状态 _**h_3**_ 依赖于 RNN 中的先前状态。

**对于 U 加权矩阵：**

![由作者使用 LaTeX 生成的方程式。](img/98cb0362e9408a31e91cb36ef80c4dd8.png)

由作者使用 LaTeX 生成的方程式。

与 ***U*** 矩阵相关的误差与 **W** 的误差非常相似，不同之处在于我们相对于 ***U*** 对隐藏状态 ***h*** 进行微分。

记住，隐藏状态是前一个隐藏状态和新输入的复合函数。

### 广义公式

BPTT 可以概括如下：

![广义时间反向传播。由作者使用 LaTeX 生成的方程式。](img/7f14634195f20ed4f188b818f0431864.png)

广义时间反向传播。由作者使用 LaTeX 生成的方程式。

其中 ***J*** 是 RNN 中的一个任意权重矩阵，它将是 ***U, W*** 或 ***V***。***

RNN 的总误差（损失）是每个时间戳的误差 _**E_t**_ 的总和：

![RNN 的总损失。由作者使用 LaTeX 生成的方程式。](img/27e73f486b440679f06a50f7f8aee133.png)

RNN 的总损失。由作者使用 LaTeX 生成的方程式。

而且，这就是训练 RNN 的全部内容！然而，有一个问题……

## 梯度爆炸与消失问题

### 概述

RNN 中的一个显著问题是 [梯度消失和爆炸问题](https://contributor.insightmediagroup.io/vanishing-exploding-gradient-problem-neural-networks-101-c8f48ec6a80b)。这是因为当我们执行 BPTT 时，我们实际上是在 ***T*** 个时间步长上展开网络。网络实际上有 ***T*** 层。

通常会有相当数量的时间戳，因此展开的网络通常非常深。随着梯度的反向传播，它要么指数级增加，要么减少。

这是因为激活函数通常是 tanh 或 sigmoid。这些函数将它们的输入压缩到一个小输出范围：sigmoid 是 0 到 1，而 tanh 是 -1 到 –1。

这些函数的导数都很小，接近零，对于大的绝对输入。在深度网络中，如 RNN，当这些导数在链式法则中使用时，就像我们上面看到的，我们乘以许多小的数字。这导致了一个非常小的数字，导致早期层的梯度接近零。

### 数学推理

如果你回顾一下，有许多实例是我们计算隐藏状态相对于前一时间步的另一个隐藏状态的偏导数：

![由作者在 LaTeX 中生成的方程式](img/428b430c1113dfca2a2a43b9c13b4c32.png)

由作者在 LaTeX 中生成的方程式。

这然后根据我们的隐藏状态数量（时间步数）乘以几次。

![由作者在 LaTeX 中生成的方程式](img/c1eec3b28b3b8103a04861db3a2f929c.png)

由作者在 LaTeX 中生成的方程式。

所以发生的事情是：

![由作者在 LaTeX 中生成的方程式](img/1b943604cf42c3754e4b3df937978c05.png)

由作者在 LaTeX 中生成的方程式。

你现在可以明白为什么 RNN 会经历梯度消失和梯度爆炸。这种重复乘以隐藏状态的偏导数的链式法则效应导致梯度随着序列长度的增加而指数级消失。

> 在现实中，数学比我写在这里的复杂得多，需要特征值分解。如果你感兴趣，可以在这里阅读深入的数学解释！

### 问题

如果梯度消失，那么 RNN 的长期记忆真的很差，无法从过去学习很多。这真的很不好，因为 RNN 被设计成有记忆，以便它们可以处理序列数据。

这也导致梯度变得非常小，这意味着权重更新的值更小。因此，网络需要很长时间才能训练，并使用更多的计算资源。

当然，许多聪明的人已经想出了绕过这个问题的方法，我将在我的下一篇文章中讨论！

*在我的上一篇文章中，你可以了解更多关于梯度爆炸和消失问题以及用来克服它的工具的信息.*

> [**深度学习中的梯度爆炸和消失问题**](https://contributor.insightmediagroup.io/vanishing-exploding-gradient-problem-neural-networks-101-c8f48ec6a80b)

## 摘要及进一步思考

RNN 使用与常规前馈神经网络相似的算法进行学习。时间反向传播与正常反向传播非常相似，但对于每个错误和权重矩阵，我们必须考虑权重矩阵被使用的所有历史时间。这可能导致梯度不稳定。RNN 通常非常深，所以我们多次乘以导数，当它们达到早期层时，增加或减少它们的值。

## 另一件事！

我提供一对一辅导通话，我们可以讨论你需要的一切——无论是项目、职业建议，还是只是确定你的下一步。我在这里帮助你前进！

[**与 Egor Howell 的一对一辅导通话**]

*职业指导、工作建议、项目帮助、简历审查*topmate.io](https://topmate.io/egorhowell/1203300)

## 与我联系

+   [**YouTube**](https://www.youtube.com/@egorhowell)

+   [**LinkedIn**](https://www.linkedin.com/in/egorhowell/)

+   [**Instagram**](https://www.instagram.com/egorhowell/)

+   [**网站**](https://egorhowell.com/)

## 参考文献 & 进一步阅读

+   *[斯坦福 RNN 速查表](https://stanford.edu/~shervine/teaching/cs-230/cheatsheet-recurrent-neural-networks)*

+   *[使用 Scikit-Learn、Keras 和 TensorFlow 进行机器学习实践，第 2 版。作者：Aurélien Géron。2019 年 9 月。出版社：O’Reilly Media, Inc. ISBN：9781492032649](https://www.oreilly.com/library/view/hands-on-machine-learning/9781492032632/).* 
