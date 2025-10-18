# 简化支持向量机 - 二元分类的简要介绍

> 原文：[`towardsdatascience.com/support-vector-machines-svm-ml-basics-machine-learning-data-science-getting-started-1683fc99cd45`](https://towardsdatascience.com/support-vector-machines-svm-ml-basics-machine-learning-data-science-getting-started-1683fc99cd45)

![图片由作者提供。](img/29bce31ac34ee6001d8ff9216e5e77bf.png)

图片由作者提供。

在数据和计算机程序的世界里，机器学习的概念可能听起来像是一个难以破解的难题，充满了复杂的数学和想法。

这也是为什么今天我想放慢脚步，通过我[MLBasics 系列的新一期]来检查所有这些工作的基本内容。[MLBasics 系列](https://medium.com/towards-data-science/classification-multiple-logistic-regression-basics-ml-machine-learning-algorithm-classification-4acf6097ae1a)

今天的议程是理解支持向量机。

这个强大的工具帮助我们将数据分类到不同的类别，但……

它是如何工作的？

让我们尝试简化支持向量机模型👇🏻

* * *

## 什么是支持向量机？

支持向量机（SVM）是一种监督式机器学习算法，旨在找到一个最佳超平面，将数据点分成两个不同的类别。

挑战在于存在无限多个可能实现这一目标的超平面。因此，SVM 的目标是**识别具有最大边缘的最佳超平面来分割类别**。

![图片由作者提供。支持向量机被应用于分割两个不同的类别。](img/185887be51c34aefe02ae6b578e3880e.png)

图片由作者提供。支持向量机被应用于分割两个不同的类别。

## SVM 的关键概念

在我们深入探讨之前，让我们了解一些关键术语：

+   **支持向量**：这些是距离超平面最近的点，并且对超平面的位置和方向有高度影响。

+   **边缘**：边缘是超平面与任一类别最近的点的距离。更大的边缘意味着分类器有更好的泛化能力。

+   **超平面**：在二维空间中，这是一条将数据分成两部分的线。在更高维度的空间中，它是一个平面或更高维度的类似物。

![图片由作者提供。SVM 重要术语。](img/8dd8bffcbca51535f888ee2ae78e7d86.png)

图片由作者提供。SVM 重要术语。

## SVM 是如何工作的？

想象你有一个包含两种类型数据点的数据集：

+   蓝色 🔵

+   黄色 🟨

你希望将新的数据点分类为蓝色或黄色。主要挑战是存在许多可能的超平面可以分割这两个类别，因此有一个大问题：

**如何找到最佳的超平面？**

![图片由作者提供。SVM 的主要问题。](img/7fe1d0ec3e2eab0c69354459940f93a8.png)

图片由作者提供。SVM 的主要问题。

最佳超平面是距离两个类别最远的那个。这是通过找到不同的可能超平面，并选择距离两个类别最远的那个来实现的。

## SVM 背后的数学直觉

要了解 SVM 如何对数据进行分类，让我们深入一些数学。

点积是沿着另一个向量的一个向量的投影。因此，我们可以利用它来确定一个点是在超平面的哪一侧。

如果我们考虑一个随机点 X：

+   如果 X⋅W > c – 它是一个正样本。

+   如果 X⋅W < c – 它是一个负样本。

+   如果 X⋅W = c – 它位于决策边界上。

*简单，对吧？*

![作者提供的图像。SVM 背后的数学直觉](img/8ce16d551287981acd7a081202cc21a9.png)

作者提供的图像。SVM 背后的数学直觉。

所以让我们回顾一下，理解这些方程从何而来：

### 1. 确定如何找到超平面

为了达到我们的“分割线”，我们首先可以计算支持向量与超平面之间的距离 **d**。间隔是超平面到最近支持向量的距离的两倍，因为没有任何点应该位于这个间隔内。

### 2. 投影距离 "d"

距离 **d** 可以通过将两个支持向量之间的差异投影到超平面的法向量 **w** 的方向上获得。

![作者提供的图像。投影距离](img/3a1ee25cecd9ce186e5282a63f2d46d7.png)

作者提供的图像。投影距离

我很确定你们中的许多人不知道我们是如何到达这里的，所以让我们退一步，更好地理解这个函数从开始就代表什么。

让我们想象我们有两个向量：A 和 B，它们之间形成一个θ度角。我们可以通过标量积轻松找到 A 在 B 上的投影。

这意味着我们可以找到 A 在 B 上的投影，因为我们知道 A 和 B 向量，正如你可以在以下公式中观察到的那样。

![作者提供的图像。点积解释](img/aa6e0bf0591cc4cca51f619cb7232c38.png)

作者提供的图像。点积解释。

既然我们已经理解了这些基础知识，让我们回到我们的 SVM 模型。我们可以将相同的数学概念应用于 SVM，考虑到 A 是由支持向量机和 B 是由我们的分割超平面的法向量定义的向量。

![作者提供的图像。点积应用于 SVM](img/6a786596ac69302225b9c8711255012e.png)

作者提供的图像。点积应用于 SVM。

### 3. 定义约束条件

现在我们可以使用我们的间隔来定义约束条件。我们知道最大间隔超平面必须遵循一条线方程（在我们的二维示例中）。

![作者提供的图像。正负超平面](img/57acb6450d83b0c8312498ce9ac5b3c4.png)

作者提供的图像。正负超平面。

这意味着任何位于其上的东西都将具有正值（对应于正超平面），而任何位于其下方的都将具有负值（对应于负超平面）。

这两个超平面之间的分离就是我们所说的“间隔”。

## SVM 中的间隔

间隔是 SVM 中的一个关键概念，它作为超平面周围的缓冲区，其中没有数据点存在。这个间隔越宽，模型对未见数据的泛化能力越好，从而降低了过拟合的可能性。

为了将点分类为正或负，我们根据它们相对于超平面的位置建立决策规则。

+   一侧的点被分类到一类（蓝色 🔵）

+   另一侧的点属于相反类别（黄色 🟨）。

通过最大化间隔，SVM 确保决策边界被最优地定位，以最高可能的置信度分离类。

*那么我们如何最大化它呢？*

## 优化与约束

SVM 涉及解决一个优化问题来最大化间隔。这涉及到确保所选的超平面与每个类别的最近数据点（称为支持向量）保持足够的距离。

我们已经有了基于之前找到的线方程的分类算法。因此，我们可以定义输出将为：

+   +1 或 🔵 表示位于正侧的数据。

+   -1 或 🟨 表示位于负侧的数据。

![Image by Author. Classification equation.](img/551a73b8fe3246bcabe71d87309c5e71.png)

作者提供的图像。分类方程。

但我们仍然需要找到 **w 向量** 和 **b** 参数。

**那么...我们能做什么呢？**

我们知道，支持向量，它们位于间隔边界上，满足以下约束，因为它们位于我们的正负超平面内。

![Image by Author. Defining the Constraints.](img/0668045b8411a69e9be4a493db7d490c.png)

作者提供的图像。定义约束。

因此，我们可以轻松地将这个概念推广为...

### 一般约束方程

为了确保没有正或负数据点跨越间隔，所有数据点（x,y）的约束可以总结如下：

![Image by Author. General Constraint Equation.](img/b7f37420bf0a0241d954875a2afc2101.png)

作者提供的图像。一般约束方程。

只需再进行一步操作...

### 优化目标

现在我们有了一般约束方程，我们可以在满足约束条件的同时最小化向量 w 的绝对值。

这可以数学地表示为：

![Image by Author. Optimization Objective.](img/f9611db8501dc9e7ac5754692fba1dc3.png)

作者提供的图像。优化目标。

通过解决这个优化问题，我们找到了定义具有最大间隔的超平面的向量 w 和 b 的最优值，确保了类别之间最佳的分离。

## 结论

支持向量机是数据科学家工具箱中的强大工具，提供了一种有效的二分类方法。

通过关注最大化类之间的间隔，SVMs 创建了鲁棒的分类器，这些分类器对新数据具有良好的泛化能力，从而降低了过拟合的风险。

SVMs 的数学基础确保了最优超平面的识别，使它们成为各种分类任务的可靠选择。

无论你是在处理复杂数据集还是希望提高你模型的表现，**理解和实现 SVMs 可以显著增强你的机器学习工具箱**。

* * *

你喜欢这个 MLBasics 问题吗？那么你可以订阅我的**[DataBites Newsletter](https://rfeers.substack.com/)，保持关注并直接收到我的内容！**

*我保证它将是独一无二的！*

![](img/9ef3b1c7941b6f1e9f42c4233f08e216.png)

查看这些优秀的[数据科学路线图](https://aigents.co/learn/roadmaps/data-science-roadmap)，成为数据科学家或数据工程师等职业！🤓

你也可以在我的**[X](https://twitter.com/intent/user?screen_name=rfeers)**、**[Threads](https://www.threads.net/@rfeers)**和**[LinkedIn](https://www.linkedin.com/in/josep-ferrer-sanchez/)**上找到我，我在那里每天分享关于 ML、SQL、Python 和 DataViz 的每日速查表。

* * *

一些其他你值得一看的好文章！😀

> [**将逻辑回归分解到其基础**](https://towardsdatascience.com/breaking-down-logistic-regression-basics-ml-machine-learning-algorithm-classification-a81f54ed6163)
> 
> [**MLBasics – 简单线性回归**](https://towardsdatascience.com/mlbasics-simple-linear-regression-machine-learning-algorithm-predict-programming-8d83cac9873a)
> 
> [**简化多元线性回归 – 一个初学者的指南，以身高、体重和性别为例**](https://medium.com/forcodesake/simplifying-multiple-linear-regression-beginners-guide-real-world-example-machine-learning-algorithm-67ac60a98d7a)
