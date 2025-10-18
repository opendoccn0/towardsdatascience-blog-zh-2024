# 停止过度使用 Scikit-Learn，尝试 OR-Tools 代替

> 原文：[`towardsdatascience.com/stop-overusing-scikit-learn-and-try-or-tools-instead-796d18fc6d85`](https://towardsdatascience.com/stop-overusing-scikit-learn-and-try-or-tools-instead-796d18fc6d85)

![由 Emilio Garcia 在 Unsplash 上的图片](img/f7a28e408933abf02aea963f5cd96857.png)

图片由[Emilio Garcia](https://unsplash.com/@piensaenpixel)在[Unsplash](https://unsplash.com/photos/man-playing-soccer-game-on-field-AWdCgDDedH0)提供

你想知道我对 2024 年数据科学现状的看法吗？

*数据科学家对机器学习过于着迷*。

对于一个拿着锤子的人来说，每个问题看起来都像是一枚钉子；对于现代数据科学家来说，每个问题显然都像是一个机器学习问题。我们擅长将问题翻译成分析和机器学习的语言，有时会忘记还有其他数据科学方法。这真是太遗憾了。

在这篇文章中，我将介绍数据科学的一个分支——数学优化（特别是**约束编程**）——并展示它如何为你的数据科学家职业生涯增加价值。

**如果你没有强大的数学背景**，请不要因为这个名字而感到气馁。我在大学也没有学过数学，但我发现，得益于谷歌的开源 Python 库`OR-Tools`，数学优化技术入门非常容易，我将在这篇文章中介绍这个适合初学者的工具。

如果你想扩展你的数据科学工具箱并学习这个高需求技能，请坐下来，系好安全带。

## 数据科学家优化 101

优化是一套用于“从大量可能的解决方案中找到最佳解决方案”的技术（来源：[Google Developers](https://developers.google.com/optimization/introduction)）。

有时候，这意味着找到问题的**最优**解决方案；在其他时候，它只是意味着找到所有**可行**的解决方案。你会在很多情况下遇到这类问题，例如：

1.  想象一下，你正在你当地的亚马逊仓库的数据科学团队工作。有 100 个包裹需要交付，3 名送货司机，所有交付必须在 2 小时内完成。这是一个**优化问题**的例子，你需要为每位司机找到最优的调度/路线。

1.  或者想象一下，你是一名教师，正在为你的 10 名学生计划一个小组活动。你需要将学生分成 3 组，但有一些令人烦恼的限制****，这意味着你不能随意分组：（1）Timmy 不能和 Jimmy 在同一组，（2）Billy _ 必须 _ 和 Willy 在同一组，以及（3）每组至少要有一名 Mickey、Dickie、Ricky 或 Vicky。这是一个**约束编程**问题的例子，你需要找到一个满足所有这些约束的可行分组。

这些问题是**优化问题**的例子，因为存在数百/数千/数百万种可能的解决方案，但我们需要缩小到可行/最优的解决方案。

![优化问题就像在干草堆里找针——图片由 Leshaesvan 在 Unsplash 上提供](img/18bc28263ba084543090f9c04e4f5a94.png)

优化问题就像在干草堆里找针——图片由[Leshaesvan](https://unsplash.com/@leshaesvan)在[Unsplash](https://unsplash.com/photos/man-in-white-shirt-standing-on-brown-grass-field-under-white-clouds-and-blue-sky-during-bRK7jESjg74)提供

## 将学生分配到小组

为了解释这是如何工作的，我将通过我上面描述的约束编程示例——将 10 名学生分配到 3 个小组——来逐一说明，但不会使用那些荒谬的名字。作为提醒，(非荒谬的)条件是：

+   学生 1 和学生 2 不能在同一个小组

+   学生 3 必须和学生 8 在同一个小组

+   每个小组必须至少包含以下学生之一：7、8、9、10

还有一些常识性的约束条件：

+   每个小组必须至少有 3 个人

+   每个学生必须被添加到恰好 1 个小组（不多也不少）

一起，这些构成了相当复杂的约束条件，用心理数学很难解决。幸运的是，我们可以使用**约束编程**来帮助我们找到可能的解决方案。为了实现它，我们将使用由 Google 发布的开源库`OR-Tools`。

## 设置

首先，让我们使用`pip`安装 OR-Tools Python 库：

```py
pip install ortools
```

接下来导入约束编程（cp）模块并初始化一个 CP 模型：

```py
from ortools.sat.python import cp_model
model = cp_model.CpModel()
```

## 添加决策变量和约束条件

为了解决我们的约束编程/分配问题，我们需要将约束条件写成一系列线性方程。

这可能听起来很复杂，但线性方程只是一个具有以下格式的方程：

> ax + b = c

你可能在学校遇到过线性方程，例如通过以下问题：

> 给定：x + 3y = 10，2y + w = 5，w = 3，求 x 的值

在我们的情况下，我们可以将每个条件写成一系列线性方程。我警告你：一开始，这可能会感觉有点像精神体操。但我保证，很快就会明白的！

让我们逐一来看它们。

### 约束 1：每个学生必须被添加到一个小组

将这个约束条件写成线性方程实际上会相当简单。例如，对于学生 1，我们可以将方程写成：

> x + y + z = 1

其中：

+   `x`是一个布尔变量，如果学生 1 被分配到第 1 组，则等于 1，否则如果学生 1 没有被分配到第 1 组，则等于 0

+   `y`是一个布尔变量，如果学生 1 被分配到第 2 组，则等于 1，否则为 0

+   `z`是一个布尔变量，如果学生 1 被分配到第 3 组，则等于 1，否则为 0

在约束编程中，线性方程中的这些变量被称为**决策变量**。为了帮助我们跟踪它们，我们将给它们更具有信息量的名字（而不是"x"、"y"和"z"）：

+   "x"将被写成"student1_group1"

+   "`y`"将被写作"`student1_group2`"

+   "`z`"将被写作"`student1_group3`"

这将给出学生 1 这个约束条件的线性方程：

> student1_group1 + student1_group2 + student1_group3 = 1

如您所见，这意味着如果学生 1 被分配到 1 组（即如果 _student1*group1 = 1*），其他两个决策变量必须等于 0，反之亦然。

要在`OR-Tools`中实现这个线性方程，我们需要（1）定义决策变量，并将约束添加到模型中：

```py
# Initialise the variables and "add" them to the model
student1_group1 = model.NewBoolVar("student1_group1")
student1_group2 = model.NewBoolVar("student1_group2")
student1_group3 = model.NewBoolVar("student1_group3")

# Add the linear equation (i.e. the constraint) to the model
model.Add(student1_group1 + student1_group2 + student1_group3 == 1)
```

`OR-Tool`的好处是它允许你使用`model.Add(linear_equation_goes_here)`以直接的方式编写线性方程。

接下来，我们将为每个学生重复这个过程，总共得到 30 个决策变量和 10 个线性方程：

```py
# Define the remaining decision variables
student2_group1 = model.NewBoolVar("student2_group1")
student2_group2 = model.NewBoolVar("student2_group2")
student2_group3 = model.NewBoolVar("student2_group3")
student3_group1 = model.NewBoolVar("student3_group1")
student3_group2 = model.NewBoolVar("student3_group2")
student3_group3 = model.NewBoolVar("student3_group3")
student4_group1 = model.NewBoolVar("student4_group1")
student4_group2 = model.NewBoolVar("student4_group2")
student4_group3 = model.NewBoolVar("student4_group3")
student5_group1 = model.NewBoolVar("student5_group1")
student5_group2 = model.NewBoolVar("student5_group2")
student5_group3 = model.NewBoolVar("student5_group3")
student6_group1 = model.NewBoolVar("student6_group1")
student6_group2 = model.NewBoolVar("student6_group2")
student6_group3 = model.NewBoolVar("student6_group3")
student7_group1 = model.NewBoolVar("student7_group1")
student7_group2 = model.NewBoolVar("student7_group2")
student7_group3 = model.NewBoolVar("student7_group3")
student8_group1 = model.NewBoolVar("student8_group1")
student8_group2 = model.NewBoolVar("student8_group2")
student8_group3 = model.NewBoolVar("student8_group3")
student9_group1 = model.NewBoolVar("student9_group1")
student9_group2 = model.NewBoolVar("student9_group2")
student9_group3 = model.NewBoolVar("student9_group3")
student10_group1 = model.NewBoolVar("student10_group1")
student10_group2 = model.NewBoolVar("student10_group2")
student10_group3 = model.NewBoolVar("student10_group3")

# Add the remaining constraints
model.Add(student2_group1 + student2_group2 + student2_group3 == 1)
model.Add(student3_group1 + student3_group2 + student3_group3 == 1)
model.Add(student4_group1 + student4_group2 + student4_group3 == 1)
model.Add(student5_group1 + student5_group2 + student5_group3 == 1)
model.Add(student6_group1 + student6_group2 + student6_group3 == 1)
model.Add(student7_group1 + student7_group2 + student7_group3 == 1)
model.Add(student8_group1 + student8_group2 + student8_group3 == 1)
model.Add(student9_group1 + student9_group2 + student9_group3 == 1)
model.Add(student10_group1 + student10_group2 + student10_group3 == 1)
```

（还有更有效的方式来编写这个，但在这里我不会介绍那些，因为那样会使代码对初学者来说更难以理解）。

### 约束 2：每个组至少需要有 3 个人

要将这个约束条件表示为线性方程，我们需要收集每个组相关的 10 个决策变量，并确保它们的总和至少为 3。

例如，对于 1 组，我们需要确保与 1 组相关的 10 个布尔决策变量（`student1_group1`、`student2_group1`、……、`student10_group1`）的总和至少为 3，即：

```py
student1_group1 + student2_group1 + student3_group1 + student4_group1 + student5_group1 + student6_group1 + student7_group1 + student8_group1 + student9_group1 + student10_group1 >= 3
```

使用与之前相同的语法，我们可以将这个约束写成一系列 3 个线性方程（每个组一个）：

```py
# Each group must have a minimum of 3 in it
model.Add(student1_group1 + student2_group1 + student3_group1 + student4_group1 + student5_group1 + student6_group1 + student7_group1 + student8_group1 + student9_group1 + student10_group1 >= 3)
model.Add(student1_group2 + student2_group2 + student3_group2 + student4_group2 + student5_group2 + student6_group2 + student7_group2 + student8_group2 + student9_group2 + student10_group2 >= 3)
model.Add(student1_group3 + student2_group3 + student3_group3 + student4_group3 + student5_group3 + student6_group3 + student7_group3 + student8_group3 + student9_group3 + student10_group3 >= 3)
```

### 约束 3：学生 1 和学生 2 不能在同一个组

这个例子稍微简单一些：我们只需要确保`student1_group1`和`student2_group1`不能同时都等于 1 - 如果其中任何一个等于 1，另一个必须等于 0 - 以此类推，对于 2 组和 3 组也是如此：

```py
# Students 1 and 2 cannot be in the same group
model.Add(student1_group1 + student2_group1 <= 1)
model.Add(student1_group2 + student2_group2 <= 1)
model.Add(student1_group3 + student2_group3 <= 1)
```

### 约束 4：每个组至少需要包含以下学生之一：7、8、9、10

要编写满足这个约束条件的线性方程，我们首先需要定义更多的决策变量：

```py
# Define three new decision variables
x1 = model.NewBoolVar('x1')  # 1 if student3_group1 + student8_group1 == 2, else 0
x2 = model.NewBoolVar('x2')  # 1 if student3_group2 + student8_group2 == 2, else 0
x3 = model.NewBoolVar('x3')  # 1 if student3_group3 + student8_group3 == 2, else 0
```

…然后添加约束：

```py
# Students 3 and 8 must be in the same group
model.Add(student3_group1 + student8_group1 == 2).OnlyEnforceIf(x1)
model.Add(student3_group2 + student8_group2 == 2).OnlyEnforceIf(x2)
model.Add(student3_group3 + student8_group3 == 2).OnlyEnforceIf(x3)

# Only one of x1, x2, x3 can be true (exclusive or)
model.Add(x1 + x2 + x3 == 1)
```

注意我们使用`.OnlyEnforceIf()`方法来指定只有在相应的决策变量等于 1 时才应用这些条件。

## 解决

您会松一口气，因为困难的部分已经过去了！

现在我们已经定义了决策变量，并将约束条件转换成一系列线性方程，我们可以指示`OR-Tools`解决问题…

```py
solver = cp_model.CpSolver()
status = solver.Solve(model)
```

…并展示其中一个解决方案：

```py
# Show the first solution
if status == cp_model.OPTIMAL or status == cp_model.FEASIBLE:

    # Show which group each student has been allocated to
    print("nnSummary:n")
    print(f"Student 1: ", show_group(student1_group1, student1_group2, student1_group3))
    print(f"Student 2: ", show_group(student2_group1, student2_group2, student2_group3))
    print(f"Student 3: ", show_group(student3_group1, student3_group2, student3_group3))
    print(f"Student 4: ", show_group(student4_group1, student4_group2, student4_group3))
    print(f"Student 5: ", show_group(student5_group1, student5_group2, student5_group3))
    print(f"Student 6: ", show_group(student6_group1, student6_group2, student6_group3))
    print(f"Student 7: ", show_group(student7_group1, student7_group2, student7_group3))
    print(f"Student 8: ", show_group(student8_group1, student8_group2, student8_group3))
    print(f"Student 9: ", show_group(student9_group1, student9_group2, student9_group3))
    print(f"Student 10: ", show_group(student10_group1, student10_group2, student10_group3))

else:
    print("No solution found.")

# Result
# Student 1:  Group 3
# Student 2:  Group 2
# Student 3:  Group 3
# Student 4:  Group 2
# Student 5:  Group 1
# Student 6:  Group 1
# Student 7:  Group 2
# Student 8:  Group 3
# Student 9:  Group 1
# Student 10:  Group 1
```

这就是了！还不错，对吧？

## 显示所有解决方案

打印出来的解决方案只是众多可行解决方案中的一个。使用`OR-Tools`，我们可以找到*所有*的解决方案：

```py
class VarArraySolutionPrinter(cp_model.CpSolverSolutionCallback):
    """
    Find all solutions.
    """

    def __init__(self, variables):
        cp_model.CpSolverSolutionCallback.__init__(self)
        self.__variables = variables
        self.__solution_count = 0

    def on_solution_callback(self):
        self.__solution_count += 1

        # Uncomment the next 3 lines if you want to print out the other solutions
        # for v in self.__variables:
        #     print(f"{v}={self.Value(v)}", end=" ")
        # print()

    def solution_count(self):
        return self.__solution_count

solver = cp_model.CpSolver()
solution_printer = VarArraySolutionPrinter([
    student1_group1, student1_group2, student1_group3,
    student2_group1, student2_group2, student2_group3,
    student3_group1, student3_group2, student3_group3,
    student4_group1, student4_group2, student4_group3,
    student5_group1, student5_group2, student5_group3,
    student6_group1, student6_group2, student6_group3,
    student7_group1, student7_group2, student7_group3,
    student8_group1, student8_group2, student8_group3,
    student9_group1, student9_group2, student9_group3,
    student10_group1, student10_group2, student10_group3
])

# Enumerate all solutions
solver.parameters.enumerate_all_solutions = True

# Solve
status = solver.Solve(model, solution_printer)

# Count the total number of solutions
num_solutions = solution_printer.solution_count()
print(f"There are {num_solutions} feasible solutions.")

# Result
# There are 1764 feasible solutions.
```

## 所有优化器在哪里？

优化并不是什么新鲜事。许多数据科学团队已经使用优化技术，甚至有专门的会议和库来研究它。但不知何故，优化并没有像分析和机器学习那样被普遍认为是“经典”的，因此它经常被不公平地忽视。

我认为这很遗憾，我很希望看到更多的数据科学家利用这些工具。希望你觉得这篇文章有帮助，如果你有任何酷炫的使用案例想要分享，请告诉我！

## 还有一件事——

我运营着[theSQLgym](https://the-sql-gym.com/)，并且撰写了一个名为[AI in Five](https://aiinfive.substack.com/)的免费通讯，每周分享 5 个关于最新 AI 新闻、编码技巧和数据科学家/分析师职业故事的要点。[在此订阅](https://aiinfive.substack.com/)，如果这符合你的口味！

感谢阅读，欢迎在[Twitter](https://twitter.com/matt_chapma)或[LinkedIn](https://www.linkedin.com/in/matt-chapman-ba8488118/)上与我联系！ :) 
