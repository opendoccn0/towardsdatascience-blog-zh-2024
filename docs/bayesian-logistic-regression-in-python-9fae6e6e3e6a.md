# Python 中的贝叶斯逻辑回归

> 原文：[`towardsdatascience.com/bayesian-logistic-regression-in-python-9fae6e6e3e6a`](https://towardsdatascience.com/bayesian-logistic-regression-in-python-9fae6e6e3e6a)

![贝叶斯思维 - 作者通过 OpenAI DALL-E 生成的图像](img/54a59227062afeddf07ac1a75371d162.png)

贝叶斯思维 – 作者通过 OpenAI DALL-E 生成的图像

### **简介**

在本文中，我将使用 Pyro，一个 Python 概率编程包，构建一个简单的贝叶斯逻辑回归模型。本文将涵盖 EDA、特征工程、模型构建和评估。重点是提供一个简单的贝叶斯逻辑回归框架。因此，前两部分的深度将有限。本文中使用的代码可以在以下位置找到：

> [**GitHub – fraser-brownn/bayesian_logistic_regression: Notebook for conducting Bayesian logistic…**](https://github.com/fraser-brownn/bayesian_logistic_regression)

### **数据探索性分析**

我正在使用 Kaggle 上的心脏衰竭预测数据集，链接如下。此数据集在 Open Data Commons Open Database License (ODbL) v1.0 下提供。此数据集的完整引用可以在本文末尾找到。

> [**心脏衰竭预测数据集**](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction/data)

此数据集包含 918 个示例和 11 个特征，用于预测心脏病。目标变量是‘HeartDisease’。此数据集中有五个数值特征和六个分类特征。为了探索数值特征的分布，我使用 seaborn 生成了箱线图，如下所示。

![特征 OldPeak 的箱线图 - 作者提供的图像](img/1c03215210a384b719e6c24136ff01a9.png)

特征 OldPeak 的箱线图 – 作者提供的图像

需要强调的是，上面的箱线图中存在异常值。许多数值特征中都存在异常值。这一点很重要，因为它将影响下一节中使用的特征缩放方法。对于分类变量，我生成了包含每个类别体积的条形图，按目标类别分割。

![特征 ST_Slope 的箱线图 - 作者提供的图像](img/a256e71209eddeddafca4b8ec0552787.png)

特征 ST_Slope 的箱线图 – 作者提供的图像

这些图表表明，这两个变量在目标变量‘HeartDisease’的分布差异下都可能具有预测性。

### **特征工程**

我为这个模型使用了标准化缩放来处理连续数值特征，并使用独热编码来处理分类特征。我选择使用这种缩放方法是因为特征中存在异常值。标准化缩放对异常值更敏感，因此采用这种技术需要使用处理异常值的方法，或者完全删除它们。为了简单起见，我选择了标准化缩放，它对异常值不太敏感。

### **测试和训练数据**

我将数据分为训练集和测试集，采用 80/20 的比例。下面的函数生成了训练集和测试集。请注意，数据以 PyTorch 张量的形式返回。
