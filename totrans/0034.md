# 5 Steps to Build Beautiful Stacked Area Charts with Python

> 原文：[`towardsdatascience.com/5-steps-to-build-beautiful-stacked-area-charts-with-python-601041964328`](https://towardsdatascience.com/5-steps-to-build-beautiful-stacked-area-charts-with-python-601041964328)

* * *

![美国按来源的电力生产 - 作者图片](img/50fc4e437238a8cffdaca0b93fe427c6.png)

美国按来源的电力生产 – 作者图片

* * *

## 动机

当支持这个故事的图表既**清晰**、**一目了然**又对观众**视觉上令人愉悦**时，用数据讲述一个引人入胜的故事会变得容易得多。

在许多情况下，内容和形式同样重要。内容优秀但展示不佳的数据不会吸引应有的注意，而展示方式花哨但内容糟糕的数据则容易被质疑。

我希望这能引起许多数据分析师或那些一生中至少有一次在观众面前展示图表的人的共鸣。

Matplotlib 提供了现成的函数来快速轻松地绘制数据，但微调步骤需要更多努力。我花了很多时间研究最佳实践，用 Matplotlib 构建引人入胜的图表，这样你就不必了。

在本文中，我专注于**堆叠面积图**，并解释了我是如何将在这里和那里找到的知识点拼凑起来，从以下内容开始的…

![图片](img/890904a12fc9a18d655164942f28af68.png)

…到那：

![图片](img/50fc4e437238a8cffdaca0b93fe427c6.png)

*除非另有说明，所有图片均为作者提供。*

* * *

## 0 数据

为了说明方法，我使用了一个包含美国发电细节的公共数据集，可以在这里找到 – [`ourworldindata.org/electricity-mix`](https://ourworldindata.org/electricity-mix)。

除了是一个很好的堆叠面积图示例数据集外，我还发现它非常有洞察力。

*来源：Ember – 年度电力数据（2023）；Ember – 欧洲电力审查（2022）；能源研究所 – 世界能源统计审查（2023）许可 URL：[`creativecommons.org/licenses/by/4.0/`](https://creativecommons.org/licenses/by/4.0/) 许可类型：CC BY-4.0*

在导入读取数据和构建图表所需的必要包之后，需要进行一些简单的数据转换步骤，以获得所需格式：

1.  读取数据

1.  仅筛选美国数据

1.  重命名列以方便处理

1.  将“年份”列转换为正确的日期时间格式

1.  将“年份”列设置为索引

```py
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib.ticker import MaxNLocator, MultipleLocator
from matplotlib.dates import YearLocator, DateFormatter

# Read the data
df = pd.read_csv('electricity-prod-source-stacked.csv', sep=',')

# Keep only the data related to the US
df = df[df['Entity'] == 'United States']

# Rename the columns
df.rename(columns={'Other renewables excluding bioenergy - TWh (adapted for visualization of chart electricity-prod-source-stacked)': 'Other renewables',
                   'Electricity from bioenergy - TWh (adapted for visualization of chart electricity-prod-source-stacked)': 'Bioenergy',
                   'Electricity from solar - TWh (adapted for visualization of chart electricity-prod-source-stacked)': 'Solar',
                   'Electricity from wind - TWh (adapted for visualization of chart electricity-prod-source-stacked)': 'Wind',
                   'Electricity from hydro - TWh (adapted for visualization of chart electricity-prod-source-stacked)': 'Hydropower',
                   'Electricity from nuclear - TWh (adapted for visualization of chart electricity-prod-source-stacked)': 'Nuclear',
                   'Electricity from oil - TWh (adapted for visualization of chart electricity-prod-source-stacked)': 'Oil',
                   'Electricity from gas - TWh (adapted for visualization of chart electricity-prod-source-stacked)': 'Gas',
                   'Electricity from coal - TWh (adapted for visualization of chart electricity-prod-source-stacked)': 'Coal'
                  }, inplace=True)

# Convert 'Year' to datetime format
df['Year'] = pd.to_datetime(df['Year'], format='%Y')

# Adequate format : 'Year' as index and only the relevant columns
df = df.set_index('Year')[['Coal', 'Gas', 'Oil', 'Nuclear', 'Hydropower', 'Wind', 'Solar', 'Bioenergy', 'Other renewables']]
```

完成这些后，本文中用于构建堆叠面积图不同版本的整个数据集如下：

![本文使用的数据集提取 - 作者图片](img/2efacdd277986a81ed277d99b270073b.png)

本文使用的数据集提取 – 作者图片

* * *

## 1 基本绘图

两条代码就足以构建图表的第一个版本。然而，在这个状态下，很难从中获得任何见解。

```py
# Create the figure and axes objects, specify the size and the dots per inches 
fig, ax = plt.subplots(figsize=(13.33,7.5), dpi = 96)

# Plot the stacked area plot
ax.stackplot(df.index, df.T, labels=df.columns, alpha=0.7)
```

![Matplotlib 中最基本的面积图 - 图片由作者提供](img/890904a12fc9a18d655164942f28af68.png)

Matplotlib 最基本的面积图 – 图片由作者提供

* * *

## 2 基本要素

让我们向我们的图表添加一些关键内容，使其对观众更易于阅读。

+   **网格**为了提高其可读性，图表的网格是必不可少的。它们的透明度设置为 0.2，这样它们就不会过多地干扰数据点。

+   **X 轴和 Y 轴重新格式化**除了轴的标签和刻度参数之外，微调 Matplotlib 的定位器和格式化对象是创建每个轴中精确显示图象的绝佳方式。

+   **图例**由于我们展示了多个区域，添加图例以确定每个区域是哪个非常重要。

```py
# Create the grid 
ax.grid(which="major", axis='x', linestyle='--', color='#5b5b5b', alpha=0.2, zorder=1)
ax.grid(which="major", axis='y', linestyle='--', color='#5b5b5b', alpha=0.2, zorder=1)

# Reformat x-axis label and tick labels
ax.set_xlabel('', fontsize=12, labelpad=10) # No need for an axis label
ax.xaxis.set_label_position("bottom")
ax.xaxis.set_major_locator(YearLocator(base=5))
ax.xaxis.set_major_formatter(DateFormatter("%Y"))
ax.xaxis.set_tick_params(pad=2, labelbottom=True, bottom=True, labelsize=12, labelrotation=0)

# Reformat y-axis
ax.set_ylabel('Electricity Production in TWh', fontsize=12, labelpad=10)
ax.yaxis.set_label_position("left")
ax.yaxis.set_major_formatter(lambda s, i : f'{s*1:,.0f}')
ax.yaxis.set_major_locator(MaxNLocator(integer=True))
ax.yaxis.set_tick_params(pad=2, labeltop=False, labelbottom=True, bottom=False, labelsize=12)

# Add legend
plt.legend(loc='best')
```

![添加一些基本功能到我们的图表 – 图片由作者提供](img/a147cd84a89a8783343ca44d417ebfc3.png)

添加一些基本功能到我们的图表 – 图片由作者提供

不容否认，这个图表不是最漂亮的，也不是最有用的，因为关键信息缺失，但你已经可以看出，尽管美国减少了煤炭的依赖，但他们仍然用化石燃料生产了大部分的电力。

* * *

## 3 颜色选择

为了使堆叠面积图尽可能相关，使用满足以下两个条件的颜色调色板非常重要：

1.  它必须对当前主题有意义。

1.  每个彩色区域应该与下一个区域足够不同，以便读者可以清楚地看到它们之间的分隔。

我通常使用像 [coolors.co](https://coolors.co/palettes/trending) 这样的工具，这使得获取任何颜色的十六进制代码变得容易：

![`coolors.co/palettes/trending`](img/d19d4f0919a6f6643f10572c0d37a7be.png)

[`coolors.co/palettes/trending`](https://coolors.co/palettes/trending)

```py
# Define colors in a list
colors = ['#9c575f', '#8763a3', '#c87081', '#51a09c', '#5186c4', '#32527a', '#e58879', '#c5a279', '#637b4c']

# Plot the stacked area plot
ax.stackplot(df.index, df.T, labels=df.columns, colors=colors, alpha=0.9)
```

![添加相关颜色到我们的图表 - 图片由作者提供](img/a2197711b30a814a18abeda9f9b88e17.png)

添加相关颜色到我们的图表 – 图片由作者提供

* * *

## 4 专业外观

在我们的图表中添加一些更多功能将使其看起来更加专业。它们将位于任何图表之上，并且与我们在本文中使用的数据无关。感谢下面的代码片段，这些调整将需要很少或不需要努力即可实现。作者建议：保存它并随意重用。读者可以调整它们以创建自己的视觉身份。

+   **边框**边框构成了围绕图表的可见框。除了左侧的边框被设置为稍微厚一点外，其他边框都被移除了。

+   **标题上方的红色线条和矩形**在标题上方添加红色线条和矩形，以优雅地将图表与其上面的文本隔开。

+   **标题和副标题**没有标题来介绍，图表又是什么？副标题可以用来进一步解释内容，甚至提出一个初步结论。

+   **来源**A 必备，在所有已生产的图表中。

+   **边距调整**围绕图表区域的边距被调整以确保所有可用空间都被使用。

+   **白色背景** 设置白色背景（默认为透明）在通过电子邮件、Teams 或其他工具发送图表时将非常有用，因为透明背景可能会出现问题。

```py
# Remove the spines
ax.spines[['top','right','bottom']].set_visible(False)

# Make the left spine thicker
ax.spines['left'].set_linewidth(1.1)

# Add in red line and rectangle on top
ax.plot([0.05, .90], [.98, .98], transform=fig.transFigure, clip_on=False, color='#E3120B', linewidth=.6)
ax.add_patch(plt.Rectangle((0.05,.98), 0.04, -0.02, facecolor='#E3120B', transform=fig.transFigure, clip_on=False, linewidth = 0))

# Add in title and subtitle
ax.text(x=0.05, y=.93, s="Electricity Production by Source in the United States", transform=fig.transFigure, ha='left', fontsize=14, weight='bold', alpha=.8)
ax.text(x=0.05, y=.90, s="Evolution of the electricity production by source in the US from 1985 to 2022", transform=fig.transFigure, ha='left', fontsize=12, alpha=.8)

# Set source text
ax.text(x=0.1, y=0.12, s="Source: Ember - Yearly Electricity Data (2023); Ember - European Electricity Review (2022); Energy Institute - Statistical Review of World Energy (2023)", transform=fig.transFigure, ha='left', fontsize=10, alpha=.7)

# Adjust the margins around the plot area
plt.subplots_adjust(left=None, bottom=0.2, right=None, top=0.85, wspace=None, hspace=None)

# Set a white background
fig.patch.set_facecolor('white')
```

![我们的视觉识别应用于图表使其更整洁 - 图片由作者提供](img/85d7b03a357a5885f956920076731354.png)

我们将视觉识别应用于图表，使其更整洁 - 图片由作者提供

* * *

## 5 最后的润色

要达到文章开头介绍的最后结果，唯一剩下要做的就是重塑图例，目前它非常碍事。

将此代码片段放在 y 轴重新格式化之后即可。

```py
# Position the legend above the graph and spread horizontally
legend = ax.legend(loc='upper center', bbox_to_anchor=(0.5, +1.10), ncol=len(df.columns), frameon=False, columnspacing=0.75)
legend.get_lines()[::-1]
```

![最终产品：堆叠面积图易于阅读 - 图片由作者提供](img/50fc4e437238a8cffdaca0b93fe427c6.png)

最终产品：堆叠面积图易于阅读 – 图片由作者提供

* * *

## 6 最终思考

这篇文章的目的是分享在这里和那里收集到的知识，以构建一个更具吸引力的堆叠面积图。我尽量让它尽可能实用，使用可重用的代码片段。

我相信还有其他需要调整的地方，我没有想到。如果您有任何改进意见，请随时评论，让这篇文章对所有人更有用！

这篇文章仅关注**堆叠****面积图**，敬请期待更多内容！

*感谢您阅读完这篇文章的结尾。**关注我获取更多！**如果您有任何问题或意见，请在此下方留言，或通过[LinkedIn](https://www.linkedin.com/in/guillaume-weingertner-a4a27972/) / [X](https://twitter.com/GuillaumeWein)联系我！*

> [**每当 Guillaume Weingertner 发布内容时，都会收到电子邮件**](https://guillaume-weingertner.medium.com/subscribe?source=post_page-----655ac5477310--------------------------------)
