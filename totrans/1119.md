# 神经网络背后的数学

> 原文：[`towardsdatascience.com/the-math-behind-neural-networks-a34a51b93873`](https://towardsdatascience.com/the-math-behind-neural-networks-a34a51b93873)

![图像由 DALL-E 提供](img/b02601e825bfd09ec7815a73eb960f5e.png)

图像由 DALL-E 提供

神经网络是人工智能（AI）的核心，推动了从在照片中识别物体到翻译语言的各种应用。在这篇文章中，我们将深入了解神经网络是什么，它们是如何工作的，以及为什么它们在我们今天技术驱动的世界中如此重要。

* * *

**索引** **· 1: 理解基础知识** ∘ 1.1: 什么是神经网络？ ∘ 1.2: 神经网络的类型

**· 2: 神经网络架构** ∘ 2.1: 神经元的结构 ∘ 2.2: 层 ∘ 2.3: 层在学习中的作用

**· 3: 神经网络的数学** ∘ 3.1: 加权求和 ∘ 3.2: 激活函数 ∘ 3.3: 反向传播：神经网络学习的核心 ∘ 3.4: 步步示例 ∘ 3.5: 改进

**· 4: 实现神经网络** ∘ 4.1: 在 Python 中构建简单的神经网络 ∘ 4.2: 利用库实现神经网络（TensorFlow）

**· 5: 挑战** ∘ 5.1: 克服过拟合

**· 6: 结论**

* * *

## 1: 理解基础知识

### 1.1: 什么是神经网络？

神经网络是生物学和计算机科学的奇妙结合，受到我们大脑结构的启发，以处理复杂的计算任务。本质上，它们是设计用来发现模式和解释感官数据的算法，这使得它们能够执行大量任务，如识别面部、理解口语、做出预测和理解自然语言。

**生物启发**

![图像由 DALL-E 提供](img/17d176563d058c5a13d2e3766ebc984a.png)

图像由 DALL-E 提供

我们的大脑大约有 860 亿个神经元，它们在一个复杂的网络中相互连接。这些神经元通过称为突触的连接进行交流，信号可以变强或变弱，从而影响传递的信息。这是我们学习和记忆事物的基础。

人工神经网络借鉴了这本书的一页，使用数字神经元或节点，它们以层的形式连接。你有一个输入层来接收数据，隐藏层来处理这些数据，以及输出层来输出结果。随着网络接收更多数据，它会调整连接强度（或“权重”）来学习，有点像我们大脑的突触变强或变弱。

**从感知器到深度学习** 神经网络始于 1958 年的一种称为感知器的东西，归功于弗兰克·罗森布拉特。这是一个用于简单是与否类型任务的基本神经网络。从那里，我们构建了更复杂的网络，如多层感知器（MLPs），由于拥有一个或多个隐藏层，它们能够理解更复杂的数据关系。

然后出现了深度学习，它主要关注具有许多层的神经网络。这些深度神经网络能够从大量数据中学习，它们是许多我们所听到的 AI 突破背后的原因，从击败人类围棋选手到为自动驾驶汽车提供动力。

**通过模式理解** 神经网络最大的优势之一是它们能够学习数据中的模式，而无需直接为特定任务编程。这个过程称为“训练”，让神经网络能够捕捉到一般趋势，并根据它们所学的做出预测或决策。

由于这种能力，神经网络非常灵活，可以用于从图像识别到语言翻译，再到预测股市趋势的广泛应用。它们正在证明，曾经认为需要人类智能的任务现在可以通过人工智能来解决。

### 1.2：神经网络类型

在深入探讨它们的结构和数学之前，让我们看看我们今天可能会遇到的最流行的神经网络类型。这将让我们更好地了解它们的潜力和能力。我将在未来的文章中尝试涵盖所有这些，所以请确保订阅！

**前馈神经网络（FNN）** 从基础知识开始，前馈神经网络是最简单的一种类型。它就像数据的一条单行道 – 信息直接从输入端，穿过任何隐藏层，然后从另一侧输出。这些网络是进行简单预测和将事物分类的首选。

**卷积神经网络（CNN）** CNNs 是计算机视觉领域的重型武器。它们擅长捕捉图像中的空间模式，这得益于它们的专业层。这种能力使它们在识别图像、识别图像中的物体以及分类所见内容方面成为明星。这就是为什么你的手机能在照片中区分狗和猫的原因。

**循环神经网络（RNN）** RNNs 具有一定的记忆能力，这使得它们非常适合涉及数据序列的任何事物，如句子、DNA 序列、手写或股市趋势。它们将信息循环回绕，允许它们记住序列中的先前输入。这使得它们在预测句子中的下一个单词或理解口语语言等任务上表现出色。

**长短期记忆网络（LSTM）** LSTM 是一种特殊的循环神经网络（RNN），旨在记住更长时间段的事物。它们被设计用来解决 RNN 在长序列中遗忘信息的问题。如果你处理的是需要长时间保持信息的复杂任务，比如翻译段落或预测电视剧中的下一个情节，LSTM 是你的首选。

**生成对抗网络（GAN）** 想象两个 AI 在猫捉老鼠的游戏中：一个生成假数据（如图像），另一个试图捕捉什么是假的，什么是真的。这就是 GAN。这种设置允许 GAN 创建极其逼真的图像、音乐、文本等。它们是神经网络世界中的艺术家，从头开始生成新的、逼真的数据。

## 2：神经网络的架构

神经网络的核心是我们所说的神经元或节点，它们灵感来源于我们大脑中的神经细胞。这些人工神经元是处理接收、处理和传递信息重担的功臣。让我们深入了解这些神经元是如何构建的。

### **2.1：神经元的结构**

神经元的输入要么直接来自我们感兴趣的数据，要么来自其他神经元的输出。这些输入就像一个列表，列表上的每个项目代表数据的不同特征。

对于每个输入，神经元进行一些数学运算：它将输入乘以“权重”，然后加上“偏差”。将权重视为神经元决定输入重要性的方式，将偏差视为确保神经元输出恰到好处的调整。在网络训练过程中，它调整这些权重和偏差以更好地完成其工作。

接下来，神经元将所有这些加权的输入和偏差相加，并将总和通过一个称为激活函数的特殊函数。这一步是魔法发生的地方，允许神经元通过非线性方式弯曲和拉伸数据来处理复杂的模式。这个函数的流行选择包括 ReLU、Sigmoid 和 Tanh，每个都有其调整数据的方式。

### **2.2：层

![FNN 架构包含 3 层 - 作者图片](img/1778c4a02af8bed0c93b4bbf147fa320.png)

FNN 架构包含 3 层 – 作者图片

神经网络以层的形式结构化，有点像分层蛋糕，每一层由多个神经元组成。这些层堆叠的方式形成了网络的架构：

**输入层** 这是数据进入网络的地方。这里的每个神经元对应数据的一个特征。在上面的图像中，输入层是左侧的第一个层，包含两个节点。

**隐藏层** 这些是输入和输出之间的层，如上图所示。你可能只有一个或多个这些隐藏层，它们做的是计算和变换的苦力工作。你拥有的层（以及每层的神经元）越多，网络可以学习的模式就越复杂。但是，这也意味着需要更多的计算能力，以及网络过度拟合训练数据的更高风险，这是一个称为过拟合的问题。

**输出层** 这是网络的最终目的地，在这里它输出结果。根据任务的不同，例如如果它是分类数据，这个层可能为每个类别都有一个神经元，使用类似 softmax 函数为每个类别提供概率。在上面的图像中，最后一层只有一个节点，这表明它用于回归任务。

### **2.3: 层在学习中的作用**

隐藏层是网络的特性侦探。随着数据通过这些层，网络在识别和组合输入特征方面变得更好，将它们分层为对数据更复杂理解。

随着数据通过每一层，网络可以捕捉到更复杂的模式。早期层可能学习基本的东西，比如形状或纹理，而深层层则能够掌握更复杂的概念，比如在图片中识别物体或人脸。

## 3: 神经网络的数学

### 3.1: 加权求和

神经网络计算过程的第一步涉及将输入聚合到神经元中，每个输入乘以其相应的权重，然后加上一个偏置项。这个操作被称为加权求和或线性组合。从数学上讲，它表示为：

![神经网络加权求和公式 - 图片由作者提供](img/d4ade45477e43efcb9254334f04f9335.png)

神经网络加权求和公式 – 图片由作者提供

其中：

+   *z* 是加权求和，

+   *wi* 代表与第 *i* 个输入相关的权重，

+   *xi* 是神经元的第 *i* 个输入，

+   *b* 是偏置项，这是一个独特的参数，允许调整输出以及加权的总和。

加权求和在神经网络中至关重要，因为它构成了神经元在非线性变换之前的原始输入信号。它允许网络对输入执行线性变换，调整神经元输出中每个输入的重要性（权重）。

### 3.2: 激活函数

正如我们之前所说的，激活函数在确定神经网络输出方面起着关键作用。它们是确定神经元是否应该被激活的数学方程。激活函数为网络引入了非线性特性，使其能够学习复杂的数据模式并执行超出简单线性分类的任务，这对于深度学习模型至关重要。在这里，我们深入探讨了几种关键类型的激活函数及其重要性：

**Sigmoid 激活函数**

![Sigmoid 图 - 图片由作者提供](img/6dfca53d9976d2aeb24e5e84aaac1d93.png)

Sigmoid 图像 – 作者提供

这个函数将输入压缩到 0 和 1 之间的狭窄范围内。这就像将任何值，无论大小，转换成一个概率。

![Sigmoid 函数 - 作者提供](img/1d36b8885d8b65c2cf770c9b76093d88.png)

Sigmoid 函数 – 作者提供

你会在二分类网络的最后一层看到 Sigmoid 函数，在那里你需要在这两个选项之间做出选择 – 是或否，真或假，1 或 0。

**双曲正切函数 (tanh)**

![tanh 图像 - 作者提供](img/dd542c873c00a23438447cb730b1a2d5.png)

tanh 图像 – 作者提供

tanh 将输出范围拉伸到-1 和 1 之间。这使数据围绕 0 中心，使得后续层更容易从中学习。

![tanh 公式 - 作者提供](img/4052c48d1443616c22be6668f73cb6f1.png)

tanh 公式 – 作者提供

它通常出现在隐藏层中，通过平衡输入信号来帮助建模更复杂的数据关系。

**修正线性单元 (ReLU)**

![ReLU 图像 - 作者提供](img/8c4e01dd086627817eaf0cf52b54a03c.png)

ReLU 图像 – 作者提供

ReLU 就像一个守门人，它将正值保持不变，但阻止负值，将它们转换为零。这种简单性使其非常高效，并有助于克服训练深度神经网络时的一些棘手问题。

![ReLU 函数 - 作者提供](img/dfcbfd6d1277c5dc59eba1c7ea0aa35d.png)

ReLU 函数 – 作者提供

它的简单性和效率使 ReLU 变得非常流行，尤其是在卷积神经网络（CNNs）和深度学习模型中。

**漏式修正线性单元 (Leaky ReLU)**

![Leaky ReLU 图像 - 作者提供](img/eeef39d4f2098dfba1a56eb55b46e929.png)

Leaky ReLU 图像 – 作者提供

Leaky ReLU 允许当输入小于零时有一个微小的、非零的梯度，这使神经元即使在它们没有积极放电时也能保持活跃。

![Leaky ReLU - 作者提供](img/08efb7a7c8502eb8235347b5ac307a99.png)

Leaky ReLU – 作者提供

这是对 ReLU 的一种调整，用于网络可能遭受“死神经元”的情况，确保网络的各个部分在一段时间内保持活跃。

**指数线性单元 (ELU)**

![ELU 图像 - 作者提供](img/690c24063caa57449afdfedd4c5fac29.png)

ELU 图像 – 作者提供

ELU 通过使用参数 *α* 进行缩放，平滑了负输入的函数，允许有负输出，但曲线较为平缓。这可以帮助网络保持更接近零的平均激活，从而改善学习动态。

![ELU 函数 - 作者提供](img/653f8c34373c76a7471df35f4e93df7a.png)

ELU 函数 – 作者提供

在 ReLU 的尖锐阈值可能减慢学习速度的深层网络中很有用。

**Softmax 函数**

![Softmax 函数 - 作者提供](img/17303ba0a268b106c9d8328665d9717e.png)

Softmax 函数 – 作者提供

Softmax 函数通过指数化和归一化将神经元输出的原始分数（logits）转换为概率。它确保输出值之和为 1，使其可以直接解释为概率。

![Softmax 函数 - 作者图片](img/7af5b8c36b4e1922bd97f2de008ce21c.png)

Softmax 函数 - 作者图片

它是多类分类问题输出层的首选方法，其中每个神经元对应一个不同的类别，并且你想要选择最有可能的一个。

### 3.3: 反向传播：神经网络学习的核心

反向传播，简称“误差反向传播”，是一种高效计算网络中所有权重关于损失函数梯度的方法。它包括两个主要阶段：正向传递，其中输入数据通过网络生成输出；反向传递，其中输出与目标值进行比较，错误通过网络反向传播以更新权重。

反向传播的本质是微积分的链式法则，它通过乘以其后层的梯度来计算每个权重的损失函数梯度。这个过程揭示了每个权重对错误的贡献程度，为它的调整提供了清晰的路径。

反向传播的链式法则可以表示如下：

![反向传播中的链式法则 - 作者图片](img/3b9aa09ccc7ff5b65b7693306dcd4450.png)

反向传播中的链式法则 - 作者图片

其中：

+   **∂*a/*∂*L** 是关于激活的损失函数的梯度。

+   **∂*z/*∂*a** 是激活函数对加权输入 *z* 的梯度，

+   **∂*w/*∂*z*** 是权重 *w* 的加权输入的梯度，

+   ***z*** 代表输入的加权总和，*a* 是激活值。

**梯度下降：优化权重** 梯度下降是一种用于最小化神经网络中损失函数的优化算法。它通过迭代地将权重移动到损失值下降最快的方向上工作。每次迭代中权重调整的量由学习率决定，这是一个控制步骤大小的超参数。

从数学上讲，梯度下降中的权重更新规则可以表示为：

![梯度下降公式 - 作者图片](img/5cef4f837c84330f72c21b38305be1e7.png)

梯度下降公式 - 作者图片

其中：

+   **_w-_new** 和 **_w-_old** 分别代表权重的更新（新）值和当前（旧）值，

+   **η** 是学习率，这是一个控制沿负梯度方向步骤大小的超参数，

+   **∂*w/*∂*L** 是关于权重的损失函数的梯度。

实际上，反向传播和梯度下降是同时进行的。反向传播计算网络中每个权重的梯度（错误的方向和大小），梯度下降使用这些信息来更新权重以最小化损失。这个迭代过程会持续进行，直到模型收敛到一个损失最小化或满足某个标准的状态。

### 3.4: 逐步示例

让我们探讨一个涉及简单神经网络中反向传播和梯度下降的例子。这个神经网络将有一个单一的隐藏层。我们将通过一个数据点的单个训练迭代来了解这些过程如何更新网络的权重。

**网络结构：**

+   **输入**：_x_1​, _x_2​ (二维输入向量)

+   **隐藏层**：2 个神经元，激活函数 *f*(*z*)=ReLU(*z*)=max(0,*z*)

+   **输出层**：1 个神经元，激活函数 *g*(*z*)=*σ*(*z*)=1+*e*−_z_1​ (二分类的 sigmoid 函数)

+   **损失函数**：二元交叉熵损失。

**正向传播**给定输入 _x_1​, _x_2​, 权重 *w* 和偏置 *b*，正向传播计算网络的输出。对于具有隐藏层中使用 ReLU 激活函数和输出层中使用 sigmoid 激活函数的单隐藏层网络，其过程如下：

**1: 输入到隐藏层**让从输入到隐藏层的初始权重为 _w_11​, _w_12​, _w_21​, _w_22​，两个隐藏神经元的偏置分别为 _b_1​, _b_2​。

给定一个输入向量 [_x_1​, _x_2​]，隐藏层中每个神经元的加权求和为：

![隐藏层加权求和 - 作者图片](img/5e9d8fe18fb0b9f07c5b5f0ee573b9c5.png)

隐藏层加权求和 – 作者图片

应用 ReLU 激活函数：

![隐藏层 ReLU 激活 - 作者图片](img/fcb5c590e8570107ae436e9b26dfcaa8.png)

隐藏层 ReLU 激活 – 作者图片

**1.2: 隐藏层到输出层**：

假设从隐藏层到输出神经元的权重为 _w_31​, _w_32​，偏置为 _b_3​。

输出神经元处的加权求和为：

![输出层加权求和 - 作者图片](img/a4ede49d43d943368f7f6f5396904ac0.png)

输出层加权求和 – 作者图片

对输出应用 sigmoid 激活函数：

![输出层 sigmoid 激活 - 作者图片](img/5e9f3a7d12c5170ac380ad72281410aa.png)

输出层 sigmoid 激活 – 作者图片

损失计算（二元交叉熵）：

![交叉熵公式 - 作者图片](img/93ba806c8918218d6fa18ce7207517eb.png)

交叉熵公式 – 作者图片

**反向传播（反向传播）**：现在事情变得稍微复杂一些，因为我们需要计算正向传播中应用的公式的梯度。

**输出层梯度**让我们从输出层开始。损失函数对 _z_3​ 的导数为：

![输出层激活梯度 - 作者图片](img/049a6aa1ec51630be6a261fda433ae87.png)

输出层激活梯度 – 图片由作者提供

关于输出层权重和偏差的损失梯度：

![输出层梯度 - 图片由作者提供](img/d002f34e0fd3257ba50f425ab3c7c365.png)

输出层梯度 – 图片由作者提供

**隐藏层梯度**隐藏层激活的损失梯度（应用链式法则）：

![隐藏层激活梯度 - 图片由作者提供](img/11683fddd8a6d1af834e6c1da349bf1d.png)

隐藏层激活梯度 – 图片由作者提供

关于隐藏层权重和偏差的损失梯度：

![隐藏层梯度 - 图片由作者提供](img/4144c31a08c7c7ffd09570eaba98082e.png)

隐藏层梯度 – 图片由作者提供

然后重复这些步骤，直到满足某个标准，例如最大 epoch 数。

### 3.5: 改进

虽然梯度下降的基本思想很简单——朝着减少误差最大的方向迈出小步——但为了提高其效率和有效性，已经对这种方法进行了几个调整和改进。

**随机梯度下降（SGD）**随机梯度下降（SGD）采用了梯度下降的核心思想，但通过每次只使用一个训练示例来计算梯度和更新权重来改变方法。这种方法类似于基于快速、个体的观察做出决策，而不是等待收集每个人的意见。它可以使学习过程变得更快，因为模型更新更频繁，计算负担更小。

要了解更多关于 SGD 的信息，请参阅这篇文章：

> [**随机梯度下降：数学和 Python 代码**](https://towardsdatascience.com/stochastic-gradient-descent-math-and-python-code-35b5e66d6f79)

**Adam（自适应矩估计）** Adam，即自适应矩估计，就像是 SGD 年轻活力的明智顾问。它采用了基于数据梯度的调整权重的概念，但以更复杂、个性化的方式对模型中的每个参数进行调整。Adam 结合了来自其他两种梯度下降改进方法，AdaGrad 和 RMSProp 的思想，根据梯度的第一（均值）和第二（无中心方差）矩来调整网络中每个权重的学习率。

在这里了解更多关于 Adam 优化器的信息：

> [**Adam 优化器背后的数学**](https://towardsdatascience.com/the-math-behind-adam-optimizer-c41407efe59b)

## 4: 实现神经网络

### 4.1: 在 Python 中构建简单的神经网络

让我们最终从头开始重新构建一个神经网络。为了提高可读性，我将代码分为 4 个部分：NeuralNetwork 类、Trainer 类和实现。

你可以在本 Jupyter Notebook 中找到完整的代码。该笔记本包含一个微调奖励，可能会提高神经网络的性能：

> [**models-from-scratch-python/Neural Network/demo.ipynb at main ·…**](https://github.com/cristianleoo/models-from-scratch-python/blob/main/Neural%20Network/demo.ipynb)

**NeuralNetwork 类**让我们从 NN 类开始，它定义了我们的神经网络架构：

```py
import numpy as np

class NeuralNetwork:
    """
    A simple neural network with one hidden layer.

    Parameters:
    -----------
    input_size: int
        The number of input features
    hidden_size: int
        The number of neurons in the hidden layer
    output_size: int
        The number of neurons in the output layer
    loss_func: str
        The loss function to use. Options are 'mse' for mean squared error, 'log_loss' for logistic loss, and 'categorical_crossentropy' for categorical crossentropy.
    """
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

    def forward(self, X):
        """
        Perform forward propagation.

        Parameters:
        -----------
        X: numpy array
            The input data

        Returns:
        --------
        numpy array
            The predicted output
        """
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
        """
        Perform backpropagation.

        Parameters:
        -----------
        X: numpy array
            The input data
        y: numpy array
            The target output
        learning_rate: float
            The learning rate
        """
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
        """
        Sigmoid activation function.

        Parameters:
        -----------
        x: numpy array
            The input data

        Returns:
        --------
        numpy array
            The output of the sigmoid function
        """
        return 1 / (1 + np.exp(-x))

    def sigmoid_derivative(self, x):
        """
        Derivative of the sigmoid activation function.

        Parameters:
        -----------
        x: numpy array
            The input data

        Returns:
        --------
        numpy array
            The output of the derivative of the sigmoid function
        """
        return x * (1 - x)

    def softmax(self, x):
        """
        Softmax activation function.

        Parameters:
        -----------
        x: numpy array
            The input data

        Returns:
        --------
        numpy array
            The output of the softmax function
        """
        exps = np.exp(x - np.max(x, axis=1, keepdims=True))
        return exps/np.sum(exps, axis=1, keepdims=True)
```

*初始化*

```py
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
```

`__init__` 方法初始化 `NeuralNetwork` 类的新实例。它接受输入层的大小（`input_size`）、隐藏层（`hidden_size`）和输出层（`output_size`）作为参数，以及要使用的损失函数类型（`loss_func`），默认为均方误差（‘mse’）。

在此方法内部，网络的权重和偏置被初始化。`weights1` 连接输入层和隐藏层，`weights2` 连接隐藏层和输出层。偏置（`bias1` 和 `bias2`）初始化为零数组。这种初始化使用随机数作为权重以打破对称性，并使用零作为偏置的起点。

它还初始化两个列表，`train_loss` 和 `test_loss`，分别用于跟踪训练和测试阶段的损失。

*正向传播（`forward` 方法）*

```py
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
```

`forward` 方法接受输入数据 `X` 并将其传递到网络中。它计算加权总和（`z1`、`z2`）并应用激活函数（sigmoid 或 softmax，取决于损失函数）到这些总和以获得激活值（`a1`、`a2`）。

对于隐藏层，它始终使用 sigmoid 激活函数。对于输出层，如果损失函数是 ‘categorical_crossentropy’，则使用 softmax，否则使用 sigmoid。sigmoid 和 softmax 之间的选择取决于任务的性质（二分类/多分类分类）。

此方法返回网络的最终输出（`a2`），可用于进行预测。

*反向传播（`反向`方法）*

```py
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
```

`backward` 方法实现了反向传播算法，该算法用于根据预测输出和实际输出（`y`）之间的误差来更新网络中的权重和偏置。

它使用链式法则计算损失函数的权重和偏置的梯度（`dw2`、`db2`、`dw1`、`db1`）。梯度指示权重和偏置需要调整多少以最小化误差。

学习率（`learning_rate`）控制更新时步长的大小。然后，该方法通过减去学习率与各自梯度的乘积来更新权重和偏置。

根据选择的损失函数执行不同的梯度计算，展示了网络适应各种任务的灵活性。

_ 激活函数（`sigmoid`、`sigmoid_derivative`、`softmax` 方法）_

```py
def sigmoid(self, x):
    return 1 / (1 + np.exp(-x))

def sigmoid_derivative(self, x):
    return x * (1 - x)

def softmax(self, x):
    exps = np.exp(x - np.max(x, axis=1, keepdims=True))
    return exps/np.sum(exps, axis=1, keepdims=True)
```

`sigmoid`：此方法实现了 sigmoid 激活函数，它将输入值压缩到 0 和 1 之间。它对于二分类问题特别有用。

`sigmoid_derivative`：此方法计算 sigmoid 函数的导数，在反向传播期间用于计算梯度。

`softmax`: 在多分类问题中使用 softmax 函数。它通过取每个输出的指数并归一化这些值，使它们的总和为 1，将网络的分数转换为概率。

**Trainer Class**下面的代码介绍了一个`Trainer`类，该类旨在训练神经网络模型。它封装了进行训练所需的一切，包括执行训练周期（epochs）、计算损失以及根据损失通过反向传播调整模型的参数。

```py
class Trainer:
    """
    A class to train a neural network.

    Parameters:
    -----------
    model: NeuralNetwork
        The neural network model to train
    loss_func: str
        The loss function to use. Options are 'mse' for mean squared error, 'log_loss' for logistic loss, and 'categorical_crossentropy' for categorical crossentropy.
    """
    def __init__(self, model, loss_func='mse'):
        self.model = model
        self.loss_func = loss_func
        self.train_loss = []
        self.test_loss = []

    def calculate_loss(self, y_true, y_pred):
        """
        Calculate the loss.

        Parameters:
        -----------
        y_true: numpy array
            The true output
        y_pred: numpy array
            The predicted output

        Returns:
        --------
        float
            The loss
        """
        if self.loss_func == 'mse':
            return np.mean((y_pred - y_true)**2)
        elif self.loss_func == 'log_loss':
            return -np.mean(y_true*np.log(y_pred) + (1-y_true)*np.log(1-y_pred))
        elif self.loss_func == 'categorical_crossentropy':
            return -np.mean(y_true*np.log(y_pred))
        else:
            raise ValueError('Invalid loss function')

    def train(self, X_train, y_train, X_test, y_test, epochs, learning_rate):
        """
        Train the neural network.

        Parameters:
        -----------
        X_train: numpy array
            The training input data
        y_train: numpy array
            The training target output
        X_test: numpy array
            The test input data
        y_test: numpy array
            The test target output
        epochs: int
            The number of epochs to train the model
        learning_rate: float
            The learning rate
        """
        for _ in range(epochs):
            self.model.forward(X_train)
            self.model.backward(X_train, y_train, learning_rate)
            train_loss = self.calculate_loss(y_train, self.model.a2)
            self.train_loss.append(train_loss)

            self.model.forward(X_test)
            test_loss = self.calculate_loss(y_test, self.model.a2)
            self.test_loss.append(test_loss)
```

下面是对类及其方法的详细分解：

*Class Initialization (`__init__` method)*

```py
def __init__(self, model, loss_func='mse'):
    self.model = model
    self.loss_func = loss_func
    self.train_loss = []
    self.test_loss = []
```

构造函数接受一个神经网络模型（`model`）和一个损失函数（`loss_func`）作为输入。如果未指定，`loss_func`默认为均方误差（‘mse’）。

它初始化`train_loss`和`test_loss`列表，以在训练和测试阶段跟踪损失值，从而允许监控模型随时间的变化性能。

_Calculating Loss (`calculate_loss` method)_

```py
def calculate_loss(self, y_true, y_pred):
    if self.loss_func == 'mse':
        return np.mean((y_pred - y_true)**2)
    elif self.loss_func == 'log_loss':
        return -np.mean(y_true*np.log(y_pred) + (1-y_true)*np.log(1-y_pred))
    elif self.loss_func == 'categorical_crossentropy':
        return -np.mean(y_true*np.log(y_pred))
    else:
        raise ValueError('Invalid loss function')
```

此方法使用指定的损失函数计算预测输出（`y_pred`）和真实输出（`y_true`）之间的损失。这对于评估模型的性能以及执行反向传播至关重要。

该方法支持三种类型的损失函数：

+   *Mean Squared Error (‘mse’)*: 用于回归任务，计算预测值与真实值之间差异的平方的平均值。

+   _Logistic Loss (‘log*loss’)*: 适用于二元分类问题，使用对数似然方法计算损失。

+   _Categorical Crossentropy (‘categorical*crossentropy’):* 适用于多分类任务，衡量真实标签与预测之间的差异。

如果提供了无效的损失函数，它将引发`ValueError`。

*Training the Model (`train` method)*

```py
def train(self, X_train, y_train, X_test, y_test, epochs, learning_rate):
    for _ in range(epochs):
        self.model.forward(X_train)
        self.model.backward(X_train, y_train, learning_rate)
        train_loss = self.calculate_loss(y_train, self.model.a2)
        self.train_loss.append(train_loss)

        self.model.forward(X_test)
        test_loss = self.calculate_loss(y_test, self.model.a2)
        self.test_loss.append(test_loss)
```

`train`方法使用训练数据集（`X_train`, `y_train`）和测试数据集（`X_test`, `y_test`）在指定的 epoch 数内管理训练过程。它还接受一个`learning_rate`参数，该参数影响反向传播中参数更新的步长。

对于每个 epoch（训练周期），该方法执行以下步骤：

1.  *Forward Pass on Training Data*: 它使用模型的`forward`方法计算训练数据的预测输出。

1.  *Backward Pass (Parameter Update)*: 它使用训练数据和标签（`y_train`）以及`learning_rate`应用模型的`backward`方法，根据从损失计算出的梯度更新模型的权重和偏差。

1.  *Calculate Training Loss*: 使用`calculate_loss`方法根据训练标签和预测计算训练损失。然后将此损失追加到`train_loss`列表中，以便监控。

1.  *Forward Pass on Testing Data*: 类似地，该方法计算测试数据的预测，以评估模型在未见数据上的性能。

1.  *计算测试损失：*它使用测试标签和预测来计算测试损失，并将此损失追加到`test_loss`列表中。

**实现**在本节中，我将概述一个完整的过程，用于加载数据集，准备训练，并使用它来训练一个用于分类任务的神经网络。这个过程包括数据预处理、模型创建、训练和评估。

对于这个任务，我们将使用来自开源（BSD-3 许可证）sci-kit learn 库的`digits`数据集。[点击此处了解更多关于 Sci-Kit Learn 的信息](https://jmlr.csail.mit.edu/papers/v12/pedregosa11a.html)。

```py
# Load the digits dataset
digits = load_digits()

# Preprocess the dataset
scaler = MinMaxScaler()
X = scaler.fit_transform(digits.data)
y = digits.target

# One-hot encode the target output
encoder = OneHotEncoder(sparse=False)
y_onehot = encoder.fit_transform(y.reshape(-1, 1))

# Split the dataset into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X, y_onehot, test_size=0.2, random_state=42)

# Create an instance of the NeuralNetwork class
input_size = X.shape[1]
hidden_size = 64
output_size = len(np.unique(y))
loss_func = 'categorical_crossentropy'
epochs = 1000
learning_rate = 0.1

nn = NeuralNetwork(input_size, hidden_size, output_size, loss_func)

trainer = Trainer(nn, loss_func)
trainer.train(X_train, y_train, X_test, y_test, epochs, learning_rate)

# Convert y_test from one-hot encoding to labels
y_test_labels = np.argmax(y_test, axis=1)

# Evaluate the performance of the neural network
predictions = np.argmax(nn.forward(X_test), axis=1)
accuracy = np.mean(predictions == y_test_labels)
print(f"Accuracy: {accuracy:.2%}")
```

让我们逐一了解每个步骤：

*加载数据集*

```py
# Load the digits dataset
digits = load_digits()
```

![数字数据集前 10 个图像 - 图片由作者提供](img/6a0d388d03da58d098bf570a2c343ca4.png)

数字数据集前 10 个图像 – 图片由作者提供

这里使用的数据集是`digits`数据集，它通常用于涉及识别手写数字的分类任务。

*预处理数据集*

```py
# Preprocess the dataset
scaler = MinMaxScaler()
X = scaler.fit_transform(digits.data)
y = digits.target
```

使用`MinMaxScaler`将数据集的特征缩放到 0 到 1 的范围。这是一个常见的预处理步骤，确保所有输入特征具有相同的尺度，这有助于神经网络更有效地学习。

缩放后的特征存储在`X`中，目标标签（每个图像代表的数字）存储在`y`中。

*对目标输出进行独热编码*

```py
# One-hot encode the target output
encoder = OneHotEncoder(sparse=False)
y_onehot = encoder.fit_transform(y.reshape(-1, 1))
```

由于这是一个多类别的分类任务，因此使用`OneHotEncoder`对目标标签进行独热编码。独热编码将分类目标数据转换为神经网络更容易理解和处理的格式，特别是对于分类任务。

*分割数据集*

```py
# Split the dataset into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X, y_onehot, test_size=0.2, random_state=42)
```

使用`train_test_split`将数据集分割为训练集和测试集，其中 80%的数据用于训练，20%用于测试。这种分割允许在数据集的一个部分上训练模型，然后在一个单独的、未见过的部分上评估其性能，以检查其泛化能力。

*创建神经网络类的实例*

```py
# Create an instance of the NeuralNetwork class
input_size = X.shape[1]
hidden_size = 64
output_size = len(np.unique(y))
loss_func = 'categorical_crossentropy'
epochs = 1000
learning_rate = 0.1

nn = NeuralNetwork(input_size, hidden_size, output_size, loss_func)
```

创建一个神经网络实例，指定输入大小（特征数量）、隐藏大小（隐藏层中的神经元数量）、输出大小（唯一标签数量）以及要使用的损失函数。输入大小与特征数量匹配，输出大小与唯一目标类数量匹配，并选择一个隐藏层大小。

*训练神经网络*

```py
trainer = Trainer(nn, loss_func)
trainer.train(X_train, y_train, X_test, y_test, epochs, learning_rate)
```

使用神经网络和损失函数创建`Trainer`类的实例。然后使用训练和测试数据集，以及指定的 epoch 数和学习率调用`train`方法。这个过程迭代地调整神经网络的权重和偏差，以最小化损失函数，使用训练数据进行学习，使用测试数据进行验证。

*评估性能*

```py
# Convert y_test from one-hot encoding to labels
y_test_labels = np.argmax(y_test, axis=1)

# Evaluate the performance of the neural network
predictions = np.argmax(nn.forward(X_test), axis=1)
accuracy = np.mean(predictions == y_test_labels)
print(f"Accuracy: {accuracy:.2%}")
```

训练后，在测试集上评估模型的性能。由于目标被 one-hot 编码，使用 `np.argmax` 将 one-hot 编码的预测转换回标签形式。通过比较这些预测标签与实际标签（`y_test_labels`）来计算模型的准确率，并打印出来。

现在，这段代码缺少了一些我们讨论过的激活函数，例如 SGD 或 Adam 优化器，以及更多。我将这些留给你，让你通过添加自己的代码来完善这段代码，使其成为你自己的代码。这样，你才能真正掌握神经网络。

### 4.2：利用库实现神经网络（TensorFlow）

好吧，这已经很多了！幸运的是，我们不必每次与神经网络工作都要编写如此长的代码。我们可以利用 Tensorflow 和 PyTorch 等库，这些库将用最少的代码为我们创建深度学习模型。在这个例子中，我们将创建并解释一个 TensorFlow 版本的在数字数据集上训练神经网络的示例，类似于之前描述的过程。

如前所述，我们首先导入所需的库，然后导入数据集，并对其进行预处理，就像我们之前做的那样。

```py
import tensorflow as tf
from sklearn.datasets import load_digits
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import MinMaxScaler, OneHotEncoder

# Load the digits dataset
digits = load_digits()

# Scale the features to a range between 0 and 1
scaler = MinMaxScaler()
X_scaled = scaler.fit_transform(digits.data)

# One-hot encode the target labels
encoder = OneHotEncoder(sparse=False)
y_onehot = encoder.fit_transform(digits.target.reshape(-1, 1))

# Split the dataset into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y_onehot, test_size=0.2, random_state=42)
```

其次，让我们构建神经网络：

```py
# Define the model architecture
model = tf.keras.models.Sequential([
    tf.keras.layers.Dense(64, activation='relu', input_shape=(X_train.shape[1],)),
    tf.keras.layers.Dense(len(np.unique(digits.target)), activation='softmax')
])
```

这里创建了一个 `Sequential` 模型，表示层之间的线性堆叠。

第一层是一个包含 64 个单元（神经元）的密集连接层，并使用 ReLU 激活函数。它期望从形状 `(X_train.shape[1],)` 接收输入，这与数据集中的特征数量相匹配。

输出层有与唯一目标类别数量相等的单元，并使用 softmax 激活函数输出每个类别的概率。

```py
# Compile the model
model.compile(optimizer='adam',
              loss='categorical_crossentropy',
              metrics=['accuracy'])
```

模型使用 Adam 优化器和分类交叉熵作为损失函数进行编译，适用于多分类任务。准确率被指定为评估指标。

最后，让我们训练并评估我们的神经网络性能：

```py
# Train the model
history = model.fit(X_train, y_train, epochs=1000, validation_data=(X_test, y_test), verbose=2)

# Evaluate the model on the test set
test_loss, test_accuracy = model.evaluate(X_test, y_test, verbose=2)
print(f"Test accuracy: {test_accuracy:.2%}")
```

该模型使用 `fit` 方法进行训练，共 1000 个 epoch，并将测试集用作验证数据。`verbose=2` 表示每个 epoch 将打印一行日志。

最后，使用 `evaluate` 方法在测试集上评估模型的性能，并打印测试准确率。

## 5：挑战

### 5.1：克服过拟合

过拟合就像神经网络对训练数据变得过于着迷，捕捉到了所有微小的细节和噪声，到了它难以处理新、未见过的数据的地步。这就像为了考试而拼命地逐字逐句地背诵教科书，但随后却无法将所学应用到任何不同表述的问题上。这个问题可能会阻碍模型在实际场景中表现良好的能力，在这些场景中，能够推广或应用所学知识到新情境中是关键。幸运的是，有一些巧妙的技术可以帮助防止或减轻过拟合，使我们的模型更加灵活，为现实世界做好准备。让我们来看看其中的一些，但不用担心现在就要掌握所有这些，因为我将在另一篇文章中介绍反过拟合技术。

**Dropout**：这就像在训练过程中随机关闭网络中的一些神经元。它阻止了神经元之间过度依赖，迫使网络学习更鲁棒的特征，这些特征不仅仅依赖于特定的一组神经元来做出预测。

**提前停止**这涉及到在模型训练过程中观察模型在验证集（一组独立的数据）上的表现。如果模型在这个集上的表现开始变差，这是一个信号，表明它可能开始过拟合，这时应该停止训练。

**使用验证集**将你的数据分为三个集合——训练集、验证集和测试集——有助于监控过拟合。验证集用于调整模型和选择最佳版本，而测试集则为你提供了一个公正的评估，了解模型的表现如何。

**简化模型**有时，少即是多。如果一个模型过于复杂，它可能会开始从训练数据中捕捉噪声。通过选择一个更简单的模型或减少层数，我们可以降低过拟合的风险。

当你尝试神经网络时，你会看到微调和解决过拟合将在神经网络性能中扮演关键角色。确保你掌握反过拟合技术对于成为一名成功的数据科学家是必不可少的。鉴于其重要性，我将专门写一整篇文章来介绍这些技术，以确保你能够微调最佳的神经网络，并确保你的项目有最佳的性能。

## 6: 结论

深入神经网络的世界，让我们看到了这些模型在人工智能领域内所蕴含的惊人潜力。从基础开始，比如神经网络如何使用加权总和和激活函数来处理信息，我们已经看到了像反向传播和梯度下降这样的技术如何使它们能够从数据中学习。特别是在图像识别等领域，我们亲眼见证了神经网络如何解决复杂挑战并推动技术进步。

展望未来，很明显我们只是刚刚开始一段名为“深度学习”的漫长旅程。在接下来的文章中，我们将讨论更多高级的深度学习架构、微调方法以及更多内容！

## 参考文献

1.  Goodfellow, Ian, Yoshua Bengio, and Aaron Courville. "深度学习." 麻省理工学院出版社，2016\. 这本全面的教学书提供了对深度学习的广泛概述，涵盖了神经网络的数学基础和实践方面。

1.  LeCun, Yann, Yoshua Bengio, and Geoffrey Hinton. "深度学习." 自然 521, 第 7553 期 (2015): 436–444\. 这篇由该领域先驱撰写的里程碑式论文，总结了深度学习和神经网络的关键概念和成就。

* * *

您已经到达了文章的结尾。恭喜！希望您喜欢这篇文章，如果喜欢的话，请考虑点赞并关注我，因为我将定期发布类似的文章。我的目标是从头开始重新创建所有最流行的算法，并使机器学习对每个人来说都变得容易理解。
