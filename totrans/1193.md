# 网络陷阱：图的基础模型在哪里？

> 原文：[`towardsdatascience.com/trapped-in-the-net-where-is-a-foundation-model-for-graphs-6154bd688d4c`](https://towardsdatascience.com/trapped-in-the-net-where-is-a-foundation-model-for-graphs-6154bd688d4c)

### |LLM|TRANSFORMER|FOUNDATION MODEL|GRAPH|NETWORK|

![作者使用 DALL-E 创建的图像](img/79f8f64417dda4c1b54e2e7b0f2a4c2e.png)

作者使用 DALL-E 创建的图像

> **“如果基础稳固，其他一切都会随之而来。”** —— **未知**
> 
> **“建筑越高，基础就必须打得越深。”** —— **托马斯·阿奎那**

**近年来，基础模型已经改变了人工智能。** 基础模型是一种使用大量数据（通常通过无监督学习）训练的模型，它可以适应不同的任务。例如 [BERT](https://it.wikipedia.org/wiki/BERT) 或 [GPT](https://en.wikipedia.org/wiki/Generative_pre-trained_transformer) 的模型引发了一场革命，其中一种模型可以适应一个领域内所有任务的适应，简化了人工智能的访问并减少了单个任务所需的数据。我们有文本和其他模态的基础模型，但对于图和表格数据等模态，我们没有。在本文中，我们将讨论为什么我们没有图的基础模型，以及我们如何可能获得一个，具体来说，我们将回答以下问题：

+   我们为什么需要一个图的基础模型？为什么我们没有？

+   我们真的可以有一个图的基础模型吗？以及如何实现？

* * *

***人工智能正在改变我们的世界，塑造我们的生活和工作的方式。理解它是如何工作的及其影响从未如此关键。** 如果你在寻找对复杂人工智能主题的简单、清晰的解释，你就在正确的位置。点击 **关注** 或 **[免费订阅](https://salvatore-raieli.medium.com/subscribe)** 以获取我的最新故事和见解。*

* * *

## 寻找图的基础模型

基础模型在近年来对人工智能的成功产生了根本性的影响。一个[基础模型](https://en.wikipedia.org/wiki/Foundation_model)是一个大型、预训练的[神经网络](https://www.ibm.com/topics/neural-networks)，它作为一个[通用模型](https://artificialintelligenceact.eu/wp-content/uploads/2022/05/General-Purpose-AI-and-the-AI-Act.pdf)，能够针对广泛的下游任务进行[微调](https://en.wikipedia.org/wiki/Fine-tuning_(deep_learning))。例如，[大型语言模型（LLMs）](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=Large%20Language%20Models,-What%20is%20a)和广泛的[卷积神经网络（CNNs）](https://en.wikipedia.org/wiki/Convolutional_neural_network)由于这些模型能够适应新任务而无需或仅需少量额外训练，从而促进了巨大的应用开发。

![图片来源：[2]](../Images/69bb7b59a0afeaa3e20735112124a14f.png)

图片来源：[[2](https://arxiv.org/pdf/2108.07258)]

> 基础模型的重要性可以用两个词来概括：涌现和同质化。涌现意味着系统的行为是隐式诱导的，而不是显式构建的。同质化表明，在广泛的应用中构建机器学习系统的方法得到了巩固——来源：[[2](https://arxiv.org/pdf/2108.07258)]

**这些基础模型的成功因此源于这两个主要因素**。第一个因素意味着我们有一个单一的模型（无论是否经过适应）可以用于所有任务。这意味着任务之间必须存在某种相似性，以及一个通用词汇表，允许任务之间模式的迁移性。第二个方面意味着通过使用足够的数据进行训练，模型还将学习那些它没有明确训练过的任务——[来源](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20does%20it%20mean%20emergent%20properties%3F%20what%20it%20is%20the%20scaling%20law%3F)。

![图片来源：[2]](../Images/a99f4c46d0d1b67f0c7f338aead586d9.png)

图片来源：[[2](https://arxiv.org/pdf/2108.07258)]

> [**人工智能中的涌现能力：我们是在追逐一个神话吗？**](https://towardsdatascience.com/emergent-abilities-in-ai-are-we-chasing-a-myth-fead754a1bf9)
> 
> [**天才综合征：模式识别等同于智能吗？**](https://towardsdatascience.com/the-savant-syndrome-is-pattern-recognition-equivalent-to-intelligence-242aab928152)

例如，[LLMs](https://en.wikipedia.org/wiki/Large_language_model) 将语言任务，如[问答](https://huggingface.co/tasks/question-answering)，视为词汇表，并且它们都是通过单个任务（下一个单词预测）进行训练的。因此，在大量文本上训练后，它们学习到一组可以适应任何其他任务的模式和结构。

这个过程在文本和图像上都取得了良好的效果，如今它已成为这些模式的标准。然而，现实世界并不仅仅由这些模式组成。例如，两种类型的数据模式并未从这场革命中受益：[表格数据](https://www.statology.org/tabular-data/)和[图数据](https://en.wikipedia.org/wiki/Graph_(abstract_data_type))。

在前一种情况下，传统的机器学习方法在性能上仍然被认为优于深度学习。在第二种情况下，存在可以用于图数据的深度学习模型（[图神经网络](https://en.wikipedia.org/wiki/Graph_neural_network) (GNNs)）。在这两种模式中，LLM 并不优于之前使用的方法。

> [**Tabula Rasa: 为什么基于树的算法优于神经网络**](https://levelup.gitconnected.com/tabula-rasa-why-do-tree-based-algorithms-outperform-neural-networks-db641862859b)
> 
> [**LLM 如何在网络中迷失并发现图推理**](https://towardsdatascience.com/how-the-llm-got-lost-in-the-network-and-discovered-graph-reasoning-e2736bd04efa)
> 
> 为什么我们没有图基础模型？

**总的来说，我们可以这样说，目前缺乏可以像 LLMs 一样使用的预训练图基础模型（GFMs）。** 尝试使用预训练的 GNNs 作为基础模型（调整已为其他任务训练的模型）但它们的表现并不如预期 [1]。

![图片来源：[4]](../Images/7303b9f0ee7fbfe85befb48eea0340f4.png)

图片来源：[[4](https://arxiv.org/pdf/2402.02216)]

> 因此，实现 GFM 的关键挑战缩小到我们如何找到图词汇，即图的基本可转移单元，以编码图上的不变性。 —— 来源：[[5](https://arxiv.org/pdf/2402.02216)]

图论中的问题在于，尽管图无处不在，但它们代表了实体之间复杂、[非欧几里得](https://en.wikipedia.org/wiki/Non-Euclidean_geometry)的关系。图的优势在于它们可以表示无数的结构模式，但这使得构建一个共享词汇[4–5]变得复杂。例如，在[社交网络](https://en.wikipedia.org/wiki/Social_network)上训练的模型根本无法推广到[分子图](https://en.wikipedia.org/wiki/Molecular_graph)上（我们也不知道共享的词汇是什么）。

因此，总的来说，我们正在寻找一个可以在大量数据上以无监督（[预训练步骤](https://www.entrypointai.com/blog/pre-training-vs-fine-tuning-vs-in-context-learning-of-large-language-models/)）方式训练的模型，并且具有两个主要特征：**同质化**（图基础模型必须适用于不同的图任务，而无需为它们进行显式训练）和**涌现**（模型没有训练的技能，如图推理）。主要问题是，我们甚至不知道可以编码不同图任务和领域之间共享的可迁移模式的词汇表，因此我们不知道使用什么架构以及如何训练这样的模型。

![图像来源：[4]](../Images/22c22c5607869795110936fbeb2c8a96.png)

图像来源：[[4](https://arxiv.org/pdf/2402.02216])]

> [**图机器学习：图入门指南**](https://python.plainenglish.io/graph-ml-a-gentle-introduction-to-graphs-25b332d20e98)

## 不同图的通用语言

在各种[图](https://en.wikipedia.org/wiki/Graph_theory)中寻找可迁移模式有一些例子。值得注意的例子是使用图论。[图](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics))可以通过表示其边界行为的图论来近似。[图论](https://en.wikipedia.org/wiki/Graphon)作为一种数学工具，用于模拟图在无限大时增长的结构特性。实际上，图可以从图论（图论提供了定义节点之间连接的概率规则，然后从中采样边）生成。因此，理论上，宽图可能有共同的图论[6–8]。

![使用图论创建可迁移网络的 GNN 示例。图像来源：[6]](../Images/4c54a0aee475c5f2d39ccba12f3dd44f.png)

使用图论创建可迁移网络的 GNN 示例。图像来源：[[6](https://arxiv.org/pdf/2303.16458])]

尽管这个理论很优雅，但这些模型通常在现实世界数据集或跨域设置中表现不佳。其他方法尝试使用[子图](https://en.wikipedia.org/wiki/Glossary_of_graph_theory#subgraph)结构来代替[9–10]。根据这些工作，可以在图词汇中利用局部子图作为可迁移的模式。这些方法似乎效果更好，但通常时间和内存消耗很大。提取这些子图很困难，[GNNs](https://neptune.ai/blog/graph-neural-network-and-some-of-gnn-applications)无法识别子图中的关键子结构，从而降低了该方法的可行性[11]。

这些方法失败了，因为它们与[现实世界图](https://www.geeksforgeeks.org/real-life-applications-of-graphs/)不兼容，没有捕获局部模式，或者成本太高。因此，我们希望有一个系统获得具有三个特征的词汇表：

+   **效率**。我们不想它在内存和计算方面过于昂贵。

+   **表达能力**。它必须能够捕获局部模式或基序。

+   **可学习性**。它必须是可学习的，并且能够学习甚至难以捉摸的模式。

实际上，GNNs 在底层学习局部模式，并将它们捕获在它们学习的嵌入中。只有这些局部模式不是上面讨论的子图，而是称为计算树的子树。在[消息传递 GNNs](https://danielegrattarola.github.io/posts/2021-03-12/gnn-lecture-part-2.html)中，对于每个节点，我们可以构建一个包含其邻居的计算树[12]。[计算树](https://seunghan96.github.io/gnn/gnn9/)具有它们所期望的特性，并且提取效率高（由 GNN 自动完成），它们表达局部模式，我们可以将图表示为它们的集合的多集，并且它们也能够表达难以捉摸的模式。

![来自[12]的图片](../Images/3f5c6f079b7173f7078510a40540767c.png)

来自 [[12](https://arxiv.org/pdf/1706.02216)] 的图片

![计算图示例，图片来自：[13]，许可：[此处](https://creativecommons.org/licenses/by/4.0/)]

计算图示例，图片来自：[[13](https://ieeexplore.ieee.org/document/9930510)]，许可：[此处](https://creativecommons.org/licenses/by/4.0/)

因此，我们可以将计算树视为图词汇中的标记[1]，这提供了两个优势：保留图的基本信息结构，并且可以使用它们进行各种任务。事实上，GNNs 可以用于各种任务（节点级、链接级和图级任务），但学习过程保持不变。

![来自[1]的图片](../Images/6791a87c968ad8984bc5a5b36c4be829.png)

来自 [[1](https://arxiv.org/pdf/2411.06070v1)] 的图片

如果两个节点共享两个相似的计算树（因此是相似的节点），这意味着它们代表相似的现象。如果这种情况出现在两个不同的图中，我们可以转移这些模式，从而拟合我们的模型。此外，相似的计算树应该有相似的嵌入，从而简化我们的工作：

> 特别是，两个计算树之间的距离与它们子树的相似性密切相关，其中更高的子树相似性导致更近的距离。这表明具有相似结构的计算树很可能具有相似的嵌入，这增强了它们的可迁移性——来源 [[1](https://arxiv.org/pdf/2411.06070v1])]

这很容易验证。事实上，在现实世界图中，计算树相似性和可迁移性之间存在相关性。这意味着我们可以迁移模型学习到的内容。

![来自[1]的图片](../Images/8e3920eca3a3c00e557fe82fbfc6f71e.png)

image from [[1](https://arxiv.org/pdf/2411.06070v1)]

因此，在这个方法[1]中，模型使用了一个使用通用任务（计算树重建）的跨域图数据库，这可以类似于[LLM 学习重建序列](https://huggingface.co/blog/alonsosilva/nexttokenprediction)的方法。之后，预训练的模型可以用于另一个图。然后，该模型学习所有这些基序的嵌入，并使用这些知识来完成其他任务。

![image from [1]](../Images/888497e6c14bfe3374b39642f2063556.png)

image from [[1](https://arxiv.org/pdf/2411.06070v1)]

现在这个模型仍然是一个消息传递 GNN，而不是[图变换器](https://paperswithcode.com/method/graph-transformer)。尽管我们拥有构建我们的图基础模型所需的所有元素。我们有一组标记，我们有一个使用大量数据进行训练的任务，我们还有一个嵌入。此外，[transformers](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture))是图神经网络[14]：

> 为了使联系更加明确，考虑一个句子作为一个完全连接的图，其中每个词都与每个其他词相连。现在，我们可以使用 GNN 为图（句子）中的每个节点（词）构建特征，然后我们可以使用这些特征执行 NLP 任务。广义上，这就是 Transformers 所做的事情：它们是使用多头注意力作为邻域聚合函数的 GNN。 – [14]

[注意力块](https://en.wikipedia.org/wiki/Attention_(machine_learning))可以被视为一个 GNN 层，特别是从它如何聚合和处理来自相邻节点（序列中的其他标记）的信息来看。对于每个标记或节点，我们考虑其他节点或标记的影响来进行表示更新。同样，在 GNN 和注意力层中，我们进行其他节点影响的加权求和并考虑上下文。

## 离别感言

基础模型和迁移学习是定义我们今天所看到的 AI 的两种范例。基础模型允许使用大量通用数据进行训练的单个模型，然后可以适应数据稀疏的任务，并表现出色。这种多功能性是 AI 从研究产品转变为消费产品的关键原因之一。基础模型已成为标准，因为尽管它们训练成本高昂，但适应它们的成本低于为每个任务训练模型。此外，它们在所有基准测试中都达到了最先进水平，并且它们的性能随着规模的增加而提高。

> [**对变换器的挽歌？**](https://towardsdatascience.com/a-requiem-for-the-transformer-297e6f14e189)

并非所有模式都享受了基础模型的好处。表格数据和图数据都是如此。对于表格数据，目前尚不清楚深度学习是否优于传统的机器学习（XGBoost）。另一方面，对于图数据，图神经网络工作得非常好。缺乏可转移的模式词汇表尚未允许创建基础模型。有几项研究表明这是可能的，并且过去已经尝试过，但结果并不理想。新的想法似乎表明我们终于接近了。

### 您怎么看？您认为如何实现图的基础模型？请在评论中告诉我

* * *

## 如果您觉得这篇文章很有趣：

*您可以查找我的其他文章，您也可以在**[LinkedIn](https://www.linkedin.com/in/salvatore-raieli/)**上与我联系或找到我。查看包含每周更新的机器学习（ML）和人工智能（AI）新闻的**[此存储库](https://github.com/SalvatoreRa/ML-news-of-the-week)**。**我开放合作和项目**，您也可以在 LinkedIn 上联系我。您还可以免费**[订阅](https://salvatore-raieli.medium.com/subscribe)**，以便在发布新故事时获得通知。*

> [**每当 Salvatore Raieli 发布时，都会收到电子邮件。**](https://salvatore-raieli.medium.com/subscribe)

*以下是到我的 GitHub 存储库的链接，我在那里收集与机器学习、人工智能以及更多相关的内容和代码。*

> [**GitHub – SalvatoreRa/tutorial: 有关机器学习、人工智能、数据科学等教程**](https://github.com/SalvatoreRa/tutorial)

*或者您可能对我的最近的文章感兴趣：*

> [**《天才综合征：模式识别等同于智力吗？》**](https://towardsdatascience.com/the-savant-syndrome-is-pattern-recognition-equivalent-to-intelligence-242aab928152)
> 
> [**LLM bonsai 的艺术：如何使您的 LLM 小巧而仍然美丽**](https://levelup.gitconnected.com/the-art-of-llm-bonsai-how-to-make-your-llm-small-and-still-beautiful-4894398c3743)
> 
> [**传统机器学习仍然称霸：为什么大型语言模型（LLMs）在临床预测中挣扎？**](https://levelup.gitconnected.com/traditional-ml-still-reigns-why-llms-struggle-in-clinical-prediction-0717b72bd37e)
> 
> [**打开人工大脑：用于 LLM 检查的稀疏自编码器**](https://towardsdatascience.com/open-the-artificial-brain-sparse-autoencoders-for-llm-inspection-c845f2a3f786)

## 参考文献

这是撰写本文时参考的主要参考文献列表，仅引用了文章的第一位作者姓名。

1.  Wang, 2024, GFT：具有可转移树词汇表的图基础模型，[链接](https://arxiv.org/abs/2411.06070v1)

1.  Bommasani, 2021, 关于基础模型的机会和风险，[链接](https://arxiv.org/abs/2108.07258)

1.  Zhou, 2023, 预训练基础模型的全面调查：从 BERT 到 ChatGPT 的历史，[链接](https://arxiv.org/abs/2302.09419)

1.  Liu, 2024, 向图基础模型迈进：综述与展望，[链接](https://arxiv.org/pdf/2310.11829)

1.  Mao, 2024, 职位：图基础模型已经到来，[链接](https://arxiv.org/pdf/2402.02216)

1.  Cao, 2023, 当何时预训练图神经网络？从数据生成视角！[链接](https://arxiv.org/abs/2303.16458)

1.  Ruiz, 2020, 图 on 神经网络与图神经网络的可迁移性，[链接](https://arxiv.org/abs/2006.03548)

1.  levie, 2019, 谱图卷积神经网络的迁移性，[链接](https://arxiv.org/abs/1907.12972)

1.  Zhu, 2020, 基于自我图信息最大化的图神经网络迁移学习，[链接](https://arxiv.org/abs/2009.05204)

1.  Qiu, 2020, GCC：用于图神经网络预训练的图对比编码，[链接](https://arxiv.org/abs/2006.09963)

1.  Zhang, 2024, 超越 Weisfeiler-Lehman：GNN 表达能力定量框架，[链接](https://arxiv.org/abs/2401.08514)

1.  Hamilton, 2017, 大图上的归纳表示学习，[链接](https://arxiv.org/pdf/1706.02216)

1.  Hou, 2022, 用于 NDN 网络缓存性能优化的图神经网络方法，[链接](https://ieeexplore.ieee.org/document/9930510)

1.  Joshi, 2020, 变换器是图神经网络，[链接](https://graphdeeplearning.github.io/post/transformers-are-gnns/)
