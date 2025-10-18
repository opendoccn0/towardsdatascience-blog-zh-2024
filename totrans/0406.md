# 探索基础时间序列模型的最新进展

> 原文：[`towardsdatascience.com/exploring-the-latest-advances-in-foundation-time-series-models-3fc8431ab7bd`](https://towardsdatascience.com/exploring-the-latest-advances-in-foundation-time-series-models-3fc8431ab7bd)

![](img/d1f6d1fb948d65d656a419d95d8a9f15.png)

*加入 [AI Horizon Forecast](https://aihorizonforecast.substack.com/subscribe)，一个使复杂 AI 主题变得清晰易懂的博客。*

* * *

基础时间序列模型最近的进展具有里程碑意义。

TimeGPT 是第一个原生基础模型。它在上个月发布，震撼了预测社区。

从那时起，许多其他基础模型也发布了，包括：

+   TimesFM

+   MOIRAI

+   小型时间混合器 (TTM)

+   MOMENT

我们在之前的文章中介绍了这些模型，但它们自最初发布以来已经进行了许多更新。

在这篇文章中，我们将探讨这些更新——包括新的基准和改进的模型变体。

让我们开始吧。

## TimesFM – 谷歌的基础模型 [1]

> **新更新：** 模型权重最近在 Hugging Face 上发布！您可以在 ***[AI 项目文件夹](https://aihorizonforecast.substack.com/p/ai-projects)!*** 找到 TimesFM 的项目教程。

谷歌带着 *TimesFM*，一个 2 亿参数的模型，加入了基础模型的竞赛。

构建大型时间序列模型的问题在于数据稀缺。找到好的、多样化的公开时间序列数据具有挑战性。

幸运的是，*TimesFM* 团队使用 Google Trends 和 WikiPage 观看次数等来源扩展了他们的训练数据集。最终模型在 1000 亿个真实世界时间点上进行预训练。

在架构上，*TimesFM* 是一个基于 Transformer 的模型，它利用规模来执行时间序列预测（**图 1**）：

![图 1：TimesFM 架构概述（来源，作者标注）](img/2c02eeaad8b3dc146142ea44fca7db79.png)

**图 1：** *TimesFM 架构概述 ([来源](https://arxiv.org/pdf/2310.10688.pdf)，作者标注)*

*TimesFM* 的秘诀在于使用 **补丁**（这对语言模型非常有益）与仅解码器风格的 *生成预训练模型*。

但补丁是如何工作的呢？

> 正如文本模型预测下一个单词一样，时间序列基础模型预测下一个时间点序列。

补丁很有帮助——因为它将一段时间点视为一个标记，创建具有局部时间信息的丰富表示。这有助于 *TimesFM* 更有效地捕捉时间动态，从而实现更准确的预测（**图 2**）：

![图 2：使用 TimesFM 进行时间序列预测，具有 30 个数据点的多步预测范围，半小时频率（作者图片）](img/219548384e0e8b21da2504b2223fc3ca.png)

**图 2：** 使用 TimesFM 进行时间序列预测，具有 30 个数据点的多步预测范围，半小时频率（作者图片）

当我第一次撰写关于 *TimesFM* 的文章时，谷歌没有承诺开源模型或其权重。相反，他们表示将在 Vertex AI 上提供他们的模型（可能通过像 Nixtla 为 TimeGPT 做的那样，通过 API 客户端）。

幸运的是，作者发布了单变量情况下的模型权重和推理代码。他们还计划发布带有扩展 API 的新模型变体，以便进行微调。

让我们希望他们也发布预训练数据集。请保持关注！

## **MOIRAI – Salesforce 的基础模型 [2]**

> **新更新**：Salesforce 开源了模型、权重、预训练数据集，并发布了一个新的模型变体！
> 
> 您可以在 ***[AI 项目文件夹](https://aihorizonforecast.substack.com/p/ai-projects)!*** 上找到 MOIRAI 的动手教程。

Salesforce 在与 *TimesFM* 相同的时间发布了 *MOIRAI*。*MOIRAI* 因其独特的 transformer-encoder 架构而脱颖而出——该架构旨在处理时间序列数据的异质性和复杂性。

*MOIRAI* 的关键特性包括：

+   **多补丁层**：*MOIRAI* 通过为每个频率学习不同的补丁大小来适应多个频率。

+   **任何变量的注意力机制**：一种优雅的注意力机制，它尊重每个变量之间的排列方差，并捕捉数据点之间的时序动态。

+   **参数分布的混合**：*MOIRAI* 优化学习分布的混合——而不是假设单个分布。

![图 3：MOIRAI 架构 (来源)](img/4bf3bc42912ca658b622cb527a215f32.png)

**图 3：MOIRAI 架构 ([来源](https://arxiv.org/pdf/2402.02592.pdf))**

与 *TimesFM* 相比，***MOIRAI*** 为时间序列引入了许多新颖的特性。它修改了传统的注意力机制 **(任何变量的注意力机制**)，并考虑了不同的时间序列频率。

然而，*MOIRAI*（以及每个基础模型）的有效性在于预训练数据集。*MOIRAI* 在 *LOTSA* 上进行了预训练，这是一个包含 27 亿个观察值的庞大集合，跨越了九个领域。这个数据集也已被发布。

这个庞大的数据集，加上模型的创新架构，使 *MOIRAI* 成为理想的零样本预测器——能够快速准确地预测未见数据。

**图 4** 和 **图 5** 展示了 **MOIRAI-large** 在日 ahead 能源预测任务上的表现（来自 ***[AI 项目文件夹](https://aihorizonforecast.substack.com/p/ai-projects)*** 的 *MOIRAI* 教程）：

![图 4：MOIRAI 的日 ahead 能源预测(KWhs)，包括预测区间（作者图片）](img/d6b5a74df93f303fb5707e7d039b851a.png)

**图 4**：MOIRAI 的日 ahead 能源预测(KWhs)，包括预测区间（作者图片）

![图 5：MOIRAI-large 在强统计模型上表现更优。统计模型是针对每个时间序列单独训练的，而 MOIRAI 的预测是零样本（没有针对它们进行训练）](img/6a268981d84950a898610305c6dc4bfd.png)

**图 5**：MOIRAI-large 在强统计模型中表现优异。统计模型分别在每个时间序列上进行了训练，而 MOIRAI 的预测是零样本（没有针对它们进行训练）

最后，MOIRAI 的一个优点是其多变量预测能力。我们可以添加过去观察到的协变量或未来的已知输入（例如，假日）。这使得 MOIRAI 成为可以增强外部信息（如交易、能源需求预测等）的时间序列案例的理想选择。

## 小型时间混合器（TTM）——IBM 研究员开发的基础模型[3]

> **新更新**：作者最初开源了一个快速版本，TTM-Q。几个月后，他们更新了论文，描述了具有新功能（例如可解释性）的更好模型变体——他们也将开源这些。
> 
> 您可以在 ***[AI 项目文件夹](https://aihorizonforecast.substack.com/p/ai-projects)!*** 上找到一个 TTM-Q 的实际项目（零样本和微调）。

*TTM* 是一个独特的模型，采用与上述模型不同的方法：

**它不是 Transformer 模型！**

此外，它轻量级且优于其他更大的基础模型。TTM 的主要特性包括：

+   **非 Transformer 架构**：*TTM* 非常快，因为它使用全连接神经网络层——而不是注意力机制。

+   **TSMixer 基础版**：*TTM* 在其架构中利用了 *TSMixer*（IBM 的突破性时间序列模型）。

+   **丰富的输入**：*TTM* 可以处理多变量预测，接受额外的通道、外生变量和已知的未来输入。

+   **快速且强大**：*TTM-quick* 变体在 Monash 数据集的 244M 个样本上进行了预训练，使用 6 个 A100 GPU 在不到 8 小时内完成。

**图 6** 展示了 *TTM* 架构的顶层视图：

![图 6：TTM 架构的顶层视图，左侧（预训练阶段），右侧（微调阶段）(来源)](img/fb936fc75298a5dc7a5eb01d21d32661.png)

**图 6**：*TTM 架构的顶层视图，左侧（预训练阶段），右侧（微调阶段）([来源](https://arxiv.org/pdf/2401.03955))*

有两个阶段，**** 预训练和微调：

**在预训练阶段**，模型仅使用单变量时间序列进行训练——利用历史信息和局部季节性模式。

**在微调阶段**，模型摄取多变量数据并学习它们之间的相互依赖关系——通过启用 *通道混合过程*（**图 6**）。

在微调期间，核心层保持冻结状态——使过程轻量级。模型可以选择通过激活 *外生混合器（***图 7***)* 来使用未来的已知协变量，以获得额外的性能。

![图 7：_TTM-Q 对温度预测任务中 CO2 (mmol/mol) 的预测（图片由作者提供）](img/ddab3030bb136811c8523ab0cb3081e2.png)

**图 7**：_TTM-Q 对温度预测任务中 CO2 (*mmol/mol*) 的预测（图片由作者提供）_

此外，作者创建了具有不同参数大小、上下文长度（**sl**）和 **预测长度**（fl）的新模型变体：

+   **基础-TTM (TTM-*B*)**：1M 参数，**sl** = 512，**pl** = 64

+   **增强-TTM (TTM-*E*)**：4M 参数，**sl** = 1024，**pl** = 128

+   **高级-TTM (TTM-*A*)**：5M 参数，**sl** = 1536 和 **pl** = 128

+   **快速-TTM (TTM*Q*)**：这里有 2 个变体：**sl**/**pl** = *(512,96)* 和 (1024,96)

作者展示了这些模型在基准测试中表现更好。[查看我的原始 TTM 文章以获取更多信息](https://medium.com/towards-data-science/tiny-time-mixers-ttm-a-powerful-zero-shot-forecasting-model-by-ibm-576b0e0af583)。

在最终迭代中，作者解决了可解释性问题。新的变体可以提供特征重要性（**图 8**）：

![图 8：UCI 自行车共享数据集的通道注意力图（TTM 被评估的具有外生变量的数据集之一）](img/bfc86fd7e66bebbcc3611e0db269a2ad.png)

**图 8**：UCI 自行车共享数据集（TTM 被评估的具有外生变量的数据集之一）的通道注意力图

通常，*TTM* 是一个出色的模型。它不使用重型 Transformer 操作的方法为许多有趣的可能性打开了大门。新的变体尚未发布 – 但请保持关注，我们将对它们进行基准测试！

## MOMENT [4]

> **新更新**：作者开源了最大的变体，MOMENT-large，以及预训练数据集，时间序列堆叠

与之前的模型不同，MOMENT 作为一种通用的时间序列模型。它可以处理 **预测**、**分类**、**异常检测** 和 **插补** 任务。

*MOMENT* 在 *GPT4TS* 和 *TimesNet* – 两个也设计用于多个时间序列任务的模型上进行了改进。以下是 *MOMENT* 的关键特性：

+   **基于 LLM**：利用 **T5** 进行五个时间序列任务。

+   **轻量级执行**：适合在有限资源下快速执行。

+   **零样本预测**：在零样本场景中表现出色，并且可以微调以获得更好的性能。

与上述模型类似，MOMENT 使用补丁技术。

在这里，MOMENT 将时间点的子序列视为标记 – 提高了推理速度。在预训练期间，MOMENT 对时间点进行归一化，并将它们补丁化到嵌入中。这些嵌入被处理以重建原始时间点。

> 因此，预训练过程类似于 *BERT* 的训练方式（**掩码语言建模**）。输入时间序列的部分被随机掩码，模型被训练以最优地重建它们（**图 9**）：

![图 9：MOMENT 在预训练期间的顶级架构（来源，标注）](img/0f8230ba0f8ed2c714b410347f3b0f29.png)

![图 9：MOMENT 在预训练期间的顶级架构（来源，标注）](img/0f8230ba0f8ed2c714b410347f3b0f29.png)

使用 T5 编码器预训练了三种模型变体：*T5-Small*（40M）、*T5-Base*（125M）和*T5-Large*（385M）。它们在多样化的数据集（*Time-Series Pile*）上进行了预训练，使模型能够很好地泛化到未见过的数据。

### 如何使用 MOMENT

此外，*MOMENT*可以用作零样本预测器或微调以提高性能。

***MOMENT-LP***，一类针对特定任务的微调 MOMENT 模型，在基准测试中显示出有希望的结果——通常优于更大、更复杂的模型。

到目前为止，作者已经发布了最大的微调版本，***MOMENT-Large***，在论文的基准测试中取得了最佳结果。

在撰写本文时，预训练和微调代码尚未发布，但作者计划很快发布。

MOMENT 可以被描述为一个多功能的轻量级时间序列模型，非常适合多目标场景。它在资源受限环境中的性能，使其成为时间序列分析中的宝贵工具。

## 结语

基础 NLP 模型在时间序列预测中引发了人们对 LLMs 的兴趣。

TimeGPT 不到一年前发布——而主要公司和研究人员已经在开发这些模型上投入了时间和精力。

基础时间序列模型将对实际应用产生重大影响。时间序列在许多领域如零售、能源需求、经济学和医疗保健中得到应用。一个基础 TS 模型可以应用于任何 TS 案例，具有很高的准确性，类似于 GPT-4 用于文本的方式。

当然，仍有改进的空间——这就是为什么本文中检查的每个模型都在不断更新。

但迄今为止最好的消息是，上述所有模型都是开源的——为进一步的研究兴趣和民主化该领域的研究铺平了道路。

## 感谢您的阅读！

+   在[领英](https://www.linkedin.com/in/nikos-kafritsas-b3699180/)上关注我！

+   订阅我的[通讯](https://aihorizonforecast.substack.com/), AI Horizon Forecast!

## 参考文献

[1] [](https://arxiv.org/pdf/2308.05566.pdf) Das 等人，时间序列预测的仅解码器基础模型 __ [2023]

[2] Woo 等人，*[Unified Training of Universal Time Series Forecasting Transformers](https://arxiv.org/pdf/2402.02592.pdf) (February 2024)*

[3] Ekambaram 等人，*[Tiny Time Mixers (TTMs): Fast Pre-trained Models for Enhanced Zero/Few-Shot Forecasting of Multivariate Time Series](https://arxiv.org/pdf/2401.03955) (April 2024)*

[4] Goswami 等人，*[MOMENT: A Family of Open Time-Series Foundation Models](https://arxiv.org/pdf/2402.03885.pdf)* *(February 2024)*
