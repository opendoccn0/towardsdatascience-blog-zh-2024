# KAN（Kolmogorov-Arnold Networks）背后的数学原理

> 原文：[`towardsdatascience.com/the-math-behind-kan-kolmogorov-arnold-networks-7c12a164ba95`](https://towardsdatascience.com/the-math-behind-kan-kolmogorov-arnold-networks-7c12a164ba95)

![由 DALL-E 生成的图像](img/56394af0404231977ffcb45ba0343615.png)

由 DALL-E 生成的图像

在今天的 AI 世界中，神经网络推动了无数的创新和进步。许多突破的核心是多层感知器（MLP），一种以其近似复杂函数的能力而闻名的神经网络类型。但随着我们推动 AI 所能实现边界的极限，我们必须问：我们能否比经典的 MLP 做得更好？

这是 Kolmogorov-Arnold 网络（KANs），一种受 Kolmogorov-Arnold 表示定理启发的神经网络新方法。与传统 MLP 不同，MLP 在每个神经元上使用固定的激活函数，而 KANs 在网络的边（权重）上使用可学习的激活函数。这种简单的转变在准确性、可解释性和效率方面开辟了新的可能性。

本文探讨了为什么 KAN（Kolmogorov-Arnold Networks）是神经网络设计中的革命性进步。我们将深入探讨其数学基础，突出与 MLP（多层感知器）的关键区别，并展示 KAN 如何超越传统方法。

## 1: MLP 的局限性

![输入层有 3 个节点，2 个隐藏层，每个隐藏层有 10 个节点，输出层有 1 个节点的 MLP - 作者图像](img/e80241ff0f77f01366a6ca79353eeb69.png)

输入层有 3 个节点，2 个隐藏层，每个隐藏层有 10 个节点，输出层有 1 个节点的 MLP - 作者图像

多层感知器（MLPs）是现代神经网络的核心组件。它们由相互连接的节点层组成，或称为“神经元”，通过学习数据来近似复杂、非线性的函数。每个神经元在其输入的加权和上使用固定的激活函数，通过多层的抽象将输入数据转换为所需的输出。MLPs 在各个领域推动了突破，从计算机视觉到语音识别。

然而，MLP 有一些显著的局限性：

1.  **节点上的固定激活函数**：MLP 中的每个节点都有一个预定的激活函数，例如 ReLU 或 Sigmoid。虽然这些固定函数在许多情况下都很有效，但它们限制了网络的灵活性和适应性。这可能会使 MLP 难以优化某些类型的函数或适应特定的数据特征。

1.  **可解释性问题**：MLP 经常受到“黑盒”的批评。随着它们的复杂化，理解它们的决策过程变得更加困难。固定的激活函数和复杂的权重矩阵模糊了网络的内部工作原理，使得在没有广泛分析的情况下难以解释和信任模型的预测。

这些缺点突出了对提供更大灵活性和可解释性的替代方案的需求，为像 Kolmogorov-Arnold 网络（KANs）这样的创新铺平了道路。

## 2: Kolmogorov-Arnold 网络（KANs）

![MLP 与 KAN 比较 - 由 Kan Github 仓库（许可）制作](img/d780127fafa28a73a3193537cb81d273.png)

MLP 与 KAN 比较 - 由[Kan Github 仓库](https://github.com/KindXiaoming/pykan/tree/master?tab=readme-ov-file)（[许可](https://creativecommons.org/licenses/by/4.0/)）制作

由数学家安德烈·柯尔莫哥洛夫和弗拉基米尔·阿诺德提出的 Kolmogorov-Arnold 表示定理表明，任何多元连续函数都可以表示为有限个单变量连续函数的有限组合以及加法运算。将这个定理想象成将一个复杂的食谱分解成任何人都可遵循的简单步骤。不是一次性处理整个食谱，而是分别处理每个步骤，使整个过程更容易管理。这个定理意味着复杂的高维函数可以被分解成更简单的单变量函数。

> 对于神经网络来说，这个洞见是革命性的，它表明可以设计一个网络来学习这些单变量函数及其组合，这可能会提高准确性和可解释性。

KANs 通过从根本上改变神经网络的结构，利用了 Kolmogorov-Arnold 定理的力量。与传统的 MLPs 不同，在 MLPs 中，每个节点应用固定的激活函数，而 KANs 在网络（权重）的边上放置可学习的激活函数。这一关键差异意味着，KANs 不是拥有一个静态的激活函数集，而是在训练过程中自适应地学习最佳函数。KAN 中的每条边代表一个参数化为样条的单变量函数，允许根据数据动态和细致地调整。

这种变化增强了网络的灵活性和捕捉数据中复杂模式的能力，为传统的 MLPs 提供了一种更可解释和强大的替代方案。通过关注边上的可学习激活函数，KANs 有效地利用 Kolmogorov-Arnold 定理来改变神经网络的设计，从而在各种 AI 任务中提高了性能。

## 3: 数学基础

Kolmogorov-Arnold 网络（KANs）的核心是一组方程，这些方程定义了这些网络如何处理和转换输入数据。KANs 的基础在于 Kolmogorov-Arnold 表示定理，它启发了网络的结构和学习过程。

假设你有一个输入向量 x=[x1,x2,…,xn]，它代表你想要处理的数据点。将这个输入向量想象成食谱的成分列表。

该定理表明，任何复杂的食谱（高维函数）都可以分解成更简单的步骤（一元函数）。对于 KAN，每个成分（输入值）通过网络边上的简单步骤（一元函数）进行变换。从数学上讲，这可以表示为：

![KAN 公式 - 作者图片](img/c6396d3b0e1c2bc21eec74fa97cc091e.png)

KAN 公式 – 作者图片

在这里，ϕ_q,p 是在训练期间学习到的一元函数。将 ϕ_q,p 视为每个成分的单独烹饪技巧，而 Φ_q 是将这些准备好的成分组合在一起的最终组装步骤。

KAN 的每一层应用这些烹饪技巧来进一步变换成分。对于第 l 层，变换由以下给出：

![Kan 层变换公式 - 作者图片](img/30fc4fe7d02cc78d599157b6f2ad1e48.png)

Kan 层变换公式 – 作者图片

在这里，x(l) 表示第 l 层的变换成分，而 ϕ_l,i,j 是在第 l 层和第 l+1 层之间边上的可学习的一元函数。可以将这视为在每一步对成分应用不同的烹饪技巧以获得中间菜肴。

KAN 的输出是这些层变换的组合。正如你会将中间菜肴组合成最终餐点一样，KAN 将变换组合以产生最终输出：

![KAN 输出公式 - 作者图片](img/b291668855f3af39f382282a66ffd2c6.png)

KAN 输出公式 – 作者图片

在这里，Φl 表示第 l 层的一元函数矩阵。KAN 的整体功能是这些层的组合，每一层进一步细化变换。

**MLP 结构**在传统的 MLP 中，每个节点对其输入应用固定的激活函数（如 ReLU 或 sigmoid）。想象一下，无论成分的性质如何，都使用相同的烹饪技巧。

MLP 使用线性变换后跟这些固定的非线性激活：

![MLP 公式 - 作者图片](img/c521563a521e25e256afed912cfbe8ca.png)

MLP 公式 – 作者图片

其中，W 代表权重矩阵，σ 代表固定的激活函数。

### 网格扩展技术

![左：网络中流动的激活符号。右：激活函数参数化为 B 样条，这允许在粗粒度和细粒度网格之间切换 - 想象是通过 "KAN：Kolmogorov-Arnold Networks" 提取的](img/6c27202cd5092c67fe7ce877be94e79a.png)

左：网络中流动的激活符号。右：激活函数参数化为 B 样条，这允许在粗粒度和细粒度网格之间切换 – 想象是通过 "[KAN：Kolmogorov-Arnold Networks](https://arxiv.org/abs/2404.19756)" ([许可](https://creativecommons.org/licenses/by/4.0/)) 提取的)

网格扩展是一种强大的技术，通过细化定义单变量函数的样条网格来提高 Kolmogorov-Arnold Networks (KANs)的准确性。这个过程允许网络在不要求完全重新训练的情况下学习数据中的越来越详细的模式。

这些 B 样条是一系列多项式函数，它们被拼接在一起形成一个平滑的曲线。它们在 KAN 中用于表示边上的单变量函数。样条定义在一系列称为网格点的区间上。网格点越多，样条可以捕捉到的细节越精细

![KAN 具有 2D 输入，1 个包含 5 个节点的隐藏层，以及 1 个输出层 - 由"KAN: Kolmogorov-Arnold Networks"提取的图像（许可）](img/1ecd555703a84a8c57ede9667981836d.png)

KAN 具有 2D 输入，1 个包含 5 个节点的隐藏层，以及 1 个输出层 – 由"[KAN: Kolmogorov-Arnold Networks](https://arxiv.org/abs/2404.19756)"提取的图像([许可](https://creativecommons.org/licenses/by/4.0/))

初始时，网络从粗网格开始，这意味着网格点之间的间隔较少。这使得网络能够在不陷入细节的情况下学习数据的基本结构。想象一下，在填充细节之前先勾勒一个粗糙的轮廓。

随着训练的进行，网格点的数量逐渐增加。这个过程被称为网格细化。通过添加更多的网格点，样条变得更加详细，可以捕捉到数据中的更精细模式。这类似于逐渐添加更多细节到你的初始草图，将其变成详细的绘画。

每次增加都会引入新的 B 样条基函数 B′_m。这些新基函数的系数 c’_m 被调整以确保新的、更精细的样条与原始的、较粗的样条紧密匹配。

为了实现这种匹配，使用最小二乘优化。这种方法调整系数 c’_m 来最小化原始样条和细化样条之间的差异。

![最小二乘优化公式 - 图片由作者提供](img/b8c56a8ccd529a88bb5b16e8f23d8a2a.png)

最小二乘优化公式 – 图片由作者提供

实质上，这个过程确保了细化后的样条继续准确地表示粗样条学习到的数据模式。

### 简化技术

为了提高 KANs 的可解释性，可以采用几种简化技术，使网络更容易理解和可视化。

**稀疏化和剪枝**这种技术涉及在损失函数中添加基于激活函数 L1 范数的惩罚。函数ϕ的 L1 范数定义为该函数在所有输入样本上的平均幅度：

![L1 范数公式 - 图片由作者提供](img/fdac48c3766c96b1d357b51cb7168480.png)

L1 范数公式 – 图片由作者提供

在这里，N_p 是输入样本的数量，而 ϕ(x_s) 表示函数 ϕ 对于输入样本 x_s 的值。

将稀疏化想象成整理房间。通过移除不必要的物品（或减少不太重要的函数的影响），您使空间（或网络）更有组织，更容易导航。

在应用 L1 正则化后，评估激活函数的 L1 范数。那些范数低于某个阈值的神经元和边被认为是无关紧要的，并被修剪掉。修剪的阈值是一个超参数，它决定了修剪的激进程度。

修剪就像修剪树一样。通过剪掉弱和不需要的分支，您使树能够将资源集中在更强、更重要的部分，从而得到更健康、更易于管理的结构。

**符号化**另一种方法是替换学习到的单变量函数为已知的符号形式，以使网络更具可解释性。

任务是识别可以近似学习到的函数的潜在符号形式（例如，sin、exp）。这一步骤涉及分析学习到的函数，并根据它们的形状和行为提出符号候选者。

一旦确定了符号候选者，使用网格搜索和线性回归来拟合参数，使得符号函数能够紧密地近似学习到的函数。

## 4: Python 中的 KAN 与 MLP 对比

为了展示 Kolmogorov-Arnold 网络（KANs）相较于传统多层感知器（MLPs）的能力，我们将拟合一个由函数生成的数据集到 KAN 模型和 MLP 模型（利用 PyTorch），以查看它们的性能表现。

我们将使用的函数与论文作者展示 KAN 与 MLP 能力对比时使用的相同（[原始论文示例](https://github.com/KindXiaoming/pykan/blob/master/tutorials/Example_1_function_fitting.ipynb)）。然而，代码将有所不同。您可以在本笔记本中找到今天我们将涵盖的所有代码：

> [**models-from-scratch-python/KAN – Kolmogorov-Arnold Networks/demo.ipynb at main ·…**](https://github.com/cristianleoo/models-from-scratch-python/blob/main/KAN%20-%20Kolmogorov-Arnold%20Networks/demo.ipynb)

让我们导入所需的库，并生成数据集

```py
import numpy as np
import torch
import torch.nn as nn
from torchsummary import summary
from kan import KAN, create_dataset
import matplotlib.pyplot as plt
```

在这里，我们使用：

+   `numpy`：用于数值运算。

+   `torch`：用于 PyTorch，它是构建和训练神经网络所用的。

+   `torch.nn`：用于 PyTorch 中的神经网络模块。

+   `torchsummary`：用于总结模型结构。

+   `kan`：包含 KAN 模型和数据集创建函数的自定义库。

+   `matplotlib.pyplot`：用于绘图和可视化。

```py
# Define the dataset generation function
f = lambda x: torch.exp(torch.sin(torch.pi * x[:, [0]]) + x[:, [1]] ** 2)
```

此函数包含正弦（`sin`）和指数（`exp`）成分。它接受一个二维输入 `x` 并使用以下公式计算输出：

![数据集生成函数 - 作者图片](img/2b877e2b59ca164e13471cf2bdb83351.png)

数据集生成函数 – 作者图片

现在我们将一个包含 100 个点、均匀分布在[-2, 2]之间的张量拟合到这个函数中，看看它看起来像什么：

![将 100 个点均匀分布在[-2, 2]之间拟合到数据集生成函数的图像 - 作者提供](../Images/b1802e50b1a08a2a2dc35709ab2cf50f.png)

将 100 个点均匀分布在[-2, 2]之间拟合到数据集生成函数的图像 - 作者提供

```py
# Create the dataset
dataset = create_dataset(f, n_var=2)
```

`create_dataset`根据函数`f`生成数据集。该数据集包括用于训练和测试神经网络的输入-输出对。

现在我们来构建一个 KAN 模型，并在数据集上对其进行训练。我们将从一个粗网格（5 个点）开始，并逐渐细化它（最多 100 个点）。这通过捕捉数据中的更细微细节来提高模型的准确性。

```py
grids = np.array([5, 10, 20, 50, 100])
train_losses_kan = []
test_losses_kan = []
steps = 50
k = 3

for i in range(grids.shape[0]):
    if i == 0:
        model = KAN(width=[2, 1, 1], grid=grids[i], k=k)
    else:
        model = KAN(width=[2, 1, 1], grid=grids[i], k=k).initialize_from_another_model(model, dataset['train_input'])
    results = model.train(dataset, opt="LBFGS", steps=steps, stop_grid_update_step=30)
    train_losses_kan += results['train_loss']
    test_losses_kan += results['test_loss']

    print(f"Train RMSE: {results['train_loss'][-1]:.8f} | Test RMSE: {results['test_loss'][-1]:.8f}")
```

在这个例子中，我们定义了一个名为`grids`的数组，其值为[5, 10, 20, 50, 100]。我们遍历这些网格来顺序拟合模型，这意味着每个新的模型都是使用前一个模型初始化的。

对于每个迭代，我们定义一个 k=3 的模型，其中 k 是 B 样条阶数。我们将训练步数（或 epoch）设置为 50。模型架构包括一个有 2 个节点的输入层，一个有 1 个节点的隐藏层，以及一个有 1 个节点的输出层。我们使用 LFGBS 优化器进行训练。

下面是训练过程中的训练和测试损失：

![KAN 训练和测试损失图 - 作者提供](img/c56ef5d8d3f5ad796b5e113008d37d69.png)

KAN 训练和测试损失图 - 作者提供

现在我们定义并训练一个传统的 MLP 进行比较。

```py
# Define the MLP
class MLP(nn.Module):
    def __init__(self):
        super(MLP, self).__init__()
        self.layers = nn.Sequential(
            nn.Linear(dataset['train_input'].shape[1], 64),
            nn.ReLU(),
            nn.Linear(64, 64),
            nn.ReLU(),
            nn.Linear(64, 1)
        )
    def forward(self, x):
        return self.layers(x)

# Instantiate the model
model = MLP()
summary(model, input_size=(dataset['train_input'].shape[1],))
```

MLP 有一个输入层，两个各有 64 个神经元的隐藏层，以及一个输出层。层间使用 ReLU 激活函数。

```py
criterion = nn.MSELoss()
optimizer = torch.optim.Adam(model.parameters(), lr=1e-2)
train_loss_mlp = []
test_loss_mlp = []

epochs = 250
for epoch in range(epochs):
    optimizer.zero_grad()
    output = model(dataset['train_input']).squeeze()
    loss = criterion(output, dataset['train_label'])
    loss.backward()
    optimizer.step()
    train_loss_mlp.append(loss.item()**0.5)

    # Test the model
    model.eval()
    with torch.no_grad():
        output = model(dataset['test_input']).squeeze()
        loss = criterion(output, dataset['test_label'])
        test_loss_mlp.append(loss.item()**0.5)

    print(f'Epoch {epoch+1}/{epochs}, Train Loss: {train_loss_mlp[-1]:.2f}, Test Loss: {test_loss_mlp[-1]:.2f}', end='r')
```

我们使用均方误差（MSE）损失和 Adam 优化器，训练模型 250 个 epoch，并记录训练和测试损失。

这是 MLP 中训练和测试 RMSE 的看起来：

![MLP 训练和测试损失图 - 作者提供](img/75cc2afb6927e01f4a436375f6a862dc.png)

MLP 训练和测试损失图 - 作者提供

让我们将损失图并排放置以进行比较：

![KAN 与 MLP 训练损失图（左）和测试损失图（右）- 作者提供](img/eaff1a1ce66daa2723596210f5ee443f.png)

KAN 与 MLP 训练损失图（左）和测试损失图（右）- 作者提供

图表显示，KAN 模型在训练 RMSE 方面优于 MLP 模型，表明其具有更好的函数拟合能力。同样，KAN 模型在测试集上的表现优于 MLP，展示了其优越的泛化能力。

这个例子说明了 KAN（可扩展自适应网络）如何比传统的 MLP（多层感知器）更准确地拟合复杂函数，这得益于它们灵活和自适应的结构。通过细化网格并在边缘使用可学习的单变量函数，KAN 能够捕捉到 MLP 可能遗漏的数据中的复杂模式，从而在函数拟合任务中提高性能。

这是否意味着我们应该永久性地转向 KAN 模型？不一定。

在这个例子中，KANs 表现出了很好的结果，但当我用真实数据测试它们在其他场景时，MLPs 通常表现更好。当你与 KAN 模型一起工作时，你会注意到它们对超参数优化的敏感性。此外，KANs 主要使用样条函数进行测试，这些函数对于像我们的例子这样的平滑变化数据效果很好，但在其他情况下可能表现不佳。

总而言之，KANs 确实很有趣，并且有很大的潜力，但它们需要更多的研究，特别是关于不同数据集和算法内部工作原理的研究，才能真正有效地工作。

## 5: KANs 的优势

### 准确性

Kolmogorov-Arnold Networks (KANs)的一个显著优势是，与传统的多层感知器（MLPs）相比，它们能够用更少的参数实现更高的准确性。这主要归因于边缘的可学习激活函数，它允许 KANs 更好地捕捉数据中的复杂模式和关系。

与在每个节点使用固定激活函数的 MLPs 不同，KANs 在边缘使用一元函数，这使得网络更加灵活，能够更好地调整其学习过程以适应数据。

由于 KANs 可以动态调整层之间的函数，它们可以用更少的参数实现相当甚至更好的准确性。这种效率对于数据或计算资源有限的任务特别有益。

### 可解释性

KANs 在可解释性方面相较于传统的 MLPs 有显著提升。这种增强的可解释性对于决策过程的理解与结果同样重要的应用场景至关重要。

KANs 可以通过稀疏化和剪枝等技术进行简化，这些技术移除了不必要的函数和参数。这些技术不仅提高了可解释性，而且通过关注最相关的组件，还增强了网络的性能。

对于某些函数，可以识别出激活函数的符号形式，这使得理解网络内部的数学变换更容易。

### 可扩展性

与 MLPs 相比，KANs 表现出更快的神经缩放定律，这意味着随着参数数量的增加，它们的改进速度更快。

由于 KANs 能够将复杂函数分解为更简单的一元函数，因此它们受益于更优越的缩放定律。这使得它们在模型复杂度增加时，比 MLPs 更有效地实现更低的错误率。

KANs 可以在训练过程中从较粗的网格开始，并扩展到更细的网格，这有助于在计算效率和准确性之间取得平衡。这种方法使得 KANs 比 MLPs 更优雅地扩展，MLPs 在增加模型大小时通常需要完全重新训练。

## 结论

Kolmogorov-Arnold Networks (KANs) 提供了一种突破性的替代方案，用于传统的多层感知器（MLPs），并提出了几个关键创新，以解决其前辈的局限性。通过在边缘使用可学习的激活函数，而不是在节点上使用固定的函数，KANs 引入了一个新的灵活性和适应性水平。这种结构变化导致：

+   **增强准确性**：KANs 以更少的参数实现了更高的准确性，使它们在广泛的任务中更加高效和有效。

+   **提高可解释性**：可视化并简化 KANs（Kolmogorov-Arnold Networks）有助于理解决策过程，这对于医疗保健、金融和自主系统中的关键应用至关重要。

+   **更好的可扩展性**：KANs 表现出更快的神经缩放定律，使它们能够比 MLPs（Multi-Layer Perceptrons）更优雅地处理不断增加的复杂性。

Kolmogorov-Arnold Networks 的引入标志着神经网络领域的一个令人兴奋的发展，为人工智能和机器学习开辟了新的可能性。

## 参考文献

+   刘子明等**."KAN: Kolmogorov-Arnold Networks"**. [`arxiv.org/abs/2404.19756`](https://arxiv.org/abs/2404.19756)
