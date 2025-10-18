# 我是如何使用聚类来改进分块并构建更好的 RAGs

> 原文：[`towardsdatascience.com/improving-rag-chunking-with-clustering-03c1cf41f1cd`](https://towardsdatascience.com/improving-rag-chunking-with-clustering-03c1cf41f1cd)

当我的句子看起来相隔甚远时，语义分块崩溃了。

当我的句子看起来相隔甚远时，我的第一次语义分块尝试失败了。然而，代理方法在大多数情况下成本高昂且速度过慢。我想要找到一个恰到好处的平衡点。我希望它既合理准确又成本低廉。

RAG 应用高度依赖于分块策略。更好的分块会导致更好的响应。有许多方法可以对文本进行分块。最简单且最受欢迎的是递归字符分块，而稍微复杂但很有帮助的是语义分块。更类似人类的方法是代理分块。

如果你是新手，请查看我之前关于分块的文章。

> [**如何在分块中实现接近人类水平的性能**](https://towardsdatascience.com/agentic-chunking-for-rags-091beccd94b1)
> 
> [**为什么基于位置的分块会导致 RAG 性能不佳**？](https://towardsdatascience.com/semantic-chunking-for-rag-35b7675ffafd)

在这篇文章中，我将分享为什么我使用聚类作为语义和代理分块的有效替代方案。让我们首先了解语义分块是如何工作的。

## 简而言之，语义分块

当两个连续句子的语义意义有显著差异时，语义分块会将文档分割。

例如，当你谈论气候变化时，你可能从气温上升开始，然后你可以谈论鲸鱼数量，然后转向政治。像递归字符分割这样的基于位置的分割方法不会关心你文本中的主题；它会根据固定的标记长度来分割，无论是什么。

但语义分块将它们分得很清楚。只要你在谈论一个话题，分块就会保持不变，只有当你讨论一个新的话题时才会改变。

当你回到一个较旧的话题时，你会遇到挑战。在同一个例子中，你再次谈论了气温上升。即使已经有一个关于这个主题的现有分块，语义分块也会创建一个新的分块。

> [**如何使用查询路由构建有用的 RAG**？](https://towardsdatascience.com/rags-with-query-routing-5552e4e41c54)

## 简而言之，代理分块

我们经常建议使用代理技术——或者更准确地说，是类似代理的方法——来克服这个问题。

在代理方法中，我们逐句处理文本。一个大型语言模型（LLM）会决定这句话是否可以与相似句子组成一组。如果找不到，它会创建一个新的组。

在开始处理句子之前，一个必要的调整是命题化。这意味着将你的句子转换为独立的句子。或者，更简单地说，命题化将“他”、“她”、“他们”和其他人用他们的实际参考来发音。

然而，正如你可能猜到的，我们严重依赖于 LLM 调用来完成这个任务。如果你已经阅读了我的[上一篇文章](https://towardsdatascience.com/agentic-chunking-for-rags-091beccd94b1)，至少有两个 LLM 调用——一个用于决定哪个块最适合句子。另一个是更新块摘要和标题，因为已经添加了新的句子。有时，还有一个额外的调用用于创建一个新的块。

这有两个原因不好。一个是显然的成本。更多的 LLM 调用意味着更多的成本。为了减少成本，你可能尝试使用较小的模型（如 GPT-4o-mini）来完成这些任务。但这是一个你必须根据你的具体需求做出的决定。

另一个不利的因素是延迟。除非你使用本地托管模型，否则网络延迟将花费很长时间来分块一个较大规模的文档。

> [**高级递归和后续检索技术，以实现更好的 RAGs**](https://towardsdatascience.com/advanced-retrieval-techniques-for-better-rags-c53e1b03c183)

## 聚类方法

我想要使用一种既便宜又快捷的技术来克服语义分块的问题。这是一种介于语义和代理分块之间的折中方案。

我尝试在句子的向量版本上使用 K-Means 聚类——抱歉，是命题——并且它成功了！

首先，这里有一个用于实验的合成文本块。

```py
The Earth is warming, and the consequences are becoming increasingly dire. Rising temperatures are disrupting ecosystems, with the oceans being among the hardest hit. The warming seas are threatening whale populations, as their migratory patterns shift and their food sources dwindle. Entire species are at risk as the delicate balance of marine life is thrown off by the relentless heat.

On land, the effects are just as devastating. Communities are being displaced by the increasing frequency of extreme weather events and rising sea levels. These climate refugees are forced to leave their homes behind, seeking shelter in regions ill-prepared to accommodate them.

Despite the mounting evidence, political leaders remain divided on climate action. Some push for immediate change, advocating for aggressive policies to curb emissions, while others downplay the severity of the crisis, prioritizing short-term economic gains over long-term survival.

Yet, the temperature keeps rising, driving home the urgency of the situation. Each fraction of a degree brings us closer to irreversible damage, and the window to act is closing rapidly. The future depends on the choices we make now.
```

正如我们所知，第一步是将这些句子转换为自解释的命题。以下代码行可以完成这个任务。

```py
from langchain import hub
from langchain.pydantic_v1 import BaseModel

def create_propositions(paragraph: str) -> list[str]:
    print(paragraph)
    propositioning_prompt = hub.pull("wfh/proposal-indexing")

    class Sentences(BaseModel):
        sentences: list[str]

    propositioning_llm = llm.with_structured_output(Sentences)

    propositioning_chain = propositioning_prompt | propositioning_llm

    sentences = propositioning_chain.invoke(paragraph)

    return sentences.sentences

props = [prop for para in text.split("nn") for prop in create_propositions(para)]
```

在上述代码中，我们使用 LLM 提示将句子转换为命题。虽然你可以发挥创意编写自己的提示，但 Langchain hub 中有一个非常好的提示。

我们还使用 Pydantic 模型来提取句子作为结构化输出。这是从非结构化源提取句子的最可靠方法。

最后，我们将文本分割成多个段落，并将每个段落传递给我们的 create_propositions 函数。这确保了命题的意义在同一个段落中不会改变，但在它们不是同一个段落时可以不同。

下一步是为我们的句子创建嵌入。嵌入将我们的文本转换为保留其语义意义的向量。你可以使用许多嵌入模型。在这里，我使用的是 OpenAI 嵌入模型。

```py
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings()

prop_embeddings = embeddings.embed_documents(props)
```

由于我们已经有了我们命题的向量嵌入，我们现在可以创建它们的簇。再次强调，有众多聚类技术。任何人首先尝试的可能是 K-means。它既易于理解也易于实现，并且执行速度快。在大多数情况下，K-means 是一个足够好的算法。在这里，出于同样的原因，我更倾向于使用 K-means。

以下代码创建了我们的嵌入的 K-means 簇以及一个字典列表来存储命题、它们的嵌入和簇值。

```py
num_clusters = 3

# Cluster the embeddings and assign a cluster to each proposition
kmeans = KMeans(n_clusters=num_clusters, random_state=0).fit(prop_embeddings)
cluster_assignments = kmeans.labels_

# Create a list of dict to store the embeddings, the text, and the cluster assignment
props_clustered = [
    {"text": prop, "embeddings": emb, "cluster": cluster}
    for prop, emb, cluster in zip(props, prop_embeddings, cluster_assignments)
]

# Display clusters and their propositions

for cluster in range(num_clusters):
    print(f"Cluster {cluster}:")
    for prop in props_clustered:
        if prop["cluster"] == cluster:
            print(f"  - {prop['text']}")
    print() 
```

这是输出结果。

```py
Cluster 0:
  - Communities are being displaced by the increasing frequency of extreme weather events and rising sea levels.
  - These displaced communities are climate refugees.
  - Climate refugees are forced to leave their homes behind.
  - Climate refugees seek shelter in regions ill-prepared to accommodate them.

Cluster 1:
  - The Earth is warming.
  - There is mounting evidence supporting the need for climate action.
  - The future depends on the choices humanity makes now.

Cluster 2:
  - Political leaders remain divided on climate action.
  - Some political leaders push for immediate change.
  - These political leaders advocate for aggressive policies to curb emissions.
  - Other political leaders downplay the severity of the climate crisis.
  - These political leaders prioritize short-term economic gains over long-term survival.

Cluster 3:
  - The oceans are among the hardest hit ecosystems.
  - The warming seas are threatening whale populations.
  - The migratory patterns of whale populations are shifting.
  - The food sources of whale populations are dwindling.
  - Entire species are at risk.
  - On land, the effects are just as devastating.
```

这些块非常相关且准确。最好的部分是创建这些簇并没有花费太多时间。如果这是一个代理技术，即使是对于这篇简短的文章，每次 LLM 调用也会花费相当多的时间。

第一个簇讨论气候变化对社区的影响，第三个簇讨论政治视角，最后一个簇讨论气候变化对海洋和鲸鱼的影响。

对于一种既便宜又快速的块化方法来说，这很令人印象深刻。

让我们从我们创建的簇中创建块。

```py
chunk_maker_promtp = PromptTemplate.from_template(
    """
    Summerize the following text into a concise paragraph.
    It should preserve any key information and statistics.

    Text:{text} 
    """
)

chunk_maker_chain  = chunk_maker_promtp | llm | output_parser

clusters = [
    [prop["text"] for prop in props_clustered if prop["cluster"] == cluster]
    for cluster in range(num_clusters)
]

for i, c in enumerate(clusters):
    print(f"Cluster {i}:")
    print(chunk_maker_chain.invoke(c))
    print()
```

上述代码使用 LLM 将我们创建的簇总结成独立的块。这些块现在已准备好进行向量化以进行检索。它们是更有意义的段落，尽可能多地捕捉关于给定主题的相关信息。

> [**5 种经过验证的查询翻译技术，以提升您的 RAG 性能**](https://towardsdatascience.com/5-proven-query-translation-techniques-to-boost-your-rag-performance-47db12efe971)

## 最后的想法

我想找到一个介于更类似人类的代理块化和其最佳替代方案语义块化之间的技术。语义块化可以将文本分割成有意义的段落，但代理块化可以通过在文本的任何地方选择具有相似意义的句子来更进一步。

然而，这两种方法都较慢且成本较高。代理块化会对每个句子调用 LLM，而语义块化则计算连续句子对之间的距离。

然而，聚类技术除了需要命题之外，仅使用嵌入模型。因此，它提供了显著的成本优势并减少了延迟。

然而，确定簇的数量通常是一项手动任务。我们可以使用[轮廓图](https://www.analyticsvidhya.com/blog/2021/05/k-mean-getting-the-optimal-number-of-clusters/)或肘部方法来确定最佳的簇大小，但自动化这一部分是一个挑战。
