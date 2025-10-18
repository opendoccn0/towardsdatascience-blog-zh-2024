# 与嵌入工作：封闭源与开源

> 原文：[`towardsdatascience.com/working-with-embeddings-closed-versus-open-source-39491f0b95c2`](https://towardsdatascience.com/working-with-embeddings-closed-versus-open-source-39491f0b95c2)

### 与检索一起工作

![在执行语义搜索之前进行聚类的演示 | 图片由作者提供](img/3abe57f4c11b3eb7f7ee7322b11801f4.png)

在执行语义搜索之前进行聚类的演示 | 图片由作者提供

_ 如果你不是会员但想阅读这篇文章，请点击[这里](https://medium.com/@ilsilfverskiold/39491f0b95c2?source=friends_link&sk=d94cfe5675e1c8810edb5ecfaa86ebc0)阅读。_

嵌入是自然语言处理的基础。你可以用嵌入做很多事情，但其中一种更受欢迎的使用是用于检索应用的语义搜索。

尽管整个技术社区都在热议如何理解知识图谱检索管道的工作原理，但使用标准向量检索并不过时。

你会发现多篇文章展示了如何从语义搜索中过滤掉无关的结果，我们也将在这里使用聚类和重新排序等技术来关注这一点。

然而，这篇文章的**主要焦点**是**比较各种大小的开源和封闭源嵌入模型**。

![我们将关注的模型——还有更多可供选择 | 图片由作者提供](img/8cc21e5521680bcbd23d7a244ed8b735.png)

我们将关注的模型——还有更多可供选择 | 图片由作者提供

我们将比较 MTEB [排行榜](https://huggingface.co/spaces/mteb/leaderboard)上排名靠前的 9 种不同的嵌入模型。这将让你了解大型模型与小型模型的表现以及随着你扩展的成本。

> 如果你曾经使用过 OpenAI 的模型来生成嵌入，你可能好奇它们是否足够有竞争力。

就像快速回顾嵌入一样，如果它们对你来说是新的：当我们为每个文本创建嵌入——一个向量数组——时，这转化为计算机可以理解的东西。

![文本到嵌入 | 图片由作者提供](img/ccd2be56fe19627017ed2ec967729704.png)

文本到嵌入 | 图片由作者提供

特别对于语义搜索，我们比较不同文本的嵌入，以查看它们之间有多少语义相似度。这使我们能够使用一种模糊搜索，即通过查询搜索关系——而不是精确的关键词匹配。

![查询嵌入与其他嵌入的语义相似度 | 图片由作者提供](img/23cf35d990a609c75ac4449994d98a01.png)

查询嵌入与其他嵌入的语义相似度 | 图片由作者提供

我将在引言部分介绍嵌入及其工作原理，特别是关注我们如何计算语义相似度。

我在写作时总是使用自定义案例，这次也不例外。这个想法来自一位咨询公司老板，他问我是否可以创建一个可以将职位描述与 LinkedIn 个人资料匹配的应用程序。

如果我们真的这样做，我们会使用数百万个用户个人资料，但在这个片段中，我创建了 6,900 个合成的 LinkedIn 个人资料。

你可以在[这里](https://huggingface.co/datasets/ilsilfverskiold/linkedin_profiles_synthetic)找到数据集。

这通常是一个简单的用例，因为我们不是在大文件中将文档分块；个人资料将适合每个块。领域并不困难，因为我们很容易理解模型是否找到了正确的关系。

但这会给你一个思考如何解决类似问题的思路。

如果你想要直接使用 LinkedIn 数据集进行不同模型的实验，可以跳过介绍部分。

## 简介

对于这篇文章，由于我们拥有的个人资料很少，我们可以使用聚类作为对整个数据集的一种无监督分类方法。

下面是聚类的示意图。

![LinkedIn 个人资料的 4 个聚类的简化插图 | 作者提供](img/2e55df8c7ae2161cfb6cdeda7105a492.png)

LinkedIn 个人资料的 4 个聚类的简化插图 | 作者提供

聚类还将让我们了解不同的模型如何感知连接关系。

根据模型的不同，我们可以在聚类内执行语义搜索之前隔离出正确的组。

![将查询匹配到正确聚类的简化图像 | 作者提供](img/1f45b62ca057c30d7b63f0cb151aee86.png)

将查询匹配到正确聚类的简化图像 | 作者提供

这应该允许我们过滤掉不相关的结果，例如模型将产品经理与产品营销经理混淆。

你可以在最后一步添加基于 LLM 的重排序，以确保最上面的结果最终位于顶部。

为了使事情变得非常简单且价格合理，我已经为我们将要评估的每个模型添加了[嵌入](https://huggingface.co/datasets/ilsilfverskiold/linkedin_recruitment_questions_embedded)，我还为我们的查询创建了嵌入，即我们的匿名职位描述。

如果你想直接进行实验，可以滚动到**用例**部分，尽管不要跳过经济学部分。

### 嵌入

我提到嵌入是文本的数值表示，它捕捉了文本的意义，使计算机能够处理和理解自然语言。

![文本到嵌入的图像 | 作者提供](img/ccd2be56fe19627017ed2ec967729704.png)

文本到嵌入 | 作者提供

随着更现代的转换器模型，这些模型可以理解整个上下文，从而理解单词和句子的多种含义——这在几年前是不真实的。

我们实际上可以通过将嵌入表示为几何空间中的点来在图上可视化嵌入。因此，嵌入之间的语义关系转化为几何接近性。

![图上的嵌入作为几何空间中的点 | 图像由作者提供](img/087f8fe1f01fe8baa6660537beb5b24d.png)

图上的嵌入作为几何空间中的点 | 图像由作者提供

不同的模型是为不同的任务构建的，但大多数较大的模型足够通用，可以执行各种任务，例如**检索**、**聚类**和**分类**。

**语义搜索**，在检索中使用这种图上的接近性来确定查询与其它嵌入的匹配位置，即它计算图上嵌入的距离。

为了计算语义搜索中嵌入之间的这种相似性，使用了多种方法，但余弦相似度是最受欢迎的。

![语义相似性以找到最佳匹配 | 图像由作者提供](img/00738f4890aa794ea9b496811b645037.png)

语义相似性以找到最佳匹配 | 图像由作者提供

我们使用的模型将直接影响您从执行语义搜索中获得的结果，这是由于它的训练方式所决定的。

模型训练所使用的数据集、目标和架构会影响其理解和链接各种文本的能力。

另一方面，**聚类**将数据组织成组（或簇），其中项目彼此之间比与其他组中的项目更相似。它在识别和匹配嵌入之间的相似性方面做得更好，使我们能够有效地隔离组。

![将嵌入聚类以分组相似配置文件并可视化查询 | 图像由作者提供](img/c91ee9e95bd353f4108692d85cfe8d8f.png)

将嵌入进行聚类以分组相似配置文件并可视化查询 | 图像由作者提供

此过程允许我们在执行语义搜索之前首先过滤掉任何不相关的匹配，从而起到降噪策略的作用。

这至少是这个想法。

并非所有模型都能以我们所需的方式使用聚类；一些模型在这方面做得更好，而一些则更差，这取决于它们的构建方式。

### 嵌入模型

那么，您如何知道选择哪个模型呢？[MTEB](https://huggingface.co/spaces/mteb/leaderboard)排行榜根据它们在各种任务上的性能对嵌入模型进行排名。

我已经挑选出一些我们将要测试的模型，包括来自 OpenAI 的更受欢迎的模型，以及与微调后的 Mistral-7B 和较小的较新模型，如来自 Mixedbread AI 的[Mxbai](https://huggingface.co/mixedbread-ai/mxbai-embed-large-v1)进行比较。

它们大多在过去的两年左右时间里发布的。

![我们将在本文中使用的模型选择 - 这个列表不是最终的 | 图片由作者提供](img/888d3c98dc5674de692c50120affae09.png)

我们将在本文中使用的模型选择 – 这个列表不是最终的 | 图片由作者提供

如果您对开源模型是新手，您可能会惊讶地看到许多开源模型排名相当高。如果您不是尝试这些模型的新手，仍然很有趣地看到哪个模型在这个任务中表现最好。

查看下表，以了解每个模型的尺寸、最大标记数以及检索和聚类的排名。

![我们将使用的各种模型的 MTEB 排行榜指标 | 图片由作者提供](img/f0c512357a8c494755b779076bd00b05.png)

MTEB 排行榜指标，我们将使用的各种模型 | 图片由作者提供

许多人使用了 OpenAI 的[Ada-002](https://openai.com/index/new-and-improved-embedding-model/)，这是我们列表中所有其他模型之下的一个。尽管如此，OpenAI 已经发布了两种大小（小和大）的 text-embed-3，它们的性能更好，而且价格也更便宜。

因此，您可能会问自己，为什么有人会使用商业模型，而不是使用排行榜上排名较高的开源模型？

### 开源模型的经济效益

使用开源模型听起来确实不错，并且是首选的隐私选择。许多模型在排行榜上名列前茅，但您确实需要考虑托管模型与使用 API 的经济效益。

我比较了在 GPU 上托管较小（约 350M）和较大（7B）的开源模型与按标记付费的几个流行商业模型的成本。

![每 10k、100k、1m 和 2.5m 文本的计算成本 - 不包括存储 | 图片由作者提供](img/ff1f1ab31923ff4cd30ddfd75dd14543.png)

每 10k、100k、1m 和 2.5m 文本的计算成本 - 不包括存储 | 图片由作者提供

*这里的假设是每个文本是 400 个标记，因此一个 334M 的模型将能够在单个 L4 GPU 上每秒处理 75-90 个文本，而一个 7B 的模型将使用单个 A100 处理大约 30-40 个文本，但可能更多。*

正如您所观察到的，使用 text-embed-3-large 或 ada-002 这样的模型，一旦您开始嵌入数百万个文本，成本就会真正增加。这还不包括存储成本。

如果您是企业客户，并且正在考虑 Nvidia 的嵌入模型，例如 nv-embed-v1，他们提供相当好的[API](https://build.nvidia.com/nvidia/nv-embed-v1)，您可以利用它。我已经用它测试了一些这些模型。

尽管如此，使用一个小于 500 个参数的小型模型无疑是最佳选择。如果您可以选择较小的开源模型，您应该这样做，因为您可以将计算成本削减高达 90%。

我还计算了较小和较大模型在单个 GPU 上的处理时间，如果您打算在单个 GPU 上托管它们。

![使用单个 GPU 的估计处理时间 | 图片由作者提供](img/f0d9edf057b1b8d9a524e4d406ac2b91.png)

使用单个 GPU 的估计处理时间 | 图片由作者提供

调用一个 API 也会花费时间，并且它们有推理限制，所以无论你做出什么选择，你都必须考虑完全嵌入整个数据集所需的时间。

对于开源模型，你总是可以使用更多的 GPU 来处理，但这给你提供了一个想法，即使用更小的东西可能更节能。

尽管如此，测试几个模型以查看哪个模型适合你的任务总是好的，这也是我们稍后将要做的。

### 量化

正如你上面看到的，使用较大的模型，如那些大约 7B 的模型，仍然相当昂贵且能耗高。我们只计算了 250 万个嵌入的成本，但一旦你开始进一步扩展，查看[量化](https://huggingface.co/blog/embedding-quantization)可能是有益的。

量化通过使用更少的位来表示其数据来压缩模型，这减小了模型的大小。想法是，使用 4 位和 8 位量化等技术可以帮助在通常无法处理如此大模型的硬件上运行更大的模型。

有一些人试图测量量化模型上各种指标的性能下降；我认为我看到的最后一个论点认为性能整体下降了 12%。

我将来会写一些关于这个话题的内容，我喜欢研究这些事物的经济和性能削减。

## 用例

我不知道你，但我喜欢测试不同的模型，而不仅仅是查看指标。这让我有一种感觉，即较小和较大的模型可以解释文本之间的关系。

你可以在[这里](https://huggingface.co/datasets/ilsilfverskiold/linkedin_profiles_synthetic)找到包含合成 LinkedIn 配置文件的数据集，以及我们应该匹配的职位描述数据集。

我们将在其中工作的 Colab 笔记本，你可以在这里找到[这里](https://colab.research.google.com/gist/ilsilfverskiold/4214061d3ffd64479067e6e0dded3ffc/visualize_different_embedding_models.ipynb)。

### 导入数据

你需要打开[notebook](https://colab.research.google.com/gist/ilsilfverskiold/4214061d3ffd64479067e6e0dded3ffc/visualize_different_embedding_models.ipynb)来跟随，但一旦你这样做，你应该会看到我们正在从 Hugging Face 导入两个数据集。

```py
# Synthetic LinkedIn profiles with the embeddings
dataset = load_dataset("ilsilfverskiold/linkedin_profiles_synthetic")
profiles = dataset['train']

# Anonymous job descriptions with embeddings
dataset = load_dataset("ilsilfverskiold/linkedin_recruitment_questions_embedded")
applications = dataset['train']
```

这两个数据集将使我们能够比较为生成的 6,900 个 LinkedIn 配置文件的不同嵌入模型。

合成数据是，嗯，合成的，所以请带着一颗宽容的心去接受它。它是用 Llama 3.1 创建的，它确实在描述使用诸如“以结果为导向”、“经验丰富”和“专注”等词语的配置文件时存在一些很好的对齐。

嵌入已经添加，如果你查看“配置文件”，你会看到这一点。

```py
# profiles dataset
Dataset({
    features: [...,'embeddings_nv-embed-v1', 'embeddings_nv-embedqa-e5-v5', 'embeddings_bge-m3', 'embeddings_arctic-embed-l', 'embeddings_mistral-7b-v2', 'embeddings_gte-large-en-v1.5', 'embeddings_text-embedding-ada-002', 'embeddings_text-embedding-3-small', 'embeddings_voyage-3', 'embeddings_mxbai-embed-large-v1 '],
    num_rows: 6904
})
```

_Ps. embeddings*gte-large-en-v1.5 无法使用。我尝试托管它，但未能设置所有嵌入，所以请勿使用它。*

从这里，你需要决定你感兴趣的与个人资料匹配的工作描述。

查看下面的代码；我选择了第二个申请，但你也可以设置另一个数字。

```py
application = applications[1] # deciding on the second application - a product marketing manager position 
application_text = application['natural_language']
print("application we're looking for: ",application_text)
```

如果直接在 Hugging Face 上检查 [数据集](https://huggingface.co/datasets/ilsilfverskiold/linkedin_recruitment_questions_embedded) 更方便的话，请直接查看。

![HuggingFace 数据集查看器用于工作申请数据集 | 作者的图像](img/dac403bbda5552ca37cd9b3bca761ac1.png)

HuggingFace 数据集查看器用于工作申请数据集 | 作者的图像

从这里，你可以决定你想要使用的嵌入模型。我已经测试了其中大部分，所以这次我将使用 `embeddings_mxbai-embed-large-v1`。

如果你向上滚动到之前我使用的表格，这将是一个排名相当高的 334M 开源模型，在检索和聚类方面都表现不错。

如果你想要尝试不同的模型，你只需设置另一个。查看上面提到的 [数据集](https://huggingface.co/datasets/ilsilfverskiold/linkedin_profiles_synthetic) 以查看你可以访问哪些。

```py
# Get the query embeddings for an embedding model - in here we're picking mxbai-embed-large-v1
query_embedding_vector = np.array(application['embeddings_mxbai-embed-large-v1'])

embeddings_list = [np.array(emb) for emb in profiles['embeddings_mxbai-embed-large-v1 ']] # note the extra space
texts = profiles['text']
```

### 语义搜索

在尝试聚类之前，我们可以尝试执行语义搜索；这让我们在添加其他任何内容之前看到它如何工作。

为了计算个人资料和我们的查询（工作申请）之间的语义相似度，我们运行下面的代码。

```py
# Let's first try to calculate the cosine similarity (without clustering)
def cosine_similarity(a, b):
    a = np.array(a)
    b = np.array(b)
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

similarities = []
for idx, emb in enumerate(embeddings_list):
    sim = cosine_similarity(query_embedding_vector, emb)
    similarities.append(sim)
```

然后，我们可以通过按相似度分数排序，将最高的放在顶部，限制显示前 30 个结果来显示相似度分数。

```py
results = list(zip(range(1, len(texts) + 1), similarities, texts))
sorted_results = sorted(results, key=lambda x: x[1], reverse=True)

# Let's display the results as well
print("nSimilarity Results (sorted from highest to lowest):")
for idx, sim, text in sorted_results[:30]:  # adjust if you want to show more
    percentage = (sim + 1) / 2 * 100
    text_preview = ' '.join(text.split()[:10])
    print(f"Text {idx} similarity: {percentage:.2f}% - Preview: {text_preview}...")
```

结果看起来可能像下面这样，但取决于你选择的应用程序。

```py
Similarity Results (sorted from highest to lowest):
Text 3615 similarity: 89.59% - Preview: Product Marketing Manager | Building Go-to-Market Strategies for Growth Results-driven...
Text 6299 similarity: 89.56% - Preview: Product Marketing Manager | Driving Growth &amp; Customer Engagement Results-driven...
Text 3232 similarity: 89.09% - Preview: Product Marketing Manager | Driving Product Growth through Data-Driven Strategies...
Text 5959 similarity: 88.90% - Preview: Product Marketing Manager | Data-Driven Growth Expert Results-driven Product Marketing...
Text 5635 similarity: 88.84% - Preview: Product Marketing Manager | Driving Growth through Data-Driven Marketing Strategies...
Text 5835 similarity: 88.74% - Preview: Product Marketing Manager | Cloud-Based SaaS Results-driven Product Marketing Manager...
Text 139 similarity: 88.66% - Preview: Product Marketing Manager | Scaling Growth through Data-Driven Strategies Experienced...
Text 6688 similarity: 88.48% - Preview: Product Marketing Manager | Driving Business Growth through Data-Driven Insights...
Text 6405 similarity: 88.27% - Preview: Product Marketing Manager | Scaling SaaS Products for Global Markets...
Text 3439 similarity: 88.11% - Preview: Product Manager | Focused on delivering innovative products that drive...
Text 5958 similarity: 88.00% - Preview: Product Manager Office | Growth Driven by Customer Centricity Highly...
Text 5183 similarity: 87.86% - Preview: Product Marketing Manager | B2B SaaS Experienced Product Marketing Manager...
Text 1329 similarity: 87.81% - Preview: Product Marketing Manager | Scaling Growth for Emerging Tech Startups...
Text 130 similarity: 87.81% - Preview: Product Marketing Manager | Growth Strategies &amp; Launches Results-driven Product...
Text 3423 similarity: 87.78% - Preview: Product Marketing Manager | Scaling B2B SaaS Solutions Experienced Product...
Text 4234 similarity: 87.72% - Preview: Product Manager | Leading Cross-Functional Teams to Drive Business Growth...
```

使用 mxbai 嵌入模型，以及许多其他模型，我们可以清楚地看到结果将返回产品市场营销经理和产品经理，这是我们不想看到的。

*查看 88.11% – 预览：产品经理和 88.00% – 预览：产品经理办公室以上。*

让我们引入聚类来看看它是否有所帮助。

### 聚类

首先，我们从个人资料嵌入设置簇；这里，我们需要决定簇的数量。

我选择了 10。

```py
embeddings_array = np.array(embeddings_list)

num_clusters = 10 # you can pick another number here

kmeans = KMeans(n_clusters=num_clusters, random_state=42)
kmeans.fit(embeddings_array)
cluster_labels = kmeans.labels_

pca = PCA(n_components=2)
reduced_embeddings = pca.fit_transform(embeddings_array)
```

然后，我们需要了解查询或工作申请将适合哪个簇。

```py
# Let's now see how query fits into the clustering
query_embedding_array = np.array(query_embedding_vector).reshape(1, -1)
reduced_query_embedding = pca.transform(query_embedding_array)

# Let's also predict which cluster the query would belong to
query_cluster_label = kmeans.predict(query_embedding_array)[0]
print(f"The query belongs to cluster {query_cluster_label}")
```

在此之后，我们可以在二维图表上可视化簇 - 记住簇已经被展平，它们可能相互重叠。

![聚类 LinkedIn 个人资料 - 来自 Colab 笔记本的图像](img/bb59f4647b1f5bb636418a8747224434.png)

聚类 LinkedIn 个人资料 - 来自 Colab 笔记本的图像

你可以悬停在不同的嵌入上以查看个人资料。

![查看第 5 个簇的嵌入 - 来自 Colab 笔记本的图像](img/733b04bb6fa93a6323bbcec5ceaa6793.png)

查看第 5 个簇的嵌入 - 来自 Colab 笔记本

我们还可以在图表上隔离查询，我们的 X，以查看模型认为它所属的簇。

![使用查询 X 隔离第 5 个簇 - 来自 Colab 笔记本的图像](img/6f7e28e6877c9e1c17c57a456b660f5c.png)

使用查询 , X 将第 5 个集群隔离出来 – Colab 笔记本中的图片

我们可以清楚地看到，模型正确地将营销人员归类到一个集群中，包括 SEO 专家和增长黑客在同一集群中，而没有包括办公室产品经理或产品经理。

这太棒了。

从这里，我们现在可以将聚类和语义搜索结合起来，以获得更好的结果。

记得查看不同的模型，并尝试看看哪个表现更好；你会发现更大的模型在能够将相似配置文件分组方面自然更出色，但一些较小的模型也做得相当不错。

### 聚类与语义搜索

现在我们看到它能够将查询分组到正确的集群中，我们可以结合我们的方法。

```py
# Let's now do semantic search but only in the correct cluster
cluster_indices = np.where(cluster_labels == query_cluster_label)[0]

cluster_embeddings = embeddings_array[cluster_indices]
cluster_texts = [texts[i] for i in cluster_indices]

similarities_in_cluster = []
for idx, emb in zip(cluster_indices, cluster_embeddings):
    sim = cosine_similarity(query_embedding_vector, emb)
    similarities_in_cluster.append((idx, sim))

similarities_in_cluster.sort(key=lambda x: x[1], reverse=True)

top_n = 40  # adjust this number if you want to display more matches
top_matches = similarities_in_cluster[:top_n]

print(f"nTop {top_n} similar texts in the same cluster as the query:")
for idx, sim in top_matches:
    percentage = (sim + 1) / 2 * 100
    text_preview = ' '.join(texts[idx].split()[:10])
    print(f"Text {idx+1} similarity: {percentage:.2f}% - Preview: {text_preview}...")
```

正如我们通过运行上面的代码可以看到的，现在的结果不再返回包含产品经理的结果，而是返回了更适合的营销经理。

```py
Top 40 similar texts in the same cluster as the query:
Text 3615 similarity: 89.59% - Preview: Product Marketing Manager | Building Go-to-Market Strategies for Growth Results-driven...
Text 3232 similarity: 89.09% - Preview: Product Marketing Manager | Driving Product Growth through Data-Driven Strategies...
Text 5959 similarity: 88.90% - Preview: Product Marketing Manager | Data-Driven Growth Expert Results-driven Product Marketing...
Text 5635 similarity: 88.84% - Preview: Product Marketing Manager | Driving Growth through Data-Driven Marketing Strategies...
Text 5835 similarity: 88.74% - Preview: Product Marketing Manager | Cloud-Based SaaS Results-driven Product Marketing Manager...
Text 139 similarity: 88.66% - Preview: Product Marketing Manager | Scaling Growth through Data-Driven Strategies Experienced...
Text 6688 similarity: 88.48% - Preview: Product Marketing Manager | Driving Business Growth through Data-Driven Insights...
Text 6405 similarity: 88.27% - Preview: Product Marketing Manager | Scaling SaaS Products for Global Markets...
Text 5183 similarity: 87.86% - Preview: Product Marketing Manager | B2B SaaS Experienced Product Marketing Manager...
Text 1329 similarity: 87.81% - Preview: Product Marketing Manager | Scaling Growth for Emerging Tech Startups...
Text 130 similarity: 87.81% - Preview: Product Marketing Manager | Growth Strategies &amp; Launches Results-driven Product...
Text 3423 similarity: 87.78% - Preview: Product Marketing Manager | Scaling B2B SaaS Solutions Experienced Product...
Text 5945 similarity: 87.63% - Preview: Marketing Manager | Driving Growth through Data-Driven Strategies Results-driven marketing...
Text 2664 similarity: 87.59% - Preview: Product Marketing Manager | Driving Growth &amp; Innovation Results-driven Product...
Text 3368 similarity: 87.54% - Preview: Product Marketing Manager | Scaling Growth through Data-Driven Strategies Highly...
Text 5794 similarity: 87.48% - Preview: Product Marketing Manager | Driving Growth through Data-Driven Insights Results-driven...
Text 5685 similarity: 86.71% - Preview: Performance Marketing Manager | Driving Business Growth through Data-Driven Strategies...
Text 5818 similarity: 86.37% - Preview: Digital Marketing Manager | Driving Business Growth through Data-Driven Strategies...
```

对于实际案例，你最好在执行语义搜索之前过滤并对此数据集进行分类。

这里的想法是让你比较不同的模型，特别是较小的模型与较大的模型，看看你愿意为了更快、更便宜的推理牺牲多少质量。

不要仅仅因为模型更大就选择它，除非你真的需要它。

如果你想要继续评估模型，可以使用[RAGAs](https://docs.ragas.io/en/stable/)来评估基于不同模型的检索应用会如何表现。

### 模型性能笔记

我需要在这里选择一些东西来评估性能，所以我选择查看模型在将产品经理和产品营销经理区分开来方面的表现。

更大的模型在聚类前提供正确结果的能力更强，但它们在最初都存在将两者区分开来的问题。

Ada-002，可能要大得多，在聚类前表现良好，而 OpenAI 的较小且较新的模型 text-embed-3-small 则表现较差。

![为工作配置设置我们自己的性能指标 | 图片由作者提供](img/08a31669b70bd5d46e277e594874d45b.png)

为工作配置设置我们自己的性能指标 | 图片由作者提供

然而，一些模型也难以正确聚类配置文件。特别是，微调后的 7B Mistral 模型和 E5 在这里表现不佳。这可能是由它们构建方式的自然后果。

对于这个特定的工作配置，其他模型的表现大致相同。

我对[mxbai](https://huggingface.co/mixedbread-ai/mxbai-embed-large-v1)的表现感到惊讶，它的大小仅为 335M；这表明对于更简单的任务，更大的模型可能有些过度。

这只是一个对这个小东西的评估；我建议你看看其他东西来评估你任务的性能。

尽管如此，我们可以从这里继续，并添加如重新排序等策略，以向 LLM 提供最佳结果进行评估。

### 重新排序

使用 RAG 管道纠正不相关结果有许多策略；重新排序是其中之一。

重新排序基本上意味着重新排序结果，使得更相关的结果会排在前面。实现这一目标的方法可以是使用[成对排序](https://arxiv.org/pdf/2306.17563)。

要做到这一点，你需要将一对数据给到一个模型，这可能是一个 LLM，并要求它根据职位描述对两个个人资料的有用性进行排序。

![成对排序与 LLM - 简化版 | 图片由作者提供](img/6c24a378a3b86b5c2605c9814c71fd99.png)

成对排序与 LLM – 简化版 | 图片由作者提供

你将不得不结合适用于你的用例的方法，以便使其表现良好。

* * *

如果你刚开始接触嵌入，我希望你学到了一些东西；如果你并不陌生，那么我希望你关于使用较小或较大嵌入模型的经济性获得了一些见解，无论它们是开源的还是商业的。

对于较大的 LLM，许多闭源模型正在领先；但在嵌入模型方面并非如此。

你应该记住的是，给一个更小、计算效率更高的模型一个机会。

❤
