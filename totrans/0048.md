# Scipy 的 Stats 模块深入剖析 – 第二部分

> [原文：https://towardsdatascience.com/a-closer-look-at-scipys-stats-module-part-2-203d27a71fa3](https://towardsdatascience.com/a-closer-look-at-scipys-stats-module-part-2-203d27a71fa3)

* * *

## 简介

在上一篇文章[Scipy Stats 深入剖析—第一部分](https://towardsdatascience.com/a-closer-look-at-scipys-stats-module-part-1-5071858f32c1)中，我们学习了关于单样本的分布、统计和假设检验。

现在，我们将继续学习这个强大的模块，并检查这个包中的一些更复杂的函数。

在这篇文章中，我们将学习使用 Scipy 进行两个样本的统计测试、Bootstrap 方法、蒙特卡洛模拟以及一些变换。

让我们开始吧。

> [**Scipy 的 Stats 模块深入剖析 – 第一部分**](https://towardsdatascience.com/a-closer-look-at-scipys-stats-module-part-1-5071858f32c1)

## 比较两个样本

比较两个样本是数据科学家的一项常见任务。在 Scipy 中，当我们想要检查两个不同的样本是否来自同一分布，从而具有统计上相似的均值时，我们可以使用两个独立样本测试。

```py
# Two samples test: Comparison of means

# Sample 1
samp1 = scs.norm.rvs(loc=2, scale=5, size=100, random_state=12)
# Sample 2
samp2 = scs.norm.rvs(loc=3, scale=3, size=100, random_state=12)

# Hypothesis test
scs.ttest_ind(samp1, samp2, equal_var=False)
```

```py
TtestResult(statistic=-2.1022782237188657, pvalue=0.03679301172995361, df=198.0)
```

在显著性水平 0.05 的结果意味着拒绝零假设，支持备择假设，这意味着样本不具有统计上相等的均值。

需要注意的是，在均值比较的 T-Test 中有一个参数是`equal_var`。当样本没有相似方差时，该参数应设置为 false。

检测这种差异的一种方法是用`levene`测试。

```py
# Levene for equal variances test
scs.levene(samp1, samp2)
```

结果的 p 值拒绝了*Ho*，支持*Ha*，证实了样本具有不同的方差。

```py
LeveneResult(statistic=18.17151743553794, pvalue=3.1222803039659347e-05)
```

我们可以通过查看`variation`函数来确认样本的不同变异。*样本 1*的变异是*样本 2*的 4 倍。

```py
scs.variation(samp1), scs.variation(samp2)

[OUT]
(4.090657648137783, 1.2223438764152452)
```

我们还有两个相关的样本测试，代码非常相似。

```py
# Hypothesis test
scs.ttest_rel(samp1, samp2)
```

类似地，还有两个样本的 Kolmogorov-Smirnov 比较。KS 测试将比较两个样本的经验累积分布，以确定它们是否匹配得非常紧密，从而帮助测试它们是否来自同一总体。

```py
# KS test for two samples
ks_2samp(sample1, sample2, alternative='two-sided')
```

## 重采样

Scipy 有重采样函数，如 Bootstrap 和蒙特卡洛模拟。

### Bootstrap

首先，是`bootstrap`。它对样本进行选择统计量*N*次计算，并返回其置信区间。

```py
# Bootstrap
dist = scs.norm.rvs(loc=10, scale=1, size=300, random_state=12)

dist = (dist,)  # samples must be in a sequence, as per documentation
scs.bootstrap(dist, statistic=np.mean, confidence_level=0.95)
```

```py
[OUT]
BootstrapResult(confidence_interval=ConfidenceInterval(low=9.717562154498236, 
high=9.955179688263437), 
bootstrap_distribution=array([9.84762955, 9.87137856, 9.82459403, ..., 
9.89246925, 9.81027895, 9.83134846]), standard_error=0.06040179036433725)
```

### 蒙特卡洛测试

现在，`monte_carlo_test`相对复杂一些，理解它花了我一些时间。我在参考文献部分留下了一些好文章，以便你在想要深入了解时参考。

简而言之，这个函数所做的就是比较从提供的样本计算出的统计量与在样本正态分布的零假设下从一系列合成正态样本中得到的相同统计量。如果你得到一个更极端的值，那么两个样本来自同一分布的零假设就被否定了。

让我们看看实际操作。

假设我们有一个平均体重为 70kg，标准差为 10kg 的 10 人样本。现在让我们使用蒙特卡洛模拟（10k 次模拟）来测试这个样本在 95%的置信水平上是否在统计上比总体（平均体重 65kg，标准差 10kg）重。

```py
# Generate a sample from a normally distribution
x = scs.norm.rvs(loc=70, scale=10, size=10).astype(np.int32)
rvs = lambda size: scs.norm.rvs(loc=65, scale=10, size=size).astype(np.int32)

# Monte Carlo Test
scs.monte_carlo_test(x, rvs, np.mean, n_resamples=10000, alternative='greater')
```

```py
[OUT]
MonteCarloTestResult(statistic=68.3, pvalue=0.11678832116788321, null_distribution=array([60.9, 63.1, 65.1, ..., 63.2, 61.9, 67.3]))
```

根据我们的模拟，p 值高于 5%的显著性水平，因此我们未能拒绝零假设，并得出结论，样本组实际上并不比真实总体重。

我们当然可以使用简单的 T 检验来得到类似的结果，但因为我们使用`monte_carlo_test`模拟了*N*次，所以它可能更准确。

```py
x = scs.norm.rvs(loc=70, scale=10, size=10).astype(np.int32)
y = scs.norm.rvs(loc=65, scale=10, size=10).astype(np.int32)

# T-Test of means
scs.ttest_ind(x, y, equal_var=True) 
```

```py
[OUT]
TtestResult(statistic=1.688107424484386, pvalue=0.1086404147869201, df=18.0)
```

## 转换

最后，让我们谈谈可以使用 Scipy 进行的某些转换。

标准化目标变量也是获取更准确预测的常见程序。实现这一目标的一种方法是通过 Scipy 中可用的`boxcox`转换。

```py
# sample Exponential Distribution
exp_ = scs.exponpow.rvs(b=10, loc=3, scale=1, size=300, random_state=12)

# Box Cox
boxcox_transformed = scs.boxcox(exp_)
```

> Box-Cox 转换是一种统计技术，它使用最优的幂值将数据转换成正态分布。

好的。我们已经创建了一个指数分布，然后使用 Box-Cox 进行标准化。现在我们可以绘制结果。

```py
# Create figure
fig = plt.figure(figsize=(9, 7))

# Subplot 1
ax1 = fig.add_subplot(211)
scs.probplot(exp_, plot=ax1)
ax1.set_xlabel('')
ax1.set_title('Probplot against normal distribution')

# Subplot 2
ax2 = fig.add_subplot(212)
scs.probplot(boxcox_transformed[0], plot=ax2);
ax2.set_title('Probplot after Box-Cox transformation');
```

上述代码片段的结果是下一个图表。看看 Box-Cox 转换后的变量是如何更接近正态线。

![分布已标准化。图片由作者提供。](img/9abd81aaf1003aaf2f10587f184b436d.png)

分布已标准化。图片由作者提供。

由于我们没有在 Box-Cox 转换中使用`lmbda`参数，所以*函数已经计算了最优值，并将其作为数组的第二个元素返回*。

但我们也可以使用`boxcox_normmax`来计算在需要时仅最优的 lambda 值。

```py
# Calculating optimal lambda with Scipy
scs.boxcox_normmax(exp_)
```

### Z 分数

另一种可能的转换是计算数组中值的 Z 分数。Z 分数是当观测值转换到标准正态分布（均值=0，标准差=1）时的等效值。这种转换很简单。

> Z 分数是当观测值转换到标准正态分布（均值=0，标准差=1）时的等效值。

```py
# Distribution
dist = [12,23,13,34,55,16,1]

# Calculating Z scores = "point_estimate - mean/std"
Z = scs.zscore(dist)
Z
```

```py
[OUT]
array([-0.60825887,  0.06082589, -0.54743299,  0.72991065,  2.00725429,  -0.36495532, -1.27734364])
```

从中，我们可以使用累积分布函数（CDF）来计算比分布中每个点更极端的结果的概率。

```py
# Use the cumulative distribution function (CDF) to find the probability
probability = scs.norm.cdf(Z)

for i,n in zip(probability,dist):
  if i < 0:
    print(f"Probability of a number more extreme than {n}:", i)
  else:
    print(f"Probability of a number more extreme than {n}:", 1-i)
```

```py
[OUT]
Probability of a number more extreme than 12: 0.7284921038135481
Probability of a number more extreme than 23: 0.4757489366442327
Probability of a number more extreme than 13: 0.7079593510974136
Probability of a number more extreme than 34: 0.23272240120113985
Probability of a number more extreme than 55: 0.02236129701530054
Probability of a number more extreme than 16: 0.6424276224116628
Probability of a number more extreme than 1: 0.8992595228449655
```

如预期的那样，随着我们分布中数字的增加，找到更极端值的概率就越低。

## 在你离开之前

好吧，我相信我们在这两篇文章中已经涵盖了大量的内容。

这份材料对于任何愿意学习更多关于 Scipy 并将其工具添加到他们的数据科学工具箱的人来说是一个很好的资源。

请务必将这些帖子加入书签，并且始终查看文档来理解这个优秀包中的函数。

再次提醒，你可以在这个 GitHub 仓库中访问整个代码：

> [**Studying/Python/scipy at master · gurezende/Studying**](https://github.com/gurezende/Studying/tree/master/Python/scipy)

如果你喜欢这个内容，别忘了关注我。

> [**Gustavo Santos – Medium**](https://gustavorsantos.medium.com/)

还可以在[LinkedIn](https://www.linkedin.com/in/gurezende/)上找到我。

## 参考文献

> [**统计函数（scipy.stats） – SciPy v1.14.1 手册**](https://docs.scipy.org/doc/scipy/reference/stats.html)
> 
> [**蒙特卡洛假设检验与传统参数检验的比较**](https://medium.com/@snp.kriss/monte-carlo-hypothesis-tests-versus-traditional-parametric-tests-669a701a0b9c)
> 
> [**nbviewer 上的笔记本**](https://nbviewer.org/github/scipy/scipy-cookbook/blob/main/ipython/ResamplingAndMonteCarloMethods/resampling_tutorial_1.ipynb)
> 
> [**boxcox – SciPy v1.14.1 手册**](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.boxcox.html#scipy.stats.boxcox)
