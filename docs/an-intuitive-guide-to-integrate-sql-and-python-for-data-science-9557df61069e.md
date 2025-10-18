# 数据科学中集成 SQL 和 Python 的直观指南

> 原文：[`towardsdatascience.com/an-intuitive-guide-to-integrate-sql-and-python-for-data-science-9557df61069e`](https://towardsdatascience.com/an-intuitive-guide-to-integrate-sql-and-python-for-data-science-9557df61069e)

在我最近的工作经验中，我发现两个基本的数据管理和分析工具：Python 和 SQL 之间有着显著的协同作用。

如果你已经沉浸在数据科学的世界中，你可能会意识到 Python 对于任何数据科学家来说都是不可或缺的，这要归功于其广泛的库生态系统，这些库可以用于数据操作、数据可视化和建模等任务。

虽然 Python 在用少量代码处理复杂数据流程方面表现出色，但 SQL 在高效管理结构化数据、执行查询以及执行读取和修改数据的操作方面仍然无与伦比。

在本文中，我将展示一个实际用例，突出 Python 和 SQL 集成以处理 MySQL 数据的优势。让我们开始吧！

* * *

**目录：**

+   **什么是关系数据库？**

+   **设置 MySQL**

+   **开始使用 MySQL Workbench 进行操作**

+   **连接 Python 到 MySQL 数据库**

+   **使用 Python 进行常见 SQL 操作**

+   **使用 Python 进行数据分析**

* * *

### **什么是关系数据库**？

![作者插图。关系数据的示例。](img/a076d5ff84208698474386ccac9d2961.png)

作者插图。关系数据的示例。

**关系数据库**是一种将数据组织成一系列相互关联的表的数据库类型。表以结构化的方式存储数据，其中每个表由行和列组成。表通过**键**相互连接，键是用于建立和维护数据之间关系的特殊字段。

有两种类型的键：**主键**和**外键**。

主键是表中每行的唯一标识符。例如，一个名为“租赁”的表，租赁 ID 作为主键用于识别每部电影租赁。

不同的表可以通过**外键**相互关联。例如，在“租赁”表中，客户 ID 是外键，用于将每个客户与其对应的信息（如姓名和姓氏）相链接。

**结构化查询语言（SQL）**是用于与关系数据库通信的标准语言。它允许执行操作，例如选择特定记录、连接表和更新数据。

### 设置 MySQL

![作者截图。1) MySQL 下载。](img/c370bfb6726b5ef138a2b0de4ccd1221.png)

作者截图。1) MySQL 下载。

MySQL 是最受欢迎的开源数据库管理系统，允许访问、管理和操作存储在数据库中的关系数据。它可以在[Windows](https://dev.mysql.com/downloads/installer/)上安装。对于其他操作系统，请查看[此文档](https://dev.mysql.com/doc/refman/8.4/en/installing.html)。

在 Windows 的情况下，下载较大的安装程序。请确保包括 MySQL Server、MySQL Workbench、MySQL Router 以及遵循教程所需的示例。

在大多数旧的教程和课程中，他们推荐下载开发者默认选项，但现在它已经不再存在。由于在本教程中，我将使用 MySQL 提供的示例数据库，通过选择**完整**选项可以加快设置过程。

![作者截图. 2) 选择完整选项。](img/a245a6ee0a15935e31f1faff47ec12c0.png)

作者截图. 2) 选择完整选项。

在此之后，您需要输入您的账户密码。将其保存在某处，因为您稍后需要它。在剩余的过程中，保留默认选项。

![作者截图. 3) 设置密码。](img/a3607a5c0b0b00889d16cb53f870ded0.png)

作者截图. 3) 设置密码。

### 开始使用 MySQL Workbench

在继续之前，快速了解 MySQL Workbench 中的数据库是至关重要的。

在本教程中，我们将使用 Sakila 示例数据库，这是我们已经在上一步骤中安装的。它包含有关 DVD 租赁店的数据以及例如演员、电影、租赁等表格的示例。

首先，您需要连接到数据库。从菜单中选择“数据库”，然后点击“连接到数据库”。之后，将打开一个窗口，您只需按下“确定”按钮。

