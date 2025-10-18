# 提升数据科学工作流程：掌握 Jupyter 笔记本的版本控制

> 原文：[`towardsdatascience.com/enhancing-data-science-workflows-mastering-version-control-for-jupyter-notebooks-b03c839e25ec`](https://towardsdatascience.com/enhancing-data-science-workflows-mastering-version-control-for-jupyter-notebooks-b03c839e25ec)

![使用 DALL-E 生成的图片](img/c27468218d9766b0132ca929b6607e6e.png)

使用 DALL-E 生成的图片

***

在数据科学家的工作中，有效地使用版本控制系统管理 Jupyter 笔记本是至关重要的。这不仅是为了保持有序的工作流程，还为了确保可重复性和促进团队成员之间的协作。在这篇指南中，我们将探讨三个关键工具——Jupytext、nbstripout 和 nbconvert——每个工具都有其独特的功能。我将提供详细的描述、实际示例以及它们优缺点（希望是平衡的）的全面观点，帮助您确定最适合您特定需求的笔记本版本控制工具。

## 理解 Jupyter 笔记本和版本控制中的挑战

Jupyter 笔记本虽然非常适合探索性数据分析和可视化，但在版本控制方面却面临挑战。这主要是因为这些笔记本不仅仅是纯文本文件，实际上它们是以 JSON 文档的形式组织的。这种格式虽然擅长维护代码、文本和输出数据的复杂交织，但在 Git 等系统管理版本时却带来了许多挑战。为了说明这个问题，让我们创建一个名为 demo_notebook.py 的笔记本，它输出一个简单的图表：

```py
import matplotlib.pyplot as plt
import numpy as np

time = np.linspace(0, 10, 1000)
plt.plot(time, np.sin(np.pi*time**2))
plt.xlabel("Time")
plt.ylabel("Amplitude")
plt.title("signal with time-varying frequency") 
```

![图片由作者提供](img/a3a5d02a143a98d12ffa50516e88a8b4.png)

图片由作者提供

然后，我们在包含笔记本的文件夹中初始化一个 git 仓库，并使用 `fold` 来查看笔记本。

```py
cd my_folder
git init
fold -s -w100 demo_notebook.ipynb
```

下面是笔记本的 JSON 格式内容（为了可读性已截断）。很明显，JSON 结构不仅封装了输入代码，还包括元数据和输出信息，包括图像或图表的二进制数据。这种融合导致了文件体积庞大，可能会膨胀仓库，并使 diff（比较不同版本）的过程变得繁琐且不符合直觉。

```py
{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": 4,
   "metadata": {},
   "outputs": [
    {
     "data": {
      "image/png": 
"iVBORw0KGgoAAAANSUhEUgAAAksAAAHFCAYAAADi7703AAAAOXRFWHRTb2Z0d2FyZQBNYXRwbG90bGliIHZlcnNpb24zLjguMCw
gaHR0cHM6Ly9tYXRwbG90bGliLm9yZy81sbWrAAAACXBIWXMAAA9hAAAPYQGoP6dpAADfTElEQVR4nOx9d5hdVdn9OrdOn/QGIQG
EhCZVQuADhCACIlgQBAkgRRAboJ8aBVEs2IAoTREwgnwQfh+ifFJDE5BQAgGkdxKSCSlk+syt5/fHvfucd++z9ym3zGQy73qePJk
595x99jlzy7rrXXu9lm3bNhgMBoPBYDAYWsSGewIMBoPBYDAYmzKYLDEYDAaDwWD4gMkSg8FgMBgMhg+YLDEYDAaDwWD4gMkSg8F
gMBgMhg+YLDEYDAaDwWD4gMkSg8FgMBgMhg+YLDEYDAaDwWD4gMkSg8FgMBgMhg+YLDEYGixatAiWZWHZsmXDPRUHDz/8MCzLwsM
PP+xs+/GPfwzLsmp2jlNOOQUzZ86s2XjDgZF4DZZl4cc//nHgfuJ5+e6770Y+Ry2fKx//+Mfx8Y9/vCZj1QL1ns8DDzyAlpYWrFq
1qm7nYGzaSAz3BBgMBqOWuOCCC/Ctb31ruKcRCUuXLsWWW2453NMIjauuumq4pzCkmDdvHvbee2/84Ac/wF/+8pfhng5jGMDKEoN
RYwwMDIBbLg4ftt12W+y+++7DPY1I2GeffUYUWdpxxx2x4447Dvc0hhRf+9rXcNNNN2HlypXDPRXGMIDJEoNRBURZ5L777sOpp56
KiRMnoqmpCZlMBgCwePFizJ07F83NzWhpacEnP/lJLF++XBpj2bJl+OIXv4iZM2eisbERM2fOxPHHH4/33nsv8nxOO+00jBs3Dv3
9/Z7HDj74YOy0006RxxwcHMSCBQuw9dZbI5VKYYsttsDXvvY1dHZ2Ovt85jOfwYwZM1AsFj3Hz5kzB3vssYfzu23buOqqq7Dbbru
hsbERY8eOxTHHHIO33347cC7r1q3DV77yFUyfPh3pdBoTJ07Efvvth/vvv9/ZR1eGsywLX//613HjjTdihx12QFNTE3bddVf885/
/lPYzlfB0Jaz/9//+H+bMmYP29nY0NTVhm222wamnnirts2LFCpx44omYNGkS0uk0dthhB1xyySWe+6Qrwz3xxBPYb7/90NDQgGn

                            (truncated for readability)

AAAAASUVORK5CYII=",
      "text/plain": [
       "<Figure size 640x480 with 1 Axes>"
      ]
     },
     "metadata": {},
     "output_type": "display_data"
    }
   ],
   "source": [
    "import matplotlib.pyplot as pltn",
    "import numpy as npn",
    "n",
    "time = np.linspace(0, 10, 1000)n",
    "plt.plot(time, np.sin(np.pi * time**2))n",
    "plt.xlabel("Time")n",
    "plt.ylabel("Amplitude")n",
    "plt.title("signal with time-varying frequency")n",
    "plt.show()"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.11.7"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 2
} 
```

当涉及到同行评审和协作时，Jupyter 笔记本这些方面会带来更大的困难。Git 中的常规工作流程，虽然非常适合管理简单的文本文件，但在处理复杂且错综复杂的 Jupyter 笔记本格式时却显得力不从心。

为了说明这一点，让我们更改笔记本中的行 `plt.plot(time, np.sin(np.pi*time**2))` 和 `plt.title("signal with time-varying frequency")`…

```py
import matplotlib.pyplot as plt
import numpy as np

time = np.linspace(0, 10, 1000)
plt.plot(time, np.sin(np.pi*time**2)*np.exp(-time))
plt.xlabel("Time")
plt.ylabel("Amplitude")
plt.title("signal with time-varying frequency &amp; amplitude")
```

![图片由作者提供](img/5216f01b8d45c5db62ad9886e99a6711.png)

图片由作者提供

…并使用`git diff --cached`比较笔记本的两个版本（此命令显示已暂存更改与最后提交之间的差异，特别是对于已通过`git add`暂存但尚未提交的文件）：

```py
git add demo_notebook.ipynb
git diff --cached
```

问题立即显现，因为即使在笔记本中做微小的修改，通过 Git diff 查看时也可能表现为重大的变化（输出被截断以提高可读性）：

![由作者提供的图片](img/d557482a6ab2706351aa531784198371.png)

图片由作者提供

由于这些问题，审查代码更改或合并分支的任务变得极其具有挑战性。当你试图在混乱的 JSON 格式和输出数据中区分显著差异时，这就像在稻草堆里找针一样。这种复杂性掩盖了审查过程，并增加了合并冲突的可能性，这可能会破坏协作努力，并掩盖版本控制系统旨在提供的清晰监督。

另一个关键问题是处理敏感数据。将包含机密信息的 Jupyter 笔记本提交到 GitHub 或任何公共仓库是有风险的。一种解决方案是在每次 Git 提交之前手动清除笔记本的输出，但这种方法远非万无一失。它既耗时又充满人为错误的风险——清除输出时的一丝疏忽可能导致敏感数据意外泄露。这种错误的可能性给版本控制中的笔记本管理增加了另一层复杂性，尤其是在数据隐私和安全至关重要的环境中。

下面，我们将探讨一系列解决这些挑战的工具，包括示例。它们按照我个人的偏好顺序排列。我们将讨论它们的优点、缺点和最佳使用案例。

## 1. Jupytext

![由 Patrick Tomasso 在 Unsplash 提供的图片](img/dca753b26c5663ef06ef0755d860c02d.png)

图片由[Patrick Tomasso](https://unsplash.com/@impatrickt?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供

**工作原理：** Jupytext 通过解析笔记本的 JSON 结构并提取代码和 Markdown 单元格，将 Jupyter 笔记本转换为纯文本格式（如`.md`或`.Rmd`）或脚本文件（如`.py`）。这些格式更适合版本控制，允许更好地跟踪更改和更容易的协作。它可以创建双重表示，其中笔记本与基于文本的版本同步，允许一个格式中的更改反映到另一个格式中。

### 示例：

*安装 Jupytext*

```py
pip install jupytext --upgrade
```

*将笔记本与 Markdown 格式配对*

```py
# Pair a notebook with a Markdown file and keep them in sync
jupytext --set-formats ipynb,md demo_notebook.ipynb
```

笔记本现在已转换为 Markdown 文档

```py
---
jupyter:
  jupytext:
    formats: ipynb,md
    text_representation:
      extension: .md
      format_name: markdown
      format_version: '1.3'
      jupytext_version: 1.15.2
  kernelspec:
    display_name: Python 3
    language: python
    name: python3
---

```python

import matplotlib.pyplot as plt

import numpy as np

time = np.linspace(0, 10, 1000)

plt.plot(time, np.sin(np.pi*time**2))

plt.xlabel("时间")

plt.ylabel("振幅")

plt.title("随时间变化的频率信号")

plt.show()

```py

```

_ 将配对的 Markdown 文件与修改后的笔记本同步 _

```pybash
jupytext --sync demo_notebook.md
```

并且修改的部分清晰且不杂乱。

```py
diff --git a/demo_notebook.md b/demo_notebook.md
index 65d7d55..a9b5565 100644
--- a/demo_notebook.md
+++ b/demo_notebook.md
@@ -18,9 +18,9 @@ import matplotlib.pyplot as plt
 import numpy as np

 time = np.linspace(0, 10, 1000)
-plt.plot(time, np.sin(np.pi*time**2))
+plt.plot(time, np.sin(np.pi*time**2)*np.exp(-time))
 plt.xlabel("Time")
 plt.ylabel("Amplitude")
-plt.title("signal with time-varying frequency")
+plt.title("signal with time-varying frequency and time")
 plt.show()
```

```py
 _Revert back to a notebook format_

```bash

jupytext --to ipynb demo_notebook.md

```py

**Primary Purpose:** Jupytext is designed to convert Jupyter notebooks into lighter, text-based formats like Markdown or Python scripts. It can sync these text files with the original notebooks, reflecting changes in both directions.

**Advantages:**

*   Facilitates better version control by converting notebooks to text formats.
*   Supports bidirectional synchronization, keeping the text file and notebook aligned.
*   Enhances collaboration and code review processes.

**Limitations:**

*   Loses the output data and interactive elements in the converted text format.
*   Managing two file formats (notebook and text) adds complexity to the workflow.

## 2\. nbstripout

![Photo by Enrico Mantegazza on Unsplash](img/9d0ea95f6797d49cd0465e0e35c5b73e.png)

Photo by [Enrico Mantegazza](https://unsplash.com/@limpido?utm_source=medium&utm_medium=referral) on [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)

**How it works:** nbstripout integrates with Git hooks to automatically strip output cells from notebooks when they are committed. It modifies the notebook’s JSON content, removing the output fields, thus reducing the file size and simplifying diffs.

### Example:

*Install nbstripout*

```

pip install nbstripout nbconvert

cd my_folder

nbstripout --install

```py

*The Git filters are now automatically applied*

When we diff the modified notebook the changes stand out clearly.

```

diff --git a/demo_notebook.ipynb b/demo_notebook.ipynb

index 13ce09f..4be3364 100644

--- a/demo_notebook.ipynb

+++ b/demo_notebook.ipynb

@@ -10,10 +10,10 @@

    "import numpy as npn",

    "n",

    "time = np.linspace(0, 10, 1000)n",

+   "plt.plot(time, np.sin(np.pi*time**2))n",

+   "plt.plot(time, np.sin(np.pi*time**2)*np.exp(-time))n",

    "plt.xlabel("时间")n",

    "plt.ylabel("振幅")n",

+   "plt.title("随时间变化的频率的信号")n",

+   "plt.title("随时间变化的频率和振幅的信号")n",

    "plt.show()"

    ]

}

