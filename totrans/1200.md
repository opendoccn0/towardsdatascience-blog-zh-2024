# 欧洲足球锦标赛 2024 年地图

> 原文：[`towardsdatascience.com/uefa-euro-2024-map-9df58d8bd29b`](https://towardsdatascience.com/uefa-euro-2024-map-9df58d8bd29b)

![图片](img/ab33ff054c0a3b25d10ba6a98f088805.png)

现在，整个欧洲都在热议 2024 年欧洲足球锦标赛。我们应该期待什么？大陆的球队之前的表现如何？为了在地图上可视化这些信息，我结合了 Wikipedia 数据和 Natural Earth 的世界地图，以及 Python 中的地理空间数据科学工具，以展示我们如何轻松构建显示任何可以与国家链接的数据的定制地图。

*所有图片均为作者创作。*

## 1. 数据采集

首先，我们使用来自[Natural Earth](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/)倡议的免费、开源的世界地图。为了确保每个国籍都得到适当的代表，我使用了 10 米分辨率文化地图集合中的*Admin 0 – Details – map units*地图。这张地图考虑了世界上的 209 个主权国家。

```py
# Import Geopandas
import geopandas as gpd

# Parse the world map
gdf = gpd.read_file('ne_10m_admin_0_map_units')
display(gdf[['GEOUNIT', 'geometry']].head(3))
gdf.plot()
```

输出：

![图片](img/c0c35729066f48c14bb1a318847c79ea.png)

接下来，我从[Wikipedia](https://en.wikipedia.org/wiki/UEFA_European_Championship_records_and_statistics#Comprehensive_team_results_by_tournament)收集官方足球杯记录，我首先将存储在**整体团队记录**表中的表格信息复制粘贴到一个 Excel 电子表格中，然后使用 Pandas 进行解析。

```py
# Import Pandas
import pandas as pd

# Parse the manually prepared excel file
df = pd.read_excel('uefa_euro.xlsx', index_col = 0)
df.head(10)
```

这个单元格的输出：

![图片](img/23859328cc53c468d5c77abbcb977357.png)

## 2. 数据清理和预处理

现在，让我们清理 Wiki 表中的国家名称（例如，去除那些[]引用），并匹配两个数据框的国家名称列表。

### 2.1. 清理国家名称

```py
# getting rid of the additional references in []
df['Team'] = [a.split('[')[0].rstrip().strip() for a in df.Team.to_list()]
```

```py
# counting the countries
countries1 = df.Team.to_list()
countries2 = gdf['GEOUNIT'].to_list()
print('Number of countries in the Wiki data:', len(countries1))
print('Number of countries in the Natural Earth data:', len(countries2))
```

这个单元格的输出：

![图片](img/ccd0bf06ba8c17f9dcb89fa99c87ee37.png)

```py
# comparing the lists of countries
countries1_s = set(countries1)
countries2_s = set(countries2)

overlap = list(countries1_s.intersection(countries2_s))
len(overlap)
```

这个单元格的输出显示这两个集合之间有 33 个重叠。让我们打印出三个缺失的国家：

```py
print('The following countries are in the Wiki table but can't find in the Natural Earth data:')
countries1_s.difference(countries2_s)
```

![图片](img/5953fb4e776ebcd0802ecc6830dc1829.png)

现在，使用这些名称匹配来重新映射，例如包含国家的 GeoDataFrame，然后再次测试两个数据框国家列表之间的重叠次数。此外，经过对所有 countries2 元素的一些手动检查后，我发现比利时在空间数据中不是以比利时出现；然而，它被分割成以下单独的区域：三个单独的区域：弗拉芒区、瓦隆区和布鲁塞尔首都区。

```py
# the cross-dataset country name map
cleaning_map = {'Czechia' : 'Czech Republic', 
                'Ireland' : 'Republic of Ireland',
                'Flemish Region' : 'Belgium',
                'Walloon Region' :'Belgium',
                'Brussels Capital Region' :'Belgium'}

# remapping the country names
gdf['country'] = gdf['GEOUNIT'].map(cleaning_map).fillna(gdf['GEOUNIT'])

# validating that no countries are missing
print('The number of missing countries:')
print(len(set(df.Team).difference(set(gdf.country))))
```

这个单元格的输出告诉我们，最终没有缺失的国家。

### 2.2. 准备地图

现在，让我们合并这两个数据框，并保留包含国家名称和几何形状的列，以及它们在锦标赛中出现的次数（*Part．*）和它们所获得的总分（*Pts*）。

```py
gdf_uefa = gdf.merge(df, left_on = 'country', right_on = 'Team')[['country', 'Part.', 'Pts', 'geometry']]
gdf_uefa.head(3)
```

![图片](img/fe98d2bb8a234fc1c61b6aea421e84f4.png)

让我们快速看一下：

```py
gdf_uefa.plot()
```

![图片](img/1872cada49a7439db3c9c27b832326d8.png)

快速查看显示，例如，俄罗斯在欧洲典型的地图视图之外严重偏离。现在让我们通过使用覆盖大部分欧洲大陆的边界框裁剪此地图，使地图视图更加熟悉。为此，我们将使用 Shapely 库：

```py
# Import shapely
from shapely.geometry import box

# Define the bounding box for Europe
bbox = box(-10.0, 34.0, 40.0, 72.0)
bbox = gpd.GeoDataFrame({'geometry': bbox}, index=[0], crs='EPSG:4326')

# Crop the UEFA map:
gdf_uefa = gpd.overlay(gdf_uefa, bbox)

# Set and convert he coordinate reference system
gdf_uefa.crs = 4326
gdf_uefa = gdf_uefa.to_crs(3857)
gdf_uefa.plot()
```

![图片](img/22567aad096f70476d6b0c008af5db64.png)

## 3. 可视化 UEFA 地图

最后，让我们创建一个可视化，其中每个国家根据其总积分着色。为了说明我们如何构建这样的地图，我将在这里逐步展示，首先只创建一个简单的彩色地图。

```py
import matplotlib.pyplot as plt

# Create the plot
fig, ax = plt.subplots(1, 1, figsize=(10, 10))

# Plot the data
cmap = 'Reds'
gdf_uefa.plot(ax=ax, column='Pts', cmap=cmap, edgecolor='grey', linewidth=1)

# Get rid of the plot axis
ax.axis('off')

# Add a figure title
ax.set_title('UEFA Points by Country', fontdict={'fontsize': '18', 'fontweight': '5'})
```

![图片](img/79898375cf9abdc1fff10b9142959242.png)

现在让我们使用 contextily 添加底图，设置自定义的 x 范围，并为每个国家标注：

```py
import contextily as ctx

# Create the plot
fig, ax = plt.subplots(1, 1, figsize=(10, 10))

# Plot the data
cmap = 'Reds'
gdf_uefa.plot(ax=ax, column='Pts', cmap=cmap, edgecolor='grey', linewidth=1)
ax.set_xlim([-1.5*10**6,5*10**6])

# Get rid of the plot axis
ax.axis('off')

# Add a figure title
ax.set_title('UEFA Points by Country', fontdict={'fontsize': '18', 'fontweight': '5'})

# Add basemap using Contextily
ctx.add_basemap(
    ax,
    alpha=0.97,  # Transparency level for the basemap
    crs=gdf_uefa.crs,  # Coordinate reference system of the GeoDataFrame
    url=ctx.providers.CartoDB.DarkMatter  # URL of the basemap provider
)

# Add labels for each country
for x, y, label in zip(gdf_uefa.geometry.centroid.x, gdf_uefa.geometry.centroid.y, gdf_uefa['country']):
    ax.text(x, y, label, fontsize=8, ha='center', va='center', color='black', bbox=dict(facecolor='white', alpha=0.6, edgecolor='none', pad=1)) 
```

![图片](img/0268e53a8c0604686d55d37b923d47cd.png)

最后，添加颜色条：

```py
import contextily as ctx
from mpl_toolkits.axes_grid1 import make_axes_locatable

# Create the plot
fig, ax = plt.subplots(1, 1, figsize=(15, 15))  # Increase figure size for better clarity

# Plot the data
cmap = 'Reds'
gdf_uefa.plot(ax=ax, column='Pts', cmap=cmap, edgecolor='grey', linewidth=1)
ax.set_xlim([-1.5*10**6,5*10**6])

# Create a divider for the existing axes instance
divider = make_axes_locatable(ax)
cax = divider.append_axes("right", size="2%", pad=-9.3)

# Add colorbar to the new axis
sm = plt.cm.ScalarMappable(cmap=cmap, norm=plt.Normalize(vmin=gdf_uefa['Pts'].min(), vmax=gdf_uefa['Pts'].max()))
sm._A = []  # Dummy array for the ScalarMappable
cbar = fig.colorbar(sm, cax=cax)
cbar.set_label('Points', color = 'white', labelpad = -16, size = 16)
cbar.ax.yaxis.set_tick_params(color='white')
plt.setp(plt.getp(cbar.ax, 'yticklabels'), color='white')

# Add basemap using Contextily
ctx.add_basemap(
    ax,
    alpha=0.97,  # Transparency level for the basemap
    crs=gdf_uefa.crs,  # Coordinate reference system of the GeoDataFrame
    url=ctx.providers.CartoDB.DarkMatter  # URL of the basemap provider
)

# Add labels for each country
for x, y, label in zip(gdf_uefa.geometry.centroid.x, gdf_uefa.geometry.centroid.y, gdf_uefa['country']):
    ax.text(x, y, label, fontsize=8, ha='center', va='center', color='black', bbox=dict(facecolor='white', alpha=0.6, edgecolor='none', pad=1))

# Add a title
# ax.set_title('UEFA Points by Country', fontdict={'fontsize': '15', 'fontweight': '3'})

# Hide axis
ax.axis('off')

# Show the plot
plt.show()

plt.savefig('UEFA.png', dpi = 200, bbox_inches = 'tight')
```

![图片](img/df9e0ec29869727564ce3c511850ee59.png)

## 结论

上述过程让我们对空间数据科学和欧洲足球有了一些启示。在解释西方欧洲国家的确切含义时，德国和意大利的历史记录位居榜首可能会引发超出本教程范围的辩论，但我们当然可以解释更客观的 Python 部分。

在空间数据科学方面，我们不仅概述了一些基本工具，还遇到了一个非常常见的数据清洗问题。我们选取了两个非常常见且建立起来的、包含不到 40 个国家的数据集，并发现即使匹配这么小的数据量也可能很棘手，需要额外的数据预处理步骤，这说明了现实生活空间数据的复杂性。然后，在创建可视化时，我们了解了在显示信息量方面不同层次的复杂性。在这里，我们停止了详细的静态地图。然而，这些数据可以通过交互式工具如[Plotly](https://plotly.com/python/maps/)或[Folium](https://python-visualization.github.io/folium/latest/getting_started.html)进一步探索和展示。
