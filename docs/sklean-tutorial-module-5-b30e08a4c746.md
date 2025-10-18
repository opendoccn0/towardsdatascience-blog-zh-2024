# Sklearn 教程：模块 5

> 原文：[`towardsdatascience.com/sklean-tutorial-module-5-b30e08a4c746`](https://towardsdatascience.com/sklean-tutorial-module-5-b30e08a4c746)

这是我的 scikit-learn 教程系列的第五篇文章。如果你还没有看过，我强烈推荐你先看我的前四篇文章；这将更容易跟随。

> [**Sklearn 教程**](https://mocquin.medium.com/list/2e46a0e06b39)

本模块介绍了**决策树**。正如我们将看到的，决策树是一种基于递归分割数据的监督学习算法，它通过基于阈值/特征对的分割创建一个类似树的嵌套结构。树的叶子代表模型的预测。

***个人声明**：当我第一次开始 scikit-learn 教程时，我从未遇到过决策树。最多只是在这里或那里读到这个词，但完全不知道它是什么意思。所以我很好奇决策树是什么，担心它可能比我已经知道的模型（如线性回归模型和支持向量机）更复杂、更难理解。**但结果证明，决策树实际上非常简单，更容易理解！而且它们很强大！***

我们首先将通过一个非常简单的例子来了解决策树的工作原理，这个例子是一个**具有一维数据集和均方误差损失函数的回归问题**，然后是一个**使用基尼和熵不纯度函数进行分类的二维数据集**。目的是理解决策树生长的概念，以及回归和分类之间的区别。然后就可以很容易地将它们的工作方式外推到更高维的问题。最后，我们将看到**决策树暴露的一些超参数**。

*所有图片均为作者所有。*

## **一维回归决策树（带有均方误差）**

为了理解和掌握决策树背后的整体逻辑，我们将使用一个简单的 1D 回归示例，使用 DecisionTreeRegressor。

```py
%matplotlib qt
import numpy as np
import matplotlib.pyplot as plt
from sklearn.tree import DecisionTreeRegressor, plot_tree

np.random.seed(42)
X = np.sort(5 * np.random.rand(80, 1), axis=0)
y = np.sin(X).ravel() + np.random.normal(0, 0.1, X.shape[0])
plt.figure(figsize=(12, 6))
plt.scatter(X, y, s=20, edgecolor="black", c="darkorange", label="data")
plt.title("Data to it")
plt.xlabel("X")
plt.ylabel("target")
plt.legend()
```

![我们想要使用决策树回归来拟合的一维数据集。](img/9e0bb43acdb2bf7fec12cfa6a124b07a.png)

我们想要使用决策树回归来拟合的一维数据集。

我们的目标是创建一个回归模型，使用决策树方法拟合一维数据集。在这个一维特征示例中，整体方法遵循以下步骤：

+   尝试在 X 空间中所有可能的阈值值，将数据集分割成两个子数据集：X < 阈值的“左侧”数据集和 X > 阈值的“右侧”数据集。

+   将左侧数据集的预测值关联为该子集的平均值，将右侧数据集的预测值关联为该数据集的平均值。

+   根据一个标准，该标准将左右两侧的平均值“拟合”相应目标值的好坏进行转换，选择最佳阈值。

+   这将创建两个新的数据集。分别对每个数据集应用相同的程序，直到子数据集的平均值足够拟合目标样本。

让我们看看单次迭代是如何工作的：为此，我们将决策树的最大深度设置为 1，这意味着从树的根节点（包含整个数据集的节点）进行一次分割。

```py
X_test = np.arange(0.0, 5.0, 0.01)[:, np.newaxis]

def plot_decision_regression(max_depth=1):
    regressor = DecisionTreeRegressor(max_depth=max_depth)
    regressor.fit(X, y)

    # Generate test data for plotting the regression line
    y_pred = regressor.predict(X_test)

    # Plot the Decision Tree regression result and structure
    fig, axes = plt.subplots(1,2,figsize=(12, 6))

    # Plot the regression result on the left
    axes[0].scatter(X, y, s=20, edgecolor="black", c="darkorange", label="data")
    axes[0].plot(X_test, y_pred, color="cornflowerblue", label="prediction")
    axes[0].set_title("Decision Tree Regression")
    axes[0].set_xlabel("X")
    axes[0].set_ylabel("target")
    axes[0].legend()

    # Plot the Decision Tree structure on the right
    plot_tree(regressor, filled=True, feature_names=["X"], ax=axes[1])
    axes[1].set_title(f"Decision Tree Structure")
    fig.suptitle(f'Decision tree regressor with max depth={max_depth}')

    # Show the combined plot
    fig.tight_layout()
    return fig, axes, regressor

fig, axes, dtr = plot_decision_regression()
axes[0].axvline(dtr.tree_.threshold[0], color="gray", linestyle="--")
```

![左侧：决策树预测值作为 x 的函数，具有单个深度。右侧：相应决策树的结构。阈值为 3.186，左侧预测值为 0.611，右侧为-0.754。](img/9570c63ada8203fbfa7bc6bdbd95cdbd.png)

左侧：决策树预测值作为 x 的函数，具有单个深度。右侧：相应决策树的结构。阈值为 3.186，左侧预测值为 0.611，右侧为-0.754。

此图展示了数据如何根据阈值 3.186 分为两个子集，左侧和右侧子集。与左侧子集相关的平均值是相应样本的平均值，为 0.611，而右侧子集为-0.754。这些对真实数据的“近似”并不完美，这种不完美通过样本值与平均值之间的平方误差来体现。

### **均方误差损失函数**

在内部，sklearn 发现最佳分割阈值是 3.186，根据左右子集的（加权）均方误差。从数学上讲，模型找到以下方程的解：

![用于选择最佳阈值的损失函数，它是基于候选阈值的左右数据集的加权均方误差计算的。](img/03c28cdb3c1a12868103badb986f329b.png)

用于选择最佳阈值的损失函数，它是基于候选阈值的左右数据集的加权均方误差计算的。

换句话说，它找到使左右均值平方误差之和最小的 x 阈值值：

![另一种使用均方误差来编写阈值优化的方法。](img/e161effbfe1bd059b937b93f51fea138.png)

另一种使用均方误差来编写阈值优化的方法。

一旦找到这个最佳阈值，左右数据集就被存储在决策树的新节点中。

在右侧的图中，我们可以看到表示分割方式和新节点结构的决策树结构。这是使用 sklearn 的绘图辅助函数完成的。

到这一点，我们可以说模型在数据学习方面做得不是很好：它过度拟合了很多。为了让模型“拟合更多”，我们可以在决策树中添加额外的深度或“步骤”。想法是将应用于根节点（原始整个数据集）的相同程序应用于左右子集。这意味着将为左右节点创建新的子左和子右节点。

```py
fig, axes, dtr = plot_decision_regression(2)
axes[0].axvline(dtr.tree_.threshold[0], color="gray", linestyle="--", alpha=0.5)
axes[0].axvline(dtr.tree_.threshold[1], color="gray", linestyle="--")
axes[0].axvline(dtr.tree_.threshold[4], color="gray", linestyle="--")
```

![具有 2 个深度级别的决策树回归。有 4 个叶子节点，每个叶子节点都有一个不同的预测值，该预测值是相应叶子节点中样本的平均值。第一个阈值/分割仍然可见。](img/aa07afef6ddfa9d121c5ed6cb77fec6d.png)

具有二级深度级别的决策树回归。有 4 个叶子节点，每个叶子节点都有一个不同的预测，该预测是相应叶子节点中样本的平均值。第一个阈值/分割仍然可见。

我们可以看到，之前的左均值 0.611 现在被分割成两个新的子集，左边的阈值 2.612 左侧的均值为 0.687，右侧的均值为 0.231。同样，之前的右均值-0.754 现在在左侧分割，阈值 3.901 左侧的均值为-0.419，右侧的均值为-0.932。

注意，在深度 1 时，均方误差约为 0.1，现在约为 0.03，这意味着模型更好地拟合了数据——这可以通过回归线直观地看到。

我们现在可以通过向模型添加一个新的深度级别来重复相同的程序：

```py
_ = plot_decision_regression(3)
```

![具有三级深度级别的决策树。随着最大深度的增加，模型有更多的离散预测，叶子节点中的样本更少，每个叶子节点中的 MSE 降低。](img/9b8a0cf97f07fd00304220542b95a11a.png)

具有三级深度级别的决策树。随着最大深度的增加，模型有更多的离散预测，叶子节点中的样本更少，每个叶子节点中的 MSE 降低。

如预期的那样，增加模型的最高深度提高了“拟合”性能。现在您可以看到 max_depth 如何像一个超参数来控制模型的复杂度。将最大深度设置为（相对）较大的 6 将使模型过拟合：因为叶子节点的数量随着深度的增加而指数增长，过拟合可能会很快出现：

```py
_ = plot_decision_regression(6)
```

![最大深度为 6 时，树可以生长得很深并创建许多叶子节点。](img/c61c9f411a5bd971cee08b120eb1c2c2.png)

当最大深度为 6 时，树可以生长得更深，并创建许多叶子节点。

下面的 GIF 展示了随着最大深度的增加，树是如何生长以及回归如何演变的，从 1 增加到 20：

![这个 GIF 展示了随着最大深度的增加，树是如何生长的。最大深度参数很有趣，因为它允许控制和展示一个深度决策树的生长过程。](img/9c7b0edf5687072a92795def1eed4162.png)

这个 GIF 展示了随着最大深度的增加，树是如何生长的。最大深度参数很有趣，因为它允许控制和展示一个深度决策树的生长过程。

如您所见，增加最大深度会增加叶子节点的数量，从而增加等于该部分样本平均值的“常数部分”的数量。在某个点上，一些分支停止生长，因为叶子节点中只有一两个样本，因此一些分支会更大。在深度为 12 时，树被认为是“完全”生长的，此时增加最大深度不会改变最终结构。

最后，请注意，在创建新的叶子节点/分割时，现有的阈值会被保留而不被修改：例如，x=3.186 处的第一个分割始终被保留。

在转向更复杂的例子之前，让我们回顾一下在每一步如何选择阈值值。如上所述，模型选择导致 2 个最佳拟合的左右节点的阈值。内部，测试的阈值是所有样本值。

以下展示了如何计算和测试分割的方式，并且我们可以可视化第一次分割的过程：

![左边的损失表示样本与左均值之间的误差，类似地，右边的损失也是如此。我们可以看到不同的阈值会导致不同的损失，并且选择的最佳分割是损失最小的那个。](img/4ea035fafbd4fa040fb08433a94377c5.png)

左边的损失表示样本与左均值之间的误差，类似地，右边的损失也是如此。我们可以看到不同的阈值会导致不同的损失，并且选择的最佳分割是损失最小的那个。

这样，我们可以看到每个可能的分割都与一个损失分数相关联，并且选择损失最小的分割。记住，这个程序是递归应用于每个节点的，所以下一步是将它应用于左节点，然后再应用于右节点。

就这样；决策树就这么简单。要理解的重要概念是，在每一步（或节点）都会找到将数据分割成 2 个新节点的最佳阈值，并且这个过程是递归应用的。最佳阈值是通过最小化实际训练样本值与节点中样本均值的预测值之间的误差来计算的。

在分类的情况下，方法非常相似。让我们考虑一个一维特征和一个二进制目标类别。因此，对于每个样本 x，对应一个 0/1 的目标类别。再次，最佳分割是通过尝试 x 特征中所有可能的值来找到的，但由于现在 y 不是一个连续变量，而是一个二进制类别，所以我们不能使用 MSE 来量化分割的好坏。相反，我们必须使用另一个度量标准来量化节点被“分离”到一类或另一类的程度。换句话说，目标是让节点只包含一种目标类别。这样的度量标准是基尼不纯度或熵——不必过于担心它们，只需记住它们就像 MSE 一样，但用于类别目标而不是连续目标。下面我们将看到一个完整的示例。

最后，决策树的方法，无论是用于回归还是分类，实际上都是一样的：只是用于选择最佳分割的度量标准不同（例如，回归中使用 MSE，分类中使用 Gini）。

## **二维分类决策树**

在上一节中，我们看到了一维回归的例子，其中我们使用一维特征数据 X 来拟合连续的目标值 y。在这个第二个例子中，我们将看到一个用于分类问题的二维示例：因此，我们有 2 个输入特征 X1 和 X2，以及一个离散的目标变量 y，目前只有两个级别，所以让我们说 0 和 1（或者如果你愿意，True/False）。

该算法的方法与前面的例子非常相似：

+   在每个节点上，找到最佳分割以将当前数据集分成两个子集（“左”和“右”）。

+   递归地应用于每个子节点。

这里的区别将是：

+   我们有一个分类问题而不是回归问题，因此我们将使用分类指标来计算阈值如何将数据集分开成“真”子集和“假”子集的程度。

+   我们有 2 个特征 X1 和 X2：简单来说，就是尝试 X1 的所有可能阈值和 X2 的所有可能阈值，并保留所有中的最佳值。

让我们先快速回顾一下基尼不纯度指标，该指标量化了数据集被分成两个子集的程度。

### 基尼不纯度损失函数

基尼不纯度衡量一个分类数据集，它衡量随机选择的元素如果随机且独立地根据集合中标签的分布进行标记时，被错误标记的频率。换句话说，它计算以下算法的准确性：

+   随机选择一个样本。

+   计算从所有类别中随机采样样本的概率：即 n_i/n。

+   计算错误标记的概率：意味着“组合”从类别 i 选择和影响类别 j!=i 的概率。

让我们考虑 i=1..N 个类别，pi=ni/n 是在 n 个元素的数据集中的相应频率。随机选择一个类别 i 的样本的概率是 pi，随机错误标记它的概率是 1−pi。对于单个类别，随机选择并随机错误标记的概率是 pi(1−pi)。基尼不纯度是所有类别此类概率的总和：

![图片](img/a7c3e9623bdb9367b348dfadab8f9a00.png)

另一种看待基尼不纯度的方法是：对于给定的具有 N 个类别的数据集 D，基尼不纯度可以在以下范围内：

+   完全确定：如果所有样本都属于单个类别，则除了该标签外，所有标签的概率为 0，该标签的概率为 1；因此，基尼不纯度为

![图片](img/27538baa6771eeacf6a832e15359cf9e.png)

+   完全均匀分布：如果所有标签均匀分布，则所有概率相同，基尼不纯度为

![图片](img/4cb9c0f0682d095ee0dfc332d0d97a96.png)![图片](img/802abd7ca71c202326689869cb5f70ce.png)

对于二分类，完全均匀分布的基尼不纯度为 1−0.5=0.5，而对于完全排序的分布，它为 0。

![图片](img/63d25509edcbeeeb93cecc9a41cb10af.png)

您可以将此与用于回归的损失函数进行比较：

![图片](img/36e3a4e98c9418fc908258a18638bb1c.png)

### **熵损失函数**

另一个值得提到的损失函数是熵，也称为对数损失。它与基尼不纯度做的大致相同的事情：它量化了数据集“排序”或“未排序”的程度。

它被表示为：

![这里显示了一个二维案例中，我们有两个特征需要使用阈值进行测试。最佳分割是在所有测试特征的最佳阈值上进行的。](img/9add02cffa132d0ff4af67ee3fdcc624.png)

选择最佳分割的损失是：

![这里显示了一个二维分类问题中，决策树是如何随着最大深度的增加而生长的。注意，在某个点上，叶子是完美“纯净”的，这意味着只有一个目标类型，因此分支停止生长。](img/8d5627cf4ca9423a2d7a3072bb87b18c.png)

### **二维分类示例**

让我们回顾一下在二维分类问题中如何构建决策的过程。

下面的图显示了 X1 和 X2 两个特征的所有可能阈值是如何被测试的。一旦它们都被测试过，最佳的一个就被选中，具有最低的不纯度。然后根据该特征的那个阈值对数据集进行分割：所以记住，分割只沿着一个特征和一个阈值分割数据集，而不是同时分割几个。另一方面，下一个分割可以是任何特征，这取决于哪个特征提供了最佳的分割。

![在二维案例中，我们有两个特征需要使用阈值进行测试。最佳分割是在所有测试特征的最佳阈值上进行的。](img/239ad094129ae20ccd6857aeb6b13811.png)

在二维情况下，我们有 2 个特征需要使用阈值进行测试。最佳分割是在所有测试特征的最佳阈值上进行的。

现在我们来看一个实际的 sklearn 决策树分类器在更复杂的数据集上的生长，以及相应的预测：

```py
%matplotlib qt
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import make_classification
from sklearn.tree import DecisionTreeClassifier
from sklearn import tree
from sklearn.datasets import make_circles, make_classification, make_moons

X, y = make_moons(n_samples=100, noise=0.5, random_state=0)

def plot_decision_boundaries(depth):
    tree_model = DecisionTreeClassifier(random_state=42, max_depth=depth)
    tree_model.fit(X, y)

    fig = plt.figure(figsize=(12, 6))

    ax = plt.subplot(1, 2, 1)
    ax.set_title('Decision tree classification')
    ax.scatter(X[:, 0], X[:, 1], c=y, cmap='viridis', edgecolors='k', s=100, label="data")

    plot_step = 0.01
    x_min, x_max = X[:, 0].min() - 1, X[:, 0].max() + 1
    y_min, y_max = X[:, 1].min() - 1, X[:, 1].max() + 1
    xx, yy = np.meshgrid(np.arange(x_min, x_max, plot_step), np.arange(y_min, y_max, plot_step))
    Z = tree_model.predict(np.c_[xx.ravel(), yy.ravel()])
    Z = Z.reshape(xx.shape)
    ax.contourf(xx, yy, Z, alpha=0.3, cmap='viridis')
    ax.set_xlabel('Feature X1')
    ax.set_ylabel('Feature X2')

    ax = plt.subplot(1, 2, 2)
    tree.plot_tree(tree_model, filled=True, feature_names=['Feature 0', 'Feature 1'], class_names=['Class 0', 'Class 1'])
    ax.set_title('Decision Tree Structure')
    fig.suptitle(f'Deicision tree classifier for 2D feature with max_depth={depth}')
    fig.tight_layout()
    return fig
```

![这里显示了一个二维分类问题中，决策树是如何随着最大深度的增加而生长的。注意，在某个点上，叶子是完美“纯净”的，这意味着只有一个目标类型，因此分支停止生长。](img/7d0670039628db83b7345a65e84eb37e.png)

这个 GIF 展示了随着最大深度的增加，分类决策树是如何生长的。注意，在某个点上，叶子是完美“纯净”的，这意味着只有一个目标类型，因此分支停止生长。

## **决策树的欠拟合、过拟合和正则化**

正如任何其他监督模型一样，决策树都容易过拟合和欠拟合。而且，像其他模型一样，决策树暴露出超参数，使我们能够控制模型复杂性，因此我们可以找到欠拟合和过拟合之间的最佳平衡点。

我们已经看到了一个控制模型复杂度的超参数，即允许的最大深度。正如我们所见，允许的深度越多，树可以越具体，并创建非常小的区域。在某个点上，我们可以清楚地看到增加深度级别使树“学习”噪声。另一方面，保持最大深度非常小只允许几个区域，因此模型没有足够的复杂性来学习数据的整体形状。

我们简要概述的另一个超参数是用于选择最佳分割的**criteria-**或度量标准。对于回归，我们只看到了均方误差（MSE），但其他标准也存在，如中值绝对误差（MAE），它是到中值的平均距离（L1 范数）。对于分类，我们看到了两个可能的准则：Gini 不纯度和对数损失/熵。

当创建新的分割时，我们可以设置一个检查，如果节点中只有少量样本，则停止该节点的分割。使用**min_samples_split**超参数，我们可以指定节点可以分割的最小大小。默认情况下，此超参数等于 2，这意味着节点只有在其至少有 2 个样本时才会被分割。因此，在这种情况下，默认值大致意味着我们可以将树生长到只有单个样本的叶子节点。使用更大的值意味着树将更早停止，从而有效地限制其复杂性。请注意，sklearn 还允许指定样本数为总样本数的百分比。例如，min_samples_split=0.02 意味着如果一个节点少于总样本数的 2%，则不会进行分割。

另一个类似的超参数是**min_samples_leaf**，它控制叶子节点可以拥有的最小样本数。如果分割会创建少于该数量的节点，则分割将被中止，分支停止生长。与 min_samples_split 一样，我们也可以使用介于 0.0 和 1.0 之间的浮点值来指定该数字，作为总样本数的百分比。

其他超参数允许限制，例如，限制用于找到最佳分割的特征数量或限制总叶子节点的数量。

让我们通过调整一些超参数来快速看一下同一个分类问题，但这次是通过调整一些超参数。

```py
fig, axes = plt.subplots(3, 4, figsize=(18, 12))
X, y = make_moons(n_samples=100, noise=0.5, random_state=0)

def plot_decision_boundaries(ax1, ax2, max_depth=None, min_samples_split=2, min_samples_leaf=1):
    tree_model = DecisionTreeClassifier(
        random_state=42,
        max_depth=max_depth, 
        min_samples_split=min_samples_split, 
        min_samples_leaf=min_samples_leaf
    )
    tree_model.fit(X, y)

    ax1.set_title('Decision tree classification')
    ax1.scatter(X[:, 0], X[:, 1], c=y, cmap='viridis', edgecolors='k', s=100, label="data")

    plot_step = 0.01
    x_min, x_max = X[:, 0].min() - 1, X[:, 0].max() + 1
    y_min, y_max = X[:, 1].min() - 1, X[:, 1].max() + 1
    xx, yy = np.meshgrid(np.arange(x_min, x_max, plot_step), np.arange(y_min, y_max, plot_step))
    Z = tree_model.predict(np.c_[xx.ravel(), yy.ravel()])
    Z = Z.reshape(xx.shape)
    ax1.contourf(xx, yy, Z, alpha=0.3, cmap='viridis')
    tree.plot_tree(tree_model, filled=True, feature_names=['Feature 0', 'Feature 1'], class_names=['Class 0', 'Class 1'], ax=ax2)
    ax2.set_title('Decision Tree Structure')

hyperparams = [
    (None, 2, 1, "Baseline"),
    (3, 2, 1, "max_depth=3"),
    (5, 2, 1, "max_depth=5"),
    (None, 5, 1, "min_samples_split=5"),
    (None, 10, 1, "min_samples_split=10"),
    (None, 2, 10, "min_samples_leaf=10"),
]

for i, tup in enumerate(hyperparams):
    ax1 = axes.flatten()[i*2]
    ax2 = axes.flatten()[i*2+1]
    plot_decision_boundaries(ax1, ax2, *tup[:-1])
    ax1.set_title(tup[-1])
fig.tight_layout() 
```

![图片](img/89e1d3456919ad497920aa686bcff2ac.png)

正如你所见，我们可以通过调整超参数来得到许多不同的树。选择最佳的超参数是一个超参数调整问题，我们之前在一篇帖子中看到了如何进行。

## **总结**

因此，让我们回顾一下我们关于决策树学到的内容：

+   它们递归地进行，将根数据集分割成分支，直到达到停止分支生长的条件，从而有效地创建叶子节点。

+   通过尝试所有可能的阈值值，对所有特征进行分割测试。

+   使用损失函数（如回归中的均方误差 MSE 或分类中的 Gini 不纯度）来识别“最佳”分割。

+   决策树的本质允许我们通过许多超参数来控制它们的复杂性，例如最大深度或节点分割所需的最小样本数。

_ 额外可视化工具：作为 sklearn 提供的 plot*tree 函数的补充，你还可以使用 dtreevis 包来可视化决策树，请访问[`github.com/parrt/dtreeviz.`](https://github.com/parrt/dtreeviz.*)_

* * *

你可能会喜欢我的一些其他帖子，请务必查看：

> [**时间序列的傅里叶变换**](https://mocquin.medium.com/list/ed423e3f38ad)
> 
> [**科学/数值 Python**](https://mocquin.medium.com/list/9ce115122ab6)
> 
> [**数据科学和机器学习**](https://mocquin.medium.com/list/ba3fb2206051)
> 
> [**Sklearn 教程**](https://mocquin.medium.com/list/2e46a0e06b39)