```py

**Primary Purpose**: nbstripout is a tool for cleaning output data from notebooks before they are committed to version control. It helps in maintaining a cleaner Git history by only tracking changes in the code and markdown cells.

**Advantages:**

*   Reduces notebook file size, making it easier to handle in version control systems.
*   Simplifies diffs and merge conflicts by excluding output data.
*   Can be automated with Git hooks for ease of use.

**Limitations:**

*   Output data, including graphs and visualizations, are lost in the version control process.
*   Does not offer format conversion or enhance diff readability like Jupytext does.

## 3\. nbconvert

![Photo by Martin Martz on Unsplash](img/a734e3b4fd49f485bfa9689b58f7759a.png)

Photo by [Martin Martz](https://unsplash.com/@martz90?utm_source=medium&utm_medium=referral) on [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)

**How it works:** nbconvert is a utility tool provided by the Jupyter ecosystem that allows you to convert Jupyter notebooks into various other formats, including HTML, PDF, Markdown, and script files. It processes the notebook’s JSON structure and renders the cells (code, markdown, outputs) into the desired format. This is especially useful for generating a clean version of the notebook without execution outputs, which is more suitable for version control.

### Example:

*Install nbconvert*

```

pip install nbconvert

```py

*Convert a notebook to a Python script*

```

