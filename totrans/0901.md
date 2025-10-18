# 在 Python 中专业可视化数据分布

> 原文：[`towardsdatascience.com/professionally-visualize-data-distributions-in-python-09481e1493b2`](https://towardsdatascience.com/professionally-visualize-data-distributions-in-python-09481e1493b2)

![由 NEOM 在 Unsplash 上的照片](img/3af9fb888630f0cb13f3dfb52acfe030.png)

由[NEOM](https://unsplash.com/@neom?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/the-sun-is-setting-over-the-mountains-in-the-desert-9hWJs7iblh8?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片。

探索性数据分析与数据可视化通常包括检查数据集的分布。这样做可以提供关于数据的重要见解，例如识别范围、异常值或异常分组、数据的中心趋势和数据中的偏斜。比较数据的子集可以揭示更多关于现有数据的信息。一个专业构建的数据集分布可视化将提供即时的见解。本指南详细介绍了几个快速使用 Python 创建这些干净、有意义的可视化选项。

### 覆盖的视觉化：

+   直方图

+   KDE（密度）图

+   欢乐图或脊图

+   箱线图

+   小提琴图

+   条形图和群集图

+   ECDF 图

### 数据和代码：

本文使用完全合成的天气数据生成，这些数据是根据我之前一篇文章中的概念生成的[链接](https://medium.com/towards-data-science/build-your-own-synthetic-data-15d91389a37b)。本文的数据和完整的 Jupyter 笔记本都可以在这个**[链接 GitHub 页面](https://github.com/kurtklingensmith/DataDistributions/tree/main)**找到。您可以自由下载并跟随，或者参考下面的代码块。

用于此的库、导入和设置如下：

```py
# Data Handling:
import pandas as pd
from pandas.api.types import CategoricalDtype

# Data Visualization Libraries:
import seaborn as sns
import matplotlib.pyplot as plt
import plotly.express as px
from joypy import joyplot

# Display Configuration:
%config InlineBackend.figure_format='retina'
```

## 数据：

首先，让我们加载并准备数据，这是一个简单的合成天气数据框，展示了 3 个城市在 4 个季节中的各种温度读数。

```py
# Load data:
df = pd.read_csv('weatherData.csv')

# Set season as a categorical data type:
season = CategoricalDtype(['Winter', 'Spring', 'Summer', 'Fall'])
df['Season'] = df['Season'].astype(season)
```

注意，代码将季节列设置为分类数据类型。这在文章的后面部分将很有用。数据的位置列是城市 A、B 或 C；季节列是四个季节；入口列是与四个季节中每一组条目相关联的 ID；温度列包含华氏温度：

![作者截图](img/14e981acd6b7fac0b42e42f2a1dbaf5a.png)

作者截图。

现在我们有了数据，让我们探索一些可视化。

* * *

## 1. 直方图

让我们从众所周知的直方图开始，它在 x 轴上按 bin 放置值，在 y 轴上，统计观察值落入这些 bin 的频率。使用 Seaborn Python 库创建一个很简单[1]：

```py
# Set plot size:
plt.figure(figsize=(10, 6))

# Generate histogram:
sns.histplot(df, x='Temp');
```

结果如下：

![作者截图](img/cbafba75a6c9e58507406f3fe14b492b.png)

作者截图。

这显示了温度的分布，但一些调整可以使它更好。让我们添加标签并将 "hue" 值设置为位置列：

```py
# Set plot size:
plt.figure(figsize=(10, 6))

# Generate plot:
sns.histplot(df, x='Temp', hue='Location', multiple='stack')

# Set labels:
plt.title('Distribution of All Observed Temperatures', fontsize=25, y=1.03)
plt.xlabel('Temperature (F)', fontsize=13)
plt.ylabel('Count', fontsize=13);
```

![作者截图](img/9a5ebdfd6c9a2c22a4ef5b708165e650.png)

作者截图。

只需进行一些小的修改，直方图就显著改进了。观察者可以快速从数据中得出一些推断，例如城市 C 似乎通常比城市 A 和 B 更温暖。

但通过一些更多的修改，可以获得更多的见解。以下代码是用于 Seaborn displot 的，它允许创建直方图并制作分面图 [2]：

```py
# Create Displot:
g = sns.displot(df, x='Temp', col='Season', hue='Location',
                multiple='stack', binwidth=5, height=6, col_wrap=2,
                facet_kws=dict(margin_titles=True))

# Set title:
g.fig.suptitle('Distributions of Temperature by Season',
               fontsize=25, x=0.47, y=1.03, ha='center')
g.set_axis_labels('Temperature (F)', 'Count')
```

![作者截图](img/d736709f4eed1cf57b05947a2527446b.png)

作者截图。

通过按季节制作分面图，同时将色调设置为位置，可以比较季节分布；注意每个温度数据的分布如何随范围、偏斜、中心趋势以及某些季节存在双峰分布而变化。

但通过调整前面代码中的分面，可解释性可以显著提高。以下代码将分面列数调整为 1，同时通过在 displot() 函数中定义方面来增加宽度：

```py
# Create Displot:
g = sns.displot(df, x='Temp', col='Season', hue='Location',
                multiple='stack', binwidth=5, height=3, aspect=6,
                col_wrap=1, facet_kws=dict(margin_titles=True))

# Set title:
g.fig.suptitle('Distributions of Temperature by Season',
               fontsize=35, x=0.47, y=1.03, ha='center')
g.set_axis_labels('Temperature (F)', 'Count', fontsize=17)
```

结果如下：

![作者截图](img/412d6ceb1e22ef931ed98acb58f04d66.png)

作者截图。

通过改变分面方向，新的图表更清楚地传达了季节性的温度变化。现在，我们可以看到城市 C 在所有四个季节中似乎是最热的。城市 A 似乎是最冷的，除了夏天，当温度分布似乎向城市 B 的右侧移动。我们还可以快速看到每个季节温度范围随时间的变化。

Plotly Express 可以生成与 Seaborn 相同的直方图分面网格，但与 Seaborn 不同，Plotly 允许在 Jupyter Notebooks 中进行交互。下面的代码生成一个示例，但将直方图叠加而不是堆叠：

```py
# Generate plot:
plot = px.histogram(df, x='Temp',
                    barmode='overlay', color='Location', facet_row='Season')

# Set titles:
plot.update_layout(title={'text': "Distributions of Temperature
                                  <br><sup>Sorted by Season and 
                                  Location</sup>",
                          'xanchor': 'left',
                          'yanchor': 'top',
                          'x': 0.1}, legend_title_text='Location',
                   xaxis_title='Recorded Temperature (F)')
plot.for_each_annotation(lambda x: x.update(text=x.text.split("=")[1]))
plot.update_yaxes(title='Count')

# Set colors:
plot.update_layout(plot_bgcolor='white')
plot.update_xaxes(showline=True, linecolor='gray')
plot.update_yaxes(showline=True, linecolor='gray')

plot.show()
```

这导致了以下输出：

![作者截图](img/232561821ab4378d6cc9bbca2333bd0a.png)

作者截图。

注意，这被设置为叠加而不是堆叠；Plotly 可以像 Seaborn 示例中那样堆叠，而 Seaborn 可以像 Plotly 示例中那样叠加。

## 2. KDE 图

核密度估计（KDE）图与直方图不同，因为它不是“使用离散的箱，KDE 图使用高斯核平滑观测值，产生连续密度估计” [3]。在 Seaborn 中生成它很简单：

```py
# Set plot size:
plt.figure(figsize=(10, 6))

# Generate KDE plot:
sns.kdeplot(data=df, x='Temp', hue='Location', fill=False)

# Set labels:
plt.title('KDE Plot of Temperatures', fontsize=25, y=1.03)
plt.xlabel('Temperature (F)', fontsize=13)
plt.ylabel('Density', fontsize=13);
```

结果如下：

![作者截图](img/53240ca6c7c35100bcd033993157a5ea.png)

作者截图。

与第一部分中的直方图类似，Seaborn 允许使用 displot() 函数制作 KDE 的分面图。下面的代码展示了如何，同时将函数中的 "fill=False" 更改为 "fill=True" 以显示填充的 KDE 图表看起来像什么：

```py
# Create Displot:
g = sns.displot(df, x="Temp", col="Season", hue='Location',
                kind='kde', height=3, aspect=7, col_wrap=1,
                fill=True, facet_kws=dict(margin_titles=True))

# Set title:
g.fig.suptitle('KDE Plots of Temperature by Season',
               fontsize=30, x=0.49, y=1.03, ha='center')
g.set_axis_labels('Temperature (F)', 'Density', fontsize=16);
```

结果如下：

![作者截图](img/9d9f088eae9a199b8a60f53140a69068.png)

作者截图。

虽然与第一部分中的直方图非常相似，但 KDE 看起来不那么繁忙。此外，请注意，displot()可以同时显示 KDE 图和直方图。只需将上述代码中的"kind='kde'"替换为"kde=True"即可查看结果。示例可以在链接的完整笔记本中找到**[GitHub 页面](https://github.com/kurtklingensmith/DataDistributions/tree/main)**。

## 3. 欢乐图或脊线图

欢乐图或脊线图与 KDE 面图非常相似，但通常以更简洁、更时尚的外观为代价，减少了数值注释和信息。它们有助于快速传达从脊线的形状和外观中可推断出的高级主题。本可视化将使用 JoyPy 库[4]。

要使用这个库，第一步将是重新结构化数据：

```py
# Structure the data:
dfJoy = df.pivot(index=['Entry', 'Season'], columns='Location', values='Temp')

dfJoy.head()
```

数据现在看起来如下：

![作者截图](img/4120046115a1c26d94338038f910219a.png)

作者截图。

以下代码构建了欢乐图：

```py
# Create JoyPlot / RidgePlot:
fig, axes = joyplot(data=dfJoy,
                    by='Season',
                    column=['City A', 'City B', 'City C'],
                    color=['#43bf60', '#2b7acf', '#f59f0a'],
                    alpha=.67,
                    legend=True,
                    overlap=2,
                    linewidth=.5,
                    figsize=(12, 6))

# Set Labels
plt.title('Distribution of Temperatures by Season and Location',
          fontsize=26, y=1.01)
plt.xlabel('Temperature (F)', fontsize=13)
```

这导致了以下图表：

![作者截图](img/7eb22d69c0edd7ab20e85b096435f029.png)

作者截图。

注意，这与 KDE 面图非常相似。这里的主要优势是在可视化输出时采用了更简洁、更简约的方法。欢乐图在 y 轴（季节重叠在代码中可定义）上也有一些重叠，这有助于强调季节间分布的差异和变化。

例如，很明显，城市 C 全年都较暖和，而城市 A 的年度温度变化比城市 B 或 C 都要大得多。事实上，城市 A 的变化如此之大，以至于它看起来有最冷的冬天，但它的夏天比城市 B 温暖。

当查看 y 轴上大量类别时，欢乐图特别有用且视觉效果好。

## 4. 箱线图

箱线图是可视化分布的绝佳工具；箱线图的一个好处是它提供了关于数据的某些统计信息。箱线图可以可视化数据中的最小值、最大值、异常值、中位数、四分位数、四分位距以及数据中的偏度。而且，就像之前的例子一样，箱线图可视化可以允许比较数据中各个子集的分布。

下面是使用 Plotly Express 构建示例的代码：

```py
# Generate plot:
plot = px.box(df, x='Season', color='Location', y='Temp', 
              color_discrete_sequence=px.colors.cyclical.IceFire)

# Update layout and titles:
plot.update_layout(title={'text': "Seasonal Temperature Distributions
                                  <br><sup>By Season for Cities A, B, 
                                  and C</sup>",
                          'xanchor': 'left',
                          'yanchor': 'top',
                          'x': 0.1}, legend_title_text='Location:',
                   xaxis_title='',
                   yaxis_title='Temperature (F)')

# Update style:
plot.update_layout(plot_bgcolor = 'white')
plot.update_xaxes(showline=True, linecolor='gray')
plot.update_yaxes(showline=True, linecolor='gray')

plot.show()
```

这导致了以下输出：

![作者截图](img/af9a4020adf7f00b5cfab389e3a59708.png)

作者截图。

注意，与之前的例子一样，关于最暖和的城市（城市 C）、城市 A 的强烈年度变化以及城市 A 在夏天比城市 B 有更多炎热天气的方式的见解都很容易获得。但箱线图还显示了异常值（用点表示）以及通过 Plotly 的交互性轻松揭示的一些统计信息，如下所示，通过内置的悬停文本功能[5]：

![作者截图](img/d4df2791915e88dd920785c23fcfe4f0.png)

作者截图。

箱线图可能不会被那些不像数据科学家那样技术倾向的客户轻易理解；选择箱线图而不用其他示例，很大程度上取决于分析的目标受众和数据科学家想要传达的信息。

## 5. 小提琴图

小提琴图与箱线图类似，但其形状源于“底层分布的核密度估计” [5]。这导致图表中的对象有时看起来像小提琴。与小提琴图一样，箱线图显示了数据的范围和一些统计信息。

下面这段代码比较了四个季节中不同城市的小提琴图：

```py
# Set plot size:
plt.figure(figsize=(14, 12))

# Generate violin plot:
sns.violinplot(data=df, x='Temp', y='Season', hue='Location',
               inner='quartile', palette='Set2')

# Set labels:
plt.title('Violin Plot of Observed Temperatures', fontsize=25, y=1.01)
plt.xlabel('Temperature (F)', fontsize=13)
plt.ylabel('');
```

这会返回以下图表：

![作者截图](img/24a05b5b74322e10870b005179f55a9b.png)

作者截图。

与箱线图相比，一个关键的区别是没有明确地识别异常值，但小提琴图的形状更容易传达每个子集的数据的集中和偏斜。小提琴图中间的虚线代表四分位数和中位数。

## 6. 条形图和群组图

条形图与散点图非常相似，但由于条形图添加了抖动，点在包含分类变量的轴上不会完全重叠。对于我们的数据集，条形图将有一个分类的 y 列（季节），而温度将沿 x 轴。以下 Seaborn 代码生成一个条形图：

```py
# Set plot size:
plt.figure(figsize=(14, 8))

# Generate strip plot:
sns.stripplot(data=df, x='Temp', y='Season', hue='Location', jitter=True, 
              palette="magma", alpha=.75)

# Set labels:
plt.title('Strip Plot of Observed Temperatures', fontsize=25, y=1.01)
plt.xlabel('Temperature (F)', fontsize=13)
plt.ylabel('');
```

结果如下：

![作者截图](img/86686c1d51cbac4761bad0e22928f1a4.png)

作者截图。

与箱线和提琴图不同，条形图不包含四分位数或中位数的统计标记，但它确实给出了数据范围、分布以及 y 轴上分类变量的变化和趋势的感觉。

让我们对代码做一些小的修改，特别是添加 "dodge=True" 并减少一些 alpha 值，看看会发生什么：

```py
# Set plot size:
plt.figure(figsize=(14, 12))

# Generate strip plot:
sns.stripplot(data=df, x='Temp', y='Season', hue='Location', jitter=True, 
              palette="magma", dodge=True, alpha=.5)

# Set labels:
plt.title('Strip Plot of Observed Temperatures', fontsize=25, y=1.01)
plt.xlabel('Temperature (F)', fontsize=13)
plt.ylabel('');
```

这会返回以下结果：

![作者截图](img/594944323a62f8f8b1cb0bcccd92e803.png)

作者截图。

避让功能将三个位置分开，而较低的 alpha 值改变了点的透明度，使观众可以根据点的深浅来解释数据密度。这也更容易看出城市 A 通常比城市 B 的温度低，直到夏天两个城市似乎交换了位置。条形图的缺点是，从这种可视化中解释偏斜和中心趋势可能有点困难。

群组图与条形图密切相关，但群组图不是通过添加抖动和重叠一些数据点，而是简单地堆叠它们而不重叠。以下代码生成一个群组图：

```py
# Set plot size:
plt.figure(figsize=(14, 8))

# Generate swarm plot:
sns.swarmplot(data=df, x='Temp', y='Season', hue='Location', 
              palette='magma')

# Set labels:
plt.title('Swarm Plot of Observed Temperatures', fontsize=25, y=1.01)
plt.xlabel('Temperature (F)', fontsize=13)
plt.ylabel('');
```

图表看起来是这样的：

![作者截图](img/d84d7076445bc0c3f862404c35c3ff1d.png)

作者截图。

在群组图中，分布形状比条形图更容易解释。并且，类似于上面的条形图，将 "dodge=True" 添加到 sns.swarmplot() 函数中会将位置分开。这个例子可以在完整的代码书中找到，**[链接 GitHub 页面](https://github.com/kurtklingensmith/DataDistributions/tree/main)**。

## 7. ECDF 图

ECDF 代表经验累积分布函数，它“表示数据集中每个唯一值以下观察值的比例或计数” [7]。ECDF 最容易通过生成图表并逐步解释来理解。

以下代码使用 Seaborn displot() 函数创建 ECDF，并将类型设置为 'ecdf'：

```py
# Generate plot:
sns.displot(df, x='Temp', hue='Location', kind='ecdf', height=6)

# Set labels:
plt.title('ECDF Plot of Temperatures', fontsize=25, y=1.03)
plt.xlabel('Temperature (F)', fontsize=13)
plt.ylabel('');
```

这将返回以下图表：

![作者截图](img/0f9989c9e0fc632387f9d2b43c556434.png)

作者截图。

这是什么意思？让我们看看 40 度（华氏）的温度，并向上移动直到触及城市 B 的橙色线。在这个点上，沿着线向左到 y 轴，可以了解到大约 25% 的城市 B 温度记录在 40 度（华氏）或以下。

再次跟随 40 度（华氏）向上到蓝色线，然后转到 y 轴，可以看到大约 50% 的城市 A 温度记录在 40 度（华氏）或以下。同时，城市 C 只有大约 1% 的温度在 40 度（华氏）。

有一些视觉线索可以揭示关于数据分布的信息；对于城市 C，蓝色和橙色线始终位于绿色线左侧，这再次确认城市 C 通常比其他两个城市更暖。城市 A 和 B 的线有一个交叉点，表明城市 A 有时更容易出现高温观测。

ECDF 在 y 轴从 0 到 1.0 移动的陡峭程度或斜率可以揭示关于数据范围和密度的信息——一个更陡的斜率，如城市 C，显示范围更紧（大约 40 到 105），而城市 A 则有一个较平缓的斜率和范围从 -18 到大约 95。

然而，与一些之前的例子（如 Joy 图）不同，ECDF 可能对普通观察者来说不太容易解释，并且通常更具有技术性。

ECDF 可以通过以下方式在 Seaborn 的 displot() 函数中制作成小面图：

```py
# Create Displot:
g = sns.displot(df, x='Temp', col='Season', hue='Location',
                kind='ecdf', height=6, col_wrap=2,
                facet_kws=dict(margin_titles=True))

# Set labels:
g.fig.suptitle('Distributions of Temperature by Season',
               fontsize=25, x=0.47, y=1.03, ha='center')
g.set_axis_labels('Temperature (F)', 'Count');
```

结果如下：

![作者截图](img/41a7d5e192d4cf6b19d7f6c49341b7d8.png)

作者截图。

注意斜度如何随季节变化，在夏季，蓝色和橙色线交换位置。

* * *

## 结论

在 Python 中绘制数据分布的方法有很多。选择并构建一个清晰的可视化可以快速得出关于给定数据集中发生情况的推断。所选择的可视化的选择和深度取决于分析的目标受众以及数据科学家在评估给定数据集后必须传达的信息。通常需要多个视角，并且此类可视化通常会生成子问题，这些问题将提供信息和指导后续的数据分析和可视化。

感谢您的阅读，您可以根据自己的学习和分析需要，自由使用[这里](https://github.com/kurtklingensmith/DataDistributions/tree/main)提供的代码和数据！

* * *

### 参考文献:

[1] Seaborn, [seaborn.histplot](https://seaborn.pydata.org/generated/seaborn.histplot.html) (2024).

[2] Seaborn, [seaborn.displot](https://seaborn.pydata.org/generated/seaborn.displot.html) (2024).

[3] Seaborn, [Visualizing distributions of data](https://seaborn.pydata.org/tutorial/distributions.html#tutorial-kde) (2024).

[4] Leotac, [joypy](https://github.com/leotac/joypy) (2021).

[5] Plotly, [Hover text and formatting in Python](https://plotly.com/python/hover-text-and-formatting/) (2024).

[6] Seaborn, [seaborn.violinplot](https://seaborn.pydata.org/generated/seaborn.violinplot.html) (2024).

[7] Seaborn, [seaborn.ecdfplot](https://seaborn.pydata.org/generated/seaborn.ecdfplot.html) (2024).
