# 使用线性方程 + LLM 解决 LinkedIn 皇后游戏

> 原文：[`towardsdatascience.com/using-linear-equations-llm-to-solve-linkedin-queens-game-fe9802d997e9`](https://towardsdatascience.com/using-linear-equations-llm-to-solve-linkedin-queens-game-fe9802d997e9)

在我的 [《我是如何解决 LinkedIn 皇后游戏的》](https://medium.com/towards-data-science/solving-linkedin-queens-game-cfeea7a26e86) 文章中，我讨论了使用回溯法，一种试错法来解决 LinkedIn 皇后游戏。它在一个网格的单元格上放置一个 `Queen`，并继续这样做，同时遵守所有约束条件，直到不能再放置为止。此时，它会回滚最后放置的 `Queen` 并重复此过程，直到找到解决方案或耗尽网格上的所有单元格。由于 LinkedIn 保证总会有解决方案，我们的回溯法是完美的，并且总是成功的。然而，其时间复杂度为 `O(n²)`，但仍然在不到 0.1 秒内解决，因为最大的网格（就我所玩而言）只有 10×10。

> [**使用回溯法解决 LinkedIn 皇后游戏**](https://towardsdatascience.com/solving-linkedin-queens-game-cfeea7a26e86)

尽管回溯法在时间复杂度和实现方面表现良好，但让我们更进一步，尝试更好地解决这个问题。你知道游戏的所有约束条件都可以转换成一组线性方程吗？当我们解决这些方程时，我们应能迅速找到完美的解决方案。这仅仅是简单的数学！

* * *

## 如何玩

对于那些没有玩过或者不熟悉 [LinkedIn 的皇后游戏](https://www.linkedin.com/games/queens/) 的朋友们：

**目标**：在每个行、列和颜色区域内恰好放置一个 `Q`。

**规则**：两个 `Q` 不能相互接触——水平、垂直或对角线方向。

* * *

## 那么，什么是线性方程？

一组（或一个系统）线性方程是一组涉及相同变量集的两个或更多 `线性` 方程。`线性` 一词来源于变量总是被提升到一次幂，不再更多。从几何学的角度来看，涉及两个变量的方程组是直线，这些直线可能相交也可能不相交。那些相交的方程将有一个解，代表每个变量的值，这是直线的交点。考虑以下方程：

![示例方程](img/1706ee087e8ef3560ed67921874f0dc8.png)

示例方程

这是一个线性方程组，其中包含变量（x 和 y），系数（2, 3）和（1, -4），以及常数项（1 和 -3）。

这两个方程的解将是满足两个方程的 x 和 y 的值。这些可以通过各种方式解决，而在这里最直观的方法是从第一个方程中减去第二个方程。

![解决示例方程](img/cd9ad213491253a6d75508962812482a.png)

解决示例方程

但这只是解决它的方法之一。有许多实用的方法来解决线性方程组，每种方法都有其独特的优势。最常见的方法是：**图形法**——在图上绘制每个方程并找到交点。**消元法**——我们用来解决上述方程的方法是使用其他方程消除变量，这将得到一个值，然后重复此过程以找到其他变量的值。**高斯消元法**——提取系数矩阵和常数项矩阵并使用高斯消元或矩阵求逆**线性规划**——根据给定的约束优化所有变量的总和。*我们将使用这种方法*，因为您稍后会发现我们的系统也将有线性不等式。

我们首先将发展如何得到解谜的线性方程组的直觉，然后使用流行的 Python 包来翻译和解决这些方程。最后，我们将要求 GPT-4o 来制定和解决方程，而不是我们手动形成方程。

## 如何形成线性方程？

考虑以下 5×5 网格，从 x₁₁到 x₅₅为每个单元格分配一个变量

![命名网格](img/c15161f5c0e98bfbbe142c0f3dfedfb7.png)

命名网格

遵循游戏规则：

**每一行应该恰好有一个皇后**——这意味着每一行所有变量的和应该等于 1

![行方程](img/a96ac43f440893be46be926614e1fe6a.png)

行方程

**每一列应该恰好有一个皇后**——这意味着每一列所有变量的和也应该等于 1

![列方程](img/fe4d7810e4aa66de4f07313a0bfe0937.png)

列方程

然后是颜色方程——**每种颜色应该恰好有一个皇后**——所以每种颜色所有变量的和应该等于 1。如果您考虑我们例子中的粉色，x₁₁应该是 1，因为没有其他单元格有那种颜色。同样，x₂₂和 x₃₂的和应该是 1，因为只有两个单元格是绿色的。根据颜色形成所有方程看起来像：

![颜色方程](img/2446870d521286ad416aec00697e1ca0.png)

颜色方程

最后，最重要的约束是相邻约束。**没有两个皇后可以在行、列或对角线上相邻**。这给我们带来了一堆不等式。让我们看看第一个单元格 x₁₁上应用的所有相邻约束：**行方向**：x₁₁ + x₁₂ ≤ 1 **列方向**：x₁₁ + x₂₁ ≤ 1 **对角线（右到左）**：x₂₁ + x₁₂ ≤ 1 **对角线（左到右）**：x₁₁ + x₂₂ ≤ 1

我们必须为整个网格上所有相邻单元格对创建类似的方程。由于这些方程会变得很多，我们将在这里省略它们的编写，并在接下来的步骤中直接在我们的代码中实现它们。解决上述所有方程的集合应该会告诉我们哪些单元格应该有 1，哪些应该有 0，其中 1 代表皇后，0 代表 X。

## 从图像中提取网格

由于我们不希望将图像转换为二维数组，我们将使用我们在其他文章中使用过的类似方法；我们将使用 OpenCV 编程提取网格。

> 更多细节，您可以查看 GitHub 上的 [grid_detection.py 文件](https://github.com/memsranga/linkedin-queens-solver/blob/main/grid_detection.py)

简而言之，这段代码接受包含 LinkedIn 的皇后游戏的图像/截图，将其转换为二维数组，使用回溯法解决它，并再次使用正确放置的 `Qs` 和 `Xs` 重建棋盘。我们将用 `solve_n_queens_with_math` 方法替换 `solve_n_queens` 方法，并保持网格检测和重新生成不变，并在最后再次检查性能。

![输入谜题的截图和 0.06 秒内使用回溯法检测和解决](img/ca32234679c059db3c68cc9ad9982cec.png)![输入谜题的截图作为输入，使用回溯法在 0.06 秒内检测和解决](img/88223020a34e9c534f91585aa44fce99.png)

输入谜题的截图和 0.06 秒内使用回溯法检测和解决

## 使用 Python 解决线性方程

我最初尝试使用 [SymPy](https://github.com/sympy/sympy) 来解决这个问题。它没有工作，因为我们的约束中既有不等式也有等式（我在 [GitHub 仓库](https://github.com/memsranga/linkedin-queens-solver) 的 iPython 笔记本中留下了所有失败的尝试）。在搜索库之后，我决定使用 [PuLP](https://github.com/coin-or/pulp)，它被构建来解决线性规划问题。首先，我们使用 PuLP 创建一个线性规划问题，以最小化所有变量的总和。

```py
import pulp

# Create a new LP problem
prob = pulp.LpProblem("linkedin-queens-solver-math", pulp.LpMinimize)
grid_size = 5

# Create the grid_sizeXgrid_size of binary variables
matrix = [[pulp.LpVariable(f'matrix_{i}_{j}', 0, 1, cat='Binary') for j in range(grid_size)] for i in range(grid_size)]

# Objective function (since we're not optimizing anything specific, we can set a dummy objective)
# Let's minimize the sum of all variables
prob += pulp.lpSum(matrix[i][j] for i in range(grid_size) for j in range(grid_size)) 
```

创建行、列约束方程：

```py
# Each row sum = 1 constraints
for i in range(grid_size):
    prob += pulp.lpSum(matrix[i][j] for j in range(grid_size)) == 1

# Column sum = 1 constraints
for j in range(grid_size):
    prob += pulp.lpSum(matrix[i][j] for i in range(grid_size)) == 1
```

创建颜色约束：

```py
group_positions = defaultdict(list)
# Populate the dictionary with the positions of each group
for i in range(len(copy_board)):
    for j in range(len(copy_board[i])):
        group_positions[copy_board[i][j]].append((i, j))

for _, positions in group_positions.items():
    prob += pulp.lpSum(matrix[i][j] for i,j in positions) == 1
```

现在，我们继续到最关键的约束：相邻单元格的和应最大为 1。

```py
# Adding row-wise adjacent constraints (sum of horizontally adjacent cells <= 1)
for i in range(grid_size):
    for j in range(grid_size - 1):  # Horizontally adjacent cells in the same row
        prob += matrix[i][j] + matrix[i][j + 1] <= 1

# Adding column-wise adjacent constraints (sum of vertically adjacent cells <= 1)
for j in range(grid_size):
    for i in range(grid_size - 1):  # Vertically adjacent cells in the same column
        prob += matrix[i][j] + matrix[i + 1][j] <= 1

# Adding diagonal adjacent constraints (sum of diagonally adjacent cells <= 1)
# Top-left to bottom-right diagonal constraint
for i in range(grid_size - 1):
    for j in range(grid_size - 1):
        prob += matrix[i][j] + matrix[i + 1][j + 1] <= 1

# Top-right to bottom-left diagonal constraint
for i in range(grid_size - 1):
    for j in range(1, grid_size):
        prob += matrix[i][j] + matrix[i + 1][j - 1] <= 1
```

所有方程式到此结束！！总共，我们可以通过`len(prob.constraints)`看到我们问题中添加了多少个约束。

现在，让我们来解决这个问题。这就像在我们的问题上调用`solve()`一样简单！尽管 LinkedIn 保证总会有一个解决方案，但让我们添加条件来检查它是否找到了我们问题的最小值。

```py
# Solve the problem
prob.solve()

# Check if the problem has a feasible solution
if pulp.LpStatus[prob.status] == 'Optimal':
    solution = [[pulp.value(matrix[i][j]) for j in range(grid_size)] for i in range(grid_size)]
    print("Solution found:")
    for row in solution:
        print(row)
else:
    print("No solution found. The problem may be infeasible.")
```

运行 5x5 网格的代码给出输出。

![输入谜题和 PuLP 的输出](img/bb9c8b0994b8ac03fb57a8aaf92fdb5f.png)![输入谜题和 0.06 秒内使用回溯法检测和解决](img/7c28e7e4884bf48193a8a170c53f4312.png)

输入谜题和 PuLP 的输出

## 使用 AI

尽管最初的设想是让 AI 独立解决谜题并给我们展示它是如何一步步解决它的，但 GPT-4o 却彻底失败了。我甚至无法让它正确回答当前棋盘上有多少个 Q。我一直在编写[自定义工具](https://python.langchain.com/docs/how_to/custom_tools/)来提供这些，并最终决定 GPT-4o 不适合这类任务。所有的失败仍然作为提示工程和工具的结构化输入和输出的宝贵教训。这些将另写一篇文章；在这篇文章中，我们将把线性规划的想法交给 GPT-4o，并要求它生成方程并使用 Python REPL 工具解决它们。为此，我们将使用[LangChain 的 ReAct 代理实现](https://api.python.langchain.com/en/latest/agents/langchain.agents.react.agent.create_react_agent.html)。

让我们安装必要的包：

```py
pip install langchain, langchain-openai, langchain-experimental, python-dotenv
```

导入必要的包并初始化一个 LLM。我正在使用 AzureChatOpenAI 模型。这个模型可以被任何其他模型替换，代码仍然可以正常工作。感谢 LangChain。

```py
from langchain_openai import AzureChatOpenAI
from langchain.prompts import ChatPromptTemplate, PromptTemplate
from langchain_core.messages import SystemMessage
from dotenv import find_dotenv, load_dotenv
from langchain_core.tools import tool
from langchain_experimental.utilities import PythonREPL
from langchain_experimental.tools import PythonREPLTool
from langchain.agents import AgentExecutor, create_react_agent, create_tool_calling_agent

# load .env file
load_dotenv(find_dotenv())

llm = AzureChatOpenAI(model="gpt-4o",
                  temperature = 1,
                  api_version="2023-03-15-preview",
                  verbose=True)
```

在对提示进行了一些调整后，我确定了一个能够解决方程后输出 2D 数组的精确输出的提示。这仍然是一个假设；我们永远无法预测 LLM 会给出什么输出；在生产中，我们应该使用 OutputParser 来获取所需输出。

```py
template = """
You are puzzle solver. Given a {grid_size}x{grid_size} grid, use PuLP to solve the puzzle.
You should solve the puzzle for the constraints:
1\. Each row sum should be 1
2\. Each column sum should be 1
3\. Each number region sum should be 1
4\. Parwise sum of all adjacent cells, row wise, column wise and diagonally should be <= 1

Form these constraints using PuLP and solve them for Binary category since all variables can be either 0 or 1.
Dont give any explanation, execute the code and give me the final answer as 2d array.
Grid:
{grid}
"""
```

接下来，我们将创建一个[自定义函数工具](https://api.python.langchain.com/en/latest/tools/langchain_core.tools.BaseTool.html#langchain_core.tools.BaseTool)或使用 LangChain 提供的开箱即用的`PythonREPLTool`来执行我们的代码并返回输出。

```py
@tool
def execute_python_tool(code):
    """
    A Python shell. Use this to execute python commands. Input should be a valid python command. If you want to see the output of a value, you should print it out with `print(...)`.
    """
    python_repl = PythonREPLTool()
    return python_repl.invoke(code)
```

最后，我们创建代理并将其传递给从使用 OpenCV 处理图像得到的输入网格。在这里，我正在硬编码值来测试 LLM 部分；一旦我们对提示和输出解析有信心，我们将将其连接到我们的 OpenCV 步骤。

```py
# Hardcoded puzzle grid for testing
message = prompt_template.invoke({"grid_size": 7, "grid": 
"""[
['1', '1', '1', '2', '2', '2', '3', '3'],
['1', '4', '1', '4', '2', '3', '3', '3'],
['1', '4', '4', '4', '2', '5', '5', '5'],
['1', '4', '4', '4', '2', '6', '6', '6'],
['1', '1', '4', '2', '2', '6', '4', '6'],
['1', '1', '4', '4', '4', '4', '4', '6'],
['1', '7', '4', '4', '4', '4', '4', '6'],
['7', '7', '4', '8', '8', '8', '4', '6']
]"""})

agent = create_react_agent(llm, tools, prompt)
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

# invoking the agent to solve the puzzle
agent_executor.invoke({"input": message})
```

由于我们得到的 LLM 输出是一个字符串，我们必须编写一个小的解析器，它将 2D 数组的字符串转换为字符串的 2D 数组；我们将这个返回给 OpenCV 以形成最终答案。

```py
array_string = result["output"].strip("`")

# Convert the string to a Python list
array_list = eval(array_string)

# Replace 1s with 'Q' and convert to numpy array
converted_array = np.array([['Q' if cell == 1 else 0 for cell in row] for row in array_list])
```

![ReAct 代理的输出](img/b534076e51c01a866529fe5bda273b67.png)

ReAct 代理的输出

## 结论

在这篇文章中，我们首先使用线性规划解决了 LinkedIn 的皇后游戏，使用代码形成方程，并使用 PuLP 包解决它们。后来，我们使用 GPT-4o 自动生成和解决线性方程组，得到了最终答案。尽管这不是一个能够独立思考的智能体的期望结果，但我们看到，通过一点提示和解析，LLM 可以像我们在文章的前半部分所做的那样，承担生成代码和执行代码的重任。

* * *

> 🚀 **在** *[GitHub](https://github.com/memsranga/linkedin-queens-solver) **上探索代码，如果您觉得它有帮助，请用⭐支持它！🙌 ✨*
> 
> 所有图像除非另有说明，均为作者所有
