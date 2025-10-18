# PySpark 解释：Delta 表

> 原文：[`towardsdatascience.com/pyspark-explained-delta-tables-dc20916f9422`](https://towardsdatascience.com/pyspark-explained-delta-tables-dc20916f9422)

Delta 表是 Delta Lake 的关键组件，Delta Lake 是一个开源的存储层，它将 ACID（原子性、一致性、隔离性、持久性）事务引入大数据工作负载。

Delta 表的概念和实现是由 Databricks 团队完成的，Databricks 是创建 Spark 的公司。

Databricks 现在是一个基于云的数据工程、机器学习和分析平台，围绕 Apache Spark 构建，为处理大数据工作负载提供了一个统一的环境。Delta 表是该环境的关键组件。

来自 AWS 背景，Delta 表让我想起了 AWS 的 Athena 服务，该服务允许你在 AWS 大型存储服务 S3 上的文件上执行 SQL SELECT 操作。

尽管有一个关键的区别。Athena 被设计成仅查询工具，而 Delta 表允许你轻松地更新、删除和插入数据记录，以及从它们中查询数据。在这方面，Delta 表更像 Apache Iceberg 格式的表。但它们相对于 Iceberg 表的优势在于与 Spark 生态系统的更紧密集成。

Delta 表和湖泊的一些关键特性包括，

+   **ACID 事务**

Delta 表确保所有数据操作（插入、更新、删除）都遵循 ACID 原则——原子性、一致性、隔离性和持久性。这保证了可靠的数据管道并防止了数据损坏或部分更新等常见问题。

+   **可扩展的元数据处理**

Delta Lake 使用高级元数据管理来确保对 Delta 表的操作能够随着数据有效扩展，提供更快的访问和高效的数据管理。

+   **模式强制和演进**

Delta 表在写入时强制执行模式，确保数据质量和一致性。它们还支持模式演进，允许用户在不中断现有数据管道的情况下添加新列和其他更改。

+   **时间旅行**

Delta 表支持时间旅行，使用户能够访问和回滚到数据的先前版本。这个特性对于调试、审计、纠正意外删除和重现实验非常有用。

+   **批处理和流式处理**

Delta Lake 支持批处理和流式数据处理，使用户能够构建无缝集成历史数据和实时数据的应用程序。

+   **数据更新和删除**

Delta 表支持更新（合并操作）和删除，这对于处理缓慢变化维度（SCD）和其他常见的数据仓库场景至关重要。

+   **高效的数据压缩**

Delta Lake 通过自动将小文件压缩成大文件来优化存储，提高读取性能并降低存储成本。

+   **底层存储格式**

Delta Lake 使用 Parquet 作为其表的底层存储格式。当数据写入 Delta 表时，它将以 Parquet 格式存储，并附带 Delta 特定的交易日志和元数据，从而启用 Delta Lake 的高级功能。

+   **从各种格式读取**

您可以将各种格式的数据（CSV、JSON 等）读取到 PySpark 的 DataFrame 中。在将数据加载到 DataFrame 后，您可以将此 DataFrame 写入 Delta 表，该表将以 Parquet 格式存储数据。

> 对我来说，简单来说，一个**delta 湖**可以被视为一个关系型数据库管理系统（RDBMS）。它由多个可更新的**delta 表**组成，这些表由 parquet 格式的数据文件和 JSON 变更日志支持，这些变更日志模仿了单个 RDBMS 表。

* * *

### 访问免费的 PySpark 开发环境

本文的其余部分将包含大量的 PySpark 和 SQL 代码，因此如果您想跟上，您将需要访问一个安装了 Delta 的 PySpark 开发环境。Delta 表默认预建在 Databricks 的 Spark 生态系统中，所以我会用它来演示。

如果您足够幸运，可以通过工作、云或本地安装访问 PySpark 和 Delta，那么请继续使用。否则，请查看下面的链接，其中我详细介绍了如何访问一个名为 Databricks 社区版的优秀的免费在线 PySpark 开发环境。

Databricks 是一个基于云的数据工程、机器学习和分析平台，它围绕 Apache Spark 构建，为处理大数据工作负载提供了一个统一的环境。Databricks 的创始人创建了 Spark，所以他们知道自己在做什么。

> [**如何访问免费的在线 Spark 开发环境**](https://ai.gopubby.com/how-to-access-a-free-online-spark-development-environment-ad8dbba75ed4)

* * *

在本文的剩余部分，我将假设您正在 Databricks 社区版上运行 PySpark，我将展示您如何在该开发环境中使用 PySpark 对 Delta 表执行 CRUD 操作。然而，代码应在安装了 PySpark 和 Delta 的任何系统上都能工作。

### 示例数据

我将使用的示例输入数据集是一个包含关于世界各地城市信息的 CSV 文件。它存储在我的本地 PC 上，看起来像这样，

```py
City,Country,Latitude,Longitude,Population
Tokyo,Japan,35.6895,139.69171,38001000
Delhi,India,28.66667,77.21667,25703000
Shanghai,China,31.22,121.46,23741000
São Paulo,Brazil,-23.55,-46.6396,12330000
Mumbai,India,19.0760,72.880838,21043000
```

为了让 Databricks 使用这些数据，我需要将它们从我的 PC 加载到 Databricks 文件系统（DBFS）中。

但在我们设置好 Spark 计算集群之前，我们无法做任何有用的事情，所以让我们先做这件事。

首先，点击 Databricks 主屏幕左侧菜单块中的**`compute`**菜单选项。现在点击显示页面右上角的**`Create Compute`**按钮。集群完全启动并运行可能需要一分钟左右。

> 注意，对于 Databricks 社区版，集群在 60 分钟的无操作后关闭，所以如果你离开座位回来，集群可能已经终止。如果是这样，请创建一个新的集群，但请记住，你在旧集群上创建的任何非‘**已管理**’的表在集群终止时将消失。已管理表和未管理表的含义将在后面解释。

一旦集群启动并运行，我们就可以创建并将其与 PySpark 笔记本关联，这样我们就可以开始编码了。为此，你应该点击 Databricks 主页左侧菜单块中的**`New-> Notebook`**菜单选项。

将会出现一个类似 Jupyter 的笔记本，并且它应该会自动连接到你刚刚创建的集群。

回到将本地文件上传到 DBFS，有几种方法可以做到这一点，但对我来说，最自然的方法是使用笔记本中的**`File->Upload data to DBFS`**菜单。所以现在就做吧，并记下你决定在 DBFS 上放置文件的位置。对我来说，我选择的位置是：- /FileStore/tables/delta-test/data/cities.csv

因此，我们现在已经准备好开始编码了。让我们开始吧。

### 在 Spark 中理解数据库

在 Spark 中，数据库是命名空间，允许你逻辑上组织和管理工作表。当你创建一个未指定数据库的表时，Spark 会自动将表放置在其**默认**数据库中。默认数据库是每个 Spark 目录都内置的数据库。

这就是你可以创建一个新的数据库并开始用 delta 表填充它的方法。

```py
# Define the database name
database_name = "my_database"

# Create the database if it does not exist
spark.sql(f"CREATE DATABASE IF NOT EXISTS {database_name}")

# Define the table name
table_name = "cities_delta"

# Construct the full table name by combining database and table name
full_table_name = f"{database_name}.{table_name}"

# Write the DataFrame to a Delta table in the specified database
df.write.format("delta").option("delta.columnMapping.mode", "name").mode("overwrite").saveAsTable(full_table_name)
```

从现在起，我们将在所有示例中使用 Spark 目录的**`default`**数据库。

### 示例 PySpark 代码

+   **从我们的输入数据文件在 DBFS 上创建一个 DataFrame**

```py
# File location and type
file_location = "/FileStore/tables/delta-test/data/cities.csv"
file_type = "csv"

# CSV options
infer_schema = "false"
first_row_is_header = "true"
delimiter = ","

# The applied options are for CSV files. For other file types, 
# these will be ignored.
#
df = spark.read.format(file_type) 
  .option("inferSchema", infer_schema) 
  .option("header", first_row_is_header) 
  .option("sep", delimiter) 
  .load(file_location)

display(df)

|------------|---------|-----------|------------|------------|
| City       | Country | Latitude  | Longitude  | Population |
|------------|---------|-----------|------------|------------|
| Tokyo      | Japan   | 35.6895   | 139.69171  | 38001000   |
| Delhi      | India   | 28.66667  | 77.21667   | 25703000   |
| Shanghai   | China   | 31.22     | 121.46     | 23741000   |
| São Paulo  | Brazil  | -23.55    | -46.6396   | 12330000   |
| Mumbai     | India   | 19.0760   | 72.880838  | 21043000   |
|------------|---------|-----------|------------|------------|
```

+   **从这个 DataFrame 创建一个 Delta 表**

```py
# Write the DataFrame to a Delta table

delta_table_path = "/FileStore/tables/delta-test/tables/cities_delta"

df.write.format("delta").option("delta.columnMapping.mode", "name").mode("overwrite").save(delta_table_path)
```

注意，上述表格是以**`未管理`**的方式创建的，也称为**`外部`**。这意味着什么？如果你删除一个未管理的表，构成该表的文件不会被删除，而对于已管理表则相反。要创建一个已管理表，需要更改上面的行……

```py
df.write.format("delta").option("delta.columnMapping.mode", "name").mode("overwrite").save(delta_table_path)

to something like,

df.write.format("delta").option("delta.columnMapping.mode", "name").mode("overwrite").saveAsTable("cities") 
```

要检查一个表是否为已管理或未管理（外部），请使用**`describe extended`** PySpark SQL 命令。

```py
%sql

describe extended cities_delta

+------------------+-----------------------------------------------------+
| col_name         | data_type                                           |
+------------------+-----------------------------------------------------+
| City             | string                                              |
| Country          | string                                              |
| Latitude         | double                                              |
| Longitude        | double                                              |
| Population       | int                                                 |
| Catalog          | spark_catalog                                       |
| Database         | default                                             |
| Table            | cities                                              |
| Created Time     | Thu Jun 27 11:15:56 UTC 2024                        |
| Last Access      | UNKNOWN                                             |
| Created By       | Spark 3.3.2                                         |
| Type             | EXTERNAL                                            |
| Location         | dbfs:/FileStore/tables/delta-test/tables/cities_delta|
| Provider         | delta                                               |
| Owner            | root                                                |
| Table Properties | [delta.minReaderVersion=1, delta.minWriterVersion=2]|
+------------------+-----------------------------------------------------+ 
```

在**`Type`**行中，它清楚地显示该表是外部（未管理的另一个名称）。

上述示例还展示了 Databricks 中笔记本的另一个有用特性。通过在单元格开头使用不同的**`%magic`**命令，我们可以向 Databricks 指示我们想要运行除 PySpark 代码之外的其他命令。以下是一些示例，请查看文档以获取完整列表，

```py
+------------+--------------------------------------------------------+
|Magic       | Meaning                                                |
+------------+--------------------------------------------------------+  
|%sql        | Run a regular SQL statement, e.g select * from mytable |
|%python     | Run Python code, e.g print("Hello World")              |
|%scala      | Run Scala code,  e.g println("Hello World")            |
|%sh         | Run a shell command, e,g pwd                           |
+------------+--------------------------------------------------------+
```

+   **将表注册到 Hive 元存储**

已管理表会自动注册到 Hive 中，因此这仅适用于未管理表。

注意，在原始表创建后 PySpark 运行，你不会在 Databricks 数据目录中看到你的新表。这是因为你必须采取一个额外的步骤将表注册到 Hive 元存储中，这样 Databricks“知道”在哪里找到它。

![作者图片](img/5e5d12ae28c48ce1c7aa9d6d6f94d676.png)

作者图片

```py
spark.sql("""
CREATE TABLE IF NOT EXISTS cities
USING DELTA
LOCATION '/FileStore/tables/delta-test/tables/cities_delta'
""")
```

现在它就在那里了。

![作者图片](img/5c4f689a658ab5f9097c7245e385b602.png)

作者图片

+   **从 Delta 表中选择**

使用 SparkSQL

```py
spark.sql("SELECT * FROM cities where Country='India'").collect()

Out[11]: [Row(City='Delhi',  Country='India',  Latitude=28.66667, Longitude=77.21667, Population=25703000),
 Row(City='Mumbai',  Country='India',  Latitude=19.076, Longitude=72.880838, Population=21043000)]
```

使用%sql 魔法

```py
%sql
select * from cities where city = 'Mumbai'

+-----------+-------+--------+---------+----------+
|       City|Country|Latitude|Longitude|Population|
+-----------+-------+--------+---------+----------+
|     Mumbai|  India| 19.076 |72.880838|  21043000|
|     Delhi |  India| 28.6667| 77.21667|  25703000|
+-----------+-------+--------+---------+----------+
```

或者使用 DataFrame API

```py
from pyspark.sql.functions import col

# Define the Delta table path
delta_table_path = "/FileStore/tables/delta-test/tables/cities_delta"

# Read the Delta table into a DataFrame
df = spark.read.format("delta").load(delta_table_path)

# Filter the DataFrame for records where the country is India
df_filtered = df.filter(col("Country") == "India")

# Collect the filtered results
results = df_filtered.collect()

# Display the results
for row in results:
    print(row)

Row(City='Delhi',  Country='India',  Latitude=28.66667, Longitude=77.21667, Population=25703000)
Row(City='Mumbai',  Country='India',  Latitude=19.076, Longitude=72.880838, Population=21043000)
```

+   **插入新数据**

我们可以通过插入临时视图或另一个 Spark 表中的数据来实现这一点。以下是一个前者的示例。

```py
new_data = [
    Row(City="Los Angeles", Country="USA", Latitude=34.0522, Longitude=-118.2437, Population=4000000),
    Row(City="London", Country="UK", Latitude=51.5074, Longitude=-0.1278, Population=9000000)
]

new_df = spark.createDataFrame(new_data)

new_df.createOrReplaceTempView("new_cities")

# Insert new data into the Delta table using SQL
spark.sql("""
    INSERT INTO cities
    SELECT * FROM new_cities
""")

df=spark.sql("SELECT * FROM cities")
df.show()

+-----------+--------+---------+---------+----------+
|       City| Country| Latitude|Longitude|Population|
+-----------+--------+---------+---------+----------+
|      Tokyo|   Japan|  35.6895|139.69171|  38001000|
|      Delhi|   India| 28.66667| 77.21667|  25703000|
|   Shanghai|   China|    31.22|   121.46|  23741000|
|  São Paulo|  Brazil|   -23.55| -46.6396|  12330000|
|     Mumbai|   India|   19.076|72.880838|  21043000|
|Los Angeles|     USA|  34.0522|-118.2437|   4000000|
|     London|      UK|  51.5074|  -0.1278|   9000000|
+-----------+--------+---------+---------+----------+
```

+   **数据删除和更新**

这些是直接的 SQL 操作，

示例 1，删除我们之前插入的两个记录。

```py
spark.sql("""
    DELETE FROM cities
    WHERE City  IN ('Los Angeles', 'London')
""")

df=spark.sql("SELECT * FROM cities")
df.show()

+---------+--------+---------+---------+----------+
|     City| Country| Latitude|Longitude|Population|
+---------+--------+---------+---------+----------+
|    Tokyo|   Japan|  35.6895|139.69171|  38001000|
|    Delhi|   India| 28.66667| 77.21667|  25703000|
| Shanghai|   China|    31.22|   121.46|  23741000|
|São Paulo|  Brazil|   -23.55| -46.6396|  12330000|
|   Mumbai|   India|   19.076|72.880838|  21043000|
+---------+--------+---------+---------+----------+
```

示例 2，更新两个印度城市的总人口为 10000000

```py
# Update the populations of Delhi and Mumbai to 10,000,000
spark.sql("""
UPDATE cities
SET Population = 10000000
WHERE City IN ('Delhi', 'Mumbai')
""")

df=spark.sql("SELECT * FROM cities")
df.show()

+---------+--------+---------+---------+----------+
|     City| Country| Latitude|Longitude|Population|
+---------+--------+---------+---------+----------+
|    Tokyo|   Japan|  35.6895|139.69171|  38001000|
|    Delhi|   India| 28.66667| 77.21667|  10000000|
| Shanghai|   China|    31.22|   121.46|  23741000|
|São Paulo|  Brazil|   -23.55| -46.6396|  12330000|
|   Mumbai|   India|   19.076|72.880838|  10000000|
+---------+--------+---------+---------+----------+
```

+   **数据合并**

除了在 Delta 表上执行常规的 CRUD 操作外，我们还可以使用 SQL **`Merge`**命令。回想一下，merge 允许你在目标表与源表在一个或多个公共字段上连接时决定目标表中的记录会发生什么。当连接列匹配时，你可以选择更新或删除目标表中的记录，或者当它们不匹配时插入新记录。

在这个例子中，我们的源数据将是从以下数据构建的临时视图，我们将使用它来更新、删除和插入我们的**`cities`** delta 表。

```py
from pyspark.sql import Row

# Insert Los Angeles record
# Update Mumbai record, set population=5000000
# Delete Tokyo record
#
new_data = [
    Row(City="Los Angeles", Country="USA", Latitude=34.0522, Longitude=-118.2437, Population=4000000,DeleteFlag=None),
    Row(City="Mumbai", Country="India", Latitude=51.5074, Longitude=-0.1278, Population=5000000,DeleteFlag=None),
    Row(City="Tokyo", Country="Japan",Latitude=None,Longitude=None,Population=None,DeleteFlag='Y')

]

new_df = spark.createDataFrame(new_data)

# create new_cities temp view
# This will be the source of the data
# we want to merge into the cities delta table
#

new_df.createOrReplaceTempView("new_cities")

new_df.show()

+-----------+-------+--------+---------+----------+----------+
|       City|Country|Latitude|Longitude|Population|DeleteFlag|
+-----------+-------+--------+---------+----------+----------+
|Los Angeles|    USA| 34.0522|-118.2437|   4000000|      null|
|     Mumbai|  India| 51.5074|  -0.1278|   5000000|      null|
|      Tokyo|  Japan|    null|     null|      null|         Y|
+-----------+-------+--------+---------+----------+----------+
```

我们可以使用**`%sql`**魔法命令在我们的笔记本单元中直接运行 SQL，但你也可以使用 PySpark SQL 来完成同样的任务。

```py
%sql

MERGE INTO cities AS old
USING new_cities AS new
ON old.City = new.City and old.Country = new.Country
WHEN MATCHED AND new.DeleteFlag = 'Y' THEN
  DELETE
WHEN MATCHED THEN
  UPDATE SET old.population = new.population
WHEN NOT MATCHED THEN
  INSERT (City,Country,Latitude,Longitude,Population) VALUES (new.City,new.Country,new.Latitude,new.Longitude,new.Population)
```

让我们看看最终结果

```py
df= spark.sql("select * from cities").show()

+-----------+-------+--------+---------+----------+
|       City|Country|Latitude|Longitude|Population|
+-----------+-------+--------+---------+----------+
|      Delhi|  India|28.66667| 77.21667|  25703000|
|   Shanghai|  China|   31.22|   121.46|  23741000|
|  São Paulo| Brazil|  -23.55| -46.6396|  12330000|
|Los Angeles|    USA| 34.0522|-118.2437|   4000000|
|     Mumbai|  India|  19.076|72.880838|   5000000|
+-----------+-------+--------+---------+----------+ 
```

### Delta 表性能考虑

与传统的 RDBMS 表不同，Delta 表不支持常规索引（例如，B-tree 索引）。然而，提供了一些优化，可以帮助提高查询性能。

1.  Z-排序（多维聚类）

Z-排序是一种将多维数据映射到线性顺序的优化技术。它通过将相关信息聚类在一起来帮助提高范围查询和空间查询的性能。当查询在多个列上过滤时，这项技术特别有用。

```py
# Optimize the Delta table by Z-Ordering on the specified columns

spark.sql("""
OPTIMIZE cities
ZORDER BY (Country, City)
""")
```

1.  分区

分区将 Delta 表分割成基于一个或多个列值的更小、更易于管理的部分。这可以极大地提高基于分区列的查询性能。

在创建 Delta 表时，你可以指定分区列，如下所示：

```py
# Write the DataFrame to a partitioned Delta table

delta_table_path='/FileStore/tables/delta-test/tables/cities_delta'

df.write.format("delta").mode("overwrite").partitionBy("Country").save(delta_table_path)

#
# Do the same using SQL

-- Create a partitioned Delta table
CREATE TABLE cities_delta_partitioned (
    City STRING,
    Country STRING,
    Latitude DOUBLE,
    Longitude DOUBLE,
    Population INT
)
USING DELTA
PARTITIONED BY (Country)
LOCATION '/FileStore/tables/delta-test/tables/cities_delta_partitioned'
```

1.  数据跳过

Delta 表自动收集其数据的统计信息（如每列的最小/最大值）并使用这些统计信息来跳过读取不匹配查询谓词的文件。这被称为数据跳过。

提高单个 delta 表性能的一个直接方法是使用 SQL **`optimize`**命令。Delta Lake 在以小批量写入数据时自动生成小文件。随着时间的推移，这些小文件可能会积累并降低性能。optimize 命令将这些小文件压缩成更大的文件，这些文件更高效地读取。optimize 是按表级使用的。例如，

```py
df =spark.sql("""
OPTIMIZE cities
""")
```

### 摘要

本文作为使用 PySpark 中的 Delta 表的介绍，突出了它们在构建 Delta 湖中的重要性和实用性。Delta 湖本质上是由 Parquet 数据文件支持并丰富目录信息以支持更新和其他 ACID 事务的 Delta 表集合。这种组合使得 Delta 表能够将传统关系数据库（RDBMS）的一些强大功能带到大数据海量存储环境中，从而实现在大规模文件系统上的高效数据管理。

它们对 ACID 事务的支持，这对于在数据湖中维护数据完整性至关重要，使得 delta 表对于构建需要强大数据处理能力的管道特别有用，例如处理迟到数据、去重和模式强制。

在这篇文章中，我演示了如何创建 Delta 表，提供了逐步说明和实际示例。Delta 表上的 CRUD（创建、读取、更新、删除）操作被展示出来，以展示它们的灵活性和易用性。这些操作对于在 Delta 湖环境中有效地管理和操作数据至关重要。

此外，我们还探索了优化技术来提高 Delta 表的性能。这包括像 Z-ordering 这样的方法，通过聚类相关信息并优化数据存储来管理小文件并提高读取效率。

总结来说，PySpark 中的 Delta 表提供了一个强大的框架，用于以类似 RDBMS 的可靠性和一致性管理大规模数据，同时具备大数据解决方案所需的灵活性和可扩展性。对于希望充分发挥数据湖潜力的人来说，它们是不可或缺的，提供了一种结构化和高效的方式来处理大量数据。

> _ 好了，就到这里吧。我希望你觉得这篇文章有用。如果你觉得有用，请点击[这个链接](https://medium.com/@thomas_reid)查看我的个人资料页面。从那里，你可以看到我其他发布的文章，关注我或订阅以获取我发布新内容的通知._

如果你喜欢这篇文章，我认为你也会对以下文章感兴趣。

> [**PySpark 解释：读取 CSV 和 JSON 文件时处理无效记录**](https://towardsdatascience.com/pyspark-explained-dealing-with-invalid-records-when-reading-csv-and-json-files-4c671feb4d8e)
> 
> [**Fabric 介绍：你从未听说过的最佳 AI 工具？**](https://ai.gopubby.com/an-introduction-to-fabric-the-best-ai-tool-youve-never-heard-of-94a0b4f59ac6)
