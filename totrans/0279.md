# 使用不同采样技术的信用卡欺诈检测

> 原文：[`towardsdatascience.com/credit-card-fraud-detection-with-different-sampling-techniques-cece7734acc5`](https://towardsdatascience.com/credit-card-fraud-detection-with-different-sampling-techniques-cece7734acc5)

### 信用卡

![图片由 Bermix Studio 在 Unsplash 上提供](img/edfae7b1eb9c0c490f0c3c2c2ab3406d.png)

图片由[Bermix Studio](https://unsplash.com/@bermixstudio?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上提供

信用卡欺诈检测是所有金融机构都面临的一种灾难。一般来说，欺诈检测非常具有挑战性，因为欺诈者正在想出新的和创新的方法来检测欺诈，因此很难找到我们可以检测的模式。例如，在图表中所有图标看起来都一样，但有一个图标与其它略有不同，我们必须找出那个。你能找到它吗？

![](img/8a4304d5ca8b29f789966ed502db57ac.png)

下面是：

![图片由作者提供](img/8a4414f14a35d4e2768aec52acac824a.png)

图片由作者提供

在此背景下，让我提供一个今天的计划以及在我们使用案例“信用卡欺诈检测”中的学习内容：

1.  什么是数据不平衡

1.  数据不平衡的可能原因

1.  为什么类别不平衡在机器学习中是一个问题

1.  随机森林算法快速复习

1.  处理数据不平衡的不同采样方法

1.  在我们的环境中比较哪种方法效果良好，并通过 Python 的实际演示

1.  关于选择哪个模型以及为什么的商务洞察

在大多数情况下，由于欺诈交易的数量不是很大，我们必须处理的数据通常有很多非欺诈案例，与欺诈案例相比。从技术角度来说，这样的数据集被称为“不平衡数据”。但是，检测欺诈案例仍然至关重要，因为只有一次欺诈交易就可能给银行/金融机构造成数百万的损失。现在，让我们更深入地探讨什么是数据不平衡。

我们将考虑来自[`www.kaggle.com/mlg-ulb/creditcardfraud`](https://www.kaggle.com/mlg-ulb/creditcardfraud)（开放数据许可）的信用卡欺诈数据集。

## 1. 数据不平衡

从形式上来说，这意味着样本在不同类别之间的分布是不均匀的。在我们的二分类问题案例中，有 2 个类别

a) 大多数类——非欺诈/真实交易

b) 少数类——欺诈交易

在考虑的数据集中，类的分布如下（表 1）：

![表 1：类别分布（作者提供）](img/040608e89491614b6051f8959e33a75b.png)

表 1：类别分布（作者提供）

*正如我们所观察到的，数据集高度不平衡，只有 0.17%的观测值属于欺诈类别。*

## 2. 数据不平衡的可能原因

数据不平衡可能有 2 个主要原因：

a) 偏差采样/测量误差：这通常是由于只从某一类或特定区域收集样本，或者样本被错误分类造成的。这可以通过改进采样方法来解决。

b) 用例/领域特征：在我们案例中可能更为相关的问题可能是由于预测罕见事件的问题，这会自动引入对多数类的偏差，因为在实践中少数类的发生并不常见。

## 3. 为什么类别不平衡在机器学习中是一个问题？

这是一个问题，因为机器学习中的大多数算法都专注于从频繁发生的事件中学习，即多数类。这被称为频率偏差。因此，在数据不平衡的情况下，这些算法可能不起作用。通常，一些能够很好地工作的技术是树形算法或异常检测算法。在欺诈检测问题中，传统上经常使用基于业务规则的方法。基于树的算法工作得很好，因为树创建了一个基于规则的层次结构，可以分离这两个类别。决策树倾向于过度拟合数据，为了消除这种可能性，我们将采用集成方法。对于我们的用例，我们今天将使用随机森林算法。

## 4. 随机森林算法的快速复习

随机森林通过构建多个决策树预测器来工作，这些单个决策树的类别模式是最终选择的类别或输出。这就像为最流行的类别投票。例如：如果有 2 棵树预测规则 1 表示欺诈，而另一棵树表示规则 1 预测非欺诈，那么根据随机森林算法，最终的预测将是欺诈。

> 正式定义：随机森林是由一组树形结构分类器 {h(x,Θk ), k=1, …} 组成的分类器，其中 {Θk} 是独立同分布的随机向量，每个树对输入 x 的最流行类别投一票。([来源](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf))

每棵树都依赖于一个独立采样的随机向量，所有树都有相似的分布。随着树的数量增加，泛化误差会收敛。在它的分割标准中，随机森林在随机子集的特征中搜索最佳特征，我们还可以计算变量重要性，并据此进行特征选择。树可以通过袋装技术来生长，其中可以从训练集中随机选择（不替换）观测值。另一种方法是随机分割选择，在每个节点从 K 个最佳分割中选择一个随机分割。

