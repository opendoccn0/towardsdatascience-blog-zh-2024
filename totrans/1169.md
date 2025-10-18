# 要关心，还是不关心：使用 XmR 图表在指标中区分信号和噪声

> 原文：[`towardsdatascience.com/to-care-or-not-to-care-using-xmr-charts-to-differentiate-signals-from-noise-in-metrics-91f6980dd8e6`](https://towardsdatascience.com/to-care-or-not-to-care-using-xmr-charts-to-differentiate-signals-from-noise-in-metrics-91f6980dd8e6)

在一个数据驱动的组织中，跟踪指标对于做出良好的商业决策至关重要。当你只需要关注几个关键指标时，审查过程通常很简单。但随着公司的发展，指标的数目和复杂性也在增加，这使得事情变得更具挑战性。

![由 Félix Prado 在 Unsplash 上的照片](img/d5dd252a78d7aa9fa6a9b24c3a46036a.png)

由[Félix Prado](https://unsplash.com/@fprado?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

你是否曾遇到过某个特定周指标激增，让你质疑其重要性的情况？或者当突然下降让你想知道这是否值得担心？区分真实趋势和随机噪声并不总是那么容易

> **还不是 Medium 会员？使用这个[友链](https://towardsdatascience.com/to-care-or-not-to-care-using-xmr-charts-to-differentiate-signals-from-noise-in-metrics-91f6980dd8e6?sk=bc05996e409f0676dc74ff52b0967eb9)继续阅读文章。**

这就是 XmR 图表（个体和移动范围图表）发挥作用的地方。这些图表在发现模式和变化方面极其有用，帮助数据分析师和利益相关者快速确定哪些变化真正值得深入挖掘。

## 什么是 XmR 图表？

XmR 图表，简称“个体（X）和移动范围（mR）”，是统计过程控制（SPC）中使用的强大工具。除了 XmR 之外，还有其他几种控制图，每种都适合不同类型的数据。XmR 图表非常适合连续数据，而对于离散数据，则更合适的图表是*p 图*、*u 图*和*c 图* [1]。

下面是一个完整的 XmR 图表示例，我们将从头开始创建它。正如其名所示，该图表由两个主要部分组成。

![图 1. 一个完整的 XmR 图表。（由作者创建）](img/80352533c68a123e107db8767f7b3bc8.png)

图 1. 一个完整的 XmR 图表。（由作者创建）

首先是**个体（X）图表**。这个图表显示了随时间变化的数据点，包括**平均值（均值）**、**上控制限和下控制限**。这些控制限是基于过程的自然变异性计算的，帮助我们确定何时一个数据点超出正常变化范围。

第二个组成部分，**移动范围（mR）图**，跟踪连续数据点之间的范围，监控过程随时间的变化。通过检查连续点之间的差异，mR 图可以揭示过程稳定性的变化，表明可能需要进一步调查的问题。

## 让我们创建一个 XmR 图！

想象一下，你是一家在线平台公司的数据分析师，比如一个电子商务网站。在每周的业务审查会议上，一位业务所有者提到她注意到社交媒体上关于客户服务如何缓慢响应平台用户问题的投诉激增。

为了验证这些担忧，你决定绘制过去 90 天的每日平均响应时间。结果看起来像这样：

> ***免责声明：**本文中使用的 dataset 完全由 Python 代码生成，以及所有从头到尾的步骤。您可以在本文底部找到完整的代码。*

![图 2. 每日平均响应时间。（由作者创建）](img/54a0b3e44602430c7c8ba1305001e747.png)

图 2. 每日平均响应时间。（由作者创建）

虽然我们可以通过目测图表发现明显的增加和峰值，但我们仍然缺乏数学基础来确定这究竟是一个问题，还是只是响应时间中的自然变化。

为了清楚地区分实际信号和随机噪声，我们将创建一个 XmR 图。

### 第 1 步：计算移动范围

创建 XmR 图的第一步是计算数据连续值之间差异的幅度[1]。从我们之前收集的数据中，我们得到第一天平均响应时间为 21.25 分钟，第二天为 31.71 分钟。因此，第一天和第二天之间的差异为 10.46 分钟。

由于我们只需要差异的幅度，我们可以通过去掉任何负号来得到绝对值。

```py
 day      value         mr
0    1  21.251173          -
1    2  31.713402  10.462229
2    3  35.765179   4.051777
3    4  28.737820   7.027359
4    5  34.906604   6.168784
```

现在，我们有两个图表：一个用于实际数据（个体/X）和另一个用于每日平均响应时间的移动范围（mR）。

![图 3. 第 1 步：计算移动范围。（由作者创建）](img/edd61db24e834e51c397a63947a79768.png)

图 3. 第 1 步：计算移动范围。（由作者创建）

### 第 2 步：找到实际数据和移动范围的平均值

下一步是获取每个图表的平均值（均值）。对于 X 图，我们表示为`mean(X)`，对于 mR 图，我们表示为`mean(mR)`。

这里没有什么特别之处，我们可以像往常一样计算平均值，得到的结果是`mean(X)` = 32.02 和`mean(mR)` = 5.91。这意味着平均而言，每日响应时间约为 32.04 分钟，日间变化大约为 7.17 分钟。

我们将保留这些值以进行下一步操作，但在继续之前，让我们将它们作为 X 图和 mR 图的*中心线*（CL）进行绘制。

![图 4. 步骤 2：计算 X 和 mR 的均值图。(作者创作)](img/41687d52efde29e5689da371c2897f18.png)

图 4. 步骤 2：计算 X 和 mR 的均值图。(作者创作)

### 步骤 3：计算控制限

最后一步，也是使 XmR 图表独特的步骤，是计算控制限。之前我提到，这些限制帮助我们确定数据何时处于正常变异范围内。但我们如何计算这些线？

如 Cedric Chin 所述[[2](https://xmrit.com/articles/plot-xmr-chart-instructions/#where-do-the-scaling-constants-come-from)]，控制限**估计**了均值线周围三个标准差。然而，我们不是使用传统的标准差公式，而是使用移动极差方法。这种方法对大值不太敏感，尤其是在数据不均匀时。

标准差（或连续偏差）的估计值可以通过将 mR 的均值除以常数 1.128 来计算。这就是为什么我们需要在得到控制限之前计算 mR 和 mR 的均值。我不会深入探讨这个常数的详细推导，但如果你对它感兴趣，Kenith Grey [[3](https://r-bar.net/xmr-control-chart-tutorial-examples/#Control_Constant)]有一篇出色的文章，解释并模拟了如何推导出这个神奇常数。

由于我们将连续偏差乘以 3，你可以在许多资料中找到控制限的公式通过使用常数 2.66 简化，该常数是从 3 除以 1.128 得到的。因此，控制限的公式是：

+   UCL = X 的均值 + (2.66 * mR 的均值)

+   LCL = X 的均值 – (2.66 * mR 的均值)

在我们的例子中，UCL（上限控制限）= 32.02 + (2.66 * 5.91) = 47.75 分钟，LCL（下限控制限）= 32.042 – (2.66 * 5.91) = 16.29 分钟。

这里的解释是，任何落在 LCL 和 UCL 之间的每日平均响应时间都被认为是正常的，并且可能是随机噪声。

虽然我们有 X 图的上下控制限，但对于 mR 图，我们只需要上限，可以通过将 mR 的均值乘以常数 3.268 来计算。在我们的例子中，mR 图的上限是 19.32。

最后，我们可以绘制这些控制线，并将完整的 XmR 图表可视化，如下所示

![图 5. 步骤 3：计算控制限。(作者创作)](img/80352533c68a123e107db8767f7b3bc8.png)

图 5. 步骤 3：计算控制限。(作者创作)

### 图表告诉我们什么？

现在我们已经成功生成了完整的 XmR 图表，让我们回到最初客户关于响应时间慢的问题。

XmR 图表清楚地显示，确实有一些日子，每日平均响应时间超过了上限控制限（UCL）。这些数据点被认为是异常的。

+   **第一次峰值（第 11 天）**：图表显示在第 11 天有一个显著的峰值，当日的平均响应时间远高于 UCL。mR 图也确认这一变化是不寻常的，有两个连续的数据点超过了 UCL。这可能表明一个特定事件，如系统故障，导致响应时间显著延迟。需要进一步与团队调查以确认这一天的具体情况。

+   **一致性问题（第 75、77 和 79 天）**：在第 75、77 和 79 天出现了另一种异常模式，数据点高于 UCL。这里的不同之处在于，这一时期周围的日子（从第 70 天到第 80 天）也显示出高于正常值的数据，接近 UCL。这表明存在持续的问题，可能是由于平台流量增加，超出了客户支持团队的处理能力，导致响应时间变慢。

这个场景说明了 XmR 图如何指导我们在数据中识别出具体的问题点，帮助我们集中调查。没有 XmR 图，我们可能只能猜测问题发生的地方，导致讨论和解决方案效率低下。

## 一些注意事项

虽然 XmR 图确实是一个简单而强大的工具，但在使用它时需要考虑一些重要的因素。在本节中，我将分享文献和个人经验中的见解。

### *连续值需要逻辑上可比较*

在创建 XmR 图时需要考虑的一个重要原则，如 Wheeler 在[4]中解释的，“*连续值需要逻辑上可比较*”。在所引用的手稿中，Wheeler 解释了当违反此规则时，XmR 图将错过我们应该得到的信号。

返回到我们的案例研究：假设在分析 XmR 图并确定响应时间超出正常方差的时间段后，利益相关者决定增加代理人数并改进系统。预期这些变化将导致每日平均响应时间的下降。

![图 6.系统增强前后的每日平均响应时间图 (由作者创建)](img/3da34a81661ee0369b813bd173fa2fed.png)

图 6.系统增强前后的每日平均响应时间图 *(由作者创建)*

项目开始后的第三十天，我们需要评估我们是否在满足初始期望的轨道上。为了评估进度，绘制总共 90 天的每日平均响应时间图；在启动前 60 天和启动后 30 天。

由于第 60 天前后的每日平均值由于代理人数和系统改进的变化而无法直接比较，因此使用仅到第 60 天的数据进行计算平均值和控制限是很重要的。这种方法确保控制限反映了启动前的条件，为比较提供了有效的基线。

![图 7.系统增强前的 XmR 图表基线。（作者创作）](img/42766ea392556b8350520623b7da22c0.png)

图 7.系统增强前的 XmR 图表基线。（作者创作）

我们观察到，在计算 X 图表的平均值时，使用截至第 60 天的数据，平均值为 29.54，下控制限（LCL）为 15.30，上控制限（UCL）为 43.79。

使用这些值，我们可以看到项目开始后的大部分每日平均值都低于中心线，并接近 LCL。这种趋势符合我们的预期，表明项目正在朝着正确的方向前进。

### 条件简化

在我常规使用 XmR 图表时，我经常将其作为每周业务审查（WBR）的辅助工具。在准备 WBR 数据的同时，我为各种指标撰写叙述。利益相关者感兴趣的关键方面是周与周（WoW）的比较。

在展示最新一周的实际数字和 WoW（或月度比较，MoM）之后，我使用 XmR 图表来确定变化是否属于正常业务波动，或者是否需要进一步讨论。这种方法有助于防止对指标正常波动的过度反应。

考虑到 WBR 中讨论的指标范围，XmR 图表有助于筛选出哪些指标需要更深入的探究。为了使演示简单明了，确保信息清晰，我更喜欢只展示 XmR 图表的 X 图表部分，而仅使用 mR 图表进行计算。这种方法可以防止信息过载，使审查过程简单且专注。

虽然我同意 Wheeler [4] 关于 mR 图表对详细分析的重要性（正如我在上述场景中展示的那样），但我发现，根据演示的目标，仅关注 X 图表可以有效地传达必要的见解，而不会使非技术利益相关者感到不知所措。

## 结论

在本文中，我们展示了 XmR 图表如何成为分析和解释数据的有价值工具，特别是在过程控制和业务审查的背景下。我们详细介绍了创建 XmR 图表的步骤，从计算移动范围和平均值到建立控制限，并展示了它们在监控变化和避免对正常变化的过度反应中的实际应用。

通过在每周业务审查中使用 XmR 图表，您可以有效地区分显著趋势和随机波动，从而做出更明智的决策。我们还讨论了在演示中保持简单的重要性，强调专注于 X 图表可以保持观众的参与，而不会因过多信息而使他们感到不知所措。

最终，虽然完整的 XmR 图提供了深入分析的综合视角，但呈现简化版本确保了清晰性和在向利益相关者传达关键见解方面的有效性。在全面分析和清晰、可操作见解之间取得平衡对于推动持续改进和做出数据驱动决策至关重要。

* * *

**在[Medium](https://miqbalrp.medium.com/)上关注我，了解更多关于数据和数据分析的见解，或在[LinkedIn](https://www.linkedin.com/in/miqbalrp/)上找到我。**

**👏 如果您觉得这篇文章有帮助，请给我点赞以支持我！👏**

**参见我的其他近期文章：**

> [**从关键词到见解：使用 OpenAI API 提取和分类短文本数据**](https://miqbalrp.medium.com/from-keywords-to-insights-extracting-and-classifying-short-text-data-with-openai-api-9af0fb7591d0)
> 
> [**在 Python 中探索 Auto ARIMA 进行多重时间序列预测**](https://miqbalrp.medium.com/exploring-autoarima-in-python-for-multiple-time-series-forecasting-2f3004ba5a49)

* * *

## 参考文献

[1] Mohammed, Abdulhussein Mohammed, P Worthington, and William H. Woodall. "绘制基本控制图：医疗保健从业人员的教程笔记." *质量与安全在医疗保健中*, 第 17 卷，第 2 期，2008 年，第 137–145 页。

[2] Cedric Chin. "如何绘制 XmR 图". [`xmrit.com/articles/plot-xmr-chart-instructions/#where-do-the-scaling-constants-come-from`](https://xmrit.com/articles/plot-xmr-chart-instructions/#where-do-the-scaling-constants-come-from) (访问日期：2024 年 9 月 1 日).

[3] Kenit Gray. "XmR 控制常数 – 1.128". [`r-bar.net/xmr-control-chart-tutorial-examples/#Control_Constant`](https://r-bar.net/xmr-control-chart-tutorial-examples/#Control_Constant) (访问日期：2024 年 9 月 1 日).

[4] Donald J. Wheeler. "XmR 图为何有效？". *质量日报每日，2012 年 12 月 3 日*. [`www.spcpress.com/pdf/DJW250.pdf`](https://www.spcpress.com/pdf/DJW250.pdf) (访问日期：2024 年 9 月 1 日)

## Python 完整代码

```py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

def generate_response_time_data(
    days = 90,
    days_start_increase = 40,
    days_end_increase = 50,
    baseline_response_time = 30,
    gradual_increase = 10,
    standard_deviation = 5,
    outlier_day = 45,
    outlier_increase = 25,
    random_seed = 20
):
    np.random.seed(random_seed)
    trend = np.zeros(days)
    trend[days_start_increase:days_end_increase] += np.linspace(0,gradual_increase, days_end_increase-days_start_increase)  
    noise = np.random.normal(0, standard_deviation, days)
    response_time = baseline_response_time + trend + noise
    response_time[outlier_day] += outlier_increase 

    data = pd.DataFrame({
        'day': np.arange(1, days + 1),
        'value': response_time
    })

    return data

color_dict = {
    'blue': '#1f77b4',
    'red': '#d62728',
    'green': '#2ca02c',
    'brown': '#8c564b',
    'cyan': '#17becf'
}

def plot_observations(axis, x_data, y_data, color):
    axis.plot(x_data, y_data, marker='o', linestyle='-', color=color)

def plot_hline_with_label(axis, x_value, y_value, color, label):
    axis.axhline(y=y_value, color=color, linestyle='--', label=label)
    axis.text(x_value + 4, y_value, label, color=color, va='center', ha='left', backgroundcolor='white', bbox=dict(facecolor='white', edgecolor=color, boxstyle='round,pad=0.3'))

def plot_vline_with_label(axis, x_value, y_value, color, label):
    axis.axvline(x=x_value, color=color, linestyle='--', label=label)
    axis.text(x_value+0.5, y_value, label, color=color, va='center', ha='left', backgroundcolor='white', bbox=dict(facecolor='white', edgecolor=color, boxstyle='round,pad=0.3'))

def plot_label_for_signal(axis, data, x_value, y_value, UCL, LCL):
    for i in range(len(data)):
        if (data[y_value][i]>UCL) or (data[y_value][i]<LCL):
            axis.text(data[x_value][i], data[y_value][i], f"({data[x_value][i]:.0f}, {data[y_value][i]:.0f})", ha='left', va='center')

def set_title_and_axis_label(axis, title, y_label, x_label):
    axis.set_title(title)
    axis.set_ylabel(y_label)
    axis.set_xlabel(x_label)

data = generate_response_time_data(
    days = 90,
    days_start_increase = 60,
    days_end_increase = 80,
    baseline_response_time = 30,
    gradual_increase = 20,
    standard_deviation = 5,
    outlier_day = 10,
    outlier_increase = 30,
    random_seed = 100
)

data['mr'] = data['value'].diff().abs()
X_bar = data['value'].mean()
R_bar = data['mr'].mean()
UCL_X = X_bar + 2.66 * R_bar
LCL_X = X_bar - 2.66 * R_bar
UCL_mR = 3.267 * R_bar 

fig, ax = plt.subplots(2, 1, figsize=(12, 8), gridspec_kw={'height_ratios': [3, 1]}, sharex=True)

# Plot the X chart
plot_observations(ax[0], data['day'], data['value'], color_dict['blue'])
plot_hline_with_label(ax[0], len(data), X_bar, color_dict['green'], f'Mean: {X_bar:.2f}')
plot_hline_with_label(ax[0], len(data), UCL_X, color_dict['red'], f'UCL: {UCL_X:.2f}')
plot_hline_with_label(ax[0], len(data), LCL_X, color_dict['red'], f'LCL: {LCL_X:.2f}')
set_title_and_axis_label(ax[0], 'X Chart: Daily Average Response Time', 'Response Time (minutes)', '')

# Plot the mR chart
plot_observations(ax[1], data['day'], data['mr'], color_dict['blue'])
plot_hline_with_label(ax[1], len(data), R_bar, color_dict['green'], f'Mean: {R_bar:.2f}')
plot_hline_with_label(ax[1], len(data), UCL_mR, color_dict['red'], f'UCL: {UCL_mR:.2f}')
set_title_and_axis_label(ax[1], 'mR Chart: Moving Range of Daily Average Response Time', 'Moving Range (minutes)', 'Day')

plt.tight_layout()
plt.show()
```
