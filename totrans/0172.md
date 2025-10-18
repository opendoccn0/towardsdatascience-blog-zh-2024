# BigQuery 方法用于重新创建 Pandas 的顶级 EDA 函数

> 原文：[`towardsdatascience.com/bigquery-methods-for-re-creating-pandas-top-eda-functions-487d3f1abe07`](https://towardsdatascience.com/bigquery-methods-for-re-creating-pandas-top-eda-functions-487d3f1abe07)

![使用 DALL-E 创建的图像](img/289c38e0b23ad5493173313fb76ff8cd.png)

使用 DALL-E 创建的图像

从 BigQuery/SQL 转向 Python 可以非常开眼界，尤其是在数据分析的背景下。我经常发现自己在大数据分析 SQL 中编写大量的查询来操作和分析数据。它是一种强大的语言，但它可能会变得相当复杂。

现在，当我转向 Python 时，我对某些任务的简化程度感到惊讶。Python 的库，如 pandas，允许你执行在 SQL 中可能很繁琐的数据操作和分析。

我发现了一些 Pandas 函数，如 **DESCRIBE**、**CORR** 和 **ISNULL().SUM()** 非常有用，并希望它们能在 BigQuery 中使用。这促使我探索 pandas 中的其他酷炫 EDA 函数，并激发了我写这篇文章的灵感。在这里，我分享了我为匹配一些最佳的 pandas EDA 函数而在 BigQuery 中找到的方法和代码。

让我们开始吧！

### 在本文中，我们将探讨以下 13 个函数：

1.  Head / Tail

1.  Columns

1.  Dtypes

1.  Nunique

1.  Unique

1.  ISNA / ISNULL()

1.  ISNULL().SUM()

1.  DropNA

1.  Shape

1.  Corr

1.  Nlargest

1.  Sample

1.  Describe

> 在本文中，我们将围绕流行的 mtcars 数据集进行操作。mtcars 数据集是 R 中公开可用的内置数据集。它包含了 1974 年《汽车趋势》美国杂志中 32 辆汽车的 11 个特征。

![我的图片，从 R Studio 截图](img/9b988342003f3f9a74d9a93ca6a99387.png)

我的图片，从 R Studio 截图

* * *

![Panda Icon Source - Flaticon (链接)](img/58e8b70e2468acf9aebfe844c417eed0.png)

Panda Icon Source – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

当你第一次查看一个数据集时，将“头部”和“尾部”视为一本书的前后封面。‘头部’显示给你的是开篇的几页，而‘尾部’则是结尾的几页，让你快速浏览你的数据集。这有助于你了解你正在处理的数据类型。

![](img/8cf56d02a2b06d4609cad92cd16768bd.png)

### 使用 BigQuery UI

在 BigQuery 中，实现这一点非常简单，不需要任何代码。你只需要打开你感兴趣的数据表，并导航到“**预览**”选项卡。正如其名所示，此选项卡允许你预览**整个数据集**——而不仅仅是前几行或最后几行。

![](img/cbce206529ec89a1ad1e26ee0a61c2ae.png)

### 使用查询

虽然用户界面是首选方法，但为了全面了解，让我们讨论如何在 BigQuery 中查询数据集的开始（“头部”）和结束（“尾部”）。

获取数据集的“头部”仍然很简单：你只需使用 `LIMIT` 子句来指定你想要返回的行数。

### HEAD

```py
SELECT * FROM medium_examples.mtcars LIMIT 5
```

![图片](img/4b545b7f6a9861ae6a2e8d1ad73909a4.png)

记住，在 BigQuery 中，当你使用上述查询时，会扫描整个表来检索仅这 5 行。因此，你将因处理整个表而付费，而不仅仅是你所看到的部分。**这就是为什么通过 UI 预览表更受欢迎的原因。**

另一方面，访问数据集的“尾部”要复杂一些，需要使用窗口函数。

### TAIL

在传统数据库中，行可能以固定顺序存储，允许直接访问行号。然而，BigQuery 的分布式架构不保证存储数据的顺序，除非查询中指定。这意味着访问数据集的最后几行，或获取“尾部”，比简单地查看前几行要复杂，因为没有内在的行号可用。

为了解决这个问题，你可以使用 `ROW_NUMBER()` 窗口函数为每个条目创建一个行号。通过根据这个新创建的列对结果进行排序并应用 `LIMIT` 子句，你可以指定从数据集末尾检索的确切行数。

```py
SELECT 
    row_number() over () as row_number_function, 
    * 
FROM 
    medium_examples.mtcars 
ORDER BY
    row_number_function DESC
LIMIT 5
```

![图片](img/8dc0064a1150a0fc06e91721a85d4543.png)

* * *

![熊猫图标来源 – Flaticon (链接)](img/1af5edb55c047a0886dc1e4334e75568.png)

熊猫图标来源 – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

`columns` 会为你列出数据集中所有的列名 *(实际上并不那么令人惊讶)*。这是一个简单的方法来查看数据框中存在的所有字段。

![图片](img/2b8c542c5523ad52a0953965d8d36a71.png)

### 使用 BigQuery UI

在 BigQuery 中，查看数据集中可用的列非常简单，并且可以直接通过 UI 完成。当你通过探索面板在 BigQuery 中打开一个表时，表的“模式”视图会弹出。

这个视图方便地列出了数据集中的所有字段，并为每个字段提供了一些额外的信息，例如数据类型。这个功能使得在不运行任何查询的情况下理解数据集的结构和细节变得容易。

![图片](img/fdd2531ac514900feb2babe7af84f13e.png)

### 使用查询

如果你的目标是识别表中的列而不使用 UI，你可以在 BigQuery 中使用 `INFORMATION_SCHEMA.COLUMNS` 视图。

下面的查询示例可以很容易地为此目的进行修改。只需将 `'medium_examples'` 替换为你的数据集名称，并将 `'table_name = 'mtcars'` 更改为你的表名称。

如果你希望查看特定数据集中每个表的列详细信息，你可以完全删除 `WHERE` 子句。

> [文档链接](https://cloud.google.com/bigquery/docs/information-schema-columns)

```py
 SELECT
    table_schema,
    table_name,
    column_name,
    ordinal_position,
    data_type,
    is_nullable
  FROM
    medium_examples.INFORMATION_SCHEMA.COLUMNS
  WHERE
    table_name = 'mtcars';
```

![图片](img/c85a9851edd172cb631293edd96602f4.png)

* * *

![熊猫图标来源 – Flaticon (链接)](img/b1fd505bf62dc2bd70649c8456b44994.png)

熊猫图标来源 – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

DTYPES 列出了数据框中的列，并告诉你一列是否包含整数、浮点数、字符串或其他内容。

![图片](img/18ac1724c1fbd501d01fb75e0ec2014a.png)

回到上面的部分，用户界面为你提供了表中所有字段和数据类型的列表。这里不需要代码！

在上面的截图中，我们可以看到第一个字段在 Pandas 中被识别为`对象`数据类型，而 BigQuery（下面）将此字段分类为`STRING`数据类型。

![图片](img/69b5dd283f32b9efcf9d39927be31735.png)

在 Pandas 中，包含文本、混合类型（文本和数字或其他），包括空值的列被标记为`object`，这是一个用于各种内容的通用数据类型。

BigQuery 通常将基于文本的列分类为`STRING`，然而，就像 Pandas 一样，如果一个字段包含多种数据类型，整个列将存储为`STRING`数据类型。

当将 CSV 上传到 BigQuery 以创建新表时，你可以手动定义字段名称和数据类型，或者使用自动检测，这通常表现良好，这就是我在创建本文的 mtcars 表时使用的。

***

![熊猫图标来源 – Flaticon (链接)](img/9669b6803a3c58ed0757d54f70b6bb0f.png)

熊猫图标来源 – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

`nunique`计算唯一值的数量，可以提供关于数据多样性的见解。这对于了解每列中的信息差异很有用。

![图片](img/c17435ec13285c65fb1f9d183d4c42bf.png)

你可以通过在 BigQuery 中对每个要检查的字段使用 COUNT(DISTINCT <>) 来达到类似的结果。然而，输出是水平显示的，在我看来并不像 Pandas 的输出那样整洁。

```py
SELECT
  COUNT(DISTINCT vehicle) AS vehicle,
  COUNT(DISTINCT mpg) AS mpg,
  COUNT(DISTINCT cyl) AS cyl,
  COUNT(DISTINCT disp) AS disp,
  COUNT(DISTINCT hp) AS hp,
  COUNT(DISTINCT drat) AS drat,
  COUNT(DISTINCT wt) AS wt,
  COUNT(DISTINCT qsec) AS qsec,
  COUNT(DISTINCT vs) AS vs,
  COUNT(DISTINCT am) AS am,
  COUNT(DISTINCT gear) AS gear,
  COUNT(DISTINCT carb) AS carb
FROM
  `spreadsheep-20220603.medium_examples.mtcars`
```

![图片](img/e2a3dda903e32005c33822ffcd7f62a0.png)

要达到类似的布局但需要更多努力，你可以在查询中使用`UNPIVOT`子句。

```py
SELECT
    field,
    total_unique
FROM
    (
    SELECT
      COUNT(DISTINCT vehicle) AS vehicle,
      COUNT(DISTINCT mpg) AS mpg,
      COUNT(DISTINCT cyl) AS cyl,
      COUNT(DISTINCT disp) AS disp,
      COUNT(DISTINCT hp) AS hp,
      COUNT(DISTINCT drat) AS drat,
      COUNT(DISTINCT wt) AS wt,
      COUNT(DISTINCT qsec) AS qsec,
      COUNT(DISTINCT vs) AS vs,
      COUNT(DISTINCT am) AS am,
      COUNT(DISTINCT gear) AS gear,
      COUNT(DISTINCT carb) AS carb
    FROM
      `spreadsheep-20220603.medium_examples.mtcars`
    )
UNPIVOT(total_unique FOR field IN (vehicle, mpg, cyl, disp, hp, drat, wt, qsec, vs, am, gear, carb))
```

首先，查询计算了`medium_examples.mtcars`表中多个字段的不同值的数量。然后，借助`UNPIVOT`，它将这些计数从单独的列转换为行。这意味着你最终会得到一个整洁的两列结果（就像 Pandas 一样）。

一列，命名为`field`，显示了原始字段的名称，另一列，称为`total_unique`，显示了这些字段中每个字段的唯一条目数量。

![图片](img/3ba5ddd50cfc656f9a1e711e414bfc31.png)

***

### 接下来更进一步

要更进一步，考虑使用存储过程在 BigQuery 中创建类似函数的能力。这种方法允许你仅用一行代码（就像 Pandas 一样）轻松生成唯一值的摘要。

![图片](img/1284284d99e7d5e54419f5b57e85902f.png)

如果你喜欢这个想法并想在项目中使用它，只需使用我下面给出的代码。确保更改代码顶部说保存此过程的位置的部分。

此方法使用过程式语言动态构建和执行查询。

```py
CREATE OR REPLACE PROCEDURE medium_examples.pandas_nunique(FULL_TABLE_ID STRING)
BEGIN

DECLARE COLUMN_NAMES ARRAY<STRING>;
DECLARE QUERY STRING DEFAULT '';
DECLARE START INT64 DEFAULT 0;
DECLARE PROJECT_DATASET, TABLEID STRING;

SET PROJECT_DATASET = SPLIT(FULL_TABLE_ID, ".")[0] || "." || SPLIT(FULL_TABLE_ID, ".")[1];
SET TABLEID = SPLIT(FULL_TABLE_ID, ".")[2];

EXECUTE IMMEDIATE
(
  "SELECT array_agg(column_name) as column_names FROM " || PROJECT_DATASET || ".INFORMATION_SCHEMA.COLUMNS WHERE table_name = '" || TABLEID || "'"
) INTO COLUMN_NAMES
;

SET QUERY = "SELECT n";

LOOP

  IF 
      START > ARRAY_LENGTH(COLUMN_NAMES) - 1 THEN LEAVE;
  ELSE
      SET QUERY = QUERY || "COUNT(DISTINCT " || COLUMN_NAMES[START] || ") AS " || COLUMN_NAMES[START] || ", n";
  END IF;

  SET START = START + 1;

  END LOOP;

SET QUERY = "SELECT field, total_unique FROM (" || QUERY || "FROM " || PROJECT_DATASET || "." || TABLEID || ") UNPIVOT(total_unique FOR field IN (" || array_to_string(COLUMN_NAMES, ", ") ||"))";

EXECUTE IMMEDIATE
(
  QUERY
);
END;
```

***

![熊猫图标来源 - Flaticon (链接)](img/d9b7304b559b8b33a2148e08be491822.png)

熊猫图标来源 – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

上面的部分涵盖了 `NUNIQUE`，它帮助我们了解每个字段中唯一值的数量。如果我们也对那些字段中存在的特定唯一值感兴趣，`UNIQUE` 函数就派上用场了。它揭示了列中的每个不同值，这对于探索分类数据以查看存在的类别或选项的多样性特别有用。

![图片](img/f8400062ee61b2b24bbf0750184f04ad.png)

在 BigQuery 中生成类似的输出很简单。我将分享两种方法。首先，要获取字段中的所有唯一值，你可以使用 `GROUP BY` 子句或 `DISTINCT` 关键字。

![图片](img/2c9cc43047974f68b09f0505da785f8d.png)![图片](img/3d725214d395275181bf16008f720084.png)

其次，如果你想要复制 pandas 提供的数组输出，你可以在 BigQuery 中使用 `ARRAY_AGG` 函数。然而，请注意，如果字段中包含任何空值，`ARRAY_AGG` 将会导致错误。

![图片](img/e0f9e351cb69468d933f91d79da53d08.png)

为了避免这个问题，你有几个选择：你可以选择明确排除聚合中的空值，或者将空值转换为字符串值，如下所示。

![图片](img/84825a46d505d284f47a3baf946000b4.png)![图片](img/4b41b038d21052f44f89570dd5ac5aa3.png)

***

![熊猫图标来源 - Flaticon (链接)](img/d68ef3b7f062dd304e58906c93e237e1.png)

熊猫图标来源 – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

检查缺失值是数据清洗的关键步骤，`isna` 突出了这些差距的位置，这有助于你在深入分析之前探索并决定如何处理这些差距。

![图片](img/2e9170f9911c4b558879f203f33d8c0f.png)

要达到这个输出，你可以在每个字段后添加 IS NULL，它对于空值返回 `true`，否则返回 `false`。

```py
SELECT
    mpg IS NULL AS mpg,
    vehicle IS NULL AS vehicle,
    cyl IS NULL AS cyl,
    disp IS NULL AS disp,
    hp IS NULL AS hp,
    drat IS NULL AS drat,
    wt IS NULL AS wt,
    qsec IS NULL AS qsec,
    vs IS NULL AS vs,
    am IS NULL AS am,
    gear IS NULL AS gear,
    carb IS NULL AS carb
FROM
    medium_examples.mtcars
```

![图片](img/b435438091f9e426a7473732b233fc1e.png)

在这个数据集中没有值，所以这里没有东西可看！

***

![熊猫图标来源 - Flaticon (链接)](img/d275300503743d59e07ce49d63503ebb.png)

熊猫图标来源 – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

在发现缺失值的基础上，`isnull().sum()`通过计数进一步推进。此函数会告诉你每个列中缺失了多少数据项，帮助你量化问题的严重程度。

![](img/c362445bf7f001312a6dfd0df797e7a2.png)

要实现所需的输出，可以采用与`ISNA`类似的方法。除了我们将将其构建到 IF 语句中，以便我们可以用`1`替换`TRUE`，用`0`替换`FALSE`。要获取总数，只需将每个条件用`SUM()`函数包装起来。

```py
SELECT
    SUM(IF(mpg IS NULL, 1, 0)) AS mpg,
    SUM(IF(vehicle IS NULL, 1, 0)) AS vehicle,
    SUM(IF(cyl IS NULL, 1, 0)) AS cyl,
    SUM(IF(disp IS NULL, 1, 0)) AS disp,
    SUM(IF(hp IS NULL, 1, 0)) AS hp,
    SUM(IF(drat IS NULL, 1, 0)) AS drat,
    SUM(IF(wt IS NULL, 1, 0)) AS wt,
    SUM(IF(qsec IS NULL, 1, 0)) AS qsec,
    SUM(IF(vs IS NULL, 1, 0)) AS vs,
    SUM(IF(am IS NULL, 1, 0)) AS am,
    SUM(IF(gear IS NULL, 1, 0)) AS gear,
    SUM(IF(carb IS NULL, 1, 0)) AS carb
FROM
    `spreadsheep-20220603.medium_examples.mtcars`
```

然而，这种方法与`NUNIQUE`有相同的缺点：输出是横向的，这不如 pandas 提供的垂直格式用户友好。

但幸运的是，我们可以轻松地适应我们为`NUNIQUE`创建的自定义存储过程。

通过将聚合修改为计算 NULL 而不是唯一值，我们实现了所需的输出。更新的代码如下所示。

```py
CREATE OR REPLACE PROCEDURE medium_examples.pandas_isnull_sum(FULL_TABLE_ID STRING)
BEGIN

DECLARE COLUMN_NAMES ARRAY<STRING>;
DECLARE QUERY STRING DEFAULT '';
DECLARE START INT64 DEFAULT 0;
DECLARE PROJECT_DATASET, TABLEID STRING;

SET PROJECT_DATASET = SPLIT(FULL_TABLE_ID, ".")[0] || "." || SPLIT(FULL_TABLE_ID, ".")[1];
SET TABLEID = SPLIT(FULL_TABLE_ID, ".")[2];

EXECUTE IMMEDIATE
(
  "SELECT array_agg(column_name) as column_names FROM " || PROJECT_DATASET || ".INFORMATION_SCHEMA.COLUMNS WHERE table_name = '" || TABLEID || "'"
) INTO COLUMN_NAMES
;

SET QUERY = "SELECT n";

LOOP

  IF 
      START > ARRAY_LENGTH(COLUMN_NAMES) - 1 THEN LEAVE;
  ELSE
      SET QUERY = QUERY || "SUM(IF( " || COLUMN_NAMES[START] || " is null, 1, 0)) AS " || COLUMN_NAMES[START] || ", n";
  END IF;

  SET START = START + 1;

  END LOOP;

SET QUERY = "SELECT field, total_unique FROM (" || QUERY || "FROM " || PROJECT_DATASET || "." || TABLEID || ") UNPIVOT(total_unique FOR field IN (" || array_to_string(COLUMN_NAMES, ", ") ||"))";

EXECUTE IMMEDIATE
(
  QUERY
);
END;
```

![](img/19596af1b92a6b8a296d30ef43ac8acf.png)

* * *

![熊猫图标来源 - Flaticon (链接)](img/da4e47b0eef9e5169fdc5b7212d50dc6.png)

Panda Icon Source – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

在上述部分中，我们探讨了如何识别和计数 null 值。自然地，下一步可能涉及删除包含**任何**null 值的行，以反映 Pandas 中的数据清理实践。

![](img/13741609b675cc1de83b15523b0b8c59.png)

在 Pandas 中，通常会在 DataFrame 中操作数据的副本，而保留原始数据不变。同样，在 BigQuery 中，你可能会选择使用公用表表达式（CTE）作为临时工作区。

在这个 CTE 中，你可以排除包含任何 null 值的所有行，创建一个“更干净”的表，以便后续查询，类似于使用 Pandas 的`dropna`函数来覆盖你的临时数据框。

```py
WITH mtcars_nulls_removed as 
(
    SELECT
        *
    FROM
        `spreadsheep-20220603.medium_examples.mtcars`
    WHERE
        vehicle || mpg || cyl || disp || hp ||
        drat || wt || qsec || vs || am || gear || carb is not null
)

SELECT
    COUNT(*) as total_remaining_rows
FROM
    mtcars_nulls_removed
```

![](img/ac2b83100aa852a2d039b8d81af890c1.png)

与其逐个检查**WHERE**子句中的每个字段是否为 null，不如采用更**简化**的方法，即使用双竖线(`||`)连接所有字段，然后检查连接后的字符串是否为 null。

> *注意，如果你更喜欢，可以使用 concat 函数而不是双竖线*

在 BigQuery 中，如果连接中的任何字段为 null，则整个结果被视为 null。我们可以利用此行为，如下所示。

```py
WITH NULL_TEST AS(
  SELECT
  "Chris" as first_name, 
  "Packet" as last_name, 
  null as age, 
  "Teacher" as occupation
)

SELECT
    *, 
    first_name || last_name || age || occupation as concat_test
FROM
    NULL_TEST
```

![](img/76c01ac31beb43859dd4b2f00c8a02cb.png)

* * *

![熊猫图标来源 - Flaticon (链接)](img/740897ccc27785bcbb3f4db63ffb137c.png)

Panda Icon Source – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

要了解你的数据集的大小，`shape`会告诉你它包含的行数和列数。这给你数据量和大致结构的感觉。

![](img/23ff90436cbf2568fd8f42267d0a1230.png)

### 使用 BigQuery UI

要快速了解您的表，包括列数和总行数，您不需要运行任何查询。只需在 UI 中打开表，即可查看其架构。如果您对计数列不感兴趣，只需点击顶部的复选框选择所有列，计数就会显示出来。

![图片](img/076ba681d87d2c3c1b7eec350b4b712f.png)

对于总行数，请转到“**详细信息**”选项卡，在那里您将在“**存储信息**”部分下找到此信息。BigQuery 中的 UI 非常有用，因为它允许您在不进行任何编码的情况下获得数据的概览。

![图片](img/8fd35086dd8723a862d7a3e828afb830.png)

* * *

![熊猫图标来源 - Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))]

