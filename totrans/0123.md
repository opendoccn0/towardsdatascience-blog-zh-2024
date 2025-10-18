# 使用 Python 分析麦迪逊湖冰相

> 原文：[`towardsdatascience.com/analyzing-lake-mendota-ice-phenology-withpython-03f2e95ac4bc`](https://towardsdatascience.com/analyzing-lake-mendota-ice-phenology-withpython-03f2e95ac4bc)

威斯康星州麦迪逊的麦迪逊湖可以说是世界上最被研究的湖泊之一，并且拥有追溯到 1850 年代的冰相记录。目前维护这一记录的威斯康星大学气候办公室已经做出了巨大的努力，使数据变得可下载。[`climatology.nelson.wisc.edu/first-order-station-climate-data/madison-climate/lake-ice/history-of-ice-freezing-and-thawing-on-lake-mendota/`](https://climatology.nelson.wisc.edu/first-order-station-climate-data/madison-climate/lake-ice/history-of-ice-freezing-and-thawing-on-lake-mendota/)。然而，绘制随时间变化的冰上日期的简单图表仍然需要用户做一些工作才能使其易于阅读。这就是我创建 *[mendotapy](https://mendotapy.readthedocs.io/en/latest/)* 的原因，这是一个开源（MIT 许可）的 Python 包，它允许以分析准备好的格式检索这些宝贵的数据。它包含一些内置工具，可以轻松完成常见的转换。

我认为这个数据集从气候角度来看很有趣，但我认为任何人都可以找到这个数据集的相关性。例如，它可以作为一个玩具数据集来练习回归分析、统计预测或光谱分析。

在这篇文章中，我将描述这个包，展示一些数据图，并以制作这个包时遇到的挑战作为总结。生成这些图表的所有代码都包含在这篇文章中，而包的代码可以在 [GitHub](https://github.com/lgloege/mendotapy) 上找到（欢迎贡献）。

* * *

## 安装和使用包

首先，你需要通过 `pip` 安装这个包。

```py
pip install mendotapy
```

安装后，只需两行代码即可检索麦迪逊湖冰相的分析准备副本，并以 Pandas DataFrame 返回。

```py
import mendotapy
df = mendotapy.retrieve_data()
```

优点在于所有预处理工作都为你准备好了，你可以直接进入分析！图 1 显示了数据框的截图。

![图 1. 数据框的截图（图片由作者提供）](img/2bec354b4e794ea943c915fad5641fcd.png)

图 1. 数据框的截图（图片由作者提供）

你会注意到有些季节是重复的（例如 2018–19）。这表示在单个季节内湖泊融冰两次的年份。然而，气候办公室只提供该季节最近一次冻结/融冰周期的持续时间。

我还添加了 `latitude`、`longitude`、`lakename` 和 `lakecode` 到数据集中，以确保与国家冰雪数据中心（NSIDC）的[全球湖泊和河流冰现象](https://nsidc.org/data/lake_river_ice/)保持一致。后者是超过 500 个湖泊和河流的冰现象数据的宝贵资源。尽管，在撰写本文时，数据库包含的时间覆盖范围截至 2018 年 2 月 2 日。`mendotapy` 允许你访问梅多塔湖的最新数据。

## DataFrame 访问器

如果你只想得到季节的开始怎么办？例如，季节是 `2023-24` 但你只想得到 `2023`？或者如果你想要冰封日期的年份（DOY）怎么办？为了便于这种功能，我们向包中添加了一个 DataFrame 访问器。

这个附加功能在名为 `utils` 的访问器中

```py
df.utils.season_start() # returns list of the start of the season

df.utils.iceon_doy()    # returns list of ice on day of year
df.utils.iceoff_doy()   # returns list of ice off day of year
```

这使得冰封日与这样的图表绘制：

```py
import matplotlib.pyplot as plt

season_start = df.utils.season_start()
iceon_doy = df.utils.iceon_doy()

plt.plot(season_start, iceon_doy)
```

这产生了图 2 中所示的图表。

![图 2：冰封日与时间的关系（图片由作者提供）](img/7d6ef16a205c906d21364a5ac1874911.png)

图 2：冰封日与时间的关系（图片由作者提供）

为什么这个看起来这么尖锐？在大多数季节，冰封日期发生在 12 月，但有时如果那个季节夏季异常温暖，它可能会发生在 1 月。改善这个图表的一种方法是将 DOY 值“包裹”到下一年。换句话说，将 1 月份发生的 DOY 值加 365。在 `mendotapy` 中这样做，只需使用 `df.utils.iceon_doy_wrapped()` 方法。因此，新的代码看起来像

```py
import matplotlib.pyplot as plt

season_start = df.utils.season_start()
iceon_doy_wrapped = df.utils.iceon_doy_wrapped()

plt.plot(season_start, iceon_doy_wrapped)
```

应用这个技巧，我们可以清楚地看到数据中的上升趋势

![冰封日与时间的关系。在这个图中，年份大于 365 或 366 的天数表示下一年（图片由作者提供）](img/747345e18be504810bb13055a3218098.png)

冰封日与时间的关系。在这个图中，年份大于 365 或 366 的天数表示下一年（图片由作者提供）

* * *

## 如何创建一个访问器

创建这样的[访问器](https://pandas.pydata.org/docs/reference/api/pandas.api.extensions.register_dataframe_accessor.html)对我来说是新的，并且为 Pandas（以及 Xarray）打开了一个全新的可能性世界。让我们深入了解这些访问器是如何工作的。

我的做法是从一个我知道在 DataFrame 上工作的函数开始。例如，下面的函数将返回一个包含季节开始的列表。

```py
def season_start(df):
        """start of the season

        Returns
        -------
            list: start of the season.
                  e.g., the 2023-2024 winter season return 2023
        """
        season_list = []
        for index, row in df.iterrows():
            season = int(row["season"].split("-")[0])
            season_list.append(season)
        return season_list
```

然后，你可以将函数应用于 DataFrame。

```py
import mendotapy

# load raw data
df = mendotapy.load()

# apply season_start function
start_of_season = season_start(df)
```

要将此转换为访问器并像这样使用函数 `df.utils.seasons_start()`，我们需要采取以下步骤：

1.  将函数转换为类方法（类名无关紧要）

1.  使用 DataFrame 初始化类

1.  装饰函数以注册访问器

这里是使 `mendotapy` 中的这个功能工作的代码

```py
@pd.api.extensions.register_dataframe_accessor("utils")
class MendotapyAccessor:
    def __init__(self, df):
        self._df = df

    def season_start(self):
        """start of the season

        Returns
        -------
            list: start of the season.
                  e.g., the 2023-2024 winter season return 2023
        """
        season_list = []
        for index, row in self._df.iterrows():
            season = int(row["season"].split("-")[0])
            season_list.append(season)
        return season_list
```

使这一切工作的秘密成分是装饰器。你传递给它的名称将是访问器的名称。

```py
@pd.api.extensions.register_dataframe_accessor("utils")
```

访问器非常适合将相关的方法或属性分组在一起。然而，对于`mendotapy`，我采取了简单的方法，将所有方法都放入一个名为`utils`的单个访问器中。

* * *

## 绘制和分析数据

这是一个有趣的可以玩弄的数据集，也是我在解释气候变化和全球变暖时的首选数据集之一。它甚至被收录在 2018 年的数据可视化比赛中([r/dataisbeautiful DataViz battle](https://www.reddit.com/r/dataisbeautiful/comments/a2p5f0/battle_dataviz_battle_for_the_month_of_december/))。

尽管我没有参与战斗，但我尝试制作了自己的可视化。它是否“美丽”仍有待商榷。我的目标是制作一个紧凑且信息丰富的图形，尽可能传达尽可能多的相关信息。以下是我的成果。用于生成此图的代码位于本帖底部。

![总结图：左侧显示每年冰覆盖的天数。较暗的圆圈表示在该季节中湖泊解冻并再次冻结的年份。黑色线表示线性趋势。右上角显示解冻日期，右下角显示冰封日期（图片由作者提供）](img/937ec7a8cd78366bcd203d82a3f3371e.png)

总结图：左侧显示每年冰覆盖的天数。较暗的圆圈表示在该季节中湖泊解冻并再次冻结的年份。黑色线表示线性趋势。右上角显示解冻日期，右下角显示冰封日期（图片由作者提供）

你会注意到冰覆盖持续时间的明显下降趋势，这是由于冰封日期在季节末尾出现，而解冻日期在季节初出现。这一趋势主要是由于人为造成的变暖，它对冬季月份的影响更为显著。请参阅下面的博客文章，以获取对此的更详细解释。

> [**威斯康星州麦迪逊的气候变化**](https://medium.com/climate-conscious/climate-change-in-madison-wi-f9800d6461ab)

另一个与冬季气候相关的故事，请查看这篇讨论明尼苏达州降雪趋势的文章。

> [**记录性的降雪能否反驳全球变暖？**](https://medium.com/age-of-awareness/does-record-snowfall-disprove-global-warming-25fd90a78c71)

### 生成总结图的代码

下面的代码用于生成上面的总结图。我提供它，希望它能作为有用的参考，帮助您提高绘图技能并创建自己的见解可视化。

```py
from collections import defaultdict as defaultdict
from datetime import datetime

import pandas as pd
import numpy as np
from sklearn import linear_model as linear_model
import matplotlib as matplotlib
import matplotlib.pyplot as plt
from matplotlib.ticker import AutoMinorLocator

import mendotapy

#========================
# load the data
#========================
df = mendotapy.load()

#========================
# create figure and axes
#========================
fig = plt.figure(figsize=(12, 6))
gs = matplotlib.gridspec.GridSpec(nrows=2, ncols=2,  width_ratios=[1, 1])
ax0 = fig.add_subplot(gs[:, 0])
ax1 = fig.add_subplot(gs[0, 1])
ax2 = fig.add_subplot(gs[1, 1])

#========================
# duration plot
#========================
ax = ax0

x = df.utils.season_start() 
y = df['duration']

ax.scatter(x, y,
           marker='o',
           s=100,
           linewidth=3,
           color=(1, 1, 1, 1),
           edgecolor=[0.7, 0.7, 0.7],
           clip_on=False,
           zorder=2,
           )

# darker edgecolor if thawed during season
duplicates = df['season'].value_counts()[df['season'].value_counts() &gt; 1].index
filt = df['season'].isin(duplicates)
x_thaw = df[filt].utils.season_start() 
y_thaw = df.loc[filt, 'duration']

ax.scatter(x_thaw, y_thaw,
           marker='o',
           s=100,
           linewidth=3,
           color=(1, 1, 1, 1),
           edgecolor=[0.3, 0.3, 0.3],
           clip_on=False,
           zorder=2,
           )

# Hide the right and top spines
ax.spines['right'].set_visible(False)
ax.spines['left'].set_visible(False)
ax.spines['top'].set_visible(False)
ax.spines['bottom'].set_visible(False)

# set axis limits
ax.set_ylim([0, 170])
ax.set_xlim([1855, 2022])

# tick marks
ax.set_xticks(np.arange(1860, 2021, 40))
ax.set_yticks(np.arange(14, 180, 14))

# major/minor tick lines
ax.grid(axis='y', which='major', color=[0.8, 0.8, 0.8], linestyle='-')

# make labels
ax.tick_params(axis='x', labelsize=16)
ax.tick_params(axis='y', labelsize=16)

# Turn off the display of all ticks.
ax.tick_params(axis='both',
               which='major',  # Options for both major and minor ticks
               top='off',  # turn off top ticks
               left='off',  # turn off left ticks
               right='off',  # turn off right ticks
               bottom='off',  # turn off bottom ticks
               length=0,
               )

# annotations
title_str = """Duration of Ice Cover (Days)"""
ax.set_title(title_str, fontsize=18, fontweight='bold', ha='center')

x_new = []
y_new = []
for xi, yi in zip(x,y):
    if yi is not None:
        x_new.append(xi)
        y_new.append(yi)

# linear regression
regr_out = linear_model.LinearRegression()
regr_out.fit(np.array(x_new).reshape(-1,1), np.array(y_new).reshape(-1,1))

# plot trend line
ax.plot(x_new, regr_out.predict(np.array(x_new).reshape(-1,1)), color='k', linewidth=3)

# Annotate the plot with the equation of the trend line
trend_per_decade = f"trend: {(regr_out.coef_).item() * 10:.0f} days / decade"
plt.annotate(trend_per_decade, xy=(-0.9, 2.05), xycoords='axes fraction', fontsize=12, color='k')

#========================
# iceoff plot
#========================

ax = ax1

ax.plot(df.utils.season_start(),
        [result if result is None else result + 365 for result in df.utils.iceoff_doy_wrapped()], color=[0.5, 0.5, 0.5], linewidth=2)

# Range ov axes
ax.set_ylim([340, 492])
ax.set_xlim([1855, 2022])

yticks_start_end_step = (340+7, 500, 14)
xticks_start_end_step = (1860, 2021, 40)

# Turn off the display of all ticks.
ax.tick_params(which='both',  # Options for both major and minor ticks
               top='off',  # turn off top ticks
               left='off',  # turn off left ticks
               right='off',  # turn off right ticks
               bottom='off')  # turn off bottom ticks

# Remove x tick marks
plt.setp(ax.get_xticklabels(), rotation=0)

# Hide the right and top spines
ax.spines['right'].set_visible(False)
ax.spines['left'].set_visible(False)
ax.spines['top'].set_visible(False)
ax.spines['bottom'].set_visible(False)

# major/minor tick lines
ax.grid(axis='y', which='major', color=[0.8, 0.8, 0.8], linestyle='-')

# Turn off the display of all ticks.
ax.tick_params(axis='both',
               which='major',  # Options for both major and minor ticks
               top='off',  # turn off top ticks
               left='off',  # turn off left ticks
               right='off',  # turn off right ticks
               bottom='off',  # turn off bottom ticks
               length=0,
               )

# Only show ticks on the left and bottom spines
ax.yaxis.set_ticks_position('left')
ax.xaxis.set_ticks_position('bottom')

# Don't allow the axis to be on top of your data
ax.set_axisbelow(True)
ax.set_xticks(np.arange(*xticks_start_end_step))
ax.set_yticks(np.arange(*yticks_start_end_step))

ax.set_yticklabels([datetime.fromordinal(doy).strftime('%b-%d')
                    for doy in range(*yticks_start_end_step)])

# Labels
ax.tick_params(axis='x', labelsize=16)
ax.tick_params(axis='y', labelsize=16, labelleft=False, labelright=True)

ax.xaxis.set_ticklabels([])

# Annotations
title_str = """Ice-off date"""
ax.set_title(title_str, fontsize=18, fontweight='bold', ha='center')

#========================
# iceon plot
#========================
ax = ax2
ax.plot(df.utils.season_start(),
        df.utils.iceon_doy_wrapped(), color='k', linewidth=2)

# Range ov axes
ax.set_ylim([320, 440])
ax.set_xlim([1855, 2022])

yticks_start_end_step = (320+7, 440, 14)
xticks_start_end_step = (1860, 2021, 40)

# Turn off the display of all ticks.
ax.tick_params(which='both',  # Options for both major and minor ticks
               top='off',  # turn off top ticks
               left='off',  # turn off left ticks
               right='off',  # turn off right ticks
               bottom='off')  # turn off bottom ticks

# Remove x tick marks
plt.setp(ax.get_xticklabels(), rotation=0)

# Hide the right and top spines
ax.spines['right'].set_visible(False)
ax.spines['left'].set_visible(False)
ax.spines['top'].set_visible(False)
ax.spines['bottom'].set_visible(False)

# major/minor tick lines
ax.grid(axis='y', which='major', color=[0.8, 0.8, 0.8], linestyle='-')

# Turn off the display of all ticks.
ax.tick_params(axis='both',
               which='major',  # Options for both major and minor ticks
               top='off',      # turn off top ticks
               left='off',     # turn off left ticks
               right='off',    # turn off right ticks
               bottom='off',   # turn off bottom ticks
               length=0,
               )

# Only show ticks on the left and bottom spines
ax.yaxis.set_ticks_position('left')
ax.xaxis.set_ticks_position('bottom')

# Don't allow the axis to be on top of your data
ax.set_axisbelow(True)

ax.set_xticks(np.arange(*xticks_start_end_step))
ax.set_yticks(np.arange(*yticks_start_end_step))

ax.set_yticklabels([datetime.fromordinal(doy).strftime('%b-%d')
                    for doy in range(*yticks_start_end_step)])

# Labels
ax.tick_params(axis='x', labelsize=16)
ax.tick_params(axis='y', labelsize=16, labelleft=False, labelright=True)

# Annotations
title_str = """Ice-on date"""
ax.set_title(title_str, fontsize=18, fontweight='bold', ha='center')

# save figure
fig.savefig("./lake-mendota.png", bbox_inches='tight', dpi=300)
```

### 制作图表的挑战

制作此图最棘手的部分是显示日期作为刻度。我确信有更优雅的解决方案，但我的方法是将序数日期格式化：

```py
yticks_start_end_step = (340+7, 500, 14)
yticks = range(*yticks_start_end_step)
```

```py
list_of_dates = [datetime.fromordinal(doy).strftime('%b-%d') for doy in yticks]
```

```py
ax.set_yticklabels(list_of_dates)
```

```py
datetime(year, month, day).timetuple().tm_yday
```

`datetime.fromordinal()` 函数使用的是 [前推格里高利日序](https://en.wikipedia.org/wiki/Proleptic_Gregorian_calendar)，其中公元 1 年 1 月 1 日的日序为 1。然后我将这些格式化为日期。尽管我可能在闰年中有一天的时间误差，但鉴于这只是为了可视化目的，我认为这种方法应该是足够的。

* * *

## 结论

创建 `mendotapy` 包是一次有趣且富有教育意义的经历，让我更深入地理解了 `datetime` 包，并提高了我的绘图技能。这篇帖子只是触及了使用这个丰富数据集可以做的事情的表面。现在 `mendotapy` 使得检索和使用数据变得容易，我鼓励你深入研究，将其用作统计分析的玩具数据集，并分享你的见解。在 GitHub 上，欢迎贡献和反馈，我期待看到这些数据如何激发你的好奇心和创新精神。
