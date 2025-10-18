# 通过奇异的镜子：LLM 是否像人类大脑一样记忆？

> 原文：[通过奇异的镜子：LLM 是否像人类大脑一样记忆？](https://towardsdatascience.com/through-the-uncanny-mirror-do-llms-remember-like-the-human-mind-cc9c63677610)

### |LLM|AI|人类大脑|记忆|认知|

![作者使用 DALL-E 创建的图片](img/7fcf9c5caa8b28d372dbcb4caeb706af.png)

作者使用 DALL-E 创建的图片

> **我的语言的极限**是**我的思维的极限**。 —— 路德维希·维特根斯坦
> 
> 真正的记忆艺术是注意力的艺术。 —— 塞缪尔·约翰逊

[语言](https://en.wikipedia.org/wiki/Language) 是人类最重要的能力之一；它使我们能够沟通和传递知识，并被认为是人类文明的支柱。这就是为什么 [大型语言模型 (LLM)](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20a%20Large%20Language%20Model%20(LLM)%3F) 所展示的令人难以置信的能力震惊了世界，并引发了这样的问题：它们是智能的吗？

所有这一切都是通过大量的文本和一个简单的学习函数实现的：预测序列中的下一个单词。这个成功背后的模型是 [Transformer](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture))，而今天，现代派生的 LLM 正被大量人口用于翻译、摘要、问答或生成文章等任务。

> [**对 Transformer 的挽歌？**](https://towardsdatascience.com/a-requiem-for-the-transformer-297e6f14e189)

**所有这些元素都展示了 Transformer 的巨大多功能性**。 同时，尽管 Transformer 在研究和生产中得到了广泛的应用，但仍有一些开放性问题。例如，大多数关于该模型的研究都集中在如何提高其性能或应用上。尽管如此，这些研究对我们了解它是如何工作的以及它是如何获得这些能力的信息很少。

被忽视的一个话题是 LLM 的记忆是如何工作的。记忆对我们来说就像语言一样基本。没有记忆，我们无法执行任何日常技能。LLM 从大量的文本中学习，并能够展示出令人难以置信的知识，因此它们似乎具有记忆。仍有一些开放性问题：

+   LLM 有记忆吗？

+   如果是这样，那它以什么形式存在？

+   它与人类的记忆有何不同？

**总的来说，对于 LLM，记忆的概念仅被讨论在应用层面**。 例如，Transformer 的一个限制是 [上下文长度](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20does%20it%20mean%20context%20length%3F)，因此 LLM 无法使用不适合其上下文长度的信息。因此，一条研究线集中在扩展上下文记忆 [1–2]。这些方法是无训练的，并提供了外部记忆，允许模型检索信息：

> 在本文中，我们提出了一种基于记忆的无训练方法，名为 InfLLM，用于以有限的计算成本流式处理极长的序列。具体来说，InfLLM 结合了滑动窗口注意力和有效的上下文内存，其中每个标记只关注局部上下文和来自内存的相关上下文。[2]

![图片来源：[2]](../Images/08dd94f5e2d603d1a420bbfd5b3235b9.png)

图片来源：[2]

另一条研究线调查了向 LLM 添加外部内存的可能性。确实，[训练 LLM 是昂贵的](https://www.forbes.com/sites/craigsmith/2023/09/08/what-large-models-cost-you--there-is-no-free-ai-lunch/)，但其知识很快就会过时。进行[微调](https://en.wikipedia.org/wiki/Fine-tuning_(deep_learning))也是一个同样昂贵的过程，因此需要寻找一种方法，使模型能够[继续学习](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20continual%20learning%3F%20Why%20do%20neural%20networks%20struggle%20with%20continual%20learning%3F)并编辑其内存。这种外部内存应用于学习新知识，同时也用于强化/删除某些信息 [3–4]。

![图片来源：[3]](../Images/41604d9721af88b0317725d9062db2d0.png)

图片来源：[3]

> [**人工智能幻觉：记忆能否提供答案？**](https://towardsdatascience.com/ai-hallucinations-can-memory-hold-the-answer-5d19fd157356)
> 
> [**永远学习：为什么人工智能难以适应新挑战**](https://towardsdatascience.com/forever-learning-why-ai-struggles-with-adapting-to-new-challenges-95f514d8e9ab)

这些研究侧重于提高模型性能，但对我们 LLM 的参数化内存一无所知。

> LLM 的内存与人类记忆有何不同？

要进行比较，人们必须从记忆的定义开始，根据维基百科：

> **记忆**是[心智](https://en.wikipedia.org/wiki/Mind)的机能，通过它[数据](https://en.wikipedia.org/wiki/Data)或[信息](https://en.wikipedia.org/wiki/Information)被[编码](https://en.wikipedia.org/wiki/Encoding_(memory))、存储并在需要时检索。它是为了影响未来的行动而在时间上保留信息。

**这个定义是通用的，但它没有解释人类记忆是如何工作的。**在人类大脑中，我们可以将信息的传递定义为[电信号](https://www.ncbi.nlm.nih.gov/books/NBK11053/)，因此记忆将被编码为电信号。问题在于谈论“存储”和“检索”时。

> 这种记忆在人类大脑中的位置在哪里？单个神经元编码的是什么（一个单词、一个句子或一个概念）？人类大脑如何处理每天的大量信息？

存储结果证明比看起来更复杂，正如不同研究所显示的：

> 大脑没有哪个部分存储所有的记忆；相反，存储位置由记忆的类型和使用方式定义。显性记忆（关于一个人在场的事件的信息、一般事实和信息）存储在海马体、新皮层和杏仁核中。对于隐性记忆，也称为无意识或自动记忆，最重要的脑区是基底神经节和小脑。[6]

同样，信息回忆也是复杂的，很难确定它是如何发生的，哪些区域参与其中，以及单个神经元的作用。

即使在数学上对这种记忆的定义进行建模也是复杂的，为了使其更简单，我们可以将记忆定义为包含两个组成部分：

+   **输入**。要触发记忆，输入必须与大脑（或电子大脑）之前遇到的信息相同或相似。

+   **输出**。结果是基于输出（这可能被遗忘、错误或正确）。当输出正确时，必须与之前遇到的信息相一致。

这是一个更动态的记忆定义，使我们能够在 LLM 中验证它。一个人可能知道或不了解一个数学定理，但直到他被问及并回答，我们才会知道他是否记得它。毕竟，如果记忆是弥散的，我们就没有办法知道记忆是否存在，直到有输入。

![图片来源：[5]](../Images/2907f22000c4f9fb903d10671aaf6bf9.png)

图片来源：[5]

由于我们将记忆定义为输入和输出之间的关系，在 Transformer 中，这个过程通过 Transformer 块进行建模：

> 然而，通过使用注意力，模型可以将事实（例如函数定义）简单地存储为（键，值）对在长期记忆中，然后通过创建一个关注它们的查询来检索这些事实。[4]

因此，LLM 的记忆容量必须与 Transformer 块有关。

![图片来源：[5]](../Images/4ce20878c3defb2c8a6b5893e6f2bb9a.png)

图片来源：[5]

从[通用逼近定理（UAT）](https://en.wikipedia.org/wiki/Universal_approximation_theorem)可以证明，Transformer 块可以逼近任何函数，并且其参数会根据输入动态修改。因此，我们可以提出 LLM 的记忆是根据输入来拟合特定输出的吗？

在本文[5]中，作者对一系列中英文诗歌进行了一系列模型（[Qwen 系列](https://huggingface.co/Qwen)）的微调。结果显示：

+   更大的模型表现更好。

+   给定一个标题或其他部分信息，模型可以重新生成完整的诗歌。

+   虽然有时预测是错误的，但输出与信息相一致。

![图片来源：[5]](../Images/efac660c3eac88c4039922ba6512b283.png)

图片来源：[5]

基于这些实验，大型语言模型（LLMs）具有记忆能力，其功能是通过将输入与特定输出相匹配来实现。也就是说，只有当一个人提供一个问题，才能确定一个 LLM 是否具有特定的记忆：

> 根据记忆的定义和实验结果，我们相信 LLMs 确实具有记忆能力，并且这种能力与人类记忆没有根本性的区别。[5]
> 
> 这是一个大胆的比较。LLMs 的记忆和人类记忆之间真的有这么多相似之处吗？

**这听起来可能有些奇怪，但人类和 LLMs 的记忆之间还有其他相似之处。**LLMs 和人类的记忆都是弥散的。我们无法在脑部或 LLMs 中找到一个单独的单元来存储特定的记忆。此外，LLMs 在处理罕见知识方面存在问题。一旦在训练过程中遇到某个事实，它就会被存储。在训练过程中再次遇到相同的信息会加强其记忆，而其缺失会减少其知识。同样，与人类一样，延迟后的重复效果最佳。

![图片来源：[7]](../Images/b50b4a85d40e23f40acf5a85d2d02187.png)

图片来源：[7]

> [**《LLM 学生手册：掌握学习和保留知识的艺术》](https://levelup.gitconnected.com/an-llm-students-handbook-mastering-the-art-of-learning-and-retaining-knowledge-d5a59108968a)
> 
> [**你一无所知，ChatGPT。你的 LLM 知道多少？**](https://levelup.gitconnected.com/you-know-nothing-chatgpt-how-much-does-your-llm-know-03ce79d4b925)

人类记忆表现出所谓的首因效应和近因效应。简单来说，列表开头或结尾出现的对象更容易被记住。因此，列表两端的物品记忆更多，而中间的物品记忆较少。在 LLMs 中也观察到同样的现象：存在相同的位置偏差。LLMs 对位于开头和结尾的元素的记忆也更好（这是长上下文 LLMs 的一个问题）[10–11]。

![图片来源：[10]](../Images/128372ca8684d2a6d23f5cfb1fe6d61e.png)

图片来源：[10]

忘记有两种可能的机制：随着时间的推移，记忆痕迹会减弱（记忆衰减）或者新的记忆会覆盖之前的记忆（记忆干扰）。一些心理学研究表明，人类通过干扰比通过时间的简单流逝更容易忘记[12]。在一项[10]研究中，他们表明 LLMs 也是同样的情况。在忘记的过程中，记忆衰减比记忆干扰是一个不那么重要的机制。当呈现与存储信息相似的新信息模式时，这种效应更为明显（例如，在呈现了几个人之后，我们更容易忘记一个人的名字）。

![图片来源：[10]](../Images/d612647ad9b227809e1b826c92b72559.png)

图片来源：[10]

声称大型语言模型（LLM）和变换器函数的记忆能力相等，这更像是一种挑衅而非公认的事实。主要原因是人类记忆的工作机制对我们来说尚不明确。存在一些相似之处，这些可能源于我们以与生物记忆特性兼容的方式构建叙事。LLM 随后在这些书面叙事上进行训练，微妙地继承了这种印记。这也意味着语言与人类大脑之间的关系比我们想象的还要紧密。

LLM 与人类大脑之间的相似性和差异性可以指导我们在未来创建新的、更好的 LLM。同时，这些相似性也允许我们利用 LLM 来研究人类记忆（如本研究[13]所示）。无论如何，都开启了令人兴奋的前景。

### 你怎么看？你认为人类记忆还有其他相似之处或不同之处吗？请在评论区告诉我

* * *

## 如果你觉得这个话题很有趣：

*你可以查找我的其他文章，你还可以在**[LinkedIn](https://www.linkedin.com/in/salvatore-raieli/)**上与我联系或联系我。查看**[这个仓库](https://github.com/SalvatoreRa/ML-news-of-the-week)**，其中包含每周更新的机器学习与人工智能新闻。**我开放合作和项目**，你可以在 LinkedIn 上联系我。你还可以免费**订阅**以获取我发布新故事的提醒。[**订阅链接**](https://salvatore-raieli.medium.com/subscribe)

> [**每当 Salvatore Raieli 发布时，都会收到电子邮件通知。**](https://salvatore-raieli.medium.com/subscribe)

*以下是链接到我的 GitHub 仓库，我在那里收集与机器学习、人工智能等相关代码和许多资源。*

> [**GitHub – SalvatoreRa/tutorial: 有关机器学习、人工智能、数据科学等教程**](https://github.com/SalvatoreRa/tutorial)

*或者你可能对我的最近的文章感兴趣：*

> [**OpenAI 的新“推理”AI 模型来了：它们能经受住炒作吗？**](https://levelup.gitconnected.com/openais-new-reasoning-ai-models-arrived-will-they-survive-the-hype-a55c582363b9)
> 
> [**图机器学习：如何可视化大型网络？**](https://ai.gopubby.com/graph-ml-how-do-you-visualize-large-network-3ce3e57abe1e)
> 
> [**如何使 LLM 在网络中迷失并发现图推理**](https://towardsdatascience.com/how-the-llm-got-lost-in-the-network-and-discovered-graph-reasoning-e2736bd04efa)
> 
> [**科学发现的新世界：AI 研究想法是否更好？**](https://levelup.gitconnected.com/a-brave-new-world-for-scientific-discovery-are-ai-research-ideas-better-5692c5aa8182)

## 参考文献列表

这里是撰写本文时参考的主要参考文献列表，仅引用了文章的第一作者。

1.  陈，2023，LongLoRA：长上下文大型语言模型的高效微调，[链接](https://arxiv.org/abs/2309.12307)

1.  肖某，2024 年，InfLLM：使用高效上下文内存为 LLM 进行无监督长上下文外推训练，[链接](https://arxiv.org/abs/2402.04617)

1.  莫达里斯，2024 年，MemLLM：微调 LLM 以使用显式读写内存，[链接](https://arxiv.org/abs/2404.11672v1)

1.  吴某，2022 年，记忆 Transformer，[链接](https://arxiv.org/abs/2203.08913)

1.  王某某，2024 年，薛定谔的记忆：大型语言模型，[链接](https://arxiv.org/abs/2409.10482)

1.  心理学写作，人类记忆：研究现状，[链接](https://psychologywriting.com/human-memory-the-current-state-of-research/)

1.  提鲁马拉，2022 年，无过拟合的记忆：分析大型语言模型的训练动态，[链接](https://arxiv.org/pdf/2205.10770)

1.  张某，2024 年，大型语言模型在预训练期间如何获取事实知识？[链接](https://arxiv.org/pdf/2406.11813)

1.  罗宾逊，1926 年，序列位置对记忆的影响，[链接](https://www.jstor.org/stable/1414914)

1.  张某某，2024 年，基于大型语言模型代理的记忆机制综述，[链接](https://arxiv.org/abs/2404.13501)

1.  刘某，2023 年，迷失在中间：语言模型如何使用长上下文，[链接](https://arxiv.org/abs/2307.03172)

1.  奥伯 auer，2008 年，即时序列回忆中的遗忘：衰减、时间区分度还是干扰？[链接](https://pubmed.ncbi.nlm.nih.gov/18729591/)

1.  格奥尔基乌，2023 年，使用大型语言模型研究人类记忆以构建有意义的叙事，[链接](https://www.biorxiv.org/content/10.1101/2023.11.03.565484v1.full)
