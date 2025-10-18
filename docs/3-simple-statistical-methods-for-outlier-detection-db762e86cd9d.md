# 3 种简单的异常值检测统计方法

> 原文：[`towardsdatascience.com/3-simple-statistical-methods-for-outlier-detection-db762e86cd9d`](https://towardsdatascience.com/3-simple-statistical-methods-for-outlier-detection-db762e86cd9d)

3 种简单的异常值检测统计方法

![异常值。图片由作者提供](img/d08ad06d8be8b7fa653b200ff7500312.png)

异常值。图片由作者提供

如我们所知，数据科学家工作的一大部分是清理和预处理数据。这其中的很大一部分涉及到异常值的检测和移除。大的异常值、尖峰和坏数据可能会真正干扰训练一个准确的机器学习模型，因此正确处理异常值非常重要。

但是数据科学家并不总是使用隔离森林或局部异常因子等机器学习模型来识别异常值。我在我的数据科学职业生涯中学到的一件事是，**如果简单的解决方案有效，就使用那个。**

我想为你提供 3 种简单的统计解决方案来检测异常值，这些方法在大多数情况下都相当有效。我还会向你展示如何在 Python 中实现这些方法。

# **1. Z 分数**

Z 分数，也称为*标准分数*，是更知名的异常值检测方法之一。本质上它代表的是*数据点与均值相差多少个标准差。*

在某个数据集中，给定数据点的 z 分数计算如下：

![Z 分数公式。图片由作者提供](img/4c2ab0a52bc6c49d9a8420ed9d652845.png)

Z 分数公式。图片由作者提供

哪里：

+   Z 是 z 分数值

+   x 是数据点

+   μ是数据集的均值

+   σ是标准差

所以如果你得到一个 z 分数为 4，这意味着该数据点比均值高 4 个标准差。如果你得到一个 z 分数为-4，那么它比均值低 4 个标准差。

在 z 分数的情况下，通常任何高于 3 或低于-3 的值都被认为是异常值。然而，这个阈值是灵活的，可以被程序员调整。

这是一个使用 Python 和**scipy.stats**包计算数据框列中每个值的 z 分数的简单方法：

```py
from scipy import stats

df["z_score"]=stats.zscore(df["column_of_interest"])
```

一旦你有了数据集中每个值的 z 分数，你就可以过滤掉异常值：

```py
df_clean = df[(df["z_score"]<=3) &amp; (df["z_score"]>=-3)]
```

z 分数的一个缺点是，尽管它是一种异常值检测方法，但它对异常值很敏感。所以如果数据集中有非常大的异常值，这可能会扭曲均值（因为均值对异常值很敏感）。如果均值被扭曲，那么它可能无法捕捉到较小的（但仍然相关的）异常值。

## 2. **IQR**

IQR（四分位距）比 z 分数更稳健，因为它使用中位数作为参考点而不是均值。

要计算数据集的 IQR，你首先需要计算数据集的 Q1 和 Q3。为了找到这些值，你需要从小到大对数据集进行排序，然后将排序后的数据集分成两个更小的数据集。找到每个较小数据集的中位数。

Q1 是前半部分的中位数，Q3 是后半部分的中位数。真正的中位数（Q2）是整个数据集的中间值。

![计算 IQR。图片由作者提供](img/35a30850880370bd6425de2d7adeb72f.png)

计算 IQR。图片由作者提供

现在您有了 IQR 值，它将被用作参考点来确定是否有其他点是异常值。**任何低于 Q1 值 1.5 *IQR 或更多，**或**任何高于 Q3 值 1.5* IQR 的点**都被认为是异常值。

在这种情况下，任何 **高于 46.5**（27 + *** *13* 1.5）和 **低于 -5.5**（14 -13 * 1.5**）的值都会被认为是异常值。

下面是如何在 Python 中使用 numpy 的百分位数和 scipy 统计的 IQR 函数来计算它：

```py
from scipy.stats import iqr
import numpy as np

# Get the IQR of the data
iqr_data = iqr(df["column_of_interest"])
# Calculate the reference point for getting out of range values
# (1.5 * IQR)
iqr_lim = 1.5 * iqr_data

# Calculate the upper (Q3 / 75th) and lower quartiles (Q1 / 25th)
q1 = np.percentile(df["column_of_interest"], 25)
q3 = np.percentile(df["column_of_interest"], 75)

# Use quartiles and IQR*1.5 to determine upper and lower limits
upper_limit = q3 + iqr_lim
lower_limit = q1 - iqr_lim

# Filter out outliers - those who are below the lower limit,
# or above the upper limit
df_clean_iqr = df[(df["column_of_interest"]>=lower_limit) 
&amp; (df["column_of_interest"]<=upper_limit)]
```

如您所见，计算数据集的 IQR 需要更多的步骤/代码行数，而且您也不会得到每个数据点的可见“分数”，这个分数会告诉您它是一个多大的异常值。在这里，您实际上只知道某物是否被认为是超出范围的。

然而，由于它使用中位数，而不是均值，因此对数据集中的异常值不太敏感。

## 3. **修改后的 z 分数**

修改后的 z 分数结合了 z 分数和 IQR 的特点，创建了一个更稳健的标准 z 分数版本。它通过提供一个分数来告诉你数据点“偏离”的程度，同时也不像 z 分数那样对异常值敏感。

z 分数和修改后的 z 分数之间的主要区别在于，修改后的 z 分数使用中位数而不是平均值作为参考点。由于标准偏差与平均值直接相关，修改后的 z 分数不测量精确的标准偏差。然而，它通过使用中值绝对偏差（MAD）来尝试近似标准偏差。

![修改后的 z 分数公式。图片由作者提供](img/6ff116b0fb394c2e83c7535d24bac3af.png)

修改后的 z 分数公式。图片由作者提供

这里，

+   0.6745 是一个常数，用于近似标准偏差的中值等效值

+   xi 是您正在查看的数据点

+   x͂ 是数据集的中位数

+   MAD 是数据集的中值绝对偏差

*要计算中值绝对偏差，只需将每个数据点从数据集的中位数中减去。取每个减法操作的绝对值。最后，取所有这些绝对差值的平均值。

通常，**在修改后的 z 分数中，得分大于 3.5 或小于 -3.5 的值被认为是异常值。**

*有关修改后的 z 分数的计算方法和 Python 中的实际示例的更深入信息，请参阅我关于修改后的 z 分数的文章：*

> [**修改后的 z 分数：在 Python 中检测异常值的一种稳健且高效的方法**](https://medium.com/@pelletierhaden/modified-z-score-a-robust-and-efficient-way-to-detect-outliers-in-python-b8b1bdf02593)

下面是如何在 Python 中实现修改后的 z 分数：

```py
# This function takes a value and a dataset and returns
# the modified z score for a single value.
def compute_mod_z_score(value,df):
    # Calculate the MAD of the dataset (column of interest)
    med_abs_dev = (np.abs(df["column_of_interest"] - 
                  df["column_of_interest"].median())).median()
    const = 0.6745
    mod_z = (const * (value - df["column_of_interest"].median()) 
            / med_abs_dev)
    return mod_z

# Apply the above function to the entire column to get a modified
# z score for every data point.
df["mod_zscore"]=df["column_of_interest"].apply(compute_mod_z_score,df=df)
```

修改后的 z 分数的主要缺点是它稍微复杂一些，解释起来也更困难，因为它的知名度较低，并且使用了如 MAD（平均绝对偏差）这样的变量，这些变量也相对不太为人所知。据我所知，没有 Python 库可以计算修改后的 z 分数。

## 结论

正如你所见，每种异常值检测的统计方法都有其优点和缺点。在工作中，我使用过所有这些方法，但针对不同的数据集和用例。我无法强调探索你的数据有多么重要，这样你才知道如何处理你的问题。

例如，如果你的数据集容易产生峰值，修改后的 z 分数或 IQR 可能是最佳选择。如果你在寻找最简单且最容易解释的解决方案，z 分数/标准分数将是你的选择。

总是要确保你运行自己的测试，咨询其他数据科学家，以及任何可能从你的结果中受益的相关利益相关者。

* * *

## 感谢阅读

> [**每当 Haden Pelletier 发布时，都会收到一封电子邮件。**](https://medium.com/@pelletierhaden/subscribe)
