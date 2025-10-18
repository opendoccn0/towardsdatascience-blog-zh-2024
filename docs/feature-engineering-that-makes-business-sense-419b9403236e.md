# 具有商业意义的特征工程

> 原文：[`towardsdatascience.com/feature-engineering-that-makes-business-sense-419b9403236e`](https://towardsdatascience.com/feature-engineering-that-makes-business-sense-419b9403236e)

![Business-Friendly feature engineering - Image by DALL-E3](img/66dca4b2056b780f4cf6dd2f98cd2c89.png)

Business-Friendly feature engineering – Image by DALL-E3

* * *

当涉及到商业应用中的机器学习时，你很可能会与商业利益相关者合作实施你构建的模型：你正在为他们构建一个可以改善他们的流程或目标的工具。

除非你帮助的商业领域在分析方面很先进并且对机器学习有很好的理解（这很少见），否则说服利益相关者你的模型是有意义的至关重要。

然而，深度学习和基于树的模型，如 XGBoost 或随机森林模型，相当于是黑盒。因此，向你的利益相关者提供关于你的模型做了什么——或者更确切地说，是什么影响了模型——的见解是关键。像[SHAP plots](https://medium.com/@shahooda637/all-you-need-to-know-about-shap-for-explainable-ai-8ad35a05e6ec)这样的工具对你理解哪些特征是预测性的，以及它们的方向性（特征的值是低/高 = 对预测的正面或负面影响）非常有用。但你是如何决定你想要专注于哪种类型的特征的？

你可以添加和乘以所有可能的特征组合，并将这些组合放入你的模型中，但你有多大可能创造出预测性特征？你将如何确保你的特征代表了一个有意义的或有价值的行为或价值？

在这篇文章中，我将概述三种你可以创建有意义的特征的方法：

+   比率

+   趋势

+   粒度

* * *

![Photo by Victoria Strukovskaya on Unsplash](img/679e98a07d8ec411c540ad8d3ae24ba2.png)

Photo by [Victoria Strukovskaya](https://unsplash.com/@struvictoryart?utm_source=medium&utm_medium=referral) on [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)

## 1 – 比率

代表原始值（计数、金额等）的特征是开始的地方，并且通常是你在数据中找到的默认值。然而，它们往往隐藏或淡化一些信息。通过它们的相应百分比来补充这些特征可以显著提高你模型的预测能力。

例子：

+   **在线交易数量**。

这是一个用于评估在线参与度的特征示例。值越高意味着在线参与度越高。但是，当我们将其作为绝对值使用时，这可能会产生误导。让我们看看客户 A 和客户 B，他们在过去三年内都完成了 5 次在线交易。如果我们按绝对值衡量，他们的在线参与度水平将是相同的。但是，客户 A 总共完成了 100 次交易，而客户 B 完成了 5 次交易。在这种情况下，他们各自的在线交易比例将是 5%和 100%。这讲述了一个完全不同的故事：客户 A 在线参与度不高，而客户 B 是专在线的客户。

+   **特定类别的支出（或商品数量）**。

同样，如果你试图评估客户与特定产品类别的参与度，将这个值作为绝对值并不将信息置于上下文中。将这个特定类别的支出表达为总支出的百分比会讲述一个更详细的故事。

* * *

![由 Chris Liverani 在 Unsplash 上的照片](img/02ad67aedfc5ec2a2564ac52fa509561.png)

Photo by [Chris Liverani](https://unsplash.com/@chrisliverani?utm_source=medium&utm_medium=referral) on [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)

## 2 – 趋势

数据中存在的值通常是某个时间点的指标快照，或者可能是该指标在特定时间段内的总结。这移除了很多关于指标如何变化的信息。通过尝试创建捕捉这些指标随时间趋势的特征，我们可能能够为模型提供模式，从而提高预测能力。

示例：

+   **过去三年内购买的商品总数**

在长时间内查看汇总值可能会有所帮助，因为它可以平滑噪声，特别是对于购买频率较低的行业和客户来说。然而，信息损失是相当大的：我们是否观察到这个指标随时间有任何变化？客户是否一直以相同的数量购买商品，或者随着时间的推移一直在增加，或者一直在减少？捕捉到一些随时间变化的新功能可能就像“今年与去年相比的商品数量变化，上个月与上上个月相比，上个月与去年同月相比……”这样简单。你甚至可以更复杂一些，尝试通过拟合选择的回归线来捕捉趋势，并将线的参数作为描述趋势的特征：对于线性回归，你的新特征将是每个客户拟合线的斜率和截距。

+   **过去三年总支出**

同样，我们可以通过添加代表支出趋势的特征来增加信息——以及可能的预测能力。与过去 6 个月的平均支出相比，顾客上个月多花了还是少花了？现在你已经有了代表比率的特征，你可以查看这些趋势随时间的变化：“今年与去年相比，X 类别的支出百分比变化”将说明顾客是开始转向还是变得更加专一于该类别。

* * *

![放大数据。图片由 DALL-E3 提供](img/d5b79fd5e182a3a77c5ca5ff7e5c6622.png)

放大数据。图片由 DALL-E3 提供

## 3 – 粒度

当一个特征显示出高预测能力时，值得花时间去探索这个特征的变体，这些变体可能具有更高的预测能力。

我们能否更精确地描述这个特征试图测量的内容？

我们能否对试图测量的这个特征不那么精细？

示例：

+   **年龄**

年龄是获得信用卡可能性明显的强预测因素——当你 19 岁时，你就可以合法使用信用卡了。年龄通常在数据中以年为单位表示。当我们观察到年龄是我们构建的信用卡模型中的顶级特征时，我们想如果我们用天数来表示年龄，可能会得到更好的特征——结果证明这是真的！顾客离 19 岁生日越近，获得信用卡的可能性就越大，而如果我们用年数来表示年龄，我们就错过了这一层面的细节。

+   **账户余额**

当查看历史银行数据时，账户余额通常是一个快照（月末/周末/日最后一天的余额）。这可能会隐藏在特定时间段内账户中发生的资金流动量。创建能够捕捉这种流动量的特征可能是关键的：“总信贷/借记”可以讲述账户活动的故事，而不仅仅是余额本身。

* * *

## 结论

这里就是了——通过用有意义的比率表达你的特征，通过测量时间趋势，以及通过放大或缩小你的特征，你可以在保持你的特征对业务利益相关者可解释的同时，显著提高你模型的预测能力。

如果你对我的其他关于商业数据科学的文章感兴趣，不要犹豫去查看：

> [**客户流失：当客户不告诉他们要离开时，如何定义流失**](https://towardsdatascience.com/customer-attrition-how-to-define-churn-when-customers-do-not-tell-theyre-leaving-ddde83e24e8e)
> 
> [**商业中的机器学习：数据科学课程不会教你的 5 件事**](https://towardsdatascience.com/machine-learning-in-business-5-things-a-data-science-course-wont-teach-you-b5668dd6aeb7)
> 
> [**客户细分：不仅仅是聚类**](https://towardsdatascience.com/customer-segmentation-more-than-clustering-a7226a9ff138)
> 
> [提升你的数据科学职业生涯：如何成为一名高级数据科学家](https://towardsdatascience.com/elevate-your-data-science-career-how-to-become-a-senior-data-scientist-5d7546d060e2)

## 参考文献

[1] I.Choudhary, 关于 SHAP 可解释 AI，你需要知道的一切？(2023) [`medium.com/@shahooda637/all-you-need-to-know-about-shap-for-explainable-ai-8ad35a05e6ec`](https://medium.com/@shahooda637/all-you-need-to-know-about-shap-for-explainable-ai-8ad35a05e6ec)
