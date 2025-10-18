# 从政府来源可视化家庭收入——指导性浏览

> 原文：[`towardsdatascience.com/visualizing-household-income-from-government-sources-a-guided-walkthrough-107e0c5d32fa`](https://towardsdatascience.com/visualizing-household-income-from-government-sources-a-guided-walkthrough-107e0c5d32fa)

### 使用可以应用于您自己的数据的 Python 代码进行特定于您的可视化

![由 DALL·E 3 根据提示“绘制一个代表家庭收入的图像。图像应包括一栋房子，一只手中的现金堆，以及一些统计图表。”创建的图像](img/5dd3458fa2130d881857622548ac4aee.png)

由 DALL·E 3 根据提示“绘制一个代表家庭收入的图像。图像应包括一栋房子，一只手中的现金堆，以及一些统计图表。”创建的图像

您不确定如何在网上数据的海洋中导航，以及从可靠来源获取相关数据后可以做什么吗？

您想知道您的家庭收入与您所在国家的所有人相比如何吗？（*我猜至少有 90%的人，无论职业或兴趣如何。*）

如果您对上述任何一个问题的回答是“是”，这篇文章就是为您准备的！

在本指导性浏览结束时，您将能够自行获得以下内容。只需根据指示替换以下代码中的**单个变量**，即根据您的家庭收入，按照`### 只需替换为您的数据 ###`，您就能创建一个显示您相对于新加坡家庭的百分比的图表！（并且通过额外的工作，您可以使用您自己国家的特定数据替换数据框。）

![2000 年至 2023 年每月家庭收入（x 轴）的累积分布函数（y 轴），其中标记表示 2000 年收入为 2500 美元的家庭，每年增加 500 美元，直至 2023 年的 14000 美元。作者截图。](img/bc2d0d0c491c46dbabb88184eabbf17e.png)

2000 年至 2023 年每月家庭收入（x 轴）的累积分布函数（y 轴），其中标记表示 2000 年收入为 2500 美元的家庭，每年增加 500 美元，直至 2023 年的 14000 美元。作者截图。

[![Giphy](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fgiphy.com%2Fembed%2F0zxLtrBjKOPSUkWJtM%2Ftwitter%2Fiframe&display_name=Giphy&url=https%3A%2F%2Fmedia.giphy.com%2Fmedia%2Fv1.Y2lkPTc5MGI3NjExZHlvaWttYmltdml1MHZpbG5ubm14N2VvMGpmNmp0cHFwZG8wYTcwNyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw%2F0zxLtrBjKOPSUkWJtM%2Fgiphy.gif&image=https%3A%2F%2Fmedia1.giphy.com%2Fmedia%2Fv1.Y2lkPTc5MGI3NjExeWE3bXd1dnl4M3RpOTdwcWUzbDV2ZHZnNTR1anB6MzQ1MzlydjBocCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw%2F0zxLtrBjKOPSUkWJtM%2Fgiphy.gif&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=giphy)](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fgiphy.com%2Fembed%2F0zxLtrBjKOPSUkWJtM%2Ftwitter%2Fiframe&display_name=Giphy&url=https%3A%2F%2Fmedia.giphy.com%2Fmedia%2Fv1.Y2lkPTc5MGI3NjExZHlvaWttYmltdml1MHZpbG5ubm14N2VvMGpmNmp0cHFwZG8wYTcwNyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw%2F0zxLtrBjKOPSUkWJtM%2Fgiphy.gif&image=https%3A%2F%2Fmedia1.giphy.com%2Fmedia%2Fv1.Y2lkPTc5MGI3NjExeWE3bXd1dnl4M3RpOTdwcWUzbDV2ZHZnNTR1anB6MzQ1MzlydjBocCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw%2F0zxLtrBjKOPSUkWJtM%2Fgiphy.gif&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=giphy)

*注意：除非另有说明，本文中所有图片均为作者本人拍摄。*

## **引言**

每年都会有新闻报道关于中位家庭收入如何增长（在新加坡，以及很可能是你所在的国家），以及不同学科毕业生的起薪如何不同。

这些数据既有趣又有用。毕竟，人类总是好奇地想要了解他们周围发生的事情。尤其是当涉及到通常被保密的事情，比如人们的薪水时。

中位数是一个有用的统计数据，但它当然不能完全讲述整个故事。那么，位于第 1 至 49 百分位数的人，或者第 51 至 99 百分位数的人呢？

（冒着听起来竞争或计算的风险，我必须说，相对收入比绝对收入更重要。资源是有限的。像房屋这样的大宗商品高度受他人收入的影响。如果你每年赚一百万美元，但整个国家每年赚两百万美元，你的百万美元就不会值很多。）

在这篇文章中，我们看到了基于人力部人力研究统计司发布的可靠数据的步骤，包括如何获取、分析和可视化新加坡居民的薪资分布。基本上，这些都是来自政府的可靠数据。

*免责声明：这里的所有解释都是我个人的观点。*

## **数据集**

我将从头到尾介绍我所采取的整个过程，从心中只有一个“商业问题”而没有任何数据开始，到得到相关答案结束。我非常确信，这是第一篇也是唯一一篇描述如何获得一个包含一个国家薪酬的可靠数据源，以及如何理解数据以及创建定制可视化过程的文章。

如果您简单地进行谷歌搜索，您很可能会在最上面找到以下内容。

![作者截图。最后访问日期：2024 年 3 月 4 日。](img/f0c858e4de476868bfa64cbbe7826913.png)

作者截图。最后访问日期：2024 年 3 月 4 日。

[此来源](https://www.singstat.gov.sg/find-data/search-by-theme/households/household-income/latest-data)来自 SingStat [1]，提供了合法且全面的数据，包括新加坡的家庭收入，并且包含的不仅仅是中位数值。它展示了多个不同区间的分布情况。有许多详细且有趣的信息可以下载为 xlsx、csv 或制表符分隔的格式。

本文将使用的数据将是“整体家庭收入水平和变化”部分下的第一个数据。

![作者截图。最后访问日期：2024 年 3 月 4 日。](img/94a416f16c7da5a977f67adc96c21a09.png)

作者截图。最后访问日期：2024 年 3 月 4 日。

## **许可**

在您对您的数据集过于兴奋之前...停下来！

您需要确保您可以使用它合法。好消息是，SingStat 已经使数据公开可用，并且非常友好地允许在[新加坡开放数据许可](https://beta.data.gov.sg/open-data-license)下使用。

![作者截图。最后访问日期：2024 年 3 月 4 日。显然，我并未得到政府的认可（第 8f 点），并且我是在个人能力范围内撰写这篇文章。](img/7a15c86349848f9bd581ba9242b0e32c.png)

作者截图。最后访问日期：2024 年 3 月 4 日。显然，我并未得到政府的认可（第 8f 点），并且我是在个人能力范围内撰写这篇文章。

## **定义**

按照标准最佳实践，我们应该始终在编写第一行代码之前先理解我们的数据集。

文件名本身就很清楚地表明，这些数字不包括雇主[中央公积金](https://www.cpf.gov.sg/member/cpf-overview)的贡献。简而言之，中央公积金是一个强制性的储蓄和养老金计划，用于退休储蓄、医疗保健和住房需求。对于 55 岁以下的员工，每 1 美元的毛工资将导致 0.80 美元的实得工资，而剩余的 0.20 美元将进入中央公积金，雇主额外贡献 0.17 美元。

还包括或排除其他什么内容？

让我们从[关键家庭收入趋势](https://www.singstat.gov.sg/-/media/files/publications/households/pp-s30.ashx)文档中的[出版物和方法](https://www.singstat.gov.sg/find-data/search-by-theme/households/household-income/publications-and-methodology)部分中找出答案。

1.  在 pdf 的第 7 页中，明确指出数据仅涵盖工作收入，不包括租金和投资收入等非工作来源。它还排除了政府转移支付和税收。

1.  在第 18 页中，指出“*一个家庭是指（i）在同一所房子里共同生活、共享共同食物或其他生活必需安排的两人或更多人；或者（ii）独自生活的人或与他人共同生活但拥有自己的食物或其他生活必需安排的人。*”

1.  在第 18 页中，解释了“*每月家庭工作收入包括年度奖金的十二分之一*。”

1.  在第 19 页中，有一个免责声明：“*收入估计是基于调查受访者报告的收入并辅以行政数据得出的。调查估计受抽样变异性影响。*”

因此，当将您家庭的收入与随后提供的数据进行比较时，您应该取您的年度**毛**收入，将其与任何年度奖金相加，然后除以 12，无需其他调整。（顺便说一句，新加坡的所得税在全球标准下非常低，您可以保留您所赚取的大部分收入）。

这里的数字是以新加坡元为单位的。在过去一年中，美元/新加坡元的汇率大约在 1.32 到 1.38 之间，数据集中最高的 20,000 美元的区间相当于大约 14,800 美元。

## **教程**

现在，我们准备好处理我们的数据并得出一些有趣的见解。

打开下载的 Excel 文件，在我的电脑上显示如下。

![作者使用 Microsoft Excel 在本地查看的 Excel 文件截图](img/583279edc7bb333d0b0daad3bbb836b5.png)

作者使用 Microsoft Excel 在本地查看的 Excel 文件截图。

```py
df = pd.read_excel(
    "household_income.xlsx",
    skiprows=10, nrows=21,
    dtype={0:str}
)
df.head()
```

![jupyter 笔记本的截图，作者拍摄。除非另有说明，以下所有截图均由作者从在 jupyter 笔记本上运行 python 代码获得的输出中获取。](img/5a408b7533ea9ca6200d6f29ee8c183e.png)

jupyter 笔记本的截图，作者拍摄。**除非另有说明，以下所有截图均由作者从在 jupyter 笔记本上运行 python 代码获得的输出中获取。**

![数据框的最后五行。可以看出，所有月收入为 20,000 美元或以上的家庭都被归为一类。](img/9b23160dc4c5180a89ae84facf43177d.png)

数据框的最后五行。可以看出，所有月收入为 20,000 美元或以上的家庭都被归为一类。

注意第一列中出现的“1000–1,999”或“13,000–13,999”。这是由于两个美元符号被解释为使中间的内容变为斜体。我们可以验证这实际上只是一个字符串，美元符号位于其正确的位置。

![数据框的实际内容。](img/c080d6552bb7c31a4de8b0f3efdb5689.png)

数据框的实际内容。

让我们删除数据框的第一行，因为它没有提供额外的价值。显然，所有百分比必须加起来为 100 点。此外，鉴于我们这里不做任何与年龄相关的分析，并且非就业人员 65 岁以上的子集属于所有非就业人员，所以我们忽略对非就业人员 65 岁以上人员的区分。

```py
df.drop([0,2], inplace=True)
```

然后，你可以快速检查以确保所有行加起来（大约）为 100 个百分点。

```py
df.apply(lambda x: np.sum(x))
```

让我们从将数据以累积分布函数的形式可视化开始，这可以用来比较我们的家庭收入在国家层面的位置。

```py
colors = ['blue', 'green', 'orange', 'hotpink', 'red']

plt.figure(figsize=(10,5))
for year in df.columns[1:]:
    cumulative_population = np.cumsum(df.loc[:, year].values)
    cdf = cumulative_population / cumulative_population[-1]
    plt.plot(df.iloc[:,0], cdf, label=year, linewidth=1, color=colors[int(year)%len(colors)])
    plt.xticks(rotation=90)

plt.grid(axis='x', linestyle=':', color='gray')
plt.legend(title="Year", bbox_to_anchor=(1.05, 1), fontsize=8)
plt.show()
```

![新加坡家庭收入的累积分布函数](img/ec0374dddc65efc068af9eec1939af13.png)

新加坡家庭收入的累积分布函数。

注意，我们有 24 年的收入数据。在单个图表中区分 24 种颜色是困难的，因此我使用了一组仅包含五种颜色，并且每五年重复一次的颜色。

此图表允许你估计在不同年份的任何给定百分位数下的家庭收入。例如，如果你对 75 百分位数的家庭收入感兴趣（即将你的家庭收入置于前四分之一），你只需在 0.75 处画一条水平线，然后向上取整到下一个区间（即参考最右侧的最近区间）。

![历年 75 百分位数收入的比较](img/a4b59d6272189d1351382ad65e74ee8a.png)

比较历年 75 百分位数的收入

例如，在 2000 年代初，收入在 6,000 美元至 6,999 美元之间会将你的家庭收入置于 75 百分位数。在过去一年中，要在新加坡达到前 25%，收入需要在 15,000 美元至 17,499 美元之间。

*P.S. 从上面的图表中，从视觉上不明显看出 2023 年的 75 百分位数超过了 14,000 美元至 14,999 美元的区间。这是我们接下来修改的另一个原因。*

上述 cdf 当然可以改进。注意，区间并不均匀。大多数区间以 1,000 美元为增量，但有两个区间以 2,500 美元为增量，最后一个区间实际上是未定义的。此外，当我们检查 75 百分位数（或任何其他感兴趣的百分位数）时，x 轴上的对应点应该给出一个特定的收入，假设收入在每个范围内是均匀分布的。

这可以通过首先将文本字符串转换为相应的下限和上限，然后绘制与每个上限对应的累积分布函数（cdf）来实现。（作为一个简单的说明，假设 10%的人口收入在 0 美元至 999 美元之间，8%的人口收入在 1,000 美元至 1,999 美元之间。在这种情况下，收入为 1,999 美元将对应于第 18 百分位数。）

文本字符串的转换可以通过编写以下函数来完成。

```py
def parse_range(string):
    string = string.replace('$', '').replace(',', '')
    if 'No' in string:
        lower, upper = 0, 0
    elif 'Below' in string:
        lower = 1
        upper = int(string.split('Below')[1]) - 1
    elif 'Over' in string:
        lower = string.split(' &amp; ')[0]
        upper = int(lower) + 10000
    else:
        lower, upper = string.split(' - ')
    return int(lower), int(upper)

df.iloc[:,0].apply(parse_range)
```

通过这种方式，可以将文本字符串转换为两个整数，分别代表下限和上限。出于实用目的，最后一个箱子的区间假设为 10,000 美元——这是为了反映上限可能远大于 20,000 美元的事实，同时确保所有其他箱子的共享刻度相对于数值仍然足够大。

![图片](img/c5b213025bba15a13b68b995f7d09214.png)

对上面的代码进行一些修改，我们可以绘制一个图表，这样就可以连续地（至少到 20,000 美元）分析百分位数与收入之间的关系，而不是在箱中。

```py
plt.figure(figsize=(10,5))
for year in df.columns[1:]:
    if not year.isdigit():
        continue
    cumulative_population = np.cumsum(df.loc[:, year].values)
    cdf = cumulative_population / cumulative_population[-1]

    plt.plot([higher for (lower,higher) in df.loc[:,'band']], cdf, label=year, linewidth=1, color=colors[int(year)%len(colors)])
    plt.xticks(rotation=90)

plt.grid(axis='x', linestyle=':', color='gray')
plt.legend(title="Year", bbox_to_anchor=(1.05, 1), fontsize=8)
plt.xticks(
    ticks=[lower for (lower,higher) in df.loc[:,'band'] if lower > 0], 
    labels=[lower for (lower,higher) in df.loc[:,'band'] if lower > 0]
)
plt.show()
```

![家庭收入累积分布函数（CDF），x 轴按比例绘制](img/4523d62838956c96d9cb5cc6d14f4bf8.png)

家庭收入累积分布函数（CDF），x 轴按比例绘制

我还编写了一个函数，给定一个年份和特定的家庭收入，将返回百分位数。同时，给定一个年份和百分位数，将返回家庭收入。鉴于我们只有不到 20 个箱子，搜索只是简单地使用暴力搜索。如果您有更多的箱子，或者只是想显得更复杂，您可以修改代码以进行二分搜索。

```py
def calculate(df=df, year='2023', percentile=None, income=None):
    year = str(year)
    income_bands = [higher for (lower,higher) in df.loc[:,'band']]
    cumulative_population = np.cumsum(df.loc[:, year].values)
    cdf = cumulative_population / cumulative_population[-1]
    valid = True

    if (income is not None) and not percentile:
        # Find percentile
        if income == 0:
            percentile = cdf[0]
        elif income > 20000:
            percentile = cdf[-2]  # will convert later
        else:
            previous = 0
            for i, higher_income in enumerate(income_bands):
                if income > higher_income:
                    previous = higher_income
                    continue
                percentile = cdf[i] - (cdf[i] - cdf[i-1])*(income_bands[i] - income)/(income_bands[i] - previous)
                break

    elif percentile and (income is None):
        # Find income
        if percentile > 1:
            percentile /= 100
        if percentile <= cdf[0]:
            income = 0
        elif percentile > cdf[-2]:
            income = 20001  # actually 20,000+, will convert later

        else:
            previous = 0
            for i, cumprob in enumerate(cdf):
                if percentile > cumprob:
                    previous = cumprob
                    continue
                income = income_bands[i-1] + (income_bands[i] - income_bands[i-1])*(percentile - previous)/(cumprob - previous)
                break

    else:
        print("Please input exactly one arg for percentile or income, and not both or none")
        valid = False

    if valid:
        percentile = round(percentile*100,1) if income <= 20000 else "Over " + str(round(cdf[-2]*100,1))
        income = str(round(income)) if income <= 20000 else "20000+"
        print("Year: %s, Percentile: %s%%, Monthly household income: %s" % (year, percentile, income))
```

为了验证其效果良好，您可以测试不同的值以检查一致性以及边缘情况。

![测试 calculate()函数的截图](img/a9d3ee5f6f5724c6c590d391812ae184.png)

测试 calculate()函数的截图。

为了您的方便，以下是 2000 年、2011 年和 2023 年的累积分布函数（CDF）以供验证。

![家庭收入累积分布函数（CDF），针对 2000 年、2011 年和 2023 年的数据](img/62151ecd80dc420622d49aefdd0a06c4.png)

家庭收入累积分布函数（CDF），针对 2000 年、2011 年和 2023 年的数据。

使用共享的相同代码，只需更改一行即可获得上述图表。

```py
for year in ['2000','2011','2023']:
    cumulative_population = np.cumsum(df.loc[:, year].values)
    ## ... continue using same code as above ... ##
```

从“快照”分析（特定年份的比较）过渡到，让我们将所有内容整合起来，并以更美观的方式可视化跨年的变化。

我们将考虑一个假设的 2000 年的月家庭收入为 2,500 美元，每年稳步增长 500 美元，直到 2023 年的 14,000 美元。（我出生于 1980 年代，显然在 2000 年还没有开始工作。）

```py
### just replace this with your data ###
income_over_years = dict((str(year), 2500+500*(year-2000)) for year in range(2000,2024))
```

首先，我们将可视化月收入和百分位数随年份的变化，在一个图表中。为此，`calculate()`函数将稍作修改为`compute_percentile()`，并放置在`get_yearly_percentile()`中。

```py
def get_yearly_percentile(df, income_over_years):
    def compute_percentile(year, income):
        year = str(year)
        income_bands = [higher for (lower,higher) in df.loc[:,'band']]
        cumulative_population = np.cumsum(df.loc[:, year].values)
        cdf = cumulative_population / cumulative_population[-1]
        if income == 0:
            percentile = cdf[0]
        elif income > 20000:
            percentile = cdf[-2]
        else:
            previous = 0
            for i, higher_income in enumerate(income_bands):
                if income > higher_income:
                    previous = higher_income
                    continue
                percentile = cdf[i] - (cdf[i] - cdf[i-1])*(income_bands[i] - income)/(income_bands[i] - previous)
                return round(percentile, 3)

    return [compute_percentile(key, val) for key, val in income_over_years.items()]
```

![给定一个字典，其中键是年份，值是收入，获取百分位数](img/50cf9ef11dba4c5de209078f933e8274.png)

给定一个字典，其中键是年份，值是收入，获取百分位数。

通过这种方式，可以在一个图表中可视化多年来的月收入变化以及相应的国家层面的百分位数。

```py
years = list(income_over_years.keys())
income = list(income_over_years.values())
percentiles = get_yearly_percentile(df, income_over_years)

plt.figure(figsize=(10, 5))
plt.plot(years, percentiles, label='Percentile', color='green', marker='*')
plt.xticks(rotation=90)
plt.ylabel('Percentile Value')
plt.legend()

plt2 = plt.twinx()
plt2.plot(years, income, label='Monthly Income', color='blue', marker='o')
plt2.set_xlabel('Year')
plt2.set_ylabel('Income Value')
plt2.legend(bbox_to_anchor=(0.225, 0.91))
```

![图片](img/24d5de4e8f55b501fde445e912788851.png)

即使收入每年都在稳步上升，如果增长不够高，例如在过去的 3 年，我们实际上可能在国家层面上落后了。

最后，让我们看看如何将家庭收入与不同百分位数的国家分布可视化。首先，我们将存储所有数据，这样我们的 gif 就可以在没有冗余重复计算的情况下创建。

```py
holder_by_year = []
for (year, income), pct in zip(income_over_years.items(), get_yearly_percentile(df, income_over_years)):
    cumulative_population = np.cumsum(df.loc[:, year].values)
    cdf = cumulative_population / cumulative_population[-1]
    holder_by_year.append((cdf, year, income, pct))
```

gif 的每一帧将专注于 5 年的数据，其中该帧中最新的数据将具有 alpha 值为 1，而之前年份的数据将具有部分透明度。

```py
years_to_show = 5
for i in range(years_to_show-1, len(holder_by_year)):
    plt.figure(figsize=(10,5))
    for j in range(years_to_show):
        cdf, year, income, pct = holder_by_year[i-j]
        plt.plot(income_bands, cdf, label=year, linewidth=1, alpha=1-0.15*j, color=colors[int(year)%len(colors)])
        plt.plot(income, pct, marker='o', markersize=2, color='black', alpha=1-0.2*j)
        if j==0:
            plt.text(income+500, pct-0.02, '%dth percentile; $%d' % (pct*100, income))
    plt.xticks(rotation=90)
    plt.legend(loc='upper left')
    plt.xlabel('Monthly income')
    plt.ylabel('cdf')
    plt.savefig('plot_%s'%holder_by_year[i][1], bbox_inches='tight')
```

在 2023 年 9 月，我分享了一篇[文章](https://towardsdatascience.com/a-cornerstone-of-rl-td-%CE%BB-and-3-big-names-2e547b37c05?source=friends_link&sk=5282ba767da813522872cbf09aaad2b8)，其中包含了如何创建 gif 的代码。让我们用这个方法吧！

```py
import os
import imageio

holder = sorted([filename for filename in os.listdir('.') if filename.startswith('plot')])
with imageio.get_writer("Income_2004_to_2023.gif", mode='I', duration=1.5) as writer:
    for filename in holder:
        image = imageio.v2.imread(filename)
        writer.append_data(image)
        os.remove(filename)
```

这里是最终成果！

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fgiphy.com%2Fembed%2F0zxLtrBjKOPSUkWJtM%2Ftwitter%2Fiframe&display_name=Giphy&url=https%3A%2F%2Fmedia.giphy.com%2Fmedia%2Fv1.Y2lkPTc5MGI3NjExZHlvaWttYmltdml1MHZpbG5ubm14N2VvMGpmNmp0cHFwZG8wYTcwNyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw%2F0zxLtrBjKOPSUkWJtM%2Fgiphy.gif&image=https%3A%2F%2Fmedia1.giphy.com%2Fmedia%2Fv1.Y2lkPTc5MGI3NjExeWE3bXd1dnl4M3RpOTdwcWUzbDV2ZHZnNTR1anB6MzQ1MzlydjBocCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw%2F0zxLtrBjKOPSUkWJtM%2Fgiphy.gif&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=giphy`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fgiphy.com%2Fembed%2F0zxLtrBjKOPSUkWJtM%2Ftwitter%2Fiframe&display_name=Giphy&url=https%3A%2F%2Fmedia.giphy.com%2Fmedia%2Fv1.Y2lkPTc5MGI3NjExZHlvaWttYmltdml1MHZpbG5ubm14N2VvMGpmNmp0cHFwZG8wYTcwNyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw%2F0zxLtrBjKOPSUkWJtM%2Fgiphy.gif&image=https%3A%2F%2Fmedia1.giphy.com%2Fmedia%2Fv1.Y2lkPTc5MGI3NjExeWE3bXd1dnl4M3RpOTdwcWUzbDV2ZHZnNTR1anB6MzQ1MzlydjBocCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw%2F0zxLtrBjKOPSUkWJtM%2Fgiphy.gif&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=giphy)

## 结论

在这篇文章中，我提供了一步步的指南，从寻找可靠的来源来回答我的“商业”问题，检查其可用性，从 xlsx 格式导入数据，并使用 pandas 进行基本操作，最后将结果可视化……

+   (i) 多年来的累积分布函数，

+   (ii) 个人家庭收入和百分位数作为年份的函数，以及

+   (iii) 展示个人家庭收入和百分位数随 5 年期间变化以及国家分布的 gif。

## 参考文献

[1] 新加坡统计局（2024 年 2 月），家庭收入，[`www.singstat.gov.sg/find-data/search-by-theme/households/household-income/latest-data`](https://www.singstat.gov.sg/find-data/search-by-theme/households/household-income/latest-data)
