# MOMENT：时间序列预测、分类、异常检测的基础模型

> 原文：[`towardsdatascience.com/moment-a-foundation-model-for-time-series-forecasting-classification-anomaly-detection-1e35f5b6ca76`](https://towardsdatascience.com/moment-a-foundation-model-for-time-series-forecasting-classification-anomaly-detection-1e35f5b6ca76)

**基础模型点燃了 LLM 在时间序列中的应用。**

在过去几个月里，我们看到了新型预测模型的发布，如[TimesFM](https://medium.com/towards-data-science/timesfm-googles-foundation-model-for-time-series-forecasting-593a332dd08d)，[TimeGPT](https://aihorizonforecast.substack.com/p/timegpt-the-first-foundation-model)，当然还有 Salesforce 的[MOIRAI](https://medium.com/towards-data-science/moirai-salesforces-foundation-model-for-time-series-forecasting-4eff6c34093d)。

基础时间序列模型将对实际应用产生重大影响。时间序列无处不在，被用于许多领域，如零售、能源需求、经济学、医疗保健等。一个基础时间序列模型可以轻松应用于任何时间序列案例，具有很高的准确性，就像 GPT-4 对文本一样。

本文探讨了***MOMENT*[1]**，最新的基础时间序列模型。

与上述模型不同的是，*MOMENT*的通用性——它可以处理**预测**、**分类**、**异常检测**和**插补**任务。此外，[它是开源的！](https://anonymous.4open.science/r/BETT-773F/README.md)

本文将描述*MOMENT*的工作原理、其架构以及与其他 SOTA 时间序列模型相比的表现。

让我们开始吧。

> *我已经推出了**AI Horizon Forecast**，这是一份专注于时间序列和创新的 AI 研究的通讯。在这里[订阅](https://aihorizonforecast.substack.com/)，以拓宽你的视野！*

## 什么是 MOMENT

MOMENT 是一个基于 T5 的 385M 参数基础模型，经过预训练和重新用于预测、分类、异常检测和插补任务。

*MOMENT*的关键特性：

+   **开源：**模型，包括其预训练数据集（作者命名为*Time-Series Pile*），将开源。

+   **基于 LLM 的模型：**作者使用 _T_5 作为基础模型——通过将其用于 5 个时间序列分析任务。

+   **轻量级执行：***MOMENT*被设计成在有限的资源和时间内工作——使其适合快速执行。

+   **零样本预测：***MOMENT*专注于零样本场景，但可以选择微调以增强性能。

本节将深入探讨*MOMENT*的架构并分析其基准测试结果。首先，我们将讨论预训练，然后是微调。

> ***注 1：***模型代码已在匿名 GitHub 上发布*——*作者还将发布模型权重和训练数据集。
> 
> ***注意 2：*** **T5**（**T**ext-**t**o-**T**ext **T**ransfer **T**ransformer）是 Google 在 BERT 之后的模型，它探讨了如何通过单个模型学习不同的序列到序列任务。

## MOMENT 架构

*MOMENT*面临一个挑战——模型需要特别出色地处理 5 个不同的时间序列任务。

为了做到这一点，作者采用了**模块化**架构。此外，作者利用了**分块**技术，这是一种其他时间序列模型所采用的技巧——特别是[TimesFM](https://aihorizonforecast.substack.com/p/timesfm-googles-foundation-model)和[MOIRAI](https://aihorizonforecast.substack.com/p/moirai-salesforces-foundation-transformer)。

通过分块，一个时间点序列（块）被处理为一个标记——而不是将每个时间点作为一个标记。这项技术显著提高了推理速度，并避免了将模型约束在特定的预测长度上。

**图 1**展示了*MOMENT*的架构：

![图 1：MOMENT 预训练期间的高级架构 **** (来源，标注)](img/38504e038333d34b7dd9bc243ce59046.png)

**图 1**：MOMENT 预训练期间的高级架构 **** ([来源](https://arxiv.org/pdf/2402.03885.pdf)，标注)

简而言之，预训练过程类似于*BERT*的训练方式（**掩码语言建模**）。输入时间序列的部分被随机掩码，模型被训练以最优地重建它们。步骤如下：

+   该模型接收长度为**T**的单变量时间序列和一个相同长度的掩码向量。

+   时间点被归一化，然后被分割成**N**个长度为**P**的不相交块。

+   掩码向量以**0**和**1**随机初始化——**0**表示哪些块被处理为掩码/未观察到的，而**1**表示那些被认为是观察到的。

+   观察到的块通过一个线性投影层映射到大小为**D**的块嵌入。

+   未观察到的块被替换为一个特殊的`嵌入`。因此，我们总共有**N**个大小为**D**的块嵌入。

+   每个块嵌入被输入到*Transformer 编码器*中，并产生相同大小的*转换块嵌入*。

+   转换后的块嵌入随后被输入到**重建头**中——以重建原始的时间点块。

+   预训练的目标是最小化**掩码重建误差**——预测和真实标签块之间的均方误差（MSE）。

**一些额外的说明**：

+   Transformer 层由 T5 编码器块组成，接收大小为**D**的块嵌入作为输入，并产生大小为**D**的转换块嵌入（**图 1**）。

+   **重建头**不是一个完整的解码器——只是一个轻量级的线性层。它接收大小为**D**的*转换块嵌入*作为输入，并产生**P**个时间点的块。

+   Transformer 层接受掩码和非掩码嵌入——但均方误差仅在掩码上计算。

+   有趣的是，掩码嵌入 `is learnable`。

那就是全部了！作者们基于 *T5-Small*、*T5-Base* 和 *T5-Large* 创建了 3 个预训练的 *MOMENT* 模型，参数分别为 40M、125M 和 385M。

> **注意**：*欢迎查看 [AI 项目文件夹](https://aihorizonforecast.substack.com/p/ai-projects) 中关于时间序列预测的新教程！*

## 预训练和微调策略

我们可以将 *MOMENT* 用作 **零样本预测器** 或进一步微调以实现更好的性能。

作者们编制了一个公共数据集（**时间序列堆栈**），它包括以下数据集：

+   [Monash 存储库](https://forecastingdata.org/)

+   [Informer 基准](https://arxiv.org/abs/2012.07436)

+   [UCR 分类存档](https://www.cs.ucr.edu/~eamonn/time_series_data/)

+   [TSB-UAD 异常基准](https://github.com/TheDatumOrg/TSB-UAD)

首先，作者们将每个数据集的时间序列分为训练集、验证集和测试集。**为了防止数据泄露，MOMENT 仅在每个数据集的训练分割上进行了仔细的预训练**。

类似地，后来仅使用训练和验证部分进行微调。评估是在测试分割上进行的——在预训练或微调期间，MOMENT 都没有看到这些测试分割。

您可以在本文末尾查看 **时间序列堆栈** 的完整细节。（**附录 A**）

## 在下游任务上的微调

根据任务的不同，我们可以对 *MOMENT* 应用以下修改：

+   **预测任务**：在这种情况下，我们将 ***重建头*** 与一个 ***预测头*** 交换，该预测头将 N 维 D 维的补丁嵌入展平为 NxD 维的向量，然后通过一个投影层（其中 H 是预测长度）投影到一个 H 维的时间序列。

+   **所有其他任务**：在这里，模型保留了其 **重建头**。

*MOMENT* 有 2 种推理模式：

1.  **零样本（** `MOMENT-0`**）**：对于 *每个任务***，我们****直接使用模型并开始进行预测。

1.  **线性探测（** `MOMENT-LP`**）：**

+   **预测任务**：我们冻结除了预测头之外的所有层（该层训练了几个周期）。

+   **所有其他任务**：再次，我们冻结除了重建头之外的所有层（该层训练了几个周期）。

> ***注意**:* 我们也可以在特定数据集上端到端微调 MOMENT，但这超出了本文的范围。

**表 1** 以下展示了在微调 *MOMENT* 时使用的微调方法、数据集和指标：

![表 1：MOMENT 在其上进行了基准测试的每个任务的评估方法、数据集和指标（来源）](img/7fc84b6360f7135396ec1184c43b3055.png)

**表 1**：*MOMENT 在其上进行了基准测试的每个任务的评估方法、数据集和指标（[来源](https://arxiv.org/pdf/2402.03885.pdf)）*

对于分类任务，作者进行了一些调整以确保与先前的工作兼容：模型为每个时间序列生成一个潜在向量，然后使用该潜在向量训练一个机器学习分类器——使用潜在向量作为输入特征，将分类标签作为目标变量。

此外，注意一些数据集中的术语‘**子集**’——如前所述，作者在防止 **数据泄露** 的某些数据集的测试分割上评估了模型。

在下一节中，我们将分析 *MOMENT* 在基准测试中与其他模型的性能比较。

## 评估基准

作者在 5 个时间序列任务中评估了 MOMENT：

+   短期预测

+   长期预测

+   分类

+   补充

+   异常检测

让我们从预测评估开始。

### 长期预测基准

在这里，作者将 `MOMENT-LP` 与流行的 **基础模型** ([Time-LLM](https://arxiv.org/abs/2310.01728), [GPT4TS](https://arxiv.org/abs/2302.11939))）、深度学习模型（TimesNet、[N-BEATS](https://medium.com/towards-data-science/n-beats-time-series-forecasting-with-neural-basis-expansion-af09ea39f538?sk=71a44964e19a69def8d6ffefe250fde4)、DLinear）和 Transformer 模型（PatchTST、FedFormer）进行了基准测试。**MAE** 和 **MSE** 被用作指标：

![表 2：长期预测基准中各种时间序列模型的均方误差（MSE）和平均绝对误差（MAE）（来源）](img/96d065690077abfd2a1a416afbd5f47e.png)

**表 2：** 长期预测基准中各种时间序列模型的均方误差（MSE）和平均绝对误差（MAE）（[来源](https://arxiv.org/pdf/2402.03885.pdf)）*

我们注意到以下情况：

+   在这里，*MOMENT* 的最后一层进行了微调（`MOMENT-LP`），而其他模型则进行了完全微调。

+   *MOMENT* 显示出有希望的结果，并优于 *Time-LLM* 和 *TimesNet*。然而，*PatchTST* 取得了第一名。

+   有趣的是，*GPT4TS* 在一些数据集上优于 `MOMENT-LP`。

+   *Time-LLM* 由于作者对硬件要求的限制（*Time-LLM* 无法适应单个 GPU）在一些数据集中没有进行基准测试。

+   在基准中包含 *MOMENT* 的零样本版本和几个额外的统计模型将很有趣。

### 短期预测基准

在这里，作者在源数据集上微调模型，然后在目标数据集上评估它。具体来说，他们进行了以下评估：

+   在 M4 上进行微调 → 在 M3 上进行评估

+   在 FRED 上进行微调 → 在 M3 上进行评估

+   在 FRED 上进行微调 → 在 M4 上进行评估

统计模型分别在每个数据集上进行拟合。结果显示在 **表 3：**

![表 3：使用 sMAPE 比较不同模型。统计和基线模型在每个数据集上进行拟合，而其他模型在“迁移学习”场景中进行评估（来源）](img/a1a6c42ab3db251c5ae4c0b7025bfa45.png)

**表 3:** *使用 sMAPE 比较不同模型。统计和基线模型在每个数据集上进行了拟合，而其他模型在“迁移学习”场景中进行了评估 ([来源](https://arxiv.org/pdf/2402.03885.pdf))*

关于结果的说明：

+   `MOMENT-LP` 和 *GPT4TS* 取得了最佳分数，其次是 *N-BEATS*。

+   有趣的是，在某些情况下，统计模型超过了深度学习模型。这是因为：

+   作者们仅在 M3 和 M4 数据集的 40% 上报告了他们的结果——这意味着没有足够的数据供深度学习模型利用规模并展示其性能。作者们不得不做出这个选择，因为其余的数据集在预训练期间已被 *MOMENT* 看过。

+   此外，如 [[Makridakis 等人](https://www.tandfonline.com/doi/epdf/10.1080/01605682.2022.2118629)] 所示，当深度学习模型在短期预测场景中“集成”或数据足够时，它们的表现更好。

### 分类基准

接下来，作者们将 *MOMENT* 评估为时间序列分类器——在零样本场景中。

他们报告了 91 个数据集的 [UCR 分类存档](https://www.cs.ucr.edu/~eamonn/time_series_data/) 的平均和中位数准确率。结果显示在 **表 4** 中：

![表 4: 分类基准，报告了多个数据集的平均和中位数准确率 (来源)](img/d74dbe79d8d7c503351c65a4116de107.png)

**表 4:** *分类基准，报告了多个数据集的平均和中位数准确率 ([来源](https://arxiv.org/pdf/2402.03885.pdf))*

+   `MOMENT-0` 超越了其他基础模型。

+   然而，一些专业模型表现更好。

+   *MOMENT* 是一个可行的零样本模型选择——可以无需训练即可直接使用。

### 填充和异常检测基准

最后，作者们评估了 *MOMENT* 在填充和异常检测任务中的表现。

+   对于这两个任务，作者们评估了 `MOMENT-0` 和 `MOMENT-LP`。

+   在填充任务中，他们评估了重建性能。

+   在异常检测任务中，他们使用 UCR 异常存档中 44 个时间序列的 *调整后的 F1* 和 *VUS-ROC* 来衡量性能。

结果显示在 **表 5** 中：

![](img/c42c7f2c73317543605295709dc5b818.png)![表 5: 填充和异常检测基准。在这里，作者们评估了零样本 MOMENT 和线性探测 MOMENT (来源)](img/348167a35bb618dc97d3e0a4cd652941.png)

**表 5:** *填充和异常检测基准。在这里，作者们评估了零样本 MOMENT 和线性探测 MOMENT (*[来源](https://arxiv.org/pdf/2402.03885.pdf)*)*

**关于结果的说明：**

+   在这两个任务中，*MOMENT* 看起来很有希望。`MOMENT-0` 具有竞争力，而 `MOMENT-LP` 在某些数据集上取得了第一名。

+   有趣的是，在异常检测基准中，*K-NN* 打败了所有模型！

+   有时，更简单的方法更好！

## 一些关于 MOMENT 的见解

此外，作者还希望探索语言模型作为预测器的功能以及它们如何随着更多数据而扩展。

总的来说，MOMENT 的核心架构是 T5——一个语言模型。

让我们分析从 MOMENT 中提取的见解以及这些见解如何应用于未来的模型

### A) MOMENT 可以解决跨其他模态的序列任务

[llmtime](https://arxiv.org/pdf/2310.07820.pdf) 的创新工作已经表明，预训练的 LLM 可以作为零样本预测器轻松使用。

[[Lu 等人](https://ojs.aaai.org/index.php/AAAI/article/view/20729)] 证明了预训练 Transformer 作为通用计算引擎的作用。具体来说，他们展示了语言和视觉 Transformer 可以解决跨不同模态的通用任务——超越视觉和文本，这是它们最初的训练领域。

在这里，作者探讨了是否预训练的时间序列 Transformer 可以解决图像、文本和二进制数据上的序列分类任务。为了评估这一假设，他们在图像和文本数据集上以 *Flan-T5* 和 *GPT-2* 为基准测试了 *MOMENT*。

结果总结在 **表 6** 中：

![表 6：测试 MOMENT 与其他模型在不同模态上的迁移学习能力。评估指标是准确率（来源）](img/43011993558d30ba7da8bff71b48dc03.png)

**表 6**：*测试 MOMENT 与其他模型在不同模态上的迁移学习能力。评估指标是准确率 ([来源](https://arxiv.org/pdf/2402.03885.pdf))*

很明显，*MOMENT*，一个预训练的时间序列 Transformer，在跨不同任务和模态方面展现出强大的泛化能力，与其他预训练模型相当。

### B) MOMENT 随着更多数据的增加而扩展

Transformer 模型的一个关键优势是扩展能力——它们利用更大数据集并实现改进性能的能力。

作者探讨了 *MOMENT* 是否展现出类似的扩展能力。具体来说，他们测量了不同模型尺寸的训练损失。结果如图 **图 2** 所示：

![图 2：测试 MOMENT 在预训练期间使用更多参数时的扩展情况（来源）](img/3a1031e2f9844a051a9d3065d39c21ab.png)

**图 2**：*测试 MOMENT 在预训练期间使用更多参数时的扩展情况（来源）*

+   最大的模型（385M）取得了最佳结果。

+   所有模型随着数据的增加而持续改进——MOMENT 很可能通过额外的数据或训练时间能够取得更好的结果。

### C) 初始化权重对性能的影响

假设我们正在构建一个使用知名语言模型（如 *MOMENT* 在这里使用 *T5*）预训练的时间序列模型

有两种方法：

1.  直接使用 *T5* 并继续在时间序列数据上进行预训练。

1.  随机初始化模型权重，并从头开始训练 *T5*。

作者探讨了这一困境，并发现第二种方法更好：

![图 3：使用原始权重和随机权重训练的 Flan-T5 模型（来源）](img/39ff701970cd51adcb93da421f4d212e.png)

**图 3**：*使用原始权重和随机权重训练的 Flan-T5 模型（[来源](https://arxiv.org/pdf/2402.03885.pdf))*

换句话说：

> 从头开始预训练一个语言模型（使用时间序列数据）的结果是训练损失低于使用类似大小且以原始语言建模权重初始化的模型。

有趣的是，亚马逊最新的基础模型 Chronos 得出了相同的结论——可能是因为两个模型几乎同时发布，它们彼此之间可能没有意识到对方的存在。

## 结束语

*MOMENT* 是一个有趣的通用基础时间序列模型，它建立在类似成功模型 *TimesNet* 和 *GPT4TS* 的工作之上。

与其他基础模型如 [TimesFM](https://aihorizonforecast.substack.com/p/timesfm-googles-foundation-model)、[MOIRAI](https://aihorizonforecast.substack.com/p/moirai-salesforces-foundation-transformer) 和 Chronos 相比，该模型看起来不那么引人注目。

例如，*MOMENT* 的训练数据比上述模型少得多。它也没有使用合成数据或数据增强——这通常是训练数据的廉价且有效来源。从 **图 2** 可以明显看出，模型训练不足，如果数据更多，可能会表现更好。

此外，如果基准测试包括了所有 *MOMENT* 模型大小，将更有信息量——以全面了解规模如何影响性能。

无论如何，虽然预测不是 *MOMENT* 的最强项，但它仍然是其他任务的可行方法——特别是在时间和计算资源有限的情况下。*MOMENT* 的一个理想用例是在多目标场景中，你既要进行预测，又要进行异常检测或插补。

除了这些，MOMENT 的轻量级特性使其成为与其他模型结合使用以增强整体性能的集成方法的优秀候选者！

## 感谢您的阅读！

+   关注我的 [领英](https://www.linkedin.com/in/nikos-kafritsas-b3699180/)！

+   订阅我的 [通讯](https://aihorizonforecast.substack.com/welcome)，AI Horizon Forecast！

> [**AutoGluon-TimeSeries : 创建强大的集成预测 – 完整教程**](https://aihorizonforecast.substack.com/p/autogluon-timeseries-creating-powerful)

## 附录

**表 7** 展示了构建 *时间序列堆* 所使用的数据库。更多详细信息请参阅原文。

![表 7：时间序列堆的数据库（来源）](img/da4acbe7b75f305abb489d51844fef57.png)

**表 7**：*时间序列堆的数据库（[来源](https://arxiv.org/pdf/2402.03885.pdf))*

## 参考文献

[1] Goswami 等人，*[MOMENT：一组开放时间序列基础模型](https://arxiv.org/pdf/2402.03885.pdf)* *(2024 年 2 月)*
