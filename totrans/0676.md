# 介绍马尔可夫决策过程，设置体育馆环境并通过动态规划方法解决它们

> 原文：[`towardsdatascience.com/introducing-markov-decision-processes-setting-up-gymnasium-environments-and-solving-them-via-e806c36dc04f`](https://towardsdatascience.com/introducing-markov-decision-processes-setting-up-gymnasium-environments-and-solving-them-via-e806c36dc04f)

在 [上一篇文章](https://medium.com/towards-data-science/introduction-to-reinforcement-learning-and-solving-the-multi-armed-bandit-problem-e4ae74904e77) 中，我们开始了一系列关于强化学习（RL）的文章，遵循 Sutton 的杰出著作 [1]。在那篇文章中，我们介绍了 RL 的一般概念，并讨论了多臂老虎机作为 *非关联* 玩具问题。

在这里，我们将在此基础上构建——但会大大超越。特别是，我们将介绍我们的第一个 *关联* 问题，这可能会让许多读者感觉更像是“真实”的 RL——并介绍一种简单但通用的解决方案技术。此外，我们将介绍 Gymnasium [2]，这是一个强大的库，提供了多种环境（例如 Atari 或 MuJoCo 游戏），并允许我们快速实验解决它们。

![Adarsh Kummur 在 Unsplash 上的照片](img/c40d8266b08c9c147cd6ad052d0dc89d.png)

[Adarsh Kummur](https://unsplash.com/@akummur?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/wilted-tree-during-daytime-zThTy8rPPsY?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 上的照片

之前提到的关联设置是强化学习中的“标准”：与之前引入的非关联设置不同，那里只有一个状态，我们只需要决定采取什么行动，而在这里我们有多个状态——并且对于每个状态，我们可能决定采取不同的最佳行动。

尤其是在这篇文章中，我们将讨论：

+   马尔可夫决策过程（MDPs）用于形式化强化学习问题

+   Gymnasium 库

+   以及 Sutton 给出的第一个解决方案，即动态规划（DP）

完整的代码可以在 [github](https://github.com/hermanmichaels/rl_book) 上找到。

话虽如此，让我们深入探讨吧！

## MDPs

在本节中，我们将介绍 [马尔可夫决策过程](https://en.wikipedia.org/wiki/Markov_decision_process)，这是强化学习领域中的一个关键概念。MDPs 是建模顺序决策的框架。重要的术语包括代理和环境，以及状态、行动和奖励。在 MDP 的视角中，我们希望建模和控制一个在环境中移动的代理。在每个时间步，代理处于某个状态，可以选择执行几个可用的行动之一。根据状态和行动，代理将结束于一个新的状态（这可能包括随机性）——并观察到奖励。Sutton 将这种关系可视化如下：

![图片来自 [1]](../Images/6aab71c012e791b89bc9ebccee55181d.png)

图片来自 [1]

从数学上讲，一个 MDP 是一个 4 元组 `(S, A, P, R)`：

+   `S`和`A`表示可用的状态

+   `P`是转移函数：

![图片来自[1]](../Images/6ecf3fb69e96c666beb633b74337e91a.png)

图片来自[1]

+   `R`是奖励函数：

![图片来自[1]](../Images/ed7c7c434d4a1fff79dee5a0c6c082f7.png)

图片来自[1]

区分**周期性**和**连续性**任务：周期性任务保证会终止，而连续性任务则无限进行。然而，可以将所有周期性任务转换为连续性任务，从而统一符号，使我们能够以相同的方式处理这两种任务类型。为此，我们只需添加一个新颖的“汇”状态，所有动作最终都会回到这个状态，从而获得 0 奖励。

代理的目标是最大化其累积奖励——因此，在解决任何强化学习问题时，定义一个好的奖励函数至关重要。而且——这绝非易事：可以决定是否只传递最终奖励，否则为 0（例如，下棋获胜得 1 分），或者中间奖励（例如，代理在迷宫中每被卡住一秒钟得-0.1 分，以鼓励快速逃离）。此外，还需要小心——常见的情况是代理学会“作弊”，找到奖励最大化但出乎意料的行为。

为了形式化“累积奖励”的符号，我们引入了“回报”这一概念——即在一段时间内收集到的所有奖励的总和：

![图片来自[1]](../Images/716c5d3f976d47cb54ba223e8c22d3cf.png)

图片来自[1]

但是，我们还需要另一个概念，即折现。每个未来的奖励都通过`γ`的幂次进行折现，其中`0 < γ < 1`：

![图片来自[1]](../Images/3268dc257545a6fe013f27b5b5c1e843.png)

图片来自[1]

我们通过折现来表达对现在的偏好（现在获得的奖励`r`比未来许多步骤后获得的奖励`r`更好）——并且：为了能够处理连续任务（否则所有奖励都会趋向于无穷大）。

接下来，让我们定义“策略”和“价值函数”：策略为每个状态定义一个动作分布，形式上：

![图片来自[1]](../Images/acfe7195572ecde1bf61c69be64c3a5b.png)

图片来自[1]

因此，策略描述了在某个状态下采取哪些动作的偏好。如果`π`是一个单热向量，则策略是确定性的。

价值函数描述了从状态`s`开始，遵循策略`π`后的预期回报：

![图片来自[1]](../Images/4de2d4ee2cc48a5fb524961fecd33dc2.png)

图片来自[1]

类似地，动作-价值函数衡量从状态`s`开始，采取动作`a`，然后继续遵循`π`的预期回报：

![图片来自[1]](../Images/3fafb557ca134651f75ad1e31d1158c7.png)

图片来自[1]

## Gymnasium 简介

Gymnasium [2]，以前称为 Gym，是一个令人惊叹的模拟器，它允许每个人快速开发并测试 RL 算法在众多问题上的应用。最初由[OpenAI](https://openai.com/)（例如[ChatGPT](https://chatgpt.com/)背后的智囊团）实现，现在被称为 Gymnasium，并由[Farama](https://gymnasium.farama.org/)基金会维护。围绕它，有多个顶级教程，例如关于[通用 RL 算法](https://spinningup.openai.com/en/latest/)或[如何使用它](https://gymnasium.farama.org/)的教程。

使用 Gymnasium，您可以快速启动多种环境，例如经典的[小车杆](https://gymnasium.farama.org/environments/classic_control/cart_pole/)和[山车](https://gymnasium.farama.org/environments/classic_control/mountain_car/)问题，或[MuJoCo](https://gymnasium.farama.org/environments/mujoco/)和[Atari](https://gymnasium.farama.org/environments/atari/)任务。

在我们的介绍中，我们将使用“GridWorld”——一个带有一些障碍物的离散迷宫环境，其中必须找到出口。更准确地说，我们找到我们的智能体被放置在一个分成区域的冰面上。在一个这样的区域上，有一个我们必须到达的礼物。沿途有几个开放的湖泊——落入其中将结束游戏：

![图片由作者提供](img/b4736d21209790114d3e06cbe212366d.png)

图片由作者提供

我们以这种方式实例化环境：

```py
import gymnasium as gym

env = gym.make(
    "FrozenLake-v1",
    desc=None,
    map_name="4x4",
    is_slippery=False,
    render_mode="human",
)
```

我们将使用这个实例/特定环境来展示和介绍 Gymnasium。首先注意环境是如何选择的——传递不同的名称将给我们不同的环境。`render_mode` `"human"`产生我们可以跟随的实时渲染。我们将使用此来展示我们的解决方案——然而，在寻找良好策略的过程中，渲染自然会禁用。

让我们探索可用的观察和动作空间：

`ipdb> env.observation_space Discrete(16)`

`ipdb> env.action_space Discrete(4)`

如我们所见，这个环境将观察（类似于“状态”）描述为一个范围在 0..15 之间的离散数字——每个 4×4 网格单元格一个。此外，还有四个动作——上、下、左、右。

通过`env.step(action)`执行上述动作。这返回一个 5 元组，在这里特别具有以下含义：

+   观察：新的状态

+   reward：观察到的奖励（如果达到目标则为 1，否则为 0）

+   terminated：当我们达到目标或落入湖中时为 true

+   truncated：当终止由 MDP 外部条件引起时为 true，例如时间限制（对我们来说不相关）

+   info：额外的调试输出（对我们来说不相关）

让我们编写一个简单的程序，随机选择动作，并播放直到我们达到目标或落入湖中：

```py
import gymnasium as gym
import numpy as np

env = gym.make(
    "FrozenLake-v1",
    desc=None,
    map_name="4x4",
    is_slippery=False,
    render_mode="human",
)

observation, _ = env.reset()

while True:
    action = np.random.randint(env.action_space.n)
    observation, reward, terminated, truncated, info = env.step(action)
    print(
        f"Step {t} === action: {action}, observation: {observation}, reward: {reward}, terminated: {terminated}, truncated: {truncated}, info: {info}"
    )
    if terminated or truncated:
        break

env.close()
```

享受您的第一个 Gymnasium 环境，并欣赏智能体在冰冻世界中四处奔跑（并且很快就会落入湖中——随机达到目标的机会很小，约 0.02%）。

因此，让我们进入下一节：我们现在知道如何使用 Gymnasium，也看到了——即使是对于这样一个小问题——我们也不能依赖于运气或蛮力来找到好的解决方案。在下一节中，我们将从第一批解决方案开始，即 DP。

## 动态规划

动态规划是计算机科学领域的一种通用解决方案原理——表示将更大的问题递归地分解为子问题的思想。

在强化学习的背景下，这本质上意味着将贝尔曼方程转化为更新规则，并使用它来计算动作值函数。由于这个原因，我们需要一个完美的环境模型。进一步来说，这个过程在计算上相当昂贵。尽管如此，DP 方法对于理解和提供重要的理论基础仍然是必不可少的。事实上，所有即将到来的方法都可以理解为 DP 方法的近似——只是不需要一个完美的世界模型，并且计算量更少。

### 策略评估（预测）

我们在本节开始时定义如何计算动作值函数。从上一节我们知道：

![Image from [1]](../Images/c699183497dd31a166aca435c1981aa5.png)

Image from [1]

在这里，我们将计算这个值——并且是迭代地进行的。我们应用贝尔曼方程作为更新规则，并对每个状态进行计算：

![Image from [1]](../Images/8b029d64664ae42498d64f5c0eec4d14.png)

Image from [1]

`v_k = v_pi` 是这个公式（贝尔曼方程确保了这一点）的固定点，因此，在极限情况下，我们确实收敛到正确的状态值估计。

让我们看看萨顿的伪代码：

![](img/db1131e792e3d7b297732c4edb1a803d.png)

我们将在下一节中看到它在 Python 中的样子，当我们将其用作寻找更好策略的子程序时。

### 策略改进

知道了某种策略的价值，当然现在了解如何改进这个策略——这个过程被称为*策略改进*。或者换句话说：从之前引入的*预测*问题，我们现在转向*控制*问题。

为了这个目的，我们改变一个动作 `a != π(s)`。现在，以这种方式行动的价值是：

![Image from [1]](../Images/3888112433ed9e2c0db7f1929104ed64.png)

Image from [1]

如果这比π的价值更好，我们最好改变我们的策略。我们确实可以通过策略改进定理来回答这样的问题，该定理指出，对于所有状态 `s`：

![Image from [1]](../Images/02889a9b09e4e2569c37d64a83db5f33.png)

Image from [1]

改进的策略确实是“更好的”，这意味着：

![Image from [1]](../Images/95cb74e316bdebc41fb552e54244dbb8.png)

Image from [1]

### 策略迭代

知道如何进行一次策略改进后，很自然地将这些改进步骤与策略评估相结合，从而产生以下步骤方案：

![Image from [1]](../Images/5f462aeb91ea60d378d9044c34c44ced.png)

Image from [1]

每个生成的策略都是单调递增的，并且——由于有限 MDP 只有有限的状态——这个过程最终必须收敛到最优策略！

因此，我们有了解决强化学习问题的第一个算法——称为政策迭代。

让我们通过展示 Sutton 的伪代码来进一步具体化：

![Image from [1]](../Images/1cb9e8588d1f40d7f77e9beb21ca2cc0.png)

Image from [1]

下面是相应的 Python 代码：

```py
def policy_iteration(env: ParametrizedEnv) -> np.ndarray:
    """Uses 'Policy Iteration' to solve the RL problem
    specified by the passed Gymnasium env.

    Args:
        env: env containing the problem

    Returns:
        found policy
    """
    # Make mypy happy ...
    assert isinstance(env.env.observation_space, Discrete)
    observation_space: Discrete = env.env.observation_space
    assert isinstance(env.env.action_space, Discrete)
    action_space: Discrete = env.env.action_space

    pi = np.zeros(observation_space.n).astype(np.int32)

    def _policy_evaluation() -> np.ndarray:
        """Run's policy evaluation - i.e. evaluates the current
        policy pi, and updates the value estimate V.
        """
        V = np.zeros(observation_space.n)
        while True:
            delta = 0
            for s in range(observation_space.n):
                v = V[s]
                V[s] = sum(
                    [
                        p * (r + env.gamma * V[s_next])
                        for p, s_next, r, _ in env.env.P[s][pi[s]]  # type: ignore
                    ]
                )
                delta = max(delta, abs(v - V[s]))
            if delta < env.eps:
                break
        return V

    while True:
        V = _policy_evaluation()

        policy_stable = True
        for s in range(observation_space.n):
            old_a = pi[s]
            pi[s] = np.argmax(
                [
                    p * (r + env.gamma * V[s_next])
                    for a in range(action_space.n)
                    for p, s_next, r, _ in env.env.P[s][a]  # type: ignore
                ]
            )
            if old_a != pi[s]:
                policy_stable = False

        if policy_stable:
            return pi
```

### Value Iteration

政策迭代的缺点之一是每一步都包含一个完整政策评估步骤，这本身就是一个繁琐且耗时的过程。有人可能会想——我们能做得更好——我们能否避免完全的政策评估？Sutton 进行了一些实验，其中政策评估的步数是变化的——正如我们可以看到的，超过三个更新步骤几乎没有差别。

政策迭代的一个特殊情况是每次只运行一步的政策评估。这被称为值迭代：

![Image from [1]](../Images/cd002265eb3ebddcf0cbde01387dbaa2.png)

Image from [1]

这可以看作是将贝尔曼方程（见上文）转化为更新规则。实际上，这个算法是有效的，我们没有失去之前建立的任何收敛保证。

让我们看看伪代码：

![Image from [1]](../Images/6c0fa6595f33e4be6eed45d0e7128126.png)

Image from [1]

And Python code:

```py
def value_iteration(env: ParametrizedEnv) -> np.ndarray:
    assert isinstance(env.env.observation_space, Discrete)
    observation_space: Discrete = env.env.observation_space
    assert isinstance(env.env.action_space, Discrete)
    action_space: Discrete = env.env.action_space

    V = np.zeros(observation_space.n)

    while True:
        delta = 0
        for s in range(observation_space.n):
            v = V[s]
            V[s] = max(
                [
                    p * (r + env.gamma * V[s_next])
                    for a in range(action_space.n)
                    for p, s_next, r, _ in env.env.P[s][a]  # type: ignore
                ]
            )
            delta = max(delta, abs(v - V[s]))
        if delta < env.eps:
            break

    return np.asarray(
        [
            np.argmax(
                [
                    p * (r + env.gamma * V[s_next])
                    for a in range(action_space.n)
                    for p, s_next, r, _ in env.env.P[s][a]  # type: ignore
                ]
            )
            for s in range(observation_space.n)
        ]
    )
```

### 结果

上述两种方法都可以通过以下主函数运行：

```py
import argparse

import gymnasium as gym

from dp import policy_iteration, value_iteration
from env import ParametrizedEnv

GAMMA = 0.97
EPS = 0.001
NUM_STEPS = 100

def solve_grid_world(method: str) -> None:
    """Solve the grid world problem using the chosen solving method.

    Args:
        method: solving method
    """
    gym_env = gym.make(
        "FrozenLake-v1",
        desc=None,
        map_name="4x4",
        is_slippery=False,
        render_mode="human",
    )
    env = ParametrizedEnv(gym_env, GAMMA, EPS)

    # Find policy
    if method == "policy_iteration":
        pi = policy_iteration(env)
    elif method == "value_iteration":
        pi = value_iteration(env)
    else:
        raise ValueError(f"Unknown solution method {method}")

    # Test policy and visualize found solution
    observation, _ = env.env.reset()
    for _ in range(NUM_STEPS):
        action = pi[observation]
        observation, _, terminated, truncated, _ = env.env.step(action)
        if terminated or truncated:
            break
    env.env.close()

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Process a string input.")
    parser.add_argument("--method", type=str, required=True, help="A string input")
    args = parser.parse_args()

    solve_grid_world(args.method)
```

注意，你还可以在[github](https://github.com/hermanmichaels/rl_book)上找到完整的代码。

在这样一个简单的设置中，我们无法观察到这两种方法（例如，关于收敛速度）之间太大的差异——两者总是找到正确且最短的路。

## 结论

让我们回顾一下本篇文章中我们看到的内容：这是关于 Sutton 和 Barto 的《强化学习》一书的系列文章的第二部分。在第一部分中，我们考虑了非关联任务，而在这里，我们转向了关联任务——这感觉更像是“真实”的强化学习。

我们首先介绍了马尔可夫决策过程（MDP）来模拟一般的顺序决策问题。我们介绍了通用概念，如代理和回报，并介绍了价值和动作价值函数。

接下来，我们介绍了 Gymnasium [2]，这是一个用于部署强化学习算法和尝试不同解决方案的出色库。作为一个特别的例子，我们在整篇文章中使用了“GridWorld”环境，在这个环境中，玩家必须逃离一个冰冷的迷宫。

最后，我们介绍了解决一般强化学习问题的第一套解决方案，即动态规划（DP）。DP 方法是理解强化学习基础的关键：它们需要一个完美的世界模型，并迭代构建最优解。

在下一篇文章中，我们将介绍蒙特卡洛方法——它不需要对环境的完美了解，但能够仅从经验中学习。

**本系列的其他文章**

+   第一部分：[强化学习简介及解决多臂老虎机问题](https://medium.com/towards-data-science/introduction-to-reinforcement-learning-and-solving-the-multi-armed-bandit-problem-e4ae74904e77)

**参考文献**

[1] [`incompleteideas.net/book/RLbook2020.pdf`](http://incompleteideas.net/book/RLbook2020.pdf)

[2] [`github.com/Farama-Foundation/Gymnasium`](https://github.com/Farama-Foundation/Gymnasium)
