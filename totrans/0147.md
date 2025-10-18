# 使用 AutoGluon 进行 AutoML：只需四行代码即可转换你的机器学习工作流程

> 原文：[`towardsdatascience.com/automl-with-autogluon-transform-your-ml-workflow-with-just-four-lines-of-code-1d4b593be129`](https://towardsdatascience.com/automl-with-autogluon-transform-your-ml-workflow-with-just-four-lines-of-code-1d4b593be129)

![由 DALL-E 生成的图像](img/f005d7af553b7947545b1265d3645419.png)

由 DALL-E 生成的图像

> 在两个流行的 Kaggle 竞赛中，AutoGluon 在仅对原始数据进行 4 小时训练后，击败了 99%的参赛数据科学家（AutoGluon Team. "AutoGluon: AutoML for Text, Image, and Tabular Data." 2020）

这句话，摘自[AutoGluon 研究论文](https://arxiv.org/abs/2003.06505)，完美地捕捉了我们今天将要探讨的内容：一个只需最少代码就能实现出色性能的机器学习框架。你只需四行代码就能设置一个完整的机器学习流程，否则这项任务可能需要数小时。是的，只需四行代码！自己看看吧：

```py
from autogluon.tabular import TabularDataset, TabularPredictor

train_data = TabularDataset('train.csv')
predictor = TabularPredictor(label='Target').fit(train_data, presets='best_quality')
predictions = predictor.predict(train_data)
```

这四行代码通过自动识别每列的数据类型处理数据预处理，通过寻找有用的列组合进行特征工程，并通过集成来识别在给定时间内表现最佳模型。请注意，我甚至没有指定机器学习任务的类型（回归/分类）。AutoGluon 检查标签并自行确定任务。

我是否在推崇这个算法？不一定。虽然我赞赏 AutoGluon 的力量，但我更喜欢那些不会将数据科学简化为 Kaggle 竞赛中仅有的准确率得分的解决方案。然而，随着这些模型变得越来越流行并被广泛采用，了解它们的工作原理、背后的数学和代码，以及如何利用或超越它们，变得非常重要。

## 1: AutoGluon 概述

AutoGluon 是由亚马逊网络服务（AWS）创建的开源机器学习库。它旨在为你处理整个机器学习过程，从准备你的数据到选择最佳模型并调整其设置。

AutoGluon 将简单性与顶级性能相结合。它采用高级技术，如集成学习和自动超参数调整，以确保创建的模型高度准确。这意味着你可以在不陷入技术细节的情况下开发强大的机器学习解决方案。

该库负责数据预处理、特征选择、模型训练和评估，这显著减少了构建健壮机器学习模型所需的时间和精力。此外，AutoGluon 具有良好的扩展性，使其适用于小型项目和大型、复杂的数据集。

对于表格数据，AutoGluon 可以处理分类任务，即将数据分类到不同的组中，以及回归任务，即预测连续的结果。它还支持文本数据，使其在情感分析或主题分类等任务中非常有用。此外，它可以管理图像数据，协助图像识别和目标检测。尽管构建了多个 AutoGluon 变体以更好地处理时间序列数据、文本和图像，但在这里我们将专注于处理表格数据的变体。如果你喜欢这篇文章，并希望未来深入了解其变体，请告诉我。（AutoGluon 团队。“AutoGluon：文本、图像和表格数据的 AutoML。”2020）

## 2：AutoML 的空间

### **2.1：什么是 AutoML？**

AutoML，即自动机器学习，是一种技术，它自动化了将机器学习应用于现实世界问题的整个流程。AutoML 的主要目标是使机器学习更加易于访问和高效，让人们能够在不需要深厚专业知识的情况下开发模型。正如我们之前所看到的，它处理诸如数据预处理、特征工程、模型选择和超参数调整等任务，这些任务通常复杂且耗时（[He 等人，“AutoML：现状调查，”2019](https://www.arxiv.org/abs/1908.00709)）。

AutoML 的概念在近年来发生了显著的变化。最初，机器学习需要专家的大量手动工作，他们必须仔细选择特征、调整超参数并选择正确的算法。随着该领域的发展，对自动化的需求也随之增长，以处理日益庞大和复杂的数据集。早期自动化部分流程的努力为现代 AutoML 系统铺平了道路。如今，AutoML 使用高级技术，如集成学习和贝叶斯优化，以最小的人为干预创建高质量的模型（[Feurer 等人，“高效且鲁棒的自动机器学习，”2015](https://papers.nips.cc/paper_files/paper/2015/hash/11d0e6287202fced83f79975ec59a3a6-Abstract.html)）。

在 AutoML 领域已经涌现出几个玩家，每个都提供独特的特性和功能。由亚马逊网络服务开发的 AutoGluon 因其易用性和在各种数据类型上的强大性能而闻名（AutoGluon Team, "AutoGluon: AutoML for Text, Image, and Tabular Data," 2020）。Google Cloud AutoML 提供了一套机器学习产品，允许开发者以最小的努力训练高质量模型。H2O.ai 提供 H2O AutoML，它为监督学习和无监督学习任务提供自动机器学习功能([H2O.ai, "H2O AutoML: Scalable Automatic Machine Learning," 2020](https://www.automl.org/wp-content/uploads/2020/07/AutoML_2020_paper_61.pdf))。DataRobot 专注于企业级 AutoML 解决方案，提供强大的模型部署和管理工具。微软的 Azure Machine Learning 也具备 AutoML 功能，与其他 Azure 服务无缝集成，提供全面的机器学习解决方案。

### **2.2：AutoML 的关键组件**

![AutoGluon 工作流程 - 作者提供的图片](img/dd4696773356432fda8a51183a1eead6.png)

AutoGluon 工作流程 - 作者提供的图片

任何机器学习流程的第一步是**数据预处理**。这包括通过处理缺失值、删除重复项和纠正错误来清理数据。数据预处理还包括将数据转换为适合分析的形式，例如归一化值、编码分类变量和缩放特征。适当的数据预处理至关重要，因为数据的质量直接影响机器学习模型的性能。

数据清理完成后，下一步是**特征工程**。这个过程涉及创建新特征或修改现有特征以提高模型性能。特征工程可能像基于现有数据创建新列那样简单，也可能像使用领域知识创建有意义的特征那样复杂。正确的特征可以显著增强模型的预测能力。

数据准备和特征工程完成后，下一步是**模型选择**。有许多算法可供选择，每种算法都有其优势和劣势，这取决于手头的问题。AutoML 系统评估多个模型，以确定给定任务的最佳模型。这可能涉及比较决策树、支持向量机、神经网络等模型，以查看哪个模型与数据表现最佳。

选择模型后，下一个挑战是 **超参数优化**。超参数是控制机器学习算法行为的设置，例如神经网络中的学习率或决策树的深度。找到最佳的超参数组合可以显著提高模型性能。AutoML 使用网格搜索、随机搜索以及更高级的方法如贝叶斯优化来自动化这一过程，确保模型得到最佳调整以达到最佳结果。

最后一步是 **模型评估和选择**。这涉及到使用交叉验证等技术来评估模型对新数据的泛化能力。使用各种性能指标，如准确率、精确率、召回率和 F1 分数，来衡量模型的有效性。AutoML 系统自动化这一评估过程，确保所选模型是任务的最佳匹配。一旦评估完成，就选择表现最佳的模型进行部署（AutoGluon 团队。“AutoGluon：文本、图像和表格数据的 AutoML”，2020 年）。

### **2.3: AutoML 的挑战**

虽然 AutoML 可以节省时间和精力，但在计算资源方面可能相当苛刻。自动化诸如超参数调整和模型选择等任务通常需要运行多次迭代和训练多个模型，这对没有高性能计算访问权限的小型组织或个人来说可能是一个挑战。

另一个挑战是需要定制。尽管 AutoML 系统在许多情况下非常有效，但它们可能并不总是能够直接满足特定的要求。有时，自动化流程可能无法完全捕捉到特定数据集或问题的独特方面。用户可能需要调整工作流程的部分，如果系统缺乏足够的灵活性或用户缺乏必要的专业知识，这可能很困难。

尽管存在这些挑战，AutoML 的好处通常大于缺点。它极大地提高了生产力，扩大了可访问性，并提供了可扩展的解决方案，使更多人能够利用机器学习的力量（Feurer 等人，“高效且鲁棒的自动机器学习”，2015 年）。

## 3: AutoGluon 背后的数学

### **3.1: AutoGluon 的架构**

AutoGluon 的架构旨在自动化整个机器学习工作流程，从数据预处理到模型部署。这个架构由几个相互连接的模块组成，每个模块负责流程的特定阶段。

第一步是 **数据模块**，它负责加载数据和预处理。这个模块处理诸如清理数据、处理缺失值以及将数据转换成适合分析格式的任务。例如，考虑一个包含缺失值的 X 数据集。数据模块可能会使用均值或中位数来填充这些缺失值：

```py
from sklearn.impute import SimpleImputer
imputer = SimpleImputer(strategy='mean')
X_imputed = imputer.fit_transform(X)
```

数据预处理完成后，特征工程模块接管。该组件生成新的特征或转换现有特征以增强模型的预测能力。例如，对分类变量进行独热编码或为数值数据创建多项式特征是常见的做法。例如，对分类变量进行编码可能如下所示：

```py
from sklearn.preprocessing import OneHotEncoder
encoder = OneHotEncoder()
X_encoded = encoder.fit_transform(X)
```

AutoGluon 的核心是模型模块。该模块包含广泛的机器学习算法，如决策树、神经网络和梯度提升机。它在数据集上训练多个模型并评估它们的性能。例如，一个决策树可能被训练如下：

```py
from sklearn.tree import DecisionTreeClassifier
model = DecisionTreeClassifier()
model.fit(X_train, y_train)
```

超参数优化模块自动搜索每个模型的最佳超参数。它使用网格搜索、随机搜索和贝叶斯优化等方法。贝叶斯优化，如 Snoek 等人（2012 年）的论文中详细描述的[《贝叶斯优化》（https://arxiv.org/abs/1206.2944）]，构建一个概率模型来指导搜索过程：

```py
from skopt import BayesSearchCV
search_space = {'max_depth': (1, 32)}
bayes_search = BayesSearchCV(estimator=DecisionTreeClassifier(), search_spaces=search_space)
bayes_search.fit(X_train, y_train)
```

训练完成后，评估模块使用准确率、精确率、召回率和 F1 分数等指标来评估模型性能。交叉验证通常用于确保模型对新数据具有良好的泛化能力：

```py
from sklearn.model_selection import cross_val_score
scores = cross_val_score(model, X, y, cv=5, scoring='accuracy')
mean_score = scores.mean()
```

AutoGluon 凭借其集成模块表现出色，该模块结合多个模型的预测结果，生成一个更准确的单一预测。采用了堆叠、袋装和混合等技术。例如，可以使用 BaggingClassifier 实现袋装：

```py
from sklearn.ensemble import BaggingClassifier
bagging = BaggingClassifier(base_estimator=DecisionTreeClassifier(), n_estimators=10)
bagging.fit(X_train, y_train)
```

最后，部署模块负责将最佳模型或集成部署到生产环境中。这包括导出模型、对新数据进行预测以及将模型集成到现有系统中：

```py
import joblib
joblib.dump(bagging, 'model.pkl')
```

这些组件协同工作，自动化机器学习流程，使用户能够快速高效地构建和部署高质量模型。

### **3.2：AutoGluon 中的集成学习**

集成学习是 AutoGluon 的关键特性，增强了其提供高性能模型的能力。通过结合多个模型，集成方法提高了预测准确性和鲁棒性。AutoGluon 利用三种主要的集成技术：堆叠、袋装和混合。

**堆叠**堆叠涉及在相同数据集上训练多个基础模型，并使用它们的预测作为更高层次模型（通常称为元模型）的输入特征。这种方法利用了各种算法的优势，使集成能够做出更准确的预测。堆叠过程可以用以下数学公式表示：

![堆叠公式 - 图片由作者提供](img/a3f0b24dbcd6ca0d329e424d63d4e6e5.png)

堆叠公式 – 图片由作者提供

在这里，**h_1**代表基础模型，**h_2**是元模型。每个基础模型**h_1**接收输入特征**x_i**并产生一个预测。然后，这些预测被用作元模型**h_2**的输入特征，该模型做出最终预测**y^**。通过结合不同基础模型的输出，堆叠可以捕捉数据中的更广泛模式，从而提高预测性能。

**Bagging**袋装法，即自助聚合，通过在数据的不同子集上训练同一模型的多个实例来提高模型稳定性和准确性。这些子集是通过随机替换原始数据集创建的。对于回归任务，最终预测通常是通过平均所有模型的预测来进行的，对于分类任务，则是通过多数投票来进行的。

从数学上讲，袋装法可以表示如下：

对于回归：

![袋装法中的回归公式 - 图像由作者提供](img/eb58c5581025afac05d82ee2fe932153.png)

袋装法中的回归公式 – 图像由作者提供

对于分类：

![袋装法中的分类 - 图像由作者提供](img/6744811e67e427dcabf79496dd312cd3.png)

袋装法中的分类 – 图像由作者提供

在这里，**h_i**代表在数据的不同子集上训练的第**i**个模型。对于回归，最终预测**y^**是每个模型做出的预测的平均值。对于分类，最终预测**y^**是模型中最频繁预测的类别。

袋装法的方差减少效果可以通过大数定律来解释，该定律指出，多个模型预测的平均值将收敛到期望值，从而减少总体方差并提高预测的稳定性。它可以表示为：

![袋装法中的方差减少 - 图像由作者提供](img/bec08cd56691fc664f73fe111a7e7db5.png)

袋装法中的方差减少 – 图像由作者提供

通过在数据的不同子集上训练，袋装法也有助于减少过拟合并提高模型的泛化能力。

**混合**混合与堆叠类似，但实现更为简单。在混合中，数据被分为两部分：训练集和验证集。基础模型在训练集上训练，它们在验证集上的预测被用来训练一个最终模型，也称为混合器或元学习器。混合使用保留的验证集，这可以使实现更快：

```py
# Example of blending with simple train-validation split
train_meta, val_meta, y_train_meta, y_val_meta = train_test_split(X, y, test_size=0.2)
base_model_1.fit(train_meta, y_train_meta)
base_model_2.fit(train_meta, y_train_meta)
preds_1 = base_model_1.predict(val_meta)
preds_2 = base_model_2.predict(val_meta)
meta_features = np.column_stack((preds_1, preds_2))
meta_model.fit(meta_features, y_val_meta)
```

这些技术确保最终预测更加准确和稳健，利用多个模型的多样性和优势来提供更优的结果。

## **3.3：超参数优化**

超参数优化涉及找到模型的最佳设置以最大化其性能。AutoGluon 使用贝叶斯优化、早期停止和智能资源分配等高级技术自动化此过程。

**贝叶斯优化**贝叶斯优化旨在通过建立目标函数的概率模型来找到最优的超参数集。它使用过去的评估结果来做出关于尝试哪些超参数的明智决策。这对于有效地导航大型和复杂的超参数空间特别有用，可以减少找到最佳配置所需的评估次数：

![贝叶斯优化公式 - 作者图片](img/8efaffb55c7ac9a5f7ad0c53258d589d.png)

贝叶斯优化公式 – 作者图片

其中 **f(θ)** 是想要优化的目标函数，例如模型准确度或损失。**θ** 代表超参数。**E[f(θ)]** 是给定超参数 **θ** 的目标函数的期望值。

贝叶斯优化涉及两个主要步骤：

1.  **代理建模**：建立一个概率模型，通常为高斯过程，用于根据过去的评估来近似目标函数。

1.  **获取函数**：该函数通过平衡探索（尝试超参数空间的新区域）和利用（关注已知表现良好的区域）来确定下一个要评估的超参数集。常见的获取函数包括期望改进（EI）和上置信界（UCB）。

优化迭代地更新代理模型和获取函数，以较少的评估次数收敛到最优的超参数集，与网格搜索或随机搜索方法相比。

**早期停止技术**早期停止通过在模型性能在验证集上停止改进时停止训练过程来防止过拟合并减少训练时间。AutoGluon 在训练过程中监控模型的性能，并在进一步训练不太可能带来显著改进时停止过程。这项技术不仅节省了计算资源，还确保了模型对新、未见数据具有良好的泛化能力：

```py
from sklearn.model_selection import train_test_split
from sklearn.metrics import log_loss

X_train, X_val, y_train, y_val = train_test_split(X, y, test_size=0.2)
model = DecisionTreeClassifier()
best_loss = np.inf

for epoch in range(100):
    model.fit(X_train, y_train)
    val_preds = model.predict(X_val)
    loss = log_loss(y_val, val_preds)
    if loss < best_loss:
        best_loss = loss
    else:
        break
```

**资源分配策略**有效的资源分配在超参数优化中至关重要，尤其是在处理有限的计算资源时。AutoGluon 采用多保真优化等策略，系统最初使用数据子集或较少的 epoch 来快速评估其潜力。有潜力的模型随后分配更多资源进行彻底评估。这种方法平衡了探索和利用，确保计算资源得到有效利用：

![多保真优化公式 - 作者图片](img/51ba34b821afe0f45071589744054898.png)

多保真优化公式 – 作者图片

在这个公式中：

+   **h_i**​ 表示第 **i** 个模型。

+   **C_i**​ 是与模型 **h_i**​ 相关的成本，例如计算时间或使用的资源。

+   **资源(h_i​)** 表示分配给模型 **h_i**​ 的总资源比例。

通过最初使用降低精度（例如，使用更少的数据点或 epoch）的训练模型，多精度优化快速识别有希望的候选者。然后，这些候选者使用更高的精度进行训练，确保计算资源得到有效利用。这种方法在超参数空间探索与已知良好配置的利用之间取得平衡，导致高效的超参数优化。

## **3.4: 模型评估和选择**

模型评估和选择确保所选模型在新、未见过的数据上表现良好。AutoGluon 使用交叉验证技术、性能指标和自动模型选择标准来自动化此过程。

**交叉验证技术**交叉验证涉及将数据分成多个折叠，并在不同的子集上训练模型，同时在剩余的部分上进行验证。AutoGluon 使用诸如 k 折交叉验证等技术，其中数据被分成 k 个子集，模型被训练和验证 k 次，每次使用不同的子集作为验证集。这有助于获得模型性能的可靠估计，并确保评估不会因特定的训练-测试分割而存在偏差：

![交叉验证准确率公式 - 图片由作者提供](img/03cda1b29661bfa743af1da17df08a6d.png)

交叉验证准确率公式 - 图片由作者提供

**性能指标**为了评估模型的质量，AutoGluon 依赖于各种性能指标，这些指标取决于具体任务。对于分类任务，常见的指标包括准确率、精确率、召回率、F1 分数和 ROC 曲线下的面积（AUC-ROC）。对于回归任务，常用的指标包括平均绝对误差（MAE）、均方误差（MSE）和 R 平方。AutoGluon 在评估过程中自动计算这些指标，提供了对模型优势和劣势的全面了解：

```py
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score
y_pred = model.predict(X_val)
accuracy = accuracy_score(y_val, y_pred)
precision = precision_score(y_val, y_pred)
recall = recall_score(y_val, y_pred)
f1 = f1_score(y_val, y_pred)
```

**自动模型选择标准**在评估模型后，AutoGluon 使用自动标准来选择表现最好的模型。这涉及到比较不同模型之间的性能指标，并选择在任务中最相关的指标上表现最佳的模型。AutoGluon 还考虑因素如模型复杂性、训练时间和资源效率。自动模型选择过程确保所选模型不仅表现良好，而且在实际场景中部署和使用也是实用的。通过自动化此选择，AutoGluon 消除了人为偏见，并确保选择最佳模型的方法一致且客观：

```py
best_model = max(models, key=lambda model: model['score'])
```

## 4: Python 中的 AutoGluon

在开始使用 AutoGluon 之前，您需要设置您的环境。这涉及到安装必要的库和依赖项。

您可以使用 pip 安装 AutoGluon。打开您的终端或命令提示符，并运行以下命令：

```py
pip install autogluon
```

此命令将安装 AutoGluon 及其所需的依赖项。

接下来，您需要下载数据。您需要安装 Kaggle 来下载本例中的数据集：

```py
pip install kaggle
```

安装后，通过在您的终端中运行以下命令下载数据集。确保您与笔记本文件位于同一目录下：

```py
mkdir data
cd data
kaggle competitions download -c playground-series-s4e6
unzip "Academic Succession/playground-series-s4e6.zip"
```

或者，您可以手动从最近的 Kaggle 竞赛“使用学术成功数据集的分类”中下载数据集。[该数据集可用于商业用途免费。](https://creativecommons.org/licenses/by/4.0/)

一旦您的环境设置完成，您就可以使用 AutoGluon 来构建和评估机器学习模型。首先，您需要加载和准备您的数据集。AutoGluon 使这个过程变得简单直接。假设您有一个名为`train.csv`的 CSV 文件，其中包含您的训练数据：

```py
from autogluon.tabular import TabularDataset, TabularPredictor

# Load the dataset
train_df = TabularDataset('data/train.csv')
```

数据加载完成后，您可以使用 AutoGluon 训练一个模型。在这个例子中，我们将训练一个模型来预测名为“Target”的目标变量，并使用准确率作为评估指标。我们还将启用超参数调整和自动堆叠以提高模型性能：

```py
# Train the model
predictor = TabularPredictor(
    label='Target',
    eval_metric='accuracy',
    verbosity=1
).fit(
    train_df,
    presets=['best_quality'],
    hyperparameter_tune=True,
    auto_stack=True
)
```

训练完成后，您可以使用排行榜来评估模型的性能，该排行榜提供了模型在训练数据上的性能摘要：

```py
# Evaluate the model
leaderboard = predictor.leaderboard(train_df, silent=True)
print(leaderboard)
```

排行榜为您提供了所有由 AutoGluon 训练的模型的详细比较。

![](img/a9ecb13e865853dbbda259190b4debe1.png)

让我们分解关键列及其含义：

+   **model**：此列列出模型的名称。例如，`RandomForestEntr_BAG_L1`指的是使用熵作为标准的随机森林模型，在 1 级进行打包。

+   **score_test**：这显示了模型在数据集上的准确率。对于某些模型，`1.00`的分数表示完美的准确率。与名称相反，score_test 是训练过程中使用的训练数据集。

+   **score_val**：这显示了模型在验证数据集上的准确率。请注意这一点，因为它显示了模型在未见数据上的表现如何。

+   **eval_metric**：使用的评估指标，在这种情况下是准确率。

+   **pred_time_test**：在测试数据上做出预测所需的时间。

+   **pred_time_val**：在验证数据上做出预测所需的时间。

+   **fit_time**：训练模型所需的时间。

+   **pred_time_test_marginal**：模型在测试数据集上的集成中添加的额外预测时间。

+   **pred_time_val_marginal**：模型在验证数据集上的集成中添加的额外预测时间。

+   **fit_time_marginal**：模型在集成中添加的额外训练时间。

+   **stack_level**：表示模型的堆叠级别。1 级模型是基础模型，而 2 级模型是使用 1 级模型的预测作为特征的元模型。

+   **can_infer**：表示模型是否可用于推理。

+   **fit_order**：训练模型的顺序。

查看提供的排行榜，我们可以看到一些模型如`RandomForestEntr_BAG_L1`和`RandomForestGini_BAG_L1`具有完美的训练准确率（`1.000000`），但验证准确率略低，这表明可能存在过拟合。`WeightedEnsemble_L2`，它结合了 1 级模型的预测，通常通过平衡其基础模型的优势而表现出良好的性能。

模型如`LightGBMLarge_BAG_L1`和`XGBoost_BAG_L1`具有有竞争力的验证分数和合理的训练及预测时间，使它们成为部署的强力候选者。

`fit_time`和`pred_time`列提供了每个模型的计算效率的见解，这对于实际应用至关重要。

除了排行榜之外，AutoGluon 还提供了一些高级功能，允许您自定义训练过程，处理不平衡数据集，并执行超参数调整。

您可以通过调整`fit`方法的参数来自定义训练过程的各个方面。例如，您可以更改训练迭代次数，指定不同的算法，或为每个算法设置自定义的超参数。

```py
from autogluon.tabular import TabularPredictor, TabularDataset

# Load the dataset
train_df = TabularDataset('train.csv')

# Define custom hyperparameters
hyperparameters = {
    'GBM': {'num_boost_round': 200},
    'NN': {'epochs': 10},
    'RF': {'n_estimators': 100},
}

# Train the model with custom settings
predictor = TabularPredictor(
    label='Target',
    eval_metric='accuracy',
    verbosity=2
).fit(
    train_data=train_df,
    hyperparameters=hyperparameters
)
```

不平衡数据集可能具有挑战性，但 AutoGluon 提供了有效处理它们的工具。您可以使用诸如对少数类进行过采样、对多数类进行欠采样或应用成本敏感学习算法等技术。AutoGluon 可以自动检测并处理数据集中的不平衡。

```py
from autogluon.tabular import TabularPredictor, TabularDataset

# Load the dataset
train_df = TabularDataset('train.csv')

# Handle imbalanced datasets by specifying custom parameters
# AutoGluon can handle this internally but specifying here for clarity
hyperparameters = {
    'RF': {'n_estimators': 100, 'class_weight': 'balanced'},
    'GBM': {'num_boost_round': 200, 'scale_pos_weight': 2},
}

# Train the model with settings for handling imbalance
predictor = TabularPredictor(
    label='Target',
    eval_metric='accuracy',
    verbosity=2
).fit(
    train_data=train_df,
    hyperparameters=hyperparameters
)
```

超参数调整对于优化模型性能至关重要。AutoGluon 使用如贝叶斯优化等高级技术自动化此过程。您可以通过在`fit`方法中将`hyperparameter_tune=True`设置为启用超参数调整。

```py
from autogluon.tabular import TabularPredictor, TabularDataset

# Load the dataset
train_df = TabularDataset('train.csv')

# Train the model with hyperparameter tuning
predictor = TabularPredictor(
    label='Target',
    eval_metric='accuracy',
    verbosity=2
).fit(
    train_data=train_df,
    presets=['best_quality'],
    hyperparameter_tune=True
)
```

让我们探讨一下如何有可能超越一个 AutoML 模型。假设您的主要目标是提高损失指标，而不是关注延迟、计算成本或其他指标。

如果您有一个非常适合深度学习的大数据集，您可能会发现实验深度学习架构更容易。AutoML 框架通常在这个领域遇到困难，因为深度学习需要彻底了解数据集，盲目应用模型可能会非常耗时和资源密集。以下是一些帮助您开始深度学习的资源：

> [**神经网络背后的数学**](https://towardsdatascience.com/the-math-behind-neural-networks-a34a51b93873)
> 
> [**微调深度神经网络背后的数学**](https://towardsdatascience.com/the-math-behind-fine-tuning-deep-neural-networks-8138d548da69)
> 
> [**LSTM 背后的数学**](https://towardsdatascience.com/the-math-behind-lstm-9069b835289d)

然而，真正的挑战在于通过传统的机器学习任务击败 AutoML。AutoML 系统通常使用集成方法，这意味着你很可能会做同样的事情。一个好的起始策略可能是首先拟合一个 AutoML 模型。例如，使用 AutoGluon，你可以识别出表现最好的模型。然后，你可以使用这些模型重新创建 AutoGluon 使用的集成架构。通过使用 Optuna 等技术进一步优化这些模型，你可能会实现更好的性能。以下是一个全面指南，帮助你掌握 Optuna：

> [**使用 Optuna 进行机器学习优化**](https://towardsdatascience.com/machine-learning-optimization-with-optuna-57593d700e52)

此外，将领域知识应用于特征工程可以给你带来优势。理解你数据的细节可以帮助你创建更有意义的特征，这可以显著提高你模型的性能。如果适用，增加你的数据集以提供更多样化的训练示例，这有助于提高你模型的鲁棒性。

通过结合这些策略以及从初始 AutoML 模型中获得的认识，你可以超越自动化方法，并实现更优异的结果。

## 结论

AutoGluon 通过自动化从数据预处理到模型部署的整个过程，彻底改变了机器学习过程。其尖端架构、强大的集成学习技术和复杂的超参数优化使其成为新人和资深数据科学家不可或缺的工具。使用 AutoGluon，你可以将复杂且耗时的任务转化为高效的流程，使你能够以前所未有的速度和效率构建顶级模型。

然而，要在机器学习中真正出类拔萃，关键不在于仅仅依赖 AutoGluon。将其作为项目启动的基础，并从中获得有效的模型策略的见解。从那里，深入理解你的数据，并应用领域知识进行特征工程。尝试自定义模型，并在 AutoGluon 的初始提供之外进行微调。

## 参考文献

+   Erickson, N., Mueller, J., Charpentier, P., Kornblith, S., Weissenborn, D., Norris, E., … & Smola, A. (2020). AutoGluon-Tabular：针对结构化数据的鲁棒且准确的 AutoML。arXiv 预印本 arXiv:2003.06505.

+   Snoek, J., Larochelle, H., & Adams, R. P. (2012). 实用贝叶斯优化机器学习算法。神经信息处理系统进展，25。

+   Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., … & Duchesnay, É. (2011). Scikit-learn：Python 中的机器学习。机器学习研究杂志，12(Oct)，2825–2830.

+   AutoGluon Team. "AutoGluon：文本、图像和表格数据的 AutoML." 2020.

+   Feurer, Matthias, 等人. "高效且鲁棒的自动机器学习." 2015.

+   He, Xin, 等人. "AutoML：现状调查." 2020.

+   Hutter, Frank, 等人. "自动机器学习：方法、系统、挑战." 2019.

+   H2O.ai. "H2O AutoML: 可扩展的自动机器学习." 2020.
