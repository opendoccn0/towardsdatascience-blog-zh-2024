# PySpark 解释：创建和填充 DataFrames 的四种方法

> 原文：[`towardsdatascience.com/pyspark-explained-four-ways-to-create-and-populate-dataframes-31f3e4322ad9`](https://towardsdatascience.com/pyspark-explained-four-ways-to-create-and-populate-dataframes-31f3e4322ad9)

![由 AI (Dalle-3) 生成的图片](img/cd0fa20bd0f524d76bacc75e2f3923d3.png)

由 AI (Dalle-3) 生成的图片

当使用 PySpark 时，尤其是如果您有 SQL 背景，您首先想要做的一件事就是将您想要处理的数据放入 DataFrame。一旦数据在 DataFrame 中，就很容易从 DataFrame 创建一个临时视图（或永久表）。在那个阶段，PySpark SQL 的丰富操作集都可供您使用，以进一步探索和处理数据。

由于许多标准 SQL 技能可以轻松转移到 PySpark SQL，因此尽早在您的处理管道中准备数据以直接使用 PySpark SQL 是至关重要的。这样做应该是高效处理和分析数据的首要任务。

当然，您**不必**这样做，因为您可以在视图或表上使用 PySpark SQL 做的任何事情也可以直接在 DataFrame 上使用 API 完成。但作为一个比 DataFrame API 更舒服使用 SQL 的人，我在使用 Spark 时的首选过程一直是，

> **输入数据 -> DataFrame -> 临时视图 -> SQL 处理**

为了帮助您完成这个过程，本文将讨论这个管道的第一部分，即如何将数据放入 DataFrames，通过展示从各种数据源创建和填充它们的四种最常见方法。

我将介绍从 … 填充 DataFrames 的方法。

+   弹性分布式数据集 (RDDs)

+   内存中的数据结构，如列表、字典和范围

+   外部文件，如 CSV、JSON 和 Parquet 格式

+   外部关系数据库管理系统 (RDBMS) 表

### 访问免费的 PySpark 开发环境

想要跟随本文中的代码？那么您需要访问 PySpark 开发环境。

如果你很幸运，可以通过工作、云服务或本地安装来访问 PySpark，那么请继续使用。如果没有，请查看下面的链接，其中我详细介绍了如何访问一个名为 Databricks Community Edition 的优秀的免费在线 PySpark 开发环境。

Databricks 是一个基于云的数据工程、机器学习和分析平台，围绕 Apache Spark 构建，为处理大数据工作负载提供了一个统一的环境。Databricks 的创始人创建了 Spark，所以他们很了解他们的产品。

> [**如何访问免费的在线 Spark 开发环境**](https://ai.gopubby.com/how-to-access-a-free-online-spark-development-environment-ad8dbba75ed4)

### DataFrame 填充示例

由于我使用 DataBricks 社区版进行代码编写，在我所有的示例中，我的 Spark 会话都设置为变量 **`spark`**，并且我假设您的也是如此。

1.  **从弹性分布式数据集 (RDDs)**

RDD 是支撑 Spark 所有处理核心的基本数据结构。RDD 本身很有用，但在 Spark 更新版本中，由于引入了更高级的竞争对手，如 DataFrame 和 DataSet，它们的使用在很大程度上已被取代。你应该注意，由于它们的“类型化”特性，DataSets 在 PySpark 中不可用，因此在此处不再进一步讨论。

首先，我们需要将我们的输入数据放入 RDD 中，而实现这一目标的主要方法之一是通过并行化现有的数据集合。

例如，一个元组列表

```py
 from pyspark.sql.types import *

myData = [(1,'Tom','Jones'),(2,'Dick','Barton'),(3,'Harry','Worth')] 
# Assuming your spark session is already set
sc = spark.sparkContext
myRdd = sc.parallelize(myData)

myRdd.collect()

>>

Out[4]: [(1, 'Tom', 'Jones'), (2, 'Dick', 'Barton'), (3, 'Harry', 'Worth')]
```

现在数据已经在 RDD 中，我们可以使用 **`toDF()`** 指令根据它创建一个 DataFrame。当以这种方式创建时，DataFrame 列的数据类型是从数据中推断出来的。

```py
# Convert the RDD to a DataFrame with inferred schema
myDF = myRdd.toDF(['id', 'first_name', 'last_name'])

# Show the DataFrame
myDF.show()

myDf:pyspark.sql.dataframe.DataFrame
id:long
firstName:string
lastName:string

+---+---------+--------+
| id|firstName|lastName|
+---+---------+--------+
|  1|      Tom|   Jones|
|  2|     Dick|  Barton|
|  3|    Harry|   Worth|
+---+---------+--------+
```

从 RDD 创建 DataFrame 的第二种方法是使用 **`createDataFrame`** 函数。这种方法与第一种方法类似，但与使用 toDF() 相比，它有一个优点，即你可以为数据的每一列完全指定预定义的模式（即名称和数据类型）来应用于 DataFrame。

因此，假设与之前相同的数据输入，我首先定义数据的模式。

```py
mySchema = StructType([StructField("ID", StringType()),
                    StructField("FirstName", StringType()),
                    StructField("SurName", StringType())]) 
```

在这种情况下，我指定 ID 列应为字符串数据类型而不是整数。现在我可以使用此代码，

```py
myData = [(1,'Tom','Jones'),(2,'Dick','Barton'),(3,'Harry','Worth')] 
myRdd = sc.parallelize(myData) 
myDf = spark.createDataFrame(myRdd,mySchema) 
myDf.show()

myDf:pyspark.sql.dataframe.DataFrame
ID:string
FirstName:string
SurName:string
+---+---------+-------+
| ID|FirstName|SurName|
+---+---------+-------+
|  1|      Tom|  Jones|
|  2|     Dick| Barton|
|  3|    Harry|  Worth|
+---+---------+-------+
```

**2. 从内存数据结构**

对于某些数据，你并不总是需要将 RDD 转换为 DataFrame 的中间步骤。通常，你可以使用 `createDataFrame` 函数直接将数据读入 DataFrame。例如，如果你有一个 Python 列表，假设每个数据项都是相同的数据类型，你可以使用以下语法。

```py
myList = [1, 2, 3, 4]

myDf=spark.createDataFrame(myList,IntegerType()) 
myDf.show()

+-----+ 
|value| 
+-----+ 
| 1   | 
| 2   | 
| 3   | 
| 4   | 
+-----+
```

如果数据类型是混合的，那么会稍微复杂一些，但并不太多。例如，

```py
# Mixed data in a Python list
data = [1, 2, 3, 'hello', 'world']

# Create the DataFrame
df = spark.createDataFrame([(value,) for value in data], ["value"])

# Show the DataFrame
df.show()

df:pyspark.sql.dataframe.DataFrame
value:string
+-----+
|value|
+-----+
|    1|
|    2|
|    3|
|hello|
|world|
+-----+
```

PySpark 识别出在这个例子中存在混合数据类型，并默认使用可以支持所有数据的最低类型。在这种情况下，那就是字符串数据类型。

你还可以处理其他内存数据结构中的数据，如元组和字典。以下是两者的示例。

```py
# A dictionary
#
myDict=[{'Name':'Tom','Age':25},
        {'Name':'Dick','Age':33},
        {'Name':'Harry','Age':40}] 

myDf=spark.createDataFrame(myDict) 

myDf.show()

+---+-----+
|Age| Name|
+---+-----+
| 25|  Tom|
| 33| Dick|
| 40|Harry|
+---+-----+

# And tuples
#
mySchema = StructType([StructField("Career", StringType()),
      StructField("FirstName", StringType()),
      StructField("SurName", StringType())]) 

myTuple = [('Singer','Tom','Jones'),
           ('Special Agent','Dick','Barton'),
           ('Comedian','Harry','Worth')] 

myDf = spark.createDataFrame(myTuple,mySchema) 

myDf.show()

+-------------+---------+-------+
|       Career|FirstName|SurName|
+-------------+---------+-------+
|       Singer|      Tom|  Jones|
|Special Agent|     Dick| Barton|
|     Comedian|    Harry|  Worth|
+-------------+---------+-------+ 
```

与上述最后一个例子相关，也可以创建一个具有预定义模式的空 DataFrame。

```py
# create an empty dataframe with a pre-defined schema

from pyspark.sql.types import *

field = [StructField("FIELDNAME_1",StringType(), True),
         StructField("FIELDNAME_2", IntegerType(), True),
         StructField("FIELDNAME_3", FloatType(), True)]

schema = StructType(field)
empty_df = spark.createDataFrame([], schema) # spark is the Spark Session
empty_df.show()

empty_df:pyspark.sql.dataframe.DataFrame
FIELDNAME_1:string
FIELDNAME_2:integer
FIELDNAME_3:float

+-----------+-----------+-----------+
|FIELDNAME_1|FIELDNAME_2|FIELDNAME_3|
+-----------+-----------+-----------+
+-----------+-----------+-----------+
```

最后，你可以使用 `spark.range` 函数创建一个包含整数序列的一列 DataFrame，数据类型为 long。

```py
# Use spark.range to create a DataFrame with even
# numbers between 4 and 14\. Default column name is "id"
# so we rename it
#
df = spark.range(4,15,2).withColumnRenamed("id", "even numbers")

df.show(10)

+------------+
|even numbers|
+------------+
|           4|
|           6|
|           8|
|          10|
|          12|
|          14|
+------------+
```

**3. 从外部文件数据源，如 CSV、JSON 或 parquet 文件**

实现这一点的确切代码取决于几个变量，例如，如果你正在读取 CSV 数据，你是否知道输入文件的模式，它是否有标题记录等 ...

如果你不知道输入文件的模式，你必须使用 `inferschema=TRUE` 指令，我强烈建议尽可能避免使用，特别是对于大型输入文件。

在这个例子中，假设你在本地 PC 上有一个 CSV 文件，`c://cities.csv`，其外观如下。

```py
City, Country, Latitude, Longitude, Population
Tokyo,Japan,35.6895,139.69171,38001000 
Delhi,India,28.66667,77.21667,25703000 
Shanghai,China,31.22,121.46,23741000 
São Paulo,Brazil,-23.55
```

我已将此文件上传到 Databricks 的 dbfs 文件系统，但文件的位置并不重要，它也可以很容易地位于 AWS S3 存储桶等位置。

首先，指定我们的模式。

```py
from pyspark.sql.types import StructField, 
                              StructType, DoubleType,StringType,LongType

citySchema = StructType([
    StructField("city", StringType(), True),
    StructField("country", StringType(), True),
    StructField("latitude", DoubleType(), True),
    StructField("longitude", DoubleType(), True),
    StructField("population", LongType(), True),
        ])
```

现在，将 CSV 数据读入我们的 DataFrame 中。

```py
myDf = spark.read.format("csv")
          .option("header", "true").schema("citySchema")
          .option("delimiter", ',').option("mode","permissive")
          .load("dbfs:/FileStore/shared_uploads/test/cities.txt")

myDf.show()

+---------+-------+--------+---------+----------+ 
| city    |country|latitude|longitude|population| 
+---------+-------+--------+---------+----------+ 
| Tokyo   | Japan |35.6895 |139.69171| 38001000 | 
| Delhi   | India |28.66667|77.21667 | 25703000 | 
| Shanghai| China |31.22   |121.46   | 23741000 | 
|Sao Paulo| Brazil|-23.55  |null     | null     | 
+---------+-------+--------+---------+----------+
```

你可能之前没有在 spark.read.format 函数调用中看到`mode`选项。这告诉 Spark 如何处理 CSV 数据中的缺失和/或格式不正确的记录。在这种情况下，`permissive`模式告诉 Spark 在无法正确解析的字段中插入 null。

如果输入数据是以这种 JSON 格式的话，

```py
{"City": "Tokyo", "Country": "Japan", "Latitude": 35.6895, "Longitude": 139.69171, "Population": 38001000}
{"City": "Delhi", "Country": "India", "Latitude": 28.66667, "Longitude": 77.21667, "Population": 25703000}
{"City": "Shanghai", "Country": "China", "Latitude": 31.22, "Longitude": 121.46, "Population": 23741000}
{"City": "São Paulo", "Country": "Brazil", "Latitude": -23.55, "Longitude": -46.6333, "Population": 21066245}
```

代码将同样简单。

```py
# Path to the JSON file
json_file_path = "dbfs:/FileStore/shared_uploads/test/cities.json"

# Read the JSON file into a DataFrame with error handling
df = spark.read.json(json_file_path)
df.show()
df.printSchema()

df:pyspark.sql.dataframe.DataFrame
City:string
Country:string
Latitude:double
Longitude:double
Population:long

+---------+-------+--------+---------+----------+
|     City|Country|Latitude|Longitude|Population|
+---------+-------+--------+---------+----------+
|    Tokyo|  Japan| 35.6895|139.69171|  38001000|
|    Delhi|  India|28.66667| 77.21667|  25703000|
| Shanghai|  China|   31.22|   121.46|  23741000|
|São Paulo| Brazil|  -23.55| -46.6333|  21066245|
+---------+-------+--------+---------+----------+

root
 |-- City: string (nullable = true)
 |-- Country: string (nullable = true)
 |-- Latitude: double (nullable = true)
 |-- Longitude: double (nullable = true)
 |-- Population: long (nullable = true)
```

对于一个 Parquet 输入文件，它就是这样……

```py
...
...
# Path to the Parquet file
parquet_file_path = "dbfs:/FileStore/shared_uploads/test/cities.parquet"

df = spark.read.parquet(parquet_file_path)
...
...
```

值得记住的是，如果你的输入数据是一个文本文件，且是无结构的，或者有非常复杂的解析需求，那么首先将其读入 RDD 可能是一个更好的选择。然后你可以使用 RDD 特定的函数如**`map`**进行处理，然后再将其转换为常规的 DataFrame，就像我们之前使用**`toDF()`**所做的那样。

将文本文件读入 RDD 的语法是：-

```py
sc = spark.sparkContext

lines = sc.textFile("dbfs:/FileStore/tables/cities.txt")
```

**4. 从外部 RDBMS 的表中**

在我们的最终示例中，我将展示如何从一个外部关系型数据库表创建 PySpark DataFrame。假设你有一个填充了我们城市数据的 MySQL 数据库表。

我使用了 FreeSQLdatabase 在线服务。它允许你免费设置一个完全在线且可通过 PySpark 访问的小型 MySQL 数据库，只要你有正确的数据库连接凭证，并且 PySpark 可以访问适当的 JDBC 驱动程序。

如果你想试试，点击下面的链接。

> [***免费 SQL 数据库***](https://www.freesqldatabase.com/)

使用这个在线数据库，或者其他的，设置一个模拟之前示例中城市数据的 cities 表。这是我的表。

![作者提供的图片](img/bdd3cac856c3c9eadd88291bfff0cf19.png)

作者提供的图片

无论使用哪种数据库或连接方法，你都需要注意主机服务器以及数据库名和用户登录凭证。

在此设置之后，在使用 PySpark 数据库之前，你需要确保 PySpark 可以访问数据库的相关 JDBC 驱动程序。你如何做这取决于你使用的系统。如果你使用 Databricks Community Edition，请执行以下操作。

点击你的 Spark 集群（可通过屏幕左侧的`Compute`菜单块访问），然后点击`Libraries`标签页。你的屏幕应该看起来像这样。

![来自 Databricks 社区版的图片](img/ec20fdde9026a679769d4588e8c8c42d.png)

来自 Databricks 社区版的图片

现在，点击屏幕最右侧的`Install new`按钮。你会看到一个弹出窗口，像这样。

![来自 Databricks 社区版的图片](img/85fd681b4e957793c25d29eec82a4831.png)

来自 Databricks 社区版的图片

确保你点击了`Maven`选项，然后在坐标文本框中输入以下内容，然后点击安装按钮。

```py
mysql:mysql-connector-java:8.0.26
```

如果你不是使用 MySQL，请使用`Search Packages`链接查找所需的驱动程序。

对于其他 Spark 环境，获取 JDBC 驱动程序的访问权限取决于您使用的系统。对于大多数系统，您需要遵循类似的步骤，例如对于 MySQL JDBC 驱动程序，

+   从 MySQL Connector/J 或 Maven Central 下载 [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/)。例如，`mysql-connector-java-8.0.26.jar`。

+   将下载的 JAR 文件复制到 Spark 应用程序可访问的位置。为了简化，让我们假设 JAR 文件位于 `/path/to/mysql-connector-java-8.0.26.jar`。

+   使用 `--jars` 选项在提交 Spark 应用程序时包含 JDBC 驱动程序。例如，

```py
spark-submit --jars /path/to/mysql-connector-java-8.0.26.jar your_spark_application.py
```

或者，使用类似的代码将驱动程序添加到您的 Spark Session 配置中。

```py
from pyspark.sql import SparkSession

# Initialize Spark session with JDBC driver JAR
spark = SparkSession.builder 
    .appName("SparkJDBCExample") 
    .config("spark.jars", "/path/to/mysql-connector-java-8.0.26.jar") 
    .getOrCreate()
```

您的 PySpark 环境现在应该可以访问 MySQL，因为我已经在这个数据库上创建并填充了一个 cities 表，基于其内容创建 DataFrame 简单到这个程度，

```py
jdbc_url = "jdbc:mysql://your_mysql_host:3306/your_mysql_dbname"
jdbc_properties = {
    "user": "your_dbuser",
    "password": "your_dbpassword",
    "driver": "com.mysql.cj.jdbc.Driver"
}

# Verify the table by reading the data back into a DataFrame
df_read = spark.read.jdbc(
    url=jdbc_url,
    table="cities",
    properties=jdbc_properties
)

df_read.display()

df_read:pyspark.sql.dataframe.DataFrame
City:string
Country:string
Latitude:double
Longitude:double
Population: integer

+---------+-------+--------+---------+----------+
|     City|Country|Latitude|Longitude|Population|
+---------+-------+--------+---------+----------+
|São Paulo| Brazil|  -23.55| -46.6333|  21066245|
|    Tokyo|  Japan| 35.6895|139.69171|  38001000|
|    Delhi|  India|28.66667| 77.21667|  25703000|
| Shanghai|  China|   31.22|   121.46|  23741000|
+---------+-------+--------+---------+----------+
```

### 摘要

在这篇文章中，我演示了从外部数据源填充 PySpark DataFrame 的四种最常见方法。

将您的数据加载到 DataFrame 是进行进一步处理或分析的基本第一步。您当然可以使用 PySpark 的 DataFrame API 处理数据，但如果您有 SQL 背景，您会发现使用 PySpark 强大的 SQL 处理能力要容易得多。

一旦您的数据在 DataFrame 中，您可以使用一行 PySpark 代码创建一个临时视图，从而获得对 PySpark SQL 操作全范围的访问。

> _ 好吧，这就是我现在要说的全部了。希望您觉得这篇文章有用。如果您觉得有用，请访问我的个人资料页面[这个链接](https://medium.com/@thomas_reid)。从那里，您可以查看我发布的其他故事并订阅以获取我发布新内容的通知._
> 
> **我知道现在经济困难，钱包紧张，但如果您从这篇文章中获得了真正的价值，请考虑*[买一杯小酒](https://ko-fi.com/taupirho)。***

如果您喜欢这个内容，我想您会发现这些文章也很吸引人。

> [**PySpark 解释：explode 和 collect_list 函数**](https://towardsdatascience.com/pyspark-explained-the-explode-and-collect-list-functions-834f45ff5ac5)
> 
> [**SQL 解释：排名分析**](https://towardsdatascience.com/sql-explained-ranking-analytics-d545fc4c4a5c)
