# 朴素贝叶斯清晰解释

> 原文：[`towardsdatascience.com/naive-bayes-clearly-explained-880e00560050`](https://towardsdatascience.com/naive-bayes-clearly-explained-880e00560050)

在这篇文章中，我们将深入探讨一种称为朴素贝叶斯分类器的特定类型的分类器。这些方法依赖于贝叶斯定理和朴素假设，即给定类别标签，每对特征都是条件独立的。如果你觉得这不太明白，请继续阅读！

作为玩具示例，我们将使用著名的鸢尾花数据集 ([CC BY 4.0 许可证](https://archive.ics.uci.edu/dataset/53/iris)) 和一种称为高斯朴素贝叶斯分类器的特定类型的朴素贝叶斯分类器。请记住，鸢尾花数据集由 4 个数值特征组成，目标可以是 3 种鸢尾花类型中的任何一种（setosa、versicolor、virginica）。

我们将方法分解为以下步骤：

![所有图片均为作者提供](img/043e2c2612fa1068cbd7949ab1e98f56.png)

所有图片均为作者提供。

1.  回顾贝叶斯定理：这个定理提供了允许我们估计给定样本属于任何类别的概率的数学公式。

1.  我们可以通过比较这个样本属于所有类别的概率来创建一个分类器，这是一个返回输入样本预测类别的工具。

1.  使用链式法则和条件独立性假设，我们可以简化概率公式。

1.  然后为了能够计算概率，我们使用另一个假设：即特征分布是高斯分布。

1.  使用训练集，我们可以估计这些高斯分布的参数。

1.  最后，我们拥有了预测新样本类别的所有工具。

*我有很多这样的新帖子即将到来；记得订阅！*

* * *

## 第 1 步：贝叶斯定理

![](img/8e22d6efa623c30c32dbf6adc8ca139b.png)

贝叶斯定理是一个概率定理，它陈述如下：

![](img/a94bffc489abcc89985255393f0a70d0.png)

+   P(A|B) 是在知道 B 为真（或 B 发生）的条件下，A 为真（或 A 发生）的条件概率——也称为 B 给定 A 的后验概率（后验：在我们知道 B 为真之后，我们更新了 A 为真的概率）。

+   P(B|A) 是在知道 A 为真的条件下，B 为真的条件概率。

+   P(A) 和 P(B) 是在不知道其他任何信息的情况下，A 和 B 为真的概率——也称为先验概率和边缘概率。

我们也这样写：

![](img/f74420170efc29fa132e5720fb0cc2fa.png)

让我们用不同的字母写同一个方程：

![](img/f33c05e22b4ec07acebe7e574e1d7af6.png)

with:

+   Y = (y=y_i)，表示目标 y 属于类别 y_i 的事件/事实

+   X = (x=x_1, x_2, …, x_n) 表示向量样本等于考虑的样本（x_1, x_2, …, x_n）的事件

因此，我们可以使用以下公式计算**样本 X 属于类别 y_i 的概率**：

![](img/8b38bdc0839c1cd85d4f8876eb5e3714.png)

如果我们知道每个 p(y=y_i), p(x|y=y_i), 和 p(x)。

## **第二步：使用贝叶斯定理作为预测类别的手段**

![图片](img/c657d0a83ad3487341b13caa85a9a4a7.png)

正如我们将更详细地看到的，朴素分类器工作的方式是简单地计算所有已知类别 y_i 的概率 p(y=y_i | x)，并返回概率最高的类别。

假设我们正在处理鸢尾花数据集，其中一朵花可以属于 3 个类别之一 y_1=setosa, y_2=versicolor, y_3=virginica，我们必须计算并比较样本 x=(x=x_1, x_2, …, x_3)：

![图片](img/202b62fa32484f3786e48a0eb80c397e.png)

## **第三步：简化概率公式**

在这一步，我们也将移除 p(x) 项并计算类别的先验。最后，我们将使用条件独立性假设简化左边的项。

![图片](img/2e9638b7c14231da984dffb728f78be1.png)

### **去除 p(x)**

首先，我们可以注意到分母对于所有类别都是相同的：p(x)。由于这是相同的，而我们只对比较每个类别的条件概率感兴趣，我们可以忽略这个项。

另一种表述方式是在二元问题背景下：为了比较给定样本 x 的条件概率，我们可以计算两个可能类别之间的比率：

![图片](img/dfd61beb53de03318115f1fab1ce9660.png)

然后预测规则就是简单地：

![图片](img/3fdfbf17c14c5597901014ceef3e5548.png)

由于我们可以忽略分母，我们的鸢尾花分类问题就变成了计算和比较：

![图片](img/3053c4e20d2c3e23f17d59a650717edd.png)

### **计算类别的先验 p(y_i)**

![图片](img/7f7ed549f9b0871fdcbc572a202bb7e4.png)

每个类别的先验 p(y=y_i) 的最简单计算方法只是使用类别的数量并假设等概率类别：对于 3 个类别，p(y_1)=p(y_2)=p(y_3)=1/3。

但这种方法对我们的问题没有任何价值，因为当比较条件概率时，这个项会消失（或抵消）。

相反，我们可以使用训练集中的数据来估计概率，使用

![图片](img/d27f8aa8810287bc942c8a54ca73bdf2.png)

对于我们的鸢尾花问题：

![图片](img/fc580c61e886de46fc40604c07d07157.png)

### **条件概率和朴素方法的拯救**

我们最终需要计算对于所有 y_i 的似然项 p(x|y=y_i)。

这里 x 是一个多元变量，我们可以使用链式法则（没有特定的假设）递归地写出：

![图片](img/32db53e1f12e82eea6f8d4e099e6e031.png)

然后，使用条件独立性假设，乘积中的每个项都被简化为：

![图片](img/601bbfdba6128673cdb42cd20e61457f.png)

因此，请记住，仅使用条件独立性假设，我们得到：

![图片](img/903a1d7ed1370e17da0da7b79e7aa393.png)

## **第四步：在高斯假设下计算似然**

![图片](img/471bcf83d80e8979cb37f3ac43cc431c.png)

因此，为了比较一个给定样本 x 属于 3 个类别中的任何一个的概率，我们需要计算所有 p(x_j|y_i)，然后我们可以计算乘积：

![图片](img/903a1d7ed1370e17da0da7b79e7aa393.png)

因此，问题是：对于所有特征 j 和所有类别 i，我们如何计算：

![图片](img/2b3efeb71fb1820ae81afcf93de61bc8.png)

这些术语可以翻译成普通的英语：给定一个样本属于类别 y_i，样本等于 x_i 的概率是多少。

例如，p(花萼长度=1.2|setosa) 是一个 setosa 样本的花萼长度等于 1.2 的概率。

为了数值地计算这种概率，我们将依赖一个额外的假设：我们假设每个类别的分布由一个（多元）高斯分布给出。

例如，在我们的有 4 个特征的红花分类问题中，我们将假设每个类别的每个特征都遵循高斯分布。也就是说，我们只有 3 个高斯分布是针对花萼长度特征的。

![图片](img/d3bdad60fdb95a2e49c08231ed129814.png)

对于其他 3 个特征也是类似的。

## **步骤 5：估计高斯参数**

![图片](img/e0efe35cb4811531eda7eb34288f5e2d.png)

简而言之，这个过程分为两步，使用训练集来“学习”分布：

1.  将训练集按类别分为 3 个训练子集（setosa 训练样本、versicolor 训练样本和 virginica 训练样本）。

1.  估计高斯分布参数：对于这些子集的每一个，对于每个特征，计算均值和标准差。这是为了估计每个特征假设的高斯分布的真正均值和标准差，对于每个类别。

![图片](img/95b1f6d9c35c4999edca1f1c67016546.png)

## **步骤 6：预测新样本的类别**

![图片](img/78cffbe38ad18768be54bed37dfd6f94.png)

我们最终拥有了预测新样本 x 类别所需的一切。确实，我们可以使用样本的值（x_1, x_2, …）和假设的概率密度函数来计算条件概率。换句话说，在我们的高斯朴素贝叶斯背景下，我们计算：

![图片](img/0f3b573b1091d3c2394be3d0ce5e77c0.png)

由于我们已经知道了先验概率，我们可以计算、比较并选择最高概率：我们刚刚使用高斯朴素贝叶斯分类器进行了一次预测。

> [**每次我发布时都给我发邮件！**](https://mocquin.medium.com/subscribe)

## 让我们开始使用 Python 吧！

让我们使用 Python 来尝试可视化上述过程。

首先，让我们加载数据集，将其分为训练集和测试集，并使用 seaborn 绘制训练数据：

```py
%matplotlib qt
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split

X, y = load_iris(return_X_y=True, as_frame=True)
target_map = {0:"setosa",1:"versicolor",2:"virginica"}
y = y.map(target_map).astype('category')

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=3, stratify=y)

df_train = pd.concat([X_train, y_train], axis=1)
g = sns.pairplot(df_train, hue='target')
```

![图片](img/29bcb60c18256501ac55e7ac490e7340.png)

我们可以查看每个类别、每个特征的 Gaussian 拟合分布。这样我们可以检查分布实际上看起来像高斯分布，并估计它们的均值/方差。目前我们自己做这件事，但使用 scikit-learn 的 Gaussian 朴素贝叶斯模型，均值和标准差在幕后计算并存储为模型中的系数。

```py
df_melt = df_train.melt(
    id_vars=["target"], value_vars=['petal length (cm)', 'petal width (cm)', 'sepal length (cm)', 'sepal width (cm)'],
    value_name='value', var_name='feature')

g = sns.FacetGrid(df_melt, col="feature", hue="target", sharex=False, sharey=False)
g.map(sns.kdeplot, 'value', linestyle="--", legend=True)

from scipy.stats import norm

def fit_gaussian(data, color, **kwargs):
    mu, std = norm.fit(data)
    xmin, xmax = data.min(), data.max()
    x = np.linspace(xmin, xmax, 100)
    p = norm.pdf(x, mu, std)
    plt.plot(x, p, 'k', linewidth=2, color=color)
    x_max = x[np.argmax(p)]
    y_max = norm.pdf(x_max, mu, std)
    plt.text(x_max, y_max, f"({mu:.1f};{std**2:.1f})", color=color, size=8, ha='center', va='bottom')

g.map(fit_gaussian, 'value')

for ax in g.axes.flatten():
    ax.set_xlabel('')
    ax.set_ylabel('')
g.add_legend()
```

![](img/5415544898fc98677790011ba90dbf58.png)

现在我们使用 scikit-learn 的 Gaussian 朴素贝叶斯模型来进行拟合和预测。首先我们简单地导入并拟合模型。然后我们可以回顾：

+   `.class_prior_` 中的班级先验

+   `.var_` 中每个（特征/类别）的方差

+   `.theta_` 中每个（特征/类别）的均值

记住，在 scikit-learn 中，学习到的参数存储为以 _ 结尾的属性。

```py
from sklearn.naive_bayes import GaussianNB

gnb = GaussianNB()
gnb.fit(X_train, y_train)
print(gnb.class_prior_)
print(gnb.var_)
print(gnb.theta_)
```

```py
[0.33333333 0.33333333 0.33333333]
[[0.12406498 0.14367347 0.03012912 0.01106206]
 [0.26634736 0.09020408 0.21961683 0.03754269]
 [0.37859226 0.1033736  0.27714286 0.07541858]]
[[5.00408163 3.42857143 1.46122449 0.24693878]
 [5.93469388 2.75714286 4.25510204 1.32040816]
 [6.56530612 2.97755102 5.52857143 2.02653061]]
```

您可以将这些值与上面拟合分布中显示的值进行比较。

为了完整性，让我们仅使用交叉验证来估计高斯朴素贝叶斯模型在准确性方面的能力。请注意，由于特征已经是数值的，不包含缺失值或异常值，并且看起来像高斯分布，因此数据集不需要太多的预处理。

```py
from sklearn.naive_bayes import GaussianNB
from sklearn.datasets import load_iris
from sklearn.model_selection import cross_validate, StratifiedKFold

X, y = load_iris(return_X_y=True, as_frame=True)

cv_results = cross_validate(
    GaussianNB(),
    X,
    y,
    scoring="balanced_accuracy",
    cv=StratifiedKFold(n_splits=10, shuffle=True),
)

print(cv_results['test_score'])
[0.73333333 1\.         0.93333333 0.93333333 1\.         1.
 1\.         0.93333333 1\.         1\.        ]
```

对于这样一个简单的流程，这些性能相当不错！请注意，大多数朴素贝叶斯模型不公开许多超参数（如果有的话，就像这个例子一样）。对于其他数据集，如果需要，请记住添加预处理步骤。

## 总结

*如果您喜欢您所阅读的内容，请为这篇文章点赞！=)*

从这篇文章中，您应该记住以下内容：

+   朴素贝叶斯分类器使用贝叶斯定理来奠定数学基础，而朴素假设简化了它，这样我们就可以数值地计算概率。

+   对于任何新的样本，模型计算它属于所有可能类别的概率，并返回概率最高的类别（这被称为最大后验决策规则）。

+   这些模型的一个特定类型是高斯朴素贝叶斯模型，其中我们假设每个特征/类别分布是高斯的。这使我们能够轻松地学习和使用这些分布来进行后续预测。

## 奖励

在这篇文章中，我们使用了朴素贝叶斯分类器的 Gaussian 版本，但还有其他版本，如多项式、二项式或分类朴素贝叶斯分类器。它们主要在特征格式化方面有所不同（连续数值、离散数值）。有关更多信息，请参阅 scikit-learn 的文档：[`scikit-learn.org/stable/modules/naive_bayes.html`](https://scikit-learn.org/stable/modules/naive_bayes.html)。

* * *

**如果您喜欢这篇文章，请查看我的其他文章：**

> [**Sklearn 教程**](https://mocquin.medium.com/list/2e46a0e06b39)
> 
> [**科学/数值 Python**](https://mocquin.medium.com/list/9ce115122ab6)
> 
> [**时间序列的傅里叶变换**](https://mocquin.medium.com/list/ed423e3f38ad)
> 
> [**数据科学和机器学习**](https://mocquin.medium.com/list/ba3fb2206051)
