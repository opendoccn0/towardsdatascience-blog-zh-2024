# 一种简单的方法，无需检索整个卫星图像即可下载数百张剪辑的卫星图像……

> 原文：[`towardsdatascience.com/a-simple-way-for-downloading-hundreds-of-clipped-satellite-images-without-retrieving-the-entire-f22d97501fd3`](https://towardsdatascience.com/a-simple-way-for-downloading-hundreds-of-clipped-satellite-images-without-retrieving-the-entire-f22d97501fd3)

![基于 2023 年所有清晰的 Sentinel-2 图像的塔霍湖时间序列，由作者可视化](img/8203e1216d223724594c7458c64b3e5a.png)

基于 2023 年所有清晰的 Sentinel-2 图像的塔霍湖时间序列，由作者可视化

## 目录

1.  **🌟 简介**

1.  ⚙️ **STAC（时空资产目录）**

1.  💾 **下载 Sentinel-2 影像（模板）**

1.  💾 **下载 Sentinel-2 影像（塔霍湖）**

1.  🌍 **塔霍湖地图的可视化**

1.  **🎥 2023 年塔霍湖地图的时间序列**

1.  ⌛ **2023 年湖泊面积和积雪覆盖时间序列**

1.  **📄 结论**

1.  **📚 参考文献**

### **🌟 简介**

我已经发布了几篇关于下载卫星图像的教程，以下是可以找到的链接：

> [**使用 Python 和 Google Colab 在 Python 中下载 Sentinel-2 影像（更新至 2023 年 11 月**）](https://medium.com/@mahyar.aboutalebi/downloading-sentinel-2-imagery-in-python-with-google-colab-updated-nov-2023-f21d75a92407)
> 
> [**如何在 R 中下载 Sentinel-2 图像（更新至 2024 年 1 月**）](https://medium.com/@mahyar.aboutalebi/how-to-download-sentinel-2-images-in-r-updated-january-2024-c6dafa0a77fd)
> 
> [**使用 Python 和 Python 下载 Sentinel-3 影像中的地表温度和 NDVI 并可视化…**](https://medium.com/@mahyar.aboutalebi/download-and-visualize-land-surface-temperature-and-ndvi-from-sentinel-3-imagery-using-python-and-9616e1c08790)

然而，这些教程都需要在剪辑我们的感兴趣区域（AOI）之前下载整个场景。这个过程需要一个高速互联网连接，还需要有足够的本地磁盘空间。假设你对使用 2023 年 Sentinel-2 捕获的所有 RGB 图像来监控加利福尼亚州塔霍湖的变化感兴趣。由于卫星的重访时间大约为 5 天，你每年将有大约 70 张图像。

因此，下载所有这些图像所需的磁盘空间总计为：

70（图像）x 3（红、绿、蓝波段）x 100 兆字节（每个波段的近似大小）= 21 吉字节！

因此，如果你只处理三个波段（而不是 Sentinel-2 上的所有 12 个波段），你将需要大约 21 吉字节的数据。然而，在剪辑你的感兴趣区域（AOI）的图像后，剪辑的图像只需要大约 500 兆字节的存储空间。

当你只需要 500 兆字节的数据时，下载 21 吉字节的数据是没有意义的。相反，你需要一种更有效的方法来下载你的 AOI 裁剪图像，而不必检索整个场景。在这个故事中，我们将探索一种新的、程序化的、高效的方法来检索特定位置（在这种情况下是塔霍湖）的 2023 年裁剪卫星图像，而不必下载整个场景，该场景是 21 吉字节的数据。

### ⚙️ **STAC（时空资产目录）**

STAC 是一个用于组织和搜索地理空间数据的系统。它使用一种称为 JSON 的结构化格式来描述数据收集的时间和地点，以及云层覆盖和传感器类型等详细信息。基本上，STAC 是为了使查找和使用任何地理空间数据（如卫星图像）变得容易而开发的。如果数据库使用 STAC 结构存储，你可以轻松地裁剪特定时间或位置的数据。

Earth Search 是一个用户友好的搜索工具，遵循 STAC 标准。它使用 Element 84 服务，从 AWS 上的开放数据注册处收集大量地理空间数据。使用这个工具，我们可以快速探索任何特定时间和地点的数据。

在这篇文章中，我们将连接到 Earth Search API，筛选并下载 2023 年在塔霍湖上捕获的所有裁剪 Sentinel-2 图像，而不必处理原始 Sentinel-2 图像，因为所有数据都是基于 STAC 标准存储的。

### 💾 **下载 Sentinel-2 影像（模板）**

要连接到 Earth Search API，我们需要安装以下库并将它们导入：

```py
pip install pystac_client odc.stac
```

```py
from pystac_client import Client
from odc.stac import load
```

接下来，我们需要使用 Element 84 提供的 Earth Search API 初始化与服务器建立连接：

```py
client=Client.open("https://earth-search.aws.element84.com/v1")
```

一旦建立连接，我们可以指定筛选数据库的标准。这些标准通常包括收集名称、日期、位置和云层覆盖。

```py
collection= "collection_name"
bbox= ["longitude1","latitude1","longitude2","latitude2"]
date="start_date/end_date"
cloud_cover = ("min_cloud_cover", "max_cloud_cover")
```

然后，我们可以使用搜索命令根据卫星、时间、位置和云层覆盖标准使用以下命令检索数据：

```py
search = client.search(collections=[collection],bbox=bbox , datetime=date, query=[
        f"eo:cloud_cover<{cloud_cover[1]}",
        f"eo:cloud_cover>{cloud_cover[0]}"
    ])
```

要查看搜索项，我们可以运行以下命令：

```py
print(f"Number of images are {search.matched()}")

for item in search.items():
    print(item.id)
```

此时，我们可以通过运行以下命令来根据搜索项加载裁剪图像：

```py
data =load(search.items(),bbox=bbox , groupby = "solar_day", chunks ={})
```

完成！只需 12 行 Python 脚本，你就已经加载了所有指定日期和兴趣区域（AOI）可用的图像。在下一步中，我们将执行这些行来加载 2023 年我们的 AOI（塔霍湖）的图像，以创建时间序列并提取 2023 年湖表面积和积雪覆盖的时间序列。

### 💾 **下载 Sentinel-2 影像（塔霍湖）**

在这一步，我们将执行相同的命令，但这次使用实际参数值，如收集名称、日期、边界框（bbox）等，以加载 2023 年在塔霍湖上捕获的所有清晰 Sentinel-2 图像：

```py
from pystac_client import Client
from odc.stac import load
client=Client.open("https://earth-search.aws.element84.com/v1")
collection= "sentinel-2-l2a"
bbox= [-120.15,38.93,-119.88,39.25] # Lake Tohoe Region
cloud_cover= (0, 10)
date="2023-01-01/2023-12-30"
search = client.search(collections=[collection],bbox=bbox , datetime=date, query=[
        f"eo:cloud_cover<{cloud_cover[1]}",
        f"eo:cloud_cover>{cloud_cover[0]}"
    ])
print(f"Number of images are {search.matched()}")

for item in search.items():
    print(item.id)
```

输出将是 113 张图像以及图像 ID 列表：

![来自 Sentinel-2 对塔霍湖清晰图像的快照，图片由作者提供](img/bd9be3eef66319d54b9ce1759b18d68f.png)

来自 Sentinel-2 对塔霍湖清晰图像的快照，图片由作者提供

以及加载所有这些图像作为数据立方体：

```py
data =load(search.items(),bbox=tas_bbox , groupby = "solar_day", chunks ={})
data
```

输出将如下所示：

![Xarray 格式中裁剪为我们 AOI（塔霍湖）的 Sentinel-2 图像，图像由作者提供](img/c04c58602663b08e93093012d1b733a8.png)

Xarray 格式中裁剪为我们 AOI（塔霍湖）的 Sentinel-2 图像，图像由作者提供

在这里，xarray 数据集的维度是 3631 x 2455 x 59。前两个维度代表 x 轴和 y 轴（纬度和经度）上的像素数，而最后一个维度，59，对应于卫星捕获图像的天数。尽管总图像数为 113，但这里我们有 59。通过使用 solar_day 选项，我们将同一天捕获的图像分组。换句话说，如果塔霍湖被同一日期捕获的三个不同的 Sentinel-2 图像覆盖，我们将它们合并成一张图像。这就是为什么按 solar_day 分组后的图像数量少于整个列表的原因。

这里需要注意的另一件重要事情与数据变量有关。如列表所示，仅用 12 行代码，我们就能够加载塔霍湖上 59 张清晰 Sentinel-2 图像的信息，包括所有 12 个波段。在下一步中，我们将使用蓝色、绿色和红色波段可视化塔霍湖的地图，并使用场景分类（SCL）波段提取整个 2023 年的湖面面积和积雪覆盖时间序列。

### 🌍 **塔霍湖地图的可视化**

你可以运行以下代码来处理和可视化列出的 Sentinel-2 图像。它遍历每个日期，计算云和阴影掩码后的覆盖率，并打印覆盖率百分比（100%表示所有像素都清晰）。如果覆盖率超过 70%，它将绘制并保存特定日期塔霍湖的 RGB 图像作为 PNG 文件：

```py
import matplotlib.pyplot as plt
import pandas as pd
from datetime import datetime
import numpy as np

numb_days= data[["red"]].time.size

for t in range(0,numb_days):
  rgb_image = data[["red","green","blue"]].isel(time=t).to_array()
  dt = pd.to_datetime(rgb_image.time.values)

  year = dt.year
  month = dt.month
  day = dt.day

  # Double digit for month and day
  if month<10:
    month=f'0{month}'
  if day<10:
    day=f'0{day}'

  date_string= f"{year}_{month}_{day}"
  date_string_title= f"{month}/{day}/{year}"

  count1 = np.count_nonzero(rgb_image[1,:,:])
  count2 = np.size(rgb_image[1,:,:])
  ratio= count1/count2

  # Print Date and Coverage 
  print(f"Date:{date_string}, Coverage:{format(ratio*100,'.2f')}%")

  if ratio>0.7:
    # Plot the RGB image
    fig, ax = plt.subplots()
    rgb_image.plot.imshow(robust=True)
    plt.title(f"Lake Tahoe {date_string_title} by Sentinel-2")
    plt.savefig(f"rgb_image_{date_string}.png")
    plt.close(fig)
```

运行这些行后，你应该在你的内容文件夹中有以下文件：

![Sentinel-2 图像内容文件夹的快照，PNG 文件，图像由作者提供](img/26995dfe43eeb63146cdf88f18f55e3b.png)

Sentinel-2 图像内容文件夹的快照，PNG 文件，图像由作者提供

让我们打开几个来看看它们的样式：

![2023 年 1 月 26 日拍摄的 RGB Sentinel-2 图像，覆盖了塔霍湖，图像由作者提供](img/c5e1163ecdcdfe473e41eba8f8fc5c3d.png)

2023 年 1 月 26 日拍摄的 RGB Sentinel-2 图像，覆盖了塔霍湖，图像由作者提供

![2023 年 6 月 30 日拍摄的 RGB Sentinel-2 图像，覆盖了塔霍湖，图像由作者提供](img/bf56210cac762acb6a947895aacf1fae.png)

2023 年 6 月 30 日拍摄的 RGB Sentinel-2 图像，覆盖了塔霍湖，图像由作者提供

![2023 年 8 月 27 日拍摄的 RGB Sentinel-2 图像，覆盖了塔霍湖，图像由作者提供](img/6f963ce2cca8fc0710c092ea381550e3.png)

2023 年 8 月 27 日拍摄的 RGB Sentinel-2 图像，覆盖了塔霍湖，图像由作者提供

![2023 年 10 月 13 日拍摄的 RGB Sentinel-2 图像，覆盖了塔霍湖，图像由作者提供](img/49862beec4212b46fddb8b3cd2f967cd.png)

2023 年 10 月 13 日拍摄的 RGB Sentinel-2 图像，图像由作者提供

> 您怎么看？难道不是**美丽**的吗？难道不是**简单**的吗？

### **🎥 2023 年太浩湖地图的时间序列快照**

让我们将每张图像放入一个框架中，以创建 2023 年太浩湖的时间序列快照。下面的代码将一系列以 PNG 格式保存的 Sentinel-2 图像生成一个动画 GIF，这些图像是从上一步获得的。它创建了一个 PNG 文件的排序列表，调整大小，并添加白色背景，然后将这些帧保存为动画 GIF：

```py
from PIL import Image
import os
import glob

folder_path = '/content'
output_gif = os.path.join('/content/', 'Lake_animation.gif')

# Get a sorted list
file_list = sorted(glob.glob(os.path.join(folder_path, '*.png')))

# Set the dimensions
width, height = 1250, 1000

# Read the images 
frames = []
for file in file_list:
    frame = Image.open(file)

    # Resize the image
    frame = frame.resize((width, height), Image.ANTIALIAS)

    # Add a white background
    background = Image.new('RGB', frame.size, (255, 255, 255))
    background.paste(frame)
    frame = background.convert('RGB')
    frame = frame.convert('P', palette=Image.ADAPTIVE, colors=256)
    frames.append(frame)

# Save the frames in GIF
if frames:
    frames[0].save(
        output_gif,
        save_all=True,
        append_images=frames[1:],
        duration=500, 
        loop=0,  
        optimize=True,
    )
else:
    print("No jpg files found.")
```

输出将如下所示：

![基于 2023 年所有清晰 Sentinel-2 图像的太浩湖时间序列，由作者可视化](img/8203e1216d223724594c7458c64b3e5a.png)

基于 2023 年所有清晰 Sentinel-2 图像的太浩湖时间序列，由作者可视化

### ⌛ **2023 年湖泊和积雪覆盖时间序列**

让我们更进一步，从这些清晰的 Sentinel-2 图像中提取并绘制湖泊表面积和积雪覆盖的时间序列，以查看这两个变量在 2023 年全年的变化。由于场景分类波段包含有关每个像素（雪、水、土壤、植被等）的信息，我们只需要计算每个图像中被分类为水和雪的像素数量。通过乘以 Sentinel-2 像素分辨率（10 米×10 米），我们可以计算出湖泊表面积和积雪覆盖：

```py
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

# Lists to store the counts of snow and water
snow_counts = []
water_counts = []
date_labels = []

# Iterate through each time step
for t in range(0, numb_days):
    scl_image = data[["scl"]].isel(time=t).to_array()
    dt = pd.to_datetime(scl_image.time.values)
    year = dt.year
    month = dt.month
    day = dt.day

    month_str = f'{month:02d}'
    day_str = f'{day:02d}'
    date_string = f"{year}_{month_str}_{day_str}"
    date_string_title = f"{month_str}/{day_str}/{year}"

    # Count the number of pixels corresponding to snow and water
    count_water = np.count_nonzero(scl_image == 6)  # Water
    count_snow = np.count_nonzero(scl_image == 11)  # Snow

    # Append 
    water_counts.append(count_water)
    snow_counts.append(count_snow)
    date_labels.append(date_string_title)
    print(f"Date: {date_string}, Water count: {count_water}, Snow count: {count_snow}")

water_counts = np.array(water_counts)
snow_counts = np.array(snow_counts)

plt.plot(water_counts*10*10/(10**6), label='Water (Km2)')
plt.plot(snow_counts*10*10/(10**6), label='Snow (Km2)')
plt.xlabel('Date')
plt.ylabel('Surface Area (Km2)')
plt.title('Time Series of Water and Snow Area')
plt.xticks(range(len(date_labels))[::10], date_labels[::10], rotation=45)
plt.legend()
plt.tight_layout()
plt.show()
```

图形将如下所示：

![](img/01eb17ccf415d0bea9869afea3dcf4b5.png)

您可以看到，与积雪覆盖区域相比，湖面变化不大。积雪积累到三月底，然后开始迅速融化。到六月中旬，湖周围几乎不再有积雪。

### **📄 结论**

完成任务有许多方法，了解不同的工具和方法很重要。这有助于我们根据项目的目标选择最佳的方法、方法和工具。本文旨在介绍一种简单高效的方法来下载卫星图像并提取有价值的见解。希望您觉得这篇文章既有用又有趣。如果您有任何问题，请随时联系。

### **📚 参考文献**

[`github.com/stac-utils/pystac-client/blob/main/docs/quickstart.rst`](https://github.com/stac-utils/pystac-client/blob/main/docs/quickstart.rst)

[`www.element84.com/earth-search/examples/`](https://colab.research.google.com/corgiredirector?site=https%3A%2F%2Fwww.element84.com%2Fearth-search%2Fexamples%2F)

Copernicus Sentinel 数据[2024]用于 Sentinel 数据

Copernicus 服务信息[2024]用于 Copernicus 服务信息。

📱 在其他平台上与我联系，获取更多精彩内容！***[LinkedIn](https://www.linkedin.com/in/mahyar-aboutalebi-08a91943)***, ***[ResearchGate](https://www.researchgate.net/profile/Mahyar-Aboutalebi)***, ***[Github](https://github.com/Mahyarona)***, 和 ***[Twitter](https://twitter.com/mahyarona?lang=en)***。

这里有一些通过这些链接可用的相关帖子：

> [使用卫星图像跟踪大盐湖萎缩情况（Python）](https://towardsdatascience.com/tracking-the-great-salt-lakes-shrinkage-using-satellite-images-python-d8b3b04538cf)
> 
> [从太空观看风暴：一个用于创建惊人视图的 Python 脚本](https://towardsdatascience.com/watching-storms-from-space-a-python-script-for-creating-an-amazing-view-79d8bb2f5ff1)
> 
> [卫星可以看到看不见的熔岩流和活跃野火，但这是如何实现的？（Python）](https://towardsdatascience.com/satellites-can-see-invisible-lava-flows-and-active-wildires-but-how-python-371915464d1c)
