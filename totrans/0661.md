# 从头开始实现简单的神经网络反向传播

> 原文：[`towardsdatascience.com/implementing-simple-neural-network-backpropagation-from-scratch-baba8a92d232`](https://towardsdatascience.com/implementing-simple-neural-network-backpropagation-from-scratch-baba8a92d232)

### 我为什么写这篇文章：

我一直大量使用机器学习库，但最近我意识到我还没有完全探索反向传播是如何工作的。

> **理解基础知识对于跟上最新技术并识别机器学习项目中的错误至关重要。**

在这篇文章中，我分享了我使用 NumPy 从头开始构建简单神经网络的体验，并将其性能与 PyTorch 实现进行了比较。这将使你能够亲身体验反向传播背后的基本概念。

### 概述

**・XOR 门问题的介绍**

**・构建 2 层神经网络**

**・前向传播**

**・反向传播的链式法则**

**・使用 NumPy 实现**

**・与 PyTorch 比较结果**

**・总结**

**・参考文献**

![由 Google DeepMind 在 Unsplash 上的照片](img/f96a9258479f13719437bbefcd3e2d66.png)

由[Google DeepMind](https://unsplash.com/@googledeepmind?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

### **XOR 门问题的介绍**

XOR（异或）门问题对于神经网络来说被认为是简单的，因为它涉及到学习输入和输出之间简单关系模式的学习，一个设计得当的网络可以捕捉到这种模式，即使它不是线性可分的（这意味着你不能画一条直线来根据输入将输出分成两组）。神经网络，尤其是那些具有隐藏层的神经网络，能够学习非线性模式。让我们看看 XOR 门的输入和输出。以下是我们的 4 个训练数据。

![训练数据（XOR 门的输入和输出）](img/a1f29c03bcb55485684ed6032a9fdced.png)

训练数据（XOR 门的输入和输出）

### **构建 2 层神经网络**

我们以最简单的两层全连接神经网络为例来解决 XOR 门问题。以下是这个网络的结构。输入层有 j 个节点，*j* = 2 在我们的例子中。隐藏层有*i*个节点，*i* = 4。输出层有*k*个节点，k = 1。

![2 层神经网络结构（作者提供）](img/55e5b8e3c41fdf545ab136fff4acf32a.png)

2 层神经网络结构（作者提供）

### 前向传播：关键概念：矩阵计算！

**理解训练数据和网络参数：** 输入数据 *x* 被表示为一个*(2,4)*的矩阵。这种格式被使用是因为我们有 4 个训练示例，每个示例包含 2 个输入。

![训练数据 x](img/8b366e0b7b7c1fc4ace7dd80a4f6437e.png)

训练数据 x

层之间的权重是*w¹*和*w²*。在这里，*w¹*是一个维度为*(i, j)*的矩阵，而*w²*是一个维度为(*k, i)*的矩阵。每个层的偏差*b¹*和*b²*在神经网络中起着重要作用，通过在激活函数中引入轻微的偏移来提供额外的灵活性。_b*¹的维度为*(i, 1)*，而 _b*²的维度为*(k,1)*。将 _b*¹的维度选择为*(i, 1)*而不是*(j, i)*是有意为之的，以最小化参数数量，从而简化模型而不影响其有效性。**激活函数**：在这里我使用了 Sigmoid 函数。

前向传播的数学方程如下：

![反向传播计算顺序](img/1795c1632a4c9e10efaedb3cb287eb40.png)

网络预测与实际答案之间的差异是通过**损失函数**来计算的。这个误差衡量了网络的猜测有多“偏离”。我使用交叉熵损失作为损失函数，因为 XOR 门问题是一个二分类问题。

![链式法则的示例](img/04f3ef47828c262370b29affa929c5f0.png)

其中*N*是训练数据数量，*N=4*，y 代表真实标签，**a²**是网络的输出。

### **反向传播的链式法则**

**什么是反向传播？** 一旦得到误差（损失），算法就会从输出层（预测发生的地方）反向工作到输入层，计算网络的每个部分（每个节点）对误差的贡献有多大。它是通过使用微积分，特别是链式法则，来找到误差函数相对于网络中每个权重的梯度的。

![反向传播计算顺序](img/974f429734ae2c5da5c08feddf63cfba.png)

反向传播计算顺序

**什么是链式法则？** 如果一个变量*z*依赖于变量*y*，而*y*本身又依赖于变量*x*，那么*z*也通过中间变量*y*依赖于*x*。在这种情况下，链式法则可以表示如下：

![链式法则的示例](img/3d5114a201e28433a1d12c8a8b51f084.png)

链式法则的示例

**链式法则的示例：** 在这个背景下，乘法的概念对你来说有意义吗？让我们考虑链式法则的一个更直观的解释：如果一辆汽车的速度是自行车的两倍，而自行车的速度是步行者的四倍，那么汽车的速度是步行者的 2 × 4 = 8 倍。这个类比提供了使用乘法在链式法则中的直观理由。

为了计算每个梯度并确定相对于 w²、b²、w¹和 b¹的损失梯度，我遵循了上述反向传播计算顺序。如图中提供的方程所示，计算相对于 w²的损失梯度的算法涉及将相对于前一个元素 z²的损失梯度乘以后续元素 a¹。相对于 b²的损失梯度等同于相对于前一个元素 z²的损失梯度。同样的逻辑也适用于 w¹和 b¹。**这是神经网络反向传播中的基本规则。**

反向传播计算的一个重要方面是**确保矩阵维度对齐**。请注意，A circ B 表示逐元素乘法。

![](img/4d3d8306e5362864a4dc6f112c824adc.png)![](img/d275232748d1e2fa67fb3112e87db6d0.png)

### Numpy 实现和学习结果

以下是用 Python 编写的用于学习和评估 XOR 门问题的代码。为此，我们采用了最简单的学习算法——梯度下降。代码实现遵循上述讨论的公式，但在实现过程中需要注意以下几点：

**・相对于偏差的损失梯度（d_bias2）：这个梯度量化了偏差对所有训练数据中损失变化的总体影响。它是 delta_z2 的总和。同样的原理也适用于 d_bias1。此外，设置 keepdims=True 至关重要，以防止广播错误。**

**・梯度平均：** 在提供的源代码中，损失相对于权重和偏差的梯度通过样本数量 N 进行平均。请注意，为了简化，数学方程中省略了 1/N 的因子。

完整的实现和结果可在**[GitHub](https://github.com/siqi920/Neural-Network-Backpropagation-from-Scratch)**上找到。

```py
import numpy as np
import matplotlib.pyplot as plt

# Defining the Neural Network for XOR
class NeuralNetwork:
    def __init__(self, input_size, hidden_size, output_size):
        np.random.seed(314)
        self.theta1 = np.random.rand(hidden_size, input_size).astype(np.float32)
        self.theta2 = np.random.rand(output_size, hidden_size).astype(np.float32)
        self.bias1 = np.random.rand(hidden_size,1).astype(np.float32)
        self.bias2 = np.random.rand(output_size,1).astype(np.float32)

    def sigmoid(self, x):
        return 1 / (1 + np.exp(-x))

    def sigmoid_derivative(self, x):
        return x * (1 - x)

    def forward_run(self, input):
        # print(f"theta1_input: {self.theta1}  bias1:{self.bias1} theta2: {self.theta2} bias2:{self.bias2}")
        z1 = np.dot(self.theta1, input) + self.bias1
        a1 = self.sigmoid(z1)
        z2 = np.dot(self.theta2, a1) + self.bias2
        a2 = self.sigmoid(z2)
        return a2, a1

    def back_propagate(self, input, output, a2, a1):
        N = input.shape[0]
        delta_a2 = (a2 - output)/(a2*(1-a2))
        delta_z2 = delta_a2 * self.sigmoid_derivative(a2) 
        d_theta2 = np.dot(delta_z2, a1.T) / N
        d_bias2 = np.sum(delta_z2, axis=1, keepdims=True)  # Sum across columns for each bias
        delta_a1 = np.dot(self.theta2.T, delta_z2)
        delta_z1 = delta_a1 * self.sigmoid_derivative(a1)
        d_theta1 = np.dot(delta_z1, input.T) / N
        d_bias1 = np.sum(delta_z1, axis=1, keepdims=True) / N  # Sum across columns for each bias
        return d_theta2, d_theta1, d_bias2,  d_bias1

    def loss(self, output, a2):
        # cross entropy loss
        return - (1 / output.shape[0]) * np.sum(output * np.log(a2) + (1 - output) * np.log(1 - a2))
        # squared error loss
        # return np.sum((output - a2) ** 2) / output.shape[0]

# XOR Training Data
inputs = np.array([[0, 0], [0, 1], [1, 0], [1, 1]]).T
outputs = np.array([0, 1, 1, 0])
print(f"outputs: {outputs.shape[0]}")

# Network Parameters
input_size = 2
hidden_size = 4
output_size = 1
learning_rate = 0.1
epochs = 10000

# Initialize and Train the Network
nn = NeuralNetwork(input_size, hidden_size, output_size)

losses = []
theta1_0 = []
for epoch in range(epochs):
    a2, a1 = nn.forward_run(inputs)
    d_theta2, d_theta1, d_bias2, d_bias1 = nn.back_propagate(inputs, outputs, a2, a1)
    nn.theta2 -= learning_rate * d_theta2
    nn.theta1 -= learning_rate * d_theta1
    nn.bias2 -= learning_rate * d_bias2
    nn.bias1 -= learning_rate * d_bias1
    theta1_0.append(nn.theta1 [0][0])
    loss = nn.loss(outputs, a2)
    losses.append(loss)

# print the last losses
print(f"losses: {losses[-1]}")
# Plot the Loss over Time
plt.plot(losses)
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.title('Training Loss Over Time')
plt.show()

# plot the relationship between the loss and nn.theta2
plt.plot(theta1_0, losses)
plt.xlabel('Theta1_0')
plt.ylabel('Loss')
plt.title('Loss vs Theta1_0')
plt.show()

# Testing the Neural Network
test_inputs = np.array([[0, 0], [0, 1], [1, 0], [1, 1]]).T
print(f"shape: {test_inputs.shape[1]}")
for i in range(test_inputs.shape[1]):
    input = test_inputs[:, [i]]
    prediction = nn.forward_run(input)
    print(prediction[0])
    print(f"Input: {test_inputs[:, [i]].T}, Prediction: {prediction[0]}")
```

![使用 Numpy 的学习结果](img/4ce969e5fac9665e9310a9bb2eee90b4.png)

使用 Numpy 的学习结果

### **使用 PyTorch 比较学习结果**

为了与 Numpy 的学习结果进行比较，**我们手动设置了与 Numpy 实现相同的权重和偏差**，通过使用 model.layer1.weight.data = torch.tensor(theta1,dtype=torch.float32)。

```py
import torch
from torch import nn
import numpy as np
import matplotlib.pyplot as plt

device = torch.device("mps" if torch.cuda.is_available() else "cpu") # for GPU or CPU
# device = torch.device("mps") # for Mac M1 chip
print("device :",device)

# set reproducibility to get the same results using numpy and torch

input_size = 2
hidden_size = 4
output_size = 1
learning_rate = 0.1
epochs = 10000

# Set the seed for reproducibility
np.random.seed(314)
# Generate initial weights and biases using NumPy
theta1 = np.random.rand(hidden_size, input_size).astype(np.float32)
theta2 = np.random.rand(output_size, hidden_size).astype(np.float32)
bias1 = np.random.rand(hidden_size).astype(np.float32)
bias2 = np.random.rand(output_size).astype(np.float32)

# XOR Data
X = torch.tensor([[0, 0], [0, 1], [1, 0], [1, 1]], dtype=torch.float)
print('X', X.shape)
Y = torch.tensor([[0], [1], [1], [0]], dtype=torch.float)

# Model definition
class XORNet(nn.Module):
    def __init__(self):
        super(XORNet, self).__init__()
        self.layer1 = nn.Linear(input_size, hidden_size)
        self.layer2 = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        x = torch.sigmoid(self.layer1(x))
        x = torch.sigmoid(self.layer2(x))
        return x
# Initialize the model
model = XORNet()
# print(model)

# Manually set the weights and biases
model.layer1.weight.data = torch.tensor(theta1,dtype=torch.float32)  
model.layer1.bias.data = torch.tensor(bias1,dtype=torch.float32)
model.layer2.weight.data = torch.tensor(theta2,dtype=torch.float32)  
model.layer2.bias.data = torch.tensor(bias2,dtype=torch.float32)

# Print model parameters
for name, param in model.named_parameters():
    if param.requires_grad:
        print(name, param.data)

# Binary Cross Entropy Loss
# By defaul, reduction='mean': the sum of the output will be divided by the number of elements in the output
loss_function = nn.BCELoss() 

# Optimizer
optimizer = torch.optim.SGD(model.parameters(), lr=learning_rate)

# Training loop
losses = []
for epoch in range(epochs):
    # Forward pass
    Y_pred = model(X)
    loss = loss_function(Y_pred, Y)
    losses.append(loss.item())

    # Backward pass and automatic update
    optimizer.zero_grad()
    loss.backward()
    optimizer.step()

    # Print loss every 1000 epochs
    if (epoch+1) % 1000 == 0:
        print(f'Epoch {epoch+1}/{epochs}, Loss: {loss.item():.5f}')

# print the last losses
print(f"losses: {losses[-1]}")
# Plot the Loss over Time
plt.plot(losses)
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.title('Training Loss')
plt.show()

# Test the model
with torch.no_grad():
    Y_pred = model(X)
    for i in range(Y_pred.size(0)):
        print(f"Input: {X[i]}", f"Prediction: {Y_pred[i][0]}")
    # predicted = Y_pred.round()
    # accuracy = (predicted.eq(Y).sum().float() / Y.size(0)).item()
    # print(f'Accuracy: {accuracy * 100:.2f}%')
```

![使用 Pytorch 的学习结果](img/4233cd18fe4e44c46683c9b1ba485f4e.png)

使用 Pytorch 的学习结果

### **总结：**

・尽管我们今天经常依赖机器学习库，但从头开始构建神经网络是有优势的。**理解基础知识对于跟上最新技术并识别机器学习项目中的错误至关重要。**

・学习曲线表明，NumPy 实现和基本 PyTorch 实现的结果相似，但并不完全相同。各种因素可能导致差异，例如计算精度（float32 与 float64）的差异，以及每个框架如何管理数值稳定性，包括 sigmoid 激活函数中的指数函数或损失计算中的对数函数的实现方式。

我强烈建议手动比较 NumPy 和 PyTorch 实现中每一步的结果，以确定差异开始出现的地方。

### **参考文献**

神经网络和反向传播的详细介绍：安德烈·卡帕西（Andrej Karpathy）的 micrograd 构建（[YouTube 链接](https://www.youtube.com/watch?v=VMj-3S1tku0&t=8071s)）

・XOR 门的神经网络实现（[链接](http://theshybulb.com/2017/09/27/xor-neural-network.html)）

**感谢阅读！**

### 关于我

作为一名曾经的研究工程师，我现在正在休假，探索世界，我很乐意与你一起回顾机器学习的基础知识。欢迎在[领英](https://www.linkedin.com/in/siqi-sun-uk/)上与我联系。
