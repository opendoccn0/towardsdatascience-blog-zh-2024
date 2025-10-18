# Tiny Time Mixers (TTM)：IBM 推出的一款强大的无样本预测模型

> 原文：[`towardsdatascience.com/tiny-time-mixers-ttm-a-powerful-zero-shot-forecasting-model-by-ibm-576b0e0af583`](https://towardsdatascience.com/tiny-time-mixers-ttm-a-powerful-zero-shot-forecasting-model-by-ibm-576b0e0af583)

**如果你关注 LLMs 的最新研究，你会注意到两种主要方法：**

首先，研究人员专注于构建尽可能大的模型。在下一个词预测上进行预训练对于提高性能至关重要（也是数百万美元被花在的地方！）。

其次，研究人员使用量化等技术创建更小、更快的模型——同时保持强大的通用性能。

然而，当较小的模型在某些任务上优于较大的模型时，会发生有趣的事情。例如，**Llama 3–8B** 在 MMLU 任务上优于 **更大的 Llama 2–70B**！

***小型时间混合器***（**TTM**）[1]，由 ***IBM*** 提出，遵循第二种方法。它是一个轻量级模型，在 M4 数据集上优于更大的 SOTA 模型——包括 MOIRAI。**此外，它是开源的！**

本文讨论：

+   *TTM* 的架构和功能。

+   使 *TTM* 独具特色的创新特性。

+   比较 TTM 与其他模型的基准结果。

让我们开始吧！

> 我推出了 **AI Horizon Forecast**，这是一份专注于时间序列和前沿 AI 研究的通讯。点击 [这里](https://aihorizonforecast.substack.com/) 订阅，拓宽你的视野！

* * *

## 进入 Tiny Time Mixer（TTM）

> **TTM** 是一个轻量级、基于 MLP 的基础时间序列模型（≤1M 参数），在无样本预测方面表现出色，甚至优于更大的 SOTA 模型。

TTM 的关键特性：

+   **非 Transformer 架构：** TTM 极其快速，因为没有使用 *Attention* 机制——它仅使用全连接的 NN 层。

+   **TSMixer 基础：** *TTM* 在其架构中利用了 *TSMixer*[2]（IBM 的突破性时间序列模型）。

+   **丰富的输入：** TTM 能够进行多元预测，接受额外的通道、外生变量和已知的未来输入，增强了其预测的多样性。

+   **快速且强大：** TTM 在 Monash 数据集的 244M 样本上进行了预训练，使用 6 个 A100 GPU 在不到 8 小时内完成。

+   **卓越的无样本预测：** TTM 经过预训练，可以轻松用于 *无样本预测*，在未见数据上超越了更大的 SOTA 模型。

**重要提示：**

> **注意 1**：谷歌也有一个类似模型，也称为 [TSMixer](https://arxiv.org/pdf/2306.09364) ——它是在几个月后发布的！有趣的是，谷歌的 TSMixer 也是一个基于 MLP 的模型，并取得了显著性能！在这篇文章中，我们只会提到 IBM 的 TSMixer[2]。
> 
> ***注意 2***：IBM 的 TSMixer（TTM 基于其构建）在线性投影后应用 softmax 来计算重要性权重——然后将这些权重与隐藏向量相乘以放大或缩小每个特征。作者称此操作为 **Gated Attention**——但它通常不是具有查询、键、值和多个头的传统多头注意力。因此，TSMixer（或使用 TSMixer 的 TTM）都不被描述为基于 Transformer 的模型。

## TTM 创新点

TTM 引入了一些开创性的特性：

+   **多级建模**：*TTM* 首先以通道无关的方式进行预训练（单变量序列），并在微调期间使用跨通道混合来学习多元依赖关系。

+   **自适应补丁**：*TTM* 不使用单个补丁长度，而是在不同层中学习各种补丁长度。由于每个时间序列在特定的补丁长度下表现最佳，自适应补丁有助于模型在多样化的数据上更好地泛化。

+   **分辨率前缀调整**：对于基础时间序列模型来说，不同的频率（例如，周数据、日数据）具有挑战性。*TTM* 使用一个额外的嵌入层来编码时间序列频率——这使得模型能够根据信号的频率准确地对预测进行条件化。

## 小型时间混合器 - 架构

*TSMixer* 是 *TTM* 的前身。*TSMixer* 是一个固体模型，但不能用作基础模型或处理外部变量。

*TTM* 使用 *TSMixer* 作为构建块——通过引入新特性，作者创建了一个在未见数据上泛化的非 Transformer 模型。

*TTM* 的架构如图 **1** 所示。我们将描述两个阶段，即预训练（左侧）和微调（右侧）：

![图 1：TTM 架构的顶层视图，左侧为预训练阶段，右侧为微调阶段（来源）](img/7b1c50a20b6ed2c682d04b63a5d1207f.png)

**图 1**：*TTM 架构的顶层视图，左侧为预训练阶段，右侧为微调阶段（[来源](https://arxiv.org/pdf/2401.03955)）*

**语义**：**sl=**上下文大小**, fl=**预测长度**, c** = 通道数（输入特征）, **c’**= 预测通道数。

> ***注意***：如果我们有 5 个输入时间序列，但其中 2 个在将来已知（例如 _`time_of_week,` `holiday`_），那么我们就有 **c**=5 和 **c**‘=5-2 = 3，因为这两个已知且不需要估计。

### 预训练

+   在预训练期间，模型仅使用单变量时间序列进行训练。

+   首先，我们对每个单独的时间序列进行归一化。最终输出在结束时进行逆归一化（这是一种标准做法）。

+   **补丁**，这是一种在时间序列中广泛成功的技术，也在这里使用。单变量序列被分割成 **n** 个大小为 **pl** 的补丁。

+   **TTM 主干**模块应用 **自适应补丁**并将补丁从大小 **p** 投影到 **hf**。*TTM 主干* 是 *TTM* 的核心，我们将在后面详细解释。

+   **TTM 解码器**的架构与**TTM Backbone**相同——但它要小得多，参数减少了 80%。

+   **预测线性头**包含 1 个全连接层，并生成最终的预测（然后进行逆归一化）。

+   **MSE 损失**在预测范围**fl**上计算。

### 微调

+   在这里，**TTM Backbone**保持冻结状态，我们只更新**TTM 解码器**和**预测线性头**的权重。

+   我们可以进行**少样本预测**（仅在 5% 的训练数据上训练）或**全样本预测**（在整个数据集上）。

+   在微调阶段，我们可以使用多变量数据集。在这种情况下，**TTM 解码器**中启用了通道混合。

+   可选地，我们还可以激活**外生混合块**（如图**1**所示）来建模未来已知的变量。

> 我们刚刚描述了 TTM 的**多级建模**方法：模型在预训练期间以通道无关的方式学习时间动态，并在微调期间学习时间序列之间的内部相关性。

## TTM Backbone

TTM 的核心组件是**TTM Backbone**——它实现了**分辨率前缀调整**和**自适应补丁**。

让我们放大这个组件以了解其功能（如图**2**所示）：

![Figure 2: Operations and tensor sizes of TTM backbone. Resolution prefix embeds granularity information in the model and Adaptive Patching applies dynamic patching across TTM levels.(Source)](img/777e4556bf79b964a7d56baa3dfd0724.png)

**图 2**：TTM Backbone 的操作和张量大小。**分辨率前缀**将粒度信息嵌入到模型中，**自适应补丁**在 TTM 各级别上应用动态补丁。[（来源）](https://arxiv.org/pdf/2401.03955)

+   嵌入层将补丁从大小**pl**投影到创建大小为**hf**的输入嵌入。

+   此外，**分辨率前缀调整**模块创建一个大小为**hf**的嵌入，表示时间-频率/粒度——然后将其连接到输入嵌入（注意图**2**中的**n**=**n**+1 操作）。

+   **TTM 块**包含 3 个子模块：**补丁分区模块**、一个**vanilla TSMixer 块**和一个**补丁合并块**：

+   **补丁分区模块**通过**K**增加补丁数量，并通过**K**再次减少补丁长度。例如，在第一级，大小为 [c,n, hf] 的输入变为 [c, 4*n, hf//4]。

+   **TSMixer 块**应用于转换后的输入，**补丁合并块**将 [c, 4*n, hf//4] 输入重塑回 [c,n, hf]。

> 因此，通过在每个级别使用不同的 K 值，通道混合被应用于不同长度的不同补丁。这是自适应补丁过程——有助于模型泛化未见过的数据。

## Exogenous Mixer

如果我们有未来已知的变量，我们可以激活**外生混合器**。此模块如图**3**所示，其在**TTM**架构中的位置如图**1**所示：

![图 3：外生混合器块架构，一个可选模块，当存在外生变量时可以启用。（来源）](img/182f9bc9781a5542fb5899cfaf3c6a29.png)

**图 3**：*外生混合器块架构，一个可选模块，当存在外生变量时可以启用。[（来源）](https://arxiv.org/pdf/2401.03955)*

**外生混合器** 块非常直接：当时间序列的未来值已知（**图 3** 中的 **y3** 和 **y4**，绿色），它们被用来指导目标变量的预测（**图 4** 中的 **y1** 和 **y2**，紫色）。

## TTM 训练细节和数据集

作者为不同的上下文 **sl** 和预测长度 **fl** 创建了 5 个 *TTM* 版本。这些是 *(512,96)*、*(512,192)*、*(512, 336)*、*(512,720)* 和 *(96,24)*。

> 对于上述任何预训练模型，都有一个配置可以使用更短的预测长度

关于训练，作者使用 [Monash 仓库](https://forecastingdata.org/)（244k 个样本）来预训练模型，并使用 [Informer 数据集](https://arxiv.org/abs/2012.07436) 来评估微调性能。此外，作者还使用另一个数据集来评估外生混合器块的有效性，并研究通过添加已知未来变量性能提升了多少。

你可以在原始论文中找到更多关于这些数据集的信息。以下是 (*512,96) 变体的训练超参数：

+   **pl**(patch_length) = 64

+   **骨干层级别数量** = 6

+   **每级 TTM 块数量** = 2

+   **batch_size** = 3K

+   **epoch** = 20

关于训练和微调配置的更多详细信息，请参阅原始论文。

## 评估基准

**TTM 与 SOTA 模型对比**

接下来，作者将 *TTM* 的两个版本（Zero-shot 和 5% Few-shot）与其他 SOTA 模型，包括基础模型进行了评估。评估指标是 **MSE**。结果显示在 **表 1** 中：

![表 1：比较 TTM 与其他 SOTA 模型在不同预测长度下的 MSE。IMP 代表改进。（来源）*

**表 1**：*比较 TTM 与其他 SOTA 模型在不同预测长度下的 MSE。IMP 代表改进。[（来源）](https://arxiv.org/pdf/2401.03955)*

结果相当令人印象深刻：

平均而言，Few-shot TTM 超越了所有其他模型。即使是 Zero-shot TTM 也能超越一些模型！记住，Zero-shot TTM 在没有在这些数据上训练的情况下产生预测。

TTM 还超越了去年引入的新基础时间序列模型 GPT4TS。

除了获胜的 TTM 之外，排名第二高的模型是 GPT4TS、PatchTST 和 TSMixer，它们都利用了补丁技术。最近在时间序列预测领域的研究表明，补丁技术是一种高度有益的技术。

**TTM 与基础模型对比**

作者将 *TTM* 与基础模型分别进行评估，特别是 GPT4TS 和 LLMTime：

+   LLMTime 使用 *GPT-3* 和 *LLaMa-2*，并针对时间序列预测进行了特定的修改。

+   GPT4TS 是一个适用于许多任务（预测、分类等）的通用时间序列模型，并使用 *GPT-2* 作为基础模型。

比较结果显示在 **表 2** (*LLMTime*) 和 **表 3** (*GPT4TS*) 中：

![表 2: 将零样本 TTM 与 LLMTime 进行比较，显示平均提高了 29%。来源]

**表 2:** 将零样本 TTM 与 LLMTime 进行比较，显示平均提高了 29%。[(来源)](https://arxiv.org/pdf/2401.03955)

![表 3: 从 MSE 的角度来看，比较了 10% 少量样本 TTM 与 GPT4TS。来源]

**表 3:** 从 MSE 的角度来看，比较了 10% 少量样本 TTM 与 GPT4TS。nx 表示在基准数据集上 MSE 平均改进（IMP）的 n 倍。[来源](https://arxiv.org/pdf/2401.03955)*

*LLMTime* 在零样本预测场景下进行了评估，而 *GPT4TS* 作为少量样本预测器。

+   在这两次比较中，*TTM* 都明显胜出。

+   此外，*TTM* 的速度更快，并且需要的资源显著更少。这是预期的，因为 *TTM* 不像 *GPT4TS* 那样使用重量级的 Transformer 计算。

### 外生变量的有效性

现代现实世界数据集尽可能使用外生变量——因此，在预测应用中利用它们是有意义的。

*TTM* 的作者还研究了如何通过使用此类变量（如果适用）来提高 *TTM* 的性能。具体来说，他们比较了零样本 TTM、普通 *TTM* 和使用外生变量的 *TTM* 通道混合（**TTM-CM**）。

他们还评估了 *TSMixer* 及其通道混合变体。结果显示在 **表 4** 中：

![表 4: 解码器混合和外生变量对性能的影响。（%IMP 表示 MSE 改进的百分比）来源]

**表 4:** *解码器混合和外生变量对性能的影响。（%IMP 表示 MSE 改进的百分比）[来源](https://arxiv.org/pdf/2401.03955)*

再次，结果非常有趣：首先，TTM-CM 排名第一，这意味着外生变量确实有助于模型。

使用通道混合特性的 TSMixer 变体排在第二位。此外，零样本 TTM 表现最差。很明显，当存在辅助变量时，应该使用它们来提高模型性能。

## 实践中的小型时间混合器

> 查看 AI 项目文件夹 [AI Projects folder](https://aihorizonforecast.substack.com/p/ai-projects)，获取关于最新时间序列模型（包括 TTM）的详细教程。

我们可以在 HuggingFace 上下载 *512–96* 和 *1024–96* 模型版本的权重，并按以下方式进行微调：

```py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from tsfm_public.models.tinytimemixer.utils import (
    count_parameters,
    plot_preds,
)

from tsfm_public.models.tinytimemixer import TinyTimeMixerForPrediction
from tsfm_public.toolkit.callbacks import TrackingCallback

zeroshot_model = TinyTimeMixerForPrediction.from_pretrained("ibm/TTM", revision='main')
finetune_forecast_model = TinyTimeMixerForPrediction.from_pretrained("ibm/TTM", revision='main', head_dropout=0.0,dropout=0.0,loss="mse")
```

因此，我们可以使用来自 **transformers** 库的熟悉 **Trainer** 模块来微调 TTM：

> **注意**：不要尝试在像太阳能这样的流行公共数据集上微调 TTM——TTM 已经在这些数据集上进行了预训练。请查阅原始论文以了解 TTM 使用了哪些数据集进行预训练。在这里，我们在私有数据集上进行了微调，因此省略了一些部分：

```py
finetune_forecast_trainer = Trainer(
model=finetune_forecast_model,
args=finetune_forecast_args,
train_dataset=train_dataset,
eval_dataset=valid_dataset,
callbacks=[early_stopping_callback, tracking_callback],
optimizers=(optimizer, scheduler))

# Fine tune
finetune_forecast_trainer.train()
```

![图 4：TTM 的训练和验证 MSE 损失（作者制图）](img/0bcf29c8b6159560b31e13b4263b4d3d.png)

**图 4**：*TTM 的训练和验证 MSE 损失（作者制图）*

`predictions_test = finetune_forecast_trainer.predict(test_dataset)`

然后在私有数据集上获得预测后绘制结果：

![图 5：绘制 512–96 TTM 变体的预测（作者制图）](img/3ea4be3d1e7ad266b0f65529265cd689.png)

**图 5**：*绘制 512–96 TTM 变体的预测（作者制图）*

## 结束语

***小型时间混合器***（***TTM***）是一个采用不同方法的创新模型——并为更小但高效的模型铺平了道路。

特别是，*TTM* 没有使用注意力机制，证明了我们仍然可以构建一个强大的时序基础模型。

第一个仅使用 MLP 的具有元学习能力的时序模型是 N-BEATS 和 N-HITS。让我们看看这个趋势将如何继续。

最近，我们也观察到自然语言处理模型也出现了这种趋势。我们看到 Mamba（状态空间）xLSTM（基于 RNN）和 Hyena（基于 CNN）这些不是 Transformer 的语言模型，在众多基准测试中取得了令人印象深刻的成果。

让我们看看这种方法在时间序列模型中的应用情况如何展开——毕竟，对于时间序列来说，基础模型的研究仍然处于初级阶段！

## 感谢您的阅读！

+   关注我的 [领英](https://www.linkedin.com/in/nikos-kafritsas-b3699180/)！

+   订阅我的 [时事通讯](https://aihorizonforecast.substack.com/), AI Horizon Forecast！

## 参考文献

[1] Ekambaram 等人，*[小型时间混合器（TTMs）：用于增强多元时间序列零样本/少样本预测的快速预训练模型](https://arxiv.org/pdf/2401.03955)（2024 年 4 月）*

[2] Ekambaram 等人，*[TSMixer：用于多元时间序列预测的轻量级 MLP-Mixer 模型](https://arxiv.org/pdf/2306.09364)（2023 年 6 月）*
