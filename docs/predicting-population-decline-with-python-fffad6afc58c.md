# 使用 Python 预测人口减少

> 原文：[`towardsdatascience.com/predicting-population-decline-with-python-fffad6afc58c`](https://towardsdatascience.com/predicting-population-decline-with-python-fffad6afc58c)

### 快速成功数据科学

![Dall-E2 绘制的地球解体图](img/339ed856acbe71dff1fc3002687b2a55.png)

Dall-E2 绘制的地球解体图

在电影 _[复仇者联盟 3：无限战争](https://en.wikipedia.org/wiki/Avengers:_Infinity_War)_ 中，超级反派灭霸响指，使*无限手套*随机解体宇宙中一半的生命。他这样做是为了让另一半繁荣，但他只做对了“一半”。如果他想要“解决问题”，他应该再次响指以确保新的、较小的人口不会随着时间的推移而恢复。

问题是。灭霸将人类人口从大约 *80 亿* 减少到 *40 亿*，大约是 1974 年的水平。但从 40 亿增长到 2023 年的 80 亿只用了 *49 年*。这在宇宙时间尺度上本身就是一个响指。

![自公元前 10,000 年以来每年的世界人口（维基百科 (CC BY-SA 4.0 Deed)）](img/542c9808e896602a5e3a395aec3addd9.png)

自公元前 10,000 年以来每年的世界人口（[维基百科](https://en.wikipedia.org/wiki/World_population) (CC BY-SA 4.0 Deed)）

漫威电影《复仇者联盟 3：无限战争》中，灭霸需要第二次响指才能永久地将 _[总生育率](https://en.wikipedia.org/wiki/Total_fertility_rate) (TFR)_ 设定为*生育替代率* (*FRR*)。

一个人口的 TFR 是指一个女性在其一生中平均生育的孩子数量。FRR 是每个女性平均需要生育的孩子数量，以替换当前一代并维持稳定的人口。

FRR 约为 [2.1](https://en.wikipedia.org/wiki/Sub-replacement_fertility)。这比 2.0 略大，以考虑男性和女性儿童数量之间的轻微不对称性，以及由于战争、饥荒和瘟疫导致的加速死亡。你可以在[这里](https://www.pop.org/episode-2-2-1-kids-a-stable-population/)看到一个关于这个话题的有趣视频。

事实上，FRR 会因人口和时间而异，从每个女性低至 2.06 个孩子到超过 3 个。具有高婴儿死亡率和男女性比例高的国家需要更高的 FRR 来保持平衡。

在这个 *Quick Success Data Science* 项目中，我们首先将研究人类从“响指”中恢复的速度有多快，然后看看生育率是如何影响中国和日本等一些主要国家的人口。

在旅途中，我们将涵盖一些重要的编码主题，例如：

+   如何在 Python 字典中循环遍历项目。

+   如何从字典创建 pandas DataFrame。

+   如何使用 Matplotlib 绘制条形图和堆叠图。

+   如何从 DataFrame 中绘制 Matplotlib 表格。

+   如何将多个图表组合成蒙太奇。

我们将用来预测人口的技术并不复杂，但这并不意味着它没有用。信封背面建模是一种快速确定极限和边界、测试假设以及为高级规划生成大致值的好方法。它对于早期识别看似重要但最终是资源和时间浪费的问题和任务特别有帮助。

* * *

## **“瞬间”后重新人口化地球**

我们将首先估算地球人类人口在“瞬间”之后恢复所需的时间。我们假设植物和其他动物生命将与人类生活同步，因此不会有食物短缺来复杂化问题。

### 人口增长方程

总生育率（TFR）和长期人口增长率 g 密切相关。对于处于稳态的人口结构，增长率由以下[方程](https://en.wikipedia.org/wiki/Total_fertility_rate)给出：

![](img/5123bfa35199ad9f10d939d748a84c2e.png)

*Xm*变量是生育妇女的平均年龄。这对应于一个*代际*，定义为父母出生与子女出生之间的平均时间。

一旦知道了增长率，就可以将其代入下一个方程来预测未来的人口：

![](img/5ffdd0059813d871b86bce0d45c2fb0f.png)

*years*变量代表人口增长了多少年。

总是运行一个“理智检查”来确保方程按预期工作是个好习惯。在下一节中，我们将使用这个方程来预测 1974 年至 2023 年之间的最后一次翻倍期。

不仅我们知道（在合理范围内）过去 50 年的年度世界人口，我们还对年度 TFR 和平均生育年龄有估计。我们可以使用这些数字来判断增长方程的效果。如果在*回溯*中表现良好，我们可以期待它在*预测*中也能做到同样的事情。

### 数据集

TFR 和生育年龄的数据可以在*[我们的世界数据](https://ourworldindata.org/fertility-rate)*网站和[[维基百科](https://en.wikipedia.org/wiki/World_population)](https://en.wikipedia.org/wiki/List_of_countries_by_mean_age_at_childbearing)上找到，分别。为了比较，可以在*[macrotrends](https://www.macrotrends.net/countries/WLD/world/fertility-rate)*和*[database.earth](https://database.earth/population/mean-age-childbearing)*网站上查看替代数据。历史人口估计数据可以在维基百科上找到。*我们的世界数据*和*维基百科*数据集在[CC BY 4.0 DEED 赋权 4.0 国际](https://creativecommons.org/licenses/by/4.0/?wpmobileexternal=true&wpappninja_v=4dj92dhd6)许可下提供。

### 测试方程

在我们的增长方程中，一个假设是 TFR 和平均生育年龄（*Xm*）在时间上保持*相同*。实际上，这些将会有些变化，如[[这里](https://database.earth/population/mean-age-childbearing)](https://ourworldindata.org/fertility-rate)所示，对于 TFR，以及这里所示的平均生育年龄。

为了解决这个问题，我使用人口来*加权*1974 年至 2023 年之间的选定日期的 TFR 和 *Xm* 值。以下是对 TFR 的结果。

![人口加权 TFR 值（作者根据维基百科（CC BY-SA 4.0 许可协议）提供）](img/a5adcda6c0d79a59026e4d8f77fa93ef.png)

人口加权 TFR 值（作者根据[维基百科](https://en.wikipedia.org/wiki/World_population)（CC BY-SA 4.0 许可协议）提供）

得到的人口加权 TFR 为 3.019。对 *Xm* 的类似过程产生了平均生育年龄为 27.83。这些数字被插入到下面的方程中：

```py
import math

TFR = 3.019  # Population-weigthed average
MEAN_CHILDBEARING_AGE = 27.83 # Population-weigthed average
POPULATION_2023 = 8_000_000_000
POPULATION_1974 = 4_000_000_000
NUMBER_OF_YEARS = 49  # 1974-2023

population = POPULATION_1974

growth_rate = math.log(TFR / 2) / MEAN_CHILDBEARING_AGE
population *= (1 + growth_rate) ** NUMBER_OF_YEARS

print(f"Years: {NUMBER_OF_YEARS}")
print(f"Growth rate: {growth_rate:,.4f}")
print(f"Population: {population:,.0f}")
```

```py
Years: 49
Growth rate: 0.0148
Population: 8,215,290,834
```

结果与实际答案相差 3%以内。这对于我们试图做的粗略估计来说是可接受的。

> 这里有一点需要注意，如果我们使用了 1974 年的数据（TFR=4.26 和 *Xm*=28.4），我们就会预测到 2023 年的人口将达到 145 亿！展望未来，我们将没有回顾过去的奢侈。因此，我们需要将*边界*——例如使用接近 2.0 的 TFR 值——纳入分析。

### 使用欧拉数验证方程

我们还可以通过使用欧拉数（*e*）的替代方程来测试之前的[方程](https://socratic.org/questions/how-do-you-calculate-population-growth)，该方程使用计算出的增长率：

![图片](img/9610e8638df2736e1925b7316282a345.png)

其中 *r* 代表增长率，而 *t* 是以小时或年为单位的时间。

下面是代码：

```py
import math

GROWTH_RATE = 0.014796
POPULATION_2023 = 8_000_000_000
POPULATION_1974 = 4_000_000_000
NUMBER_OF_YEARS = 49  # 1974-2023

population = POPULATION_1974

pred_popl_2023 = (POPULATION_1974 * 
                  math.exp(GROWTH_RATE * NUMBER_OF_YEARS))

print(f"Years: {NUMBER_OF_YEARS}")
print(f"Growth rate: {GROWTH_RATE:,.4f}")
print(f"Population: {pred_popl_2023:,.0f}")
```

```py
Years: 49
Growth rate: 0.0148
Population: 8,258,957,436
```

再次，我们接近 8 亿的目标值。现在我们已经使用回溯法检查了方程，我们可以进行预测。

> **警告：**Python 的`math`模块使用`log()`表示*自然对数*，而`log10()`表示*以 10 为底的对数*。如果你习惯于“ln”代表自然对数，这可能会让你感到困惑。

### 预测快照后的人口

*无限战争*电影最近（2018 年）上映，因此我们将使用（接近）当前的 TFR 和 *Xm* 值。根据之前引用的*我们的世界数据*和维基百科网站，2021 年全球 TFR 为 2.3，2021 年的平均生育年龄约为 27 至 29 岁。

下面是代码：

```py
import math

TFR = 2.3
INCREMENT_YEARS = 10 
MEAN_CHILDBEARING_AGE = 28
PRE_SNAP_POPULATION = 8_000_000_000
POST_SNAP_POPULATION = 4_000_000_000

population = POST_SNAP_POPULATION
years_from_snap = 10

growth_rate = math.log(TFR / 2) / MEAN_CHILDBEARING_AGE

# Calculate population in n-year increments after snap:
while population < PRE_SNAP_POPULATION:
    population *= (1 + growth_rate) ** INCREMENT_YEARS
    print(f"Years from snap: {years_from_snap}t 
    Population: {population:,.0f}")
    years_from_snap += INCREMENT_YEARS
```

下面是输出结果：

```py
Years from snap: 10  Population: 4,204,204,846
Years from snap: 20  Population: 4,418,834,597
Years from snap: 30  Population: 4,644,421,456
Years from snap: 40  Population: 4,881,524,798
Years from snap: 50  Population: 5,130,732,553
Years from snap: 60  Population: 5,392,662,666
Years from snap: 70  Population: 5,667,964,628
Years from snap: 80  Population: 5,957,321,089
Years from snap: 90  Population: 6,261,449,548
Years from snap: 100  Population: 6,581,104,134
Years from snap: 110  Population: 6,917,077,473
Years from snap: 120  Population: 7,270,202,658
Years from snap: 130  Population: 7,641,355,311
Years from snap: 140  Population: 8,031,455,757
```

哇。地球有可能在约 140 年内恢复其人口，也就是两代人。我怀疑这不是灭霸的初衷。

但如果灭霸指示无限手套在人口减半后*降低*TFR，会发生什么？以下是使用 TFR 为 2.0001 和 *Xm* 为 33 的输出结果：

```py
Years from snap: 457,490  Population: 8,000,013,060
```

现在有了这个结果。假设没有发生重大战争或其他灾难，人类需要超过 450,000 年才能达到 80 亿的人口。

> **注意：** 使用 *TFR = FRR = 2.1* 与我们的简单增长方程相结合，将导致人口 *增长* 而不是 *稳定*。这是因为我们的方程没有考虑死亡率问题（如战争、饥荒和疾病），而 2.1 这个值正是为了解决这些问题而设计的。

![地球解体图 by Dall-E2](img/c64e38c402d33392b0e9389d8625a301.png)

地球解体图 by Dall-E2

据我所知，没有证据表明在《无限战争》系列中，索尔 tampered with the TFR。这意味着地球可以在宇宙的一瞬间重新人口化。索尔浪费了他的 snap。

* * *

## **使用 TFR 预测人口变化**

今天，许多国家的 TFR 已经下降到 2.0 以下。这意味着，除非有移民，否则他们的人口既在减少也在老龄化。

让我们预测未来 40 年左右的情况，并使用 Matplotlib 图表类型的组合来总结。我们将分析范围限制在中国、俄罗斯、美国和日本，以保持事情简单。

我们将使用来自 *[Our World in Data](https://ourworldindata.org/fertility-rate)* 网站的 TFR 数据，以及来自维基百科的 [生育年龄](https://en.wikipedia.org/wiki/List_of_countries_by_mean_age_at_childbearing) 和 [人口数据](https://en.wikipedia.org/wiki/List_of_countries_by_population_(United_Nations))。这些数据集都是在 [CC BY 4.0 DEED Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/?wpmobileexternal=true&wpappninja_v=4dj92dhd6) 许可下发布的。

### 安装第三方库

您需要 [Matplotlib](https://matplotlib.org/stable/users/installing/index.html) 进行绘图和 [pandas](https://pypi.org/project/pandas/) 进行数据处理。您可以在前面的超链接中找到适合您系统的安装说明。

### 填充 DataFrame

以下代码有注释，但这里值得强调的是，我们在遍历 `TFR` 字典时使用 `items()` 方法来访问字典的 `keys` 和 `values`。

```py
import math
import matplotlib.pyplot as plt
import pandas as pd 

START_YEAR = 2022
years = [0, 8, 18, 28, 38]
year = [START_YEAR + year for year in years]

# 2022 Total Fertility Rate by country:
TFR = {'China':  1.66, 
       'USA':    1.89,
       'Russia': 1.79,
       'Japan':  1.53}

# 2021 Mean Childbearing Age by country: 
Xm = {'China':  28.8,  # Probably closer to 29 in 2022
      'USA':    29.6,
      'Russia': 28.7,
      'Japan':  31.4}

# 2022 population in millions by country:
popl_millions = {'China': [1426],
                 'USA':    [338],
                 'Russia': [147],
                 'Japan':  [124]}

# Calculate future populations and create DataFrame:
for country, rate in TFR.items():
    start_popl = popl_millions[country][0]
    age = Xm[country]
    for yr in years[1:]:  # Start from the second year
        growth_rate = math.log(rate / 2) / age
        popl_new = start_popl * (1 + growth_rate) ** yr
        popl_millions[country].append(round(popl_new))

# Create a DataFrame from the population dictionary:
df = pd.DataFrame(popl_millions)

# Add a column for years:
df.insert(loc=0, column='Year', value=year)

# Display the full DataFrame:
display(df)
```

这是整个 DataFrame：

![图片](img/6a48d123b5bf3bc1066c82a3224e556f.png)

### 制作 Matplotlib Montage

为了展示结果，我们将使用一个一排三列的多面板图。我们将使用条形图显示总生育率，使用 matplotlib 表格显示 DataFrame，使用堆叠图显示人口下降。堆叠图是通过将不同的数据集垂直堆叠在一起而不是相互重叠来生成的。

这是代码。我们将在最后讨论一些编程细节。

```py
# Build a multi-panel figure with 3 plots in a single row:
fig, (ax1, ax2, ax3) = plt.subplots(1, 3, figsize=(14, 6))
fig.suptitle('Predicted Post-2022 Population Changes in Millions*', 
             fontsize=25)

# Create a Fertility Rate bar chart:
ax1.bar(TFR.keys(), 
        TFR.values(), 
        color=['tab:blue', 'tab:orange', 
               'tab:green', 'tab:red'])
ax1.set_title('Fertility Rate')

# Create a Population table:
bbox = [0, 0, 1, 1]
ax2.axis('off')
ax2.set_title('Projected Population Table')
mpl_table = ax2.table(cellText=df.values, 
                      bbox=bbox, 
                      colLabels=df.columns, 
                      colColours=['white', 'tab:blue', 'tab:orange', 
                                  'tab:green', 'tab:red'])
mpl_table.auto_set_font_size(True)
mpl_table.set_fontsize(12)

# Create a stack plot of Population Decline:
ax3.stackplot(df['Year'], 
              [df['China'], df['USA'], 
               df['Russia'], df['Japan']])
ax3.set_title('Modeled Population Decline')
ax3.set_xlabel('Year', fontsize=14)
ax3.set_ylabel('Population in Millions', fontsize=14)
ax3.yaxis.tick_right()
ax3.grid()
ax3.legend(labels=df.columns[1:5], loc='lower left')
ax3.text(2022, -295, '*Based solely on birthrates; no migration effects')
ax3.margins(0, 0)  # Set margins to avoid whitespace in the graph.

# Add a border to the montage:
fig.patch.set_linewidth(3)
fig.patch.set_edgecolor('k')

#plt.show()
```

这是结果，如 JupyterLab 中所示：

![人口拼贴图（作者制）](img/389315dc5396a15e8229248a9a153179.png)

人口拼贴图（作者制）

在之前的代码中，我们使用 Matplotlib 的`plt.subplots()`方法通过传递行数（1）和列数（3）来构建多面板显示。根据惯例，三个图表被命名为`ax1`、`ax2`和`ax3`（有关详细信息，请参阅*[揭秘 Matplotlib](https://medium.com/towards-data-science/demystifying-matplotlib-3895ab229a63)*）。

> [**揭秘 Matplotlib**](https://towardsdatascience.com/demystifying-matplotlib-3895ab229a63)

对于 Matplotlib 表格，我们首先使用`bbox = [0, 0, 1, 1]`来定义一个**边界框**。这些值代表左、底、右和顶的坐标。因为这些值从 0 到 1，所以它覆盖了整个`ax2`子图。

要制作表格本身，我们在`ax2`上调用 Matplotlib 的`table()`方法，并传递 DataFrame 的人口值、要使用的边界框、列标签（来自 DataFrame）以及可选的标签颜色列表。我们将输出分配给`mpl_table`变量。

接下来，我们使用`auto_set_font_size()`方法自动调整文本字体以适应表格**单元格**。根据我们使用的字体大小（12），这并不是绝对必要的。不过，这是一个值得了解的方便方法，以确保您的表格内容适合边界框。

我们以**堆叠图**结束，其中多个变量堆叠在一起以可视化它们在指定时期内的累积效应。每个变量由一个**填充区域**表示，任何给定点的堆叠总高度代表**总和**的个体贡献。

要制作图表，我们使用 Matplotlib 的`stackplot()`方法，并传递 DataFrame 的`Year`列作为 x 轴，以及从其中获取 y 轴的列名（国家）列表。

* * *

## 概要

我们在这里使用的人口预测方法很简单，没有考虑像预期寿命增加和移民模式变化这样的因素。尽管如此，结果与您在网上可以找到的更复杂分析的方向相似。

例如，联合国对中国 2050 年人口的**最低案例**估计约为[12 亿](https://www.pewresearch.org/short-reads/2022/12/05/key-facts-about-chinas-declining-population/)，而我们的预测为 11.89 亿。对于同年，日本**人口金字塔**的预测为[103.8 百万](https://www.populationpyramid.net/japan/2050/)，接近我们的 9800 万。他们对俄罗斯的预测为[133 百万](https://www.populationpyramid.net/russian-federation/2050/)，而我们的预测为 132 百万。在**零净移民**的情况下，**移民研究中心**估计美国人口为[336 百万](https://cis.org/Report/Projecting-Impact-Immigration-US-Population)，与我们的 3.2 亿相差不远。

从这次分析中，我们可以得到至少两点。首先，索恩斯没有深思熟虑。其次，发达国家的人口预测看起来相当严峻。

尤其是日本，情况不佳。去年的一次演讲中，首相岸田文雄强调，出生率已经“下降到无法维持一个功能社会的边缘”。尽管原因尚不完全清楚，但年轻人就业机会的缺乏可能是一个[罪魁祸首](https://www.theatlantic.com/business/archive/2017/07/japan-mystery-low-birth-rate/534291/)。

中国也面临着类似的[局面](https://www.cnn.com/2023/01/18/china/china-population-drop-explainer-intl-hnk/index.html)。这在一定程度上是其 _[一胎政策](https://en.wikipedia.org/wiki/One-child_policy)_、高昂的生活和教育成本以及飙升的房价的结果。特别是城市居民，他们面临着工资停滞、就业机会减少和艰苦的工作时间，这使得养育多个孩子既困难又昂贵。

在 2022 年夏天，俄罗斯总统弗拉基米尔·普京恢复了[苏联时代的奖项](https://www.yahoo.com/gma/putin-revives-soviet-era-title-180900224.html)，为拥有十个或更多孩子的女性提供一次性一百万卢布的支付。当她们的第十个孩子满 1 岁时，母亲将获得“母亲英雄”的荣誉称号和证书。

其他国家通过增加移民来弥补出生率的下降。例如，尽管出生率下降，但预计美国将[维持或略有增加](https://cis.org/Report/Projecting-Impact-Immigration-US-Population)其当前的人口。

最后，我希望你能够欣赏到即使是简单的建模技术也能带来重要的见解。Python，以及像 pandas 和 Matplotlib 这样的第三方工具，使得数据分析和生产引人入胜的视觉化变得容易。

* * *

## 感谢！

感谢阅读，请关注我，未来将会有更多关于*快速成功数据科学*项目的分享。
