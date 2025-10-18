# 线性规划简介——第二部分

> 原文：[`towardsdatascience.com/introduction-to-linear-programming-part-ii-4fa9521ac3a7`](https://towardsdatascience.com/introduction-to-linear-programming-part-ii-4fa9521ac3a7)

去年，我遇到了一个在一家小型家族钢铁和金属企业工作的朋友。他想知道是否可以创建一些东西来帮助他解决切割钢梁时最小化浪费的问题。听起来像是一个线性规划的问题！

当我开始的时候，关于如何使用 R 进行线性规划的基础文章并不多，对于数学基础不扎实的人来说并不容易理解。在 2023 年初，ChatGPT 在 R 的线性规划方面也没有表现出色，所以我希望能找到一个指南。

这个系列是我尝试编写这样一个指南的尝试。希望它对某人有所帮助。

这是本系列的**[第一部分](https://medium.com/towards-data-science/optimize-production-with-r-part-i-25497d29e06e)**，如果你正在寻找 R 的线性规划简介，请查看**第一部分**。

* * *

## 但我不懂数学..!?

如果你阅读了线性规划或线性优化的理论，你将得到很多数学公式。如果你没有数学背景（我没有），这可能会让人望而却步。对我来说，主要是因为我从未上过足够的数学课来理解很多符号。最初，这使得理解围绕线性规划的教程比应该要难。然而，你不需要理解理论背后的数学就能应用这篇文章中的代码原则。

![代码的一部分（作者自己的图片）](img/4522f956fb467425e24a03bf26c353de.png)

代码的一部分（作者自己的图片）

## 定义问题

在本文的其余部分，我将为每个部分提供两个子部分；一个部分尝试解释数学表达式及其与代码的关系。另一个部分将仅关注代码。

希望这能有所帮助——如果你只想看代码，可以跳过数学部分。

在这种情况下，我的朋友负责生产计划，并注意到切割后经常会有很多浪费。手动规划生产很耗时，我们一起提出了以下问题定义：

+   生产计划中的每个工作项必须恰好切割一次（以避免需要焊接较小的切割）

+   需要切割的长度总和不得超过库存中的长度

+   选定的梁必须与工作单上的尺寸相匹配

+   选定的梁必须与工作单上的表面处理相匹配

为了文章的目的，我将简化一些数据结构，并在文章末尾提供模拟代码，以便你可以创建模型。工作项保存在一个名为`workTable`的数据框中，同样，库存保存在一个名为`inventoryTable`的数据框中。

定义了一些额外的辅助变量以使代码更清晰，例如 `numberOfWorkItems` 和 `numberOfInventoryItems`。另一个有用的变量称为 Big M 数。这是一种将逻辑条件引入 MILP 模型的技术。选择 Big M 的代码如下：

`bigMNumber <- sum(workTable$Length)`

一旦我们进入代码，Big M 的作用将更加清晰，但我们在该模型中使用它来“激活”钢梁，以便模型知道何时取用新的库存项。

## 参数（数学）

模型的参数如下（再次，由于 Medium 在格式化数学表达式方面不是很擅长，所以这里是一个图像）：

![模型参数（作者自己的图像）](img/f68215272b01242c736d9162fc6fc46b.png)

模型参数（作者自己的图像）

## 决策变量（数学）

![模型决策变量（作者自己的图像）](img/72725ce9ea9c731c44bcba180a304c62.png)

模型决策变量（作者自己的图像）

## 约束条件（数学）

约束条件可以表示如下：

![模型约束（作者自己的图像）](img/5f3a3ee6bd0f0540cb10272394f23f3d.png)

模型约束（作者自己的图像）

## 参数（代码）

在上面，我们用数学定义了问题公式。现在，让我们用代码来实现。下面是数据的一个简化版本，包括模拟的工作和库存。

```py
# Create mock data
inventoryTable <- data.frame(
    ID =  sapply(1:10, function(x) paste(sample(0:9, 5, replace = TRUE), collapse = "")),
    Dimension = c(rep("HUP 120x120x5", 5), rep("HUP 150x150x5", 5)),
    Length = c(1000, 2000, 3000, 4000, 5000, 1000, 2000, 3000, 4000, 5000),
    Surface = c(rep("Black", 5), rep("Primed", 5))
)

workTable <- data.frame(
    JobName = c("Job 1", "Job 2", "Job 3", "Job 4", "Job 5"),
    Dimension = c("HUP 120x120x5", "HUP 120x120x5", "HUP 150x150x5", "HUP 150x150x5", "HUP 150x150x5"),
    Surface = c("Black", "Black", "Primed", "Primed", "Primed"),
    Length = c(500, 1000, 1500, 750, 2000)
)
```

上面的代码创建了一个包含不同长度 10 根梁的库存表，而工作表包含五个我们需要计划的工作。

```py
# Define model parameters
numberOfWorkItems <- nrow(workTable)
numberOfInventoryItems <- nrow(inventoryTable)
bigMNumber <- sum(as.numeric(workTable$Length)) * 1.1
```

```py
Decision variables (code)
```

接下来，我们开始定义模型，包括决策变量、约束条件和目标函数。整个模型的代码将在文章末尾提供，以下是代码的逐步展示：

```py
library(ompr)
# Define the model 

MIPModel() |>
    # Add binary decision variable modeling which work item 
    # is cut from which inventory item
    add_variable(cutSteel[work, inventory],
        work = 1:numberOfWorkItems,
        inventory = 1:numberOfInventoryItems,
        type = "binary"
    ) |>
    # Add binary decision variable: Take new item from inventory?
    add_variable(takeItem[inventory],
        inventory = 1:numberOfInventoryItems,
        type = "binary"
    ) |>
    # Add binary variable: 
    # Does the type of work item and inventory item match?
    add_variable(typeMatch[work, inventory],
        work = 1:numberOfWorkItems,
        inventory = 1:numberOfInventoryItems,
        type = "binary"
    ) |>
    # Add binary variable: 
    # Does the surface of work item and inventory item match?
    add_variable(surfaceMatch[work, inventory],
        work = 1:numberOfWorkItems,
        inventory = 1:numberOfInventoryItems,
        type = "binary"
    )
```

我们的第一个决策变量模拟了哪个工作项是从哪个库存项切割出来的。*work* 索引代表要切割的工作项，而 *inventory* 代表可切割的梁。决策变量是二进制的，这意味着如果工作项 1 是从库存项 1 切割出来的，则 *cutSteel[1,1] = 1*。这个变量使我们能够跟踪哪个工作项分配给了哪个库存项，这在以后将是至关重要的。

第二个变量用于跟踪是否需要从库存中取另一根梁。它是一维的，索引仅为 *inventory*。

第三个和第四个决策变量用于检查所选工作项的尺寸和表面处理是否与所选库存项相匹配。

## 约束条件（代码）

总共有六个约束条件：

```py
# Constraint 1: Each item in workTable must be cut exactly once
    add_constraint(
        sum_over(cutSteel[work, inventory],
            inventory = 1:numberOfInventoryItems
        ) == 1,
        work = 1:numberOfWorkItems
    ) |>
    # Constraint 2: The sum of each item used to cut from needs to be equal to or smaller than the work item #nolint
    add_constraint(
        sum_over(cutSteel[work, inventory] * workTable$Length[work],
            work = 1:numberOfWorkItems
        ) <= inventoryTable$Length[inventory],
        inventory = 1:numberOfInventoryItems
    ) |>
    # Constraint 3: bigMNumber constraint to activate takeItem whenever a length is cut #nolint
    add_constraint(
        sum_over(cutSteel[work, inventory],
            work = 1:numberOfWorkItems
        ) <= bigMNumber * takeItem[inventory],
        inventory = 1:numberOfInventoryItems
    ) |>
    # Constraint 4: typeMatch can only be 1 if types match
    add_constraint(
        typeMatch[work, inventory] == (workTable$Dimension[work] == inventoryTable$Dimension[inventory]), # nolint
        work = 1:numberOfWorkItems, inventory = 1:numberOfInventoryItems
    ) |>
    # Constraint 5: surfaceMatch can only be 1 if surfaces match
    add_constraint(
        surfaceMatch[work, inventory] == (workTable$Surface[work] == inventoryTable$Surface[inventory]), # nolint
        work = 1:numberOfWorkItems, inventory = 1:numberOfInventoryItems
    ) |>
    # Constraint 6: cutSteel can only be 1 if typeMatch and surfaceMatch are 1 #nolint
    add_constraint(
        cutSteel[work, inventory] <= typeMatch[work, inventory],
        work = 1:numberOfWorkItems, inventory = 1:numberOfInventoryItems
    ) |>
    add_constraint(
        cutSteel[work, inventory] <= surfaceMatch[work, inventory],
        work = 1:numberOfWorkItems, inventory = 1:numberOfInventoryItems
    )
```

第一个约束条件表示每个项目必须从单个部件切割出来。即，如果我们有一个 4000mm 梁的订单，这需要来自库存中的单个梁（这是客户的要求，因为他们不想切割后再焊接在一起）。

**重要提示：**注意索引*inventory*和*work*定义的位置差异。在决策变量中，我们在同一个括号内定义了它们，但我们在`sum_over()`函数内部定义了*inventory*，而*work*是在外部定义的。为什么？这很重要，因为*inventory*被用作求和索引，也就是说，对库存中的所有项目进行求和。然而，*work*用于指定约束的适用性，这意味着约束必须对所有工作中的项目都成立。如果你搞错了定义的位置，你将花费时间调试，甚至可能拔掉头发（据我所知……）。

第二个约束相当明显，用于确保库存中选定的项目足够长（因此有`<= inventoryTable$Length[inventory]`）。请注意，由于这个约束适用于库存中的所有项目，因此索引是在`sum_over()`函数外部定义的。

我们的第三个约束涉及到文章开头提到的“大 M”。这个约束确保如果库存中某个特定项目被使用，该项目就会被‘取走’或‘激活’。大 M 数字的作用是拥有一个可以有效地打开或关闭条件的常数。这是一种将逻辑条件引入 MILP 模型的技术。其工作原理是，只要`takeItem[inventory]`为 0，右侧就是 0，因此该项目的`cutSteel`总和必须为 0（即，它没有被激活）。当`takeItem[inventory]`为 1 时，右侧变为`bigNumber`，这个数字足够大，以至于该项目的`cutSteel`总和实际上是无界的。这允许约束作为一个逻辑的开关。

第四、第五和第六个约束具有相同的目的——确保工作队列中项目与库存中选定的梁的尺寸和表面处理之间匹配。表面上，第六个约束可能看起来是不必要的，但事实上它作为一个逻辑 AND 条件。

## 目标函数（数学）

![通过数学表达式表示的问题公式化（作者自己的图像）](img/ca6002b52b71dbd7698f588c0c6941ef.png)

通过数学表达式表示的问题公式化（作者自己的图像）

问题公式化有两个部分，所以让我们逐一进行：

![问题公式化的第一部分（作者自己的图像）](img/f697a6cd5a8f255259eac3ec3ea27583.png)

问题公式化的第一部分（作者自己的图像）

简而言之，这意味着计算所有使用库存项目的总长度。我们将一步一步地进行，但让我们从一个例子开始。

假设我们有三根需要切割的梁，长度分别为 1000mm、1500mm 和 2000mm（这是我们生产计划，或称 *W)*。我们有长度为 3000mm、4000mm 和 2000mm 的梁（这是我们库存，或称 *I)*。这个相当简单的例子（不考虑尺寸、表面处理或实际切割的大小）很容易解决，我们可以看到最优解将是使用 3000mm 的梁来切割 1000mm 和 2000mm 的梁，1500mm 的订单可以通过 2000mm 的梁来完成。

