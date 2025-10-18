# 深入了解 Scipy 的 Stats 模块 – 第一部分

> 原文：[`towardsdatascience.com/a-closer-look-at-scipys-stats-module-part-1-5071858f32c1`](https://towardsdatascience.com/a-closer-look-at-scipys-stats-module-part-1-5071858f32c1)

![图片由 Алекс Арцибашев 在 Unsplash 提供](img/656d28a17a4ccbd79717bca340593205.png)

图片由 [Алекс Арцибашев](https://unsplash.com/@lxrcbsv?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/a-bar-chart-is-shown-on-a-blue-background-vVHXeu0YNbk?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 提供

* * *

## 简介

在这个领域工作了一段时间，并选择 Python 作为编程语言的数据科学家和程序员肯定已经听说过 `Scipy`，或科学 Python。

`Scipy` 是一个用于（正如其名）科学操作和计算的 Python 包。在这里，本文中，我们将更具体地讨论 `scipy.stats` 模块，这是用于 Python 中统计测试的模块。

## Scipy 统计

`Scipy.stats` 是科学 Python 中强大的统计模块。这是一个非常有用的模块，提供了创建随机分布、创建统计测试、重采样、转换、蒙特卡洛模拟等方法。

在本文的第一部分，我们将探讨分布、统计和假设检验。

在下一篇文章中，我们将看到处理多个样本、重采样和转换的工具。

让我们深入了解 Scipy 统计模块的一些主要方法。

### 分布

Scipy 统计模块包含大量可以复制的随机分布。毕竟，在统计学中，当我们建模时，我们不过是在分布中寻找最可能出现的数字。

此模块提供了最著名以及许多其他可供研究人员选择的分布。一些分布的例子包括 *alpha, beta, normal, poison, chi, cosine, exponential, uniform, gamma*。

> Scipy 允许我们轻松地复制著名的分布，如正态、指数、伽马、均匀分布等...

要模拟一个分布，你只需要找到你需要的分布，并使用 `.rvs()` 方法。让我们看看一些例子。

```py
# normal distribution
normal = scs.norm.rvs(loc=0, scale=1, size=100)
sns.kdeplot(normal);
```

![正态分布。图片由作者提供。](img/05880a553648b0900486f12bd92fdc5a.png)

正态分布。图片由作者提供。

```py
# poison distribution
pois = scs.poisson.rvs(mu=2, size=500)

#plot
sns.histplot(pois);
```

![泊松分布。图片由作者提供。](img/0472bd82df5d57ee7b7240179651d011.png)

泊松分布。图片由作者提供。

```py
# exponential distribution
expo = scs.expon.rvs(loc=3, scale=1, size=100, random_state=12)

# plot
sns.histplot(expo);
```

![指数分布。图片由作者提供。](img/d8a52e25136a77d188b6f1d8462a0fbf.png)

指数分布。图片由作者提供。

因此，我们可以看到使用 `scipy` 创建随机分布是多么简单。可用的分布完整列表可以在[这个链接](https://docs.scipy.org/doc/scipy/reference/stats.html#probability-distributions)中找到，即该包的文档中。

我们还可以创建累积分布函数（CDF）——*用于计算一个数字比你要测试的数字更极端的概率*——以及/或概率密度函数（PDF）——*用于计算在分布中一个数字周围的概率密度*。

```py
scs.norm.cdf(normal)
scs.norm.pdf(normal)
```

概率密度函数（PDF）将给出围绕数字的概率密度，或者概率围绕该数字的集中程度。因此，预期密度将在平均值附近较高。

```py
# Normal distribution
normal = scs.norm.rvs(loc=10, scale=5, size=50, random_state=12)

# Mean and Standard Deviation
mu = normal.mean()
sd = normal.std()

# Probability Density at the mean
scs.norm.pdf(10, loc=mu, scale=sd)

[OUT]:
0.07054625186263343
```

实际上，一个数字落在均值点（*10*）的概率要低得多，考虑到连续分布几乎有无限多个值（10.01，10.02，10.001 等）。

```py
# Use Case: : What is the probability that a number will be 10
scs.norm.cdf(10.001, loc=mu, scale=sd) - scs.norm.cdf(9.999, loc=mu, scale=sd)

[OUT]:
0.00014109250299032539
```

比较结果：**概率密度**约为*7%，而**实际概率**接近*0.014%*。

### 统计学

由于我们能够创建许多分布，我们也可以在`scipy`中轻松地计算它们的统计数据。因此，让我们创建这个标准正态分布，并计算一些关于它的统计数据。

```py
# Creating a normal distribution
d = scs.norm.rvs(loc=0, scale=1, size=100, random_state=12)
```

现在，就像在 Pandas 中一样，我们也有`.describe()`方法来一次性计算许多统计数据。

```py
# Describe
scs.describe(d)

[OUT]
DescribeResult(nobs=100, minmax=(-3.14741652154398, 2.8718193949889166), 
mean=-0.14430749763868853, variance=1.1050630588641528, 
skewness=0.05470178363174691, kurtosis=0.27834782892208176) 
```

如果需要，您也可以单独访问这些数字：

```py
stats_ = scs.describe(d)
stats_.mean

-0.14430749763868853

stats_.variance
stats_.skewness
stats_.kurtosis
```

`.describe()`函数很有用，因为它可以在一个方法中提供许多统计数据。现在，每当需要时，Scipy 也带来了一系列其他[汇总统计数据](https://docs.scipy.org/doc/scipy/reference/stats.html#summary-statistics)，如`mode`，`skew`，`kurtosis`。

`tmean`是一个很好的方法来计算截尾均值，您可以在给定的上下限内添加均值，或者截尾最小值、最大值、方差、标准差。

```py
# Mean only of the values between 1 and 3 in the distribution d
scs.tmean(d, (1,3))

1.5427740357627466
```

我们可以使用`rankdata`对数据进行`rank`。观察它甚至显示了平局。

```py
d = [1,1,2,7,3,4,5,6]
scs.rankdata(d)

[OUT]:
array([1.5, 1.5, 3\. , 8\. , 4\. , 5\. , 6\. , 7\. ])
```

我们可以找到数组的重复项。

```py
scs.find_repeats([1,2,3,3,4,5,6])

RepeatedResults(values=array([3.]), counts=array([2]))
```

### 假设检验

在数据科学中，假设检验在不同场合是必不可少的。我们应该比较数字，并消除我们看到的结果不是偶然产生的这种不确定性。因此，假设检验的效用。

假设你从一家声称为宣布的职位支付超过市场平均工资的公司那里听说这些工作。它在数据科学的不同角色中支付$120k，$115k，$125k，$138k。

好奇这个陈述是对还是错，你在网站上进行了研究，发现你所在州的平均数据科学家工资约为$130k。那么，根据统计，公司所说的陈述是真的还是假的？

我们可以使用 Scipy 对单个样本与总体均值进行假设检验来轻松解决这个问题。

```py
# Company salary
company = [120, 115, 125, 138]

# Market average
mkt = 130

# Hypothesis test
# Null: Company pays less than the market average
# Alternative: Company pays more than the market 
scs.ttest_1samp(company, popmean=mkt, alternative='greater')

[OUT]
TtestResult(statistic=-1.1130623746355601, pvalue=0.8265797321607529, df=3)
```

结果，在 0.05 的显著性水平下，显示 p 值为 0.82，因此，我们不能拒绝市场平均支付比公司更多的零假设。

根据统计，我们得出结论，公司没有发布真实陈述。

有`binomtest`，它使用伯努利分布来测试二项检验成功的概率：是事件或不是事件。比如说，你有一个咖啡馆，你评估 150 名顾客中有 8%的人购买新饮料，即 12 名顾客。我们能否测试在相同的环境下（给定相同的成功概率 = 8%），我们能否看到 20 名顾客购买新饮料？显著性水平为 0.05。

```py
# Binomial Test
successes = 20
trials = 150
p = 0.08

scs.binomtest(successes, trials, p, alternative='greater')

[OUT]
BinomTestResult(k=20, n=150, alternative='greater', 
statistic=0.13333333333333333, pvalue=0.01684360036905186)
```

由于我们的 p 值 = 0.016，它小于显著性水平，因此我们拒绝零假设，并得出结论，在这些条件下，20 名客户在一天内购买新饮料的可能性不大。

要测试正态性，有多种方法。在 Scipy 中，`normaltest`方法将给定的样本与正态分布进行比较。零假设是样本是正态分布的。如果你得到的 p 值低于你的显著性水平，那么它不是正态分布的。接下来，我们可以看到正态分布和指数分布的测试。符合预期。

```py
# Normal Test
d_norm = scs.norm.rvs(loc=0, scale=1, size=100, random_state=12)
d_expon = scs.expon.rvs(loc=3, scale=1, size=100, random_state=12)

print("Normal:",scs.normaltest(d_norm))
print("Exponential:", scs.normaltest(d_expon))

Normal: NormaltestResult(statistic=0.8190182789113444, pvalue=0.6639760898237252)
Exponential: NormaltestResult(statistic=33.69547265654829, pvalue=4.820821820360837e-08)
```

此外，我们还有其他著名的正态性检验，如`shapiro`、`anderson`，以及 Kolmogorov-Smirnov 的`ks_1samp`，用于与其他分布的拟合优度检验。

```py
# Shapiro (for samples up to 5000)
scs.shapiro(distr)

# Anderson
scs.anderson(distr)

# KS test vs normal distribution
scs.ks_1samp(distr, stats.norm.cdf)
```

## 在你离开之前

好吧，我相信我们到目前为止已经涵盖了相当多的内容。

我们讨论了如何使用`.rvs()`函数创建分布，如何检查`cdf()`和`.pdf`，计算统计数据和进行假设检验。

[在本文的第二部分](https://towardsdatascience.com/a-closer-look-at-scipys-stats-module-part-2-203d27a71fa3)，我们将检查强大的`scipy.stats`模块的其他功能。

请继续关注。

要检查此帖子的代码，请访问这个 GitHub 仓库。

> [**gurezende/Studying 仓库中的 Studying/Python/scipy**](https://github.com/gurezende/Studying/tree/master/Python/scipy)

如果你喜欢这个内容，请关注我以获取更多。

> [**古斯塔沃·桑托斯 – Medium**](https://medium.com/@gustavorsantos)

也可以在[领英](https://www.linkedin.com/in/gurezende/)上找到我。

> [**Scipy 的 Stats 模块详解 – 第二部分**](https://towardsdatascience.com/a-closer-look-at-scipys-stats-module-part-2-203d27a71fa3)

## 参考文献

> [**统计函数（scipy.stats）- SciPy v1.14.1 手册**](https://docs.scipy.org/doc/scipy/reference/stats.html)
> 
> [**蒙特卡洛假设检验与传统参数检验的比较**](https://medium.com/@snp.kriss/monte-carlo-hypothesis-tests-versus-traditional-parametric-tests-669a701a0b9c)
> 
> [**nbviewer 上的笔记本**](https://nbviewer.org/github/scipy/scipy-cookbook/blob/main/ipython/ResamplingAndMonteCarloMethods/resampling_tutorial_1.ipynb)
> 
> [**boxcox – SciPy v1.14.1 手册**](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.boxcox.html#scipy.stats.boxcox)
