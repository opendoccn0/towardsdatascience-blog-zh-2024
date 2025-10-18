# AI 幻觉：记忆能否提供答案？

> 原文：[`towardsdatascience.com/ai-hallucinations-can-memory-hold-the-answer-5d19fd157356`](https://towardsdatascience.com/ai-hallucinations-can-memory-hold-the-answer-5d19fd157356)

### |LLM|HALLUCINATION|MEMORY|

![由作者使用 AI 创建的图像](img/1c5c61522bf0fa1e430c59276577db99.png)

由作者使用 AI 创建的图像

> 幻觉是一个事实，而不是错误；错误的是基于它的判断。 —— 伯特兰·罗素

[大型语言模型（LLM）](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20a%20Large%20Language%20Model%20(LLM)%3F) 表现出卓越的性能，但仍然受到[幻觉](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20does%20it%20mean%20LLM%27s%20hallucination%3F) 的困扰。特别是对于敏感的应用，这并非小问题，因此已经研究了多种解决方案。尽管一些缓解策略有助于减少幻觉，但问题仍然存在。

> [**《为 Transformer 唱挽歌？》](https://towardsdatascience.com/a-requiem-for-the-transformer-297e6f14e189)
> 
> [**《堂吉诃德与风车：在通往准确性的道路上导航 AI 幻觉》](https://levelup.gitconnected.com/chat-quijote-and-the-windmills-navigating-ai-hallucinations-on-the-path-to-accuracy-0aaecf46354c)

为什么[幻觉](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20does%20it%20mean%20LLM%27s%20hallucination%3F) 产生仍然是一个未解之谜，尽管有一些关于导致其出现的原因的理论（例如，上下文幻觉等）。在一篇最近的文章中提出的一个有趣的观点是，人类和模型中幻觉的定义是不同的。在人类中，它被定义为幻觉：

> “当你听到、看到、闻到、尝到或感觉到似乎真实但只存在于你心中的事物时” —— [来源](https://arxiv.org/pdf/2402.01769)

因此，作者试图将 LLM 中幻觉的发生与心理学概念[2]相一致。想法是使用更合适的词汇来描述这些现象：

> 我们对“幻觉”这一术语的传统用法进行偏离，并非仅仅是一种语义练习；相反，它是一种旨在增强我们对高级语言模型面临的局限性和挑战理解的故意手段。 —— [来源](https://arxiv.org/pdf/2402.01769)

![图像来源：此处 [2]](../Images/2b464b9157f322007359935ff40b789b.png)

图像来源：[此处](https://arxiv.org/pdf/2402.01769) [2]

从心理学角度来看，这些定义显示了与记忆概念的联系，因此一些作者决定为 LLM 提供记忆。

最受欢迎的方法之一是提供外部内存的概念。[检索增强生成](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=Retrieval%20Augmented%20Generation%20(RAG),-What%20is%20Retrieval) (RAG) 是最流行的范式，其中在外部内存中寻找与查询相关的信息。然后使用检索到的上下文进行生成。

> [**RAG 已死，RAG 永生**](https://levelup.gitconnected.com/rag-is-dead-long-live-rag-c607e1799199)
> 
> [**余弦相似度和嵌入仍然相爱吗？**](https://levelup.gitconnected.com/cosine-similarity-and-embeddings-are-still-in-love-f9aec98396a4)

然而，存在一些替代方案，其中包含具有读写访问权限的内存。实际上，LLMs 继承了与 [transformer](https://en.wikipedia.org/wiki/Transformer_(deep_learning_architecture)) 相同的限制，包括无法更新 LLM 的知识。为了保持相关性，我们需要一个系统，允许我们删除不希望、不正确或过时的信息，同时添加新信息。微调是一个昂贵的解决方案，但如果我们要经常更新模型的“记忆”，则不切实际。

另一种方法是进行编辑，同时保持原始冻结模型。其中最有趣的方法之一是通用检索适配器用于持续编辑（GRACE）[4]。我们不是编辑模型的权重，而是编辑适配器的权重。这些适配器与模型的层相互连接，并针对选择输入修改层间转换。

![图片来源：这里 [4]](../Images/1464cabaf24bb2f3f433630fb30855b6.png)

图片来源：[这里](https://arxiv.org/pdf/2211.11031) [4]

与之相反，对于人类来说，既可以对知识进行更新，也可以用它来对未见过的数据进行泛化。通常，这种能力是由海马体提供的，这对于情景记忆很重要（海马体适用于快速学习，而新皮层适用于慢速学习）。

> [**HippoRAG：赋予大型语言模型人类记忆动态**](https://levelup.gitconnected.com/hipporag-endowing-large-language-models-with-human-memory-dynamics-0e3d64b90480)

受到这个想法[在这篇论文中](https://arxiv.org/pdf/2403.11901)的启发，他们提出了 Larimar [3]，一类具有情景记忆控制的模型。换句话说，控制器在学习情景记忆的同时，[LLM](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=Large%20Language%20Models,-What%20is%20a)（慢速记忆）学习输入分布的汇总统计。控制器充当事实更新的全局存储，并在生成中条件化 LLM。这个全局记忆可以被读取和重写。该系统是一个[编码器-解码器 Transformer](https://huggingface.co/blog/encoder-decoder)，其中输出用于写入记忆或搜索记忆中的信息以发送给解码器。

![图片来源：此处 [3]](../Images/66b8e8bde5373616023fdacdf6cbd0d7.png)

图片来源：[此处](https://arxiv.org/pdf/2403.11901) [3]

> 持续学习机制和模型重新校准可以使 LLM 能够适应并自我纠正以应对不断变化的信息。[来源](https://arxiv.org/pdf/2402.01769)

**我们现在有了可以编辑自己记忆的模型，我们可以测试这能否改善幻觉问题**。在这项工作[1]中，他们使用幻觉基准数据集测试了这个假设。WikiBio 是通过使用[GPT-3](https://en.wikipedia.org/wiki/GPT-3)为 238 个主题生成类似维基百科的传记获得的。

在这里，作者测试了两种模型：

+   **Larimar**，由一个[BERT](https://it.wikipedia.org/wiki/BERT)大型编码器、一个记忆矩阵（已经用来自 wiki-text 的 7.6 M 条目进行训练）和一个[GPT2-large](https://en.wikipedia.org/wiki/GPT-2)作为解码器构建而成。

+   **GRACE 模型**，GPT2-XL 已经微调完成。

在这项任务中，作者使用从维基百科获得的幻觉条目后的修正条目。通过这种方式，他们向模型（更新 Larimar 中的矩阵或进行 GRACE 中的适配器编辑）提供信息。然后他们要求模型为提示生成输出，从而生成一个新的 WikiBio 条目。

![图片来源：此处 [1]](../Images/ad2a21ed545e4c0ede421de458f984d8.png)

图片来源：[此处](https://arxiv.org/pdf/2407.16908) [1]

如您从图中所示，在 Larimar 中，模型可以重写记忆、从中读取或直接生成。作者指出，您可以强制模型在管道的各个阶段对潜在表示进行对齐。简单来说，就是对齐记忆中的书写表示和读取表示。这种对齐使得减少幻觉成为可能。

![图片来源：此处 [1]](../Images/c8588536286defff7432e5cecbefde78.png)

图片来源：[此处](https://arxiv.org/pdf/2407.16908) [1]

一个更好的幻觉分类法使我们能够更好地解释幻觉是如何产生的。例如，在[发表在《自然》杂志上的一项最近的研究](https://www.nature.com/articles/s41586-024-07421-0) [5]中，他们关注了虚构（之前定义为一种可信但误导性的输出，是幻觉的一种亚型）。

> 我们展示了如何通过开发一个量化指标来检测虚构，该指标衡量输入何时可能导致 LLM 生成任意和没有根据的答案。检测虚构允许基于 LLM 构建的系统避免回答可能导致虚构的问题，让用户意识到问题的答案不可靠，或者用更基于事实的搜索或检索来补充 LLM。 – [来源](https://www.nature.com/articles/s41586-024-07421-0)

![图片来源：这里 [2]](../Images/f5669b0b54036ccd011a6e5f4453620e.png)

图片来源：[这里](https://arxiv.org/pdf/2402.01769) [2]

这表明幻觉是一个异质家族，很难找到一种解决方案来解决所有类型。

同时从记忆的角度来讨论它，可以发展出减少幻觉的方法。添加外部记忆不仅影响持续学习，还能减少幻觉。这些方法引人入胜，并显示出对解决 Transformer 限制的替代解决方案的兴趣。

### 你怎么看？好奇尝试这些方法吗？在评论中告诉我

* * *

## 如果你对此感兴趣：

*你可以查找我的其他文章，你还可以在 **[LinkedIn](https://www.linkedin.com/in/salvatore-raieli/)** 上与我联系或联系我。检查 **[这个仓库](https://github.com/SalvatoreRa/ML-news-of-the-week)**，其中包含每周更新的 ML & AI 新闻。**我开放合作和项目**，你可以在 LinkedIn 上联系我。你还可以 [免费订阅](https://salvatore-raieli.medium.com/subscribe) 以在发布新故事时获得通知。*

> [**每当 Salvatore Raieli 发布时，都会收到电子邮件**](https://salvatore-raieli.medium.com/subscribe)

*以下是链接到我的 GitHub 仓库，我在那里收集与机器学习、人工智能等相关代码和许多资源。*

> [**GitHub – SalvatoreRa/tutorial：关于机器学习、人工智能、数据科学等的教程**](https://github.com/SalvatoreRa/tutorial)

*或者你可能对我的最近的文章感兴趣：*

> [**平衡成本与性能：RAG 和长上下文 LLM 的比较研究**](https://ai.plainenglish.io/balancing-cost-and-performance-a-comparative-study-of-rag-and-long-context-llms-f674f2a1bbf4)
> 
> [**生成式 AI 是否会导致 AI 崩溃？**](https://towardsdatascience.com/can-generative-ai-lead-to-ai-collapse-481966259d23)
> 
> [**DeepMind 的 AlphaProof：在数学奥林匹克模型中取得领奖台荣誉**](https://levelup.gitconnected.com/deepminds-alphaproof-achieving-podium-glory-at-the-math-olympiadmodel-61cf9ecc1f9f)
> 
> [**超越人类反馈：如何教导一个友好的 AI 学生**](https://levelup.gitconnected.com/beyond-human-feedback-how-to-teach-a-genial-ai-student-62140cbb58fc)

## 参考文献

这里是撰写本文时我参考的主要参考文献列表，仅引用了文章的第一名。

1.  Kollias, 2024, 生成约束缩放可以减轻幻觉，[链接](https://arxiv.org/abs/2407.16908)

1.  Barberette, 2024, 在大型语言模型中重新定义“幻觉”：构建一个基于心理学的框架以减轻错误信息，[链接](https://arxiv.org/abs/2402.01769)

1.  Das, 2024, Larimar: 大型语言模型中的情景记忆控制，[链接](https://arxiv.org/abs/2403.11901)

1.  Hartvigsen, 2022, 与 GRACE 一起变老：使用离散键值适配器的终身模型编辑，[链接](https://arxiv.org/abs/2211.11031)

1.  Farquhar, 2024, 使用语义熵检测大型语言模型中的幻觉，[链接](https://www.nature.com/articles/s41586-024-07421-0)
