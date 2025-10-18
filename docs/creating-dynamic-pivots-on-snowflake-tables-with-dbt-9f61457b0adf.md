# 使用 dbt 在 Snowflake 表上创建动态数据透视表

> 原文：[`towardsdatascience.com/creating-dynamic-pivots-on-snowflake-tables-with-dbt-9f61457b0adf`](https://towardsdatascience.com/creating-dynamic-pivots-on-snowflake-tables-with-dbt-9f61457b0adf)

![Possessed Photography 在 Unsplash 上的照片](img/af864ac6da877a60b76ae47cfa6a4fc7.png)

[Possessed Photography](https://unsplash.com/@possessedphotography?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上的照片

## 什么是数据透视表？

当处理表格数据时，您通常会以最适合日常运营的格式呈现这些数据。例如，代表不同客户购买交易的行。

数据透视表允许您将行旋转到列中，为大型数据集创建更组织化和易于消化的格式。您还可以聚合数据，例如计算总和、平均值或计数，并将这些结果作为每个汇总类别的唯一列显示。

让我们看看一个有助于描述的视觉图。在这里，我们按用户值分组，然后计算每个交易的计数总和，并为每个产品创建一个唯一的列。

![作者图片](img/857d2b95239dd27b7807c432949c475e.png)

作者图片

## 手动方法

我们大多数人会通过为每个类别编写带有 case 语句的 SQL 来处理这个问题。虽然这对于简单情况有效，但如果您需要包含在 case 语句中的值集更动态，维护它可能是一场噩梦，导致数据分析中数据不完整的问题。

```py
SELECT
 User,
 SUM(CASE WHEN Product = 'Apple' THEN Count ELSE 0 END) AS Apple,
 SUM(CASE WHEN Product = 'Orange' THEN Count ELSE 0 END) AS Orange,
 SUM(CASE WHEN Product = 'Cherry' THEN Count ELSE 0 END) AS Cherry
FROM
 your_table_name
GROUP BY
 User;
```

我曾尝试使用原始 SQL 和创建一个处理此问题的存储过程来解决这个问题。然而，我直到遇到 dbt 并利用其一些更高级的功能，才解决了这个问题。

## dbt 是什么？

dbt 是当今数据社区中非常流行的工具。如果您在互联网上搜索类似 [现代数据堆栈](https://www.fivetran.com/blog/what-is-the-modern-data-stack) 的术语，几乎在每张图片或文章中，您都会看到对 dbt 的引用。它无处不在；如果您是数据从业者，您必须学习它。

dbt 代表数据构建工具，根据他们的 [网站](https://www.getdbt.com/product/what-is-dbt)，他们将其描述为：

> *dbt™ 是一种以 SQL 为首的转换工作流程，它允许团队快速且协作地部署遵循软件工程最佳实践（如模块化、可移植性、CI/CD 和文档）的分析代码。数据团队中的任何人都能够安全地贡献生产级的数据管道。*

通过利用 dbt，您可以创建动态数据透视表！让我们看看。

## 使用 dbt 创建动态数据透视表

随着你对 DBT 的熟练程度提高，你可能会遇到 [Jinja 和宏](https://docs.getdbt.com/docs/build/jinja-macros) 的概念。利用 Jinja 是一个在 Python 生态系统中被广泛使用的模板语言。dbt 支持使用 Jinja 创建脚本，当编译时，输出数据库或数据仓库可以解释的标准 SQL 代码。你可能从其使用花括号 { } 的语法中认出它。Jinja 允许我们与代码创建进行基于逻辑的交互，以构建这些动态查询。

如果我们动态地列出构建该查询的步骤，它可能看起来像这样：

1.  获取所有独特商品的列表

1.  清理任何违反列命名规范的商品名称（空格、特殊字符、数字等）

1.  创建一个循环，遍历列表并为每个元素构建一个 CASE 语句

让我们看看在 dbt 中如何做到这一点。

首先，让我们获取所有商品列表 – 我们将把这个作为 Jinja 函数，它最终不会出现在最终的 SQL 代码中，但会在 dbt 编译 SQL 文件时执行。

![图片由作者提供](img/6461c5b5b063dcb929034c28ebb24824.png)

图片由作者提供

这是一个非常简单的选择语句，用于获取所有不同的商品名称。然而，你可以将任何所需的 SQL 选择逻辑放入该查询中。请注意，函数的名称位于关键字 set 之后的第 一行。

接下来，我们需要运行该查询并将结果转换为我们可以稍后循环或迭代的列表。第一行将执行我们刚才定义的查询，接下来的代码将把它转换成一个值列表。else 语句是必需的，以便成功运行，其中你需要生成一个空列表，如果查询由于某种原因没有返回结果。

![图片由作者提供](img/a168e7c1c79ff182d35704b2a9bed2f2.png)

图片由作者提供

我们必须构建我们的逻辑来遍历列表并动态创建我们的 CASE 语句。注意，我们有一个以前两行开始的正常查询，然后我们看到插入的额外 Jinja 语法，这将创建我们的动态 SQL。这里有两个额外的技巧：

+   将无效字符替换为下划线 – 例如空格和破折号。你可以通过简单地管道连接它们来添加你想要的任何数量到替换列表中。

+   为了保持一致性，降低文本。

+   并且 "loop.last" 条件将在除了最后一行之外的 CASE 行后插入一个逗号。

![图片由作者提供](img/4d20dce371179611a431379faf94a249.png)

图片由作者提供

当你编译上述所有代码时，你会得到以下完美的 SQL 语法

```py
select
user,
 count(case when product = 'Apple' then 1 end) as apple, 
 count(case when product = 'Orange' then 1 end) as orange
from pivot_example
group by user
```

输出是原始数据的完美转置。

![图片由作者提供](img/d510ec153751a2e1ddec79fe31c4a099.png)

图片由作者提供

## 更新分类值

如文章所述，我们希望使其动态化。让我们通过插入两行带有两个新产品的行来尝试。注意，第二个产品的名称中包含无效的空格，这不能用作列名。替换命令将为我们处理这个问题。

```py
INSERT INTO pivot_example (user, product, count) VALUES
('C', 'Cherry', 1),
('C', 'Lemon and Lime', 1);
```

接下来，我们需要在 dbt 中再次构建视图，并且数据仓库中的转置代码将进行更新。注意，我们自动添加了两个新产品！

![作者图片](img/34e44edf6a39cda6c65c72c8d097dc1a.png)

作者图片

## 保持视图更新

如上所述，我们需要在 dbt 中重新构建转置视图以识别新值。这可以通过 dbt 中的简单自动化实现，称为作业。您可以创建一个每晚运行或适合您的时间间隔运行的作业，它将仅运行新的转置视图构建命令。这将是一个快速高效的作业，确保您的视图始终反映最新的值。

![作者图片](img/961ce913bf3dbaff42f9c295daf5a861.png)

作者图片

## 参考源代码

如果您想查看更复杂的示例代码，请参阅这个 [[Gist](https://gist.github.com/broepke/5187c602f2d34d929de8badc998932bb)](https://gist.github.com/broepke/01c0f3c8fb23bfa1b6a9c63c9f5244ea) 在 [GitHub](https://github.com/broepke/dbt-dka/blob/main/models/staging/pivots/stg_pivots.sql)。您也可以在这个 Gist 中查看查询的完整编译版本。最后，这个博客中使用的简单示例也可以在 GitHub 上找到。

## 结论

总之，掌握 dbt 中的转置表简化了大型数据集的转换和组织，并增强了数据工作流程的灵活性和可维护性。通过在 dbt 中利用 Jinja 和宏，您可以创建动态的、无错误的 SQL 查询，以适应数据的变化，确保您的分析保持准确和最新。这种方法节省了时间和精力，并使数据从业者能够更多地关注从数据中提取见解，而不是与复杂的 SQL 脚本搏斗。

*如果您喜欢阅读这样的故事并想支持我作为作家，请考虑注册成为 Medium 会员。每月 5 美元，即可无限访问数千篇文章。如果您使用[我的链接](https://medium.com/@broepke/membership)注册，我将获得一小笔佣金，而无需额外费用。*
