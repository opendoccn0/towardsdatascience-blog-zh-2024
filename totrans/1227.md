# 无监督学习系列：探索均值漂移算法

> 原文：[`towardsdatascience.com/unsupervised-learning-series-exploring-mean-shift-algorithm-2be0adc6354c`](https://towardsdatascience.com/unsupervised-learning-series-exploring-mean-shift-algorithm-2be0adc6354c)

![](img/b2ef8dd7162b7efb5192737b6b5a354d.png)

*K-Means, 层次聚类，期望最大化* 和 *DBScan* 可能是你在机器学习背景下最熟悉的几种聚类算法。

然而，还有一种基于密度的算法已经解决了从卫星图像分割到目标跟踪的各种问题，它的名字就是均值漂移。该算法以其通过围绕数据点密度较高的区域建立聚类来寻找特定数据集的模态而闻名。

可视化均值漂移很简单。通常，我使用摩天大楼天际线类比。如果你考虑摩天大楼天际线：

![使用摩天大楼的密度聚类 - 由微软图像设计师 AI 生成的图像](img/2a250302602ad03442a483d42c68b241.png)

使用摩天大楼的密度聚类 – 由微软图像设计师 AI 生成的图像

如果我们将摩天大楼视为我们的数据点，我们可以清楚地看到两个不同的密度聚类：

![使用摩天大楼的密度聚类 - 由微软图像设计师 AI 生成的图像](img/78575b189199ed7bf9b5fccd50b6c864.png)

使用摩天大楼的密度聚类 – 由微软图像设计师 AI 生成的图像

但让我们放大下面的图像，以查看更多的摩天大楼区域。当我们放大图像时，我们可以看到其他密度的聚类，具有不同的“峰值”大小：

![使用摩天大楼的密度聚类 - 由微软图像设计师 AI 生成的图像](img/a89b63def93ba1a18d241466d25b2ce8.png)

使用摩天大楼的密度聚类 – 由微软图像设计师 AI 生成的图像

均值漂移算法的目标是在数据集中找到这些不同（峰值不同的）聚类。它通过移动聚类均值直到它们达到一个“峰值”，类似于 *DBScan*。

这是一个强大的技术，尤其是在我们的数据包含非球形聚类时。

在这篇博客文章中，我们将：

+   查看均值漂移算法的逐步实现。

+   检查算法的 `sklearn` 实现。

+   通过实际案例研究算法的使用。

如果你愿意，也可以通过以下链接查看本无监督学习系列的其它博客文章：

+   [K-means](https://towardsdatascience.com/unsupervised-learning-method-series-exploring-k-means-clustering-d129fff3ab6a?sk=0618fadb196a71ce4b9f378f9ee83107)

+   [层次聚类](https://towardsdatascience.com/unsupervised-learning-series-exploring-hierarchical-clustering-15d992467aa8?sk=87714b0d7aa252330dd7a8d3b1c620f4)

+   [自组织映射](https://towardsdatascience.com/unsupervised-learning-series-exploring-self-organizing-maps-fe2efde9f7a1?sk=0a2649f9b411c236c2682729a5e616b4)

+   [DBScan](https://towardsdatascience.com/unsupervised-learning-series-exploring-dbscan-624c820290ce?sk=b12738fd430804b400cabc7910329555)

与后者（*DBScan*，另一种基于密度的算法）相比，均值漂移只需要调整一个超参数。这伴随着一定的代价，因为它不像*DBScan*那样能够提供对异常值的鲁棒性。

希望你已经准备好了，让我们开始吧！

* * *

## 为什么 K-Means 不适用于非球形形状

在介绍均值漂移算法时，我们将首先了解为什么传统的聚类方法在某些数据集上失败。以以下生成的客户数据集为例。我们的两个变量是*年收入（以千欧元为单位）*和一组客户的*平均消费*：

![客户数据集 - 作者图片](img/6e6bf0c031de6fb7d9d7252c6a689b9a.png)

客户数据集——作者图片

在视觉上，很难理解这个数据集上有多少不同的聚类。我们可以考虑三个、四个或五个。例如，如果我们考虑 5 个不同的聚类，我们可能会概述以下内容：

![客户数据集可视化聚类——作者图片](img/33946495fa8df7bdbac3d7d3eaec3715.png)

客户数据集可视化聚类——作者图片

尽管上面的图片有点误导我们。与大多数处理距离的聚类算法一样，标准化我们的数据非常重要——让我们来做这件事：

![客户标准化数据集——作者图片](img/58e4c3cea22d4541c8b7109c4130e00b.png)

客户标准化数据集——作者图片

现在，我们的密度略有不同：

![客户标准化数据集可视化聚类 - 作者图片](img/4fbf41c9fb3f168369605e146e9fc749.png)

客户标准化数据集可视化聚类——作者图片

另一个假设是将一些这些数据点组合成 3 个或 4 个聚类。当然，这样做在视觉上有点棘手，那么 K-Means 在这个数据集中会如何表现——首先让我们看看 5 个聚类的例子：

![数据集上的 K-Means 解决方案 - 作者图片](img/017887e47155da5455cf7281dc3d136e.png)

数据集上的 K-Means 解决方案——作者图片

正如你所见，K-Means 聚类在定义这些聚类方面有些麻烦。大多数情况下，这主要是因为数据的*非球形*性质。让我们看看如果我使用 4 个聚类的 k-means 解决方案会发生什么：

![4 个聚类数据集上的 K-Means 解决方案 - 作者图片](img/37eeaa6a4e40728a1d8e2dc780fb544c.png)

数据集上的 4 个聚类 K-Means 解决方案——作者图片

这是一个有趣的解决方案，但变得过于受异常值的影响。注意这三个数据点如何严重影响其中一个聚类：

![异常值影响 - 作者图片](img/3189ea55fa860e94e4032bef8a30084b.png)

异常值影响 - 作者图片

现在，让我们看看*均值漂移*会发生什么：

![均值漂移解决方案 - 图片由作者提供](img/c98c458050697827cd52aad1c58a5de8.png)

均值漂移解决方案 - 图片由作者提供

我们看到与之前看到的密度更一致的簇。虽然解决方案并不完美，但这是算法发现的一个有趣的模式。

但为什么均值漂移与 K-Means 如此不同呢？像往常一样，没有问题是不被解答的——让我们看看！

* * *

## 均值漂移步骤详解

首先，我们将从我们的数据集的干净版本（没有分配任何簇）开始。均值漂移从随机数据点（下面用橙色突出显示）开始：

![随机选择的数据点 - 图片由作者提供](img/d191edf19a17857a32ea1a4da8c0ed9e.png)

随机选择的数据点 - 图片由作者提供

下一步是在这个数据点周围画一个半径（算法的超参数）的圆。我将定义 0.1 为我们的圆的半径值：

![半径定义 - 图片由作者提供](img/a2a9b1c02d77dbe7d55893dd6a6688d6.png)

半径定义 - 图片由作者提供

*注意：从现在开始，我将展示平方图，这样我们就可以正确地看到由半径生成的圆。默认的 matplotlib 定义显示一个省略号，因为图表在 x 轴上被拉伸。*

我们现在需要执行均值漂移算法的一个关键步骤：**移动操作！**

这实际上非常简单。根据核函数，我们将把这个橙色点拖动到其密度中心。在均值漂移中使用的最著名的核函数是：

+   高斯核

+   墨西哥帽核

+   均匀核

高斯核和墨西哥帽核认为距离中心越远的点在移动操作中应该有更小的影响。均匀核稍微不太灵活，它表明半径内的任何数据点在移动操作中应该有相同的影响。

我们将以均匀核为例，因为它简单，尽管高斯核也经常被使用。

首先，我们需要评估哪些数据点在我们的半径内：

![半径内的突出点 - 图片由作者提供](img/5c35c03261150a63678c704383b5f510.png)

半径内的突出点 - 图片由作者提供

我会考虑那些接触到半径某一部分的每一个数据点都是圆的一部分。对这组数据点（以及该点本身）进行子集划分：

![半径内的客户子集 - 图片由作者提供](img/d7053c7fb64d6f6df31078111c77bd46.png)

半径内的客户子集 - 图片由作者提供

现在，我们可以使用这个客户子集的*年龄*和 _ 年收入*的平均值来拖动“重心”。

+   *年龄*的平均值大约为 0.0679

+   _ 年收入*的平均值大约为 0.324

这两个值包含了我们将要移动到半径内的均值坐标：

![均值漂移操作 - 图片由作者提供](img/ba7ef2408592354c218ed15444deb68a.png)

均值漂移操作 - 图片由作者提供

我们的重心被移动到了西北方向。让我们重新定位它：

![位移质心 - 作者图片](img/6880d674b31fd80d6b7a2fe39bb686e8.png)

位移质心 – 作者图片

在这种情况下，我们的新半径触及相同的数据点。我们的质心收敛到这个区域，并将停留在那里。

下一个迭代将对每个数据点执行完全相同的操作。让我们可视化一下在另一个区域的不同数据点会发生什么：

![第二个随机数据点示例 - 作者图片](img/f348b3f33f41b224b6ce3fcb896697c5.png)

第二个随机数据点示例 – 作者图片

在这种情况下，均值将向东南方向移动。如果我们从一个孤立的数据点开始：

![第三个随机数据点示例 - 作者图片](img/a8affc0b5c908c92a7df34305daa866f.png)

第三随机数据点示例 – 作者图片

在这种情况下，从这个数据点开始的均值不会改变。这个数据点将单独形成一个聚类。

在算法运行过程中，不同的数据点会落在同一个“质心”上。这些峰值将合并形成一个聚类（不同的*均值漂移*实现可能在最后一步以不同的方式完成）。关键是所有实现都遵守原则：“相同的密度峰值，相同的聚类”。

根据实现方式，算法会在满足以下条件之一时结束：

+   达到用户给定的一定数量的迭代次数。一次迭代等于一次遍历所有数据点。

+   几次迭代后，质心不再移动。

+   一些实现定义，当所有聚类峰值都在半径边界内时，算法应该结束。

在`sklearn`的实现中，选择的是路线 1 – 默认情况下，算法在 300 次迭代后停止。

均值漂移只有一个重要的超参数 – 半径。比较以下两种解决方案：

![半径 = 0.1 - 作者图片](img/a2a9b1c02d77dbe7d55893dd6a6688d6.png)

半径 = 0.1 – 作者图片

我们正在回顾我们的第一个示例 – 在这种情况下，我们的半径是 0.1。如果我们提高这个值会发生什么？

![半径 = 0.5— 作者图片](img/a8d781c8a4fa6ad9d650f7141d0549a5.png)

半径 = 0.5— 作者图片

半径为 0.5 时，我们可以看到更多的点会倾向于导航到相同的密度峰值。半径超参数（用户定义）的缺点是它对每个数据点都是相同的。因此，均值漂移可能无法很好地处理包含不同密度聚类的数据集。

毫不意外，位移是算法中最重要的操作！是时候看看它在`sklearn`实现中的实际应用了！

* * *

### 均值漂移的实际应用

由于客户细分是聚类算法最古老（也是最相关）的使用之一，我们将使用可在[UCI 机器学习仓库](https://archive.ics.uci.edu/dataset/292/wholesale+customers)找到的批发客户数据集进行实验。

我们将从数据集的常规加载操作开始：

```py
import pandas as pd
wholesale_customers = pd.read_csv('data/Wholesale customers data.csv')
```

这里是它的预览：

![批发客户数据集预览 - 图像由作者提供](img/4b5077f96d769336a64f1140238c8f38.png)

批发客户数据集预览 - 图像由作者提供

根据 UCI 存储库中可用的元数据，列的描述如下：

+   FRESH：新鲜产品的年度支出（m.u.）（连续）；

+   MILK：牛奶产品的年度支出（m.u.）（连续）；

+   GROCERY：杂货产品的年度支出（m.u.）（连续）；

+   FROZEN：冷冻产品的年度支出（m.u.）（连续）

+   DETERGENTS_PAPER：洗涤剂和纸制品的年度支出（m.u.）（连续）

+   DELICATESSEN：熟食制品的年度支出（m.u.）（连续）；

+   CHANNEL：客户的渠道 - 酒店餐饮（酒店/餐厅/咖啡馆）或零售渠道（名义）

+   REGION：客户所在的区域：“里斯本、波尔图或其他（名义）”

对于这个例子，我们只使用货币值。

我们均值漂移解决方案的第一步是确定算法的`带宽`。`带宽`代表我们在逐步示例中看到的半径。

手动估计带宽非常困难。`sklearn`中有一个很酷的函数`estimate_bandwith`，它使用最近邻平均距离来找到一个良好的基线值。

但在检查带宽之前，你认为有什么遗漏的吗？我们正在处理一个与距离相关的算法，所以……我们需要标准化！

```py
from sklearn.preprocessing import MinMaxScaler

mmc = MinMaxScaler()
scaled_dataset = mmc.fit_transform(
    wholesale_customers[['Fresh','Milk','Grocery','Frozen','Detergents_Paper','Delicassen']]
)
```

使用缩放后的数据集，我们可以运行`estimate_bandwith`：

```py
from sklearn.cluster import MeanShift, estimate_bandwidth

bandwith_estimation = estimate_bandwidth(scaled_dataset)
```

估计的带宽大约为 0.183。现在我们可以将算法拟合到缩放后的数据集：

```py
meanshiftmodel = MeanShift(bandwidth=bandwith_estimation)
wholesale_customers['meanshift_clustering'] = meanshiftmodel.fit_predict(
    scaled_dataset
)
```

让我们看看每个集群有多少数据点：

```py
wholesale_customers['meanshift_clustering'].value_counts()
```

![集群数据点计数 - 图像由作者提供](img/8912e5a10510e57d3ff52add62022564.png)

集群数据点计数 - 图像由作者提供

我们有一些只包含一个数据点的集群。这些可能是被我们的半径隔离的异常值。我们可以使用以下三种替代方案：

+   我们可以在拟合算法之前手动删除单变量异常值。

+   我们可以从我们的数据集中删除这些集群。

+   我们可以提高我们使用的带宽并再次运行聚类解决方案。

让我们来看看后者！

```py
meanshiftmodel = MeanShift(bandwidth=bandwith_estimation+0.1)
wholesale_customers['meanshift_clustering_extra_band'] = meanshiftmodel.fit_predict(
 scaled_dataset
)
```

再次检查集群：

![集群数据点计数 - 图像由作者提供](img/9bd6e116820e5bfcfca656a668caff7c.png)

集群的点数统计 - 图像由作者提供

哦不！太高了。调整`带宽`参数很难。让我们接受我们拥有的第一个解决方案，并手动删除异常值集群：

```py
outlier_clusters = (
    wholesale_customers['meanshift_clustering'].value_counts().loc[
        wholesale_customers['meanshift_clustering'].value_counts() <= 3
    ]
).index

clustering_solution = wholesale_customers.loc[~wholesale_customers.meanshift_clustering.isin(outlier_clusters)]
```

检查我们集群的描述：

```py
clustering_solution.groupby(['meanshift_clustering']).mean().iloc[:,2:]
```

![集群描述 - 图像由作者提供](img/b93e1d0307237e6b609868ddc4b1edd9.png)

集群描述 - 图像由作者提供

太棒了！所以我们的第一个集群（集群 0）的特点是新鲜购买者适中，其他类别值较低。

集群 1 的特点是杂货和洗涤剂购物者众多。

最后，集群 4 的特点是杂货和冷冻购物者众多。

关于这种轮廓分析的一个警告——在密度簇上使用简单的*均值轮廓分析*是一个有偏的解决方案（尤其是在均值漂移中，簇可能不是球形的）。另一种分析和检查聚类质量的方法是使用[T-SNE](https://en.wikipedia.org/wiki/T-distributed_stochastic_neighbor_embedding)或 UMAP 嵌入绘制聚类解决方案。

此外，通过簇中数据点的分布来看，这不是一个适用于基于密度聚类方法的良好数据集。当你看到单个簇中数据点的浓度很高时，应该测试其他方法（但别忘了首先玩转带宽参数）。

* * *

希望你喜欢这篇关于均值漂移聚类的博客文章！正如之前提到的，这是一个有趣的基于密度的算法，可以在你的数据中找到有趣的模式。

优点在于，均值漂移可以在数据中找到非球形簇，同时揭示不同的分布峰值。缺点是，它倾向于将异常值孤立为簇。此外，带宽超参数相对难以调整。

如果你对其他无监督学习算法感兴趣，请随意查看本系列的其他博客文章：

+   [K-means](https://towardsdatascience.com/unsupervised-learning-method-series-exploring-k-means-clustering-d129fff3ab6a?sk=0618fadb196a71ce4b9f378f9ee83107)

+   [层次聚类](https://towardsdatascience.com/unsupervised-learning-series-exploring-hierarchical-clustering-15d992467aa8?sk=87714b0d7aa252330dd7a8d3b1c620f4)

+   [自组织映射](https://towardsdatascience.com/unsupervised-learning-series-exploring-self-organizing-maps-fe2efde9f7a1?sk=0a2649f9b411c236c2682729a5e616b4)

+   [DBScan](https://towardsdatascience.com/unsupervised-learning-series-exploring-dbscan-624c820290ce?sk=b12738fd430804b400cabc7910329555)

如果你想阅读/查看更多与 AI 和 DS 相关的内容，请订阅我的 YouTube 频道 "*The Data Journey*"：

![`www.youtube.com/@TheDataJourney42`](img/dec42e2b4dd66df01de39de325ed3795.png)

[`www.youtube.com/@TheDataJourney42`](https://www.youtube.com/@TheDataJourney42)

*本文中使用的数据集是 Wholesale Customer Dataset，许可证为 Creative Commons Attribution 4.0 (*[`archive.ics.uci.edu/dataset/292/wholesale+customers`](https://archive.ics.uci.edu/dataset/292/wholesale+customers))
