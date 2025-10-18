# 蚂蚁群优化 – 直觉、代码与可视化

> 原文：[`towardsdatascience.com/ant-colony-optimization-intuition-code-visualization-9412c369be81`](https://towardsdatascience.com/ant-colony-optimization-intuition-code-visualization-9412c369be81)

![由 DALL·E 3 根据提示“在自然森林环境中绘制未来派军队蚂蚁”创建的图像。](img/58dca936d121b36d149c64e9ba5e7c7f.png)

由 DALL·E 3 根据提示“在自然森林环境中绘制未来派军队蚂蚁”创建的图像。

本文是我受自然启发的系列文章的延续。

此前，我谈到了[进化算法](https://medium.com/towards-data-science/evolutionary-algorithm-selections-explained-2515fb8d4287)（EA）、[粒子群优化](https://medium.com/towards-data-science/particle-swarm-optimization-search-procedure-visualized-4b0364fb3e5a)（PSO），以及[人工蜂群](https://towardsdatascience.com/artificial-bee-colony-how-it-differs-from-pso-9c6831bfb552)（ABC）。自然无处不在，当然还有更多人类可以从自然中学习并受益的领域。

今天，我们聚焦于蚂蚁。

在我们还是孩子的时候，我们就知道蚂蚁勤劳且合作。我们的父母没有教给我们的是，蚂蚁集体形成一个高度复杂的群体，它们能够有效地相互沟通。

这里根本不需要了解蚂蚁或信息素（或任何化学物质的扩散）。这些只是用于包装的名称。我之前已经表明，你不需要对蜜蜂的摇摆舞有丝毫的了解就能欣赏或利用 ABC，也不需要学习基因或突变或繁殖来应用 EA。

你只需要具备英语理解能力，再加上非常基础的数学和 Python 编程技能，就能获得直觉。虽然我将展示一些数学以示完整，包括希腊符号，但这只是为了完整起见。如果这些听起来很技术性的词汇或符号阻止了你学习这些优秀的算法，那将是一件非常遗憾的事情，所以请自己方便地继续阅读。

## 用例

在进入任何数学或代码，甚至是在高层次上了解算法的工作原理之前，看看其相关性是有意义的。毕竟，如果它不能帮助解决问题，最初为什么要费心呢？

讲师或蚂蚁群优化（ACO）的倡导者常用的经典例子是双桥实验[1]，它表明这个算法可以用来找到两点之间的最短路径。

![由 DALL·E 3 根据作者使用 PowerPoint 制作的蚂蚁图片。上方的路径较短，因此蚂蚁的密度更高。](img/9a88f86cd8c6d9fcbec0cdf1e7a9df05.png)

![由 DALL·E 3 根据作者使用 PowerPoint 制作的蚂蚁图片。上方的路径较短，因此蚂蚁的密度更高。](img/9a88f86cd8c6d9fcbec0cdf1e7a9df05.png)

此外，它对环境变化具有鲁棒性。如果现有路径被阻挡，或者出现新的路径，解决方案可以轻松更新，而不是从头开始重新计算一切。

![(由作者使用 PowerPoint 拼凑的 DALL·E 3 蚂蚁图像。如果路线发生变化，将找到新的最短路径。)](img/febf18c163e7f65f195e52ca686e0f9d.png)

（由作者使用 PowerPoint 拼凑的 DALL·E 3 蚂蚁图像。）如果路线发生变化，将找到新的最短路径。

你可以在上面的例子中找到很多资源，所以让我们在这里做一些更有趣的事情[这里](https://medium.com/towards-data-science/evolutionary-algorithm-mutations-explained-4a3b5c2d49de)。让我们考虑旅行商问题，这实际上是一个组合问题，可以使用进化算法（代码和解决方案过程可视化）来解决。

问题在于，当图（即地图上的城市）发生变化，节点被添加或删除时会发生什么？在本文末尾，你将具备有效解决此类问题的知识。

## ACO 的变体

ACO 有不同的变体。为了使这篇文章对每个人都是可访问的，我将只讨论简单的 ACO [2]，这将作为你选择深入研究改进变体（如蚂蚁系统[3]、蚂蚁群系统[4]和 MAX-MIN 蚂蚁系统[5]）的基础。

*P.S. “简单”这个词不是由我给出的；而是由拥有许多 ACO 论文的作者给出的。*

## 公式（数学）

ACO 非常适合在图上找到最短路径。给定一组节点和边，蚂蚁 k 当前在节点 i 时，到达下一个节点 j 的概率与节点 i 和 j 之间的边上的信息素τᵢⱼ成正比，并且与所有可能候选边上的信息素总和归一化。*Nᵢᵏ*指的是蚂蚁 k 可以从节点 i 访问的有效节点。

![来自参考文献[2]的截图。蚂蚁 k 在节点 i 时选择 j 作为下一个节点的概率。](../Images/bb5b166c5c0bdecf779b0e416fd9305e.png)

来自参考文献[2]的截图。蚂蚁 k 在节点*i*时选择 j 作为下一个节点的概率。

导致无效节点的边（例如，已经访问过的城市）将自动排除，这样到达这些节点的概率就是 0。这些边上的信息素对计算有效节点之间的概率没有影响。

因此，所有蚂蚁最终都会到达一个目标节点（即使到达那里的路线可能非常无效）。接下来，蚂蚁返回其起点（就像现实生活中一样），并且在返回的路上，会在经过的边上添加信息素。

![来自参考文献[2]的截图。由于蚂蚁 k，节点 i 和 j 之间边上的信息素更新。](../Images/62ff7591f165d80d7d923cc1379eedab.png)

参考论文[2]的截图。由于蚂蚁 k，节点 i 和 j 之间边上的信息素更新。

在上述方程中，蚂蚁 k 向边 ij 添加了∆τᵏ的信息素。该边的总信息素是τᵢⱼ，它是时间 t 的函数。在所有其他条件相同的情况下，这意味着该边被访问的概率 pᵢⱼ将会增加（尽管如果分母Στᵢⱼ增加的比例更大，其他边上的信息素增加可能会抵消这种效果）。

蚂蚁 k 添加的信息素∆τᵏ简单地是 1/Lᵏ，其中 Lᵏ是它的路径长度。路径越短越有利，因此将更多的信息素添加到该蚂蚁走过的边。

为了避免快速收敛到次优解，以及避免过度依赖初始化值，每条边上的信息素将呈指数衰减。

![参考论文[2]的截图。信息素τ的蒸发（衰减），其中ρ ∈ (0, 1]。](https://miro.medium.com/1*tWlnEinkDJl9GS0b0exESw.png)

## 简单示例

作为说明，考虑只有一个蚂蚁的 ACO，它从节点 1 开始，每条边的信息素如旁边所示。为了清晰起见，只显示了τ₁₂、τ₁₃、τ₁₄和τ₁₅。

![节点 1 相邻每条边的信息素假设值。图片由作者提供。](img/e4a982916a2610d322e957221f99b538.png)

节点 1 相邻每条边的信息素假设值。图片由作者提供。

与 EA 中的选择类似，实际上有不同方式从给定的τᵢⱼ中选择一条边。最终，一切都归结于探索-利用权衡的基本概念，它本身构成了[强化学习](https://medium.com/towards-data-science/a-cornerstone-of-rl-td-%CE%BB-and-3-big-names-2e547b37c05)的基础。

为了简单起见，我们可以使用直接的轮盘选择方法。注意，这里省略了上标 k，因为我们只考虑一个蚂蚁。如果有不同的蚂蚁，分母可能根据每个蚂蚁的路径历史而有所不同，因此对于任何特定节点的蚂蚁，有效的候选节点 Nᵢᵏ可能不同。

![从节点 1 到节点 2-5 的概率表，使用轮盘选择方法。图片由作者提供。](img/982c44b4372262ac4f5c8d0958f08d29.png)

使用轮盘选择方法从节点 1 到节点 2-5 的概率表。图片由作者提供。

假设蚂蚁从节点 1 移动到节点 2。此后，N₂ᵏ将只包含节点 3、4 和 5。让我们考虑蚂蚁走过了路径[1–2–4–3–5–1]的情况。下面给出了 Lᵢⱼ和τᵢⱼ的假设值。

![(左) 蚂蚁选择的边 Lᵢⱼ*。（右）这些边上的τᵢⱼ*更新。作者图片。](img/0d05067ec6fb98749fcbfb8267ff63fe.png)

（左）蚂蚁选择的边 L*ᵢⱼ*。（右）这些边上的*τᵢⱼ*更新。作者图片。

每个已被遍历的边将添加 1/10.2 的信息素，其中分母是从 _L₁₂+L₂₄+L₄₃+L₃*₅*+L_₅*₁* 计算得出的。我们假设 *Lᵢⱼ* 和 *Lⱼᵢ* 是相等的，即从节点 *i* 到 *j*（或城市 *i* 到 *j*）的旅行成本与从节点 *j* 到 *i* 的旅行成本相同。因此，在考虑两个节点之间的信息素时可以忽略方向性，即 *τᵢⱼ* 等于 *τⱼᵢ*。在向已访问的边添加信息素后，将调用蒸发过程，其中 *τ* 将通过一个常数因子衰减。

基于新的更新值 *τᵢⱼ*，重复模拟过程，并按照更新的概率遍历新的路径。

## 公式（代码）

以下 Python 代码可以用来根据上述方法实现 ACO。

```py
import numpy as np
import random
from tqdm import tqdm
from copy import deepcopy
import matplotlib.pyplot as plt

class SimpleACO:
    def __init__(self, salesman, n_ants, rho):
        self.salesman = salesman
        self.n_ants = n_ants
        self.rho = rho
        self.pheromone = 0.01*np.ones((self.salesman.num_cities, self.salesman.num_cities))

    def update_map(self, new_salesman):
        num_old_cities = len(self.pheromone)
        retain = deepcopy(self.pheromone)
        self.salesman = new_salesman
        self.pheromone = 0.01*np.ones((self.salesman.num_cities, self.salesman.num_cities))
        self.pheromone[:num_old_cities,:num_old_cities] = retain

    def run(self, n_iterations):
        best_distance = float('inf')
        best_solution = None

        for _ in tqdm(range(n_iterations)):
            solutions = [self.generate_path() for _ in range(self.n_ants)]
            self.update_pheromone(solutions)

            for solution in solutions:
                distance = -self.salesman.fitness(solution)
                if distance < best_distance:
                    best_distance = distance
                    best_solution = solution

        return best_solution

    def generate_path(self):
        path = [random.randint(0, self.salesman.num_cities - 1)]
        while len(path) < self.salesman.num_cities:
            next_city = self.choose_next_city(path[-1], path)
            path.append(next_city)
        path.append(path[0])
        return path

    def update_pheromone(self, solutions):
        self.pheromone *= (1 - self.rho)
        for solution in solutions:
            for i in range(len(solution) - 1):
                self.pheromone[solution[i]][solution[i+1]] += 1 / -self.salesman.fitness(solution)

    def choose_next_city(self, current_city, path):
        probabilities = []
        for city in range(self.salesman.num_cities):
            if city not in path:
                probabilities.append(self.pheromone[current_city][city])
            else:
                probabilities.append(0)

        probabilities = np.array(probabilities)/np.sum(probabilities)
        next_city = np.random.choice(range(self.salesman.num_cities), p=probabilities)
        return next_city
```

注意，`self.pheromone`中的初始化值必须与每次迭代中添加的典型信息素量相当。如果它太大，解决方案的“探索”部分将主导“利用”部分。

在一篇关于进化算法的[前一篇文章](https://medium.com/towards-data-science/evolutionary-algorithm-mutations-explained-4a3b5c2d49de)中，我已经编写了一个 TSP 的类。为了您的方便，我将其附加在这里。

```py
class Salesman:
    def __init__(self, num_cities, x_lim, y_lim, read_from_txt=None):
        if read_from_txt:
            self.city_locations = []
            f = open(read_from_txt)
            for i, line in enumerate(f.readlines()):
                if i==num_cities:
                    break
                node_val = line.split()
                self.city_locations.append(
                    (float(node_val[-2]), float(node_val[-1]))
                )
            self.num_cities = len(self.city_locations)
            self.x_lim = np.max(np.array(self.city_locations)[:,0])
            self.y_lim = np.max(np.array(self.city_locations)[:,1])

        else:   # generate randomly
            self.num_cities = num_cities
            self.x_lim = x_lim
            self.y_lim = y_lim
            x_loc = np.random.uniform(0, x_lim, size=num_cities)
            y_loc = np.random.uniform(0, y_lim, size=num_cities)
            self.city_locations = [
                (x,y) for x,y in zip(x_loc,y_loc)
            ]
        self.distances = self.calculate_distances()

    def calculate_distances(self):
        distances = np.zeros((self.num_cities, self.num_cities))
        for i in range(self.num_cities):
            for j in range(i + 1, self.num_cities):
                dist = np.sqrt((self.city_locations[i][0] - self.city_locations[j][0]) ** 2 + (self.city_locations[i][1] - self.city_locations[j][1]) ** 2)
                distances[i][j] = distances[j][i] = dist
        return distances

    def fitness(self, solution):
        total_distance = 0
        for i in range(self.num_cities - 1):
            total_distance += self.distances[solution[i]][solution[i+1]]
        total_distance += self.distances[solution[-1]][solution[0]]   ###
        fitness = -total_distance
        return fitness

    def visualize(self, solution, save_id=None):
        n = len(solution)
        assert n == len(self.city_locations), 'The solution must correspond to all cities'
        for i, (x,y) in enumerate(self.city_locations):
            plt.plot(x, y, "ro")
            plt.annotate(i, (x, y))

        ordered_cities = [self.city_locations[idx] for idx in solution]
        x_coord = [x for (x,y) in  ordered_cities] + [ordered_cities[0][0]]  ###
        y_coord = [y for (x,y) in  ordered_cities] + [ordered_cities[0][1]]  ###
        distance = -self.fitness(solution)

        plt.plot(x_coord, y_coord, "gray")
        plt.title("Connected cities (%.1f) according to solution" % distance)
        if save_id is not None:
            filename = "results/plot_%03d.png" % save_id
            plt.savefig(filename, bbox_inches='tight')
            plt.close()
        else:
            plt.show()
```

对三行进行了简单的修改，涉及的行添加了`###`。在前一个用例中，我给出了规划欧洲之旅的例子——在这种情况下，我们只想访问每个城市一次，而不是形成一个闭合回路回到起始城市。（我非常确信你会购买两张单程机票，并从不同的城市出发）。

代码已被修改以形成一个完整的循环，因此你现在可以根据你的用例选择哪种方法更适合。

## 结果

考虑 10 个城市，其位置保存在并从 txt 文件中读取。

![示例输入。作者截图](img/6baa9fe9421fdcfbd696082a790f05df.png)

示例输入。作者截图。

剩下的工作就是定义我们的`Salesman`类和`SimpleACO`类，它们带有`.run()`和`.visualize()`方法。

```py
salesman = Salesman(num_cities=-1, x_lim=100, y_lim=100, read_from_txt='city_locations.txt')
aco = SimpleACO(salesman, n_ants=20, rho=0.1)
best_solution = aco.run(n_iterations=2000)
salesman.visualize(best_solution[:-1])
```

仅需几秒钟，就可以获得以下输出。

![Jupyter 笔记本的结果。作者截图](img/08f5fdb0fec1aeb032e9e882ff3ec2a5.png)

Jupyter 笔记本的结果。作者截图。

它之所以有效，是因为以下直觉：

+   所有边都有被访问的概率。

+   当蚂蚁的数量和迭代次数足够大时，所有边最终都将被探索。

+   短路径中的边将添加更多的信息素。

+   在较短的路线上，形成该路线的边可能比形成其他较长路线的边更理想。

+   根据信息素的量选择边，蚂蚁倾向于选择理想路径。

注意，上述结果是在几次运行后获得的。这里有一些运行结果不佳的情况。[这里](https://medium.com/towards-data-science/evolutionary-algorithm-selections-explained-2515fb8d4287)有一些运行结果不佳的情况。这与进化算法的情况大不相同，进化算法在不同运行中的结果通常接近最优（要比较结果，您首先需要从这里定义`Evolutionary`类）。

```py
evo = Evolutionary(salesman)
best_genome = evo.run_evolution(
    population_size=200, generation_limit=1000, crossover='pmx'
)
salesman.visualize(best_genome)
```

然而，这不应该成为学习新算法的障碍。人们总是可以使用不同的算法进行多次运行，并简单地选择最佳解决方案。

如果城市发生变化会怎样？在将城市添加到列表的情况下，在使用`.run()`之前，使用`.update_map()`和新的配置进行增量更新是直接的。这样做的好处是现有边之间的信息素可以重用。

```py
new_salesman = Salesman(num_cities=-1, x_lim=100, y_lim=100, read_from_txt='city_locations_new.txt')
aco.update_map(new_salesman)
new_best_solution = aco.run(n_iterations=500)
new_salesman.visualize(new_best_solution[:-1])
```

请记住，上述代码假设所有现有城市（节点）都没有改变，新城市被添加到列表的底部。如果有城市被删除，您需要保留`.pheromone`属性的相应部分，以保持现有节点之间的关系。

![来自 Jupyter 笔记本的结果。由作者截图。](img/5098fbfabc52adcdfca32f4bd49885b1.png)

来自 Jupyter 笔记本的结果。由作者截图。

## 结论

在这篇文章中，您学习了基准实现 ACO 背后的数学原理，其相关的直觉，以及实现此算法以解决 TSP 所需的代码。正如承诺的那样，您不需要了解蚂蚁或化学知识，就可以利用此算法的好处。

您也看到了代码是如何以即插即用的方式使用的，其中`SimpleACO`类（用于 ACO；在此介绍）与原本为`Evolutionary`类（用于 EA）编写的`Salesman`类无缝集成。

## 参考文献

[1] M. Dorigo, M. Birattari, 和 T. Stutzle, 蚂蚁群优化 (2006), [IEEE 计算智能杂志](https://ieeexplore.ieee.org/abstract/document/4129846/), 1(4), 28–39.

[2] M. Dorigo 和 T. Stützle, 简单蚂蚁群优化算法的实验研究 (2001)。在 [2001 WSES 国际进化计算会议](https://www.researchgate.net/profile/Marco-Dorigo/publication/2836765_An_Experimental-Study-of-the-Simple-Ant-Colony-Optimization-Algorithm/links/56cebf6a08ae4d8d649a78b6/An-Experimental-Study-of-the-Simple-Ant-Colony-Optimization-Algorithm.pdf)。

[3] M. Dorigo, V. Maniezzo 和 A. Colorni. Ant System: Optimization by a colony of cooperating agents (1996), [《IEEE 系统人机工程学 – 第 B 部分》](https://scholar.google.com/scholar?hl=en&as_sdt=0%2C5&q=M.+Dorigo%2C+V.+Maniezzo%2C+and+A.+Colorni.+Ant+System%3A+Optimization+by+a+colony+of+cooperating+agents+%281996%29.+IEEE+Transactions+on+Systems%2C+Man%2C+and+Cybernetics%E2%80%8A-%E2%80%8APart+B%2C+26%281%29%3A29%E2%80%9341.&btnG=#d=gs_cit&t=1705399694562&u=%2Fscholar%3Fq%3Dinfo%3AClpqG8AvNMIJ%3Ascholar.google.com%2F%26output%3Dcite%26scirp%3D0%26hl%3Den), 26(1):29–41.

[4] M. Dorigo 和 L. M. Gambardella. Ant Colony System: A cooperative learning approach to the traveling salesman problem (1997), [《IEEE 进化计算 Transactions》](https://ieeexplore.ieee.org/abstract/document/585892), 1(1):53–66, .

[5] T. Stützle 和 H. H. Hoos, MAX–MIN Ant System (2000), [《未来一代计算机系统》](https://www.sciencedirect.com/science/article/abs/pii/S0167739X00000431), 16(8):889–914.
