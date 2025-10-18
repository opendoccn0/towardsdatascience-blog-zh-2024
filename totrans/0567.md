# 如何在卫星影像中检测洪水，案例研究：迪拜洪水

> 原文：[`towardsdatascience.com/how-to-detect-floods-in-satellite-imagery-case-study-dubai-flooding-831cdf425a22`](https://towardsdatascience.com/how-to-detect-floods-in-satellite-imagery-case-study-dubai-flooding-831cdf425a22)

周末期间，当我浏览我的 Twitter 动态时，看到了关于迪拜机场在一场罕见的暴风雨中发生洪水的新闻（24 小时内降雨量超过 250 毫米！！）。我希望找到清晰的卫星图像来展示一种简单的区分洪水和非洪水区域的方法。幸运的是，Sentinel-2 在 4 月 7 日（洪水前事件）和 17 日（洪水后事件）捕捉到了两张图像，大部分时间迪拜上空都是无云的。这些图像激发了我写一篇关于使用卫星图像检测洪水事件的故事的兴趣。

在这篇文章中，我们首先使用 Python 脚本下载迪拜一个洪水地点的 Sentinel-2 影像。然后，我们将使用 rasterio 包读取影像，并使用近红外和绿色波段计算归一化差异水指数（NDWI）。之后，我们将绘制洪水前和洪水后图像的 NDWI 直方图。比较这些直方图将揭示洪水前图像中的干燥区域如何在洪水后图像中转变为湿润区域。最后，我们将使用从直方图分析中提取的阈值来分离洪水像素，并绘制洪水区域地图。如果这听起来很有趣，请继续阅读！

## 目录

1.  🌅 **引言**

1.  💾 **下载 Sentinel-2 影像**

1.  ⚙️ **多光谱波段裁剪和堆叠**

1.  📐 **计算归一化差异水指数（NDWI**）

1.  📊 **NDWI 直方图**

1.  🗺️ **洪水区域可视化**

1.  **📄 结论**

1.  **📚 参考文献**

### 🌅 **引言**

从空中监测洪水是一项相当具有挑战性的任务，但它提供了许多好处。主要的挑战是，大多数洪水事件都发生在多云的天空下，这是由大雨和溢出的河流和运河造成的。这种云层常常使得在可见光和红外波段中获取清晰的图像变得很困难。

然而，准确的洪水检测为机构和保险公司提供了许多好处。准确识别洪水区域可以优先制定疏散计划。保险公司还可以评估洪水风险，从而影响其商业策略并确定保险费率。

虽然使用合成孔径雷达（SAR）图像检测洪水通常更容易，因为 SAR 能够穿透云层，但可见光和近红外图像提供了更多的细节。

在这篇文章中，我们将探讨迪拜最近的洪水事件，并使用 Sentinel-2 图像来识别洪水区域。如果你对学习如何在迪拜机场洪水等事件中检测和监测洪水区域感兴趣，这篇文章适合你！

### 💾 **下载 Sentinel-2 影像**

在本文中，我们将下载两个在迪拜洪水地区拍摄的 Sentinel-2 图像：一个在洪水事件之前，以评估洪水事件前的状况，另一个在 4 月 17 日的洪水事件期间。

我在其他文章中已经介绍了下载特定区域（AOI）和日期范围内的 Sentinel-2 影像的过程。您可以参考那些文章以获取详细说明，特别是以下这些：

> [**使用 Google Colab 在 Python 中下载 Sentinel-2 影像（更新至 2023 年 11 月）**](https://medium.com/@mahyar.aboutalebi/downloading-sentinel-2-imagery-in-python-with-google-colab-updated-nov-2023-f21d75a92407)
> 
> [**如何在 R 中下载 Sentinel-2 影像（更新至 2024 年 1 月）**](https://medium.com/@mahyar.aboutalebi/how-to-download-sentinel-2-images-in-r-updated-january-2024-c6dafa0a77fd)

这里是下载这两个图像到两个不同文件夹（洪水前和洪水后）时使用的信息：

**洪水前图像信息：**

***卫星 =** "SENTINEL-2"*

***level =** "S2MSI2A"*

_**aoi_point =**"POINT(54.942601 24.918222)"_

_**开始日期 =** "2024–04–06"_

_**结束日期 =** "2024–04–08"_

_**产品 ID: "**S2A_MSIL2A_20240407T064621_N0510_R020*T40RBN*"

**洪水后图像信息：**

***卫星 =** "SENTINEL-2"*

***level =** "S2MSI2A"*

_**aoi_point =**"POINT(54.942601 24.918222)"_

_**开始日期 =** "2024–04–16"_

_**结束日期 =** "2024–04–18"_

***产品 ID:*** "_S2A_MSIL2A_20240417T064631_N0510_R020*T40RBN*"

如果您正确地遵循了下载步骤，您应该在您的文件夹中找到这些文件：

![内容文件夹的快照，图片由作者提供](img/8eed608d170e6af93243e528ead1a89c.png)

内容文件夹的快照，图片由作者提供

### ⚙️ 多光谱波段裁剪和堆叠

在下载整个场景的 RGB 和 NIR 波段之后，我们可以将它们裁剪到迪拜的洪水区域，以减少计算时间并增强洪水区域的可见性。我在 AOI 点周围生成了一个半径为 4 公里的缓冲区（经度：*54.942601*，纬度：*24.918222*），然后将图像裁剪到该缓冲区多边形，并使用“⚙️ **处理 Sentinel-2 影像（裁剪和降尺度）”**部分描述的方法进行堆叠。[这里](https://medium.com/towards-data-science/satellites-can-see-invisible-lava-flows-and-active-wildires-but-how-python-371915464d1c)。按照这些步骤，您应该在内容文件夹中找到裁剪和堆叠的文件：

![内容文件夹的快照，图片由作者提供](img/bbfa20737cea60869a277b5c62d59a75.png)

内容文件夹的快照，图片由作者提供

在我们开始计算 NDWI 之前，让我们可视化一下洪水事件前后拍摄的图像所获得的结果：

```py
import rasterio
import matplotlib.pyplot as plt
from matplotlib.colors import LinearSegmentedColormap

# Load the raster files
with rasterio.open('Pre_Flood/stacked_SR.tif') as src:
  red = src.read(1)
  green = src.read(2)
  blue = src.read(3)
  gain =2
  red_n = np.clip(red * gain / 10000, 0, 1)
  green_n = np.clip(green * gain / 10000, 0, 1)
  blue_n = np.clip(blue * gain / 10000, 0, 1)
  rgb_composite_Pre_Flood = np.dstack((red_n, green_n, blue_n))

with rasterio.open('Post_Flood/stacked_SR.tif') as src:
    red = src.read(1)
    green = src.read(2)
    blue = src.read(3)
    gain =2
    red_n = np.clip(red * gain / 10000, 0, 1)
    green_n = np.clip(green * gain / 10000, 0, 1)
    blue_n = np.clip(blue * gain / 10000, 0, 1)
    rgb_composite_Post_Flood = np.dstack((red_n, green_n, blue_n))

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(20, 20))

im1 = ax1.imshow(rgb_composite_Pre_Flood)
im2 = ax2.imshow(rgb_composite_Post_Flood)

ax1.set_title('Sentinel-2 (RGB) April 7th, 2024 (Pre Flood)')
ax2.set_title('Sentinel-2 (RGB) April 17th, 2024 (Post Flood)')

ax1.set_xticks([])
ax1.set_yticks([])
ax2.set_xticks([])
ax2.set_yticks([])

plt.show()
```

输出将包括：

![4 月 7 日（洪水前）和 4 月 17 日（洪水后）拍摄的 Sentinel-2 影像，由作者可视化。](img/bb7a9d81c85998f5a2eccac3da24dc19.png)

洪水前（4 月 7 日）和洪水后（4 月 17 日）拍摄的 Sentinel-2 图像，由作者可视化。

你在这里看到的不同（4 月 17 日捕获的图像中的绿色像素）对应于洪水区域。但我们如何将它们与背景区分开来？我们将在下一步解决这个问题。

### 📐 **NDWI 的计算**

在这一步，我们使用下载的图像中的近红外（NIR）和绿色波段创建一个新的层，称为 NDWI（归一化差异水指数）。NDWI 是卫星图像中用于检测和跟踪水域的广泛使用的指数。它对洪水映射、水资源管理和湿地观测等任务很有用。NDWI 的计算使用一个简单的公式：

*NDWI* = (*Green-NIR*)/(*Green+NIR*)

NDWI 中的正值表示水像素，而负值表示非水像素。换句话说，与 NDWI 地图中的非水区域相比，水域区域更亮。您可以使用以下代码行在 Python 中计算 NDWI：

洪水前（4 月 10 日）：

```py
import rasterio
from rasterio.mask import mask
import numpy as np
from shapely.geometry import box, shape
from rasterio.features import geometry_mask

# Define paths to Green and NIR images
green_path = "Pre_Flood/T40RBN_20240407T064621_B03_10m.jp2"
nir_path = "Pre_Flood/T40RBN_20240407T064621_B08_10m.jp2"

# Define AOI
aoi_polygon_wkt = "POLYGON ((54.9029 24.9542, 54.9823 24.9542, 54.9823 24.8822, 54.9029 24.8822, 54.9029 24.9542))"

# Convert WKT to GeoPandas 
aoi_geom = loads(aoi_polygon_wkt)
aoi_gdf = gpd.GeoDataFrame({'geometry': [aoi_geom]})
aoi_gdf.crs = 'EPSG:4326'

# Read Rasters
with rasterio.open(green_path) as src_green:
    with rasterio.open(nir_path) as src_nir:
        input_crs = src_nir.crs
        aoi_gdf = aoi_gdf.to_crs(input_crs)

        # Mask the Green and NIR images with AOI
        green, green_transform = mask(src_green, aoi_gdf.geometry, crop=True)
        nir, nir_transform = mask(src_nir, aoi_gdf.geometry, crop=True)

        # Calculate NDWI
        ndwi = (green.astype(float) - nir.astype(float)) / (green.astype(float) + nir.astype(float))

        # Define the metadata for NDWI
        ndwi_meta = src_nir.meta.copy()
        ndwi_meta.update({"driver": "GTiff",
                          "dtype": "float32",
                          "height": ndwi.shape[1],
                          "width": ndwi.shape[2],
                          "transform": nir_transform})

        # Write the clipped NDWI image
        with rasterio.open("Pre_Flood/NDWI.tif", "w", **ndwi_meta) as dst:
          dst.write(ndwi)
```

洪水后（4 月 17 日）：

```py
import rasterio
from rasterio.mask import mask
import numpy as np
from shapely.geometry import box, shape
from rasterio.features import geometry_mask

# Define paths to Green and NIR images
green_path = "Post_Flood/T40RBN_20240417T064631_B03_10m.jp2"
nir_path = "Post_Flood/T40RBN_20240417T064631_B08_10m.jp2"

# Define AOI
aoi_polygon_wkt = "POLYGON ((54.9029 24.9542, 54.9823 24.9542, 54.9823 24.8822, 54.9029 24.8822, 54.9029 24.9542))"

# Convert WKT to GeoPandas 
aoi_geom = loads(aoi_polygon_wkt)
aoi_gdf = gpd.GeoDataFrame({'geometry': [aoi_geom]})
aoi_gdf.crs = 'EPSG:4326'

# Read Rasters
with rasterio.open(green_path) as src_green:
    with rasterio.open(nir_path) as src_nir:
        input_crs = src_nir.crs

        aoi_gdf = aoi_gdf.to_crs(input_crs)

        # Mask the Green and NIR images with AOI
        green, green_transform = mask(src_green, aoi_gdf.geometry, crop=True)
        nir, nir_transform = mask(src_nir, aoi_gdf.geometry, crop=True)

        # Calculate NDWI
        ndwi = (green.astype(float) - nir.astype(float)) / (green.astype(float) + nir.astype(float))

        ndwi_meta = src_nir.meta.copy()
        ndwi_meta.update({"driver": "GTiff",
                          "dtype": "float32",
                          "height": ndwi.shape[1],
                          "width": ndwi.shape[2],
                          "transform": nir_transform})

        # Write the clipped NDWI image
        with rasterio.open("Post_Flood/NDWI.tif", "w", **ndwi_meta) as dst:
          dst.write(ndwi)
```

现在你的内容文件夹中应该有了 NDWI 文件：

![内容文件夹的快照，图片由作者提供](img/f8d7aa3eec6600831e81a5e66f9d41b9.png)

内容文件夹的快照，图片由作者提供

在深入分析这两个 NDWI 层的直方图之前，让我们首先绘制并比较洪水前后真彩色图像中的 NDWI。这将帮助我们确定水像素是否可检测，并在 NDWI 图像中显得更亮：

```py
import rasterio
import matplotlib.pyplot as plt
from matplotlib.colors import LinearSegmentedColormap

# Load the raster files
with rasterio.open('Pre_Flood/stacked_SR.tif') as src:
  red = src.read(1)
  green = src.read(2)
  blue = src.read(3)
  gain =2
  red_n = np.clip(red * gain / 10000, 0, 1)
  green_n = np.clip(green * gain / 10000, 0, 1)
  blue_n = np.clip(blue * gain / 10000, 0, 1)
  rgb_composite_Pre = np.dstack((red_n, green_n, blue_n))

with rasterio.open('Pre_Flood/NDWI.tif') as src:
    ndwi_Pre = src.read(1)

with rasterio.open('Post_Flood/stacked_SR.tif') as src:
  red = src.read(1)
  green = src.read(2)
  blue = src.read(3)
  gain =2
  red_n = np.clip(red * gain / 10000, 0, 1)
  green_n = np.clip(green * gain / 10000, 0, 1)
  blue_n = np.clip(blue * gain / 10000, 0, 1)
  rgb_composite_Post = np.dstack((red_n, green_n, blue_n))

with rasterio.open('Post_Flood/NDWI.tif') as src:
    ndwi_Post = src.read(1)

cmap = LinearSegmentedColormap.from_list("white_to_black", ["black", "white"])

fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2, figsize=(10, 10))

# Plot the rasters
im1 = ax1.imshow(rgb_composite_Pre)
im2 = ax2.imshow(ndwi_Pre, cmap=cmap)
im3 = ax3.imshow(rgb_composite_Post)
im4 = ax4.imshow(ndwi_Post, cmap=cmap)

ax1.set_title('Sentinel-2 (RGB) April 7th, 2024 (Pre Flood)')
ax2.set_title('Sentinel-2 (NDWI) April 7th, 2024 (Pre Flood)')
ax3.set_title('Sentinel-2 (RGB) April 17th, 2024 (Post Flood)')
ax4.set_title('Sentinel-2 (NDWI) April 17th, 2024 (Post Flood)')

ax1.set_xticks([])
ax1.set_yticks([])
ax2.set_xticks([])
ax2.set_yticks([])
ax3.set_xticks([])
ax3.set_yticks([])
ax4.set_xticks([])
ax4.set_yticks([])

plt.show()
```

输出将是：

![洪水前（4 月 7 日）和洪水后（4 月 17 日）的 Sentinel-2 RGB 图像（左）与 Sentinel-2 NDWI（右）的对比，由作者可视化。](img/bfc75229495fe7b92de2d9e746476526.png)

洪水前（4 月 7 日）和洪水后（4 月 17 日）的 Sentinel-2 RGB 图像（左）与 Sentinel-2 NDWI（右）的对比，由作者可视化。

通过比较 RGB 图像与 NDWI 地图，你可以观察到亮度较高的像素明显表示洪水区域，而较暗的像素表示非洪水区域。

### 📊 **NDWI 直方图**

在 NDWI 地图中区分水像素有几种方法，一种简单的方法是检查 NDWI 的直方图。通常，我们期望在 NDWI 直方图中看到两个不同的群体（或峰值）——一个用于水像素，另一个用于非水像素。让我们绘制洪水前后两个事件（洪水前和洪水期间）的 NDWI 直方图，以观察是否出现这种模式：

```py
import rasterio
import matplotlib.pyplot as plt
import numpy as np

def read_raster_data(raster_path):
    """Read raster data and return as a 1D numpy array."""
    with rasterio.open(raster_path) as src:
        data = src.read(1)

        no_data_value = src.nodata
        if no_data_value is not None:
            data = data[data != no_data_value]
        data = data.flatten()

    return data

# Paths to NDWI
ndwi_pre_path = 'Pre_Flood/NDWI.tif'
ndwi_post_path = 'Post_Flood/NDWI.tif'

# Read  data
ndwi_pre_data = read_raster_data(ndwi_pre_path)
ndwi_post_data = read_raster_data(ndwi_post_path)

# Plotting
plt.figure(figsize=(10, 6))

plt.hist(ndwi_pre_data, bins=50, color='salmon', edgecolor='black', alpha=0.5, label='NDWI Pre-Flood (April 7th, 2024)')
plt.hist(ndwi_post_data, bins=50, color='skyblue', edgecolor='black', alpha=0.5, label='NDWI Post-Flood (April 17th, 2024)')

plt.title('Histogram of NDWI Pre-Flood and Post-Flood')
plt.xlabel('NDWI Value')
plt.ylabel('Frequency')

plt.legend()

plt.show()
```

直方图将是：

![洪水前后事件 NDWI 地图的直方图，图片由作者提供](img/5e73ad035739095c0d11ca51a3a2039a.png)

洪水前后事件 NDWI 地图的直方图，图片由作者提供

如预期，我们在每个事件的直方图中观察到两个不同的群体。一个峰值位于负值区域，对应非水像素（包括土壤、云层等），而另一个峰值位于正值区域，代表水像素（如海洋和洪水区域）。有趣的是，一些非水像素（位于负值区域）在洪水前事件（红色条形）中已经移动到洪水后图像的正值区域（蓝色条形）。这些是我们希望从背景中分离出来的像素。通过隔离 NDWI 值大于 0.1 的像素，我们预计可以从洪水后图像中提取洪水像素。这项任务将在下一步中解决。

### 🗺️ **洪水区域可视化**

如前所述步骤所示，在洪水事件期间捕获的图像的 NDWI 直方图中，我们观察到两个明显的峰值和群体。分隔这两个群体的阈值可以用来检测洪水像素并将它们与背景区分开来。有了这些信息，我们可以生成一个二值层：NDWI 值大于我们的阈值（NDWI>0.1）的像素表示洪水区域，而 NDWI 值低于阈值的像素表示非洪水区域：

```py
import rasterio
import matplotlib.pyplot as plt
from matplotlib.colors import LinearSegmentedColormap

# Load the raster
with rasterio.open('Post_Flood/stacked_SR.tif') as src:
  red = src.read(1)
  green = src.read(2)
  blue = src.read(3)
  gain =2
  red_n = np.clip(red * gain / 10000, 0, 1)
  green_n = np.clip(green * gain / 10000, 0, 1)
  blue_n = np.clip(blue * gain / 10000, 0, 1)
  rgb_composite_n = np.dstack((red_n, green_n, blue_n))

with rasterio.open('Post_Flood/NDWI.tif') as src:
    ndwi = src.read(1)

# NDWI threshold
ndwi_threshold = 0.1
ndwi_masked = np.where(ndwi > ndwi_threshold, 1, np.nan)

cmap = ListedColormap(["blue"])

fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(20, 20))

im1 = ax1.imshow(rgb_composite_n)
im2 = ax2.imshow(ndwi_masked, cmap=cmap)

ax1.set_title('Sentinel-2 (RGB) April 17th, 2024 (Post Flood)')
ax2.set_title('Sentinel-2 (Masked NDWI) April 17th, 2024 (Post Flood)')

ax1.set_xticks([])
ax1.set_yticks([])
ax2.set_xticks([])
ax2.set_yticks([])

plt.show()
```

洪水地图将包括：

![Sentinel-2 RGB 图像（左侧）与洪水区域（右侧）对比，展示为作者可视化后的效果（洪水后期间，4 月 17 日）](img/b517d3693576450d197bb0686b7f3263.png)

Sentinel-2 RGB 图像（左侧）与洪水后时期（4 月 17 日）的洪水区域（右侧）对比，展示为作者可视化后的效果。

您对简单分类方法与识别 RGB 图像中可见的洪水区域的性能有何看法？

让我们通过添加洪水前的图像并展示它们并排比较来完成可视化：

```py
import rasterio
import matplotlib.pyplot as plt
from matplotlib.colors import LinearSegmentedColormap
from matplotlib.colors import ListedColormap

# Load the raster files
with rasterio.open('Post_Flood/stacked_SR.tif') as src:
  red = src.read(1)
  green = src.read(2)
  blue = src.read(3)
  gain =2
  red_n = np.clip(red * gain / 10000, 0, 1)
  green_n = np.clip(green * gain / 10000, 0, 1)
  blue_n = np.clip(blue * gain / 10000, 0, 1)
  rgb_composite_Post = np.dstack((red_n, green_n, blue_n))

with rasterio.open('Post_Flood/NDWI.tif') as src:
    ndwi_post = src.read(1)

with rasterio.open('Pre_Flood/stacked_SR.tif') as src:
  red = src.read(1)
  green = src.read(2)
  blue = src.read(3)
  gain =2
  red_n = np.clip(red * gain / 10000, 0, 1)
  green_n = np.clip(green * gain / 10000, 0, 1)
  blue_n = np.clip(blue * gain / 10000, 0, 1)
  rgb_composite_Pre = np.dstack((red_n, green_n, blue_n))

# NDWI threshold
ndwi_threshold = 0.1
ndwi_post_masked = np.where(ndwi_post > ndwi_threshold, 1, np.nan)

cmap = LinearSegmentedColormap.from_list("white_to_black", ["black", "white"])
cmap_binary = ListedColormap(["blue"])

fig, (ax1, ax2,ax3) = plt.subplots(1, 3, figsize=(20, 20))

im1 = ax1.imshow(rgb_composite_Pre)
im2 = ax2.imshow(rgb_composite_Post)
im3 = ax3.imshow(ndwi_post_masked, cmap=cmap_binary)

ax1.set_title('Sentinel-2 (RGB) April 7th, 2024 (Pre Flood)')
ax2.set_title('Sentinel-2 (RGB) April 17th, 2024 (Post Flood)')
ax3.set_title('Sentinel-2 (Masked NDWI) April 17th, 2024 (Post Flood)')

plt.show()
```

地图将包括：

![洪水前 Sentinel-2 RGB 图像（左侧）、洪水后 Sentinel-2 RGB 图像（中间）和洪水后时期的洪水区域（右侧）的对比，展示为作者可视化后的效果](img/cad1cea0a4c9ca05f836fdae76b8103f.png)

洪水前 Sentinel-2 RGB 图像（左侧），洪水后 Sentinel-2 RGB 图像（中间），以及洪水后时期的洪水区域（右侧），均由作者可视化。

### **📄 结论**

基于指数的分类方法，如 NDWI 计算和直方图分析的过程，为监测如洪水等事件提供了一个相对简单但有效的方法。通过我们对迪拜洪水前后 Sentinel-2 图像的分析，我们展示了 NDWI 在识别洪水区域中的有效性。虽然可能需要额外的验证，但 RGB 和近红外卫星图像的清晰度足以估计洪水区域并调整管理计划以帮助主动的洪水缓解工作。

### **📚 参考文献**

Garousi-Nejad, I., Tarboton, D. G., Aboutalebi, M., & Torres-Rua, A. F. (2019). 对高度接近排水洪水淹没映射方法的地面分析改进。*水资源研究*，55(7)，5877–5899。[`doi.org/10.1029/2019WR024837`](https://doi.org/10.1029/2019WR024837)

Copernicus Sentinel 数据[2024]用于 Sentinel 数据

Copernicus 服务信息[2024]用于 Copernicus 服务信息。

📱 在其他平台上与我联系，获取更多精彩内容！***[领英](https://www.linkedin.com/in/mahyar-aboutalebi-08a91943)***，***[ResearchGate](https://www.researchgate.net/profile/Mahyar-Aboutalebi)***，***[GitHub](https://github.com/Mahyarona)***，以及***[Twitter](https://twitter.com/mahyarona?lang=en)***。

通过以下链接可以找到相关帖子：

> [**从太空中观看风暴：一个用于创建惊人视图的 Python 脚本**](https://towardsdatascience.com/watching-storms-from-space-a-python-script-for-creating-an-amazing-view-79d8bb2f5ff1)
> 
> [**使用卫星图像跟踪大盐湖的萎缩（Python）**](https://towardsdatascience.com/tracking-the-great-salt-lakes-shrinkage-using-satellite-images-python-d8b3b04538cf)
> 
> [**从卫星图像中估计土壤湿度是否可能：如果是，如何做？（Python）**](https://medium.com/@mahyar.aboutalebi/is-it-possible-to-estimate-soil-moisture-from-satellite-images-if-yes-how-python-56f6aa73399e)
