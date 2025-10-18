# Python 中的矢量数据栅格化

> 原文：[`towardsdatascience.com/rasterizing-vector-data-in-python-84d97f4b3fa6`](https://towardsdatascience.com/rasterizing-vector-data-in-python-84d97f4b3fa6)

+   乐高地图

向量数据和栅格数据是两种主要的空间数据结构。向量数据非常适合存储精确的位置和形状，如点、线和多边形。相比之下，栅格数据使用像素网格来模拟空间特征，每个像素存储特定的值。不同的数据源和应用产生不同的数据结构；然而，在进行高级空间分析时，我们通常需要让这两种不同类型的数据相遇。在本文中，我将给出一个例子——如何将向量数据（在这种情况下，是等高线）转换为栅格网格。此外，我还展示了如何通过将每个栅格网格单元格与一个小乐高砖块相匹配来可视化这一点。

*所有图片均由作者创建。*

## 数据

作为数据源，我使用了[Budapest Open Data Atlas](https://atlo.team/boda/)提供的开放数据，其中包含城市的等高图层。在下载空间数据文件后，让我们使用 GeoPandas 查看它：

```py
import geopandas as gpd

gdf = gpd.read_file('bpelev.json')

print(len(gdf))
gdf.head(5)
```

本单元格的输出：

![图片](img/d2ffc772043ec086daf5ed05fb66d217.png)

现在，让我们也看看这些多边形的外观。为了从这些数据中制作合适的地图，让我们使用 Matplotlib 的‘terrain’颜色映射。

```py
import matplotlib.pyplot as plt

f, ax = plt.subplots(1,1,figsize = (8,8))
gdf.plot(column = 'DN', ax=ax, cmap = 'terrain')
```

最终的视觉效果：

![图片](img/e0f71f2470fe62bd9159a0399f28dc77.png)

## 创建一个正方形网格

现在我们已经快速浏览了矢量数据部分，让我们转向将其转换为栅格。首先，让我们使用 OSMnx 库从 OSM 获取布达佩斯行政边界的平面地图：

```py
#Import all the libraries we use
import osmnx as ox  

# Download the administrative boundary of Budapest
admin_city = ox.geocode_to_gdf('Budapest')
admin_city.plot()
```

代码块的结果：

![图片](img/da862d54dcda844d2f534b6bb5713cde.png)

现在，让我们创建一个函数，将这个多边形分割成具有给定单元格数的网格。然后，用示例分割分辨率可视化结果：

```py
# Import GeoPandas for geospatial data handling
from shapely.geometry import box 

# Create the grid polygons
def create_grid(minx, miny, maxx, maxy, num_cells_x, num_cells_y):
    grid_polygons = []
    cell_width = (maxx - minx) / num_cells_x
    cell_height = (maxy - miny) / num_cells_y

    for i in range(num_cells_x):
        for j in range(num_cells_y):
            x = minx + i * cell_width
            y = miny + j * cell_height
            grid_polygons.append(box(x, y, x + cell_width, y + cell_height))

    return grid_polygons

# Extract the bounding box of Germany from the GeoDataFrame
gdf_example = admin_city
gdf_example.crs = 4326
bounds = gdf_example.bounds

minx = bounds.minx.values[0]
miny = bounds.miny.values[0]
maxx = bounds.maxx.values[0]
maxy = bounds.maxy.values[0]

# Create a 10x10 grid within the bounding box of Germany
grid_polygons = create_grid(minx, miny, maxx, maxy, 22, 22)
gdf_grid = gpd.GeoDataFrame(grid_polygons, columns=['geometry'])
gdf_grid.crs = 4326

# Visualize the grid overlaid on the map of Germany
f, ax = plt.subplots(1, 1, figsize=(8, 8))
gdf_example.plot(ax=ax, color='none', edgecolor='k', linewidth=3)
gdf_grid.plot(ax=ax, edgecolor='w', alpha=0.5)
ax.axis('off')
plt.show()
```

布达佩斯的地图及其上映射的 22×22 网格：

![图片](img/6af36f705911ee5e4a76efeeb4a7f11d.png)

## 将高度值映射到网格

现在我们既有矢量部分也有栅格部分——是时候让这两者相遇了！首先，使用空间连接，我确定了栅格网格的多边形和等高线之间的重叠，以及这两个重叠。这将导致一个正方形网格多边形，其中每个网格单元格只有一个值——对应高度级别的平均值。

```py
# Perform spatial join to find grid cells that contain the polygons
joined = gpd.sjoin(gdf, gdf_grid, how="left", op="within")

# Aggregate the DN values by the grid cell index
aggregated = joined.groupby('index_right').agg({'DN': 'mean'}).reset_index()

# Merge the aggregated DN values back to the grid cells
gdf_grid['DN'] = gdf_grid.index.to_series().map(aggregated.set_index('index_right')['DN'])
gdf_grid.head()
```

由于我的最终目标不仅仅是可视化高度图，而是用乐高砖块来做到这一点，我不得不进行一些缩放，以确保我有一定数量的离散高度级别，可以与不同颜色的乐高砖块相匹配。虽然对于空间分析项目来说，这一步可能不是必需的，但根据最终用途，这对于一项有趣的练习来说是非常好的。

```py
import numpy as np
import math

gdf_grid['log'] = [math.log(x+1) for x in gdf_grid.DN.to_list()]
values = gdf_grid.log.to_list()
val_min = gdf_grid.log.min()
values = [round(24*((v / val_min)-1))  if not np.isnan(v) else v for v in values]
gdf_grid['height_level'] = values #[v if v<8 else 7 for v in values]
gdf_grid['height_level'] = gdf_grid['height_level'].replace(8, 7)
gdf_grid['height_level'] = gdf_grid['height_level'].replace(7, 6)

print(gdf_grid.height_level.min())
print(gdf_grid.height_level.max())
```

在缩放后，我剩下的只是将离散高度网格：

```py
# Visualize the grid overlaid on the map of Germany
f, ax = plt.subplots(1, 1, figsize=(12, 8))

gdf_grid.plot(ax=ax, color = 'w', edgecolor='grey', alpha=0.5)

gdf_grid.plot(ax=ax, column = 'height_level', edgecolor='w', cmap = 'terrain', alpha=0.95, legend = True)

ax.axis('off')
plt.show()
```

![图片](img/01b09f9c78e53eb9f34e140a7f7eb567.png)

## 用乐高搭建

由于我现在已经有一个离散的 3D 高程值网格，我剩下的只是用乐高积木来构建它：

![图片](img/a3af0d45ab446d1bec0046fe0b92d2e4.png)

本文简要介绍了如何将矢量数据转换为栅格数据——如何在两种主要地理空间数据结构之间交换信息，这依赖于 Python 中的核心空间分析库 GeoPandas。
