# Scikit-learn 可视化指南：让模型说话

> 原文：[`towardsdatascience.com/scikit-learn-visualization-guide-making-models-speak-6ee32a3c5c04`](https://towardsdatascience.com/scikit-learn-visualization-guide-making-models-speak-6ee32a3c5c04)

## 简介

在机器学习的旅途中，用可视化解释模型与训练模型一样重要。

一张好的图表可以以易于理解的方式展示模型正在做什么。以下是一个例子：

![两种不同泛化性能的决策边界。图由作者提供](img/74c1887030792695ea346e29a3e10374.png)

两种不同泛化性能的决策边界。图由作者提供

此图表清楚地表明，对于同一数据集，右侧的模型在泛化方面表现更好。

大多数机器学习书籍更喜欢使用原始 Matplotlib 代码进行可视化，这会导致问题：

1.  您必须学习很多关于使用 Matplotlib 绘制的内容。

1.  绘图代码会填满您的笔记本，使其难以阅读。

1.  有时您需要第三方库，这在商业环境中并不理想。

好消息！Scikit-learn 现在提供了`Display`类，让我们可以使用`from_estimator`和`from_predictions`等方法，使为不同情况绘制图形变得更加容易。

好奇吗？让我向您展示这些酷 API。

* * *

## Scikit-learn 显示 API 介绍

### 使用 utils.discovery.all_displays 查找可用 API

Scikit-learn (sklearn)在每次新版本发布时都会添加`Display` API，因此了解您版本中可用的内容至关重要。

Sklearn 的`[utils.discovery.all_displays](https://scikit-learn.org/stable/modules/generated/sklearn.utils.discovery.all_displays.html?ref=dataleadsfuture.com#sklearn.utils.discovery.all_displays)`允许您查看可以使用哪些类别。

```py
from sklearn.utils.discovery import all_displays

displays = all_displays()
displays
```

例如，在我的 Scikit-learn 1.4.0 中，这些类别是可用的：

```py
[('CalibrationDisplay', sklearn.calibration.CalibrationDisplay),
 ('ConfusionMatrixDisplay',
  sklearn.metrics._plot.confusion_matrix.ConfusionMatrixDisplay),
 ('DecisionBoundaryDisplay',
  sklearn.inspection._plot.decision_boundary.DecisionBoundaryDisplay),
 ('DetCurveDisplay', sklearn.metrics._plot.det_curve.DetCurveDisplay),
 ('LearningCurveDisplay', sklearn.model_selection._plot.LearningCurveDisplay),
 ('PartialDependenceDisplay',
  sklearn.inspection._plot.partial_dependence.PartialDependenceDisplay),
 ('PrecisionRecallDisplay',
  sklearn.metrics._plot.precision_recall_curve.PrecisionRecallDisplay),
 ('PredictionErrorDisplay',
  sklearn.metrics._plot.regression.PredictionErrorDisplay),
 ('RocCurveDisplay', sklearn.metrics._plot.roc_curve.RocCurveDisplay),
 ('ValidationCurveDisplay',
  sklearn.model_selection._plot.ValidationCurveDisplay)]
```

### 使用 inspection.DecisionBoundaryDisplay 进行决策边界

既然我们提到了它，那就从决策边界开始吧。

如果您使用 Matplotlib 来绘制它们，那将是一件麻烦事：

+   使用`np.linspace`设置坐标范围；

+   使用`plt.meshgrid`计算网格；

+   使用`plt.contourf`绘制决策边界填充；

+   然后使用`plt.scatter`绘制数据点。

现在，有了`[inspection.DecisionBoundaryDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.inspection.DecisionBoundaryDisplay.html?ref=dataleadsfuture.com#sklearn-inspection-decisionboundarydisplay)`，您可以简化此过程：

```py
from sklearn.inspection import DecisionBoundaryDisplay
from sklearn.datasets import load_iris
from sklearn.svm import SVC
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
import matplotlib.pyplot as plt

iris = load_iris(as_frame=True)
X = iris.data[['petal length (cm)', 'petal width (cm)']]
y = iris.target

svc_clf = make_pipeline(StandardScaler(), 
                        SVC(kernel='linear', C=1))
svc_clf.fit(X, y)

display = DecisionBoundaryDisplay.from_estimator(svc_clf, X, 
                                                 grid_resolution=1000,
                                                 xlabel="Petal length (cm)",
                                                 ylabel="Petal width (cm)")
plt.scatter(X.iloc[:, 0], X.iloc[:, 1], c=y, edgecolors='w')
plt.title("Decision Boundary")
plt.show()
```

在图中查看最终效果：

![使用 DecisionBoundaryDisplay 绘制三分类模型。图由作者提供](img/e2133e2ef1e8120293e9a60312db8c27.png)

使用 DecisionBoundaryDisplay 绘制三分类模型。图由作者提供

记住，`Display`只能绘制 2D，所以请确保您的数据只有两个特征或已降低维度。

### 使用 calibration.CalibrationDisplay 进行概率校准

要比较分类模型，概率校准曲线显示了模型对其预测的信心程度。

注意， `[CalibrationDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.calibration.CalibrationDisplay.html?ref=dataleadsfuture.com#sklearn.calibration.CalibrationDisplay)` 使用模型的 `predict_proba`。如果你使用支持向量机，将 `probability` 设置为 True：

```py
from sklearn.calibration import CalibrationDisplay
from sklearn.model_selection import train_test_split
from sklearn.datasets import make_classification
from sklearn.ensemble import HistGradientBoostingClassifier

X, y = make_classification(n_samples=1000,
                           n_classes=2, n_features=5,
                           random_state=42)
X_train, X_test, y_train, y_test = train_test_split(X, y, 
                                            test_size=0.3, random_state=42)
proba_clf = make_pipeline(StandardScaler(), 
                          SVC(kernel="rbf", gamma="auto", 
                              C=10, probability=True))
proba_clf.fit(X_train, y_train)

CalibrationDisplay.from_estimator(proba_clf, 
                                            X_test, y_test)

hist_clf = HistGradientBoostingClassifier()
hist_clf.fit(X_train, y_train)

ax = plt.gca()
CalibrationDisplay.from_estimator(hist_clf,
                                  X_test, y_test,
                                  ax=ax)
plt.show()
```

![由 CalibrationDisplay 绘制的图表。图片由作者提供](img/7f0f7c3bae0bf017217ed0901562ec28.png)

由 CalibrationDisplay 绘制的图表。图片由作者提供

### 使用 metrics.ConfusionMatrixDisplay 用于混淆矩阵

在评估分类模型和处理不平衡数据时，我们关注精确率和召回率。

这些分解为 TP、FP、TN 和 FN——一个混淆矩阵。

要绘制一个，使用 `[metrics.ConfusionMatrixDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.ConfusionMatrixDisplay.html?ref=dataleadsfuture.com#sklearn-metrics-confusionmatrixdisplay)`。这是众所周知的，所以我会跳过细节。

```py
from sklearn.datasets import fetch_openml
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import ConfusionMatrixDisplay

digits = fetch_openml('mnist_784', version=1)
X, y = digits.data, digits.target
rf_clf = RandomForestClassifier(max_depth=5, random_state=42)
rf_clf.fit(X, y)

ConfusionMatrixDisplay.from_estimator(rf_clf, X, y)
plt.show()
```

![由 ConfusionMatrixDisplay 绘制的图表。图片由作者提供](img/10799c49edd20309a89801766a591a02.png)

由 ConfusionMatrixDisplay 绘制的图表。图片由作者提供

### metrics.RocCurveDisplay 和 metrics.DetCurveDisplay

这两个放在一起，因为它们经常被用来并行评估。

`[RocCurveDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.RocCurveDisplay.html?ref=dataleadsfuture.com#sklearn.metrics.RocCurveDisplay)` 比较模型的 TPR 和 FPR。

对于二元分类，你希望有低 FPR 和高 TPR，所以左上角是最好的。ROC 曲线会弯曲到这个角落。

因为 ROC 曲线始终靠近左上角，留下右下角空白，所以很难看到模型差异。

因此，我们也使用 `[DetCurveDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.DetCurveDisplay.html?ref=dataleadsfuture.com#sklearn.metrics.DetCurveDisplay)` 来绘制带有 FNR 和 FPR 的 Det 曲线。它占用的空间更多，比 ROC 曲线更清晰。

Det 曲线的完美点位于左下角。

```py
from sklearn.metrics import RocCurveDisplay
from sklearn.metrics import DetCurveDisplay

X, y = make_classification(n_samples=10_000, n_features=5,
                           n_classes=2, n_informative=2)
X_train, X_test, y_train, y_test = train_test_split(X, y, 
                                             test_size=0.3, random_state=42,
                                                   stratify=y)

classifiers = {
    "SVC": make_pipeline(StandardScaler(), 
                        SVC(kernel="linear", C=0.1, random_state=42)),
    "Random Forest": RandomForestClassifier(max_depth=5, random_state=42)
}

fig, [ax_roc, ax_det] = plt.subplots(1, 2, figsize=(10, 4))
for name, clf in classifiers.items():
    clf.fit(X_train, y_train)

    RocCurveDisplay.from_estimator(clf, X_test, y_test, ax=ax_roc, name=name)
    DetCurveDisplay.from_estimator(clf, X_test, y_test, ax=ax_det, name=name)
```

![RocCurveDisplay 和 DetCurveDisplay 的比较图表。图片由作者提供](img/15c60bd55bfcd29379ebdddef0625192.png)

RocCurveDisplay 和 DetCurveDisplay 的比较图表。图片由作者提供

### 使用 metrics.PrecisionRecallDisplay 调整阈值

在不平衡数据的情况下，你可能想要调整召回率和精确率。

+   对于电子邮件欺诈，你希望有高精确率。

+   对于疾病筛查，你希望有高召回率以捕获更多病例。

你可以调整阈值，但正确的数量是多少？

这里， `[metrics.PrecisionRecallDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.PrecisionRecallDisplay.html?ref=dataleadsfuture.com#sklearn-metrics-precisionrecalldisplay)` 可以提供帮助。

```py
from xgboost import XGBClassifier
from sklearn.datasets import load_wine
from sklearn.metrics import PrecisionRecallDisplay

wine = load_wine()
X, y = wine.data[wine.target&lt;=1], wine.target[wine.target&lt;=1]
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3,
                                               stratify=y, random_state=42)

xgb_clf = XGBClassifier()
xgb_clf.fit(X_train, y_train)

PrecisionRecallDisplay.from_estimator(xgb_clf, X_test, y_test)
plt.show()
```

![使用 PrecisionRecallDisplay 绘制 xgboost 模型评估图表。图片由作者提供](img/31e8fac86883a97db40a79b139bac9b8.png)

使用 PrecisionRecallDisplay 绘制 xgboost 模型评估图表。图片由作者提供

这表明遵循 Scikit-learn 设计规范的模型可以绘制，如这里的`xgboost`。方便，对吧？

### 使用`metrics.PredictionErrorDisplay`对回归模型进行评估

我们已经讨论了分类，现在让我们谈谈回归。

Scikit-learn 的`[metrics.PredictionErrorDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.PredictionErrorDisplay.html?ref=dataleadsfuture.com#sklearn-metrics-predictionerrordisplay)`有助于评估回归模型。

```py
from sklearn.svm import SVR
from sklearn.metrics import PredictionErrorDisplay

rng = np.random.default_rng(42)
X = rng.random(size=(200, 2)) * 10
y = X[:, 0]**2 + 5 * X[:, 1] + 10 + rng.normal(loc=0.0, scale=0.1, size=(200,))

reg = make_pipeline(StandardScaler(), SVR(kernel='linear', C=10))
reg.fit(X, y)

fig, axes = plt.subplots(1, 2, figsize=(8, 4))
PredictionErrorDisplay.from_estimator(reg, X, y, ax=axes[0], kind="actual_vs_predicted")
PredictionErrorDisplay.from_estimator(reg, X, y, ax=axes[1], kind="residual_vs_predicted")
plt.show()
```

![PredictionErrorDisplay 绘制了两个图表。图由作者提供](img/86cfdaf9f119aafee7ede1b0fd280dab.png)

PredictionErrorDisplay 绘制了两个图表。图由作者提供

如上图所示，它可以绘制两种类型的图表。左侧显示预测值与实际值之间的对比——适用于线性回归。

然而，并非所有数据都是完美的线性。为此，使用正确的图表。

它比较了实际与预测的差异，即残差图。

这个图表的香蕉形状表明我们的数据可能不适合线性回归。

从`linear`核切换到`rbf`核可能会有所帮助。

```py
reg = make_pipeline(StandardScaler(), SVR(kernel='rbf', C=10))
```

![改进模型性能的视觉演示。图由作者提供](img/d6868177655e531fff79850aae19f319.png)

改进模型性能的视觉演示。图由作者提供

看来，使用`rbf`核，残差图看起来更好。

### 使用`model_selection.LearningCurveDisplay`进行学习曲线的可视化

在评估性能后，让我们看看使用`[LearningCurveDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.LearningCurveDisplay.html?ref=dataleadsfuture.com#sklearn.model_selection.LearningCurveDisplay)`进行的优化。

首先，学习曲线——模型在不同训练和测试数据上的泛化能力如何，以及它是否受到方差或偏差的影响。

如下所示，我们比较了`DecisionTreeClassifier`和`GradientBoostingClassifier`，以查看它们在训练数据变化时的表现。

```py
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.model_selection import LearningCurveDisplay

X, y = make_classification(n_samples=1000, n_classes=2, n_features=10,
                           n_informative=2, n_redundant=0, n_repeated=0)

tree_clf = DecisionTreeClassifier(max_depth=3, random_state=42)
gb_clf = GradientBoostingClassifier(n_estimators=50, max_depth=3, tol=1e-3)

train_sizes = np.linspace(0.4, 1.0, 10)
fig, axes = plt.subplots(1, 2, figsize=(10, 4))
LearningCurveDisplay.from_estimator(tree_clf, X, y,
                                    train_sizes=train_sizes,
                                    ax=axes[0],
                                    scoring='accuracy')
axes[0].set_title('DecisionTreeClassifier')
LearningCurveDisplay.from_estimator(gb_clf, X, y,
                                    train_sizes=train_sizes,
                                    ax=axes[1],
                                    scoring='accuracy')
axes[1].set_title('GradientBoostingClassifier')
plt.show()
```

![两种不同模型的学习曲线比较。图由作者提供](img/6660a5bbd43c556184aefab0ded67f56.png)

两种不同模型的学习曲线比较。图由作者提供

图表显示，尽管基于树的`GradientBoostingClassifier`在训练数据上保持了良好的准确率，但其测试数据上的泛化能力并没有比`DecisionTreeClassifier`有显著优势。

### 使用`model_selection.ValidationCurveDisplay`进行参数调优的可视化

因此，对于泛化能力不佳的模型，你可能尝试调整模型的正则化参数以调整其性能。

传统的方法是使用`GridSearchCV`或`Optuna`等工具来调整模型，但这些方法只能给你提供整体表现最佳的模型，而调整过程并不直观。

对于想要调整特定参数以测试其对模型影响的场景，我推荐使用 `[model_selection.ValidationCurveDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.ValidationCurveDisplay.html?ref=dataleadsfuture.com#sklearn.model_selection.ValidationCurveDisplay)` 来可视化模型在参数变化时的表现。

```py
from sklearn.model_selection import ValidationCurveDisplay
from sklearn.linear_model import LogisticRegression

param_name, param_range = "C", np.logspace(-8, 3, 10)
lr_clf = LogisticRegression()

ValidationCurveDisplay.from_estimator(lr_clf, X, y,
                                      param_name=param_name,
                                      param_range=param_range,
                                      scoring='f1_weighted',
                                      cv=5, n_jobs=-1)
plt.show()
```

![使用 ValidationCurveDisplay 绘制的模型参数微调。图片由作者提供](img/5edd6fa63c776d4fb0c8b8b8cfc89051.png)

使用 ValidationCurveDisplay 绘制的模型参数微调。图片由作者提供

***

## 一些遗憾

在尝试了所有这些显示方式之后，我必须承认有些遗憾：

+   最重要的是，大多数这些 API 缺乏详细的教程，这可能是它们与 Scikit-learn 的详尽文档相比不太知名的原因。

+   这些 API 分散在各个包中，使得从单一位置引用它们变得困难。

+   代码仍然相当基础。你通常需要与 Matplotlib 的 API 配合使用才能完成任务。一个典型的例子是`DecisionBoundaryDisplay`，在绘制决策边界之后，你仍然需要 Matplotlib 来绘制数据分布。

+   它们难以扩展。除了几个验证参数的方法外，使用工具或方法简化我的模型可视化过程很困难；我最终不得不重写很多。

我希望这些 API 能够得到更多的关注，并且随着版本的升级，可视化 API 的使用变得更加简单。

***

## 结论

在机器学习的道路上，用可视化解释模型与训练模型一样重要。

本文介绍了 scikit-learn 当前版本中的各种绘图 API。

使用这些 API，您可以简化一些 Matplotlib 代码，降低学习曲线，并简化模型评估过程。

由于篇幅限制，我没有对每个 API 进行详细说明。如果您感兴趣，可以查看[官方文档](https://scikit-learn.org/stable/visualizations.html?ref=dataleadsfuture.com)以获取更多详细信息。

现在轮到你了。您对可视化机器学习方法的期望是什么？请随意留言并讨论。

***

喜欢这篇阅读吗？**[现在订阅，直接将更多前沿的数据科学技巧发送到您的邮箱！](https://www.dataleadsfuture.com/#/portal/signup/)** 欢迎您的反馈和提问 - 让我们在下面的评论中讨论！

本文最初发布于[Data Leads Future](https://www.dataleadsfuture.com/scikit-learn-visualization-guide-making-models-speak/#/portal)。
