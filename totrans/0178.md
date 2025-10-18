# 机器学习中的提升算法，第一部分：AdaBoost

> 原文：[`towardsdatascience.com/boosting-algorithms-in-machine-learning-part-i-adaboost-b9d86041a521`](https://towardsdatascience.com/boosting-algorithms-in-machine-learning-part-i-adaboost-b9d86041a521)

![由 Jeffrey Brandjes 在 Unsplash 上的照片](img/86deda1cc508c393ba6430adc6a60c95.png)

由[Jeffrey Brandjes](https://unsplash.com/@jeffreyfotografie?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

## 简介

在机器学习中，提升法是一种集成学习方法，它将多个弱学习器组合成一个单一强学习器。其想法是按顺序训练弱学习器，每个学习器都尽力不重复其前一个学习器所犯的错误，最终构建一个强大的集成。

在本文中，我们将了解一种流行的提升技术，称为 AdaBoost，并展示它如何优雅地允许每个弱学习器将他们的错误传递给下一个弱学习器，从而最终提高预测质量。

在本文中，我们将涵盖以下主题：

+   理解**集成及其不同类型**是什么。这就是我们将**定义****提升法**的地方。

+   使用示例来理解**弱学习器**的含义，因为提升法涉及拟合多个弱学习器。

+   理解为什么需要**提升算法**。

+   **AdaBoost 算法**简介。

+   在 Python 中实现**AdaBoost 算法**进行二分类，并查看一些**有趣的可视化**中的单个弱学习器和最终预测。

+   最后，我们将**总结**。

在开头的一句话中，我提到提升法是一种**集成**学习，它将多个**弱学习器**组合成一个单一强学习器。在深入探讨之前，我们必须首先熟悉这些术语。所以，让我们直接进入正题！

## 什么是**集成**？

> 集成是一组多个基模型，这些模型可以以某种方式聚合在一起，使得最终预测的质量远优于单个基模型本身所能产生的质量。

在基模型的多样性方面，集成可以分为两种类型：

+   **同质集成**，其中基学习器是相同的。例如，一个**随机森林**是由多个决策树组成的集成。

+   **异质集成**，其中基学习器彼此不同。例如，我们可以在同一个分类数据集上训练支持向量机（SVM）、决策树和神经网络（NN），然后将它们的预测聚合起来得到最终结果。

在基学习器如何训练和聚合在一起方面，集成学习可以分为三种类型：

+   ***Bagging（简称为自助聚合），*** 其中在训练数据的随机子样本上并行训练*同质*基础学习器，并使用确定性聚合方法（例如，分类中的多数投票和回归中的数值平均）来组合它们的预测。

+   ***Boosting（最初称为假设提升），*** 其中*同质*基础学习器在相同的训练数据上按顺序训练，这样每个基础学习器都试图纠正前一个基础学习器的错误。它也遵循确定性聚合方法，但个别预测是根据基础学习器的准确性进行加权的。

+   ***Stacking（简称为堆叠泛化），*** 其中*异质*基础学习器在相同的训练数据上训练（通常并行），但它们的预测不是使用确定性方法聚合。相反，使用一个称为**blender**或**元学习器**的单独模型进行聚合，该模型将基础学习器的预测作为输入，并生成最终预测作为输出。

## 什么是弱学习器？

> 弱学习器是指任何表现仅略好于随机猜测的模型或算法。

例如，假设 Santiago 想尝试在赛马中赌运气，为此，他需要通过使用一些逻辑（或*经验法则*）来最大化他的收益。复杂的机器学习人员称之为*模型*。无论如何，假设他对赛马知之甚少，他可以随机下注一匹马或使用一些常识。

以下图显示了供他考虑的一些选项。

![弱学习器示例（作者图片）](img/fac705c7c1a14a88cedb3069669fbceb.png)

弱学习器示例（作者图片）

在这个例子中，后两种选项略好于随机猜测，但过于简单化，单独使用并不很有帮助。这就是为什么它们被称为***弱学习器***。

从这里产生的问题是——“***一个仅略好于随机猜测的弱学习算法能否被提升为任意精确的强学习算法？” [2]***。

Kearns 和 Valiant [2] 是第一个提出这个问题的人，当时研究人员面临以下挑战：

+   如何向弱学习器展示训练数据，以便它们生成最有用的*经验法则*（即，模型）。

+   如何将来自不同弱学习器的多个*经验法则*（即，模型）组合成一个单一、高度精确的预测规则。

由于可能有多个弱学习器，一个明显的选择是使用集成方法。但，哪个呢？一个好的答案可能是——更有可能解决我们刚才讨论的挑战的那个。

AdaBoost 通过结合低准确率的经验规则来生成高度准确的预测规则，从而解决了上述挑战。这是通过按顺序训练弱学习器来实现的，使得每个弱学习器都试图改进其前一个学习器的错误。

在这个方向上的持续研究最终导致了 1995 年由 Freud 和 Schapire 引入的 AdaBoost 算法 [2]，这是我们接下来要讨论的内容。

## AdaBoost

AdaBoost，即**自适应提升**，是最早且最受欢迎的提升方法之一。主要思想是***对前一个学习器欠拟合的训练实例给予更多关注[3]。***这导致新的预测器越来越关注困难案例。

在阅读这个定义后，我脑海中浮现的第一个问题是：弱学习器如何知道它应该关注哪些训练实例？以及，如何量化“关注”以便将其分配给训练实例？🤔

在进一步阅读之后，我意识到这个想法很简单：

**哪些训练实例会受到更多关注？**

+   在分类的情况下，对先前弱学习器误分类的训练实例给予更多的关注。对于回归，对误差大的训练实例给予更多的关注。

**如何量化关注度？**

+   为训练实例分配 *权重* 以捕捉 *关注*。权重越高，训练实例获得的关注越多。这些权重在每次迭代后即每次训练新预测器后进行调整。

**如何汇总最终的预测？**

+   一旦所有预测器都经过训练，集成模型会做出预测，这与 bagging 非常相似，只不过个别预测器的预测会根据它们的准确性进行加权，然后汇总在一起。

> AdaBoost 的核心原理是在数据的重复重采样版本上拟合一系列弱学习器（例如决策树）。每个样本都携带一个权重，该权重在每个训练步骤后进行调整，使得误分类的样本将被分配更高的权重。 – [来源](https://scikit-learn.org/stable/modules/ensemble.html#adaboost)

### 算法

如果训练数据有 *m* 个样本，AdaBoost 算法（用于分类）可以总结如下。默认情况下，AdaBoost 中的预测器是一个 _ 深度为 1 的决策树 _（也称为***桩***）。

1.  **初始化权重。**每个训练样本一开始都拥有相同的权重。让所有训练样本的索引表示为 *i*。

![样本权重初始化（图片由作者提供）](img/fdaf8a9a983f7fba40deaca663ac7921.png)

样本权重初始化（图片由作者提供）

1.  **在当前加权的训练数据上拟合一个决策树桩。**让所有决策树桩（预测器）的索引表示为 *j*。

1.  **计算当前决策树桩的加权误差率**。这是权重总和（当存在误分类时）与总权重总和的比率。

![预测器的误差计算（图片由作者提供）](img/de972c7e6da1d7611363933d86e6a522.png)

预测器的误差计算（图片由作者提供）

1.  **计算当前决策树桩的权重**。

![预测器的权重计算（图片由作者提供）](img/9b3815ea6c4efbf7d3935128f9a85dbc.png)

预测器的权重计算（图片由作者提供）

预测器越准确，其权重就越高。如果只是随机猜测，那么其权重将接近于零。如果错误率很高，即不如随机猜测准确，则权重也可以为负。这个权重将用于权重更新规则以及最终的聚合规则（我们很快就会看到）。

学习率 η 是一个重要的超参数，它可以影响最终的收敛。它控制了误分类样本权重增加（或增强）的程度。其默认值为 1。原始的 AdaBoost 算法没有使用学习率作为超参数，后来作为增强被添加进来。

1.  **更新所有训练样本的权重**。然后使用以下权重更新规则来增强每个训练样本中误分类样本的权重，对于每个训练样本 *i = 1, 2, …, m*。

![样本权重更新规则（图片由作者提供）](img/329a054a3e219bb8e84da919fd73cc87.png)

样本权重更新规则（图片由作者提供）

1.  **按照以下方式归一化权重**。

![归一化样本权重（图片由作者提供）](img/0470a495af820c312b1f8906deb85cad.png)

归一化样本权重（图片由作者提供）

对所有决策树桩重复步骤 2–6。这些步骤会重复 `n_estimators` 次，这是我们可以指定的另一个超参数。

1.  **获取最终预测**。一旦所有决策树预测器都单独训练完成，我们就可以按照以下方式获取最终预测。

![样本 x 的最终预测（图片由作者提供）](img/f7caae567c53a86622e401b6f2f00ee0.png)

样本 x 的最终预测（图片由作者提供）

这里 **N** 是我们训练的总决策树数量。公式一开始可能看起来有些复杂，所以让我们来分解一下：

+   对于每个类别标签 *k*，计算所有预测 *x* 属于类别 *k* 的决策树预测器的权重 α_j 的总和。这是公式中的求和部分。

+   找到权重总和最大的类别标签 *k*。这是公式中的 argmax 部分。

+   将权重总和最高的类别标签 *k* 分配为样本 *x* 的预测类别。

希望现在 AdaBoost 算法的底层逻辑已经清晰，我们可以继续进行实现。

### 实现二分类的 AdaBoost

在本节中，我们将实现 AdaBoost 算法在具有两个特征和二元目标变量的线性不可分数据集上进行分类。让我们首先设置我们的 Python 笔记本并导入所有必要的库。

```py
import matplotlib.pyplot as plt
import numpy as np

from sklearn.datasets import make_gaussian_quantiles
from sklearn.tree import DecisionTreeClassifier, plot_tree
from sklearn.ensemble import AdaBoostClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
```

**步骤 1：生成数据集**

我们将使用 `make_gaussian_quantiles` 创建我们的数据集，如下所示。

```py
X1, y1 = make_gaussian_quantiles(
    cov=2.0, n_samples=200, n_features=2, n_classes=2, random_state=1
)
X2, y2 = make_gaussian_quantiles(
    mean=(3, 3), cov=1.5, n_samples=300, n_features=2, n_classes=2, random_state=1
)
X = np.concatenate((X1, X2))
y = np.concatenate((y1, -y2 + 1))
```

下面是我们的数据集看起来像什么：

![数据的散点图（图片由作者提供）](img/182e3e39797644d53eaf5fa7a8ee4060.png)

数据的散点图（图片由作者提供）

*注意：完整的代码以及可视化链接将在本文末尾提供。*

**步骤 2：训练集-测试集划分**

我们将使用 Scikit-Learn 的 `train_test_split` 将我们的数据集划分为 - 训练集（80%）和测试集（20%）。由于我们总共有 500 个数据点，训练集将包含 400 个数据样本，测试集将包含 100 个数据样本。

```py
# 80-20 train-test split
X_train, X_test, y_train, y_test = train_test_split(X, y, 
                                                    test_size=0.2, 
                                                    random_state=42)

print(f"Size of training set is {X_train.shape[0]}")
print(f"Size of test set is {X_test.shape[0]}")
```

`单元格输出：`

![](img/86660f6dbe2271dcaebcf4f094dce312.png)

AdaBoostClassifier 将与训练集拟合，我们将使用测试集来查看最终模型在未见过的例子上的表现如何。

**步骤 3：拟合 Scikit-Learn 的 AdaBoostClassifier。**

我们可以将基估计器即弱学习器指定为具有 max_depth = 1 的决策树分类器，如上所述。然后，将此估计器传递给 `AdaBoostClassifier`，并带有 `n_estimators=100`，这意味着算法将在给定数据上拟合 100 个决策树树桩。

```py
weak_learner = DecisionTreeClassifier(max_depth=1)
clf = AdaBoostClassifier(estimator=weak_learner, 
                         n_estimators=100, 
                         random_state=42)
clf.fit(X_train, y_train)
```

`单元格输出：`

![](img/10bd5428adeb269a1d33de7ff5934b4e.png)

原始的 AdaBoost 分类算法是为二元分类设计的，然而，几个改进为多类分类铺平了道路。Scikit-Learn 实现了一个名为 *SAMME（使用多类指数损失函数的阶跃式加性建模）* 的多类 AdaBoost 版本，因此我们可以轻松地将这个例子扩展到多类数据。

**步骤 4：可视化结果**

下面是决策边界以及由 AdaBoostClassifier 训练的 100 个估计器中的前五个估计器的树桩图。

![图片由作者提供](img/56baa3662deac5f2c085acb1d230b798.png)

图片由作者提供

![图片由作者提供](img/e02497181fe120f107ba5c879e0b0522.png)

图片由作者提供

![图片由作者提供](img/a0eafd5c1965f973fa45f9704b6b63b5.png)

图片由作者提供

![图片由作者提供](img/8664802c549a9499aa10e0114bb5cdcb.png)

图片由作者提供

![图片由作者提供](img/32fc24f07a5df52a36e60127a3be6e69.png)

图片由作者提供

虽然单个决策树看起来非常基础，并且单独来看并不非常准确，但聚合了所有 100 个树桩的最终集成效果相当令人印象深刻！

最终集成决策边界的图示如下。

![最终集成和训练集预测的决策边界（图片由作者提供）](img/4c870cbd35207c6b808644ce55b5811b.png)

最终集成和训练集预测的决策边界（图片由作者提供）

**步骤 5：性能评估**

我们可以使用`accuracy_score`来评估最终模型的性能，如下所示：

```py
# Calculate the accuracy score
y_pred = clf.predict(X_train)
accuracy = accuracy_score(y_train, y_pred)
print(f"Accuracy score on the training set: {accuracy}")

y_pred = clf.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy score on the test set: {accuracy}")
```

`单元输出：`

![](img/d3e51831a2fee1f9ea07650a158b1384.png)

`accuracy_score`是评估分类模型的一个常用指标，它计算正确预测与总预测数的比率。在我们的案例中，测试集的准确率为 0.83，这意味着 83%的总测试样本被我们的模型正确分类。

下面展示了测试集的预测结果（还不错 😸 ）：

![测试集预测（图片由作者提供）](img/bc2dd33a7804864bde5382cc04a9f55c.png)

测试集预测（图片由作者提供）

### 代码链接

完整的笔记本可以在[这里](https://github.com/gurjinderbassi/Machine-Learning/blob/main/AdaBoost%20Algorithm.ipynb)找到。

### 为什么选择 AdaBoost？

AdaBoost 具有许多优点，使其成为分类和回归的良好候选者（是的，也有用于回归的版本，我们在这里没有涉及，但完全可能！）。

除了提高弱学习者的准确性之外，AdaBoost 的一些其他好处还包括：

+   对超参数调整的需求较少（没有太多需要担心）。

+   AdaBoost 也具备识别异常值的能力。那些在训练数据中被错误标记，或者本质上模糊不清的样本将被赋予更高的权重，这样的样本可以被标记为潜在的异常值。

### AdaBoost 的缺点

+   AdaBoost 的一个主要缺点是对噪声和异常值敏感。如前所述，异常值样本将被赋予更高的权重，这意味着算法将非常努力地尝试使它们的预测正确。这反过来会导致不希望看到的过拟合。

+   由于提升的顺序性质，AdaBoost 可能计算量较大。每个预测器只能在之前的预测器已经训练和评估之后才能进行训练，这限制了并行化和可扩展性的范围。

## 结论

在这篇文章中，我们介绍了集成学习和提升的基本知识，重点关注了用于分类的 AdaBoost 算法。我们从理论上了解了算法的底层逻辑，然后使用 Scikit-Learn 在 Python 中进行了实现。我们还查看了一些有趣的可视化，以一窥中间的弱学习者和它们的预测。

以下是一些结论性评论：

+   提升是一种集成学习方法，其中弱学习者是按顺序训练的，每个都在尝试纠正其前驱的错误。

+   AdaBoost 是最早且最受欢迎的提升算法之一。它代表自适应提升。

+   AdaBoost 的核心原理是在数据的重复重采样版本上拟合一系列弱学习器（例如决策树）。每个样本都携带一个权重，该权重在每个训练步骤后进行调整，使得被错误分类的样本将被分配更高的权重。这样，后续的学习者将更加关注困难案例。

+   默认情况下，AdaBoost 使用最大深度为 1 的决策树，这也被称为*stump*作为单个弱学习器。*stump*是一个具有根节点和两个叶节点的决策树。我们可以自由选择除了*stump*之外的弱学习器。

+   原始的 AdaBoost 算法仅适用于二分类，然而，到目前为止已经进行了几个改进。Scikit-Learn 使用了一种名为 SAMME（使用多类指数损失函数的逐步加性建模）的多类 AdaBoost 实现。

+   除了分类，AdaBoost 还可以用于回归。Scikit-Learn 内置了`AdaBoostRegressor`和`AdaBoostClassifier`，分别用于回归和分类。

+   AdaBoost 具有多个优点，例如提高弱学习器的准确性、减少对超参数调整的需求等。

+   AdaBoost 也有一些缺点，例如对异常值的敏感性以及当弱学习器过于复杂时可能存在过拟合的风险。

* * *

感谢阅读，希望对您有所帮助 :) 

欢迎任何反馈或建议。

* * *

## 参考文献

[1] [`scikit-learn.org/stable/auto_examples/ensemble/plot_adaboost_multiclass.html#sphx-glr-auto-examples-ensemble-plot-adaboost-multiclass-py`](https://scikit-learn.org/stable/auto_examples/ensemble/plot_adaboost_multiclass.html#sphx-glr-auto-examples-ensemble-plot-adaboost-multiclass-py)

[2] Freund Y. 和 R.E. Schapire，1999. Boosting 的简要介绍.*日本人工智能学会杂志*

[3] Aurélien G.，2019. 使用 Scikit-Learn、Keras 和 TensorFlow 进行机器学习实践：构建智能系统的概念、工具和技术（第 2 版）.*O’Reilly*
