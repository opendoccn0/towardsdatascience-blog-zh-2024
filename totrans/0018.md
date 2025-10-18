# 4 个函数，了解您是否计划从 Pandas 切换到 Polars

> 原文：[`towardsdatascience.com/4-functions-to-know-if-you-are-planning-to-switch-from-pandas-to-polars-094a04bb4ec8`](https://towardsdatascience.com/4-functions-to-know-if-you-are-planning-to-switch-from-pandas-to-polars-094a04bb4ec8)

![由 Unsplash 上的 israel palacio 拍摄的图片](img/e8e13e9debe9e1323f74b4070e2eb843.png)

由 [israel palacio](https://unsplash.com/@othentikisra?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/two-square-blue-led-lights-ImcUkZ72oUs?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 上拍摄的照片

当数据量较大时，Pandas 有时可能难以处理。与大型数据集相关联的两个主要问题是 Pandas 进行内存分析并创建中间副本。

另一方面，Pandas 的用户友好 API 和丰富的灵活函数选择使其成为最受欢迎的数据分析和操作库之一。

当数据量变得太大，Pandas 难以轻松处理时，Polars 是 Pandas 的绝佳替代品。Polars 的语法介于 Pandas 和 PySpark 之间。

在本文中，我们将介绍使用 Pandas 和 Polars 进行数据清理、处理和分析的四个必知函数。

* * *

## 数据

首先，我们当然需要数据来学习这些函数的工作方式。我准备了样本数据，您可以在我的 [datasets](https://github.com/SonerYldrm/datasets/tree/main) 仓库中下载。本文中我们将使用的数据集名为 "data_polars_practicing.csv"。

让我们先从将数据集读入 DataFrame 开始，这是 Polars 和 Pandas 库中的二维数据结构。

```py
import polars as pl

df_pl = pl.read_csv("data_polars_practicing.csv")

df_pl.head()
```

![(作者提供的图片)](img/4fcc420ede4522a8dbd44c4a50001984.png)

(作者提供的图片)

```py
import pandas as pd

df_pd = pd.read_csv("data_polars_practicing.csv")

df_pd.head()
```

![(作者提供的图片)](img/91ebb27dacb20cebb5cac2cc06f6d10a.png)

(作者提供的图片)

如上代码片段所示，head 方法在 Polars 和 Pandas 中都显示了 DataFrame 的前五行。一个重要区别是 Polars 显示了列的数据类型，而 Pandas 则没有。我们也可以使用 dtypes 方法来查看列的数据类型。

我们现在有一个名为 df_pl 的 Polars DataFrame 和一个名为 df_pd 的 Pandas DataFrame。

* * *

### 1\. 过滤

我们将要介绍的第一个 Polars 函数是 filter。正如其名称所暗示的，它可以用于过滤 DataFrame 的行。

两个库在我们可以用于过滤的条件方面都非常灵活。让我们来看一些例子。

```py
# Polars

# sales quantity is more than 0
df_pl.filter(pl.col("sales_qty") > 0)

# store code is B1
df_pl.filter(pl.col("store_code") == "B1")

# sales quantity is more than 0 and store code is A2
df_pl.filter((pl.col("store_code") == "A2") &amp; (pl.col("sales_qty") > 0))

# product code is one of the following: 89909, 89912, 89915, 89918
df_pl.filter(pl.col("product_code").is_in([89909, 89912, 89915, 89918]))
```

使用 col 方法选择应用条件的列。

让我们看看这些操作是如何用 Pandas 实现的。

```py
# Pandas

# sales quantity is more than 0
df_pd[df_pd["sales_qty"] > 0]

# store code is B1
df_pd[df_pd["store_code"] == "B1"]

# sales quantity is more than 0 and store code is A2
df_pd[(df_pd["store_code"] == "A2") &amp; (df_pd["sales_qty"] > 0)]

# product code is one of the following: 89909, 89912, 89915, 89918
df_pd[df_pd["product_code"].isin([89909, 89912, 89915, 89918])]
```

操作相当相似，除了少数几个小的语法差异。

* * *

### 2\. with_columns

with_columns 函数在 Polars DataFrames 中创建一个新列。新列可以来自其他列，例如从日期值中提取年份。我们可以进行包括多列在内的算术运算，或者简单地创建一个具有常数值的列。

这里需要注意的是，with_columns 函数也可以用于更改列的数据类型。

以下代码片段展示了如何执行所有这些操作。

```py
# Polars

# change the data type of sales date from string to date
df_pl = df_pl.with_columns(pl.col("sales_date").str.to_date())

# create year column by extracting year from date column
df_pl = df_pl.with_columns(pl.col("sales_date").dt.year().alias("year"))

# create price column by dividing sales revenue by sales quantity
df_pl = df_pl.with_columns((pl.col("sales_rev") / pl.col("sales_qty")).alias("price"))

# create a column with a constant value
df_pl = df_pl.with_columns(pl.lit(0).alias("dummy_column"))
```

别名方法用于为新列命名。例如，最后一个操作创建了一个名为 "dummy_column" 的列，其中所有行的值都是 0。

让我们看看我们如何使用 Pandas 来执行相同的操作。

```py
# Pandas

# change the data type of sales date from string to date
df_pd = df_pd.astype({"sales_date": "datetime64[ns]"})

# create year column by extracting year from date column
df_pd.loc[:, "year"] = df_pd.loc[:, "sales_date"].dt.year

# create price column by dividing sales revenue by sales quantity
df_pd.loc[:, "price"] = df_pd.loc[:, "sales_rev"] / df_pd.loc[:, "sales_rev"]

# create a column with a constant value
df_pd.loc[:, "dummy_column"] = 0
```

* * *

### 3. 分组

group_by 函数根据给定列或列中的不同值对行进行分组。然后，我们可以在每个组上计算多个不同的聚合，例如平均值、最大值、最小值、总和等。

以下代码片段展示了在我们 DataFrame 上执行的一些不同的分组和聚合操作。

```py
# Polars

# calculate total and average sales for each store
df_pl.group_by(["store_code"]).agg(
    pl.sum("sales_qty").alias("total_sales"),
    pl.mean("sales_qty").alias("avg_sales")
)

# calculate total and average sales for each store-year pair
df_pl.group_by(["store_code", "year"]).agg(
    pl.sum("sales_qty").alias("total_sales"),
    pl.mean("sales_qty").alias("avg_sales")
)

# create product lifetime and unique day count for each product
df_pl.group_by(["product_code"]).agg(
    [
        pl.n_unique("sales_date").alias("unique_day_count"),
        ((pl.max("sales_date") - pl.min("sales_date")).dt.total_days() + 1).alias("lifetime")
    ]
)
```

在第三个操作中，我们通过按产品对行进行分组，并找到每个组（即产品）的最小和最大日期之间的差异来计算产品寿命。

这些操作的 Pandas 等价操作如下：

```py
# Pandas

# calculate total and average sales for each store
df_pd.groupby(["store_code"], as_index=False).agg(
    total_sales = ("sales_qty", "sum"),
    avg_sales = ("sales_qty", "mean")
)

# calculate total and average sales for each store-year pair
df_pd.groupby(["store_code","year"], as_index=False).agg(
    total_sales = ("sales_qty", "sum"),
    avg_sales = ("sales_qty", "mean")
)

# create product lifetime and unique day count for each product
df_pd.groupby(["product_code"], as_index=False).agg(
    unique_day_count = ("sales_date", "nunique"),
    lifetime = ("sales_date", lambda x: (x.max() - x.min()).days + 1)
)
```

在 Pandas 中，如果我们使用的是内置函数，我们可以将聚合函数名称作为字符串传递。或者，我们可以使用 lambda 函数编写自定义聚合（例如计算产品寿命）。

* * *

### 4. 当

我们可以使用 when 函数和 with_columns 函数来创建条件列。它的工作方式如以下插图所示。如果条件满足，则该列取相应的值。我们可以通过链式 when-then 对提供多个条件。最后，otherwise 部分是为不符合任何给定条件的剩余行准备的。

![when-then-otherwise (图片由作者提供)](img/4a9fe9dd27a239aabd13f6fb83739b02.png)

when-then-otherwise (图片由作者提供)

让我们通过几个示例来看看这些在代码中是如何工作的。

```py
# Polars

# create has_value column that takes the value 1 if 
# sales quantity is higher than 0 and the value 0 otherwise
df_pl = df_pl.with_columns(
    pl.when(pl.col("sales_qty") > 0).then(1).otherwise(0).alias("has_sales")
)

# create sales_group column that takes the 
# value low if sales quantity is less than 5
# value medium if sales quantity is between 5 and 20
# value high otherwise (i.e. sales is more than 20)
df_pl = df_pl.with_columns(
    pl.when(pl.col("sales_qty") < 5).then(pl.lit("low")).
    when((pl.col("sales_qty") >= 5) &amp; (pl.col("sales_qty") < 20)).then(pl.lit("medium")).
    otherwise(pl.lit("high")).alias("sales_group")
)
```

让我们看看我们如何使用 Pandas 来执行这些操作。我们将使用来自 NumPy 库的两个函数，即 where 和 select 函数。

```py
# Pandas
import numpy as np

# create has_value column that takes the value 1 if 
# sales quantity is higher than 0 and the value 0 otherwise
df_pd.loc[:, "has_sale"] = np.where(df_pd["sales_qty"] > 0, 1, 0)

# create sales_group column that takes the 
# value low if sales quantity is less than 5
# value medium if sales quantity is between 5 and 20
# value high otherwise (i.e. sales is more than 20)
conditions = [
    df_pd["sales_qty"] < 5,
    (df_pd["sales_qty"] >= 5) &amp; (df_pd["sales_qty"] < 20)
]

values = ["low", "medium"]

df_pd.loc[:, "sales_group"] = np.select(conditions, values, default="high")
```

where 函数接受一个条件，并允许为符合和不符条件的行分配不同的值。

选择函数接受多个条件和它们对应的值。然后，它根据这些条件分配相应的值。这与 Polars 中的 when-then 结构非常相似。对于不符合任何给定条件的行，我们可以使用默认参数（类似于 Polars 中的 otherwise）。

* * *

### 最后的话

我认为 Polars 库是 Pandas 和 Spark 之间的一个中间步骤。它与 Pandas 难以处理的数据集配合得相当好。我还没有用 Polars 测试过非常大的数据集（即数十亿行），但我不认为它可以替代 Spark。话虽如此，Polars 的语法非常直观。它与 Pandas 和 PySpark SQL 语法相似。我认为这也表明 Polars 是从 Pandas 到 PySpark 的一个过渡步骤（我的主观看法）。

感谢您的阅读。如果您有任何反馈，请告诉我。
