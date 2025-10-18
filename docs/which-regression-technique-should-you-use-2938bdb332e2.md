# 你应该使用哪种回归技术？

> 原文：[`towardsdatascience.com/which-regression-technique-should-you-use-2938bdb332e2`](https://towardsdatascience.com/which-regression-technique-should-you-use-2938bdb332e2)

当你在某个领域工作足够长的时间后，**有一些课程**、概念、教训和老师，你将永远铭记在心。

例如，我的妈妈是一位老师，她记得第一次让她对哲学产生兴趣的代课老师。我的跆拳道大师将永远记得他小时候上的第一堂跆拳道课以及他内心激动的情绪。

我是一名**机器学习工程师**。从专业角度来说，机器学习是我最热爱的事情，可能也是我了解得最好的学科。

我将永远铭记的一个例子是在我本科期间，我的第一位机器学习教授描述了**分类**和**回归**之间的区别。一个分类任务的例子是根据电子邮件的文本判断**是否为垃圾邮件**。一个回归任务的例子是根据其特征**预测房屋价格**（例如大小、位置等）。

我们将一组**特征**定义为具有 k 列和 n 行的矩阵（表格）**X**。在分类和回归任务中，输出是一个具有 n 个条目的向量**y**（与**X**的行数相同）。区别在于，在分类任务中，**y**的条目是整数。参考之前的例子，**y_1=0**表示第一封电子邮件不是垃圾邮件，**y_1=1**表示第一封电子邮件是垃圾邮件。在回归任务中，**y**的条目是**实数**。参考房价的例子，**y_1 = 123780**表示我们想要预测的房屋 1 的价格是 123780。

现在，**回归任务可以通过多种方式来处理**。实际上，有**很多**方式……可能处理方式太多了。如果我们有这么多方法来解决一个问题，选择正确的方法可能会非常困难。随着 AI 的爆炸式发展和点击诱饵标题，选择最佳方法变得越来越困难，因为许多文章和论文声称拥有每个回归问题的**终极解决方案**（***购买我的课程以获取代码出售!!!!**）。

事实上，**每个数据集**都应该使用一个**特定的算法**来解决，这取决于数据的**特定属性**和我们想要实现的**特定要求**。

这篇博客文章旨在基于以下内容提供一个用户友好的指南：

+   数据集的**线性/多项式线性**

+   数据集的**复杂性**

+   数据集的**维度**（列数）

+   需要一个**概率性**的**输出**

为了这次研究，我们将只考虑传统的机器学习方法（不涉及神经网络），因为我们主要关注小型合成数据集。

你准备好摇滚了吗？🎸 让我们开始吧。

## 1. 回归分类法

这是我们可以在回归任务中使用的一种“经验法则”分类法：

![图片](img/199100016f867688082f7f07b6facc29.png)

或者，用文字来说：

***X 和 y 之间的关系是线性的还是多项式的？***

**是**：

**k 是否很小？**（其中 k 指的是预测器的数量）

**是**：使用**线性/多项式回归**。

**不**：使用**主成分回归器**。

**否**：

***是否需要概率输出？***

**是**：使用**高斯过程回归（GPR）**。

**否**：使用**支持向量机（SVM）**。

在这篇文章中，我将首先用文字描述这些方法，然后使用 Python 进行演示。

## 2. 线性/多项式回归

让我们从**线性/多项式回归**开始。

![由作者制作的图片](img/a6b56f8cf1da306d2488134de8d6ae8f.png)

由作者制作的照片

### 2.1 解释

这可能是我们拥有的最简单的回归案例，它发生在输入矩阵**X**与我们的目标（输出）**Y**线性相关的情况下。

换句话说，如果我们有我们的**X**矩阵，并且我们想要找到**Y**，我们的估计将是：

![图片](img/24be34fe6f82952d513f66affd767b9e.png)

其中**W**是权重矩阵，w_0 是所谓的截距。

关于是否将此方法视为机器学习方法还是仅仅是一种统计解决方案，存在很多争议。这是因为最优权重矩阵**W**（以及截距 w_0）是通过一种称为**最优最小二乘法（OLS）**的方法找到的。这种方法为我们提供了**W**的最优值的非常简单的方程，即：

![图片](img/d8b7cb34b4cf5e1a62c09b35cf173f35.png)

因此，最优权重集不是通过迭代或数值方法（如标准机器学习方法）解决的。因此，这种方法可以被认为是一种纯粹统计的、非常简单的方法。**尽管简单**，该方法在输入和输出通过线性或多项式依赖关系相关联的情况下，对线性和多项式情况都工作得非常好。

在**多项式**依赖的情况下，我们可以应用上面看到的完全相同的方程，但我们需要将**X**转换成一个多项式特征的矩阵。这意味着在**X**中创建额外的列，这些列代表原始特征的幂（例如，X²，X³等），直到达到所需的多项式度数。

### 2.2 代码

有很多笔记本详细解释了线性回归，并且从零开始实现**[线性回归](https://towardsdatascience.com/linear-regression-from-scratch-cd0dee067f72)**是一个非常好的练习。

话虽如此，线性回归和多项式回归的代码都非常简单。

对于线性回归，

1.  模拟**X 数组（从 1 到 20，100 个点）**

1.  模拟相应的**Y 数组**

1.  从**sklearn**中调用**LinearRegression**对象

1.  进行**绘图**和**打印可视化**

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D1&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D1&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D1&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D1&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D2&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D2&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D2&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D2&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

对于**多项式回归**，唯一的不同之处在于在步骤 1 和 2 之间有一个额外的步骤，其中矩阵**X**被转换为一个矩阵**X_poly**，其中**X_poly = [X, X², X³ …, X^k]**。

正如我们之前所说的，我们本质上是在多项式数据上训练一个线性模型。这是一个三次多项式的例子：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D4&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D4&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D4&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D4&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

这就是图表：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D5&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D5&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D5&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook%2Fv%2F4%26cellId%3D5&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

## 3. 主成分回归器

![由作者制作的照片](img/889548b6881b2f54e162c31e8e5e5566.png)

由作者制作的照片

### 3.1 解释

现在，存在这样的情况，即你的数据集有大量的列（维度），我们称之为“**k**”。

在这种情况下（或者 k-ase？哈哈），可能你的目标**Y**与数据集的一个**主成分分析**（PCA）成分相关。

> *主成分分析（PCA）是一种广泛使用的降维技术，它确定了数据变化最大的方向（主成分）。它将原始变量转换成一组新的正交变量（主成分），这些变量之间不相关，有效地降低了维度，同时保留了数据中的大部分方差。我在**[这篇文章](https://medium.com/towards-data-science/hands-on-image-compression-using-principal-component-analysis-with-python-1cd6cad72366)**中结合实际经验谈到了 PCA。*

例如，让我们考虑一个 k=2 的情况。我知道这有点奇怪，因为这个方法通常用于较大的 k 值，但我只是这样做，因为可视化 2D 图比可视化 1000D 图更容易 :) 

### 3.2 代码

因此，在这种情况下，对于二维，我们假设第一个维度与第二个维度线性相关，如下所示：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D1&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D1&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D1&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D1&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

在这一点上，我们要做的是将 PCA 拟合到这个二维数据集上。我们可以用几行代码来完成这个操作：

1.  调用 sklearn 中的 PCA

1.  将其拟合到数据集 **X**

1.  将数据集进行转换，并将结果存储在另一个变量 **X_PCA** 中

[Jovian](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D2&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D2&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

这就是图表，正如我们所见，这两个变量现在并不相关（如果 PCA 做得好，就应该是这样）：

[Jovian](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D3&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D3&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

现在这个玩具示例中，让我们考虑这样一个情况，我们的目标变量**Y**与主成分分析的第二主成分相关。在这种情况下，如果我们只是尝试进行线性回归，那我们就麻烦了（就像年轻人说的那样），因为这看起来是这样的：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D4&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D4&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D4&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D4&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

**没有机会**从这个糟糕的家伙中得到任何线性回归。尽管如此，如果我们绘制 PCA 成分与**Y**的关系图，我们立即就会看到一些我们非常喜欢的东西：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D5&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D5&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D5&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F2%26cellId%3D5&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

成分主成分 2 与我们的目标 Y 之间存在明显的关联。这意味着我们可以轻松地进行线性回归，不是在 k=2 个变量上，而是在单个变量（k’=1）上。

这就是我们的做法：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F4%26cellId%3D6&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F4%26cellId%3D6&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F4%26cellId%3D6&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F4%26cellId%3D6&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

这就是这张图。比以往任何时候都要平滑🙂

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F4%26cellId%3D7&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F4%26cellId%3D7&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F4%26cellId%3D7&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F4%26cellId%3D7&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

## 4. 高斯过程回归

![作者制作的照片](img/4336b04c76e091a8754f8cbc9e032647.png)

作者制作的照片

### 4.1 解释

我妻子总是说“宁为安全勿为后悔”：有时候你不仅仅想要在给定的**X**处的目标**Y**的预测，你还想要我们预测的**不确定性**。换句话说，我们希望有一些边界，我们知道我们可以自信地定位我们的预测。

做这件事的一种方法是**高斯过程回归（GPR）**。一个“高斯过程”是一组随机变量。这些随机变量遵循**联合高斯分布**。

我们如何使用这些联合高斯分布？对于新变量**x_test**的预测分布是通过条件化在训练集中观察到的目标来从 n 个训练案例和测试案例的 n + 1 维联合高斯分布获得的。

我在这篇[博客文章](https://medium.com/towards-data-science/using-gaussian-process-regression-as-a-generative-model-using-python-66278a154eb5)中谈到了高斯过程回归。

### 4.2 代码

所有这些都可以用几行代码来完成：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F5%26cellId%3D9&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F5%26cellId%3D9&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F5%26cellId%3D9&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F5%26cellId%3D9&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

现在你可以看到，输入不是线性的，也不是多项式的，但它可以使用高斯过程回归来建模，因此这种方法也可以用于非线性预测。

GPR 特别以其在选择最佳**核函数**的复杂性而闻名，这在统计术语中相当于我们用来计算预测的矩阵的协方差。如何选择最佳核函数的指南可以在[这里](https://www.cs.toronto.edu/~duvenaud/cookbook/)找到。

## 5. 支持向量回归（SVR）

![由作者制作的照片](img/920dd4689ce136601ae77119cbe0d907.png)

由作者制作的照片

### 5.1 解释

支持向量回归（SVR）在输入和输出之间关系非线性且复杂的情况下被广泛使用。

SVR 和支持向量机（SVMs）的一般特性是它们使用**边缘**的概念作为我们预测的置信水平。让我进一步解释一下。

让我们考虑一个**分类**算法，其中你使用一条线来区分类别 A 的元素和类别 B 的元素。想象一下，我给你这条线，这条线右侧的所有东西都被分类为"A"，而这条线左侧的所有东西都被分类为"B"。现在，如果一个点非常接近这条线（无论是左侧还是右侧），对其进行分类是非常危险的，因为向左或向右的微小变化将完全改变对象的预测类别。简而言之，你不想你的**决策边界**很小。

SVR 的思路是增加那个**边界**，这样你就能尽可能自信地预测值。SVR 可以高效地处理高维数据，并且可以通过不同的**核函数**（如**线性**、**多项式**和**径向基函数**核）进行定制，以捕捉数据中的复杂非线性关系。

### 5.2 代码

SVR 的代码如下，用于非常复杂的**X**和**Y**之间的关系：

![由作者制作的照片](img/1cff977e40aa4bc3b5a3a559947cd021.png)

由作者制作的照片

正如我们所见，SVR 在正确猜测这种行为方面做得相当不错：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F6%26cellId%3D11&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F6%26cellId%3D11&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F6%26cellId%3D11&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fregression-notebook-two%2Fv%2F6%26cellId%3D11&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

## 6. 其他方法

我要坦白：这个分类法既简洁又精炼。由于简洁精炼，它不能很长，也不能全面涵盖所有的方法（这样做需要一篇 15 页以上的论文）。

尽管如此，我还是要给你介绍三种回归方法，这样你知道还有更多选择：

1.  **XGBoost 回归器**。这是一个非常受欢迎的算法，它使用提升框架，其中模型是顺序训练的。每个新的模型都试图纠正前一个模型犯的错误。

1.  **决策树和随机森林**。决策树根据特征值将数据分割成子集，形成一个用于预测的树结构。随机森林通过结合多个随机树的预测来提高准确性。随机森林已知可以防止过拟合。

1.  **神经网络**。这是非常著名的，每天都在新闻上出现 :) **神经网络由相互连接的节点层组成，可以学习复杂的模式，使它们在回归任务中建模非线性关系时非常灵活**。

## 7. 结论

在这篇博客文章中，我们讨论了**回归方法**。特别是，我们做了以下事情：

1.  我们描述了**回归**和**分类**之间的区别。

1.  我们确定了确定最佳回归算法需要考虑的事项。

1.  我们根据问题复杂性、输入列（特征）的数量和需要概率性输出的需求构建了一个分类法。

1.  我们通过示例和编码练习描述了**线性/多项式回归**方法、**高斯过程回归**、**支持向量机**和**主成分回归器**。

1.  我们简要描述了其他回归方法以供参考。

## 8. 关于我！

再次感谢您抽出宝贵时间。这对我们意义重大 ❤

我的名字是 Piero Paialunga，我就是这里的人：

![图片](img/053e763bb9ded7beed94a14fc10d088c.png)

*图片由作者制作*

我是在辛辛那提大学航空航天工程系的博士候选人，也是 Gen Nine 的机器学习工程师。我在博客文章和领英上谈论人工智能和机器学习。如果您喜欢这篇文章，并想了解更多关于机器学习的信息，或者想跟随我的研究，您可以：

A. 关注我的**[领英](https://www.linkedin.com/in/pieropaialunga/)**，我在那里发布所有故事 B. 订阅我的**[通讯](https://piero-paialunga.medium.com/subscribe)**。这将让您了解新故事，并有机会给我发信息，以接收您可能有的所有更正或疑问。C. 成为**[推荐会员](https://piero-paialunga.medium.com/membership)**，这样您就不会有“每月故事数量上限”的限制，您可以阅读我（以及成千上万的机器学习和数据科学顶级作家）关于最新技术的所有文章。D. 想和我合作？请查看我的费率和项目**[Upwork](https://www.upwork.com/freelancers/~017f9a75d13c030610)**！

如果您想向我提问或开始合作，请在这里或**[领英](https://www.linkedin.com/in/pieropaialunga/)**上留言：

***[[email protected]](/cdn-cgi/l/email-protection)***（请注意，出于隐私保护，电子邮件地址已被替换为保护格式）
