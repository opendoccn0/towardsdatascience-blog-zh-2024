# 5 个 Python 单行代码助你开启数据探索之旅

> 原文：[`towardsdatascience.com/5-python-one-liners-to-kick-off-your-data-exploration-d6221f94291e`](https://towardsdatascience.com/5-python-one-liners-to-kick-off-your-data-exploration-d6221f94291e)

5 个 Python 单行代码助你开启数据探索之旅

![Lukas Blazek 在 Unsplash 上的照片](img/aff3b4a7ab7a21e570ef544103dc2437.png)

由 [Lukas Blazek](https://www.paypal.me/goumbik) 在 [Unsplash](https://unsplash.com/?utm_source=medium&utm_medium=referral) 拍摄的照片

# 探索性数据分析

当涉及到机器学习时，探索性数据分析（EDA）是在你收集并将数据加载到 Python 中后需要做的第一件事之一。

EDA 包括：

+   通过描述性统计总结数据

+   可视化数据

+   识别模式、检测异常和生成假设

通过 EDA，数据科学家可以更深入地了解他们的数据，使他们能够评估数据质量并为更复杂的机器学习任务做准备。

但有时当你刚开始时，不知道从哪里开始，可能会是一个挑战。

这里有一些简单的 Python 1-liners，可以帮助你启动 EDA 流程。

### 1. df.info()

这对于每个 EDA 流程都是必须的。事实上，这是我加载 df 后运行的第一个代码行。

它告诉你：

+   列名

+   每个列中非空值的数量

+   列的数据类型

这是对你的数据集的良好合理性检查。

![Census 数据集的 df.info() 输出（CC by 4.0 许可证）。作者图片](img/809bcffff5c40ec4be8c1fe375583852.png)

df.info() 输出为 [Census 数据集](https://archive.ics.uci.edu/dataset/20/census+income) ([CC by 4.0 许可证](https://creativecommons.org/licenses/by/4.0/legalcode))。作者图片

### 2. df.describe()

这个 1-liner 对于主要是数值的数据集效果很好。

即使你不在所有数值列上工作，df.describe() 也只会显示数值列的结果。此外，你可以过滤并调用 df.describe() 对单个列进行操作。

它为你提供：

+   值的计数

+   你数据的平均值

+   你数据的标准差

+   你数据的最小值和最大值

+   标记数据 25th、50th 和 75th 百分位数的值

以人口普查数据集为例继续使用，如果我们对整个数据集调用 df.describe()，我们只会得到以下列的值：‘age’，‘fnlwgt’，‘education-num’，‘capital-gain’，‘capital-loss’，‘hours-per-week’

但尽管这些都有数值，其中一些是分类的——例如‘education-num’（education-num 是一个与某人的教育水平相对应的数值，例如学士、硕士等）。我目前也不想查看‘fnlwgt’列，尽管从技术上讲它是数值的。

因此，如果你想只查看相关列：

```py
df[['age', 'fnlwgt', 'education-num', 'capital-gain', 'capital-loss',
       'hours-per-week']].describe()
```

![作者图片](img/84c0711e5e06401cf953b44a07d01b33.png)

作者图片

### 3. df.value_counts()

这是一个非常适合具有大量分类数据或具有二元或分类目标变量的数据集的用例。

```py
# Get value counts for our target variable
df['income'].value_counts()
```

![图片由作者提供](img/0c1d834a177978bd6c57093aca90dd60.png)

图片由作者提供

这个结果实际上非常有帮助，因为它展示了数据中的一个错误。

该函数将"<=50k"和" <=50k."解释为两个不同的类别，而实际上它们应该被视为同一事物。它对">50k"和">50k"也做了同样的事情。

我们现在可以清理我们的目标列，以便我们只有两个类别，">50k"和"<=50k"。

此方法还有助于检查特征或目标类是否平衡。如果你看到有 99 个">50k"的案例，但只有一个"<=50k"的案例（一个极端例子），那么这是你的数据集不平衡的明显迹象。

### 4\. df.corr()

这将取决于你处理的数据类型以及你的目标是什么。

如果你有一个时间序列数据集，并且你的目标是简单地关联季节性模式与某个目标变量，那么检查相关性可能不会那么有洞察力，因为时间序列数据（一旦转换为机器学习消费）是分类的，而不是数值的。

```py
df[['age','capital-gain', 'capital-loss',
       'hours-per-week']].corr()
```

![图片由作者提供](img/6d173d3c4040a405b8839e72d179b26a.png)

图片由作者提供

如您所见，df.corr()生成一个 DataFrame 矩阵，其中每一列与其他每一列进行比较，并显示它们之间的皮尔逊相关系数。

这可以帮助你挑选出可能是模型良好起点的特征，以及排除你认为可能没有帮助的特征。

它还可以用来识别特征之间的多重共线性，这在某些类型的模型中可能会导致问题，尤其是线性回归。

### 5\. px.scatter & px.line w/ 趋势线

如果你有一组可以绘制在折线图或散点图上的数据，并且你想快速在 1 个变量和 1 个目标之间运行线性回归，你可以使用 plotly.express 散点图或折线图。

这些非常简单易用，你只需要传入一个 DataFrame 以及你将在 x 轴和 y 轴上绘制的列名。

我将向您展示两个用例：一个是有趋势线会很有用的用例，另一个则不是。

### 用例 1：时间序列数据（无趋势线）

时间序列数据通常包含一个时间戳列（例如 Datetime）和你要绘制的值（以下列名为‘y’）。我喜欢看到时间序列数据的折线图和散点图。

```py
# Line plot
px.line(df, x='Datetime', y='y')

# Scatter plot
px.scatter(df, x='Datetime', y='y')
```

![折线图。每小时能耗数据集（CC0 许可）。图片由作者提供](img/15d95fc80b55626d17c6e9f6ff23825c.png)

折线图。每小时能耗[数据集](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption?resource=download) ([CC0 许可](https://creativecommons.org/publicdomain/zero/1.0/))。图片由作者提供

![散点图。图片由作者提供](img/c4b09abc236126a0f0311d98cb664a1f.png)

散点图。图片由作者提供

绘制你的时间序列数据可以给你一个关于季节性模式的良好概念，同时有助于识别异常值、0 值和缺失数据块。

### 用例 2：2 个相关变量（带趋势线）

在 px.scatter 中使用 **trendline** 关键字，使用 OLS（普通最小二乘）回归算法绘制线性回归趋势线，其中包含你的 x 和 y 变量。这基本上就是你的标准线性回归。

为了说明这个例子，我已从 [UCI 机器学习仓库](https://archive.ics.uci.edu/dataset/186/wine+quality)（[CC by 4.0 许可证](https://creativecommons.org/licenses/by/4.0/legalcode)）加载了 Wine Quality 数据集。我将两个特征相互绘制，以查看它们之间的关系：

```py
# Scatter plot with trendline
px.scatter(df, x='fixed_acidity',y='density',trendline='ols')
```

![作者图片](img/4c7bcfcd72432d99f8b0cb2a14410ca6.png)

作者图片

OLS 趋势线为你提供了 y=mx+b 的线性方程以及 R²。

## 结论

如果你刚刚加载了一个新的数据集并想开始探索你的数据，这 5 个简短的命令是一个很好的起点。它们是一个很好的跳板，可以引导你更深入地挖掘你的数据集，同时指出其中的弱点。一旦你探索了你的数据，你就可以开始清理和准备它以进行建模。

## 感谢阅读

在[LinkedIn](https://www.linkedin.com/in/hadenpelletier/)上与我建立联系

> [**每当 Haden Pelletier 发布时，都会收到电子邮件**](https://medium.com/@pelletierhaden/subscribe)
