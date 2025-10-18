# 天才综合征：模式识别等同于智能吗？

> 原文：[`towardsdatascience.com/the-savant-syndrome-is-pattern-recognition-equivalent-to-intelligence-242aab928152`](https://towardsdatascience.com/the-savant-syndrome-is-pattern-recognition-equivalent-to-intelligence-242aab928152)

### |LLM|INTELLIGENCE|REASONING|

![由作者使用 DALL-E 生成的图像](img/e8958ca33aefcef8e13d9c07d01b8f8f.png)

由作者使用 DALL-E 生成的图像

> 我几乎从未见过一个能够推理的数学家。 – 柏拉图
> 
> 推理得出结论，但不一定使结论确定，除非心灵通过经验之路发现它。 – 罗杰·培根

[大型语言模型（LLMs）](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#large-language-models:~:text=Large%20Language%20Models,-What%20is%20a) 已展现出非凡的能力，尤其是在自然语言处理（NLP）的经典任务中（如问答）。令人惊讶的是，它们在需要推理的复杂任务（如编码和数学）中也表现出改进。这些能力长期以来一直被认为是人类独有的。因此，声称 LLMs 可以解决需要推理的任务，引发了一场热烈的辩论。

> **大型语言模型（LLMs）真的能推理吗？** 或者它们只是复杂的模式匹配器？

推理能力对于使 AI 系统能够与人类互动，并在关键任务中使用至关重要。推理需要你进行逻辑推理，进行推理，解决问题，并能够从可用信息中做出决策。这些技能对于真正帮助我们进行科学发现、医疗保健、金融和教育等领域的模型也是必需的。

**随着新模型的发布，这场辩论变得更加激烈。** 随着[OpenAI GPT-4o1](https://openai.com/index/introducing-openai-o1-preview/)的发布，人们对训练具有思维链（COT）的模型以提高推理能力产生了浓厚兴趣。经过 COT 训练的 LLMs 的结果导致一些公司宣称，今天的 LLMs 具有推理能力，通用人工智能（AGI）正在变得更近。

今天我们有一个激烈的辩论：一方面，公司和一些研究人员[声称模型具有推理能力](https://aibusiness.com/nlp/chatgpt-update-claims-reasoning-capabilities-industry-reacts)，另一方面，其他人将大型语言模型（LLMs）定义为随机的鹦鹉。

> [**对 Transformer 的挽歌？**](https://towardsdatascience.com/a-requiem-for-the-transformer-297e6f14e189)
> 
> [**OpenAI 的新“推理”AI 模型来了：它们能经受住炒作吗？**](https://levelup.gitconnected.com/openais-new-reasoning-ai-models-arrived-will-they-survive-the-hype-a55c582363b9)

在这篇文章中，我们将专注于尝试回答以下问题：

+   推理意味着什么？

+   LLMs 具有推理能力，还是只是鹦鹉？

+   我们真的以正确的方式衡量推理吗？

## 推理的定义是什么？

[推理](https://en.wikipedia.org/wiki/Reason)是基于可用信息、逻辑和分析得出结论或做出决策的基本认知过程。根据[亚里士多德](https://en.wikipedia.org/wiki/Aristotle)的观点，推理可以分为两种类型：

+   **[演绎推理](https://en.wikipedia.org/wiki/Deductive_reasoning)**：从一般原则推导出具体结论。

+   **[归纳推理](https://en.wikipedia.org/wiki/Inductive_reasoning)**：基于观察的概括。

很长时间以来，人们认为只有人类能够进行推理。今天已经证明，灵长类动物、章鱼和鸟类也表现出基本的推理形式，例如做出决策或解决问题。

通常，推理被认为是解决复杂问题或做出决策的过程。复杂的[问题解决](https://en.wikipedia.org/wiki/Problem_solving)需要识别问题，将其分解为子问题，寻找模式，然后选择最佳解决方案。[决策制定](https://en.wikipedia.org/wiki/Decision-making)同样需要识别问题和模式，并在选择最佳解决方案之前评估替代方案。

这些定义的问题在于它们并不完全清晰。此外，根据这些定义，LLMs 也可以被认为是具有推理能力的。

## LLM 是否能够进行推理？

在衡量推理技能的基准测试中（如[GLUE](https://gluebenchmark.com/)、[SuperGLUE](https://super.gluebenchmark.com/)和[Hellaswag](https://deepgram.com/learn/hellaswag-llm-benchmark-guide)），LLMs 的表现超过了人类。对一些人来说，这意味着 LLMs 可以进行推理并得出逻辑结论。

这些新的推理能力主要归因于两个因素：

+   大型语言模型（LLMs）在所有针对推理的基准测试中都表现出推理能力。

+   随着参数、标记数量和计算预算的增加，出现了新的属性。

+   使用如 CoT（概念图技术）等技术允许模型发挥其潜力。

因此，如果我们想声称 LLMs 无法进行推理，我们必须挑战这些说法。

### LLM 在推理基准测试中的惊人结果

当然，当有人声称 LLMs 不具备推理能力时，即将到来的通用人工智能（AGI）的支持者会回应：“看看[推理基准测试](https://paperswithcode.com/area/reasoning)的结果。”用[鸭子测试](https://en.wikipedia.org/wiki/Duck_test)来比喻：*如果它解决问题的方式像人类，做出决策的方式像人类，在推理基准测试中获胜，那么它很可能像人类一样进行推理。*

其他作者对此结论提出了质疑[1]。虽然从表面上看，模型似乎能够进行复杂的推理，但更深入地观察，它们依赖于概率模式匹配而不是形式推理。

> 强标记偏差表明，模型依赖于输入中的表面模式，而不是真正理解底层推理任务。 – [来源](https://arxiv.org/pdf/2406.11050)

换句话说，这些脆弱的表现表明，当遇到与训练期间所见模式不同的新示例时，[LLMs](https://en.wikipedia.org/wiki/Large_language_model)无法泛化。因此，改变示例中的标记会导致[逻辑谬误](https://en.wikipedia.org/wiki/List_of_fallacies)（因为模型无法再将示例映射到训练中看到的内容）。因此，模型对它们所测试的示例非常敏感且脆弱（这可以解释为什么它们有时似乎表现出出色的推理能力，有时又失败得非常明显）。

通过对示例标记的扰动，这种脆弱性被突出显示，导致大型语言模型（LLM）无法解决问题（因此其“推理”依赖于这些标记并将它们映射到训练集中所见的内容）。这一点通过训练数据中示例频率与测试性能之间的相关性得到证实[8]。

![“图论中的经典“二十五马”问题。顶部两个子图，仅用于说明目的由 GPT-4o 生成 1，通过将“马”这个名字改为“兔子”，与问题的底层逻辑无关来展示这一概念。底部两个子图显示了 GPT-4 和 Claude 的实验结果，其中由于动物名称和数量的扰动，性能显著下降。” - 图片来源：这里](img/f9a4a903269ab8b4d73dfd1c930ce599.png)

"图论中的经典“二十五马”问题。顶部两个子图，仅用于说明目的由 GPT-4o 生成 1，通过将“马”这个名字改为“兔子”，与问题的底层逻辑无关来展示这一概念。底部两个子图显示了 GPT-4 和 Claude 的实验结果，其中由于动物名称和数量的扰动，性能显著下降。" - 图片来源：这里

这种现象被称为**提示敏感性**（对语义上等效于另一个提示的不同响应）[11–12]。这表明，模型对与训练文本更相似的提示响应更好。

它们对噪声也很敏感[2]。事实上，大型语言模型很容易被无关的上下文所分散注意力，这会导致推理性能下降。此外，即使是通过所有那些[提示技术](https://www.promptingguide.ai/techniques)也无法消除噪声效应，这些技术专门用于提高推理能力。这表明，通过噪声扰动的映射会影响模型在记忆中寻找模式的能力。

### 智力是一种涌现属性

对于许多人来说，[智能是一种涌现属性](https://ngsf.in/2021/09/19/intelligence-as-an-emergent-property-in-biological-systems/)。生物系统自然倾向于变得更加复杂并获取新的能力，否则它们将被进化压力淘汰。因此，进化过程导致[越来越智能](https://en.wikipedia.org/wiki/Evolution_of_human_intelligence)或更专业的人类的出现。因此，智能在这种压力下进化。这显然需要资源，所以大脑增长到支持智能的关键水平。对于一些人来说，[损失函数](https://en.wikipedia.org/wiki/Loss_function)在模式训练中充当进化压力。因此，一旦模型拥有了足够的“神经元”，它们就可以发展推理技能（在技术术语中，推理属性随着规模的出现而出现）。

如前所述，这种推理能力的增强归因于规模的增加（无论是参数还是训练标记）。然而，对于几位作者来说，推理能力是一种[涌现属性](https://en.wikipedia.org/wiki/Emergence)，需要达到一定的参数阈值才能出现。然而，后来的研究表明，LLM 中的[涌现属性](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#large-language-models:~:text=What%20does%20it%20mean%20emergent%20properties%3F%20what%20it%20is%20the%20scaling%20law%3F)可能是测量误差，因此，整个理论与推理的涌现[3, 13]有关。

> [**人工智能中的涌现能力：我们是在追逐一个神话吗？**](https://towardsdatascience.com/emergent-abilities-in-ai-are-we-chasing-a-myth-fead754a1bf9)
> 
> [**有时噪音是音乐：有益的噪音如何改善你的 RAG**](https://levelup.gitconnected.com/sometimes-noise-is-music-how-beneficial-noise-can-improve-your-rag-b9d67253500f)

### CoT 并非一切

根据其他作者的观点，LLM 具有推理能力，但需要解锁。因此，[思维链](https://arxiv.org/abs/2201.11903) ([CoT](https://www.promptingguide.ai/techniques/cot)) 提示有助于模型通过中间推理解锁其潜力，从而引导它在算术问题中找到正确答案[4]。几周前，一篇文章质疑了 CoT 的实际益处[5]：

> 在 MMLU 上，从 CoT 获得的总性能提升高达 95%，归因于包含“=”的题目或生成的输出。对于非数学问题，我们没有找到任何特征来指示 CoT 何时会有帮助。 – [来源](https://arxiv.org/pdf/2409.12183)

因此，CoT 最多有助于解决数学问题，但肯定不能帮助解锁 LLM 的推理潜力。尽管如此，CoT 被吹捧为万能药，并被认为是最新一代 LLM 推理能力的基石。[最近一代 LLM 的推理能力](https://openai.com/index/learning-to-reason-with-llms/)。

![“CoT 文献的元分析。在两组结果中，数学和其他类型的符号推理是始终从 CoT 中看到显著改进的领域（红色虚线表示实验中 CoT 的平均改进)” - 图片来源：这里](img/9ef378d1551d6331b80df74472f851d0.png)

"CoT 文献的元分析。在两组结果中，数学和其他类型的符号推理是始终从 CoT 中看到显著改进的领域（红色虚线表示实验中 CoT 的平均改进)" - 图片来源：[这里](https://arxiv.org/pdf/2409.12183)

> [**CoT 或不 CoT：LLM 真的需要思维链吗？**](https://levelup.gitconnected.com/to-cot-or-not-to-cot-do-llms-really-need-chain-of-thought-5a59698c90bb)

这些结果似乎排除了常识推理能力，但这并不排除其他形式的推理。

> LLMs 真的具备数学推理能力吗？

虽然数学推理似乎在 LLM 的推理中是强项，但一些研究表明，LLM 仅仅识别模式。换句话说，它们在寻找模式，但并没有真正理解这些符号。

根据一些作者[6]的说法，LLM 在数学中不具备形式推理能力，因为它们无法制定计划（计划被定义为一系列行动（策略），当执行时，将使智能体从某个初始状态转移到期望的世界状态）。因此，没有这个计划，模型无法解决问题，除非它仅仅映射在训练中看到的模式（https://www.lakera.ai/blog/what-is-in-context-learning）。甚至在某些情况下，是用户无意识地引导 LLM 到达解决方案[7]：

> [Clever Hans 效应](https://simple.wikipedia.org/wiki/Clever_Hans)，其中 LLM 仅仅是生成猜测，而循环中的人类，凭借对正确与错误解决方案的了解，在引导 LLM - 即使他们没有故意这样做。如果有的话，确保准确性的信用和责任完全落在循环中的人类身上。 –[来源](https://arxiv.org/pdf/2403.04121)

![“LLM 声称的推理能力有时是由于循环中人类的无意识的有益迭代提示” - 图片来源：这里](img/15b0a028879cd6b2f287a840a95eebb3.png)

"LLM 声称的推理能力有时是由于循环中人类的无意识的有益迭代提示" - 图片来源：[这里](https://arxiv.org/pdf/2403.04121)

总结到目前为止，LLM 推理的支持者认为，我们观察到今天的行为有几个原因。我们已经展示了，有一些研究显示这些主张是矛盾的。

尽管这些研究声称它们不进行推理，但 LLM 在所有基准测试中都表现出惊人的能力，甚至[通过了对人类来说复杂的测试](https://www.technologyreview.com/2023/08/30/1078670/large-language-models-arent-people-lets-stop-testing-them-like-they-were/)。因此，我们提供的证据似乎更偏向于理论证据，而不是 LLM 解决数学和复杂问题的实验证据。

> 是人类对被 LLM 打败的呐喊，还是有什么地方出了问题？

## 捕捉到正在抄袭的学生

当然，看到 LLM 表现得像博士生一样，这肯定让人感到恼火：

> o1-preview 模型被设计用来处理具有挑战性的任务，通过投入更多时间思考和细化其回答，类似于人们如何处理复杂问题。在测试中，这种方法使模型的表现接近物理学、化学和生物学等领域的博士生水平。 – [来源](https://venturebeat.com/ai/forget-gpt-5-openai-launches-new-ai-model-family-o1-claiming-phd-level-performance/)

除去恼火，问题在于如何衡量这些模型的能力。我们可能没有以正确的方式衡量它们的推理技能，现在是时候使用新的系统了。

这些模型都是在与 [GSM8K](https://paperswithcode.com/dataset/gsm8k)（小学数学 8K）数据集相同的基准上测试的，该数据集提供了复杂的算术问题，但存在[数据泄露](https://en.wikipedia.org/wiki/Leakage_(machine_learning))的风险（考虑到训练 LLM 使用了数十亿个 token，模型可能已经在训练中看到了答案）。此外，它只提供了一个固定问题集上的单一指标，给我们关于 LLM 推理能力的信息很少（有趣的事实，一个 LLM 可以正确回答问题，但明显推理错误）。最后，这个数据集是静态的，不允许我们改变条件。

在这项工作中，他们提出一个新的基准数据集 [GSM-Symbolic](https://machinelearning.apple.com/research/gsm-symbolic) [9]，其中使用符号模板生成不同的问题。这个数据集允许调整问题的难度，并在测试数据集时提供更精细的控制。这个数据集几乎与测试推理所用的数据集相同。问题只是经过修改，使得统计模式匹配变得困难。如果 LLM 具备推理能力，它应该能够轻松解决问题，但如果它无法泛化，它将失败得很惨。

![GSM-Symbolic 模板创建过程的插图。图片来源：此处](img/ce9cdad17e818188081ff24d8352a4d5.png)

GSM-Symbolic 模板创建过程的插图。图片来源：[此处](https://arxiv.org/pdf/2410.05229)

**在测试最先进的 LLMs 时，作者们发现语言模型中没有任何形式推理的证据。** 模型在数值值变化时表现不稳定，并且随着问题复杂性的增加，其能力急剧下降。

举例来说，如果添加到问题中的看似相关的陈述实际上与推理和结论无关，模型很容易被欺骗。相反，模型会考虑这些陈述，并诱导出错误。根据这项研究，模型并不理解数学概念，而是试图将这些陈述转换为操作。作者们认为，这是因为他们的训练数据集中包含了需要转换为数学操作的相关示例。

> 例如，我们观察到的一个常见情况是，模型将关于“折扣”的陈述解释为“乘法”，无论上下文如何。这引发了这样的问题：这些模型是否真正充分理解了数学概念。 – [来源](https://arxiv.org/pdf/2410.05229)

![图片来源：此处](img/cba466eaa9675978bb526b999ff9974c.png)

图片来源：[此处](https://arxiv.org/pdf/2410.05229)

这也是模型试图寻找这些模式的一个迹象，即使它们只是背景噪声。当噪声增加，寻找模式（或将它们一致地映射到解决方案）变得更加困难时，性能会急剧下降 [10]。这也适用于在 CoT（如 [ChatGPT4-O1](https://openai.com/index/introducing-openai-o1-preview/)）上训练的 LLMs。这进一步表明 CoT 并没有真正提高推理能力。

![图片来源：此处](img/a9c0220f4b80b22969c7a8d65a819b30.png)

图片来源：[此处](https://www.arxiv.org/pdf/2409.13373)

## 结束语

在本文中，我们讨论了这场伟大辩论：LLMs 是否能够进行推理？或者至少某种形式的推理？

我们所展示的研究结果并不一致，并表明大型语言模型（LLMs）是复杂的模式匹配机器。总之，这些研究表明：

+   LLMs 使用大量标记进行训练，存在数据污染主要基准的风险。即使模型没有看到数学问题，它可能已经看到了许多类似的例子。

+   考虑到它们庞大的知识和天生的发现模式的能力（归功于[注意力机制](https://en.wikipedia.org/wiki/Attention_(machine_learning))和[上下文学习](http://ai.stanford.edu/blog/understanding-incontext/))，它们能够解决大多数问题。

+   它们对问题变化、标记偏差和噪声的敏感性表明，LLMs 并不具备形式推理的能力。

+   新的研究结果证实，即使使用先进的提示技术，模型仍然容易受到噪声和无关（或可能具有误导性）信息的影响。

+   这些模型能够进行模式匹配，但似乎并不理解任何解决问题的数学概念。

**这些结果并不质疑 LLMs 的有用性，而是批评了 LLMs 具有推理能力的假设**。它们表明，可以将 LLMs 视为具有非凡记忆但无法推理的机器（或迄今为止最复杂的机械鹦鹉）。这并不贬低创造它们所需的技术奇迹，而是赞美人类智慧的奇妙。可能还需要进一步的研究来更好地解释 LLMs 的能力和能够推理的新模型架构。

### 你怎么看？你认为 LLMs 具有推理能力吗？请在评论中告诉我

* * *

## 如果你对此感兴趣：

*你可以查找我的其他文章，你还可以在**[LinkedIn](https://www.linkedin.com/in/salvatore-raieli/)**上与我联系或找到我。请查看**[这个仓库](https://github.com/SalvatoreRa/ML-news-of-the-week)**，其中包含每周更新的 ML & AI 新闻。**我开放合作和项目**，你可以在 LinkedIn 上联系我。你还可以免费[订阅](https://salvatore-raieli.medium.com/subscribe)，以便在发布新故事时收到通知。*

> [**每当 Salvatore Raieli 发布文章时，都会收到电子邮件通知。**](https://salvatore-raieli.medium.com/subscribe)

*以下是我 GitHub 仓库的链接，我在那里收集与机器学习、人工智能等相关代码和资源。*

> [**GitHub – SalvatoreRa/tutorial: 有关机器学习、人工智能、数据科学等教程**](https://github.com/SalvatoreRa/tutorial)

*或者你可能对我的最近的文章感兴趣：*

> [**权力腐败：LLMs 中的等级制度、说服和反社会行为**](https://ai.gopubby.com/power-corrupts-hierarchies-persuasion-and-anti-social-behavior-in-llms-b3c4dd5575cb)
> 
> [**通过超自然之镜：LLMs 是否像人类大脑一样记忆？**](https://towardsdatascience.com/through-the-uncanny-mirror-do-llms-remember-like-the-human-mind-cc9c63677610)
> 
> [**欺骗我：为什么大型语言模型是结构性骗子**](https://levelup.gitconnected.com/lie-to-me-why-large-language-models-are-structural-liars-d94bc14e522b)
> 
> [**永远学习：为什么 AI 难以适应新的挑战**](https://towardsdatascience.com/forever-learning-why-ai-struggles-with-adapting-to-new-challenges-95f514d8e9ab)

## 参考文献

这里是我在撰写本文时参考的主要参考文献列表，仅引用了文章的第一作者。

1.  姜江，2024 年，一瞥标记偏差：大型语言模型尚未成为真正的推理者，[链接](https://arxiv.org/abs/2406.11050)

1.  石，2023 年，大型语言模型容易被无关的上下文所分散，[链接](https://proceedings.mlr.press/v202/shi23a.html)

1.  沙夫，2023 年，大型语言模型的涌现能力是海市蜃楼吗？[链接](https://arxiv.org/pdf/2304.15004)

1.  Wei, 2022, 思维链提示在大型语言模型中引发推理，[链接](https://arxiv.org/abs/2201.11903)

1.  Sprague, 2024, 是否采用 CoT？思维链主要帮助数学和符号推理，[链接](https://arxiv.org/abs/2409.12183)

1.  Valmeekam, 2023, PlanBench：评估大型语言模型在规划和关于变化推理上的可扩展基准

1.  Kambhampati, 2024, 大型语言模型能否推理和规划？[链接](https://arxiv.org/abs/2403.04121)

1.  Razeghi, 2022, 预训练词频对少量样本推理的影响，[链接](https://arxiv.org/abs/2202.07206)

1.  Mirzadeh, 2024, GSM-Symbolic：理解大型语言模型中数学推理的局限性，[链接](https://arxiv.org/abs/2410.05229)

1.  Valmeekam, 2024, LLM 仍然无法规划；LRM 可以吗？对 OpenAI 的 o1 在 PlanBench 上的初步评估，[链接](https://www.arxiv.org/abs/2409.13373)

1.  Lu, 2022, 令人惊叹的有序提示及其获取方法：克服少量样本提示顺序敏感性，[链接](https://aclanthology.org/2022.acl-long.556/)

1.  Zhao, 2021, 使用前校准：提高语言模型少量样本性能，[链接](https://proceedings.mlr.press/v139/zhao21c.html)

1.  Rogers, 2024, 职位：LLM 研究中的关键主张有长长的脚注，[链接](https://openreview.net/forum?id=M2cwkGleRL)
