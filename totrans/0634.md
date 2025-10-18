# 使用混合搜索提高 RAG 管道的检索性能

> 原文：[`towardsdatascience.com/how-to-use-hybrid-search-for-better-llm-rag-retrieval-032f66810ebe`](https://towardsdatascience.com/how-to-use-hybrid-search-for-better-llm-rag-retrieval-032f66810ebe)

![具有混合搜索功能的搜索栏](img/262b84698b3c04fcf4f33ce66607bdbd.png)

具有混合搜索功能的搜索栏

随着对[检索增强生成](https://medium.com/p/4e9bd5f6a4f2)（RAG）管道的近期兴趣，开发者们开始讨论构建具有生产就绪性能的 RAG 管道所面临的挑战。就像生活中的许多方面一样，帕累托原则也适用于 RAG 管道，其中实现最初的 80%相对简单，但要达到剩余的 20%以实现生产就绪则具有挑战性。

> 一个常见的主题是使用混合搜索来改进 RAG 管道的检索组件。

已经在构建 RAG 管道方面积累经验的开发者们[开始分享他们的见解](https://medium.com/towards-data-science/the-untold-side-of-rag-addressing-its-challenges-in-domain-specific-searches-808956e3ecc8)。一个常见的主题是使用混合搜索来改进 RAG 管道的检索组件。

本文向您介绍了混合搜索的概念，以及它是如何通过检索更多相关结果来帮助您提高 RAG 管道性能的，以及何时使用它。

+   什么是混合搜索

+   混合搜索是如何工作的？

+   如何使用混合搜索提高您的 RAG 管道性能？

+   何时使用混合搜索？

+   摘要

## 什么是混合搜索

混合搜索是一种将两种或更多搜索算法结合起来的搜索技术，以提高搜索结果的相关性。尽管没有定义哪些算法被结合，但混合搜索最常见的是指传统基于关键词的搜索与现代向量搜索的结合。

传统上，基于关键词的搜索是搜索引擎的明显选择。但随着机器学习（ML）算法的出现，向量嵌入使一种新的搜索技术成为可能——称为向量或语义搜索——它允许我们在语义上跨数据搜索。然而，这两种搜索技术都有需要考虑的基本权衡：

+   **基于关键词的搜索：**虽然其精确的关键词匹配能力对特定术语，如产品名称或行业术语有益，但它对拼写错误和同义词敏感，这导致它错过重要的上下文。

+   **向量或语义搜索：**虽然其语义搜索能力允许基于数据的语义意义进行多语言和多模态搜索，并使其对拼写错误具有鲁棒性，但它可能会错过关键关键词。此外，它依赖于生成的向量嵌入的质量，并对领域外术语敏感。

将基于关键词和向量搜索结合到混合搜索中，可以让你利用这两种搜索技术的优势，提高搜索结果的相关性，尤其是在文本搜索用例中。

例如，考虑搜索查询“如何使用`.concat()`合并两个 Pandas DataFrames？”。关键词搜索将有助于找到与`.concat()`方法相关的结果。然而，由于“合并”一词有“组合”、“连接”和“连接”等同义词，如果我们可以利用语义搜索的上下文感知能力（更多详情请见何时使用混合搜索），那将是有帮助的。

如果你对这个感兴趣，可以在这个实时[demo](https://awesome-moviate.weaviate.io/)（其实现细节在[这篇文章](https://towardsdatascience.com/recreating-andrej-karpathys-weekend-project-a-movie-search-engine-9b270d7a92e4)中）中尝试不同的基于关键词、语义和混合搜索查询来搜索电影。

## 混合搜索是如何工作的？

混合搜索通过融合其搜索结果并重新排序，结合了基于关键词和向量搜索技术。

### 基于关键词的搜索

在混合搜索的上下文中，基于关键词的搜索通常使用一种称为稀疏嵌入的表示，因此它也被称为稀疏向量搜索。稀疏嵌入是主要由零值组成，只有少数非零值的向量，如下所示。

```py
[0, 0, 0, 0, 0, 1, 0, 0, 0, 24, 3, 0, 0, 0, 0, ...]
```

稀疏嵌入可以使用不同的算法生成。最常用的稀疏嵌入算法是[BM25](https://en.wikipedia.org/wiki/Okapi_BM25)（最佳匹配 25），它建立在 TF-IDF（词频-逆文档频率）方法之上并对其进行改进。简单来说，BM25 强调基于文档中词的频率相对于所有文档频率的重要性。

### 向量搜索

向量搜索是一种随着机器学习（ML）的进步而出现的现代搜索技术。现代 ML 算法，如[Transformers](https://huggingface.co/docs/transformers/index)，可以生成各种模态（文本、图像等）数据对象的数值表示，称为向量嵌入。

这些向量嵌入通常信息密集，主要由非零值（密集向量）组成，如下所示。这就是为什么向量搜索也被称为密集向量搜索。

```py
[0.634, 0.234, 0.867, 0.042, 0.249, 0.093, 0.029, 0.123, 0.234, ...]
```

搜索查询被嵌入到与数据对象相同的向量空间中。然后，使用指定的相似性度量（如余弦距离）根据其向量嵌入计算最接近的数据对象。返回的搜索结果列表按其与搜索查询的相似度排序。

### 基于关键词和向量搜索结果的融合

基于关键词的搜索和向量搜索各自返回一组结果，通常是一组按计算相关性排序的搜索结果列表。这些不同的搜索结果集必须被合并。

有许多不同的策略可以将两个列表的排序结果合并成一个单一的排序，如 Benham 和 Culpepper 在论文中概述的那样[1]。

一般而言，搜索结果通常首先**评分**。这些分数可以根据指定的指标计算，例如余弦距离，或者简单地根据搜索结果列表中的排名。

然后，计算出的分数将与参数`alpha`加权，该参数决定了每个算法的权重并影响结果的重新排序。

```py
hybrid_score = (1 - alpha) * sparse_score + alpha * dense_score
```

通常，`alpha`的值介于 0 和 1 之间，

+   `alpha = 1`：纯向量搜索

+   `alpha = 0`：纯关键词搜索

下面，您可以看到关键词和向量搜索融合的最小示例，基于排名和`alpha = 0.5`的评分。

![混合搜索中如何融合关键词和向量搜索结果的最小示例，基于排名和 alpha 值为 0.5 的评分（图片由作者提供，灵感来自混合搜索解释）](img/fc9a3b60fb0520bf19a3943b92c7ccd4.png)

关键词和向量搜索结果如何融合在混合搜索中，基于排名和 alpha 值为 0.5 的评分（图片由作者提供，灵感来自[混合搜索解释](https://weaviate.io/blog/hybrid-search-explained)）

## 如何混合搜索提升您的 RAG 管道性能？

[RAG 管道](https://medium.com/p/4e9bd5f6a4f2)有许多可调整的旋钮来提高其性能。其中一个旋钮是提高被检索的上下文的相关性，然后将其输入到 LLM 中，因为如果检索的上下文与回答给定问题不相关，LLM 也无法生成相关的答案。

根据您的上下文类型和查询，您必须确定哪种三种搜索技术对您的 RAG 应用最有益。因此，**控制基于关键词和语义搜索之间权重的参数`alpha`可以被视为一个需要调整的超参数。**

在一个常见的[使用 LangChain 的 RAG 管道](https://medium.com/p/4e9bd5f6a4f2)中，您会通过设置使用的`vectorstore`组件作为检索器，使用`.as_retriever()`方法来定义检索器组件，如下所示：

```py
# Define and populate vector store
# See details here https://towardsdatascience.com/retrieval-augmented-generation-rag-from-theory-to-langchain-implementation-4e9bd5f6a4f2
vectorstore = ...

# Set vectorstore as retriever
retriever = vectorstore.as_retriever()
```

然而，这种方法仅支持语义搜索。如果您想在 LangChain 中启用混合搜索，您需要定义一个具有混合搜索能力的特定`retriever`组件，例如 `[WeaviateHybridSearchRetriever](https://python.langchain.com/docs/integrations/retrievers)`：

```py
from langchain.retrievers.weaviate_hybrid_search import WeaviateHybridSearchRetriever

retriever = WeaviateHybridSearchRetriever(
    alpha = 0.5,               # defaults to 0.5, which is equal weighting between keyword and semantic search
    client = client,           # keyword arguments to pass to the Weaviate client
    index_name = "LangChain",  # The name of the index to use
    text_key = "text",         # The name of the text key to use
    attributes = [],           # The attributes to return in the results
)
```

其余的 vanilla [RAG 管道](https://medium.com/p/4e9bd5f6a4f2)将保持不变。

这个小的代码更改允许您尝试不同的关键词和向量搜索之间的权重。请注意，将`alpha = 1`设置为完全语义搜索，相当于直接从`vectorstore`组件定义检索器（`retriever = vectorstore.as_retriever()`）。

## 何时使用混合搜索（混合搜索用例）

混合搜索非常适合那些你想启用语义搜索功能以实现更类似人类的搜索体验，但同时也需要为特定术语（如产品名称或序列号）进行精确短语匹配的用例。

一个很好的例子是 Stack Overflow 平台，它最近通过使用混合搜索扩展了其搜索功能，实现了语义搜索。

> [**像人类一样提问：在 Stack Overflow 上实现语义搜索**](https://stackoverflow.blog/2023/07/31/ask-like-a-human-implementing-semantic-search-on-stack-overflow/)

最初，Stack Overflow 使用 TF-IDF 将关键词与文档匹配[2]。然而，描述你试图解决的编码问题可能很困难。它可能导致基于你用来描述问题的词语的不同结果（例如，合并两个 Pandas 数据帧可以通过不同的方法完成，如合并、连接和连接）。因此，一个更上下文感知的搜索方法，如语义搜索，对这些情况更有益。

然而，另一方面，Stack Overflow 的一个常见用例是复制粘贴错误信息。在这种情况下，精确的关键词匹配是首选的搜索方法。此外，你还将需要精确的关键词匹配功能来匹配方法和参数名称（例如，Pandas 中的`.read_csv()`）。

如你所猜，许多类似的现实世界用例从上下文感知语义搜索中受益，但仍然依赖于精确的关键词匹配。这些用例可以从实现混合搜索检索组件中强烈受益。

## 摘要

这篇文章介绍了混合搜索作为基于关键词和向量搜索的组合的背景。混合搜索合并了单独搜索算法的搜索结果，并相应地重新排序搜索结果。

在混合搜索中，参数`alpha`控制基于关键词和语义搜索之间的权重。这个参数`alpha`可以被视为在 RAG 管道中调整以改进搜索结果准确性的超参数。

使用 Stack Overflow [2]案例研究，我们展示了混合搜索如何有助于提高搜索体验的用例，其中语义搜索可以改善搜索体验。然而，当特定术语频繁出现时，精确的关键词匹配仍然很重要。

* * *

## 喜欢这个故事？

*[免费订阅](https://medium.com/subscribe/@iamleonie)以获取我发布新故事的提醒。*

> [**每当 Leonie Monigatti 发布时，都会收到电子邮件。**](https://medium.com/@iamleonie/subscribe)

*在[LinkedIn](https://www.linkedin.com/in/804250ab/)*，*[Twitter](https://twitter.com/helloiamleonie)，和[Kaggle](https://www.kaggle.com/iamleonie)!*上找到我！

## 免责声明

在撰写本文时，我是开源向量数据库 Weaviate 的开发者倡导者。

## 参考文献

### 文献

[1] 本哈姆，R.，& 卡尔佩珀，J. S. (2017). [等级融合中的风险-收益权衡](https://rodgerbenham.github.io/bc17-adcs.pdf)。载于《第 22 届澳大利亚和新西兰文档计算研讨会论文集》（第 1-8 页）。

[2] 哈尼，D. & 吉布森，D. 在 Stack Overflow 博客中。[像人类一样提问：在 Stack Overflow 上实现语义搜索](https://stackoverflow.blog/2023/07/31/ask-like-a-human-implementing-semantic-search-on-stack-overflow/)（访问日期：2023 年 11 月 24 日）。

### 图片

如果没有其他说明，所有图片均由作者创作。
