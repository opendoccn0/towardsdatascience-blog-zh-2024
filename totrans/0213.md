# 生成式 AI 能否导致 AI 崩溃？

> 原文：[`towardsdatascience.com/can-generative-ai-lead-to-ai-collapse-481966259d23`](https://towardsdatascience.com/can-generative-ai-lead-to-ai-collapse-481966259d23)

### |LLM|生成式 AI|模型崩溃|

![作者使用 AI 创建的图片](img/649dbf7f55768a3dcd7d19caa34a5ca2.png)

作者使用 AI 创建的图片

> “文明因自杀而灭亡，而非被谋杀。” – 阿诺德·汤因比

[大型语言模型（LLMs）](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20a%20Large%20Language%20Model%20(LLM)%3F) 通常在大量文本上以无监督的方式进行训练。这些文本是通过网络爬虫获取的。然而，这些文本是由人类编写的，但这种情况可能很快就会改变。

> [**对 Transformer 的挽歌？**](https://towardsdatascience.com/a-requiem-for-the-transformer-297e6f14e189)

根据定义，LLMs 是数据饥渴的，并且所使用的数据集正在变得越来越大。根据[扩展定律](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20does%20it%20mean%20emergent%20properties%3F%20what%20it%20is%20the%20scaling%20law%3F) [2]，为了提高性能，必须增加参数数量和训练标记数量（其中后者被认为是最重要的因素）。

这些数据集包含人类生成的内容，然而，一些研究表明这仅是一个有限的资源。人类产生的数据规模也不如我们通过 LLM 训练[通过 LLM 训练](https://venturebeat.com/ai/ais-hunger-games-a-lucrative-data-market-is-exploding-to-feed-insatiable-llms-the-ai-beat/)所增加的规模。一项最近发表的研究认为，我们无法支持超过这个十年的扩展[3]。

![图片来源：[3]](../Images/2c84fbf1cc36a3206907ba85fdd62a5b.png)

图片来源：[3]

> [**一次说！重复单词并不能帮助 AI**](https://towardsdatascience.com/say-once-repeating-words-is-not-helping-ai-58f38035f66e)

**随着 ChatGPT 和开源模型的出现，人工智能模型生成的文本量正在增长**。例如，最近发表的一项研究[1]表明，随着低成本机器翻译（MT）的可用性，网络上的内容通常会被快速翻译成多种语言，使用 MT 算法。

> 机器生成的多向并行翻译不仅占据了可提供机器翻译的较低资源语言网络上的总翻译内容量，而且也构成了这些语言网络总内容量的大部分。 – 来源

然而，这导致了一些问题：

+   这些翻译内容呈现了几个偏差，并且有不同的主题分布（低质量和仅为了生成广告收入的迹象）。

+   翻译成越多语言，平均质量越低

![图片来源：[1]](../Images/dc89fa160d765f3baae21787c73d5985.png)

图片来源：[1]

AI 生成的文本数量在所有领域（互联网、科学文章、学生）都在增加，并且越来越难以识别[4–6]。如果未来的模型是用从网络爬取的文本进行训练的，它们不可避免地会使用由其自身的前辈产生的数据。

> 当使用 AI 生成的文本训练模型时会发生什么？如果大部分文本是由 ChatGPT 生成的，会发生什么？

**根据《自然》杂志最近发表的一篇文章，这会导致模型崩溃[7]**。[模型崩溃](https://en.wikipedia.org/wiki/Model_collapse)是一个退化的过程，其性能下降到产生错误并变得无用。从统计学的角度来看，这被描述为两个阶段：

+   **早期模型崩溃**，模型开始失去关于分布尾部的信息。

+   **后期模型崩溃**，模型收敛到一个与原始分布完全不同的分布，因此不再产生任何有用的内容。

之前已经表明，模型不能在自我训练循环中训练（在第一次使用真实数据进行迭代后，模型使用自我生成数据进行训练）。使用模型自身生成的数据会导致系统崩溃。

![模型崩溃。图片改编自：[8]](../Images/95a76d17b167e2da78f5cd85104fc20a.png)

模型崩溃。图片改编自：[8]

如上所示，模型首先开始偏离训练数据，通过忘记原始数据中的元素和代表性不足的类别（早期崩溃），然后变得无法产生有意义的数据（后期崩溃）。

因此，研究表明，从生成数据（或被生成数据污染的数据）中持续学习导致模型崩溃的案例。因此，一些作者警告说，互联网上生成的数据爆炸可能会导致崩溃：

> 模型崩溃警告，使生成模型的可访问性民主化存在污染未来生成模型训练所需数据的危险。[来源](https://arxiv.org/pdf/2404.01413v2), [9]

然而，到目前为止，我们既没有通过文本模型对问题进行严格的描述，也没有描述这种崩溃的原因。对于这项研究[7]，当存在 AI 生成的数据时，三种错误会导致崩溃：

+   **统计逼近错误**。初始数据是有限的，但一旦训练数据趋向于无限，数据就会分散，因此随着进一步训练的每一步，信息开始丢失。

+   **功能性表达能力错误**。由于变换器有一个表达能力限制，因此在近似初始分布时存在一些误差。

+   **功能性逼近错误**。这种错误来自学习过程，因为随机梯度下降的结构偏差。

这些原因中的每一个都会导致模型崩溃，并且它们的效果在代际之间是累积的。

在本文中，作者[7]采用了一个预训练模型并在一个数据集上进行了[微调](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20transfer%20learning%3F)。这是 LLM（尤其是由于从头开始训练模型成本过高）的常见用途。作者测试的是，如果这个微调数据集是由另一个微调模型生成的，会发生什么。作者从一个 HuggingFace 模型开始，使用 wikitext2 数据集对其进行微调，在测试集上评估它，然后使用它生成数据，从而生成一个人工数据集。然后，该模型在人工数据集上迭代训练。

![图片来源[7]，许可：此处](../Images/9777b951265acb12d1d6db1fb50ae03e.png)

图片来源[7]，许可：[此处](https://creativecommons.org/licenses/by/4.0/)

通过对模型进行五次迭代训练，可以看到模型逐渐降低其性能。逐渐地，在生成的例子中出现了长尾，这是由其他模型生成的例子引入的错误产生的。

![图片来源[7]，许可：此处](../Images/8eb97749028948cf93dc3e154d5e50af.png)

图片来源[7]，许可：[此处](https://creativecommons.org/licenses/by/4.0/)

作者指出，通过保留原始数据集的一定比例的数据，这种退化可以减少。在生成数据上训练的模型可以学习一些原始任务，但错误更大（如通过增加困惑度所指示的）。对于作者来说，模型开始崩溃，因为低困惑度的样本在代际积累（因此产生累积效应）。继续进行循环，这种效应最终会导致模型的彻底崩溃。

![图片来源[7]，许可：此处](../Images/b229f07a5b72e3d4c46fc15c02573dba.png)

图片来源[7]，许可：[此处](https://creativecommons.org/licenses/by/4.0/)

在检查过程中，模型开始生成那些原始模型更有可能产生的例子。这一效应与事实一致，即在训练过程中，如果知识不重复（从那些较少见的知识开始），模型会失去一些知识。一旦模型看到某个例子，该例子的知识就会最大化，但随后这种知识就会逐渐消失[10]。因此，继续训练模型开始首先失去较少见的知识，并只产生最大似然度的例子。

![图片来源：[10]](../Images/ac43766e0e597e2d41abc5e0952c9a83.png)

图片来源：[10]

> [**《LLM 学生手册：掌握学习和保留知识的艺术》](https://levelup.gitconnected.com/an-llm-students-handbook-mastering-the-art-of-learning-and-retaining-knowledge-d5a59108968a)

当模型在数据集中使用 AI 生成的内容进行训练时，它学会只生成已知的概念、短语和语气。同时，它忘记了在数据集中较少见的思想和概念。这最终导致模型崩溃。

> 模型崩溃对未来大型语言模型（LLMs）意味着什么？
> 
> 对语言模型进行长期毒化攻击并不新鲜。例如，我们看到了点击、内容和网络水军农场（一种人类“语言模型”）的创建，其任务是误导社交网络和搜索算法。[来源](https://www.nature.com/articles/s41586-024-07566-y)

目前，这种内容的创建主要影响了搜索引擎。大部分内容都是生成以在搜索引擎中排名靠前并实现广告收益。谷歌试图通过在其算法中将这些网站的权重降低来限制这种现象。但这并没有解决问题，因为人们发现了新的方法来规避这些对策。

通常，用于训练 LLMs 的数据集是自动获得的，其中生成的大量数据也可能来自信誉良好的网站。这意味着在未来，这些数据可能会以大量进入训练集。模型崩溃不仅影响性能，还影响算法的公平性。模型会迅速忘记代表性不足的知识（甚至在看到对性能的明显影响之前），这意味着对少数族裔和边缘化群体的影响。

水印不是解决方案。首先，水印可以被移除（如生成的图像所示）。其次，检测生成文本的模型并不那么准确，容易被欺骗。第三，公司不会分享有关其水印的信息（以免帮助竞争对手训练模型）。最后，使用开源模型，大量生成的文本根本不会有水印。

![移除不可见水印。图片来源：[11]](../Images/5f6757c3aec5f0278ee15ad35dca2737.png)

移除不可见水印。图片来源：[11]

现在正在训练模型或在大规模生成文本之前保存数据的公司比竞争对手有优势。一般来说，数据质量至关重要，拥有由真实人类生成的数据将是对其所有者的一项巨大资产。或者，需要协调一致的努力来识别文本的来源。

### 你对此有什么看法？请在评论中告诉我

* * *

## 如果你觉得这个内容很有趣：

*你可以查看我的其他文章，你还可以在**[LinkedIn](https://www.linkedin.com/in/salvatore-raieli/)**上联系或找到我。查看包含每周更新的机器学习（ML）和人工智能（AI）新闻的**[这个仓库](https://github.com/SalvatoreRa/ML-news-of-the-week)**。**我开放合作和项目**，你可以在 LinkedIn 上联系我。你还可以[免费订阅](https://salvatore-raieli.medium.com/subscribe)以获取我发布新故事的提醒。*

> [**每当 Salvatore Raieli 发布时，都会收到电子邮件通知。**](https://salvatore-raieli.medium.com/subscribe)

*以下是我 GitHub 仓库的链接，我在那里收集与机器学习、人工智能等相关代码和资源。*

> [**GitHub – SalvatoreRa/tutorial: 机器学习、人工智能、数据科学等教程**](https://github.com/SalvatoreRa/tutorial)

*或者你可能对我的最近一篇文章感兴趣：*

> [**超越人类反馈：如何教导一个友好的 AI 学生**](https://levelup.gitconnected.com/beyond-human-feedback-how-to-teach-a-genial-ai-student-62140cbb58fc)
> 
> [**扩展语言，扩展思维：LLM 缩放中的词汇量大小**](https://levelup.gitconnected.com/expanding-language-expanding-thought-vocabulary-size-in-llm-scaling-82dc98235b49)
> 
> [**过去时态：使用过去时请求破解 LLM**](https://levelup.gitconnected.com/past-imperfect-jailbreaking-llms-with-past-tense-requests-0e35c1407a12)
> 
> [**图机器学习：Python iGraph 简介**](https://ai.gopubby.com/graph-ml-introduction-to-python-igraph-88707258702)

## 参考文献列表

这里是我撰写本文时参考的主要参考文献列表，仅列出了文章的作者名。

1.  Thompson, 2024, 网络上大量内容是机器翻译的：多向并行性的见解，[链接](https://arxiv.org/abs/2401.05749)

1.  Kaplan, 2020, 神经语言模型的缩放定律，[链接](https://arxiv.org/abs/2001.08361)

1.  Villalobos, 2024, 我们会耗尽数据吗？基于人类生成数据的 LLM 缩放限制，[链接]

1.  Wired, 2024, 学生可能正在使用 AI 撰写数百万篇论文，[链接](https://www.wired.com/story/student-papers-generative-ai-turnitin/)

1.  Akram, 2023, AI 生成文本检测工具的实证研究，[链接](https://arxiv.org/pdf/2310.01423)

1.  Lu, 2023，大型语言模型可以被引导以规避 AI 生成文本检测，[链接](https://arxiv.org/abs/2305.10847)

1.  Shumailov, 2024, 当在递归生成数据上训练时，AI 模型会崩溃，[链接](https://www.nature.com/articles/s41586-024-07566-y)

1.  Martinez, 2023, 结合生成式人工智能（AI）和互联网：走向进化还是退化？[链接](https://arxiv.org/abs/2303.01255)

1.  Gertgrasser, 2024，模型崩溃是不可避免的吗？通过积累真实和合成数据打破递归诅咒，[链接](https://arxiv.org/pdf/2404.01413v2)

1.  Chang, 2024, 大型语言模型在预训练期间是如何获取事实知识的？[链接](https://arxiv.org/pdf/2406.11813)

1.  Zhao, 2023, 使用生成式 AI 可以证明地移除不可见图像水印，[链接](https://arxiv.org/pdf/2306.01953)
