# 我是如何使用回溯法解决领英皇后游戏的

> 原文：[`towardsdatascience.com/solving-linkedin-queens-game-cfeea7a26e86`](https://towardsdatascience.com/solving-linkedin-queens-game-cfeea7a26e86)

领英最近推出了一项游戏功能，鼓励忙碌的专业人士从他们的日常生活中抽出一点时间来做一些既精神振奋又完全放松的事情。这些游戏提供了从工作中快速休息的机会，帮助你重置思绪，并以更高的专注力回到任务中。通过这些游戏，领英旨在培养创造力，提高解决问题的能力，并重新点燃工作中的关系。

用他们自己的话说：

> 游戏？在领英上？
> 
> 是的。没错。
> 
> 每年，我们研究世界上最好的工作场所。结果发现，加深和重新点燃工作中关系的一种最好的方式就是简单地一起玩乐。
> 
> 因此，我们非常兴奋地推出三个以思考为导向的游戏——Pinpoint、Queens 和 Crossclimb——允许你做到这一点。
> 
> 与你的联系人竞争，激发对话，打破僵局。游戏建立关系，而关系是我们所做的一切的核心。

该功能最初得到了 mixed reactions，有些人说它正在偏离其核心目的和整体目标，但评论的后期部分都是积极的。最近的文章来自[The Verge](https://www.theverge.com/24152045/linkedin-games-crossclimb-queens-pinpoint)和[TechCrunch](https://techcrunch.com/2024/09/14/the-linkedin-games-are-fun-actually/)，强调游戏可以让人们从日常工作中暂时解脱出来，而游戏总体上有助于发展新的神经通路。与其他不断推动你保持参与的游戏应用或网站不同，领英游戏要简单得多，并且每天只需提醒你一次注意。

对于那些没有玩过或者不熟悉[领英的皇后游戏](https://www.linkedin.com/games/queens/)的你们：

### 如何玩

**目标**：在每个行、列和颜色区域内恰好放置一个`Q`

**规则**：两个“Q”不能相互接触——无论是水平、垂直还是对角线

* * *

作为一项周末项目，我认为用编程方式解决皇后游戏会很有趣。最初的设想是让一个 LLM 来解决它，并给出它选择特定单元格放置`Q`或`X`的原因，但这将是另一篇文章的主题。在这篇文章中，我们将探讨如何使用 OpenCV 从截图检测谜题网格，将其转换为二维数组，并最终使用经典的、普通的回溯法来解决它，因为领英确保总会有一个解决方案，这意味着我们可以保证我们的代码每次都会生成一个解决方案。

![最终演示](img/450e5fd3f03062e582f1c28a148d7cd2.png)

最终演示

**想法是：**

+   拍摄包含谜题的截图

+   我们编写的代码应该能够自动检测谜题网格

+   清晰地裁剪或重建谜题

+   将谜题转换为二维数组

+   使用回溯法解决经典的 n 皇后问题

+   将皇后的约束添加/修改到 N 皇后问题

+   使用解决方案重新生成图像，并正确放置皇后

* * *

## 进入 OpenCV：检测和处理拼图图像

![](img/29c43ca4eb3f8ed64163b22528b7cc35.png)![](img/2c39d5666c07c98b5dbd9f4df82f14d8.png)![原始截图、检测到的拼图网格和拼图的灰度图](img/cc9f63a01311791db9383b94ca8bb4e6.png)

原始截图、检测到的拼图网格和拼图的灰度图

OpenCV（代表开源计算机视觉）是一个用于计算机视觉、机器学习和图像处理的库。它可以用来识别图像中的模式，提取特征，并对图像执行数学运算。第一步是使用 OpenCV 处理拼图截图，让我们快速回顾一下 OpenCV 图像处理的基础知识。

**安装 OpenCV Python 包**

```py
pip install opencv-python
```

**如何加载图像**

`cv.imread`读取图像文件并将其转换为 OpenCV 矩阵。如果无法读取图像（可能是因为文件缺失或 OpenCV 无法理解的格式），则返回一个空矩阵。可以使用`cv.imshow`函数将 OpenCV 矩阵转换回图像。

```py
import cv2 as cv
import numpy as np

# Reading an image
original = cv.imread("<file_name">)
cv.imshow("original", original)
```

**如何在同一图像上绘制线条、圆圈、矩形和文本**

一旦我们检测到网格，我们需要使用线条重新创建它，并使用文本放置`Q`。让我们看看一个简短的代码片段，用于在上面的读取矩阵上绘制线条、圆圈、矩形和文本。

```py
 # Drawing a line
line = cv.line(original, (original.shape[1]//2, original.shape[0]//2), (0,0) , (0,255,0), thickness=2)
cv.imshow("line", line)

# Drawing other shapes
circle = cv.circle(line, (line.shape[1]//2, line.shape[0]//2), 50, (0,0,255), thickness=2)
rect = cv.rectangle(circle, (10,10), (circle.shape[1]//2, circle.shape[0]//2), (255,0,0), thickness=2)
text = cv.putText(rect, "Hi", (rect.shape[1]//2, rect.shape[0]//2), cv.FONT_HERSHEY_SIMPLEX, 1, (255,255,255), thickness=2)

cv.imshow("all shapes", text)
```

**如何检测轮廓**

轮廓只是将具有相似颜色和强度的所有点连接成连续边界的形状。当检测形状和对象轮廓分析时，这些非常有用。我们将通过检测单个单元格来绘制拼图网格。

```py
# Its best to convert image to grayscale
# and add a bit of blur for better contour detections
# since our image is mostly a grid we dont need blur

# by default OpenCV reads images as BGR
# as opposed to traditional RGB
gray = cv.cvtConvert(original, cv.COLOR_BGR2GRAY)
contours, _ = cv.findContours(gray, cv.RETR_TREE, cv.CHAIN_APPROX_NONE)
```

> *默认情况下，OpenCV 以**BGR**格式读取图像，而不是传统的**RGB***

**裁剪图像**

为了从截图中去掉不必要的区域并减少噪声，一旦我们检测到轮廓

```py
# its essentially selecting the pixels we need from the entire image
cropped = original[0:original.shape[1]//2, 0:original.shape[0]//2]
cv.imshow("cropped", cropped)
```

## **结合基础知识**

首先，我们将图像加载到内存中，并将其转换为灰度图。这有助于简化轮廓检测，这是一个始终遵循的一般步骤，因为它减少了图像的复杂性。接下来，我们找到轮廓，对它们进行排序，并选择最大的一个。通常，第一个轮廓是原始图像的边界框，所以我们使用第二个最大的轮廓来隔离拼图网格。然后，我们裁剪图像，只获取网格，不获取其他内容。由于现在噪声减少，我们将再次找到轮廓，这将更好地检测网格。我们确定网格中的单元格数量，并对每个单元格进行迭代，取平均颜色，并分配每种颜色的数量，这给我们提供了拼图的二维数组

```py
# Read the input image and save the original
original = cv.imread(file_name)
cv.imwrite("solution/original.png", original)

# Convert the image to grayscale
gray = cv.cvtColor(original, cv.COLOR_BGR2GRAY)

# Find contours in the grayscale image and sort them by area
contours, _ = cv.findContours(gray, cv.RETR_TREE, cv.CHAIN_APPROX_NONE)
contours = sorted(contours, key=cv.contourArea, reverse=True)

# Extract the bounding box of the puzzle grid (using the second largest contour)
x, y, w, h = cv.boundingRect(contours[1])

# Crop the grid area from the original image
grid = original[y:y+h, x:x+w]
cv.imwrite("solution/grid.png", grid)

# Convert the cropped grid to grayscale
gray = cv.cvtColor(grid, cv.COLOR_BGR2GRAY)
cv.imwrite("solution/gray-grid.png", gray)

# Find contours again in the cropped grayscale grid
contours, _ = cv.findContours(gray, cv.RETR_TREE, cv.CHAIN_APPROX_NONE)
contours = sorted(contours, key=cv.contourArea)

# Determine the total number of cells in the grid
total_cells = len(contours) - 2
grid_size = int(math.sqrt(total_cells))

# Check if the detected cells form a complete square grid
if total_cells != grid_size**2:
    print("Unable to detect full grid! Aborting")

# Calculate individual cell dimensions
cell_width = w // grid_size
cell_height = h // grid_size

# Initialize color mappings and board representation
colors = []
board = []
color_index = 1
color_map = {}
reverse_color_map = {}
padding = 10

# Iterate through each cell in the grid
for i in range(grid_size):
    row = []
    for j in range(grid_size):
        # Calculate cell coordinates with padding
        cell_x = j * cell_width
        cell_y = i * cell_height
        padding = 15
        cell = grid[cell_y+padding:cell_y+cell_height-padding, cell_x+padding:cell_x+cell_width-padding]

        # Get the average color of the cell
        avg_color = cell.mean(axis=0).mean(axis=0)
        avg_color = avg_color.astype(int)
        avg_color = tuple(avg_color)

        # Map the color to a unique index if not already mapped
        if avg_color not in color_map:
            color_map[avg_color] = str(color_index)
            reverse_color_map[str(color_index)] = avg_color
            color_index += 1

        # Add the color index to the row
        row.append(color_map[avg_color])

    # Add the row to the board
    board.append(row)
```

![](img/f541581759f0136dfe30dbd858e281a0.png)![原始截图与检测到的二维数组](img/cc6fb7d287a93aef4c08bc469465e2e9.png)

原始截图与检测到的二维数组

## N 皇后问题

来自八皇后维基

> **八皇后问题**是将八个棋皇后放置在一个 8×8 的国际象棋棋盘上，使得没有两个皇后相互威胁；因此，解决方案要求没有两个皇后共享同一行、列或对角线。共有 92 种解决方案。这个问题最早在 19 世纪中叶被提出。在现代社会，它经常被用作各种计算机编程技术的示例问题。

![解决方案图像](img/98addb70e97255562cbe35b4331edeaa.png)

这可以通过回溯法简单地解决。以下是直观的解释：

从最左边的列开始，我们在每一行放置一个皇后，检查是否有与其他皇后冲突的情况，如果有冲突，我们就移动到前一列，将其放置在下一行，并继续处理当前列。一旦我们到达最后一列并且存在一个有效的答案，我们将找到一个满足所有条件的解决方案。以下是使用回溯法解决经典 N 皇后（或八皇后）问题的解决方案

```py
def is_safe(board, row, col, n):
    # Check this row on the left side for any queens
    for i in range(col):
        if board[row][i] == 'Q':
            return False

    # Check the upper diagonal on the left side for any queens
    for i, j in zip(range(row, -1, -1), range(col, -1, -1)):
        if board[i][j] == 'Q':
            return False

    # Check the lower diagonal on the left side for any queens
    for i, j in zip(range(row, n), range(col, -1, -1)):
        if board[i][j] == 'Q':
            return False

    # If no queens are found in conflict positions, it's safe to place a queen here
    return True

def solve_nqueens_util(board, col, n):
    # If all queens are placed successfully, return True
    if col >= n:
        return True

    # Try placing a queen in each row of the current column
    for i in range(n):
        # Check if placing a queen at (i, col) is safe
        if is_safe(board, i, col, n):
            # Place the queen at (i, col)
            board[i][col] = 'Q'

            # Recur to place queens in the next column
            if solve_nqueens_util(board, col + 1, n):
                return True

            # If placing queen at (i, col) doesn't lead to a solution, remove the queen (backtrack)
            board[i][col] = '.'

    # If no placement is possible in this column, return False
    return False

def solve_nqueens(n):
    # Initialize the board with empty cells represented by '.'
    board = [['.' for _ in range(n)] for _ in range(n)]

    # Start solving from the first column
    if not solve_nqueens_util(board, 0, n):
        return "No solution exists"

    # Return the board with queens placed if a solution is found
    return board

def print_board(board):
    # Print the board in a readable format
    for row in board:
        print(" ".join(row))

# Example usage: Solve the N-Queens problem for an 8x8 board
n = 8
solution = solve_nqueens(n)
if solution != "No solution exists":
    print_board(solution)
else:
    print(solution)
```

## LinkedIn 皇后的约束条件

以上述代码为起点，我们修改了我们的`is_safe`方法，使得一个颜色组中最多只有一个`Q`。我们新的`is_safe`方法变为：

```py
def is_safe(original_board, board, row, col, queens_in_colors, n):
    # Check the left side of the current row for any queens
    for i in range(col):
        if board[row][i] == 'Q':
            return False

    # Check the upper diagonal on the left side for any queens
    if col - 1 >= 0 and row - 1 >= 0:
        if board[row-1][col-1] == "Q":
            return False

    # Check the lower diagonal on the left side for any queens
    if col - 1 >= 0 and row + 1 < n:
        if board[row+1][col-1] == "Q":
            return False

    # Check the column above the current row for any queens
    for i in range(row):
        if board[i][col] == "Q":
            return False

    # Check if the current color already has a queen
    current_color = original_board[row][col]
    if queens_in_colors[current_color]:
        return False

    # Return True if all checks are passed and it's safe to place a queen
    return True
```

## 使用解决方案重新生成图像

最后，是时候通过重新生成图像并正确放置皇后来可视化解决方案了。这涉及到为单元格绘制*矩形*，为边界绘制*线条*，以及为皇后添加*文本*。

```py
# Solve the N-Queens problem on the given board
solved_board = solve_n_queens(board)

# Check if the number of detected colors matches the grid size; abort if mismatched
if len(color_map) != grid_size:
    print("Too many colors detected! Aborting")

# Initialize an empty output image to recreate the grid
output_image = np.ones((h, w, 3), dtype="uint8")

# Set border and letter sizes for visual elements
border_size = 1
letter_height = 10

# Iterate through each cell of the grid
for i in range(grid_size):
    for j in range(grid_size):
        # Calculate the position of the current cell
        cell_x = j * cell_width
        cell_y = i * cell_height

        # Retrieve the color for the current cell from the reverse color map
        color_pick = reverse_color_map.get(board[i][j])
        color = (int(color_pick[0]), int(color_pick[1]), int(color_pick[2]))

        # Draw the cell with the appropriate color
        output_image = cv.rectangle(
            output_image,
            (cell_x + border_size, cell_y + border_size),
            (cell_x + cell_width - border_size, cell_y + cell_height - border_size),
            color,
            thickness=-1
        )

        # Draw grid lines between the cells
        output_image = cv.line(
            output_image,
            (cell_x, cell_y),
            (cell_x + cell_width, cell_y),
            (0, 0, 0),
            thickness=1
        )

        # If a queen is placed in this cell, draw the letter "Q" at the center of the cell
        if solved_board[i][j] == "Q":
            output_image = cv.putText(
                output_image,
                "Q",
                (cell_x + cell_width // 2 - letter_height, cell_y + cell_height // 2 + letter_height),
                cv.FONT_HERSHEY_COMPLEX,
                1,
                (0, 0, 0),
                lineType=cv.LINE_AA,
                thickness=2
            )

# Save the output image with the solved board displayed
cv.imwrite("solution/solve.png", output_image)
```

![最终输出](img/8c3dde7e91560291ad6c3663631706fc.png)

最终输出

## 结论

我们通过编程探索了使用经典回溯法解决 LinkedIn 的皇后游戏，首先预处理谜题网格，使用 OpenCV 检测网格并将其转换为二维数组，然后实现解决经典 N-皇后问题的解决方案，并最终修改 N-皇后解决方案的约束条件以适应我们的需求。最后，我们使用 OpenCV 重新生成谜题图像以直观地展示解决方案。

[GitHub 代码链接](https://github.com/memsranga/linkedin-queens-solver)

> 除非另有说明，所有图像均为作者所有

* * *

*原文发表于[`blog.memsranga.com`](https://blog.memsranga.com/solving-linkedin-queens-game-using-backtracking)于 2024 年 9 月 7 日*
