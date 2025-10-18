# 引入 n 步时间差分方法

> 原文：[`towardsdatascience.com/introducing-n-step-temporal-difference-methods-7f7878b3441c`](https://towardsdatascience.com/introducing-n-step-temporal-difference-methods-7f7878b3441c)

在我们之前的文章中，我们通过探讨时间差分（TD）学习来结束了关于基本强化学习（RL）技术的入门系列。TD 方法结合了动态规划（DP）和蒙特卡洛（MC）方法的优点，利用它们最好的特性形成了最关键的 RL 算法之一，如 Q 学习。

在这个基础上，本文深入探讨了 n 步 TD 学习，这是一种灵活的方法，由 Sutton 在其第七章中介绍。这种方法在经典 TD 和 MC 技术之间架起了一座桥梁。像 TD 一样，n 步方法使用自举（利用先前估计），但它们还结合了下一个`n`个奖励，提供了一种短期和长期学习的独特结合。在未来的文章中，我们将通过** eligibility traces**进一步推广这个概念。

我们将遵循一种结构化的方法，从**预测问题**开始，然后转向**控制**。在这个过程中，我们将：

+   介绍**n 步 Sarsa**，

+   将其扩展到**离线学习**，

+   探索**n 步树备份算法**，

+   通过**n 步 Q(σ)**提供一个统一的视角。

和往常一样，你可以在[GitHub](https://github.com/hermanmichaels/rl_book)上找到所有相关的代码。让我们开始吧！

![由 Alev Takil 在 Unsplash 上的照片](img/06c7639b6dfbae266fe9027c5c4c5501.png)

由[Alev Takil](https://unsplash.com/@alevtakil?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/gray-chevron-wall-DLG_1rHKrVM?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

## n-Step TD Learning

如前所述，n 步 TD 允许我们在经典 TD 学习和 MC 方法之间自由移动。为了更好地理解这一点，让我们回顾一下这两种方法的更新公式。

在 MC 方法中，我们将价值估计更新到完整的观察回报：

![图片来自[1]](../Images/4882f5e753337f6273a3576fa2da8125.png)

图片来自[1]

相比之下，在 TD 学习中，更新是观察到的奖励加上下一个状态的（估计的）折现值：

![图片来自[1]](../Images/9fa4e1e9cb4cac85a28bc9816cf53e5d.png)

图片来自[1]

直观上，在这里允许更多的灵活性是有意义的，特别是允许多步更新。例如，考虑 2 步更新：

![图片来自[1]](../Images/3a6c891f361fedb71506657a7d965de0.png)

图片来自[1]

更普遍地，n 步更新：

![图片来自[1]](../Images/b47af68bd2eaaa143ca1317688eecd77.png)

图片来自[1]

这正是 n 步 TD 学习的核心。为什么这有益？通常，1 步 TD 和 MC 方法都不最佳——最佳方案往往介于两者之间。

另一个好处是，这使我们摆脱了 Sutton 所说的“时间步的暴政” [1]，他表达得非常精彩：对于 1 步 TD 方法，我们欣赏能够经常（在每一步）更新我们的价值估计——但我们也被迫只看一步之远。在这里，这两个数字是解耦的。

另一张由 Sutton 提供的精美图形，将这些方法进行了直观比较：

![图片来自[1]](../Images/18b8265b60a6e61d7b86528dbe8ec4ae.png)

图片来自[1]

从这些定义中，我们可以直接引入预测算法（并且不用担心，如果一些索引可能有点不直观——我们将在下一节详细讨论这些内容）：

![图片来自[1]](../Images/b117483b495d5c68122b62f0a86e56b2.png)

图片来自[1]

因此，我们不要在预测部分停留太久，而是转向控制部分。

## n-Step Sarsa

这个想法与预测问题非常相似，我们首先展示伪代码——然后在以下内容中我们将对其进行更详细的解释：

![图片来自[1]](../Images/de61802ed37c36ffb2300ea2a8e8dedf.png)

图片来自[1]

我们保持一组三个索引：`T`、`t`和`τ`。像往常一样，我们继续玩情节直到它们结束——在这个过程中，我们使用`t`跟踪当前的时间步。由于对于 n 步方法，我们需要等待至少`n`步才能更新价值估计，所以`τ`跟踪我们想要更新的时间步索引。在前`n`步中，`τ`将是负数，我们无法进行更新——这正是最后一个 if 语句捕获的内容。

相反，当情节结束时，我们希望继续用剩余的内容更新价值估计——这就是为什么我们在`T`中存储终端步骤，并将进度`t`更新到`T`，不再采取任何进一步的动作，只是更新价值估计。

除了这个之外，我们还应该识别出之前文章中的传统 Sarsa 算法。以下是它在 Python 中的样子：

```py
def sarsa_n(env: ParametrizedEnv, n: int = 3) -> np.ndarray:
    observation_space, action_space = get_observation_action_space(env)
    Q = np.zeros((observation_space.n, action_space.n))

    for _ in range(NUM_STEPS):
        observation, _ = env.env.reset()
        terminated = truncated = False
        action = get_eps_greedy_action(Q[observation])

        replay_buffer = [ReplayItem(observation, action, 0)]

        T = float("inf")  # terminal step
        t = 0  # current step
        tau = 0  # update value estimate for this time step

        while True:
            if t < T:
                # While not terminal, continue playing episode.
                observation_new, reward, terminated, truncated, _ = env.env.step(action)
                action_new = get_eps_greedy_action(Q[observation_new])
                replay_buffer.append(ReplayItem(observation_new, action_new, reward))
                if terminated or truncated:
                    T = t + 1

                observation = observation_new
                action = action_new

            tau = t - n + 1
            if tau >= 0:
                G = sum(
                    [
                        replay_buffer[i].reward * env.gamma ** (i - tau - 1)
                        for i in range(tau + 1, min(tau + n, T) + 1)
                    ]
                )

                if tau + n < T:
                    G = (
                        G
                        + env.gamma**n
                        * Q[replay_buffer[tau + n].state, replay_buffer[tau + n].action]
                    )

                Q[replay_buffer[tau].state, replay_buffer[tau].action] = Q[
                    replay_buffer[tau].state, replay_buffer[tau].action
                ] + ALPHA * (G - Q[replay_buffer[tau].state, replay_buffer[tau].action])

            if tau == T - 1:
                break

            t += 1

    return np.array([np.argmax(Q[s]) for s in range(observation_space.n)])
```

如常，完整代码可以在[GitHub](https://github.com/hermanmichaels/rl_book)上找到，您可以通过以下方式直接测试算法在网格世界示例中的成功：

`python grid_world.py - method=sarsa_n`

### 离线学习

通过一些小的修改，我们可以将之前的算法转变为一个离线策略算法。为了彻底介绍离线学习，我想参考我之前关于[MC 方法](https://medium.com/towards-data-science/monte-carlo-methods-for-solving-reinforcement-learning-problems-ff8389d46a3e)的文章。在这里快速回顾一下：离线方法允许我们使用第二个，一个行为策略，同时在优化原始目标策略（例如，使探索-利用权衡更容易）。为了能够做到这一点，我们需要纠正引入的期望偏差——我们通过乘以[重要性采样权重](https://medium.com/towards-data-science/introduction-to-sampling-methods-c934b64b6b08)来实现。Sutton 展示了以下伪代码：

![图片来自[1]](../Images/833280aa7c19f2c6677ceca170bec902.png)

图片来自[1]

我们可以轻松地扩展之前引入的 Python 代码。现在，在线策略情况是离策略学习的一个特例，其中行为策略和目标策略是相同的。在代码中，当设置`off_policy`标志时，我们使用一个随机(!)策略作为行为策略，否则使用目标策略（离策略学习与重要性采样如何使我们能够从完全随机的策略中学习，这不是很令人着迷吗？）。

计算重要性采样权重 `ρ`，如果两种策略一致则回退到 1：

```py
def sarsa_n(env: ParametrizedEnv, n: int = 3, off_policy: bool = False) -> np.ndarray:
    observation_space, action_space = get_observation_action_space(env)
    Q = np.zeros((observation_space.n, action_space.n))

    for _ in range(NUM_STEPS):
        b = (
            np.random.rand(int(observation_space.n), int(action_space.n))
            if off_policy
            else Q
        )

        observation, _ = env.env.reset()
        terminated = truncated = False
        action = (
            get_eps_greedy_action(Q[observation])
            if not off_policy
            else get_eps_greedy_action(b[observation], eps=0)
        )

        replay_buffer = [ReplayItem(observation, action, 0)]

        T = float("inf")  # terminal step
        t = 0  # current step
        tau = 0  # update value estimate for this time step

        rhos = []  # importance sampling weights

        while True:
            if t < T:
                # While not terminal, continue playing episode.
                observation_new, reward, terminated, truncated, _ = env.env.step(action)
                action_new = get_eps_greedy_action(Q[observation_new])
                replay_buffer.append(ReplayItem(observation_new, action_new, reward))
                if terminated or truncated:
                    T = t + 1

                observation = observation_new
                action = action_new

            tau = t - n + 1
            if tau >= 0:
                rho = math.prod(
                    [
                        div_with_zero(
                            Q[replay_buffer[i].state, replay_buffer[i].action],
                            b[replay_buffer[i].state, replay_buffer[i].action],
                        )
                        for i in range(tau + 1, min(tau + n, T - 1) + 1)
                    ]
                )
                rhos.append(rho)

                G = sum(
                    [
                        replay_buffer[i].reward * env.gamma ** (i - tau - 1)
                        for i in range(tau + 1, min(tau + n, T) + 1)
                    ]
                )

                if tau + n < T:
                    G = (
                        G
                        + env.gamma**n
                        * Q[replay_buffer[tau + n].state, replay_buffer[tau + n].action]
                    )

                Q[replay_buffer[tau].state, replay_buffer[tau].action] = Q[
                    replay_buffer[tau].state, replay_buffer[tau].action
                ] + ALPHA * rho / (sum(rhos) + 1) * (
                    G - Q[replay_buffer[tau].state, replay_buffer[tau].action]
                )

            if tau == T - 1:
                break

            t += 1

    return np.array([np.argmax(Q[s]) for s in range(observation_space.n)])
```

`div_with_zero` 是一个小的辅助函数，它将 0 / 0 评估为 1，因为这在在线策略情况下出现得相当频繁：

```py
def div_with_zero(x: float, y: float) -> float:
    if x == 0 and y == 0:
        return 1
    else:
        return x / (y + 0.0001)
```

## n 步树备份算法

结果表明，也可以在不进行重要性采样的情况下进行离策略学习：为此，我们将前一篇帖子中的[期望 Sarsa](https://medium.com/towards-data-science/temporal-difference-learning-combining-dynamic-programming-and-monte-carlo-methods-for-e0c2f0829a51)扩展到树状结构：n 步树备份。

树中的路径由根据(ε-贪婪)目标策略采取的动作定义，回报的使用方式与 n 步 Sarsa 类似：

![图片来自[1]](../Images/81d2c17adbb78885fb6d709a9fec0736.png)

图片来自[1]

然而，我们应用了来自期望 Sarsa 的概率加权：树中的每个叶子节点对应一个自举的价值估计。在第一层，我们用策略输出的相应概率来权衡所有叶子节点的估计。分配给实际采取的动作的概率仅用于权衡所有后续值。

对于树的两个级别，这被形式化为以下内容：

![图片来自[1]](../Images/18897725da209fb3c30d1cdd2ecc0a80.png)

图片来自[1]

Sutton 给出了以下伪代码：

![图片来自[1]](../Images/2b26e255fb586900e245737519e18564.png)

图片来自[1]

注意这里对“离策略”是如何解释的：与“传统”的离策略方法不同，其中行为策略和目标策略可以完全不同，我们这里仍然只有一个目标策略，我们用它来生成剧集，并且我们希望学习它。

在 Python 中，代码可以如下实现：

```py
def tree_n(env: ParametrizedEnv, n: int = 3) -> np.ndarray:
    observation_space, action_space = get_observation_action_space(env)
    Q = np.zeros((observation_space.n, action_space.n)) + 0.1

    for _ in range(NUM_STEPS):
        observation, _ = env.env.reset()
        terminated = truncated = False
        action = get_eps_greedy_action(Q[observation])

        replay_buffer = [ReplayItem(observation, action, 0)]

        T = float("inf")  # terminal step
        t = 0  # current step
        tau = 0  # update value estimate for this time step

        while True:
            if t < T:
                observation_new, reward, terminated, truncated, _ = env.env.step(action)
                action_new = get_eps_greedy_action(Q[observation_new])
                replay_buffer.append(ReplayItem(observation_new, action_new, reward))
                if terminated or truncated:
                    T = t + 1

                observation = observation_new
                action = action_new

            tau = t - n + 1

            if tau >= 0:
                if t + 1 >= T:
                    G = replay_buffer[T].reward
                else:
                    G = replay_buffer[t + 1].reward + env.gamma * sum(
                        [
                            Q[replay_buffer[t + 1].state, a]
                            / sum(Q[replay_buffer[t + 1].state, :])
                            * Q[replay_buffer[t + 1].state, a]
                            for a in range(action_space.n)
                        ]
                    )

                for k in range(min(t, T - 1), tau + 1, -1):
                    G = (
                        replay_buffer[k].reward
                        + env.gamma
                        * sum(
                            [
                                Q[replay_buffer[k].state, a]
                                / sum(Q[replay_buffer[k].state, :])
                                * Q[replay_buffer[k].state, a]
                                for a in range(action_space.n)
                                if a != replay_buffer[k].action
                            ]
                        )
                        + env.gamma
                        * Q[replay_buffer[k].state, replay_buffer[k].action]
                        / sum(Q[replay_buffer[k].state, :])
                        * G
                    )

                Q[replay_buffer[tau].state, replay_buffer[tau].action] = Q[
                    replay_buffer[tau].state, replay_buffer[tau].action
                ] + ALPHA * (G - Q[replay_buffer[tau].state, replay_buffer[tau].action])

            if tau == T - 1:
                break

            t += 1

    return np.array([np.argmax(Q[s]) for s in range(observation_space.n)])
```

## n-步算法的统一视图

我想以一个关于如何将之前引入的算法表示为统一框架的展望来结束本节。这个算法是 n 步 Q(σ)。让我们回顾一下迄今为止看到的算法：

![图片来自[1]](../Images/a5bc1046a0d7a76c1723ab3d55f09da0.png)

图片来自[1]

n 步 Sarsa 只有样本转换，即我们沿着场景执行的动作进行跟踪。在另一端，n 步树备份包括所有可能的转换。还有位于中间的 n 步期望 Sarsa，仅在最后一层分支。现在，我们接近将其统一为 n 步 Q(σ)：在每一层，我们抛一个（有偏见的）硬币，以概率σ进行样本转换，在其他情况下完全分支。

## 结论

在这篇文章中，我们通过引入 n 步 TD 算法统一了蒙特卡洛（MC）和时序差分（TD）方法。虽然 MC 和 TD 方法代表了两个极端——MC 依赖于完整场景，TD 在每一步更新价值估计——n 步方法找到了一个平衡点。它们使用来自下一`n`步的回报在每一步更新价值估计，而不是单一的一步。

这种方法的优势在于 n 步方法通常优于纯 MC 或 TD 方法。然而，它们也有一个权衡：更高的计算和内存成本。由于 n 步 TD 算法只能从过去的`n`步更新价值，它们需要跟踪额外的状态和奖励。在未来的文章中，我们将探讨资格痕迹技术，这是一种有效地解决这种内存开销的技术。

我们从 n 步 Sarsa 开始探索 n 步方法，它是基本 Sarsa 算法的直接扩展，使用来自下一`n`步的回报。然后我们通过结合重要性采样权重来处理离策略学习，使算法能够与任意策略一起工作。

超越每一步的样本转换，我们引入了 n 步树备份算法，它生成所有状态-动作对。类似于期望 Sarsa，它考虑了动作概率，并以树状结构传播更新。最后，我们讨论了 n 步 Q(σ)，这是一个统一的算法，它使得 n 步 Sarsa 和 n 步树备份之间的平滑过渡成为可能。

感谢阅读！希望你喜欢这篇帖子，并从中获得了洞见。请继续关注本系列的下一部分，我们将深入探讨规划和它在强化学习中的作用。

**本系列的其他文章**

+   第一部分：[强化学习与解决多臂老虎机问题的介绍](https://medium.com/towards-data-science/introduction-to-reinforcement-learning-and-solving-the-multi-armed-bandit-problem-e4ae74904e77)

+   第二部分：[介绍马尔可夫决策过程、设置 Gymnasium 环境和通过动态规划方法解决它们](https://towardsdatascience.com/introducing-markov-decision-processes-setting-up-gymnasium-environments-and-solving-them-via-e806c36dc04f)

+   第三部分：[解决强化学习问题的蒙特卡洛方法](https://towardsdatascience.com/monte-carlo-methods-for-solving-reinforcement-learning-problems-ff8389d46a3e)

+   第四部分：[时间差分学习：结合动态规划和蒙特卡洛方法进行强化学习](https://medium.com/towards-data-science/temporal-difference-learning-combining-dynamic-programming-and-monte-carlo-methods-for-e0c2f0829a51)

**参考文献**

[1] [`incompleteideas.net/book/RLbook2020.pdf`](http://incompleteideas.net/book/RLbook2020.pdf)
