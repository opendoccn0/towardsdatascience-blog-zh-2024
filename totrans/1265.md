# 我们为 PySpark 构建了一个开源数据质量测试框架

> 原文：[`towardsdatascience.com/we-built-an-open-source-data-quality-testframework-for-pyspark-2301b9d87127`](https://towardsdatascience.com/we-built-an-open-source-data-quality-testframework-for-pyspark-2301b9d87127)

每个数据科学家都知道经典的谚语 "*输入垃圾，输出垃圾*"。因此，衡量你数据的质量是至关重要的。

在荷兰社会住房协会 *Woonstad Rotterdam*，我们使用 Databricks 中的 PySpark 进行 ETL。我们使用 API 将外部软件供应商的数据加载到我们的数据湖中。然而，并非每个软件供应商都在测试数据质量。社会住房领域数据错误的影响可能很大，从租户无法申请津贴到租金被设定为根据[可负担租金法案](https://www.volkshuisvestingnederland.nl/onderwerpen/wet-betaalbare-huur)非法的价格。因此，我们为 PySpark DataFrame 构建了一个[数据质量测试框架](https://github.com/woonstadrotterdam/pyspark-testframework)，以便向供应商和数据使用者报告数据质量。

> 社会住房领域数据错误的影响可能很大，从租户无法申请津贴到租金被设定为根据可负担租金法案非法的价格。

测试框架的目标，除了报告数据质量外，还旨在使不仅数据工程师和数据科学家，而且编码经验较少的同事也能编写测试，因为他们通常比程序员拥有更多的领域知识。起初，我们专注于测试我们的 *数字孪生* 的数据质量，这是所有财产的数字 3D 表示。

测试的例子包括：

+   每个房屋应与一个有效的地址相关联。

+   每个房屋至少应有一个浴室。

+   每个浴室至少应有一个厕所、淋浴或浴缸。

## 该框架

该框架的工作方式如下。首先，选择你想要测试数据质量的 PySpark DataFrame；在这里，我们将使用一个与房屋相关的想象数据集。

```py
from pyspark.sql import SparkSession
from pyspark.sql.types import StructType, StructField, IntegerType, StringType
from pyspark.sql import functions as F

# Initialize Spark session
spark = SparkSession.builder.appName("PySparkTestFrameworkTutorial").getOrCreate()

# Define the schema
schema = StructType(
    [
        StructField("primary_key", IntegerType(), True),
        StructField("street", StringType(), True),
        StructField("house_number", IntegerType(), True),
    ]
)

# Define the data
data = [
    (1, "Rochussenstraat", 27),
    (2, "Coolsingel", 31),
    (3, "%Witte de Withstraat", 27),
    (4, "Lijnbaan", -3),
    (5, None, 13),
]

df = spark.createDataFrame(data, schema)

df.show(truncate=False)

### output

+-----------+--------------------+------------+
|primary_key|street              |house_number|
+-----------+--------------------+------------+
|1          |Rochussenstraat     |27          |
|2          |Coolsingel          |31          |
|3          |%Witte de Withstraat|27          |
|4          |Lijnbaan            |-3          |
|5          |null                |13          |
+-----------+--------------------+------------+
```

我们应该确保我们已使用 pip 安装了测试框架：`pip install pyspark-testframework`。

让我们从导入和初始化 `DataFrameTester` 开始。

```py
from testframework.dataquality import DataFrameTester

df_tester = DataFrameTester(
    df=df,
    primary_key="primary_key",
    spark=spark,
)
```

### 可配置的测试

我们构建了可配置的测试，使编写测试变得简单，即使是对编码不熟悉的人也是如此。

```py
from testframework.dataquality.tests import ValidNumericRange, RegexTest
```

让我们配置一个测试，确保街道名称有效，只允许字母和空格，且最小长度为两个字母。

```py
valid_street_format = RegexTest(
    name="ValidStreetFormat",
    pattern=r"^[A-Za-z]+(?: [A-Za-z]+)*$", # such regex is easily generated with A.I.
)
```

现在，让我们将这个测试添加到 `DataFrameTester`

```py
df_tester.test(
    col="street",
    test=valid_street_format,
    nullable=False,  # nullable is False, hence null values are converted to False
    description="Street has valid format.",
).show(truncate=False)

### output

+-----------+--------------------+-------------------------+
|primary_key|street              |street__ValidStreetFormat|
+-----------+--------------------+-------------------------+
|1          |Rochussenstraat     |true                     |
|2          |Coolsingel          |true                     |
|3          |%Witte de Withstraat|false                    |
|4          |Lijnbaan            |true                     |
|5          |null                |false                    |
+-----------+--------------------+-------------------------+
```

我们看到的是测试结果。`true` 表示值通过了测试，而 `false` 表示测试失败了。让我们添加一个可配置的测试来展示 `DataFrameTester` 的强大功能。注意，在下面的例子中，我们将 `return_failed_rows` 设置为 `True`，以便只查看失败的测试。

```py
df_tester.test(
    col="house_number",
    test=ValidNumericRange(
        min_value=1,
    ),
    nullable=False,
    # description is optional, let's not define it for illustration purposes
    return_failed_rows=True,  # only return the failed rows
).show()

### output

+-----------+------------+-------------------------------+
|primary_key|house_number|house_number__ValidNumericRange|
+-----------+------------+-------------------------------+
|          4|          -3|                          false|
+-----------+------------+-------------------------------+
```

现在，我们已经向`DataFrameTester`添加了两个可配置的测试。在后台，所有测试结果都被保存，并且可以使用`.results`属性来显示：

```py
df_tester.results.show(truncate=False)

### output

+-----------+-------------------------+-------------------------------+
|primary_key|street__ValidStreetFormat|house_number__ValidNumericRange|
+-----------+-------------------------+-------------------------------+
|1          |true                     |true                           |
|2          |true                     |true                           |
|3          |false                    |true                           |
|4          |true                     |false                          |
|5          |false                    |true                           |
+-----------+-------------------------+-------------------------------+
```

通过这些结果，很容易与软件供应商或数据所有者开始关于数据质量集的对话。当然，`street__ValidStreetFormat`和`house_number__ValidNumericRange`可能不够具体，这就是为什么可以访问描述。

```py
df_tester.description_df.show(truncate=False)

### output

+-------------------------------+-------------------------------------------------------------+
|test                           |description                                                  |
+-------------------------------+-------------------------------------------------------------+
|street__ValidStreetName        |Street has valid format.                                     |
|house_number__ValidNumericRange|house_number__ValidNumericRange(min_value=1.0, max_value=inf)|
+-------------------------------+-------------------------------------------------------------+
```

通过这些可配置的测试，即使几乎没有编程或 Python 经验的人也可以轻松创建数据质量测试。

然而，有时数据质量检查需要比可配置测试提供的更复杂的逻辑。

### 自定义测试

在鹿特丹的 Woonstad，我们进行的一项测试是确保每栋房子的 3D 模型至少有一个卫生间。然而，在我们的情况下，卫生间并没有在 house dataframe 中找到，它们在 room dataframe 中。但是，每栋房子都应该有一个卫生间的测试是在 house level 进行的，而不是在 room level。为了解决这个问题，`DataFrameTester`允许自定义测试。让我们编写一个自定义测试来检查每栋房子是否至少有一个卫生间。

```py
rooms = [
    (1, "living room"),
    (1, "bath room"),
    (1, "kitchen"),
    (1, "bed room"),
    (2, "living room"),
    (2, "bed room"),
    (2, "kitchen"),
]

schema_rooms = StructType(
    [
        StructField("house", IntegerType(), True),
        StructField("room", StringType(), True),
    ]
)

room_df = spark.createDataFrame(rooms, schema=schema_rooms)

room_df.show(truncate=False)

### output

+-----------+-----------+
|house      |room       |
+-----------+-----------+
|1          |living room|
|1          |bath room  |
|1          |kitchen    |
|1          |bed room   |
|2          |living room|
|2          |bed room   |
|2          |kitchen    |
+-----------+-----------+
```

我们必须确保自定义测试结果可以与主键进行一对一的关系连接。`DataFrameTester`在后台运行时进行各种检查，以解决这个问题。

我们可以将房间数据聚合起来，以检查每栋房子是否至少有一个卫生间。

```py
house_has_bath_room = room_df.groupBy("house").agg(
    F.max(F.when(F.col("room") == "bath room", True).otherwise(False)).alias(
        "has_bath_room"
    )
)

house_has_bath_room.show(truncate=False)

### output

+-----------+-------------+
|house      |has_bath_room|
+-----------+-------------+
|1          |true         |
|2          |false        |
+-----------+-------------+
```

我们可以使用`add_custom_test_result`将这个自定义测试结果添加到`DataFrameTester`中。为此，我们一定不要忘记将`house`列重命名为`primary_key`，以匹配我们正在测试的 house dataframe。

```py
df_tester.add_custom_test_result(
    result=house_has_bath_room.withColumnRenamed("house", "primary_key"),
    name="has_bath_room",
    description="House has a bath room",
    fillna_value=None, # also the default value
).show(truncate=False)

### output

+-----------+-------------+
|primary_key|has_bath_room|
+-----------+-------------+
|1          |true         |
|2          |false        |
|3          |null         |
|4          |null         |
|5          |null         |
+-----------+-------------+
```

尽管房子中是否有卫生间在 house dataframe 中不存在，但我们可以在测试结果中添加这个测试，因为这是卫生间存在性被测试的级别。

```py
df_tester.results.show(truncate=False)

### output

+-----------+-------------------------+-------------------------------+-------------+
|primary_key|street__ValidStreetFormat|house_number__ValidNumericRange|has_bath_room|
+-----------+-------------------------+-------------------------------+-------------+
|1          |true                     |true                           |true         |
|2          |true                     |true                           |false        |
|3          |false                    |true                           |null         |
|4          |true                     |false                          |null         |
|5          |false                    |true                           |null         |
+-----------+-------------------------+-------------------------------+-------------+
```

### 报告

现在，为了使报告更容易，我们已经在`DataFrameTester`中添加了几个属性：

+   要查看至少有一个测试失败的行：

```py
df_tester.failed_tests.show(truncate=False)

### output

+-----------+-------------------------+-------------------------------+-------------+
|primary_key|street__ValidStreetFormat|house_number__ValidNumericRange|has_bath_room|
+-----------+-------------------------+-------------------------------+-------------+
|2          |true                     |true                           |false        |
|3          |false                    |true                           |null         |
|4          |true                     |false                          |null         |
|5          |false                    |true                           |null         |
+-----------+-------------------------+-------------------------------+-------------+
```

+   要查看所有测试都通过的行：

```py
df_tester.passed_tests.show(truncate=False)

### output

+-----------+-----------------------+-------------------------------+-------------+
|primary_key|street__ValidStreetName|house_number__ValidNumericRange|has_bath_room|
+-----------+-----------------------+-------------------------------+-------------+
|1          |true                   |true                           |true         |
+-----------+-----------------------+-------------------------------+-------------+
```

+   要查看摘要统计信息：

```py
df_tester.summary.show(truncate=False)

+-------------------------------+-------------------------------------------------------------+-------+--------+-----------------+--------+-----------------+
|test                           |description                                                  |n_tests|n_passed|percentage_passed|n_failed|percentage_failed|
+-------------------------------+-------------------------------------------------------------+-------+--------+-----------------+--------+-----------------+
|street__ValidStreetFormat      |Street has valid format.                                     |5      |3       |60.0             |2       |40.0             |
|house_number__ValidNumericRange|house_number__ValidNumericRange(min_value=1.0, max_value=inf)|5      |4       |80.0             |1       |20.0             |
|has_bath_room                  |House has a bath room                                        |2      |1       |50.0             |1       |50.0             |
+-------------------------------+-------------------------------------------------------------+-------+--------+-----------------+--------+-----------------+
```

在*Woonstad Rotterdam*，我们跟踪测试结果的历史，以生成关于数据质量随时间改进和下降的报告，这是评估数据所有者或软件供应商是否对先前报告的数据质量问题采取行动的好方法。

## 结论

如果你使用 PySpark，并且想通过使用易于使用的可配置测试和更高级的自定义测试来轻松测量你的数据质量，请确保查看[pyspark-testframework](https://github.com/woonstadrotterdam/pyspark-testframework)。其最重要的功能在本篇文章中列出，但要查看所有功能和运作方式，请查看其[GitHub 页面](https://github.com/woonstadrotterdam/pyspark-testframework)。我们仍在积极开发新功能，当然，你非常欢迎加入开源项目并与我们一起开发新功能！

如果你认为这篇文章很有趣，请务必阅读我的其他相关文章！

> [**如何更高效地存储历史数据**](https://towardsdatascience.com/how-to-store-historical-data-much-more-efficiently-78b0f2c8c811)
> 
> [**如何在 2024 年为数据科学设置您的 Macbook**](https://medium.com/@tomergabay/how-to-setup-your-macbook-for-data-science-in-2024-43903ac40d4a)
