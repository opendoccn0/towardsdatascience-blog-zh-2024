# 介绍四块瓷砖图和 Squaremap：将您的数据平方化

> 原文：[`towardsdatascience.com/introducing-the-quad-tile-chart-squaremap-squarify-your-data-20be336a1dd7`](https://towardsdatascience.com/introducing-the-quad-tile-chart-squaremap-squarify-your-data-20be336a1dd7)

![尼克·杰伦德（Nick Gerend）的四块瓷砖图和 Squaremap](img/7a2bed8ac45f06f29e4ea814ca8cb782.png)

尼克·杰伦德（Nick Gerend）的四块瓷砖图和 Squaremap

## 引言

在数据可视化中，可用的画布大小和形状始终是一个关键因素。这是一个我在另一篇最近的文章中讨论过的话题，我在那篇文章中使用了一个我称之为[水晶条形图](https://medium.com/towards-data-science/introducing-the-crystal-bar-chart-visualizing-sequential-differential-clustering-21faa4a3fed1)的图表，它采用双轴方法作为节省空间的一种手段。

> [**介绍水晶条形图：可视化顺序差异聚类**](https://towardsdatascience.com/introducing-the-crystal-bar-chart-visualizing-sequential-differential-clustering-21faa4a3fed1)

在这篇文章中，我将探讨我开发的一种无轴方法，该方法通过将容器以凸多边形或简单凹多边形的形式打包来可视化一组值，并尽可能多地用代码来填充这次探索，所以我希望它能为其他可能有用的技术和可视化提供有趣的教程。

到这篇文章结束时，我们将要实现的目标是考虑标准和非常规的容器形状（如下所示），并以一种优化可用空间、提供直观的大小比较以及将您的数据平方化的方式，在它们内部呈现一组相似形状的值！

![用于可视化的不同形状容器的示例画布](img/091f23a66b0c6b272c0cc942d0beb18a.png)

用于可视化的不同形状容器的示例画布

在我们深入探讨新的无轴方法之前，让我们回顾一些现有的基于轴和无轴方法，看看我们是否能找到一个好的竞争对手来衡量结果。例如，我将利用来自维基百科的一些信息，这些信息代表了前 20 种最快的动物速度¹。

### 基于轴的数据系列可视化

给定一个 y 轴来表示一个项目的值，很难与排序条形图竞争。让我们先绘制这个图表，然后使用我的[vizmath](https://github.com/nickgerend/vizmath)包绘制几个基于轴的图表。

**条形图**

```py
# https://en.wikipedia.org/wiki/Fastest_animals (as of 1/26/2024)
# 20 fastest animals (top speed, mph)

data = {
    'id' : [str(i) for i in range(1, 21)],
    'speed' : [242,200,105,100,100,95,92.5,88,80,79,
        75,67.85,61.06,60,56,55,55,55,50,50]
}

# Bar Chart (data is already sorted)
import matplotlib.pyplot as plt

plt.figure(figsize=(7, 1.5))
bars = plt.bar(range(1, 21), data['speed'], edgecolor='black',
    color='white', linewidth=1)
plt.xticks([])
plt.grid(False)
plt.show()
```

![（y 值轴）条形图，使用 Matplotlib 渲染](img/f093be5368a6500b59cd43813635fa93.png)

（y 值轴）条形图，使用 Matplotlib 渲染

**水晶条形图**

```py
from vizmath.crystal_bar_chart import crystals
import pandas as pd

# data: refer to the above

df = pd.DataFrame(data)
cbc = crystals(df, 'id', 'speed', height_range=5, width_override=5,
    rotation=90, offset=50, bottom_up=True)
cbc.cbc_plot(legend=False, alternate_color=True, color=False)
```

![(x 和 y 值轴) vizmath 水晶条形图（5 英里/小时内的聚类，宽度=5），使用 Matplotlib 渲染](img/c94bba7d06d315217cc67a9b8ca18725.png)

（x 和 y 值轴）vizmath 水晶条形图（5 英里/小时内的聚类，宽度=5），使用 Matplotlib 渲染

**蜜蜂群图**

```py
from vizmath.beeswarm import swarm
import pandas as pd

# data: refer to the above

df = pd.DataFrame(data)
diameter = 5
bs = swarm(df, 'id', 'speed', None, size_override=pi*(diameter/2)**2)
bs.beeswarm_plot(color=False)
```

![(x 值轴) vizmath 蜂群图（直径 = 5 英里/小时），使用 Matplotlib 渲染](img/5bf7ddff71a8a16c0b89d17640c659c0.png)

（x 值轴）vizmath 蜂群图（直径 = 5 英里/小时），使用 Matplotlib 渲染

这些方法中的每一种都提供了一种独特的方式来分析一组具有反映值大小的形状和位置的数据，同时还能提供对数据集密度分布的洞察。

现在让我们转向一些无轴示例，这些示例专注于具有相同值集的相对大小比较，并通过绘制一些半填充的气泡图来预览四块图表算法！

### 无轴数据系列可视化

对于无轴域，让我们包括一些单层树状图（如果你对[径向树状图](https://medium.com/towards-data-science/radial-treemaps-extending-treemaps-to-circular-mappings-7b47785191da)感兴趣的话可以查看文章！）然后是一些气泡图。

> [**径向树状图：将树状图扩展到圆形映射**](https://towardsdatascience.com/radial-treemaps-extending-treemaps-to-circular-mappings-7b47785191da)

**树状图（单层饼图、环形图和矩形图**）

```py
from vizmath.radial_treemap import rad_treemap as rt
import pandas as pd

# data: refer to the above

# Pie Treemap
df = pd.DataFrame(data)
o_rt = rt(df, ['speed'], 'speed', r1=0)
o_rt.plot_levels()

# Donut Treemap
df = pd.DataFrame(data)
o_rt = rt(df, ['speed'], 'speed')
o_rt.plot_levels()

# Treemap
df = pd.DataFrame(data)
o_rt = rt(df, ['speed'], 'speed', r1=0, r2=1,
    a1=0, a2=1, rectangular=True)
o_rt.plot_levels()
```

![vizmath 饼图树状图（左）、环形图树状图（中）和树状图（右），使用 Matplotlib 渲染](img/698defba46b3d17213edfff3e133c9bc.png)

vizmath 饼图树状图（左）、环形图树状图（中）和树状图（右），使用 Matplotlib 渲染

**气泡图（网格**）

```py
import numpy as np
import pandas as pd

# data: refer to the above

df = pd.DataFrame(data)

def grid_bubbles(values, size_by='area', rows=2, cols=10, buffer=0.1):
    fig, ax = plt.subplots(rows, cols, figsize=(7, 1.5))
    sorted_values = np.sort(values)[::-1]
    if size_by == 'area':
        sizes = np.sqrt(sorted_values) # account for radius input
    elif size_by == 'diameter':
        sizes = sorted_values # proportional to radius
    max_size = np.max(sizes)
    b = max_size*buffer
    max_size += b
    index = 0
    for i in range(rows):
        for j in range(cols):
            # radius input for Matplotlib's Circle
            circle = plt.Circle((0.5, 0.5), sizes[index]/max_size/2,
                color='black', fill=False, linewidth=2)
            ax[i, j].add_artist(circle)
            ax[i, j].set_xlim(0, 1)
            ax[i, j].set_ylim(0, 1)
            ax[i, j].axis('off')
            index += 1
    plt.tight_layout()
    plt.show()

grid_bubbles(data['speed'], size_by='area')
grid_bubbles(data['speed'], size_by='diameter')
```

![按面积（左）和直径（右）大小的气泡，使用 Matplotlib 渲染](img/2a7c6a2b041bb78742f9a3b5e80b8389.png)

按面积（左）和直径（右）大小的气泡，使用 Matplotlib 渲染

**气泡图（半填充，使用我的新四块图表算法**）

```py
from vizmath.quadtile_chart import polyquadtile as pq
import pandas as pd

# data: refer to the above

# size by area
df = pd.DataFrame(data)
df['speed'] = df['speed']/df['speed'].max()*3.5
o_pq = pq(df,'id','speed',buffer=0.0, collapse=True,
    constraints=[(2,1)], auto=False)
o_pq.polyquadtile_plot(show_constraints=True, poly_color='w',
    poly_line='black', squares_off=True, circles=True)
print(o_pq.multiplier)

#size by diameter
df = pd.DataFrame(data)
df['speed'] = df['speed']**2 # adjust for diameter proportions
df['speed'] = df['speed']/df['speed'].max()*3.5
o_pq = pq(df,'id','speed',buffer=0.0, collapse=True,
    constraints=[(2,1)], auto=False)
o_pq.polyquadtile_plot(show_constraints=True, poly_color='w',
    poly_line='black', squares_off=True, circles=True)
```

![vizmath 四块图表气泡图按面积（左）和直径（右）大小渲染，使用 Matplotlib](img/98cce3f8fcd6c7873fae9df3f965eb99.png)

vizmath 四块图表气泡图按面积（左）和直径（右）大小渲染，使用 Matplotlib

对于这些方法，位置变化在没有轴的情况下提供对值大小的直接参考，因此值形状、大小和布局对于收集数据洞察至关重要。以保留值表示之间空间的方式调整这些参数使得这些图表变得有用。

在基于轴的图表上可能分布得很远的值形状，可以用无轴图表并排放置，因此，根据数据和用例，无轴方法的可视化压缩可以相对于基于轴的方法具有显著的优势。

在上面的气泡图中，我还包括了按面积和直径的大小，因为尺寸机制往往会被忽视，但两种结果之间的差异可能很大！根据数据的性质和可视化的叙述背景，了解你的可视化工具中尺寸的依据始终是一个好主意，这样你可以做出明智的选择。

**基准案例（竞争对手**）

从上面的例子中可以看出，气泡图是我们最初的目标之一，即用相似形状、相应大小来表示一组值，以节省可用空间。

因此，一个（容器）紧密排列的气泡图将是我们用来衡量结果的竞争对手，但不幸的是，我找到的现有实现（如下所示）似乎只产生圆形布局，所以在研究不同容器形状时，我们不会有一个完美的比较案例。

```py
# circlify
import circlify
circles_circlify = circlify.circlify(data['speed'], show_enclosure=False)
circles = [c for c in circles_circlify]
max_radius = max(circle.r for circle in circles)
xlim = max(abs(circle.x) + max_radius for circle in circles)
ylim = max(abs(circle.y) + max_radius for circle in circles)
limit = max(xlim, ylim)
fig, axs = plt.subplots(figsize=(8, 8))
axs.axis('off')
plt.xlim(-limit, limit)
plt.ylim(-limit, limit)
for circle in circles:
    axs.add_patch(plt.Circle((circle.x, circle.y), circle.r,
        edgecolor='black', facecolor='white', linewidth=2))
plt.show()

# packcircles
import packcircles
circles_packcircles = packcircles.pack(data['speed'])
circles = [c for c in circles_packcircles]
# circles
max_radius = max(radius for (_, _, radius) in circles)
xlim = max(abs(x) + max_radius for (x, _, _) in circles)
ylim = max(abs(y) + max_radius for (_, y, _) in circles)
limit = max(xlim, ylim)
fig, axs = plt.subplots(figsize=(8, 8))
axs.axis('off')
plt.xlim(-limit, limit)
plt.ylim(-limit, limit)
for (x, y, radius) in circles:
    axs.add_patch(plt.Circle((x, y), radius,
        edgecolor='black', facecolor='white', linewidth=2))
plt.show()

# Tableau Public:
import pandas as pd
import os
df = pd.DataFrame(data)
df.to_csv(os.path.dirname(__file__) + '/circles.csv',
    encoding='utf-8', index=False)
# select packed bubbles -> Size by [Speed], [Id] on Detail
```

![circlify（左侧，按面积大小），packcircles（中间，按直径大小），Tableau Public（右侧，按面积大小）](img/8d8b8052e5d907eef3a989b4aa4cf761.png)

circlify（左侧，按面积大小），packcircles（中间，按直径大小），Tableau Public（右侧，按面积大小）

在选择了竞争对手之后，让我们看看紧密排列的气泡图是否可以独立存在，或者是否有另一种简单的形状可以被用于相对值比较，以满足我们的容器排列目标。让我们探索正方形的应用！

### 为什么选择 Squarify？

现在我们已经为研究紧密排列的正方形做好了准备，值得短暂地停下来问一问——既然存在紧密排列的圆形，为什么还要研究正方形呢？

紧密排列圆形在数据可视化中的普遍存在表明人们喜欢圆形，并且可以在不同的编程语言和软件中轻松找到各种紧密排列气泡图表的实现。事实上，我在创建四块图表后，首先用它来绘制圆形（如介绍中所示），所以这种吸引力是真实的！

但正方形呢？与其它可能的形状相比，紧密排列的正方形似乎无害，但找到一个可靠的紧密排列正方形图表实现却很困难。我想知道为什么……

让我们回顾一个简单的比较，看看我们会发现什么：

![1:2 面积和长度的正方形与圆形比例（每个形状的较短长度显示在左侧形状内）](img/2a6573156a71d17d2d598b9186b2834a.png)

正方形与圆形的面积和长度比例为 1:2（每个形状的较短长度显示在左侧形状内）

在上述使用 1:2 比例的情况下，两种形状似乎都没有提供比对方更直观的面积或长度比较基础，但圆形显然更柔和，而正方形则更尖锐。

话虽如此，我想要将正方形图表化的动机如下：

+   看起来并没有现成的紧密排列正方形的实现，因此很难知道它们在视觉上可能有多吸引人（作为紧密排列圆形的替代品），所以值得进行调查

+   在 Python 中，利用现有紧密排列圆形实现中的容器的能力普遍不足（所有实现似乎都只提供圆形布局，随着圆形数量的增加）

+   正方形的简单性表明，如果尝试对正方形进行排列，数学运算应该是直接的，因此可能能够快速实现概念验证

在提出追求平方化的动机之后，让我们转向我们平方包装努力的临界组件，即包装，看看正方形如何与圆竞争。

***

## 形状包装与容器包装

### 使用镶嵌

值得注意的是，对于调查目的，显然——正方形有边缘而圆没有。这个属性使得相似大小的正方形镶嵌成为可能，这可能是一个有用的概念，用于包装。

```py
import matplotlib.pyplot as plt
import matplotlib.patches as patches

# let's simulate square tessellation with shapes and void spaces
def diamond_tessellation(rows, cols):
    fig, ax = plt.subplots()
    ax.set_aspect('equal', adjustable='box')
    plt.axis('off')
    for row in range(rows):
        for col in range(cols):
            diamond = patches.Polygon([
                (col + 0.5, row), 
                (col + 1, row + 0.5), 
                (col + 0.5, row + 1), 
                (col, row + 0.5)
                ], edgecolor='grey', facecolor='whitesmoke')
            ax.add_patch(diamond)
    ax.set_xlim(0, cols)
    ax.set_ylim(0, rows)
    plt.show()

diamond_tessellation(2, 9)
```

![正方形镶嵌示例，使用 Matplotlib 渲染](img/7751681c8c14bb537ecda185f3518601.png)

正方形镶嵌示例，使用 Matplotlib 渲染

很遗憾，镶嵌当然不是一个通用的解决方案，因为假设数据集中的值是相同的或具有方便的比例并不实用，但无缝边缘的概念值得进一步探索，作为相对于圆的优势。

### 使用优化

优化方法似乎是一个值得考虑的下一步，作为比较所讨论的两个形状的机制，所以让我们关注一个尽可能均匀地应用于圆和正方形的简单目标函数，并审查结果。

首先，我们需要确定目标函数的成分。我们需要一个防止形状重叠的机制和一个试图将它们紧密包装的相反力。让我们详细说明每一个。

+   防止重叠（分开）——为了防止重叠，我们可以考虑形状的总重叠面积，并为完全包含在其他形状中的形状添加额外的惩罚，以鼓励较小形状的重叠预防。

+   鼓励包装（聚集）——为了鼓励包装，我们将简单地奖励将形状拉到共同感兴趣的点。

现在，让我们忽略容器，专注于形状包装，以观察每个形状的原始几何贡献。现在，我们已经确定了成分，让我们设置一些函数来实现它们。

```py
from shapely.geometry import Point, Polygon
from shapely.ops import unary_union

# Let's set up the pull force by adding up the distance from a point
# of interest to each shape's centroid
def calc_distance_from_point(shapes, shape_type, origin):
    penalty = 0
    ref_point = Point(origin)
    if shape_type == 'circle':
        for x, y, _ in shapes:
            centroid = Point(x, y)
            penalty += centroid.distance(ref_point)
    elif shape_type == 'square':
        for x, y, side in shapes:
            centroid = Polygon([(x, y), (x + side, y),
                (x + side, y + side), (x, y + side)]).centroid
            penalty += centroid.distance(ref_point)
    return penalty

# Now let's set up the first push force, capturing whether or not a shape
# is contained within another and add up the number of times it occurs
def calc_containment(shapes, shape_type):
    penalty = 0
    shapely_shapes = []
    if shape_type == 'circle':
        shapely_shapes = [Point(x, y).buffer(r) 
            for x, y, r in shapes]
    elif shape_type == 'square':
        shapely_shapes = [Polygon([(x, y), (x + side, y),
            (x + side, y + side), (x, y + side)]) 
            for x, y, side in shapes]
    for i, shape1 in enumerate(shapely_shapes):
        for j, shape2 in enumerate(shapely_shapes):
            if i != j and shape1.contains(shape2):
                penalty += 1
    return penalty

# To complete the push force, let's calculate the total shape overlap area
def calc_overlap_area(shapes, shape_type):
    if shape_type == 'circle':
        shapely_shapes = [Point(s[0], s[1]).buffer(s[2]) 
            for s in shapes]
    elif shape_type == 'square':
        shapely_shapes = [Polygon([(s[0], s[1]), (s[0] + s[2], s[1]), 
            (s[0] + s[2], s[1] + s[2]), (s[0], s[1] + s[2])]) 
            for s in shapes]
    merged_area = unary_union(shapely_shapes).area
    individual_areas = sum(shape.area for shape in shapely_shapes)
    return abs(individual_areas - merged_area)

# Finally, let's combine the forces into an objective function
def objective_function(variables, shapes, shape_type, 
    origin=(0,0), prevent_overlap_factor=2):
    for i, shape in enumerate(shapes):
        shapes[i] = (variables[i*2], variables[i*2 + 1], shape[2])
    overlap_area = calc_overlap_area(shapes, shape_type)
    contained = calc_containment(shapes, shape_type)
    sum_distance = calc_distance_from_point(shapes, shape_type, origin)
    return overlap_area*prevent_overlap_factor*(1+contained)+sum_distance
```

对于目标函数，我选择将重叠区域乘以包含的形状数量，以集中推动惩罚，并添加一个权重“prevent_overlap_factor”来控制推动的水平。

我们的目标函数现在已经就位，所以让我们使用之前的示例数据来设置圆和正方形包装的优化程序。

```py
# previous example data:
data = {
    'id' : [str(i) for i in range(1, 21)],
    'speed' : [242,200,105,100,100,95,92.5,88,80,79,
        75,67.85,61.06,60,56,55,55,55,50,50]
}

# Let's establish a size windpw (multiplier) and a seed for repeatable 
# randomized positioning of the shapes

multiplier = 10
position_seed = 123

max_v = np.max(data['speed'])
np.random.seed(position_seed)

shapes = [(np.random.uniform(0, multiplier*1.5),
    np.random.uniform(0, multiplier*1.5),
    v/max_v*multiplier) for v in data['speed']]
```

接下来，让我们将圆和正方形的输入分开，并为优化方法添加一些边界条件。

```py
import numpy as np
import copy
from math import sqrt

# Let's create some copies to optimize for each shape
circles = copy.deepcopy(shapes)
squares = copy.deepcopy(shapes)

# To optimize the positions, let's flattent the coordinates
initial_positions = [val for s in shapes for val in s[:2]]

# Now let's calculate the bounds for each shape to pass to
# the optimization function
def calc_bounds(shapes, shape_type):
    total_area = 0
    if shape_type == 'circle':
        total_area = sum(np.pi * (r**2) for _, _, r in shapes)
    elif shape_type == 'square':
        total_area = sum(side**2 for _, _, side in shapes)
    estimated_side_length = sqrt(total_area)
    padding = estimated_side_length / 2
    lower_bound = 0 - padding
    upper_bound = estimated_side_length + padding
    return (lower_bound, upper_bound)

# Calculate bounds for circles and squares
bounds_circle = calc_bounds(circles, 'circle')
bounds_square = calc_bounds(squares, 'square')

# Apply the bounds to each shape for the optimization
bounds_circles = [(bounds_circle[0], bounds_circle[1]) 
    for _ in range(len(initial_positions))]
bounds_squares = [(bounds_square[0], bounds_square[1])
    for _ in range(len(initial_positions))]

# Let's use the bounds to set a collapse point for the pull force
origin_circle = (bounds_circle[1]-bounds_circle[0])/2+bounds_circle[0]
origin_square = (bounds_square[1]-bounds_square[0])/2+bounds_square[0]
origin_circles = (origin_circle, origin_circle)
origin_squares = (origin_square, origin_square)
```

最后，让我们设置一个绘图函数来可视化结果，并对每个形状运行优化。

```py
import matplotlib.pyplot as plt
import matplotlib.patches as patches
from math import inf
from scipy.optimize import minimize

# Let's create a plotting function to view the results
def plot_shapes(shapes, shape_type):
    fig, ax = plt.subplots()
    min_x, min_y, max_x, max_y = 0.,0.,0.,0.
    for s in shapes:
        if shape_type == 'circle':
            circle = patches.Circle((s[0], s[1]), s[2],
                facecolor='lightgrey', edgecolor='black')
            ax.add_patch(circle)
            min_x = min(min_x, s[0] - s[2])
            min_y = min(min_y, s[1] - s[2])
            max_x = max(max_x, s[0] + s[2])
            max_y = max(max_y, s[1] + s[2])
        elif shape_type == 'square':
            square = patches.Rectangle((s[0], s[1]), s[2], s[2],
                facecolor='lightgrey', edgecolor='black')
            ax.add_patch(square)
            min_x = min(min_x, s[0])
            min_y = min(min_y, s[1])
            max_x = max(max_x, s[0] + s[2])
            max_y = max(max_y, s[1] + s[2])
    padding = 1
    ax.set_xlim(min_x - padding, max_x + padding)
    ax.set_ylim(min_y - padding, max_y + padding)
    ax.set_aspect('equal', 'box')
    plt.show()

# Lastly, let's setup a callback function to monitor the iterations
def callback(i):
    global iteration
    iteration += 1
    print(f'Iteration {iteration}')

# Optimization run for circles:
iteration = 0
optimized_circles = minimize(objective_function, initial_positions,
    args=(circles, 'circle', origin_circles), method='L-BFGS-B',
    bounds=bounds_circles, callback=callback,
    options={'maxiter': 300, 'maxfun': inf, 'ftol': 0, 'gtol': 0})
packed_circles = [(optimized_circles.x[i*2],
    optimized_circles.x[i*2 + 1], circles[i][2])
    for i in range(len(circles))]
# plot_shapes(shapes, 'circle') # if you want to see the initial positions
plot_shapes(packed_circles, 'circle')

# Optimization run for squares:
iteration = 0
optimized_squares = minimize(objective_function, initial_positions,
    args=(squares, 'square', origin_squares), method='L-BFGS-B',
    bounds=bounds_squares, callback=callback,
    options={'maxiter': 300, 'maxfun': inf, 'ftol': 0, 'gtol': 0})
packed_squares = [(optimized_squares.x[i*2],
    optimized_squares.x[i*2 + 1], squares[i][2])
    for i in range(len(squares))]
# plot_shapes(shapes, 'square') # if you want to see the initial positions
plot_shapes(packed_squares, 'square')
```

在上述内容中，我在 scipy 的“minimize”函数中选择了“L-BFGS-B”方法，并将迭代次数设置为 300。控制初始位置的随机种子将影响结果，所以让我们看看 3 个不同种子对两种形状的影响。

![包装的圆（顶部）和正方形（底部），随机种子：1，12，123（左，中，右），使用 Matplotlib 渲染](img/142ef553dfb54bfd9e79ab72c3fa3f5d.png)

紧密排列的圆形（顶部）和正方形（底部），随机种子：1，12，123（左，中，右），使用 Matplotlib 渲染

在我的笔记本电脑上生成上述每个测试案例大约需要 5 分钟，因此这种方法的时间要求是一个令人不安的因素，需要考虑。由于已经漫长的等待时间缺乏实用性，因此在此阶段向目标函数添加容器重叠成本以审查容器装箱洞察似乎并不必要。

关于布局，圆形排列似乎更紧密，这可能是我们解释数据可视化中紧密排列的圆形比紧密排列的正方形更普遍的第一个证据。

但在我们放弃之前，让我们继续使用针对正方形定制的算法进行最终评估！

### 通过算法

上面的实验的关键要点是：

1.  基于简单目标函数创建一个通用优化实现来生成紧密排列的形状是可行的

1.  它真的很慢，并且没有配备处理大数据集的能力

1.  圆形排列看起来比正方形排列更紧密（至少在没有容器装箱的自由形式状态下）

很明显，我们需要一个专门的算法，它对大数据集有良好的性能，能够创建更具吸引力的正方形排列，并实现容器装箱。为了将这种方法与通用优化框架区分开来，我们需要利用正方形的特定特性，并调查潜在的装箱机会。

让我们从列出正方形的几个几何元素开始，以利用这些元素：

+   形状：四条等长的边围成四个直角，具有相对于观察窗口旋转以获得不同外观的能力

+   装箱：正方形之间无间隙、相邻的能力

+   布局：正方形的每一边，从 4 个可用角落中的 1 个开始，为相邻的正方形提供无限二维平面空间

在以下内容中，我将描述一个算法，该算法利用这些元素来实现一种新的可视化技术，我称之为四块瓷砖图（Quad-Tile Chart），并尝试理解紧密排列的正方形是否能够与紧密排列的圆形相媲美！

* * *

## 四块瓷砖图

### 灵感

几年前，有人提到紧密排列的气泡图几乎毫无价值。出于某种原因，这激发了我制作紧密排列的正方形图。

我着手构建第一个版本，并在 Tableau Public 可视化中测试了我所提出的方案，同时结合了一些其他技术。以下是一个摘录，展示了包含 Voronoi Treemaps 的（v1）四块瓷砖图，共有 18 个正方形（使用 D3.js 计算 Voronoi Treemaps）。

![示例：展示四块瓷砖图 v1（左上角），2022 年 2 月，由 Nick Gerend 创建，使用 Tableau Public 渲染](img/9d8305c0f14e480fd58de115630fdeb3.png)

示例：展示四块瓷砖图 v1（左上角），2022 年 2 月，由 Nick Gerend 创建，使用 Tableau Public 渲染

以下我将描述这个算法，随后是我在几天前再次开始使用它时采取的最终方法。

### （初始）算法 v1

我在 2022 年初的初始方法没有考虑容器。它只是尝试排列方形，从中心的最大方形开始，继续按列表排列，直到所有方形都围绕中心方形排列，最小的方形离中心最远。

技巧在于如何安排每个后续方形，以下是从绘制方形排列草图中得到的概念：

+   象限 – 经过调查，一个方形为分散后续方形提供了 4 个偏移平面。

+   自组织方形放置 – 将一个平面的潜在宽度与一个偏移平面的占用高度相关联，通过实现共享边界（作为段执行）来实现自组织。

+   轮换侧面 – 为了按大小均匀分布方形，在一个方形按所需顺序放置后轮换侧面（我默认为右上左下）。

+   定制化 – 此方法排除了值排序，但允许根据一组规则实现下一侧选择。

![Nick Gerend 的四方形图表布局](img/ddca019a600da6cc7635f9f1bec9698f.png)

Nick Gerend 的四方形图表布局

这是 v1 算法：

1.  从一组**正数**开始，并按降序排序，例如：9.4，7.4，1.5，0.2

1.  向值添加一个可选的**缓冲区**（例如 0.5）以填充每个方形周围的空隙。

1.  **设置第一个（最大的）方形**并为围绕中心方形的每个**象限**创建一个**段**的存储机制。

1.  将**初始段**设置为中央方形的边，每个象限一个。

1.  给定一个**侧面顺序**（默认为上、右、下、左），遍历每个侧面，放置越来越小的方形，每个象限的第一个方形与象限平面的原点对齐，位于每个象限初始段的起始位置。

1.  要在顶部（根据排序和放置标准按边调整）放置一个方形，**按最低的 y 值和最长的长度对段进行排序**，并在排序列表中找到的第一个段放置一个方形，其中方形的宽度 ≤ 段长度。

1.  当放置一个方形时，通过**调整段的起始位置和长度**，从段中移除该方形所占用的空间，并创建一个由放置的方形创建的**新段**。

1.  如果放置的方形的起始位置与象限平面的偏移边界（垂直于中心方形的轴）对齐，**扩展受影响段的长度**，从**相邻象限**到中心方形周围的自组织增长。

1.  根据所需的堆叠实现所需的**侧面选择**机制。

1.  使用 ***缓冲区*** 将正方形转换回 ***原始大小***，并以期望的旋转角度（默认为 45 度）旋转正方形

下面的图示显示了这种基于段的方案。每个段将要么是：

+   从其原始位置在某一方向上有效移动（如果正方形宽度等于段长度）

+   分为两部分（一部分假设放置的正方形宽度，另一部分是原始段，具有移动的起始位置和长度）

![Quad-Tile Chart v1 展示由 Nick Gerend 制作的段和正方形放置进展](img/4bf3b899ce1d72fd132291b78adf3722.png)

由 Nick Gerend 制作的展示段和正方形放置进展的四边形瓦片图 v1

为了好玩，我实现了几个侧面选择选项，包括一个接受多边形并尝试在超出周界时切换侧面的“约束”输入，鼓励在与多边形重叠的某些区域增长。

![vizmath 四边形瓦片图 v1，包含 20、100 和 200 个随机大小的正方形和受多边形鼓励的增长（右侧）](img/321934481eb9b1f41e3a4bb40565a7b8.png)

vizmath 四边形瓦片图 v1，包含 20、100 和 200 个随机大小的正方形和受多边形鼓励的增长（右侧）

这引导我产生了第二个灵感。当我将四边形瓦片图 v1 整合到我的 vizmath 包中时，我开始思考是否可以用多边形输入做更多的事情。

在尝试了一些之后，我决定实现一个完全功能的容器装箱实现，将正方形整齐地放置在给定的多边形内，这会很有趣，于是从头开始彻底重写了算法！让我们来看看这个算法：四边形瓦片图 v2

### （最终）算法 v2

算法的第二个版本扩展了 v1 的某些核心元素，并使用类似象限-段的方法，进行了一些修改和一些新功能以适应容器装箱。

以下是 v2 的关键细节，使其变得特别：

+   桥接段（容器填充）

+   向后段扩展（“折叠”选项）

+   值乘数二分优化（容器装箱）

![Quad-Tile Chart v2 布局展示单个象限和段类型，由 Nick Gerend 制作](img/51c142b96b05e4d4bfbeeead413f2f29.png)

Quad-Tile Chart v2 布局展示单个象限和段类型，由 Nick Gerend 制作

这是 v2 算法：

1.  步骤 1-5 与 v1 相同，增加了 2 个 ***段属性***（段高度和段是否活跃），3 个 ***象限级属性***（最小地板和天花板以及整个象限是否已满），以及 ***放置正方形的属性***（左下角坐标和宽度）

1.  当迭代器（最初设置为 0）小于需要放置的正方形数量时，执行以下程序：

    +   定位 ***最后地板段***（LFS）：max(segments: {y=floor}, sort: {x})

    +   创建一个 ***排序后的段*** 列表：segments: {is active}，排序: {height, x}

    +   ***循环*** 通过排序后的段（以下称为“段”和循环迭代的“段”）并继续

1.  如果方格的 ***角*** 在 ***多边形*** 内，且方格的 {width} 和 {height} 适合在段内的 {width} 和 {height} 内，则方格将被 ***放置***，否则将段设置为 {not active}

1.  如果段的 {y} 值等于象限的 {floor}，则通过添加方格的 {width} 来更新 {floor}

1.  如果方格被放置，创建 1 或 2 个 ***新段***（根据方格宽度与段长度的比较）来替换当前段

1.  如果 ***折叠*** 被启用，执行以下程序：

    +   将段设置为新创建的段（NLS）中最左侧的段

    +   寻找 ***要扩展的段***：max(segments: {x + length=NLS.x}, {y=NLS.y}, 排序: {x})

    +   如果存在要扩展的段，则将 NLS.length 添加到其中并 ***删除 NLS***

    +   否则，寻找放置的 ***左侧方格***：max(squares: {x+w≤NLS.x}, {y≤NLS.y}, {y+x≥NLS.y}, 排序: {x})

    +   如果存在一个左方格（LS），检查是否存在一个 ***间隙***，通过检查 LS.x + LS.w < NLS.x

    +   如果如此，检查一个 ***被覆盖的段*** (CS)：max(segments: {y=LS.y}, {x<NLS.x}, 排序: {x})

    +   如果存在被覆盖的段，将其高度设置为方格宽度并寻找一个 ***合并段***：max(segments: {x+length+CS.length=NLS.x}, {y=NLS.y}, 排序: x)

    +   如果存在合并段，则通过添加方格宽度和 CS.length 来 ***扩展*** 其长度

    +   否则，如果 LS.x + LS.w > NLS.x – square width 则 ***调整*** NLS，使其 NLS.x = LS.x+LS.w 和 NLS.length = CS.length

1.  检查段是否等于 LFS，未放置，并且象限的底面不等于其顶面，如果是这样，则创建一个 ***桥梁段***，使用以下程序：

    +   更新 LFS.height 和象限的底面到象限的顶面

    +   检查在顶面是否存在一个 ***顶面段*** (CS)：max(segments: {y=ceiling}, 排序: x)

    +   如果如此，将其长度扩展到多边形边界

    +   否则，在 (segment.x, ceiling) 处创建一个 ***新段***，其长度设置为该点与多边形边界的距离

    +   最后，将所有段设置为 {is active} 并 ***退出循环***

1.  否则，如果方格已被 ***放置***，将方格添加到方格列表中并设置其属性，将象限设置为 {has room}，如果段是最后一个段，则将所有段设置为 {is active}，增加迭代器计数 1，设置下一侧，并退出循环

1.  否则，如果到达最后一个段，尝试使用以下程序添加更多桥梁段：

    +   检查一个 ***桥梁方格*** (BS)：first(squares: {x+w=LFS.x}, {y=LFS.y})

    +   如果存在，则设置 LFS.height = BS.x，增加象限底面计数 BS.w，并将象限顶面设置为底面

    +   检查一个 ***桥梁正方形段***：max(segments: {y=floor}, sort: x)

    +   如果存在，则将其长度扩展到多边形边界的长度

    +   否则，在 (BS.x+BS.w, floor) 处创建一个 _**新段**_，长度设置为该点与多边形边界的距离

    +   最后，将所有段设置为 {is active} 并 ***跳出循环***

    +   如果没有找到 BS，将象限设置为 {no room}，将所有段设置为 {is active}，设置下一个边，如果所有象限都没有空间，则将迭代器设置为需要放置的正方形数量（实际上 ***跳出外层 while 循环***）

1.  除了旋转所有象限到正确的方向外，重复 v1 的第 10 步

1.  如果选择 ***自动排列*** 选项（容器装箱），则执行 ***二分优化*** 来调整正方形的转换值（>0，≤1），使用 ***乘数*** 使得找到的最大乘数可以适应给定的多边形容器中的所有正方形，在设定的迭代次数内（确保选择所有正方形都适合的最新解决方案）

v2 算法显然需要更多的努力来适应容器装箱，相对于 v1 算法的自组织简单性，但这是值得的！让我们来看看 v2 的几个示例布局。

![vizmath Quad-Tile Chart v2 带有凸凹多边形容器，包含 100 个随机尺寸的正方形](img/6711b0367bdc4cdce8e902a32ce59b18.png)

vizmath Quad-Tile Chart v2 带有凸凹多边形容器，包含 100 个随机尺寸的正方形

我在上图包含了圆形轮廓作为参考，并启用了“折叠”功能。v2 的一个理论限制可能是多边形自身转向（这需要增强的段逻辑来考虑象限铺砖平面中的独特多边形间隙）。

接下来，让我们看看如何在 Python 中构建 Quad-Tile 图表。

### Python 实现

我在我的 [vizmath](https://pypi.org/project/vizmath/) 包中提供了 Quad-Tile Chart 算法 v1 和 v2 的 Python 实现，该包位于 PyPI。让我们使用介绍中的初始示例来分解更多选项，并从 v1 开始解释输入和输出：

```py
# Quad-Tile Chart v1
# pip install vizmath==0.0.22
from vizmath.quadtile_chart import quadtile as qt
import pandas as pd

data = {
    'id' : [str(i) for i in range(1, 21)],
    'speed' : [242,200,105,100,100,95,92.5,88,80,79,
        75,67.85,61.06,60,56,55,55,55,50,50]
}
df = pd.DataFrame(data)

# create a quadtile object
#   > df: DataFrame with 1 numerical column of data and an id field
#   > id_field: required identifier field (can be dummy values)
#   > value_field: required value column
#   > xo: x-axis origin
#   > yo: y-axis origin
#   > packing: packing method ('auto','inc','num','max','min')
#   > overflow: integer threshold for 'num','max','min' packing
#   > buffer: additive value for buffering a square's size
#   > rotate: degrees to rotate the chart by
#   > constraints: polygon to encourage growth inside the perimeter
#   > size_by: 'area' or 'width'
#   > poly_sort: enable/disable sorting polygon vertices (True, False)
qt_o_area = qt(df,'id','speed', size_by='area', buffer=0)
qt_o_width = qt(df,'id','speed', size_by='width', buffer=0)

# plot the charts (sized by area and width)
qt_o_area.quadtile_plot(color='quad', cw=0.75, opacity=.9)
qt_o_width.quadtile_plot(color='quad', cw=0.75, opacity=.9)
```

![vizmath Quad-Tile Chart v1 按面积（左）和宽度（右）大小](img/ffbb7cffa60790332e1a40da7190d69d.png)

vizmath Quad-Tile Chart v1 按面积（左）和宽度（右）大小

现在，让我们使用 v2：

```py
# Quad-Tile Chart v2
# pip install vizmath==0.0.22
from vizmath.quadtile_chart import polyquadtile as pqt
import pandas as pd

data = {
    'id' : [str(i) for i in range(1, 21)],
    'speed' : [242,200,105,100,100,95,92.5,88,80,79,
        75,67.85,61.06,60,56,55,55,55,50,50]
}
df = pd.DataFrame(data)

# create a quadtile object
#   > df: DataFrame with 1 numerical column of data and an id field
#   > id_field: required identifier field (can be dummy values)
#   > value_field: required value column
#   > xo: x-axis origin
#   > yo: y-axis origin
#   > buffer: additive value for buffering a square's size
#   > rotate: degrees to rotate the chart by
#   > sides: select sides to include ('top','right','bottom','left')
#   > collapse: enable/disable collapse (True, False)
#   > constraints: polygon container to pack
#   > xc: x-axis container offset value
#   > yc: y-axis container offset value
#   > size_by: 'area' or 'width'
#   > auto: enable/disable automatic packing (True, False)
#   > auto_max_iter: iterations for automatic packing
#   > auto_min_val: minimum multiplier for automatic packing
#   > auto_max_val: maximum multiplier for automatic packing
#   > poly_sort: enable/disable sorting polygon vertices (True, False)
pqt_o_area = pqt(df,'id','speed', size_by='area', buffer=0)
pqt_o_width = pqt(df,'id','speed', size_by='width', buffer=0)

# plot the charts (sized by area and width)
pqt_o_area.polyquadtile_plot(color='quad', cw=0.75, opacity=.9)
pqt_o_width.polyquadtile_plot(color='quad', cw=0.75, opacity=.9)
```

![vizmath Quad-Tile Chart v2 按面积（左）和宽度（右）大小](img/d340de4f4eccccf3e21e6c63c4c7561f.png)

vizmath Quad-Tile Chart v2 按面积（左）和宽度（右）大小

现在，让我们调查一些更多选项，从 v1 和 v2 的随机初始化开始：

```py
# let's test 1000 randomly sized squares:
from vizmath.quadtile_chart import quadtile as qt
from vizmath.quadtile_chart import polyquadtile as pqt

# Quad-Tile Chart v1 that's rotated (top left below)
qt_o1 = qt.random_quadtile(1000, rotate=45)
qt_o1.quadtile_plot(color='quad', cw=0.75, opacity=.9)

# Quad-Tile Chart v1 that's not rotated (top right below)
qt_o2 = qt.random_quadtile(1000, rotate=0)
qt_o2.quadtile_plot(color='quad', cw=0.75, opacity=.9)

# Quad-Tile Chart v2 with a square container (bottom left below)
poly = [(-10,-10),(-10,10),(10,10),(10,-10)] # polygon container
pqt_o1 = pqt.random_polyquadtile(1000, constraints=poly, buffer=0)
pqt_o1.polyquadtile_plot(color='quad', cw=0.75, opacity=.9)

# Quad-Tile Chart v2 with a rotated aspect ratio of 1:1 (middle below)
pqt_o2 = pqt.random_polyquadtile(1000, constraints=[(1,1)], buffer=0)
pqt_o2.polyquadtile_plot(color='quad', cw=0.75, opacity=.9)

# Quad-Tile Chart v2 with an aspect ratio of 1:1 (bottom right below)
pqt_o3 = pqt.random_polyquadtile(1000, constraints=[(1,1)],
    buffer=0, rotate=0)
pqt_o3.polyquadtile_plot(color='quad', cw=0.75, opacity=.9, circles=False)
```

![vizmath Quad-Tile v1（顶部行）和 v2（底部行）基本配置，包含 1000 个随机尺寸的正方形](img/7197da3f0164ac4fa57ea82841da66fa.png)

vizmath Quad-Tile v1（顶部行）和 v2（底部行）基本配置，包含 1000 个随机尺寸的正方形

上图显示了版本之间放置过程的细微差异（v1 版本选择最低 y 值和最长长度的段，v2 版本采用阶梯式方法）。v2 版本的随机初始化还将创建随机的凸多边形——谁知道你会得到什么！

```py
from vizmath.quadtile_chart import polyquadtile as pqt

pqt_o = pqt.random_polyquadtile(100, collapse=True)
pqt_o.polyquadtile_plot(color='quad', cw=0.75, opacity=.9, circles=True,
    show_constraints=True)

# keep executing for random containers with randomly sized squares
```

![vizmath Quad-Tile v2（折叠）带有 100 个随机尺寸的正方形和随机容器](img/fec69517ad55f6dd31e0a909c91a6228.png)

vizmath Quad-Tile v2（折叠）带有 100 个随机尺寸的正方形和随机容器

最后，请记住，我们可以使用质心以任何形状绘制，其尺寸与其父正方形的边界框相匹配。请参考介绍部分，仅针对半满的气泡图绘制圆形！

现在让我们回顾 Quad-Tile 图表算法的输出，该算法将正方形多边形和正方形质心分开。

正方形多边形输出：

+   项目 – 指定为“id”输入字段的传入标识符

+   a – 正方形的相对面积（不包括缓冲区）

+   w – 分配空间的宽度：正方形的宽度 + 缓冲区*2

+   x, y – 布局中一点的笛卡尔 2D 坐标

+   路径 – 一组有序的整数，描述包围多边形的路径，与每个（x，y）点在晶体条形图中的对应关系，对于每个晶体 ID 和面：1 到 N

```py
from vizmath.quadtile_chart import polyquadtile as pqt
import pandas as pd

# using the initial example data with no resizing (fit's in container):
data = {
    'id' : [str(i) for i in range(1, 21)],
    'speed' : [242,200,105,100,100,95,92.5,88,80,79,
        75,67.85,61.06,60,56,55,55,55,50,50]
}
poly = [(-1000,-1000),(-1000,1000),(1000,1000),
    (1000,-1000)] # big enough container (for explaining example output)
df = pd.DataFrame(data)
o_pq1 = pqt(df,'id','speed',buffer=5.0, collapse=True,
    constraints=poly, auto=False)
o_pq2 = pqt(df,'id','speed',buffer=5.0, collapse=True,
    constraints=poly, auto=False, size_by='width')

# size by area:
o_pq1.o_polyquadtile_chart.df[['id','item','a','w','x','y','path']].head()
# size by width:
o_pq2.o_polyquadtile_chart.df[['id','item','a','w','x','y','path']].head()
```

![vizmath Quad-Tile v2 输出（正方形多边形），按面积（左侧）和宽度（右侧）缩放](img/5f987952263fdc6492748063e9352687.png)

vizmath Quad-Tile v2 输出（正方形多边形），按面积（左侧）和宽度（右侧）缩放

正方形质心也可以提取出相同的属性，用“项目”替换“id”：

```py
# size by area:
o_pq1.o_polysquares.df[['id','a','w','x','y']].head()

# size by width:
o_pq2.o_polysquares.df[['id','a','w','x','y']].head()
```

![vizmath Quad-Tile v2 输出（正方形质心），按面积（左侧）和宽度（右侧）缩放](img/027161ea78b2107b080b6f6aae536bad.png)

vizmath Quad-Tile v2 输出（正方形质心），按面积（左侧）和宽度（右侧）缩放

现在让我们看看我们还能用 Quad-Tile 图表做什么。

### 可扩展性

让我们回顾一下我们利用画布布局的一些标准和非常规容器的原始目标。我们已经展示了如何容纳凸形和简单的凹多边形，下面是介绍中布局的填充，每个容器包含 100 个正方形，使用了一些不同的旋转。

![用各种角度包含 100 个随机尺寸正方形的 Quad-Tile 图表填充的画布区域](img/2d1ab00ad20ad9a2fa06fb314eea347a.png)

用各种角度包含 100 个随机尺寸正方形的 Quad-Tile 图表填充的画布区域

最常见的画布布局可能具有矩形容器，因此简单地传递所需的纵横比很有用。以下是一些通过改变宽度（同样可以调整高度）的示例：

```py
from vizmath.quadtile_chart import polyquadtile as pqt

aspect_ratio = (1,1) #(2,1) (3,1) (4,1)
pqt_o = pqt.random_polyquadtile(100, constraints=[aspect_ratio], 
    rotate=45, collapse=True, buffer=.02)
pqt_o.polyquadtile_plot(color='quad', cw=0.75, opacity=.9)
```

![vizmath Quad-Tile Chart v2 按纵横比，1:1（左上角），4:1（右上角），3:1（左下角），2:1（右下角）](img/50bb05ab2126a0edb8cf884151ab9526.png)

vizmath Quad-Tile 图表 v2，按宽高比，1:1（左上角），4:1（右上角），3:1（左下角），2:1（右下角）

可扩展性的另一个有趣方面是整合层次数据。现有方法的缺点包括：

+   嵌套的圆圈仅使用圆圈无法在每个层次上保持准确的相对面积（它们需要嵌套的径向或沃罗诺伊树形图）

+   树形图在顶层可能具有不规则尺寸（无论是矩形、径向还是沃罗诺伊）

Quad-Tile 图表可以优雅地解决第二个问题（就像圆圈可以一样），通过将层次结构的顶层捕获为相似形状，提供初始大小比较。

关于第一个问题，嵌套的 Quad-Tile 图表与嵌套的填充圆（如镶嵌部分所暗示的）处于相同的劣势，但它们提供了在树中保持准确面积的传统矩形树形图（或沃罗诺伊树形图）的替代方案。嵌套矩形树形图可能是可取的，因为可以使用父方形的边来进行更直观的子矩形比较。

这里有一些矩形树形图的示例，用于后续级别，嵌套在包含顶层的正方形 Quad-Tile 图表中。我将它们称为 ***Squaremaps***！

![vizmath Squaremaps，2 级（左侧和右侧），3 级（中间）](img/5c5ce34447a6904576d3ebc882b590fc.png)

vizmath Squaremaps，2 级（左侧和右侧），3 级（中间）

我在 vizmath 中为 Squaremaps 创建了以下实现（并且还增加了动态生成层次数据的能力！）：

```py
import pandas as pd
from vizmath.quadtile_chart import squaremap as sm

# generate a random square map
o_sm1 = sm.random_squaremap(num_levels=3, items_range=(2,4), 
    value_range=(1,1000), sig=0.8)
o_sm1.o_squaremap.plot_levels(level=3, fill='w')

# create a square map from hierachical data
data = [
    ['a1', 'b1', 'c1', 9.3],
    ['a1', 'b1', 'c2', 6.7],
    ['a1', 'b1', 'c3', 2.4],
    ['a1', 'b2', 'c1', 4.5],
    ['a1', 'b2', 'c2', 3.1],

    ['a2', 'b1', 'c1', 5.9],
    ['a2', 'b1', 'c2', 32.3],
    ['a2', 'b1', 'c3', 12.3],
    ['a2', 'b1', 'c4', 2.3],
    ['a2', 'b2', 'c1', 9.1],
    ['a2', 'b2', 'c2', 17.3],
    ['a2', 'b2', 'c3', 6.7],
    ['a2', 'b2', 'c4', 4.4],
    ['a2', 'b2', 'c5', 11.3],

    ['a3', 'b1', 'c1', 7.5],
    ['a3', 'b1', 'c2', 9.5],
    ['a3', 'b2', 'c3', 17.1],

    ['a4', 'b2', 'c1', 5.1],
    ['a4', 'b2', 'c2', 2.1],
    ['a4', 'b2', 'c3', 11.1],
    ['a4', 'b2', 'c4', 1.5]]
df = pd.DataFrame(data, columns = ['a', 'b', 'c', 'value'])
o_sm2 = sm(df, ['a','b','c'], 'value', constraints=[(1,1)], buffer=.2)
o_sm2.o_squaremap.plot_levels(level=3, fill='w')
```

![vizmath Squaremaps，随机生成（左侧），手动（右侧）](img/c7b67efe90e485b4aa9a9f38d2eff369.png)

vizmath Squaremaps，随机生成（左侧），手动（右侧）

* * *

### Tableau 公共实现

我在 Python 中演示了 Quad-Tile 图表，包括其层次扩展 Squaremap，下面我将展示如何在 Tableau Public（v 2023.3.1）中实现这两个功能！让我们从一个简单的 Squaremap 实现开始，然后过渡到一个更全面的交互式 Quad-Tile 图表构建。

**Squaremap 在 Tableau Public 中的实现**

对于更详细的说明，我的关于[径向树形图](https://towardsdatascience.com/radial-treemaps-extending-treemaps-to-circular-mappings-7b47785191da)的文章提供了一个更广泛的指南，用于创建一个交互式层次结构，它方便地使用了与 Squaremap 相同的绘图输出！现在，让我们生成一些随机输入，并准备好简单的 Tableau 示例的绘图输出数据。

```py
from vizmath.quadtile_chart import squaremap as sm

# Generate some random hierarchical data and create a Squaremap
o_sm = sm.random_squaremap(num_levels=3, num_top_level_items=120,
    items_range=(2,4), value_range=(1,10), sig=0.75, 
    collapse=True, buffer=0.05)
# Review an initial plot
o_sm.o_squaremap.plot_level(level=3)
# Preview of the output (drawing data)
o_sm.o_squaremap.df_rad_treemap.head(10)
# Set up the drawing object with data
o_sm.o_squaremap.o_rad_treemap.df = o_sm.o_squaremap.df_rad_treemap
# Rescale the data for leveraging map layers in Tableau
o_sm.o_squaremap.o_rad_treemap.dataframe_rescale(
    xmin=-5, xmax=5, ymin=-5, ymax=5)
# Write the data to csv
o_sm.o_squaremap.o_rad_treemap.dataframe_to_csv('squaremap')
```

![vizmath Squaremap & 输出](img/28c011b1e81d60fefdb0a081976acfd7.png)

vizmath Squaremap & 输出

使用 ***文本文件*** 选项将文件导入 Tableau，导航到 ***工作表 1***，并创建我们将用于绘制图表和图例的计算列：

> ***[树形图]***: MAKEPOINT([Y],[X])

首先，将 ***[treemap]*** 拖动到 ***Marks*** 下的 ***Detail*** 以生成第一个地图层，并通过在地图区域右键点击并选择 _**Background Layer**_s 来调整这些选项：

+   取消选择所有 ***Background Map Layers***（基础、土地覆盖等）

+   现在在地图区域右键点击并选择 ***Map Options***，取消选择所有选项

关闭 ***Background Layers*** 并继续以下步骤：

+   将 ***[Group]*** 拖动到 ***Marks*** 下的 ***Detail***

+   在 ***Marks*** 下拉菜单中选择 ***Polygon***（如果此时看起来很奇怪，请不要担心）

+   将 ***[Path]*** 拖动到 ***Marks*** 下的 ***Path***，然后右键点击现在的 ***SUM(Path)*** 并选择 ***Dimension***

+   将 ***[Value]*** 拖动到 ***Color*** 并重复上述过程将其转换为 ***Dimension***

+   在 ***Color*** 下选择 "编辑颜色…" 并使用以下选项进行配置：{反向，高级：(开始：0，结束：10)}

现在让我们为了乐趣再添加一层，以改变颜色：

+   将 ***[treemap]*** 拖入地图区域，将出现一个弹出窗口：***添加一个 Marks Layer*** – 将药丸拖放到这里以创建一个新的地图层

+   重复上述步骤，但现在使用 ***[Side]*** 作为 ***Color***

+   在 ***Color*** 下，选择黑色边框并将不透明度设置为 15%

您现在应该有一个看起来类似于下面的图表（但输入的随机化应该使您的图表独一无二！）。现在您可以通过 ***[Level]*** 进行过滤或设置任何适合您需求的交互。

![vizmath Squaremap 在 Tableau Public 中渲染](img/061b2b45606cdcb07f43cf8963914278.png)

vizmath Squaremap 在 Tableau Public 中渲染

希望您觉得这个 Squaremap 实现是一个探索您层次数据的实用起点！

**Tableau Public 中的 Quad-Tile Chart 实现**

现在，我们将关注更详细的 Quad-Tile Chart 实现，并在 Tableau Public 中创建一个交互式可视化。让我们从一些关于河流系统的维基百科数据开始，并将其保存到文件中。

```py
import pandas as pd

# Wikipedia list of river systems (top 50 as of 1/26/2024)
# https://en.wikipedia.org/wiki/List_of_river_systems_by_length
data = {
    'river' : [str(i) for i in range(1, 51)],
    'length_km' : [
        6650,6400,6300,6275,5539,5464,5410,4880,4700,4444,4400,4350,4241,
        4200,3969,3672,3650,3645,3610,3596,3380,3211,3185,3180,3078,3060,
        3058,3057,2989,2888,2809,2740,2720,2704,2620,2615,2570,2549,2513,
        2500,2490,2450,2428,2410,2348,2333,2292,2287,2273,2270],
    'length_m' : [
        4130,3976,3917,3902,3445,3395,3364,3030,2922,2763,2736,2705,2637,
        2611,2466,2282,2270,2266,2250,2236,2100,1995,1980,1976,1913,1901,
        1900,1900,1857,1795,1745.8,1703,1700,1690,1628,1625,1597,1584,
        1562,1553,1547,1522,1509,1498,1459,1450,1424,1421,1412,1410],
    'drainage_area_km2' : [
        3254555,7000000,1800000,2980000,2580000,745000,2990000,2582672,
        3680000,1855000,2490000,810000,1790000,2090000,712035,1061000,
        950000,1380000,960000,884000,1485200,63166,850000,610000,219000,
        324000,1030000,570000,473000,817000,404200,1330000,454000,1024000,
        534739,242259,1093000,900000,644000,270000,1547,1522,1509,1498,
        1459,1450,1424,1421,1412,1410],
    'Average_discharge_m3_s' : [
        2800,209000,30166,16792,18050,2571,12475,22000,41800,11400,15500,
        16000,10300,5589,19800,767,13598,8080,7160,856,31200,8400,6210,
        3300,703,3153,10100,82,3600,7130,13000,4880,1480,12037,1400,6000,
        2575,4300,3800,270000,1547,1522,1509,1498,1459,1450,1424,1421,
        1412,1410],
    'outflow' : [
        'Mediterranean','Atlantic Ocean','East China Sea','Gulf of Mexico',
        'Kara Sea','Bohai Sea','Gulf of Ob','Río de la Plata',
        'Atlantic Ocean','Sea of Okhotsk','Laptev Sea','South China Sea',
        'Beaufort Sea','Gulf of Guinea','Ganges','Southern Ocean',
        'Atlantic Ocean (Marajó Bay), Amazon Delta','Caspian Sea',
        'Arabian Sea','Persian Gulf','Amazon','Amazon','Bering Sea',
        'Atlantic Ocean','Aral Sea','Andaman Sea','Gulf of Saint Lawrence',
        'Gulf of Mexico','Yenisei','Black Sea','Andaman Sea',
        'Mozambique Channel','Lena','Bay of Bengal','Aral Sea','Amazon',
        'Hudson Bay','Paraná','East Siberian Sea','Paraguay','Ob','Irtysh',
        'Caspian Sea','Amazon','Mississippi','Gulf of California',
        'Laptev Sea','Black Sea','Lena','Congo'],
    'name': [
        'Nile–White Nile–Kagera–Nyabarongo–Mwogo–Rukarara',
        'Amazon–Ucayali–Tambo–Ene–Mantaro',
        'Yangtze–Jinsha–Tongtian–Dangqu (Chang Jiang)',
        'Mississippi–Missouri–Jefferson–Beaverhead–Red Rock–Hell Roaring',
        'Yenisey–Angara–Selenga–Ider','Yellow River (Huang He)','Ob–Irtysh',
        'Río de la Plata–Paraná–Rio Grande','Congo–Chambeshi (Zaïre)',
        'Amur–Argun–Kherlen (Heilong Jiang)','Lena','Mekong (Lancang Jiang)',
        'Mackenzie–Slave–Peace–Finlay','Niger','Brahmaputra–Yarlung Tsangpo',
        'Murray–Darling–Culgoa–Balonne–Condamine','Tocantins–Araguaia',
        'Volga','Indus–Sênggê Zangbo','Shatt al-Arab–Euphrates–Murat',
        'Madeira–Mamoré–Grande–Caine–Rocha','Purús','Yukon','São Francisco',
        'Syr Darya–Naryn','Salween (Nu Jiang)',
        'Saint Lawrence–Niagara–Detroit–Saint Clair–Saint 
        Marys–Saint Louis–North (Great Lakes)','Rio Grande','Lower Tunguska',
        f"Danube–Breg (Donau', Dunăre', Duna', Dunav', Dunaj)",
        f"Irrawaddy River–N'Mai River–Dulong River–Kelaoluo–Gada Qu",
        'Zambezi (Zambesi)','Vilyuy','Ganges–Hooghly–Padma (Ganga)',
        'Amu Darya–Panj','Japurá (Caquetá)','Nelson–Saskatchewan',
        'Paraguay (Rio Paraguay)','Kolyma','Pilcomayo','Upper Ob–Katun',
        'Ishim','Ural','Juruá','Arkansas','Colorado (western U.S.)',
        'Olenyok','Dnieper','Aldan','Ubangi–Uele']
}

df = pd.DataFrame(data)
df.to_csv('river_systems.csv')
```

我们将使用长度（公里）字段作为我们的目标进行平方化，稍后引入其他字段进行交互。对于容器，让我们使用三角形来体现河流主题（象征着河流的“三角洲”）并绘制一个预览。

```py
from vizmath.quadtile_chart import polyquadtile as pqt
from vizmath import functions as vf

# triangle container
poly = [(-2.75,-1.33),(0,3.33),(2.75,-1.33)]
# let's adjust it to get the squares as diamonds
poly = vf.rotate_polygon(poly,45)

# create a Quad-Tile Chart with collapse, sized by width
# while adjusting the continer position with xc and yc 
# to position the central square lower
o_pqt = pqt(df,'river','length_km', constraints=poly, collapse=True,
    rotate=45, buffer=.04, xc=-.18, yc=.18, size_by='width')

# preview plot
o_pqt.polyquadtile_plot(show_constraints=True)
```

![vizmath Quad-Tile Chart v2 被三角形容器包围，最大值以粗体轮廓显示](img/22ce1e6e52d6b194c942ec0b1b355bdf.png)

vizmath Quad-Tile Chart v2 被三角形容器包围，最大值以粗体轮廓显示

这看起来不错，所以让我们保存图表多边形和质心的输出数据，以便在 Tableau 中渲染层。我们还需要三角形的坐标来绘制容器，所以让我们打印出来以备后用。

```py
# Output files (rescale the data for leveraging map layers in Tableau)

# Quad-Tile Chart polygon output
o_pqt.o_polyquadtile_chart.dataframe_rescale(-3,3,-2,4)
o_pqt.o_polyquadtile_chart.df = pd.merge(
    o_pqt.o_polyquadtile_chart.df, df, left_on='item', right_on='river')
o_pqt.o_polyquadtile_chart.df = o_pqt.o_polyquadtile_chart.df[
    ['river','side','x','y','path','length_km','length_m',
    'drainage_area_km2','average_discharge_m3_s','outflow','name']]
o_pqt.o_polyquadtile_chart.dataframe_to_csv('quadtile')

# Quad-Tile Chart centroid output
o_pqt.o_polysquares.dataframe_rescale(-3,3,-2,4)
o_pqt.o_polysquares.df = pd.merge(
    o_pqt.o_polysquares.df, df, left_on='id', right_on='river')
o_pqt.o_polysquares.df = o_pqt.o_polysquares.df[
    ['river','side','x','y','length_km','length_m',
    'drainage_area_km2','average_discharge_m3_s','outflow','name']]
o_pqt.o_polysquares.dataframe_to_csv('quadtile_centroids')

# Triangle container coordinates
poly = o_pqt.constraints
rs_poly_yx = [(vf.rescale(y, -2, 4, -1, 1),
    vf.rescale(x, -3, 3, -1, 1)) for x,y in poly]
print(rs_poly_yx)
# results in:
# [(-0.691813852924281, -0.9166666666666669), 
# (0.8615194804090525, 0.0), 
# (-0.691813852924281, 0.9166666666666667)]
```

最后，让我们创建一个图例以启用更多交互。

```py
#%% legend plot
df_legend = df.groupby('outflow')['name'].count().reset_index()
o_pqt_legend = pqt(df_legend,'outflow','name', 
    constraints=[(4,1)], collapse=True,
    rotate=45, buffer=.1, size_by='width', sides=['top','right'])
o_pqt_legend.polyquadtile_plot(show_constraints=True)

#%% legend data
o_pqt_legend.o_polyquadtile_chart.dataframe_rescale(-2,6,-4,4)
o_pqt_legend.o_polyquadtile_chart.df = pd.merge(
    o_pqt_legend.o_polyquadtile_chart.df, df_legend, 
    left_on='item', right_on='outflow')
o_pqt_legend.o_polyquadtile_chart.df = o_pqt_legend.o_polyquadtile_chart.df[
    ['outflow','side','x','y','path','name']]
o_pqt_legend.o_polyquadtile_chart.dataframe_to_csv('quadtile_legend')
```

![vizmath Quad-Tile Chart v2 图例预览](img/00191e925bad75e7fbeae9a5a85e8681.png)

vizmath Quad-Tile Chart v2 图例预览

现在我们已经准备好使用 Tableau，所以让我们首先使用 ***文本文件*** 选项导入所有 3 个文件，导航到 ***工作表 1***，从左上角的 ***数据*** 选项卡中选择 ***quadtile*** 数据源，并创建以下计算列：

> ***[正方形]**: MAKEPOINT([Y], [X])*
> 
> ***[容器]***: __ if [Side] = ‘top’ then MAKEPOINT(-0.691813852924281,-0.9166666666666669) elseif [Side] = ‘right’ then MAKEPOINT(0.8615194804090525,0) elseif [Side] = ‘bottom’ then MAKEPOINT(-0.691813852924281,0.9166666666666669) elseif [Side] = ‘left’ then MAKEPOINT(-0.691813852924281,-0.9166666666666669) end

首先，将 ***[容器]*** 拖动到 ***标记*** 下的 ***细节*** 以生成第一个地图层，并通过在地图区域右键单击并选择 _**背景层**_ 来调整这些选项：

+   取消选择所有 ***背景地图层***（基础、土地覆盖等）

+   现在在地图区域右键单击并选择 ***地图选项***，在面板中取消选择所有选项

关闭 ***背景层***，并继续以下步骤：

+   将 ***[边]*** 拖动到 ***标记*** 下的 ***细节***

+   在 ***标记*** 下拉菜单中选择 ***多边形***

+   在 ***颜色*** 下选择黑色边框颜色，调整不透明度为 40%，并将颜色设置为浅蓝色

接下来，让我们为正方形添加一个轮廓层：

+   将 ***[正方形]*** 拖动到地图区域，将出现一个弹出窗口：***添加标记层 –*** 将药丸拖放到此处以创建一个新的地图层

+   从药丸下拉菜单中将药丸重命名为“轮廓”

+   将 ***[河流]*** 拖动到新地图层中 ***标记*** 下的 ***细节***

+   在 ***标记*** 下拉菜单中选择 ***线***（如果此时看起来很奇怪，请不要担心）

+   将 ***[路径]*** 拖动到 ***标记*** 下的 ***路径*** 并重复将它们转换为 ***维度*** 的过程

对于主要正方形层，重复上述过程，使用 ***标记*** 下拉菜单中的 ***多边形*** 创建一个新层，通过 ***[排水面积 Km2]*** 进行着色，选项为：{开始：0，结束：3,000,000}。

最后，让我们通过从左上角的 ***数据*** 选项卡中选择 _**quadtile_centroids** *来添加一个使用质心的图层，并添加以下计算列：

> ***[质心]**: MAKEPOINT([Y],[X])
> 
> ***[大小]**: [长度 Km] ²

你会注意到我们平方了长度，以在 Tableau 中正确设置大小，我们将在以下步骤中使用它：

+   将 ***[质心]*** 拖动到地图区域，将出现一个弹出窗口：***添加标记层*** – 将药丸拖放到此处以创建一个新的地图层

+   将 ***[河流]*** 拖动到新地图层中 ***标记*** 下的 ***细节***

+   在 ***标记*** 下拉菜单中选择 ***圆形***

+   将 ***[大小]*** 拖动到 ***大小*** 下的 ***标记*** 并重复将它们转换为 ***维度*** 的过程，并将大小刻度设置为第二个井号

+   将 ***[平均排放量 M3 S]*** 拖动到 ***颜色***，并添加白色边框以及以下选项：{开始：0，结束：50,000}

你会在右下角看到一个空值警告，你可以右键点击并选择 **隐藏指示器**。此时，你应该有一个类似这样的东西（我在下面添加了一些其他细节和属性，以便稍后实现交互和标签）：

![vizmath Quad-Tile Chart Tableau 设置](img/a410752668eaf55b0a6725c9279a4291.png)

vizmath Quad-Tile Chart Tableau 设置

现在，让我们再添加三个表单，以完成仪表板的源材料。参考下面的每一张图片以了解设置。

+   "***条形图***" – 使用 _**quadtile_centroids**_ 数据源

![Tableau 条形图设置](img/ed547b74cce8ecefbe01e9ba1f1c817c.png)

Tableau 条形图设置

+   "***图例***" – 使用 _**quadtile_legend**_ 数据源

![vizmath Quad-Tile Chart Tableau 设置](img/5eb05cbaf61a7af43328d9589e7573d2.png)

vizmath Quad-Tile Chart Tableau 设置

+   "***河流***" – 使用带有 **[名称]** *按 {排序方式：字段，排序顺序：降序，字段名称：**[长度千米]**，聚合：最大值} *排序的 _**quadtile_centroids** *数据源* **[名称]** *（通过右键点击** **[名称]** *选项卡在** **行** *上并选择** **排序…****）_

![Tableau 列设置](img/3f4c5f6759e843b62b4b69814b9c5a29.png)

Tableau 列设置

最后，让我们将所有 4 个表单安排在仪表板上，并在 **仪表板** > **操作** 的顶部菜单下设置一些操作。点击 **添加操作** 下拉菜单并选择 **突出显示**。在 **目标突出显示** 下选择 **所选字段**，并选择 **[出流量]** 和 **[河流]** 字段（确保 **[出流量]** 已如上所示添加为 **详细**）。最后，在 **运行操作于** 菜单的右侧选择 **悬停** 选项。

对于最后一个操作，点击 **添加操作** 下拉菜单并选择 **过滤**，使用以下选项：{**源表单**：图例，**目标表单**：河流，**所选字段**：出流量 > quadtile*centroids > 出流量，**运行操作于**：选择，**清除选择将**：排除所有值}。现在仪表板将在所有表单上按需突出显示，并从 **图例**_ 表单中过滤选择！

![vizmath Quad-Tile Chart v2 在 Tableau Public 中的交互](img/cba6c7195466214bd3393e00ef49832a.png)

vizmath Quad-Tile Chart v2 在 Tableau Public 中的交互

* * *

### 结论

在这篇文章中，我们开始了一段旅程，看看正方形是否能在填充形状可视化的领域中与圆形抗衡。为了测试正方形的应用，我们实现了一个优化框架，用于对正方形和圆形进行高级比较，并最终利用自定义算法充分利用正方形的全部潜力。

我提供了一份详细的指南，介绍我所说的“四块瓷砖图”，用于可视化一组值及其扩展“Squaremap”，用于可视化值层次结构，两者都具有在所需多边形容器中打包正方形以适应可视化画布上可用空间的能力。

多边形容器在今天的可视化空间中（符合圆形边界）相对于领先的圆形打包实现具有关键优势，而层次化数据在 Squaremap 中找到了新的归宿。

最重要的可能就是，四块瓷砖图中正方形的排列看起来很美观（与圆形竞争的必备条件！）并且这些正方形可以与位于其质心的圆形互换（形成一个半打包的气泡图），这可以视为我们努力证明将数据平方化的倾向是正确的胜利。

在每个角落都潜伏着数据系列和层次结构，我希望你会发现这些可视化技术在你数据探索之旅中是非常有用的工具！

### 参考文献

本文中的所有图像均由作者创建，除非另有说明。

[1] 维基百科（CC BY-SA），“[最快的动物](https://en.wikipedia.org/wiki/Fastest_animals)”（截至 2024 年 1 月 26 日）

[2] 维基百科（CC BY-SA），“[按长度排序的河流系统列表](https://en.wikipedia.org/wiki/List_of_river_systems_by_length)”（截至 2024 年 1 月 26 日）

**相关文章**

+   [介绍多弦图：可视化复杂集合关系](https://medium.com/towards-data-science/introducing-the-multi-chord-diagram-visualizing-complex-set-relationships-c6fe6cc1cb8b)
