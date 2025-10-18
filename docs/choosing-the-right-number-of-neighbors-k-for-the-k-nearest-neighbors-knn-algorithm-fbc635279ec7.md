# 选择 K-最近邻（KNN）算法的正确邻居数量（k）

> 原文：[`towardsdatascience.com/choosing-the-right-number-of-neighbors-k-for-the-k-nearest-neighbors-knn-algorithm-fbc635279ec7`](https://towardsdatascience.com/choosing-the-right-number-of-neighbors-k-for-the-k-nearest-neighbors-knn-algorithm-fbc635279ec7)

在机器学习中，KNN（K-最近邻）在分类和回归任务中扮演着重要的角色。

使用 KNN 时的主要挑战是选择正确的（最佳）*k* 值，这是 __ 新实例分类考虑的邻居实例数量。

在技术术语中，*k* 是 KNN 算法中的一个超参数。用户需要定义其最佳值，因为它不能从输入数据中学习这个值。

```py
from sklearn.neighbors import NearestNeighbors

KNN = NearestNeighbors(n_neighbors=???)
```

在 Scikit-learn 的 KNN 类中，*k* 通过 **_n*neighbors*** 参数指定为超参数。Scikit-learn 提供了一个默认值 5，但在大多数情况下是无用的，因为最佳 *k* 值取决于许多其他因素。

*k* 的理论最大值是数据集中的观察总数。最小值是 1。但是，我们从不使用这两个极端值。最佳值出现在最高和最低值之间。

今天，我们将讨论选择正确 *k* 值的六种有效方法。我们还将通过绘制决策边界来讨论 *k* 值对 KNN 模型性能的影响。

无论是回归任务还是分类任务，都可以使用 KNN 完成。但在这里，我们只考虑构建分类模型。

在机器学习术语中，KNN 是一个监督学习算法。它需要标记的数据。当拟合模型时，我们需要提供数据矩阵和标签（目标）向量作为 X, y。更技术地说，KNN 属于 **基于实例的学习** 类别，也称为 **懒惰学习**。

在训练阶段，基于实例的模型如 KNN 并不从数据中学习任何东西，而是只存储数据，没有任何事情发生。没有从数据中学习任何参数。这就是为什么基于实例的方法也被称为 **非参数** 方法。

在测试阶段（在预测新实例类别的案例中），算法计算新实例与所有其他现有实例之间的 *欧几里得* 距离。两个数据点（***x***, ***y***) 之间的 *欧几里得* 距离是通过以下公式计算的 [[引用](https://rukshanpramoditha.medium.com/knnimputer-for-filling-missing-data-in-data-preprocessing-5ef8ae4e365)¹]。在这里，***n*** 是空间的维度。它可以是任何正整数。

![欧几里得距离公式（图片由作者提供）](img/25937093b7a313e4bcb258e1dd2ce600.png)

**欧几里得距离公式**（图片由作者提供）

然后，算法将计算出的距离值按升序排列。然后，它根据距离值找到新实例的* k *个最近邻居。假设* k *为 5。算法考虑新实例最近的 5 个数据点。新实例将被分类到最近邻居中的多数类别。假设数据集中有三个类别（红色、绿色、蓝色），最近邻居中有 5 个点中的 3 个是红色，新实例将被分配到红色类别。这就是 KNN 在幕后是如何工作的。

![KNN 新实例分类（图片由作者提供）](img/429ccdc295248e0050343064e8ad5c77.png)

**KNN 新实例分类**（图片由作者提供）

* * *

## 创建 KNN 模型的一个简单且不好的方法

大多数人更喜欢使用以下传统方法来创建 KNN 模型。

```py
from sklearn.datasets import load_iris

X = load_iris().data
y = load_iris().target

from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y,
                                                    test_size=0.20)

from sklearn.preprocessing import StandardScaler

sc = StandardScaler()
sc.fit(X_train)
X_train_scaled = sc.transform(X_train)
X_test_scaled = sc.transform(X_test)

from sklearn.neighbors import KNeighborsClassifier

KNN = KNeighborsClassifier()
KNN.fit(X_train_scaled, y_train)
y_pred = KNN.predict(X_test_scaled)

from sklearn.metrics import accuracy_score

print("Test accuracy: ", accuracy_score(y_test, y_pred))
```

这种方法有两个缺点。

+   由于我们没有指定值，模型已经使用了默认的邻居数量（* k *）值。在大多数情况下，默认值不会是最佳值。因此，在创建最终模型之前，我们需要找到正确的* k *值。

+   模型仅使用一个测试集进行了评估，该测试集是通过将整个数据集分为训练集和测试集获得的。由于分割中涉及随机性，每次执行代码时测试集都会显著不同。因此，评估分数不能保证。我们需要使用 5 折交叉验证来避免这种情况。在那里，我们不会依赖于单个测试集。相反，我们将在每次迭代（5 次）中更改测试集，并在最后得到平均评估分数。

* * *

## 选择合适的邻居数量（k）用于 KNN

### 方法 1：通过可视化不同 k 值下的分类性能（视觉检查）

对于给定的数据集，找到 KNN 正确的* k *值的最优方法是通过改变* k *的值多次执行 KNN，然后可视化不同* k *值下的分类性能。在这里，我们不是使用通过分割创建的单个测试数据集，而是使用 5 折交叉验证来减轻由于分割中涉及随机性而产生的方差。

```py
from sklearn.datasets import load_iris

X = load_iris().data
y = load_iris().target

from sklearn.preprocessing import StandardScaler

sc = StandardScaler()
X_scaled = sc.fit_transform(X)
```

KNN 算法使用诸如*欧几里得*距离这样的距离函数来衡量两个实例之间的相似性。这个函数对输入特征的相对尺度非常敏感。如果特征没有在相似的尺度上测量，我们需要进行特征缩放，使它们达到相同的尺度。这就是为什么我们在 Iris 数据集中对特征进行标准化。

还要注意，我们只需要缩放输入特征（X），没有必要缩放标签列（y）。

然后，我们使用不同的 *k* 值（从 1 到 30）训练 KNN 算法 30 次！每次，我们使用 5 折交叉验证来评估模型性能。在这里，我们使用“准确率”作为模型评估指标。我们存储每次的准确率，并使用这些数据来绘制性能分数与 *k* 值之间的图表。

```py
k_values = list(range(1, 31)) # From 1 to 30
acc_scores = []

import numpy as np
from sklearn.neighbors import KNeighborsClassifier
from sklearn.model_selection import cross_val_score

for k in k_values:
  KNN = KNeighborsClassifier(n_neighbors=k)

  scores = cross_val_score(KNN, X_scaled, y,
                           scoring='accuracy', cv=5)

  acc_scores.append(np.mean(scores))

import matplotlib.pyplot as plt
plt.style.use("ggplot")

plt.plot(k_values, acc_scores, marker='o', color='blue')
plt.xlabel("Neighbors - K Value")
plt.ylabel("Accuracy")
plt.title("Effect of K")
```

![（图片由作者提供）](img/88c3fa8150e4cb376f2173a78786c0a3.png)

(图片由作者提供)

我们需要选择提供最佳分类性能的 *k* 值。在这里，*k=6* 和 *k=8* 提供了最佳的分类性能。

* * *

### 方法 2：使用网格搜索超参数优化找到最佳 *k* 值

找到 KNN 的最佳 *k* 值的另一种方法是使用网格搜索。因为 *k* 是一个超参数，我们可以使用网格搜索来调整它。在这里，我们与之前的方法做同样的事情。在这里，我们不需要显式的 *for* 循环，因为网格搜索会自动为我们进行循环！此外，交叉验证也在幕后进行。我们不需要手动进行。在这里，我们使用不同的 *k* 值（从 1 到 30）训练 KNN 30 次！

```py
k_values = list(range(1, 31)) # From 1 to 30

from sklearn.neighbors import KNeighborsClassifier
KNN = KNeighborsClassifier()

hyperparameter_space = {'n_neighbors':k_values}

from sklearn.model_selection import GridSearchCV
gs = GridSearchCV(KNN, param_grid=hyperparameter_space,
                  scoring='accuracy', cv=5)

gs.fit(X_scaled, y)

print("Best value of K: ", gs.best_params_)
print("Mean CV accuracy of best K-value: ", gs.best_score_)
```

![（图片由作者提供）](img/4ba8adefcbbd72e3b90bf723f4f3e4aa.png)

(图片由作者提供)

网格搜索功能会自动选择最佳 *k* 值，以实现最佳的分类性能。所选的 *k* 值为 6。

网格搜索在幕后自动完成所有事情！因此，这种方法比之前的方法更简单，但我更喜欢之前的方法，因为它可以展示模型在不同 *k* 值上的整体行为。始终，视觉检查比任何其他方法都好！

* * *

### 方法 3：使用 NumPy argmax() 函数找到最佳 *k* 值

与方法 1 中的视觉检查不同，我们手动使用 NumPy 的 *argmax()* 函数计算最佳 *k* 值。

```py
k_values = list(range(1, 31)) # From 1 to 30
acc_scores = []

import numpy as np
from sklearn.neighbors import KNeighborsClassifier
from sklearn.model_selection import cross_val_score

for k in k_values:
  KNN = KNeighborsClassifier(n_neighbors=k)

  scores = cross_val_score(KNN, X_scaled, y,
                           scoring='accuracy', cv=5)

  acc_scores.append(np.mean(scores))

# Using NumPy argmax()
best_k_index = np.argmax(acc_scores)
best_k = k_values[best_k_index]

print("Best k:", best_k)
print("Score:", acc_scores[best_k_index])
```

![（图片由作者提供）](img/36c5d9624016ad9f224bd55f2731bc13.png)

(图片由作者提供)

NumPy 的 *argmax()* 函数返回 _acc*scores* 数组最大值的索引。然后，我们使用该索引值来筛选出最佳 *k* 值及其对应的分类分数。

* * *

### 方法 4：使用验证曲线确定过拟合和欠拟合条件

验证曲线显示了单个超参数对训练集和验证集的影响 [[引用](https://rukshanpramoditha.medium.com/20-types-of-machine-learning-visualizations-explained-in-plain-english-cb70d3357059)²]。因此，这是一个非常有用的工具，可以通过改变 *k* 值（单个超参数）来检测过拟合和欠拟合条件。你可以选择构建不出现过拟合或欠拟合数据的模型的 *k* 值。

```py
# Importing Yellowbrick's validation curve visualizer
from yellowbrick.model_selection import ValidationCurve

# Importing KNN classifier
from sklearn.neighbors import KNeighborsClassifier

k_values = list(range(1, 31)) # From 1 to 30

# Creating the validation curve
viz = ValidationCurve(KNeighborsClassifier(), 
                      param_name="n_neighbors",
                      param_range=k_values, 
                      cv=5, scoring="accuracy")

viz.fit(X_scaled, y)

# Saving plot in PNG format
viz.show(outpath="Validation_Curve.png", dpi=80)
```

![验证曲线（图片由作者提供）](img/5e653cd06d5f79a2f366486fcabd1479.png)

**验证曲线**（图片由作者提供）

模型在 *k=6* 和 *k=8* 上拟合良好。它将在训练数据上表现良好，并且也能很好地泛化到新的未见数据。

模型开始在 11 和 14 之间的值上过度拟合数据，因为验证分数开始下降，而训练分数仍在增加。当过度拟合时，模型将在训练数据上表现良好，但无法在新未见数据上表现良好。

在*k=19*之后，训练和验证分数都下降，模型开始欠拟合训练数据。它将在训练和未见数据上表现不佳。

这就是我们的验证曲线是如何读的。

* * *

### 方法 5：绘制不同 k 值的决策边界

在 KNN 中，决策边界定义了根据*k*值的多数类分配给数据点的类别标签的区域。

在这里，我们看到决策边界如何随着*k*的不同值而变化。手动绘制决策边界是耗时且繁琐的任务，涉及许多代码行。因此，我们使用 Python 的**mlxtend**（机器学习扩展）库中的 _plot_decision*regions()*函数。

您可以通过运行以下命令来安装它。

```py
pip install mlxtend
```

要从 _plot_decision*regions()*函数获得帮助，请运行以下命令。

```py
from mlxtend.plotting import plot_decision_regions

help(plot_decision_regions)
```

此函数创建二维图表。因此，我们需要提供二维数据输入。如果数据是高维形式，我们需要应用 PCA 将其降维到二维。

这里是使用**mlxtend**库可视化 KNN 决策边界的通用代码。

```py
from mlxtend.plotting import plot_decision_regions
from sklearn.neighbors import KNeighborsClassifier
import matplotlib.pyplot as plt

# Perfrom PCA with 2 components to make 2D visulizations,
# when the number of features > 2
from sklearn.decomposition import PCA

pca = PCA(n_components=2)
X_pca = pca.fit_transform(X_scaled) # Retain 95% of the variance 
                                    # in the Iris data

def knn_decision_boundaries(data, y, k):
  KNN = KNeighborsClassifier(n_neighbors=k)
  KNN.fit(data, y)

  plot_decision_regions(data, y, clf=KNN)
  plt.xlabel("PC1")
  plt.ylabel("PC2")
  plt.title("KNN with k="+ str(k), fontsize=13)
  plt.savefig('ABC.png', dpi=80)

knn_decision_boundaries(X_pca, y, k)
```

您可以根据需要更改*k*的值来创建多个图表。

![不同 k 值的 KNN 决策边界（图片由作者提供）](img/6f63361c5893da45d68e47ecba04e6a7.png)

**不同 k 值的 KNN 决策边界**（图片由作者提供）

较小的*k*值倾向于创建更复杂的决策边界。但，它们最小化了错误分类的数据点的数量。

* * *

### 方法 6：使用加权距离选择更大的 k

默认的 KNN 算法在计算距离时使用均匀权重。Scikit-learn KNN 提供了另一个选项来设置权重函数。

```py
from sklearn.neighbors import NearestNeighbors

KNN = NearestNeighbors(n_neighbors=k, weights='distance')
```

此方法通过距离的倒数对实例进行加权。在这里，数据点的更近邻居在计算距离时将比更远的邻居有更大的影响。

我们需要将此方法与方法 1 结合起来。

```py
k_values = list(range(1, 31)) # From 1 to 30
acc_scores = []

import numpy as np
from sklearn.neighbors import KNeighborsClassifier
from sklearn.model_selection import cross_val_score

for k in k_values:
  KNN = KNeighborsClassifier(n_neighbors=k, weights='distance')

  scores = cross_val_score(KNN, X_scaled, y,
                           scoring='accuracy', cv=5)

  acc_scores.append(np.mean(scores))

import matplotlib.pyplot as plt
plt.style.use("ggplot")

plt.plot(k_values, acc_scores, marker='o', color='blue')
plt.xlabel("Neighbors - K Value")
plt.ylabel("Accuracy")
plt.title("Effect of k with weighted distances")
plt.savefig('v.png', dpi=80)
```

![图片由作者提供](img/7ff3250c3c876fcf3936f53286afabca.png)

(图片由作者提供)

当将此图与方法 1 获得的图进行比较时，许多（更大的）*k*值提供了最佳的分类性能。在加权距离选项中使用时，选择更大的*k*值是合理的。

* * *

## 我应该使用哪种方法？

取决于。最佳策略是进行视觉检查（方法 1）并通过使用另一或两种方法来确认结果！始终最好创建验证曲线（方法 4）。

* * *

## 选择正确 k 值的实用技巧

+   您需要在过度拟合和欠拟合之间保持平衡。您可以通过绘制验证曲线来实现这一点。

+   较大的 *k* 值对噪声数据引起的方差具有鲁棒性，但它们可能会忽略重要的模式（较大的 *k* 值具有低方差和高偏差）。

+   当 *k* 非常小的时候，噪声和异常值会影响模型性能。

+   较小的 *k* 值往往会产生更复杂的决策边界。但是，它们最小化了错误分类的数据点的数量。

+   您可以选择提供最佳分类性能的 *k* 值。

+   当数据集较小时，您必须仔细选择 *k* 值。然而，当数据集较大时，不同 *k* 值之间的某些变化不会实质性影响模型性能。因此，请注意数据集的大小。

+   使用奇数作为 *k* 值将有助于避免平局！

* * *

这就是今天文章的结尾。

**请告诉我您是否有任何问题或反馈。**

### 推荐的先决文章

请阅读以下我写的文章。它们提供了本文的先决内容。

> [**k-折交叉验证用简单英语解释**](https://towardsdatascience.com/k-fold-cross-validation-explained-in-plain-english-659e33c0bc0)
> 
> [**参数与超参数的区别是什么？**](https://medium.com/data-science-365/parameters-vs-hyperparameters-what-is-the-difference-5f40e16e2e82)
> 
> [**为什么我们在机器学习模型中设置随机状态？**](https://towardsdatascience.com/why-do-we-set-a-random-state-in-machine-learning-models-bb2dc68d8431)
> 
> [**为什么特征缩放在机器学习中很重要？讨论 6 种特征缩放技术**](https://towardsdatascience.com/why-is-feature-scaling-important-in-machine-learning-discussing-6-feature-scaling-techniques-2773bda5be30)
> 
> [**Python 实现网格搜索和随机搜索进行超参数优化**](https://towardsdatascience.com/python-implementation-of-grid-search-and-random-search-for-hyperparameter-optimization-2d6a82ebf75c)
> 
> [**验证曲线解释 – 绘制单个超参数的影响**](https://towardsdatascience.com/validation-curve-explained-plot-the-influence-of-a-single-hyperparameter-1ac4864deaf8)
> 
> [**使用主成分分析（PCA）进行降维的 3 个简单步骤**](https://medium.com/data-science-365/3-easy-steps-to-perform-dimensionality-reduction-using-principal-component-analysis-pca-79121998b991)
> 
> [**KNNImputer 用于数据预处理中填充缺失数据**](https://rukshanpramoditha.medium.com/knnimputer-for-filling-missing-data-in-data-preprocessing-5ef8ae4e365)

### 如何样，一个 AI 课程？

+   **[神经网络和深度学习课程](https://rukshanpramoditha.medium.com/list/neural-networks-and-deep-learning-course-a2779b9c3f75)**

### 加入我的私人邮件列表

**[订阅我的邮件列表](https://rukshanpramoditha.medium.com/subscribe)**，您将直接在我发布故事时收到它们。* * *

非常感谢您持续的支持！期待在下一篇文章中见到您。祝大家学习愉快！

### 爱尔兰数据集信息

+   **引用:** Dua, D. and Graff, C. (2019). UCI Machine Learning Repository [[`archive.ics.uci.edu/ml`](http://archive.ics.uci.edu/ml)]. Irvine, CA: University of California, School of Information and Computer Science.

+   **来源:** [`archive.ics.uci.edu/ml/datasets/iris`](https://archive.ics.uci.edu/ml/datasets/iris)

+   **许可协议:** *R.A. Fisher* 拥有此数据集的版权。Michael Marshall 在 *Creative Commons Public Domain Dedication License* （**[CC0](https://creativecommons.org/share-your-work/public-domain/cc0)**）下将此数据集捐赠给公众。您可以在 [这里](https://rukshanpramoditha.medium.com/dataset-and-software-license-types-you-need-to-consider-d20965ca43dc#6ade) 了解不同数据集许可类型的更多信息。

**设计和编写者: Rukshan Pramoditha**

**2024–02–27**
