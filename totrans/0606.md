# 如何使用 SQLAlchemy ORM 执行批量插入/更新/Upsert 操作

> 原文：[`towardsdatascience.com/how-to-perform-bulk-insert-update-upsert-actions-with-sqlalchemy-orm-79deef24f457`](https://towardsdatascience.com/how-to-perform-bulk-insert-update-upsert-actions-with-sqlalchemy-orm-79deef24f457)

在实践中，我们经常需要同时处理大量数据记录。当这种情况发生时，性能成为一个重要问题。如果处理不当，它将成为你应用的瓶颈，降低效率和可用性。在这篇文章中，我们将介绍如何使用 SQLAlchemy ORM 对大量记录执行批量插入、更新和 upsert 操作。正如你将看到的，与之前的版本相比，使用 SQLAlchemy 2.0 的最新版本执行批量操作要容易得多。然而，在执行这些批量操作时，也有一些需要注意的注意事项。

![Image by PublicDomainPictures in Pixabay](img/474da6e63c29612e9c7ace9b35a69a15.png)

Image by [PublicDomainPictures](https://pixabay.com/photos/freighter-cargo-ship-industry-port-315201/) in Pixabay

* * *

### 准备工作

首先，使用 Docker 在本地启动一个 MySQL 服务器：

```py
# Create a volume to persist the data.
$ docker volume create mysql8-data

# Create the container for MySQL.
$ docker run --name mysql8 -d -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=data -p 13306:3306 -v mysql8-data:/var/lib/mysql mysql:8

# Connect to the local MySQL server in Docker.
$ docker exec -it mysql8 mysql -u root -proot

mysql> SELECT VERSION();
+-----------+
| VERSION() |
+-----------+
| 8.4.0   |
+-----------+
1 row in set (0.00 sec)
```

其次，创建一个虚拟环境来安装所需的库：

```py
conda create --name sqlalchemy2 python=3.12
conda activate sqlalchemy2

pip install -U "sqlalchemy>=2.0,<2.1"
pip install -U "PyMySQL>=1.1,<1.2"
pip install -U "cryptography>=42.0,<42.1"
```

第三，创建一个 `Session` 工厂类，这是之后与 ORM 对象一起工作所必需的：

```py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, scoped_session

db_url = "mysql+pymysql://root:root@localhost:13306/data"
engine = create_engine(db_url, echo=True)

session_factory = sessionmaker(bind=engine)
Session = scoped_session(session_factory)
```

最后，我们将创建一个 ORM 类，稍后我们将使用它：

```py
from sqlalchemy import String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

class Base(DeclarativeBase):
    pass

class Category(Base):
    __tablename__ = "categories"

    cid: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100), unique=True)
    active: Mapped[bool] = mapped_column(default=False)
```

重要的是，`name` 字段被设置为唯一，`active` 字段有一个默认值，这使得稍后演示批量操作更容易。

如果你一直在关注这个系列的文章，你需要先删除现有的表。

```py
Base.metadata.drop_all(engine)
```

然而，如果你连接的是自己的数据库（强烈不建议这样做），而不是上面用 Docker 启动的数据库，那么在使用这个命令时要格外小心，因为它将删除你数据库中的所有表！

然后使用此命令重新创建表：

```py
Base.metadata.create_all(engine)
```

如果你第一次创建表，只需运行 `create_all()` 命令即可。

* * *

### 常规批量插入

我们将使用在 [这篇文章](https://medium.com/@lynn-kwong/understand-different-orm-object-states-in-sqlalchemy-77c2f1f3908d) 中介绍过的语法，使用 SQLAlchemy ORM 执行批量插入，其中将一个 `Insert` 构造传递给 `Session.execute()`，并附上一个要插入的字典列表。在这种情况下，同时插入 100,000 行。这个数字 100,000 是精心挑选的，以便可以生动地展示性能差异，但不会让我们等待太长时间。

```py
import time
from sqlalchemy import insert

start_time = time.time()

with Session() as session:
    session.execute(
        insert(Category),
        [{"name": f"Category - {idx+1}"} for idx in range(100_000)],
    )
    session.commit()

duration = time.time() - start_time
print(f"Bulk insert takes {duration:.2f} seconds.")
```

这段代码运行得非常快，只需大约 1 秒就能完成。由于我们为引擎设置了 `echo=True`，因此发送到数据库的 SQL 也会在控制台打印出来：

```py
sqlalchemy.engine.Engine INSERT INTO categories (name, active) VALUES (%(name)s, %(active)s)
sqlalchemy.engine.Engine [generated in 0.07631s] [{'name': 'Category - 1', 'active': 0}, {'name': 'Category - 2', 'active': 0}, {'name': 'Category - 3', 'active': 0}, {'name': 'Category - 4', 'active': 0}, {'name': 'Category - 5', 'active': 0}, {'name': 'Category - 6', 'active': 0}, {'name': 'Category - 7', 'active': 0}, {'name': 'Category - 8', 'active': 0}  ... displaying 10 of 100000 total bound parameter sets ...  {'name': 'Category - 99999', 'active': 0}, {'name': 'Category - 100000', 'active': 0}]
sqlalchemy.engine.Engine COMMIT
Bulk insert takes 1.19 seconds.
```

很有趣，即使我们没有在字典中指定它，`active` 字段也会自动添加。该字段的数据库默认值被默认使用。

* * *

### 带有 None 值的批量插入

在实践中，某些字段有 `None` 作为值是很常见的。当在批量插入时发生这种情况，我们应该被警告，因为它会产生意外的结果或显著影响性能。

让我们更新上面的代码，并为 `active` 字段引入 `None` 值。当 `idx` 是 10 的倍数时，我们将它设置为 `None`。这是一个愚蠢的例子，但它非常清楚地说明了目的 :)。

```py
import time
from sqlalchemy import insert

start_time = time.time()

with Session() as session:
    session.execute(
        insert(Category),
        [
            {"name": f"Category - {idx+1}", "active": idx % 10 == 0 or None}
            for idx in range(100_000)
        ],
    )
    session.commit()

duration = time.time() - start_time
print(f"Bulk insert takes {duration:.2f} seconds.")
```

在代码运行之前，我们应该删除记录以避免违反 `name` 字段的唯一键。如果你想使 `cid` 再次从 1 自动递增，你可以截断表或简单地重新创建它：

```py
Base.metadata.drop_all(engine)
Base.metadata.create_all(engine)
```

当执行带有 `None` 值的更新 INSERT 代码时，你会看到发出很多 SQL 查询，并且所需时间比之前长得多：

```py
.....(other logs omitted)
sqlalchemy.engine.Engine INSERT INTO categories (name, active) VALUES (%(name)s, %(active)s)
sqlalchemy.engine.Engine [cached since 346.6s ago] {'name': 'Category - 99991', 'active': 1}
sqlalchemy.engine.Engine INSERT INTO categories (name, active) VALUES (%(name)s, %(active)s)
sqlalchemy.engine.Engine [cached since 854.1s ago] [{'name': 'Category - 99992', 'active': 0}, {'name': 'Category - 99993', 'active': 0}, {'name': 'Category - 99994', 'active': 0}, {'name': 'Category - 99995', 'active': 0}, {'name': 'Category - 99996', 'active': 0}, {'name': 'Category - 99997', 'active': 0}, {'name': 'Category - 99998', 'active': 0}, {'name': 'Category - 99999', 'active': 0}, {'name': 'Category - 100000', 'active': 0}]
sqlalchemy.engine.Engine COMMIT
Bulk insert takes 5.57 seconds.
```

日志显示批量 INSERT 被分割成许多小部分，并且每个部分都是单独执行的。这是因为带有 `None` 值的字段被 SQLAlchemy 特别处理。

带有 `None` 值的行将与没有 `None` 值的行分开，并且也分别分组。它们被分成许多小组，以保持行的原始顺序。

技术上，带有 `None` 值的字段将从要插入的行中删除。然而，由于数据库中 `active` 字段有默认值，它将使用默认值重新添加。

`Insert` 构造有一个执行选项 `render_nulls=True`，这会导致所有参数字典在假设每个字典中都有相同的键集的情况下被同等对待。然而，这可能不是期望的，因为数据库的默认值将不会应用。这仅在相关字段的默认值实际上是 `None` 时才有用。如果我们为我们的代码设置此选项（请确保先删除现有记录），将会出现错误，因为 `active` 字段不允许 `NULL` 值。

```py
with Session() as session:
    session.execute(
        insert(Category).execution_options(render_nulls=True),
        [
            {"name": f"Category - {idx+1}", "active": idx % 10 == 0 or None}
            for idx in range(100_000)
        ],
    )
    session.commit()
```

```py
IntegrityError: (pymysql.err.IntegrityError) (1048, "Column 'active' cannot be null")
[SQL: INSERT INTO categories (name, active) VALUES (%(name)s, %(active)s)]
[parameters: [{'name': 'Category - 1', 'active': 1}, {'name': 'Category - 2', 'active': None}, {'name': 'Category - 3', 'active': None}, {'name': 'Category - 4', 'active': None}, {'name': 'Category - 5', 'active': None}, {'name': 'Category - 6', 'active': None}, {'name': 'Category - 7', 'active': None}, {'name': 'Category - 8', 'active': None}  ... displaying 10 of 100000 total bound parameter sets ...  {'name': 'Category - 99999', 'active': None}, {'name': 'Category - 100000', 'active': None}]]
```

正如你所见，`None` 值被直接插入，它们将被数据库转换为 `NULL` 值。

为了解决这个问题，我们可以显式地将数据库默认值分配给带有 `None` 值的字段，从而避免将 `None` 分配给任何字段。这样，将只向数据库发出一个查询以执行：

```py
with Session() as session:
    session.execute(
        insert(Category),
        [
            {"name": f"Category - {idx+1}", "active": idx % 10 == 0}
            for idx in range(100_000)
        ],
    )
    session.commit()
```

这个查询的性能与第一个相同。

或者，我们可以将行分成两组，一组带有 `None` 值，另一组不带。这个解决方案仅适用于自动递增 ID 不重要的情况，否则，你应该应用上面的解决方案。你可能认为可以显式地分配自动递增 ID，然而，当你的应用程序与其他应用程序并发运行时，这并不适用，因为其他人可能同时插入记录，从而影响生成的 ID。

这个解决方案比之前慢一些，因为现在需要执行两个查询，而不是一个：

```py
sqlalchemy.engine.Engine BEGIN (implicit)
sqlalchemy.engine.Engine INSERT INTO categories (name, active) VALUES (%(name)s, %(active)s)
sqlalchemy.engine.Engine [cached since 2145s ago] [{'name': 'Category - 2', 'active': 0}, {'name': 'Category - 3', 'active': 0}, {'name': 'Category - 4', 'active': 0}, {'name': 'Category - 5', 'active': 0}, {'name': 'Category - 6', 'active': 0}, {'name': 'Category - 7', 'active': 0}, {'name': 'Category - 8', 'active': 0}, {'name': 'Category - 9', 'active': 0}  ... displaying 10 of 90000 total bound parameter sets ...  {'name': 'Category - 99999', 'active': 0}, {'name': 'Category - 100000', 'active': 0}]
sqlalchemy.engine.Engine INSERT INTO categories (name, active) VALUES (%(name)s, %(active)s)
sqlalchemy.engine.Engine [cached since 454.9s ago] [{'name': 'Category - 1', 'active': 1}, {'name': 'Category - 11', 'active': 1}, {'name': 'Category - 21', 'active': 1}, {'name': 'Category - 31', 'active': 1}, {'name': 'Category - 41', 'active': 1}, {'name': 'Category - 51', 'active': 1}, {'name': 'Category - 61', 'active': 1}, {'name': 'Category - 71', 'active': 1}  ... displaying 10 of 10000 total bound parameter sets ...  {'name': 'Category - 99981', 'active': 1}, {'name': 'Category - 99991', 'active': 1}]
sqlalchemy.engine.Engine COMMIT
Bulk insert takes 1.19 seconds.
```

* * *

### 使用主键的批量更新

当涉及到批量更新时，有两种类型的操作，一种提供了主键，另一种没有。

当我们只想更新某些内容时，提供主键是很自然的，因此使用 SQLAlchemy ORM 来做也很简单。我们只需将一个`Update`构造和一个包含主键和要更新值的字典列表传递给`Session.execute()`。字典包含主键和要更新的值：

```py
from sqlalchemy import update

start_time = time.time()

with Session() as session:
    session.execute(
        update(Category),
        [{"cid": idx + 1, "active": idx % 10 == 0} for idx in range(100_000)],
    )
    session.commit()

duration = time.time() - start_time
print(f"Bulk update takes {duration:.2f} seconds.")
```

更新操作实际上比插入操作慢得多，即使提供了主键，因为记录需要逐个更新：

```py
sqlalchemy.engine.Engine BEGIN (implicit)
sqlalchemy.engine.Engine UPDATE categories SET active=%(active)s WHERE categories.cid = %(categories_cid)s
sqlalchemy.engine.Engine [generated in 0.26559s] [{'active': 1, 'categories_cid': 1}, {'active': 0, 'categories_cid': 2}, {'active': 0, 'categories_cid': 3}, {'active': 0, 'categories_cid': 4}, {'active': 0, 'categories_cid': 5}, {'active': 0, 'categories_cid': 6}, {'active': 0, 'categories_cid': 7}, {'active': 0, 'categories_cid': 8}  ... displaying 10 of 100000 total bound parameter sets ...  {'active': 0, 'categories_cid': 99999}, {'active': 0, 'categories_cid': 100000}]
sqlalchemy.engine.Engine COMMIT
Bulk update takes 10.01 seconds.
```

另一方面，当要更新的记录中没有提供主键时，我们无法使用上述语法。在这种情况下，我们应该直接使用`Session.connection()`方法对`Connection`调用相应的语句：

```py
from sqlalchemy import bindparam, update

start_time = time.time()

with Session() as session:
    session.connection().execute(
        update(Category).where(Category.name == bindparam("var_name")),
        [
            {"var_name": f"Category - {idx+1}", "active": idx % 10 == 0}
            for idx in range(100_000)
        ],
    )
    session.commit()

duration = time.time() - start_time
print(f"Bulk update takes {duration:.2f} seconds.")
```

实际上，性能与提供主键的情况相似，因为`name`字段是索引的：

```py
sqlalchemy.engine.Engine BEGIN (implicit)
sqlalchemy.engine.Engine UPDATE categories SET active=%(active)s WHERE categories.name = %(var_name)s
sqlalchemy.engine.Engine [generated in 0.09577s] [{'active': 1, 'var_name': 'Category - 1'}, {'active': 0, 'var_name': 'Category - 2'}, {'active': 0, 'var_name': 'Category - 3'}, {'active': 0, 'var_name': 'Category - 4'}, {'active': 0, 'var_name': 'Category - 5'}, {'active': 0, 'var_name': 'Category - 6'}, {'active': 0, 'var_name': 'Category - 7'}, {'active': 0, 'var_name': 'Category - 8'}  ... displaying 10 of 100000 total bound parameter sets ...  {'active': 0, 'var_name': 'Category - 99999'}, {'active': 0, 'var_name': 'Category - 100000'}]
sqlalchemy.engine.Engine COMMIT
Bulk update takes 10.35 seconds.
```

* * *

### 批量 upsert

最后，让我们看看如何执行批量插入。由于 SQLAlchemy 还没有后端无关的 upsert 构造，我们需要使用特定方言的构造来实现它。执行 MySQL upsert 操作的通用步骤如下：

+   从 MySQL 方言导入`insert`构造。

+   创建一个与原生后端无关的 SQLAlchemy 语法相同的 INSERT 语句。

+   使用上面创建的 INSERT 语句的`on_duplicate_key_update`方法创建一个 UPDATE 语句。

有关如何在 MySQL 中执行 upsert 的更多详细信息，请参阅[这篇帖子](https://medium.com/@lynn-kwong/how-to-perform-upsert-actions-for-mysql-with-sqlalchemy-orm-c21c438b4efc)。

执行批量 upsert 的代码如下：

```py
from sqlalchemy.dialects.mysql import insert

start_time = time.time()

insert_stmt = insert(Category).values(
    [
        {"name": f"Category - {idx+1}", "active": idx % 10 != 0}
        for idx in range(100_000)
    ],
)
upsert_stmt = insert_stmt.on_duplicate_key_update(
    active=insert_stmt.inserted.active
)

with Session() as session:
    session.execute(upsert_stmt)
    session.commit()

duration = time.time() - start_time

print(f"Bulk upsert takes {duration:.2f} seconds.")
```

当代码运行时，你会看到所有要插入/更新的数据都将被添加到发送到数据库的 SQL 查询中，因此会生成一个非常长的查询并记录下来：

```py
sqlalchemy.engine.Engine BEGIN (implicit)
sqlalchemy.engine.Engine INSERT INTO categories (name, active) VALUES (%(name_m0)s, %(active_m0)s), (%(name_m1)s, %(active_m1)s), (%(name_m2)s, %(active_m2)s), (%(name_m3)s, %(active_m3)s), (%(name_m4)s, %(active_m4)s), (%(name_m5)s, %(active_m5)s)......
......
......'name_m99998': 'Category - 99999', 'active_m99998': 1, 'name_m99999': 'Category - 100000', 'active_m99999': 1}
sqlalchemy.engine.Engine COMMIT
Bulk upsert takes 3.82 seconds.
```

如果你尝试将此查询记录到文件或[云](https://medium.com/gitconnected/how-to-write-logs-to-google-cloud-logging-in-python-46e7b514c60b)，可能会遇到一些问题，因为一个非常长的字符串将被记录。然而，性能并不算很糟糕，它比简单的插入操作慢，但比更新操作快。

* * *

这篇帖子涵盖了使用 SQLAlchemy ORM 进行批量操作的多种场景，包括批量插入、更新和 upsert。一般来说，插入操作比更新和 upsert 快得多。然而，当要插入的行中有`None`值时，应特别注意。一个好的解决方案是在事先应用数据库默认值，从而避免行中有`None`值。

另一方面，如果你知道要插入的行不会有冲突，使用 insert 而不是 upsert。如果要更新的行数很少且可以识别，将 upsert 分开成 insert 和 update 并分别执行会更有效率。

通过本文介绍的知识，你将能够使用 SQLAlchemy ORM 在你的项目中处理所有类型的批量操作。你甚至可能能够识别出你仓库中的一些慢速代码，并相应地改进它。 

* * *

### 相关文章：

+   [如何使用 SQLAlchemy ORM 为 MySQL 执行 Upsert 操作](https://medium.com/@lynn-kwong/how-to-perform-upsert-actions-for-mysql-with-sqlalchemy-orm-c21c438b4efc)

+   [如何在 Python 中使用 SQLAlchemy 1.4 高效地执行批量插入](https://towardsdatascience.com/how-to-perform-bulk-inserts-with-sqlalchemy-efficiently-in-python-23044656b97d)
