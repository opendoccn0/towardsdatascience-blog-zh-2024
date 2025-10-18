# 解放概率的力量，预测你企业的未来 🚀

> 原文：[`towardsdatascience.com/unleash-the-power-of-probability-to-predict-the-future-of-your-business-558cf8b51bca`](https://towardsdatascience.com/unleash-the-power-of-probability-to-predict-the-future-of-your-business-558cf8b51bca)

![来源](img/c80b60fa4308ffd9e0e90515becf6dcf.png)

[来源](https://pixabay.com/)

## 简介

**厌倦了对未来的猜测？** 🤔

你来对地方了！我叫 Sabrine。我是一名应用数学工程师，在 AI 领域工作了 10 年，我在早期经历中努力将概率的力量带入现实世界。管理者喜欢图表、图形和 KPI，但他们从未要求使用概率来回答商业问题。

我一直觉得我们在学校学到的所有概率都被低估了，或者可能只是通过一些机器学习概念来使用。然而，概率可以是一个强大的工具来回答商业问题。

你不相信我？让我来展示给你看 🔐。

## 今日菜单 🍔

+   🍛 基本概率概念：事件、交集、并集、独立事件、条件概率、贝叶斯定理、著名的正态分布。

+   🥤 实践 Python 实现：使用 Python 模拟现实世界商业场景的动手示例。

+   🍰 行业应用：探索概率模型如何在风险管理、供应链和市场营销中驱动决策。

> 在深入研究概率之前，你可能想回顾一些重要的统计概念！我在这里总结了可以帮助你的两篇文章：[一些基本的统计概念](https://code.likeagirl.io/10-basic-statistics-concepts-for-data-analysts-7645902d572c) 和 [置信区间](https://code.likeagirl.io/demystifying-confidence-intervals-a-practical-guide-c3bc196303de)。

## 1. 理解商业中的概率 🎯

## 什么是概率论？

概率论帮助我们理解不确定性。它让企业能够弄清楚不同结果的可能性，从而做出更明智的决策。

我们无法消除不确定性，但我们可以预测它。

## 一些词汇：

+   事件：我们可以测量的发生。

+   概率分布：一个描述不同发生可能性的函数。

+   变量：其值取决于现象结果的变量。

+   贝叶斯概率：一种统计推断方法，随着更多证据的出现而更新概率估计。

## 为什么概率对商业很重要

+   **风险评估**：量化风险及其影响以做出决策。

+   **预测**：预测未来趋势并管理预测的不确定性部分。

+   **战略规划**：制定稳健的战略来应对特定市场的变化。

## 2. 基本概率概念 🧠

## 2.1. 定义概率 😎

概率量化了事件发生的可能性。它从 0（不可能事件）到 1（必然事件）不等。理解概率有助于你预测结果并做出考虑各种不确定性水平的决策。

**公式：**

![由作者](img/ebebb217b90b214aa5000dc013e2aa57.png)

由作者

**场景：**

想象一下，你想根据历史数据确定新产品发布成功的概率。

```py
# Calculate the probability of a successful product launch
total_launches = 50
successful_launches = 30

P_success = successful_launches / total_launches
print(f"Probability of a successful product launch: {P_success:.2%}")
```

**输出：**

```py
Probability of a successful product launch: 60.00%
```

**解释：**

基于过去发布的 60%成功率，你可以对投资新类似产品的风险和潜在回报有一个概念。你怎么看？让我们继续前进！

## 2.2. 计数原理 ✌️

计数原理有助于确定一系列事件中可能的结果数量。在需要计算多步骤实验的概率时，这一点至关重要。

**公式：**

![由作者](img/bf26c0911b53568868cc002c632f4d7e.png)

由作者

其中 *n1,n2,…,nk* 是每个事件的可能结果数量。

**场景：**

想象一下，你为一家营销团队工作，你的经理希望你确定如果我们有三种不同的产品以及每种产品两种变体，可能的不同促销组合数量。

```py
# Calculate the number of possible promotional bundles
products = 3
variants_per_product = 2

total_bundles = variants_per_product ** products
print(f"Total number of promotional bundles: {total_bundles}")
```

**输出：**

```py
Total number of promotional bundles: 8
```

**解释：**

有 8 种可能的促销组合。现在我们可以评估哪些组合可能最吸引我们的客户。想象一下，你有数千种产品和变体。这种分析对于在不同组合之间分配预算至关重要 💸

## 3. 理解事件

## 3.1. 事件简介 🏟️

在概率论中，事件是实验的一个或多个结果组成的集合。事件可以是：

+   **简单事件：** 由一个结果组成。

+   **复合事件：** 由多个结果组成。

为了准确计算概率，理解事件是什么至关重要。让我们深入探讨！

## 3.2. 事件的交集 ❎

两个事件 A 和 B 的交集（表示为 A∩B）指的是两个事件同时发生。

**公式：**

![由作者](img/09c3da3bae1131bcd4ea61c9d9291813.png)

由作者编写

**场景：**

我们工作的电子商务平台希望我们找到客户在同一笔交易中购买并使用折扣代码的概率。

```py
# Calculate the intersection probability of making a purchase and using a discount code
total_transactions = 10000
purchase_and_discount = 1500

P_purchase_and_discount = purchase_and_discount / total_transactions
print(f"Probability of making a purchase and using a discount code: {P_purchase_and_discount:.2%}")
```

**输出：**

```py
Probability of making a purchase and using a discount code: 15.00%
```

**解释：**

我们可以看到，15%的交易涉及购买和使用折扣代码。有趣，对吧？我们如何利用这一点来提高销售额？

## 3.3. 事件的并集 🤝🏿

两个事件 A 和 B 的并集（表示为 A∪B）指的是至少发生一个事件。

**公式：**

![由作者](img/9c99c0c6019d015eeb0cb388b2140ce6.png)

由作者

**场景：**

我们的公司需要知道客户续订订阅或升级到高级计划的概率。

```py
# Calculate the union probability of renewing subscription or upgrading to premium
P_renew = 0.60  # 60% renew subscription
P_upgrade = 0.30  # 30% upgrade to premium
P_renew_and_upgrade = 0.20  # 20% do both
P_renew_or_upgrade = P_renew + P_upgrade - P_renew_and_upgrade
print(f"Probability of renewing or upgrading: {P_renew_or_upgrade:.2%}")
```

**输出：**

```py
Probability of renewing or upgrading: 70.00%
```

**解释：**

有 70%的概率我们的客户会续订订阅或升级到高级计划。这表明我们有一个强大的保留和升级策略。也许将这个数字与我们的竞争对手进行比较会很有趣？

## 4. 独立事件和依赖事件

## 4.1. 独立事件 🔗

独立事件是那些一个事件的发生不影响另一个事件发生的概率的事件。

**公式：**

假设这些事件是独立的。

![作者](img/4d55c3f24a7365ec8079a4f38b15f58c.png)

![作者](img/8846140b34fbbd4ccc07d20845d6119b.png)

其中：

+   P(A∩B)是事件 A 和事件 B 同时发生的概率。

+   P(A)是事件 A 发生的概率。

+   P(B)是事件 B 发生的概率。

**场景：**

一家电信公司想要计算在假设这些事件是独立的情况下，客户续签合同并购买额外服务的概率。

**给定：**

+   P(续签)=0.40（40%的客户会续签合同）

+   P(额外服务)=0.50（50%的客户会购买额外服务）

**计算：**

P(续签且额外服务)=P(续签)×P(额外服务)=0.40×0.50=0.20

因此，有**20%的概率**客户会同时续签合同并购买额外服务。

```py
# Given probabilities
P_renew = 0.40  # 40% renew contract
P_additional_service = 0.50  # 50% purchase additional service

# Calculate the probability of both events occurring
P_renew_and_additional = P_renew * P_additional_service

print(f"Probability of renewing and purchasing additional service: {P_renew_and_additional:.2%}")

# Since the events are assumed to be independent
are_independent = True
print("Are the two events independent?", are_independent)
```

**输出：**

```py
Probability of renewing and purchasing additional service: 20.00%
Are the 2 events independents? True
```

**解释：**

有 20%的概率客户会同时续签合同并购买额外服务，这表明这两个行为以该比率同时发生，假设它们是独立的。公司可以为合同续签和推广额外服务分别制定单独的市场营销活动，因为一个不会影响另一个。

## 4.2. 独立事件与互斥事件 🤼‍♂️

+   **独立事件**：一个事件的发生不会影响另一个事件发生的概率。

+   **互斥事件**：两个事件不能同时发生；一个事件的发生排除了另一个事件发生的可能性。

在概率计算中区分这两者很重要，以避免混淆。

**公式：**

对于互斥事件 A 和 B：

![作者](img/0c733a130f68806680a8acdee6f52338.png)

![作者](img/8846140b34fbbd4ccc07d20845d6119b.png)

对于它们的并集：

![作者](img/4d55c3f24a7365ec8079a4f38b15f58c.png)

![作者](img/8846140b34fbbd4ccc07d20845d6119b.png)

+   由于对于互斥事件，P(A∩B)=0。

**场景：**

假设客户可以选择在购买时接收 10%的折扣券或免费礼品，但不能两者兼得。这两个优惠是互斥的。

**给定：**

+   接收折扣券的概率：P(折扣)=0.60

+   接收免费礼品的概率：P(赠品)=0.30

**计算：**

由于这些优惠是互斥的：

+   P(折扣且赠品)=0

+   P(折扣或赠品)=P(折扣)+P(赠品)=0.60+0.30=0.90

有 90%的概率客户会收到折扣券或免费礼品

```py
# Calculate the probability of receiving either a discount or a gift
P_discount = 0.60   # 60% chance of receiving a discount coupon
P_gift = 0.30       # 30% chance of receiving a free gift

# Since the events are mutually exclusive
P_either_offer = P_discount + P_gift
print(f"Probability of receiving either a discount or a gift: {P_either_offer:.2%}")
```

**输出：**

```py
Probability of receiving either a discount or a gift: 90.00%
```

**解释：**

90% 的概率意味着大多数客户都会收到激励，这可以促进销售。理解这些概率有助于规划库存和管理促销成本。

## 5. 关键概率定理

## 5.1. 条件概率 🥕

条件概率是在另一个事件已经发生的情况下发生某个事件的概率。

**公式:**

![由作者提供](img/3f8ff850f82cd1ebfaa522c14f0392a9.png)

由作者提供

其中 P(A∣B) 是在事件 B 发生的条件下事件 A 发生的概率。

**情景:**

假设你是一家零售商，想要确定在客户已经购买笔记本电脑的情况下，他们购买保修计划的可能性。

```py
# Calculate conditional probability of purchasing warranty given laptop purchase
P_laptop = 0.30  # 30% purchase a laptop
P_warranty_and_laptop = 0.10  # 10% purchase both laptop and warranty
P_warranty_given_laptop = P_warranty_and_laptop / P_laptop
print(f"Probability of purchasing warranty given laptop purchase: {P_warranty_given_laptop:.2%}")
```

**输出:**

```py
Probability of purchasing warranty given laptop purchase: 33.33%
```

**解释:**

购买笔记本电脑的客户中有三分之一选择了保修计划。也许我们得考虑一种增加保修接受率的策略。

## 5.2. 贝叶斯定理 🍍

贝叶斯定理允许你根据新证据更新先验概率。它在处理条件概率时特别有用。

**公式:**

![由作者提供](img/9c6f78bb09b1f8e328e786cab6ea7f14.png)

由作者提供

其中：

+   P(A∣B) 是在事件 B 发生的条件下事件 A 的后验概率。

+   P(B∣A) 是在事件 A 发生的条件下事件 B 的可能性。

+   P(A) 是事件 A 的先验概率。

+   P(B) 是事件 B 的边缘概率。

**情景:**

一家银行希望确定在申请人错过付款的情况下，他们成为违约者的概率。

```py
# Define known probabilities
P_default = 0.05  # 5% of applicants default
P_missed_payment_given_default = 0.80  # 80% of defaulters miss a payment
P_missed_payment_given_non_default = 0.10  # 10% of non-defaulters miss a payment
P_non_default = 1 - P_default

# Calculate P(missed_payment)
P_missed_payment = (P_missed_payment_given_default * P_default) + (P_missed_payment_given_non_default * P_non_default)
# Apply Bayes' Theorem
P_default_given_missed_payment = (P_missed_payment_given_default * P_default) / P_missed_payment
print(f"Probability of default given missed payment: {P_default_given_missed_payment:.2%}") 
```

**输出:**

```py
Probability of default given missed payment: 30.00%
```

**解释:**

如果一个申请人错过付款，那么他们违约的概率为 30%，银行可以调整其风险评估策略。这允许做出更明智的贷款决策。

## 6. 理解分布的概念

## 6.1 等可能结果与非等可能结果 🙉

+   **等可能结果:** 所有可能的结果具有相同的出现概率（例如，公平的骰子投掷）。

+   **非等可能结果:** 结果的概率基于偏差或外部因素而不同。

**公式:**

+   **等可能:**

![由作者提供](img/261b971ff97a17bee6dff1d279544380.png)

由作者提供

+   其中 n 是可能结果的数量。

+   **非等可能:** 每个结果 *i* 都有其自己的概率 *P(Ei)*。

**情景:**

你的营销团队希望分析不同广告渠道的客户响应，每个渠道的有效率都不同。

```py
# Define probabilities for marketing channels
marketing_channels = ['Email', 'Social Media', 'TV', 'Radio']
probabilities = [0.40, 0.30, 0.20, 0.10]

# Display probabilities
for channel, prob in zip(marketing_channels, probabilities):
    print(f"Probability of response from {channel}: {prob:.2%}")
```

**输出:**

```py
Probability of response from Email: 40.00%
Probability of response from Social Media: 30.00%
Probability of response from TV: 20.00%
Probability of response from Radio: 10.00%
```

**解释:**

知道电子邮件营销的响应率为 40%，而广播的响应率为 10%，这有助于你更有效地分配预算。让我们关注那些具有更高概率的渠道以最大化投资回报率。

## 6.2. 离散变量与连续变量 🌋

+   **离散变量:** 可以取有限个不同的值（例如，购买数量）。

+   **连续变量:** 在给定范围内可以取无限多个值（例如，收入金额）。

识别变量是离散的还是连续的有助于选择合适的概率分布。

## 6.3. 正态分布 ⚖️

正态分布是一种连续概率分布，其特征是对称的钟形曲线。它由其均值（μ）和标准差（σ）定义。许多自然现象和测量误差往往遵循正态分布，使其在商业分析中得到广泛应用。

**公式：**

正态分布的概率密度函数：

![作者提供](img/e345ffacd9b48bb2431ff016e1bfbf94.png)

作者提供

**情景：**

您的公司希望分析客户消费分布，以识别典型的消费范围并检测异常。

```py
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from scipy.stats import norm

# Parameters for normal distribution
mu, sigma = 200, 50  # mean and standard deviation
# Generate data
data = np.random.normal(mu, sigma, 1000)
# Plot the distribution
sns.histplot(data, bins=30, kde=True, stat="density", color='skyblue')
xmin, xmax = plt.xlim()
x = np.linspace(xmin, xmax, 100)
p = norm.pdf(x, mu, sigma)
plt.plot(x, p, 'r', linewidth=2)
plt.title('Normal Distribution of Customer Spending')
plt.xlabel('Amount Spent ($)')
plt.ylabel('Density')
plt.show()
```

**输出：**

![作者提供](img/4989bcf1de44e8b4ba395af7c030b166.png)

作者提供

**说明：**

我们可以看到，平均而言，我们的客户花费 200 美元。如果平均值为 200 美元，标准差为 50 美元，那么 95% 的客户花费在 100 美元到 300 美元之间（均值 ± 2σ）。

## 7. 实际应用中的概率在商业中的运用

## 7.1. 风险评估与管理

风险评估涉及识别、分析和优先排序可能对业务运营产生负面影响的潜在风险。

**公式：**

![作者提供](img/38e159a28555ac73c4b99ba0781b329d.png)

作者提供

**情景：**

项目经理根据历史数据评估项目延误的风险。

```py
# Define risks with their probabilities and impacts
risks = {
    'Supplier Delay': {'probability': 0.2, 'impact': 10000},
    'Labor Shortage': {'probability': 0.1, 'impact': 15000},
    'Technical Glitch': {'probability': 0.15, 'impact': 12000},
}

# Calculate expected risk for each
for risk, details in risks.items():
    expected_risk = details['probability'] * details['impact']
    print(f"Expected risk from {risk}: ${expected_risk:.2f}")
```

**输出：**

```py
Expected risk from Supplier Delay: $2000.00
Expected risk from Labor Shortage: $1500.00
Expected risk from Technical Glitch: $1800.00
```

**说明：**

通过计算预期风险，我们可以根据其潜在的财务影响优先处理哪些风险。这种概率方法确保了资源分配的高效性。

## 7.2. 库存管理和供应链优化

有效的库存管理确保企业保持最佳库存水平，以满足客户需求，同时避免过剩库存或库存不足。

**公式：**

![作者提供](img/7eebbe1f34f75f250e728a7550273787.png)

作者提供

其中：

![作者提供](img/8df35a438edf77d01244c5ba647d9541.png)

作者提供

Z 是对应于所需服务水平的 Z 分数，σ 是提前期的需求标准差。

**情景：**

一家零售商希望确定一种热门产品的再订货点。

```py
import numpy as np
from scipy.stats import norm

# Parameters
average_demand = 50  # units per week
lead_time = 2  # weeks
standard_deviation_demand = 10  # units per week
service_level = 0.95  # 95% service level
# Calculate safety stock
z_score = norm.ppf(service_level)
safety_stock = z_score * np.sqrt(lead_time) * standard_deviation_demand
# Calculate reorder point
reorder_point = (average_demand * lead_time) + safety_stock
print(f"Safety Stock: {safety_stock:.2f} units")
print(f"Reorder Point: {reorder_point:.2f} units")
```

**输出：**

```py
Safety Stock: 27.99 units
Reorder Point: 127.99 units
```

**说明：**

以大约 128 个单位的再订货点，您确保在现有库存耗尽之前订购新库存，保持 95% 的服务水平。让我们通过确保产品可用性来保持那些客户的满意度！

## 7.3. 市场营销和客户行为分析

理解客户行为对于有效的营销策略至关重要。概率模型有助于分析客户偏好并预测购买模式。

**情景：**

一家基于订阅的服务希望计算预期的客户终身价值（CLV）以指导营销支出。

**公式：**

![作者提供](img/c16d6e60f1cd59ad7b5dc6a45fcd208e.png)

作者提供

其中：

+   Pt 是客户在时间 t 活跃的概率。

+   Gt 是时间 t 的毛利润。

+   d 是折扣率。

+   T 是时间范围。

```py
# Calculate Customer Lifetime Value (CLV)
import numpy as np
# Parameters
prob_active = 0.90  # 90% probability of staying active each month
gross_profit = 50  # $50 profit per active customer per month
discount_rate = 0.01  # 1% monthly discount rate
time_horizon = 24  # 2 years
# Calculate CLV
clv = sum([(prob_active ** t) * gross_profit / ((1 + discount_rate) ** t) for t in range(1, time_horizon + 1)])
print(f"Customer Lifetime Value (CLV): ${clv:.2f}")
```

**输出：**

```py
Customer Lifetime Value (CLV): $383.40
```

**说明：**

估计的 CLV 为$383 可以帮助你确定在保持盈利的同时，你可以为获取新客户花费多少。我们可以利用这个见解来优化我们的营销预算！

* * *

## 如果你想要进一步学习，请参考以下参考资料和资源🍀

+   [可汗学院的统计学与概率论](https://www.khanacademy.org/math/statistics-probability)（高中水平）

+   [哈佛 X 统计 110：概率论入门](https://www.edx.org/course/introduction-to-probability)（大学/研究生水平）

+   [哈佛 X 数据科学：概率论](https://www.edx.org/course/data-science-probability) 在 EdX（R）上

+   [《统计学习基础》](https://link.springer.com/book/10.1007/978-0-387-84858-7)

+   Devore, J. L**.** (2011). *Probability and Statistics for Engineering and the Sciences* (8th ed.). Cengage Learning.

你已经到达了文章的结尾——恭喜！🎉 希望你喜欢这篇文章。如果你觉得它有帮助，请考虑点赞并关注我在[Medium](https://medium.com/@sabrine.bendimerad1) | [领英](https://www.linkedin.com/in/sabrine-bendimerad-43570b107/)上的账号。我将定期撰写关于揭秘机器学习算法、阐明统计学概念以及分享将 ML 项目部署到生产中的见解。

很快就能见到你了！

> **注意：**本文的部分内容最初是用法语撰写的，并在 ChatGPT 的帮助下翻译成英语。