![作者 GIF. 1) 连接到数据库。](img/5338334a5f0e90e3ccf077db0f0159a1.png)

作者 GIF. 1) 连接到数据库。

最后，您可以从导航器中看到 Sakila 数据库及其中的表格。这个开发环境允许自动化操作，如选择、创建和更新表格。例如，我们可以通过右键单击表格并选择第一个选项来查看表格 film 的前几行。

![作者 GIF. 2) 查看电影表的前几行。](img/c8643d7266ad2b6323140fb94a7f6424.png)

作者 GIF. 2) 查看电影表的前几行。

这只是一个快速演示，说明您如何在不编写 SQL 代码的情况下处理数据库中的表格。可视化表格可能很好，但通过编程修改大量数据可以简化生活。

### **将 Python 连接到 MySQL 数据库**

一旦您安装了 MySQL，就到了展示如何从[Visual Studio Code](https://code.visualstudio.com/download)处理数据库的示例的时候了。需要安装一个库：

```py
! pip install mysql-connector-python
```

[这个库](https://pypi.org/project/mysql-connector-python/)对于访问和交互 MySQL 数据库非常重要。和之前一样，第一步是使用`connect()`方法建立连接：

```py
import pandas as pd
from mysql.connector import connect

conf_params = {
    'host':'localhost',
    'user':'root',
    'password':'<YOUR-PASSWORD>',
    'database':'sakila'
}

db = connect(    
    host=conf_params['host'],
    user=conf_params['user'],
    password=conf_params['password'],
    database=conf_params['database']
)

my_cursor = db.cursor()
```

以这种方式，光标对象允许我们稍后执行查询。

### 使用 Python 的常见 SQL 操作

一旦建立了连接，就有不同的可能操作：

+   **从表中选择行**

+   **插入行**

+   **删除行**

+   **更新现有行**

+   **创建和删除表**

我们将使用两个 Python 库执行这些常见的 SQL 操作，MySQL 用于管理 MySQL 数据库，Pandas 用于可视化数据。

* * *

1.  **从表中选择行**

要从表 film 中选择所有记录，我们需要编写并执行查询。

```py
query_select = """
    SELECT *
    from sakila.actor
"""

my_cursor.execute(query_select)
db.commit()

actors = pd.read_sql(query_select, db)
actors.tail()
```

这是查询得到的数据框：

![作者截图。使用 SQL 语句查询 actor 表。](img/52eba5af96fc893bacbebc7ef073d9de.png)

作者截图。使用 SQL 语句查询 actor 表。

这些是我们之前在 MySQL 工作台中得到的相同结果。不同之处在于，我们可以以编程方式与表进行交互。

在接下来的章节中，我们将修改表/数据框。为了避免重复相同的代码行，这里定义了一个函数来检查数据框中的更改：

```py
def check_change():
    query_select = """
        SELECT *
        from sakila.actor
    """
    actors = pd.read_sql(query_select, db)
    return actors
```

这个函数将在修改我们的数据之前和之后持续使用，以进行检查。

**2. 插入行**

假设我们想在表中添加一行。这可以通过使用`execute()`方法实现：

```py
val = (int(actors.actor_id.max()+1),'BRAD','PITT',
       pd.Timestamp('2024-09-18 04:34:33'))

insert_command = f"
  INSERT INTO sakila.actor (actor_id,first_name,last_name,last_update) 
  VALUES {val}
"

my_cursor.execute(query_insert)
db.commit()

print(my_cursor.rowcount, "record inserted.")

actors = check_change()
actors.tail()
```

这是添加行后得到的数据框输出：

![作者截图。插入一行后的结果。](img/6cd2ad7f30afb1009c0ad6cccd07d719.png)

作者截图。插入一行后的结果。

值得注意的是，表中已经添加了一行。相反，如果我们想添加多于一行的记录，我们需要使用`executemany()`方法：

```py
values = [
    (int(actors.actor_id.max()+1),'BEN','AFFLECK',pd.Timestamp('2024-09-18 04:34:33')),
    (int(actors.actor_id.max()+2),'JENNIFER','LOPEZ',pd.Timestamp('2024-09-18 04:34:33'))]

insert_command = "
  INSERT INTO sakila.actor (actor_id,first_name,last_name,last_update) 
  VALUES (%s,%s,%s,%s)
"

my_cursor.executemany(insert_command,values)
db.commit()

print(my_cursor.rowcount, "record inserted.")

actors = check_change()
actors.tail()
```

我们再次查看新的表：

![作者截图。插入两行后的结果。](img/f24d0f8f7bdc4abfb1a1916255047f99.png)

作者截图。插入两行后的结果。

嗯，现在我们有两个记录被添加到数据框的底部，最近离婚的著名演员夫妇。

**3. 删除行**

由于我们已经添加了行，我们也可以删除它们。代码的结构非常相似，只是除了用于删除记录的 DELETE 语句：

```py
delete_command = "
    DELETE FROM sakila.actor 
    WHERE first_name =  'JENNIFER' and last_name = 'LOPEZ'
"

my_cursor.execute(delete_command)

db.commit()

print(my_cursor.rowcount, "record deleted.")

actors = check_change()
actors.tail()
```

![作者截图。删除一行后的结果。](img/7b9fa41f593284df8ab4dc3e5a4549e3.png)

作者截图。删除一行后的结果。

嗯，现在关于詹妮弗·洛佩兹的记录已经不在游戏中了。当你写这类命令时，要小心过滤表，否则会删除很多行。

**4. 更新现有行**

假设数据库中的一个演员，本·阿弗莱克，想要更改他的姓氏。因此，我们需要相应地更新它：

```py
update_command = """
    UPDATE sakila.actor
    SET last_name = 'FEATHERINGTON'
    WHERE first_name = 'BEN' and last_name = 'AFFLECK'
"""

my_cursor.execute(update_command)
db.commit()

print(my_cursor.rowcount, "record updated.")

actors = check_change()
actors.tail()
```

![作者截图。更改行内值后的结果](img/378f3cd75a8d10d4424dea8881de013d.png)

作者截图。更改行内值后的结果。

现在，我们将本·阿弗莱克的姓氏更改为 Featherigton。

**5. 创建和删除表**

我们最后的例子包括创建一个记录演员奥斯卡奖项的表：

```py
query_update = """
    CREATE TABLE oscar
    (oscar_id INT, 
    oscar_type VARCHAR(255),
    actor_id INT,
    film_id INT
    )
"""

my_cursor.execute(query_update)
db.commit() 
```

要检查新表的存在，我们尝试从奥斯卡表中选取所有行：

```py
query_select = """
        SELECT *
        from sakila.oscar
    """
oscars = pd.read_sql(query_select, db)
oscars
```

![作者截图。创建新表后的结果](img/fac03ea0c9e1bc7fbf28b0abb850c2eb.png)

作者截图。创建新表后的结果。

如您所见，没有行，因为我们刚刚定义了表的结构。行的添加需要在创建表之后进行。

也可能发生这样的情况，你定义了糟糕的表，你更愿意删除它以更好地定义它。Python 语法始终相同，唯一的变化是 DROP TABLE 语句：

```py
drop_command = """
    DROP TABLE sakila.oscar
"""

my_cursor.execute(drop_command)
db.commit()

query_select = """
        SELECT *
        from sakila.oscar
    """
oscars = pd.read_sql(query_select, db)
oscars
```

它将只返回一个错误，表示该表不存在：

```py
DatabaseError: Execution failed on sql '
        SELECT *
        from sakila.oscar
    ': 1146 (42S02): Table 'sakila.oscar' doesn't exist
```

就这样！我们已经掌握了 MySQL 库以执行顶级 SQL 命令。

### **使用 Python 进行数据分析**

在执行通常使用 SQL 进行的常规操作后，我们可以沉浸在一个典型的分析中，这个分析可以通过整合 Python 和 SQL 来完成。

首先，我们希望将不同的表连接起来，以降序显示最常租借的电影。

```py
import matplotlib.pyplot as plt
import seaborn as sns

#Display the most frequently rented movies in descending order.

query_select = """
    SELECT f.title, COUNT(f.title) as 'Rentals', f.description, f.release_year, f.rating
    FROM sakila.film f
    INNER JOIN sakila.inventory i ON f.film_id = i.film_id
    INNER JOIN sakila.rental r ON i.inventory_id = r.inventory_id
    GROUP by title, description, release_year, rating
    ORDER BY rentals desc;
"""

film_rentals = pd.read_sql(query_select, db)
film_rentals.head()
```

![作者截图。数据框前五行概览](img/122e684b17134cdb181d544f274d1ab6.png)

作者截图。数据框前五行概览。

现在，我们可以看到通过合并不同表所获得的数据集概览。接下来，让我们展示信息以了解我们的数据：

```py
film_rentals.info()
```

这是输出：

```py
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 958 entries, 0 to 957
Data columns (total 5 columns):
 #   Column        Non-Null Count  Dtype 
---  ------        --------------  ----- 
 0   title         958 non-null    object
 1   Rentals       958 non-null    int64 
 2   description   958 non-null    object
 3   release_year  958 non-null    int64 
 4   rating        958 non-null    object
dtypes: int64(2), object(3)
memory usage: 37.5+ KB
```

从输出中，我们可以观察到没有空值，有 958 行和 5 列，以及每列的类型。

此外，我们还可以检查数值列的可变性：

```py
film_rentals.describe()
```

![作者截图。显示了数据集的统计信息](img/c5bfb7c19b5899ab7e34d19bbaab6af2.png)

作者截图。显示了数据集的统计信息。

这非常具有洞察力！我们可以看到电影只于 2006 年发布，所以我们不感兴趣查看该时间段内的数据。相反，我们可以专注于查看租赁数量如何变化，并调查不同评分类型之间的差异。

```py
plt.figure(figsize=(8, 6))
sns.boxplot(x='rating', y='Rentals', data=film_rentals, palette='Set2')

plt.xlabel('Rating Type')
plt.ylabel('Number of Rentals')
plt.title('Boxplot of Number of Rentals by Rating Type')

plt.show()
```

![作者截图。按评分类型显示的租赁数量箱线图](img/d29e302a11f98bfc5ce45dca9386bf1d.png)

作者截图。按评分类型显示的租赁数量箱线图。

从箱线图中，我们可以注意到，租借电影数量较多的属于评级 PG（建议家长指导）和评级 PG-13（强烈建议 13 岁以下儿童家长注意）以及 R（17 岁以下需要家长或成年监护人陪同）。因此，似乎与评级为 NC-17（17 岁以下儿童不得入场）的电影相关的租赁在变异性上大于其他评级类型。

这只是使用 Python 在提取 SQL select 数据后可以进行分析的一个缩影。

### 最后的想法

这是一份关于如何使用 Python 处理 MySQL 数据库的入门指南。

我们还探讨了将 Python 和 SQL 集成的好处——这两种互补的工具有助于解决不同类型的问题。

本教程中使用的 Python 库 MySQL Connector 是专门为与 MySQL 数据库一起使用而设计的。

如果您需要管理存储在流行的云平台（如 Amazon 或 Azure）上的数据，**[pymssql](https://pypi.org/project/pymssql/)** 是处理 SQL Server 数据库的一个很好的替代方案。它的方法与本文中展示的相当相似，因此理解基本概念不应太难。

您尝试过使用其他库来处理数据库吗？请随时在评论中分享您的经验！

如果您还有问题，特别是关于 SQL 语法的，由于本文重点在于 Python 的功能，所以没有深入探讨，请查看文章末尾列出的资源。

感谢阅读！祝您有个愉快的一天！

* * *

**有用资源：**

+   [MySQL 连接器的文档](https://pypi.org/project/mysql-connector-python/)

+   [MySQL 连接器的完整指南](https://www.w3schools.com/python/python_mysql_getstarted.asp)

+   [SQL 教程](https://www.w3schools.com/sql/)

+   [Alex The Analyst 的 MySQL 基础教程系列](https://www.youtube.com/watch?v=wgRwITQHszU&list=PLUaB-1hjhk8Fq6RBY-3MQ5MCXB5qxb8VA)
