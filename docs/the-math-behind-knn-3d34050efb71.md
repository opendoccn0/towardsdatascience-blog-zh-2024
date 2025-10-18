# K-最近邻算法背后的数学原理

> 原文：[`towardsdatascience.com/the-math-behind-knn-3d34050efb71`](https://towardsdatascience.com/the-math-behind-knn-3d34050efb71)

![由 DALL-E 生成的图像](img/188387f3c5713f4a9bfbe04c1372c034.png)

由 DALL-E 生成的图像

K-最近邻算法是现有机器学习算法中最受欢迎的之一。它的简单性、多功能性和适应性使其成为常见的选择。但是，为什么它如此受欢迎？为什么它表现得如此出色？本文剥开 KNN 的层层面纱，揭示它是如何工作的以及为什么它是许多数据科学家偏爱的工具。我们将探讨其应用，以及其数学原理，我们将从头开始构建它，并讨论在一个由最新技术驱动的领域中，KNN 如何保持相关性和广泛的使用。

* * *

**索引**

· **1: 理解基础知识** ∘ 1.1: 什么是 K-最近邻算法? ∘ 1.2: KNN 是如何工作的?

**· 2: 实现 KNN** ∘ 2.1: KNN 背后的数学 ∘ 2.2: 选择合适的 K 值 ∘ 2.3: 如何选择合适的距离度量

**· 3: KNN 的实际应用** ∘ 3.1 在 Python 中从头实现 KNN ∘ 3.2 使用 Scikit-Learn 实现 KNN **· 4: 优点和挑战** ∘ 4.1 使用 KNN 的好处 ∘ 4.2 克服 KNN 的局限性

**· 5: 超越基本的 KNN** ∘ 5.1 KNN 的变体

**· 6: 结论**

· 参考文献

* * *

## 1: 理解基础知识

### 1.1: 什么是 K-最近邻算法?

![由 DALL-E 生成的图像](img/fd2fcf262a8695221a1e24896003a7cc.png)

由 DALL-E 生成的图像

K-最近邻算法基于一个简单的假设：**相似的对象往往彼此靠近**。这就像你在一个巨大的图书馆里寻找关于，比如说，烘焙的书籍。如果你没有指南，你可能会随机拿起书籍，直到你找到一本烹饪书，然后开始拿起附近的书籍，因为你希望它们也是关于烘焙的，因为烹饪书通常放在同一个地方。

### 1.2: KNN 是如何工作的?

KNN 就像是机器学习算法中的记忆大师。与其他许多算法不同，KNN 会记住训练数据中的每一个细节。因此，当你向它抛出一个新的数据点时，它会挖掘它所记住的一切，以找到与这个新数据点最相似的数据点。这些相似的数据点就是它的“最近邻”。

为了确定哪些邻居是最接近的，算法通过使用欧几里得距离或曼哈顿距离等方法来测量新数据与已知所有数据之间的距离。选择哪种方法非常重要，因为它可以改变 KNN 的表现。例如，欧几里得距离非常适合连续数据，而曼哈顿距离则是处理分类数据的常用方法。

在测量距离后，KNN 会选择最近的‘k’个点。这里的‘k’很重要，因为它是一个你选择的设置，它可以决定算法的准确性。如果‘k’太小，算法可能会过于关注数据中的噪声，这并不好。但如果‘k’太大，它可能会考虑距离太远的点，这同样没有帮助。

对于分类任务，K-最近邻算法会查看这些‘k’个邻居中最常见的类别，并跟随那个类别。这就像根据大多数朋友想去的地方来决定在哪里吃饭一样。对于回归任务，即预测一个数字，它计算邻居值的平均值或有时是中位数，并将其用作预测。

KNN 的独特之处在于它是一个“懒惰”算法，这意味着它不会尝试从训练数据中学习一个一般模式。它只是存储数据并直接使用它来做出预测。它完全关于根据你如何定义“接近”来找到最近的邻居，这取决于你使用的距离方法和你设置的‘k’值。

## 2：实现 KNN

### **2.1：KNN 背后的数学**

![作者提供的图片](img/3c72a5c2ffc16ebd78fdfad98bdf7d7d.png)

图片由作者提供

**步骤 1：计算距离**首先，我们计算当前数据点与训练集中所有数据点之间的距离。目的是找到与查询实例最近的训练集中的‘k’个实例。在这里，我们有广泛的距离函数可供选择。但现在让我们坚持使用目前最流行的三个：欧几里得距离、曼哈顿距离和闵可夫斯基距离。

**欧几里得距离**

![欧几里得距离（由作者生成）](img/762ed282ebff707149efdd0343243b3c.png)

欧几里得距离（由作者生成）

通常用于连续数据，它是欧几里得空间中两点之间的直线距离。

![欧几里得距离（图片由作者提供）](img/5058a3ede90b60ff35b4cd8f68de10a5.png)

欧几里得距离（图片由作者提供）

在这个方程中：

+   *xi* 和 *y*i* 分别是点 x 和 y 在第 *i* 维的坐标。

+   项 (x*i*−y*i*)² 计算 x 和 y 在每个维度上的坐标的平方差。

+   求和 ∑ 将这些平方差在所有维度上相加。

+   平方根应用于平方差的和，得到最终的距离。

在图像中，这将是

![图片](img/28d624d030d12849875cb02639cfcdc9.png)

**曼哈顿距离**

![曼哈顿距离（图片由作者提供）](img/bae8e972f6b69070c422c24cae6e4cac.png)

曼哈顿距离（图片由作者提供）

也称为城市街区距离，它是它们笛卡尔坐标的绝对差之和。与欧几里得距离测量的直线距离不同，曼哈顿距离计算沿垂直轴行进的距离。它适用于分类数据。

![曼哈顿距离（图片由作者提供）](img/fe8a92eb6e1000e79f4afb16f4166ddf.png)

曼哈顿距离（图片由作者提供）

+   项 ∣x*i*∣−y*i*∣ 计算了 x 和 y 在每个维度上的坐标之间的绝对差异。

+   求和 ∑ 聚合了所有维度上的这些绝对差异。

按照上面的例子，这将：

![图片](img/188769d45a0ad8d775869f0471331991.png)

**Minkowski 距离** 它是欧几里得距离和曼哈顿距离的推广。它引入了一个参数 *p*，允许计算不同的距离度量。当 *p*=2 和 *p*=1 时，Minkowski 距离包括欧几里得距离和曼哈顿距离作为特殊情况。

![Minkowski 距离（图片由作者提供）](img/04e462f551c148dd1e47d9c6c2e5d7fd.png)

Minkowski 距离（图片由作者提供）

在这里：

+   ∣x*i*∣−y*i*∣ 计算了 x 和 y 在 *i*-th 维度上的坐标之间的绝对差异。

+   *p* 是一个正整数，它决定了 Minkowski 距离的阶数。当 *p* 发生变化时，距离测量的性质也会发生变化。

+   求和 ∑ 聚合了这些绝对差异，并将它们提升到 *p* 次幂，跨越所有维度。

+   最后，求和的 *p*-th 次根给出 Minkowski 距离。

**步骤 2：识别最近邻**在计算距离后，算法对它们进行排序并选择‘k’个最小的距离。这一步确定了与当前数据点最近的‘k’个邻居。

**步骤 3：聚合最近邻**对于 **分类**，KNN 聚合‘k’个最近邻的类别标签来预测当前数据点的类别。在‘k’个最近邻中最常见的类别标签被选为预测结果。

![聚合最近邻 - 分类（图片由作者提供）](img/d396e49989034f5181f406dab454a7ff.png)

聚合最近邻 – 分类（图片由作者提供）

其中 *Cq* 是当前数据点的预测类别，而 *Cni* 是‘k’个最近邻的类别。

对于 **回归**，KNN 计算‘k’个最近邻的目标值的平均值（有时是中位数）来预测当前数据点的值。

![聚合最近邻 - 回归（图片由作者提供）](img/b31ed5e27d4c82daf14bae53a84ce4a8.png)

聚合最近邻 – 回归（图片由作者提供）

其中 *Vq* 是查询实例的预测值，而 *Vni* 是‘k’个最近邻的目标值。

**步骤 4：预测结果**基于步骤 3 的聚合，KNN 预测查询实例的类别（对于分类任务）或值（对于回归任务）。这种预测不需要显式模型，因为 KNN 使用数据集本身和计算出的距离来进行预测。

### 2.2：选择合适的 K 值

在 K-Nearest Neighbors (KNN)算法中选择正确的邻居数量，或“k”，非常重要，这甚至可以被视为算法的一个限制，因为一个错误的选择很可能会导致性能不佳。完美的“k”有助于模型捕捉数据中的真实模式，而错误的“k”可能会导致偏离目标的猜测。幸运的是，有一些技术我们可以使用来更好地理解应该使用什么“k”。

**Cross Validation**

![Image by sci-kit learn documentation](img/5a8f33123622115735921f25befcf508.png)

Image by [sci-kit learn documentation](https://scikit-learn.org/stable/modules/cross_validation.html)

将这视为试运行。你将数据分成“k”组，每次运行时，你使用一组作为测试，其余的用于训练模型。使用交叉验证可以避免过拟合，并且它更有可能代表现实。然后，我们测试不同的 k 值，并选择报告最佳准确率的 k。

**Error Rate Analysis**

![Error Rate Analysis (Image by author)](img/89a1ce241a4a5196650a37807e6b7eff.png)

Error Rate Analysis (Image by author)

这涉及到绘制“模型错误程度”与不同“k”值之间的图表。你正在寻找的是事物开始平稳下来的“k”，这表明你在获得最大效益的同时，模型的表现并没有下降。在上面的图片中，11 将是最佳的选择，因为它给出了最低的错误率。

**了解你的领域** 这听起来可能很显然，但了解你正在研究的内容可以为你提供最佳的“k”线索。如果你知道你的数据是如何分组或分布的，你可以选择一个适合你试图模拟的现实世界场景的“k”。

### 2.3: 如何选择正确的距离度量

选择正确的距离度量也是优化 KNN 以适应特定数据集和问题领域的关键步骤。用类比来说，这就像选择合适的眼镜来清晰地看到数据：匹配得越好，你将看到你的“k”最近邻就越清晰，你的预测也将越好。为了了解使用什么距离最好，你应该问自己以下问题：

![Image by Author](img/eb086eff2bb63b447d6a2e121820d9ba.png)

Image by Author

**1. 你的数据是什么样的？连续型与分类型**：如果你的数据都是关于数字和测量（连续数据），欧几里得距离是你的首选，因为它测量点之间的直线距离。对于更多关于分类的数据（如水果类型，其中“苹果”和“橙子”不在同一尺度上），汉明距离，它检查特征是否匹配，更为合适。

**特征尺度**：注意你的数据集中是否存在不同的尺度。如果你不对此进行调整，你的距离可能会受到影响，使得某些特征比其他特征更响亮。标准化你的数据或切换到曼哈顿距离，它不会像不同尺度那样受到影响。

**2. 你的数据有多大？**当你的数据集非常宽（有很多特征）时，传统的接近度概念会变得奇怪，一切似乎都离得很远。在这里，减少维度或选择适合大场景的度量，如文本的余弦相似度，可以保持事物的比例。

**3. 你的数据是如何分布的？**你的数据分布方式很重要。如果你的数据集中异常值是一个大问题，那么曼哈顿距离可能是你的盟友，因为它不像欧几里得距离那样容易受到极端值的影响。

**4. 需要速度吗？**一些距离度量在计算上比其他度量更复杂。例如，在特定实现中，曼哈顿距离可能比欧几里得距离在计算上更高效，因为它缺少平方根运算。

最后，不要一开始就选择第一个遇到的度量。尝试不同的度量，并通过交叉验证看看哪一个能让你的模型最开心。

## 3: KNN 实践

### 3.1 在 Python 中从头实现 KNN

现在我们来看看我们用数学术语描述的内容在 Python 代码中是什么样的。让我们首先定义整个类，然后将其分解成更小的部分：

```py
import numpy as np
from collections import Counter

class KNN:
    def __init__(self, k=3, distance_metric='euclidean'):
        self.k = k
        self.distance_metric = distance_metric

    def _euclidean_distance(self, x1, x2):
        """
        Compute the Euclidean distance between two vectors

        Parameters
        ----------
        x1 : array-like
            A vector in the feature space
        x2 : array-like
            A vector in the feature space

        Returns
        -------
        float
            The Euclidean distance between x1 and x2
        """
        return np.sqrt(np.sum((x1 - x2)**2))

    def _manhattan_distance(self, x1, x2):
        """
        Compute the Manhattan distance between two vectors

        Parameters
        ----------
        x1 : array-like
            A vector in the feature space
        x2 : array-like
            A vector in the feature space

        Returns
        -------
        float
            The Manhattan distance between x1 and x2
        """
        return np.sum(np.abs(x1 - x2))

    def _minkowski_distance(self, x1, x2):
        """
        Compute the Minkowski distance between two vectors

        Parameters
        ----------
        x1 : array-like
            A vector in the feature space
        x2 : array-like
            A vector in the feature space

        Returns
        -------
        float
            The Minkowski distance between x1 and x2
        """
        return np.sum(np.abs(x1 - x2)**self.k) ** (1/self.k)

    def fit(self, X, y):
        """
        Fit the model using X as training data and y as target values

        Parameters
        ----------
        X : array-like
            Training data
        y : array-like
            Target values
        """
        self.X_train = X
        self.y_train = y

    def predict(self, X):
        """
        Predict the class labels for the provided data

        Parameters
        ----------
        X : array-like
            Data to be used for prediction

        Returns
        -------
        array-like
            Predicted class labels
        """
        predicted_labels = [self._predict(x) for x in X]
        return np.array(predicted_labels)

    def _predict(self, x):
        """
        Predict the class label for a single sample

        Parameters
        ----------
        x : array-like
            A single sample

        Returns
        -------
        int
            The predicted class label
        """
        # Compute distances between x and all examples in the training set
        if self.distance_metric == 'euclidean':
            distances = [self._euclidean_distance(x, x_train) for x_train in self.X_train]
        elif self.distance_metric == 'manhattan':
            distances = [self._manhattan_distance(x, x_train) for x_train in self.X_train]
        elif self.distance_metric == 'minkowski':
            distances = [self._minkowski_distance(x, x_train) for x_train in self.X_train]
        else:
            raise ValueError("Invalid distance metric. Choose from 'euclidean', 'manhattan', 'minkowski'.")

        # Sort by distance and return indices of the first k neighbors
        k_indices = np.argsort(distances)[:self.k]
        # Extract the labels of the k nearest neighbor training samples
        k_nearest_labels = [self.y_train[i] for i in k_indices]
        # return the most common class label
        most_common = Counter(k_nearest_labels).most_common(1)
        return most_common[0][0]
```

**初始化**

```py
def __init__(self, k=3, distance_metric='euclidean'):
        self.k = k
        self.distance_metric = distance_metric
```

KNN 类首先初始化两个变量：k 和距离度量。这里的 k 是我们想要用于模型的 k 个邻居的数量，距离度量是一个文本字段，用于指定我们想要使用什么度量来计算距离。在这个例子中，我们展示了三种选项——欧几里得距离、曼哈顿距离和闵可夫斯基距离——但请随意尝试更多距离。

**距离方法**

```py
def _euclidean_distance(self, x1, x2):
        return np.sqrt(np.sum((x1 - x2)**2))

def _manhattan_distance(self, x1, x2):
        return np.sum(np.abs(x1 - x2))

def _minkowski_distance(self, x1, x2):
        return np.sum(np.abs(x1 - x2)**self.k) ** (1/self.k)
```

接下来，我们定义三个方法来计算指定的距离。它们只是我们之前定义的数学公式的 Python 表达式。没有什么花哨的，相当直接。

**fit 方法**

```py
def fit(self, X, y):
        self.X_train = X
        self.y_train = y
```

fit 方法将 X 和 y 存储为类变量，这些变量将在 predict 方法中稍后调用。

**_predict 方法**

```py
def _predict(self, x):
        # Compute distances between x and all examples in the training set
        if self.distance_metric == 'euclidean':
            distances = [self._euclidean_distance(x, x_train) for x_train in self.X_train]
        elif self.distance_metric == 'manhattan':
            distances = [self._manhattan_distance(x, x_train) for x_train in self.X_train]
        elif self.distance_metric == 'minkowski':
            distances = [self._minkowski_distance(x, x_train) for x_train in self.X_train]
        else:
            raise ValueError("Invalid distance metric. Choose from 'euclidean', 'manhattan', 'minkowski'.")

        # Sort by distance and return indices of the first k neighbors
        k_indices = np.argsort(distances)[:self.k]
        # Extract the labels of the k nearest neighbor training samples
        k_nearest_labels = [self.y_train[i] for i in k_indices]
        # return the most common class label
        most_common = Counter(k_nearest_labels).most_common(1)
        return most_common[0][0]
```

这是类中的核心方法。它首先访问我们在类开始时初始化的距离度量变量，然后计算我们要预测的数据点与训练集中所有数据点之间的距离。

计算距离后，我们按升序排序，并返回前 k 个索引，其中 k 是我们在类开始时初始化的邻居数量。

最后，我们检索与索引关联的训练数据集中的目标值，并返回最常出现的值。请注意，在回归的情况下，这一步会有所不同，我们会计算平均值或中位数。

**predict 方法**

```py
def predict(self, X):
        predicted_labels = [self._predict(x) for x in X]
        return np.array(predicted_labels)
```

最后，我们定义了预测方法，它是之前 _predict 方法的包装器。这个方法的作用是在 X 中的所有观察值上调用 _predict 方法，这些观察值是我们想要预测的。最后，它将所有预测结果存储在一个 numpy 数组中。

那么，这就是全部了！非常酷，对吧？非常简单的算法，但仍然非常强大。要查看完整代码和实际实现，请查看这个 Jupyter Notebook：

> [**models-from-scratch-python/K-Nearest Neighbors Classifier/demo.ipynb at main ·…**](https://github.com/cristianleoo/models-from-scratch-python/blob/main/K-Nearest%20Neighbors%20Classifier/demo.ipynb)

### 3.2 使用 Scikit-Learn 实现 KNN

正如我通常在文章中说的那样，上面的代码可能不是你希望在生产中使用的，因为我只是为了教育目的而创建的。相反，我们可以利用伟大的 sci-kit learn 库，它提供了一个更好、更高效的算法版本，我们只需要几行代码。

```py
from sklearn import datasets
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score

# Load iris dataset
iris = datasets.load_iris()
X = iris.data
y = iris.target

# Split the data into training and test sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Standardize the features
sc = StandardScaler()
X_train_std = sc.fit_transform(X_train)
X_test_std = sc.transform(X_test)

# Create KNN classifier
knn = KNeighborsClassifier(n_neighbors=3)

# Fit the classifier to the data
knn.fit(X_train_std, y_train)

# Predict the labels of the test set
y_pred = knn.predict(X_test_std)

# Print the accuracy of the classifier
print(f'Accuracy: {accuracy_score(y_test, y_pred):.2%}')
# Accuracy 100.00%
```

在这个例子中，我们使用 Iris 数据集，并定义一个具有 3 个邻居的 KNN，距离方法为 Minkowski，p=2，这是 sci-kit learn 中 KNN 的默认距离方法。正如我们所看到的，代码的工作方式与我们从头开始构建的类似。现在你可以自由地使用这段代码，并对其进行实验。

## 4: 优点和挑战

### 4.1 使用 KNN 的好处

K-近邻（KNN）算法，尽管其简单，但提供了几个令人信服的优点，使其成为机器学习中分类和回归任务的宝贵工具。其直观的方法，基于相似实例倾向于彼此靠近的原则，使其在广泛的领域中表现出色。在这里，我们探讨使用 KNN 的关键好处：

**简单直观**KNN 因其简单性而赢得了高分。这是一种不需要你是机器学习大师就能有效使用的算法。基于如何接近邻居来寻找最近邻居的整个概念是任何人都能理解的东西。这使得该算法成为初学者的友好起点。

**对数据无假设**与许多对数据分布做出假设的机器学习算法不同，KNN 是非参数的。这意味着它不对数据的形状做出任何先前的假设，使其在数据分布未知或变量之间的关系复杂的情况下有效。

**适应性**调整邻居数量（“k”）或距离度量的选择可以显著改变算法的行为，允许针对特定数据集或问题特征进行微调。这种适应性还扩展到其处理数据变化的能力，因为 KNN 在预测过程中自然地结合新信息，而无需重新训练。

**对噪声数据的鲁棒性**在理想的世界里，数据将是干净整洁的。在现实世界中，情况并非如此。KNN 在处理杂乱无章、噪声数据方面相当不错。因为它查看几个邻居来做出决定，所以一些异常值不会使其偏离轨道。使用智能投票或平均系统可以帮助确保可靠的数据有更多的发言权。

### 4.2 克服 KNN 的局限性

虽然 K-Nearest Neighbors 是以其直接的方法和适应性而闻名，但它并非没有缺陷。让我们逐一探讨你可能遇到的某些主要挑战，并讨论如何直接应对它们。

**计算复杂性**KNN 最大的抱怨是它在计算上的需求，尤其是在大型数据集中。这就像试图记住你遇到的每一个人一样——人越多，就越难。

为了克服这一点，尝试使用如 KD-Trees 或 Ball Trees 这样的高效数据结构来减少最近邻的搜索时间。此外，考虑应用降维技术，如主成分分析（PCA），以减少多余的特征，使距离计算更快，减少头痛。

对于 PCA 的全面指南，可以考虑查看这篇文章：

> [**主成分分析（PCA）：Python 从零开始**](https://medium.com/@cristianleo120/principal-component-analysis-pca-from-scratch-in-python-65998c681bc0)

**对无关特征的敏感性**KNN 将每个特征视为同等重要，这并不总是如此。

在这里，你可以遵循的两个方法是特征选择和缩放。使用特征选择来突出重要的特征，并缩放你的特征，使它们都有平等的机会影响结果。

**处理分类数据** KNN 假设距离计算使用数值数据，这使得直接应用于分类数据具有挑战性。

由于这个原因，在应用 KNN 之前，使用诸如单热编码等技术对分类数据进行编码是很重要的。此外，使用专门为分类数据设计的距离度量，如汉明距离。

**数据不平衡**在一个类别远超其他类别的数据集中，KNN 可能会稍微偏向于更常见的类别。

在这种情况下，我们可以欺骗 KNN，并使用其变体之一：加权 KNN，其中最近邻的投票根据其距离加权，给予更近的邻居更多的影响力。另一种方法是对数据集应用采样技术以平衡数据，例如对少数类别进行过采样或对多数类别进行欠采样。

## 5: 超越基本 KNN

### 5.1 KNN 的变体

K-Nearest Neighbors 算法，虽然在其标准形式下功能强大，但已经激发了几个变体，旨在解决其局限性并适应特定的挑战。这些变化扩展了 KNN 的应用性和效率，使其在更广泛的数据库和问题设置中更加灵活。在这里，我们探讨了 KNN 算法的一些显著变体。

**加权 KNN**这种 KNN 的变体并不平等地对待所有邻居。相反，它给予靠近你观察点的邻居更多的发言权。想象一下，在做决定时，你更重视你的密友而不是熟人。这可以使你的预测更准确，尤其是在某些邻居比其他邻居更重要的情况下。

**基于半径的 KNN** 与计算邻居不同，这个版本在你的点周围画一个固定大小的圆（或球体），并考虑任何在该空间内的人。这有点像根据他们居住的远近决定谁可以参加你的派对。这对于你的数据点在空间上分布不均匀的区域来说非常方便。

**KD 树和球树** 这些是组织你的数据的高级方法，这样你就可以找到最近邻，而无需检查每个点。想象一下组织你的书架，这样你就可以立即抓取特定类型的书籍，而无需翻阅每一本书。这对于处理大数据集来说是一个变革，因为用传统方法找到邻居会花费太多时间。

**局部敏感哈希（LSH）用于 KNN** LSH 就像是一个通过将相似项分组到桶中找到邻居的捷径。这有点像根据人们的兴趣将他们分组，以便你可以快速找到可以聊天的人。这种方法可以大大加快速度，尤其是在处理大量数据集时，但它也有一些权衡，因为你可能不会得到非常精确的结果。

**具有特征学习的 KNN** 一些 KNN 变体专注于更智能地确定数据的重要特征（或特征）。使用自动编码器或深度度量学习等工具，KNN 可以更好地看到哪些数据点真正地彼此靠近。这就像学习如何读懂字里行间的含义，以了解是什么将人们聚集在一起。

**不平衡数据中的 KNN** 当你的数据不平衡，一个事物的例子远远多于另一个事物时，这些 KNN 版本会调整他们计数投票或选择邻居的方式，以确保弱势群体得到公平的机会。这就像确保小镇上的每个人都能被听到，而不仅仅是那些声音最大的人。

## 6: 结论

KNN 的魔力在于它如何使用“邻近性”的概念来做出预测，这是一个古老的概念，但非常有效地用于从排序照片到预测股票趋势的各个方面。它的灵活性在医疗保健、金融和网络安全等不同领域得到了充分展示，在这些领域，它不仅仅是标记数据点，而是解决重要问题的复杂问题。

我们还看到了可以针对特定挑战定制的不同 KNN 版本，无论是处理大量数据还是确保在不平衡数据集中较小的声音不被淹没。这种适应性使得 KNN 成为机器学习工具箱中非常有价值的一个工具。

当然，KNN 并不完美。它可能是一个资源消耗者，需要一些调整才能使“k”和距离度量恰到好处，而且它并不总是与无关特征或不同规模的数据相处融洽。但好消息是，我们有策略来解决这些问题，从智能数据准备到使用巧妙的数据结构，为充分利用 KNN 的优势铺平道路。

## 参考文献

1.  Altman, N. S. (1992). 核和最近邻非参数回归的介绍。*《美国统计学家》*，46(3)，175–185。[`doi.org/10.1080/00031305.1992.10475879`](https://doi.org/10.1080/00031305.1992.10475879)

1.  Cover, T., & Hart, P. (1967). 最近邻模式分类。*《IEEE 信息理论杂志》*，13(1)，21–27。[`doi.org/10.1109/TIT.1967.1053964`](https://doi.org/10.1109/TIT.1967.1053964)

1.  Fix, E., & Hodges, J. L. (1951). 区分分析，非参数区分：一致性性质。*美国空军航空医学学校*，德克萨斯州兰道夫空军基地。报告编号 4。

1.  Guo, G., Wang, H., Bell, D., Bi, Y., & Greer, K. (2003). 基于 KNN 模型的分类方法。*“OTM 联合国际会议”《迈向有意义互联网系统》*，986–996。[`doi.org/10.1007/978-3-540-39964-3_62`](https://doi.org/10.1007/978-3-540-39964-3_62)

* * *

你已经看到最后了。恭喜！希望你喜欢这篇文章，如果喜欢的话，请考虑点赞并关注我，因为我将定期发布类似的文章。我的目标是从头开始重建所有最流行的算法，并使机器学习对每个人来说都触手可及。
