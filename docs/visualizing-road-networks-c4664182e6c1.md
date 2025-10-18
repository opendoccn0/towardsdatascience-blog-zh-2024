# 可视化路网

> 原文：[`towardsdatascience.com/visualizing-road-networks-c4664182e6c1`](https://towardsdatascience.com/visualizing-road-networks-c4664182e6c1)

路网是城市的美丽鸟瞰图表示。然而，它们的重要性远远超出了用作壁纸的视觉糖果。事实上，对于训练有素的都市主义者来说，一个城市的路网视觉结构已经暗示了关于总体规划（如果有）和城市可能的发展路径的大量信息，以及目前或未来可能影响城市的潜在陷阱和问题。这些可能包括公共和私人交通规划，以及绿色基础设施的改善和服务设施的可达性。

在这篇文章中，我通过使用[OSMnx](https://osmnx.readthedocs.io/en/stable/)库来下载各种全球城市的路网，向您介绍这个过程的第一个步骤。

*所有图片均由作者创建。*

## 路网可视化流程的原型设计

让我们从简单快速处理的东西开始，例如，一个较小的城市区域。作为一个例子，我使用了布达佩斯的市中心，第 5 区。

首先，使用 OSMnx 下载城市的行政边界，然后使用`_graph_from_polygon`命令下载该多边形内的路网。正如目标区域的绘制行政边界所示，它是一个单一的多边形——现在我们只是记下这一点，但稍后我们会看到，这可以使任何行政区域的泛化变得有点棘手。

一旦我们将路网存储在图对象中，我们就可以检查节点和边的数量（交叉口和路段），并将其转换为两个 GeoDataFrames：一个包含所有节点，另一个包含所有边。让我们也分别绘制它们，以便快速查看这两个组件。

```py
# import osmnx
import osmnx as ox
city  = '5th District, Budapest, Hungary'

# download and plot the admin boundaries of the target area
admin = ox.geocode_to_gdf(city)
display(admin)
admin.plot()
```

![图片](img/b7f6466ada6f25e20f8bd7b6498a3412.png)

```py
# Download the road network
G = ox.graph_from_polygon(admin.geometry.to_list()[0])

print('Number of intersections: ', G.number_of_nodes())
print('Number of road segments: ', G.number_of_edges())

# turning the graph into geodataframes
nodes, edges = ox.graph_to_gdfs(G)
```

结果：

![图片](img/a54fcf7e94f16019bae37d059be5e17e.png)

```py
# plotting the two GeoDataFrames extracted from the road network graph
import matplotlib.pyplot as plt
f, ax = plt.subplots(1,2,figsize = (12,5))

nodes.plot(ax = ax[0], color = 'k', markersize = 5)
edges.plot(ax = ax[1], color = 'k', linewidth = 1)

plt.tight_layout()
```

![图片](img/a89e5149261882be7681564f44f67e21.png)

## 可视化多个全球城市

现在，让我们将前面的部分拆分成几部分，并将其转化为一个更通用的下载、处理和可视化全球城市列表的流程。

### **下载行政边界**

让我们定义城市列表，并使用 OSMnx 绘制从 OpenStreetMap 获取的行政边界。

```py
cities = ['Tokyo, Japan', 
          'Delhi, India', 
          'Barcelona, Spain', 
          'Dhaka, Bangladesh', 
          'Sao Paulo, Brazil',
          'Budapest, Hungary']

f, ax = plt.subplots(2,3,figsize=(15,8))
indicies = [(i, j) for i in range(2) for j in range(3)]

for idx, city in enumerate(cities):
    bx = ax[indicies[idx]]
    admin = ox.geocode_to_gdf(city)
    admin.plot(ax=bx)
    bx.set_title(city)
```

![图片](img/eb40c9c9323e2934e5238362b86b0f40.png)

除了东京，它们似乎都位于一个定义良好的区域内。这是六个城市中一个有问题的城市，所以让我们仔细看看并清理一下东京的情况。

### 清理东京

首先，让我们创建一个更大的图像来观察为东京获取的数据，同时显示 GeoDataFrame。注意：这将是一个非常实用、无聊但现实的数据清理示例。

```py
city = 'Tokyo, Japan'

f, ax = plt.subplots(1,1,figsize=(10,10))
admin = ox.geocode_to_gdf(city)
display(admin)
admin.plot(ax=ax)
```

![图片](img/362ac70449bf45f50b723d5a08c7a136.png)

根据显示的 GeoDataFrame，似乎我们有一个包含多边形的单一记录。此外，视觉效果暗示在多边形中有很多点状几何图形，只有一个看起来更像是北部的行政区域。让我们看看我们如何可以算法性地获取它。

首先，让我们将多边形分解并单独绘制：

```py
import geopandas as gpd

admin_exp = admin.explode('geometry')

f, ax = plt.subplots(4,5,figsize=(15,8))
indicies = [(i, j) for i in range(4) for j in range(5)]

for idx in range(len(admin_exp)):
    bx = ax[indicies[idx]]
    admin_exp_segment = gpd.GeoDataFrame(admin_exp.iloc[idx]).T
    admin_exp_segment.geometry = admin_exp_segment['geometry']
    admin_exp_segment.plot(ax=bx)
    bx.set_title(idx)
```

![图片 7](img/0f37b7c2c1212faa3178f08bbedb9b72.png)

现在，我正在寻找一种算法方法来区分几何图形#2 与其他图形，它们看起来非常像东京。顺便说一下，大多数其他几何图形看起来像被缓冲成圆的点，其中还有一些看起来像建筑用地元素。

我将用来捕捉城市的理论提示将是面积与周长之比。由于行政区域往往具有非常详细、具有分形特征的边界线，这与我们所拥有的其他多边形的平滑边界形成对比，我希望这个指标，加上对尺寸的过滤，将有所帮助。

也就是说，首先，我计算了每个几何图形的面积和长度。然后，我计算它们的面积，这应该更高，更具有分形特征，就像边界线一样。此外，我排除了非常小的几何图形，然后对结果表进行排序——幸运的是，也多少有些预料之中，排序结果以几何图形#2 为首位。

```py
# import pandas
import pandas as pd

# compute areas and area_length indicies
areas = []
lengths = []

for idx in range(len(admin_exp)):
    admin_exp.iloc[idx]
    areas.append(admin_exp.iloc[idx].geometry.area)
    lengths.append(admin_exp.iloc[idx].geometry.length )

# leets pack the geometry area and length values into a DataFrame
df_tokyo = pd.DataFrame({'geometry_index' : range(len(admin_exp)),
                          'areas' : areas,
                          'lengths' : lengths
                         })

# let's compute the area-length ratios,
df_tokyo['areas_length'] = df_tokyo['areas'] / df_tokyo['lengths']

# let's filter out the tiny geometries
df_tokyo = df_tokyo[df_tokyo.areas>0.0001]

# sort the results
df_tokyo.sort_values(by = 'areas_length')
```

结果表：

![图片 10](img/cbec8a9ff71bdeb11520f3768db500c5.png)

### 最终的行政边界

现在我们有了东京的清理收据，让我们再次下载并绘制所有城市的行政边界。此外，让我们将它们存储在字典中，以供下一节使用。

```py
f, ax = plt.subplots(2,3,figsize=(15,8))

cities_admins = {}

for idx, city in enumerate(cities):
    bx = ax[indicies[idx]]
    admin = ox.geocode_to_gdf(city)
    if 'Tokyo' in city:
        admin_exp = admin.explode('geometry')
        admin = gpd.GeoDataFrame(admin_exp.iloc[2]).T #,
        admin.geometry = admin['geometry']
    admin.plot(ax=bx)
    bx.set_title(city)
    cities_admins[city] = admin
```

![图片 8](img/ba7bb419e7b3c3c45938347217b0b7b0.png)

### 可视化一系列全球城市的道路网络

首先，让我们下载所有城市的边缘列表并将它们存储在字典中。为了简化（拥有更小、更容易处理的网络），我将网络类型设置为‘drive’，因此现在我们只会下载适用于汽车的交通网络。要获取所有路段，只需删除此输入参数。您也可以尝试其他参数值，例如‘walk’或‘bike’。

```py
city_edges = {}

for city, admin in cities_admins.items():
    G = ox.graph_from_polygon(admin.geometry.to_list()[0], network_type = 'drive')
    nodes, edges = ox.graph_to_gdfs(G)
    print(city, 'number of nodes: ', len(nodes), '   number of edges: ', len(edges))
    city_edges[city] = edges 
```

![图片 9](img/2aa935af24840b3f82421b66a86a8417.png)

然后，让我们创建一个草图来绘制它们：

```py
f, ax = plt.subplots(2,3,figsize=(15,8))

city_edges = {}
for idx, (city, edges) in enumerate(cities_edges.items()):
    bx = ax[indicies[idx]]
    edges.plot(ax = bx, linewidth = 0.3)
    bx.axis('off')
```

![图片 11](img/c614f812ba6306e72730c5483129b3ad.png)

现在，让我们创建一个调色板。在这种情况下，我使用了 ChatGPT 来获取一系列霓虹色和匹配的背景。最后，让我们使用这个调色板来可视化六个城市的道路网络，如下所示：

```py
# define the colors
color_palette = [{"Neon": "#ff0099",  "Background": "#2e002e"},
                 {"Neon": "#00ff00",  "Background": "#003300"},
                 {"Neon": "#00ccff",  "Background": "#002233"},
                 {"Neon": "#ffff00",  "Background": "#333300"},
                 {"Neon": "#ff6600",  "Background": "#331a00"},
                 {"Neon": "#ff00ff",  "Background": "#330033"}
]

# visualize networks
for idx, (city, edges) in enumerate(city_edges.items()):   

    # set the plot paramts
    neon = color_palette[idx]['Neon']
    color_bcg  = color_palette[idx]['Background']
    width = 0.5

    # do the plot
    f, ax = plt.subplots(1,1,figsize=(12,12))
    edges.plot(ax = ax, color = neon, linewidth = width, alpha = 0.9)
    ax.set_facecolor(color_bcg)

    # get rid of the ticks
    for xlabel_i in ax.get_xticklabels(): xlabel_i.set_visible(False)
    for ylabel_i in ax.get_yticklabels(): ylabel_i.set_visible(False)
    for tick in ax.get_xticklines(): tick.set_visible(False)
    for tick in ax.get_yticklines(): tick.set_visible(False)

    # add the title
    ymin, ymax = plt.ylim()
    extension = 0.1 * (ymax - ymin)
    ax.set_ylim(ymin, ymax + extension)
    ax.set_title(city, fontsize = 20, color = neon, y = 0.9)
```

![图片 1](img/b9a5f474de49b82624a3a1ca6ac5f7f4.png)![图片 2](img/9171a71f4bbaaff1850d938f54a94399.png)![图片 3](img/b9fb861bdc380fcab2adfd370e525e90.png)![图片 4](img/0c76533aecf55e022ac3f8577ccb9c54.png)![图片 5](img/ef0d59f88b7cfa390e66a9da86ad1d38.png)![图片 6](img/c2782ed0d4080df5c6cda4ea3e53715a.png)

## 结论

在这篇文章中，我们回顾了如何下载和可视化全球各大城市的道路网络，这不仅是一种表示城市环境的有用方式，而且也是城市规划不同领域各种分析练习的基础。此外，通过东京的例子，我们对那些通常被教程忽视的部分进行了绕行——即那些为了达到一个易于众多城市采用的通用流程而进行的丑陋且痛苦的数据清洗工作。

如果你想了解更多关于空间网络的内容，并进一步提高你的地理空间 Python 技能，请查看我的全新书籍，**[地理空间数据科学基础 – 101 个实用的 Python 技巧和窍门！](https://www.amazon.com/dp/B0DJ2HBWJY)**
