# 掌握统计检验（第二部分）：您的数据检验指南

> 原文：[`towardsdatascience.com/mastering-statistical-tests-part-ii-your-guide-to-choosing-the-right-test-for-your-data-2d33deda59ad`](https://towardsdatascience.com/mastering-statistical-tests-part-ii-your-guide-to-choosing-the-right-test-for-your-data-2d33deda59ad)

# 掌握统计检验（第二部分）

![Annie Spratt 在 Unsplash 上的照片](img/c466e902c0f60a16182dc99970ae7999.png)

Photo by [Annie Spratt](https://unsplash.com/@anniespratt?utm_source=medium&utm_medium=referral) on [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)

在[第一部分](https://medium.com/towards-data-science/statistical-tests-demystified-how-to-choose-the-best-test-for-your-data-part-i-688a4b2a23b7)中，我探讨了各种统计检验，这些检验根据独立变量（我专注于只有一个独立变量的场景）和因变量（再次，我只考虑一个因变量）的数量以及独立变量内的水平和这些水平的独立性等标准进行分类。在此基础上，第二部分将分析扩展到涉及独立变量中两个以上（水平）组的场景，甚至增加独立变量的数量。在这里，我深入探讨了针对这些复杂配置的专门检验，提供了它们有效应用的见解。

* * *

> [**掌握统计检验**](https://towardsdatascience.com/statistical-tests-demystified-how-to-choose-the-best-test-for-your-data-part-i-688a4b2a23b7)

* * *

### 11- 单因素方差分析（ANOVA）

该检验用于确定三个或更多独立组的独立变量均值之间是否存在显著差异。它有助于确定至少一个组均值与其他组均值不同，使其成为比较多个数据集和识别实验研究中潜在模式的关键工具。在提供 Python 示例之前，我想提醒大家，在执行检验之前应验证以下四个条件：

+   **正态性**：每个组内的因变量应大致呈正态分布。这可以通过使用**[Shapiro-Wilk 检验](https://en.wikipedia.org/wiki/Shapiro–Wilk_test)**或通过视觉检查 Q-Q 图来检查。

+   **同方差性（即方差相等）**：每个组内的方差应大致相等。这个假设可以通过使用**[Levene 的检验](https://en.wikipedia.org/wiki/Levene%27s_test)**来测试。

+   **随机抽样**：数据应通过随机抽样过程收集，以确保样本能够代表总体。

+   **因变量测量**：因变量应以区间或比率尺度进行测量（即，它应该是一个连续变量）。

> 第一和第二个假设（观察独立性、正态性）的轻微违反通常不是关键性的。测试统计量的抽样分布相当稳健，尤其是在较大的样本量下，如果所有因素水平上的样本量相等，则更是如此。

```py
 import scipy.stats as stats
import pandas as pd

# Sample data: weight loss (in kg) for three different diets
data = {
    'Diet_A': [2.1, 2.5, 3.0, 3.2, 2.7],
    'Diet_B': [2.0, 2.2, 2.4, 2.8, 2.5],
    'Diet_C': [1.8, 2.0, 2.1, 2.2, 1.9]
}

# Convert the data to a DataFrame
df = pd.DataFrame(data)

# Perform one-way ANOVA
f_statistic, p_value = stats.f_oneway(df['Diet_A'], df['Diet_B'], df['Diet_C'])

print(f'F-statistic: {f_statistic:.2f}')
print(f'p-value: {p_value:.4f}')

# Interpretation
if p_value < 0.05:
    print("There is a statistically significant difference between the groups.")
else:
    print("There is no statistically significant difference between the groups.")
```

现在，如果单因素方差分析（ANOVA）测试的 p 值表明拒绝零假设，这表明至少有两个组之间的均值存在统计学上的显著差异。然而，它并没有指定哪些组彼此不同。为了确定具体差异的组，你需要进行事后检验，例如[Tukey 的诚实显著差异（HSD）测试](https://en.wikipedia.org/wiki/Tukey%27s_range_test#:~:text=Tukey's%20range%20test%2C%20also%20known,comparison%20procedure%20and%20statistical%20test).)

### **12- Kruskal-Wallis 检验**

该测试是一种非参数方法，用于确定独立变量的三个或更多独立组的中位数之间是否存在统计学上的显著差异。当不符合正态性和同方差性假设时，它是单因素 ANOVA 的替代方案。

```py
import numpy as np
import scipy.stats as stats
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Generate synthetic data
np.random.seed(42)

# Normally distributed data for Low_Revenue
low_revenue = np.random.normal(loc=1.5, scale=0.5, size=50)

# Skewed data for Medium_Revenue
medium_revenue = np.random.exponential(scale=1.5, size=50)

# Normally distributed data for High_Revenue but with higher variance
high_revenue = np.random.normal(loc=1.5, scale=1.5, size=50)

# Create DataFrame
data = {
    'Low_Revenue': low_revenue,
    'Medium_Revenue': medium_revenue,
    'High_Revenue': high_revenue
}
df = pd.DataFrame(data)

# Checking Normality with Shapiro-Wilk Test
for column in df.columns:
    stat, p = stats.shapiro(df[column])
    print(f'{column} - Shapiro-Wilk Test Statistics={stat:.3f}, p={p:.3f}')
    if p > 0.05:
        print(f'{column} follows a normal distributionn')
    else:
        print(f'{column} does not follow a normal distributionn')

# Checking Homogeneity of Variances with Levene's Test
stat, p = stats.levene(df['Low_Revenue'], df['Medium_Revenue'], df['High_Revenue'])
print(f'Levene's Test - Statistics={stat:.3f}, p={p:.3f}')
if p > 0.05:
    print('The variances are equaln')
else:
    print('The variances are not equaln')

# Perform Kruskal-Wallis H-test
stat, p_value = stats.kruskal(df['Low_Revenue'], df['Medium_Revenue'], df['High_Revenue'])
print(f'Kruskal-Wallis statistic: {stat:.2f}')
print(f'p-value: {p_value:.4f}')

# Interpretation
if p_value < 0.05:
    print("There is a statistically significant difference between the groups.")
else:
    print("There is no statistically significant difference between the groups.")
```

### 13- 独立性卡方检验（3 个或更多组）

卡方检验在分析分类数据时作为单因素 ANOVA 的对立面。虽然 ANOVA 检查连续变量组之间的均值差异，但卡方检验评估离散变量类别之间的关联或频率差异。

```py
import pandas as pd
import numpy as np
from scipy.stats import chi2_contingency

# Example data: DataFrame with grades ('Pass' or 'Fail') in three subjects
data = {
    'Subject 1': np.random.choice(['Pass', 'Fail'], size=10),
    'Subject 2': np.random.choice(['Pass', 'Fail'], size=10),
    'Subject 3': np.random.choice(['Pass', 'Fail'], size=10)
}

# Create Pandas DataFrame
df = pd.DataFrame(data)

# Print the DataFrame
print("DataFrame with Grades:")
print(df)

# Perform chi-square test of independence
observed = pd.crosstab(df['Subject 1'], [df['Subject 2'], df['Subject 3']])
chi2, p, dof, expected = chi2_contingency(observed)

# Output results
print("nChi-square Test Results:")
print(f"Chi-square statistic: {chi2}")
print(f"P-value: {p}")
print(f"Degrees of freedom: {dof}")
print("nExpected frequencies (based on independence assumption):")
print(expected)

# Decision based on p-value
alpha = 0.05
if p < alpha:
    print("nReject the null hypothesis: There is a significant relationship between the variables.")
else:
    print("nDo not reject the null hypothesis: There is no significant relationship between the variables.")
```

记住，我们的变量是主题类型和学生的最终成绩（通过/不通过）。这两个变量都是分类的。

* * *

> *到现在为止，你可能想知道如果我们有三个或更多独立变量的级别，并且它们是**依赖的**，会发生什么。嗯，这正是我们将在接下来的三个测试中讨论的内容。*

* * *

### 14- 单因素重复测量 ANOVA

如果你将单因素重复测量 ANOVA 视为配对 t 检验的扩展，恭喜你！你走在了正确的道路上。例如，这项测试可以应用于评估受试者在四种不同咖啡因摄入水平下（无咖啡因、低咖啡因、中咖啡因、高咖啡因）的反应时间（依赖变量）的研究。在进行此测试之前，请确保满足正态性和方差齐性的假设。

```py
import pandas as pd
import numpy as np
import statsmodels.api as sm
from statsmodels.formula.api import ols
from statsmodels.stats.anova import AnovaRM

# Simulate data
np.random.seed(42)

# Number of participants
n = 30

# Caffeine levels
caffeine_levels = ['no_caffeine', 'low_caffeine', 'moderate_caffeine', 'high_caffeine']

# Simulate reaction times for each caffeine level
reaction_times = {
    'no_caffeine': np.random.normal(loc=250, scale=15, size=n),
    'low_caffeine': np.random.normal(loc=240, scale=15, size=n),
    'moderate_caffeine': np.random.normal(loc=230, scale=15, size=n),
    'high_caffeine': np.random.normal(loc=220, scale=15, size=n)
}

# Create a list to store the data
data = []

# Populate the data list
for participant in range(1, n+1):
    for level in caffeine_levels:
        data.append({
            'participant': participant,
            'caffeine_level': level,
            'reaction_time': reaction_times[level][participant-1]
        })

# Create DataFrame
df = pd.DataFrame(data)

# Perform one-way repeated measures ANOVA
aovrm = AnovaRM(df, 'reaction_time', 'participant', within=['caffeine_level'])
res = aovrm.fit()

# Print the results
print(res)

# Extract the p-value using iloc
p_value = res.anova_table['Pr > F'].iloc[0]

# Set significance level
alpha = 0.05

# Print the decision
if p_value < alpha:
    print(f"Reject the null hypothesis (p-value = {p_value:.4f})")
else:
    print(f"Fail to reject the null hypothesis (p-value = {p_value:.4f})")
```

### 15- Friedman 测试

Friedman 测试类似于重复测量的单因素 ANOVA，但它用于当依赖变量不是区间且不是正态分布，而是序数时。这使得 Friedman 测试适合分析排名数据或序数尺度，其中传统参数测试不适用。例如，它可以用于比较研究中多个受试者不同治疗或条件下的排名，为重复测量的 ANOVA 提供**非参数替代方案**。

```py
import pandas as pd
import numpy as np
from scipy.stats import friedmanchisquare

# Simulate ordinal data
np.random.seed(42)

# Number of participants
n = 30

# Create ordinal reaction times for each caffeine level
reaction_times = {
    'no_caffeine': np.random.randint(1, 5, size=n),
    'low_caffeine': np.random.randint(1, 5, size=n),
    'moderate_caffeine': np.random.randint(1, 5, size=n),
    'high_caffeine': np.random.randint(1, 5, size=n)
}

# Create a DataFrame
df = pd.DataFrame(reaction_times)
df['participant'] = np.arange(1, n+1)

# Perform the Friedman test
stat, p_value = friedmanchisquare(df['no_caffeine'], df['low_caffeine'], df['moderate_caffeine'], df['high_caffeine'])

# Print the results
print(f"Friedman test statistic: {stat:.4f}")
print(f"P-value: {p_value:.4f}")

# Set significance level
alpha = 0.05

# Print the decision
if p_value < alpha:
    print(f"Reject the null hypothesis (p-value = {p_value:.4f})")
else:
    print(f"Fail to reject the null hypothesis (p-value = {p_value:.4f})")
```

### 16- 科克伦 Q 检验

该测试用于确定在三个或更多相关组之间二元因变量是否存在差异。它与单因素重复测量方差分析类似，但设计用于二元数据而不是连续数据，**使其成为 McNemar 测试的扩展**。这种测试特别适用于分析纵向研究设计，并且在参与者经历了多次试验或治疗时经常被采用。通过比较不同条件下的二元结果比例（例如，成功/失败、是/否），Cochran 的 Q 测试有助于确定相关组之间是否存在统计上显著的结果差异。

```py
import pandas as pd
import numpy as np
from statsmodels.stats.contingency_tables import cochrans_q

# Simulate binary outcome data
np.random.seed(42)
n = 30

# Create binary outcomes for each condition
data = {
    'no_caffeine': np.random.randint(0, 2, size=n),
    'low_caffeine': np.random.randint(0, 2, size=n),
    'moderate_caffeine': np.random.randint(0, 2, size=n),
    'high_caffeine': np.random.randint(0, 2, size=n)
}

# Create DataFrame
df = pd.DataFrame(data)

# Perform Cochran's Q test
result = cochrans_q(df)

# Extract the test statistic and p-value
stat = result.statistic
p_value = result.pvalue

# Print the results
print("Cochran's Q Test:")
print(f"Cochran's Q statistic: {stat:.4f}")
print(f"P-value: {p_value:.4f}")

# Set significance level
alpha = 0.05

# Print the decision
if p_value < alpha:
    print(f"Reject the null hypothesis (p-value = {p_value:.4f})")
else:
    print(f"Fail to reject the null hypothesis (p-value = {p_value:.4f})")
```

然而，如果你最终拒绝了零假设，你可能想用 Cochran 的*Q*测试后进行事后分析。

* * *

> 现在，如果我们有一个或多个独立变量，而不是一个，并且每个独立变量都有独立水平，会发生什么呢？

![图片由 No Revisions 在 Unsplash 提供](img/867ae3c675aac3c4d532331f99724642.png)

图片由[No Revisions](https://unsplash.com/@norevisions?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供

* * *

### 17- 因子方差分析（N-WAY ANOVA）测试

当存在**多个**分类**独立**变量（因素），无论是否有它们的交互作用，以及一个正态分布的连续因变量时，应用此测试。这种统计技术能够检验独立变量的主效应及其对因变量方差的交互作用。它假定残差遵循正态分布，组间方差齐性，观测值独立。

```py
import pandas as pd
import statsmodels.api as sm
from statsmodels.formula.api import ols

# Hypothetical data
data = {
    'Gender': ['Male', 'Male', 'Male', 'Male', 'Male', 'Male',
               'Female', 'Female', 'Female', 'Female', 'Female', 'Female'],
    'Education_Level': ['High School', 'High School', 'Bachelor's Degree', 'Bachelor's Degree', 'Master's Degree', 'Master's Degree',
                        'High School', 'High School', 'Bachelor's Degree', 'Bachelor's Degree', 'Master's Degree', 'Master's Degree'],
    'Salary': [40000, 38000, 60000, 62000, 80000, 78000,
               35000, 36000, 58000, 59000, 75000, 73000]
}

# Create DataFrame
df = pd.DataFrame(data)

# Convert categorical variables to categorical type
df['Gender'] = pd.Categorical(df['Gender'])
df['Education_Level'] = pd.Categorical(df['Education_Level'])

# Fit the ANOVA model
formula = 'Salary ~ C(Gender) + C(Education_Level) + C(Gender):C(Education_Level)'
model = ols(formula, data=df).fit()
anova_table = sm.stats.anova_lm(model, typ=2)

# Print ANOVA table
print("ANOVA Table:")
print(anova_table)
print()

# Extract p-values
p_gender = anova_table.loc['C(Gender)', 'PR(>F)']
p_education = anova_table.loc['C(Education_Level)', 'PR(>F)']
p_interaction = anova_table.loc['C(Gender):C(Education_Level)', 'PR(>F)']

# Set significance level
alpha = 0.05

# Decision based on p-values
if p_gender < alpha:
    print(f"Reject the null hypothesis for Gender (p-value = {p_gender:.4f})")
else:
    print(f"Accept the null hypothesis for Gender (p-value = {p_gender:.4f})")

if p_education < alpha:
    print(f"Reject the null hypothesis for Education Level (p-value = {p_education:.4f})")
else:
    print(f"Accept the null hypothesis for Education Level (p-value = {p_education:.4f})")

if p_interaction < alpha:
    print(f"Reject the null hypothesis for Interaction (p-value = {p_interaction:.4f})")
else:
    print(f"Accept the null hypothesis for Interaction (p-value = {p_interaction:.4f})")
```

### 18- "非参数" N-way ANOVA 测试

好吧！如果你在想，当违反了正态性和同方差条件，并且因变量是序数时，我们需要扩展 Kruskal-Wallis 测试；很抱歉告诉你，这种扩展在统计学中根本不存在。作为替代，我们有两种近似方法（我推荐阅读 Charles Holbert 这篇很好的[博客](https://www.cfholbert.com/blog/nonparametric_two_way_anova/)，代码是用 R 给出的）：

+   将数据转换为等级，然后对这些等级进行参数两因素方差分析。这种等级转换技术有助于确定组间等级是否存在显著差异。此外，对数据等级的事后比较可以确定哪些特定组之间存在差异。

+   使用**序数逻辑回归**，它提供了对对数优势比尺的通用对比（[Harrell 2015](https://link.springer.com/book/10.1007/978-3-319-19425-7)）。这种方法特别适用于分析序数数据，并为理解变量之间的关系提供了一个稳健的框架，而不依赖于参数方差分析的严格假设。

我将为第二种方法提供一个 Python 代码：

```py
import pandas as pd
import numpy as np
import statsmodels.api as sm
from statsmodels.miscmodels.ordinal_model import OrderedModel

# Create a small dataset
data = {
    'Study_Hours': [2, 3, 5, 7, 8, 10, 12, 15, 16, 18],
    'Attendance': [80, 85, 70, 75, 90, 95, 60, 88, 92, 96],
    'Grade': [1, 2, 2, 3, 3, 4, 1, 4, 4, 5]  # Ordinal grade (1 to 5)
}

df = pd.DataFrame(data)

# Check the first few rows of the DataFrame
print(df.head())

# Define X (independent variables) and y (dependent variable)
X = df[['Study_Hours', 'Attendance']]
y = df['Grade']

# Fit ordered logistic regression model (do not add constant)
model = OrderedModel(y, X, distr='logit')
result = model.fit(method='bfgs')

# Print summary of the regression
print(result.summary())

# Hypothesis testing: Check p-values to decide whether to accept or reject null hypothesis
alpha = 0.05  # Significance level

# Check p-values of the predictor coefficients only (exclude thresholds)
predictor_pvalues = result.pvalues[:X.shape[1]]
reject_null = False
for i, p_value in enumerate(predictor_pvalues):
    if p_value < alpha:
        print(f"Reject the null hypothesis for predictor '{X.columns[i]}': p-value = {p_value:.4f}")
        reject_null = True
    else:
        print(f"Accept the null hypothesis for predictor '{X.columns[i]}': p-value = {p_value:.4f}")

# Overall model significance (Wald test)
if reject_null:
    print("At least one predictor is significant, hence reject the null hypothesis of no relationship.")
else:
    print("Accept the null hypothesis: There is no significant relationship between predictors and grades.")
```

### 19- 因子逻辑回归方法

因子逻辑回归是逻辑回归的扩展，它允许分析两个或更多分类独立变量（因素）在**二元因变量**上的交互作用。这种方法有助于理解每个因素的主要效应，以及因素组合如何影响结果的概率，从而提供对数据中关系的更全面视角。

```py
import statsmodels.api as sm
import pandas as pd
import numpy as np

# Generating synthetic data
np.random.seed(0)
n = 100  # Number of samples
X = np.random.normal(size=(n, 2))  # Two independent variables
y = np.random.binomial(1, 0.5, size=n)  # Binary outcome variable

# Creating a DataFrame
df = pd.DataFrame({'X1': X[:, 0], 'X2': X[:, 1], 'Outcome': y})

# Define predictors and target variable
predictors = ['X1', 'X2']
target = 'Outcome'

# Fit the logistic regression model
model = sm.Logit(df[target], df[predictors])
result = model.fit()

# Print model summary
print(result.summary())

# Decision on null hypothesis based on p-values
alpha = 0.05  # significance level

print("nNull Hypothesis Decision:")
for idx, p_value in enumerate(result.pvalues):
    if p_value < alpha:
        print(f"Reject null hypothesis for predictor '{predictors[idx]}'.")
    else:
        print(f"Fail to reject null hypothesis for predictor '{predictors[idx]}'.")
```

其中，截距和预测变量（x1 和 x2）的零假设是：

+   截距为零。

+   预测变量对结果的逻辑概率（或等价地，概率）没有影响。

* * *

## 摘要

在这篇文章中，我探讨了三种主要的常见统计测试组。第一组包括单因素方差分析、Kruskal-Wallis 和卡方检验，这些测试适用于涉及单个独立变量和多个水平的场景，无论因变量是区间、有序还是分类。第二组测试（单因素重复测量方差分析、Friedman 和 Cochran 的 Q 检验）放宽了这些水平之间的独立性假设。最后，我深入探讨了涉及多个独立变量（每个变量具有不同水平）的先进技术（多因素方差分析、有序逻辑回归和因子逻辑回归）。

* * *

> 如果您觉得这篇文章有价值，请通过 👏 **鼓掌**、📝 留下 **评论** 或请我喝一杯 **[咖啡](https://www.buymeacoffee.com/Sheref)** ☕️ 来支持我！您的鼓励将激发更多基于数据的洞察。此外，您也可以在 **[LinkedIn](https://www.linkedin.com/in/ablshe/)** 上与我联系，继续对话和交流想法！

* * *

## 参考文献：

[1] [`stats.oarc.ucla.edu/sas/whatstat/what-statistical-analysis-should-i-usestatistical-analyses-using-sas/`](https://stats.oarc.ucla.edu/sas/whatstat/what-statistical-analysis-should-i-usestatistical-analyses-using-sas/)

[2] [`online.stat.psu.edu/stat500/lesson/10`](https://online.stat.psu.edu/stat500/lesson/10)

[3] [`www.cfholbert.com/blog/nonparametric_two_way_anova/`](https://www.cfholbert.com/blog/nonparametric_two_way_anova/)
