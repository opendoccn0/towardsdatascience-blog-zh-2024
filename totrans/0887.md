# 强化学习中的策略梯度方法

> 原文：[`towardsdatascience.com/policy-gradient-methods-in-reinforcement-learning-31f8a9659398`](https://towardsdatascience.com/policy-gradient-methods-in-reinforcement-learning-31f8a9659398)

![由 DALL-E 生成的图像](img/73ffe8f24624420058e8c0a995409b73.png)

由 DALL-E 生成的图像

想象你正在尝试教一只狗捡球。起初，当球被扔出时，狗并不知道该做什么。它可能会向不同的方向跑，忽略球，或者做些完全无关的事情。你的目标是教会狗最佳捡球方式，并把它带回你身边。

每次狗做某事时，你要么用奖励（如奖励）奖励它，要么不采取任何行动。如果狗跑向球，你就给它奖励。如果它做其他事情，你就不奖励。这套指导方针或策略，狗遵循以决定做什么，被称为策略。最初，这些指导方针是随机的，但随着训练，它们变得更加专注于捡球。

随着时间的推移，狗学会了跑向球会导致获得奖励。它开始更频繁地遵循这个策略，因为它能带来奖励。这正是策略梯度方法的基本工作原理。在这篇文章中，我们将探讨它们的机制和数学原理，并使用 OpenAI Gym 训练一辆车穿越山脉。让我们开始吧！

* * *

### **索引**

**1: 策略梯度优化简介** ∘ 1.1: 什么是策略梯度? **2: 策略梯度方法的结构** ∘ 2.1: 策略表示 ∘ 2.2: 目标函数 **3: 策略梯度优化的关键组件** ∘ 3.1: 策略网络 ∘ 3.2: 奖励函数 ∘ 3.3: 梯度估计 **4: 从零开始实现策略梯度方法** ∘ 4.1: 设置环境和超参数 ∘ 4.2: 定义策略网络 ∘ 4.3: 实现 REINFORCE 算法 ∘ 4.4: 使用 Optuna 优化超参数 ∘ 4.5: 运行训练过程 **5: 结论** 参考文献

* * *

## 1: 策略梯度优化简介

在强化学习中，智能体（如狗）通过执行动作来达到最佳结果（如为了奖励捡球）。策略梯度优化是关于调整智能体遵循的指南（策略），以便它能随着时间的推移最大化其奖励。

### 1.1: 什么是策略梯度?

与像 Q-learning 这样的基于价值的方法不同，后者在特定状态下估计动作的价值，策略梯度方法调整策略的参数以最大化期望累积奖励。

在强化学习中，策略通过指定给定状态的动作概率分布来定义代理的行为。从数学上讲，策略 π 表示为 π(a|s; θ)，其中 "a" 是动作，"s" 是状态，"θ" 是策略参数。

策略梯度方法的目标是找到最优策略参数 (θ*)，以最大化期望回报 J(θ)，这是代理从与环境交互中获得的期望累积奖励。这个目标可以表示为：

![策略梯度目标函数 - 图片由作者提供](img/dc199fcf336b9a158fe3a9313e287df8.png)

策略梯度目标函数 – 图片由作者提供

其中 "γ" 是折扣因子，"r_t" 是时间步 "t" 的奖励。

为了实现这一点，策略梯度方法使用梯度上升算法。参数 "θ" 沿着策略参数相对于期望回报的梯度方向更新。更新规则可以写成：

![策略梯度更新公式 - 图片由作者提供](img/202d5b863725f334f796075852bd760a.png)

策略梯度更新公式 – 图片由作者提供

其中 "α" 是学习率，∇θ J(θ) 是策略参数相对于期望回报的梯度。

使用环境中的样本估计梯度 ∇θ J(θ)。这种方法的一个流行方法是 REINFORCE 算法，它使用以下梯度估计：

![REINFORCE 公式 - 图片由作者提供](img/562dd0efda1791ed917d16841e2af4e7.png)

REINFORCE 公式 – 图片由作者提供

其中 "R" 是从采样轨迹中获得的累积奖励。这个估计利用对数似然技巧来有效地计算梯度。

## 2: 策略梯度方法的解剖结构

### 2.1: 策略表示

策略是确定代理行为的核心组件，通过将状态映射到动作。这种映射的结构被称为策略表示。有几种表示策略的方法，每种方法都有其优势和权衡。让我们探讨一些在策略梯度方法中常用的常见策略表示。

**2.1.1: 参数化策略**参数化策略使用一组参数，例如神经网络中的权重和偏置，来定义策略。想象一下烘焙蛋糕：食谱（策略）告诉你每种成分（权重和偏置）的数量。策略通常被建模为在给定状态下的动作概率分布，神经网络有助于确定这个分布。

**离散动作**对于具有离散动作空间的环境，策略可以表示为分类分布。想象一下你在一个餐厅里，从菜单中选择一道菜。神经网络输出每个可能菜肴的概率，你根据这些概率选择一个。softmax 函数将输出转换为动作的概率分布，类似于你权衡选项并选择一个的过程。

![离散动作空间策略 - 图片由作者提供](img/aa6225826f10c8ee5301418555d6a703.png)

离散动作空间策略 - 图片由作者提供

在这里，*f*(*s*;*θ*) 是神经网络的输出，softmax 函数将输出转换为动作的概率分布。

**连续动作** 对于具有连续动作空间的环境，策略通常表示为高斯分布。想象调整立体声的音量：神经网络输出均值（期望音量）和标准差（可能调整的上下幅度）。智能体从这个分布中采样一个动作，就像通过轻微调整旋钮在期望设置周围找到正确的音量级别。

![连续动作空间策略 - 图片由作者提供](img/c09d9b08b17675846cd433eacd3422f0.png)

连续动作空间策略 - 图片由作者提供

在这里，*μ*(*s*;*θ*) 和 *σ*(*s*;*θ*) 是神经网络为给定状态 *s* 产生的均值和标准差。

**2.1.2: 非参数策略**非参数策略不依赖于一组固定的参数来定义策略。相反，它们使用诸如最近邻或基于核的方法等技术。这就像拥有一本灵活的食谱书，你可以根据你的储藏室里的食材选择最佳的食谱。这些方法在深度强化学习中不太常见，但在需要灵活性和适应性时可能很有用。

**2.1.3: 确定性策略**虽然策略梯度方法通常与随机策略相关联，但在连续动作空间中也可以使用确定性策略。确定性策略直接将状态映射到动作，而不在动作选择过程中引入随机性。

确定性策略梯度（DPG）算法通过调整策略参数以最大化期望回报来优化确定性策略。策略表示为一个确定性函数 *μ*(*s*;*θ*)，并且计算期望回报的梯度相对于策略参数。

![确定性策略公式 - 图片由作者提供](img/6f5f3c82a7d4193c301473c9fb75269f.png)

确定性策略公式 - 图片由作者提供

**2.1.4: 混合策略**混合策略结合了参数和非参数方法的特点。例如，一个策略可能使用神经网络来参数化高斯分布的混合，其中网络输出多个高斯分布的参数，最终策略是这些分布的加权总和。混合策略在建模复杂行为时可以提供额外的灵活性和表现力。

### 2.2: 目标函数

策略梯度方法中的目标函数定义了智能体试图优化的内容。它衡量策略的表现如何，并通过设定更新策略参数的标准来指导学习过程。在这些方法中，目标是最大化预期累积奖励。让我们探讨不同类型的目标函数。

**期望回报**在策略梯度方法中，最基本的目标函数是期望回报。这代表了一个智能体遵循策略 𝜋（由 𝜃 参数化）时获得的预期总奖励。目标是调整策略参数 𝜃 以最大化这个预期回报。

![期望回报公式 - 作者图片](img/dc199fcf336b9a158fe3a9313e287df8.png)

期望回报公式 – 作者图片

其中：

+   *J*(*θ*): 作为策略参数 *θ* 的函数的期望回报。

+   E_*πθ*​​: 对策略 _π*θ*​ 生成的轨迹分布的期望。这意味着我们正在对所有可能的序列状态和动作的平均值进行计算，这些状态和动作是智能体在遵循策略 _π*θ*​ 时可能遇到的。

+   ∑*t*=0​: 从开始 *t*=0 到剧集结束 *t*=*T* 的所有时间步 *t* 的总和。这个总和捕捉了累积奖励。

+   _γ*t*: 将折扣因子 *γ*（属于 0,1)）提升到 *t* 次幂。折扣因子 *γ* 决定了未来奖励与即时奖励相比的价值。较小的 *γ* 值更重视即时奖励，而接近 1 的 *γ* 更重视未来奖励。

