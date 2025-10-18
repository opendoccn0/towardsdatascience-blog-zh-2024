# 批归一化的数学原理

> 原文：[`towardsdatascience.com/the-math-behind-batch-normalization-90ebbc0b1b0b`](https://towardsdatascience.com/the-math-behind-batch-normalization-90ebbc0b1b0b)

![由 DALL-E 生成的图像](img/c3cf7efa086b1e383aea23950cf25172.png)

由 DALL-E 生成的图像

批归一化是神经网络中的一个关键技术，因为它标准化了每一层的输入。它解决了内部协变量偏移的问题，即每一层的输入分布会在训练过程中发生变化，这会复杂化学习过程并降低效率。通过标准化这些输入，批归一化帮助网络更快、更一致地训练。这种方法对于确保不同网络架构和任务（包括图像识别和自然语言处理）的可靠性能至关重要。在本文中，我们将深入探讨批归一化的原理和数学，并展示如何从零开始用 Python 实现它。

* * *

**索引**

**2: 标准化的必要性**

**3: 数学原理和机制** [∘ 3.1: 克服协变量偏移](https://medium.com/p/90ebbc0b1b0b/edit#cd9f) ∘ 3.2: 缩放和偏移步骤 ∘ 3.3: 批归一化的流程 ∘ 3.4: 激活分布

**4: 在 Python 中从头开始的应用** ∘ 4.1: 从头开始实现批归一化 ∘ 4.2: 从头开始实现 LSTM ∘ 4.3: 数据准备 ∘ 4.4: 训练

**5: 批归一化的好处** ∘ 5.1: 加速收敛 ∘ 5.2: 提高稳定性 ∘ 5.3: 减少对仔细初始化的需求 ∘ 5.4: 对学习动态的影响

**6. 面临的挑战和考虑因素** ∘ 6.1: 批大小依赖性 ∘ 6.2: 对训练动态的影响 ∘ 6.3: 缓解策略

**7: 结论**

## 1: 简介

批归一化是由谢尔盖·约夫和克里斯蒂安·塞格迪在 2015 年开发的，它很快成为深度学习中的关键技术。它解决了内部**协变量偏移**这一常见问题：

> 这是在训练过程中网络激活分布发生变化的时候，这可能会减慢网络学习的速度。

通过对每一层的输入进行标准化，批归一化帮助使深度网络的训练既更快又更一致。它还使网络对初始设置不那么敏感。

本文将分解批归一化的数学和机制，探讨它是如何影响不同网络架构的训练和性能的。我们将涵盖其基础概念、实现方式以及使用它的优缺点。

## 2: 克服协变量偏移

![由 DALL-E 生成的图像](img/a9513c334e3be8aad5418170ce267e71.png)

由 DALL-E 生成的图像

归一化在神经网络中是克服各种训练障碍的关键，特别是内部协变量偏移，它描述了随着前一层参数的调整，每个网络层输入分布如何随训练而变化。这种偏移可能会减慢训练速度，因为每个层必须不断适应新的数据分布。这就像试图击中一个移动的目标，使训练过程复杂化，并且通常需要降低学习率以及仔细的参数初始化才能实现模型收敛。

在神经网络中，管理随时间变化的数据流带来了重大挑战，例如控制梯度消失或爆炸。数据分布的偏移问题进一步复杂化，可能会在长时间训练期间使网络不稳定。虽然一些深度学习模型如 LSTMs 确实采用了诸如遗忘门等机制来减轻输入偏移的一些影响，但这些机制专门针对序列建模，并没有解决网络隐藏层内部偏移的根本问题。

批量归一化提供了一个更广泛的解决方案，不仅适用于 LSTMs，还适用于所有类型的神经网络架构。通过在每个层中将数据归一化，使其均值为零，方差为 1，它稳定了训练过程中的输入分布。这种一致性使得可以使用更高的学习率，加快训练速度，而不会出现发散的风险，并减少网络对精确初始权重设置的依赖。这创造了一个更具弹性的学习环境，其中初始设置对整体模型性能的影响较小。

集成批量归一化增强了神经网络架构内机制提供的稳定性，并且可以扩展到各种神经网络模型的不同层。这一步骤对于更高效和稳定的神经网络训练至关重要，而不仅仅是像 LSTMs 这样的循环神经网络架构。

## 3: 数学与机制

批量归一化从根本上改变了训练过程，以改善收敛速度并稳定网络层的学习景观。

### 3.1: 归一化步骤

第一步是对每个迷你批量的输入进行实际归一化。对于层中的给定特征，归一化调整激活，使它们的均值为零，方差为 1。

对于一个大小为*m*的迷你批量**B**，假设你有一个特定特征的激活。这些激活用𝑥1, 𝑥2, …, 𝑥_𝑚表示（其中 xi 是批中第 i 个实例的激活）。

给定一个大小为*m*的迷你批量**B**，特征的均值 _μ**B**和方差 _σ²__**B**计算如下：

![Mini-Batch Normalization - 图片由作者提供](img/2772c8f74610db217584c9723676ba31.png)

Mini-Batch Normalization – 图片由作者提供

然后，每个激活𝑥𝑖使用计算出的均值和方差进行归一化：

![激活输出归一化 - 图片由作者提供](img/e5911cd2ac5f26edf9ae5638361e066a.png)

激活输出归一化 – 图片由作者提供

在这里，*ϵ* 是添加到方差中的一个小常数，以避免除以零，通常被称为数值稳定器。

### 3.2: 缩放和移位步骤

归一化后，虽然数据被标准化，但网络可能仍然从调整这些标准化值中受益，以更好地捕捉数据中的潜在模式。这就是缩放和移位发挥作用的地方。

+   归一化后的激活函数 𝑥^𝑖x^*i*​ __ 使用两个新的参数进一步转换：𝛾（gamma，缩放因子）和𝛽（beta，移位因子）。这些参数在训练过程中学习，类似于网络中的权重。转换由以下公式定义：

![缩放和移位公式 - 图片由作者提供](img/a06953d259d97152448e2ccfe18152af.png)

缩放和移位公式 – 图片由作者提供

在这个方程中，_y*i*​ 代表批归一化层的输出，而 *γ* 和 *β* 在训练过程中与原始模型参数一起学习。这些参数至关重要，因为它们允许模型在最小化损失时撤销归一化效果。

### **3.3: 批归一化流程**

让我们简要介绍用于此可视化的从头开始实现批归一化的代码，但不必过于担心理解它，因为我们稍后会进行操作。此外，这将是一个比我们稍后创建的更简化的版本：

```py
class BatchNorm:
    def __init__(self, hidden_size):
        self.hidden_size = hidden_size
        self.x = None
        self.gamma = np.ones((hidden_size, 1))
        self.beta = np.zeros((hidden_size, 1))

    def forward(self, x):
        self.x = x
        self.mu = np.mean(x, axis=0)
        self.var = np.var(x, axis=0)
        self.x_norm = (x - self.mu) / np.sqrt(self.var + 1e-6)
        out = self.gamma * self.x_norm + self.beta
        return out

  def plot_batch_norm(self):
        # Compute the histograms of the pre-normalized and post-normalized data
        pre_norm_hist, pre_norm_bins = np.histogram(self.x, bins=30)
        post_norm_hist, post_norm_bins = np.histogram(self.x_norm, bins=30)

        # Plot the pre-normalized data
        plt.hist(pre_norm_bins[:-1], pre_norm_bins, weights=pre_norm_hist, alpha=0.5, label='Pre-Normalization')

        # Plot the post-normalized data
        plt.hist(post_norm_bins[:-1], post_norm_bins, weights=post_norm_hist, alpha=0.5, label='Post-Normalization')

        # Add labels, a title, and a legend
        plt.xlabel('Value')
        plt.ylabel('Frequency')
        plt.title('Pre-Normalization vs. Post-Normalization')
        plt.legend()

        # Display the plot
        plt.show()
```

该类使用参数`hidden_size`初始化，该参数指定了它期望归一化的数据大小。它设置了两个参数，`gamma`和`beta`。`gamma`初始化为一个长度等于`hidden_size`的 ones 数组，而`beta`初始化为一个长度等于`hidden_size`的 zeros 数组。这些参数分别用于缩放和移位归一化后的数据。在

前向方法接收一个输入数组 `x`，然后对其进行归一化。该方法计算输入数据 `x` 在轴 0（通常是一批数据中的特征轴）上的均值（`mu`）和方差（`var`）。输入数据 `x` 使用公式 `(x - mu) / sqrt(var + 1e-6)` 进行归一化，其中 `1e-6` 是添加的小常数，用于数值稳定性以避免除以零。然后使用 `gamma` 和 `beta` 参数对归一化后的数据（`x_norm`）进行缩放和移位，从而得到输出 `out`。

最后，让我们定义一种方法来通过比较归一化前后的数据直方图来可视化批归一化的效果。该图包括轴标签（`值`和`频率`）、标题（`归一化前 vs. 归一化后`）以及图例以识别直方图。

```py
# Create an instance of BatchNorm with a hypothetical hidden size, for example, 50.
bn_layer = BatchNorm(50)

# Pass some data from a mixture of Gaussians through the BatchNorm layer
# Generate data from two different normal distributions and combine them
data1 = np.random.normal(-2, 1, size=(500, 50))
data2 = np.random.normal(2, 1, size=(500, 50))
data = np.concatenate([data1, data2])

bn_layer.forward(data.T)

# Now, call the visualization methods
bn_layer.plot_batch_norm()
```

然后让我们使用上面的代码来生成图表，我们应该得到下面的类似图表：

![归一化前 vs. 归一化后图表 - 图片由作者提供](img/1f91bcdcfb13a6161dcb4ebe10c19604.png)

归一化前 vs. 归一化后图表 – 图片由作者提供

在这里，预归一化直方图显示了批量归一化之前的数据分布，后归一化直方图显示了批量归一化之后的数据分布。

数据是两个正态分布的连接结果，导致双峰分布。正如你所见，批量归一化可以帮助使分布更接近高斯分布，特别是如果原始数据遵循高斯分布，但它并不保证完美的正态分布。原始数据的偏度或峰度在批量归一化后仍然可能存在。

此外，请记住，批量归一化的目的不是使数据成为高斯分布，而是通过确保网络每一层的输入具有一致的均值和方差来稳定学习过程。即使数据没有变成完美的正态分布，批量归一化对于深度神经网络的训练仍然可能非常有益。

### 3.4: 激活分布

现在我们将向我们的代码中添加一个新的方法，该方法将绘制激活分布图

```py
 def plot_activation_distribution(self, activation_function):
        # Compute the activation before batch normalization
        pre_norm_activation = activation_function(self.x)

        # Compute the activation after batch normalization
        post_norm_activation = activation_function(self.x_norm)

        # Compute the histograms of the pre-normalized and post-normalized activations
        pre_norm_hist, pre_norm_bins = np.histogram(pre_norm_activation, bins=30)
        post_norm_hist, post_norm_bins = np.histogram(post_norm_activation, bins=30)

        # Plot the pre-normalized activation
        plt.hist(pre_norm_bins[:-1], pre_norm_bins, weights=pre_norm_hist, alpha=0.5, label='Pre-Normalization')

        # Plot the post-normalized activation
        plt.hist(post_norm_bins[:-1], post_norm_bins, weights=post_norm_hist, alpha=0.5, label='Post-Normalization')

        # Add labels, a title, and a legend
        plt.xlabel('Activation Value')
        plt.ylabel('Frequency')
        plt.title('Activation Distribution: Pre-Normalization vs. Post-Normalization')
        plt.legend()

        # Display the plot
        plt.show()
```

`pre_norm_activation = activation_function(self.x)` 使用提供的 `activation_function` – 在这种情况下 `tanh` – 在任何归一化应用之前对层的输入数据 `self.x` 进行激活值计算。

`post_norm_activation = activation_function(self.x_norm)` 在对输入数据 `self.x_norm` 应用批量归一化后计算激活值。这代表了数据在归一化后具有特定的统计特性（如零均值和单位方差）。

`pre_norm_hist, pre_norm_bins = np.histogram(pre_norm_activation, bins=30)` 计算了预归一化激活值的直方图。它将激活值组织到 30 个箱子中，并计算每个箱子中落入的激活值数量。`post_norm_hist, post_norm_bins = np.histogram(post_norm_activation, bins=30)` 对后归一化激活值执行相同的操作。

```py
# Create an instance of BatchNorm with a hypothetical hidden size, for example, 50.
bn_layer = BatchNorm(50)

bn_layer.forward(data.T)

# Now, call the visualization methods
bn_layer.plot_activation_distribution(np.tanh)  # Use the tanh activation function
```

这将生成以下图表：

![激活分布图：预归一化与后归一化 - 图片由作者提供](img/02899d8b769fd724ba97de5c5a228c13.png)

激活分布图：预归一化与后归一化 – 图片由作者提供

预归一化激活值分布在从大约 -1.00 到 1.00 的值域内。分布偏向极端值，显示出接近 1 和 -1 的激活值频率更高。这可能会表明由于输入数据的特性（高方差），`tanh` 函数被更积极地激活。

后归一化激活值降低了方差，呈现出更均匀的分布。

## 4: 在 Python 中从头开始的应用

在本节中，我们将从头开始使用 Python 实现 Batch Normalization，利用我们在前一篇文章中构建的 LSTM 架构——也是从头开始构建的。今天我们将专注于 Batch Normalization 的代码，而与 LSTM 相关的解释将尽可能简略。然而，如果您对学习 LSTM 感兴趣，我强烈建议您查看这篇文章：

> [**LSTM 背后的数学**](https://towardsdatascience.com/the-math-behind-lstm-9069b835289d)

此外，为了帮助您导航上述代码，请关注这个笔记本，其中包含我们将用于此实现的全部代码：

> [**models-from-scratch-python/Batch Normalization/demo.ipynb at main ·…**](https://github.com/cristianleoo/models-from-scratch-python/blob/main/Batch%20Normalization/demo.ipynb)

### 4.1: 从头开始实现 Batch Normalization

`BatchNorm` 类旨在管理网络中激活的归一化，并包括前向和反向传播的方法：

**4.1.1: 初始化 (`__init__`)**

```py
class BatchNorm:
    def __init__(self, hidden_size):
        self.hidden_size = hidden_size
        self.x = None
        self.gamma = np.ones((hidden_size, 1))
        self.beta = np.zeros((hidden_size, 1))
```

`BatchNorm` 类的构造函数初始化两个参数，`gamma` 和 `beta`，它们用于缩放和偏移归一化后的数据。`gamma` 被初始化为 1，而 `beta` 被初始化为 0，确保在训练开始时，这些参数不会改变归一化的激活。

**4.1.2: 前向传播**在前向传播过程中，Batch Normalization 层在应用激活函数之前对输入进行归一化。以下是 `BatchNorm` 类如何处理前向传播的：

```py
class BatchNorm:
    def forward(self, x):
        self.mu = np.mean(x, axis=0)
        self.var = np.var(x, axis=0)
        self.x_norm = (x - self.mu) / np.sqrt(self.var + 1e-8)
        out = self.gamma * self.x_norm + self.beta
        return out
```

对于每个数据批次 `x`，计算均值 (`self.mu`) 和方差 (`self.var`)。这些统计信息用于归一化数据，确保每个特征具有零均值和单位方差，这对于在不同层之间保持一致的训练行为至关重要。

输入数据 `x` 使用公式 `(x - self.mu) / np.sqrt(self.var + 1e-8)` 进行归一化。在这里，`1e-8` 是一个很小的数，用于防止除以零。

归一化数据 `self.x_norm` 然后通过 `gamma` 和 `beta` 进行缩放和偏移。这一步骤允许网络在发现这样做可以最小化损失时撤销归一化，从而在学习数据分布时提供灵活性。

**4.1.3: 反向传播**反向传播涉及计算输入和参数（`gamma` 和 `beta`）的梯度，以便在训练期间进行适当的更新：

```py
 def backward(self, dout):
        N = dout.shape[0]
        dgamma = np.sum(dout * self.x_norm, axis=0)
        dbeta = np.sum(dout, axis=0)

        dx_norm = dout * self.gamma
        dvar = np.sum(dx_norm * (self.x - self.mu) * -0.5 * (self.var + 1e-8)**-1.5, axis=0)
        dmu = np.sum(dx_norm * -1 / np.sqrt(self.var + 1e-8), axis=0) + dvar * np.mean(-2 * (self.x - self.mu), axis=0)
        dx = dx_norm / np.sqrt(self.var + 1e-8) + dvar * 2 * (self.x - self.mu) / N + dmu / N
        return dx, dgamma, dbeta
```

该方法接收 `dout`，即 BatchNorm 层输出的损失梯度。它首先计算 `gamma` 和 `beta` 的梯度。

它重新计算与归一化数据相关的梯度，这涉及到包括计算方差梯度 (`dvar`) 和均值梯度 (`dmu`) 在内的多个步骤。

使用链式法则计算原始输入 `x` 的梯度，考虑每个前向传递中的变换如何影响反向传播。

### 4.2: 从头开始实现 LSTM

让我们深入了解将批归一化集成到 LSTM 架构中的实现细节和操作机制。这将涉及对批归一化层在 LSTM 处理的正向和反向传播阶段如何定义、初始化和使用进行彻底的分析。

LSTM 单元传统上由三个门组成：输入门（`i`）、遗忘门（`f`）和输出门（`o`），以及一个额外的组件来计算细胞状态（`c`）。LSTM 中的每个门都有自己的权重和偏差集，并作用于输入数据（`x_t`）和先前的隐藏状态（`h_{t-1}`）。

LSTM 类的定义包括为 LSTM 中的每个门实例化批归一化层。这种修改确保通过每个门的数据都进行了归一化，这有助于管理内部协变量偏移并提高训练的稳定性和速度。以下是这些组件通常的初始化方式：

```py
class LSTM:
    def __init__(self, input_size, hidden_size, output_size, init_method='xavier'):
        self.input_size = input_size
        self.hidden_size = hidden_size
        self.output_size = output_size
        self.weight_initializer = WeightInitializer(method=init_method)

        # Initialize weights for the gates
        self.wf = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
        self.wi = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
        self.wo = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
        self.wc = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
        # Initialize biases for the gates
        self.bf = np.zeros((hidden_size, 1))
        self.bi = np.zeros((hidden_size, 1))
        self.bo = np.zeros((hidden_size, 1))
        self.bc = np.zeros((hidden_size, 1))
        # Initialize Batch Normalization layers
        self.bn_f = BatchNorm(hidden_size)
        self.bn_i = BatchNorm(hidden_size)
        self.bn_o = BatchNorm(hidden_size)
        self.bn_c = BatchNorm(hidden_size)
```

LSTM（遗忘门、输入门、输出门和候选细胞门）中的每个门都有其权重和偏差初始化，通常使用如 Xavier 初始化等技术，以帮助在训练开始时实现适当的梯度流动。

为每个门初始化一个批归一化层，该层将在线性变换之后和激活函数之前立即处理数据。

**4.2.2：正向传播**模型通过循环处理时间步的输入。对于每个时间步：

+   当前时间步的输入与先前的隐藏状态相结合。

+   在应用非线性激活函数（sigmoid 或 tanh）之前，输入和权重的线性组合加上偏差使用相应的批归一化层进行归一化。这确保了输入到激活函数的数据更加稳定。

+   根据这些门的输出更新细胞状态和隐藏状态。

```py
 def forward(self, x):
        caches = []
        h_prev = np.zeros((self.hidden_size, 1))
        c_prev = np.zeros((self.hidden_size, 1))
        h = h_prev
        c = c_prev

        for t in range(x.shape[0]):
            x_t = x[t].reshape(-1, 1)
            combined = np.vstack((h_prev, x_t))

            f = self.sigmoid(self.bn_f.forward(np.dot(self.wf, combined) + self.bf))
            i = self.sigmoid(self.bn_i.forward(np.dot(self.wi, combined) + self.bi))
            o = self.sigmoid(self.bn_o.forward(np.dot(self.wo, combined) + self.bo))
            c_ = np.tanh(self.bn_c.forward(np.dot(self.wc, combined) + self.bc))

            c = f * c_prev + i * c_
            h = o * np.tanh(c)

            cache = (h_prev, c_prev, f, i, o, c_, x_t, combined, c, h)
            caches.append(cache)

            h_prev, c_prev = h, c

        y = np.dot(self.why, h) + self.by
        return y, caches
```

在正向传播过程中，批归一化过程直接集成在输入的线性组合之后，并在应用激活函数之前：

```py
 for t in range(x.shape[0]):
          ...
          f = self.sigmoid(self.bn_f.forward(np.dot(self.wf, combined) + self.bf))
          i = self.sigmoid(self.bn_i.forward(np.dot(self.wi, combined) + self.bi))
          o = self.sigmoid(self.bn_o.forward(np.dot(self.wo, combined) + self.bo))
          c_ = self.tanh(self.bn_c.forward(np.dot(self.wc, combined) + self.bc))
          ...
```

每个门的输入都进行了归一化，这有助于在整个网络中稳定激活，使网络在训练过程中不太可能陷入停滞或梯度爆炸。

**4.2.3：反向传播**反向传播涉及计算所有可训练参数的梯度并将错误反向传播到网络中，这个过程称为时间反向传播（Backpropagation Through Time, BPTT）。批归一化层的存在增加了这个过程的复杂性，因为还必须计算每个归一化层的`gamma`和`beta`参数的梯度。

```py
 def backward(self, dy, caches, clip_value=1.0):
        dWf, dWi, dWo, dWc = [np.zeros_like(w) for w in (self.wf, self.wi, self.wo, self.wc)]
        dbf, dbi, dbo, dbc = [np.zeros_like(b) for b in (self.bf, self.bi, self.bo, self.bc)]
        dWhy = np.zeros_like(self.why)
        dby = np.zeros_like(self.by)

        dgamma_f, dbeta_f = np.zeros_like(self.bn_f.gamma), np.zeros_like(self.bn_f.beta)
        dgamma_i, dbeta_i = np.zeros_like(self.bn_i.gamma), np.zeros_like(self.bn_i.beta)
        dgamma_o, dbeta_o = np.zeros_like(self.bn_o.gamma), np.zeros_like(self.bn_o.beta)
        dgamma_c, dbeta_c = np.zeros_like(self.bn_c.gamma), np.zeros_like(self.bn_c.beta)

        dy = dy.reshape(self.output_size, -1)
        dh_next = np.zeros((self.hidden_size, 1))
        dc_next = np.zeros_like(dh_next)

        for cache in reversed(caches):
            h_prev, c_prev, f, i, o, c_, x_t, combined, c, h = cache

            dh = np.dot(self.why.T, dy) + dh_next
            dc = dc_next + (dh * o * self.dtanh(np.tanh(c)))

            df = dc * c_prev * self.dsigmoid(f)
            di = dc * c_ * self.dsigmoid(i)
            do = dh * self.dtanh(np.tanh(c))
            dc_ = dc * i * self.dtanh(c_)

            df, dgamma_f_, dbeta_f_ = self.bn_f.backward(df)
            di, dgamma_i_, dbeta_i_ = self.bn_i.backward(di)
            do, dgamma_o_, dbeta_o_ = self.bn_o.backward(do)
            dc_, dgamma_c_, dbeta_c_ = self.bn_c.backward(dc_)

            dgamma_f += dgamma_f_
            dbeta_f += dbeta_f_
            dgamma_i += dgamma_i_
            dbeta_i += dbeta_i_
            dgamma_o += dgamma_o_
            dbeta_o += dbeta_o_
            dgamma_c += dgamma_c_
            dbeta_c += dbeta_c_

            dcombined_f = np.dot(self.wf.T, df)
            dcombined_i = np.dot(self.wi.T, di)
            dcombined_o = np.dot(self.wo.T, do)
            dcombined_c = np.dot(self.wc.T, dc_)

            dcombined = dcombined_f + dcombined_i + dcombined_o + dcombined_c
            dh_next = dcombined[:self.hidden_size]
            dc_next = f * dc

            dWf += np.dot(df, combined.T)
            dWi += np.dot(di, combined.T)
            dWo += np.dot(do, combined.T)
            dWc += np.dot(dc_, combined.T)

            dbf += df.sum(axis=1, keepdims=True)
            dbi += di.sum(axis=1, keepdims=True)
            dbo += do.sum(axis=1, keepdims=True)
            dbc += dc_.sum(axis=1, keepdims=True)

        dWhy += np.dot(dy, h.T)
        dby += dy

        gradients = (dWf, dWi, dWo, dWc, dbf, dbi, dbo, dbc, dWhy, dby, dgamma_f, dbeta_f, dgamma_i, dbeta_i, dgamma_o, dbeta_o, dgamma_c, dbeta_c)

        for i in range(len(gradients)):
            np.clip(gradients[i], -clip_value, clip_value, out=gradients[i])

        return gradients
```

带有批归一化的 LSTM 的反向传播涉及按顺序反向处理序列，确保梯度信息准确传播回所有变换。

```py
 def backward(self, dy, caches, clip_value=1.0):
      ...
```

`backward`方法首先初始化所有权重、偏置和批量归一化参数的梯度。这种初始化设置了容器来累积序列中每一步的梯度。

```py
 dWf, dWi, dWo, dWc = [np.zeros_like(w) for w in (self.wf, self.wi, self.wo, self.wc)]
    dbf, dbi, dbo, dbc = [np.zeros_like(b) for b in (self.bf, self.bi, self.bo, self.bc)]
    dWhy = np.zeros_like(self.why)
    dby = np.zeros_like(self.by)

    dgamma_f, dbeta_f = np.zeros_like(self.bn_f.gamma), np.zeros_like(self.bn_f.beta)
    dgamma_i, dbeta_i = np.zeros_like(self.bn_i.gamma), np.zeros_like(self.bn_i.beta)
    dgamma_o, dbeta_o = np.zeros_like(self.bn_o.gamma), np.zeros_like(self.bn_o.beta)
    dgamma_c, dbeta_c = np.zeros_like(self.bn_c.gamma), np.zeros_like(self.bn_c.beta)
```

输出`dy`的梯度被重塑以匹配模型的输出维度。这种重塑对于确保梯度计算期间矩阵操作正确对齐至关重要。

当方法以反向顺序（从最后一个到第一个）遍历每个时间步时，它会检索该时间步的缓存数据。这些数据包括前向传递的前置状态和输出，这对于准确计算梯度至关重要。

```py
 for cache in reversed(caches):
        h_prev, c_prev, f, i, o, c_, x_t, combined, c, h = cache
```

在每个循环迭代中，输出门和细胞状态的梯度都会更新。这些计算首先通过门调整梯度，涉及链式法则，并处理批量归一化层引入的复杂性。

```py
 dh = np.dot(self.why.T, dy) + dh_next
    dc = dc_next + (dh * o * self.dtanh(np.tanh(c)))
```

对于每个门，调用相应的`BatchNorm`类的`backward`方法来计算批量归一化层输入的梯度，以及`gamma`和`beta`。这些反向调用结构如下：

```py
 df, dgamma_f_, dbeta_f_ = self.bn_f.backward(df)
    di, dgamma_i_, dbeta_i_ = self.bn_i.backward(di)
    do, dgamma_o_, dbeta_o_ = self.bn_o.backward(do)
    dc_, dgamma_c_, dbeta_c_ = self.bn_c.backward(dc_)
```

每次这些调用不仅计算了归一化数据的梯度，还累积了`gamma`和`beta`的梯度，这些是特定于批量归一化过程的参数。这些梯度（`dgamma`和`dbeta`）对于学习在归一化步骤中应用的最佳缩放和偏移是必不可少的。

模型权重和偏置的梯度通过累积每个时间步的贡献进行更新。这种累积至关重要，因为 LSTM 参数影响整个序列，因此必须考虑所有时间步的梯度。

在计算所有必要的梯度后，方法应用梯度裁剪以避免梯度爆炸，这是训练 RNN 时常见的问题。裁剪是在使用这些梯度进行参数更新之前执行的：

```py
 for i in range(len(gradients)):
        np.clip(gradients[i], -clip_value, clip_value, out=gradients[i])
```

**4.2.4：参数更新机制**一旦计算并裁剪了梯度，`update_params`方法将这些梯度应用于更新模型的参数。这是实际学习步骤发生的地方，通过将梯度按学习率缩放的比例调整权重和批量归一化参数。

```py
 def update_params(self, grads, learning_rate):
        dWf, dWi, dWo, dWc, dbf, dbi, dbo, dbc, dWhy, dby, dgamma_f, dbeta_f, dgamma_i, dbeta_i, dgamma_o, dbeta_o, dgamma_c, dbeta_c = grads

        self.wf -= learning_rate * dWf
        self.wi -= learning_rate * dWi
        self.wo -= learning_rate * dWo
        self.wc -= learning_rate * dWc
        self.bf -= learning_rate * dbf

        self.bi -= learning_rate * dbi
        self.bo -= learning_rate * dbo
        self.bc -= learning_rate * dbc

        self.why -= learning_rate * dWhy
        self.by -= learning_rate * dby

        self.bn_f.gamma -= learning_rate * dgamma_f
        self.bn_f.beta -= learning_rate * dbeta_f
        self.bn_i.gamma -= learning_rate * dgamma_i
        self.bn_i.beta -= learning_rate * dbeta_i
        self.bn_o.gamma -= learning_rate * dgamma_o
        self.bn_o.beta -= learning_rate * dbeta_o
        self.bn_c.gamma -= learning_rate * dgamma_c
        self.bn_c.beta -= learning_rate * dbeta_c
```

梯度的解包确保每个参数都被正确识别和更新。对于模型及其批量归一化层的每个参数，更新规则从当前参数值中减去学习率与相应梯度的乘积：

```py
self.wf -= learning_rate * dWf
self.bi -= learning_rate * dbi
self.bn_f.gamma -= learning_rate * dgamma_f
self.bn_f.beta -= learning_rate * dbeta_f
```

此方法确保所有参数，包括控制门的参数以及批量归一化过程中的缩放和偏移参数，都是基于各自的梯度进行更新的。这种全面的更新使 LSTM 不仅能够适应错误信号，还能适应数据分布的内部变化，从而增强模型随时间推移的稳定性和性能。

### 4.3: 数据准备

正如我们在上一篇文章中所做的那样，我们将使用从[Kaggle](https://www.kaggle.com/datasets/alirezajavid1999/google-stock-2010-2023?select=Google_Stock_Train+%282010-2022%29.csv)获取的谷歌股票数据集的样本来训练 LSTM，该数据集的时间跨度从 2010 年 1 月 1 日到 2020 年 12 月 31 日（可用于商业用途[链接](https://www.kaggle.com/datasets/alirezajavid1999/google-stock-2010-2023?select=Google_Stock_Train+%282010-2022%29.csv)）。

```py
# Instantiate the dataset
dataset = TimeSeriesDataset('2005-01-01', '2020-12-31', train_size=0.7)
trainX, trainY, testX, testY = dataset.get_train_test()

# Plot the data
# Combine train and test data
combined = np.concatenate((trainY, testY))

# Reshape input to be [samples, time steps, features]
trainX = np.reshape(trainX, (trainX.shape[0], trainX.shape[1], 1))
testX = np.reshape(testX, (testX.shape[0], testX.shape[1], 1))
```

`TimeSeriesDataset`类用于加载和准备时间序列数据，以便用于 LSTM。它对数据进行归一化，将其分割成训练集和测试集，并将其重塑为 LSTM 处理所需的格式。

```py
# Plot the data
plt.figure(figsize=(14, 5))
plt.plot(combined, label='Google Stock Price', linewidth=2, color='dodgerblue')
plt.title('Google Stock Price', fontsize=20)
plt.xlabel('Time', fontsize=16)
plt.ylabel('Normalized Stock Price', fontsize=16)
plt.grid(True)
plt.legend(fontsize=14)
plt.xticks(fontsize=12)
plt.yticks(fontsize=12)
plt.show()
```

现在我们来看看我们将使用上述代码来训练模型的样本数据：

![谷歌股价 - 图片由作者提供](img/6cdb99b5dda1a337a6cdaddec84f5af4.png)

谷歌股价 – 图片由作者提供

最后，我们来训练和评估模型：

```py
look_back = 1  # Number of previous time steps to include in each sample
hidden_size = 256  # Number of LSTM units
output_size = 1  # Dimensionality of the output space

lstm = LSTM(input_size=1, hidden_size=hidden_size, output_size=output_size)

# Create and train the LSTM using LSTMTrainer
trainer = LSTMTrainer(lstm, learning_rate=1e-3, patience=50, verbose=True, delta=0.001)
trainer.train(trainX, trainY, testX, testY, epochs=1000, batch_size=32)
```

### 4.4: 训练

```py
look_back = 1  # Number of previous time steps to include in each sample
hidden_size = 256  # Number of LSTM units
output_size = 1  # Dimensionality of the output space

lstm = LSTM(input_size=1, hidden_size=hidden_size, output_size=output_size, init_method='xavier')

# Create and train the LSTM using LSTMTrainer
trainer = LSTMTrainer(lstm, learning_rate=1e-3, patience=50, verbose=True, delta=0.001)
trainer.train(trainX, trainY, testX, testY, epochs=10000, batch_size=32)
```

在上述代码中，我们初始化了`LSTMTrainer`类的一个实例，并训练了 LSTM 模型。训练器处理训练循环，应用正向和反向传递，并更新模型参数。这个更新的 LSTM 类包含我们的自定义批归一化类，它将处理批归一化。

现在，轮到你了，去测试代码吧。我建议你尝试调整批量大小，并进一步微调模型以提高其性能！

## 5: 批归一化的好处

到目前为止，你可能已经很好地理解了批归一化的好处，但让我们正式概述一下：

### 5.1: 加速收敛

批归一化通过允许使用更高的学习率来加速训练过程。它通过在整个训练过程中稳定每层的输入分布来实现这一点。具有固定均值和方差的输入使得网络权重在更高的学习率设置下也不太可能发散。这种归一化减少了达到收敛所需的 epoch 数量，从而有效地大大加快了训练过程。

### 5.2: 增加稳定性

通过在迷你批次中对输入进行归一化，批归一化有助于减少内部协变量偏移，这是指由于训练过程中网络参数的变化，层输入的分布发生变化的现象。这种变化通常会使训练复杂化，需要更低的学习率和仔细的参数初始化。通过确保一致的激活分布，批归一化为训练过程添加了一层稳定性，使网络对参数规模和初始化不那么敏感。

### 5.3: 减少对仔细初始化的需求

在批量归一化出现之前，仔细初始化网络权重对于防止激活值变得过大或过小至关重要，这可能导致梯度消失或爆炸。这种技术通过重新缩放激活值来缓解这个问题，这意味着初始权重不再需要精确调整。这种对初始化精度要求的放松使得在选择权重初始化方法时更加灵活，显著简化了神经网络训练的设置。

### 5.4：对学习动态的影响

批量归一化不仅改善了训练指标，还改变了神经网络的训练动态。它将前一层参数与后一层参数解耦，使得每一层在学习更新方面更加独立于其他层。这种独立性可以导致更好的学习模式，因为层在训练过程中不需要补偿输入变化的比例。此外，与归一化输入一起学习的缩放和偏移参数可以通过动态调整网络中激活值的范围，帮助网络更好地模拟数据中的复杂关系。

## 6.挑战和考虑因素

尽管批量归一化有许多优点，但它也面临挑战和限制，需要仔细考虑。

### 6.1：对批量大小的依赖

批量归一化的有效性与训练过程中使用的小批量大小密切相关。批量大小过小会导致用于归一化的均值和方差估计不准确，从而导致训练行为不稳定。相反，非常大的批量需要大量的内存开销，并可能减慢训练过程。找到合适的批量大小平衡对于充分发挥批量归一化的潜力至关重要。

### 6.2：对训练动态的影响

虽然批量归一化稳定了训练过程，但它也可能在批量统计中引入一定的不确定性，尤其是在应用于循环架构如 LSTMs 或批量大小较小时。如果不正确管理，这种不确定性有时会导致模型性能下降。

### 6.3：缓解策略

为了缓解这些挑战，一种方法是通过使用足够大的小批量来确保对均值和方差的稳定估计。或者，可以采用诸如幽灵批量归一化等技术，它将较大的批量分成较小的“幽灵”批量，以保持归一化的有效性，同时避免大批量带来的计算开销。此外，应仔细监控训练和验证性能，根据观察到的训练行为动态调整学习率、批量大小等超参数。

## 7：结论

批归一化对深度学习产生了重大影响。解决内部协变量偏移使得模型训练更加高效和稳定。这一突破也为构建和使用能够处理复杂和多变数据或具有多层结构的模型开辟了新的可能性，而这些模型以前很难管理。

实际上，批归一化是神经网络今天学习过程中的一个关键部分。这是一种强大的技术，它提高了许多不同应用中的训练和性能。其灵活性鼓励持续实验，为人工智能技术未来的进步铺平了道路。

## 参考文献

1.  *Ioffe, S., & Szegedy, C. (2015). 批归一化：通过减少内部协变量偏移来加速深度网络训练*. [`arxiv.org/abs/1502.03167`](https://arxiv.org/abs/1502.03167)

1.  *Goodfellow, I., Bengio, Y., & Courville, A. (2016). 深度学习*. [`www.deeplearningbook.org/`](https://www.deeplearningbook.org/)

1.  *Karpathy, A. CS231n: 卷积神经网络在视觉识别中的应用*. [`cs231n.stanford.edu/`](http://cs231n.stanford.edu/)

1.  B*rownlee, J. (2019). 如何通过批归一化加速深度神经网络的训练*. [`machinelearningmastery.com/batch-normalization-for-training-of-deep-neural-networks/`](https://machinelearningmastery.com/batch-normalization-for-training-of-deep-neural-networks/)

* * *

你已经到达了文章的结尾——做得好！我希望你觉得这篇文章很有启发性。如果你喜欢它，请考虑给它点赞并关注，以便获取更多类似的内容。我的目标是通过对从零开始重建流行算法来消除机器学习的神秘感，并使每个人都能理解。请继续关注，以获取更多更新！