Panda Icon Source – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

现在，如果您想知道数据集中不同的数值列之间是如何相互关联的，`corr` 函数就派上用场了。此函数计算相关系数，帮助您了解成对列之间是否存在正或负关系。

如果您在 Kaggle 上花费了几分钟，您会在 EDA 阶段经常看到这一点，因为它运行起来非常简单，为洞察力和吸引人的热图铺平了道路。

![图片](img/4dbfaf0e8e391fdc3820d882d02c135e.png)

在 BigQuery 中，没有直接的方法来达到相同的结果。我的解决方案使用过程式语言，虽然复杂，但可以保存为存储过程。这允许在单行中执行整个过程，如下所示。

![图片](img/ea749625bf80b0a38092df3be338e967.png)

```py
CREATE OR REPLACE PROCEDURE medium_examples.pandas_corr(FULL_TABLE_ID STRING)
BEGIN

DECLARE COLUMN_NAMES ARRAY<STRING>;
DECLARE QUERY STRING DEFAULT '';
DECLARE OUTER_LOOP, INNER_LOOP INT64 DEFAULT 0;
DECLARE PROJECT_DATASET, TABLEID STRING;
SET PROJECT_DATASET = SPLIT(FULL_TABLE_ID, ".")[0] || "." || SPLIT(FULL_TABLE_ID, ".")[1];
SET TABLEID = SPLIT(FULL_TABLE_ID, ".")[2];
EXECUTE IMMEDIATE
(
"SELECT array_agg(column_name) as column_names FROM " || PROJECT_DATASET || ".INFORMATION_SCHEMA.COLUMNS WHERE table_name = '" || TABLEID || "' AND data_type IN ('INT64','FLOAT64','NUMERIC')"
) INTO COLUMN_NAMES
;
LOOP
    IF 
        OUTER_LOOP > ARRAY_LENGTH(COLUMN_NAMES) - 1 THEN LEAVE;
    ELSE
        SET QUERY = QUERY || "SELECT " || OUTER_LOOP || " as row_number, '" || COLUMN_NAMES[OUTER_LOOP] || "' as field, n";
        LOOP
            IF
                INNER_LOOP > ARRAY_LENGTH(COLUMN_NAMES) - 1 THEN LEAVE;
            ELSE
                SET QUERY = QUERY || "CORR("|| COLUMN_NAMES[OUTER_LOOP] || ", " || COLUMN_NAMES[INNER_LOOP] || ") as " || COLUMN_NAMES[INNER_LOOP] || ", n";
            END IF;
            SET INNER_LOOP = INNER_LOOP + 1;
        END LOOP;
        SET INNER_LOOP = 0;
        IF
            OUTER_LOOP < ARRAY_LENGTH(COLUMN_NAMES) - 1 THEN SET QUERY = QUERY || "FROM `" || PROJECT_DATASET || "." || TABLEID || "`nn UNION ALL nn";
        ELSE 
            SET QUERY = QUERY || "FROM `" || PROJECT_DATASET || "." || TABLEID || "`";
        END IF;
    END IF;
    SET OUTER_LOOP = OUTER_LOOP + 1;
END LOOP;
SELECT QUERY;
EXECUTE IMMEDIATE(QUERY || " ORDER BY row_number");
END;
```

