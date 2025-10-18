# Python 中的等时线

> 原文：[`towardsdatascience.com/isochrones-in-python-fe21814e5cb1`](https://towardsdatascience.com/isochrones-in-python-fe21814e5cb1)

在地理空间科学和位置智能领域，等时线代表从特定点在一定时间内可以到达的地理区域。例如，在步行距离的背景下，等时线是城市规划师等专业人员理解特定区域内可达性和连通性的有用工具。

通过可视化等时线，数据科学可以提供一个快速且易于使用的工具，帮助深入了解社区之间的连通性和步行可达性水平，帮助识别连接良好的区域，并确定基础设施改进的潜在区域。

此外，在这篇文章中，我们将概述如何使用 Python 包[NetworkX](https://networkx.org)（用于图分析）和[OSMNnx](https://osmnx.readthedocs.io/en/stable/)（结合 OpenStreetMap 和 NetworkX）生成步行距离等时线，并以随机选择的布达佩斯第 12 区为例。首先，我们下载该区域的道路网络，然后从中选择一个随机节点（一个随机交叉口），然后绘制围绕它的 5 分钟、10 分钟、20 分钟和 30 分钟的步行等时线。

*所有图片均由作者创建。*

## 数据获取

首先，让我们导入 OSMnx，并使用它来下载目标区域的行政边界。在这个例子中，我们使用布达佩斯的第 12 区。然而，这可以被任何你喜欢的地名所替代，你可以在 OpenStreetMap 上轻松浏览这些地名。然后，我们进一步使用 OSMnx 下载目标区域的道路网络，并以道路交叉口和路段的数量来输出这个节点网络的大小。此外，我们还需要指定*网络类型*，目前设置为‘walk’，以仅获取道路网络的可步行部分。

```py
# Importing osmnx
import osmnx as ox  

# Define the polygon for the 1st district of Budapest
admin_district = ox.geocode_to_gdf('12th district, Budapest')
admin_district.plot()
admin_poly = admin_district.geometry.values[0]

# Load the graph from OSMnx
G = ox.graph_from_polygon(admin_poly, network_type='walk')

print('Number of intersections: ', G.number_of_nodes())
print('Number of road segments:',  G.number_of_edges())
```

输出结果：

![图片](img/d5e0847010c3481d1a4b8239c9b63293.png)

## 可达性多边形

现在，让我们构建步行等时线多边形。为此，首先，我们假设平均步行速度为 5 公里/小时（1.39 米/秒），并使用这个步行速度为道路网络中的每条边附加步行时间。然后，我们选择一个随机节点作为起点，并定义步行范围列表：5 分钟、10 分钟、20 分钟和 30 分钟。

```py
# Define the walking speed (5 km/h -> 1.39 m/s)
walking_speed = 1.39  # in meters per second

# Calculate travel time for each edge
for u, v, data in G.edges(data=True):
    # Calculate travel time in seconds
    data['travel_time'] = data['length'] / walking_speed

# Pick a center node
center_node = list(G.nodes())[30]  # starting point

# Generate isochrones
isochrone_times = [5, 10, 20, 30]  # isochrones in minutes
```

要创建可达性多边形，首先我们使用 NetworkX 内置的 _ego*graph*函数，该函数返回原始道路网络的一个特定子图，该子图包含给定半径内的所有节点，根据我们选择的任何距离度量。如果我们选择 _travel*time*，我们就可以返回在给定时间内可达的子图，并将其存储为我们称为 _travel*time*的边属性。

然后，我们需要提取这个子图的所有节点坐标，我们将它们存储在列表 _node*points*中。作为最后一步，我们将这些坐标转换成一个多边形，绘制它，并保存以供下一节使用。

```py
# Library imports
import networkx as nx 
from shapely.geometry import Point, Polygon  
import geopandas as gpd 

isochrone_polys = []

for time in isochrone_times:
    subgraph = nx.ego_graph(G, 
                            center_node, 
                            radius=time*60, 
                            distance='travel_time')

    node_points = [Point((data['x'], data['y'])) 
                   for node, data in subgraph.nodes(data=True)]

    polygon = Polygon(gpd.GeoSeries(node_points).unary_union.convex_hull)
    gpd.GeoDataFrame([polygon], columns = ['geometry']).plot()
    isochrone_polys.append(gpd.GeoSeries([polygon]))
```

输出结果——所有步行可达性等时线多边形，分别为 5 分钟、10 分钟、20 分钟和 30 分钟：

![图片 1](img/57a484462786761f589a0724399fb718.png)![图片 2](img/4fb21deaf35e36bfd00fd11b3d6cbf2e.png)

**可视化等时线**

最后，让我们使用 Matplotlib 和红到绿的颜色映射来绘制和可视化道路网络上的等时线。

```py
# import plotting libs
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches

# Create visuals
fig, ax = plt.subplots(figsize=(8, 8))

# Define the colors of the isochrones
colors = ['red', 'orange', 'yellow', 'green']

# Plot the isochrones
for idx, (polygon, time) in 
    enumerate(reversed(list(zip(isochrone_polys, isochrone_times)))):
    polygon.plot(ax=ax, color=colors[idx], alpha=0.4, label=f'{time} min')
    polygon.plot(ax=ax, color = 'none', edgecolor = colors[idx], linewidth = 3)

# Manually create legend handles
handles = [
    mpatches.Patch(color=colors[idx], alpha=0.6, label=f'{time} min')
    for idx, time in enumerate(reversed(isochrone_times))
]

# Plot the network
ox.plot_graph(G, ax=ax, node_size=0, edge_linewidth=0.7, show=False)

# Add the legend to the plot and set the title
ax.set_title('Isochrones in Budapest District 12', fontsize=16)
legend = plt.legend(handles=handles)
legend.get_frame().set_linewidth(0)  # Remove the legend box's frame

# Show the plot
plt.show()
```

## 结论

在这篇文章中，我们回顾了如何生成所谓的步行可达性等时线——多边形区域，它突出了在给定时间内从起始位置可到达的区域。虽然这个概念是空间网络的一个非常有趣的用途，但在城市规划中，它的重要性更高，尤其是在计算关键公共服务的吸引力范围或量化区域内便利设施的可达性时。

如果你想了解更多关于空间网络的内容，并进一步提高你的地理空间 Python 技能，请查看我的全新书籍，**[地理空间数据科学基础 – 101 个实用 Python 技巧和窍门！](https://www.amazon.com/dp/B0DJ2HBWJY)**
