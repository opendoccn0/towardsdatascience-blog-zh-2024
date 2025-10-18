# 数据模型设计 101：复合键与代理键

> 原文：[`towardsdatascience.com/data-model-design-101-composite-vs-surrogate-keys-032d8e1defe1`](https://towardsdatascience.com/data-model-design-101-composite-vs-surrogate-keys-032d8e1defe1)

我最近一直在编写一个数据模型来表示我们业务的新部分。数据需要提出很多问题，因为它很难直观理解。

数据模型要求我将来自两个不同来源的相似但不同的数据集合并成一个数据集。每次合并两个数据集时，考虑将作为新数据集主键的唯一键都是至关重要的。

不幸的是，你不能假设每个数据集的主键会转移到结果集中。这是因为这些键，如果它们是递增整数，往往会从数据集到数据集重复。

然而，你可以创建一个新的键。

在这篇文章中，我们将讨论在数据模型中创建唯一键的两种选项——代理键或复合键。这些之间有什么区别？何时应该使用一个而不是另一个？ 

## 代理键与复合键的比较

**复合键由多个标识字段组成，这些字段组合在一起是唯一的。** 它们由现实世界的值创建，其含义在阅读时可以理解

**代理键是为了成为主键而生成的，不包含任何现实世界的意义。** 它们通常是使数据检索快速简便的哈希值。

## 何时使用代理键与复合键

当你仍然希望维护数据值时，复合键是理想的。虽然复合键是字段的唯一组合，但你可以根据这些值生成一个新字段，以便更容易地进行记录的唯一查找。

这就是我建议在数据模型中使用复合键时的做法。我们将介绍一种简单的方法，使用 SQL 或 dbt 在你的任何数据模型中生成复合键。

当你不需要维护数据值，并希望有一个快速高效的数据检索方式时，代理键是理想的。这些通常用于数据集在 3 个或更多字段上是唯一的情况下，使得复合键难以使用。它们也用于非常大的表中，其中复合键可能不实用。

## 如何生成复合键

使用基本的 SQL 创建复合键非常简单。你只需要连接两个或更多的字段：

```py
SELECT
  user_id || customer_signup_year AS _user_ck
FROM users_2023_unioned_users_2024
```

在做这件事之前，确保检查 NULL 值。如果这些字段中的任何一个可能是 NULL，你需要想出如何处理，以确保这些 NULL 值不会持续存在于你的复合键中。

如果使用数据转换工具如 dbt，我强烈建议将这个简单的函数转换成一个宏，你可以在多个不同的数据模型中重复使用。

```py
{% macro generate_composite_key(column_name_1, column_name_2) -%} 

  {{ column_name_1 }} || {{ column_name_2 }}

{%- endmacro %}
```

现在，你可以在生成复合键时简单地引用这个宏！

```py
SELECT 
  {{ generate_composite_key('user_id', 'customer_signup_year' }} AS _user_ck
FROM users_2023_unioned_users_2024
```

这在添加更多复杂的逻辑来处理 NULL 值时尤其有用。

## 如何生成代理键

要生成代理键，你可以基于我们用来生成复合键的相同逻辑。你只需将 MD5 函数添加到连接字段中。

```py
SELECT
  md5(user_id || customer_signup_year) AS _user_sk
FROM users_2023_unioned_users_2024
```

SQL 中的 MD5 函数返回一个字符串的 128 位校验和，可以用作哈希键。

注意一点——确保用于生成这些键的字段的数据类型在所有生成它们的位置都是相同的。如果数据类型不同，键值将会变化。

dbt 在 dbt_utils 包中有一个特别有用的函数用于[生成代理键](https://github.com/dbt-labs/dbt-utils?tab=readme-ov-file#generate_surrogate_key-source)，这是作为包的一部分。最好的部分是它为你处理任何 NULL 值，因此你不需要自己构建这个逻辑。

```py
SELECT
  {{ dbt_utils.generate_surrogate_key(['user_id', 'customer_signup_year']) }} AS _user_sk 
FROM users_2023_unioned_users_2024
```

使用这个函数，如果`user_id`或`customer_signup_year`是 NULL，该函数将处理它，以确保值在函数的每次使用中都会重复。

## 结论

数据建模需要做出很多架构选择，尤其是在键的选择上。选择正确的键可以使你的数据模型更加用户友好、更快、更高效。

在决定使用复合键还是代理键时，务必记住以下 3 件事：

+   对于最终用户来说，看到构成键的值是否有帮助？

+   数据模型将有多大？

+   是否需要处理 NULL 值？

让这些问题引导你决定为你的模型做出哪些架构决策。祝数据建模愉快！

为了更容易理解复杂的数据概念，请[订阅](https://learnanalyticsengineering.substack.com/)我的免费每周通讯。
