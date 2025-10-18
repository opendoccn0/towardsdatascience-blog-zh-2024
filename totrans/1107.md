# K-Means 聚类算法背后的数学原理

> 原文：[`towardsdatascience.com/the-math-and-code-behind-k-means-clustering-795582423666`](https://towardsdatascience.com/the-math-and-code-behind-k-means-clustering-795582423666)

![由 DALL-E 生成的图像](img/7a15ce1ee914788a5034a92c18a9b424.png)

由 DALL-E 生成的图像

K-Means 聚类算法在机器学习中是一种基础算法，因其简单直接地组织复杂数据而备受青睐。在本文中，我们将探讨算法的核心。我们将深入探讨其应用，剖析其背后的数学原理，从头开始构建它，并讨论其在快速发展的数据科学领域中的相关性。

* * *

**索引** **· 1: 理解基础知识** ∘ 1.1: 什么是 K-Means 聚类？ ∘ 1.2: K-Means 如何工作？

**· 2: 实现 K-Means** ∘ 2.1: K-Means 背后的数学 ∘ 2.2: 选择最佳聚类数量

**· 3: K-Means 的实践应用** ∘ 3.1 Python 中从头实现 K-Means ∘ 3.2 使用 Scikit-Learn 实现 K-Means

**· 4: 优点和挑战** ∘ 4.1 使用 K-Means 的好处 ∘ 4.2 克服 K-Means 的局限性

**· 5: 超越基本 K-Means** ∘ 5.1 K-Means 的变体

**· 6: 结论**

**· 参考文献**

## 1: 理解基础知识

### 1.1: 什么是 K-Means 聚类？

![由 DALL-E 生成的图像](img/2dc8f125abcf52d1f737ba0b247bcd41.png)

由 DALL-E 生成的图像

想象你在一个农民市场上，需要整理一堆水果和蔬菜。你希望将它们组织起来，让所有的苹果、橙子和胡萝卜都能和同类在一起。这个任务与数据科学中 K-Means 聚类所做的工作非常相似。

那么，什么是 K-Means 聚类？这是一种用于自然分组数据的技巧。将其想象为一种将未标记数据分类到不同组或聚类的途径。每个聚类是一组数据点，它们彼此之间比其他组中的数据点更相似。K-Means 中的 "K" 代表你认为应该有的组数。

### 1.2: K-Means 如何工作？

现在，请记住农民市场的例子，让我们更深入地探讨 K-Means 的机制。

将 K-Means 想象成在我们市场上设置初始水果摊位（质心）。它随机选择几个地点（数据点）来放置这些摊位。你决定设置的摊位数量就是 K-Means 中的 "K"，这个数字取决于你认为有多少种不同的农产品（组）。

现在，K-Means 会针对每个水果和蔬菜（数据点）进行分析，确定它属于哪个摊位（质心），这是基于它与摊位的接近程度。就像每个苹果、橙子或胡萝卜选择最接近的摊位来挂出来，围绕它们形成小群体。

在所有产品都找到了摊位之后，K-Means 会检查摊位是否处于最佳位置。它是通过根据围绕每个摊位组的产品平均位置为每个摊位找到一个新位置来做到这一点的。这就像将摊位移动到每个产品组的正中间，以确保它们真正处于行动的中心。

这个对产品进行分类和调整摊位的过程会一直进行下去。如果水果和蔬菜发现一个更近的摊位，它们可能会移动到另一个摊位，摊位可能会移动位置以更好地代表它们的组。这个周期会一直持续到摊位和它们的产品组变化不大为止。这时，K-Means 就知道市场已经完美组织，每一件产品都是其所属种类。

![由 DALL-E 生成的图像](img/186c889ad736a2ec03f2a0ca7c885cb6.png)

由 DALL-E 生成的图像

你最终会得到一些组织得很好的摊位（集群），周围围绕着水果和蔬菜。每个摊位代表一种产品类型，展示了你的市场（数据）如何根据相似性被划分为不同的部分（类别）。

## 2: 实施 K-Means

![K-Means 步骤图 - 图片由作者提供](img/2b69c64025b0b676955382edcd81ffe7.png)

K-Means 步骤图 - 图片由作者提供

### 2.1: K-Means 背后的数学

让我们暂时戴上数学帽，窥视 K-Means 算法的引擎室，看看是什么让它运转。K-Means 完全是关于找到最佳位置：

> 中心点的最佳放置，以最小化集群中点与它们的中心点之间的距离。

下面是如何进行数学计算的：

**步骤 1：初始化**Initially, K-Means needs to decide where to start, choosing *k* initial centroids (_μ_1​,_μ_2​,…,*μk*​) from the dataset. This can be done randomly or more strategically with methods like K-Means++, which we will cover later.

虽然这里没有使用特定的公式，但初始中心点的选择可以显著影响结果。但不用担心，因为在下一节中，我们将向您介绍选择最佳 k 的最佳技巧。

**步骤 2：将点分配到最近的中心点 NeXT，e**ach 数据点*x*被分配到最近的中心点，形成*k*个集群，其中“最近”的中心点是通过点与所有中心点之间的最小距离确定的。

在这里，点*x*和中心点*μi*之间的距离*d*通常使用欧几里得距离来计算：

![欧几里得距离公式 - 图片由作者提供](img/d33810692d6f6d1e2eb770861c969d26.png)

欧几里得距离公式 – 图片由作者提供

其中 *xj* 和 *μij* 分别是点 *x* 和质心 *μi* 的第 *j* 维。现在，虽然欧几里得距离是 K-Means 最受欢迎的选择，但你也可以探索其与其他距离的应用。然而，请记住，欧几里得距离通常是建议的最佳性能选择，而其他算法的变体对不同的距离方法更加灵活。查看我之前关于 K-Nearest Neighbors 的文章的第 **2.1** 小节，了解更多关于距离方法的信息：

> [**K-Nearest Neighbors 背后的数学**](https://towardsdatascience.com/the-math-behind-knn-3d34050efb71)

考虑到欧几里得距离，让我们看看算法是如何将点 *x* 分配到簇 *Ci* 的：

![将 x 分配到簇的条件 - 作者图片](img/fd6e8a6885906d9c1394b15917d2277f.png)

将 x 分配到簇的条件 - 作者图片

这意味着：

+   *Ci*: 这代表第 *i* 个簇，一组基于其相似性分组的数据点。

+   *x*: 这是 K-Means 算法试图分配到 *k* 个簇之一的 dataset 中的点。

+   *d*(*x*,*μi*): 这计算了点 *x* 和簇 *Ci* 的质心 *μi* 之间的距离。质心实际上是当前簇 *Ci* 中所有点的平均位置。

+   *d*(*x*,*μj*): 这计算了点 *x* 和任何其他簇 *Cj* 的质心 *μj* 之间的距离。

+   *k*: 这是算法试图将数据划分成多少个簇的总数。

条件 *d*(*x*,*μi*​) ≤ *d*(*x*,*μj*​) ∀ *j*, 1≤*j*≤*k* 指出，如果点 *x* 到簇 *Ci* 的质心 *μi* 的距离小于或等于它到所有其他簇 *Cj* 的质心 *μj* 的距离，那么点 *x* 就被分配到簇 *Ci*，对于从 1 到 *k* 的每个 *j*。

简单来说，这个公式表示：

> 看看所有的簇及其中心（质心）。现在，找出哪个质心离点 *x* 最近。无论哪个簇有这个最近的质心，那么点 *x* 就属于这个簇。

这一步确保每个点都被分配到最近的质心的簇，最小化簇内距离，使簇尽可能紧密和均匀。

**步骤 3：更新质心**在所有点都被分配到簇之后，质心的位置被重新计算，以位于其各自簇的中心。

新的质心位置 *μi*′ 是通过计算分配给簇 *Ci* 的所有点的平均值来计算的：

![质心位置更新公式 - 作者图片](img/02ab290a48c4e7f5a810d9317f0ae5be.png)

质心位置更新公式 - 作者图片

其中 ∣*Ci*∣ 是簇 *Ci* 中的点数，求和聚合了簇中所有点的位置。

**步骤 4：迭代直到收敛**分配和更新步骤（步骤 2 和 3）会重复进行，直到质心不再显著变化，这表明算法已经收敛。在这里，收敛通常通过测量迭代之间的质心位置变化来评估。如果变化低于预定的阈值，算法停止。

在 K-Means 算法的背景下，没有适用于所有情况的单一、普遍定义的收敛公式。相反，收敛是根据算法在连续迭代中的行为确定的，具体来说，是簇的质心是否停止显著变化。

然而，评估收敛的一种常见方法是通过观察簇内平方和（WCSS）或质心位置在迭代之间的变化。在这里，我们为质心位置或 WCSS 的变化设置一个阈值。如果变化从一次迭代到下一次迭代低于此阈值，则可以认为算法已经收敛。这可以表示为：

![收敛公式 - 作者图片](img/e06aa7b109732a4f8157b0ebbd17c74c.png)

收敛公式 – 作者图片

其中：

+   *μi*(t) 是迭代 *t* 时质心 *i* 的位置，

+   *μi*(t-1) 是迭代 *t-1* 时质心 *i* 的位置，

+   *ϵ* 是作为收敛阈值选择的一个很小的正数。

### 2.2：选择最优簇数

在 K-Means 聚类中决定正确的簇数 *k*，更多的是艺术而非科学。这就像金发姑娘试图找到既不太多又不太少的床，既不要让簇太多而过于复杂，也不要让簇太少而过于简化。以下是如何找到这个甜蜜点的方法：

**肘部法则**一种流行的技术是肘部法则。它涉及多次运行 K-Means，每次使用不同的簇数，然后将簇内平方和（WCSS）与簇数绘制成图。WCSS 衡量簇的紧密程度，较低的值表示点更接近其各自的质心。

计算 WCSS 的公式为：

![簇内平方和公式 - 作者图片](img/1b8cdc94834a08134b314a7c72e641e1.png)

簇内平方和公式 – 作者图片

下面是这个公式的分解：

+   *k* 代表簇的总数。

+   *Ci* 表示属于簇 *i* 的所有点的集合。

+   *x* 是簇 *Ci* 内的一个点。

+   *μi* 是簇 *i* 的质心。

+   ∥*x*−*μi*∥2 计算点 *x* 与质心 *μi* 之间的欧几里得距离的平方，这量化了点与质心的距离。

WCSS 实质上是每个簇中所有点的这些平方距离的总和，在所有 *k* 个簇中汇总。WCSS 值越低，表示点平均上更接近其簇的质心，表明簇更紧密且可能更有意义。

![K 个聚类平方距离和图 - 作者图片](img/1e989346620c7f75354491a0843a69f3.png)

K 个聚类平方距离图 – 作者图片

随着增加 *k*，WCSS 减小，因为点更接近质心。然而，有一个点，增加更多聚类并不会给你带来太多回报。这个点，下降率急剧变化的点，在图上看起来像是一个肘部。在上面的图中，肘点为 3，因为在此之后下降率显著减慢。这就是你的金发女郎 *k*：

> 肘点 ≈ 最佳 *k*

**轮廓法**另一种方法是轮廓法，它评估一个对象与其聚类相比与其他聚类的相似程度。轮廓得分范围从 -1 到 1，其中高值表示对象与其聚类匹配良好，与邻近聚类匹配较差。

计算单个数据点轮廓得分的公式是：

![轮廓得分公式 - 作者图片](img/0da11ba9472823a82417a6c921260098.png)

轮廓得分公式 – 作者图片

+   *s*(*i*) 是单个数据点 *i* 的轮廓得分。

+   *a*(*i*) 是数据点 *i* 到同一聚类中其他点的平均距离，衡量 *i* 如何适应其聚类。

+   *b*(*i*) 是 *i* 到不同聚类中点的最小平均距离，对所有聚类进行最小化。这代表 *i* 到其不是成员的最近聚类的距离，表明 *i* 与其邻近聚类的匹配程度如何。

+   得分 *s*(*i*) 范围从 -1 到 1，其中高值表明点 *i* 与其聚类匹配良好，与邻近聚类匹配较差。

然后，我们计算数据集的平均轮廓得分，这是通过平均所有点的轮廓得分来计算的。用数学术语来说：

![平均轮廓得分公式 - 作者图片](img/09ccef2c91282a1840649353615c7969.png)

平均轮廓得分公式 – 作者图片

其中 *N* 是数据集中点的总数。

![轮廓得分按 K 分类 - 作者图片](img/54702b50485b81109ff61e38c7b050d5.png)

轮廓得分按 K 分类 – 作者图片

对于每个 *k*，计算所有点的平均轮廓得分。给你最高平均轮廓得分的 *k* 被认为是最佳聚类数量。这就像找到每个人都觉得最适合自己的派对。在上面的图中，最高得分由 3 个聚类给出。

> 最大平均轮廓得分 → 最佳 *k*

**K-Means++**Means++ 是一种用于选择 K-Means 聚类算法初始值（或“种子”）的算法。标准的 K-Means 算法从随机选择的质心开始，这有时会导致收敛速度慢和聚类次优。K-Means++ 通过在执行标准 K-Means 优化迭代之前分散初始质心来解决这个问题。

它首先从数据集中随机选择第一个质心。然后，对于每个后续质心，K-Means++根据数据点到最近现有质心的距离平方成比例地选择数据点作为新的质心。这一步增加了选择彼此距离较远的质心的可能性，从而减少了聚类不良的可能性。这个过程会重复进行，直到选择所有*k*个质心。

最后，一旦使用 K-Means++方法选择了初始质心，就继续使用标准的 K-Means 算法来调整质心并将点分配到簇中。

在这篇文章中，我不会深入探讨 K-Means++的数学原理，但请期待在新的文章中介绍。同时，你可以阅读以下文章以获得更好的理解：[k-means++：谨慎种子的优势](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=f3acb0af234b911279ef4019c95d8b7e1d27f086)

## 3: K-Means 实践

### 3.1 Python 中从零开始实现 K-Means

正如我在这个“从零开始学习机器学习”系列中喜欢做的那样，现在让我们从头开始重新创建算法的简化版本。让我们首先看一下整个代码：

```py
class KMeans:
    def __init__(self, K, max_iters=100, tol=1e-4):
        """
        Constructor for KMeans class

        Parameters
        ----------
        K : int
            Number of clusters
        max_iters : int, optional
            Maximum number of iterations, by default 100
        tol : float, optional
            Tolerance to declare convergence, by default 1e-4
        """        
        self.K = K
        self.max_iters = max_iters
        self.tol = tol
        self.centroids = None
        self.labels = None
        self.inertia_ = None

    def initialize_centroids(self, X):
        """
        Initialize centroids

        Parameters
        ----------
        X : array-like
            Input data

        Returns
        -------
        array-like
            Initial centroids
        """
        # Simple random initialization, consider k-means++ for improvement
        indices = np.random.permutation(X.shape[0])
        centroids = X[indices[:self.K]]
        return centroids

    def compute_centroids(self, X, labels):
        """
        Compute centroids

        Parameters
        ----------
        X : array-like
            Input data
        labels : array-like
            Cluster labels

        Returns
        -------
        array-like
            Updated centroids
        """
        centroids = np.zeros((self.K, X.shape[1]))
        for k in range(self.K):
            if np.any(labels == k):
                centroids[k] = np.mean(X[labels == k], axis=0)
            else:
                centroids[k] = X[np.random.choice(X.shape[0])]
        return centroids

    def compute_distance(self, X, centroids):
        """
        Compute distances between data points and centroids

        Parameters
        ----------
        X : array-like
            Input data
        centroids : array-like
            Centroids

        Returns
        -------
        array-like
            Distances
        """
        distances = np.zeros((X.shape[0], self.K))
        for k in range(self.K):
            distances[:, k] = np.linalg.norm(X - centroids[k], axis=1) ** 2
        return distances

    def find_closest_cluster(self, distances):
        """
        Find the closest cluster for each data point

        Parameters
        ----------
        distances : array-like
            Distances

        Returns
        -------
        array-like
            Cluster labels
        """
        return np.argmin(distances, axis=1)

    def fit(self, X):
        """
        Fit the model

        Parameters
        ----------
        X : array-like
            Input data
        """
        self.centroids = self.initialize_centroids(X)
        for i in range(self.max_iters):
            distances = self.compute_distance(X, self.centroids)
            self.labels = self.find_closest_cluster(distances)
            new_centroids = self.compute_centroids(X, self.labels)
            # Compute inertia (sum of squared distances)
            inertia = np.sum([distances[i, label] for i, label in enumerate(self.labels)])
            # Check for convergence: if the centroids don't change much (within tolerance)
            if np.allclose(self.centroids, new_centroids, atol=self.tol) or inertia <= self.tol:
                break
            self.centroids = new_centroids
        self.inertia_ = inertia

    def predict(self, X):
        """
        Predict the closest cluster for each data point

        Parameters
        ----------
        X : array-like
            Input data

        Returns
        -------
        array-like
            Cluster labels
        """
        distances = self.compute_distance(X, self.centroids)
        return self.find_closest_cluster(distances)
```

让我们分解类的每个部分来解释其功能：

1.  **`__init__` 方法：**

```py
def __init__(self, K, max_iters=100, tol=1e-4): 
        self.K = K
        self.max_iters = max_iters
        self.tol = tol
        self.centroids = None
        self.labels = None
        self.inertia_ = None
```

此方法初始化 KMeans 类的新的实例。

在这里，参数是：

+   `K`: 要形成的簇的数量。

+   `max_iters`: 算法运行的最大迭代次数。

+   `tol`: 收敛容忍度。如果样本到其最近簇中心的距离平方和（惯性）的变化小于或等于此值，则算法将停止。

我们还初始化了一些属性为 None：

+   `self.centroids`: 存储簇的质心。

+   `self.labels`: 存储每个数据点的标签，指示它属于哪个簇。

+   `self.inertia_`: 存储拟合模型后样本到其最近簇中心的距离平方和。

**2. `initialize_centroids` 和 `compute_centroids` 方法：**

```py
def initialize_centroids(self, X):
        # Simple random initialization, consider k-means++ for improvement
        indices = np.random.permutation(X.shape[0])
        centroids = X[indices[:self.K]]
        return centroids

    def compute_centroids(self, X, labels):
        centroids = np.zeros((self.K, X.shape[1]))
        for k in range(self.K):
            if np.any(labels == k):
                centroids[k] = np.mean(X[labels == k], axis=0)
            else:
                centroids[k] = X[np.random.choice(X.shape[0])]
        return centroids
```

首先，我们通过随机排列输入数据的索引并选择前`K`个作为初始质心来从数据点中随机初始化质心。正如我们之前提到的，随机选择是可能的质心初始化方法之一，你可以继续尝试更多技术来观察这如何影响模型的性能。

然后，我们计算新的质心作为分配给每个簇的数据点的平均值。在这里，如果一个簇最终没有点，则从`X`中选择一个随机数据点作为该簇的新质心。

**3. `compute_distance` 和 `find_closest_cluster` 方法：**

```py
def compute_distance(self, X, centroids):
        distances = np.zeros((X.shape[0], self.K))
        for k in range(self.K):
            distances[:, k] = np.linalg.norm(X - centroids[k], axis=1) ** 2
        return distances

    def find_closest_cluster(self, distances):
        return np.argmin(distances, axis=1)
```

我们定义了一个方法来计算每个数据点到每个质心的欧几里得距离平方，它返回一个数组，其中每个元素包含一个数据点到所有质心的距离平方。

然后，我们根据计算的距离将每个数据点分配到最近的簇。操作的输出是一个标签数组，表示每个数据点的最近簇。

**4. `fit`和`predict`方法：**

```py
def fit(self, X):
        self.centroids = self.initialize_centroids(X)
        for i in range(self.max_iters):
            distances = self.compute_distance(X, self.centroids)
            self.labels = self.find_closest_cluster(distances)
            new_centroids = self.compute_centroids(X, self.labels)
            # Compute inertia (sum of squared distances)
            inertia = np.sum([distances[i, label] for i, label in enumerate(self.labels)])
            # Check for convergence: if the centroids don't change much (within tolerance)
            if np.allclose(self.centroids, new_centroids, atol=self.tol) or inertia <= self.tol:
                break
            self.centroids = new_centroids
        self.inertia_ = inertia

    def predict(self, X):
        distances = self.compute_distance(X, self.centroids)
        return self.find_closest_cluster(distances)
```

现在我们构建这个类的基本方法：**fit**方法，它首先初始化质心，并迭代最多`max_iters`次，其中在每次迭代中：

+   计算所有点到质心的距离。

+   将点分配到最近的簇。

+   计算新的质心。

+   计算惯性（到最近质心的平方距离之和）。

+   检查收敛性（如果质心在`tol`内变化或惯性小于或等于`tol`），如果已收敛则停止。

最后，我们使用**predict**方法预测新数据集中每个点的最近簇。

你可以在这个 Jupyter Notebook 中找到完整的代码和实际应用：

> [**models-from-scratch-python/K-Means Clustering/demo.ipynb at main ·…**](https://github.com/cristianleoo/models-from-scratch-python/blob/main/K-Means%20Clustering/demo.ipynb)

### 3.2 使用 Scikit-Learn 实现 K-Means

好的，现在你对算法的作用有了稳固的理解，你可以从头开始重新创建这个算法。是不是很酷？嗯，你很快就不会使用那段代码了，因为我们的朋友 Scikit Learn **** 已经提供了一个更高效的 K-Means 实现，这只需要几行代码。在这里，我们只能通过指定一个参数来使用 K-Means 的变体。让我们看看它的一个实现。

```py
from sklearn.cluster import KMeans
from sklearn.datasets import make_blobs

# Generate a synthetic dataset
X, y_true = make_blobs(n_samples=300, centers=3, cluster_std=0.60, random_state=0)

# Initialize and fit KMeans
kmeans = KMeans(n_clusters=3, max_iter=100, tol=1e-4)
kmeans.fit(X)

# Predict the cluster labels
labels = kmeans.predict(X)

# Print the cluster centers
print("Cluster centers:n", kmeans.cluster_centers_)
```

我们首先从 scikit-learn 导入*KMeans*，_make*blobs*是一个用于生成聚类合成数据集的函数。我们生成一个包含 300 个样本、3 个中心（簇）和每个簇标准差为 0.60 的合成数据集。_random*state*参数用于确保结果可重复。

我们使用 3 个簇（_n_clusters=3_）、最大 100 次迭代（_max_iter=100_）和容差 1e-4（*tol=1e-4*）初始化 KMeans 算法。容差是声明收敛的阈值——如果簇内平方和（惯性）的变化小于这个值，算法将停止。

我们使用*fit*方法将 KMeans 算法拟合到我们的数据上。这就是实际聚类发生的地方。我们使用*predict*方法预测数据的簇标签。这将为每个数据点分配最近的簇。

> [**sklearn.cluster.KMeans**](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)

## 4: 优点和挑战

### 4.1 使用 K-Means 的好处

到目前为止，你可能已经对为什么 K-Means 如此受欢迎有了自己的想法，但让我们确保你知道在数据科学之旅中何时考虑使用 K-Means：

**简单性和易于实现**首先，K-Means 很简单。它要求不多，只需要数据和你要达到的簇数*k*。这种简单性使其对数据科学领域的初学者来说非常容易接近。

**大规模的效率**K-Means 非常高效，尤其是在处理大型数据集时。它有一种方法可以穿过数据来找到模式，而不需要超级计算机来完成这项工作。这种效率使其成为时间资源和资源至关重要的现实应用中的实用选择。

**适用于预处理和简化**该算法也可以是一个很好的预处理步骤。通过首先对数据进行聚类，你可以简化复杂问题，降低维度，甚至可能提高你随后运行的其他算法的性能。

**发现模式和洞察力**它可以帮助揭示可能不是立即显而易见的隐藏结构，为数据的本质提供有价值的见解。这可以指导决策、战略发展和甚至导致数据中的发现。

**结果的简单解释**K-Means 的结果非常容易解释。簇被明确地定义，每个数据点都被分配到特定的组中。这种清晰性在向可能没有深厚技术背景的利益相关者解释结果时尤其有益。

### 4.2 克服 K-Means 的局限性

虽然 K-Means 聚类是一种强大的数据分析工具，但它并非没有其怪癖和挑战。以下是一些常见问题和解决策略的概述：

**对初始质心的敏感性**K-Means 的主要挑战之一是它对质心的初始位置非常敏感。随机初始化可能导致次优聚类或每次运行算法时得到不同的结果。

考虑使用 K-Means++ 技术来初始化质心。这是一种更智能地开始聚类过程的方法，通过分散初始质心来减少产生不良结果的可能性。

**簇数的固定性**预先决定簇数*k*可能很棘手。选错了，你可能会迫使你的数据进入过多的或过少的簇。

正如我们之前所说的，通过尝试使用肘部方法（Elbow Method）和轮廓分数（Silhouette Score）等方法来找到合适的*k*。这些方法可以为你的数据提供更多关于最佳簇数的洞察。

**非球形簇的困难**

> 球形簇是指数据点与簇中心的距离大致相等，在多维空间中形成球形或圆形的形状。

K-Means 假设簇是球形且大小相似，但在现实世界的数据中并不总是如此。当真实簇具有不规则形状时，这种假设可能导致聚类不够准确。

在这种情况下，考虑使用设计用于复杂簇形状的聚类算法，例如谱聚类或 DBSCAN。

**对尺度和异常值的敏感性**K-Means 的性能可能会受到数据尺度和异常值存在的影响。特征之间的大规模差异可能会扭曲聚类，而异常值可能会将质心拉离真实的簇中心。

如往常一样，确保将特征归一化，以确保它们处于相似的尺度。

## 5: 超越基本的 K-Means

### 5.1 K-Means 的变体

经典的 K-Means 算法激发了一系列变体，旨在解决其局限性并适应特定的挑战或数据类型。让我们探索一些这些适应性的例子：

**K-Means++**我们之前介绍过，K-Means++的核心理念是给 K-Means 一个更好的起点。主要思想是更策略性地选择初始质心，以提高收敛到最优解的机会。通过分散初始质心，K-Means++减少了不良聚类结果的风险，并且通常会导致更快地收敛。

[k-means++：谨慎种子的优势](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=f3acb0af234b911279ef4019c95d8b7e1d27f086)

**K-Medoids 或 PAM（围绕质心的划分）**虽然 K-Means 关注的是最小化簇内的方差，但 K-Medoids 旨在最小化标记为属于簇的点与指定为该簇中心的点之间的不相似度之和。由于质心是实际数据点，而不是簇中点的平均值（与质心不同），这种方法对噪声和异常值更稳健。

[链接到研究论文](https://link.springer.com/referenceworkentry/10.1007/978-0-387-30164-8_426#:~:text=K%2Dmedoids%20clustering%20is%20a,of%20distances%20to%20other%20points.)

**模糊 C-Means (FCM)**模糊 C-Means 引入了部分成员的概念，其中每个点可以以不同的成员度属于多个簇。当簇之间的边界不清晰时，这种方法很有用，它允许更柔和、更细致的聚类解决方案。

> [**模糊聚类**](https://reference.wolfram.com/legacy/applications/fuzzylogic/Manual/12.html)

**Bisecting K-Means**这种变体采用“分而治之”的策略，从单个簇中的所有点开始，迭代地分割簇，直到达到所需的数量。在每一步中，算法根据某个标准选择最佳的分割簇，例如将导致总平方误差和最大减少的那个标准。

[K-Means 和 Bisecting K-Means 算法在 Weblog 数据中的性能分析](https://ijeter.everscience.org/Manuscripts/Volume-4/Issue-8/Vol-4-issue-8-M-23.pdf)

## 6: 结论

尽管有其局限性，但可用的策略和变体确保了 K-Means 仍然是你数据科学工具箱中的一种多用途工具。无论你是在处理客户细分、图像分类还是任何数量的聚类任务，K-Means 都提供了一个既易于访问又强大的起点。

## 参考文献列表

1.  Jain, A. K., Murty, M. N., & Flynn, P. J. (1999). 数据聚类：综述. *ACM 计算调查（CSUR）*，31(3)，264–323.

1.  Arthur, D., & Vassilvitskii, S. (2007). k-means++：谨慎种子的优势. 在 *第十八届 ACM-SIAM 离散算法年会论文集* (第 1027–1035 页). 工业与应用数学学会.

1.  MacQueen, J. (1967, 六月). 一些用于多元观测的分类和分析方法. 在 *第五届伯克利数学统计与概率年会论文集* (第 1 卷，№14，第 281–297 页).

* * *

你已经到达了文章的结尾。恭喜！我希望你喜欢这篇文章，如果喜欢，请考虑点赞并关注我，因为我将定期发布类似的文章。我的目标是从头开始重新创建所有最流行的算法，并使机器学习对每个人来说都变得容易理解。
