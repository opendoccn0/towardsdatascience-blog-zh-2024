# 分位数损失简介，又称弹珠损失

> 原文：[`towardsdatascience.com/an-introduction-to-quantile-loss-a-k-a-the-pinball-loss-33cccac378a9`](https://towardsdatascience.com/an-introduction-to-quantile-loss-a-k-a-the-pinball-loss-33cccac378a9)

关于回归评估指标的文章有很多，例如 MSE、MAE、RMSE 等。当我们关注均值或中位数预测时，这些指标非常重要。然而，当我们想要训练我们的模型关注分布中的其他位置时，我们必须使用不同的指标，这在数据科学博客文章中并不经常描述。

在这篇文章中，我们将探讨分位数损失，也称为弹珠损失，这是分位数回归中的首选指标。

## 几个定义以帮助我们开始

在解释分位数损失之前，让我们快速回顾几个定义，以确保我们处于同一页面上。

让我们从简单的一个开始。属于**回归**类型的算法预测一个连续变量，例如，它们预测温度、股票价格、最新 iPhone 的需求等。

现在是时候从统计学中复习一下了。一个**α分位数**是一个将一组数字分割的值，使得α × 100%的数字小于或等于这个值，而剩余的(1 − α) × 100%的数字大于或等于这个值。

为了使其更具体，第 50 个分位数（中位数）将数据分割，使得一半的值低于它，而另一半高于。同样，第 10 个分位数表示我们可以在其中找到 10%的数据的点，而第 90 个分位数表示我们预计可以看到 90%的数据的点。

结合之前提到的两个想法，**分位数回归**是一种回归分析方法，用于估计目标变量的条件分位数。因此，它比均值提供了更全面的变量关系视图。

让我们来看一个例子。假设我们有一个预测苹果明天需求的分位数回归模型。我们的模型预测第 90 个分位数是 100，这意味着根据模型，实际需求为 100 或以下的概率为 90%。

## 分位数损失的直觉

在查看损失函数的公式或图表之前，让我们首先培养一些关于如何评估分位数（或概率）预测的直觉。为了说明，考虑之前的例子：

> 如果 90 个分位数的预测是 100，这表明实际需求为 100 或以下的概率为 90%。

对于这样的预测，我们预计在 90%的情况下需求会低于 100。鉴于这种关于概率的陈述，这种预测应该比高估需求（或任何其他值）受到更高的惩罚。这暗示了分位数损失是一个非对称损失函数。

此外，按照这个逻辑，低估的惩罚应该随着更高分位数的增加而增加。因此，分位数越高，分位数损失对低估的惩罚就越大，对高估的惩罚就越小。

让我们现在考虑分位数范围的另一个极端。100 的第 10 个分位数预测表明，90%的时间，我们预计实际值将高于 100。因此，第 10 个分位数的损失函数应该对高估真实值比低估它施加更大的惩罚。这将反映准确捕捉分布中较低值的重要性。

## 公式

现在我们已经建立了一些直觉，让我们来看一下分位数损失的公式：

![图片](img/965d20fbe24e06a6f529c19a5f98f482.png)

其中α是分位数，y 是实际值，y_hat 是预测值，(y – y_hat)是预测误差。第一种情况（行）表示低估，而第二种对应高估。

现在为了使其更直观，让我们检查显示第 10 个、第 50 个和第 90 个分位数的损失函数的图表。我们可以使用以下代码片段生成这样的图表：

```py
import numpy as np
import matplotlib.pyplot as plt

# Define the pinball loss function
def pinball_loss(y_true, y_pred, quantile):
    return np.where(y_true >= y_pred, quantile * (y_true - y_pred), (quantile - 1) * (y_true - y_pred))

# Generate a range of prediction errors
errors = np.linspace(-10, 10, 400)  
y_true = 0  

# Quantiles
quantiles = [0.1, 0.5, 0.9]
line_styles = ['-', '--', '-.']  

# Plotting
plt.figure(figsize=(10, 6))
for q, ls in zip(quantiles, line_styles):
    losses = pinball_loss(y_true, errors, q)
    plt.plot(errors, losses, linestyle=ls, label=f'Quantile {q*100:.0f}')

plt.axhline(0, color='gray', linestyle='--', linewidth=0.5)
plt.axvline(0, color='gray', linestyle='--', linewidth=0.5)
plt.xlabel('Prediction Error (y_true - y_pred)')
plt.ylabel('Pinball Loss')
plt.title('Pinball Loss for Different Quantiles')
plt.legend()
plt.grid(True)
plt.show()
```

![Image by author](img/4ff831344c797e13560089abe54e121b.png)

图片由作者提供

检查图表可得出以下结论：

+   虚线橙色线代表中位数。如图所示，该线在零点对称（完美预测）。换句话说，使用中位数对低估和高估赋予相同的权重。这也相当于使用 MAE 损失函数。

+   α < 0.5 的值使得高估的成本大大增加。因此，模型被激励去低估目标。

+   α > 0.5 的值使得低估的成本大大增加。因此，模型被激励去高估目标。

+   α离 0.5 越远，低估或高估的激励就越强。

+   分位数损失越低，模型的表现就越好。正如我们之前提到的，损失为 0 代表完美得分。

*备注：名称“弹球损失”来自损失函数的形状，类似于弹球在弹球机中弹跳的方式。*

让我们通过一个具体的例子来看一下所有这些是如何结合在一起的。假设我们感兴趣的是第 90 个分位数。损失函数将如下所示：

![图片由作者提供](img/badc863cab2714550d4472788d07b35f.png)

因此，对于α = 0.9，欠预测将被 0.9 的系数惩罚，而超预测将被应用 0.1 的系数。我们可以看到，在这种情况下，欠预测的惩罚比超预测严重 9 倍。因此，回归模型将更加关注欠预测，并且它倾向于更频繁地预测更高的值。

通常，我们可以预期这样的模型在大约 90%的情况下会高估，在剩余的 10%的情况下会低估。这正是 90 分位数所代表的。

在下面的图中，我们可以看到一个具体的分位数损失的例子。假设真实值为 100，预测误差为 5（无论是高估还是低估），欠预测的惩罚比高估严重 9 倍。

![作者提供的图像](img/b1b3904588ac9816e26ba9caeb7f614a.png)

作者提供的图像

对于其他极端情况，如第 10 个分位数，类似的计算可以轻松重复。

## 何时使用

既然我们已经了解了分位数/弹珠损失是什么，让我们考虑它的用例。我们知道它用于评估分位数回归和概率预测，但我们最初为什么要使用它呢？以下是一些例子：

+   **预测分位数** – 当我们想要预测分布的某些分位数而不是均值时。这在金融风险管理或天气预报等领域可能很有用。

+   **考虑损失的不对称性** – 在某些情况下，高估和低估的成本并不相等。例如，在供应链管理中，低估需求可能会导致销售额损失。另一方面，高估可能会导致库存过剩。我们可以使用分位数损失来优化这种不对称场景。

+   **预测区间** – 例如，在时间序列预测中，预测一个范围（例如，第 10 分位数和第 90 分位数之间）可能比点预测提供更有用的信息。

![Midjourney 生成的图像](img/a796e292e1e180dc7d9c28e12c37afbc.png)

Midjourney 生成的图像

## 总结

在本文中，我们介绍了分位数损失，它是什么，以及何时使用它。主要收获如下：

+   分位数损失是一个非对称、成本敏感的损失函数，用于训练预测目标变量分布特定分位数的模型。

+   对于中位数，它等同于 MAE。

+   α离 0.5 越远，对欠预测或超预测的激励就越强。

像往常一样，任何建设性的反馈都十分欢迎。您可以通过[LinkedIn](https://www.linkedin.com/in/eryklewinson/)、[Twitter](https://twitter.com/erykml1)或评论与我联系。您可以在[这里](https://github.com/erykml/medium_articles/blob/master/Statistics/quantile_loss.ipynb)找到本文中使用的代码。

到下次见面时 👋

您可能还对以下内容感兴趣：

> [**回归评估指标全面概述**](https://towardsdatascience.com/a-comprehensive-overview-of-regression-evaluation-metrics-6264af0926db)
> 
> [**机器学习顶级数据验证工具**](https://pub.towardsai.net/top-data-validation-tools-for-machine-learning-d45b38bb8d1f)
> 
> [**如何持续作为数据科学家发展**](https://towardsdatascience.com/how-to-keep-on-developing-as-a-data-scientist-3b33cdda853a)
> 
> [**利用 Rust 的速度将 Python 库安装速度快 100 倍**](https://towardsdatascience.com/use-rusts-speed-to-install-python-libraries-up-to-100-times-faster-f25489434337)

* * *

所有图片，除非另有说明，均为作者所有。