我们首先翻译一些可能不熟悉的符号：

+   那个看起来奇怪的大的 E，代表“求和”。

+   在求和符号下方有三个符号，*i,* ∈ 和 *I.* ∈ 表示集合成员关系，可以解释为“是...的元素”。小 *i* 代表一个项目（一根梁），而 *I* 代表库存项目的集合。

+   *takeItem* 是一个二元决策变量，如果一个项目 (*i)* 被从库存中取出用于切割工作项目，则它等于 1，否则为 0。

+   小写 *l* 代表长度，下标小写 *i* 代表项目 *i* 的长度。在上面的例子中，这将是取自库存中的一根梁的长度，例如 2000mm。

总的来说，这个公式部分可以解释为：

计算所有使用的库存项目的总长度。在我们上面的例子中，如果库存梁表示为 A（3000mm）、B（4000mm）和 C（2000mm），我们将使用 A 和 C，这意味着求和的结果将是 6000mm（4000 x 1 + 2000 x1）。

![问题公式的第二部分（作者自己的图像）](img/5d620e48ed5af2fcdb4c3193e65fed86.png)

问题公式的第二部分（作者自己的图像）

问题公式的第二部分与第一部分类似。它计算所有实际切割的梁的总长度。二元决策变量 *cutSteel* 决定是否将项目的长度包含在内。

