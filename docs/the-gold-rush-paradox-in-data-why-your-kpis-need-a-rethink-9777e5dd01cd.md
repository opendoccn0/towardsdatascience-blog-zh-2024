# 数据的“淘金热”悖论：为什么你的 KPI 需要重新思考

> 原文：[`towardsdatascience.com/the-gold-rush-paradox-in-data-why-your-kpis-need-a-rethink-9777e5dd01cd`](https://towardsdatascience.com/the-gold-rush-paradox-in-data-why-your-kpis-need-a-rethink-9777e5dd01cd)

不是 Medium 会员？免费[这里](http://www.getorchestra.io/blog/the-gold-rush-paradox-in-data-why-your-kpis-need-a-rethink) 🚀

## 引言

在过去几年中，我在数据工程领域观察到的一个有趣的悖论。

一方面，数据和 AI 被吹捧为[新石油](https://www.forbes.com/sites/nishatalagala/2022/03/02/data-as-the-new-oil-is-not-enough-four-principles-for-avoiding-data-fires)。数据工程社区正在以[飞速](https://www.reddit.com/r/dataengineering/comments/1gfht9q/joined_this_subreddit_in_the_last_10m_why/)的速度增长。一些数据工程师“成名”并报告了[60 万美元的薪水](https://podcasts.apple.com/au/podcast/124-meet-the-million-dollar-data-engineer-w-zach-wilson/id1547386535?i=1000666885321)。肯定有一些真正的成果……

尽管如此，数据中存在严重问题。在许多组织中，数据团队被视为[成本中心](https://www.bigeye.com/blog/transforming-your-data-team-from-cost-center-to-value-center)，许多人在 2022 年[https://365datascience.com/trending/who-was-affected-by-the-2022-2023-tech-layoffs/]被裁减。重复或[模型蔓延](https://www.youtube.com/watch?v=7hdlZ6rDa5g)现象普遍存在，[治理](https://www.park.edu/blog/the-importance-of-data-governance-in-todays-business-environment/#:~:text=The%20landscape%20of%20data%20governance,frameworks%20are%20implemented%20and%20maintained.)正在上升。

企业几乎无法充分利用他们的数据，该领域的执行人员和领导普遍认为，所有这些经过工程处理的数据的整体质量相当低[https://govmarketnews.com/only-22-of-states-have-ai-ready-data-quality-programs-survey-finds/]; 当然不是为 AI 准备好的。

这导致了“淘金热”悖论：

> “淘金热”悖论概括了数据和高价值 AI（类似于现代淘金热）之间的高价值定位与使数据真正对业务有价值所面临的巨大困难之间的紧张关系。尽管人才和投资涌入，但公司仍然在数据质量、治理和数据的实际效用上挣扎。换句话说，数据被视为极其有价值，但企业往往未能将其精炼成有用的东西，导致高薪和强烈需求与实际业务成果脱节。

一种可能的解释是由于[数据工程与软件工程之间的差异](https://medium.com/@hugolu87/data-engineering-is-not-software-engineering-d059325b8dc7)。

> [**数据工程不是软件工程**](https://medium.com/@hugolu87/data-engineering-is-not-software-engineering-d059325b8dc7)

软件工程的艺术已经磨练了许多年。现在，[DORA 指标](https://docs.gitlab.com/ee/user/analytics/dora_metrics.html)通常被接受为使用敏捷方法有效管理软件团队的**标准**。

对于数据工程，没有类似的框架。DORA 指标对数据团队的便携性是可疑的。

在这篇文章中，我们将探讨一些数据工程团队使用的指标，并展示为什么这些指标需要重新思考，才能真正使数据团队表现出色。

## 设置和用例

数据工程的用例差异很大。一个数据工程师可能负责维护一个 Kafka 集群，该集群以近乎实时的方式摄取和转换 PB 级数据，为专有交易业务服务——这种用例是运营类的。

提到的那位年薪 60 万美元的数据工程师在 Netflix 工作——我也会将其归类为运营类。

从 Salesforce 每日摄取数据以计算交易提前期，并将此信息呈现给销售人员以更好地了解他们的表现，这也被称为数据工程。这更多的是“商业智能”或“BI”用例。

Chat GPT 将 BI 定义为

> **BI（商业智能）**是收集、分析和转换原始数据为可操作见解的过程，以帮助业务做出明智的决策。它涉及一系列技术、工具和实践的组合，允许组织分析历史和当前数据，以改善战略、战术和运营决策。

我实际上认为，当数据工程的日常工作更像软件工程时，DORA 指标就很好地延续了下来。你本质上是在发布代码，维护基础设施，而且你最终的产品是**数据**而不是应用或软件，但日常工作的内容是不同的。

BI（商业智能）存在淘金悖论。

## 当前状态：技术工程师的技术指标

当数据工程师和数据分析工程师的绩效评估进行时，正如不可避免的那样，关于使用哪些指标的问题是一个公开的问题。

数据团队考虑的一个常见指标是失败率——失败的数据管道的百分比。

例如，你可能有一个每月失败一次的小时级管道。那相当于 1/24*30 = 0.1%。很好，对吧？

问题在于，在 BI 中，这可能会产生负面影响。

那次单独的失败可能发生在月底的 9 点，当时财务团队成员正在依赖这些数据来帮助他们自动化月度结账。

如果在那个时间点上失败，那么他们就无法做出决定。这里没有提供 BI 服务。

因此，数据工程师正在做得很出色，但在这个夸张的例子中，工作的价值实际上为 0。

## 答案：调整 KPIs

基本上，存在激励不匹配的问题。尽管数据工程师实际上被业务有效雇佣，但对于业务来说，他们的 KPIs 并没有反映这一点。

他们的流程也是如此——许多数据团队缺乏数据编排、可观察性、数据质量测试、自动警报给最终用户等等。缺乏这些基础设施的核心部分增加了对最终用户产生不利影响的可能性，并且有害——这些都是软件工程师宁愿放弃也不愿没有的事情。

**答案是重新调整 KPI 以重新调整激励措施**。

数据团队应该专注于他们试图解决的问题，并相应地调整。例如，你可以将 KPI 改为月末收到的票证或数据请求的数量。

数据团队也应该参考软件工程的相关部分，但不是全部。

DORA 指标可能是一个有用的组成部分（速度首先想到），但监控失败率注定会失败。

![关键的 DORA 指标。想象作者的作品](img/faf1b0af4ee96b662b794db6ae4d5474.png)

关键的 DORA 指标。想象作者的

数据团队应该注意的一个领域是标准——软件工程师采用了一种[持续集成和持续部署](https://medium.com/orchestras-data-release-pipeline-blog/a-new-paradigm-for-data-continuous-data-integration-and-delivery-miniseries-part-5-a3338b3ffd03)的文化。

这需要仔细设置，从端到端监控和记录发布管道，质量检查，测试等等。软件工程师可能会花费从[25%到 70%](https://www.quora.com/As-a-software-engineer-do-you-spend-more-time-writing-unit-tests-than-the-actual-business-logic)的时间编写测试——这是一个广泛的陈述，但大多数为 BI 用例服务的数据工程师并不这样做。

我们已经看到，如果我们要这样概括，极高的正常运行时间对于完成工作至关重要（也许你不知道财务何时需要数据，但如果有他们不知道的失败或不准确，这将是有害的）。

如果我们没有与软件工程师相同的稳健基础设施和测试水平，我们如何期望提供这样的服务？

不仅需要重新调整 KPI，整个文化和对测试、CI/CD 和可用性的方法也需要改变。

## 结论

但并非全是悲观！有许多[精彩的案例研究](https://www.snowflake.com/en/customers/all-customers/)表明，在数据与 AI 的黄金时代，数据团队在阳光明媚的时候正在大获全胜。

然而，对于 BI 用例，最终产品的水平在总体上还有很长的路要走。

一个可能的解决方案是重新调整数据团队和分析团队使用的 KPI。此外，建议改变数据工程团队关于*风险*和*可接受性*的思维方式，使其更接近软件工程团队。

这将是一项艰巨的任务。许多数据工程师，包括我自己，都是从分析师或非技术背景转行进入这个领域的。[从数据分析师转型为数据工程师](https://www.interviewquery.com/p/data-analyst-to-data-engineer)。对于软件工程的最佳原则，这不是一蹴而就就能掌握的（作为一家[软件公司](https://www.getorchestra.io/)的创始人，我对此深有体会）。

不可避免的是，关键绩效指标（KPIs）需要改变。数据世界正迫切需要一套标准化的框架来有效地管理数据团队。这个领域正在快速变化，我个人也非常期待的是，工具越来越少，最佳实践越来越多。
