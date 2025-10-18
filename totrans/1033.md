# SQL 用户自定义函数 (UDFs)

> 原文：[`towardsdatascience.com/sql-user-defined-functions-udfs-e385f2887386`](https://towardsdatascience.com/sql-user-defined-functions-udfs-e385f2887386)

![由 Rubaitul Azad 在 Unsplash 上拍摄的照片](img/bed3e6802fbd36579ec1c3f5486b0fd7.png)

由 [Rubaitul Azad](https://unsplash.com/@rubaitulazad?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 拍摄的照片

SQL 用户自定义函数 (UDF) 是一个重要但常常被忽视的功能。尽管有许多在线资源解释 SQL UDFs 的语法，但大多数都未能指导用户如何有效地在实际场景中应用这个工具。因此，我写这篇文章来缩小差距，通过讨论何时以及如何使用 SQL UDFs，探讨其语法的底层逻辑，并提供实际用例。此外，本文将阐明 SQL UDFs 的各种类型，并解决 UDFs 和存储过程之间的混淆，后者是 SQL 中的另一种重要技术。鉴于 UDFs 的语法在不同数据库系统之间可能有所不同，我将专注于 SQL Server UDFs 进行演示，尽管我通常更喜欢在工作中使用 MySQL。这个选择的原因将在本文的后续部分中揭晓。

* * *

## 什么是 UDF？你何时应该使用它？

SQL 中的用户自定义函数 (UDF) 是开发者创建以执行操作并返回结果的对象。除了 UDFs 之外，SQL 还提供了内置函数（或原生函数）。SQL 预定义的内置函数包括字符串函数、数值函数、日期和时间函数、聚合函数、逻辑函数等等。这些内置函数可以高效地执行常见任务。然而，当开发者必须执行一些 ***复杂计算*** 或执行不支持内置 SQL 函数的 ***自定义数据转换*** 时，他们必须创建自己的函数并将它们存储在数据库中以供将来使用。除了缩小内置函数留下的差距之外，UDFs 还带来了以下好处。

· **简化查询：** UDFs 通过抽象复杂的计算、业务逻辑和重复操作进行模块化编程。这减少了主查询的复杂性，并提高了代码的可读性和可维护性。

· **实现可重用性：** UDFs 通过将逻辑、计算和表达式打包成一个单一函数，减少了代码重复，该函数可以在不同的查询、视图或存储过程中重复使用。

· **增强安全性：** UDFs 被视为查询的独立部分，因此开发者可以通过将它们打包成 UDFs 来强制限制对某些数据或逻辑的直接访问。敏感数据或操作可以通过这种方式得到保护。

· **优化性能:** UDF 通过在数据库中编译和存储，使 SQL 查询执行得更快。此外，UDF 可以防止数据库与应用程序之间的往返，从而优化编程性能。

· **提高灵活性:** UDF 允许开发者使用参数创建动态和可适应的 SQL 语法。它们可以使代码在各种数据库之间更易于移植。

* * *

## SQL UDF 的通用结构

在 SQL Server 中，有三种类型的 UDF：标量 UDF、聚合 UDF 和表 UDF。由于 MySQL 原生不支持表 UDF，我在这篇文章中使用了 SQL Server 而不是我偏爱的 MySQL 工具。一些在线教程提供了 MySQL 中表 UDF 的示例，可能会造成误导。尽管 MySQL 不支持表 UDF，但可以通过存储过程或视图实现类似的功能。

· **标量 UDF:** 这些函数对单行数据进行操作，并返回单个值。

· **聚合 UDF:** 这些函数处理多行数据，并返回单个聚合值。然而，在纯 SQL 环境中创建聚合 UDF 是不可能的；通常需要使用.NET 语言（如 C#或 VB.NET）来创建，然后将其作为程序集注册到 SQL Server 中。由于创建聚合 UDF 需要了解其他编程语言，因此在这篇文章中我不会使用示例深入探讨这种 UDF 类型。

· **表 UDF:** 这些函数返回一个表，可以在查询中像常规表一样使用。

如何正确编写 SQL UDF 有时会令初学者感到困惑，因此我总结了通用的结构，开发者可以使用这个结构轻松创建 90%的 SQL UDF。

```py
CREATE FUNCTION [schema_name.]function_name
(
    @parameter_name1 datatype [= default_value],
    @parameter_name2 datatype [= default_value],
    ...
)
RETURNS return_type
[WITH <function_options>]
AS
BEGIN
    -- Function body: the logic of the function
    RETURN [value or table_expression];
END;
GO
```

SQL UDF 结构中的关键元素说明：

· **[schema_name.]function_name:** 定义稍后将要调用的函数名称。函数名称是必需的，但如果使用默认模式，则模式是可选的。

· **@parameter_name1 datatype [= default_value]:** 指定传递给函数的参数的名称和数据类型。这部分是可选的。

· **RETURNS return_type:** 指示函数将返回的结果。这是必需的。对于标量 UDF，return_type 是返回值的数据类型，而对于表 UDF，return_type 是`TABLE`。

· **[WITH ]:** 可选属性，用于指定函数的特性。

· **BEGIN…END:** 包含函数体，其中定义了逻辑或查询。对于标量 UDF 和多语句表 UDF 是必需的。对于直接返回查询结果的内联表函数，不需要`BEGIN...END`。

· **RETURN [value or table_expression]:** 对于标量 UDF，返回函数的单个值；对于内联表 UDF，返回查询结果；对于多语句表 UDF，返回执行复杂 SQL 语句后的最终表。这是必需的。

在接下来的章节中，我将通过示例来解释如何有效地创建和调用这些不同类型的 UDF。

* * *

## 标量 UDF 的示例

标量 UDF 用于从单行数据中生成单个值。例如，如果我们想创建一个乘以两个数字的函数，我们可以直接应用前面提到的通用结构，通过替换以下组件并获取语法。

[schema_name.]function_name -> `dbo.func_multiply` 参数 -> `@num_1`,`@num_2`(均为 `FLOAT`) Return Type ->`FLOAT` 函数体-> 乘以两个数字并返回结果

```py
-- Creating the Scalar UDF
CREATE FUNCTION dbo.func_multiply
(
    @num_1 FLOAT,
    @num_2 FLOAT
)
RETURNS FLOAT
AS
BEGIN
    RETURN @num_1 * @num_2;
END;
GO

-- Calling the UDF
SELECT dbo.func_multiply(10.5, 2);
```

![图片由作者提供](img/0ff4428a2f6bbe3e3211101597dabb02.png)

图片由作者提供

* * *

## 表值函数的示例

在我的另一篇文章“在技术行业中取得成功的最有用的高级 SQL 技术”中，我使用了星部门百货商店促销的模拟销售数据来介绍一些高级 SQL 技术。

> [**在技术行业中取得成功的最有用的高级 SQL 技术**](https://towardsdatascience.com/the-most-useful-advanced-sql-techniques-to-succeed-in-the-tech-industry-0f0690e8386c)

今天我将详细说明如何使用相同的数据集创建和调用表值 UDF。

```py
CREATE TABLE promo_sales(
  Sale_Person_ID VARCHAR(40) PRIMARY KEY,
  Department VARCHAR(40),
  Sales_Amount INT
);

INSERT INTO promo_sales VALUES ('001', 'Cosmetics', 500);
INSERT INTO promo_sales VALUES ('002', 'Cosmetics', 700);
INSERT INTO promo_sales VALUES ('003', 'Fashion', 1000);
INSERT INTO promo_sales VALUES ('004', 'Jewellery', 800);
INSERT INTO promo_sales VALUES ('005', 'Fashion', 850);
INSERT INTO promo_sales VALUES ('006', 'Kid', 500);
INSERT INTO promo_sales VALUES ('007', 'Cosmetics', 900);
INSERT INTO promo_sales VALUES ('008', 'Fashion', 600);
INSERT INTO promo_sales VALUES ('009', 'Fashion', 1200);
INSERT INTO promo_sales VALUES ('010', 'Jewellery', 900);
INSERT INTO promo_sales VALUES ('011', 'Kid', 700);
INSERT INTO promo_sales VALUES ('012', 'Fashion', 1500);
INSERT INTO promo_sales VALUES ('013', 'Cosmetics', 850);
INSERT INTO promo_sales VALUES ('014', 'Kid', 750);
INSERT INTO promo_sales VALUES ('015', 'Jewellery', 950);
```

![promo_sales（图片由作者提供）](img/486c6a2bd31720cd4405efa963a060bf.png)

promo_sales（图片由作者提供）

第一个任务是获取所有部门的摘要，包括每个部门的销售人员和总销售额。与标量 UDF 类似，我们可以通过替换以下部分并获取语法来使用通用结构。

[schema_name.]function_name -> `dbo.GetDepartmentSummary` 参数 -> 无 Return Type ->`TABLE` 函数体-> 返回一个显示部门摘要的表

```py
-- Creating the Table UDF
CREATE FUNCTION dbo.GetDepartmentSummary()
RETURNS TABLE
AS
RETURN
(
    SELECT 
        Department,
        SUM(Sales_Amount) AS Total_Sales,
        COUNT(DISTINCT Sale_Person_ID) AS Number_of_Sales_Persons
    FROM promo_sales
    GROUP BY Department
);
GO

-- Calling the UDF
-- Getting the department summary
SELECT * FROM dbo.GetDepartmentSummary();
-- Getting the summary for cosmetics department
SELECT * FROM dbo.GetDepartmentSummary() WHERE Department = 'Cosmetics';
-- Getting the summary for departments whose total sales over 2000K USD
SELECT * FROM dbo.GetDepartmentSummary() WHERE Total_Sales > 2000;
-- Getting the summary for department with highest total sales amount
SELECT TOP 1 * FROM dbo.GetDepartmentSummary()
ORDER BY Total_Sales DESC;
-- Adding the Avg_Sales_Per_Person to the summary
SELECT 
    Department, 
    Total_Sales, 
    Number_of_Sales_Persons,
    Total_Sales / CAST(Number_of_Sales_Persons AS FLOAT) AS Avg_Sales_Per_Person
FROM dbo.GetDepartmentSummary();
```

可以调用表值 UDF 来检索部门摘要，按特定标准筛选，或执行其他操作。

![图片由作者提供](img/7e7b99daf14c450bd8f8f02c08bcf472.png)

图片由作者提供

第二个任务是获取部门摘要，但这次摘要包括每人平均销售额和每个部门的奖金。后来，公司管理层决定更改奖金规则 - 销售额超过 2000K 美元的部门将提高 10%的奖金率。与第一个任务不同，该任务将使用**多语句表值函数**来完成。

**内联表值函数**和**多语句表值函数**之间的关键区别可以从以下两个主要领域观察到：

· **逻辑复杂性：**内联表值函数包含单个查询且不需要`BEGIN...END`块，这对于简单的逻辑来说很理想，而多语句表值函数使用`BEGIN...END`块来容纳多个 SQL 语句和更复杂的逻辑。

· **性能:** SQL 服务器查询优化器将内联表值 UDF 视为调用查询的一部分，这通常会导致更快的性能。另一方面，多语句表值 UDF 必须在返回之前在内存中构建整个表，这可能会影响性能。

对于第二个任务，以下元素可以填充到通用结构中，以创建多语句表值 UDF：

[架构名.]函数名 -> `dbo.MultiStmt_GetDepartmentSummary` 参数 -> 无 返回类型 -> `TABLE` 函数体 -> 返回显示部门摘要的最终表

```py
CREATE FUNCTION dbo.MultiStmt_GetDepartmentSummary()
RETURNS @DeptSummary TABLE 
(
    Department VARCHAR(40),
    Total_Sales INT,
    Number_of_Sales_Persons INT,
    Avg_Sales_Per_Person DECIMAL(10, 2),
    Bonus DECIMAL(10, 2) 
)
AS
BEGIN
    -- First Statement: Initialize the table variable with department sales summary
    INSERT INTO @DeptSummary (Department, Total_Sales, Number_of_Sales_Persons, Avg_Sales_Per_Person, Bonus)
    SELECT 
        Department,
        SUM(Sales_Amount) AS Total_Sales,
        COUNT(DISTINCT Sale_Person_ID) AS Number_of_Sales_Persons,
        AVG(Sales_Amount) AS Avg_Sales_Per_Person,
        SUM(Sales_Amount) * 0.2 AS Bonus
    FROM promo_sales
    GROUP BY Department;  

    -- Second Statement: Update rows in the table variable
    UPDATE @DeptSummary
    SET Bonus = Bonus * 1.1  
    WHERE Total_Sales > 2000;

    -- Return the final table
    RETURN;
END;
GO

-- Usage:
SELECT * FROM dbo.MultiStmt_GetDepartmentSummary();
```

![作者提供的图片](img/cd4cf7aa9d090a5bda20593db3e23f07.png)

作者提供的图片

* * *

## 表 UDF 与存储过程的区别

对于 SQL UDF 新手来说，经常将 **表 UDF** 与 **存储过程** 混淆，因为它们通常看起来很相似，有时可以执行相同的功能。一个 **存储过程** 是预编译的 SQL 语句集合，可以作为一个单元执行并生成结果集。

表函数与存储过程之间的关键区别是：

· **返回类型:** 表 UDF 总是返回一个表，而存储过程返回结果集。

· **灵活性:** 存储过程比表 UDF 更灵活，因为它们允许更广泛的 SQL 语句和操作。

· **参数:** 表 UDF 只允许输入参数，而存储过程接受输入和输出参数。

· **用法:** 表 UDF 通常用于 SQL 查询，而存储过程有更多使用场景——它们可以从其他过程、脚本或应用程序中调用。

· **性能:** 存储过程通常比表 UDF 有更好的性能，因为它们是预编译并针对执行进行优化的。

尽管存在差异，存储过程在 SQL Server 中可以执行与表 UDF 相似的任务。以下是用存储过程作为多语句表值 UDF 完成第二个任务的语法，以获取部门摘要。

```py
-- Creating the stored procedure to achieve the same functionality
CREATE PROCEDURE dbo.GetDepartmentSummary_Proc
AS
BEGIN
    -- Create a temporary table to store the department summary
    CREATE TABLE #DeptSummary 
    (
        Department VARCHAR(40),
        Total_Sales INT,
        Number_of_Sales_Persons INT,
        Avg_Sales_Per_Person DECIMAL(10, 2),
        Bonus DECIMAL(10, 2)
    );

    -- First Statement: Insert department summary into the temporary table
    INSERT INTO #DeptSummary (Department, Total_Sales, Number_of_Sales_Persons, Avg_Sales_Per_Person, Bonus)
    SELECT 
        Department,
        SUM(Sales_Amount) AS Total_Sales,
        COUNT(DISTINCT Sale_Person_ID) AS Number_of_Sales_Persons,
        AVG(Sales_Amount) AS Avg_Sales_Per_Person,
        SUM(Sales_Amount) * 0.2 AS Bonus
    FROM promo_sales
    GROUP BY Department;

    -- Second Statement: Update rows in the temporary table 
    SET Bonus = Bonus * 1.1  
    WHERE Total_Sales > 2000;

    -- Return the final table
    SELECT * FROM #DeptSummary;

    -- Clean up: Drop the temporary table
    DROP TABLE #DeptSummary;
END;
GO

-- Usage:
EXEC dbo.GetDepartmentSummary_Proc;
```

它产生的结果与 Table UDF `MultiStmt_GetDepartmentSummary` 完全相同。

* * *

## 结论

本文详细解释了 SQL UDF。通过关注 SQL Server 环境，本教程不仅介绍了从头创建 UDF 的通用结构，还讨论了缩放 UDF、内联表值函数和多语句表值函数之间的相似性和区别，并使用用例和语法进行说明。此外，本文还解决了一些常见的误解，并详细阐述了表 UDF 与存储过程之间的区别。希望这篇文章能帮助您有效地在 SQL 开发中应用 UDF。欢迎提出评论和建议！
