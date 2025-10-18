# 循环神经网络背后的数学

> 原文：[`towardsdatascience.com/the-math-behind-recurrent-neural-networks-2de4e0098ab8`](https://towardsdatascience.com/the-math-behind-recurrent-neural-networks-2de4e0098ab8)

RNNs（循环神经网络）与其他类型的神经网络相比脱颖而出，因为它们可以处理输入序列。这种能力使它们能够承担依赖于数据顺序的任务，例如预测股市趋势、监测患者健康状况随时间的变化，或预测句子中的下一个单词。这使得它们在许多前沿人工智能应用中极为宝贵。在这篇文章中，我们将深入探讨它们的架构和数学原理，并从零开始使用 Python 创建它们。

* * *

**索引**

**1: 简介**

**2: RNN 的架构** ∘ 2.1: RNN 的结构 ∘ 2.2: RNN 中的关键操作

**3: 训练 RNN 的挑战** ∘ 3.1: 梯度消失 ∘ 3.2: 梯度爆炸 ∘ 3.3: 梯度裁剪 ∘ 3.4: 调整初始化策略

**4: 从零开始构建 RNN** ∘ 4.1: 定义 RNN 类 ∘ 4.2: 提前停止机制 ∘ 4.3: RNN 训练器类： ∘ 4.4: 数据加载和预处理 ∘ 4.5: 训练 RNN

**5: 高级 RNN 架构** ∘ 5.1: 长短期记忆网络（LSTMs） ∘ 5.2: 门控循环单元（GRUs） ∘ 5.3: 双向 RNNs

**6: 结论** · 参考文献

* * *

## 1.1: 简介

循环神经网络（RNNs）是一种针对序列数据定制的神经网络。与处理每个输入独立的传统前馈神经网络不同，RNNs 可以记住之前的输入。它们通过在下一步中将前一步的输出反馈到网络中来实现这一点。这使得这种架构非常适合那些序列或数据上下文至关重要的任务，例如预测时间序列数据、处理自然语言等。

在我们之前的文章“**深度神经网络微调背后的数学**”中，我们探讨了神经网络的细节，重点关注它们是如何在数学上构建和实际应用的。我们探讨了优化它们的各种方法，它们层的复杂性，以及如何使用 Python 在 Jupyter Notebooks 中实现它们。如果你对这个主题是新手或者需要快速回顾，重新阅读那篇文章将帮助你更好地理解我们将讨论的关于 RNNs 的更高级概念。

> [**深度神经网络微调背后的数学**](https://towardsdatascience.com/the-math-behind-fine-tuning-deep-neural-networks-8138d548da69)

## 2: RNN 的架构

### 2.1: RNN 的结构

循环神经网络与其他神经网络的主要区别在于它们有一个内部状态或记忆，用于跟踪它们处理的数据。基本上，RNN 由三个关键组件组成：输入层、一个或多个隐藏层和输出层。

**输入层** 这个层在时间上接收输入序列。与一次处理所有输入的前馈网络不同，RNNs 每次只处理每个时间步的一个输入。这种顺序处理允许网络保持随时间变化的动态性。

让我们用 _X*t* 表示时间步 *t* 的输入。这个输入一次一步地输入到 RNN 中。

![RNN 输入 - 作者图片](img/d93ce0641e0bda2c10730535733dc169.png)

RNN 输入 – 作者图片

其中 _**n_x**_ 是输入层中的单元（神经元）数量。

例如，这是我们在 Python 中初始化输入层的方式：

```py
self.weights_ih = np.random.randn(input_size, hidden_size) * 0.01
```

这里 `input_size` 是输入层的大小（神经元数量）。`hidden_size` 是隐藏层的大小。`self.weights_ih` 是连接输入层到隐藏层的权重矩阵，用正态分布的随机值初始化，并乘以 0.01 以保持其较小。

**隐藏状态** 隐藏层在 RNN 中至关重要，因为它们不仅处理当前输入，还保留先前输入的信息。这些信息存储在我们所说的隐藏状态中，并传递到未来处理中。这种传递信息的能力赋予了 RNNs 它们的记忆能力。

在时间步 *t* 的隐藏状态 _h*t* 是基于当前输入 *Xt* 和前一个隐藏状态 *h*(t_−1) 计算的。这可以表示为：

![隐藏状态计算 - 作者图片](img/6e3304c514401bef3a6ff851f252742a.png)

隐藏状态计算 – 作者图片

其中：

+   **_h*t* ** 是时间步 *t* 的隐藏状态，

+   ***W*** 是隐藏层的权重矩阵，

+   _**b_h**_ 是隐藏层的偏差向量，

+   ***f*** 是一个非线性激活函数，通常是 tanh 或 ReLU。

让我们初始化隐藏状态为零：`h = np.zeros((1, self.hidden_size))`。这用零初始化第一个隐藏状态 `h`，为序列中的第一个输入做准备。

当 RNN 处理序列中的每个输入时，新的隐藏状态是通过当前输入 `x` 和前一个隐藏状态 `h` 计算的。这发生在 `forward` 方法内部的循环中，我们稍后会构建它：

```py
for i, x in enumerate(inputs):
    x = x.reshape(1, -1)  # Ensure x is a row vector
    h = np.tanh(np.dot(x, self.weights_ih) + np.dot(h, self.weights_hh) + self.bias_h)
    self.last_hs[i + 1] = h
```

在循环的每次迭代中，当前输入 `x` 被转换为一个行向量，然后乘以输入到隐藏层的权重矩阵 `self.weights_ih`。

同时，前一个隐藏状态 `h` 乘以隐藏到隐藏的权重矩阵 `self.weights_hh`。这两个操作的结果与隐藏偏差 `self.bias_h` 相加。

然后将总和通过 `np.tanh` 函数传递，该函数应用非线性变换并产生当前时间步的新隐藏状态 `h`。

这个新的隐藏状态 `h` 被存储在字典 `self.last_hs` 中，当前时间步作为键。这允许网络“记住”每个步骤的隐藏状态，这对于训练期间的时间反向传播（BPTT）至关重要。

**输出序列** RNNs 在输出结果方面具有灵活性。它们可以在每个时间步输出（**多对多**），在序列末尾产生单个输出（**多对一**），甚至可以从单个输入生成一个序列（**一对多**）。这种灵活性使得 RNNs 在语言建模和时间序列分析等众多任务中非常有用。

每个时间步的输出 _O*t*​ 可以从隐藏状态计算得出。对于多对多 RNN：

![输出公式 - 作者图片](img/76ec36a977f82b94528eb049e6909a16.png)

输出公式 – 作者图片

​其中：

+   _**O_t**_ 是时间步 *t* 的输出，

+   ***V*** 是输出层的权重矩阵，

+   _**b_o**_ 是输出层的偏置向量。

对于多对一 RNN，你只需计算最终时间步的输出，而对于一对多 RNN，你会从一个单个输入开始生成一系列输出。

如果 RNN 用于分类任务，则通常将计算出的输出 *Ot*​ 通过 softmax 函数传递，以获得不同类别的概率。

![](img/70960a387610b9f419cf61b9777660df.png)

其中 ***P*(_y*t*​ ∣ _X*t*​, *h*(t_−1​))** 是在输入 *Xt*​ 和先前隐藏状态 *h*(t_−1​) 的条件下输出 *yt*​ 的概率。

从输入到隐藏状态再到输出的操作序列捕捉了 RNNs 维护和利用时间信息的本质，使它们能够执行涉及序列和时间的复杂任务。

RNNs 在其内部有一个循环，允许信息从模型的后期阶段流向早期阶段。这种循环机制使得它们能够处理数据序列：它允许网络的输出影响由同一网络处理的后续输入。这种基本差异使得 RNNs 能够有效地执行涉及序列和时间序列数据的任务。

### 2.2：RNNs 中的关键操作

理解循环神经网络（RNNs）的工作原理对于有效地使用它们并提高其性能至关重要。让我们分解 RNN 内部的主要操作：

**2.2.1：正向传播** 在正向传播中，RNN 逐个步骤处理数据。对于每个时间步，它将当前输入与先前的隐藏状态结合来计算新的隐藏状态和输出。该模型使用固有的循环函数，这意味着每个输出都依赖于先前的计算。像 sigmoid 或 tanh 这样的函数通常用于引入非线性，帮助管理信息在隐藏层中的转换。

这里是如何进行数学计算的：

初始时，我们将隐藏状态 `h` 设置为零向量。这可以用数学表示为：

![隐藏状态初始化 - 作者图片](img/e749aeb85a43ad535d639116d13560ad.png)

隐藏状态初始化 - 作者图片

或者用 Python 术语来说：

```py
h = np.zeros((1, self.hidden_size))
```

当我们遍历序列中的每个输入时，我们根据先前的隐藏状态 *h*(t_−1)​、当前输入 _x*t* 和相关的权重和偏置计算时间步 *t* 的新隐藏状态 _h*t*：

![隐藏状态更新公式 - 作者图片](img/e9aafb1c5c5878c78dd4d1e75ddc0b87.png)

隐藏状态更新公式 - 作者图片

我们可以定义 U、W 和 b_h 如下：

```py
self.weights_ih = np.random.randn(input_size, hidden_size) * 0.01
self.weights_hh = np.random.randn(hidden_size, hidden_size) * 0.01
self.weights_ho = np.random.randn(hidden_size, output_size) * 0.01
```

这里：

+   ***U*** 是 `self.weights_ih`，连接输入层和隐藏层的权重矩阵。

+   ***W*** 是 `self.weights_hh`，连接一个时间步的隐藏层到下一个时间步的权重矩阵。

+   _**b_h**_ 是 `self.bias_h`，隐藏层的偏置项。

+   tanh 表示双曲正切函数，将非线性引入方程中。

这与 `forward` 方法中的循环相对应，该循环遍历每个输入。

时间步 *t* 的输出，我们称之为 _y*t*，然后通过另一组权重和偏置从隐藏状态计算得出：

![输出公式 - 作者图片](img/520b4d3351baa1fc01d6955d4cf236c7.png)

输出公式 - 作者图片

在这个情况下：

+   ***V*** 是 `self.weights_ho`，从隐藏层到输出层的权重矩阵。

+   _**b_o**_ 是 `self.bias_o`，输出层的偏置。

代码 `y = np.dot(h, self.weights_ho) + self.bias_o` 对应这个方程，它基于最终时间步的隐藏状态生成输出。

**时间反向传播（BPTT）** 训练 RNNs 涉及一种特殊的反向传播，称为 BPTT。与传统反向传播不同，BPTT 涵盖时间范围 - 它展开整个数据序列，在每个时间步应用反向传播。这种方法计算每个输出的梯度，然后用于调整权重并减少整体损失。然而，BPTT 可能很复杂且资源密集，并且容易受到梯度消失和梯度爆炸等问题的影响，这些问题可能会干扰网络从较长的序列中学习数据的能力。

给定一个包含 T 个时间步的序列，并假设每个时间步 *t* 都有一个简单的损失函数 *L*，例如回归任务中的均方误差或分类任务中的交叉熵，总损失 _Ltotal_ 是每个时间步损失的加和：

![总损失公式 - 作者图片](img/e1973f5ac8abd614d4d45c4c7c6687f8.png)

总损失公式 – 作者图片

为了更新权重，我们需要计算 _Ltotal_ 相对于权重的梯度。对于权重矩阵 *U*（输入到隐藏），*W*（隐藏到隐藏），和 *V*（隐藏到输出），我们有：

![权重梯度 - 作者图片](img/5f601d73e58bd31ceb6816351ab44b57.png)

权重梯度 – 作者图片

这些梯度是通过链式法则计算的。从最终的时间步开始，向后移动：

![输出链式法则公式 - 作者图片](img/85c59cda8f4f8f5004c607b73c0235f0.png)

输出链式法则公式 – 作者图片

其中：

+   **∂L*t*/∂y*t** 是在时间步 *t* 处的损失函数相对于输出 _y*t* 的导数。

+   **∂y*t*/∂V** 可以直接计算为隐藏状态 _h*t*，因为 _y*t* = V_h*t* + b_o*。

对于 *W* 和 *U*，计算涉及到网络的递归性质：

![隐藏和初始状态链式法则公式 - 作者图片](img/e78249f4cf3aedfd4bcd68243a73c8f5.png)

隐藏和初始状态链式法则公式 – 作者图片

这里，**∂Lt+1 / ∂ht+1** 指的是在时间步 *t*+1 处的损失梯度相对于 *t*+1 处的隐藏状态，这反过来又依赖于 *t* 处的隐藏状态。这种递归关系构成了 BPTT 的核心。

**权重更新** 计算完梯度后，使用优化算法（如随机梯度下降（SGD））更新权重：

![权重更新公式 - 作者图片](img/bfb0da935cd5355244e859ce4e6ca360.png)

权重更新公式 – 作者图片

*η* 是学习率。

**针对序列数据的特定损失函数** 使用的损失函数类型可以极大地影响 RNN 的学习方式。对于回归任务，例如预测时间序列中的未来值，通常使用均方误差（MSE）。对于分类任务，如预测文本中的下一个单词，更常见的是使用交叉熵。这些损失函数在每个时间步进行计算，一个序列的总损失是这些个别损失的加和，从而清晰地展示了 RNN 在整个序列上的性能。

## 3: 训练 RNN 的挑战

训练 RNN 面临独特的挑战，尤其是梯度消失和爆炸问题。理解这些问题对于有效地优化 RNN 至关重要：

### 3.1: 梯度消失

当使用反向传播训练 RNN 时，损失函数的梯度通过网络向后传递以更新权重。在更深层的网络层中，由于它们在每层传播时乘以小的数字（小于一），这些梯度可以呈指数减少。这种减少可能导致梯度接近零，使得网络难以有效学习和更新其权重，尤其是在学习长序列的依赖关系时。

梯度消失问题在反向传播期间通过连续乘以小于一的梯度大小来数学表示。在简单的 RNN 中，这可以表示为：

![梯度消失 - 图片由作者提供](img/dbdf93ca87df2a6d39964df941449a6c.png)

梯度消失 – 图片由作者提供

其中：

+   **L** 是损失函数，

+   **W** 是 RNN 的权重矩阵，

+   **h_t** 是时间步 *t* 时的隐藏状态，

+   **T** 是总时间步数，

+   **∂_h*t/*∂*h*(t-1)_** 代表当前隐藏状态相对于前一个隐藏状态的梯度，

+   **∂*L/*∂_h*T** 是损失相对于最终隐藏状态的梯度。

如果项 **∂_h*t/*∂*h*(t_**-1**) 小于 1，在反向传播期间多次乘以许多时间步，会导致梯度呈指数衰减，可能接近零，因此有“梯度消失”这一术语。

### 3.2: 爆炸梯度

从另一方面来看，如果梯度较大（大于一），它们在反向传播期间可以呈指数增长。这会导致权重的大幅更新，可能导致学习过程变得不稳定。网络可能因此产生非数字（NaN）或无限大的输出。

当梯度大于一时，爆炸梯度发生，这可能导致梯度呈指数增长：

![爆炸梯度 - 图片由作者提供](img/ddd9923b5ecdff906b640e1d31605356.png)

爆炸梯度 – 图片由作者提供

如果项 **∂*ht*​/∂*h*(t_−1)** 大于 1 并且被时间步长提升到幂次，它可以非常快地变得非常大，尤其是在 *t* 的较大值时，这会导致权重更新过大，从而在学习过程中造成不稳定。

### 3.3: 梯度裁剪

这种技术限制了反向传播中的梯度，以防止它们变得过大。通过将梯度保持在定义的范围内，它确保了它们不会导致更新过于极端。梯度裁剪易于实现，并已成为 RNN 训练的标准做法，有效地稳定了训练过程，而没有重大缺点。

梯度裁剪是缓解爆炸梯度问题的实际解决方案。从数学上讲，它可以如下应用：

![梯度裁剪公式 - 图片由作者提供](img/96683fc94b5849445b7057a51e4beaba.png)

梯度裁剪公式 – 图片由作者提供

在这里，∥⋅∥ 表示梯度的范数，阈值是范数的最大允许值。如果梯度范数超过此阈值，则将其缩放到阈值，同时保持梯度的方向，限制其幅度。

### 3.4: 调整初始化策略

RNN 权重的初始设置至关重要。Glorot (Xavier) 和 He 初始化等方法有助于在网络中保持激活和梯度的适当方差，这些方法根据输入和输出神经元的数量调整初始权重的规模，促进网络中更稳定的梯度流动。

Glorot (Xavier) 初始化和 He 初始化在设置初始权重时考虑了网络层的规模：

**Glorot (Xavier) 初始化**

![Glorot 初始化公式 - 作者图片](img/73c84b79fc0c0286d38404cb608d4c38.png)

Glorot 初始化公式 – 作者图片

其中 _n*j* 是层 *j* 中的单元数，U 代表均匀分布。这旨在保持激活的方差在正向和反向传播过程中保持不变。

**He 初始化**

![He 初始化公式 - 作者图片](img/fa1f85757b7d8ea816192f64ff186401.png)

He 初始化公式 – 作者图片

其中 *W* 是权重矩阵，其值从均值为 0、方差为 2/n_j 的正态分布中抽取，_n*j* 是层 *j* 中的单元数。这种初始化特别适合 ReLU 激活层。

## 4: 从头构建 RNN

对于这个演示，我们将使用 [Air passenger dataset](https://github.com/jbrownlee/Datasets/blob/master/airline-passengers.csv)，这是一个小型开源数据集，托管在 GitHub 上。

在深入代码之前，我建议您将这个笔记本放在旁边，以便更全面地了解代码。这个笔记本包含我们将在这个实现中使用的所有代码，您可以随意运行它并与之互动！

> [**models-from-scratch-python/Recurrent Neural Network/demo.ipynb at main ·…**](https://github.com/cristianleoo/models-from-scratch-python/blob/main/Recurrent%20Neural%20Network/demo.ipynb)

让我们深入了解代码中每个组件的细节，以创建一个关于如何从头实现这个 RNN 的全面指南！

```py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

我们首先导入必要的库。NumPy 对于矩阵操作至关重要，这是神经网络计算的基础。Pandas 用于数据处理和分析（在这种情况下特别有用，用于处理时间序列数据），Matplotlib 用于绘图（用于可视化训练进度或模型预测）。

### 4.1: 定义 RNN 类

```py
class RNN:
    def __init__(self, input_size, hidden_size, output_size, init_method="random"):
        self.weights_ih, self.weights_hh, self.weights_ho = self.initialize_weights(input_size, hidden_size, output_size, init_method)
        self.bias_h = np.zeros((1, hidden_size))
        self.bias_o = np.zeros((1, output_size))
        self.hidden_size = hidden_size

    def initialize_weights(self, input_size, hidden_size, output_size, method):
        if method == "random":
            weights_ih = np.random.randn(input_size, hidden_size) * 0.01
            weights_hh = np.random.randn(hidden_size, hidden_size) * 0.01
            weights_ho = np.random.randn(hidden_size, output_size) * 0.01
        elif method == "xavier":
            weights_ih = np.random.randn(input_size, hidden_size) / np.sqrt(input_size / 2)
            weights_hh = np.random.randn(hidden_size, hidden_size) / np.sqrt(hidden_size / 2)
            weights_ho = np.random.randn(hidden_size, output_size) / np.sqrt(hidden_size / 2)
        elif method == "he":
            weights_ih = np.random.randn(input_size, hidden_size) * np.sqrt(2 / input_size)
            weights_hh = np.random.randn(hidden_size, hidden_size) * np.sqrt(2 / hidden_size)
            weights_ho = np.random.randn(hidden_size, output_size) * np.sqrt(2 / hidden_size)
        else:
            raise ValueError("Invalid initialization method")
        return weights_ih, weights_hh, weights_ho

    def forward(self, inputs):
        h = np.zeros((1, self.hidden_size))
        self.last_inputs = inputs
        self.last_hs = {0: h}

        for i, x in enumerate(inputs):
            x = x.reshape(1, -1)  # Ensure x is a row vector
            h = np.tanh(np.dot(x, self.weights_ih) + np.dot(h, self.weights_hh) + self.bias_h)
            self.last_hs[i + 1] = h

        y = np.dot(h, self.weights_ho) + self.bias_o
        self.last_outputs = y
        return y

    def backprop(self, d_y, learning_rate, clip_value=1):
        n = len(self.last_inputs)

        d_y_pred = (self.last_outputs - d_y) / d_y.size
        d_Whh = np.zeros_like(self.weights_hh)
        d_Wxh = np.zeros_like(self.weights_ih)
        d_Why = np.zeros_like(self.weights_ho)
        d_bh = np.zeros_like(self.bias_h)
        d_by = np.zeros_like(self.bias_o)
        d_h = np.dot(d_y_pred, self.weights_ho.T)

        for t in reversed(range(1, n + 1)):
            d_h_raw = (1 - self.last_hs[t] ** 2) * d_h
            d_bh += d_h_raw
            d_Whh += np.dot(self.last_hs[t - 1].T, d_h_raw)
            d_Wxh += np.dot(self.last_inputs[t - 1].reshape(1, -1).T, d_h_raw)
            d_h = np.dot(d_h_raw, self.weights_hh.T)

        for d in [d_Wxh, d_Whh, d_Why, d_bh, d_by]:
            np.clip(d, -clip_value, clip_value, out=d)

        self.weights_ih -= learning_rate * d_Wxh
        self.weights_hh -= learning_rate * d_Whh
        self.weights_ho -= learning_rate * d_Why
        self.bias_h -= learning_rate * d_bh
        self.bias_o -= learning_rate * d_by
```

这是我们的 RNN 的蓝图。我们将在该类中定义 RNN 的初始化、前向传播和反向传播。

**RNN 初始化**

```py
class RNN:
  def __init__(self, input_size, hidden_size, output_size, init_method="random"):
    self.weights_ih, self.weights_hh, self.weights_ho = self.initialize_weights(input_size, hidden_size, output_size, init_method)
    self.bias_h = np.zeros((1, hidden_size))
    self.bias_o = np.zeros((1, output_size))
    self.hidden_size = hidden_size
```

`__init__` 方法使用每层的神经元数量（输入、隐藏、输出）和权重初始化方法初始化 RNN。

```py
self.weights_ih, self.weights_hh, self.weights_ho = self.initialize_weights(input_size, hidden_size, output_size, init_method)
```

在这里，我们调用`initialize_weights`方法来根据指定的初始化方法设置权重——‘random’，‘xavier’，或‘he’。每一组权重连接网络的不同层：`weights_ih`连接输入层到隐藏层，`weights_hh`连接隐藏层到下一个时间步的自身（捕捉 RNN 的“递归”部分），而`weights_ho`连接隐藏层到输出层。

```py
self.bias_h = np.zeros((1, hidden_size))
self.bias_o = np.zeros((1, output_size))
```

偏置初始化为零向量，这些向量将在训练过程中进行调整。有一个偏置用于隐藏层，还有一个用于输出层。

**正向传播方法**

```py
def forward(self, inputs):
    h = np.zeros((1, self.hidden_size))
    self.last_inputs = inputs
    self.last_hs = {0: h}

    for i, x in enumerate(inputs):
        x = x.reshape(1, -1)  # Ensure x is a row vector
        h = np.tanh(np.dot(x, self.weights_ih) + np.dot(h, self.weights_hh) + self.bias_h)
        self.last_hs[i + 1] = h

    y = np.dot(h, self.weights_ho) + self.bias_o
    self.last_outputs = y
    return y
```

`forward` 函数接受一个输入序列，并通过 RNN 处理它。它通过遍历序列长度来计算隐藏状态和最终输出。

```py
h = np.zeros((1, self.hidden_size))
```

这将隐藏状态初始化为零向量。随着网络看到更多的输入序列，这个状态将被更新以捕获输入信息。

```py
for i, x in enumerate(inputs):
    x = x.reshape(1, -1)  # Ensure x is a row vector
    h = np.tanh(np.dot(x, self.weights_ih) + np.dot(h, self.weights_hh) + self.bias_h)
    self.last_hs[i + 1] = h
```

对于序列中的每个输入，代码将输入重塑为行向量，然后使用当前输入、前一个隐藏状态、权重和偏置更新隐藏状态。`np.tanh` 函数引入了复杂模式识别所需的非线性。

```py
y = np.dot(h, self.weights_ho) + self.bias_o
```

处理完整个序列后，我们使用最后一个隐藏状态、连接隐藏层和输出层的权重以及输出偏置来计算输出。

**时间反向传播**

```py
def backprop(self, d_y, learning_rate, clip_value=1):
    n = len(self.last_inputs)

    d_y_pred = (self.last_outputs - d_y) / d_y.size
    d_Whh = np.zeros_like(self.weights_hh)
    d_Wxh = np.zeros_like(self.weights_ih)
    d_Why = np.zeros_like(self.weights_ho)
    d_bh = np.zeros_like(self.bias_h)
    d_by = np.zeros_like(self.bias_o)
    d_h = np.dot(d_y_pred, self.weights_ho.T)

    for t in reversed(range(1, n + 1)):
        d_h_raw = (1 - self.last_hs[t] ** 2) * d_h
        d_bh += d_h_raw
        d_Whh += np.dot(self.last_hs[t - 1].T, d_h_raw)
        d_Wxh += np.dot(self.last_inputs[t - 1].reshape(1, -1).T, d_h_raw)
        d_h = np.dot(d_h_raw, self.weights_hh.T)

    for d in [d_Wxh, d_Whh, d_Why, d_bh, d_by]:
        np.clip(d, -clip_value, clip_value, out=d)

    self.weights_ih -= learning_rate * d_Wxh
    self.weights_hh -= learning_rate * d_Whh
    self.weights_ho -= learning_rate * d_Why
    self.bias_h -= learning_rate * d_bh
    self.bias_o -= learning_rate * d_by
```

`backprop` 方法实现了 BPTT 算法。它为每个时间步计算梯度，并相应地更新权重和偏置。此外，它通过使用`np.clip`进行梯度裁剪，以防止梯度爆炸问题。

### 4.2: 提前停止机制

```py
class EarlyStopping:
   def __init__(self, patience=7, verbose=False, delta=0):
        self.patience = patience
        self.verbose = verbose
        self.counter = 0
        self.best_score = None
        self.early_stop = False
        self.delta = delta

    def __call__(self, val_loss):
        score = -val_loss

        if self.best_score is None:
            self.best_score = score

        elif score < self.best_score + self.delta:
            self.counter += 1

            if self.counter >= self.patience:
                self.early_stop = True
        else:
            self.best_score = score
            self.counter = 0
```

这个类在训练过程中提供提前停止机制。如果在一定数量的 epoch 后（`patience`）验证损失没有改善，则停止训练以防止过拟合。

我不会深入解释这个类的说明，因为我已经在之前的文章中详细解释过了：

> [**深度 CNN 背后的数学——AlexNet**](https://towardsdatascience.com/the-math-behind-deep-cnn-alexnet-738d858e5a2f)

### 4.3: RNN 训练器类：

```py
class RNNTrainer:
    def __init__(self, model, loss_func='mse'):
        self.model = model
        self.loss_func = loss_func
        self.train_loss = []
        self.val_loss = []

    def calculate_loss(self, y_true, y_pred):
        if self.loss_func == 'mse':
            return np.mean((y_pred - y_true)**2)

        elif self.loss_func == 'log_loss':
            return -np.mean(y_true*np.log(y_pred) + (1-y_true)*np.log(1-y_pred))

        elif self.loss_func == 'categorical_crossentropy':
            return -np.mean(y_true*np.log(y_pred))

        else:
            raise ValueError('Invalid loss function')

    def train(self, train_data, train_labels, val_data, val_labels, epochs, learning_rate, early_stopping=True, patience=10, clip_value=1):
        if early_stopping:
            early_stopping = EarlyStopping(patience=patience, verbose=True)
        for epoch in range(epochs):
            for X_train, y_train in zip(train_data, train_labels):
                outputs = self.model.forward(X_train)
                self.model.backprop(y_train, learning_rate, clip_value)
                train_loss = self.calculate_loss(y_train, outputs)
                self.train_loss.append(train_loss)

            val_loss_epoch = []
            for X_val, y_val in zip(val_data, val_labels):
                val_outputs = self.model.forward(X_val)
                val_loss = self.calculate_loss(y_val, val_outputs)
                val_loss_epoch.append(val_loss)

            val_loss = np.mean(val_loss_epoch)
            self.val_loss.append(val_loss)

            if early_stopping:
                early_stopping(val_loss)

                if early_stopping.early_stop:
                    print(f"Early stopping at epoch {epoch} | Best validation loss = {-early_stopping.best_score:.3f}")
                    break

            if epoch % 10 == 0:
                print(f'Epoch {epoch}: Train loss = {train_loss:.4f}, Validation loss = {val_loss:.4f}')

    def plot_gradients(self):
        for i, gradients in enumerate(zip(*self.gradients)):
            plt.plot(gradients, label=f'Neuron {i}')

        plt.xlabel('Time step')
        plt.ylabel('Gradient')
        plt.title('Gradients for each neuron over time')
        plt.legend()
        plt.show()
```

这个类封装了训练过程。它负责运行正向传播和反向传播，在每个 epoch 后计算损失，并维护训练和验证损失的记录。

**训练方法**

```py
def train(self, train_data, train_labels, val_data, val_labels, epochs, learning_rate, early_stopping=True, patience=10, clip_value=1):
    if early_stopping:
        early_stopping = EarlyStopping(patience=patience, verbose=True)
    for epoch in range(epochs):
        for X_train, y_train in zip(train_data, train_labels):
            outputs = self.model.forward(X_train)
            self.model.backprop(y_train, learning_rate, clip_value)
            train_loss = self.calculate_loss(y_train, outputs)
            self.train_loss.append(train_loss)

        val_loss_epoch = []
        for X_val, y_val in zip(val_data, val_labels):
            val_outputs = self.model.forward(X_val)
            val_loss = self.calculate_loss(y_val, val_outputs)
            val_loss_epoch.append(val_loss)

        val_loss = np.mean(val_loss_epoch)
        self.val_loss.append(val_loss)

        if early_stopping:
            early_stopping(val_loss)

            if early_stopping.early_stop:
                print(f"Early stopping at epoch {epoch} | Best validation loss = {-early_stopping.best_score:.3f}")
                break

        if epoch % 10 == 0:
            print(f'Epoch {epoch}: Train loss = {train_loss:.4f}, Validation loss = {val_loss:.4f}')
```

在这里，我们定义了将训练 RNN 模型的训练方法。它循环遍历指定的 epoch 数，通过模型处理训练数据，应用反向传播，并跟踪训练和验证损失。

### 4.4: 数据加载和预处理

```py
class TimeSeriesDataset:
    def __init__(self, url, look_back=1, train_size=0.67):
        self.url = url
        self.look_back = look_back
        self.train_size = train_size

    def load_data(self):
        df = pd.read_csv(self.url, usecols=[1])
        df = self.MinMaxScaler(df.values)  # Convert DataFrame to numpy array
        train_size = int(len(df) * self.train_size)
        train, test = df[0:train_size,:], df[train_size:len(df),:]
        return train, test

    def MinMaxScaler(self, data):
        numerator = data - np.min(data, 0)
        denominator = np.max(data, 0) - np.min(data, 0)
        return numerator / (denominator + 1e-7)

    def create_dataset(self, dataset):
        dataX, dataY = [], []
        for i in range(len(dataset)-self.look_back-1):
            a = dataset[i:(i+self.look_back), 0]
            dataX.append(a)
            dataY.append(dataset[i + self.look_back, 0])
        return np.array(dataX), np.array(dataY)

    def get_train_test(self):
        train, test = self.load_data()
        trainX, trainY = self.create_dataset(train)
        testX, testY = self.create_dataset(test)
        return trainX, trainY, testX, testY
```

这个类处理时间序列数据的加载、预处理和批处理。它旨在简化将数据输入到 RNN 中的处理。

```py
def load_data(self):
        df = pd.read_csv(self.url, usecols=[1])
        df = self.MinMaxScaler(df.values)  # Convert DataFrame to numpy array
        train_size = int(len(df) * self.train_size)
        train, test = df[0:train_size,:], df[train_size:len(df),:]
        return train, test
```

此方法从指定的 URL 的 CSV 文件加载数据。它使用 Pandas 处理 CSV 并提取必要的列。

```py
def MinMaxScaler(self, data):
    numerator = data - np.min(data, 0)
    denominator = np.max(data, 0) - np.min(data, 0)
    return numerator / (denominator + 1e-7)
```

这是一个将数据缩放到 0 到 1 之间的归一化函数。在时间序列和其他类型的数据处理中，这是一种常见的做法，有助于神经网络更有效地学习。

```py
def create_dataset(self, dataset):
    dataX, dataY = [], []
    for i in range(len(dataset)-self.look_back-1):
        a = dataset[i:(i+self.look_back), 0]
        dataX.append(a)
        dataY.append(dataset[i + self.look_back, 0])
    return np.array(dataX), np.array(dataY)
```

它将加载的数据重新格式化为一个合适的格式，其中`dataX`包含模型的输入序列，而`dataY`包含每个序列的相应标签或目标。

```py
def get_train_test(self):
    train, test = self.load_data()
    trainX, trainY = self.create_dataset(train)
    testX, testY = self.create_dataset(test)
    return trainX, trainY, testX, testY
```

这根据指定的比例将加载的数据分为训练集和测试集。

**加载数据和准备**

```py
url = 'https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv'
dataset = TimeSeriesDataset(url, look_back=1)
trainX, trainY, testX, testY = dataset.get_train_test()
```

在这里，我们指定数据集的 URL，使用`look_back`为 1 实例化`TimeSeriesDataset`，这意味着每个输入序列（用于训练 RNN）将包含 1 个时间步长。然后数据被分为训练集和测试集。

```py
trainX = np.reshape(trainX, (trainX.shape[0], 1, trainX.shape[1]))
testX = np.reshape(testX, (testX.shape[0], 1, testX.shape[1]))
```

输入数据需要重新塑形以符合 RNN 输入要求，通常期望数据格式为[samples, time steps, features]。

### 4.5：训练 RNN

```py
rnn = RNN(look_back, 256, 1, init_method='xavier')
trainer = RNNTrainer(rnn, 'mse')
trainer.train(trainX, trainY, testX, testY, epochs=100, learning_rate=0.01, early_stopping=True, patience=10, clip_value=1)
```

RNN 模型使用 Xavier 初始化实例化，然后使用`RNNTrainer`进行训练。训练器使用均方误差（‘mse'）作为损失函数，适用于回归任务，如时间序列预测。

此实现涵盖了设置、训练和使用 RNN 进行简单时间序列预测任务所需的所有基本组件。代码结构便于理解和修改，以适应更复杂或不同类型的序列建模任务。

## 5：高级 RNN 架构

### 5.1：长短期记忆网络（LSTMs）

LSTMs 是一种旨在解决传统 RNN 局限性的 RNN 架构，特别是梯度消失问题。它们具有独特的内部结构，显著增强了处理序列的能力。

LSTMs 有一个专门的记忆单元，可以存储信息很长时间。它们的有效性来自于它们使用的门控机制：输入门、遗忘门和输出门。这些门控制信息流，确定在每个步骤中保留或删除什么信息以及输出什么。这个门控系统允许对记忆单元进行精确更新，根据需要添加或删除信息。

多亏了这些门控机制，LSTMs 在管理长期依赖关系方面表现出色，这使得它们适合像语言建模这样的任务，其中文本早期的内容会影响理解或预测。它们也擅长时间序列预测，在预测未来事件时，过去的信息至关重要。

### 5.2：门控循环单元（GRUs）

GRUs 是 RNN 的简化变体，通过修改 LSTM 设计以实现类似的结果，但复杂性更低。它们以其效率著称

GRU（门控循环单元）将输入门和遗忘门合并为一个单一的“更新门”，并合并细胞状态和隐藏状态。这种更简单的结构降低了模型的复杂性，这可能导致更快的计算和更低的内存使用——当计算资源有限时，这些好处尤其有价值。

当 LSTMs（长短期记忆网络）由于其复杂性可能导致过拟合或需要更快训练时，GRUs 通常比 LSTMs 更受欢迎。它们在许多不涉及非常长期依赖的任务上表现良好。

### 5.3: 双向 RNNs

双向 RNN（Bi-RNN）通过同时以正向和反向处理数据来增强传统的 RNN。

在 Bi-RNN（双向循环神经网络）中，每个序列通过两个独立的循环层进行处理——一个正向和一个反向——这两个层都连接到同一个输出层。这种设置使得网络能够同时从过去和未来的上下文中学习，从而提高模型在整个序列中利用可用信息的能力。

这种双向方法在理解完整上下文至关重要的任务中特别有用，例如在语音识别中，它通过考虑先前的和后续的声音来帮助解释语音，或在文本翻译中，在翻译之前理解整个句子可以增强准确性。

这些高级 RNN 架构通过结构创新提高了它们捕捉时间依赖性的能力，并在广泛的序列建模任务中提供稳健的解决方案。它们能够在时间上维持上下文并从多个方向学习序列，这使得它们成为机器学习从业者宝贵的工具。

## 6: 结论

在本文中，我们仔细研究了循环神经网络（RNN），重点关注它们的工作原理、在训练过程中面临的挑战以及一些提高其有效性的复杂设计。以下是详细说明：

我们研究了 RNN（循环神经网络）的结构，强调了它们通过内部记忆状态处理序列的独特能力。我们涵盖了如正向传播和时间反向传播（BPTT）等基本过程，解释了这些过程是如何针对处理序列而量身定制的。

最后，我们指出了诸如梯度消失和梯度爆炸等可能导致训练失败的巨大障碍。我们讨论了如梯度裁剪和特定的初始化策略等解决方案，这些方法有助于稳定训练过程并增强网络从更长序列中学习的能力。

## 参考文献

+   Brownlee, J. *每日最低气温数据集*. 从[`raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv`](https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv)检索

+   Towards Data Science. (n.d.). *深度神经网络微调背后的数学*. 从[`medium.com/towards-data-science/the-math-behind-fine-tuning-deep-neural-networks-8138d548da69`](https://medium.com/towards-data-science/the-math-behind-fine-tuning-deep-neural-networks-8138d548da69)获取。

+   Towards Data Science. (n.d.). *深度 CNN 背后的数学——AlexNet*. 从[`medium.com/towards-data-science/the-math-behind-deep-cnn-alexnet-738d858e5a2f`](https://medium.com/towards-data-science/the-math-behind-deep-cnn-alexnet-738d858e5a2f)获取。

+   Goodfellow, I., Bengio, Y., & Courville, A. (2016). *深度学习*. MIT 出版社。

* * *

您已到达文章末尾——做得好！我希望您觉得这篇文章有启发性。如果您喜欢它，请考虑给它点赞并关注以获取更多类似内容。我的目标是通过对从零开始重建流行算法来使机器学习变得神秘，并使每个人都能理解。请继续关注更多更新！
