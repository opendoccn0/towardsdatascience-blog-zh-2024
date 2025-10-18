# 使用 Python 进行预期改进和高斯过程回归的动手优化

> 原文：[`towardsdatascience.com/hands-on-optimization-with-expected-improvement-and-gaussian-process-regression-in-python-3c416eaa84f3`](https://towardsdatascience.com/hands-on-optimization-with-expected-improvement-and-gaussian-process-regression-in-python-3c416eaa84f3)
> 
> 免责声明：高斯出生于 1777 年，他比我聪明得多。在我之前，很多人已经写过关于这个话题的文章，并且做得非常出色。这篇文章的一个很好的参考是[这篇](https://medium.com/[@okanyenigun](http://twitter.com/okanyenigun)/step-by-step-guide-to-bayesian-optimization-a-python-based-approach-3558985c6818)，由@okanyenigun 写得非常好。

**我的** **妻子** 是商业专业的，如果你问她：“**什么是人工智能？**”

她说：

> “被传授了大量信息以发展思想和（她没有说）…我不知道…想法。”

我会说，这与人们对人工智能的描述非常吻合。经过调整，这也并不离事实太远。

现在，如果你和一个数学家或物理学家交谈，答案可能会更加技术化和可能很无聊（我是一名物理学家，所以我可以说这个）。如果我要定义人工智能，我会说：

> “人工智能是一系列使用数据最小化损失函数的算法”

…我告诉你这更无聊。我这是什么意思？

## 0. 机器学习作为最小化问题

假设我们正在使用人工智能来预测房子的价格。在你进行任何人工智能之前，有一个人类根据多个参数（如位置、大小、建造年份等）实际评估房子的价格。众所周知，人工智能需要数据，所以这件事必须大量进行，以形成我们的**训练集**。类似于这样：

![作者图片](img/0761e87288e5e28e74917e5b62490b0b.png)

作者图片

这组房屋及其对应的价格被用来优化机器学习模型。例如，让我们假设在我们非常简单的想象世界中，房子的价格仅取决于大小。例如，如果大小是**x**，相应的价格是**y**，我们就有：

![图片](img/a8d8bd27e7819592ac3f179e7717858b.png)

所以一个大小为 x = 2 的大房子价格为 50×2 = 100（任意单位）。

现在让我们假设我们正在使用一个像这样的机器学习模型：

![图片](img/29bb5e040077226a8a82ac825db28293.png)

对于一个给定的新房子，大小为 x = 1，例如，我们有误差与 w 的关系图如下：

![作者制作的图片](img/d406b6dda8f993b8297a9e84bb35f498.png)

作者制作的图片

现在，当然，我们希望我们的误差为 0。我们希望有一个机器学习模型能够准确预测房子的价格。

事情是这样的，在现实生活中，我们并没有像你在图片中看到的那种情节。现实生活中发生的事情是，我们随机选择一个 w（或者一个随机向量**w**），然后我们**优化**以找到最小误差。

如果你是一个机器学习爱好者，这个故事对你来说并不陌生。例如，你可能听说过叫做**梯度下降**的东西。

## 1. 梯度下降及其局限性

梯度下降是一种技术，通过迭代地跟随梯度的反方向来最小化函数的误差。有点像这样：

![作者制作的图片](img/105fbd9b4c1a9fa53ad00b10c7f2ad74.png)

作者制作的图片

我不想用任何方程式来让你感到无聊，但算法的逻辑如下：

1.  从一个**随机参数向量**开始。在上面的例子中，参数只有一个（1D 向量），但模型的维度通常要大得多（数百万或数十亿维向量）

1.  估计损失函数相对于随机参数的**梯度**。

1.  **朝着梯度方向**迈出一步（就像你在上面的图中看到的那样）

1.  **如果“达到收敛”则中断**，否则**重复步骤 2 和 3**。

从图片中我们可以看到，简而言之，这意味着如果梯度告诉我们函数在哪里增长，“负梯度”告诉我们函数在哪里减少：如果我们跟随损失函数（即要最小化的函数）的减少路径，我们就赢得了比赛。

但我们想过吗？并不完全是这样，或者至少，并不总是。关键在于步骤 4 中的“***达到收敛***”语句。我们所说的“***收敛***”是什么意思？我们指的是“***局部收敛***”或者如果你愿意的话，“**收敛到局部最小值**”。非常令人困惑。我知道。我会尽量用人类语言来说明。

你上面看到的函数有很多简化。一个简化是它只有 1D（我们之前已经讨论过）。另一个更大的简化是，那个函数只有一个最小值。在机器学习的许多（我可以说所有）情况下，损失函数都有多个最小值，当我们运行梯度下降算法时，我们会“陷入局部最小值”，就像我们从这里的非凸函数中看到的那样：

![作者制作的图片](img/46d714a12f35f27f0b48c718a7ce6531.png)

作者制作的图片

所以在红色情况下，蓝色的十字（算法的终点）确实是一个最小值，但它是一个局部最小值。换句话说，如果我们试图最小化误差，我们只是部分地做到了：我们无法找到问题的全局最小值。

这是在机器学习社区中一个非常著名的问题，但实际上它是一个更普遍的问题：

> “当我们没有解析方法来描述它时，我们如何找到非凸函数的最小值？”

在这篇文章中，我们使用**期望改进**方法来实现。欢迎加入！🚂

## 2. 高斯过程回归

在进行实际的全球最小值搜索之前，我们需要熟悉一个叫做：高斯过程回归（GPR），也称为克里金（Kriging）的朋友。从其名称中可以看出，GPR 是一种**回归算法**，意味着这个模型的输入是一个**向量**，输出是一个实数（不一定是整数）。

我对高斯过程回归（GPR）如此热爱，以至于如果我不停止谈论它，我的妻子会离开我。我还写了一篇关于如何使用高斯过程回归作为[异常检测算法](https://medium.com/towards-data-science/using-gaussian-process-regression-as-a-generative-model-using-python-66278a154eb5)，以及如何将其作为[生成模型](https://medium.com/towards-data-science/using-gaussian-process-regression-as-a-generative-model-using-python-66278a154eb5)使用的文章。

高斯过程如此迷人，以至于可以围绕它写一篇完整的博士论文，但为了在 Medium 文章中向您介绍 GPR 的美丽世界，我将使用使 GPR 在机器学习社区闻名的人的话：***克里斯托弗·K·I·威廉姆斯***和***卡尔·爱德华·拉斯穆森***：

> “高斯过程是一种**随机过程**，可以通过其**均值函数**和**协方差函数**完全定义。均值函数，表示为𝜇(𝑥)，代表过程在任意点𝑥的期望值：𝜇(𝑥**)=𝐸[𝑌(𝑥)]。协方差函数，𝐶(𝑥,𝑥′)，描述了过程在不同点𝑥和𝑥′的值是如何相关的：𝐶(𝑥,𝑥′)=𝐸[(𝑌(**𝑥)−𝜇(𝑥))(𝑌(𝑥′)−𝜇(𝑥′))]."**

真的是乱七八糟的，对吧？让我们来简化一下。你知道我之前告诉你的事情吗？关于输入是一个向量，输出是一个实数？想象一下，输出不仅仅是一个实数，而是一个**平均值（均值）和方差**。

你的输入（训练）点集将用于概率的**条件**术语中，从**𝜇(𝑥), 𝐶(𝑥,𝑥′)和训练点**开始，预测下一个点的 y 值。

让我用一个例子来解释给您听，这样我们就能达成共识。

### 2.1 高斯过程回归实现

让我们从这里这个非常简单的方程开始：

![由作者[1]制作的图像](../Images/92c9a6790f0add0bfc82959a9077eaff.png)

由作者[1]制作

如果我们用**Python**和一些库来绘制这个图，我们得到了这个图：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F1%26cellId%3D1&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F1%26cellId%3D1&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F1%26cellId%3D1&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F1%26cellId%3D1&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

正如我们之前所说的，我们可以假设一个随机过程通过一个均值为 0 的均值函数和之前描述的协方差函数来模拟数据。很美。现在我们将用新的数据**告知**先验概率。我知道这听起来我现在像是在做哲学，但我的真正意思是，我们写出**先验**概率（上面定义了平均值和协方差）和**训练集**之间的条件概率。对于像我这样的数学爱好者来说，这就是这个想法：

![由作者[2]制作的照片](../Images/f12077cd7e8278a7080d5a4ce71f65be.png)

由作者[2]制作的照片

其中 f_{x*}是所有可能的输出，*k*∗是测试点和训练点之间的协方差向量，其元素为𝑘∗(𝑖)=𝑘(𝑥𝑖,𝑥∗)，K 是协方差矩阵，sigma_{n}²是噪声的值。**简而言之**，就像往常一样，我们需要一个训练集和测试集。这只需要几行代码就能完成：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D3&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D3&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D3&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D3&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

这就是图表：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D4&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D4&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D4&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D4&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

现在假设这是我们试图最小化的函数。我们应用方程式[2]来获得相应的平均值和方差。这只需要非常非常少的几行代码：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D5&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D5&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D5&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D5&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

在图片中：

1.  **橙色**函数是目标：我们试图建模的未知函数（在现实生活中，它是未知的）

1.  深蓝色线和阴影是平均值和 2 倍标准差，这相当于大约 95%的不确定性。这意味着我们可以预期橙色线位于蓝色阴影之间。

1.  **训练集**是红色十字的集合。在红色十字处，不确定性始终为 0。

1.  **测试集**是蓝色十字的集合。

## 3. 全局优化

好吧，但我答应过你一个**优化问题**。那个在哪里？

如果我们看之前的预测图，有一个预测的最小值，但它是一个**局部**最小值，它不是***正确的全局***最小值。这是因为蓝色线的最小值在 2 到 4 之间。橙色线的最小值在 0 到 2 之间。我们如何找到它？

诀窍在于：你看到中间的大不确定性（大阴影区域）了吗？这意味着我们对该区域发生的事情一无所知，因为不确定性如此之大。我们应该探索那里发生的事情！有一个量可以告诉我们我们可以**改进**估计的区域。这被称为**期望改进（EI）**。

我不想用数学（它很简单）来烦你，但 EI 是通过以下量计算的：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F7%26cellId%3D6&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F7%26cellId%3D6&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F7%26cellId%3D6&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F7%26cellId%3D6&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

让我们绘制这个：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D7&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D7&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D7&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D7&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

如果我们看绿色线，并与上面的 GPR 图进行比较，我们会注意到存在一个不确定性很大的区域，其中边界非常大**并且**预期改进也因此很大。 Bingo！这正是我们所需要的。

我们将在预期改进最大的区域添加**一个额外的点**。我们继续这样做，直到我们不再在最小值方面发现任何重大变化。让我用一个包含 9 次迭代的例子来展示：

让我们先定义这个我们将要使用的黑盒函数：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F9%26cellId%3D8&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F9%26cellId%3D8&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F9%26cellId%3D8&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F9%26cellId%3D8&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

这篇博客文章的整个想法都体现在以下代码行中：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D9%26hideOutput%3Dtrue&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D9%26hideOutput%3Dtrue&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D9%26hideOutput%3Dtrue&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Fxgb-notebook-4e208%2Fv%2F11%26cellId%3D9%26hideOutput%3Dtrue&image=https%3A%2F%2Fstorage.googleapis.com%2Fjvn-asia%2Fassets2%2Fpiero-paialunga%2Fprofile_images%2F51dc688db2d84699b24e9e68eb5260d8%2Fmedium.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

![](img/12b86fb5a16a4e3cbbc87d2b7d48486f.png)

让我们分析结果。**红色**的点是之前的点，用于训练 GPR 预测（**蓝色**线）和不确定性边界（**蓝色**阴影）。黑盒函数（在现实中未知）是**橙色**的。下一个点是**绿色**的点。

**第一张图**显示我们在一个局部最小值中添加了新点。**第二张图**显示了对域远右侧部分的探索（这部分大部分未被探索）。**第三张图**显示算法如何继续探索空间，找到局部最小值。**第四张图**显示我们如何探索域的左侧。从**第五张图到第九张图**，我们可以看到算法如何在 0 到 2 之间找到最小值。**这是我们全局最小值。我们做到了！**

## 4. 结论

在这篇博客文章中，我们讨论了全局优化问题。我们按照以下步骤进行：

1.  **我们将机器学习定义为优化问题**。特别是，通过房价线性回归的简单示例，我们展示了如何将机器学习算法形式化为误差函数的最小化。

1.  **我们描述了梯度下降算法**。梯度下降是一种旨在使用梯度定义数值最小化误差函数的技术。不幸的是，这种方法可能导致算法表现不佳，因为我们可能会陷入一个**局部**（而不是全局）最小值。

1.  **我们介绍了 GPR**，一种不仅能够预测结果，还能测量不确定性的酷方法。非常酷。十全十美。 🙂

1.  **我们定义了期望改进（EI）**，它引导我们探索我们最不确定的区域。这最终帮助我们探索可能存在局部最小值的地方，增加了找到**全局最小值**的概率。

1.  **我们实现了全局最小值搜索算法**：我们展示了如何使用 Python 中的 GPR 和 EI 逐步找到函数的最小值，并通过可视化使其清晰易懂。

## 7. 关于我！

再次感谢你花时间。这对我们意义重大 ❤

我叫 Piero Paialunga，我就是这里这个人：

![](img/319b5efdd33e473d5f508cd94bb80243.png)

我是辛辛那提大学航空航天工程系的博士候选人，同时也是 Gen Nine 的机器学习工程师。我在博客文章和领英上谈论人工智能和机器学习。如果你喜欢这篇文章，并想了解更多关于机器学习的内容，以及跟随我的研究，你可以：

A. 在**[领英](https://www.linkedin.com/in/pieropaialunga/)**上关注我，我在那里发布所有故事。B. 订阅我的**[通讯](https://piero-paialunga.medium.com/subscribe)**。这将让您了解新故事，并有机会给我发信息，以接收您可能有的所有更正或疑问。C. 成为**[推荐会员](https://piero-paialunga.medium.com/membership)**，这样您就不会有“每月故事最大数量”的限制，您可以阅读我（以及成千上万的机器学习和数据科学顶级作家）关于最新技术的所有文章。D. 想和我一起工作？请查看我在**[Upwork](https://www.upwork.com/freelancers/~017f9a75d13c030610)**上的费率和项目！

如果你想向我提问或开始合作，请在这里或**[领英](https://www.linkedin.com/in/pieropaialunga/)**上留言：

***[[邮箱地址]](/cdn-cgi/l/email-protection)***
