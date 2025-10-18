# 强化学习：深度 Q 网络

> 原文：[`towardsdatascience.com/reinforcement-learning-from-scratch-deep-q-networks-0a8d33ce165b`](https://towardsdatascience.com/reinforcement-learning-from-scratch-deep-q-networks-0a8d33ce165b)

![由 DALL-E 生成的图像](img/763ceb1157ed691a60252d4350cb2e75.png)

由 DALL-E 生成的图像

在强化学习（RL）中，Q 学习是一个基础算法，它通过学习一个策略来帮助智能体通过学习最大化累积奖励来导航其环境。它是通过更新动作值函数来做到这一点的，该函数根据收到的奖励和未来的估计来估计在给定状态下采取特定动作的预期效用（这听起来不熟悉？别担心，我们稍后会一起回顾）。

然而，传统的 Q 学习有其挑战。当状态空间增长时，它难以扩展，在具有连续状态和动作空间的环境中效果也不佳。这就是深度 Q 网络（DQNs）发挥作用的地方。DQNs 使用神经网络来近似 Q 值，使智能体能够有效地处理更大和更复杂的环境。

在本文中，我们将深入了解深度 Q 网络。我们将探讨 DQNs 如何克服传统 Q 学习的局限性，并讨论构成 DQN 的关键组件。我们还将从零开始实现 DQN，并将其应用于更复杂的环境。到文章结束时，您将深入了解 DQNs 的工作原理以及如何使用它们来解决具有挑战性的 RL 问题。

* * *

### 目录

**1: 传统 Q 学习** ∘ 1.1: 状态和动作 ∘ 1.2: Q 值 ∘ 1.3: Q 表 ∘ 1.4: 学习过程

**2: 从 Q 学习到深度 Q 网络** ∘ 2.1: 传统 Q 学习的局限性 ∘ 2.2: 神经网络

**3: 深度 Q 网络的解剖结构** ∘ 3.1: DQN 的组成部分 ∘ 3.2: DQN 算法

**4: 从零开始实现深度 Q 网络** ∘ 4.1: 设置环境 ∘ 4.2: 构建深度神经网络 ∘ 4.3: 实现经验回放 ∘ 4.4: 实现目标网络 ∘ 4.5: 训练深度 Q 网络 ∘ 4.6: 调整模型 ∘ 4.7: 运行模型

**5: 结论** 参考文献

* * *

## 1: 传统 Q 学习

![由 DALL-E 生成的图像](img/05dd796ff7e83bfb2414d315f0dda5dc.png)

由 DALL-E 生成的图像

Q 学习指导智能体学习最佳动作，以在环境中最大化累积奖励。在深入了解深度 Q 网络之前，首先简要回顾其前辈 Q 学习的机制是很好的。

### **1.1: 状态和动作**

想象你是一个在迷宫中导航的机器人。你在迷宫中占据的每个位置都称为“状态”。你可以进行的每个可能的移动，如向左、向右、向上或向下移动，都称为“动作”。目标是确定在每个状态下采取哪个动作，以找到通过迷宫的最佳路径。

### **1.2：Q 值**

Q 学习的核心是 Q 值，表示为 𝑄(𝑠, 𝑎)。这个值代表在特定状态 s 采取特定动作 a 后，并随后遵循最佳可能路径（策略）的预期未来奖励。

将 Q 值视为指南书中对每个可能移动的长期收益进行评分的条目。例如，如果你在迷宫的特定位置，并考虑向左移动，Q 值会告诉你这个移动在预期未来奖励方面的好处。更高的 Q 值表示更好的移动。

### 1.3：Q 表

Q 学习使用 Q 表来跟踪这些 Q 值。Q 表本质上是一个大电子表格，其中每一行对应一个状态，每一列对应一个动作，每个单元格包含该状态-动作对的 Q 值。

想象 Q 表就像一个巨大的电子表格，其中每个单元格代表从迷宫中特定位置做出特定移动的潜在未来奖励。随着你对环境的了解越来越多，你将更新这个电子表格，以更好地估计这些奖励。

### 1.4：学习过程

Q 学习中的学习过程是迭代的。它从一个初始状态 *s* 开始。然后，决定一个动作 *a*。这个选择可以基于：

+   **探索**：尝试新动作以发现它们的效果。

+   **利用**：使用现有知识来选择具有最高已知 Q 值的动作。

执行所选动作，观察奖励 *r*，并移动到下一个状态 *s*′。使用 Q 学习公式更新状态-动作对的 Q 值 (*s*, *a*)：

![Q-值更新公式 - 图片由作者提供](img/9fb6685813881e1a38f070422abc977b.png)

Q-值更新公式 – 图片由作者提供

这里：

+   *α* 是学习率，它决定了新信息覆盖旧信息多少。

+   *γ* 是折扣因子，它更重视即时奖励而不是遥远的未来奖励。

+   max*a*′​*Q*(*s*′,*a*′) 表示在所有可能动作 *a*′ 中，下一个状态 *s*′ 的最高 Q 值。

想象你不断地更新你的指南。每次移动后，你会得到关于这次移动好坏的反馈（奖励）。然后，你调整指南中的评分（Q 值）以反映这些新信息，使你的未来决策更加明智。

重复此过程，直到 Q 值收敛，这意味着智能体已经学会了导航迷宫的最佳策略。随着时间的推移，通过反复探索迷宫并根据你的经验更新你的指南，你将发展出一种全面的策略，告诉你如何在任何给定位置做出最佳移动以最大化你的奖励。

想要深入了解 Q 学习，请查看这篇文章：

> [**强化学习 101：Q 学习**](https://towardsdatascience.com/reinforcement-learning-101-q-learning-27add4c8536d)

## 2: 从 Q 学习到深度 Q 网络

### 2.1: 传统 Q 学习的局限性

虽然 Q 学习是强化学习中的一个强大算法，但它有几个局限性，阻碍了它在更复杂环境中的有效性：

**可扩展性问题**：传统的 Q 学习维护一个 Q 表，其中每个状态-动作对都映射到一个 Q 值。随着状态空间的扩大，尤其是在高维或连续环境中，Q 表变得不切实际地大，导致内存效率低下和缓慢的学习过程。

**离散状态和动作空间**：Q 学习在状态和动作都是离散且有限的环境中表现良好。然而，许多现实世界的问题涉及连续的状态和动作空间，传统的 Q 学习在处理这些空间时效率不高，除非对这些空间进行离散化，这可能导致信息丢失和次优策略。

### 2.2: 神经网络

现在让我们介绍神经网络，它在深度网络中扮演着关键角色。受人类大脑结构和功能的启发，神经网络是强大的函数逼近器，能够从数据中学习复杂模式。它们由多层相互连接的节点（神经元）组成，这些节点处理输入数据并通过权重和偏差将其转换成输出。

在强化学习的背景下，神经网络可以用来近似 Q 函数，该函数将状态-动作对映射到 Q 值。这使得智能体能够在状态和动作之间更好地泛化，尤其是在大或连续空间中，维护 Q 表是不切实际的。

因此，深度 Q 网络（DQNs）结合了 Q 学习的原则和神经网络的函数逼近能力。通过这样做，它们解决了传统 Q 学习的关键局限性。

与在表中存储 Q 值不同，DQNs 使用神经网络来近似 Q 函数。这个网络以状态作为输入，并输出所有可能动作的 Q 值。通过用环境中的经验训练网络，智能体学会预测每个动作的预期奖励，从而有效地在大量状态和动作之间进行泛化。

想象你正在学习下棋。与其记住每一种可能的棋盘配置和每种情况下的最佳走法（这是不可能的），你学习的是一般策略和原则（比如控制棋盘中心和保护国王）。同样，DQN 通过神经网络学习一般模式和策略，使其能够在不必记住每种可能状态的情况下做出明智的决策。

神经网络的使用使得 DQNs 能够处理具有大或连续状态空间的环境。网络可以学习状态空间的表示，捕捉到关键特征，使智能体能够在不需要对空间进行离散化的情况下做出明智的决策。考虑尝试在一个大城市中导航。与其记住每条街道和建筑物的布局（这就像是一个巨大的 Q 表），你学会识别地标和主要道路，这有助于你找到方向。DQN 中的神经网络工作方式类似，学习识别状态空间的重要特征，帮助智能体在复杂环境中导航。

通过在广泛的经验上进行训练，模型学会从以往的经验中泛化。这意味着智能体可以将所学知识应用于新的、未见过的状态和动作，使其在不同情况下更具适应性和效率。

## 3: 深度 Q 网络的解剖结构

### 3.1: DQN 的组成部分

要理解深度 Q 网络（DQNs）的工作原理，必须分解其关键组成部分：

**3.1.1: 神经网络**

![前馈神经网络 – 图像由作者提供](img/f9cca3b317779b861b18210fdd77cfd3.png)

前馈神经网络 – 图像由作者提供

DQN 的核心是一个 ***神经网络***，它作为 Q 值的函数逼近器。其架构通常包括：

**输入层**：想象这就像是智能体的“眼睛”。它接收来自环境的状态表示，类似于你的眼睛吸收你周围的环境视觉信息。这是上图左侧的第一个层，有两个节点。

**隐藏层**：将这些层想象成智能体的“大脑”。它们通过多个阶段的思考处理眼睛接收到的信息，识别复杂特征和模式，就像你的大脑处理和理解世界的方式一样。这是上图中的中间层，有三个节点。

**输出层**：这就像是智能体的“决策”部分。它根据输入状态生成所有可能动作的 Q 值，类似于你的大脑根据你所见所思决定最佳行动的方式。每个输出对应于采取特定动作的预期奖励。这是上图右侧的最后一层，有一个节点。

上图表示一个简单的前馈神经网络，这是神经网络最基本的形式。虽然这种结构是基本的，但它还不是“深度”神经网络。要将它转换成深度神经网络，我们需要添加更多的隐藏层，增加网络的深度。此外，我们还可以尝试不同的架构和配置来开发更先进的模型。值得注意的是，每层的节点数量不是固定的；它取决于特定的训练数据集和任务。这种灵活性使我们能够根据特定的需求调整网络。

如果你对学习神经网络感兴趣，这里有一篇文章我强烈推荐你阅读：

> [**神经网络背后的数学**](https://towardsdatascience.com/the-math-behind-neural-networks-a34a51b93873)

**3.1.2: 经验回放**让我们转向列表中的下一个项目：**经验回放**。这是一种用于稳定和改进 DQN 学习过程的技巧。它包括：

**记忆缓冲区**将其想象成代理的“日记”。它存储代理随时间积累的经验（状态、动作、奖励、下一个状态、完成），就像你可能每天写下你所经历的事情一样。

**随机采样**在训练过程中，代理翻阅其日记的随机页面以从过去经验中学习。这打破了事件的序列，通过防止代理过度拟合到经验的顺序，帮助代理更稳健地学习。

**3.1.3: 目标网络**最后，**目标网络**是一个用于计算训练目标 Q 值的独立神经网络。它在架构上与主网络相同，但具有冻结的权重，这些权重会定期更新以匹配主网络的权重。将其视为代理的“稳定指南”。当主网络不断学习和更新时，目标网络为训练提供稳定的 Q 值。这就像拥有一本可靠且定期更新的手册，有助于保持学习的稳定性和一致性。

### 3.2: DQN 算法

在这些组件就位后，DQN 算法可以概述为几个关键步骤：

**3.2.1: 前向传递**首先，我们从前向传递开始，这对于预测 Q 值至关重要。这些 Q 值存储了在给定状态下采取某些动作的预期未来奖励。这个过程从状态输入开始。

**状态输入**代理从环境中观察当前状态 *s*。这个状态被表示为描述代理当前情况的特征向量。将状态视为代理周围世界的快照，类似于当你四处张望时，你的眼睛如何摄入视觉场景。这个快照包括代理做出决策所需的所有必要细节。

**Q 值预测**接下来，这个观察到的状态 *s* 被输入到神经网络中。神经网络通过多个层处理这个输入，并输出一组 Q 值 *Q*(*s*, *a*; *θ*)。每个 Q 值对应一个可能的动作 *a*，参数 *θ* 代表网络的权重和偏差。

![Q 值预测公式 - 作者图片](img/c4c8b5cda012b2eab5754f85a05a449d.png)

Q 值预测公式 – 作者图片

想象神经网络是代理大脑中一个复杂的决策机器。当它接收到快照（状态）时，它通过几个阶段（层）处理这些信息，以确定不同动作的潜在结果（Q 值）。这就像你的大脑根据你所看到的不同可能采取的行动进行思考。

**动作选择**代理随后根据贪婪动作选择策略选择具有最高 Q 值的动作 *a* 作为其下一步行动：

![动作选择公式 - 作者图片](img/5240b9476b1327a49f2774b059bb6cdf.png)

动作选择公式 - 作者图片

这就像在考虑了所有选项之后决定最佳行动。代理选择它认为将导致最高奖励的动作，就像你根据你所看到和理解的情况选择看似最有前途的路径一样。

**3.2.2：经验回放**接下来，我们转向经验回放，这有助于稳定并改进学习过程。

**存储经验**在代理采取动作 *a* 并收到奖励 *r* 以及新的状态 *s*′ 之后，它将这个经验作为元组(*s*, *a*, *r*, *s*′, done)存储在回放缓冲区中。变量 `done` 表示剧集是否结束。将回放缓冲区想象成代理写日记的地方，就像你在日记中记录一天中的显著事件一样。

**抽取迷你批次**在训练过程中，一个经验迷你批次

![深度 Q 网络中的 Mini-Batch - 作者图片](img/03d3f21219142420511a4f71ee794766.png)

深度 Q 网络中的 Mini-Batch – 作者图片

是从回放缓冲区中随机抽取的。这个批次用于通过计算目标 Q 值和最小化损失来更新网络。当代理训练时，它翻阅日记的随机页面来学习过去的经验。这种随机抽样有助于打破事件的序列，提供多样化的学习示例，就像回顾日记中的不同日子以获得更广阔的视角。

**3.2.3：反向传播**最后一步涉及反向传播，它通过更新网络来改进其预测。

**计算目标 Q 值**对于迷你批次的每个经验，代理计算目标 Q 值 _y_。如果下一个状态 *s*′ 是终端状态（即 `done` 为真），则目标 Q 值仅仅是奖励 *r*。否则，它是奖励加上由目标网络 _Q_target_ 预测的下一个状态 *s*′ 的折现最大 Q 值：

![](img/21aa92e79414f3a7db621656d31850c3.png)

在这里，*γ* 是折现因子（0 ≤ *γ* < 1）。这一步就像根据过去的经验进行前瞻性规划。如果经验结束了一个旅程（剧集），目标就是收到的奖励。如果它继续，目标包括预期的未来奖励，类似于你考虑即时的和未来的好处来规划你的行动。

**损失计算** 接下来，损失被计算为从主网络预测的 Q 值 *Q*(_s*i*​, _a*i*​; *θ*) 与目标 Q 值 *yi*​ 之间的均方误差：

![损失公式 - 作者图片](img/30a49517c13d23a7f58758566cb9f464.png)

损失公式 – 作者图片

计算损失就像评估你的预测与实际发生的情况有多大的偏差。这就像检查你的猜测与实际结果相比有多准确，并记录差异。

**反向传播和优化** 最后，执行反向传播以最小化这个损失。计算出的损失通过网络反向传播，使用诸如随机梯度下降（SGD）或 Adam 之类的优化算法来更新权重。这个过程调整网络参数 *θ* 以最小化损失：

![反向传播公式 - 作者图片](img/05fa8be1c7e8c394f284c58ab4ac0531.png)

反向传播公式 – 作者图片

在这里，*α* 代表学习率，而 ∇*θ* Loss 表示损失对网络参数的梯度。反向传播就像是从错误中学习。当你意识到你的预测（损失）有多不准确时，你会调整你的策略（网络权重）以改善你未来的决策。这就像根据反馈微调你的方法，以便下次获得更好的结果。

使用这种架构，智能体迭代地改进其策略。它学会采取能够最大化累积奖励的行动。神经网络、经验回放和目标网络的组合使得 DQNs 能够有效地在复杂、高维环境中学习。这个过程会持续到智能体在其环境中变得熟练为止。

## 4: 从零开始实现深度 Q 网络

在本节中，我们将从头开始实现一个深度 Q 网络（DQN）。到本节结束时，你将清楚地了解如何在 Python 中构建和训练一个 DQN。

我们将使用 OpenAI Gym 的 Lunar Lander 环境。在这个环境中，目标是控制月球着陆器并成功将其降落在指定的着陆台上。着陆器必须通过使用推进器来控制其运动和方向在环境中导航。该环境对商业使用免费。你可以在[OpenAI Gym GitHub 页面](https://github.com/openai/gym/blob/master/LICENSE.md)上找到有关许可证和使用权的更多详细信息。

你可以在这里找到我们今天将涵盖的所有代码：

> [**Reinforcement-Learning/3\. Deep Q-Network/main.py at main · cristianleoo/Reinforcement-Learning**](https://github.com/cristianleoo/Reinforcement-Learning/blob/main/3.%20Deep%20Q-Network/main.py)

### 4.1: 设置环境

我们将使用 OpenAI Gym 的 LunarLander 环境，它为我们的智能体提供了一个具有挑战性和趣味性的问题来解决。

```py
import os
import pickle
import gym
import torch
import torch.nn as nn
import torch.optim as optim
from collections import deque
import random
import optuna
```

在这里，我们导入了必要的库。`gym` 用于环境，`torch` 用于构建和训练我们的神经网络，而 `collections`、`random` 和 `optuna` 帮助进行经验回放和超参数优化。

```py
env = gym.make('LunarLander-v2', render_mode="rgb_array")
state_dim = env.observation_space.shape[0]
action_dim = env.action_space.n
```

我们初始化 LunarLander 环境，并检索状态和动作空间的维度。`state_dim` 表示状态中的特征数量，而 `action_dim` 表示可能动作的数量。

### 4.2：构建深度神经网络

对于我们的深度神经网络，我们将创建一个名为 `DQN` 的类。这个类定义了一个具有三个全连接层的神经网络。输入层接收状态表示，隐藏层通过线性转换和 ReLU 激活函数处理这些信息，输出层为每个可能动作生成 Q 值。

首先，看一下代码，然后我们来分析一下：

```py
class DQN(nn.Module):
    def __init__(self, state_dim, action_dim):
        super(DQN, self).__init__()
        self.fc1 = nn.Linear(state_dim, 128)
        self.fc2 = nn.Linear(128, 128)
        self.fc3 = nn.Linear(128, action_dim)

    def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = torch.relu(self.fc2(x))
        return self.fc3(x)
```

**4.2.1: 类初始化**

```py
class DQN(nn.Module):
    def __init__(self, state_dim, action_dim):
        super(DQN, self).__init__()
        self.fc1 = nn.Linear(state_dim, 128)
        self.fc2 = nn.Linear(128, 128)
        self.fc3 = nn.Linear(128, action_dim)
```

我们定义了一个名为 `DQN` 的类，它继承自 `nn.Module`，这是 PyTorch 中所有神经网络模块的基类。这使我们能够利用 PyTorch 内置的函数和特性来构建神经网络。

`__init__` 方法是一个特殊方法，用于初始化对象的属性。在我们的例子中，它设置了神经网络的层。全连接层：

我们定义了三个全连接（线性）层：

+   `self.fc1 = nn.Linear(state_dim, 128)`: 第一层接收输入状态维度（状态中的特征数量）并将其映射到 128 个神经元。

+   `self.fc2 = nn.Linear(128, 128)`: 第二层接收第一层的 128 个神经元，并将它们映射到另一个 128 个神经元。

+   `self.fc3 = nn.Linear(128, action_dim)`: 第三层从第二层接收 128 个神经元，并将它们映射到动作维度（可能动作的数量）。

每个 `nn.Linear` 层对输入数据进行线性转换：

![线性转换 – 图像由作者提供](img/8c537b9a9694cac243693395b24cae9f.png)

线性转换 – 图像由作者提供

其中 *x* 是输入，*W* 是权重矩阵，*b* 是偏置向量。

**4.2.2：前向方法**`forward` 方法定义了数据在网络中的流动方式。当你通过网络传递数据时，该方法会自动调用。

```py
def forward(self, x):
    x = torch.relu(self.fc1(x))
    x = torch.relu(self.fc2(x))
    return self.fc3(x)
```

在第一层，输入数据 `x` 通过第一个全连接层 (`self.fc1`)。然后使用 ReLU（修正线性单元）激活函数进行转换：

```py
x = torch.relu(self.fc1(x))
```

ReLU 激活函数定义为：

![ReLU 激活公式 – 图像由作者提供](img/52ce01f1f8df33d794521d4d8e8f2037.png)

ReLU 激活公式 – 图像由作者提供

它将非线性引入模型中，使网络能够学习更复杂的函数。

在第二层，第一层的输出通过第二个全连接层 (`self.fc2`)，并再次使用 ReLU 激活函数进行转换：

```py
x = torch.relu(self.fc2(x))
```

最后，在输出层，第二层的输出通过第三个全连接层（`self.fc3`）传递，没有激活函数：

```py
return self.fc3(x)
```

此层为每个动作生成最终的 Q 值。每个值代表在给定状态下采取该动作的预期未来奖励。

### 4.3: 实现经验重放

`ReplayBuffer` 类提供了一个存储和采样经验机制，这对于稳定和提高 DQN 中的学习过程至关重要。因此，它使智能体能够从多样化的过去经验中学习，增强其在复杂环境中泛化和表现的能力。

```py
class ReplayBuffer:
    def __init__(self, capacity):
        self.buffer = deque(maxlen=capacity)

    def push(self, state, action, reward, next_state, done):
        self.buffer.append((state, action, reward, next_state, done))

    def sample(self, batch_size):
        state, action, reward, next_state, done = zip(*random.sample(self.buffer, batch_size))
        return state, action, reward, next_state, done

    def __len__(self):
        return len(self.buffer)
```

**4.3.1: 类初始化**

```py
class ReplayBuffer:
    def __init__(self, capacity):
        self.buffer = deque(maxlen=capacity)
```

`__init__` 方法初始化一个具有固定容量的 deque（双端队列）。双端队列允许您从两端高效地添加和弹出项目。它特别适用于实现需要从两端快速添加和弹出项目的队列和栈。

`self.buffer = deque(maxlen=capacity)` 实际上创建了一个可以存储最多 `capacity` 次经验的 deque。当缓冲区满时，添加新的经验将自动移除最旧的记录。

**4.3.2: 推送方法**

```py
def push(self, state, action, reward, next_state, done):
    self.buffer.append((state, action, reward, next_state, done))
```

`push` 方法将新的经验添加到缓冲区。每个经验都是一个包含 `state`（状态）、`action`（动作）、`reward`（奖励）、`next_state`（下一个状态）和 `done`（完成）的元组：

+   `state`: 当前状态。

+   `action`: 智能体采取的动作。

+   `reward`: 执行动作后收到的奖励。

+   `next_state`: 智能体执行动作后过渡到的状态。

+   `done`: 一个布尔值，指示剧集是否结束。

**4.3.3: 样本方法**

```py
def sample(self, batch_size):
    state, action, reward, next_state, done = zip(*random.sample(self.buffer, batch_size))
    return state, action, reward, next_state, done
```

`sample` 方法从缓冲区中检索一个随机批次的经验。

`random.sample(self.buffer, batch_size)` 从缓冲区中随机选择 `batch_size` 次经验。

`zip(*random.sample(self.buffer, batch_size))` 将经验列表解包成单独的元组，用于 `state`（状态）、`action`（动作）、`reward`（奖励）、`next_state`（下一个状态）和 `done`（完成）。

该方法将这些元组作为采样经验返回。

**4.3.4: 长度方法**

```py
def __len__(self):
    return len(self.buffer)
```

`__len__` 方法返回缓冲区中存储的经验当前数量。

### 4.4: 实现目标网络

目标网络，我们提供一组稳定的 Q 值用于训练，这有助于稳定学习过程并提高智能体在复杂环境中的性能。目标网络更新频率低于主网络，确保用于更新主网络权重的 Q 值估计更加稳定。

我们将在名为 `DQNTrainer` 的类中实现目标网络，该类管理 DQN 的训练过程，包括主网络和目标网络、优化器和重放缓冲区。

```py
class DQNTrainer:
    def __init__(self, env, main_network, target_network, optimizer, replay_buffer, model_path='model/model.pth', gamma=0.99, batch_size=64, target_update_frequency=1000):
        self.env = env
        self.main_network = main_network
        self.target_network = target_network
        self.optimizer = optimizer
        self.replay_buffer = replay_buffer
        self.model_path = model_path
        self.gamma = gamma
        self.batch_size = batch_size
        self.target_update_frequency = target_update_frequency
        self.step_count = 0

        # Load the model if it exists
        if os.path.exists(os.path.dirname(self.model_path)):
            if os.path.isfile(self.model_path):
                self.main_network.load_state_dict(torch.load(self.model_path))
                self.target_network.load_state_dict(torch.load(self.model_path))
                print("Loaded model from disk")
        else:
            os.makedirs(os.path.dirname(self.model_path))

    def train(self, num_episodes, save=True):
        total_rewards = []
        for episode in range(num_episodes):
            state, _ = self.env.reset()  # Extract the state from the returned tuple
            done = False
            total_reward = 0

            while not done:
                self.env.render()  # Add this line to render the environment
                # Ensure the state is in the correct shape by adding an extra dimension
                action = self.main_network(torch.FloatTensor(state).unsqueeze(0)).argmax(dim=1).item()
                next_state, reward, done, _, _ = self.env.step(action)  # Extract the next_state from the returned tuple
                self.replay_buffer.push(state, action, reward, next_state, done)
                state = next_state
                total_reward += reward

                if len(self.replay_buffer) >= self.batch_size:
                    self.update_network()

            total_rewards.append(total_reward)
            print(f"Episode {episode}, Total Reward: {total_reward}")

        # Save the model after training
        if save:
            torch.save(self.main_network.state_dict(), self.model_path)
            print("Saved model to disk")

        self.env.close()
        return sum(total_rewards) / len(total_rewards)  # Return average reward

    def update_network(self):
        state_batch, action_batch, reward_batch, next_state_batch, done_batch = self.replay_buffer.sample(self.batch_size)

        # Convert to tensors
        state_batch = torch.FloatTensor(state_batch)
        action_batch = torch.LongTensor(action_batch)
        reward_batch = torch.FloatTensor(reward_batch)
        next_state_batch = torch.FloatTensor(next_state_batch)
        done_batch = torch.FloatTensor(done_batch)

        # Calculate the current Q-values
        q_values = self.main_network(state_batch).gather(1, action_batch.unsqueeze(1)).squeeze(1)

        # Calculate the target Q-values
        next_q_values = self.target_network(next_state_batch).max(1)[0]
        expected_q_values = reward_batch + self.gamma * next_q_values * (1 - done_batch)

        # Compute the loss
        loss = nn.MSELoss()(q_values, expected_q_values.detach())

        # Optimize the model
        self.optimizer.zero_grad()
        loss.backward()
        self.optimizer.step()

        # Periodically update the target network
        if self.step_count % self.target_update_frequency == 0:
            self.target_network.load_state_dict(self.main_network.state_dict())

        self.step_count += 1
```

**4.4.1: 类定义**

```py
class DQNTrainer:
    def __init__(self, env, main_network, target_network, optimizer, replay_buffer, model_path='model/model.pth', gamma=0.99, batch_size=64, target_update_frequency=1000):
        self.env = env
        self.main_network = main_network
        self.target_network = target_network
        self.optimizer = optimizer
        self.replay_buffer = replay_buffer
        self.model_path = model_path
        self.gamma = gamma
        self.batch_size = batch_size
        self.target_update_frequency = target_update_frequency
        self.step_count = 0
```

1.  定义 DQNTrainer 类：

`__init__` 方法初始化训练所需的各个组件：

+   `env`: 智能体操作的环境。

+   `main_network`: 正在训练的主神经网络。

+   `target_network`: 用于稳定 Q 值估计的目标神经网络。

+   `optimizer`: 用于更新主网络权重的优化器。

+   `replay_buffer`: 存储和采样经验的缓冲区。

+   `model_path`: 保存/加载训练模型的路径。

+   `gamma`: 未来奖励的折扣因子。

+   `batch_size`: 每个训练步骤从重放缓冲区中采样的经验数量。

+   `target_update_frequency`: 目标网络权重更新以匹配主网络权重的频率。

+   `step_count`: 用于跟踪训练中步骤数量的计数器。

**4.4.2: 模型加载**

```py
# Load the model if it exists
        if os.path.exists(os.path.dirname(self.model_path)):
            if os.path.isfile(self.model_path):
                self.main_network.load_state_dict(torch.load(self.model_path))
                self.target_network.load_state_dict(torch.load(self.model_path))
                print("Loaded model from disk")
        else:
            os.makedirs(os.path.dirname(self.model_path))
```

我们使用 `os.path.exists(os.path.dirname(self.model_path))` 检查模型路径目录是否存在。如果存在已保存的模型，则将其加载以从上次停止的地方继续训练：

```py
if os.path.isfile(self.model_path):
    self.main_network.load_state_dict(torch.load(self.model_path))
    self.target_network.load_state_dict(torch.load(self.model_path))
    print("Loaded model from disk")
```

`torch.load` 使用 `load_state_dict` 将保存的模型权重加载到主网络和目标网络中。如果模型目录不存在，则使用 `os.makedirs` 创建它。

### 4.5: 深度 Q 网络训练

接下来，我们将实现训练循环以训练我们的 DQN。此方法在 `DQNTrainer` 内部进行。它运行 DQN 的训练循环，其中代理与环境交互，收集经验，更新网络并跟踪性能。

下面是训练循环的代码：

```py
def train(self, num_episodes, save=True):
    total_rewards = []
    for episode in range(num_episodes):
        state, _ = self.env.reset()
        done = False
        total_reward = 0

        while not done:
            self.env.render()  # Add this line to render the environment
            action = self.main_network(torch.FloatTensor(state).unsqueeze(0)).argmax(dim=1).item()
            next_state, reward, done, _, _ = self.env.step(action)
            self.replay_buffer.push(state, action, reward, next_state, done)
            state = next_state
            total_reward += reward

            if len(self.replay_buffer) >= self.batch_size:
                self.update_network()

        total_rewards.append(total_reward)
        print(f"Episode {episode}, Total Reward: {total_reward}")

    if save:
        torch.save(self.main_network.state_dict(), self.model_path)
        print("Saved model to disk")

    self.env.close()
    return sum(total_rewards) / len(total_rewards)
```

`train` 方法运行指定的局次数的训练循环。这个循环对于代理获得经验并提高其决策技能至关重要。

**4.5.1: 训练循环** 首先，我们将 `total_rewards` 初始化为一个空列表：

```py
total_rewards = []
```

现在我们来构建我们的训练循环：

```py
for episode in range(num_episodes):
```

此循环运行指定的局次数。每一局次代表与环境的完整交互序列。

**4.5.2: 重置环境** 在每一局的开始，环境被重置到其初始状态。

```py
state, _ = self.env.reset()
done = False
total_reward = 0
```

+   `self.env.reset()` 初始化环境并返回初始状态。

+   `done = False` 表示局次尚未结束。

+   `total_reward = 0` 初始化当前局次的总奖励。

**4.4.3: 动作选择** 代理根据当前状态使用主网络选择一个动作。

```py
action = self.main_network(torch.FloatTensor(state).unsqueeze(0)).argmax(dim=1).item()
```

`torch.FloatTensor(state).unsqueeze(0)` 将状态转换为 PyTorch 张量并添加一个额外的维度以匹配网络期望的输入形状。

`self.main_network(...).argmax(dim=1).item()` 选择主网络预测的最高 Q 值的动作。

**4.5.4: 步骤和存储经验** 代理执行所选动作，观察奖励和下一个状态，并将经验存储到重放缓冲区中。

```py
next_state, reward, done, _, _ = self.env.step(action)
self.replay_buffer.push(state, action, reward, next_state, done)
state = next_state
total_reward += reward
```

+   `self.env.step(action)` 执行动作并返回下一个状态、奖励以及是否结束局次。

+   `self.replay_buffer.push(...)` 将经验存储到重放缓冲区中。

+   `state = next_state` 将当前状态更新为下一个状态。

+   `total_reward += reward` 累加当前局次的奖励。

**4.5.5: 更新网络**如果重放缓冲区有足够的经验，则更新网络。

```py
if len(self.replay_buffer) >= self.batch_size:
    self.update_network()
```

`if len(self.replay_buffer) >= self.batch_size` 检查重放缓冲区是否至少有`batch_size`个经验。

`self.update_network()` 使用来自重放缓冲区的经验批次更新网络。

**4.5.6: 回合结束**在每个回合结束时记录并打印总奖励。

```py
total_rewards.append(total_reward)
print(f"Episode {episode}, Total Reward: {total_reward}")
```

`total_rewards.append(total_reward)` 将当前回合的总奖励添加到总奖励列表中。

`print(f"Episode {episode}, Total Reward: {total_reward}")` 打印回合编号和总奖励。

**4.5.7: 保存模型**训练完成后，模型将被保存到磁盘上。

```py
if save:
    torch.save(self.main_network.state_dict(), self.model_path)
    print("Saved model to disk")
```

`if save:` 检查`save`标志是否为`True`。

`torch.save(self.main_network.state_dict(), self.model_path)` 将主网络的状态字典保存到指定的文件路径。

**4.5.8: 返回平均奖励**最后，该方法关闭环境并返回所有回合的平均奖励。

```py
self.env.close()
return sum(total_rewards) / len(total_rewards)
```

`self.env.close()` 关闭环境。

`return sum(total_rewards) / len(total_rewards)` 计算并返回平均奖励。

### 4.6: 调整模型

最后，我们将探讨如何评估和调整训练好的模型。让我们构建一个`Optimizer`类，该类将负责优化超参数以改进 DQN 的性能。

```py
class Optimizer:
    def __init__(self, env, main_network, target_network, replay_buffer, model_path, params_path='params.pkl'):
        self.env = env
        self.main_network = main_network
        self.target_network = target_network
        self.replay_buffer = replay_buffer
        self.model_path = model_path
        self.params_path = params_path

    def objective(self, trial, n_episodes=10):
        lr = trial.suggest_loguniform('lr', 1e-5, 1e-1)
        gamma = trial.suggest_uniform('gamma', 0.9, 0.999)
        batch_size = trial.suggest_categorical('batch_size', [32, 64, 128])
        target_update_frequency = trial.suggest_categorical('target_update_frequency', [500, 1000, 2000])

        optimizer = optim.Adam(self.main_network.parameters(), lr=lr)
        trainer = DQNTrainer(self.env, self.main_network, self.target_network, optimizer, self.replay_buffer, self.model_path, gamma=gamma, batch_size=batch_size, target_update_frequency=target_update_frequency)
        reward = trainer.train(n_episodes, save=False)
        return reward

    def optimize(self, n_trials=100, save_params=True):
        if not TRAIN and os.path.isfile(self.params_path):
            with open(self.params_path, 'rb') as f:
                best_params = pickle.load(f)
            print("Loaded parameters from disk")
        elif not FINETUNE:
            best_params = {
                'lr': LEARNING_RATE, 
                'gamma': GAMMA, 
                'batch_size': BATCH_SIZE, 
                'target_update_frequency': TARGET_UPDATE_FREQUENCY
                }
            print(f"Using default parameters: {best_params}")
        else:
            print("Optimizing hyperparameters")
            study = optuna.create_study(direction='maximize')
            study.optimize(self.objective, n_trials=n_trials)
            best_params = study.best_params

            if save_params:
                with open(self.params_path, 'wb') as f:
                    pickle.dump(best_params, f)
                print("Saved parameters to disk")

        return best_params
```

**4.6.1: 类定义**

```py
class Optimizer:
    def __init__(self, env, main_network, target_network, replay_buffer, model_path, params_path='params.pkl'):
        self.env = env
        self.main_network = main_network
        self.target_network = target_network
        self.replay_buffer = replay_buffer
        self.model_path = model_path
        self.params_path = params_path
```

`__init__` 方法初始化优化所需的各种组件：

+   `env`: 代理操作的环境。

+   `main_network`: 主神经网络。

+   `target_network`: 目标神经网络。

+   `replay_buffer`: 存储和采样经验的缓冲区。

+   `model_path`: 保存/加载训练模型的路径。

+   `params_path`: 保存/加载最佳超参数的路径。

**4.6.2: 目标方法**

```py
def objective(self, trial, n_episodes=10):
        lr = trial.suggest_loguniform('lr', 1e-5, 1e-1)
        gamma = trial.suggest_uniform('gamma', 0.9, 0.999)
        batch_size = trial.suggest_categorical('batch_size', [32, 64, 128])
        target_update_frequency = trial.suggest_categorical('target_update_frequency', [500, 1000, 2000])

        optimizer = optim.Adam(self.main_network.parameters(), lr=lr)
        trainer = DQNTrainer(self.env, self.main_network, self.target_network, optimizer, self.replay_buffer, self.model_path, gamma=gamma, batch_size=batch_size, target_update_frequency=target_update_frequency)
        reward = trainer.train(n_episodes, save=False)
        return reward
```

`objective` 方法建议超参数的值，并使用这些值训练模型。

+   `lr = trial.suggest_loguniform('lr', 1e-5, 1e-1)`: 建议一个位于[1e-5, 1e-1]范围内的学习率。

+   `gamma = trial.suggest_uniform('gamma', 0.9, 0.999)`: 建议一个位于[0.9, 0.999]范围内的折扣因子。

+   `batch_size = trial.suggest_categorical('batch_size', [32, 64, 128])`: 从指定的列表中建议一个批次大小。

+   `target_update_frequency = trial.suggest_categorical('target_update_frequency', [500, 1000, 2000])`: 从指定的列表中建议一个目标更新频率。

```py
optimizer = optim.Adam(self.main_network.parameters(), lr=lr)
```

在这里，我们设置了一个具有建议学习率的 Adam 优化器。Adam（Adaptive Moment Estimation 的缩写）是一种在训练神经网络中常用的优化算法。

对于神经网络中的每个参数，Adam 计算损失函数对该参数的梯度。它跟踪梯度的指数移动平均值（第一动量，表示为*m*）和平方梯度的指数移动平均值（第二动量，表示为*v*）。

为了考虑移动平均的初始化偏差，Adam 对第一和第二矩估计都进行了偏差校正。然后使用校正后的第一和第二矩更新参数。更新规则旨在结合学习率和矩，以考虑梯度的幅度和方向来调整参数。

这里有一篇更全面的关于 Adam 的文章：

> [**Adam 优化器背后的数学**](https://towardsdatascience.com/the-math-behind-adam-optimizer-c41407efe59b)

```py
trainer = DQNTrainer(self.env, self.main_network, self.target_network, optimizer, self.replay_buffer, self.model_path, gamma=gamma, batch_size=batch_size, target_update_frequency=target_update_frequency)
```

这使用建议的超参数初始化 `DQNTrainer` 实例。

```py
reward = trainer.train(n_episodes, save=False)
```

最后，这一行将模型训练指定次数的回合，并返回平均奖励。

**4.6.3：优化方法**在这一节中，我们将使用 Optuna，这是一个 Python 库，将帮助我们系统地探索超参数空间，有效地找到最大化模型性能的组合。

```py
def optimize(self, n_trials=100, save_params=True):
        if not TRAIN and os.path.isfile(self.params_path):
            with open(self.params_path, 'rb') as f:
                best_params = pickle.load(f)
            print("Loaded parameters from disk")
        elif not FINETUNE:
            best_params = {
                'lr': LEARNING_RATE, 
                'gamma': GAMMA, 
                'batch_size': BATCH_SIZE, 
                'target_update_frequency': TARGET_UPDATE_FREQUENCY
                }
            print(f"Using default parameters: {best_params}")
        else:
            print("Optimizing hyperparameters")
            study = optuna.create_study(direction='maximize')
            study.optimize(self.objective, n_trials=n_trials)
            best_params = study.best_params

            if save_params:
                with open(self.params_path, 'wb') as f:
                    pickle.dump(best_params, f)
                print("Saved parameters to disk")

        return best_params
```

`optimize` 方法运行指定次数的优化过程。

```py
if not TRAIN and os.path.isfile(self.params_path):
            with open(self.params_path, 'rb') as f:
                best_params = pickle.load(f)
            print("Loaded parameters from disk")
```

如果不需要训练（`not TRAIN`）且存在参数文件，则从磁盘加载参数。

```py
elif not FINETUNE:
            best_params = {
                'lr': LEARNING_RATE, 
                'gamma': GAMMA, 
                'batch_size': BATCH_SIZE, 
                'target_update_frequency': TARGET_UPDATE_FREQUENCY
                }
            print(f"Using default parameters: {best_params}")
```

如果不需要微调（`not FINETUNE`），则使用默认参数。

```py
else:
            print("Optimizing hyperparameters")
            study = optuna.create_study(direction='maximize')
            study.optimize(self.objective, n_trials=n_trials)
            best_params = study.best_params

            if save_params:
                with open(self.params_path, 'wb') as f:
                    pickle.dump(best_params, f)
                print("Saved parameters to disk")
```

如果需要超参数优化，则使用 Optuna 寻找最佳参数。

`study = optuna.create_study(direction='maximize')` 创建一个 Optuna 研究以最大化目标函数。

`study.optimize(self.objective, n_trials=n_trials)` 运行指定次数的优化。

如果 `save_params` 为 `True`，则将最佳参数保存到磁盘。

这里有一篇很好的文章，探讨了不同的微调技术，包括对 Optuna 的深入研究：

> [**深度神经网络微调背后的数学**](https://towardsdatascience.com/the-math-behind-fine-tuning-deep-neural-networks-8138d548da69)

### 4.7：运行模型

最后，让我们回顾一下所有内容，并运行代码！

**4.7.1：设置训练和微调**

```py
TRAIN = True
FINETUNE = False

# Set the following hyperparameters if FINETUNE is False
GAMMA = 0.99
BATCH_SIZE = 64
TARGET_UPDATE_FREQUENCY = 1000
LEARNING_RATE = 1e-3
```

`TRAIN = True` 表示是否训练模型。如果设置为 `False`，则跳过训练。

`FINETUNE = False` 表示是否进行模型微调。如果设置为 `True`，将使用现有参数并进行微调。

如果 `FINETUNE` 为 `False`，我们设置以下超参数：

+   `GAMMA = 0.99`：未来奖励的折扣因子。这决定了未来奖励相对于即时奖励的价值。

+   `BATCH_SIZE = 64`：每个训练步骤从重放缓冲区中采样的经验数量。

+   `TARGET_UPDATE_FREQUENCY = 1000`：目标网络权重更新的频率（以步长为单位），以匹配主网络的权重。

+   `LEARNING_RATE = 1e-3`：优化器的学习率，它控制每次更新模型权重时模型根据估计误差进行多少改变。

**4.7.2：初始化网络和重放缓冲区**

```py
main_network = DQN(state_dim, action_dim)
target_network = DQN(state_dim, action_dim)
target_network.load_state_dict(main_network.state_dict())
target_network.eval()

replay_buffer = ReplayBuffer(10000)
```

`main_network = DQN(state_dim, action_dim)` 使用指定的状态和动作维度初始化主网络。

`target_network = DQN(state_dim, action_dim)` 使用与主网络相同的架构初始化目标网络。

`target_network.load_state_dict(main_network.state_dict())` 将主网络的权重复制到目标网络。

`target_network.eval()` 将目标网络设置为评估模式。这确保了在推理期间某些层（如 dropout 和批归一化）的行为是适当的。

`replay_buffer = ReplayBuffer(10000)` 使用容量为存储 10,000 经验的重放缓冲区初始化。

**4.7.3: 设置步数**

```py
STEP_COUNT = 0
```

`STEP_COUNT = 0` 初始化一个计数器以跟踪训练过程中所采取的步数。

**4.7.4: 优化器初始化和超参数优化**

```py
optimizer = Optimizer(env, main_network, target_network, replay_buffer, f'{os.path.dirname(__file__)}/model/model.pth', f'{os.path.dirname(__file__)}/model/params.pkl')
best_params = optimizer.optimize(n_trials=2, save_params=True)
```

`optimizer = Optimizer(...)` 使用环境、网络、重放缓冲区、模型路径和参数路径初始化 `Optimizer` 类。

`best_params = optimizer.optimize(n_trials=2, save_params=True)` 运行优化过程以找到最佳超参数。此函数：

+   执行指定次数的优化试验（`n_trials=2`）。

+   如果 `save_params` 为 `True`，则将最佳超参数保存到磁盘。

**4.7.5: 创建 PyTorch 优化器和 DQN 训练器**

```py
optimizer = optim.Adam(main_network.parameters(), lr=best_params['lr'])
trainer = DQNTrainer(env, main_network, target_network, optimizer, replay_buffer, f'{os.path.dirname(__file__)}/model/model.pth', gamma=best_params['gamma'], batch_size=best_params['batch_size'], target_update_frequency=best_params['target_update_frequency'])
trainer.train(1000)
```

`optimizer = optim.Adam(main_network.parameters(), lr=best_params['lr'])` 使用最佳超参数的学习率创建一个 Adam 优化器。

`trainer = DQNTrainer(...)` 使用环境、网络、优化器、重放缓冲区、模型路径和最佳参数的超参数初始化 `DQNTrainer` 类。

`trainer.train(1000)` 对模型进行 1000 个回合的训练。

现在，让我们看看代理在其前 10 个训练回合中的表现：

![训练前 10 个回合的代理（2 倍速）- 作者动画](img/0f1c9501e9d1842f743010ad86d74166.png)

训练前 10 个回合的代理（2 倍速）– 作者动画

在这里，模型笨拙，做出随机和通常次优的决策。这是预期的，因为代理仍在探索环境并学习基础知识。它还没有发展出一种稳健的策略来最大化奖励。随着时间的推移，随着更多训练回合的增加，代理的性能应该会显著提高，因为它会完善其策略并从经验中学习。

现在，让我们看看模型训练 1000 次后的 10 个训练回合：

![训练超过 100 个回合后的代理（2 倍速）- 作者动画](img/9a2ffcbbcb662cb8f3d095fd08c96c17.png)

训练超过 100 个回合后的代理（2 倍速）– 作者动画

这是一个明显的改进。虽然模型可能还不足以满足 NASA 的要求，但我们已经观察到几个关键进展：

+   代理做出更多有目的和战略性的决策。

+   它更有效地导航环境。

+   子最优动作的频率显著降低。

通过持续的训练和微调，代理的性能可能会进一步提高，使其更接近最优行为。

现在轮到你来增强模型了。拿走这段代码，让它成为你自己的。尝试调整超参数，实验不同的模型架构，看看你能将它推进多远。只要有些创意和毅力，你很快就能让穿梭机平稳着陆！

## 5: 结论

现在你已经对如何构建、训练和评估深度 Q 网络有了坚实的理解，我鼓励你尝试不同的环境。尝试在不同的环境中测试这个 DQN，观察它是如何适应不同挑战的。

实施高级技术并探索新的架构以提高你的代理性能。例如，你可以尝试设置不同的超参数，使用不同的优化算法（如 SGD 或 Nadam），使用不同的微调算法，等等！

## 参考文献

1.  Sutton, R. S., & Barto, A. G. (2018). *强化学习：入门*. MIT Press.

1.  Lin, L. J. (1992). "基于强化学习、规划和教学的自我改进反应式代理." *Machine Learning, 8*(3–4), 293–321.

1.  OpenAI. "LunarLander-v2." OpenAI Gym. [`gym.openai.com/envs/LunarLander-v2/`](https://gym.openai.com/envs/LunarLander-v2/)

1.  Berkeley AI Research (BAIR). "经验回放." [`bair.berkeley.edu/blog/2020/03/20/experiencereplay/`](https://bair.berkeley.edu/blog/2020/03/20/experiencereplay/)

1.  Towards Data Science. "强化学习 101：Q 学习." [`towardsdatascience.com/reinforcement-learning-101-e24b50e1d292`](https://towardsdatascience.com/reinforcement-learning-101-e24b50e1d292)

1.  Towards Data Science. "神经网络背后的数学." [`towardsdatascience.com/the-math-behind-neural-networks-3a18b7f8d8dc`](https://towardsdatascience.com/the-math-behind-neural-networks-3a18b7f8d8dc)

1.  Towards Data Science. "Adam 优化器背后的数学." [`towardsdatascience.com/the-math-behind-adam-optimizer-3a18b7f8d8dc`](https://towardsdatascience.com/the-math-behind-adam-optimizer-3a18b7f8d8dc)

1.  Towards Data Science. "深度神经网络微调背后的数学." [`towardsdatascience.com/the-math-behind-fine-tuning-deep-neural-networks-3a18b7f8d8dc`](https://towardsdatascience.com/the-math-behind-fine-tuning-deep-neural-networks-3a18b7f8d8dc)

* * *

恭喜你坚持到了最后！希望你觉得这篇文章信息丰富且有趣。如果你喜欢，请考虑点赞并关注我，以便阅读更多类似的文章。我很乐意听听你对这篇文章的看法以及你希望在未来看到哪些主题。你的反馈和支持非常宝贵。感谢阅读！
