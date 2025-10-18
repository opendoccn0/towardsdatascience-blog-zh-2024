# Voyage Multilingual 2 嵌入评估

> 原文：[`towardsdatascience.com/voyage-multilingual-2-embedding-evaluation-a544ac8f7c4b`](https://towardsdatascience.com/voyage-multilingual-2-embedding-evaluation-a544ac8f7c4b)

创造最佳 AI 工具的竞赛正在升温，这得益于对高级语言模型需求的增加。

**Voyage AI**通过提供最先进的嵌入模型，迅速成为这一领域巨头的竞争者，并刚刚宣布了一项新发布——一个全新的多语言嵌入模型，名为：

> **voyage-multilingual-2**

**在这篇文章中，我展示了我对 voyage-multilingual-2 在领域内最先进技术的独立性能分析。**

> **注意：我的分析包括 17 种语言！** ⭐

Voyage 的新模型将如何与 OpenAI、Google、Cohere 和 E5 竞争？

（如果您只对结果感兴趣，请跳转到**结果 📊**部分）

* * *

> **免责声明**：我已经与 Voyage AI 联系了几个月，期待他们新多语言模型的发布，并在发布前获得了预览一些模型的机会。
> 
> 话虽如此，我的分析是一项独立研究，我没有为他们撰写任何内容的报酬。

* * *

## 官方指标 📊

Voyage AI 已经撰写了一篇博客文章，[在此处链接](https://blog.voyageai.com/2024/06/10/voyage-multilingual-2-multilingual-embedding-model/)，其中展示了官方模型评估。

根据帖子，`voyage-multilingual-2`针对多语言检索和检索增强生成（RAG）进行了优化，并在包括法语、德语、日语、西班牙语和韩语等主要语言在内的多数语言中优于 OpenAI 和 Cohere 的多语言嵌入模型。

此外，他们指出，voyage-multilingual-2 比表现第二好的模型高出 5.6%，并强调他们的模型支持 32K 的上下文长度。

他们通过检索基于**余弦相似度**的前 10 个文档来评估模型，并测量[归一化折现累积增益](http://www.evidentlyai.com/ranking-metrics/ndcg-metric#:~:text=Normalized%20Discounted%20Cumulative%20Gain%20(NDCG)%20is%20a%20ranking%20quality%20metric,DCG%20representing%20a%20perfect%20ranking.)（**NDCG@10**）。

请参阅他们的[博客文章](https://blog.voyageai.com/2024/06/10/voyage-multilingual-2-multilingual-embedding-model/)中的视觉内容。

* * *

值得一提的是，Anthropic，作为大型语言模型的主要提供商，虽然自身不提供嵌入 API，但强调 Voyage AI 是一个强大的嵌入 API 提供商。更多详情，请参阅 Anthropic 关于嵌入的文档：

+   [`docs.anthropic.com/en/docs/embeddings`](https://docs.anthropic.com/en/docs/embeddings)

* * *

在我们通过评估方法和结果之前，让我们首先快速了解一下如何使用 Voyage AI 的新模型。

* * *

## 如何使用 Voyage AI 的嵌入模型 🚀

Voyage AI 已经发布了一个 Python 客户端库，我们可以使用它。

### 安装

```py
pip install voyageai
```

> [**voyageai**](https://pypi.org/project/voyageai/0.1.6/)

### 代码使用示例

要使用 Voyage AI 的嵌入，请在他们的网站上创建一个账户并生成一个 API 令牌。

前五千万个标记应该是免费的。

```py
 import voyageai

voyageai_client = voyageai.Client(api_key=VOYAGE_API_KEY)

# Embedding documents
documents = ["example document one", "example document two", "example document three"]
documents_embeddings = voyageai_client.embed(documents, model="voyage-multilingual-2", input_type="document").embeddings

# Embedding query
query = "this is a query"
query_embeddings = voyageai_client.embed([query], model="voyage-multilingual-2", input_type="query").embeddings
```

* * *

## 我的独立评估 📊

我使用我开发的语料库独立评估了 Voyage AI 最新多语言嵌入模型`voyage-multilingual-2`的性能。

* * *

### 17 Languages

对于这次分析，我在下表中详细测试了**17 种不同语言**的 voyage-multilingual-2 模型，其中包括语言列表及其相应的语言代码。

![表格中包含在我独立分析中的语言[图片由作者提供]](../Images/8d44df71928cffce0a5073e5fb48ef48.png)

表格中包含在我独立分析中的语言[图片由作者提供]

* * *

### 语料库

我创建了包含 200 个句子[数据集](https://github.com/LarsChrWiik/lars_datasets/tree/main/topics_dataset_50)的语料库，这些句子分布在 50 个不同的主题中，其中一些主题密切相关。需要注意的是，我使用了 GPT-4 将数据集从英语翻译成其他 16 种语言。

此外，请注意，与长上下文文档相比，这些句子相对较短，并且文档的长度可能会影响检索性能。

* * *

### 标准化折现累积收益（NDCG@10）

我使用标准化折现累积收益（NDCG@10）指标评估了 voyage-multilingual-2 的性能，该指标根据预测的相关性评估排名质量。

让我们分解一下如何计算这个指标。

对于数据集中的每个句子，嵌入模型根据它们的关联性或可能性使用**余弦相似度**生成一个**按排名排序的主题列表**。

然后，我们可以计算每个排名位置（acc@rank）的**准确率**，这可以解释为正确预测主题的比例，直到该排名。从逻辑上讲，准确率得分将保持不变或随着排名位置的增大而增加。

让我们来看一个 Acc@rank 的例子：

> Acc@Rank: [0.88, 0.94, 0.96, 0.97, 0.98, 0.99, 0.99, 1, 1, 1]

我们现在可以计算**累积收益（CG）**，这是每个排名位置的关联性得分的总和。如果我们用 _i*表示位置*i*的关联性得分，那么排名位置*k*（CG@k）的*CG*是：

![](img/e70198c98d6bd6fad4cceb1cd8870531.png)

对于我们的例子，它将是：

> CG = [0.88, 1.82, 2.78, 3.75, 4.73, 5.72, 6.71, 7.71, 8.71, 9.71]

然而，从逻辑上讲，对排名进行不同权重是有意义的——这意味着排名更高的结果应该对整体相关性得分有更大的影响。这就是**折现累积收益（DCG）**发挥作用的地方。

DCG 引入了对排名进行权重的对数折现因子，确保排名更高的结果对收益的贡献高于排名较低的结果。

DCG@k 的公式是：

![图片](img/3604666736e32e5c03f9ab408895e353.png)

在我们的例子中，DCG@10 将是：

![图片](img/1fa8bdec357fdb7378bc552814403cc9.png)

虽然 DCG 提供了排名质量的度量，但由于其值取决于排名列表的长度和相关性分数的规模，因此可能难以解释。

这就是**归一化折现累积增益（NDCG）**变得有益的地方。NDCG 通过使用**理想折现累积增益（IDCG）**来归一化 DCG 值，这是完美排序的 DCG。

这是 NDCG@k 的公式：

![图片](img/33c6e3ea4936eb4a0010a20d36cba59b.png)

由于我们处理的是每个排名的准确性，理想的 Acc@Rank 是每个排名 100%的准确性：

![图片](img/a09677a2da41c1bcdc8f792cfd1dc70c.png)

因此，IDCG@10 是：

![图片](img/49205f515754ca578734b74f4eb0b232.png)

在我们的例子中，因此，NDCG@10 可以计算如下：

![图片](img/a4d9d9df5a3cb0e496e1bbe83c8ce9de.png)

NDCG@10 得分为 0.955 表示模型的排名接近理想状态。NDCG 得分越接近 1，意味着排名质量越好，因为它表明预测的排名与理想排名高度一致。

* * *

**现在我们了解了 NDCG@10 是什么，让我们看看 Voyage AI 的多语言模型与其他嵌入模型相比的表现如何！**

* * *

## 结果 📊

让我们从比较 voyage-multilingual-2 与 E5 嵌入家族开始，以建立基准。

### 基准评估 – E5

由于 E5 模型是开源的，我预计 Voyage AI 将提供卓越的性能。

此外，voyage-multilingual-2 模型具有 1024 维的向量维度，而 E5 模型的向量维度各不相同：E5 Small 有 384 维，E5 Base 有 768 维，E5 Large 有 1024 维。

我对三个 E5 模型和 Voyage 模型的所有 17 种语言进行了实验，并计算了 NDCG@10，如前所述。

结果图如下所示：

![NDCG@10 分数按语言划分的蜘蛛图。Voyage vs E5。[图片由作者提供]](../Images/e4ea793cfb92c3cb6c0353e387a72acf.png)

NDCG@10 分数按语言划分的蜘蛛图。Voyage vs E5。[图片由作者提供]

从图中我们可以得出，平均来看，E5 Small 的表现最差，其次是 E5 Base，然后是 E5 Large，这是预期的。

此外，Voyage AI 的多语言-2 模型在除斯瓦希里语外的所有语言中都优于所有 E5 模型，在斯瓦希里语中表现明显较差。

Voyage 模型的 Shawili 分数低于 0.8 - 我将其作为蜘蛛图中的最低分数（代表图表的中心）。

为了进一步调查这一点，我创建了一个新的图表，将最低分数设置为 0.5，以可视化 Shawili 中的性能差异。以下是重新调整尺寸的图表中斯瓦希里语分数的放大视图：

![斯瓦希里语 NDCG@10 分数的放大视图。Voyage vs E5。[图片由作者提供]](../Images/b8ad9f57cd0727fc2d4d58a49eb1c1e0.png)

Swahili 的 NDCG@10 分数的放大视图。Voyage vs E5。[图片由作者提供]

如我们所见，Voyage AI 的多语言-2 模型在 Shawili 中优于 E5 Small，但与 E5 Base 和 E5 Large 相比略逊一筹。

有关 E5 的更多信息，请参阅技术报告和 GitHub 仓库：

+   **E5 技术论文**: [`arxiv.org/pdf/2402.05672`](https://arxiv.org/pdf/2402.05672)

+   **E5 Github**: [`github.com/microsoft/unilm/tree/master/e5`](https://github.com/microsoft/unilm/tree/master/e5)

* * *

既然我们已经建立了基准，让我们看看 voyage-multilingual-2 与最先进的闭源模型相比的表现如何！

* * *

### OpenAI vs. Voyage AI

为了进一步说明 Voyage AI 的多语言-2 模型的性能，我将其与 OpenAI 模型生成的嵌入进行了比较。

默认情况下，OpenAI 的*text-embedding-3-large*返回 3072 维度的嵌入，而 voyage-multilingual-2 具有 1024 维度的向量。

再次，我运行了所有 17 种语言的实验，现在使用 OpenAI 的嵌入模型，并计算了 NDCG@10。

结果如下所示：

![NDCG@10 分数的蜘蛛图，按语言划分。Voyage vs OpenAI。[图片由作者提供]](../Images/0222319af0e562d68e4bd0cfb909296d.png)

按语言划分的 NDCG@10 分数的蜘蛛图。Voyage vs OpenAI。[图片由作者提供]

如我们所见，这两个模型在大多数语言上表现出强大的性能，NDCG@10 分数通常在 0.98 左右。

Voyage AI 的模型（红色）在越南语（vi）、中文（zh）和印地语（hi）中略优于 OpenAI 的（蓝色），而 OpenAI 在大多数其他语言中略占优势。

尽管 OpenAI 的向量维度更高（3072 vs. 1024），Voyage AI 的多语言-2 模型仍然展现出具有竞争力的性能，使其在多语言文本嵌入方面非常有效。

有关 OpenAI 嵌入的更多信息，请参阅此链接：

+   [`platform.openai.com/docs/guides/embeddings`](https://platform.openai.com/docs/guides/embeddings)

* * *

### Google vs. Voyage AI

接下来是 Google，它在 2024 年 4 月发布了他们新的多语言嵌入模型*text-multilingual-embedding-002*。

Google 的 text-multilingual-embedding-002 生成一个 768 维度的向量，这比 Voyage AI 的 1024 维要少，这使得这个比较特别有趣。

再次，我运行了所有 17 种语言的实验，现在使用 Google 的嵌入模型，并计算了 NDCG@10。

结果如下所示：

![NDCG@10 分数的蜘蛛图，按语言划分。Voyage vs Google。[图片由作者提供]](../Images/3864de062b64bfe8d6f56ce18ab9d325.png)

按语言划分的 NDCG@10 分数的蜘蛛图。Voyage vs Google。[图片由作者提供]

在这个图表中，我首先想强调的是 Google 嵌入的一致性（黄色），其中所有语言都超过 0.97，包括 Swahili，尽管向量维度较小。

Voyage AI 的嵌入模型在越南语、葡萄牙语和芬兰语方面表现略好，而 Google 的模型在所有其他语言中都略胜一筹。

总体而言，Voyage AI 的 multilingual-2 模型与 Google 的模型竞争激烈，展示了有效的多语言文本嵌入性能。

想了解更多关于 Google 嵌入的信息，请参阅此链接：

+   [`cloud.google.com/vertex-ai/generative-ai/docs/model-reference/text-embeddings`](https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/text-embeddings)

* * *

### Cohere 与 Voyage AI 对比

我进行的最后一次比较是与 Cohere 的 embed-multilingual-v3.0 模型，该模型生成大小为 1024 的向量——与 voyage-multilingual-2 的维度相同。

实验与其他模型类似，现在使用 Cohere 的嵌入模型，对所有 17 种语言进行了测试，并计算了 NDCG@10 分数。

结果如下所示：

![NDCG@10 分数的 Spider 图，按语言划分。Voyage 与 Cohere 对比。[图片由作者提供]](../Images/c0a7bdb77058291da983de396aac7528.png)

按语言划分的 NDCG@10 分数的 Spider 图。Voyage 与 Cohere 对比。[图片由作者提供]

与 Cohere（绿色）相比，Voyage AI 的模型在葡萄牙语方面表现优异，在越南语和俄语方面略占优势。然而，Cohere 在所有其他语言中的表现略好。

这里有一个有趣的细节：Cohere 在 Swahili 上的表现也较差（图表之外）。为了进一步分析这一点，我创建了一个新的图表，将蜘蛛图中的最低分数设置为 0.5 而不是 0.94。

这里是重新调整尺寸的图表中 Shawili 分数的放大视图：

![Swahili 的 NDCG@10 分数的放大视图。Voyage 与 Cohere 对比。[图片由作者提供]](../Images/10b01d21395f78f00ffe6b73a3a26d91.png)

Swahili 的 NDCG@10 分数的放大视图。[图片由作者提供]

如我们所见，Cohere 的嵌入模型在 Swahili 上的表现优于 Voyage AI 的模型（红色），得分为 0.9203 对比 0.7979。

想了解更多关于 Cohere 嵌入的信息，请参阅此链接：

+   [`cohere.com/embeddings`](https://cohere.com/embeddings)

* * *

## 结论 💡

在本文中，我比较了 Voyage AI 的最新多语言嵌入模型 voyage-multilingual-2 与 OpenAI、Cohere、Google 和 E5 家族在 17 种语言中的领先模型。

对于评估，我使用了包含 200 个句子、分布在 50 个不同主题的数据集，这些数据集是我自己创建的。性能是通过使用归一化折现累积增益（NDCG@10）指标来衡量的。

总体而言，Voyage AI 的新嵌入模型在多语言性能方面表现出色，在所有语言中除了 Swahili 外都优于 E5 家族。

评估并未显示出 Voyage AI 的多语言嵌入模型相较于其他领先模型有过度表现。重要的是要注意，这次评估并没有试图复制 Voyage AI 博客文章中报告的结果。相反，使用由短句组成的小数据集进行了新的评估。尽管如此，Voyage AI 的模型仍然是一个强劲的竞争者，因为它专门针对检索和检索增强生成（RAG）解决方案进行了优化，这些解决方案通常涉及较长的上下文文档。

总体而言，Voyage AI 的 voyage-multilingual-2 模型被评估为生成多语言嵌入的强劲竞争者，能够与，在某些情况下超越，主要 AI 提供商的现有模型。

> **注意**：除非另有说明，所有图片均由作者提供。

* * *

**感谢阅读！**

**请随意关注我，以获取未来的更多见解！**

如果您有任何问题，请不要犹豫，随时与我联系！

* * *

![](img/8ff3564217e6d54ca21647e7295bffdc.png)

通过我的文章，我分享关于 LLMs 和 AI 的最新见解，提供实用的技巧和窍门，并基于我的实际经验进行深入分析。此外，我还提供定制的 LLM 性能分析，这是一个我认为在这个时代非常吸引人和重要的主题。

**我的内容面向任何对 AI 和 LLMs 感兴趣的人——无论是专业人士还是爱好者！**

**如果您对此感兴趣，请关注我！**

**与我联系**：

+   🌐 ***LinkedIn:*** 链接

+   **𝕏:** h[ttps://x.com/LarsChrWiik](https://x.com/LarsChrWiik)（我刚刚创建了一个账户，并将开始在这里发布）

+   **Medium**: [`medium.com/@lars.chr.wiik/about`](https://medium.com/@lars.chr.wiik/about)
