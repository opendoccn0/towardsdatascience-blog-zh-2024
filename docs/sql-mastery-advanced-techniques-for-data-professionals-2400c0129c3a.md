# SQL 精通：数据专业人士的高级技术

> 原文：[`towardsdatascience.com/sql-mastery-advanced-techniques-for-data-professionals-2400c0129c3a`](https://towardsdatascience.com/sql-mastery-advanced-techniques-for-data-professionals-2400c0129c3a)

在我担任 Chime 首席数据分析师期间，三个关键的 SQL 技术——窗口函数、正则表达式和公用表表达式（CTE）——显著提高了我的能力，使我从中级水平跃升至首席分析师角色所需的专业水平。本文详细介绍了这些技术，以便你可以提升你的技能并解锁数据探索的新维度。

## 窗口函数

窗口函数（或分析函数）可以在与当前行相关的多行上进行计算，并允许你计算如下内容：

+   排名

+   运行总计

+   7 天移动平均值（即当前行之前 7 行的平均值）

使用窗口函数创建排名是分析和数据科学中一种极其强大的技术。考虑这个 `transactions` 数据集，其中包含客户进行的交易。

![一个示例交易表截图，由我使用 ChatGPT 创建的虚拟数据。](img/af21c0f71055a21e353f42ba3063e518.png)

一个示例交易表截图，由我使用 ChatGPT 创建的虚拟数据。

### 排名窗口函数：

排名窗口函数允许我们添加一个列来为每位客户的第一次、第二次、第三次等交易生成排名。我们还可以通过 `amount` 对他们的最大到最小交易进行排名。

+   `RANK()` 根据指定的标准为每个分区内的行分配排名。

+   `PARTITION BY` 将结果集划分为分区，并为每个分区单独计算排名。

+   `ORDER BY` 决定了每个分区内行的排名顺序，较早的行获得较低的排名。

```py
SELECT *
, row_number() OVER (PARTITION BY user_id ORDER BY amount desc) AS transaction_amt_rank
FROM transactions;
```

![这里我们有我们的 `transaction_amt_rank`，它按金额降序对每位客户的交易进行排名（最大值 = 排名 1）。](img/57daf4663738a3f56d25a6b1e93093f2.png)

这里我们有我们的 `transaction_amt_rank`，它按金额降序对每位客户的交易进行排名（最大值 = 排名 1）。

在 SQL 中，你可以使用多种不同的窗口函数，它们之间有一些差异：rank()、dense_rank()、row_number() 都有所不同，我个人喜欢使用 row_number()，因为它没有重复。要了解更多信息，请查看 [Data Camp 的速查表](https://www.datacamp.com/cheat-sheet/sql-window-functions-cheat-sheet?utm_source=google&utm_medium=paid_search&utm_campaignid=19589720830&utm_adgroupid=152984017374&utm_device=c&utm_keyword=&utm_matchtype=&utm_network=g&utm_adpostion=&utm_creative=684592141418&utm_targetid=dsa-2219652736216&utm_loc_interest_ms=&utm_loc_physical_ms=9003078&utm_content=DSA~blog~SQL~utm_campaign=230119_1-sea~dsa~tofu_2-b2c_3-us_4-prc_5-na_6-na_7-le_8-pdsh-go_9-na_10-na_11-na&gad_source=1&gclid=Cj0KCQjwk6SwBhDPARIsAJ59GwfebSUP2LHeVfKpDm3JD1pTio2CpUlpDLjqN-rhpJ60a-A954pHRmsaAsW0EALw_wcB)

* * *

## 正则表达式

什么是 Regex？Regex 是一种数据魔法✨，是模式匹配和文本操作的有力工具。

> **Regex** 代表 "正则表达式"，是一系列字符，用于搜索和定位与模式匹配的特定字符序列。

![由我创建的图像，使用 DALL-E。这是 DALL-E 对 Regex 的解释。](img/86b5be1a5e4730f28da0c24be42904fc.png)

由我创建的图像，使用 DALL-E。这是 DALL-E 对 Regex 的解释。

如果我们看看我们的模拟交易数据，我们有一系列商家名称，但其中大多数都附加了一些额外的东西，比如 "TARGET #5326."。这个问题在交易数据中非常常见，每个零售地点都是唯一的，商家名称通常包含额外信息，但在分析消费行为时，我们只关心这个人去了 "Target"。

![](img/dd65131385c3aa023dab3905a7926e9f.png)

TL;DR 想要所有的 "Target"，无论其后跟的数字或单词是什么，都只说 "Target"。这就是正则表达式在你的工具箱中成为一个极其强大的工具的地方。

> 让我们看看我们如何实现这一点的代码：

```py
REGEXP_REPLACE(source, pattern, replacement [, flags])
```

+   **🔎 正则表达式：** 这部分的意思是，*"我将给你一个特殊的模式来查找，"* 这比说 "找到确切的单词‘Starbucks’" 更灵活。

+   **🛠️ 替换：** 这意味着，*"一旦找到模式，就用我告诉你的内容替换它。"* 它指定了一旦在源字符串中找到该模式，就应该用指定的替换文本替换它。

+   `source`：你想要在其中执行替换的字符串。

+   `pattern`：在 `source` 中搜索的正则表达式模式。

+   `replacement`：用 `pattern` 找到的匹配项替换的字符串。

+   `flags`（可选）：修改正则表达式引擎如何解释模式的附加标志，例如大小写敏感。

```py
-- here we're removing any *numbers* from our merchant_name
SELECT merchant_name
  , REGEXP_REPLACE(merchant_name, '[0-9]', '', 'g')  as merchant_name_cleaned
  , count(distinct id) as txn_cnt
FROM
  transactions
group by 1 order by count(distinct id) desc
```

这样可以清理一下，在其他情况下也可能有用，但它并没有做太多使 `merchant_name` 更不独特的事情，运行上面的代码仍然会留下很多多余的字符。

> 因此，让我们用更高级的 Regex 来尝试一下。

下面我们正在搜索由至少一个数字夹在字母数字字符之间的模式，并将它们替换为空字符串。末尾的 `'g'` 标志表示应该替换所有模式的实例，而不仅仅是第一个。

```py
SELECT merchant_name
  , REGEXP_REPLACE(merchant_name, '[0-9]', '', 'g')  as merchant_name_cleaned1
  , REGEXP_REPLACE(merchant_name, '[[:alnum:]]*[[:digit:]][[:alnum:]]*', '', 'g') AS merchant_name_cleaned2
  , count(distinct id) as txn_cnt
FROM
  transactions
group by 1,2 order by count(distinct id) desc
```

![](img/680d9cbd497130e6dcd59653606926fa.png)

这很好，但它并不能处理所有情况。值得注意的是，我们仍然在一些商家名称的末尾遇到了一些讨厌的 "#Y73"。

> 那我们该如何解决这个问题，真正清理我们的商家名称呢？当然是通过✨嵌套 Regex✨！

```py
select merchant_name,
--- **NEST** our previous two regex into one 
REGEXP_REPLACE(
    REGEXP_REPLACE(merchant_name, '#[[:alnum:]]*', '', 'g'),
    '[[:alnum:]]*[[:digit:]][[:alnum:]]*',
    '','g'
) AS combined_cleaned_merchant_name
, count(distinct id)

from transactions
group by 1,2
order by 3 desc
```

> 让我们分解一下我们的最终清理代码（上面）：

+   第一个 `REGEXP_REPLACE` 函数针对的是以哈希 `#` 开头，后跟字母数字字符的段，这是我们已识别为数据中的“噪音”的常见模式。

+   第二个 `REGEXP_REPLACE` 函数查找任何包含数字的序列，无论是单独的还是与字母混合的，并消除它们。

这种双管齐下的方法帮助我们有效地去除多余的字符，留下像 "TARGET" 这样的干净商家名称，而不是 "TARGET #5326"，并留下一个真正漂亮且实用的新商家名称，我将其命名为 `combined_cleaned_merchant_name`

![我们现在有了干净整洁的商家名称，随时可用于任何分析，这是添加到我们的表中以极大地提高数据质量的绝佳新列。](img/e10061c4dad63ae4ad5898c17269866a.png)

我们现在有了干净整洁的商家名称，随时可用于任何分析，这是添加到我们的表中以极大地提高数据质量的绝佳新列。

* * *

## CTEs

常用表表达式 (CTEs) 是 SQL 的一个特性，允许你定义一个临时结果集，然后你可以引用它。CTEs 是一种强大的方式，通过将它们分解成更易于管理的部分来简化复杂的逻辑和查询。这个过程通过将它们拆分成基本部分来简化通常复杂的查询，这些部分可以在查询重写中使用和重复使用。

> tl;dr CTEs 是你进入 SQL 高级水平的途径

![由我创建的图像，使用 DALL-E](img/527ed53105e4679de8471b1021200064.png)

由我创建的图像，使用 DALL-E

### CTEs 的工作原理：

CTEs 使用 `WITH` 关键字定义，后跟 CTE 名称和一个包含查询的 AS 子句。然后，CTE 可用于主查询，可以像常规表或子查询一样处理。

```py
WITH x AS (
  SELECT
    [Your Query Here]
)
SELECT * FROM x;
```

这里是一个 CTE（命名为 "x"）在 SQL 中的基本结构，使用我们之前的学习，我们可以轻松地创建和访问一个子集事务，这是每个用户的首次购买，带有我们新清洗的商家名称，我们可以用其他查询来引用它。

```py
with x as (select id, transaction_timestamp, user_id, amount

, REGEXP_REPLACE(
    REGEXP_REPLACE(merchant_name, '#[[:alnum:]]*', '', 'g'),
    '[[:alnum:]]*[[:digit:]][[:alnum:]]*',
    '','g') AS merchant_name_cleaned
, row_number () over (partition by user_id order by transaction_timestamp) as user_txn_rank

from transactions
)

select * 
from x
where user_txn_rank = 1
```

理解 CTEs 的概念就像在 SQL 之旅中解锁了一个新层次——把它想象成从熟练的学徒变成巫师。在你的咒语书中有了 CTEs，你可以轻松地分割和剖析你的数据，为深入分析或以曾经繁琐或神秘的方式与其他查询结合。

> CTEs 不仅使你的查询更易读和组织，它们还打开了通往以前隐藏在“太难”或“太复杂”领域分析的门户。

总之，**拥抱窗口函数、正则表达式和 CTEs** 将 SQL 从一种查询语言转变为构建复杂数据故事的强大工具 ✨

这篇文章为高级 SQL 技术提供了一个入口，通过掌握这些技术，你不仅可以磨练你的分析技能，还可以在数据探索中开启新的维度。

感谢阅读！

### 来源 + 推荐资源：

+   Atlassian. "使用公共表表达式。"来自 [`www.atlassian.com/data/sql/using-common-table-expressions`](https://www.atlassian.com/data/sql/using-common-table-expressions)。

+   DataCamp. "SQL 窗口函数速查表." 从 [`www.datacamp.com/cheat-sheet/sql-window-functions-cheat-sheet`](https://www.datacamp.com/cheat-sheet/sql-window-functions-cheat-sheet) 获取。
