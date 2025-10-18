# 如何在 Python 中从头开始构建遗传算法

> 原文：[`towardsdatascience.com/how-to-build-a-genetic-algorithm-from-scratch-in-python-289d895787e2`](https://towardsdatascience.com/how-to-build-a-genetic-algorithm-from-scratch-in-python-289d895787e2)

## 简介

遗传算法的美丽之处在于它们直接受到自然的启发，更具体地说，是自然选择的过程：

> 自然选择，是一种通过选择性地繁殖其[基因型](https://www.britannica.com/science/genotype)或遗传构成的变化，使生物体适应其[环境](https://www.britannica.com/science/environment)的过程[1]。

更广泛地说，自然选择是进化的主要机制之一。我对这一机制着迷，因为它在数百万年的时间里改变了自然世界。更有趣的是，我们可以通过遗传算法利用自然选择的力量。

遗传算法模拟非自然环境中的自然选择，通常类似于商业资源优化。尽管如此，它当然不仅限于这些类型的用例。

在这篇文章中，我将向读者展示如何使用 Python 构建自己的遗传算法并将其应用于实际案例。

## 为什么使用遗传算法？

你听说过背包问题吗？这是一个假设场景，其中一个人有一个空间有限的背包，需要用尽可能有价值的物品填充它，前提是它们必须保持在有限的空间内。现在，一个人可以随机填充背包中的物品并计算每一代以找到最有价值的组合；然而，这可能会花费大量时间。遗传算法可以使你更快地收敛到解决方案。

现在想象一下，如果你不是在填充背包，而是需要为特定项目合理分配数百万美元的资源，优化不同阶段的复杂供应链的库存，或者在我们将要讨论的例子中，优化大型零售店的商品摆放。这些商业问题的可能解决方案数量可能接近我们无法想象的数字。然而，遗传算法可以帮助开发最优解。

## 基因算法由什么组成？

在编码之前，审查遗传算法的各个组件至关重要。对这些组件有一个扎实的理解使得编码变得无缝。

如前所述，遗传算法是受自然选择启发的。自然选择涉及多个个体（*一个种群*）在特定环境中相互作用和生存。随着时间的推移，具有更适合其特定环境特征的个体往往会从一代传到下一代，而具有不太适合的特征的个体将灭绝。

特征是通过称为交叉的过程从一代传给下一代的，在这个过程中，两个个体配对并产生具有与父母相似特征的后代。偶尔，会发生突变，后代发展出父母未遗传的特征。请注意，这种类型的出现在大自然中是罕见的。

在自然界中，这些特征被编码在称为染色体的东西中。为了更正式的定义，请看下面：

> 染色体是由蛋白质和单个 DNA 分子组成的线状结构，用于携带基因组信息从细胞到细胞。在植物和动物（包括人类）中，染色体位于细胞的细胞核中。人类有 22 对编号的染色体（自动染色体）和一对性染色体（XX 或 XY），共 46 条。每一对包含两个染色体，每个来自父母一方，这意味着孩子从母亲那里继承了一半的染色体，从父亲那里继承了一半。在细胞分裂时细胞核溶解时，可以通过显微镜看到染色体[2]。

遗传算法中的染色体看起来像是一个列表，每个位置代表一个特征。如果具有该染色体的个体拥有该特征，列表中的位置将有一个二进制指示器显示它具有该特征（通常用 1 和 0 表示）。

那么，我们如何确保更有利的特征从一代传给下一代？我们如何确保特征的最佳组合，更不用说个体特征，被传递下去？我们可以通过将所谓的适应度函数应用于染色体来实现这一点。适应度函数是遗传算法成功的关键。它是应用于种群中每个个体及其后续代的生存指标。可以利用适应度函数确保得分较高的个体更有可能将他们的特征传递给下一代。

## 遗传算法 – 可视化

可视化遗传算法流程使理解变得容易得多。让我们以我喜欢的游戏系列《辐射》为灵感，来玩一个假设的种群。下面的图片代表了一个*种群*，其中的*个体*是各种《辐射》游戏中的主要角色。在《辐射》游戏中，玩家可以自定义他们的属性来开始游戏。我使用了这种灵感为每个角色构建了*染色体*。最后，我还为每个*个体*添加了*适应度函数*得分。请注意，在这个假设的例子中，我并没有进行任何实际的计算来得到适应度函数；这只是为了可视化目的（我们将在现实世界的例子中看到一个更全面的适应度函数得分）。

![由作者提供的图片](img/985ef9a3c85962b83ace24da2935552d.png)

由作者提供的图片

上述是第一代；接下来，让我们可视化交叉阶段发生的情况。假设孤独漫游者和被选中的人配对并有两个孩子。每个孩子都会从他们的父母那里继承特征。我们将通过在父母的染色体中随机选择一个截止点来指定这种继承方式。为了确保每个孩子都有他们自己独特的染色体组合，第一个孩子将从截止点左侧继承父母 1 的特征，从右侧继承父母 2 的特征。至于第二个孩子，情况正好相反。第二个孩子还发生了一次突变，它意外地获得了一个额外的属性。最后，我们计算了两个孩子的适应度函数得分。由于废土世界的残酷，只有孩子 1 存活下来，因为他们有更高的适应度函数得分，因此比他们的兄弟姐妹更能适应废土世界。

![作者提供的图片](img/6a6b7c8427c8dd8d1701c11518fb40d9.png)

作者提供的图片

## 现实世界应用案例——商品优化

![由 DALL-E 生成的图片](img/acf9d5ebc924b7cb22ad1a45926c8257.png)

由 DALL-E 生成的图片

让我们测试一下遗传算法，并使用它来解决一个现实世界的商业问题——商品优化。下次当你走进像塔吉特或沃尔玛这样的大型超市时，你是否曾想过将产品摆放在货架上的工作、规划和策略？一些这些商店有数百个通道，通道长度方向上有多个货架，每个货架上有时有数百种产品。想想看，这可以组合出多少种可能。

### 情景

你是一家零售公司的数据科学家。公司刚刚开设了一家微型商店，并希望上架 50 种产品。由于空间有限，除了估计的利润外，每种产品还会占用一定空间，因此你被要求在空间限制的条件下，找到最盈利的产品组合。

## 解决方案——创建遗传算法

知道这个问题的无数解决方案，你决定使用遗传算法。以下是可供库存的产品列表。请注意，我们的微型商店只有 100 个单位的货架空间。

```py
retail_store_items = {
    "Toothpaste": {
        "shelf_space": 1,
        "expected_profit": 2.50
    },
    "Shampoo": {
        "shelf_space": 3,
        "expected_profit": 3.75
    },
    "Conditioner": {
        "shelf_space": 3,
        "expected_profit": 3.50
    },
    "Body Wash": {
        "shelf_space": 3,
        "expected_profit": 3.00
    },
    "Deodorant": {
        "shelf_space": 1,
        "expected_profit": 2.20
    },
    "Lotion": {
        "shelf_space": 3,
        "expected_profit": 3.00
    },
    "Shaving Cream": {
        "shelf_space": 2,
        "expected_profit": 2.50
    },
    "Razor Blades": {
        "shelf_space": 1,
        "expected_profit": 4.50
    },
    "Mouthwash": {
        "shelf_space": 2,
        "expected_profit": 2.00
    },
    "Hand Soap": {
        "shelf_space": 1,
        "expected_profit": 1.50
    },
    "Facial Tissue": {
        "shelf_space": 2,
        "expected_profit": 1.20
    },
    "Paper Towels": {
        "shelf_space": 5,
        "expected_profit": 3.00
    },
    "Toilet Paper": {
        "shelf_space": 5,
        "expected_profit": 2.80
    },
    "Dish Soap": {
        "shelf_space": 3,
        "expected_profit": 2.75
    },
    "Laundry Detergent": {
        "shelf_space": 6,
        "expected_profit": 4.50
    },
    "Fabric Softener": {
        "shelf_space": 3,
        "expected_profit": 3.50
    },
    "Bleach": {
        "shelf_space": 4,
        "expected_profit": 2.00
    },
    "All-Purpose Cleaner": {
        "shelf_space": 3,
        "expected_profit": 2.50
    },
    "Glass Cleaner": {
        "shelf_space": 2,
        "expected_profit": 2.00
    },
    "Furniture Polish": {
        "shelf_space": 2,
        "expected_profit": 2.50
    },
    "Trash Bags": {
        "shelf_space": 4,
        "expected_profit": 3.00
    },
    "Light Bulbs": {
        "shelf_space": 2,
        "expected_profit": 1.50
    },
    "Batteries": {
        "shelf_space": 1,
        "expected_profit": 2.00
    },
    "Extension Cords": {
        "shelf_space": 3,
        "expected_profit": 4.00
    },
    "Pet Food": {
        "shelf_space": 6,
        "expected_profit": 3.50
    },
    "Cat Litter": {
        "shelf_space": 5,
        "expected_profit": 4.00
    },
    "Dog Leash": {
        "shelf_space": 2,
        "expected_profit": 3.00
    },
    "Pet Shampoo": {
        "shelf_space": 2,
        "expected_profit": 2.50
    },
    "Pet Toys": {
        "shelf_space": 2,
        "expected_profit": 1.50
    },
    "Shower Curtain": {
        "shelf_space": 4,
        "expected_profit": 3.00
    },
    "Bath Towels": {
        "shelf_space": 4,
        "expected_profit": 4.00
    },
    "Bed Sheets": {
        "shelf_space": 6,
        "expected_profit": 8.00
    },
    "Pillows": {
        "shelf_space": 5,
        "expected_profit": 5.00
    },
    "Blankets": {
        "shelf_space": 6,
        "expected_profit": 6.00
    },
    "Curtains": {
        "shelf_space": 5,
        "expected_profit": 7.00
    },
    "Wall Clocks": {
        "shelf_space": 3,
        "expected_profit": 4.50
    },
    "Picture Frames": {
        "shelf_space": 2,
        "expected_profit": 2.00
    },
    "Candles": {
        "shelf_space": 2,
        "expected_profit": 2.50
    },
    "Vases": {
        "shelf_space": 3,
        "expected_profit": 3.00
    },
    "Decorative Pillows": {
        "shelf_space": 4,
        "expected_profit": 3.50
    },
    "Alarm Clocks": {
        "shelf_space": 2,
        "expected_profit": 2.00
    },
    "Phone Chargers": {
        "shelf_space": 1,
        "expected_profit": 3.00
    },
    "USB Cables": {
        "shelf_space": 1,
        "expected_profit": 1.50
    },
    "Headphones": {
        "shelf_space": 2,
        "expected_profit": 5.00
    },
    "Laptop Sleeves": {
        "shelf_space": 2,
        "expected_profit": 4.00
    },
    "Notebooks": {
        "shelf_space": 2,
        "expected_profit": 1.50
    },
    "Pens": {
        "shelf_space": 1,
        "expected_profit": 1.00
    },
    "Sticky Notes": {
        "shelf_space": 1,
        "expected_profit": 1.00
    },
    "Folders": {
        "shelf_space": 2,
        "expected_profit": 1.50
    },
    "Scissors": {
        "shelf_space": 1,
        "expected_profit": 2.00
    }
}
```

## 面向对象编程

为了执行此解决方案，我们将用 Python 构建两个类：一个代表我们可以选择的产品组合，另一个用于我们的遗传算法，帮助我们收敛到商店中最佳的产品组合。

## 库

为了保持从头开始构建这个算法的精神，我将使用非常少的库，这意味着我必须构建我自己的类和方法来使这个算法得以实现。以下是此代码将使用的唯一两个库：

```py
import random
from tqdm import tqdm
```

## 个体类

正如我刚才提到的，我们的 *个体* 类将代表 _retail_store*items* 字典中产品的组合。这个类将有以下属性：

+   *商品:* 可供选择的商品的一个嵌套字典。

+   _max_shelf*space:* 我们选择的商品可以占用的最大货架空间。

+   *染色体:* 一系列 1 和 0，表示是否包含 *商品* 中的产品。每个染色体将与商品的长度相同。1 和 0 将随机生成。

+   _occupied*space:* 所选商品子集占用的空间量。这将通过适应度函数来计算。

+   _ 总预期*利润*: 通过所选商品子集预期的总利润。这将通过一个适应度函数来计算。

+   *代:* 这将是将此类纳入遗传算法后，个体的一代占位符。

```py
class Individual():
  def __init__(self,merch,max_shelf_space):
    self.merch = merch
    self.max_shelf_space = max_shelf_space
    self.chromosome = [random.choice([0, 1]) for _ in range(len(merch))]
    self.occupied_space = 0
    self.total_expected_profit = 0
    self.generation = 0
```

### 适应度方法

我们的适应度函数将为我们计算两个属性：占用空间和总预期利润。为此，我们将遍历染色体，将每个 1 或 0 作为乘数与每个商品的占用空间和预期利润相乘，并将它们添加到我们提到的属性中。请注意，如果我们的产品子集超过 _max_shelf*space*，_total_expected*profit* 将自动为 0。记住，这将是我们的遗传算法的核心；它是决定哪些产品组合将渗透到下一代并收敛到最佳解决方案的驱动力。

```py
def fitness(self):
  for (item, values), multiplier in zip(self.merch.items(),self.chromosome):  
    self.occupied_space += values['shelf_space'] * multiplier
    self.total_expected_profit += values['expected_profit'] * multiplier
    if self.occupied_space > self.max_shelf_space:
       self.total_expected_profit = 0
       break
```

### 交叉方法

接下来，我们将构建我们的交叉函数。这个函数将接受两个单独的 *个体* 类实例，为每个实例的染色体随机生成两个截止点，并使用它来创建四个新的个体类，本质上这两个个体的后代。之前，我们讨论了交叉如何产生两个后代。我构建这个函数是为了确保我们有四个，因为当我们开发我们的遗传算法时，我希望有更全面的子实例选择来渗透下一代。此外，请注意，当这个函数被调用时，每个孩子的 *代* 属性会增加 1。

```py
def crossover(self,partner):
    cutoff_1 = random.randint(1,len(self.chromosome))
    cutoff_2 = random.randint(1,len(self.chromosome))

    child1 = Individual(self.merch,self.max_shelf_space)
    child2 = Individual(self.merch,self.max_shelf_space)
    child3 = Individual(self.merch,self.max_shelf_space)
    child4 = Individual(self.merch,self.max_shelf_space)

    child1.chromosome = partner.chromosome[:cutoff_1] + self.chromosome[cutoff_1:]
    child2.chromosome = self.chromosome[:cutoff_1] + partner.chromosome[cutoff_1:]
    child3.chromosome = partner.chromosome[:cutoff_2] + self.chromosome[cutoff_2:]
    child4.chromosome = self.chromosome[:cutoff_2] + partner.chromosome[cutoff_2:]

    child1.fitness()
    child2.fitness()
    child3.fitness()
    child4.fitness()

    child1.generation = self.generation + 1
    child2.generation = self.generation + 1
    child3.generation = self.generation + 1
    child4.generation = self.generation + 1

    return child1,child2,child3,child4
```

### 突变方法

随着算法的进行，有可能它不会适当地收敛，因为它没有探索除了我们适应度和交叉函数在代之间加强的其他组合。这与神经网络的学习率过高时发生的情况非常相似。这就是突变函数发挥作用的地方。给定一个概率，我们的突变函数将随机改变个体的一个染色体。就这么简单。当我们编写遗传算法类时，我们将在交叉之后调用突变函数，以便每一代的孩子们都有机会形成新的属性。

```py
def mutation(self,rate):
    if random.random() < rate:
      random_position = random.randint(0,len(self.chromosome)-1)
      if self.chromosome[random_position] == 0:
        self.chromosome[random_position] = 1
      else:
        self.chromosome[random_position] = 0
      self.fitness()
```

### 查看库存函数

我出于好奇决定添加这个可选功能。它让我们可以快速查看单个实例的产品子集。

```py
 def view_shelf(self):
    for (item, values), multiplier in zip(self.merch.items(),self.chromosome):
      if multiplier == 1:
        print(item)
```

## 遗传算法类

阶段已经设定，我们将构建我们的遗传算法类。最终，这个类将运行自然选择模拟，并将识别出的最佳表现个体存储起来。这个类将具有以下属性：

+   `_population*size*: 每次算法迭代中每个种群的大小。`

+   `_num_of*generations:* 要运行的迭代总数。`

+   `_mutation*rate:* 在个体类中调用交叉函数时应用于每个子代的突变率。`

+   `_max_shelf*space:* 与个体类中相同的属性。`

+   `*items:* 可供选择的可用项目的嵌套字典。`

+   `_best_expected*profit:* 从所有迭代中记录的最佳总期望利润的占位符。`

+   `_best*Individuals:* 一个列表，每当发现后续的个体类击败最新的最佳期望利润时，就会添加到其中。`

+   `*population:* 一个列表，每个代数的种群都将应用于其中。`

```py
class GeneticAlgorithm():
  def __init__(self,population_size,num_of_generations,mutation_rate,max_shelf_space,items):
    self.population_size = population_size
    self.num_of_generations = num_of_generations
    self.mutation_rate = mutation_rate
    self.max_shelf_space = max_shelf_space
    self.items = items
    self.best_expected_profit = 0
    self.best_Individuals = []
    self.population = []
```

### 运行模拟方法

查看下面的代码，这个方法可能看起来很复杂，但一旦分解开来就变得简单易懂。它首先创建一个初始的个体对象种群。从这个种群中，我们将检查每个对象的 `_total_expected*profit*` 是否高于 `_best_expected*profit*` 属性。

初始种群创建后，我们将对其进行随机洗牌，并对每一组两个个体应用交叉函数。在这个阶段和后续种群中的洗牌确保我们尽可能多地利用组合。对于每个种群，我们将对种群列表中的每两个个体对象运行交叉方法。从这个方法中创建了四个子代，应用了突变方法，并最终将它们追加到一个按 `_total_expected*profit*` 排序的列表中。只有前两个子代能够进入下一个种群，并检查它们是否有比 `_best_expected*profit*` 更高的 `_total_expected*profit*`。确保前两个子代进入下一代是确保我们继续收敛到更好解决方案的关键。

```py
def run_simulation(self):
    #### Initial Population ####
    for i in range(self.population_size):
      self.population.append(Individual(merch = self.items,max_shelf_space = self.max_shelf_space))
      self.population[i].fitness()
      if self.population[i].total_expected_profit > self.best_expected_profit:
        self.best_expected_profit = self.population[i].total_expected_profit
        self.best_Individuals.append(self.population[i])
      else:
        pass

    #### Subsequent Populations ####
    for g in tqdm(range(self.num_of_generations)):
      ## Shuffle the list randomly
      random.shuffle(self.population)
      new_population = []

      #### Crossover between each pair
      for pair in range(0,len(self.population),2):
        parent_1 = self.population[pair]
        parent_2 = self.population[pair+1]
        child_1,child_2,child_3,child_4 = parent_1.crossover(partner = parent_2)
        child_1.mutation(rate = self.mutation_rate)
        child_2.mutation(rate = self.mutation_rate)
        child_3.mutation(rate = self.mutation_rate)
        child_4.mutation(rate = self.mutation_rate)
        all_children = [child_1,child_2,child_3,child_4]
        all_children.sort(key = lambda x: x.total_expected_profit,reverse = True)
        top_children = all_children[:2]
        if top_children[0].total_expected_profit > self.best_expected_profit:
          self.best_expected_profit = top_children[0].total_expected_profit
          self.best_Individuals.append(top_children[0])
        elif top_children[1].total_expected_profit > self.best_expected_profit:
          self.best_expected_profit = top_children[1].total_expected_profit
          self.best_Individuals.append(top_children[1])
        else:
          pass
        new_population.append(top_children[0])
        new_population.append(top_children[1])
      #### Assign population as the new population
      self.population = new_population
```

## 运行遗传算法

我们现在可以运行我们的遗传算法了！我们应该找到一个充分利用可用空间并最大化我们期望利润的解决方案。然而，我们如何知道我们的解决方案是一个 *好* 的解决方案呢？我想出的最佳解决方案是将我们的遗传算法与基线进行比较。为此，我们将创建另一个名为 *RandomAlgorithm* 的类，该类随机生成 *Individual* 类，并检查哪一个具有最佳的 `_total_expected*profit*`。以下是该代码的示例，供参考。

```py
class RandomAlgorithm():
  def __init__(self,iterations,max_shelf_space,items):
    self.iterations = iterations
    self.max_shelf_space = max_shelf_space
    self.items = items
    self.best_Individuals = []
    self.best_expected_profit = 0

  def run_simulation(self):
    #### Initial Population ####
    for i in tqdm(range(self.iterations)):
      trial = Individual(merch = self.items,max_shelf_space = self.max_shelf_space)
      trial.fitness()
      if trial.total_expected_profit > self.best_expected_profit:
        self.best_expected_profit = trial.total_expected_profit
        self.best_Individuals.append(trial)
      else:
        pass
```

### 试验运行 1 – 1,000 个实例

现在，让我们进行第一次试验运行。我们将运行我们的遗传算法 10 代，每个种群的大小为 100，这将产生 1,000 个总的 *个体* 类。此外，我们将指定我们的随机算法生成 1,000 个类。请注意，我们的 _max_shelf*space* 将是 100。查看以下结果！

![作者提供的图片](img/1adb870a4c7b4e68690c4f043e7bbaa5.png)

作者提供的图片

我们的遗传算法以 118.9 的最佳预期利润胜出，比 105.95 高！让我们看看这个差距是否会随着迭代次数的增加而增加。接下来，让我们尝试 10,000 个实例。

### 试验运行 2— 10,000 个实例

![作者提供的图片](img/3e975aa59528520f2b26d7d699b44d67.png)

作者提供的图片

再次，我们的遗传算法获胜！我很想看看如果我们使用 1,000 个种群和 10 代而不是 100 代和 100 代，这个结果会有什么变化。让我们看看会发生什么。

![作者提供的图片](img/ea31b43d3a9cdf475d545535ca37acc2.png)

作者提供的图片

我们预期的利润下降了。这会是常态吗？我对如何测试这一点有一些想法，但我们将会在未来的文章中探讨！现在，让我们继续关注测试遗传算法与随机方法的比较。最后，让我们看看在 100,000 次迭代后会发生什么。我们的遗传算法将有 1,000 个种群和 100 代。

### 试验运行 3–100,000 个实例

![作者提供的图片](img/ddbdaf4d73a830d71c11163e9df4b149.png)

作者提供的图片

虽然我们的遗传算法获胜，但预期利润似乎在 117 和 125 之间波动。幸运的是，我们的遗传算法对象保存了每个成为新“最佳个体”的实例。利用这些信息，我们可以可视化揭示新“最佳个体”的代数及其预期利润。这将帮助我们了解算法的收敛点。以下是我使用 Seaborn 绘制此图的代码。

```py
import seaborn as sns
import matplotlib.pyplot as plt

# Sample data
gens = [GA.best_Individuals[i].generation for i in range(len(GA.best_Individuals))]
profits = [GA.best_Individuals[i].total_expected_profit for i in range(len(GA.best_Individuals))]

# Plot using Seaborn
sns.lineplot(data=profits, label='Expected Profit')

# Adding labels and title
plt.xlabel('Generations')
plt.ylabel('Expected Profit')
plt.title('Expected Profit over Generations')
plt.legend()

# Display the plot
plt.show()
```

![作者提供的图片](img/fcedf7dc8762b36f21e0004c46662dfb.png)

作者提供的图片

从上面的趋势来看，最佳预期利润在前三代呈指数增长，之后则缓慢增长。请注意，这个实例运行了 100 代，这意味着我们有 70 代没有新的最佳实例。让我们测试我们的算法，并运行它 1,000 代，产生 1,000,000 个实例！

![作者提供的图片](img/749d9c1da485f9827abf258a78837ee4.png)

作者提供的图片

我们雄心勃勃的试验运行仍然没有显示出预期利润的明显增加。似乎上限在 125 左右！如果您一直在关注，祝您玩得开心，并尝试更多的迭代！

* * *

*如果您喜欢这个故事，请在这里[关注我](https://medium.com/@jaingle77)以获取更多关于数据科学、Python、机器学习、金融、A/B 测试等的故事！*

* * *

### 参考文献

1.  "自然选择。" *《大英百科全书》*，大英百科全书公司，2024 年 4 月 12 日，[www.britannica.com/science/natural-selection.](http://www.britannica.com/science/natural-selection.)

1.  Bates, Sarah A. "染色体。" *Genome.Gov*，2024 年 4 月 19 日，[www.genome.gov/genetics-glossary/Chromosome.](http://www.genome.gov/genetics-glossary/Chromosome.)
