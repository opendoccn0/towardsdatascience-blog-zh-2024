# 介绍 Seaborn 对象

> 原文：[`towardsdatascience.com/introducing-seaborn-objects-aa40406acf3d`](https://towardsdatascience.com/introducing-seaborn-objects-aa40406acf3d)

### 快速成功数据科学

![一个环来绘制所有（由 Dall-E2 提供）](img/fdea1bf534de4400eb6e2bfe778351a3.png)

一个环来绘制所有（由 Dall-E2 提供）

你已经开始使用新的 *Seaborn 对象系统*来用 Python 绘图了吗？你绝对应该这样做；这是一件美妙的事情。

引入于 2022 年晚些时候，新系统基于**图形语法**范式，该范式为 *Tableau* 和 R 的 *ggplot2* 提供动力。这使得它更加灵活、模块化且直观。使用 Python 绘图从未如此之好。

在这个**快速成功数据科学**项目中，你将获得关于新系统基础知识的快速入门教程。你还将获得从 Seaborn 对象官方文档中编译的几个有用的速查表。

* * *

## 安装库

我们将使用以下开源库来完成这个项目：[pandas](https://pandas.pydata.org/pandas-docs/stable/getting_started/install.html)，[Matplotlib](https://matplotlib.org/stable/users/installing/index.html)，和 [seaborn](https://seaborn.pydata.org/installing.html)。你可以在每个超链接中找到安装说明。我建议在[虚拟环境](https://docs.python.org/3/library/venv.html)中安装这些库，或者如果你是 Ana[conda](https://www.geeksforgeeks.org/set-up-virtual-environment-for-python-using-anaconda/) 用户，在为该项目专设的 conda 环境中安装。

* * *

## 新的 Seaborn 对象接口

Seaborn 的目标始终是使 Matplotlib——Python 的主要绘图库——更容易使用，并且看起来更美观。作为其中的一部分，Seaborn 依赖于**声明式**绘图，其中大部分绘图代码都被抽象化。

新系统设计得更加直观，并且对复杂的 Matplotlib 语法依赖更少。图表是**递增地**构建的，使用可互换的标记类型。这减少了你需要记住的事物数量，同时允许逻辑上可重复的工作流程。

### 一切从 `Plot()` 开始

使用**模块化**方法意味着你不需要记住一打或更多的方法名称——比如 `barplot()` 或 `scatterplot()`——来构建图表。现在每个图表都是通过单个 `Plot()` 类来启动的。

![谁还需要所有那些旧的绘图方法？（作者）](img/01bf9b8f11bf952691a218484bf86817.png)

谁还需要所有那些旧的绘图方法？（作者）

`Plot()` 类为你的图形设置空白画布。输入以下代码查看示例（使用 JupyterLab 展示）：

```py
import seaborn.objects as so
so.Plot()
```

![不带参数调用 Plot() 会得到一个空图（作者）](img/0bbcec019968a184e8d2b7bb0eff68a6.png)

不带参数调用 `Plot()` 会得到一个空图（作者）

在这一点上，我们没有任何数据，所以让我们使用 Seaborn 内置的开源 *[tips](https://www.kaggle.com/datasets/ranjeetjain3/seaborn-tips-dataset)* 数据集，该数据集记录了餐厅数据，如总账单、小费金额、星期几、聚会人数等。以下是将其作为 pandas 数据框加载的方法：

```py
import pandas as pd
import seaborn as sns

# Load the tips dataset:
tips = sns.load_dataset('tips')

tips.head(3)
```

![tips 数据框的头部（作者提供）](img/2e19e0357ab2ca67d5fcf609711a64e1.png)

tips 数据框的头部（作者提供）

现在我们可以将 `Plot()` 指向数据，并为 x 轴和 y 轴分配值。正如你所期望的，Seaborn 对象接口，就像 Seaborn 一样，与 pandas 数据框配合得非常好。

```py
so.Plot(data=tips, x="total_bill", y="tip")
```

![空图现在知道数据集（作者提供）](img/db886c4ef133a2d9cf7adf2474795dbb.png)

空图现在知道数据集（作者提供）

这并不比之前的图表好多少，但请注意 x 轴和 y 轴。图表“知道”底层数据。现在我们只需要通过指定一个 `mark` 来告知 `Plot()` 我们想要的图表类型。这比调用特定于图表类型的专用方法更直观。

```py
fig = so.Plot(data=tips, x='total_bill', y='tip').add(so.Dot(), color='sex')
# fig.show() 
```

![Seaborn 对象散点图（作者提供）](img/0964db09bf03b3b32d1968ee6e3a3712.png)

Seaborn 对象散点图（作者提供）

在这里，我们通过首先调用 `Plot()` 来初始化它，然后通过调用 `Dot()` 来添加点标记来逐步构建图表。由于直观上点与散点图一起使用，这产生了一个散点图！

到目前为止，你已经使用了构建新系统图表的基本（和*必需的*）语法：

1.  调用 `Plot()`，

1.  分配 `data` 参数，

1.  分配坐标参数（例如 `x` 和/或 `y`），

1.  调用 `add()` 方法向图表添加一个层，

1.  在 `add()` 方法内部调用一个方法来指定标记/绘图类型。

这是它最基本的形式：

```py
so.Plot(data=tips, x='total_bill', y='tip').add(so.Dot())
```

注意，虽然你必须向 `add()` 方法传递*一些*标记，但它不必是 `Dot()`。我们很快就会看看其他选项。

### Plot() 方法

`Plot()` 类包含十几种方法，允许您添加标记、缩放数据、创建分面或配对子图、控制图尺寸、在子图之间共享标签、保存绘图等。以下是从 [官方文档](https://seaborn.pydata.org/tutorial/objects_interface.html) 中总结的表格。

![Plot() 类方法的速查表（作者来自 Seaborn 文档）](img/e741ebb52ab697a5910249c03a600db9.png)

Plot() 类方法的速查表（作者来自 Seaborn [文档](https://seaborn.pydata.org/generated/seaborn.objects.Plot.html)）

这些方法被称为使用点表示法。以下是完整的语法（假设在导入时没有使用别名）：

`seaborn.objects.Plot.add()`

### 使用括号提高可读性

使用 Seaborn 对象，我们通过使用点符号链式调用多个方法来构建图表。这可能会导致代码变得难以阅读。为了缓解这个问题，最好将绘图代码用括号括起来。这样，我们可以在单独的一行上调用每个新方法。以下是一个添加回归线和标题的示例：

```py
fig = (so.Plot(data=tips, x='total_bill', y='tip')
       .add(so.Dot(), color='sex')
       .add(so.Line(color='red'), so.PolyFit())
       .label(title='Tips vs. Bill'))

fig.show() 
```

![示例图片](img/e065efa5dbd85c46b249f93edfc66eb3.png)

我们通过再次调用 `add()` 方法并使用 `Line()` 和 `PolyFit()` 类来添加回归线。然后我们使用 `Plot()` 类的 `label()` 方法添加标题。通过将整个绘图代码用括号括起来，每个类和方法调用都可以显示在一行上，这使得它们很容易找到。

> **注意：**如果你熟悉 Seaborn，那么你知道“旧”系统的 `regplot()` 方法会自动将 95% 置信区间添加到回归线上（见 *[声明式与命令式绘图](https://medium.com/towards-data-science/declarative-vs-imperative-plotting-3ee9952d6bf3)*）。这个特性在新系统中尚未实现，所以并不是所有东西都更好！

### Seaborn 对象系统类

新系统包括二十多个用于创建图表、添加标记类型、绘制误差条和范围、添加文本、聚合值、移动过载点等的类。这些内容总结在下表中的 [官方文档](https://seaborn.pydata.org/generated/seaborn.objects.Plot.html#seaborn.objects.Plot) 中。

![Seaborn 对象系统类速查表（作者来自 Seaborn 文档）](img/8d8d9f51d6b15b93636eef937218df50.png)

Seaborn 对象系统类速查表（作者来自 Seaborn [文档](https://seaborn.pydata.org/generated/seaborn.objects.Plot.html#seaborn.objects.Plot)）

要获取更多详细信息并查看示例图表，请访问 [文档](https://seaborn.pydata.org/generated/seaborn.objects.Dot.html#)。有关标记类型样式的详细信息，请参阅“[标记对象的属性](https://seaborn.pydata.org/tutorial/properties.html)”。 

### 创建分面网格

新系统在准备多面板图表方面非常出色，如分面网格和配对图。*分面网格*是一个多图网格。它允许你通过具有可比数据范围的图表列来子集数据并比较（可视化）子集。

要使用 Seaborn 对象创建分面网格，你使用 `Plot()` 类的方法，如下所示：

```py
fig = (so.Plot(tips, 'total_bill', 'tip')
       .add(so.Dot(), color='sex')        
       .add(so.Line(color='red'), so.PolyFit()))

fig.facet("sex")
```

![分面网格（作者绘制）](img/4209612fe1820b5cec521a03b9b170c6.png)

分面网格（作者绘制）

我们现在已经“拆分”了之前的图表，使得男性和女性的数据点不再混杂在一起。这使得我们可以更容易地看到每个条件数据集中的趋势和限制。

与任何声明性绘图系统一样，Seaborn 对象旨在抽象出制作常见图表所需的大部分开销，但这可能导致一些灵活性的损失。此外，该系统仍在开发中。这意味着一些任务在旧系统中可能并不那么直接。

例如，要在面板网格顶部添加一个“超级”标题，你必须依赖 Matplotlib 的`pyplot`模块。首先，你导入它并使用它来实例化图形（`fig`），然后调用旧的`suptitle()`方法来输入标题。

之后，你使用新`Plot()`类的`on(fig)`方法将数据“发布”到图形上。以下是它的样子：

```py
import matplotlib.pyplot as plt

fig = plt.Figure(figsize=(5, 6))
fig.suptitle("Tips vs. Total Bill by Gender")

(
    so.Plot(tips, 'total_bill', 'tip')
           .add(so.Dot(), color='sex')  
           .add(so.Line(color='red'), so.PolyFit())
           .facet(col='sex')
           .on(fig)
) 
```

![带有超级标题的面板网格（作者制）](img/5ed9ebd3bf576eae171f12b9ca078052.png)

带有超级标题的面板网格（作者制）

### 创建成对图

*成对图*，也称为*散点图矩阵*，是一种数据可视化技术，用于比较数据集中多个变量之间的*成对关系*。

要使用 Seaborn 对象创建成对图，你需要使用`Plot()`指定数据集和 y 轴的值，然后调用`pair()`方法来选择 DataFrame 中的 x 轴列，然后使用`add()`方法指定标记类型，以及你是否想根据列中的值着色标记。以下是一个示例：

```py
(
    so.Plot(tips, y='tip')
    .pair(x=['total_bill', 'size', 'sex'])
    .add(so.Dots(), color='sex')
)
```

![成对图（作者制）](img/b0e8fd803b0b4ff54c4c828d9355f956.png)

成对图（作者制）

注意，我使用`Dots()`而不是`Dot()`作为标记。目标是自动使用空心点来提高过度标记点的可读性。

### 柱和计数

如果你正在对“小费”数据集进行探索性分析，你可能想知道男性和女性客户的细分情况。这是`Count()`和`Bar()`类的工作。再次注意，使用包含括号可以让你以最大可读性结构化代码：

```py
(
so.Plot(tips, x='sex')
    .add(so.Bar(), 
         so.Count(), 
         color='sex')
)
```

![柱状图（作者制）](img/902d91b1d7fa43f9784dca1246798671.png)

柱状图（作者制）

数据集中似乎男性的数量几乎是女性的两倍。

* * *

## 摘要

正如 Seaborn 使 Matplotlib 变得更好一样，Seaborn 对象系统改进了 Seaborn。最大的变化之一是用`Plot()`类替换了之前的绘图方法，该类作为“统治一切的一环”。现在每个图形都是使用`Plot()`初始化的。

以前，每种图表类型都有一个专用方法，例如`sns.barplot()`用于柱状图和`sns.scatterplot()`用于散点图。为了叠加更多信息，你通常需要另一个类似的方法，如`sns.regplot()`（用于回归线）。这使得声明性地构建更复杂的图表变得困难。

使用 Seaborn 对象的模块化方法，你现在可以使用直观的方法，如`add()`，来叠加名为点、线和柱的直观标记。这种“图形语法”方法让你能够使用一致、逻辑的方法构建图表。

新系统旨在使用声明式绘图快速制作“标准化”的图表。对于更复杂的图表，你仍然需要依赖 Matplotlib 的命令式绘图（再次提醒，请参阅[声明式与命令式绘图](https://medium.com/towards-data-science/declarative-vs-imperative-plotting-3ee9952d6bf3)）。

最后，请注意，新系统尚未完全建成。引用 Seaborn 文档的话："新界面目前处于实验阶段且不完整。它足够稳定以供严肃使用，但确实存在一些粗糙的边缘和缺失的功能。"*

* * *

## 进一步阅读

以下是一些有助于理解 Seaborn 对象的附加参考：

[Anaconda: Seaborn 对象系统简介](https://www.anaconda.com/blog/an-introduction-to-the-seaborn-objects-system?utm_campaign=general-nurture&utm_medium=organic-social&utm_source=linkedin)

[Seaborn 版本 0.12.0 带有 ggplot2 类似界面](https://cmdlinetips.com/2022/10/seaborn-version-0-12-0-with-ggplot2-like-interface/)

[Seaborn 0.12: 对象界面和声明式图形的深入指南](https://towardsdatascience.com/seaborn-0-12-an-insightful-guide-to-the-objects-interface-and-declarative-graphics-65fa7a4e6577)

[Seaborn 对象系统快速入门](https://www.sharpsightlabs.com/blog/seaborn-objects-introduction/)

[Seaborn.objects 接口](https://seaborn.pydata.org/tutorial/objects_interface.html)

[图形语法](https://a.co/d/3y3Nojl)

* * *

## 谢谢！

感谢阅读，并请关注我，以获取未来更多快速成功的数据科学项目。
