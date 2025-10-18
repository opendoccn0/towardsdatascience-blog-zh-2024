# 使用信用卡欺诈数据实现模型可解释性

> 原文：[`towardsdatascience.com/model-interpretability-using-credit-card-fraud-data-f219ff7ec89d`](https://towardsdatascience.com/model-interpretability-using-credit-card-fraud-data-f219ff7ec89d)

最近，我偶然发现了一本在线书籍，介绍了可以用于机器学习模型可解释性的不同工具([`christophm.github.io/interpretable-ml-book/`](https://christophm.github.io/interpretable-ml-book/))。机器学习模型不应是黑盒且可以解释的想法让我着迷，我决定深入研究这个话题。以前，当我开始一个新的机器学习项目时，我会遵循相同的程序：识别问题、熟悉数据集、特征工程、选择模型、训练/测试和超参数调整，以及结果分析。然而，我没有意识到我遗漏了最关键的一步：模型可解释性。

### 什么是模型可解释性？

模型可解释性是一个解释黑盒（模型）如何工作以及如何做出预测的过程。让我们想象一个场景，一个人申请了信用卡贷款，但被拒绝，因为模型做出了负面预测。任何人都想知道为什么会被拒绝，以及他们可以改变什么以便决策结果为正面，而银行员工所能做的就是指向一个机器学习模型并说“它就是这样说的”！这不是一个好的场景，因为它看起来银行对其产品没有控制权，这损害了银行的声誉。如果银行员工能向客户解释影响决策的具体数据特征及其影响，那就好多了。这就是模型可解释性发挥作用的地方：它不仅可以解释哪些特征最重要，还可以指出它们对模型决策的影响程度。

有不同的工具可以用于模型可解释性，你可以在之前提到的[在线书籍](https://christophm.github.io/interpretable-ml-book/)中找到每个工具的详细描述，但总的来说，这些技术可以分为两大类：全局和局部。全局技术试图解释特征如何作为模型内部所有数据点的组合行为，而局部则关注特定的样本，并指导你了解特定特征如何影响模型的决策。根据我的经验，全局方法只简要地贡献了每个特征的行为，而局部方法帮助你更多地关注特定的例子，例如假阳性或真阴性例子，并了解哪些特征对模型的预测影响更大。这是一个有用的工具，可能帮助你专注于影响决策最大的特征，而不是盲目地改变预处理技术。

* * *

## 信用卡欺诈检测

为了展示模型可解释性方法的能力，我决定使用来自[Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud/data)的一个简单数据集，该数据集包含交易数据、其特征以及交易是否为欺诈的信息。

### 熟悉数据集

该数据集包含关于 2023 年 9 月进行的信用卡交易的信息。大约有 28 万笔交易和 32 个特征。就特征而言，数据集本身相当小。不幸的是，特征名称没有提供任何有意义的 信息（例如 V1 或 V14*）。

在检查了空值（没有空值）并大致查看数据集后，我们可以查看相关性矩阵以及我们的特征是否高度相关（见下图）。我们可以看到“时间”和“金额”与一些特征有负相关，然而，大多数特征之间根本不相关。在我看来，不需要降维，因为我们没有那么多特征，而且大多数特征之间不相关。

![相关性矩阵](img/2835d348d4f502c205c6dd2723c011a2.png)

相关性矩阵

接下来，我们可以更详细地查看特征并绘制它们的分布（我发现这是最佳的可视化方法，可以直观地看到我们有什么数据以及是否存在任何异常值）。以下是某些特征的分布图。在这个数据集中，我没有发现极端的异常值，对特征本身可以做的唯一改变是将“时间”特征（以秒为单位）转换为“小时”特征。

![特征分布](img/ac233cbbecbf4b101747541afe31bc69.png)

特征分布

只有 492 笔交易被识别为欺诈，这使得数据集高度不平衡。我尝试通过降采样、升采样和 SMOTE 来改变分布，但没有任何方法能提高模型的性能。

![类变量分布](img/715df57336a3181f3caaae3d67ce992d.png)

类变量分布

### 预处理

对于预处理，我使用 sklearn 管道。由于所有特征都是数值型的，我将对所有特征应用 SimpleImputer 和 StandardScaler。LabelBinarizer 用于标记类数据，但在我们的情况下不需要，因为目标已经编码。除此之外，没有其他预处理步骤。

### 模型选择和训练

我不会过多地详细介绍对不同模型（如 RandomForest、LogisticRegression、SVM、KNN 等）的实验，因为这不是本文的目的，只是想提一下我尝试了使用不同的模型和超参数进行实验，并且（不出所料）XGBoost 表现出了最佳结果。还有 LightGBM，它使用更少的处理能力就能产生与 XGBoost 相似甚至更好的结果，但为了简单起见，我决定使用 XGBoost。

我使用的是*GridSearchCV*函数，它执行 k 折交叉验证（意味着数据被分为*k*个子集或“折”，它使用*k-1*折进行训练，剩余的用于验证）。作为我的评分指标，我决定使用 F2 分数，与 F1 分数相比，它更重视召回率，因为在我们这个案例中，召回率比精确率更重要。我不只是使用召回率作为指标，因为我不想完全忽略精确率，也不想在忽略精确率的情况下最大化召回率（尽管我设法将召回率提高到 0.94，然而精确率下降到 0.18）。在我们的案例中，ROC 曲线可能不是最好的指标，因为对于信用卡欺诈检测问题，除了数据集不平衡之外，TP 比 FP（意味着如果我们标记 100 笔交易为欺诈，我们不会介意其中有一部分被错误标记）更重要。

```py
from sklearn.metrics import fbeta_score, make_scorer
from sklearn.model_selection import GridSearchCV
from xgboost import XGBClassifier
```

```py
# Define the model
model = XGBClassifier(use_label_encoder=False)
```

```py
# Define the parameters to search
param_grid = {
    'n_estimators': [50, 100, 200],
    'max_depth': [2, 4, 6],
    'learning_rate': [0.01, 0.1, 0.2]
}
```

```py
# Define a custom scorer
f2_scorer = make_scorer(fbeta_score, beta=2)
```

```py
# Define the grid search
grid_search = GridSearchCV(model, param_grid, cv=5, scoring=f2_scorer, verbose=2)
```

```py
# Fit the grid search
grid_search.fit(X_train, y_train)
```

```py
# Get the best parameters
best_params = grid_search.best_params_
```

```py
print('Best parameters:', best_params)
```

在获得 XGBoost 模型的最佳参数后，我们可以得到一个混淆矩阵，并查看最终的召回率和精确率。我们可以看到有几个样本被错误地标记为欺诈（假阳性：4）以及更多被遗漏的欺诈交易（真阴性：7）。

![混淆矩阵](img/6a299a2c255cab2ab0daba79fbc68314.png)

混淆矩阵

这里我们来到了第一个模型可解释性部分，这可以在不使用任何其他库的情况下完成。我们可以使用以下代码直接从 XGBoost 模型中绘制特征重要性：

```py
# Get feature importance
feature_importance = best_model.feature_importances_
```

```py
# Print feature importance
for i, score in enumerate(feature_importance):
    print(f'Feature: {i}, Importance: {score}')
```

```py
# Plot feature importance
xgb.plot_importance(best_model)
plt.show()
```

![特征重要性](img/b2642fe973701df979f93975212a9222.png)

特征重要性

特征 V4 和 V14 是模型中最重要的两个特征。然而，除了知道哪些特征对模型来说是最重要和最不重要的之外，我们无法用这些信息做太多。我们可以回到预处理步骤，尝试移除最不重要的特征或为最重要的特征使用不同的预处理技术，但这将主要依赖于猜测。我们不知道特征*V4 和 V14*是否是影响 FP 或 TN 样本最多的那些，也不知道模型是否能够看到特征之间的任何隐藏相关性。这就是模型可解释性工具发挥作用的地方。

## 本地方法

有两种主要的方法用于模型可解释性：局部和全局。全局方法描述了特征如何对模型结果做出贡献以及它们对决策的影响程度。局部方法专注于特定样本，并解释模型为何做出特定决策。我想要从描述局部方法而不是全局方法开始，因为我发现它更有趣，并帮助你从不同的角度看待特征。

### SHAP

SHAP（SHapley Additive exPlanations）方法通过计算每个特征对预测的贡献来解释单个预测。它计算 [Shapley 值](https://christophm.github.io/interpretable-ml-book/shapley.html)，这是来自合作博弈论的一个概念，它根据每个玩家对总收益的贡献分配贡献。在机器学习模型的情况下，“玩家”指的是一个特征或一组特征（例如，在计算机视觉问题中）。

为了计算 Shapley 值，SHAP 考虑了所有可能的特征组合。对于每个特征，它计算在这些组合中，有和没有该特征时模型预测的差异。例如，如果你有特征 A、B 和 C，它会考虑 A、AB、AC 和 ABC。一个特征的 SHAP 值是这些边际贡献在包含该特征的子集上的平均值，这些值可以是负的或正的。要在 Python 中使用 SHAP，我们可以导入库并使用以下代码计算 Shapley 值。我们只需要提供模型和特征（X_test），而不需要真实值（y_true），因为 SHAP 的目标不是评估预测是否正确，而是评估特征对最终模型预测的贡献。

```py
import shap
```

```py
# create SHAP explainer
explainer = shap.Explainer(best_model, X_test)
# Calcualte SHAP values
shap_values = explainer(X_test)
```

SHAP 值计算步骤可能需要一些时间，这取决于你的数据集有多大。完成后，你会得到一个大小为 [n_samples, n_features] 的数组（如果你有一个多类分类问题，形状将是 [n_samples, n_features, n_class]，并且对于每个代码，你需要包括你想要绘制的类别，即 [0, :, 1]）。SHAP 库有很多不同的函数可以用于模型可解释性，但我只会集中讨论我认为最有用的那些。第一个是一个“瀑布”函数，它显示了每个特征贡献了多少。

```py
shap.plots.waterfall(shap_values[0, :], max_display=5)
```

![SHAP 瀑布图用于非欺诈预测](img/6252d655d4dcb49474e3875f07722ece.png)

SHAP 瀑布图用于非欺诈预测

首先，我们需要了解如何阅读这个图表。y 轴是你数据集中的特征列表。你可以通过更改 _max*display* 参数来扩展它。y 轴上的每个特征都有一个值（例如，0.899 = V4），这是 X_test 中的实际值。x 轴显示了每个特征对模型输出的影响。红色值增加预测，而蓝色值减少预测。

要阅读这个图表，你需要从基础值开始，这个基础值是 E[f(X)] = -12.138（如果我们应用 sigmoid 函数，它大约是 0.000006）。基础值（或期望值）是在没有特征的情况下，模型在整个训练数据集上的平均预测值。这个值对所有样本都是相同的（如果你有一个二元分类问题）。所以在我们这个例子中，因为我们有更多的负预测值，基础值在 sigmoid 函数之后会更接近 0。然后，你加上/减去每个特征的 Shapley 值，最终值（f(x)）就是实际的预测值。从上面的图表中我们可以看到，特征 V4 对预测的贡献最大，它使预测更接近欺诈，而当特征"Amount"负向贡献时，意味着"Amount"中的值使模型决策更接近非欺诈。

让我们来看另一个例子，模型预测一笔交易是欺诈。在下面的图表中，你可以看到基础值保持不变，但最终预测值比之前大得多（f(x) = 4.107 或 0.98），这表明模型非常确信这笔交易是欺诈的。幸运的是，SHAP 值让我们理解了模型为什么会做出这样的决定。特征 V14 的幅度比之前的例子大得多，我们可以看到特征值是-9.81，而之前是 0.19。这个例子表明，如果特征 V14 的值远低于平均 V14 值，模型最有可能预测交易是欺诈的。我们还可以清楚地看到其他哪些特征对最终预测有贡献，无论是正向还是负向。例如，特征 V20 负向贡献，这意味着这个特征的值与非欺诈交易相似。

![非欺诈预测的 SHAP 瀑布图](img/199cf7597a303eaa89b6ccd0eaacf6ad.png)

非欺诈预测的 SHAP 瀑布图

我们也可以将这些函数合并到单个 y 轴中，并使用下面的函数绘制这些幅度的通用表示。

```py
shap.plots.force(shap_values[27671, :])
```

![单个图表中的 SHAP 幅度](img/06359e40267154ec7a048534ab2fb752.png)

单个图表中的 SHAP 幅度

这种表示方式更容易阅读，有助于可视化每个特征对最终预测的贡献程度。你还可以传递 link="logit"参数来查看每个特征的实际值。

![单个图表中的 SHAP 幅度（使用实际特征值）](img/8b2a9aaef2a7e1dbceee5f1520897026.png)

单个图表中的 SHAP 幅度（使用实际特征值）

我们还可以进行全局分析，并绘制所有样本中特定特征的均值。这个图表表示特征重要性，应该与我们的先前特征重要性计算相似。

```py
shap.plots.bar(shap_values[:, :])
```

![SHAP 特征重要性](img/67b5446cbe5466c2d8b587958d64515d.png)

SHAP 特征重要性

我们还可以绘制一个总结图，它显示了特征分布、其值（高/低）及其幅度。y 轴表示按平均绝对 SHAP 值排名的特征（从上面的图中）。x 轴表示 SHAP 值。给定特征的正值将模型的预测推向正在检查的标签（标签=1）。相反，负值推向相反的类别（标签=0）。基本上，如果我们有两个不同的值组（红色/蓝色），这意味着这个特征可能是模型决策过程中交易是否欺诈的一个很好的表示。例如，我们可以看到，如果特征 V14 值低，其 SHAP 值或幅度会很高，导致模型预测交易为欺诈。另一方面，如果值高，则对模型来说，这是一个指示，表明交易很可能不是欺诈。

```py
shap.summary_plot(shap_values[:,:], X_test)
```

![SHAP 值对模型输出的影响](img/7987eb42bc0f75d553c79e4398b10fd7.png)

SHAP 值对模型输出的影响

接下来，我们可以使用依赖关系图，它表示两个特征之间的依赖关系。在下面的例子中，我使用自动检测，函数将决定哪个特征与指定特征（V14）高度相关，但你可以自己决定第二个特征。在下面的图中，我们可以看到，当特征 V14 低于-5（x 轴）时，其 SHAP 值或幅度急剧增加（y 轴），这有助于最终预测产生积极贡献。每个点的颜色（红色/蓝色）表示另一个特征（在这种情况下为 V4）的 SHAP 值。我们可以看到，当特征 V14 对最终预测产生最大积极贡献时，特征 V4 也会产生积极贡献。

```py
shap.dependence_plot('V14', shap_values.values[:, :], X_test, interaction_index='auto')
```

![SHAP 依赖图，展示 V14-V4 特征](img/a0911acc5379ad3c30f28564ed73624e.png)

SHAP 依赖图，展示 V14-V4 特征

我们可以绘制另一个特征（V14 – V7）的依赖关系图，我们可以看到，只有当 V14 特征值在约-7 和 3 之间时，特征 V7 才会产生正贡献，否则，它将产生负贡献。

![SHAP 依赖图，展示 V14-V7 特征](img/32e257c4056c4628fd23c5ae9e28db46.png)

SHAP 依赖图，展示 V14-V7 特征

然而，我喜欢绘制每个特征值在 SHAP 值上的分布图，并突出显示每个类别所属的类别。我们可以看到，当特征 V14 的值低于-5 时，大多数交易可以被标记为欺诈，只有少数例外。我们还可以看到，对于模型来说，如果值低于-2，它将始终对最终预测产生积极影响，使其更接近预测为欺诈。

![特征 V14 在 SHAP 值上的分布图，并突出显示目标](img/2816d591549ba0027916d7689016e06a.png)

特征 V14 在 SHAP 值上的分布图，并突出显示目标

如果你想在同一张图中看到不同样本的 SHAP 值，最佳方法是使用热力图功能。你将能够看到每个实例（x 轴）及其 SHAP 值（y 轴），以及它是正数还是负数（红色/蓝色）。例如，我们可以看到有几个实例的 V4（10–15）SHAP 值非常高，或者相对较低的 SHAP 值（21–65）。我们总是可以回到原始数据集，并更详细地查看这些样本。

```py
shap.plots.heatmap(shap_values[0:100, :])
```

![SHAP 值热力图](img/d618bdc37d78baf4a25294e5cf9bde0b.png)

SHAP 值热力图

### LIME

下一个局部方法是 LIME（局部可解释模型无关解释）。LIME 可以用于任何模型，因为它将模型视为黑盒。LIME 不是考虑整个数据集，而是通过进行轻微的更改来创建实例的变体。它通过改变单个数据实例来计算权重，这会调整其特征值并监控对输出的影响。然后，这些样本通过黑盒模型进行预测，LIME 为与原始实例更相似的样本分配更高的权重。使用这些加权样本，LIME 训练一个可解释的模型，如线性回归或决策树，以近似黑盒模型在局部的行为。这个模型有助于理解特征如何影响特定实例的预测。

```py
# Import the LimeTabularExplainer module
from lime.lime_tabular import LimeTabularExplainer
```

```py
# Get the class names
class_names = ['Not fraud', 'Fraud']
```

```py
# Get the feature names
feature_names = list(X_train.columns)
```

```py
# Fit the Explainer on the training data set using the LimeTabularExplainer
explainer = LimeTabularExplainer(X_train.values, feature_names=feature_names,
                                 class_names=class_names, 
                                 mode = 'classification') # classification or regression
```

```py
exp = explainer.explain_instance(X_test.iloc[0], best_model.predict_proba, num_features=30)
exp.show_in_notebook(show_table=True)
```

![LIME 输出](img/8d629ec544a81cd534a8be4341209cc1.png)

LIME 输出

LIME 图表有三个主要部分。第一个部分（左侧）显示了一个条形图，其中包含正在预测的类别及其概率。中间部分表示影响模型预测的每个特征的阈值。例如，V4 > 0.52 表示特征 V4 大于 0.52 影响预测。在右侧，你可以看到具有实际值的特征列表。颜色表示特征是否更多地向欺诈类别（橙色）贡献，或者不是（蓝色）。特征旁边的值显示特征的权重，值越高，对预测的影响就越大。

### 单个条件期望 (ICE)

ICE 图表为每个实例显示一条线，说明当特征改变时其预测如何变化。它取一个子集（或整个集合）的数据，并对每个实例更改一个给定的特征，并基于子集中给定特征的值记录预测变化。

为了说明它是如何工作的，我将使用之前在 SHAP 瀑布中描述的样本，该模型被预测为欺诈，其中特征 V14 影响最大。由于我们知道 V14 特征对预测有显著影响，所以了解如果这个值不同会发生什么会很有趣。为了加快计算速度，我们可以限制传递给函数的数据量。你不能只传递一个数据点，因为那样 ICE 就不会知道其他特征值的存在。

```py
from sklearn.inspection import partial_dependence
```

```py
pdp_lines = partial_dependence(best_model, 
                               X_test[:30000],
                               ['V14'],
                               percentiles=(0, 1),
                               grid_resolution=100,
                               kind='individual')
```

计算后，我们可以绘制上面描述的样本的值。

![被预测为欺诈的样本的 ICE 图](img/574d684be49e82142e2373874b06534a.png)

被预测为欺诈的样本的 ICE 图

我们可以看到，如果特征 V14 小于-2 或-1，模式的概率会急剧下降。更进一步，如果值大于 0，则这笔交易会被预测为非欺诈。ICE 技术有助于理解特定特征对给定模型预测的重要性，以及如果值不同，概率会有多大变化。这也引出了另一个问题，它与潜在的安全威胁有关。如果黑客知道模型高度依赖于特征 V14，并且结果概率取决于 V14 是否小于或大于 0，黑客可能能够操纵其数据并绕过这个机器学习模型。

## 全局方法

有几种全局方法可能很有用，然而，正如你所看到的，一些局部方法可以用来提取全局特征行为，所以我不太会花太多时间在这些方法上。

### 特征重要性

最简单的一种是特征重要性，它显示了特定特征对模型预测的重要性。在 XGBoost 中，可以使用特征*importances*（如上所述）提取，对于其他简单的机器学习方法，也有类似的属性可以使用。对于神经网络模型，你可以遍历每个特征，通过随机打乱它并将其输入模型以获取预测来改变它。这种方法可以给你一个大致的了解，哪些特征对模型预测的影响最大。

### 局部依赖图（PDP）

PDP 与上面描述的 ICE 非常相似，唯一的区别在于它为所有实例计算值并绘制平均值。不幸的是，对于不平衡的数据集，这个图表并没有提供很多有意义的 信息，因为平均值会偏向实例数量最多的类别。然而，下面是一个子集上的 PDP 图。我们可以看到，随着 V14 特征的增大，平均值降低，这也可以从局部方法中得出。

```py
from sklearn.inspection import PartialDependenceDisplay
```

```py
PartialDependenceDisplay.from_estimator(best_model, X_test[27680:27690], ['V14'],
                                        kind='both')
```

![特征 V14 的 PDP 平均图](img/37722d746fe25f5bc82bc3931fbfe5d7.png)

特征 V14 的 PDP 平均图

你还可以用它来绘制不同特征的依赖关系，看看哪些特征值的组合会产生最高的概率。基本上，偏函数告诉我们对于给定的特征值，预测的平均边际效应是什么。

```py
from sklearn.inspection import PartialDependenceDisplay
```

```py
PartialDependenceDisplay.from_estimator(best_model, X_test[27670:27710], ['V4', 'V14', ['V4', 'V14']])
```

![PDP plot for features V4 and V14](img/5add9e697ea74c0a2f7d0e89d47f4107.png)

PDP plot for features V4 and V14

### 累积局部效应 (ALE)

我要介绍的最后一种方法叫做 ALE（累积局部效应）。它与 PDP 非常相似，然而，如果特征之间存在相关性，偏依赖图就不可信了。这是因为，在现实生活中，一个特征改变而另一个特征不改变的情况极其不可能发生。想象一下，你有关于公寓的 2 个特征：公寓大小和房间数量。PDP 可能显示，如果我们不断增加房间数量，价格也会增加。然而，PDP 没有考虑到我们无法无限增加房间数量而不增加公寓大小。ALE 通过限制每个数据点的潜在变化来解决这个问题。不幸的是，很难在本文中使用的这个数据集上展示 ALE 的工作原理，但你可以在[这里](https://christophm.github.io/interpretable-ml-book/ale.html)了解更多关于它的信息。

## 结论

在我看来，SHAP 和 ICE 方法是最吸引人的，它们可以帮助你更好地理解模型预测错误的数据样本，并给你一个关于每个特征如何影响最终预测的想法。我在这篇文章中使用了二分类问题，但对于多分类问题，代码会有所不同，但主要思想将是相同的。希望你喜欢这篇文章，并在今天学到了一些新东西。

干杯！

* * *

*除非另有说明，所有图像均为作者所有*
