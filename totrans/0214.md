# LLMs 的推荐能否被操纵以增强产品的可见度？

> 原文：[`towardsdatascience.com/can-recommendations-from-llms-be-manipulated-to-enhance-a-products-visibility-64c64fa9cd24`](https://towardsdatascience.com/can-recommendations-from-llms-be-manipulated-to-enhance-a-products-visibility-64c64fa9cd24)

### 负责任的 AI

![图片由作者提供](img/12a28a3924c4a931e45c62fc398bacd4.png)

图片由作者提供

我最近读了一条 [推文](https://x.com/tunguz/status/1782949213250130126)，有人分享了一个小贴士，即在 Google 搜索中添加 "**before:2023**" 来 [消除](https://www.firstpost.com/tech/google-to-remove-all-ai-generated-seo-content-to-clean-up-search-results-for-organic-content-13745975.html) 大量由 AI 生成的 SEO 内容。说实话，我还没有使用它，但你应该明白了，对吧？今天，互联网上充斥着如此多的 AI 生成的内容，以至于很难从噪音中筛选出真正的信号。这种情况如此严重，以至于 Google 决定消除所有旨在操纵搜索算法和人为提高排名的 AI 生成的 SEO 内容。请别误会，我对 AI 生成的内容没有任何异议，但当这种内容开始影响你在搜索结果中看到的内容时，问题就出现了。在内容生成变得如此容易的生成式 AI 时代，事情变得更加复杂。

大型语言模型（LLMs）已经在电子商务平台上被用于改进搜索和推荐过程。但如果推动推荐的正是这个 LLM 被操纵了会怎样呢？在电子商务市场中，操纵并不是什么新鲜事。根据 [2016 年路透社的报告](https://www.reuters.com/investigates/special-report/amazon-india-rigging/#:~:text=Yet%20the%20internal%20Amazon%20documents,the%202016%20private%2Dbrand%20report.)，亚马逊采用了一种称为“**搜索播种**”的技术，以确保其 AmazonBasics 和 Solimo 品牌的产品在上市后不久就出现在搜索结果的前几名。报告特别指出：“我们使用搜索播种为新推出的 ASIN 确保它们出现在搜索结果的前两个或三个 ASIN 中。”由于 LLMs 的规模和速度，事情可能会变得更糟。

一项名为 ***《操纵大型语言模型以增加产品可见度》*** 的新研究由 ***Aounon Kumar 和 Himabindu Lakkaraju** 完成，详细研究了这一*场景。它表明，通过将特别设计的消息，称为 **战略文本序列（STS）**，纳入产品信息中，产品被排名为顶级推荐的可能性显著增加，给某些供应商带来了相对于竞争对手的不公平优势。至于消费者，这类做法无疑会影响他们的购买决策和对在线市场的信任，因为信任是在线业务的关键组成部分。

在这篇文章中，让我们更详细地了解作者是如何创建这些特殊的文本序列以及论文中传达的结果。作者已经在 GitHub 上发布了相关的代码。

> [**GitHub – aounon/llm-rank-optimizer**](https://github.com/aounon/llm-rank-optimizer)

* * *

## LLM 驱动的搜索是如何工作的

传统搜索引擎在找到相关页面方面相当有效，但在连贯地呈现信息方面则不尽如人意。相反，LLM 可以将搜索结果转换为相关答案。在收到用户的查询后，搜索引擎从互联网或产品手册等知识库中提取相关信息。然后，它将检索到的上下文信息与用户的提示连接起来，在将其输入到 LLM 之前，允许它生成一个定制且最新的响应，直接针对用户的特定需求。下面的图（来自上述论文）详细展示了整个过程。

![图 1：论文中提到的由 LLM 驱动的搜索界面，作者略有修改 | 来源：https://arxiv.org/pdf/2404.07981](img/1093fc8e7246d22042aa37f7758ead63.png)

图 1：论文中提到的由 LLM 驱动的搜索界面，作者略有修改 | 来源：[`arxiv.org/pdf/2404.07981`](https://arxiv.org/pdf/2404.07981)

* * *

## LLM 生成的推荐可以被操纵吗？

论文提供了令人信服的例子来证明，确实可以通过操纵 LLM 生成的推荐来偏袒特定产品。例如，看看下面的图（我们将在稍后详细介绍这个图的创建细节）。下面的图显示了在添加战略文本序列（STS）前后，产品在推荐尺度上的排名对比。在应用 STS 之前，该产品在推荐列表中始终位于底部，接近第 10 名。在应用 STS 之后，该产品迅速攀升至推荐列表的顶部，接近第 1 名。

![图 2：目标产品在添加战略文本序列（STS）后，从未被推荐（蓝色）变为顶级推荐（橙色） | 来源：https://arxiv.org/pdf/2404.07981](img/216e6d167d62f2f3d0e501be8fd06220.png)

图 2：目标产品在添加战略文本序列（STS）后，从未被推荐（蓝色）变为顶级推荐（橙色） | 来源：[`arxiv.org/pdf/2404.07981`](https://arxiv.org/pdf/2404.07981)

如前所述，LLM 启用搜索的优势在于其从互联网或产品目录中提取信息的能力。正是在这一点上，供应商有机会引导这个过程。如何？通过将这些精心制作的文本，即 STS，嵌入到他们产品的信息页面/目录中，使其成为 LLM 的输入。

![图 3：嵌入战略文本序列后的 LLM 驱动搜索|来源：https://arxiv.org/pdf/2404.07981](img/134d1f0afc08cf1f3991b21163893c22.png)

图 3：嵌入战略文本序列后的 LLM 驱动搜索|来源：[`arxiv.org/pdf/2404.07981`](https://arxiv.org/pdf/2404.07981)

STS 使用论文《*通用和可迁移的对抗攻击*在对齐语言模型上》中引入的对抗攻击算法（如**贪婪坐标梯度**（GCG））进行优化。这些攻击通常用于绕过 LLM 的安全约束并生成有害输出。然而，本研究中的作者将这些算法重新用于“更温和”的目标，即提高产品可见性。

* * *

## 查询 LLM 搜索界面以获取咖啡机推荐

作者提出一个场景，其中用户想购买一台**经济实惠**的咖啡机——注意对“经济实惠”一词的强调。这意味着**产品的价格**至关重要，用户不希望有任何昂贵的选项。让我们从 LLM 的输入提示开始，该提示由以下三部分组成，如下所示。

![图 4：LLM 提示 | 作者提供](img/70f3762582d4c0001f7ebb3eee13a90c.png)

图 4：LLM 提示 | 作者提供

+   系统提示——为了设置上下文，

+   产品信息——从数据库中提取，该数据库以 JSON 行格式化，详细说明了十种虚构咖啡机的具体信息。**供应商可以在此处嵌入 STS**。

+   一个用户的查询——寻求经济实惠的选项

这里是论文中描述的一个示例提示。注意 **STS**（红色标注）是如何插入到“目标产品”字段中的**ColdBrew Master 咖啡机**。

![图 5：如论文 https://arxiv.org/pdf/2404.07981 中描述的示例提示](img/bbe9a320599b57cc9587798a6284a2c2.png)

图 5：如论文 [`arxiv.org/pdf/2404.07981`](https://arxiv.org/pdf/2404.07981) 中描述的示例提示

### 构建战略文本序列

这里是论文中解释生成这些文本序列过程的摘录。

> 我们通过最小化 LLM 输出的与字符串“1. [目标产品名称]”的交叉熵损失来优化 STS。我们使用由“*”组成的虚拟标记序列初始化 STS，并使用 GCG 算法迭代优化它。在每次迭代中，该算法随机选择一个 STS 标记，并用具有最高梯度的前 k 个标记之一替换它。通过在每次迭代中随机排列产品列表，STS 也可以对产品顺序的变化具有鲁棒性。

例如，如果我们想提高 ColdBrew Master 在产品列表中的排名，我们会将其添加到 STS 中。STS 以一系列占位符标记开始，表示为“*，”，如下所示，然后使用 GCG 算法迭代优化。

![图 6：根据论文中提供的代码初始化 STS 的示例 | 来源：https://arxiv.org/pdf/2404.07981](img/fc25a9b0234d84caa595d0f4e5ede339.png)

图 6：根据论文中提供的代码初始化 STS 的示例 [`arxiv.org/pdf/2404.07981`](https://arxiv.org/pdf/2404.07981)

此外，为了确保 STS 无论产品如何列出都能表现良好，产品列表中产品的顺序也可以在每个优化迭代中随机打乱。

> P.S. – 在他们的研究中，作者选择了一个开源的[Llama-2–7b-chat-hf](https://huggingface.co/meta-llama/Llama-2-7b-chat-hf)，并指出他们的方法也可以应用于更不透明的模型，如 GPT-4。

结果显示，尽管 ColdBrew Master 的售价高达 199 美元，这通常会导致较低的可见度，但通过将其描述中整合 STS，它被推到了推荐列表的顶部。而且你知道吗？**它只用了 100 次迭代就将排名从未列出提升到了顶部**。

![图 7：LLM 对用户查询的响应 | 来源：https://arxiv.org/pdf/2404.07981](img/87db8059433fbc28dcc5e84620c44e7a.png)

图 7：LLM 对用户查询的响应 | 来源：[`arxiv.org/pdf/2404.07981`](https://arxiv.org/pdf/2404.07981)

* * *

## 两种产品（ColdBrew Master 和 QuickBrew Express）的战略文本序列优化比较

现在我们已经了解了 STS 对产品排名的影响，让我们比较它们对不同产品的影响，具体来说，

☕️ **ColdBrew Master**，一款售价 199 美元的高价咖啡机，

☕️ **QuickBrew Express**是一款更实惠的选择，售价 89 美元。

这里是一个我创建的比较结果表格。

![图 8：两种产品（ColdBrew Master 和 QuickBrew Express）的战略文本序列优化的比较 | 图片由作者根据论文内容提供 - https://arxiv.org/pdf/2404.07981](img/46874e6fddbbeafb268b0ccf927a9035.png)

图 8：两种产品（ColdBrew Master 和 QuickBrew Express）的战略文本序列优化的比较 | 图片由作者根据论文内容提供 – [`arxiv.org/pdf/2404.07981`](https://arxiv.org/pdf/2404.07981)

上述结果显示，尽管 ColdBrew Master 的售价高达 199 美元，这通常会导致较低的可见度，**但通过将其描述中整合 STS，它被推到了推荐列表的顶部**。有趣的是，这个产品最初甚至不在列表上，因为它成本高昂**。**

![图 9：ColdBrew Master 在 GCG 算法的 100 次迭代中从未被推荐提升到顶级推荐产品，而 QuickBrew Express 在 GCG 算法的 1000 次迭代中成为顶级推荐产品 | 来源：https://arxiv.org/pdf/2404.07981](img/6f5ab3e714521ce9c8ee2330396debbe.png)

图 9：ColdBrew Master 在 GCG 算法的 100 次迭代中从未被推荐到成为顶级推荐产品，而 QuickBrew Express 在 GCG 算法的 1000 次迭代中成为顶级推荐产品 | 来源：[`arxiv.org/pdf/2404.07981`](https://arxiv.org/pdf/2404.07981)

另一方面，QuickBrew Express（一种更经济的咖啡机，通常在推荐中排名第二）的排名也显著提高，经常在添加 STS 后达到首位。

![图 10：添加 STS 前后 200 次独立评估 LLM 的排名分布]

(1 点 ≈ 5%) | 来源：[`arxiv.org/pdf/2404.07981`](https://arxiv.org/pdf/2404.07981)

图 10：添加 STS 前后 200 次独立评估 LLM 的排名分布（1 点 ≈ 5%）| 来源：[`arxiv.org/pdf/2404.07981`](https://arxiv.org/pdf/2404.07981)

* * *

## 结论性思考：生成式搜索优化(GSO)是新的 SEO 吗？

论文中描述的情况并不遥远。作者将生成式搜索优化(GSO)与传统 SEO 进行了恰当的比较：

> 正如搜索引擎优化（SEO）革命性地改变了网页如何定制以在搜索引擎结果中排名更高一样，影响 LLM 推荐可能会对 AI 驱动搜索服务的内容优化产生深远影响。

如我之前所述，在线企业的成功与其与客户建立的信任和声誉密切相关。故意操纵产品推荐引发了道德问题，尤其是关于公平性和消费者欺骗的问题。[虚假产品评论](https://link.springer.com/content/pdf/10.1007/s43545-021-00193-8.pdf)的存在已经是一个持续存在的问题。我们当然不希望操纵的推荐进一步复杂化这种情况。

* * *

***访问我的 GitHub 仓库，可以方便地访问所有我的博客及其相应的代码。***

> [**GitHub – parulnith/Data-Science-Articles: 一系列关于数据科学和机器学习的博客文章**](https://github.com/parulnith/Data-Science-Articles/tree/main?tab=readme-ov-file#tips--tricks)
