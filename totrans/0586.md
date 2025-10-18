# 如何使用 Python 同步和异步实现 OpenAI API 的 ChatGPT

> 原文：[`towardsdatascience.com/how-to-implement-chatgpt-with-openai-api-in-python-synchronously-and-asynchronously-725c0bd432ad`](https://towardsdatascience.com/how-to-implement-chatgpt-with-openai-api-in-python-synchronously-and-asynchronously-725c0bd432ad)

![图片由 Pixabay 上的 geralt 提供](img/03e01a0b28c63143c26638667afbe439.png)

图片由 Pixabay 上的 geralt 提供

自从 ChatGPT 问世以来，它给人类社会带来了巨大的冲击。特别是对于我们开发者来说，我们的生活因为它的出现而发生了巨大的变化。ChatGPT 可以正确、准确、高效地回答各种技术和非技术问题。

然而，ChatGPT 可以做的不仅仅是回答我们的问题。我们还可以通过在我们的应用程序中实现它来编程地制作聊天，并使用它来回答客户问题或提高我们业务的效率。

一个典型的用例是在在线商店的产品搜索服务中进行类别预测。我们过去通常基于我们能获取到的产品类别数据构建机器学习或深度学习模型。然而，这些模型受限于我们能够拥有的训练数据，无论模型训练得多复杂。相比之下，使用 ChatGPT，背后的模型建立在比我们能获取到的更多数据之上，并且也使用了更先进的算法进行训练。因此，ChatGPT 的预测通常更准确，即使是对于我们之前从未索引过的产品。

在这篇文章中，我们将介绍如何使用 Python 中的 OpenAI API 编程实现聊天。我们将用简单的语言介绍基本概念，以便您可以快速开始。

* * *

## 准备

让我们创建一个 [虚拟环境](https://medium.com/@lynn-kwong/how-to-create-virtual-environments-with-venv-and-conda-in-python-31814c0a8ec2)，这样我们就可以尝试最新的 Python 版本和库：

```py
conda create -n openai python=3.12
conda activate openai

pip install openai httpx
```

+   *openai* – OpenAI 提供的一个库，它使得在 Python 中使用 OpenAI API 变得简单高效。

+   *httpx* – 一个现代且功能齐全的 HTTP 客户端库，支持 HTTP/1.1 和 HTTP/2，并提供同步和异步 API。

* * *

### 认证

安装库之后，我们需要获取 API 密钥以调用 OpenAI API。请注意，OpenAI API 和 ChatGPT 是分开管理的。因此，即使你是付费的 ChatGPT 用户，你仍然需要为 API 支付费用。

您可以在 [API 密钥](https://platform.openai.com/api-keys) 页面上创建一个新的 API 密钥。在您创建了一个 API 密钥，或者从您的组织获得了 API 密钥之后，您需要设置一个特殊的环境变量，称为 `OPENAI_API_KEY`，它将自动授权 *openai* 库。

```py
export OPENAI_API_KEY=<YOUR-OPENAI-API-KEY>
```

* * *

### 使用 OpenAI API 开始聊天

要使用*openai*库开始聊天，我们首先需要创建一个客户端。如果您已经像上面那样设置了`OPENAI_API_KEY`环境变量，那么您不需要为客户端设置 API 密钥。

```py
from openai import OpenAI

client = OpenAI()
```

然而，如果由于某种原因，环境变量没有命名为`OPENAI_API_KEY`，您需要明确指定客户端的 API 密钥：

```py
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["CUSTOM_OPENAI_API_KEY_ENV"])
```

然后，我们需要分别创建系统消息和用户消息。Chat API 的消息有三个角色：

+   *助手* – 它是 API 使用的 AI 模型，如 GTP-3.5 或 GPT-4，用于处理用户输入并生成响应。

+   *系统* – 系统消息用于设置助手的行为了。例如，我们可以提供有关助手在整个对话中应如何行为的特定说明。

+   *用户* – 它是提出问题的最终用户。

在我们的简单示例中，我们将编写一个系统消息，指示助手简要回答关于美国历史的问题，然后使用用户消息提出问题：

```py
system_message = (
    "You are a helpful assistant that is good at American history "
    "and give only concise answers to questions."
)
user_message = "Who is the first president of USA?"
```

我们不需要提供助手消息，因为它是 AI 模型的答案。

在我们开始聊天之前，我们需要选择一个模型；常见的选项是`gpt-3.5-turbo`、`gpt-4`和`gpt-4-turbo-preview`，这些都是最新的[模型版本](https://platform.openai.com/docs/models/overview)。这里的“*turbo*”指的是一种经过优化以提供更快响应时间和更低成本的模型版本，同时仍然提供高质量输出，这是将 AI 驱动的文本生成以成本效益的方式集成到我们的应用程序中的推荐选项。

现在一切准备就绪，我们可以使用上面指定的模型、系统消息和用户消息开始聊天：

```py
response = client.chat.completions.create(
    model="gpt-3.5-turbo",
    messages=[
        {"role": "system", "content": system_message},
        {"role": "user", "content": user_message},
    ],
)

answer = response.choices[0].message.content
print(f"Answer = {answer}")
```

如果代码编写正确且 API 密钥工作正常，我们将看到助手提供的答案：

```py
Answer = George Washington.
```

* * *

### 处理错误代码 429

如果您看到错误代码 429，通常意味着您已超出配额，需要为 OpenAI API 付费：

```py
RateLimitError: Error code: 429 - You exceeded your current quota, please check your plan and billing details
```

在这种情况下，如果您想使用它，您必须[付费](https://platform.openai.com/account/billing/overview)。如果您在组织/公司工作，这不应该是一件让您担心的事情 :)。

![](img/24a9125f2a63450728da53d4bc906097.png)![](img/79582f92bac782cc94d313be67450b01.png)

在正确完成支付后，您将能够正常使用 API 密钥。

* * *

### 异步进行聊天

在上面的例子中，我们使用*openai*库以同步方式进行了聊天。不幸的是，*openai*库本身并不直接支持异步请求。

如果您的应用程序支持多个用户同时进行，或者您想将大型聊天分割成更小的部分以进行数据处理或数据分析，那么进行异步聊天至关重要。

要进行异步聊天，我们需要使用异步 HTTP 客户端，如`httpx`或`aiohttp`，以异步方式并发发送请求。

在下面的代码片段中，使用了*asyncio*和*httpx*来异步进行多次聊天。

```py
import asyncio
import httpx
import os

SYSTEM_MESSAGE = (
    "You are a helpful assistant that is good at American history "
    "and give only concise answers to questions."
)
OPENAI_API_KEY = os.environ["OPENAI_API_KEY"]

async def ask_question(client, question):
    payload = {
        "model": "gpt-3.5-turbo",
        "messages": [
            {"role": "system", "content": SYSTEM_MESSAGE},
            {"role": "user", "content": question},
        ],
    }

    response = await client.post(
        "https://api.openai.com/v1/chat/completions", json=payload
    )

    data = response.json()
    answer = data["choices"][0]["message"]["content"]

    return {"question": question, "answer": answer}

async def main():
    questions = [
        "Who is the first president of USA?",
        "When did Trump become president?",
    ]

    tasks = []
    async with httpx.AsyncClient() as client:
        client.headers = {
            "Content-Type": "application/json",
            "Authorization": f"Bearer {OPENAI_API_KEY}",
        }

        for question in questions:
            tasks.append(ask_question(client, question))

        results = await asyncio.gather(*tasks)
        print(results)

asyncio.run(main())
```

如我们所见，当从*openai*库切换到直接调用 API 端点时，代码更改非常小。然而，请注意，现在返回的数据是一个简单的 dict，而不是`[ChatCompletion](https://platform.openai.com/docs/api-reference/chat/object)`对象。

想了解更多关于如何在 Python 中使用*httpx*或*aiohttp*进行异步请求的详细信息，请查看[这篇文章。](https://python.plainenglish.io/how-to-make-asynchronous-http-requests-with-aiohttp-and-httpx-in-python-ebe780fe4051)

您可以将上述代码保存到脚本文件中并直接运行。如果一切设置正确，您将看到 OpenAI API 给出的答案：

```py
[
    {
        "question": "Who is the first president of USA?",
        "answer": "George Washington.",
    },
    {
        "question": "When did Trump become president?",
        "answer": "January 20, 2017.",
    },
]
```

* * *

在这篇文章中，我们介绍了如何在 Python 中使用*openai*库调用 OpenAI API。我们用简单的语言介绍了基本概念，以便我们能够快速开始。此外，我们还介绍了如何使用*httpx*库进行异步聊天，这可以显著提高您应用程序的效率。

尽管我们只是刚刚触及了 OpenAI API 的表面，您已经可以开始在您的应用程序中实现它，并且它应该适用于许多常见用例。

要将本文中展示的代码模板应用到您的特定用例中，您只需调整输入到模型中的***system***和***user***消息，然后它们将能够相应地解决不同的问题。正如介绍部分中提到的，我们成功使用 ChatGPT 替换了我们的传统机器学习模型进行类别预测，这显著提高了我们服务中的预测准确性和效率。您可以在您的项目中尝试找到一些可以通过 ChatGPT 改进的点。如果您找到了，这篇文章将帮助您在几小时内实现它们。

* * *

### 相关文章：

+   [如何在 Python 中使用 aiohttp 和 httpx 进行异步 HTTP 请求](https://python.plainenglish.io/how-to-make-asynchronous-http-requests-with-aiohttp-and-httpx-in-python-ebe780fe4051)

+   [使用 FastAPI 在 Python 中构建 API – 您需要开始的所有基本知识](https://medium.com/gitconnected/build-apis-with-fastapi-in-python-all-essentials-you-need-to-get-started-6bf9fa90c6b8)
