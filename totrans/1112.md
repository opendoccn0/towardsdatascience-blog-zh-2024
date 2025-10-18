# 深度神经网络微调背后的数学

> 原文：[`towardsdatascience.com/the-math-behind-fine-tuning-deep-neural-networks-8138d548da69`](https://towardsdatascience.com/the-math-behind-fine-tuning-deep-neural-networks-8138d548da69)

![由 DALL-E 生成的图片](img/e52619733a03d78be66ec65a12c2239e.png)

由 DALL-E 生成的图片

尽管你可能通过尝试几个模型、选择最佳表现者并调整一些设置来在机器学习中过得去，但深度学习并不遵循相同的规则。如果你曾经尝试过神经网络，你可能已经注意到它们的性能可能相当不稳定。你可能甚至看到像逻辑回归这样简单的方法击败了你那复杂的 200 层深度神经网络。

为什么会发生这种情况？深度学习是我们拥有的最先进的 AI 技术之一，但它需要坚实的理解和谨慎的处理。了解如何微调神经网络、了解其内部运作以及掌握其使用至关重要。这正是我们今天要深入探讨的！

在我们深入文章之前，我建议你打开这个 Jupyter Notebook。里面包含了我们今天将要覆盖的所有代码，所以把它放在手边会让跟随文章变得更加容易：

> [**models-from-scratch-python/Fine Tuning Deep Neural Networks/demo.ipynb at main ·…**](https://github.com/cristianleoo/models-from-scratch-python/blob/main/Fine%20Tuning%20Deep%20Neural%20Networks/demo.ipynb)

* * *

**索引**

**· 1: 简介** ∘ 1.1: 提升我们的基本神经网络 ∘ 1.2: 复杂性的路径

**· 2: 扩展模型复杂性** ∘ 2.1: 添加更多层

**· 3: 提高学习效率的优化技术** ∘ 3.1: 学习率 ∘ 3.2: 提前停止技术 ∘ 3.3: 初始化方法 ∘ 3.4: Dropout ∘ 3.5: 梯度裁剪

**· 4: 确定最佳层数** ∘ 4.1: 层数深度与模型性能 ∘ 4.2: 测试和选择适当深度的策略

**· 5: 使用 Optuna 自动微调** ∘ 5.1: Optuna 简介 ∘ 5.2: 将 Optuna 集成到神经网络优化中 ∘ 5.3: 实际应用 ∘ 5.4: 优点和结果 ∘ 5.5: 局限性

**· 6: 结论** ∘ 6.1: 下一步是什么

· 更多资源

* * *

## 1: 简介

### 1.1: 提升我们的基本神经网络

在我们上一次的人工智能探索中，我们从零开始构建了一个神经网络。这个基本模型为我们打开了神经网络的世界——今天人工智能技术的核心。我们涵盖了基本知识：输入层、隐藏层和输出层，以及激活函数如何结合在一起来处理信息和做出预测。然后，我们通过在数字数据集上训练一个简单的神经网络来执行计算机视觉任务，将理论付诸实践。

现在，我们将在此基础上构建。我们将通过添加层和探索初始化、正则化和优化的各种技术来引入更多复杂性。当然，我们还将测试我们的代码，看看这些调整如何影响我们神经网络的性能。

如果你还没有阅读我之前关于从零开始构建神经网络的这篇文章，我建议你读一读。我们将在此基础上继续工作，并假设你已经熟悉我们涵盖的概念。

> [**神经网络背后的数学**](https://towardsdatascience.com/the-math-behind-neural-networks-a34a51b93873)

### 1.2: 复杂性的路径

将神经网络从基本设置转变为更复杂的设置，不仅仅是堆叠更多层或节点。这是一场精细的舞蹈，需要我们对网络结构和处理的数据的细微差别有深刻的理解。随着我们深入，我们的目标变为丰富我们神经网络的深度，通过分层增加复杂性，以更好地辨别数据中的复杂模式和联系。

然而，增加复杂性并非没有挑战。随着我们引入每一层，对精细优化技术的需求增加。这些技术不仅对有效学习至关重要，而且对于模型适应新、未见数据的能力也至关重要。本指南将指导你增强我们的基础神经网络。我们将深入研究精细调整网络的高级策略，包括调整学习率、采用早期停止，以及尝试各种优化算法，如 SGD（随机梯度下降）和 Adam。

我们还将讨论如何通过初始化方法启动的重要性，使用 dropout 避免过拟合的优势，以及为什么通过剪枝和归一化来控制我们网络的梯度对稳定性至关重要。此外，我们将解决确定添加最佳层数的挑战——足够多以提高学习效果，但又不会导致不必要的复杂性。

下面是我们在上篇文章中一起构建的神经网络和训练器类。我们将对其进行调整，并实际探索每个修改如何影响我们模型的表现：

```py
class NeuralNetwork:
    def __init__(self, input_size, hidden_size, output_size, loss_func='mse'):
        self.input_size = input_size
        self.hidden_size = hidden_size
        self.output_size = output_size
        self.loss_func = loss_func

        # Initialize weights and biases
        self.weights1 = np.random.randn(self.input_size, self.hidden_size)
        self.bias1 = np.zeros((1, self.hidden_size))
        self.weights2 = np.random.randn(self.hidden_size, self.output_size)
        self.bias2 = np.zeros((1, self.output_size))

        # track loss
        self.train_loss = []
        self.test_loss = []

    def __str__(self):
        return f"Neural Network Layout:nInput Layer: {self.input_size} neuronsnHidden Layer: {self.hidden_size} neuronsnOutput Layer: {self.output_size} neuronsnLoss Function: {self.loss_func}"

    def forward(self, X):
        # Perform forward propagation
        self.z1 = np.dot(X, self.weights1) + self.bias1
        self.a1 = self.sigmoid(self.z1)
        self.z2 = np.dot(self.a1, self.weights2) + self.bias2
        if self.loss_func == 'categorical_crossentropy':
            self.a2 = self.softmax(self.z2)
        else:
            self.a2 = self.sigmoid(self.z2)
        return self.a2

    def backward(self, X, y, learning_rate):
        # Perform backpropagation
        m = X.shape[0]

        # Calculate gradients
        if self.loss_func == 'mse':
            self.dz2 = self.a2 - y
        elif self.loss_func == 'log_loss':
            self.dz2 = -(y/self.a2 - (1-y)/(1-self.a2))
        elif self.loss_func == 'categorical_crossentropy':
            self.dz2 = self.a2 - y
        else:
            raise ValueError('Invalid loss function')

        self.dw2 = (1 / m) * np.dot(self.a1.T, self.dz2)
        self.db2 = (1 / m) * np.sum(self.dz2, axis=0, keepdims=True)
        self.dz1 = np.dot(self.dz2, self.weights2.T) * self.sigmoid_derivative(self.a1)
        self.dw1 = (1 / m) * np.dot(X.T, self.dz1)
        self.db1 = (1 / m) * np.sum(self.dz1, axis=0, keepdims=True)

        # Update weights and biases
        self.weights2 -= learning_rate * self.dw2
        self.bias2 -= learning_rate * self.db2
        self.weights1 -= learning_rate * self.dw1
        self.bias1 -= learning_rate * self.db1

    def sigmoid(self, x):
        return 1 / (1 + np.exp(-x))

    def sigmoid_derivative(self, x):
        return x * (1 - x)

    def softmax(self, x):
        exps = np.exp(x - np.max(x, axis=1, keepdims=True))
        return exps/np.sum(exps, axis=1, keepdims=True)

class Trainer:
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

    def train(self, X_train, y_train, X_test, y_test, epochs, learning_rate):
        for _ in range(epochs):
            self.model.forward(X_train)
            self.model.backward(X_train, y_train, learning_rate)
            train_loss = self.calculate_loss(y_train, self.model.a2)
            self.train_loss.append(train_loss)

            self.model.forward(X_test)
            test_loss = self.calculate_loss(y_test, self.model.a2)
            self.val_loss.append(val_loss)
```

## 2: 扩展模型复杂性

深入研究神经网络优化时，我们发现了一个颠覆性的策略：通过分层增加复杂性。这一举措不仅关乎增加模型规模；它关乎提高模型理解和解释数据细微差别的能力。

### 2.1: 添加更多层

**增加网络深度的原因**深度学习的核心在于其将层次化数据表示拼接起来的能力。通过增加更多层，我们实际上为神经网络配备了分解和了解日益复杂模式工具。想象一下，这是在教网络从识别简单的形状和纹理开始，逐渐发展到解开数据中的更复杂关系和特征。这种分层学习方法在某种程度上反映了人类理解信息的方式，从基本理解发展到复杂解释。

增加更多的层可以提高网络的“学习能力”，拓宽其视野以映射和消化更广泛的数据关系。这使得处理更复杂的任务成为可能。但并非无限制；随意添加层而不使其有意义地贡献于模型智能可能会使学习过程变得混乱而不是清晰。

**集成更多层的指南**

```py
class NeuralNetwork:
    def __init__(self, layers, loss_func='mse'):
        self.layers = []
        self.loss_func = loss_func

        # Initialize layers
        for i in range(len(layers) - 1):
            self.layers.append({
                'weights': np.random.randn(layers[i], layers[i + 1]),
                'biases': np.zeros((1, layers[i + 1]))
            })

        # track loss
        self.train_loss = []
        self.test_loss = []

    def forward(self, X):
        self.a = [X]
        for layer in self.layers:
            self.a.append(self.sigmoid(np.dot(self.a[-1], layer['weights']) + layer['biases']))
        return self.a[-1]

    def backward(self, X, y, learning_rate):
        m = X.shape[0]
        self.dz = [self.a[-1] - y]

        for i in reversed(range(len(self.layers) - 1)):
            self.dz.append(np.dot(self.dz[-1], self.layers[i + 1]['weights'].T) * self.sigmoid_derivative(self.a[i + 1]))

        self.dz = self.dz[::-1]

        for i in range(len(self.layers)):
            self.layers[i]['weights'] -= learning_rate * np.dot(self.a[i].T, self.dz[i]) / m
            self.layers[i]['biases'] -= learning_rate * np.sum(self.dz[i], axis=0, keepdims=True) / m

    def sigmoid(self, x):
        return 1 / (1 + np.exp(-x))

    def sigmoid_derivative(self, x):
        return x * (1 - x)
```

在本节中，我们对神经网络的操作方式进行了重大调整，目标是构建一个灵活支持任意数量层的模型。以下是变化的概述：

首先，我们删除了 `self.input`、`self.hidden` 和 `self.output` 变量，这些变量之前定义了每一层的节点数量。我们的目标是构建一个通用的模型，它可以管理任意数量的层。例如，为了复制我们在数字数据集上使用的先前模型——该模型有 64 个输入节点、64 个隐藏节点和 10 个输出节点——我们可以简单地设置如下：

```py
nn = NeuralNetwork(layers=[64, 64, 10])
```

你会注意到，代码现在循环遍历每一层三次，每次用于不同的目的：

在初始化过程中，每一层的所有权重和偏置都被设置。这一步对于为网络准备学习过程所需的初始参数至关重要。

在前向传播过程中，激活值 `self.a` 被收集到一个列表中，从输入层的激活值（本质上，输入数据 `X`）开始。对于每一层，它使用 `np.dot(self.a[-1], layer['weights']) + layer['biases']` 计算输入和偏置的加权和，应用 sigmoid 激活函数，然后将结果附加到 `self.a` 上。网络的输出是 `self.a` 中的最后一个元素，它代表了最终的输出。

在反向传播过程中，这一阶段首先计算出关于最后一层激活值（`self.dz`）的损失导数，并准备好输出层的错误列表。然后它通过网络（使用 `reversed(range(len(self.layers) - 1))`）回溯，计算隐藏层的误差项。这涉及到将当前误差项与下一层的权重（反向）点积，并乘以 sigmoid 函数的导数以处理非线性。

```py
class Trainer:
    ...
    def train(self, X_train, y_train, X_test, y_test, epochs, learning_rate):
        for _ in range(epochs):
            self.model.forward(X_train)
            self.model.backward(X_train, y_train, learning_rate)
            train_loss = self.calculate_loss(y_train, self.model.a[-1])
            self.train_loss.append(train_loss)

            self.model.forward(X_test)
            test_loss = self.calculate_loss(y_test, self.model.a[-1])
            self.test_loss.append(test_loss)
```

最后，我们已经更新了`Trainer`类，以适应`NeuralNetwork`类的变化。主要的调整在`train`方法中，特别是在重新计算训练和测试损失，因为网络的输出现在是从`self.model.a[-1]`而不是`self.model.a2`获取的。

这些修改不仅使我们的神经网络更能适应不同的架构，而且强调了理解数据流和梯度在网络中流动的重要性。通过简化结构，我们增强了在各个任务中实验和优化网络性能的能力。

## 3: 提升学习效率的优化技术

优化神经网络对于提高其学习能力、确保高效训练以及引导它们向最佳版本发展至关重要。让我们深入了解一些关键优化技术，这些技术对模型的表现有显著影响。

### 3.1: 学习率

学习率是调整网络权重以基于损失梯度的控制旋钮。它设定了我们的模型学习的节奏，决定了我们在优化过程中采取的步子的大小。将学习率调整得恰到好处可以帮助模型快速找到低误差的解决方案。另一方面，如果我们没有正确设置它，我们可能会得到一个模型，要么收敛得非常慢，要么根本找不到好的解决方案。

如果我们将学习率设置得太高，我们的模型可能会直接跳过最佳解决方案，导致行为异常。这可能会在训练过程中表现为准确度或损失剧烈波动。

学习率过低会导致训练过程缓慢，拖慢进度。在这里，你会看到训练损失在时间上几乎没有任何变化。

技巧在于在训练过程中监控我们的训练和验证损失，这可以给我们关于学习率表现的线索。两种实际的方法是在训练期间定期记录这些损失，然后绘制它们，以获得我们损失景观的清晰图景。在我们的代码中，我们使用 Python 的日志库来帮助我们跟踪这些指标。以下是它的样子：

```py
import logging
# Set up the logger
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class Trainer:
    ...
    def train(self, X_train, y_train, X_val, y_val, epochs, learning_rate):
        for epoch in range(epochs):
            ...
            # Log the loss and validation loss every 50 epochs
            if epoch % 50 == 0:
                logger.info(f'Epoch {epoch}: loss = {train_loss}, val_loss = {val_loss}')
```

在开始时，我们设置了一个记录器来捕获和显示我们的训练更新。这种设置允许我们每 50 个 epoch 记录训练和验证损失，为我们提供关于模型表现的持续反馈流。有了这种反馈，我们可以开始看到模式——也许我们的损失正在很好地下降，或者它可能有点过于波动，这表明我们可能需要调整学习率。

```py
def smooth_curve(points, factor=0.9):
    smoothed_points = []
    for point in points:
        if smoothed_points:
            previous = smoothed_points[-1]
            smoothed_points.append(previous * factor + point * (1 - factor))
        else:
            smoothed_points.append(point)
    return smoothed_points

smooth_train_loss = smooth_curve(trainer.train_loss)
smooth_val_loss = smooth_curve(trainer.val_loss)

plt.plot(smooth_train_loss, label='Smooth Train Loss')
plt.plot(smooth_val_loss, label='Smooth Val Loss')
plt.title('Smooth Train and Val Loss')
plt.xlabel('Epochs')
plt.ylabel('Loss')
plt.legend()
plt.show()
```

上面的代码将使我们能够绘制训练和验证损失，从而更好地理解损失在训练过程中的行为。请注意，我们添加了一个`smoothing`元素，因为我们预计在许多迭代中会有一些噪声。平滑噪声将帮助我们更好地分析图表。

按照这种方法，一旦我们开始训练，我们可以期待看到日志弹出，提供我们的进度快照，并帮助我们沿途做出明智的调整。

![训练和验证损失日志 - 作者提供](img/d8ab7cb912ab4d1a81e499a9e4050eae.png)

训练和验证损失日志 – 作者提供

然后，我们可以在训练结束时绘制损失图：

![训练和验证损失图 - 作者提供](img/adf57ab632547b66c1d26f94fc55c20f.png)

训练和验证损失图 – 作者提供

看到训练和验证损失稳步下降是一个好迹象——它暗示增加 epoch 的数量以及可能增加学习率步长可能对我们很有帮助。另一方面，如果我们看到损失上下波动，在下降后上升，这是一个明确的信号，表明需要降低学习率步长。然而，有一个有趣的现象：在 epoch 0 到 epoch 50 之间，我们的损失发生了奇怪的变化。我们将回过头来找出原因。

为了精确地找到学习率的最佳点，像学习率退火或自适应学习率技术这样的方法可以非常实用。它们可以实时微调学习率，帮助我们保持整个训练过程中的最佳节奏。

### 3.2：早停技术

早停就像一个安全网——它观察模型在验证集上的表现，并在事情没有改善时停止训练。这是我们防止过拟合的防护措施，确保我们的模型足够通用，能够在之前未见过的数据上表现良好。

下面是如何实施：

1.  **验证集**：从你的训练数据中划分出一部分作为验证集。这是关键，因为它意味着我们的停止决策是基于新鲜、未见过的数据。

1.  **监控**：在每个训练 epoch 后关注模型在验证集上的表现。它是变得更好，还是已经达到平台期？

1.  **停止标准**：决定何时停止的规则。一个常见的是“验证损失在 50 个连续的 epoch 中没有改进。”

让我们来看看这个代码可能的样子：

```py
class Trainer:
    def train(self, X_train, y_train, X_val, y_val, epochs, learning_rate, 
              early_stopping=True, patience=10):
        best_loss = np.inf
        epochs_no_improve = 0

        for epoch in range(epochs):
           ...

            # Early stopping
            if early_stopping:
                if val_loss < best_loss:
                    best_loss = val_loss
                    best_weights = [layer['weights'] for layer in self.model.layers]
                    epochs_no_improve = 0
                else:
                    epochs_no_improve += 1

                if epochs_no_improve == patience:
                    print('Early stopping!')
                    # Restore the best weights
                    for i, layer in enumerate(self.model.layers):
                        layer['weights'] = best_weights[i]
                    break
```

在`train`方法中，我们引入了两个新选项：

+   `early_stopping`：这是一个是或否的标志，允许我们开启或关闭早停功能。

+   `patience`：这设置了我们在放弃训练之前愿意等待多少轮没有改进的验证损失。

我们首先将`best_loss`设置为无穷大。这作为我们训练过程中迄今为止看到的最低验证损失的基准。同时，`epochs_no_improve`记录了有多少个 epoch 没有在验证损失上有所改进。

当我们通过每个 epoch 循环使用训练数据来训练我们的模型时，我们会在每次遍历后寻找验证损失的变化（实际的训练步骤，如前向传播和反向传播，这里没有详细说明，但它们是过程中的关键部分）。

在每个 epoch 之后，我们检查当前 epoch 的验证损失（`val_loss`）是否低于`best_loss`，这意味着我们在取得进步。我们将`best_loss`更新为这个新的低值，并保存当前模型权重为`best_weights`。这样，我们总能保留模型在其最佳性能时的快照。然后，我们将`epochs_no_improve`计数重置为零，因为我们刚刚看到了改进。

如果`val_loss`没有下降，我们将`epochs_no_improve`增加一，表示又过去了一个 epoch 而没有改进。

如果我们的`epochs_no_improve`计数达到我们设定的`patience`限制，这是我们模型不太可能变得更好的信号，因此我们触发早期停止。我们通过消息让每个人都知道，并将模型的权重回滚到`best_weights`，这是我们一直在跟踪的黄金标准。然后，我们退出训练循环。

这种方法为我们提供了一个平衡的训练停止方式——不会太早，这样我们给模型一个公平的学习机会，但也不会太晚，否则我们只是在浪费时间或冒着过拟合的风险。

### 3.3：初始化方法

在设置神经网络时，如何启动权重可以改变网络学习的好坏和快慢。让我们来探讨几种不同的权重初始化方法——随机、零、Glorot（Xavier）和 He 初始化——以及每种方法的独特之处。

**随机初始化**走随机路线意味着通过从分布中抽取数字来设置初始权重，通常是均匀分布或正态分布。这种随机性有助于确保没有两个神经元以相同的方式开始，允许它们在网络训练过程中学习不同的事物。关键是选择一个恰到好处的方差——太多，你可能会使梯度爆炸；太少，它们可能会消失。

```py
weights = np.random.randn(layers[i], layers[i + 1])
```

这行代码从标准正态分布中抽取权重，为每个神经元沿着其学习路径前进奠定了基础。

**优点**：这是一个简单直接的方法，有助于防止神经元相互模仿。

**缺点**：方差设置错误可能会导致学习过程不稳定。

**零初始化**将所有权重设置为零是最简单不过的方法了。然而，这种方法有一个主要的缺点：它使得同一层的每个神经元实际上都是相同的。这种相同性可能会阻碍网络的学习，因为在训练过程中同一层的每个神经元都会以相同的方式更新。

```py
weights = np.zeros((layers[i], layers[i + 1]))
```

在这里，我们最终得到一个全为零的权重矩阵。它整洁有序，但也意味着网络中的每条路径最初都具有相同的权重，这对学习多样性来说并不好。

**优点**：非常容易实现。

**缺点**：它限制了学习过程，通常会导致网络性能不佳。

**Glorot 初始化**专门为具有 sigmoid 激活函数的网络设计，Glorot 初始化根据网络中的输入和输出单元数量设置权重。它旨在通过层维持激活和反向传播梯度的方差，防止梯度消失或爆炸问题。

Glorot 初始化中的权重可以通过均匀分布或正态分布来抽取。对于均匀分布，权重使用范围 [−*a*, *a*] 进行初始化，其中 *a* 是：

![Glorot 均匀分布 - 图片由作者提供](img/5a1a7566dab27fcda43f094d1b059452.png)

Glorot 均匀分布 – 图片由作者提供

```py
def glorot_uniform(self, fan_in, fan_out):
    limit = np.sqrt(6 / (fan_in + fan_out))
    return np.random.uniform(-limit, limit, (fan_in, fan_out))

weights = glorot_uniform(layers[i - 1], layers[i])
```

此公式确保权重均匀分布，准备好捕捉并维持良好的梯度流动。

对于正态分布：

![Glorot 正态分布 - 图片由作者提供](img/0510ad062e7366022c886e064b7207ed.png)

Glorot 正态分布 – 图片由作者提供

```py
def glorot_normal(self, fan_in, fan_out):
    stddev = np.sqrt(2\. / (fan_in + fan_out))
    return np.random.normal(0., stddev, size=(fan_in, fan_out))

weights = self.glorot_normal(layers[i - 1], layers[i])
```

这种调整使得权重分布恰到好处，适合依赖 sigmoid 激活的网络。

**优点**：在合理的范围内维持梯度方差，提高深度网络的稳定性。

**缺点**：由于信号传播特性的不同，可能不适合具有 ReLU（或其变体）激活功能的层。

**He 初始化**针对具有 ReLU 激活函数的层定制，考虑 ReLU 的非线性特性调整权重方差。这种策略有助于在网络中维持健康的梯度流动，特别是在深度网络中，ReLU 常被使用。

与 Glorot 初始化类似，权重可以从均匀分布或正态分布中抽取。

对于均匀分布，权重使用范围 [−*a*, *a*] 进行初始化，其中 *a* 的计算如下：

![](img/ee017629bd68eff9e262594deda9d71c.png)

因此，权重 *W* 从均匀分布中抽取，如下所示：

![](img/4c782d763417380ca220c28b36154fd5.png)

```py
def he_uniform(self, fan_in, fan_out):
    limit = np.sqrt(2 / fan_in)
    return np.random.uniform(-limit, limit, (fan_in, fan_out))

weights = self.he_uniform(layers[i - 1], layers[i])
```

当使用正态分布时，权重根据以下公式进行初始化：

![He 正态分布 - 图片由作者提供](img/8c756e451dca1b53ada73968fd842cea.png)

He 正态分布 – 图片由作者提供

其中 *W* 代表权重，N 表示正态分布，0 是分布的均值，2/n 是方差。_n_-in 是层的输入单元数量。

```py
def he_normal(self, fan_in, fan_out):
    stddev = np.sqrt(2\. / fan_in)
    return np.random.normal(0., stddev, size=(fan_in, fan_out))

weights = self.he_normal(layers[i - 1], layers[i])
```

在这两种情况下，初始化策略旨在考虑 ReLU 激活函数的特性，由于正输入的非负输出，ReLU 不会激活层中的所有神经元。这种对初始权重方差的调整有助于防止在深度网络中出现的梯度消失或爆炸，从而促进更稳定和高效的训练过程。

**优点**：通过保留具有 ReLU 激活的网络中的梯度幅度，促进深度学习模型的训练。

**缺点**：它专门针对 ReLU 进行优化，可能不如其他激活函数有效。

让我们看看在引入初始化后`NeuralNetwork`类看起来是什么样子：

```py
class NeuralNetwork:
    def __init__(self, 
                 layers,
                 init_method='glorot_uniform', # 'zeros', 'random', 'glorot_uniform', 'glorot_normal', 'he_uniform', 'he_normal'
                 loss_func='mse', 
                 ):
        ...

        self.init_method = init_method

        # Initialize layers
        for i in range(len(layers) - 1):
            if self.init_method == 'zeros':
                weights = np.zeros((layers[i], layers[i + 1]))
            elif self.init_method == 'random':
                weights = np.random.randn(layers[i], layers[i + 1])
            elif self.init_method == 'glorot_uniform':
                weights = self.glorot_uniform(layers[i], layers[i + 1])
            elif self.init_method == 'glorot_normal':
                weights = self.glorot_normal(layers[i], layers[i + 1])
            elif self.init_method == 'he_uniform':
                weights = self.he_uniform(layers[i], layers[i + 1])
            elif self.init_method == 'he_normal':
                weights = self.he_normal(layers[i], layers[i + 1])

            else:
                raise ValueError(f'Unknown initialization method {self.init_method}')

            self.layers.append({
                'weights': weights,
                'biases': np.zeros((1, layers[i + 1]))
            })

        ...

    ...

    def glorot_uniform(self, fan_in, fan_out):
        limit = np.sqrt(6 / (fan_in + fan_out))
        return np.random.uniform(-limit, limit, (fan_in, fan_out))

    def he_uniform(self, fan_in, fan_out):
        limit = np.sqrt(2 / fan_in)
        return np.random.uniform(-limit, limit, (fan_in, fan_out))

    def glorot_normal(self, fan_in, fan_out):
        stddev = np.sqrt(2\. / (fan_in + fan_out))
        return np.random.normal(0., stddev, size=(fan_in, fan_out))

    def he_normal(self, fan_in, fan_out):
        stddev = np.sqrt(2\. / fan_in)
        return np.random.normal(0., stddev, size=(fan_in, fan_out))

    ...
```

选择合适的权重初始化策略对于有效的神经网络训练至关重要。虽然随机和零初始化提供了基本方法，但它们并不总是能导致最佳的学习动态。相比之下，Glorot/Xavier 和 He 初始化提供了更复杂的解决方案，这些解决方案针对深度学习模型的具体需求，考虑到网络架构和使用的激活函数。这些策略有助于在过快和过慢学习之间平衡权衡，将训练过程引导向更可靠的收敛。

### 3.4: Dropout

Dropout 是一种正则化技术，旨在通过在训练阶段临时和随机地从网络中移除单元（神经元）及其连接来防止神经网络过拟合。这种方法由 Srivastava 等人于 2014 年的论文中提出，作为一种简单而有效的方法来训练鲁棒的神经网络。

![由 Srivastava, Nitish 等人绘制的图像 "Dropout:一种防止神经网络过拟合的简单方法"，JMLR 2014](img/4b5e246cc0633b0bb51aeffff4aba311.png)

[Srivastava 等人 "Dropout:一种防止神经网络过拟合的简单方法"，JMLR 2014](https://jmlr.org/papers/v15/srivastava14a.html)

由[Srivastava, Nitish 等人 "Dropout:一种防止神经网络过拟合的简单方法"，JMLR 2014](https://jmlr.org/papers/v15/srivastava14a.html)绘制的图像

在每次训练迭代中，每个神经元（包括输入单元但通常不包括输出单元）有概率 *p* 被临时“丢弃”，这意味着在这次正向和反向传播过程中它将被完全忽略。这个概率 *p*，通常被称为“丢弃率”，是一个可以调整以优化性能的超参数。例如，丢弃率为 0.5 意味着每个神经元在每次训练过程中有 50%的机会被省略在计算之外。

这种过程的效果是网络对任何单个神经元的特定权重变得不那么敏感。这是因为当进行预测时，它不能依赖于任何单个神经元的输出，从而鼓励网络在其神经元之间分散重要性。它有效地训练了一个具有共享权重的伪集成神经网络，其中每个训练迭代涉及网络的不同“精简”版本。在测试时间，不应用丢弃，而是通常将权重按丢弃率 *p* 缩放，以平衡训练期间活跃单元更多的事实。

**选择合适的丢弃率**丢弃率是一个需要针对每个神经网络架构和数据集进行调整的超参数。通常，根据原始丢弃率论文的建议，隐藏单元的起始点使用 0.5 的比率。

高 dropout 率（接近 1）意味着在训练过程中被丢弃的神经元更多。这可能导致欠拟合，因为网络可能无法充分学习数据，难以模拟训练数据的复杂性。

相反，低 dropout 率（接近 0）意味着被丢弃的神经元更少，这可能会减少 dropout 的正则化效果，并可能导致过拟合，即模型在训练数据上表现良好，但在未见过的数据上表现不佳。

**代码实现**让我们看看这在我们的代码中是如何表现的：

```py
class NeuralNetwork:
    def __init__(self, 
                 layers,
                 init_method='glorot_uniform', # 'zeros', 'random', 'glorot_uniform', 'glorot_normal', 'he_uniform', 'he_normal'
                 loss_func='mse', 
                 dropout_rate=0.5
                 ):
        ...

        self.dropout_rate = dropout_rate

        ...

    ...

    def forward(self, X, is_training=True):
        self.a = [X]
        for i, layer in enumerate(self.layers):
            z = np.dot(self.a[-1], layer['weights']) + layer['biases']
            a = self.sigmoid(z)
            if is_training and i < len(self.layers) - 1:  # apply dropout to all layers except the output layer
                dropout_mask = np.random.rand(*a.shape) > self.dropout_rate
                a *= dropout_mask
            self.a.append(a)
        return self.a[-1]

    ...
```

我们的神经网络类通过新的初始化参数和包含 dropout 正则化的前向传播方法进行了升级。

`dropout_rate`：这是一个设置，决定了在训练过程中神经元被临时从网络中移除的可能性，有助于避免过拟合。将此设置为 0.5，意味着任何给定神经元在训练轮次中被“丢弃”的概率为 50%。这种随机性有助于确保网络不会过度依赖任何单个神经元，从而促进更稳健的学习过程。

`is_training`布尔标志告诉网络它当前是否正在被训练。这很重要，因为 dropout 只应在训练期间发生，而不是在评估网络在新数据上的性能时。

当数据（表示为`X`）通过网络时，网络计算输入数据与层偏差的加权总和（`z`）。然后，它将这个总和通过 sigmoid 激活函数运行以获得激活（`a`），这些激活是传递到下一层的信号。

但在训练过程中我们继续到下一层之前，我们可能会应用 dropout：

+   如果`is_training`为真且我们不是在处理输出层，我们会为每个神经元投掷骰子以确定它是否会被丢弃。我们通过创建一个`dropout_mask`——一个形状与`a`相同的数组来实现这一点。这个掩码中的每个元素都是检查随机数是否超过`dropout_rate`的结果。

+   然后，我们使用这个掩码将`a`中的某些激活置零，从而有效地模拟从网络中临时移除神经元。

在应用 dropout（如果适用）之后，我们将得到的激活添加到`self.a`中，这是我们跟踪所有层激活的列表。这样，我们不仅盲目地将信号从一个层移动到下一个层；我们还应用了一种鼓励网络更稳健学习的技巧，使其不太可能过度依赖任何特定的神经元路径。

### 3.5：梯度裁剪

梯度剪枝是训练深度神经网络的关键技术，尤其是在处理梯度爆炸问题上。梯度爆炸发生在网络参数的损失函数的导数或梯度通过层指数增长时，导致训练过程中权重更新非常大。这可能导致学习过程变得不稳定，通常表现为权重或损失中的 NaN 值，这是由于数值溢出造成的，进而阻止模型收敛到解决方案。

梯度剪枝可以通过两种主要方式实现：按值和按范数，每种方式都有其缓解梯度爆炸问题的策略。

**按值剪枝** 此方法涉及设置一个预定义的阈值，如果梯度分量超过此阈值，则直接将其剪枝到指定的范围内。例如，如果阈值设置为 1，则大于 1 的每个梯度分量被设置为 1，小于 -1 的每个分量被设置为 -1。这确保所有梯度都保持在 [-1, 1] 的范围内，有效地防止任何梯度变得过大。

![图片](img/c7e5ede81b6df90b6c2c1280a70cbeda.png)

其中 *gi* 代表梯度向量的每个分量。

**按范数剪枝** 不同于逐个剪枝每个梯度分量，此方法当梯度的范数超过某个阈值时，会缩放整个梯度。这保留了梯度的方向，同时确保其幅度不超过指定的限制。这在保持所有参数更新相对方向上特别有用，这比按值剪枝可能更有利于学习过程。

![图片](img/90abad466fc19318b9b9a9d9103d8efa.png)

其中 *g* 是梯度向量，∥*g*∥ 是其范数。

**应用在训练中**

```py
class NeuralNetwork:
    def __init__(self, 
                 layers,
                 init_method='glorot_uniform', # 'zeros', 'random', 'glorot_uniform', 'glorot_normal', 'he_uniform', 'he_normal'
                 loss_func='mse', 
                 dropout_rate=0.5, 
                 clip_type='value',
                 grad_clip=5.0
                 ):
        ...

        self.clip_type = clip_type
        self.grad_clip = grad_clip

        ...

    ...

    def backward(self, X, y, learning_rate):
        m = X.shape[0]
        self.dz = [self.a[-1] - y]
        self.gradient_norms = []  # List to store the gradient norms

        for i in reversed(range(len(self.layers) - 1)):
            self.dz.append(np.dot(self.dz[-1], self.layers[i + 1]['weights'].T) * self.sigmoid_derivative(self.a[i + 1]))
            self.gradient_norms.append(np.linalg.norm(self.layers[i + 1]['weights']))  # Compute and store the gradient norm

        self.dz = self.dz[::-1]
        self.gradient_norms = self.gradient_norms[::-1]  # Reverse the list to match the order of the layers

        for i in range(len(self.layers)):
            grads_w = np.dot(self.a[i].T, self.dz[i]) / m
            grads_b = np.sum(self.dz[i], axis=0, keepdims=True) / m

            # gradient clipping
            if self.clip_type == 'value':
                grads_w = np.clip(grads_w, -self.grad_clip, self.grad_clip)
                grads_b = np.clip(grads_b, -self.grad_clip, self.grad_clip)
            elif self.clip_type == 'norm':
                grads_w = self.clip_by_norm(grads_w, self.grad_clip)
                grads_b = self.clip_by_norm(grads_b, self.grad_clip)

            self.layers[i]['weights'] -= learning_rate * grads_w
            self.layers[i]['biases'] -= learning_rate * grads_b

    def clip_by_norm(self, grads, clip_norm):
        l2_norm = np.linalg.norm(grads)
        if l2_norm > clip_norm:
            grads = grads / l2_norm * clip_norm
        return grads

    ...
```

在初始化过程中，我们现在有了要使用的梯度剪枝类型（`clip_type`）和梯度剪枝阈值（`grad_clip`）。

`clip_type` 可以是 `'value'`，用于按值剪枝梯度，或者 `'norm'`，用于按其 L2 范数剪枝梯度。`grad_clip` 指定剪枝的阈值或限制。

然后，在反向传播过程中，该函数通过反向传播计算网络中每一层的梯度。它计算每一层的权重（`grads_w`）和偏置（`grads_b`）的损失导数。

如果 `clip_type` 是 `'value'`，则使用 `np.clip` 将梯度剪枝到 `[-grad_clip, grad_clip]` 的范围内。这确保没有梯度分量超过这些界限。

如果 `clip_type` 是 `'norm'`，则当梯度的范数超过 `grad_clip` 时，会调用 `clip_by_norm` 方法来缩放梯度，保留其方向但限制其幅度。

剪枝后，梯度被用来更新每一层的权重和偏置，并按学习率进行缩放。

最后，我们创建了一个`clip_by_norm`方法，如果梯度的 L2 范数超过指定的`clip_norm`，它会缩放梯度。它计算梯度的 L2 范数，如果它大于`clip_norm`，则将梯度缩放到`clip_norm`，同时保留其方向。这是通过将梯度除以它们的 L2 范数并乘以`clip_norm`来实现的。

**梯度裁剪的好处**：通过防止对模型权重进行过大更新，梯度裁剪有助于实现更稳定和可靠的训练过程。它允许优化器在最小化损失函数时保持一致性的进步，即使在梯度计算可能因更新规模而导致不稳定的情况下。这使得它成为深度神经网络训练中的宝贵工具，尤其是在训练循环神经网络（RNNs）等任务中，梯度爆炸问题更为普遍。

梯度裁剪是一种简单而强大的技术，可以增强神经网络训练的稳定性和性能。通过确保梯度不会变得过大，它有助于避免训练不稳定的问题，如过拟合、欠拟合和收敛缓慢，使神经网络更容易有效地高效学习。

## 4: 确定最优层数

设计神经网络时，一个关键决策是确定合适的层数。这一方面显著影响网络从数据中学习的能力以及泛化到新、未见数据的能力。神经网络的深度——它有多少层——可以增强其学习能力，也可能导致过拟合或欠学习等挑战。

### 4.1: 层数深度与模型性能

在神经网络中添加更多层可以增强其学习能力，使其能够捕捉到数据中的更复杂模式和关系。这是因为额外的层可以创建更抽象的输入数据表示，从简单特征到更复杂的组合。

虽然更深的网络可以模拟复杂模式，但存在一个临界点，额外的深度可能导致过拟合。过拟合发生在模型学习训练数据过于良好，包括其噪声，导致它在新数据上的表现不佳。

最终目标是拥有一个模型，它不仅能够从训练数据中学习良好，而且能够将这种学习泛化到之前未见过的数据上。在层深度上找到合适的平衡至关重要；层数太少可能导致欠拟合，而层数太多可能导致过拟合。

### 4.2: 测试和选择适当深度的策略

**增量方法**：从一个简单的模型开始，然后逐渐添加层，直到你注意到验证性能有显著提升。这种方法有助于理解每一层对整体性能的贡献。

使用验证集（训练数据的一个子集，在训练期间未使用）上的模型性能作为基准，以决定添加更多层是否提高了模型泛化的能力。

**正则化技术**：在添加更多层时，采用正则化方法，如 dropout 或 L2 正则化。这些技术可以减轻过拟合的风险，从而公平地评估添加的层对模型学习能力的价值。

**观察训练动态**：在添加更多层时，监控训练和验证损失。这两个指标之间的差异——训练损失下降但验证损失不下降——可能表明过拟合，这表明当前的深度可能过大。

![训练和验证损失图 - 图片由作者提供](img/ec977a9fec9b4eb77c6c4bdab60f0b94.png)

训练和验证损失图 – 图片由作者提供

这两个图表示了机器学习模型训练过程中可能出现的两种不同情况。

在第一个图中，训练损失和验证损失都下降并收敛到相似值。这是一个理想的情况，表明模型学习得很好，并且泛化能力强。模型的性能在训练数据和未见验证数据上都在提高。这表明模型既没有欠拟合也没有过拟合数据。

在第二个图中，训练损失下降，但验证损失上升。这是过拟合的经典迹象。模型学习训练数据过于完美，包括其噪声和异常值，并且未能泛化到未见数据。因此，其验证数据上的性能随着时间的推移而变差。这表明模型的复杂性可能需要降低，或者可能需要应用其他防止过拟合的技术，例如正则化或 dropout。

**自动化架构搜索**：利用神经架构搜索（NAS）工具或像 Optuna 这样的超参数优化框架系统地探索不同的架构。这些工具可以通过评估众多配置并选择在验证指标上表现最佳的配置来自动化搜索最佳层数。

确定神经网络的最佳层数是一个微妙的过程，它需要在模型的复杂性和其学习与泛化能力之间取得平衡。通过采用系统性的层添加方法，使用交叉验证，以及整合正则化技术，你可以找到一个适合你特定问题的网络深度，从而优化模型在未见数据上的性能。

## 5：使用 Optuna 进行自动化微调

微调神经网络以实现最佳性能涉及对各种超参数的微妙平衡，由于搜索空间庞大，这常常感觉像是大海捞针。这正是自动化超参数优化工具如 Optuna 发挥作用的地方。

### 5.1：Optuna 简介

Optuna 是一个开源的优化框架，旨在自动化最佳超参数的选择。它简化了识别导致最有效神经网络模型的最佳参数组合的复杂任务。在这里，Optuna 使用复杂的算法更有效地探索超参数空间，减少所需的计算资源并缩短收敛时间。

### 5.2：将 Optuna 集成到神经网络优化中

Optuna 使用多种策略，如贝叶斯优化、树结构帕雷茨估计器，甚至进化算法，来智能地导航超参数空间。这种方法允许 Optuna 快速聚焦于最有希望的超参数，显著加快优化过程。

将 Optuna 集成到神经网络训练工作流程中涉及定义一个目标函数，Optuna 将试图最小化或最大化该函数。此函数通常包括模型训练和验证过程，目标是最小化验证损失或最大化验证准确率。

+   **定义搜索空间**：您指定每个超参数（例如，层数、学习率、dropout 率）的值范围，Optuna 将探索这些值。

+   **试验与评估**：Optuna 进行试验，每次选择一组新的超参数来训练模型。它评估模型在验证集上的性能，并使用这些信息来指导搜索。

### 5.3：实际应用

```py
import optuna

def objective(trial):
    # Define hyperparameters
    n_layers = trial.suggest_int('n_layers', 1, 10)
    hidden_sizes = [trial.suggest_int(f'hidden_size_{i}', 32, 128) for i in range(n_layers)]
    dropout_rate = trial.suggest_uniform('dropout_rate', 0.0, 0.5)  # single dropout rate for all layers
    learning_rate = trial.suggest_loguniform('learning_rate', 1e-3, 1e-1)
    init_method = trial.suggest_categorical('init_method', ['glorot_uniform', 'glorot_normal', 'he_uniform', 'he_normal', 'random'])
    clip_type = trial.suggest_categorical('clip_type', ['value', 'norm'])
    clip_value = trial.suggest_uniform('clip_value', 0.0, 1.0)
    epochs = 10000

    layers = [input_size] + hidden_sizes + [output_size]

    # Create and train the neural network
    nn = NeuralNetwork(layers=layers, loss_func=loss_func, dropout_rate=dropout_rate, init_method=init_method, clip_type=clip_type, grad_clip=clip_value)
    trainer = Trainer(nn, loss_func)
    trainer.train(X_train, y_train, X_test, y_test, epochs, learning_rate, early_stopping=False)

    # Evaluate the performance of the neural network
    predictions = np.argmax(nn.forward(X_test), axis=1)
    accuracy = np.mean(predictions == y_test_labels)

    return accuracy

# Create a study object and optimize the objective function
study = optuna.create_study(study_name='nn_study', direction='maximize')
study.optimize(objective, n_trials=100)

# Print the best hyperparameters
print(f"Best trial: {study.best_trial.params}")
print(f"Best value: {study.best_trial.value:.3f}")
```

Optuna 优化过程的核心是 `objective` 函数，它定义了试验的目标，并由 Optuna 对每个试验进行调用。

在这里，`n_layers` 是神经网络中的隐藏层数量，建议在 1 到 10 之间。改变层数允许探索浅层与深层网络架构。

`hidden_sizes` 存储每层的尺寸（神经元数量），建议在 32 到 128 之间，允许模型探索不同的容量。

`dropout_rate` 建议在 0.0（无 dropout）和 0.5 之间均匀选择，使正则化在试验中具有灵活性。

`learning_rate` 建议在 1e-3 和 1e-1 之间的对数尺度上，确保搜索空间跨度大，这在学习率优化中很常见，因为其敏感性。

`init_method` 用于神经网络权重，从一组常见策略中选择。此选择影响训练的起点，从而影响收敛行为。

`clip_type` 和 `clip_value` 定义了梯度裁剪策略和值，通过按值或范数裁剪来帮助防止梯度爆炸。

然后，使用定义的超参数创建并训练 `NeuralNetwork` 实例。请注意，已禁用早期停止，以便每个试验运行固定数量的周期，确保一致的比较。性能评估基于模型在测试集上的预测准确率。

一旦定义了目标函数和`NeuralNetwork`实例，我们就可以继续进行 Optuna 研究，其目标是创建以最大化目标函数（`'maximize'`），在这个上下文中是神经网络的准确度。

该研究多次调用`objective`函数（`n_trials=100`），每次都使用 Optuna 内部优化算法建议的不同一组超参数。Optuna 根据试验的历史记录智能调整其建议，以有效地探索超参数空间。

该过程产生了在所有试验中找到的最佳超参数集（`study.best_trial.params`）和达到的最高准确度（`study.best_trial.value`）。此输出提供了对针对当前任务的最佳神经网络配置的见解。

### 5.4: 利益和结果

通过集成 Optuna，开发者不仅可以自动化超参数调整过程，还可以更深入地了解不同参数如何影响他们的模型。这导致更稳健、更精确的神经网络，在手动实验所需时间的一小部分内就能优化。

Optuna 对微调的系统方法为神经网络开发带来了新的精度和效率水平，使开发者能够实现更高的性能标准并推动模型所能实现的功能的边界。

### 5.5: 局限性

虽然 Optuna 提供了强大的灵活的超参数优化方法，但在将其集成到机器学习工作流程中时，应承认一些局限性和考虑因素：

**计算资源**每个试验都涉及从头开始训练一个神经网络，这可能在计算上非常昂贵，尤其是在深度网络或大数据集的情况下。运行数百或数千次试验以彻底探索超参数空间可能需要大量的计算资源和时间。

**超参数搜索空间**Optuna 搜索的有效性在很大程度上取决于搜索空间的定义。如果超参数值的范围太广或与问题不正确对齐，Optuna 可能会花费时间探索次优区域。相反，搜索空间太窄可能会错过最佳配置。

随着超参数数量的增加，搜索空间呈指数增长，这种现象被称为“维度诅咒”。这可能会使 Optuna 在合理数量的试验中有效地导航空间并找到最佳超参数变得具有挑战性。

**评估指标**目标函数和评估指标的选择可以显著影响优化的结果。未能充分捕捉模型性能或任务目标的指标可能导致次优的超参数配置。

模型的性能评估可能会因随机初始化、数据洗牌或数据集中固有的噪声等因素而变化。这种可变性可能会将噪声引入优化过程，从而可能影响结果的可靠性。

**算法限制**Optuna 使用复杂的算法来导航搜索空间，但这些算法的效率和效果可能会因问题而异。在某些情况下，某些算法可能会收敛到局部最优或需要调整其设置以更好地适应超参数空间的特定特征。

## 6: 结论

随着我们深入探讨神经网络的微调，回顾我们所走过的道路是一个很好的时刻。我们始于神经网络如何工作的基础知识，并稳步进步到更复杂的技巧，这些技巧提升了它们的性能和效率。

### 6.1: 接下来是什么

尽管我们在优化神经网络方面已经覆盖了很多内容，但很明显我们只是触及了表面。神经网络优化的领域广阔且持续发展，充满了我们尚未探索的技术和策略。在未来的文章中，我们将深入挖掘，探索更复杂的神经网络架构和可以解锁更高性能和效率的先进技术。

我们计划深入研究一系列优化技术和概念，包括：

+   **批量归一化**：一种通过调整和缩放激活来归一化输入层的方法，有助于加速训练并提高稳定性。

+   **优化算法**：包括 SGD 和 Adam，为我们提供了在损失函数复杂景观中更有效地导航的工具，确保更高效的训练周期和更好的模型性能。

+   **迁移学习和微调**：利用预训练模型并将它们适应到新任务中，可以显著减少训练时间并提高在数据有限的任务上的模型准确性。

+   **神经架构搜索 (NAS)**：利用自动化来发现神经网络的最佳架构，可能揭示出对人类设计师来说不直观的高效模型。

这些主题只是冰山一角，每个都提供了独特的优势和挑战。随着我们继续前进，我们旨在解开这些技术，提供关于它们如何工作、何时使用它们以及它们对您的神经网络项目可能产生的影响的见解。

## 进一步资源

+   **《深度学习》由 Ian Goodfellow、Yoshua Bengio 和 Aaron Courville 编著**：这本全面性的文本深入概述了深度学习技术和原则，包括高级神经网络架构和优化方法。

+   **《神经网络与深度学习：教科书》由 Charu C. Aggarwal 著**：这本书详细探讨了神经网络，重点关注深度学习及其应用。它是理解神经网络设计和优化中复杂概念的绝佳资源。

* * *

你已经看到最后了。恭喜！希望你喜欢这篇文章，如果喜欢的话，请考虑点赞并关注我，因为我将定期发布类似的文章。我的目标是从头开始重新创建所有最受欢迎的算法，并使机器学习对每个人来说都触手可及。
