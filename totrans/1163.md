# TimeGPT 与 TiDE：零样本推理是预测的未来还是仅仅炒作？

> 原文：[`towardsdatascience.com/timegpt-vs-tide-is-zero-shot-inference-the-future-of-forecasting-or-just-hype-9063bdbe0b76`](https://towardsdatascience.com/timegpt-vs-tide-is-zero-shot-inference-the-future-of-forecasting-or-just-hype-9063bdbe0b76)

*本文与 Rafael Guedes 共同撰写。*

## 引言

预测是学术研究和工业应用中人工智能（AI）的核心领域之一。实际上，它可能是我们在所有行业中都能找到的最普遍的挑战之一。准确预测未来的销售量和市场趋势对于企业优化其计划流程至关重要。这包括提高贡献利润率、最小化浪费、确保充足的库存水平、优化供应链和整体改善决策。

开发一个预测模型代表了一个复杂且多方面的挑战。它需要深入理解最先进的（SOTA）预测方法和它们所应用的特定业务领域。此外，预测引擎将作为组织中的一个关键基础设施，支持跨各个部门的广泛流程。例如：

+   **市场团队**利用该模型来告知关于未来时期（如下个月或季度）投资分配的战略决策。

+   **采购团队**利用该模型来就向供应商的采购数量和时间做出明智的决策，优化库存水平并减少浪费或短缺。

+   **运营团队**使用预测来优化生产线。他们可以部署资源和劳动力以满足预期的需求，同时最小化运营成本。

+   **财务团队**依赖该模型进行预算编制，使用预测数据来预测月度财务需求并相应地分配资源。

+   **客户服务团队**使用预测来预测客户咨询量，使团队能够调整人员配置，同时确保高质量的客户服务和最小化等待时间。

最近在预测领域的进步也受到了在各个领域，包括文本（例如，ChatGPT）、文本到图像（例如，Midjourney）和文本到语音（例如，Eleven Labs）等基础模型成功发展的推动。这些模型的广泛应用导致了像 TimeGPT [1]这样的模型的出现，这些模型通过零样本推理在先前未见过的数据上生成预测。这些模型利用了与它们的文本、图像和语音前辈相似的方法和架构。一个通用的预训练模型将构成解决预测任务的一个范式转变。这将使组织更容易采用，降低计算复杂性，并使整体预测更加准确。

在本文中，我们深入解释了 TimeGPT 可能的架构。我们还涵盖了允许模型进行零样本推理的主要组件。在理论概述之后，我们接着将 TimeGPT 应用到特定的用例和数据集上。我们涵盖了实际实施细节，并对模型的性能进行了彻底分析。最后，我们比较了 TimeGPT 与 TiDE [2] 的性能，TiDE 是一个“令人尴尬”简单的 MLP，在预测用例中击败了 Transformer。

![图 1：TimeGPT（作者与 DALL-E 合作制作）](img/d1fa934f38cc9b5264470c0202b8093d.png)

图 1：TimeGPT（作者与 DALL-E 合作制作）

如往常一样，代码可在我们的 [GitHub](https://github.com/zaai-ai/lab) 上找到。

## TimeGPT

TimeGPT [1] 是第一个用于时间序列预测的基础模型，其特点在于能够在多个领域进行泛化。它能够在训练阶段使用的数据集之外的数据集上产生精确的预测。最近，围绕时间序列预测基础模型的研究领域经历了显著的增长。值得注意的近期贡献包括卡内基梅隆大学（CMU）的研究者开发的 "MOMENT" [3]，来自谷歌的 "TimesFM" [4]，摩根士丹利和 ServiceNow 的合作项目 "Lag-Llama" [5]，以及 Salesforce 的 "Moirai" [6]。我们计划在未来介绍其他用于时间序列预测的基础模型。

TimeGPT 利用迁移学习在零样本推理设置中表现出色。它使用来自大量公开可用数据集的 1000 亿个数据点进行训练，这些数据集涵盖了各种领域，如经济学、人口统计、医疗保健、天气、物联网传感器数据、能源、网络流量、销售、交通和银行。

领域的广泛多样性使得模型能够捕捉复杂的模式，如多个季节性、不同长度的周期和不断发展的趋势。此外，数据集表现出各种噪声水平、异常值、漂移和其他特征。有些数据集包含具有规律模式的无污染数据，而其他数据集则包含意外事件和行为，其中趋势和模式可能会随时间波动。这些挑战为模型提供了许多学习场景，从而提高了其鲁棒性和泛化能力。

![图 2：TimeGPT 在不同大小和粒度的公共数据集集合上进行了训练，以准确预测未见的时间序列而无需重新训练（来源）](img/6a5186afbd2d8d07651897b76f01d039.png)

图 2：TimeGPT 在不同大小和粒度的公共数据集集合上进行了训练，以准确预测未见的时间序列而无需重新训练（[来源](https://arxiv.org/pdf/2310.03589.pdf)）。

## 架构

TimeGPT 是一个基于 Transformer 的模型，专门设计用于时间序列预测，它在一个编码器-解码器架构中结合了自注意力机制。通过利用自注意力机制，它可以动态地权衡时间序列中不同点的显著性。

模型接收历史值窗口（*y*）和外生协变量（*x*）作为输入。协变量可能包括额外的时序数据和/或表示特定事件（如公共假日）的二进制变量。这些输入通过整合局部位置嵌入增加了序列信息。这使得模型能够意识到时间依赖性。虽然作者没有明确说明，但我们认为所有输入在位置编码之后都被连接起来，从而产生最终输入以供编码器使用。

![图 3：将位置嵌入添加到输入数据中并将所有输入连接成一个最终输入向量的过程（图片由作者提供）](img/168fd9f4327e13f59cabf2ed2ec49e92.png)

图 3：将位置嵌入添加到输入数据中并将所有输入连接成一个最终输入向量的过程（图片由作者提供）

位置编码也没有由作者定义。我们假设他们使用了基础 Transformer 架构论文[7]中的正弦和余弦函数。这些函数以变化的频率为特征，但与输入数据保持相同的维度性。

![方程 1：生成位置嵌入的正弦和余弦函数，其中*pos*是位置，*i*是位置编码的维度，_dmodel*是向量的总维度。](img/026466536e6d237bc474f381e33ece7f.png)

方程 1：生成位置嵌入的正弦和余弦函数，其中*pos*是位置，*i*是位置编码的维度，_dmodel*是向量的总维度。

一旦添加了位置编码，输入向量就被引入到编码器中。在编码器内部，多头注意力层评估并分配权重给输入序列中的各个元素，反映了它们的相对重要性。随后，这种表示被一个全连接的前馈网络处理。它允许生成一个能够捕捉序列中元素之间更复杂关系的表示。然后，输出被送入架构的解码器部分。

![图 4：编码器接收输入和位置编码相加的结果向量，并生成一个新向量以供解码器使用（图片由作者提供）](img/2ab81615dd0fd22519679df58c2e6ea2.png)

图 4：编码器接收输入和位置编码相加的结果向量，并生成一个新向量以供解码器使用（图片由作者提供）

除了处理编码器的输出外，解码器在自回归过程中运行。它在产生后续时间步(*i+1*)的预测之前，结合了先前生成的输出。它利用注意力机制来捕捉编码器产生的隐藏状态和先前生成的输出之间的复杂关系。这种方法使解码器能够有效地综合编码器表示中封装的上下文和序列信息，并通过其自身的迭代预测来实现。

![图 5：解码器接收编码器的输出和先前预测的位置编码作为输入（图片由作者提供）](img/e0fc02af37861da678afa3e0bf86bf5d.png)

图 5：解码器接收编码器的输出和先前预测的位置编码作为输入（图片由作者提供）

最后，线性层负责将解码器的输出映射到与预测范围(*h*)长度相同的值向量。

![图 6：一个线性层接收解码器的输出作为输入，并产生与预测范围相同的维度的最终预测（图片由作者提供）](img/86ca7852273aed74c5b85d46b3cab0f3.png)

图 6：一个线性层接收解码器的输出作为输入，并产生与预测范围相同的维度的最终预测（图片由作者提供）

TimeGPT 可以生成潜在结果的概率分布，即预测区间的估计。作者们基于历史误差的一致性预测[8]来估计预测区间。与传统方法不同，一致性预测不需要分布假设，并且可以通过以下方式实现：

1.  创建*M*个训练和校准集；

1.  使用模型对每个校准集进行预测；

1.  对于每个预测范围*h*，计算模型预测值与校准集中实际结果之间的绝对残差值。这些计算出的残差值被称为非一致性得分。

1.  我们为每个预测范围*h*从非一致性得分的分布中选择一个特定的分位数。所选分位数决定了预测区间的覆盖水平，较高的分位数会导致更宽的区间。

预测区间由预测值±最终非一致性得分给出。

![图 7：一致性预测过程（图片由作者提供）](img/2fc915f0481d3b2752f69e9912920268.png)

图 7：一致性预测过程（图片由作者提供）

## TimeGPT 与 TiDE：在实际用例中的比较

在本节中，我们将使用 TimeGPT 通过我们客户的真实世界数据集来预测销售。随后，我们将使用相同的时间截止日期来比较 TimeGPT 与 TiDE 的预测性能。

TiDE [2] 是一种新颖的多变量时间序列模型，可以使用静态协变量（例如，产品的品牌）和预测范围内的已知或未知动态协变量（例如，产品的价格）来生成准确的预测。与复杂架构的 Transformer 不同，TiDE 基于简单的编码器-解码器架构，其中包含残差连接：

+   **编码器**负责将时间序列的过去目标值和协变量映射到特征的单个密集表示。首先，**特征投影**降低了动态协变量的维度。然后，**密集编码器**接收特征投影的输出，与静态协变量和过去值连接，并将它们映射到单个嵌入表示。

+   **解码器**接收嵌入表示并将其转换为未来的预测。**密集解码器**将嵌入表示映射到预测范围中每个时间步的向量。之后，**时间解码器**将密集解码器的输出与该时间步的投影特征相结合，以生成预测。

+   最后，**残差连接**将回望线性映射到与预测范围大小相同的向量，并将其添加到时间解码器的输出中，以生成最终的预测。

![图 8：TiDE 架构（来源）](img/1ba52b772e817dd1423ba7c0c67e96da.png)

图 8：TiDE 架构 ([来源](https://arxiv.org/pdf/2304.08424.pdf))

数据集包含 195 个独特的时间序列，每个序列详细说明了针对美国市场的每周销售数据。除了历史销售数据外，数据集还包括两种类型的营销事件信息。我们纳入了美国公共假日和二进制季节性特征来增强数据集，在这种情况下，包括周和月标识符。预测范围是 16 周，即我们想要预测未来 16 周。

我们首先导入库：

```py
import matplotlib.pyplot as plt
import os
import pandas as pd
import utils

from nixtlats import TimeGPT
from nixtlats.date_features import CountryHolidays
from dotenv import load_dotenv
from sklearn.preprocessing import MinMaxScaler, OrdinalEncoder

load_dotenv()
```

然后，我们通过提供 TimeGPT 令牌来初始化 TimeGPT 类。您可以从 Nixtla 网站请求一个。

```py
timegpt = TimeGPT(token = os.environ.get("TIMEGPT_KEY"))
timegpt.validate_token()
```

> INFO:nixtlats.timegpt:快乐预测！ :)，如果您有任何问题或需要支持，请通过电子邮件 [[email protected]](/cdn-cgi/l/email-protection#2b445b586b4542535f474a054244) 联系我们。

在验证身份验证令牌后准备加载数据集时，请确保以下事项：

+   目标变量应该是数值型且没有缺失值。

+   确保日期序列从开始日期到结束日期之间没有空缺。

+   日期列必须是以 Pandas 可识别的格式。

+   根据文档，数据归一化是在内部处理的。因此，您可以跳过该步骤。

+   对于预测多个时间序列，请包含一个列来唯一标识每个序列，该列将在预测函数中用作参数。

+   外生特征需要一个单独的数据集来处理预测范围。

```py
# read data frame and parse dates as datetime
df = pd.read_csv('data/data.csv', parse_dates=['delivery_week'])
```

如前所述，为了增强数据集，我们添加了表示周和月的二进制季节性特征，如下所示：

```py
# add week and month to df
df['week'] = df['delivery_week'].dt.isocalendar().week
df['month'] = df['delivery_week'].dt.month

# one hot encode week and month
df = pd.get_dummies(df, columns=['week', 'month'], dtype=int)
```

现在，我们可以截断我们的数据集以供 TimeGPT 进行预测。此外，我们将在预测期内创建一个包含实际销售数据和相应外生特征的保留集。

```py
# Truncate data frame 
forecast_df = df[df['delivery_week'] < "2023-10-16"]

# Let's use the last x weeks of actuals for the holdout set 
holdout_df = df[(df['delivery_week'] >= "2023-10-16") &amp; (df['delivery_week'] <= "2024-02-05")]
```

在分割数据后，我们可以将训练集和保留集输入到`forecast()`函数中。我们需要设置以下参数：

+   `df` – 包含历史数据的 DataFrame

+   `time_col` – 包含时间信息的列

+   `target_col` – 包含历史数据的列

+   `X_df` – 包含预测期外生特征的 DataFrame

+   `date_features` – 允许指定新的外生特征，如美国的公共假日

+   `h` – 定义预测期

+   `level` – 预测区间（80%置信度）

+   `freq` – 数据的频率，在我们的案例中，它是每周一

+   `id_col` – 在多元场景中识别每个时间序列的列

+   `model` – TimeGPT 有两个模型，一个用于短期，另一个用于长期。当预测期中有多个季节周期时，应使用长期模型。

+   `add_history` – 返回历史数据中的拟合值

```py
# create list with seasonal exogenous features
EXOGENOUS_FAETURES = [x for x in df.columns if ('week_' in x) | ('month_' in x)]

timegpt_fcst_ex_vars_df = timegpt.forecast(
    df=forecast_df[['unique_id', 'delivery_week', 'target', 'marketing_events_1', 'marketing_events_2']+EXOGENOUS_FAETURES],
    time_col='delivery_week',
    target_col='target',
    X_df=holdout_df[['unique_id', 'delivery_week', 'marketing_events_1', 'marketing_events_2']+EXOGENOUS_FAETURES],
    date_features=[CountryHolidays(['US'])],
    h=17,
    level=[80],
    freq='W-MON',
    id_col='unique_id',
    model='timegpt-1',
    add_history=True,
    )
```

预测只需几分钟即可运行。然后它返回一个包含历史数据拟合值和预测期预测值的 DataFrame。它还返回预测中外生协变量的重要性。

```py
timegpt.weights_x.head(10).sort_values(by='weights').plot.barh(x='features', y='weights')
plt.title('Feature Importance - top 10')
plt.show()
```

在我们的案例中，我们提取了十个最重要的协变量，这表明营销活动具有最高的重要性。相反，季节性和假日协变量具有残余的重要性。

![图 9：TimeGPT 外生协变量重要性（图片由作者制作）](img/95ee967c4b54464792f3bbfbcda80c99.png)

图 9：TimeGPT 外生协变量重要性（图片由作者制作）

由于我们设置了`add_history=True`，我们可以绘制拟合值和预测值。我们选择了保留集中交易量最高的六个序列。它们对业务更为相关，并且可能更容易预测，因为它们具有更稳定的模式。

```py
# get series ordered by volume in a descending way
series = holdout_df.groupby('unique_id')['target'].sum().reset_index().sort_values(by='target', ascending=False)['unique_id'].tolist()

timegpt.plot(
    forecast_df[['unique_id', 'delivery_week', 'target']], 
    timegpt_fcst_ex_vars_df,
    time_col='delivery_week',
    target_col='target',
    unique_ids=series[:6],
    level=[80], 
)
```

![图 10：TimeGPT 拟合值和预测（图片由作者提供）](img/549fa0c6005e911a5e6b4c0667186ae5.png)

图 10：TimeGPT 拟合值和预测（图片由作者提供）

图 10 显示，拟合值与实际值吻合良好，但预测结果不一致。它们在大多数序列中显示出均匀的模式，除了一个案例（我们可以在右上角找到它）。此外，所有预测都显示出连续的意外峰值，这是我们未曾预料到的。

在从 TimeGPT 获得预测后，我们现在可以加载由 TiDE 生成的预测，并计算用于比较的预测性能指标。我们使用了平均绝对百分比误差（MAPE）作为比较指标，以保持保密性并防止实际销售量的泄露。

```py
# load the forecast from TiDE and TimeGPT
tide_model_df = pd.read_csv('data/tide.csv', parse_dates=['delivery_week'])
timegpt_fcst_ex_vars_df = pd.read_csv('data/timegpt.csv', parse_dates=['delivery_week'])

# merge data frames with TiDE forecast and actuals
model_eval_df = pd.merge(holdout_df[['unique_id', 'delivery_week', 'target']], tide_model_df[['unique_id', 'delivery_week', 'forecast']], on=['unique_id', 'delivery_week'], how='inner')

# merge data frames with TimeGPT forecast and actuals
model_eval_df = pd.merge(model_eval_df, timegpt_fcst_ex_vars_df[['unique_id', 'delivery_week', 'TimeGPT']], on=['unique_id', 'delivery_week'], how='inner')

utils.plot_model_comparison(model_eval_df)
```

![图 11：TiDE 和 TimeGPT 之间 MAPE 的比较（图片由作者提供）](img/9a280abb919db2803e6c80131d013e8e.png)

图 11：TiDE 和 TimeGPT 之间的 MAPE 比较（图片由作者提供）

如图 11 所示，与 TimeGPT 相比，TiDE 在 16 周中的 15 周对 195 个时间序列的平均 MAPE 更低。尽管这两个模型都可以访问相同的信息，但 TimeGPT 的零样本推理并没有能够击败我们微调的模型。

## 结论

在当今竞争激烈的市场环境中，预测的重要性不容小觑。有效的预测方法是追求运营卓越的组织的关键，它使他们能够更有效地规划和管理工作。

在本文中，我们探讨了时间序列预测领域最近的一项创新——基础模型的发展。这些模型旨在让缺乏开发 SOTA 模型所需专业知识的组织能够民主化访问复杂算法。虽然这一举措很有前景，但我们的分析表明，它仍然未能提供准确的预测。具体来说，在零样本推理场景中，TiDE 显著优于 TimeGPT。

然而，看到 AI 公司努力推动预测领域的边界是令人鼓舞的。尽管其他领域，如计算机视觉和 NLP，已经获得了越来越多的关注，但预测对于组织的重要性不应被忽视。

## 关于我

连续创业者和 AI 领域的领导者。我为商业开发 AI 产品，并投资于专注于 AI 的初创企业。

[ZAAI 创始人](http://zaai.ai/) | [LinkedIn](https://www.linkedin.com/in/luisbrasroque/) | [X/Twitter](https://x.com/luisbrasroque)

## 参考文献

[1] Garza, A.，& Mergenthaler-Canseco, M. (2023). *TimeGPT-1*. Retrieved from arXiv:2310.03589.

[2] Abhimanyu Das，Weihao Kong，Andrew Leach，Shaan Mathur，Rajat Sen，Rose Yu. (2023) Long-term Forecasting with TiDE: Time-series Dense Encoder. arXiv:2304.08424.

[3] Goswami, M.，Szafer, K.，Choudhry, A.，Cai, Y.，Li, S.，& Dubrawski, A. (2024). *MOMENT: A Family of Open Time-series Foundation Models*. Retrieved from arXiv:2402.03885 (cs.LG).

[4] Das, A.，Kong, W.，Sen, R.，& Zhou, Y. (2024). *A decoder-only foundation model for time-series forecasting*. Retrieved from arXiv:2310.10688 ([cs.CL](http://cs.CL)).

[5] Rasul, K.，Ashok, A.，Williams, A. R.，Ghonia, H.，Bhagwatkar, R.，Khorasani, A.，Darvishi Bayazi, M. J.，Adamopoulos, G.，Riachi, R.，Hassen, N.，Biloš, M.，Garg, S.，Schneider, A.，Chapados, N.，Drouin, A.，Zantedeschi, V.，Nevmyvaka, Y.，& Rish, I. (2024). *Lag-Llama: Towards Foundation Models for Probabilistic Time Series Forecasting*. Retrieved from arXiv:2310.08278 (cs.LG).

[6] Woo, G.，Liu, C.，Kumar, A.，Xiong, C.，Savarese, S.，& Sahoo, D. (2024). *Unified Training of Universal Time Series Forecasting Transformers*. Retrieved from arXiv:2402.02592 (cs.LG).

[7] Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, L., & Polosukhin, I. (2017). *注意力即所需*. 从 arXiv:1706.03762 获取.

[8] Stankeviciute, K., Alaa, A. M., & van der Schaar, M. (2021). *同构时间序列预测*. 见 *神经信息处理系统进展* (第 34 卷, 第 6216–6228 页).
