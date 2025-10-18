# 时间序列的基线模型

> 原文：[`towardsdatascience.com/baseline-models-in-time-series-c76d44a826b3`](https://towardsdatascience.com/baseline-models-in-time-series-c76d44a826b3)

如何：时间序列的基线模型

![由 Zetong Li 在 Unsplash 上的照片](img/210950f04c274a255f1a71d29a8909e9.png)

由[Zetong Li](https://unsplash.com/@zetong?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

所以你已经收集了数据。你已经概述了业务案例，决定了一个候选模型（例如，随机森林），设置了你的开发环境，你的手已经在键盘上。你准备好构建和训练你的时间序列模型了。

等一下——不要现在就开始。在你训练和测试你的随机森林模型之前，你应该**首先训练一个基线模型**。

# 什么是基线模型？

**基线模型**是一个简单的模型，用于创建一个基准，或一个参考点，你将在其基础上构建你的最终、更复杂的机器学习模型。

数据科学家创建基线模型是因为：

+   基线模型可以给你一个关于更复杂模型将如何表现的好主意。

+   如果基线模型表现不佳，这可能是一个需要解决的数据质量问题的迹象。

+   如果基线模型的表现优于最终模型，这可能表明该算法、特征、超参数或其他数据预处理存在问题。

+   如果基线和复杂模型的表现差不多，这可能表明复杂模型需要更多的微调（在特征、架构或超参数上）。这也可能表明不需要更复杂的模型，一个简单的模型就足够了。

通常，基线模型是一个**统计模型**，例如移动平均模型。或者，它是目标模型的一个更简单的版本——例如，如果你将训练一个随机森林模型，你可以首先训练一个决策树模型作为基线。

## 时间序列的基线模型

对于时间序列数据，有几个流行的基线模型选项我想与你分享。这两个都工作得很好，因为它们假设数据的时序顺序，并根据数据的模式进行预测。

### 原始预测

原始预测是最简单的——它假设下一个值将与前一个值相同。

假设你正在构建一个试图预测天气的模型。我将假设你已经加载了一个包含至少以下 2 个列的数据框 df：“日期”和“温度 F”。要在 Python 中实现这一点，首先分离出你的时间戳和目标变量，然后进行训练/测试拆分。

```py
import numpy as np 

# define the split index
split_time = 1000

# separate the target array and 
# the time/date array
series = np.array(df['TemperatureF'])
time = np.array(df['Date'])

# train test split
time_train = time[:split_time]
time_test = time[split_time:]

series_train = series[:split_time]
series_test = series[split_time:]
```

现在你已经准备好了数据，你可以计算原始预测。

```py
# the naive forecast simply shifts the series by 1 
naive_fcst = series[split_time - 1: -1]
```

为了可视化结果并查看原始预测在测试集上的表现，你可以使用 plotly 图形对象：

```py
import plotly.graph_objects as go

fig = go.Figure([
        go.Scatter(x=time_test, y=series_test, text='true', name='true'),
        go.Scatter(x=time_test, y=naive_fcst, text='pred', name='pred'),
    ])

fig.show()
```

这里是我的结果：

![天气预报的简单方法。图片由作者提供](img/4b6e233f612e8a5b455d84617ffece94.png)

天气预报的简单方法。图片由作者提供

最后一步是计算你将用于基准测试的指标。你选择的指标将取决于你的特定问题，但以下是计算均方误差（MSE）和均方根误差（RMSE）的方法：

```py
from sklearn.metrics import mean_squared_error

mse = mean_squared_error(series_test,naive_fcst)
rmse = mean_squared_error(series_test,naive_fcst,squared=False)

print("MSE:", mse)
print("RMSE:", rmse)
```

### 移动平均预测

移动平均（MA）基线模型预测下一个数据点是最后 n 个数据点的平均值。n 的值由你决定——一些常见的移动平均包括 30 天 MA、60、90 和 180。这也取决于你的具体用例和领域。在股市中，一些常用的 MA 包括 21、50、100 和 200。此外，如果你知道你将使用最终模型预测未来 30 天，你可能想使用 30 天 MA 来测试你的基线。

一定要研究针对你特定问题和目标结果通常使用的移动平均。

在 Python 中实现此功能时，保持与之前相同的数据结构（时间和序列），并执行以下操作。

首先，为整个数据集创建预测。

```py
# Initialize a list
forecast = []
window_size = 30

# Compute the moving average based on the window size
for time in range(len(series) - window_size):
    forecast.append(series[time:time + window_size].mean())

# Convert to a numpy array
forecast = np.array(forecast)
```

接下来，从移动平均预测中分离出测试集。你将通过移动窗口大小来调整预测数组，以便与原始测试集匹配。

```py
moving_avg = forecast[split_time - window_size:]
```

按照你之前的方法进行，并绘制你的结果。

```py
fig = go.Figure([
        go.Scatter(x=time_test, y=series_test, text='true', name='true'),
        go.Scatter(x=time_test, y=moving_avg, text='pred', name='pred'),
    ])

fig.show()
```

它应该看起来像这样，其中移动平均是实际数据的平滑版本，但仍然遵循总体趋势。这也会根据你的窗口大小而变化。

![移动平均预测。图片由作者提供](img/57bb780fcc54b582f5557315d7b0b3d3.png)

移动平均预测。图片由作者提供

要获取误差度量，过程与之前相同，只是使用 moving_avg 数组。

```py
mse = mean_squared_error(series_test, moving_avg)
rmse = mean_squared_error(series_test,moving_avg,squared=False)

print("MSE:", mse)
print("RMSE:", rmse)
```

## 警告 + 结论

虽然我使用了“预测”这个词，但请注意，我实际上并没有预测到未来。由于我进行了训练集和测试集的划分，当在测试集上进行预测时，我已经有了每个步骤的先前值。如果你试图预测未来 30 天，真正的简单预测将假设接下来的 30 天与最后一天或最后数据点相同。这将导致预测线呈水平。对于移动平均也是如此。因此，这些技术对于实际预测长期时间并不是最佳选择。然而，它们仍然是建立基线和基准测试最终模型可能表现的工具。

基线模型提供了一种很好的方法来验证你的代码以及估计最终模型在数据集上可靠预测的能力。它们可以帮助你检测数据错误，并有助于最终模型选择过程。下次你处理时间序列数据时，请确保首先运行基线。