你可以在这里了解更多信息 [here](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf)

## 5. 处理数据不平衡的采样方法

现在我们将介绍 3 种可以处理数据不平衡的采样方法。

a) **随机欠采样**：从非欺诈观察结果，即多数类中随机抽取样本，以匹配欺诈观察结果，即少数类。这意味着，我们可能会从数据集中丢弃一些信息，这并不总是理想的。

![图 1：随机欠采样（图片由作者提供）](img/e53a2cf6ea0bb046609a6bd444dc5822.png)

图 1：随机欠采样（图片由作者提供）

b) **随机过采样**：在这种情况下，我们做与欠采样相反的操作，即随机复制少数类，即欺诈观察结果，以增加少数类的数量，直到我们得到一个平衡的数据集。可能的局限性是，我们使用这种方法创建了大量的重复数据。

![图 2：随机过采样（图片由作者提供）](img/08740c12556d94ef7847694251c1474b.png)

图 2：随机过采样（图片由作者提供）

c) SMOTE：（合成少数过采样技术）是另一种使用 KNN 而不是使用重复数据合成数据的另一种方法。考虑每个少数类示例及其 k 个最近邻。然后，在连接任何/所有少数类示例及其 k 个最近邻合成示例的线段上创建合成示例。这在下图 3 中说明：

![图 3：SMOTE（图片由作者提供）](img/9c91f262eba04bd125d99979d12caa6e.png)

图 3：SMOTE（图片由作者提供）

仅使用过采样时，决策边界会变得更小，而使用 SMOTE 可以创建更大的决策区域，从而提高捕获少数类的机会。

一个可能的局限性是，如果少数类，即欺诈观察结果，在数据中分布广泛且不显著，那么使用最近邻创建更多的欺诈案例，会向数据中引入噪声，这可能导致误分类。

## 6. 快速回顾准确率、召回率和精确率

以下是一些用于判断模型性能的指标。这些指标提供了模型如何预测/分类目标变量/的视图：

![图 3：分类矩阵（图片由作者提供）](img/e26de4c18889b5c9784ea47905438a1c.png)

图 3：分类矩阵（图片由作者提供）

· TP（真阳性）/TN（真阴性）是正确预测的案例，即预测欺诈案例为欺诈（TP）和预测非欺诈案例为非欺诈（TN）

· FP（假阳性）是那些实际上是非欺诈但模型预测为欺诈的案例

· FN（假阴性）是那些实际上是欺诈但模型预测为非欺诈的案例

> 精确率 = TP / (TP + FP)：精确率衡量模型能够多准确地捕获欺诈，即从所有预测的欺诈案例中，有多少实际上是欺诈。
> 
> 召回率 = TP / (TP + FN)：召回率衡量模型能够正确预测为欺诈的所有实际欺诈案例中的数量。这是一个重要的指标。
> 
> 准确度 = (TP +TN) / (TP+FP+FN+TN)：衡量能够正确分类的多数和少数类别的数量。
> 
> F-score = 2*TP / (2*TP + FP +FN) = 2 *Precision* Recall / (Precision *Recall)；这是精确度和召回率之间的平衡。请注意，精确度和召回率是成反比的，因此 F-score 是衡量两者之间平衡的好指标。

## 7. 比较哪种方法效果良好，并通过 Python 的实际演示

首先，我们将使用一些默认特征训练随机森林模型。请注意，为了简化，这里没有包括使用特征选择或交叉验证优化模型。之后，我们使用下采样、过采样和 SMOTE 来训练模型。下表展示了混淆矩阵以及每种方法的精确度、召回率和准确度指标。

![表 2：模型结果比较（作者）](img/6deda43473b52093f4d63f677097bf28.png)

表 2：模型结果比较（作者）

![](img/575ff18ab58850b946631b02385e9763.png)

a) **无采样结果解释**：没有任何采样，我们能够捕获 76 起欺诈交易。尽管整体准确度为 97%，但召回率为 75%。这意味着有相当多的欺诈交易我们的模型无法捕获。

下面是可用的代码：

```py
# Training the model
from sklearn.ensemble import RandomForestClassifier
classifier = RandomForestClassifier(n_estimators=10,criterion='entropy', random_state=0)
classifier.fit(x_train,y_train)

# Predict Y on the test set
y_pred = classifier.predict(x_test)

# Obtain the results from the classification report and confusion matrix 
from sklearn.metrics import  classification_report, confusion_matrix 

print('Classifcation report:n', classification_report(y_test, y_pred))
conf_mat = confusion_matrix(y_true=y_test, y_pred=y_pred)
print('Confusion matrix:n', conf_mat)
```

b) **下采样结果解释**：在下采样中，尽管模型能够捕获 90 个欺诈案例，召回率有显著提高，但准确度和精确度急剧下降。这是因为假阳性显著增加，模型对大量真实交易进行了惩罚。

下采样代码片段：

