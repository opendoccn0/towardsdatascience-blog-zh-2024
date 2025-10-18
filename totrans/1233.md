# 美国地质调查局 DEM 文件：如何使用 Python 加载、合并和裁剪

> 原文：[`towardsdatascience.com/usgs-dem-files-how-to-load-merge-and-crop-with-python-95cac546db91`](https://towardsdatascience.com/usgs-dem-files-how-to-load-merge-and-crop-with-python-95cac546db91)

### 快速成功数据科学

![美国地质调查局数字高程模型（作者）](img/12d320d0ee2182b189563b365b61e00c.png)

美国地质调查局数字高程模型（作者）

*数字高程模型 (DEM)* 是地球表面的 3D 数字表示。它记录了各种点的 *海平面以上高度*，这些高度可能通过传统的测量技术、激光雷达、卫星图像、航空摄影或 GPS 测量得到。DEM 通常以栅格格式存储，其中每个像素都有一个高程值。

DEM 是使用物理景观进行规划和决策的领域的必备工具。例如，用途包括地形测绘、水文建模、城市规划、环境研究和为虚拟现实、游戏和模拟创建逼真的地形模型。

美国地质调查局（USGS）提供 [免费 DEM](https://www.usgs.gov/tools/national-map-viewer) 可从 [国家地图下载器](https://apps.nationalmap.gov/downloader/) 下载。这些是无缝栅格文件，称为 *DEM TIFF* 或 *GeoTIFF*。虽然与标准照片 TIFF 类似，但这些文件包含嵌入的地理空间元数据。

在这个 *快速成功数据科学* 项目中，我们将为选定的地理区域准备一个 DEM TIFF 文件。这不会像从网站上下载文件那样简单。现有的 USGS 文件很少与您的研究区域相符。而且因为它们占用内存较多，您会希望尽可能多地裁剪它们。我们将使用 *[Rasterio](https://rasterio.readthedocs.io/en/latest/intro.html)* 库来完成这项任务，并将文件合并和裁剪到感兴趣区域（AOI）的多边形内。

* * *

## 定义感兴趣区域

我们在这里构建的 DEM 文件将用于研究密西西比州西南部的 Bayou Pierre 河流的水系和溪流网络。因此，我们的 AOI 应该包括河流的流域，有时也称为 *集水区* *面积*。

我们将使用下面的政府地图来确定这个 AOI 的大小。这将确保我们的边界框足够大，可以包含河流及其所有支流的终点。

![The Bayou Pierre sub-basin, courtesy of the Mississippi Department of Environmental Quality [1]](../Images/d6a125a6165c91553edca9b071c6e07c.png)

比利·皮埃尔次级流域，由 [密西西比州环境保护局](https://geology.deq.ms.gov/floodmaps/Projects/RiskMAP/?huc=08060203) 提供 [1]

* * *

## 下载 DEM 数据

美国地质调查局的 DEM TIFF 文件很大；我们在这里使用的是大约 60 MB 每个。我们将使用之前提到的*国家地图下载器*来下载文件。点击此处开始。

从启动窗口选择**Elevation Products (3DEP)**下的**1 弧秒 DEM**，如图所示：

![国家地图下载器启动窗口（作者）](img/a8d1976514cbc8045550a10f168e3336.png)

国家地图下载器启动窗口（作者）

> **注意**：这个低分辨率的数据集将减少内存需求并加快处理速度。

接下来，点击**输入坐标**按钮并输入以下 AOI 坐标：

![国家地图下载器坐标对话框（作者）](img/7812c1a35a6a19f7bfbff4ab1259526e.png)

国家地图下载器坐标对话框（作者）

点击**添加到地图**按钮。你应该会看到以下多边形出现：

![带有项目 AOI 多边形（紫色）的国家地图下载器选择地图（作者）](img/a0af863d1cdf52c332ee1a35f9859448.png)

带有项目 AOI 多边形（紫色）的国家地图下载器选择地图（作者）

这个框应该足够大，可以包含河流及其支流。

要获取覆盖此框的 DEM TIFF，点击蓝色**搜索产品**按钮。你将在**产品**选项卡下看到结果：

![国家地图下载器产品列表（作者）](img/aadae489691b8f16520fc6097060b206.png)

国家地图下载器产品列表（作者）

四个单独的 DEM TIFF 覆盖我们的 AOI。要查看每个文件的覆盖范围，将鼠标悬停在列表中的某个项目上。底部项目显示以下地图：

![第四个文件的 DEM TIFF 覆盖范围（灰色框）（作者）](img/a8a6d5b87a2b356f214a76e84f0fc1e1.png)

第四个文件的 DEM TIFF 覆盖范围（灰色框）（作者）

要创建一个裁剪到我们 AOI 的 DEM TIFF，我们需要下载所有四个文件，将它们合并成一个，然后裁剪合并后的文件到我们的边界框。

要下载文件，将它们添加到购物车（别担心，它们是免费的），然后点击**购物车**选项卡。点击**下载**列下的四个**蓝色链接**以完成过程。

![国家地图下载器 Cart 页面（作者）](img/5fc078da3cee2414d08428893af58465.png)

国家地图下载器 Cart 页面（作者）

记下下载位置，因为你需要将路径添加到代码中。

* * *

## 代码

下载了 DEM 文件后，是时候使用 Rasterio 库合并和裁剪它们了。以下代码是在 JupyterLab 中编写和修改的，来源于*[Automating GIS Processes](https://automating-gis-processes.github.io/CSC18/course-info/course-info.html)*课程([许可信息在此](https://automating-gis-processes.github.io/CSC18/course-info/License-terms.html))。

### Rasterio 库

Rasterio 是为读取、写入和分析地理空间栅格 __ 数据而设计的。*栅格*数据是一种用于捕获、存储和表示空间信息的数字结构。代表地面数据点的值存储在单元格或像素的矩阵中。示例数据集包括卫星图像和 DEM。

要使用 pip 安装 Rasterio，请使用：

`pip install rasterio`

要使用 conda 安装，请使用：

`conda install -c conda-forge rasterio`

### 导入库

你还需要安装[Matplotlib](https://matplotlib.org/stable/install/index.html)（用于绘图）、[GeoPandas](https://geopandas.org/en/stable/getting_started/install.html)（用于处理 shapefile 和多边形）和 Fiona（用于在不同格式之间转换和转换地理空间数据）。安装说明可以在前面的超链接中找到。Fiona 应该与 GeoPandas 一起安装。

这里是导入：

```py
import json
import matplotlib.pyplot as plt
import geopandas as gpd
from fiona.crs import from_epsg
from shapely.geometry import box

import rasterio
from rasterio.merge import merge
from rasterio.mask import mask
from rasterio.plot import show
```

### 加载 DEM TIFF 文件并检查元数据

以下代码加载我们之前下载的 USGS DEM TIFF 文件，并检查它们的某些统计信息。***您需要提供适合您系统的正确路径。***

```py
# Load the DEM TIFFs and Check the stats:

# List of DEM TIFFs:
tifs = ['D:Pictures_on_Ddrainage DEMsUSGS_1_n32w091_20220601.tif', 
        'D:Pictures_on_Ddrainage DEMsUSGS_1_n32w092_20230609.tif',
        'D:Pictures_on_Ddrainage DEMsUSGS_1_n33w091_20221121.tif',
        'D:Pictures_on_Ddrainage DEMsUSGS_1_n33w092_20221121.tif']

# Loop through TIFFs and print stats:
for tif in tifs:
    with rasterio.open(tif) as src: 
        # Get the array shape and size:
        dem_array = src.read(1)  # Read the first band
        array_shape = dem_array.shape
        array_size = dem_array.size

        # Get the Coordinate Reference System (CRS):
        dem_crs = src.crs

    # Print the results
    print(f"DEM File: {tif}")
    print(f"Array Shape: {array_shape}")
    print(f"Array Size: {array_size}")
    print(f"CRS: {dem_crs}")
    print()
```

```py
DEM File: D:Pictures_on_Ddrainage DEMsUSGS_1_n32w091_20220601.tif
Array Shape: (3612, 3612)
Array Size: 13046544
CRS: EPSG:4269

DEM File: D:Pictures_on_Ddrainage DEMsUSGS_1_n32w092_20230609.tif
Array Shape: (3612, 3612)
Array Size: 13046544
CRS: EPSG:4269

DEM File: D:Pictures_on_Ddrainage DEMsUSGS_1_n33w091_20221121.tif
Array Shape: (3612, 3612)
Array Size: 13046544
CRS: EPSG:4269

DEM File: D:Pictures_on_Ddrainage DEMsUSGS_1_n33w092_20221121.tif
Array Shape: (3612, 3612)
Array Size: 13046544
CRS: EPSG:4269
```

文件大小和形状相同，并且具有相同的[坐标参考系统](https://docs.qgis.org/3.34/en/docs/gentle_gis_introduction/coordinate_reference_systems.html)（CRS），用于投影到平面上。

### 合并 DEM TIFF 文件

现在我们使用 Rasterio 将四个文件合并成一个。代码打开每个 TIFF，将其追加到列表中，然后将列表传递给 Rasterio 的`merge()`方法。

```py
# Merge the individual DEM TIFFs into a single file:

# Assign list to hold opened tifs:
src_files_to_mosaic = []

# Create mosaic:
for tif in tifs:
    src = rasterio.open(tif)
    src_files_to_mosaic.append(src)

mosaic, out_trans = merge(src_files_to_mosaic)
```

`merge()`方法结合所有栅格，处理重叠并拼接它们，同时确保它们根据其地理坐标正确对齐。然后它返回两个对象。

`mosaic`变量表示合并的栅格数据。`out_trans`变量是拼合图的变换矩阵，它包括地理信息，如起点、像素大小和旋转。

这个仿射变换矩阵对于保持裁剪后的 DEM 的空间完整性至关重要。它描述了如何将像素坐标映射到地理坐标，调整 CRS 以匹配裁剪后的新空间范围。这意味着裁剪后的 DEM 的地理坐标与原始 DEM 的坐标系相匹配。

接下来，我们从 TIFF 文件中复制元数据并将其嵌入到保存的合并 TIFF 版本中。然后我们展示合并后的图像。

```py
# Copy metadata from one of the DEM TIFFs
# (assumes all have the same metadata):

meta = src_files_to_mosaic[0].meta.copy()
meta.update({'driver': 'GTiff',
             'height': mosaic.shape[1],
             'width': mosaic.shape[2],
             'transform': out_trans})

# Save the mosaic as a new GeoTIFF file:
output_file = 'merged_mosaic.tif'
with rasterio.open(output_file, "w", **meta) as dest:
    dest.write(mosaic)

# Show the mosaic
show(mosaic, cmap='terrain');
```

第一行从`src_files_to_mosaic`列表中的第一个栅格文件复制元数据。复制元数据确保对`meta`所做的任何更改都不会影响原始元数据。

下一行更新了复制的元数据，包括文件格式（设置为`'GTiff'`（GeoTIFF）），然后设置拼合图的行数（高度）和列数（宽度），并更新变换矩阵。

要将数据保存为名为`_merged*mosaic.tif*`的新文件，请使用 Rasterio 以指定的元数据（`**meta**`）打开新文件。`'w'`表示文件以*写入模式*打开。

我们最后通过使用 `terrain` 色彩映射来展示拼贴图：

![四个 DEM TIFF 文件合并成一个（作者）](img/5c0fe97f1374269c84ef86b87bc088d0.png)

四个 DEM TIFF 文件合并成一个（作者）

### 裁剪合并的文件

我们将使用矩形多边形将合并的文件裁剪到 Bayou Pierre 水系的范围。我们将把这个框作为 Geopandas 的 GeoDataFrame 加载，并给它与 DEM TIFF 相同的坐标系。以下代码将提取框的四个坐标，以 Rasterio 兼容的格式。

```py
# Prepare the bounding box for the AOI:

# Coordinates (lat-lon) for cropping:
minx, miny = -91.255, 31.6
maxx, maxy = -90.32, 32.25
bbox = box(minx, miny, maxx, maxy)

# Load bounding box into a GeoDataFrame:
geo = gpd.GeoDataFrame({'geometry': bbox}, 
                       index=[0], 
                       crs=from_epsg(4269))

def get_features(gdf):
    """Parse GDF features for use with Rasterio."""
    return [json.loads(gdf.to_json())['features'][0]['geometry']]

coords = get_features(geo)
print(coords)
```

这是 Rasterio 兼容的输出：

```py
[{'type': 'Polygon', 'coordinates': [[[-90.32, 31.6], [-90.32, 32.25], [-91.255, 32.25], [-91.255, 31.6], [-90.32, 31.6]]]}]
```

现在我们需要将合并的文件裁剪到这个框中。我们通过 Rasterio 的 `mask()` 方法来完成这个任务，该方法接受合并的文件和框坐标，并返回一个图像以及转换元数据。然后我们重复创建新输出文件并展示结果的过程。

```py
# Crop the merged DEM TIFF file:

# Path to file:
dem_file = 'merged_mosaic.tif'

# Open the DEM file:
with rasterio.open(dem_file) as src:
    # Clip the DEM file to the bounding box coords:
    out_img, out_transform = mask(dataset=src, 
                                  shapes=coords, 
                                  crop=True)

    # Update the metadata with the new transform and shape
    out_meta = src.meta.copy()
    out_meta.update({'driver': 'GTiff',
                     'height': out_img.shape[1],
                     'width': out_img.shape[2],
                     'transform': out_transform})

    # Save the cropped DEM:
    cropped_output = 'cropped_dem.tif'
    with rasterio.open(cropped_output, 'w', **out_meta) as dest:
        dest.write(out_img)

# Show the cropped DEM: 
with rasterio.open(cropped_output) as cropped_src: 
    fig, ax = plt.subplots(figsize=(10, 10)) 
    img = rasterio.plot.show(cropped_src, 
                             ax=ax, 
                             cmap='terrain') 
    # Add a color bar:
    cbar = plt.colorbar(img.get_images()[0], 
                        ax=ax, 
                        orientation='vertical', 
                        fraction=0.03, 
                        pad=0.04) 
    cbar.set_label('Elevation (meters)', 
                   rotation=270, 
                   labelpad=15)
    ax.set_title('DEM of Bayou Pierre Watershed')
    ax.set_xlabel('Longitude')
    ax.set_ylabel('Latitude')
```

![裁剪到感兴趣区域的最终 DEM TIFF（作者）](img/20d581d6ecbcfbc8fdbf1e77e994bb6f.png)

最终裁剪到感兴趣区域的 DEM TIFF（作者裁剪）

主要任务已完成。我们现在有一个裁剪到我们感兴趣区域的 DEM TIFF。从这个文件中，我们可以生成派生产品，例如 Bayou Pierre 河系的一次流累积图：

![AOI 的第一次流累积图（作者使用 Pysheds 库）](img/0f10208885b2effbff2cc888edee3bc8.png)

AOI 的第一次流累积图（作者使用 Pysheds 库）

接下来，我们将用一些参考线和标记来装饰我们的 DEM TIFF。

### 利用 DEM TIFF

作为附加项目，让我们添加克莱伯恩县的边界并标记县内的最高海拔点。

对于边界多边形，我们将使用 *shapefile*。这是在地理信息系统中存储矢量数据的一种广泛使用的格式。您可以在此处了解更多信息：

> [**用 Shapefiles 优化您的地图**](https://python.plainenglish.io/shape-up-your-maps-with-shapefiles-8fb3d9403e16)

下面是此操作的完整注释代码。您可以从 [美国人口普查局](https://catalog.data.gov/dataset/2022-cartographic-boundary-file-shp-current-county-and-equivalent-for-united-states-1-500000) 下载县 shapefile（_cb_2022_us_county*500k.zip*）。

```py
# Plot a DEM with a county boundary.
# Mark the highest point in the county.

import rasterio
import rasterio.mask
import geopandas as gpd
import matplotlib.pyplot as plt
from rasterio.plot import show
from shapely.geometry import mapping, box
import numpy as np
from matplotlib.lines import Line2D

# Load the county shapefile:
COUNTY_NAME = 'Claiborne'
SHAPEFILE_NAME = 'cb_2022_us_county_500k.zip'

county_gdf = gpd.read_file(SHAPEFILE_NAME)
county_gdf.head()

# Examine the GDF and use the proper column name for county name:
# county_gdf.head()
county_col = 'NAME'  # This name is unique to shapefile!

county = county_gdf[(county_gdf[county_col] == COUNTY_NAME)]

# Read the DEM TIFF file:
with rasterio.open('cropped_dem.tif') as cropped_src:

    # Ensure the shapefile is in the same CRS as the DEM:
    if county.crs != cropped_src.crs:
        county = county.to_crs(cropped_src.crs)

    # Get the bounding box of the DEM:
    dem_bounds = cropped_src.bounds
    dem_bbox = box(dem_bounds.left, 
                   dem_bounds.bottom, 
                   dem_bounds.right, 
                   dem_bounds.top)

    # Clip the shapefile to the bounding box of the DEM.
    # In case the county is larger than the DEM coverage.
    county_clipped = county.clip(dem_bbox)

    # Mask the DEM using the polygon:
    geoms = [mapping(geom) for geom in county_clipped.geometry]
    out_image, out_transform = rasterio.mask.mask(cropped_src, 
                                                  geoms, 
                                                  crop=True)

    # Extract the max elevation value and its location:
    max_elev = np.max(out_image)
    max_index = np.argmax(out_image)
    max_coords = np.unravel_index(max_index, out_image.shape[1:])

    # Print the max elevation for reference:
    print(f"Maximum elevation in county is: {max_elev:.2f} m")

    # Convert array coordinates to geospatial coordinates
    max_lon, max_lat = rasterio.transform.xy(out_transform, 
                                             max_coords[0], 
                                             max_coords[1])

    # Plot the DEM and the county polygon
    fig, ax = plt.subplots(figsize=(10, 10))
    img = show(cropped_src, ax=ax, cmap='terrain')

    # Create a colorbar with a legend
    cbar = plt.colorbar(img.get_images()[0], 
                        ax=ax, 
                        orientation='vertical', 
                        fraction=0.03, 
                        pad=0.04)
    cbar.set_label('Elevation (meters)', rotation=270, labelpad=15)

    # Plot the county polygon
    county_clipped.plot(ax=ax, 
                        facecolor='none', 
                        edgecolor='red', 
                        linewidth=1)

    # Plot the maximum elevation point
    ax.plot(max_lon, max_lat, 
            'bo', 
            markersize=10, 
            label='Max Elevation')

    # Create custom legend handles
    custom_lines = [Line2D([0], [0], 
                           color='red', 
                           lw=2, 
                           label=f'{COUNTY_NAME} County Boundary'),
                    Line2D([0], [0], 
                           marker='o', 
                           color='w', 
                           markerfacecolor='blue', 
                           markersize=10, 
                           label='Max Elevation')]

    # Set title and labels
    plt.title(f'USGS DEM with {COUNTY_NAME} County Boundary')
    plt.xlabel('Longitude')
    plt.ylabel('Latitude')

    # Show the plot with the legend
    plt.legend(handles=custom_lines)
    plt.show()
```

![带有克莱伯恩县边界和最高点的 DEM（作者）](img/ea9cd4b35812e572a516d4b464fb1666.png)

带有克莱伯恩县边界和最高点的 DEM（作者）

克莱伯恩县的最高点是 135 米（443 英尺）。在我长大的过程中，我总是听说最高点在日落山地区，如图中蓝色圆圈所示。然而，日落山只有 119 米（390 英尺）。这个都市传说可能起源于日落山靠近县治，这意味着更多的人知道它。真正的最高点在偏远的地方！

![蓝色圆圈圈出的日落山区域的 DEM（作者）](img/94069485da1f1d9e9bde009505a8a92e.png)

蓝色圆圈标注的日落山区域 DEM（作者绘制）

除了有趣和有用之外，DEM 还可以制作出一些优秀的艺术作品。我曾看到一块厚玻璃上刻有 DEM，非常吸引人。

* * *

## 摘要

数字高程模型（DEM）是捕获地球表面某部分海拔高度的数字文件。美国地质调查局（USGS）为国内区域免费提供这些文件。它们以 DEM TIFF（GeoTIFFS）的栅格格式提供。

DEM 对城市规划、洪水平原制图、环境研究等非常有用。它们还可以用于虚拟现实应用中的地形建模。

在这个项目中，我们学习了如何下载多个 DEM 文件，将它们合并成一个单一拼贴，并使用边界多边形裁剪拼贴。我们还学习了如何查询文件中的高程数据，并用政治边界进行标注。

* * *

## 数据许可

[1] **Bayou Pierre 子流域地图**：使用许可由：Stephen Champlin，RPG，地理空间资源部/洪水制图主任，密西西比州环境保护局（MDEQ）办公室地质处授予，[`geology.deq.ms.gov/floodmaps`](http://geology.deq.ms.gov/floodmaps)。

* * *

## 感谢！

感谢阅读，并请关注我，未来将有更多 *快速成功数据科学* 项目。如果您觉得这篇文章有用，请鼓掌（最多允许 50 次鼓掌），高亮文本或留下评论。您的参与帮助作者获得更多收益，我们非常感激。