1.  **初始化：** 程序 `medium_examples.pandas_corr` 接收一个表 ID 作为输入（`FULL_TABLE_ID`）。它初始化列名变量、查询字符串、循环计数器（外循环和内循环）、用于存储项目和数据集以及表 ID 的字符串。

1.  **列名检索：** 执行一个动态查询，从指定的架构中的表检索列名，过滤以仅包括数据类型为 `INT64`、`FLOAT64` 或 `NUMERIC` 的列。列名存储在 `COLUMN_NAMES` 数组中。

1.  **查询构建 - 外循环：** 开始一个外循环，遍历 `COLUMN_NAMES` 中的每个列名。对于每个列，它将当前列名和行号添加到 `QUERY` 字符串中，初始化一个新的选择语句。

1.  **查询构建 - 内循环：** 在外循环的每次迭代中，都有一个内循环，它也会遍历所有列名。在这个循环中，它将外循环中的当前列和内循环中的每个列之间的相关计算（`CORR()`）添加进去。这个过程构建了查询的一部分，用于计算成对列之间的相关性。

1.  **最终查询执行：**通过嵌套循环构建整个查询后，程序通过显示构建的查询以供审查并执行来结束。执行查询计算并返回提供的表中所有适合列的相关列的相关矩阵。

* * *

