# 处理缺失数据

> 原文：[`towardsdatascience.com/addressing-missing-data-f6f7920bcc55`](https://towardsdatascience.com/addressing-missing-data-f6f7920bcc55)

在一个理想的世界里，我们希望与干净、完整且准确的数据集一起工作。然而，现实世界的数据很少符合我们的期望。我们经常遇到包含噪声、不一致性、异常值和缺失值的数据集，这需要谨慎处理才能获得有效结果。特别是，缺失数据是一个不可避免的挑战，我们如何处理它对我们的预测模型或分析的结果有重大影响。

为什么？

原因隐藏在定义中。**缺失数据**是那些如果观察到的话，对分析**有意义的**未观察到的值。

![由 Tanja Tepavac 在 Unsplash 上拍摄的照片](img/545c7c42927fba0e8a1d582e62d9db68.png)

由 [Tanja Tepavac](https://unsplash.com/@ttepavac?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上拍摄的照片

在文献中，我们可以找到几种处理缺失数据的方法，但根据缺失数据的性质，选择正确的技术至关重要。简单地删除包含缺失值的行可能会导致偏差或丢失重要的见解。填充错误值也可能导致扭曲，影响最终结果。因此，在决定纠正措施之前，了解数据中缺失的性质是至关重要的。

缺失的性质可以简单地分为三类：

+   **完全随机缺失 (MCAR)**，其中缺失与缺失数据本身没有关系。

+   **随机缺失 (MAR)**，其中缺失与观察到的数据有关，但与缺失数据本身无关。

+   **非随机缺失 (MNAR)**，其中缺失与未观察到的数据有关。这就是为什么它更复杂的原因。

这些术语和定义最初可能看起来令人困惑，但希望阅读这篇文章后它们会变得清晰。在接下来的章节中，有一些关于不同类型缺失的例子，以及使用 *missingno* 库对数据进行分析和可视化的说明。

为了展示不同的缺失类型，本文使用了 ***2021 年 8 月至 2023 年 8 月的*** ***国家健康与营养检查调查 (NHANES)*** 数据，用于 ***糖尿病*** 研究 [1]。这是一个开源数据，可以通过此 [链接](https://wwwn.cdc.gov/nchs/nhanes/search/datapage.aspx?Component=Questionnaire&Cycle=2021-2023) 下载。

调查数据可以下载为 .xpt 文件。我们可以将其转换为 pandas DataFrame 以进行操作：

```py
import pandas as pd
# Path to the XPT file
file_path = 'DIQ_L.xpt'
# Read the XPT file into a DataFrame
df = pd.read_sas(file_path, format='xport', encoding='utf-8')
```

在这个数据集中，**SEQN** 显示受访者的序列号。所有其他列对应于调查中的一个问题。每个问题的简短描述如下：

+   **DIQ010:** 医生告诉你有糖尿病吗？

+   **DID040:** 第一次被告知你有糖尿病时的年龄？

+   **DIQ160:** 你是否曾被告知你有糖尿病前期？

+   **DIQ180:** 过去三年内是否进行过血液检测？

+   **DIQ050:** 你现在是否在服用胰岛素？

+   **DID060:** 服用胰岛素有多长时间？

+   **DIQ060U:** 测量单位

+   **DIQ070:** 是否服用降糖药？

如果你想了解更多关于调查中的问题和选项，你可以从这个[链接](https://wwwn.cdc.gov/Nchs/Nhanes/2021-2022/DIQ_L.htm)开始阅读。

* * *

### **探索缺失值**

为了理解缺失值的性质，我们应该了解缺失数据的模式和分布。

让我们首先讨论如何基本判断我们的数据是否有缺失和/或空值。

```py
# Display the first few rows of df
df.head()
```

![DataFrame 的前几行](img/f1bde17f47b8f8299a2439a63e1c0b23.png)

DataFrame 的前几行

对于这个案例，我们可以从第一行就看到，数据中有很多空值。下面的代码可以用来查看每个变量中有多少缺失值。

```py
#shows how many null values in each column
df.isna().sum()
# Missingno bar chart
msno.bar(df, figsize=(4,4))
```

![Missingno 条形图：每列缺失值的可视化表示](img/a4d3e7473d1b833017e18fad302e7561.png)

Missingno 条形图：每列缺失值的可视化表示

现在，更重要的一个问题：

> _🧠 W_hat 我们可以做来理解缺失值的性质？

使用缺失值图和原始数据创建热图可能会有所帮助。

```py
def create_missingness_map(mis_data):
    columns=mis_data.columns
    print(columns)
    mis_map=pd.DataFrame(data=np.zeros(mis_data.shape), columns=mis_data.columns, dtype=int)
    for col in columns:
        col_mis_index=mis_data[mis_data[col].isnull()].index
        mis_map.loc[col_mis_index,col]=1    
    return mis_map

mis_map = create_missingness_map(df)
mis_map
```

```py
# Compute correlations between missingness and original data
correlation_matrix = pd.DataFrame(index=mis_map.columns, columns=df.columns)
```

```py
for mis_col in mis_map.columns:
    for col in df.columns:
        if mis_col != col:
            # Compute Spearman correlation (ignoring NaNs)
            correlation = mis_map[mis_col].corr(df[col].apply(lambda x: np.nan if pd.isnull(x) else x), method='spearman')
            correlation_matrix.loc[mis_col, col] = correlation

correlation_matrix = correlation_matrix.astype(float)

# Plot the heatmap
plt.figure(figsize=(10, 8))
sns.heatmap(correlation_matrix, annot=True, fmt=".2f", cmap="coolwarm", cbar=True)
plt.title("Correlation Heatmap: Missingness Patterns")
plt.xlabel("Original Data Columns")
plt.ylabel("Missingness Indicators")
plt.tight_layout()
plt.show()
```

![缺失值相关性热图](img/0dac9166bba7589df51d9eb95bfb1859.png)

缺失值相关性热图

在这个热图中，红色表示列的缺失与相应列的值呈正相关，这表明缺失不是随机的。我们可以看到 DID060、DIQ060U、DIQ050 变量的缺失之间存在相关性。

深蓝色表示负相关性，这意味着数据的出现降低了相应列中缺失的可能性，就像我们在 DIQ070 和 DIQ180 之间看到的那样。白色或灰色表示没有依赖性。

让我们进一步讨论缺失值的性质。

* * *

### 完全随机缺失 (MCAR)

数据点的缺失与数据集中任何变量的值（包括自身）完全独立。

> _🤔 W_hat 是这究竟是什么意思？

这意味着我们不应该看到；

+   通过观察变量的分布，变量的某个值总是缺失。

+   当另一个变量具有特定值时，变量的单位总是缺失。

+   两个或多个变量总是同时缺失或观测。

> *🤨* 我们如何知道我们的缺失类型是 MCAR？

+   对具有缺失数据和具有观测数据的其他变量的均值差异应用 t 检验

+   应用卡方检验来检查值的频率

我们可以使用 missingno 矩阵来直观地解释变量的缺失是否依赖于任何其他变量或完全随机。让我们寻找问题 DIQ160 的缺失值（即：你是否曾被告知你有糖尿病前期？）：

```py
df.sort_values(by=['DIQ160'], inplace = True)
msno.matrix(df, figsize=(4,4))
plt.show()
```

![Msno 矩阵显示 DIQ160 的缺失是完全随机的](img/7f8b67e1766a4fcfac131243dd04dcb4.png)

Msno 矩阵显示 DIQ160 的缺失是完全随机的

从图表上看，DIQ160 的缺失似乎是完全随机的。然而，我们应该对其进行测试以确保。我们可以使用之前创建的缺失性图，然后应用卡方检验并计算 p 值以接受或拒绝假设：“DIQ160 的缺失与其他变量无关。”

```py
from scipy.stats import chi2_contingency

# List of columns for which to test missingness against DIQ160
columns_to_test = ["DIQ010", "DID040", "DIQ180", "DIQ050", "DID060", "DIQ060U", "DIQ070"]

# Loop through each column and run the chi-squared test
for column in columns_to_test:
    # Create a crosstab between DIQ160 and the missingness of the current column
    tab1 = pd.crosstab(df["DIQ160"], mis_map[column])

    # Perform the chi-squared test
    chi2, p, dof, ex = chi2_contingency(tab1)

    # Print results
    print(f"nTesting column: {column}")
    print("p-value: {:.4f}".format(p))
    if p < 0.05:
        print(f"Reject null hypothesis >> Missingness of DIQ160 is not independent of {column}")
    else:
        print(f"Fail to reject null hypothesis >> Missingness of DIQ160 is independent of {column}")
```

![卡方检验结果](img/0bd2c076e8090c345c8d9f3faccba851.png)

卡方检验结果

如你所见，尽管从可视化中理解起来并不容易，DIQ160 的缺失与 DIQ070 变量的值之间存在依赖关系。如果不是这种情况，我们就可以得出结论，DIQ160 的缺失是 MCAR。

### 随机缺失（MAR）

变量的缺失取决于任何其他变量的值，而不是缺失变量的自身值。这个定义最初可能有点令人困惑，因为我们说它是“随机的”，尽管实际上并不是随机的，而是与其他变量相关。

> _🤔 W_hat 是什么意思？

这再次意味着，我们不应该通过观察变量的自身分布来判断变量某个特定值总是缺失。然而这次；

+   当另一个变量具有某个特定值时，变量的单位可能总是缺失，

或者

+   两个或更多变量可能同时缺失或被观察到。

在我们的糖尿病调查数据中，我们可以猜测变量 DIQ060U（即你使用胰岛素有多长时间？）的缺失依赖于变量 DID060（即单位 -月，年-），因为如果受访者没有使用胰岛素，他们可能没有给出持续时间。

我们可以绘制 msno 矩阵来直观地检验这个猜测。

```py
df.sort_values(by=['DIQ060U'], inplace = True)
msno.matrix(df, figsize=(4,4))
plt.show()

#or vice versa

df.sort_values(by=['DID060'], inplace = True)
msno.matrix(df, figsize=(4,4))
plt.show()
```

![Msno 矩阵显示 DID060 和 DIQ060U 变量缺失的相关性](img/80ab55b708da0fa33ea390873b18673e.png)

Msno 矩阵显示 DID060 和 DIQ060U 变量缺失的相关性

如矩阵图所示，当 DIQ060U 缺失时，DID060 也缺失。这个变量的缺失依赖于另一个变量的缺失。

那么 DID040 变量的缺失（即第一次告诉你患有糖尿病时的年龄），可能是 MCAR 或 MAR。

```py
df.sort_values(by=['DID040'], inplace = True)
msno.matrix(df, figsize=(4,4))
plt.show()
```

![Msno 矩阵显示 DID040 缺失与其他突出变量的依赖关系](img/b3319caad5dd031e31b6157f70822e3f.png)

Msno 矩阵显示 DID040 缺失与其他突出变量的依赖关系

再次，图表清楚地显示我们，DID040 的缺失与其他变量的缺失相关，因此我们可以得出结论，缺失类型是 MAR。

### 非随机缺失（MNAR）

变量的缺失取决于自身。在这种情况下，在建模过程中不能忽略缺失性。每个案例都应该仔细分析。

难点在于首先理解 MNAR（Missing Not At Random，非随机缺失）。通常情况下，如果你不是该领域的专家，很难注意到某些数据缺失。因此，在开始建模过程之前，与专家一起分析数据非常重要。

* * *

我们通常倾向于在花费更多时间进行预处理之前就跳入建模。然而，值得记住的是，我们处理缺失数据的方式可能会破坏模型的表现。

在这篇文章中，我们讨论了使用 missingno 库的视觉化和假设检验来理解缺失数据性质的方法。在确定缺失性质后，我们可以选择适当的策略来处理它们。在我的下一篇文章中，我将提供更多关于这些策略的信息。我们将进一步讨论不同的插补技术。请保持关注！

[1] 国家健康与营养调查（NHANES）数据（2021 年 8 月 – 2023 年 8 月），wwwn.cdc.gov
