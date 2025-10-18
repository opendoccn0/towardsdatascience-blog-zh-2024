# Python 中的空间插值

> 原文：[`towardsdatascience.com/spatial-interpolation-in-python-0864abca6d48`](https://towardsdatascience.com/spatial-interpolation-in-python-0864abca6d48)

反距离加权（IDW）是一种地理统计方法，旨在根据周围点的已知值在特定位置插值空间变量的未知值。IDW 背后的基本思想遵循 Tobler 的地理学第一定律，即“万物相互关联，但近者比远者更相关”。也就是说，已知值的空间单元与未知值的单元越接近，其对插值值的影响就越高。

在这篇文章中，我们测试 IDW 方法，以非洲为例推断缺失的国家级人口密度水平。为此，我使用由 Natural Earth 丰富并由人口估计值和精选的世界地图，然后人工删除几个数据点，我使用 IDW 进行推断。最后，我比较了原始和推断的删除人口密度值。

*所有图像均由作者创建。*

## 数据准备

在这里，我将依赖于 GeoPandas 内置的地图数据集，“naturalearth_lowres”。这是一张由 Natural Earth 提供并按国家级别人口估计值丰富全球地图。

一旦导入全球地图，让我们将其过滤到非洲。然后，计算每个国家的面积，并将其除以内置的人口估计值，以得到人口密度值。在这里，我们注意到适当面积的计算应包括首先将每个国家转换到局部坐标系中；然而，为了简化，我们现在跳过这一部分，专注于插值方面。

```py
# Library import
import geopandas as gpd
import numpy as np
import matplotlib.pyplot as plt

# Load world countries dataset
gdf = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))

# Filter for Africa
gdf_africa = gdf[gdf['continent'] == 'Africa']

gdf_africa['area'] = gdf_africa.geometry.area
gdf_africa['pop_density'] = gdf_africa['pop_est'] / gdf_africa['area']
gdf_africa.head(5)
```

![图片](img/a53fa51d182ad3cb1f7f83104889e2b4.png)

接下来，让我们创建非洲地图 GeoDataFrame 的副本，并选择几个随机国家。然后，将这些国家的人口密度值替换为 nan 以模拟缺失数据。

```py
# get a copy of the original data
gdf_africa_missing = gdf_africa.copy()

# Simulating missing data, with 4 randomly picked countries
# By introduce missing values
indices_to_replace = np.asarray([57, 78, 48, 65])  
gdf_africa_missing.loc[indices_to_replace, 'pop_density'] = np.nan
```

现在，让我们可视化非洲原始和人工修改的地图。

```py
# Show missing data
vmin = gdf_africa_missing.pop_density.min()
vmax = gdf_africa_missing.pop_density.max()

f, ax = plt.subplots(1, 2, figsize=(10, 5))

gdf_africa.plot(column='pop_density', ax=ax[0], cmap='pink', 
                edgecolor='k', vmin=vmin, vmax=vmax, legend=True)

gdf_africa_missing.plot(color='none', ax=ax[1], edgecolor='k')

gdf_africa_missing.plot(column='pop_density', ax=ax[1], cmap='pink',
                edgecolor='k', vmin=vmin, vmax=vmax, legend=True)

ax[0].set_title("Population density - Original", 
                fontsize = 12, pad = 12)
ax[1].set_title("Population density - Missing values", 
                fontsize = 12, pad = 12)

for aax in ax:
    aax.axis('off')
```

![图片](img/af1400a3fe6cdbfbf041ca5dbbb61273.png)

## 空间插值

数据准备完成后，是我们进行 IDW 插值以估计缺失人口密度值的时候了，如下所示。

```py
# Importing scipy
from scipy.spatial import cKDTree

# Defining e function to perform the IDW
def idw_interpolation(xi, yi, zi, xi_interp, yi_interp, power=2):
    tree = cKDTree(np.c_[xi, yi])
    # k nearest neighbors
    distances, idx = tree.query(np.c_[xi_interp, yi_interp], k=8)  
    weights = 1 / distances**power
    weights /= weights.sum(axis=1)[:, None]
    zi_interp = np.sum(weights * zi[idx], axis=1)
    return zi_interp

# Prepare data for interpolation
gdf_africa_interpol = gdf_africa_missing.copy()
known = gdf_africa_interpol[gdf_africa_interpol['pop_density'].notna()]
unknown = gdf_africa_interpol[gdf_africa_interpol['pop_density'].isna()]

xi = known.geometry.centroid.x.values
yi = known.geometry.centroid.y.values
zi = known['pop_density'].values

xi_interp = unknown.geometry.centroid.x.values
yi_interp = unknown.geometry.centroid.y.values

# Perform IDW interpolation
zi_interp = idw_interpolation(xi, yi, zi, xi_interp, yi_interp)

# Assign interpolated values back to the GeoDataFrame
gdf_africa_interpol.loc[gdf_africa_interpol['pop_density'].isna(),
                        'pop_density'] = zi_interp
```

经过仔细的计算后，让我们可视化非洲原始和插值地图，并尝试通过目测比较这两张地图。

```py
# Plot the results
f, ax = plt.subplots(1, 2, figsize=(10, 5))

gdf_africa.plot(column='pop_density', ax=ax[0], 
                cmap='pink', edgecolor='k',
                vmin=vmin, vmax=vmax, legend=True)

gdf_africa_interpol.plot(color='none', 
                ax=ax[1], edgecolor='k')

gdf_africa_interpol.plot(column='pop_density', ax=ax[1], 
                cmap='pink', edgecolor='k', 
                         vmin=vmin, vmax=vmax, legend=True)

ax[0].set_title("Population density - Original", 
                fontsize = 12, pad = 12)
ax[1].set_title("Population density - Interpolated", 
                fontsize = 12, pad = 12)

for aax in ax:
    aax.axis('off')
```

![图片](img/2f99ae5f117054b327318233c671ccf2.png)

初看，插值值看起来与原始值非常相似，这是一个好消息。为了进一步证实这一怀疑，让我们也创建一个相关性分析。

```py
# Compare original and interpolated values for missing countries
missing_countries = 
        set(gdf_africa_missing[gdf_africa_missing['pop_density'].isna(
                                                                )].name)

missing_original = 
        gdf_africa[gdf_africa.name.isin(missing_countries)][['name', 
                                         'pop_density']].set_index('name')

missing_interpol = 
        gdf_africa_interpol[gdf_africa_interpol.name.isin(missing_countries)]
                [['name', 'pop_density']].rename(columns={'pop_density': 
                'pop_density_interpol'}).set_index('name')

interpol_comparison = missing_original.merge(missing_interpol, 
                                             left_index=True, 
                                             right_index=True)

print(interpol_comparison.corr())

plt.plot(interpol_comparison.pop_density, 
         interpol_comparison.pop_density_interpol, 'o')
plt.xlabel("Original Population Density")
plt.ylabel("Interpolated Population Density")
plt.title("Comparison of Original and Interpolated Values")
plt.show()
```

![图片](img/d3ea7d9804f89d0fd3e091e3e3531d27.png)

支持并排地图比较的相关分析，显示了四个插值人口密度值与真实值之间的高度相关值。这很好地说明了即使使用 IDW 方法这样简短且简单的脚本也能有效地推断缺失的空间数据值。

## 结论

在这篇文章中，我们回顾了如何使用反距离加权法来推断缺失的空间数据记录的值。为此，我们使用了非洲的人口密度值作为样本，在人工删除一些数据点后，我们使用与原始真实信息高度相关的方法来插值它们的值，这种方法在许多实际场景中可能很有用，当我们真正缺失空间信息时。

如果您想提高在空间统计学和机器学习方面的技能，请查看我全新的书籍，**[地理空间数据科学基础 – 101 个实用的 Python 技巧和窍门](https://www.amazon.com/dp/B0DJ2HBWJY)!**
