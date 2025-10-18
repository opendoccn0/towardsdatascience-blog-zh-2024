# 简短而精炼：通过约束思维链提高 LLM 性能

> 原文：[`towardsdatascience.com/short-and-sweet-enhancing-llm-performance-with-constrained-chain-of-thought-c4479361d995`](https://towardsdatascience.com/short-and-sweet-enhancing-llm-performance-with-constrained-chain-of-thought-c4479361d995)

### |LLM|提示工程|COT|推理|

![由作者使用 AI 创建的图片](img/a0a1b8006cb32f5390942d6b1f5878a7.png)

由作者使用 AI 创建的图片

> 简洁是雄辩的巨大魅力。 —— 马库斯·图利乌斯·西塞罗
> 
> 简洁和精炼是纠正的父母。 —— 何塞亚·鲍洛

[大型语言模型（LLMs）](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=Large%20Language%20Models,-What%20is%20a) 在推理领域显示出有趣的能力。随着它们的使用，一个新的应用领域出现了：[提示工程](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20a%20prompt%3F%20What%20is%20prompt%20engineering%3F)。实际上，与这些模型的交互是通过使用提示来进行的，因此已经开发出了一些技术来提高 LLMs 的这些能力。

> [**利用上下文学习在大型语言模型中提升提示工程**](https://pub.towardsai.net/prompt-engineering-to-leverage-in-context-learning-in-large-language-models-72296e1f09c3)

最引人入胜的技术之一是[思维链（CoT）提示](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20Chain%2Dof%2DThought%20(CoT)%3F); 这种技术提高了推理问题的正确性，并解释了模型如何得出解决方案（或它犯了什么推理错误）。CoT 是一种技术，其中模型被提示通过中间步骤得出解决方案（而不是生成解决方案）

![图片来源：[1]](../Images/9354213e35e788d656b2e80b7557b604.png)

图片来源：[1]

> [**多模态思维链：在多模态世界中解决问题**](https://towardsdatascience.com/multimodal-chain-of-thought-solving-problems-in-a-multimodal-world-961a8ab9d0fa)

这种技术引人入胜[2–3]，因为它在零样本设置下也能工作。只需强迫模型逐步推理（在提示中简单添加“让我们一步步思考”）就能显著提高推理问题的结果。

当然，这种技术也有其缺点：模型产生的输出很长，并且系统延迟（完成响应所需的时间）有所增加。这源于模型的自回归性质，它一次解码一个单词。当模型需要与用户交互时，这种额外的[计算成本](https://sunyan.substack.com/p/the-economics-of-large-language-models)和时间延迟是不理想的。

> [**对 Transformer 的挽歌？**](https://towardsdatascience.com/a-requiem-for-the-transformer-297e6f14e189)
> 
> 是否所有这些推理步骤都是必要的？能否强制模型的冗余？

**正如您所看到的，今天的模型变得越来越冗长**。过去答案通常很短，而新的 LLM 则被用来创建越来越长的输出。这在一定程度上是一种可取的行为，因为理论上，这些响应总是更完整，更好地剖析问题主题。另一方面，响应往往过于冗长（尤其是在需要简短答案的问题中）。对于用户来说，过长的答案可能会令人沮丧，尤其是在多轮问答设置中。此外，较长的响应并不总是更好的。它们往往充满了离题、无关细节，以及更大的[幻觉](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20does%20it%20mean%20LLM%27s%20hallucination%3F)风险。

其中一个问题是，没有评估指标考虑到输出的简洁性，也没有对避免过度冗长的推理链进行惩罚。直观地说，推理链越长，其中某个中间步骤出现错误的风险就越大。错误的中间步骤可能对 LLM 来说很难纠正（再次是因为其自回归性质）。

> LLM 响应的长度取决于什么？

**有几个因素导致了生成响应的长度**。主要因素包括：提出的问题、架构、大小、预处理和后处理步骤、提示工程技术，以及[在提示中添加上下文](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20Retrieval%20Augmented%20Generation%20(RAG)%3F)。

如易想，随着生成的标记数量增加，生成时间也会增加。此外，模型的大小越大，生成相同响应所需的时间就越长（一个 70B 参数的模型生成相同数量的标记所需的时间会比一个 7B 参数的模型长）。

![三种 LLM 的响应时间和输出长度之间的关系，使用来自不同数据集的少量样本。图片来源：[4]](../Images/272759435eb0040c89292c0032d9039d.png)

三种 LLM 的响应时间和输出长度之间的关系，使用来自不同数据集的少量样本。图片来源：[4]

**CoT 增加了模型的生成时间，因为中间推理步骤也必须生成**。因此，更多的标记意味着每个响应的生成时间更长。

![分析 CoT 对 Falcon-40b 效率的影响。图片来源：[4]](../Images/c3e3d1c04337f6011f65b29b2e040224.png)

分析 CoT 对 Falcon-40b 效率的影响。图片来源：[4]

到目前为止，大多数研究都忽略了效率，而专注于准确性，所以我们没有考虑到效率的指标。在这项研究[4]中，他们提出了三个指标来评估模型在准确性和简洁性方面的能力：

+   **硬 k 简洁准确度**。它衡量的是正确且不超过一定长度 k 的输出所占的比例。

+   **软 k 简洁准确度**。与之前类似，但惩罚超过一定长度的正确答案。

+   **一致简洁准确度**。对先前指标的一般化，考虑了所有输出的长度变化。

现在我们有了一种同时衡量准确性和简洁性的方法，我们可以尝试在用 CoT 时限制 LLM 中的推理步骤。这篇论文[4]的作者提出在 CoT 中明确这一要求，迫使模型压缩其推理。因此，这是一个添加了短语“*并且将答案长度限制为 n 个单词*”（其中 n 是期望的单词数）的 ZeroShot-COT 提示。

![CoT 和约束思维链（CCoT）提示的一个示例。图片来源：[4]](../Images/a9dd26b5a2f906a663a695c9b63a7abb.png)

CoT 和约束思维链（CCoT）提示的一个示例。图片来源：[4]

一旦你有一个迫使模型更简洁地回答的提示，你可能想知道这会不会影响模型的准确性。在研究中，他们分析了 5 个预训练模型([Vicuna-13B](https://lmsys.org/blog/2023-03-30-vicuna/), [Falcon 7B](https://falconllm.tii.ae/falcon-models.html) 和 40B, [Llama2 7B](https://huggingface.co/meta-llama/Llama-2-7b) 和 70B)。然后他们在[GSM8K 基准](https://paperswithcode.com/sota/arithmetic-reasoning-on-gsm8k)数据集（关于推理问题最广泛使用的数据库）上测试它们，并尝试不同的 n 值（15, 30, 45, 60, 100）。

结果表明，强制减少标记数显著降低了生成时间（这当然是预期的，因为模型产生的输出标记远少）。如果模型是错误的（我们只会得到一个快速但错误的答案），这个结果将没有意义。**令人惊讶的是，对于 Llama2–70B 和 Vicuna-13B 这样的模型，添加长度约束提高了准确性**（这与 Falcon 7B 和 40B 的情况不同）

![五个 LLM 在 GSM8K 测试数据集上的生成时间（a）和准确度（b）。图片来源：[4]](../Images/bb5f3ad893ef45efe9281b311dc66bb7.png)

五个 LLM 在 GSM8K 测试数据集上的生成时间（a）和准确度（b）。图片来源：[4]

对于作者来说，这种可变性取决于模型固有的因素，如大小和它们的训练。较小的模型似乎从这种方法中受益更少（实际上表现更差）。此外，受益最大的 Llama2–70B 已经在巨大的、更多样化的数据集上进行了训练。此外，它从一个更高的推理基线开始。

这是 Llama2–70B 对数学问题的一个响应示例。在这种情况下，我们可以观察到基本响应，包括 CoT 或不同的约束。它如何设法在只有很少的 token 可用于生成正确答案的情况下，以及它的推理中间步骤，这是很有趣的。

![图片来源：[4]](../Images/90673e7a2cbb3b5820674da2219c115e.png)

图片来源：[4]

分析模型输出长度的分布显示了一些有趣的结果。红色线是中位数，而蓝色线是根据假设的长度约束，LLMs 应该达到的 token 数量。没有长度约束时，模型会产生更长的响应，但同时，模型并没有达到这个约束（中位数超过了蓝色线）。

![图片来源：[4]](../Images/521027cd27b11a158b36ba6cedd27e16.png)

图片来源：[4]

之前我们定义了三个指标来评估我们的模型，这两个指标既考虑了准确性，也考虑了简洁性。通过评估 Hard-k 简洁准确度，准确性会降低。如果我们选择的 k 值过低（即超过这个数量的单词，即使答案正确也会被认为是错误的），即使使用约束的 CoT，我们也会得到较低的结果（这主要是因为模型在部分上没有达到期望的长度）。对于合理的 k 值，我们发现使用新提出的 CoT 的答案既更准确又更简洁。

![图片来源：[4]](../Images/3bebe607fe5ef5343e8935a4833dc2d5.png)

图片来源：[4]

当我们查看软简洁准确度（SCA）时，这些结果得到了证实。在这种情况下，α的值代表接受超过期望限制 k 的答案的容忍度。换句话说，如果我们接受或拒绝一个即使超过一定字数限制的正确答案。这些结果表明，即使在约束的 CoT 下，一些正确答案的长度也超出了某个范围。也可能是一些答案仍然需要更多的推理步骤来回答，并且不能压缩到某个阈值以下。或者，由于它们的冗长性质，模型难以达到严格的限制。

![图片来源：[4]](../Images/0d25fa4bb7f20a6a660054092f47ffe6.png)

图片来源：[4]

相反，一致简洁准确度衡量平均长度是否一致，从而判断它们是否在平均意义上满足约束。值得注意的是，具有增加长度约束的模型在生成输出长度的自由度更大（并且利用了这种自由度）。

![图片来源：[4]](../Images/8c432d0206dca303d7c26c86d5630329.png)

图片来源：[4]

正如本文所看到的，大型语言模型（LLM）天生健谈，往往会产生不必要的长篇大论。一方面，现代 LLM 能够写出更丰富、更完整的答案；另一方面，感兴趣的答案却隐藏在无用的细节中，你必须等到生成完成，而且存在相当大的延迟。推理链对于解决数学问题或当你有一个具有代理的系统时非常有用。由于自回归的特性，这些链可以非常长，LLM 无法纠正错误的中间结果。此外，LLM 也可能陷入推理链的一个生成阶段（例如，使用 ReAct 提示和代理）。因此，强迫模型遵循一定的长度具有一定的吸引力。

将 CoT（Chain of Thought）强制限制在一定的输出长度[4]不仅不会减少推理能力，似乎还对某些模型提高了性能。这并不完全清楚为什么会发生这种情况（一个机制研究将很有趣），以及为什么它在大模型上表现更好。另一方面，研究是否存在与幻觉的联系（生成的标记越多，风险当然越大）将很有趣。

### 您怎么看？您想尝试一个受限的 CoT 提示吗？请在评论中告诉我。

* * *

## 如果您觉得这篇文章很有趣：

您可以查找我的其他文章，您也可以在**[LinkedIn](https://www.linkedin.com/in/salvatore-raieli/)**上与我联系或找到我。请查看包含每周更新的机器学习（ML）和人工智能（AI）新闻的**[此存储库](https://github.com/SalvatoreRa/ML-news-of-the-week)**。**我开放合作和项目**，您可以在 LinkedIn 上联系我。您还可以免费**订阅**以获取我发布新故事的提醒。

> [**每当 Salvatore Raieli 发布时，获取电子邮件通知**](https://salvatore-raieli.medium.com/subscribe)

*以下是到我的 GitHub 存储库的链接，我在那里收集与机器学习、人工智能等相关代码和许多资源。*

> [**GitHub – SalvatoreRa/tutorial: 有关机器学习、人工智能、数据科学等教程**](https://github.com/SalvatoreRa/tutorial)

*或者您可能对我的最近的文章感兴趣：*

> [**AI 幻觉：记忆能提供答案吗？**](https://towardsdatascience.com/ai-hallucinations-can-memory-hold-the-answer-5d19fd157356)
> 
> [**生成式 AI 会导致 AI 崩溃吗？**](https://towardsdatascience.com/can-generative-ai-lead-to-ai-collapse-481966259d23)
> 
> [**扩展语言，扩展思维：LLM 扩展中的词汇量大小**](https://levelup.gitconnected.com/expanding-language-expanding-thought-vocabulary-size-in-llm-scaling-82dc98235b49)
> 
> [**超越人类反馈：如何教授友好的 AI 学生**](https://levelup.gitconnected.com/beyond-human-feedback-how-to-teach-a-genial-ai-student-62140cbb58fc)

## 参考文献

这里是撰写本文时我参考的主要参考文献列表，仅引用了文章的第一作者姓名。

1.  Wei, 2022, 思维链提示在大型语言模型中引发推理，[链接](https://arxiv.org/abs/2201.11903)

1.  Fu, 2023, 思维链中心：持续努力衡量大型语言模型的推理性能，[链接](https://arxiv.org/abs/2305.17306)

1.  Kojima, 2023, 大型语言模型是零样本推理者，[链接](https://arxiv.org/abs/2205.11916)

1.  Nayab, 2024, 简洁思考：输出长度对 LLM 推理和成本的影响，[链接](https://arxiv.org/abs/2407.19825)
