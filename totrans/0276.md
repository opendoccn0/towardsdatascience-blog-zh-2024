# 创建卫星图像时间序列

> 原文：[`towardsdatascience.com/creating-satellite-image-timelapses-2b479f86ff52`](https://towardsdatascience.com/creating-satellite-image-timelapses-2b479f86ff52)

![](img/6e492caaaae28af562821cfe206a84d1.png)

一段时间以前，我在我的文章[深入剖析欧洲航天局 Sentinel API](https://towardsdatascience.com/deep-dive-into-esas-sentinel-api-e6ff4f9d0730)中总结了从欧洲航天局 Sentinel 卫星收集和准备卫星图像数据的技巧，该文章标题为“深入剖析欧洲航天局 Sentinel API”。从那时起，欧洲航天局在 Sentinel Hub 上推出了多年未见的大更新，包括 API 访问方法的更新。因此，我简要回顾了如何从当前 API 获取数据。作为一个额外的用例，我还展示了如何使用纯 Python 将下载的卫星图像快照合并成动画 GIF。本文旨在让您入门并加入，以便根据特定的用例和数据集进一步探索 API。

*所有图像均由作者创建。*

## 1. 开始

首先，您需要安装 sentinelhub python 库，您可以在 Jupyter 笔记本中通过运行以下单元格来完成：

```py
import sys
!{sys.executable} -m pip install sentinelhub --upgrade 
```

然后，您还需要[注册](https://docs.sentinel-hub.com/api/latest/api/overview/authentication/#registering-oauth-client)并创建您的访问令牌。您可以在以下链接中了解如何操作，并在 Sentinel Hub [仪表板](https://apps.sentinel-hub.com/dashboard/#/)上注册您的账户。仪表板还会通知您有关您的数据使用情况，包括您拥有的免费信用额度以及升级到高级计划的选项。为此，您可能还对阅读 Sentinel Hub 在[数据](https://docs.sentinel-hub.com/api/latest/data/)选项卡下提供的不同类型的数据层感兴趣。简而言之，注册 API，登录仪表板，点击用户设置，然后点击 OAuth 客户端按钮。

让我们配置我们的笔记本：

```py
from sentinelhub import SHConfig

client_secret = 'GEZixbNoqGcFYiFMNSLz74HrzN03rfvi'
client_id = '10e7a03e-5783-413f-a5ba-3e1a452ce742'

config = SHConfig(sh_client_id = client_id, sh_client_secret = client_secret)
```

## 2. 下载卫星图像

在这里，我依靠 Sentinel 团队构建的[示例代码](https://github.com/sentinel-hub/sentinelhub-py/blob/master/examples/process_request.ipynb)向您展示如何获取不同区域的图像数据。我通过选择一些更有趣的位置来使它更有趣，如下所示。

首先，我们使用 WGS-84（经纬度）坐标表示法定义目标区域，选择我们希望下载的图像的分辨率（我们可以选择 10 米、20 米和 60 米像素大小），并定义包围的边界框。此外，我们计算最终查询的图像大小，该大小以像素为单位。

注意：在免费试用期间，图像的每个方向的尺寸限制为 2500 像素，因此请相应地调整您的边界框和分辨率。

```py
# define the bounding box coordinates using long-lat terminology
target_area_coords = (46.16, -16.15, 46.51, -15.58)

# define the image resolution (10m, 20m, 60m)
resolution = 60

# define the bounding box object
from sentinelhub import CRS, BBox, bbox_to_dimensions
target_bbox = BBox(bbox=target_area_coords, crs=CRS.WGS84)

# a quick one-liner to compute the pixel-size of the final image:
target_size = bbox_to_dimensions(target_bbox, resolution=resolution)
print('The image's size at ' + str(resolution) + ' resolution: ',  target_size)
```

此单元格的输出：

![](img/4eb9cf4af72b86a4e594656e2d336e65.png)

接下来，使用 Sentinel 教程中的 API 查询示例，我们可以调用 API 并查询符合我们分辨率设置的范围内的数据，同时指定我们感兴趣的卫星波段。在这里，我们使用波段 2、3 和 4，对应于可见光谱范围内的红、绿、蓝颜色通道。

此外，通过将 mosaicking_order 设置为 LEAST_CC，我们将查询具有最低云覆盖率值的特定时间间隔的卫星图像。

```py
# here we define the input query

from sentinelhub import DataCollection, MimeType, MosaickingOrder, SentinelHubRequest

evalscript_true_color = """
    //VERSION=3

    function setup() {
        return {
            input: [{
                bands: ["B02", "B03", "B04"]
            }],
            output: {
                bands: 3
            }
        };
    }

    function evaluatePixel(sample) {
        return [sample.B04, sample.B03, sample.B02];
    }
"""

request_true_color = SentinelHubRequest(
            evalscript=evalscript_true_color,
            input_data=[
                SentinelHubRequest.input_data(
                    data_collection=DataCollection.SENTINEL2_L1C,
                    time_interval=("2023-01-01", "2024-01-01"),
                    mosaicking_order=MosaickingOrder.LEAST_CC,
                )
            ],
            responses=[SentinelHubRequest.output_response("default", MimeType.PNG)],
            bbox=target_bbox,
            size=target_size,
            config=config,
        )

true_color_imgs = request_true_color.get_data()
image = true_color_imgs[0]
image
```

此单元格的输出，存储栅格化卫星图像数据的 numpy 数组：

![](img/0408afbf50d158992a26d864de737638.png)

现在，通过以某种方式缩放 numpy 数组值来绘制结果，以使图像在真彩色 RGB 范围内具有良好的对比度和可见性。人们可以在 Python 中甚至在对最终导出的图像进行进一步调整以增强图像质量和对比度。

```py
import matplotlib.pyplot as plt
import numpy as np

f, ax = plt.subplots(1,1,figsize=(10,10))

factor=2.05 / 255
clip_range=(0, 200)

ax.imshow(np.clip(image * factor, *clip_range))
```

此单元格的输出：

![基于 Sentinel 示例代码的示例卫星图像](img/478ed52122903b2b0978508c955c76d7.png)

基于 Sentinel 示例代码的示例卫星图像。

现在，让我们把这个封装成一个函数，并获取全球几个有趣地点的视觉效果。

```py
def download_image(target_area_coords, resolution):

    # define the bounding box object
    target_bbox = BBox(bbox=target_area_coords, crs=CRS.WGS84)
    target_size = bbox_to_dimensions(target_bbox, resolution=resolution)
    print('The image's size at ' + str(resolution) + ' resolution: ',  target_size)

    # init the query
    evalscript_true_color = """
        //VERSION=3

        function setup() {
            return {
                input: [{
                    bands: ["B02", "B03", "B04"]
                }],
                output: {
                    bands: 3
                }
            };
        }

        function evaluatePixel(sample) {
            return [sample.B04, sample.B03, sample.B02];
        }
    """

    # get the data
    request_true_color = SentinelHubRequest(
                evalscript=evalscript_true_color,
                input_data=[
                    SentinelHubRequest.input_data(
                        data_collection=DataCollection.SENTINEL2_L1C,
                        time_interval=("2023-01-01", "2024-01-01"),
                        mosaicking_order=MosaickingOrder.LEAST_CC,
                    )
                ],
                responses=[SentinelHubRequest.output_response("default", MimeType.PNG)],
                bbox=target_bbox,
                size=target_size,
                config=config,
            )

    true_color_imgs = request_true_color.get_data()
    image = true_color_imgs[0]

    # plot the data
    f, ax = plt.subplots(1,1,figsize=(10,10))
    factor=2.0 / 255
    clip_range=(0, 200)
    ax.imshow(np.clip(image * factor, *clip_range))
    ax.axis('off')
```

*匈牙利巴拉顿湖的预览：*

```py
target_area_coords = (17.1055894908987192,47.15783093995728, 18.252391267583046, 46.60415867989036)
resolution = 60

download_image(target_area_coords, resolution)
```

![](img/17d9e53d92c83b7a7f454625af86fd72.png)

*阿根廷的佩里托莫雷诺冰川：*

```py
target_area_coords = (-73.15480000852375,-50.376712087300675,-72.92235409436927, -50.52489277557761)
resolution = 10
download_image(target_area_coords, resolution)
```

![](img/0ceafde56cbc4d47242fd313e11f888f.png)

*马尔代夫的一个美丽的环礁：*

```py
target_area_coords = (72.70900633500187, 3.032187530924483 , 73.12923489370033, 2.6351608765294827)
resolution = 20
download_image(target_area_coords, resolution)
```

![](img/f3b387825d8e5fa31f433f8c3a38ff4f.png)

*澳大利亚南部的 Bumbunga 湖：*

```py
target_area_coords = (138.1467833742433, -33.827908049913276,138.23094555171292, -33.95376441094313)
resolution = 10
download_image(target_area_coords, resolution)
```

![](img/9c6550077149362237e04afd1532ec02.png)

*迪拜的棕榈岛：*

```py
target_area_coords = (55.076501959959515, 25.176112472405652, 55.1850748041356, 25.0523812683095)
resolution = 10
download_image(target_area_coords, resolution)
```

![](img/480ce5984da13b168d67dfaa6383c9cd.png)

*格陵兰岛的象足冰川：*

```py
target_area_coords = (-19.775848942751963,80.935666488578635,  -19.142019641734414, 80.86476334882002)
resolution = 10
download_image(target_area_coords, resolution)
```

![](img/4a41cde09eea5987f525df4ae084b581.png)

## 3. 创建时间流逝动画

在本教程的最后部分，我首先创建了一个输出文件夹，然后更新了之前的数据下载器和可视化函数以保存输出图像。

此外，我还将时间间隔的值设置为，每个月内随机时间出现，但允许最佳可见性的最不云的快照——从 2016 年回溯到每个月，这意味着时间流逝将超过 50 帧。 

```py
import os
foldout = 'frames'
if not os.path.exists(foldout):
    os.makedirs(foldout)
```

然后，我更新了下载器函数，添加了一些小功能——将年份和月份作为输入，并将下载的图像保存下来，而不是在笔记本中显示。此外，我还按年份和月份标注了每一帧。

```py
import calendar

def save_image(target_area_coords, resolution, year, month, foldout):

    # get the naming terminology
    month_names = [calendar.month_name[i] for i in range(1, 13)]
    timestamp = str(year) + ' - ' + month_names[month-1]
    title = foldout + '/' + str(year) + ' - ' + str(month) + ' - ' + month_names[month-1]
    if not os.path.exists(title + '.png'):

        # define the bounding box object
        target_bbox = BBox(bbox=target_area_coords, crs=CRS.WGS84)
        target_size = bbox_to_dimensions(target_bbox, resolution=resolution)

        # init the query
        evalscript_true_color = """
            //VERSION=3

            function setup() {
                return {
                    input: [{
                        bands: ["B02", "B03", "B04"]
                    }],
                    output: {
                        bands: 3
                    }
                };
            }

            function evaluatePixel(sample) {
                return [sample.B04, sample.B03, sample.B02];
            }
        """

        # get the data
        request_true_color = SentinelHubRequest(
                    evalscript=evalscript_true_color,
                    input_data=[
                        SentinelHubRequest.input_data(
                            data_collection=DataCollection.SENTINEL2_L1C,
                            time_interval=(str(year) + "-" + str(month) + "-01", str(year) + "-" + str(month) + "-28"),
                            mosaicking_order=MosaickingOrder.LEAST_CC,
                        )
                    ],
                    responses=[SentinelHubRequest.output_response("default", MimeType.PNG)],
                    bbox=target_bbox,
                    size=target_size,
                    config=config,
                )

        true_color_imgs = request_true_color.get_data()
        image = true_color_imgs[0].astype(np.uint8)

        # plot the data
        f, ax = plt.subplots(1,1,figsize=(10,10))
        factor=2.0 / 255
        clip_range=(0, 200)
        ax.imshow(np.clip(image * factor, *clip_range))
        ax.axis('off')

        ax.annotate(timestamp, xy=(0.0125, 0.967), xycoords='axes fraction', ha='left', va='center',
                bbox=dict(boxstyle='round', alpha=0.0), fontsize=26, color='w')

        plt.savefig(title + '.png', dpi = 200, bbox_inches = 'tight')
        plt.tight_layout()
        plt.close()
```

现在运行这个函数，获取关于佩里托莫雷诺冰川的一系列图像：

```py
target_area_coords = (-73.15480000852375,-50.376712087300675,-72.92235409436927, -50.52489277557761)
resolution = 10

for year in range(2016, 2025):

    for month in range(1,11):
    #for month in range(1,3):    

        if year == 2024:
            if month<4:
                save_image(target_area_coords, resolution, year, month, foldout)
        else:
            save_image(target_area_coords, resolution, year, month, foldout)
```

最后，让我们将帧组合成一个动画：

```py
from PIL import Image

png_files = [f for f in os.listdir(foldout) if f.endswith('.png')]

png_files.sort()

frames = []

for png_file in png_files:
    file_path = os.path.join(foldout, png_file)
    img = Image.open(file_path)
    frames.append(img)

output_gif_path = 'footage_complete.gif'

frames[0].save(
    output_gif_path,
    save_all=True,
    append_images=frames[1:],
    duration=200,  # Set the duration between frames in milliseconds
    loop=0  # Set loop to 0 for an infinite loop, or any positive integer for a finite loop
)
```

![显示佩里托莫雷诺冰川 8 年的卫星图像资料。](img/11627543d80f57308502a1fe46da2982.png)

显示佩里托莫雷诺冰川 8 年的卫星图像资料。

在这段视频中，我们可能会看到几个完全多云的帧——因此，在实际操作中，可能值得删除这些帧以获得更平滑的动画。为了同样的原因，有人可能会调整帧合并算法。

最后，让我们只选取每年的 1 月，进行一年一度的对比时间轴。这段视频将更清楚地展示冰川逐年减少的真正令人沮丧的规模，以可检测和可见的方式。这个例子也展示了使用卫星图像进行环境监测的强大实例。

```py
from PIL import Image

png_files = [f for f in os.listdir(foldout) if 'January' in f]

png_files.sort()

frames = []

for png_file in png_files:
    file_path = os.path.join(foldout, png_file)
    img = Image.open(file_path)
    frames.append(img)

output_gif_path = 'footage_januaries.gif'

frames[0].save(
    output_gif_path,
    save_all=True,
    append_images=frames[1:],
    duration=200, 
    loop=0  
)
```

![8 年卫星图像资料展示了每年一月的佩里托莫雷诺冰川。](img/1b10a534eda3c81181bf73bc639d17e3.png)

8 年卫星图像资料展示了每年一月的佩里托莫雷诺冰川。

**更新**

使用以下代码块，您还可以在帧之间添加渐变效果：

```py
from PIL import Image, ImageDraw

png_files = [f for f in os.listdir(foldout) if f.endswith('.png')]

png_files.sort()

frames = []

for png_file in png_files:
    file_path = os.path.join(foldout, png_file)
    img = Image.open(file_path)
    frames.append(img)

# Define the duration for each frame in milliseconds
frame_duration = 100

# Define the number of frames for the crossfade transition
crossfade_frames = 6

# Create a list to store the crossfaded frames
crossfaded_frames = []

# Iterate through pairs of consecutive frames
for i in range(len(frames) - 1):
    # Extract current and next frames
    current_frame = frames[i]
    next_frame = frames[i + 1]

    # Create a sequence of crossfaded frames between the current and next frames
    for j in range(crossfade_frames + 1):
        # Calculate the alpha value for blending
        alpha = j / crossfade_frames

        # Blend the current and next frames using alpha blending
        blended_frame = Image.blend(current_frame, next_frame, alpha)

        # Append the blended frame to the list of crossfaded frames
        crossfaded_frames.append(blended_frame)

# Add the last frame without crossfading
crossfaded_frames.append(frames[-1])

output_gif_path = 'footage_complete_2.gif'

# Save the GIF with crossfaded frames
crossfaded_frames[0].save(
    output_gif_path,
    save_all=True,
    append_images=crossfaded_frames[1:],
    duration=frame_duration,  # Set the duration between frames in milliseconds
    loop=0  # Set loop to 0 for an infinite loop, or any positive integer for a finite loop
)
```
