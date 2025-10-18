# 使用 DVC 的实验跟踪跟踪您的回测

> 原文：[`towardsdatascience.com/keep-track-of-your-backtests-with-dvcs-experiment-tracking-38977cbba4a9`](https://towardsdatascience.com/keep-track-of-your-backtests-with-dvcs-experiment-tracking-38977cbba4a9)

![使用 Midjourney 生成的图像](img/ed1c7931f71cf9a725f3e152ad579a20.png)

使用 Midjourney 生成的图像

在本系列的先前部分中，我展示了您如何利用 DVC 进行实验跟踪。只需一点额外的努力，您就可以停止在纸上或电子表格中记录实验结果。

您可以在以下位置找到本系列的先前部分：

+   第一部分：[将 VS Code 变成 ML 实验的一站式商店](https://towardsdatascience.com/turn-vs-code-into-a-one-stop-shop-for-ml-experiments-49c97c47db27)

+   第二部分：[使用实时图表增强您的 ML 实验工作流程](https://towardsdatascience.com/enhance-your-ml-experimentation-workflow-with-real-time-plots-434106b1a1c2)

+   第三部分：[使用 DVC 进行实验跟踪的最简指南](https://towardsdatascience.com/the-minimalists-guide-to-experiment-tracking-with-dvc-f07e4636bdbb)

在前面的部分中，我们看到了几个用于分类问题的实验跟踪示例。在时间序列预测中，我们使用不同的方法来验证我们的模型。因此，我们也可能想要跟踪更多关于我们回测的元数据，并在多个聚合组中保存分数。

在我关于回测的[上一篇文章](https://towardsdatascience.com/putting-your-forecasting-model-to-the-test-a-guide-to-backtesting-24567d377fb5)中，我创建了一个自定义类，它允许我轻松评估我的预测模型。然后，我在 Jupyter Notebook 中运行了多次回测，并将结果存储在一个大字典中。虽然这种方法可以工作，但它肯定不会随着实验数量的增加而很好地扩展。

正因如此，在这篇文章中，我将向您展示如何通过使用 DVC 跟踪回测来改进这种方法。

## 对回测的快速回顾

**回测**（也称为**历史回溯**或**时间序列交叉验证**）是一组旨在满足时间序列特定要求的验证方法。与交叉验证类似，回测的目标是在模型部署后获得一个可靠的性能估计。我们还可以使用这些方法进行超参数调整和特征选择。

回测的想法是复制一个现实场景。训练数据应该对应于在做出预测时可用于训练模型的数据。验证集应该反映在部署该模型后我们会遇到的数据。

下面我们展示了一个称为**向前推进验证**（或**扩展窗口验证**）的方法图，它遵循我们刚刚描述的特征。在随后的每个时间点，我们都有更多数据来训练我们的模型，相应地，我们的测试集也以相同的时间间隔前进。这种验证保留了时间序列的时间顺序。

![向前推进（扩展窗口）验证](img/c6083c25db79a042c4a853533ad1e902.png)

向前推进（扩展窗口）验证

## 在实践中跟踪我们的回测

为了保持简单，我们将遵循我们在[最小化实验跟踪方法](https://towardsdatascience.com/the-minimalists-guide-to-experiment-tracking-with-dvc-f07e4636bdbb)中采取的步骤。因此，我们将只关注跟踪我们的实验和设置它们。然而，我强烈建议你复制系列前几部分中我们采取的所有步骤，包括设置数据版本化和参数/度量值的适当存储。

下面，你可以看到我们项目的结构，它基本上由 5 个 Python 脚本组成。

```py
📦 backtesting
┣ 📂   .dvc
┣ 📂   data
┃ ┗ 📜           time_series.csv
┣ 📂   src
┃ ┣ 📜           backtester.py
┃ ┣ 📜           config.py
┃ ┣ 📜           generate_data.py
┃ ┣ 📜           model_definitions.py
┃ ┗ 📜           run_backtest.py
┣ 📜           .dvcignore
┣ 📜           .gitignore
┣ 📜           README.md
┣ 📜           dvc.yaml
┗ 📜           requirements.txt
```

我们将按项目需要的顺序通过所有 5 个脚本。

### 1. 生成数据

`generate_data.py` 脚本创建一个人工的时间序列，然后将其存储在 `data` 目录中。我们将使用具有明显季节成分的 4 年每日数据。

为了简洁，我将不会展示我是如何生成数据的。你可以查看确切的代码[这里](https://github.com/erykml/backtesting_dvc/blob/main/src/generate_data.py)。下面你可以看到我们生成的时序看起来像什么。

![为此项目生成的时间序列](img/b84204f960663cb24235ae41c8030fc8.png)

为此项目生成的时间序列

### 2. 定义回测类

下一个脚本是 `backtester.py`，其中包含 `TSBacktester` 类。在这个类中，我们封装了处理我们模型验证和保存其结果所需的所有逻辑。

由于这是一个相当大的文件，我将一次分解一个方法。

```py
import pandas as pd

class TSBacktester:
    """
    A custom time series backtester class for evaluating forecasting models.
    """

    def __init__(
        self,
        pred_func,
        start_date,
        end_date,
        backtest_freq,
        data_freq,
        forecast_horizon,
        rolling_window_size=None,
    ):
        self.pred_func = pred_func
        self.start_date = start_date
        self.end_date = end_date
        self.backtest_freq = backtest_freq
        self.data_freq = data_freq
        self.forecast_horizon = forecast_horizon
        self.rolling_window_size = rolling_window_size
        self.backtest_df = None

    def run_backtest(self, df, target_col, features=None):
        """
        Run the time series backtest using the specified parameters.
        """

        # details will follow below

    def evaluate_backtest(self, metrics, model_name, agg_col="horizon"):
        """
        Evaluates the backtest using specified performance metrics.
        """

        # details will follow below
```

我们从 `run_backtest` 方法开始。想法是遍历回测中的每个预测日期。对于每个日期，我们将训练集（包含在做出预测时所有可用的信息）与验证集（由预测范围确定）分开。随后，我们生成预测并存储预测值和实际值。在最后一步，我们将所有单独的 DataFrame 合并成一个包含整个回测中所有预测的 DataFrame。

```py
def run_backtest(self, df, target_col, features=None):
    """
    Run the time series backtest using the specified parameters.
    """

    ts_df = df.copy()

    fcst_dates = pd.date_range(
        self.start_date, self.end_date, freq=self.backtest_freq
    )
    backtest_list = []

    for forecast_date in fcst_dates:
        test_ind = pd.date_range(
            forecast_date, periods=self.forecast_horizon, freq=self.data_freq
        )

        X_train = ts_df.loc[ts_df.index < forecast_date].copy()
        if self.rolling_window_size is not None:
            X_train = X_train.iloc[-self.rolling_window_size :]
        y_train = X_train.pop(target_col)

        X_test = ts_df.loc[ts_df.index.isin(test_ind)].copy()
        y_test = X_test.pop(target_col)

        # get predictions
        y_pred = self.pred_func(
            X_train, y_train, X_test, self.forecast_horizon, features
        )

        pred_df = pd.DataFrame(
            {
                "forecast_date": forecast_date,
                "report_date": y_test.index,
                "forecast": y_pred,
                "actual": y_test,
            }
        )

        backtest_list.append(pred_df)

    backtest_df = pd.concat(backtest_list, ignore_index=True)

    # add some columns for potential score calculation
    backtest_df["horizon"] = (
        backtest_df["report_date"] - backtest_df["forecast_date"]
    ).dt.days

    self.backtest_df = backtest_df
```

在`evaluate_backtest`方法中，我们使用先前生成的 DataFrame 来计算各种评估指标。可以通过提供一个包含指标名称和用于其计算的相应函数的字典来指定这些指标。然后，我们分别对聚合列（例如，预测范围）中的每个值以及整体计算每个请求的指标。

```py
def evaluate_backtest(self, metrics, model_name, agg_col="horizon"):
    """
    Evaluates the backtest using specified performance metrics.
    """

    if self.backtest_df is None:
        raise ValueError(
            "Backtest was not yet executed! Please run it before evaluating"
        )

    metadata_dict = {}
    score_dict = {}

    # adding some details about the backtest
    metadata_dict["model_name"] = model_name
    metadata_dict["start_date"] = self.start_date
    metadata_dict["end_date"] = self.end_date
    metadata_dict["backtest_freq"] = self.backtest_freq
    metadata_dict["forecast_horizon"] = self.forecast_horizon
    metadata_dict["validation_type"] = (
        "rolling" if self.rolling_window_size is not None else "expanding"
    )
    metadata_dict["rolling_window_size"] = self.rolling_window_size

    # preparing for scoring
    backtest_df = self.backtest_df.copy()
    grouped = backtest_df.groupby(agg_col)

    # calculate scores and store them in a dict
    for metric, metric_func in metrics.items():
        score_dict[f"{metric}_total"] = round(
            metric_func(backtest_df["actual"], backtest_df["forecast"]), 4
        )

        for group, group_df in grouped:
            score_dict[f"{metric}_{agg_col}_{group}"] = round(
                metric_func(group_df["actual"], group_df["forecast"]), 4
            )

    return metadata_dict, score_dict
```

我们决定分别跟踪总分和分组得分，因为我们可能对更细粒度的细节感兴趣。例如，我们关心模型在整个预测范围内的整体准确性。然而，我们也可能跟踪每个预测范围的得分，因为对于我们的业务案例，某些预测范围可能比其他预测范围更重要。同样，我们可以跟踪每个工作日的得分，以研究我们的模型是否在预测特定工作日时遇到困难。

此外，我们还存储了回测的元数据，包括开始和结束日期、是否使用滚动或扩展窗口验证的信息、滚动窗口的潜在大小、模型的名称等。保存元数据的目标是帮助我们轻松比较实验，一旦我们开始运行数十个实验，有时使用不同的日期范围或验证方法。

### 3. 定义模型

我们将比较四个“预测模型”的性能：

+   天真的预测：在这种方法中，预测值等于预测时刻所知的最后一个已知值。

+   平均预测：这种预测等于训练集的平均值。

+   以月份虚拟变量作为特征的线性回归模型。

+   以月份虚拟变量作为特征的随机森林模型。

前两个模型将作为简单的基准，而后两个模型旨在真正学习一些东西。然而，请记住，这些模型绝对不是好的模型。我们只使用它们来展示我们如何跟踪回测的结果。

在`model_definitions.py`脚本中，我们定义了用于获取预测的函数。我们选择这种方法以保持我们回测类的灵活性。这样，我们可以将任何类型的机器学习模型包装成一个返回预期预测范围预测的函数。

```py
import pandas as pd
from sklearn.linear_model import LinearRegression
from sklearn.ensemble import RandomForestRegressor

def naive_forecast(X_train, y_train, X_test, horizon, features):
    y_pred = [y_train.iloc[-1]] * horizon
    return y_pred

def mean_forecast(X_train, y_train, X_test, horizon, features):
    y_pred = [y_train.mean()] * horizon
    return y_pred

def linear_model(X_train, y_train, X_test, horizon, features):
    if features is not None:
        X_train = X_train[features]
        X_test = X_test[features]

    model = LinearRegression()
    model.fit(X_train, y_train)
    y_pred = model.predict(X_test)

    return y_pred

def rf_model(X_train, y_train, X_test, horizon, features):
    if features is not None:
        X_train = X_train[features]
        X_test = X_test[features]

    model = RandomForestRegressor()
    model.fit(X_train, y_train)
    y_pred = model.predict(X_test)

    return y_pred
```

### 4. 设置配置

在`config.py`文件中，我们存储了我们的回测配置。我们在此指定如下设置：

+   回测的开始和结束日期，

+   我们验证框架中的步长，

+   数据的频率，

+   预测范围，

+   我们是使用扩展窗口还是滚动窗口，

+   评估指标。

这也是我们选择要评估哪个模型（`SELECTED_MODEL`变量）以及我们想要绘制的哪些指标（`METRICS_TO_PLOT`）的地方。

```py
from sklearn.metrics import mean_absolute_error, mean_squared_error
from src.model_definitions import *

# backtesting setup
BT_START_DATE = "2023-01-01"
BT_END_DATE = "2023-12-24"
BACKTEST_FREQ = "7D"
DATA_FREQ = "1D"
FCST_HORIZON = 3
ROLLING_WINDOW_SIZE = None

BT_METRICS = {
    "mse": mean_squared_error,
    "mae": mean_absolute_error,
}
METRICS_TO_PLOT = ["mse", "mae"]

# list of features
MODELS_W_FEATURES = ["linear", "rf"]
FEATURE_LIST = [
    "month_2",
    "month_3",
    "month_4",
    "month_5",
    "month_6",
    "month_7",
    "month_8",
    "month_9",
    "month_10",
    "month_11",
    "month_12",
]

# a dictionary with the available models
SELECTED_MODEL = "naive"
MODEL_DICT = {
    "naive": naive_forecast,
    "mean": mean_forecast,
    "linear": linear_model,
    "rf": rf_model,
}
```

### 5. 运行回测

在最后一个脚本`run_backtest.py`中，我们加载数据并根据配置运行回测。

你可能会说，这可能不是为模型生成特征的最佳位置，我完全同意。在这种情况下，因为我们只是添加了月份虚拟变量，所以我将它们留在这里，而不是在单独的步骤中添加。理想情况下，我们应该将这一步骤单独保留，并在添加特征前后对数据集进行版本控制。

```py
import pandas as pd
from src.backtester import TSBacktester
from src.config import *
from src.model_definitions import *
from dvclive import Live

# load data
df = pd.read_csv("data/time_series.csv", index_col=0)
df.index = pd.to_datetime(df.index)

# generate features
dummies = pd.get_dummies(df.index.month, prefix="month", drop_first=True)
dummies.index = df.index
df = pd.concat([df, dummies], axis=1)

# run the backtest
backtester = TSBacktester(
    MODEL_DICT[SELECTED_MODEL],
    BT_START_DATE,
    BT_END_DATE,
    BACKTEST_FREQ,
    DATA_FREQ,
    FCST_HORIZON,
    rolling_window_size=ROLLING_WINDOW_SIZE,
)

if SELECTED_MODEL in MODELS_W_FEATURES:
    backtester.run_backtest(df, target_col="y", verbose=True, features=FEATURE_LIST)
else:
    backtester.run_backtest(df, target_col="y", verbose=True)

backtest_metadata, backtest_results = backtester.evaluate_backtest(
    BT_METRICS, model_name=SELECTED_MODEL
)

print("Backtest results ----")
print(backtest_results)

# tracking experiments with DVC
with Live(save_dvc_exp=True) as live:
    live.log_params(backtest_metadata)
    for metric_name, metric_value in backtest_results.items():
        live.log_metric(metric_name, metric_value, plot=False)

    scores_df = pd.DataFrame(
        list(backtest_results.items()), columns=["metric", "value"]
    )

    for metric in METRICS_TO_PLOT:
        temp_df = scores_df[
            scores_df["metric"].str.contains(metric)
            &amp; ~scores_df["metric"].str.contains("total")
        ]
        temp_df["horizon"] = temp_df["metric"].str.split("_").str[-1]

        live.log_plot(
            f"backtest_scores_{metric}",
            temp_df,
            x="horizon",
            y="value",
            template="linear",
            title=f"Backtest scores - {metric}",
            y_label="Score",
            x_label="Horizon",
        )
```

为了跟踪回测结果及其元数据，我们做了两件事。

首先，我们确保回测类将所有必要的信息存储在字典中，我们可以使用 DVC 轻松跟踪这些信息。

其次，使用`dvclive`的`Live`上下文，我们将回测的元数据及其分数一起记录。对于元数据，我们使用`log_params`方法。或者，我们可以使用`log_param`方法单独记录每个参数。在这种情况下，我们将遍历包含元数据的字典，并将参数名称及其值传递给`log_param`方法。对于性能分数，我们使用`log_metric`方法迭代跟踪它们。此外，我们将`plot`标志设置为*false*，因为我们不希望使用 DVC 绘制这些指标。

在查看结果之前，先提一下`dvclive`期望每个运行都通过 Git 进行跟踪。这意味着它将每次将每个运行保存到相同的路径，并覆盖结果。我们指定了`save_dvc_exp=True`来自动跟踪为 DVC 实验。在幕后，DVC 实验是 DVC 可以识别的 Git 提交，但与此同时，它们不会使我们的 Git 历史记录杂乱无章或创建额外的分支。

要实际运行实验，我们更改`config.py`脚本中的参数值，然后运行`run_backtest.py`脚本。就这样！在后台，DVC 正在跟踪结果，正如我们将在下一节中看到的。

### 回测结果

我们可以使用[DVC VS Code 扩展](https://marketplace.visualstudio.com/items?itemName=Iterative.dvc)来检查实验结果。这是我最喜欢的与 DVC 交互的方式，因为我们不需要离开 IDE。此外，在*实验*标签页中，我们可以通过隐藏某些列、重新排序或根据特定指标的值对行进行排序来交互式地调整包含结果的表格。或者，我们也可以在终端中显示包含结果的表格。

![VS Code 中实验标签页的预览](img/abe675d9b4ed2c88c3c2d26a02ace844.png)

VS Code 中实验标签页的预览

总共进行了 7 次实验：

+   前四个都是我们之前定义的模型。对于这些，我们使用了扩展窗口验证。

+   然后，我们使用了三种模型（线性、随机森林和均值模型）与滚动窗口验证，窗口大小为 365 天。在这个设置中，我们没有使用朴素模型，因为它会导致与扩展窗口相同的预测。

在按总 MSE 排序结果后，我们可以看到随机森林模型与滚动窗口结合表现最佳。

在实验表中，我用星号标记了最佳模型。此外，我还指出我想比较最佳模型和朴素模型误差指标的图表，这可以作为合理的基准。下面，您可以看到比较这两个实验的 MSE 和 MAE 图表。

![VS Code 中图表标签页的预览](img/e211afe51a490a0fd181fd64342a0ca2.png)

VS Code 中图表标签页的预览

### 可能的下一步

如我之前所述，我们回顾了一个简化的回测结果跟踪示例。自然地，我们可以很容易地扩展它。例如，我们可以：

+   使用例如 MSE 跨度的方法跟踪图表并比较实验。

+   为我们的模型生成更多特征，并使用 DVC 管道确保我们项目每个步骤的可重复性。

+   使用`params.yaml`文件来参数化我们管道中的所有步骤，包括 ML 模型的训练。

## 总结

在这篇文章中，我们探讨了将 DVC 的实验跟踪框架应用于回测预测模型。由于该框架非常灵活，我们可以存储我们想要的几乎所有参数和/或指标。然后，只需调整我们的回测方法以输出我们想要跟踪的所有值即可。

您可以在[这个仓库](https://github.com/erykml/backtesting_dvc)中找到本文中使用的代码。一如既往，任何建设性的反馈都十分欢迎。您可以通过[LinkedIn](https://www.linkedin.com/in/eryklewinson/)、[Twitter](https://twitter.com/erykml1)或评论与我联系。我很想知道您是如何处理实验跟踪的，尤其是在时间序列预测的背景下！

您可能还对以下内容感兴趣：

> [**对你的预测模型进行测试：回测指南**](https://towardsdatascience.com/putting-your-forecasting-model-to-the-test-a-guide-to-backtesting-24567d377fb5)
> 
> [**时间序列分析中移动平均线的全面指南**](https://towardsdatascience.com/the-comprehensive-guide-to-moving-averages-in-time-series-analysis-3fb2baa749a)
> 
> [**时间序列预测中交互项的全面指南**](https://towardsdatascience.com/a-comprehensive-guide-on-interaction-terms-in-time-series-forecasting-16bfa468ae)

* * *

所有图像，除非另有说明，均为作者所有。
