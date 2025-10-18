# 何时使用自连接？一个实用的技巧

> 原文：[`towardsdatascience.com/when-do-you-self-join-a-handy-trick-73e9c36efc57`](https://towardsdatascience.com/when-do-you-self-join-a-handy-trick-73e9c36efc57)

### SQL 中级

![由 Unsplash 上的 Campaign Creators 提供的照片](img/cb6870fc2a43d045b0fb2caa6cd14022.png)

由 [Campaign Creators](https://unsplash.com/@campaign_creators?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上拍摄的照片

SQL 中没有所谓的自连接。请听我说。

经常情况下，数据分析师和数据工程师需要找到数据中不明显的数据模式。然而，通过使用常见的 SQL 实践，如自连接，可以生成洞察力和识别模式。

许多初学者经常难以理解自连接。他们将 SQL 中的自连接与内部或左连接等其他命令混淆。但自连接不是 SQL 中的关键字。它也不是 SQL 中的命令。

自连接就像两个表之间的正常连接（内部/左/右/外部）一样。然而，在自连接中，两个表是相同的，但通过它们的别名作为不同的表来操作。

自连接通常被认为在数据工程中是一个不好的实践。他们说使用它是危险的。但是，在某些情况下，使用自连接是实际且解决问题的最佳方式。

让我们看看一些例子：

### **分层数据：**

自连接对于处理分层数据很有用。在组织结构图中，我们可以根据经理-员工关系将表与自身连接，以找到员工报告、部门负责人等。

让我们生成一些免费数据来测试这个。

```py
create table employee
(
 employee_id int,
 employee_name varchar(10),
 EmpSSN varchar(11),
 manager_id int null,
 city varchar(20)
);

--Correct data
insert into employee values(1, 'Jack', '555-55-5555','','Kolkata');
insert into employee values (2, 'Joe', '555-56-5555',1,'Kolkata');
insert into employee values (3, 'Fred', '555-57-5555',2,'Dehli');
insert into employee values (4, 'Mike', '555-58-5555',2,'Kolkata');
insert into employee values (5, 'Cathy', '555-59-5555',2,'Dehli');
insert into employee values (6, 'Lisa', '555-70-5555',3,'Bangalore');
```

在这里，组织的员工详细信息与其经理 ID 一起存储。我们可以使用自连接来识别所有不同员工的经理。

```py
select emp.*,isnull(mgr.employee_name,'Boss') as managerName from employee emp
left join employee mgr on emp.manager_id = mgr.employee_id
```

在这里，查询通过在 manager_id = employee_id 上将相同的 **employee** 表与自身连接来返回每个员工的经理姓名。

![通过自连接返回经理姓名，图片由作者提供](img/b630491d6314c605a48e6dc0245db542.png)

通过自连接返回经理姓名，图片由作者提供

> 警告：不要忘记为**员工**表使用别名，以区分自连接的两个部分。此外，连接列应正确使用。

类似地，我们甚至可以通过递归地将 CTE 作为自连接与自身连接来找到不同的层级。

```py
WITH
 EmployeeHierarchy AS (
SELECT
 employee_id, employee_name, manager_id, 0 
AS
 level
FROM
 employee
WHERE
 manager_id = 0
UNION ALL
SELECT
 emp.employee_id, emp.employee_name, emp.manager_id, eh.level + 1
FROM
 employee emp
JOIN
 EmployeeHierarchy eh 
ON
 emp.manager_id = eh.employee_id
)
SELECT
 employee_id, employee_name, level
FROM
 EmployeeHierarchy;
```

### **产品和类别：**

这可以与分层数据相关，但这是一个特定的子集。自连接可以非常方便地识别所有产品、类别和子类别的组合。在制造业中，这可以提供组件和子组件，在电子商务中可以用来获取类似的产品或类别。

让我们通过一个例子来学习它：

**创建一个表并插入虚拟数据：**

```py
create table bom (item_id int, parent_id int null,description varchar(50), quantity int)

INSERT INTO bom (item_id, parent_id, description, quantity)
VALUES (1, NULL, 'Widget (Main Assembly)', 1),
       (2, 1, 'Gear A', 2),
       (3, 1, 'Spring B', 4),
       (4, 2, 'Screw C (Small)', 10),
       (5, 2, 'Screw C (Large)', 5),
       (6, 3, 'Nut D', 1);
```

我们创建了一个包含 item_id、parent_id、description 和 quantity 列的表。我们还从一条生产线中插入了样本数据，其中‘Widget (Main Assembly)’是父产品，Gear、Screw、nut 等是子产品。

我们可以使用自连接来识别父子关系，递归自连接可以识别完整的产品序列。

让我们通过查询和结果来回顾一下：

```py
WITH recursive_bom AS (
  SELECT item_id, parent_id, description, quantity, cast(description as nvarchar(255)) AS full_path
  FROM bom
  WHERE parent_id IS NULL  -- Starting point: Top-level items
  UNION ALL
  SELECT
    b.item_id,
    b.parent_id,
    b.description,
    b.quantity,
    cast(CONCAT(rb.full_path, '.', b.description) as nvarchar(255))  AS full_path
  FROM bom b
  INNER JOIN recursive_bom rb ON b.parent_id = rb.item_id
)
SELECT item_id, description, quantity, full_path
FROM recursive_bom
ORDER BY full_path;
```

**样本数据和输出**

![作者提供的图片](img/0033dbe03dcee97be7ad5ac2ecb384ca.png)

图片由作者提供

### **用户细分：**

在商业和数据分析中，一个重要的方面是用户细分。用户通常根据他们的购买行为、与业务的互动频率等被分类。自连接可以是一个识别交易数据中这些模式的好方法。

让我们考虑以下示例：

> 我们需要识别出在指定时间段内（7 天）返回的顾客，这对于电子商务业务来说是一个挑战。类似的挑战在互联网上也能找到，例如[这里](https://platform.stratascratch.com/coding/10322-finding-user-purchases?code_type=1)。

让我们创建一个测试表并在表中插入一些样本记录。

> 小技巧：你可以要求 ChatGpt 根据需要生成测试数据。

**创建表并插入虚拟数据：**

```py
create table ecom_tran (
tranid int,
userid int,
created_date datetime,
itemname varchar(50)
)

INSERT INTO ecom_tran (tranid, userid, created_date, itemname, price_paid)
VALUES
  (1, 201, '2024-02-23 11:45:00', 'Running Shoes'),
  (2, 202, '2024-02-24 10:00:00', 'Yoga Mat'),
  (3, 203, '2024-02-26 14:10:00', 'Water Bottle'),
  (4, 204, '2024-02-27 09:30:00', 'Gym Bag'),
  (5, 205, '2024-02-28 12:00:00', 'Protein Powder'),
  (6, 201, '2024-02-29 15:15:00', 'Phone Case'),
  (7, 206, '2024-03-01 10:45:00', 'Webcam'),
  (8, 202, '2024-03-02 16:30:00', 'Pen Drive'),
  (9, 207, '2024-03-04 12:00:00', 'Powerbank'),
  (10, 203, '2024-03-05 09:00:00', 'Monitor'),
  (11, 101, '2024-03-06 11:00:00', 'Mouse'),
  (12, 102, '2024-03-07 14:45:00', 'Speaker'),  
  (13, 103, '2024-03-08 10:10:00', 'Tablet'),
  (14, 101, '2024-03-09 13:30:00', 'Headphones'),  
  (15, 104, '2024-03-10 17:00:00', 'Book'),
  (16, 102, '2024-03-11 08:20:00', 'Coffee Maker'), 
  (17, 105, '2024-03-12 11:15:00', 'Smartwatch'),
  (18, 101, '2024-03-13 15:45:00', 'Shirt'),  
  (19, 103, '2024-03-14 12:30:00', 'Laptop') 
```

**解决方案方法：**

在创建的样本表中，我们有与挑战相关的用户 ID、交易 ID 和创建日期列。由于我们被要求识别在 7 天期间至少进行了 2 次购买的顾客，我们可以考虑以下方法：

1.  检查用户完成的不同交易数量。

1.  将每一笔交易与其自身结合，以识别同一用户的所有可能的交易对。

1.  计算两个组合之间的日期差异。

1.  日期差异应该大于 0 且小于 7。这将确保只返回在 7 天内完成交易的记录。

1.  我们可以收集不同的用户 ID 来识别在 7 天内有返回交易的顾客。

这是一个考虑自连接和非等值连接的经典用例。

```py
SELECT a.userid,
 a.tranid AS id1,
 a.created_date AS created_at1,
 b.tranid AS id2,
 b.created_date AS created_at2,
 mod(DATEDIFF(dd,a.created_date,b.created_date))
FROM ecom_tran a
JOIN ecom_tran b 
ON a.userid=b.userid
AND a.tranid <> b.tranid
ORDER BY a.userid
```

上述查询生成了同一用户所做的所有交易组合。我们通过使用别名在用户 ID 列上自连接 ecom_tran 实现了这一点。这个内部连接确保只返回同一用户的交易。

然而，非等值连接是在**a.tranid <> b.tranid**上，这确保了相同的交易不会被重复。

我们还计算了两笔交易之间的日期差异。

![作者提供的查询和图片](img/5b6592bbf9d185fea687bc054f4e02fc.png)

查询和图片由作者提供

现在，如果我们只筛选出创建日期之间的日期差异大于 0 且小于 7 的记录，这将给我们所有在同一用户下在 7 天内发生的交易。我们可以通过用户 ID 列的唯一值来识别在 7 天内进行了返回购买的顾客。

![图片由作者提供](img/34e557b66a9b1ff755efc4dd67538fd1.png)

图片由作者提供

**结论：**

我希望您已经对 SQL 中的自连接操作有了大致的理解和直觉。尽管自连接在理解和使用上并不直观，但在某些特定场景中它们是不可或缺的。

我只涵盖了可能场景中的一部分。然而，这已经足够让您在面对任何 SQL 面试问题时充满信心。即使问题可能需要直观的理解来解决挑战，这些概念也将帮助您确定使用哪种方法。

* * *

## SQL 中级系列的所有课程如下所述：

> [**Medium**](https://medium.com/tag/sqlintermediate)