![熊猫图标来源 - Flaticon (链接)](img/d516298217def638ee05c47f1d117b99.png)

熊猫图标来源 – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

是否需要快速找出数据集中的顶尖表现者或最高值？`nlargest`正是为此而设计的。它就像为您的数据提供了一个排行榜，显示指定列中的前‘n’个值。

![图片](img/720f48cf7b89db90391b141c1d1c0713.png)

要在 BigQuery 中实现此输出，您只需指定`ORDER BY`和`LIMIT`子句。例如，在下面的示例中，我们按`hp`降序排序我们的结果（注意默认情况下排序顺序为升序）并限制输出为前 5 行。

```py
SELECT
  *
FROM
  medium_examples.mtcars
ORDER BY
  hp desc
LIMIT 5
```

此方法有效地确定了以马力为标准的顶尖 5 辆车，或者至少是其中 5 辆，考虑到可能会有并列情况。

![图片](img/db801755afb6d3a2f80f045cba769524.png)

### 进一步探讨

为了处理并列情况，更公平的方法是使用`RANK()`窗口函数，如下例所示。此函数与`QUALIFY`子句一起使用，以限制结果仅限于排名为 5 或更低的行。

```py
SELECT
  *,
  rank() over (order by hp desc) as ranking
FROM
  medium_examples.mtcars
QUALIFY
  ranking <= 5
ORDER BY
  hp desc
```

