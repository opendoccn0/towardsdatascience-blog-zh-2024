# 为什么数据科学家需要这些软件工程技能

> 原文：[`towardsdatascience.com/why-data-scientists-need-these-software-engineering-skills-dad30497d1ea`](https://towardsdatascience.com/why-data-scientists-need-these-software-engineering-skills-dad30497d1ea)

* * *

数据科学家的角色现在正在改变。企业不再需要 Jupyter 笔记本中的 PoC 模型，因为它们毫无价值。这就是为什么，作为数据科学家，我们应该提升自己在软件工程方面的技能，以便更好地部署我们的算法。在这篇文章中，我想分析作为数据科学家需要学习的必要软件工程技能。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FRPaYMx4Pahg%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DRPaYMx4Pahg&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FRPaYMx4Pahg%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FRPaYMx4Pahg%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DRPaYMx4Pahg&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FRPaYMx4Pahg%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube)

## 系统设计

当构建大规模应用程序时，通常会涉及多个组件，例如前端、数据库、API 以及如果是算法产品，还包括机器学习模型本身。

在构建特定场景的最佳系统时，必须考虑诸如缓存、负载均衡、CAP 定理、可扩展性等关键概念。

系统设计对数据科学家来说很重要，因为它帮助我们了解模型在生产中的使用方式，并确保我们以最合适的方式构建该系统。

我们希望我们的模型尽可能顺利地投入生产，而理解整个架构对此帮助极大。

当然，您可以参加课程或在线观看视频来学习系统设计。然而，我发现最好的做法是在构建您的机器学习算法之前，与一些软件工程师坐下来讨论它如何投入生产。

这将为您提供实践经验，并让您能够利用那些可能已经从事这类工作多年的软件工程师的专长。

*如果您确实想参加系统设计课程，我推荐 NeetCode 的教程。*

