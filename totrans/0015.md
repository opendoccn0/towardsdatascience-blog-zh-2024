# 330 周的数据可视化：我的旅程和关键要点

> 原文：[`towardsdatascience.com/330-weeks-of-data-visualizations-my-journey-and-key-takeaways-93f824714dd1`](https://towardsdatascience.com/330-weeks-of-data-visualizations-my-journey-and-key-takeaways-93f824714dd1)

自从 2018 年开始我的全职数据科学工作以来，我就一直每周制作[一个可视化](https://yudong-94.github.io/personal-website/data%20viz/WeeklyViz2024/)。现在，超过 330 周后，我认为这是我真正引以为傲的成就。在咖啡聊天中，人们经常问我关于这件事，这激发了我写这篇文章并分享我的旅程和关键要点。

我将介绍我是如何开始的，如何找到可可视化的数据集，如何选择合适的可视化工具，我所学到的知识，以及给有志于数据可视化的人士的技巧。

## 我是如何开始的

当我开始我的第一份全职工作时，我的导师，一位 Tableau 大师，向我介绍了[MakeOverMonday](http://makeovermonday.co.uk/)项目。

> 欢迎来到 MakeOverMonday！
> 
> MakeOverMonday 是你每周与自己和数百位热情的数据人士的学习和发展约会。免费！
> 
> 每周一加入我们，使用给定数据集进行工作，创建更好、更有效的可视化，并帮助我们使信息更易于获取。
> 
> MakeOverMonday 社区每周从全球各地聚集在一起，我们希望你能成为其中的一员。

这是一个令人惊叹的社区，如果你在寻找 Tableau 数据可视化的灵感，我强烈推荐。

从那时起，我每周一都花一个小时来可视化 MakeOverMonday 上发布的数据集。我在[Tableau Public](https://public.tableau.com/app/profile/yu.dong/vizzes#!/)上发布我的可视化，并写[一篇简短的博客文章](https://yudong-94.github.io/personal-website/tags/#data-visualization)来分享数据洞察。

![我的近期每周可视化选择（更多内容请见我的 Tableau Public）](img/3f3363cf04a7a5115b76c8c9977765be.png)

我的近期每周可视化选择（更多内容请见我的[Tableau Public](https://public.tableau.com/app/profile/yu.dong/vizzes)）

## 如何找到可可视化的数据集

初始时，我遵循 MakeOverMonday 每周发布的数据集。然而，该项目在 2021 年 9 月暂停了一年。每周运行社区是一项巨大的承诺，所以我完全理解需要休息。因此，从 2021 年 10 月开始，我开始每周寻找自己的数据集进行可视化。

我很快意识到，每周找到一个“可可视化的”数据集可能具有挑战性。有时，我花了一个多小时寻找数据集，但实际创建可视化只用了 15 分钟——我试图将可视化时间限制在 30 分钟以内，使其更具可持续性。以下是我采用的一些寻找数据集的方法：

**1\. 与我的个人兴趣或经验相关的数据集**: 我的可视化想法通常源于我的兴趣或经验。当我心中有一个具体的数据问题时，我会在网上搜索相关的数据集——数据挖掘也是重要的数据科学技能哦。例如，我对高峰通勤时段最繁忙的 Caltrain 站很感兴趣，所以我找到了 Caltrain 报告中的数据集并创建了 [这个可视化](https://public.tableau.com/app/profile/yu.dong/viz/20220919CaltrainPeakTimePassengerFlow/CaltrainPeakTimePassengerFlow)。

![Caltrain 高峰时段乘客流量可视化](img/fa887158dc236dd5f0dd51557430b413.png)

Caltrain 高峰时段乘客流量 [可视化](https://public.tableau.com/app/profile/yu.dong/viz/20220919CaltrainPeakTimePassengerFlow/CaltrainPeakTimePassengerFlow)

**2\. 可视化通讯**: 我订阅了像 [Chartr](https://www.chartr.co/newsletters) 和 [Statista](https://www.statista.com/newsletter/subscription) 这样的通讯，它们提供了优秀的可视化灵感和有趣的数据主题。我喜欢分析它们的可视化为什么有效，以及我如何可能创造出不同（或更好）的东西。

![美国记录音乐收入可视化（灵感来自 Chartr）](img/b628e8849660a8ae7325d19ce9fed46e.png)

美国记录音乐收入 [可视化](https://public.tableau.com/app/profile/yu.dong/viz/20240408USRecordedMusicRevenue/USRecordedMusicRevenue)（灵感来自 [Chartr](https://www.chartr.co/newsletters/2024-04-07)）

**3\. [Kaggle](https://www.kaggle.com/datasets)**: 当我缺乏灵感时，我会转向 Kaggle。它提供了各种主题的广泛数据集，浏览它们常常能激发新的可视化想法。

![美国航空公司准点率可视化（数据来自 Kaggle）](img/34fc9deca8ddd51a842de4fbe6ecfb67.png)

美国航空公司准点率 [可视化](https://public.tableau.com/app/profile/yu.dong/viz/20220829US10LargestArlinesOn-timeFlights/US10LargestAirlinesOn-timeFlight2012-2022)（数据来自 [Kaggle](https://www.kaggle.com/datasets/ryanjt/airline-delay-cause)）

**4\. 其他可靠的数据来源**: 如 [美国劳工统计局](https://www.bls.gov/opub/ted/) 这样的权威机构和像 [YouGov](https://today.yougov.com/) 这样的市场研究公司会定期发布高质量的数据集。许多州和城市也有开放数据门户（例如 [`data.ca.gov/`](https://data.ca.gov/)），数据资源丰富。

![美国按性别和种族划分的中位数收入可视化（数据来自美国人口普查局）](img/5ef07a00119175babf14803b201b609c.png)

美国按性别和种族划分的中位数收入 [可视化](https://public.tableau.com/app/profile/yu.dong/viz/20240318USMedianIncomebySexandRace/MedianIncomebySex)（数据来自 [美国人口普查局](https://www.census.gov/data/tables/time-series/demo/income-poverty/historical-income-people.html)）

**5. ChatGPT**：我也开始向 ChatGPT 寻求可视化想法。虽然它是一个很好的头脑风暴伙伴，但它偶尔会提供无效链接 😂。

**6. 我的个人数据**：作为一名数据科学家，我喜欢收集关于自己的数据。例如，我跟踪我的日常开支，以便更好地管理我的财务。在下面的图表中，我查看了我从 Apple Watch 导出的健康数据，以了解远程办公如何影响我的活动水平。

![我的 Apple Watch 健康数据可视化](img/153217d7f9d29e543a77ec5dd567be40.png)

我的 Apple Watch 健康数据[可视化](https://public.tableau.com/app/profile/yu.dong/viz/20211227HowMuchLessActiveIHaveBeenSinceWFH/AppleWatchActivityDataViz)

在[这篇文章](https://medium.com/@ydong029/from-web-pages-to-insights-integrating-web-scraping-and-text-analysis-with-gpt-f2fc1276ce1e)中，我创建了自己的数据集，从过去的可视化博客中分析我的可视化习惯，使用了网络抓取技术和 OpenAI API。如果你对我的最爱主题和最常用的图表类型感兴趣，请查看。

## **如何选择可视化工具**

我使用 Tableau 进行每周的可视化，主要是因为我在第一份工作中用它来做仪表板和报告。然而，还有许多其他选项可供选择。

在我看来，Tableau 是最可定制且直观的可视化工具。它非常适合创建视觉吸引力和创意丰富的可视化。我总是对 Tableau [Viz of the Day](https://public.tableau.com/app/discover/viz-of-the-day)中突出的仪表板印象深刻。Tableau 还有一个活跃的社区，提供了大量的教程和建议。尽管企业许可证很昂贵，但 Tableau 为个人使用提供了带有大部分所需功能的免费桌面应用程序。以前，你只能将可视化保存到 Tableau Public，这是我对于免费应用程序的最大抱怨，但最新版本允许本地保存。

在我目前的工作中，我也使用了 Looker。对于个人可视化，Looker Studio（原名 Google Data Studio）是另一个不错的选择。尽管它们的名字相似，但 Looker 是 Google 收购的企业级 BI 工具，而 Looker Studio 是一个免费的 BI 工具，最初是 Google Data Studio，后来更名为 Looker Studio。它很容易与 Google 产品（如 Google Sheets）集成，并提供各种图表类型，包括桑基图，这在 Tableau 中可能比较难以创建。它也非常容易通过直观的用户界面（在我看来，与 Excel 有些相似）开始使用。然而，如果你想要完全个性化你的可视化，它的可定制性就相对较少。

其他替代方案包括 Power BI 和更灵活的编程包，如 Plotly 和 d3.js。请在评论中告诉我你最喜欢的可视化工具！

## **我的数据可视化里程碑**

1.  **第 1 周（2018-01-08）**：开始使用 MakeOverMonday 进行我的第一个每周可视化。

1.  **第 100 周（2019-11-25）**：完成了我的第 100 个每周可视化。

1.  **第 145 周（2020-10-05）**：发布了一个 Tableau 仪表板来可视化一项新的工作签证政策提案的影响，并在[LinkedIn](https://www.linkedin.com/posts/yudong1994_h1bvisa-activity-6720134269953564672-J-eu?utm_source=share&utm_medium=member_desktop)上发布，该帖子获得了 543 个 LinkedIn 反应和 6000+的仪表板浏览量。

1.  **第 197 周（2021-10-04）**：开始寻找自己可视化的数据集。

1.  **第 261 周（2022-12-31）**：完成了我的每周可视化之旅 5 年的连续记录，并在[LinkedIn](https://www.linkedin.com/posts/yudong1994_data-datascientist-visualization-activity-7015859787162673152-YhsY?utm_source=share&utm_medium=member_desktop)上发布了我的成就，该帖子获得了 24k+的浏览量。

1.  **第 338 周（2024-06-17）**：今天我还在坚持这个习惯 :) 我的目标是达到至少 7 年的里程碑，所以我还有 365 个可视化作品要分享（那是一年中的每一天！）

## 我学到了什么

持续进行超过 330 周的每周可视化之旅是非常有回报的。以下是我的主要收获：

1.  **学习最佳可视化实践**：最好的学习方式是通过实践。回顾我的可视化作品，我可以看到我的技能是如何发展的。例如，我过去经常在一个可视化中塞入多个图表，但现在我专注于只保留讲述故事最相关的信息。加入像 MakeOverMonday 这样的社区特别有帮助，因为你可以看到其他人如何可视化相同的数据集，激发新的想法。

1.  **练习数据分析和讲故事**：在我的每周博客帖子中，我描述数据集，展示可视化，并总结洞察。形成数据问题、找到数据集和创建可视化的这个过程是日常数据科学工作的基础，而每周进行这个过程可以磨练我的数据讲故事技能。

1.  **构建投资组合**：每周发布可视化作品丰富了我的投资组合，展示了我的数据科学技能，并帮助我推进我的职业生涯。我甚至在看到我的[投资组合网站](https://yudong-94.github.io/personal-website/)后，有招聘人员通过 LinkedIn 联系我。我计划再写一篇帖子，分享构建数据科学投资组合网站的建议。请保持关注！

## **对有志成为数据可视化师的建议**

回顾这段旅程，以下是我想要与那些想了解更多关于数据可视化的人分享的一些建议：

1.  **从小处着手**：从简单的数据集开始，逐渐承担更复杂的项目。

1.  **加入社区**：与像 MakeOverMonday 这样的社区互动可以提供灵感和反馈。

1.  **追随你的兴趣**：思考你感兴趣的话题，并尝试可视化它们，使这个过程更加愉快和充实。

1.  **反思和迭代**：定期回顾你的工作，寻找改进的领域。

## 最后的想法

这段创建每周可视化图表的旅程是一次难以置信的学习经历，也是对一致性的力量的证明。它提升了我的技能，拓宽了我的视野，并让我与一个充满活力的数据爱好者群体建立了联系。如果你对数据可视化充满热情或希望提高你的数据讲故事技巧，我鼓励你踏上类似的旅程。祝你们可视化愉快！
