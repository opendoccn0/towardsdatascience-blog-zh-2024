# 全栈数据科学家的 4 顶帽子

> 原文：[数据科学全栈工程师的 4 顶帽子](https://towardsdatascience.com/the-4-hats-of-a-full-stack-data-scientist-5b916bd2f079)

![Amanda Jones 在 Unsplash 上的照片](img/871406724a003d3752ed6e1e6e5a7a81.png)

由[Amanda Jones](https://unsplash.com/@amandagraphc?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

这是关于“全栈数据科学”（FSDS）的[系列文章](https://shawhin.medium.com/list/full-stack-data-science-f0910c75d006)的第一篇文章。尽管机器学习（ML）项目的不同方面有明确的角色，但通常需要有人能够**端到端管理和实施项目**。这就是我们所说的全栈数据科学家。在这篇文章中，我将介绍 FSDS 并讨论其 4 顶帽子。

* * *

当我最初学习数据科学（5 年以上）时，数据工程和机器学习工程并没有像今天这样普及。因此，数据科学家的角色通常比我们今天看到的定义得更广泛。

![数据科学、数据工程和机器学习工程的趋势随时间变化——来自 Google 趋势的截图](img/07e8f5fe9b4db0c2bad59564dabcee07.png)

[数据科学、数据工程和机器学习工程的趋势](https://trends.google.com/trends)随时间变化——来自 Google 趋势的截图。

例如，数据科学家可能编写过 ETL 脚本、设置数据库、执行特征工程、训练机器学习模型并将模型部署到生产环境中。

虽然将任务分配给多个角色（例如，数据工程师、数据科学家和机器学习工程师）变得越来越普遍，但许多情况下仍然需要那些**精通机器学习模型开发所有方面**的贡献者。我称这些贡献者为全栈数据科学家。

[嵌入视频链接](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2Fxm9devSQEqU%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3Dxm9devSQEqU&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2Fxm9devSQEqU%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

更具体地说，我认为全栈数据科学家是**能够端到端管理和实施机器学习解决方案的人**。这包括制定业务问题、设计机器学习解决方案、为开发获取和准备数据、训练机器学习模型以及部署模型以实现其价值。

## **为什么我们需要他们？**

鉴于实施 ML 项目的专业化角色的兴起，FSDS 这一概念可能看起来已经过时。至少，这是我第一次担任企业数据科学角色时的想法。

然而，现在我认为学习完整技术栈的价值越来越明显。这一切始于去年，当时我[采访了 Upwork 上的顶级数据科学自由职业者](https://towardsdatascience.com/i-spent-675-92-talking-to-top-data-scientists-on-upwork-heres-what-i-learned-4ae3d9300993)。

几乎我交谈过的每个人都符合上述全栈数据科学家的定义。这不仅仅是因为乐趣和好奇心，而是**出于必要性**。

> [**我在 Upwork 上花费了 675.92 美元与顶级数据科学家交谈 - 这是我的收获**](https://towardsdatascience.com/i-spent-675-92-talking-to-top-data-scientists-on-upwork-heres-what-i-learned-4ae3d9300993)

从这些访谈中得出的一个**关键结论**是，**数据科学技能（单独）在潜在的商业影响方面是有限的**。为了产生真正的现实世界价值（客户愿意为此付费），构建端到端解决方案是必须的。

但这并不局限于自由职业。以下是一些 FSDS 可能有益的其他情境

+   只有 1 个专门资源用于 AI/ML 项目的 SMB（小型中型企业）

+   一个单独的 AI/ML 贡献者嵌入在业务团队中

+   想要构建 ML 产品的创始人

+   在大型企业中担任个人贡献者，可以探索现有团队之外的项目

换句话说，全栈数据科学家是通才，他们能够看到大局并根据需要深入到项目的具体方面。这使得他们成为任何希望通过 AI 和机器学习创造价值的企业的宝贵资源。

## **FSDS 的 4 个角色**

虽然 FSDS 需要多种技能，但这个角色可以分解为四个关键角色：**项目经理**、**数据工程师**、**数据科学家**和**ML 工程师**。

当然，没有人能在所有角色上都达到世界级水平（可能）。但一个人确实可以在所有方面都超过平均水平（只需要时间）。

在这里，我将根据我的数据科学顾问经验和与 27 位数据/ML 专业人士的访谈，逐一分析这些角色。

## **角色 1：项目经理**

在我看来，项目经理的关键角色是回答 3 个问题：*什么*、*为什么*和*如何*。换句话说，*我们要建造什么？* *为什么要建造它？* *我们将如何完成它？*

虽然跳过这项工作（并开始编码）可能很容易，但如果不正确地戴上项目经理的帽子，可能会浪费大量时间（和金钱）**解决错误的问题**。或者以不必要复杂和昂贵的方式解决正确的问题。

这个起点是**定义业务问题**。在大多数情况下，全栈数据科学家并不是在解决他们的问题，因此这需要与利益相关者合作的能力，以揭示问题的根本原因。我在一篇[之前的文章](https://towardsdatascience.com/5-questions-every-data-scientist-should-hardcode-into-their-brain-3948e215750f)中讨论了一些技巧。

> [**每个数据科学家都应该硬编码进大脑的 5 个问题**](https://towardsdatascience.com/5-questions-every-data-scientist-should-hardcode-into-their-brain-3948e215750f)

一旦问题定义清楚，就可以确定人工智能如何解决这个问题。这确定了工作目标，然后可以回溯以估算项目成本、时间表和需求。

### **关键技能**

+   沟通与管理关系

+   诊断问题和设计解决方案

+   估算项目时间表、成本和需求

## **帽子 2：数据工程师**

在 FSDS 的背景下，数据工程关注的是**使数据便于模型开发或推理**（或两者都是）。

由于这本质上是产品导向的，因此数据工程师的帽子可能比典型的数据工程角色更有限。更具体地说，这不太可能需要针对多个业务用例优化数据架构。

相反，重点将放在**[构建数据管道](https://medium.com/towards-data-science/data-science-project-management-e8787d818ad0)**上。这包括为特定用例设计和实施 ETL（或 ELT）流程。

ETL 代表提取、转换和加载。它涉及**从原始来源提取**数据，**转换**成有意义的格式（例如，数据清洗、去重、异常处理、特征工程），并将其**加载**到数据库中（例如，数据建模和数据库设计）。

> [**使用 Python 和 GitHub Actions 自动化数据管道**](https://towardsdatascience.com/automating-data-pipelines-with-python-github-actions-c19e2ef9ca90)

另一个重要领域是**数据监控**。虽然这取决于具体用例的细节，但最终目标是通过对警报系统、仪表板等进行持续可见性，使数据管道保持透明。

### **关键技能**

+   Python、SQL、CLI（例如 bash）

+   数据管道、ETL/ELT（Airflow、Docker）

+   云平台（AWS、GCP 或 Azure）

## **帽子 3：数据科学家**

我将数据科学家定义为**使用数据来揭示世界中的规律性，这些规律性可以用来产生影响力**的人。在实践中，这通常归结为训练机器学习模型（因为计算机在发现数据中的规律性方面比人类要好得多）。

对于大多数项目，必须**在这顶帽子和帽子 1 和 2 之间切换**。在模型开发过程中，常见的情况是需要重新审视数据准备或项目范围。

例如，可能会发现某个特定字段没有正确处理异常，或者提取的字段没有在项目开始时假设的预测能力。

模型训练的一个关键部分是**模型验证**。这包括定义可以用来评估模型的性能指标。如果这个指标可以直接转化为业务性能指标，那么将获得额外的加分。

使用性能指标，可以通过调整，例如，训练-测试分割、超参数、预测变量选择和机器学习方法，程序化地**实验和评估多个模型配置**。如果不需要模型训练，仍然可能想要比较多个预训练模型的性能。

### **关键技能**

+   Python (pandas/polars, sklearn, TensorFlow/PyTorch)

+   探索性数据分析（EDA）

+   模型开发（特征工程、实验跟踪、超参数调整）

## **帽子 4：机器学习工程师**

最后的帽子涉及将机器学习模型转化为机器学习解决方案——也就是说，**将模型集成到业务工作流程中**，以便实现其价值。

做这件事的一个简单方法是将**模型容器化并设置 API**，以便外部系统可以进行推理调用。例如，API 可以连接到内部网站，允许业务用户运行计算。

> [**如何使用 FastAPI、Docker 和 GCP 部署机器学习解决方案**](https://towardsdatascience.com/how-to-deploy-ml-solutions-with-fastapi-docker-and-gcp-de1bb8bfc59a)

然而，某些用例可能并不那么简单，需要更复杂的解决方案。这就是编排工具可以帮助定义复杂工作流程的地方。例如，如果模型需要随着新数据的出现而每月更新，那么从 ETL 到训练再到部署的整个模型开发过程可能需要自动化。

另一个重要的考虑领域是**模型监控**。就像数据监控一样，这涉及到跟踪模型预测和性能随时间的变化，并通过自动警报或其他方式使其可见。

虽然许多这些流程可以在本地机器上运行，但使用云平台部署这些解决方案是常见的做法。我采访过的每一位机器学习工程师（MLE）都至少使用了一个云平台，并推荐云部署作为 MLE 的核心技能。

### **关键技能**

+   容器化脚本（Docker），构建 API（FastAPI）

+   编排 - 连接数据和机器学习管道（AirFlow）

+   云平台（AWS、GCP 或 Azure）

## **成为独角兽**

虽然全栈数据科学家可能看起来像是一个技术独角兽，但（在我看来）目标并不是成为技术栈所有方面的专家。相反，是要**学习足够的知识，以便能够有所作为**。

换句话说，这并不是要掌握一切，而是能够**学习完成工作所需的一切**。从这个角度来看，我认为大多数数据科学家在足够的时间后会成为“全栈”。

为了达到这个目标，以下是我用来加速个人 FSDS 发展的**3 个原则**。

1.  有一个学习新技能的理由 – *例如构建端到端项目*

1.  只学习足够多的知识，以变得**危险**

1.  尽可能保持简单 – *即不要过度设计解决方案*

## **接下来是什么？**

全栈数据科学家可以端到端地管理和实施机器学习解决方案。虽然对于模型开发关键阶段已经存在专门角色的环境来说，这可能显得有些过度，但这种通才技能集在许多情况下仍然很有价值。

作为我成为全栈数据科学家旅程的一部分，本系列的[未来文章](https://shawhin.medium.com/list/full-stack-data-science-f0910c75d006)将通过一个真实世界机器学习项目的端到端实施，逐一介绍 4 个 FSDS 角色。

在学习的氛围中，如果你觉得这里有什么遗漏，我邀请你留下评论（它们是受欢迎的） 😁

> [**全栈数据科学**](https://shawhin.medium.com/list/f0910c75d006)

* * *

## 资源

**连接**：[我的网站](https://shawhintalebi.com/) | [预约通话](https://calendly.com/shawhintalebi)

**社交**：[YouTube 🎥](https://www.youtube.com/channel/UCa9gErQ9AE5jT2DZLjXBIdA) | [LinkedIn](https://www.linkedin.com/in/shawhintalebi/) | [Twitter](https://twitter.com/ShawhinT)

**支持**：[买我一杯咖啡](https://www.buymeacoffee.com/shawhint) ☕️

> [**免费获取我写的每一篇新故事的访问权限**](https://shawhin.medium.com/subscribe)