> [**NeetCode**](https://neetcode.io/courses/system-design-for-beginners/0)

## Shell & Bash Scripting

坦白说，任何技术专业人士都应该能够熟练使用命令行，因为它非常有用。在终端中导航和执行基本命令现在几乎是必需的。

我并不是说您需要成为 Vim 或 Nano 的专家，但您应该熟悉基础知识，并了解 UNIX 系统中文件是如何排序的，因为大多数服务器和云服务提供商都是基于 Linux 的。

你应该精通 Bash 或 Zsh 的原因是，当涉及到在本地使用 docker、Kubernetes、git 或任何云提供商时，命令行技能是必不可少的。

我向你保证，在你的数据科学职业生涯的某个时刻，你将需要使用命令行，所以你现在最好学习一些，为那个时刻做准备。

*我有一篇关于命令行和 shell 基本知识的独立文章，你可以在下面查看。*

> [**Linux 中的 Shell 是什么？**](https://contributor.insightmediagroup.io/an-introduction-to-the-shell-676ee5b899df)

## 测试

由于某种原因，数据科学家没有被教导编写良好、经过充分测试的代码。相反，他们专注于实现机器学习模型和进行解释性数据分析——基本上，是那些有趣的事情。

我完全理解为什么会这样；这是向某人介绍该领域的一个很好的方法。然而，非常希望你能使用适当的代码标准来实现你的算法，因为那才是产生商业价值的地方，这也是你作为数据科学家的主要目标。你被雇佣是为了为公司带来净正面的贡献。

这其中的关键组成部分是能够测试你的代码。这包括编写单元测试、端到端测试、集成测试和 CI/CD 管道。编写测试可能听起来并不有趣，但它们极其重要，因为它们确保你的代码确实做了你想要它做的事情。

我无法告诉你我写了多少次函数或类，我一开始觉得它们是顶级的，但经过一些基本测试后，我意识到我犯了几处错误。我最初并不喜欢所有这些流程，但渐渐地，我开始享受它们并看到它们的价值。

甚至还有一种编写代码的范式，称为[测试驱动开发（TDD）](https://en.wikipedia.org/wiki/Test-driven_development)。整个前提是编写一个失败的测试，然后编写足够的代码使测试通过，最后将其重构到高标准。

*我有一篇关于如何使用 pytest 进行单元测试的独立文章，你可以在下面查看。*

> [**Pytest 教程：单元测试入门**](https://contributor.insightmediagroup.io/debugging-made-easy-use-pytest-to-track-down-and-fix-python-code-ecbad62057b8)

## 云系统

AWS、Azure 和 GCP 现在几乎被世界上每家公司使用。它们是存储数据和部署许多应用程序和系统的实际方式。

根据[一项研究](https://aag-it.com/the-latest-cloud-computing-statistics/)，这三家提供商在 2023 年占据了云服务提供商总市场份额的 66%，其中 AWS 占据了其中的一半（总市场份额的 33%）。

由于云计算技术的广泛应用，数据科学家掌握这些平台的基本功能至关重要。虽然你不需要成为一名云工程师，但拥有基本理解是非常实用的。

AWS 是最受欢迎的，拥有超过[130 万公司](https://www.aventionmedia.com/technology-installed-base/aws/)，包括迪士尼、Netflix、AirBnB、Meta 和 LinkedIn。

我建议你作为数据科学家对以下内容有一个基本的了解：

+   *S3 和通用文件存储*

+   *ECS 和 EC2 实例*

+   *步骤函数和 Lambda 函数*

+   *Athena 和其他数据库工具*

在这个领域有太多需要了解的知识，以至于有些人实际上就是 AWS 云工程师。你只需要知道如何在这些系统上存储数据和部署代码，其他的一切都会随着时间而来。

## 类型定义、格式化和代码检查

测试并不是编写高质量生产代码的唯一需要，类型定义、格式化和代码检查同样重要，它们有助于维持良好的标准并减少错误和 bug 的机会。

让我们解释一下这些是什么：

+   _**类型定义** – 这指的是为我们的变量指定数据类型以及函数的返回类型。Python 本质上是一种**[动态语言](https://en.wikipedia.org/wiki/Dynamic_programming_language)**，因此没有正式的要求来声明变量的数据类型。然而，添加类型极大地有助于可读性和调试。_

+   ***格式化** – 格式化器是你的代码的最佳朋友。它们不仅修复你的代码和简化你的工作流程，还确保你的代码符合风格指南，使代码对他人来说更易于阅读和理解。*

+   ***代码检查器 –** 一种可以捕获小错误、格式错误和可能导致运行时问题和意外输出的奇怪设计模式的工具。*

Python 包含许多帮助这些过程的包和工具，并且实际上非常容易应用。我的一些最爱是 mypy、black、ruff、isort 和 PEP8。

*如果你想要了解如何应用这些技巧的教程，请查看以下我之前的文章。*

> [**数据科学家提升 Python 代码质量指南**](https://contributor.insightmediagroup.io/a-data-scientists-guide-to-improving-python-code-quality-21660ecea97d)
> 
> [**数据科学家 Python 类型指南：提升代码清晰度**](https://contributor.insightmediagroup.io/a-data-scientists-guide-to-python-typing-boosting-code-clarity-194371b4ef05)

## 摘要及进一步思考

我希望这篇文章能让你对软件工程中成为全面数据科学家所需的关键知识领域有所了解。显然，你不可能一夜之间学会这些，但逐渐熟悉上述所有内容将有助于你的职业生涯。

## 另一件事！

我提供 1:1 辅导通话，我们可以讨论你需要的一切——无论是项目、职业建议，还是只是确定你的下一步。我在这里帮助你前进！

[**1:1 导师与 Egor Howell 的通话**]

*职业指导、工作建议、项目帮助、简历审查*topmate.io](https://topmate.io/egorhowell/1203300)

## 与我联系

+   [**YouTube**](https://www.youtube.com/@egorhowell)

+   [**LinkedIn**](https://www.linkedin.com/in/egorhowell/)

+   [**Instagram**](https://www.instagram.com/egorhowell/)

+   [**网站**](https://egorhowell.com/)
