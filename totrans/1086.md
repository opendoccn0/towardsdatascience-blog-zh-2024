# 机器学习工程师与数据科学家之间的区别

> 原文：[`towardsdatascience.com/the-difference-between-ml-engineers-and-data-scientists-b64ac19c0f41`](https://towardsdatascience.com/the-difference-between-ml-engineers-and-data-scientists-b64ac19c0f41)

* * *

在过去几年中，技术领域出现了一个新角色，即机器学习工程师（MLE）。有些人经常将 MLE 与数据科学家混淆；然而，两者之间有相当大的区别，我将在本文中解释，以便如果你在考虑转换的话，能有一些清晰的了解！

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FNmC0VfeYUog%3Fstart%3D60%26feature%3Doembed%26start%3D60&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNmC0VfeYUog&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FNmC0VfeYUog%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FNmC0VfeYUog%3Fstart%3D60%26feature%3Doembed%26start%3D60&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNmC0VfeYUog&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FNmC0VfeYUog%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube)

## 数据科学家

让我们先定义一下数据科学家。作为一名数据科学家工作了三年多，我觉得我有足够的资格来做这件事！

数据科学现在是一个广泛的术语，不同的公司在不同的含义上有所不同；至少可以说是模糊的！（我经常对此抱怨）

在一家公司，数据科学家可能只做纯粹的分析工作并设定指标，而在另一家公司，他们可能构建和部署机器学习模型。

这也是为什么我总是建议潜在的申请者仔细阅读职位描述，以确保他们理解他们将要签署的内容，并且与他们的期望相符。

通常，数据科学家会进行一些分析和建模工作，并且与业务方面相对接近。这包括通过与利益相关者和高级管理人员交谈来寻找机会，以及确定潜在的项目。

我喜欢将数据科学家视为业务和技术之间的“纽带”。

从下面的图中，数据科学家通常会做前四个部分。

+   **问题** **—** 将业务问题转化为建模/算法方法。这涉及到通过与利益相关者、经理等人交谈来寻找机会。

+   **数据** **—** 确保我们有可用于问题的数据。如果数据不存在，就无法解决问题！

+   **EDA** – 探索数据以查看任何模式或有趣的见解。在某些公司中，这有时可以由数据分析师完成。

+   **PoC 模型** **—** 建立一个初始模型来衡量潜在价值。这通常在一个笔记本环境中或非常粗略地在建模仓库中完成。

![图表由作者绘制。](img/08cdadc767e3af5c3bbd8136af913b1a.png)

图表由作者绘制。

图表中缺少的是在整个过程中你需要向利益相关者进行的沟通和演示。数据科学家经常向许多非技术人员展示他们的结果，并让他们了解最新的动态。

再次强调，在某些公司中，这些职责的界限可能模糊，但通常情况下，公司规模越大，尤其是技术公司，这些角色就越成熟。

