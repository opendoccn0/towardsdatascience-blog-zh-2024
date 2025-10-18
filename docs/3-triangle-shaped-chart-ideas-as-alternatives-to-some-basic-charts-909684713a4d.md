# 3 Triangle-Shaped Chart Ideas as Alternatives to Some Basic Charts

> 原文：[`towardsdatascience.com/3-triangle-shaped-chart-ideas-as-alternatives-to-some-basic-charts-909684713a4d`](https://towardsdatascience.com/3-triangle-shaped-chart-ideas-as-alternatives-to-some-basic-charts-909684713a4d)

许多图表通常由矩形或圆形形状组成，例如柱状图和饼图。这些图表很常见且很有用，因为它们不仅易于制作，而且大多数人知道如何阅读和理解它们。

尽管它们适合许多场合，但也有一些场景可能过于基础，例如创建信息图表或吸引人们的注意。可以应用不同的方法使图表看起来更有吸引力。其中之一是改变图表的形状。

![](img/64cf7a4a9d4c4f318960323fc15c24e1.png)![本文中的三角形图表示例。图片由作者提供。](img/5551b416a2b7034d7347cfbc6dba8624.png)

本文中的三角形图表示例。图片由作者提供。

本文旨在提供关于如何将三角形图表作为替代方案应用的想法和指南。这并不意味着它们可以替代原始图表。每种图表都有其优缺点，这取决于使用目的。

* * *

## 三角形图表

本文将解释总共三种三角形图表：

+   **三角形柱状图**

+   **金字塔图表**

+   **三元图表**

让我们开始吧…

### 1. 将柱状图中的矩形形状改为 ***一个三角形柱状图***

柱状图通常用于比较分类数据。图形上，它以矩形条的形式呈现，条的长短表示其类别的值。基于相同的概念，三角形柱状图可以使用三角形的高度来完成相同的事情。

接下来，让我们看看如何使用 Python 创建三角形柱状图。

**导入库**

我们将主要使用 Matplotlib 和 Seaborn 库中的函数进行数据可视化。

```py
import pandas as pd
import numpy as np

import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
from matplotlib.patches import Polygon
import seaborn as sns

%matplotlib inline
```

**获取数据**

本文将使用 Numpy 的 [随机函数](https://numpy.org/doc/2.0/reference/random/generated/numpy.random.randint.html) 生成随机数据。从下面的代码中，获得的数据包括三个类别，每个类别的六个月值。如果您想用其他数据集绘制图表，可以跳过此步骤。

```py
val1 = list(np.random.randint(10, 70, size=6))
val2 = list(np.random.randint(20, 90, size=6))
val3 = list(np.random.randint(15, 110, size=6))
val_all = val1 + val2 + val3
```

定义 x 轴上的位置以定位每个分类值。

```py
v1_xaxis = [i*3 for i in list(range(len(val1)))]
v2_xaxis = [i+0.8 for i in v1_xaxis]
v3_xaxis = [i+1.6 for i in v1_xaxis]
xaxis = v1_xaxis + v2_xaxis + v3_xaxis
```

接下来，使用 for 循环函数迭代绘制三角形。以下代码还展示了如何创建图例并标注 x 轴。

```py
plt.figure(figsize=(12.5,5))
sns.set_style('darkgrid')
ax = plt.gca()

color1 = ['darkorange']*6
color2 = ['orange']*6
color3 = ['lightyellow']*6 
color_list = color1 + color2 + color3

## plotting triangle bar chart
for y, x, c in zip(val_all, xaxis, color_list):
    tri = np.array([[x,0], [x+1,0], [x+0.5,y]])
    pol = Polygon(tri,color = c)
    ax.add_patch(pol)

## creating legend
lab1 = mpatches.Patch(color='darkorange', label='Category A')
lab2 = mpatches.Patch(color='orange', label='Category B')
lab3 = mpatches.Patch(color='lightyellow', label='Category C')
plt.legend(handles=[lab1, lab2, lab3])     

## annotate the values at the top of each triangle 
for x,y in zip(xaxis, val_all):
    plt.annotate(y, (x+0.36, y+3))

## label x-axis    
labels = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun']
plt.xticks(v3_xaxis, labels)
plt.yticks([])
ax.set_xlim(-0.5, 18)
ax.set_ylim(0, 125)
ax.grid(False)
plt.show()
```

哇哦！

![三角形柱状图 – 图片由作者提供。](img/18a0a930b7a62279c493a7dc02c58acc.png)

三角形柱状图 – 图片由作者提供。

为了比较，以下柱状图显示了完全相同的分类值。

![柱状图 – 图片由作者提供。](img/f0ada344880935b84df8c4dd985c73c6.png)

柱状图 – 图片由作者提供。

从结果中可以看出，三角形柱状图和柱状图都可以表达相同的数据。由于三角形可以指示方向，上下方向，这非常适合显示正负值或给出方向感。

* * *

### **2.** 使用**金字塔图**堆叠百分比

饼图始终是展示百分比的好选择。就像柱状图一样，这种圆形图形制作简单，易于理解。但并非只有这一种选择。如果我们把整个区域看作是一百个百分比，其他形状也可以使用。

接下来，让我们看看如何使用三角形面积来表示百分比的金字塔图。接下来，让我们看看如何创建这个图表。

首先定义变量和函数，从我们想要展示的百分比值（面积）中获得三个坐标。

```py
sqt3 = 3**0.5   ## √3 value
h = sqt3/2      ## triangle height
area = sqt3/4   ## triangle ara

def tri_coordi(pct):
    hy = (pct*area*sqt3)**0.5
    y = h - hy
    b =[(hy/sqt3)*-1, hy/sqt3]
    return [y, b[0], b[1]]
```

在本文中，金字塔图是通过将三角形层层叠加来创建的。它们使用相同顶点进行绘制。面积较大的三角形先绘制。我们想要展示的面积百分比必须减去位于其上的三角形面积。

从上一段中，如果我想展示由 15%、20%、25%和 40%组成的金字塔图，创建的三角形的百分比必须是 15%、35%和 60%。最后的 40%将在第一层区域中展示。这些数字可以根据需要修改。

```py
## percentages of the triangles
percent1 = 0.15
percent2 = 0.35
percent3 = 0.60

## get coordiantes
n1 = tri_coordi(percent1)
n2 = tri_coordi(percent2)
n3 = tri_coordi(percent3)
```

接下来，使用 Matplotlib 的[Polygon](https://matplotlib.org/stable/api/_as_gen/matplotlib.patches.Polygon.html)函数创建三角形。

```py
plt.figure(figsize=(9.5, 5))
sns.set_style('darkgrid')
ax = plt.gca()

s1 = np.array([[n1[1], n1[0]], [n1[2], n1[0]], [0,h]])
s2 = np.array([[n2[1], n2[0]], [n2[2], n2[0]], [0,h]])
s3 = np.array([[n3[1], n3[0]], [n3[2], n3[0]], [0,h]])
s_base = np.array([[-0.5,0], [0.5,0], [0,h]])   ## the base

pol1 = Polygon(s1,color = 'darkorange')
pol2 = Polygon(s2,color = 'orange')
pol3 = Polygon(s3,color = 'khaki')
pol_base = Polygon(s_base,color = 'lightyellow')

ax.add_patch(pol_base)
ax.add_patch(pol3)
ax.add_patch(pol2)
ax.add_patch(pol1)

ax.set_xlim(-0.9,0.9)
ax.set_ylim(-0.1,1)
ax.grid(False)

## annotate the values
list_h = [n1[0], n2[0], n3[0], 0]
val = ['15%', '20%', '25%', '40%']
text = ['Category A', 'Category B', 'Category C', 'Category D']
for txt, v, hi in zip(text, val, list_h):
    plt.annotate(txt + ' ' + v, (-0.11, hi + 0.05))

plt.xticks([])
plt.yticks([])
plt.show()
```

![金字塔图 - 作者图片](img/477bd49c710179c8e92b8c550fb51770.png)

金字塔图 – 作者图片

为了比较，下面的饼图包含相同的百分比。

![饼图 - 作者图片](img/20cc30705d338c86faa3be0769f8ac32.png)

饼图 – 作者图片

这里必须提到一个限制。虽然饼图是按圆的半径划分的，但金字塔图是按不同长度的线切割的。即使面积大小相同，顶部和底部的面积形状也不一样。从结果可以看出，15%面积的高度高于 25%面积。

这两种图表之间的另一个区别是组成部分的方向。如果需要显示序列，饼图可以按顺时针和逆时针方向定位类别，而金字塔图可以按上下方向表达类别。

如前所述，每个图表都有其优缺点。尽管金字塔图不能替代饼图，但如果目标是让读者关注垂直方向的关系，它仍然是有用的。

* * *

### **3.** 使用**三元图**处理三个变量

当涉及到处理三个连续变量时，三维图始终是一个主要选项。然而，这并不是唯一的选择。三元图是另一种使用[等边三角形](https://en.wikipedia.org/wiki/Equilateral_triangle)来展示三个变量数据的图表。

此图表在科学研究中很有用，例如化学和矿物学，用于表示三个成分。请注意，此图中显示的数据是三个变量的比率，它们的总和等于一。

**获取数据**

为了展示这里解释的方法可以应用于现实世界的数据集，我们将使用“首尔空气污染”数据集。该数据最初由首尔市政府提供，可以从[Kaggle](https://www.kaggle.com/datasets/bappekim/air-pollution-in-seoul)下载。此数据集在公共领域类型 1：归属下使用。

让我们导入数据集。

```py
df = pd.read_csv('<file locaion>/Measurement_summary.csv')
df.head()
```

![](img/aa3534e2d69e5ceae7c917b887a8390e.png)

我们从韩国首尔 25 个区的 2017 年至 2019 年期间获得了空气污染物数据，如 SO2、NO2、CO 和 O3。下一步是选择空气污染物、区域编号和时间段。

本文将绘制 SO2、NO2 和 O3 之间的比率图。CO 值将用于将颜色映射到值。如果您想使用其他标准，以下代码可以进行修改。

```py
df_s = df[['Measurement date', 'Station code',
           'SO2', 'NO2', 'O3', 'CO']]
df_s = df_s[(df_s['Station code']==101) &amp; (df_s['CO'] > 0)]
df_s['Date'] = pd.to_datetime(df_s['Measurement date'])
df_s = df_s[(df_s['Date'].dt.time >= pd.to_datetime('09:00:00').time()) &amp; 
            (df_s['Date'].dt.time <= pd.to_datetime('16:00:00').time())]
df_s.head()
```

![](img/d2dab624fe8d72b0eefd22d2d40579e4.png)

现在我们已经完成了数据集，Plotly 的[scatter_ternary](https://plotly.com/python-api-reference/generated/plotly.express.scatter_ternary)函数可以帮助我们仅用几行代码创建三元图。使用 Plotly 的一个优点是创建的图表是交互式的。

```py
import plotly.express as px
fig = px.scatter_ternary(df_s, a="SO2", b="NO2", c="O3",
                         color="CO", range_color =(0,3),
                         color_continuous_scale='viridis', opacity= 0.95)

fig.update_traces(marker_size = 13.2)
fig.update_layout(width=900, height=600)
fig.show()
```

Voilà!!

![三元图 - 图片由作者提供](img/37a9cb445b9ed1d7752ab487740f9b8e.png)

三元图 – 图片由作者提供。

下面的三维散点图中显示了相同的数据集，以进行比较。

![3D 散点图 - 图片由作者提供](img/c1513b541888ac8a2391e5f8164eea37.png)

3D 散点图 – 图片由作者提供。

从结果来看，三元图可以显示三个变量的数据，包括一个额外的变量用于映射颜色。顺便说一下，请注意，三元图中的数据是三个变量的比率，它们的总和等于一。它们不是实际的数量。这可以被认为是使用此图表的限制。

* * *

### **关键要点**

改变基本图表的形状可以是创建吸引人结果的好选择。本文展示了三角形图表的想法，作为柱状图、饼图和一些三维图的替代方案。然而，这并不意味着它们可以替代其他图表。

每种数据可视化都有其优缺点，这取决于各种因素和使用的目的。

我相当确信还有其他图表也可以作为替代方案。这里展示的想法只是其中的一些例子。如果您有任何建议，请随时留言。我会很高兴阅读。

感谢阅读。

* * *

这些是关于数据可视化的其他文章，你可能觉得很有趣。

+   使用 Python 进行多时间序列数据可视化的 8 种方法([链接](https://towardsdatascience.com/8-visualizations-with-python-to-handle-multiple-time-series-data-19b5b2e66dd0))

+   数据可视化速查表：基本机器学习算法([链接](https://medium.com/towards-data-science/data-visualization-cheat-sheet-for-basic-machine-learning-algorithms-770c8e61729d))

+   9 种比条形图更能吸引注意力的可视化方式([链接](https://towardsdatascience.com/9-visualizations-that-catch-more-attention-than-a-bar-chart-72d3aeb2e091))

+   9 种可视化方式，用于展示比例或百分比而不是饼图([链接](https://towardsdatascience.com/9-visualizations-to-show-proportions-or-percentages-instead-of-a-pie-chart-4e8d81617451))

* * *

### **参考文献**

+   열린데이터광장 메인. 서울열린데이터광장. [`data.seoul.go.kr`](https://data.seoul.go.kr)

+   首尔市政府. (2021, 五月). 韩国首尔空气污染测量信息. 从[`www.kaggle.com/datasets/bappekim/air-pollution-in-seoul`](https://www.kaggle.com/datasets/bappekim/air-pollution-in-seoul)于 2022 年 4 月 24 日检索。

+   维基媒体基金会. (2024, 七月 28 日). *三元图*. 维基百科. [`en.wikipedia.org/wiki/Ternary_plot`](https://en.wikipedia.org/wiki/Ternary_plot)