将两部分内容合并，首先计算从库存中使用的梁的总长度，然后减去切割的钢长度。这样我们就剩下了一些材料，我们希望最小化这部分数量。

## 目标函数（代码）

```py
# Set objective function to minimize scrap / waste
    set_objective(
        sum_over(
            takeItem[inventory] * inventoryTable$Length[inventory],
            inventory = 1:numberOfInventoryItems
        )
        - sum_over(cutSteel[work, inventory] * workTable$Length[work],
                work = 1:numberOfWorkItems,
                inventory = 1:numberOfInventoryItems
            ),
        sense = "min"
    )
```

如果你阅读目标函数的数学部分，代码将很熟悉。如果不熟悉，上面的代码有两个求和：

首先，它总结了从库存中使用的梁的总长度。对于库存中每个 `takeInventory` 等于 1（即该项目被使用）的项目，我们将其长度与之相乘。所以如果取一根 3000mm 长的梁，我们得到 `1 * 3000 = 3000`。索引 `1:numberOfInventoryItems` 表示这应该对 `inventoryTable` 中的所有项目都这样做。对于未被取出的项目，再次使用 3000mm 的梁，公式将是 `0 * 3000 = 0`。

第二部分做的是同样的事情，但这次是为了决策变量`cutSteel`。这个变量表示生产计划中的哪个梁是从哪个库存项目中切割出来的。由于它也是二进制的，如果生产计划中的梁 1 是从库存中的梁 4 切割出来的（`cutSteel[1,4]`），那么如果生产中的梁 1 是 4000mm，公式将是`1 * 4000 = 4000`。请注意，虽然我们定义了`work`和`inventory`索引，但我们感兴趣的是生产计划中项目的长度。

