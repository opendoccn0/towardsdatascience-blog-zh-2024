# 使用决策树进行探索性数据分析

> 原文：[`towardsdatascience.com/using-decision-trees-for-exploratory-data-analysis-1d03558930d3`](https://towardsdatascience.com/using-decision-trees-for-exploratory-data-analysis-1d03558930d3)

* * *

## 简介

*决策树（DT）* 是最直观的机器学习算法。

就这样说了。这只是我的观点。但我确信这也是数据科学领域的一种普遍感受。

> 决策树（…）是一种机器学习方法，它也能从一系列简单选择中做出复杂决策。[Brett Lantz, Machine Learning with R]

决策树（DT）在运筹学和数据科学领域非常实用，其成功的原因在于它遵循与人类决策过程相似的过程。这个过程基于一个流程图，其中每个节点将针对给定变量进行简单的二元决策，直到我们做出最终决策。

一个简单的例子：购买 T 恤。如果我想要买一件衬衫，我可能在心中考虑几个变量，比如价格、品牌、尺码和颜色。所以我从预算开始我的决策过程：

+   如果价格超过 30 美元，我就不会买。否则，我会。

+   一旦我发现某件低于 30 美元的东西，我希望它是来自一个喜欢的品牌。如果是，我将继续决策过程。

+   现在，它适合我的尺码吗？如果是，我们就继续。

+   最后，如果这件 30 美元以下的衬衫是品牌 X，尺码 S，而且是黑色的，我会买下它，否则，我可以选择继续寻找或者用“我不会买”结束我的决策过程。

![决策树过程。图片由作者提供。](img/d38a4ce9a39d3c090b6149dbb0029b4e.png)

决策树过程。图片由作者提供。

这个过程如此逻辑简单，以至于它可以应用于各种类型的数据。这个算法的缺点是它对数据集的变化非常敏感，尤其是小数据集。因此，它很容易学习数据的小差异，并导致你的机器学习模型过拟合。

DTs 的这种质量可能会对预测构成威胁，但正是我们在探索性数据分析过程中想要利用的优势。

在这篇文章中，我们将学习如何利用决策树（DT）的力量从我们的数据中提取更好的见解。让我们继续前进。

## 什么是 EDA？

探索性数据分析，简称 EDA，是数据科学项目中我们获取数据集并探索其变量的阶段，试图尽可能多地了解哪些因素对目标变量影响最大。

在这个阶段，数据科学家希望了解数据，了解其分布情况，是否存在错误或不完整的数据，提取数据的初步见解，并可视化地学习每个解释变量如何影响目标变量。

## 在过程中使用决策树

由于决策树能够捕捉数据中最小的方差，使用它有助于理解变量之间的关系。因为我们在这里只是探索数据，所以我们不需要非常小心地进行数据拆分或算法微调。我们只需运行一个决策树以获得最佳洞察。

让我们看看如何做到这一点。

### 数据集

本练习中要使用的数据集是来自 UCI 仓库的 [学生表现](https://archive.ics.uci.edu/dataset/320/student+performance)，由 **保罗·科尔特斯** 创建。此数据集受 *Creative Commons Attribution 4.0 国际 (CC BY 4.0) 许可协议* 授权。

```py
# Importing libraries
import pandas as pd
import seaborn as sns
sns.set_style()
import matplotlib.pyplot as plt
from sklearn.tree import DecisionTreeClassifier, DecisionTreeRegressor
from sklearn.tree import plot_tree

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

![数据集视图。图由作者提供。](img/a506b6292e347582f5a9080bf2ca67ad.png)

数据集视图。图由作者提供。

我们打算确定哪些变量对这个数据集中的最终成绩 `G3` 有更大的影响。

### 使用回归决策树探索

现在，让我们构建一个决策树来检查 `failures`、`absences` 和 `studytime` 对 `G3` 的影响。

```py
# Columns to explore
cols = ['failures', 'absences', 'studytime']

# Split X &amp; Y
X = df[cols]
y = df.G3

# Fit Decision Tree
dt = DecisionTreeRegressor().fit(X,y)

# Plot DT
plt.figure(figsize=(20,10))
plot_tree(dt, filled=True, feature_names=X.columns, max_depth=3, fontsize=8);
```

这就是生成的决策树。

![决策树。图由作者提供。](img/c20ce581604992f150d0e0871a9c26bd.png)

决策树。图由作者提供。

现在我们有一个很好的可视化来理解我们列出的那些变量之间的关系。以下是我们可以从这个树中得到的洞察：

+   我们知道，每个框内的左侧表示“是”，右侧表示“否”是第一行条件的状态。

+   **失败次数较少（< 0.5，或者说零）的学生，其成绩更高**。只需观察左侧每个框的 *值* 都高于右侧的。

+   **对于没有失败的学生，那些 `学习时间 > 2.5` 的学生获得更高的成绩**。其 *值* 高出近一分。

+   **没有失败、`学习时间 < 1.5` 且缺课少于 22 次的学生，其最终成绩**比那些学习时间较少且缺课较多者要高。

### 闲暇时间与外出

如果我们想探索基于闲暇时间和外出频率的学生成绩，以下是相应的代码。

```py
# Columns to explore
cols = ['freetime', 'goout']

# Split X &amp; Y
X = df[cols]
y = df.G3

# Fit Decision Tree
dt = DecisionTreeRegressor().fit(X,y)

# Plot DT
plt.figure(figsize=(20,10))
plot_tree(dt, filled=True, feature_names=X.columns, max_depth=3, fontsize=10);
```

![决策树外出/闲暇时间。图由作者提供。](img/e6f1e6281f6c99837a2e3c166351f5b0.png)

决策树外出/闲暇时间。图由作者提供。

变量 `goout` 和 `freetime` 的范围从 1=非常低到 5=非常高。注意，那些不常外出（< 1.5）且没有闲暇时间（<1.5）的学生，其成绩与那些经常外出（>4.5）且有一定闲暇时间的学生一样低。最佳成绩来自那些在外出 > 1.5 和闲暇时间在 1.5 到 2.5 范围内平衡的人。

### 使用分类决策树探索

同样的练习也可以用分类树算法来完成。逻辑和编码是相同的，但现在显示的结果值是预测的类别，而不是一个值。让我们用一个简单的例子来看看另一个数据集，来自 Seaborn 包的 *Taxis*（BSD 许可证），它包含纽约市的一组出租车行程。

如果我们想探索行程总金额与支付方式之间的关系，以下是相应的代码。

```py
# Load the dataset
df = sns.load_dataset('taxis').dropna()

# Columns to explore
cols = ['total']

# Split X &amp; Y
X = df[cols]
y = df['payment']

# Fit Decision Tree
dt = DecisionTreeClassifier().fit(X,y)

#Plot Tree
plt.figure(figsize=(21,10))
plot_tree(dt, filled=True, feature_names=X.columns, max_depth=3, 
          fontsize=10, class_names=['cash', 'credit_card']);
```

![出租车总费用与支付方式对比。图片由作者提供。](img/49bcb3b25fcb8a7e0ea55894db12b962.png)

出租车总费用与支付方式对比。图片由作者提供。

只看生成的树，我们可以看到，较低的总金额更有可能用现金支付。总金额低于 9.32 美元的一般都是用现金支付的。

很酷，不是吗？

## 在你离开之前

在本教程中，我们学习了一种快速使用决策树来探索数据集中变量之间关系的方法。

此算法可以快速捕捉到最初不易发现的模式。我们可以利用决策树的力量找到那些数据分割，从而使我们能够从中提取出深刻的见解。

关于代码的快速说明：在`plot_tree()`函数中，你可以使用`max_depth`特性来设置你想要的层数。你还可以在*sklearn*的 DT 实例中设置这个超参数。这取决于你。使用`plot_tree`的优势在于你可以快速测试许多不同的深度，而无需重新训练模型。

```py
plot_tree(dt, filled=True, feature_names=X.columns, max_depth=3);
```

如果你喜欢这个内容，请关注我以获取更多。

> [**Gustavo Santos – Medium**](https://gustavorsantos.medium.com/)

在[LinkedIn](https://www.linkedin.com/in/gurezende/)上找到我。让我们建立联系。

## 参考文献

> [**决策树 – 维基百科**](https://en.wikipedia.org/wiki/Decision_tree)
> 
> [**UCI 机器学习仓库**](https://archive.ics.uci.edu/dataset/320/student+performance)
> 
> [**GitHub – mwaskom/seaborn-data: Data repository for seaborn examples**](https://github.com/mwaskom/seaborn-data)
> 
> [**DecisionTreeRegressor**](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeRegressor.html)

我想提到的良好参考：我从这位伟大的巴西数据科学家 Teo Calvo 那里学到了这项技术。他在 Teo Me Why 频道有一个很棒的免费项目，每天都有生活分享。如果你说葡萄牙语，可以了解更多关于他的工作。

> [**Olá, boas vindas!**](https://teomewhy.org/)
