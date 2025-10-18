# 图表之战：饼图与排序的径向条形图

> 原文：[`towardsdatascience.com/chart-wars-pie-chart-vs-sorted-radial-bar-chart-1c1c2536852c`](https://towardsdatascience.com/chart-wars-pie-chart-vs-sorted-radial-bar-chart-1c1c2536852c)

### 快速成功数据科学

![排序的径向条形图（作者制）](img/7df6537e7edeeda54f4737d790b83272.png)

排序的径向条形图（作者制）

条形图可能是图表之王，但说实话，它们很无聊。一些流行的替代品，如饼图，也好不到哪里去。以下是一个饼图，显示了德国在 2023 年从哪里获得电力：

![2023 年德国电力来源饼图（作者来自维基百科）](img/c7a18bcc717d3b1851210b5266ce47d6.png)

2023 年德国电力来源饼图（作者来自[Wikipedia](https://en.wikipedia.org/wiki/Energy_in_Germany)）

这也很无聊。平面且静态。更糟糕的是，人类在通过*面积*进行区分方面并不擅长，这使得这个图表难以解析。

现在我们来尝试一个小技巧，叫做*排序的径向条形图*：

![2023 年德国电力来源径向条形图（作者来自维基百科）](img/38162bdd7bbd270ce963adcf7dffe650.png)

2023 年德国电力来源径向条形图（作者来自[Wikipedia](https://en.wikipedia.org/wiki/Energy_in_Germany)）

这个图表很吸引人，充满了动感。最大的和最小的扇形都吸引了人们的目光。你*想要*探索这个图表！

Python 的流行 Matplotlib 库通过在极坐标轴上绘制条形图来生成径向条形图。在这个*快速成功数据科学*项目中，我们将使用 Python、NumPy、pandas 和 Matplotlib 来生成德国能源来源的排序径向条形图。

* * *

## 涵盖的关键编程主题：

+   从 Python 字典创建 pandas DataFrame

+   对 pandas DataFrame 进行排序

+   使用 Matplotlib 绘制极坐标

* * *

## 代码

我们将首先重现之前的图形。接下来，我们将添加网格线以增加精度。然后我们将选择并突出显示一个条形，以引起对特定能源来源的注意。

### 导入库

首先导入以下库：

```py
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
```

### 准备 DataFrame

接下来，我们将将[开源](https://en.wikipedia.org/wiki/Wikipedia:Text_of_the_Creative_Commons_Attribution-ShareAlike_4.0_International_License)[维基百科数据](https://en.wikipedia.org/wiki/Energy_in_Germany)输入到一个 Python 字典中，然后将其转换为 pandas DataFrame。这里的关键步骤是应用 pandas 的`sort_values()`方法，因为排序后的值是制作排序径向条形图所必需的。

```py
# Dictionary of German energy sources 2023:
sources = {'Brown Coal': 17.7, 
            'Hard Coal': 8.3, 
            'Natural Gas': 10.5,
            'Wind': 32,
            'Solar': 12.2, 
            'Biomass': 9.7, 
            'Nuclear/other': 5.1, 
            'Hydro': 4.5}

# Create pandas DataFrame:
df = pd.DataFrame(sources.items(), 
                  columns=['Source', 
                           'Contribution Percent'])

# Sort the DataFrame:
df = df.sort_values(by='Contribution Percent')
df = df.reset_index(drop=True)

# Create a custom color list:
colors = ['blue', 'purple', 
          'black', 'green', 
          'orange', 'yellow', 
          'brown', 'skyblue']

# Add colors to DataFrame as a column:
df['Color'] = colors

df.head(10)
```

![德国能源来源 DataFrame（作者制）](img/036896bc5b19834395adbcf581bcb9c0.png)

德国能源来源 DataFrame（作者制）

### 绘制图表

普通条形图使用条形*高度*（y 值）和条形*位置*（x 值）的坐标。另一方面，*径向*条形图使用*极坐标*。x 值成为一个角度（称为*theta*），y 值成为一个*半径*，表示条形高度。

尽管径向条形图看起来很像饼图，但条形的*宽度*是*恒定*的，我们将使用以下方程来计算它：

`2 * np.pi / len(df.index)`

我们将 360 度（2π弧度）除以能量源的数量，该数量由 DataFrame 的索引表示。因此，径向条形图仍然依赖于条形*高度*来传达它们的值，而饼图依赖于每个*切片*的*面积*。这解决了解析问题。

为了使图表更吸引人，我们将省略轴网格，并在每个条形的顶部添加值注释。这样，图表将清楚地传达*相对*和*绝对*值。

这是带有注释的绘图代码：

```py
# Constants:
LOWER_LIMIT = 0  # Start bar at center
LABEL_PAD = 0.8  # Separate label from bar
FIG_SIZE = (8, 8)

# Set the figure:
plt.figure(figsize=FIG_SIZE)
ax = plt.subplot(polar=True)
plt.axis('off')

# Set height and width of bars:
heights = df['Contribution Percent']
width = 2 * np.pi / len(df.index)  # Note: 2pi radians = 360 degrees.

# Create a list of indexes and 
# calculate theta angle for a polar plot:
indexes = list(range(1, len(df.index)+1))
theta = [i * width for i in indexes]

# Create a radial bar plot:
bars = ax.bar(x=theta, 
              height=heights, 
              width=width, 
              bottom=LOWER_LIMIT,
              linewidth=1, 
              edgecolor='grey', 
              color=df.Color)

# Loop through parameters and 
# set bar labels to df column values:
for bar, theta, label1, label2 in zip(bars, 
                                      theta, 
                                      df['Source'], 
                                      df['Contribution Percent']):

    # Combine df column names into labels
    # (such as, "Biomass 9.7%"):
    label = f"{label1} {label2}%"

    # Orient labels based on semicircle location:
    # Convert to degrees:
    rotation = np.rad2deg(theta)

    # Rotate label based on position:
    if np.pi/2 <= theta < 3*np.pi/2:
        alignment = 'right'
        rotation = rotation + 180
    else: 
        alignment = 'left'

    # Add label text:
    ax.text(x=theta, 
            y=LOWER_LIMIT + bar.get_height() + LABEL_PAD,
            s=label, 
            ha=alignment, 
            va='center', 
            rotation=rotation, 
            rotation_mode='anchor')    

# Set the title:
ax.set_title('2023 German Energy Sources', 
             y=0.9)

# Cite the data source:
ax.text(x=0.40, 
        y=0.87, 
        s='Source: Wikipedia', 
        fontstyle='italic', 
        fontsize=10,
        transform=ax.transAxes);
```

![无轴网格的排序径向条形图（作者制）](img/90d2f7310c562bc4db77745743e2abc0.png)

无轴网格的排序径向条形图（作者制）

在这个例子中，所有标签都是黑色的。为了使*标签*颜色与*条形*颜色匹配，将`bar.get_facecolor()`方法传递给`ax.text()`方法的`color`参数，如下所示：

```py
 ax.text(x=theta, 
            y=LOWER_LIMIT + bar.get_height() + LABEL_PAD,
            s=label, 
            ha=alignment, 
            va='center', 
            rotation=rotation, 
            rotation_mode="anchor", 
            color=bar.get_facecolor()) 
```

现在标签和条形图颜色匹配，尽管牺牲了可读性：

![带有彩色标签的排序径向条形图（作者制）](img/74afd54c03d7bd6fcae3646893800572.png)

带有彩色标签的排序径向条形图（作者制）

将贡献百分比值添加到条形注释中，消除了对轴网格的需求，从而得到一个更干净的图表。在下一节中，我们将添加这些网格线以生成适合科学发表的图表。

### 添加网格线

要添加网格线，我们将对之前的绘图代码进行以下修改：

在图形设置块中打开绘图轴：`plt.axis('on')`

在代码末尾添加以下行：

关闭极坐标网格和度数标签：`ax.set_thetagrids([], labels=[])`

设置半径标签的位置：`ax.set_rlabel_position(15)`

现在，我们将看到以 5%的间隔显示的网格线，并以逆时针从 x 轴测量的 15 度角标注。

由于我们不再需要在标签中发布百分比值，我们将通过将`s=label1`传递给`ax.text()`方法来关闭它。

这是编辑后的绘图代码：

```py
# Constants:
LOWER_LIMIT = 0  # Start bar at center
LABEL_PAD = 0.8  # Separate label from bar
FIG_SIZE = (8, 8)

# Set the figure:
plt.figure(figsize=FIG_SIZE)
ax = plt.subplot(polar=True)
plt.axis('on')

# Set height and width of bars:
heights = df['Contribution Percent']
width = 2 * np.pi / len(df.index)  # Note: 2pi radians = 360 degrees.

# Create a list of indexes and 
# calculate theta angle for polar plot:
indexes = list(range(1, len(df.index)+1))
theta = [i * width for i in indexes]

# Create a radial bar plot:
bars = ax.bar(x=theta, 
              height=heights, 
              width=width, 
              bottom=LOWER_LIMIT,
              linewidth=1, 
              edgecolor='grey', 
              color=df.Color)

# Loop through parameters and 
# set bar labels to df column values:
for bar, theta, label1, label2 in zip(bars, 
                                      theta, 
                                      df['Source'], 
                                      df['Contribution Percent']):

    # Combine df column names into labels
    # (such as, "Biomass 9.7%"):
    label = f"{label1} {label2}%"

    # Orient labels based on semicircle location:
    rotation = np.rad2deg(theta)
    if np.pi/2 <= theta < 3*np.pi/2:
        alignment = 'right'
        rotation = rotation + 180
    else: 
        alignment = 'left'

    ax.text(x=theta, 
            y=LOWER_LIMIT + bar.get_height() + LABEL_PAD,
            s=label1, 
            ha=alignment, 
            va='center', 
            rotation=rotation, 
            rotation_mode='anchor')    

# Set the title and add text for the data source:
ax.set_title('2023 German Energy Sources', 
             y=0.9)
ax.text(x=0.40, 
        y=0.87, 
        s='Source: Wikipedia', 
        fontstyle='italic', 
        fontsize=10,
        transform=ax.transAxes);

# Set the background grid:
ax.set_thetagrids([], labels=[])

# Set the position of the radius labels:
ax.set_rlabel_position(15);
```

![显示背景网格的排序径向条形图（作者制）](img/dcb2e8f8d44a97d1168929354eb898ec.png)

显示背景网格的排序径向条形图（作者制）

当忙碌时，这种显示有助于比较圆周周围的条形高度。

### 突出显示特定条形

有时你想要将观众的注意力吸引到特定的数据点上。例如，德国使用多少天然气？

让我们通过将那个条形染成红色以突出显示天然气的使用，同时将其他条形染成灰色来强调。我们将创建一个`bar_colors`变量，使用`if`语句，然后将其传递给`ax.bar()`方法。以下是代码：

```py
# Constants:
LOWER_LIMIT = 0  
LABEL_PAD = 0.8
FIG_SIZE = (8, 8)

# Set the figure:
plt.figure(figsize=FIG_SIZE)
ax = plt.subplot(polar=True)
plt.axis('off')

# Set bar colors to highlight the Natural Gas source:
bar_colors = ['red' if source == 'Natural Gas' else
              'gray' for source in df.Source]

# Set height and width of bars:
heights = df['Contribution Percent']
width = 2 * np.pi / len(df.index)  # Note: 2pi radians = 360 degrees.

# Create a list of indexes and 
# calculate theta angle for polar plot:
indexes = list(range(1, len(df.index)+1))
theta = [i * width for i in indexes]

# Create a radial bar plot:
bars = ax.bar(x=theta, 
              height=heights, 
              width=width, 
              bottom=LOWER_LIMIT,
              linewidth=1, 
              edgecolor='white', 
              color=bar_colors)

# Loop through parameters and 
# set bar labels to df column values:
for bar, theta, label1, label2 in zip(bars, 
                                      theta, 
                                      df['Source'], 
                                      df['Contribution Percent']):

    # Combine df column names into labels
    # (such as, "Biomass 9.7%"):
    label = f"{label1} {label2}%"

    # Orient labels based on semicircle location:
    rotation = np.rad2deg(theta)
    if np.pi/2 <= theta < 3*np.pi/2:
        alignment = 'right'
        rotation = rotation + 180
    else: 
        alignment = 'left'

    ax.text(x=theta, 
            y=LOWER_LIMIT + bar.get_height() + LABEL_PAD,
            s=label, 
            ha=alignment, 
            va='center', 
            rotation=rotation, 
            rotation_mode='anchor')    

# Set the title and add text for the data source:
ax.set_title('2023 German Energy Sources', 
             y=0.9)
ax.text(x=0.40, 
        y=0.87, 
        s='Source: Wikipedia', 
        fontstyle='italic', 
        fontsize=10,
        transform=ax.transAxes);
```

![作者提供的带有新颜色方案的排序径向条形图](img/eab1ef7b763ae727abf1346c09e64b93.png)

作者提供的带有新颜色方案的排序径向条形图

为了增加强调效果，我们可以使用之前回顾过的代码，将“天然气”标签染成红色。

* * *

## 摘要

*排序径向条形图* 是一种引人入胜且有力的信息图表，比传统的条形图和饼图有更多的动态效果。它们比饼图更容易被人解析，因为，像条形图一样，它们依赖于 *长度* 而不是 *面积* 来传达数据值。它们确实 *提高了可视化标准*（抱歉用了这个俗语）。

Matplotlib 的`bar()`方法使用极坐标来生成径向条形图。条形宽度由一个角度代替，而条形高度由一个半径代替。

与饼图类似，径向条形图最适合有限数量的类别。你还想避免异常大或小的值。

* * *

## 感谢！

感谢阅读，并请关注我，未来将有更多 *快速成功数据科学* 项目分享。
