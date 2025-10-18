# 解决强化学习问题的蒙特卡洛方法

> 原文：[`towardsdatascience.com/monte-carlo-methods-for-solving-reinforcement-learning-problems-ff8389d46a3e`](https://towardsdatascience.com/monte-carlo-methods-for-solving-reinforcement-learning-problems-ff8389d46a3e)

我们继续深入探讨 Sutton 关于强化学习（RL）的杰出著作[1]，并在此重点关注蒙特卡洛（MC）方法。这些方法能够仅从经验中学习，即不需要任何环境模型，例如我们之前在帖子中介绍的[动态规划（DP）方法](https://towardsdatascience.com/introducing-markov-decision-processes-setting-up-gymnasium-environments-and-solving-them-via-e806c36dc04f)所必需的。

这非常诱人——因为通常模型是未知的，或者很难建模转移概率。以[黑杰克](https://en.wikipedia.org/wiki/Blackjack)游戏为例：尽管我们完全理解游戏和规则，但通过 DP 方法解决它将会非常繁琐——我们需要计算各种概率，例如，给定当前正在玩的手牌，出现“黑杰克”的可能性有多大，另一张七被发出来的可能性有多大……通过蒙特卡洛方法，我们不必处理这些，只需玩游戏并从经验中学习。

![由 Jannis Lucas 在 Unsplash 上拍摄的照片](img/19d8e16f8250f5afdcf7875fe13ec641.png)

由[Jannis Lucas](https://unsplash.com/@jannis_lucas?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/white-building-facade-Y4L7b_ilnEc?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上拍摄的照片

由于不使用模型，蒙特卡洛方法是无偏的。它们在概念上简单易懂，但表现出高方差，并且不能以迭代方式（自举）解决。

正如之前提到的，我们将按照 Sutton 的书籍第五章介绍这些方法。在我看来，正是在这一点上（至少）难度开始增加，但掌握这一点（以及随后的章节）确实会给你带来对强化学习（RL）更好的理解。

本篇帖子将按照以下结构进行组织：我们首先介绍蒙特卡洛（MC）方法，类似于前一篇帖子，我们将讨论“预测”问题。接下来，我们将转向“控制”问题。我们展示了一个基于两个（不太可能）假设的第一个蒙特卡洛控制算法：即我们将看到无限多个场景，并且每个状态-动作对都将被无限次访问（*探索起始点*）。

本篇帖子的剩余部分将关于消除这些假设：虽然第一个可以很快被摒弃，但后者需要更多的考虑：首先介绍了一种*在线策略*方法，其中最优策略被设置为ε-贪婪，然后我们转向*离线策略*方法，这涉及到重要性采样。

感谢您的关注，如果您喜欢这篇帖子以及其他帖子，请考虑点赞或评论，并考虑在 Medium 上关注我！

与往常一样，所有代码都可在[GitHub](https://github.com/hermanmichaels/rl_book)上找到。

## 蒙特卡洛预测

如前所述，我们开始于预测问题——即估计给定策略的价值函数。我们描述的方法将与解决[第 1 篇帖子中的多臂老虎机问题](https://towardsdatascience.com/introduction-to-reinforcement-learning-and-solving-the-multi-armed-bandit-problem-e4ae74904e77)的方法非常相似——唯一的区别是这里我们有多个状态。

核心思想是采样回合，并收集和平均状态后的回报来计算值函数——在极限上匹配期望值。这一原则是所有 MC 方法的共同点，也是它们名称的由来（由于蒙特卡洛国家赌博的普遍性）。

我们可以定义两种计算这种平均的不同方法：**首次访问 MC 方法**和**每次访问 MC 方法**。在生成一个回合时，可能发生的是状态被访问得更频繁。首次访问 MC 仅通过第一次出现后的回报来估计状态的价值，每次访问 MC 方法则通过所有访问后的回报来平均。这些方法在理论上具有略微不同的属性，但在这里我们不会深入探讨，而只关注首次访问 MC。在伪代码中，它看起来如下所示：

![图片来自[1]](../Images/9d2a5d74a7e511bbc2c4281e93a139c9.png)

图片来自[1]

现在实际上在这个设置中并不理想：在基于模型的方法中，当估计值函数时，对于任何状态，我们都可以简单地探索所有动作，然后选择那个将我们带到最高价值状态的行动。在这里，我们没有这样的模型，因此估计状态-动作对的值，即动作值函数，要更有吸引力。一般来说，这可以像上面展示的值函数那样精确完成，只有一个复杂之处：可能存在多个状态-动作对从未被访问过，如果没有结果来平均它们的值估计器，那么估计器将不会改进。

这与**探索-利用权衡**（在[第一部分](https://medium.com/towards-data-science/introduction-to-reinforcement-learning-and-solving-the-multi-armed-bandit-problem-e4ae74904e77)中介绍）以及持续探索有关。保证这一点的假设之一是，从一个随机的状态/动作组合开始一个回合，并要求所有动作都有非零的概率。这被称为**探索开始**假设。我们将将其实现与下一节，MC 控制相结合。

## 蒙特卡洛控制

如[动态规划帖子](https://medium.com/towards-data-science/introducing-markov-decision-processes-setting-up-gymnasium-environments-and-solving-them-via-e806c36dc04f)中所述，我们将使用广义策略迭代（GPI）——策略评估和策略改进的迭代步骤。

这个过程本身并没有什么特别之处——除了我们需要做出两个（不太可能）的假设才能使其工作：我们需要探索开始的假设，并且我们需要对策略评估的内循环进行无限多步的处理。

后者我们可以相对容易地移除，类似于 DP 文章中描述的：提前中断策略评估循环是可以接受的，只让策略的价值接近最优值而不是达到它——极端情况是文章中展示的价值迭代。

现在，我们将保持探索开始的假设，并展示一个与之相关的控制算法——并在文章的最后部分展示如何去除这个假设。

我在本文的开头提到，这里的困难在理论上开始增加——但实际实现这些算法也让我尝试了几次，我发现了一些小小的“技巧和调整”，使它们能够工作——我将在介绍相应算法时解释这些。

### 带有探索开始的蒙特卡洛控制

这就是使用 ES 的 MC 控制的伪代码的样子：

![Image from [1]](../Images/85db09a1b027dd95c2052569cea5f72b.png)

Image from [1]

现在让我们将其翻译成 Python 代码：

我们遇到的第一大困难是如何保证 ES 假设：gymnasium [2]，以及一般的 RL 环境都不是为了跳转到任意状态而设计的。相反，你通常初始化环境，然后从这个起始状态进行操作（例如，一个问题是历史：如果你跳转到随机状态，你将如何生成可能需要的历史帧？）。

可能可以“破解”gymnasium，或者实现自定义环境以生成随机状态（如果你们知道其他/更好的方法，请通过评论告诉我！），但我决定实现一个函数，生成环境的几个可能状态，然后从这个列表中进行采样。

这个函数会被多次调用（对于每个生成的场景），因此我们希望缓存这个昂贵的生成过程。然而，例如，可用的 [functools.lrucache](https://docs.python.org/3/library/functools.html#functools.lru_cache) 装饰器在确定 gymnasium 环境中的相等性时存在问题——所以我实现了一个自定义的缓存装饰器，忽略第一个（环境）参数（另一个选择可能是覆盖环境的 equals 方法）：

```py
def call_once(func):
    """Custom cache decorator
    ignoring the first argument.
    """
    cache = {}

    def wrapper(*args, **kwargs):
        key = (func.__name__, args[1:])
        assert not kwargs, "We don't support kwargs atm"
        if key not in cache:
            cache[key] = func(*args)
        return cache[key]

    return wrapper

@call_once
def generate_possible_states(
    env: ParametrizedEnv, num_runs: int = 100
) -> list[tuple[int, ParametrizedEnv]]:
    """Generate possible states of an environment.
    For this, iteratively increase the set of already known
    states by picking a random state and following a random
    policy from then on, noting down new states.

    Args:
        env: environemnt to use
        num_runs: number of discover loops

    Returns:
        list containing found states - which are tuples of states (observations)
        and the gym environment reprsenting that state
    """
    _, action_space = get_observation_action_space(env)

    observation, _ = env.env.reset()
    possible_states = [(observation, copy.deepcopy(env))]

    for _ in range(num_runs):
        observation, env = random.choice(possible_states)
        env = copy.deepcopy(env)
        terminated = truncated = False
        while not terminated and not truncated:
            action = np.random.choice([a for a in range(action_space.n)])
            observation, _, terminated, truncated, _ = env.env.step(action)
            if observation in set([state for state, _ in possible_states]):
                break
            else:
                if not terminated and not truncated:
                    possible_states.append((observation, env))

    return possible_states

def generate_random_start(env: ParametrizedEnv) -> tuple[int, ParametrizedEnv]:
    """Pick a random starting state.
    For that, first generate all possible
    states (cached), then pick a random
    state from these.
    """
    possible_states = generate_possible_states(env)
    observation, env = random.choice(possible_states)
    return copy.deepcopy(observation), copy.deepcopy(env)
```

如您所见，`generate_possible_states` 递归地构建一组可能的状态：为此，我们首先从一个已知的州中选择一个状态，然后执行随机动作，同时记录所有新的状态。

此外，我们实现了一个辅助函数来生成遵循特定策略的场景：

```py
def generate_episode(
    env: ParametrizedEnv,
    pi: np.ndarray,
    exploring_starts: bool,
    max_episode_length: int = 20,
) -> list[tuple[Any, Any, Any]]:
    """Generate an episode following the given policy.

    Args:
        env: environment to use
        pi: policy to follow
        exploring_starts: true when to follow exploring state assumption (ES)

    Returns:
        generated episode
    """
    _, action_space = get_observation_action_space(env)

    episode = []

    observation, _ = env.env.reset()

    if exploring_starts:
        # Pick random starting state if ES
        observation, env = generate_random_start(env)

    terminated = truncated = False
    initial_step = True

    while not terminated and not truncated:
        if initial_step and exploring_starts:
            # Pick random action initially if ES
            action = np.random.choice([a for a in range(action_space.n)])
        else:
            action = np.random.choice(
                [a for a in range(action_space.n)], p=pi[observation]
            )
        initial_step = False

        observation_new, reward, terminated, truncated, _ = env.env.step(action)

        episode.append((observation, action, reward))

        # Terminate episodes in which agent is stuck
        if len(episode) > max_episode_length:
            break

        observation = observation_new

    return episode
```

当使用 ES 时，第一次动作选择是 100%随机的 - 否则我们根据策略分布在每个步骤中采样动作。尽早终止“卡住”的剧集非常重要：因为在 MC 方法中，我们播放完整的剧集，并在之后更新我们的策略，可能会出现策略卡在某些非理想动作上，导致循环访问序列（例如，在左上角向左转 - 这个动作没有任何效果）。为了避免无限期等待（或直到环境终止），我们在经过一定数量的步骤后就会中断。

使用这个，我们最终可以实施上面介绍的 MC ES 算法：

```py
def mc_es(env: ParametrizedEnv) -> np.ndarray:
    """Solve passed Gymnasium env via Monte Carlo
    with exploring starts.

    Args:
        env: env containing the problem

    Returns:
        found policy
    """
    observation_space, action_space = get_observation_action_space(env)

    pi = (
        np.ones((observation_space.n, action_space.n)).astype(np.int32) / action_space.n
    )
    Q = np.zeros((observation_space.n, action_space.n))

    returns = defaultdict(list)
    num_steps = 1000

    for t in range(num_steps):
        episode = generate_episode(env, pi, True)

        G = 0.0
        for t in range(len(episode) - 1, -1, -1):
            s, a, r = episode[t]
            G = env.gamma * G + r
            prev_s = [(s, a) for (s, a, _) in episode[:t]]
            if (s, a) not in prev_s:
                returns[s, a].append(G)
                Q[s, a] = statistics.fmean(returns[s, a])
                if not all(Q[s, a] == Q[s, 0] for a in range(action_space.n)):
                    for a in range(action_space.n):
                        pi[s, a] = 1 if a == np.argmax(Q[s]) else 0

    return np.argmax(pi, 1)
```

将 Python 映射到上面的伪代码应该是相对简单的 - 但我需要添加的一个重要补充是在更新策略之前进行等式检查：在生成剧集时可能会找不到非零奖励，因此策略更新最初可能会最大化某些动作而没有信息。

### 无探索起始的蒙特卡洛控制

上面我们已经看到了一个基于 ES 假设的第一个 MC 控制方法。但我们也亲身体验了，与这个假设一起工作是多么笨拙 - 因此，在本文的剩余部分，我们将介绍两种无需此假设的方法。

通常，为了使这可行，我们必须确保所有状态-动作对都将无限期地被探索（*），并且有两种方法可以帮助我们实现这一点：*在线*方法和*离线*方法。在线方法试图改进生成数据的策略，而离线方法可以在生成数据时从不同的、行为策略中改进目标策略。

在这里，我们从一个在线策略方法开始，然后稍后介绍一个离线策略方法。到目前为止，我们考虑的所有方法都是在线策略方法，因为只有一个策略 - 我们用它来生成数据，并且我们直接优化它。为了满足在线策略方法中的(*)，想法是保持策略“软”，而不是我们上面所做的“硬”更新。也就是说，当我们更新策略以指向具有最大`Q`值的动作时，我们不会完全走向一个确定性策略，而是只将策略移动到这样的确定性策略，同时保持

![图片来自[1]](../Images/4b1f4d952c3fa0dcf04f1f6f34b5d1bc.png)

图片来自[1]

对于所有状态和动作。

但除此之外，与上面介绍的 MC ES 没有太大区别，结构上的相似性应该是显而易见的：

![图片](img/0493f2304dc77a9d94d9bcb097ac87eb.png)

对于 Python 实现也是一样：

```py
def on_policy_mc(env: ParametrizedEnv) -> np.ndarray:
    """Solve passed Gymnasium env via on-policy Monte
    Carlo control.

    Args:
        env: env containing the problem

    Returns:
        found policy
    """
    observation_space, action_space = get_observation_action_space(env)

    pi = (
        np.ones((observation_space.n, action_space.n)).astype(np.int32) / action_space.n
    )
    Q = np.zeros((observation_space.n, action_space.n))

    returns = defaultdict(list)
    num_steps = 1000

    for _ in range(num_steps):
        episode = generate_episode(env, pi, False)

        G = 0.0
        for t in range(len(episode) - 1, -1, -1):
            s, a, r = episode[t]
            G = env.gamma * G + r
            prev_s = [(s, a) for (s, a, _) in episode[:t]]
            if (s, a) not in prev_s:
                returns[s, a].append(G)
                Q[s, a] = statistics.fmean(returns[s, a])
                if not all(Q[s, a] == Q[s, 0] for a in range(action_space.n)):
                    A_star = np.argmax(Q[s, :])
                    for a in range(action_space.n):
                        pi[s, a] = (
                            1 - env.eps + env.eps / action_space.n
                            if a == A_star
                            else env.eps / action_space.n
                        )

    return np.argmax(pi, 1)
```

**离线策略蒙特卡洛控制**

要介绍离策略方法，我们需要更长的时间。它们的起源来自于我们对在线策略方法所做出的妥协：我们希望学习一个最优策略，但仍然需要继续探索。实际上，到目前为止所提出的在线策略方法正是为了解决这种妥协：它们学习一个*近似最优*的策略，同时仍然进行探索。使用两个策略似乎更加直观：一个用于优化目标策略，另一个用于探索和生成数据。

由于这个原因，离策略方法实际上更通用、更强大（并且一些最著名的强化学习算法，如[Q-Learning](https://en.wikipedia.org/wiki/Q-learning)，都是离策略方法）——但通常具有更高的方差，并且收敛速度较慢。

对于大多数离策略方法来说，使用[重要性采样](https://medium.com/towards-data-science/introduction-to-sampling-methods-c934b64b6b08)是常见的：因为我们想要计算目标策略的期望，但实际上是从不同的策略中采样的，所以期望是偏离的——有偏的。重要性采样以某种方式缩放观察到的值，使得结果估计再次正确。由于空间限制，我在这里不进行更详细的介绍，但希望读者参考链接文章或任何其他信息来源以获取更多信息。

> [**采样方法简介**](https://towardsdatascience.com/introduction-to-sampling-methods-c934b64b6b08)
> 
> [**使用重要性采样进行方差减少**](https://towardsdatascience.com/variance-reduction-with-importance-sampling-4e5ca4b1c5a7)

要将此应用于强化学习，我们再次从预测问题开始。首先，让我们看看遵循策略π时发生状态-动作轨迹的概率：

![来自[1]的图片](../Images/9297570e43c07181fb2620dfd7d05555.png)

来自[1]的图片

现在我们引入我们的两个策略：π是我们的目标策略，我们想要优化的策略，而`b`是我们的行为策略——用于生成数据的策略。我们需要覆盖率假设：如果π下采取某些动作，那么在`b`下也需要有非负概率——这意味着`b`在状态中不与π相同的情况下，需要是一个随机策略。

接下来，我们计算在π和`b`下发生轨迹的概率比率：

![来自[1]的图片](../Images/20a032e7a0d449340087864d04d2ce71.png)

来自[1]的图片

便利的是，环境本身的任何属性，例如转移概率，都消失了，我们只剩下策略比率。

我们需要这个来用于离策略预测，因为我们想要从由`b`收集的数据中估计策略π的值——这意味着期望

![来自[1]的图片](../Images/6a1478eafb242f8f596b70ffc75781a1.png)

来自[1]的图片

将是错误的。但是，幸运的是，我们可以通过重要性采样来解决这个问题：

![来自[1]的图片](../Images/17ba224b26bb64d89267aeb43fddc9dc.png)

来自[1]的图片

具体应用于强化学习预测问题，我们得到：

![图片来自[1]](../Images/6dc990fa71bfffa6b7ab4028dda48ef2.png)

图片来自[1]

这看起来应该非常熟悉：状态的预测值简单地说就是（重要性采样校正后的）平均回报（我们除以用于计算期望的状态数量——典型的蒙特卡洛期望）。

但对于我们的算法，我们实际上会使用加权重要性采样：

![图片来自[1]](../Images/87dbdf668fea24af10f46ac4ee34756c.png)

图片来自[1]

即，它也包括在分母中的重要性采样权重，即计算加权平均值（请注意，分子和分母的权重通常不会相互抵消，因为它们出现在求和中）。

在我看来，Sutton 非常巧妙地解释了这一直觉：如果我们只观察到一个回报，加权重要性采样的权重将会相互抵消。期望将会偏离/有偏差（它将产生`v_b`），但鉴于我们只观察到了这一点，这似乎是合理的。对于普通的重要性采样，期望总是正确的，但会非常极端——即想象重要性采样权重为 10 或 100。一般来说，加权重要性采样是有偏差的（尽管偏差随着样本量的增加而趋向于 0），但比普通的重要性采样具有更低的方差，后者可能具有无界（无限）的方差。

因此，回到离策略 MC 预测——我们想要形成以下估计：

![图片来自[1]](../Images/f78518cd8188adabf4763c064f663f48.png)

图片来自[1]

当然，我们可以在每一步单独计算这个测量值——也就是说，保持一个权重和回报的列表，并计算相应的值。

然而，Sutton 立即引入了一种增量方法来节省内存。在这种情况下，我们只需要存储先前的估计并使用新值来更新它，类似于我们在关于多臂老虎机的帖子中引入的[增量更新](https://medium.com/towards-data-science/introduction-to-reinforcement-learning-and-solving-the-multi-armed-bandit-problem-e4ae74904e77)：

![图片来自[1]](../Images/23e720cda5622ee0fb7f32fb8d2c4f3c.png)

图片来自[1]

此外，我们还需要保持到目前为止累积权重的运行估计：

![图片来自[1]](../Images/828c5fcdc6a0bc3efe828a10a1a76ca6.png)

图片来自[1]

对于我来说，并不明显地看出这些公式确实是加权重要性采样的增量版本。但请相信我，它们是正确的。在这里省略证明以保持文章简洁，同时也因为我认为这并不太多地帮助理解——但这样做是 Sutton 书中第 5.10 个练习（如果你谷歌，你可以在网上找到这个问题的解决方案）。然而，我可以想象一个更简单、非增量版本的算法可能有助于理解——因此，你将在本章末尾找到它。

使用这种增量更新方案，MC 离策略预测看起来如下：

![图片来自[1]](../Images/001db90e4427d43f819d0da513c20e16.png)

图片来自[1]

因此，让我们直接进入离策略 MC 控制：

![图片来自[1]](../Images/71b97cb9d89e2cbcd17606620fc86270.png)

图片来自[1]

我们看到完全相同的重要性采样更新模式，但现在我们也在更新策略。注意，上面的 `W != 0` 检查现在被替换为“break”，当所选动作不对应于 π 时（这意味着 `W = 0`，因为 π 是确定性的）。同样，更新规则也是 `1/b(...)` 而不是 `π(...)/b(...)`。

这现在可以翻译成 Python 1:1：

```py
def off_policy_mc(env: ParametrizedEnv) -> np.ndarray:
    """Solve passed Gymnasium env via off-policy Monte
    Carlo control.

    Args:
        env: env containing the problem

    Returns:
        found policy
    """
    observation_space, action_space = get_observation_action_space(env)

    Q = np.zeros((observation_space.n, action_space.n))
    C = np.zeros((observation_space.n, action_space.n))
    pi = np.argmax(Q, 1)

    num_steps = 1000

    for _ in range(num_steps):
        b = np.random.rand(int(observation_space.n), int(action_space.n))
        b = b / np.expand_dims(np.sum(b, axis=1), -1)

        episode = generate_episode(env, b, False)

        G = 0.0
        W = 1
        for t in range(len(episode) - 1, -1, -1):
            s, a, r = episode[t]
            G = env.gamma * G + r
            C[s, a] += W
            Q[s, a] += W / C[s, a] * (G - Q[s, a])
            pi = np.argmax(Q, 1)
            if a != np.argmax(Q[s]):
                break
            W *= 1 / b[s, a]

    return pi
```

为了完成这篇帖子，正如承诺的那样，我们将展示萨顿增量算法的一个“更简单”和更直观的版本 – 即我们将实现“纯”权重采样而不进行增量更新。我相信这有助于理解，并且很好地展示了权重采样实际上是如何使用的，逐个形成所有所需的项：

```py
def off_policy_mc_non_inc(env: ParametrizedEnv) -> np.ndarray:
    """Solve passed Gymnasium env via on-policy Monte
    Carlo control - but does not use incremental algorithm
    from Sutton for updating the importance sampling weights.

    Args:
        env: env containing the problem

    Returns:
        found policy
    """
    observation_space, action_space = get_observation_action_space(env)

    Q = np.zeros((observation_space.n, action_space.n))

    num_steps = 10000
    returns = defaultdict(list)
    ratios = defaultdict(list)

    for _ in range(num_steps):
        b = np.random.rand(int(observation_space.n), int(action_space.n))
        b = b / np.expand_dims(np.sum(b, axis=1), -1)

        episode = generate_episode(env, b, False)

        G = 0.0
        ratio = 1
        for t in range(len(episode) - 1, -1, -1):
            s, a, r = episode[t]
            G = env.gamma * G + r

            # Create current target policy,
            # which is the argmax of the Q function,
            # but gives equal weighting to tied Q values
            pi = np.zeros_like(Q)
            pi[np.arange(Q.shape[0]), np.argmax(Q, 1)] = 1
            uniform_rows = np.all(Q == Q[:, [0]], axis=1)
            pi[uniform_rows] = 1 / action_space.n

            ratio *= pi[s, a] / b[s, a]
            if ratio == 0:
                break

            returns[s, a].append(G)
            ratios[s, a].append(ratio)

            Q[s, a] = sum([r * s for r, s in zip(returns[s, a], ratios[s, a])]) / sum(
                [s for s in ratios[s, a]]
            )

    Q = np.nan_to_num(Q, nan=0.0)

    return np.argmax(Q, 1)
```

让我们在这里深入探讨一下。正如我们非常第一个 MC 控制算法（MC ES），我们想要收集和平均所有状态-动作对的回报 – 只不过在这里我们做的是每次访问 MC 而不是首次访问（因此不需要检查这对是否在场景的其他地方已经出现）。因此，非常相似地，我们通过生成场景并平均收集到的回报来构建我们的 `Q` 函数 – 然而，在这里我们不是简单地平均，而是使用（加权）重要性采样。我们需要计算的数量是：

![图片来自[1]](../Images/f20ad09e66a1a0224f1a1e49eb1486fd.png)

图片来自[1]

集合 τ 表示所有访问过状态 `s` 的时间步长 – 对于首次访问 MC，它只会包括所有首次访问 `s` 的时间步长（此外，记住我们处理的是状态-动作对 – 但萨顿引入了基于状态的权重采样，我将在这里为了简单起见遵循）。忽略权重采样权重，这个公式将正好产生 MC ES – 对于每个状态的出现，我们收集其相应的回报 `G_t` 并平均。现在，此外我们还需要重要性采样权重 s—固定我们的有偏估计。这些是：

![图片来自[1]](../Images/b367858016af73d78ddeb0ed3279185f.png)

图片来自[1]

因此，除了跟踪每个访问过的状态-动作对的回报外，我们用这个数量填充比率。要生成它，在运行反向场景时，我们迭代地计算 `p_{T-1:T-1}`，`p_{T-2:T-1}` 等等，并将这个运行计算存储在 `ratio` 中 – 我们在每一步将这个计算追加到比率中。为此，我们实时计算一个当前的目标策略 π 以估计正确的权重 – 这只是从当前的 `Q` 获得的确定性策略，但我们平均解决冲突。

这种方法（和其他所有方法一样）是有效的，但我仍然从经验上发现，它需要比增量离线 MC 控制算法多 10 倍的回合数才能保证收敛——这是出乎意料的。我的理解是，我这里只是简单地实现了一个具有完全相同功能的非增量版本。但最终我停止了调试，希望这个额外的实现能更清晰地展示离线 MC 控制的工作原理。如果你有任何问题、评论或建议/解决方案——特别是为什么结果不同——请告诉我！

## 摘要

这就结束了这篇文章。我希望你喜欢这次阅读，并从中获得了信息。如果你喜欢，请不要忘记点赞或评论，并在这里关注我，以便获得本系列未来文章的通知！

让我们总结一下：在这篇文章中，我们遵循了 Sutton 的书 [1] 的第五章，介绍了强化学习中的蒙特卡洛方法。MC 方法仅从经验中学习，不需要模型——这是一个令人震惊且令人兴奋的机会。与之前的文章一样，我们从一个预测问题开始——解释了如何使用 MC 方法预测策略的价值。

接下来，我们转向控制——实际上是找到一个好的（最优）策略。我们从一个使用 *探索性* *起始点*（ES）假设的 MC 控制算法开始——即每个状态-动作对都会以非零概率无限期地探索。之后，我们尝试移除 ES 假设——首先列出一种在线策略算法，它不输出确定性的策略，而是一个 ε-贪婪的近似最优策略。然后，我们打开了离线策略算法的强大工具箱：保持一个目标和行为策略，并使用重要性采样来修正从（错误的）策略中采样得到的偏差期望。Sutton 提出了一种优雅的增量算法，我们也进行了介绍。最终，我们还介绍了一种非增量离线 MC 控制算法——这可能会帮助理解和展示如何以简单的方式实现离线 MC 控制算法，而不需要任何优化技巧。

如往常一样，你可以在 [GitHub](https://github.com/hermanmichaels/rl_book) 上找到所有代码。感谢阅读！

**本系列的其他文章**

+   第一部分：[强化学习简介和解决多臂老虎机问题](https://medium.com/towards-data-science/introduction-to-reinforcement-learning-and-solving-the-multi-armed-bandit-problem-e4ae74904e77)

+   第二部分：[介绍马尔可夫决策过程，设置 Gymnasium 环境，并通过动态规划方法解决它们](https://towardsdatascience.com/introducing-markov-decision-processes-setting-up-gymnasium-environments-and-solving-them-via-e806c36dc04f)

**参考文献**

[1] [`incompleteideas.net/book/RLbook2020.pdf`](http://incompleteideas.net/book/RLbook2020.pdf)

[2] [`github.com/Farama-Foundation/Gymnasium`](https://github.com/Farama-Foundation/Gymnasium)
