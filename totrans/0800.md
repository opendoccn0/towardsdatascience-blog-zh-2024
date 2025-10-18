# Moirai：通用预测的时间序列基础模型

> 原文：[`towardsdatascience.com/moirai-time-series-foundation-models-for-universal-forecasting-dc93f74b330f`](https://towardsdatascience.com/moirai-time-series-foundation-models-for-universal-forecasting-dc93f74b330f)

*本文与 Rafael Guedes 共同撰写。*

## 简介

时间序列基础模型的发展在过去两个季度中加速，我们几乎每个月都能见证一个新模型的发布。它始于 2023 年最后一个季度发布的 TimeGPT [1]，此后，我们看到了 Lag-Llama [2]、Google 发布 TimesFM [3]、Amazon 发布 Chronos [4] 和 Salesforce 发布 Moirai [5]。

要了解对基础模型日益增长的兴趣，我们应该定义其核心能力：零样本推理。它指的是模型在训练阶段从未遇到过数据的情况下，能够准确执行任务或做出预测的能力。这种能力已经在应用于各个领域的模型中得到了探索，例如自然语言处理（NLP）、计算机视觉和多模态任务（结合文本、图像等）。术语“零样本”来源于这样的想法，即模型在训练期间从特定任务或数据域中“看到”了“零”个示例，但仍然可以“射击”或针对该领域的任务有效地执行。这个术语是在 2009 年 NIPS 会议上的论文“Zero-Shot Learning with Semantic Output Codes”中由 Hinton 等人提出的，自那时起，它已成为最突出的研究课题之一，现在正进入时间序列分析领域。

在本文中，我们探讨了 Salesforce 为时间序列预测推出的一种新基础模型 Moirai。它建立在关于时间序列预测基础模型的一系列文章之上，其中我们提供了详细解释并展示了 TimeGPT 和 Chronos 等模型在真实世界数据集上的性能。

我们深入解释了 Moirai 背后的架构以及允许模型进行零样本推理的主要组件。我们还总结了 Moirai 与我们迄今为止研究过的其他两个基础模型之间的差异。例如，我们比较了训练数据的大小、模型参数的数量以及它们是否允许多变量预测。

在这个理论概述之后，我们将 Moirai 应用于一个特定的用例和数据集。我们涵盖了实际实施细节并对模型性能进行了彻底分析。最后，我们使用公共数据集比较了 Moirai 与 TiDE 和 Chronos 的性能。

![图 1：TimeGPT 与 TiDE、Chronos 和 Moirai 的比较（作者使用 DALL-E 制作）](img/c4314cbbf19fc8bfede2a1e981813bec.png)

图 1：TimeGPT 与 TiDE、Chronos 和 Moirai 的比较（作者使用 DALL-E 制作）

如往常一样，代码可在我们的 [GitHub](https://github.com/zaai-ai/lab) 上找到。

## 背景

我们在时间序列预测中定义了关键概念，以便更容易理解莫伊拉（Moirai）提出的要解决的问题的时间序列问题。

*单变量时间序列预测*侧重于仅使用单个时间序列变量的过去值来预测其未来的值。预测模型依赖于该单个变量的历史数据来识别可以告知未来预测的模式、趋势和周期。一个例子将是仅基于过去温度记录来预测明天的温度。

*多元时间序列预测*涉及根据历史数据预测多个相关时间序列变量的未来值。在这种情况下，预测模型考虑了多个变量之间的相互依赖和相互作用，以进行预测。例如，预测产品的未来销售可能不仅考虑过去的销售，还包括相关的因素，如营销支出、季节性趋势和竞争对手的价格。

时间序列预测中的*协变量*是可能影响预测结果的因素。这些变量可以在预测期之前知道或估计。在单变量和多变量预测模型中，协变量结合了除目标变量的历史数据之外的其他见解。例如，包括因素如假日、特殊事件和经济指标。此外，在多元预测中，协变量扩展到包括相关的时序数据——这些可能是未来值已知或需要预测的变量（参见上述示例）。

时间序列的*频率*指的是时间序列中数据点记录或观察的间隔，表示数据随时间变化的规律性和粒度。这种频率可以从高频数据，如金融市场每分钟的交易，到低频数据，如年度经济指标。此外，不同的频率可以捕捉各种趋势、模式和季节性。例如，每日销售数据可能揭示在月度汇总中不可见的模式，如周周期或特定工作日的影响。

*概率预测*通过提供可能未来结果的分布，超越了点预测。这些输出分布代表了不同未来值发生的概率，允许在不确定性下做出更明智的决策。例如，在观察值严格为正的场景中，如销售量或能源消耗，概率预测可能使用对数正态分布或伽马分布来模拟可能结果的范围。概率预测在风险管理和规划中特别有用，因为它们使利益相关者能够评估各种场景的可能性，从最悲观的到最乐观的。

## 莫伊拉：Salesforce 的时间序列基础模型

Moirai 是由 Salesforce 开发的用于时间序列预测的基础模型。它被设计为一个通用模型，能够预测广泛的时间序列。为了实现这种灵活性，该模型解决了与时间序列数据相关联的几个挑战，包括能够：

+   处理各种数据频率（每小时、每天、每周等）；

+   适应任何数量和类型的协变量，无论它们在将来是未知的还是已知的；

+   使用灵活的分布生成概率预测，该分布可以适应多种情况。

数据集是任何基础模型的核心组件之一。作者构建了一个包含 270 亿个观测值的大型和多样化的数据集，涵盖了九个不同的时间序列领域。此外，他们引入了三个主要的新概念：多块大小投影层、任意变量注意力以及混合分布，这些概念将在以下各节中详细解释。

![图 2：MOIRAI 架构（来源）](img/c8498ca81c28b276ba9d7f7275f4bfbf.png)

图 2：MOIRAI 架构([来源](https://arxiv.org/pdf/2402.02592.pdf))

## 多块大小投影层

补丁技术最初被引入到时间序列中作为 PatchTST [7]。其目标是把时间序列数据分成大小为*P*的块，这些块是原始序列的较短子集。那么，为什么在时间序列预测的基础模型背景下补丁技术是有用的？

时间序列预测旨在理解每个不同时间步数据之间的相关性。基础模型倾向于使用基于 transformers 的架构。虽然 transformers 在 NLP 应用中表现良好，但单个时间步没有像句子中的单词那样的语义意义。因此，我们需要一种方法来提取局部语义信息以应用注意力机制。对序列进行补丁将时间步聚合到具有更丰富语义表示的子序列级组件。

用更简单的话来说，我们可以说，正如词嵌入在高维空间中代表单词一样，时间序列补丁可以被认为是多维空间中的序列段表示，该空间由其特征定义。

此过程带来了许多优势，例如：

+   通过查看一组时间序列而不是单个时间步来启用注意力机制以提取局部语义意义；

+   减少输入到编码器的标记数量，从而减少所需的内存，允许向模型输入更长的输入序列；

+   使用更长的序列，模型有更多的信息来处理，并且可以提取更多有意义的时序关系，从而可能产生更准确的预测。

作者使用的块大小取决于数据频率，其中低频数据具有较小的块大小，而高频数据具有较大的块大小：

+   每年和每季度 → 块大小 8

+   每月 → 块大小 8，16，32

+   每周和每天 → 块大小 16，32

+   每小时 → 块大小 32，64

+   分级时间 → 补丁大小 32, 64, 128

+   第二级 → 补丁大小 64, 128

关于模型架构，作者使用了输入和输出补丁层。在将数据转换为补丁后，输入补丁层，一个简单的线性层，将时间序列子集映射到一个补丁嵌入，以便输入到仅编码器的 Transformer 层。随后，使用第二个补丁层来处理编码器的输出。然后，通过多补丁大小输出投影解码输出标记。由于有五个不同的补丁大小，该模型根据用于处理输入数据的补丁大小激活了五个不同的输入补丁层和五个不同的输出补丁层。

为了进一步阐明，让我们考察一个具体的例子。假设我们旨在预测季度时间序列。数据被分割成大小为 8 的*P*个补丁。这些补丁随后由一个针对大小 8 设计的输入补丁层进行处理。该层生成的补丁嵌入随后被输入到一个仅编码器的 Transformer 中，该 Transformer 处理这些嵌入。最后，处理后的嵌入通过一个针对大小 8 定制的补丁层输出。

![图 3：补丁过程（作者图片）](img/dadb86edc8d6157c9f44d5406e1c0db3.png)

图 3：补丁过程（作者图片）

## 任何变量注意力

传统的 Transformer 架构期望接收一个单一的目标值序列。然而，在多元时间序列场景中，模型需要处理多个目标值序列和动态协变量。因此，作者引入了任何变量注意力，以允许 Moirai 处理多个序列。

该过程首先将多个时间序列（变量）展平成一个单一的价值序列。然后，应用变量编码以允许模型区分序列中的不同变量，这在计算注意力分数时非常重要。

![图 4：展平和变量编码（作者图片）](img/964adca0b4598c9482b334d120a71f2e.png)

图 4：展平和变量编码（作者图片）

任何变量注意力有两个基本特征：它相对于变量顺序和变量索引的排列具有排列等变性，并且相对于变量索引的排列具有排列不变性。

关于变量顺序的排列等变性意味着，如果一个变量内的观测序列被排列，该变量的模型输出将反映相同的排列。由于我们处理的是时间序列，并且时间动态必须在每个变量内得到保留，因此需要这个属性。因此，无论输入顺序如何，模型对时间序列动态的理解都是一致的。

关于变量索引的排列不变性意味着，如果变量被重新排序，模型的输出不会改变。例如，让我们考虑一个场景，我们正在处理温度和湿度数据作为多变量时间序列设置中的两个变量。如果我们决定交换这些变量向模型呈现的顺序（首先湿度，然后温度而不是首先温度，然后湿度），这不应该影响最终输出。模型将变量索引视为可互换的，而是专注于编码的关系。

为了实现排列等变性/不变性，Moirai 使用两种不同的方法：

1.  **旋转位置嵌入（RoPE）[8]**通过其编码方式确保了排列等变性。它通过在嵌入空间中旋转标记的表示来编码位置信息。旋转角度与每个标记在序列中的位置成比例。因此，它捕捉了每个标记的绝对位置，同时保持任何一对标记之间的相对距离。

1.  **二进制注意力偏差**允许模型保持不变性——将变量视为无序。模型通过应用不同的注意力偏差（可学习的标量）来动态调整其焦点，基于元素是否属于同一变量（m=n）或不同变量（m≠n）。这使得任意变量注意力机制能够处理任意数量的变量及其排列。

![图 5：任意变量注意力方程（作者提供）](img/e773bbbdf09cc06e17c4bda2dc4d84e7.png)

图 5：任意变量注意力方程（作者提供）

## 混合分布

Moirai 是一个概率预测模型，这意味着它学习分布的参数，而不仅仅是提供一个单点预测。输出作为一个分布，使得决策者能够评估预测的不确定性，因为更宽的区间表示模型的不确定性更大。

如同其他概率模型（如 DeepAR [9]），Moirai 的目标是通过最小化损失函数来估计概率分布的参数，具体来说，是负对数似然。有几种可能的分布可以进行优化。例如，DeepAR 可以被配置为估计高斯、Beta、负二项或学生 t 分布的参数。

由于 Moirai 是一个基础模型，它被设计用来预测各种数据域，因此不能限制在单个分布上。为了适应所有可能的场景，模型学习混合分布的参数，每个参数适合不同类型的数据：

+   **学生 t 分布**由于其处理异常值和重尾数据的能力，是大多数时间序列的稳健选择。

+   **负二项分布**对于严格正计数数据很有用，因为它不会预测负值。

+   **对数正态分布**有效地预测右偏数据，如经济指标或自然现象。

+   **低方差正态分布**用于数据紧密围绕均值分布，适合进行高置信度的预测。

![图 6：分布混合（作者提供）](img/879133bddf733a92ea44db87836cd01f.png)

图 6：分布混合（作者提供）

## TimeGPT 与 Chronos 与 Moirai：比较

本节介绍了我们在本文和前几篇文章中研究的基础模型之间的相似性和差异性。

![表 1：时间序列预测基础模型的比较](img/fa14d3a7730fff48bfff1314b4552b0c.png)

表 1：时间序列预测基础模型的比较。

表 1 比较了基础模型的关键特性。目前，我们并不专注于比较它们的性能，这将在下一节中介绍。我们首先应该说的是，Chronos 和 Moirai 是开源模型，并将从社区贡献中受益。因此，我们建议在不确定的情况下，选择具有更多社区支持和潜在改进能力的开源模型。一个重要的启示是，Chronos 显示出更好的数据效率，需要显著更少的训练数据。然而，该模型目前还不是多元的。最后，通过查看参数数量，我们可以看到时间序列模型比 LLMs 小得多，这使得它们更易于用户使用和部署。

## Moirai 与 Chronos：在公共数据集上的比较

在本节中，我们将使用 Moirai 预测澳大利亚的旅游游客数量，使用的是在 cc-by-4.0 许可下公开可用的真实世界数据集[https://huggingface.co/datasets/monash_tsf]。随后，我们将比较 Moirai 与 Chronos（大型版本）和 TiDE 的预测性能（要获取使用 Chronos 和 TiDE 生成的预测代码，请查看我们的上一篇文章[https://medium.com/towards-data-science/chronos-the-rise-of-foundation-models-for-time-series-forecasting-aaeba62d9da3]）。

我们通过从[Trading Economics](https://tradingeconomics.com/australia/consumer-price-index-cpi#:~:text=Consumer%20Price%20Index%20CPI%20in%20Australia%20averaged%2050.19%20points%20from,the%20first%20quarter%20of%201950)提取的经济协变量（例如，CPI、通货膨胀率、GDP）增强了数据集，该网站使用基于官方来源的经济指标。我们还进行了一些预处理，以进一步提高数据集的可用性。我们将预处理后的数据集版本存储在[这里](https://huggingface.co/datasets/zaai-ai/time_series_datasets)，以便我们的实验可以轻松复制。

我们首先导入库并设置全局变量。我们设置了日期列、目标列、动态协变量、序列的频率和预测范围。

```py
%load_ext autoreload
%autoreload 2
import torch
import pandas as pd
import numpy as np
import utils

from datasets import load_dataset
from gluonts.dataset.pandas import PandasDataset
from huggingface_hub import hf_hub_download

from uni2ts.model.moirai import MoiraiForecast

TIME_COL = "Date"
TARGET = "visits"
DYNAMIC_COV = ['CPI', 'Inflation_Rate', 'GDP']
SEAS_COV=['month_1', 'month_2', 'month_3', 'month_4', 'month_5', 'month_6', 'month_7','month_8', 'month_9', 'month_10', 'month_11', 'month_12']
FORECAST_HORIZON = 8 # months
FREQ = "M"
```

之后，我们加载了我们的数据集，该数据集已经包含了数据集描述中提到的外生特征。

```py
# load data and exogenous features
df = pd.DataFrame(load_dataset("zaai-ai/time_series_datasets", data_files={'train': 'data.csv'})['train']).drop(columns=['Unnamed: 0'])
df[TIME_COL] = pd.to_datetime(df[TIME_COL])

# one hot encode month
df['month'] = df[TIME_COL].dt.month
df = pd.get_dummies(df, columns=['month'], dtype=int)

print(f"Distinct number of time series: {len(df['unique_id'].unique())}")
df.head()
```

> 时间序列的独特数量：304

一旦数据集加载完成，我们可以在训练和测试之间分割数据（我们决定使用最后 8 个月的数据作为测试集）。

```py
# 8 months to test
train = df[df[TIME_COL] <= (max(df[TIME_COL])-pd.DateOffset(months=FORECAST_HORIZON))]
test = df[df[TIME_COL] > (max(df[TIME_COL])-pd.DateOffset(months=FORECAST_HORIZON))]

print(f"Months for training: {len(train[TIME_COL].unique())} from {min(train[TIME_COL]).date()} to {max(train[TIME_COL]).date()}")
print(f"Months for testing: {len(test[TIME_COL].unique())} from {min(test[TIME_COL]).date()} to {max(test[TIME_COL]).date()}")
```

> 训练月数：从 1998-01-01 到 2016-04-01 的 220 个月 测试月数：从 2016-05-01 到 2016-12-01 的 8 个月

最后，我们需要将 pandas 数据框转换为 GluonTS 数据集以供模型使用：

+   我们将训练数据集（目标和动态协变量）与测试集中的仅动态协变量（预测范围内的目标将为空）连接起来。然后我们用日期列替换 pandas 数据框的索引。

+   我们设置了允许我们区分不同时间序列的列（`unique_id`）。

+   我们定义了哪些列代表未来已知的动态协变量（`feat_dynamic_real`）。

+   我们定义了目标列（`target`）和序列频率（`freq`）。

+   注意，由于模型内部处理，无需对数据进行缩放。

```py
# create GluonTS dataset from pandas
ds = PandasDataset.from_long_dataframe(
    pd.concat([train, test[["unique_id", TIME_COL]+DYNAMIC_COV+SEAS_COV]]).set_index(TIME_COL), # concatenaation with test dynamic covaraiates
    item_id="unique_id",
    feat_dynamic_real=DYNAMIC_COV+SEAS_COV,
    target=TARGET,
    freq=FREQ
)
```

数据集准备就绪后，我们可以使用 Moirai 进行预测。为此，我们需要从 Hugging Face 加载模型并设置以下参数：

+   `_prediction*length*` – 这是之前定义的预测范围。

+   `_context*length*` – 模型可以关注序列中的多少项（任何正整数）。

+   `_patch*size*` – 每个补丁的长度。如前所述，作者根据频率设置了不同的补丁大小。要使用预定义的值，`_patch*size*` 应设置为 `‘auto’`。它也可以设置为 `{auto, 8, 16, 32, 64, 128}` 中的任何值。

```py
# Prepare pre-trained model by downloading model weights from huggingface hub
model = MoiraiForecast.load_from_checkpoint(
    checkpoint_path=hf_hub_download(
        repo_id="Salesforce/moirai-R-large", filename="model.ckpt"
    ),
    prediction_length=FORECAST_HORIZON,
    context_length=24,
    patch_size='auto',
    num_samples=100,
    target_dim=1,
    feat_dynamic_real_dim=ds.num_feat_dynamic_real,
    past_feat_dynamic_real_dim=ds.num_past_feat_dynamic_real,
    map_location="cuda:0" if torch.cuda.is_available() else "cpu",
)

predictor = model.create_predictor(batch_size=32)
forecasts = predictor.predict(ds)

# convert forecast into pandas
forecast_df = utils.moirai_forecast_to_pandas(forecasts, test, FORECAST_HORIZON, TIME_COL)
```

一旦预测完成，我们可以绘制真实值和预测值。

![图 7：MOIRAI 预测值与实际值对比（图片由作者提供）](img/f3b01aa61968aaa8f498b44b22358aaf.png)

图 7：MOIRAI 预测值与实际值对比（图片由作者提供）

图 7 显示 Moirai 在预测我们的时间序列时遇到了困难，并且没有生成稳定的预测。相反，它预测了几个连续的跳跃，幅度比预期要大。

在获得 Moirai 的预测后，我们现在可以加载 TiDE 和 Chronos 生成的预测，并计算用于比较的预测性能指标。为了更好的可解释性，我们使用了平均绝对百分比误差（MAPE）作为我们的比较指标。

![图 8：MOIRAI、Chronos 和 TiDE 之间的 MAPE 对比（图片由作者提供）](img/3898a4ea6bf15951c162a5a74508169d.png)

图 8：MOIRAI、Chronos 和 TiDE 之间的 MAPE 对比（图片由作者提供）

如图 8 所示，Moirai 在整个预测范围内具有最高的 MAPE。它在一个月中略优于 TiDE，但从未能超越 Chronos。我们在几个私有数据集上进行了类似的实验，结果与图 8 中展示的发现一致。鉴于训练数据集没有公开披露，这种一致性在分析基础模型时是相关的。任何来自公共领域的数据集都可能被用于他们的训练数据。在这种情况下，模型可能只是过度拟合了训练数据。

记住，Chronos 不允许使用协变量，并假设时间序列之间是独立的。这表明 Chronos 的方法在显著性和未来改进的潜力方面都更好。

## 结论

在本文中，我们探讨了 Moirai，这是最近用于时间序列预测的最新的基础模型之一。这是又一个能够生成零样本推理的模型的例子。我们已经详细介绍了 Chronos 和 TimeGPT，而 Moirai 的方法和模型架构则相当不同。因此，我们认为它具有科学价值，并赞赏它是开源的。

我们的实验表明，Moirai 无法超越 TiDE 和 Chronos。在 TiDE 的情况下，它们可以访问相同的信息，并且 TiDE 是专门针对这些数据进行训练的。然而，当比较 Moirai 的性能与 Chronos 时，我们预计 Moirai 将会有更相似甚至更好的性能。这是因为 Moirai 有通过动态协变量访问外部信息的优势，并且是一个能够从不同序列之间的交叉关系中受益的多变量时间序列模型。

人工智能在开发时间序列预测基础模型方面的竞赛才刚刚开始，我们将密切关注其进展。请保持关注。

## 关于我

连续创业者和人工智能领域的领导者。我为商业开发人工智能产品，并投资于专注于人工智能的初创企业。

[ZAAI 创始人 @ ZAAI](http://zaai.ai/) | [LinkedIn](https://www.linkedin.com/in/luisbrasroque/) | [X/Twitter](https://x.com/luisbrasroque)

## 参考文献

[1] Garza, A., & Mergenthaler-Canseco, M. (2023). TimeGPT-1\. *arXiv*. [`arxiv.org/abs/2310.03589`](https://arxiv.org/abs/2310.03589)

[2] Rasul, K., Ashok, A., Williams, A. R., Ghonia, H., Bhagwatkar, R., Khorasani, A., Darvishi Bayazi, M. J., Adamopoulos, G., Riachi, R., Hassen, N., Biloš, M., Garg, S., Schneider, A., Chapados, N., Drouin, A., Zantedeschi, V., Nevmyvaka, Y., & Rish, I. (2024). Lag-Llama: Towards Foundation Models for Probabilistic Time Series Forecasting. *arXiv*. [`arxiv.org/abs/2310.08278`](https://arxiv.org/abs/2310.08278)

[3] Das, A., Kong, W., Sen, R., & Zhou, Y. (2024). A decoder-only foundation model for time-series forecasting. *arXiv*. [`arxiv.org/abs/2310.10688`](https://arxiv.org/abs/2310.10688)

[4] Ansari, A. F., Stella, L., Turkmen, C., Zhang, X., Mercado, P., Shen, H., Shchur, O., Rangapuram, S. S., Arango, S. P., Kapoor, S., Zschiegner, J., Maddix, D. C., Mahoney, M. W., Torkkola, K., Wilson, A. G., Bohlke-Schneider, M., & Wang, Y. (2024). Chronos：学习时间序列的语言。*arXiv*。[`arxiv.org/abs/2403.07815`](https://arxiv.org/abs/2403.07815)

[5] Woo, G., Liu, C., Kumar, A., Xiong, C., Savarese, S., & Sahoo, D. (2024). 统一训练通用时间序列预测 Transformer。*arXiv*。[`arxiv.org/abs/2402.02592`](https://arxiv.org/abs/2402.02592)

[6] Palatucci, M., Pomerleau, D., Hinton, G. E., & Mitchell, T. M. (2009). 基于语义输出码的零样本学习。在 Y. Bengio，D. Schuurmans，J. Lafferty，C. Williams，& A. Culotta (编)，*神经信息处理系统进展*（第 22 卷）。Curran Associates, Inc. 从[`proceedings.neurips.cc/paper_files/paper/2009/file/1543843a4723ed2ab08e18053ae6dc5b-Paper.pdf`](https://proceedings.neurips.cc/paper_files/paper/2009/file/1543843a4723ed2ab08e18053ae6dc5b-Paper.pdf)获取。

[7] Nie, Y., Nguyen, N. H., Sinthong, P., & Kalagnanam, J. (2022). 一串时间序列值相当于 64 个单词：使用 Transformer 进行长期预测。arXiv:2211.14730，2022。

[8] 苏建林，卢宇，潘胜锋，穆尔塔达·艾哈迈德，文博，刘云峰。RoFormer：带有旋转位置嵌入的增强 Transformer。arXiv:2104.09864，2021。

[9] David Salinas，Valentin Flunkert，Jan Gasthaus。DeepAR：使用自回归循环网络的概率预测。arXiv:1704.04110，2017。
