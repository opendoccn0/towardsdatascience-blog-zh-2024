# SQL 解释：常见表表达式

> 原文：[`towardsdatascience.com/sql-explained-common-table-expressions-fc23e4675890`](https://towardsdatascience.com/sql-explained-common-table-expressions-fc23e4675890)

在 SQL 中，常见的表表达式（或称为 CTE，即它们所知）是临时的、命名的结果集，包含从另一个 SQL 查询中派生的中间数据。一旦你在 CTE 中有数据，你可以在同一个查询中一次或多次引用这些数据。

根据上述描述，你可能会认为 CTE 听起来很像 SQL 中的常规临时表，在某些方面确实如此。那么，为什么你会选择使用 CTE 而不是临时表呢？为了回答这个问题，我们需要看看临时表的两个主要缺点。

其中一个是临时表可以导致代码更加复杂，尤其是在它们被用于大型 SQL 脚本的不同部分时。它们需要显式创建、删除，并且可能还需要在它们上面建立索引，这会增加你的 SQL 和会话管理的开销。

第二，临时表会消耗物理存储空间，这可能是一个考虑因素，如果你空间紧张并且有很多临时表。此外，当查看使用临时表的查询时，可能不清楚临时表中包含哪些数据以及数据来源。

CTE 没有上述问题。首先，它们是瞬时的，这意味着一旦 SQL 会话结束，CTE 就超出作用域，它使用的任何内存都会被释放。

第二，你可以确切地看到 CTE 中包含哪些数据。它的创建和填充就在你的 SQL 脚本中。

现在，除了它们的优点外，CTE 确实有一些缺点，并且可能不应该在以下情况下使用。

+   你必须在查询中多次或两次以上引用 CTE 中的数据。这是因为每次引用 CTE 时，它都必须重新填充。然而，如果你的 CTE 数据量很小，甚至这个需求也不一定是使用 CTE 的障碍。

+   与上述内容相关，CTE 不能被索引，因此如果数据量很大，其性能可能不如索引过的临时表。

因此，总结一下，在以下场景中使用 CTE（公用表表达式）。

+   你想要避免使用临时表

+   CTE 的数据量是*相对较低*的

+   你在查询中只引用一次（可能根据数据量是两次）CTE 数据

CTE 的最后一个优点我还没有提到，那就是许多现代 SQL 方言实现了递归 CTE 的能力，即引用自己的 CTE。自然地，这意味着编写递归和基于层次结构的 SQL 查询要容易得多。我们稍后会看到一些示例。

现在我们已经更全面地了解了 CTE 是什么以及它们的作用，是时候看看它们的一些使用示例了。

> 注意：以下展示的某些包含日期和日期算术操作的 SQL 操作可能不适用于所有数据库 SQL 方言。如果你使用的是 Oracle 以外的数据库，请检查你的 SQL 文档。

### 设置测试环境。

我使用 Oracle 的 live SQL 网站来运行我的测试。我在之前写的关于在 SQL 中使用分组集、汇总和立方的文章中解释了如何获取并使用这项服务。设置和使用都是完全免费的。相关文章的链接如下。

> [**SQL 解释：分组集、汇总和立方**](https://towardsdatascience.com/sql-explained-grouping-sets-rollup-and-cube-a097456fb9a2)

### 示例表创建与填充

对于非递归的 CTE 示例，我们将使用客户交易表。以下是创建表和数据插入语句，用于重新创建输入表和数据。

```py
CREATE TABLE transactions (
    TransactionID INT PRIMARY KEY,
    CustomerID INT,
    Amount DECIMAL(10, 2),
    TransactionDate DATE
);

INSERT INTO Transactions (TransactionID, CustomerID, Amount, TransactionDate)
VALUES (1, 1001, 150, TO_DATE('2021-01-01', 'YYYY-MM-DD'));

INSERT INTO Transactions (TransactionID, CustomerID, Amount, TransactionDate)
VALUES (2, 1002, 200, TO_DATE('2021-01-04', 'YYYY-MM-DD'));

INSERT INTO Transactions (TransactionID, CustomerID, Amount, TransactionDate)
VALUES (3, 1001, 100, TO_DATE('2021-01-04', 'YYYY-MM-DD'));

INSERT INTO Transactions (TransactionID, CustomerID, Amount, TransactionDate)
VALUES (4, 1003, 250, TO_DATE('2021-01-05', 'YYYY-MM-DD'));

INSERT INTO Transactions (TransactionID, CustomerID, Amount, TransactionDate)
VALUES (5, 1002, 300, TO_DATE('2021-01-05', 'YYYY-MM-DD'));

INSERT INTO Transactions (TransactionID, CustomerID, Amount, TransactionDate)
VALUES (6, 1003, 180, TO_DATE('2021-01-08', 'YYYY-MM-DD'));

INSERT INTO Transactions (TransactionID, CustomerID, Amount, TransactionDate)
VALUES (7, 1001, 190, TO_DATE('2021-01-08', 'YYYY-MM-DD'));
```

```py
SELECT * FROM Transactions

TRANSACTIONID CUSTOMERID AMOUNT TRANSACTIONDATE
============= ================= ===============
1             1001       150    01-JAN-21
2             1002       200    04-JAN-21
3             1001       100    04-JAN-21
4             1003       250    05-JAN-21
5             1002       300    05-JAN-21
6             1003       180    08-JAN-21
7             1001       190    08-JAN-21
```

标准 CTE 的语法出奇地简单，只需这样，

```py
WITH cte_name [(column_list)] AS (cte_query_definition) statement
```

其中：

+   `cte_name`是给 CTE 取的名字

+   `column_list`是 CTE 的*可选*列名列表

+   `cte_query_definition`是定义 CTE 结果集的查询

+   `statement`是引用 CTE 的单个`SELECT`、`INSERT`、`UPDATE`、`DELETE`或`MERGE`语句

### 测试 1 – 简单的 CTE

> 检索总消费超过$250 的所有客户

```py
WITH CustomerTotals AS (
    SELECT CustomerID, SUM(Amount) AS TotalSpent
    FROM Transactions
    GROUP BY CustomerID
)
SELECT CustomerID, TotalSpent
FROM CustomerTotals
WHERE TotalSpent > 250;
```

```py
 CUSTOMERID TOTALSPENT
========== ==========
1001       440
1002       500
1003       430
```

在这种情况下，此查询的非 CTE 版本也很简单。只需这样，

```py
SELECT CustomerID, SUM(Amount) AS TotalSpent
FROM Transactions
GROUP BY CustomerID
HAVING SUM(Amount) > 250;
```

### 测试 2 – 更复杂的 CTE

其中 CTE 发挥其优势的情况是如果你有一个类似的查询。

> 检索平均消费大于所有客户平均消费的客户

使用 CTE，这样的查询变得相对简单。我们需要的两个聚合值可以自然地拆分为两个单独的 CTE，然后我们只需比较两个的结果来确定要检索的内容。

```py
WITH CustomerAverages AS (
    SELECT CustomerID, AVG(Amount) AS AvgAmount
    FROM Transactions
    GROUP BY CustomerID
),
OverallAverage AS (
    SELECT AVG(Amount) AS OverallAvg
    FROM Transactions
)
SELECT a.CustomerID, a.AvgAmount
FROM CustomerAverages a, OverallAverage o
WHERE a.AvgAmount > o.OverallAvg;
```

```py
 CUSTOMERID AVGAMOUNT
========== =========
1002       250
1003       215
```

与非 CTE 版本比较，

```py
SELECT CustomerID, AVG(Amount) AS AvgAmount
FROM transactions
GROUP BY CustomerID
HAVING AVG(Amount) > (
    SELECT AVG(sub.AvgAmount)
    FROM (
        SELECT AVG(Amount) AS AvgAmount
        FROM transactions
        GROUP BY CustomerID
    ) sub
);
```

在我看来，使用 CTE 使得发生的事情和 SQL 作者的意图更加明显。

### 测试 3 – 递归 CTE

递归 CTE 是查询中一个 CTE 引用自己的查询。敏锐的读者可能已经注意到，我们可以使用递归 CTE 来编写上面的 CTE 示例。

```py
 WITH CustomerAverages AS (
    SELECT CustomerID, AVG(Amount) AS AvgAmount
    FROM Transactions
    GROUP BY CustomerID
),
OverallAverage AS (
    SELECT AVG(AvgAmount) AS OverallAvg
    FROM CustomerAverages
)
SELECT a.CustomerID, a.AvgAmount
FROM CustomerAverages a, OverallAverage o
WHERE a.AvgAmount > o.OverallAvg;
```

由于我们需要的第二 CTE：**OverallAverage**的所有信息已经在第一个 CTE：**CustomerAverages**中包含，因此我们可以使用第一个 CTE 中的数据来计算第二个 CTE。

> 注意：在大多数 SQL 方言中，你通过在`with`子句和 CTE 名称之间放置保留关键字`recursive`来指定你正在使用递归 CTE，如下所示，

```py
with recursive cte(col1, col2 etc...) as my_cte
...
...
```

Oracle 假设一个 CTE 在其查询中引用自己时是递归的，所以我们不需要特殊的`recursive`关键字。

对于我们的最后一个示例，我们将使用递归 CTE 来填补原始时间序列数据中的空白。

回顾我们的原始表数据，你会注意到我们缺少 1 月 2 日和 3 日以及 1 月 6 日和 7 日的客户数据条目。

我们的任务是生成一个报告，显示每天客户的消费总额。如果没有日期的条目，我们返回该日期客户消费总额为零。

这是一个递归 CTE 的良好用例。

```py
WITH DateRange (dt) AS (
    SELECT MIN(TRANSACTIONDATE) 
    FROM Transactions
    UNION ALL
    SELECT dt + INTERVAL '1' DAY 
    FROM DateRange WHERE dt < (SELECT MAX(TRANSACTIONDATE) FROM Transactions)
),
AggregatedData AS (
    SELECT TRANSACTIONDATE, SUM(AMOUNT) AS TOTAL_SPEND
    FROM Transactions
    GROUP BY TRANSACTIONDATE
)
SELECT dr.dt AS TRANSACTIONDATE,
       NVL(ad.TOTAL_AMOUNT, 0) AS TOTAL_SPEND
FROM DateRange dr
LEFT JOIN AggregatedData ad ON dr.dt = ad.TRANSACTIONDATE
ORDER BY dr.dt;

TRANSACTIONDATE  TOTAL_SPEND
===============  ===========
01-JAN-21        150
02-JAN-21        0
03-JAN-21        0
04-JAN-21        300
05-JAN-21        550
06-JAN-21        0
07-JAN-21        0
08-JAN-21        370
```

+   **日期范围 CTE**：这部分创建了一个从最早到最新的交易日期的连续日期范围，确保没有日期间隔。

+   **聚合数据 CTE**：对每个日期的交易进行求和。

+   **最终 SELECT**：将日期范围与聚合的交易数据连接起来，使用 `NVL` 函数将 `NULL` 值替换为 0，确保没有交易的日子显示总金额为 0。

### 摘要

总之，公共表表达式（CTEs）是 SQL 中的一种灵活且强大的功能，可以增强复杂查询的可读性、可维护性和执行效率。通过这篇文章，我探讨了 CTEs 的基本结构和功能，探讨了非递归和递归类型，以展示它们在各种场景中的实用性。

我包含的三个测试案例不仅展示了如何通过将复杂的 SQL 操作分解成更易于管理的部分来简化 CTEs 的管理，而且还展示了它们在处理递归数据方面的优势。

我还会争辩说，使用 CTEs 可以使 SQL 脚本更加清晰和有组织，使开发人员和分析师更容易编写、调试和优化他们的数据库查询。

如果你仍然对 CTEs 感到不确定，想想在没有使用它们的情况下如何解决我的测试 3 示例中的问题。我认为你会发现，像这样的问题使用传统的 SQL 方法会更加繁琐且效率较低。

> _ 好吧，就到这里吧。我希望你觉得这篇文章有用。如果你觉得有用，请点击[这个链接](https://medium.com/@thomas_reid)查看我的个人资料页面。从那里，你可以看到我其他发表的故事，并订阅以获取我发布新内容的通知 _。
> 
> 我知道现在经济困难，钱包紧张，但如果这篇文章给你带来了真正的价值，请考虑*[买给我一小杯威士忌](https://ko-fi.com/taupirho)。

如果你喜欢这篇文章，我相信你还会对以下文章感兴趣。

> [**SQL 解释：分组集、汇总和立方**](https://towardsdatascience.com/sql-explained-grouping-sets-rollup-and-cube-a097456fb9a2)
> 
> [**Gradio：超越界面**](https://towardsdatascience.com/gradio-beyond-the-interface-f37a4dae307d)
