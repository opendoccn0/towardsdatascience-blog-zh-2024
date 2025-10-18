# 使用 100 万行数据统计验证 Pandas 和 Polars 的比较

> 原文：[`towardsdatascience.com/statistically-confirm-your-benchmark-case-study-comparing-pandas-and-polars-with-1-million-rows-0ea04d7b61f2`](https://towardsdatascience.com/statistically-confirm-your-benchmark-case-study-comparing-pandas-and-polars-with-1-million-rows-0ea04d7b61f2)

### 使用 Python 比较基准分数的独立样本 t 检验和 Welch t 检验

![由 Google Gemini 生成的图片](img/da09b7d393aa0dad362c632c8835ed76.png)

由[Google Gemini](https://gemini.google.com/app)生成的图片

基准测试是我最喜欢的互联网内容之一。不仅可以看到令人兴奋的结果，而且还能帮助我在不浪费时间和金钱的情况下进行比较。例如，比较 GPU 的文章和视频可以指导我购买下一台笔记本电脑。在编码中，基准测试帮助我看到哪些方法运行得更快。

然而，对于你在互联网上看到的一切都要小心，因为你可以得到相当不同的结果。为什么？

我并不是说发布的分数不是真实的。这些测试必须在标准且可信的过程中进行。顺便说一句，问题不在于在其他设备上执行相同的测试；即使具有相同的规格，结果也可能不同。基准测试可能因各种因素而有所不同([ref1](https://www.quora.com/Why-does-the-same-processor-never-hit-the-same-score-in-benchmark-tests), [ref2](https://www.quora.com/Why-do-some-PCs-with-the-same-specs-perform-worse-than-others-in-benchmarks))。

![文章中的一个例子，比较 Pandas 和 Polars 库的执行时间 – 作者提供的图片。](img/fbb2653e7c608adba91cddac8e7c7a60.png)

文章中的一个例子，比较 Pandas 和 Polars 库的执行时间 – 作者提供的图片。

对于一些硬件和软件测试，如果资源有限，实验可能很难进行。顺便说一句，对于编码，在自己的设备上进行实验可能更容易。如果你可以进行测试，一个简单的解决方案是应用标准统计方法来确认分数。

本文将逐步指导你如何使用独立样本 t 检验、Welch t 检验和 Python 比较基准。主要目的是解释这些统计检验是如何工作的。代码和方法也可以应用于其他场景的测试。

让我们开始吧…

* * *

## **独立样本 t 检验和 Welch t 检验公式**

首先，我们将查看独立样本 t 检验和 Welch t 检验的公式。

### **独立样本 t 检验**

![作者提供的图片](img/da794ae3b58d6adcdef742333998bbd9.png)

作者提供的图片

其中

![作者提供的图片](img/870dff6ffde526946fdb5f7e31eb594f.png)

作者提供的图片

独立样本 t 检验公式中的变量可以解释如下：

+   **t** = 学生 t 检验和 Welch t 检验，用于检验两组之间差异是否具有统计学意义的统计检验

+   **x̄₁, x̄₂** = 第一组和第二组的平均值

+   **d₀** = 总体均值差

+   **sₚ** = 合并标准差

+   **s₁, s₂** = 第一组和第二组的标准差

+   **n₁, n₂** = 第一组和第二组的大小

简而言之，独立样本 t 检验是一种用于比较两个无关组平均值的统计方法。因此，它可以用来检查两个基准组之间的差异是否具有统计学意义。

顺便说一下，独立样本 t 检验要求两个无关组的数据具有相等的[方差](https://en.wikipedia.org/wiki/Variance)。如果我们必须处理不等方差的情况，可以使用 Welch 的 t 检验代替。

### **Welch 的 t 检验**

![作者提供的图片](img/2f1839d48f9001bb064e2f0b47a9a62e.png)

作者提供的图片

从公式中，我们可以注意到，独立样本 t 检验使用的是合并方差（**sₚ²**），而 Welch 的 t 检验使用的是每个样本组的方差（**s₁²**和**s₂²**）。这使得前者适用于比较具有相等方差的两个数据组的平均值，而后者适用于比较具有不等方差的两个数据组的平均值。

另一个不同点是[自由度](https://en.wikipedia.org/wiki/Degrees_of_freedom)。虽然独立样本 t 检验的自由度公式是**（n₁ + n₂）- 2**，Welch 的 t 检验则使用 Welch-Satterthwaite 方程（[Welch–Satterthwaite 方程](https://en.wikipedia.org/wiki/Welch%E2%80%93Satterthwaite_equation#:~:text=In%20statistics%20and%20uncertainty%20analysis,corresponding%20to%20the%20pooled%20variance)）来确定自由度。

独立样本 t 检验和 Welch 的 t 检验都有类似的零假设，即两个数据组的总体均值的不同值等于**d₀**。如果**d₀**等于 0，则零假设是两个数据组的均值相同。

* * *

## **假设**

在统计分析中，输入数据必须假设某些特征。主要目的是减少过程中的不可接受错误。对于独立样本 t 检验和 Welch 的 t 检验，在进行测试之前，我们应该完成四个假设：

+   **1. 观察值的独立性：**每个数据点应只属于一个组。

+   **2. 无异常值：**与其他数据点显著不同的数据点。

+   **3. 正态性：**每个数据组应具有近似正态的分布。

+   **4. 方差的齐性：**数据组之间的方差应该是相等的。如前所述，如果不满足这个假设，可以使用 Welch 的 t 检验代替。

* * *

## 案例研究：使用一百万行数据集的 Pandas VS Polars

为了说明如何应用统计测试，我想出了一个实际测试的想法。这篇文章将比较 Pandas 和 Polars 库哪个库工作得更快。将要测试的函数包括编写和读取 CSV 文件以及排序 DataFrame。

为了使测试看起来更有趣，使用的数据集是一个随机生成的 1 百万行数据集。所有这些都是在我的笔记本电脑上完成的，该笔记本电脑配备 Intel Core i5–1035G1，24 GB RAM 和 500GB SSD。

首先，我们将使用 Pandas 和 Polars 库创建一个 DataFrame。之后，将多次使用一系列类似的功能，包括编写和读取 CSV 文件以及排序 DataFrame。在每次迭代中，将测量并收集执行时间。

然后，将检查获得的时间数据是否满足四个假设。最后，如果数据满足所有要求，将使用独立样本 t 检验和 Welch 的 t 检验来测试平均时间差异。

### 导入库

除了 Pandas 和 Polars 库之外，我们还将导入其他有助于统计测试的有用库：

+   [Matplotlib](https://matplotlib.org/) 和 [Seaborn](https://seaborn.pydata.org/) 用于展示数据可视化

+   [Time](https://docs.python.org/3/library/time.html) 和 [Tqdm](https://tqdm.github.io/) 用于提取执行时间

+   [SciPy](https://scipy.org/) 和 [Statsmodels](https://www.statsmodels.org/stable/index.html) 用于统计计算

```py
import numpy as np
import pandas as pd
import polars as pl
import time
import matplotlib.pyplot as plt
import seaborn as sns

from tqdm import tqdm
from scipy import stats
from statsmodels.stats.weightstats import ttest_ind

%matplotlib inline
```

### 获取数据

我们将使用 [numpy.random.uniform](https://numpy.org/doc/stable/reference/random/generated/numpy.random.uniform.html) 随机生成 1 百万 x 3 的数组数据。

```py
x = np.random.uniform(low=0.01, high=100, size=(1000000,3))
x
```

![](img/14ce7c9f2837ec3c5243a06dafe7c0e9.png)

从数组中创建两个 DataFrame，一个是 Pandas DataFrame，另一个是 Polars DataFrame。

```py
###Pandas DataFrame
df_pd = pd.DataFrame(x)
df_pd.head()
```

![](img/b66b26eeaa638e27b78ea0ae1a9a9b7e.png)

```py
###Polars DataFarme
df_pl = pl.DataFrame(x)
df_pl.head()
```

![](img/caa3ed6731b41c9178e41c72d133c56b.png)

既然我们已经得到了 DataFrame，让我们继续收集每个库函数的执行时间。总共有三个我们将要使用的函数：

+   编写 CSV 文件

+   读取 CSV 文件

+   排序 DataFrame

### 编写 CSV 文件

第一个函数是使用 Pandas.to_csv 和 Polars.write_csv 编写 CSV 文件。为了有足够的数据点进行统计测试，下面的代码展示了我们将如何迭代编写函数 50 次。如果你遵循这个教程，请注意，每次迭代都会在你的电脑上写入新的文件。

在运行代码时，已过的时间被记录到两个列表中，一个用于保存 Pandas 库的结果，另一个用于 Polars 库。然后，这两个列表被重新计算以提取每次迭代的执行时间。
