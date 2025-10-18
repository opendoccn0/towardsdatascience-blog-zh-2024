# 堆叠集成方法

> 原文：[`towardsdatascience.com/the-stacking-ensemble-method-984f5134463a`](https://towardsdatascience.com/the-stacking-ensemble-method-984f5134463a)

发现堆叠在机器学习中的力量——一种将多个模型组合成一个单一强大预测器的技术。本文从基础知识到高级技术探讨了堆叠，揭示了它是如何结合不同模型的优势以提高准确性的。无论你是堆叠的新手还是寻求优化策略，本指南提供了实用的见解和技巧，帮助你用 scikit-learn 提升预测建模水平。

*虽然这篇文章基于 scikit-learn，但我提供了一个纯 Python 类，该类实现了并模仿了 scikit-learn 的堆叠模型。审查这个纯 Python 实现是检验和测试你理解的一个极好方式。*

在本文中，我们将看到：

+   堆叠在机器学习中的集成技术中的地位

+   堆叠是如何在内部工作以提供预测的

+   它是如何拟合的

+   什么是“重堆叠”

+   如何创建多层堆叠

+   为什么以及如何检查基础模型的表现

+   如何调整和优化堆叠模型的使用

![由 Brigitte Tohm 在 Unsplash 上的照片](img/fe094039d326e50e35f6cad8640fd8ab.png)

由[Brigitte Tohm](https://unsplash.com/@brigittetohm?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)拍摄的照片

> 如果你喜欢或想用 scikit-learn 学习机器学习，请查看我关于这个神奇包的教程系列：
> 
> [**Sklearn 教程**](https://mocquin.medium.com/list/2e46a0e06b39)

*所有图片均为作者拍摄。*

## **堆叠作为集成技术**

堆叠是机器学习中的一个集成技术，意味着它将多个“基础模型”组合成一个单一的“超级模型”。存在许多不同的集成技术，它们是传统机器学习中最有效的技术之一。

当我说“基础模型”时，我指的是你可能遇到过的任何传统模型——那些你可以从 scikit-learn 导入、拟合和直接预测的模型。这些基础模型例如：

+   线性回归或逻辑回归（及其变体如 LASSO 或岭回归）

+   支持向量回归器或分类器

+   决策树回归器或分类器

+   K-最近邻回归器或分类器

单独来看，所有这些模型都有它们自己的优缺点，它们自己的超参数，它们自己的“舒适区”。因此，它们*可能*在你的机器学习问题上的表现不同：它们可以在你的数据集上得到不同的分数，以及在某些样本/数据集区域表现更好，而在其他地方表现更差。

集成方法的一般思想是将多个这样的基础模型组合成一个更好的模型。对于堆叠技术，我们将使用这些模型作为构建块，以及我们结合预测的手段。

让我们快速回顾一些常见的集成模型技术：

+   **voting**：从一组基础模型创建一个投票集成，最终预测是通过平均基础模型的预测（对于回归）或最预测的类别（对于分类）来计算的。这是最简单的一种集成技术（也是最容易理解和解释的）。

+   **boosting**：一系列弱学习器的预测（几乎）是使用权重递归调整的。这种技术导致了 Adaboost 算法和 GradientBoosting，并且是表现最好的现成模型之一。

+   **bagging**：也称为 bootstrap-aggregating：一种并行集成技术，其中许多单个模型在不同的数据集子集上拟合。然后，将这些模型的预测进行组合（使用投票/平均）。当单个模型是决策树时，这种技术导致随机森林算法。

+   **stacking**：这是本文解释的集成技术，请继续阅读！

**因此，stacking 只是集成技术中的一种选择**。正如我们将看到的，stacking 在许多方面与上述集成技术不同：

+   它不会以顺序方式组合基础模型

+   它不会以递归的方式更新模型的权重

+   它不会简单地平均基础模型的预测

+   它使用各种类型的模型集合（线性回归、KNN、SVM 等），而 bagging 和 boosting 通常使用相同的基础模型集合（通常是决策树）

## **stacking 的工作原理**

堆叠方法的最大差异和特殊性之一是基础模型的构建方式和最终预测的计算方式。堆叠集成的结构如下：

+   一组基础模型构成了集成：它们独立拟合和预测。这些模型也被称为“基础层”，或“堆叠结构的第 0 层”，类似于投票集成。这些基础模型可能被称为“弱学习器”，因为在 boosting/bagging 的上下文中，但请注意，它们不是严格意义上的弱学习器。

+   另一个单独的模型将包装基础模型的预测并计算最终预测。这个模型也被称为“最终层”，或“第 1 层”

概括地看，它看起来像这样（我们现在关注预测过程）：

![堆叠模型的结构示例（这里是一个回归器）](img/d73f87e580834b1177487d86060c2eb7.png)

堆叠模型的结构示例（这里是一个回归器）。

使 stacking 具有特殊性的重要事情是以下内容：在内部，堆叠的最终模型不使用通常的输入数据集 X，而是从基础模型的预测中学习/预测。想法是使用一个模型来拟合/学习基础模型如何预测输出 y，并将这些预测与实际的 true `y_true`进行比较。

模型拟合完成后，预测过程如下：对于一个新的 X 数据集（`X`或甚至单个样本`x`）：

+   所有基础模型的预测都是独立计算的：对于基础模型中的每个模型：`y_pred=model.predict(X)`

+   所有这些`y_pred`向量都是水平拼接的，以便创建一个新的二维数据集，其中每一列代表给定基础模型的预测，我们将这个矩阵称为`X_final`，因为它代表了最终估计器的二维输入数据集。

+   这个`X_final`二维数据集被最终估计器用来预测实际的最终预测：`final.predict(X_final)`

![在拟合的堆叠模型上计算预测的方式。基础模型的 y 预测水平组合成一个二维矩阵，用作最终估计器的输入。](img/f273fa3e1df92e20a5466a2b8dbdf920.png)

在拟合的堆叠模型上计算预测的方式。基础模型的 y 预测水平组合成一个二维矩阵，用作最终估计器的输入。

换句话说，有一个中间的二维数据集矩阵在内部创建，由基础模型的 y 预测组成，这个矩阵被用作最终模型的输入——这意味着最终模型接受一个 y 空间的二维矩阵值，并输出实际的 y 空间值的 1D 预测。

另一种看待堆叠模型的方式是将其视为一种投票模型，只不过我们不是简单地取平均/最高票数的预测，而是将这些预测输入到另一个模型中。换句话说，我们可以通过使用一个简单的平均/argmax 模型作为最终模型来模拟堆叠投票。

通常，用于回归问题的最终模型是一个简单的线性回归，用于分类问题的逻辑回归，这些是 scikit-learn `StackingClassifier`和`StackingRegressor`的默认值。通过最终估计器组合基础模型预测的步骤有时被称为“混合”，因为所有模型的预测都被混合成一个单一的预测。

## **正确拟合堆叠模型**

堆叠模型工作的特定方式使得必须使用特定的拟合过程。

*与任何估计器一样，这是由 scikit-learn 在幕后自动完成的，因此您不必完全理解这个拟合过程就可以使用堆叠模型。另一方面，了解您的模型是如何工作的总是好事——学习新事物既有趣又令人满足！*

用于拟合堆叠模型的算法可以分解为 2 个步骤。第一个步骤相当简单，而第二个步骤需要更多的解释：

+   第 1 步：所有基础模型（来自第 0 层的那些）都是完全独立地使用整个 X/y 数据集进行拟合的。换句话说，第一步等价于：`for model in base_models: model.fit(X,y)`

+   第 2 步：使用未拟合的基础模型通过交叉验证方案拟合最终估计器

第一步相当直观：当在堆叠模型 `stack.fit(X,y)` 上调用 fit 方法时，X 和 y 被处理到每个基础模型中，并且它们是相互独立地拟合的。这一步等价于 `for model in base_models: model.fit(X,y)`。那些拟合的估计器被存储在堆叠模型的 `stack.estimators_` 属性中。

![拟合堆叠的基础模型。](img/c8346c08fd6f797626f4c5bf03825041.png)

拟合堆叠的基础模型。

然后为了训练最终估计器，使用了一种不同的方法。我们已经有了那个拟合的目标输出 y，但我们仍然需要生成由基础模型的预测创建的中间 `X_final` 数据集。使用已经拟合的估计器的 `.predict` 方法会导致某种过拟合，因为输入 X 已经被基础估计器看到并训练过。

![如何将 X/y 数据集分解以创建最终模型拟合的分割。](img/470d21fe78099b178e8af0629999764b.png)

如何将 X/y 数据集分解以创建最终模型拟合的分割。

换句话说，我们不能使用已经训练好的基础估计器来将输入数据集馈送到拟合最终估计器。相反，每个估计器都被馈送到 `cross_val_predict` 函数的相同交叉验证折叠中，以生成所有基础估计器的 `y_pred`。然后这些基础预测在 `X_final` 训练数据集中水平连接，以便最终估计器使用 `final_model.fit(X_final, y)` 进行拟合。

![第一个基础模型（这里是一个岭回归）的预测是通过连接交叉验证方案中所有折叠的预测来计算的。这样，我们构建一个与输入 X 完全对应的 y 向量。](img/74f124206abe6a325add21fd8eeed2cb.png)

第一个基础模型（这里是一个岭回归）的预测是通过连接交叉验证方案中所有折叠的预测来计算的。这样，我们构建一个与输入 X 完全对应的 y 向量。

现在我们知道将问题分解为：“最终估计器用于拟合目标 y 的 X 数据集是通过连接由 `cross_val_predict` 函数给出的所有估计器的预测值创建的”（对所有估计器使用相同的 cv 策略，以便考虑到所有基础估计器总是看到相同的输入/输出）。这意味着第一步中拟合的基础模型（那些使用整个 X 数据集拟合的模型）不会被用来拟合最终估计器。相反，每个折叠使用基础模型的一个副本，并且每个折叠的预测被连接起来（对于每个模型是垂直连接，以创建 `X_final`）。

![所有基础模型的 y 预测被计算出来，并水平连接以创建“X_final”矩阵，用作最终模型的 X 输入。](img/6cd9956fa34154dd372a091098b1841e.png)

为所有基础模型计算 y 预测，并将其水平连接以创建“X_final”矩阵，用作最终模型的 X 输入。

这样，最终的估计器使用基础模型在尚未被基础模型看到的样本上的预测进行拟合。

**另一种**查看此拟合过程的方法是表示来自交叉验证折叠分解的中间 2D 数据集`X_final`：X 数据集被分成 N 个折叠（`X_train`，`X_test`，`y_train`，`y_test`）。这些折叠必须遵守“分区”标准，即每个单独的样本只能作为测试集使用一次。对于这些分割中的每一个，使用`.fit(X_train, y_train)`对未拟合的基础模型进行拟合，并使用`.predict(X_test)`计算相应的预测。这样，我们得到了所有基础模型的`y_pred`以及所有分割。最终的`X_train`仅仅是所有分割预测的垂直连接。

## **重新堆叠**

堆叠架构允许对模型进行额外的定制，你可以将其视为一个超参数，允许我们调整模型的工作方式。这个想法真的很简单：除了基础模型的水平堆叠预测外，原始输入 X 数据集也被添加到最终估计器的输入中。这样，最终估计器可以在数据中找到更多信息，包括基础模型的预测和原始数据。换句话说，通过增加最终模型输入的特征数量，堆叠模型的复杂性增加。

在 scikit-learn 中，这是通过堆叠模型的`passthrough=True`参数来实现的。

![重新堆叠仅仅意味着将原始 X 数据集添加到基础模型的预测中。这增加了最终模型的特征空间复杂性。](img/0d262f82fc9eeb68b3671b0f644353a4.png)

重新堆叠仅仅意味着将原始 X 数据集添加到基础模型的预测中。这增加了最终模型的特征空间复杂性。

显然，X 矩阵在拟合时间和预测时间都添加到 X_final 中。

## **多层**

堆叠模型的设计方式允许简单地创建额外的堆叠，从而创建更复杂的模型。这可以通过嵌套堆叠模型来实现，其中任何新的堆叠都被设置为前一个堆叠的最终估计器。请注意，这将增加模型的复杂性，以增加拟合/预测时间和潜在过拟合为代价。

![多层堆叠意味着使用多个基础模型层。这可以通过嵌套堆叠实现。](img/3890b04eba1f0064fa6e61748cd4c862.png)

多层堆叠意味着使用多个基础模型层。这可以通过嵌套堆叠实现。

## **调整堆叠模型**

如上所述，Stacking 的目标是保留每个基础模型的最好部分，以便它们可以相互补偿各自的弱点。这意味着如果所有模型在相同的样本上表现相同，那么堆叠模型将不会更好，因此我们可以通过使用表现不同的基础模型来优化堆叠模型，理想情况下是在数据集的不同拓扑区域。

因此，检查基础模型的表现以及它们的预测误差是否相关可能是一个好主意。如果两个模型几乎共享相同的误差，那么可能可以丢弃其中一个——在保持整体性能的同时降低计算复杂度。

由于堆叠封装了所有基础模型和最终模型，它继承了它们的超参数。由于我们感兴趣的是堆叠的性能，而不是基础模型的表现，因此它们的超参数必须在堆叠的上下文中进行调整，而不是在堆叠之前。换句话说，基础模型在超参数=A 的情况下可能表现更好，但堆叠的性能可能因为超参数=B 而更好。

最后，使用`passthrough=True`或`False`是调整堆叠模型的另一种方式。

总体而言，你应该始终检查是否有任何基础模型的表现与堆叠模型相当；如果是这样，则可以丢弃或调整堆叠模型，因为其高计算复杂度必须伴随着非微不足道的性能提升。

Stacking 是一种集成模型的形式，因此，拥有不完美的单个模型并不总是坏事，目标在于模型性能相互补充——就像弱学习器结合在一起以创建一个更大更好的模型。

在实践中，堆叠预测器预测的效果与基础层中最好的预测器相当，有时甚至通过结合这些预测器的不同优势而优于它。然而，使用堆叠预测器进行训练/预测是计算密集型的。

## 使用 scikit-learn 进行堆叠

现在我们已经了解了所有关于堆叠的信息，让我们看看如何使用 scikit-learn 来实现它。你需要记住的唯一一件事是，在 scikit-learn 中，堆叠被实现为一个模型/元模型：

+   在某种意义上，它是一个模型，因为它具有.fit 和.predict 方法。

+   在某种意义上，它是一个元模型，因为它将其他模型作为输入。

Scikit-learn 在集成模块中提供了用于分类和回归的堆叠模型。让我们看看一个回归的简单示例：

```py
%matplotlib qt
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.datasets import load_iris, make_moons, make_circles
from sklearn.model_selection import StratifiedKFold, train_test_split, cross_validate
from sklearn.svm import SVC, LinearSVC
from sklearn.naive_bayes import GaussianNB
from sklearn.neighbors import KNeighborsClassifier
from sklearn.linear_model import LogisticRegressionCV, LogisticRegression
from sklearn.ensemble import StackingClassifier

X, y = make_circles(n_samples=500, noise=0.3, factor=0.5, random_state=1, shuffle=True)

# We use 3 base models
base_models = [
    ('knn', KNeighborsClassifier(n_neighbors=3)),
    ('logreg', LogisticRegression(max_iter=1000)),
    ('svc', SVC(C=0.05)),
]

# Create a stack with the base models, and a LogisticRegression as the final estimator
stack = StackingClassifier(
    estimators=base_models,
    final_estimator=LogisticRegressionCV(max_iter=1000)
)

restack = StackingClassifier(
    estimators=base_models,
    final_estimator=LogisticRegressionCV(max_iter=1000),
    passthrough=True,
)

# Then we have a nice list to compare all models
models = base_models + [('stack', stack), ('restack', restack)]

X_train, X_test, y_train, y_test = train_test_split(X, y, stratify=y)

for name, model in models:
    model.fit(X_train, y_train)

# decision boundary for stacking classifier
x_min, x_max = X[:, 0].min() - 1, X[:, 0].max() + 1
y_min, y_max = X[:, 1].min() - 1, X[:, 1].max() + 1
xx, yy = np.meshgrid(np.arange(x_min, x_max, 0.2),
                     np.arange(y_min, y_max, 0.2))

fig, axes = plt.subplots(1, len(models), sharex=True, sharey=True)
for ax, (name, model) in zip(axes, models):
    Z = model.predict(np.c_[xx.ravel(), yy.ravel()])
    Z = Z.reshape(xx.shape)
    ax.contourf(xx, yy, Z, alpha=0.8)
    ax.scatter(X_test[:, 0], X_test[:, 1], c=y_test, edgecolors='k')
    ax.set_title(f"{name} score={model.score(X_test, y_test):.2f}")
    ax.set_xlabel("Feature 1")
    ax.set_ylabel("Feature 2")
fig.tight_layout()
```

为了完整性，我添加了堆叠的重新堆叠版本。如图所示，结合基础模型将堆叠的性能提升到基础模型中最佳性能的略高位置。使用重新堆叠可以带来性能的微小提升。

![3 个基础模型的分类性能，以及这些基础模型的堆叠和重新堆叠。](img/9f532d516a3b77c5bec3d3e9c38689e8.png)

3 个基础模型的分类性能，以及这些基础模型的堆叠和重新堆叠。

注意，上述内容仅演示了如何创建堆叠模型 - 实际的性能评估需要调整和交叉验证。

### 从零开始堆叠

现在我们来看一个简单的堆叠实现，使用 scikit-learn API。这只是一个玩具示例，用于演示堆叠并不复杂。除了学习/解释目的外，您应该使用 scikit-learn 的实现！

```py
import numpy as np
from sklearn.datasets import load_diabetes
from sklearn.ensemble import RandomForestRegressor
from sklearn.linear_model import Ridge
from sklearn.model_selection import cross_validate
from sklearn.base import BaseEstimator, RegressorMixin, TransformerMixin, clone
from sklearn.model_selection import cross_val_predict

class HomeMadeStackingRegressor(BaseEstimator, RegressorMixin, TransformerMixin):
    def __init__(self, base_estimators, meta_estimator):
        self.base_estimators = base_estimators
        self.meta_estimator = meta_estimator

    def fit(self, X, y):
        self.base_estimators_ = [clone(est) for est in self.base_estimators]
        self.meta_estimator_ = clone(self.meta_estimator)

        # Fit base estimators independantely
        for est in self.base_estimators_:
            est.fit(X, y)

        # Generate X_final feature dataset for the final estimator
        # as the concatenation of the cross_val_predict restults of the base estimators
        X_final = np.array([cross_val_predict(est, X, y, cv=5) for est in self.base_estimators_]).T

        # Fit final estimator
        self.meta_estimator_.fit(X_final, y)
        return self

    def predict(self, X):
        meta_features = np.array([est.predict(X) for est in self.base_estimators_]).T
        return self.meta_estimator_.predict(meta_features)

boston = load_diabetes()
X, y = boston.data, boston.target

base_estimators = [RandomForestRegressor(n_estimators=20, max_depth=3, random_state=1), Ridge()]
meta_estimator = Ridge()
stack = HomeMadeStackingRegressor(base_estimators, meta_estimator)

models = list(zip(['rf', 'ridge'], base_estimators)) + [('stack', stack)]

results = []
for name, basemodel in models:
    cv_results = cross_validate(basemodel, X, y, return_estimator=True, return_train_score=True)
    df = pd.DataFrame.from_dict(cv_results)
    df.reset_index(names="run", inplace=True)
    df["model"] = name
    results.append(df)

cv_results = pd.concat(results).reset_index(drop=True)
cv_results_melt = cv_results.melt(id_vars=["model", "run"], value_vars=["test_score", "train_score", "fit_time", "score_time"], var_name="metric", value_name='value')
sns.catplot(cv_results_melt, y="model", x="value", kind="bar", hue="model", col="metric", sharex=False)
```

![堆叠模型的表现优于其任何基础模型。](img/8027d25f9a2374c9b0dafb34df841ecb.png)

堆叠模型的表现优于其任何基础模型。

如您所见，堆叠模型的测试分数优于其任何基础模型。另一方面，它需要更高的拟合时间。

## 总结

这里是您应该记住的关于堆叠的内容：

+   这是一种集成技术，它使用最终模型来结合基础模型的预测

+   最终模型使用基础模型预测的水平堆叠作为其输入

+   当基础模型不同且相互补偿彼此的弱点时，它效果最佳。它应该至少表现得比基础模型中的最佳模型更好。

+   它可以通过使用基础模型和最终模型的超参数，以及其 passthrough 参数来调整，以启用或不启用重新堆叠

+   调整过程涉及使用交叉验证方案来调整最终估计量（基础估计量通常独立调整）

* * *

**如果您喜欢这篇文章，请查看我的其他帖子：**

> [**朴素贝叶斯清晰解释**](https://towardsdatascience.com/naive-bayes-clearly-explained-880e00560050)
> 
> [**科学/数值 Python**](https://mocquin.medium.com/list/9ce115122ab6)
> 
> [**时间序列的傅里叶变换**](https://mocquin.medium.com/list/ed423e3f38ad)
> 
> [**数据科学和机器学习**](https://mocquin.medium.com/list/ba3fb2206051)
