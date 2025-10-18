# ARIMA：预测时间序列数据的模型

> 原文：[`towardsdatascience.com/arima-a-model-to-predict-time-series-data-a34c7638310b`](https://towardsdatascience.com/arima-a-model-to-predict-time-series-data-a34c7638310b)

ARIMA 的缩写代表自回归积分移动平均，它指的是一类用于分析时间序列数据的统计模型。此模型可用于预测数据的未来发展趋势，例如在科学或技术领域。ARIMA 方法主要用于存在所谓的时序自相关的情况下，即简单来说，时间序列显示出趋势。

在本文中，我们将解释与 ARIMA 模型相关的所有方面，从对时间序列数据及其特殊特征的简单介绍开始，直到我们在文章末尾使用 Python 训练自己的模型并对其进行详细评估。

## 什么是时间序列数据？

[时间序列数据](https://databasecamp.de/en/data/time-series-data)是一种特殊的数据集，其测量是在规律的时间间隔内进行的。这使得这种数据集具有其他数据集所缺少的额外维度，即时间成分。时间序列数据在金融和经济领域或自然科学中用于测量系统随时间的变化。

时间序列数据的可视化通常揭示出这类数据的一些典型特征：

+   **趋势**：趋势描述了数据中的长期模式，即测量点在较长时间内要么增加要么减少。这意味着尽管存在短期波动，但可以识别出一个整体的方向。例如，一家健康的公司可能会记录多年的销售增长，尽管它也可能需要在某些月份记录销售下降。

+   **季节性**：季节性指的是在固定间隔内重复出现的模式。季节性的持续时间和频率取决于数据集。例如，某些模式可以每天、每小时或每年重复。例如，冰淇淋的需求受到很大的季节性影响，通常在夏季急剧增加，而在冬季减少。因此，这种行为每年都会重复。季节性以它在固定框架内发生并因此易于预测为特征。

+   **周期**：尽管周期也是数据中的波动，但它们不像季节性变化那样规律，通常具有更长期的特征。在经济时间序列的情况下，这些波动通常与经济周期有关。例如，在经济上升期，一家公司可能会记录比经济衰退期显著更强的经济增长。然而，这种周期的结束不像季节的结束那样容易预测。

+   **异常值**：在时间序列数据中，既不符合季节性也不符合趋势的不规则模式被称为异常值。在许多情况下，这些波动与难以或无法控制的外部环境有关。这些变化使得准确预测未来的发展变得困难。例如，突如其来的自然灾害可能会对公司销售额产生负面影响，因为运输路线被洪水淹没。

+   **自相关性**：自相关性描述了测量序列中过去数据点与未来数据相关联的现象，即它们相互依赖。这种依赖性有助于预测新值。例如，温度值测量序列具有自相关性，因为当前温度取决于两分钟前的温度。

> [**相关性与因果关系的区别**](https://towardsdatascience.com/the-difference-between-correlation-and-causation-51d44c102789)

## 什么是 ARIMA？

ARIMA 模型（**A**uto**R**egressive **I**ntegrated **M**oving **A**verage）是分析时间序列数据并预测未来值的统计方法。它们能够识别已经出现的时间结构，并将它们包含在预测中。

缩写已经描述了构成模型的主要三个组成部分。这些组成部分在下面将更详细地解释，并使用销售预测的例子进行说明。

**自回归（AR）**：模型的自回归组件（AR）使用过去值来做出未来预测。这意味着直接考虑过去数据点的范围来估计，因此考虑了自相关性。

+   *示例*：在预测未来销售发展时，考虑先前时期的模式和趋势可能很重要，以便纳入它们的信息。如果过去三个月销售额有所上升，AR 元素可能表明本月销售额也将上升，因为目前存在上升趋势。

+   *模型*：在 ARIMA 模型中，自回归组件由变量*p*（也称为滞后）表征。此参数定义了用于预测下一个值的先前周期数。因此，*p = 2*的模型使用前两个月的数据来估计下个月的销售。

**积分（I）**：*I*组件代表“积分”，指的是微分过程。在许多时间序列数据中，趋势和模式确保了值不是平稳的，即它们的统计属性，如均值或方差，会随时间变化。然而，平稳性是训练强大统计模型的基本属性。因此，差分可以帮助从数据中去除任何趋势和模式，使数据集平稳。

+   *示例*：如果销售存在增长模式，那么对值进行微分可能有助于只关注月度变化，而不是绝对值。这使得更容易识别潜在的规律并对其进行量化。

+   *模型*：参数 *d* 在模型本身中使用，并指定了数据平稳化时必须应用微分操作的频率。当 *d = 1* 时，模型必须相应地进行一次微分。在许多情况下，一次微分就足以使数据集平稳化。

**移动平均（MA）**：移动平均指的是误差或残差随时间的变化。因此，该组件考虑了在预测先前值时发生的误差，并将它们包含在当前估计中。否则，一个月内的大误差可能会对下一个月产生负面影响，并进一步增加。

+   *示例*：如果当前月份的周转率估计过高，则应将此错误包含在进一步的预测中，以确保当前预测不受影响，并且也被估计为过高。

+   *模型*：参数 *q* 可以用来定义在当前估计中考虑多少个先前误差。

ARIMA 模型是一种强大的方法，它由三个主要组件组成，包括过去值、数据的平稳性和估计中的先前误差。

## 数据的平稳性是什么意思？

平稳性在时间序列分析中起着至关重要的作用，因为许多模型，如 ARIMA 模型，都假设这一点。许多时间序列包含潜在的规律和趋势，如持续增长，这会导致统计属性，如均值或方差，随时间变化。然而，为了实现可靠的预测，必须确保数据集具有平稳属性，因此我们将在本节中更详细地探讨这一概念。

时间序列是平稳的，如果其统计属性随时间保持不变。特别是，以下特征值被考虑：

+   **常数均值**：数据集的算术平均值必须随时间保持不变，因此不应增加或减少。

+   **常数[方差](https://databasecamp.de/en/statistics/variance)**：围绕平均值的变化始终是相同的。因此，数据有时不会离平均值更近或更远。

+   **常数自相关**：两个不同数据点之间的相关性仅取决于两点之间的距离，而不是时间。

只有当这些属性得到满足时，才能假设先前模式也能可靠地预测未来模式，因为在平稳时间序列中，数据点之间的关系也会随时间保持稳定。

为了检查平稳性，简单的数据可视化可以帮助在第一步中识别出防止平稳性的趋势或模式。另一方面，如果可以识别出时间序列的季节性，那么数据显然不是平稳的。然而，为了安全起见，也可以使用所谓的 Augmented Dickey-Fuller 测试（ADF 测试）。

如果时间序列是非平稳的，必须首先使其平稳，才能使用如 ARIMA 之类的统计模型。为此，最有效的方法之一是差分。在这个过程中，计算连续数据点之间的差异，以从数据中去除潜在的趋势。结果，考虑的不是时间序列的绝对值，而是它们的变化。

首次微分可以使用以下公式进行计算：

![自相关函数（ACF）](img/d593f2add63b056e20d6f5c7539987c3.png)

在某些情况下，单次微分可能不足以，必须进行多次微分。使用已经微分过的值重复相同的程序，直到数据的平稳性得到保证。

## 如何构建 ARIMA 模型？

现在我们已经更详细地研究了 ARIMA 模型的结构，我们可以开始构建模型。这里的重点是三个主要组件及其参数的正确选择。只有正确选择这些参数，才能训练出一个良好且高效的模型。

必须根据数据集正确选择以下参数：

+   参数 *p*（自回归阶数）决定了必须考虑的自回归滞后数量。例如，当 *p = 2* 时，最后两个数据点被用来预测未来的值。

+   参数 *d*（微分）决定了时间序列必须进行多少次微分才能使数据集平稳，即统计关键指标保持恒定。通常在这里可以设置 *d = 1*，因为在许多情况下一次微分就足以去除趋势和模式，从而使时间序列平稳。

+   参数 *q*（移动平均阶数）定义了在模型中使用的过去误差的数量。

为了找到参数 *p* 和 *q* 的正确值，可以使用图形工具来帮助选择。

**自相关函数（ACF**）

此函数显示了时间序列与各种滞后之间的相关性。这使得可以直观地看到时间序列中的值与先前滞后之间的相关性以及相关程度。

![自相关函数 | 来源：作者](img/42a778be6b90f565885ffca9ef0d221b.png)

自相关函数 | 来源：作者

如果相关性缓慢下降，如上图所示，那么这可能表明具有特定*p*值的模型可能适合，可以使用以下函数更精确地选择。然而，如果在两个滞后项之间存在急剧下降，这表明可能是一个移动平均模型。

**部分自相关函数（PACF**）

PACF 显示了两个数据点之间的部分相关性，并且已经消除了中间点的影响。具体来说，这意味着在某个滞后之后 PACF 的断裂是一个好的指标，表明可以测试的第一个*p*值。

![部分自相关函数 | 来源：作者](img/aa3911f421f6e540ef95876500e3f73a.png)

部分自相关函数 | 来源：作者

在这个图表中，前两个滞后项显示出显著的关联性，在第二个滞后项之后有一个快速下降。因此，基于数据集的模型应该设置值为*p = 2*。由于自相关函数下降非常微弱，可以测试*q = 0*或*q = 1*的模型。

在模型可以训练之前，数据必须被平稳化。为此，您可以微分时间序列，在许多情况下已经可以得到平稳数据。这些是能够训练 ARIMA 模型的最重要步骤。

## 如何在 Python 中实现 ARIMA 模型？

可以使用 Python 中的*pmdarima*库实现 ARIMA 模型，该库已经提供了一个现成的函数用于此目的。在这个例子中，我们使用“Air Passengers”数据集，它包含国际航空公司每月乘客数量的时间序列。我们通过 GitHub 上相应数据集的 URL 读取它：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Ff4d2bb20b96c41b19e44495c7b133b69%3Fheight%3D137&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Ff4d2bb20b96c41b19e44495c7b133b69%3Fheight%3D137&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Ff4d2bb20b96c41b19e44495c7b133b69%3Fheight%3D137&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Ff4d2bb20b96c41b19e44495c7b133b69%3Fheight%3D137&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

从 1949 年 1 月到 1960 年每个月，我们看到乘客数量及其发展情况：

[Deepnote](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fddac4c2db15b4c5e832c75ead4ce1d8e%3Fheight%3D221.33334350585938&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fddac4c2db15b4c5e832c75ead4ce1d8e%3Fheight%3D221.33334350585938&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

为了能够处理数据，月份的指定被转换成日期的指定，因为我们不能处理字符串。

[Deepnote](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fef74bf4d9b3b41b09a2913d31fd3e421%3Fheight%3D83&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fef74bf4d9b3b41b09a2913d31fd3e421%3Fheight%3D83&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

此外，月份被用作[DataFrame](https://databasecamp.de/en/python-coding/pandas-dataframe-basics)的索引，以便更容易地处理数据。

[Deepnote](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%3A443%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fb31d60e80a2d49328392a959287db3ca%3Fheight%3D83&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%3A443%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fb31d60e80a2d49328392a959287db3ca%3Fheight%3D83&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

现在数据已经充分准备，我们可以使用 ACF 和 PACF 函数来查看自相关以确定参数。正如我们稍后将会看到的，这一步实际上不再是必要的，因为 `auto_arima` 函数会自动找到最佳参数，但它有助于获得对信息的基本理解。

这两个函数可以通过 [Matplotlib](https://databasecamp.de/en/python-coding/matplotlib-en) 和 `statsmodels` 模块导入和创建：

[Deepnote](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2F47213230a226481bb7879e34d81c3869%3Fheight%3D1125.6666870117188&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2F47213230a226481bb7879e34d81c3869%3Fheight%3D1125.6666870117188&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

要实例化一个 ARIMA 模型，我们使用 `auto_arima` 函数，该函数通过传递数据自动选择最佳参数。我们还设置季节性参数为 `true`，因为我们预期数据中存在季节性。默认值也是 `true`，因此我们实际上不需要额外定义它。参数 `m` 可以用来定义一个周期的观测数。由于我们假设季节性是每年重复的，即每十二个月，我们将参数 `m = 12`。

[Deepnote](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fb3e724d493d24dd98432d0e22ca93b76%3Fheight%3D119&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fb3e724d493d24dd98432d0e22ca93b76%3Fheight%3D119&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

现在我们将实例化的模型拟合到数据中，并找到最佳参数。对于我们的数据集，最佳参数是 (2, 1, 1)，即 p = 2，d = 1 和 q = 1。

[Deepnote](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fef47b6dbff7d486597bf2e1b14023314%3Fheight%3D172.64583587646484&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fef47b6dbff7d486597bf2e1b14023314%3Fheight%3D172.64583587646484&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

此模型可以用来做出陈述。使用 `.predict()` 函数进行此操作，并定义要做出预测的周期数：

[Deepnote](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2F2670e715d734426680d333f2f118c115%3Fheight%3D83&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2F2670e715d734426680d333f2f118c115%3Fheight%3D83&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

要评估预测的质量，我们可以查看曲线的图形表示。随着季节性的持续和乘客人数上升趋势的保持，预测似乎很准确。

[Deepnote](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2F204eb82cd26848d5a95fbf5ab06de26e%3Fheight%3D673.3333435058594&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2F204eb82cd26848d5a95fbf5ab06de26e%3Fheight%3D673.3333435058594&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

这些简单的步骤可以用来在 Python 中训练一个 ARIMA 模型。多亏了自动搜索最佳参数，只需要准备好数据集，并可能调整季节性。最后，应该用合适的关键指标来评估模型。在下一节中，我们将更详细地探讨哪些指标可以用于此。

## 如何评估一个模型？

一旦我们训练了 ARIMA 模型，就至关重要地要充分评估其性能，以确保它足够好地代表了潜在的时间序列。为了执行此模型评估，可以计算各种指标和分析。

**残差分析**

残差分析的目的在于更仔细地检查预测中的误差。理想情况下，这些误差类似于“白噪声”，因此不再表现出任何系统性模式。此外，“良好的”误差具有 0 的平均值。

已经展示的自相关函数（ACF）可以用来检查残差是否与自己的过去值相关。模型的残差通过`model.resid()`获得，然后可以使用`statsmodels`将其转换为图表。

[Deepnote](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%3A443%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fbf284d3480604bbeb94da75e93bd0536%3Fheight%3D657.9791870117188&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%3A443%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fbf284d3480604bbeb94da75e93bd0536%3Fheight%3D657.9791870117188&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

如图中所示，残差之间并没有真正显著的自相关。

**模型的验证**

此外，与其他模型一样，可以计算均方误差和平均绝对误差，以评估预测的准确性。误差越小，预测的准确性越高。

为了做到这一点，数据集被分为训练集和测试集，以便检查模型对未使用过训练的数据的反应。例如，对于小型数据集，80/20 的分割是一个好主意，这样 80%的数据用于训练，剩余的 20%数据用于测试。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fe3331f2cf8a142aeb2d51df2b0c439a3%3Fheight%3D1118&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fe3331f2cf8a142aeb2d51df2b0c439a3%3Fheight%3D1118&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fe3331f2cf8a142aeb2d51df2b0c439a3%3Fheight%3D1118&display_name=Deepnote&url=https%3A%2F%2Fembed.deepnote.com%2Fa7070c44-61b9-4249-b55a-9e3862d2609e%2F85fea3921ae9407fb24ddb5fdeb3ffdb%2Fe3331f2cf8a142aeb2d51df2b0c439a3%3Fheight%3D1118&image=https%3A%2F%2Fdeepnote.com%2Fstatic%2Fthumbnails%2Fmain.png&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=deepnote)

图表显示，红色预测线相当准确地遵循实际数据的走势，但并不总是精确地击中数值，因此仍然存在不小的误差。为了获得更好的结果，参数可以进一步优化，并执行额外的训练运行。

## 季节性 ARIMA 模型是什么？

几年来，已经开发了 ARIMA 的几个扩展，这些扩展进一步适应了基本模型，并针对更具体的应用进行了优化。其中之一是 SARIMA 模型，即季节性 ARIMA，它提供了在预测中考虑季节模式的可能性。还有一些额外的参数可以捕捉这些季节周期：

+   **P**：在这里，参数*p*也代表自回归阶数。然而，它涉及的是先前季节值对当前季节值影响的程度。

+   **D**：这个参数也衡量了数据必须进行多少次微分才能使数据平稳，从而摆脱季节性趋势。

+   **Q**：参数*q*考虑了之前季节周期的随机误差。

+   **S**：这个参数是新的，描述了一个季节包含多少个数据点。

SARIMA 模型应该在时间序列不仅受到趋势影响，而且经历规律性周期性变化时使用。一个例子可能是所有家庭的能源消耗，这受到季节性波动的影响，例如因为冬天需要更多的光照，因此比夏天消耗更多的电力。

## ARIMA 在哪些应用中使用？

ARIMA 模型是有效分析和预测时间序列的强大方式。在广泛的多种应用中，能够尽可能准确地预测未来非常重要。最流行的 ARIMA 应用包括，例如：

+   **金融市场**：ARIMA 模型用于预测金融时间序列，如股票或货币价格。

+   **能源和公用事业公司**：为了为顾客提供足够的能源，能源公司必须对未来的消费有一个早期的估计。ARIMA 模型或甚至 SARIMA 模型非常适合此目的，因为它们可以将季节性因素和趋势纳入预测。

+   **健康与医学**：在医疗保健行业，为了调整系统以应对未来的压力，并在早期阶段储备适当的药物，分析病例或医院访问的时间序列。

+   **天气预报**：ARIMA 模型也用于预测天气变量，如温度或降水量。这些有助于气象学家在早期做出准确的预测，从而，例如，及时发布极端天气事件的预警。

ARIMA 模型是分析时间序列数据的有用工具，可用于各种应用。

## 这是你应该带在身边的东西

+   ARIMA 代表自回归积分移动平均，是一种分析和预测时间序列的方法。

+   使用此方法时，重要的是时间序列必须是平稳的，即包含恒定的统计参数。为此可以使用微分。

+   在 Python 中，可以使用 statsmodels 库来训练 ARIMA 模型。这种实现的优点是自动设置最佳参数，无需事先确定。

+   为了评估模型，可以使用所谓的残差分析，或者使用交叉验证分析测试集上的性能。

+   对于依赖于季节性的季节性数据，例如，可以使用 ARIMA 的一个变体，所谓的 SARIMA 模型。
