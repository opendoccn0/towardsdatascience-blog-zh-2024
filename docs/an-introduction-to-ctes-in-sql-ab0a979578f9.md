# SQL 中的 CTE 简介

> 原文：[`towardsdatascience.com/an-introduction-to-ctes-in-sql-ab0a979578f9`](https://towardsdatascience.com/an-introduction-to-ctes-in-sql-ab0a979578f9)

在过去几个月里，我学习了编写清晰、可读和高效的 SQL 查询的重要性。它们对于从不同表中整合信息至关重要。

然而，从头开始编写复杂的查询可能很耗时，尤其是在你经常使用它们来分析数据时。为了满足这一需求，SQL 提供了一个强大的结构，称为公用表表达式（Common Table Expression）。

在这篇文章中，我将解释什么是公用表表达式，为什么它有用，并通过示例展示其应用。让我们开始吧！

* * *

**目录：**

+   **什么是公用表表达式（Common Table Expression）？**

+   **设置 DBeaver 和数据库**

+   **CTE 的三个简单示例**

* * *

**什么是公用表表达式（Common Table Expression）？**

公用表表达式（Common Table Expression，简称 CTE）是一个临时结果集，它简化了复杂的查询，使它们更易于阅读和维护。它通过将复杂查询分解成更小、更易于管理的部分来实现，本质上是在顺序、模块化子查询的基础上构建。它不仅限于管理复杂的查询。它还可以作为视图的替代品，对表进行自引用，或用于递归。

要创建一个公用表表达式，关键字 WITH 后跟 CTE 的名称。在括号内，你指定定义 CTE 的 SQL 查询。之后，你可以通过指定查询的名称来选择整个结果集。

```py
WITH cte_name (
 QUERY
)
SELECT *
FROM cte_name
```

或者，也可能只从 CTE 中选择少数几列：

```py
WITH cte_name (
 QUERY
)
SELECT column1, column2
FROM cte_name
```

### 设置 DBeaver 和数据库

![作者提供的截图. 1) 下载 DBeaver](img/8112935da70762a32ae420a5570d3252.png)

作者提供的截图. 1) [下载 DBeaver](https://dbeaver.io/download/)

DBeaver 是一个免费的开源数据库管理系统，它支持存储在数据库中的关系数据。与其他数据库工具相比，其界面非常直观和简单。因此，我建议安装它。它可以在 Windows、Mac 和 Linux 上安装。

下载后，就到了创建数据库的时候了。对于这个教程，我决定创建合成数据来展示 CTE 的强大功能。这是通过要求 ChatGPT 创建它来实现的。

```py
Prompt: I want to create a database about sales of a fashion online company, 
zalando: create tables and insert rows using SQL. 
The goal of this database is to demonstrate the strenghts of SQL CTE. 
It should contain syntetic data that resemble real data between 2023 and 2024\. 
```

发送提示后，ChatGPT 设计了这个新数据库的结构以及应该包含的行。输出非常长，我将只展示一个 GIF 来让你了解你可以获得什么。

![作者提供的 GIF. 2) 使用 Chat-GPT 创建合成数据](img/e93599fce896bb8c1a427b1c01c516b5.png)

作者提供的 GIF. 2) 使用 Chat-GPT 创建合成数据

即使是一个非常小的数据库，结果也会令人惊讶！它创建了简单而有意义的相互关联的表格。

在此之后，我们最终可以在 DBeaver 中创建一个新的数据库。我们只需创建一个新的 SQLite 连接，这可以适用于轻量级和本地数据库。然后，我们点击“创建”按钮并选择我们想要存储数据库的路径。

![GIF 由作者提供。3) 使用 DBeaver 创建新连接](img/1d3a0cf63d8d32e153faa9f490df78d8.png)

GIF 由作者提供。3) 使用 DBeaver 创建新连接

在我们复制并执行 Chat-GPT 生成的 SQL 代码以创建表并在每个表中插入行之后。

新数据库由五个主要表组成：

+   客户

+   分类

+   产品

+   订单

+   订单详情

**示例 1：简单 CTE**

为了理解如何定义 CTE，让我们从一个简单的例子开始。假设我们想知道按年通过公司网站订购的客户数量。

```py
WITH NumberCustomerByYear AS (
   SELECT STRFTIME('%Y',c.join_date) AS Year, count(*) AS NumberCustomers
   FROM Customers c
   GROUP BY STRFTIME('%Y',c.join_date)

)

SELECT *
FROM NumberCustomerByYear
ORDER BY Year DESC;
```

这是输出结果：

```py
Year NumberCustomers
2024 5
2023 5
```

现在我们有了按年提取的客户数量，这是通过使用 SQLite 函数 STRFTIME 从列 c.joint_data 中提取的。我们更喜欢按年份降序显示客户数量，以便首先可视化最新的数据。

**示例 2：简化复杂查询**

在本节中，我们展示了一个 CTE，它有助于列出销售超过 3 次的产品。这次我们需要在 Products 和 OrderDetails 之间进行左连接，以获取信息。

