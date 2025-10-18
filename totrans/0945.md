# 循环神经网络——序列建模简介

> 原文：[`towardsdatascience.com/recurrent-neural-networks-an-introduction-to-sequence-modelling-478e0e07c4ec`](https://towardsdatascience.com/recurrent-neural-networks-an-introduction-to-sequence-modelling-478e0e07c4ec)

!["https://www.flaticon.com/free-icons/connection" title="connection icons">连接图标由 Freepik - Flaticon 创建。](img/69f9491886e9585bd2c55cae2073cbbc.png)

“[`www.flaticon.com/free-icons/connection`](https://www.flaticon.com/free-icons/connection)” title=”connection icons”>连接图标由 Freepik – Flaticon 创建。

* * *

许多问题和现象都是基于序列的。常见的例子包括语音、天气模式和时序。这些系统的下一个位置取决于先前状态。

很不幸，传统的神经网络无法处理也无法预测这种类型的数据，因为它们在分析输入时是孤立的。它们没有意识到数据实际上是序列的。

*因此，我们如何预测这种类型的数据？*

好吧，我们转向一种叫做循环神经网络的东西！

> **注意：** 存在一些技术和方法可以使传统的神经网络与序列数据一起工作。但这就像试图把大象塞进鞋盒里——这根本不起作用！

如果你对标准神经网络不熟悉，我有一系列博客推荐给你查看！我建议在继续学习 RNNs 之前，先熟悉这些常规神经网络的工作原理。

> [**神经网络**](https://medium.com/@egorhowell/list/616db722dbbb)

## 什么是循环神经网络？

以下是一个演示循环神经网络（RNNs）的示意图：

![RNNs 的示例架构。图由作者绘制。](img/b1f0dc0d610404c9441f4cd1aa705834.png)

RNNs 的示例架构。图由作者绘制。

左边是一个循环神经元，右边是 *通过时间展开的* 循环神经元。RNN 看起来与一个 [vanilla 前馈神经网络](https://medium.com/towards-data-science/forward-pass-backpropagation-neural-networks-101-3a75996ada3b) 相似，但关键的区别在于它接收来自先前反向执行的输入。

正因如此，它们被称为“循环”，因为每一步的输出都会随时间传播，以帮助计算下一步的值。系统中有一些固有的“记忆”有助于模型捕捉历史模式。

例如，在预测 _**Y_1*** 时，它会使用 ***X_1*** 的输入以及从 ***Y_0*** 的前一个时间步的输出。由于 ***Y_0*** 影响 ***Y_1***，我们可以看到 ***Y_0*** 也会间接影响 ***Y_2***，生动地展示了该算法的循环特性。

## 隐藏状态

在文献中，你通常会看到隐藏状态的概念，通常用 ***h*** 表示，它通过循环神经元传递。

![RNNs 的示例架构，显示了隐藏状态。图由作者绘制。](img/f78144a8032fae629649666afeae0bea.png)

RNNs 的示例架构，显示了隐藏状态。图由作者绘制。

在简单的情况下，隐藏状态仅仅是细胞的输出，所以 ***h=Y***。然而，正如我们将在后续文章中看到的，在像[长短期记忆（LSTM）](https://en.wikipedia.org/wiki/Long_short-term_memory)和[门控循环单元 GRU](https://en.wikipedia.org/wiki/Gated_recurrent_unit)这样的更复杂的细胞中，这只有在某些情况下才是正确的。

因此，最好明确我们传递给每个神经元的以及输入的内容，这就是为什么在大多数文献中都是这样展示的。

## 理论

每个循环神经元的隐藏状态可以按照以下方式计算：

![循环神经元隐藏状态方程。由作者使用 LaTeX 绘制。](img/186edfa18c847b8976746406aca4d854.png)

循环神经元隐藏状态方程。由作者使用 LaTeX 绘制。

其中：

+   _**h_t*** 是时间* **t**_ 的隐藏状态。

+   ***h_{t−1}*** 是前一个时间步的隐藏状态。

+   _**x_t**_ 是时间* **t**_ 的输入数据。

+   _**W_h**_ 是隐藏状态的权重矩阵。

+   _**W_x**_ 是输入数据的权重矩阵。

+   _**b_h**_ 是隐藏状态的偏置向量。

+   ***σ*** 是 [激活函数](https://contributor.insightmediagroup.io/activation-functions-non-linearity-neural-networks-101-ab0036a2e701?sk=2f9905af9d2a8ad5d85aa537f1c48d48)，通常是 tanh 或 sigmoid。

> **注意**：这些值可以是标量，但在大多数实际应用中通常是向量；因此，它们被这样表示。

然后每个循环神经元的预测输出为：

![循环神经元输出方程。由作者使用 LaTeX 绘制。](img/436eee6557a139e689afdc8cc26f65dc.png)

循环神经元输出方程。由作者使用 LaTeX 绘制。

其中：

+   _**y_t**_ 是时间* **t**_ 的输出。

+   _**W_y**_ 是与输出相关的权重矩阵。

+   _**b_y**_ 是输出偏置向量。

如你所见，大部分的符号和变量与常规的前馈神经网络相似。唯一的区别是隐藏状态的传递，这可以看作是模型用来预测输出的另一个输入或特征。

> 我喜欢将 RNNs 看作是神经网络的[自回归模型](https://contributor.insightmediagroup.io/how-to-forecast-time-series-using-autoregression-1d45db71683)等价物。

每个隐藏层可以包含多个循环神经元，因此我们将通过一个隐藏状态向量传递给每个后续输入神经元。这使得网络能够捕捉和表示数据中的更复杂模式。你可以想象这就像每个时间步长内的一个微型神经网络。

## 工作示例

我们可以通过一个简单的例子来回顾一下，解释 RNN 内部真正发生的事情。这将会是一个非常简单的场景，但它将说明你需要了解的主要直觉。实际上，没有真实世界的问题会这么简单！

### 设置

假设我们有一系列数字 1，2 和 3，我们希望训练一个 RNN 来预测序列中的下一个数字，即 4。

我们 RNN 的结构如下：

+   一个输入神经元

+   一个隐藏神经元

+   一个输出神经元

我们可以随机初始化权重和偏差：

+   _**W_x**_（输入到隐藏权重）：0.5

+   _**W_h**_（隐藏到隐藏权重）：1.0

+   _**b_h**_（隐藏偏差）：0

+   **𝑏_𝑦**（输出偏差）：0

并使用以下激活函数：

+   隐藏层：**tanh**

+   输出层：**None**（恒等/线性）

初始隐藏状态值：

+   _**h_0 = 0**_

### 时间步 1（输入：1）

第一个隐藏状态的计算如下：

![第一个隐藏状态更新。由作者使用 LaTeX 编写。](img/256beb88f5715ba47cd73ae7342c73da.png)

第一个隐藏状态更新。由作者使用 LaTeX 编写。

然后输出计算如下：

![第一个输出状态。由作者使用 LaTeX 编写。](img/f38951584e4a486e41ca32c1a0799d73.png)

第一个输出状态。由作者使用 LaTeX 编写。

在这个例子中，输出激活函数是恒等函数，因此输出值与隐藏状态值相同。然而，请记住，在许多问题中这并不总是如此。

### 时间步 2（输入：2）

我们现在可以使用最近计算出的 _**h_1**_ 值，对时间步 2 的下一个输入值重复上述过程：

![第二隐藏状态更新。由作者使用 LaTeX 编写。](img/1cd7446faa8f6196ab965269f2c4d100.png)

第二隐藏状态更新。由作者使用 LaTeX 编写。

再次，我们在时间步 2 计算输出值：

![第二个输出状态。由作者使用 LaTeX 编写。](img/0f97238a269782511c3e16c380485c92.png)

第二个输出状态。由作者使用 LaTeX 编写。

### 时间步 3（输入：3）

最后，对于最后一个输入值和第三个时间步：

![第三隐藏状态更新。由作者使用 LaTeX 编写。](img/a333d0aabc5d72826c8e4220dd5177ce.png)

第三隐藏状态更新。由作者使用 LaTeX 编写。

![第三个输出状态。由作者使用 LaTeX 编写。](img/17489ff805513b36a772787dff69852f.png)

第三输出状态。由作者使用 LaTeX 编写。

因此，当前模型预测的下一个数字为 0.984，这显然与实际值 4 相差甚远。在现实中，我们会有一个更广泛的训练集，并通过时间反向传播来优化我们的参数。这将在我的下一篇文章中介绍！

幸运的是，所有这些计算和优化都是通过 Python 中的 PyTorch 和 TensorFlow 等包完成的。我将在本文后面展示如何进行此操作的示例！

## RNN 的类型

上述示例说明了多对一 RNN 的逻辑过程。我们以多个输入（1，2，3）开始，旨在预测序列中的下一个数字，这是一个单一值。

然而，还有其他类型的 RNN 用于不同的任务，我们现在将逐一介绍。

### 一对一

这只是一个传统的神经网络，它有一组输入，给出单个预测。它在解决一般的监督机器学习问题中很有帮助。

![一对一循环神经网络。图由作者绘制。](img/b4a804c1f7f24710538ecebbcef2b74a.png)

一对一循环神经网络。图由作者绘制。

### 一对多

单个输入导致多个输出。这可以用来生成图像标题和创作音乐。

![一对多循环神经网络。图由作者绘制。](img/5b1fa9052c0ff034ee24d70ceb47623b.png)

一对多循环神经网络。图由作者绘制。

### 多对一

几个输入生成一个最终的输出；情感分析是用于这种架构的例子。你给它一个电影评论，如果电影好，它会分配+1，如果电影不好，它会分配-1。

![多对一循环神经网络。图由作者绘制。](img/cbcec03aea97e90dc16ef69a177d8db1.png)

多对一循环神经网络。图由作者绘制。

### 多对多

这个模型在每一步都接收输入并产生输出。这种架构用于机器翻译，也用于语音标注等问题。

![多对多循环神经网络。图由作者绘制。](img/a25984b949c458b83495005c2a7ba1a3.png)

多对多循环神经网络。图由作者绘制。

### 编码器-解码器

最后，你可以有一个编码器-解码器网络。这是一个多对一网络后面跟着一个一对多网络。它通常用于将一种语言的句子翻译成另一种语言。

> 编码器-解码器模型是用于创建 LLMs 的 transformer 模型的基础。

![编码器-解码器循环神经网络。图由作者绘制。](img/29955d58ae68f77e924d97a200868854.png)

编码器-解码器循环神经网络。图由作者绘制。

## PyTorch 示例

下面是一个简单的在 PyTorch 中实现简单 RNN 的例子。它通过我们上面解决的问题，其中我们有输入 1,2,3，并想要预测序列中的下一个数字。

```py
import torch
import torch.nn as nn
import torch.optim as optim

# RNN Model Definition
class SimpleRNN(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super(SimpleRNN, self).__init__()
        self.hidden_size = hidden_size
        self.rnn = nn.RNN(input_size, hidden_size, batch_first=True)
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        x = x.unsqueeze(-1)
        h_0 = torch.zeros(1, x.size(0), self.hidden_size)
        rnn_out, _ = self.rnn(x, h_0)
        out = self.fc(rnn_out[:, -1, :])
        return out

# Dataset
train = torch.tensor([1, 2, 3, 4], dtype=torch.float32)
target = torch.tensor([5], dtype=torch.float32)

# Model Configuration
input_size = 1
hidden_size = 1
output_size = 1
model = SimpleRNN(input_size, hidden_size, output_size)

# Loss and Optimizer
criterion = nn.MSELoss()
optimizer = optim.Adam(model.parameters(), lr=0.01)

for epoch in range(1000):
    optimizer.zero_grad()
    output = model(train.unsqueeze(0)).squeeze()  # Add batch dimension and squeeze to match target shape
    loss = criterion(output, target)
    loss.backward()
    optimizer.step()

# Function to Predict Next Number
def predict(model, input_seq):
    with torch.no_grad():
        input_seq = torch.tensor(input_seq, dtype=torch.float32).unsqueeze(0)
        output = model(input_seq).squeeze().item()
    return output

# Example Test Set
test = [2, 3, 4]
predicted = predict(model, test)
print(f'Input: {test}, Predicted Next Number: {predicted:.2f}')
```

运行此代码，经过 1000 个 epoch 后，我们的输出是 5！显然，在这种情况下，模型实际上是通过反向传播训练了 1000 次，这就是为什么它的性能比我们上面手工计算的例子要好得多。

如果您感兴趣，代码可在我的 GitHub 上找到：

> [**Medium-Articles/Neural Networks/rnn_example.py at main · egorhowell/Medium-Articles**](https://github.com/egorhowell/Medium-Articles/blob/main/Neural%20Networks/rnn_example.py)

## 优势与劣势

在获得所有这些新信息之后，让我们回顾一下 RNN 的主要优缺点：

### 优势

+   它们具有从先前输入中获取记忆的形式，这使得它们在处理基于序列的数据时很有帮助。

+   精确的权重和偏差在所有时间步长中共享，导致参数更少，泛化能力更好。

+   RNN 由于其递归性质，可以处理可变长度的序列。

### 劣势

+   它们严重受到消失[梯度问题](https://contributor.insightmediagroup.io/vanishing-exploding-gradient-problem-neural-networks-101-c8f48ec6a80b)的影响，这导致长期记忆问题。

+   每个步骤都依赖于前一个步骤的输出，这使得循环神经网络（RNNs）在计算上效率低下，因为它们不能并行化。

## 摘要

RNNs 对于建模序列非常有用，因为它们保留了先前执行的信息和记忆，这些信息随后传播到下一个预测。它们的优点是能够处理任何长度的输入，并且模型大小不会随着输入大小的增加而增加。然而，由于它们具有递归性质，不能并行化，因此它们在计算上效率低下，并且严重受到梯度消失问题的影响。

## 另一件事！

我提供一对一的辅导通话，我们可以讨论你需要的一切——无论是项目、职业建议，还是只是确定你的下一步。我在这里帮助你前进！

[**1:1 与 Egor Howell 的辅导通话**]

*职业指导、求职建议、项目帮助、简历审查*topmate.io](https://topmate.io/egorhowell/1203300)

## 与我联系

+   [**YouTube**](https://www.youtube.com/@egorhowell)

+   [**LinkedIn**](https://www.linkedin.com/in/egorhowell/)

+   [**Instagram**](https://www.instagram.com/egorhowell/)

+   [**网站**](https://egorhowell.com/)

## 参考文献 & 进一步阅读

+   *[斯坦福 RNN 技巧表](https://stanford.edu/~shervine/teaching/cs-230/cheatsheet-recurrent-neural-networks)*

+   *[《使用 Scikit-Learn、Keras 和 TensorFlow 进行动手机器学习，第 2 版》。作者：Aurélien Géron。2019 年 9 月。出版社：O’Reilly 媒体公司。ISBN：9781492032649](https://www.oreilly.com/library/view/hands-on-machine-learning/9781492032632/).*
