# 量子生成对抗网络的基本介绍

> 原文：[`towardsdatascience.com/a-basic-introduction-to-quantum-gans-4dbdc27ccb54`](https://towardsdatascience.com/a-basic-introduction-to-quantum-gans-4dbdc27ccb54)

### 合成数据生成的混合量子-经典方法

随着量子硬件的发展，在专门的数据生成任务中可能存在量子优势，可能超过经典方法。量子生成对抗网络（QGANs）是合成数据生成中的一项有希望的进步，尤其是在表格数据方面。

## 量子电路：量子计算的通用语言

如我回忆起斯科特·阿隆森的评论，一旦你将物理因素从量子计算中去除，量子计算就会变得极其简单。我们使用量子电路，这些电路就像量子计算机的食谱或操作手册。它们逐步描述了在*量子比特*（经典比特的量子版本）上执行的操作，以执行量子计算。这些电路能够表示和操作经典神经网络可能难以处理的复杂概率分布。这可能导致对表格数据中复杂模式和相关性的更准确建模。一般来说，量子系统可以有效地表示和处理多维数据。对于具有大量特征的表格数据集，这可能导致更紧凑和鲁棒的模式。这些系统具有固有的随机性，这可能在生成多样化和真实的合成样本时有用，从而提高生成数据的整体质量和多样性。量子测量的概率性质可能在合成数据生成中提供额外的隐私保护级别，这对于敏感的表格数据至关重要。

量子电路固有的非线性变换可能有助于捕捉现实世界表格数据中存在的复杂非线性关系。一些量子算法在它们的经典等效算法上提供了二次加速。虽然还不确定，但能够更快地训练和生成大数据集的能力可能是重要的。此外，量子电路可能提供独特的处理表格数据中分类变量的方法，可能产生更自然或有效的编码。

![简单的单量子比特门电路。图片由作者提供](img/9829a2aa93086f2e42bc8f5adee494de.png)

简单的单量子比特门电路。图片由作者提供

虽然这些潜在的好处令人兴奋，但重要的是要记住，量子机器学习，包括 QGANs，仍处于早期阶段。当前的实现通常使用混合量子-经典技术，这些技术受限于当前量子技术的能力。

* * *

注意：不要被量子计算中使用的术语所压倒。这只是一个理解量子世界中存在一些不同于经典物理学的公理的问题。你可以在[Pennylane 网站](https://pennylane.ai/codebook/learning-paths/foundations-of-quantum-computing/)（这是我们将在示例中使用的库）上找到一些非常有趣的解释。如果你想要更详细的信息，关于这个主题的参考书籍之一是 Nielsen 和 Chuang 合著的*[量子计算与量子信息](https://profmcruz.wordpress.com/wp-content/uploads/2017/08/quantum-computation-and-quantum-information-nielsen-chuang.pdf)*。

## 量子生成器

现在，让我们将此信息整合到我们对表格量子生成器（TQG）的提案中。我们可以在解释基本量子概念之后，在具体实现之前介绍这个概念：

在我们的表格量子生成器（TQG）中，量子电路作为我们生成器的一个基本组成部分。但量子电路究竟是什么，为什么它们很重要？请稍等片刻：我刚刚提到了量子生成器，而 GANs 还包括判别器。

> 生成器的目的是产生新的、伪造的数据样本。量子系统的特殊特征，如纠缠和叠加，可以极大地帮助这项任务。与传统的生成器相比，量子生成器可能能够更快地扫描数据空间并捕捉到复杂的模式。判别器的任务是确定数据是真实的还是伪造的。这只是一个简单的二分类问题，传统的机器学习方法已经擅长解决这个问题。

现在我们可以继续介绍 TGAN。如前所述，量子电路是与量子计算机或量子模拟器通信的主要形式。量子电路以与 Python 等编程语言为经典计算机定义操作相同的方式定义量子计算机的操作。将量子电路视为量子计算的蓝图：我们的原料是量子比特，这是经典比特的量子等价物。我们食谱中的步骤代表量子门，这是在这些量子比特上执行的操作。

在我们的过程中结束时，我们进行测量以获得我们的结果，将量子信息转换为我们可以理解和应用的经典信息。

在我们的 TQG 实现中，我们使用[PennyLane](https://pennylane.ai/)，这是一个用于描述量子电路的软件框架。当我们运行我们的代码时，PennyLane 将电路描述转换为可以在量子模拟器上执行的操作。随着量子硬件的日益可用，相同的电路规范可以传达给真正的量子计算机。

这里是如何在 Python 代码中定义我们的量子电路的简化版本：

```py
## This code is inspired in an example from Pennylane library's page, 
## authored by James Ellis. You can find this example here: 
## https://pennylane.ai/qml/demos/tutorial_quantum_gans/

@qml.qnode(dev, diff_method="parameter-shift")
def quantum_circuit(noise, weights):
    weights = weights.reshape(q_depth, n_qubits)
    # Initialize qubits
    for i in range(n_qubits):
        qml.RY(noise[i], wires=i)

    # Apply quantum operations
    for i in range(q_depth):
        for y in range(n_qubits):
            qml.RY(weights[i][y], wires=y)
        for y in range(n_qubits - 1):
            qml.CZ(wires=[y, y + 1])

    # Measure the results
    return qml.probs(wires=list(range(n_qubits)))

def partial_measure(noise, weights):
    # Non-linear Transform
    probs = quantum_circuit(noise, weights)
    probsgiven0 = probs[: (2 ** (n_qubits - n_a_qubits))]
    probsgiven0 /= tf.reduce_sum(probs)

    # Post-Processing
    probsgiven = probsgiven0 / tf.reduce_max(probsgiven0)
    return probsgiven
```

这个量子电路函数定义了在我们量子比特上执行的操作。让我们将其分解：

1.  函数装饰器：

```py
@qml.qnode(dev, diff_method="parameter-shift")
```

这个装饰器将我们的 Python 函数转换为 PennyLane 中的量子节点（qnode）。它指定电路应在已选择的量子设备‘dev’上运行。`diff_method="parameter-shift"`表示用于计算电路梯度的方法，这对于训练是必要的。

1.  函数输入：

```py
def quantum_circuit(noise, weights):
```

在这个函数中，‘noise’：是一个用于初始化量子比特的 n 维值数组，而‘weights’是一个用于量子操作的二维参数数组。

1.  权重重塑

```py
weights = weights.reshape(q_depth, n_qubits)
```

重塑权重对于构建生成对抗网络（GAN）很重要。

1.  量子比特初始化：

```py
for i in range(n_qubits):
    qml.RY(noise[i], wires=i)
```

从数学上讲，RY 可以表示为单位矩阵：

![作者图片](img/645cdd7fd00b685a6b8a36775f7c623c.png)

作者图片

这个循环将 RY（围绕 Y 轴的旋转）门应用于每个量子比特。每个量子比特矩阵中的旋转角度由相应的‘noise’值指定。这初始化每个量子比特到特定的量子状态。

1.  量子操作：

```py
# Apply quantum operations
    for i in range(q_depth):
        for y in range(n_qubits):
            qml.RY(weights[i][y], wires=y)
        for y in range(n_qubits - 1):
            qml.CZ(wires=[y, y + 1])
```

这个嵌套循环结构将一系列量子操作执行‘q_depth’次。在每次迭代中，对每个量子比特应用 RY 旋转，角度由‘weights’指定。相邻量子比特之间应用 CZ（受控 Z）门。这创建了量子比特之间的纠缠，并允许产生复杂的量子状态。

1.  测量：

```py
return qml.probs(wires=list(range(n_qubits)))
```

最后，它返回测量每个可能状态的量子比特的概率。对于 n 个量子比特，这给出了 2^n 个概率值。

这个电路的结构创建了可以表示和生成数据中复杂模式的复杂量子状态。交替的 RY 和 CZ 门创建了一个单量子比特旋转和双量子比特纠缠之间的平衡，这对于量子电路的表达能力是决定性的。

1.  局部测量：

```py
def partial_measure(noise, weights):
```

这个函数对我们的量子电路执行局部测量并后处理结果。这个函数有两个输入：‘noise’和‘weights’。

— ‘noise’：与量子 _circuit 函数中使用的相同噪声输入。– ‘weights’：我们量子电路的可训练参数。

```py
probs = quantum_circuit(noise, weights)
```

这一部分执行一个非线性变换，调用我们的量子电路，并获取所有可能的量子比特状态的概率分布。

```py
probsgiven0 = probs[: (2 ** (n_qubits - n_a_qubits))]
```

这行将概率分布切片，只保留前 2^(n_qubits – n_a_qubits)个概率，相当于只测量(n_qubits – n_a_qubits)个量子比特，而留下 n_a_qubits 未测量。

```py
probsgiven0 /= tf.reduce_sum(probs)
probsgiven = probsgiven0 / tf.reduce_max(probsgiven0)
```

这第一行通过除以所有概率的总和来归一化概率，确保我们的局部测量结果仍然形成一个有效的概率分布。第二行将所有概率除以分布中的最大概率。这个操作将概率缩放到 0 到 1 之间，至少有一个概率等于 1。

最后，该函数返回经过后处理的局部测量结果。局部测量函数是关键的：

1.  将非线性引入我们的量子操作中，这对于我们模型的表达能力很重要。

1.  控制我们输出的维度，使其更容易与经典神经网络层接口。

1.  确保我们的输出得到适当的归一化和缩放，这有助于我们 GAN 训练过程的稳定性和有效性。

现在我们可以构建我们的生成器：

```py
# Quantum generator
class PatchQuantumGenerator(nn.Module):
    """Quantum generator class for the patch method"""

    def __init__(self, n_generators, output_dim, q_delta=1):
        super().__init__()

        self.q_params = nn.ParameterList(
            [nn.Parameter(q_delta * torch.rand(q_depth * n_qubits), requires_grad=True) for _ in range(n_generators)]
        )
        self.n_generators = n_generators
        self.output_dim = output_dim

    def forward(self, x):
        patch_size = 2 ** (n_qubits - n_a_qubits)
        total_patches = (self.output_dim + patch_size - 1) // patch_size  # Total number of patches needed
        fake = torch.Tensor(x.size(0), 0).to(device)

        for params in self.q_params:
            patches = torch.Tensor(0, patch_size).to(device)

            for elem in x:
                q_out = partial_measure(elem, params).float().unsqueeze(0)
                patches = torch.cat((patches, q_out))

            fake = torch.cat((fake, patches), 1)

        fake = fake[:, :self.output_dim]  # Ensure the output dimension matches exactly
        return fake
```

## 训练 GAN

一旦我们定义了我们的生成器，我们就可以以“经典”的方式训练 GAN。在下面的代码中，训练循环实现了 GANs 的特性——对抗过程。判别器在真实和伪造（生成）数据上训练。生成器被训练来欺骗判别器。这个过程在提高判别器和生成器之间交替进行。我们使用了典型的 GANs 的二进制交叉熵损失。生成器以随机噪声作为输入，然后由量子电路进行处理。

```py
# Generate the same number of samples than input data
input_dim = data.shape[1]

#Learning rates
lrG = 0.0001
lrD = 0.0001

num_iter = 300

discriminator = Discriminator(input_dim).to(device)
generator = PatchQuantumGenerator(n_generators, input_dim).to(device)

criterion = nn.BCELoss()
# Use optimizers like Adam or RMSProp with adaptive learning
# rates to ensure more stable training.
# To do: Implement learning rate scheduling to reduce the learning rate
#as training progresses, which helps in converging to better solutions.
optD = optim.Adam(discriminator.parameters(), lr=lrD)
optG = optim.Adam(generator.parameters(), lr=lrG)

real_labels = torch.full((batch_size,), 1.0, dtype=torch.float, device=device)
fake_labels = torch.full((batch_size,), 0.0, dtype=torch.float, device=device)

counter = 0

while True:
    for i, (data, _) in enumerate(dataloader):
        real_data = data.to(device)
        noise = torch.rand(batch_size, n_qubits, device=device) * math.pi / 2
        fake_data = generator(noise)

        discriminator.zero_grad()
        outD_real = discriminator(real_data).view(-1)
        outD_fake = discriminator(fake_data.detach()).view(-1)

        errD_real = criterion(outD_real, real_labels)
        errD_fake = criterion(outD_fake, fake_labels)
        errD_real.backward()
        errD_fake.backward()
        errD = (errD_real + errD_fake)/2
        optD.step()

        generator.zero_grad()
        outD_fake = discriminator(fake_data).view(-1)
        errG = criterion(outD_fake, real_labels)
        errG.backward()
        optG.step()

        counter += 1

        if counter % 20 == 0:
            print(f'Iteration: {counter}, Discriminator Loss: {errD:0.3f}, Generator Loss: {errG:0.3f}')

        if counter == num_iter:
            break

    if counter == num_iter:
        break
```

## 实验结果

我们将使用可从[Scikitlearn 库](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.make_circles.html)（作者：B. Thirion, G. Varoquaux, A. Gramfort, V. Michel, O. Grisel, G. Louppe, J. Nothman；许可证：BSD 3 条款）中找到的数据集‘make-circles’进行一个简单的实验。结果可以在以下图中查看。

![使用 QGAN 进行合成数据生成。图片由作者提供](img/ec5c4a7d8a56aa9ca2d6fac19e5caf63.png)

使用 QGAN 进行合成数据生成。图片由作者提供。

老实说，乍一看这两个图并不太相似。然而，当使用一些指标来比较合成数据与原始数据时，结果非常出色：

```py
"""Cluster Analysis Measure (Woo et al. 2009)
Large Uc values indicate disparities in the cluster
memberships, which in turn suggest differences in the
distributions of the original and masked data.
References:
Woo M.-J., Reiter J. P., Oganian A., Karr A. F. Global
Measures of Data Utility for Microdata Masked for Disclosure
Limitation. J. Priv Confidentiality. 2009;1(1):111–24."""
Cluster measure = -0.11

"""Propensity score method
Propensity score mean-squared error pMSE (Woo et al. 2009). If
a ratio score of 0 implies the two datasets are identical. A
score of 1 implies that are totally different.

References:
Woo M.-J., Reiter J. P., Oganian A., Karr A. F. Global
Measures of Data Utility for Microdata Masked for Disclosure
Limitation. J Priv Confidentiality. 2009;1(1):111–24."""
Propensity score mean-squared error pMSE = 0.0097

Synthetic data similarity = 99.03%
```

![使用相关性的双变量比较。图片由作者提供](img/b97a9cc93bcb94aa4f27ab4721603637.png)

使用相关性的双变量比较。图片由作者提供

## 结论

我写这篇文章并不是想宣称“这种方法优于现有技术”或类似的话。我的目标仅仅是展示量子计算在合成数据生成中的潜在用途。GANs 是充满可能性的迷人算法。合成数据生成无疑是当今的热门话题。你可以在这里找到我运行实验的笔记本[这里](https://github.com/Javihaus/Tabular-Quantum-GAN/blob/main/TQGAN_sample.ipynb)。也许我在实验中使用的“量子”生成器是我能使用的最简单的一个。为了获得更好的结果，我鼓励你尝试其他生成器配置（笔记本中提供了一些建议）。最后，我想指出，我没有详细讨论量子物理公理，这是量子计算的基础。我不是这个问题的专家，这也不是这篇文章的目的。
