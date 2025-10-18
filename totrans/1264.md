# 在 BigQuery 中改进 RFM 模型的方法

> 原文：[`towardsdatascience.com/ways-of-improving-your-rfm-model-in-bigquery-40bb83e267f4`](https://towardsdatascience.com/ways-of-improving-your-rfm-model-in-bigquery-40bb83e267f4)

**RFM**（最近一次购买、频率、金额）模型以其简单性和易于实施而成为客户关系管理的一个伟大工具，为客户行为提供了有价值的见解。

在我之前的文章“**[如何在 BigQuery 中创建 RFM 模型](https://medium.com/towards-data-science/how-to-create-an-rfm-model-in-bigquery-5ca7bbbd4687)**”的基础上，本文将探讨改进模型的方法。

### 本文将涵盖以下内容：

+   **如何创建客户评分**

+   **替代 RFM 分箱方法**

+   **将里程碑添加到模型中**

+   **将模型扩展到包括电子邮件互动**

+   **构建月度 RFM 模型并回溯过去月份**

* * *

![由作者创建](img/2dd93507634720a65609154c91c8c71f.png)

由作者创建

因此，你的 RFM 模型已经在 BigQuery 中运行，将客户分为**冠军**、**潜在忠诚客户**、**有流失风险**等群体。这是一个很好的开始，但我们还可以更进一步。

虽然将客户划分为这些群体可以讲述一个美好的故事，但添加我称之为**客户评分**的单一、直观的指标可以加强模型。

* * *

### 为什么需要客户评分以及客户评分是什么？

![通过 DALL-E 创建](img/0ab1ebd8cd317c056f0fbfe774aae99d.png)

通过 DALL-E 创建

想想上次你决定购买手机的时候。市场上有很多选择，试图在预算范围内找出具有最佳相机、电池寿命或屏幕的手机，可能会感觉压力很大。

这就是技术评测网站派上用场的地方。以**DxOMark**或**[benchmarks.ul](https://benchmarks.ul.com/)**为例。他们将所有那些复杂的排名简化为简单的评分。

这样比较智能手机既简单又方便，无需深入了解这些评分是如何产生的。

这基本上就是**客户评分**的含义。就像那些实用的评分让选择手机变得更容易一样，客户评分通过将所有客户行为简化为一个易于获取的数字，简化了理解客户的过程。

### 如何创建客户评分

让我们创建一个客户评分，基于上次我们使用的 RFM 模型。

```py
WITH rfm_groupings AS (
SELECT
    customer_id,
    NTILE(5) OVER (ORDER BY days_since_last_visit desc) AS recency_rank,
    NTILE(5) OVER (ORDER BY total_visits) AS frequency_rank,
    NTILE(5) OVER (ORDER BY total_spend) AS monetary_rank,
FROM
    (
    SELECT
        customer_id,
        DATE_DIFF(current_date() - 1, max(order_date), day) as days_since_last_visit,
        COUNT(order_date) AS total_visits,
        SUM(total_spend) as total_spend,
    FROM
        `medium_examples.fake_transactions`
    GROUP BY
        customer_id
    )
)

SELECT
    *
FROM
    rfm_groupings
```

我们根据客户最近一次购物的时间、购物频率以及消费金额将客户进行了分组。现在，我们将进一步细化，将其划分为 100 个细分市场，而不仅仅是五个。因此，我们不仅可以说某人在消费排名的前 40%（第四分位数），还可以说他们位于第 66 个百分位数。

```py
 NTILE(100) OVER (ORDER BY days_since_last_visit desc) AS recency_rank_detailed,
    NTILE(100) OVER (ORDER BY total_visits) AS frequency_rank_detailed,
    NTILE(100) OVER (ORDER BY total_spend) AS monetary_rank_detailed,
```

![五分位数与百分位数比较](img/c53916c3f6dd68c528df5725689f0c59.png)

五分位数与百分位数比较

然后，我们将这些百分位数与一些反映我们/业务重要性的自定义权重混合。例如，在我的设置中，我决定客户最近一次购物占他们分数的 25%，他们购物的频率占 40%，他们花费的金额占 35%。这样，我们给我们的忠实常客额外的认可。

```py
cast
(
    ceil
    (
        (recency_rank_detailed * 0.25) + 
        (frequency_rank_detailed * 0.40) + 
        (monetary_rank_detailed * 0.35)
    )
as int64
) as customer_score
```

![](img/5b1b8d8eada9f56a90af5e4632f75f24.png)

现在，我们的客户不再只是被粗略地分为几个大类别；他们各自都有一个分数，这让我们一眼就能看出谁对我们品牌更有价值。

此外，这个客户评分对于检查变化（如 A/B 测试）实际上如何影响客户行为非常有用。在测试前后查看分数可以帮助加强哪个版本真正获胜。

```py
WITH rfm_groupings AS (
SELECT
    customer_id,
    NTILE(5) OVER (ORDER BY days_since_last_visit desc) AS recency_rank,
    NTILE(5) OVER (ORDER BY total_transactions) AS frequency_rank,
    NTILE(5) OVER (ORDER BY total_spend) AS monetary_rank,
    NTILE(100) OVER (ORDER BY days_since_last_visit desc) AS recency_rank_detailed,
    NTILE(100) OVER (ORDER BY total_transactions) AS frequency_rank_detailed,
    NTILE(100) OVER (ORDER BY total_spend) AS monetary_rank_detailed,
FROM
    (
    SELECT
        customer_id,
        DATE_DIFF(current_date() - 1, max(order_date), day) as days_since_last_visit,
        COUNT(order_date) AS total_transactions,
        SUM(total_spend) as total_spend,
    FROM
        `medium_examples.fake_transactions`
    GROUP BY
        customer_id
    )
)

SELECT
    customer_id,
    concat(recency_rank, frequency_rank, monetary_rank) as rfm_segment,
    cast
    (
        ceil
        (
            (recency_rank_detailed * 0.25) + 
            (frequency_rank_detailed * 0.40) + 
            (monetary_rank_detailed * 0.35)
        )
    as int64
    ) as customer_score
FROM
    rfm_groupings
```

* * *

![](img/bb4dd891aa6de89ae27cf66b41cee585.png)

## **转向不同的分组方法**

我们现在的模型使用一个名为 NTILE 的函数将客户分成组，称为五分位数。但问题是：如果许多客户非常相似（或我们的数据集并没有那么多样化），你可能会看到客户每次运行模型时都在组间跳来跳去。

这有点像处于两个县之间的边界。一步之遥可能会让你从一边跳到另一边，让你看起来在县之间来回跳跃，实际上并没有移动多少。

![通过 DALL-E 创建](img/16426ca8c1066d8b19c66c1374c79185.png)

通过 DALL-E 创建

这可能会让我们偏离轨道，使我们误以为人们的习惯在改变，而实际上它们几乎保持不变。让我们来看看一些不同的客户分组方法，而不仅仅是之前我们一直在使用的 NTILE 方法。

* * *

### 固定值的分组

首先，我们可以考虑为我们的组设置特定的截止点。这有其优点和缺点。以下是一个频率的例子。

```py
CASE
    WHEN total_transactions <= 1 THEN 1
    WHEN total_transactions <= 3 THEN 2
    WHEN total_transactions <= 5 THEN 3
    WHEN total_transactions <= 10 THEN 4
    WHEN total_transactions > 10 THEN 5
END AS frequency_rank
```

**优点：**

+   **清晰明确：** 你确切地知道每个组代表什么，这使得事情变得简单直接且一致，与 NTILE 方法不同，后者每次运行时都可能发生变化。

+   **量身定制：** 你可以设置你的组来匹配你对客户的了解。比如说，如果你注意到大多数人只买一次或两次，你可以将这作为一个单独的组。

**缺点：**

+   **不平衡的组：** 如果你设置自己的组，你可能会发现有些人很多，而其他人几乎没有人。这并不一定是坏事，但这是需要记住的事情。

+   **保持新鲜感：** 随着时间的推移和业务或客户的变化，你的组可能需要调整。曾经是 VIP 客户的人可能不再适用。

* * *

### NTILE 的更精细分组

另一个想法——使用 NTILE 将客户基础切割成更小的部分，比如十分位（10 组）或百分位（100 组）。

这种方法使得那些边缘案例不再是问题，因为你在处理组与组之间的小得多差异。这就像放大来看得更清楚。

**但是，这里有一个问题。** 当你细分你的群体时，分组可能会变得更具挑战性。突然之间，你有了大量的细分群体要管理，而且很难确定如何定位或理解它们。

```py
NTILE(5) OVER (ORDER BY total_visits) AS frequency_rank_quintile,
NTILE(10) OVER (ORDER BY total_visits) AS frequency_rank_decile,
NTILE(100) OVER (ORDER BY total_visits) AS frequency_rank_percentile,
```

固定值和 NTILE 都有其优点。这实际上取决于对你来说什么最有效，你的数据看起来如何，以及你的目标是什么。在细节和简单性之间找到合适的平衡是确保客户群真正为你的营销计划服务的关键。

* * *

![图片](img/f27a0bef42543be34de3ec0cb78cccc0.png)

## **将里程碑添加到模型中**

让我们通过整合我称之为“里程碑”的字段来完善我们的 RFM 模型。这关注的是客户首次购买以来所经过的时间长度。这不仅关乎他们购物的频率或他们的消费，而是关乎他们与公司的关系有多久。

![通过 DALL-E 创建](img/7d88db024966ec752c00f5d508235908.png)

通过 DALL-E 创建

这使我们能够更可靠地判断我们的哪些客户是新的、长期忠诚的，或者是不活跃/休眠的。以下是我的里程碑：

+   **新来者（1 个月）**：在过去一个月内完成首次购买的客户。他们是公司最新的成员。

+   **嵌套（1-3 个月）**：相对较新，仍在了解我们。

+   **成立（3-12 个月）**：他们已经有一些时间来与我们品牌互动了。

+   **多年（1-3 年）**：他们与我们有着更长的历史。

+   **长期（3 年以上）**：他们代表了我们的长期关系。

```py
CASE 
        WHEN time_since_first_order <= 30 then "Newcomers (1 Month)"
        WHEN time_since_first_order <= 90 then "Nesting (1 - 3 Months)"
        WHEN time_since_first_order <= 365 then "Established (3 - 12 Months)"
        WHEN time_since_first_order <= (365 * 3) then "Multi-Year (1 - 3 Years)"
        WHEN time_since_first_order > (365 * 3) then "Long-Term (3+ Years)"
END AS milestones,
```

为什么要把这个加入我们的模型呢？好吧，虽然看到谁在买什么可能很有启发性，但我相信知道他们与我们购物的时间长短可以给我们提供另一层洞察。

有时，在 RFM 中，我们通过看到谁最近购买了东西但购买不多来猜测谁是新客户（R = 4-5，F = 1）。但，说实话，这种方法可能并不总是准确。

将“里程碑”这一方面引入 RFM 模型使事情更加清晰。这不仅关乎发现最新的购买，而是关乎看到我们与每个客户的整个历史。这有助于我们看到整个故事，展示我们的客户关系是如何随着时间的推移而发展的，并据此调整我们的营销策略。

* * *

![图片](img/22fc72240377a987e98ca61d2e74c8a3.png)

## **将电子邮件互动纳入模型**

为什么不更仔细地看看客户是如何与你的电子邮件互动的呢？点击你的电子邮件之一意味着他们可能对你提供的商品或服务更感兴趣，而那些根本不点击的人则不然。

由于**苹果的邮件隐私保护**影响了打开率，我们正在关注电子邮件点击来衡量兴趣。但这里有一个问题：不是每个人都会收到相同数量的电子邮件。有些人收到 15 封，有些人只有 3 封，因此我们需要在判断谁真正参与时保持公平。

![由 Brett Jordan 在 Unsplash 上的照片](img/83aca43449350f8aaada1926c623feac.png)

照片由 [Brett Jordan](https://unsplash.com/@brett_jordan?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

我们首先查看点击率，这是正确方向的一步。但仍然有一些挑战。

例如，如果有人点击了 1 封邮件中的 1 封，那就是 100%的点击率——听起来不错，对吧？但然后你还有另一个人点击了 10 封邮件中的 8 封。他们的点击率为 80%，因此在排行榜上比第一个客户低，但他们与我们保持更一致的互动。

为了使竞争更加公平，我们可以引入一个缩放系统，该系统不仅考虑他们点击的频率，还考虑他们有机会点击的邮件数量。我们在这里使用对数缩放，这意味着我们奖励大量的点击，而不公平对待那些点击邮件较少的人。

```py
CEIL(
  (
    LOG(1 + emails_clicked) 
    * 
    (emails_clicked / NULLIF(emails_received, 0))
  ) * 100
, 1) AS weighted_engagement_score
```

这里是一些关于参与度评分可能看起来像的例子。

![图片](img/71d841d733c22d3a8ab33faf51b2edc6.png)

该公式考虑了你点击邮件的频率和数量。所以，如果你在一堆邮件中点击很多，比如 19 封中的 16 封，你将获得高分（104 分），因为这表明你对我们所发送的内容非常感兴趣。但是，如果你只点击了一封，因为你只收到一封邮件，你的分数（31 分）就不会那么高。

这有助于我们发现真正的邮件爱好者——那些不仅参与你的电子邮件营销，而且有很多机会这样做的人。这是关于平衡数量和热情，使我们的模型既公平又富有洞察力。

通过将这个评分添加到我们现有的 RFM 模型中，使用相同的 NTILE 函数，我们得到了一个新的改进的 RFM-E 模型。

* * *

![图片](img/4903e334ab784c3313a8acabe3fd669d.png)

## 建立月度 RFM 模型及回溯

你是否想过你的客户的购物习惯是如何随时间变化的？我认为通过每月拍摄每个客户在 RFM 模型中的位置快照来关注这一点非常重要。

感兴趣吗？以下是设置方法。

![Isaac Smith 在 Unsplash 上的照片](img/0d190a4a77ad9ed4e2f854a3015a5bc6.png)

照片由 [Isaac Smith](https://unsplash.com/@isaacmsmith?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

设置这个比听起来简单。首先，我们使用 `date_trunc(current_date(), month)` 获取当前月份。为了使我们的查询整洁，我们将这个日期存储在一个变量中，并在整个查询中使用它。这样，我们确保我们的快照能够捕捉到客户细分在月份开始时的状态。

这是我的查询中的设置。我还包括了文章中之前提到的客户评分和里程碑。

```py
DECLARE month_snapshot DATE;
SET month_snapshot = date_trunc(current_date(), month);

WITH rfm_groupings AS (
SELECT
    customer_id,
    milestones,
    NTILE(5) OVER (ORDER BY days_since_last_visit desc) AS recency_rank,
    NTILE(5) OVER (ORDER BY total_transactions) AS frequency_rank,
    NTILE(5) OVER (ORDER BY total_spend) AS monetary_rank,
    NTILE(100) OVER (ORDER BY days_since_last_visit desc) AS recency_rank_detailed,
    NTILE(100) OVER (ORDER BY total_transactions) AS frequency_rank_detailed,
    NTILE(100) OVER (ORDER BY total_spend) AS monetary_rank_detailed,
FROM
    (
    SELECT
        customer_id,
        CASE 
            WHEN DATE_DIFF(month_snapshot, min(order_date), day) <= 30 then "Newcomers (1 Month)"
            WHEN DATE_DIFF(month_snapshot, min(order_date), day) <= 90 then "Nesting (1 - 3 Months)"
            WHEN DATE_DIFF(month_snapshot, min(order_date), day) <= 365 then "Established (3 - 12 Months)"
            WHEN DATE_DIFF(month_snapshot, min(order_date), day) <= (365 * 3) then "Multi-Year (1 - 3 Years)"
            WHEN DATE_DIFF(month_snapshot, min(order_date), day) > (365 * 3) then "Long-Term (3+ Years)"
        END AS milestones,
        DATE_DIFF(month_snapshot, max(order_date), day) as days_since_last_visit,
        COUNT(order_date) AS total_transactions,
        SUM(total_spend) as total_spend,
    FROM
        `medium_examples.fake_transactions`
    WHERE
        order_date < month_snapshot
    GROUP BY
        customer_id
    )
)
SELECT
    month_snapshot,
    customer_id,
    milestones,
    concat(recency_rank, frequency_rank, monetary_rank) as rfm_segment,
    cast
    (
        ceil
        (
            (recency_rank_detailed * 0.25) + 
            (frequency_rank_detailed * 0.40) + 
            (monetary_rank_detailed * 0.35)
        )
    as int64
    ) as customer_score
FROM
    rfm_groupings
```

![结果](img/d7a7dff686c055327674f5a00c3c963a.png)

结果

一旦运行了这个查询，你就可以将结果保存到表中。我强烈建议设置分区和聚类。

```py
<<variables>>

CREATE TABLE medium_examples.rfm_monthly_snapshot
PARTITION BY month_snapshot
CLUSTER BY milestones, rfm_segment
as 
(
  <<main query>>
) 
```

通过对 RFM 快照表进行分区和聚类，你确保了随着每个月度快照的增加，你的查询可以保持快速且成本效益高。这尤其重要，因为你很可能会频繁查询这个表，以分析客户行为随时间的变化。

![图片](img/08506b9275af53a357491be1c8f4aa5a.png)

在设置好你的表之后，现在你需要更新你的查询以将数据插入到表中。

```py
<<variables>>

INSERT INTO medium_examples.rfm_monthly_snapshot
(
  <<main query>>
)
```

接下来，自动化这个查询，使其在每个月初（或者如果你在等待完整数据，则晚几天）运行。这样，你无需额外努力，就能不断获得新的快照。

![图片](img/c77d238045994365aa9e12a23e7a5595.png)

* * *

![由 2H Media 在 Unsplash 上的照片](img/cb3711e1c0fa3a3f5f4bb319b6c779cf.png)

由[2H Media](https://unsplash.com/@2hmedia?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

## 补充前几个月的数据

如果你已经收集了几年的交易数据，你可能想要补上创建所有错过月份的月度快照。

最直接的方法是在查询开始时设置一个日期变量来标记快照的月份，如下所示：

```py
DECLARE month_snapshot DATE;
SET month_snapshot = "2024-02-01";
```

这种方法效果很好，但想象一下，如果你落后很多，需要逐月回溯多年。听起来像是一项繁琐的工作，对吧？

这里有一个更好的主意：将你的查询封装成一个存储过程。这样你可以通过调用过程来运行相同的查询，而且作为额外的好处，你可以将 month_snapshot 变量移动到过程声明中。

> 你很快就会明白这为什么是额外的好处！

```py
CREATE OR REPLACE PROCEDURE medium_examples.insert_rfm_monthly_snapshot(month_snapshot DATE)
BEGIN

--delete the declare and set variable lines--
<<main_query>>;
END
```

这允许我们通过单行代码调用过程并指定我们想要回填的月份。

```py
CALL `medium_examples.insert_rfm_monthly_snapshot`("2024-02-01");
```

这里是我为该过程编写的最终代码。

```py
CREATE OR REPLACE PROCEDURE medium_examples.insert_rfm_monthly_snapshot(month_snapshot DATE)
BEGIN

INSERT INTO medium_examples.rfm_monthly_snapshot
(
WITH rfm_groupings AS (
SELECT
    customer_id,
    milestones,
    NTILE(5) OVER (ORDER BY days_since_last_visit desc) AS recency_rank,
    NTILE(5) OVER (ORDER BY total_transactions) AS frequency_rank,
    NTILE(5) OVER (ORDER BY total_spend) AS monetary_rank,
    NTILE(100) OVER (ORDER BY days_since_last_visit desc) AS recency_rank_detailed,
    NTILE(100) OVER (ORDER BY total_transactions) AS frequency_rank_detailed,
    NTILE(100) OVER (ORDER BY total_spend) AS monetary_rank_detailed,
FROM
    (
    SELECT
        customer_id,
        CASE 
            WHEN DATE_DIFF(month_snapshot, min(order_date), day) <= 30 then "Newcomers (1 Month)"
            WHEN DATE_DIFF(month_snapshot, min(order_date), day) <= 90 then "Nesting (1 - 3 Months)"
            WHEN DATE_DIFF(month_snapshot, min(order_date), day) <= 365 then "Established (3 - 12 Months)"
            WHEN DATE_DIFF(month_snapshot, min(order_date), day) <= (365 * 3) then "Multi-Year (1 - 3 Years)"
            WHEN DATE_DIFF(month_snapshot, min(order_date), day) > (365 * 3) then "Long-Term (3+ Years)"
        END AS milestones,
        DATE_DIFF(month_snapshot, max(order_date), day) as days_since_last_visit,
        COUNT(order_date) AS total_transactions,
        SUM(total_spend) as total_spend,
    FROM
        `medium_examples.fake_transactions`
    WHERE
        order_date < month_snapshot
    GROUP BY
        customer_id
    )
)
SELECT
    month_snapshot,
    customer_id,
    milestones,
    concat(recency_rank, frequency_rank, monetary_rank) as rfm_segment,
    cast
    (
        ceil
        (
            (recency_rank_detailed * 0.25) + 
            (frequency_rank_detailed * 0.40) + 
            (monetary_rank_detailed * 0.35)
        )
    as int64
    ) as customer_score
FROM
    rfm_groupings
);
END
```

### 回顾过去

但如果你需要创建过去几个月的快照呢？没问题。使用 BigQuery 的**GENERATE_DATE_ARRAY**来创建你需要的所有月份的列表，然后遍历它们。

首先，在新的查询中，我们需要生成一个数组，包含我们希望回填的每个月份。在我的例子中，我的最早交易是"2017–01–01"，因此我的回填数组从"2017–02–01"开始。

```py
DECLARE MONTH_RANGE ARRAY<DATE>;
SET MONTH_RANGE = GENERATE_DATE_ARRAY("2017-02-01", "2024-02-01", INTERVAL 1 MONTH);
SELECT MONTH_RANGE;
```

![图片](img/aec641c07d695a396280fe182850872f.png)

接下来，我们构建我们的**for 循环**，告诉查询运行通过我们创建的**month_range**数组中存在的每个项目。然后，对于它遍历的每个月，执行一项特定任务。为了演示，我们可以选择 for 循环中持有的值。

```py
DECLARE MONTH_RANGE ARRAY<DATE>;
SET MONTH_RANGE = GENERATE_DATE_ARRAY("2017-02-01", "2024-02-01", INTERVAL 1 MONTH);

FOR MONTH IN (SELECT month_snapshot FROM UNNEST(MONTH_RANGE) as month_snapshot)
DO
    SELECT MONTH.month_snapshot;
END FOR;
```

![图片](img/8303c004005778830115415ad6f23fd8.png)

我们的循环准备好了，我们只需将 SELECT 语句替换为我们的过程，并给它传递 FOR LOOP 获取的月份。

```py
DECLARE MONTH_RANGE ARRAY<DATE>;
SET MONTH_RANGE = GENERATE_DATE_ARRAY("2017-02-01", "2024-02-01", INTERVAL 1 MONTH);

FOR MONTH IN (SELECT month_snapshot FROM UNNEST(MONTH_RANGE) as month_snapshot)
DO
    CALL `medium_examples.insert_rfm_monthly_snapshot`(MONTH.month_snapshot);
END FOR;
```

这样，你正在自动化这个过程，使得填补所有那些缺失月份变得轻而易举。

![图片](img/d0c31060803c9827b8d7b41d0a13249b.png)

不要忘记对你的数据表进行分区。这是一个明智的选择，因为它按月份组织你的数据，这样你就可以在任何给定时间只处理你需要的数据，这可以帮你节省成本。

一旦你的数据回填完成，你就可以轻松地看到客户的行为是如何随时间变化的。即使你的交易有点随机，就像我的例子一样，你也会开始看到客户群体在多年间的模式和变化。这是一种强大的方式来理解你的客户基础以及你与他们关系的演变。

![](img/9854fc782f9c66f6f71afb0dc86e0b3e.png)

* * *

![由 Victoria Tronina 在 Unsplash 上拍摄的照片](img/4ca68dcff8094125c5774d66da1cb7ff.png)

由 [Victoria Tronina](https://unsplash.com/@victoriaorvicky?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上拍摄的照片

这篇文章就到这里结束了。我希望你觉得这篇文章有帮助，如果你有任何问题，请随时评论，我会尽力回复。

我经常为 BigQuery 和 Looker Studio 写文章。如果你感兴趣，可以考虑在这里的 Medium 上关注我，了解更多内容！

> **除非另有说明，所有图像均为作者所有。**

***保持优雅，朋友们！汤姆***
