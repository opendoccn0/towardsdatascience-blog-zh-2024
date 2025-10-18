# 蒙特卡洛方法解码

> 原文：[`towardsdatascience.com/monte-carlo-methods-decoded-d63301bde7ce`](https://towardsdatascience.com/monte-carlo-methods-decoded-d63301bde7ce)

**蒙特卡洛方法的名字“蒙特卡洛”有一个起源，它与位于摩纳哥的著名蒙特卡洛赌场有关。这个名字并不是因为与这些方法背后的数学原理有直接关联而被选中的，而是因为它与随机性和机会的隐喻性联系，这是赌博和蒙特卡洛模拟的核心元素。在这篇文章中，我们将讨论这种技术，并展示与项目管理、近似不规则区域和游戏相关的代码示例。**

现实世界中的系统和过程通常涉及不确定的参数和变量。使用蒙特卡洛方法，你可以明确地模拟这些不确定性。企业可以通过了解不同风险的概率和影响来做出更明智的决策。除了决策支持，你还可以用它来增强预测模型和/或沟通。

* * *

## 基础知识

想象你有一个装满不同颜色弹珠的大而神秘的罐子。有一个问题：你无法看到里面来计数每种颜色的数量。你想要知道如果你伸手进罐子里而不看，你最有可能会抽到哪种颜色。

你将玩一个游戏来弄清楚这一点。与其试图直接猜测或计数弹珠（因为你看不到里面，所以不能这样做），你闭上眼睛，伸手进罐子里，抽出一个弹珠。你看看颜色，写下它，然后放回去。你这样做很多次：抽出弹珠，写下颜色，然后放回。

在完成这些步骤之后，你查看列表。如果你抽出了 100 个弹珠，其中 60 个是红色的，你可能会开始想，“嗯，罐子里可能有很多红色弹珠，所以当我伸手进去时，我更有可能抽到一个红色弹珠，而不是其他颜色的弹珠。”

蒙特卡洛方法都是关于在你不能直接看到所有细节时学习某事。上面的例子真的很简单：你不需要为模型提供任何输入。你只需开始采样，以便能够对输出得出结论。如果你重复实验足够多的迭代次数，蒙特卡洛可以是一个非常有效的技术。

### 采样、分布、迭代和收敛

总结一下，蒙特卡洛方法中有三个关键概念。第一个是*随机变量抽样*；对于不同的输入变量，您从概率分布中生成值。*概率分布*代表对这些变量的不确定性。常见的分布包括正态分布（高斯分布）、均匀分布、对数正态分布等，它们描述了不同值发生的可能性。第三个概念是*迭代和收敛*。运行模拟多次（数百次、数千次或更多）以确保结果收敛到一个稳定的解，为预测提供稳健的统计基础。

![分布可视化。图片由作者提供。](img/5ea9663e43ebaff27d6c33fd51115fb7.png)

分布可视化。图片由作者提供。

* * *

## 3 个示例应用

蒙特卡洛方法有许多应用。事实上，蒙特卡洛是一个总称：它在各个领域和学科中具有广泛的应用性和多功能性。蒙特卡洛方法包含一系列依赖于重复随机抽样的计算算法，以获得数值结果。这些方法用于解决物理学、工程学、统计学、金融学和计算机科学等领域的问题。

让我们看看三个常见的用例，并开始编码！我们首先看看项目管理中应用的蒙特卡洛模拟。之后，我们将看看一个完全不同的例子：对（不规则）曲线下的面积的近似。最后，我们将介绍在游戏玩家代理中使用的技巧：蒙特卡洛树搜索。

### 发布新软件

您是一位项目经理，负责新软件产品的发布，包括开发、测试和市场发布阶段，目标是项目启动后 6 个月内（180 天）完成项目。

发布被分为六个不同的任务，您与相关人员讨论了每个任务的大致所需时间。这为您提供了以下每个任务的分布：

![每个任务的分布。正态分布、三角分布和均匀分布。点击放大。图片由作者提供。](img/65af292bd511e691d80afe2e9ab1e72b.png)

每个任务的分布。正态分布、三角分布和均匀分布。点击放大。图片由作者提供。

现在是运行模拟的时候了！您从分布中随机抽取 10000 次，并累加这些值。部署和营销可以并行进行，因此您取这些任务的最大值。采样后，您绘制了总分布图，以及目标目标：

![基于模拟的项目总完成时间分布。图片由作者提供。](img/677369328284939a43118ffc3e82030d.png)

基于模拟的项目总完成时间分布。图片由作者提供。

您可以从这张图表中得出结论，并决定 180 天是否是项目的实际目标。以下是基于此模拟的一些统计数据：

```py
Mean Total Completion Time: 191.94 days
95% Confidence Interval: 163.04 - 221.18 days
Probability of completing the project within 6 months: 21.04%
```

这些结果可以帮助你与利益相关者沟通。一个更现实的进度可能是 200 天。始终意识到很难或不可能对所有不确定性进行建模（我们将在本文后面讨论 MCS 的缺点）。 

代码：

```py
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

np.random.seed(42)

n_simulations = 10000

# sample the observations from different distributions per task
requirements_distribution = np.random.normal(30, 5, n_simulations)
design_distribution = np.random.triangular(20, 35, 50, n_simulations)
development_distribution = np.random.normal(60, 10, n_simulations)
testing_distribution = np.random.triangular(25, 40, 60, n_simulations)
deployment_training_distribution = np.random.uniform(20, 30, n_simulations)
marketing_distribution = np.random.uniform(15, 25, n_simulations)

# calculate the total completion time based on the observations
total_completion_time = requirements_distribution + design_distribution + development_distribution + testing_distribution + np.maximum(deployment_training_distribution, marketing_distribution)

# plot and print results
plt.figure(figsize=(10, 6))
sns.histplot(total_completion_time, kde=True, color="blue", binwidth=5)
plt.title('Total Project Completion Time')
plt.xlabel('Total Days')
plt.ylabel('Frequency')
plt.axvline(180, color='red', linestyle='--', label='6 Months Target')
plt.legend()
plt.show()

print(f"Mean Total Completion Time: {np.mean(total_completion_time):.2f} days")
print(f"95% Confidence Interval: {np.percentile(total_completion_time, 2.5):.2f} - {np.percentile(total_completion_time, 97.5):.2f} days")
print(f"Probability of completing the project within 6 months: {np.mean(total_completion_time &lt;= 180):.2%}")
```

### 不规则曲线下的面积

你还记得计算复杂曲线下面积的规则吗：

![图片](img/024f5f726d36fd1688ba384eef721ac5.png)

我打赌你不会！也许只有当你是一名数学家或经常需要进行此类计算时，或者当你喜欢在空闲时间练习数学积分技能时。

在某些情况下，使用传统的分析方法计算曲线下的面积变得不切实际或不可能。这种情况可能出现在高维问题中，或者当积分域具有不规则形状或由难以用数学表达式定义的条件所确定时。有时，对于手头的问题，近似值就足够好了。当难以计算曲线下的面积时，使用蒙特卡洛模拟既简单又可以帮助快速得到问题的答案。

在这个例子中，我们将估计上述函数在区间[0, 2π]下的曲线下的面积。曲线看起来是这样的：

![曲线图。图片由作者提供。](img/5a38e3e451078db03f0cf85a5091a26c.png)

曲线图。图片由作者提供。

真实面积等于 8.2683。我们如何通过使用蒙特卡洛模拟来估计曲线下的面积？我们采取以下步骤：

1.  我们从均匀分布中采样 n 个随机点，这些点落在函数的域和范围内。

1.  我们确定落在曲线`y < f(x)`下的点的数量。

1.  这里有个技巧：我们将域乘以范围（“矩形”的总面积），然后将这个结果乘以落在曲线下的点的百分比。这给我们提供了一个很好的近似值。

让我们在实践中试试。我们采样一些点，并计算估计值以及误差。对于误差，我们从估计值中减去真实面积。

![使用蒙特卡洛模拟近似曲线下的面积。图片由作者提供。](img/9f291bbaf8a0158075939002cf6f5713.png)

使用蒙特卡洛模拟近似曲线下的面积。图片由作者提供。

通过添加点，我们越来越接近实际值。使用一百万个随机点，误差仅为 0.0039。不过，这并不一定总是如此，因为蒙特卡洛的随机性，但大多数情况下，通过添加点，近似值应该会提高。这种方法比掌握微积分简单得多！

近似面积在更多场景中可能很有用。一个例子是当估计冰层、森林和水体的覆盖范围，以了解气候变化的影响。或者在天文学中的一个例子：当无法进行直接测量时，人们可以确定天体表面的面积或星系横截面积。

与此示例相关的代码：

```py
import numpy as np
import matplotlib.pyplot as plt

np.random.seed(31)

def f(x):
    return np.sin(x) + np.cos(2*x) + x**2 / 10

x_range = np.linspace(0, 2*np.pi, 10000)
true_area = np.trapz(f(x_range), x_range)

n_points_list = [100, 1000, 10000, 100000, 1000000]

fig, axs = plt.subplots(3, 2, figsize=(12, 15))
fig.subplots_adjust(hspace=0.3, wspace=0.2)

# plot 1: The curve and the actual area under the curve
axs[0, 0].plot(x_range, f(x_range), color='black', linewidth=2, label='f(x)')
axs[0, 0].fill_between(x_range, 0, f(x_range), alpha=0.3, color='skyblue', label='True Area')
axs[0, 0].set_title('Curve and areanTrue area = {:.4f}'.format(true_area))
axs[0, 0].legend()
axs[0, 0].set_xlabel('x')
axs[0, 0].set_ylabel('f(x)')

# simulation for different numbers of points
for idx, n_points in enumerate(n_points_list, start=1):
    x = np.random.uniform(0, 2*np.pi, n_points)
    y = np.random.uniform(0, max(f(x_range)), n_points)
    f_x = f(x)
    points_under_curve = y &lt; f_x
    area_estimate = 2 * np.pi * max(f(x_range)) * np.sum(points_under_curve) / n_points

    ax = axs.flat[idx]
    ax.scatter(x[~points_under_curve], y[~points_under_curve], color='red', s=1, label='Above Curve')
    ax.scatter(x[points_under_curve], y[points_under_curve], color='blue', s=1, label='Under Curve')
    ax.plot(x_range, f(x_range), color='black', linewidth=2, label='f(x)')
    ax.set_title(f'n points = {n_points}nEstimation = {area_estimate:.4f}; Error = {abs(area_estimate - true_area):.4f}')
    ax.set_xlabel('x')
    ax.set_ylabel('y')

    if idx == 1:
        ax.legend(loc='upper left')

plt.tight_layout()
plt.show()
```

### 蒙特卡洛树搜索

当创建玩游戏的代理时，蒙特卡洛树搜索（MCTS）是你在许多解决方案中会发现的一种算法。在[AlphaGo](https://blog.research.google/2016/01/alphago-mastering-ancient-game-of-go.html)和[AlphaZero](https://arxiv.org/pdf/1712.01815.pdf)中，MCTS 与神经网络结合以确定最佳下一步行动。

作为例子，我们将观察一个真正的两人游戏。这款游戏被称为岛屿征服。棋盘上有四个岛屿，它们分别编号为 1-4。在每一回合，玩家可以占领一个岛屿。如果一个玩家拥有岛屿 1 和 2 或 1 和 4，则该玩家获胜。自动地，如果你拥有岛屿 2 和 3 或 3 和 4，你就输了。如果一个玩家拥有岛屿 1 和 3，而另一个玩家拥有 2 和 4，则平局。

![岛屿征服游戏棋盘。玩家在占领岛屿 1 和 2 或 1 和 4 时获胜。使用 Dall·E 创建的图片。](img/22de68a815dd7fa29116d84ec262c2d2.png)

岛屿征服游戏棋盘。玩家在占领岛屿 1 和 2 或 1 和 4 时获胜。使用 Dall·E 创建的图片。

这款游戏超级简单，玩起来会很无聊，因为第一个玩家总是可以通过在第一回合占领岛屿 1，然后在第二回合占领岛屿 2 或 4 来获胜。对于演示 MCTS 来说，由于它的简单性，这是一款很好的游戏。我们可以将这款游戏可视化为一个树：

![岛屿征服的游戏树。在根节点，没有岛屿被占领。在回合 1，玩家 1 可以占领岛屿 1、2、3 或 4。第一回合的最佳选择是占领岛屿 1。图片由作者提供。](img/362d873537c038a47e4c8cc29a784148.png)

岛屿征服的游戏树。在根节点，没有岛屿被占领。在回合 1，玩家 1 可以占领岛屿 1、2、3 或 4。第一回合的最佳选择是占领岛屿 1。图片由作者提供。

在我们运行算法之前，让我们先回顾一下理论。MCTS 如何帮助我们决定游戏中下一步的最佳行动？MCTS 算法包括四个步骤：

**步骤 1：选择**第一步是选择游戏树中的一个节点（=一个行动）。我们从根节点开始。一开始，我们选择未访问的节点：

![选择未访问的节点。岛屿 1 未被访问，因此将被选为行动。图片由作者提供。](img/73572917bcf015b33b3e75c6987ff015.png)

选择未访问的节点。岛屿 1 未被访问，因此将被选为行动。图片由作者提供。

当我们没有未访问的节点时，我们会以更智能的方式选择节点。然后我们使用[上置信界](https://towardsdatascience.com/solving-multi-armed-bandit-problems-53c73940244a)（UCT）来为树进行选择。这是一个将节点的访问次数与分数结合的数学公式。上置信界公式看起来是这样的：

```py
score / child_visits + math.sqrt(2 * math.log(parent_visits) / child_visits)
```

如果访问次数和相应的分数如下：

![所有节点都已访问时的选择。图片由作者提供。](img/bd4987e634b5cd35c1045082571430cb.png)

所有节点都已访问时的选择。图片由作者提供。

我们总共访问了 27 次。如果我们需要选择我们的第一个行动（从根节点），岛屿的分数如下：

+   岛屿 1：**1.61** `child_visits = 10`; `score = 8`; `parent_visits = 27`

+   岛屿 2：**1.28** `child_visits = 8`; `score = 3`; `parent_visits = 27`

+   岛屿 3：**1.32** `child_visits = 2`; `score = -1`; `parent_visits = 27`

+   岛屿 4：**1.26** `child_visits = 7`; `score = 2`; `parent_visits = 27`

我们选择最高值，因此岛屿 1 将被选中。上置信界平衡了探索和利用。

> 注意，岛屿 3 的值高于岛屿 2 和 4。我们还没有充分探索岛屿 3（只有 2 次），因此尝试或模拟此行动几次可能很有趣，以便更确定这个行动有多糟糕。

**步骤 2. 扩展**在扩展阶段，所选节点通过向树中添加一个或多个子节点来扩展，代表从该点可能的未来游戏状态。*此步骤仅在节点有未探索的行动可用时发生。* 新节点以初始分数和访问次数添加到树中，为未来的模拟做好准备。

![在开始时，我们只有树的根节点。通过玩游戏，我们添加节点。图片由作者提供。](img/3bf3a7e88525c351c43771049e5f4523.png)

在开始时，我们只有树的根节点。通过玩游戏，我们添加节点。图片由作者提供。

**步骤 3. 模拟**这一步涉及从扩展节点表示的状态进行模拟。模拟随机选择玩家的行动，直到达到终端状态（胜利、失败或平局）。这个模拟的结果提供了一个分数，表示初始移动的吸引力，该分数用于在反向传播步骤中更新游戏树。在岛屿征服游戏中，我们用 1 表示胜利，-1 表示失败，0 表示平局。

![第一次行动后的随机模拟。图片由作者提供。](img/d11164359b058d3574588f9d929fd6ae.png)

第一次行动后的随机模拟。图片由作者提供。

**步骤 4. 反向传播**在最后一步，将模拟的结果从树传播回根节点。在选择和扩展阶段访问的每个节点都会更新以反映新的信息：访问次数增加，每个节点的分数根据模拟的结果进行调整。这些更新信息会影响未来的选择决策，随着更多模拟的进行，逐渐提高算法的决策能力。

![反向传播：更新我们访问的所有节点的分数和访问次数。图片由作者提供。](img/2454f3f8111bf823c8e1acc1b67cd3ef.png)

反向传播：更新所有访问过的节点的分数和访问次数。图片由作者提供。

你能认识到 MCTS 与蒙特卡洛方法的关系吗？再次，迭代被用来收敛到最优动作。与之前的例子不同的是，MCTS 将蒙特卡洛哲学应用于具有顺序决策的环境中的过程，例如棋类游戏。MCTS 不仅仅是模拟一组静态变量的结果（如项目管理或曲线下面积示例）。它是根据模拟的结果动态构建可能未来状态的树。在每次迭代中，MCTS 根据过去的结果（选择）在树中选择一条路径，通过探索新的移动（扩展）来扩展树，从该位置模拟结果（模拟），然后使用新信息更新树（回传）。

> 模拟之后，MCTS 会推荐访问次数最多的动作，因为这个动作的得分最高。

让我们来编写岛屿征服游戏，并添加 MCTS 以在每个回合选择最佳可能的动作。第一个文件是 `islandconquest.py`：

```py
from montecarlosimulation.islandconquest.mcts import mcts

class IslandConquest:
    def __init__(self):
        """ 
        Initialize the game with all islands unclaimed
        0 for unclaimed, 1 for Player 1, -1 for Player 2
        Player 1 starts
        """
        self.islands = [0, 0, 0, 0]
        self.player_turn = 1 

    def claim_island(self, island):
        """
        Player claims an island. Island numbers are 1-4.
        Switch turns after a valid move.
        """
        if self.islands[island-1] == 0:
            self.islands[island-1] = self.player_turn
            self.player_turn *= -1  
            return True
        else:
            return False  # Island already claimed

    def check_win(self):
        """
        Mapping the win/lose/tie conditions to sums of island states.
        Calculate the sum of states for comparison with the conditions.
        Return the result of the game (winner/tie/game continues).
        """
        win_conditions = [(1, 4), (1, 2)]  
        lose_conditions = [(2, 3), (3, 4)]

        island_sums = {tuple: sum(self.islands[i-1] for i in tuple) for tuple in win_conditions + lose_conditions}

        for condition in win_conditions:
            if island_sums[condition] == len(condition):
                return "Player 1 wins"
            elif island_sums[condition] == -len(condition):
                return "Player 2 wins"

        for condition in lose_conditions:
            if island_sums[condition] == len(condition):
                return "Player 2 wins"
            elif island_sums[condition] == -len(condition):
                return "Player 1 wins"

        if self.islands[0] + self.islands[2] in [-2, 2] and self.islands[1] + self.islands[3] in [-2, 2]:
            return "It's a tie"

        return "Game continues"

    def is_game_over(self):
        """
        Check if the game is over.
        """
        return self.check_win() != "Game continues"

    def current_state(self):
        """
        Print the current state of the game.
        """
        state = " ".join(["1" if x == 1 else "2" if x == -1 else "0" for x in self.islands])
        print(f"Islands: {state}")
        print(f"Player {'1' if self.player_turn == 1 else '2'}'s turn")
        print(self.check_win())

    def get_legal_moves(self):
        """
        Get the list of unclaimed islands.
        """
        return [i+1 for i, x in enumerate(self.islands) if x == 0]

    def copy(self):
        """
        Used in MCTS to copy the game state.
        """
        new_game = IslandConquest()
        new_game.islands = self.islands[:]
        new_game.player_turn = self.player_turn
        return new_game

    def get_result(self, player):
        """
        Get score of the game for the player for MCTS.
        """
        result = self.check_win()
        if result == "Player 1 wins" and player == 1 or result == "Player 2 wins" and player == -1:
            return 1
        elif result == "Player 1 wins" and player == -1 or result == "Player 2 wins" and player == 1:
            return -1
        return 0  # Tie or game continues

def play_game_with_mcts(game, mcts_iterations=1000):
    """
    Play the game with MCTS.
    Selects the best move for the current player and game state and performs it.
    """
    while not game.is_game_over():
        print("nCurrent game state:")
        game.current_state()

        best_move = mcts(game.copy(), mcts_iterations)
        print(f"Recommended move: Claim island {best_move}")

        game.claim_island(best_move)

        if game.is_game_over():
            print("nFinal game state:")
            game.current_state()
            break

if __name__=="__main__":
    game = IslandConquest()
    play_game_with_mcts(game)
```

这段代码相当简单。首先，我们用一个有 4 个未声明岛屿的数组 `[0, 0, 0, 0]` 初始化一个游戏。然后轮到第一个玩家，这个玩家可以选择一个岛屿。当前玩家的最佳移动是通过蒙特卡洛树搜索来选择的。

来自 `mcts.py` 的代码如下：

```py
import math
import random

class MCTSNode:
    def __init__(self, game_state, move=None, parent=None):
        """
        Initialize the node with the game state, move, and parent.
        """
        self.game_state = game_state
        self.move = move
        self.parent = parent
        self.children = []
        self.wins = 0
        self.visits = 0
        self.untried_moves = game_state.get_legal_moves()

    def select_child(self):
        """
        Select a child node with the highest UCT score.
        """
        return max(self.children, key=lambda c: c.wins / c.visits + math.sqrt(2 * math.log(self.visits) / c.visits))

    def add_child(self, move, state):
        """
        Remove the move from untried moves, create a new child node, and add it to children.
        """
        child = MCTSNode(game_state=state, move=move, parent=self)
        self.untried_moves.remove(move)
        self.children.append(child)
        return child

    def update(self, result):
        """
        Update this node - increment the visit count and update the win count based on the result.
        """
        self.visits += 1
        self.wins += result

def mcts(root_state, iterations):
    """
    MCTS algorithm. Selection, expansion, simulation, and backpropagation.
    """
    root_node = MCTSNode(game_state=root_state)

    for _ in range(iterations):
        node = root_node
        state = root_state.copy()

        # selection
        while node.untried_moves == [] and node.children != []:
            node = node.select_child()
            state.claim_island(node.move)

        # expansion
        if node.untried_moves:
            move = random.choice(node.untried_moves)
            state.claim_island(move)
            node = node.add_child(move, state)

        # simulation
        while not state.is_game_over():
            possible_moves = state.get_legal_moves()
            state.claim_island(random.choice(possible_moves))

        # backpropagation
        while node is not None:
            node.update(state.get_result(root_state.player_turn))
            node = node.parent

    for child in root_node.children:
        print(f"Move {child.move}: {child.visits} visits, {child.wins / child.visits:.2f} win rate")
    return sorted(root_node.children, key=lambda c: c.visits)[-1].move
```

在 `islandconquest.py` 脚本中调用了 `mcts` 函数。你能识别出 MCTS 的四个步骤（选择、扩展、模拟和回传）吗？在这段代码中，模拟后，打印出每个移动的访问次数和得分。这显示了以下结果：

```py
Current game state:
Islands: 0 0 0 0
Player 1's turn
Game continues
Move 1: 397 visits, 0.96 win rate
Move 2: 300 visits, 0.94 win rate
Move 4: 299 visits, 0.93 win rate
Move 3: 4 visits, -0.75 win rate
Recommended move: Claim island 1

Current game state:
Islands: 1 0 0 0
Player 2's turn
Game continues
Move 4: 486 visits, -0.02 win rate
Move 2: 503 visits, -0.02 win rate
Move 3: 11 visits, -1.00 win rate
Recommended move: Claim island 2

Current game state:
Islands: 1 2 0 0
Player 1's turn
Game continues
Move 4: 988 visits, 1.00 win rate
Move 3: 12 visits, 0.00 win rate
Recommended move: Claim island 4

Final game state:
Islands: 1 2 0 1
Player 2's turn
Player 1 wins
```

它为每个回合为玩家找到了最优的移动！在第一回合，MCTS 推荐玩家 1 选择岛屿 1，这实际上是最明智的选择。游戏只能以平局或玩家 1 胜利结束。在第二回合（玩家 2），它会推荐岛屿 2 或 4，因为否则玩家 1 将肯定获胜（玩家 1 选择岛屿 3 的概率是 50%，结果将是平局）。你可以看到岛屿 2 和 4 的访问次数几乎相等。在第三回合（玩家 1），选择了岛屿 4，因为在这种情况下玩家 1 会获胜。

> 注意：你在这里看到了可能的改进吗？有一个很大的改进。在 MCTS 的第 3 步，模拟步骤中，我们使用随机播放。这种方法可能无法准确反映高手的行动，导致决策不够优化。有一些方法可以改进，比如训练策略网络，使用强化学习，或者一个更简单的方法，比如使用基于启发式的决策。这超出了本文的范围，但如果你好奇，你可以在网上找到解释这些技术的资源。

* * *

## 缺点

除了所有这些酷炫的蒙特卡洛应用之外，并非全是晴天。也有一些缺点。让我们简要地过一下：

+   蒙特卡洛方法在计算上可能很昂贵。特别是当问题复杂且需要运行许多模拟时，你需要一台强大的计算机（和时间）。这与你拥有的输入数量有关：如果你添加更多的未知数，你希望运行更多的迭代，计算成本可能会呈指数增长。

+   如果数据有偏差、不完整或不准确，模拟结果将不可靠。应该有良好的数据收集和分析实践，以便能够信任结果。这个问题也被称为*对假设的敏感性*。

+   建立一个全面且准确模型可能具有挑战性，尤其是对于具有复杂交互和依赖关系的系统。为了管理复杂性而做出的简化有时可能导致疏忽或对现实场景的错误描述。除了建立模型外，解读结果也可能很困难！存在误解的风险，尤其是在考虑可能的结果范围及其概率时。

+   你始终需要记住，模拟并不等同于精确预测。确保模拟运行了足够多的试验，以便结果收敛到一个稳定的解决方案可能会很棘手。在某些情况下，为了达到期望的精度水平，可能需要不切实际的大量迭代来减少结果的变化。

* * *

## 结论

蒙特卡洛模拟是一种有用的技术，可以应用于许多不同的方式和领域。阅读这篇帖子后，你学习了蒙特卡洛的基本知识和关键概念。我们讨论了项目管理、近似面积和人工智能游戏三个示例。感谢阅读，下次再见！

### 相关

> [**解决多臂老虎机问题**](https://towardsdatascience.com/solving-multi-armed-bandit-problems-53c73940244a)
> 
> [**由深度强化学习代理玩的蛇**](https://towardsdatascience.com/snake-played-by-a-deep-reinforcement-learning-agent-53f2c4331d36)
> 
> [**提高 DQN 代理性能的技术**](https://towardsdatascience.com/techniques-to-improve-the-performance-of-a-dqn-agent-29da8a7a0a7e)