![图片](img/4370003c6d3d6bb8c3c2f8a8f15b2c9a.png)

使用此方法，结果包括相同的顶部 5 行，突出显示有两辆车并列第三名。当处理涉及 5 行以上的前 5 名排名（包括并列）的数据集时，这种方法很有益。

在这种情况下，显示所有相关的行，为分析提供更清晰的视图，如下面的气缸（cyl）示例所示。

![图片](img/e4730accf1a79316c270e73217187286.png)

因此，在本例中，排除了下一个最高气缸数的车辆，例如 6 缸。

然而，如果您希望包含下一个不同的值，可以使用`DENSE_RANK()`代替，这将包括前 5 个不同的值。

> [排名文档在此](https://cloud.google.com/bigquery/docs/reference/standard-sql/numbering_functions#rank)

* * *

![熊猫图标来源 - Flaticon (链接)](img/22f74a756468000985dfc0eb1871991f.png)

熊猫图标来源 – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

有时，您不需要查看整个数据集就能对正在发生的事情有一个很好的了解。`sample`随机选择指定数量的行，为您提供数据的快速、代表性的快照。此功能在启动统计时也很有用。

![图片](img/0960b79766ad4212ba4840da3ba9884f.png)

BigQuery 的`TABLESAMPLE`功能允许你采样表的一部分，但它最适合大小为几 GB 的表。这是因为 BigQuery 通常将较大的表（超过 1GB）分成块，而`TABLESAMPLE`在这些块上操作。

在实践中，尝试在非常小的表上使用`TABLESAMPLE`，例如我的“mtcars”表，可能不会有效。在这种情况下，你可能最终会得到所有行，因为表太小，无法分成多个块进行采样。

```py
SELECT
  *
FROM
  medium_examples.mtcars TABLESAMPLE SYSTEM (10 PERCENT)
```

![](img/9e28256aa3161deedd87718e65d03b88.png)

如果`TABLESAMPLE`不适合你的需求，你可以使用`RAND()`函数随机排序你的数据，然后使用`LIMIT`指定样本大小。

然而，这种方法会导致 BigQuery 扫描整个表，与`TABLESAMPLE`相比，成本更高。当`TABLESAMPLE`不适用且你正在处理小型、成本效益高的表时，使用这种方法。

> [文档链接](https://cloud.google.com/bigquery/docs/table-sampling)

```py
SELECT
  *
FROM
  medium_examples.mtcars
ORDER BY 
  RAND()
LIMIT 
  10
```

![](img/c84dd6837ae9c5229b82732e560807d2.png)

* * *

![熊猫图标来源 - Flaticon (链接)](img/e365b93e91d4d7cbd9fd2541b4c2a002.png)

熊猫图标来源 – Flaticon ([链接](https://www.flaticon.com/free-icon/panda-bear_5039189?term=panda&page=1&position=65&origin=search&related_id=5039189))

Pandas 中的`describe`函数很棒，因为它可以快速显示你数据每个部分的重要统计信息。

我希望 BigQuery 有类似的功能。所以，我制作了自己的版本！这需要一些使用大量循环和‘if’语句的工作，但现在存储过程可以提供与 Pandas 类似的整洁摘要。

```py
CREATE OR REPLACE PROCEDURE `medium_examples.pandas_describe`(FULL_TABLE_ID STRING)
BEGIN

DECLARE COLUMN_DETAILS ARRAY<STRUCT<name STRING, METRIC STRING>>;
DECLARE QUERY, PROJECT_DATASET, TABLEID STRING DEFAULT '';
DECLARE ROW_NUMBER_COUNTER, INNER_LOOP INT64 DEFAULT 0;

SET PROJECT_DATASET = SPLIT(FULL_TABLE_ID, ".")[0] || "." || SPLIT(FULL_TABLE_ID, ".")[1];
SET TABLEID = SPLIT(FULL_TABLE_ID, ".")[2];

EXECUTE IMMEDIATE
(
  "SELECT ARRAY_AGG(STRUCT(column_name, data_type)) as COLUMN_DETAILS FROM " || PROJECT_DATASET || ".INFORMATION_SCHEMA.COLUMNS WHERE table_name = '" || TABLEID || "' and data_type IN ('STRING', 'INT64', 'FLOAT64')"
) INTO COLUMN_DETAILS;

FOR METRIC IN (SELECT METRICS FROM UNNEST(['COUNT', 'UNIQUE', 'TOP', 'FREQ', 'MEAN', 'STD', 'MIN', '25%', '50%', '75%', 'MAX']) AS METRICS) DO
    IF
        METRIC.METRICS IN ('25%', '50%', '75%') THEN SET QUERY = QUERY || "SELECT DISTINCT nCAST('" || ROW_NUMBER_COUNTER || "' AS INT64) AS ROW_NUMBER, n'" || METRIC.METRICS || "' AS METRIC, n";
    ELSE
        SET QUERY = QUERY || "SELECT nCAST('" || ROW_NUMBER_COUNTER || "' AS INT64) AS ROW_NUMBER, n'" || METRIC.METRICS || "' AS METRIC, n";
    END IF;
    LOOP

        IF 
            INNER_LOOP > ARRAY_LENGTH(COLUMN_DETAILS) - 1 THEN LEAVE;
        ELSEIF 
            METRIC.METRICS = 'COUNT' THEN SET QUERY = QUERY || "CAST(COUNTIF(" || COLUMN_DETAILS[INNER_LOOP].name || " is not null) AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        ELSEIF 
            METRIC.METRICS = 'UNIQUE' THEN SET QUERY = QUERY || "CAST(COUNT(DISTINCT " || COLUMN_DETAILS[INNER_LOOP].name || ") AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        ELSEIF 
            METRIC.METRICS = 'TOP' THEN SET QUERY = QUERY || "CAST(APPROX_TOP_COUNT(" || COLUMN_DETAILS[INNER_LOOP].name || ", 1)[0].value AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        ELSEIF 
            METRIC.METRICS = 'FREQ' THEN SET QUERY = QUERY || "CAST(APPROX_TOP_COUNT(" || COLUMN_DETAILS[INNER_LOOP].name || ", 1)[0].count AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        ELSEIF 
            METRIC.METRICS = 'MEAN' AND COLUMN_DETAILS[INNER_LOOP].METRIC != 'STRING' THEN SET QUERY = QUERY || "CAST(AVG(" || COLUMN_DETAILS[INNER_LOOP].name || ") AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";
        ELSEIF 
            METRIC.METRICS = 'MEAN' AND COLUMN_DETAILS[INNER_LOOP].METRIC = 'STRING' THEN SET QUERY = QUERY || "'NaN' AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        ELSEIF 
            METRIC.METRICS = 'STD' AND COLUMN_DETAILS[INNER_LOOP].METRIC != 'STRING' THEN SET QUERY = QUERY || "CAST(STDDEV(" || COLUMN_DETAILS[INNER_LOOP].name || ") AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";
        ELSEIF 
            METRIC.METRICS = 'STD'   AND COLUMN_DETAILS[INNER_LOOP].METRIC = 'STRING' THEN SET QUERY = QUERY || "'NaN' AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        ELSEIF 
            METRIC.METRICS = 'MIN' AND COLUMN_DETAILS[INNER_LOOP].METRIC != 'STRING' THEN SET QUERY = QUERY || "CAST(MIN(" || COLUMN_DETAILS[INNER_LOOP].name || ") AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";
        ELSEIF 
            METRIC.METRICS = 'MIN' AND COLUMN_DETAILS[INNER_LOOP].METRIC = 'STRING' THEN SET QUERY = QUERY || "'NaN' AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        ELSEIF 
            METRIC.METRICS = '25%' AND COLUMN_DETAILS[INNER_LOOP].METRIC != 'STRING' THEN SET QUERY = QUERY || "CAST(PERCENTILE_CONT(" || COLUMN_DETAILS[INNER_LOOP].name || ", 0.25) over() AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";
        ELSEIF 
            METRIC.METRICS = '25%' AND COLUMN_DETAILS[INNER_LOOP].METRIC = 'STRING' THEN SET QUERY = QUERY || "'NaN' AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        ELSEIF 
            METRIC.METRICS = '50%' AND COLUMN_DETAILS[INNER_LOOP].METRIC != 'STRING' THEN SET QUERY = QUERY || "CAST(PERCENTILE_CONT(" || COLUMN_DETAILS[INNER_LOOP].name || ", 0.5) over() AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";
        ELSEIF 
            METRIC.METRICS = '50%' AND COLUMN_DETAILS[INNER_LOOP].METRIC = 'STRING' THEN SET QUERY = QUERY || "'NaN' AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        ELSEIF 
            METRIC.METRICS = '75%' AND COLUMN_DETAILS[INNER_LOOP].METRIC != 'STRING' THEN SET QUERY = QUERY || "CAST(PERCENTILE_CONT(" || COLUMN_DETAILS[INNER_LOOP].name || ", 0.75) over() AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";
        ELSEIF 
            METRIC.METRICS = '75%' AND COLUMN_DETAILS[INNER_LOOP].METRIC = 'STRING' THEN SET QUERY = QUERY || "'NaN' AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        ELSEIF 
            METRIC.METRICS = 'MAX' AND COLUMN_DETAILS[INNER_LOOP].METRIC != 'STRING' THEN SET QUERY = QUERY || "CAST(MAX(" || COLUMN_DETAILS[INNER_LOOP].name || ") AS STRING) AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";
        ELSEIF 
            METRIC.METRICS = 'MAX' AND COLUMN_DETAILS[INNER_LOOP].METRIC = 'STRING' THEN SET QUERY = QUERY || "'NaN' AS " || COLUMN_DETAILS[INNER_LOOP].name || ", n";

        END IF;

        SET INNER_LOOP = INNER_LOOP + 1;

    END LOOP;
    SET INNER_LOOP = 0;

    SET QUERY = QUERY || "FROM `" || PROJECT_DATASET || "." || TABLEID || "`";
    IF METRIC.METRICS != 'MAX' THEN SET QUERY = QUERY || "nnUNION ALLnn";
    END IF;
    SET ROW_NUMBER_COUNTER = ROW_NUMBER_COUNTER + 1;
END FOR;

SELECT QUERY;
EXECUTE IMMEDIATE(QUERY || " ORDER BY row_number");
END;
```

如下所示，我的存储过程生成的输出与 Pandas 的输出相匹配。然而，它还包括数值字段的非数值统计信息，而 Pandas 不会这样做，因为它将这些值列为‘NaN’（非数字）用于唯一值、最高值和频率值。

![](img/c5f157656735d9055bda7a75ee4a7045.png)![](img/251925f90d5a1313027c9d9a791292cd.png)

* * *

这篇文章就到这里。如果你有任何问题或挑战，请随时评论，我会尽快回答。

我经常为 BigQuery 和 Looker Studio 撰写文章。如果你感兴趣，可以考虑在这里的 Medium 上关注我，了解更多内容！

> ***所有图片，除非另有说明，均为作者所有。***

***保持优雅，朋友们！汤姆***
