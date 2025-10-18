# 袋装法和提升法作为数据科学家最佳朋友的案例

> 原文：[`towardsdatascience.com/a-case-for-bagging-and-boosting-as-data-scientists-best-friends-3acdd74d28e0`](https://towardsdatascience.com/a-case-for-bagging-and-boosting-as-data-scientists-best-friends-3acdd74d28e0)

近年来，我们将诸如维基百科或 Reddit 之类的资源视为理所当然——这些资源依赖于个人贡献者的集体知识，为我们提供*大部分*准确的信息，这有时被称为“群众的智慧”。其理念是，集体的决策可以比任何个人的判断更准确，因为我们每个人可能都有自己的隐含偏见和/或知识不足，导致我们的判断存在一定程度的错误。集体来看，这些错误可能会相互抵消——例如，我们可以补偿某人在某一领域的知识/专业知识不足，而他们会在其他领域补偿我们的不足。将这一理念应用于机器学习，就产生了“集成”方法。

在非常高的层面上，我们训练机器学习模型是为了对未来进行预测。换句话说，我们向模型提供训练数据，希望模型能够对未来做出良好的预测。但如果我们能够训练多个机器学习模型，并且以某种方式汇总它们的预测意见呢？事实证明，这可以是一个非常有效的方法，在业界得到了广泛的应用。

在这篇帖子中，我们将探讨最常用的集成方法，即袋装法和提升法，并通过一些示例来学习它们在实际中的应用。然后我们将讨论其他更高级的集成方法。

集成方法可用于各种机器学习方法，对于这篇帖子，我选择决策树作为我们的模型选择，原因有以下几点：

1.  **实用性：** 决策树在业界得到了广泛的应用。

1.  **可理解性：** 决策树易于理解，因为我们可以可视化它们并观察它们的工作方式。

1.  **错误处理：** 决策树很容易过拟合，这有助于我们演示如何解决和改进模型，一旦出现此类错误。

在深入细节之前，让我用一个表格总结一下今天我们将要涵盖的内容，你可以将其保存并用于未来的参考。我的建议是保存这个表格，并在你考虑为特定任务使用袋装法和/或提升法时使用它。

![集成方法比较表](img/431298da7843724d39d2836cfe49244d.png)

集成方法比较表

在介绍完毕后，让我们首先从袋装法开始。

* * *

## 1. 袋装法

我们将要介绍的第一项技术被称为袋装法，简称 Bootstrap Aggregating。它是一种集成技术，在不同的数据子集上训练多个模型，然后汇总它们的预测。一般来说，袋装法包括以下三个步骤：

1.  **自助采样：** 创建原始数据集的多个子集，通常通过有放回的抽样来完成。有放回的抽样意味着一旦从原始数据集中随机收集了一个样本（即子集），该样本在抽取下一个样本之前被放回数据集中。换句话说，这些子集可以具有重叠的数据。这种抽样类型被称为“自助”，因为它是有放回的。

1.  **模型训练：** 在每个子集上训练一个基础模型，例如决策树。

1.  **聚合：** 结合所有模型的预测。这可以通过分类中的多数投票、回归中的平均或其他方法来完成。

现在我们已经理解了如何进行 Bagging，让我们谈谈我们可以从这个技术中期待的好处。

* * *

### 1.1\. Bagging – 好处

通过上述解释，我们现在已经理解了什么是 Bagging，但为什么我们会使用 Bagging 呢？Bagging 提供了以下好处：

1.  **提高准确率：** 单个模型可能会出错，但当我们结合它们时，它们的预测往往会纠正彼此的错误。

1.  **减少方差：** 由于我们在数据的不同子集上训练了多个模型，并平均它们的预测（或在分类中采用多数投票），Bagging 减少了单个模型对其特定子集过拟合的影响，从而减少了方差。这导致了一个比单个模型泛化能力更好的整体系统。

1.  **效率：** 由于 Bagging 中的每个单独模型都是独立地在不同的自助样本（即数据子集）上训练的，因此训练过程可以并行化，从而在计算上更有效率。

* * *

### 1.2\. Bagging – 实现方法

现在我们已经理解了什么是 Bagging，让我们通过一个简单的示例来实现，以比较它如何提高我们的训练过程性能。为了做到这一点，我们将为这个练习训练三个单独的模型（下面将进一步解释）并通过计算准确率来比较它们的性能。准确率衡量模型在所有预测中正确预测的比例。计算方法如下：

![](img/75bf83663e7e1264fb8ae4d410f10b3e.png)

机器学习模型的评估是所有机器学习实践者的基础知识，但超出了本文的范围。如果你对学习更多关于评估以及用于评估机器学习系统的各种指标感兴趣，请参考以下文章，其中有一个专门针对模型评估的部分。

> [**机器学习基础：我在数据科学家面试中寻找的内容**](https://towardsdatascience.com/machine-learning-basics-i-look-for-in-data-scientist-interviews-a6ff25be38c9)

为了更好地理解实现和我们将要使用的模型，我将将其分解为以下四个步骤：

1.  **数据集：** 首先，我们为二元分类练习创建一个合成数据集。它被称为二元，意味着只有两个类别（例如，0 或 1）。然后我们将数据集分解为训练集和测试集。训练集用于训练模型，测试集将用于评估训练后的模型。

1.  **单个决策树：** 这将是我们的基准。我们首先训练一个单个决策树，看看单个决策树的表现。然后我们将创建更复杂的模型，并将它们的性能与单个决策树进行比较。

1.  **袋装分类器：** 在这一步中，我们创建一个袋装分类器并计算其性能。根据我们迄今为止的讨论，我们预计这会比单个分类器表现更好。让我们拭目以待！

1.  **随机森林分类器：** 我还想要在这里加入一个随机森林分类器以供比较，这是一种特定的袋装策略，旨在降低过拟合的可能性。

让我们实现代码并查看结果！

```py
# import libraries
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import BaggingClassifier, RandomForestClassifier
from sklearn.metrics import accuracy_score

# step 1: create a synthetic dataset
X, y = make_classification(n_samples=1000, n_features=20, n_informative=15, n_redundant=5, random_state=1234)

# split dataset into train and test sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.25, random_state=1234)

# step 2: a single decision tree
# initialize a decision tree classifier (dtc)
dt_clf = DecisionTreeClassifier(random_state=1234)

# train the dtc
dt_clf.fit(X_train, y_train)

# predict using trained dtc
y_pred_dt = dt_clf.predict(X_test)

# evaluate using accuracy
accuracy_dt = accuracy_score(y_test, y_pred_dt)
print(f"Decision Tree Accuracy: {accuracy_dt * 100:.2f}%")

# step 3: a bagging classifier
# initialize a bagging classifier
bagging_clf = BaggingClassifier(estimator=DecisionTreeClassifier(), n_estimators=100, random_state=1234)

# train
bagging_clf.fit(X_train, y_train)

# predict
y_pred_bagging = bagging_clf.predict(X_test)

# evaluate
accuracy_bagging = accuracy_score(y_test, y_pred_bagging)
print(f"Bagging Classifier Accuracy: {accuracy_bagging * 100:.2f}%")

# step 4: a random forest classifier
# initialize a random forest classifier
rf_clf = RandomForestClassifier(n_estimators=100, random_state=1234)

# train
rf_clf.fit(X_train, y_train)

# predict
y_pred_rf = rf_clf.predict(X_test)

# evaluate
accuracy_rf = accuracy_score(y_test, y_pred_rf)
print(f"Random Forest Classifier Accuracy: {accuracy_rf * 100:.2f}%")
```

结果：

![结果比较](img/cdc14f5c2eeb9fcee8a45a7cf1c64d59.png)

结果比较

如我们在结果中看到的那样，单个决策树准确率为 84.0%。引入袋装法后，准确率提高到了 92.4%，这是一个相当大的提升。随机森林也表现得很出色，准确率为 92.0%，但不如袋装分类器好。正如预期的那样，我们看到使用袋装策略可以显著提高训练模型的性能。

这就涵盖了袋装法的介绍。接下来，我们将讨论提升法！

* * *

## 2. 提升法

提升法是另一种集成技术，通过迭代地提高模型性能，将弱学习器（即模型）转换为强学习器。如您所回忆的，袋装法侧重于结合模型的预测，但与袋装法不同，提升法侧重于纠正先前模型所犯的错误，使得后续的每个模型都能从先前的错误中学习。

提升法通常通过以下步骤进行：

1.  **顺序训练：** 模型按顺序依次训练，其中每个新模型的目标是纠正先前模型所犯的错误。这是袋装法和提升法之间的主要区别。如您所回忆的，在袋装法中，不同模型的训练可以并行进行，而在提升法中，训练是顺序进行的。

1.  **针对性改进：** 在训练过程中，对先前被错误分类的数据点分配更多的权重，迫使新模型更多地关注更困难的情况。这一步骤有望导致“提升”或性能改进，这就是为什么这种技术被称为提升法。

1.  **聚合：** 一旦我们完成了顺序训练和针对性的改进，所有模型的预测结果将被结合，通常根据每个模型的性能分配权重。这种加权的组合有助于形成一个更强的整体预测。

我们现在从概念上理解了提升是什么，接下来让我们看看提升的一些好处。

* * *

### 2.1. 提升算法 – 好处

与我们讨论的袋装法类似，在本节中我们将讨论使用提升技术的一些好处。

1.  **提高准确性**：提升是一种提高预测准确性的技术，因为每个学习器都专注于纠正前一个学习器的错误，从而实现高度准确的预测。

1.  **减少偏差**：提升算法通过迭代改进早期模型的预测来减少偏差。请注意，袋装法擅长减少方差（即过拟合），而提升法更适合减少偏差（即欠拟合）。

1.  **处理异常值**：提升算法自然地给予困难或被错误分类的样本更多的权重，使模型能够额外关注异常值，因此这种技术通常在处理异常值方面非常好。

1.  **通用性**：提升算法可以用于回归和分类任务，使其成为机器学习实践者的多功能工具。

现在我们已经理解了提升是什么以及使用该技术的优点，接下来让我们讨论一些提升算法。

* * *

### 2.2. 提升算法 – 算法

可用的提升算法有很多，在本节中我们将介绍一些最常用的算法。

1.  **AdaBoost**：代表自适应提升，它首先在原始数据集上训练一个弱学习器，并最初分配给训练数据相同的权重。然后它重复迭代，增加被错误分类的样本的权重，结果下一个学习器主要关注被错误分类的、可能更难处理的样本。这个过程持续进行，最终预测是所有弱学习器的加权组合。这种方法与我们一般描述的提升法非常相似，并且是提升思想的相对简单实现，这使得它成为我们的一个良好起点。接下来的方法将更加复杂。

1.  **梯度提升**：与自适应提升类似，也是一种迭代方法，但这种方法通过优化损失函数来构建模型。损失函数可以是回归中的均方误差或分类问题中的对数损失。每个顺序学习器被训练直接最小化误差，与自适应提升不同，后者专注于调整样本权重。

1.  **XGBoost：** 这可能是我最喜欢的提升算法，我有一篇完整的文章专注于这个主题（以下链接），但让我们在这里提供一个高级概述。XGBoost 代表极端梯度提升。正如其名所示，这也是一种梯度提升方法，但它增加了正则化以更好地管理过拟合，这使得它成为一个强大的算法。XGBoost 还支持并行化，这可以缩短训练时间，并且很好地处理数据集中的缺失值。所有这些积极的属性，使得 XGBoost 在处理各种问题时成为一个强大的工具。以下文章更详细地介绍了 XGBoost 及其实现。

> [**XGBoost：简介、逐步实现和性能比较**](https://towardsdatascience.com/xgboost-intro-step-by-step-implementation-and-performance-comparison-6018dfa212f3)

**4. LightGBM：** 代表 Light Gradient Boosting Machine，它在决策树中按叶分割，而不是按层分割。让我解释一下这意味着什么。每个决策树从一个节点开始，然后通过分支将其分割成下一层的节点。所以分支将节点连接到其下一层的节点。例如，如果我们想将一个节点分割成两个类别，那么将有两个分支，将第一个节点连接到下一层的节点。在传统方法中，树按层增长，这意味着一旦我们到达一个层的新节点集，这些节点就会分割成该层存在的分支数。但在 LightGBM 的情况下，它不会在每个层上分割所有节点。因此，LightGBM 对于大数据集来说更加高效。让我通过一个例子来可视化这一点，这样我们就可以更容易地理解它。

对于这个例子，你不需要遵循代码，但我将包括我用来生成树的代码。我们将运行代码，然后解释 LightGBM 和传统方法之间的差异。

```py
# import libraries
import matplotlib.pyplot as plt
import networkx as nx
import heapq

# function to create tree structure
def create_tree_structure(levels, leaf_wise=False):

    G = nx.DiGraph()
    G.add_node("Root")
    G.nodes["Root"]["split"] = False
    node_count = 1

    if not leaf_wise:
        # level-wise growth
        current_level_nodes = ["Root"]
        for level in range(levels):
            next_level_nodes = []
            for node in current_level_nodes:
                left_child = f"N{node_count}"
                node_count += 1
                right_child = f"N{node_count}"
                node_count += 1
                G.add_edge(node, left_child)
                G.add_edge(node, right_child)
                G.nodes[node]["split"] = True  # mark this node as split
                G.nodes[left_child]["split"] = False
                G.nodes[right_child]["split"] = False
                next_level_nodes.extend([left_child, right_child])
            current_level_nodes = next_level_nodes
    else:
        # leaf-wise growth
        G.nodes["Root"]["split"] = False
        max_splits = levels
        splits = 0

        # heap to select the leaf with the highest gain
        # heap elements are (-gain, depth, node_id)
        heap = [(-100, 0, "Root")]
        while splits < max_splits and heap:
            neg_gain, depth, node = heapq.heappop(heap)
            if depth >= levels:
                continue
            left_child = f"N{node_count}"
            node_count += 1
            right_child = f"N{node_count}"
            node_count += 1
            G.add_edge(node, left_child)
            G.add_edge(node, right_child)
            G.nodes[node]["split"] = True
            G.nodes[left_child]["split"] = False
            G.nodes[right_child]["split"] = False
            # assign arbitrary and decreasing gains to the new leaves
            new_gain = neg_gain + 10  # decrease gain for deeper nodes
            heapq.heappush(heap, (new_gain, depth + 1, left_child))
            heapq.heappush(heap, (new_gain + 1, depth + 1, right_child))
            splits += 1
    return G

# visualizing function
def plot_tree(tree, title, ax):
    pos = nx.nx_agraph.graphviz_layout(tree, prog="dot")
    nx.draw(tree, pos, with_labels=True, arrows=False, node_size=2000, ax=ax)
    nx.draw_networkx_nodes(
        tree, pos, 
        nodelist=[n for n in tree.nodes if tree.nodes[n].get("split", False)],
        node_color="red", ax=ax)
    ax.set_title(title)

levels = 4
tree_level_wise = create_tree_structure(levels, leaf_wise=False)
tree_leaf_wise = create_tree_structure(levels, leaf_wise=True)

# plot
fig, axs = plt.subplots(1, 2, figsize=(15, 10))
plot_tree(tree_level_wise, "Level-wise Tree Growth (Traditional)", axs[0])
plot_tree(tree_leaf_wise, "Leaf-wise Tree Growth (LightGBM)", axs[1])
plt.tight_layout()
plt.show()
```

结果：

![决策树中按层与按叶的树增长](img/5c50720b4a932f5e75022ed6a4752128.png)

决策树中按层与按叶的树增长

如上图所示，LightGBM 方法仅分割某些节点（图中带有红色圆点的节点），算法预期这些节点具有最高的错误减少潜力，因此这使得它比传统方法更加高效。

让我们再介绍一种提升算法，然后我们将进入实现的部分。

**5. CatBoost：** 如你所猜到的，CatBoost 针对分类特征进行了优化，因此名字中有“Cat”，无需进行大量的预处理和数据清洗。它有一些内部优化，例如有序提升，这有助于减少过拟合，被认为是更高效的提升算法之一。

现在我们对一些提升算法有了更多的了解，我们将实现并比较这些模型的性能，以在实践中学习它们。

* * *

### 2.3. Boosting – 实现

在这部分，我们将把到目前为止所学的关于 boosting 的知识应用到测试中。为此，我们将使用通过[scikit-learn 库](https://scikit-learn.org/1.5/modules/generated/sklearn.datasets.load_breast_cancer.html)公开可用的乳腺癌数据集，该数据集来自加州大学欧文分校的机器学习存储库，可在[CC BY 4.0 许可](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)下获得。这是一个二元分类数据集，常用于演示各种分类算法的实现和性能。

我选择了一个没有使用 bagging 或 boosting 的决策树作为基线，然后是两种 boosting 算法，即 AdaBoost 和梯度提升，然后我将结果与随机森林进行比较，随机森林是一种 bagging 算法。我们首先加载数据，训练我们的模型，然后使用准确率和曲线下面积这两个评估指标来比较它们的性能。我们在之前的帖子中定义了准确率，即正确预测的观测值与数据集中总观测值的比率，那么让我们定义一下曲线下面积是什么。曲线下面积（AUC-ROC）表示模型区分正负类的能力。AUC-ROC 为 0.5 表示正负类之间没有区分能力——换句话说，模型在正负类之间的选择上并不比随机选择更好。大于 0.5 的值表示两个类别之间存在某种区分能力，而 1 表示完美的区分能力。简而言之，更高的 AUC-ROC 表示更好的模型性能。

现在我们知道了过程，并且熟悉了评估指标，让我们来实现并查看结果。

```py
# import libraries
import pandas as pd
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score, roc_auc_score
from sklearn.preprocessing import StandardScaler
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import AdaBoostClassifier, GradientBoostingClassifier, RandomForestClassifier
import warnings

warnings.filterwarnings("ignore")

# load the dataset
data = load_breast_cancer()
X = pd.DataFrame(data.data, columns=data.feature_names)
y = data.target

# feature scaling
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# train-test split
X_train, X_test, y_train, y_test = train_test_split(
    X_scaled, y, test_size=0.2, random_state=1234, stratify=y
)

# initialize models
# decision tree
dt_clf = DecisionTreeClassifier(random_state=1234)

# adaboost
ada_clf = AdaBoostClassifier(
    estimator=DecisionTreeClassifier(max_depth=1),
    n_estimators=50,
    learning_rate=1.0,
    random_state=1234,
)

# gradient boosting
gb_clf = GradientBoostingClassifier(
    n_estimators=100, learning_rate=0.1, max_depth=3, random_state=1234
)

# random forest
rf_clf = RandomForestClassifier(
    n_estimators=100, max_depth=None, random_state=1234
)

# train
dt_clf.fit(X_train, y_train)
ada_clf.fit(X_train, y_train)
gb_clf.fit(X_train, y_train)
rf_clf.fit(X_train, y_train)

# predict
y_pred_dt = dt_clf.predict(X_test)
y_proba_dt = dt_clf.predict_proba(X_test)[:, 1]

y_pred_ada = ada_clf.predict(X_test)
y_proba_ada = ada_clf.predict_proba(X_test)[:, 1]

y_pred_gb = gb_clf.predict(X_test)
y_proba_gb = gb_clf.predict_proba(X_test)[:, 1]

y_pred_rf = rf_clf.predict(X_test)
y_proba_rf = rf_clf.predict_proba(X_test)[:, 1]

# evaluate
results = pd.DataFrame(
    {
        "Algorithm": [
            "Decision Tree",
            "AdaBoost",
            "Gradient Boosting",
            "Random Forest",
        ],
        "Accuracy": [
            round(accuracy_score(y_test, y_pred_dt), 4),
            round(accuracy_score(y_test, y_pred_ada), 4),
            round(accuracy_score(y_test, y_pred_gb), 4),
            round(accuracy_score(y_test, y_pred_rf), 4),
        ],
        "ROC AUC": [
            round(roc_auc_score(y_test, y_proba_dt), 4),
            round(roc_auc_score(y_test, y_proba_ada), 4),
            round(roc_auc_score(y_test, y_proba_gb), 4),
            round(roc_auc_score(y_test, y_proba_rf), 4),
        ],
    }
)

print(results)
```

结果：

![结果比较](img/083ec01617d4f1f631e74965fe50ccfd.png)

结果比较

让我们讨论一下结果。虽然决策树简单且性能合理，准确率为 96.5%，ROC AUC 为 96.7，但总体上它被其他集成方法超越，尽管它的准确率高于 AdaBoost。AdaBoost 表现良好，尤其是在 ROC AUC（99.5%）方面，但它的准确率（95.6%）略低于其他方法。梯度提升是整体性能最好的模型，准确率最高（97.4%），ROC AUC 为 99.9%。随机森林在 ROC AUC（99.9%）方面略优于梯度提升，但准确率略低（96.5%）。

* * *

## 结论

在这篇帖子中，我们讨论了两种最常用的集成方法：bagging 和 boosting。我们讨论了如何通过组合较小的或较弱的模型来创建更强大的系统，从而提高整体性能。然后我们实现了这些 bagging 和 boosting 方法，并比较了它们的性能。

* * *

## 感谢阅读！

如果你觉得这篇帖子有帮助，请[在 Medium 上关注我](https://towardsdatascience.com/@fmnobar)并[订阅](https://towardsdatascience.com/@fmnobar/subscribe)，以接收我的最新帖子！

（除非另有说明，所有图片均为作者所有。）
