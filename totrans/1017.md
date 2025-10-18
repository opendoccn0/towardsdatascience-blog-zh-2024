# 使用遗传算法解决旅行商问题

> 原文：[`towardsdatascience.com/solving-the-travelling-salesman-problem-using-a-genetic-algorithm-c3e87f37f1de`](https://towardsdatascience.com/solving-the-travelling-salesman-problem-using-a-genetic-algorithm-c3e87f37f1de)

您可以在此处查看这个项目的笔记本***[这里](https://github.com/jdhwilkins/Genetic-Algorithm-Experiments)***。

![使用 DALL-E，OpenAI 生成的图像](img/59db9c098dee15c7df14eec1cb67eb2a.png)

使用 DALL-E，OpenAI 生成的图像

### 旅行商问题

旅行商问题（**TSP**）描述了一个场景，即销售人员希望访问多个城市，在返回起点之前，采取最短的可能路线。虽然这个问题看起来很简单，但它不仅没有已知的多项式时间解，而且也没有时间高效的方法来证明给定的解决方案确实是最佳的。

相反，我们通常使用启发式算法来给出一个足够用于许多实际应用的近似解。在[这篇文章](https://medium.com/@jdhwilkins/why-we-cant-completely-solve-the-travelling-salesman-problem-16b017d4a52a)中，我们将探讨使用遗传算法生成“良好”解决方案的不同方法。要深入了解 TSP 的困难以及一些用于解决它的启发式方法的总结，请查看***这篇文章***。

### 遗传算法

遗传算法（**GA**）是一种基于生物进化的机器学习技术。它是一种指导性的随机搜索算法，可以非常有效地探索大的解空间。GA 涉及构建一个“染色体”种群，这些染色体作为我们试图解决的问题的潜在解决方案。然后我们对这些染色体进行操作，以在许多代中驱动渐进式改进。本文的其余部分假设对 GA 的步骤有基本的了解，要查看过程的更详细总结，请查看***这篇文章***。

### 快速进入图论

数学上的***图***是由***节点***（有时称为***顶点***）组成的对象，这些节点通过***边***连接。附加到边上的标签表示节点之间的权重或距离。应用于 TSP，这意味着我们将使用节点来表示我们希望访问的城市，而边的权重告诉我们城市之间的距离。

![由 5 个节点（A，... E）组成的图，每对节点之间都有边](img/4c1c32e33bfce0a3bc25f88721b83b99.png)

由 5 个节点（A，… E）组成的图，每对节点之间都有边

我们可以使用***距离矩阵***来描述一个图，其中矩阵中的值代表相应边的权重。例如，坐标（3，4）中的值代表顶点 3 和顶点 4 之间边的权重。请注意，矩阵在对角线上是对称的，所以（3，4）和（4，3）是相同的。直观上，这意味着从 A 到 B 的距离与从 B 到 A 的距离相同。TSP 有放松这个标准的版本，但这里不会讨论。

```py
# for a graph with 5 nodes, we require a 5x5 matrix
# each column and row corresopnds to one of the nodes
[ [  0, 28,  6, 23, 22 ], 
  [ 28,  0, 12, 12, 16 ],
  [  6, 12,  0, 29,  4 ],
  [ 23, 12, 29,  0, 15 ],
  [ 22, 16,  4, 15,  0 ]]

# element in index (3, 4) = 15 = (4, 3)
# this represents the edge between node D (3) and E (4) in the graph above
```

由于没有边连接节点自身，我们可以看到这个矩阵的所有对角线条目（[0, 0]，[1, 1]，等等）都是 0。

### TSP 建模

随着图中节点数量的增加，可能的路线数量呈指数增长。在这个例子中，我们将使用一个有 10 个节点的图。这将给我们`181,440 = (10-1)! / 2`个需要考虑的可能路线。这绝对是一个合适的起始搜索空间。

如果搜索空间太小，最优解很可能会在算法的前几次迭代中找到，这使得这种方法变得多余。（尝试在一个有 6 个顶点的图上运行代码，以查看这个例子）

![](img/1f8cbdaf81f7d683416aa29e9860795a.png)

为了解决 TSP，我们需要找到一个循环（闭合回路），它恰好通过每个节点一次。因此，我们不能在每次循环中使用一条边超过一次。我们需要找到一个权重最小（涉及边的权重之和）的循环，以产生问题的最优解。

为了构建我们的种群，我们需要知道我们的解决方案应该采用什么格式。对于一个有 5 个节点的图，我们的解决方案可能看起来像`A-B-C-D-E-A`，然而，由于我们总是从 A 开始和结束，我们不需要在编码中包含这一点。这使我们有一个 B-C-D-E 的解决方案。因此，我们种群中的染色体将是这些 4 个节点的一些排列。为了程序的简单性，我们将使用数字（从 0 开始）而不是节点的字母名称。我们种群中元素的数量是我们可以改变以改进结果的一个参数，所以我们将将其作为一个变量（pop_size）。

```py
def generate_initial_population(num_nodes, pop_size):

    nodes = [i for i in range(1, num_nodes)] # excluding start node (A)
    population = []

    for i in range(pop_size):
        random.shuffle(nodes)
        population.append(nodes.copy())

    return population
```

这是一个有 10 个节点的图的样本种群（大小为 10）：

```py
[[3, 7, 4, 2, 9, 5, 6, 8, 1],
 [5, 4, 9, 2, 3, 6, 8, 7, 1],
 [8, 7, 5, 2, 3, 4, 1, 9, 6],
 [9, 3, 2, 1, 5, 4, 7, 8, 6],
 [9, 7, 5, 3, 4, 6, 1, 8, 2],
 [1, 3, 6, 9, 7, 5, 4, 2, 8],
 [6, 8, 3, 2, 7, 5, 9, 1, 4],
 [9, 6, 5, 3, 2, 7, 8, 4, 1],
 [5, 2, 7, 1, 8, 3, 6, 9, 4],
 [1, 7, 3, 8, 5, 4, 9, 2, 6]]
```

现在我们需要定义一个***适应度函数***。这个函数将用于评估我们染色体的成功程度。由于我们的目标是通过每个节点最小化循环的重量，因此我们的适应度函数计算这个值是有意义的。例如，染色体 B-C-D-E 将会有一个通过 AB + BC + CD + DE + EA 计算出的适应度分数。

```py
def fitness(chromosome, m):
    # distance matrix, m

    score = 0

    for i, gene in enumerate(chromosome):
        if i == 0:
            score += m[0, gene] # edge between start node and first in chromosome
        else:
            score += m[gene, chromosome[i-1]] # edge between any other pair of nodes

    score += m[0, chromosome[-1]] # edge connecting back to start node

    return 100/score # take the reciprocol and scale
```

缩放并取适应度分数的倒数也是有意义的。这是因为数值成本更低的路线是更好的解决方案，但如果更好的路线用更高的值表示，这会很有帮助。

完成设置的最后一步是将我们的种群按其适应度分数排序，将最适应的个体放在顶部。这是一个可选步骤，但它会使我们的工作更简单。以下代码将到目前为止的所有设置组合在一起。

```py
node_labels = {0: "A", 1: "B", 2: "C", 3: "D", 4: "E", 5: "F", 6: "G", 7: "H", 8: "I", 9: "J"}

# generate the graph (distance matrix)
m = generate_graph(num_nodes=10)

# build our initial population of chromosomes
# population consisting of 20 random individuals
population = generate_initial_population(num_nodes=10, pop_size=20)

# evaluate the fitness of our population (using parallel array)
fitness_scores = [ fitness(i, m) for i in population]

# sort population by their fitness score
order = np.array(sorted([*enumerate(fitness_scores)], key=lambda x: x[1], reverse=True), dtype=int)[:, 0] 
population = [population[i] for i in order]
fitness_scores = sorted(fitness_scores, reverse=True)
```

```py
# Initial population after sorting: 

Chromosome: [4, 1, 7, 5, 6, 8, 2, 9, 3]  Fitness: 0.806
Chromosome: [4, 8, 9, 7, 3, 5, 1, 2, 6]  Fitness: 0.8
Chromosome: [6, 7, 8, 9, 5, 3, 1, 2, 4]  Fitness: 0.746
Chromosome: [8, 4, 2, 7, 6, 1, 5, 3, 9]  Fitness: 0.735
Chromosome: [6, 9, 3, 8, 5, 7, 1, 2, 4]  Fitness: 0.725
Chromosome: [1, 9, 3, 5, 6, 4, 2, 8, 7]  Fitness: 0.704
Chromosome: [8, 4, 1, 5, 3, 2, 6, 7, 9]  Fitness: 0.694
Chromosome: [1, 8, 4, 2, 6, 5, 9, 3, 7]  Fitness: 0.671
Chromosome: [4, 5, 7, 8, 3, 1, 9, 2, 6]  Fitness: 0.658
Chromosome: [7, 8, 5, 6, 9, 3, 4, 1, 2]  Fitness: 0.654
Chromosome: [3, 7, 1, 8, 2, 9, 6, 4, 5]  Fitness: 0.637
Chromosome: [8, 1, 6, 9, 4, 2, 3, 5, 7]  Fitness: 0.629
Chromosome: [1, 4, 6, 3, 5, 7, 2, 8, 9]  Fitness: 0.621
Chromosome: [8, 7, 2, 5, 6, 1, 9, 4, 3]  Fitness: 0.61
Chromosome: [8, 7, 2, 9, 6, 3, 4, 1, 5]  Fitness: 0.588
Chromosome: [2, 4, 5, 6, 8, 1, 3, 7, 9]  Fitness: 0.575
Chromosome: [8, 3, 2, 5, 4, 7, 9, 1, 6]  Fitness: 0.556
Chromosome: [3, 8, 7, 5, 9, 4, 2, 1, 6]  Fitness: 0.552
Chromosome: [9, 7, 6, 1, 3, 8, 5, 4, 2]  Fitness: 0.535
Chromosome: [3, 8, 9, 5, 4, 6, 1, 7, 2]  Fitness: 0.498
```

到目前为止，我们已经构建了我们的图，生成了我们的初始种群，并编写了一个函数来评估染色体的适应度。现在我们只需要改进我们的解决方案。

### 选择

GA（遗传算法）中涉及几个重复的步骤。我们将首先讨论的是选择。我们可以从各种不同的选择算法中进行选择，但我们希望选择一个能够更频繁地选择更适应个体的算法。为此，我们使用所谓的“轮盘赌选择”，这是一种基于个体适应度分数的加权随机选择。我们将选择样本大小为 2，以选择 2 个父染色体。

```py
# roulette wheel selection 
# weighted random selection based on fitness score
def roulette_wheel_selection(pop_size, fitness_scores):
    return(random.choices(range(pop_size), weights=fitness_scores, k=2))
```

### 交叉

下一步是创建我们的交叉函数，它充当“繁殖”阶段。这里的想法是，给定我们的两个父染色体，我们执行一些操作以产生两个后代，这些后代是父母基因的混合。

由于我们的染色体代表的是节点访问的排列，或顺序，我们不能简单地取每个父母的一半，因为子染色体可能不包含正确的节点，或者可能有重复，因此是无效的解决方案。相反，我们将实现所谓的基于顺序的交叉。

我们首先随机选择 3 个节点。然后我们确定它们在每个染色体中出现的顺序。我们重新排列这些值，在每个染色体中，以匹配它们在另一个父母中出现的顺序。这给我们产生了两个不同的后代。

```py
randomly selected values: [1, 5, 9]

Parent 1: [4, *1*, 7, *5*, 6, 8, 2, *9*, 3]  
Parent 2: [4, 8, *9*, 7, 3, *5*, *1*, 2, 6]

order in which they appear in parent 1: [1, 5, 9]
order in which they appear in parent 2: [9, 5, 1]

rearrange the values in parent 1 to match the order in parent 2:
child 1: [4, *9*, 7, *5*, 6, 8, 2, *1*, 3]

do the same with parent 2 to match parent 1:
child 2: [4, 8, *1*, 7, 3, *5*, *9*, 2, 6]
```

这两个孩子现在是他们父母基因的组合。

染色体可以以许多不同的方式进行交叉，这很大程度上取决于染色体的编码方式。交叉的目标是将两个好解决方案的部分结合起来，以期产生一个更好的解决方案，因此任何以有效方式混合它们的任何方法都值得研究。我们没有理由必须坚持像这个例子中那样使用 3 个值，我们也可以用 4 个或 5 个值来做同样的操作。这是你可以改变以调整算法性能的另一个变量。也许选择 4 个会给你更好的混合，因此更好的结果，但你需要测试来找出这一点。

### 突变

算法的最后一个主要步骤是突变步骤。引入一些随机突变到我们的染色体中对于算法探索搜索空间中的更多可能性非常重要。它还可以防止基因池变得太小，导致算法收敛到一个非最优解。

我们在这里介绍了两种不同的突变算法，这样我们就可以尝试两种算法，看看哪一种效果最好。第一种是在染色体内部交换两个节点：

```py
# swap mutation - swap 2 values in a chromosome
def mutate1(x):
  # random choice  
  index = np.random.choice(range(len(x)), size=2, replace=False)

  # swap values
  temp = x[index[0]]
  x[index[0]] = x[index[1]]
  x[index[1]] = temp

  return x
```

我们将要尝试的第二种变异算法是随机重新插入一个值。我们随机选择并移除一个值，然后将其随机插入到另一个位置。

```py
# random insertion - remove a value and re-insert it in a random 
def mutate2(x):
  # random choice of value
  index = random.choice(range(len(x)))

  # remove value
  temp = x[index]
  x.remove(temp)

  # randomly re-insert value
  x.insert(random.choice(range(len(x))), temp)
  return x
```

### 遗传算法的结构及其参数

让我们先看看遗传算法的伪代码，以了解正在发生的事情。然后我们将用 Python 实现它。

```py
# generate initial population and evaluate its fitness
# sort population by fitness

# REPEAT (for number of generations/iterations or until stop criteria met)
    # REPEAT: build new population
        # select 2 parents
        # crossover of parents to produce offspring
        # mutate offspring
        # add them to new population
    # evaluate new population using fitness function
    # sort new population by fitness scores
```

这是一个相当简单的流程，但我们需要考虑的参数还有一些。这些是需要考虑的因素，以便最大化算法的性能。

+   **交叉阈值**：交叉可以帮助产生新的更好的解决方案，但它也可能破坏现有的好染色体。在前几代中，我们可能希望有大量的交叉以快速找到更好的解决方案，然而，在稍后，我们可能希望减少交叉破坏，以便我们微调解决方案。交叉阈值是一个权衡，帮助我们平衡这两个目标。当我们达到交叉步骤时，我们生成一个随机值。如果这个值低于阈值，我们就进行交叉，否则后代是父母的相同副本，不发生交叉。

+   **变异阈值**：变异阈值的工作原理与交叉阈值类似，但它是针对变异步骤的。变异使我们能够探索我们解决方案周围的区域。如果我们对每个染色体都进行变异，我们可能会修改它们太多，错过一些好的解决方案。如果我们根本不进行变异，我们的种群将迅速收敛到一个次优解（由于加权选择步骤）。

+   **精英主义**：有时，偶然间我们可能在早期代中发现一个好的解决方案。精英主义允许我们将一代中的最佳染色体复制到下一代，从而保留好的解决方案。精英主义参数决定了有多少个最佳解决方案被复制到下一代。这个值通常设置为 1。增加这个参数是有风险的，因为它可能导致次优解，然而，更高的值将导致更快收敛。

+   **种群大小**：拥有更大的种群大小允许算法在每一代探索更多的可能性。这可以让你找到更好的整体解决方案，而不是收敛到一个更差的解决方案。

+   **迭代次数**：迭代次数是算法完成其周期次数的数量。更多的迭代可能会产生更好的结果，但计算时间会更长。对于种群大小也是如此，因此在设置这两个参数时存在权衡。

### 算法的 Python 实现

我们还引入了一个```pymean_fitness_scores`` and a```最佳适应度分数“数组，以便跟踪算法在每一代的进度。这将使我们能够可视化算法的进度，并有助于我们稍后优化参数。

```py
# main genetic algorithm function
# we pass our selection, crossover and mutation functions as parameters so they
# can be swapped in and out
# we also pass the number of iterations, elitism constant, and our thresholds
def genetic_algorithm(population, iterations, selection, crossover, crossover_threshold, mutation, mutation_threshold, elitism):

    pop_size = len(population)

    mean_fitness_scores = []
    best_fitness_scores = []

    ### EVALUATE INITIAL POPULATION ###
    fitness_scores = [ fitness(i, m) for i in population]

    ### SORT INITIAL POPULATION ###
    order = np.array(sorted([*enumerate(fitness_scores)], key=lambda x: x[1], reverse=True), dtype=int)[:, 0] 
    population = [population[i] for i in order]
    fitness_scores = sorted(fitness_scores, reverse=True)

    ### GENERATION LOOP ###
    for iter in range(iterations):

        new_pop = copy.deepcopy(population)
        replaced = elitism

        # build new population
        while(replaced < pop_size):

            # selection
            index = selection(pop_size, fitness_scores)

            # crossover
            if random.random() < crossover_threshold:
                child1, child2 = crossover(population[index[0]].copy(), population[index[1]].copy())
            else:
                child1, child2 = population[index[0]].copy(), population[index[1]].copy()

            # mutation
            if random.random() < mutation_threshold:
                child1 = mutation(child1)
            if random.random() < mutation_threshold:
                child2 = mutation(child2)

            # replacement
            new_pop[replaced] = child1
            replaced += 1
            if replaced < pop_size:
                new_pop[replaced] = child2
                replaced += 1

        # evaluation
        population = new_pop
        fitness_scores = [fitness(i, m) for i in population]

        # sort population by fitness
        order = np.array(sorted([*enumerate(fitness_scores)], key=lambda x: x[1], reverse=True), dtype=int)[:, 0] 
        population = [population[i] for i in order]
        fitness_scores = sorted(fitness_scores, reverse=True)

        # calculate mean and maximum fitness score of this generation
        mean_fitness_scores.append(np.mean(fitness_scores))
        best_fitness_scores.append(fitness_scores[0])

    # we return the mean and best fitness scores, as well as the best chromosome found
    return(mean_fitness_scores, best_fitness_scores, population[0].copy())
```

### 测试

显示的参数已经被调整，以便在合理的时间内给出一致的解决方案。算法运行只需几秒钟，产生的结果始终优于最近邻方法。

```py
### PARAMETERS ###
iterations = 250
pop_size = 300
num_nodes = 10

### GENERATE GRAPH ###
m = generate_graph(num_nodes)
draw_graph(node_labels, m)

### GENERATE INITIAL POPULATION ###
population = generate_initial_population(num_nodes=num_nodes, pop_size=pop_size)

### RUN GENETIC ALGORITHM ###
mean_fitness, best_fitness, tour = genetic_algorithm(
  population=population,
  iterations=iterations,
  selection=roulette_wheel_selection,
  crossover=order_crossover,
  crossover_threshold=0.7,
  mutation=mutate1,
  mutation_threshold=0.3,
  elitism=1 
)
```

结果：

![我们正在解决的图（从 A 开始和结束）](img/7f50cee7a1c371d9c88da3e228fbe3a1.png)

我们正在解决的图（从 A 开始和结束）：

![此视图使我们能够看到随着时间的推移的改进，以及算法的收敛情况](img/727ecea2344fda8683a7bcd81dd13bb6.png)

这种视图使我们能够看到随着时间的推移的改进，以及算法的收敛情况

```py
Best Tour: ['A', 'G', 'C', 'E', 'I', 'F', 'J', 'D', 'H', 'B', 'A']
  Weight: 73

Nearest Neighbour:  ['A', 'E', 'C', 'H', 'B', 'I', 'J', 'D', 'G', 'F', 'A']
  Weight: 129
```

如您所见，种群随着时间的推移看到了很大的改进，染色体在平均上持续变得更好。我们看到平均值的起伏，因为探索了不同的可能性，但在长期来看，整体趋势是积极的。

我们的最佳适应度值很快就会稳定下来。这在一定程度上是因为解空间的大小太小，以至于不需要很多次重复就能找到最佳解。再次用 12 个节点进行测试，随着时间的推移显示出更多的持续改进（见下文）

由于生成的随机性，很难预测算法何时会找到一个最佳值。也很难说是否更多的迭代会找到一个比上面更好的解决方案，或者只是浪费了更多的处理时间。根据我的测试，大约 200 次重复后，很少发现任何改进。但根据这个算法被使用的上下文和节点数量，您可能需要运行更长的时间以产生更好的解决方案。

例如，我在一个有 12 个节点的图上运行了另一个测试，`iterations=1500`和`population size=1000`。运行时间为 2 分钟，但结果非常相似。平均分数似乎在几百代后稳定下来，并且在那之后没有看到任何重大改进。在迭代 1200 左右找到了一个新的最佳分数，但只是微小的改进。这真正突出了这样一个系统所存在的准确性-时间权衡，其中增加的大小和频率随时间而减少。

![](img/78d760ff42bf1f1946fcf94507e7988a.png)![](img/07f1bd312379233de95154e6a261b4a4.png)

```py
Best Tour: ['A', 'C', 'B', 'D', 'H', 'J', 'K', 'E', 'F', 'G', 'I', 'L', 'A']
  Weight: 97.0

Nearest Neighbour:  ['A', 'K', 'E', 'F', 'I', 'L', 'G', 'B', 'D', 'H', 'J', 'C', 'A']
  Weight: 108
```

我们还可以研究调整仅一个参数，在这种情况下是变异阈值，如何产生相当不同的结果：

![](img/089bef4e3a81b0cdd7141a866d5206ca.png)![[LEFT]变异阈值 = 0 [RIGHT]变异阈值 = 0.25](../Images/eab304d630a885620dace560e0244874.png)

[LEFT]变异阈值 = 0 [RIGHT]变异阈值 = 0.25

左侧的图显示了种群在 70 代后迅速收敛，之后几乎没有变化。相比之下，右侧的图，其中存在变异，显示了种群中更多的变化，允许探索更多的可能性。

如果你想探索每个因素如何影响算法的结果，请查看这个项目的笔记本，[这里](https://github.com/jdhwilkins/Genetic-Algorithm-Experiments)。

* * *

GA（遗传算法）提供了一种引人入胜且强大的方法来解决旅行商问题以及许多具有大可搜索解空间的其他类似问题。虽然这个实现可能不是最有效的，但它仍然能够在合理的时间内产生足够的解决方案。其结果与，如果不是优于，其他简单的启发式方法，如最近邻算法相当。

正如我们所见，算法的参数都是相互依赖的，并突显了支撑许多决策和优化问题的时间-精度权衡。我相信研究这些参数的相互作用以及它们如何影响结果，是一种有价值的学习经历，并且可以提供对许多不同场景中因素相互作用的更深入理解。

虽然不太常用，但遗传算法展示了我们如何使用简单的可重复方法来解决可能没有解析解的大、复杂问题。

* * *

*除非另有说明，所有图像均为作者所有。
