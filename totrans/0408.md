# 探索使用 PandasAI 的自然语言数据处理能力。

> 原文：[`towardsdatascience.com/exploring-the-power-of-natural-language-data-manipulation-with-pandasai-3e088329b390`](https://towardsdatascience.com/exploring-the-power-of-natural-language-data-manipulation-with-pandasai-3e088329b390)

我最近发现了一个非常引人入胜的新工具，它将我对数据科学和生成式 AI 的兴趣结合起来，允许您利用 ChatGPT 以自然语言直接与您的数据“交谈”，在 Jupyter 笔记本中。

输入 [PandasAI](https://docs.pandas-ai.com/en/latest/) 🐼 ✨ 一个免费、开源的 Python 库。

![我使用 DALL-E 创建的图像](img/f07b3f78cc5750797ce1e8a87764f921.png)

我使用 DALL-E 创建的图像。

## 什么是 Pandas AI？

Datacamp 将 [PandasAI](https://docs.pandas-ai.com/en/latest/) 描述为“一个使用 genAI 模型来增强 pandas 功能的 Python 库。它是为了补充 pandas 库而创建的，pandas 库是一个广泛使用的用于数据分析和操作的工具。” [[1](https://www.datacamp.com/blog/an-introduction-to-pandas-ai)]。

下面是一个如何利用 PandasAI 令人印象深刻的功能的例子，即使您对 Python 和 Pandas 的了解有限：

![作者在 Jupyter Lab 中使用 pandasai 与交易数据集“交谈”创建的图像](img/1708e202db197126c9e770f7e153743d.png)

作者在 Jupyter Lab 中使用 pandasai 与交易数据集“交谈”创建的图像。

## 如何设置

这一部分确实需要注册 OpenAI 开发者账户，但请放心！OpenAI 使这一步骤变得相当简单，它主要只需要生成一个令牌，您需要将其包含在您的笔记本中。

您需要导航到“API 密钥”页面 → [`platform.openai.com/api-keys`](https://platform.openai.com/api-keys)

![作者提供的 https://platform.openai.com/ 截图](img/b6eb1d7208fff62639fdffeae7af94df.png)

作者提供的 [`platform.openai.com/`](https://platform.openai.com/) 截图。

![作者提供的 https://platform.openai.com/api-keys 截图](img/8578c50a5b1dbc45c67403465a42a397.png)

作者提供的 [`platform.openai.com/api-keys`](https://platform.openai.com/api-keys) 截图。

## 现在，让我们深入探讨。

首先，我们需要导入相关的包以及我们想要“交谈”的任何数据集。在这个例子中，我使用了一个设计师虚拟数据集，我很容易地使用生成式 AI 创建了这个数据集——要了解如何做到这一点——[查看我的其他文章](https://towardsdatascience.com/how-to-use-generative-ai-and-python-to-create-designer-dummy-datasets-d3cd9755c091)！

```py
import pandas as pd
from pandasai import SmartDataframe

dataframe = pd.read_csv('transactions.csv')
```

```py
# connect to OpenAI dev with the API token we just created :) 
from pandasai.llm.openai import OpenAI
llm = OpenAI(api_token="YOUR_TOKEN_FROM_THE_OPENAI_PAGE_GOES_HERE!")

# then this piece of code gives us a "smart dataframe" that we can chat to!
df = SmartDataframe(dataframe, config={"llm": llm})
```

我们现在已经设置好了，准备好与我们的数据框进行交流，让我们用一些提示来测试一下：

```py
df.chat('At which merchant did the most total spending occur at? How much?')
df.chat('Which merchant has the highest average transaction amount?')
df.chat('Create a chart showing the average amount transaction by merchant?')
```

下面是结果！🌟 这真的让我印象深刻，尤其是与过去使用 API 令牌和更神秘的 Python 库相比，设置过程如此简单。将这一切设置好并回答问题只用了不到 20 分钟。

![作者创建的图像，PandasAI 的示例用例，与 csv 文件对话以回答问题并生成基本的数据可视化。](img/52a33551840dd1447e8cbfb763f9a68f.png)

由作者创建的图像，PandasAI 的示例用例，与 csv 文件对话以回答问题并生成基本的数据可视化。

如果你想要通过手动编写自己的 Python 代码来验证 PandasAI 的答案，以下是如何操作：

```py
highest_spending_merchant = dataframe.groupby('merchant_name')['amount'].sum().idxmax()
total_spend = dataframe.groupby('merchant_name')['amount'].sum().max()
print(f"The merchant with the highest total spend is '{highest_spending_merchant}' with a total spend of {total_spend}.")
```

![作者创建的图像，上述 Python 代码的输出，验证了 PandasAI 的答案。](img/2727426299f4d81a1f3ac9db7cb86a43.png)

由作者创建的图像，上述 Python 代码的输出，验证了 PandasAI 的答案。

## 为什么你会选择这种方法？

为什么你会选择这种方法而不是仅仅使用 Pandas？首先，这个包降低了探索数据集的门槛，未来我可以想象它将成为新手或刚开始数据之旅的年轻人进入数据科学的第一步。

一旦设置好，对于某些类型的数据操作，用自然语言快速提问并获得答案就变得非常方便。

尤其是我非常喜欢能够快速生成条形图，即使是非常详细的规定。我可以看到自己在探索性分析中使用它，在我确定要可视化什么之前，快速生成图表和统计数据。

```py
# create a bar chart of average txn amount by merchant with additional reqs:
df.chat("""Can you create a chart showing 
- the average amount transaction by merchant 
- has data labels, formatted like '$9.99'
- that is in magenta
- ordered by the average transaction amount ascending ?""")
```

![作者截图，Pandas AI 在 Jupyter Notebook 中的使用示例](img/b4b3cd6108af427414c72227d86c8cae.png)

作者截图，Pandas AI 在 Jupyter Notebook 中的使用示例

> 此外，随着生成式 AI 的发展，我可以想象 PandasAI 的能力，尽管目前还比较基础，但会大幅增长，这样你的“自然语言”提示就可以越来越复杂。

## 局限性 + 考虑因素

它肯定不是完美的，而且真的无法处理数据从业者通常在 Python 中手动编写的复杂度（目前还做不到）。

它似乎也缺乏像 ChatGPT 那样理解自然语言查询中细微差别的能力。当我们（用户）声称我们“对商家的理解感到困惑”时——PandasAI 并没有给我们一个很好的答案：

![PandasAI 并不总是能理解你的细微要求。](img/c16620919d5a00ac7fca5a24a709670c.png)

PandasAI 并不总是能理解你的细微要求。

也许，对于做复杂工作的数据人员来说，这是一个最显著的局限性：

> Pandas AI 有点像黑盒。

因为你不一定能从 PandasAI 的答案中获得代码输出，所以没有当然手动编写自己的代码，很难进行验证。在这个练习中，我们通过手动进行数据操作来验证准确性，但这样做效率非常低，因此这里有很大的信任成分。

我们如何知道我们可以信任 PandasAI？如果这个库能够生成用于验证目的的配套代码，那就太好了。

总结来说，我认为 PandasAI 是一种独特且新颖的方法，用于操作和探索数据，作为一个 Jupyter Lab 用户，我真的很喜欢它的易用性和民主化数据分析的潜力。我可以想象自己在探索性分析中使用它，特别是如果 genAI 模型继续改进的话。

> **您对 PandasAI 和 genAI 在数据分析中的应用有何看法？**

* * *

感谢阅读 + 希望您喜欢这篇教程！如果您尝试了它，或者有想法如何将其应用于您自己的工作流程中，请告诉我！

***注意：PandasAI 库是由一个商业实体开发的，也称为 PandasAI。** 我与 Pandas AI 没有联系；我是通过 Datacamp 的人工智能博客发现它的。尽管 PandasAI（该库背后的公司）为数据科学团队提供付费软件，但本文仅探讨了 [免费可用的 PandasAI Python 库](https://docs.pandas-ai.com/en/latest/)。

## 来源

1.  DataCamp. (n.d.). pandas-ai 简介. 从 [`www.datacamp.com/blog/an-introduction-to-pandas-ai`](https://www.datacamp.com/blog/an-introduction-to-pandas-ai) 获取。

1.  pandas-ai 文档. (n.d.). 从 [`docs.pandas-ai.com/en/latest/`](https://docs.pandas-ai.com/en/latest/) 获取。

1.  DataCamp. (n.d.). 在 Python 中通过 OpenAI API 使用 GPT 模型. 从 [`www.datacamp.com/tutorial/using-gpt-models-via-the-openai-api-in-python`](https://www.datacamp.com/tutorial/using-gpt-models-via-the-openai-api-in-python) 获取。
