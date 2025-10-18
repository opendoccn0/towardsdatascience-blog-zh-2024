# 5 个你需要知道的 Redshift SQL 函数

> 原文：[`towardsdatascience.com/5-redshift-sql-functions-you-need-to-know-eed4a7a01d31`](https://towardsdatascience.com/5-redshift-sql-functions-you-need-to-know-eed4a7a01d31)

如果你是一个新的 Redshift 用户，你可能会发现 SQL 语法与其他数据仓库中你编写的 SQL 语法不同。

每个数据仓库都有自己的 SQL 风格，Redshift 也不例外。

起初，发现你最喜欢的函数不存在可能会让你感到沮丧。然而，有很多很好的 Redshift 函数，你可以在代码中利用它们。

在这篇文章中，我将向您介绍我在工作中发现的最有用的 Redshift 函数。每个函数都包括定义和使用它的代码示例。

## PIVOT

[PIVOT](https://docs.aws.amazon.com/redshift/latest/dg/r_FROM_clause-pivot-unpivot-examples.html) 是 Redshift 内置的一个函数，它允许你，嗯，进行数据透视。我这是什么意思？**数据透视允许你重塑数据，其中行中的值变为列，或列中的值变为行。**

PIVOT 可以帮助你：

+   在列中计数值

+   聚合行值

+   根据列或行值派生布尔字段

我最近在 Redshift 中使用了 PIVOT 来查找每个用户的不同页面是否活跃。为了做到这一点，我需要将 `page_type` 字段进行 PIVOT，并使用 `user_id` 字段来分组数据。

我在 PIVOT 函数中设置了一个条件，对每种不同的页面类型使用 COUNT(*)，因为每个用户只能拥有每种类型中的一个。

请记住，如果用户可以拥有每种页面类型的多个，那么使用 COUNT 返回布尔值将不起作用。

代码看起来是这样的：

```py
SELECT
  id, 
  has_homepage::boolean, 
  has_contacts_page::boolean, 
  has_about_page::boolean
FROM (SELECT id, page_type FROM user_pages WHERE is_active) 
PIVOT(COUNT(*) FOR page_type IN ('home' AS has_homepage, 'contact' AS has_contact_page, 'about' AS has_about_page))
```

没有使用 PIVOT，我不得不为每个 `page_type` 创建一个单独的 CTE，然后在最终的 CTE 中将它们全部连接起来。使用 PIVOT 使得我的代码更加清晰和简洁。

## LTRIM

**[LTRIM](https://docs.aws.amazon.com/redshift/latest/dg/r_LTRIM.html) 允许您从文本字段的开始处删除指定的字符串**。它允许您绕过使用 CHARINDEX 和 LENGTH 来修剪字符串的需要。

几周前，我花时间创建了一个自定义 dbt 宏，用于从文本字段中修剪字符串。我知道代码将需要多次使用，在多个用例中。当时，我还没有意识到这个函数甚至存在！

一旦我发现 LTRIM，我就删除了那个宏，并在所有引用该宏的地方简单地使用了这个函数。

假设你有一个数据导入工具，它会将工具的名称添加到你导入的每个字段的开头。为了修剪这个前缀，你会写这个：

```py
SELECT
  LTRIM('airbyte_', source_id) AS source_id,
  LTRIM('airbyte_', source_name) AS source_name 
FROM source_data
```

之前值为 `airbyte_32534058` 和 `airbyte_hubspot` 的值将不再是 `32534058` 和 `hubspot.`。

## NVL2

[NVL2](https://docs.aws.amazon.com/redshift/latest/dg/r_NVL2.html) 是 Redshift 独有的一个函数，它帮助评估 NULL 和 NOT NULL 值。它与 COALESCE 类似，但略有不同。

**NVL2 允许你指定一个列名，当列的值为 NOT NULL 时返回一个值，当列的值为 NULL 时返回另一个值。**

COALESCE 接受一个列名和两个或多个不同的值。它将评估每个值，直到找到一个 NOT NULL 的值。NVL2 只接受一个列名和两个值。如果条件没有正确满足，将返回一个数据类型。

例如，如果你有多个联系字段，你可以使用 NVL2 确保至少返回一个用户的联系值。

```py
SELECT 
  user_id, 
  NVL2(user_email, user_email, account_email) AS email_address 
FROM users
```

在这种情况下，如果一个用户在 `user_email` 列中没有电子邮件，NVL2 将检查他们是否有在 `account_email` 列中可以返回的字段。

## JSON_EXTRACT_PATH_TEXT

处理数据仓库中的 JSON 对象可能是个头疼的问题，但幸运的是，Redshift 中的 JSON_EXTRACT_PATH_TEXT 函数使得这个过程相当顺畅。

**JSON_EXTRACT_PATH_TEXT 允许你提取指定键的值，对于可能没有该键的记录，可以选择返回 NULL。** 与 JSON_PARSE 相比，这是一个优点，因为 JSON_PARSE 如果记录中没有你指定的键会抛出错误。

JSON_EXTRACT_PATH_TEXT 函数接受三个参数——你要解析的字段、你希望提取值的键的名称，以及一个布尔值，表示是否希望对于无效记录返回 NULL。

例如，假设你想要从一个 `user_contact_info` JSON 对象中提取一个用户的电子邮件。为此，你需要指定包含电子邮件值的键（在这种情况下是 `email`）。然后，为了处理没有这个键的记录，你需要指定 TRUE。

```py
SELECT
  user_id,
  JSON_EXTRACT_PATH_TEXT(user_contact_info, email, TRUE) AS user_email 
FROM users
```

现在，对于每个存在的电子邮件值，都将返回，而对于每个不存在的电子邮件，将返回 NULL。

## NULLIF

**NULLIF 允许你比较两个参数，如果它们相等则返回 NULL。** 如果它们不相等，则返回第一个参数。

这个函数在验证两个查询时很有用，其中你期望两个字段中的值相等。它也适用于你只想在字段不同时返回值的情况。

例如，如果我们想验证前面提到的两个字段，`user_email` 和 `account_email` 中的电子邮件是否相同，我们可以使用这个函数帮助我们识别那些值不同的用户。

```py
SELECT
  user_id, 
  user_email, 
  account_email
FROM users
WHERE NULLIF(user_email, account_email) IS NOT NULL
```

在这里，在 WHERE 条件中使用它允许我们返回 `user_email` 和 `account_email`，这样我们就可以正确地比较差异。

## 结论

现在你已经了解了一些 Redshift 独有的最有用的 SQL 函数，你可以在 Redshift 中自信地工作，并编写尽可能高效的查询。

记住，如果你正在编写的代码你认为可能已经有一个构建好的函数，请通过 [Redshift 文档](https://docs.aws.amazon.com/redshift/latest/dg/c_SQL_functions.html) 进行搜索！它们相当容易使用，并可以帮助你发现可以节省你编码时间的函数。

查询愉快！
