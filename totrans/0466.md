# 混合分类和数值数据的 Gower 距离

> 原文：[`towardsdatascience.com/gowers-distance-for-mixed-categorical-and-numerical-data-799fedd1080c`](https://towardsdatascience.com/gowers-distance-for-mixed-categorical-and-numerical-data-799fedd1080c)

混合分类和数值数据的 Gower 距离

### 用于聚类混合数据的距离度量

# 什么是距离度量？

很可能你已经听说过曼哈顿距离或欧几里得距离。这两个不同的度量标准提供了关于两个给定数据点距离（或不同）程度的信息。

![曼哈顿和欧几里得距离图表。图片由作者提供](img/b436193462297478abdc651d28423ff7.png)

曼哈顿和欧几里得距离图表。图片由作者提供

简而言之，**欧几里得距离**是从点 A 到点 B 的最短距离。**曼哈顿距离**计算 x 和 y 坐标之间的绝对差之和，并找到它们在网格上的距离，在这个网格上，你可以向上、向下、向左或向右移动（但不能对角移动）。

距离度量通常在**聚类算法**中起作用，例如*k-均值聚类*，它使用欧几里得距离。这是有道理的，因为为了定义簇，你必须首先知道两个数据点相似或不同的程度（即它们之间的距离）。

### 计算两点之间的距离

为了展示这个过程，我将从一个使用欧几里得距离的例子开始。

![欧几里得距离公式。图片由作者提供](img/860e668f1f30cfbe24a7b97cf110ee35.png)

[欧几里得距离公式](https://www.kdnuggets.com/2023/03/distance-metrics-euclidean-manhattan-minkowski-oh.html)。图片由作者提供

使用我上面绘制的图表，假设点 A 的坐标是（50，50），点 B 的坐标是（300，500）：

```py
d(A,B) = sqrt ((300-50)² + (500-50)²))
d(A,B) = sqrt (62,500 + 202,500)
d(A,B) ≈ 514.78
```

非常简单。好的，现在让我们来看看在 Python 数据集中这会是什么样子，其中你有一个包含多个列（特征）的数据框，并且你想要计算该 df 中两个数据点（行）之间的相似度得分。

### 人口普查收入数据中的距离

我将使用来自 UCI 机器学习仓库的[人口普查收入数据集](https://archive.ics.uci.edu/dataset/20/census+income)（CC BY 4.0）来展示接下来的所有示例。

最终，这是一个包含各种人口统计特征（如年龄、种族、性别、职业等）和二元目标变量的分类数据集，该目标变量指示该个人是否有超过$50K 的收入或≤$50K。

虽然我不会使用这个数据集进行分类任务，但它是一个展示距离度量的好例子，因为我们可以展示出**在特征上相似的数据点在目标上也会相似**。

要自己获取这些数据，请运行以下代码：

```py
from ucimlrepo import fetch_ucirepo 

# fetch dataset 
census_income = fetch_ucirepo(id=20) 

# data (as pandas dataframes) 
X = census_income.data.features 
y = census_income.data.targets 

# variable information 
print(census_income.variables) 
```

该数据集包含的一个特征变量是“Age”。在这种情况下，年龄是一个范围在 17-90 之间的数值变量。另一个数值变量是“Capital gains”。这两个变量在计算一个人的总收入时都将非常相关。

让我们看看我们能否使用这两列来获取数据点/行的距离估计。

![作者提供的图片](img/837884b9d99cfc766c42be9db59db490.png)

作者提供的图片

要找到这两个数据点之间的距离，我们需要将值传递到上面定义的方程中。

每一列将是一个维度（x 或 y），每一行将是一个数字 1 或 2。

因此，年龄列将是 x，而两个值（39，50）将是 x1 和 x2。资本收益列将对应于 y1 和 y2 值。

```py
d(Row1, Row2) = sqrt((50-39)² +
(2174-0)²))

d(Row1, Row2) = 2174.027
```

*注意总距离几乎等同于资本收益列的差异。这是因为值的年龄范围远小于资本收益值的范围。因此，在某些情况下，在计算欧几里得距离之前，您可能需要使用类似 StandardScaler 的东西对数据进行缩放。*

## Gower 距离：将分类变量添加到方程中

现在如果我们想计算这两个数据点之间的距离，同时包括分类变量，比如“workclass”和“education”呢？

这就是[Gower 距离](https://en.wikipedia.org/wiki/Gower%27s_distance)的用武之地。Gower 距离通过为数值和分类特征执行不同的距离计算，然后**在特征之间取相似度的加权平均值**来计算两个数据点之间的得分。

当计算两个分类特征之间的相似度得分时，方程非常简单。如果它们的值相等，得分是 1。如果不相等，得分是 0。

**对于两个物体（数据点）i 和 j，在比较特征 k（一个数值/连续特征）时，相似度得分是：**

![针对数值特征的 Gower 相似度得分，作者提供的图片](img/34506b9d4e79b5c6232dc1bbe6abd845.png)

Gower 相似度得分，针对数值特征。作者提供的图片

其中 R(k)是特征 k 的范围。值的绝对差除以范围，以归一化特征并得到一个介于 0 和 1 之间的值。（这将解决你在欧几里得距离中看到的问题，其中具有非常大值的特征会超过方程）。

**现在我们为每个特征都有一个得分，对于两个具有 p 个特征的物体 i 和 j，总的 Gower 距离是计算出来的：**

![来自维基百科的图片](img/65c9c50a3edebd3a1c899e1631a20382.png)

图片来自 [维基百科](https://en.wikipedia.org/wiki/Gower%27s_distance)

…其中 w(ijk)是该特征的权重（默认为 1）。

### Python 实现

[Python 实现](https://pypi.org/project/gower/)创建了一个矩阵，比较数组中的所有对象彼此之间的差异，并返回 Gower 距离。

我将展示一个小例子，以便您在转到如何在更大的数据集上工作之前，可以看到如何在 Python 中实现这一点。

```py
# Assuming you have run "pip install gower"
import gower
import numpy as np

# Define features
features = ['age', 'capital-gain', 'education', 'workclass']

# Workclass column contains some missing data in the form of "?". 
# So I removed this first
X = X.loc[X['workclass']!='?']

# Drop nulls in any other column just in case and reset index
X.dropna(inplace=True)
X.reset_index(inplace=True)

# Select only defined features
X = X[features]

# Create a small dataframe which only contains the first 2 rows of X.
# We will compare these 2 rows using Gower distance to start.
small_X = X.iloc[0:2,:]

# Convert age column to a float since capital gains is a float,
# and numerical columns should be the same data type.
small_X['age'] = small_X['age'].astype(float)

# Create gower distance matrix.
# cat_features is a list which corresponds to the indices
# of the columns. A 0 indicates that the column is numerical, and 1
# indicates it is categorical. Our first 2 columns (age and capital-gain)
# are marked as 0, and the last 2 columns (education,workclass) 
# are marked as 1
gower.gower_matrix(np.asarray(small_X),cat_features=[0,0,1,1])
```

调用 gower.gower_matrix 返回此数组：

```py
array([[0\. , 1.5],
       [1.5, 0\. ]], dtype=float32)
```

其中每个元素对应以下内容：

+   元素 [0,0] = 第 1 行和第 1 行之间的距离得分

+   元素 [0,1] = 第 1 行和第 2 行之间的距离得分

+   元素 [1,0] = 第 2 行和第 1 行之间的距离得分

+   元素 [1,1] = 第 2 行和第 2 行之间的距离得分

由于比较第 1 行与第 1 行显然会显示出它们在特征方面是相等的，因此距离将显示为 0。同样，比较第 2 行与第 2 行也是如此。比较第 2 行与第 1 行也将产生与比较第 1 行与第 2 行相同的结果，这就是为什么这些元素中的得分相同。

现在您已经了解了 Gower 距离的构建块，让我们将这个 gower.gower_matrix 函数应用于整个数据集。

```py
# Note: The census data set is over 40,000 rows. This will be 
# extremely computationally expensive. In my own code, I ran this only
# on the first 5000 rows, but it will depend on your dataset.
gower.gower_matrix(np.asarray(X),cat_features=[0,0,1,1])
```

这将返回一个矩阵，比较每一行与其他所有行及其 Gower 距离得分。

为了进一步测试 Gower 距离的有效性，让我们看看我们是否可以使用特征找到与第 1 条记录最相似的 10 条记录，然后看看它们的标签值（收入水平）是否也相似。

```py
# Take the first row of the dataset and compare it to the rest of the 
# data. Return the indices of top 10 values
gower_topn_index = gower.gower_topn(X.iloc[0:1,:], X.iloc[:,], n = 10)['index']

# Query the indices in the original df
X.iloc[gower_topn_index]
```

这些是我的结果：

![与记录 1 最相似的 10 条记录。图片由作者提供](img/3b0e0bfb76c78adb181a8beb62aa8a3f.png)

与记录 1 最相似的 10 条记录。图片由作者提供

如您所见，*与第 1 条记录最相似的记录就是那条记录本身。* 这是因为 Gower 将每条记录与每条记录进行比较。如果您想获取与记录 1 最相似的 n 条记录（不包括记录 1 本身），您最初可以获取前 n+1 条记录，然后查询 **X.iloc[gower_topn_index][1:] 而不是 X.iloc[gower_topn_index].** 这样就会从您的结果中排除那条最顶部的记录。

如果我们调用 **y.loc[gower_topn_index]**，我们可以看到与第 1 行最相似的 10 条记录的对应目标值。

![与第 1 条记录最相似的 10 条记录的目标值。图片由作者提供](img/1966c06bff8b9041ff0256af24a2bc36.png)

与第 1 条记录最相似的 10 条记录的目标值。图片由作者提供

在这里，您可以看到，在 10 条最相似的记录中，有 6 条（不包括第一条记录，即它自己）与第一条记录的收入（≤50K）相匹配。只有 3 条（9 条中的 3 条）没有匹配并超过 50K。考虑到我们只有 4 个特征，这并不太糟糕！

### 需要注意的事项

与其他机器学习算法一样，随着您添加更多特征，Gower 度量指标的准确性可能会提高，这意味着您将获得越来越相似的记录。需要注意的是，通常情况下，分类特征（因为它们将是 0 或 1，而不是介于 0 和 1 之间的连续值）会超过数值特征。

为了平衡这一点，你可以通过使用权重参数手动提高数值特征的权重进行实验。

权重参数的工作方式类似于 cat_features 参数，您传递一个列表，并为每一列指定一个权重。例如，设置 **权重 = [2,2,1,1]** 表示前两列（在我的情况下，是年龄和资本收益）作为数值将比最后两列分类特征在最终距离方程中的权重高两倍。

### 结论

如您所见，Gower 距离是一种强大的度量标准，用于计算包含混合数据类型特征的 2 个对象之间的距离。它有众多用例，从简单地找到最相似的记录到在聚类算法中使用。有关更多信息及示例，源代码可以在[这里](https://github.com/wwwjk366/gower/blob/master/gower/gower_dist.py)找到。

* * *

### 感谢阅读

> [**每当 Haden Pelletier 发布时，获取电子邮件通知**](https://medium.com/@pelletierhaden/subscribe)
