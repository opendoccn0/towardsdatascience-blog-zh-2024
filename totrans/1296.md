# 从 COVID-19 中汲取的教训：为什么概率分布很重要

> 原文：[`towardsdatascience.com/why-probability-distributions-matter-lessons-from-covid-19-9306b535a5c8`](https://towardsdatascience.com/why-probability-distributions-matter-lessons-from-covid-19-9306b535a5c8)

![由 Glen Carrie 在 Unsplash 上拍摄的照片](img/10a0e0b69959ce8238dd1d1f205e00a6.png)

由 [Glen Carrie](https://unsplash.com/@glencarrie?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/coronavirus-on-black-background-LfviizMGKaE?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 拍摄的照片

> 如果你不是 Medium 的付费会员，我可以免费提供我的故事：[朋友链接](https://medium.com/@sahn1998/why-probability-distributions-matter-lessons-from-covid-19-9306b535a5c8?sk=a7f89df086fa62d53100e0ed955143d6)

如果你一直在关注[我的文章](https://medium.com/@sahn1998/basics-of-probability-distributions-pmf-pdf-cdfs-a0590ef1e8ba)，你可能会注意到我最近对**概率分布**的强调。我花了很多时间谈论它们的重要性，而且有很好的理由。如果你已经掌握了为什么这些分布至关重要，这篇文章将是一个很好的巩固。如果没有，我希望这篇文章能为你提供一些新的见解！

> 让我向你提一个问题

**为什么概率分布如此重要？** 为什么我们要花这么多时间研究概率密度函数（PDFs）和累积分布函数（CDFs）？*提示：答案取决于你问的是谁。*

然而，你可能来这里是为了得到一个更直接的答案。所以……对我来说……我会通过帮助你理解极端值如 Xₘᵢₙ 和 Xₘₐₓ 来回答这个问题！（如果你只想得到答案，请跳到文章的结尾）！

希望我的解释直观易懂，没有不必要的术语。

此外……这可能是我**最后一篇**仅关注概率分布的文章（尽管我可能在将来覆盖特定的分布，如 t 分布、z 分布或卡方分布）。从这里开始，我计划探索更复杂的概念！

* * *

## 目录

1.  **术语快速回顾**

1.  **为什么概率分布如此重要？**

1.  **Xₘₐₓ 的分布**

1.  **Xₘᵢₙ 的答案**

1.  **摘要**

* * *

> 如果你想要进入主要内容，请跳过这一部分！

## 在我们开始之前……快速反思

在接下来的学习中，你可能会对一些符号感到困惑，所以我会快速地澄清这一点。

### 术语

**"X" 的分布**：当我们说“X 的分布”时，我们指的是概率在 X 的可能值之间的分布方式。对于连续变量，这由**概率密度函数（PDF）**表示，对于离散变量，由**概率质量函数（PMF）**表示。

**大写“X”**：大写的‘X’代表一个在随机过程中可以变化的数量或测量值。它没有固定值，而是遵循概率分布。

**小写“x”**：小写的‘x’是在分析 X 时你感兴趣的固定数字或阈值。这是你用来计算概率或定义事件的值。

### 概率密度函数（PDFs）

概率密度函数（PDF）给我们提供了不同值发生的相对可能性。它适用于连续变量，因此曲线的高度告诉我们关于可能性的信息，而实际的概率则在于曲线下的*面积*。

![f(x) 是概率密度函数](img/5d547c05bf4006106f8179191b5990ed.png)

f(x) 是概率密度函数

**示例：** 假设**Medium**正在分析平均读者在文章上花费的时间。由于概率密度函数适用于连续变量，我们无法得到确切值的概率。

我知道理解起来可能有些困惑，所以让我用另一种方式来解释给你听。一个读者阅读一篇文章恰好 10 分钟的概率是多少？想想看..！阅读时间精确到秒是 10 分钟的现实可能性有多大？

零！为什么？

即使读者在 10 分 0.000001 秒时停止阅读，从技术上讲，*也不是你猜测的确切时间！*对于连续变量，确切值的概率始终为零。

*这就是为什么我们需要确定区间内的概率！*

> ***关键要点：**概率密度函数帮助我们回答像“读者在文章上花费 5 到 10 分钟的概率是多少？”这样的问题。***

### 累积分布函数（CDFs）

累积分布函数（CDF）更进一步，它告诉我们一个值**低于**特定阈值的**概率**。

![f(t) 是概率密度函数](img/e5b8e1deb377a9298b5db7c7a54aeddf.png)

f(t) 是概率密度函数

**示例：** 使用相同的场景，累积分布函数回答，“有多少比例的读者在文章上花费的时间少于 10 分钟？”

> ***关键要点：**累积分布函数建立在概率密度函数（PDF）的基础上，提供累积概率，以辅助更好的决策。***

* * *

## 那么…为什么我们真的关心分布呢？

概率分布在模拟现实世界数据的不确定性方面处于核心地位。正如我经常从同事、教授和该领域的导师那里听到的那样：数据科学家很少处理确定性。这正是我们（数据科学家）存在的目的！帮助理解一些不确定性，并创建有助于管理层做出可操作决策的数据驱动分析。

说实话，上面的段落对我来说有点过于陈词滥调（即使是我写的）。所以，我会更加明确。概率分布通过以下方式为理解和分析数据提供基础框架：

+   **描述不同结果的概率**

+   **使数据科学家能够根据数据集中观察到的模式做出有根据的预测和决策**。

> 现在，你能回答这些问题吗？

+   **Xₘₐₓ的分布是什么？**

+   **Xₘᵢₙ的分布是什么？**

***注意：*** 能够回答这些问题意味着你已经 **真正掌握了这些概率密度和累积分布函数的基础**。（此外，这些问题经常作为数据科学面试的入门主题出现。）

* * *

## Xₘₐₓ的分布

在我们确定 Xₘₐₓ 的分布之前，让我们先问问自己… **为什么在实践中我们想要计算 Xₘₐₓ 的分布？**

在实践中，最大值 *(Xₘₐₓ)* 通常代表系统可能遇到的最极端条件或情况。了解 Xₘₐₓ 的分布使我们能够评估这些事件发生的概率和严重性，以便在它们发生之前做出关键决策。

简而言之，Xₘₐₓ 的分布提供了有价值的见解，例如：

+   **最可能的极端值范围**。

+   **超过临界阈值的概率**。

+   **重复场景中的预期最大值**。

很不幸，以下例子将给我们一个很好的概念，了解我的意思。

* * *

![Annie Spratt 在 Unsplash 上的照片](img/8e8733b38bd20b0adf418e34e92e8322.png)

Photo by [Annie Spratt](https://unsplash.com/@anniespratt?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) on [Unsplash](https://unsplash.com/photos/black-flat-screen-computer-monitor-FLY7CEwbJsg?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)

## 我们最近都感同身受的一个例子：COVID-19

在 COVID-19 大流行期间，没有人最初能预测其影响会有多严重。全球各国政府和卫生系统纷纷努力理解和应对危机。医院面临一个关键问题：

**“我们能否估计这次疫情期间每日医院入住人数的最大值，以便有效分配资源？”**

这不仅仅是一个理论练习。准确预测医院入住高峰人数对于管理有限的资源，如床位、人员和呼吸机至关重要。为最坏的情况做准备——住院人数的极端激增——可能意味着生死之别。

### 1. 将每日入住人数建模为 Xₘₐₓ 的分布

假设 COVID-19 爆发期间的每日医院入住人数遵循某种模式，由随机变量 X 表示。为了简单起见，让我们将其建模为具有以下特征的 **正态分布**：

+   **均值 (μ)**：100 名患者/天（平均每日入住人数）

+   **标准差 (σ)**：20 名患者/天（入住人数的波动）

假设华盛顿大学医学中心观察了 30 天内的医院入院人数（n = 30）。目标是确定这段时间内**最大日入院人数**（Xₘₐₓ）的分布。*记住，当我们说到分布时，我们指的是概率密度函数（PDF）。*

为了找到 PDF，我们首先需要回顾我们之前的**累积分布函数（CDF）**方程。

### 2. 将 CDF 与 Xₘₐₓ 连接

![X 是随机变量，x 是阈值值](img/7f9f68a7c3a1d184f09b29446cd0acce.png)

X 是随机变量，x 是阈值值

从我们之前的介绍中，我们了解到 CDF 代表随机变量 X（日入院人数）小于或等于给定阈值 x（例如，150 次入院）的概率。

根据定义，CDF 始终显示 X 小于或等于 x 的概率（如上方程所示），这是一个关键概念。

现在，将这种理解应用于计算最大日入院人数（Xₘₐₓ）的累积分布函数（CDF），我们得出以下观察结果：*Xₘₐₓ的值将小于或等于 x，当且仅当“n”天内的所有日入院人数也小于或等于 x。*

![Xₘₐₓ 的最大值 CDF](img/c95c1d312f4b5531c5d572f3af91425d.png)

X 的最大值 CDF

例如，考虑一个阈值为 150 次入院。如果我们说最大日入院人数（Xₘₐₓ）必须小于或等于 150，这意味着在 30 天的每一天中，日入院人数都必须小于或等于 150。

> 你可能会想……为什么是[Fₓ(x)]ⁿ？

这个公式一开始可能看起来很抽象，但如果你从更广阔的角度来看，它是非常直观的。

+   **F(x)：** 单日入院人数低于 x 的概率，

+   **[F(x)]ⁿ：** 所有 n 天内入院人数低于 x 的概率。

例如，如果 F(x)是 0.9（低于 x 的概率为 90%），那么在 5 天内发生这种情况的概率是(0.9)⁵，或大约 59.04%。

### 3. 计算 Xₘₐₓ 的分布

我们现在有了 CDF……我们如何得到分布（PDF）呢？嗯……我们知道分布（PDF）可以通过对其 CDF 求导得到！因此，我们可以得到 Xₘₐₓ的分布：

![Xₘₐₓ 的分布（PDF）](img/33d5858e6958f377e8413f1cbf0c8155.png)

Xₘₐₓ 的分布（PDF）

+   F(x)：日入院人数的 CDF

+   f(x)：日入院人数的 PDF

![Xₘₐₓ 的最大值分布（PDF），假设 30 天内每日入院人数服从均值为μ，标准差为σ=20 的正态分布。](img/2c4f3ae7c0f790667f6535333dfa89fa.png)

**Xₘₐₓ的分布（PDF）**，假设 30 天内每日入院人数服从均值为μ，标准差为σ=20 的正态分布。

```py
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

# Parameters for the normal distribution of daily admissions
mu = 100  # Mean daily hospital admissions
sigma = 20  # Standard deviation of daily admissions
n = 30  # Sample size (days in a month)

# Generate arbitrary x values for the PDF and CDF
x_values = np.linspace(mu - 4 * sigma, mu + 4 * sigma, 1000)
pdf_X = norm.pdf(x_values, mu, sigma)  # PDF of X
cdf_X = norm.cdf(x_values, mu, sigma)  # CDF of X

# PDF and CDF of Xmax
pdf_Xmax = n * (cdf_X**(n - 1)) * pdf_X
cdf_Xmax = cdf_X**n

# Plot the PDF of Xmax
plt.figure(figsize=(10, 6))
plt.plot(x_values, pdf_Xmax, label=f"PDF of $X_{{max}}$ (n={n})")
plt.axvline(mu, color='red', linestyle='--', label='Mean of X')
plt.title("PDF of $X_{max}$ (Maximum Daily Admissions)")
plt.xlabel("Daily Hospital Admissions")
plt.ylabel("Probability Density")
plt.legend()
plt.grid()
plt.show()
```

这个方程为我们提供了 30 天期间最大日医院入院人数的概率分布，使医院能够预测并准备在疫情高峰期间的峰值需求。

### 4. 我们可以从这个洞察中得出什么结论？

只需看一下这个分布，我们就可以看出，分布偏向于更高的值（右侧），比我们看到的原始正态分布（围绕均值中心）更偏斜。

Xₘₐₓ的峰值出现在比平均值更高的值，这反映了观察到的每日最大入院人数超过当前均值的可能性。

### 5. 那我们该怎么办？

使用这个分布和我们所计算的 CDF，我们可以计算特定场景的概率，例如 Xₘₐₓ超过某个特定值（例如，每天 150 名患者）的概率。

![](img/d6d8794bab0704bde87f831f34f3fca5.png)

```py
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

# Parameters for the normal distribution of daily admissions
mu = 100  # Mean daily hospital admissions
sigma = 20  # Standard deviation of daily admissions
n = 30  # Sample size (days in a month)
threshold = 150  # Threshold for visualization

# Probability that Xmax > threshold
prob_exceeds_threshold = 1 - (norm.cdf(threshold, mu, sigma) ** n)
prob_exceeds_threshold
print(prob_exceeds_threshold) # 0.17044906317457698

# ------------------------------------------------------------ #

# Generate x values for visualization
x_values = np.linspace(mu - 4 * sigma, mu + 4 * sigma, 1000)
pdf_X = norm.pdf(x_values, mu, sigma)  # PDF of X
cdf_X = norm.cdf(x_values, mu, sigma)  # CDF of X
pdf_Xmax = n * (cdf_X**(n - 1)) * pdf_X  # PDF of Xmax

# Highlight area where Xmax > threshold
x_highlight = np.linspace(threshold, x_values[-1], 500)
pdf_highlight = n * (norm.cdf(x_highlight, mu, sigma)**(n - 1)) * norm.pdf(x_highlight, mu, sigma)

# Plot the PDF of Xmax
plt.figure(figsize=(10, 6))
plt.plot(x_values, pdf_Xmax, label=f"PDF of $X_{{max}}$ (n={n})", color='blue')
plt.fill_between(x_highlight, pdf_highlight, color='orange', alpha=0.6, label=f"Area where $X_{{max}} > {threshold}$")
plt.axvline(threshold, color='green', linestyle='--', label=f"Threshold = {threshold}")
plt.title("PDF of $X_{max}$ with Highlighted Area for $X_{max} > 150$")
plt.xlabel("Daily Hospital Admissions")
plt.ylabel("Probability Density")
plt.legend()
plt.grid()
plt.show()
```

30 天内最大每日医院入院人数（Xₘₐₓ）超过 150 的概率大约为**17.04%**。

**这意味着在 30 天期间，至少有一天医院入院人数可能超过 150 名患者，这对资源规划至关重要。**

* * *

你看到概率分布有多么重要了吗？它们确实为解决更高级统计方法可以在此基础上构建的广泛问题奠定了基础。

**我们还没有解决 Xₘᵢₙ，但我将把它留给你作为一个挑战！**你可以自己解决它，并在评论中分享你的想法。当然，我也会提供解决方案（方程式），但我强烈建议你在这里暂停，先自己解决它，然后再继续阅读！

* * *

## Xₘᵢₙ的分布是什么？

Xₘᵢₙ的分布反映了观察样本中最小值的概率。与 Xₘₐₓ类似，其累积分布函数（CDF）是通过考虑样本中所有值都大于或等于给定阈值概率来推导的。公式是：

![Xₘᵢₙ的 CDF](img/27f21f6697ba9ff822ad0bced61609a1.png)

Xₘᵢₙ的 CDF

当然，现在我们可以通过对导数进行求导来找到 PDF：

![Xₘᵢₙ的 PDF](img/22128176b59c5be69cfca00d5e019d29.png)

Xₘᵢₙ的 PDF

![由 Levi Meir Clancy 在 Unsplash 上的照片](img/d2fc58fd80c9a633ab0b824372b09b14.png)

[Levi Meir Clancy](https://unsplash.com/@levimeirclancy?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/blue-bed-linen-on-bed-uuwDZFroyjA?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

### 与 COVID-19 相关的实际应用

在 COVID-19 大流行期间，医院面临着前所未有的资源压力，如 ICU 床位、呼吸机和医疗人员。评估**医疗资源的最低可用性**对于规划并确保在疫情最严重的阶段提供患者护理至关重要。

与导致每日最大入院人数审查的病人突然涌入类似，设备短缺的可能性也是一个问题。计算资源可用性的 PDF 和 CDF 使决策者能够：

1.  将呼吸机转移到有风险医院。

1.  向当局发出警报，请求额外资源。

1.  优先考虑使用呼吸机的病例，以最大化生存率。

* * *

## 摘要

以 COVID-19 大流行作为案例研究，我向你展示了理解“Xₘₐₓ”如何使决策者能够预测和规划最坏情况，例如医院入院人数的极端激增。

同样，分析“Xₘᵢₙ”强调了资源短缺，例如 ICU 病床或呼吸机，强调了在关键规划中最低可用性的重要性。

> **那么，为什么概率分布如此重要呢？**

对我来说，概率分布是必不可少的，因为它们构成了数据驱动决策的基础。它们描述了各种结果的可能性，使数据科学家能够量化不确定性，识别模式，并做出明智的预测。

简而言之，概率分布是理解、建模和利用数据解决现实世界问题的基石。

希望你有所收获！

* * *

## 与我取得联系！

+   **[领英](https://www.linkedin.com/in/sahn1998/)**，**[Instagram](https://www.instagram.com/sunghyunie/)**

+   **电子邮件**，**[网站](https://sunghyun-ahn.com/)**

如果你已经阅读到这里，我假设你是一位有志于成为数据科学家的人，是一位数据科学领域的教师，是一位希望磨练技艺的专业人士，或者只是不同领域的一位热切学习者！我很乐意和你聊聊任何话题！

> *对于那些对我的图片感到好奇的人：除非另有说明，所有图片均由作者（我自己）创作*
> 
> [**Sunghyun Ahn – Medium**](https://medium.com/@sahn1998)