我们然后从第一个中减去第二个，剩下的就是所选梁的剩余材料。参数`sense = "min"`表示优化的方向。换句话说，我们希望最小化剩余材料量。

给定两个都满足约束条件的配置：

**选项 1**：从 1000mm（A）、2000mm（B）和 4000mm（C）的库存梁中切割出 1000mm（1）、20000mm（2）、3000mm（3）、5000mm（4）和 6000mm（5）的梁。我们从 1 号切割 A，从 2 号切割 B，从 5 号切割 C。这给我们所选项目的总长度（目标函数的第一部分）：`1000 + 2000 + 6000 = 9000`。切割材料总量的总和（目标函数的第二部分）是`1000+2000+4000 = 7000`。两者的总和将是`9000 - 7000 = 2000`。

**选项 2**：从 1000mm（A）、2000mm（B）和 4000mm（C）的库存梁中切割出 1000mm（1）、20000mm（2）、3000mm（3）、5000mm（4）和 6000mm（5）的梁。我们从 1 号切割 A，从 2 号切割 B，从 4 号切割 C。这给我们所选项目的总长度（目标函数的第一部分）：`1000 + 2000 + 5000 = 8000`。切割材料总量的总和（目标函数的第二部分）是`1000+2000+4000 = 7000`。两者的总和将是`9000 - 7000 = 1000`。

由于我们希望最小化剩余材料，我们的优化引擎会选择选项 2 作为最佳选择。

## 求解模型（仅代码）

一旦我们有了模型，我们就可以将其传递给求解器。如第一部分所述，有各种商业求解器可用，但为此我们仍将使用免费可用的“glpk”求解器。给定一个名为`model`的模型，以下代码将给我们结果和解决方案：

```py
# Solve the model 
result <- solve_model(model, with_ROI(solver = "glpk"))

# Get the solution 
solution <- get_solution(result, cutSteel[work, inventory]) 
```

