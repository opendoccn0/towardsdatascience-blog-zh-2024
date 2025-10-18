# 时间序列 – 从分析过去到预测未来

> 原文：[`towardsdatascience.com/time-series-from-analyzing-the-past-to-predicting-the-future-249ab99ec52d`](https://towardsdatascience.com/time-series-from-analyzing-the-past-to-predicting-the-future-249ab99ec52d)

如果你感兴趣的是对未来结果进行预测，时间序列就是你所需要的工具。时间序列数据是一系列在特定时间间隔内记录的观察值，例如每小时天气报告，或每日库存和销售报告。时间序列为我们提供了理解历史数据并使用它们来更确定地预测未来的工具。例如，我非常感谢那些通过时间序列研究创建天气预测应用的科学工作者，以及像亚马逊这样的企业，它们依赖销售预测来更好地管理库存，以便我能够尽快收到我的亚马逊订单！

虽然网上确实有很多时间序列教程，但我仍然决定写这篇帖子，原因如下：

1.  **构建基础：** 我们不会假设读者对时间序列熟悉，我们将更深入地介绍与时间序列相关的基础概念，以便更好地理解主题并跟随。

1.  **构建广度：** 一旦读者熟悉了欣赏时间序列所需的基础知识，我们就介绍 10 种不同的时间序列预测方法，这些方法可以在各种场景中使用。

1.  **组织：** 阅读关于以 10 种不同方式做同样事情的内容可能会变得乏味。为了更好地跟随帖子的流程，模型被分类，并且随着我们向前推进变得越来越复杂，从单变量和多变量统计模型开始，然后转向机器学习和深度学习方法。

1.  **代码：** 模型是用 Python 实现的，并通过可视化来为读者提供使用模型和查看结果的动手经验。

1.  **参考表：** 最后的贡献，但绝对不是最不重要的，是我准备并包含在这段之后的比较表。一旦你阅读完这篇帖子，你会熟悉这些模型，但我们都会忘记细节。这个表格的目的是作为一个参考，你可以在未来回到这里找到适合你用例的正确模型。

![时间序列方法 - 比较概述](img/fc76857157c009dd501748fdfde48d22.png)

时间序列方法 – 比较概述

介绍完毕后，让我们开始吧！

* * *

## 1. 时间序列基础

在进入预测之前，这确实是时间序列中有趣的部分，我们需要覆盖一些概念来更好地理解这个领域，如下：

+   **趋势**：与我们在日常对话中使用“趋势”的方式类似，在时间序列的背景下，趋势也指的是数据随时间的变化方向增加或减少。例如，如果我们每年记录一个人的身高从 3 岁到 18 岁，我们将在数据中看到整体上升的趋势。如果我们继续记录到，比如说 50 岁，我们将会看到增长或上升的趋势持续到一定年龄，然后增长放缓并最终停止，身高几乎变得平坦。这些都是时间序列中的趋势的例子。

+   **季节性**：正如其名所示，指的是在特定时间段内数据中的规律性模式。例如，如果我们查看过去 10 年西雅图每月的天气数据，我们将看到温度在春季和夏季倾向于上升，然后在秋季和冬季月份下降，这是每年重复的——这就是季节性。

+   **周期性**：这与季节性类似，但它不会按照固定的日程发生。例如，经济商业周期不会遵循并重复一个常规的时间线，这使得它们更难以预测。

+   **噪声**：噪声或残差代表不规则波动，它们没有遵循任何模式。对于更倾向于统计学的读者来说，噪声是数据中的随机变化，这使得预测变得具有挑战性。例如，由于一天的促销活动导致的销售数据的突然激增被认为是噪声。我们通常从数据中移除噪声，以便更好地理解潜在的规律。

现在我们已经涵盖了基本概念，让我们通过下面的代码块可视化一些内容，以便更好地理解。我在代码块中添加了注释，以便更容易跟随。

```py
# import libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.tsa.seasonal import seasonal_decompose

# create a synthetic dataset
dates = pd.date_range(start='2000-01-01', periods=240, freq='M')
trend = np.linspace(10, 50, 240)
seasonal = 10 * np.sin(2 * np.pi * dates.month / 12)
noise = np.random.normal(0, 2, 240)

# combine components to create the synthetic time series
data = trend + seasonal + noise
df = pd.DataFrame({'value': data}, index=dates)

# cecompose time series
result = seasonal_decompose(df['value'], model='additive', period=12)

# visualize
plt.figure(figsize=(14, 10))

# original time series
plt.subplot(4, 1, 1)
plt.plot(df['value'], label='Original Time Series')
plt.legend(loc='upper left')
plt.title('Original Time Series')

# trend
plt.subplot(4, 1, 2)
plt.plot(result.trend, label='Trend', color='green')
plt.legend(loc='upper left')
plt.title('Trend')

# seasonality
plt.subplot(4, 1, 3)
plt.plot(result.seasonal, label='Seasonality', color='orange')
plt.legend(loc='upper left')
plt.title('Seasonality')

# residual/noise
plt.subplot(4, 1, 4)
plt.plot(result.resid, label='Residuals (Noise)', color='red')
plt.legend(loc='upper left')
plt.title('Residuals (Noise)')

plt.tight_layout()
plt.show()
```

结果：

![时间序列 - 分解](img/4ece761fdc365f131847c2c85b796e15.png)

时间序列 – 分解

从顶部开始，第一张图展示了我们为这个练习创建的整体时间序列。这张图包含了趋势、季节性和残差（噪声）的所有组合成分。在蓝色的“原始时间序列”图中，我们可以看到整个序列呈现出上升趋势，这在名为“趋势”的绿色第二张图中得到了证实。回顾一下蓝色的“原始时间序列”的第一张图，我们也可以看出序列存在季节性，这在黄色的“季节性”图中得到了证实。最后，底部的红色图表展示了“噪声”或“残差”。

这是一个简单的例子，我们可以清楚地看出数据中存在明显的趋势和季节性，但如果我们不能轻易地看出数据中发生了什么？这把我们带到了文章的下一部分，我将称之为探索性数据分析，在那里我们可以探索数据以提取潜在的规律。

* * *

## 2. 时间序列中的探索性数据分析

在时间序列的背景下进行探索性数据分析是分析数据集以揭示趋势、季节性和周期性成分等特征的过程。记住，理解时间序列的目标是做出更好的预测，而探索性数据分析是实现这一目标的一个基本步骤。以下我将介绍在探索性数据分析中用于时间序列的一些最常用的方法：

+   **时间序列分解：**正如其名所示，这种方法将时间序列分解为其趋势、季节性和残差/噪声的组成部分。实际上，我们在上面的例子中已经遇到过这种情况——我在上面的例子中使用了“statsmodels”库来分解时间序列。分解时间序列有两种方式——一种称为“加法”，另一种称为“乘法”。***加法模型***假设时间序列的组成部分是相加的（即*时间序列的值 = 趋势 + 季节性 + 残差*），而***乘法模型***假设组成部分是相乘的（即*时间序列的值 = 趋势 * 季节性 * 残差*）。一般来说，如果季节性波动的幅度在时间上保持大致不变，我们使用“加法”模型；如果季节性波动的幅度与趋势成比例变化，我们使用“乘法”模型。可视化可以帮助确定采用哪种方法，在实践中，有时我们只是使用两种方法来查看哪种分解更适合时间序列，所以不要害羞去尝试两种方法。

+   **平稳性：**这是在阅读时间序列时经常遇到的另一个常用词，因为许多时间序列预测模型都假设时间序列是平稳的。平稳性意味着时间序列的统计特性，如均值、方差和自协方差，在时间上保持不变。尽管定义无形，但有一些简单的测试可以执行以确定时间序列是否平稳，例如增加迪基-富勒（ADF）测试。如果一个数据集被确定为非平稳的，那么有可用的转换方法使其变得平稳。

+   **自相关和偏自相关：** 记住，我们的目标是使用时间序列来做出更好的预测，因此数据点之间的相关性可能是有帮助的。自相关是衡量时间序列与其先前数据点（即滞后值）之间相关性的指标，这表明在给定的时间滞后下，当前值与过去值之间的关系。一个直观的例子是，今天的温度受到昨天温度的影响，这是今天温度的滞后值。偏自相关做同样的事情，但控制了更短的滞后。例如，如果我们决定忽略两个过去的条目，只看到当前条目与第三个过去条目之间的相关性，那么这就是偏相关（因为我们跳过了两个过去的条目）。

还有其他进行探索性分析的方法，例如异常值检测、数据可视化和特征分析，但在此篇文章中，我们只依赖于上述最常用的主题。

我们已经讨论了很多关于预测以及如何改进预测的方法，所以在下一节中，我们将讨论各种时间序列预测方法！

* * *

## 3. 时间序列预测方法

时间序列预测是统计学和数据科学的一个广泛领域，因此将这些方法分组并更密切地研究它们更容易。我将根据它们的底层架构来分解这些方法，然后我们将更深入地研究每种方法，并实现示例以更好地理解它们。以下是对方法的分解，编号对应于文章的子节，以便您可以跳转到特定的方法——例如，如果您想了解更多关于长短期记忆（LSTM）的信息，只需跳转到本节的子节 4.1，即 3.4.1。

**1. 单变量统计方法** 1.1. 简单指数平滑 1.2. 霍尔特线性趋势 1.3. 霍尔特-温特斯季节性 1.4. 自回归积分移动平均（ARIMA） 1.5. 季节性自回归积分移动平均（SARIMA） **2. 多变量统计方法** 2.1. 向量自回归（VAR） **3. 机器学习方法** 3.1. 随机森林 3.2. 极速梯度提升（XGBoost） **4. 深度学习方法** 4.1. 长短期记忆（LSTM） 4.2. 门控循环单元（GRU）

* * *

### 3.1. 单变量统计方法

这些是仅考虑单个变量来描述数据集中潜在模式的统计方法，因此被称为单变量。在本篇文章中，我们将介绍两种在时间序列预测中常用的单变量方法，即（1）指数平滑和（2）自回归积分移动平均（ARIMA）模型。

### 3.1.1. 指数平滑

这些方法通过为过去的观测值分配指数递减的权重来预测时间序列中的未来值。让我们来介绍三种最常见的指数平滑方法：

1.  **简单指数平滑（SES）**主要适用于没有趋势或季节性的时间序列数据。

1.  **Holt 的线性趋势**，正如其名所示，适用于具有线性趋势的时间序列数据。

1.  **Holt-Winters 季节性**方法适用于具有趋势和季节性的时间序列数据集。

如您所见，在上述三种方法中，我们应该能够选择合适的方案。以下表格中包含了这些方法的总结，供我们未来参考。

![指数平滑模型比较](img/fb83bbea95d42c4cb684678b60cb4503.png)

指数平滑模型比较

让我们通过一个例子来更好地理解这一点。

```py
# import libraries
import pandas as pd
import numpy as np
from statsmodels.tsa.holtwinters import SimpleExpSmoothing, ExponentialSmoothing
import matplotlib.pyplot as plt

# random data set
data = np.random.rand(100)
df = pd.DataFrame(data, columns=["Value"])

# visualize
plt.plot(df['Value'])
plt.show()
```

结果：

![随机生成时间序列的可视化](img/d0be1b96850064c3719741642433b80c.png)

随机生成时间序列的可视化

我创建了上面的随机数据集，并且通过它的可视化，我们可以看出其中可能存在一些季节性和/或趋势。由于我们怀疑这一点，我们将使用 Holt-Winters 季节性方法进行一些预测。

```py
# assuming seasonality, adjust the frequency
season_length = 12  # this results in something like monthly data with yearly seasonality

# fit Holt-Winters Seasonal model
model = ExponentialSmoothing(df['Value'], trend='add', seasonal='add', seasonal_periods=season_length)
fit = model.fit()

# forecast the next 12 points (one full season)
forecast = fit.forecast(12)

# visualize
plt.plot(df['Value'], label='Original Data')
plt.plot(np.arange(len(df), len(df) + 12), forecast, label='Forecast', color='red')
plt.legend()
plt.show()
```

结果：

![原始和预测结果 - Holt-Winters 季节性模型](img/fc8927ea828fcfc4c7aabb162affaf41.png)

原始和预测结果 – Holt-Winters 季节性模型

它正在用红色生成一些预测值！很难判断这些是好是坏，我们稍后会讨论这个问题，但至少模式似乎遵循数据。让我们看看如果我们使用了，比如说 Holt 的线性趋势，会发生什么。我们知道这不是一个好的方法，因为它忽略了季节性，而我们的数据似乎显示出季节性的证据，因此我们预计预测结果会比之前的方法更差。让我们来找出答案！

```py
# fit Holt's Linear Trend model
model = ExponentialSmoothing(df['Value'], trend='add', seasonal=None)
fit = model.fit()

# forecast next 10 points
forecast = fit.forecast(10)

# visualize
plt.plot(df['Value'], label='Original Data')
plt.plot(np.arange(len(df), len(df) + 10), forecast, label='Forecast', color='red')
plt.legend()
plt.show()
```

结果：

![原始和预测结果 - Holt 线性趋势模型](img/f6cfd55c9d13c278e82c3f4b74fe4836.png)

原始和预测结果 – Holt 线性趋势模型

红色的预测看起来就像一条直线，这并不真正遵循图表中蓝色部分（我们的原始数据点）的相同模式。正如预期的那样，与 Holt-Winters 季节性方法相比，这是一个更差的预测，因为它忽略了季节性。

让我们接下来转向 ARIMA 模型，希望能得到更好的结果。

* * *

### 3.1.2\. ARIMA 模型

自回归积分移动平均（ARIMA）模型是一系列模型，可以捕捉各种时间序列模式，包括趋势和季节性，具体取决于所使用的模型类型。作为一个一般概述，**ARIMA**中的“AR”部分指的是自回归，意味着它将时间序列的当前值与过去值相关联。AR**I**MA 中的“I”部分代表积分，指的是差分，这使得时间序列平稳。然后，ARI**MA**中的“MA”部分代表移动平均，这意味着这些算法将误差项建模为过去不同时间点的误差项的线性组合。ARIMA 的另一种变体，考虑季节性效应的，称为季节性 ARIMA 或 SARIMA，正如其名称所示，当存在季节性时很有用。

我在下面的帖子中实现了 ARIMA 和 SARIMA，所以在这里我不会涉及它们，但我想至少在这篇帖子中提供它们的概述，因为它们是时间序列预测中最常用的模型之一。

> [**时间序列 – ARIMA vs. SARIMA vs. LSTM：动手教程**](https://towardsdatascience.com/time-series-arima-vs-sarima-vs-lstm-hands-on-tutorial-bd5630298da3)

现在我们已经涵盖了单变量模型，我们将转向用于预测时间序列的多变量模型。

* * *

### 3.2. 多元统计分析模型 – 向量自回归（VAR）

VAR 的定义听起来很复杂，但让我先解释一下，然后我们通过一个例子来更好地理解它。VAR 是一种统计模型，可以捕捉多个时间序列之间的线性相互依赖关系。涉及多个时间序列，这使得这是一个多元方法。VAR 本质上将每个变量建模为系统内自身和其他变量过去值的线性函数。鉴于这种方法，它是理解变量之间动态关系的一个优秀工具，因为它分析了每个变量如何受其自身滞后值和其他变量的滞后值的影响。

注意，从现在开始，我们将使用来自 UC Irvine 机器学习存储库的开源[空气质量数据集](https://archive.ics.uci.edu/dataset/360/air+quality)，该数据集在[CC BY 4.0 许可](https://archive.ics.uci.edu/dataset/360/air+quality)下可用。

为了定量衡量未来预测模型的性能，我们将使用均方根误差（RMSE）。RMSE 通过计算实际值与预测值之间平方距离的平均值的平方根来计算，公式如下。由于这是一个误差，我们希望最小化它，因此 RMSE 越低，预测结果与实际值越吻合，因此 RMSE 越低，预测模型越好。

![](img/57366cc98a6d7561c2a1b200ef6c40fa.png)

让我们实现 VAR 并查看预测结果。我在代码中添加了注释，以便更容易理解。

```py
# import libraries
import pandas as pd
from statsmodels.tsa.api import VAR
import matplotlib.pyplot as plt
from sklearn.metrics import mean_squared_error
import numpy as np

# load the dataset
file_path = './AirQualityUCI.csv'
data = pd.read_csv(file_path, delimiter=';')

# clean numeric columns
columns_to_clean = ['C6H6(GT)', 'T', 'RH', 'AH']

# replace commas with dots and convert them to numeric
for col in columns_to_clean:
    data[col] = data[col].str.replace(',', '.')
    data[col] = pd.to_numeric(data[col], errors='coerce')

# drop the unnamed columns and any rows with missing values
data_cleaned = data.drop(columns=['Unnamed: 15', 'Unnamed: 16']).dropna()

# convert 'Date' and 'Time' to a single DateTime index
data_cleaned['DateTime'] = pd.to_datetime(data['Date'] + ' ' + data['Time'], format='%d/%m/%Y %H.%M.%S')
data_cleaned = data_cleaned.set_index('DateTime')

# drop the 'Date' and 'Time' columns
data_cleaned = data_cleaned.drop(columns=['Date', 'Time'])

# ensure all columns are numeric
data_cleaned = data_cleaned.apply(pd.to_numeric, errors='coerce')

# drop rows with NaN
data_cleaned = data_cleaned.dropna()

# split the data (80% train, 20% test)
train_size = int(len(data_cleaned) * 0.8)
train_data = data_cleaned[:train_size]
test_data = data_cleaned[train_size:]

# fit VAR
model = VAR(train_data)
fitted_model = model.fit()

# forecast
lag_order = fitted_model.k_ar
forecast_steps = len(test_data)
forecast = fitted_model.forecast(train_data.values[-lag_order:], steps=forecast_steps)

# convert forecast into a dataframe for comparison with actuals
forecast_df = pd.DataFrame(forecast, index=test_data.index, columns=train_data.columns)

# evaluate
rmse = np.sqrt(mean_squared_error(test_data['NOx(GT)'], forecast_df['NOx(GT)']))
print(f'Root Mean Squared Error (RMSE): {rmse}')

# visualize
plt.figure(figsize=(12, 6))
plt.plot(test_data['NOx(GT)'], label='Actual')
plt.plot(forecast_df['NOx(GT)'], label='VAR Forecasted', linestyle='--')
plt.title('Actual vs Forecasted - VAR')
plt.xlabel('Date')
plt.ylabel('NOx')
plt.legend()
plt.show()
```

结果：

![原始和预测结果 - VAR 模型](img/bb03601c310352e4c8727c3712dc95e9.png)

原始和预测结果 – VAR 模型

在积极的一面，模型生成了一些预测，但在消极的一面，预测并不真正好。看起来模型无法识别潜在的规律。这里的目的是展示如何实现这种方法，而不是获得良好的性能。我们将实现其他模型，并看看我们是否能获得更好的性能。

为了获得更好的性能，我们将转向机器学习方法。

### 3.3\. 机器学习方法

当涉及到机器学习时，有许多方法可以帮助我们在时间序列中进行预测，包括各种回归和决策树方法，如随机森林和 XGBoost。

### 3.3.1\. 随机森林

随机森林是一种强大且非常流行的机器学习算法，它既用于回归任务，也用于分类任务。我们不需要深入了解这些模型的工作原理，但了解随机森林是基于集成学习理念的是很好的。在集成学习中，多个模型，如随机森林中的决策树，被组合起来以产生比单个模型更好的性能。既然我们已经熟悉了随机森林是什么，那么让我们为当前问题实现它。

我们将使用之前示例中的相同训练集和测试集，以便我们可以比较性能。

```py
# import libraries
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_squared_error
import matplotlib.pyplot as plt
import numpy as np

# create lagged features
def create_lagged_features(data, n_lags):
    lagged_data = data.copy()
    for i in range(1, n_lags + 1):
        lagged_data[f'NOx_lag_{i}'] = lagged_data['NOx(GT)'].shift(i)
    lagged_data = lagged_data.dropna()
    return lagged_data

n_lags = 3  

# apply lagged feature generation to both train and test data
train_data_lagged = create_lagged_features(train_data, n_lags)
test_data_lagged = create_lagged_features(test_data, n_lags)

# separate X and y
X_train = train_data_lagged.drop(columns=['NOx(GT)'])
y_train = train_data_lagged['NOx(GT)']

X_test = test_data_lagged.drop(columns=['NOx(GT)'])
y_test = test_data_lagged['NOx(GT)']

# train
rf_model = RandomForestRegressor(n_estimators=100, random_state=42)
rf_model.fit(X_train, y_train)

# forecast
y_pred = rf_model.predict(X_test)

# evaluate
rmse = np.sqrt(mean_squared_error(y_test, y_pred))
print(f'Root Mean Squared Error (RMSE): {rmse}')

# visualize
plt.figure(figsize=(12, 6))
plt.plot(y_test.index, y_test, label='Actual')
plt.plot(y_test.index, y_pred, label='Random Forest Forecasted', linestyle='--')
plt.title('Actual vs Forecasted - Random Forest')
plt.xlabel('Date')
plt.ylabel('NOx(GT)')
plt.legend()
plt.show()
```

结果：

![原始和预测结果 - 随机森林](img/aec70970cc3d196581a065d4f604f0b3.png)

原始和预测结果 – 随机森林

这非常有趣！正如我们所见，预测值与实际值非常接近！这比我们使用 VAR 观察到的要好得多。我们还可以通过比较均方根误差从 VAR 的约 365 降低到随机森林的最低 132 来定量地看到这一点。让我们看看 XGBoost 的表现如何。

* * *

### 3.3.2\. XGBoost

XGBoost 代表极端梯度提升。它是一种梯度提升决策树类型的模型，可用于监督回归和分类任务。我有一篇单独的文章深入探讨了 XGBoost 是什么以及它是如何逐步实现的，所以这里我不会重复这些部分（但下面我们会简要实现它）。如果你对学习更多关于 XGBoost 的内容感兴趣，请随时参考这篇文章。

> [**XGBoost：简介、逐步实现和性能比较**](https://towardsdatascience.com/xgboost-intro-step-by-step-implementation-and-performance-comparison-6018dfa212f3)

对于这篇文章，我们将使用之前示例中的相同训练集和测试集，以便我们可以比较性能。

```py
# import libraries
from xgboost import XGBRegressor
from sklearn.metrics import mean_squared_error
import matplotlib.pyplot as plt
import numpy as np

# create lagged features for both train_data and test_data
def create_lagged_features(data, n_lags):
    lagged_data = data.copy()
    for i in range(1, n_lags + 1):
        lagged_data[f'NOx_lag_{i}'] = lagged_data['NOx(GT)'].shift(i)
    lagged_data = lagged_data.dropna()
    return lagged_data

n_lags = 3

# apply lagged feature generation to train_data and test_data
train_data_lagged = create_lagged_features(train_data, n_lags)
test_data_lagged = create_lagged_features(test_data, n_lags)

# break down to X and y
X_train = train_data_lagged.drop(columns=['NOx(GT)'])
y_train = train_data_lagged['NOx(GT)']

X_test = test_data_lagged.drop(columns=['NOx(GT)'])
y_test = test_data_lagged['NOx(GT)']

# train
xgb_model = XGBRegressor(n_estimators=100, random_state=42)
xgb_model.fit(X_train, y_train)

# forecast
y_pred = xgb_model.predict(X_test)

# evaluate
rmse = np.sqrt(mean_squared_error(y_test, y_pred))
print(f'Root Mean Squared Error (RMSE): {rmse}')

# visualize
plt.figure(figsize=(12, 6))
plt.plot(y_test.index, y_test, label='Actual')
plt.plot(y_test.index, y_pred, label='XGBoost Forecasted', linestyle='--')
plt.title('Actual vs Forecasted - XGBoost')
plt.xlabel('Date')
plt.ylabel('NOx(GT)')
plt.legend()
plt.show()
```

结果：

![原始和预测结果 - XGBoost](img/7cb16315ecb8c0c90859591d9d447265.png)

原始和预测结果 – XGBoost

看看这个！XGBoost 似乎表现得甚至比之前的随机森林更好，因为 RMSE 现在降至 115，而使用随机森林时我们看到的则是 132。我们还可以直观地确认预测值与实际值非常接近。

在本篇博客中，我们将介绍最后一种类型，即深度学习方法！

* * *

### 3.4. 深度学习方法

在本篇博客的这一部分，我们将介绍两种最常用的深度学习方法，用于时间序列，包括长短期记忆（LSTM）和门控循环单元（GRU）。我们将为现有问题实现这两种方法，然后讨论两种方法在性能与所需资源之间的权衡。

### 3.4.1. 长短期记忆（LSTM）

LSTM（长短期记忆网络）是一种循环神经网络（RNN），它能够很好地记住数据过去序列中的信息——这使得它们成为时间序列预测中的强大工具。为了本篇博客的目的，我们不需要了解这些算法内部发生了什么，但让我们实现它们，然后比较结果与我们之前讨论的模型。

```py
# import libraries
import numpy as np
import pandas as pd
from sklearn.metrics import mean_squared_error
import matplotlib.pyplot as plt
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import LSTM, Dense
from tensorflow.keras.callbacks import EarlyStopping

# data preparation
def create_lagged_features_lstm(data, n_lags):
    lagged_data = data.copy()
    for i in range(1, n_lags + 1):
        lagged_data[f'NOx_lag_{i}'] = lagged_data['NOx(GT)'].shift(i)
    lagged_data = lagged_data.dropna()
    return lagged_data

n_lags = 3

# apply lagged feature generation to train_data and test_data
train_data_lagged = create_lagged_features_lstm(train_data, n_lags)
test_data_lagged = create_lagged_features_lstm(test_data, n_lags)

# separate X and y
X_train_all_features = train_data_lagged.drop(columns=['NOx(GT)']).values  # Use all features
y_train = train_data_lagged['NOx(GT)'].values

X_test_all_features = test_data_lagged.drop(columns=['NOx(GT)']).values
y_test = test_data_lagged['NOx(GT)'].values

# reshape data for LSTM (samples, timesteps, features)
X_train_lstm_all_features = X_train_all_features.reshape((X_train_all_features.shape[0], n_lags, X_train_all_features.shape[1] // n_lags))
X_test_lstm_all_features = X_test_all_features.reshape((X_test_all_features.shape[0], n_lags, X_test_all_features.shape[1] // n_lags))

# build the model
model_all_features = Sequential()
model_all_features.add(LSTM(50, activation='relu', input_shape=(n_lags, X_train_lstm_all_features.shape[2])))
model_all_features.add(Dense(1))
model_all_features.compile(optimizer='adam', loss='mse')

# add early stopping to prevent overfitting
early_stopping = EarlyStopping(monitor='val_loss', patience=10, restore_best_weights=True)

# train
history_all_features = model_all_features.fit(X_train_lstm_all_features, y_train, epochs=100, batch_size=32, validation_data=(X_test_lstm_all_features, y_test), callbacks=[early_stopping], verbose=1)

# forecast
y_pred_all_features = model_all_features.predict(X_test_lstm_all_features)

# evaluate
rmse_all_features = np.sqrt(mean_squared_error(y_test, y_pred_all_features))
print(f'Root Mean Squared Error (RMSE): {rmse_all_features}')

# visualize
plt.figure(figsize=(12, 6))
plt.plot(y_test, label='Actual')
plt.plot(y_pred_all_features, label='LSTM (All Features)', linestyle='--')
plt.title('Actual vs Forecasted - LSTM')
plt.xlabel('Time Step')
plt.ylabel('NOx(GT)')
plt.legend()
plt.show()
```

结果：

![原始和预测结果 - LSTM](img/f91815e6996d5a121cf49b6224aa4465.png)

原始和预测结果 – LSTM

我们可以直观地看到，LSTM 能够很好地跟随数据的模式，但 RMSE 并不像我们观察到的 XGBoost（149 vs. 115）那样低——话虽如此，它是我们尝试过的更强大的模型之一。让我们看看 GRU 的表现如何。

* * *

### 3.4.2. 门控循环单元（GRU）

GRU 是另一种循环神经网络，与 LSTM 类似，但在底层架构上稍微简单一些。GRU 在时间序列等序列数据上表现良好，并且由于它们比 LSTM 需要的资源更少，因此对于某些问题非常有用。

这里的要点是，与 LSTM 相比，我们在 GRU 上牺牲了一些性能，但我们可以为问题花费更少的计算资源。因此，两种方法之间的选择可以是在性能和资源之间的权衡考虑。

```py
# import libraries
import numpy as np
import pandas as pd
from sklearn.metrics import mean_squared_error
import matplotlib.pyplot as plt
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import GRU, Dense
from tensorflow.keras.callbacks import EarlyStopping

# data prep
def create_lagged_features_gru(data, n_lags):
    lagged_data = data.copy()
    for i in range(1, n_lags + 1):
        lagged_data[f'NOx_lag_{i}'] = lagged_data['NOx(GT)'].shift(i)
    lagged_data = lagged_data.dropna()
    return lagged_data

n_lags = 3

# apply lagged feature generation to train and test
train_data_lagged = create_lagged_features_gru(train_data, n_lags)
test_data_lagged = create_lagged_features_gru(test_data, n_lags)

# separate out X and y
X_train_all_features = train_data_lagged.drop(columns=['NOx(GT)']).values
y_train = train_data_lagged['NOx(GT)'].values

X_test_all_features = test_data_lagged.drop(columns=['NOx(GT)']).values
y_test = test_data_lagged['NOx(GT)'].values

# reshape data for GRU (samples, timesteps, features)
X_train_gru_all_features = X_train_all_features.reshape((X_train_all_features.shape[0], n_lags, X_train_all_features.shape[1] // n_lags))
X_test_gru_all_features = X_test_all_features.reshape((X_test_all_features.shape[0], n_lags, X_test_all_features.shape[1] // n_lags))

# build GRU
model_gru_all_features = Sequential()
model_gru_all_features.add(GRU(50, activation='relu', input_shape=(n_lags, X_train_gru_all_features.shape[2])))  # Input shape is (timesteps, features)
model_gru_all_features.add(Dense(1))  # Output layer predicting one value (NOx(GT))
model_gru_all_features.compile(optimizer='adam', loss='mse')

# add early stopping to prevent overfitting
early_stopping = EarlyStopping(monitor='val_loss', patience=10, restore_best_weights=True)

# train
history_gru_all_features = model_gru_all_features.fit(X_train_gru_all_features, y_train, epochs=100, batch_size=32, validation_data=(X_test_gru_all_features, y_test), callbacks=[early_stopping], verbose=1)

# forecast
y_pred_gru_all_features = model_gru_all_features.predict(X_test_gru_all_features)

# evaluate
rmse_gru_all_features = np.sqrt(mean_squared_error(y_test, y_pred_gru_all_features))
print(f'Root Mean Squared Error (RMSE) for GRU (All Features): {rmse_gru_all_features}')

# visualize
plt.figure(figsize=(12, 6))
plt.plot(y_test, label='Actual')
plt.plot(y_pred_gru_all_features, label='GRU', linestyle='--')
plt.title('Actual vs Forecasted - GRU')
plt.xlabel('Time Step')
plt.ylabel('NOx(GT)')
plt.legend()
plt.show()
```

结果：

![原始和预测结果 - GRU](img/840ea722f773da3033fe5a0b82583340.png)

原始和预测结果 – GRU

GRU 也没有让人失望！从视觉上看，性能相当不错，尽管 XGBoost 在这个练习中仍然保持不败，GRU 的 RMSE 为 172，而 XGBoost 为 115！

* * *

## 4. 结论

在本篇博客中，我们更深入、更广泛地探讨了时间序列领域，并使用它们进行预测。我们通过回顾与这些方法相关的基础主题来深入探讨，然后通过回顾 10 种不同的方法（按其底层架构分组）来拓宽视野，并使用其中一些方法实现示例，讨论涉及到的某些权衡。

* * *

## 感谢阅读！

如果你觉得这篇帖子有帮助，请[在 Medium 上关注我](https://towardsdatascience.com/@fmnobar)并[订阅](https://towardsdatascience.com/@fmnobar/subscribe)以接收我的最新帖子！

（除非另有说明，所有图片均为作者所有。）
