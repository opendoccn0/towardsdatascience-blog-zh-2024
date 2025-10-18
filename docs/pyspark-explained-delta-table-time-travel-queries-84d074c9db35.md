# PySpark 解释：Delta 表时间旅行查询

> 原文：[`towardsdatascience.com/pyspark-explained-delta-table-time-travel-queries-84d074c9db35`](https://towardsdatascience.com/pyspark-explained-delta-table-time-travel-queries-84d074c9db35)

### 比时间领主更快地回顾过去。

在之前的一篇文章中，我深入探讨了 Databricks Delta 表，它们是什么，以及如何使用它们。下面查看，

> [**PySpark 解释：Delta 表**](https://towardsdatascience.com/pyspark-explained-delta-tables-dc20916f9422)

在那篇文章中，我提到的一个优点是能够在 Delta 表上执行时间旅行查询。换句话说，你可以回到过去，查看在任何过去时间点特定表中的数据。

这可能有什么用？我可以想到一些优点，尤其是其中一个很大的优点。

**1. 数据审计和合规性**

+   **历史数据检查。** 时间旅行允许你访问数据的历史版本，这对于审计目的很有用。你可以检查数据过去的状况，以确保符合监管要求。

**2. 调试和开发**

+   **调试数据问题。** 通过查询数据的前版本，你可以确定问题何时以及如何引入的。这有助于调试和解决与数据相关的问题。

+   **可重复研究。** 时间旅行允许数据科学家和分析师使用最初使用的确切数据版本来重现实验和报告，确保一致性和可靠性。

**3. 数据分析和报告**

+   **历史分析。** 你可以在不维护单独的历史数据集的情况下执行历史数据分析。这简化了将当前数据与过去数据比较的过程。

+   **趋势分析。** 通过访问不同时间点的数据，你可以分析随时间变化的趋势和模式，为决策提供有价值的见解。

**4. 简化数据管理**

+   **易用性。** 时间旅行减少了手动管理快照或备份以访问历史数据的需要，简化了数据管理任务。

+   **数据血缘。** Delta Lake 维护了完整的变更审计记录，这提供了完整的数据血缘。这有助于理解数据随时间的变化起源和转换。

我认为时间旅行查询最有用的最大原因...

**5. 数据恢复和版本控制**

+   **意外数据删除恢复**：如果数据意外删除或损坏，你可以轻松地回滚到之前的版本以恢复丢失的数据。

+   **版本回滚**：你可以回滚到数据的特定版本，如果在最近的更新中发现了错误，这很有用。

在本文的其余部分，我们将通过使用 Delta 表上的时间旅行 SQL 来关注数据恢复方面，展示两个经典用例。

### 访问免费的 PySpark 开发环境

如果你想要跟随本文中的代码，你需要访问一个安装了 Delta 的 PySpark 开发环境。Delta 表默认预建在 Databricks 的 Spark 生态系统内，所以我会用它来演示。

如果你很幸运，可以通过工作、云或本地安装访问 PySpark 和 Delta，那么请继续使用。否则，请查看下面的链接，其中我详细介绍了如何访问一个名为 Databricks Community Edition 的优秀的免费在线 PySpark 开发环境。

Databricks 是一个基于云的平台，用于数据工程、机器学习和分析，它围绕 Apache Spark 构建，并为处理大数据工作负载提供了一个统一的环境。Databricks 的创始人创建了 Spark，因此他们对此了如指掌。

> [**如何访问免费的在线 Spark 开发环境**](https://ai.gopubby.com/how-to-access-a-free-online-spark-development-environment-ad8dbba75ed4)

在本文的其余部分，我将假设你正在运行 Databricks 社区版。我将在一个类似 Databricks Jupyter 的笔记本上运行所有以下代码片段。

### **初始 Delta 表设置**

对于我们的数据，我们将使用（虚构的）来自世界各地城市的（人口）普查信息。我们将从 3 个不同的数据集开始。第一个将是我们的初始数据，然后我们将追加第二个和第三个数据集。第二个和第三个数据集将包含更新的人口和普查日期信息。而且，我们假设所有 3 个数据集都是使用不同的时间戳插入的。

```py
from pyspark.sql import Row
import datetime

# Create a list of sample data for different versions
# of our city data
#
data_version_1 = [
    Row(city="Los Angeles", country="USA", population=4000000, census_date=datetime.date(2023, 1, 1)),
    Row(city="Mumbai", country="India", population=20000000, census_date=datetime.date(2023, 1, 1)),
    Row(city="Tokyo", country="Japan", population=14000000, census_date=datetime.date(2023, 1, 1))
]

data_version_2 = [
    Row(city="Los Angeles", country="USA", population=4100000, census_date=datetime.date(2023, 6, 1)),
    Row(city="Mumbai", country="India", population=21000000, census_date=datetime.date(2023, 6, 1)),
    Row(city="Tokyo", country="Japan", population=13950000, census_date=datetime.date(2023, 6, 1))
]

data_version_3 = [
    Row(city="Los Angeles", country="USA", population=4150000, census_date=datetime.date(2024, 1, 1)),
    Row(city="Mumbai", country="India", population=21500000, census_date=datetime.date(2024, 1, 1)),
    Row(city="Tokyo", country="Japan", population=13900000, census_date=datetime.date(2024, 1, 1))
]

# Convert lists of Rows to DataFrames
df_version_1 = spark.createDataFrame(data_version_1)
df_version_2 = spark.createDataFrame(data_version_2)
df_version_3 = spark.createDataFrame(data_version_3)

# Write DataFrames to a Delta table
delta_table_path = "dbfs:/FileStore/tables/cities"
df_version_1.write.format("delta").mode("overwrite").save(cities)
df_version_2.write.format("delta").mode("append").save(cities)
df_version_3.write.format("delta").mode("append").save(cities)

# Register the Delta table
spark.sql(f"""
CREATE TABLE IF NOT EXISTS cities
USING DELTA
LOCATION '{delta_table_path}'
""")
```

现在，我们可以看到初始表的样子。

```py
%sql

select * from cities

+--------------+---------+-----------+------------+
|     city     | country | population|census_date |
+--------------+---------+-----------+------------+
| Los Angeles  |   USA   |   4000000 | 2023-01-01 |
| Los Angeles  |   USA   |   4100000 | 2023-06-01 |
| Los Angeles  |   USA   |   4150000 | 2024-01-01 |
|    Mumbai    |  India  |  20000000 | 2023-01-01 |
|    Mumbai    |  India  |  21000000 | 2023-06-01 |
|    Mumbai    |  India  |  21500000 | 2024-01-01 |
|    Tokyo     |  Japan  |  14000000 | 2023-01-01 |
|    Tokyo     |  Japan  |  13950000 | 2023-06-01 |
|    Tokyo     |  Japan  |  13900000 | 2024-01-01 |
+--------------+---------+-----------+------------+
```

### **检索 Delta 表变更历史记录。**

要检索对 Delta 表执行的历史操作，请使用 **`describe history`** 命令。

例如，

```py
%sql

DESCRIBE HISTORY cities

+---------+---------------------------+-------------------+------------------------+-----------+-------------------------+-----+-----------------------------------+----------------------+-------------+-------------------+--------------+--------------------------------------------------------------+--------------+-------------------------------------+
| version | timestamp                 | userId            | userName               | operation | operationParameters     | job | notebook                          | clusterId            | readVersion | isolationLevel    | isBlindAppend| operationMetrics                                             | userMetadata | engineInfo                          |
+---------+---------------------------+-------------------+------------------------+-----------+-------------------------+-----+-----------------------------------+----------------------+-------------+-------------------+--------------+--------------------------------------------------------------+--------------+-------------------------------------+
| 2       | 2024-06-26T12:34:53.000Z  | 8479462340460002  | ************@gmail.com | WRITE     | {"mode":"Append"}       | null| {"notebookId":"2764144823421000"} | 0626-122718-je67tvdp | 1           | WriteSerializable | true         | {"numFiles":"3","numOutputRows":"3","numOutputBytes":"4057"} | null         | Databricks-Runtime/12.2.x-scala2.12 |
| 1       | 2024-06-26T12:34:45.000Z  | 8479462340460002  | ************@gmail.com | WRITE     | {"mode":"Append"}       | null| {"notebookId":"2764144823421000"} | 0626-122718-je67tvdp | 0           | WriteSerializable | true         | {"numFiles":"3","numOutputRows":"3","numOutputBytes":"4058"} | null         | Databricks-Runtime/12.2.x-scala2.12 |
| 0       | 2024-06-26T12:34:29.000Z  | 8479462340460002  | ************@gmail.com | WRITE     | {"mode":"Overwrite"}    | null| {"notebookId":"2764144823421000"} | 0626-122718-je67tvdp |             | WriteSerializable | false        | {"numFiles":"3","numOutputRows":"3","numOutputBytes":"4058"} | null         | Databricks-Runtime/12.2.x-scala2.12 |
+---------+---------------------------+-------------------+------------------------+-----------+-------------------------+-----+-----------------------------------+----------------------+-------------+-------------------+--------------+--------------------------------------------------------------+--------------+-------------------------------------+
```

你可以使用以下方式获取最新的更改，

```py
%sql

DESCRIBE HISTORY cities LIMIT 1

+---------+---------------------------+-------------------+------------------------+-----------+-------------------------+-----+-----------------------------------+----------------------+-------------+-------------------+--------------+--------------------------------------------------------------+--------------+-------------------------------------+
| version | timestamp                 | userId            | userName               | operation | operationParameters     | job | notebook                          | clusterId            | readVersion | isolationLevel    | isBlindAppend| operationMetrics                                             | userMetadata | engineInfo                          |
+---------+---------------------------+-------------------+------------------------+-----------+-------------------------+-----+-----------------------------------+----------------------+-------------+-------------------+--------------+--------------------------------------------------------------+--------------+-------------------------------------+
| 2       | 2024-06-26T12:34:53.000Z  | 8479462340460002  | ************@gmail.com | WRITE     | {"mode":"Append"}       | null| {"notebookId":"2764144823421000"} | 0626-122718-je67tvdp | 1           | WriteSerializable | true         | {"numFiles":"3","numOutputRows":"3","numOutputBytes":"4057"} | null         | Databricks-Runtime/12.2.x-scala2.12 |
+---------+---------------------------+-------------------+------------------------+-----------+-------------------------+-----+-----------------------------------+----------------------+-------------+-------------------+--------------+--------------------------------------------------------------+--------------+-------------------------------------+
```

这个语句返回了大量的信息，但就目的而言，你只需要使用版本和时间戳列。我们将在下一秒看到原因。

### **最有用的时间旅行命令。**

在我看来，使用 Delta 表进行时间旅行最有用的两种方式是通过 SELECT 和 RESTORE SQL 语句中的 **`TIMESTAMP AS OF`** 和 **`VERSION AS OF`** 指令。这将涵盖你使用时间旅行查询需要做的 99%的事情。

那就是为什么我之前说版本和时间戳列是从 **describe history** 命令中需要注意的重要列。

让我们看看这两个方面的几个示例。

**将表恢复到先前版本**

在这个示例中，我们将表重置为第一次插入前三个记录后的状态。

```py
%sql

/* Note, versions start at zero */

RESTORE TABLE cities TO VERSION AS OF 0;

select * from cities;

/* And we get back our insert of the 
 * original first 3 records
 */

+--------------+---------+-----------+------------+
|     city     | country | population| census_date|
+--------------+---------+-----------+------------+
| Los Angeles  |   USA   |   4000000 | 2023-01-01 |
|    Mumbai    |  India  |  20000000 | 2023-01-01 |
|    Tokyo     |  Japan  |  14000000 | 2023-01-01 |
+--------------+---------+-----------+------------+
```

我们也可以使用时间戳执行类似的操作。这次，恢复到第一次添加前六个记录后的一个时间点。

```py
%sql

/* first get our table back to its original state*/

RESTORE TABLE cities TO VERSION AS OF 2;

/* below is equivalent to restoring back to version 1
 * as the timestamp used is the one associated with that particular version
 */

RESTORE TABLE cities TO TIMESTAMP AS OF '2024-06-26T12:34:45.000Z';

+--------------------------+----------------------------+------------------+--------------------+--------------------+---------------------+
| table_size_after_restore | num_of_files_after_restore | num_removed_files| num_restored_files | removed_files_size | restored_files_size |
+--------------------------+----------------------------+------------------+--------------------+--------------------+---------------------+
|         8116             |            6               |        3         |        0           |       4057         |        0            |
+--------------------------+----------------------------+------------------+--------------------+--------------------+---------------------+

select * from cities;

+--------------+---------+-----------+------------+
|     city     | country | population|census_date |
+--------------+---------+-----------+------------+
| Los Angeles  |   USA   |   4100000 | 2023-06-01 |
| Los Angeles  |   USA   |   4000000 | 2023-01-01 |
|    Mumbai    |  India  |  21000000 | 2023-06-01 |
|    Mumbai    |  India  |  20000000 | 2023-01-01 |
|    Tokyo     |  Japan  |  14000000 | 2023-01-01 |
|    Tokyo     |  Japan  |  13950000 | 2023-06-01 |
+--------------+---------+-----------+------------+
```

### **修复数据错误**

我们可以用时间旅行查询来做的最有用的事情是修复数据错误。让我们通过两个常见的场景来展示。

在我们的第一个示例中，假设我们在一个表上执行了 DELETE 操作。如果我们知道删除发生的时间和日期，我们可以使用时间旅行回到发生之前，恢复被删除的行。

如果你不确定 DELETE 操作的确切时间，我们之前使用的`describe history`命令可以帮助确定此类情况。在其输出中的`operation`列下查找文本**DELETE**。

```py
from pyspark.sql import Row
import datetime

# Create initial population data
data_initial = [
    Row(city="Los Angeles", country="USA", population=4000000, census_date=datetime.date(2023, 1, 1)),
    Row(city="Mumbai", country="India", population=20000000, census_date=datetime.date(2023, 1, 1)),
    Row(city="Tokyo", country="Japan", population=14000000, census_date=datetime.date(2023, 1, 1)),
    Row(city="Los Angeles", country="USA", population=4100000, census_date=datetime.date(2023, 6, 1)),
    Row(city="Mumbai", country="India", population=21000000, census_date=datetime.date(2023, 6, 1)),
    Row(city="Tokyo", country="Japan", population=13950000, census_date=datetime.date(2023, 6, 1))
]

# Convert list of Rows to DataFrame
df_initial = spark.createDataFrame(data_initial)

# Define the path for the Delta table
delta_table_path = "dbfs:/FileStore/tables/cities"

# Write the initial data to the Delta table
df_initial.write.format("delta").mode("overwrite").save(delta_table_path)

# Register the Delta table
spark.sql(f"""
CREATE TABLE IF NOT EXISTS cities
USING DELTA
LOCATION '{delta_table_path}'
""")

spark.sql("select city,country,population,census_date from cities").show()

+-----------+-------+----------+---------------+
|       city|country|population|census_date    |
+-----------+-------+----------+---------------+
|Los Angeles|    USA|   4000000|     2023-01-01|
|Los Angeles|    USA|   4100000|     2023-06-01|
|     Mumbai|  India|  20000000|     2023-01-01|
|     Mumbai|  India|  21000000|     2023-06-01|
|      Tokyo|  Japan|  14000000|     2023-01-01|
|      Tokyo|  Japan|  13950000|     2023-06-01|
+-----------+-------+----------+---------------+
```

现在，我们的意外“删除”。

```py
# Perform deletion operation
spark.sql("""
DELETE FROM cities WHERE city = 'Mumbai'
""")

# Verify the deletion
spark.sql("""
SELECT * FROM cities
""").show()

+-----------+-------+----------+---------------+
|       city|country|population|census_date    |
+-----------+-------+----------+---------------+
|Los Angeles|    USA|   4000000|     2023-01-01|
|Los Angeles|    USA|   4100000|     2023-06-01|
|      Tokyo|  Japan|  14000000|     2023-01-01|
|      Tokyo|  Japan|  13950000|     2023-06-01|
+-----------+-------+----------+---------------+
```

同时，在我们注意到意外的 DELETE 之前，我们可能已经对表进行了其他更改，例如插入新记录等……但这不会影响我们的数据恢复。例如，

```py
# Create new city population data
# after our accidental delete
#
new_cities_data = [
    Row(city="London", country="UK", population=8900000, census_date=datetime.date(2023, 1, 1)),
    Row(city="New York", country="USA", population=8400000, census_date=datetime.date(2023, 1, 1)),
    Row(city="Edinburgh", country="UK", population=500000, census_date=datetime.date(2023, 1, 1))
]

# Convert list of Rows to DataFrame
df_new_cities = spark.createDataFrame(new_cities_data)

# Write the new data to the Delta table
df_new_cities.write.format("delta").mode("append").save(delta_table_path)

# Verify the insertion
spark.sql("""
SELECT * FROM cities
""").show()

+-----------+-------+----------+---------------+
|       city|country|population|census_date    |
+-----------+-------+----------+---------------+
|Los Angeles|    USA|   4000000|     2023-01-01|
|Los Angeles|    USA|   4100000|     2023-06-01|
|   New York|    USA|   8400000|     2023-01-01|
|  Edinburgh|     UK|    500000|     2023-01-01|
|      Tokyo|  Japan|  14000000|     2023-01-01|
|      Tokyo|  Japan|  13950000|     2023-06-01|
|     London|     UK|   8900000|     2023-01-01|
+-----------+-------+----------+---------------+
```

策略是我们可以创建一个临时表，包含删除操作发生之前的数据。这将包含**所有**被删除的记录以及当时表中存在的其他有效记录。

```py
# Query the table state before the deletion
# enter your required timestamp 
#
pre_deletion_df = spark.sql(f"""
SELECT *
FROM cities
VERSION AS OF timestamp '2024-06-26T12:34:53.000Z'  -- version before the deletion
""")

+-----------+-------+----------+---------------+
|       city|country|population|census_date    |
+-----------+-------+----------+---------------+
|Los Angeles|    USA|   4000000|     2023-01-01|
|Los Angeles|    USA|   4100000|     2023-06-01|
|     Mumbai|  India|  20000000|     2023-01-01|
|     Mumbai|  India|  21000000|     2023-06-01|
|      Tokyo|  Japan|  14000000|     2023-01-01|
|      Tokyo|  Japan|  13950000|     2023-06-01|
+-----------+-------+----------+---------------+
```

现在，我们可以重新插入我们想要的任何已删除记录，回到 cities 表中。

```py
# Insert the recovered rows back into 
# the original table
#
pre_deletion_df.createOrReplaceTempView("pre_deletion_view")

spark.sql("""
INSERT INTO cities
SELECT * FROM pre_deletion_view WHERE city = 'Mumbai'
""")

# Verify the recovery
spark.sql("""
SELECT * FROM cities
""").show()

+-------+-----------+----------+---------------+
|country|       city|population|census_date    |
+-------+-----------+----------+---------------+
| Mumbai|      India|  20000000|     2023-01-01|
| Mumbai|      India|  21000000|     2023-06-01|
|    USA|Los Angeles|   4000000|     2023-01-01|
|    USA|Los Angeles|   4100000|     2023-06-01|
|    USA|   New York|   8400000|     2023-01-01|
|     UK|  Edinburgh|    500000|     2023-01-01|
|  Japan|      Tokyo|  14000000|     2023-01-01|
|  Japan|      Tokyo|  13950000|     2023-06-01|
|     UK|     London|   8900000|     2023-01-01|
+-------+-----------+----------+---------------+
```

在我们的第二个示例中，假设我们有一个表，其中记录批次每天持续插入。确定在过去的某个特定日期和时间（我们知道），所有插入的记录都是错误的，需要被删除。

因此，我们有两种选项可以解决这个问题。

如果我们可以识别所有在错误记录插入之后**插入**的有效记录，我们可以：-

+   创建一个包含所有这些记录的临时视图

+   将原始表恢复到无效记录被插入之前的状态

+   将临时视图中的有效记录重新插入到恢复的表中

或者，如果我们能够**唯一识别**所有无效记录，我们可以使用以下方法。

+   将无效记录复制到一个临时视图中

+   使用合并命令与临时视图来删除无效记录

这里是一个使用第二种方法的例子。

```py
# create our data set
#
from pyspark.sql import Row
import datetime

# Create sample DataFrame for the cities table
valid_data_1 = [
    Row(city="Los Angeles", country="USA", population=4000000, census_date=datetime.date(2023, 1, 1)),
    Row(city="Mumbai", country="India", population=20000000, census_date=datetime.date(2023, 1, 1)),
    Row(city="Tokyo", country="Japan", population=14000000, census_date=datetime.date(2023, 1, 1)),
    Row(city="London", country="UK", population=12000000, census_date=datetime.date(2023, 1, 1))
]

valid_data_2 = [
    Row(city="Los Angeles", country="USA", population=4100000, census_date=datetime.date(2023, 6, 1)),
    Row(city="Mumbai", country="India", population=21000000, census_date=datetime.date(2023, 6, 1)),
    Row(city="Tokyo", country="Japan", population=13950000, census_date=datetime.date(2023, 6, 1)),
    Row(city="London", country="UK", population=12050000, census_date=datetime.date(2023, 6, 1))
]
invalid_data = [
    Row(city="Los Angeles", country="USA", population=3000000, census_date=datetime.date(2024, 1, 1)),  # Invalid
    Row(city="Mumbai", country="India", population=15000000, census_date=datetime.date(2024, 1, 1)),  # Invalid
    Row(city="Tokyo", country="Japan", population=7000000, census_date=datetime.date(2024, 1, 1))  # Invalid
]

valid_data_3 = [
    Row(city="Los Angeles", country="USA", population=4200000, census_date=datetime.date(2024, 6, 19)),
    Row(city="Mumbai", country="India", population=22000000, census_date=datetime.date(2024, 6, 19)),
    Row(city="Tokyo", country="Japan", population=13850000, census_date=datetime.date(2024, 6, 19)),
    Row(city="London", country="UK", population=13150000, census_date=datetime.date(2024, 1, 1))
]

# Convert lists of Rows to DataFrames
df_valid_1 = spark.createDataFrame(valid_data_1)
df_valid_2 = spark.createDataFrame(valid_data_2)
df_invalid = spark.createDataFrame(invalid_data)
df_valid_3 = spark.createDataFrame(valid_data_3)

# Define the path for the Delta table
delta_table_path = "dbfs:/FileStore/tables/cities"

# Write the valid data to the Delta table
df_valid_1.write.format("delta").mode("overwrite").save(delta_table_path)
df_valid_2.write.format("delta").mode("append").save(delta_table_path)
df_invalid.write.format("delta").mode("append").save(delta_table_path)
df_valid_3.write.format("delta").mode("append").save(delta_table_path)

# Register the Delta table
spark.sql(f"""
CREATE TABLE IF NOT EXISTS cities
USING DELTA
LOCATION '{delta_table_path}'
""")
```

这里是数据集，我已经标注了无效记录。

```py
+--------------+---------+-----------+----------------+
|     city     | country | population|census_date     |
+--------------+---------+-----------+----------------+
| Los Angeles  |   USA   |   4000000 | 2023-01-01     |
| Mumbai       |  India  |  20000000 | 2023-01-01     |
| Tokyo        |  Japan  |  14000000 | 2023-01-01     |
| London       |   UK    |  12000000 | 2023-01-01     |
| Los Angeles  |   USA   |   4100000 | 2023-06-01     |
| Mumbai       |  India  |  21000000 | 2023-06-01     |
| Tokyo        |  Japan  |  13950000 | 2023-06-01     |
| London       |   UK    |  12050000 | 2023-06-01     |
| Los Angeles  |   USA   |   3000000 | 2024-01-01     | <-- Invalid record
| Mumbai       |  India  |  15000000 | 2024-01-01     | <-- Invalid record
| Tokyo        |  Japan  |   7000000 | 2024-01-01     | <-- Invalid record
| London       |   UK    |  13150000 | 2024-01-01     |
| Los Angeles  |   USA   |   4200000 | 2024-06-19     |
| Mumbai       |  India  |  22000000 | 2024-06-19     |
| Tokyo        |  Japan  |  13850000 | 2024-06-19     |
+--------------+---------+-----------+----------------+
```

假设无效记录（仅限这些记录）是在 2024 年 1 月 17 日早上 10:15:00 至 10:15:59 之间插入的。

1/ 使用“时间戳为”功能，将无效记录被插入之后的表内容填充到临时表中。

```py
# Query the state of the table as of 2024-01-17 10:16:00
# This will be ALL our invalid records and some valid records
#
after_invalid = spark.sql(f"""
SELECT *
FROM cities
TIMESTAMP AS OF '2024-01-17T10:16:00.000Z'
""")

after_invalid.createOrReplaceTempView("after_invalid")
spark.sql('select * from after_invalid').show()

+-----------+-------+----------+-----------+
|       city|country|population|census_date|
+-----------+-------+----------+-----------+
|Los Angeles|    USA|   4000000| 2023-01-01|
|     Mumbai|  India|  20000000| 2023-01-01|
|      Tokyo|  Japan|  14000000| 2023-01-01|
|     London|     UK|  12000000| 2023-01-01|
|Los Angeles|    USA|   4100000| 2023-06-01|
|     Mumbai|  India|  21000000| 2023-06-01|
|      Tokyo|  Japan|  13950000| 2023-06-01|
|     London|     UK|  12050000| 2023-06-01|
|Los Angeles|    USA|   3000000| 2024-01-01|<-- Invalid record
|     Mumbai|  India|  15000000| 2024-01-01|<-- Invalid record
|      Tokyo|  Japan|   7000000| 2024-01-01|<-- Invalid record
+-----------+-------+----------+-----------+ 
```

2/ 使用“时间戳为”功能，将原始表在无效记录被插入之前的内容填充到第二个临时表中。

```py
# Query the state of the table as of 2024-01-17 10:15
# This will contain only  valid records 
#
before_invalid = spark.sql(f"""
SELECT *
FROM cities
TIMESTAMP AS OF '2024-01-17T10:15:00.000Z'
""")

before_invalid.createOrReplaceTempView("before_invalid")

spark.sql('select * from before_invalid').show()

+-----------+-------+----------+-----------+
|       city|country|population|census_date|
+-----------+-------+----------+-----------+
|Los Angeles|    USA|   4000000| 2023-01-01|
|     Mumbai|  India|  20000000| 2023-01-01|
|      Tokyo|  Japan|  14000000| 2023-01-01|
|     London|     UK|  12000000| 2023-01-01|
|Los Angeles|    USA|   4100000| 2023-06-01|
|     Mumbai|  India|  21000000| 2023-06-01|
|      Tokyo|  Japan|  13950000| 2023-06-01|
|     London|     UK|  12050000| 2023-06-01|
+-----------+-------+----------+-----------+
```

第一个临时表将包含所有无效记录（以及一些有效记录）。第二个临时表将**仅**包含有效记录。

在这两个临时表上运行 EXCEPT 操作将只会产生无效记录。

最后，我们可以使用合并语句来删除无效记录。

```py
# Perform a merge to delete only the invalid records
# 

merge_query = """
WITH records_to_delete AS (
    SELECT * FROM after_invalid
    EXCEPT
    SELECT * FROM before_invalid
)

MERGE INTO cities AS target
USING records_to_delete AS source
ON target.city = source.city
AND target.country = source.country
AND target.population = source.population
AND target.census_date = source.census_date
WHEN MATCHED THEN
DELETE
"""

# Execute the MERGE query
spark.sql(merge_query)

# Check the result
spark.sql('select * from cities order by census_date').show()

+-----------+-------+----------+-----------+
|       city|country|population|census_date|
+-----------+-------+----------+-----------+
|      Tokyo|  Japan|  14000000| 2023-01-01|
|     Mumbai|  India|  20000000| 2023-01-01|
|Los Angeles|    USA|   4000000| 2023-01-01|
|     London|     UK|  12000000| 2023-01-01|
|     Mumbai|  India|  21000000| 2023-06-01|
|     London|     UK|  12050000| 2023-06-01|
|Los Angeles|    USA|   4100000| 2023-06-01|
|      Tokyo|  Japan|  13950000| 2023-06-01|
|     London|     UK|  13150000| 2024-01-01|
|     Mumbai|  India|  22000000| 2024-06-19|
|Los Angeles|    USA|   4200000| 2024-06-19|
|      Tokyo|  Japan|  13850000| 2024-06-19|
+-----------+-------+----------+-----------+
```

> 注意：时间旅行查询确实存在某些限制。例如，对于表而言，“历史”数据的默认可用时间间隔为 30 天，但可以通过设置表属性**delta.logRetentionDuration**进行配置。
> 
> 此外，如果你删除了支撑表的底层数据文件，无论是手动删除还是通过`_``vacuum`*命令，你也不能将表恢复到较旧版本。不过，如果将`_``spark.sql.files.ignoreMissingFiles` *设置为`true`_，可能仍然可以进行部分恢复。

### 摘要

在这篇文章中，我们详细探讨了 Delta 表时间旅行功能，这些功能使用户能够查询其数据的先前版本。

已经确定了时间旅行查询的许多潜在用途，包括趋势和历史分析、记录数据血缘和修复数据错误。

我们展示了使用时间旅行查询来恢复表到之前版本、恢复意外删除的记录或识别并删除错误插入的数据的例子。这种强大的功能确保数据恢复和审计可以无缝进行，防止意外数据丢失或损坏。

> _ 好的，就到这里吧。我希望你觉得这篇文章有用。如果你觉得有用，请查看我的个人资料页面[这个链接](https://medium.com/@thomas_reid)。从那里，你可以看到我其他发布的文章，关注我或订阅以获取我发布新内容的通知。_

我觉得如果你喜欢这个内容，你会觉得这些文章很有趣。

> [**Python 的并行范式转变**](https://towardsdatascience.com/pythons-parallel-paradigm-shift-2bb40d3c2dd0)
> 
> [**使用 Anthropic 和 Streamlit 轻松开发应用程序**](https://ai.gopubby.com/easy-app-dev-with-anthropic-and-streamlit-b1567e3c9b63)