在初创公司中，你也可以期待成为一个“全栈数据科学家”，这意味着你将为公司做几乎所有技术方面的工作，如网站开发、数据分析、模型构建和部署。[这里有一篇很好的文章](https://contributor.insightmediagroup.io/the-predictable-rise-of-full-stack-data-science-8862dad32eb0?sk=v2%2F4f8df975-d03d-4159-9e10-a5562c3d5de0)解释了这个角色，如果你感兴趣的话。

*以下是一些链接，详细介绍了数据科学家是什么样的工作。*

> [**关于数据科学的常见误解**](https://contributor.insightmediagroup.io/common-misconceptions-about-data-science-4978963ba98c)
> 
> [幕后揭秘：解释我的数据科学家工作](https://contributor.insightmediagroup.io/behind-the-scenes-explaining-my-work-as-a-data-scientist-6fe67cb923b7)
> 
> [**导航数据科学家的现实**](https://contributor.insightmediagroup.io/navigating-the-realities-of-being-a-data-scientist-429625f9baed)

## 机器学习工程师

数据科学家和机器学习工程师在许多领域工作非常紧密，甚至在某些方面有所重叠，但主要区别在于 MLEs 负责模型的部署和监控。

我在业界看到过有人在一个 Jupyter 笔记本或某些原型状态下构建模型。模型可能非常好，但问题是它对业务毫无用处，因为它无法有效地做出实时决策，即它没有投入生产。

这正是 MLEs 发挥作用的地方。他们帮助使模型“活”起来，并确保它们产生商业价值。为此，他们通常对软件工程的最佳实践和原则以及机器学习和建模方面非常熟悉。

MLEs 通常负责以下图表中的最后三个阶段：

+   **原型模型** **—** 构建一个初始模型来衡量潜在价值。

+   **模型部署**— 将原型模型转换为可生产的代码并部署。这涉及到编写适当的生成代码，并使用 AWS 等工具使其上线。

+   **模型维护**— 监控模型以确保其按预期运行。最大似然估计（MLEs）通常会处于待命状态，以修复生产中可能出现的任何问题。

> 如上图所示，在原型模型阶段，与数据科学家的重叠通常出现在这里，因为双方在构建模型方面都有相当好的知识。

![作者提供的图表](img/08cdadc767e3af5c3bbd8136af913b1a.png)

图表由作者提供。

这些步骤可以进一步细分为如下领域：

+   **模型优化** **—** 这可以是算法或运行时性能。

+   **决定最佳的部署策略** **—** 部署背后的架构是什么，使用哪个云服务提供商等。

+   **模型测试** **—** 构建单元测试、CI/CD 流水线和使用 A/B 测试或影子系统进行实时测试。

+   **容器化** **—** 使用像 docker 或 kubernetes 这样的工具确保模型能在各种机器上运行。

这并不是说 MLE 不进行模型研究，也不寻找提高模型准确性和性能的方法。因为在许多公司，这将是工作流程的一部分。然而，他们更专注于以最有效的方式让模型为业务工作。

另一个需要注意的重要事项是，MLE 角色通常更难获得，原因有几个。

+   由于只有成熟的科技公司提供或拥有 MLE 角色，因此职位较少。

+   在转型之前，你通常需要作为数据科学家或软件工程师拥有几年的时间经验。这并不是一个入门级的工作。

+   你需要精通机器学习和软件工程。这两个领域本身就是完整的工作。自然，你可能在其中一个领域更擅长，但你应该对两者都具备一定的能力。

## 关键差异

下面是一个表格，显示了每个工作的关键技能。

![作者提供的表格](img/191ca62707aff491fc64e5c5a45aa381.png)

作者提供的表格。

下面的表格显示了每个工作的关键技术。

![作者提供的表格](img/6ec1ef11db4522d55e6da74eeb9f8b0b.png)

作者提供的表格。

这些并不是不可更改的规则。整个数据和机器学习领域相对较新，因此角色之间的区别很大。

再次强调，在某些公司，你可能作为数据科学家使用某些技术，而机器学习工程师（MLE）则相反。这些表格只是一个一般性的指导。

## 摘要及进一步思考

如果你在这两个角色之间犹豫不决，这篇文章为你提供了更多的清晰度。关键是要记住，机器学习工程师更关注模型部署和软件工程，而数据科学家则更多地从事分析和初始模型开发。

告诉我你更愿意成为哪一种！

## 另一件事！

我提供一对一的辅导通话，我们可以讨论你需要的一切——无论是项目、职业建议，还是只是确定你的下一步。我在这里帮助你前进！

[**1:1 与 Egor Howell 的辅导通话**]

*职业指导、求职建议、项目帮助、简历审查*topmate.io](https://topmate.io/egorhowell/1203300)

## 与我联系

+   [**YouTube**](https://www.youtube.com/@egorhowell)

+   [**LinkedIn**](https://www.linkedin.com/in/egorhowell/)

+   [**Instagram**](https://www.instagram.com/egorhowell/)

+   [**网站**](https://egorhowell.com/)
