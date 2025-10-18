# 卫星可以看到看不见的熔岩流和活跃野火，但如何做到？（Python）

> 原文：[`towardsdatascience.com/satellites-can-see-invisible-lava-flows-and-active-wildires-but-how-python-371915464d1c`](https://towardsdatascience.com/satellites-can-see-invisible-lava-flows-and-active-wildires-but-how-python-371915464d1c)

## 目录

1.  **🌟 简介**

1.  **🔍 Sentinel-2 (光谱波段**)

1.  🌐 **下载 Sentinel-2 图像**

1.  ⚙️ **处理 Sentinel-2 图像（裁剪和重采样**）

1.  🌋 **Sentinel-2 图像的可视化（火山**）

1.  🔥 **Sentinel-2 图像的可视化（野火**）

1.  **📄 结论**

1.  **📚 参考文献**

* * *

### **🌟 简介**

如你所知，我们的眼睛只能看到可见光区域（蓝色、绿色和红色的波段）。然而，当光线击中物体并反射时，它包含了其他光谱区域的信息，如红外。红外光可以有效地穿透并穿过密集的气体，如烟雾，提供烟雾下的清晰视图。然而，我们的眼睛无法看到红外区域的对象，与一些动物如蛇可以看见它们视野中的一部分红外光不同。在过去几十年里，红外光检测传感器的发展取得了显著进步。这些传感器已经用于实际应用中。

我一直在寻找一个很好的例子来说明卫星如何检测红外区域的关键信息，这些信息对我们肉眼来说是看不见的。上周，我读到了关于冰岛火山自 2023 年 12 月以来第三次活跃的消息。这在我脑海中激发了一个想法，那就是检查火山上卫星捕捉到的图像。我希望自己足够幸运，能够找到一张清晰的火山烟雾柱卫星图像，展示在可见光区域光线散射的同时，红外区域穿透烟雾揭示熔岩流。

我检查了几颗卫星，猜猜看？有一颗卫星的时机恰到好处！火山在周四早上（2 月 8 日）爆发，Sentinel-2 的飞越发生在 2 月 8 日中午左右。我认为这可以是一个完美的例子来展示卫星图像，配备红外区域传感器，如何帮助我们监测火山并检测到即使图像中有轻微烟雾也能发现熔岩流。

为了探索在非常浓烟的情况下的红外波段的运用，我决定可视化另一张 Sentinel-2 图像，它捕捉到了 2020 年加利福尼亚州最大的野火之一。

在这个故事中，我们将下载两张 Sentinel-2 图像，一张是在冰岛雷克雅内斯半岛上的火山上拍摄的，另一张是在 2020 年加利福尼亚州 Creek 火灾中拍摄的。我们将使用 Python 通过可见光和红外区域的不同波段组合来可视化这两张图像。您将看到红外信息如何显示活跃的熔岩流和火点，这些在红、绿、蓝（RGB）图像中是看不到的。如果您对此感兴趣，请继续阅读！

* * *

### **🔍 Sentinel-2 (光谱波段**)

Sentinel-2 任务由欧洲航天局（ESA）开发的 Sentinel-2A 和 Sentinel-2B 两颗卫星组成，作为哥白尼计划的一部分。Sentinel-2 卫星配备了一种多光谱仪器，可以捕捉 13 个光谱波段的数据。每个波段都有特定的波长范围，允许进行广泛的地球观测应用。在本篇文章中，我们将处理可见光区域的波段和红外区域的三个波段。以下是这些波段的列表：波段 2（蓝色）：496.6 纳米 波段 3（绿色）：560.0 纳米 波段 4（红色）：664.5 纳米 **波段 8（近红外）：835.1 纳米 波段 11（短波红外 1）：1613.7 纳米 波段 12（短波红外 2）：2202.4 纳米**

波段 2（蓝色）、3（绿色）、4（红色）和 8（近红外）的空间分辨率为 **10 米**，波段 11 和 12（短波红外）为 **20 米**，这对于可视化火山和野火是足够的。

* * *

### 🌐 **下载 Sentinel-2 图像**

我已经为 Python 和 R 分别编写了两个下载 Sentinel-2 图像的教程。如果您想阅读完整的说明，了解如何注册、设置凭据和下载图像，请参阅以下帖子，因为我将讨论在此帖中对图像下载代码进行必要调整：

> [**使用 Google Colab 在 Python 中下载 Sentinel-2 图像（更新于 2023 年 11 月）**](https://medium.com/@mahyar.aboutalebi/downloading-sentinel-2-imagery-in-python-with-google-colab-updated-nov-2023-f21d75a92407)
> 
> [**如何在 R 中下载 Sentinel-2 图像（更新于 2024 年 1 月）**](https://medium.com/@mahyar.aboutalebi/how-to-download-sentinel-2-images-in-r-updated-january-2024-c6dafa0a77fd)

根据那些脚本，您需要修改感兴趣区域的坐标、图像日期，并为两个示例（火山和野火）下载蓝色、绿色、红色、近红外和短波波段。

每个案例都需要以下信息：

### **冰岛火山：**

```py
satellite = "SENTINEL-2"
level = "S2MSI1C"

aoi_point ="POINT(-22.411503 63.892295)"

start_date = "2024-02-07"
end_date = "2024-02-10"
```

### **Creek Fire：**

```py
satellite = "SENTINEL-2"
level = "S2MSI1C"

aoi_point ="POINT(-119.26 37.1914)"

start_date = "2020-09-07"
end_date = "2020-09-10"
```

一旦您获得了冰岛火山和 Creek 火灾可用图像的列表，您将看到：

### **冰岛火山：**

火山喷发发生在周四，2 月 8 日早上 5:30 当地时间，如图所示，只有一张图像可用，拍摄于 2 月 8 日 13:03 UTC（12:30 当地时间），正好在喷发后 7 小时。

### **Creek Fire：**

溪流火灾于 9 月 4 日开始，于 12 月 24 日得到控制。列表中的两幅图像都是在 9 月 8 日拍摄的（火灾开始后的第 4 天），但第二幅图像的内容长度为零。因此，我们将在这篇帖子中使用第一幅图像（S2A_MSIL1C_20200908T183921_N0500_R070_T11SKB_20230309T124945）。

在运行下载 Sentinel-2 图像的这两个博客文章中的代码之前，请确保在可见区域包含三个波段（蓝色、绿色和红色）和在红外区域包含三个波段（近红外和短波红外波段）。以下行对应这些波段：

```py
f"{product_name}/{root[0][0][12][0][0][1].text}.jp2" # Blue
f"{product_name}/{root[0][0][12][0][0][2].text}.jp2" # Green
f"{product_name}/{root[0][0][12][0][0][3].text}.jp2" # Red
f"{product_name}/{root[0][0][12][0][0][7].text}.jp2" # Near-infrared
f"{product_name}/{root[0][0][12][0][0][11].text}.jp2" # Shortwave infrared-1
f"{product_name}/{root[0][0][12][0][0][12].text}.jp2" # Shortwave infrared-2 
```

如果你正确地遵循了步骤，你应该在你的目录中为每个示例文件都有这些文件：

### **冰岛火山**：

### **溪流火灾**：

* * *

⚙️ **处理 Sentinel-2 图像（剪切和降尺度**）

在下载这些图像后，我们需要剪切每个波段以适应火山和野火周围的感兴趣区域（AOI）。由于我们有每个事件的坐标，我们可以使用此函数创建缓冲多边形（火山为 3 公里，野火为 10 公里）：

```py
import math

def calculate_new_coordinates(center_lat, center_lon, distance, bearing):
    # Earth radius in kilometers
    earth_radius = 6371.0

    # Convert coordinates to radians
    center_lat_rad = math.radians(center_lat)
    center_lon_rad = math.radians(center_lon)

    # Calculate new latitude
    new_lat_rad = math.asin(math.sin(center_lat_rad) * math.cos(distance / earth_radius) +
                            math.cos(center_lat_rad) * math.sin(distance / earth_radius) * math.cos(bearing))

    # Calculate new longitude
    new_lon_rad = center_lon_rad + math.atan2(math.sin(bearing) * math.sin(distance / earth_radius) * math.cos(center_lat_rad),
                                              math.cos(distance / earth_radius) - math.sin(center_lat_rad) * math.sin(new_lat_rad))

    # Convert back to degrees
    new_lat = math.degrees(new_lat_rad)
    new_lon = math.degrees(new_lon_rad)

    return new_lon, new_lat 
```

### **使用上面的函数进行冰岛火山（AOI）的处理**：

```py
# Center coordinates
center_lat = 63.892295
center_lon = -22.411503

# Buffer distance in kilometers
buffer_distance = 3

# Calculate coordinates for the four corners
north_lon, north_lat = calculate_new_coordinates(center_lat, center_lon, buffer_distance, 0)
south_lon, south_lat = calculate_new_coordinates(center_lat, center_lon, buffer_distance, math.pi)
east_lon, east_lat = calculate_new_coordinates(center_lat, center_lon, buffer_distance, math.pi / 2)
west_lon, west_lat = calculate_new_coordinates(center_lat, center_lon, buffer_distance, -math.pi / 2)

# Print the coordinates in the desired format
print(f"({west_lon:.4f} {north_lat:.4f}, {east_lon:.4f} {north_lat:.4f}, {east_lon:.4f} {south_lat:.4f}, {west_lon:.4f} {south_lat:.4f}, {west_lon:.4f} {north_lat:.4f})")
```

```py
# Output:
(-22.4728 63.9193, -22.3502 63.9193, -22.3502 63.8653, -22.4728 63.8653, -22.4728 63.9193)
```

### 使用上面的函数进行**溪流火灾（AOI）的处理**：

```py
# Center coordinates
center_lat = 37.19147
center_lon = -119.261175

# Buffer distance in kilometers
buffer_distance = 10

# Calculate coordinates for the four corners
north_lon, north_lat = calculate_new_coordinates(center_lat, center_lon, buffer_distance, 0)
south_lon, south_lat = calculate_new_coordinates(center_lat, center_lon, buffer_distance, math.pi)
east_lon, east_lat = calculate_new_coordinates(center_lat, center_lon, buffer_distance, math.pi / 2)
west_lon, west_lat = calculate_new_coordinates(center_lat, center_lon, buffer_distance, -math.pi / 2)

# Print the coordinates in the desired format
print(f"({west_lon:.4f} {north_lat:.4f}, {east_lon:.4f} {north_lat:.4f}, {east_lon:.4f} {south_lat:.4f}, {west_lon:.4f} {south_lat:.4f}, {west_lon:.4f} {north_lat:.4f})")
```

```py
# Output:
(-119.3741 37.2814, -119.1483 37.2814, -119.1483 37.1015, -119.3741 37.1015, -119.3741 37.2814)
```

然后，你可以使用以下坐标为 "aoi_polygon_wkt" 来剪切 jp2 文件，正如我在本节 "*堆叠，转换为 Geotiff，并剪切到 AOI（TOA）*" 中所描述的：

```py
# Volcano: Polygon WKT 
aoi_polygon_wkt = "POLYGON ((-22.4728 63.9193, -22.3502 63.9193, -22.3502 63.8653, -22.4728 63.8653, -22.4728 63.9193))"

# Wildfire: Polygon WKT 
aoi_polygon_wkt = "POLYGON ((-119.3741 37.2814, -119.1483 37.2814, -119.1483 37.1015, -119.3741 37.1015, -119.3741 37.2814))"
```

使用这些多边形，我们可以剪切 JP2 文件到我们的 AOI。然而，在堆叠这些层进行可视化部分之前，我们需要将短波红外波段从 20 米降尺度到 10 米，以与其他波段（蓝色、绿色、红色和近红外）的大小兼容。这可以通过以下函数完成：

```py
import rasterio
from scipy.ndimage import zoom

def downscale_raster(input_path, output_path, scale_factor):
    with rasterio.open(input_path) as src:
        # Read the data
        data = src.read(1)

        # Calculate the new dimensions
        new_height = int(src.height / scale_factor)
        new_width = int(src.width / scale_factor)

        # Use scipy's zoom function for resampling
        resampled_data = zoom(data, 1/scale_factor, order=3)

        # Update metadata for the new raster
        transform = src.transform * src.transform.scale(
            (src.width / resampled_data.shape[1]),
            (src.height / resampled_data.shape[0])
        )

        new_profile = src.profile
        new_profile.update({
            'driver': 'JP2OpenJPEG',
            'height': new_height,
            'width': new_width,
            'transform': transform
        })

        # Write the resampled raster to a new file
        with rasterio.open(output_path, 'w', **new_profile) as dst:
            dst.write(resampled_data, 1)
```

然后，我们可以应用此函数将短波波段从 20 米降尺度到 10 米，以适应每个用例。

### 使用上面的函数进行**冰岛火山**的处理：

```py
# Usage
input_band_path_B11 = "/content/T27VVL_20240208T130311_B11.jp2"
output_band_path_B11 = "/content/T27VVL_20240208T130311_B11_resampled.jp2"

input_band_path_B12 = "/content/T27VVL_20240208T130311_B12.jp2"
output_band_path_B12 = "/content/T27VVL_20240208T130311_B12_resampled.jp2"

scale_factor = 1/2  # 20m to 10m

downscale_raster(input_band_path_B11, output_band_path_B11, scale_factor)
downscale_raster(input_band_path_B12, output_band_path_B12, scale_factor)
```

### 使用上面的函数进行**溪流火灾**的处理：

```py
# Usage
input_band_path_B11 = "/content/T11SKB_20200908T183921_B11.jp2"
output_band_path_B11 = "/content/T11SKB_20200908T183921_B11_resampled.jp2"

input_band_path_B12 = "/content/T11SKB_20200908T183921_B12.jp2"
output_band_path_B12 = "/content/T11SKB_20200908T183921_B12_resampled.jp2"

scale_factor = 1/2  # 20m to 10m

downscale_raster(input_band_path_B11, output_band_path_B11, scale_factor)
downscale_raster(input_band_path_B12, output_band_path_B12, scale_factor)
```

在这些步骤之后，你应该在你的目录中再有两个文件：

### **冰岛火山**：

### **溪流火灾**：

在所有波段都在同一维度的情况下，我们可以根据本节 "*堆叠，转换为 Geotiff，并剪切到 AOI（TOA）*" 中的内容继续前进，生成堆叠文件。请参阅以下*[文章](https://medium.com/@mahyar.aboutalebi/downloading-sentinel-2-imagery-in-python-with-google-colab-updated-nov-2023-f21d75a92407)*：

* * *

### 🌋 **Sentinel-2 图像的可视化（火山**）

现在我们有两个堆叠的文件，一个是火山事件文件，另一个是野火事件文件，我们可以使用不同的波段组合来绘制这些文件中的每一个。具体来说，我们将创建三个图表：一个仅基于可见波段（红、绿、蓝），另一个基于可见光和近红外波段（绿、红和近红外）的组合，第三个专注于红外区域（近红外和短波波段），以了解如果我们省略红外区域的数据，我们可能会错过哪些信息。要生成类似下面的图表，你可以参考本*[文章](https://medium.com/@mahyar.aboutalebi/downloading-sentinel-2-imagery-in-python-with-google-colab-updated-nov-2023-f21d75a92407)*中📊 *绘制 TOA 和地表反射率图像的真实颜色*部分。

### 冰岛火山：

这是在可见光区域记录的图像，我们可以看到火山周围的熔岩（黑色像素），火山烟雾羽流，以及一些非常小的红色区域，显示着活跃的熔岩。如前所述，光在可见波段容易被散射，这就是为什么我们在这张图像中看到烟雾羽流为白色像素的原因。可见光范围内的光散射会遮挡物体，使得观察烟雾下面的活跃熔岩变得具有挑战性。即使调整增益参数（脚本中的增益参数控制亮度），我们也只能看到向西流动的熔岩流：

在可见光谱中调整增益参数后，你可以更清楚地看到向西流动的熔岩。然而，我们仍然不知道烟雾羽流下面的情况。让我们再次绘制这张图像，这次使用近红外信息。

现在，你可以看到当时有两股活跃的熔岩流：一股向西流动，在可见光范围内可以稍微检测到，另一股向南流动，通过近红外光揭示出来。向南流动的熔岩流靠近格里姆达维克镇，该镇自去年 11 月那次喷发以来已被疏散。

> 但问题是：为什么即使在烟雾遮挡的情况下，我们仍然能在红外区域看到熔岩？

我在引言中提到了这一点，但背后的主要原因是红外光与可见光波段相比波长更长。这使得它能够穿过细小颗粒，如密集气体和烟雾，而不会发生散射，与可见光波段不同。

让我们继续前进，再次绘制图像，这次只使用红外波段，具体是短波红外和近红外波段：

如你所见，添加短波红外为图像增加了另一层信息。除了表示熔岩的亮度更高的像素外，你还可以看到第一张和第二张图像中的黑色熔岩现在被分为两个区域：红色和黑色。红色区域代表新燃烧的区域，因为它在短波波段中反射更多，可能含有热熔岩，而其余部分显示的是非活跃熔岩。

* * *

### 🔥 **Sentinel-2 图像可视化（野火）**

与上一节类似，我们将使用包括可见光波段（红、蓝、绿）、可见光和近红外波段（绿、红和近红外）以及红外波段（短波和近红外）的组合来绘制野火的 Sentinel-2 图像。让我们从可见光区域开始：

这是 Sentinel-2 在 Creek Fire 上捕获的可见光波段图像。如前所述，光线在该区域容易散射，这就是为什么唯一可见的是从燃烧区域上升到大气中的非常浓密的烟雾柱。然而，正如火山示例所示，红外区域的光线可以穿透烟雾，揭示可见光区域隐藏的东西。为了评估浓烟中的情况，让我们使用近红外和可见光波段绘制图像，以揭示烟雾下面的情况：

*没有太大区别！！*

如此所示，与火山情况相比，近红外，类似于可见光波段，已经散射，对于揭示烟雾下面的情况没有帮助。由于 Sentinel-2 有两个比近红外波长更长的短波红外波段，我们再次使用这两个短波红外波段和近红外波段绘制这张图像，同时从可视化中移除任何可见光波段：

*这不是很令人印象深刻吗？*

短波红外波段能够穿透浓烟，揭示出厚厚烟雾层下面的燃烧区域（闪亮的金色像素），这些区域仅凭可见光区域或甚至可见光和近红外区域的组合是无法看到的。定位这些燃烧区域对于火灾管理和野火监测可能是至关重要的。

作为最后一步，让我们将这些全部放在一起，并使用此模板将这两个示例的图像并排绘制：

```py
import rasterio
import numpy as np
import matplotlib.pyplot as plt

# Plot the stacked image
with rasterio.open("stacked_TOA.tif") as src:
    # Define band indices
    blue_band = 1
    green_band = 2
    red_band = 3
    nir_band = 4
    swir1_band = 5
    swir2_band = 6

    # Read bands
    red = src.read(red_band)
    green = src.read(green_band)
    blue = src.read(blue_band)
    nir = src.read(nir_band)
    swir1 = src.read(swir1_band)
    swir2 = src.read(swir2_band)

    # Apply gain
    gain = 2
    red_n = np.clip(red * gain / 10000, 0, 1)
    green_n = np.clip(green * gain / 10000, 0, 1)
    blue_n = np.clip(blue * gain / 10000, 0, 1)
    nir_n = np.clip(nir * gain / 10000, 0, 1)
    swir1_n = np.clip(swir1 * gain / 10000, 0, 1)
    swir2_n = np.clip(swir2 * gain / 10000, 0, 1)

    # Create different composites
    rgb_composite = np.dstack((red_n, green_n, blue_n))
    nir_composite = np.dstack((nir_n, red_n, green_n))
    swir_composite = np.dstack((swir2_n, swir1_n, nir_n))

    # Plot the composites
    plt.figure(figsize=(24, 8))

    plt.subplot(131)
    plt.title('Red, Green and Blue', fontsize=18, fontweight='bold')
    plt.imshow(rgb_composite)
    plt.axis('off')

    plt.subplot(132)
    plt.title('Near-infrared, Red, Green', fontsize=18, fontweight='bold')
    plt.imshow(nir_composite)
    plt.axis('off')

    plt.subplot(133)
    plt.title('Infrared Bands: Shortwave and Near-infrared', fontsize=18, fontweight='bold')
    plt.imshow(swir_composite)
    plt.axis('off')

    # Save the plot
    plt.savefig('composite_plot.png')

    plt.show()
```

输出结果将是：

如在 Sentinel-2 部分所述，这颗卫星有 13 个波段，其中 9 个位于红外区域。我们只使用了红外区域的三波段来揭示烟雾下面的隐藏物体。您可以自由探索使用其他红外波段（如红边波段（波段 5、6、7 和 8A））的视觉化，并观察它如何影响结果。

### **📄 结论**

图像之间的比较——一个在可见光区域捕获，其他带有红外波段——揭示了在不同电磁谱中拥有眼睛和传感器的能力和重要性。额外的红外数据层使得能够清晰地识别和绘制出在 RGB 图像中不可见的活跃熔岩流和燃烧区域。与可见光相比，红外波段的优越穿透力使得传感器即使在烟雾遮挡的情况下也能检测到活跃熔岩和活跃火灾等物体的存在。这种能力增强了我们评估这些事件潜在风险和及时做出灾害减轻决策的能力。

* * *

### **📚 参考文献**

Copernicus Sentinel 数据 [2024] 用于 Sentinel 数据

Copernicus 服务信息 [2024] 用于 Copernicus 服务信息。

* * *

📱 在其他平台上与我联系，获取更多精彩内容！***[LinkedIn](https://www.linkedin.com/in/mahyar-aboutalebi-08a91943)***，***[ResearchGate](https://www.researchgate.net/profile/Mahyar-Aboutalebi)***，***[Github](https://github.com/Mahyarona)***，以及 ***[Twitter](https://twitter.com/mahyarona?lang=en)***。

这里是通过以下链接可用的相关帖子：

> [**从太空中观看风暴：一个创建惊人视图的 Python 脚本**](https://towardsdatascience.com/watching-storms-from-space-a-python-script-for-creating-an-amazing-view-79d8bb2f5ff1)
> 
> [**如何在 R 中下载 Sentinel-2 图像（更新至 2024 年 1 月）**](https://medium.com/@mahyar.aboutalebi/how-to-download-sentinel-2-images-in-r-updated-january-2024-c6dafa0a77fd)
> 
> [**使用 Google Colab 在 Python 中下载 Sentinel-2 图像（更新至 2023 年 11 月）**](https://medium.com/@mahyar.aboutalebi/downloading-sentinel-2-imagery-in-python-with-google-colab-updated-nov-2023-f21d75a92407)
> 
> [**使用 Python 和 Google Colab 可视化地理空间野火烟雾数据**](https://medium.com/@mahyar.aboutalebi/hrrr-smoke-model-visualization-with-python-in-google-colab-7877e535e851)
