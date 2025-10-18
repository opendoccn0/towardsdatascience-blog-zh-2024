# ChatGPT 并非总是理解 SQL，但这个 Python 工具可以

> 原文：[`towardsdatascience.com/say-goodbye-to-sql-headaches-with-this-python-tool-75099f5ff33d`](https://towardsdatascience.com/say-goodbye-to-sql-headaches-with-this-python-tool-75099f5ff33d)

![Image by 2023852 from Pixabay](img/f411ec0f210c2545786c1022c49304d5.png)

Image by [2023852](https://pixabay.com/users/2023852-2023852/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1192669) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1192669)

如果你是一位每天与数据打交道的开发者或分析师，SQL 查询对于许多不同的角色来说将是必不可少的技能之一。当我还在大学里当导师的时候，有一个学生抱怨 SQL 是世界上最糟糕的编程语言。好吧，SQL 是否是“编程语言”可能存在争议。然而，毫无疑问，它在语法方面相当结构化和严格。因此，实现这样一个工具来完全理解其含义将会相对容易。不，我们不需要 ChatGPT。

在这篇文章中，我将介绍一个帮助我们解析 SQL 查询甚至可以编程构建查询的库。如果你不知道为什么我们需要这样做，那么阅读剩余内容将更加重要。

## 1. 安装

![Image by AndreasAux from Pixabay](img/976f3767eed4a1ccf77e6092e3c2291e.png)

Image by [AndreasAux](https://pixabay.com/users/andreasaux-148268/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=326923) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=326923)

像往常一样，这部分内容可能有些枯燥，但无论如何我必须包含这一部分。要安装这个库，只需简单地运行以下命令。

```py
pip install sqlglot
```

此外，如果你处于一个更加灵活的环境，比如你的笔记本电脑，建议安装该软件包及其 Rust 分词器。这将使解析过程更加高效。

```py
pip3 install "sqlglot[rs]"
```

然后，在我们的 Python 代码中，在使用之前我们应该导入这个库。在本文的所有示例中，我将使用别名`sg`来代表库`sqlglot`，因为我们在这个包中需要使用多个不同的函数。如果你想运行我的示例，请别忘了运行下面的代码行。

```py
import sqlglot as sg
```

## 2. 之间不同 SQL 方言的转换

![Image by Joe from Pixabay](img/0be18d27fb7f56006514273268b6dc40.png)

Image by [Joe](https://pixabay.com/users/jplenio-7645255/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3822149) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3822149)

这是今天这个库将提供的第一个用例。我会给你一个我在工作中的真实用例。

这发生在两年前。我们有一个遗留的数据可视化工具，它连接到我们的 Azure Synapse，然后运行大量的 SQL 查询以获取渲染到图表中的结果。我们的一个项目是退役 Azure Synapse 并拥抱 Databricks。然而，问题是，在那个可视化工具中有超过 500 个仪表板和数千个 SQL 查询需要从 T-SQL 转换为 Databricks SQL 以实现兼容性。

我们为此付出了很多努力。当时，不幸的是，我们并不知道这个 `sqlglot` 库。

现在，让我们举一个简单的例子。假设我们有一个以下的 Databricks SQL 查询。大多数语法应该是通用的，但 `LIMIT 10` 是针对某些数据库管理系统的特定用法。

```py
databricks_query = "SELECT * FROM Customer LIMIT 10"
```

如果你熟悉 SQL Server 或 Azure Synapse，它们使用不同的语法来限制结果集的行数。那就是 `SELECT TOP n ... FROM ...`。现在，让我们看看如何使用 `sqlglot` 非常容易地反编译查询。

```py
sg.transpile(databricks_query, read="databricks", write="tsql")[0]
```

在上面的代码中，我们调用了 `sqlglot` 中的 `transpile()` 函数。然后，我们提供了 SQL 语句 `databricks_query`。然后，我们告诉该函数这是一个 Databricks 方言 `read="databricks"`，并且我们希望它将其反编译为 T-SQL `write="tsql"`。

值得注意的是，该函数实际上会返回一个列表。这是以防查询字符串中包含多个 SQL 语句的情况，如下所示。

```py
SELECT * FROM Customer LIMIT 10;
SELECT * FROM Product LIMIT 10;
```

好的，回到我们的反编译。我们只需要按照以下方式打印反编译后的 SQL 查询。

```py
print(sg.transpile(databricks_query, read="databricks", write="tsql")[0])
```

我们可以看到，查询已经正确地反编译为 T-SQL。

![](img/19a6f4ed7a12208e203aff3480d4343d.png)

当然，我们也可以将其从 T-SQL 反编译回 Databricks SQL，如下所示。

```py
tsql_query = "SELECT TOP 10 * FROM Customer"

print(sg.transpile(tsql_query, read="tsql", write="databricks")[0])
```

![](img/1d29f2968a5fb63a33f9f0b48c21e0b5.png)

另一个需要提到的是，`sqlglot` 在反编译时会尽力保留原始查询中的所有元素。例如，如果查询中有一个注释，它将保留它。

```py
tsql_query = """
-- Get 10 Customers
SELECT TOP 10 * FROM Customer
"""

print(sg.transpile(tsql_query, read="tsql", write="databricks")[0])
```

上述代码给出了以下输出。

![](img/664ec7f5df7273e0440dd45719d35190.png)

## 3. 美观格式化

![Image by Radosław Cieśla from Pixabay](img/646c53d32f3c4156915139da09f0c665.png)

Image by [Radosław Cieśla](https://pixabay.com/users/ersi-808604/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=868715) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=868715)

毫不奇怪的是，`sqlglot` 可以格式化 SQL 查询并以美观的格式输出，因为它毕竟可以理解它。

只需继续前面的例子，尽管它输出带有注释的反编译查询，但所有内容都在一行中。现在，如果我们想提高可读性，我们只需简单地将 `pretty=True` 添加到函数中。

```py
print(sg.transpile(tsql_query, read="tsql", write="databricks", pretty=True)[0])
```

![](img/868d77a8a6e717b5b95007f365a46ef0.png)

看看，注释不仅有一个新行，查询本身也被格式化为美观样式。

当然，我们可以有一个更复杂的 SQL 查询，如下所示。它也可以被格式化。

```py
sql = """
WITH baz AS (SELECT a, c FROM foo WHERE a = 1) SELECT f.a, b.b, baz.c, CAST("b"."a" AS REAL) d FROM foo f JOIN bar b ON f.a = b.a LEFT JOIN baz ON f.a = baz.a
"""

print(sg.transpile(sql, write="databricks", identify=True, pretty=True)[0])
```

上述函数，`identity=True`表示目标方言未指定，源方言也将用作目标方言。

![](img/0b148007b6aee094d90a400de201a948.png)

## 4. 获取查询的元数据

![Image by LUM3N from Pixabay](img/929c183093e9c6064d44f18cfe36ac71.png)

图片由[LUM3N](https://pixabay.com/users/lum3n-1066559/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1884339)在[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1884339)提供

这里还有一个来自我工作的实际用例。在我们的数据平台上，每天都有数百个用户向我们的数据库发送即兴查询。我们有一个强烈的需求，那就是我们想知道“在某个特定时间谁查询了哪个表”。这个信息非常有用。例如，一旦我们想要更改任何表，我们就知道可能会受到影响的人。此外，一些一年多没有使用过的表，可能是一个减少或移除数据摄入频率的潜在机会，以节省我们的云成本。

不幸的是，Azure Synapse 的日志并没有提供这样的信息，从 SQL 查询中提取表也不是一件容易的事情。由于当时我们并不知道`sqlglot`，所以我们编写了一个完整的正则表达式分支来实现这个功能。

假设我们有一个如下所示的查询。它有点复杂，因为它包含了一个 CTE（公共表表达式）。如果`sqlglot`可以处理这个查询，那么它也能处理任何类型的子查询。

```py
# SQL query
sql = """
with cte1 as (
    SELECT a.col1, a.col2, b.col3, b.col4, c.col5
    FROM Table_A a LEFT JOIN Table_B b ON a.id = b.id
)
SELECT *
FROM cte1 LEFT JOIN Table_C c on cte1.col1 = c.col1
"""

# Function to extract table names
parsed = sg.parse_one(sql)
```

让我来举例说明为什么我们使用`parse_one()`函数。在`sqlglot`中还有一个名为`parse()`的函数。与上面的`transpile()`函数类似，它能够解析一个查询中的多个语句并返回一个数组。在我们的上下文中，我不想让例子过于复杂。所以，让我们只使用一个语句，`parse_one()`函数给我们一个解析树，这更容易展示。

在将 SQL 查询解析到变量`parsed`之后，我们可以看看里面有什么。

![](img/82b9ac91b76eb6c1ccfd2d7940362358.png)

`sqlglot`有其术语来标记以树形层次结构对象的形式表示的查询。使用`sqlglot`不需要理解这个术语。所以，不用担心，我会向你展示。

现在，让我们从解析对象中获取所有表。

```py
for table_exp in parsed.find_all(sg.exp.Table):
    print(table_exp)
```

![](img/d4f232d48f2309a41bc9a00047f5887d.png)

在上面的代码中，我们只是调用了`find_all()`函数到解析对象上，它返回了我们正在寻找的一切的列表。`sg.exp.Table`是一个枚举，它只是告诉函数我们特别在寻找表。同样，还有`sg.exp.Column`、`sg.exp.Schema`等等。

好吧，上面输出中仍然有两个问题。让我们假设我们只关心表名称，而不是表别名和 CTE 名称。虽然这次可能不会完全现成，但仍然不难且相当直观地实现。

简单的想法是我们想要获取所有的 CTE 名称，然后获取所有的表名称，无论在表名称集中还是在 CTE 名称集中，但不在表名称集中的都是感兴趣的。

首先，让我们找到所有的 CTE 名称。

```py
ctes = set()

for cte in parsed.find_all(sg.exp.CTE):
    ctes.add(cte.alias)
```

枚举项`sg.exp.CTE`告诉`find_all()`函数获取所有 CTE。然后，我们将`cte.alias`添加到`ctes`集中。

然后，让我们获取一个集中的所有表。我们可以通过调用`table_exp.text("this")`来获取标识符，从而得到只包含名称的字符串。在我们将每个表名称添加到集中之前，只需检查它是否在 CTE 集中。如果是，则不要添加。

```py
tables = set()

for table_exp in parsed.find_all(sg.exp.Table):
    table_name = table_exp.text("this")
    if table_name not in ctes:
        tables.add(table_name)
```

让我们执行代码并获取查询中的表名称集。

![图片](img/33866a419db5b5b28b5d6edaa662c949.png)

## 5. 错误处理

![Erich Westendarp from Pixabay 的图片](img/f516a4e003befcf2e69d8b4460cecdef.png)

[Erich Westendarp](https://pixabay.com/users/hpgruesen-2204343/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1906956)从[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1906956)提供的图片

到目前为止，你可能想知道如果 SQL 语言无效会怎样。不用担心，`sqlglot`会捕获它并告诉你错误在哪里以及为什么它不是一个有效的 SQL 查询。

假设我们有一个以下查询。

```py
SELECT foo( FROM bar
```

我们可以快速判断它不是一个有效的 SQL。让我们尝试解析它并捕获错误。错误是`sqlglot`提供的`sg.errors.ParseError`。

```py
import pprint

try:
    sg.parse("SELECT foo( FROM bar")
except sg.errors.ParseError as e:
    pprint.pprint(e.errors)
```

在这个例子中，我想仅为了演示目的利用`pprint`。它将以美观的格式输出错误信息。否则，列表将一行打印出来。不用担心你的情况。你不必使用`pprint`。

![图片](img/9b1b2638e6866f148536fe16ad8998d4.png)

我们可以看到错误信息中包含了足够关于位置和错误类型的信息。

## 6. 以编程方式构建 SQL 语句

![eko pramono from Pixabay 的图片](img/4e61ef07955b91f2d66ac11b0ae40ca3.png)

[eko pramono](https://pixabay.com/users/nature_design-16152932/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=5241253)从[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=5241253)提供的图片

为什么我们想要使用`sqlglot`为我们构建 SQL 语句？根据你的实际场景，可能有多个潜在的原因。

1.  减少 SQL 注入攻击的风险

1.  错误处理和验证

1.  可读性

1.  可维护性

1.  可扩展性

我在这里只举一个例子。在代码中看到人们使用 `WHERE 1=1` 是很常见的。确实，当处理我们不确定是否会有过滤条件的情况时，这是一个聪明的解决方案。然而，这是一个很好的例子，证明了使用字符串构造技术构建 SQL 语句是有局限性的。也就是说，我们需要处理语法不允许将一致的模式附加到查询字符串中的情况。

现在，让我们构建一个简单的查询来尝试 `sqlglot` 的这个功能。

```py
query = sg.select("*").from_("Customer").where(
            sg.condition("age > 18").and_("is_vip = 'Y'")
        )

print(query.sql())
```

带下划线的 `from_()` 和 `and_()` 函数只是为了避免与 Python 的原生函数命名冲突，所以请不要感到困惑，这里并没有什么魔法与下划线有关。

可以使用 `.sql()` 将构建的查询转换为字符串。

![图片](img/53e2ae68602872796614f7bb36bd3739.png)

这个功能的另一个用例可能是多语言需求。也就是说，一旦我们构建了查询，我们就可以轻松地将其输出到不同的 SQL 语法中。

让我们使用开始时提到的相同示例，构建以下查询。

```py
# Building the query
query = sg.select("*").from_("Customer").limit(10)
```

现在，我们可以将查询输出到 Databricks SQL 中。

```py
# Generate query for Databricks SQL dialect
sql_databricks = query.sql(dialect="databricks")
print(sql_databricks)
```

![图片](img/3c445bd9f0d93d2cf2012c533e8316df.png)

当然，我们也可以轻松地以 T-SQL 语法输出它，无需重新构建或转译。

```py
# Generate query for T-SQL dialect
sql_tsql = query.sql(dialect="tsql")
print(sql_tsql)
```

![图片](img/bb86ba84965e1f5aa403d3b771ffa7a6.png)

## 7. 查询优化

![Andrew Martin 的 Pixabay 图片](img/1987810fd4268e0fc29720a4d0441166.png)

图片由 [Andrew Martin](https://pixabay.com/users/aitoff-388338/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=4603857) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=4603857)

最后但同样重要的是，这个库也具有某种查询优化能力。例如，如果我们定义了如下非常复杂的条件。

```py
bad_sql = sg.parse_one("""
SELECT *
FROM my_table
WHERE a=1 OR (b=2 OR (c=3 AND d=4))
""")
```

我可以说它甚至都不好读。现在，让我们看看 `sqlglot` 如何优化它。

```py
good_sql = sg.optimizer.optimize(bad_sql)
print(good_sql.sql(pretty=True))
```

![图片](img/96231feebf270e477de840e98ad4f063.png)

它仍然很复杂，但现在读起来要容易得多。

除了优化语法表达式外，它还可以实现常见的查询优化以提高性能。然而，可能需要提供大量的上下文。如果您对此感兴趣，可以亲自尝试一下。

## 摘要

![Mircea Ploscar 的 Pixabay 图片](img/776edaca74a6778b933e8f49897e0033.png)

图片由 [Mircea Ploscar](https://pixabay.com/users/mploscar-1445608/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1122537) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1122537)

到目前为止，我们已经看到了 `sqlglot` 提供的许多功能。我相信其中之一或多个应该有机会提高我们的生产力，甚至解决我们从未能够解决的问题。

这个库在生成式 AI 时代向我们展示了某种确定性是一块宝石。是的，我是在说 ChatGPT 有时可能会给我们错误。然而，对于像 SQL 这样的语法更加严格的编程语言，我们当然不必验证`sqlglot`生成的 SQL 查询。肯定地说，它无论如何都会正常工作 :)

> 除非另有说明，所有图片均由作者提供
