# SQL 解释：范式

> 原文：[`towardsdatascience.com/sql-explained-normal-forms-e2a8b8ce1122`](https://towardsdatascience.com/sql-explained-normal-forms-e2a8b8ce1122)

在数据库系统中，规范化是指以减少数据冗余和提高数据完整性为目的，对您的数据进行结构化处理的过程。

这涉及到将数据库分解成多个表，并根据称为范式的规则集定义表之间的关系。

目标是消除冗余数据，并确保数据依赖关系是有意义的。

虽然有许多不同类型的范式，但对于大多数数据库系统来说，应用前三个（1NF、2NF 和 3NF）就足以实现一个良好结构化和优化的数据库设计。

在本文中，我们将从一个非常简单的单表开始，该表未进行规范化，然后应用三个范式（1NF、2NF 和 3NF）到它以及由此过程产生的任何后续表中，并查看最终的设计是什么样的。

在此之前，这里是对 1NF、2NF 和 3NF 的简要解释。

### 第一范式（1NF）

为了使表处于 1NF，它必须满足以下标准。

+   每一行必须是唯一可识别的。这***可能***通过在表的一个或多个列上定义主键来实现。

+   应该通过将它们分离到它们自己的单独表中来删除任何重复组。

+   确保每个列中的值都是原子的，并且包含单个值。

### 第二范式（2NF）

为了使表处于 2NF，它必须满足以下标准。

+   它必须已经处于 1NF。

+   通过删除仅依赖于复合主键一部分的非键属性来消除部分依赖。

+   所有非键属性都必须依赖于整个主键，而不仅仅是它的一部分。

### 第三范式（3NF）

为了使表处于 3NF，它必须满足以下标准。

+   它必须已经处于 2NF。

+   通过删除依赖于其他非键属性的非键属性来消除传递依赖。

+   所有非键属性都必须直接依赖于主键，而不是依赖于其他非键属性。

如上所述的规范化纯文本描述可能难以理解，但当我们通过一些工作示例来展示它们的应用时，你应该会对规范化涉及的步骤有一个更清晰的认识。不仅如此，还应该清楚进行规范化的初衷是什么好处。

让我们通过一些应用我们所学的实例来学习。

### 设置测试环境

您可以使用您熟悉的任何数据库系统进行测试，例如 SQLite、Postgres、MySQL 等 … 但我将使用 Oracle 的实时 SQL 网站来运行我的测试。我在之前写的关于在 SQL 中使用分组集、Rollup 和 Cube 的文章中解释了如何获取访问权限并使用这项服务。设置和使用都是完全免费的。该文章的链接如下。

> [**SQL 解释：分组集、汇总和立方**](https://towardsdatascience.com/sql-explained-grouping-sets-rollup-and-cube-a097456fb9a2)

### 示例表创建与填充

初始时，我们只需要一个表来存储我们的示例和数据集，数据基于股票价格信息。它包含一个交易 ID，股票的标识符 StockTicker，其价格，购买/出售的股票数量（成交量）以及价格和成交量相关的日期。

> 注意以下**to_date(…)**语法是特定于 Oracle SQL 的。如果您不使用 Oracle，请检查您 SQL 的文档以获取等效语法。

```py
DROP TABLE StockTransactions;
CREATE TABLE StockTransactions (
    TransactionID INT,
    StockTicker VARCHAR2(10),
    PriceDate DATE,
    Prices VARCHAR2(20),
    Volumes VARCHAR2(20),
    BrokerName VARCHAR2(50),
    BrokerContact VARCHAR2(15),
    BrokerAddress VARCHAR2(100)
);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Prices, Volumes, BrokerName, BrokerContact,BrokerAddress) VALUES
(1, 'AAPL', TO_DATE('2023-01-01', 'YYYY-MM-DD'), '150.00, 152.00', '1000, 1200', 'Broker 1', '123-456-7890','123 Wall St, NY');

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Prices, Volumes, BrokerName, BrokerContact,BrokerAddress) VALUES
(2, 'MSFT', TO_DATE('2023-01-01', 'YYYY-MM-DD'), '250.00, 255.00', '2000, 2100', 'Broker 2', '234-567-8901','456 Market St, NY');

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Prices, Volumes, BrokerName, BrokerContact,BrokerAddress) VALUES
(3, 'AAPL', TO_DATE('2023-01-02', 'YYYY-MM-DD'), '153.00, 154.00', '1100, 1300', 'Broker 1', '123-456-7890','123 Wall St, NY');

select * from stocktransactions;

+---------------+-------------+------------+-------------------+----------------+------------+---------------+------------------+
| TransactionID | StockTicker | PriceDate  | Prices            | Volumes        | BrokerName | BrokerContact |BrokerAddress     |
+---------------+-------------+------------+-------------------+----------------+------------+---------------+------------------+
| 1             | AAPL        | 2023-01-01 | 150.00, 152.00    | 1000, 1200     | Broker 1   | 123-456-7890  |123 Wall St, NY   |
| 2             | MSFT        | 2023-01-01 | 250.00, 255.00    | 2000, 2100     | Broker 2   | 234-567-8901  |456 Market St, NY |
| 3             | AAPL        | 2023-01-02 | 153.00, 154.00    | 1100, 1300     | Broker 1   | 123-456-7890  |123 Wall St, NY   |
+---------------+-------------+------------+-------------------+----------------+------------+---------------+------------------+
```

这是我们的起点，一个完全未规范化的表。

### 应用 1NF

我们可以立即看出这个表有几个“问题”。现在让我们通过确保每个列只包含一个值来消除`Prices`和`Volumes`列中的重复组，从而应用 1NF。我们通过重新结构化表来实现这一点，使得每个价格和成交量值都出现在单独的行中。此外，让我们纠正这些列的数据名称和类型，并添加主键。

```py
DROP TABLE  StockTransactions;

CREATE TABLE StockTransactions (
    TransactionID INT,
    StockTicker VARCHAR2(10),
    PriceDate DATE,
    Price DECIMAL(10, 2),
    Volume INT,
    BrokerName VARCHAR2(50),
    BrokerContact VARCHAR2(15),
    BrokerAddress VARCHAR2(100),
    PRIMARY KEY (TransactionID, StockTicker, PriceDate, Price, Volume)
);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume, BrokerName, BrokerContact,BrokerAddress) VALUES
(1, 'AAPL', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 150.00, 1000, 'Broker 1', '123-456-7890','123 Wall St, NY');

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume, BrokerName, BrokerContact,BrokerAddress) VALUES
(1, 'AAPL', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 152.00, 1200, 'Broker 1', '123-456-7890','123 Wall St, NY');

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume, BrokerName, BrokerContact,BrokerAddress) VALUES
(2, 'MSFT', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 250.00, 2000, 'Broker 2', '234-567-8901','456 Market St, SF');

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume, BrokerName, BrokerContact,BrokerAddress) VALUES
(2, 'MSFT', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 255.00, 2100, 'Broker 2', '234-567-8901','456 Market St, SF');

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume, BrokerName, BrokerContact,BrokerAddress) VALUES
(3, 'AAPL', TO_DATE('2023-01-02', 'YYYY-MM-DD'), 153.00, 1100, 'Broker 1', '123-456-7890','123 Wall St, NY');

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume, BrokerName, BrokerContact,BrokerAddress) VALUES
(3, 'AAPL', TO_DATE('2023-01-02', 'YYYY-MM-DD'), 154.00, 1300, 'Broker 1', '123-456-7890','123 Wall St, NY');

select * from stocktransactions;

+---------------+-------------+------------+--------+--------+------------+---------------+---------------------+
| TransactionID | StockTicker | PriceDate  | Price  | Volume | BrokerName | BrokerContact | BrokerAddress       |
+---------------+-------------+------------+--------+--------+------------+---------------+---------------------+
| 1             | AAPL        | 2023-01-01 | 150.00 | 1000   | Broker 1   | 123-456-7890  | 123 Wall St, NY     |
| 1             | AAPL        | 2023-01-01 | 152.00 | 1200   | Broker 1   | 123-456-7890  | 123 Wall St, NY     |
| 2             | MSFT        | 2023-01-01 | 250.00 | 2000   | Broker 2   | 234-567-8901  | 456 Market St, SF   |
| 2             | MSFT        | 2023-01-01 | 255.00 | 2100   | Broker 2   | 234-567-8901  | 456 Market St, SF   |
| 3             | AAPL        | 2023-01-02 | 153.00 | 1100   | Broker 1   | 123-456-7890  | 123 Wall St, NY     |
| 3             | AAPL        | 2023-01-02 | 154.00 | 1300   | Broker 1   | 123-456-7890  | 123 Wall St, NY     |
+---------------+-------------+------------+--------+--------+------------+---------------+---------------------+
```

看起来更好，现在表处于 1NF。好，接下来是 2NF。

### 应用 2NF

回想一下，对于 2NF，所有非键属性必须完全依赖于主键，我们有，

+   主键：`(TransactionID, StockTicker, PriceDate, Price, Volume)`

+   非键属性：`BrokerName, BrokerContact, BrokerAddress`

`BrokerName`、`BrokerContact`和`BrokerAddress`字段只依赖于`StockTicker`，而不是整个主键。这是一个部分依赖，为了解决这个问题，我们需要将`BrokerName`、`BrokerContact`和`BrokerAddress`字段移动到一个单独的表中，其中`StockTicker`是主键。一旦完成，我们就可以从原始的 StockTransactions 表中删除这三个列，并在其上设置外键。

首先，我们创建新的经纪人表并填充它。

```py
drop table Brokers;
CREATE TABLE Brokers (
    StockTicker VARCHAR2(10) PRIMARY KEY,
    BrokerName VARCHAR2(50),
    BrokerContact VARCHAR2(15),
    BrokerAddress VARCHAR2(100)
);

INSERT INTO Brokers (StockTicker, BrokerName, BrokerContact, BrokerAddress) VALUES
('AAPL', 'Broker 1', '123-456-7890', '123 Wall St, NY');

INSERT INTO Brokers (StockTicker, BrokerName, BrokerContact, BrokerAddress) VALUES
('MSFT', 'Broker 2', '234-567-8901', '456 Market St, SF');

select * from brokers;

+-------------+------------+---------------+---------------------+
| StockTicker | BrokerName | BrokerContact | BrokerAddress       |
+-------------+------------+---------------+---------------------+
| AAPL        | Broker 1   | 123-456-7890  | 123 Wall St, NY     |
| MSFT        | Broker 2   | 234-567-8901  | 456 Market St, SF   |
+-------------+------------+---------------+---------------------+
```

现在是 StockTransactions 表的变化。

```py
DROP TABLE StockTransactions;
CREATE TABLE StockTransactions (
    TransactionID INT,
    StockTicker VARCHAR2(10),
    PriceDate DATE,
    Price DECIMAL(10, 2),
    Volume INT,
    PRIMARY KEY (TransactionID, StockTicker, PriceDate, Price, Volume),
    FOREIGN KEY (StockTicker) REFERENCES Brokers(StockTicker)
);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(1, 'AAPL', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 150.00, 1000);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(1, 'AAPL', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 152.00, 1200);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(2, 'MSFT', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 250.00, 2000);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(2, 'MSFT', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 255.00, 2100);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(3, 'AAPL', TO_DATE('2023-01-02', 'YYYY-MM-DD'), 153.00, 1100);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(3, 'AAPL', TO_DATE('2023-01-02', 'YYYY-MM-DD'), 154.00, 1300);

select * from stocktransactions;

+---------------+-------------+------------+--------+--------+
| TransactionID | StockTicker | PriceDate  | Price  | Volume |
+---------------+-------------+------------+--------+--------+
| 1             | AAPL        | 2023-01-01 | 150.00 | 1000   |
| 1             | AAPL        | 2023-01-01 | 152.00 | 1200   |
| 2             | MSFT        | 2023-01-01 | 250.00 | 2000   |
| 2             | MSFT        | 2023-01-01 | 255.00 | 2100   |
| 3             | AAPL        | 2023-01-02 | 153.00 | 1100   |
| 3             | AAPL        | 2023-01-02 | 154.00 | 1300   |
+---------------+-------------+------------+--------+--------+
```

太好了，我们的系统现在处于 2NF。

### 应用 3NF

为了达到 3NF，所有非键属性必须直接依赖于主键，而不是任何其他非键属性。这有时被称为传递依赖。

在这方面，我们的 StockTransactions 表是好的，但我们看到在新的 Brokers 表中，`BrokerAddress`和`BrokerContact`字段只依赖于`BrokerName`列，**而不是**依赖于`StockTicker`，因此我们应该将这个经纪人数据移动到它自己的表中。

```py
 DROP TABLE BrokerDetails CASCADE CONSTRAINTS;

CREATE TABLE BrokerDetails (
    BrokerName VARCHAR2(50) PRIMARY KEY,
    BrokerContact VARCHAR2(15),
    BrokerAddress VARCHAR2(100)
);

INSERT INTO BrokerDetails (BrokerName, BrokerContact, BrokerAddress) VALUES
('Broker 1', '123-456-7890', '123 Wall St, NY');

INSERT INTO BrokerDetails (BrokerName, BrokerContact, BrokerAddress) VALUES
('Broker 2', '234-567-8901', '456 Market St, SF');

-- Brokers Table
DROP TABLE Brokers CASCADE CONSTRAINTS;

CREATE TABLE Brokers (
    StockTicker VARCHAR2(10) PRIMARY KEY,
    BrokerName VARCHAR2(50),
    FOREIGN KEY (BrokerName) REFERENCES BrokerDetails(BrokerName)
);

INSERT INTO Brokers (StockTicker, BrokerName) VALUES
('AAPL', 'Broker 1');

INSERT INTO Brokers (StockTicker, BrokerName) VALUES
('MSFT', 'Broker 2');

-- StockTransactions Table
DROP TABLE stocktransactions CASCADE CONSTRAINTS;

CREATE TABLE StockTransactions (
    TransactionID INT,
    StockTicker VARCHAR2(10),
    PriceDate DATE,
    Price DECIMAL(10, 2),
    Volume INT,
    PRIMARY KEY (TransactionID, StockTicker, PriceDate, Price, Volume),
    FOREIGN KEY (StockTicker) REFERENCES Brokers(StockTicker)
);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(1, 'AAPL', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 150.00, 1000);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(1, 'AAPL', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 152.00, 1200);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(2, 'MSFT', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 250.00, 2000);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(2, 'MSFT', TO_DATE('2023-01-01', 'YYYY-MM-DD'), 255.00, 2100);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(3, 'AAPL', TO_DATE('2023-01-02', 'YYYY-MM-DD'), 153.00, 1100);

INSERT INTO StockTransactions (TransactionID, StockTicker, PriceDate, Price, Volume) VALUES
(3, 'AAPL', TO_DATE('2023-01-02', 'YYYY-MM-DD'), 154.00, 1300);
```

我们最终的表看起来像这样，

```py
SELECT * FROM BrokerDetails;

SELECT * FROM Brokers;

SELECT * FROM StockTransactions;

BrokerDetails
+------------+---------------+---------------------+
| BrokerName | BrokerContact | BrokerAddress       |
+------------+---------------+---------------------+
| Broker 1   | 123-456-7890  | 123 Wall St, NY     |
| Broker 2   | 234-567-8901  | 456 Market St, SF   |
+------------+---------------+---------------------+

Brokers
+-------------+------------+
| StockTicker | BrokerName |
+-------------+------------+
| AAPL        | Broker 1   |
| MSFT        | Broker 2   |
+-------------+------------+

StaockTransactions
+---------------+-------------+------------+--------+--------+
| TransactionID | StockTicker | PriceDate  | Price  | Volume |
+---------------+-------------+------------+--------+--------+
| 1             | AAPL        | 2023-01-01 | 150.00 | 1000   |
| 1             | AAPL        | 2023-01-01 | 152.00 | 1200   |
| 2             | MSFT        | 2023-01-01 | 250.00 | 2000   |
| 2             | MSFT        | 2023-01-01 | 255.00 | 2100   |
| 3             | AAPL        | 2023-01-02 | 153.00 | 1100   |
| 3             | AAPL        | 2023-01-02 | 154.00 | 1300   |
+---------------+-------------+------------+--------+--------+
```

### 摘要

总之，我已经强调了现代数据库系统中使用的三种最常见的规范化形式，并展示了它们的用法示例。您应该努力将数据库系统设置得尽可能规范化。

虽然这个过程有一些缺点，包括更多的复杂性和可能是一些查询的性能不如预期，但数据规范化的好处远远超过了这些缺点。

> _ 好了，就到这里吧。希望您觉得这篇文章有用。如果您觉得有用，请访问我的个人资料页面[这个链接](https://medium.com/@thomas_reid)。从那里，您可以查看我发布的其他故事，并订阅以获取我发布新内容的通知 _。
> 
> 我知道现在经济困难，钱包紧张，但如果您从这篇文章中获得了真正的价值，请考虑*[买一杯小酒给我](https://ko-fi.com/taupirho)*。

如果您喜欢这篇文章的内容，我相信您也会对以下文章感兴趣。

> [**SQL 解释：常见表表达式**](https://towardsdatascience.com/sql-explained-common-table-expressions-fc23e4675890)
> 
> [**使用 Groq 和 Llama3 构建 Google Translate 的 MVP 版本**](https://ai.gopubby.com/fast-text-translation-with-groq-and-llama3-bbaa6424d4f5)
