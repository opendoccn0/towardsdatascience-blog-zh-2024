# PySpark 解释：用户定义函数

> 原文：[`towardsdatascience.com/pyspark-explained-user-defined-functions-40a71f924b1a`](https://towardsdatascience.com/pyspark-explained-user-defined-functions-40a71f924b1a)

本文是关于 Spark 中的用户定义函数 (UDFs)。我将介绍它们是什么以及如何使用它们，并通过 PySpark 编写的示例来展示如何实现它们。

顺便提一下，当我提到 PySpark 时，我的意思是在使用 Spark 进行编程时所使用的底层语言是 Python。Spark 的原始开发语言是 Scala，但随着 Python 人气的急剧上升，现在它已成为人们在 Spark 中编程时使用的主要语言，尽管 Spark 本身是用 Scala 编写的。

### 什么是 Spark？

如果您之前没有使用过或听说过 Spark，简而言之，它是一种强大的工具，可以快速处理和分析大量数据。它是一个分布式计算引擎，通过将任务分解成更小的部分并在并行上工作来处理大数据任务。这使得它比许多其他方法（尤其是数据分析、机器学习以及实时数据处理等复杂任务）快得多，效率也更高。

现在 Spark 是 Apache 软件联盟的一部分，Spark 有几个关键特性，旨在满足数据处理和分析的不同方面，包括机器学习、SQL 操作和流数据处理组件。

### 什么是 UDFs？

Spark 的广泛生态系统包括针对各种数据处理需求的大量内置函数。然而，在某些情况下，这些内置函数可能不够用，这就是 UDFs 变得非常有价值的时候。

简而言之，UDFs 是扩展 Spark SQL 和 DataFrame 操作功能的一种方式。它们是用 PySpark 或 Spark/Scala 编写的自定义函数，使您能够应用 Spark 本身不支持的高级转换和业务逻辑。

在 PySpark 中，UDFs 从广义上讲有两种不同的“风味”。

**1/ 常规或标准 UDFs**

标准 UDFs 也可以大致分为：-

标量 UDFs

+   这些操作在单个值上执行，并为 DataFrame 的每一行返回一个单一值。

聚合 UDFs

+   这些与标量 UDFs 类似，但它们集体处理多行，并为每个组返回一个单一结果。

**2/ Pandas UDFs**

+   这些通过在 Pandas 系列或 DataFrames 上使用矢量化操作和 Apache Arrow 来高效地执行行级操作

+   根据它们处理的内容，它们也可以进一步细分，例如 Pandas 系列或整个 Pandas DataFrame 以及它们返回的内容。

我将展示使用两种主要类型 UDFs 的示例。

在 PySpark 中实现和使用 UDF 主要涉及遵循几个简单的步骤。

1.  使用 Python 编写 UDF 函数

1.  将 UDF 注册到 PySpark。

1.  调用您的 UDF。

### 访问 Spark 开发环境

我们将查看一些使用 UDF 编码的示例，但在那之前，我们需要一个 Spark 开发环境，以便我们可以开发和运行我们的程序，以确保它们可以正常工作。

如果你很幸运，可以通过工作、云或本地安装访问 Spark，那么请继续使用。如果没有，请查看下面的链接，其中我详细介绍了如何访问一个名为 Databricks Community Edition 的优秀的免费在线 SPARK 开发环境。

Databricks 是一个基于云的数据工程、机器学习和分析平台，它围绕 Apache Spark 构建，并为处理大数据工作负载提供了一个统一的环境。Databricks 的创始人创建了 Spark，因此他们了解自己的产品。

> [**如何访问免费的在线 Spark 开发环境**](https://ai.gopubby.com/how-to-access-a-free-online-spark-development-environment-ad8dbba75ed4)

### **示例 1 – 标准标量 UDF**

在这个例子中，我们将取一组华氏度温度读数，并通过 UDF 将其转换为摄氏度。这是一个简单的例子，你不会在现实生活中使用它，但这里显示的步骤适用于你想要实现的任何 UDF。

**创建将成为 UDF 的函数**

创建一个 Python 函数，用于将华氏度转换为摄氏度。例如，

```py
def fahrenheit_to_celsius(fahrenheit):
    return (fahrenheit - 32) * 5.0 / 9.0
```

**注册函数为 UDF**

根据 UDF 的类型，有不同的方式来注册它，以便 PySpark 能够识别和使用它。

对于将在 PySpark SQL 中使用的标准 UDF，我们使用 `**spark.udf.register**` 指令，如下所示：-

```py
 spark.udf.register("fahrenheit_to_celsius", fahrenheit_to_celsius, DoubleType())
```

它接受以下三个参数，

**1/ UDF 函数标签**

当您使用标签注册 UDF 时，您可以在 SQL 查询中引用此标签。在示例中，`"fahrenheit_to_celcius"` 是在 SQL 语句中调用 UDF 所使用的标签。这允许在多个 SQL 查询中一致地使用 UDF。

**2/ UDF 函数名称**

您在这里传递的函数是针对每一行执行的逻辑。此函数应设计为处理您期望的输入类型，并返回指定的返回类型。

**3/ UDF 返回类型**

指定返回类型有助于 Spark 理解应用 UDF 后的结果 DataFrame 的模式。这对于优化和确保在整个 Spark 处理管道中正确处理数据类型至关重要。常见的返回类型示例包括 `IntegerType()`、`StringType()`、`DoubleType()` 等。

* * *

如果标准 UDF 要用于行级 DataFrame 操作，我们可以使用简单的 `**udf**` 指令来注册它。它通常用作函数装饰器，但也可以独立使用。

这需要两个参数。

**1/ UDF 函数名称（**如果**不**用作函数装饰器**）

**2/ UDF 返回类型**

* * *

Pandas UDFs 通过使用 `**@pandas_udf**` 函数进行注册。

这通常用作函数装饰器，但也可以用作独立函数，并可以接受三个参数。

**1/ UDF 函数名称**（如果**不是**用作函数装饰器）

**2/ UDF 的返回类型**

Pandas UDF 返回的值的数据类型。这有助于 Spark 优化并理解如何处理 UDF 的输出。

**3/ UDF 函数类型**

这描述了正在定义的 Pandas UDF 的类型，并指定了 UDF 将如何操作数据。常见的类型包括：

+   `PandasUDFType.SCALAR`：在`pandas.Series`上操作，并返回一个相同长度的`pandas.Series`。

+   `PandasUDFType.GROUPED_MAP`：在`pandas.DataFrame`上操作，并返回一个`pandas.DataFrame`。通常与`groupBy().apply()`一起使用。

+   `PandasUDFType.GROUPED_AGG`：在`pandas.Series`上操作，并返回一个标量值，与`groupBy().agg()`一起使用。

你会在我的示例代码片段中看到三种不同的 UDF 注册方法的使用。

**使用 UDF**

这里是我们完整的 PySpark 代码，展示了如何使用标量 UDF。在初始化代码之后，我创建了一个包含一些样本华氏温度数据的 DataFrame。然后，我根据 DataFrame 创建了一个临时 SQL 表，然后使用我的 UDF 将表中的数据转换为摄氏度。

```py
from pyspark.sql import SparkSession
from pyspark.sql.functions import udf
from pyspark.sql.types import DoubleType

# Initialize Spark session
spark = SparkSession.builder 
    .appName("Temperature Conversion SQL") 
    .getOrCreate()

# Define the Python function
def fahrenheit_to_celsius(fahrenheit):
    return (fahrenheit - 32) * 5.0 / 9.0

# Register the function as a UDF
spark.udf.register("fahrenheit_to_celsius", fahrenheit_to_celsius, DoubleType())

# Create a sample DataFrame
data = [(32.0,), (212.0,), (98.6,), (77.0,)]
df = spark.createDataFrame(data, ["Fahrenheit"])
df.show()

# Create a temporary view
df.createOrReplaceTempView("temperature")

# Use the UDF in a SQL query
result = spark.sql("SELECT Fahrenheit, fahrenheit_to_celsius(Fahrenheit) AS Celsius FROM temperature")
result.show()
```

在我的系统上，上述代码生成了以下输出。

```py
df:pyspark.sql.dataframe.DataFrame = [Fahrenheit: double]
result:pyspark.sql.dataframe.DataFrame = [Fahrenheit: double, Celsius: double]
+----------+
|Fahrenheit|
+----------+
|      32.0|
|     212.0|
|      98.6|
|      77.0|
+----------+

+----------+-------+
|Fahrenheit|Celsius|
+----------+-------+
|      32.0|    0.0|
|     212.0|  100.0|
|      98.6|   37.0|
|      77.0|   25.0|
+----------+-------+
```

### 示例 2 – 标准标量 UDF

在这个例子中，我们将获取客户信息，包括他们的债务水平，并根据他们的债务金额对他们的风险进行分类。

```py
from pyspark.sql import SparkSession
from pyspark.sql.functions import udf
from pyspark.sql.types import StringType

# Initialize Spark session
spark = SparkSession.builder 
    .appName("Customer Debt Classification") 
    .getOrCreate()

# Define the Python UDF function
def classify_debt(debt):
    if debt < 1000:
        return 'Low'
    elif 1000 <= debt < 5000:
        return 'Medium'
    elif 5000 <= debt < 10000:
        return 'High'
    else:
        return 'Very High'

# create the function as a UDF
classify_debt_udf = udf(classify_debt, StringType())

# Create a sample DataFrame
data = [
    (1, 500.0),
    (2, 1500.0),
    (3, 7000.0),
    (4, 2000.0),
    (5, 12000.0)
]
df = spark.createDataFrame(data, ["CustomerID", "Debt"])
df.show()

# Apply the UDF to classify debt amounts
df_with_classification = df.withColumn("RiskScore", classify_debt_udf(df["Debt"]))
df_with_classification.show()

df:pyspark.sql.dataframe.DataFrame = [CustomerID: long, Debt: double]
df_with_classification:pyspark.sql.dataframe.DataFrame = [CustomerID: long, Debt: double ... 1 more field]
+----------+-------+
|CustomerID|   Debt|
+----------+-------+
|         1|  500.0|
|         2| 1500.0|
|         3| 7000.0|
|         4| 2000.0|
|         5|12000.0|
+----------+-------+

+----------+-------+---------+
|CustomerID|   Debt|RiskScore|
+----------+-------+---------+
|         1|  500.0|      Low|
|         2| 1500.0|   Medium|
|         3| 7000.0|     High|
|         4| 2000.0|   Medium|
|         5|12000.0|Very High|
+----------+-------+---------+
```

### 示例 3 – 标准聚合 UDF

对于这个例子，我们将使用一个元组列表来创建一个合成数据集，其中包含类别及其相应的值。每个类别有多个值，因此我们将创建一个 UDF 来计算每个类别的平均值。

```py
from pyspark.sql import SparkSession
from pyspark.sql.functions import udf,collect_list
from pyspark.sql.types import DoubleType

# Sample data
data = [("A", 1.0), ("A", 2.0), ("A", 3.0), ("B", 4.0), ("B", 5.0)]
df = spark.createDataFrame(data, ["category", "value"])

# Define the Python UDF
def average(values):
    return float(sum(values)) / len(values)

# Register the UDF with Spark
average_udf = udf(average, DoubleType())

# Group by category and apply the UDF
df_grouped = df.groupBy("category").agg(average_udf(collect_list(df["value"])).alias("average_value"))

# Show the results
df_grouped.show()

+--------+-------------+
|category|average_value|
+--------+-------------+
|       A|          2.0|
|       B|          4.5|
+--------+-------------+
```

### **示例 4 – Pandas UDF**

这个示例演示了使用向量化的 UDF 来计算某些产品每日价格的滚动中位数。

注意，我在函数之前使用了`@pandas_udf(...)`装饰器来指示它是一个 UDF。

```py
from pyspark.sql import SparkSession
from pyspark.sql.functions import pandas_udf, PandasUDFType, col, to_date
from pyspark.sql.types import StructType, StructField, StringType, DoubleType, DateType
import pandas as pd

# Create SparkSession
spark = SparkSession.builder.appName("PandasUDFExample").getOrCreate()

# Create a sample dataframe with stock prices
data = [
    ("PRODUCT_1", "2023-01-01", 130.5),
    ("PRODUCT_1", "2023-01-02", 131.0),
    ("PRODUCT_1", "2023-01-03", 130.0),
    ("PRODUCT_1", "2023-01-04", 132.5),
    ("PRODUCT_1", "2023-01-05", 133.0),
    ("PRODUCT_1", "2023-01-06", 132.0),
    ("PRODUCT_1", "2023-01-07", 134.5),
    ("PRODUCT_1", "2023-01-08", 135.0),
    ("PRODUCT_1", "2023-01-09", 136.0),
    ("PRODUCT_1", "2023-01-10", 135.5),
    ("PRODUCT_2", "2023-01-01", 85.0),
    ("PRODUCT_2", "2023-01-02", 86.5),
    ("PRODUCT_2", "2023-01-03", 87.0),
    ("PRODUCT_2", "2023-01-04", 86.0),
    ("PRODUCT_2", "2023-01-05", 88.5),
    ("PRODUCT_2", "2023-01-06", 89.0),
    ("PRODUCT_2", "2023-01-07", 88.5),
    ("PRODUCT_2", "2023-01-08", 90.0),
    ("PRODUCT_2", "2023-01-09", 91.5),
    ("PRODUCT_2", "2023-01-10", 92.0),
]

schema = StructType([
    StructField("productl", StringType(), True),
    StructField("date", StringType(), True),
    StructField("price", DoubleType(), True)
])

df = spark.createDataFrame(data, schema)
df = df.withColumn("date", to_date(col("date")))

# Define the output schema
output_schema = StructType([
    StructField("product", StringType(), True),
    StructField("date", DateType(), True),
    StructField("price", DoubleType(), True),
    StructField("rolling_median", DoubleType(), True)
])

# Define the Pandas UDF
@pandas_udf(output_schema, PandasUDFType.GROUPED_MAP)
def rolling_median(pdf):
    pdf = pdf.sort_values('date')
    pdf['rolling_median'] = pdf['price'].rolling(window=7, min_periods=1).median()
    return pdf

# Apply the UDF
result_df = df.groupBy("symbol").apply(rolling_median)

# Show the result
result_df.orderBy("symbol", "date").show()

+----------+----------+-----+---------------+
|   symbol |      date|price|rolling_median |
+----------+----------+-----+---------------+
|PRODUCT_1 |2023-01-01|130.5|         130.5 |
|PRODUCT_1 |2023-01-02|131.0|        130.75 |
|PRODUCT_1 |2023-01-03|130.0|         130.5 |
|PRODUCT_1 |2023-01-04|132.5|        130.75 |
|PRODUCT_1 |2023-01-05|133.0|         131.0 |
|PRODUCT_1 |2023-01-06|132.0|         131.5 |
|PRODUCT_1 |2023-01-07|134.5|         132.0 |
|PRODUCT_1 |2023-01-08|135.0|         132.5 |
|PRODUCT_1 |2023-01-09|136.0|         133.0 |
|PRODUCT_1 |2023-01-10|135.5|         134.5 |
|PRODUCT_2 |2023-01-01| 85.0|          85.0 |
|PRODUCT_2 |2023-01-02| 86.5|         85.75 |
|PRODUCT_2 |2023-01-03| 87.0|          86.5 |
|PRODUCT_2 |2023-01-04| 86.0|         86.25 |
|PRODUCT_2 |2023-01-05| 88.5|          86.5 |
|PRODUCT_2 |2023-01-06| 89.0|         86.75 |
|PRODUCT_2 |2023-01-07| 88.5|          87.0 |
|PRODUCT_2 |2023-01-08| 90.0|          88.5 |
|PRODUCT_2 |2023-01-09| 91.5|          88.5 |
|PRODUCT_2 |2023-01-10| 92.0|          89.0 |
+----------+----------+-----+---------------+
```

### 示例 5 – Pandas UDF

让我们创建一个向量化的 UDF，用于计算两组经纬度点之间的 Haversine 距离。这个示例演示了使用向量化的 UDF 进行更复杂的地理空间计算。Haversine 距离是球面上两点之间的最短距离。

```py
from pyspark.sql.functions import pandas_udf
from pyspark.sql.types import DoubleType
import pandas as pd
import numpy as np

# Sample data
data = [
    (1, 34.0522, -118.2437, 36.1699, -115.1398),  # LA to Vegas
    (2, 40.7128, -74.0060, 34.0522, -118.2437),   # NYC to LA
    (3, 37.7749, -122.4194, 34.0522, -118.2437)   # SF to LA
]

df = spark.createDataFrame(data, ["id", "lat1", "lon1", "lat2", "lon2"])

# Define the vectorized UDF for Haversine distance calculation
@pandas_udf(DoubleType())
def haversine_distance(lat1: pd.Series, lon1: pd.Series, lat2: pd.Series, lon2: pd.Series) -> pd.Series:
    R = 6371  # Earth radius in kilometers

    lat1 = np.radians(lat1)
    lon1 = np.radians(lon1)
    lat2 = np.radians(lat2)
    lon2 = np.radians(lon2)

    dlat = lat2 - lat1
    dlon = lon2 - lon1

    a = np.sin(dlat / 2) ** 2 + np.cos(lat1) * np.cos(lat2) * np.sin(dlon / 2) ** 2
    c = 2 * np.arctan2(np.sqrt(a), np.sqrt(1 - a))

    return R * c

# Apply the UDF to calculate the Haversine distance
df_with_distance = df.withColumn("distance_km", haversine_distance(df["lat1"], df["lon1"], df["lat2"], df["lon2"]))

# Show the results
df_with_distance.show(truncate=False)

+---+-------------+-----------+------------------+
|id |city1        |city2      |distance_km       |
+---+-------------+-----------+------------------+
|1  |Los Angeles  |Las Vegas  |367.60632235303024|
|2  |New York City|Los Angeles|3935.746254609723 |
|3  |San Francisco|Los Angeles|559.1205770615534 |
+---+-------------+-----------+------------------+
```

### 摘要

PySpark 中的用户定义函数（UDFs）通过允许用户定义可以应用于 PySpark DataFrames 和 SQL 查询的自定义函数，提供了一种强大的机制来扩展 PySpark 内置操作的功能。

尽管 UDF 可能非常有用，但它们的使用也有一些缺点，其中主要的一个是性能问题。UDF 可能会在代码执行中引入处理瓶颈，因为 Spark 优化器无法有效地围绕 UDF 中的自定义逻辑来规划任务。此外，在 JVM 之外执行的逻辑会有额外的数据序列化成本。因此，这是在使用它们时需要注意和考虑的事情。

然而，对于临时查询，或者在小型甚至中型数据集上进行手动数据清洗或探索性数据分析时，与 UDFs 相关的延迟开销成本不太可能超过它们使用的益处。

> _ 好了，就到这里吧。我希望你觉得这篇文章有用。如果你觉得有用，请点击[这个链接](https://medium.com/@thomas_reid)查看我的个人资料页面。从那里，你可以看到我其他发表的故事，并订阅以获取我发布新内容的通知。_

如果你喜欢这篇文章，我相信你也会觉得这些文章很有趣。

> [**PySpark 解释：读取 CSV 和 JSON 文件时处理无效记录**](https://towardsdatascience.com/pyspark-explained-dealing-with-invalid-records-when-reading-csv-and-json-files-4c671feb4d8e)
> 
> [**新 Pandas 竞争对手 FireDucks 带来烟雾！**](https://ai.gopubby.com/new-pandas-rival-fireducks-brings-the-smoke-3e8553ae466a)