`get_solution()`函数的结果数据框可能有点难以阅读，因为它可能相当大。我们将`cutSteel`变量定义为矩阵，因此`workTable`矩阵（5 行）和`inventoryTable`矩阵（10 行）的结果数据框将是 50 行。对于`workTable`中的每个项目，引擎都会检查它是否应该从库存中的 10 个项目中的任何一个切割出来。由于我们感兴趣的是哪些项目是从哪些库存项目中切割出来的，我们可以通过添加以下代码来过滤出未使用的项目：

```py
# Solve the model
result <- solve_model(model, with_ROI(solver = "glpk"))

# Get the solution
solution <- get_solution(result, cutSteel[work, inventory])  |> 
    filter(value > 0) 
```

这将给我们以下 5 行数据框：

```py
variable work inventory value
1 cutSteel    1         2     1
2 cutSteel    2         2     1
3 cutSteel    3        10     1
4 cutSteel    4        10     1
5 cutSteel    5        10     1
```

对于人类来说，这仍然有点难以阅读，我们稍后会清理它。然而，它可以按以下方式阅读：

+   工作项 1 和 2 是从库存项目 2 中切割出来的。

+   工作项 3、4 和 5 是从库存项目 10 中裁剪的。

为了创建一个看起来更美观的生产计划，并添加一些有用的信息，我们可以做以下操作：

```py
# Get the solution
solution <- get_solution(result, cutSteel[work, inventory])  |> 
    filter(value > 0)  |> 
    mutate(cutLength = workTable$Length[work])
```

首先，我们向解决方案中添加一个名为 `cutLength` 的变量，以便我们知道裁剪了多少。

接下来，我们使用 `dplyr` 函数 `mutate()` 和 `select()` 将 `workTable` 和 `inventoryTable` 中的部分信息添加回来：

```py
productionPlan <- solution |>
    select(-c(variable, value)) |>
    arrange(work) |>
    mutate(
        JobName = workTable$JobName[work],
        Dimension = workTable$Dimension[work],
        Surface = workTable$Surface[work],
        Length = workTable$Length[work],
        InventoryID = inventoryTable$ID[inventory],
        `Start length` = inventoryTable$Length[inventory],
        `Cut length` = cutLength,
        `Leftover` = inventoryTable$Length[inventory] - cutLength,
    ) |>
    select(-c(work, inventory, cutLength))
```

这给我们以下结果：

```py
JobName     Dimension Surface Length InventoryID Start length Cut length Leftover
1   Job 1 HUP 120x120x5   Black    500       84508         2000        500     1500
2   Job 2 HUP 120x120x5   Black   1000       84508         2000       1000     1000
3   Job 3 HUP 150x150x5  Primed   1500       48222         5000       1500     3500
4   Job 4 HUP 150x150x5  Primed    750       48222         5000        750     4250
5   Job 5 HUP 150x150x5  Primed   2000       48222         5000       2000     3000
```

现在我们可以检查哪些工作需要从哪些物品中裁剪（请注意，inventoryID 是随机生成的，因此如果您使用提供的代码生成，ID 将会有所不同，但选定的材料是相同的）。您想提供哪些其他信息取决于您，在这种情况下，我给出了一些例子。例如，生产计划提供了有关开始时有多少长度可用、裁剪了多少以及裁剪后剩下多少的信息。请注意，对于被裁剪多次的梁，剩余量会随着每次裁剪而变化。

当添加此类信息时，您使用的是在模型中提供的相同矩阵。这使得我们可以使用 `[work]` 和 `[inventory]` 索引分别获取每个工作的名称。

## 摘要

该系列的第二部分旨在通过一个真实生活中的例子，更详细地介绍线性规划。我提到了所使用的数学，但正如我最初所说的，您并不真的需要理解或能够阅读这些数学来编写解决方案。

话虽如此，如果您打算花时间做线性规划，我建议您复习一下，至少要学习如何阅读公式，因为很多理论和文档都会引用它。

本文使用的代码是作为项目的一部分编写的（对文章进行了一些调整），但用于 Shiny 应用程序。然而，该应用程序要复杂得多，因为它还处理现实生活中的问题，例如规划工作、预订材料、将计划中的材料释放回库存、放置等。如果有足够的兴趣，我可能会写一篇关于经验的文章，但我们会看看。

希望这已经是一个有趣的第二部分。如果您有任何问题或评论，请随时联系。

如承诺的那样，整个代码可以在我的 [GitHub](https://github.com/rlohne/linear_programming_medium/tree/main) 上找到。
