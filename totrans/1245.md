# 利用 OpenAI API 检测短信垃圾邮件

> 原文：[`towardsdatascience.com/utilizing-the-openai-api-for-detection-of-sms-spam-messages-659aea272152`](https://towardsdatascience.com/utilizing-the-openai-api-for-detection-of-sms-spam-messages-659aea272152)

![Image by https://unsplash.com/es/@tma](img/a265aa0b50d552f42f35957e343cfbee.png)

Image by [`unsplash.com/es/@tma`](https://unsplash.com/es/@tma)

传统上，任何自然语言处理文本分类项目都会从收集实例、定义它们的相应标签以及训练一个分类模型（如逻辑回归模型）开始，以对实例进行分类。目前，OpenAI 中可用的 **模型可以直接用于通常需要收集大量标记数据来训练模型的分类任务**。这些预训练模型可用于多个文本处理任务，包括分类、摘要、拼写检查和关键词识别。我们不需要任何标记数据或训练模型的需求。简单，对吧？

ChatGPT 为 OpenAI 实现的模型提供了一个图形界面。然而，如果我们想直接在 Python 中运行这些模型呢？嗯，可用的替代方案是 OpenAI API，它允许我们从编程环境中访问他们的模型。在这篇文章中，**我们将通过一个简短的示例来描述如何访问 API 以检测短信是否为垃圾邮件**。为了完成这项任务，我们将利用 Open AI 中的一个模型，特别是 GPT-3.5-turbo 模型。

## 创建 Open AI 账户

访问 OpenAI API 的第一步是在 OpenAI 上创建一个账户以获取访问模型所需的 API 密钥。创建账户后，我们将拥有 5 美元的信用额度，正如我们稍后将会看到的，这将使我们能够进行多次测试。

在这个例子中，**我们将利用 OpenAI 的免费版本，它对每分钟和每天的请求数量有限制**。遵守这些限制对于避免速率限制错误至关重要。这两个参数的值设置为每分钟 3 个请求和每天 200 个请求。虽然这自然地施加了限制，尤其是对于大型项目，但对于本文的示例来说已经足够了。

## 使用 Python 访问 OpenAI

一旦我们创建了账户，**我们可以使用 OpenAI 库从 Python 访问免费版本中可用的 OpenAI 模型**。首先，我们创建一个名为 `chat_with_gpt` 的函数来访问 GPT-3.5-turbo 模型。该函数的输入将是 `prompt`，我们将在稍后设计它。
