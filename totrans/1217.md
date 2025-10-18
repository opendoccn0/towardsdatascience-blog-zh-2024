# 理解何时以及如何实现 FastAPI 中间件（示例和用例）

> 原文：[`towardsdatascience.com/understanding-when-and-how-to-implement-fastapi-middleware-examples-and-use-cases-c2bd37cb4ffe`](https://towardsdatascience.com/understanding-when-and-how-to-implement-fastapi-middleware-examples-and-use-cases-c2bd37cb4ffe)

中间件位于 API 路由及其路由之间，充当一个可以在请求处理前后运行代码的层。在这篇文章中，我们将探讨 FastAPI 中中间件的两个关键用例，演示它是如何工作的以及为什么它是有用的。让我们开始编码！

* * *

## A. 设置

首先，让我们创建一个简单的 API，它作为我们中间件示例的基础。下面的应用程序只有一个路由：`test`，它通过在返回 "OK" 之前暂停几毫秒来模拟实际工作。

```py
import random
import time

from fastapi import FastAPI
app = FastAPI(title="My API")

@app.get('/test')
def test_route() -> str:
    sleep_seconds:float = random.randrange(10, 100) / 100
    time.sleep(sleep_seconds)
    return "OK"
```

* * *

### 什么是中间件？

中间件充当传入 HTTP 请求和应用程序处理之间的过滤器。想象一下机场安检：每位乘客在登机前后都必须通过安检。同样，每个 API 请求在处理前后都会通过中间件。

为了说明，我们将创建一个中间件，它：

1.  测量请求处理所需的时间

1.  为请求的状态添加一个唯一 ID

### 最小化中间件

在 FastAPI 中，我们使用 `@app.middleware` 装饰器将中间件添加到我们的应用程序中。以下是最简单的实现：

```py
@app.middleware("http")
async def add_middleware(request: Request, call_next:Callable):
    return await call_next(request)
```

发生的事情如下：

+   FastAPI 监听 [ASGI ‘http’ 事件](https://asgi.readthedocs.io/en/latest/specs/www.html#request-receive-event)

+   `request` 对象和 `call_next` 可调用对象被注入到中间件函数中

+   `call_next` 函数代表请求处理管道中的下一步，这可能是另一个中间件或实际的路由处理程序

目前，中间件只是将请求传递到下一步。然而，在下一部分中，我们将看到我们可以在调用 `call_next` 之前和之后执行代码来添加功能。

> [**Python 中的动态、懒加载依赖注入**](https://towardsdatascience.com/dynamic-lazy-dependency-injection-in-python-a96e6980becd)

* * *

## B. 计时器（请求前后）

我们可以使用中间件来测量请求处理所需的时间。以下是方法：

```py
@app.middleware("http")
async def time_request(request: Request, call_next:Callable):
    # Start timing
    strt = time.perf_counter()

    # Handle request
    response:StreamingResponse = await call_next(request)

    # Finish timing request
    duration_ms = (time.perf_counter() - strt) * 1000
    print(f"RESP {response.status_code} ({duration_ms:.0f}ms) @{request.url.path} {request.url.query}")

    # Parse headers and return response
    response.headers["X-Process-Time"] = str(duration_ms * 1000)
    return response
```

它是如何工作的：

1.  **开始计时** 使用 `time.perf_counter` 在调用 `call_next` 之前

1.  **处理请求**：中间件调用 `call_next`，允许请求继续到管道中的下一步

1.  **完成计时**：在 `call_next` 之后，我们测量并记录经过的时间

1.  **修改响应**：将计时信息添加到响应头中，以便客户端可以访问持续时间。

### 用例

+   安全性：断言请求包含正确的头信息以允许访问路由，阻止来自可疑 IP 的请求

+   速率限制：通过控制每个 IP 地址的请求数量来防止滥用 API

+   内容压缩：例如，gzip API 响应

+   日志记录：捕获所有请求和响应以进行调试、记录用户活动或可疑模式

+   指标：收集有关请求数量、错误率、有效负载大小等的数据。

> [**用一行代码将您的 Python 函数转换为装饰器**](https://towardsdatascience.com/turn-your-python-function-into-a-decorator-with-one-line-of-code-1ebd738f31c0)

* * *

## C. 请求 ID（向请求状态添加数据）

在前一部分中，我们看到了我们可以在请求被处理之前执行代码。接下来，我们将使用相同的技巧通过添加自定义数据来丰富请求的状态。一个例子是添加一个唯一的请求 ID，这允许你在请求的生命周期中跟踪和关联函数调用。

### 向请求状态添加数据

向请求状态添加数据非常简单，我们只需将数据存储在我们的请求状态中：

```py
@app.middleware("http")
async def add_correlation_id(request: Request, call_next:Callable) -> StreamingResponse:
    request.state.correlation_id = uuid.uuid4().hex
    return await call_next(request)
```

### 使用我们路由中的请求状态数据

一旦请求包含一个`correlation_id`，你就可以在路由处理程序中访问它。让我们更新我们的路由以提取请求：

```py
@app.get('/test')
def test_route(request: Request) -> str:
    print(request.state.correlation_id)

    ===rest of the function===
```

这之所以有效，是因为中间件生成一个唯一的关联 ID 并将其存储在请求状态中。然后，在路由中，注入`request`对象，允许你访问存储的`correlation_id`。

### 用例：

+   **身份验证和授权**：将用户信息（用户 ID 或角色）附加到请求中。

+   **本地化**：向请求添加语言或区域首选项，以便以适当的语言呈现响应，例如。

+   **缓存**：附加频繁访问的数据，例如配置设置。

+   **依赖注入**：提供日志记录器或 API 客户端等实用工具。

+   A/B 测试：添加功能标志以启用或禁用特定功能。

> [**如何仅使用 77MB 的 Python Bloom 过滤器存储和查询 1 亿条项目**](https://towardsdatascience.com/how-to-store-and-query-100-million-items-using-just-77mb-with-python-bloom-filters-6b3e8549f032)

* * *

## 结论

中间件是增强你的 FastAPI 应用的一个强大工具。它提供了一种方便的方式来处理诸如计时、日志记录和数据丰富等横切关注点。通过使用这个应用中的示例和用例，我希望你能够更好地构建更健壮和功能丰富的 API。

我希望这篇文章像我预期的那样清晰，但如果不是这样，请告诉我我可以做什么来进一步澄清。同时，查看我关于各种编程相关主题的其他文章**[其他文章](https://mikehuls.com)**。

开心编码！

— Mike

P.s：喜欢我在做的事情吗？[关注我](http://mikehuls.com)！