```py
WITH PopularProducts AS (
 SELECT
   p.name AS product_name,
   SUM(od.quantity) AS total_quantity_sold
 FROM Products p 
 LEFT JOIN OrderDetails od ON p.product_id = od.product_id
 GROUP BY p.name
 HAVING SUM(od.quantity)>3
)

SELECT *
FROM PopularProducts
ORDER BY total_quantity_sold DESC; 
```

输出表如下：

```py
product_name    total_quantity_sold
Sandals         5
T-shirt         5
Tracksuit       4
```

那很好！我们是如何获得最受欢迎的产品名称的。

### 示例 3：在查询中使用多个 CTE

此前，我们展示了不使用多个公用表表达式的示例。这次，我们可以尝试解决需要两个 CTE 的问题。

假设我们想要比较每个月的订单数与上个月的订单数。第一个 CTE **MonthlyOrders** 包含按年月计算的订单数。

第二个公用表表达式（CTE）名为 MonthlyComparison，包含五个列：order_year、order_month、current_month_orders、previous_month_orders 和 order_difference。最后两个字段，previous_month_orders 和 order_difference，是通过自连接获得的，这在比较同一表中的行与其他行时非常有用。

当存在多个 CTE 时，我们不在第二个 CTE 旁边放置 WITH 子句，但我们需要一个逗号来定义它。

```py
WITH MonthlyOrders AS (
    SELECT 
        STRFTIME('%Y',order_date) AS order_year,
        CAST(STRFTIME('%m',order_date) AS INTEGER) AS order_month,
        COUNT(order_id) AS total_orders
    FROM Orders
    GROUP BY STRFTIME('%Y',order_date), STRFTIME('%m',order_date)
),
MonthlyComparison AS (
    SELECT 
        mo1.order_year,
        mo1.order_month,
        mo1.total_orders AS current_month_orders,
        COALESCE(mo2.total_orders, 0) AS previous_month_orders,
        mo1.total_orders - COALESCE(mo2.total_orders, 0) AS order_difference
    FROM MonthlyOrders mo1
    LEFT JOIN MonthlyOrders mo2 
        ON (mo1.order_year = mo2.order_year AND mo1.order_month = mo2.order_month + 1)
         OR (mo1.order_year = mo2.order_year+1 AND mo1.order_month=1 AND mo2.order_month=12)
)
SELECT *
FROM MonthlyComparison
ORDER BY order_year DESC, order_month DESC;
```

在主查询中，我们选择了第二个 CTE 中比较每个月订单数与上个月订单数的所有列。查询结果如下：

```py
order_year  order_month  current_month_orders  previous_month_orders  order_difference
2024        5            1                     1                      0
2024        4            1                     1                      0
2024        3            1                     1                      0
2024        2            1                     1                      0
2024        1            1                     0                      1
2023        7            1                     1                      0
2023        6            1                     1                      0
2023        5            1                     1                      0
2023        4            1                     1                      0
2023        3            1                     0                      1
```

这很棒！这只是使用多个 CTE 可以获得的一小部分！由于数据是合成的，所以数值不太现实，但它可以有所帮助

* * *

### 使用的 SQL 函数摘要

+   `COUNT(*)` 用于返回记录数

+   `SUM(od.quantity)` 用于求 quantity 字段值的总和

+   `STRFTIME('%Y', order_date)` 用于从日期列中提取年份

+   `CAST(STRFTIME('%Y','order_date') AS INTEGER)` 用于将列从 STRING 类型转换为 INTEGER 类型

+   `COALESCE(total_orders,0)` 用于将 total_orders 的空值替换为 0

* * *

### 最后的想法

希望您已经欣赏了本指南，它可以帮助您开始学习 SQL 中的公共表表达式（CTE）。如果没有从最简单到最复杂的具体实例来理解这个主题，可能会感到有些令人畏惧。

注意，示例中使用的某些 SQL 函数可能会根据所选的连接类型而改变，例如 SQL 服务器和 Google BigQuery。例如，SQL 服务器中将`STRFTIME`替换为`YEAR`，而在 Google BigQuery 中替换为`EXTRACT`。

如果您想深入了解 CTE，请查看以下资源。创建表、插入行和构建 CTE 的代码[在这里](https://github.com/eugeniaring/Medium-Articles/tree/main/SQL)，如果您想复制基于使用 Chat-GPT 生成的合成数据库的结果。由于代码非常长，出于可读性考虑，我没有在文章中放置所有代码行。

感谢阅读！祝您有个愉快的一天！

* * *

**有用资源：**

+   [由数据分析师 Alex 解释的 CTE](https://www.youtube.com/watch?v=K1WeoKxLZ5o)

+   [Microsoft CTE 文档](https://learn.microsoft.com/it-it/sql/t-sql/queries/with-common-table-expression-transact-sql?view=sql-server-ver16)

+   [W3 Schools 的 SQL 教程](https://www.w3schools.com/sql/)
