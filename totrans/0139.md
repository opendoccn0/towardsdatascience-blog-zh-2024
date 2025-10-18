# AutoGluon-TimeSeries：一个库中的所有时间序列预测模型

> 原文：[`towardsdatascience.com/autogluon-timeseries-every-time-series-forecasting-model-in-one-library-29a3bf6879db`](https://towardsdatascience.com/autogluon-timeseries-every-time-series-forecasting-model-in-one-library-29a3bf6879db)

![由作者使用 Stable Diffusion 创建的图像](img/848cc5ae6f118bc7883a77b7eadd78ca.png)

由作者使用 Stable Diffusion 创建的图像

**时间序列的开源领域正在升温。**

这包括成功的库，如 Darts、GluonTS 和 Nixtla。

去年，亚马逊为其 AutoGluon 库构建了一个扩展，专注于时间序列——被称为 **AutoGluon-Timeseries(AG-TS)[1]**。

AG-TS 利用其他库的专长：

+   来自亚马逊本身（AutoGluon 和 GluonTS）。

+   来自 Nixtla（StatsForecast 和 MLForecast）。

最好的部分是：AG-TS 拥有用户友好的 API——**我们只需几行代码就能得到预测结果！**

本文探讨了 AG-TS 并概述了其功能。我们还将构建一个简单的项目，利用广为人知的 **旅游数据集[2]**。

让我们深入了解

> 我推出了 **[AI Horizon Forecast](https://aihorizonforecast.substack.com/)**，这是一个专注于时间序列和前沿人工智能研究的通讯。在这里 [订阅](https://aihorizonforecast.substack.com/) 以拓宽你的视野！

## 什么是 AutoGluon-Timeseries

> AutoGluon–TimeSeries 是一个 AutoML 时间序列框架，专注于概率预测并利用集成。

*AG–TS* 支持：

+   **开源**：代码可在 [GitHub](https://github.com/autogluon/autogluon) 上找到——该库是亚马逊 *Autogluon* 套件的一部分。

+   **用户友好的 API**：加载数据，并调用 `fit()` 和 `predict()` 方法。

+   **模型多样性**：访问各种类别中的 SOTA 预测模型，包括统计模型、基于树的模型和深度学习模型。

+   **强大的集成**：*AG–TS* 集成了自动配置以实现最佳集成，这是预测中的关键策略。

+   **概率输出**：用户可以生成点预测，可选预测区间。

+   **卓越性能**：*AG–TS* 在对 29 个基准数据集的评估中表现出色，优于许多预测方法。

## AG–TS 的模型

*AG–TS* 致力于使用集成来实现高度准确的预测。

该库使用众多最先进的模型来构建集成。这些模型分为两大类：

+   **本地模型**：在这个组中，我们每次训练一个时间序列模型——这里我们主要使用统计模型。

+   **全局模型**：这些模型适用于数据集中的每个时序，并受益于 **交叉学习**。这个类别包括强大的深度学习预测模型，如 [Temporal Fusion Transformer](https://medium.com/p/5aa17beb621) 和 [DeepAR](https://medium.com/towards-data-science/deepar-mastering-time-series-forecasting-with-deep-learning-bc717771ce85)。此外，这个类别还包括基于树的模型，如 LightGBM。

所有模型的完整列表可以在 *AG–TS* [GitHub 页面](https://github.com/autogluon/autogluon/blob/master/timeseries/src/autogluon/timeseries/models/__init__.py)找到。

![](img/2d3cf0e7e6c736c856272c1a4dd82c1a.png)

如您所见，AG-TS 包含：

+   **传统统计模型** (*ARIMA*, *ETS* 等)。

+   **以及它们的改进版本** (*AutoARIMA*, *AutoETS*)。

+   **较新的统计模型** (*AutoCES*, *DynamicOptimizedTheta*)。

+   **提升树** (*直接表格*, *递归表格* – 这些是 *XGBoost* 等)。

+   **现代深度学习模型**：*Temporal Fusion Transformer* 和最新的突破，*PatchTST*。

+   **专用模型**：例如，适合稀疏数据（间歇性预测）的 **Croston** 模型。

> **注意**：AG-TS 会不断更新以包含新的模型，因此此列表可能会在未来发生变化。

## **自动预设**

**您可以用不到 10 行 Python 代码来拟合 SOTA 模型并获得预测。**

为了实现这一点，AG-TS 提供了 4 个预定义的 *预设*，这些预设决定了预测模型的质量。

这些预设决定了每个集成中包含的模型类型，有效地在准确性和训练时间之间提供了权衡。可用的选项包括：

+   **快速训练**：在这里，使用简单的统计模型，例如 Theta 和 ETS。快速，但不太准确。

+   **中等质量**：所有上述选项 + DeepAR。

+   **高质量**：所有上述选项，+ 自动调优的统计模型（例如 AutoETS）+ 基于树的模型 + 深度学习模型 ([Temporal Fusion Transformer](https://medium.com/towards-data-science/temporal-fusion-transformer-time-series-forecasting-with-deep-learning-complete-tutorial-d32c1e51cd91), PatchTST)。

+   **最佳质量**：所有上述选项 + 更多 [DeepAR](https://medium.com/towards-data-science/deepar-mastering-time-series-forecasting-with-deep-learning-bc717771ce85) 训练副本。更准确，但训练时间更长。

在下一节中，我们将通过在流行的时序数据集上使用 **fast_training** 来探索 AG-TS。

## 加载数据

我制作了一个笔记本，其中运行了文章中的代码。您可以在以下位置找到它：

[获取项目 #1](https://aihorizonforecast.substack.com/p/ai-projects)

> **注意**：这里我们将只展示一个最小示例。[项目 #1](https://aihorizonforecast.substack.com/p/ai-projects) 包含更多高级案例，包括深度学习模型、交叉验证等。

我们将使用来自 Kaggle 的旅游预测竞赛数据集（[Tourism forecasting competition](https://www.kaggle.com/competitions/tourism2/overview)），该数据集可以从 GluonTS 中[直接加载](https://zenodo.org/records/4656096)：

```py
pip install gluonts
pip install autogluon
```

```py
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

import os
import subprocess

from gluonts.dataset.repository import get_dataset, dataset_names
from gluonts.dataset.util import to_pandas
from gluonts.evaluation.metrics import mse
from autogluon.timeseries import TimeSeriesDataFrame, TimeSeriesPredictor

dataset = get_dataset("tourism_monthly")
```

**关于旅游月度数据集：**

+   该数据集包含 366 个时间序列。

+   它预先分割成训练和测试数据集。

+   **测试数据集**包含与原始数据相同的数据。

+   在**训练数据**中，每个时间序列末尾的最后`prediction_length`个时间步被移除。

+   我们的目标是预测接下来的 2 年=24 个月，因此我们考虑`prediction_length` = 24（也称为**预测范围**）。

**关于评估：**

+   将对每个测试序列的最后`prediction_length`个值进行测试评估。最终测试分数将是所有这些时间序列的平均值。

+   同样，验证将在每个训练序列的最后`prediction_length`个值上执行（随后进行平均）。我们将在稍后探索更复杂的验证技术。

+   我们将使用的评估指标是**MSE**。

接下来，让我们绘制旅游月度数据集中的第一个时间序列：

```py
train_entry = next(iter(dataset.train))
test_entry = next(iter(dataset.test))

test_series = to_pandas(test_entry)
train_series = to_pandas(train_entry)

fig, ax = plt.subplots(2, 1, sharex=True, sharey=True, figsize=(10, 7))

train_series.plot(ax=ax[0])
ax[0].grid(which="both")
ax[0].legend(["train series"], loc="upper left")

test_series.plot(ax=ax[1])
ax[1].axvline(train_series.index[-1], color="r")
ax[1].grid(which="both")
ax[1].legend(["test series", "end of train series"], loc="upper left")

plt.show()
```

![图 1：可视化我们的数据集的第一时间序列 - 顶部：训练时间序列，底部：测试时间序列](img/de9f5062d5bddbb2248f293cf64f834e.png)

**图 1：** *可视化我们的数据集的第一时间序列 – **顶部：** 训练时间序列，**底部：** 测试时间序列*

> **注意：** 在大多数时间序列库中，我们通常将数据分割成训练和测试数据集，作为两个独立的数据帧。在 AT-GS 中，如果将原始时间序列视为**测试**集，将原始时间序列减去`prediction_length(s)`视为**训练**集，数据整理会更简单。

## 预处理数据

在构建我们的模型之前，我们必须首先将我们的数据集转换为 AG-TS 可以理解的格式。

AG–TS 期望数据以“熔化”格式：*<**时间序列 ID，** **时间戳，** **目标**>.* 正确的格式应该看起来像这样：

![图 2：训练数据集](img/835e75ee673dba2c9cc26eb0c141bbbf.png)

**图 2：** *训练数据集*

接下来，我们将**训练**和**测试**pandas 数据帧转换为 Autogluon **TimeSeriesDataFrame**数据帧：

```py
train_data = TimeSeriesDataFrame.from_data_frame(
    train,
    id_column="item_id",
    timestamp_column="start"
)

test_data = TimeSeriesDataFrame.from_data_frame(
    test,
    id_column="item_id",
    timestamp_column="start"
)

test_data.head()
```

![图 3：_testdata 现在是一个 TimeSeriesDataFrame 实例，可以在 Autogluon fit()和 predict()函数中使用](img/18654c2ceb658192b79411b5b456f635.png)

**图 3：** _test*数据现在是一个 TimeSeriesDataFrame 实例，可以在 Autogluon fit()和 predict()函数中使用*

我们现在可以继续进行模型训练。

## 模型训练

AG-TS 提供了 4 个强大的集成预设。

让我们探索第一个预设，**fast_training** – 它训练以下模型：*Naive，*SeasonalNaive，*Theta，*ETS，*RecursiveTabular，*及其*集成*。

> ***注意：*** AG-TS 不断更新每个预设中使用的模型。例如，在即将到来的 AG-TS 1.0 版本中，**fast_training**也将包括 DirectTabular。

最重要的参数是：

+   模型将被保存的 **路径**，

+   **评估指标**（这里 *MSE*），

+   **时间限制**，这 **指示** AG-TS 在指定的时间框架内尽可能训练尽可能多的模型。**在这里，我们省略了这个参数——意味着 AG-TS 将运行直到所有模型完成训练。

```py
%%time
multiple_timeseries_path = "multiple-timeseries"
model_path_fast = "tourism-quarterly-fast"
path = os.path.join(multiple_timeseries_path, model_path_fast)

predictor = TimeSeriesPredictor(
    prediction_length=24,
    #path = "multiple_timeseries_path/tourism-quarterly-fast"
    path= path,
    target="target",
    eval_metric="MSE"
)

predictor.fit(
    train_data,
    presets="fast_training",
    random_seed=42
)
```

![图片](img/4b87c4fcef1d1e4d9de16f7c88c25100.png)

输出相当全面。

AG-TS 为每个模型提供了额外的详细信息——包括它们训练所需的时间以及哪个表现最好。在我们的案例中，*WeightedEnsemble* 具有最佳的验证分数，总运行时间约为 2:30 分钟。

> ***注意：*** AG-TS 将所有分数乘以 *`-1`*，这样更高的“负损失”对应着更好的分数。

## 模型评估

生成预测很简单：

```py
predictions = predictor.predict(train_data, random_seed=42)
predictions
```

![图片](img/6ac38612b1a307410df1aa2712a37a02.png)

我们为每个时间序列（_item*id*）的测试集获得了预测。

但更重要的是，由于 AG-TS 专注于概率预测，我们获得了两种类型的预测：

+   **点预测（均值）**：在预测时间范围内的每个时间步长的时间序列的期望值。

+   **分位数预测**：预测分布的分位数——作为预测区间。默认情况下，AG-TS 为分位数 `[0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9]` 输出预测。

随后，我们使用 AG-TS 的 `predictor.evaluate()` 方法计算验证 MSE 和测试 MSE。为了验证这些分数，我们还创建了我们的 `predictions_df` 数据框并手动计算测试 MSE：

```py
fast_valid_loss = predictor.evaluate(train_data)
fast_test_loss = predictor.evaluate(test_data)

predictions_df = pd.DataFrame({
    'item_id': test.groupby('item_id').tail(24)['item_id'].values,
    'predictions': predictions.reset_index()['mean'],
    'target': test.groupby('item_id').tail(24)['target'].values
})

predictions_df = predictions_df.groupby('item_id',sort=False).apply(lambda group: mse(group['target'], group['predictions'])).reset_index()
predictions_df.columns = ['item_id', 'MSE']

print(f"Validation loss: {fast_valid_loss},  Test loss: {fast_test_loss},  Test loss manual {predictions_df['MSE'].mean()}")

#Validation loss: -161640431.36874282,  Test loss: -54499463.986354746,  Test loss manual 54499463.986354746
```

如预期，我们手动计算的测试分数与 AG-TS 的一致。此外，我们还获得了与训练详细信息输出中显示的相同的验证损失（*WeightedEnsemble* 的分数）。

我最喜欢的命令是 `predictor.leaderboard()` —— 因为它清晰地简洁地显示了验证和测试数据的分数和预测时间：

```py
predictor.leaderboard(test_data, silent=True)
```

![图片](img/50a918297e668fda11db7b926c240da3.png)

这有多酷啊！

此外，请注意 **SeasonalNaive**。尽管在验证集中排名第四，但在测试集中实现了第二好的分数——考虑到它只是一个基线模型，这非常了不起！

## 绘制预测

最后，让我们绘制我们的数据集的第一个时间序列 **T1**。该图还说明了分位数水平 **P10** 和 **P90**：

![图 4：Item T1（我们的数据集的第一个时间序列）的快速训练预设预测](img/f34f6c8c60b8a3e4e8a2742068c3105c.png)

**图 4:** *Item T1（我们的数据集的第一个时间序列）的快速训练预设预测。*

预测非常准确。

此外，观察预测序列中较低点的更宽预测区间——这表明模型在这些区域的不确定性增加。

## 接下来是什么

这就完成了我们的 *快速训练* 预设基准。

由于我们希望保持文章的目的，我们只提供了一个最小示例来展示 AG-TS 的工作方式。

如果您想深入了解更**高级**的案例，包括：

+   使用强大的深度学习模型，

+   错误分析，

+   加载和保存模型，

+   交叉验证，

+   回测，

+   超参数调整，

+   添加协变量/静态/外生变量，

+   自定义预设，

欢迎查看[项目 #1](https://aihorizonforecast.substack.com/p/ai-projects)这里。我们也会在第二篇文章中探讨这些内容。

记住，AG-TS 有一个用户友好的 API，但仅使用默认设置有限制。对于我们的数据集，基本的统计集成效果很好。

## 结语

*AutoGluon–TimeSeries*是预测社区的一个杰出工具，建立在亚马逊在预测文献中的基础工作之上。

从本质上讲，*AG–TS*是一个强大且稳健的库，只需几行代码就能生成准确的预测。

* * *

## 感谢您的阅读！

+   在[Linkedin](https://www.linkedin.com/in/nikos-kafritsas-b3699180/)上关注我！

+   订阅我的[通讯](https://aihorizonforecast.substack.com/welcome)，AI Horizon Forecast！

> [**AutoGluon-TimeSeries：创建强大的集成预测 – 完整教程**](https://aihorizonforecast.substack.com/p/autogluon-timeseries-creating-powerful)

## 参考文献

[1] Shchur 等人，*AutoGluon–TimeSeries：用于概率时间序列预测的 AutoML* [2023]

[2] 旅游数据集 [`www.kaggle.com/c/tourism1`](https://www.kaggle.com/c/tourism1)，公有领域

文章中使用的所有图像均由作者创建