jupyter nbconvert --to script demo_notebook.ipynb

```py

*Convert a notebook to Markdown*

```

jupyter nbconvert --to markdown demo_notebook.ipynb

```

**主要用途：** nbconvert 用于将笔记本转换为各种静态格式，如 HTML、Markdown 或脚本。它是 Jupyter 生态系统的一部分，非常适合创建从笔记本生成的静态报告或文档。

**优点：**

+   提供广泛的格式转换，包括 PDF 和 HTML。

+   适用于生成用于分享或报告的笔记本的静态版本。

+   集成到 Jupyter 生态系统，提供无缝体验。

**局限性：**

+   转换后的文档是静态的，不提供笔记本那样的交互性。

+   不专门解决版本控制问题，如差异或合并。

* * *

## 选择正确工具的意见性指南

![由 JESHOOTS.COM 在 Unsplash 上拍摄的照片](img/d1698146d73639cef28ee3ce43accac1.png)

由 [JESHOOTS.COM](https://unsplash.com/@jeshoots?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 拍摄的照片

+   **为了增强版本控制：** 当主要需求是版本控制时，Jupytext 是最合适的选择，它提供基于文本的格式和差异比较的优势。

+   **为了干净的 Git 历史：** 如果主要目标是保持干净的 Git 历史，没有输出数据的杂乱，nbstripout 是理想的选择。

+   **用于文档转换：** 当需要将笔记本转换为不同的静态格式，如用于文档或演示时，nbconvert 是最佳选择。

总之，每个工具在 Jupyter 笔记本管理生态系统中都服务于特定的目的。您的选择取决于您的优先级是增强版本控制、维护干净的 Git 历史，还是将笔记本转换为报告和分享。

我希望这份指南已经为您提供了如何使用不同工具进行 Jupyter 笔记本有效版本控制的清晰和实用理解。祝您编码愉快！

## 参考资料

+   Jupytext: [`jupytext.readthedocs.io/en/latest/index.html`](https://jupytext.readthedocs.io/en/latest/index.html)

+   nbstripout: [`nbconvert.readthedocs.io/en/latest/index.html`](https://github.com/kynan/nbstripout)

+   nbconvert: [`nbconvert.readthedocs.io/en/latest/index.html`](https://nbconvert.readthedocs.io/en/latest/index.html)

## 免责声明

我与本文档中描述的任何工具都没有关联，也没有任何联系。我的见解和评估基于独立研究和个人经验。
