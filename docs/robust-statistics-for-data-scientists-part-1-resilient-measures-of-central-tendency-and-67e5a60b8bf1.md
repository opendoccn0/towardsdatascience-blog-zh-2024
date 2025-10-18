# 数据科学家稳健统计系列第一部分：稳健的中心趋势度量以及...

> 原文：[`towardsdatascience.com/robust-statistics-for-data-scientists-part-1-resilient-measures-of-central-tendency-and-67e5a60b8bf1`](https://towardsdatascience.com/robust-statistics-for-data-scientists-part-1-resilient-measures-of-central-tendency-and-67e5a60b8bf1)

![使用 DALL-E 生成的图片](img/cf43c75d8b50af4d9c13df54abeccde8.png)

使用 DALL-E 生成的图片

* * *

统计在数据科学中的角色是核心的，它将原始数据与可操作的见解联系起来。然而，并非所有统计方法都是平等的，尤其是在面对（混乱的）现实世界数据的残酷现实时。这使我们来到了稳健统计的目的，这是一个旨在抵御数据异常的子领域，这些异常经常使传统的统计方法偏离轨道。

## 经典稳健统计：必要的转变

虽然经典统计学为我们服务得很好，但它们对异常值和极端值的敏感性可能导致误导性的结论。稳健统计学应运而生，旨在在更广泛的条件下提供更可靠的结果。这种方法不是关于不考虑地丢弃异常值，而是关于开发对它们不太敏感的方法。

稳健统计基于弹性的原则。它涉及构建统计方法，这些方法在假设有微小偏差时仍保持不受影响，或影响最小。这种弹性在现实世界的数据分析中至关重要，因为完美分布的数据集是例外，而不是常态。

稳健统计学中的关键概念包括异常值、杠杆点和破坏点。

**异常值和杠杆点**

异常值是显著偏离数据集中其他观察值的观测点。在回归分析中，杠杆点是指独立变量空间中的异常值，它们可以过度影响模型的拟合。在这两种情况下，它们的存在都可能扭曲经典统计分析的结果。

例如，让我们考虑一个数据集，其中我们测量了小时数对考试成绩的影响。一个异常值可能是一个学习很少但得分异常高的学生，而一个杠杆点可能是一个与同龄人相比学习时间异常长的学生。

为了说明，我们将模拟一个包含异常值和杠杆点的简单数据集，并可视化它们对线性回归模型的影响。

```py
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.linear_model import LinearRegression
from scipy import stats
from scipy.stats import median_abs_deviation

def create_model_add_point(x_base, y_base, point=None):
    """Extend base data with an optional point and fit a linear model."""
    x, y = (np.append(x_base, point[0]), np.append(y_base, point[1])) if point else (x_base, y_base)
    model = LinearRegression().fit(x.reshape(-1, 1), y)
    return x, y, model

# Set seed for reproducibility and simulate base dataset
np.random.seed(42)
x_base = np.random.normal(5, 2, 30)
y_base = 0.5 * x_base + np.random.normal(0, 0.5, 30)

# Prepare datasets with base, outlier, and leverage points
datasets = [
    (x_base, y_base, LinearRegression().fit(x_base.reshape(-1, 1), y_base)),  # Base case
    create_model_add_point(x_base, y_base, (4, 10)),  # Adding an outlier
    create_model_add_point(x_base, y_base, (15, 10.5))  # Adding a leverage point
]

# Plotting setup
plt.rcParams.update({'font.size': 15})
sns.set_palette("deep")
fig, axes = plt.subplots(2, 3, figsize=(18, 12))
titles = ["Original Data", "With Outlier", "With Leverage Point"]
special_points = [(None, None), (4, 10), (15, 10.5)]

palette = sns.color_palette()
plot_info = {"Original Data": {"col": palette[0]},
             "With Outlier": {"col": palette[3]},
             "With Leverage Point": {"col": palette[1]}}

# Plotting data points, regression lines, and special points
for i, ((x, y, model), title, (px, py)) in enumerate(zip(datasets, titles, special_points)):
    x_values = np.linspace(min(x), max(x), 100)
    y_values = model.predict(x_values.reshape(-1, 1))
    axes[0, i].scatter(x, y, color=blue, label="Data Points", s=100)
    axes[0, i].plot(x_values, y_values, color="red", label="Linear Fit", lw=3)
    if px is not None:
        axes[0, i].scatter(px, py, color=plot_info[title]["col"], label=title, zorder=5, s=100)
    axes[0, i].set_title(title, fontweight='bold')
    axes[0, i].set_xlabel("Study Hours")
    axes[0, i].set_ylim(-0.5, 11)
    axes[0, i].legend()

axes[0, 0].set_ylabel("Exam Score")

# Plotting intercepts and slopes with adapted colors
bar_colors = [plot_info[title]["col"] for title in titles]
intercepts = [model.intercept_ for _, _, model in datasets]
slopes = [model.coef_[0] for _, _, model in datasets]

axes[1, 0].bar(range(3), intercepts, color=bar_colors)
axes[1, 0].set_title("Estimated intercepts", fontweight='bold')
axes[1, 0].set_xticks(range(3))
axes[1, 0].set_xticklabels(titles)

axes[1, 1].bar(range(3), slopes, color=bar_colors)
axes[1, 1].set_ylim(0.2, 0.7)
axes[1, 1].set_title("Estimated slopes", fontweight='bold')
axes[1, 1].set_xticks(range(3))
axes[1, 1].set_xticklabels(titles)

# Hide the third subplot in the second row as it's not needed
axes[1, 2].axis('off')

plt.tight_layout()
plt.show()
```

![图片由作者提供](img/83fb357a84397bef2db616421eb2c229.png)

图片由作者提供

上面板中的图显示了当引入这些异常值时回归线的影响。异常值的添加会显著地将回归线向上倾斜，增加其截距（见左下角的条形图），从而证明了异常值对模型的影响。相反，杠杆点将回归线拉向自身，增加估计的斜率（见右下角的条形图），同时减少截距，可能导致对数据关系的误导性解释。

**破点**

估计量的破点是指它在产生错误结果之前可以容忍的受污染数据的比例。

为了演示这个概念，让我们比较在存在不断增加的异常值时，均值和中位数作为中心趋势估计量的情况。

```py
# Original data
data = np.random.normal(0, 1, 100)

# Function to introduce outliers
def introduce_outliers(data, proportion):
    n_outliers = int(len(data) * proportion)
    outliers = np.random.normal(20, 5, n_outliers)  # Generating outliers
    return np.concatenate([data[:-n_outliers], outliers])

proportions = np.linspace(0, 0.5, 25)
means = []
medians = []

for proportion in proportions:
    contaminated_data = introduce_outliers(data, proportion)
    means.append(np.mean(contaminated_data))
    medians.append(np.median(contaminated_data))

# Plotting
plt.figure(figsize=(10, 6))
plt.plot(proportions, means, label="Mean", marker="o", linestyle="--", color=palette[3])
plt.plot(proportions, medians, label="Median", marker="x", linestyle="-", color=palette[0])
plt.xlabel("Proportion of Outliers")
plt.ylabel("Value of Estimator")
plt.title("Breakdown Point: Mean vs. Median")
plt.legend()
plt.grid(True)
plt.show()
```

![图片由作者提供](img/7e8387fd5adb8af4822e6f7f3793c522.png)

图片由作者提供

该图显示，中位数具有高破点（50%），这意味着在变得不可靠之前，它可以处理高达 50%的数据被污染。相比之下，均值的破点较低（0%），因为即使是单个极端异常值也会显著改变其值。

总体而言，上述模拟的结果强调了需要稳健的统计方法，这些方法可以减轻此类异常的影响，确保在现实世界场景中进行更可靠和准确的数据分析。

## 稳健的中心趋势和分布度量

![图片由 Billy Huynh 在 Unsplash 提供](img/615bc66ee1929cf2c332d62584f4786a.png)

图片由 [Billy Huynh](https://unsplash.com/@billy_huy?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

异常值可以显著扭曲从传统的中心趋势度量（如均值和标准差）获得的结果。让我们深入了解一些稳健的度量，它们可以提供数据中心趋势和分布的更清晰图景。

### 稳健的中心趋势度量

1.  **中位数**：中位数是一种稳健的中心趋势度量，它将数据集分成两个相等的部分。与均值不同，它不受极端值的影响，因此在存在异常值的情况下是一个可靠的度量。

1.  **Trimmed 均值**：Trimmed 均值通过在计算均值之前从数据集中移除一定百分比的最低和最高值来增强稳健性。这个过程减少了异常值的影响。

1.  **Winsorized 均值**：Winsorized 均值也旨在减少异常值的影响，但它通过用数据中的最近值替换极端值来实现，而不是删除它们。这种方法保持了原始数据集的大小。

让我们创建一个包含异常值的合成数据集，并说明这些稳健的度量与传统均值相比如何。

```py
# Creating a synthetic dataset with outliers
np.random.seed(0)
data = np.random.normal(50, 15, 100)  # Normal distribution
data = np.append(data, [200, 220, 250])  # Adding outliers

# Calculating measures
mean = np.mean(data)
median = np.median(data)
trimmed_mean = stats.trim_mean(data, 0.1)
winsorized_mean = stats.mstats.winsorize(data, limits=[0.1, 0.1]).mean()

# Plotting the histogram and measures
plt.figure(figsize=(10, 6))
plt.hist(data, bins=30, color='skyblue', alpha=0.7, label='Data Distribution')
plt.axvline(mean, color='red', linestyle='--', linewidth=2, label='Mean')
plt.axvline(median, color='green', linestyle='-', linewidth=2, label='Median')
plt.axvline(trimmed_mean, color='blue', linestyle='-.', linewidth=2, label='Trimmed Mean')
plt.axvline(winsorized_mean, color='purple', linestyle=':', linewidth=2, label='Winsorized Mean')

plt.title("Comparison of Central Tendency Measures")
plt.xlabel("Value")
plt.ylabel("Frequency")
plt.legend()
plt.show()
```

![图片由作者提供](img/74633e46c18315589d9ceecbd44082bd.png)

图片由作者提供

在上述示例中，我们生成了一个正态分布，并引入了一些极端异常值来模拟一个现实场景。然后我们计算了均值、中位数、截尾均值和 Winsorized 均值。数据的直方图以及代表每个度量的垂直线说明了中位数、截尾均值和 Winsorized 均值相对于传统均值受异常值影响较小。中位数保持在数据的中心，而截尾和 Winsorized 均值调整以提供更准确的中心趋势表示，比受异常值扭曲的均值更接近中位数。

### 稳健分散度度量

稳健分散度度量，如中位数绝对偏差（MAD）和四分位数范围（IQR），在理解数据集中的变异性方面至关重要，尤其是在数据包含异常值时。

1.  **中位数绝对偏差 (MAD)：** MAD 是一个稳健的单变量样本变异性的度量。它被计算为数据集中位数与绝对偏差的中位数。这一度量给出了数据分布范围的概念，并且由于它依赖于中位数而不是均值，因此受异常值的影响较小。

```py
 # Generating a dataset with outliers
np.random.seed(0)
data = np.random.normal(0, 1, 100)  # Normal distribution
data = np.append(data, [5, 5, -5, -5])  # Adding outliers

# Calculating the MAD
mad = median_abs_deviation(data)

# Plotting the data and MAD
plt.figure(figsize=(10, 6))
plt.hist(data, bins=30, color='skyblue', alpha=0.7, label='Data Distribution')
plt.axvline(np.median(data), color='green', linestyle='-', linewidth=2, label='Median')
plt.axvline(np.median(data) + mad, color='red', linestyle='--', linewidth=2, label='MAD')
plt.axvline(np.median(data) - mad, color='red', linestyle='--', linewidth=2)
plt.title("Median Absolute Deviation (MAD)")
plt.xlabel("Value")
plt.ylabel("Frequency")
plt.legend()
plt.show()
```

![作者图片](img/0a02d2c0c4169544039971f1398f9d55.png)

作者图片

在这里，中位数由实线标记，MAD 由中位数两侧的虚线表示，指示数据围绕中位数的分布范围。

1.  **四分位数范围 (IQR)：** IQR 衡量数据集中第一四分位数（25 百分位数）和第三四分位数（75 百分位数）之间的范围，本质上覆盖了数据点的中间 50%。由于它不受极端值或异常值的影响，IQR 是一个稳健的分散度度量。

```py
# Calculating the IQR
q1, q3 = np.percentile(data, [25, 75])
iqr = q3 - q1

# Plotting the data and IQR
plt.figure(figsize=(10, 6))
plt.hist(data, bins=30, color='skyblue', alpha=0.7, label='Data Distribution')
plt.axvline(q1, color='blue', linestyle='--', linewidth=2, label='Q1')
plt.axvline(q3, color='red', linestyle='--', linewidth=2, label='Q3')
plt.title("Interquartile Range (IQR)")
plt.xlabel("Value")
plt.ylabel("Frequency")
plt.legend()
plt.show()
```

![作者图片](img/c1f819b6e0679d4c1fb99fbc6a83459d.png)

作者图片

在这个直方图中，第一四分位数（Q1）和第三四分位数（Q3）由虚线标记。这些线之间的区域代表 IQR，覆盖了数据的中心 50%，突出了受异常值影响较小的分布范围。

总结来说，MAD 和 IQR 都提供了在存在异常值的情况下对数据变异性的弹性估计，使它们成为稳健统计分析不可或缺的工具。

## 选择正确工具的挑战和考虑因素

![由 Barn Images 在 Unsplash 上的照片](img/0cb3ced026eebe4bdf1ceb52c1fbe5ad.png)

由 [Barn Images](https://unsplash.com/@barnimages?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供的照片

虽然稳健统计提供了强大的解决方案，但它们并不适用于所有场景。数据分布的性质和具体的研究目标需要定制化的方法。以下是一个简明的指南，以帮助您进行这一选择过程。

### 中位数

使用时机：

+   适用于偏斜分布或数据包含异常值的情况。

+   在有序数据或当测量中心位置比平均值更重要时很有用。

极限：

+   不利用所有数据点，这可能导致信息丢失，尤其是在无异常值的对称分布中。

+   对于需要均值值的进一步统计分析（如计算方差）来说，不太有用。

### 截尾均值

何时使用：

+   适用于存在异常值的数据，但在此情况下，均值仍比中位数更受青睐，以保留更多数据集的信息。

+   在几乎对称的分布且有极端异常值时有效。

极限：

+   截尾百分比的选取可能是主观的，并显著影响结果。

+   如果截尾百分比选择不当，仍可能受异常值的影响。

### Winsorized Mean

何时使用：

+   适用于存在异常值的分布，尤其是当数据点不应丢弃但需要控制极端值时。

+   当样本量小且保留每个数据点很重要时很有用。

极限：

+   与截尾均值类似，Winsorization 的极限选择可以是任意的，并会影响结果。

+   如果 Winsorization 百分比过高，可能会引入偏差，尤其是在偏斜分布中。

### 一般建议

+   对称分布且无异常值：通常均值和标准差就足够了。

+   偏斜分布或存在异常值：中位数、截尾均值或 Winsorized 均值更可靠。中位数非常稳健，但对数据的小变化不太敏感，使其适合高度偏斜的分布。截尾和 Winsorized 均值提供了一个折衷方案，减少了异常值的影响，同时比中位数保留了更多数据信息。

+   探索性数据分析：从中位数和 M 范数开始可以提供一个快速、对异常值有抵抗力的数据概览。如果数据看起来主要是对称且无异常值，则可以使用均值和标准差进行更详细的分析。

+   最终分析：考虑分布和异常值的存在。在许多情况下，结合多种指标可以提供最全面的理解，例如报告均值和中位数，或在使用传统指标进行比较的同时使用稳健估计量。

总结：选择指标应基于数据的特征和分析的具体目标。通常，探索多个指标以全面了解数据的中心趋势和离散程度是有益的。

## 前瞻性：稳健的相关性、回归和高级稳健方法。

本介绍为数据科学中的稳健统计实践奠定了基础。在下一教程中，我们将探讨分析变量之间关系的方法，即使在存在异常值的情况下。那里见！
