# Gated Recurrent Units（门控循环单元）背后的数学

> 原文：[`towardsdatascience.com/the-math-behind-gated-recurrent-units-854d88aded65`](https://towardsdatascience.com/the-math-behind-gated-recurrent-units-854d88aded65)

![由 DALL-E 生成的图像](img/1fd9d3a1d781eec39668959c7b77ef17.png)

由 DALL-E 生成的图像

Gated Recurrent Units（GRUs）是一种强大的循环神经网络（RNN），旨在高效地处理序列数据。在这篇文章中，我们将探讨 GRUs 是什么，它们的数学原理，并将在 Python 中从头开始构建一个实现。

***

## 目录

**1：理解基础知识** ∘ 1.1：什么是 GRUs？ ∘ 1.2：与 LSTMs 和传统 RNNs 的比较 **2：GRUs 的架构** ∘ 2.1：GRU 单元结构 **3：GRUs 的数学** ∘ 3.1：更新门 ∘ 3.2：重置门 ∘ 3.3：候选激活 ∘ 3.4：逐步示例 **4：在 Python 中从头开始构建 GRU** ∘ 4.1：导入和自定义类 ∘ 4.2：GRU 类 ∘ 4.3：GRUTrainer 类 ∘ 4.4：TimeSeriesDataset 类 ∘ 4.5：训练 GRU 模型 **5：结论**

***

## 1：理解基础知识

### 1.1：什么是 GRUs？

GRUs，或称为门控循环单元，是一种由 Kyunghyun Cho 及其同事在 2014 年引入的循环神经网络（RNN）。将 GRUs 视为传统 RNN 的更智能版本，旨在更有效地处理数据序列。

想象你正在通过反复听歌来学习一首歌。一个基本的 RNN 可能会在到达歌曲结尾时忘记歌曲的开头。GRUs 通过使用控制记住和忘记哪些信息的门来解决这个问题。

GRUs 通过将输入门和忘记门合并为一个更新门，并添加一个重置门来简化长短期记忆（LSTM）网络的结构。这使得它们训练更快，更容易处理，同时仍然能够长时间记住重要信息。

> **更新门**：这个门决定多少过去的信息应该被传递到未来。
> 
> **重置门**：这个门决定要忘记多少过去的信息。

这些门帮助 GRUs 在记住重要细节和忘记不重要细节之间保持平衡，类似于你可能会专注于记住一首歌的旋律而忽略背景噪音。

GRUs 非常适合处理数据以序列形式到来的任务，如预测股市、理解语言，甚至生成音乐。它们通过跟踪过去的信息并利用这些信息做出更好的预测来学习数据中的模式。这使得它们在理解先前数据点上下文至关重要的任何应用中都非常有用。

### 1.2：与 LSTMs 和传统 RNNs 的比较

要了解 GRUs 的位置，让我们将它们与 LSTMs 和 Vanilla RNNs 进行比较。

**Vanilla RNNs**（普通循环神经网络）可以看作是循环神经网络的原始版本。它们通过从一个时间步传递信息到下一个时间步来工作，就像接力赛跑中每个运动员将接力棒传给下一个运动员。然而，它们有一个很大的缺陷：*它们在长序列中倾向于忘记事情*。这是由于梯度消失问题导致的，这使得它们难以在数据中学习长期依赖。

这里是我之前关于循环神经网络的文章，其中我们从头开始构建它们：

> [**循环神经网络背后的数学**](https://towardsdatascience.com/the-math-behind-recurrent-neural-networks-2de4e0098ab8)

**LSTMs**（长短期记忆网络）是为了解决这个问题而设计的。它们使用一个更复杂的结构，具有三种类型的门：*输入门、遗忘门和输出门*。这些门就像一个复杂的文件系统，决定保留什么信息，更新什么信息，以及丢弃什么信息。这使得 LSTMs 能够在长时间内记住重要信息，因此在需要跨多个时间步长上下文的情况下非常出色，如理解文本段落或识别长时间序列中的模式。

这里是我之前关于 LSTM 的文章：

> [**LSTM 背后的数学**](https://towardsdatascience.com/the-math-behind-lstm-9069b835289d)

**GRUs**（门控循环单元）是 LSTMs（长短期记忆网络）的简化版本。它们通过将输入门和遗忘门合并为一个更新门，并添加一个重置门来简化事物。这使得 GRUs 比 LSTMs 计算量更小，训练速度更快，同时仍然能够有效地处理长期依赖。

## 2: GRUs 的架构

![门控循环单元图 - 作者提供](img/d509b73b64d1a769a6c7cf2c3443148d.png)

门控循环单元图 – 作者提供

### 2.1: GRU 单元结构

现在，让我们看看单个 GRU 单元内部。一个 GRU 单元可以被视为工厂中的一个小型控制单元，它决定保留多少旧信息以及添加多少新信息。它是通过两个主要组件来做到这一点的：更新门和重置门。让我们更详细地探讨这两个概念。

**更新门**：这个门就像一个智能过滤器。它确定应该向前传递多少过去的信息。如果更新门决定某条信息很重要，它就会保留它；否则，它就会丢弃它。

**重置门**：这个门决定忘记多少过去的信息。当重置门被激活时，它允许细胞忽略部分过去的数据，这有助于关注新的、相关的信息。

每个 GRU 单元接收当前输入和前一个隐藏状态（就像对之前发生的事情的记忆）。更新门是通过当前输入和前一个隐藏状态计算得出的。这有助于细胞决定保留多少过去的信息。

重置门以类似的方式计算，使用当前输入和前一个隐藏状态。这个门有助于决定应该忘记多少过去信息。

应用重置门后，通过结合当前输入和前一个状态创建了一个新的隐藏状态的候选。这个候选代表了可能添加到隐藏状态中的潜在新信息。

更新门随后通过混合前一个隐藏状态和候选激活来决定最终的隐藏状态。这种混合确保了保留重要的过去信息，同时结合了相关的新信息。

## 3: GRU 的数学

在本节中，我们将探讨 GRU 背后的数学原理。我建议您查看文章顶部的 GRU 架构图，这将有助于您更清楚地了解数据如何流动和转换。

### 3.1: 更新门

正如我们之前所说的，更新门决定了过去信息中应该有多少被传递到当前状态。这个门帮助 GRU 在长序列中保留重要信息，使其在处理序列数据时非常有效。

更新门 _z*t*​ 使用当前输入 _x*t*​ 和前一个隐藏状态 _h*t*−1​ 来计算。更新门的公式是：

![更新门公式 – 作者图片](img/51d133386c3d6ed82d704d900b721033.png)

更新门公式 – 作者图片

这里：

+   **𝑧_𝑡 i** 是时间步 t 的更新门。

+   **𝜎** 是 sigmoid 激活函数，它将输出压缩到 0 和 1 之间。

+   **𝑊_𝑧​** 是更新门的权重矩阵。

+   **ℎ_𝑡−1** 是前一个时间步的隐藏状态。

+   **𝑥_𝑡​** 是当前输入。

+   **[_h*t*−1​, _x*t*​]** 表示前一个隐藏状态和当前输入的连接。

让我们暂时关注 [_h*t*−1​, _x*t*​]，它代表了前一个隐藏状态 _h*t*−1​ 和当前输入 _x*t*​ 的连接。在连接中，两个向量首尾相连形成一个更大的向量。假设：

+   _h*t*−1​ 是一个大小为 *n* 的向量。

+   _x*t*​ 是一个大小为 *m* 的向量。

然后连接向量 [_h*t*−1​, _x*t*​] 是一个大小为 *n*+*m* 的新向量。

数学上，如果：

![前一个隐藏状态向量（左侧）和当前输入 x 向量（右侧）- 作者图片](img/ee5aa114212ea1838dfb8f0eae585f20.png)

前一个隐藏状态向量（左侧）和当前输入 x 向量（右侧） – 作者图片

然后连接向量 [*ht*−1​, *xt*​] 是：

![连接向量 – 作者图片](img/2e4b35d5e967e7d2e00bda3d78dd0db3.png)

连接向量 – 作者图片

这个新向量 [_h*t*−1​, _x*t*​] 结合了 _h*t*−1​ 的所有元素，然后是 _x*t*​ 的所有元素，形成一个大小为 *n*+*m* 的单列向量。连接确保了过去隐藏状态和当前输入都对计算有贡献。

让我们来看看 sigmoid 函数 *σ* 的作用，它定义为：

![Sigmoid 函数公式 - 作者图片](img/07aa65ad597c0271af04a0e1de210f7f.png)

Sigmoid 函数公式 – 作者图片

这个函数确保更新门 _z*t*_ 的值在 0 和 1 之间，这使得门可以作为一个过滤器。当 _z*t*_ 接近 1 时，意味着 GRU 应该保留大量过去信息。当 _z*t*_ 接近 0 时，意味着 GRU 应该更多地关注新信息。

将更新门想象成一个控制从过去到当前信息流动的阀门。如果阀门全开（即 _z*t*_ 接近 1），则允许大量过去信息通过。如果阀门几乎关闭（即 _z*t*_ 接近 0），则很少过去信息被向前传递。

这种机制允许 GRU 在记住重要的过去信息和整合新数据之间取得平衡，这对于像语言处理这样的任务至关重要，在这些任务中，前一个单词提供的上下文对于理解当前单词可能是至关重要的。

### 3.2：重置门

GRU 中的重置门帮助模型决定忘记多少过去信息。这是另一个关键组件，允许 GRU 有效地管理序列中的依赖关系。

重置门 _r*t*_ 是使用当前输入 _x*t*_ 和前一个隐藏状态 _h*t*−1_ 计算的。重置门的公式是：

![重置门公式 - 作者图片](img/cc023443813d7ceb49d1f54784c089af.png)

重置门公式 – 作者图片

这里：

+   _**r_t**_ 是时间步 *t* 的重置门。

+   ***σ*** 是 sigmoid 激活函数，它将输出压缩在 0 和 1 之间。

+   _**W_r**_ 是重置门的权重矩阵。

+   **_h*t*−1**_ 是前一个时间步的隐藏状态。

+   **_x*t*​** 是当前输入。

+   **[_h*t*−1​, _x*t*​]** 是前一个隐藏状态和当前输入的连接，如前所述。

将重置门想象成一个开关，它决定了在考虑新信息时应该忽略多少过去信息。如果重置门值 _r*t*_ 接近 0，则意味着应该大量忘记过去信息。如果 _r*t*_ 接近 1，则意味着大部分过去信息被保留。

在实际应用中，重置门允许 GRU 选择性地重置其内存，这在模型需要处理新的数据序列或上下文发生显著变化时特别有用。

### 3.3：候选激活

GRU 中的候选激活代表了可能更新隐藏状态的新信息。这一步将重置门关于考虑多少过去信息的决定与当前输入相结合。

候选激活 _h*t*​ 的计算如下：

![候选激活公式 - 作者图片](img/7746bf822e3c289d9845e1c0d5b641ba.png)

候选激活公式 – 作者图片

这里：

+   _**h_t**_ 是时间步 *t* 的候选激活。

+   **⁡tanh** 是双曲正切激活函数，输出介于 -1 和 1 之间的值。

+   *****W*** 是候选激活的权重矩阵。

+   **_r*t*** 是时间步 *t* 的重置门值（参见第 3.2 节）。

+   **_h*t*−1** 是前一个时间步的隐藏状态。

+   _**x_t**_ 是当前输入。

+   **[*rt*∗*ht*−1**，*xt***] 表示重置修改后的前一个隐藏状态和当前输入的连接。

在这种情况下，我们用 tanh 函数替换 sigmoid 函数。tanh 函数定义为：

![tanh 函数公式 - 作者图片](img/25d24c17ca93a81c25084c8f828c5bbf.png)

tanh 函数公式 – 作者图片

该函数输出介于 -1 和 1 之间的值，允许 GRU 将非线性引入模型并控制候选激活的范围。

将候选激活视为对新隐藏状态的提议，结合新的输入和相关的过去信息。重置门 _r*t*** 决定了在提议中包含多少之前的隐藏状态 _h*t*−1**。

如果 _r*t*** 接近 0，重置门实际上将过去隐藏状态置零，这意味着候选激活主要依赖于新的输入 _x*t***。如果 _r*t*** 接近 1，将考虑更多过去隐藏状态，将其与新的输入混合以形成 _h*t***。

候选激活 _h*t*** 然后对当前时间步的最终隐藏状态 _h*t*** 贡献。更新门 _z*t***（参见第 3.1 节）决定了多少候选激活与之前隐藏状态混合：

![更新隐藏状态公式 - 作者图片](img/c73b5ae98c06d191d0e5e146d3945da7.png)

更新隐藏状态公式 – 作者图片

其中：

+   **_z*t*** 是在时间步 *t* 的更新门值，使用 sigmoid 函数计算得出。它决定了之前隐藏状态 _h*t*−1** 和候选激活 _h*t*** 应该对新的隐藏状态贡献多少。

+   **_h*t*−1** 是前一个时间步的隐藏状态。它包含网络从过去输入中学到的信息。

+   **_h*t*（波浪线）** 是当前时间步的候选激活，使用重置门和当前输入计算得出。它代表可能更新隐藏状态的新信息。

+   **(1−_z*t*∗_h*t*−1**) 控制保留多少之前隐藏状态。当 _z*t*** 接近 0 时，之前隐藏状态 _h*t*−1** 的影响更大。

+   **_z*t*∗_h*t***（波浪线）决定了多少候选激活 _h*t*** 被添加到新的隐藏状态。当 _z*t*** 接近 1 时，候选激活 _h*t*** 的影响更大。

通过调整 _z*t***，GRU 可以在保留过去信息和融入新信息之间平滑过渡。这种平衡有助于 GRU 保留重要的历史背景，同时适应新输入，使其在处理具有不同依赖关系的序列数据时非常有效。

### 3.4: 逐步示例

为了理解 GRU 在实际中的工作原理，让我们一步一步地通过一个简单的例子。我们将使用一组虚构的数字来说明这个过程。

假设：

+   时间 *t* 的输入向量 _x*t* = [0.5]

+   前一个隐藏状态，_h*t*−1 = [0.3]

+   为了简化，更新门、重置门和候选激活的权重都是 1。

+   为了简化，偏差都是 0。

**步骤 1: 计算更新门**首先，我们计算更新门 _z*t*：

![更新门计算 - 图像由作者提供](img/7bb03f6f06dd05e350a048b37acbe083.png)

更新门计算 – 图像由作者提供

使用 sigmoid 函数：

![Sigmoid 函数应用于更新门 - 图像由作者提供](img/362f714437b24d896663b2b16fe25c61.png)

Sigmoid 函数应用于更新门 – 图像由作者提供

**步骤 2: 计算重置门**接下来，我们计算重置门 _r*t*：

![重置门计算 - 图像由作者提供](img/ec9ff37e28ec5326b6a565d1a0e43c7c.png)

重置门计算 – 图像由作者提供

再次使用 sigmoid 函数：

![Sigmoid 函数应用于重置门 - 图像由作者提供](img/bc7478d99e92534fe616e101a320fe22.png)

Sigmoid 函数应用于重置门 – 图像由作者提供

**步骤 3: 计算候选激活**现在，我们计算候选激活 _h*t*：

![候选激活计算 - 图像由作者提供](img/0ba27434d727a685a964616c5e8279da.png)

候选激活计算 – 图像由作者提供

使用 tanh 函数：

![tanh 函数应用于候选激活 - 图像由作者提供](img/56c23108fb6c97d23622c3e68bbfa970.png)

tanh 函数应用于候选激活 – 图像由作者提供

**步骤 4: 计算最终隐藏状态**最后，我们计算新的隐藏状态 _h*t*：

![最终隐藏状态计算 - 图像由作者提供](img/9e299583dfe3a5e0328cb37565b038e7.png)

最终隐藏状态计算 – 图像由作者提供

## 4: 在 Python 中从头开始构建 GRU

本节将指导您使用 Python 从头开始实现一个门控循环单元（GRU）网络。我们将使用航班乘客数据集来训练模型。我们将从 `seaborn` 库中导入数据集，该库对商业用途是免费的 [`github.com/mwaskom/seaborn/blob/master/LICENSE.md`](https://github.com/mwaskom/seaborn/blob/master/LICENSE.md)。

您可以在此处找到我们将要涵盖的所有代码：

> [**models-from-scratch-python/Gated Recurrent Unit/demo.ipynb at main ·…**](https://github.com/cristianleoo/models-from-scratch-python/blob/main/Gated%20Recurrent%20Unit/demo.ipynb)

### 4.1: 导入和自定义类

首先，我们需要导入构建和训练我们的 GRU 模型所需的所有必要库和自定义类。我们将使用 `numpy` 进行数值运算，`pandas` 进行数据集操作，`seaborn` 进行绘图。此外，我们将使用自定义类进行权重初始化和早期停止。

```py
import numpy as np
import pandas as pd
import seaborn as sns

# Custom classes (built from scratch)
from src.model import WeightInitializer
from src.trainer import EarlyStopping
```

这些自定义类（`WeightInitializer`和`EarlyStopping`）是在之前的一篇文章中创建的。`WeightInitializer`允许我们选择几种权重初始化技术，而`EarlyStopping`在性能没有显著改进时停止训练过程，以防止过拟合。

你可以在关于 LSTM 的文章中找到`WeightInitializer`和`EarlyStopping`的代码：

> [**LSTM 背后的数学**](https://towardsdatascience.com/the-math-behind-lstm-9069b835289d)

### 4.2: GRU 类

在这里，我们定义了`GRU`类，它包括初始化、前向传播和反向传播方法。

**初始化**`__init__`方法使用指定的*输入大小*、*隐藏大小*和*输出大小*初始化 GRU。它还使用自定义权重初始化器初始化权重和偏置。

```py
class GRU:
    def __init__(self, input_size, hidden_size, output_size, init_method='xavier'):
        self.input_size = input_size
        self.hidden_size = hidden_size
        self.output_size = output_size
        self.weight_initializer = WeightInitializer(method=init_method)

        # Initialize weights
        self.wz = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
        self.wr = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
        self.wh = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))

        # Initialize biases
        self.bz = np.zeros((hidden_size, 1))
        self.br = np.zeros((hidden_size, 1))
        self.bh = np.zeros((hidden_size, 1))

        # Initialize output layer weights and biases
        self.why = self.weight_initializer.initialize((output_size, hidden_size))
        self.by = np.zeros((output_size, 1))
```

首先，初始化存储输入、隐藏和输出层的尺寸作为类属性。它还创建了一个 WeightInitializer 的实例，使用指定的方法初始化权重，在这种情况下，使用 Xavier 初始化。

接下来，它初始化更新门（`wz`）、重置门（`wr`）和候选隐藏状态（`wh`）的权重。这些权重中的每一个都是一个矩阵，它结合了隐藏状态和输入维度。

之后，它初始化更新门（`bz`）、重置门（`br`）和候选隐藏状态（`bh`）的偏置。这些偏置是填充零的向量，每个隐藏单元一个。

最后，它初始化输出层的权重和偏置。权重（`why`）是一个矩阵，将隐藏状态连接到输出，而偏置（`by`）是一个填充零的向量，每个输出单元一个。

**激活函数**接下来，我们为 sigmoid 函数及其导数以及 tanh 函数的导数定义了静态方法。

```py
 @staticmethod
    def sigmoid(z):
        return 1 / (1 + np.exp(-z))

    @staticmethod
    def dsigmoid(y):
        return y * (1 - y)

    @staticmethod
    def dtanh(y):
        return 1 - y * y
```

**前向传播**`forward`方法处理每个时间步的输入，通过 GRU 单元计算重置门和更新门、候选激活和新的隐藏状态。

```py
 def forward(self, x):
        caches = []
        h_prev = np.zeros((self.hidden_size, 1))
        h = h_prev

        for t in range(x.shape[0]):
            x_t = x[t].reshape(-1, 1)
            combined = np.vstack((h_prev, x_t))

            z = self.sigmoid(np.dot(self.wz, combined) + self.bz)
            r = self.sigmoid(np.dot(self.wr, combined) + self.br)
            combined_r = np.vstack((r * h_prev, x_t))
            h_ = np.tanh(np.dot(self.wh, combined_r) + self.bh)

            h = (1 - z) * h_prev + z * h_

            cache = (h_prev, z, r, h_, x_t, combined, combined_r, h)
            caches.append(cache)

            h_prev = h

        y = np.dot(self.why, h) + self.by
        return y, caches
```

首先，它初始化一个名为`caches`的空列表来存储稍后用于反向传播的中间值。它还初始化先前的隐藏状态`h_prev`为一个大小等于隐藏层大小的零列向量。

```py
caches = []
h_prev = np.zeros((self.hidden_size, 1))
h = h_prev
```

然后，对于输入序列中的每个时间步，它提取当前输入`x_t`并将其重塑为一个列向量。它将这个输入与先前的隐藏状态连接起来形成一个组合输入。

```py
for t in range(x.shape[0]):
    x_t = x[t].reshape(-1, 1)
    combined = np.vstack((h_prev, x_t))
```

接下来，它通过将更新门权重和组合输入的点积以及更新门偏置应用 sigmoid 函数来计算更新门`z`。同样，它通过将重置门权重和组合输入的点积以及重置门偏置应用 sigmoid 函数来计算重置门`r`。

```py
z = self.sigmoid(np.dot(self.wz, combined) + self.bz)
r = self.sigmoid(np.dot(self.wr, combined) + self.br)
```

然后，重置门`r`用于修改前一个隐藏状态，将其与当前输入连接起来形成`combined_r`。然后，使用 tanh 函数将候选隐藏状态权重和`combined_r`的点积加上候选隐藏状态偏置来计算候选隐藏状态`h_`。

```py
combined_r = np.vstack((r * h_prev, x_t))
h_ = np.tanh(np.dot(self.wh, combined_r) + self.bh)
```

新的隐藏状态`h`是前一个隐藏状态和候选隐藏状态的组合，由更新门`z`加权。

```py
h = (1 - z) * h_prev + z * h_
```

所有这些中间值（`h_prev`、`z`、`r`、`h_`、`x_t`、`combined`、`combined_r`和`h`）都存储在一个名为`cache`的元组中，该元组被附加到`caches`列表中。

```py
cache = (h_prev, z, r, h_, x_t, combined, combined_r, h)
caches.append(cache)
```

循环将前一个隐藏状态`h_prev`更新为下一时间步的当前隐藏状态`h`。

```py
h_prev = h
```

在处理所有时间步之后，该方法通过应用输出层权重和偏置到最后一个隐藏状态来计算最终的输出`y`。

```py
y = np.dot(self.why, h) + self.by
```

最后，该方法返回输出`y`和缓存列表`caches`。

```py
return y, caches
```

**反向传播**`backward`方法使用正向传递的缓存来计算梯度，并执行梯度裁剪以防止梯度爆炸。

```py
 def backward(self, dy, caches, clip_value=1.0):
        """
        Backward pass through the GRU network.

        Parameters:
        - dy: np.ndarray, gradient of the loss with respect to the output
        - caches: list, caches from the forward pass
        - clip_value: float, value to clip gradients to (default: 1.0)

        Returns:
        - tuple, gradients of the loss with respect to the parameters
        """
        # Initialize gradients
        dWz, dWr, dWh = [np.zeros_like(w) for w in (self.wz, self.wr, self.wh)]
        dbz, dbr, dbh = [np.zeros_like(b) for b in (self.bz, self.br, self.bh)]
        dWhy = np.zeros_like(self.why)
        dby = np.zeros_like(self.by)

        # Ensure dy is reshaped to match output size
        dy = dy.reshape(self.output_size, -1)
        dh_next = np.zeros((self.hidden_size, 1))  # shape must match hidden_size

        # Backpropagate through time
        for cache in reversed(caches):
            h_prev, z, r, h_, x_t, combined, combined_r, h = cache

            # Add gradient from next step to current output gradient
            dh = np.dot(self.why.T, dy) + dh_next
            dh_ = dh * z * self.dtanh(h_)
            dz = dh * (h_ - h_prev) * self.dsigmoid(z)
            dr = np.dot(self.wh[:, :self.hidden_size].T, dh_) * h_prev * self.dsigmoid(r)

            # Update gradients with respect to weights and biases
            dWz += np.dot(dz, combined.T)
            dWr += np.dot(dr, combined.T)
            dWh += np.dot(dh_, combined_r.T)

            dbz += dz.sum(axis=1, keepdims=True)
            dbr += dr.sum(axis=1, keepdims=True)
            dbh += dh_.sum(axis=1, keepdims=True)

            # Compute the gradient for the previous time step
            dh_prev = dh * (1 - z) + np.dot(self.wz[:, :self.hidden_size].T, dz) + np.dot(self.wr[:, :self.hidden_size].T, dr)

            dh_next = dh_prev

        # Update output layer weights and biases
        dWhy += np.dot(dy, h.T)
        dby += dy

        gradients = (dWz, dWr, dWh, dbz, dbr, dbh, dWhy, dby)

        # Gradient clipping
        for i in range(len(gradients)):
            np.clip(gradients[i], -clip_value, clip_value, out=gradients[i])

        return gradients
```

首先，该方法初始化*更新门*权重（`dWz`）、重置门权重（`dWr`）、候选隐藏状态权重（`dWh`）及其相应的偏置（`dbz`、`dbr`、`dbh`）的梯度。它还初始化输出层权重（`dWhy`）和偏置（`dby`）的梯度。所有这些梯度都初始化为零数组，其形状与相应的权重和偏置相同。

```py
dWz, dWr, dWh = [np.zeros_like(w) for w in (self.wz, self.wr, self.wh)]
dbz, dbr, dbh = [np.zeros_like(b) for b in (self.bz, self.br, self.bh)]
dWhy = np.zeros_like(self.why)
dby = np.zeros_like(self.by)
```

接下来，该方法将损失相对于输出（`dy`）的梯度重塑为与输出大小匹配。它还将`dh_next`，即损失相对于下一隐藏状态的梯度，初始化为零列向量，其大小等于隐藏层大小。

```py
dy = dy.reshape(self.output_size, -1)
dh_next = np.zeros((self.hidden_size, 1))
```

该方法随后通过正向传递存储的缓存进行反向迭代。对于每个包含特定时间步中间值的缓存，它提取缓存的值：`h_prev`、`z`、`r`、`h_`、`x_t`、`combined`、`combined_r`和`h`。

```py
for cache in reversed(caches):
    h_prev, z, r, h_, x_t, combined, combined_r, h = cache
```

它通过将下一时间步的梯度（`dh_next`）加到输出层权重转置和`dy`的点积上，计算损失相对于隐藏状态的梯度（`dh`）。然后，它计算候选隐藏状态（`dh_`）、更新门（`dz`）和重置门（`dr`）的梯度。

```py
# Add gradient from next step to current output gradient
dh = np.dot(self.why.T, dy) + dh_next
dh_ = dh * z * self.dtanh(h_)
dz = dh * (h_ - h_prev) * self.dsigmoid(z)
dr = np.dot(self.wh[:, :self.hidden_size].T, dh_) * h_prev * self.dsigmoid(r)
```

在这一步中，我们更新权重和偏置的梯度。具体来说，它计算相对于组合输入（`dWz`、`dWr`）和组合重置输入（`dWh`）的梯度。它还更新偏置的梯度（`dbz`、`dbr`、`dbh`）。

```py
# Update gradients with respect to weights and biases
dWz += np.dot(dz, combined.T)
dWr += np.dot(dr, combined.T)
dWh += np.dot(dh_, combined_r.T)

dbz += dz.sum(axis=1, keepdims=True)
dbr += dr.sum(axis=1, keepdims=True)
dbh += dh_.sum(axis=1, keepdims=True)
```

之后，它计算损失相对于前一个隐藏状态（`dh_prev`）的梯度，以将梯度反向传播到前一个时间步。梯度`dh_prev`是损失相对于当前隐藏状态的梯度与更新门和重置门权重贡献的组合。

```py
# Compute the gradient for the previous time step
dh_prev = dh * (1 - z) + np.dot(self.wz[:, :self.hidden_size].T, dz) + np.dot(self.wr[:, :self.hidden_size].T, dr)
```

此过程对每个时间步进行，使用`dh_prev`更新`dh_next`以进行下一次迭代。

```py
dh_next = dh_prev
```

一旦完成时间反向传播，该方法使用输出相对于输出的损失梯度来更新输出层权重（`dWhy`）和偏置（`dby`）。

```py
# Update output layer weights and biases
dWhy += np.dot(dy, h.T)
dby += dy
```

最后，它将梯度裁剪到指定的值（`clip_value`），以防止梯度爆炸，确保所有梯度值都在范围[-clip_value, clip_value]内。该方法以元组的形式返回所有参数的计算梯度。

```py
gradients = (dWz, dWr, dWh, dbz, dbr, dbh, dWhy, dby)

# Gradient clipping
for i in range(len(gradients)):
    np.clip(gradients[i], -clip_value, clip_value, out=gradients[i])

return gradients
```

**更新参数**`update_params`方法将梯度应用于更新模型参数。

```py
 def update_params(self, grads, learning_rate):
        dWz, dWr, dWh, dbz, dbr, dbh, dWhy, dby = grads

        self.wz -= learning_rate * dWz
        self.wr -= learning_rate * dWr
        self.wh -= learning_rate * dWh

        self.bz -= learning_rate * dbz
        self.br -= learning_rate * dbr
        self.bh -= learning_rate * dbh

        self.why -= learning_rate * dWhy
        self.by -= learning_rate * dby
```

首先，方法将`grads`元组解包为单个梯度变量：`dWz`、`dWr`、`dWh`、`dbz`、`dbr`、`dbh`、`dWhy`和`dby`。这些分别代表损失相对于更新门权重、重置门权重、候选隐藏状态权重、它们相应的偏置以及输出层权重和偏置的梯度。

然后，对于每个参数，该方法执行梯度下降步骤。具体来说，它从参数的当前值中减去梯度与学习率的乘积。此操作针对更新门权重（`wz`）、重置门权重（`wr`）、候选隐藏状态权重（`wh`）、它们的偏置（`bz`、`br`、`bh`）以及输出层权重（`why`）和偏置（`by`）执行。

因此，此方法调整 GRU 网络参数的方向以减少损失。学习率控制每个调整步骤的大小，确保参数基于反向传播期间计算的梯度增量更新。此过程对每个参数重复进行，从而得到网络的一组更新后的权重和偏置。

### 4.3: GRUTrainer 类

`GRUTrainer`类处理训练过程，包括正向和反向传播，并更新模型参数。

**初始化**`__init__`方法使用 GRU 模型、学习率和早期停止标准初始化训练器。

```py
class GRUTrainer:
    def __init__(self, model, learning_rate=0.01, patience=7, verbose=True, delta=0):
        self.model = model
        self.learning_rate = learning_rate
        self.train_losses = []
        self.val_losses = []
        self.early_stopping = EarlyStopping(patience, verbose, delta)
```

此类接受四个参数：`model`，要训练的 GRU 模型；`learning_rate`，指定在训练期间更新模型参数的步长（默认为 0.01）；`patience`，定义在提前停止训练之前等待验证损失改进的 epoch 数（默认为 7）；`verbose`，一个布尔值，用于控制是否打印训练信息（默认为 True）。它还接受`delta`，这是验证损失的最小变化量，以作为改进的资格（默认为 0）。

在`__init__`方法内部，它将这些参数设置为`GRUTrainer`实例的属性。它初始化一个空列表`train_losses`来跟踪每个 epoch 的训练损失，并初始化另一个空列表`val_losses`来存储每个 epoch 的验证损失。

最后，它使用给定的`patience`、`verbose`和`delta`参数初始化一个`EarlyStopping`实例。此实例将用于监控验证损失，并在指定的时间内损失没有改善时确定何时停止训练。

**训练方法**`train`方法在训练数据上训练 GRU 模型，并可选择在单独的验证集上验证。

```py
 def train(self, X_train, y_train, X_val=None, y_val=None, epochs=10, batch_size=1, clip_value=1.0):
        for epoch in range(epochs):
            epoch_losses = []
            for i in range(0, len(X_train), batch_size):
                batch_X = X_train[i:i + batch_size]
                batch_y = y_train[i:i + batch_size]
                losses = []

                for x, y_true in zip(batch_X, batch_y):
                    y_pred, caches = self.model.forward(x)
                    loss = self.compute_loss(y_pred, y_true.reshape(-1, 1))
                    losses.append(loss)

                    dy = y_pred - y_true.reshape(-1, 1)
                    grads = self.model.backward(dy, caches, clip_value=clip_value)
                    self.model.update_params(grads, self.learning_rate)

                batch_loss = np.mean(losses)
                epoch_losses.append(batch_loss)

            avg_epoch_loss = np.mean(epoch_losses)
            self.train_losses.append(avg_epoch_loss)

            if X_val is not None and y_val is not None:
                val_loss = self.validate(X_val, y_val)
                self.val_losses.append(val_loss)

                if epoch % 10 == 0:
                    print(f'Epoch {epoch + 1}/{epochs} - Loss: {avg_epoch_loss:.5f}, Val Loss: {val_loss:.5f}')

                self.early_stopping(val_loss)
                if self.early_stopping.early_stop:
                    print("Early stopping")
                    break
            else:
                print(f'Epoch {epoch + 1}/{epochs} - Loss: {avg_epoch_loss:.5f}')
```

首先，该方法遍历指定的 epoch 数量。对于每个 epoch，它初始化一个空列表`epoch_losses`来存储每个批次的损失。

```py
for epoch in range(epochs):
    epoch_losses = []
```

在每个 epoch 内，它以`batch_size`大小的 mini-batches 遍历训练数据。对于每个批次，它提取当前批次的输入（`batch_X`）及其相应的标签（`batch_y`）。它初始化一个空列表`losses`来存储批次中每个样本的损失。

```py
for i in range(0, len(X_train), batch_size):
    batch_X = X_train[i:i + batch_size]
    batch_y = y_train[i:i + batch_size]
    losses = []
```

对于当前批次中的每个样本，它通过调用 GRU 模型的`forward`方法执行前向传递，该方法返回预测输出（`y_pred`）和包含用于反向传播的中间值的缓存。然后，它计算预测输出与真实标签（`y_true`）之间的损失，将其重塑以匹配预测的形状，并将此损失附加到`losses`列表中。

```py
for x, y_true in zip(batch_X, batch_y):
    y_pred, caches = self.model.forward(x)
    loss = self.compute_loss(y_pred, y_true.reshape(-1, 1))
    losses.append(loss)
```

接下来，它计算损失相对于输出的梯度（`dy`），并通过调用 GRU 模型的`backward`方法执行反向传播，该方法返回模型参数的梯度。然后，它通过调用`update_params`方法并使用计算出的梯度和学习率来更新模型参数。

```py
dy = y_pred - y_true.reshape(-1, 1)
grads = self.model.backward(dy, caches, clip_value=clip_value)
self.model.update_params(grads, self.learning_rate)
```

在处理当前批次的所有样本之后，它计算批次的平均损失（`batch_loss`）并将其附加到`epoch_losses`列表中。

```py
batch_loss = np.mean(losses)
epoch_losses.append(batch_loss)
```

一旦当前 epoch 的所有批次都处理完毕，它将计算该 epoch 的平均损失（`avg_epoch_loss`）并将其附加到`train_losses`列表中。

```py
avg_epoch_loss = np.mean(epoch_losses)
self.train_losses.append(avg_epoch_loss)
```

如果提供了验证数据（`X_val`，`y_val`），该方法通过调用`validate`方法验证模型，该方法返回验证损失（`val_loss`）。此验证损失被附加到`val_losses`列表中。

```py
if X_val is not None and y_val is not None:
    val_loss = self.validate(X_val, y_val)
    self.val_losses.append(val_loss)
```

每 10 个 epoch，该方法打印当前 epoch 编号、平均训练损失以及可选的验证损失。

```py
if epoch % 10 == 0:
    print(f'Epoch {epoch + 1}/{epochs} - Loss: {avg_epoch_loss:.5f}, Val Loss: {val_loss:.5f}')

    self.early_stopping(val_loss)
```

然后，它通过调用带有当前验证损失的`early_stopping`方法来检查是否触发提前停止。如果提前停止被触发，由`early_stopping`的`early_stop`属性为`True`指示，它将打印一条消息并跳出训练循环。

```py
if self.early_stopping.early_stop:
    print("Early stopping")
    break
```

如果没有提供验证数据，它将简单地打印当前 epoch 编号以及每个 epoch 的平均训练损失。

```py
else:
    print(f'Epoch {epoch + 1}/{epochs} - Loss: {avg_epoch_loss:.5f}')
```

**计算损失和验证方法**`compute_loss` 方法计算均方误差损失，而`validate` 方法评估验证数据上的模型。

```py
def compute_loss(self, y_pred, y_true):
    return np.mean((y_pred - y_true) ** 2)
```

`GRUTrainer` 类中的`compute_loss`方法计算预测输出（`y_pred`）和真实标签（`y_true`）之间的均方误差损失。此方法接受两个参数：`y_pred`，模型做出的预测，和`y_true`，实际标签。它计算`y_pred`和`y_true`之间的逐元素差异，平方这些差异，然后取这些平方差异的平均值以获得均方误差损失。

```py
def validate(self, X_val, y_val):
    val_losses = []
    for x, y_true in zip(X_val, y_val):
        y_pred, _ = self.model.forward(x)
        loss = self.compute_loss(y_pred, y_true.reshape(-1, 1))
        val_losses.append(loss)
    return np.mean(val_losses)
```

`validate` 方法在单独的验证数据集上评估模型，以检查其性能。此方法接受两个参数：`X_val`，验证输入，和`y_val`，验证标签。

首先，它初始化一个空的列表`val_losses`来存储每个验证样本的损失。然后，它遍历验证数据集中的每个样本，提取输入`x`和相应的真实标签`y_true`。

对于每个样本，它通过调用 GRU 模型的`forward`方法执行前向传递，该方法返回预测输出（`y_pred`）。然后，通过调用`compute_loss`方法计算预测输出和真实标签之间的损失，该损失被重塑以匹配预测的形状。此损失被追加到`val_losses`列表中。

在处理完所有验证样本后，它计算收集到的损失（`val_losses`）的平均值，并将此平均值作为验证损失返回。这提供了模型在验证数据集上性能的整体度量。

### 4.4: 时间序列数据集类

`TimeSeriesDataset` 类旨在处理时间序列数据，特别是用于加载、预处理以及创建适合模型训练和测试的数据集。它接受两个可选参数：`look_back`，用于确定作为输入特征的先前时间步数（默认为 1），以及`train_size`，用于指定用于训练的数据比例（默认为 0.67）。

```py
class TimeSeriesDataset:
    def __init__(self, look_back=1, train_size=0.67):
        self.look_back = look_back
        self.train_size = train_size

    def load_data(self):
        df = sns.load_dataset('flights')
        df['Date']  = pd.to_datetime(df['year'].astype(str) + '-' + df['month'].astype(str) + '-01')
        df = df.set_index('Date')
        df = df.drop(['year', 'month'], axis=1)
        df = df.values.astype(float)
        df = self.MinMaxScaler(df)
        train_size = int(len(df) * self.train_size)
        train, test = df[0:train_size,:], df[train_size:len(df),:]
        return train, test

    def MinMaxScaler(self, data):
        numerator = data - np.min(data, 0)
        denominator = np.max(data, 0) - np.min(data, 0)
        return numerator / (denominator + 1e-7)

    def create_dataset(self, dataset):
        dataX, dataY = []
        for i in range(len(dataset)-self.look_back):
            a = dataset[i:(i + self.look_back), 0]
            dataX.append(a)
            dataY.append(dataset[i + self.look_back, 0])
        return np.array(dataX), np.array(dataY)

    def get_train_test(self):
        train, test = self.load_data()
        trainX, trainY = self.create_dataset(train)
        testX, testY = self.create_dataset(test)
        return trainX, trainY, testX, testY
```

`load_data` 方法使用 Seaborn 的 `load_dataset` 函数加载数据集，将‘year’和‘month’列转换为日期时间格式，并将此`datetime`设置为索引，然后删除原始的‘year’和‘month’列，仅保留‘passengers’列。该方法将此列转换为浮点类型，并使用`MinMaxScaler`方法将值缩放到 0 和 1 之间。然后根据`train_size`属性将缩放后的数据分为训练集和测试集。训练集包括数据的`train_size`比例，测试集包括剩余的数据。该方法返回这两个集合。

```py
def load_data(self):
    df = sns.load_dataset('flights')
    df['Date']  = pd.to_datetime(df['year'].astype(str) + '-' + df['month'].astype(str) + '-01')
    df = df.set_index('Date')
    df = df.drop(['year', 'month'], axis=1)
    df = df.values.astype(float)
    df = self.MinMaxScaler(df)
    train_size = int(len(df) * self.train_size)
    train, test = df[0:train_size,:], df[train_size:len(df),:]
    return train, test
```

`MinMaxScaler`方法接收数据并将其归一化。它从每个特征的数据中减去最小值，然后除以每个特征的取值范围（最大值减去最小值）。这确保了数据值在 0 到 1 之间缩放。

```py
def MinMaxScaler(self, data):
    numerator = data - np.min(data, 0)
    denominator = np.max(data, 0) - np.min(data, 0)
    return numerator / (denominator + 1e-7)
```

`create_dataset`方法为模型创建输入-输出对。它接收数据集并初始化两个空列表，`dataX`和`dataY`。对于数据集中的每个时间步（直到`len(dataset) - self.look_back`），它创建一个包含`self.look_back`个前一个时间步的序列作为输入（`dataX`）和下一个时间步作为输出（`dataY`）。这些对被添加到相应的列表中。该方法将这些列表作为 NumPy 数组返回。

```py
def create_dataset(self, dataset):
    dataX, dataY = []
    for i in range(len(dataset)-self.look_back):
        a = dataset[i:(i + self.look_back), 0]
        dataX.append(a)
        dataY.append(dataset[i + self.look_back, 0])
    return np.array(dataX), np.array(dataY)
```

`get_train_test`方法结合了前面的方法来生成最终的训练和测试数据集。它首先调用`load_data`以获取训练和测试集。然后，它对每个集调用`create_dataset`以生成训练和测试的输入-输出对。最后，它返回训练输入（`trainX`）、训练输出（`trainY`）、测试输入（`testX`）和测试输出（`testY`）。该方法为准备训练和测试模型的数据提供了一个完整的管道。

```py
def get_train_test(self):
    train, test = self.load_data()
    trainX, trainY = self.create_dataset(train)
    testX, testY = self.create_dataset(test)
    return trainX, trainY, testX, testY
```

### 4.5：训练 GRU 模型

首先，我们使用`train_size`为 0.7 的`TimeSeriesDataset`类进行实例化，这意味着 70%的数据将用于训练，而`look_back`为 1，意味着每个输入特征将包含一个前一个时间步。我们调用数据实例的`get_train_test`方法以获取训练和测试数据集。该方法返回四个数组：`trainX`、`trainY`、`testX`和`testY`。

```py
# Instantiate the dataset
dataset = TimeSeriesDataset(train_size=0.7, look_back=1)
trainX, trainY, testX, testY = dataset.get_train_test()
```

接下来，我们将`trainX`和`testX`重塑为[samples, time steps, features]格式。这是使用 NumPy 的`reshape`函数完成的。对于`trainX`，新的形状是（样本数，时间步数，1），其中最后一个维度表示单个特征（乘客数量）。相同的重塑也应用于`testX`。

```py
# Reshape input to be [samples, time steps, features]
trainX = np.reshape(trainX, (trainX.shape[0], trainX.shape[1], 1))
testX = np.reshape(testX, (testX.shape[0], testX.shape[1], 1))
```

然后，我们使用`input_size`为 1（因为每个输入有一个特征）、`hidden_size`为 256（隐藏层中的 GRU 单元数）和`output_size`为 1（因为我们想要预测一个值，即下一个时间步的乘客数量）的参数实例化`GRU`类。

```py
gru = GRU(input_size=1, hidden_size=256, output_size=1)
```

接下来，我们实例化`GRUTrainer`类，传入 GRU 模型实例。我们将`learning_rate`设置为 0.001，`patience`设置为 50（在停止早期之前等待验证损失改进的 epoch 数），`verbose`设置为 True（以便打印训练信息），并将`delta`设置为 0.001（验证损失的最小变化量，以作为改进的资格）。

```py
trainer = GRUTrainer(gru, learning_rate=1e-3, patience=50, verbose=True, delta=0.001)
```

最后，我们调用`GRUTrainer`实例的`train`方法来训练 GRU 模型。我们传入重塑的训练和测试数据集（`trainX`，`trainY`，`testX`，`testY`），设置训练轮数为 1000，批量大小为 32，梯度裁剪值为 1.0。训练过程将迭代更新模型的参数以最小化训练数据的损失，同时监控验证损失以实现早期停止。

```py
trainer.train(trainX, trainY, testX, testY, epochs=1000, batch_size=32)
```

## 5: 结论

在这篇文章中，我们探讨了门控循环单元（GRUs）及其工作原理。我们首先将 GRUs 与 LSTMs 和 Vanilla RNNs 进行比较，然后分解了关键组件背后的数学，如更新门、重置门和候选激活。我们还提供了在 Python 中从头实现 GRU 的逐步指南，并对代码进行了清晰的解释。理解和构建 GRUs 帮助我们有效地处理序列数据，使它们在时间序列预测和自然语言处理等任务中变得有用。

## 参考文献

1.  Cho, Kyunghyun, 等人. "使用 RNN 编码器-解码器学习短语表示以进行统计机器翻译。" *[arXiv 预印本 arXiv:1406.1078](https://arxiv.org/abs/1406.1078)* (2014).

1.  Towards Data Science. "循环神经网络背后的数学。" *Towards Data Science* (2020). [链接到文章](https://towardsdatascience.com/the-math-behind-recurrent-neural-networks-2de4e0098ab8)

1.  Towards Data Science. "LSTM 背后的数学。" *Towards Data Science* (2020). [链接到文章](https://towardsdatascience.com/the-math-behind-lstm-9069b835289d)
