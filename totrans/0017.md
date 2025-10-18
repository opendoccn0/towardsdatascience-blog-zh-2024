# 4 个示例将您的 PySpark 技能提升到下一个层次

> 原文：[`towardsdatascience.com/4-examples-to-take-your-pyspark-skills-to-next-level-2a04cbe6e630`](https://towardsdatascience.com/4-examples-to-take-your-pyspark-skills-to-next-level-2a04cbe6e630)

![由 fabio 在 Unsplash 上的照片](img/ebe8bc49a73e2de0956268be19d5bc4f.png)

由[fabio](https://unsplash.com/@fabioha?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/geometric-shape-digital-wallpaper-oyXis2kALVg?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

PySpark 是 Spark 的 Python API，Spark 是一个用于大规模数据处理的分析引擎。Spark 已经成为数据科学生态系统中占主导地位的工具，尤其是在我们处理像 Pandas 和 SQL 这样的工具难以处理的大型数据集时。

在这篇文章中，我们将学习 PySpark，但与大多数其他教程的视角不同。我们不会介绍常用的 PySpark 函数并解释如何使用它们，而是解决一些具有挑战性的数据清洗和处理任务。这种学习方法不仅帮助我们学习 PySpark 函数，还让我们知道何时使用它们。

在我们开始示例之前，让我告诉你如何获取示例中使用的数据集。这是一个我准备的带有模拟数据的数据集。你可以从我的[datasets](https://github.com/SonerYldrm/datasets/tree/main)存储库中下载——它被称为"sample_sales_pyspark.csv"。

让我们从创建一个 DataFrame 从这个数据集开始。

```py
from pyspark.sql import SparkSession
from pyspark.sql import Window, functions as F

spark = SparkSession.builder.getOrCreate()

data = spark.read.csv("sample_sales_pyspark.csv", header=True)

data.show(5)
# output
+----------+------------+----------+---------+---------+-----+
|store_code|product_code|sales_date|sales_qty|sales_rev|price|
+----------+------------+----------+---------+---------+-----+
|        B1|       89912|2021-05-01|       14|    17654| 1261|
|        B1|       89912|2021-05-02|       19|    24282| 1278|
|        B1|       89912|2021-05-03|       15|    19305| 1287|
|        B1|       89912|2021-05-04|       21|    28287| 1347|
|        B1|       89912|2021-05-05|        4|     5404| 1351|
+----------+------------+----------+---------+---------+-----+
```

* * *

## 示例 1：选择表达式

PySpark 允许通过其`pyspark.sql`模块使用 SQL 代码。对于一些数据预处理任务，如更改列名和数据类型，使用 SQL 代码非常实用且直观。

`selectExpr`函数使得进行这些操作变得非常简单，尤其是如果你有一些 SQL 经验的话。

假设我们只需要这个数据集的一些列。在创建这个子 DataFrame 时，我们还想更改`store_code`、`product_code`和`sales_date`列的名称。`product_code`和`sales_date`列的数据类型是字符串，所以当处理列重命名时，我们也要更改它们。

所有这些操作都可以使用选择表达式如下完成：

```py
sub_df = data.selectExpr("store_code as store_id",
                         "cast(product_code as int) as product_id",
                         "cast(sales_date as date) as date",
                         "cast(sales_qty as int)")

sub_df.dtypes
# output
[('store_id', 'string'),
 ('product_id', 'int'),
 ('date', 'date'),
 ('sales_qty', 'int')]

sub_df.show(5)
# output
+--------+----------+----------+---------+
|store_id|product_id|      date|sales_qty|
+--------+----------+----------+---------+
|      B1|     89912|2021-05-01|       14|
|      B1|     89912|2021-05-02|       19|
|      B1|     89912|2021-05-03|       15|
|      B1|     89912|2021-05-04|       21|
|      B1|     89912|2021-05-05|        4|
+--------+----------+----------+---------+
```

* * *

## 示例 2：移动平均

移动平均是通过创建一个预定义大小的窗口并对其应用平均函数来计算的。下面的插图说明了这个操作是如何进行的。

![3 日移动平均（图片由作者提供）](img/4f8e086b012c0c7fe2416634f3d020a7.png)

3 日移动平均（图片由作者提供）

移动平均在预测分析中非常有用，尤其是在处理时间序列数据时。让我们计算一个 3 天窗口的移动平均。我们将定义一个由`store_id`和`product_id`列划分的窗口，因为不同商店不同产品的销售量是无关的，不应该混合。

```py
# define window
window = (
    Window
    .partitionBy("store_id", "product_id")
    .orderBy("date")
    .rowsBetween(-2, Window.currentRow)
)

# calculate mean over the window
sub_df = (
    sub_df
    .withColumn("moving_avg", F.round(F.mean("sales_qty").over(window), 2))
)
```

要自定义窗口大小，我们使用`rowsBetween`方法。当前行的索引是 0，前一个是-1，依此类推。如果你想了解更多关于它们的信息，我之前写了一篇关于[PySpark 窗口操作](https://towardsdatascience.com/5-examples-to-master-pyspark-window-operations-26583066e227)的详细文章。

让我们看一下 DataFrame 中的移动平均值。

```py
sub_df.show(5)

# output
+--------+----------+----------+---------+----------+
|store_id|product_id|      date|sales_qty|moving_avg|
+--------+----------+----------+---------+----------+
|      A1|     89686|2021-05-06|       12|      12.0|
|      A1|     89686|2021-05-07|       23|      17.5|
|      A1|     89686|2021-05-08|       14|     16.33|
|      A1|     89686|2021-05-09|        8|      15.0|
|      A1|     89686|2021-05-10|        6|      9.33|
+--------+----------+----------+---------+----------+
```

第一个移动平均值与销售数量相同，因为没有其他值需要聚合。第二个移动平均值是前两个销售数量值的平均值，即 12 和 13。我们从第三行开始看到 3 天窗口的实际移动平均值。

* * *

## 示例 3：使用 SQL 的移动平均

就像我们使用 SQL 进行选择、重命名和转换列一样，我们也可以用它来计算移动平均值。这是 Spark 对那些有很好的 SQL 技能但需要适应 Spark 的人来说一个非常方便的功能。

我们只需将想要做的操作写成 SQL 代码，并将其传递给`expr`函数。

```py
# define window
expression = """
mean(sales_qty) over (partition by store_id, product_id order by date 
rows between 2 preceding and current row)
"""

sub_df = (
    sub_df
    .withColumn("moving_avg", F.round(F.expr(expression), 2))
)
```

我们在这里不需要定义窗口对象，因为 SQL 代码中已经处理了。

* * *

## 示例 4：条件移动平均

我们在某些日子有促销活动，这些活动由一个名为`is_promo`的列标记。让我们先创建它。

```py
promo_days = ["2021-05-07", 
              "2021-05-08", 
              "2021-05-09"]

sub_df = (
    sub_df
    .withColumn("is_promo", 
                F.when(F.col("date").isin(promo_days), 1).otherwise(0))
)

sub_df.show(10)
# output
+--------+----------+----------+---------+----------+--------+
|store_id|product_id|      date|sales_qty|moving_avg|is_promo|
+--------+----------+----------+---------+----------+--------+
|      A1|     89686|2021-05-06|       12|      12.0|       0|
|      A1|     89686|2021-05-07|       23|      17.5|       1|
|      A1|     89686|2021-05-08|       14|     16.33|       1|
|      A1|     89686|2021-05-09|        8|      15.0|       1|
|      A1|     89686|2021-05-10|        6|      9.33|       0|
|      A1|     89686|2021-05-11|        4|       6.0|       0|
|      A1|     89686|2021-05-12|       11|       7.0|       0|
|      A1|     89686|2021-05-13|        9|       8.0|       0|
|      A1|     89686|2021-05-14|       19|      13.0|       0|
|      A1|     89686|2021-05-15|        3|     10.33|       0|
+--------+----------+----------+---------+----------+--------+
```

我们使用`when`函数创建条件列。条件在这个函数中指定，以及用于符合条件行的值。`otherwise`函数用于为不符合任何给定条件的行分配值。

现在我们想要计算一个 3 天窗口的移动平均，但排除促销日。如果 3 天窗口范围内的前一天是促销日，它将被跳过，不会包含在移动平均的计算中。当我们做示例时会更清楚。

有不同的方法来做这件事，但我的方法将是先从 DataFrame 中移除促销日，然后计算移动平均。然后，我将新的计算结果与原始 DataFrame 合并。有促销的日期将是空值（即缺失值）。我将使用前一个移动平均值来填充这些空值。

```py
window = (
    Window
    .partitionBy("store_id", "product_id")
    .orderBy("date")
    .rowsBetween(-2, Window.currentRow)
)

# filter out promo days and calculate moving average
nopromo_df = (
    sub_df
    .filter("is_promo == 0")
    .withColumn("moving_avg_nopromo", F.round(F.mean("sales_qty").over(window), 2))
    .select("store_id", "product_id", "date", "moving_avg_nopromo")
)

# join nopromo moving average to the original DataFrame
sub_df = (
    sub_df
    .join(nopromo_df, on=["store_id", "product_id", "date"], how="left")
)

sub_df.filter(F.col("store_id")=="B1").show(10)
# output
+--------+----------+----------+---------+----------+--------+------------------+
|store_id|product_id|      date|sales_qty|moving_avg|is_promo|moving_avg_nopromo|
+--------+----------+----------+---------+----------+--------+------------------+
|      B1|     89912|2021-05-01|       14|      14.0|       0|              14.0|
|      B1|     89912|2021-05-02|       19|      16.5|       0|              16.5|
|      B1|     89912|2021-05-03|       15|      16.0|       0|              16.0|
|      B1|     89912|2021-05-04|       21|     18.33|       0|             18.33|
|      B1|     89912|2021-05-05|        4|     13.33|       0|             13.33|
|      B1|     89912|2021-05-06|        5|      10.0|       0|              10.0|
|      B1|     89912|2021-05-07|       10|      6.33|       1|              NULL|
|      B1|     89912|2021-05-08|       18|      11.0|       1|              NULL|
|      B1|     89912|2021-05-09|        5|      11.0|       1|              NULL|
|      B1|     89912|2021-05-10|        2|      8.33|       0|              3.67|
+--------+----------+----------+---------+----------+--------+------------------+
```

让我们看一下上面的输出中的最后一行。`moving_average`是 8.33，这是 2、5 和 18 的平均值。`moving_average_nopromo`是 3.67，这是 2、5 和 4 的平均值。2021-05-07、2021-05-08 和 2021-05-09 这些日期的值不包括在这个计算中，因为这些天有促销活动。

最后一步是处理空值。我们可以使用前向填充策略，这意味着使用前一个非空值来替换空值。

```py
window = (
    Window
    .partitionBy("store_id", "product_id")
    .orderBy("date")
)

sub_df = (
    sub_df
    .withColumn("moving_avg_nopromo", 
                F.last("moving_avg_nopromo", ignorenulls=True).over(window))
)

sub_df.filter(F.col("store_id")=="B1").show(10)
# output
+--------+----------+----------+---------+----------+--------+------------------+
|store_id|product_id|      date|sales_qty|moving_avg|is_promo|moving_avg_nopromo|
+--------+----------+----------+---------+----------+--------+------------------+
|      B1|     89912|2021-05-01|       14|      14.0|       0|              14.0|
|      B1|     89912|2021-05-02|       19|      16.5|       0|              16.5|
|      B1|     89912|2021-05-03|       15|      16.0|       0|              16.0|
|      B1|     89912|2021-05-04|       21|     18.33|       0|             18.33|
|      B1|     89912|2021-05-05|        4|     13.33|       0|             13.33|
|      B1|     89912|2021-05-06|        5|      10.0|       0|              10.0|
|      B1|     89912|2021-05-07|       10|      6.33|       1|              10.0|
|      B1|     89912|2021-05-08|       18|      11.0|       1|              10.0|
|      B1|     89912|2021-05-09|        5|      11.0|       1|              10.0|
|      B1|     89912|2021-05-10|        2|      8.33|       0|              3.67|
+--------+----------+----------+---------+----------+--------+------------------+
```

我们定义了一个没有行边界的新的窗口。这是为了能够使用`last`函数。然后，我们应用`last`函数来选择前一个值以填充缺失值。

* * *

## 最后的话

我们介绍了 5 个使用 PySpark 解决特定任务的示例。它们不仅能帮助您学习如何使用 PySpark，还能以更高效或更简单的方式完成任务。考虑到构建生产级数据系统的大部分时间都花在数据清洗和预处理上，PySpark 对于数据科学生态系统中所有类型的从业者来说都是一个非常有价值的工具。

感谢您的阅读。如果您有任何反馈，请告诉我。
