# 使用 R 优化生产 - 第一部分

> 原文：[`towardsdatascience.com/optimize-production-with-r-part-i-25497d29e06e`](https://towardsdatascience.com/optimize-production-with-r-part-i-25497d29e06e)

### 使用 R 优化生产

去年，一位在一家小型家族钢铁和金属企业工作的朋友找到了我。他想知道是否可以创建一些东西来帮助他解决在切割钢梁时最小化浪费的问题。这似乎是线性规划的问题！

当我开始的时候，关于如何在 R 中使用线性规划的文章并不多，对于不太熟悉数学的人来说，这些文章并没有太大的帮助。在 2023 年初，ChatGPT 在线性规划方面也没有表现出色，所以我希望能找到一个指南。

这个系列是我尝试编写这样一个指南的尝试。希望它对某个人有所帮助。

**第一部分**的系列将介绍 R 中线性规划的概念，并附带一个基本示例。在**[第二部分](https://medium.com/p/4fa9521ac3a7#8ceb-e636a4247639)**中，我将教你如何创建一个更高级的模型。如果需求足够，我可能会扩展到**第三部分**，在那里我将详细介绍如何创建一个使用线性规划来优化工作的 Shiny 应用程序。

* * *

## 线性规划

线性规划涉及寻找线性函数的最优解。常见的例子包括背包问题（给定一组具有价值和重量的物品，找出要放入背包的物品，以便在最大化所选物品价值的同时不超过重量限制）和旅行商问题（给定一组城市及其之间的距离，找到访问每个城市一次并返回起点城市的最短路线）。

线性规划问题的主要组成部分是：

+   **目标函数**：你想要解决的问题，用数学方程式表示。例如，最大化背包中物品的价值。

+   **约束条件**：你的决策变量必须遵循的规则或限制。在上面的旅行商问题示例中：访问所有城市，但每个城市只能访问一次）。

+   **决策变量**：影响你如何实现最优解的变量。例如，如果你想要确定两种产品的最优生产量，给定不同的价格和可用材料，这两种产品将被建模为两个决策变量。

## 示例：背包问题

Dirk Schumacher 创建了一个名为 [OMPR](https://dirkschumacher.github.io/ompr/articles/modelling.html) 的优秀包，它使得开发混合整数规划模型（或简称为 MIP 模型）变得更加容易。使用 OMPR，你通过创建一个模型对象，然后向其中添加变量来构建一个模型。让我们通过查看背包问题来说明它是如何工作的，然后开始处理钢梁问题。

第一步是定义我们的问题（Medium 不太支持数学符号，所以用图像表示）：

![图 1：定义问题（作者自绘图像）](img/528f0baaa9dc806aa2f9ada8ef324741.png)

图 1：定义问题（作者自绘图像）

在这个前提下，我们可以定义我们的决策变量：

![图 2：决策变量（作者自绘图像）](img/32306ffa46f3117ddb4960062857552d.png)

图 2：决策变量（作者自绘图像）

以及目标函数：

![图 3：目标函数（作者自绘图像）](img/303c45379ecb0eb8171c22ffdf9fdacd.png)

图 3：目标函数（作者自绘图像）

我们还需要一个约束，即总重量不应超过背包的容量：

![图 4：约束（作者自绘图像）](img/20a3154d005e00754511fac15175803d.png)

图 4：约束（作者自绘图像）。

## 将问题转换为代码

```py
# Load libraries
library(ompr)
library(ompr.roi)
library(ROI.plugin.glpk)

# Define the problem data
values &lt;- c(10, 20, 30, 40) # values of the items
weights &lt;- c(1, 3, 4, 5) # weights of the items
capacity &lt;- 7 # weight capacity of the knapsack
n &lt;- length(values) # number of items

# Build the model
model &lt;- MIPModel() |&gt;
  add_variable(x[i], i = 1:n, type = "binary")  |&gt;  
  set_objective(sum_over(values[i] * x[i], i = 1:n), "max")  |&gt; 
  add_constraint(sum_over(weights[i] * x[i], i = 1:n) &lt;= capacity)

# Solve the model
result &lt;- solve_model(model, with_ROI(solver = "glpk"))

# Extract the solution
solution &lt;- get_solution(result, x[i])

# Display the results
print(solution)

  variable i value
1        x 1     1
2        x 2     0
3        x 3     0
4        x 4     1
```

得到的最优解是，给定值为 10、20、30 和 40，权重分别为 1、3、4 和 5，通过选择项目 1（价值 10）和 4（价值 40），总价值为 50。值得注意的是，项目 2（价值 20）和 3（价值 30）也提供了相同的价值，但权重更高。

## 第一步：添加变量

我们首先定义模型对象，然后继续传递：

`model <- MIPModel() |>`

`add_variable()` 函数用于向模型添加决策变量，并在同一函数中定义变量。

`add_variable(x[i], i = 1:n, type = "binary") |>`

在这个例子中，我们只有一个变量，我们用 x 表示它。在例子中，你将遇到使用 x 和 y（以及更多），例如在 [仓库位置问题](https://dirkschumacher.github.io/ompr/articles/problem-warehouse-location.html) 中使用的那些。

然而，我建议不要使用 x 和 y，以及 x[i, j] 来表示不同的索引。原因是，如果你的代码将更加易于阅读，并且如果变量名称和索引是可理解的，那么设置和解释模型的过程将更加容易。

**比较这两段代码：**

```py
ompr::add_variable(cutSteel[work, inventory],
            work = 1:numberOfWorkItems,
            inventory = 1:numberOfInventoryItems,
            type = "binary"
        )
```

```py
ompr::add_variable(x[i, j],
            i = 1:numberOfWorkItems,
            j = 1:numberOfInventoryItems,
            type = "binary"
        )
```

它们在功能上是相同的，表示一个决策变量，用于定义是否应该从梁上切割钢材。第一个更容易阅读。

一旦你掌握了 `add_variable()` 函数的语法，它就相当直观。首先你给它命名，然后定义索引集。

索引集（或集合）是变量定义的范围。这些索引有助于定义模型中使用的决策变量矩阵或向量（如果有两个索引，则为矩阵；如果只有一个索引，则为一维数组）。

对于背包问题的例子，我们可以重写代码以遵循为人类命名事物的原则：

```py
# Load libraries
library(ompr)
library(ompr.roi)
library(ROI.plugin.glpk)

# Define the problem data
values &lt;- c(10, 20, 30, 40) # values of the items
weights &lt;- c(1, 3, 4, 5) # weights of the items
capacity &lt;- 7 # weight capacity of the knapsack
numberOfItems &lt;- length(values) # number of items

# Build the model
model &lt;- MIPModel() |&gt;
  add_variable(
    itemsInSack[item],
    item = 1:numberOfItems,
    type = "binary"
  ) |&gt;
  set_objective(sum_over(values[item] * itemsInSack[item], item = 1:numberOfItems), "max") |&gt;
  add_constraint(sum_over(weights[item] * itemsInSack[item], item = 1:numberOfItems) &lt;= capacity)
```

因此，在`add_variable()`函数的第一行中，我们定义变量本身，命名为`itemsInSack`。然后，我们通过说`itemsInSack`有不同的`item`，定义为`1:numberOfItems`，在这个例子中就是 1:4，创建四个（每个项目一个）二元决策变量。接下来，我们定义类型，可以是连续的、整数的或二元的。如果你需要，你也可以使用`lb`和`ub`参数来定义变量的下界和上界。这些默认设置为-Inf 和+Inf。

## 第 2 步：添加目标函数

接下来是目标函数，它被写成数学表达式。`set_objective()`函数有两个主要参数：

+   我们想要优化的表达式

+   优化的方向（"max"表示最大化，"min"表示最小化）

`sum_over()`函数用于帮助创建对索引的求和。在我们的例子中，它将求出`values[item]`和`itemsInSack[item]`的乘积，对于指定范围内的每个项目（即 1:4）。这给出了袋中项目的价值。如果一个项目在袋中，其值将是该项目的价值乘以 1（1 表示项目在袋中），或者该项目的价值乘以 0（0 表示项目不在袋中）。

`"max"`参数让模型知道我们想要最大化目标函数的值。

## 第 3 步：添加约束

最后，我们定义约束，即模型需要在其内操作的边界。这是通过使用`add_constraint()`函数来完成的，它看起来非常类似于目标函数。

我们对每个项目的权重进行求和（因为权重限制是我们所受约束），遵循与目标函数相同的原理。袋中所有项目的总和中必须等于或小于容量（`<= capacity`）。

一旦你定义了模型，你可以通过打印它来检查它：

```py
Mixed integer linear optimization problem
Variables:
  Continuous: 0 
  Integer: 0 
  Binary: 4 
Model sense: maximize 
Constraints: 1 
```

我们有一个包含 4 个二元变量的模型，1 个约束，并且模型设置为最大化目标函数。

## 第 4 步：解决模型

解决这个模型相当简单，而且不花很长时间。然而，如果你有一个更复杂的模型或更大的数据集，这可能需要一段时间。为了解决它并保存解决方案，我们使用以下代码：

`result <- solve_model(model, with_ROI(solver = "glpk"))`

有不同的求解器可用，在这个例子中我们使用一个免费可用的求解器（"glpk"）。也有商业可用的求解器，可以提高你计算的速度。

## 第 5 步：获取结果

我们还希望得到结果，这样我们就可以看到哪些项目要放入我们的袋中！

我们通过使用`get_solution()`函数来完成这个操作：

`solution <- get_solution(result, itemsInSack[item])`

```py
variable item value
1 itemsInSack     1     1
2 itemsInSack     2     0
3 itemsInSack     3     0
4 itemsInSack     4     1
```

这可能有点难以阅读，所以我们可以通过过滤不在袋中的项目，并添加实际的项目价值来使它更容易阅读：

```py
solution  |&gt; 
  dplyr::filter(value &gt; 0)  |&gt; 
  dplyr::select(-value)  |&gt; 
  dplyr::mutate(
    value = values[item]
  )

     variable item value
1 itemsInSack    1    10
2 itemsInSack    4    40 
```

这是本系列的的第一篇文章；接下来我们将学习如何应用到目前为止所学的内容，并创建一个更高级的模型。如果你有任何问题，请随时在评论区提出。
