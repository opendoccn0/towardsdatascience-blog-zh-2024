# 高级数据科学 SQL

> 原文：[`towardsdatascience.com/advanced-sql-for-data-science-43a045ae4143`](https://towardsdatascience.com/advanced-sql-for-data-science-43a045ae4143)

这个故事深入探讨了数据科学从业者将有用的高级 SQL 技术。在这篇文章中，我将详细探讨我在分析项目中每天使用的专家级 SQL 查询。SQL，连同现代数据仓库，构成了数据科学的骨架。它是数据操作和用户行为分析不可或缺的工具。我将讨论的技术旨在实用且对数据科学有益。SQL 的精通是一项宝贵的技能，对于各种项目至关重要，这些技术显著简化了我的日常工作。我希望它对你也很有用。

* * *

由于 SQL 是数据仓库和商业智能专业人士主要使用的语言，因此它是跨数据平台共享数据的理想选择。其强大的功能促进了无缝的数据建模和可视化。它仍然是任何数据团队以及市场上几乎每个数据平台最受欢迎的通信方式。

我们将使用 BigQuery 的标准 SQL 语法。它免费，并且运行我写的查询和提供的查询非常容易。

### 递归 CTE

同样，我们可以使用 Python 的 `faker` 库，通过 SQL 中的递归 CTE 来模拟测试数据。

```py
 WITH RECURSIVE
    CTE_1 AS (
        (SELECT 0 AS iteration)
        UNION ALL
        SELECT iteration + 1 AS iteration FROM CTE_1 WHERE iteration < 3
    )
    SELECT iteration FROM CTE_1
    ORDER BY 1 ASC
```

输出将是这样的：

![图片由作者提供.](img/65b46420a27e3aa8fc574af8afd6955b.png)

图片由作者提供。

在 BigQuery 以及许多其他数据仓库解决方案中，CTE（公用表表达式）可以是**非递归**或**递归**的。`RECURSIVE`关键字允许在 WITH 子句中进行递归（例如，WITH RECURSIVE）。

递归 CTE 会持续执行，直到没有新的结果产生，这使得它们非常适合查询层次结构和图数据。在我们的案例中，执行将停止由 `where` 子句定义：`FROM CTE_1 WHERE iteration < 3`

> 相比之下，非递归 CTE 只执行一次。

主要区别在于，非递归 CTE 只能引用前面的 CTE，而不能引用自身，而递归 CTE 可以引用自身，以及前面的或后面的 CTE。

### 处理图数据

使用递归 CTE 处理图数据非常方便。在数据科学领域，图是一个相当整洁的概念，几乎无处不在被使用。在数据工程中，我经常使用 `依赖图` 来展示我的数据管道中的数据血缘。

我们可以使用递归 SQL 技术来评估图中的可达性。在下面的代码片段中，我们将找到可以从图 `SampleGraph` 中的 `node` `table_5` 达到的 `nodes`。

```py
WITH RECURSIVE
  SampleGraph AS (
    --      table_1               table_5
    --      /                      / 
    --  table_2 - table_3    table_6   table_7
    --      |               /
    --   table_4       table_8
    SELECT 'table_1' AS from_node, 'table_2' AS to_node UNION ALL
    SELECT 'table_1', 'table_3' UNION ALL
    SELECT 'table_2', 'table_3' UNION ALL
    SELECT 'table_3', 'table_4' UNION ALL
    SELECT 'table_5', 'table_6' UNION ALL
    SELECT 'table_5', 'table_7' UNION ALL
    SELECT 'table_6', 'table_8' UNION ALL
    SELECT 'table_7', 'table_8'
  ),
  R AS (
    (SELECT 'table_5' AS node)
    UNION ALL
    (
      SELECT SampleGraph.to_node AS node
      FROM R
      INNER JOIN SampleGraph
        ON (R.node = SampleGraph.from_node)
    )
  )
SELECT DISTINCT node FROM R ORDER BY node;
```

输出：

![图片由作者提供](img/a1dd797d555e8dc47a1ca9687717af7b.png)

图片由作者提供

递归 CTE 非常昂贵，我们希望确保它们被用于预期目的。如果你的查询不涉及图或层次数据，探索替代方案可能更有效，例如，与非递归 CTE 结合使用 LOOP 语句。

> 此外，请注意无限递归。我们不想让我们的 SQL 永远运行。

### 模糊匹配和近似 JOIN

它在需要将两个具有相似但不完全相同值的数据集进行连接的情况下特别有用。这些场景需要更复杂的方法来确保准确的数据匹配。**模糊匹配**技术是数据分析师在**近似 JOIN**中经常依赖的高级 SQL 方法的一个很好的例子。

为了说明这一点，考虑以下 SQL 片段：

```py
with people as (
select 'gmail' as domain, '[[email protected]](/cdn-cgi/l/email-protection)' as email
union all
select 'gmail' as domain, '[[email protected]](/cdn-cgi/l/email-protection)' as email
)

, linkedin as (
select
 'gmail'          as domain
,'Dave Robinson'  as name  
)

, similarity as (
select 
  linkedin.name   as name 
, linkedin.domain as domain
, people.email
, fhoffa.x.levenshtein(linkedin.name, people.email) similarity_score
from linkedin 
join people
 on linkedin.domain = people.domain
)

select
*
, row_number() over (partition by name order by similarity_score) as best_match
from 
similarity
```

我们可以应用诸如 `ngramdistance`（在 Clickhouse 中可用）和 `levenshtein`（BigQuery）之类的邻近度函数来识别彼此相似的电子邮件。

分数越低表示匹配度越好：

![图由作者提供](img/5f4fffa97081d80ebe326e181b4d2775.png)

图由作者提供

这种方法在匹配实体（例如个人等）的任务中证明非常有用，即使用它们的属性（例如电子邮件地址）从两个不同的数据集中进行匹配。当处理来自 LinkedIn、Crunchbase 和类似来源的数据时，这是一个直接的场景，我们需要对齐用户信息。

### **使用 LEAD 和 LAG 操作符计算用户活动和会话**

窗口函数在数据科学中非常有用。

我们经常需要计算会话来聚合用户活动。下面的示例演示了如何在 SQL 中完成它。

```py
 -- models/sessions.sql
-- mock some data
with raw_event_data as (
    select 'A' as user_id, timestamp_add(current_timestamp(), interval -1 minute) as timestamp union all
    select 'A' as user_id, timestamp_add(current_timestamp(), interval -3 minute) as timestamp union all
    select 'A' as user_id, timestamp_add(current_timestamp(), interval -5 minute) as timestamp union all
    select 'A' as user_id, timestamp_add(current_timestamp(), interval -36 minute) as timestamp union all
    select 'A' as user_id, timestamp_add(current_timestamp(), interval -75 minute) as timestamp

)
-- calculate sessions:
SELECT
    event.user_id || '-' || row_number() over(partition by event.user_id order by event.timestamp) as session_id
    , event.user_id
    , event.timestamp as session_start_at
    , lead(timestamp) over(partition by event.user_id order by event.timestamp) as next_session_start_at
FROM (
    SELECT
        e.user_id
        , e.timestamp
        , DATE_DIFF(
             e.timestamp
            ,LAG(e.timestamp) OVER(
                PARTITION BY e.user_id ORDER BY e.timestamp
                )
            , minute
            ) AS inactivity_time  
        FROM raw_event_data AS e
      ) as event
    WHERE (event.inactivity_time > 30 OR event.inactivity_time is null)
```

输出如下：

![使用 SQL 计算用户会话。图由作者提供。](img/81f24dcbff6974f79a6b3126daf5ad8e.png)

使用 SQL 计算用户会话。图由作者提供。

这是在数据科学团队必须处理原始用户参与事件数据的情况下，正确获取聚合活动的一种广泛使用的方法。

> 这种方法的优点是我们不需要依赖具有流式技术的数据工程师或维护 Kafka 服务器 [1]。
> 
> [**精通 Python 中的数据流**](https://towardsdatascience.com/mastering-data-streaming-in-python-a88d4b3abf8b)

在这种数据模型下，回答用户分析问题变得简单直接。它可能是一个简单的事件计数，但现在它是会话分析。例如，为了计算平均会话时长，我们可以使用以下 SQL：

```py
SELECT
  COUNT(*) AS sessions_count,
  AVG(duration) AS average_session_duration
FROM (
  SELECT session_id
        , DATEDIFF(minutes, MIN(events.timestamp), MAX(events.timestamp)) AS duration
  FROM sessions
  LEFT JOIN events on events.user_id = sessions.user_id
        AND events.timestamp >= events.session_start_at
        AND (events.timestamp < sessions.next_session_start_at OR sessions.next_session_start_at is null)
  GROUP BY 1
)
```

### 使用 NTILE()

NTILE() 是一个有用的编号函数，通常用于分析中获取指标的分布，例如销售、收入等。使用 NTILE() 的最常见 SQL 语句可能如下所示：

```py
SELECT
    NTILE(4) OVER ( ORDER BY amount ) AS sale_group,
    product_id,
    product_category,
    soccer_team,
    amount as sales_amount
FROM sales
WHERE sale_date >= '2024-12-01' AND sale_date <= '2024-12-31';
```

它按 `amount` 排序返回销售分布，分为 4 个均匀的桶。

我发现它特别方便用于跟踪像移动应用中 **登录时长**（以秒为单位）这样的指标。例如，通过将我的应用连接到 Firebase，我可以监控每个用户的登录过程需要多长时间。

![图片由作者提供](img/44e9a12fb9257bc4305244e7f0bcc4b1.png)

图片由作者提供

这个函数根据行的顺序将行分成指定数量的桶，并为每一行分配一个桶号作为 `+1` – 一个常数整数表达式。每个桶内的行可以最多相差一行。将总行数除以桶数的任何余数将 **均匀分布** 在桶中，从桶 1 开始。如果指定的桶数为 NULL、0 或负数，将生成错误。下面的 SQL 说明了我是如何计算 **中位数** 登录时长的：

```py
-- Looker Studio dataset:
select (case when tile = 50 then 'median' when tile = 95 then '95%' else '5%' end) as tile
    , dt
    , max(cast( round(duration/1000) as numeric)/1000 ) max_duration_s
    , min(cast( round(duration/1000) as numeric)/1000 ) min_duration_s

from (
    select 
         trace_info.duration_us duration
        , ntile(100) over (partition by (date(event_timestamp)) order by trace_info.duration_us) tile
        , date(event_timestamp) dt

    from firebase_performance.my_mobile_app 
    where 
        date(_partitiontime) >= parse_date('%y%m%d', @ds_start_date) and date(_partitiontime) <= parse_date('%y%m%d', @ds_end_date)
        and 
        date(event_timestamp) >= parse_date('%y%m%d', @ds_start_date)
        and 
        date(event_timestamp) <= parse_date('%y%m%d', @ds_end_date)
    and lower(event_type) = "duration_trace"
    and lower(event_name) = 'logon'
) x
WHERE tile in (5, 50, 95)
group by dt, tile
order by dt
;
```

> 中位数和 k 分位数是分析数据的有价值统计量

### 使用 FOLLOWING AND PRECEDING

当我们需要检查特定记录之前或之后的窗口时，我们会想使用 FOLLOWING AND PRECEDING 这些 SQL 操作符。

### 移动平均

这通常用于计算一个 **移动（滚动）平均**。考虑下面的 SQL。它说明了如何进行操作，这是数据分析中的一个标准任务。

```py
-- mock data
with temperatures as (
    select 'A' as city, timestamp_add(current_timestamp(), interval -1 day) as timestamp  ,15 as temperature union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -3 day) as timestamp  ,15 union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -5 day) as timestamp  ,15 union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -36 day) as timestamp ,20 union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -75 day) as timestamp ,25

)

SELECT
  city,
  day,
  AVG(temperature) OVER(PARTITION BY city ORDER BY UNIX_DATE(date(timestamp)) 
                RANGE BETWEEN 14 PRECEDING AND CURRENT ROW) AS rolling_avg_14_days,
  AVG(temperature) OVER(PARTITION BY city ORDER BY UNIX_DATE(date(timestamp)) 
                RANGE BETWEEN 30 PRECEDING AND CURRENT ROW) AS rolling_avg_30_days
FROM (
  SELECT date(timestamp) day, city, temperature, timestamp
  FROM temperatures
)
```

我们模拟了一些数据来展示计算过程，输出结果如下：

![移动平均。图片由作者提供](img/03fddf2d8a589c8ace97ddf745241c0f.png)

移动平均。图片由作者提供。

事实上，通过简单地看一下上面的图片就可以很容易地证明它是有效的。

### 计算 移动平均收敛发散 (MACD)

广泛被投资者使用的 移动平均收敛发散 (MACD) 是一个技术指标，用于确定买卖的最佳市场进入点。

> MACD 也可以使用 PRECEDING 来计算

我们需要一个 26 期的指数移动平均 (EMA)，然后从 12 期的 EMA 中减去它。信号线，它有助于解释 MACD，是 MACD 线本身的九期 EMA。

下面的 SQL 说明了如何进行计算：

```py
-- mock data
with temperatures as (
    select 'A' as city, timestamp_add(current_timestamp(), interval -1 day) as timestamp  ,15 as temperature union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -3 day) as timestamp  ,15 union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -5 day) as timestamp  ,15 union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -12 day) as timestamp ,20 union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -26 day) as timestamp ,25
)
, data as (
SELECT
  city,
  day,
  temperature,
  AVG(temperature) OVER(PARTITION BY city ORDER BY UNIX_DATE(date(timestamp)) 
                RANGE BETWEEN 12 PRECEDING AND CURRENT ROW) AS rolling_avg_12_days,
  AVG(temperature) OVER(PARTITION BY city ORDER BY UNIX_DATE(date(timestamp)) 
                RANGE BETWEEN 26 PRECEDING AND CURRENT ROW) AS rolling_avg_26_days
FROM (
  SELECT date(timestamp) day, city, temperature, timestamp
  FROM temperatures
)
)

select s.day,
    s.temperature,
    s.rolling_avg_12_days,
    s.rolling_avg_26_days,
    s.rolling_avg_12_days - l.rolling_avg_26_days as macd
from
 data s
join 
 data l
on
 s.day = l.day
```

输出：

![图片由作者提供.](img/53876a686bf261819a4e4868d50d32af.png)

图片由作者提供。

### 百分比变化

这个标准指标也可以使用 LEAD 和 LAG 来计算。下面的 SQL 说明了如何进行操作。

```py
-- mock data
with temperatures as (
    select 'A' as city, timestamp_add(current_timestamp(), interval -1 day) as timestamp  ,15 as temperature union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -3 day) as timestamp  ,15 union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -5 day) as timestamp  ,15 union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -12 day) as timestamp ,20 union all
    select 'A' as city, timestamp_add(current_timestamp(), interval -26 day) as timestamp ,25
)

SELECT
  city,
  day,
  temperature,

    (temperature - lag(temperature) over (order by day))*1.0/lag(temperature) over (order by day)*100
FROM (
  SELECT date(timestamp) day, city, temperature, timestamp
  FROM temperatures
) 
```

输出：

![图片由作者提供.](img/d79b77bee685e8c072eafb2bca4155bd.png)

图片由作者提供。

## 使用 FOLLOWING AND UNBOUNDED FOLLOWING 进行营销分析

与 PRECEDING 类似，这在我们需要编译一个项目列表，例如事件或购买，以创建一个 **漏斗** 数据集时特别有用。使用 **PARTITION BY** 允许你将每个分区内的所有后续 **事件** 进行分组，无论它们的数量如何。

这个概念的一个很好的例子是 **营销漏斗**。

> 我们的数据库可能包括一系列相同类型的重复事件，但理想情况下，你希望将每个事件与不同类型的事件的后续事件相链接。

让我们假设我们需要获取用户在漏斗中执行 `join_group` 事件之后的所有事件。下面的代码解释了如何做到这一点：

```py
-- mock some data
with d as (
select * from unnest([
  struct('0003f' as user_pseudo_id, 12322175 as user_id, timestamp_add(current_timestamp(), interval -1 minute) as event_timestamp, 'join_group' as event_name),
  ('0003',12,timestamp_add(current_timestamp(), interval -1 minute),'set_avatar'),
  ('0003',12,timestamp_add(current_timestamp(), interval -2 minute),'set_avatar'),
  ('0003',12,timestamp_add(current_timestamp(), interval -3 minute),'set_avatar'),
  ('0003',12,timestamp_add(current_timestamp(), interval -4 minute),'join_group'),
  ('0003',12,timestamp_add(current_timestamp(), interval -5 minute),'create_group'),
  ('0003',12,timestamp_add(current_timestamp(), interval -6 minute),'create_group'),
  ('0003',12,timestamp_add(current_timestamp(), interval -7 minute),'in_app_purchase'),
  ('0003',12,timestamp_add(current_timestamp(), interval -8 minute),'spend_virtual_currency'),
  ('0003',12,timestamp_add(current_timestamp(), interval -9 minute),'create_group'),
  ('0003',12,timestamp_add(current_timestamp(), interval -10 minute),'set_avatar')
  ]
  ) as t)

  , event_data as (
SELECT 
    user_pseudo_id
  , user_id
  , event_timestamp
  , event_name
  , ARRAY_AGG(
        STRUCT(
              event_name AS event_name
            , event_timestamp AS event_timestamp
        )
    ) 
    OVER(PARTITION BY user_pseudo_id ORDER BY event_timestamp ROWS BETWEEN 1 FOLLOWING AND  UNBOUNDED FOLLOWING ) as next_events

FROM d
WHERE
DATE(event_timestamp) = current_date()

)

-- Get events after each `join_group` event per user
select
*
from event_data t
where event_name = 'join_group'
;
```

我之前在这里写过关于它[2]，还有一个更高级的市场漏斗示例：

> [**初学者高级 SQL 技巧**](https://towardsdatascience.com/advanced-sql-techniques-for-beginners-211851a28488)

### 探索性数据分析

在进行机器学习、人工智能、数据科学或工程任务之前，直接在您表中的数据上使用 SQL 进行分析通常更有效率。事实上，您现在甚至可以使用 SQL 构建机器学习模型——BigQuery ML 就是这一能力的典型例子。趋势很明确：一切都在日益向数据仓库转移。

![EDA. 图片由作者提供。](img/91ba5c97fd34d24b0e43b316d658e783.png)

EDA. 图片由作者提供。

使用 Pandas 获取**唯一列值**很容易，但我们在 SQL 中能这样做吗？

下面的 SQL 片段提供了一个方便的脚本来实现这一点。在 **BigQuery** 中运行此代码（将‘your-client’替换为您的项目名称）：

```py
DECLARE columns ARRAY<STRING>;
DECLARE query STRING;
SET columns = (
  WITH all_columns AS (
    SELECT column_name
    FROM `your-client.staging.INFORMATION_SCHEMA.COLUMNS`
    WHERE table_name = 'churn'
  )
  SELECT ARRAY_AGG((column_name) ) AS columns
  FROM all_columns
);

SET query = (select STRING_AGG('(select count(distinct '||x||')  from `your-client.staging.churn`) '||x ) AS string_agg from unnest(columns) x );
EXECUTE IMMEDIATE 
"SELECT  "|| query
;
```

输出：

![EDA. 图片由作者提供。](img/a30d5080d1db7be57e5ee0edf02e5fba.png)

EDA. 图片由作者提供。

### 描述数据集

我们可以使用 SQL 脚本来描述我们数据仓库中的表。我将稍微修改上述 SQL 并添加 **mean, max, min, median, 0.75 分位数，0.25 分位数**，因此最终的 **SQL** 将如下所示：

```py
DECLARE columns ARRAY<STRING>;
DECLARE query1, query2, query3, query4, query5, query6, query7 STRING;
SET columns = (
  WITH all_columns AS (
    SELECT column_name
    FROM `your-client.staging.INFORMATION_SCHEMA.COLUMNS`
    WHERE table_name = 'churn' 
        and  data_type IN ('INT64','FLOAT64')
  )
  SELECT ARRAY_AGG((column_name) ) AS columns
  FROM all_columns
);

SET query1 = (select STRING_AGG('(select stddev( '||x||')  from `your-client.staging.churn`) '||x ) AS string_agg from unnest(columns) x );
SET query2 = (select STRING_AGG('(select avg( '||x||')  from `your-client.staging.churn`) '||x ) AS string_agg from unnest(columns) x );
SET query3 = (select STRING_AGG('(select PERCENTILE_CONT( '||x||', 0.5) over()  from `your-client.staging.churn` limit 1) '||x ) AS string_agg from unnest(columns) x );
SET query4 = (select STRING_AGG('(select PERCENTILE_CONT( '||x||', 0.25) over()  from `your-client.staging.churn` limit 1) '||x ) AS string_agg from unnest(columns) x );
SET query5 = (select STRING_AGG('(select PERCENTILE_CONT( '||x||', 0.75) over()  from `your-client.staging.churn` limit 1) '||x ) AS string_agg from unnest(columns) x );
SET query6 = (select STRING_AGG('(select max( '||x||')  from `your-client.staging.churn`) '||x ) AS string_agg from unnest(columns) x );
SET query7 = (select STRING_AGG('(select min( '||x||')  from `your-client.staging.churn`) '||x ) AS string_agg from unnest(columns) x );

EXECUTE IMMEDIATE (
"SELECT 'stddev' ,"|| query1 || " UNION ALL " ||
"SELECT 'mean'   ,"|| query2 || " UNION ALL " ||
"SELECT 'median' ,"|| query3 || " UNION ALL " ||
"SELECT '0.25' ,"|| query4 || " UNION ALL " ||
"SELECT '0.75' ,"|| query5 || " UNION ALL " ||
"SELECT 'max' ,"|| query6 || " UNION ALL " ||
"SELECT 'min' ,"|| query7
)
;
```

它生成所有标准 EDA 指标：

![SQL 中的 Describe()。图片由作者提供。](img/37f49e5b96952f1b4aa88e4fed7f11f5.png)

SQL 中的 Describe()。图片由作者提供。

> EDA 可以轻松地使用 SQL 进行

例如，我们可以应用 SQL 来分析两个变量之间的相关性，例如**信用评分**和**余额**。基于 SQL 的解决方案的美丽之处在于，我们可以轻松地可视化结果，并使用现代 BI 工具在所有变量之间创建散点图。

![变量分布。图片由作者提供。](img/082103d1c907670a6193a64d56557289.png)

变量分布。图片由作者提供。

例如，在我之前的某个故事中，我比较了 SQL 和 Pandas 中的 EDA 来计算诸如**标准差**和**相关矩阵**[3]之类的指标。

> [**使用 BigQuery SQL 进行探索性数据分析？简单！**](https://towardsdatascience.com/exploratory-data-analysis-with-bigquery-sql-easy-69895ac4eb9e)

### 结论

时间序列分析是数据科学的重要组成部分。在这个故事中，我涵盖了数据科学用例中最流行的 SQL。我经常使用这些查询，希望这将对你的数据科学项目有所帮助。

使用 SQL 脚本，我们可以自动化查询，执行探索性数据分析，并在任何商业智能工具中直接可视化结果。现代数据仓库内置了机器学习工具，例如 BigQuery ML 等，这也简化了机器学习建模过程。

> [**用户流失预测**](https://towardsdatascience.com/user-churn-prediction-d43c53e6f6df)

虽然 Python 仍然是数据科学家强大的工具，提供了强大的脚本功能，但 SQL 也能高效地处理数据分析任务。对于可视化结果，类似 SQL 的设置提供了更优越的仪表板体验。一旦配置了仪表板，就无需重新运行查询或笔记本，这使得它成为一个一次性设置，可以简化流程。将现代数据建模工具添加到这个环境设置中，将使一切达到更高的自动化水平，具有强大的数据质量检查和单元测试。 

> [**高级数据建模**](https://towardsdatascience.com/advanced-data-modelling-1e496578bc91)

### 推荐阅读：

[1] [`medium.com/towards-data-science/mastering-data-streaming-in-python-a88d4b3abf8b`](https://medium.com/towards-data-science/mastering-data-streaming-in-python-a88d4b3abf8b)

[2] [`towardsdatascience.com/advanced-sql-techniques-for-beginners-211851a28488`](https://towardsdatascience.com/advanced-sql-techniques-for-beginners-211851a28488)

[3] [`medium.com/towards-data-science/exploratory-data-analysis-with-bigquery-sql-easy-69895ac4eb9e`](https://medium.com/towards-data-science/exploratory-data-analysis-with-bigquery-sql-easy-69895ac4eb9e)

[4] [`www.mssqltips.com/sqlservertip/7164/sql-while-loop-examples-alternatives/`](https://www.mssqltips.com/sqlservertip/7164/sql-while-loop-examples-alternatives/)

[5] [`cloud.google.com/bigquery/docs/recursive-ctes`](https://cloud.google.com/bigquery/docs/recursive-ctes)

[6] [`medium.com/towards-data-science/advanced-data-modelling-1e496578bc91`](https://medium.com/towards-data-science/advanced-data-modelling-1e496578bc91)
