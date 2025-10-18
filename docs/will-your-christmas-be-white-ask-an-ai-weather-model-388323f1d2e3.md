# 你的圣诞节会是白色的吗？问一个 AI 天气模型！

> 原文：[`towardsdatascience.com/will-your-christmas-be-white-ask-an-ai-weather-model-388323f1d2e3`](https://towardsdatascience.com/will-your-christmas-be-white-ask-an-ai-weather-model-388323f1d2e3)

*"我梦见了一个白色的圣诞节"…* 当你在圣诞节那天睁开眼睛时，你会看到雪吗？当然，你可以直接打开手机上的天气应用并查看预报。

但作为一个真正的 AI 爱好者，你可以使用预训练的 AI 天气模型来创建你自己的全球天气预测。

AI 天气预报非常轻量，您可以在[Google Colab](https://colab.research.google.com)、[Lightning Studio](https://lightning.ai)的免费版本或甚至您的笔记本电脑上轻松运行它。

您可以直接从我的[已发布笔记本](https://lightning.ai/crlna/studios/ai-weather-models)开始，这样可以帮助您节省一些打字时间。

### 创建 AI 天气预报

我们将使用欧洲气象服务 ECMWF 的**ai-models**包来创建 AI 天气预报。它包含了我们需要的所有工具：

+   下载预训练的 AI 天气模型

+   下载最近的开放天气预报初始化数据

+   进行预报

复制[我的笔记本](https://lightning.ai/crlna/studios/ai-weather-models)，或在云环境或您的笔记本电脑上打开一个笔记本。如果您有一个 GPU 可用，请确保您的当前运行时已连接到它——这将加快速度。

要安装包和预训练的天气模型，运行以下命令。您可以使用终端或在工作簿内工作，在行首添加感叹号(!)。

```py
pip install git+https://github.com/ecmwf-lab/ai-models
pip install ai-models-fourcastnet

# or from within a Jupyter notebook
!pip install git+https://github.com/ecmwf-lab/ai-models
!pip install ai-models-fourcastnet
```

有几种不同的 AI 天气模型可供选择。我们选择[NVIDIA 的 Fourcastnet](https://arxiv.org/pdf/2202.11214)，因为它包含了降水和地表温度。

要执行天气预报，运行以下命令：

```py
ai-models --download-assets # download the pretrained model weights
          -- assets ./pretrained_fourcastnet # store weights in this directory
          -- input opendata # ECMWF input data that is openly available
          fourcastnet # model identifier
```

如果你有一个 GPU，这个 10 天的天气预报只需几分钟。

程序将从 ECMWF 下载最新的开放天气数据。当我准备这篇文章时，预报开始日期是 2024-12-15 12:00:00 UTC。一个预报步骤覆盖六小时，并在 2 秒内完成。

您现在将看到一个大的文件**fourcastnet.grib**（约 800MB）。这包含了天气预报。它以 GRIB 格式存储，这是在天气和气候建模中广泛使用的格式。

### 地表温度的全局图

要从数据集中检索地表温度和降水量，我们使用**xarray**库访问它。

打开数据集，只加载地表温度和降水量。

```py
import xarray as xr
ds = xr.open_dataset('fourcastnet.grib', backend_kwargs={
        "filter_by_keys": {"shortName": ["2t", "tp"]}
    })
```

数据集包含 41 个时间步骤。我们通过比较 UTC 时间戳与*‘2024-12-25T12:00:00’*来选择最接近圣诞节的那一个。

```py
import numpy as np
datetime_array = ds.valid_time.values # forecast time
target_time = np.datetime64('2024-12-25T12:00:00') # target time

# Find the closest datetime
closest_time = datetime_array[np.abs(datetime_array - target_time).argmin()]
closest_step = np.abs(datetime_array - target_time).argmin()
```

我们将使用**cartopy**库在地图上绘制温度和降水量。

这是我们的圣诞节全球地表温度图。检查你的位置——你的圣诞节会下雪吗？对我们德国人来说，前景并不太乐观。

![使用人工智能天气模型创建的全球地表温度图](img/2ab965faf4fb3f119eaeefd6bc56c3ee.png)

使用人工智能天气模型创建的全球地表温度图。

该图是用以下代码生成的。我选择了罗宾逊投影和发散色图，其中红色代表高于冰点的温度，蓝色代表低于冰点的温度。

```py
 # Global coordinate grid
lon_grid, lat_grid = np.meshgrid(ds.longitude.values, ds.latitude.values)

# Global temperature values (convert to Celsius)
z_values = ds.t2m.values - 273.15
t_max = 45\. # restrict to maximum temperature
z_values = np.clip(z_values, -t_max, t_max)
z_levels = np.arange(-t_max, +t_max+1, 2.5)

# Set up the figure and map projection
fig, ax = plt.subplots(figsize=(12, 6), 
            subplot_kw={'projection': ccrs.Robinson()})

# Add map features
ax.add_feature(cfeature.LAND, edgecolor='black')
ax.add_feature(cfeature.OCEAN)
ax.add_feature(cfeature.COASTLINE)

# Create the contour plot
contour = ax.contourf(
    lon_grid, lat_grid, z_values, 
    levels=z_levels,           # Number of contour levels
    cmap='RdBu_r',      # Colormap
    transform=ccrs.PlateCarree()  # Transform coordinates to map projection
)

# Add colorbar
cbar = plt.colorbar(contour, orientation='horizontal', pad=0.05, shrink=0.8)
cbar.set_label('Surface temperature (°C)')

ax.set_title(closest_time, fontsize=16)
```

温度尺度是摄氏度，因为我习惯于使用它，你可以修改代码以显示华氏度：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fmath.embed.fun%2Fembed%2FcnJKFVHNBKpWTaQKEVWE7L&display_name=Embed+Fun&url=https%3A%2F%2Fmath.embed.fun%2FcnJKFVHNBKpWTaQKEVWE7L&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=embed`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fmath.embed.fun%2Fembed%2FcnJKFVHNBKpWTaQKEVWE7L&display_name=Embed+Fun&url=https%3A%2F%2Fmath.embed.fun%2FcnJKFVHNBKpWTaQKEVWE7L&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=embed)

### 包含降水量

通过观察温度，我们只能确定我们是否具有适合降雪的正确大气条件。但我们还需要降雪；全球有许多地区非常寒冷，但很少看到降水！

我们现在选择一个正射地图投影，这样我们就可以专注于一个单一的区域。我将中央纬度和经度设置为与德国中心相匹配——尝试其他坐标对！

![正射投影下的全球地表温度和降水量](img/75e83a115e98cfa6a8c1f8a45a6e0551.png)

正射投影下的全球地表温度和降水量。

降水量在陆地上几乎为零，但如果你仔细看，你会看到中欧和斯堪的纳维亚半岛将会有一些降水。这将是雨或降雪，具体取决于温度。

这是重新创建包含两个子图的图像的代码：

```py
# Set up the figure and map projection
fig, ax = plt.subplots(
    1, 2,
    figsize=(12, 6),
    subplot_kw={'projection': ccrs.Orthographic(central_latitude=45, central_longitude=11) }  # PlateCarree for global map
)

# Add map features
ax[0].add_feature(cfeature.LAND, edgecolor='black')
ax[0].add_feature(cfeature.OCEAN)
ax[0].add_feature(cfeature.COASTLINE)

# Create the contour plot
contour = ax[0].contourf(
    lon_grid, lat_grid, z_values, 
    levels=z_levels,           # Number of contour levels
    cmap='RdBu_r',      # Colormap
    transform=ccrs.PlateCarree() # Transform coordinates to map projection
)

# Add colorbar
cbar = plt.colorbar(contour, orientation='horizontal', pad=0.05, shrink=0.8, ax=ax[0])
cbar.set_label('Temperature (°C)')

# Global precipitation values
p_values = ds.tp.values[1]

# Add map features
ax[1].add_feature(cfeature.LAND, edgecolor='black')
ax[1].add_feature(cfeature.OCEAN)
ax[1].add_feature(cfeature.COASTLINE)

# Create the contour plot
contour = ax[1].contourf(
    lon_grid, lat_grid, p_values, 
    levels=20,           # Number of contour levels
    cmap='Blues',      # Colormap
    transform=ccrs.PlateCarree() # Transform coordinates to map projection
)

# Add colorbar
cbar = plt.colorbar(contour, orientation='horizontal', pad=0.05, shrink=0.8, ax=ax[1])
cbar.set_label('Total precipitation')
```

### 摘要

你的圣诞节会是白色的吗？查看全球地表温度和降水图，以回答你所在位置的这个问题。对我来说在德国，答案很可能是不会（正如预期的那样）。

好消息是，圣诞老人在芬兰北极的罗瓦涅米家中会看到雪。

通过实验投影参数，你可以将地球旋转到正确的角度，以聚焦于你感兴趣的区域。

人工智能天气模型使气象学对每个人来说都变得触手可及。有了像 Lightning Studio 或 Google Colab 这样的免费资源，你可以创建自己的天气预报。但即使在现代笔记本电脑上，这也是可行的——你只需要等待更长一点时间。

评估稍微有些棘手，因为你需要使用自定义的 GRIB 格式。我希望我的绘图脚本能够激发你开始开发自己的天气图！

要从我的已发布 Lightning Studio 开始，请点击此链接：[`lightning.ai/crlna/studios/ai-weather-models`](https://lightning.ai/crlna/studios/ai-weather-models)。

### 参考文献

+   **预报初始化数据**：版权所有 "© [2024] 欧洲中期天气预报中心 (ECMWF)"。来源 [www.ecmwf.int](http://www.ecmwf.int/)。此数据在创意共享署名 4.0 国际 (CC BY 4.0) 许可下发布。[`creativecommons.org/licenses/by/4.0/`](https://creativecommons.org/licenses/by/4.0/)。*免责声明：欧洲中期天气预报中心不对数据的任何错误或遗漏、其可用性，或因使用数据而产生的任何损失或损害承担任何责任。*

+   ECMWF，AI 天气模型，[`github.com/ecmwf-lab/ai-models/`](https://github.com/ecmwf-lab/ai-models/blob/main/pyproject.toml)。

+   Pathak 等人，FourCastNet：使用自适应傅里叶神经网络算子的全球数据驱动高分辨率天气模型，[`arxiv.org/abs/2202.11214`](https://arxiv.org/abs/2202.11214) (2022)。
