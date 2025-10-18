# LSTM 背后的数学

> 原文：[`towardsdatascience.com/the-math-behind-lstm-9069b835289d`](https://towardsdatascience.com/the-math-behind-lstm-9069b835289d)

**索引**

**1: 简介**

**2: LSTMs 的架构** ∘ 2.1: LSTM 门 ∘ 2.2: 管理信息流

**3: LSTM 背后的数学** ∘ 3.1. LSTM 单元中的数学： ∘ 3.2: 门控机制 ∘ 3.3: 与基本 RNN 单元操作的对比

**4: 在 Python 中从头开始构建 LSTM** ∘ 4.1: 导入和初始设置 ∘ 4.2: LSTM 类 ∘ 4.3: 训练和验证 ∘ 4.4: 数据预处理 ∘ 4.5: 模型训练

**5: 高级 LSTM 模型** ∘ 5.1: 双向 LSTMs ∘ 5.2: 堆叠 LSTMs ∘ 5.3: 隐式连接

**6: 结论**

参考文献

* * *

## 1: 简介

在我们上一次关于循环神经网络（RNNs）的讨论中，我们探讨了它们的设计如何使它们有效地处理序列。这使得它们非常适合那些序列和上下文数据很重要的任务，如分析时间序列数据或处理语言。

现在，我们将继续探讨一种解决传统 RNN 面临的一个大挑战的 RNN 类型：管理长期数据依赖。这些是长短期记忆网络（LSTMs），它们在复杂性上有所提升。它们使用一个门控系统来控制信息在网络中的流动——决定在长序列中保留什么和忘记什么。

LSTMs 在广泛的 AI 应用中非常有用。无论是预测股价还是驱动复杂的翻译工具，它们都提供了一个强大的框架，增强了处理序列数据的模型准确性和可靠性。

到这篇文章结束时，你将牢固掌握 LSTMs 的构建方式和驱动它们的数学。你还将学习如何在 Python 中从头开始编写这些强大的网络。让我们深入探讨吧！

## 2: LSTMs 的架构

LSTM 的核心是其细胞，它包括几个门，这些门调节信息在其内部如何移动。输入门、输出门和遗忘门帮助 LSTMs 在数据点随时间分散的任务中表现出色。

### 2.1: LSTM 门

![LSTM 架构 - 图像由作者提供](img/d1f30cf2468931d64c4abca8ed56ee53.png)

LSTM 架构 – 图像由作者提供

**输入门** 这个门决定在细胞状态中保留多少新信息。它使用 Sigmoid 函数来过滤传入的数据，确定哪些值需要更新。

**遗忘门** 这个门决定从细胞状态中移除多少旧信息。它也使用 Sigmoid 函数来回顾当前输入和过去输出，决定是否保留或丢弃先前状态。这有助于使网络免受不必要或不相关数据的影响。

**输出门**这个门管理下一个隐藏层或输出将从细胞状态中接收什么。它对过滤后的细胞状态应用 tanh 函数以缩放值，根据 sigmoid 的状态决定应该传递给输出的内容。

### 2.2: 管理信息流

LSTM 在长时间内保持重要信息的能力源于其巧妙的设计。细胞状态就像一个传送带，在整个序列处理过程中携带必要的信息。LSTM 中的每个门都可以向细胞状态添加或删除信息，精细调整系统以有效地处理长期依赖关系。

在这些门中使用 sigmoid 函数确保更新是精确和可控的。这对于解决梯度消失问题至关重要，梯度消失问题可能导致在训练过程中梯度缩小过多，使得网络难以从早期数据点中学习。多亏了这个架构，LSTM 可以学习并记住比传统 RNN 更长的序列中的信息，而传统 RNN 在通过序列时通常会丢失早期输入。

## 3: LSTM 背后的数学

LSTM 网络通过一个复杂的系统得到增强，该系统包括多个门，每个门负责以传统 RNN 无法做到的方式调节信息流。在这里，我们将探讨使这成为可能的数学运算，深入研究控制门的公式，并将这些与基本 RNN 细胞中的操作进行对比，以强调 LSTM 提供的改进。

### 3.1. LSTM 细胞中的数学：

LSTM 细胞包含四个主要组件，它们协同工作以更新和维护细胞状态：遗忘门 _f*t*，输入门 _i*t*，细胞状态 _C*t*，和输出门 _o*t*。以下是每个组件在时间步 *t*时的计算方式：

**遗忘门 _f_t**这个门决定哪些部分的前一个细胞状态 C__(t−_1)将被遗忘。

![遗忘门公式 - 作者图片](img/a992430a698257929153af2fea9d96b7.png)

遗忘门公式 - 作者图片

其中：

+   ***σ***是 sigmoid 函数，它输出一个介于 0 和 1 之间的值。这个值乘以前一个细胞状态 *C*(t_−1)，实际上决定了细胞状态中每个组件被记住或遗忘的程度。值接近 0 意味着“几乎完全忘记”，而值接近 1 意味着“完全保留”。

+   **_W*f***是遗忘门的权重矩阵。

+   ***h*(t_−1)**是前一个时间步的输出。

+   **_x*t***是当前输入。

+   **_b*f***是遗忘门的偏置项。

**输入门 _i*t*和候选细胞状态 _C_t**输入门决定哪些值将被更新到细胞状态中，而候选细胞状态 _C*t*代表输入数据的过滤版本，准备可能添加到实际细胞状态中。**

![输入门和候选细胞状态公式 – 图片由作者提供](img/832cf76eb9c3974bcf42703cd7afa83d.png)

输入门和候选细胞状态公式 – 图片由作者提供

其中：

+   ***σ*** 再次代表 sigmoid 函数，控制输入门。

+   **tanh⁡** 是双曲正切函数，其输出值介于 -1 和 1 之间。它有助于调节网络的非线性特征。

+   _**W_i***_ 和 ***W_C**_ 是输入门和候选细胞状态的权重矩阵。

+   **_b*i*** 和 _**b_C**_ 是输入门和候选细胞状态的偏置。

**细胞状态更新 _C_t**_ 细胞状态是旧状态乘以遗忘门和候选状态乘以输入门进行逐元素相加的结果。****

![细胞状态更新公式 - 图片由作者提供](img/99fad470113a43cd91d0a1cc9cb6c39b.png)

细胞状态更新公式 – 图片由作者提供

前一个细胞状态 *C*(t_−1) 乘以遗忘门输出 _f*t*_ 决定了旧状态可以保留多少。候选细胞状态 _C*t*_ 乘以输入门输出 _i*t*_ 决定了可以添加多少新状态。

**输出门 _o*t*_ 和输出 _h_t_F** 最后，输出门控制输出到下一层或用于最终预测的细胞状态部分。输出计算如下：****

![输出公式 – 图片由作者提供](img/4f115a6613b32e2229b81b26c16d2b17.png)

输出公式 – 图片由作者提供

其中：

+   ***σ*** 是用于输出门的 sigmoid 函数。

+   **tanh** 应用于 _C*t*_ 将细胞状态值缩放到 -1 和 1 之间。

+   _**W_o***_ 是输出门的权重矩阵，***b_o**_ 是偏置。

### 3.2: 门控机制

LSTM 的门控机制旨在通过控制反向传播期间梯度的流动来对抗梯度消失问题。门控使用两个主要函数来管理这种流动：sigmoid 函数和双曲正切函数 (tanh)。这些函数并非随意选择；它们的数学属性非常适合门控和更新神经网络细胞状态的任务。

**Sigmoid 函数 *σ*(*x*)** 此函数输出介于 0 和 1 之间的值，非常适合创建门控行为。

![Sigmoid 函数 – 图片由作者提供](img/6cca67e7c345d503a9b5508820df71fc.png)

Sigmoid 函数 – 图片由作者提供

Sigmoid 函数输出介于 0 和 1 之间的值。这一特性非常适合门控，因为接近 0 的值可以阻止组件（就像门关闭一样），而接近 1 的值可以允许组件通过（就像门打开一样）。

![Sigmoid 图 – 图片由作者提供](img/5e0ff6eaeae836ccd9479d5975bb0092.png)

Sigmoid 图 – 图片由作者提供

在 LSTM 的上下文中，sigmoid 函数用于遗忘门来决定保留或丢弃前一个细胞状态的哪些部分，以及在输入和输出门中分别调节新输入数据的贡献和细胞状态信息的输出。

**Tanh 函数 tanh(*x*)**此函数输出介于-1 和 1 之间的值，有助于保持网络的激活归一化。

![tanh 公式 - 作者提供](img/0ca864c0194597e4c023d3172e415e10.png)

tanh 公式 – 作者提供

tanh 函数输出介于-1 和 1 之间的值。这个范围对神经网络激活是有益的，因为它使输出居中，有助于在整个网络中保持激活的均值接近零，这反过来又有助于训练过程中的更快收敛。

![tanh 图 - 作者提供](img/635b0e4ad84f1008e6e092c9f8076d25.png)

tanh 图 – 作者提供

tanh 函数主要在 LSTM 细胞中的两个地方使用。首先，它有助于创建一个候选细胞状态，这是输入数据的过滤版本，如果输入门允许，可能会添加到细胞状态中。其次，它将最终的细胞状态输出转换到-1 到 1 的范围内，然后再由输出门进行调制。

如果你想了解更多关于这些以及其他激活函数的信息，请查看这篇之前的文章：

> [**神经网络背后的数学**](https://towardsdatascience.com/the-math-behind-neural-networks-a34a51b93873)

### 3.3：与基本 RNN 单元操作对比

在基本的 RNN 单元中，隐藏状态 h*t*是通过一个简单的公式进行更新的，没有使用任何门控机制：

![LSTM 的隐藏状态公式 - 作者提供](img/9e6ca1b2bafdf015c8691ef690e82442.png)

LSTM 的隐藏状态公式 – 作者提供

这种更新规则可能导致梯度消失问题，因为 tanh 函数的导数可能非常小，导致梯度在向后传播时呈指数级减小。

相比之下，LSTM 通过门控机制来调节更新，并通过选择性更新细胞状态来减轻梯度消失的风险。这种受控的更新过程确保了重要信息在更长的序列中得以保留，显著增强了网络的记忆能力。

## 4：在 Python 中从头开始构建 LSTM

在本节中，我们将逐步分解 Python 中 LSTM 的实现，回顾文章中较早覆盖的数学基础和概念。我们将使用 Google 股票数据训练我们从头开始构建的模型。数据集是从 Kaggle 获取的，可用于 [商业用途](https://www.kaggle.com/datasets/alirezajavid1999/google-stock-2010-2023?select=Google_Stock_Train+%282010-2022%29.csv)。虽然代码将提供选项以插入您的 API 密钥，以便您可以在不同的数据集上测试它，但获取您的 API 密钥不是必需的，您可以直接从我的 GitHub 仓库下载数据集。请确保下载包含 `demo.ipynb`、`src` 和 `data` 的 LSTM 文件夹：

> [**models-from-scratch-python/LSTM at main · cristianleoo/models-from-scratch-python**](https://github.com/cristianleoo/models-from-scratch-python/tree/main/LSTM)

### 4.1: 导入和初始设置

```py
import numpy as np
import pandas as pd

from src.model import WeightInitializer
from src.trainer import PlotManager, EarlyStopping
```

**numpy** (`np`) 和 **pandas** (pd) 用于所有数组和数据框操作，这在任何类型的数值计算中都是基础，尤其是在神经网络实现中尤为重要。

WeightInitializer、PlotManager 和 EarlyStopping 是我从零开始构建的自定义类，但在此我不会深入解释它们，因为我已在另一篇文章中解释过。如果您不熟悉这些，我将链接到您可以在其中获得更好理解的文章。

**WeightInitializer**

```py
class WeightInitializer:
    def __init__(self, method='random'):
        self.method = method

    def initialize(self, shape):
        if self.method == 'random':
            return np.random.randn(*shape)
        elif self.method == 'xavier':
            return np.random.randn(*shape) / np.sqrt(shape[0])
        elif self.method == 'he':
            return np.random.randn(*shape) * np.sqrt(2 / shape[0])
        elif self.method == 'uniform':
            return np.random.uniform(-1, 1, shape)
        else:
            raise ValueError(f'Unknown initialization method: {self.method}')
```

WeightInitializer 是一个自定义类，用于处理权重的初始化。这至关重要，因为不同的初始化方法可以显著影响 LSTM 的收敛行为。要了解更多关于权重初始化及其如何帮助实现更好和更快的收敛的信息，请参阅这篇文章：

> [**The Math Behind Fine-Tuning Deep Neural Networks**](https://towardsdatascience.com/the-math-behind-fine-tuning-deep-neural-networks-8138d548da69)

**PlotManager**

```py
class PlotManager:
    def __init__(self):
        self.fig, self.ax = plt.subplots(3, 1, figsize=(6, 4))

    def plot_losses(self, train_losses, val_losses):
        self.ax.plot(train_losses, label='Training Loss')
        self.ax.plot(val_losses, label='Validation Loss')
        self.ax.set_title('Training and Validation Losses')
        self.ax.set_xlabel('Epoch')
        self.ax.set_ylabel('Loss')
        self.ax.legend()

    def show_plots(self):
        plt.tight_layout()
```

来自 `src.trainer` 的实用类，用于管理绘图，这将使我们能够绘制训练和验证损失图。

**EarlyStopping**

```py
class EarlyStopping:
    """
    Early stopping to stop the training when the loss does not improve after

    Args:
    -----
        patience (int): Number of epochs to wait before stopping the training.
        verbose (bool): If True, prints a message for each epoch where the loss
                        does not improve.
        delta (float): Minimum change in the monitored quantity to qualify as an improvement.
    """
    def __init__(self, patience=7, verbose=False, delta=0):
        self.patience = patience
        self.verbose = verbose
        self.counter = 0
        self.best_score = None
        self.early_stop = False
        self.delta = delta

    def __call__(self, val_loss):
        """
        Determines if the model should stop training.

        Args:
            val_loss (float): The loss of the model on the validation set.
        """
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

来自 `src.trainer` 的实用类，用于在训练过程中处理提前停止以防止过拟合。您可以在本文中了解更多关于 EarlyStopping 以及其功能如何对深度神经网络极为有用的信息：

> [**The Math Behind Deep CNN – AlexNet**](https://towardsdatascience.com/the-math-behind-deep-cnn-alexnet-738d858e5a2f)

### 4:2: LSTM 类

让我们先看看整个类的外观，然后再将其分解成更易管理的步骤：

```py
class LSTM:
    """
    Long Short-Term Memory (LSTM) network.

    Parameters:
    - input_size: int, dimensionality of input space
    - hidden_size: int, number of LSTM units
    - output_size: int, dimensionality of output space
    - init_method: str, weight initialization method (default: 'xavier')
    """
    def __init__(self, input_size, hidden_size, output_size, init_method='xavier'):
        self.input_size = input_size
        self.hidden_size = hidden_size
        self.output_size = output_size
        self.weight_initializer = WeightInitializer(method=init_method)

        # Initialize weights
        self.wf = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
        self.wi = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
        self.wo = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
        self.wc = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))

        # Initialize biases
        self.bf = np.zeros((hidden_size, 1))
        self.bi = np.zeros((hidden_size, 1))
        self.bo = np.zeros((hidden_size, 1))
        self.bc = np.zeros((hidden_size, 1))

        # Initialize output layer weights and biases
        self.why = self.weight_initializer.initialize((output_size, hidden_size))
        self.by = np.zeros((output_size, 1))

    @staticmethod
    def sigmoid(z):
        """
        Sigmoid activation function.

        Parameters:
        - z: np.ndarray, input to the activation function

        Returns:
        - np.ndarray, output of the activation function
        """
        return 1 / (1 + np.exp(-z))

    @staticmethod
    def dsigmoid(y):
        """
        Derivative of the sigmoid activation function.

        Parameters:
        - y: np.ndarray, output of the sigmoid activation function

        Returns:
        - np.ndarray, derivative of the sigmoid function
        """
        return y * (1 - y)

    @staticmethod
    def dtanh(y):
        """
        Derivative of the hyperbolic tangent activation function.

        Parameters:
        - y: np.ndarray, output of the hyperbolic tangent activation function

        Returns:
        - np.ndarray, derivative of the hyperbolic tangent function
        """
        return 1 - y * y

    def forward(self, x):
        """
        Forward pass through the LSTM network.

        Parameters:
        - x: np.ndarray, input to the network

        Returns:
        - np.ndarray, output of the network
        - list, caches containing intermediate values for backpropagation
        """
        caches = []
        h_prev = np.zeros((self.hidden_size, 1))
        c_prev = np.zeros((self.hidden_size, 1))
        h = h_prev
        c = c_prev

        for t in range(x.shape[0]):
            x_t = x[t].reshape(-1, 1)
            combined = np.vstack((h_prev, x_t))

            f = self.sigmoid(np.dot(self.wf, combined) + self.bf)
            i = self.sigmoid(np.dot(self.wi, combined) + self.bi)
            o = self.sigmoid(np.dot(self.wo, combined) + self.bo)
            c_ = np.tanh(np.dot(self.wc, combined) + self.bc)

            c = f * c_prev + i * c_
            h = o * np.tanh(c)

            cache = (h_prev, c_prev, f, i, o, c_, x_t, combined, c, h)
            caches.append(cache)

            h_prev, c_prev = h, c

        y = np.dot(self.why, h) + self.by
        return y, caches

    def backward(self, dy, caches, clip_value=1.0):
        """
        Backward pass through the LSTM network.

        Parameters:
        - dy: np.ndarray, gradient of the loss with respect to the output
        - caches: list, caches from the forward pass
        - clip_value: float, value to clip gradients to (default: 1.0)

        Returns:
        - tuple, gradients of the loss with respect to the parameters
        """
        dWf, dWi, dWo, dWc = [np.zeros_like(w) for w in (self.wf, self.wi, self.wo, self.wc)]
        dbf, dbi, dbo, dbc = [np.zeros_like(b) for b in (self.bf, self.bi, self.bo, self.bc)]
        dWhy = np.zeros_like(self.why)
        dby = np.zeros_like(self.by)

        # Ensure dy is reshaped to match output size
        dy = dy.reshape(self.output_size, -1)
        dh_next = np.zeros((self.hidden_size, 1))  # shape must match hidden_size
        dc_next = np.zeros_like(dh_next)

        for cache in reversed(caches):
            h_prev, c_prev, f, i, o, c_, x_t, combined, c, h = cache

            # Add gradient from next step to current output gradient
            dh = np.dot(self.why.T, dy) + dh_next
            dc = dc_next + (dh * o * self.dtanh(np.tanh(c)))

            df = dc * c_prev * self.dsigmoid(f)
            di = dc * c_ * self.dsigmoid(i)
            do = dh * self.dtanh(np.tanh(c))
            dc_ = dc * i * self.dtanh(c_)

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

        gradients = (dWf, dWi, dWo, dWc, dbf, dbi, dbo, dbc, dWhy, dby)

        # Gradient clipping
        for i in range(len(gradients)):
            np.clip(gradients[i], -clip_value, clip_value, out=gradients[i])

        return gradients

    def update_params(self, grads, learning_rate):
        """
        Update the parameters of the network using the gradients.

        Parameters:
        - grads: tuple, gradients of the loss with respect to the parameters
        - learning_rate: float, learning rate
        """
        dWf, dWi, dWo, dWc, dbf, dbi, dbo, dbc, dWhy, dby = grads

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
```

**Initialization** `__init__` 方法使用指定的输入、隐藏和输出层大小初始化 LSTM 实例，并选择权重初始化方法。

```py
def __init__(self, input_size, hidden_size, output_size, init_method='xavier'):
    self.input_size = input_size
    self.hidden_size = hidden_size
    self.output_size = output_size
    self.weight_initializer = WeightInitializer(method=init_method)

    # Initialize weights
    self.wf = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
    self.wi = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
    self.wo = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))
    self.wc = self.weight_initializer.initialize((hidden_size, hidden_size + input_size))

    # Initialize biases
    self.bf = np.zeros((hidden_size, 1))
    self.bi = np.zeros((hidden_size, 1))
    self.bo = np.zeros((hidden_size, 1))
    self.bc = np.zeros((hidden_size, 1))

    # Initialize output layer weights and biases
    self.why = self.weight_initializer.initialize((output_size, hidden_size))
    self.by = np.zeros((output_size, 1))
```

门（忘记`wf`、输入`wi`、输出`wo`和细胞`wc`）以及将最后一个隐藏状态连接到输出（`why`）的权重被初始化。通常选择 Xavier 初始化，因为它对于保持层间激活的方差是一个好的默认值。

所有门和输出层的偏差初始化为零。这是一种常见的做法，尽管有时会添加小的常数以避免在开始时出现死神经元。

**正向传播方法**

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

        f = self.sigmoid(np.dot(self.wf, combined) + self.bf)
        i = self.sigmoid(np.dot(self.wi, combined) + self.bi)
        o = self.sigmoid(np.dot(self.wo, combined) + self.bo)
        c_ = np.tanh(np.dot(self.wc, combined) + self.bc)

        c = f * c_prev + i * c_
        h = o * np.tanh(c)

        cache = (h_prev, c_prev, f, i, o, c_, x_t, combined, c, h)
        caches.append(cache)

        h_prev, c_prev = h, c

    y = np.dot(self.why, h) + self.by
    return y, caches
```

我们首先将前一个隐藏状态`h_prev`和细胞状态`c_prev`设置为零，这对于第一个时间步是典型的。

```py
def forward(self, x):
    caches = []
    h_prev = np.zeros((self.hidden_size, 1))
    c_prev = np.zeros((self.hidden_size, 1))
    h = h_prev
    c = c_prev
```

输入`x`按时间步处理，每个时间步更新门的激活、细胞状态和隐藏状态。

```py
for t in range(x.shape[0]):
    x_t = x[t].reshape(-1, 1)
    combined = np.vstack((h_prev, x_t))
```

在每个时间步，输入和前一个隐藏状态垂直堆叠以形成一个用于矩阵运算的单个组合输入。这对于一次性高效执行线性变换至关重要。

```py
f = self.sigmoid(np.dot(self.wf, combined) + self.bf)
    i = self.sigmoid(np.dot(self.wi, combined) + self.bi)
    o = self.sigmoid(np.dot(self.wo, combined) + self.bo)
    c_ = np.tanh(np.dot(self.wc, combined) + self.bc)

    c = f * c_prev + i * c_
    h = o * np.tanh(c)
```

每个门（忘记、输入、输出）使用 sigmoid 函数计算其激活，影响细胞状态和隐藏状态如何更新。

在这里，忘记门（`f`）确定保留前一个细胞状态的数量。输入门（`i`）决定添加多少新的候选细胞状态（`c_`）。最后，输出门（`o`）计算输出为隐藏状态的细胞状态的部分。

细胞状态作为前一个状态和新候选状态的加权求和被更新。隐藏状态是通过将更新的细胞状态通过一个`tanh`函数，然后与输出门进行门控得到的。

```py
cache = (h_prev, c_prev, f, i, o, c_, x_t, combined, c, h)
caches.append(cache)
```

我们在`cache`中存储了用于反向传播的相关值，包括状态、门激活和输入。

```py
y = np.dot(self.why, h) + self.by
```

最后，输出`y`被计算为最后一个隐藏状态的线性变换。该方法返回输出和用于反向传播期间使用的缓存值。

**反向传播方法**

```py
def backward(self, dy, caches, clip_value=1.0):
    dWf, dWi, dWo, dWc = [np.zeros_like(w) for w in (self.wf, self.wi, self.wo, self.wc)]
    dbf, dbi, dbo, dbc = [np.zeros_like(b) for b in (self.bf, self.bi, self.bo, self.bc)]
    dWhy = np.zeros_like(self.why)
    dby = np.zeros_like(self.by)

    # Ensure dy is reshaped to match output size
    dy = dy.reshape(self.output_size, -1)
    dh_next = np.zeros((self.hidden_size, 1))  # shape must match hidden_size
    dc_next = np.zeros_like(dh_next)

    for cache in reversed(caches):
        h_prev, c_prev, f, i, o, c_, x_t, combined, c, h = cache

        # Add gradient from next step to current output gradient
        dh = np.dot(self.why.T, dy) + dh_next
        dc = dc_next + (dh * o * self.dtanh(np.tanh(c)))

        df = dc * c_prev * self.dsigmoid(f)
        di = dc * c_ * self.dsigmoid(i)
        do = dh * self.dtanh(np.tanh(c))
        dc_ = dc * i * self.dtanh(c_)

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

    gradients = (dWf, dWi, dWo, dWc, dbf, dbi, dbo, dbc, dWhy, dby)

    # Gradient clipping
    for i in range(len(gradients)):
        np.clip(gradients[i], -clip_value, clip_value, out=gradients[i])

    return gradients
```

此方法用于计算损失函数相对于 LSTM 权重和偏差的梯度。这些梯度对于在训练期间更新模型的参数是必要的。

```py
def backward(self, dy, caches, clip_value=1.0):
    dWf, dWi, dWo, dWc = [np.zeros_like(w) for w in (self.wf, self.wi, self.wo, self.wc)]
    dbf, dbi, dbo, dbc = [np.zeros_like(b) for b in (self.bf, self.bi, self.bo, self.bc)]
    dWhy = np.zeros_like(self.why)
    dby = np.zeros_like(self.by)
```

所有权重（`dWf`、`dWi`、`dWo`、`dWc`、`dWhy`）和偏差（`dbf`、`dbi`、`dbo`、`dbc`、`dby`）的梯度都初始化为零。这是必要的，因为梯度是在序列中的每个时间步上累积的。

```py
dy = dy.reshape(self.output_size, -1)
dh_next = np.zeros((self.hidden_size, 1))
dc_next = np.zeros_like(dh_next)
```

在这里，我们确保`dy`具有正确的形状以进行矩阵运算。`dh_next`和`dc_next`存储从后续时间步流动回的梯度。

```py
for cache in reversed(caches):
        h_prev, c_prev, f, i, o, c_, x_t, combined, c, h = cache
```

从`cache`中检索每个时间步的 LSTM 状态和门激活。处理从最后一个时间步开始，向后移动（`reversed(caches)`），这对于在循环神经网络（时间反向传播 - BPTT）中正确应用链式法则至关重要。

```py
 dh = np.dot(self.why.T, dy) + dh_next
        dc = dc_next + (dh * o * self.dtanh(np.tanh(c)))
        df = dc * c_prev * self.dsigmoid(f)
        di = dc * c_ * self.dsigmoid(i)
        do = dh * self.dtanh(np.tanh(c))
        dc_ = dc * i * self.dtanh(c_)
```

`dh` 和 `dc` 是损失相对于隐藏状态和细胞状态的梯度。每个门（`df`、`di`、`do`）和候选细胞状态（`dc_`）的梯度是通过链式法则计算的，涉及到 sigmoid（`dsigmoid`）和 tanh（`dtanh`）函数的导数，这些函数在门控机制中已经讨论过。

```py
 dWf += np.dot(df, combined.T)
        dWi += np.dot(di, combined.T)
        dWo += np.dot(do, combined.T)
        dWc += np.dot(dc_, combined.T)
        dbf += df.sum(axis=1, keepdims=True)
        dbi += di.sum(axis=1, keepdims=True)
        dbo += do.sum(axis=1, keepdims=True)
        dbc += dc_.sum(axis=1, keepdims=True)
```

这些行累积了每个权重和偏置在所有时间步上的梯度。

```py
for i in range(len(gradients)):
    np.clip(gradients[i], -clip_value, clip_value, out=gradients[i])
```

为了防止梯度爆炸，我们将梯度裁剪到指定的范围（`clip_value`），这是训练 RNN 时的常见做法。

**参数更新方法**

```py
def update_params(self, grads, learning_rate):
    dWf, dWi, dWo, dWc, dbf, dbi, dbo, dbc, dWhy, dby = grads
    ...
    self.wf -= learning_rate * dWf
    ...
```

每个权重和偏置通过减去相应梯度的分数（`learning_rate`）来更新。此步骤调整模型参数以最小化损失函数。

### 4.3：训练和验证

```py
class LSTMTrainer:
    """
    Trainer for the LSTM network.

    Parameters:
    - model: LSTM, the LSTM network to train
    - learning_rate: float, learning rate for the optimizer
    - patience: int, number of epochs to wait before early stopping
    - verbose: bool, whether to print training information
    - delta: float, minimum change in validation loss to qualify as an improvement
    """
    def __init__(self, model, learning_rate=0.01, patience=7, verbose=True, delta=0):
        self.model = model
        self.learning_rate = learning_rate
        self.train_losses = []
        self.val_losses = []
        self.early_stopping = EarlyStopping(patience, verbose, delta)

    def train(self, X_train, y_train, X_val=None, y_val=None, epochs=10, batch_size=1, clip_value=1.0):
        """
        Train the LSTM network.

        Parameters:
        - X_train: np.ndarray, training data
        - y_train: np.ndarray, training labels
        - X_val: np.ndarray, validation data
        - y_val: np.ndarray, validation labels
        - epochs: int, number of training epochs
        - batch_size: int, size of mini-batches
        - clip_value: float, value to clip gradients to
        """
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

                    # Backpropagation to get gradients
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
                print(f'Epoch {epoch + 1}/{epochs} - Loss: {avg_epoch_loss:.5f}, Val Loss: {val_loss:.5f}')

                # Check early stopping condition
                self.early_stopping(val_loss)
                if self.early_stopping.early_stop:
                    print("Early stopping")
                    break
            else:
                print(f'Epoch {epoch + 1}/{epochs} - Loss: {avg_epoch_loss:.5f}')

    def compute_loss(self, y_pred, y_true):
        """
        Compute mean squared error loss.
        """
        return np.mean((y_pred - y_true) ** 2)

    def validate(self, X_val, y_val):
        """
        Validate the model on a separate set of data.
        """
        val_losses = []
        for x, y_true in zip(X_val, y_val):
            y_pred, _ = self.model.forward(x)
            loss = self.compute_loss(y_pred, y_true.reshape(-1, 1))
            val_losses.append(loss)
        return np.mean(val_losses)
```

训练者协调多个 epoch 的训练过程，处理数据批次，并可选地验证模型。

```py
for epoch in range(epochs):
      ...
      for i in range(0, len(X_train), batch_size):
          ...
          for x, y_true in zip(batch_X, batch_y):
              y_pred, caches = self.model.forward(x)
              ...
```

每批数据都通过模型。正向传播生成预测并缓存中间值以供反向传播使用。

```py
dy = y_pred - y_true.reshape(-1, 1)
grads = self.model.backward(dy, caches, clip_value=clip_value)
self.model.update_params(grads, self.learning_rate)
```

计算损失后，使用相对于预测误差（`dy`）的梯度来执行反向传播。得到的梯度用于更新模型参数。

```py
print(f'Epoch {epoch + 1}/{epochs} - Loss: {avg_epoch_loss:.5f}')
```

训练进度被记录下来，以帮助监控模型随时间的变化性能。

### 4.4：数据预处理

```py
class TimeSeriesDataset:
    """
    Dataset class for time series data.

    Parameters:
    - ticker: str, stock ticker symbol
    - start_date: str, start date for data retrieval
    - end_date: str, end date for data retrieval
    - look_back: int, number of previous time steps to include in each sample
    - train_size: float, proportion of data to use for training
    """
    def __init__(self, start_date, end_date, look_back=1, train_size=0.67):
        self.start_date = start_date
        self.end_date = end_date
        self.look_back = look_back
        self.train_size = train_size

    def load_data(self):
        """
        Load stock data.

        Returns:
        - np.ndarray, training data
        - np.ndarray, testing data
        """
        df = pd.read_csv('data/google.csv')
        df = df[(df['Date'] >= self.start_date) &amp; (df['Date'] <= self.end_date)]
        df = df.sort_index()
        df = df.loc[self.start_date:self.end_date]
        df = df[['Close']].astype(float)  # Use closing price
        df = self.MinMaxScaler(df.values)  # Convert DataFrame to numpy array
        train_size = int(len(df) * self.train_size)
        train, test = df[0:train_size,:], df[train_size:len(df),:]
        return train, test

    def MinMaxScaler(self, data):
        """
        Min-max scaling of the data.

        Parameters:
        - data: np.ndarray, input data
        """
        numerator = data - np.min(data, 0)
        denominator = np.max(data, 0) - np.min(data, 0)
        return numerator / (denominator + 1e-7)

    def create_dataset(self, dataset):
        """
        Create the dataset for time series prediction.

        Parameters:
        - dataset: np.ndarray, input data

        Returns:
        - np.ndarray, input data
        - np.ndarray, output data
        """
        dataX, dataY = [], []
        for i in range(len(dataset)-self.look_back):
            a = dataset[i:(i + self.look_back), 0]
            dataX.append(a)
            dataY.append(dataset[i + self.look_back, 0])
        return np.array(dataX), np.array(dataY)

    def get_train_test(self):
        """
        Get the training and testing data.

        Returns:
        - np.ndarray, training input
        - np.ndarray, training output
        - np.ndarray, testing input
        - np.ndarray, testing output
        """
        train, test = self.load_data()
        trainX, trainY = self.create_dataset(train)
        testX, testY = self.create_dataset(test)
        return trainX, trainY, testX, testY
```

此类处理从数据中提取并预处理数据，使其适合 LSTM 训练，包括缩放和将数据分为训练集和测试集。

### 4.5：模型训练

现在让我们利用上面定义的所有代码来加载数据集，对其进行预处理，并训练我们的 LSTM 模型。

首先，让我们加载数据集：

```py
# Instantiate the dataset
dataset = TimeSeriesDataset( '2010-1-1', '2020-12-31', look_back=1)
trainX, trainY, testX, testY = dataset.get_train_test()
```

在这个例子中，它被配置为从[Kaggle](https://www.kaggle.com/datasets/alirezajavid1999/google-stock-2010-2023?select=Google_Stock_Train+%282010-2022%29.csv)获取 Google（GOOGL）的历史数据，时间跨度从 2010 年 1 月 1 日到 2020 年 12 月 31 日。

look_back=1：此参数设置每个输入样本中包含的过去时间步数。在这里，每个输入样本将包含来自 1 个先前时间步的数据，这意味着模型将使用一天的数据来预测下一天。

get_train_test()：此方法处理获取的数据，对其进行归一化，并将其分为训练集和测试集。这对于在数据的一个部分上训练模型并在另一个部分上验证其性能以检查过拟合是必不可少的。

```py
# Reshape input to be [samples, time steps, features]
trainX = np.reshape(trainX, (trainX.shape[0], trainX.shape[1], 1))
testX = np.reshape(testX, (testX.shape[0], testX.shape[1], 1))
```

此重塑步骤调整数据格式为 LSTM 期望的格式。LSTMs 需要输入以`[samples, time steps, features]`的形状。在这里：

+   **样本数**：数据点的数量。

+   **时间步数**：每个样本的时间步数（`look_back`）。

+   **特征数**：每个时间步的特征数（在这种情况下，1，因为我们可能正在查看数据的单一维度，如收盘价）。

```py
look_back = 1  # Number of previous time steps to include in each sample
hidden_size = 256  # Number of LSTM units
output_size = 1  # Dimensionality of the output space

lstm = LSTM(input_size=1, hidden_size=hidden_size, output_size=output_size)
```

在此代码中：

+   `hidden_size` : 隐藏层中 LSTM 单元的数量，设置为 256。这定义了模型的容量，更多的单元可能能够捕捉更复杂的模式，但也需要更多的计算能力和数据来有效地训练。

+   `output_size` : 输出维度，在本例中为 1，表明模型对每个输入样本预测单个值，例如下一天的股票价格。

```py
trainer = LSTMTrainer(lstm, learning_rate=1e-3, patience=50, verbose=True, delta=0.001)
trainer.train(trainX, trainY, testX, testY, epochs=1000, batch_size=32)
```

我们将速率设置为 1e-3（0.001）。过高的学习率可能导致模型快速收敛到次优解，而过低的学习率可能使训练过程缓慢，甚至可能陷入停滞。我们还指定了耐心值为 50，如果验证损失在 50 个 epoch 内没有改善，将停止模型训练。

`train()`方法在指定的 epoch 数和批量大小上执行训练过程。在训练过程中，模型每 10 个 epoch 打印一次模型性能，输出类似于以下内容：

```py
Epoch 1/1000 - Loss: 0.25707, Val Loss: 0.43853
Epoch 11/1000 - Loss: 0.06463, Val Loss: 0.06056
Epoch 21/1000 - Loss: 0.05313, Val Loss: 0.02100
Epoch 31/1000 - Loss: 0.04862, Val Loss: 0.01134
Epoch 41/1000 - Loss: 0.04512, Val Loss: 0.00678
Epoch 51/1000 - Loss: 0.04234, Val Loss: 0.00395
Epoch 61/1000 - Loss: 0.04014, Val Loss: 0.00210
Epoch 71/1000 - Loss: 0.03840, Val Loss: 0.00095
Epoch 81/1000 - Loss: 0.03703, Val Loss: 0.00031
Epoch 91/1000 - Loss: 0.03595, Val Loss: 0.00004
Epoch 101/1000 - Loss: 0.03509, Val Loss: 0.00003
Epoch 111/1000 - Loss: 0.03442, Val Loss: 0.00021
Epoch 121/1000 - Loss: 0.03388, Val Loss: 0.00051
Epoch 131/1000 - Loss: 0.03346, Val Loss: 0.00090
Epoch 141/1000 - Loss: 0.03312, Val Loss: 0.00133
Early stopping
```

最后，让我们绘制训练和验证损失图，以更好地了解可能的收敛/发散。我们可以使用以下代码行实现：

```py
plot_manager = PlotManager()

# Inside your training loop
plot_manager.plot_losses(trainer.train_losses, trainer.val_losses)

# After your training loop
plot_manager.show_plots()
```

将绘制与以下类似的图表：

![训练和验证图 - 图片由作者提供](img/a645e44db7e3ca9929f81aaf281b6858.png)

训练和验证图 – 图片由作者提供

从图中我们可以看到，在早期 epoch 中，训练和验证损失迅速下降，这表明我们的初始化技术（Xavier）可能不适合这个目的。尽管在约 90 个 epoch 后触发了早期停止，并实现了令人印象深刻的性能，但我们仍可以尝试降低学习率并运行更多 epoch。此外，我们可以尝试使用其他技术，如学习率调度器或 Adam 优化。关于 Adam 优化的全面文章，您可以在这里找到：

> [**Adam 优化器的数学原理**](https://towardsdatascience.com/the-math-behind-adam-optimizer-c41407efe59b)

## 5: 高级 LSTM 模型

让我们简要探讨一些受 LSTM 启发的模型，根据任务的不同，这些模型可能表现得更好。我将在单独的文章中深入探讨每个模型，所以请不要忘记点击以下按钮以保持更新。

### 5.1: 双向 LSTM

此设置使用两个独立的 LSTM：一个从开始到结束处理输入（正向方向），另一个从结束到开始处理输入（反向方向）。这种方法确保网络在每一个点上对序列都有全面的知识，从而增强了模型对上下文的理解。在语音识别等应用中特别有效，因为周围的上下文对解释有显著影响。

### 5.2: 堆叠 LSTM

通过增加模型的深度，堆叠 LSTM 由多个 LSTM 单元堆叠而成。这种结构允许模型在不同的抽象级别上学习，每一层处理并传递其解释给下一层。通过在各个层捕获更细微的特征，堆叠 LSTM 可以更有效地处理更复杂的任务，提供更深、更丰富的数据表示。

### 5.3: 视孔连接

与标准 LSTM 不同，其中门控单元只与先前的隐藏状态和当前输入交互，视孔连接允许门控单元也能“窥视”细胞状态。这种额外的视角提供了额外的上下文，增强了门控单元做出更准确决策的能力，关于保留、更新或遗忘多少信息。这可能导致更精确的更新和改进，在长期洞察力至关重要的任务中。

## 结论

LSTM 在人工智能和机器学习领域扮演着至关重要的角色，特别是在时间序列分析、自然语言处理和其他理解时间流动至关重要的领域。它们保留和使用过去信息以完成当前任务的能力，使它们在预测、数据分类和生成序列方面极为有用，在这些序列中，早期输入对后续输出有显著影响。

LSTM 的灵活性为不同领域的创新开辟了丰富的可能性。通过实验不同的 LSTM 配置及其应用，你可以在学术研究和实际应用中取得显著的进步。无论是增强语音识别系统，为金融行业构建高级预测模型，还是开发用于医疗诊断的响应系统，LSTM 提供了一套强大的工具，可以显著提升你解决方案的智能和有效性。

## 参考文献

1.  Hochreiter, S., & Schmidhuber, J. (1997). 长短期记忆. 神经计算，9(8)，1735–1780。论文链接

1.  Gers, F. A., Schmidhuber, J., & Cummins, F. (2000). 学习遗忘：使用 LSTM 的持续预测. 神经计算，12(10)，2451–2471。论文链接

1.  Goodfellow, I., Bengio, Y., & Courville, A. (2016). 深度学习. MIT 出版社。
