# 介绍路径蜂群与超级蜂群：蜂群图表的下一个层次

> 原文：[`towardsdatascience.com/introducing-path-swarm-super-swarm-next-level-swarm-charts-03605ea87d58`](https://towardsdatascience.com/introducing-path-swarm-super-swarm-next-level-swarm-charts-03605ea87d58)

## 引言

本文的重点将是一个使用圆形排列来表示单个观察值的数据可视化技术。在我的上一篇文章中，我回顾了一种将正方形排列到数据中的方法（我称之为[四分图](https://medium.com/towards-data-science/introducing-the-quad-tile-chart-squaremap-squarify-your-data-20be336a1dd7)），作为数据可视化中更常见的基于圆形布局的替代方案，但现在我将回归圆形，以扩展蜜蜂蜂群图。

我们将探讨新的方法来泛化应用底层蜜蜂蜂群图组件，以创建新的视觉布局形式，将蜂群图表提升到另一个灵活性的层次！

以下将介绍 2 种新的主要蜂群技术，以及一些其他易于应用于数据以快速可视化数值和分类特征的有趣扩展。对于一些类似数据的额外探索性代码练习，请参阅上一篇文章的引言部分：

> [**介绍四分图与 Squaremap：将数据平方化**](https://towardsdatascience.com/introducing-the-quad-tile-chart-squaremap-squarify-your-data-20be336a1dd7)

让我们从回顾蜜蜂蜂群图开始。

### 蜜蜂蜂群图

此图表的起源故事似乎源于一个名为点图的先祖。Leland Wilkinson 的论文《点图》（1999）¹在引言中引用了一些历史上有趣的点，追溯到 1884 年，因此其吸引力有一些深厚的根源。

蜜蜂蜂群图可以一般地表述为*将单个数值观察值表示为圆圈，其中心根据其值与轴对齐，这样每个圆圈都垂直于轴堆叠，根据给定的圆圈大小，以避免重叠，并且可以选择根据次要数值值来调整每个圆圈的大小*。

让我们创建一些蜜蜂蜂群图示例，使用新的路径蜂群库和一些随机生成数据来说明这些观点。

```py
# pip install vizmath==0.0.38
from vizmath.path_swarm import beeswarm as bs

# Let's create a random dataset for making a Bee Swarm Plot
# Each dataset is randomized so each one is different!
o_bs = bs.random_beeswarm(100)
df = o_bs.df

# Fixed size example
o_bs_fix_size = bs(df, 'id', 'position', size_override=5,
    center_clusters=True)
o_bs_fix_size.plot_bee_swarm()

# Sized by a size attribue, by radius (choice between radius and area)
o_bs_size_by = bs(df, 'id', 'position', size_field='size',
    center_clusters=True, kwargs={'size_by':'radius'})
o_bs_size_by.plot_bee_swarm()

# Plots are shown with connecting lines (axis to circles) by default
```

![蜜蜂蜂群图示例，固定大小（左），可变大小（右），使用路径蜂群，由 Matplotlib 渲染](img/bd7798dce028e80e5714f4f7b910d710.png)

蜜蜂蜂群图示例，固定大小（左），可变大小（右），使用路径蜂群，由 Matplotlib 渲染

在更近的历史中，R 包"beeswarm"²的版本 0.1.0 的变更日志追溯到 2011 年 3 月 8 日，因此在过去的十年中，统计计算从业者有足够的时间利用这种图表并扩展其功能。然而，尽管有这些资源，我在日常数据可视化中并不经常看到它的使用（可能是因为大多数无代码 BI 工具中缺乏原生支持）。

一些其他值得注意的个体观察图包括茎叶图、条形图和带抖动的条带图（可以通过透明度和抖动来增强）。

```py
# Let's create a new Bee Swarm Plot for comparison
from vizmath.path_swarm import beeswarm as bs
o_bs = bs.random_beeswarm(100, center_clusters=True,
    kwargs={'size_by':'radius'}, rotation=-90)
o_bs.plot_bee_swarm()

# Now some other similar plots -> Stem &amp; Leaf, Rug &amp; Strip
#   - 2 Stem &amp; Leaf plots for position and size
#   - Rug plot by position and color by size
#   - Strip Chart with transparency and jittering
import stemgraphic
import seaborn as sns
import matplotlib.pyplot as plt
fig, axes = plt.subplots(nrows=1, ncols=3)
stemgraphic.stem_graphic(df['position'], df['size'], ax=axes[0],
  ax2=axes[1], legend_pos=None, aggregation=False)
axes[0].set_title('Stem-and-Leaf Plots (position and size)')
sns.rugplot(y=df['position'], height=0.1, hue=df['size'], 
  legend=False, ax=axes[2])
sns.stripplot(data=df['position'], size=df['size']*5, 
  jitter=True, alpha=0.6, ax=axes[2])
axes[2].set_title('Rug Plot &amp; Strip Chart')
plt.tight_layout()
plt.show()
```

![蜜蜂群图（左侧），茎叶图（中间），带抖动的条形图和条带图（右侧）](img/11554677cd98c047d2b8ff2a2bf8c780.png)

蜜蜂群图（左侧），茎叶图（中间），带抖动的条形图和条带图（右侧）

蜜蜂群图相对于其他类似图表可能具有优点和缺点，这取决于数据的性质，但总的来说，这种独特的可视化可以在多种方式下有用，无论是独立使用还是与其他图表结合使用。让我们继续调查，看看是否还有更多它所能提供的，通过导航其底层机制。

## 群泛化

为了创建一个更具灵活性的图表，应用范围更广，让我们尝试通过分解蜜蜂群图的基本组件来泛化数据群的概念。

+   单一线性轴

+   数值作为与轴对齐的圆圈，垂直堆叠

+   圆圈大小表示次要的数值特征

+   在堆叠顺序、围绕轴的中心分组和缓冲方面具有灵活性

在第一个点上，我们当然可以利用这一点，因为轴不需要是线性的，所以让我们在此基础上构建这一概念，并踏上泛化的*路径*（有意为之！）。以下是基于自由形式轴和一些协同附加功能的新方法的一些特性：

+   **绘图轴**：将轴转换为自由形式路径

+   **形状轴**：将垂直的形状轴转换为方向变量

+   **形状**：保持圆形形状，在任何角度下都具有一致的轮廓（也可以是嵌套形状的边界框或包括缓冲区）

+   **形状包装**：根据预定义的顺序（按大小、随机等）包装圆圈，并与其在圆圈车道内的放置圆圈发生碰撞（由其形状轴定义，延伸到每侧圆圈的半径）

+   **形状放置**（沿其形状轴）：符合各种选择方法（以最小化路径距离等）

现在我们已经确定了一组新的特性，其中绘图轴和形状轴被打开以适应所需的专门化，让我们首先探索*轴作为路径*的概念，作为新视觉化的基础，看看我们会发现什么。

### 轴作为路径

路径组件是相对于传统线性轴概念的最显著偏离，因此让我们在编译新算法之前探索这一概念的可行性并进行一些测试。

立即的问题是如何定义路径？在二维空间中，我们可以将输入定义为有序的(x, y)坐标列表，但点之间呢？为了在控制点之间模拟连续路径，我们可以实现一些插值方法。

```py
import numpy as np
from scipy.interpolate import CubicSpline

# Let's create some interpolation methods that pass back the 
#   - interpolated path points at a finer resolution (for a curved path)
#   - progress along the path

def path_cubic_spline(points, closed=False, res=int(1e4)):
    bc_type = 'natural'
    if points[0][0] == points[-1][0] and
        points[0][1] == points[-1][1] and closed:
        bc_type = 'periodic'
    points_np = np.array(points)
    x, y = points_np[:, 0], points_np[:, 1]
    units = np.linspace(0, 1, len(points_np))
    cs_x = CubicSpline(units, x, bc_type=bc_type)
    cs_y = CubicSpline(units, y, bc_type=bc_type)
    cs_res = np.linspace(0, 1, res)
    cs_xy = np.vstack((cs_x(cs_res), cs_y(cs_res))).T
    path_progress = np.insert(np.cumsum(
        np.sqrt(np.sum(np.diff(cs_xy, axis=0)**2, axis=1))), 0, 0)
    return cs_xy.tolist(), path_progress

def path_linear(points):
    points_np = np.array(points)
    path_progress = np.insert(np.cumsum(np.sqrt(
        np.sum(np.diff(points_np, axis=0)**2, axis=1))), 0, 0)
    return points, path_progress
```

线性插值可以在点之间实现直线路径，而对于模拟曲线路径，我们可以使用三次样条插值。现在我们已经有了沿着连续路径近似点的办法，我们需要在这一点上定义一个形状轴以对齐相应的圆。

要做到这一点，我们需要识别出在感兴趣点的路径的法向量。让我们先找到值点之前和之后的点，我们将使用这些点作为路径切线的代理，并计算距离值点一定距离的两个点的垂直法向量（形状轴）。

```py
# Let's incorporate the interpolation functions and use the interpolated
# points to bound a point of interest and calculate a shape axis

# We can derive the point of interest along the path by inputing a fraction
# and transforming that into a distance along the path

def path_x(points, fraction, closed, interp_type, perp_draw_length=1.):

    # create a path with interpolation
    if interp_type == 'linear':
        path, path_progress = path_linear(points)
    elif interp_type == 'cubic_spline':
        path, path_progress = path_cubic_spline(points, closed)

    points_np = np.array(path)
    total_length = path_progress[-1]
    target_length = fraction * total_length

    # find item's point along path, along with before and after points
    # closed loop starting or ending point:
    if closed and (target_length == 0 or target_length == total_length):
        x_point = points_np[0]
        point_before = points_np[-2]
        point_after = points_np[1]
    elif target_length == 0: # starting point
        x_point = points_np[0]
        point_before = points_np[0]
        point_after = points_np[1]
    elif target_length == total_length: # ending point
        x_point = points_np[-1]
        point_before = points_np[-2]
        point_after = points_np[-1]
    else: # in between starting and ending points
        for j in range(len(path_progress) - 1):
            if path_progress[j] <= target_length <= path_progress[j + 1]:
                if path_progress[j] == target_length: # is at a point
                    x_point = points_np[j]
                    point_before = points_np[j-1]
                    point_after = points_np[j+1]
                    break
                # is at the next point:
                elif path_progress[j+1] == target_length:
                    x_point = points_np[j+1]
                    point_before = points_np[j]
                    point_after = points_np[j+2]
                    break
                else: # is in between points
                    seg_adj = (target_length - path_progress[j]) /
                        (path_progress[j + 1] - path_progress[j])
                    x_point = (1 - seg_adj) * points_np[j] +
                        seg_adj * points_np[j + 1]
                    point_before = points_np[j]
                    point_after = points_np[j + 1]
                    break

    # tangent and normal vectors aligned to the path point
    tangent_vector = point_after - point_before
    tangent_vector_normalized = tangent_vector /
        np.linalg.norm(tangent_vector)
    perpendicular_vector = np.array(
        [-tangent_vector_normalized[1], 
        tangent_vector_normalized[0]])
    x_start = x_point - perpendicular_vector * (perp_draw_length / 2)
    x_end = x_point + perpendicular_vector * (perp_draw_length / 2)
    return x_point, x_start, x_end, path
```

现在我们准备测试一些输入点。我自由地创建了一组波浪形点，让我们尝试在路径总距离的 50%处定位值点。

```py
import matplotlib.pyplot as plt

# a curvy path to test!
path = [(0.0, 0.32366812107768683),
 (0.7894736842105263, 0.2851022073251885),
 (1.5789473684210527, 0.12839698527006072),
 (2.3684210526315788, 0.8163583829388549),
 (3.1578947368421053, -0.4174959549130815),
 (3.947368421052632, -0.25180397020898065),
 (4.7368421052631575, -0.7507136653429699),
 (5.526315789473684, -0.4623552165046353),
 (6.315789473684211, -0.15951584598685326),
 (7.105263157894737, 0.6447589005373945),
 (7.894736842105264, 2.146094234720092),
 (8.68421052631579, 0.827254758053894),
 (9.473684210526315, -0.6047883440152458),
 (10.263157894736842, 0.04149252141640147),
 (11.052631578947368, -0.8765921288467776),
 (11.842105263157896, -0.6143564904274839),
 (12.631578947368421, 0.17574268087431733),
 (13.421052631578947, 2.002758723041507),
 (14.210526315789474, 0.6346275598747728),
 (15.0, 1.1118728512703366)]

fraction = 0.5
interp_type = 'cubic_spline' # try 'linear' also
x_point, x_start, x_end, x_path = path_x(path, fraction, False, 
    interp_type=interp_type, calc_intersects=True, calc_bounds=True)
x_cp, y_cp = zip(*path)
plt.plot(x_cp, y_cp, 'o', label='Control Pts')
plt.plot([point[0] for point in x_path], [point[1] for point in x_path],
    '-', label='Interp Path')
plt.plot(x_point[0], x_point[1], 'ro', label='Value Point')
plt.plot([x_start[0], x_end[0]], [x_start[1], x_end[1]], 'g-', 
    label='Point Norm')
plt.axis('equal')
plt.legend()
plt.title('Path')
plt.tight_layout()
plt.show()
```

![使用线性插值（左侧），三次样条插值（右侧），以及到值点的法向量](img/ad75b0012262762a51d98f0f83a3d20d.png)

使用线性插值（左侧），三次样条插值（右侧），以及到值点的法向量

现在我们已经组织了一些基本组件，包括路径创建和路径上给定点的形状轴，测试图中有一些突出的问题。在右侧，形状轴对于堆叠圆是清晰的，但左侧则遇到了路径。

这不是在蜂群图中的传统线性路径中遇到的问题，所以这有点像出其不意（看我在这里做了什么！）让我们计算截距，并让路径两侧在值点附近的最近截距成为考虑的边界。

```py
 # To calculate the intersections, we'll embed some helper functions to
# calculate the equation of a line, intersection, and value point filter

def path_x_intersections(line_points, path_points, 
    known_point=None, tol=1e-5):

    def calc_line_eq(point1, point2):
        slope = (point2[1] - point1[1]) / (point2[0] - point1[0]) 
            if point2[0] - point1[0] != 0 else float('inf')
        intercept = point1[1] - slope * point1[0] 
            if slope != float('inf') else point1[0]
        return slope, intercept

    def calc_intersect(line_slope, line_intercept, 
            segment_point1, segment_point2):
        segment_slope, segment_intercept = 
        calc_line_eq(segment_point1, segment_point2)

        if line_slope == segment_slope: # parallel or identical
            return None

        if line_slope == float('inf'): # line is vertical
            x = line_intercept
            y = segment_slope * x + segment_intercept
        elif segment_slope == float('inf'): # segment is vertical
            x = segment_intercept
            y = line_slope * x + line_intercept
        else:
            x = (segment_intercept - line_intercept) /
                (line_slope - segment_slope)
            y = line_slope * x + line_intercept

        # check if the intersection is within the segment bounds
        if min(segment_point1[0], segment_point2[0]) <= x <=
            max(segment_point1[0], segment_point2[0]) and
            min(segment_point1[1], segment_point2[1]) <= y <=
            max(segment_point1[1], segment_point2[1]):
            return x, y
        return None

    def remove_known_intersect(known_point, 
        intersection_list, tolerance=1e-5):
        return [p for p in intersection_list 
            if ((p[0] - known_point[0])**2 +
            (p[1] - known_point[1])**2)**0.5 > tolerance] or None

    intersections = []
    line_slope, line_intercept = calc_line_eq(
        line_points[0], line_points[1])
    for i in range(len(path_points) - 1):
        intersection = calc_intersect(
            line_slope, line_intercept, 
            path_points[i], path_points[i + 1])
        if intersection:
            intersections.append(intersection)

    if known_point is not None:
        intersections = remove_known_intersect(
            known_point, intersections, tol)

    return intersections

# With the intersections, we can gather those on each side of the line
# (where they exist) at the value point, using a helper function for
# calculating the distance between two points

def path_x_bounds(x_point, p1, p2, x_intersects):

    def distance(point1, point2):
        return ((point1[0] - point2[0])**2 +
            (point1[1] - point2[1])**2)**0.5

    A = p2[1] - p1[1]
    B = p1[0] - p2[0]
    C = p2[0]*p1[1] - p1[0]*p2[1]
    g1 = []
    g2 = []
    for point in x_intersects:
        x, y = point
        v = A*x + B*y + C
        if v >= 0: # one side or on line
            g1.append(point)
        else: # other side
            g2.append(point)
    b1 = min(g1, key=lambda point: 
        distance(point, x_point), default=None)
    b2 = min(g2, key=lambda point: 
        distance(point, x_point), default=None)
    return b1, b2

# Now we can integrate these functions into the path_x function 
# from before and plot the intercepts
def path_x(points, fraction, closed, interp_type, perp_draw_length=1.):
    ...
    # find intersections
    x_intersects = []
    if calc_intersects:
        x_intersects = path_x_intersections([x_start,x_end], path, x_point)
    # filter intersections to bounds
    b1, b2 = None, None
    if x_intersects and calc_bounds:
        b1, b2 = path_x_bounds(x_point, point_before, 
            point_after, x_intersects)

    return x_point, x_start, x_end, path, x_intersects, b1, b2 
```

现在我们重新绘制带有新计算的交点的图表。

```py
fraction = 0.5
x_point, x_start, x_end, x_path, x_intersects, b1, b2 = 
    path_x(path, fraction, False, interp_type='cubic_spline', 
    calc_intersects=True, calc_bounds=True)
x_cp, y_cp = zip(*path)
plt.plot(x_cp, y_cp, 'o', label='Control Pts')
plt.plot([point[0] for point in x_path], [point[1] for point in x_path], 
    '-', label='X Path')
if x_intersects:
    plt.plot([point[0] for point in x_intersects], [point[1] 
        for point in x_intersects],
        'X', label='Intercepts', markersize=15)
plt.plot(x_point[0], x_point[1], 'ro', label='Value Point')
plt.plot([x_start[0], x_end[0]], [x_start[1], x_end[1]], 
    'g-', label='Point Norm')
plt.axis('equal')
plt.legend()
plt.title('Control Points, Path, Value Point, Value Point Normal')
plt.tight_layout()
plt.show()
```

![在路径在值点的法向量和路径之间显示了两个截距](img/0a6048f7d31104844d4511b7d31de88f.png)

在路径在值点的法向量和路径之间显示了两个截距

问题变成了，我们应该使用左侧的边界（在上述代码中称为 b1，在 x=7.28，y=1.02 附近），来约束我们可以在形状轴上放置圆的位置吗？由于在一般设置中边界将是不可预测的，并且可能位于路径两侧非常接近的位置，我选择完全忽略它们，并依赖于放置顺序、碰撞接触点和可选的连接线（在圆心与其路径上的值点位置之间）来与圆可视化。

现在我们已经建立了一个框架来实现数据群集，让我们构建一个算法，将所有这些部分组合成一个新的、通用的方法，我称之为路径群集图！

* * *

## 路径-群集图

### 灵感

蜂群图是我迄今为止最喜欢的一种数据可视化，当我之前草拟了一些图表时，画一些波浪形轴并考虑将数据点群应用到可能代表物理事物（如有趣的休息站数据的公路旅行、运动员和自然统计数据跑步小径、野生动物信息的河流或表示一年中季度的方形周长的概念路径）的曲线路径似乎是自然而然的。可能性太多了！

![在 Galaxy S23 Ultra 上草拟的早期路径蜂群概念](img/b3abd9b3c4026b203e6af30d5c2f6f46.png)

在我的 Galaxy S23 Ultra 上草拟的早期路径蜂群概念

现在我们已经收集了所有原料并通过一些测试细化了范围，让我们正式定义一种新的方法（二维版本）：

*按照期望的顺序，给定大小的圆沿着它们的给定形状轴放置，起点对应于沿二维开放或闭合自由形式路径的距离，其中放置圆的位置由选择标准控制，该标准基于每个圆的形状轴上的圆碰撞和先前放置的圆，以减少潜在的放置选项，最终确定位置.*

我把这个方法称为路径蜂群图（或路径蜂群图表）！让我们一步一步地看看。

### 路径蜂群算法

我几年前为了好玩（没有审查其他实现）创建了一个初始的蜂群算法，以探索可视化的机制，如果你审查一下代码（vizmath.beeswarm.swarm），你会看到我没有重用任何东西，因为自由形式轴和变量圆轴的复杂性改变了所有东西！

然而，我在路径蜂群算法的蜂群特殊化中添加了一些东西，这些在原始算法中缺失，以便可以轻松（可选）根据簇的中点将簇的圆对齐到轴上，这些内容我将在文章的后面部分介绍。

现在，让我们回顾一下关键路径蜂群图参数和函数：

+   **地平线**：使用路径作为边界以保持在上方或下方

+   **偏移量**：到路径的偏移距离（正或负）

+   **路径插值（PI）**：以指定的分辨率插值一组 2D 点，使用线性或三次样条插值（可选择开放或闭合路径以实现三次样条曲率）

+   **形状轴旋转（AR）**：（x, y, angle）定义从路径上的点（x, y）到形状轴向量的形状轴：

```py
x_ar = x_offset + x*cos(angle*pi/180) + y*sin(angle*pi/180)
y_ar = y_offset - x*sin(angle*pi/180) + y*cos(angle*pi/180)
```

+   **节点过滤器（NF）**：在旋转平面上，与节点的形状轴对齐，过滤出节点边界框存在于节点边界框内（选项 1）或节点形状轴两侧的节点半径（r）内的节点边界框（选项 2）的节点

+   **圆碰撞（CC）**：以圆 1 的中心为（xc_1, yc_1）和圆 2 的中心为（xc_2, yc_2）

```py
r_1 = r_1 - r_1 * r_tolerance
A = (xc_2 - xc_1)² + (yc_2 - yc_1)²
B = (r_1 + r_2)²
if round(A, overlap_tolerance) < round(B, overlap_tolerance) 
    then True else False
```

+   **圆碰撞点（CCP）**：如果两个圆都落在各自的边界框内，则计算偏移量

```py
offset = sqrt(-xc_2² + 2*xc_2*xc_1 + r_2² + 2*r_2*r_1 + r_1² - xc_1²)
yc_2_top = offset + yc_1
yc_2_bottom = yc_1 - offset
```

+   **节点方向 (ND)**：通过计算形状轴上相隔一定长度（默认为 1）的两个点来建立形状轴（路径点的法向量），其中：

```py
an angle is given (option 1):

north_angle = (360 - node_angle + 90) % 360
dx = (length/2) * cos(north_angle * pi/180)
dy = (length/2) * sin(north_angle * pi/180)
av_point_1 = (x - dx, y -  dy)
av_point_2 = (x + dx, y + dy)

or an angle is taken from a tangent vector to the path surface (option 2):

tangent_vector = point_after - point_before
tangent_unit_vector = tangent_vector / L2_norm(tangent_vector)
normal_vector = (-tangent_unit_vector_y, tangent_unit_vector_x)
av_point_1 = x - normal_vector*(length/2)
av_point_2 = x + normal_vector*(length/2)
node_angle = arctangent(av_point_2_x - av_point_1_x,
    av_point_2_y - av_point_1_y)*180/pi
```

+   **节点半径 (NR)**：根据表示半径或面积的值以及可选的缓冲区来计算圆的半径

```py
by radius: r = r + buffer, area = pi*r²
by area: r = sqrt(area/pi) + buffer, area = pi*r²
```

![路径群组图组件，展示如何将新圆放置在现有圆旁边](img/c9b385412556eb9e48323784b4e98e5c.png)

路径群组图组件，展示如何将新圆放置在现有圆旁边

这是算法：

1.  从一组数值 ***开始***，例如：-2.6, 6.9, 4.5, -0.2，其中每个观测值将被视为一个 ***节点***，具有

    > 节点属性：_**node_id***，**node_value***，**node_angle**，**node_size**> *(可选)* **node_size** 可以作为 **node_radius** 或 **node_area** 使用，一组描述 **路径** 的点，默认为 [(min(values), 0), (max(values), 0)]

1.  使用所需的方法（线性与三次样条插值，有选项）计算 ***路径插值*** (***PI)*** 和节点

1.  沿 ***插值路径*** 设置节点坐标，其中每个 _**node_value** 被转换为二维坐标（***node_x***，* **node_y**_），通过将值设置为路径上的相应距离，并通过线性插值相邻插值点

1.  如果 ***地平线*** 已设置或 ***偏移*** 不是 0，则

    > 对于每个节点，_**y_ar = AR(node_x, node_y, node_angle)** 然后是 **y_adj = y_ar {horizon} node_radius + offset** 其中 {***horizon=top: +***} 和 {***horizon=bottom: –***} 然后 **y_new = AR(node_x, y_adj, -angle_node)** 然后是 **node_y = y_new**_

1.  根据定义的排序顺序对节点进行排序，作为 _**nodes_sorted**_

1.  对于每个在 `_**nodes_sorted**_ 中的 ***节点***，检查当前路径位置作为放置选项：

    > 如果当前路径位置存在节点，检查所有范围内的放置节点，如果没有与该节点通过 ***CC*** 发生碰撞，则 ***放置该节点***；否则，如果节点仍未放置，检查沿形状轴放置的节点表面，以确定放置位置（在旋转的垂直平面内，在其圆直径范围内）对于在 ***节点阴影*** 中的放置节点，收集 _**yc_2_top** 和 **yc_2_bottom** 并将它们添加到 **节点前景集合** 中；为 **地平线** 选项创建一个过滤器，其中 y 值必须高于或低于旋转节点的 y 值（***y_ar***）基于偏好过滤器，通过 ***CC*** 过滤掉发生碰撞的前景；从剩余的 ***节点前景*** 中选择具有所需 ***选择标准*** 的节点（最接近轴或随机）并 ***放置节点***；如果没有选择前景位置，则 ***放置节点***。

1.  将所有点旋转到所需的 ***旋转*** 角度

现在我们来回顾一些示例布局：

```py
from vizmath.path_swarm import pathswarm as ps

# Let's plot a random path with 30 random points and sizes
o_ps = ps.random_pathswarm(30, kwargs={'size_by':'radius'})
o_ps.plot_path_swarm()
# ... and now a loop path with the same points
loop = [(-1.5,0),(-1,0),(0.5,0.5),(1.25,1.5),(0.95,2.5),
    (0,3),(-0.95,2.5),(-1.25,1.5),(-0.5,0.5),(1,0),(1.5,0)]
o_ps.df['size'] = o_ps.df['size']/10
o_ps = ps(o_ps.df, id_field='id', position_field='position', 
    size_field='size', path=loop, kwargs={'size_by':'radius'})
o_ps.plot_path_swarm()
# ... and now a more dense swarm
o_ps2 = ps.random_pathswarm(100, kwargs={'size_by':'radius'},
    buffer=.1, rotation=90)
o_ps2.plot_path_swarm()
```

![路径群组图布局示例：开始处的尖锐转弯（左），环（中），密集（右）](img/466b7ae61c205a7453e3fd3e83dfac03.png)

路径群图布局示例：开始处的锐角转弯（左），环（中间），密集（右）

在继续进行一些专门化之前，让我们来看看 Python 实现的路径群图的基

### Python 实现

Path-Swarm 是我 PyPI 上的 vizmath 包的新增功能，并且非常容易与数据连接和播放。让我们通过基本功能和一些高级功能来构建你自己的 Python：

```py
# Path-Swarm Plot (or Chart)
# pip install vizmath==0.0.38
from vizmath.path_swarm import pathswarm as ps
import pandas as pd

data = {
    'id' : [str(i) for i in range(1, 16)],
    'position' : [0.36,0.36,0.32,0.14,0.96,0.24,
        0.3,0.44,0.92,0.26,1.46,0.6,0.24,1.38,1.04],
    'size' : [1.16,1.74,0.26,0.46,0.32,0.98,0.62,
        1.84,1.96,1.98,1.22,1.86,0.6,0.92,0.78]
}
df = pd.DataFrame(data)

# create a path and 2 path-swarm objects for different sizing
#    > df: DataFrame with 1-2 numerical column(s) of data and an id field
#    > id_field: required identifier field (can be dummy values)
#    > position_field: required value column
#    > min: minimum value filter
#    > max: maximum value filter
#    > path: list of (x,y) control points
#    > size_field: size column
#    > order_field: field to specify node placement order
#    > direction_field: field to set each node's shape axis
#    > buffer: radius buffer
#    > size_override: constant size override
#    > direction_override: constant shape axis override (degrees)
#    > rotation: degrees to rotate the chart by
#    > tol_overlap: tolerance for collision determination
#    > tol_r: tolerance for collision offset
#    > interp: interpolation type ('linear', 'cubic_spline')
#    > df_only: return internal Dataframe, no computation (True, False) 
#    > draw_points: draw the circle perimeters (True, False)
#    > kwargs={closed, perp_draw_length, calc_intersects, calc_bounds,
#          sort, size_by, order_by, horizon, offset, mode}
#    > closed: set cubic spline interpolation as periodic (True, False)
#    > perp_draw_length: shape axis display length (for plotting)
#    > calc_intersects: compute shape axis to path intercepts (True, False)
#    > calc_bounds: return the nearest intercepts to the path (True, False)
#    > sort: sorting options ('asc', 'desc', 'random')
#    > size_by: 'area' or 'radius'
#    > order_by: ordering by column option ('position', 'size')
#    > horizon: path as a boundary constraint ('top', 'bottom')
#    > offset: buffer value between the nodes and the path
#    > mode: selection mechanism for node prospects ('closest', 'random')
path = [(0,0),(10,10),(0,20)]
o_ps_area = ps(df=df, id_field='id', position_field='position', 
    size_field='size', path=path, kwargs={'size_by':'area'})
o_ps_radius = ps(df=df, id_field='id', position_field='position', 
    size_field='size', path=path, kwargs={'size_by':'radius'})

# plot the charts (sized by area and radius)
o_ps_area.plot_path_swarm()
o_ps_radius.plot_path_swarm()
```

![按面积（左）和半径（右）大小的 vizmath 路径群图表](img/ee37180cd21f122b959456ea148c427f.png)

vizmath 路径群图表按面积（左）和半径（右）大小

上面的例子显示了主要输入，但让我们探索更多。让我们首先将形状轴方向覆盖为恒定的 90 度并应用缓冲区。

```py
# Path-Swarm objects with shape axis and buffer properties set
o_ps_90 = ps(df=df, id_field='id', position_field='position', 
    size_field='size', path=path, direction_override=90,
    kwargs={'size_by':'radius'})
o_ps_90_buffer = ps(df=df, id_field='id', position_field='position', 
    size_field='size', path=path, direction_override=90,
    buffer=0.5, kwargs={'size_by':'radius'})

# plot the charts
o_ps_90.plot_path_swarm()
o_ps_90_buffer.plot_path_swarm()
```

![90 度形状轴的路径群图表（左），+ 从路径开始的 0.5 圆缓冲区（右）](img/80d37409a0b256070222c3536857fff9.png)

90 度形状轴的路径群图表（左），+ 从路径开始的 0.5 圆缓冲区（右）

现在我们来玩一下水平线和路径偏移参数。

```py
# Path-Swarm objects with horizon and offset properties set
o_ps_top = ps(df=df, id_field='id', position_field='position', 
    size_field='size', path=path,
    kwargs={'size_by':'radius', 'horizon':'top'})
o_ps_bottom = ps(df=df, id_field='id', position_field='position', 
    size_field='size', path=path,
    kwargs={'size_by':'radius', 'horizon':'bottom'})
o_ps_bottom_offset = ps(df=df, id_field='id', position_field='position', 
    size_field='size', path=path,
    kwargs={'size_by':'radius', 'horizon':'bottom', 'offset':-2})

# plot the charts
o_ps_top.plot_path_swarm()
o_ps_bottom.plot_path_swarm()
o_ps_bottom_offset.plot_path_swarm()
```

![水平线=顶部（左），水平线=底部（中间），水平线=底部，偏移量为-2（右）的路径群图表](img/43c25139c696ae0214b97afe7e1e60a2.png)

水平线=顶部（左），水平线=底部（中间），水平线=底部，偏移量为-2（右）

现在我们来回顾路径群算法的输出，以路径坐标、圆属性和路径到圆连接的形式。

单独输出：

```py
# let's start with an example path swarm object
from vizmath.path_swarm import pathswarm as ps
o_ps = ps.random_pathswarm(50, kwargs={'size_by':'radius'})
o_ps.plot_path_swarm()

# path coordinates
o_ps.i_path

# circle centroid coordinates and radii
[(n.node_x, n.node_y, n.node_radius) for n in o_ps.nodes]

# path connection points
[(n.path_xo, n.path_yo) for n in o_ps.nodes]
```

整合输出：

+   id – 标识符

+   type – ‘路径’，‘节点’，或‘连接’

+   x, y – 布局中点的笛卡尔 2D 坐标

+   路径 – 一个有序整数集，描述包围圆多边形或描述群路径的路径，与图表中每个 *(x, y)* 点结合，对于每个 *id* 和 *type* (*路径* 或 *连接*)：1 到 N

```py
# let's generate the consolidated output
o_ps.o_pathswarm.to_dataframe()
df = o_ps.o_pathswarm.df

# now we can review a sample of each type of output
df[df['type']=='path'][-6:]
df[df['type']=='node'][-6:]
df[df['type']=='connection'][-6:]
```

![路径群输出，路径（左），圆圈（中间），路径到圆圈连接（右）](img/4a82140029d46523b5290a57d3617185.png)

路径群输出，路径（左），圆圈（中间），路径到圆圈连接（右）

对于数据可视化，有很多路径群排列需要评估，所以我想要专注于找到一些可以提升这种通用方法功能性的东西，在考虑其他有趣的应用之前，验证原始的蜂群图。在下一节中，我将详细介绍这些配置。

## 群体专门化

现在我们已经完成了一种通用方法，我们可以创建一些专注于常见应用的专门化。相对于原始的蜂群图，部分到整体的可视化将是一个重大的改进，我们可以通过自定义路径来实现这一点，所以让我们从这里开始。

### 超级群图

对于部分与整体策略，让我们让路径代表一个中心形状（作为一个封闭路径），其面积对应于部分的面积之和（观测圆）。为了增加一些灵活性，让我们结合几种不同的形状，看看我们会得到什么——我将称之为*超群图*专业化！

这里是一组路径群参数的约束和一些有用的函数，用于正式化这种方法：

+   约束条件：{视距：顶部}, {封闭路径：True}

+   特殊函数：圆形路径生成器，正多边形路径生成器

这里有一些示例：

```py
# Using the same dataset from the previous section, let's
# create a couple super swarm objects with different shapes
o_ss_circle = ss(df=df, id_field='id', position_field='position', 
    size_field='size')
o_ss_triangle = ss(df=df, id_field='id', position_field='position', 
    size_field='size', shape='p3')
o_ss_pentagon = ss(df=df, id_field='id', position_field='position', 
    size_field='size', shape='p5')

# plot the charts
o_ss_circle.plot_super_swarm()
o_ss_triangle.plot_super_swarm()
o_ss_pentagon.plot_super_swarm()
```

![](img/9c94e4859f4ee948f7e6b4af874fe099.png)

超群图是一种图表，它使我们能够快速了解部分之和相对于每个单独贡献的大小，每个部分按面积大小划分。中心形状可以容纳从圆形到正多边形（n 边）的各种分析类型，并且可以通过调用具有超群约束和自定义中心形状的路径群对象来扩展到其他设计和尺寸。

为了娱乐，让我们创建一个自定义路径群对象，模拟一个以半圆为中心形状的超群。

```py
from vizmath.functions import circle
from vizmath.path_swarm import pathswarm as ps
from math import pi

# use the same data and create a super swarm with a custom central shape

# calculate the are for the central shape from the sum of the
# individual circle areas, assuming they are sized by area (deafult)
area = df['size'].sum()
# calculate the radius for an area equal to a half circle
r = (2*area/pi)**(1/2)
path = [(x,y) for x,y,_ in circle(0., 0., r=r, points=200, 
    end_cap=True, spread=180)]
path.append(path[0]) # add the starting point to close the loop
offset = area/40\. # add a small offset (equal to the super swarm default)
ratio = 2/pi # diameter to half circle ratio
min = df['position'].min()
delta = (df['position'].max()-df['position'].min())
# add a small offset (1e-5) for align last shape axis with the x-axis
max = min + (delta + delta*ratio) + 1e-5
# create a custom path swarm object to simulate a super swarm
o_ss_custom = ps(df=df, id_field='id', position_field='position', 
    size_field='size', path=path, interp='linear', rotation=-90,
    kwargs={'horizon':'top', 'offset':offset}, max=max)

# plot the chart
o_ss_custom.plot_path_swarm()
```

![以半圆为中心形状的超群图（面积等于观测圆的面积）](img/05d20681e5b7414b78befd9677554b19.png)

以半圆为中心形状的超群图（面积等于观测圆的面积）

接下来，让我们玩一下*最大*参数来调整路径上的定位，以便在中心形状的一半上显示数据范围的全貌。

```py
# We can manipulate the range (max-min) value to
# set a new offset for value positioning along the path
# by using the "max" parameter in the super swarm object
# (the "min" parameter can be adjusted also)
min = df['position'].min()
delta=(df['position'].max()-df['position'].min())*2
o_ss_circle_half= ss(df=df, id_field='id', position_field='position', 
    size_field='size', max=delta+min, kwargs={'offset':1}, rotation=-90)

# plot the chart
o_ss_circle_half.plot_super_swarm()
```

![以圆形为中心形状的超群图（面积等于观测圆的面积）](img/53e36533daea24986fdb8c1081d19965.png)

以圆形为中心形状的超群图（面积等于观测圆的面积）

最后，让我们创建一些随机的超群图。

```py
# Setup the super swarm objects
o_ss_100 = ss.random_superswarm(100, kwargs={'offset':0})
o_ss_500 = ss.random_superswarm(500, kwargs={'offset':0})
o_ss_1k = ss.random_superswarm(1000, kwargs={'offset':0})

# Plot the charts
o_ss_100.plot_super_swarm()
o_ss_500.plot_super_swarm()
o_ss_1k.plot_super_swarm()
```

![包含 100 个数据点（左），500 个数据点（中），和 1,000 个数据点（右）的超群图](img/af25d063bba885b78ff4d5476073f6a7.png)

超群图，包含 100 个数据点（左），500 个数据点（中），和 1,000 个数据点（右）

### 再次审视蜜蜂群图

现在，我们可以回到起点（最后一个几何笑话，我保证！），回到蜜蜂群图。让我们通过应用一些路径群约束来尝试重新创建它：

+   约束条件：{封闭路径：False}, {视距：None}, {偏移：0}

+   选项：启用所有其他路径群选项，并有一个选项来选择是否中心化圆簇

为了方便，我创建了一个独立的蜜蜂群图类，它使用我在*路径群算法*部分提到的中心化选项设置这些约束。以下是一些示例：

```py
# Let's test out 3 different sizes using the previous data
df_copy = df.copy(deep=True)
df['size'] = df_copy['size']/10 # /20, /30

# create a bee swarm object
o_bs = bs(df=df, id_field='id', position_field='position', 
    size_field='size', kwargs={'size_by':'radius'})

# plot the chart (repeat for each sizing above)
o_bs.plot_bee_swarm()
```

![具有 3 种不同尺寸比例的蜜蜂群图：大（左），中（中），小（右）](img/4af108ae7b1775d474d14ff52baff48a.png)

具有三种不同尺寸比例的蜜蜂群图：大（左），中（中），小（右）

让我们回顾一下簇中心化的效果，其中每个圆簇的最小和最大 y 值的中点与 x 轴对齐。簇通过在之前的关于水晶条形图的文章中描述的**顺序微分聚类**来识别：

> [**介绍水晶条形图：可视化顺序微分聚类**](https://towardsdatascience.com/introducing-the-crystal-bar-chart-visualizing-sequential-differential-clustering-21faa4a3fed1)

```py
# Let's create some data to illustrate a few clusters
data = {
    'id' : [str(i) for i in range(1, 10)],
    'position' : [-1, 0, 0, 0, 1, 2, 2, 2, 3],
    'size' : [.1, .7, .5, .3, .1, .8, .5, .1, .1]
}
df = pd.DataFrame(data)

# First we'll create a bee swarm object without centering
o_bs_not_centered = bs(df=df, id_field='id', position_field='position', 
    size_field='size', kwargs={'size_by':'radius'}, center_clusters=False)
o_bs_not_centered.plot_bee_swarm()

# And now one with centering (deafult)
o_bs_centered = bs(df=df, id_field='id', position_field='position', 
    size_field='size', kwargs={'size_by':'radius'})

# Plot the charts
o_bs_not_centered.plot_bee_swarm()
o_bs_centered.plot_bee_swarm() 
```

![Bee Swarm Chart without cluster centering (left) and with cluster centering (right)](img/3e6d0e7dc188a8baf03acd143c44d5b6.png)

没有簇中心化的蜂群图表（左）和有簇中心化的蜂群图表（右）

现在让我们为了娱乐计算一个具有许多点的随机蜂群图表。

```py
# Create a bee swarm with 1000 random positions and sizes
o_bs = bs.random_beeswarm(1000, kwargs={'size_by':'radius'})

# Plot the chart
o_bs.plot_bee_swarm() 
```

![Bee Swarm Chart with 1,000 data points of random positions and sizes](img/925e7545d3b970a9d0d2f78374ad6df2.png)

具有随机位置和大小的 1,000 个数据点的蜂群图表

现在我们已经回顾了一些特殊化，让我们探索一些更多想法并推动数据蜂群的极限！

### 扩展性

有许多方法可以利用路径蜂群、超级蜂群和蜂群图表进行扩展。让我们探索其中的一些！

***路径 -> 边界*** 使用**路径**，结合**水平**和**偏移**参数，让我们关注一个边界用例。我将称之为***边界蜂群***！我在展示这些参数时创建了一些，但让我们用更大的数据集来娱乐一下再创建一些。

```py
from vizmath.path_swarm import pathswarm as ps

# create some random data and a boundary
df = ps.random_pathswarm(100).df
boundary = [(0,0),(30,10),(70,10),(100,0)]
offset = 2

# create some path swarm objects
o_ps_bottom = ps(df, 'id', 'position', size_field='size',
    path=boundary, kwargs={'horizon':'bottom', 
    'size_by':'radius', 'offset':-offset})
o_ps_top = ps(df, 'id', 'position', size_field='size',
    path=boundary, kwargs={'horizon':'top', 
    'size_by':'radius', 'offset':offset})

# plot the charts
o_ps_bottom.plot_path_swarm()
o_ps_top.plot_path_swarm()
```

![Boundary Swarm around a boundary, below (left) and above (right)](img/c49a7c526a48743a907fcf8430393279.png)

边界蜂群围绕边界，下方（左）和上方（右）

***形状轴 -> 趋势*** 我已经将形状轴的可配置性降低到观察级别（每个节点都有自己的形状轴！），这可能有一些应用，但让我们现在将形状轴设置为常数，并让路径跟随趋势线。我将称之为***趋势蜂群***！

```py
from vizmath.path_swarm import pathswarm as ps

# create some random data and a trend
df = ps.random_pathswarm(50).df
trend = [
    (0.404041, 0.582512),(0.909091, 1.697087),(1.010101, 0.910159),
    (1.515152, 1.263364),(1.818182, 1.226223),(2.626263, 1.717625),
    (3.030303, 2.546605),(3.333333, 2.413584),(3.939394, 4.031526),
    (4.242424, 4.023283),(4.545455, 3.761400),(5.353535, 5.621923),
    (5.555556, 6.075509),(6.969697, 5.934414),(7.272727, 6.727741),
    (7.777778, 6.938061),(8.888889, 7.703593),(9.090909, 8.424336),
    (9.696972, 9.124426)]

# adjust the deafault size to see the trend line better
df['event'] = df['size']/5

# create some path swarm objects
o_ps_trend = ps(df, 'id', 'position', size_field='event',
    path=trend, direction_override=0, kwargs={'size_by':'radius'})
o_ps_trend_offset = ps(df, 'id', 'position', size_field='event',
    path=trend, direction_override=0, kwargs={'size_by':'radius',
    'horizon':'top','offset':2})

# plot the charts
o_ps_trend.plot_path_swarm()
o_ps_trend_offset.plot_path_swarm()
```

![Trend Swarm with each observation's shape axis set to 0 degrees, overlay (left), horizon with offset (right)](img/b6fa2852c7efb7416beb7e3adfb9f451.png)

趋势蜂群，每个观察的形状轴设置为 0 度，叠加（左），水平偏移（右）

_**观察圆 -> 层次结构**_ 给值圆添加颜色或文本将是一种扩展功能的好方法，但让我们将它们视为查看嵌套和托管的容器。任何具有圆形边界的子对象都适用，所以让我们尝试一些适用的选项。

首先，让我们考虑一个只有顶层在路径上有位置层次的层次结构。为此，我们可以简单地使用顶层的圆作为容器，并在层次结构的其余部分嵌套一个径向树形图。我将称之为径向树形图的路径蜂群或***径蜂群***！

```py
# first let's take a look at the data structure for 
# a Path Swarm Radial Treemap with random hierarchical dummy data

o_rs_df = rs.random_radswarm(data_only=True)
o_rs_df.head()

# now let's make a Path Swarm Radial Treemap leverging random data
# and a random path

o_rs = rs.random_radswarm()
o_rs.plot_rad_swarm()

# the underlying path swarm and radial treemap inputs can be adjusted 
# as needed to initialize a normal object: o_rs = rs(inputs...)
```

![Path Swarm Radial Treemaps on random hierarchical data with 4 levels](img/1f36714d1925441de54a7ff6110869e8.png)

随机分层数据上的路径蜂群径向树状图，有 4 个级别

查阅这篇文章了解更多关于我的径向树状图的信息：

> [**径向树状图：将树状图扩展到圆形映射**](https://towardsdatascience.com/radial-treemaps-extending-treemaps-to-circular-mappings-7b47785191da)

让我们探索更多绘图选项和输出：

```py
from vizmath.path_swarm import radswarm as rs

# let's create a rad swarm object and plot each level
o_rs = rs.random_radswarm(10, 3, value_range_h=(.01,5), 
    items_range_h=(5,8))
o_rs.plot_rad_swarm(level=1)
o_rs.plot_rad_swarm(level=2)
o_rs.plot_rad_swarm(level=3)

# rad swarm outputs:

# rad swarm data output
df_rad_swarm = o_rs.radtreemap.df_rad_treemap

# generate path swarm output
o_rs.pathswarm.o_pathswarm.to_dataframe()
df_path_swarm = o_rs.pathswarm.o_pathswarm.df
```

![Rad Swarm 级别图：级别 1（左），级别 2（中），级别 3（右）](img/9624a3b21f43adfe957d1956a0d97445.png)

Rad Swarm 级别图：级别 1（左），级别 2（中），级别 3（右）

如果每个节点都有一个位置值呢？让我们考虑两种布局之一来处理这种情况。在第一种布局中，我们可以简单地将层次结构中的每个级别映射到一个超级蜂群，其聚合圆是它的父节点的节点。我将称之为**超蜂群**！

```py
# first let's take a look at the data structure for 
# a Hyper Swarm with random hierarchical dummy data

o_hs_df = hs.random_hyperswarm(data_only=True)
o_hs_df.head()

# now let's make a Hyper Swarm leverging random data

o_hs = hs.random_hyperswarm()
o_hs.plot_hyper_swarm()

# the underlying super swarm inputs can be adjusted as needed
# to initialize a normal object: o_hs = hs(inputs...)
```

![超蜂群数据（左）和图（右）在 3 个级别的随机分层数据上](img/f294bfb65e59c0d9a1ee6e9c9a8a6d6f.png)

超蜂群数据（左）和图（右）在 3 个级别的随机分层数据上

现在让我们回顾其级别图和输出：

```py
from vizmath.path_swarm import hyperswarm as hs

# let's create a hyper swarm object and plot each level
o_hs = hs.random_hyperswarm()
o_hs.plot_hyper_swarm(level=1)
o_hs.plot_hyper_swarm(level=2)
o_hs.plot_hyper_swarm(level=3)

# now let's single out a few super swarms in the hyper swarm
o_hs.hyperswarm[''].plot_super_swarm() # equal to level 1
o_hs.hyperswarm['a1'].plot_super_swarm() # in level 2 around (a1)
o_hs.hyperswarm['a1,b1'].plot_super_swarm() # in level 3 around (a1,b1)

# hyper swarm output
_ = [v.pathswarm.o_pathswarm.to_dataframe() 
    for _, v in o_hs.hyperswarm.items()]
_ = [v.pathswarm.o_pathswarm.df.insert(0, 'group', k) 
    for k, v in o_hs.hyperswarm.items()]
df_list = [v.pathswarm.o_pathswarm.df for k, v in o_hs.hyperswarm.items()]
df_hyper_swarm = pd.concat(df_list, axis=0)
```

![超蜂群级别图：级别 1、2、3（顶部行）和单个超级蜂群：[父节点]、[a1]、[a1,b1]（底部行）](../Images/5b1b760718a9a204616eac380403b43a.png)

超蜂群级别图：级别 1、2、3（顶部行）和单个超级蜂群：[父节点]、[a1]、[a1,b1]（底部行）

如果层次结构的顶层在沿路径可视化方面有用，我们可以将这些顶层节点重新整合到路径中，并将每个后续级别作为超级蜂群嵌套。我将称之为**超路径蜂群**！

```py
# now let's visualize the top level of the hierarchy as a path swarm

o_hs = hs.random_hyperswarm(top_level_as_path=True)
o_hs.plot_hyper_swarm()
```

![超路径蜂群在 3 个级别的随机分层数据上](img/aa4386248d86820eae12a1befe5b5129.png)

在 3 个级别的随机分层数据上的超路径蜂群

现在让我们看看这种变化的级别图和输出：

```py
from vizmath.path_swarm import hyperswarm as hs

# let's create a hyper path swarm object and plot each level
o_phs = hs.random_hyperswarm(top_level_as_path=True, value_range_p=(.1,3), 
    value_range_h=(.1,10))
o_phs.plot_hyper_swarm(level=1)
o_phs.plot_hyper_swarm(level=2)
o_phs.plot_hyper_swarm(level=3)

# now let's single out a few individual swarms in the hyper swarm
o_phs.hyperswarm[''].plot_path_swarm() # equal to level 1
o_phs.hyperswarm['a1'].plot_super_swarm() # in level 2 around (a1)
o_phs.hyperswarm['a1,b1'].plot_super_swarm() # in level 3 around (a1,b1)

# hyper path swarm outputs:

# level 1 path swarm output
o_phs.hyperswarm[''].o_pathswarm.to_dataframe()
df_path_swarm = o_phs.hyperswarm[''].o_pathswarm.df

# levels 2+ hyper swarm output
_ = [v.pathswarm.o_pathswarm.to_dataframe() 
    for k, v in o_phs.hyperswarm.items() if k != '']
_ = [v.pathswarm.o_pathswarm.df.insert(0, 'group', k) 
    for k, v in o_phs.hyperswarm.items() if k != '']
df_list = [v.pathswarm.o_pathswarm.df 
    for k, v in o_phs.hyperswarm.items() if k != '']
df_hyper_path_swarm = pd.concat(df_list, axis=0)
```

![超路径蜂群级别图：级别 1、2、3（顶部行）和单个蜂群：[父节点]、[a1]、[a1,b1]（底部行）](../Images/da15f4fdb34cc19bf5965fb3b5cd99eb.png)

超路径蜂群级别图：级别 1、2、3（顶部行）和单个蜂群：[父节点]、[a1]、[a1,b1]（底部行）

**分类数据 -> 振荡** 为了适应分类数据，让我们引入在引言中提到的一个概念，它是条形图的一个典型增强 – 振荡！我将称之为**振荡蜂群**！

让我们创建一些具有 3 个类别的虚拟数据，并为每个类别填充不同大小的项目。由于没有数值位置列可以利用，我们可以通过在两个值之间均匀分配给定类别的项目数量来创建一个，作为路径上的位置（从而振荡项目）。

我将使用每个类别的直线路径（蜜蜂蜂群图）来演示，为了简单起见：

```py
from vizmath.radial_treemap import rad_treemap as rt
from vizmath.path_swarm import beeswarm as bs
import numpy as np

import matplotlib.pyplot as plt
from matplotlib.patches import Circle

# let's create a function to create some dummy data
# we can utilize the hierarchical data creator from vizmath.radial_treemap
def ps_j_data(num_top_level_items, num_levels, value_range_h, sig_h, 
    outlier_fraction_h, use_log_h, items_range_h, jitter_range):
    df_h = rt.random_rad_treemap(data_only=True, 
        num_top_level_items=num_top_level_items,
        num_levels=num_levels, value_range=value_range_h, sig=sig_h, 
        items_range=items_range_h, outlier_fraction=outlier_fraction_h, 
        use_log=use_log_h)
    df_h = df_h.groupby('a').apply(
        lambda x: x.assign(position=np.linspace(jitter_range[0], 
        jitter_range[1], len(x))), include_groups=False
        ).reset_index()
    return df_h

# dummy data inputs:
#   > 3 categories, 2 levels (3 categories with x items each)
#   > value range for the sizes (.1, 1)
#   > variability factor = 2(the smaller, the more variable)
#   > outliter fraction = .2, use a log transform for random values
#   > set x items for each category between (15, 20)
#   > create a jitter range (positions along the path) between (0, 5)
df = ps_j_data(3, 2, (.1,1), 2, .2, True, (15,20), (0,5))

# now we can create a bee swarm for each category and extract the plots
fig, axs = plt.subplots()
category = 0
step_size = 5
for a in df['a'].unique().tolist():
    df_ps = df[df['a']==a].copy(deep=True)
    o_ps = bs(df_ps, 'b', 'position', size_field='value', 
        rotation=90, center_clusters=True)
    [setattr(n, 'node_x', n.node_x + category*step_size) 
        for n in o_ps.pathswarm.nodes]
    fig_tmp, ax_tmp = o_ps.plot_bee_swarm(plot=False)
    for patch in ax_tmp.patches:
        if isinstance(patch, Circle):
            circle = Circle(patch.center, patch.radius, 
                edgecolor=patch.get_edgecolor(), 
                facecolor=patch.get_facecolor(), 
                fill=patch.get_fill())
            axs.add_patch(circle)
    category += 1
    plt.close(fig_tmp)
axs.set_aspect('equal', 'box')
axs.set_xlim((-3,13)) # manually set for the example
axs.set_ylim((-7,2)) # manually set for the example
axs.set_xticks([0, 5, 10]) # manually set from the step size
axs.set_xticklabels(['a', 'b', 'c']) # manually set from the categories
axs.set_yticklabels([])
plt.tight_layout()
plt.show()
```

![3 个类别（'a'、'b'和'c'）的蜜蜂蜂群图的振荡蜂群，项目大小不一](img/625743b655549f9194650f283e2e6ca3.png)

蜜蜂群图的抖动群，分为 3 个类别（“a”，“b”和“c”），项目大小各异

_**3D 路径群**_ 路径群数学可以轻松扩展到三维空间，其中观测值可以表示为球体，根据一个值放置，并可选择根据另一个值进行缩放。让我们回顾一下放置函数的 3D 版本，以便使其工作。

```py
import numpy as np
import matplotlib.pyplot as plt
%matplotlib qt # 3d interactive window

def check_for_collision(fx_sphere_c, fx_sphere_r, 
    mv_sphere_ci, mv_sphere_r, direction_vector):
    # normalize the direction vector
    norm_direction = 
        direction_vector/np.linalg.norm(direction_vector)
    # vector from the initial position of the 
    # moving sphere to the fixed sphere
    relative_position = fx_sphere_c - mv_sphere_ci
    projection_length = 
        np.dot(relative_position, norm_direction)
    # closest approach point along the direction vector
    closest_approach = 
        mv_sphere_ci+projection_length*norm_direction
    # distance from the closest approach point 
    # to the fixed sphere center
    distance_to_center = 
        np.linalg.norm(closest_approach-fx_sphere_c)
    # check if the closest approach distance is 
    # less than or equal to the sum of the radii
    if distance_to_center <= (fx_sphere_r+mv_sphere_r):
        return True, norm_direction
    else:
        return False, norm_direction

def calculate_final_positions(fx_sphere_c, fx_sphere_r,
    mv_sphere_ci, mv_sphere_r, norm_direction):
    # offset distance from the normal vector 
    # to the moving sphere vector
    vector_to_center_dist = 
        np.linalg.norm(np.cross(norm_direction,fx_sphere_c-mv_sphere_ci))
    offset_distance = 
        np.sqrt((fx_sphere_r + mv_sphere_r)**2-vector_to_center_dist**2)
    # projection distance
    distance_to_travel_1 = 
        np.dot(fx_sphere_c-mv_sphere_ci,norm_direction)-offset_distance
    distance_to_travel_2 = 
        np.dot(fx_sphere_c-mv_sphere_ci,norm_direction)+offset_distance
    # final positions of the moving sphere on either side of 
    # the fixed sphere (assuming offset_distance > 0)
    final_position_1 = mv_sphere_ci+norm_direction*distance_to_travel_1
    final_position_2 = mv_sphere_ci+norm_direction*distance_to_travel_2
    return final_position_1, final_position_2

def plot_spheres(fx_sphere_c, fx_sphere_r, mv_sphere_ci, 
    mv_sphere_c1, mv_sphere_c2, mv_sphere_r, 
    first_collision_point, second_collision_point, 
    direction_vector, resolution=100):

    fig = plt.figure()
    ax = fig.add_subplot(111, projection='3d')

    # plot the fixed sphere
    u, v = np.mgrid[0:2*np.pi:complex(resolution), 
        0:np.pi:complex(resolution)]
    x = fx_sphere_c[0] + fx_sphere_r * np.cos(u) * np.sin(v)
    y = fx_sphere_c[1] + fx_sphere_r * np.sin(u) * np.sin(v)
    z = fx_sphere_c[2] + fx_sphere_r * np.cos(v)
    ax.plot_surface(x, y, z, color='r', alpha=0.6)

    # plot initial moving sphere
    x = mv_sphere_ci[0] + mv_sphere_r * np.cos(u) * np.sin(v)
    y = mv_sphere_ci[1] + mv_sphere_r * np.sin(u) * np.sin(v)
    z = mv_sphere_ci[2] + mv_sphere_r * np.cos(v)
    ax.plot_surface(x, y, z, color='y', alpha=0.6)

    # plot final moving sphere (first position)
    x = mv_sphere_c1[0] + mv_sphere_r * np.cos(u) * np.sin(v)
    y = mv_sphere_c1[1] + mv_sphere_r * np.sin(u) * np.sin(v)
    z = mv_sphere_c1[2] + mv_sphere_r * np.cos(v)
    ax.plot_surface(x, y, z, color='g', alpha=0.6)

    # plot final moving sphere (second position)
    x = mv_sphere_c2[0] + mv_sphere_r * np.cos(u) * np.sin(v)
    y = mv_sphere_c2[1] + mv_sphere_r * np.sin(u) * np.sin(v)
    z = mv_sphere_c2[2] + mv_sphere_r * np.cos(v)
    ax.plot_surface(x, y, z, color='b', alpha=0.6)

    # plot collision points where the surfaces touch
    ax.scatter(*first_collision_point, color='k', s=10)
    ax.scatter(*second_collision_point, color='m', s=10)

    # plot direction vector
    ax.quiver(mv_sphere_ci[0], mv_sphere_ci[1], 
        mv_sphere_ci[2], direction_vector[0], direction_vector[1],
        direction_vector[2], color='k', 
        length=2*mv_sphere_r, normalize=True)

    ax.set_xlabel('X')
    ax.set_ylabel('Y')
    ax.set_zlabel('Z')

    plt.show()

# sample data, placing one (moving) sphere relative to another (fixed)
fx_sphere_c = np.array([3.2, -4.1, 5.3]) # fixed sphere center
fx_sphere_r = 7.2 # fixed sphere radius
mv_sphere_ci = np.array([23.2, 8.1, -10.4]) # moving sphere center
mv_sphere_r = 3.5 # moving sphere radius
direction_vector = np.array([-1.1, -1.2, 0.9]) # shape axis vector

# check for collision
collision_exists, norm_direction = 
    check_for_collision(fx_sphere_c, fx_sphere_r, mv_sphere_ci, 
        mv_sphere_r, direction_vector)

if collision_exists:
    # calculate the final positions of the moving sphere
    mv_sphere_c1, mv_sphere_c2 = 
        calculate_final_positions(fx_sphere_c, fx_sphere_r, 
            mv_sphere_ci, mv_sphere_r, norm_direction)
    # test placement (distance between centers should equal sum of radii)
    dist_after_collision = np.linalg.norm(mv_sphere_c1 - fx_sphere_c)

    # calculate the first collision point
    first_collision_point_surface = fx_sphere_c + 
        ((mv_sphere_c1-fx_sphere_c)*fx_sphere_r/dist_after_collision)

    # calculate the second collision point
    second_collision_point_surface = fx_sphere_c + 
        ((mv_sphere_c2-fx_sphere_c)*fx_sphere_r/dist_after_collision)

    # plot the spheres
    plot_spheres(fx_sphere_c, fx_sphere_r, mv_sphere_ci, mv_sphere_c1, 
        mv_sphere_c2, mv_sphere_r, first_collision_point_surface, 
        second_collision_point_surface, direction_vector)

    # print inputs and outputs
    print('First Moving Sphere Center:', mv_sphere_c1.tolist())
    print('Second Moving Sphere Center:', mv_sphere_c2.tolist())
    print('Distance After Collision:', dist_after_collision)
    print('Sum of Radii:', fx_sphere_r + mv_sphere_r)
else:
    print('No collision detected.')
```

![3D 路径群：一个球体的放置选项（绿色和蓝色球体），从初始路径位置（黄色球体），相对于放置的球体（红色球体）沿着从 3D 路径点发散的矢量（形状轴）](img/d2eaa3748625d7f3e6e8d4f32a3be6c6.png)

3D 路径群：一个球体的放置选项（绿色和蓝色球体），从初始路径位置（黄色球体），相对于放置的球体（红色球体）沿着从 3D 路径点发散的矢量（形状轴）

可能一个更实用的 3D 应用就是通过添加高程属性来扩展 2D 模型，以适应像现实世界地理路径这样的应用。让我们生成一些数据并看看。

```py
import matplotlib.pyplot as plt
import numpy as np
%matplotlib qt

def plot_cylinder(ax, x_center, y_center, radius, height, resolution=100):
    z = np.linspace(0, height, 2)
    theta = np.linspace(0, 2 * np.pi, resolution)
    theta_grid, z_grid = np.meshgrid(theta, z)
    x_grid = x_center + radius * np.cos(theta_grid)
    y_grid = y_center + radius * np.sin(theta_grid)
    ax.plot_surface(x_grid, y_grid, z_grid, color='w', alpha=0.9)

def set_axes_equal(ax):
    x_limits = ax.get_xlim3d()
    y_limits = ax.get_ylim3d()
    z_limits = ax.get_zlim3d()
    x_range = abs(x_limits[1] - x_limits[0])
    y_range = abs(y_limits[1] - y_limits[0])
    z_range = abs(z_limits[1] - z_limits[0])
    max_range = max([x_range, y_range, z_range])
    x_middle = np.mean(x_limits)
    y_middle = np.mean(y_limits)
    z_middle = np.mean(z_limits)
    ax.set_xlim3d([x_middle - max_range / 2, x_middle + max_range / 2])
    ax.set_ylim3d([y_middle - max_range / 2, y_middle + max_range / 2])
    ax.set_zlim3d([z_middle - max_range / 2, z_middle + max_range / 2])

# collect the node information
x, y, r = zip(*[(n.node_x, n.node_y, n.node_radius) 
    for n in o_ps_elevation.nodes])

# collect the path information
path_x, path_y = zip(*o_ps_elevation.i_path)
path_z = [0 for _ in range(len(path_x))]

# plot path and cylinders
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')
ax.plot(path_x, path_y, path_z, color='r', linewidth=2)
for i in range(len(x)): # reuse x as a proxy for elevation
    plot_cylinder(ax, x[i], y[i], r[i], x[i]+5)
ax.set_xlabel('X')
ax.set_ylabel('Y')
ax.set_zlabel('Z')
set_axes_equal(ax)
plt.show()
```

![3D 路径群作为 2D（x，y）+高程（z）（使用路径 z 设置为 0 和节点 z 等于其 x 值的示例）](img/7a2dd29a2ecce8bff90624799fa0b204.png)

3D 路径群作为 2D（x，y）+高程（z）（使用路径 z 设置为 0 和节点 z 等于其 x 值的示例）

现在我们已经回顾了路径群图表及其各种应用，我将在下面关闭这篇文章，展示 Tableau Public 的实现以展示元数据和交互。

* * *

## Tableau Public 实现

要在 Tableau Public 中检验这些新算法，我们可以通过利用维基百科上一些著名大型语言模型（LLMs）³的信息来探讨当前的技术泡沫话题。为了轻松获取数据，我们可以使用 Beautiful Soup 抓取表格数据，创建一些测试图表，并启动 Tableau 的构建。

```py
# vizmath imports
from vizmath.path_swarm import pathswarm as ps
from vizmath.path_swarm import superswarm as ss
# web scrape
from bs4 import BeautifulSoup
# general imports
from datetime import datetime
import pandas as pd
import requests
from io import StringIO
import re

# let's take a look at some Wikipedia data on LLM's
url = 'https://en.wikipedia.org/wiki/Large_language_model'
response = requests.get(url)
soup = BeautifulSoup(response.content, 'html.parser')
table = soup.find('table', {'class': 'wikitable'})
df = pd.read_html(StringIO(str(table)))[0]
df.head()
```

![从 https://en.wikipedia.org/wiki/Large_language_model 7/13/2024 提取的数据](img/f9c44230aa5a9e7a7b684f70a5f38478.png)

从 [`en.wikipedia.org/wiki/Large_language_model`](https://en.wikipedia.org/wiki/Large_language_model) 7/13/2024 提取的数据

我们可以关注模型参数数量作为感兴趣的价值（按此大小），并按发布日期对模型进行排序。由于这些列包含一些不是立即有用的文本，让我们创建一些数据转换，以便为绘图准备这些数据。

```py
# now let's do some data prep to use model parameter count as the size

# remove some unknown values
df = df[
    df['Number of parameters (billion) [b]'] != 'Unknown'
    ].copy(deep=True)

# let's extract the last relevant number in the parameter count column
def extract_last_number(text):
    # Use regex to find numbers, exclude ones in brackets
    numbers = re.findall(r'bd+(?:.d+)?(?![ds]*[^[]]*])', text)
    return numbers[-1] if numbers else None
df['parameters'] = df['Number of parameters (billion) [b]'
    ].apply(extract_last_number)
df['parameters'] = pd.to_numeric(df['parameters'], errors='coerce')

# now we can convert the date to a number for the positional parameter
def convert_dates_to_integers(date_str, reference='May 2018'):
    ref_date = datetime.strptime(reference, '%b %Y')
    def month_diff(target_date):
        tgt_date = datetime.strptime(target_date, '%b %Y')
        return (tgt_date.year - ref_date.year) * 12 + 
            (tgt_date.month - ref_date.month)
    dates = re.findall(r'([A-Za-z]+) (d{4})', date_str)
    converted_dates = [str(month_diff(f"{month[:3]} {year}")) 
        for month, year in dates]
    for (month, year), converted in zip(dates, converted_dates):
        date_str = date_str.replace(f"{month} {year}", converted)
    return date_str
df['Release date[a]'] = df['Release date[a]'
    ].str.replace(r'[d+]', '', regex=True)
df['date_int'] = df['Release date[a]'].apply(convert_dates_to_integers)
df['date_int'] = pd.to_numeric(df['date_int'], errors='coerce')

# remove non-value rows
df = df[~df['parameters'].isna()].copy(deep=True)

# for fun, let's make a cumulative sum of "parameters" for a second chart
df['params_sum'] = df['parameters'].iloc[
    df['date_int'].argsort()].cumsum().reset_index(drop=True)
df['params_sum'] = df.sort_values('date_int')[
    'parameters'].cumsum().sort_index()
```

现在我们已经准备了一些数据，让我们首先实现超级群，因为它可以提供一些有趣的信息，而无需指定路径。

```py
# first, let's create a Super Swarm!

# we can make a scale factor to adjust the sizes for later on
size_factor = 10
df['size'] = df['parameters']/size_factor

# super swarm
o_ss = ss(df, 'Name', 'date_int', size_field='parameters', 
    kwargs={'offset':5})
o_ss.plot_super_swarm()
```

![数据超级群：https://en.wikipedia.org/wiki/Large_language_model 7/13/2024](img/3bd5c9c1eed08bbc94d610cf23a4e637.png)

数据超级群：[`en.wikipedia.org/wiki/Large_language_model`](https://en.wikipedia.org/wiki/Large_language_model) 7/13/2024

由于我们不需要输出中路径的全分辨率（其中包含大量插值点），我们可以通过保留一定数量的均匀分布的点来降低分辨率。让我们创建一个函数来调整输出并创建一个低分辨率路径。

```py
# let's create a function to reduce the path resolution to use later
def path_filter(df, rows=50):
    df_filtered = df.copy(deep=True)
    path_rows = df_filtered[df_filtered['type'] == 'path']
    end_cap = path_rows.iloc[[0, -1]]
    spaced_indices = np.linspace(
        1, len(path_rows) - 2, rows, dtype=int)[1:-1]
    path_filtered_rows = pd.concat(
        [end_cap, path_rows.iloc[spaced_indices]])
    path_filtered_rows = path_filtered_rows.sort_index()
    path_filtered_rows['path'] = range(len(path_filtered_rows))
    other_rows = df_filtered[df_filtered['type'] != 'path']
    df_filtered = pd.concat(
        [path_filtered_rows, other_rows]).sort_index()
    return df_filtered
```

要实现路径，让我们从模型发布日期和模型参数计数的累积和创建一个趋势，并使用这些值作为路径的坐标。我们还可以将形状轴的方向设置为垂直，以创建趋势群！

```py
# now let's create a trend swarm using the release dates and cumulative sum
# of parameter counts as the path
y_factor = 200 # factor to control the y span
df_sort = df.sort_values('date_int')
path = list(zip(df_sort['date_int'], df_sort['params_sum']/y_factor))
o_ps = ps(df_sort, 'Name', 'date_int', size_field='size', path=path, 
    interp='linear', direction_override=0)
o_ps.plot_path_swarm()
```

![(错位)数据趋势群：https://en.wikipedia.org/wiki/Large_language_model 7/13/2024](img/d8f63ffdaa016f538238095f21c32092.png)

(错位)数据趋势群：[`en.wikipedia.org/wiki/Large_language_model`](https://en.wikipedia.org/wiki/Large_language_model) 7/13/2024

你会注意到点并不完全与路径对齐。这是因为节点被放置在路径上的一个距离，这个距离相对于它们的值。在线性设置中它们会对齐，但现在我们需要调整 x 值之间的路径距离。

便利的是，计算路径距离可以从路径群对象中访问，我们可以将其用作调整后的 x 轴。如果你坚持这么久，你的奖励是实施通用趋势群的有用技巧！

```py
df_sort['x'] = o_ps.i_path_progress
o_ps_trend = ps(df_sort, 'Name', 'x', size_field='size', path=path, 
    interp='linear', direction_override=0)
o_ps_trend.plot_path_swarm()
```

![(对齐)数据趋势群：https://en.wikipedia.org/wiki/Large_language_model 7/13/2024](img/87bc767d18fc8e3f8fa64b4e7168339a.png)

(对齐)数据趋势群：[`en.wikipedia.org/wiki/Large_language_model`](https://en.wikipedia.org/wiki/Large_language_model) 7/13/2024

现在我们已经创建了测试图，让我们输出一些绘图数据，并跳入 Tableau Public 构建，展示 Path Swarm 作为超级群和趋势群！

```py
# super swarm output
o_ss.pathswarm.o_pathswarm.to_dataframe()
df_ss = o_ss.pathswarm.o_pathswarm.df
df_ss['plot'] = 'super swarm'
df_ss_filtered = path_filter(df_ss, rows=50)

# trend swarm output
o_ps_trend.o_pathswarm.to_dataframe()
df_ps = o_ps_trend.o_pathswarm.df
df_ps['plot'] = 'trend swarm'

# output the drawing data
df_out = pd.concat([df_ss_filtered, df_ps], axis=0)
df_out.to_csv(os.path.dirname(__file__) + '/pathswarm.csv', 
    encoding='utf-8', index=False)

# output the input data
df_sort.to_csv(os.path.dirname(__file__) + '/wiki_llm.csv', 
    encoding='utf-8', index=False)
```

**Tableau 构建**

使用 **文本文件** 选项将‘pathswarm.csv’文件导入 Tableau，导航到 **Sheet 1**，并创建以下计算列，我们将使用这些列来绘制图表和图例：

> _**[ps_connections]**_: 如果 [Type]=’connection’ 则 MAKEPOINT([Y]/[map_layers_factor],[X]/[map_layers_factor]) 否则 null end

_**[ps_connection_0]**_: 如果 [Type]=’connection’ 且 [Path]=0 则 MAKEPOINT([Y]/[map_layers_factor],[X]/[map_layers_factor]) 否则 null end

_**[ps_connection_1]**_: 如果 [Type]=’connection’ 且 [Path]=1 则 MAKEPOINT([Y]/[map_layers_factor],[X]/[map_layers_factor]) 否则 null end

_**[ps_nodes]**_: 如果 [Type]=’node’ 则 MAKEPOINT([Y]/[map_layers_factor],[X]/[map_layers_factor]) 否则 null end

_**[ps_path]**_: 如果 [Type]=’path’ 则 MAKEPOINT([Y]/[map_layers_factor],[X]/[map_layers_factor]) 否则 null end

***[Names]***: 如果 [Type]=’connection’ 且 [Path]=1 则 SPLIT(SPLIT([Id],’ (‘,1),'[‘,1) 否则 null end

***[Short List]***: 如果 [Names] 在 (‘GPT-3’，‘LLaMA’，‘Grok-1’) 中则 [Names] 否则 null end

首先，将 _**[ps_path]** *拖到**Marks**下的**Detail** *中，以生成第一层地图，并通过在地图区域右键点击并选择* **Background Layer**_s 来调整这些选项：

+   取消选择所有 ***Background Map Layers***（基础、土地覆盖等）

+   现在，在地图区域右键点击并选择 ***Map Options***，然后在面板中取消选择所有选项

现在将 ***[Plot]*** 拖到 ***Filters*** 中，并选择‘super swarm’以开始超级蜂群图。在 ***Marks*** 下拉菜单中选择 ***Line***， _ *将* **[Path***] 拖到* **Pat***h，右键点击* **[Path]** *并选择* **Dimensio***n。将* **Color** *设置为黑色，并将* **Size**_ 滑块拖到第二个井号右侧。

将 _**[ps_path]** *拖入地图区域，将出现一个弹出窗口：添加标记层 – 将药丸拖入此处以创建新的地图层。重复上述步骤以创建一个具有白色* **Color** *和将* **Size**_ 滑块设置在第一个井号左侧的相同路径。

现在我们有了超级蜂群的路径，我们可以按照以下步骤创建节点和连接：

+   将 _**[ps_connection_0]** *拖到地图区域以添加另一层，将* **[Id]** *拖到**Detail***，并从* **Marks** *下拉菜单中选择* **Circle** *，使用白色* **Color** *和黑色* **Border**_

+   对 _**[ps_connections]** *重复此过程，但使用**Line** *类型，将* **Path** *设置为**[Path]** *作为**Dimension**，并将* **Size**_ 滑块完全向左移动

+   对 _**[ps_nodes]** *重复此过程，使用**Polygon** *类型，选择黑色* **Border** *和**Color**，通过**[Id]**_ 在灰度（仅用于展示）

+   添加一个最终层，使用 _**[ps_connection_0]**，类似于* **[ps_connection_1]**，作为**Text** *类型，并将* **[Short List]** *拖到**Tooltip***_（再次，仅用于展示）

现在我们应该得到如下所示的内容：

![Tableau Public 中的超级蜂群示例](img/e9acd60efd1350c3069d200c66d608d5.png)

Tableau Public 中的超级蜂群示例

将工作表 1 重命名为"Super Swarm"并复制它（这两个功能都可以在应用窗口底部的标签页附近右键点击工作表标签找到）。

使用新的工作表，将过滤器值更改为"trend swam"以创建趋势蜂群图，并将工作表重命名为"趋势蜂群"。要整合元数据，导航到应用窗口底部的***数据源***标签页，并在主窗口中双击***pathswarm.csv***容器。

按照以下步骤整合元数据：

+   将 _**wiki_llm.csv** *文件拖入容器中，并通过点击两个容器之间出现的圆圈选择关系选项中的**左连接**_ 选项。

+   在数据源下，选择***[Id]***列，并在 _**wiki_llm.csv**_ 下选择***[Name]***

现在元数据已连接，将 ***[Parameters]*** 作为 ***Attribute*** 添加到两个工作表上 _**ps_nodes**_ 层的 ***Tooltip*** 中，并删除其他不必要的工具提示。

最后，从两个工作表中删除所有格式，创建一个新的仪表板，**大小**：800×800。将两个工作表作为浮动元素拖入，大小为 550×550，并按需定位它们。根据需要添加其他元素，我们的仪表板就完成了！

![Tableau Public 中的路径群仪表板示例（超级群组位于左上角，趋势群组位于右下角）](img/c62488eaf5387eb23a45c4bb1f39b632.png)

Tableau Public 中的路径群仪表板示例（超级群组位于左上角，趋势群组位于右下角）

* * *

### 结论

在这篇文章中，我尝试通过将蜜蜂群图的各种组件进行泛化，形成一个新的算法，我称之为“路径群”。

我们还审查了路径群的各种专门化应用，以适应不同类型的数据，包括：超级群组、边界群组、趋势群组、辐射群组、超群组、超路径群组、抖动群组和 3D 路径群组结构。

无论您的数据是否可以通过展示路径、可视化部分的总和、说明趋势、处理分类数据或导航层次结构来受益，路径群都能满足您的需求！

希望您能找到一些有趣的应用方式来使用这种新的图表类型进行数据探索、分析和故事讲述。直到下次见面，祝您在数据可视化之旅中一切顺利！

### 参考文献

本文中的所有图像除非另有说明，均由作者创建。

[1] Leland Wilkinson, "[点图](https://www.cs.uic.edu/~wilkinson/Publications/dotplots.pdf)", (1999), 统计计算与图形

[2] [beeswarm R 包](https://cran.r-project.org/web/packages/beeswarm/NEWS), (2011–2021)

[3] 维基百科 (CC BY-SA), "[大型语言模型](https://en.wikipedia.org/wiki/Large_language_model)" (截至 2024 年 7 月 13 日)

**相关文章**

+   [介绍多和弦图：可视化复杂集合关系](https://medium.com/towards-data-science/introducing-the-multi-chord-diagram-visualizing-complex-set-relationships-c6fe6cc1cb8b)
