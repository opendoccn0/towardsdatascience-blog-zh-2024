# 强化学习 101：Q-Learning

> 原文：[`towardsdatascience.com/reinforcement-learning-101-q-learning-27add4c8536d`](https://towardsdatascience.com/reinforcement-learning-101-q-learning-27add4c8536d)

![由 DALLE 生成的图像](img/18720786884f397bc587c05ceb2769fb.png)

由 DALLE 生成的图像

在上一篇文章中，我们涉足强化学习（RL）的世界，涵盖了基础知识，例如代理如何从其环境中学习，重点关注一个简单的设置，即 GridWorld。我们回顾了基本要素——动作、状态、奖励以及如何在环境中导航。如果你是新手或者需要快速回顾，那么在深入之前再次查看那篇文章以牢固掌握基础知识可能是个好主意。

> [**强化学习 101：构建 RL 代理**](https://towardsdatascience.com/reinforcement-learning-101-building-a-rl-agent-0431984ba178)

今天，我们准备更进一步。我们将探索 RL 的更复杂方面，从简单的设置转向动态、不断变化的环境以及更复杂的代理导航方式。我们将深入研究马尔可夫决策过程（MDP）的概念，这对于理解 RL 在更深层面上如何工作非常重要。此外，我们将更详细地研究 Q-learning，这是 RL 中的一个关键算法，展示了代理如何在像 GridWorld 这样的地方学习做出明智的决策，即使情况不断变化。

* * *

**索引** **· 1: 超越基础** ∘ 1.1: 动态环境

**· 2: 马尔可夫决策过程** ∘ 2.1: 理解 MDP ∘ 2.2: MDP 背后的数学 ∘ 2.3: 贝尔曼方程背后的数学

**· 3: 深入 Q-Learning** ∘ 3.1: Q-Learning 的基础 ∘ 3.2: Q-Learning 背后的数学

**· 4: 从零开始学习 Q-Learning** ∘ 4.1: GridWorld 环境 ∘ 4.2: Q-Learning 类

**· 5: 下一步和未来方向** ∘ 5.1: 当前问题和局限性 ∘ 5.2: 下一步

**· 6: 结论**

* * *

## 1: 超越基础

### 1.1: 动态环境

当我们最初开始探索强化学习（RL）时，我们关注的是简单、不变的世界。但随着我们转向动态环境，事情变得更有趣。与一切保持不变的传统设置不同，动态环境完全是关于变化。障碍物移动，目标转移，奖励变化，使这些设置更接近现实世界的不可预测性。

**动态环境有什么特别之处？** 动态环境对于教会代理适应至关重要，因为它们模仿了我们每天面临的持续变化。在这里，代理不仅需要找到到达目标的最快路线，还需要根据障碍物移动、目标位置变化以及奖励的增加或减少调整他们的策略。这种持续的学习和适应可能导致真正的智能。

回到我们在上一篇文章中创建的环境，GridWorld，一个内部有障碍物的 5×5 棋盘。在这篇文章中，我们将增加一些复杂性，使障碍物随机移动。

**动态环境对强化学习智能体的影响**动态环境训练强化学习智能体变得更加稳健和智能。智能体学会实时调整策略，这是在变化无常的现实中导航的关键技能。

面对不断变化的挑战集，智能体必须做出更细致的决策，在追求即时奖励和未来潜在收益之间取得平衡。此外，在动态环境中训练的智能体更能将学习推广到新的、未见过的情况，这是智能行为的关键指标。

## 2：马尔可夫决策过程

### 2.1：理解 MDP

在我们深入探讨 Q 学习之前，让我们先介绍马尔可夫决策过程，简称 MDP。将 MDP 视为强化学习的 ABC。它提供了一个整洁的框架，用于理解智能体如何根据其周围环境做出决策和学习。想象一下 MDP 就像一个棋盘游戏。每个方格代表智能体可能遇到的可能情况（状态），它可以采取的动作（行动），以及每次行动后获得的分数（奖励）。主要目标是尽可能多地收集分数。

与我们在上一篇文章中介绍的经典强化学习框架不同，该框架侧重于在广义上讨论状态、动作和奖励的概念，MDP 通过引入转移概率和政策优化为这些概念增加了结构。虽然经典框架为理解强化学习奠定了基础，但 MDP 更深入地挖掘，提供了一个数学基础，该基础考虑了从一个状态移动到另一个状态的概率，并随着时间的推移优化决策过程。这种详细的方法有助于弥合理论学习和实际应用之间的差距，特别是在结果部分不确定且部分受智能体控制的环境中。

**转移概率**理想情况下，我们会在采取行动后确切地知道接下来会发生什么。但生活，就像 MDP 一样，充满了不确定性。转移概率是预测接下来会发生什么的规则。如果我们的游戏角色跳跃，他们会安全着陆还是跌倒？如果调高恒温器，房间会达到期望的温度吗？

现在想象一个迷宫游戏，其中智能体的目标是找到出口。在这里，状态是它在迷宫中的位置，动作是它移动的方向，而奖励来自于以更少的移动走出迷宫。

MDP 以这种方式构建场景，帮助强化学习智能体确定在不同状态下最佳的行动以最大化奖励。通过反复“玩”这个“游戏”，智能体学习在每个状态下哪些行动最有效，以获得最高分数，尽管存在不确定性。

### 2.2：MDP 背后的数学

要了解强化学习中马尔可夫决策过程（MDP）的实质，深入其数学原理至关重要。MDP 为我们提供了一个坚实的框架，用于在事物不可完全预测且存在选择空间时做出决策。让我们分解主要的数学元素，以全面了解 MDP。

**MDP 的核心组件**MDP 由一个元组 (*S*, *A*, *P*, *R*, *γ*) 定义，其中：

+   *S* 是一组状态，

+   *A* 是一组动作，

+   *P* 是状态转移概率矩阵，

+   *R* 是奖励函数，并且

+   *γ* 是折现因子。

虽然我们在上一篇文章中涵盖了状态、动作和折现因子的数学原理，但现在我们将介绍状态转移概率和奖励函数的数学原理。

**状态转移概率**状态转移概率 *P*(*s*′ ∣ *s*, *a*) 定义了在采取动作 *a* 后从状态 *s* 转移到状态 *s*′ 的概率。这是 MDP 的一个核心元素，它捕捉了环境的动态。数学上，它表示为：

![状态转移概率公式 - 作者图片](img/0cc037ab67d3b7ac6cb4bfc7259fcdf4.png)

状态转移概率公式 – 作者图片

这里：

+   *s*: 采取动作之前的代理当前状态。

+   *a*: 代理在状态 *s* 下采取的动作。

+   *s*′: 采取动作 *a* 后代理发现自己所处的后续状态。

+   *P*(*s*′ ∣ *s*, *a*): 在状态 *s* 下采取动作 *a* 导致状态 *s*′ 的概率。

+   Pr⁡ 表示概率，*St*​ 代表时间 *t* 的状态。

+   *St*+1 是在时间 *t* 采取动作 *At* 后的时间 *t*+1 的状态。

这个公式捕捉了环境随机性的本质。它承认，由于环境中的固有不确定性，在相同状态下采取相同动作不一定总是导致相同的结果。

考虑一个简单的网格世界，其中代理可以向上、向下、向左或向右移动。如果代理尝试向右移动，有 90% 的概率成功向右移动 (*s*′=right)，有 5% 的概率滑倒并向上移动 (*s*′=up)，还有 5% 的概率滑倒并向下移动 (*s*′=down)。没有向左移动的概率，因为它与预期动作的方向相反。因此，对于从状态 *s* 采取的动作 *a*=right，状态转移概率可能如下所示：

+   *P*(right ∣ *s*, right) = 0.9

+   *P*(up ∣ *s*, right) = 0.05

+   *P*(down ∣ *s*, right) = 0.05

+   *P*(left ∣ *s*, right) = 0

理解和计算这些概率对于代理做出明智的决策是基本的。通过预测每种可能结果的可能性，代理可以评估与不同动作相关的潜在奖励和风险，引导它做出最大化预期回报的决策。

在实践中，虽然精确的状态转换概率可能并不总是已知或可以直接计算，但各种强化学习算法都力求估计或学习这些动态以实现最优决策。这个过程是智能体有效导航和与环境交互的核心。

**奖励函数**奖励函数 *R*(*s*, *a*, *s*′) 指定了在从状态 *s* 转换到状态 *s*′ 并采取行动 *a* 后所获得的即时奖励。它可以以各种方式定义，但常见的形式是：

![奖励函数 - 图片由作者提供](img/61ab70eb97c95dbc0d6f91fa4cb0b556.png)

奖励函数 – 图片由作者提供

这里：

+   *Rt*+1​: 这是采取动作后的下一个时间步长获得的奖励，这可能会根据环境的随机元素而变化。

+   *St*​=*s*: 这表示时间 *t* 时的当前状态。

+   *At*​=*a*: 这是在时间 *t* 状态 *s* 下智能体采取的动作。

+   *St*+1​=*s*′: 这表示在采取动作 *a* 后的下一个时间步长 *t*+1 的状态。

+   E[*Rt*+1​ ∣ *St*​=*s*, *At*​=*a*, *St*+1​=*s*′]: 这表示在状态 *s* 采取行动 *a* 并最终到达状态 *s*′ 后的期望奖励。期望 E 是在考虑环境的概率性质的所有可能结果上取的。

从本质上讲，这个函数计算智能体预期在做出特定动作后获得的平均或期望奖励。它考虑了环境的不可确定性，因为在同一状态下采取相同动作可能不会总是导致相同的状态或奖励，因为状态转换是概率性的。

例如，如果一个智能体处于表示其在网格中位置的状态，并且采取一个动作移动到另一个位置，奖励函数将计算该动作的期望奖励。如果移动到那个新位置意味着达到目标，奖励可能会很高。如果意味着遇到障碍，奖励可能会很低，甚至可能是负数。奖励函数封装了环境的目标和规则，激励智能体采取能够最大化其累积奖励的行动。

**策略**策略 *π* 是智能体遵循的策略，其中 *π*(*a* ∣ *s*) 定义了在状态 *s* 采取行动 *a* 的概率。策略可以是确定性的，其中每个状态的动作被明确定义，或者随机性的，其中动作根据概率分布进行选择：

![策略函数 - 图片由作者提供](img/1392dd78d81386b1599b28c6820337b2.png)

策略函数 – 图片由作者提供

+   *π*(*a*∣*s*): 智能体在状态 *s* 下采取行动 *a* 的概率。

+   Pr(*At*​=*a*∣*St*​=*s*): 在时间 *t* 给定当前状态 *s* 时采取行动 *a* 的条件概率。

让我们考虑一个简单的例子，一个自主出租车在城市中导航。在这里，状态是城市网格中的不同交叉口，而动作是在每个交叉口可能采取的行动，例如“左转”、“直行”、“右转”或“搭载乘客”。

策略 *π* 可能规定在某个交叉口（状态）时，出租车对每个动作有以下概率：

+   *π*(‘turn left’∣intersection) = 0.1

+   *π*(‘go straight’∣intersection) = 0.7

+   *π*(‘turn right’∣intersection) = 0.1

+   *π*(‘pick up passenger’∣intersection) = 0.1

在这个例子中，策略是随机的，因为每个动作都与概率相关联，而不是一个确定的结果。出租车最有可能直行，但有一定几率采取其他行动，这可能是由于交通状况、乘客请求或其他变量。

策略函数指导智能体选择它认为将最大化预期回报或奖励的行动，基于其当前的知识或策略。随着时间的推移，随着智能体的学习，策略可能会更新以反映产生更好结果的新策略，使智能体的行为更加复杂，并更好地实现其目标。

**价值函数**一旦我定义了状态、动作和策略，我们可以问自己以下问题

> 如果我从这里开始并遵循我的游戏计划，我能期望在长期获得哪些奖励？

答案在价值函数 *Vπ*(*s*) 中，它给出了从状态 *s* 开始并遵循策略 *π* 后的预期回报：

![价值函数 - 作者图片](img/4d8e7e8642b7c461b7a70f05a06443ec.png)

价值函数 – 作者图片

其中：

+   *Vπ*(*s*)：在策略 *π* 下状态 *s* 的价值。

+   *Gt*：从时间 *t* 以后的累计折现回报。

+   E*π*[*Gt*∣*St*=*s*]：从状态 *s* 开始，遵循策略 *π* 的预期回报。

+   *γ*：介于 0 和 1 之间的折现因子，它决定了未来奖励的现值——一种表达即时奖励比遥远奖励更确定的方式。

+   *Rt*+*k*+1：在时间 *t*+*k*+1 收到的奖励，这是 *k* 步之后的奖励。

+   ∑*k*=0∞：从时间 *t* 以后的折现奖励的总和。

想象一个游戏，你有一个网格，其中包含不同的方块，每个方块代表一个状态，具有不同的得分（奖励）。你有一个策略 *π*，它告诉你从当前方块移动到其他方块的概率。你的目标是收集尽可能多的分数。

对于特定的方块（状态 *s*），价值函数 *Vπ*(*s*) 将会是您根据策略 *π* 移动到网格中该方块所能收集的预期总点数，并按您收到它们的时间距离进行折现。如果您的策略是始终移动到具有最高即时点数的方块，那么 *Vπ*(*s*) 将会反映从 *s* 开始并按照 *π* 移动到其他方块所期望收集的点数总和，理解为未来可用的点数略低于现在可用的点数（由于折现因子 *γ*）。

以这种方式，价值函数有助于量化给定特定策略的状态的长期吸引力，并在代理的学习过程中发挥关键作用，以改进其策略。

**动作值函数**这个函数更进一步，估计在特定状态下采取特定行动的预期回报，然后遵循策略。就像说：

> 如果我现在采取这个行动并坚持我的策略，我可能会看到什么奖励？

虽然价值函数 V(s) 关注的是在策略下状态的价值，但没有指定初始行动。相比之下，动作值函数 Q(s, a) 将这一概念扩展到评估在状态中采取特定行动的价值，然后再继续执行策略。

动作值函数 *Qπ*(*s*, *a*) 代表在状态 *s* 采取行动 *a* 并随后遵循策略 *π* 的预期回报：

![动作值函数 - 作者图片](img/4045002f79cca8849c26df21138d8b07.png)

动作值函数 – 作者图片

+   *Qπ*(*s*, *a*)：在策略 *π* 下，在状态 *s* 采取行动 *a* 的价值。

+   *Gt*：从时间 *t* 开始的总折现回报。

+   E*π*[*Gt* ∣ *St*=*s*, *At*=*a*]：在状态 *s* 采取行动 *a* 后，遵循策略 *π* 的预期回报。

+   *γ*：折现因子，它决定了未来奖励的现值。

+   *Rt*+*k*+1：在时间 *t* 采取行动 *a* 后，经过 *k* 个时间步长所获得的奖励。

+   ∑*k*=0∞：从时间 *t* 开始的折现奖励的总和。

动作值函数告诉我们，如果我们从状态 *s* 开始，采取行动 *a*，然后遵循策略 *π*，预期的回报是什么。它不仅考虑了采取行动 *a* 所获得的即时奖励，还包括从那一刻起所有未来的奖励，并将它们折现到当前时间。

假设我们有一个简单的机器人吸尘器任务：清洁房间并返回其充电座。在这个场景中，状态可能代表吸尘器在房间内的位置，而行动可能包括“向前移动”、“向左转”、“向右转”或“返回充电座”。

动作值函数 *Qπ*(*s*, *a*) 帮助吸尘器确定房间每个部分每个行动的价值。例如：

+   *Qπ*(房间中间，‘向前移动’）将代表吸尘器如果从房间中间向前移动并继续按照其策略 *π* 清洁，所获得的预期总奖励。

+   *Qπ*(靠近码头，‘返回码头’）将代表返回充电码头充电的预期总奖励。

动作值函数将指导吸尘器做出最大化其总预期奖励的决定，例如在需要充电之前尽可能多地清洁。

在强化学习中，动作值函数对于许多算法至关重要，因为它有助于评估不同动作的潜力，并指导智能体如何更新其策略以在时间上提高其性能。

### **2.3：Bellman 方程背后的数学**

在马尔可夫决策过程的世界中，Bellman 方程是基本的。它们就像一张地图，帮助我们穿越决策的复杂领域，找到最佳策略或政策。这些方程的美丽之处在于它们如何简化大挑战——比如在游戏中找出最佳移动——为更易管理的部分。

它们为最优策略的形态奠定了基础——最大化时间上奖励的策略。在 Q 学习等算法中，特别重要，在这些算法中，智能体通过试错学习最佳动作，即使在面对意外情况时也能进行调整。

**Bellman 方程对于 *Vπ*(*s*)**此方程计算在策略 π 下处于状态 s 的预期回报（总未来奖励）。它总结了智能体可以期望从状态 s 开始接收的所有奖励，并考虑到策略 π 下每个后续状态-动作对的概率。本质上，它回答了，“如果我遵循这个策略，处于这个状态会怎样？”

![Bellman 方程对于 Vπ(s) - 作者图片](img/b8b9055925edb6c98a47c93694b0a46c.png)

Bellman 方程对于 *Vπ*(*s*) – 作者图片

+   *π*(*a*∣*s*) 是在策略 *π* 下，处于状态 *s* 时采取动作 *a* 的概率。

+   *P*(*s*′ ∣ *s*, *a*) 是在采取动作 *a* 后从状态 *s* 转移到状态 *s*′ 的概率。

+   *R*(*s*, *a*, *s*′) 是由于动作 *a* 从 *s* 转移到 *s*′ 后获得的奖励。

+   *γ* 是折现因子，它将未来奖励的价值低于即时奖励（0 ≤ *γ* < 1）。

+   *Vπ*​(*s*′) 是后续状态 *s*′ 的价值。

该方程通过考虑所有可能的行为 *a*，转移到新状态 *s*′ 的可能性，立即奖励 *R*(*s*, *a*, *s*′)，以及后续状态 *s*′ 的折现值来计算状态 *s* 的预期值。它封装了在不确定性下的规划本质，强调了即时奖励和未来收益之间的权衡。

**Qπ(s,a) 的贝尔曼方程**这个方程更进一步，通过评估在状态 s 中采取特定动作 a 的预期回报，然后遵循策略 π。它详细地查看特定动作的结果，提供如“如果我在这个状态下采取这个动作并坚持我的策略，我可以期望获得什么样的奖励？”这样的见解。

![贝尔曼方程 Qπ(s,a) - 图片由作者提供](img/b2d6a6e67076551e5a52ee97d6bfd92f.png)

Bellman Equation for *Qπ*(*s*,*a*) – 图片由作者提供

+   *P*(*s*′ ∣ *s*, *a*) 和 *R*(*s*, *a*, *s*′) 如上定义。

+   *γ* 是折现因子。

+   *π*(*a*′ ∣ *s*′) 是在策略 *π* 下，在下一个状态 *s*′ 中采取动作 *a*′ 的概率。

+   *Qπ*(*s*′, *a*′) 是在后续状态 s′ 中采取动作 *a*′ 的价值。

这个方程通过评估在特定状态 *s* 中采取特定动作 *a* 的预期效用来扩展状态值函数的概念。它考虑了通过遵循策略 *π* 从下一个状态 *s*′ 开始获得的即时奖励和折现的未来奖励。

这两个方程突出了状态（或状态-动作对）的价值与后续状态的价值之间的关系，提供了一种评估和改进策略的方法。

虽然 *V*(*s*) 和 *Q*(*s*, *a*) 值函数代表了强化学习中学习的核心目标——估计状态和动作的价值——但贝尔曼方程提供了计算这些值并使智能体能够随着时间的推移改进其决策的递归框架。

## 3: 深入了解 Q-Learning

既然我们已经建立了 Q-Learning 所需的所有基础知识，让我们深入行动！

### 3.1: Q-Learning 的基础

![由 DALLE 生成的图像](img/912cf0a867f1b82b84d63472b3c48201.png)

由 DALLE 生成的图像

Q-learning 通过试错来工作。特别是，智能体检查其周围环境，有时会随机选择路径来发现新的行走方式。在移动之后，智能体会看到发生了什么以及它获得了什么样的奖励。一个好的动作，比如接近目标，会获得正奖励。一个不太好的动作，比如撞到墙上，意味着负奖励。基于它所学的，智能体更新其指南，提高好动作的分数，降低坏动作的分数。随着智能体不断探索和更新其指南，它在选择最佳动作方面变得更加敏锐。

让我们使用之前的机器人吸尘器示例。一个由 Q-learning 驱动的机器人吸尘器可能最初会随机移动。但随着它不断进行，它会从其移动的结果中学习。

例如，如果向前移动意味着它清理了很多灰尘（获得高奖励），机器人会注意到在那个地方向前移动是一个很好的动作。如果向右转导致它撞到椅子（获得负奖励），它会学到在那个地方向右转不是最佳选择。

机器人构建的“作弊单”就是 Q 学习的全部。它是一系列值（称为 Q 值），帮助指导机器人的决策。在特定情况下，特定动作的 Q 值越高，该动作就越好。在多次清洁回合中，机器人通过每次移动不断细化其 Q 值，不断改进其作弊单，直到确定清洁房间和返回充电器的最佳方式。

### 3.2: Q 学习的数学原理

Q 学习是一种无模型的强化学习算法，旨在在给定当前状态下寻找最佳动作。它关于学习一个函数，这个函数将给出最佳动作以最大化总未来奖励。

**Q 学习更新规则：一个数学公式**Q 学习的数学核心在于其更新规则，该规则迭代地改进估计从特定状态采取某些动作的回报的 Q 值。以下是 Q 学习更新规则用数学术语表示：

![Q 学习更新公式 - 图像由作者提供](img/acf1aee1e336c1a3dc6fe84602e7f667.png)

Q 学习更新公式 – 图像由作者提供

让我们分解这个公式的组成部分：

+   *Q*(*s*, *a*): 对于给定状态 *s* 和动作 *a* 的当前 Q 值。

+   *α*: 学习率，一个确定新信息覆盖旧信息程度的因素。它是一个介于 0 和 1 之间的数字。

+   *R*(*s*, *a*): 在状态 *s* 采取动作 *a* 后获得的即时奖励。

+   *γ*: 折扣因子，也是一个介于 0 和 1 之间的数字，它将未来奖励的价值与即时奖励的价值进行折算。

+   max*a*′*Q*(*s*′, *a*′): 通过任何动作 *a*′ 实现的下一个状态 *s*′ 的最大预测奖励。这是智能体对下一个状态价值的最佳猜测。

+   *Q*(*s*, *a*): 更新前的旧 Q 值。

这个规则的本质是将状态-动作对的 Q 值调整到即时奖励和下一个状态的折扣最大奖励之和。智能体在每次采取动作后都这样做，逐渐将 Q 值调整到反映最佳可能决策的真实值。

Q 值是任意初始化的，然后智能体与其环境互动，进行观察，并根据上述规则更新其 Q 值。随着时间的推移，通过足够的状态-动作空间探索，Q 值收敛到最优值，这些值反映了从每个状态-动作对中可以实现的预期最大回报。

这种收敛意味着 Q 值最终为智能体提供了一种策略，以选择在给定状态下最大化总预期奖励的动作。Q 值本质上成为智能体遵循的指南，告知它在每个状态下采取每个动作的价值或质量，因此得名“Q 学习”。

**与 Bellman 方程的差异**比较 *Qπ*(*s*, *a*) 的 Bellman 方程与 Q-learning 更新规则，我们看到 Q-learning 实质上是按实际、迭代的方式应用 Bellman 方程。主要差异包括：

+   **从经验中学习**：Q-learning 使用观察到的即时奖励 *R*(*s*, *a*) 和从经验中直接估计的下一个状态的最大值 *a*′​*Q*(*s*′, *a*′)，而不是依赖于环境的完整模型（即转移概率 *P*(*s*′ ∣ *s*, *a*)）。

+   **时间差分学习**：Q-learning 的更新规则反映了时间差分学习的方法，其中 Q 值是根据估计的未来奖励与当前 Q 值之间的差异（误差）进行更新的。

## 4: 从零开始学习 Q-Learning

为了更好地理解 Q-Learning 的每一步，而不仅仅是数学，让我们从头开始构建它。首先看看我们将使用以创建强化学习设置的全代码，使用网格世界环境和 Q-learning 智能体。智能体学习在网格中导航，避开障碍物并达到目标。

如果代码看起来不清楚，不要担心，因为我们将在稍后详细分解和讲解。

以下代码也可以通过这个 GitHub 仓库访问：

> [**Reinforcement-Learning/Turtorial 2 – Q-Learning/main.py at main ·…**](https://github.com/cristianleoo/Reinforcement-Learning/blob/main/Turtorial%202%20-%20Q-Learning/main.py)

```py
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
import pickle
import os

# GridWorld Environment
class GridWorld:
    """GridWorld environment with obstacles and a goal.
    The agent starts at the top-left corner and has to reach the bottom-right corner.
    The agent receives a reward of -1 at each step, a reward of -0.01 at each step in an obstacle, and a reward of 1 at the goal.

    Args:
        size (int): The size of the grid.
        num_obstacles (int): The number of obstacles in the grid.

    Attributes:
        size (int): The size of the grid.
        num_obstacles (int): The number of obstacles in the grid.
        obstacles (list): The list of obstacles in the grid.
        state_space (numpy.ndarray): The state space of the grid.
        state (tuple): The current state of the agent.
        goal (tuple): The goal state of the agent.

    Methods:
        generate_obstacles: Generate the obstacles in the grid.
        step: Take a step in the environment.
        reset: Reset the environment.
    """
    def __init__(self, size=5, num_obstacles=5):
        self.size = size
        self.num_obstacles = num_obstacles
        self.obstacles = []
        self.generate_obstacles()
        self.state_space = np.zeros((self.size, self.size))
        self.state = (0, 0)
        self.goal = (self.size-1, self.size-1)

    def generate_obstacles(self):
        """
        Generate the obstacles in the grid.
        The obstacles are generated randomly in the grid, except in the top-left and bottom-right corners.

        Args:
            None

        Returns:
            None
        """
        for _ in range(self.num_obstacles):
            while True:
                obstacle = (np.random.randint(self.size), np.random.randint(self.size))
                if obstacle not in self.obstacles and obstacle != (0, 0) and obstacle != (self.size-1, self.size-1):
                    self.obstacles.append(obstacle)
                    break

    def step(self, action):
        """
        Take a step in the environment.
        The agent takes a step in the environment based on the action it chooses.

        Args:
            action (int): The action the agent takes.
                0: up
                1: right
                2: down
                3: left

        Returns:
            state (tuple): The new state of the agent.
            reward (float): The reward the agent receives.
            done (bool): Whether the episode is done or not.
        """
        x, y = self.state
        if action == 0:  # up
            x = max(0, x-1)
        elif action == 1:  # right
            y = min(self.size-1, y+1)
        elif action == 2:  # down
            x = min(self.size-1, x+1)
        elif action == 3:  # left
            y = max(0, y-1)
        self.state = (x, y)
        if self.state in self.obstacles:
            return self.state, -1, True
        if self.state == self.goal:
            return self.state, 1, True
        return self.state, -0.01, False

    def reset(self):
        """
        Reset the environment.
        The agent is placed back at the top-left corner of the grid.

        Args:
            None

        Returns:
            state (tuple): The new state of the agent.
        """
        self.state = (0, 0)
        return self.state

# Q-Learning
class QLearning:
    """
    Q-Learning agent for the GridWorld environment.

    Args:
        env (GridWorld): The GridWorld environment.
        alpha (float): The learning rate.
        gamma (float): The discount factor.
        epsilon (float): The exploration rate.
        episodes (int): The number of episodes to train the agent.

    Attributes:
        env (GridWorld): The GridWorld environment.
        alpha (float): The learning rate.
        gamma (float): The discount factor.
        epsilon (float): The exploration rate.
        episodes (int): The number of episodes to train the agent.
        q_table (numpy.ndarray): The Q-table for the agent.

    Methods:
        choose_action: Choose an action for the agent to take.
        update_q_table: Update the Q-table based on the agent's experience.
        train: Train the agent in the environment.
        save_q_table: Save the Q-table to a file.
        load_q_table: Load the Q-table from a file.
    """
    def __init__(self, env, alpha=0.5, gamma=0.95, epsilon=0.1, episodes=10):
        self.env = env
        self.alpha = alpha
        self.gamma = gamma
        self.epsilon = epsilon
        self.episodes = episodes
        self.q_table = np.zeros((self.env.size, self.env.size, 4))

    def choose_action(self, state):
        """
        Choose an action for the agent to take.
        The agent chooses an action based on the epsilon-greedy policy.

        Args:
            state (tuple): The current state of the agent.

        Returns:
            action (int): The action the agent takes.
                0: up
                1: right
                2: down
                3: left
        """
        if np.random.uniform(0, 1) < self.epsilon:
            return np.random.choice([0, 1, 2, 3])  # exploration
        else:
            return np.argmax(self.q_table[state])  # exploitation

    def update_q_table(self, state, action, reward, new_state):
        """
        Update the Q-table based on the agent's experience.
        The Q-table is updated based on the Q-learning update rule.

        Args:
            state (tuple): The current state of the agent.
            action (int): The action the agent takes.
            reward (float): The reward the agent receives.
            new_state (tuple): The new state of the agent.

        Returns:
            None
        """
        self.q_table[state][action] = (1 - self.alpha) * self.q_table[state][action] + 
            self.alpha * (reward + self.gamma * np.max(self.q_table[new_state]))

    def train(self):
        """
        Train the agent in the environment.
        The agent is trained in the environment for a number of episodes.
        The agent's experience is stored and returned.

        Args:
            None

        Returns:
            rewards (list): The rewards the agent receives at each step.
            states (list): The states the agent visits at each step.
            starts (list): The start of each new episode.
            steps_per_episode (list): The number of steps the agent takes in each episode.
        """
        rewards = []
        states = []  # Store states at each step
        starts = []  # Store the start of each new episode
        steps_per_episode = []  # Store the number of steps per episode
        steps = 0  # Initialize the step counter outside the episode loop
        episode = 0
        while episode < self.episodes:
            state = self.env.reset()
            total_reward = 0
            done = False
            while not done:
                action = self.choose_action(state)
                new_state, reward, done = self.env.step(action)
                self.update_q_table(state, action, reward, new_state)
                state = new_state
                total_reward += reward
                states.append(state)  # Store state
                steps += 1  # Increment the step counter
                if done and state == self.env.goal:  # Check if the agent has reached the goal
                    starts.append(len(states))  # Store the start of the new episode
                    rewards.append(total_reward)
                    steps_per_episode.append(steps)  # Store the number of steps for this episode
                    steps = 0  # Reset the step counter
                    episode += 1
        return rewards, states, starts, steps_per_episode

    def save_q_table(self, filename):
        """
        Save the Q-table to a file.

        Args:
            filename (str): The name of the file to save the Q-table to.

        Returns:
            None
        """
        filename = os.path.join(os.path.dirname(__file__), filename)
        with open(filename, 'wb') as f:
            pickle.dump(self.q_table, f)

    def load_q_table(self, filename):
        """
        Load the Q-table from a file.

        Args:
            filename (str): The name of the file to load the Q-table from.

        Returns:
            None
        """
        filename = os.path.join(os.path.dirname(__file__), filename)
        with open(filename, 'rb') as f:
            self.q_table = pickle.load(f)

# Initialize environment and agent
for i in range(10):
    env = GridWorld(size=5, num_obstacles=5)
    agent = QLearning(env)

    # Load the Q-table if it exists
    if os.path.exists(os.path.join(os.path.dirname(__file__), 'q_table.pkl')):
        agent.load_q_table('q_table.pkl')

    # Train the agent and get rewards
    rewards, states, starts, steps_per_episode = agent.train()  # Get starts and steps_per_episode as well

    # Save the Q-table
    agent.save_q_table('q_table.pkl')

    # Visualize the agent moving in the grid
    fig, ax = plt.subplots()

    def update(i):
        """
        Update the grid with the agent's movement.

        Args:
            i (int): The current step.

        Returns:
            None
        """
        ax.clear()
        # Calculate the cumulative reward up to the current step
        cumulative_reward = sum(rewards[:i+1])
        # Find the current episode
        current_episode = next((j for j, start in enumerate(starts) if start > i), len(starts)) - 1
        # Calculate the number of steps since the start of the current episode
        if current_episode < 0:
            steps = i + 1
        else:
            steps = i - starts[current_episode] + 1
        ax.set_title(f"Iteration: {current_episode+1}, Total Reward: {cumulative_reward:.2f}, Steps: {steps}")
        grid = np.zeros((env.size, env.size))
        for obstacle in env.obstacles:
            grid[obstacle] = -1
        grid[env.goal] = 1
        grid[states[i]] = 0.5  # Use states[i] instead of env.state
        ax.imshow(grid, cmap='cool')

    ani = animation.FuncAnimation(fig, update, frames=range(len(states)), repeat=False)

    # After the animation
    print(f"Environment number {i+1}")
    for i, steps in enumerate(steps_per_episode, 1):
        print(f"Iteration {i}: {steps} steps")
    print(f"Total reward: {sum(rewards):.2f}")
    print()

    plt.show()
```

这段代码有很多！让我们将其分解成更小、更易于理解的步骤。以下是每个部分的作用：

### ***4.1: GridWorld 环境***

此类表示一个智能体可以移动、避开障碍物并达到目标的网格环境。

**初始化 (`__init__` 方法)**

```py
def __init__(self, size=5, num_obstacles=5):
    self.size = size
    self.num_obstacles = num_obstacles
    self.obstacles = []
    self.generate_obstacles()
    self.state_space = np.zeros((self.size, self.size))
    self.state = (0, 0)
    self.goal = (self.size-1, self.size-1)
```

当你创建一个新的 GridWorld 时，你指定网格的大小和障碍物的数量。网格是方形的，所以 `size=5` 表示一个 5×5 的网格。智能体从左上角 `(0, 0)` 开始，目标是到达右下角 `(size-1, size-1)`。障碍物存储在 `self.obstacles` 中，它是一个空的障碍物列表，将填充障碍物的位置。然后调用 `generate_obstacles()` 方法在网格中随机放置障碍物。

因此，我们可以期待一个类似以下的环境：

![环境 - 图片由作者提供](img/04a7321f4c15a3752bedbc879b1035d7.png)

环境 - 图片由作者提供

在上述环境中，左上角的方块是起始状态，右下角的方块是目标，中间的粉色方块是障碍物。请注意，每次创建环境时，障碍物都会变化，因为它们是随机生成的。

**生成障碍物 (`generate_obstacles` 方法)**

```py
def generate_obstacles(self):
    for _ in range(self.num_obstacles):
        while True:
            obstacle = (np.random.randint(self.size), np.random.randint(self.size))
            if obstacle not in self.obstacles and obstacle != (0, 0) and obstacle != (self.size-1, self.size-1):
                self.obstacles.append(obstacle)
                  break
```

此方法在网格中随机放置 `num_obstacles`。它确保障碍物不会与起点或目标重叠。

它通过循环直到放置了指定的障碍物数量（`self.num_obstacles`）来实现。在每次循环中，它随机选择网格中的一个位置，然后如果该位置不是障碍物，也不是起点或目标，它将被添加到障碍物列表中。

**执行一步（`step`方法**）

```py
def step(self, action):
    x, y = self.state
    if action == 0:  # up
        x = max(0, x-1)
    elif action == 1:  # right
        y = min(self.size-1, y+1)
    elif action == 2:  # down
        x = min(self.size-1, x+1)
    elif action == 3:  # left
        y = max(0, y-1)
    self.state = (x, y)
    if self.state in self.obstacles:
        return self.state, -1, True
    if self.state == self.goal:
        return self.state, 1, True
    return self.state, -0.01, False
```

`step`方法根据动作（0 表示向上，1 表示向右，2 表示向下，3 表示向左）移动智能体并更新其状态。它还检查新位置是否是障碍物或目标。

它通过获取当前状态`(x, y)`来实现，这是智能体的当前位置。然后，它根据动作（0 表示向上，1 表示向右，2 表示向下，3 表示向左）改变`x`或`y`，确保智能体不会移动到网格边界之外。它将`self.state`更新到这个新位置。然后它检查新状态是否是障碍物或目标，并返回相应的奖励以及是否结束（`done`）。

**重置环境（`reset`方法**）

```py
def reset(self):
    self.state = (0, 0)
    return self.state
```

这个函数将智能体放回起点。它用于新学习回合的开始。

它只是将`self.state`重置为`(0, 0)`，并返回这个新状态。

### ***4.2：Q-Learning 类***

这是一个 Python 类，代表一个 Q-learning 智能体，它将学习如何在 GridWorld 中导航。

**初始化（`__init__`方法**）

```py
def __init__(self, env, alpha=0.5, gamma=0.95, epsilon=0.1, episodes=10):
    self.env = env
    self.alpha = alpha
    self.gamma = gamma
    self.epsilon = epsilon
    self.episodes = episodes
    self.q_table = np.zeros((self.env.size, self.env.size, 4))
```

当你创建一个 QLearning 智能体时，你需要提供它从`self.env`学习的环境，在我们的案例中是`GridWorld`环境；一个学习率`alpha`，它控制新信息如何影响现有的 Q 值；一个折扣因子`gamma`，它决定了未来奖励的重要性；一个探索率`epsilon`，它控制探索和利用之间的权衡。

然后，我们还初始化训练的回合数。Q 表，存储智能体的知识，它是一个 3D numpy 数组，维度为`(env.size, env.size, 4)`，代表每个状态-动作对的 Q 值。`4`是智能体在每个状态下可以采取的可能动作的数量。

**选择动作（`choose_action`方法**）

```py
def choose_action(self, state):
    if np.random.uniform(0, 1) < self.epsilon:
        return np.random.choice([0, 1, 2, 3])  # exploration
    else:
        return np.argmax(self.q_table[state])  # exploitation
```

智能体根据 epsilon-greedy 策略选择动作。大多数时候，它选择已知的最佳动作（利用），但有时它会随机探索其他动作。

在这里，`epsilon`是选择随机动作的概率。否则，将选择当前状态下具有最高 Q 值的动作（对 Q 值进行 argmax 操作）。

在我们的例子中，我们将`epsilon`设置为 0.1，这意味着智能体将有 10%的时间采取随机动作。因此，当`np.random.uniform(0,1)`生成一个小于 0.1 的数字时，将采取一个随机动作。这样做是为了防止智能体陷入次优策略，而是在确定一个策略之前先去探索。

**更新 Q 表（`update_q_table`方法**）

```py
def update_q_table(self, state, action, reward, new_state):
    self.q_table[state][action] = (1 - self.alpha) * self.q_table[state][action] + 
        self.alpha * (reward + self.gamma * np.max(self.q_table[new_state]))
```

在代理采取动作后，它使用新的知识更新其 Q 表。它根据即时奖励和从新状态得到的折现未来奖励来调整动作的值。

它使用 Q 学习更新规则更新 Q 表。根据收到的奖励和估计的未来奖励（使用`np.max(self.q_table[new_state])`获取未来状态）来修改 Q 表中状态-动作对的值（`self.q_table[state][action]`）。

**训练代理（`train`方法）**

```py
def train(self):
    rewards = []
    states = []  # Store states at each step
    starts = []  # Store the start of each new episode
    steps_per_episode = []  # Store the number of steps per episode
    steps = 0  # Initialize the step counter outside the episode loop
    episode = 0
    while episode < self.episodes:
        state = self.env.reset()
        total_reward = 0
        done = False
        while not done:
            action = self.choose_action(state)
            new_state, reward, done = self.env.step(action)
            self.update_q_table(state, action, reward, new_state)
            state = new_state
            total_reward += reward
            states.append(state)  # Store state
            steps += 1  # Increment the step counter
            if done and state == self.env.goal:  # Check if the agent has reached the goal
                starts.append(len(states))  # Store the start of the new episode
                rewards.append(total_reward)
                steps_per_episode.append(steps)  # Store the number of steps for this episode
                steps = 0  # Reset the step counter
                episode += 1
    return rewards, states, starts, steps_per_episode
```

这个函数相当直接，它使用`while`循环运行代理通过许多回合。在每一回合中，它首先通过将代理放置在起始状态`(0,0)`来重置环境。然后，它选择动作，更新 Q 表，并跟踪总奖励和步骤数。

**保存和加载 Q 表（`save_q_table`和`load_q_table`方法）**

```py
def save_q_table(self, filename):
    filename = os.path.join(os.path.dirname(__file__), filename)
    with open(filename, 'wb') as f:
        pickle.dump(self.q_table, f)

def load_q_table(self, filename):
    filename = os.path.join(os.path.dirname(__file__), filename)
    with open(filename, 'rb') as f:
        self.q_table = pickle.load(f)
```

这些方法用于将学到的 Q 表保存到文件中，并重新加载它。它们使用`pickle`模块进行序列化（`pickle.dump`）和反序列化（`pickle.load`）Q 表，允许代理从上次停止的地方继续学习。

***运行模拟***

最后，脚本初始化环境和代理，可选地加载现有的 Q 表，然后开始训练过程。训练完成后，它保存更新的 Q 表。还有一个可视化部分，显示了代理在网格中的移动，这有助于你看到代理学到了什么。

**初始化**

首先，初始化环境和代理：

```py
env = GridWorld(size=5, num_obstacles=5)
agent = QLearning(env)
```

在这里，创建了一个大小为 5×5 的带有 5 个障碍物的`GridWorld`。然后，使用此环境初始化一个`QLearning`代理。

**加载和保存 Q 表**如果已经保存了 Q 表文件（`'q_table.pkl'`），则将其加载，这允许代理从上次停止的地方继续学习：

```py
if os.path.exists(os.path.join(os.path.dirname(__file__), 'q_table.pkl')):
    agent.load_q_table('q_table.pkl')
```

在代理训练了指定数量的回合后，更新的 Q 表被保存：

```py
agent.save_q_table('q_table.pkl')
```

这确保了代理的学习不会丢失，可以在未来的训练会议或实际导航任务中使用。

**训练代理**通过调用`train`方法来训练代理，该方法运行指定数量的回合，允许代理探索环境，更新其 Q 表，并跟踪其进度：

```py
rewards, states, starts, steps_per_episode = agent.train()
```

在训练过程中，代理选择动作，更新 Q 表，观察奖励，并跟踪访问过的状态。所有这些信息都用于调整代理的策略（即 Q 表），以改善其随时间的决策能力。

**可视化**

![](img/2cab348b6d41acec036ec9bc697e8c48.png)

训练完成后，代码使用 matplotlib 创建一个动画，显示代理在网格中的旅程。它可视化代理的移动、障碍物的位置以及到达目标路径：

```py
fig, ax = plt.subplots()
def update(i):
    # Update the grid visualization based on the agent's current state
    ax.clear()
    # Calculate the cumulative reward up to the current step
    cumulative_reward = sum(rewards[:i+1])
    # Find the current episode
    current_episode = next((j for j, start in enumerate(starts) if start > i), len(starts)) - 1
    # Calculate the number of steps since the start of the current episode
    if current_episode < 0:
        steps = i + 1
    else:
        steps = i - starts[current_episode] + 1
    ax.set_title(f"Iteration: {current_episode+1}, Total Reward: {cumulative_reward:.2f}, Steps: {steps}")
    grid = np.zeros((env.size, env.size))
    for obstacle in env.obstacles:
        grid[obstacle] = -1
    grid[env.goal] = 1
    grid[states[i]] = 0.5  # Use states[i] instead of env.state
    ax.imshow(grid, cmap='cool')
ani = animation.FuncAnimation(fig, update, frames=range(len(states)), repeat=False)
plt.show()
```

这种可视化不仅是一种查看代理学习内容的好方法，而且还能深入了解代理的行为和决策过程。

通过多次运行这个模拟（如循环`for i in range(10):`所示），智能体可以进行多次学习会话，这可能会随着 Q 表的每次迭代而得到细化，从而潜在地提高性能。

现在尝试运行这段代码，并检查智能体通过迭代达到目标需要多少步。此外，尝试增加环境的大小，看看这如何影响性能。

## 5: 下一步和未来方向

当我们回顾 Q 学习和 GridWorld 设置的经历时，重要的是要欣赏我们的进步，但也要注意我们遇到的问题。当然，我们的智能体在基本环境中移动，但我们还有许多障碍需要克服，才能提升它们的技能。

### 5.1: 当前问题和局限性

**复杂性有限** 目前，GridWorld 相当基础，并不完全符合我们周围充满不可预测曲折的现实世界。

**可扩展性问题** 当我们尝试使环境更大或更复杂时，我们的 Q 表（我们的一种备忘录）变得过于庞大，使得 Q 学习变得缓慢且难以攻克。

**一刀切奖励** 我们正在使用一个简单的奖励系统——躲避障碍物会失去分数，达到目标会获得分数。但我们忽略了细微之处，比如对不同行为的奖励不同，这可能会更微妙地引导智能体。

**离散动作和状态** 我们当前的 Q 学习风格适用于明确的动作和状态。但生活并非如此；它充满了灰色地带，需要更灵活的方法。

**泛化不足** 我们的智能体在没有掌握在之前未见过的情况下随机应变或在不同的但相似的任务中应用所知的情况下，学习了特定情况下的特定动作。

### 5.2: 下一步

**策略梯度方法** 策略梯度方法代表了一类强化学习算法，它们直接优化策略。它们特别适合于具有以下特点的问题：

+   高维或连续的动作空间。

+   需要对动作进行精细控制。

+   智能体必须学习更抽象概念的复杂环境。

下一篇文章将涵盖理解和实现策略梯度方法所需的一切。

我们将从策略梯度方法的概念基础开始，解释它们与基于价值的方法的区别以及它们的优点。

我们将深入研究 REINFORCE 和 Actor-Critic 等算法，探讨它们的工作原理以及何时使用它们。我们将讨论策略梯度方法中使用的探索策略，这对于在复杂环境中的有效学习至关重要。

策略梯度的一个关键挑战是更新中的高方差。我们将探讨如基线和优势函数等技术来解决这个问题。

**更复杂的环境**为了真正发挥策略梯度方法的力量，我们将引入一个更复杂的环境。这个环境将具有连续的状态和动作空间，提供一个更现实和更具挑战性的学习场景。成功的多条路径需要智能体发展细微的策略。动态元素的可能性，如移动障碍物或改变目标。

请保持关注，随着我们准备踏上这个激动人心的策略梯度方法世界的旅程，我们将赋予我们的智能体应对日益复杂且更接近现实应用挑战的能力。

## 6: 结论

在我们结束这篇文章时，很明显，通过强化学习基础知识的探索为我们的下一步进入该领域奠定了坚实的基础。我们见证了我们的智能体从零开始，学习在 GridWorld 的简单走廊中导航，现在它正站在踏入一个更丰富、更能反映其必须掌握的复杂性的世界的边缘。

* * *

这有很多内容，但你还是坚持到了最后。恭喜！希望你喜欢这篇文章。如果你喜欢，考虑给它一个点赞并关注我，因为我将定期发布类似的文章。告诉我你对这篇文章的看法，你希望看到更多什么内容。考虑给它点赞并关注我，以保持最新信息。
