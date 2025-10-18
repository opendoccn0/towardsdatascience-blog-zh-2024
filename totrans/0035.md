# 5 个有用的可视化工具来增强你的分析

> 原文：[`towardsdatascience.com/5-useful-visualizations-to-enhance-your-analysis-022a5dd67912`](https://towardsdatascience.com/5-useful-visualizations-to-enhance-your-analysis-022a5dd67912)

![由 ANIRUDH 在 Unsplash 上的照片](img/75c6338261c1bb2c216e2bf18cfc4da8.png)

由[ANIRUDH](https://unsplash.com/@lanirudhreddy?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/lighted-number-5-kCes633Hh1M?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

* * *

## 简介

Seaborn 已经存在很长时间了。

我敢打赌，它是最为人所知且广泛使用的可视化库之一，因为它对初学者友好，使非统计学家能够构建强大的图形，帮助人们通过统计数据提取见解。

我不是统计学家。我对这个主题的兴趣来自数据科学。我需要学习统计概念来更好地完成我的工作。所以我很喜欢能够轻松访问直方图、置信区间和线性回归，而且代码量非常少。

Seaborn 的语法非常简单：`sns.type_of_plot(data, x, y)`。使用这个简单的模板，我们可以构建许多不同的可视化，例如`barplot`、`histplot`、`scatterplot`、`lineplot`、`boxplot`等等。

但这篇文章不是要谈论那些。它是关于其他增强型的可视化，这些可视化可以在你的分析中产生差异。

让我们看看它们是什么。

## 可视化

要创建这些可视化并跟随这个练习的代码，只需使用`import seaborn as sns`导入 seaborn。

这里使用的数据集是**[学生表现](https://archive.ics.uci.edu/dataset/320/student+performance)**，由*保罗·科尔特斯*创建，并在 Creative Commons 许可下捐赠给 UCI 存储库。可以直接使用以下代码在 Python 中导入。

```py
# Install UCI Repo
pip install ucimlrepo

# Loading a dataset
from ucimlrepo import fetch_ucirepo 

# fetch dataset 
student_performance = fetch_ucirepo(id=320) 

# data (as pandas dataframes) 
X = student_performance.data.features 
y = student_performance.data.targets

# Gather X and Y for visualizations
df = pd.concat([X,y], axis=1)

df.head(3)
```

![学生表现数据集。图片由作者提供。](img/59c08a2c63ebdf8e94eff9afc95ba2b8.png)

学生表现数据集。图片由作者提供。

现在我们来谈谈 5 个可视化。

### 1. 箱线图

选择的第一个图是`[stripplot](https://seaborn.pydata.org/generated/seaborn.stripplot.html)`。你很快就会看到为什么这个很有趣。如果我们使用这一行简单的代码，它将显示以下可视化。

```py
# Plot
sns.stripplot(data=df);
```

![学生表现数据集的箱线图。图片由作者提供。](img/31801e8214e3459eac430d37477063cd.png)

学生表现数据集的箱线图。图片由作者提供。

哇！这几乎就像 Pandas 的`df.describe()`图。在 x 轴上，我们看到所有数值变量。y 轴是每个变量的值范围。所以，通过观察这张图片，我们可以快速获得一些有趣的见解。

+   我们有很少的异常值，至少从视觉上看是这样。

+   大多数数值变量都在 0 到 5 之间。这很有道理，因为数据的文档显示这些变量已被分类。所以，这里最好的做法是将它们转换为`category`类型。

+   这个数据集中的学生年龄在 15 到 23 岁左右。

+   第一期（`G1`）和第二期（`G2`）成绩的分布非常相似。

注意我们仅从这张图中就能获得多少信息，而这只是用一行代码创建的。太神奇了！

当然，关于这个图形还有很多可以探索的。我们可以添加一些其他参数并使其更完善。让我们制作一个`failures`与最终成绩`G3`的图形，并按学校进行分离。

```py
sns.stripplot(data=df, x='failures', y='G3', hue='school', dodge=True);
```

这是结果。

![失败次数与最终成绩。图片由作者提供](img/94fa8eefec299ab9946fa50ebd671cef.png)

失败次数与最终成绩。图片由作者提供。

好极了！我们可以看到，失败次数较少的学生成绩更高，正如预期的那样。两所学校在表现上相当相似。

让我们继续。

### 2. 猫线图

哇，哇……我们已经创建了`stripplot`，但这只是针对数值变量。那么分类变量怎么办？

这就是`[catplot](https://seaborn.pydata.org/generated/seaborn.catplot.html)`派上用场的地方。这个图表将按类别绘制观测值。如果我们想按学校检查成绩，就像这样很容易。

```py
#CatPlot
sns.catplot(data=df, x='school', y='G3');
```

![最终成绩与学校的猫线图。图片由作者提供](img/34d9f3a706c05e4c165fcc740997d234.png)

最终成绩与学校的猫线图。图片由作者提供。

默认情况下，它将显示按类别抖动的散点图。但我们可以通过使用`kind`参数将其更改为其他类型，如条形图、箱形图、小提琴图。

```py
#Plot
sns.catplot(data=df, x='school', y='G3', kind= 'box');
sns.catplot(data=df, x='school', y='G3', kind= 'bar');
```

![猫线图条形图类型和箱形图类型。图片由作者提供](img/88f34f2ecdb9b368734eff632f038cd8.png)

猫线图条形图类型和箱形图类型。图片由作者提供

现在看看箱线图并没有精确地显示分布。这是一个讨论越来越多的话题。人们很难理解箱线图，尤其是那些不熟悉统计学的人。因此，这种类型图形的默认类型是散点图。

但是，即使对于那些了解百分位数概念并且习惯于查看箱线图的人来说，也很难知道箱须中有多少数据。

因此，seaborn 团队试图通过下一个将要展示的图表来解决这一问题，即增强型箱线图。

### 3. 箱线图

`[boxenplot](https://seaborn.pydata.org/generated/seaborn.boxenplot.html)`是一种增强型箱线图。这是因为它没有箱须，箱的大小根据每个百分位数中的数据量而变化。让我们绘制一个。

```py
# BoxenPlot
sns.boxenplot(data=df, x= 'traveltime' , y='G3');
```

看看下一张图，我们看到箱子的宽度根据每个百分位数上的观测值数量而变化。旅行时间类别 1（少于 15 分钟）的大多数数据点位于中间，在 10 到 14 之间，分布看起来非常类似于正态分布。

![Boxenplot 旅行时间与最终成绩对比。图片由作者提供。](img/a43aa54b74c43837b65d17d729daf9ca.png)

Boxenplot 旅行时间与最终成绩对比。图片由作者提供。

如果我们将旅行时间等于 1 的分数孤立出来，我们会看到下一个图形。

```py
sns.displot(df.query('traveltime == 1'),
              x='G3', kind='kde', aspect=2)
plt.title('Distribution KDE of Final Grade on Travel Time == 1');
```

观察到这与左侧的第一个 Boxenplot 非常相似：底部有几个孤立点，随后是接近正态分布。

![Boxenplot 与 KDE 图对比。图片由作者提供。](img/1977ba43109e69db16ed622f8f4dc706.png)

Boxenplot 与 KDE 图对比。图片由作者提供。

这确实是 Boxenplot 的一个增强。但我们还有更多图形类型要研究。继续前进。

### 4. lmplot

`[lmplot](https://seaborn.pydata.org/generated/seaborn.lmplot.html)`，线性模型图的简称，是创建数据集简单线性模型可视化的最简单方法。如果我们想检查一年级和最终成绩之间的关系，这是可视化线性模型的代码。

```py
sns.lmplot(data=df, x="G1", y= 'G3')
```

以及显示的结果。

![由 G1 预测的 G3 线性模型。图片由作者提供。](img/e8d9c214cea9e5df3603c0dbe75c04c0.png)

由 G1 预测的 G3 线性模型。图片由作者提供。

但这并不是这个函数的最佳用法。我们可以添加`hue`来模拟多级回归。在这种情况下，我们可以看到两种性别表现相似，因此基于该类别创建分层线性模型是没有意义的。

```py
sns.lmplot(data=df, x="G1", y= 'G3', hue='sex')
```

![按性别划分的 G1 与 G3 线性模型。图片由作者提供。](img/734595b2d447523ad637bb6faefb3150.png)

按性别划分的 G1 与 G3 线性模型。图片由作者提供。

此外，添加比较不同线性模型与目标变量的列是足够的简单。例如，让我们使用`col`参数添加不同学校的模型。

```py
sns.lmplot(data=df, x="G1", y= 'G3', hue='sex', col='school')
```

![按性别和学校划分的 G1 与 G3 线性模型。图片由作者提供。](img/47638d841c36e6ca950b27a2dcd3ee8d.png)

按性别和学校划分的 G1 与 G3 线性模型。图片由作者提供。

非常有用的图表，用于更深入的分析。

现在，让我们看看这篇帖子中的最后一种类型。

### 5. residplot

`[residplot](https://seaborn.pydata.org/generated/seaborn.residplot.html)`用于绘制线性回归的残差。但是，为什么这很重要呢？

好吧，我们对线性模型残差进行的测试之一是同方差性，或者只是确保残差是均匀的，使其更简单。如果我们分析的是遵循直线（线性）的关系，那么误差也遵循直线，处于一定范围内是有意义的。因此，当我们查看`residplot`时，我们希望看到一个*矩形*形状，上下方差相似。

```py
sns.residplot(data=df, x="G1", y= 'G3')
```

观察一年级预测最终成绩的线性模型的残差，我们会看到一个几乎均匀的集合，但有一些偏差。

![残差图。图片由作者提供。](img/c12aa5cba0ef482180391206b6e46e77.png)

残差图。图片由作者提供。

## 在你离开之前

太好了。现在我们拥有了另外 5 种图形类型，我们可以用于我们的分析。

优秀的探索性数据分析需要时间，因为在这个过程中会出现许多问题，并丰富我们对数据的理解。因此，拥有一些增强工具来深入探讨需要更多工作的疑问是很重要的。

+   `stripplot`: 帮助您将数据点整体可视化。就像`describe`函数的可视化一样。

+   `catplot`: 与`stripplot`类似，但用于类别。可以有多种形式，如点、条形、箱形。

+   `boxenplot`: 对箱线图的增强，填充如“胡须”中的数据量。

+   `lmplot`: 可以用于两个变量的快速简单线性模型。使用`hue`参数还可以可视化多级回归，并且可以使用`col`参数创建分面网格。

+   `residplot`: 很适合查看线性模型的残差，并检查残差的异方差性偏差发生在哪里。

如果你喜欢这个内容，请关注我。

> [**Gustavo Santos – Medium**](https://gustavorsantos.medium.com/)

此外，你可以在[LinkedIn 上找到我，这里](https://www.linkedin.com/in/gurezende/)。

## 参考文献

> [**UCI 机器学习仓库**](https://archive.ics.uci.edu/dataset/320/student+performance)
> 
> [**API 参考 – seaborn 0.13.2 文档**](https://seaborn.pydata.org/api.html)
> 
> [**你必须进行的所有统计检验以获得良好的线性回归**](https://towardsdatascience.com/all-the-statistical-tests-you-must-do-for-a-good-linear-regression-6ec1ac15e5d4)
