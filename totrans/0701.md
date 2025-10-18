# LLM 的性能是否由它们的遗传代码预先决定？

> 原文：[`towardsdatascience.com/is-llm-performance-predetermined-by-their-genetic-code-74e7bb080dab`](https://towardsdatascience.com/is-llm-performance-predetermined-by-their-genetic-code-74e7bb080dab)

### |LLM|AI|遗传学|

![作者使用 AI 生成的图像](img/61977c545a841aa676f1cbc69065926a.png)

作者使用 AI 生成的图像

> 我对遗传学是数字化的想法着迷。基因是一长串编码字母的序列，就像计算机信息一样。现代生物学正变得越来越像信息技术的一个分支。 – 理查德·道金斯

今天有很多[大型语言模型](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=Large%20Language%20Models)（LLMs），仅[Hugging Face Hub](https://huggingface.co/docs/hub/en/index)上每天就有数百个发布。这既证明了社区的兴趣，也证明了语言模型的成功。另一方面，尽管有这种兴趣，但大多数这些模型都没有经过基准测试，细节很少（缺乏透明度）。

> [**对 Transformer 的挽歌？**](https://towardsdatascience.com/a-requiem-for-the-transformer-297e6f14e189)
> 
> [**大型语言模型有多透明？**](https://pub.towardsai.net/how-transparent-are-large-language-models-71dbb128a61c)

使用了各种基准来跟踪模型的性能，每个基准都专注于要测量的不同技能。这使得监控和比较模型变得复杂。此外，许多模型特定于某个特定领域，从而增加了严格比较的复杂性。能够全面了解模型的能力是一个计算成本高且耗时的过程。如果需要评估多个模型，这个过程会更加复杂。

![Chang, 2023, 这里](img/fa30845ce7c77e5fca85c4f4ff671806.png)

Chang, 2023, [这里](https://arxiv.org/pdf/2307.03109)

**事实是，大多数模型并非从头开始训练，而是以前模型的衍生品。** 从一个初始模型（例如，[Mistral 7B](https://mistral.ai/news/announcing-mistral-7b/) 和 [LLaMA](https://llama.meta.com/))开始，通常通过微调或某种其他修改，我们可以有无穷多的变体。比喻地说，这个过程可以看作是一个进化过程，因此可以研究模型的功能，并使用从遗传学借用的概念来推导模型。

有像[系统发育树](https://en.wikipedia.org/wiki/Phylogenetic_tree)这样的工具（旨在重建物种之间的进化关系），但也已被用于其他领域。例如，这些树被用来重建流行故事、语言或其他人类概念或结构之间的关系（Atkinson, 2008, d’Huy, 2013）。

![语言系统进化树. Draganov, 2024, 这里](img/b8eeb5c260e0afed032713002e6e507a.png)

语言系统发育树。Draganov, 2024, [这里](https://arxiv.org/pdf/2404.00500v1)

> 如何将群体遗传学应用于大型语言模型（LLMs）？

在系统发育树中，我们估计两个种群中两个[遗传等位基因](https://www.genome.gov/genetics-glossary/Allele)（两个 DNA 序列）分布的概率。然后考虑种群中的一组等位基因，创建一个相似性矩阵，并计算两种物种之间的相似性。

![Yax, 2024, 这里](img/d778e405547503a4643d5cba84f22943.png)

Yax, 2024, [这里](https://arxiv.org/pdf/2404.04671)

> 因此，生成的文本可以被视为一条 DNA 链，由 LLM 定义的概率分布下，在上下文（基因）中采样的标记（等位基因）组成。（[来源](https://arxiv.org/pdf/2404.04671)）

**因此，你可以选择“特定基因”（这将作为提示）然后估计不同物种（我们的 LLMs）共享相同等位基因（标记）的概率。**然后我们估计在特定提示下产生的标记，并计算两个 LLMs 产生相同标记的概率。我们对多个 LLMs 进行相同的相似性计算，并可以创建我们的基因树。

![Yax, 2024, 这里](img/08ffe396128290b5461dc28d97e1a1cb.png)

Yax, 2024, [这里](https://arxiv.org/pdf/2404.04671)

受生物学启发，选择在物种间不太相似但也不太相似的基因（在前一种情况下所有物种都将不同，在后一种情况下所有物种都太相似）是有益的。在 LLMs 的情况下，这意味着找到在模式之间完成度存在差异的提示。你可以使用基准测试中的提示，因为理论上模型不应该在这些基准测试上训练（因此不会记住答案）。

![Yax, 2024, 这里](img/5bb411afbfcab141283444c76d90352c.png)

Yax, 2024, [这里](https://arxiv.org/pdf/2404.04671)

我们还应该选择生成的第一个标记之外的更多标记，因为在问答中，模型倾向于在分化之前给出统一的答案。例如，“法国总统是”，所有模型都会继续以“Macron”作为第一个标记。

一个有趣的观点是，系统发育树通常显示一个物种形成事件：从共同的已灭绝祖先中产生了两个物种。对于 LLMs 来说，共同祖先并没有灭绝。例如，Mistral 7B 是几个模型的祖先，但仍在使用中（因此没有灭绝）。这导致在系统发育表示中出现问题。当这种关系已知时，显然更容易最好地表示树的起源和距离。

![Yax, 2024, 这里](img/b2e3197e2470b6fc519149e3a47bc33c.png)

Yax, 2024, [这里](https://arxiv.org/pdf/2404.04671)

对于闭源模型，情况变得更加复杂，因为我们对它们之间的关系了解更少。此外，在提示中存在隐藏的信息，这些信息会改变消息的完成方式。[这里](https://arxiv.org/pdf/2404.04671) 就有这种隐藏信息。由于我们无法知道提示中这部分隐藏的内容，因此引入了偏差。[在本研究中](https://arxiv.org/pdf/2404.04671)（Yax，2024，这里），他们涉及了 111 个开放获取模型（参数从 70M 到 176B）和 45 个闭源大型语言模型。

![Yax, 2024, 这里](img/91f02538ba02ced272532f4cdc2eb82f.png)

Yax，2024，[这里](https://arxiv.org/pdf/2404.04671)

结果引人入胜，因为你可以清楚地看到 LLaMa 聚类，它们与其他家族分离。同样，可以识别出与社区广泛使用的其他模型相关的聚类：Mistral、[Qwen](https://huggingface.co/Qwen/Qwen-7B)、[Bloom](https://en.wikipedia.org/wiki/BLOOM_(language_model))。[Falcon](https://falconllm.tii.ae/falcon-models.html)、[OPT](https://arxiv.org/abs/2205.01068)、[Pythia](https://github.com/EleutherAI/pythia) 和 [GPT-3](https://openai.com/blog/gpt-3-apps/) 似乎混合在一起，可能是因为它们在类似的[Common Crawl 数据集](https://commoncrawl.org/)版本上进行了训练。

另一个有趣的因素是，距离也是改进的指示。例如，[PaLM](https://en.wikipedia.org/wiki/PaLM) 和 [Gemini](https://deepmind.google/technologies/gemini/) 在同一分支上，但一个比另一个更远，这种在 LLM 背景下的距离可以被视为模型改进的指示。

这两个模型之间的差异在功能上也是存在的，在本研究中（Yax，2024），他们展示了你可以使用这种距离来预测一系列基准测试中的模型分数：

> 我们随后研究了遗传距离指标是否可以用来预测语言模型的能力。为此，我们使用了 Huggingface 公开 LLM 排行榜的基准分数。结果表明，预测与模型的实际分数相关联。[来源](https://arxiv.org/pdf/2404.04671)

![Yax, 2024，这里](img/7d8eb0f09b9b68ea23bdd38d9ffb5af0.png)

Yax，2024，[这里](https://arxiv.org/pdf/2404.04671)

> 通过利用遗传距离矩阵，可以稳健地追踪模型随时间的关系和演变。这在构建的树状图中尤为明显，其中清晰的聚类与不同的 LLM 家族相对应，提供了它们进化轨迹或至少训练相似性的视觉表示。[来源](https://arxiv.org/pdf/2404.04671)

能够绘制出模型的系统发育树的想法很吸引人。在许多调查（杨 2023 年，赵 2023 年）中，这些树是通过手工绘制的，因为这些推导关系是清晰的。能够生成相似性矩阵并重建这些树，展示了我们如何维持一个可追踪的功能进化。另一方面，微调一个模型会改变原始模型的表现，但不会消除其联系，这在系统发育树中是可见的。

![调查中 LLM 树的示例。杨，2023 年，此处](img/572ac8c29f6fd02a06675a8552775199.png)

调查中 LLM 树的示例。杨，2023 年，[此处](https://arxiv.org/pdf/2304.13712.pdf)

重建模型与其适应模型之间的关系是困难的，尤其是在没有关于训练数据集或使用了什么方法的信息时。然而，这种关系仍然存在，我们也可以可视化它们的进化轨迹或至少它们的训练相似性。这不仅适用于开源模型，也适用于闭源模型。

这使得研究社区能够研究各种模型之间的关系。通过研究不同方法和数据集如何改变模型之间的遗传关系，也可以提出一些有趣的问题。例如，研究像[知识蒸馏](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20knowledge%20distillation%3F)这样的技术是否能让两个模型（教师和学生）的轨迹更接近，可能也会很有趣。

> 观察到在遗传距离矩阵上训练的逻辑回归可以准确预测基准准确率，有可能以非常计算高效的方式加速对新 LLM 能力评估的评估。[来源](https://arxiv.org/pdf/2404.04671)

遗传突变的效应是表型的变化（物种的物理外观和行为）。如果我们保持这个隐喻，LLM 的“DNA”中的变化应该会导致行为和性能的变化。在某种程度上，LLM 中的突变会经历一个进化过程，因为通过使用梯度下降，我们将对参数提供选择压力。这种压力旨在保留那些增加模型在特定任务上性能的变化（我们可以将其视为在资源有限的环境中自然选择）。当然，模型中的这些变化具有功能意义，并且与它在某些任务上的性能存在一定的相关性。尽管这是一个有趣的视角，但可能还早于能够从模型与其遗传距离预测其性能。

最近，有几篇文章（Templeton，2024，Gao，2024）关于 LLM 的解释已经发表，讨论了可以提取的潜在概念。讨论这些概念在微调过程中的演变，以及这种内部表示如何演变和从原始模型中分化出来，也将是有趣的。

> [**清澈的水：LLM 在表面下的思考**](https://levelup.gitconnected.com/clear-waters-what-an-llm-thinks-under-the-surface-9b21206e31dc)

最后，另一个有趣的视角是想象在模型上进行基因工程。拥有追踪模型之间这些差异并将它们与功能特性连接起来的工具，也可能是一种在不进行微调的情况下对模型进行工程的方法。在基因工程中，我们剪切/粘贴 DNA 序列以改变其行为。对于 LLM，我们可以通过调整层和适配器来修改同一家族的 LLM。

### 你对这个问题有什么看法？你认为遗传学如何影响 LLM？

* * *

## 如果你觉得这个话题很有趣：

你可以查找我的其他文章，你还可以在**[LinkedIn](https://www.linkedin.com/in/salvatore-raieli/)**上联系或找到我。查看包含每周更新的机器学习与人工智能新闻的**[这个仓库](https://github.com/SalvatoreRa/ML-news-of-the-week)**。我愿意接受合作和项目，你可以在 LinkedIn 上联系我。你还可以免费[订阅](https://salvatore-raieli.medium.com/subscribe)以获取我发布新故事的通知。

> [**每当 Salvatore Raieli 发布时，都会收到电子邮件。**](https://salvatore-raieli.medium.com/subscribe)

*这是我的 GitHub 仓库的链接，我在那里收集与机器学习、人工智能等相关代码和许多资源。*

> [**GitHub – SalvatoreRa/tutorial：关于机器学习、人工智能、数据科学等的教程**](https://github.com/SalvatoreRa/tutorial)

*或者你可能对我的最近的文章感兴趣：*

> [**PlanRAG：规划以获得更好的决策**](https://levelup.gitconnected.com/planrag-plan-your-way-to-better-decisions-9e992f08e5e6)
> 
> [**金鱼 LLM：在数据中游动而不需要记忆**](https://levelup.gitconnected.com/the-goldfish-llm-swimming-through-data-without-memorizing-it-5903e9bd90eb)
> 
> [**超越 AlphaFold：LLM 在医学中的未来**](https://towardsdatascience.com/beyond-alphafold-the-future-of-llm-in-medicine-42c10e302183)
> 
> [**长上下文 LLM 真的革命性吗？**](https://ai.plainenglish.io/are-long-context-llms-truly-revolutionary-a21e04ad701b)

## 参考文献

这里是我撰写这篇文章时参考的主要参考文献列表，仅引用了文章的第一作者名。

1.  Yax，2024，PhyloLM：推断大型语言模型的系统发育和预测其在基准测试中的性能，[链接](https://arxiv.org/abs/2404.04671)

1.  Chang, 2023, A Survey on Evaluation of Large Language Models, [链接](https://arxiv.org/abs/2307.03109)

1.  德拉戈诺夫，2024，词嵌入的形状：通过拓扑数据分析识别语言系统演化，[链接](https://arxiv.org/html/2404.00500v1)

1.  特梅尔顿，2024，金门克劳德，[链接](https://www.anthropic.com/news/golden-gate-claude)

1.  高，2024，从 GPT-4 中提取概念，[链接](https://openai.com/index/extracting-concepts-from-gpt-4/)

1.  赵某，2023，大型语言模型综述，[链接](https://arxiv.org/abs/2303.18223)

1.  d’Huy，2013，史前故事的系统发育重建，[链接](https://www.researchgate.net/publication/271767494_Polyphemus_Aa_Th_1137_A_phylogenetic_reconstruction_of_a_prehistoric_tale)

1.  阿特金森，2008，语言在爆发中进化，[链接](https://www.science.org/doi/10.1126/science.1149683)
