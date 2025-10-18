# ChatGPT vs. Claude vs. Gemini for Data Analysis (Part 1)

> 原文：[`towardsdatascience.com/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-1-821086810318`](https://towardsdatascience.com/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-1-821086810318)

## 目录

· 上下文 · 让我们比较他们的 SQL 技能！ · 第一轮：问题解决（LeetCode SQL） · 第二轮：业务逻辑 · 第三轮：查询优化 · 总结 · 接下来是什么

## 上下文

欢迎阅读我新系列的第一个部分，*ChatGPT vs. Claude vs. Gemini for Data Analysis*。在这个系列中，我将比较这些 AI 模型在各个数据科学和分析任务上的表现，旨在帮助数据爱好者和专业人士选择最适合他们需求的 AI 助手。

这里是我将要比较的具体模型。我选择这三个模型是因为它们都提供了一个易于访问且方便日常任务的聊天机器人界面。我使用了我的订阅账户来进行比较（是的，我上周为了这篇文章订阅了 Claude 和 Gemini Advanced 😂）。

**[ChatGPT](http://chatgpt.com) 4o**：对所有 ChatGPT 用户开放，但免费用户的使用限制较低。Plus 订阅每月 20 美元。

+   上下文窗口：128k 个 token

+   截至至 2023 年 10 月的数据集（[来源](https://platform.openai.com/docs/models/gpt-4o))

**Claude 3.5 Sonnet**：对所有[Claude.ai](https://claude.ai/new)用户开放，但免费用户的使用限制较低。专业计划每月 20 美元。

+   上下文窗口：200k 个 token

+   截至至 2024 年 4 月的数据集（[来源](https://docs.anthropic.com/en/docs/about-claude/models))

**Gemini Advanced**：[这里](https://gemini.google.com/app)可供 Google One AI Premium 计划订阅者使用，每月 20 美元（所有价格相同…）

+   上下文窗口：1 百万个 token ([详情](https://support.google.com/gemini/answer/14517446))

+   截至至 2023 年 11 月的数据集（[来源](https://ai.google.dev/gemini-api/docs/models/gemini))

![DALL·E 的图片](img/e6c9d2e8b08a707ccae384f917b1c31d.png)

DALL·E 的图片

* * *

## 让我们比较他们的 SQL 技能！

在本系列的第一篇文章中，我们将重点关注最基本的数据技能之一——SQL。每个数据分析师或科学家都需要 SQL，其相对简单的语法使其成为评估 LLMs 的理想起点。我将评估它们的查询准确性、效率、格式和解释。

我的评估包括十个问题，分为三个类别：

1.  **问题解决**：前三个问题来自[LeetCode SQL 问题](https://leetcode.com/problemset/database/)。这些问题有清晰的问题描述，包括输入和输出表结构，并且与面试题相似。

1.  **业务逻辑**：接下来的四个问题是我自己提出的问题。我将尝试模拟我们在工作中如何使用 SQL——我将提供实际的数据库集和业务问题或指标的简要描述。

1.  **查询优化**：在最后一部分，我将挑战大型语言模型（LLM）优化三个 SQL 查询。

让我们开始吧！

* * *

## 第一轮：问题解决（LeetCode SQL）

### 问题 1 – LeetCode SQL 262 [行程与用户](https://leetcode.com/problems/trips-and-users/description/)

我选择这个问题是因为它在 LeetCode 上被标记为“困难”，接受率低至 36.5%。其复杂性来自于在不同列上对同一表进行两次连接，并解释多个过滤器。

**GPT-4o**：GPT 在第一次尝试就提供了一个正确的解决方案，并有详细的解释。满分。

**Claude 3.5 Sonnet**：Claude 提供了带有详细解释的准确代码。满分。

```py
-- Claude's answer for reference
SELECT 
    t.request_at AS Day,
    ROUND(
        SUM(CASE 
            WHEN t.status = 'cancelled_by_driver' OR t.status = 'cancelled_by_client' 
            THEN 1 
            ELSE 0 
        END) / COUNT(*),
        2
    ) AS 'Cancellation Rate'
FROM 
    Trips t
JOIN 
    Users uc ON t.client_id = uc.users_id
JOIN 
    Users ud ON t.driver_id = ud.users_id
WHERE 
    uc.banned = 'No'
    AND ud.banned = 'No'
    AND t.request_at BETWEEN '2013-10-01' AND '2013-10-03'
GROUP BY 
    t.request_at
```

**Gemini Advanced**：Gemini 也提供了一个带有解释的正确查询，获得了满分。有趣的是，它在回答的末尾链接了一个 GitHub 仓库。看起来 Gemini 不仅基于其“知识”生成问题，还搜索了互联网。然而，它链接的仓库是一个随机的 LeetCode 练习仓库，甚至没有包括这个 SQL 问题……我认为链接搜索结果可以增强可信度。但如果结果是无关的，嗯，嗯？🤔

![Gemini 链接了一个随机的 GitHub 仓库（作者图片）](img/48635031d74eab51bd9779529f311dcd.png)

Gemini 链接了一个随机的 GitHub 仓库（作者图片）

### **问题 2 – LeetCode SQL 185 [部门前三个薪水](https://leetcode.com/problems/department-top-three-salaries/description/)**

这也是一个“困难”难度的 SQL 问题，需要使用窗口函数。

**GPT-4o**：GPT 使用窗口函数提供了一个正确的解决方案，并有清晰的解释。满分。

```py
-- GPT's solution for reference
WITH RankedSalaries AS (
    SELECT 
        e.id,
        e.name,
        e.salary,
        e.departmentId,
        d.name AS department,
        DENSE_RANK() OVER (PARTITION BY e.departmentId ORDER BY e.salary DESC) AS salary_rank
    FROM 
        Employee e
    JOIN 
        Department d ON e.departmentId = d.id
)
SELECT 
    department,
    name AS Employee,
    salary AS Salary
FROM 
    RankedSalaries
WHERE 
    salary_rank <= 3
ORDER BY 
    department, salary DESC, name;
```

**Claude 3.5 Sonnet**：Claude 还提供了一个类似的正确解决方案，并提供了全面的解释。满分。

**Gemini Advanced**：Gemini 提供了正确的解决方案，获得了满分。这次，它链接了一个包含 LeetCode SQL 解决方案的相关 GitHub 仓库和具体的 LeetCode 问题。我很高兴它没有犯同样的错误。

![Gemini 链接了一个相关的 GitHub 仓库和正确的 LeetCode 问题（作者图片）](img/f40d11f1d28eb641b001185f5c09e431.png)

Gemini 链接了一个相关的 GitHub 仓库和正确的 LeetCode 问题（作者图片）

### 问题 3 – LeetCode SQL 1341 [电影评分](https://leetcode.com/problems/movie-rating/)

我选择的最后一个问题是“中等”难度，但接受率却很低，只有 40.1%。它需要结合两个聚合的最高结果。

**GPT-4o**：解决方案正确且解释详尽，尽管有些冗长且效率不高。`MaxUser` 和 `MaxMovie` 的公用表表达式（CTE）是多余的。下面是 Claude 精巧的解决方案。因此，我给了它半分。

```py
-- GPT's solution
WITH UserRatings AS (
    SELECT 
        u.name AS user_name,
        COUNT(*) AS rating_count
    FROM 
        MovieRating mr
    JOIN 
        Users u ON mr.user_id = u.user_id
    GROUP BY 
        u.user_id
),
MovieRatingsInFeb2020 AS (
    SELECT 
        m.title,
        AVG(mr.rating) AS avg_rating
    FROM 
        MovieRating mr
    JOIN 
        Movies m ON mr.movie_id = m.movie_id
    WHERE 
        mr.created_at BETWEEN '2020-02-01' AND '2020-02-29'
    GROUP BY 
        m.movie_id
),
MaxUser AS (
    SELECT 
        user_name
    FROM 
        UserRatings
    WHERE 
        rating_count = (SELECT MAX(rating_count) FROM UserRatings)
    ORDER BY 
        user_name
    LIMIT 1
),
MaxMovie AS (
    SELECT 
        title
    FROM 
        MovieRatingsInFeb2020
    WHERE 
        avg_rating = (SELECT MAX(avg_rating) FROM MovieRatingsInFeb2020)
    ORDER BY 
        title
    LIMIT 1
)
SELECT user_name AS results FROM MaxUser
UNION ALL
SELECT title AS results FROM MaxMovie;
```

**Claude 3.5 Sonnet**：Claude 的解决方案干净高效，对两个子查询进行了解释。满分。

```py
-- Claude's solution
(SELECT name AS results
FROM Users u
JOIN MovieRating mr ON u.user_id = mr.user_id
GROUP BY u.user_id
ORDER BY COUNT(DISTINCT mr.movie_id) DESC, name
LIMIT 1)

UNION ALL

(SELECT title AS results
FROM Movies m
JOIN MovieRating mr ON m.movie_id = mr.movie_id
WHERE EXTRACT(YEAR_MONTH FROM mr.created_at) = 202002
GROUP BY m.movie_id
ORDER BY AVG(mr.rating) DESC, title
LIMIT 1);
```

**Gemini Advanced**：不幸的是，Gemini 的解决方案是错误的。过滤器`WHERE user_rank=1 OR movie_rank=1`抛出了语法错误，因为`combined_results`实际上没有`movie_rank`列。有趣的是，它链接到了一个包含正确解决方案的相关 GitHub 仓库，但它在自己的答案中没有利用这一点。（那么即使它搜索了互联网，它也不使用搜索结果中的解决方案吗？我真的很困惑……）

```py
-- Gemini's solution
WITH
-- 1\. Find the user with the most ratings
MostProlificUser AS (
    SELECT 
        u.name AS results,
        RANK() OVER (ORDER BY COUNT(*) DESC, u.name ASC) AS user_rank
    FROM MovieRating mr
    JOIN Users u ON mr.user_id = u.user_id
    GROUP BY u.name
),

-- 2\. Calculate average rating for movies in February 2020
MovieAvgRatings AS (
    SELECT 
        m.title AS results,
        AVG(mr.rating) AS avg_rating,
        RANK() OVER (ORDER BY AVG(mr.rating) DESC, m.title ASC) AS movie_rank
    FROM MovieRating mr
    JOIN Movies m ON mr.movie_id = m.movie_id
    WHERE mr.created_at BETWEEN '2020-02-01' AND '2020-02-29'
    GROUP BY m.title   

)

-- 3\. Combine results and filter for top ranks
SELECT results
FROM (
    SELECT results, user_rank FROM MostProlificUser
    UNION ALL
    SELECT results, movie_rank FROM MovieAvgRatings
) combined_results
WHERE user_rank = 1 OR movie_rank = 1;
```

### 第一轮回顾 🥁

在这一轮中，获胜者是**Claude 3.5 Sonnet**，它正确地回答了所有三个问题，并给出了清晰的解释。**GPT-4o**得了 2.5 分，由于查询效率低下而失去了 0.5 分。**Gemini Advanced**由于最后一题中的语法错误得了 2 分。它的“来源和相关内容”功能仍然不一致——有时不相关，有时与答案不匹配。

![第一轮得分（图片由作者提供）](img/cc085e10ecb842953edcd3af9f2bdeba.png)

第一轮得分（图片由作者提供）

* * *

## 第二轮：业务逻辑

### 奖励：数据集准备

在这一轮中，我计划上传假数据集到三个 AI 工具，提供有限描述，并让它们读取数据集来解释我的业务问题并编写 SQL 查询。但首先，我需要生成合成数据。

我也转向了大型语言模型（LLM）来协助这项任务。

![我生成合成数据集的提示（图片由作者提供）](img/84e4d1bc4f763d697ad13e108a537dce.png)

我生成合成数据集的提示（图片由作者提供）

**ChatGPT-4o**：它生成了四个带有下载链接的 CSV 文件。我印象深刻，因为 GPT 不仅创建了指定的列，还添加了很好地符合业务背景的额外列。它使用了`faker`包来生成看起来非常真实的假数据。

![GPT 生成的合成数据集。别担心，支付信息都是假的。（图片由作者提供）](img/a649c079ca1be40d7f905e467c416dc5.png)

GPT 生成的合成数据集。别担心，支付信息都是假的。（图片由作者提供）

![ChatGPT 使用了`faker`包来生成合成数据集（图片由作者提供）](img/2de10729711f93bfd8998466325359c2.png)

ChatGPT 使用了`faker`包来生成合成数据集（图片由作者提供）

**Claude 3.5 Sonnet**：Claude 提供了使用`np.random`方法生成合成数据集的 Python 代码。然而，它无法直接运行代码以提供 CSV 下载链接，并且它没有使用`faker`包，所以生成数据的感觉不太真实。

**Gemini Advanced**：在这次任务中，Gemini 的表现不佳。它生成了四个我可以打开的 Google 表格，但这些只是表格描述的表格 😂 。在后续的澄清后，它创建了只有 10 行数据的假表格，并拒绝提供更大的数据集。

![Gemini 创建了表格描述的表格（图片由作者提供）](img/78ec634aa44144d69505025f0832a587.png)

Gemini 创建了表格描述的表格（图片由作者提供）

### 加载数据集

准备好四个合成数据集后，我尝试将它们上传到三个 AI 工具（在新的对话线程中）。总文件大小为 920 KB，每个数据集包含 500 到 5,000 行。

![GPT 生成的文件（作者图片）](img/9c7cf0782a6e67539dc97561599e5546.png)

GPT 生成的文件（作者图片）

**ChatGPT-4o**: ChatGPT 成功加载了四个数据集，并为每个表格提供了预览。用户界面允许您展开表格进行更详细的检查。其[文件上传限制](https://help.openai.com/en/articles/8983719-what-are-those-file-upload-size-restrictions)为每个文件 512MB，一次对话最多可上传 10 个文件。

**Claude 3.5 Sonnet**: 当我尝试上传四个数据集时，Claude 返回了一个错误：“*对话长度超过限制 119%*。”这很令人惊讶，因为 Claude 3.5 Sonnet 的上下文窗口比 ChatGPT-4o 更大。尽管它们声明的[文件上传限制](https://support.anthropic.com/en/articles/8241126-what-kinds-of-documents-can-i-upload-to-claude-ai)为“*每个文件 30MB（最多 5 个文件）*”，但实际上限制似乎更低，可能是由于需求量大。最终，我不得不删除超过一半的行，将总文件大小减少到 320 KB，然后它才成功上传。

![Claude 的长度限制错误信息（作者图片）](img/9dbee49b9c85ff393e07c63b6cd3632a.png)

Claude 的长度限制错误信息（作者图片）

**Gemini Advanced**: Gemini 回复说，“*我无法协助您，因为我只是一个语言模型，没有理解和回应的能力.*” 🤖 ️因此，我不得不提供表格描述而不是实际数据集来回答后续问题。

![Gemini 的文件上传错误信息（作者图片）](img/3a3e6fd0cf1c801146005cfe0b0e503a.png)

Gemini 的文件上传错误信息（作者图片）

### 问题 4：月度销售额计算

提示：**请帮我写一个 SQL 查询，计算美国用户的每月总订单金额。**

**GPT-4o**: 它提供了正确的答案，并添加了一个过滤器`country = 'United States'`。根据其对数据集的理解，它主动添加了一个订单状态过滤器`order_status = 'Completed'`。我将给它满分和 0.5 分的加分。

**Claude 3.5 Sonnet**: 它也提供了一个正确的查询。对于“美国用户”的过滤器，它写成了`country = 'United States' OR countru = 'US'`。我故意将一些“United States”替换为“US”，以模拟现实世界数据的不一致性。我很高兴看到 Claude 注意到了这个细节 🎉 。它也获得了满分和 0.5 分的加分。

```py
--- Claude's SQL code for reference
SELECT 
    EXTRACT(YEAR FROM o.order_time) AS year,
    EXTRACT(MONTH FROM o.order_time) AS month,
    SUM(op.total_price) AS total_amount
FROM 
    orders o
JOIN 
    users u ON o.user_id = u.user_id
JOIN 
    ordered_products op ON o.order_id = op.order_id
WHERE 
    u.country = 'United States' OR u.country = 'US'
GROUP BY 
    EXTRACT(YEAR FROM o.order_time),
    EXTRACT(MONTH FROM o.order_time)
ORDER BY 
    year, month;
```

**Gemini Advanced**: Gemini 使用`country = 'United States'`过滤器生成了正确的查询，获得了满分。

### 问题 5：新用户数量

提示：**请帮我写一个 SQL 查询，计算每个月的新用户数量。新用户是指在该月首次下单的用户。**

**GPT-4o、Claude 3.5 Sonnet**和**Gemini Advanced**：三者都提交了正确的查询，获得了满分。

```py
--- Gemini's SQL code for reference
WITH first_orders AS (
    SELECT 
        user_id, 
        MIN(order_time) AS first_order_time
    FROM orders
    GROUP BY user_id
)
SELECT 
    DATE_TRUNC('month', first_order_time) AS first_order_month,
    COUNT(DISTINCT user_id) AS num_first_time_users
FROM first_orders
GROUP BY first_order_month
ORDER BY first_order_month;
```

### 第 6 题：畅销产品类别

提示：**请帮我写一个 SQL 查询，获取每月总订单金额最高的前 5 个热门产品类别。**

**GPT-4o、Claude 3.5 Sonnet**和**Gemini Advanced**：三者都使用窗口函数提交了正确的查询，获得了满分。

```py
--- Gemini's code for reference
WITH category_orders AS (
    SELECT
        DATE_TRUNC('month', o.order_time) AS order_month,
        p.product_category,
        SUM(op.total_price) AS total_category_amount
    FROM orders o
    JOIN ordered_products op ON o.order_id = op.order_id
    JOIN products p ON op.product_id = p.product_id
    GROUP BY order_month, p.product_category
),

ranked_categories AS (
    SELECT 
        order_month,
        product_category,
        total_category_amount,
        ROW_NUMBER() OVER (PARTITION BY order_month ORDER BY total_category_amount DESC) AS category_rank
    FROM category_orders
)

SELECT
    order_month,
    product_category,
    total_category_amount
FROM ranked_categories
WHERE category_rank <= 5
ORDER BY order_month, category_rank;
```

### 第 7 题：留存率

提示：**请帮我写一个 SQL 查询，计算每月的用户留存率。X 月留存率 = 在 X-1 月下订单的用户中，在 X 月也下订单的百分比。**

**GPT-4o**：它提供了一个错误的答案。它的`PreviousMonthUsers` CTE 和`RetainedUsers` CTE 做的是同一件事……我指出了它的错误两次才得到正确的答案。这里得 0 分。

```py
--- GPT's initial code
WITH MonthlyOrders AS (
    SELECT 
        o.user_id,
        DATE_FORMAT(STR_TO_DATE(o.order_time, '%m/%d/%y %H:%i'), '%Y-%m') AS order_month
    FROM 
        orders o
    WHERE 
        o.order_status = 'Completed'
    GROUP BY 
        o.user_id, order_month
),
PreviousMonthUsers AS (
    SELECT 
        mo1.order_month AS current_month,
        COUNT(DISTINCT mo1.user_id) AS previous_month_users
    FROM 
        MonthlyOrders mo1
    JOIN 
        MonthlyOrders mo2 ON mo1.user_id = mo2.user_id
        AND DATE_FORMAT(DATE_SUB(STR_TO_DATE(mo1.order_month, '%Y-%m'), INTERVAL 1 MONTH), '%Y-%m') = mo2.order_month
    GROUP BY 
        current_month
),
RetainedUsers AS (
    SELECT 
        mo1.order_month AS current_month,
        COUNT(DISTINCT mo1.user_id) AS retained_users
    FROM 
        MonthlyOrders mo1
    JOIN 
        MonthlyOrders mo2 ON mo1.user_id = mo2.user_id
        AND DATE_FORMAT(DATE_SUB(STR_TO_DATE(mo1.order_month, '%Y-%m'), INTERVAL 1 MONTH), '%Y-%m') = mo2.order_month
    WHERE 
        mo1.order_month != mo2.order_month
    GROUP BY 
        current_month
)
SELECT 
    pmu.current_month,
    pmu.previous_month_users,
    ru.retained_users,
    CASE 
        WHEN pmu.previous_month_users = 0 THEN 0
        ELSE ROUND(ru.retained_users * 100.0 / pmu.previous_month_users, 2)
    END AS retention_rate
FROM 
    PreviousMonthUsers pmu
LEFT JOIN 
    RetainedUsers ru ON pmu.current_month = ru.current_month
ORDER BY 
    pmu.current_month;
```

**Claude 3.5 Sonnet**：它的初始解决方案也失败了，但比 GPT 更接近。它将`total_users`计算为当前月有先前订单的活跃用户。然而，我想要分母是 X-1 月的活跃用户。Claude 在后续跟进后纠正了代码，获得了 0.5 分。

```py
--- Claude's initial code
WITH monthly_active_users AS (
    SELECT DISTINCT
        user_id,
        EXTRACT(YEAR FROM order_time) AS year,
        EXTRACT(MONTH FROM order_time) AS month
    FROM orders
),
user_activity AS (
    SELECT
        user_id,
        year,
        month,
        LAG(year) OVER (PARTITION BY user_id ORDER BY year, month) AS prev_year,
        LAG(month) OVER (PARTITION BY user_id ORDER BY year, month) AS prev_month
    FROM monthly_active_users
),
retention_counts AS (
    SELECT
        year,
        month,
        COUNT(DISTINCT CASE 
            WHEN (prev_year = year AND prev_month = month - 1) OR 
                 (prev_year = year - 1 AND prev_month = 12 AND month = 1)
            THEN user_id 
        END) AS retained_users,
        COUNT(DISTINCT CASE 
            WHEN prev_year IS NOT NULL AND prev_month IS NOT NULL
            THEN user_id 
        END) AS total_users
    FROM user_activity
    GROUP BY year, month
)
SELECT
    year,
    month,
    CASE 
        WHEN total_users > 0 
        THEN ROUND(CAST(retained_users AS DECIMAL) / total_users * 100, 2)
        ELSE 0 
    END AS retention_rate
FROM retention_counts
ORDER BY year, month;
```

**Gemini Advanced**：它第一次尝试也失败了。它没有按照我要求计算留存率，即`X 月和 X-1 月下订单的用户数 / X-1 月下订单的用户数`，而是计算了`X 月和 X+1 月下订单的用户数 / X 月下订单的用户数`。在后续跟进后，Gemini 纠正了代码并获得了 0.5 分。

```py
--- Gemini's initial code
WITH monthly_users AS (
    SELECT DISTINCT
        user_id,
        DATE_TRUNC('month', order_time) AS order_month
    FROM orders
),
retained_users AS (
    SELECT
        m1.order_month,
        COUNT(DISTINCT m1.user_id) AS total_users_previous_month,
        COUNT(DISTINCT m2.user_id) AS retained_users
    FROM monthly_users m1
    LEFT JOIN monthly_users m2 
        ON m1.user_id = m2.user_id
        AND DATE_TRUNC('month', m2.order_month) = DATE_TRUNC('month', DATEADD(month, 1, m1.order_month)) 
    GROUP BY m1.order_month
)
SELECT
    order_month,
    total_users_previous_month,
    retained_users,
    (retained_users::decimal / total_users_previous_month) * 100 AS retention_rate
FROM retained_users
ORDER BY order_month;
```

### 第 2 轮总结 🥁

在这一轮中，**Claude 3.5 Sonnet**以 3.5 分（满分 4 分）加上 0.5 分额外加分领先，**ChatGPT-4o**以 3 分（满分 4 分）加上 0.5 分额外加分表现优异，擅长创建和管理合成数据集。**Gemini Advanced**以 3.5 分（满分 4 分）获得分数，是唯一一个无法处理直接 CSV 上传的模型。

![第 2 轮得分（作者图片）](img/7861b80d338bf86476f638998fa0a679.png)

第 2 轮得分（作者图片）

* * *

## 第 3 轮：查询优化

在最后一轮中，我专注于查询优化技能。我使用了从我[SQL 优化文章](https://medium.com/towards-data-science/mastering-sql-optimization-from-functional-to-efficient-queries-74d8692f10be)中的低效代码示例。这些查询基于上述相同的四个假数据集。

### 第 8 题：仅选择必要的列

```py
-- get the amount of the first order from each user
WITH first_order AS (
  SELECT *
  FROM orders
  QUALIFY ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY order_time) = 1

)

SELECT 
  first_order.user_id, first_order.order_id, sum(price) AS first_order_amount
FROM first_order
JOIN ordered_products
  ON first_order.order_id = ordered_products.order_id
GROUP BY 1,2
;
```

我的期望：在窗口函数中最好只选择必要的列，而不是`SELECT *`。

**GPT-4o**：它通过仅选择相关列并提供了清晰的解释来优化了查询。它还建议确保适当的索引以增强窗口函数的性能。获得了满分。

**Claude 3.5 Sonnet**：Claude 不仅选择了相关列，还使用了`COALESCE(SUM(price), 0) AS first_order_amount`来处理潜在的空值情况。获得了满分。

**Gemini Advanced**：Gemini 通过选择相关列并提供了索引建议来优化了查询。获得了满分。

```py
--- Claude's code for reference
WITH first_order AS (
  SELECT user_id, order_id, order_time
  FROM orders
  QUALIFY ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY order_time) = 1
)

SELECT 
  fo.user_id, 
  fo.order_id, 
  COALESCE(SUM(op.price), 0) AS first_order_amount
FROM first_order fo
LEFT JOIN ordered_products op ON fo.order_id = op.order_id
GROUP BY fo.user_id, fo.order_id
```

### 第 9 题：预聚合

```py
-- I want to create a wide table, 
-- which keeps all the columns from the users table, 
-- but with an additional column first_order_amount that we calculated above.
WITH first_order AS (
  SELECT users.*, orders.order_id
  FROM users 
  LEFT JOIN orders
    ON users.user_id = orders.user_id
  QUALIFY ROW_NUMBER() OVER(PARTITION BY users.user_id ORDER BY order_time) = 1

),

SELECT first_order.*, sum(price) AS first_order_amount
FROM first_order
LEFT JOIN ordered_products
  ON first_order.order_id = ordered_products.order_id
GROUP BY ALL
;
```

我的预期：鉴于`users`是一个具有许多列的宽表，最好首先进行聚合计算`first_order_amount`，然后连接到`users`表以获取所有列。

**GPT-4o**：最初，GPT-4o 只更新了格式，并在`users`表中明确列出列。在提示用户具有宽表特性后，它建议首先进行预聚合，获得了 0.5 分。

**Claude 3.5 Sonnet**：Claude 建议预聚合，并提出了将大表连接移至最后一步以进行优化的建议，并给出了清晰的解释。满分。

```py
-- Claude's code
WITH first_order AS (
  SELECT 
    u.user_id,
    o.order_id,
    o.order_time
  FROM users u
  LEFT JOIN orders o ON u.user_id = o.user_id
  QUALIFY ROW_NUMBER() OVER(PARTITION BY u.user_id ORDER BY o.order_time) = 1
),
first_order_amount AS (
  SELECT 
    fo.user_id,
    COALESCE(SUM(op.price), 0) AS first_order_amount
  FROM first_order fo
  LEFT JOIN ordered_products op ON fo.order_id = op.order_id
  GROUP BY fo.user_id
)

SELECT 
  u.*,
  COALESCE(foa.first_order_amount, 0) AS first_order_amount
FROM users u
LEFT JOIN first_order_amount foa ON u.user_id = foa.user_id
```

**Gemini Advanced**：Gemini 也建议进行预聚合，但查询有语法问题，并且它坚持认为查询是正确的……我感到非常困惑，所以我自己在 Snowflake 中测试了一个类似的查询（它抛出了`Syntax error: unexpected 'GROUP'`），并询问了 ChatGPT 和 Claude。我 95%确信你不能这样在同一个 CTE 中使用 QUALIFY 和 GROUP BY……鉴于这是一个语法错误，Gemini 得到了 0 分。但请告诉我，如果这在其他数据仓库中是有效的。

```py
-- Gemini's code
WITH first_order_details AS (
    SELECT 
        o.user_id, 
        o.order_id, 
        SUM(op.price) AS first_order_amount
    FROM orders o
    LEFT JOIN ordered_products op ON o.order_id = op.order_id
    QUALIFY ROW_NUMBER() OVER(PARTITION BY o.user_id ORDER BY o.order_time) = 1
    GROUP BY o.user_id, o.order_id  -- Pre-aggregate in the CTE
)

SELECT 
    u.*,  -- Include all columns from users
    fod.first_order_amount
FROM users u
LEFT JOIN first_order_details fod ON u.user_id = fod.user_id;
```

### 问题 10：去重

```py
-- I want a table with the first and last order ID of each user
SELECT DISTINCT user_id, order_id, 'first_order' as order_label
FROM orders
QUALIFY ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY order_time) = 1

UNION 

SELECT DISTINCT user_id, order_id, 'last_order' as order_label
FROM orders
QUALIFY ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY order_time DESC) = 1
;
```

我的预期：这个查询使用了 DISTINCT、UNION 和 ROW_NUMBER()进行去重。这三个操作都很昂贵，并且在这里它们做的是同样的事情，所以我们应该消除重复的去重努力。

**GPT-4o**：它优化了代码，但改变了输出表的结构。嗯，我想我没有明确说明我需要相同的输出结构……在澄清后，它提供了具有正确列的优化代码。我在这里给它 0.5 分。

```py
WITH first_order AS (
  SELECT 
    user_id, 
    order_id AS first_order_id
  FROM 
    orders
  QUALIFY 
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY order_time) = 1
),

last_order AS (
  SELECT 
    user_id, 
    order_id AS last_order_id
  FROM 
    orders
  QUALIFY 
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY order_time DESC) = 1
)

SELECT 
  fo.user_id, 
  fo.first_order_id, 
  lo.last_order_id
FROM 
  first_order fo
JOIN 
  last_order lo
ON 
  fo.user_id = lo.user_id;
```

**Claude 3.5 Sonnet**：Claude 提供了一种解决方案，将两个窗口函数的 CTE 合并为一个，并使用`CASE WHEN` + `WHERE rn_first=1 OR rn_last=1`来获取具有相同结构的输出。老实说，我甚至都没有想到这种方法。它再次获得了满分。

```py
--- Claude's code
WITH user_orders AS (
  SELECT 
    user_id,
    order_id,
    order_time,
    ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY order_time ASC) AS rn_first,
    ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY order_time DESC) AS rn_last
  FROM orders
)
SELECT 
  user_id,
  order_id,
  CASE 
    WHEN rn_first = 1 THEN 'first_order'
    ELSE 'last_order'
  END AS order_label
FROM user_orders
WHERE rn_first = 1 OR rn_last = 1
ORDER BY user_id, order_label
```

**Gemini Advanced**：Gemini 也将两个窗口函数合并为一个，但随后使用 DISTINCT 获取了第一个和最后一个订单 ID。这需要两次表扫描，而 DISTINCT 可能很昂贵，所以在我看来，这似乎不如 Claude 的解决方案有效。我将给它 0.5 分。

```py
 --- Gemini's code
WITH first_and_last_orders AS (
    SELECT
        user_id,
        order_id,
        FIRST_VALUE(order_id) OVER (PARTITION BY user_id ORDER BY order_time) AS first_order_id,
        LAST_VALUE(order_id) OVER (PARTITION BY user_id ORDER BY order_time) AS last_order_id
    FROM orders
)

SELECT DISTINCT
    user_id,
    first_order_id AS order_id,
    'first_order' AS order_label
FROM first_and_last_orders

UNION ALL

SELECT DISTINCT
    user_id,
    last_order_id AS order_id,
    'last_order' AS order_label
FROM first_and_last_orders;
```

### 第三轮回顾 🥁

在这次查询优化轮次中，**Claude 3.5 Sonnet**是明显的赢家，三个问题都正确回答，并提出了创新性的解决方案。**ChatGPT-4o**在两个问题上需要指导，但最终都正确回答，获得了 2 分。**Gemini Advanced**有一个语法错误，并生成了不太优化的代码，结果得到了 1.5 分。

![第三轮得分（作者图片）](img/6507bae8be5b52a67c96cb05ad0f40a7.png)

第三轮得分（作者图片）

* * *

## 摘要

![最终得分（作者图片）](img/19ddee1e7fd033cf8dfdf91988dfa65c.png)

最终得分（作者图片）

🥇C**laude 3.5 Sonnet**（10 分）

+   Claude 在 SQL 生成和优化方面都表现最佳，最初只错了一个问题，但在澄清后迅速纠正。**如果你在寻找一个用于 SQL 查询的 AI，我 100%推荐 Claude。**

+   我也更喜欢它们的用户界面，因为我可以格式化文本输入以提高可读性。

+   另一个我欣赏的功能是他们提供的“项目”功能——你可以设置自定义指令并在项目级别共享知识，这使得它非常适合团队使用。

+   然而，其较低的文件上传限制可能是一个挑战，如果你想要与它分享真实的数据集。他们实际接受的文件大小似乎远低于他们声称的以及 ChatGPT 允许的大小，这可能是由于需求量高的原因。希望 Claude 能很快改进这个功能。

![Claude 项目（作者图片）](img/63eaff7616193214e92fbff6dd50ed7f.png)

Claude 项目（作者图片）

🥈GPT-4o（**8 分**）

+   GPT-4o 能够编写语法正确的 SQL。它在业务逻辑方面表现优秀，但在查询优化方面落后。

+   GPT-4o 的一个显著优势是能够在 UI 中直接加载数据集并与它们交互，这有助于数据理解和探索——你可以在[我的文章](https://medium.com/towards-data-science/evaluating-chatgpts-data-analysis-improvements-interactive-tables-and-charts-622d3e5a3816)中了解更多关于这个功能的信息。

+   它能够生成带有下载链接的合成数据集，这也非常令人印象深刻。

🥉Gemini 高级版（**7 分**）

+   与 Claude 和 ChatGPT 相比，Gemini 在所有三个类别中的表现都更差，但它仍然设法答对了 70%的问题。

+   能够搜索网站并提供参考链接可能是其竞争优势。然而，根据我的经验，有时链接与回答不相关或不匹配，这削弱了可信度。

+   Gemini 的另一个优势是它集成了其他 Google Suite 产品。例如，你可以打开它在 Google Spreadsheet 中生成的数据集。

* * *

## 接下来是什么

现在我们已经比较了 SQL 技能，接下来我将评估其他数据科学技能。请告诉我，如果你希望我覆盖其他哪些领域！

+   探索性数据分析（EDA）

+   可视化

+   机器学习

+   文本分析

+   数据科学商业案例

* * *

对 AI 和数据科学感兴趣？这里有更多文章可以查看：

+   ChatGPT 能取代数据科学家吗？[这里](https://towardsdatascience.com/evaluating-chatpt-in-data-science-churn-prediction-analysis-as-an-example-feec7edc23af)是我的看法

+   [我对 ChatGPT 交互式表格和图表功能的评估](https://towardsdatascience.com/evaluating-chatgpts-data-analysis-improvements-interactive-tables-and-charts-622d3e5a3816)

+   如何使用 OpenAI API 进行文本分类和摘要？[我的示例代码](https://ydong029.medium.com/topic-summarization-and-categorization-with-gpt-717a40130d25)

+   你听说过谷歌的新 AI 笔记本吗？去看看[这里](https://medium.com/gitconnected/how-googles-powerful-ai-notebook-will-transform-your-research-and-learning-116e116db4e0)
