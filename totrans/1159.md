# 生成式 AI 时代的时间序列预测：让梯度提升像 LLMs 一样表现

> 原文：[`towardsdatascience.com/time-series-forecasting-in-the-age-of-genai-make-gradient-boosting-behaves-like-llms-674d9e22e1ce`](https://towardsdatascience.com/time-series-forecasting-in-the-age-of-genai-make-gradient-boosting-behaves-like-llms-674d9e22e1ce)

![David Menidrey 在 Unsplash 上的照片](img/52d829bb5dbddce25b058909f0cde83b.png)

图片由[David Menidrey](https://unsplash.com/@cazault?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供

生成式 AI 和大型语言模型（LLMs）的兴起吸引了整个世界的目光，并在各个领域引发了一场革命。虽然这类技术的首要关注点是文本序列，但现在人们正在进一步关注扩展其能力，以处理和加工超越文本输入的数据格式。

就像在大多数 AI 领域一样，时间序列预测也未能免受 LLMs 出现的影响，但这可能对所有领域都是一个巨大的机遇。时间序列建模通常更像是一门艺术，其结果高度依赖于先前的领域知识和适当的调整。相反，LLMs 因其任务无关性而受到赞赏，它们在利用其知识解决来自不同领域的多样化任务方面具有巨大的潜力。从这两个领域的结合中，时间序列预测模型的新前沿可以诞生，未来它将能够实现以前难以想象的结果。

![作者提供的图片](img/b9cb16f5b54b484291a299973aa71afe.png)

[作者提供的图片]

深度学习在时间序列预测中的应用并不新鲜。随着论文“*Attention is All You Need*”的发表，transformers 开始在各种领域得到应用，包括时间序列预测。由于 LLMs 是基于 transformer 架构的，这些网络的主要挑战之一是克服数值数据序列中语义的缺失。这对于基于语义的应用（如 NLP，即使我们重新排列句子中的某些单词，句子的语义意义在很大程度上仍然得到保留）通常不是一个大问题，而对于时间序列来说则是一个麻烦，这对未来 LLMs 的发展构成了巨大的挑战。

在这篇文章中，我们并不旨在革命性地改变时间序列预测生态系统或提出一种革命性的生成式方法。相反，我们退后一步，试图理解如何使用标准机器学习模型进行零样本时间序列预测，并意识到简单的方法在时间序列预测中往往优于更复杂的方法。

* * *

当思考时间序列预测基准时，首先想到的是[Makridakis 竞赛](https://en.wikipedia.org/wiki/Makridakis_Competitions)（M1 [1]，M3 [2]，M4 [3]）。Makridakis 竞赛旨在使用真实世界数据集评估各种预测方法，展示它们在现实世界场景中的有效性。从 1982 年启动的第一届开始，经典的统计时间序列预测方法往往占据主导地位。随着时间的推移，举办了新的版本，新的预测方法也浮出水面，如混合和集成方法。

尤其是梯度提升模型，它们在与其他方法相比时表现出其优越性。它们的快速训练能力、低数据预处理和解释能力使它们成为时间序列预测中数据科学的瑞士军刀。同时，线性基线和统计方法通常为集成策略提供了很好的替代方案或候选方案。

* * *

### 基于时间序列的迁移学习

**我们的目标是使用在不同数据源上训练的预测模型进行未见时间序列的预测，而不需要重新训练或调整**。这意味着来自不同领域的时间序列可以共享一些共同特征。这种技术通常也被称为迁移学习，一般指的是模型适应新任务（在我们的场景中预测新的时间序列）的能力，而无需进一步训练。

这种方法在各种领域都已被证明非常有效，包括计算机视觉和自然语言处理（NLP）。当数据稀缺或从零开始开发模型所需的时间过长时，它成为了一个颠覆性的变革。然而，必须注意确保数据集分布之间的相似性。如果训练域显著不同，那么与使用特定方法建模目标相比，这可能会对模型的预测能力产生不利影响。

让我们看看迁移学习在实际中的应用...

作为第一步，我们直接下载并存储 M3 和 M4 数据集：

```py
from datasetsforecast.m3 import M3
from datasetsforecast.m4 import M4

df_m4, _, _ = M4.load(directory='./', group='Monthly')
df_m3, _, _ = M3.load(directory='./', group='Monthly')
df_m4['unique_id'] = df_m4['unique_id'].factorize()[0]
df_m3['unique_id'] = df_m3['unique_id'].factorize()[0]
```

> [Makridakis 竞赛](https://en.wikipedia.org/wiki/Makridakis_Competitions)是由[国际预测研究所](https://forecasters.org/about/us/)组织的，这使得竞赛数据对任何人免费开放，用于研究/传播目的，无需进一步许可（如[此处](https://forecasters.org/resources/time-series-data/)所述）。

然后我们实例化一个递归预测模型实例，选择任何模型作为基础估计器，并在整个 M4 数据集上使用全局方法进行第一次训练。使用全局预测方法时，我们指的是一个考虑所有提供的时间序列同时构建的单个预测模型，以实现更好的泛化，捕捉系统中的共同模式（除了更好的资源管理和可维护性之外）。

```py
import lightgbm as lgb
from tspiral.forecasting import ForecastingCascade

model = ForecastingCascade(
    lgb.LGBMRegressor(random_state=42, n_jobs=-1, verbose=0),
    lags=range(1,12+1),
    groups=[0],
    target_standardize=True,
).fit(df_m4[['unique_id']], df_m4['y'])
```

最后，我们在 M3 数据集上对训练好的模型进行评估，将其分为不同的折，并使用之前在 M4 上训练的模型（*通用模型*）进行预测。同时，我们也在 M3 的每个折上拟合相同的模型，并使用它对相应的测试部分进行预测（*特定模型*）。

![[图片由作者提供]](../Images/b88f1bd544d1c5503149af4f7a787108.png)

[图片由作者提供]

```py
from sklearn.base import clone
from tspiral.model_selection import TemporalSplit

CV = TemporalSplit(4, test_size=12, gap=12)
preds = []
for i, (train_id, test_id) in enumerate(
    CV.split(df_m3['y'], None, df_m3['unique_id'])
):

    preds.append(
        df_m3.iloc[test_id].assign(
            cv_fold = i+1,
            model_specific = clone(model).fit(
                df_m3[['unique_id']].iloc[train_id], 
                df_m3['y'].iloc[train_id]
            ).predict(
                X=df_m3[['unique_id']].iloc[test_id],
                last_X=df_m3[['unique_id']].iloc[train_id],
                last_y=df_m3['y'].iloc[train_id],
            ),
            model_general = model.predict(
                X=df_m3[['unique_id']].iloc[test_id],
                last_X=df_m3[['unique_id']].iloc[train_id],
                last_y=df_m3['y'].iloc[train_id],
            )
    )

preds = pd.concat(preds, axis=0, ignore_index=True).dropna()
```

### 结果

到目前为止，我们只需要计算预测误差。测试折上的平均均方根误差被选为误差度量。

![来自各种方法的测试数据上的预测误差。也报告了虚拟方法的预测误差，作为良好度的衡量标准。[图片由作者提供]](../Images/ec21f865285537c9792aae2b8226339d.png)

来自各种方法的测试数据上的预测误差。也报告了虚拟方法的预测误差，作为良好度的衡量标准。[图片由作者提供]

![来自各种方法的测试数据上的预测误差。也报告了虚拟方法的预测误差，作为良好度的衡量标准。[图片由作者提供]](../Images/58e6379936879c6fc175f0bb42a2353a.png)

来自各种方法的测试数据上的预测误差。也报告了虚拟方法的预测误差，作为良好度的衡量标准。[图片由作者提供]

在 M4 上训练一个*[LGBMRegressor](https://lightgbm.readthedocs.io/en/latest/pythonapi/lightgbm.LGBMRegressor.html)*和一个 _[SGDRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.SGDRegressor.html)_，并在 M3 上直接进行推理（*通用模型*）比使用在 M3 上训练的相同模型进行推理（*特定模型*）表现更好。

### 摘要

在这篇文章中，我们提出了一种在真实世界数据集上应用零样本预测的实用方法。通过应用简单的迁移学习方法，我们展示了如何使用经典的机器学习模型进行预测而无需进一步训练。由于该方法在所选数据集上取得了成功的结果，但这并不意味着它可以在任何地方都有效。**应用零样本预测可能很困难，但如今大量免费数据集的可用性可以是一个值得尝试的好方法。特别是随着用于时间序列预测的 LLMs（大型语言模型）的兴起，记住如何通过经典方法不费吹灰之力地实现相同的结果是一个值得考虑的宝贵观点**。

* * *

### 参考文献

[1] Makridakis, Spyros, et al. (1979). Accuracy of Forecasting: An Empirical Investigation. *《皇家统计学会会刊. A 系列（一般）》*，第 142 卷，第 2 期，第 97–145 页\. [`doi.org/10.2307/2345077`](https://doi.org/10.2307/2345077).

[2] Makridakis, S., & Hibon, M. (2000). The M3-Competition: Results, conclusions and implications. *《国际预测杂志》*，第 16 卷(4)，451–476\. [`doi.org/10.1016/S0169-2070(00)00057-1`](https://doi.org/10.1016/S0169-2070(00)00057-1).

[3] 马克里达基斯，S.，斯皮利奥蒂斯，E.，和阿西马科普洛斯，V. (2019). M4 竞赛：10 万个时间序列和 61 种预测方法。*《国际预测杂志》*，*36*(1)，54–74\. [`doi.org/10.1016/j.ijforecast.2019.04.014`](https://doi.org/10.1016/j.ijforecast.2019.04.014).

* * *

**[检查我的 GitHub 仓库](https://github.com/cerlymarco/MEDIUM_NoteBook)**

保持联系：[领英](https://www.linkedin.com/in/marco-cerliani-b0bba714b/)
