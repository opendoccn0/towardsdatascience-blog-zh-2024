# 5 More Snowflake Query Tricks You Should Be Using

> 原文：[`towardsdatascience.com/5-more-snowflake-query-tricks-you-should-be-using-43dbc67ab366`](https://towardsdatascience.com/5-more-snowflake-query-tricks-you-should-be-using-43dbc67ab366)

Snowflake 是一种云计算数据解决方案，它允许用户在其云平台上直接存储数据和运行查询，可以通过网络浏览器直接访问。它通常用于其数据存储和自动扩展功能，集群会自动启动和停止以管理查询负载。

在 [本系列的第一部分](https://medium.com/towards-data-science/5-snowflake-query-tricks-you-arent-using-but-should-be-7f264b2a72d8) 中，我们探讨了 Snowflake 也具有独特的查询语法，这些语法在其他数据库系统（如 PostgreSQL 或 MySQL）中可能不可用。当正确使用时，这些子句有助于提高语法和可读性，最重要的是，减少计算成本和执行时间。

在下面的文章中，我们将介绍 5 个这样的子句，包括一些字符串处理函数，您可能最初认为需要去 Python 或 R 中实现。

* * *

## 1. MAX_BY / MIN_BY

[min_by](https://docs.snowflake.com/en/sql-reference/functions/min_by) 和相应的 max_by 子句允许我们找到对应于给定列的最小/最大值的行，并返回该行中另一列的值。

做这件事的一个常见方法是在子查询中找到最小值，然后将其用作过滤器。例如，我们可能想要获取最早销售的产品

```py
select product_id
from product_sales
where sold_at = (select min(sold_at) from product_sales)
```

这种方法的缺点是它需要一个额外的子查询，当在查询中多次执行时，可能会使其难以理解。在 Snowflake 中，我们可以通过单个操作实现这一点

```py
select min_by(sold_at, product_id)
from product_sales
```

这样做更简洁，我们只用了一半的行数和步骤就执行了相同的查询！

## 2. LAST_DAY

[last_day](https://docs.snowflake.com/en/sql-reference/functions/last_day) 子句用于返回给定日期特定日期段的最后一天。

这种用例的一个常见情况是，如果我们有一个按日运行的库存产品数量的非规范化表。如果我们想查看数字按季度趋势，而不是在整个季度内平均数字，这可能会受到期间波动的影响，那么查看季度末的最终数字可能更有信息量

```py
select
  date_day, 
  product_count,
  last_day('quarter', date_day) = date_day as is_last_day_of_quarter
from product_inventory
```

现在我们进一步在数据建模中，可以确定一个日期是否是一周/月/季度/期间的最后一天，这在构建我们的 BI 工具中的报告时可能特别有用。

另一种方法可能是创建一个包含日期的未规范化表，具有列：day（日）、month（月）、quarter（季度）、year（年）、is_last_day_of_quarter（是否为季度最后一天）等，这些列可以与任何日期连接以提取相关的有用日期维度。这种方法也比硬编码日期或尝试使用 date_trunc 和减去一天的组合来找到最后一天要容易理解得多。

## 3. 编辑距离（EDIT DISTANCE）

[edit_distance](https://docs.snowflake.com/en/sql-reference/functions/editdistance)子句实现了两个字符串之间的 Levenshtein 距离，这是在 NLP 任务（如字符串相似性和模式匹配）中常用的一个指标。

它通过考虑从一词到另一词需要添加、减去或替换多少编辑来工作。例如，“mitten”到“knitting”的编辑距离是 4：

```py
1\. mitten → kitten (substitute "k" for "m")
2\. kitten → knitten (insert "n" after "k")
3\. knitten → knittin (substitute "i" for "e")
4\. knittin → knitting (insert "g" at the end)
```

这个指标对于像在数据库中查找重复名称或在不同数据集中匹配名称（或其他字符串）这样的任务特别有帮助。

```py
select
  u.full_name,
  u2.full_name as user2_full_name
from 
  users u
  join users u2
    on u.last_name = u2.last_name
where edit_distance(u.full_name, u2.full_name) &lt; 1
```

在这里，我们试图找到在注册中具有非常相似名称的用户，以检查是否有同一个人多次注册。这可以用于合规性和其他 KYC 检查。

这种方法的另一个用例可能是检查黑名单或缓存中的单词缓存。我们不必检查完全匹配，可以检查是否与具有小编辑距离（例如<1）的任何案例匹配，在这种情况下，它很可能是一个接近的匹配。

然而，请注意，尽管这个函数对于字符串匹配要求非常强大，但多次执行此操作在计算上可能会很昂贵，因为它必须比较两个字符串之间的每个字母。您可以使用`max_distance`参数来提高速度，一旦达到一定的编辑距离就停止计算。

## 4. 正则表达式（REGEXP）

[regexp](https://docs.snowflake.com/en/sql-reference/functions/regexp)子句使我们能够执行正则表达式模式匹配，这是一个在许多字符串处理任务中使用的非常强大的工具。Snowflake 用户可能已经习惯了使用 SQL 的‘ilike’操作进行类似操作，但正则表达式的使用允许执行更多可能的操作（您可以使用[regexp_like](https://docs.snowflake.com/en/sql-reference/functions/regexp_like)来为 SQL 的‘like’语法）。

这种类型的操作可能对于搜索或过滤表格以查找特定类型的模式特别有帮助。例如，在一个产品参考列表中，我可能想要所有包含“ANTHONY”和一组数字的产品。

```py
select * from products
where product_ref regexp'ANTHONY.*sREF[0-9]+'
```

在这里，正则表达式查找包含`ANTHONY`的产品参考，然后是任意数量的通配符`.*`（可以是任何东西）字符，然后是一个空格`s`，然后是`REF`和任意数量的数字 0-9。您可以使用像[regex101](https://regex101.com/)这样的网站来尝试这个正则表达式。

希望仅从上面的例子中，你就能看到正则表达式有多么强大！在机器学习领域有一个笑话，一个团队花费了 6 个月时间开发了一个 AI 模型来识别垃圾邮件，并实现了 90%的准确率。他们在部署前与另一个团队进行了最终检查，并一起快速构建了一个正则表达式解决方案作为基准，但这个解决方案的性能比机器学习模型还要好！

如果你有任何需要解决的模式匹配问题，我建议你掌握正则表达式。

## 5. STARTSWITH / ENDSWITH

在字符串处理的领域内，[startswith](https://docs.snowflake.com/en/sql-reference/functions/startswith)（以及相应的[endswith](https://docs.snowflake.com/en/sql-reference/functions/endswith)）子句允许我们以更易读的方式执行某些类型的简单正则表达式。

这种用例可能是在使用 [split_part](https://docs.snowflake.com/en/sql-reference/functions/split_part) 从电子邮件 `[[email protected]](/cdn-cgi/l/email-protection)` 中提取域名部分后，我们希望获取所有与 Deel 或其他公司相关的电子邮件。

```py
select
  split_part(email, '@', -1) as domain,
  startswith(domain, 'deel') as is_deel_domain
from product_sales
where is_deel_domain = true
```

在这里，我们使用了在[第一部分](https://towardsdatascience.com/5-snowflake-query-tricks-you-arent-using-but-should-be-7f264b2a72d8)中介绍的 Snowflake 变量的力量，以便能够使用清晰的列命名进行选择，而无需多次执行计算。

其他类似的用例可能包括保存问卷调查响应并检查哪些以可识别的关键词开头。关键点是，当完整的正则表达式过于冗余时，startswith 语法比执行某种正则表达式或 ilike 操作要清晰得多。

* * *

## 最后的想法

Snowflake 提供了一些有用的查询选项，包括字符串处理和基于 NLP 的任务选项。我们查看了一些可以帮助我们更简洁地达到相同输出的子句，并探索了可以帮助我们完成字符串处理任务，如模式匹配的其他子句。

* * *

如果你喜欢这篇文章，你可以在我的[个人资料](https://medium.com/@anthonyli358)上找到更多文章，并关注我！
