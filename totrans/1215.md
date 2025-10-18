# 理解时间序列结构变化

> 原文：[`towardsdatascience.com/understanding-time-series-structural-changes-f6a4c44cb13c`](https://towardsdatascience.com/understanding-time-series-structural-changes-f6a4c44cb13c)

在这篇文章中，我们：

+   定义时间序列结构变化是什么，以及它们与异常值有何区别。

+   概述不同类型的结构变化。

+   使用 kats 和 ruptures 包探索变化点检测方法，例如 CUSUM。

* * *

## 简介

平稳性是时间序列分析和预测中的一个核心概念。在平稳性下，时间序列的性质，如均值，随着时间的推移保持不变，除了虚假波动之外。

然而，在现实世界的数据集中，平稳性很少被观察到。时间序列容易受到结构断裂或变化的影响。这些引入了非平稳变化到时间序列中，改变了其分布。标志着变化开始的时间步被称为变化点。

在时间序列分析和预测中，检测结构变化非常有价值。新兴的分布往往使过去的数据过时，因此，其中拟合的模型。这要求你使用最近的数据或其他适当策略更新你的模型。如果历史数据中出现变化点，你可以通过特征工程方法，如干预分析来处理它们。

注意，结构变化与异常值不是同一回事。[异常值是显著不同于正常行为的观察值](https://medium.com/towards-data-science/how-to-deal-with-time-series-outliers-28b217c7f6c2)，其中正常行为由潜在的时间序列结构或分布定义。变化点完全改变了时间序列的结构，使其分布不同。

让我们更深入地了解存在哪些结构变化。

* * *

## 结构变化的类型

存在着不同类型的改变。了解改变的本质对于知道如何应对它们非常重要。

### 水平变化

变化可能发生在序列的均值或方差中。均值的变化由平均值的移动来描述，这种移动可以是永久的或暂时的。

如果序列的平均值永久性地改变到不同的值，则发生永久性水平移动。例如，假设一家零售业务开设了一家新店。那么，销售额时间序列将移动到一个新的水平，反映了客户基础的增加。

![永久水平移动的示例。图片由作者提供。](img/5d64ff61197c00632e3665ffc4f7a0ee.png)

永久水平移动的示例。图片由作者提供。

当平均值在一段时间后返回到原始水平时，水平移动是暂时的。假设一家制造工厂中的机器因维护而关闭。在维护期间，生产时间序列将经历一个较低的价值。但是，我们期望一旦该机器重新投入运行，生产就会恢复正常。

![暂时性水平变化的示例。图片由作者提供。](img/d4fd16efc9fcd1db8fca15a058a5f20b.png)

暂时性水平变化的示例。图片由作者提供。

### 方差变化

如果方差发生变化，这会导致分散度的增加或减少。具有非恒定方差的时序也被称为[异方差性](https://medium.com/towards-data-science/how-to-detect-heteroskedasticity-in-time-series-3413a8aa8da9)。[你可以查看之前的文章了解如何处理这个问题](https://medium.com/towards-data-science/3-ways-to-deal-with-heteroskedasticity-in-time-series-831f6499e688)。

方差的变化也可能是永久性的或暂时性的。

![永久方差变化的示例。图片由作者提供。](img/f0f06a252b35e6b652ff28a4bbcd4992.png)

永久方差变化的示例。图片由作者提供。

方差的反复变化是波动聚集的迹象。波动聚集发生在时序表现出低方差期后接着高方差期。换句话说，存在大（小）变化后接着更多大（小）变化的时期。

这里是一个表示每小时风速变化的时序示例：

![具有波动聚集的时序示例。图片由作者提供。](img/5f6f4ddec653ef8d7dc3474d6028470a.png)

具有波动聚集的时序示例。图片由作者提供。

波动聚集在气候（例如风速）或金融（例如资产价格）等领域很常见。

* * *

## 实践：使用 Python 进行变化点检测

变化点检测方法旨在识别时序分布发生变化的位置。

在本文的剩余部分，我们将探讨不同的变化点检测方法。

让我们从加载*datasetsforecast*中的时序开始：

```py
from datasetsforecast.m4 import M4

dataset, *_ = M4.load('./data', 'Monthly')

series = dataset.query(f'unique_id=="M1430"').reset_index(drop=True)
series['time'] = pd.date_range(end='2023-12-01', periods=series.shape[0], freq='M') 
```

此数据集（参考文献[4]中的来源）也用于上述永久性水平变化的示例。

### 使用 kats

kats 是由 Meta 开发的一个流行的时序库。它包含几种变化检测方法，例如 CUSUM 或贝叶斯在线变化点检测。

kats 需要一个特定的数据结构，你可以按照以下方式设置：

```py
from kats.consts import TimeSeriesData

ts = TimeSeriesData(df=series[['time', 'y']])
```

现在，我们准备进行变化检测。

检测时序均值变化的最流行方法之一是 CUSUM（累积和的缩写）。CUSUM 通过计算相对于期望值的偏差的累积和来工作。如果时序的均值没有变化，累积和将表现出围绕零的随机变化。累积和的正（或负）变化表示均值向上（或向下）移动。

这是使用 kats 中可用的 CUSUM 方法的方式：

```py
from kats.tests.detectors.test_cusum_detection import CUSUMDetector

model = CUSUMDetector(ts)
change_points = model.detector(direction=['decrease', 'increase'])
model.plot(change_points)
```

检测方法接受一个*方向*参数，该参数控制变化的方向。在这种情况下，我们希望监控序列的均值向上和向下的变化。

CUSUM 对变化点的检测非常准确：

![使用 kats 的 CUSUM 检测变化。图片由作者提供。](img/bb4ae05db40f23838e5f0a4fb67e970a.png)

使用 kats 的 CUSUM 检测变化。图片由作者提供。

与 CUSUM 类似的方法是在移动平均中计算 z 分数。例如，这是由 kats 的*RobustStatDetector*完成的：

```py
from kats.tests.detectors.test_robust_stat_detection import RobustStatDetector

model = RobustStatDetector(ts)
change_points = model.detector(p_value_cutoff=0.001, comparison_window=12)
model.plot(change_points)
```

在这种方法中，我们将 p 值阈值设置为 0.001。我们还设置了窗口大小为 12，这相当于一年的数据，因为数据是按月收集的。

![使用 kats 的 RobustStatDetector 检测变化。图片由作者提供。](img/738a8694b4f163b1936e5e511d28edab.png)

使用 kats 的 RobustStatDetector 检测变化。图片由作者提供。

RobustStatDetector 检测到几个彼此靠近的变化点。

### 使用 ruptures。

ruptures 库还包含了几种变化点检测方法的实现。这些包括 PELT（剪枝精确线性时间）、[基于核或动态规划算法](https://centre-borelli.github.io/ruptures-docs/user-guide/)。

这里是一个如何使用 PELT 检测均值变化的例子：

```py
import ruptures as rpt

# converting the time series into a numpy array
signal = series['y'].values

# fitting the PELT model
model = rpt.Pelt(model="rbf").fit(signal)

# getting the change points
result = model.predict(pen=10)
```

PELT 通过将时间序列分割成具有不同统计特性（例如均值）的不同块来实现。它是通过最小化一个用户定义的成本函数来做到这一点的，该函数取决于你试图检测的变化。在这种情况下，它使用基于径向基函数的模型（*model="rbf"*）。

这是模型的输出结果：

![使用 ruptures 的 PELT 检测变化。图片由作者提供](img/0b5ae0c7360201cd4405d30f6d2e7953.png)

使用 ruptures 的 PELT 检测变化。图片由作者提供。

### 你如何处理变化？

那么，你如何处理变化点呢？

在之前的一篇文章中，我们探讨了[如何处理方差的变化](https://medium.com/towards-data-science/3-ways-to-deal-with-heteroskedasticity-in-time-series-831f6499e688)。

对时间序列进行差分可以是一种简单的补救措施来处理均值的变化。这种操作通过计算连续观测值之间的差异来帮助稳定平均水平。

这里是示例序列的第一差分：

![差分时间序列。图片由作者提供。](img/db085a45e3fa48546d9d176a9b8f7114.png)

差分时间序列。图片由作者提供。

你也可以尝试添加一个虚拟的二进制变量，在变化之前取值为 0，之后取值为 1。

![添加虚拟变量以解释变化点。图片由作者提供。](img/1d0a38386ac23db432472dcde5f0fb53.png)

添加一个虚拟变量来解释变化点。图片由作者提供。

可以使用状态转换模型来模拟暂时性变化，这些模型根据当前结构或状态采取不同的参数。状态转换模型的一个实例是阈值自回归（也称为 TAR）。TAR 模型对不同时间序列值范围有不同的参数。

* * *

## 关键要点

+   时间序列容易受到结构变化的影响，这些变化会改变它们的分布。

+   均值或方差可能会发生变化。它们也可能是永久性的或暂时的

+   您可以使用多种方法来检测变化，例如 CUSUM 或 PELT。这些方法在 kats 或 ruptures 等软件包中可用

+   [数据预处理通常用于稳定方差的变化](https://medium.com/towards-data-science/3-ways-to-deal-with-heteroskedasticity-in-time-series-831f6499e688). 差分或特征工程可以用来处理均值水平的变化

感谢阅读，我们下次故事再见！

* * *

### 相关文章

+   [如何在时间序列中检测异方差性](https://towardsdatascience.com/how-to-detect-heteroskedasticity-in-time-series-3413a8aa8da9)

+   [处理时间序列异方差性的三种方法](https://medium.com/towards-data-science/3-ways-to-deal-with-heteroskedasticity-in-time-series-831f6499e688)

+   [理解时间序列趋势](https://towardsdatascience.com/understanding-time-series-trend-addfd9d7764e)

+   [如何处理时间序列异常值](https://towardsdatascience.com/how-to-deal-with-time-series-outliers-28b217c7f6c2)

### 参考文献

[1] [Kats 库文档](https://github.com/facebookresearch/Kats/blob/main/tutorials/kats_202_detection.ipynb)

[2] [ruptures 库文档](https://centre-borelli.github.io/ruptures-docs/)

[3] Bai, Jushan, and Pierre Perron. 2003\. "Computation and Analysis of Multiple Structural Change Models." Journal of Applied Econometrics 18 (1): 1–22.

[4] 从 [datasetsforecast](https://nixtlaverse.nixtla.io/datasetsforecast/index.html) (MIT 许可证) 获取的 M4 数据集
