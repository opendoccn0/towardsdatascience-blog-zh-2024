# SQL 解释：排名分析

> 原文：[`towardsdatascience.com/sql-explained-ranking-analytics-d545fc4c4a5c`](https://towardsdatascience.com/sql-explained-ranking-analytics-d545fc4c4a5c)

如果您有使用流行的 RDBMS 管理系统（如 Oracle、SQL Server、Postgres 等）的经验，您可能在某个阶段遇到过分析函数，有时也称为窗口函数。

分析功能允许您在数据集的行组内计算聚合和排名序列。如果您曾想过是否值得花时间学习和使用分析函数，我可以告诉您，答案是肯定的**是的**。它们非常有用，并允许 SQL 执行在没有它们的情况下难以甚至不可能完成的事情。

在本文中，我们将集中讨论一种称为排名函数的特定分析类别，通过检查 SQL 中最常见的四种排名技术。我们将解释它们是什么，并提供它们如何使用的示例。

### 排名分析语法

在大多数现代 SQL 方言中，排名分析函数的一般格式是，

> rank | dense_rank | row_number() | ntile over(partition_by_clause order_by_clause windowing_clause)

让我们依次简要地看一下上述语句的每一部分。

### RANK | DENSE_RANK| ROW_NUMBER() | NTILE

这些是排名函数的名称，大多数 SQL 支持四个函数，如所示。我们将在稍后详细介绍每个单独的排名函数。

### **OVER(…)**

`over`关键字是**必需的**，表示分组定义的开始，即您正在对数据表中的哪些行进行排名。

**PARTITION_BY_CLAUSE**

`partition_by_clause`是可选的，包含您数据集中要按其分组的一列或多列的名称。如果省略，SQL 在运行排名函数时将考虑表中的所有记录。

**ORDER_BY_CLAUSE**

这个`order_by_clause`指定了在排名之前如何对构成分组的列进行排序。

**WINDOWING_CLAUSE**

在任何特定的分组中，`windowing_clause`定义了排名函数要操作的记录范围**相对于**当前行。

窗口函数有两种不同的类型，

+   行窗口，即从当前记录回溯和/或向前查看的一行或多行。

+   一个范围窗口，它定义了一个要从当前行的值中减去或添加的值，以定义行范围。

常见的窗口框架包括：

+   ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW（如果没有给出，则为默认值）

+   ROWS BETWEEN X PRECEDING AND CURRENT ROW

+   ROWS BETWEEN CURRENT ROW AND X FOLLOWING

+   无界前置与无界后置之间的范围

我添加了这个关于`WINDOWING_CLAUSE`的解释，以完善内容，但说实话，你不太可能在日常工作中经常需要使用它。99%的情况下，默认值就足够了。事实上，通常，排名分析函数根本不使用`windowing_clause`。

仅用文字来解释排名分析有点困难，所以最好的办法是给你展示一些它们的使用示例。

### 设置测试环境。

我使用 Oracle 的实时 SQL 网站来运行我的测试。我在之前写的关于在 SQL 中使用分组集、Rollup 和 Cube 的文章中解释了如何获取访问权限并使用这项服务。设置和使用都是完全免费的。那篇文章的链接在下面。

> [**SQL 解释：分组集、Rollup 和 Cube**](https://towardsdatascience.com/sql-explained-grouping-sets-rollup-and-cube-a097456fb9a2)

### 样本表创建与填充

我们只需要一个表来展示我们的示例，我们的数据集基于学生和他们所学的科目测试分数。该表包括学生 ID、学生姓名、科目和分数。

```py
CREATE TABLE student_scores (
    student_id INT,
    student_name VARCHAR(50),
    subject VARCHAR(50),
    score INT
);

INSERT INTO student_scores VALUES (1, 'Alice', 'Math', 95);
INSERT INTO student_scores VALUES (2, 'Bob', 'Math', 85);
INSERT INTO student_scores VALUES (3, 'Charlie', 'Math', 90);
INSERT INTO student_scores VALUES (4, 'David', 'Math', 80);
INSERT INTO student_scores VALUES (5, 'Eva', 'Math', 70);
INSERT INTO student_scores VALUES (6, 'Frank', 'Science', 88);
INSERT INTO student_scores VALUES (7, 'Grace', 'Science', 92);
INSERT INTO student_scores VALUES (8, 'Hannah', 'Science', 85);
INSERT INTO student_scores VALUES (9, 'Ivy', 'Science', 90);
INSERT INTO student_scores VALUES (10, 'Jack', 'Science', 82);
INSERT INTO student_scores VALUES (11, 'Kate', 'History', 78);
INSERT INTO student_scores VALUES (12, 'Leo', 'History', 88);
INSERT INTO student_scores VALUES (13, 'Mia', 'History', 84);
INSERT INTO student_scores VALUES (14, 'Nina', 'History', 90);
INSERT INTO student_scores VALUES (15, 'Oscar', 'History', 92);
```

```py
select * from student_scores;

+------------+--------------+---------+-------+
| student_id | student_name | subject | score |
+------------+--------------+---------+-------+
|          1 | Alice        | Math    |    95 |
|          2 | Bob          | Math    |    85 |
|          3 | Charlie      | Math    |    90 |
|          4 | David        | Math    |    80 |
|          5 | Eva          | Math    |    70 |
|          6 | Frank        | Science |    88 |
|          7 | Grace        | Science |    92 |
|          8 | Hannah       | Science |    85 |
|          9 | Ivy          | Science |    90 |
|         10 | Jack         | Science |    82 |
|         11 | Kate         | History |    78 |
|         12 | Leo          | History |    88 |
|         13 | Mia          | History |    84 |
|         14 | Nina         | History |    90 |
|         15 | Oscar        | History |    92 |
+------------+--------------+---------+-------+

15 rows selected.
```

现在我们有了数据，我们可以展示排名函数。

**RANK**

`rank`函数允许你为表中的行分配一个连续的整数编号，但你应该意识到，使用`rank`时，序列号不一定连续。

我喜欢这样想：想象奥运短跑中的运动员。如果两名运动员在第一名的位置上并列，他们都会被分配第一名并赢得金牌。然而，下一个到达的运动员不会被分配第二名，他们将被授予第三名（即铜牌）。

正如以下示例中清楚地看到的那样，这正是`rank`分配序列号的方式。

```py
select subject, student_name, rank() over(order by subject) rnk  
from student_scores;

+---------+--------------+-----+
| subject | student_name | rnk |
+---------+--------------+-----+
| History | Kate         |   1 |
| History | Leo          |   1 |
| History | Mia          |   1 |
| History | Nina         |   1 |
| History | Oscar        |   1 |
| Math    | Alice        |   6 |
| Math    | Bob          |   6 |
| Math    | Charlie      |   6 |
| Math    | David        |   6 |
| Math    | Eva          |   6 |
| Science | Frank        |  11 |
| Science | Grace        |  11 |
| Science | Hannah       |  11 |
| Science | Ivy          |  11 |
| Science | Jack         |  11 |
+---------+--------------+-----+

15 rows selected.
```

对于一个更实际的使用案例，我们可以展示每个主题按最高分排名的分数。

```py
SELECT student_name, subject, score,
       RANK() OVER (PARTITION BY subject ORDER BY score DESC) AS rank
FROM student_scores;

+--------------+---------+-------+------+
| student_name | subject | score | rank |
+--------------+---------+-------+------+
| Alice        | Math    |    95 |    1 |
| Charlie      | Math    |    90 |    2 |
| Bob          | Math    |    85 |    3 |
| David        | Math    |    80 |    4 |
| Eva          | Math    |    70 |    5 |
| Oscar        | History |    92 |    1 |
| Nina         | History |    90 |    2 |
| Leo          | History |    88 |    3 |
| Mia          | History |    84 |    4 |
| Kate         | History |    78 |    5 |
| Grace        | Science |    92 |    1 |
| Ivy          | Science |    90 |    2 |
| Frank        | Science |    88 |    3 |
| Hannah       | Science |    85 |    4 |
| Jack         | Science |    82 |    5 |
+--------------+---------+-------+------+

15 rows selected.
```

注意，排名在每个主题分组开始时会重置。以我们上面的数据集作为输入，很容易调整它，以突出每个主题中的最高分。

```py
select * from
    (
    SELECT student_name, subject, score,
           RANK() OVER (PARTITION BY subject ORDER BY score DESC) AS rank
    FROM student_scores
    )
where rank = 1

+--------------+---------+-------+------+
| student_name | subject | score | rank |
+--------------+---------+-------+------+
| Alice        | Math    |    95 |    1 |
| Oscar        | History |    92 |    1 |
| Grace        | Science |    92 |    1 |
+--------------+---------+-------+------+

3 rows selected.
```

### **DENSE_RANK**

`dense_rank`函数与`rank`函数类似，因为它也允许你为行分配一个连续的编号。不同之处在于，`dense*rank*`**保证**没有间隔的数字序列。

继续我们的奥运比赛类比，在`dense_rank`条件下，两个并列的选手仍然会赢得金牌，但下一个到达的人将被认为是第二名，并获得银牌。

如果我们在上面的第一个排名 SQL 中用`dense_rank`替换`rank`，就可以清楚地看到我所说的意思。

```py
select subject, student_name,dense_rank() over(order by subject) rnk  
from student_scores;

+---------+--------------+-----+
| subject | student_name | rnk |
+---------+--------------+-----+
| History | Kate         |   1 |
| History | Leo          |   1 |
| History | Mia          |   1 |
| History | Nina         |   1 |
| History | Oscar        |   1 |
| Math    | Alice        |   2 |
| Math    | Bob          |   2 |
| Math    | Charlie      |   2 |
| Math    | David        |   2 |
| Math    | Eva          |   2 |
| Science | Frank        |   3 |
| Science | Grace        |   3 |
| Science | Hannah       |   3 |
| Science | Ivy          |   3 |
| Science | Jack         |   3 |
+---------+--------------+-----+
15 rows selected.
```

关于`dense*rank`没有太多可说的。如果你绝对**必须**有没有间隔的排名序列，只需将其用于替代`rank`分析即可。

### **ROW_NUMBER**

row_number 分析函数为每个分区内的每一行分配一个唯一的整数值。表面上，这听起来像其他两个排名函数，但关键区别在于，在分区内的“平局”记录会被分配不同的排名，并且每个分区内的排名是唯一的，且没有间隔。

再次，使用我们的奥运比赛类比，只有一名已故的热身运动员会赢得金牌，另一名会赢得银牌，而下一个到达的人会赢得铜牌。以下是一个示例。

```py
SELECT student_name, subject, score,
       ROW_NUMBER() OVER (ORDER BY score DESC) AS rn
FROM student_scores;

+--------------+---------+-------+----+
| student_name | subject | score | rn |
+--------------+---------+-------+----+
| Alice        | Math    |    95 |  1 |
| Grace        | Science |    92 |  2 |
| Oscar        | History |    92 |  3 |
| Ivy          | Science |    90 |  4 |
| Nina         | History |    90 |  5 |
| Charlie      | Math    |    90 |  6 |
| Frank        | Science |    88 |  7 |
| Leo          | History |    88 |  8 |
| Bob          | Math    |    85 |  9 |
| Hannah       | Science |    85 | 10 |
| Mia          | History |    84 | 11 |
| Jack         | Science |    82 | 12 |
| David        | Math    |    80 | 13 |
| Kate         | History |    78 | 14 |
| Eva          | Math    |    70 | 15 |
+--------------+---------+-------+----+

15 rows selected.
```

您可以看到，尽管格蕾丝和奥斯卡在他们的科目中得分相同，但格蕾丝的排名高于奥斯卡。由于他们的按分数排序是非确定性的，这也意味着他们的排名也是非确定性的。如果您再次运行上述相同的查询，他们可能的位置，因此他们的排名值可能会颠倒。

注意，因为我们没有在 over() 子句中指定分区，所以排名应用于整个数据集，因此记录编号从 1 开始，每次递增 1，直到所有记录都被处理。

在我们的最终示例中，我们将使用 row_number() 来展示使用分区子句可以非常有用，如果您需要去重数据表。首先，我们需要创建更多的数据来操作。我将简单地为凯特、爱丽丝和奥斯卡三名学生插入重复的行。

```py
insert into student_scores select * from student_scores
where student_name in ('Alice','Kate','Oscar');

select * 
from student_scores;
+------------+--------------+---------+-------+
| student_id | student_name | subject | score |
+------------+--------------+---------+-------+
|          1 | Alice        | Math    |    95 |
|          1 | Alice        | Math    |    95 |
|          2 | Bob          | Math    |    85 |
|          3 | Charlie      | Math    |    90 |
|          4 | David        | Math    |    80 |
|          5 | Eva          | Math    |    70 |
|          6 | Frank        | Science |    88 |
|          7 | Grace        | Science |    92 |
|          8 | Hannah       | Science |    85 |
|          9 | Ivy          | Science |    90 |
|         10 | Jack         | Science |    82 |
|         11 | Kate         | History |    78 |
|         11 | Kate         | History |    78 |
|         12 | Leo          | History |    88 |
|         13 | Mia          | History |    84 |
|         14 | Nina         | History |    90 |
|         15 | Oscar        | History |    92 |
|         15 | Oscar        | History |    92 |
+------------+--------------+---------+-------+

18 rows selected.
```

现在，通过使用 row*number() 对学生姓名进行排名并选择排名大于 1 的任何记录，我们有效地* **识别数据表中的重复记录**_。以下是执行此操作的 SQL 语句。

```py
WITH RankedScores AS (
    SELECT student_id, student_name, subject, score,
           ROW_NUMBER() OVER (PARTITION BY student_id, 
           student_name, subject, score ORDER BY student_id) AS rn
    FROM student_scores
)
SELECT student_id, student_name, subject, score
FROM RankedScores
WHERE rn > 1;

+------------+--------------+---------+-------+
| student_id | student_name | subject | score |
+------------+--------------+---------+-------+
|          1 | Alice        | Math    |    95 |
|         11 | Kate         | History |    78 |
|         15 | Oscar        | History |    92 |
+------------+--------------+---------+-------+

3 rows selected.
```

我们可以使用这些已识别的记录来去重我们的表。以下是如何使用它们进行原地删除以恢复我们原始数据集的示例。

```py
DELETE FROM student_scores
WHERE rowid IN (
    SELECT rid
    FROM (
        SELECT rowid AS rid,
               ROW_NUMBER() OVER (PARTITION BY student_id, 
               student_name, subject, score ORDER BY student_id) AS rn
        FROM student_scores
    )
    WHERE rn > 1
);

3 row(s) deleted.

SELECT * FROM student_scores;

+------------+--------------+---------+-------+
| student_id | student_name | subject | score |
+------------+--------------+---------+-------+
|          1 | Alice        | Math    |    95 |
|          2 | Bob          | Math    |    85 |
|          3 | Charlie      | Math    |    90 |
|          4 | David        | Math    |    80 |
|          5 | Eva          | Math    |    70 |
|          6 | Frank        | Science |    88 |
|          7 | Grace        | Science |    92 |
|          8 | Hannah       | Science |    85 |
|          9 | Ivy          | Science |    90 |
|         10 | Jack         | Science |    82 |
|         11 | Kate         | History |    78 |
|         12 | Leo          | History |    88 |
|         13 | Mia          | History |    84 |
|         14 | Nina         | History |    90 |
|         15 | Oscar        | History |    92 |
+------------+--------------+---------+-------+

15 rows selected. 
```

### NTILE

`ntile` 函数允许您将数据集划分为大小大致相等的记录组。这些组被称为“瓦片”，同一瓦片内的所有条目都被分配相同的排名。

在下面的示例中，我们希望根据学生分数将我们的表细分为 4 个分组。换句话说，每个分组（或瓦片）应在实际数据集的范围内具有大致相似的分数。

每个分组中的记录数事先并不知道。如您所见，我们在输出中得到了请求的瓦片数，但其中两个包含 3 条记录，另外两个分别包含 4 和 5 条记录。SQL 保证的只是，***如果可能的话***，它将返回请求的瓦片数。

```py
SELECT 
    student_name,
    subject,
    score,
    NTILE(4) OVER (ORDER BY score) AS tile_rank
FROM 
    student_scores;

+--------------+---------+-------+------------+
| student_name | subject | score | tile_rank  |
+--------------+---------+-------+------------+
| Eva          | Math    |    70 |          1 |
| Kate         | History |    78 |          1 |
| David        | Math    |    80 |          1 |
| Jack         | Science |    82 |          2 |
| Mia          | History |    84 |          2 |
| Bob          | Math    |    85 |          2 |
| Hannah       | Science |    85 |          2 |
| Frank        | Science |    88 |          3 |
| Leo          | History |    88 |          3 |
| Ivy          | Science |    90 |          3 |
| Nina         | History |    90 |          3 |
| Charlie      | Math    |    90 |          3 |
| Grace        | Science |    92 |          4 |
| Oscar        | History |    92 |          4 |
| Alice        | Math    |    95 |          4 |
+--------------+---------+-------+------------+

 15 rows selected
```

+   `NTILE(4)` 这指定了您想要将行划分为 4 个瓦片或组。

+   `OVER (ORDER BY score)` 由于我们没有指定分区子句，这表示 SQL 想要考虑表中的所有记录作为我们的数据集，然后在那些记录中，我们按 `score` 列对它们进行排序，然后再将它们划分为四个瓦片。

### 摘要

总结来说，我强调了现代 SQL 系统中最常见的四个 SQL 排名函数，并展示了它们的使用示例。它们在任务上都有相似之处，即根据它们的相对顺序给表记录分配排名值，其中 RANK、DENSE_RANK 和 ROW_NUMBER 提供了处理平局和分配序列号的不同方法。同时，如果你需要对数据进行统计分析或分段分析，NTILE 函数就派上用场了。我强烈建议你在日常工作中尽可能多地使用这些函数，因为它们是数据分析、操作和报告的强大工具。

> _ 好的，就到这里吧。希望你觉得这篇文章有用。如果你觉得有用，请点击[这个链接](https://medium.com/@thomas_reid)查看我的个人资料页面。从那里，你可以看到我其他发布的文章，并订阅以获取我发布新内容的通知。_
> 
> 我知道现在经济困难，钱包紧张，但如果这篇文章对你真的有帮助，请考虑*[买给我一小杯威士忌](https://ko-fi.com/taupirho)。*

如果你喜欢这篇文章的内容，我认为你还会对以下文章感兴趣。

> [**SQL 解释：分组集、Rollup 和 Cube**](https://towardsdatascience.com/sql-explained-grouping-sets-rollup-and-cube-a097456fb9a2)
> 
> [**使用 Groq 和 Llama3 构建谷歌翻译的 MVP 版本**](https://ai.gopubby.com/fast-text-translation-with-groq-and-llama3-bbaa6424d4f5)