+   _r*t*​: 在时间步 *t* 收到的奖励。

**对数似然目标**为了使优化更容易，期望回报可以用策略的对数似然来表示。这是通过 REINFORCE 算法完成的，其中目标函数是：

![对数似然公式 - 作者图片

对数似然公式 – 作者图片

在这里，log _π*θ*​(*a*∣*s*) 是在策略 _π*θ*​ 下采取行动 *a* 在状态 *s* 下的对数似然，而 *R* 是从采样轨迹中获得的累积奖励。这种公式允许我们计算关于策略参数的期望回报的梯度，然后可以通过梯度上升来更新策略。

## 3: 策略梯度优化的关键组件

### 3.1: 策略网络

策略网络是策略梯度方法的基础，因为它通过将状态映射到动作来定义智能体的行为。策略网络的设计和实现对于策略梯度优化的成功至关重要。

**3.1.1: 网络架构**策略网络的架构在确定其学习复杂行为的能力方面起着重要作用。常见的架构包括：

**前馈神经网络** 前馈神经网络是神经网络的最简单形式。它们由多个层神经元组成，其中每一层只连接到下一层，没有循环或循环。这些网络易于实现，并且对于许多任务都有效。

在下面的例子中，我们使用 PyTorch 定义了一个简单的前馈神经网络。该网络有三个全连接（或线性）层。第一层将输入映射到 128 个神经元。第二层也有 128 个神经元，第三层将这些映射到输出维度，这代表了可能采取的动作数量。

```py
import torch
import torch.nn as nn
import torch.nn.functional as F

class PolicyNetwork(nn.Module):
    def __init__(self, input_dim, output_dim):
        super(PolicyNetwork, self).__init__()
        # Define the layers
        self.fc1 = nn.Linear(input_dim, 128)
        self.fc2 = nn.Linear(128, 128)
        self.fc3 = nn.Linear(128, output_dim)

    def forward(self, x):
        # Pass input through the layers with ReLU activation
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        # Output layer with softmax to get probabilities
        x = F.softmax(self.fc3(x), dim=-1)
        return x
```

在这里，`__init__` 方法初始化网络的层。`nn.Linear` 创建一个全连接层。

`forward` 方法定义了前向传递。它接受一个输入 `x`，将其通过每一层传递，应用 ReLU 激活函数以引入非线性，并在输出层使用 softmax 函数将输出转换为概率。

如果你想了解更多关于这种神经网络的信息，这里有一篇文章供你参考：

> [**神经网络背后的数学**](https://towardsdatascience.com/the-math-behind-neural-networks-a34a51b93873)

**循环神经网络（RNNs）** 循环神经网络被设计来处理序列数据，这使得它们在需要代理记住过去状态以做出明智决策的环境中非常理想。它们有一个内部记忆，可以捕捉关于状态序列和动作的信息。

在以下例子中，我们使用一个 LSTM（长短期记忆）网络，一种 RNN，来创建策略网络。LSTM 处理输入序列并保持一个隐藏状态，这有助于网络在长序列中记住信息。

```py
import torch
import torch.nn as nn
import torch.nn.functional as F

class RNNPolicyNetwork(nn.Module):
    def __init__(self, input_dim, output_dim):
        super(RNNPolicyNetwork, self).__init__()
        # Define an LSTM layer
        self.rnn = nn.LSTM(input_dim, 128, batch_first=True)
        self.fc = nn.Linear(128, output_dim)

    def forward(self, x, hx):
        # Pass input through the LSTM layer
        x, hx = self.rnn(x, hx)
        # Use the output from the last time step
        x = F.softmax(self.fc(x[:, -1, :]), dim=-1)
        return x, hx
```

`__init__` 方法初始化 LSTM 层和一个全连接层。

`forward` 方法通过 LSTM 处理输入序列 `x` 和隐藏状态 `hx`。它使用最后一个时间步的输出做出最终决策。隐藏状态 `hx` 被更新并向前传递。

在这篇文章中，我们广泛地讨论了 RNN：

> [**循环神经网络背后的数学**](https://towardsdatascience.com/the-math-behind-recurrent-neural-networks-2de4e0098ab8)

你也可以在这里找到关于 LSTMs 的特定文章：

> [**LSTM 背后的数学**](https://towardsdatascience.com/the-math-behind-lstm-9069b835289d)

**卷积神经网络（CNNs）** 卷积神经网络特别适用于涉及空间结构数据的任务，例如图像。它们使用卷积层自动和自适应地从输入数据中学习特征的空间层次结构。

在这个例子中，我们定义了一个 CNN 策略网络。该网络使用三个卷积层从输入图像中提取特征，然后将这些特征通过两个全连接层传递以产生输出。

```py
import torch
import torch.nn as nn
import torch.nn.functional as F

class CNNPolicyNetwork(nn.Module):
    def __init__(self, input_channels, output_dim):
        super(CNNPolicyNetwork, self).__init__()
        # Define convolutional layers
        self.conv1 = nn.Conv2d(input_channels, 32, kernel_size=8, stride=4)
        self.conv2 = nn.Conv2d(32, 64, kernel_size=4, stride=2)
        self.conv3 = nn.Conv2d(64, 64, kernel_size=3, stride=1)
        # Define fully connected layers
        self.fc1 = nn.Linear(64 * 7 * 7, 512)
        self.fc2 = nn.Linear(512, output_dim)

    def forward(self, x):
        # Pass input through convolutional layers with ReLU activation
        x = F.relu(self.conv1(x))
        x = F.relu(self.conv2(x))
        x = F.relu(self.conv3(x))
        # Flatten the tensor before passing to fully connected layers
        x = x.view(x.size(0), -1)
        x = F.relu(self.fc1(x))
        # Output layer with softmax to get probabilities
        x = F.softmax(self.fc2(x), dim=-1)
        return x
```

`__init__` 方法初始化三个卷积层和两个全连接层。每个卷积层对输入数据应用一系列过滤器以提取不同的特征。

`forward` 方法将输入通过每个卷积层，使用 ReLU 激活。在卷积层之后，数据使用 `view` 转换为一维张量。最后，它通过全连接层，输出层使用 softmax 函数产生概率。

这里有一篇文章可以了解更多关于 CNN 的信息：

> [**卷积神经网络背后的数学**](https://towardsdatascience.com/the-math-behind-convolutional-neural-networks-6aed775df076)

**3.1.2: 输出层** 政策网络的输出层设计为与代理操作的动作空间类型相匹配。这对于网络根据学习到的策略生成适当的动作至关重要。

**离散动作空间** 对于离散动作空间，输出层通常使用 softmax 激活函数。该函数将原始输出（logits）转换为可能离散动作的概率分布。以下是在 PyTorch 中的简单实现：

```py
import torch.nn.functional as F

# Output for discrete actions
output = F.softmax(self.fc3(x), dim=-1)
```

这行代码将 softmax 函数应用于最终全连接层的输出（`self.fc3(x)`），生成一个概率分布，其中每个值代表选择特定动作的概率。

**连续动作空间** 在连续动作空间中，输出层需要生成连续动作的概率分布参数。一种常见的方法是输出高斯分布的均值和标准差。以下是如何实现这一点的示例：

```py
import torch
import torch.nn as nn
import torch.nn.functional as F

class ContinuousPolicyNetwork(nn.Module):
    def __init__(self, input_dim, output_dim):
        super(ContinuousPolicyNetwork, self).__init__()
        self.fc1 = nn.Linear(input_dim, 128)
        self.fc2 = nn.Linear(128, 128)
        self.mean = nn.Linear(128, output_dim)
        self.log_std = nn.Linear(128, output_dim)

    def forward(self, x):
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
        mean = self.mean(x)
        log_std = self.log_std(x)
        std = torch.exp(log_std)
        return mean, std
```

在此代码中：

1.  `mean` 和 `log_std` 是最终层的输出。

1.  `log_std` 使用 `torch.exp` 转换以确保标准差为正。

1.  网络输出 `mean` 和 `std`，这定义了连续动作的高斯分布。

**3.1.3: 初始化** 网络参数的正确初始化对于稳定和高效的学习至关重要。使用像 Xavier（Glorot）初始化或 He 初始化这样的良好初始化技术有助于保持输入和输出在层之间的方差，防止梯度消失或爆炸等问题。以下是一个初始化权重的函数：

```py
import torch.nn as nn

def init_weights(m):
    if isinstance(m, nn.Linear):
        nn.init.xavier_uniform_(m.weight)
        nn.init.constant_(m.bias, 0)

policy_network.apply(init_weights)
```

这个函数检查一个层是否是 `nn.Linear` 层，如果是，则对其权重应用 Xavier 均匀初始化，并将偏差设置为零。

**3.1.4: 损失函数和优化** 在策略梯度方法中，损失函数是从目标函数导出的，通常涉及动作的对数似然性，并加权奖励或优势。然后使用梯度上升或下降来优化策略网络。以下是一个示例：

```py
import torch.optim as optim

# Define the optimizer
optimizer = optim.Adam(policy_network.parameters(), lr=0.001)

# Training loop
for epoch in range(num_epochs):
    optimizer.zero_grad()
    loss = compute_policy_loss(policy_network, trajectories)
    loss.backward()
    optimizer.step()
```

在这里：

1.  `optimizer.zero_grad()` 清除所有优化参数的梯度。

1.  `compute_policy_loss` 是一个假设的函数，它根据策略梯度计算损失。

1.  `loss.backward()`计算网络参数的损失梯度。

1.  `optimizer.step()`根据计算出的梯度更新参数。

### 3.2: 奖励函数

奖励函数是强化学习中的基本组成部分，因为它提供了驱动学习过程的反馈信号。在策略梯度优化中，奖励函数定义了代理的目标，并通过确定从环境中获得的奖励来影响策略更新。一个设计良好的奖励函数对于引导代理朝向期望的行为至关重要。让我们探讨策略梯度方法中奖励函数的关键方面。

**3.2.1: 设计奖励函数**设计有效的奖励函数涉及以与期望结果一致的方式指定奖励。

**稀疏奖励与密集奖励**稀疏奖励不经常给予，通常只有当代理完成任务或达到目标时才会给予。密集奖励提供频繁的反馈，为朝向目标的中途步骤提供奖励。密集奖励可以加速学习，但可能需要仔细调整以避免意外行为。

```py
def reward_function(state, action):
    if goal_reached(state):
        return 1.0  # Sparse reward
    return -0.01  # Dense reward for each time step
```

函数`reward_function`接受当前的`state`和`action`作为输入。它使用`goal_reached(state)`检查是否达到目标。如果是，则返回 1.0 的奖励（表示成功）。如果目标未达到，则返回每个时间步的小负奖励（-0.01），鼓励代理快速完成任务。

**平衡奖励成分**在具有多个目标的任务中，奖励函数可能需要平衡不同的成分。例如，在机器人控制任务中，奖励函数可能结合到达目标、避开障碍物和最小化能耗的奖励。

```py
 def reward_function(state, action):
    target_reward = compute_target_reward(state)
    obstacle_penalty = compute_obstacle_penalty(state)
    energy_penalty = compute_energy_penalty(action)
    return target_reward - obstacle_penalty - energy_penalty
```

此函数平衡了多个目标：

+   `compute_target_reward(state)`提供达到目标的奖励。

+   `compute_obstacle_penalty(state)`为碰撞障碍物添加惩罚。

+   `compute_energy_penalty(action)`为使用能量添加惩罚，鼓励高效的行为。

总奖励是这些成分的组合，平衡了不同的目标。

**3.2.2: 折扣奖励**在策略梯度方法中，未来奖励通常会被折扣以反映其当前价值。折扣因子（𝛾）决定了未来奖励相对于即时奖励的价值。接近 1 的折扣因子意味着代理几乎将未来奖励的价值视为与即时奖励相同，而较低的折扣因子则更注重即时奖励。

```py
def compute_discounted_rewards(rewards, gamma):
    discounted_rewards = []
    cumulative_reward = 0
    for reward in reversed(rewards):
        cumulative_reward = reward + gamma * cumulative_reward
        discounted_rewards.insert(0, cumulative_reward)
    return discounted_rewards
```

函数`compute_discounted_rewards`计算未来奖励的折扣总和。

`gamma`是折扣因子，决定未来奖励相对于即时奖励的价值。

函数按反向顺序遍历奖励。对于每个奖励，它通过添加当前奖励和折现的未来奖励来更新`cumulative_reward`。然后，将累积奖励插入到`discounted_rewards`列表的开头。

这种方法确保代理评估动作的长期价值，同时考虑即时的和未来的奖励。

### 3.3：梯度估计

梯度估计决定了我们如何更新策略参数以最大化预期的累积奖励。目标函数对这些参数的梯度显示了调整它们的方向。

**3.3.1：蒙特卡洛策略梯度（REINFORCE）**想象你是一名教练，在训练球员。在每场比赛后，你根据比赛结果给出反馈。球员使用这些反馈来提高未来的表现。同样，**REINFORCE**算法根据每个轨迹的累积奖励来更新策略。

该算法使用对数似然技巧来推导期望回报的梯度。梯度是通过策略的采样轨迹计算的，更新规则如下：

![REINFORCE 公式 - 作者提供的图片](img/79b00ced9b04a4ee2ce388ad20e3bf69.png)

REINFORCE 公式 – 作者提供的图片

其中 _R*t* 是从时间步 *t* 到游戏结束的累积奖励。

下面是一个 Python 实现：

```py
def compute_policy_gradient(policy_network, trajectories, gamma=0.99):
    policy_gradients = []
    for trajectory in trajectories:
        states, actions, rewards = trajectory
        discounted_rewards = compute_discounted_rewards(rewards, gamma)
        for t, (state, action, reward) in enumerate(zip(states, actions, discounted_rewards)):
            state_tensor = torch.tensor(state, dtype=torch.float32)
            action_tensor = torch.tensor(action, dtype=torch.int64)
            reward_tensor = torch.tensor(reward, dtype=torch.float32)

            log_prob = torch.log(policy_network(state_tensor)[action_tensor])
            policy_gradients.append(-log_prob * reward_tensor)

    return torch.stack(policy_gradients).sum()
```

在此代码中，我们遍历轨迹，这些轨迹是状态、动作和奖励的序列。对于每个状态-动作对，我们计算当前策略下动作的对数概率，并将其乘以折现奖励。负号确保我们最大化奖励。

## 4：从头实现策略梯度方法

现在是时候采取行动了！在本节中，我们将通过在 Python 中实现策略梯度方法来指导你。到结束时，你将了解如何使用 REINFORCE 算法构建和训练策略梯度模型。我们将使用 OpenAI Gym 的 MountainCar-v0 环境。该环境对商业用途免费。你可以在[OpenAI Gym GitHub 页面](https://github.com/openai/gym/blob/master/LICENSE.md)上找到有关许可证和使用权的更多详细信息。目标是驾驶汽车爬上陡峭的山坡。汽车可以加速向左、向右或完全不加速，目标是到达山顶。

你可以在这里找到完整的代码：

> [**Reinforcement-Learning/4. Polict Gradient Methods/main.py at main ·…**](https://github.com/cristianleoo/Reinforcement-Learning/blob/main/4.%20Polict%20Gradient%20Methods/main.py)

### 4.1：设置环境和超参数

首先，我们需要导入必要的库并设置我们的环境和超参数。

```py
import os
import pickle
import gym
from gym.wrappers.monitoring.video_recorder import VideoRecorder
import torch
import torch.nn as nn
import torch.optim as optim
import gc
import optuna

gc.enable()

# Configuration
TRAIN = True
FINETUNE = False
SAVE_MODEL = True  
SAVE_VIDEO = False  
RENDER_MODE = 'rgb_array' 

# Hyperparameters
TRAINING_EPISODES = 1000  
FINETUNE_TRIALS = 100  

# Default hyperparameters if not fine-tuning
GAMMA = 0.99
LEARNING_RATE = 1e-3
```

在这里，`gc.enable()`启用自动垃圾回收，以在训练期间有效地管理内存。

`TRAIN`, `FINETUNE`, `SAVE_MODEL`, 和 `SAVE_VIDEO` 控制是否进行训练、微调、保存模型和保存视频，分别。`RENDER_MODE` 指定环境的渲染模式。

`TRAINING_EPISODES` 和 `FINETUNE_TRIALS` 定义了训练和微调的回合数。

`GAMMA` 和 `LEARNING_RATE` 被设置为默认的超参数，用于折扣因子和学习率。

### 4.2: 定义策略网络

然后，我们创建一个神经网络来表示策略。该网络将使用一系列具有 ReLU 激活的全连接层将状态映射到动作概率。

```py
class PolicyNetwork(nn.Module):
    def __init__(self, state_dim, action_dim, device=torch.device('cpu')):
        super(PolicyNetwork, self).__init__()
        self.fc1 = nn.Linear(state_dim, 128)
        self.fc2 = nn.Linear(128, 128)
        self.fc3 = nn.Linear(128, action_dim)
        self.device = device
        self.to(device)
```

`__init__` 方法初始化网络的层。它包括三个全连接层：

+   `self.fc1`: 将输入状态维度映射到 128 个神经元。

+   `self.fc2`: 将 128 个神经元映射到另一个 128 个神经元。

+   `self.fc3`: 将 128 个神经元映射到动作维度。

`self.device` 设置计算设备（CPU 或 GPU）。`self.to(device)` 将模型移动到指定的设备。

```py
 def forward(self, x):
        x = torch.relu(self.fc1(x))
        x = torch.relu(self.fc2(x))
        return torch.softmax(self.fc3(x), dim=-1)
```

`forward` 方法定义了数据在网络中的流动方式。`x` 通过具有 ReLU 激活函数的层传递。输出层使用 softmax 函数将输出转换为概率。

### 4.3: 实现 REINFORCE 算法

REINFORCE 算法根据从采样轨迹获得的奖励更新策略。

```py
class REINFORCE:
    def __init__(self, env, policy_network, optimizer, model_path='model/model.pth', gamma=0.99):
        self.env = env
        self.policy_network = policy_network
        self.optimizer = optimizer
        self.model_path = model_path
        self.gamma = gamma

        if os.path.exists(os.path.dirname(self.model_path)):
            if os.path.isfile(self.model_path):
                self.policy_network.load_state_dict(torch.load(self.model_path))
                print("Loaded model from disk")
        else:
            os.makedirs(os.path.dirname(self.model_path))

    def train(self, num_episodes, save_model=SAVE_MODEL, save_video=SAVE_VIDEO):
        total_rewards = []

        if save_video:
            self.video = VideoRecorder(self.env, f'{os.path.dirname(__file__)}/training.mp4', enabled=True)

        for episode in range(num_episodes):
            state, _ = self.env.reset()
            done = False
            total_reward = 0
            log_probs = []
            rewards = []

            while not done:
                if RENDER_MODE == 'human':
                    self.env.render()

                if save_video:
                    self.video.capture_frame()

                state = torch.FloatTensor(state).unsqueeze(0).to(device)
                action_probs = self.policy_network(state)
                action = torch.multinomial(action_probs, 1).item()
                log_prob = torch.log(action_probs.squeeze(0)[action])
                log_probs.append(log_prob)

                next_state, reward, done, _, _ = self.env.step(action)
                rewards.append(reward)
                state = next_state
                total_reward += reward

            total_rewards.append(total_reward)
            self.update_policy(log_probs, rewards)

            print(f"Episode {episode}, Total Reward: {total_reward}")

            if episode % 5 == 0 and episode > 0:
                print(f"Episode {episode}, Average Reward: {sum(total_rewards) / len(total_rewards)}")
                if save_model:
                    torch.save(self.policy_network.state_dict(), self.model_path)
                    print("Saved model to disk")

            del log_probs, rewards, state, action_probs, action
            gc.collect()

        if save_model:
            torch.save(self.policy_network.state_dict(), self.model_path)
            print("Saved model to disk")

        if save_video:
            self.video.close()

        self.env.close()
        return sum(total_rewards) / len(total_rewards)

    def update_policy(self, log_probs, rewards):
        discounted_rewards = []
        for t in range(len(rewards)):
            Gt = sum(self.gamma ** i * rewards[t + i] for i in range(len(rewards) - t))
            discounted_rewards.append(Gt)

        discounted_rewards = torch.FloatTensor(discounted_rewards).to(device)
        discounted_rewards = (discounted_rewards - discounted_rewards.mean()) / (discounted_rewards.std() + 1e-9)

        policy_loss = []
        for log_prob, Gt in zip(log_probs, discounted_rewards):
            policy_loss.append(-log_prob * Gt)

        self.optimizer.zero_grad()
        policy_loss = torch.stack(policy_loss).sum()
        policy_loss.backward()
        self.optimizer.step()
```

**类初始化**

```py
 def __init__(self, env, policy_network, optimizer, model_path='model/model.pth', gamma=0.99):
        self.env = env
        self.policy_network = policy_network
        self.optimizer = optimizer
        self.model_path = model_path
        self.gamma = gamma
```

`__init__` 方法初始化环境、策略网络、优化器和模型路径。

+   `self.env`: 环境对象。

+   `self.policy_network`: 政策网络对象。

+   `self.optimizer`: 优化器对象。

+   `self.model_path`: 保存/加载模型的路径。

+   `self.gamma`: 未来奖励的折扣因子。

```py
 if os.path.exists(os.path.dirname(self.model_path)):
            if os.path.isfile(self.model_path):
                self.policy_network.load_state_dict(torch.load(self.model_path))
                print("Loaded model from disk")
        else:
            os.makedirs(os.path.dirname(self.model_path))
```

检查模型路径是否存在，如果存在则加载模型：

**训练方法**

```py
def train(self, num_episodes, save_model=SAVE_MODEL, save_video=SAVE_VIDEO):
        total_rewards = []

        if save_video:
            self.video = VideoRecorder(self.env, f'{os.path.dirname(__file__)}/training.mp4', enabled=True)

        for episode in range(num_episodes):
            state, _ = self.env.reset()
            done = False
            total_reward = 0
            log_probs = []
            rewards = []

            while not done:
                if RENDER_MODE == 'human':
                    self.env.render()

                if save_video:
                    self.video.capture_frame()

                state = torch.FloatTensor(state).unsqueeze(0).to(device)
                action_probs = self.policy_network(state)
                action = torch.multinomial(action_probs, 1).item()
                log_prob = torch.log(action_probs.squeeze(0)[action])
                log_probs.append(log_prob)

                next_state, reward, done, _, _ = self.env.step(action)
                rewards.append(reward)
                state = next_state
                total_reward += reward

            total_rewards.append(total_reward)
            self.update_policy(log_probs, rewards)

            print(f"Episode {episode}, Total Reward: {total_reward}")

            if episode % 5 == 0 and episode > 0:
                print(f"Episode {episode}, Average Reward: {sum(total_rewards) / len(total_rewards)}")
                if save_model:
                    torch.save(self.policy_network.state_dict(), self.model_path)
                    print("Saved model to disk")

            del log_probs, rewards, state, action_probs, action
            gc.collect()

        if save_model:
            torch.save(self.policy_network.state_dict(), self.model_path)
            print("Saved model to disk")

        if save_video:
            self.video.close()

        self.env.close()
        return sum(total_rewards) / len(total_rewards)
```

训练方法运行指定数量的回合的训练循环。它初始化一个空列表来存储每个回合的总奖励 `total_rewards = []`。此列表将存储每个回合的总奖励，有助于跟踪代理随时间的变化性能。

```py
if save_video:
        self.video = VideoRecorder(self.env, f'{os.path.dirname(__file__)}/training.mp4', enabled=True)
```

如果启用 `save_video`，则初始化一个 `VideoRecorder` 来记录训练过程。

```py
for episode in range(num_episodes):
        state, _ = self.env.reset()
        done = False
        total_reward = 0
        log_probs = []
        rewards = []
```

外部循环运行 `num_episodes` 次，表示训练代理的回合数。`state, _ = self.env.reset()` 将环境重置到每个新回合的初始状态。

这里：

+   `done = False`: 一个标志，表示一局是否完成。

+   `total_reward = 0`: 累积当前一局的总奖励。

+   `log_probs = []`: 存储采取的动作的对数概率的列表。

+   `rewards = []`: 存储收到的奖励的列表。

```py
 while not done:
            if RENDER_MODE == 'human':
                self.env.render()

            if save_video:
                self.video.capture_frame()

            state = torch.FloatTensor(state).unsqueeze(0).to(device)
            action_probs = self.policy_network(state)
            action = torch.multinomial(action_probs, 1).item()
            log_prob = torch.log(action_probs.squeeze(0)[action])
            log_probs.append(log_prob)

            next_state, reward, done, _, _ = self.env.step(action)
            rewards.append(reward)
            state = next_state
            total_reward += reward
```

内部循环继续进行，直到 `done` 为 `True`，表示一局的结束。

首先，`state = torch.FloatTensor(state).unsqueeze(0).to(device)` 将状态转换为 PyTorch 张量并将其移动到指定的设备（CPU 或 GPU）。`action_probs = self.policy_network(state)` 使用策略网络获取当前状态的动作概率。`action = torch.multinomial(action_probs, 1).item()` 从动作概率中采样一个动作。`log_prob = torch.log(action_probs.squeeze(0)[action])` 计算所选动作的对数概率。

然后，我们将对数概率和奖励追加到各自的列表中：`log_probs.append(log_prob)` 和 `rewards.append(reward)`。

接下来，`next_state, reward, done, _, _ = self.env.step(action)` 在环境中采取动作并观察下一个状态、奖励以及回合是否结束。

最后，我们使用以下方式更新状态和总奖励：

+   `state = next_state`，这会将当前状态更新为下一个状态。

+   `total_reward += reward`，这会累积当前回合的总奖励。

```py
 total_rewards.append(total_reward)
        self.update_policy(log_probs, rewards)

        print(f"Episode {episode}, Total Reward: {total_reward}")

        if episode % 5 == 0 and episode > 0:
            print(f"Episode {episode}, Average Reward: {sum(total_rewards) / len(total_rewards)}")
            if save_model:
                torch.save(self.policy_network.state_dict(), self.model_path)
                print("Saved model to disk")

        del log_probs, rewards, state, action_probs, action
        gc.collect()
```

在每个回合结束时，将当前回合的总奖励追加到 `total_rewards` 列表中：`total_rewards.append(total_reward)`。使用收集到的对数概率和奖励更新策略：`self.update_policy(log_probs, rewards)`。

每 5 个回合，打印平均奖励，如果 `save_model` 被启用，则保存模型。

最后，删除变量以释放内存，并执行垃圾回收：`del log_probs, rewards, state, action_probs, action` 和 `gc.collect()`。

```py
 if save_model:
        torch.save(self.policy_network.state_dict(), self.model_path)
        print("Saved model to disk")

    if save_video:
        self.video.close()

    self.env.close()
    return sum(total_rewards) / len(total_rewards)
```

训练结束时，如果 `save_model` 被启用，则保存模型。`torch.save(self.policy_network.state_dict(), self.model_path)` 将模型状态保存到磁盘。然后，返回所有回合的平均奖励。

**更新策略方法**`update_policy` 方法负责根据回合期间获得的奖励更新策略网络。这是通过使用 REINFORCE 算法实现的，该算法涉及计算折扣奖励、归一化它们，然后计算策略损失以更新网络参数。

```py
 def update_policy(self, log_probs, rewards):
        discounted_rewards = []
        for t in range(len(rewards)):
            Gt = sum(self.gamma ** i * rewards[t + i] for i in range(len(rewards) - t))
            discounted_rewards.append(Gt)

        discounted_rewards = torch.FloatTensor(discounted_rewards).to(device)
        discounted_rewards = (discounted_rewards - discounted_rewards.mean()) / (discounted_rewards.std() + 1e-9)

        policy_loss = []
        for log_prob, Gt in zip(log_probs, discounted_rewards):
            policy_loss.append(-log_prob * Gt)

        self.optimizer.zero_grad()
        policy_loss = torch.stack(policy_loss).sum()
        policy_loss.backward()
        self.optimizer.step()
```

`discounted_rewards = []` 初始化一个空列表以存储每个时间步的折扣奖励。

循环 `for t in range(len(rewards))` 遍历奖励列表中的每个时间步 `t`。对于每个时间步 `t`，使用公式计算折扣奖励 `Gt`：

![折扣奖励公式 - 图片由作者提供](img/b9a2d4791d9710bf4f202a84c8ecc32f.png)

折扣奖励公式 - 图片由作者提供

在这里，`self.gamma` 是折扣因子，`rewards[t + i]` 是从时间步 `t` 到回合结束的奖励。然后，计算出的折扣奖励 `Gt` 被追加到 `discounted_rewards` 列表中：`discounted_rewards.append(Gt)`。

```py
discounted_rewards = torch.FloatTensor(discounted_rewards).to(device)
discounted_rewards = (discounted_rewards - discounted_rewards.mean()) / (discounted_rewards.std() + 1e-9)
```

使用 `discounted_rewards = torch.FloatTensor(discounted_rewards).to(device)` 将折扣奖励列表转换为 PyTorch 张量并将其移动到指定的设备（CPU 或 GPU）。

折扣奖励使用以下公式进行归一化，使其均值为零，标准差为 1：

![折扣奖励归一化公式 - 作者图片](img/c8237dae884082c344b5c4690961194c.png)

折扣奖励归一化公式 – 作者图片

这种归一化有助于稳定训练。

```py
 policy_loss = []
    for log_prob, Gt in zip(log_probs, discounted_rewards):
        policy_loss.append(-log_prob * Gt)
```

`policy_loss = []`初始化一个空列表，用于存储每个时间步的策略损失。循环`for log_prob, Gt in zip(log_probs, discounted_rewards)`遍历每个对数概率及其对应的折扣奖励。

对于每个对数概率`log_prob`和折扣奖励`Gt`，损失计算为`-log_prob * Gt`，并将其附加到`policy_loss`列表中：`policy_loss.append(-log_prob * Gt)`。

```py
 self.optimizer.zero_grad()
    policy_loss = torch.stack(policy_loss).sum()
    policy_loss.backward()
    self.optimizer.step()
```

在反向传播之前，使用`self.optimizer.zero_grad()`将梯度置零。将策略损失的列表堆叠成一个单一的张量，并使用`policy_loss = torch.stack(policy_loss).sum()`进行求和。

然后，执行反向传播来计算策略损失相对于网络参数的梯度，使用`policy_loss.backward()`。

最后，使用`self.optimizer.step()`根据计算出的梯度更新网络参数。

### 4.4: 使用 Optuna 优化超参数

在这个实现中，我们使用 Optuna 来寻找强化学习模型的最佳超参数。Optuna 是一个旨在高效优化机器学习模型的自动超参数优化框架。

```py
class Optimizer:
    def __init__(self, env, policy_network, model_path, params_path='params.pkl'):
        self.env = env
        self.policy_network = policy_network
        self.model_path = model_path
        self.params_path = params_path

    def objective(self, trial, n_episodes=100):
        lr = trial.suggest_loguniform('lr', 1e-5, 1e-1)
        gamma = trial.suggest_uniform('gamma', 0.9, 0.999)
        optimizer = optim.Adam(self.policy_network.parameters(), lr=lr)
        trainer = REINFORCE(self.env, self.policy_network, optimizer, self.model_path, gamma=gamma)
        reward = trainer.train(n_episodes, save_model=False, save_video=False)
        return reward

    def optimize(self, n_trials=100, save_params=True):
        if not TRAIN and os.path.isfile(self.params_path):
            with open(self.params_path, 'rb') as f:
                best_params = pickle.load(f)
            print("Loaded parameters from disk")
        elif not FINETUNE:
            best_params = {'lr': LEARNING_RATE, 'gamma': GAMMA}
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

**类初始化**`Optimizer`类被设计用来优化策略网络的超参数。它接受环境、策略网络、模型路径和参数路径作为输入。

```py
class Optimizer:
    def __init__(self, env, policy_network, model_path, params_path='params.pkl'):
        self.env = env
        self.policy_network = policy_network
        self.model_path = model_path
        self.params_path = params_path
```

在这里：

+   `self.env`是代理操作的环境对象。

+   `self.policy_network`是表示策略的神经网络模型。

+   `self.model_path`是训练好的模型将被保存或从中加载的路径。

+   `self.params_path`是最佳超参数将被保存或从中加载的路径。

**目标方法**

`objective`方法定义了 Optuna 要优化的目标函数。它建议学习率和折扣因子的超参数，使用这些参数训练模型，并返回平均奖励。

```py
 def objective(self, trial, n_episodes=100):
        lr = trial.suggest_loguniform('lr', 1e-5, 1e-1)
        gamma = trial.suggest_uniform('gamma', 0.9, 0.999)
        optimizer = optim.Adam(self.policy_network.parameters(), lr=lr)
        trainer = REINFORCE(self.env, self.policy_network, optimizer, self.model_path, gamma=gamma)
        reward = trainer.train(n_episodes, save_model=False, save_video=False)
        return reward
```

`lr = trial.suggest_loguniform('lr', 1e-5, 1e-1)`建议一个学习率在[1e-5, 1e-1]的范围内。`loguniform`分布确保学习率在对数尺度上采样。

`gamma = trial.suggest_uniform('gamma', 0.9, 0.999)`建议一个折扣因子在[0.9, 0.999]的范围内。

`optimizer = optim.Adam(self.policy_network.parameters(), lr=lr)`使用建议的学习率初始化 Adam 优化器。

`trainer = REINFORCE(self.env, self.policy_network, optimizer, self.model_path, gamma=gamma)`创建一个具有建议超参数的 REINFORCE 训练器。

`reward = trainer.train(n_episodes, save_model=False, save_video=False)` 训练模型指定数量的回合，并返回平均奖励。

**优化方法**`optimize`方法运行指定数量的试验，确定最佳超参数，并可选择将它们保存到磁盘。

```py
 def optimize(self, n_trials=100, save_params=True):
        if not TRAIN and os.path.isfile(self.params_path):
            with open(self.params_path, 'rb') as f:
                best_params = pickle.load(f)
            print("Loaded parameters from disk")
        elif not FINETUNE:
            best_params = {'lr': LEARNING_RATE, 'gamma': GAMMA}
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

如果需要微调，使用 Optuna 优化超参数：

```py
 print("Optimizing hyperparameters")
    study = optuna.create_study(direction='maximize')
    study.optimize(self.objective, n_trials=n_trials)
    best_params = study.best_params
```

`study = optuna.create_study(direction='maximize')` 创建一个 Optuna 研究以最大化目标函数。

`study.optimize(self.objective, n_trials=n_trials)` 运行指定数量的试验的优化过程。

### 4.5: 运行训练过程

让我们逐步了解初始化环境、策略网络和优化器，然后使用 REINFORCE 算法开始训练过程。

```py
env = gym.make('MountainCar-v0', render_mode=RENDER_MODE)  
state_dim = env.observation_space.shape[0]
action_dim = env.action_space.n
```

`env = gym.make('MountainCar-v0', render_mode=RENDER_MODE)` 从 OpenAI Gym 初始化 MountainCar-v0 环境。`render_mode`参数指定环境应该如何渲染。

`state_dim = env.observation_space.shape[0]` 获取状态空间的维度。对于 MountainCar 环境，这是状态表示中的特征数量。

`action_dim = env.action_space.n` 获取动作空间中可能动作的数量。对于 MountainCar 环境，这是代理可以采取的离散动作的数量。

```py
device = torch.device('cuda' if torch.cuda.is_available() else 'mps')
```

`device = torch.device('cuda' if torch.cuda.is_available() else 'mps')` 将设备设置为 CUDA，如果可用；否则，使用 MPS（Metal Performance Shaders）用于 MacOS。

```py
policy_network = PolicyNetwork(state_dim, action_dim, device=device)
```

`policy_network = PolicyNetwork(state_dim, action_dim, device=device)` 使用指定的状态和动作维度初始化策略网络，并将其分配给配置的设备（CPU 或 GPU）。`PolicyNetwork`类定义了用于表示策略的神经网络的架构。

```py
optimizer = Optimizer(env, policy_network, f'{os.path.dirname(__file__)}/model/model.pth', f'{os.path.dirname(__file__)}/model/params.pkl')
```

在这里，我们使用环境、策略网络、模型路径和参数路径初始化`Optimizer`类。`Optimizer`类负责使用 Optuna 优化策略网络的超参数。

```py
trainer = REINFORCE(env, policy_network, optimizer, f'{os.path.dirname(__file__)}/model/model.pth', gamma=best_params['gamma'])
```

它使用环境、策略网络、优化器、模型路径和优化过程中找到的最佳折扣因子初始化 REINFORCE 训练器。`REINFORCE`类使用 REINFORCE 算法处理训练过程。

```py
trainer.train(TRAINING_EPISODES, save_model=SAVE_MODEL, save_video=SAVE_VIDEO)
```

此方法训练策略网络，如果启用了`SAVE_MODEL`，则保存模型，如果启用了`SAVE_VIDEO`，则可选地记录训练过程。

现在开始训练模型。我建议至少训练 10,000 个 epoch，使用默认参数。你将注意到模型在开始时表现非常糟糕，但随着时间的推移会不断改进。经过 10,000 个 epoch 后，结果应该类似于这个：

![](img/3af16459198551c912c09c25920a4109.png)

现在轮到你了，接过缰绳，改进模型。深入代码，让它成为你自己的。调整超参数，尝试不同的模型架构，看看你能将其性能提升到何种程度。只要有一点创造力和坚持不懈，你就能让这艘穿梭机平稳着陆，指日可待！

## 5: 结论

在这篇文章中，我们探讨了强化学习中策略梯度方法的复杂性，这是一种强大的方法，通过直接优化策略来训练智能体以做出最优决策。通过深入研究其理论基础和实际应用，我们提供了一份全面指南，帮助理解和应用这些方法。

强化学习，尤其是通过策略梯度方法，为创建能够从与环境交互中学习的智能体开辟了广阔的可能性。随着你继续实验和改进你的模型，请记住，成功的秘诀往往在于细节——网络设计的精心设计、奖励塑造的深思熟虑以及超参数调整的细致入微。

## 参考文献

1.  [数据科学之路](https://medium.com/towards-data-science/the-math-behind-neural-networks-a34a51b93873) (2024)。神经网络背后的数学。

1.  [数据科学之路](https://medium.com/towards-data-science/the-math-behind-recurrent-neural-networks-2de4e0098ab8) (2024)。循环神经网络背后的数学。

1.  [数据科学之路](https://medium.com/towards-data-science/the-math-behind-convolutional-neural-networks-6aed775df076) (2024)。卷积神经网络背后的数学。

1.  [数据科学之路](https://medium.com/towards-data-science/the-math-behind-lstm-9069b835289d) (2024)。LSTM 背后的数学。

1.  威廉姆斯，R. J. (1992)。*简单统计梯度跟随算法用于连接主义强化学习*。机器学习，8(3–4)，229–256。

1.  西尔弗，D.，利弗，G.，赫斯，N.，德格里斯，T.，维斯特拉，D.，& 丽德米勒，M. (2014)。*确定性策略梯度算法*。在*国际机器学习会议*（第 387–395 页）。PMLR。

1.  布罗克曼，G.，陈，V.，彼得森，L.，施奈德，J.，舒尔曼，J.，唐，J.，& 扎雷姆巴，W. (2016)。*OpenAI Gym*。arXiv 预印本 arXiv:1606.01540。
