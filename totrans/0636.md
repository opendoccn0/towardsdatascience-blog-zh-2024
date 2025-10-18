# 如何在 SQL 中使用 OpenAI ChatGPT API…

> 原文：[`towardsdatascience.com/how-to-use-openai-chatgpt-api-in-sql-9b60d2526a9e`](https://towardsdatascience.com/how-to-use-openai-chatgpt-api-in-sql-9b60d2526a9e)

![由 Resource Database 在 Unsplash 上的照片](img/844a2b3f37b301842741ad987e304e81.png)

由[Resource Database](https://unsplash.com/@resourcedatabase?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

当谈到 ChatGPT 和使用 OpenAI API 时，SQL 并不是第一个想到的语言。但它应该是 – 它是**数据语言**，而且你可以在 SQL 中发送 HTTP 请求的事实开辟了一个全新的世界。

今天的文章将展示如何使用 PL/SQL 编写一个定制的 Oracle SQL 函数。它将接受一个问题字符串并返回格式化的 JSON。Oracle 的`dbms_cloud`包将承担大部分繁重的工作，因为它负责执行 API 调用。如果你使用的是不同的数据库供应商，我相信你可以找到一个替代包和函数集来完成这项工作。

让我们先从你需要遵循的先决条件开始。

* * *

## ChatGPT 在 SQL – 先决条件

如介绍中所述，我正在使用运行在 Oracle Cloud 上始终免费的**Autonomous Database 21c**实例上的 Oracle SQL。如果你想跟上来，请注册一个免费账户，配置一个数据库实例，并下载一个连接钱包。

你还需要的是[OpenAI API 密钥](https://www.maisieai.com/help/how-to-get-an-openai-api-key-for-chatgpt)。相关文章会告诉你如何在几分钟内获取一个。

大概就是这样！让我们开始工作。

## OpenAI API – 测试聊天完成端点

我们将在 SQL 中实现的聊天完成示例相当简单。OpenAI 的[官方文档](https://platform.openai.com/docs/api-reference/making-requests)展示了如何向他们的 API 发送请求：

![图像 1 - OpenAI 请求文档（作者图片）](img/ff7aae2a8410e3a9a1a6806ee5ed8c32.png)

图像 1 – OpenAI 请求文档（作者图片）

由于 SQL 中没有 OpenAI 的第三方库（就像 Python 中那样），你将不得不选择更手动的方法。**理论上是** – 如果你可以运行上面的 curl 命令并得到响应，你就可以在 SQL 中做同样的事情。

最简单的方法是通过[Postman](https://www.postman.com/)来展示这一点。填充一个新的 POST 请求到`https://api.openai.com/v1/chat/completions`的头部和 JSON 正文，你应该会得到一个类似于我的响应：

![图像 2 - 通过 Postman 向 OpenAI API 发送请求（作者图片）](img/9133f5a65af260614726496a661fc101.png)

图像 2 – 通过 Postman 向 OpenAI API 发送请求（作者图片）

这不是最令人印象深刻的 GPT 响应，但它正在工作。让我们将其带到 SQL 中。

## SQL 中的 ChatGPT – 如何在自定义 PL/SQL 函数中使用 OpenAI API

PL/SQL 允许你定义自定义函数，以及其他功能。`get_gpt_response()` 函数接受一个字符串问题，并返回 CLOB，这是一种用于存储可能太大而无法使用默认 VARCHAR2 类型的字符串的特殊数据类型。

在函数内部，`v_api_key` 常量包含你的 OpenAI API 密钥，所以别忘了更改它。

该函数使用 Oracle 的 `dbms_cloud` 包向 OpenAI 的聊天完成端点发送 HTTP 请求。`send_request()` 程序需要以下参数：

+   `uri` – 端点的 URL。

+   `method` – 用于请求的 HTTP 方法。你需要将其设置为 POST。

+   `headers` – 指定请求头部的 JSON 对象。如你之前在文章中看到的，你需要指定 `Content-Type` 和 `Authorization`。

+   `body` – 将 JSON 对象转换为 BLOB。它包含你随请求发送的数据，例如你想要使用的模型、其温度参数（随机性）以及你想要 GPT 回答的问题。

`send_request()` 的结果存储在 `v_response` 变量中，然后作为文本返回给用户：

```py
create or replace function get_gpt_response(
    p_question varchar2
) return clob
is
    v_api_key constant varchar2(100) := '<your-api-key>';
    v_response dbms_cloud_types.resp;
begin
    v_response := dbms_cloud.send_request(
        uri     => 'https://api.openai.com/v1/chat/completions',
        method  => dbms_cloud.method_post,
        -- Headers must be of type JSON_OBJECT
        headers => json_object(
            'Content-Type'  value 'application/json',
            'Authorization' value 'Bearer ' || v_api_key
        ),
        -- Request body must be a JSON structure converted to BLOB
        body    => utl_raw.cast_to_raw(
            json_object(
                'model'    value 'gpt-3.5-turbo',
                'messages' value json_array(
                    json_object(
                        'role'    value 'user',
                        'content' value p_question
                    )
                ),
                'temperature' value 0.5
            )
        )
    );
    return dbms_cloud.get_response_text(v_response);
end get_gpt_response;
/
```

一旦运行上述代码片段，该函数就可以使用了。

让我们看看它是否按预期工作：

```py
select 
    json_query(get_gpt_response('What is the capital of United States?'), '$' returning clob pretty) as response 
from dual;
```

这是我的响应：

![图像 3 - 通过 SQL 向 OpenAI API 发送请求（作者图片）](img/e2e3ba530e65abac501270d46f7fcb45.png)

图像 3 – 通过 SQL 向 OpenAI API 发送请求（作者图片）

**效果如魔法般神奇**！唯一的问题是 – 响应以 JSON 格式显示，这不是你在处理关系型数据库时通常想要的。

幸运的是，Oracle 具有出色的 JSON 支持，这意味着你可以提取相关字段并将响应格式化为普通数据库表：

```py
with response as (
    select get_gpt_response('What is the capital of United States?') as data
    from dual
)
select
    jt.*
from response r,
    json_table(
        r.data,
        '$'
        columns(
            id                varchar2(50)   path '$.id',
            answer            varchar2(1000) path '$.choices[0].message.content',
            prompt_tokens     number         path '$.usage.prompt_tokens',
            completion_tokens number         path '$.usage.completion_tokens',
            total_tokens      number         path '$.usage.total_tokens'
        )
    ) jt;
```

这是输出结果：

![图像 4 - 将 OpenAI 响应格式化为表格（作者图片）](img/c77a3b03b3d4dcfe138c98658831c833.png)

图像 4 – 将 OpenAI 响应格式化为表格（作者图片）

从这里开始，**世界就在你的手中**。你可以直接使用这些结果，或者将它们保存到表中。令牌使用信息应该是资源消耗的良好指标，如果你计划经常运行此函数，这将是一个很大的优点。

## 你可以（和应该）改进的内容

你今天实施的解决方案是可行的，但相当基础，可以从几个调整中受益：

+   **异常处理** – 目前完全没有实现。确保你捕获潜在的 `dbms_cloud` 错误，以及其他更通用的错误。

+   **硬编码端点** – 当前状态下，该函数只向聊天完成端点发送请求。使端点动态化会更受欢迎。

+   **响应不会被持久化** – 在将响应返回给用户之前将其保存到数据库表中是个好主意。

如果你有基本的 SQL 技能，所有这些领域都很容易解决，所以我会把它留给你。

* * *

## 总结 SQL 中的 OpenAI API

很少有人会预期 SQL 可以作为一个可行的选项来调用 OpenAI API 的 HTTP 请求。实际上，许多新手甚至不知道 SQL 可以完成比基本数据操作更多的功能。它是数据处理的语言，因此几乎可以做 Python 能做的任何事情，但**无需数据移动**。

今天的例子仅限于 Oracle SQL 和 PL/SQL，但我相信你可以在 SQL Server、MySQL 和 Postgres 中找到实现我的解决方案的方法。

请继续关注更多有趣的 SQL 应用案例，例如机器学习和空间数据分析。

感谢阅读。
