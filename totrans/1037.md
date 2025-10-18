# 掌握统计检验（第一部分）

> 原文：[`towardsdatascience.com/statistical-tests-demystified-how-to-choose-the-best-test-for-your-data-part-i-688a4b2a23b7`](https://towardsdatascience.com/statistical-tests-demystified-how-to-choose-the-best-test-for-your-data-part-i-688a4b2a23b7)

你是否曾经拥有一个数据集，发现自己迷失和困惑，不知道哪个统计显著性检验最适合回答你的研究问题？好吧，让我向你保证，你不是唯一一个！我曾经就是那个人！尽管我对统计学很尊重，但我从未对它有太大的热情。在这篇文章中，我将专注于解开一些关键概念，帮助你选择合适的统计显著性检验。由于进行统计显著性检验本质上涉及处理变量（独立和因变量），我认为有必要了解这些变量的不同类型。

## **数据类型：**

![图片由 Claudio Schwarz 在 Unsplash 提供](img/35c221120c3e820785dd67ef2a34b609.png)

图片由 [Claudio Schwarz](https://unsplash.com/@purzlbaum?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

**1- 分类或名义**

一个分类变量（或称名义变量）有两个或更多类别，但没有内在顺序。例如，眼睛颜色是一个分类变量，类别包括蓝色、绿色、棕色和浅棕色。这些类别没有公认的排序方式。如果一个变量有明确的顺序，那么它就是一个有序变量，下面将进行讨论。

**2- 有序**

有序变量类似于分类变量，但有一个明确的顺序。例如，考虑客户满意度水平：不满意、中立和满意。这些类别可以排序，但它们之间的间隔并不一致。另一个例子是疼痛严重程度：轻微、中等和严重。虽然我们可以对这些水平进行排序，但每个类别之间的疼痛差异是不同的。如果这些类别是等距的，那么变量就是一个区间变量。

**3- 区间或数值**

与有序变量不同，一个区间（或数值）变量在值之间有等距的间隔。例如，考虑以摄氏度测量的温度。20°C 和 30°C 之间的差异与 30°C 和 40°C 之间的差异相同。这种等距区分了区间变量和有序变量。

* * *

你是否还在思考不正确识别数据类型所带来的后果？让我们用一个简单的例子来澄清。想象一下，你需要计算一个分类或有序数据集的平均值。这有什么意义吗？例如，平均“眼睛颜色”意味着什么？这显然是没有意义的。话虽如此，也应该强调，数据类型不是决定统计检验的唯一因素。独立变量和因变量的数量与数据类型处于同等地位。

![Samuel Regan-Asante 在 Unsplash 上的图片](img/0dc9c05ef92dc0a44b843dccebc82a68.png)

图片由 [Samuel Regan-Asante](https://unsplash.com/@reganography?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

我还想提醒您，没有必要因为将要讨论的检验数量而感到害怕。一种思考这些检验的好方法是，它们是计算 *p*-值的不同方法。*p*-值本身可以被视为数据与零假设的统计兼容性的度量。也就是说，

> 如果计算 *p*-值所使用的潜在假设成立，那么 *p*-值越小，数据与零假设的统计不兼容性越大。这种不兼容性可以解释为对零假设或潜在假设提出质疑或提供证据。

现在，让我们深入探讨你需要了解的不同检验，以及何时以及如何使用它们。

* * *

## **统计检验：**

**1- 一个学生的样本 *t*-检验**

单样本 *t*-检验是一种统计检验，用于确定单个样本（来自正态分布的区间变量）的均值是否与已知或假设的总体均值有显著差异。该检验在各个领域中被广泛用于评估样本是否代表更大的总体，或者在总体标准差未知时测试关于总体均值的假设。

```py
import pandas as pd
from scipy import stats
import numpy as np

# Sample data (scores of 20 students)
scores = [72, 78, 80, 73, 69, 71, 76, 74, 77, 79, 75, 72, 70, 73, 78, 76, 74, 75, 77, 79]

# Population mean under the null hypothesis
pop_mean = 75

# Create a pandas DataFrame
df = pd.DataFrame(scores, columns=['Scores'])

# Calculate sample mean and sample standard deviation
sample_mean = df['Scores'].mean()
sample_std = df['Scores'].std(ddof=1)  # ddof=1 for sample standard deviation

# Number of observations
n = len(df)

# Perform one-sample t-test
t_statistic, p_value = stats.ttest_1samp(df['Scores'], pop_mean)

# Critical t-value for two-tailed test at alpha=0.05 (95% confidence level)
alpha = 0.05
t_critical = stats.t.ppf(1 - alpha/2, df=n-1)

# Output results
print("Sample Mean:", sample_mean)
print("Sample Standard Deviation:", sample_std)
print("Degrees of Freedom (df):", n - 1)
print("t-statistic:", t_statistic)
print("p-value:", p_value)
print("Critical t-value (two-tailed, α=0.05):", t_critical)

# Decision based on p-value
if p_value < alpha:
    print("Reject the null hypothesis. There is a significant difference between the sample mean and the population mean.")
else:
    print("Fail to reject the null hypothesis. There is no significant difference between the sample mean and the population mean.")
```

**2- 二项式检验**

该检验用于确定样本中成功的比例是否与假设的比例有显著差异。在处理二元结果，如成功/失败或是/否场景时，特别有用。该检验在医学、营销和质量控制等领域得到广泛应用，在这些领域中，确定比例的重要性至关重要。

```py
from scipy import stats

# Define the observed number of successes and the number of trials
observed_successes = 55
n_trials = 100
hypothesized_probability = 0.5

# Perform the binomial test
results = stats.binomtest(observed_successes, n_trials, hypothesized_probability, alternative='two-sided')

print('Results of the binomial test:')
print(f'Observed successes: {observed_successes}')
print(f'Number of trials: {n_trials}')
print(f'Hypothesized probability: {hypothesized_probability}')
print(f'P-value: {p_value}')

# Set significance level
alpha = 0.05

# Decision based on p-value
if results.pvalue < alpha:
    print("Reject the null hypothesis: The coin is not fair.")
else:
    print("Fail to reject the null hypothesis: There is no evidence to suggest the coin is not fair.")
```

**3- 卡方拟合优度检验**

该检验用于确定一个分类变量的观察频率分布是否与预期分布有显著差异。它有助于评估观察数据是否适合特定的理论分布。该检验在遗传学、营销和心理学等领域广泛用于验证关于分布的假设。

```py
import numpy as np
from scipy.stats import chisquare

# Observed frequencies
observed = np.array([25, 30, 20, 25])

# Expected frequencies for a uniform distribution
expected = np.array([25, 25, 25, 25])

# Perform Chi-Square Goodness of Fit test
chi2_stat, p_value = chisquare(f_obs=observed, f_exp=expected)

print('Results of the Chi-Square Goodness of Fit test:')
print(f'Observed frequencies: {observed}')
print(f'Expected frequencies: {expected}')
print(f'Chi-square statistic: {chi2_stat}')
print(f'P-value: {p_value}')

# Set significance level
alpha = 0.05

# Decision based on p-value
if p_value < alpha:
    print("Reject the null hypothesis: The observed distribution does not fit the expected distribution.")
else:
    print("Fail to reject the null hypothesis: The observed distribution fits the expected distribution.")
```

* * *

**4- 两个独立样本 *t*-检验**

该检验用于比较两个独立组之间正态分布的 **连续** 依赖变量的均值。例如，假设我们正在评估一项医疗干预的影响。我们招募了 100 名参与者，随机将其中 50 人分配到治疗组，50 人分配到对照组。在这里，我们有两个不同的样本，这使得非配对 t 检验适用于比较它们的结局。

```py
import numpy as np
from scipy import stats

# Generate example data (normally distributed)
np.random.seed(42)  # for reproducibility
treatment_group = np.random.normal(loc=75, scale=10, size=50)
control_group = np.random.normal(loc=72, scale=10, size=50)

# Perform independent samples t-test
t_statistic, p_value = stats.ttest_ind(treatment_group, control_group,equal_var=False)

# Decision based on p-value
alpha = 0.05
if p_value < alpha:
    print("Reject the null hypothesis: There is a significant difference in the treatment effect between groups.")
else:
    print("Fail to reject the null hypothesis: There is no significant difference in the treatment effect between groups.")
```

值得注意的是，如果独立变量的两组方差相等，我们应该选择测试的“合并”版本。代码中唯一的区别就是将‘False’改为‘True’：

```py
t_statistic, p_value = stats.ttest_ind(group1, group2, equal_var = True)
```

**5- Wilcoxon-Mann-Whitney 测试（Mann-Whitney U 测试**）

这是一个非参数测试，意味着它不对变量的分布做出任何假设，用于比较两个独立组的均值。它评估两个样本的分布是否不同，而不假设数据遵循特定的分布。当独立样本 t 检验的假设（如正态性和方差相等）不成立，或者分析不符合参数假设的有序或区间数据时，此测试特别有用。

```py
import numpy as np
from scipy.stats import mannwhitneyu

# Generate example data
np.random.seed(42)  # for reproducibility
group1 = np.random.normal(loc=50, scale=10, size=30)
group2 = np.random.normal(loc=55, scale=12, size=35)

# Perform Wilcoxon-Mann-Whitney test
statistic, p_value = mannwhitneyu(group1, group2)

# Print results
print('Results of the Wilcoxon-Mann-Whitney test:')
print(f'Statistic: {statistic}')
print(f'P-value: {p_value}')

# Decision based on p-value
alpha = 0.05
if p_value < alpha:
    print("Reject the null hypothesis: The distributions of the two groups are significantly different.")
else:
    print("Fail to reject the null hypothesis: There is no significant difference in the distributions of the two groups.")
```

**6- 独立性卡方检验**

独立性卡方检验用于确定**两个****分类**变量之间是否存在显著关联。它有助于确定一个变量的分布是否独立于另一个变量。此测试在营销、社会科学和生物学等领域得到广泛应用。要执行此测试，你首先需要旋转数据以创建**列联表**，如下面的 Python 代码所示。

```py
import numpy as np
import pandas as pd
from scipy.stats import chi2_contingency

# Create a contingency table
data = pd.DataFrame({
    'Gender': ['Male', 'Male', 'Female', 'Female'],
    'Preference': ['Yes', 'No', 'Yes', 'No'],
    'Count': [20, 10, 30, 40]
})

# Pivot the data to get the contingency table
contingency_table = data.pivot(index='Gender', columns='Preference', values='Count').fillna(0).values

# Perform Chi-Square Test of Independence
chi2_stat, p_value, dof, expected = chi2_contingency(contingency_table)

# Print results
print('Results of the Chi-Square Test of Independence:')
print(f'Chi-square statistic: {chi2_stat}')
print(f'P-value: {p_value}')
print(f'Degrees of freedom: {dof}')
print('Expected frequencies:')
print(expected)

# Decision based on p-value
alpha = 0.05
if p_value < alpha:
    print("Reject the null hypothesis: There is a significant association between gender and product preference.")
else:
    print("Fail to reject the null hypothesis: There is no significant association between gender and product preference.")
```

此外，卡方检验假设每个单元格的预期值应为**五或更高**。要找到特定单元格的预期值，我们将行总和乘以列总和，然后除以总和。如果此条件未得到验证，我们必须使用下一个测试。

**7- Fisher 精确检验**

当你的列联表中的一个或多个单元格的预期频率小于五时，可以将此测试视为卡方测试的替代品。这使得它在小样本量或处理稀疏数据时特别有价值。

```py
import numpy as np
from scipy.stats import fisher_exact

# Create a contingency table
# Example data: treatment group vs. control group with success and failure outcomes
# Treatment group: 12 successes, 5 failures
# Control group: 8 successes, 7 failures
contingency_table = np.array([[12, 5],
                              [8, 7]])

# Perform Fisher's Exact Test
odds_ratio, p_value = fisher_exact(contingency_table)

# Print results
print('Results of Fisher's Exact Test:')
print(f'Odds ratio: {odds_ratio}')
print(f'P-value: {p_value}')

# Decision based on p-value
alpha = 0.05
if p_value < alpha:
    print("Reject the null hypothesis: There is a significant association between the treatment and the outcome.")
else:
    print("Fail to reject the null hypothesis: There is no significant association between the treatment and the outcome.")
```

值得注意的是，虽然 Fisher 精确检验通常用于 2×2 列联表，但可以使用 Python 的“**scipy.stats**”模块中的“**fisher_exact**”函数扩展到更大的表。然而，对于大于 2×2 的列联表，计算量很大，并且“fisher_exact”不支持。相反，你可以使用其他库，如“**statsmodels**”来处理更大的表。以下是一个 Python 代码示例：

```py
from statsmodels.stats.contingency_tables import Table

# Example 7x7 contingency table
contingency_table = np.array([
    [8, 2, 1, 4, 5, 2, 3],
    [1, 5, 3, 2, 7, 4, 6],
    [3, 2, 6, 1, 4, 7, 5],
    [2, 3, 5, 8, 2, 1, 7],
    [5, 4, 2, 3, 6, 2, 8],
    [1, 3, 8, 4, 1, 3, 8],
    [7, 2, 3, 6, 8, 1, 4]
])

# Handle larger contingency tables with statsmodels
table = Table(contingency_table)
result = table.test_nominal_association()
print(result)
```

* * *

**8- 配对 t 检验**

这是之前我提到的学生 t 检验的“相关”版本。该测试用于比较两组相关组的均值，以确定它们之间是否存在统计学上的显著差异。此测试常用于前后研究，或当同一受试者在两种不同条件下进行测量时。

```py
import numpy as np
from scipy.stats import ttest_rel

# Example data: test scores before and after a training program
before = np.array([70, 75, 80, 85, 90])
after = np.array([72, 78, 85, 87, 93])

# Perform paired t-test
t_statistic, p_value = ttest_rel(before, after)

# Print results
print('Results of the paired t-test:')
print(f'T-statistic: {t_statistic}')
print(f'P-value: {p_value}')

# Decision based on p-value
alpha = 0.05
if p_value < alpha:
    print("Reject the null hypothesis: There is a significant difference between the before and after scores.")
else:
    print("Fail to reject the null hypothesis: There is no significant difference between the before and after scores.")
```

* * *

![图片由 Tim Mossholder 在 Unsplash 提供](img/5bc6f8778953165dd29cb1c9cef6e98b.png)

图片由[Tim Mossholder](https://unsplash.com/@timmossholder?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供

> 好的，你能猜到下一个测试是什么吗？如果你认为我们现在将放宽正态性条件，因此需要非参数测试，那么恭喜你。这个非参数测试被称为 Wilcoxon 符号秩检验。

**9- Wilcoxon 符号秩检验**

Wilcoxon 符号秩检验是一种非参数测试，用于比较两个相关样本或单个样本的重复测量，以评估它们的总体“中位数”秩是否不同。当数据不符合正态性假设时，它通常作为配对 t 检验的替代方案。

```py
import numpy as np
from scipy.stats import wilcoxon

# Example data: stress scores before and after a meditation program
before = np.array([10, 15, 20, 25, 30])
after = np.array([8, 14, 18, 24, 28])

# Perform Wilcoxon signed-rank test
statistic, p_value = wilcoxon(before, after)

# Print results
print('Results of the Wilcoxon Signed-Rank Test:')
print(f'Statistic: {statistic}')
print(f'P-value: {p_value}')

# Decision based on p-value
alpha = 0.05
if p_value < alpha:
    print("Reject the null hypothesis: There is a significant difference between the before and after scores.")
else:
    print("Fail to reject the null hypothesis: There is no significant difference between the before and after scores.")
```

**10- McNemar 检验**

是的，这正是你所想的；这是配对 t 检验的对应物，但适用于依赖变量是分类的情况。

```py
import numpy as np
from statsmodels.stats.contingency_tables import mcnemar

# Create a contingency table
# Example data: before and after treatment
# [[before success, before failure],
#  [after success, after failure]]
contingency_table = np.array([[15, 5],  # before success, before failure
                              [3, 17]]) # after success, after failure

# Perform McNemar test
result = mcnemar(contingency_table, exact=True)

# Print results
print('Results of the McNemar Test:')
print(f'Statistic: {result.statistic}')
print(f'P-value: {result.pvalue}')

# Decision based on p-value
alpha = 0.05
if result.pvalue < alpha:
    print("Reject the null hypothesis: There is a significant difference between before and after proportions.")
else:
    print("Fail to reject the null hypothesis: There is no significant difference between before and after proportions.")
```

## 摘要

在这部分，我介绍了三种常见的统计测试的主要组别。第一组在分析单个总体（单样本学生 t 检验、二项检验和卡方拟合优度检验）时是必要的。第二组（两个独立样本 t 检验、Mann-Whitney U 检验和独立性卡方检验（Fisher 精确检验））专注于在检查一个依赖变量和一个独立变量之间的关系（特别是恰好有两个独立组）时计算 p 值。在第三组中，我讨论了在假设独立变量的两个水平之间存在依赖性时所需的测试（配对 t 检验、Wilcoxon 符号秩检验和 McNemar 检验）。

> [**掌握统计测试（第二部分）：选择适合您数据的正确测试指南**](https://medium.com/@shreef.nasser/mastering-statistical-tests-part-ii-your-guide-to-choosing-the-right-test-for-your-data-2d33deda59ad)

在第二部分，我将探讨当单个独立变量的水平（无论是独立的还是依赖的）超过两个时，具体需要哪些测试。

* * *

> 如果你觉得这篇文章有价值，请通过 👏 **鼓掌**、📝 留下 **评论** 或请我喝一杯 **[咖啡](https://www.buymeacoffee.com/Sheref)** ☕️ 来支持我！你的鼓励将激发更多基于数据的洞察。此外，你也可以在 **[LinkedIn](https://www.linkedin.com/in/ablshe/)** 上与我联系，继续对话和交流想法！

* * *

## 参考文献

[1] [`stats.oarc.ucla.edu/sas/whatstat/what-statistical-analysis-should-i-usestatistical-analyses-using-sas/`](https://stats.oarc.ucla.edu/sas/whatstat/what-statistical-analysis-should-i-usestatistical-analyses-using-sas/)

[2] [`stats.oarc.ucla.edu/other/mult-pkg/whatstat/#assumption`](https://stats.oarc.ucla.edu/other/mult-pkg/whatstat/#assumption)

[3] [`www.stat.berkeley.edu/~aldous/Real_World/ASA_statement.pdf`](https://www.stat.berkeley.edu/~aldous/Real_World/ASA_statement.pdf)
