# 数据科学所需的 SQL 知识

> 原文：[`towardsdatascience.com/sql-knowledge-you-need-for-data-science-5cf0c15515e4`](https://towardsdatascience.com/sql-knowledge-you-need-for-data-science-5cf0c15515e4)

* * *

根据 365DataScience[文章](https://365datascience.com/career-advice/data-scientist-job-outlook/)，该文章调查了 1,000 个 LinkedIn 数据科学职位发布，其中 60%要求具备 SQL 技能。

*这告诉我们什么？*

好吧，如果数据科学家想要增加获得工作的机会，SQL 是一项必备技能。

在这篇文章中，我将讨论你为了获得入门级数据科学职位所需具备的 SQL 知识，并提供一些在我学习 SQL 时对我有帮助的资源和建议。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FT60XcVStwto%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DT60XcVStwto&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FT60XcVStwto%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FT60XcVStwto%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DT60XcVStwto&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FT60XcVStwto%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## 知识

根据我的经验，对于许多入门级数据科学职位来说，你不需要成为 SQL 的专家；你只需要知道如何查询并获取你需要分析以及构建机器学习模型的数据。

例如，创建 ETL（提取、转换、加载）管道和管理数据库通常是数据科学家职责之外的工作，这更多是数据工程师的工作。然而，如果你对这些类型的事情感兴趣，这不应该阻止你学习它们！

### 概述

首先，你应该了解关系数据库和不同类型的 SQL 版本。我并不是说你需要学习这些版本；只是理解它们之间的差异以及为什么存在某些版本。把这当作在深入主要内容之前的一些初步阅读！

根据我的经验，我建议学习 MySQL 或 PostgreSQL，因为这些都是整个行业中应用最广泛的。然而，所有 SQL 版本中的语法和函数都是相同的，所以你不必过于担心这一点。如果你学会了其中一个，其他的就相对容易掌握了，所以不要过度思考。

> 如果你感兴趣，想了解不同 SQL 版本的差异，请参阅[这篇文章](https://www.nobledesktop.com/learn/sql/the-many-flavors-of-sql-a-guide-to-relational-databases)。

### 基本功能

老实说，我在日常工作中 95%的时间都在使用基本的 SQL 函数进行查询。正如我之前所说，作为数据科学家，我主要使用 SQL 来获取数据和进行基本转换。

实际上，我在 Pandas 中进行更复杂的数据转换和数据操作，因为它更容易通过单元和集成测试进行测试。

无论如何，你应该知道的最重要的 SQL 命令是：

> 对于所有这些命令，我都提供了使用假想的 `Employees` 表执行它们的示例。

**SELECT* FROM**（标准查询）

```py
SELECT * FROM Employees
```

这个命令从表中选择列。`*` 命令从 `Employees` 表中获取所有列。

**ALTER, INSERT, CREATE**（修改表）

```py
-- CREATE table
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName NVARCHAR(50),
    LastName NVARCHAR(50),
    BirthDate DATE,
    Salary DECIMAL(10, 2)
);

-- INSERT a new record into the Employees table
INSERT INTO Employees (EmployeeID, FirstName, LastName, BirthDate, Salary)
VALUES (1, 'John', 'Doe', '1980-01-01', 50000.00);

-- ALTER the Employees table to add a new column
ALTER TABLE Employees
ADD Department VARCHAR(50);
```

在这里，我们创建一个名为 `Employees` 的表，并定义列及其主键。然后，我们使用 `INSERT INTO` 向这个数据框添加一行。最后，我们使用 `ALTER` 命令向表中添加一个名为 Department 的新列。

**GROUP BY, ORDER BY**

```py
-- GROUP BY
SELECT Department, COUNT(*) AS NumberOfEmployees
FROM Employees
GROUP BY Department;

-- ORDER BY
SELECT * FROM Employees
ORDER BY LastName ASC, FirstName ASC;
```

这些命令相当直观。`ORDER BY` 命令只是对表中的一列进行排序，而 `GROUP BY` 命令只是按列进行聚合。在这里，我们按部门进行员工计数。

**WHERE, AND, OR, BETWEEN, IN, HAVING**（过滤表）

```py
-- WHERE, AND, and OR
SELECT * FROM Employees
WHERE Salary > 40000 AND Department = 'Sales';

-- BETWEEN
SELECT * FROM Employees
WHERE BirthDate BETWEEN '1970-01-01' AND '1990-12-31';

-- IN
SELECT * FROM Employees
WHERE Department IN ('Sales', 'HR');

-- GROUP BY and HAVING
SELECT Department, AVG(Salary) AS AverageSalary
FROM Employees
GROUP BY Department
HAVING AVG(Salary) > 45000;
```

`WHERE` 和 `HAVING` 命令通过一列来过滤数据框。在这个例子中，我们通过薪水、生日和部门进行过滤。

**AVG, COUNT, MIN, MAX, SUM**（聚合函数）

```py
-- AVG, COUNT, MIN, MAX, SUM
SELECT 
    AVG(Salary) AS AverageSalary,
    COUNT(EmployeeID) AS NumberOfEmployees,
    MIN(Salary) AS MinimumSalary,
    MAX(Salary) AS MaximumSalary,
    SUM(Salary) AS TotalSalary
FROM Employees;s
```

这些命令从数据集中创建统计信息，这个返回值只有一行，包含平均薪水、总员工数、最低薪水、最高薪水和总薪水。

**DISTINCT**

```py
SELECT DISTINCT Department FROM Employees;
```

如果某一列中有重复条目，`DISTINCT` 命令将只获取唯一值。

**DATEADD, DATEDIFF, DATEPART**（日期和时间函数）

```py
-- DATEADD: Add one year to the birthdate
SELECT EmployeeID, FirstName, LastName, DATEADD(year, 1, BirthDate) AS BirthDatePlusOneYear
FROM Employees;

-- DATEDIFF: Calculate age of employees
SELECT EmployeeID, FirstName, LastName, DATEDIFF(year, BirthDate, GETDATE()) AS Age
FROM Employees;

-- DATEPART: Extract the year of birth
SELECT EmployeeID, FirstName, LastName, DATEPART(year, BirthDate) AS BirthYear
FROM Employees;
```

在这里，`DATEADD` 函数是将生日增加一年，`DATEDIFF` 函数是获取员工生日和当前日期之间的年差，而 `DATEPART` 函数是从生日中获取出生年份。

**CASE**（在其他语言中基本上是 if-else 语句）

```py
SELECT EmployeeID, FirstName, LastName, 
    CASE 
        WHEN Salary > 60000 THEN 'High'
        WHEN Salary BETWEEN 40000 AND 60000 THEN 'Medium'
        ELSE 'Low'
    END AS SalaryCategory
FROM Employees;
```

`CASE` 的作用类似于条件 if-else。在这种情况下（没有开玩笑），如果薪水超过 60,000 则为 "高"，在 40,000 到 60,000 之间为 "中"，否则为 "低"。

> 为了清楚起见，我制作的这些完全随机的过滤器不应该被认真对待。

**FULL JOIN, LEFT JOIN, RIGHT JOIN, INNER JOIN, UNION**（所有类型的连接）

```py
-- INNER JOIN
SELECT e.EmployeeID, e.FirstName, e.LastName, d.DepartmentName
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DepartmentID;

-- LEFT JOIN
SELECT e.EmployeeID, e.FirstName, e.LastName, d.DepartmentName
FROM Employees e
LEFT JOIN Departments d ON e.DepartmentID = d.DepartmentID;

-- RIGHT JOIN
SELECT e.EmployeeID, e.FirstName, e.LastName, d.DepartmentName
FROM Employees e
RIGHT JOIN Departments d ON e.DepartmentID = d.DepartmentID;

-- FULL JOIN
SELECT e.EmployeeID, e.FirstName, e.LastName, d.DepartmentName
FROM Employees e
FULL JOIN Departments d ON e.DepartmentID = d.DepartmentID;

-- UNION
SELECT FirstName, LastName FROM Employees
UNION
SELECT FirstName, LastName FROM Managers;
```

`JOIN` 命令简单地将两个表在共同的列和 id 上连接起来。请参阅[这里](https://www.w3schools.com/sql/sql_join.asp)了解不同类型及其底层操作的视觉解释。

连接操作可能是最棘手的，所以请确保你理解它们！我仍然会犯错误，在我第一份工作中就因为它们而有过糟糕的经历，但我已经在这方面变得更好，能够更好地捕捉到它们。所以，不要像我一样，要彻底地学习它们！

* * *

了解所有这些基本函数可能使你能够通过任何包含 SQL 练习的入门级数据科学面试。

### 高级函数

一旦你掌握了基础知识，投入更多时间学习一些更高级的函数是值得的。我在日常工作中经常使用其中的一些，因此它们非常有用，尤其是在构建大型数据集时，因为 SQL 仓库中的计算时间比 Python 快得多。

**公用表达式表 (CTE) 和子查询**

```py
-- Common Table Expression (CTE)
WITH SalesCTE AS (
    SELECT EmployeeID, SUM(SalesAmount) AS TotalSales
    FROM Sales
    GROUP BY EmployeeID
)
SELECT e.EmployeeID, e.FirstName, e.LastName, s.TotalSales
FROM Employees e
JOIN SalesCTE s ON e.EmployeeID = s.EmployeeID;

-- Subquery
SELECT EmployeeID, FirstName, LastName, Salary
FROM Employees
WHERE Salary > (SELECT AVG(Salary) FROM Employees);
```

这里发生的事情是我们创建了一个名为 `SalesCTE` 的新表，然后我们将这个新表与 `Employees` 表连接起来。这是一个 CTE（公用表达式表）的例子。

子查询并不是创建一个新表，而是从一个表中提取一个值来过滤。在这种情况下，它是平均薪水。

**用户定义函数 (UDFs)**

```py
CREATE FUNCTION dbo.GetEmployeeFullName(@EmployeeID INT)
RETURNS NVARCHAR(100)
AS
BEGIN
    DECLARE @FullName NVARCHAR(100);
    SELECT @FullName = FirstName + ' ' + LastName
    FROM Employees
    WHERE EmployeeID = @EmployeeID;
    RETURN @FullName;
END;

-- Using the UDF
SELECT dbo.GetEmployeeFullName(EmployeeID) AS FullName
FROM Employees;
```

UDFs（用户定义函数）在其他语言中的工作方式与常规函数非常相似。在这里，我们创建一个函数，该函数获取员工的完整姓名并将其返回为单列。

**窗口函数 (RANK, ROW_NUMBER, DENSE_RANK)**

```py
-- ROW_NUMBER
SELECT EmployeeID, FirstName, LastName, Salary,
    ROW_NUMBER() OVER (PARTITION BY Department ORDER BY Salary DESC) AS RowNum
FROM Employees;

-- RANK
SELECT EmployeeID, FirstName, LastName, Salary,
    RANK() OVER (PARTITION BY Department ORDER BY Salary DESC) AS Rank
FROM Employees;

-- DENSE_RANK
SELECT EmployeeID, FirstName, LastName, Salary,
    DENSE_RANK() OVER (PARTITION BY Department ORDER BY Salary DESC) AS DenseRank
FROM Employees;
```

窗口函数在多个行上执行与当前分析行相关的计算。

所以在这种情况下，我们使用 `ROW_NUMBER()` 函数根据员工在其相应部门的薪水进行编号。

`RANK()` 做类似的事情，并按每个部门的薪水对员工进行排名。

`DENSE_RANK()` 类似，但如果两个员工有相同的薪水，他们的排名相同。

**字符串操作和正则表达式**

```py
-- String operations: CONCAT, SUBSTRING, REPLACE, etc.
SELECT 
    CONCAT(FirstName, ' ', LastName) AS FullName,
    SUBSTRING(FirstName, 1, 1) AS FirstInitial,
    REPLACE(LastName, 'a', 'o') AS ModifiedLastName
FROM Employees;

-- Regex using LIKE
SELECT EmployeeID, FirstName, LastName
FROM Employees
WHERE FirstName LIKE 'J%'; -- First name starts with 'J'

-- Regex using PATINDEX (SQL Server)
SELECT EmployeeID, FirstName, LastName
FROM Employees
WHERE PATINDEX('%[0-9]%', LastName) > 0; -- Last name contains a digit
```

`CONCAT` 将两个字符串合并在一起，`SUBSTRING` 过滤字符串，`REPLACE` 替换字符串中的字母。

通过 `LIKE 'J%'` 获取对应列中以 J 开头的值。

最后，`PATINDEX('%[0-9]%', LastName) > 0` 这是一个模式索引搜索，用于在 `LastName` 中找到 0 到 9 之间的任何数字的第一个出现。

* * *

还有许多其他东西要学习，但这些高级技术是我作为数据科学家最常使用的技术。我相信根据你的行业和组织，还会有其他事情出现。

> SQL 不是一个庞大的语言，但[这里](https://docs.singlestore.com/db/v7.6/reference/sql-reference/sql-functions-list/)仍然有大量的函数。如果你感兴趣，请查看这里以获取完整列表。

### 其他事项

如果你手头有更多时间，你可以尝试学习围绕 SQL 的基础设施，例如 SQL 服务器、数据库管理、数据仓库、数据平台扩展、查询优化和构建 ETL 管道。

> 上面的列表中的大部分都是数据工程角色的部分。如果你对此感兴趣，[这篇博客](https://medium.com/datavidhya/roadmap-for-data-engineering-2024-af7ea4ead400)提供了一个如何成为数据工程师的优秀路线图。

说实话，我对这些主题没有深入的了解，因为这些是数据工程师比数据科学家更关注的事情。但如果它们对你来说很有趣，请随意学习它们！我也计划在将来某个时候介绍它们，因为这将使我成为一个更全面的数据科学家，并增加我的价值。但是，正如我经常说的，你不可能学会所有东西！

## 资源

关于资源，我在学习 SQL 时使用了[W3Schools](https://www.w3schools.com/sql/default.asp)和[Tutorialspoint](https://www.tutorialspoint.com/sql/index.htm)。它们是完全免费的，并且真正很好地涵盖了基础知识。我更喜欢把它们看作是参考文本，而不是完整的课程，但如果你是初学者，它们是一个很好的起点，并且包含供你练习的练习题。

> [**SQL 教程**](https://www.w3schools.com/sql/default.asp)
> 
> [**SQL 教程**](https://www.tutorialspoint.com/sql/index.htm)

如果你想在课程之外进行更多练习，那么像 Hacker Rank 和[Leetcode](https://leetcode.com/studyplan/top-sql-50/)这样的网站是很好的。在我感到舒适回答入门级面试问题之前，我在 Hacker Rank 上做了大约 50 个 SQL 问题。

我不会太担心这个数字；它可能比你预期的 50 个问题多或少；专注于理解，当你感到舒适时，你就会知道。

> [**解决 SQL 代码挑战**](https://www.hackerrank.com/domains/sql)

## 建议

我会给刚开始学习 SQL 的人提供的三条主要建议是：

1.  不要担心或浪费太多时间挑选“正确”的课程；选择你喜欢的，然后开始。作为一个初学者，任何入门课程都会有所帮助，并且很可能会涵盖相同的话题。

1.  每天练习，并确保你做练习题来理解 SQL；一万小时规则（一万次迭代规则）在这里适用，就像在其他所有事情上一样。

1.  有耐心，我保证一切最终都会慢慢理解。你不可能在一天之内学会所有东西或掌握 SQL，但你可以用两周的时间学习足够的 SQL 知识，以获得一个入门级职位。这正是我所做的，你可以在下面的帖子中阅读我整个 SQL 之旅。

> [**两周内从零开始学习 SQL**](https://towardsdatascience.com/how-i-learned-sql-in-2-weeks-from-scratch-b78040f4e2c1)

* * *

我希望这篇文章已经给了你足够的 SQL 知识，让你能够获得那个入门级的数据科学职位！你需要的 SQL 技能没有 Python 那么广泛，而且由于 SQL 稍微容易管理且语言规模较小，它们应该需要更少的时间来学习，但无论如何，它们仍然是必不可少的。

## 另一件事！

我有一个免费的通讯，**[Dishing the Data](https://dishingthedata.substack.com/)**，我在那里分享成为更好的数据科学家每周的小贴士，我在该领域的总体经验，以及我过去一周的一些想法。

> [**Dishing The Data | Egor Howell | Substack**](https://newsletter.egorhowell.com/)

## 与我联系！

+   **[LinkedIn](https://www.linkedin.com/in/egorhowell/)**, **[X (Twitter)](https://twitter.com/EgorHowell)**, 或 **[Instagram](https://www.instagram.com/egorhowell/)**。

+   我的**[YouTube](https://www.youtube.com/@egorhowell) [频道](https://www.youtube.com/@egorhowell)**，学习技术数据科学和机器学习概念！
