# 运行本地 LLM 比您想象的更有用且更容易

> 原文：[`towardsdatascience.com/running-local-llms-is-more-useful-and-easier-than-you-think-f735631272ad`](https://towardsdatascience.com/running-local-llms-is-more-useful-and-easier-than-you-think-f735631272ad)

* * *

![由 AI 作者生成的图像](img/d09d17f968849cf7b4f74506d66995ea.png)

由作者生成的 AI 图像

* * *

## 1 为什么本地 LLM 很有用

ChatGPT 非常棒，毫无疑问，但它有一个显著的缺点：您所写或上传的一切都会存储在 OpenAI 的服务器上。尽管在许多情况下这可能没问题，但在处理敏感数据时可能会成为问题。

因此，我开始探索可以在个人电脑上本地运行的开源 LLM。结果证明，它们实际上有很多优点。

1.  **数据隐私**：您的信息将保留在您的机器上。

1.  **成本效益**：没有订阅费或 API 费用，它们免费使用。

1.  **定制**：模型可以使用您特定的系统提示或数据集进行微调。

1.  **离线功能**：无需互联网连接。

1.  **无限制使用**：不受外部 API 强加的限制。

> 现在，设置本地 LLM 出奇地简单。本文提供了一步一步的指南，帮助您在本地机器上安装和运行开源模型。

让我们开始吧！

* * *

## 2 安装 Ollama 和运行 Llama 3

Ollama 是一个开源项目，它允许您轻松地在个人电脑上本地运行大型语言模型（LLM）。它以其非常用户友好、超级轻量级以及提供广泛的预训练模型而闻名——包括来自 Meta（Llama 3）和 Google（Gemma 2）的最新和最佳模型。所有这些公司都投入了数百万美元来训练这些模型，以便我们可以在自己的机器上本地玩转它们。这不是很神奇吗？

Ollama 本身不过是一个空壳，需要现成的 LLM 才能运行。

在深入安装过程之前，让我们看看可用的模型：

![Ollama 中可用的模型列表非详尽截图来自 Ollama.com](img/b635bb615b91b5e0af1088f9f62c5130.png)

Ollama 中可用的模型列表非详尽截图来自 Ollama.com

还有更多！

为了本文的目的，我专注于 Meta 的最新模型，称为 Llama 3，它承诺提供惊人的性能。在撰写本文时，它是平台最受欢迎的模型，有 4.4M 次提取。

![Llama 3 模型 - 来自 Ollama.com 的截图](img/67efe6709776943a2fbfadc77b9739ca.png)

Llama 3 模型 – 来自 Ollama.com 的截图

下面的步骤展示了如何在您的电脑上安装 Ollama，用 Llama3 进行喂养，并最终像使用 ChatGPT 一样使用该模型。

**步骤 1/2：**

1.  前往 ollama.com 并点击 "*下载*" – 由于我使用的是 macOS，所以接下来的教程将重点介绍这个选项，尽管它与 Linux 或 Windows 应该没有太大区别。

1.  点击 "*为 macOS 下载*"。

![步骤 1 和 2 – 来自 Ollama.com 的截图](img/b72fe31485c3c6ad9b3d3bb8c9226a6f.png)

步骤 1 和 2 – 来自 Ollama.com 的截图

**步骤 3/4/5:** 与任何其他应用程序一样，只需遵循非常直接的安装步骤。

1.  点击 "*安装*"。

1.  点击 "*下一步*"。

1.  在您的终端中运行 "*ollama run llama3*"。

![步骤 3、4 和 5 – 来自 Ollama.com 的截图](img/38d52809a344e4fc7b76e86e96386116.png)

步骤 3、4 和 5 – 来自 Ollama.com 的截图

最后这一步将首先在您的计算机上下载 8B 版本的 llama3（约 4.7GB），然后运行它。就这么简单！

![下载和运行 Llama 3 - 作者截图](img/0f016b28f981886bb2c094e588783e50.png)

下载和运行 Llama 3 – 作者截图

这篇文章可以在这里结束。点击几个按钮并输入一行代码后，我们就可以在本地运行 LLM 了！

您可以询问任何问题，例如解释 Llama 3 的 80 亿和 700 亿参数版本之间的区别。

![使用 llama3 的示例提示 – 作者截图](img/e6d8d7f03e378d75162799c67fdb732e.png)

使用 llama3 的示例提示 – 作者截图

模型的响应时间通常取决于您的计算机的 GPU / RAM。

* * *

## 3 一些有用的命令

如果您想在终端中本地持续使用 LLM，有一些基本命令似乎很重要：

+   **ollama run llama3** 运行模型，在本例中是 llama3

+   **ollama list** 列出已在本地安装的所有模型

+   **ollama pull mistral** 从平台上拉取另一个可用的模型，在本例中是 mistral

+   **/clear**（一旦模型运行）清除会话的上下文以重新开始

+   **/bye**（一旦模型运行）退出 ollama

+   **/?**（一旦模型运行）列出所有可用的命令

对于更复杂的用例，如创建新的微调模型，存在许多更多命令。

Ollama 的 GitHub 仓库是一个非常完整的文档。

> [**GitHub – ollama/ollama: 使用 Llama 3、Mistral、Gemma 2 和其他大型语言模型快速上手**](https://github.com/ollama/ollama/tree/main)

对于基本用例，CLI 可能足够了，但是，还有更多...

* * *

## 4 在 Jupyter Notebook 中运行 Llama 3

通过终端使用 LLM 是可以的，但通过 Python 代码与模型交互则打开了更多可能性。

为了做到这一点，我们需要使用 pip 安装 langchain_community 库（_pip install langchain*community*）并导入 Ollama 包。

假设我想为一个人创建一个简短的简介，提供她的姓名、年龄和职业。在这个例子中，代码将看起来像这样：

```py
# !pip install langchain_community

# Import the necessary package
from langchain_community.llms import Ollama

# Create a model instance
llm = Ollama(model="llama3")

# Use the model with a prompt
llm.invoke("Generate a short, 2-sentence bio for Alice, who is 25 years old and works as a Engineer")
```

非常简单！

这是结果：

> "这里是为 Alice 的一个可能的个人简介：nnAlice 是一位 25 岁的工程师，对创新问题解决充满热情，擅长将复杂想法变为现实。她拥有坚实的机械工程基础和敏锐的观察力，致力于创造对现实世界有真正影响解决方案。"

可以通过正则表达式移除介绍部分来进一步细化这个输出。

在终端中为单个人生成个人简介很容易，然而，对于许多人来说，不使用 Python 就重复做同样的任务会变得繁琐。使用 Python，提示可以参数化，并且可以为许多人自动化这个过程。

例如：

```py
import pandas as pd

# Create a sample DataFrame
df = pd.DataFrame({
    'name': ['Alice', 'Bob', 'Charlie'],
    'age': [25, 30, 35],
    'occupation': ['Engineer', 'Teacher', 'Artist']
})

# Create a function which can be applied to the dataframe
def generate_bio(name, age, occupation):
    prompt = f"Generate a short, 2-sentence bio for {name}, who is {age} years old and works as a {occupation}"
    return llm.invoke(prompt)

# Apply the function to the dataframe
df['bio'] = df.apply(lambda row: generate_bio(row['name'], row['age'], row['occupation']), axis=1)

df.head()
```

现在，对于模型生成的每一行 DataFrame，都会生成一个个人简介！

* * *

## 5 最终想法

这篇文章的目的是强调，多亏了 Ollama，在本地实现一个完全功能的 LLM 是多么简单。

无论我们是通过终端进行简单的询问还是使用 Python 进行更复杂/自动化的任务，这个过程都是直接的。

感谢开源项目如 Open WebUI，你甚至可以拥有自己的 ChatGPT-like 图形界面。

我个人觉得，只需几点击和几行代码，我们就能得到这样有用的东西，这真是令人印象深刻！希望你也一样喜欢。

*感谢您阅读到文章的结尾。**关注以获取更多信息**！如果您有任何问题/评论，请随意留言，或通过[LinkedIn](https://www.linkedin.com/in/guillaume-weingertner-a4a27972/) / [X](https://twitter.com/GuillaumeWein)联系我！*

> [**每当 Guillaume Weingertner 发布时，都会收到一封电子邮件**](https://guillaume-weingertner.medium.com/subscribe?source=post_page-----601041964328--------------------------------)
