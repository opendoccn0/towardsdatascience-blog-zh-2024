# 使用 AI 天气预报模型追踪飓风

> 原文：[`towardsdatascience.com/tracking-hurricanes-with-ai-weather-models-6f09e5b52839`](https://towardsdatascience.com/tracking-hurricanes-with-ai-weather-models-6f09e5b52839)

2024 年 10 月 9 日星期三，[飓风米尔特](https://en.wikipedia.org/wiki/Hurricane_Milton#Meteorological_history)在上午 8:00（当地时间 EDT）登陆。风暴在傍晚时分到达佛罗里达州西海岸。这是迄今为止 2024 年最强的热带气旋。

在这里，我探讨了 AI 天气预报模型[PanguWeather](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.nature.com/articles/s41586-023-06185-3&ved=2ahUKEwiNure1-4GJAxUGB9sEHZL3JOoQFnoECBQQAQ&usg=AOvVaw225Adu3_z60DZm6X0Wznaw)如何预测飓风米尔特。包含代码片段以帮助您复制和扩展我的分析。

AI 天气预报模型使用历史天气数据来预测今天的天气。

要生成自己的 AI 天气预报，你需要一个预训练的天气模型和初始化数据。这两个都可以在欧洲中期天气预报中心（ECMWF）的[GitHub](https://github.com/ecmwf-lab/ai-models)上找到。

我使用了欧洲中期天气预报中心提供的[预训练模型和初始化数据](https://github.com/ecmwf-lab/ai-models)来创建全球天气预报。

按照以下[安装说明](https://github.com/ecmwf-lab/ai-models?tab=readme-ov-file#ai-models)开始预报：

```py
ai-models --assets panguweather --input ecmwf-open-data panguweather
```

我的预报开始日期是 10 月 8 日星期二上午 8:00（当地时间 EDT）。在笔记本电脑 CPU 上完成需要 1.4 小时。使用 GPU，PanguWeather 可以在几分钟内提供全球预报。

PanguWeather 以六小时的时间步长和 0.25°（25 公里）的空间分辨率预测大气状态。输出文件大小为 5.5GB。技术上，输出是三维的，但我们只对大气底层感兴趣，即地面。

我们将使用 Python 库 *xarray* 和 *cartopy* 来分析以下关于飓风米尔特的方面：

+   比较 AI 预测的暴风路径与米尔特的实际路径

+   两个不同时间点的海平面气压

+   着陆点的风速

### 暴风路径

为了最小化飓风造成的死亡和损害风险，早期预警系统是必不可少的。预测热带风暴将在哪里登陆非常重要。这是预期影响最大的区域。

现在米尔特已经过去，我们可以将 AI 预测的暴风路径与记录的路径进行比较。

在面板中，红色圆圈显示 PanguWeather 预测的米尔特路径。透明背景图像中的彩色圆圈显示实际路径。

![由作者创建的图像。记录的风暴路径由 Tavantius 使用维基百科：热带气旋项目/路径创建。背景图像来自 NASA。跟踪数据来自 NHC。公有领域，https://commons.wikimedia.org/w/index.php?curid=153575499](img/a66c6c89b6060feb3853611ee7364a2c.png)

由作者创建的图像。记录的风暴路径由 Tavantius 使用维基百科：热带气旋项目/路径创建。背景图像来自 NASA。跟踪数据来自 NHC。公有领域，[`commons.wikimedia.org/w/index.php?curid=153575499`](https://commons.wikimedia.org/w/index.php?curid=153575499)

要创建这个图，我们首先打开输出文件并选择感兴趣的区域。我们使用[xarray](https://docs.xarray.dev/en/stable/)，这是一个对内存过大的文件有用的库。

```py
import xarray as xr
full_ds = xr.open_dataset('panguweather.grib')
[lat_min, lat_max, lon_min, lon_max] = [20, 35, 270, 290] # Focus on Gulf and Florida
ds = full_ds.sel(latitude=(full_ds.latitude >= lat_min) &amp; (full_ds.latitude < lat_max),
            longitude=(full_ds.longitude >= lon_min) &amp; (full_ds.longitude < lon_max),
            isobaricInhPa=1000, # this pressure level corresponds to the ground
           )
```

我们随后通过寻找每个预报步骤的平均海平面气压的最小值来提取风暴中心。

```py
centers = []

for step in range(10):
    # track the minimum of sea level pressure
    vals = ds.sel(step=ds.step[step])['msl'].values
    centers.append(np.unravel_index(np.argmin(vals), vals.shape))

center_x = [ds.latitude[c[0]] for c in centers]
center_y = [ds.longitude[c[1]] for c in centers]
```

最后，我们使用[cartopy](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://scitools.org.uk/cartopy/&ved=2ahUKEwjy1e6X6IWJAxUwcvEDHR6zNPAQFnoECCgQAQ&usg=AOvVaw3pMxOQMfAQZ-yCUv2Ylw-U)创建该区域的地图，并添加反映自然地球的库存图像。

```py
fig, ax = plt.subplots(figsize=(10, 4.0), subplot_kw={'projection': ccrs.PlateCarree()})
# Add coastlines and borders
ax.coastlines()
ax.add_feature(cfeature.BORDERS)
ax.add_feature(cfeature.STATES, lw=0.25)

ax.plot(center_y, center_x, transform=ccrs.PlateCarree(), marker='o', color='C3')
ax.stock_img()
ax.set_extent((ds.longitude.min(), ds.longitude.max(), ds.latitude.min(), ds.latitude.max()))

ax.text(*tampa, 'Tampa', transform=ccrs.PlateCarree(), color='C7', ha='left', va='bottom')
ax.scatter(*tampa, color='white', marker='s')
```

在海洋和登陆点，AI 预测的飓风路径与记录的路径非常吻合。我们观察到当 Milton 穿过佛罗里达州并进入大西洋时，存在轻微的偏差。

我们应该注意，此时，Milton 的风力等级从 5 级减弱到 1 级飓风。这使得“风暴眼”不那么明显，我的估算风暴中心的方法将不够准确。

### 平均海平面气压

热带风暴是低压系统。面板显示了周二下午（左）和周三下午（右）的平均海平面气压。风暴在 24 小时内移动了相当长的距离，正向佛罗里达西海岸移动。

![由作者创建的图像。](img/8dbcb0c635ab73052d9186510d786006.png)

由作者创建的图像。

我们使用*cartopy*在地图上创建等高线图。这是复制给定预报步骤的图表的代码片段：

```py
# Cartopy figure with projection
fig, ax = plt.subplots(figsize=(10, 4.0), subplot_kw={'projection': ccrs.PlateCarree()})

# Add coastlines and borders
ax.coastlines()
ax.add_feature(cfeature.BORDERS)
ax.add_feature(cfeature.STATES, lw=0.25)

# for colormap
clevels = np.arange(970, 1030, 5)
step = 6 # change this for other forecast steps

dds = ds.sel(step=ds.step[step])
tampa = [360-82.4572, 27.9506]

# Add contour plot, specifying the transform
contour = ax.contourf(dds['longitude'], dds['latitude'], dds['msl']/100, 
                      cmap='magma', levels=clevels,
                      transform=ccrs.PlateCarree())

cbar = plt.colorbar(contour, ax=ax, orientation='vertical')
cbar.set_label('Mean sea-level pressure (hPa)')

# Add Tampa Fl
ax.scatter(*tampa, transform=ccrs.PlateCarree(), color='white', label='Tampa')
ax.text(*tampa, 'Tampa', transform=ccrs.PlateCarree(), color='white', ha='left', va='bottom')

# Add time stamp
utc_time = pd.Timestamp(dds['valid_time'].values, tz='UTC')
est_time = utc_time.tz_convert('America/New_York')

ax.set_title(est_time.strftime('%A %m/%d %I:%M %p (EDT)'))
```

### 风速

空气围绕风暴中心旋转，可以达到非常高的风速。Milton 最初被归类为[5 级飓风](https://en.wikipedia.org/wiki/Saffir–Simpson_scale#Category_5)，风速超过 70 m/s。

我们分析预计登陆时间附近的风速。你可以清楚地看到风速低下的“风暴眼”。陆地的风速低于海洋。预计沿海地区风速将超过 18 m/s。

![由作者创建的图像。](img/d6680d66b436a245aeb9cb6285848bc8.png)

由作者创建的图像。

风速并未明确包含在 PanguWeather 的输出文件中。我们需要从表示纬度和经度方向风速的变量 *u10* 和 *v10* 中计算它。然后我们可以重新使用上面的等值线图脚本。

```py
ds['windspeed'] = (ds['u10']**2 + ds['v10']**2)**0.5
```

* * *

### 人工智能天气模型的局限性

PanguWeather 没有捕捉到与飓风相关的高风速。该模型是在天气再分析数据上训练的，而这些数据[据称低估了风速](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://wes.copernicus.org/articles/9/1727/2024/%23:~:text%3DIn%2520this%2520article%252C%2520we%2520address,water%2520level%2520conditions%2520are%2520underestimated).&ved=2ahUKEwjQloDggoKJAxVRSvEDHQOgHgkQFnoECBAQAw&usg=AOvVaw2qY4Jc8Omqid8T9Q8ysHWk).

PanguWeather 不预报降水。这对于评估飓风的影响至关重要。

与现代数值天气预报相比，人工智能天气预报的分辨率较低。PanguWeather 提供每六小时一次的预报，空间分辨率为 25 公里。领先的数值天气预报模型 ECMWF 高分辨率模型提供每小时预报，分辨率为 9 公里。

极端事件对人工智能天气模型来说是一个挑战：与标准大气条件相比，它们在训练数据中出现的频率较低。在这种情况下，PanguWeather 在捕捉米尔顿的路径和强度方面做得非常好。

预报初始化使用最新的公开数据。ECMWF [提供开放天气数据](https://www.ecmwf.int/en/forecasts/datasets/open-data) ，分辨率为 0.25°。数据以 1 小时短的延迟向付费层客户发布。

尽管如此，开放数据和预训练模型使任何人都能创建全球天气预报。我希望我的文章能激励你探索数据科学、深度学习和气象学的交汇点！

### 参考文献

+   **预报初始化数据**: 版权 "© [2024] 欧洲中期天气预报中心 (ECMWF)". 来源 [www.ecmwf.int](http://www.ecmwf.int/). 此数据在创意共享署名 4.0 国际 (CC BY 4.0) 许可下发布。[`creativecommons.org/licenses/by/4.0/`](https://creativecommons.org/licenses/by/4.0/). *免责声明：ECMWF 对数据中的任何错误或遗漏、其可用性或由此产生的任何损失或损害概不承担任何责任。*

+   **PanguWeather:** Bi, K., Xie, L., Zhang, H. *et al.* Accurate medium-range global weather forecasting with 3D neural networks. *Nature* **619**, 533–538 (2023). [`doi.org/10.1038/s41586-023-06185-3`](https://doi.org/10.1038/s41586-023-06185-3)
