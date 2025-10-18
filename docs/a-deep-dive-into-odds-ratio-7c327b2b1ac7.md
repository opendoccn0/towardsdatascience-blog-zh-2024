# 深入探讨优势比

> 原文：[`towardsdatascience.com/a-deep-dive-into-odds-ratio-7c327b2b1ac7`](https://towardsdatascience.com/a-deep-dive-into-odds-ratio-7c327b2b1ac7)

### 深入探讨优势比系列的第一部分

![由 Christian Stahl 在 Unsplash 上的照片](img/8e6a0d9f0a82e2904f4c5d4630be06ee.png)

![Christian Stahl 的照片](https://unsplash.com/@woodpecker65?utm_source=medium&utm_medium=referral) 由 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

你可能听过类似这样的话：“吸烟者患肺癌的可能性是普通人的五倍。”尽管这个例子并非来自真实的研究，仅用于说明目的，但它为我们讨论优势比提供了一个很好的起点。

> **还不是 Medium 会员？继续使用这个[免费版本](https://medium.com/towards-data-science/a-deep-dive-into-odds-ratio-7c327b2b1ac7?sk=6fcfc9d93cf0b407a85e6ed7265f4a4f)!**

优势比是一个相对简单的概念，在实践中也易于解释。在这篇文章中，我们将讨论优势和优势比，提供计算步骤的清晰解释，并展示使用 Python 中的 SciPy 库的快速方法。最后，我们将探讨如何有效地传达和解释优势比。

## 什么是优势比？

我使用上面的例子，因为优势比在临床研究中有着重要的应用，用于量化暴露和结果之间的关系。正如其名所示，**优势比比较了暴露组中事件（或疾病）发生的优势与未暴露组中事件发生的优势** [1]。

但优势究竟是什么？本质上，**优势是发生某个结果的可能性与不发生该结果的可能性的比率** [2]。例如，如果死亡的概率是 0.3，那么优势可以这样计算：*优势 = p / (1-p) = 0.3 / (1 – 0.3) = 0.43*

重要的是要认识到，优势与概率有不同的含义；然而，当概率非常小的时候，它们会产生相似的结果。例如，如果我们把概率改为 0.05，优势可以这样计算：*优势 = p / (1-p) = 0.05 / (1–0.05) = 0.052.* 这是因为结果不发生的概率几乎为 1（记住，概率的范围是从 0 到 1）。

### 产品分析中的优势和优势比

我假设我的大多数读者来自产品或商业分析领域，所以你可能想知道我们如何将上述方法应用到我们的领域。

如果你谷歌搜索“优势比”，你可能会找到许多来自医学或临床研究的科学文章。尽管如此，我们可以借用这个概念作为工具来增强我们的决策方法。

假设你是专注于 SaaS 产品的公司的一名数据分析师或产品经理。其中一款产品提供免费和付费订阅服务。由于成功指标之一是*在注册后 7 天内转换为付费会员的用户数量*，你应该对识别在这个时间窗口内可能驱使用户转化的因素感兴趣。

我们可以假设试用其中一个高级功能可能会吸引用户进行转化。优势比可以通过检查新注册用户使用高级功能与这些用户在 7 天内转换为付费会员的可能性之间的关系来验证这个假设。

回到优势比的定义，我们可以将其适应到我们的案例中，如下所示：

+   **优势比**：优势比比较了使用高级功能试用版的用户在 7 天内转化的概率与完全没有使用高级功能的用户在 7 天内转化的概率。

+   **优势**：优势表示使用高级功能试用版的用户转换为付费会员的概率与未转化的用户相比的概率。对未使用高级功能试用版的用户也有类似的定义。

### 这个值代表什么？

我们应该预期结论可能是这样的：“*使用高级功能的用户**XX 倍**更有可能转换为付费会员。””

目标是确定 XX 值，它代表优势比本身。然而，理解这个值的含义很重要。

**当优势比等于 1 时**，这表明采用高级功能的用户与未采用高级功能的用户之间没有差异。换句话说，使用高级功能与在 7 天内转换为付费会员之间没有关联。

相反，**当优势比高于或低于 1 时**，这表明采用高级功能与结果的优势更高或更低，分别对应。

## 以困难的方式计算优势比…

### 导入库

首先，我们需要导入 Python 的“神圣三合一”包：Pandas、NumPy 和 Matplotlib。我们将使用这三个基本库，从零开始计算优势比，或者在我的版本中，*以困难的方式*。

```py
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
```

### 准备数据集

从我们之前使用的例子中，让我们看看如何计算优势比。我们将利用 Python 生成的数据集，详细信息和代码将在文章末尾提供。数据集包含三列（我们稍后会包括额外的列）：`user_id`、`usage_of_premium_feature`和`converted_to_paid_in_7_days`。

```py
data = generate_dataset(n=1000)
print(data[['user_id', 'usage_of_premium_feature', 'converted_to_paid_in_7_days']]) 
```

```py
 user_id  usage_of_premium_feature  converted_to_paid_in_7_days
0          1                     False                        False
1          2                      True                         True
2          3                      True                         True
3          4                      True                         True
4          5                     False                        False
..       ...                       ...                          ...
995      996                     False                        False
996      997                      True                        False
997      998                     False                        False
998      999                      True                         True
999     1000                     False                         True

[1000 rows x 3 columns]
```

+   `user_id`：分配给数据集中每个用户的唯一标识符。

+   `usage_of_premium_feature`：一个布尔变量，表示用户在注册后的 7 天内是否使用了高级功能的试用。如果用户在转化为付费会员后使用高级功能，则不会计为 True。

+   `converted_to_paid_in_7_days`：一个布尔变量，表示用户在首次注册后 7 天内是否转化为付费订阅者。如果用户在此期间之后转化为付费订阅者，则不会计为 True。

很简单的数据集，对吧？这是我们进行优势比计算所需的最基本信息。

### 创建列联表

从数据集中，我们可以识别出以下四种类型的用户。为了清晰起见，我简化了命名，并且我相信我们可以理解每个条件的完整上下文：

+   转化为具有高级功能

+   转化为没有高级功能

+   没有转化为具有高级功能

+   未转化为没有高级功能

现在，让我们从数据集中计算每种类型。

```py
converted_with_premium = data[(data['usage_of_premium_feature']) &amp; (data['converted_to_paid_in_7_days'])]['user_id'].nunique()
converted_without_premium = data[(~data['usage_of_premium_feature']) &amp; (data['converted_to_paid_in_7_days'])]['user_id'].nunique()

not_converted_with_premium = data[(data['usage_of_premium_feature']) &amp; (~data['converted_to_paid_in_7_days'])]['user_id'].nunique()
not_converted_without_premium = data[~(data['usage_of_premium_feature']) &amp; (~data['converted_to_paid_in_7_days'])]['user_id'].nunique()

# Print the counts
print(f"Converted with Premium Feature: {converted_with_premium}")
print(f"Not Converted with Premium Feature: {not_converted_with_premium}")
print(f"Converted without Premium Feature: {converted_without_premium}")
print(f"Not Converted without Premium Feature: {not_converted_without_premium}")
```

```py
Converted with Premium Feature: 402
Not Converted with Premium Feature: 95
Converted without Premium Feature: 210
Not Converted without Premium Feature: 293
```

在优势比分析中，上述数字通常被组织成列联表。列联表简单地以二维格式（最简单版本）显示每种组合的频率。

![列联表的概念。图片由作者提供。](img/2b591cdf68d7c0b735c5bfd58c0ce886.png)

列联表的概念。图片由作者提供。

二维表提供了*a*、*b*、*c*和*d*的值，这些值对应于我们之前概述的条件。

```py
a --> Converted with Premium Feature: 402
b --> Not Converted with Premium Feature: 95
c --> Converted without Premium Feature: 210
d --> Not Converted without Premium Feature: 293
```

在 Python 中，我们可以利用 pandas 库中的`crosstab()`函数来创建列联表。此外，我们可以使用`Categorical()`函数来确保分类的顺序正确（即，`[True, False]`）。

```py
contingency_table = pd.crosstab(
    pd.Categorical(data['usage_of_premium_feature'], categories=[True, False], ordered=True),
    pd.Categorical(data['converted_to_paid_in_7_days'], categories=[True, False], ordered=True),
    colnames=['Converted in 7D'],
    rownames=['Premium Feature']
)

print(contingency_table)
```

```py
Converted in 7D  True  False
Premium Feature             
True              402     95
False             210    293
```

> **注意**：我在这里展示两种方法的原因是减少我们对单一编程语言的依赖，以防我们需要在一个没有直接方法实现此功能的环境中构建列联表。同样，在接下来的章节中，我们将展示可以在任何平台上实现的方法。

### 计算每个段的优势

列联表中每种条件的计数将用于计算每个段的优势：具有高级功能的用户的优势和没有高级功能的用户的优势。

两个优势都是通过将转化用户数除以未转化用户数来计算的。参考列联表，计算如下：

> 具有高级功能的用户的优势 = *a / c*
> 
> 没有高级功能的用户的优势 = *b / d*

让我们在 Python 中通过创建一个名为`calculate_odds()`的函数来实现这一点。

```py
def calculate_odds(count_of_event, count_of_non_event):
    return count_of_event / count_of_non_event

odds_with_premium = calculate_odds(converted_with_premium, not_converted_with_premium)
odds_without_premium = calculate_odds(converted_without_premium, not_converted_without_premium)

print(f"Odds of User with Premium Feature: {odds_with_premium}")
print(f"Odds of User without Premium Feature: {odds_without_premium}")
```

```py
Odds of User with Premium Feature: 4.231578947368421
Odds of User without Premium Feature: 0.7167235494880546
```

从上述计算中，我们可以看到使用高级功能的用户的优势为 4.231，而没有使用高级功能的用户的优势为 0.716。

### 计算优势比

最后，在计算每个区间的优势之后，我们可以轻松地比较暴露（在这种情况下，使用高级功能）的区间的优势与未暴露的区间的优势。

如果你更喜欢参考列联表，以下是推导优势比最终公式的步骤：

> **优势比** = *(具有高级功能用户的几率) / (没有高级功能用户的几率)* **优势比** = (a / c) / (b / d) **优势比** = (a * d) / (b * c)

在 Python 代码中，我们将在这个名为`calculate_odds_ratio()`的函数中定义这个计算，如下所示：

```py
def calculate_odds_ratio (odds_of_exposure, odds_of_non_exposure):
    return odds_of_exposure / odds_of_non_exposure

odds_ratio_premium_feature = calculate_odds_ratio(odds_with_premium, odds_without_premium)

print(f"Odds Ratio (Premium Feature Usage vs Non-Usage): {odds_ratio_premium_feature}")
```

```py
Odds Ratio (Premium Feature Usage vs Non-Usage): 5.90406015037594
```

结果显示，优势比是 5.90，这意味着使用高级功能的用户在注册后 7 天内转换为付费会员的可能性是未使用高级功能的用户的 5.90 倍。

作为每天处理数据的人，你可能想知道：这是否具有统计学意义？我们可以使用置信区间来评估优势比的显著性。

### 95%优势比置信区间

可以通过首先确定对数优势比的置信区间来计算优势比的置信区间。公式如下：

> **对数优势比（CI of log(OR)）** = *log(OR)* ± *Z* × *SE(log(OR))*

其中 *Z* 是所需置信区间的临界值。对于 95%的置信区间，我们使用 *Z* = *1.96*。

完成计算后，我们可以对结果进行指数化，以获得优势比的置信区间：

> **上限置信区间（Upper CI of OR）** = *e^(log(OR) + Z × SE(log(OR)))*
> 
> **下限置信区间（Lower CI of OR）** = *e^(log(OR) – Z × SE(log(OR)))*

标准误差（SE(log(OR)））可以根据列联表中的四个频率使用以下公式进行估计：

> **SE(log(OR))** = √(1/a + 1/b + 1/c + 1/d)

现在，让我们用 Python 来计算这个。

```py
def calculate_std_err_log_or(a, b, c, d):
    return np.sqrt(1/a + 1/b + 1/c + 1/d)

def calculate_confint_odds_ratio(odds_ratio, a, b, c, d):
    z = 1.96

    std_err_log_or = calculate_std_err_log_or(a, b, c, d)
    confint_lower_log_or = np.log(odds_ratio) - z * std_err_log_or
    confint_uppper_log_or = np.log(odds_ratio) + z * std_err_log_or

    confint_lower_or = np.exp(confint_lower_log_or)
    confint_upper_or = np.exp(confint_uppper_log_or)

    return confint_lower_or, confint_upper_or

a = contingency_table.loc[True, True]
b = contingency_table.loc[False, True]
c = contingency_table.loc[True, False]
d = contingency_table.loc[False, False]

lower_confint, upper_confint = calculate_confint_odds_ratio(odds_ratio_premium_feature, a, b, c, d)
print(f"Odds Ratio   : {odds_ratio_premium_feature}")
print(f"Lower 95% CI : {lower_confint}")
print(f"Upper 95% CI : {upper_confint}")
```

```py
Odds Ratio   : 5.90406015037594
Lower 95% CI : 4.438585231409555
Upper 95% CI : 7.8533867081307305
```

好吧，我们已经确定了优势比的 95%置信区间为 4.43 到 7.85。但这意味着什么呢？

之前，我们提到如果优势比等于一，这表明采用高级功能和未采用高级功能的用户之间没有差异。因此，如果 1 的值落在优势比置信区间的下限和上限之间，我们可以得出结论，结果不具有统计学意义，意味着没有观察到差异。

在我们的案例中，由于置信区间从 4.43 到 7.85，不包括 1 的值，我们可以自信地说结果具有统计学意义。

## 使用 Python 库计算优势比

这已经是一段漫长的旅程了，但希望它将是有价值的。我想再次提醒你，通过艰难的方式理解这个过程使我们减少了对任何特定平台的依赖。然而，如果你使用 Python 进行数据分析，有一个库允许我们只用一行或两行代码来完成这个计算。

首先，确保你已经通过以下命令安装了 SciPy：

```py
pip install scipy
```

然后，按照以下方式导入必要的函数：

```py
from scipy.stats.contingency import odds_ratio
```

下一步基本上与之前相同，直到我们获得列联表，然后它将作为`odds_ratio()`函数的输入。始终重要的是要确保列联表遵循我们之前讨论的格式。因此，无论你使用哪种方法，定义列联表时确保列和行的正确顺序是至关重要的。

```py
data = generate_dataset(n=1000)

contingency_table = pd.crosstab(
    pd.Categorical(data['usage_of_premium_feature'], categories=[True, False], ordered=True),
    pd.Categorical(data['converted_to_paid_in_7_days'], categories=[True, False], ordered=True),
    colnames=['Converted in 7D'],
    rownames=['Premium Feature']
)

res = odds_ratio(contingency_table, kind='sample')
odds_ratio_res = res.statistic
lower_confint, upper_confint = res.confidence_interval(confidence_level=0.95)

print(f"Odds Ratio   : {odds_ratio_res}")
print(f"Lower 95% CI : {lower_confint}")
print(f"Upper 95% CI : {upper_confint}")
```

这里是结果

```py
Odds Ratio   : 5.90406015037594
Lower 95% CI : 4.438608500925912
Upper 95% CI : 7.853345536554002
```

结果与我们的手动计算结果几乎相同。

在[SciPy 的文档](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.contingency.odds_ratio.html)中关于此函数的说明中，提供了两种计算优势比的方法。第一种是`'sample'`方法，我们刚刚在这里使用，第二种是默认的`'conditional'`方法。

实际上，第一种方法以与之前展示相同的方式计算优势比，使用列联表中的计数。相比之下，第二种方法采用了一种更先进的统计技术，使其在小样本量时更准确。有关进一步解释，请参阅提供的文档。

因此，让我们探索一下如果我们使用`'conditional'`方法会发生什么。

```py
res = odds_ratio(contingency_table, kind='conditional')
odds_ratio_res = res.statistic
lower_confint, upper_confint = res.confidence_interval(confidence_level=0.95)

print(f"Odds Ratio   : {odds_ratio_res}")
print(f"Lower 95% CI : {lower_confint}")
print(f"Upper 95% CI : {upper_confint}")
```

```py
Odds Ratio   : 5.892471038481242
Lower 95% CI : 4.397617702070802
Upper 95% CI : 7.9425384158360695
```

我们可以观察到`'conditional'`到`'sample'`方法之间非常小的差异：5.892 与 5.904，这仅约为 0.19%。然而，由于`'conditional'`方法更稳健，尤其是在处理小样本时，建议在利用 SciPy 包时使用它。或者，当我们需要从头开始计算时，我们可以简单地使用之前展示的直接方法。

## 可视化优势比

### 文本中的优势比

展示优势比最常见的方式是陈述优势比值及其 95%置信区间，以评估结果是否具有统计学意义。

在以下示例中，我直接引用了 Yang Y 等人的文章摘要[4]，该摘要在一句话中展示了优势比及其置信区间。我们不会深入研究这项研究；相反，我们将关注优势比是如何呈现的。

> 总共有 127 名患者表现出不良的功能结果。经过全面调整后，最高 SHR 三分位数组中的患者与最低三分位数组中的患者相比，不良预后的风险显著增加**（优势比[OR]，4.12；95%置信区间[CI]：1.87–9.06）**。此外，SHR 每增加一个单位，不良预后的风险就会增加 7.51 倍**（OR，7.51；95% CI：3.19–17.70）**。

我们可以看到优势比和置信区间被提到了两次。这对已经熟悉优势比概念的读者来说相当直接。

虽然信息也可以通过表格或图表来展示，但我认为这并不严格必要；拥有一个清晰的优势比数字对于理解其在单个值中的重要性更为重要。

### 可视化中的优势比

另一方面，如果我们想展示类别变量的几率比比较，我推荐查看亨利·刘（Henry Lau）[5]的这篇优秀的博客文章，标题为“[逆势而上——如何向非专业人士可视化几率比](https://www.henrylau.co.uk/2020/05/10/visualising-odds-ratios/)”。在这篇文章中，他讨论了国家统计局（ONS）如何传达与白人群体相比的不同种族群体的几率比。

让我们回到我们之前的案例。为了最大化我们的产品覆盖更广泛的用户群，我们利用多个营销渠道。最初，大多数用户是通过有机搜索来的，然后我们通过*付费广告*、*推荐链接*和*电子邮件活动*扩大了用户群。

受到博客的启发，我们想将新渠道与有机搜索作为基线进行比较。为了实现这一点，我们可以通过比较每个渠道（付费广告、推荐链接和电子邮件活动）与有机搜索来计算几率比。

```py
data = generate_dataset(n=1000)
channels_to_compare = ['Paid Ads', 'Referral', 'Email Campaign']
results = []

for channel in channels_to_compare:
    data_sliced = data[data['marketing_source'].isin(['Organic', channel])][['marketing_source', 'converted_to_paid_in_7_days']]
    contingency_table = pd.crosstab(
        pd.Categorical(data['marketing_source'], categories=[channel, 'Organic'], ordered=True),
        pd.Categorical(data['converted_to_paid_in_7_days'], categories=[True, False], ordered=True),
        colnames=['Converted in 7D'],
        rownames=['Marketing Source']
    )

    res = odds_ratio(contingency_table)
    odds_ratio_res = res.statistic
    lower_confint, upper_confint = res.confidence_interval(confidence_level=0.95)

    results.append({
        'channel' : channel,
        'odds_ratio' : odds_ratio_res,
        'lower_confint' : lower_confint,
        'upper_confint' : upper_confint
    })

df_result = pd.DataFrame(results)
print(df_result)
```

```py
 channel  odds_ratio  lower_confint  upper_confint
0        Paid Ads    0.482623       0.339595       0.683895
1        Referral    2.240552       1.473594       3.444094
2  Email Campaign    0.707163       0.482963       1.034957
```

在获得每个渠道的几率比和置信区间后，下一步是绘制结果，这通常遵循上述博客中概述的方法。

```py
def plot_multiple_odds_ratio(data, cat_col, or_col, lower_confint_col, upper_confint_col, comparison_group='Organic search'):
    import matplotlib.pyplot as plt

    color_dict = {
        'blue': '#1f77b4',
        'red': '#d62728',
        'green': '#2ca02c',
        'brown': '#8c564b',
        'cyan': '#17becf',
        'gray': '#7f7f7f'
    }

    x = data[or_col]
    y = data[cat_col]
    confint = [data[lower_confint_col], data[upper_confint_col]]

    plt.figure(figsize=(8,4))

    # Plot the Odds Ratios as dots with Confidence Intervals
    plt.errorbar(
        x=x, y=y, xerr=[x-confint[0], confint[1]-x],
        fmt='o', color=color_dict['blue'], ecolor=color_dict['blue'], capsize=5, linestyle='None'
    )

    # Add a reference line for OR = 1
    plt.axvline(x=1, color=color_dict['gray'], linestyle='-')

    # Custom x-tick values and more descriptive labels
    xticks = [0, 0.5] + [i for i in range(1, int(np.ceil(max(x)))+1)]
    xtick_labels = ['', '0.5x', 'Just as likely'] + [f'{i}x as likely' for i in range(2, int(np.ceil(max(x)))+1)]
    plt.xticks(xticks, xtick_labels)
    plt.xlabel(f'')

    plt.grid(visible=True, axis='x')
    plt.gca().spines['top'].set_visible(False)
    plt.gca().spines['right'].set_visible(False)
    plt.tick_params(axis='both', which='both', pad=10,length=0)

    plt.suptitle(f'Likelihood compared to {comparison_group}', fontweight='bold')
    plt.tick_params(axis='both', which='both', length=0)
    plt.tight_layout()
    plt.show()

plot_multiple_odds_ratio(
    data=df_result,
    cat_col='channel', 
    or_col='odds_ratio', 
    lower_confint_col='lower_confint', 
    upper_confint_col='upper_confint',
    comparison_group='Organic search'
)
```

![与有机搜索相比的渠道可能性。图片由作者提供。](img/6fadc768059f6fea38da6c9db356f096.png)

与有机搜索相比的渠道可能性。图片由作者提供。

因此，我们得到了一个简单但信息丰富的图表，它说明了不同渠道与有机搜索相比的几率比，或转化为付费订阅的可能性。

图表清楚地显示，与有机搜索相比，推荐链接的转化可能性超过两倍。这一洞察促使我们探索如何进一步投资于这一渠道以实现有效的营销。

接下来，我们有电子邮件活动渠道。如前所述，置信区间的优势在于评估几率比的重要性。在这种情况下，电子邮件活动的几率比似乎小于 1，这并不理想。然而，置信区间的范围包括 OR = 1，这表明这一结果在统计上并不显著。因此，我们不能自信地得出结论，电子邮件活动相对于有机搜索来说转化率较低。

最后，我们有付费广告，其可能性为 0.5x，这意味着它们相对于有机搜索来说转化率较低。置信区间表明，这与电子邮件活动不同，因为付费广告低于 1 的几率比在统计上具有显著性。这表明我们应该进一步调查如何优化付费广告的营销预算，例如评估广告定位。

## 结论

在本文中，我们详细探讨了优势比的概念。我们从优势本身的概念开始，逐步讨论了计算方法，并展示了如何使用 SciPy 库来实现更稳健和有效的方法。我们还介绍了如何可视化和解释优势比的结果。

这篇文章使用了一个内部数据分析的假设用例来检查导致用户转换为付费会员的因素。然而，优势比的应用并不局限于内部数据分析。

优势比通常用于鼓励用户采取增加他们获得利益可能性的行动。例如，在求职平台上，你可能会看到一个广告说：“*如果你是高级用户，你找到工作的机会是免费用户的 3 倍*”。虽然我不能确认他们使用的方法是优势比，但这种情况很可能就是如此。

在下一篇文章中，我将从优势比到逻辑回归的差距进行连接。最初，我计划在一篇文章中涵盖所有内容；然而，仅仅讨论优势比就已经变成一个非常长的主题。

* * *

***本系列的第二部分已准备好阅读：***

> [**使用逻辑回归深入探讨优势比**](https://towardsdatascience.com/a-deeper-dive-into-odds-ratios-using-logistic-regression-1e861108f405)

* * *

所以如果你觉得这篇文章有帮助且有趣，请**在 Medium 上关注我**，以获取更多类似主题的内容。

**👏👏** 也别忘了给我点赞！**你的反馈非常受重视！**👏👏**

* * *

**参见我其他关于数据与分析主题的近期文章：**

> [**关心与否：使用 XmR 图表在指标中区分信号与噪声**](https://towardsdatascience.com/to-care-or-not-to-care-using-xmr-charts-to-differentiate-signals-from-noise-in-metrics-91f6980dd8e6)
> 
> [**在 Python 中探索 Auto ARIMA 进行多时间序列预测**](https://miqbalrp.medium.com/exploring-autoarima-in-python-for-multiple-time-series-forecasting-2f3004ba5a49)
> 
> [**从关键词到洞见：使用 OpenAI API 提取和分类短文本数据**](https://miqbalrp.medium.com/from-keywords-to-insights-extracting-and-classifying-short-text-data-with-openai-api-9af0fb7591d0)

* * *

## 参考文献

[1] Kalra A, Sharma S. The Odds Ratio: Principles and Applications. J Pract Cardiovasc Sci. 2016;2(1):49–51\. doi:10.4103/2395–5414.182992\. ([链接](https://journals.lww.com/jpcs/fulltext/2016/02010/the_odds_ratio__principles_and_applications.12.aspx#:~:text=The%20odds%20ratio%20(OR)%20is,results%20of%20a%20treatment%2Fintervention.))

[2] Norton EC，Dowd BE，Maciejewski ML. 优势比——当前最佳实践与应用. 美国医学会杂志. 2018;320(1):84–85\. doi:10.1001/jama.2018.0012\. ([链接](https://www.feinberg.northwestern.edu/sites/firstdailylife/docs/resources-docs/jama.2018.norton.guidetostatisticsandmedicine.odds-ratioscurrent-best-practice-and-use.pdf))

[3] Bland JM，Altman DG. 统计学笔记：优势比. 英国医学杂志. 2000;320(7247):1468\. doi: 10.1136/bmj.320.7247.1468\. ([链接](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1127651/))

[4] 杨阳，李杰，肖子，等. 动脉瘤性蛛网膜下腔出血患者应激性高血糖比与预后的关系：一项双中心回顾性研究. 神经外科杂志. 2024;47:315\. ([链接](https://doi.org/10.1007/s10143-024-02549-z))

[5] Henry Lau. 反败为胜——如何向非专业人士展示优势比. 2020 ([链接](https://www.henrylau.co.uk/2020/05/10/visualising-odds-ratios/))

## 代码

以下是用于生成本文用例数据集的完整代码。我在构思代码时使用了 ChatGPT，同时确保它符合与文章要求相一致的条件。

```py
def generate_dataset(n=100):
    # Parameters for synthetic data generation
    np.random.seed(42)  # For reproducibility
    n_users = n  # Number of users

    # Generating binary data for usage of premium feature (1 = Use, 0 = Not Use)
    premium_feature_use = np.random.choice([0, 1], size=n_users, p=[0.5, 0.5])

    # Adding marketing source
    marketing_source = np.random.choice(
        ['Organic', 'Paid Ads', 'Referral', 'Email Campaign'],
        size=n_users,
        p=[0.3, 0.3, 0.2, 0.2]
    )

    # Generating continuous data for time spent (in hours), assuming users who use premium features spend more time
    time_spent = np.random.normal(loc=2, scale=1.0, size=n_users)  # Time spent in hours
    time_spent[premium_feature_use == 1] += np.random.normal(loc=3, scale=1.0, size=sum(premium_feature_use == 1))  # More time for premium users

    # Base conversion probabilities by marketing source
    base_conversion_prob = {
        'Referral': 0.5,  # Higher likelihood to convert
        'Organic': 0.4,
        'Paid Ads': 0.2,
        'Email Campaign': 0.3
    }

    # Adjust the conversion probability based on marketing source
    conversion_prob = np.array([base_conversion_prob[source] for source in marketing_source])

    # Adding a threshold: More time spent and usage of premium features lead to higher conversion rates
    # Conversion probability increases with usage of premium features and higher time spent
    conversion_prob += 0.2 * premium_feature_use + 0.05 * time_spent
    conversion_prob = np.clip(conversion_prob, 0, 1)  # Ensure probabilities stay in [0, 1]

    # Generating conversion based on probabilities
    converted_to_paid = np.random.binomial(1, conversion_prob)

    # Creating DataFrame
    data = pd.DataFrame({
        'user_id': np.arange(1, n_users + 1),
        'usage_of_premium_feature': map(lambda x: True if x==1 else False, premium_feature_use),
        'marketing_source': marketing_source,
        'time_spent_in_hours': np.round(time_spent, 2),
        'converted_to_paid_in_7_days': map(lambda x: True if x==1 else False, converted_to_paid)
    })

    # Displaying the first few rows of the synthetic data
    return data
```
