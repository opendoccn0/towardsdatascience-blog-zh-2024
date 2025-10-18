# 数据科学需要学习哪些统计学

> 原文：[`towardsdatascience.com/what-statistics-to-learn-for-data-science-1b8087660d49`](https://towardsdatascience.com/what-statistics-to-learn-for-data-science-1b8087660d49)

* * *

诚实地讲，数学，尤其是统计学，可能会相当令人畏惧。

在我之前的一篇[文章](https://medium.com/towards-data-science/how-to-learn-the-math-needed-for-data-science-86c6643b0c59)中，我讨论了成为高级数据科学家所需的数学知识。简而言之，您需要了解三个关键领域：线性代数、微积分和统计学。

现在，统计学是最有用且最重要的，需要完全掌握。统计学是许多数据科学原理的支柱，您将每天都会用到它，甚至机器学习也源于统计学习理论。

我想专门写一篇关于数据科学家应该具备的统计学知识详细路线图以及学习所有这些资源的文章。

显然，统计学是一个庞大的领域，您不可能了解它的所有内容，尤其是考虑到所有正在进行的研究。然而，如果您对本文中将要讨论的主题有扎实的实际知识，那么您将处于一个非常强大的位置。

> 如果您想全面了解这个领域，这篇[Wikipedia](https://en.wikipedia.org/wiki/Outline_of_statistics)文章总结了整个统计学景观。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FJKmiYI2tamE%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DJKmiYI2tamE&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FJKmiYI2tamE%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FJKmiYI2tamE%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DJKmiYI2tamE&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FJKmiYI2tamE%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## 概率统计

[Wikipedia](https://en.wikipedia.org/wiki/Statistic)将统计量定义为

> “一个**统计量**（单数）或**样本统计量**是从样本中计算出的任何数量，它被认为具有统计目的。”

换句话说，一个统计量总结了关于一些给定数据、样本或总体的信息。因此，一个数据科学家首先应该了解不同的统计量来描述数据。

概率统计通常衡量四个方面：位置、离散程度、形状和依赖性。以下是您应该了解的关键指标列表：

+   **均值、众数和中位数**。

+   **方差、标准差和变异系数**。

+   **偏度和峰度**。

+   **百分位数、四分位数和四分位距**。

+   **斯皮尔曼相关系数和皮尔逊相关系数**。

在大多数国家，上述大多数内容都是在初中或高中教授的，所以你可能已经熟悉它们了！如果不熟悉，不用担心，它们的学习和理解不会花费太多时间。

## 可视化

数据科学家必须能够直观地展示他们的数据和发现。因此，你应该了解所有不同类型的图表，以便知道如何最好地向利益相关者和同事展示你的结果。

最重要的是要知道：

+   **条形图**

+   **折线图**

+   **饼图**

+   **散点图**

+   **小提琴图**

+   **直方图**

+   **频率分布图**

+   **箱线图**

+   **热图和等高线**

你可以用这些图表做更多复杂的事情，比如堆叠条形图，但一旦你掌握了基础知识，这些图表就很容易生成。

> 学习如何使用 Plotly 和 Matplotlib 等包在 Python 中生成这些图表也将非常有用。

## 概率分布

当人们想到统计学时，他们可能会想到分布。概率分布帮助我们描述统计事件并理解这些事件中特定结果的频率和概率。

它们在数据科学中的主要关键用途是帮助我们理解目标变量与其依赖变量（通常称为特征）之间的关系类型。这确保我们选择最适合任务的模型以最大化性能。

最重要的是要知道：

+   **正态分布**

+   **泊松分布**

+   **二项分布**

+   **伽马分布**

+   **指数分布**

+   **t 分布**

+   **卡方分布**

+   **概率密度函数**

+   **累积分布函数**

在这里有很多，我是指真的有很多概率分布。然而，根据我个人的经验，上面列出的这些是你最有可能遇到并频繁使用的。尤其是如果你在保险行业工作的话！

## 概率论

概率论涵盖了概率如何工作的整个数学建模方面。这个大领域有时因其规模和与我在本文中讨论的一些地方的重叠而被单独引用。

实际上，概率分布部分在技术上属于概率论的一部分，但由于其简短，我给它单独划分了一个部分。

关于概率论的关键知识包括：

+   **随机变量**

+   **状态空间**

+   **样本、总体和标准误差**

+   **中心极限定理**

+   **大数定律**

+   **最大似然估计（对于机器学习非常重要，因为它解释了损失函数的来源）**

概率论是一个很大的领域，但上面列出的信息对于数据科学和机器学习尤其有价值。

## 假设检验

你如何知道一个结果是显著的还是仅仅是随机噪声？

常见的统计测试，也称为假设检验，用于确定这一点。在数据世界中，最著名的例子可能是 A/B 测试，现在几乎所有公司都在不断使用。

要完全理解假设检验，你需要了解以下概念：

+   **置信区间和预测区间**

+   **显著性水平、临界值和 P 值**

+   **单尾与双尾检验**

+   **零假设和备择假设**

+   **检验统计量**

+   **Z 检验**

+   **t 检验**

+   **卡方检验（两种类型**）

+   **方差分析测试**

只学习假设检验执行的过程和背后的直觉。你还应该理解在不同场景下何时使用某些测试而不是其他测试。

## 回归分析

数据科学家通常学习的第一个算法是线性回归。尽管机器学习是一个相对较新的领域，但线性回归可以追溯到 19 世纪初，因此它是一种相当古老的统计技术。

线性回归是更广泛领域回归分析的一部分，该领域主要涉及估计目标变量和一组特征（已知为协变量）之间的关系。

回归分析中的许多模型和方法至今仍在使用，并且非常有效。

除了常规的线性回归，你还应该学习以下内容：

+   **多元线性回归**

+   **多项式回归**

+   **广义线性模型**

+   **广义加性模型**

+   **高斯-马尔可夫定理**

+   **普通和最小二乘估计**

## 贝叶斯统计学

统计学中有两个主要的分支和思维方式：频率主义和贝叶斯。大多数人“做”统计学是在频率主义框架内，因为这是学校教育中大多数人的方式。它也是一个更易于工作的系统。

然而，从生物学角度来看，人类倾向于以贝叶斯思维方式和进行工作，因此这种统计学理论已经在数据科学领域的许多实验中得到了成功应用。许多机器学习中的优化算法依赖于贝叶斯方法而不是频率主义方法。

我认为贝叶斯统计学是一个重要的学习领域，因为许多人随意使用“贝叶斯”一词，而且很可能不知道它真正的含义。

你应该关注的关键内容包括：

+   **边缘、联合和条件概率**

+   **贝叶斯定理**

+   **贝叶斯因子**

+   **共轭先验**

+   **贝叶斯更新**

+   **可信区间**

+   **贝叶斯回归**

## 随机过程

这个领域对于初级职位来说是可选的，但你在数据科学职业生涯中很可能会用到至少一个点。所以，如果你在学习路线图中有时间，了解这些内容是非常有价值的。

随机过程是一系列随机变量的事件序列（通常是按时间索引的）。随机过程模型了许多现象，例如水分子如何移动到股票市场价格。

以下领域是随机过程的基础：

+   **马尔可夫性质**

+   **马尔可夫链**

+   **隐马尔可夫模型**

+   **随机游走**

+   **几何布朗运动**

+   **伊藤引理（这相当高级）**

## 资源

现在，关于我列出的所有主题，都有无穷无尽的学习资源。甚至每个子领域都有大量的教科书。然而，我们只需要了解入门级数据科学职位所需的一般概念及其主要直觉。我们当然不需要博士水平的研究（尽管那当然会很有帮助！）。

### 教科书

在教科书方面，我首选的是[《数据科学实用统计学》](https://www.oreilly.com/library/view/practical-statistics-for/9781491952955/)，它涵盖了所有内容，专为数据科学家设计，并使用 Python 提供了具体的例子，这非常有用。

> [**数据科学家实用统计学**](https://www.oreilly.com/library/view/practical-statistics-for/9781491952955/)

另一个很棒且更高级的选项是[统计学习导论](https://www.amazon.co.uk/Introduction-Statistical-Learning-Applications-Statistics/dp/3031387465)，尽管它数学内容相当密集。

> [**统计学习导论：Python 应用（Springer 统计学系列）**](https://www.amazon.co.uk/Introduction-Statistical-Learning-Applications-Statistics/dp/3031387465)

对于贝叶斯统计学，我推荐[艾伦·道尼的《Think Bayes》](https://allendowney.github.io/ThinkBayes2/)。这是我学习贝叶斯统计学的书籍，确实是一本宝库——而且还是免费的在线资源！

> [**Think Bayes 2**](https://allendowney.github.io/ThinkBayes2/)

### 课程

如果你更喜欢课程，那么选择的可能性是无限的。我推荐尝试 Coursera 上的以下课程：

> [**统计学导论**](https://www.coursera.org/learn/stanford-statistics)
> 
> [**机器学习与数据科学中的概率与统计学**](https://www.coursera.org/learn/machine-learning-probability-and-statistics?specialization=mathematics-for-machine-learning-and-data-science#modules)

只要它涵盖了上述内容的大部分，你选择哪个都无关紧要！

### 其他

还有其他许多有价值的平台，你可以去探索以增强你的学习。

*W3Schools*:

> [**统计学教程**](https://www.w3schools.com/statistics/)

*Brilliant*:

> [**Brilliant | 互动学习**](https://brilliant.org/)

*可汗学院:*

> [**可汗学院 | 免费在线课程、教程与实践**](https://www.khanacademy.org/)

这些学习平台是补充任何你正在学习的教科书或课程的优秀参考文本。如果你愿意，也可以单独使用它们！

### 我的文章

我还在这几个领域撰写了几篇文章。这些博客会以易于消化的方式给你所有概念的概述！

> [**统计测试**](https://medium.com/@egorhowell/list/68602311219d)
> 
> [**概率分布**](https://medium.com/@egorhowell/list/1421ad42a84b)
> 
> [**马尔可夫链**](https://medium.com/@egorhowell/list/e56ab9156eb0)
> 
> [**贝叶斯统计**](https://medium.com/@egorhowell/list/36268a8570be)
> 
> [**一般统计学**](https://medium.com/@egorhowell/list/006e8c3cee05)

## 摘要 & 进一步思考

统计学可以说是数据科学中最基本且应用最广泛的领域。然而，它非常庞大，对于想要学习这个领域的人来说，一开始可能会感到有些令人望而生畏。对于初入行的数据科学家来说，你不需要知道到博士水平或深入理解所有内容。在我看来，拥有出色的实际知识和强烈的直觉就足够了。我希望这篇文章能帮助你设计你的统计学学习路线图，并找到有价值的资源！

## 另一件事！

我提供一对一辅导通话，我们可以聊任何你需要的事情——无论是项目、职业建议，还是只是确定你的下一步。我在这里帮助你前进！

[**与 Egor Howell 一对一辅导通话**]

*职业指导、工作建议、项目帮助、简历审查*topmate.io](https://topmate.io/egorhowell/1203300)

## 与我联系

+   [**YouTube**](https://www.youtube.com/@egorhowell)

+   [**LinkedIn**](https://www.linkedin.com/in/egorhowell/)

+   [**Instagram**](https://www.instagram.com/egorhowell/)

+   [**网站**](https://egorhowell.com/)
