# TimesFM：时间序列预测中基础模型的兴起

> 原文：[`towardsdatascience.com/timesfm-the-boom-of-foundation-models-in-time-series-forecasting-29701e0b20b5`](https://towardsdatascience.com/timesfm-the-boom-of-foundation-models-in-time-series-forecasting-29701e0b20b5)

*本文与 Rafael Guedes 共同撰写。*

## 简介

预测是所有行业中最重要的用例之一。一个例子是零售行业。几个规划活动需要预测能力，这些活动有助于优化利润，例如财务、生产或人力资源规划。这可能会影响库存管理，例如浪费和剩余或缺货，客户服务水平，以及整体决策。

开发一个准确的预测模型来支持上述过程需要深入了解最先进的（SOTA）预测方法。同时，它还需要应用到的特定业务领域知识。这两个因素一直在推动对预训练模型日益增长的兴趣——它们减少了高度定制设置的需求。将这种动机与大型预训练模型在自然语言处理（NLP）社区，即大型语言模型（LLMs）中的成功相结合，我们有一条拥有众多贡献者的研究路径。

理论上，我们知道语言和时间序列任务之间存在几个相似之处，例如数据是序列的。另一方面，一个关键的区别是时间序列数据是连续的，而 NLP 模型通常处理离散的标记（单词、短语）。在 NLP 中，标记化是直接的——语言可以被分解成如单词或子词这样的独立单元。相比之下，对于时间序列数据，连续序列中没有自然的“断点”。因此，将连续时间序列数据转换为有意义的、离散的标记，这些标记可以由模型处理同时保留时间模式和关系，尤其具有挑战性。

尽管存在这些挑战，大型科技公司和研究实验室一直在努力开发针对时间序列预测定制的基础模型。我们将任何在大量数据上训练的模型称为基础模型——通常这些数据点数以百万、十亿甚至万亿计——使它们能够跨广泛的任务和领域进行泛化。这些模型的一个关键特性是它们执行零样本推理的能力。这意味着我们可以为新数据集生成准确的预测，而无需重新训练我们的模型，这在使用它们应用于不同用例时可以减少时间和精力。

在本文中，我们深入解释了 TimesFM，这是谷歌为时间序列预测推出的一种新型基础模型。我们探讨了其架构以及使模型能够执行零样本推理的主要组件。我们还讨论了我们迄今为止研究过的 4 个基础模型之间的差异：TimesFM、Chronos、MOIRAI 和 TimeGPT。

在这个理论概述之后，我们将 TimesFM 应用到特定的用例和数据集上。我们涵盖了实际实施细节，并对模型的性能进行了全面分析。最后，我们将 TimesFM 的性能与 TiDE、Chronos 和 MOIRAI 在公共数据集上的性能进行了比较。

![图 1：TimesFM（作者与 DALL-E 合作）](img/4ca10e5eddcb13584421f54a4be234d3.png)

图 1：TimesFM（作者与 DALL-E 合作）

如往常一样，代码可在我们的 [GitHub](https://github.com/zaai-ai/lab) 上找到。

## TimesFM：训练数据

与其他时间序列基础模型（如 Chronos 或 Moirai）一样，TimesFM [1] 被设计为执行零样本预测，其准确性尽可能接近 SOTA 监督预测模型。

一个基础模型必须在大量时间数据上训练，才能在各种用例中准确执行。最终的数据库必须足够异构，以代表模型需要准确预测的广泛领域，考虑到特定的趋势、多个季节性和不同的时间粒度。

为了实现这一点，谷歌的研究团队基于 4 个主要来源创建了一个数据集：

+   **谷歌趋势**数据包括按小时、日、周和月粒度随时间变化的搜索兴趣。对于小时粒度，数据范围从 2018 年到 2019 年，对于其他粒度，数据范围从 2007 年到 2021 年，总共包含 5 亿个时间点。

+   **维基百科页面浏览量**捕捉了维基百科页面的每小时浏览量。数据范围从 2021 年到 2023 年，汇总以覆盖其他粒度（每日、每周和每月），结果是一个包含 3000 亿个时间点的数据集。

+   **合成数据**通过使用不同频率的正弦和余弦函数混合来生成，以增加季节性模式的多样性。这些数据还捕捉了趋势，如线性和对数模式，以及变化点和阶跃函数。作者生成了 300 万个时间序列，每个时间序列包含 2048 个时间点，为先前数据集增加了 60 亿个时间点。

+   **其他真实世界数据集**被纳入其中，包括公开可用的数据集，如五个不同粒度（年度、季度、月度、日度和小时度）的 M4 数据集，包含 2300 万个时间点，LibCity 数据集，粒度为 15 分钟，包含 3400 万个时间点，Favorita Sales，粒度为每日，包含 1.39 亿个时间点，Weather，粒度为 10 分钟，包含 200 万个时间点，Traffic，粒度为每小时，包含 1500 万个时间点，以及 Electricity，粒度为每小时，包含 800 万个时间点。

TimesFM 在近 3070 亿个时间点和 2.053 亿个时间序列上进行了训练。

## 模型架构

TimesFM 被设计为根据一个包含 *C* 个时间点的上下文集来预测时间序列的未来的 *H* 个时间步。请注意，此模型不处理外部信息，如静态协变量（例如产品品牌或类别）或动态协变量（例如折扣或价格）。

## 输入层

输入层负责将时间序列转换为 Transformer 层的输入标记。这种预处理灵感来源于 PatchTST [2]，其中标记化涉及将时间序列数据分解为非重叠的、预定义大小的块（块的数量由 `上下文长度/输入块长度` 决定）。通过将原始序列转换为块，数据从连续空间转换为离散空间（标记），这提供了几个优点：

+   启用注意力机制，通过检查时间序列数据组来提取局部语义意义，而不是专注于单个时间步。

+   减少输入到编码器的标记数量可以降低所需的内存，并允许模型处理更长的输入序列。

+   为模型提供更长的序列，使其有更多信息进行分析，并提取更有意义的时序关系，这可能导致更准确的预测。

数据分割成块后，这些标记由一个包含一个隐藏层和跳跃连接的多层感知器（MLP）残差块进行处理，以创建几个 1,280 维的向量（每个标记一个）。最后，将这些 d 维向量添加位置编码，以生成最终表示，该表示将输入到 Transformer 层。

例如，如图 2 所示，输入层将时间序列分解为 5 个标记，每个标记长度为 32。在将它们输入到 Transformer 层之前，这些标记由 MLP 块处理，以创建五个 1,280 维的向量。之后，基于原始 Transformer 架构中的正弦和余弦函数，添加了绝对位置编码到 MLP 的输出。

![图 2：输入数据的预处理涉及将时间点转换为标记，然后这些标记由 MLP 块进行处理。结合跳跃连接，这生成了最终的 d 维向量，随后添加了位置编码（图片由作者提供）](img/1c13d1861da9e805441709b05ccc08bb.png)

图 2：输入数据的预处理涉及将时间点转换为标记，然后这些标记由 MLP 块进行处理。结合跳跃连接，这生成了最终的 d 维向量，随后添加了位置编码（图片由作者提供）。

## 堆叠 Transformer

Transformer 层是顺序堆叠的，每个层由多头自注意力层组成，随后是一个前馈神经网络。作者使用了因果注意力，图 3 展示了其工作原理。因果注意力确保每个输出标记（预测）只能关注序列中在其之前出现的输入标记（数据点）。使用这种方法，我们防止了未观察到的数据（在那个时间点）泄露到训练过程中。

在训练过程中，模型根据不同的输入窗口大小预测下一个 *H* 个时间点。例如，模型同时训练在第一个 32 个时间点上预测下一个 *H* 个时间点，第一个 64 个时间点上预测下一个 *H* 个时间点，依此类推。这种渐进式方法允许模型在训练期间从各种窗口大小中学习。

![图 3：H=64 时的堆叠转换层训练过程（图片由作者提供）](img/b44558ba4d9835686cee641f071ef9c7.png)

图 3：H=64 时的堆叠转换层训练过程（图片由作者提供）

## 输出层

输出层负责将输出标记映射到最后一个输入补丁之后的时间序列部分的预测。如前所述，由于模型是在输出和输入补丁大小可以不同的设置下训练的，因此它可以预测具有不同输入大小的输出补丁。作者发现这一特性允许模型更快、更准确地预测任何长度的预测范围。

![图 4：TimesFM 从标记到预测值（图片由作者提供）](img/c7c84cefd2335450edb3e9ad5c19f850.png)

图 4：TimesFM 从标记到预测值（图片由作者提供）

## 损失函数

使用的损失函数是均方误差，因为作者专注于点预测。尽管如此，他们提到这可以很容易地适应概率预测，并且可用于尝试此模型的代码已经包含了这个功能。

## TimeGPT vs Chronos vs MOIRAI vs TimesFM：比较

本节介绍了我们在以前的文章中研究和发表的基础模型之间的相似之处和不同之处。

这些模型旨在进行预测和时间序列分析，下表允许我们根据几个特征评估它们的功能。我们评估中的一个重要因素是模型是否开源：Chronos、MOIRAI 和 TimesFM 对公众开放访问和修改，而 TimeGPT 是专有的。在训练数据的规模方面，TimesFM 以显著更大的数据集脱颖而出。然而，我们必须记住，更多的训练数据并不一定与更好的模型性能相关。实际上，我们更喜欢较小的数据集，因为在这上面训练的模型可以更频繁地更新。

由于它们都是基础模型，它们都支持零样本学习。模型之间的一个额外区别是 Chronos 和 TimesFM 限制于单变量分析。所有模型都配备了概率预测能力，允许它们预测具有不确定性估计的结果。模型参数的数量，作为复杂性的指标，在各个模型中处于相似的范围。有趣的是，这些模型使用的参数比它们在语言任务中的对应物要少得多（LLMs 通常具有 7b、70b 甚至 405b 参数的大小）。

![表 1：此表比较了四个预测和时间序列模型——TimeGPT、Chronos、MOIRAI 和 TimesFM——突出了开放性、数据大小、学习能力、多变量支持、概率预测和模型复杂度（图片由作者提供）](img/3ad1e6e37e035d1e57bd2cb6d309c154.png)

表 1：此表比较了四个预测和时间序列模型——TimeGPT、Chronos、MOIRAI 和 TimesFM——突出了开放性、数据大小、学习能力、多变量支持、概率预测和模型复杂度（图片由作者提供）。

## TimesFM 与 Chronos 与 MOIRAI：在公共数据集上的比较

在本节中，我们将使用 TimesFM 使用一个在 CC-BY-4.0 许可下公开可用的真实世界数据集来预测澳大利亚的旅游游客数量。[数据集](https://huggingface.co/datasets/monash_tsf)。随后，我们将比较 TimesFM 与 Chronos（其大型版本）、Moirai 和 TiDE 的预测性能。要访问生成 Chronos 和 TiDE 预测的代码，请参阅这篇[文章](https://medium.com/towards-data-science/chronos-the-rise-of-foundation-models-for-time-series-forecasting-aaeba62d9da3)，而对于 Moirai，请参阅这篇[文章](https://medium.com/towards-data-science/moirai-time-series-foundation-models-for-universal-forecasting-dc93f74b330f)。

虽然 TimesFM 不能使用外部信息，但其他模型如 TiDE 和 Moirain 可以。因此，我们通过从[Trading Economics](https://tradingeconomics.com/australia/consumer-price-index-cpi#:~:text=Consumer%20Price%20Index%20CPI%20in%20Australia%20averaged%2050.19%20points%20from,the%20first%20quarter%20of%201950)提取的经济协变量（例如，CPI、通货膨胀率、GDP）增强了数据集。它使用基于官方来源的经济指标。我们还进行了一些预处理，以进一步提高数据集的可用性。数据集的最终结构如下：

+   **唯一 ID**：澳大利亚各州、区域和访问目的（例如，商务、假日、访问、其他）的编码名称的组合。

+   **时间**：表示数据集的时间维度。

+   **目标**：要预测的目标变量，在本例中，是访问次数。

+   **动态协变量**：随时间变化的经济指标，如 CPI、通货膨胀率和 GDP。

+   **静态协变量（Static_1 到 Static_4）**：从唯一 ID 中提取，这些提供了额外的分析信息，包括地理和访问目的细节。

我们将数据集的新版本存储在[这里](https://huggingface.co/datasets/zaai-ai/time_series_datasets)，以便我们的实验可以轻松复制。

我们首先导入库并设置全局变量。我们设置了日期列、目标列、动态协变量、序列的频率和预测范围。

```py
import pandas as pd
import numpy as np
import utils
import timesfm
from datasets import load_dataset

import warnings
warnings.filterwarnings("ignore")
TIME_COL = "Date"
TARGET = "visits"
FORECAST_HORIZON = 8 # months
FREQ = "MS"
```

之后，我们加载我们的数据集，该数据集已经包含了数据集描述中提到的外生特征。

```py
# load data
df = pd.DataFrame(load_dataset("zaai-ai/time_series_datasets", data_files={'train': 'data.csv'})['train']).drop(columns=['Unnamed: 0'])
df[TIME_COL] = pd.to_datetime(df[TIME_COL])

print(f"Distinct number of time series: {len(df['unique_id'].unique())}")
df.head()
```

> 时间序列的独特数量：304

一旦数据集加载完毕，我们可以在训练和测试之间分割数据（我们决定使用最后 8 个月的数据作为我们的测试集）。

```py
# 8 months to test
train = df[df[TIME_COL] <= (max(df[TIME_COL])-pd.DateOffset(months=FORECAST_HORIZON))]
test = df[df[TIME_COL] > (max(df[TIME_COL])-pd.DateOffset(months=FORECAST_HORIZON))]

print(f"Months for training: {len(train[TIME_COL].unique())} from {min(train[TIME_COL]).date()} to {max(train[TIME_COL]).date()}")
print(f"Months for testing: {len(test[TIME_COL].unique())} from {min(test[TIME_COL]).date()} to {max(test[TIME_COL]).date()}")
```

> 训练月数：从 1998-01-01 到 2016-04-01 的 220 个月，测试月数：从 2016-05-01 到 2016-12-01 的 8 个月

在数据集分割后，我们可以使用 TimesFM 进行预测。为此，我们需要从 Hugging Face 加载模型并设置以下参数：

+   _horizon*len* – 这是我们在之前定义的预测范围。

+   _context*len* – 模型可以关注序列中的多少项（任何正整数，最多 512）。

+   剩余的超参数必须固定，因为 200M 模型期望输入补丁为 32，输出补丁为 128，20 层，模型维度为 1200。

```py
tfm = timesfm.TimesFm(
    context_len=512,
    horizon_len=FORECAST_HORIZON,
    input_patch_len=32,
    output_patch_len=128,
    num_layers=20,
    model_dims=1280,
    backend="cpu",
)
tfm.load_from_checkpoint(repo_id="google/timesfm-1.0-200m")

forecast_df = tfm.forecast_on_df(
    inputs=train.loc[:,[TIME_COL, 'unique_id', TARGET]].rename(columns={TIME_COL:'ds'}),
    freq=FREQ,
    value_name=TARGET,
    num_jobs=-1,
)
```

一旦预测完成，我们可以绘制真实值和预测值，并检查访问量最多的前 3 个序列。

![图 5：TimesFM 预测与实际值对比（图片由作者提供）](img/f96ac4ba3e46244ce1797a00deced021.png)

图 5：TimesFM 预测与实际值对比（图片由作者提供）

图 5 显示，TimesFM 在预测前两个序列时遇到了困难，尤其是第一个序列中的大幅下降。第三个序列看起来要好得多，实际值和预测值之间几乎完美重叠。也值得提到的是，实际值始终在预测区间内。

在获得 TimesFM 的预测后，我们现在可以加载由 TiDE、Chronos 和 Moirai 生成的预测，并计算用于比较的预测性能指标。为了更好的可解释性，我们使用了平均绝对百分比误差（MAPE）作为我们的比较指标。

![图 6：TimesFM、MOIRAI、Chronos 和 TiDE 之间的 MAPE 比较（图片由作者提供）](img/45387995501d164edb8008a74874eaf3.png)

图 6：TimesFM、MOIRAI、Chronos 和 TiDE 之间的 MAPE 比较（图片由作者提供）

如图 6 所示，在 8 个月中有 4 个月 TimesFM 的 MAPE 最低，这表明其性能与 Chronos 相似，Chronos 是我们迄今为止研究的最准确的基础模型。

我们还在 4 个大型私有数据集上测试了所有模型，结果与我们在这篇文章中报告的一致。对于基础模型来说，使用私有数据集进行测试非常重要，因为存在风险，即用于评估的特定公共数据集可能是模型原始训练数据的一部分。如果是这样，我们就会在评估过程中引入偏差。

## 结论

在这篇文章中，我们探讨了 Google 开发的时间序列预测基础模型 TimesFM。我们的分析表明，TimesFM 在公共数据集上优于 TiDE，并且与 Chronos 的表现相似。在 TiDE 的情况下，模型可以访问外部信息，并且专门针对这个数据集进行训练。尽管如此，TimesFM 在 8 个月中有 6 个月的表现优于 TiDE。值得注意的是，我们没有对 TiDE 进行任何超参数调整，这可能会提高其性能。至于 Chronos，由于两个模型都可以访问相同的信息，我们预计它们的表现将相似，这也是事实。然而，在 8 个月中有 4 个月，Chronos 的 MAPE 略低于 TimesFM。

时间序列预测中的基础模型领域似乎正在趋同，这与我们在语言任务中观察到的大型模型类似。随着数据集的增大和模型的复杂化，性能的边际提升开始减少。我们特别关注两个关键方面：1) 如何在时间序列预测的背景下有效地微调这些模型，因为它在语言任务中已被证明是成功的，2) 需要一个更好的评估框架来评估这类模型。

## 关于我

人工智能领域的连续创业者和领导者。我为商业开发人工智能产品，并投资于专注于人工智能的初创企业。

[ZAAI 创始人](http://zaai.ai/) | [领英](https://www.linkedin.com/in/luisbrasroque/) | [X/Twitter](https://x.com/luisbrasroque)

## 参考文献

[1] Abhimanyu Das, Weihao Kong, Rajat Sen, Yichen Zhou. 时间序列预测的基础模型：仅解码器模型。arXiv:2310.10688, 2023。

[2] Yuqi Nie, Nam H. Nguyen, Phanwadee Sinthong, Jayant Kalagnanam. 时间序列价值 64 个词：使用 Transformer 进行长期预测。arXiv:2211.14730, 2022。