```py
# This is the pipeline module we need from imblearn
from imblearn.under_sampling import RandomUnderSampler
from imblearn.pipeline import Pipeline 

# Define which resampling method and which ML model to use in the pipeline
resampling = RandomUnderSampler()
model = RandomForestClassifier(n_estimators=10,criterion='entropy', random_state=0)

# Define the pipeline,and combine sampling method with the RF model
pipeline = Pipeline([('RandomUnderSampler', resampling), ('RF', model)])

pipeline.fit(x_train, y_train) 
predicted = pipeline.predict(x_test)

# Obtain the results from the classification report and confusion matrix 
print('Classifcation report:n', classification_report(y_test, predicted))
conf_mat = confusion_matrix(y_true=y_test, y_pred=predicted)
print('Confusion matrix:n', conf_mat)
```

c) **过采样结果解释**：过采样方法具有最高的精确度和准确度，召回率也相当好，达到 81%。我们能够捕获 6 个额外的欺诈案例，同时假阳性也相当低。总体而言，从所有参数的角度来看，这个模型是一个好模型。

过采样代码片段：

```py
# This is the pipeline module we need from imblearn
from imblearn.over_sampling import RandomOverSampler

# Define which resampling method and which ML model to use in the pipeline
resampling = RandomOverSampler()
model = RandomForestClassifier(n_estimators=10,criterion='entropy', random_state=0)

# Define the pipeline,and combine sampling method with the RF model
pipeline = Pipeline([('RandomOverSampler', resampling), ('RF', model)])

pipeline.fit(x_train, y_train) 
predicted = pipeline.predict(x_test)

# Obtain the results from the classification report and confusion matrix 
print('Classifcation report:n', classification_report(y_test, predicted))
conf_mat = confusion_matrix(y_true=y_test, y_pred=predicted)
print('Confusion matrix:n', conf_mat)
```

d) SMOTE：SMOTE 进一步改进了过采样方法，网中捕获了 3 个额外的欺诈案例，尽管假阳性略有增加，但召回率仍然相当健康，达到 84%。

SMOTE 代码片段：

```py
# This is the pipeline module we need from imblearn

from imblearn.over_sampling import SMOTE

# Define which resampling method and which ML model to use in the pipeline
resampling = SMOTE(sampling_strategy='auto',random_state=0)
model = RandomForestClassifier(n_estimators=10,criterion='entropy', random_state=0)

# Define the pipeline, tell it to combine SMOTE with the RF model
pipeline = Pipeline([('SMOTE', resampling), ('RF', model)])

pipeline.fit(x_train, y_train) 
predicted = pipeline.predict(x_test)

# Obtain the results from the classification report and confusion matrix 
print('Classifcation report:n', classification_report(y_test, predicted))
conf_mat = confusion_matrix(y_true=y_test, y_pred=predicted)
print('Confusion matrix:n', conf_mat)
```

## 摘要：

在我们的欺诈检测用例中，最重要的一个指标是召回率。这是因为银行/金融机构更关心捕捉到大多数欺诈案例，因为欺诈是昂贵的，他们可能会因此损失大量资金。因此，即使有少数误报，即把真正的客户标记为欺诈，也可能不会太麻烦，因为这仅仅意味着阻止一些交易。然而，阻止太多真正的交易也不是一个可行的解决方案，因此，根据金融机构的风险偏好，我们可以选择简单的过采样方法或 SMOTE。我们还可以调整模型的参数，通过网格搜索进一步优化模型结果。

有关代码的详细信息，请参阅以下链接在 [Github](https://github.com/Mythili7/CC-Fraud-detection/blob/master/Credit%20card%20Fraud%20Detection.ipynb)。

### 参考文献：

[1] Mythili Krishnan, Madhan K. Srinivasan, 《信用卡欺诈检测：探索不同的采样方法以解决类别不平衡问题》(Credit Card Fraud Detection: An Exploration of Different Sampling Methods to Solve the Class Imbalance Problem) (2022), ResearchGate

[1] Bartosz Krawczyk, 《从不平衡数据中学习：开放挑战和未来方向》(Learning from imbalanced data: open challenges and future directions) (2016), Springer

[2] Nitesh V. Chawla, Kevin W. Bowyer, Lawrence O. Hall 和 W. Philip Kegelmeyer, 《SMOTE：合成少数过采样技术》(SMOTE: Synthetic Minority Over-sampling Technique) (2002), 人工智能研究杂志

[3] Leo Breiman, 《随机森林》(Random Forests) (2001), stat.berkeley.edu

[4] Jeremy Jordan, 《从不平衡数据中学习》(Learning from imbalanced data) (2018)

[5] [`trenton3983.github.io/files/projects/2019-07-19_fraud_detection_python/2019-07-19_fraud_detection_python.html`](https://trenton3983.github.io/files/projects/2019-07-19_fraud_detection_python/2019-07-19_fraud_detection_python.html)
