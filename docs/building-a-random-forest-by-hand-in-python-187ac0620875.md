# 在 Python 中手动构建随机森林

> 原文：[`towardsdatascience.com/building-a-random-forest-by-hand-in-python-187ac0620875`](https://towardsdatascience.com/building-a-random-forest-by-hand-in-python-187ac0620875)

![FlyD 在 Unsplash 上的照片](img/b901d6ea5c62b0cafaa801adbf4259c2.png)

FlyD 在 Unsplash 上的照片 [FlyD](https://unsplash.com/@flyd2069?utm_source=medium&utm_medium=referral) on [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)

从[药物发现](https://www.sciencedirect.com/science/article/abs/pii/S0957417416306819)到[物种分类](https://www.mdpi.com/2072-4292/4/9/2661)，从[信用评分](https://journals.sagepub.com/doi/abs/10.1177/2278533718765531)到[网络安全](https://www.sciencedirect.com/science/article/pii/S1877050916311127)以及更多，随机森林是一种流行且强大的算法，用于模拟我们复杂的世界。它的多功能性和预测能力似乎需要尖端复杂性，但如果我们深入研究随机森林实际上是什么，我们会看到**一组令人震惊的简单重复步骤**。

我认为学习某样东西的最佳方式就是玩弄它。因此，为了获得对随机森林工作原理的直观理解，让我们在 Python 中手动构建一个，从决策树开始，扩展到完整的森林。我们将亲身体验这个算法在分类和回归方面的灵活性和可解释性。虽然这个项目听起来可能很复杂，但实际上我们只需要学习几个核心概念：1）如何迭代分割数据，2）如何量化数据的分割效果。

## 背景

### 决策树推理

决策树是一种监督学习算法，它识别数据集中将特征映射到标签的**一组二叉规则**。与逻辑回归等算法不同，其输出是一个方程，决策树算法是[非参数的](https://machinelearningmastery.com/parametric-and-nonparametric-machine-learning-algorithms/)，这意味着它不对特征和标签之间的关系做出强烈的假设。这意味着决策树可以自由地以最佳方式增长以分割其训练数据，因此结果结构将在数据集之间有所不同。

决策树的优势之一是其可解释性：树在决定如何预测一个类别（用于分类）或连续值（用于回归）的每一步，都可以在树节点中看到。例如，一个预测购物者是否会购买他们在线查看的产品模型的例子可能看起来像这样。

![作者提供的图片](img/bb7f53e787c9a83d2f204b5a1f2c459b.png)

作者提供的图片

从**根节点**开始，树中的每个节点都会提出一个二元问题（例如，*"会话长度是否超过 5 分钟？"*)，并根据答案将特征向量传递给两个子节点中的一个。如果没有子节点——即我们处于一个**叶节点**——那么树将返回一个响应。

![作者图片](img/a7887a044cce7eb931ac812481a6a157.png)

作者图片

（我们将在本文中关注分类，但决策树回归器看起来将与分类器相同，只是返回的是连续值而不是类别标签。）

### 决策树训练

*推理*，或者说这个预测过程，相当直接。但*构建*这个树就远不那么明显了。每个节点中的二元规则是如何确定的？在树中使用哪些特征，以及它们的顺序是什么？0.5 或 1 这样的阈值是从哪里来的？

要了解决策树是如何构建的，让我们想象我们正在尝试根据特征将一个大型形状数据集（正方形和三角形）划分为更小的数据集，这些数据集只包含正方形或只包含三角形。在理想情况下，有一些分类特征可以完美地分离形状。

![作者图片](img/cdb3178ca1014aa1588fb959d94561f5.png)

作者图片

但这从来都不是那么简单。如果你很幸运，可能有一个连续的特征有一些阈值可以完美地分离形状。找到确切的阈值需要尝试几次，但一旦找到，你就有了一个完美的分割。（呼！）

![作者图片](img/003cbd397852f4e97322653639f3778a.png)

作者图片

嗯……这也不是真的那么简单。在这个玩具示例中，所有三角形和正方形都是相同的，这意味着很容易分离它们的特征向量。（找到一个适用于一个三角形的规则，它对所有的三角形都适用！）

**但在现实世界中，特征并不那么整洁地映射到标签上**。回到我们的电子商务示例，会话中在网站上花费的时间这样的特征可能无法在任何阈值下完美地分割类别。

![作者图片](img/decb0a7d59a41d587cfb268a2254449f.png)

作者图片

如果没有任何特征在任何阈值下可以完美地分割我们的数据，我们该怎么办？在这种情况下，**我们需要一种方法来量化一组标签的“混合”程度**。一个常见的指标是**[基尼不纯度](https://en.wikipedia.org/wiki/Decision_tree_learning#Gini_impurity)**，其计算公式如下：

![图片](img/8ec85ce3e26a1fd26557589f18708bc5.png)

在这里，*pk*是在我们的*m*个类别中随机抽取的样本属于类别*k*的概率。对于我们的正方形和三角形，由于我们只有两个类别，概率必须总和为 1，我们可以只使用*pk*来定义整个方程。

![图片](img/4e93dc03e3db37f804ac37d5dabf8d7c.png)

下面是基尼不纯度作为*p✓*（从集合中随机选择一个正标签的概率）的函数的视觉表示。[1]（我们将*pk*替换为*p✓*以表示勾号是正类。）当集合中的元素要么全是非勾号（即 x 的）要么全是勾号时，不纯度最低。当我们有相等数量的 x 和勾号时，不纯度达到峰值。

![改编自《商业数据科学：你需要了解的数据挖掘和数据化思维》](img/dc91c3328483f902926c04e9898600b1.png)

图片改编自*[《商业数据科学：你需要了解的数据挖掘和数据化思维》](https://www.oreilly.com/library/view/data-science-for/9781449374273/)*

当确定分割我们的类的规则时，我们只需**选择一个分割，以最小化子集的加权基尼不纯度**。（每个子集都有自己的不纯度，所以我们按照每个子集中样本的数量进行加权平均。）对于给定的特征，我们可以在该特征的所有可能值上分割数据，记录子集的加权基尼不纯度，然后选择导致最低不纯度的特征值。

下面，在 35 天上将特征*账户年龄*分割，最好地分离了购买产品的用户和没有购买的用户（在一个假设的数据集中）。

![作者图片](img/1bf6611986e033c0c9834dd251dd583e.png)

作者图片

我们可以对所有特征重复此过程，并**选择最优分割导致最低不纯度的特征**。下面，我们看到*会话长度*的最优分割比*账户年龄*和*是否为常客*的最佳分割导致更低的基尼不纯度。*是否为常客*是一个二元特征，所以只有一个值可以分割。

![作者图片](img/2aa05f5bdfce75dd90e82b40b4c1c660.png)

作者图片

**因此，在*会话长度 > 5 分钟*上分割成为我们的决策树的第一分支。**然后我们重复迭代特征和值的过程，为每个子集选择最佳分割的特征，然后是它们的子集，依此类推，直到我们完美分割数据或树达到最大允许深度。（更多内容将在下一节中介绍。）

下面是之前看到的树，但每个节点都显示了训练数据。注意，随着我们沿着树向下移动，正类和负类会逐渐分离。当我们到达树的底部时，叶节点输出其数据子集中的多数类——在我们的案例中，是*唯一*的类。

![作者图片](img/189518d0cc5bca7c38fcba02c6c89d3d.png)

作者图片

### 随机森林

上面的决策树将数据分割，直到子集只包含一个类的标签（即，基尼不纯度 = 0）。虽然这最大化了我们的模型解释其训练数据的能力，但我们冒着**过度拟合**模型到我们的数据的风险。**想象一下，模型是*记忆*每一个特征-标签组合，而不是学习*潜在的模式**。**过度拟合的模型难以泛化到新数据，而这通常是我们建模的首要目标。

有几种方法可以对抗过拟合。一个选择是**限制树的深度**。例如，如果我们把上面的树限制在只有两个级别，我们就会在*是否是常客*的分割处结束左分支。

![作者图片](img/62856e66ac4bb1a57c7ad5d1a5fa2c6d.png)

作者图片

左分支的叶节点现在在其子集中有混合的标签。允许这种“不纯性”可能看起来不是最优的，但它是对噪声特征的强大防御：**如果“空闲时间”和“账户年龄”在我们的训练数据中仅仅因为偶然具有预测力，那么排除这些特征的模型将更好地泛化到新数据。**

限制树深度效果很好，但我们可以将其与一个更强的策略配对：**[集成学习](http://www.scholarpedia.org/article/Ensemble_learning)**。在机器学习——[以及动物群体中](https://medium.com/towards-data-science/fish-schools-as-ensemble-learning-algorithms-4ab5da240e62)——**聚合一组预测通常比任何单个预测的准确性更高**。单个模型中的错误相互抵消，使得我们可以更清楚地看到正在建模的数据中的潜在模式。

![作者图片](img/8e216e69e2d69fdb14f38e796e0424fd.png)

作者图片

这听起来很棒，但为了使集成有用，模型预测需要有一定的**变化**。我们在上一节中描述的算法——在所有特征的值上分割以获得最低的基尼不纯度——是确定性的。对于给定的数据集，我们的算法总是输出相同的决策树[2]，所以训练 10 棵或 100 棵树作为集成实际上并不会带来任何效果。那么森林与单个树相比有什么优势呢？

这就是**随机性**的作用。在随机森林中，**数据分割的方式以及数据本身**在树之间是变化的，这允许模型预测的变化，并提供了更大的过拟合防护。

让我们从数据开始。我们可以通过**[重采样](https://en.wikipedia.org/wiki/Bootstrapping_(statistics))**我们的数据，或者*带替换的采样*，来保护我们的模型免受异常值通过无意义的关联劫持。想法是异常值很少见，因此它们被随机选中的可能性比反映特征和标签之间真实关系的样本要低。重采样让我们给森林中的每一棵决策树一个略微不同的数据集，这个数据集**仍然应该包含相同的一般趋势**。

![作者图片](img/569ed7f3ec49b2cf8c4261e0fb86ce21.png)

作者图片

第二种方式是在评估如何分割数据时，随机森林随机选择特征的一个子集。例如，scikit-learn 的`RandomForestClassifier`[链接](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)，在寻找最小化基尼不纯度的阈值时，只考虑特征数量的平方根。

这些方法可能看起来很奇怪——我们为什么不使用所有特征，为什么我们故意在数据中重复和删除行？确实，我们这样产生的每一棵树通常比正常的决策树具有显著更差的预测能力。但是，当我们聚合几十棵这样的瑞士奶酪树时，一个令人惊讶的结果出现了：一个整体上比我们的原始决策树更准确的森林。

![由 Saad Salim 在 Unsplash 上的照片](img/e0c298997bd29f8f878026f0b0281f39.png)

由[Saad Salim](https://unsplash.com/@saadx?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

## 实现

现在我们将在 Python 中实现随机森林，以亲自验证。我们将从树节点开始，然后是决策树，最后是随机森林。

### 节点

让我们从将作为决策树节点使用的类开始。该类将具有以下用于**训练**的属性：

+   数据子集（或根节点的整个数据集）

+   该子集正标签的比例和基尼不纯度

+   指向左右子节点的指针，如果节点是叶子节点则设置为`None`

该类还将具有以下用于**分类新数据**的属性：

+   一个特征名称和阈值，用于将输入指向左子节点或右子节点（如果节点不是叶子节点）

+   返回哪个标签（如果节点是叶子节点）

我们可以使用以下代码构建满足这些条件的`Node`类。虽然 GitHub 上的[源代码](https://github.com/mgsosna/ML_projects/tree/master/random_forest)有更详细的文档字符串和输入验证，但我将在这里分享一个精简版本，以便于阅读。注意，我们将把这个文件命名为`node.py`并在后续文件中引用它。

```py
import numpy as np
import pandas as pd
from typing_extensions import Self

class Node:
    """
    Node in a decision tree.
    """
    def __init__(
        self,
        df: pd.DataFrame,
        target_col: str
    ) -> None:
        # For training
        self.df = df
        self.target_col = target_col
        self.pk = self._set_pk()
        self.gini = self._set_gini()

        # For training/inference
        self.left = None
        self.right = None

        # For inference
        self.feature = None
        self.threshold = None

    def _set_pk(self) -> float:
        """
        Sets pk, the prop samples that are the positive class.
        Assumes samples are an array of ints, where 1 is the positive
        class and 0 is the negative class.
        """
        return np.mean(self.df[self.target_col].values)

    def _set_gini(self) -> float:
        """
        Sets the Gini impurity.
        """
        return 1 - self.pk**2 - (1 - self.pk)**2
```

到目前为止，代码相当轻量。我们通过指定数据框（`df`）和包含标签的列（`target_col`）来实例化节点。我们为左子节点和右子节点（`self.left`，`self.right`）以及用于推理的特征和阈值值创建空属性。最后，我们使用`_set_pk`和`_set_gini`方法分别计算*pk*（目标列中 1 的比例）和基尼不纯度。

现在让我们添加遍历特征值并识别使子节点基尼不纯度最小的阈值的逻辑。函数`split_on_feature`对特征中的每个唯一值运行辅助函数`_process_split`。如果移除空值后还有任何值（对于叶子节点，列表将为空），我们将返回导致最低不纯度的分割的基尼不纯度、特征阈值和左右子节点。

```py
class Node:
    ...
    def split_on_feature(
        self,
        feature: str
    ) -> tuple[float, int|float, Self, Self]:
        """
        Iterate through values of a feature and identify split that
        minimizes weighted Gini impurity in child nodes. Returns tuple
        of weighted Gini impurity, feature threshold, and left and
        right child nodes.
        """
        values = []

        for thresh in self.df[feature].unique():
            values.append(self._process_split(feature, thresh))

        values = [v for v in values if v[1] is not None]
        if values:
            return min(values, key=lambda x: x[0])
        return None, None, None, None
```

这就是`_process_split`，它执行实际的工作。我们在特征阈值上分割`self.df`，如果任一子数据集为空则提前结束，使用子集创建子节点，并最终计算加权基尼不纯度。

```py
class Node:
    ...
    def _process_split(
        self,
        feature: str,
        threshold: int|float
    ) -> tuple[float, int|float, Self|None, Self|None]:
        """
        Splits df on the feature threshold. Returns weighted Gini
        impurity, inputted threshold, and child nodes. If split
        results in empty subset, returns Gini impurity and None's.
        """
        df_lower = self.df[self.df[feature] <= threshold]
        df_upper = self.df[self.df[feature] > threshold]

        # If threshold doesn't split the data at all, end early
        if len(df_lower) == 0 or len(df_upper) == 0:
            return self.gini, None, None, None

        node_lower = Node(df_lower, self.target_col)
        node_upper = Node(df_upper, self.target_col)

        prop_lower = len(df_lower) / len(self.df)
        prop_upper = len(df_upper) / len(self.df)

        weighted_gini = node_lower.gini * prop_lower 
          + node_upper.gini * prop_upper

        return weighted_gini, threshold, node_lower, node_upper
```

让我们快速测试一下。下面，我们实例化一个节点，并让它找到数据的最佳分割。`split_on_feature`返回子节点中加权 Gini 不纯度为 0.0，因为我们可以在值为 2（第二个返回值）处完美分割标签。第三个和第四个值是从分割中得到的左右子节点。

```py
import pandas as pd

df = pd.DataFrame({'feature': [1, 2, 3], 'label': [0, 0, 1]})
node = Node(df, 'label')

print(f"pk: {round(node.pk, 2)}, gini: {round(node.gini, 2)}")
# pk: 0.33, gini: 0.44

print(node.split_on_feature('feature'))
# (0.0, 2,
# <__main__.Node object at 0x137c279d0>,
# <__main__.Node object at 0x137c24160>)
```

### 决策树

下一步是将节点排列成树，以最佳地分割训练数据并最准确地分类新数据。让我们从基本结构开始，然后是训练分类器（即构建树）和生成预测的能力。我们将`decision_tree.py`文件存储在与`node.py`相同的目录中，并从该文件导入`Node`。

我们的`DecisionTree`类从根节点开始，我们使用`df`和`target_col`实例化一个`Node`。`feature_select`控制我们在训练随机森林的树时使用的特征比例；我们将默认为基本决策树类的 100%特征。`max_depth`指定树可以生长的最大深度，这有助于防止过拟合。

```py
import numpy as np
import pandas as pd

from .node import Node

class DecisionTree:
    """
    Decision tree classifier, constructed with Nodes
    """
    def __init__(
        self,
        df: pd.DataFrame,
        target_col: str,
        feature_select: float = 1.0,
        max_depth: int = 4
    ) -> None:
        self.root = Node(df, target_col)
        self.features = list(df)
        self.features.remove(target_col)
        self.feature_select = feature_select
        self.max_depth = max_depth
```

现在让我们编写构建树的逻辑。证明了我之前在 Leetcode 上学习的一切不仅仅对编码面试有用，我们使用栈来执行深度优先遍历，迭代地对每个节点调用`_process_node`，并将它的子节点添加到栈中。我们还关注我们的当前深度，以确保我们不超过`self.max_depth`。一旦我们处理完所有节点，我们就返回我们的`DecisionTree`实例。

```py
class DecisionTree:
    ...
    def build_tree(self) -> None:
        """
        Builds tree using depth-first traversal
        """
        stack = [(self.root, 0)]

        while stack:
            current_node, depth = stack.pop()

            if depth <= self.max_depth:
                left, right = self._process_node(current_node)

                if left and right:
                    current_node.left = left
                    current_node.right = right
                    stack.append((right, depth+1))
                    stack.append((left, depth+1))

        return self
```

`_process_node`实际上发生了什么？我们首先随机选择一组特征（如果`self.feature_select`是 1.0，则包括所有特征），然后遍历这些特征，并调用节点的`split_on_feature`方法来找到该特征的最佳分割。然后我们找到在子节点中导致最低 Gini 不纯度的特征，并将其与当前节点的杂质进行比较。如果最佳分割导致杂质降低，我们返回子节点；如果没有，我们返回`None`以表示我们应该停止遍历。

```py
class DecisionTree:
    ...
    def _process_node(
        self,
        node: Node
    ) -> tuple[Node|None, Node|None]:
        """
        Iterates through features, identifies split that minimizes
        Gini impurity in child nodes, and identifies feature whose
        split minimizes Gini impurity the most. Then returns child
        nodes split on that feature.
        """
        # Randomly select features. No randomness if
        # self.feature_select = 1.0 (default).
        features = list(
            np.random.choice(
                self.features,
                int(self.feature_select*len(self.features)),
                replace=False
            )
        )

        # Get Gini impurity for best split for each column
        d = {}
        for col in features:
            feature_info = node.split_on_feature(col)
            if feature_info[0] is not None:
                d[col] = feature_info

        # Select best column to split on
        min_gini = np.inf
        best_feature = None
        for col, tup in d.items():
            if tup[0] < min_gini:
                min_gini = tup[0]
                best_feature = col

        # Only update if the best split reduces Gini impurity
        if min_gini < node.gini:
            # Update node
            node.feature = best_feature
            node.threshold = d[col][1]
            return d[col][2:]

        return None, None
```

上述代码允许我们构建树。现在让我们编写生成预测的代码。我们的`classify`函数只是`_classify`辅助函数的包装，使我们能够对特征向量的数据框（而不是一次一个）生成预测。实际的工作是在`_classify`中完成的，它递归地移动到左子节点或右子节点，具体取决于特征向量与节点阈值的比较。叶节点具有`None`的`feature`和`threshold`属性，因此如果节点的`*pk*`大于 0.5，我们返回标签`1`，否则返回`0`。

```py
class DecisionTree:
    ...
    def classify(self, feature_df: pd.DataFrame) -> list[int]:
        """
        Given a dataframe where each row is a feature vector, traverses
        the tree to generate a predicted label.
        """
        return [
          self._classify(self.root, f) for i, f in feature_df.iterrows()
        ]

    def _classify(self, node: Node, features: pd.Series) -> int:
        """
        Given a vector of features, traverse the node's children until
        a leaf is reached, then return the most frequent class in the
        node. If there are an equal number of positive and negative
        labels, predicts the negative class.
        """
        # Child node
        if node.feature is None or node.threshold is None:
            return int(node.pk > 0.5)

        if features[node.feature] < node.threshold:
            return self._classify(node.left, features)
        return self._classify(node.right, features)
```

### 随机森林

我们已经有了构建决策树分类器所需的一切！到目前为止，最困难的工作已经完成。将我们的分类器扩展到随机森林只需要在引导数据上生成多个树，因为我们已经在`_process_node`中实现了随机特征选择。

因此，让我们创建一个`random_forest.py`文件，其中包含一个`RandomForest`类。和往常一样，我们使用一个 dataframe（`df`）和目标列来实例化这个类，并且像`DecisionTree`类一样，我们有一个`feature_select`和`max_depth`参数。现在实例化还接受一个`n_trees`参数。

```py
import pandas as pd

from .decision_tree import DecisionTree

class RandomForest:
    """
    Forest of decision trees.
    """
    def __init__(
        self,
        df: pd.DataFrame,
        target_col: str,
        n_trees: int = 100,
        feature_select: float = 0.5,
        max_depth: int = 4
    ) -> None:
        self.df = df
        self.target_col = target_col
        self.n_trees = n_trees
        self.feature_select = feature_select
        self.max_depth = max_depth
        self.forest = []
```

训练过程很简单：我们创建`n_trees`个自助 dataframe，为每个 dataframe 实例化一个`DecisionTree`，然后调用`.build_tree`来训练每个决策树。

```py
class RandomForest:
    ...
    def train(self) -> None:
        """
        Fit the forest to self.df
        """
        bootstrap_dfs = [self._bootstrap() for _ in range(self.n_trees)]
        self.forest = [
            DecisionTree(
              bdf,
              self.target_col,
              self.feature_select,
              self.max_depth
            )
            for bdf in bootstrap_dfs
        ]
        self.forest = [tree.build_tree() for tree in self.forest]
        return None

    def _bootstrap(self) -> pd.DataFrame:
        """
        Sample rows from self.df with replacement
        """
        return self.df.sample(len(self.df), replace=True)
```

分类也很简单：我们让森林中的每一棵树对输入的`feature_df`进行分类，然后返回每行的最常见预测标签。我发现将`preds`列表转换为 dataframe 然后取众数是最简单的方法。

```py
class RandomForest
    ...
    def classify(self, feature_df: pd.DataFrame) -> int:
        """
        Classify inputted feature vectors. Each tree in the forest
        generates a predicted label and the most common label for
        each feature vector is returned.
        """
        preds = pd.DataFrame(
          [tree.classify(feature_df) for tree in self.forest]
        )
        # Return most common predicted label
        return list(preds.mode().iloc[0])
```

好了，这就是全部内容！如果我们运行脚本[run.py](https://github.com/mgsosna/ML_projects/blob/master/random_forest/run.py)，我们可以比较我们的`DecisionTree`分类器、`RandomForest`中的平均树、完整的`RandomForest`以及 scikit-learn 的`RandomForestClassifier`的准确性。结果会因数据集、每个森林中的树的数量等因素而有所不同，但我们可以看到，我们单独的决策树的准确性高于森林中的平均树，而且完整的随机森林比单个树强大得多。不出所料，scikit-learn 的准确性最高……但我们并没有做得太差！

```py
Accuracy
 * Single decision tree:   0.61
 * Avg random forest tree: 0.595
 * Full random forest:     0.81
 * Scikit-learn forest:    0.89
```

![图片由 Todd Quackenbush 在 Unsplash 上拍摄](img/c29a9bac7c46ee8cd7cf24e085507605.png)

图片由[Todd Quackenbush](https://unsplash.com/@toddquackenbush?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上拍摄

## 结论

在这篇文章中，我们介绍了机器学习中最为流行和强大的算法之一：随机森林。我们从理论开始，解释了决策树如何使用 Gini 不纯度等指标来识别最佳分割数据集的特征值。然后我们展示了如何通过迭代识别最优分割的特徵来构建树，直到类别被完美分离或达到最大接受深度。我们解释了如何通过数十个决策树、随机特征选择和自助数据集来构建随机森林。最后，我们编写了一些代码来测试这个理论。

如果你渴望更多，有许多迷你项目可以尝试。你可以想象，如果一个特征与目标变量有高度的非线性关系，那么在树中它可以被多次使用。我们在这篇文章中没有涵盖回归，但修改我们的代码以处理连续的目标变量并不需要太多努力。看到 vanilla `DecisionTree`、平均随机森林树和完整森林的预测能力如何随着数据量和列数的增加而分化，将会很有趣。最后，如果有人想要并行化`RandomForest`训练树的过程，请随时提交一个 PR。😜

感谢阅读！Matt

### 1. 决策树训练

这张图是我投入了大量心血的作品。弄清楚如何让曲线（以及圆圈）从一个颜色过渡到另一个颜色有些棘手，但出人意料的是，最难的部分是处理 x 的间距和勾选标记，以保持它们干净地位于圆圈之内，但又不至于过于拥挤。我多次更改这张图的图标和颜色，以至于最终我编写了一个[脚本](https://github.com/mgsosna/python-art/tree/main/color-transition)来生成它。

在我意识到需要从玩具示例（形状分区）和帖子中的主要示例（电子商务）中有一个更清晰的视觉区分之前，我有一段时间是这样的图。

![图片由作者提供](img/d088527933e577b9448d860645e2aa26.png)

图片由作者提供

### 2. 随机森林

您可以通过以下代码亲自看到`sklearn`如何为给定数据集输出相同的决策树。请注意，我们需要指定相同的`random_state`。

```py
import numpy as np
import pandas as pd
from sklearn.tree import DecisionTreeClassifier

# Params
random_state = 42

# Generate data
df = pd.DataFrame(
    {
        'feature_1': np.random.normal(0, 1, 100),
        'feature_2': np.random.normal(1, 1, 100),
        'label': np.random.choice([0, 1], 100)
    }
)

mod1 = DecisionTreeClassifier(random_state=random_state)
mod1.fit(df[['feature_1', 'feature_2']], df['label'])

mod2 = DecisionTreeClassifier(random_state=42)
mod2.fit(df[['feature_1', 'feature_2']], df['label'])

comparison = (mod1.tree_.value == mod2.tree_.value)
print(comparison.all())
# True
```
