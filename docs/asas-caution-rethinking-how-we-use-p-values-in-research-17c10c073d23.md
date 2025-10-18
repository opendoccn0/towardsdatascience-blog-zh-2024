# ASA 的警告：重新思考我们在研究中如何使用 p 值

> 原文：[`towardsdatascience.com/asas-caution-rethinking-how-we-use-p-values-in-research-17c10c073d23`](https://towardsdatascience.com/asas-caution-rethinking-how-we-use-p-values-in-research-17c10c073d23)

![由 Jason Dent 在 Unsplash 上的照片](img/b2e8aec1545c8904fa1e328abeb23832.png)

由[Jason Dent](https://unsplash.com/@jdent?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

## 简介：

在数据科学领域，计算 p 值是一个非常常见的任务，它是假设检验的基础。无论你是在分析 A/B 测试结果、进行医学研究还是评估市场趋势，p 值都是解释你的数据的一个关键指标。然而，对这个指标的误解释可能导致错误的结论。大约七年前，**美国统计协会（ASA）**发布了一份关于解释 p 值时的最佳实践和常见误用的声明。尽管如此，自那时以来，对这个指标的误用并没有显著减少。

## 假设检验：

为了完整地理解这个陈述，我首先列出成功进行假设检验所需的步骤：

+   写下**零假设（H0）**和**备择假设（H1）**。

+   为了保持严谨性，决定显著性水平（𝛂）——犯第一类错误的概率，即在 H0 实际上为真时拒绝 H0。显著性水平通常设定为𝛂 = 0.05，但这仅是一个惯例，如果你有合理的理由，不应阻止你选择不同的值。

+   假设 H0 为真，并借助样本数据，计算检验统计量的值。

+   使用检验统计量的分布，计算***p 值**。

+   最后，如果 p 值小于预先设定的显著性水平，你应该**接受**零假设，否则你应该**拒绝**零假设。

此外，对我在之前的假设检验算法方法中包含的概念进行一点扩展可能也有帮助。

## 检验统计量：

需要了解检验统计量的定义，以便更好地掌握 p 值的定义本身。检验统计量可以被视为[数据集的数值摘要，将数据简化为一个值，该值可用于进行假设检验](https://en.wikipedia.org/wiki/Test_statistic#Example)。因此，从某种意义上说，它扮演着与其他我们熟悉的汇总统计量相同的角色，例如集中趋势的度量、离散程度的度量等。

让我们通过一个例子来说明我们所说的**检验统计量**究竟是什么。想象一下，你被给了一枚假设为‘**公平**’的硬币。现在，为了审查这个假设，你掷硬币一百次，观察到有 60 次正面。应该使用二项检验，因为实验涉及在固定数量的独立伯努利试验中的成功比例（正面）。更多细节，请参考我的文章“掌握统计检验（第一部分）”。

> [**掌握统计检验（第一部分）**](https://towardsdatascience.com/statistical-tests-demystified-how-to-choose-the-best-test-for-your-data-part-i-688a4b2a23b7)

我们可以使用以下 Python 代码来计算检验统计量。

```py
from scipy import stats

# Define the observed number of heads and the number of trials
observed_heads = 60
n_toss = 100
# Since the coin is assumed to be 'fair', we take
head_probability = 0.5 

# Perform the binomial test
results = stats.binomtest(observed_heads, n_toss, head_probability, alternative='two-sided')

print(f'test statistic: {results.statistic}')
```

## p 值

p 值定义为在零假设为真的情况下，检验统计量极端的概率与从数据中观察到的极端概率相同。从数学上讲，对于一个单侧右尾检验统计量分布，我们可以将其编码为

![图片](img/e2d324e787884c5281ef322bdadd9297.png)

对于我们的“掷硬币”例子，最后一个表达式可以展开为以下求和

![图片](img/e552134d8bf23ffbaf4bcdc1b3abed83.png)

其中，索引‘i’代表观察到的正面数。幸运的是，我们不必手动完成这项工作——尽管如果你想的话可以。借助 Python 的一点点帮助，我们可以使用以下代码行得到答案

```py
pvalue = 0
for i in range(60,101):
    pvalue+=stats.binom.pmf(i, n_toss, head_probability)    
print (pvalue)
```

或者，你可以使用内置函数

```py
 print(f'p-value: {results.pvalue}') 
```

从直观上看，p 值可以用下面图中的橙色区域表示。

![二项分布的概率质量函数 (PMF)，其中观察到的正面数为 60。红色虚线右侧的橙色区域表示 p 值（图片由作者提供）](img/9304f2472884c62c8cbecd6654b2fd9b.png)

二项分布的概率质量函数 (PMF)，其中观察到的正面数为 60。红色虚线右侧的橙色区域表示 p 值（图片由作者提供）。

因此，0.0284 的 p 值表明，在 H0 为真的情况下，观察到 60 个正面或等于 0.6 的检验统计量在 H1 方向上是不太可能的。换句话说，数据（观察到 60 个正面）与 H0 之间存在显著的不一致。因此，p 值对 H0 提出了质疑。记住，如果我们降低犯第一类错误的概率到𝛂 = 0.01，我们不会拒绝 H0。当存在法律或安全影响时，采用更严格的显著性水平是可取的。然而，如果影响很小，额外测试的成本较低，接受更高的𝛂 = 0.05 可能是合理的。

***

我还参考了一篇很好的文章，解释了遵循连续概率分布的实验的 p 值。我认为这篇文章补充了另一篇文章。下面是链接。

> [**什么是 p 值？**](https://towardsdatascience.com/what-is-p-value-370056b8244d)

***

## 根据 ASA 的声明，可能出了什么问题？

最后，我包括了 ASA 关于 p 值误解释及其与我们简单例子关系的指南。

![Jackson Simmer 在 Unsplash 上的图片](img/67cde25f2b9007d80b09a6c57278cc40.png)

图片由 [Jackson Simmer](https://unsplash.com/@simmerdownjpg?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

**1-** **使用 *P* 值来衡量所研究假设为真的概率，或数据仅由随机机会产生的概率。**

p 值不能用来判断零假设的真实性，也不能用来判断随机机会产生观察到的数据的可能性。因此，p 值必须被视为关于数据与给定假设解释一致性的陈述，**而不是关于解释本身有效性的陈述**。与给定例子相关，我们不能将 0.0284 的 p 值解释为硬币“公平”的概率，或者观察 100 次抛掷中有 60 次正面的概率是偶然发生的。

**2- 仅基于 *p* 值是否通过特定阈值来构建科学结论、商业或政策决策。**

仅依靠将 p 值与显著性水平进行比较来得出科学结论可能导致错误和误判，因为它将复杂情况简化为机械规则。在我们的抛硬币例子中，我们观察到 100 次抛掷中有 60 次正面，并获得了 0.0284 的 p 值，这个 p 值本身并不能盲目地确认硬币被操纵，或者明确证明它是公平的。还有其他因素研究人员应该考虑。以下是根据 ASA 建议的因子对我们例子进行定制：

a- **实验/研究设计**：我们被要求评估抛硬币实验是否被正确执行。抛掷是否以一致的方式进行？抛掷硬币的方式是否存在潜在的偏差？确保实验设计最大限度地减少偏差可以极大地影响结果的可靠性。

b- **测量质量**：建议也要关注观察的准确性和可靠性。正面和反面的计数是否记录正确且没有偏差？准确的测量确保数据反映了真相。

c- **外部证据**：查看有关比较实验中硬币公平性的历史数据或类似研究。是否存在先前的证据表明，由某种物质制成的类似硬币在实验中表现出偏差？

d- **假设的有效性**：确认统计分析背后的假设（例如，正态性、独立性、频率等）是有效的。在二项式检验的背景下，这包括验证正面出现的概率在所有抛掷中是一致的，以及每次抛掷是独立的。更多细节，请参阅我的关于“掌握统计测试（第二部分）”的文章。

> [**掌握统计检验（第二部分）：选择适合您数据的正确检验指南**](https://towardsdatascience.com/mastering-statistical-tests-part-ii-your-guide-to-choosing-the-right-test-for-your-data-2d33deda59ad)

**3- 挑选有希望的结果**

想象一下，我们重复进行了 10 次抛硬币实验，并在其中 4 次试验中接受了 H0。然而，我们故意决定“挑选”唯一显著的结果，因为其他四个结果不会给任何人留下深刻印象。

**4-** **使用 *p* 值，或统计显著性，来衡量效应的大小或结果的重要性。**

再次强调，p 值不是唯一需要考虑的因素；样本量也是一个重要的元素，值得考虑。ASA 报告解释说，即使是非常小的效果，如果样本量很大或测量非常精确，也可能产生较低的 p 值，而如果样本量小或测量缺乏精确性，则可能产生较高的 p 值。在我们的例子中，如果我们抛硬币 6 次而不是 100 次，观察到 5 个头，那么获得的 p 值为 0.1094，令人惊讶地表明接受 H0；数据现在似乎与硬币是公平的假设更一致。这种情况在下图中表示。

![二项分布中观察到的头数为 5 的概率质量函数（PMF）。红色虚线右侧的橙色区域代表 p 值（图片由作者提供）](img/f963de1ed89fb8e17895044115349ef0.png)

二项分布中观察到的头数为 5 的概率质量函数（PMF）。红色虚线右侧的橙色区域代表 p 值（图片由作者提供）。

**5- 使用 *p* 值来提供关于模型或假设的证据的良好度量。**

单独的 p 值只能提供有限的信息。接近 0.05 的 p 值仅微弱地挑战了零假设，而大的 p 值并不能确认它，因为其他假设可能更适合数据。因此，数据分析不应仅依赖于 p 值，而应在可行的情况下包括其他方法和证据。我已经在我们的例子中展示了样本量如何影响最终决策。

* * *

## 结论：

总结来说，美国统计学协会（ASA）强调，p 值是一种有用的统计工具，但对其解释需要谨慎并考虑上下文。p 值不能用来衡量所研究假设的真实性概率或观察到的数据由随机机会产生的可能性。数据科学从业者应避免将复杂决策简化为像“p < 𝛂 = 0.05”这样的简单阈值，因为这可能导致误导性的结论。相反，p 值应被视为更广泛分析的一部分，包括研究设计、数据质量、效应大小和外部证据。通过整合这些要素，数据科学家可以做出更明智和准确的科学推断，正如在抛硬币的例子中所示，p 值的解释在很大程度上依赖于样本量和实验的上下文。ASA 的指南作为一个重要的提醒，要负责任地使用 p 值，并在综合统计分析的范围内考虑其局限性。

* * *

> 如果你觉得这篇文章有价值，请通过 👏 **鼓掌**、📝 留下 **评论** 或 **[买我一杯咖啡](https://www.buymeacoffee.com/Sheref)** ☕️ 来支持我！你的鼓励将激发更多数据驱动的洞察。此外，你也可以在 **[LinkedIn](https://www.linkedin.com/in/ablshe/)** 上与我联系，继续对话和交流想法！

* * *

## 参考文献：

[1] [`www.stat.berkeley.edu/~aldous/Real_World/ASA_statement.pdf`](https://www.stat.berkeley.edu/~aldous/Real_World/ASA_statement.pdf)

[2] [`online.stat.psu.edu/statprogram/reviews/statistical-concepts/hypothesis-testing/p-value-approach`](https://online.stat.psu.edu/statprogram/reviews/statistical-concepts/hypothesis-testing/p-value-approach)

[3] [`zh.wikipedia.org/wiki/P 值`](https://zh.wikipedia.org/wiki/P 值)

[4] [`zh.wikipedia.org/wiki/检验统计量#示例`](https://zh.wikipedia.org/wiki/检验统计量#示例)

[5] [`zh.wikipedia.org/wiki/二项分布`](https://zh.wikipedia.org/wiki/二项分布)
