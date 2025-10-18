# 使用卫星图像量化野火烧毁面积

> 原文：[`towardsdatascience.com/quantifying-burned-areas-from-wildfires-using-satellite-imagery-97683d025767`](https://towardsdatascience.com/quantifying-burned-areas-from-wildfires-using-satellite-imagery-97683d025767)

![Sentinel-2 图像，不同波段捕捉了 Walbridge 火灾事件，由作者可视化](img/02eb09bab5d92f87689cef04ce9453e6.png)

Sentinel-2 图像，不同波段捕捉了 Walbridge 火灾事件，由作者可视化

## 目录

1.  **🌟 简介**

1.  🔥 **加利福尼亚州的 Walbridge 野火**

1.  **🏷️ 方法**

1.  🚀 **设置 Google Colab**

1.  🛰️ **加载清晰的 Sentinel-2 图像**

1.  🔢 **计算植被像素数量**

1.  📈 **绘制植被面积的时间序列图**

1.  🌍 **Sentinel-2 图像野火可视化**

1.  **📄 结论**

1.  **📚 参考文献**

* * *

### **🌟 简介**

几年前，当大多数气候模型预测如果我们不采取必要措施，将会有更多洪水、热浪和野火发生时，我没有预料到这些异常的灾难性现象会变成常见事件。在这些现象中，野火每年都会摧毁大量的森林面积。如果你搜索不同地方的主要野火列表，你会找到令人警醒的统计数据，显示由于野火，我们地球上的多少森林面积正在消失。

在这个教程中，我将结合我已经发布的关于下载、处理卫星图像和可视化野火的教程，来量化加利福尼亚州发生的一场主要野火的烧毁面积。类似于之前的帖子，我将使用 Google Colab 环境，所有代码都将用 Python 编写，所以任何人都可以跟随这些步骤而不需要做太多准备（安装 Python、创建环境变量等）。最后，你可以对任何你感兴趣的野火进行相同的计算，或者将计算出的值与官方报告中报告的值进行比较。

### 🔥 加利福尼亚州的 Walbridge 野火

在这里，我们将重点关注 2020 年 8 月 17 日在加利福尼亚州 Sonoma 县开始的 Walbridge 火灾。这场野火是加利福尼亚历史上最大的火灾之一，被称为 LNU 闪电复合体，由雷暴引起。据报道，Walbridge 火灾烧毁了近 50,000 英亩，而 LNU 闪电复合体总共烧毁了 363,000 英亩。我们将在最后将这些数字与我们的计算进行比较。我应该提到的是，Walbridge 火灾最终在 9 月中旬得到控制，而 LNU 复合体在 2020 年 10 月得到控制。

### 🏷️ **方法**

为了量化 Walbridge 火灾造成的烧毁面积，我们将首先加载 Walbridge 火灾捕获的清晰 Sentinel-2 图像，并基于火灾边界考虑一个缓冲区，从 2020 年 6 月到 2020 年 12 月进行剪辑（**步骤 1**）。我们将确保加载的图像覆盖整个火灾边界（**步骤 2**）。然后，我们将根据每个图像中 Sentinel-2 图像的场景层计算被分类为植被的像素数量，并创建一个显示总植被像素数以及图像日期的数据框（**步骤 3**）。接下来，我们将使用像素大小将总植被像素数转换为总植被面积（**步骤 4**）。在最终确定数据框后，我们将能够绘制时间序列图，并预期在 8 月和 9 月之间植被面积会有显著下降，因为火灾始于 8 月，在 9 月得到控制，并烧毁了植被区域（**步骤 5**）。通过比较火灾前后植被面积，我们可以计算烧毁面积，并将其与媒体报道中的数字进行比较。最后，我们将可视化 Sentinel-2 图像以绘制野火地图（**步骤 6**）。

### 🚀 **设置 Google Colab**

要设置您的 Google Colab 环境，您只需安装并导入以下库：

```py
pip install pystac_client
pip install --upgrade dask odc-stac

from pystac_client import Client
from odc.stac import load

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from datetime import datetime
```

安装 "**pystac_client**" 和 "**dask**" 是加载野火地点捕获的卫星图像所必需的，其余库用于操作数据框、绘制时间序列和可视化卫星图像。

### 🛰️ **加载清晰的哨兵-2 图像**

要实现方法部分中描述的第 1 步，我建议您参考我发布的关于下载我们感兴趣区域（AOI）剪辑图像的教程，该区域是 Walbridge 火灾周围的缓冲区。

> [**一种下载数百张剪辑卫星图像而不检索整个…的简单方法**](https://towardsdatascience.com/a-simple-way-for-downloading-hundreds-of-clipped-satellite-images-without-retrieving-the-entire-f22d97501fd3)

要考虑缓冲区和野火事件日期，您只需在 client.search 函数中使用以下参数：

```py
 bbox= [-123.12,38.52,-122.88,38.70]
cloud_cover= (0, 10)
date="2020-06-01/2020-12-30"
```

使用这些参数加载数据后，您应该得到一个包含 **59 张图像** 的立方数据集：

```py
data =load(search.items(),bbox=bbox , groupby = "solar_day", chunks ={})
```

![加载剪辑和清晰的哨兵-2 图像后的立方数据集，图片由作者提供](img/a60ca9be669bfdb6a7083f8ceb7c0ecc.png)

加载剪辑和清晰的哨兵-2 图像后的立方数据集，图片由作者提供

### 🔢 **计算植被像素数量**

在本节中，我们将实现 **步骤 2、3 和 4**，这些步骤与确保每个图像覆盖我们的边界框、计算每个图像中的植被面积以及将结果导出到数据框相关。以下函数可以涵盖所有三个步骤：

```py
 def count_vegetation_pixels(data):
    vegetation_counts = []
    vegetation_areas = []
    coverage_ratios = []
    date_labels = []

    total_pixels = data.dims['y'] * data.dims['x']
    total_area_km2 = total_pixels * 10 * 10 / 1e6

    for t in range(len(data.time)):
        scl_image = data["scl"].isel(time=t).values
        date_string = pd.to_datetime(data.time.values[t]).strftime("%Y-%m-%d")
        print(date_string)

        vegetation_pixel_count = np.count_nonzero(scl_image == 4)
        vegetation_area_km2 = vegetation_pixel_count * 10 * 10 / 1e6

        valid_pixel_count = np.count_nonzero(np.isin(scl_image, np.arange(1, 12)))
        valid_area_km2 = valid_pixel_count * 10 * 10 / 1e6
        coverage_ratio = valid_area_km2 / total_area_km2

        if coverage_ratio &lt; 0.8:
            continue

        vegetation_counts.append(vegetation_pixel_count)
        vegetation_areas.append(vegetation_area_km2)
        coverage_ratios.append(coverage_ratio)
        date_labels.append(date_string)

    data_dict = {
        'Date': pd.to_datetime(date_labels),
        'Coverage Ratio': coverage_ratios,
        'Vegetation Surface Area': vegetation_areas
    }

    df = pd.DataFrame(data_dict)

    return df
```

```py
table= count_vegetation_pixels(data)
```

如果您打印表格，您应该看到以下表格，总结了图像、覆盖范围和平方公里面积的植被表面：

![总结图像、覆盖范围和植被表面积（平方公里）的数据框，图像由作者提供](img/b87d857a9fe8913cd1309f16f19330ce.png)

总结图像、覆盖范围和植被表面积（平方公里）的数据框，图像由作者提供

计算的植被表面积可能会存在噪声，因为哨兵-2 卫星是双星（哨兵-2A 和哨兵-2B），它们的传感器配置存在细微差异，并且这些图像中存在±10 米的定位误差。为了平滑数据，我们检查每两个连续植被表面积的变化，如果变化小于 15%，则删除该记录。这可以通过以下脚本完成：

```py
# Calculate the percentage change between consecutive rows 
table['pct_change'] = table['Vegetation Surface Area'].pct_change() * -100
rows_to_remove = table['pct_change'] &gt; 15

# Remove these rows from the DataFrame
table_filtered = table[~rows_to_remove].drop(columns=['pct_change'])  
print(table_filtered)
```

如果您想了解更多关于哨兵-2 场景分类和覆盖比的信息，请参阅这篇帖子：

> [**使用卫星图像跟踪大盐湖的萎缩（Python）**](https://towardsdatascience.com/tracking-the-great-salt-lakes-shrinkage-using-satellite-images-python-d8b3b04538cf)

### 📈 **绘制植被面积的时间序列图**

现在已经移除了植被表面积的小幅变化，并且数据框已经平滑，我们可以进入**步骤 5**并使用以下脚本绘制植被表面积随时间变化的时间序列图：

```py
# Convert the 'date' column to datetime type
table_filtered['Date'] = pd.to_datetime(table_filtered['Date'])
table_filtered.set_index('Date', inplace=True)

# Plotting
plt.figure(figsize=(10, 6))  
plt.plot(table_filtered.index, table_filtered['Vegetation Surface Area'], marker='o', linestyle='-', color='b') 

plt.title('Vegetation Surface Area Over Time', fontsize=16)
plt.xlabel('Date', fontsize=14)
plt.ylabel('Vegetation Surface Area', fontsize=14)

plt.gca().xaxis.set_major_formatter(plt.matplotlib.dates.DateFormatter('%Y-%m-%d'))
plt.gca().xaxis.set_major_locator(plt.matplotlib.dates.AutoDateLocator())

plt.xticks(rotation=45)  
plt.tight_layout()  
plt.grid(True)  
plt.show() 
```

输出将是：

![植被表面积随时间变化的时间序列，图像由作者提供](img/2e9496f126952e5a2fe5c043317eb321.png)

植被表面积随时间变化的时间序列，图像由作者提供

如图表所示，植被表面积在 8 月中旬之后显著下降，正好是 Walbridge 火灾发生的时候。您可以看到，6 月份的总植被表面积约为 375 平方公里，而到 11 月底减少到几乎 200 平方公里，这意味着植被面积减少了 175 平方公里，相当于**43,000 英亩**。这个数字几乎接近媒体报道的**50,000 英亩**。

![植被表面积随时间变化的时间序列以及 Walbridge 事件时间，图像由作者提供](img/081be5e6964e3c7dc6b68373aaf01bd2.png)

植被表面积随时间变化的时间序列以及 Walbridge 事件时间，图像由作者提供

### 🌍 **哨兵-2 图像的野火可视化**

除了时间序列之外，查看 Walbridge 火灾（**步骤 6**）期间捕获的个别哨兵-2 图像也会很有趣。以下函数将绘制并保存从 8 月 1 日到月底清晰且完整的 RGB 图像：

```py
def process_rgb_images(data):
    numb_days = data["red"].time.size

    for t in range(numb_days):
        rgb_image = data[["red", "green", "blue"]].isel(time=t).to_array()
        dt = pd.to_datetime(rgb_image.time.values)

        year = dt.year
        month = dt.month
        day = dt.day

        if month != 8:
            continue

        date_string = f"{year}_{month:02d}_{day:02d}"
        date_string_title = f"{month:02d}/{day:02d}/{year}"

        green_band = rgb_image.sel(variable='green').values
        count_green_pixels = np.count_nonzero(green_band)
        total_pixels = green_band.size
        ratio = count_green_pixels / total_pixels

        if ratio &gt; 0.7:
            fig, ax = plt.subplots()
            rgb_image.plot.imshow(robust=True, ax=ax)
            ax.set_title(f"Walbridge {date_string_title} by Sentinel-2")
            ax.axis('off')            
            plt.savefig(f"rgb_image_{date_string}.png")
            plt.close(fig)

process_rgb_images(data)
```

RGB 图像将是：

如您所见，直到 8 月 15 日之前没有火灾和烟雾的痕迹。两者都出现在 8 月 20 日和 8 月 22 日捕获的图像中。我在下面发布了一篇关于如何使用短波（SWIR）和近红外（NIR）波段查看烟雾层下的火灾的故事，因为它们可以穿透烟雾。

> [**卫星可以看到不可见的熔岩流和活跃野火，但如何做到？（Python）**](https://towardsdatascience.com/satellites-can-see-invisible-lava-flows-and-active-wildires-but-how-python-371915464d1c)

让我们使用这些波段来看看我们是否可以检测到烟雾层下的火灾：

```py
def process_swir_images(data):
    numb_days = data["swir22"].time.size

    for t in range(numb_days):
        swir_nir_image = data[["swir22","swir16","nir"]].isel(time=t).to_array()
        dt = pd.to_datetime(swir_nir_image.time.values)

        year = dt.year
        month = dt.month
        day = dt.day

        if month != 8:
            continue

        date_string = f"{year}_{month:02d}_{day:02d}"
        date_string_title = f"{month:02d}/{day:02d}/{year}"

        swir22_band = swir_nir_image.sel(variable='swir22').values
        count_swir22_pixels = np.count_nonzero(swir22_band)
        total_pixels = swir22_band.size
        ratio = count_swir22_pixels / total_pixels

        if ratio &gt; 0.7:
            fig, ax = plt.subplots()
            swir_nir_image.plot.imshow(robust=True, ax=ax)
            ax.set_title(f"Walbridge {date_string_title} by Sentinel-2")
            ax.axis('off')
            plt.savefig(f"SWIR_NIR_image_{date_string}.png")
            plt.close(fig)

process_swir_images(data)
```

带有 SWIR 和 NIR 波段的 Sentinel-2 图像将是：

![作者可视化的 Sentinel-2 图像，捕捉了 SWIR 和 NIR 波段下的 Walbridge 火灾区域](img/43aead20239d7a0d201de8b1406f68e6.png)

作者可视化的 Sentinel-2 图像，捕捉了 SWIR 和 NIR 波段下的 Walbridge 火灾区域

很明显，结合 SWIR 和 NIR 波段，我们能够看到热点（明亮的黄色、橙色和红色像素是火灾），尤其是在 8 月 20 日（事件发生后 3 天）捕捉到的图像中，而使用 RGB 波段在同一图像中则不可见。

### **📄 结论**

卫星图像的场景分类层是跟踪和监测土地覆盖类型变化的一个很好的信息来源。在本教程中，我们使用了分类的 Sentinel-2 图像来估算 2020 年 8 月加利福尼亚发生的一次主要火灾导致的烧毁植被面积。估算的烧毁面积约为 43,000 英亩，与新闻报道中的 50,000 英亩相比。此外，我们还使用了不同波段组合的 Sentinel-2 图像来可视化该地区的烟雾和火灾。希望您喜欢阅读这个故事，如果您有任何问题，请随时联系。

### 📚 参考文献

[`github.com/stac-utils/pystac-client/blob/main/docs/quickstart.rst`](https://github.com/stac-utils/pystac-client/blob/main/docs/quickstart.rst)

[`www.element84.com/earth-search/examples/`](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fwww.element84.com%2Fearth-search%2Fexamples%2F)

Copernicus Sentinel 数据[2024]关于 Sentinel 数据

Copernicus 服务信息[2024]关于 Copernicus 服务信息。

📱 在其他平台上与我联系以获取更多精彩内容！***[LinkedIn](https://www.linkedin.com/in/mahyar-aboutalebi-08a91943)***，***[ResearchGate](https://www.researchgate.net/profile/Mahyar-Aboutalebi)***，***[Github](https://github.com/Mahyarona)***，和***[Twitter](https://twitter.com/mahyarona?lang=en)***。

这里是通过以下链接可用的相关帖子：

> [**创建卫星图像可视化的 Streamlit 应用程序：一步步指南**](https://towardsdatascience.com/creating-a-streamlit-app-for-satellite-imagery-visualization-a-step-by-step-guide-8209593be994)
> 
> [**从太空中观看风暴：一个创建惊人视图的 Python 脚本**](https://towardsdatascience.com/watching-storms-from-space-a-python-script-for-creating-an-amazing-view-79d8bb2f5ff1)
