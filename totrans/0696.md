# 强化学习与解决多臂老虎机问题简介

> 原文：[`towardsdatascience.com/introduction-to-reinforcement-learning-and-solving-the-multi-armed-bandit-problem-e4ae74904e77`](https://towardsdatascience.com/introduction-to-reinforcement-learning-and-solving-the-multi-armed-bandit-problem-e4ae74904e77)

*强化学习*（RL）是机器学习的一个迷人的子领域。你可能已经从诸如玩围棋[1]、自动驾驶[2]等应用中了解到它。

在我看来，Sutton 和 Barto 的著名书籍《强化学习》[3]同样引人入胜。我认为它对该主题是一个很好的介绍，但也深入探讨了该领域的所有重要理论主题。不过，阅读起来可能会有些多，尤其是在第一次阅读时可能会显得有些数学化。

![Image by Carl Raw on Unsplash](img/14305ea062afe4d839a4b8f6a918f21b.png)

图片由[Carl Raw](https://unsplash.com/de/@carltraw?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/de/fotos/grau-rote-arcade-automaten-hv4jH7B_U8Y?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)提供

因此，我决定开始一个系列文章，逐章总结这本书。我相信用不同的词语解释内容将极大地帮助理解。我还会在 Python 中实现书中所有（大多数）算法，并将它们应用于通过（以前）OpenAI 的 gymnasium 框架[4]建模的问题和环境。据我所知，这两点迄今为止是新颖的，使这个系列独一无二。

这篇文章是该系列的第一篇，将简要介绍强化学习（RL）的一般概念，然后快速概述 Sutton 的书籍结构——以及我们将如何覆盖它。本篇的主要部分是 Sutton 书籍的第二章，它在一个*非关联性*环境中介绍强化学习——使用多臂老虎机。

## 强化学习简述

与例如监督学习不同，强化学习（RL）不是从固定的标记示例数据集中学习，而是通过与环境的交互并试图最大化预定义的奖励函数来学习。我们将在下一篇文章中更详细地形式化这一点，使用[马尔可夫决策过程](https://en.wikipedia.org/wiki/Markov_decision_process)，但简而言之：我们有一个代理，它在环境中采取行动。在代理处于的每个状态下，它可以采取一个动作，观察由于采取该动作而获得的奖励，并移动到下一个状态。然后我们可以应用多种方法（如[Q-Learning](https://en.wikipedia.org/wiki/Q-learning)、[PPO](https://en.wikipedia.org/wiki/Proximal_policy_optimization)等等）来解决这个问题并获得策略：从状态到动作的映射，描述代理在每个状态下应该如何行为。正如我们所见，强化学习似乎是一个简单的公式和解决方案过程，但当然也伴随着困难：指定好的奖励至关重要，而且并不立即清楚最佳选择是什么——而且解决问题的过程也伴随着诸如不稳定性和高方差等挑战。

## Sutton 和 Barto 的《强化学习》概述

在本节中，我们将简要概述 Sutton 的书籍内容——在此过程中，同时给出本系列后续文章的展望。在这样做的同时，我们将使用第二版，该版本可在[此链接](http://incompleteideas.net/book/RLbook2020.pdf)下免费获取。

本书分为三个部分：**第一部分**讨论了表格解决方案方法。这意味着状态和动作空间足够小，以至于我们可以将整个问题和找到的策略表示为表格——描述在哪个状态下采取哪个动作。为此，如果计算资源足够，我们通常可以找到最优解。介绍了三种一般的解决方案方法：*动态规划*（DP）、*蒙特卡洛方法*（MC）和*时序差分学习*（TD）——各有其优势和劣势。DP 是计算机科学中的一种通用解决技术，其中解决方案是通过递归迭代构建的。在强化学习中，它们需要世界的完美模型，因为需要关于未来状态的知识——但它们被很好地理解，并且更容易分析。MC 方法不需要模型，而是在观察回报的同时进行完整的回合。它们在概念上更简单，但不能用于迭代算法。最后，TD 方法结合了这两种方法：它们不需要模型，但直接从经验中学习，并在迭代方式上利用先前解决方案。然而，它们更难以分析。

**在第二部分**，我们将这一概念扩展到更大、更现实的问题：现在，问题/状态和动作空间被认为是太大（甚至无限）以至于无法以表格形式表示。这意味着我们需要进行近似，并接受找到次优解。本章首先介绍了函数近似：我们需要方法来参数化大的输入空间，并仅从所有可能输入的子集中进行学习。然后转向使用近似解决强化学习问题——这带来了几个新的挑战（例如，使用函数近似、自助和离线训练的同时出现的“致命三角”）。我们还了解了替代经典状态/动作参数化的方法——并介绍了策略方法，它直接旨在学习策略，而不是描述状态和行动“好坏”的状态/行动函数。

**第三部分** 是对入门原理的一个有趣扩展——尽管我必须说，我没有仔细阅读这一部分的全部内容。本章首先将强化学习与心理学和神经科学联系起来，从生物学的角度激发强化学习算法。接下来，展示了成功的实际应用案例。虽然有些看起来有些过时，但也有更多最近的研究成果，例如使用强化学习玩 Atari 游戏或围棋。本章（和本书）以对领域最新趋势和前沿的讨论结束。

## 多臂老虎机

因此，让我们深入到 Sutton 的书的第二章，解决我们的第一个强化学习问题。这个问题将涉及多臂老虎机，发生在*非关联性*环境中——这意味着只有一个状态，我们必须找到全局最优的行动——与更标准的*关联性*环境相对，其中必须找到针对不同状态的最佳行动。

[多臂老虎机](https://en.wikipedia.org/wiki/Multi-armed_bandit) 是典型的赌博机，但常用于激发涉及统计学、强化学习等问题。这一章节可能会感觉与“典型”的强化学习问题有些脱节——事实上，确实如此。其设置在概念上与我们在下一章将要解决的问题完全不同。然而，由于上述原因，多臂老虎机是一个慢慢进入这个领域的良好起点：我们将接触到许多将在以后重新使用的技术和术语，例如ε-greedy、值函数、策略等。

设置如下：想象我们发现自己在一个有 N（多臂）投币机的房间里，并被要求在固定时间内最大化我们的回报。每个投币机只允许一个动作，即拉动指定的杠杆/臂。当我们这样做时，我们会获得一个特定的奖励，它遵循具有固定均值/方差的正态分布。如果没有随机性，人们会简单地尝试每台机器一次，然后继续玩表现最好的投币机。然而，由于我们没有访问到真实的奖励分布，我们面临一个 *探索与利用* 的困境。

这在强化学习（RL）中是一个常见的主题：在每一个时间步，我们都可以采取 *贪婪* 的策略，并 *利用* 我们迄今为止收集到的知识——例如，玩那些经验上——到目前为止——产生最多回报的机器。然而，这也有可能错过我们迄今为止发现的其他，可能甚至更好的机器。因此，探索更多环境可能是有益的。

Sutton 书籍的第一部分的所有方法都有一个共同点，即它们明确计算并存储状态和动作的值，即状态值函数 `v(s)` 和动作值函数 `q(s, a)`。直观地说，这些描述了某个特定状态（`v`）的“良好性”，或者在状态 `s` 中采取动作 `a` 的“良好性”（`q`）。如果我们找到了这些值，就很容易定义一个产生最优回报的策略：在每个状态，简单地采取与最高 `q` 值相对应的动作。这在直观上可能是有意义的——而且在后面的情节中，我们也将正式证明这种贪婪方法确实会产生最优结果（提示：[贝尔曼方程](https://en.wikipedia.org/wiki/Bellman_equation)）。

然而，对于多臂投币机问题，由于上述非关联设置，这个符号有所简化，我们只需要一个动作值函数 `Q(a)`，最优解如下：

![Image from [3]](../Images/09290bbbbbb2b26d8ea1f21b13aa9093.png)

Image from [3]

也就是说，采取行动 `a`（表示玩对应此索引的投币机）的最优值应该等于来自底层奖励分布的期望回报。

似乎可以使用样本均值来估计这些值，即平均历史均值：

![Image from [3]](../Images/6a8538212998aa3a27ad4d1938b02de7.png)

Image from [3]

然而，对于这种朴素计算，我们需要在内存中保留所有以前的结果——并且通过一些简单的重新表述，我们可以将其减少到 `O(1)` 的内存和一个迭代公式：

![Image from [3]](../Images/2171ecc9b3b3812646a985627d210f14.png)

Image from [3]

这种更新模式在强化学习中非常常见，其一般形式如下：

![Image from [3]](../Images/39772ce417b76a10d855cecc2629b268.png)

Image from [3]

事实上，`StepSize = 1/n` 为所有观察到的奖励分配了相同的权重——这在多臂老虎机中是有意义的，因为奖励不会随时间变化。然而，一些分析问题是非平稳的，而且在一般情况下，给近期结果更高的权重更有意义。我们可以通过将 `StepSize` 设置为某个常数 `alpha` 来实现这一点——这是一个更常见的更新规则。

### 实现

上述更新过程可以简单地转换为算法：

![来自[3]的图片](../Images/4c22037ee996b624fc73a8136b489f2f.png)

来自[3]的图片

我们使用两个变量 `Q` 和 `N` 来保存估计的状态值和动作执行频率。然后我们连续增加价值估计，遵循ε-贪婪策略：以概率 1 – ε利用当前最佳动作，以概率ε探索一个随机动作。

本系列的一个重点是展示可执行的 Python 代码，所以我们就这么做。你可以在[GitHub](https://github.com/hermanmichaels/rl_book)上找到完整的代码（如果你对仓库中的一些“设计选择”以及我是如何组织代码的感兴趣，我可能会参考一篇[之前的帖子](https://medium.com/towards-data-science/best-practices-for-python-development-bf74c2880f87)))。核心部分是定义ε-贪婪策略（选择动作的标准），以及代表上述伪代码的求解算法 `bandit_solver`：

```py
from typing import Callable

import matplotlib.pyplot as plt
import numpy as np

NUM_STEPS = 1000

class Bandit:
    def __init__(self, mu: float, sigma: float = 1) -> None:
        self.mu = mu
        self.sigma = sigma

    def __call__(self) -> np.ndarray:
        return np.random.normal(self.mu, self.sigma, 1)

def initialize_bandits() -> list[Bandit]:
    return [
        Bandit(0.2),
        Bandit(-0.8),
        Bandit(1.5),
        Bandit(0.4),
        Bandit(1.1),
        Bandit(-1.5),
        Bandit(-0.1),
        Bandit(1),
        Bandit(0.7),
        Bandit(-0.5),
    ]

def simple_crit(Q: np.ndarray, N: np.ndarray, t: int, eps: float) -> int:
    return (
        int(np.argmax(Q))
        if np.random.rand() < 1 - eps
        else np.random.randint(Q.shape[0])
    )

def bandit_solver(
    bandits: list[Bandit], crit: Callable[[np.ndarray, np.ndarray, int], int]
) -> np.ndarray:
    Q = np.zeros((len(bandits)))
    N = np.zeros((len(bandits)))

    rewards = []
    for t in range(NUM_STEPS):
        A = crit(Q, N, t)
        R = bandits[A]()
        rewards.append(R)
        N[A] = N[A] + 1
        Q[A] = Q[A] + 1 / N[A] * (R - Q[A])

    return np.cumsum(rewards) / np.arange(1, len(rewards) + 1)
```

`bandit_solver` 返回每步收集的平均奖励列表，我们通过以下主函数调用它，展示了不同ε的影响：

```py
def main() -> None:
    bandits = initialize_bandits()
    epss = [0, 0.01, 0.1]
    reward_averages = [bandit_solver(bandits, lambda q, n, t: simple(q, n, t, eps)) for eps in epses]
    colors = ["r-", "b-", "g-"]
    for idx, reward_average in enumerate(reward_averages):
        plt.plot(
            range(len(reward_average)), reward_average, colors[idx], label=epss[idx]
        )
    plt.legend()
    plt.savefig("plot.png")

if __name__ == "__main__":
    main()
```

我尝试将老虎机的奖励范围设置为与 Sutton 的书中使用的相似，并且以能够重现那里显示的图表的方式编写了代码——特别是 epsilon 对观察到的奖励的影响。一个示例结果如下：

![作者提供的图片 - 序列图例表示 ε 的值](img/ec2c8cefad041da35db245c295c13b15.png)

作者提供的图片 - 序列图例表示 ε 的值

让我们将其与 Sutton 的结果进行比较：

![来自[3]的图片](../Images/6c079081967e7aeff83861245156891f.png)

来自[3]的图片

结果看起来很相似，但并不完全相同。Sutton 的图表要平滑得多，得出的结论是：贪婪方法（ε = 0）表现最差。最初它与探索方法（ε > 0）相当，甚至更好，但后来收敛到一个更低的极小值。这是有道理的：在开始时，利用好的解决方案是好的，但从长远来看，我们很可能找到更好的解决方案。

对于我们来说，这并不明显，ε = 0.1 甚至表现最差。有几个不同的原因：我可能在实现中犯了一个（小的）错误，Sutton 报告的平均奖励不同，或者以某种方式平滑了它们，或者测试平台（我只从图片中视觉上复制了它）具有不同的特性。由于带枪手更多是一个玩具问题，是 RL 旅程的起点，我将保持现状——但如果你发现了什么，请随时评论你的想法或建议！

**上置信界动作选择**

我们以一个不同的动作选择标准结束这篇帖子：正如从上面的结果中可以猜到的，选择最佳的ε对于ε-greedy 策略来说并不容易——而且一般来说，利用与探索之间的权衡也使我们的生活复杂化。

如果有一种方法可以自动处理这种权衡——在跟踪过去奖励的同时，探索与利用之间的权衡，以及关于动作的不确定性，那就太好了。直观上，一个人采取一个动作的次数越多，我们对其预期回报的确定性就越大（大数定律）。这正是 UCB（上置信界）规则所做的事情。动作的选择是根据以下方式进行的：

![图片来自[3]](../Images/e3127a82978e14329307b7efd6a9c531.png)

图片来自[3]

这里的想法是，公式中的正确项给出了采取动作`a`的不确定性或方差的界限：每当选择`a`时，`N(a)`增加，而平方根中的项不变。然而，当不采取`a`时，只有`t`增加，而`N(a)`不变，方差项增长。

使用 UCB 和ε-greedy 标准绘制结果，我们发现 UCB 通常表现更好（与 Sutton 的结果一致）：

![图片由作者提供](img/515057a655b63e69d1276cb83a832e02.png)

图片由作者提供

## 结论

这就结束了这篇帖子的内容。让我们回顾一下：这篇帖子是关于 Sutton 和 Barto 的《强化学习》[3]系列的第一篇。

在这里，我们简要介绍了强化学习，然后开始解释 Sutton 书中关于多臂老虎机的第二章。多臂老虎机在非关联设置中提出了特殊类型的 RL 问题，这意味着动作是全局的，并且只有一个状态。

尽管这个问题在现实世界中没有太多应用，但它经常被用来激发算法和解决方案技术，我们引入了诸如探索-利用权衡和增量估计状态值等术语。

之后，我们实现了一个寻找带枪手最优策略的第一个算法，并引入了第二个标准，即 UCB 规则。

完整的代码可以在[GitHub](https://github.com/hermanmichaels/rl_book)上找到。

在下一篇文章中，我们将讨论这本书的第三章和第四章：将强化学习形式化为马尔可夫决策过程，以及用于解决这些问题的动态规划方法。此外，我们还将介绍 Gymnasium [4] 作为建模强化学习问题的平台。

感谢阅读，希望下次再见到你！

**参考文献**

[1] [`deepmind.google/technologies/alphago/`](https://deepmind.google/technologies/alphago/)

[2] [`wayve.ai/thinking/learning-to-drive-in-a-day/`](https://wayve.ai/thinking/learning-to-drive-in-a-day/)

[3] [`incompleteideas.net/book/RLbook2020.pdf`](http://incompleteideas.net/book/RLbook2020.pdf)

[4] [`github.com/Farama-Foundation/Gymnasium`](https://github.com/Farama-Foundation/Gymnasium)
