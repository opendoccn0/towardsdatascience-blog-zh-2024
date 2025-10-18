# Python 并发 – 数据专业人士的脑友好指南

> 原文：[`towardsdatascience.com/python-concurrency-a-brain-friendly-guide-for-data-professionals-a6215a3e9e26`](https://towardsdatascience.com/python-concurrency-a-brain-friendly-guide-for-data-professionals-a6215a3e9e26)

Python 常常被批评为最慢的编程语言之一。虽然这个说法有一定道理，但重要的是要指出，Python 往往是初学者学习的第一种编程语言。因此，大部分代码都高度未优化。

但 Python 确实有一些小技巧。利用并发函数执行非常简单，但可以减少你的数据管道的运行时间十倍。**不再是数小时，而是数分钟**。这一切都是免费的。

今天，你将了解 Python 中的并发是如何工作的，你还将学习如何处理异常处理、自定义回调和速率限制。让我们深入探讨！

* * *

## JSON Placeholder – 你一天的数据源

第一要务是配置数据源。我想避免使用专有技术，以及那些需要花费很长时间才能设置的技术。[JSON Placeholder](http://jsonplaceholder.typicode.com) – 一个免费的 REST API 服务 – 是完美的候选人。

![图像 1 - 可用端点（作者图片）](img/dd8fec8391c92b121f3253d75f1bb79e.png)

图像 1 – 可用端点（作者图片）

更准确地说，你将使用 `/posts/<post-id>` 端点，它返回一个简单的 JSON 对象：

![图像 2 - 样本 API 响应（作者图片）](img/60868beb32232900188cdf4bda600b28.png)

图像 2 – 样本 API 响应（作者图片）

我听到你在说 – *但是发起 API 请求只需一秒钟就能完成!* 这是真的，但总有办法让它慢下来。

## 默认方法 – 跑路并永不回头

由于简单的 API 调用只需一秒钟就能运行，让我们让它变慢以模拟数据管道中的典型任务。`get_post(id: int)` 函数将：

+   检查有效的 `post_id` — 100 以内被认为是有效的

+   睡眠时间为 1 到 10 秒之间的随机秒数

+   发起 API 请求以获取帖子，如果发生错误则引发错误，否则返回响应

睡眠部分确保函数需要一段时间才能完成：

```py
import time
import random
import requests

def get_post(post_id: int) -> dict:
    # Value check - Posts on the API only go up to ID of 100
    if post_id > 100:
        raise ValueError("Parameter `post_id` must be less than or equal to 100")

    # API URL
    url = f"https://jsonplaceholder.typicode.com/posts/{post_id}"

    # Sleep to imitate a long-running process
    time_to_sleep = random.randint(1, 10)
    time.sleep(time_to_sleep)

    # Fetch the data and return it
    r = requests.get(url)
    r.raise_for_status()
    result = r.json()
    # To indicate how much time fetching took
    result["fetch_time"] = time_to_sleep
    # Remove the longest key-value pair for formatting reasons
    del result["body"]
    return result

if __name__ == "__main__":
    print(get_post(1))
```

![图像 3 - 默认方法获取结果（作者图片）](img/3593f3e556f86e4260111894971af96d.png)

图像 3 – 默认方法获取结果（作者图片）

睡眠时间是完全随机的，所以你很可能会得到不同的结果。

**当你不得不多次运行此函数时，事情会变得痛苦地缓慢**。 Python 新手通常会选择一个循环，类似于下面的例子：

```py
import time
import random
import requests
from datetime import datetime

def get_post(post_id: int) -> dict:
    if post_id > 100:
        raise ValueError("Parameter `post_id` must be less than or equal to 100")

    url = f"https://jsonplaceholder.typicode.com/posts/{post_id}"

    time_to_sleep = random.randint(1, 10)
    time.sleep(time_to_sleep)

    r = requests.get(url)
    r.raise_for_status()
    result = r.json()
    result["fetch_time"] = time_to_sleep
    del result["body"]
    return result

if __name__ == "__main__":
    # Measure the time
    time_start = datetime.now()
    print("Starting to fetch posts...n")

    # Simple iteration
    for post_id in range(1, 11):
        post = get_post(post_id)
        print(post)

    # Print total duration
    time_end = datetime.now()
    print(f"nAll posts fetched! Took: {(time_end - time_start).seconds} seconds.")
```

![图像 4 - 默认方法获取结果（2）（作者图片）](img/82a9aa5b245ead7c777b11b385238e98.png)

图像 4 – 默认方法获取结果（2）（作者图片）

53 秒！这就是顺序执行的问题。幸运的是，并发可以帮助你。

## 向你的新最佳朋友——ThreadPoolExecutor 问好

与传统的循环不同，你可以使用`ThreadPoolExecutor`类，这是一个用于使用线程异步运行函数的高级接口。如果你的机器有 8 个核心，这个类默认会在 12 个线程上运行函数（核心数+4）。

`ThreadPoolExecutor`类易于使用，并且为你管理了一组工作线程。不需要手动干预。

让我们看看它在实际中是如何工作的。

### 在 Python 中并发运行任务的简单方法

你需要导入`ThreadPoolExecutor`和`as_completed()`函数。自定义的`get_post()`函数保持不变。

真正的魔法发生在下面。

实质上，你通过上下文管理器语法（最常见的方法）创建了一个新的`ThreadPoolExecutor`。在里面，你使用`submit()`方法将任务添加到执行器。此方法的第一参数是你的函数名，后面跟着其参数值。你可以使用 Python 的列表推导动态迭代`post_id`的值范围。

`submit()`函数返回一个`Future`对象。

`as_completed()`函数会在各个线程完成执行时提取并打印结果：

```py
import time
import random
import requests
from datetime import datetime
# New imports
from concurrent.futures import ThreadPoolExecutor, as_completed

def get_post(post_id: int) -> dict:
    if post_id > 100:
        raise ValueError("Parameter `post_id` must be less than or equal to 100")

    url = f"https://jsonplaceholder.typicode.com/posts/{post_id}"

    time_to_sleep = random.randint(1, 10)
    time.sleep(time_to_sleep)

    r = requests.get(url)
    r.raise_for_status()
    result = r.json()
    result["fetch_time"] = time_to_sleep
    del result["body"]
    return result

if __name__ == "__main__":
    time_start = datetime.now()
    print("Starting to fetch posts...n")

    # Run post fetching concurrently
    with ThreadPoolExecutor() as tpe:
        # Submit tasks and get future objects
        futures = [tpe.submit(get_post, post_id) for post_id in range(1, 11)]
        # Process task results
        for future in as_completed(futures):
            # Get and display the result
            result = future.result()
            print(result)

    time_end = datetime.now()
    print(f"nAll posts fetched! Took: {(time_end - time_start).seconds} seconds.")
```

![Image 5 - Python 并发执行（作者图片）](img/ac16859e048d6dbd36cb0b043c8e5474.png)

Image 5 – Python 并发执行（作者图片）

我们从 53 秒减少到了 10 秒。

*为什么是 10？* 因为运行时间最长的`get_post()`调用决定休眠 10 秒。我的机器有 12 个 CPU 核心（16 个`ThreadPoolExecutor`工人），这意味着所有任务都同时提交给了执行器。

### 扩展规模

现在让我们看看如果你决定**同时运行比你可用的工人更多的任务**会发生什么。正如上面的注释所示，只更改了一行代码：

```py
import time
import random
import requests
from datetime import datetime
from concurrent.futures import ThreadPoolExecutor, as_completed

def get_post(post_id: int) -> dict:
    if post_id > 100:
        raise ValueError("Parameter `post_id` must be less than or equal to 100")

    url = f"https://jsonplaceholder.typicode.com/posts/{post_id}"

    time_to_sleep = random.randint(1, 10)
    time.sleep(time_to_sleep)

    r = requests.get(url)
    r.raise_for_status()
    result = r.json()
    result["fetch_time"] = time_to_sleep
    del result["body"]
    return result

if __name__ == "__main__":
    time_start = datetime.now()
    print("Starting to fetch posts...n")

    with ThreadPoolExecutor() as tpe:
        # Submit tasks and get future objects - NOW 100 POSTS IN TOTAL
        futures = [tpe.submit(get_post, post_id) for post_id in range(1, 101)]
        for future in as_completed(futures):
            result = future.result()
            print(result)

    time_end = datetime.now()
    print(f"nAll posts fetched! Took: {(time_end - time_start).seconds} seconds.")
```

![Image 6 - Python 并发执行（2）（作者图片）](img/11e4caedc4f81d3b773e564a18015001.png)

Image 6 – Python 并发执行（2）（作者图片）

简而言之，`ThreadPoolExecutor`将首先运行（核心数+4）个任务，然后随着工人的可用性继续进行其他任务。

### 如何处理失败

有时候，你想并发运行的功能可能会失败。在`for future in as_completed(futures):`块内部，你可以添加一个`try/except`块来实现异常处理。

为了演示，尝试提交`post_id`高达 150 的期货——因为`get_post()`函数会对任何大于 100 的`post_id`引发错误：

```py
import time
import random
import requests
from datetime import datetime
from concurrent.futures import ThreadPoolExecutor, as_completed

def get_post(post_id: int) -> dict:
    if post_id > 100:
        raise ValueError("Parameter `post_id` must be less than or equal to 100")

    url = f"https://jsonplaceholder.typicode.com/posts/{post_id}"

    time_to_sleep = random.randint(1, 10)
    time.sleep(time_to_sleep)

    r = requests.get(url)
    r.raise_for_status()
    result = r.json()
    result["fetch_time"] = time_to_sleep
    del result["body"]
    return result

if __name__ == "__main__":
    time_start = datetime.now()
    print("Starting to fetch posts...n")

    with ThreadPoolExecutor() as tpe:
        # Submit tasks and get future objects - NOW 150 POSTS IN TOTAL - 50 WILL FAIL
        futures = [tpe.submit(get_post, post_id) for post_id in range(1, 151)]
        # Process task results
        for future in as_completed(futures):
            # Your typical try/except block
            try:
                result = future.result()
                print(result)
            except Exception as e:
                print(f"Exception raised: {str(e)}")

    time_end = datetime.now()
    print(f"nAll posts fetched! Took: {(time_end - time_start).seconds} seconds.")
```

![Image 7— Python 并发执行（3）（作者图片）](img/0ccfbe5554136917da0d120647bef8b4.png)

Image 7— Python 并发执行（3）（作者图片）

你可以看到异常处理工作得很好。**执行顺序是随机的**，但这并不重要。

### 想要做自定义的事情？添加回调

如果你不想在`for future in as_completed(futures):`块中塞满大量代码，你可以调用`add_done_callback()`来调用你的自定义 Python 函数。这个函数将能够访问`Future`对象。

以下代码片段在单个线程执行完成后调用`future_callback_fn()`：

```py
import time
import random
import requests
from datetime import datetime
from concurrent.futures import ThreadPoolExecutor, as_completed

def get_post(post_id: int) -> dict:
    if post_id > 100:
        raise ValueError("Parameter `post_id` must be less than or equal to 100")

    url = f"https://jsonplaceholder.typicode.com/posts/{post_id}"

    time_to_sleep = random.randint(1, 10)
    time.sleep(time_to_sleep)

    r = requests.get(url)
    r.raise_for_status()
    result = r.json()
    result["fetch_time"] = time_to_sleep
    del result["body"]
    return result

def future_callback_fn(future):
    print(f"[{datetime.now()}] Custom future callback function!")
    # You have access to the future object
    print(future.result())

if __name__ == "__main__":
    time_start = datetime.now()
    print("Starting to fetch posts...n")

    with ThreadPoolExecutor() as tpe:
        futures = [tpe.submit(get_post, post_id) for post_id in range(1, 11)]
        for future in as_completed(futures):
            # Custom callback
            future.add_done_callback(future_callback_fn)

    # Print total duration
    time_end = datetime.now()
    print(f"nAll posts fetched! Took: {(time_end - time_start).seconds} seconds.")
```

![图 8 - Python 并发执行（4）（图片由作者提供）](img/36c86e6acb5afa262254898b0b91b74b.png)

图 8 – Python 并发执行（4）（图片由作者提供）

这是一种让`__main__`中的代码既短又简洁的绝佳方法。

### 速率限制 – 如何绕过讨厌的 HTTP 429 错误

每个数据专业人士都会使用 REST API。虽然并发调用它们的端点是减少整体运行时间的好方法，但它可能导致`HTTP 429 Too Many Request`状态。

**原因很简单** – API 所有者不希望你在追求性能的情况下每秒发送数千个请求。或者，他们可能根据你的订阅条款限制流量。

无论情况如何，一个简单的解决方案是安装`requests-ratelimiter`库，并限制每天、每小时、每分钟或每秒可以发出的请求数量。

下面的示例演示了如何将限制设置为每秒 2 个请求：

```py
import time
import random
from datetime import datetime
from concurrent.futures import ThreadPoolExecutor, as_completed
# New import
from requests_ratelimiter import LimiterSession

# Limit to max 2 calls per second
request_session = LimiterSession(per_second=2)

def get_post(post_id: int) -> dict:
    if post_id > 100:
        raise ValueError("Parameter `post_id` must be less than or equal to 100")

    url = f"https://jsonplaceholder.typicode.com/posts/{post_id}"

    time_to_sleep = random.randint(1, 10)
    time.sleep(time_to_sleep)

    # Use the request_session now
    r = request_session.get(url)
    r.raise_for_status()
    result = r.json()
    result["fetch_time"] = time_to_sleep
    del result["body"]
    return result

if __name__ == "__main__":
    time_start = datetime.now()
    print("Starting to fetch posts...n")

    # Everything here stays the same
    with ThreadPoolExecutor() as tpe:
        futures = [tpe.submit(get_post, post_id) for post_id in range(1, 16)]
        for future in as_completed(futures):
            result = future.result()
            print(result)

    time_end = datetime.now()
    print(f"nAll posts fetched! Took: {(time_end - time_start).seconds} seconds.")
```

![图 9— Python 并发执行（5）（图片由作者提供）](img/a17c624da4f8871696c1a79134853e64.png)

图 9— Python 并发执行（5）（图片由作者提供）

代码仍然完美无缺，但可能需要更多时间来完成。尽管如此，它将远远领先于任何顺序实现。

* * *

## 总结 Python 并发

Python 中的并发需要额外的几行代码，但 90%的情况下都是值得的。如果你的数据处理管道从多个来源获取数据，并且一次获取的结果不作为其他获取的输入，那么并发是一个确保加快速度的可靠方法。

想象一下，如果你正在构建一个解析多个具有相同结构的网页的爬虫。这样做并发将极大地提高整体运行时间。

或者如果你正在从云对象存储下载数据。只需编写一个函数来下载文件夹中的所有文件，然后并发地在根文件夹内容上运行它。

应用范围广泛，但这确实需要一些前瞻性的思考。

**继续阅读：**

> [**Python 十亿行挑战 – 从 10 分钟到 4 秒**](https://towardsdatascience.com/python-one-billion-row-challenge-from-10-minutes-to-4-seconds-0718662b303e)
