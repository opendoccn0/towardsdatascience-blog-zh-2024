# 强化学习 101：构建强化学习代理

> 原文：[`towardsdatascience.com/reinforcement-learning-101-building-a-rl-agent-0431984ba178`](https://towardsdatascience.com/reinforcement-learning-101-building-a-rl-agent-0431984ba178)

![由 DALL-E 生成的图像](img/550de6ae3a965b6cc0e14a260f5ae69c.png)

由 DALL-E 生成的图像

强化学习（RL）作为人工智能领域的一个关键元素，以其独特的教学方法而闻名，即通过机器在环境中的自身经验来教授机器做出决策。在这篇文章中，我们将深入探讨是什么让强化学习如此吸引人。我们将分解其核心概念，突出其广泛的应用范围，解码其数学原理，并指导你从头开始构建它。

* * *

**索引**

**· 强化学习简介** ∘ 什么是强化学习？ ∘ 它是如何工作的？

**· 强化学习框架** ∘ 状态 ∘ 动作 ∘ 奖励

**· 关于[剧集和策略的概念](https://wiki.example.org/the_concept_of_episodes_and_policy) ∘ 剧集 ∘ 策略**

**· 强化学习问题的数学公式** ∘ 目标函数 ∘ 回报（累积奖励） ∘ 折扣

**· 构建强化学习环境**

**· 下一步** ∘ 当前局限性 ∘ 拓展视野：未来的道路

**· 结论**

* * *

## 强化学习简介

### 什么是强化学习？

![由 DALL-E 生成的图像](img/2a1a6ee08758209d65ad85d7a9f4f14d.png)

由 DALL-E 生成的图像

强化学习，或 RL，是人工智能领域的一个分支，专注于教授机器做出明智的选择。将其想象成训练狗的过程。你通过给予奖励来鼓励你喜欢的行为，随着时间的推移，狗——或者在这个案例中，是一个计算机程序——会找出哪些动作能得到最佳结果。但我们的奖励不是美味的零食，而是数值奖励，机器的目标是尽可能获得高分。

现在，你的狗可能不是棋类游戏的冠军，但强化学习可以战胜世界冠军。以谷歌的 DeepMind 推出的 AlphaGo 为例。这款由强化学习驱动的软件与围棋顶尖选手李世石对弈，并在 2016 年取得了胜利。AlphaGo 通过与人机和计算机对手进行大量游戏，每次游戏都在学习和改进。

但强化学习不仅仅是用来打败游戏冠军。它也在机器人领域掀起波澜，帮助机器人学习那些难以直接编码的任务，比如抓取和移动物体。它还背后支撑着你在 Netflix 和 Spotify 等平台上收到的个性化推荐，调整其建议以匹配你的喜好。

### 它是如何工作的？

强化学习（RL）的核心在于代理（即你或算法）与其环境之间的这种动态关系。想象一下：你正在玩一个电子游戏。你是代理，游戏的世界是环境，你的任务是尽可能多地获得分数。游戏中的每一刻都是做出行动的机会，根据你的行动，游戏会抛出一个新的场景，也许还有一些奖励（比如捡到硬币或击败敌人获得的分数）。

这种给予与接受的过程会持续进行，随着时间推移，代理（无论是你还是算法）会找出哪些行动能带来最多的奖励。这完全是关于试错，机器会慢慢地但确定地发现最佳的游戏计划或策略，以实现其目标。

强化学习与其他机器学习方法（如监督学习，其中模型从一组已经具有正确答案的数据中学习，或无监督学习，它完全关于在数据中寻找模式而不需要明确的指令）略有不同。在强化学习中，没有作弊表。代理完全通过其冒险——做出选择，看到结果，并从中学习——来学习。

这篇文章只是我们“强化学习 101”系列的开始。我们将分解强化学习的基本概念，从基本思想到驱动一些最复杂 AI 的复杂算法。而且，这里是最有趣的部分：你将有机会在 Python 中尝试编码这些概念，从我们的第一篇文章开始。所以，无论你是学生、开发者，还是对 AI 着迷的人，这个系列都将为你提供进入令人兴奋的强化学习领域的工具和知识。

让我们开始吧！

## 强化学习框架

让我们深入到强化学习的核心，这里的一切都围绕着代理与其环境之间的交互。这种关系完全是一个动作、状态和奖励的循环，帮助代理随着时间的推移学习最佳的行动方式。以下是这些关键要素的简单分解：

### 状态

> 状态代表环境的当前情况或配置。

状态是环境在任何给定时刻的快照。它是决策的背景。在电子游戏中，一个状态可能显示屏幕上所有玩家和物体的位置。状态可以从简单的如机器人网格上的位置，到复杂的如描述任何时刻股票市场的众多因素。

从数学上讲，我们通常将状态表示为 *s* ∈ *S*，其中 *S* 是所有可能状态的集合。状态可以是离散的（如角色在网格上的位置）或连续的（如汽车的速度和位置）。

为了使这更清晰，想象一个简单的 5×5 网格。在这里，状态表示智能体在网格上的位置，用坐标 (x,y) 标记，其中 x 表示行，y 表示列。在 5×5 的网格中，有 25 个可能的位置，从左上角 (0,0) 到右下角 (4,4)，包括两者之间的所有位置。

假设智能体的任务是导航从起始点到目标点，途中避开障碍物。想象这个网格：起始点是一个位于左上角的黄色方块，目标点是一个位于右下角的光灰色方块，障碍物用粉色方块表示。

![网格环境 - 作者提供的图片](img/04a7321f4c15a3752bedbc879b1035d7.png)

网格环境 – 作者提供的图片

在一些设置场景的代码中，我们会定义网格的大小（5×5）、起始点（0,0）、目标点（4,4）以及任何障碍物。智能体的当前状态从起始点开始，我们添加一些障碍物以增加挑战。

```py
class GridWorld:
    def __init__(self, width: int = 5, height: int = 5, start: tuple = (0, 0), goal: tuple = (4, 4), obstacles: list = None):
        self.width = width
        self.height = height
        self.start = np.array(start)
        self.goal = np.array(goal)
        self.obstacles = [np.array(obstacle) for obstacle in obstacles] if obstacles else []
        self.state = self.start
```

下面是一个代码示例，展示了这种设置可能的样子。我们将网格设置为 5×5，起始点在 (0,0)，目标点在 (4,4)。我们用 `self.state` 跟踪智能体的当前位置，从起始点开始。我们还添加障碍物以增加复杂性。

如果这段代码现在看起来有点多，不用担心！稍后我们会深入一个详细的例子，让一切变得清晰易懂。

### **行动**

> 行动是智能体可以改变状态的选择。

行动是智能体可以执行以改变其当前状态的操作。如果我们继续使用视频游戏示例，行动可能包括左右移动、跳跃或执行特定操作，如射击。智能体在任何时刻可以采取的所有行动的集合称为行动空间。这个空间可以是离散的，意味着有固定数量的行动，或者连续的，其中行动可以在一个范围内变化。

用数学术语，我们表示一个行动为 *a* ∈ *A*(*s*)，其中 *A* 代表行动空间，*A*(*s*) 是状态 *s* 中所有可能行动的集合。行动可以是离散的或连续的，就像状态一样。

回到我们更简单的网格示例，让我们定义我们的可能移动：

```py
action_effects = {'up': (-1, 0), 'down': (1, 0), 'left': (0, -1), 'right': (0, 1)}
```

每个行动都由一个表示位置变化的元组表示。所以，要从起始点 (0,0) 向下移动到 (1,0)，就调整一行。要向右移动，就从 (1,0) 移动到 (1,1)，通过改变一列。要从一个状态过渡到下一个状态，我们只需将行动的效果添加到当前位置。

然而，我们的网格世界有边界和障碍物需要考虑，所以我们必须确保我们的移动不会使我们越界或陷入麻烦。以下是我们的处理方式：

```py
# Check for boundaries and obstacles
if 0 <= next_state[0] < self.height and 0 <= next_state[1] < self.width and next_state not in self.obstacles:
    self.state = next_state
```

这段代码检查下一步移动是否使我们保持在网格内并避开障碍物。如果可以，智能体可以前往下一个位置。

因此，行动都是关于移动和导航环境，考虑可能性和由于我们的网格世界布局和规则而不可行的限制。

### 奖励

> 奖励是智能体在采取行动后从环境中获得的即时反馈。

奖励是智能体在采取行动后从环境中获得的即时反馈。想想看，它们就像显示动作是否有益的分数。智能体的主要目标是随着时间的推移收集尽可能多的分数，这意味着它必须考虑其行动的短期收益和长期影响。就像我们之前提到的狗训练类比一样，当狗做了一件好事，我们给它奖励；如果不这样做，可能会有轻微的责备。这个想法在强化学习中几乎是基本原理。

从数学上讲，我们描述一个来自在状态 *s* 中执行动作 *a* 并移动到新状态 *s*′ 的奖励为 *R*(*s*, *a*, *s*′)。奖励可以是正面的（如奖励）或负面的（更像是温和的责备），并且对于帮助智能体学习最佳行动至关重要。

在我们的网格世界场景中，我们希望如果智能体达到目标，就给它一个大大的赞。由于我们重视效率，我们将对它每做出的一次未成功的移动扣除分数。在代码中，我们将设置一个类似这样的奖励系统：

```py
reward = 100 if (self.state == self.goal).all() else -1
```

这意味着智能体在达到目标时获得 100 分，但每走一步未达到目标就扣除一分。这是一个简单的方法来鼓励我们的智能体找到到达目标的最快路线。

## 剧集和策略的概念

理解剧集和策略是理解强化学习（RL）环境中智能体如何学习和决定做什么的关键。让我们深入探讨这些概念：

### 剧集

> 强化学习中的剧集是一系列步骤，从初始状态开始，到达到终端状态结束。

将强化学习中的剧集想象为一次完整的活动运行，从初始点开始，到达到特定目标或满足停止条件结束。在剧集期间，智能体经历一系列步骤：它检查当前情况（状态），根据其策略（策略）做出移动（行动），然后从环境中获得反馈（奖励）和新的情况（下一个状态）。剧集将智能体的经验打包在任务有明确开始和结束的场景中。

在一款视频游戏中，一个剧集可能是一个级别的挑战，从级别开始，到玩家获胜或生命耗尽结束。

在金融交易中，一个剧集可以被视为一个交易日，从市场开盘开始，到收盘结束。

剧集是有用的，因为它们让我们能够衡量不同的策略（策略）在一段时间内的工作效果，并有助于从完整经验中学习。这种设置给智能体提供了重新开始、应用所学知识并在类似条件下尝试新策略的机会。

从数学上讲，你可以将剧集视为一系列时刻：

![一系列时刻 – 作者图片](img/ccfb833f65b1c8d6e66a61dc2b742cf9.png)

一系列时刻 – 作者图片

其中：

+   *st* 是时间 *t* 时的状态

+   *at* 是时间 *t* 时采取的动作

+   *rt+1* 是在动作 *at* 之后收到的奖励

+   *T* 标记了剧集的结束

这个序列有助于跟踪整个剧集中的动作、状态和奖励的流动，为学习和改进策略提供了一个框架。

### 策略

> 策略是强化学习智能体在各个状态下决定采取哪些行动的策略。

在强化学习（RL）的世界里，策略本质上是一个智能体在不同情况下决定其行动的作战计划。它就像一本指南，概述了面对各种场景时应采取哪些行动。策略可以分为两种类型：**确定性**和**随机性**。

**确定性策略**确定性策略非常直接：对于任何特定情况，它都会告诉智能体确切应该做什么。如果你发现自己处于状态 *s*，策略有一个预定义的动作 *a* 准备执行。这种策略总是为给定状态选择相同的动作，使其可预测。你可以将确定性策略视为一个直接将状态与其对应动作链接起来的函数：

![确定性策略公式 – 作者图片](img/e405f830507e2c55b6ae3d45b1a499ba.png)

确定性策略公式 – 作者图片

其中 *a* 是智能体处于状态 *s* 时选择的行为。

**随机性策略**从另一方面来看，随机性策略为混合增加了不确定性。它不是选择一个单一的动作，而是在给定状态下提供一组选择可用动作的概率。这种随机性对于探索环境至关重要，尤其是在智能体仍在尝试找出哪些动作最有效时。随机性策略通常表示为给定状态 *s* 的动作概率分布，用 *π*(*a* ∣ *s*) 表示，表示在状态 *s* 时选择动作 *a* 的可能性：

![随机性策略公式 – 作者图片](img/47e87e8e957401acbab81f9f7d9ffb7b.png)

随机性策略公式 – 作者图片

其中 *P* 表示概率。

强化学习的最终目标是揭示最优策略，这种策略在时间上最大化总期望奖励。在探索新动作和利用已知有利动作之间找到平衡是关键。最优策略的概念与价值函数概念紧密相关，它根据策略评估每个状态或动作-状态配对的预期奖励（或回报）。这种探索和利用的旅程帮助智能体学习最佳路径，以实现最高的累积奖励。

## 强化学习问题的数学公式

强化学习问题在数学上的设置是理解智能体如何学习做出明智决策以最大化其奖励的关键。这个设置涉及几个主要思想：目标函数、回报（或累积奖励）、折现以及整体优化目标。让我们深入探讨这些概念：

### 目标函数

强化学习（RL）的核心是目标函数，这是智能体通过与环境的交互试图达到的目标。简单来说，智能体希望收集尽可能多的奖励。我们使用期望回报来衡量这个目标，这是智能体认为从某个点开始并遵循特定游戏计划或策略可以得到的所有奖励的总和。

### 回报（累积奖励）

“回报”是指智能体收集的总奖励，无论是单次（一个单独的剧集）还是在一个更长的时期内。你可以将其视为智能体的得分，其中它每一步的行动要么得分要么失分，这取决于结果的好坏。如果我们暂时不考虑折现，回报就是从每个步骤 *t* 到剧集结束的所有奖励的总和：

![回报公式 – 图片由作者提供](img/304d76928b85ed63dfe4c7574619950e.png)

回报公式 – 图片由作者提供

在这里，*Rt* 代表在时间 *t* 获得的奖励，而 *T* 标记了游戏的结束。

### 折现

在强化学习中，并非每个奖励都被视为同等重要。我们更倾向于尽早而不是晚些时候获得奖励，这就是折现发挥作用的地方。折现通过折现因子 *γ* 减少未来奖励的价值，*γ* 是一个介于 0 和 1 之间的数字。折现回报公式看起来是这样的：

![折现公式 – 图片由作者提供](img/63e07bbad1864ebb21a6aeafd0179071.png)

折现公式 – 图片由作者提供

这种方法可以防止智能体的得分无限增长，尤其是在我们考虑无限场景时。它还鼓励智能体优先考虑能够更快获得奖励的动作，平衡了追求即时与未来收益。

## 构建强化学习环境

现在，让我们回顾一下之前提到的网格示例，编写一段代码来实现一个在环境中导航并达到目标的智能体。让我们构建一个简单的网格世界环境，为我们的智能体概述一个导航策略，并启动一个模拟来观察一切行动。

让我们先展示所有代码，然后再对其进行分解。

```py
import numpy as np
import matplotlib.pyplot as plt
import logging
logging.basicConfig(level=logging.INFO)

class GridWorld:
    """
    GridWorld environment for navigation.

    Args:
    - width: Width of the grid
    - height: Height of the grid
    - start: Start position of the agent
    - goal: Goal position of the agent
    - obstacles: List of obstacles in the grid

    Methods:
    - reset: Reset the environment to the start state
    - is_valid_state: Check if the given state is valid
    - step: Take a step in the environment
    """
    def __init__(self, width: int = 5, height: int = 5, start: tuple = (0, 0), goal: tuple = (4, 4), obstacles: list = None):
        self.width = width
        self.height = height
        self.start = np.array(start)
        self.goal = np.array(goal)
        self.obstacles = [np.array(obstacle) for obstacle in obstacles] if obstacles else []
        self.state = self.start
        self.actions = {'up': np.array([-1, 0]), 'down': np.array([1, 0]), 'left': np.array([0, -1]), 'right': np.array([0, 1])}

    def reset(self):
        """ 
        Reset the environment to the start state

        Returns:
        - Start state of the environment
        """
        self.state = self.start
        return self.state

    def is_valid_state(self, state):
        """
        Check if the given state is valid

        Args:
        - state: State to be checked

        Returns:
        - True if the state is valid, False otherwise
        """
        return 0 <= state[0] < self.height and 0 <= state[1] < self.width and all((state != obstacle).any() for obstacle in self.obstacles)

    def step(self, action: str):
        """
        Take a step in the environment

        Args:
        - action: Action to be taken

        Returns:
        - Next state, reward, done
        """
        next_state = self.state + self.actions[action]
        if self.is_valid_state(next_state):
            self.state = next_state
        reward = 100 if (self.state == self.goal).all() else -1
        done = (self.state == self.goal).all()
        return self.state, reward, done

def navigation_policy(state: np.array, goal: np.array, obstacles: list):
    """
    Policy for navigating the agent in the grid world environment

    Args:
    - state: Current state of the agent
    - goal: Goal state of the agent
    - obstacles: List of obstacles in the environment

    Returns:
    - Action to be taken by the agent
    """
    actions = ['up', 'down', 'left', 'right']
    valid_actions = {}
    for action in actions:
        next_state = state + env.actions[action]
        if env.is_valid_state(next_state):
            valid_actions[action] = np.sum(np.abs(next_state - goal))
    return min(valid_actions, key=valid_actions.get) if valid_actions else None

def run_simulation_with_policy(env: GridWorld, policy):
    """
    Run the simulation with the given policy

    Args:
    - env: GridWorld environment
    - policy: Policy to be used for navigation
    """
    state = env.reset()
    done = False
    logging.info(f"Start State: {state}, Goal: {env.goal}, Obstacles: {env.obstacles}")
    while not done:
        # Visualization
        grid = np.zeros((env.height, env.width))
        grid[tuple(state)] = 1  # current state
        grid[tuple(env.goal)] = 2  # goal
        for obstacle in env.obstacles:
            grid[tuple(obstacle)] = -1  # obstacles

        plt.imshow(grid, cmap='Pastel1')
        plt.show()

        action = policy(state, env.goal, env.obstacles)
        if action is None:
            logging.info("No valid actions available, agent is stuck.")
            break
        next_state, reward, done = env.step(action)
        logging.info(f"State: {state} -> Action: {action} -> Next State: {next_state}, Reward: {reward}")
        state = next_state
        if done:
            logging.info("Goal reached!")

# Define obstacles in the environment
obstacles = [(1, 1), (1, 2), (2, 1), (3, 3)]

# Create the environment with obstacles
env = GridWorld(obstacles=obstacles)

# Run the simulation
run_simulation_with_policy(env, navigation_policy)
```

完整代码链接：

> [**Reinforcement-Learning/Tutorial 1 – 构建你的第一个强化学习智能体/demo.ipynb 在 main ·…**](https://github.com/cristianleoo/Reinforcement-Learning/blob/main/Tutorial%201%20-%20Building%20your%20first%20RL%20Agent/demo.ipynb)

**GridWorld 类**

```py
class GridWorld:
    def __init__(self, width: int = 5, height: int = 5, start: tuple = (0, 0), goal: tuple = (4, 4), obstacles: list = None):
        self.width = width
        self.height = height
        self.start = np.array(start)
        self.goal = np.array(goal)
        self.obstacles = [np.array(obstacle) for obstacle in obstacles] if obstacles else []
        self.state = self.start
        self.actions = {'up': np.array([-1, 0]), 'down': np.array([1, 0]), 'left': np.array([0, -1]), 'right': np.array([0, 1])}
```

此类初始化一个具有指定 `width` 和 `height` 的网格环境，智能体的 `start` 位置，要达到的 `goal` 位置，以及 `obstacles` 列表。请注意，障碍物是一个元组的列表，其中每个元组代表每个障碍物的位置。

在这里，`self.actions` 定义了可能的移动（上、下、左、右）作为将修改智能体位置的向量。

```py
def reset(self):
    self.state = self.start
    return self.state
```

`reset()` 方法将智能体的状态重置到起始位置。这在我们需要多次训练智能体时很有用，每次完成达到某种状态后，智能体将从头开始。

```py
def is_valid_state(self, state):
    return 0 <= state[0] < self.height and 0 <= state[1] < self.width and all((state != obstacle).any() for obstacle in self.obstacles)
```

`is_valid_state(state)` 检查给定状态是否在网格边界内且不是障碍物。

```py
def step(self, action: str):
    next_state = self.state + self.actions[action]
    if self.is_valid_state(next_state):
        self.state = next_state
    reward = 100 if (self.state == self.goal).all() else -1
    done = (self.state == self.goal).all()
    return self.state, reward, done
```

`step(action: str)` 如果动作有效，则根据动作移动智能体，更新状态，计算奖励，并检查是否达到目标。

**导航策略函数**

```py
def navigation_policy(state: np.array, goal: np.array, obstacles: list):
    actions = ['up', 'down', 'left', 'right']
    valid_actions = {}
    for action in actions:
        next_state = state + env.actions[action]
        if env.is_valid_state(next_state):
            valid_actions[action] = np.sum(np.abs(next_state - goal))
    return min(valid_actions, key=valid_actions.get) if valid_actions else None
```

定义了一个简单的策略，根据最小化到目标距离的同时仅考虑有效动作来决定下一个动作。实际上，对于每个有效动作，我们计算新状态与目标之间的距离，然后选择最小化距离的动作。请注意，计算距离的函数对于性能良好的强化学习智能体至关重要。在这种情况下，我们使用曼哈顿距离计算，但这可能不是不同和更复杂场景的最佳选择。

**模拟函数**

```py
def run_simulation_with_policy(env: GridWorld, policy):
    state = env.reset()
    done = False
    logging.info(f"Start State: {state}, Goal: {env.goal}, Obstacles: {env.obstacles}")
    while not done:
        # Visualization
        grid = np.zeros((env.height, env.width))
        grid[tuple(state)] = 1  # current state
        grid[tuple(env.goal)] = 2  # goal
        for obstacle in env.obstacles:
            grid[tuple(obstacle)] = -1  # obstacles

        plt.imshow(grid, cmap='Pastel1')
        plt.show()

        action = policy(state, env.goal, env.obstacles)
        if action is None:
            logging.info("No valid actions available, agent is stuck.")
            break
        next_state, reward, done = env.step(action)
        logging.info(f"State: {state} -> Action: {action} -> Next State: {next_state}, Reward: {reward}")
        state = next_state
        if done:
            logging.info("Goal reached!")
```

`run_simulation_with_policy(env: GridWorld, policy)` 重置环境并迭代应用导航策略以将智能体移动到目标。它在每一步可视化网格和智能体的进度。

模拟运行直到达到目标或没有有效的动作可用（智能体被困住）。

**运行模拟**

```py
# Define obstacles in the environment
obstacles = [(1, 1), (1, 2), (2, 1), (3, 3)]

# Create the environment with obstacles
env = GridWorld(obstacles=obstacles)

# Run the simulation
run_simulation_with_policy(env, navigation_policy)
```

模拟使用 `run_simulation_with_policy` 运行，应用定义的导航策略来引导智能体。

![智能体向目标移动 - 作者提供的 GIF](img/3d86d647c3df5b78aee29f752a9608a8.png)

智能体向目标移动 - 作者提供的 GIF

通过开发这个强化学习环境及其模拟，你可以亲自了解智能体导航和决策的基础，这是强化学习领域的基础概念。

## 下一步

随着我们深入强化学习（RL）的世界，了解我们目前所处的位置非常重要。以下是我们当前方法缺乏的内容以及我们弥合这些差距的计划：

### 当前不足

**静态环境** 我们在固定网格世界中运行模拟，障碍物和目标保持不变。这种设置不会用新的或不断发展的障碍物挑战智能体，限制了其适应或策略化超出基本层面的需求。

**基本导航策略** 我们实现的策略相当基础，仅关注障碍物规避和目标达成。它缺乏更复杂决策或从与环境的过去交互中学习所需的深度。

**没有学习机制** 目前，我们的智能体不会从其经验中学习。它对即时奖励做出反应，而不根据过去的动作改进其方法，错过了强化学习的本质：随着时间的推移学习和改进。

**缺乏 MDP 框架** 我们当前模型没有明确利用马尔可夫决策过程（MDP）框架。MDP 对于理解状态转换、动作和奖励的动态至关重要，是 Q 学习等高级学习算法的基础。

### 扩展视野：前路漫漫

认识到这些限制是增强我们强化学习探索的第一步。以下是我们在下一篇文章中计划解决的问题：

**动态环境** 我们将升级我们的网格世界，引入随时间变化的因素，如移动障碍物或变化的奖励。这将迫使智能体不断调整其策略，提供更丰富、更复杂的学习体验。

**实现 Q 学习** 为了让我们的智能体能够学习和进化，我们将引入 Q 学习。这个算法是一个变革者，使智能体能够根据过去动作的结果积累知识和完善其策略。

**探索马尔可夫决策过程** 深入研究马尔可夫决策过程（MDP）将为我们的模拟提供一个坚实的理论基础。理解 MDP 对于掌握不确定环境中的决策、评估和改进策略，以及 Q 学习等算法如何融入这个框架至关重要。

**复杂算法和策略** 在 Q 学习和 MDP 的基础上，我们将探索更复杂的算法和策略。这种进步不仅将提升智能体的智能，也将提高其在动态和具有挑战性的网格世界中导航的熟练度。

通过解决这些领域，我们旨在在我们的强化学习之旅中解锁新的复杂性和学习层次。接下来的步骤将把我们的简单智能体转变为能够做出明智决策、适应不断变化的环境并从其经验中持续学习的智能体。

## 结论

在简单网格世界中对强化学习（RL）的核心概念进行初步探索后，很明显我们只是触及了可能性的表面。这篇文章已经奠定了基础，展示了我们方法的前景和当前的限制。我们静态设置的简单性和基本导航策略突出了需要进一步发展的关键领域。

* * *

你已经看到了文章的结尾。恭喜！希望你喜欢这篇文章。如果你喜欢，请考虑点赞并关注我，因为我将定期发布类似的文章。就像每个新系列的开始一样，这篇文章可能并不完美，但有了你的反馈，它可以得到极大的改进。所以，告诉我你对它的看法，你希望看到更多或更少的内容。
