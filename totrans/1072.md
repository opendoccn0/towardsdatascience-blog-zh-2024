# TFT：一个可解释的变换器

> 原文：[`towardsdatascience.com/tft-an-interpretable-transformer-70147bcf6212`](https://towardsdatascience.com/tft-an-interpretable-transformer-70147bcf6212)

## 简介

世界上每家公司都需要预测来规划其运营，无论它们在哪个行业运营。公司中有几个预测用例需要解决，例如，年度计划的销售，每月计划的语言代理的客户服务联系，sku 销售以规划生产和/或采购等等。

尽管有不同的应用场景，但它们都满足来自利益相关者的一个需求：**可解释性**！如果你过去为利益相关者部署了一个预测模型，你可能会遇到这样的问题：***“模型为什么做出这样的预测？”***

在这篇文章中，我探讨了 TFT，这是一种用于时间序列预测的可解释变换器。我还提供了 TFT 的逐步实现，用于使用 Darts（Python 的一个预测库）预测沃尔玛数据集中的每周销售额。最后，我展示了如何解释模型及其在沃尔玛数据集中 16 周预测范围内的性能。

![图 1：可解释人工智能（由作者使用 DALL-E 生成的图像）](img/a44659d827413bdebf9f8b587d88e57c.png)

图 1：可解释人工智能（由作者使用 DALL-E 生成的图像）

如往常一样，代码可在 [Github](https://github.com/rjguedes8/tft) 上找到。

## TFT：时序融合变换器

### 它是什么？

当涉及到时间序列预测时，通常它们不仅受其历史值的影响，还受其他输入的影响。它们可能包含复杂输入的混合，如静态协变量（即时间不变的特征，如产品的品牌），具有已知未来输入的动态协变量，如产品折扣，以及其他具有未知未来输入的动态协变量，如下周的访客数量。

已提出几种深度学习模型来处理时间序列预测中的多个输入，但它们通常是 *“黑盒”* 模型，不允许理解每个组件是如何影响预测结果的。

时序融合变换器 (TFT) [1] 是一种基于注意力的架构，它结合了多步预测和可解释的见解。它具有循环层来学习不同尺度的时序关系，自注意力层用于可解释性，变量选择网络用于特征选择，门控层用于抑制不必要的组件，其损失函数是分位数损失，用于生成预测区间。在图 2 中，你可以看到 TFT 架构，将在下一节中更详细地解释。

![图 2：TFT 架构（来源）](img/0d0a24f769ab7f58468714b8774ab3e6.png)

图 2：TFT 架构 ([来源](https://arxiv.org/pdf/1912.09363.pdf))

### 它是如何工作的？

TFT 包含 5 个主要组件：

**1. 门控机制** 由 **门控残差网络 (GRN**) 提供，它允许在需要时才应用非线性处理。这很重要，因为很难提前知道动态协变量和目标之间的非线性关系。当我们拥有小而噪声数据集时，更简单的模型可能更有益，可以跳过非线性过程。

GRN 的工作方式如下：

+   它从主要输入 ***a*** 和上下文向量 ***c***（静态编码器的结果——稍后解释）开始。

+   这些输入通过一个具有 ELU [2] 激活函数的 Dense 层，当 *W2,ω a + W3,ω c + b2,ω >> 0* 时，该激活函数充当恒等函数，而当 *W2,ω a + W3,ω c + b2,ω << 0* 时，充当常数。

+   然后其输出通过一个新的 Dense 层，该层产生 Gated Linear Units (GLUs) [3] 的输入。GLU 具有 sigmoid 激活函数，负责控制 GRN 对原始输入 ***a*** 的贡献程度。

+   由于 sigmoid 函数，GLU 可以产生一个 0 的输出，这将使模型跳过非线性贡献，层归一化（Layer Normalization）将仅接收跳转连接的原始 ***a***。

![图 3：门控残差网络内部结构及其工作原理（作者制作）](img/efff7aef5b1cca2c792d181196c7806f.png)

图 3：门控残差网络内部结构及其工作原理（作者制作）

**2. 变量选择网络 (VSN**) 帮助模型权衡每个静态和动态协变量的相关性和贡献。除了提供对预测最重要的特征外，它还执行特征选择，以移除任何可能对性能产生负面影响的不必要噪声输入。每种类型的输入（静态、过去和未来）都有自己的 VSN，如图 2 中的不同颜色所示。

输入特征在进入 VSN 之前被转换。分类输入被编码成一个 d 维嵌入向量，而数值特征被线性转换成一个 d 维向量。

之后，VSN 展开成两个分支：

**第一个分支：**

+   每个在时间 *t* 转换的特征 *E(j)* 都被连接成一个时间 *t* 的所有过去输入的向量，例如 [*E(1)t, E(2)t, …, E(j-1)t, E(j)t*]，其中 *j* 表示一个特定的特征。

+   这个向量被连接到一个上下文向量 ***c***，该向量通过一个 GRN，其中应用了之前解释的非线性 __ 变换。

+   GRN 的输出被传递到一个 Softmax 层，该层产生一个包含每个特征权重的向量。特征选择在这一步进行，因为 Softmax 可以产生从 0 到 1 的任何值。

![图 4：获取每个特征特征重要性的过程（作者制作）](img/ac7b0ce394bf7d60c83d337d779ae237.png)

图 4：获取每个特征特征重要性的过程（作者制作）

**第二个分支：**

+   在时间 *t* 的每个转换特征 *E* 都会输入一个独立的 GRN，通过非线性处理产生输出 *~E*。

![图 5：在时间 t 使用 GRN 对 E(j) 的转换（由作者制作）](img/e32949db02fe85b5711a8ca2bdedf9e6.png)

图 5：在时间 *t* 使用 GRN 对 E(j) 的转换（由作者制作）

**组合步骤**：

+   通过特征重要性向量和 *E* 的非线性变换，对两个向量进行逐元素组合，生成一个通过其相关性处理过的特征向量权重。

![图 6：特征权重和转换特征的组合（由作者制作）](img/e24d45dfb4cb116b2bbe4d3282c94c5a.png)

图 6：特征权重和转换特征的组合（由作者制作）

**3. 静态协变量编码器** 使用四个不同的 GRN 将静态协变量编码成四个不同的向量：

+   用于 VSNs 中时间变量选择的上下文向量 ***s***

+   用于 LSTM 编码器-解码器中局部处理时间特征的上下文向量 ***c*** 和 ***h***

+   用于在丰富层中用静态信息丰富时间特征的上下文向量 ***e***

![图 7：静态协变量编码器将静态协变量编码成 4 个不同的上下文向量，用于不同的用途（由作者制作）](img/1424bb82b0199e7621488cb365621d6e.png)

图 7：静态协变量编码器将静态协变量编码成 4 个不同的上下文向量，用于不同的用途（由作者制作）

**4. 时间处理** 在时间序列中非常重要，因为周围的观测值通常对未来预测最有用。这种局部上下文已经为基于注意力的架构所开发，然而它们仅适用于观测输入，不能同时处理已知未来输入。

为了克服这个问题，作者提出了一种序列到序列模型来处理过去和未来的已知输入。他们将 *过去输入* 输入 LSTM 编码器，将 *已知未来输入* 输入 LSTM 解码器。编码器和解码器还使用上下文向量 *c* 和 *h* 作为输入 __ s*o*，这样静态元数据就可以在创建时间特征时影响局部处理。

![图 8：LSTM 编码器-解码器模型（由作者制作）](img/998a1778f086b527fdbad93b6a1d8131.png)

图 8：LSTM 编码器-解码器模型（由作者制作）

编码器和解码器的输出与上下文向量 *e* 结合，并送入丰富层中的一个具有共享权重的独立 GRN，该 GRN 通过静态元数据增强时间特征。

![图 9：在丰富层中创建的最终时间特征（由作者制作）](img/6c66d46ea99662ae2c25efe65e8f31a3.png)

图 9：在丰富层中创建的最终时间特征（由作者制作）

最后，最终的时间特征，通过静态元数据进行了丰富，被输入到一个可解释的多头注意力层，该层学习每个时间步 *t* 相对于其前面的输入序列的相关性。

![图 10：与 t 相关的时间特征的时序可解释性（作者制作）](img/5b3f987273d2ba3e757c5798b5e7e6b1.png)

图 10：与 *t* 相关的时间特征的时序可解释性（作者制作）

**5. 分位数预测**是通过在每个时间步预测各种分位数来实现的。预测是通过时间融合解码器的输出的线性变换生成的。

![图 11：从 LSTM 解码器到执行分位数回归的 Denser 层的信流（作者制作）](img/f9b739c94288c659bafff3a1ff5c2611.png)

图 11：与 *t* 相关的时间特征的时序可解释性（作者制作）

## 如何在实际中使用和解释 TFT

本节将逐步介绍使用与我之前关于[TiDE](https://medium.com/towards-data-science/tide-the-embarrassingly-simple-mlp-that-beats-transformers-7db77d588079)的帖子中相同的数据集实现的 TFT，这是一个来自沃尔玛的每周销售数据集，可在[kaggle](https://www.kaggle.com/datasets/aslanahmedov/walmart-sales-forecast/data?select=train.csv)上找到（许可证 CC0：公共领域）。

我将使用[Darts](https://unit8co.github.io/darts/index.html)的实现来训练、预测和解释 TFT。

数据集包含 2 年 8 个月的每周销售额和 16 列：

+   *Store* – 店铺编号和其中一个静态协变量

+   *Dept* – 部门编号和另一个静态协变量

+   *Type* – 店铺类型和另一个静态协变量

+   *Size* – 店铺大小和最后一个静态协变量

+   *Date* – 时间序列的时序索引，它是每周的，它将被用来提取动态协变量，如周数和月份

+   _Weekly*Sales* – 目标变量

+   *IsHoliday* – 一个标识特定周是否有假期的动态协变量

+   *Temperature* – 一个与特定周平均温度相关的动态协变量

+   _Fuel*Price* – 一个与特定周燃料价格相关的动态协变量

+   *MarkDown 1,2,3,4 and 5* -一个与特定周平均折扣相关的动态协变量

+   *CPI* – 一个与消费者价格指数相关的动态协变量

+   *Unemployment* – 一个与失业率相关的动态协变量

我们首先导入库并定义全局变量，如日期列、目标列、静态协变量、动态协变量（用 0 填充）、动态协变量（用线性插值填充）、我们序列的频率、预测范围以及要使用的缩放器：

```py
import pandas as pd
import numpy as np
from datetime import timedelta
import matplotlib.pyplot as plt

from darts import TimeSeries
from darts.dataprocessing.pipeline import Pipeline
from darts.models import TFTModel
from darts.dataprocessing.transformers import Scaler
from darts.utils.timeseries_generation import datetime_attribute_timeseries
from darts.utils.likelihood_models import QuantileRegression
from darts.dataprocessing.transformers import StaticCovariatesTransformer, MissingValuesFiller

TIME_COL = "Date"
TARGET = "Weekly_Sales"
STATIC_COV = ["Store", "Dept", "Type", "Size"]
DYNAMIC_COV_FILL_0 = ["IsHoliday", 'MarkDown1', 'MarkDown2', 'MarkDown3', 'MarkDown4', 'MarkDown5']
DYNAMIC_COV_FILL_INTERPOLATE = ['Temperature', 'Fuel_Price', 'CPI', 'Unemployment']
FREQ = "W-FRI"
FORECAST_HORIZON = 16 # weeks
SCALER = Scaler()
TRANSFORMER = StaticCovariatesTransformer()
PIPELINE = Pipeline([SCALER, TRANSFORMER])
```

默认缩放器是 MinMax Scaler，但只要它有`fit()`、`transform()`和`inverse_transform()`方法，我们就可以使用 scikit-learn 中的任何缩放器。同样，对于默认为 scikit-learn 中的 Label Encoder 的转换器也是如此。

之后，我们加载我们的数据集，并添加那些我在数据集描述中提到的外生特征：

```py
# load data and exogenous features
df = pd.read_csv('data/train.csv')
store_info = pd.read_csv('data/stores.csv')
exo_feat = pd.read_csv('data/features.csv').drop(columns='IsHoliday')

# join all data frames
df = pd.merge(df, store_info, on=['Store'], how='left')
df = pd.merge(df, exo_feat, on=['Store', TIME_COL], how='left')
```

一旦数据集加载完毕，我们需要应用一些预处理来清理数据：

+   我们将时间列设置为*pd.datetime*。

+   我们将负值转换为 0（这些负值可能表示退货，但我没有花太多时间研究它，因为这不属于本文的范围）。

+   我们用 0 填充 Markdown 列中的缺失值，因为我们假设当值缺失是由于促销不足。

+   我们将标识特定周假期的布尔列转换为二进制列

+   我们将*Size*静态协变量从连续值转换为分类值。当大小低于百分位数 25 时为*‘small’*，当高于百分位数 75 时为*‘large’*，最后，当它在百分位数 25 和 75 之间时为*‘medium’*。

+   最后，我们只预测销售量最高的 7 家店铺以减少运行时间（我使用所有店铺运行了一次，训练 TFT 模型花费了 11 个小时 😅）。

```py
df[TIME_COL] = pd.to_datetime(df[TIME_COL])
df[TARGET] = np.where(df[TARGET] < 0, 0, df[TARGET]) # remove negative values
df[['MarkDown1', 'MarkDown2', 'MarkDown3', 'MarkDown4','MarkDown5']] = df[['MarkDown1', 'MarkDown2', 'MarkDown3', 'MarkDown4','MarkDown5']].fillna(0) # fill missing values with nan
df["IsHoliday"] = df["IsHoliday"]*1 # convert boolean into binary
df["Size"] = np.where(df["Size"] < store_info["Size"].quantile(0.25), "small",
                np.where(df["Size"] > store_info["Size"].quantile(0.75), "large",
                "medium")) # make size a categorical variable

# reduce running time by forecasting only top 7 stores
top_7_stores = df.groupby(['Store']).agg({TARGET: 'sum'}).reset_index().sort_values(by=TARGET, ascending=False).head(7)
df = df[df['Store'].isin(top_7_stores['Store'])]
```

数据清理完毕后，我们可以将数据分为训练集和测试集（我决定使用最后 16 周的数据作为测试集），并将 pandas 数据框转换为 Darts 时间序列格式。

+   使用`_TimeSeries.from_group*dataframe`函数，我们可以轻松定义静态协变量、我们的目标、时间参考列和序列的频率。

+   我还使用了`_fill_missing*dates*`参数，在有些序列之间有周间隔的情况下，将目标变量填充为 0。

```py
# 16 weeks to for test
train = df[df[TIME_COL] <= (max(df[TIME_COL])-timedelta(weeks=FORECAST_HORIZON))]
test = df[df[TIME_COL] > (max(df[TIME_COL])-timedelta(weeks=FORECAST_HORIZON))]

# read train and test datasets and transform train dataset
train_darts = TimeSeries.from_group_dataframe(
      df=train,
      group_cols=STATIC_COV,
      time_col=TIME_COL,
      value_cols=TARGET,
      freq=FREQ,  
      fill_missing_dates=True,
      fillna_value=0)
```

我们有历史数据以时间序列格式，因此现在是时候以相同的格式创建动态协变量了：

+   如前所述，我们使用`_fill_missing*dates*`参数，将`_fillna*value=0`应用于那些我认为数据缺失可以替换为 0 的动态协变量。

+   对于那些应该用插值替换的，如*Temperature*、*Fuel Price*、*CPI*和*Unemployment*，我们不设置`_fillna*value`参数，而是使用`MissingValuesFiller()`函数进行线性插值缺失值。

```py
# create dynamic covariates for each serie in the training darts
dynamic_covariates = []
for serie in train_darts:
    # add the month and week as a covariate
    covariate = datetime_attribute_timeseries(
        serie,
        attribute="month",
        one_hot=True,
        cyclic=False,
        add_length=FORECAST_HORIZON,
    )
    covariate = covariate.stack(
        datetime_attribute_timeseries(
            serie,
            attribute="week",
            one_hot=True,
            cyclic=False,
            add_length=FORECAST_HORIZON,
        )
    )

    store = serie.static_covariates['Store'].item()
    dept = serie.static_covariates['Dept'].item()

    # create covariates to fill with 0
    covariate = covariate.stack(
                TimeSeries.from_dataframe(df[(df['Store'] == store) &amp; (df['Dept'] == dept)], time_col=TIME_COL, value_cols=DYNAMIC_COV_FILL_0, freq=FREQ, fill_missing_dates=True, fillna_value=0)
            )

    # create covariates to fill with interpolation
    dyn_cov_interp = TimeSeries.from_dataframe(df[(df['Store'] == store) &amp; (df['Dept'] == dept)], time_col=TIME_COL, value_cols=DYNAMIC_COV_FILL_INTERPOLATE, freq=FREQ, fill_missing_dates=True)
    covariate = covariate.stack(MissingValuesFiller().transform(dyn_cov_interp))

    dynamic_covariates.append(covariate)
```

我们离使用 TFT 进行拟合和预测只有两步之遥！我们只需要缩放协变量、历史数据和编码静态协变量。

```py
# scale covariates
dynamic_covariates_transformed = SCALER.fit_transform(dynamic_covariates)

# scale data and transform static covariates
data_transformed = PIPELINE.fit_transform(train_darts)
```

我们已经准备好使用 TFT 进行训练和预测：

```py
TFT_params = {
    "input_chunk_length": 52, # number of weeks to lookback
    "output_chunk_length": FORECAST_HORIZON,
    "hidden_size": 2,
    "lstm_layers": 2,
    "num_attention_heads": 1,
    "dropout": 0.1,
    "batch_size": 16,
    "n_epochs": 3,
    "likelihood": QuantileRegression(quantiles=[0.25, 0.5, 0.75]),
    "random_state": 42,
    "use_static_covariates": True,
    "optimizer_kwargs": {"lr": 1e-3},
}

tft_model = TFTModel(**TFT_params)
tft_model.fit(data_transformed, future_covariates=dynamic_covariates_transformed, verbose=False)
pred = PIPELINE.inverse_transform(tft_model.predict(n=FORECAST_HORIZON, series=data_transformed, num_samples=50, future_covariates=dynamic_covariates_transformed))
```

### TFT：可解释性

TFT 是一个可解释的 Transformer，Darts 只需几行代码就提供了这个功能！

我们首先定义我们的解释器，它接收我们刚刚训练的模型以及我们想要解释的序列的历史数据及其动态协变量。在我们的案例中，我们将解释*Store 2 – Dept 2*的预测。

```py
from darts.explainability import TFTExplainer

explainer = TFTExplainer(
    tft_model,
    background_series=data_transformed[1],
    background_future_covariates=dynamic_covariates_transformed[1],
)
explainability_result = explainer.explain()
```

之后，我们可以通过其两个变体来解释模型：

**可变网络选择**

+   编码器重要性表明，季节性特征（周和月）对我们模型的重要性最高，其次是**IsHoliday**和**Markdown5**。

```py
plt.rcParams["figure.figsize"] = (10,5)
plt.barh(data=explainer._encoder_importance.melt().sort_values(by='value').tail(10), y='variable', width='value')
plt.xlabel('Importance')
plt.ylabel('Feature')
plt.title('Encoder Importance')
plt.show()
```

![图 12：编码器重要性（由作者制作）](img/6f1202e65f3cf41f3dd7609d3799a312.png)

图 12：编码器重要性（由作者制作）

+   解码器重要性表明，季节性特征（周和月）对我们模型的重要性最高*。

```py
plt.rcParams["figure.figsize"] = (10,5)
plt.barh(data=explainer._decoder_importance.melt().sort_values(by='value').tail(10), y='variable', width='value')
plt.xlabel('Importance')
plt.ylabel('Feature')
plt.title('Decoder Importance')
plt.show()
```

![图 13：解码器重要性（由作者制作）](img/91aa2cfe88a11057c5653af6db8f745f.png)

图 13：解码器重要性（由作者制作）

+   静态协变量重要性表明，我们基于商店**大小**创建的特征是最重要的静态协变量。

```py
plt.rcParams["figure.figsize"] = (10,5)
plt.barh(data=explainer._static_covariates_importance.melt().sort_values(by='value').tail(10), y='variable', width='value')
plt.xlabel('Importance')
plt.ylabel('Feature')
plt.title('Static Cov Importance')
plt.show()
```

![图 14：静态协变量重要性（由作者制作）](img/357e787e0202c67b760b9bde0996d9fd.png)

图 14：静态协变量重要性（由作者制作）

**时间多头注意力层**

此图显示了历史数据在预测时间范围内每个时间步的重要性，并且正如预期的那样，我们离截止日期越近，过去值的重要性就越高。

```py
explainer.plot_attention(explainability_result, plot_type="all", show_index_as='time')
```

![图 15：历史数据重要性（由作者制作）](img/eb4dcce46fd3bd2532477f015e0fee16.png)

图 15：历史数据重要性（由作者制作）

### TFT：性能

对于**Store** 2 和**Dept** 2，我们的模型在测试集中有 3.58%的 MAPE 和 3220.08 的 RMSE 性能。

它成功地正确预测了大多数的下降和峰值，正如你在图 16 中可以看到的，只有 2 个实际值超出了分位数范围。

```py
from darts.metrics import mape, rmse

def eval_model(val_series, pred_series):

    # plot actual series
    plt.figure(figsize=(9, 6))
    val_series[: pred_series.end_time()].plot(label="actual")

    # plot prediction with quantile ranges
    pred_series.plot(
        low_quantile=0.25, high_quantile=0.75, label=f"{int(0.25 * 100)}-{int(0.75 * 100)}th percentiles"
    )

    plt.title(f"MAPE: {round(mape(val_series, pred_series),2)}% | RMSE: {round(rmse(val_series, pred_series),2)}")
    plt.legend()

eval_model(test_darts[1], pred[1])
```

![图 16：Store 2 Dept 2 的 TFT 性能（由作者制作）](img/dd1caabcdaabee7af91c47091bb47898.png)

图 16：Store 2 Dept 2 的 TFT 性能（由作者制作）

## 结论

随着时间的推移，最先进模型的复杂性一直在增加，这使得对于没有 AI 背景的观众来说很难解释它们是如何工作的。

无论你在组织中部署哪种类型的模型，无论是简单的分类器还是复杂的 LLM，你的利益相关者最终都会问你“***为什么模型会做出这样的预测？***”。因此，当研究一个模型来解决业务问题时，不仅是一个准确性的问题，也是一个可解释性的问题。

在本文中，我们探索了一种时间序列 Transformer 模型，该模型能够提供关于影响预测的因素以及如何解释它们的见解。

**保持联系**：[LinkedIn](https://www.linkedin.com/in/rafaelguedes97/)，[Medium](https://medium.com/@rjguedes97)

## 参考文献

[1] Bryan Lim, Sercan O. Arik, Nicolas Loeff, Tomas Pfister. 时间融合变换器用于可解释的多时间范围时间序列预测。arXiv:1912.09363，2020。

[2] Djork-Arné Clevert, Thomas Unterthiner, Sepp Hochreiter. 通过指数线性单元（ELUs）实现快速准确的深度网络学习。arXiv:1511.07289，2016。

[3] Yann N. Dauphin, Angela Fan, Michael Auli, David Grangier. 使用门控卷积网络进行语言建模。arXiv:1612.08083, 2017.
