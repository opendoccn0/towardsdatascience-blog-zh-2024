# 使用 sktime 进行高级时间序列预测

> 原文：[`towardsdatascience.com/advanced-time-series-forecasting-with-sktime-af8eabc76173`](https://towardsdatascience.com/advanced-time-series-forecasting-with-sktime-af8eabc76173)

![Johnny 在 Unsplash 上的照片](img/0b300bf305e7aaa1cb882dc7fd300636.png)

图片由[Johnny](https://unsplash.com/@johnny69px?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上提供。

在我之前的一篇文章中，我们探讨了使用 sktime 进行时间序列预测的基础，探讨了如何利用这个强大的库来执行简单的预测任务。现在，是时候继续我们的旅程，深入探讨一些高级技术，这些技术可以帮助你优化预测并提高其准确性。在这篇后续文章中，我们将探讨如何构建更复杂的模型，调整超参数，甚至使用 sktime 进行模型架构搜索。

> [**使用 sktime 进行便捷的时间序列预测**](https://towardsdatascience.com/convenient-time-series-forecasting-with-sktime-bb82375e846c)

## 回顾

首先，为了简单起见，让我再次演示基本的 sktime 工作流程。这次，我们将使用**Longley 数据集**，它是[sktime 的一部分](https://www.sktime.net/en/stable/api_reference/auto_generated/sktime.datasets.load_longley.html)（BSD-3 许可证）。它包含 1947 年至 1962 年间各种美国宏观经济变量，看起来是这样的：

![整个数据集。图片由作者提供，数据由 J. W. Longley 提供。](img/fdc6cc8368e8f45402dfcc56d46682da.png)

整个数据集。图片由作者提供，数据由 J. W. Longley 提供。

列表示以下变量：

+   **GNPDEFL**: 国内生产总值平减指数

+   **GNP**: 国内生产总值

+   **UNEMP**: 失业人数

+   **ARMED**: 军队规模

+   **POP**: 人口

+   **TOTEMP**: 总就业人数

对于这篇文章，我们可以暂时忽略这些变量的具体含义，简单地将其视为六个相互关联的时间序列。我们的目标是使用其他变量来预测 TOTEMP。因此，让我们加载数据，分割它，并可视化它。

```py
import numpy as np
from sktime.datasets import load_longley
from sktime.forecasting.model_selection import temporal_train_test_split
from sktime.utils import plot_series

y, X = load_longley()

y_train, y_test, X_train, X_test = temporal_train_test_split(y, X, test_size=5)

plot_series(y_train, y_test, labels=["Train", "Test"])
```

![作者提供的图片](img/41e55d0611a3c7762cb8ec0c2e666c97.png)

图片由作者提供。

在之前的一篇文章中，我们没有使用任何外生变量*X*，所以在这里我们也开始忽略它。我们将从构建一个仅使用*y*直到 1957 年的 ARIMA 模型开始，数据分割就发生在这个年份。

```py
from sktime.forecasting.arima import ARIMA

arima = ARIMA()
arima.fit(y_train)
y_pred = arima.predict(fh=np.arange(1, 6))

plot_series(y_train, y_test, y_pred, labels=["Train", "Test", "Prediction"])
```

![作者提供的图片](img/795e7d2eaface66c60515026907db93c.png)

图片由作者提供。

这不是一个很好的匹配，部分原因是因为默认情况下`ARIMA`只是一个 AR(1)模型。然而，让我们使用外生变量*X*来创建更好的预测，而不是调整超参数。这很简单：

```py
arimax = ARIMA()
arimax.fit(y_train, X_train)
y_pred_x = arimax.predict(fh=np.arange(1, 6), X=X_test)

plot_series(y_train, y_test, y_pred_x, labels=["Train", "Test", "Prediction with exogenous variables"])
```

![作者提供的图片](img/6a7120468fe8e5f0e020c137da2b5b09.png)

图片由作者提供。

添加外生数据导致测试集上的拟合效果大大改善！然而，请注意，在调用`predict`方法时，我们还需要*x*的值。如果这些值不可用，我们需要单独预测它们——这本身可能是一项具有挑战性的任务。

## 流水线

现在，让我们来探讨如何构建更复杂的流水线，而不仅仅是通过一步过程拟合单个模型。这种方法与 scikit-learn 类似，我们可以构建一个流水线，该流水线可以填充缺失值，标准化数值特征，对分类变量进行独热编码，并在最后训练一个`KNeighborsRegressor`。

为了展示流水线的强大功能，我们将用 scikit-learn 的`GradientBoostingRegressor`替换递归方法中的`ARIMA`。在这个设置中，我们训练一个用于一步预测的模型，然后递归地调用模型来生成更远的未来预测：

```py
from sktime.forecasting.compose import make_reduction
from sklearn.ensemble import GradientBoostingRegressor

gb_forecaster = make_reduction(GradientBoostingRegressor(), window_length=4)
gb_forecaster.fit(y_train, X_train)
y_pred = gb_forecaster.predict(fh=np.arange(1, 6), X=X_test)

plot_series(y_train, y_test, y_pred, labels=["Train", "Test", "GradientBoostingRegressor (recursive)"])
```

![作者提供的图片](img/44813c4417a14fd8763f7b3c9290da9e.png)

作者提供的图片。

拟合效果不佳，但原因很简单。由于这并不是许多数据科学实践者关注的焦点，让我强调基于决策树算法的一个基本特性：

> 树可以输出高于或低于它们在训练期间看到的任何目标值。

这意味着如果没有额外的调整就使用基于树的算法，当数据中存在趋势时，会导致模型效果不佳，就像我们在这里看到的那样。

### 处理趋势

有几种方法可以帮助树产生更有意义的值，包括：

+   强制趋势，或

+   对数据进行差分。

强制趋势意味着你通过数据*y*拟合一个非常简单的模型，例如一条线，然后从*y*中减去它，得到去趋势的目标*y*‘ = *y* – detrend(*y*)。然后，你在*y*‘上训练模型。虽然使用 numpy 或 scikit-learn 来做很容易，但使用 sktime 则更加简单。

```py
from sktime.transformations.series.detrend import Detrender

detrender = Detrender().fit(y_train)
detrended_y = detrender.transform(y_train)
plot_series(y_train, y_train - detrended_y, labels=["Train", "Trend"])
```

![作者提供的图片](img/9e2f0cf74932b31da5cffef989ead9e3.png)

作者提供的图片。

实际的去趋势时间序列——从蓝色线中减去橙色线——看起来是这样的：

```py
plot_series(detrended_y, labels=["Detrended"])
```

![作者提供的图片](img/47492486849ff99c1badd4ffe6ef13df.png)

作者提供的图片。

你可以看到，时间序列不再显示趋势，这使得训练基于树的模型更容易。幸运的是，你不需要手动去趋势时间序列，在去趋势版本上训练模型，然后重新引入趋势——sktime 已经为你解决了这个问题！

```py
from sktime.forecasting.compose import TransformedTargetForecaster

forecaster = make_reduction(GradientBoostingRegressor(), window_length=4)
pipeline = TransformedTargetForecaster([
    ("Detrend", Detrender()),
    ("Forecast", forecaster)
])
pipeline.fit(y_train, X_train)

y_pred = pipeline.predict(fh=np.arange(1, 6), X=X_test)

plot_series(y_train, y_test, y_pred, labels=["Train", "Test", "Prediction"])
```

![作者提供的图片](img/710b5f15eb09d05c542d6cb7fe4b9bff.png)

作者提供的图片。

好多了！此外，请注意，在不更改任何超参数的情况下，你得到了一个线性趋势。你还可以将其更改为多项式趋势、指数趋势、平方根趋势等等。如果你喜欢，甚至可以使用 Prophet 的趋势逻辑，使用[ProphetPiecewiseLinearTrendForecaster](https://www.sktime.net/en/stable/api_reference/auto_generated/sktime.forecasting.trend.ProphetPiecewiseLinearTrendForecaster.html)。

> ***注意：*** 你也可以使用*运算符来创建 `TransformedTargetForecaster` 管道！只需执行 `Detrender()* forecaster` 并见证魔法！*

* * *

作为强加趋势的替代方案，我们可以使用差分，这正是 ARIMA 中的 "I" 所代表的。本质上，你并不是直接预测 *y*，而是在 pandas 逻辑中预测 `y.diff()` – 也就是说，两个连续时间序列值之间的差值。

```py
from sktime.transformations.series.difference import Differencer

differencer = Differencer().fit(y_train)
detrended_y = differencer.transform(y_train)
plot_series(detrended_y, labels=["Difference"])
```

![作者图片](img/1c64b2fe75e1346642a3540c539cf55b.png)

作者图片。

使用这个对象，你只需更改旧的管道即可

```py
pipeline = TransformedTargetForecaster([
    ("Difference", Differencer()),
    ("Forecast", forecaster)
])
```

如果你想的话。

### 填充和更多

让我们假设时间序列 *y* 中存在缺失值，而你的模型不知道如何处理它。你可以通过使用 skime 的多功能 `Imputer` 类轻松地进行填充。

```py
from sktime.transformations.series.impute import Imputer

y = pd.Series([1, 2, 3, np.nan, 5])
imputer = Imputer(method="linear")
imputer.fit_transform(y)

# Output:
# 0    1.0
# 1    2.0
# 2    3.0
# 3    4.0
# 4    5.0
# dtype: float64
```

你也可以将其添加到管道中，让它进一步扩展：

```py
pipeline = TransformedTargetForecaster([
    ("Impute", Imputer()),
    ("Difference", Differencer()),
    ("Forecast", forecaster)
])
```

或者我们也可以添加对数变换：

```py
from sktime.transformations.series.boxcox import LogTransformer

pipeline = TransformedTargetForecaster([
    ("Impute", Imputer()),
    ("Log", LogTransformer()),
    ("Difference", Differencer()),
    ("Forecast", forecaster)
])
```

有许多其他转换可用，我建议探索 [sktime 的 API 参考](https://www.sktime.net/en/stable/api_reference/transformations.html)。不过，现在让我们将我们的重点转移到超参数优化上。

## 超参数优化

好的，我们已经链式连接了几个转换，每个转换都由不同的对象组成。这些对象都有一组超参数，自然地，我们希望找到产生最佳结果的组合。让我们再次看看我们的管道：

```py
pipeline = TransformedTargetForecaster([
    ("Impute", Imputer()),
    ("Log", LogTransformer()),
    ("Difference", Differencer()),
    ("Forecast", make_reduction(GradientBoostingRegressor()))
])
```

我们可以使用 `pipeline.get_params()` 来查看我们可以调整的所有超参数。

```py
...
'Impute__forecaster': None,
'Impute__method': 'drift',
...
'Log__offset': 0,
'Log__scale': 1,
'Difference__lags': 1,
'Difference__memory': 'all',
'Difference__na_handling': 'fill_zero',
...
'Forecast__window_length': 10,
'Forecast__estimator__alpha': 0.9,
'Forecast__estimator__ccp_alpha': 0.0,
'Forecast__estimator__criterion': 'friedman_mse',
...
```

就像 scikit-learn 的 `GridSearchCV` 或 `RandomizedSearchCV` 一样，sktime 提供了 `[ForecastingGridSearchCV](https://www.sktime.net/en/stable/api_reference/auto_generated/sktime.forecasting.model_selection.ForecastingGridSearchCV.html)`，`[ForecastingRandomizedSearchCV](https://www.sktime.net/en/stable/api_reference/auto_generated/sktime.forecasting.model_selection.ForecastingRandomizedSearchCV.html)`，甚至 `[ForecastingOptunaSearchCV](https://www.sktime.net/en/stable/api_reference/auto_generated/sktime.forecasting.model_selection.ForecastingOptunaSearchCV.html)`。现在，让我们继续使用网格搜索版本。下面是：

```py
from sktime.forecasting.model_selection import ForecastingGridSearchCV
from sktime.split import ExpandingWindowSplitter

pipeline = TransformedTargetForecaster([
    ("Impute", Imputer()),
    ("Log", LogTransformer()),
    ("Difference", Differencer()),
    ("Forecast", make_reduction(GradientBoostingRegressor()))
])

# forecast 4 steps
cv = ExpandingWindowSplitter(fh=np.arange(1, 5), initial_window=5)

grid = ForecastingGridSearchCV(
    forecaster=pipeline,
    cv=cv,
    param_grid={
        "Forecast__window_length": [1, 2, 3, 4, 5],
        "Forecast__estimator__learning_rate": [0.1, 0.05, 0.01],
        "Log__scale": [1, 2, 3],
    }
)

grid.fit(y_train, X_train)
```

就像在 scikit-learn 中一样，我们可以通过 `grid.best_params_` 获取最佳参数：

```py
{'Forecast__estimator__learning_rate': 0.01,
 'Forecast__window_length': 2,
 'Log__scale': 1}
```

并使用以下方法进行预测

```py
y_pred = grid.predict(fh=np.arange(1, 6), X=X_test)

plot_series(y_train, y_test, y_pred, labels=["Train", "Test", "Prediction"])
```

![作者图片](img/dceffebcb7186e1adef55a1a525ab3b4.png)

作者图片。

### 优化架构

sktime 的一个出色功能是，我们不仅可以优化超参数，还可以优化管道中的步骤。例如，我们在管道中包含了一个对数转换器 – 我们应该保留它，还是最好排除它？sktime 提供了 `[OptionalPassthrough](https://www.sktime.net/en/latest/api_reference/auto_generated/sktime.transformations.compose.OptionalPassthrough.html)` 类来以简单的方式回答这个问题：

```py
from sktime.transformations.compose import OptionalPassthrough

pipeline = TransformedTargetForecaster([
    ("Impute", Imputer()),
    ("Log", OptionalPassthrough(LogTransformer())), # maybe use log
    ("Difference", Differencer()),
    ("Forecast", make_reduction(GradientBoostingRegressor()))
])

grid = ForecastingGridSearchCV(
    forecaster=pipeline,
    cv=cv,
    param_grid={
        "Forecast__window_length": [1, 2, 3, 4, 5],
        "Forecast__estimator__learning_rate": [0.1, 0.05, 0.01],
        "Log__passthrough": [True, False], # use log?
    }
)

grid.fit(y_train, X_train)
```

这可以从根本上改变模型的架构，这是一种构建自己的 AutoML 管道非常强大的方式。

* * *

另一个需要考虑的架构选择是**对数**和**差分**步骤的顺序。可能先应用**差分**然后是**对数**会更好。然而，您不想手动定义两个版本。随着您添加更多步骤进行排列，问题会逐渐增加，因为您可以以 *n*! 种方式重新排列 *n* 个步骤，这很快就会变得难以管理。让我们来看看`Permute`类！

```py
from sktime.forecasting.compose import Permute

pipeline = TransformedTargetForecaster([
    ("Impute", Imputer()),
    ("Log", OptionalPassthrough(LogTransformer())),
    ("Difference", Differencer()),
    ("Forecast", make_reduction(GradientBoostingRegressor()))
])

permute = Permute(pipeline)

grid = ForecastingGridSearchCV(
    forecaster=permute,
    cv=cv,
    param_grid={
        "permutation": [
            ["Impute", "Log", "Difference", "Forecast"],
            ["Impute", "Difference", "Log", "Forecast"],
        ],
        "estimator__Forecast__window_length": [1, 2, 3, 4, 5],
        "estimator__Forecast__estimator__learning_rate": [0.1, 0.05, 0.01],
        "estimator__Log__passthrough": [True, False],
    }
)

grid.fit(y_train, X_train)
```

我认为这种灵活性太疯狂了！在我们的玩具示例中，这是结果：

```py
{'estimator__Forecast__estimator__learning_rate': 0.01,
 'estimator__Forecast__window_length': 1,
 'estimator__Log__passthrough': True,
 'permutation': ['Impute', 'Log', 'Difference', 'Forecast']}
```

因此，本质上，我们的流程包括插补、差分和实际的预测步骤。最佳窗口长度为 1，学习率已从默认的 0.1 降低到 0.01。

## 结论

sktime 作为时间序列预测的一个强大工具，提供了一个高度灵活且用户友好的框架，它允许无缝构建和优化复杂的流程。无论您是添加外生变量、尝试差分和去趋势等转换，还是微调超参数，sktime 都允许您快速组装必要的组件，并通过几行代码进行优化。

它处理模型架构搜索的能力，例如测试不同的转换或重新排列步骤，使其成为任何想要构建复杂时间序列预测模型的人的一个很好的选择。

* * *

我希望你在今天学到了一些新的、有趣的、有价值的东西。感谢阅读！

> *如果您有任何问题，请通过[LinkedIn](https://www.linkedin.com/in/dr-robert-k%C3%BCbler-983859150/)!* 联系我！

如果您想更深入地探索算法的世界，不妨试试我的新出版物《All About Algorithms》！我仍在寻找作者！

> [**All About Algorithms**](https://allaboutalgorithms.com)
