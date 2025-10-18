# Pandas vs. Polars – 是否是时候切换了？

> 原文：[`towardsdatascience.com/pandas-vs-polars-time-to-switch-932d62e7e829`](https://towardsdatascience.com/pandas-vs-polars-time-to-switch-932d62e7e829)

在计算时间按秒计费的世界里，最大限度地减少它是唯一合理的。然后还要更多。

Python 庞大的数据处理生态系统对初学者来说很棒，但随着数据集大小的增长，扩展起来具有挑战性。**并行处理**、**查询优化**和**延迟评估**都是 Pandas 中闻所未闻的概念，但如果你想在大型生产环境中使用 Python，你必须理解这些概念。

进入[Polars](https://pola.rs/)。这是一个从底层考虑性能的 Python 库。Polars 有一个用 Rust 编写的多线程查询引擎，这意味着你应该期待看到数据处理的惊人速度，甚至比 Pandas 快 30-50 倍。[30–50 times faster](https://github.com/pola-rs/tpch)。

今天，你将看到 Polars 在 11 百万行 CSV 文件上的 4 个基准测试中如何与 Pandas 进行比较。

但首先，让我们来看看你为什么甚至应该考虑将 Polars 作为 Pandas 的替代品。

* * *

## Pandas vs. Polars – 为什么你应该考虑 Polars 作为数据专业人士

如果 Python 是你学的第一种编程语言，我猜你第一个数据处理框架是 Pandas。这没什么不好，尤其是在入门级别。

但一旦数据集变得很大，你将遇到性能限制。

最大的问题是 Pandas 的**单线程**特性。数据集每天都在变大，所以只利用一个 CPU 核心听起来并不合理。并行和/或分布式处理是你的朋友。

更糟糕的是，Pandas 要求你**将整个数据帧存储在内存中**，这在最佳情况下效率不高，而在处理大于内存的数据集时则完全不可能。

最后，Pandas 不提供**操作顺序优化**。这意味着数据处理操作将按照你声明的顺序应用，这很少是最优的。你并不总是知道最好的，这没关系。

### Polars 拯救

Polars 是一个基于 Python 和 Rust 的库，用于快速处理大量数据。

它是用 Rust（一种具有 C/C++性能的编程语言）编写的，并提供了 Pandas 无法匹敌的数据处理优势：

+   **并行计算** – 你可以利用机器上所有可用的 CPU 核心。

+   **查询优化** – 通过使用查询规划和延迟评估大大减少内存分配。你将在今天的基准测试中看到后者的实际应用。

+   **文件扫描** – 允许你通过只读取其模式而不是将整个数据集存储在内存中来处理大于内存的数据集。

+   **改进的写时复制** – Polars 使用 Apache Arrow 来提高存储性能。

还有更多更多。

**最好的部分？** 从 Pandas 切换到 Polars 只需要进行最小的代码更改，因为它们的 API 非常相似。

你现在知道 Polars 解决了哪些不足。下一步是看到它的实际应用，让我们直接开始吧。

## 基准测试先决条件 – 如何在 Python 中创建大型数据集

首先，你需要一些数据。以下代码片段创建了一个包含虚构销售额的随机数据帧，跨越 125 年（每小时间隔）和 10 个办公室位置。

这应该给你大约**1100 万行**的数据来操作：

```py
import uuid
import numpy as np
import pandas as pd
import polars as pl
from datetime import datetime

date_ranges = pd.date_range(start=datetime(1900, 1, 1), end=datetime(2025, 12, 31), freq="h")
locations = ["Italy", "France", "Spain", "Portugal", "Greece", "Germany", "Austria", "Norway", "Sweeden", "Poland"]
location_multiplier = [0.7, 1.2, 0.9, 0.5, 0.3, 1.0, 1.4, 1.9, 2.1, 1.4]

data = []

print("Started constructing data...")

for dt in date_ranges:
    for i, loc in enumerate(locations):
        data.append({
            "id": str(uuid.uuid4()),
            "date": dt,
            "location": loc,
            "sales": np.random.randint(low=1, high=50) * location_multiplier[i]
        })

print("Finished constructing data!")
print("Converting to dataframe...")

data = pd.DataFrame(data)

print("Finished converting to dataframe!")
print("Saving to CSV...")

data.to_csv("data.csv", index=False)

print("Saved to CSV!")
print("Done!")
```

如果你想知道，字符串 UUID 列在这里只是为了使数据集更大，读取速度更慢。

让我们打印形状和数据样本，只是为了验证一切看起来都很好：

```py
print(data.shape)
print()
data.sample(10)
```

这些是结果：

![图片](img/1320e892f34fad335fce9e9b36a829aa.png)

看起来不错！你有一个包含 1104 万行，占用大约 800MB 磁盘空间的数据集。不算太多，但应该足以看到 Pandas 和 Polars 之间是否存在显著差异。

如果你想要更多数据，只需调整日期聚合频率。将小时换成分钟将得到超过 6.6 亿行。祝你好运。

## Pandas 与 Polars – 数据处理基准测试

我已经运行了每个基准测试**3 次**，并计算了平均值。所选择的硬件是一台 16GB RAM 和 12 个 CPU 核心的 M2 MacBook Pro。库版本如下：

+   `pandas` – 2.2.1

+   `polars` – 0.20.18

### 基准测试 #1 – 读取 CSV 文件

几乎任何数据管道的第一个任务都是获取数据。当前文件格式是 CSV，Pandas 和 Polars 都提供了一个相同的`read_csv()`函数供您使用。

```py
# PANDAS
df_pd = pd.read_csv("data.csv")

# POLARS
df_pl = pl.read_csv("data.csv")
```

API 可能相同，但背后的实现肯定不同：

![图片](img/f7a16a11519581948d5d60d74722ee8d.png)

Polars 在从磁盘读取 800MB 的 CSV 文件时比 Pandas 快近 10 倍。

### 基准测试 #2 – 读取和预处理 CSV 文件

数据集读取通常紧接着是数据预处理，例如数据类型转换和过滤。这正是我将在这里测试的场景。

目标是再次读取 CSV 文件，将字符串日期列表示转换为实际的日期时间对象，仅保留意大利办公室位置的行，并删除不必要的列。

Pandas 和 Polars 之间的实现一开始看起来很不同，但经验丰富的 Pythonista 应该没有困难在这两者之间导航：

```py
# PANDAS
df_pd_italy = pd.read_csv("data.csv")
df_pd_italy["date"] = pd.to_datetime(df_pd_italy["date"])
df_pd_italy = df_pd_italy[df_pd_italy["location"] == "Italy"]
df_pd_italy = df_pd_italy[["date", "sales"]]

# POLARS
df_pl_italy = (
    pl.read_csv("data.csv")
      .with_columns(pl.col("date").str.to_date("%Y-%m-%d %H:%M:%S"))
      .filter(pl.col("location") == "Italy")
      .select(pl.col(["date", "sales"]))
)
```

Polars 再次更快：

![图片](img/cb08be0e640f56a5e346d71b91d53474.png)

现在快了 5 倍，但仍然很重要。

### 基准测试 #3 – 分组

最常见的数据操作之一是分组。想法是压缩信息并显示不同组之间的汇总统计信息，例如总和和平均值。

下面的代码片段按年份和位置对数据进行分组，然后计算总销售额和平均销售额。结果数据帧按日期升序排序，按总销售额降序排序：

```py
# PANDAS
(df_pd
    .groupby([df_pd["date"].dt.year, df_pd["location"]])
    .agg(
        total_sales=("sales", "sum"),
        avg_sales=("sales", "mean")
    )
    .reset_index()
    .sort_values(by=["date", "total_sales"], ascending=[True, False])
)

# POLARS
(df_pl
    .group_by([pl.col("date").dt.year(), pl.col("location")])
    .agg(
        pl.sum("sales").alias("total_sales"),
        pl.mean("sales").alias("avg_sales")
    )
    .sort(by=["date", "total_sales"], descending=[False, True])     
)
```

Pandas 和 Polars API 之间有细微的差别，主要表现在函数和参数名称上。但事实上，这不应该是一个决定性因素。

让我们看看结果：

![](img/63c683bdf8ce935195aaa48cd56b5b19.png)

Polars 再次更快，但差距并不大。这个分组操作一开始并没有花费太多时间，这就是主要原因。

### 基准 #4 – 完整管道

在单个操作中比较 Pandas 和 Polars 是可以的，但大多数数据专业人士只关心他们的数据管道完成所需的总时间。

这就是 Polars 能够额外加分的部分。它附带了一个名为 *LazyFrames* 的懒加载数据框版本。它们背后的理念是建立一个计算图，并让 Polars 优化执行顺序。

你不需要做任何事情，但请注意你现在使用的是 `scan_csv()` 函数而不是 `read_csv()`。简而言之，这个函数创建了一个引用文件数据的 LazyFrame，而不是从磁盘读取它。一个注意事项是，你必须手动调用 `collect()` 函数，因为在你这样做之前不会发生任何数据处理——因此，它是 *懒加载* 的：

```py
# PANDAS
df_pd = pd.read_csv("data.csv")
df_pd["date"] = pd.to_datetime(df_pd["date"])

df_pd_res = (
    df_pd
        .groupby([df_pd["date"].dt.year, df_pd["location"]])
        .agg(
            total_sales=("sales", "sum"),
            avg_sales=("sales", "mean")
        )
        .reset_index()
        .sort_values(by=["date", "total_sales"], ascending=[True, False])
)

# POLARS
df_pl_res = (
    pl.read_csv("data.csv")
        .with_columns(pl.col("date").str.to_date("%Y-%m-%d %H:%M:%S"))
        .group_by([pl.col("date").dt.year(), pl.col("location")])
        .agg(
            pl.sum("sales").alias("total_sales"),
            pl.mean("sales").alias("avg_sales")
        )
        .sort(by=["date", "total_sales"], descending=[False, True])
)

# POLARS WITH LAZY EVALUATION
df_pl_lazy_query = (
    pl.scan_csv("data.csv")
        .with_columns(pl.col("date").str.to_date("%Y-%m-%d %H:%M:%S"))
        .group_by([pl.col("date").dt.year(), pl.col("location")])
        .agg(
            pl.sum("sales").alias("total_sales"),
            pl.mean("sales").alias("avg_sales")
        )
        .sort(by=["date", "total_sales"], descending=[False, True])
)

df_pl_lazy_res = df_pl_lazy_query.collect()
```

但额外的函数调用是值得的：

![](img/d683957d3e72354207544ca18d8a3a96.png)

与 Pandas 相比，Polars 在整个管道中快了近 5 倍。如果你使用它的懒加载 API，这个差距会增加到近 12 倍。

通过最小的代码更改就能获得如此多的性能提升，这令人印象深刻。

* * *

## 总结 Pandas 与 Polars

与 Pandas 相比，使用 Polars 的工作速度非常快。今天展示的每个操作都更快，结果发现，通过从 Pandas 切换到懒加载的 Polars，你可以将整个数据处理管道的速度提高 12 倍。

如果是这样的话，**为什么大多数数据专业人士仍然使用 Pandas**？ 好吧，这归结于熟悉度和更广泛的生态系统。Pandas 可能是大多数人学习的第一款数据处理框架，而且对其有更多的认识。随着时间的推移，改变会变得更加困难。

Pandas 也是小型到中型数据集的一个优秀选择。但当数据量超过内存时，它就远远不够了。Polars 以绝对优势获胜。

*你在你的工作空间中将 Pandas 替换为 Polars 了吗？你遇到了什么挑战？* 请在评论部分分享。

**阅读下一部分：**

> [**如何在 SQL 中使用 OpenAI ChatGPT API…**](https://towardsdatascience.com/how-to-use-openai-chatgpt-api-in-sql-9b60d2526a9e)
