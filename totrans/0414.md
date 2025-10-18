# Python 中数值变量的特征工程技术

> 原文：[`towardsdatascience.com/feature-engineering-techniques-for-numerical-variables-in-python-4bd42e8bded7`](https://towardsdatascience.com/feature-engineering-techniques-for-numerical-variables-in-python-4bd42e8bded7)

![由 ThisisEngineering 在 Unsplash 上的照片](img/e7041762088dc60ce785d7e8e8149672.png)

照片由 [ThisisEngineering](https://unsplash.com/@thisisengineering?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上提供

特征工程是机器学习流程中的一个关键步骤，**其中原始数据被转换成更有意义的特征，有助于模型更好地理解数据中的关系**。

特征工程通常意味着对现有数据进行变换，以覆盖或创建新的数据，在机器学习和数据科学的背景下，这些数据用于训练一个能够通过这些变换表现得更好的模型。

在这篇文章中，我们将探讨使用 Python 的 Scikit-Learn 库（可以通过[BSD 3-Clause License](https://github.com/scikit-learn/scikit-learn?tab=BSD-3-Clause-1-ov-file)使用此工作）以及 Numpy 等工具的高级**数值特征工程技术**，以使你的机器学习模型更加有效。

* * *

总结来说，通过阅读这篇文章，你将了解：

+   **来自 Scikit-Learn、Numpy 和 Scipy 套件的稳健特征工程技术列表，用于提高机器学习模型的性能**

+   **对数和 Box-Cox 变换的实际应用**以规范分布和线性化数据中的关系

+   **每种技术的具体用例**以及它们如何揭示潜在模式、细化变量的表示并提高模型的可解释性

* * *

本文与 Python 中处理分类变量的指南相关，展示了如何对非数值变量进行特征工程。

> [**Python 中处理分类变量的指南**](https://towardsdatascience.com/guide-to-handling-categorical-variables-in-python-854d0b65a6ae)

## 用例

特征优化是提高机器学习模型质量的关键要素，尤其是在分析复杂数据集时。有针对性的特征工程技术的应用提供了几个优点：

1.  **揭示数据中的潜在模式**：这项技术允许你发现隐藏的关系和结构，这些关系和结构在第一眼看来并不明显。

1.  **细化变量的表示**：这个过程将原始数据转换成更适合机器学习的格式。

1.  **解决与数据的分布和内在性质相关的挑战**：这种方法解决了诸如偏度、异常值和变量可扩展性问题。

这些特征优化技术的精确实现可以显著提高机器学习模型的性能。

这些改进反映在模型性能的各个方面，从它们的预测能力到它们的可解释性。使用更高质量的特征允许模型捕捉数据中可能否则隐藏的**细微差别和复杂模式**。

**特征优化还有助于使模型更加鲁棒和可泛化**，这对于实际应用至关重要，并减少了过拟合的可能性。

让我们从一些有用的特征工程技术开始。

## 归一化

可能是数据科学家首先学习的第一个数值特征工程技术——**归一化（也称为*缩放*）是一种通过减去平均值并除以标准差来改变变量的方法。**

**执行这种转换意味着结果变量将具有均值为 0、标准差和方差为 1。**

在机器学习，尤其是深度学习中，将变量限制在特定值之间（比如说，仅限于 0 和 1）有助于模型更快地收敛到最优解。

这种技术是一种学习到的转换——因此我们使用训练数据来推导出正确的值和，然后这些值用于在应用新数据时执行转换。

应该注意的是，这种**转换不会改变分布**，但会重新缩放值。

### 实际应用

我们将使用著名的 Sklearn *wine dataset*进行分类任务。我们将使用和未使用混淆矩阵归一化，通过 Sklearn 比较性能。

```py
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.datasets import load_wine
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import confusion_matrix
import numpy as np

X, y = load_wine(return_X_y=True)

# Split the data into training and test sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.30, random_state=42)

# Function to train the model and get the confusion matrix
def get_confusion_matrix(X_train, X_test, y_train, y_test):
    model = KNeighborsClassifier(n_neighbors=5)
    model.fit(X_train, y_train)
    y_pred = model.predict(X_test)
    return confusion_matrix(y_test, y_pred)

# Get the confusion matrix without normalization
cm_without_norm = get_confusion_matrix(X_train, X_test, y_train, y_test)

# Normalize the data
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Get the confusion matrix with normalization
cm_with_norm = get_confusion_matrix(X_train_scaled, X_test_scaled, y_train, y_test)

# Create the figure with two side-by-side subplots
fig, (ax1, ax2) = plt.subplots(1, 2, figsize=(20, 8))

# Function to create the heatmap
def plot_heatmap(ax, cm, title):
    sns.heatmap(cm, annot=True, fmt='d', cmap='viridis', ax=ax, cbar=False)
    ax.set_title(title, fontsize=16, pad=20)
    ax.set_xlabel('Predicted', fontsize=12, labelpad=10)
    ax.set_ylabel('Actual', fontsize=12, labelpad=10)

# Plot the heatmaps
plot_heatmap(ax1, cm_without_norm, 'Confusion MatrixnWithout Normalization')
plot_heatmap(ax2, cm_with_norm, 'Confusion MatrixnWith Normalization')

# Add a common colorbar
cbar_ax = fig.add_axes([0.92, 0.15, 0.02, 0.7])
sm = plt.cm.ScalarMappable(cmap='viridis', norm=plt.Normalize(vmin=0, vmax=np.max([cm_without_norm, cm_with_norm])))
fig.colorbar(sm, cax=cbar_ax)

# Adjust the layout and display the plot
plt.tight_layout(rect=[0, 0, 0.9, 1])
plt.show()
```

![](img/641fc9b80a1d1aeee159364ba6e896f6.png)

改进量大约为 30%——对于某些算法，归一化有如此大的影响，不正确地应用它对数据科学家来说是一个严重的错误。

> 归一化也有变体。在 Sklearn 中，这些被称为`[RobustScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.RobustScaler.html?ref=diariodiunanalista.it#sklearn.preprocessing.RobustScaler)`和`[MinMaxScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.MinMaxScaler.html?ref=diariodiunanalista.it#sklearn.preprocessing.MinMaxScaler)`。

Sklearn 示例中提供了一个更复杂的图表，显示了`KNNClassifier`模型的分类边缘。

![`scikit-learn.org/stable/auto_examples/preprocessing/plot_scaling_importance.html`](img/ce0937dee9198453fbf9030ca43f6725.png)

[`scikit-learn.org/stable/auto_examples/preprocessing/plot_scaling_importance.html`](https://scikit-learn.org/stable/auto_examples/preprocessing/plot_scaling_importance.html?ref=diariodiunanalista.it)

## 多项式特征

多项式特征对于将非线性引入线性模型非常有用。Scikit-Learn 的 `PolynomialFeatures` 类允许您生成多项式特征以及变量之间的交互项。

+   _x_²（平方）

+   _x_³

+   _x_⁴

+   等等

对于具有多个特征（x_1, x_2, …, x_n）的模型，也可以创建交互项：

+   _x__1 × _x__2

+   _x__1² × _x__2

+   _x__1 × _x__2²

等等。

主要目标是允许线性模型在不改变底层算法的情况下学习数据中的非线性关系。

![`scikit-learn.org/stable/modules/generated/sklearn.preprocessing.PolynomialFeatures.html`](img/86ba07eabf0913eeb6b09f3481c64e42.png)

[`scikit-learn.org/stable/modules/generated/sklearn.preprocessing.PolynomialFeatures.html`](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.PolynomialFeatures.html?ref=diariodiunanalista.it)

它们的优势主要在于可以显著增加模型灵活性，**甚至允许线性模型捕捉数据中的非线性关系**。这转化为：

+   能够在特征空间中建模复杂的曲线和曲面

+   在本质上非线性数据上可能对模型性能产生积极贡献

+   该模型在捕捉非线性关系的同时，保持了线性底层结构。这使得可以使用熟悉的分析工具，并且比复杂非线性模型更容易解释系数，尽管随着多项式度数的增加，这种简单性会降低。

另一个关键优势是能够揭示变量之间的隐藏交互。在物理或经济学等领域，关系通常是非线性时，此功能尤其有价值。

至于缺点，然而

1.  它迅速增加了数据集的维度，为算法提交的每个特征创建额外的列

1.  如果过度使用，可能会导致过拟合

1.  它需要更多的计算资源，这正是因为需要处理更多的特征

从实际角度来看，由于 Python 中的 Sklearn，多项式特征的实现相对简单。我们很快就会看到如何实现它。

### 实际应用

`PolynomialFeatures` 是一个 Scikit-learn 类，用于生成多项式特征。它位于 `sklearn.preprocessing` 模块中。

该对象将一维输入数组转换为包含所有指定度数的多项式项的新数组。例如，如果原始特征是 [a, b]，且 degree=2，则生成的特征将是 [1, a, b, a², ab, b²]。

对象的参数如下：

+   **degree**（整数，默认=2）：多项式的度数。确定生成的多项式项的最大度数。

+   **interaction_only**（布尔值，默认=False）：如果为 True，则仅生成交互项。不会生成单个特征的幂。

+   **include_bias** (布尔值，默认=True)：如果为 True，则包括一列 1s（偏差项）。当使用结果与没有单独截距项的模型一起使用时很有用。

+   **order** (C 或 F，默认=C)：确定特征的输出顺序。C 表示 C 样式顺序（最后特征变化最快），‘F’表示 Fortran 样式顺序。

下面是一个如何在 Sklearn 中实现该对象的示例。

```py
from sklearn.preprocessing import PolynomialFeatures
import numpy as np

X = np.array([[1, 2], [3, 4]])
poly = PolynomialFeatures(degree=2, include_bias=False)
X_poly = poly.fit_transform(X)

print(X_poly)
# Output: [[1\. 2\. 1\. 2\. 4.]
#          [3\. 4\. 9\. 12\. 16.]]

print(poly.get_feature_names(['x1', 'x2']))
# Output: ['x1', 'x2', 'x1²', 'x1 x2', 'x2²']
```

现在，这些特征可以告知机器学习模型，并可能帮助其表现更好。

## FunctionTransformer

`[FunctionTransformer](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.FunctionTransformer.html)` 是 Scikit-learn 中的一个多功能工具，允许你在数据转换过程中加入自定义函数。**它允许你将任意函数应用于数据，作为预处理或特征工程流程的一部分**。本质上，它将 Python 函数转换为一个“转换器”对象（不同于深度学习模型，而是 Sklearn 的[一个](https://scikit-learn.org/stable/modules/preprocessing.html)），该对象与 Scikit-learn API 兼容。

`FunctionTransformer` 以 Python 函数为主要输入，创建一个转换器对象，当应用于数据时执行该函数。它也可以与其他转换器或 Scikit-learn 管道结合使用。

一个具体的例子是将对象应用于时间序列以提取三角特征。

```py
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(12, 4))
average_week_demand = df.groupby(["weekday", "hour"])["count"].mean()
average_week_demand.plot(ax=ax)
_ = ax.set(
    title="Average hourly bike demand during the week",
    xticks=[i * 24 for i in range(7)],
    xticklabels=["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"],
    xlabel="Time of the week",
    y
```

![`scikit-learn.org/stable/auto_examples/applications/plot_cyclical_feature_engineering.html?ref=diariodiunanalista.it#data-exploration-on-the-bike-sharing-demand-dataset`](img/7f3bd7f0f82d6eece5f18da93e040e8a.png)

[`scikit-learn.org/stable/auto_examples/applications/plot_cyclical_feature_engineering.html?ref=diariodiunanalista.it#data-exploration-on-the-bike-sharing-demand-dataset`](https://scikit-learn.org/stable/auto_examples/applications/plot_cyclical_feature_engineering.html?ref=diariodiunanalista.it#data-exploration-on-the-bike-sharing-demand-dataset)

`FunctionTransformer` 的典型用法可见于

+   创建复杂或特定领域的特征

+   对数据应用不寻常的数学运算

+   将现有的预处理逻辑集成到 Scikit-learn 管道中

`FunctionTransformer` 然后充当自定义 Python 函数和 Scikit-learn 函数之间的桥梁，在数据预处理和特征工程中提供灵活性。

### 实际应用

让我们将函数应用于对上述时间序列进行三角变换

```py
import numpy as np
import pandas as pd

from sklearn.preprocessing import FunctionTransformer

import matplotlib.pyplot as plt

def sin_transformer(period):
    return FunctionTransformer(lambda x: np.sin(x / period * 2 * np.pi))

def cos_transformer(period):
    return FunctionTransformer(lambda x: np.cos(x / period * 2 * np.pi))

hour_df = pd.DataFrame(
    np.arange(26).reshape(-1, 1),
    columns=["hour"],
)
hour_df["hour_sin"] = sin_transformer(24).fit_transform(hour_df)["hour"]
hour_df["hour_cos"] = cos_transformer(24).fit_transform(hour_df)["hour"]
hour_df.plot(x="hour")
_ = plt.title("Trigonometric encoding of the 'hour' feature")
```

![Image by author.](img/3fa90ee9b798b6df71a7532eec6a7aa2.png)

图像由作者提供。

这只是应用示例之一，正是因为这个对象在时间序列中得到了广泛的应用。

## KBinsDiscretizer

`KBinsDiscretizer`是 Scikit-learn 中的一个预处理类，旨在**将连续特征转换为离散的类别特征**。这个过程被称为离散化、量化或分箱。具有连续特征的某些数据集可以从离散化中受益，因为它可以将具有连续属性的数据库转换为仅具有名义属性的数据库。

其目标是将连续变量的范围划分为特定数量的区间（或区间）。**然后，每个原始值被替换为它所属区间的标签**。

该算法的工作原理如下：

+   分析连续特征的分布

+   根据这个分布创建预定义数量的区间

+   将每个原始值分配到适当的区间

+   用区间标签或区间的独热编码替换原始值

关键参数：

**n_bins**：要创建的区间数量。可以是整数或整数数组，用于每个特征的区间数量。

**encode**：编码区间的方法（onehot、ordinal 或 onehot-dense）。

+   **onehot**：使用独热编码对转换后的结果进行编码，并返回一个稀疏矩阵。忽略的特征始终堆叠在右侧。

+   **onehot-dense**：使用独热编码对转换后的结果进行编码，并返回一个“密集”数组（即，不是稀疏格式）。

+   **ordinal**：返回作为整数值的区间编码。

**strategy**：定义区间边界的策略（均匀、分位数或 kmeans）。

+   **uniform**：创建宽度相等的区间。

+   **quantile**：为每个特征创建包含相同数量点的区间。

+   **kmeans**：使用 k-means 聚类定义区间。

一些考虑因素：

+   区间数量和策略的选择可以显著影响结果。

+   这可能导致信息丢失，尤其是在区间较少的情况下（例如，当我们用少量组绘制直方图时）。

+   对非正态分布或非线性关系敏感的算法很有用。

### 实际应用

我们将通过查看线性回归和决策树在学习连续和离散模式时的性能来查看其应用。

我们将创建一个由随机但半线性数字组成的假数据集，将模型应用于连续数据，然后是具有离散特征的相同数据集。

```py
import matplotlib.pyplot as plt
import numpy as np
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import KBinsDiscretizer
from sklearn.tree import DecisionTreeRegressor

# Setting the random number generator for reproducibility
rnd = np.random.RandomState(42)

# Creating the dataset
X = rnd.uniform(-3, 3, size=100)  # 100 points between -3 and 3
y = np.sin(X) + rnd.normal(size=len(X)) / 3  # Sine function with added noise
X = X.reshape(-1, 1)  # Reshape to the correct format for sklearn

# Applying KBinsDiscretizer
discretizer = KBinsDiscretizer(n_bins=10, encode="onehot")
X_binned = discretizer.fit_transform(X)

# Preparing for visualization
fig, (ax1, ax2) = plt.subplots(ncols=2, sharey=True, figsize=(12, 5))
line = np.linspace(-3, 3, 1000).reshape(-1, 1)  # Points for plotting

# Function to train and plot models
def train_and_plot(X_train, X_plot, ax, title):
    # Linear regression
    linear_reg = LinearRegression().fit(X_train, y)
    ax.plot(line, linear_reg.predict(X_plot), linewidth=2, color="green", label="Linear Regression")

    # Decision tree
    tree_reg = DecisionTreeRegressor(min_samples_split=3, random_state=0).fit(X_train, y)
    ax.plot(line, tree_reg.predict(X_plot), linewidth=2, color="red", label="Decision Tree")

    # Original data
    ax.plot(X[:, 0], y, "o", c="k", alpha=0.5)
    ax.legend(loc="best")
    ax.set_xlabel("Input Feature")
    ax.set_title(title)

# Plot for original data
train_and_plot(X, line, ax1, "Results Before Discretization")
ax1.set_ylabel("Regression Output")

# Plot for discretized data
line_binned = discretizer.transform(line)
train_and_plot(X_binned, line_binned, ax2, "Results After Discretization")

plt.tight_layout()
plt.show()
```

![图片由作者提供。](img/f11bcf36ab17c417ac55aa9e5f685360.png)

图片由作者提供。

离散化后，线性回归的改进显著，更好地捕捉非线性。决策树的变化较小，因为它已经能够处理非线性。这个例子说明了离散化如何帮助线性模型捕捉非线性关系，**可能在某些场景中提高性能**。

## **对数变换**

对数变换的主要优势在于其压缩值范围的能力，这对于具有高变异或异常值的数据尤其有用。

+   **范围压缩**：对数变换减少了最大值之间的距离，同时保持较小值相对不变。这有助于归一化偏斜分布，使右尾分布更加对称，并接近正态分布。

+   **线性化**：它可以线性化非线性关系。例如，它将指数关系转换为线性关系，从而简化分析并提高模型在变量之间假设线性关系时的性能。

+   **处理异常值**：变换有效地管理极端数据，允许在不删除异常值的情况下处理异常值，从而保留可能重要的信息。

+   **数学定义**：最常见的对数变换使用自然对数（底数为 e），定义为 *y*=*ln*(*x*)，其中 *x* 是原始值，*y* 是变换后的值。请注意，此变换仅对 *x* 的正值定义，如果存在零或负值，可能需要添加常数。

+   **特征缩放**：它可以作为特征缩放技术使用，补充或替换标准化或最小-最大归一化等方法。此外，它还可以提高如线性回归等模型的性能，这些模型从具有更对称分布的特征中受益。

### 实际应用

在机器学习中，当您想要归一化一个非自然分布的分布时，通常会使用对数变换。

例如，**一个不服从正态分布的知名变量是年度收入** - 通常您希望对这个变量进行建模以提供价值预测，但处理这个分布并不方便，尤其是如果您使用不正确地建模非线性数据的算法。

通过对数变换，使用 numpy，可以趋向于正态分布，使变量更容易预测。

```py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Create an example dataset with positively skewed values
np.random.seed(42)
data = {
    'Income': np.random.exponential(scale=50000, size=1000)  # Exponential distribution to simulate skewness
}
df = pd.DataFrame(data)

# Create a figure with two side-by-side subplots
fig, axes = plt.subplots(1, 2, figsize=(15, 5))

# Plot of the original distribution
axes[0].hist(df['Income'], bins=50, color='blue', alpha=0.7)
axes[0].set_title('Original Income Distribution')
axes[0].set_xlabel('Income')
axes[0].set_ylabel('Frequency')

# Apply the logarithmic transformation
df['Log_Income'] = np.log1p(df['Income'])  # log1p is equivalent to log(x + 1)

# Plot of the transformed distribution
axes[1].hist(df['Log_Income'], bins=50, color='green', alpha=0.7)
axes[1].set_title('Log-transformed Income Distribution')
axes[1].set_xlabel('Log_Income')
axes[1].set_ylabel('Frequency')

# Show the plot
plt.tight_layout()
plt.show()
```

![图片由作者提供。](img/fcd21029b8d9a902014f53ea8eae263e.png)

图片由作者提供。

## PowerTransformer

`PowerTransformer`是 Sklearn `preprocessing`模块，其中包含用于使数据更接近高斯分布的逻辑。这对于与异方差性（即非恒定方差）相关的问题或需要正态性的其他情况很有用。

目前，`PowerTransformer`支持 Box-Cox 和 Yeo-Johnson 变换。通过最大似然（对数似然）估计最佳参数以稳定方差和最小化偏度。

Box-Cox 需要输入数据严格为正数，而 Yeo-Johnson 则支持正负数据。

在机器学习的背景下，这些变换解决了几个常见的挑战：

+   **数据标准化**：许多机器学习算法，如线性回归、神经网络和某些聚类方法，假设数据遵循正态分布。PowerTransformer 可以将偏斜或重尾分布转换为更接近高斯分布的形状，从而提高这些模型的表现。

+   **方差稳定化**：在真实数据集中，特征值的方差往往随着其大小而变化，这种现象称为异方差性。这可能会影响许多算法的有效性。PowerTransformer 有助于稳定方差，使其在不同特征值范围内更加一致。

+   **关系线性化**：一些算法，如线性回归，假设变量之间存在线性关系。PowerTransformer 可以将非线性关系线性化，从而扩大这些模型在更复杂数据集上的适用性。

### **Box-Cox 变换**

Box-Cox 变换是一族幂变换，它可以稳定方差并使数据更接近正态分布。它在数学上定义为：

+   *y*(λ) = (_y_λ – 1) / λ如果*y* ≠ 0

+   *y*(λ) = log(*y*)如果*y* = 0

其中：

+   *x*是原始值，

+   *y*是变换后的值，

+   λ是变换参数

Box-Cox 变换应用于正数数据，并需要从数据中估计参数λ以找到最佳变换，从而标准化数据。

> `PowerTransformer`的行为类似于 Sklearn Estimator，并支持`.fit()`和`.transform()`方法。

我不会详细介绍 Yeo-Johnson 变换——只需知道它基于 Box-Cox 变换并允许负值。

### 实际应用

如前所述，Yeo-Johnson 变换基于 Box-Cox 变换，但 lambda 可以取的值可以变化。这使得变换在本质上有所不同，因为它们可以给出不同的结果。

在 Python 中，只需将您的变换方法之一作为字符串传递给`PowerTransformer`对象

```py
import numpy as np
import matplotlib.pyplot as plt
from sklearn.preprocessing import PowerTransformer

# Generate data with both positive and negative values
np.random.seed(42)
data_positive = np.random.exponential(scale=2, size=1000)  # Positive values
data_negative = -np.random.exponential(scale=0.5, size=200)  # Negative values
data = np.concatenate([data_positive, data_negative])  # Combine positive and negative data

# Create two instances of PowerTransformer: one for Yeo-Johnson and one for Box-Cox for comparison
pt_yj = PowerTransformer(method='yeo-johnson', standardize=False)  # Yeo-Johnson transformation
pt_bc = PowerTransformer(method='box-cox', standardize=False)  # Box-Cox transformation

# Apply the transformations
data_yj = pt_yj.fit_transform(data.reshape(-1, 1))  # Apply Yeo-Johnson transformation

# Box-Cox requires positive data, so we add an offset to make all values positive
data_offset = data - np.min(data) + 1e-6  # Offset to ensure all values are positive
data_bc = pt_bc.fit_transform(data_offset.reshape(-1, 1))  # Apply Box-Cox transformation

# Visualize the results
fig, (ax1, ax2, ax3) = plt.subplots(1, 3, figsize=(18, 5))

# Histogram of original data
ax1.hist(data, bins=50, edgecolor='black')
ax1.set_title("Original Data")
ax1.set_xlabel("Value")
ax1.set_ylabel("Frequency")

# Histogram of data after Yeo-Johnson transformation
ax2.hist(data_yj, bins=50, edgecolor='black')
ax2.set_title("Yeo-Johnson Transformation")
ax2.set_xlabel("Value")

# Histogram of data after Box-Cox transformation
ax3.hist(data_bc, bins=50, edgecolor='black')
ax3.set_title("Box-Cox Transformation")
ax3.set_xlabel("Value")

plt.tight_layout()
plt.show()
```

![作者提供的图片](img/3404c7d1c951e433c04f4307fda6d4fa.png)

作者提供的图片。

## QuantileTransformer

分位数变换将变量的分布映射到另一个目标分布。使用 Sklearn 的`QuantileTransformer`类，可以将非正态分布转换为所需的分布。

考虑任何事件的分布——在这个分布中的每个事件都将与其发生的概率相关联。这种行为由累积密度函数（CDF）定义，该函数对于每个分布都是不同的。

分位数函数是 CDF 的逆函数：CDF 是一个返回值等于或小于给定值的概率的函数，而 PPF 是这个函数的逆函数，**返回等于或小于给定概率的值**。

在**异常值检测**的背景下，`QuantileTransformer`可以用来变换数据，使其更易于观察。通过将数据变换为均匀分布，异常值将被映射到分布的极端，**使其与内点更易于区分**。

如果有足够的训练样本（数千个），`QuantileTransformer`可以将任何任意分布强制转换为高斯分布。由于它是一种非参数方法，因此比参数方法（Box-Cox 和 Yeo-Johnson）更难以解释。

### 实际应用

Sklearn 再次通过专门的`QuantileTransformer`对象帮助我们，它有一个重要的参数：output_distribution，可以接受“uniform”或“normal”的值。这些表示数据映射到的分布。

```py
import numpy as np
from sklearn.preprocessing import QuantileTransformer
import matplotlib.pyplot as plt

# Create a sample dataset with a skewed distribution
np.random.seed(0)
data = np.random.exponential(scale=2, size=(1000, 1))  # Exponential distribution

# Initialize the QuantileTransformer
quantile_transformer = QuantileTransformer(n_quantiles=100, output_distribution='normal')

# Apply the transformation
data_transformed = quantile_transformer.fit_transform(data)

# Visualize the original and transformed data
plt.figure(figsize=(12, 6))

# Histogram of original data
plt.subplot(1, 2, 1)
plt.hist(data, bins=50, color='blue', edgecolor='black')
plt.title("Original Data (Exponential)")

# Histogram of transformed data
plt.subplot(1, 2, 2)
plt.hist(data_transformed, bins=50, color='green', edgecolor='black')
plt.title("Transformed Data (Normal)")

plt.show()
```

![图片由作者提供。](img/469780f9cdced93d1961d9cc52d8a10d.png)

图片由作者提供。

## 变换示例：从特定分布到正态分布

下面是一个图形可视化，比较了不同的非正态分布及其相对变换，涉及了我们探索的一些技术。

我使用了[Sklearn 文档](https://scikit-learn.org/stable/auto_examples/preprocessing/plot_map_data_to_normal.html)中的图像作为参考，修改了图形的顺序，以便更容易阅读。

![图片由作者提供。](img/f866c994fc6bbf8bf6e1eb9b53ca9d45.png)

图片由作者提供。

这张图像突出了某些变换的限制，这些变换并不总是成功的。例如，对于双峰分布，除了分位数变换外，所有尝试将其转换为正态曲线的尝试都失败了。

## 主成分分析

PCA 将一组可能相关的变量转换为一组线性不相关的变量，称为主成分。这些主成分按顺序排列，使得前几个包含原始变量中大部分的方差。

如果你对 PCA 是什么感兴趣，我写了一篇详细的文章👇

> [**使用 Sklearn、Pandas 和 Matplotlib 的 Python 中 PCA 的介绍**](https://towardsdatascience.com/introduction-to-pca-in-python-with-sklearn-pandas-and-matplotlib-476880f30238)

在特征工程的情况下，PCA 可以用来**在保留大部分信息的同时减少特征的数量**。这可能会减少数据中的噪声和低级相关性，这些相关性可能会使模型混淆。

作为一种降维技术，PCA 应该用来压缩数据集而不是扩展它。PCA 可以提取一些潜在特征，这些特征是隐藏的或影响数据的潜在因素。

例如，如果你有一个图像数据集，你可以使用 PCA 来找到代表图像中物体形状、颜色或纹理的特征。这些潜在特征可以帮助你更好地理解数据并改进你的机器学习模型。

### 实际应用

PCA 作为特征工程的一个应用是在处理图像和计算机视觉领域。

让我们以 Sklearn _lfw*people* 数据集中存在的随机人脸为例，[其许可为开放且可商业使用](https://vis-www.cs.umass.edu/lfw/)。可以使用截断 SVD（一种与 PCA 非常相似的压缩技术）来提取关键图像特征，如边缘、阴影和主要物体的位置，为机器学习模型提供建模的相关信息。

这种方法的典型应用是对图像进行归一化，使系统对光照或其他条件的变化更加鲁棒——这使得减少的人脸成为最终面部识别的基础。

显然，这种方法也适用于表格数据。

![从 Sklearn 的公开 LFW 数据集中随机选取的图像](img/a96c1734e3f5af1eb69c4bc4411948bd.png)

从 Sklearn 的公开 LFW 数据集中随机选取的图像

创建此可视化的 Python 代码：

```py
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import fetch_lfw_people
from sklearn.decomposition import TruncatedSVD

# Load the Labeled Faces in the Wild dataset
lfw_people = fetch_lfw_people(min_faces_per_person=70, resize=0.4)
X = lfw_people.data
n_samples, h, w = lfw_people.images.shape

print(f"Dataset dimensions: {X.shape}")

# Number of components to use for reduction
n_components = 50

# Apply TruncatedSVD
svd = TruncatedSVD(n_components=n_components, random_state=42)
X_transformed = svd.fit_transform(X)

# Function to reconstruct an image
def reconstruct_image(svd, X_transformed):
    return np.dot(X_transformed, svd.components_)

# Reconstruct all images
X_reconstructed = reconstruct_image(svd, X_transformed)

# Function to display original and reduced faces transposed
def plot_transposed_original_and_reduced(X_original, X_reduced, n_faces=5):
    fig, axes = plt.subplots(2, n_faces, figsize=(3*n_faces, 6))
    random_indices = np.random.choice(X_original.shape[0], n_faces, replace=False)

    for i, idx in enumerate(random_indices):
        # Original face
        axes[0, i].imshow(X_original[idx].reshape(h, w), cmap='gray')
        axes[0, i].set_title(f'Face {i+1}nOriginal')
        axes[0, i].axis('off')

        # Reduced face
        axes[1, i].imshow(X_reduced[idx].reshape(h, w), cmap='gray')
        axes[1, i].set_title(f'Reducedn({n_components} comp.)')
        axes[1, i].axis('off')

    plt.tight_layout()
    plt.show()

# Display original and reduced faces transposed
plot_transposed_original_and_reduced(X, X_reconstructed)

# Calculate and print the mean reconstruction error
mse = np.mean((X - X_reconstructed) ** 2)
print(f"nMean reconstruction error (MSE): {mse:.4f}")

# Print the cumulative explained variance
explained_variance_ratio = svd.explained_variance_ratio_
cumulative_variance_ratio = np.cumsum(explained_variance_ratio)
print(f"nCumulative explained variance with {n_components} components: {cumulative_variance_ratio[-1]:.4f}")

# Display the first components
n_components_show = min(10, n_components)
components = svd.components_[:n_components_show].reshape((n_components_show, h, w))
fig, axes = plt.subplots(2, 5, figsize=(15, 6))
for i, ax in enumerate(axes.flat):
    if i < n_components_show:
        ax.imshow(components[i], cmap='gray')
        ax.set_title(f'Component {i+1}')
    ax.axis('off')
plt.tight_layout()
plt.show()
```

## 结论

本文探讨了针对数值数据的几种高级特征工程技术，强调了它们在提高机器学习模型性能中的关键作用。讨论的方法包括：

+   归一化

+   多项式特征

+   FunctionTransformer

+   KBinsDiscretizer

+   对数变换

+   PowerTransformer（Box-Cox 和 Yeo-Johnson）

+   QuantileTransformer

+   PCA

每种技术都提供特定的优势，适用于特定类型的数据和问题。选择最合适的转换取决于数据的性质、要解决的问题以及选定的模型。没有一种适合所有情况的解决方案，因此实验和验证是必不可少的。
