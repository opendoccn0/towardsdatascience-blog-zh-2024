# MMM：营销组合建模和 ROAS 的贝叶斯框架

> 原文：[`towardsdatascience.com/mmm-bayesian-framework-for-marketing-mix-modeling-and-roas-ccade4005bd5`](https://towardsdatascience.com/mmm-bayesian-framework-for-marketing-mix-modeling-and-roas-ccade4005bd5)

*本文与 Rafael Guedes 共同撰写。*

## 简介

可扩展的互联网业务依赖于营销来推动增长。不仅如此，当然，但在一定规模上，很少有公司能负担得起在获取客户方面不极端高效。公司正在大力投资，将人工智能（AI）能力引入营销的两个热门话题是媒体组合建模（MMM）和客户终身价值（LTV）预测。这两个话题都集中在提高组织在营销上投入的投资回报率。本文涵盖了 MMM 是什么以及应用它的最佳实践。

MMM 是一种技术，允许营销团队衡量其投资的成效以及它们如何推动对话。由于可用的广告平台激增，这项任务的复杂性在过去几年中迅速增加。这种现象将潜在客户分散到不同的媒体渠道中，我们可以将其分为线下或线上类别。传统的线下渠道与数字支持脱节，范围从报纸、广播、电视广告和优惠券到贸易展会的展位。在线渠道爆炸式增长，公司使用许多渠道，例如电子邮件、社交媒体、有机搜索、付费搜索、联盟营销和网红营销。

一个重要的注意事项是，一个好的 MMM 需要同样精确的数据驱动归因模型，即哪些渠道有助于获取特定的客户。此外，请注意，虽然归因是在用户级别执行的，但 MMM 通常应用于获取渠道级别。数据驱动归因超出了本文的范围。

在本文中，我们的重点是双重的。首先，我们开发了一个贝叶斯模型，旨在提高每个媒体渠道表现的透明度。其次，我们优化预算分配，以最大化我们感兴趣的可变因素，在这种情况下是收入。除了提供贝叶斯方法在 MMM 中如何工作的详细视图外，我们还通过使用公共数据集来实施和应用它进行了说明。我们测试了模型的准确性，并计算了每个渠道的广告支出回报率（ROAS）。最后，我们优化了三个渠道的假设预算，以最大化收入。

![图 1：营销组合建模 - 优化不同媒体渠道的预算（作者与 DALL-E 共同创作）](img/bc8b06638b80e7b7b62e695cb9c9a13b.png)

图 1：营销组合建模 – 优化不同媒体渠道的预算（作者与 DALL-E 共同创作）

如往常一样，代码可在我们的[GitHub](https://github.com/zaai-ai/lab)上找到。

## 媒体组合建模：它是什么？

MMM 通过衡量其广告渠道的有效性并提供媒体支出如何影响销售的透明度，为全球各地的组织赋能。这些模型通过优化感兴趣的特定目标变量，如销售额、广告支出回报率（ROAS）、收入、转化率、生命周期价值（LTV）等，在支持跨渠道预算分配的决策过程中发挥着重要作用。

在过去的几年里，已经进行了许多研究，并提出了几个模型来尝试模拟支出对感兴趣变量的影响 [1]。这些模型基于按地理区域汇总的每周或月度数据。我们感兴趣的是建模我们的因变量与上述定义的一个或多个感兴趣变量以及自变量之间的关系。一些自变量是显而易见的，例如，跨渠道的广告支出。我们还可以将我们的方法扩展到包括来自价格、产品分销、通货膨胀、天气、季节性和市场竞争等进一步的相关效应。

传统方法依赖于回归方法从相关性中推断因果关系。然而，销售额对媒体支出的反应并非线性——存在饱和现象，这意味着在高水平支出时回报递减。此外，广告存在滞后或延续效应，意味着前几周的花费可能会影响随后几周的销售。

![图 2：广告饱和曲线和广告滞后效应的示例（作者提供）](img/3f4c4759abefea9d0e7236d601332f09.png)

图 2：广告饱和曲线和广告滞后效应的示例（作者提供）

## 媒体混合建模的贝叶斯方法

可以定义贝叶斯方法来考虑饱和/形状和滞后/延续效应。

在深入模型细节之前，让我们定义一个假设数据集，以便更好地理解模型所采用的变量。假设我们有一个国家层面的每周数据，其中每一行代表一个**周**（t），每一列代表一个**媒体渠道**（m）或一个**控制变量**（c），例如季节性或产品价格。渠道 m 在周 t 的媒体支出定义为 Xt,m，同一周的控制变量定义为 Zt,c。

![表 1：假设的每周数据集，包含 3 个媒体渠道、一个控制变量和目标变量（销售额）](img/5079422c2040a53d065455ceadbfbe0b.png)

表 1：假设的每周数据集，包含 3 个媒体渠道、一个控制变量和目标变量（销售额）

## 滞后或延续效应

累积效应通过一个称为 **adstock** [1] 的函数进行建模。这个函数创建了一个特定渠道支出的累积效应。它通过当前周和前 *L-1* 周的媒体支出的加权平均来转换其时间序列。*L* 是特定媒体渠道的累积效应的最大持续时间，它在估计加权平均方程中的权重 *Wm* 中起着重要作用。

![方程式 1：模拟累积效应的 Adstock 函数](img/7b77306b37fac983fc14e76a978a9320.png)

方程式 1：模拟累积效应的 Adstock 函数

*L* 可以在不同的媒体渠道中设置不同。它是一个由专家定义的超参数。如果对于某个特定渠道没有先前的信息，作者建议将 *L* 设置为一个较大的数字，例如 13，以捕捉潜在的严重滞后效应。

定义权重的方程可以有两种不同的形式：

1.  **即时/几何 Adstock [2]** 当广告效应的峰值与广告曝光同时发生，即我们在增加媒体渠道支出同一周看到销售峰值。在方程式 2 中，αm 是广告效应的保留率。

![方程式 2：几何衰减函数](img/7cb9d41f071e35a7d31ce1c188811980.png)

方程式 2：几何衰减函数

1.  **延迟 Adstock [1]** 当广告效应的峰值需要更长的时间来建立，并且不会立即影响销售时。在方程式 3 中，θm 是峰值效应的延迟。

![方程式 3：延迟 Adstock 函数](img/71e551b413489f42c53cdea190587799.png)

方程式 3：延迟 Adstock 函数

让我们选取我们的假设数据集，并计算 Facebook 通道的**即时**和**延迟 Adstock**。首先，我们在数据集中增加了 5 周。我们考虑的保留率（αm）为 80%，峰值延迟（θm）为 5 周。之后，我们计算即时效应的权重和延迟效应的权重，以得到第 8 周的即时和延迟 Adstock 的最终值。

![表 2：Facebook 的即时和延迟 Adstock 计算](img/ab15eefa8bf9f0fc793c38d7b4817fa0.png)

表 2：Facebook 的即时和延迟 Adstock 计算

图 3 展示了每周支出对第 8 周销售量的贡献程度。

![图 3：我们假设的 Facebook 支出的即时和延迟 Adstock 效应（图片由作者提供）](img/9179eca6f7c705ee6ecbdb7c84fd8bca.png)

图 3：我们假设的 Facebook 支出的即时和延迟 Adstock 效应（图片由作者提供）

## 饱和度或形状效应

饱和度或形状效应通过将媒体支出通过一个曲率函数（如逻辑饱和函数 [3]）进行转换来建模。它定义如下：

![方程式 3：逻辑饱和函数](img/1b877fb4ebfe818d46b6367bdc82e7cd.png)

方程式 3：逻辑饱和函数

其中 *x* 代表媒体支出，而 *λ* 控制饱和曲线的陡峭程度，即决定媒体支出效果饱和的速度。因此，我们可以将低 *λ* 值解释为响应函数的更渐进增加，这意味着媒体支出在较大范围内具有显著效果。相反，较高的 *λ* 值会导致支出回报递减。图 4 清晰地展示了这些不同的行为。

![图 4：基于不同参数的逻辑饱和函数（来源）](img/fd99432c2577df956cc5bd2fa0b4deaf.png)

图 4：基于不同参数的逻辑饱和函数（[来源](https://www.pymc-marketing.io/en/latest/api/generated/pymc_marketing.mmm.transformers.logistic_saturation.html)）

由于这些参数对于每个渠道的行为都非常具体，因此很难知道我们应该为模型使用哪些参数。尽管如此，在贝叶斯方法中，这些参数是通过先验分布来估计的。因此，模型选择给定数据的可能性最大的参数值。因此，我们必须设置一个分布而不是一个单一值。

## 结合 Carryover 和形状效应

如前两节所述，为了建模 Carryover 和形状效应，我们需要对每个渠道的媒体支出应用转换。这引发了应该先应用哪种转换的问题。作者建议：

+   如果媒体支出在特定时间段内高度集中，则形状效应会遵循 Carryover。

+   如果媒体支出在多个时间段内均匀分布，则 Carryover 会遵循形状效应。

由于组织通常倾向于集中其营销活动，最常见的方法是结合 Carryover → 形状效应。

话虽如此，第 *t* 周的因变量销售 *y* 可以通过媒体支出和控制变量的线性组合来建模。我们还使用回归系数 β 来建模不同媒体渠道的不同效应。

![方程 4：结合 Carryover → 形状效应和控制变量的销售建模](img/3ee84f633d0ea4ae5ee64e033de00c87.png)

方程 4：结合 Carryover → 形状效应和控制变量的销售建模

其中 𝛂 是截距。函数 f*(xm,t)* 编码了考虑广告库存（Carryover）和饱和效应的媒体对目标变量的贡献。γ*c* 是控制变量 Z*t,c* 的影响，而 e*t* 是白噪声。

## 贝叶斯模型

贝叶斯方法首先为模型参数定义先验分布，反映在考虑数据之前的初始信念。当引入新数据时，计算似然函数，它表示在给定参数的情况下观察数据的概率。在这种情况下，数据包括媒体渠道 *X* 和控制变量 *Z*，它们解释了因变量 *y*。使用贝叶斯定理，通过结合先验分布和似然函数获得后验分布。

作者们由于 Gibbs 抽样 [4] 在选择每个媒体渠道 (*X*) 和控制变量 (*Z*) 的参数值时的采样效率而依赖它。

![方程 6：在给定媒体渠道 (X)、控制变量 (Z) 和因变量 (y) 的条件下最大化参数向量 (Φ) 的似然](img/a5c2d65893b1189c05fa9718ac9ee022.png)

方程 6：在给定媒体渠道 (*X*)、控制变量 (*Z*) 和因变量 (*y*) 的条件下最大化参数向量 (Φ) 的似然

记住，当数据携带强烈信息并具有清晰模式时，模型在估计参数时对先验分布的依赖性较小。

尽管如此，作者们提供了一些关于如何为每个参数定义先验分布的指导：

+   **保留率 (α)** 被限制在 0, 1[ 范围内，并且应该在 [0, 1[ 范围内定义先验，例如贝塔分布或均匀分布。

![图 5：Beta 分布 (来源)

图 5：Beta 分布 ([来源](https://en.wikipedia.org/wiki/Beta_distribution))

+   **延迟参数 (θ)** 通常被限制在 [0, *L*-1] 范围内，并且应该有如均匀分布或缩放贝塔分布这样的先验。

![图 6：均匀分布 (来源)](img/98c3d9bd6b55bf90705a485caf2084a7.png)

图 6：均匀分布 ([来源](https://en.wikipedia.org/wiki/Continuous_uniform_distribution))

+   **Gamma (γ) 和截距** 通常由正态分布建模。

![图 7：正态分布 (来源)](img/52fdb13c4c306b9a964f82b89bca30ab.png)

图 7：正态分布 ([来源](https://en.wikipedia.org/wiki/Normal_distribution))

+   **Lambda (λ)** 通常由伽马分布建模。

![图 8：伽马分布 (来源)](img/d56d577663fb30cc13f309a23633df66.png)

图 8：伽马分布 ([来源](https://en.wikipedia.org/wiki/Gamma_distribution))

+   **回归系数 (β)** 通常由非负先验分布（如正态分布）建模，因为媒体支出不会对 *y* 产生负面影响。

![图 9：半正态分布 (来源)](img/7298764d0810a6339980254c03d58eab.png)

图 9：半正态分布 ([来源](https://en.wikipedia.org/wiki/Half-normal_distribution))

## 使用 PyMC 进行贝叶斯媒体混合建模

本节在[Kaggle](https://www.kaggle.com/datasets/yasserh/advertising-sales-dataset/code)的公共数据集上实现了一个贝叶斯模型，该数据集在[CC0: 公共领域](https://creativecommons.org/publicdomain/zero/1.0/)许可下。此数据集包含关于三个不同媒体渠道（电视、广播和报纸）的支出以及同一时期的销售信息。

数据集由以下内容组成：

+   `ID` – 识别一行；

+   `电视广告预算（$）` – 在电视上的广告支出；

+   `广播广告预算（$）` - 广播广告的支出；

+   `报纸广告预算（$）` – 在报纸上的广告支出；

+   `销售（$）` – 目标变量。

适配的贝叶斯模型将帮助我们计算每个渠道的 ROAS、留存率和饱和度效应。除此之外，它还将帮助我们优化未来几周预算的分配。

为了估计模型的可靠性，我们将评估模型基于每个媒体渠道的支出和控制变量，在未见数据上对因变量的建模效果如何。我们求助于回归指标，如平均绝对误差（MAE）。在基准测试方面，我们使用一个简单的模型，该模型始终预测训练数据的平均值。顺便说一下，当没有 MMM 可用时，公司通常会依赖这个模型。

我们首先导入库：

```py
%matplotlib inline
%load_ext autoreload
%autoreload 2
import arviz as az
import datetime
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np
import utils
from pymc_marketing.mmm.delayed_saturated_mmm import DelayedSaturatedMMM
from sklearn.metrics import mean_absolute_error
```

然后，我们加载数据集并执行一些基本预处理任务。我们简化了列名，并基于 ID 添加了一个新的日期列。这有助于丰富数据集，增加控制变量，如季节性和趋势。

```py
# load data and rename columns
df = pd.read_csv('data/data.csv')
df = df.rename(columns={'Unnamed: 0': 'id', 'TV Ad Budget ($)':'tv', 'Radio Ad Budget ($)': 'radio', 'Newspaper Ad Budget ($)': 'newspaper', 'Sales ($)': 'sales'})

# create datetime column
df['ds'] = df['id'].apply(lambda x: pd.to_datetime("2024-02-26")-datetime.timedelta(weeks=len(df)-x))
```

之后，我们进行一些探索性数据分析，以了解数据内部的相关性：

**1.** 我们评估了因变量与每个媒体渠道之间的相关性。

+   `电视`是与销售最相关的特征，而`报纸`是最不相关的。

```py
corr_matrix = df[['sales', 'tv', 'radio', 'newspaper']].corr()
sns.heatmap(corr_matrix, annot=True, cmap='Blues')
plt.show()
```

![图 10：相关性矩阵（作者提供）](img/4d36a9f7bea362c101ab792b3b3d83a6.png)

图 10：相关性矩阵（作者提供）

**2.** 我们绘制销售与每个媒体渠道的对比图，以评估支出高峰和销售高峰之间是否存在任何滞后效应：

+   销售没有明显的趋势或季节性。

+   `电视`广告的影响似乎对销售有即时影响。

+   `广播`广告的影响似乎也对销售有即时影响。例如，在 2022 年的第 1、2 和 3 周，由于`电视`广告值较低，我们看到了两次销售高峰，这与`广播`广告的高峰相匹配。

+   来自`报纸`广告的影响似乎有 1-2 周的滞后，但由于`电视`和`广播`广告同时进行，因此很难判断。

```py
# only sales
utils.line_plot(df.copy(), ['sales'], 'Sales over Time')

# sales vs tv spends
utils.line_plot(df.copy(), ['sales', 'tv'], 'Sales vs TV over Time')

# sales vd radio spends
utils.line_plot(df.copy(), ['sales', 'radio'], 'Sales vs Radio over Time')

# sales vs newspaper spends
utils.line_plot(df.copy(), ['sales', 'newspaper'], 'Sales vs Newspaper over Time')
```

![图 11：时间序列图（作者提供）](img/82d93958256859b0832a411b5281f4bd.png)

图 11：时间序列图（作者提供）

在完成 EDA 后，我们可以开始准备建模部分，通过：

**1.** 将数据分为训练集和测试集：

```py
train_df = df.sort_values(by='ds').iloc[:-5,:]
test_df = df.sort_values(by='ds').iloc[-5:,:]
```

**2.** 使用我们之前生成的每周数据来提取控制变量，如趋势和季节性。

+   我们求助于 Meta 的时序模型 `Prophet` 来分解我们的时间序列为趋势和季节性，并将这些作为控制变量。

```py
seasonality, trend = utils.extract_trend_seasonality(train_df, 'sales', 5)
train_df.loc[:, 'seasonality'] = seasonality[:-5]
test_df.loc[:,'seasonality'] = seasonality[-5:]
train_df.loc[:,'trend'] = trend[:-5]
test_df.loc[:,'trend'] = trend[-5:]
```

![图 12：趋势和年度季节性（作者提供）](img/839195c1e20da3cd41747fa1248a1f75.png)

图 12：趋势和年度季节性（作者提供）

**3.** 为模型设置不同的超参数。这些参数可以通过传统的机器学习超参数搜索来定义。我们通过改变 `dist`、`mu` 和 `sigma` 值来优化一些回归指标。记住，更高的标准差值（`sigma`）在搜索最佳参数时给模型更多的自由度。

```py
my_model_config = {'intercept': {'dist': 'Normal', 'kwargs': {'mu': 0, 'sigma': 2}},
 'beta_channel': {'dist': 'HalfNormal', 'kwargs': {'sigma': 2}},
 'alpha': {'dist': 'Beta', 'kwargs': {'alpha': 1, 'beta': 3}},
 'lam': {'dist': 'Gamma', 'kwargs': {'alpha': 3, 'beta': 1}},
 'likelihood': {'dist': 'Normal',
  'kwargs': {'sigma': {'dist': 'HalfNormal', 'kwargs': {'sigma': 2}}}},
 'gamma_control': {'dist': 'Normal', 'kwargs': {'mu': 0, 'sigma': 2}},
 'gamma_fourier': {'dist': 'Laplace', 'kwargs': {'mu': 0, 'b': 1}}}
```

![图 13：我们模型的 Kruschke 图（作者提供）](img/a9ea8cda1cb6d204c6eedaeedb2da4eb.png)

图 13：我们模型的 Kruschke 图（作者提供）

在图 13 中，我们展示了我们实现的模型的 Kruschke 图。它提供了我们之前定义的简洁概述。阅读此类图时需要考虑几个方面。请注意，我们在每个节点中找到变量及其相应的分布。例如，包含 α 的圆表示一个 beta 分布，如之前定义。阴影节点表示观测变量。圆角框表示重复。例如，由于我们有三个获取渠道，我们为每个渠道设置了一组独特的 α、β 和 λ 参数。箭头表示依赖关系。在我们的模型中，有两个箭头指向似然函数：一个表示对 `mu` 参数的依赖，另一个表示对 `sigma` 参数的依赖。`mu` 参数本身还有三个额外的依赖。回想一下，我们选择通过整合留存效应、形状效应和控制变量来模拟销售。

现在我们已经定义了训练集、测试集和模型配置，我们可以启动贝叶斯模型并将其拟合到训练数据中。

+   媒体渠道 `["tv", "radio", "newspaper"]`

+   控制变量 `["seasonality", "trend"]`

+   从探索性数据分析（EDA）中，最大广告库存滞后（延迟参数）似乎不超过 2。

```py
mmm = DelayedSaturatedMMM(
    model_config=my_model_config,
    sampler_config={"progressbar": True},
    date_column="ds",
    channel_columns=["tv", "radio", "newspaper"],
    control_columns=["seasonality", "trend"],
    adstock_max_lag=2,
)

mmm.fit(X=train_df[['ds', 'tv', 'radio', "newspaper", "seasonality", "trend"]], y=train_df['sales'], target_accept=0.95, chains=4, random_seed=42)
```

在拟合模型后，我们可以通过比较采样预测（蓝色）和真实值（黑色）来检查模型与训练数据的拟合程度。在我们的案例中，它们很好地对齐。

```py
mmm.sample_posterior_predictive(train_df[['ds', 'tv', 'radio', "newspaper", "seasonality", "trend"]], extend_idata=True, combined=True)
mmm.plot_posterior_predictive(original_scale=True);
```

![图 14：采样预测与实际值对比（作者提供）](img/0ee853a0018db5645eada056eb2c9ba2.png)

图 14：采样预测与实际值对比（作者提供）

现在，我们可以开始使用几种方法来解释模型：

**1.** 检查参数估计：

+   `Radio` 的投资回报率似乎最高，因为其系数（beta）最高（1.185），其次是 `TV` 和 `Newspaper`。

+   保留率 α 对于 `TV` 为 3.2%，对于 `Radio` 为 2.3%，对于 `Newspaper` 为 23.9%。

```py
az.summary(data=mmm.fit_result,
    var_names=[
        "intercept",
        "likelihood_sigma",
        "beta_channel",
        "alpha",
        "lam",
        "gamma_control",
    ],
)
```

![表 3：模型参数的后验分布](img/aae3f0ffc9a3186d10220b8c4e1ee120.png)

表 3：模型参数的后验分布

+   在“电视”上的饱和率λ较高（3.138），占总支出的 73%。在图 12 中，我们可以更轻松地比较三个渠道的饱和率。

![图 15：每个渠道λ参数的后验分布（作者提供）](img/bab6a08afeffabda85db6cf662e3cd17.png)

图 15：每个渠道λ参数的后验分布（作者提供）

**2.** 检查渠道贡献和 ROAS：

+   ROAS 是通过将其中一个媒体渠道的支出设置为零来评估预测销售额与当前销售额相比的变化情况。例如，如果我们将“报纸”的媒体支出设置为零，我们并不期望销售额会有大幅下降。因此，其 ROAS 会较低。

+   尽管由于支出较高，“电视”的贡献最高，但我们可以看到模型预测“广播”的 ROAS 更高。

```py
# channel contribution
fig = mmm.plot_channel_contribution_share_hdi(figsize=(7, 5))

# ROAS calculation
utils.plot_ROAS(mmm, train_df, ["tv", "radio", "newspaper"])
```

![图 16：渠道贡献和 ROAS（作者提供）](img/228c648c38a6adeffa783951594b3e31.png)

图 16：渠道贡献和 ROAS（作者提供）

**3.** 最后，我们还可以通过考虑延续效应和饱和效应，评估如果我们增加每个渠道 50%的广告支出会发生什么。

X 轴是输入渠道数据百分比级别：

+   当=1 时，我们有模型输入支出数据。

+   当=1.5 时，我们有如果增加支出 50%时贡献会是多少。

“报纸”似乎已经达到其饱和点，因为支出增加 50%不会带来更多的贡献。

根据“广播”和“电视”两条线的斜率，“广播”似乎比“电视”饱和度低得多。

```py
plt.rcParams["figure.figsize"] = (20,5)
mmm.plot_channel_contributions_grid(start=0, stop=1.5, num=12);
```

![图 17：假设分析增加支出时每个渠道获得多少贡献（作者提供）](img/855bbb3df6a31e8ad9c02721eb21f6d7.png)

图 17：假设分析增加支出时每个渠道获得多少贡献（作者提供）

为了理解我们的结论是否有效，我们可以使用我们的测试集来评估我们的模型根据媒体渠道和控制变量预测未来销售额的能力。为此，我们使用 MAE 并将其与一个朴素模型进行比较。

+   我们的目标平均值为 13.8 时，MAE 为 2.01。

+   我们有比基线低 58%的误差。

```py
y_out_of_sample = mmm.sample_posterior_predictive(X_pred=test_df[['ds', 'tv', 'radio', "newspaper", "seasonality", "trend"]], extend_idata=False)
y_pred = [np.median(x) for x in y_out_of_sample['y']]

print(f"MAE: {mean_absolute_error(test_df['sales'], y_pred)} for an average target of {test_df['sales'].mean()}")
print(f"MASE: {mean_absolute_error(test_df['sales'], y_pred)/mean_absolute_error(test_df['sales'], [train_df['sales'].mean()]*5)}")
```

> MAE：平均目标为 13.8 的 2.008733107943637，MASE：0.41701581608539257

回归结果显示，该模型是可靠的，并且很好地根据媒体渠道和控制变量对销售额进行了建模。

## 预算分配

由于我们假设支出对销售额的影响不是线性的，它会在某个点饱和。因此，我们需要确定哪个饱和函数更适合我们的数据。我们有两种函数选项来模拟饱和：

+   **Sigmoid 函数**，其中α（alpha）是饱和点，这意味着增加支出不会增加销售额，而λ（lambda）影响曲线的斜率，较高的值会使曲线更陡峭。

![方程 7：sigmoid 函数](img/97879ec68fb2d429e58ddb36222899c6.png)

方程 7：sigmoid 函数

+   **Michaelis-Menten 函数**，其中 α（alpha）是渠道可能的最大贡献，λ（lambda）是曲线调整方向的时刻，即斜率。

![方程 8：Michaelis-Menten 函数](img/230ee631bf67346c058ff17179a0a495.png)

方程 8：Michaelis-Menten 函数

为了确定哪个曲线更适合我们的数据，我们将使用我们的拟合 MMM 来计算每个函数的参数。然后，我们将绘制这两个函数，并直观地检查哪个拟合得更好。

+   对于我们的特定用例，sigmoid 函数表现更好。

```py
# plot and extracting alpha and lambda
sigmoid_response_curve_fig = mmm.plot_direct_contribution_curves(show_fit=True)
sigmoid_params = mmm.compute_channel_curve_optimization_parameters_original_scale(method='sigmoid')

mm_response_curve_fig = mmm.plot_direct_contribution_curves(show_fit = True, method='michaelis-menten')
mm_params = mmm.compute_channel_curve_optimization_parameters_original_scale(method='michaelis-menten')
```

![图 18：sigmoid 和 Michaelis-Menten 拟合（作者图片）](img/f5602e648df5bd789f35c0cdeafdf996.png)

图 18：sigmoid 和 Michaelis-Menten 拟合（作者图片）

现在我们已经得到了每个媒体渠道的 sigmoid 参数（α 和 λ），我们知道每个渠道的饱和点。因此，额外的支出不会增加回报，而投资于另一个渠道的金额可以产生预期的效果。

我们可以使用一个算法来根据渠道饱和度、可用总预算以及每个渠道的预算约束来优化预算分配。PyMC 实现了序列最小二乘二次规划（SLSQP）。它最大化所有渠道的总贡献，同时考虑这三个变量：

+   总预算限制；

+   每个渠道的最小和最大支出限制；

+   饱和曲线。

```py
result_sigmoid = mmm.optimize_channel_budget_for_maximum_contribution(
    method = 'sigmoid', #define saturation function
    total_budget = 500, # total budget
    parameters = sigmoid_params, # sigmoid parameters extracted previously
    budget_bounds = {'tv': [75, 296], 'radio': [10, 300], 'newspaper': [1, 25]} # budget constraints by channel
)
```

![表 4：优化后的预算分配](img/a7ffb5e498bfc8861612d36bc3853ce5.png)

表 4：优化后的预算分配

表 4 显示了我们的预算分配结果，其中`Radio`是估计贡献最高的渠道，`TV`是我们建议投入最高预算的渠道。

## 市场不确定性下的预算分配

在当前经济中，我们面临着许多不确定性。因此，我们必须设计一个预算分配策略，以适应各种场景。

让我们考虑三种不同的场景：

+   **初始**：经济保持稳定，预算分配与上一节计算相同。

+   **场景 2**：经济进入衰退期，我们的预算削减了 40%

+   **场景 3**：经济变得更加有利，开始增长，我们的预算增加了 20%

我们将使用相同的拟合 MMM 模型和相同的 sigmoid 参数来优化这些不同场景下的预算分配。我们将使用之前相同的代码，但这次我们将循环不同的场景以减少或增加可用预算。

```py
scenarios_result = []
total_budget = 500
channels = ['tv', 'radio', 'newspaper']

for scenario in np.array([0.6, 1.2]):
    scenarios_result.append(
        mmm.optimize_channel_budget_for_maximum_contribution(
            method="sigmoid",  # define saturation function
            total_budget=total_budget * scenario,
            parameters=sigmoid_params,
            budget_bounds={
                channel: [1, total_budget * scenario] for channel in channels
            },
        ).to_dict()
    )
_ = mmm.plot_budget_scenearios(
    base_data=result_sigmoid, method="sigmoid", scenarios_data=scenarios_result
)
```

如图 19 所示，在衰退情景下，与初始情景相比，分配给`电视`的预算比`广播`显著减少。这是预期的，因为正如我们之前看到的，`广播`的 ROAS 更高。另一方面，在增长情景下，分配给`电视`和`广播`的预算增加相似。

![图 19：不同情景下的预算分配（作者图片）](img/2098b4d502a999e1f38f4b6d85f2c575.png)

图 19：不同情景下的预算分配（作者图片）

## 结论

媒体混合建模的 AI 可以是在获得投资回报和获取有价值且忠诚的客户之间，或者在错误的媒体渠道和错误的客户身上耗尽我们的财务资源之间的区别。

在本文中，我们开发了一个贝叶斯框架用于媒体混合建模，该框架可以为每个公司的媒体渠道获取新客户提供透明度并评估其进一步潜力。在我们的方法中，可以通过设置先验分布来整合营销团队的专业知识。这有助于提高模型理解媒体渠道与感兴趣的相关变量（例如，销售额）之间关系的能力。最后，可以根据公司投资获取新客户的能力来优化预算分配策略。在今天的宏观经济环境下，公司可能会转向盈利性，因此减少可用于投资增长的预算。我们展示了如何做出基于数据的决策，以最小的影响进行削减。相反，我们还展示了在更积极的情景下，公司如何投资以更快地增长。

我们目前正在开发和部署新的 AI 应用，跨越各个组织。例如，我们通过生成式 AI 提升客户体验，并通过时间序列预测改善规划流程。在这种情况下，我们展示了 AI 如何提高营销预算的效率。根据我们的经验，在 AI 采用方面先进且成熟的组织需要一个专注于其核心活动的专业 AI 模型套件。

## 关于我

作为 AI 领域的连续创业者和领导者，我为商业开发 AI 产品，并投资于专注于 AI 的初创企业。

[ZAAI 创始人](http://zaai.ai/) | [LinkedIn](https://www.linkedin.com/in/luisbrasroque/) | [X/Twitter](https://x.com/luisbrasroque)

## 参考文献

[1] Yuxue Jin, Yueqing Wang, Yunting Sun, David Chan, Jim Koehler. (2017). Bayesian Methods for Media Mix Modeling with Carryover and Shape Effects.

[2] Dominique M. Hanssens, Leonard J. Parsons, Randall L. Schultz. (2003). Market response models: econometric and time series analysis. Springer Science & Business Media.

[3] Hill, A. V. (1910). The possible effects of the aggregation of the molecules of haemoglobin on its dissociation curves. Journal of Physiology, 40 (suppl), iv–vii. doi:10.1113/jphysiol.1910\. sp001386.

[4] Gelfand, A. E. & Smith, A. F. (1990). 基于抽样的边缘密度计算方法。美国统计学会杂志，85 (410)，398–409

—

*所有图片除非另有说明，均为作者提供。*
