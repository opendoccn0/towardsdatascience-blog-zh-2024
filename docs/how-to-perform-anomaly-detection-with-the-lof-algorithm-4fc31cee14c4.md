# 如何使用 LOF 算法进行异常检测

> 原文：[`towardsdatascience.com/how-to-perform-anomaly-detection-with-the-lof-algorithm-4fc31cee14c4`](https://towardsdatascience.com/how-to-perform-anomaly-detection-with-the-lof-algorithm-4fc31cee14c4)

![Priscilla Du Preez 🇨🇦在 Unsplash 上的图片](img/05a41cac886866525844c1835145aeb9.png)

图片由[Priscilla Du Preez 🇨🇦](https://u[nsplash](https://unsplash.com/photos/gray-and-brown-local-sign-acNPOikiDRw?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash).com/@priscilladupreez?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在 Unsplash 上提供

异常检测，尽管很有用，但通常在机器学习课程中被跳过。异常检测有许多应用，尤其是在欺诈检测和系统监控等领域。

如果你一直关注我的博客，你会记得我之前写过一篇关于使用隔离森林进行异常检测的文章。

> [**如何使用隔离森林算法进行异常检测**](https://towardsdatascience.com/how-to-perform-anomaly-detection-with-the-isolation-forest-algorithm-e8c8372520bc)

除了隔离森林之外，还有一种称为局部异常因子（LOF）的异常检测方法，在实践中也表现良好。**在这篇文章中，我将简要介绍 LOF 算法，并演示如何使用 Python 进行异常检测。**

## 本地异常因子（LOF）算法的工作原理

LOF 算法是一种无监督的异常检测算法。它借鉴了 K 最近邻算法的概念，并基于一个点与其局部邻居的隔离程度来产生异常分数。**该算法的基本假设是，异常或异常值将比其他点具有更低的密度（更远的最近邻）。**

要完全解释这个算法如何计算异常分数，我们需要理解以下四个概念，并按以下顺序进行：

1.  **K 距离**

1.  **可达距离**

1.  **局部可达距离**

1.  **局部异常因子**

### K 距离

k 距离是指一个点到其第 k 个最近邻的距离。我们选择的 k 值是 LOF 算法的超参数，我们可以通过实验来产生不同的结果。考虑下面的图，其中点 A 的第二个最近点（或第二个最近邻）是点 B，因此 k 距离 k=2 由下面圆的半径表示。

![点 A 的 K 距离图解，k=2。图片由作者提供](img/c17a40cff909a2af020d8c53c28b9a51.png)

点 A 的 K 距离图解，k=2。图片由作者提供

### 可达距离

可达距离（RD）是一个基于 k 距离的概念，它定义了两个点之间的最大值，即第二个点的 k 距离和两个点之间的实际距离。

![可达距离的公式。图片由作者提供。](img/ef13c821a17881f40160bd71f1f3c3d8.png)

可达距离的公式。图片由作者提供。

注意，可达距离不是一个真正的距离度量，因为它不是对称的。然而，在这个算法中，它却具有一个重要的概念性作用，因为一个点的 k 近邻内的所有点距离都是相等的。考虑以下图像，其中当 k=2 时，点 B 和 C 从 A 的可达距离相同。换句话说，RD(B, A)和 RD(C, A)是相等的。注意，这两个值相等是因为 A 是参考点，我们正在计算 A 的 k 距离，即 A 到 B 的距离。

![可达距离的演示。RD(C, A)是从 A 到 B 的距离。图片由作者提供。](img/107889efb01a2609c9813d26fba1d64f.png)

可达距离的演示。RD(C, A)是从 A 到 B 的距离。图片由作者提供。

### **局部可达距离**

局部可达距离（LRD）是特定点到其邻域中所有点的平均可达距离的乘法逆。我们可以用以下列出的公式表示 LRD。

![点的局部可达距离的公式。图片由作者提供。](img/998513f7e70f1f86b2a75f6e574fa183.png)

点的局部可达距离的公式。图片由作者提供。

注意，在下面的公式中，我们使用集合符号来表示参考点邻域中所有点的平均可达性。分母中的竖线表示邻居集合的大小。以下图表展示了使用实数的示例。

![A 的 LRD 是通过考虑最近两个邻居 B 和 C 的 RD 来计算的。图片由作者提供。](img/d936fad8b1cde08a1812722a1da06449.png)

A 的 LRD 是通过考虑最近两个邻居 B 和 C 的 RD 来计算的。图片由作者提供。

请记住，LRD 只作用于给定点的 k 近邻内的可达距离。

### 局部异常因子

局部异常因子（LOF）是建立在先前概念——局部可达距离——之上的另一种度量。一个点的局部异常因子定义为它的邻居的平均局部可达距离除以其局部可达距离。LOF 可以用以下公式表示。

![局部异常因子的公式。图片由作者提供。](img/f9a8ded1fd77b1c446b29eb111bf4cbc.png)

局部异常因子的公式。图片由作者提供。

我们再次使用集合符号在上述公式中表示参考点邻居集合的平均 LRD。一旦我们计算了特定点的 LOF，我们可以解释该值并使用以下逻辑确定它是否为异常值：

1.  **LOF(A) ~ 1 – 这意味着 A 的密度或局部冗余度与其邻居相似。**

1.  **LOF(A) < 1 – 这意味着 A 的密度或局部冗余度高于其邻居，意味着它是一个内点。**

1.  **LOF(A) > 1 – 这意味着 A 的密度或局部冗余度低于其邻居，意味着它是一个异常值或异常。**

与隔离森林算法类似，LOF 算法也产生一个作为异常分数的度量，但局部异常因子的值范围要大得多。

## 实际示例

现在我们已经了解了 LOF 算法的工作原理，是时候通过一个实际示例来了解如何在 Python 中使用这个算法了。你可以在这个实际教程的 GitHub 上找到所有代码：[GitHub](https://github.com/AmolMavuduru/LOFAnomalyDetection)。

### 导入库

要开始，我们可以导入一些相当标准的库以及来自 scikit-learn 的 LocalOutlierFactor 模块。

```py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.neighbors import LocalOutlierFactor
%matplotlib inline
```

### 创建数据集

现在我们已经导入了必要的库，我们可以使用 scikit-learn 的 make_blobs 函数创建一个用于异常检测的数据集，如下所示。

```py
from sklearn.datasets import make_blobs

n_samples = 500
outliers_fraction = 0.05
n_outliers = int(outliers_fraction * n_samples)
n_inliers = n_samples - n_outliers

blobs_params = dict(random_state=0, n_samples=n_inliers, n_features=2)

X = make_blobs(centers=[[0, 0], [0, 0]], 
               cluster_std=0.5,
               **blobs_params)[0]

rng = np.random.RandomState(42)

X = np.concatenate([X, rng.uniform(low=-6, high=6, size=(n_outliers, 2))], axis=0)
```

在上面的函数中，我们创建了一个包含 500 个样本的数据集，其中 5%的样本（25 个样本）是异常值，因此从具有较大幅度的均匀分布中采样，这些幅度比内点集中的大多数样本的幅度要大。

这段代码实际上是我用来为我的隔离森林教程生成数据集的相同代码。我故意选择创建相同的数据集，以便我们可以在文章末尾对两种算法进行并排比较。

### 生成异常预测

要使用 LOF 算法预测数据集中的异常值，我们需要向 LOF 模块提供两个参数：

+   **n_neighbors** – 运行算法时考虑的邻居数量。

+   **污染率** – 数据集中异常值的百分比。我们可以将此字段设置为“auto”以让算法决定，或指定一个小于或等于 0.5 的正值。由于在现实生活中，异常值的百分比可能未知，我已经将此值设置为“auto”。

```py
lof = LocalOutlierFactor(n_neighbors=20, contamination='auto')
pred = lof.fit_predict(X)
pred_scores = -1*lof.negative_outlier_factor_
```

### 可视化异常

我们可以通过创建一个带有类别标签颜色（异常值与内点）的散点图来可视化异常预测。

```py
plt.scatter(X[:, 0], X[:, 1], c=pred, cmap='RdBu')
```

上面的代码生成了下面的图表，其中红色点代表算法的异常预测。

![由 LOF 算法生成的异常预测。图片由作者提供。](img/2aa58a7c4c130e99445a3f84ee9549d4.png)

由 LOF 算法生成的异常预测。图片由作者提供。

我们可以看到，中心簇边缘的一些点被分类为异常值。我们可能可以通过调整考虑的邻居数量来修复这个问题。簇边缘密度的减少可能是导致这种潜在误分类的另一个因素。

### 可视化异常分数

通过以下代码在 Matplotlib 中可视化异常分数，我们可以更好地了解算法的行为，该代码生成一个带有局部异常因子值颜色编码的散点图。

```py
plt.scatter(X[:, 0], X[:, 1], c=pred_scores, cmap='coolwarm')
plt.colorbar(label='Anomaly Score')
plt.show()
```

上面的代码生成了以下图表。

![LOF 算法生成的异常分数。图片由作者提供。](img/57139a6c9260e6535052a574bd6c2cdc.png)

LOF 算法生成的异常分数。图片由作者提供。

这些分数在概念上是合理的，因为距离中心簇更远的点具有更高的异常分数。然而，中心簇边缘略微浅蓝色的点可能是我们出现了一些误分类的地方。

### 与 Isolation Forest 算法的比较。

现在我们已经使用 LOF 算法生成了异常预测，让我们将它们与 Isolation Forest 算法进行比较。我们可以从比较类别预测（异常与非异常）开始。

![LOFe 算法和 Isolation Forest 算法的比较。](img/81d081914ad201167aef4db3f6542a88.png)

LOFe 算法和 Isolation Forest 算法的比较。

根据上述比较，我们可以看出，Isolation Forest 算法可能在两个中心簇的边缘具有更少的误报，表现略好。LOF 在这个区域有稍微更多的误报部分原因可能是因为它是一个基于密度的算法，它通过密度变化（局部可达距离）来检测异常值。然而，另一个可能因素可能是我们使用了 20 个邻居，可能通过调整这个参数可以得到稍微更好的结果。

我们还可以比较两个算法的异常分数，如下面的图所示。

![LOF 和 Isolation Forest 算法之间的异常分数比较。图片由作者提供。](img/ca6527a658aab0852630bba384b462be.png)

LOF 和 Isolation Forest 算法之间的异常分数比较。图片由作者提供。

从上面的图表中，你可能会首先注意到 LOF 算法的异常分数范围比 Isolation Forest 算法的范围大得多。有一些局部异常因子大于 10 的点，而 Isolation Forest 的异常分数都在 0 到 1 之间。因此，Isolation Forest 的异常分数可以类似于概率来查看。然而，在某些用例中，局部异常因子值的几乎无限的取值范围可能有助于我们量化一个点异常的程度。

## 摘要

LOF 算法是一个有趣的异常检测算法，它借鉴了 K 近邻算法的概念。与 Isolation Forest 算法不同，这个算法采用基于密度的方法来检测异常值。

## 来源

1.  M. M. Breunig, H. P. Kriegal, R. T. Ng, 和 J. Sander [LOF: 基于密度的局部异常值识别](https://dl.acm.org/doi/10.1145/335191.335388), (2000), ACM SIGMOD 记录，第 29 卷，第 2 期。

1.  F. Pedregosa 等人 [Scikit-learn: Python 中的机器学习](http://jmlr.csail.mit.edu/papers/v12/pedregosa11a.html), (2011), 机器学习研究杂志。

## 数据科学辅导

你是否对成为人工智能或数据科学从业者感兴趣，但感到困惑或不确定从何开始？请随时与我预约[免费辅导咨询](https://calendly.com/amolmavuduru/30min)，我将看看我能如何帮助你。
