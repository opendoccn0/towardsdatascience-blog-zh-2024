# 皮尔逊与斯皮尔曼相关系数：寻找变量之间的和谐

> 原文：[`towardsdatascience.com/pearson-vs-spearman-correlation-find-harmony-between-the-variables-08e201ca9f7f`](https://towardsdatascience.com/pearson-vs-spearman-correlation-find-harmony-between-the-variables-08e201ca9f7f)

考虑一个**交响乐团**在演出前调整乐器的情况。每位音乐家调整自己的音符以与其他人和谐，确保**无缝的音乐体验**。在**数据科学**中，数据集中的变量可以比作**乐团的乐手**：理解它们之间的和谐或不和谐是至关重要的。

![图片来源：pixabay.com.](img/726143edaaceff493bfa6e3c11fd373f.png)

[图片来源：pixabay.com.](https://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient)

**相关性**是一种统计度量，就像乐团的指挥一样，引导我们对数据中**复杂关系**的理解。在这里，我们将关注两种类型的相关性：**[皮尔逊](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient)**和**[斯皮尔曼](https://en.wikipedia.org/wiki/Spearman%27s_rank_correlation_coefficient)**。

如果我们的数据是一篇作品，皮尔逊和斯皮尔曼就是我们的**乐团指挥**：他们有着独特的解读交响乐的方式，每个人都有独特的优势和细微之处。理解这两种不同的方法将使你能够**提取见解**并**理解变量之间的联系**。

## 皮尔逊相关系数

**皮尔逊相关系数**，表示为*r*，量化了两个**连续变量**之间**线性关系**的强度和方向。它是通过将两个变量的协方差除以它们标准差乘积来计算的。

![皮尔逊系数公式](img/ce94b8691471b8ec124a3e93c912bed5.png)

皮尔逊系数公式

在这里，*X*和*Y*是两个不同的变量，而*Xi*和*Yi*代表各自的数据点。*X*和*Y*的均值分别用*bar{X}*和*bar{Y}*表示。

*r*的解释依赖于其值，**范围从-1 到 1**。-1 的值表示完美的负相关，表明一个变量增加时，另一个变量线性减少[2]。相反，1 的值表示完美的正相关，说明两个变量都线性增加。0 的值表示没有线性相关性。

皮尔逊相关系数特别擅长捕捉变量之间的线性关系。它对线性模式的敏感性使其在调查受一致线性趋势支配的关系时成为一个强大的工具。此外，系数的标准化性质使得在不同数据集之间进行比较变得容易。

然而，需要注意的是，皮尔逊容易受到[异常值](https://towardsdatascience.com/outlier-detection-with-scikit-learn-and-matplotlib-a-practical-guide-382d1411b8ec)的影响。如果一个数据集包含极端值，它们可能会影响计算，导致不准确的解释。

技术概念可以通过实际例子更好地理解。让我们用**Python**来展示皮尔逊相关系数的计算及其可视化。假设我们有两个列表，分别代表学习时间（*X*）和相应的考试成绩（*Y*）。

```py
import numpy as np
from scipy.stats import pearsonr
import matplotlib.pyplot as plt
import seaborn as sns

# Generating data points
np.random.seed(42)  # For reproducibility
hours_studied = np.random.randint(8, 25, size=50)
exam_scores = 60 + 2 * hours_studied + np.random.normal(0, 5, size=50)

# Calculate Pearson correlation coefficient
pearson_corr, _ = pearsonr(hours_studied, exam_scores)

# Calculate Pearson correlation line coefficients
m, b = np.polyfit(hours_studied, exam_scores, 1)  # Fit a linear regression line

# Scatter plot
fig, ax = plt.subplots()
ax.scatter(hours_studied, exam_scores, color=sns.color_palette("hls",24)[14], alpha=.9, label='Data points')
plt.plot(hours_studied, m * np.array(hours_studied) + b, color='red', alpha=.6, label='Pearson Correlation Line')
plt.title("Hours Studied vs. Exam Scores")
plt.xlabel("Hours Studied")
plt.ylabel("Exam Scores")
plt.legend(loc='lower right')
ax.spines['top'].set_visible(False)
ax.spines['bottom'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.spines['left'].set_visible(False)
ax.xaxis.set_ticks_position('none') 
ax.yaxis.set_ticks_position('none')
```

![图片由作者提供](img/6b372633ec82484689e6eb13ebde48ef.png)

图片由作者提供。

![图片由作者提供](img/0a7eaa8cb6cbd891e41266692cdd3924.png)

当面对曲线模式时，皮尔逊相关系数的有效性**减弱**。这种局限性源于皮尔逊对线性的固有假设，使其不适合捕捉非线性关系的细微差别。

![图片由作者提供](img/9aabe977adc24f95e56c63e93a3960ae.png)

图片由作者提供。

考虑一个场景，其中两个变量之间的关系遵循二次曲线。由于无法捕捉非线性关系，皮尔逊相关系数可能会错误地暗示存在弱或不存在的关系。

```py
# Generating quadratic data
np.random.seed(42)
X = np.linspace(-10, 10, 100)
Y = X**2 + np.random.normal(0, 10, size=len(X))

# Calculate Pearson correlation coefficient
pearson_corr, _ = pearsonr(X, Y)

m, b = np.polyfit(X, Y, 1)  # Fit a linear regression line

# Scatter plot
fig, ax = plt.subplots()
ax.scatter(X, Y, color=sns.color_palette("hls",24)[14], alpha=.9, label='Data points')
plt.plot(X, m * X + b, color='red', alpha=.6, label='Pearson Correlation Line')
plt.title("X vs. Y (Quadratic Relationship)")
plt.xlabel("X")
plt.ylabel("Y")
plt.legend(loc='upper center')
ax.spines['top'].set_visible(False)
ax.spines['bottom'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.spines['left'].set_visible(False)
ax.xaxis.set_ticks_position('none') 
ax.yaxis.set_ticks_position('none') 
```

![图片由作者提供](img/97990614ea8a973e35b7ef2f65723b32.png)![图片由作者提供](img/3cf6940b0df626ed95686922c6d15d60.png)

图片由作者提供。

## 斯皮尔曼相关系数

**斯皮尔曼相关系数**解决了皮尔逊在应用于**非线性关系**或包含**异常值**的数据集时的局限性[3]。斯皮尔曼的秩相关系数(*ρ*)，表示为*rho*，在变量的排名值上操作，使其对极端值不太敏感，非常适合捕捉单调关系。

![斯皮尔曼系数公式](img/4425b03bcdf791bbe836c6f58a747351.png)

斯皮尔曼系数公式

在上述公式中，_d*i*表示对应变量对的排名之差，而*n*是数据点的数量。

与皮尔逊类似，斯皮尔曼系数**介于-1 到 1 之间**。-1 的值表示完美的负单调相关，意味着当一个变量增加时，另一个变量会持续减少。1 的值表示完美的正单调相关，说明两个变量都会持续增加。0 的值表示没有单调相关。

与皮尔逊不同，斯皮尔曼**不假设线性**，在异常值的情况下具有鲁棒性。它关注数据的序数性质，当变量之间的关系更多地关于顺序而不是具体值时，它是一个有价值的工具。

![图片由作者提供](img/86b413d5535a347cc8eec7325baef170.png)

图片由作者提供。

考虑以下使用 Python 的实际应用，其中我们有两个变量“A”和“B”，它们之间存在非线性关系：

```py
import numpy as np
from scipy.stats import spearmanr
from scipy.stats import pearsonr
import matplotlib.pyplot as plt

# Generating non-linear data
np.random.seed(42)
A = np.linspace(-10, 10, 100)
B = A**5 + np.random.normal(0, 4000, size=len(A))

# Calculate Spearman correlation coefficient
spearman_corr, _ = spearmanr(A, B)
# Calculate Pearson correlation coefficient
pearson_corr, _ = pearsonr(A, B)
m, b = np.polyfit(A, B, 1)  # Fit a linear regression line

# Scatter plot
fig, ax = plt.subplots()
ax.scatter(A, B, color=sns.color_palette("hls",24)[14], alpha=.9, label='Data points')
plt.plot(X, m * X + b, color='red', alpha=.6, label='Pearson Correlation Line')
plt.title("A vs. B (Non-linear Relationship)")
plt.xlabel("A")
plt.ylabel("B")
ax.spines['top'].set_visible(False)
ax.spines['bottom'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.spines['left'].set_visible(False)
ax.xaxis.set_ticks_position('none') 
ax.yaxis.set_ticks_position('none')

plt.legend()
```

![图片由作者提供](img/be5bc63e4b6b45f842aaf86657a2a6ed.png)

作者图片。

在这个例子中，散点图展示了变量“A”和“B”之间的非线性关系。斯皮尔曼相关系数，因为它不假设线性关系，将更适合捕捉和量化这种非线性关联。你可以看到，代表皮尔逊相关线的红色线没有捕捉到变量关系的本质。

我们可以通过比较这两个系数来量化这个度量：

![作者图片](img/9ab0af2dfedbe30f00b3f606795a892b.png)

斯皮尔曼系数合理地更高，因为它更适合这种关系类型。

## 结论：皮尔逊与斯皮尔曼

在总结这个入门指南时，让我们指出这两种措施的**优缺点**。

![作者图片](img/b7ff0912fbd4943416d6c9c04e49df7b.png)

作者图片。

皮尔逊相关系数确实对**线性关系**是**有效的**，并且可以提供一个**标准化的度量**，便于在不同数据集之间进行比较。

另一方面，皮尔逊系数对**异常值**非常**敏感**。此外，假设线性关系可能在**非线性场景**中**误导**。

大多数皮尔逊系数的缺点都由斯皮尔曼相关系数解决：它在存在**异常值**的情况下是**稳健的**，并且由于它依赖于**数据点的排名**，它适用于**非线性关系**。

然而，重要的是要记住，斯皮尔曼系数也有一些关键问题。在我看来，最相关的是它在大型数据集上的**效率较低**，以及在排名相同的情况下可能**损失信息**。

为了使这个指南**简洁且实用**，我的建议是在正态分布的数据且没有异常值的情况下选择**皮尔逊**。当面对非线性关系、有序数据或包含异常值的数据集时，选择**斯皮尔曼**，因为它擅长捕捉单调关联。

记住，这个选择很大程度上依赖于数据的特征。同时也要记住，虽然这个介绍触及了最重要的方面，但仅仅触及了统计方法的表面。为了进一步学习，以下是一些有趣的**资源集**！

## 参考文献

文中参考文献：

[1] [Laerd 统计学 – 皮尔逊积矩相关系数](https://statistics.laerd.com/statistical-guides/pearson-correlation-coefficient-statistical-guide.php)

[2] [波士顿大学 – 使用 R 进行相关性和回归](https://sphweb.bumc.bu.edu/otlt/MPH-Modules/BS/R/R5_Correlation-Regression/R5_Correlation-Regression_print.html)

[3] [Analytics Vidhya – 皮尔逊与斯皮尔曼相关系数比较](https://www.analyticsvidhya.com/blog/2021/03/comparison-of-pearson-and-spearman-correlation-coefficients/)

[4] [Jim 统计学 – 斯皮尔曼相关系数解释](https://statisticsbyjim.com/basics/spearmans-correlation/)

其他资料：

+   [统计学习导论](https://www.statlearning.com/) by Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani

+   [统计学](https://www.wiley.com/en-us/Statistics,+11th+Edition-p-9781119254515) by Robert S. Witte and John S. Witte

+   [理解相关性](https://rpsychologist.com/correlation/) by Kristoffer Magnusson

+   [相关性及因果关系的温和导论](https://baselbiometrics.github.io/home/docs/trainings/20210202/1_Moffa.pdf) by David M Diez

+   [使用 IBM SPSS Statistics 发现统计学](https://uk.sagepub.com/en-gb/eur/discovering-statistics-using-ibm-spss-statistics/book257672) by Andy Field

+   [应用多元统计分析](https://www.webpages.uidaho.edu/~stevel/519/Applied%20Multivariate%20Statistical%20Analysis%20by%20Johnson%20and%20Wichern.pdf) by Richard A. Johnson and Dean W. Wichern
