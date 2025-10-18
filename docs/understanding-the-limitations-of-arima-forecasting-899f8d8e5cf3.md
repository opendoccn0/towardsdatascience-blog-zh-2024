# 理解 ARIMA 预测的局限性

> 原文：[`towardsdatascience.com/understanding-the-limitations-of-arima-forecasting-899f8d8e5cf3`](https://towardsdatascience.com/understanding-the-limitations-of-arima-forecasting-899f8d8e5cf3)

## 目录

+   简介

+   ARIMA 概述

+   ARIMA 模型的关键假设和局限性

+   Python 中的预测过程：季节性 ARIMA 与 Facebook Prophet

+   两种模型之间的性能比较

+   结论

* * *

## 简介

时间序列预测长期以来一直是企业预测的重要工具，尤其是在机器学习（ML）兴起之前。它在资源分配、库存管理和预算规划等领域发挥着重要作用。通常，预测被描述为艺术与科学的结合，因为它需要技术理解和人类直觉与判断。

在时间序列预测技术中，ARIMA（自回归积分移动平均）一直是最受欢迎的方法之一，最初由 George Box 和 Gwilym Jenkins 在 1970 年开发。然而，尽管 ARIMA 很受欢迎，但它也有一些缺点。本文旨在比较 ARIMA 与 Facebook 开发的 Prophet 模型的表现，同时强调 ARIMA 模型的局限性。

需要注意的是，本文的目标不是证明 Facebook Prophet 模型在所有情况下都比 ARIMA 模型更好。相反，目标是揭示 ARIMA 的细微差别，以便在选择预测方法时做出更明智的选择。

* * *

## ARIMA 概述

在深入探讨这个概念之前，让我简要解释一下 ARIMA 模型是什么。简而言之，**ARIMA（自回归积分移动平均**）是一种将时间序列技术与线性回归元素相结合的预测方法。

> ARIMA 由三个部分组成：**自回归（AR – "p"**）、差分（"d"）和移动平均（MA – "q"**）。

简而言之，ARIMA 通过具体利用时间滞后（过去值）、AR 项和过去预测误差、MA 项来预测未来的数据点。标准的 ARIMA 模型高度依赖过去的数据，这使得它在适应新信息（如外部因素、假日效应和其他不规则事件）方面不太灵活。

## ARIMA 模型的关键假设和局限性

### 平稳性

ARIMA 模型的主要假设是时间序列数据是平稳的。换句话说，时间序列数据的统计属性（例如，均值、标准差、方差）需要随时间保持一致。这意味着具有趋势或季节性的数据不能直接输入 ARIMA 模型，因为其均值或方差会随时间系统性地变化。

为什么 ARIMA 模型在处理非平稳数据时会有所挣扎？没有直观的解释，但支撑 ARIMA 模型的数学框架和理论是为处理平稳数据而设计的。因此，平稳数据（a）简化了 ARIMA 建模过程，并且（b）导致更可靠的预测。

请注意，这并不意味着非平稳数据不能与 ARIMA 一起使用。我们可以通过一个称为差分的过程将非平稳数据转换为平稳数据，这对应于 ARIMA 中的“d”项。

### 线性

另一个核心假设是线性。由于 ARIMA 是过去值和过去预测误差的线性组合，因此假设输入变量（滞后）和输出变量（预测）之间的关系是线性的。

然而，世界并不总是线性的。如果数据是非线性的——意味着输入和输出之间的关系是乘法或不成比例的——ARIMA 模型可能无法捕捉这些复杂模式，从而导致预测结果次优。例如，在 2008 年金融危机期间，与正常市场条件相比，ARIMA 模型显示了 30%更高的预测误差[1]，突显了它们无法捕捉突然的市场转变或非线性数据中的动态。

### 其他限制

1.  虽然 ARIMA 在短期预测方面非常强大，但它可能**不**适合长期预测。这种限制源于 MA 和 AR 组件。MA 组件部分依赖于过去的预测误差，导致这些误差随时间积累，随着预测范围的增加，预测的准确性降低。同样，对于 AR 组件，当前值对未来预测的影响随着预测范围的延长而减弱。

1.  **参数选择**是另一个挑战，因为它引入了**主观性**并需要相当的专业知识来选择合适的参数。一项研究表明，参数选择的不确定性导致了从 10%到 40%的预测误差[1]。然而，好消息是现在在 Python 和 R 中都有可用的自动化工具，这些工具简化了过程并减少了手动参数调整的需求。

## Python 中的预测过程：季节性 ARIMA 与 Facebook Prophet

### 数据使用

为了展示这一分析的关键点，我选择了一个开源数据集，该数据集既具有季节性又具有非线性，以评估 ARIMA 在该数据集上的表现。随后，我们将将其性能与 Facebook Prophet 模型进行比较，重点关注准确性和可靠性。对于误差指标，我将使用平均绝对误差（MAE）作为主要指标，因为平均绝对百分比误差（MAPE）可能会因为其低值和高值之间不对称的误差惩罚而存在偏差。

使用的[数据集](https://www.kaggle.com/datasets/shenba/time-series-datasets/data?select=monthly-beer-production-in-austr.csv)来自 Kaggle，包含从 1956 年 1 月至 1995 年 8 月的月度啤酒生产数据。首先，我们将检查时间序列模式。似乎数据显示出上升趋势和年度季节性，随后在时间序列的末尾略有下降。

![作者图片](img/694548693b1a0758305c0ec062b33b1a.png)

作者图片

接下来，数据集将被分为训练集和测试集。对于测试集，我将选择最后 1 年 8 个月的数据（1994 年 1 月至 1995 年 8 月），以评估模型在一年内的性能。

在这里，请确保不要使用随机分割，因为使用未来的数据点来预测过去是不合理的。在时间序列分析中，数据的时序顺序至关重要，因此测试集必须始终放在最后以保持顺序。

### 季节性 ARIMA

### 1. 平稳性

首先，我们需要检查时间序列是否平稳。根据时间序列图，由于存在季节性和上升趋势，数据很可能是不平稳的。我们可以通过在训练数据上使用分解图进行视觉检查，这将揭示趋势和季节性模式等成分。

![时间序列分解（作者图片）](img/489ff52faff9efdebfd58fb62fb3802c.png)

时间序列分解（作者图片）

分解确认了存在趋势和年度季节性。为了更精确地验证这一观察结果，我们可以使用称为 Augmented Dickey-Fuller (ADF)的统计测试。该测试的零假设是数据是非平稳的。

```py
adf_result = adfuller(train['Monthly beer production'].dropna())
print('ADF Statistic: %f' % adf_result[0])
print('p-value: %f' % adf_result[1])
```

```py
Results:
ADF Statistic: -2.214546
p-value: 0.201008
```

在我们的案例中，测试结果表示 p 值大于显著性水平（0.05）。这意味着没有足够的证据来拒绝零假设，确认数据是非平稳的。

在这一点上，我们可以直接进行自动 ARIMA 过程，该过程自动处理参数选择——例如确定是否需要差分、差分的阶数等。然而，我正在逐步讲解这些步骤，以提供对 ARIMA 过程的更好理解。

### 2. 参数选择

接下来，由于数据是非平稳的，需要使用差分方法进行转换。这个过程通过稳定序列的均值来消除趋势或季节性。

![作者图片](img/42ac563e01dd2cba77bbd65d230f1a4b.png)

作者图片

```py
1st Order Differencing ADF Results
ADF Statistic: -4.805417
p-value: 0.000053
```

在应用一阶差分后，ADF 测试的 p 值显著低于 0.05 的显著性水平，表明数据已经变为平稳。因此，差分阶数 d=1 应该是足够的。

为了选择自回归项（p）和移动平均项（q）参数，我们将参考自相关函数（ACF）和偏自相关函数（PACF）图。

+   **ACF 图**: ACF 图显示了时间序列在时间 t 的当前值与其过去值在各个滞后（即 t-1, t-2 等）之间的相关性。在平稳数据中，ACF 图应理想地显示在几个滞后后相关性的快速下降，表明在这些滞后之外没有强烈的关联模式。

+   **PACF 图**: PACF 图显示了时间序列在时间 t 的当前值与其过去值之间的相关性，在移除早期滞后项的影响后。本质上，它揭示了序列与其滞后版本的直接关系，同时控制中间滞后项的影响。

![作者图片](img/4d4c02faeac1a95b1284b7b356e78292.png)

作者图片

通过检查 ACF 和 PACF 图，我们可以确定 MA 项（q）和 AR 项（p）。然而，如前所述，选择这些参数可能具有挑战性。虽然我不会在这里深入解释这些图的内容，但我们通常会寻找视觉线索，如统计上显著的峰值（超出蓝色置信阈值的峰值）和截止点来确定阶数。

例如，在这种情况下，ACF 图在滞后 1 后出现下降，表明 q = 1 的 MA 阶数可能合适。然而，缺乏明确的截止点或尾部衰减使得这一决策复杂化。同样，在 PACF 图中，有一些显著的峰值，但没有明确的截止点，这可能表明模型可能很复杂。

### 3. 使用 pmdarima Python 包的 Auto-ARIMA

幸运的是，今天我们有像 Python 中的 pmdarima 包和 R 中的 autoarima 这样的工具，它们可以自动化 ARIMA 模型选择过程。这些工具使用赤池信息准则（AIC）和贝叶斯信息准则（BIC）来找到模型的最佳阶数，使过程更加客观。

```py
# Find the optimal ARIMA parameters
arima = pm.auto_arima(train, error_action='ignore', trace=True,
                      suppress_warnings=True, maxiter=5,
                      seasonal=True, m=12)
```

auto-ARIMA 过程提供了几个阶数选项及其对应的 AIC 值。根据 auto-ARIMA，此例中的最佳模型是季节性 ARIMA (1,1,5)(2,0,2)[12]。

### **4. 时间序列交叉验证**

选择模型后，使用具有 1 年预测视野的滚动窗口时间序列交叉验证方法进行验证。在时间序列交叉验证中，由于保持时间顺序的重要性，不能使用传统的 k 折交叉验证。这同样是因为我们不能使用随机分割。滚动窗口方法通过在每次预测（在这种情况下为 1 年预测）后移动预测窗口期（1 年）来实现。

```py
model = pm.ARIMA(order=(1, 1, 5),
                  seasonal_order = (2,0,2,12),
                  suppress_warnings = True)
cv = model_selection.SlidingWindowForecastCV(window_size=96, step=12, h=12)

model_cv_scores = model_selection.cross_val_score(
    model1, train, scoring='mean_absolute_error', cv=cv, verbose=2)

print("Model  CV scores: {}".format(model_cv_scores.tolist()))

# Calculate the average MAE across the cross-validation folds
m_average_error = np.average(model_cv_scores)

# Calculate and print the average MAE across the cross-validation folds
m_average_error = np.mean(model_cv_scores)
print("Average MAE for Model: {:.0f}".format(m_average_error))
```

在 CV 折叠中观察到的 MAE 的增加可能表明，随着模型接近时间序列的末尾，其性能会下降，如图所示。这可能是由于时间序列中趋势的突然变化。另一个观察结果是性能不稳定，MAE 在 2 到 20 之间变化。

![作者图片](img/6e88b11e7294b75d05780159a3292f62.png)

作者图片

```py
Results: 
Average MAE: 9
```

### 5. 预测

最后，让我们检查模型在测试集上的性能。

```py
# Forecast on the test set
forecast = final_model.predict(n_periods=len(test))

# Evaluate the forecast using MAE
mae_test = mae(test, forecast)  
print(f"MAE on Test Set: {mae_test:.0f}")
```

```py
Results:
MAE on Test Set: 19
```

令人惊讶的是，平均绝对误差（MAE）从交叉验证的 9 增加到测试集的 19。尽管交叉验证和测试集之间预测范围的微小变化可以解释一些差异，但 MAE 的显著增加表明模型可能过拟合，并且可能无法在未见过的数据上表现良好，因为误差已经加倍。

让我们继续看看 Prophet。

### Facebook Prophet

Facebook Prophet 模型是由 Facebook 核心数据科学团队开发的时间序列预测模型。与 ARIMA 不同，Prophet 易于上手，无需专业知识，因为模型是完全自动化的。它对异常值、缺失数据、节假日效应和趋势的剧烈变化具有鲁棒性。Prophet 可以被视为一种非线性回归。

### 1. 数据准备

Prophet 模型需要特定的数据格式，例如将日期列重命名为`ds`，将时间序列值重命名为`y`。

```py
df_prophet = df.reset_index().rename(columns={'Month': 'ds', 'Monthly beer production': 'y'})
```

### 2. 样本内预测

Prophet 具有内置的绘图功能，可以可视化样本内预测与实际数据点。黑色点代表实际数据点，而蓝色线表示 Prophet 预测。浅蓝色阴影区域代表不确定性区间（或置信区间）——阴影越窄，对预测的信心越高。

根据这张图表，Prophet 模型似乎捕捉到了更广泛的趋势和季节性，但在趋势从 1980 年后的上升趋势转变为更稳定的趋势后，捕捉某些点（趋势转变后）略有困难。

![图片由作者提供](img/b83a22dc21f2a5b178548f9258ae5ea4.png)

图片由作者提供

### 3. 时间序列交叉验证

我们将在训练集上应用交叉验证，以观察误差指标在不同预测范围的变化。Prophet 模型的一个局限性是它主要设计用于每日数据，因此在处理月度数据时需要进行一些修改。尽管 Prophet 可以自动处理交叉验证期间的截止日期，但我手动将截止日期设置为年度，因为我们使用的是月度数据。与 ARIMA 模型类似，我们将从 8 年的月度数据作为初始训练集开始。然后模型将预测下一年，每次迭代预测期将向前推移一年。

```py
from prophet.diagnostics import cross_validation, performance_metrics

# Define custom cutoffs for annual evaluation, starting after the initial period of 8 years
cutoffs = pd.date_range(start='1964-01-01', end='1992-12-01', freq='12MS')

# Fit the Prophet model
model_prophet = Prophet(yearly_seasonality = True, seasonality_mode = 'additive')
model_prophet.fit(prophet_train)

# Run cross-validation
df_cv = cross_validation(model_prophet, cutoffs=cutoffs, horizon='365 days', initial='2922 days')

# Calculate performance metrics
df_performance = performance_metrics(df_cv)
print(df_performance)

# Calculate and print the average MAE
average_mae = df_performance['mae'].mean()
print(f'Average MAE: {average_mae :.0f}')
```

```py
Results: 
Average MAE: 9
```

### 4. 预测

让我们看看 Prophet 模型在测试集上的表现：

```py
# Create predictions
future_df = model_prophet.make_future_dataframe(periods=len(prophet_test), freq='MS')
prophet_forecast =  model_prophet.predict(future_df)
prophet_forecast[['ds', 'yhat', 'yhat_lower', 'yhat_upper']].round().head()

# Extract the forecasted values for the test set period
forecast_test = prophet_forecast[['ds', 'yhat']].iloc[-len(prophet_test):]
```

```py
Results: 
Average MAE on Test Set: 10
```

结果（10 MAE）与交叉验证结果（9 MAE）相差不大。因此，它似乎在未见过的数据上表现良好。

## 两种模型性能比较

下面的图表显示了 ARIMA 和 Prophet 在测试集上的预测比较。

![图片由作者提供](img/8af55307da97758c4ce44cb8a1be31ab.png)

图片由作者提供

![模型性能比较（图片由作者提供）](img/017b9d4253addbfddd4e9aaeed67d70a.png)

模型性能比较（图片由作者提供）

* * *

## 结论

总结来说，本文通过将 ARIMA 模型与 Prophet 模型进行比较，探讨了 ARIMA 模型的一些局限性和挑战。我们讨论了 ARIMA 背后的假设和建模过程，并观察了它在哪些方面存在困难，尤其是在处理具有强烈季节性和趋势变化的非线性数据时。

虽然我们的发现可能表明 Prophet 在大多数方面都更优越，但这并不总是如此。有些研究表明，ARIMA 在某些特定数据特征下优于 Prophet。本文的关键结论是，选择合适的预测模型取决于彻底理解数据的本质以及每种方法背后的假设。

最终，ARIMA 和 Prophet——或任何其他预测工具——之间的选择应该由您数据的独特需求和预测目标来驱动。

* * *

## 参考文献

1.  Petrică, A. C., Stancu, S., & Tindeche, A. (2016). ARIMA 模型在金融和货币经济学中的局限性。*《理论与应用经济学》*，*23*(4)。

1.  Hyndman, R. J., & Athanasopoulos, G. (2018). *《预测：原理与实践》*. OTexts。

1.  Valenzuela, O., Rojas, F., Pomares, H., & Rojas, I. (2019). *时间序列分析的理论与应用*. Springer International Publishing。

1.  数据集来源：[来自 Makridakis, Wheelwright & Hyndman (1998)的《预测：方法和应用》数据集](https://github.com/robjhyndman/fma/blob/master/data/beer.rda)；[许可信息：GPL-3](https://github.com/robjhyndman/fma)

* * *

*感谢阅读！*

*免责声明：虽然我已经尽力准确解释理论，但我可能仍然会犯一些错误。如果您发现任何错误或我的理论知识中的空白，请随时告知我。*
