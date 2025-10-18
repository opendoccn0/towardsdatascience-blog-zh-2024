# 使用 LangChain、Chainlit 和 Literal AI 构建可观察的 arXiv RAG 聊天机器人

> 原文：[`towardsdatascience.com/building-an-observable-arxiv-rag-chatbot-with-langchain-chainlit-and-literal-ai-9c345fcd1cd8`](https://towardsdatascience.com/building-an-observable-arxiv-rag-chatbot-with-langchain-chainlit-and-literal-ai-9c345fcd1cd8)

在本指南中，我将演示如何使用检索增强生成（RAG）构建语义研究论文引擎。我将利用[LangChain](https://www.langchain.com)作为构建我们语义引擎的主要框架，以及[OpenAI 的](https://openai.com)语言模型和[Chroma DB 的](https://www.trychroma.com)向量数据库。为了构建嵌入 Copilot 的 Web 应用，我将使用[Chainlit 的](https://docs.chainlit.io/get-started/overview)Copilot 功能，并整合来自[Literal AI](https://literalai.com)的可观察性功能。这个工具可以通过简化查找相关论文的过程来促进学术研究。用户还可以通过询问关于推荐论文的问题来直接与内容互动。最后，我们将把可观察性功能集成到应用中，以跟踪和调试对 LLM 的调用。

![Copilot-嵌入式语义研究论文应用架构图。作者插画](img/1ebd05f97989619dbb49a26847cb6545.png)

Copilot-嵌入式语义研究论文应用架构图。作者插画

下面是本教程中我们将涵盖的所有内容的概述：

+   使用 OpenAI、LangChain 和 Chroma DB 开发一个 RAG 管道，从 arXiv API 处理和检索最相关的 PDF 文档。

+   开发一个带有 Copilot 的 Chainlit 应用以进行在线论文检索。

+   使用 Literal AI 增强应用的可观察性功能。

![Copilot-嵌入式语义研究论文应用的实际应用。作者](img/3cf58558cf9a0e20d53decc7b66f10ec.png)

Copilot-嵌入式语义研究论文应用的实际应用。作者

本教程的代码可以在[这个 GitHub 仓库](https://github.com/tahreemrasul/semantic_research_engine)中找到：

> [**GitHub – tahreemrasul/semantic_research_engine: 获取相关论文的语义研究引擎…**](https://github.com/tahreemrasul/semantic_research_engine)

## 环境设置

创建一个新的`conda`环境：

```py
conda create -n semantic_research_engine python=3.10
```

激活环境：

```py
conda activate semantic_research_engine
```

通过运行以下命令在激活的环境中安装所有必需的依赖项：

```py
pip install -r requirements.txt
```

## RAG 管道创建

检索增强生成（RAG）是一种流行的技术，允许您使用自己的数据构建定制的对话式人工智能应用。RAG 的原理相当简单：我们将文本数据转换为向量嵌入，并将这些嵌入插入到向量数据库中。然后，这个数据库连接到一个大型语言模型（LLM）。我们限制我们的 LLM 从自己的数据库中获取信息，而不是依赖先验知识来回答用户查询。在接下来的几个步骤中，我将详细介绍如何为我们的语义研究论文引擎实现这一功能。我们将创建一个名为 `rag_test.py` 的测试脚本，以理解和构建 RAG 管道组件。这些组件将在构建我们的 Copilot 集成 Chainlit 应用时被重用。

### 第 1 步

通过注册账户来获取 OpenAI API 密钥。一旦完成，在你的项目目录中创建一个 `.env` 文件，并按如下方式添加你的 OpenAI API 密钥：

```py
OPENAI_API_KEY="your_openai_api_key"
```

这个 `.env` 文件将包含我们项目的所有 API 密钥。

### 第 2 步：摄取

在这一步中，我们将创建一个数据库来存储针对给定用户查询的研究论文。为此，我们首先需要从 arXiv API 中检索与查询相关的论文列表。我们将使用 LangChain 的 `ArxivLoader()` 包，因为它抽象了 API 交互，并检索论文以进行进一步处理。我们可以将这些论文分成更小的块，以确保高效的处理和后续的相关信息检索。为此，我们将使用 LangChain 的 `RecursiveTextSplitter()`，因为它在分割文档时确保信息的语义保留。接下来，我们将使用来自 [HuggingFace](https://python.langchain.com/docs/integrations/platforms/huggingface/#embedding-models) 的 `sentence-transformers` 嵌入为这些块创建嵌入。最后，我们将将这些分割的文档嵌入摄取到 Chroma DB 数据库中，以便进行进一步查询。

```py
# rag_test.py 
from langchain_community.document_loaders import ArxivLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings

query = "lightweight transformer for language tasks"
arxiv_docs = ArxivLoader(query=query, load_max_docs=3).load()
pdf_data = []
for doc in arxiv_docs:
    text_splitter = RecursiveCharacterTextSplitter(
                    chunk_size=1000,
                    chunk_overlap=100)
    texts = text_splitter.create_documents([doc.page_content])
    pdf_data.append(texts)

embeddings = HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-l6-v2")
db = Chroma.from_documents(pdf_data[0], embeddings)
```

### 第 3 步：检索和生成

一旦创建了特定主题的数据库，我们可以使用这个数据库作为检索器，根据提供的上下文回答用户问题。LangChain 提供了几种不同的检索链，其中最简单的是我们将在此教程中使用的 `RetrievalQA` 链。我们将使用 `from_chain_type()` 方法来设置它，指定模型和检索器。为了将文档集成到 LLM 中，我们将使用 `stuff` 链类型，因为它将所有文档塞入一个单一的提示中。

```py
# rag_test.py
from langchain.chains import RetrievalQA
from langchain_openai import OpenAI
from dotenv import load_dotenv

load_dotenv()
llm = OpenAI(model='gpt-3.5-turbo-instruct', temperature=0)
qa = RetrievalQA.from_chain_type(llm=llm, 
                                 chain_type="stuff", 
                                 retriever=db.as_retriever())

question = "how many and which benchmark datasets and tasks were 
            compared for light weight transformer?"
result = qa({"query": question})
```

现在我们已经涵盖了从 arXiv API 的在线检索以及 RAG 管道的摄取和检索步骤，我们准备为我们的语义研究引擎开发网络应用程序。

## 理解 Literal AI

[Literal AI](https://literalai.com) 是一个用于构建生产级 LLM 应用的可观察性、评估和分析平台。Literal AI 提供的一些关键功能包括：

1.  **可观察性**：使 LLM 应用（包括对话、中间步骤、提示等）的监控成为可能。

1.  **数据集**：允许创建混合生产数据和手写示例的数据集。

1.  **在线评估**：允许使用不同的评估器在生产环境中评估线程和执行。

1.  **提示游乐场**：允许迭代、版本控制和部署提示。

我们将使用可观察性和提示迭代功能来评估和调试我们语义研究论文应用发出的调用。

## 文字 AI 提示游乐场

在创建对话式 AI 应用时，开发者需要迭代多个版本的提示，以获得最佳结果。提示工程在大多数 LLM 任务中起着至关重要的作用，因为微小的修改可以显著改变语言模型的响应。文字 AI 的提示游乐场可以用来简化这一过程。一旦你选择了模型提供商，你可以输入你的初始提示模板，添加任何附加信息，并迭代地改进提示以找到最合适的一个。在接下来的几个步骤中，我们将使用这个游乐场来找到我们应用的最佳提示。

### 第 1 步

通过导航到[文字 AI 仪表板](https://cloud.getliteral.ai/)创建 API 密钥。注册一个账户，导航到**项目**页面，并创建一个新的项目。每个项目都附带其唯一的 API 密钥。在**设置**选项卡中，你将在**API 密钥**部分找到你的 API 密钥。将其添加到你的`.env`文件中：

```py
LITERAL_API_KEY="your_literal_api_key"
```

### 第 2 步

在左侧边栏中，点击**提示**，然后导航到**新提示**。这将打开一个新的提示创建会话。

![文字 AI 提示仪表板。图片由作者提供](img/3f37f0dd5a0169fbfcfbc56e7d35e73a.png)

文字 AI 提示仪表板。图片由作者提供

一旦进入游乐场，在左侧边栏中，在**模板**部分添加一个新的**系统**消息。任何括号中的内容都将添加到**变量**中，并在提示中作为输入处理：

```py
You are a helpful assistant. Use provided {{context}} to answer user 
{{question}}. Do not use prior knowledge. 
Answer:
```

在右侧边栏中，你可以提供你的 OpenAI API 密钥。选择如**模型**、**温度**和**最大长度**等参数，以完成提示并对其进行操作。

![文字 AI 的提示游乐场。图片由作者提供](img/58dbd7913a24e7f675dca34df75a296a.png)

文字 AI 的提示游乐场。图片由作者提供

一旦你对提示版本满意，点击**保存**。你将被提示输入提示的名称，以及可选的描述。我们可以将这个版本添加到我们的代码中。在一个名为`search_engine.py`的新脚本中，添加以下代码：

```py
#search_engine.py
from literalai import LiteralClient
from dotenv import load_dotenv

load_dotenv()

client = LiteralClient()

# This will fetch the champion version, you can also pass a specific version
prompt = client.api.get_prompt(name="test_prompt")
prompt = prompt.to_langchain_chat_prompt_template()
prompt.input_variables = ["context", "question"]
```

文字 AI 允许你保存提示的不同运行版本，并具有版本功能。你还可以查看每个版本与上一个版本的不同之处。默认情况下，冠军版本会被拉取。如果你想将某个版本更改为冠军版本，你可以在游乐场中选择它，然后点击**提升**。

![文字 AI 提示版本。图片由作者提供](img/e66cb884e140a620b051c2cb5242e117.png)

文字 AI 提示版本。图片由作者提供

一旦添加了上述代码，我们就能在 Literal AI 仪表板中查看特定提示的生成内容（关于这一点稍后详细说明）。

## 理解 Chainlit 的协作者

[Chainlit](https://github.com/Chainlit/chainlit) 是一个开源的 Python 包，旨在构建生产就绪的对话式 AI 应用。它为多个事件（聊天开始、用户消息、会话恢复、会话停止等）提供了装饰器。您可以查看以下文章以获取更详细的解释：

> [**使用 Chainlit 和 LangChain 构建聊天机器人应用**](https://medium.com/@tahreemrasul/building-a-chatbot-application-with-chainlit-and-langchain-3e86da0099a6)

在本教程中，我们将专注于使用 Chainlit 为我们的 RAG 应用构建 [软件协作者](https://docs.chainlit.io/deployment/copilot)。Chainlit 协作者在应用程序内提供上下文指导和自动化用户操作。

![带有相关工具的研究论文应用架构图。插图由作者绘制。](img/9e2967f4d617487086c436abc26c8c2e.png)

带有相关工具的研究论文应用架构图。插图由作者绘制。

## 构建 Copilot

在您的应用程序网站中嵌入协作者可以有几个原因。我们将为我们的语义研究论文引擎构建一个简单的网络界面，并在其中集成协作者。这个协作者将具有几个不同的功能，但以下是最突出的几个：

1.  它将被嵌入到我们网站的 HTML 文件中。

1.  协作者将能够代表用户采取行动。假设用户要求特定主题的在线研究论文。这些可以在模态中显示，并且我们可以配置我们的协作者自动执行此操作，而无需用户输入。

在接下来的几个步骤中，我将详细介绍如何使用 Chainlit 为我们的语义研究引擎创建软件协作者。

### 第 1 步

第一步涉及为我们的 `chainlit` 应用编写逻辑。我们将使用两个 `chainlit` 装饰器函数来处理我们的用例：`@cl.on_chat_start` 和 `@cl.on_message`。我们将把来自在线搜索和 RAG 管道的逻辑添加到这些函数中。以下是一些需要注意的事项：

+   `@cl.on_chat_start` 包含了在新用户会话开始时需要执行的所有代码。

+   `@cl.on_message` 包含了在用户发送新消息时需要执行的所有代码。

我们将在 `@cl.on_chat_start` 装饰器中封装从接收研究主题到创建数据库和摄取文档的整个流程。在 `search_engine.py` 脚本中，导入所有必要的模块和库：

```py
# search_engine.py
import chainlit as cl
from langchain_community.document_loaders import ArxivLoader
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import HuggingFaceEmbeddings
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.chains import RetrievalQA
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()
```

现在我们将添加 `@cl.on_chat_start` 装饰器的代码。我们将使这个函数异步，以确保多个任务可以并发运行。

```py
# search_engine.py
# contd.

@cl.on_chat_start
async def retrieve_docs():
    # QUERY PORTION
    arxiv_query = None
    # Wait for the user to send in a topic
    while arxiv_query is None:
        arxiv_query = await cl.AskUserMessage(
            content="Please enter a topic to begin!", timeout=15).send()
    query = arxiv_query['output']

    # ARXIV DOCS PORTION
    arxiv_docs = ArxivLoader(query=arxiv_query, load_max_docs=3).load()
    # Prepare arXiv results for display
    arxiv_papers = [f"Published: {doc.metadata['Published']} n "
                    f"Title: {doc.metadata['Title']} n "
                    f"Authors: {doc.metadata['Authors']} n "
                    f"Summary: {doc.metadata['Summary'][:50]}... n---n"
                    for doc in arxiv_docs]

    await cl.Message(content=f"{arxiv_papers}").send()

    await cl.Message(content=f"Downloading and chunking articles for {query} "
                             f"This operation can take a while!").send()

    # DB PORTION
    pdf_data = []
    for doc in arxiv_docs:
        text_splitter = RecursiveCharacterTextSplitter(
                        chunk_size=1000, chunk_overlap=100)
        texts = text_splitter.create_documents([doc.page_content])
        pdf_data.append(texts)

    llm = ChatOpenAI(model='gpt-3.5-turbo',
                         temperature=0)
    embeddings = HuggingFaceEmbeddings(
                 model_name="sentence-transformers/all-MiniLM-l6-v2")
    db = Chroma.from_documents(pdf_data[0], embeddings)

    # CHAIN PORTION
    chain = RetrievalQA.from_chain_type(llm=llm,
                                            chain_type="stuff",
                                            retriever=db.as_retriever(),
                                            chain_type_kwargs={
                                                "verbose": True,
                                                "prompt": prompt
                                            }
                                            )

    # Let the user know that the pipeline is ready
    await cl.Message(content=f"Database creation for `{query}` complete. "
                             f"You can now ask questions!").send()

    cl.user_session.set("chain", chain)
    cl.user_session.set("db", db)
```

让我们查看我们在这个函数中包装的代码：

1.  **提示用户查询**：我们首先让用户提交一个研究主题。此函数将在用户提交主题之前不会继续执行。

1.  **在线搜索：** 我们使用 LangChain 对 arXiv 搜索的包装来检索相关论文，并以可读的格式显示每个条目中的相关字段。

1.  **摄取：** 接下来，我们将文章分块并创建嵌入以进行进一步处理。分块确保处理大型论文时效率更高。之后，从处理过的文档块和嵌入中创建了一个 `Chroma` 数据库。

1.  **检索：** 最后，我们设置一个 `RetrievalQA` 链，将 LLM 和新创建的数据库作为检索器整合进来。我们还提供了我们在 Literal AI 游乐场中创建的提示。

1.  **存储变量：** 我们使用 `cl.user_session.set` 功能将 `chain` 和 `db` 存储到变量中，以便稍后重用。

1.  **用户消息：** 我们在整个函数中使用 Chainlit 的 `cl.Message` 功能与用户进行交互。

让我们现在定义我们的 `@cl.on_message` 函数，并添加我们 RAG 管道中的生成部分。用户应该能够从摄取的论文中提问，并且应用程序应该提供相关的答案。

```py
@cl.on_message
async def retrieve_docs(message: cl.Message):
    question = message.content
    chain = cl.user_session.get("chain")
    db = cl.user_session.get("db")
    # Create a new instance of the callback handler for each invocation
    cb = client.langchain_callback()
    variables = {"context": db.as_retriever(search_kwargs={"k": 1}), 
                 "query": question}
    database_results = await chain.acall(variables,
                                         callbacks=[cb])
    results = [f"Question: {question} "
               f"n Answer: {database_results['result']}"]
    await cl.Message(results).send()
```

以下是上述函数中代码的分解：

1.  **链和数据库检索：** 我们首先从用户会话中检索之前存储的链和数据库。

1.  **LangChain 回调集成：** 为了确保我们可以跟踪我们的提示以及使用特定提示版本的所有生成，我们需要在调用链时添加来自 Literal AI 的 LangChain 回调处理器。我们使用 `LiteralClient` 实例的 `langchain_callback()` 方法创建回调处理器。这个回调将自动将所有 LangChain 交互记录到 Literal AI。

1.  **生成：** 我们定义了变量：数据库作为检索的上下文，用户的提问作为查询，并指定检索最相关的结果（**`k: 1`**）。最后，我们调用链并传入提供的变量和回调。

### 第 2 步

第二步涉及将 Copilot 内嵌到我们的应用程序网站上。我们将创建一个简单的网站进行演示。创建一个 `index.html` 文件，并向其中添加以下代码：

```py
<!DOCTYPE html>
<html>
  <head>
    <title>Semantic Search Engine</title>
  </head>
 <body>
   <!-- ... -->
   <script src="http://localhost:8000/copilot/index.js"></script>
   <script>
     window.mountChainlitWidget({
       chainlitServer: "http://localhost:8000",
     });
   </script>
 </body>
```

在上面的代码中，我们通过指向托管我们应用的 Chainlit 服务器位置，将 Copilot 内嵌到了我们的网站上。`window.mountChainlitWidget` 在你网站的右下角添加了一个浮动按钮。点击它将打开 Copilot。为了确保我们的 Copilot 正确工作，我们首先需要运行我们的 Chainlit 应用程序。导航到你的项目目录并运行：

```py
chainlit run search_engine.py -w
```

上面的代码在**[`localhost:8000`](https://localhost:8000/)**上运行应用程序。接下来，我们需要托管我们的应用程序网站。在浏览器中打开`index.html`脚本不起作用。相反，我们需要创建一个 HTTPS 测试服务器。您可以通过不同的方式来做这件事，但一种简单直接的方法是使用`npx`。`npx`包含在`npm`（Node 包管理器）中，它随 Node.js 一起提供。要获取`npx`，您只需在系统上[安装 Node.js](https://nodejs.org/)。导航到您的目录并运行：

```py
npx http-server
```

运行上述命令将在[`localhost:8080`](https://localhost:8080/)上提供我们的网站服务。导航到该地址，您将能够看到一个嵌入 copilot 的简单网页界面。

![启动 Copilot。图片由作者提供](img/d1d7dfec38182e1d6f95dbb969bdbecf.png)

启动 Copilot。图片由作者提供

由于我们将使用`@cl.on_chat_start`包装函数来欢迎用户，我们可以在 Chainlit 配置中将`show_readme_as_default`设置为`false`以避免闪烁。您可以在项目目录的`.chainlit/config.toml`文件中找到您的配置文件。

![Copilot 概述。图片由作者提供](img/2dd6018f7c4d5ea0d4af64844f446a5e.png)

Copilot 概述。图片由作者提供

### 第 3 步

要仅在 Copilot 内部执行代码，我们可以添加以下内容：

```py
@cl.on_message
async def retrieve_docs(message: cl.Message):
    if cl.context.session.client_type == "copilot":
        # code to be executed only inside the Copilot
```

任何在此代码块内部的代码都仅在您从 Copilot 内部与应用程序交互时执行。例如，如果您在托管于**[`localhost:8000`](https://localhost:8000)**的 Chainlit 应用程序界面中运行查询，上述 if 块内的代码将不会执行，因为它期望客户端类型为 Copilot。这是一个有用的功能，您可以使用它来区分在 Chainlit 应用程序中直接采取的操作和通过 Copilot 界面发起的操作。通过这样做，您可以根据请求的上下文调整应用程序的行为，从而提供更动态和响应式的用户体验。

### 第 4 步

Copilot 可以在您的网站上调用函数。这对于代表用户采取行动很有用，例如打开模态窗口、创建新文档等。我们将修改我们的 Chainlit 装饰器函数以包含两个新的 Copilot 函数。我们需要在`index.html`文件中指定，当 Chainlit 后端应用程序中的 Copilot 函数被激活时，前端应该如何响应。具体的反应将根据应用程序而异。对于我们的语义研究论文引擎，每当需要根据用户查询显示相关论文或数据库答案时，我们将在前端生成弹出通知。

![对 Copilot 中用户查询的响应弹出窗口。图片由作者提供](img/15bdbdabae4dfebdc52fa21532464d93.png)

对 Copilot 中用户查询的响应弹出窗口。图片由作者提供

我们将在应用程序中创建两个 Copilot 函数：

+   `showArxivResults`：这个函数将负责显示由`arxiv` API 根据用户查询抓取的在线结果。

+   `showDatabaseResults`：这个函数将负责显示从我们的摄取数据库中根据用户问题抓取的结果。

首先，让我们在`search_engine.py`脚本中设置后端逻辑，并修改`@cl.on_chat_start`函数：

```py
@cl.on_chat_start
async def retrieve_docs():
    if cl.context.session.client_type == "copilot":
        # same code as before

        # Trigger popup for arXiv results
        fn_arxiv = cl.CopilotFunction(name="showArxivResults", 
                   args={"results": "n".join(arxiv_papers)})
        await fn_arxiv.acall()

        # same code as before
```

在上面的代码中，定义并异步调用了名为`showArxivResults`的 Copilot 函数。这个函数旨在在 Copilot 界面中直接显示格式化的 arXiv 论文列表。函数签名相当简单：我们指定了函数的名称和它将发送回的参数。我们将使用这些信息在我们的`index.html`文件中创建一个弹出窗口。

接下来，我们需要修改我们的`@cl.on_message`函数，以便在用户根据摄取的论文提出问题时执行第二个 Copilot 函数：

```py
@cl.on_message
async def retrieve_docs(message: cl.Message):
    if cl.context.session.client_type == "copilot":
        # same code as before

        # Trigger popup for database results
        fn_db = cl.CopilotFunction(name="showDatabaseResults", 
                args={"results": "n".join(results)})
        await fn_db.acall()

        # same code as before
```

在上面的代码中，我们定义了第二个 Copilot 函数`showDatabaseResults`，该函数将异步调用。这个函数的任务是在 Copilot 界面中显示从数据库检索到的结果。函数签名指定了函数的名称和它将发送回的参数。

### 第 5 步

现在，我们将编辑我们的`index.html`文件，以包含以下更改：

1.  添加两个 Copilot 函数。

1.  指定当两个 Copilot 函数中的任何一个被触发时，我们的网站会发生什么。我们将创建一个弹出窗口来显示应用程序后端的结果。

1.  为弹出窗口添加简单的样式。

首先，我们需要为我们的 Copilot 函数添加事件监听器。在你的`index.html`文件的`<script>`标签中，添加以下代码：

```py
<script>
 // previous code
 window.addEventListener("chainlit-call-fn", (e) => {
 const { name, args, callback } = e.detail;
 if (name === "showArxivResults") {
   document.getElementById("arxiv-result-text").innerHTML =
     args.results.replace(/n/g, "<br>");
   document.getElementById("popup").style.display = "flex";
   if (callback) callback();
 } else if (name === "showDatabaseResults") {
   document.getElementById("database-results-text").innerHTML =
     args.results.replace(/n/g, "<br>");
   document.getElementById("popup").style.display = "flex";
   if (callback) callback();
 }
 });
</script>
```

以下是上述代码的分解：

+   包含显示（`showPopup()`）和隐藏（`hidePopup()`）弹出窗口模态的函数。

+   为`chainlit-call-fn`事件注册了一个事件监听器，该事件在调用 Copilot 函数（`showArxivResults`或`showDatabaseResults`）时触发。

+   当检测到事件时，监听器会检查被调用的 Copilot 函数的名称。根据函数名称，它会在弹出窗口中更新相关部分的内 容，以显示函数提供的结果。它将换行符（`n`）替换为 HTML 换行符（`<br>`），以便正确地格式化文本以供 HTML 显示。

+   更新内容后，弹出窗口模态会显示（`display: "flex"`），使用户能够看到结果。可以通过关闭按钮隐藏模态，该按钮调用`hidePopup()`函数。

接下来，我们需要定义我们上面指定的弹出窗口模态。我们可以通过将以下代码添加到我们的`index.html`脚本的`<body>`标签中来实现：

```py
<div id="popup" class="popup">
 <span class="close-btn" onclick="hidePopup()">&amp;times;</span>
 <div class="arxiv-results-wrapper">
   <h1>Arxiv Results</h1>
   <p id="arxiv-result-text">Online results will be displayed here.</p>
 </div>
 <div class="database-results-wrapper">
   <h1>Database Results</h1>
   <p id="database-results-text">Database results will be displayed here.</p>
 </div>
</div>
```

让我们也为我们的弹出窗口添加一些样式。编辑`index.html`文件的`<head>`标签：

```py
<style>
 * {
   box-sizing: border-box;
 }

 body {
   font-family: sans-serif;
 }

 .close-btn {
   position: absolute;
   top: 10px;
   right: 20px;
   font-size: 24px;
   cursor: pointer;
 }

 .popup {
   display: none;
   position: fixed;
   top: 50%;
   left: 50%;
   transform: translate(-50%, -50%);
   background-color: white;
   padding: 20px;
   box-shadow: rgba(99, 99, 99, 0.2) 0px 2px 8px 0px;
   width: 40%;
   flex-direction: column;
   gap: 50px;
 }

 p {
   color: #00000099;
 }
</style>
```

## 启动应用程序

现在我们已经将 Copilot 逻辑添加到我们的 Chainlit 应用程序中，我们可以运行我们的应用程序和网站。为了使 Copilot 能够工作，我们的应用程序必须已经运行。在您的项目目录中打开一个终端，并运行以下命令以启动 Chainlit 服务器：

```py
chainlit run search_engine.py -h
```

在新的终端中，使用以下命令启动网站：

```py
 npx http-server
```

![应用演示。由作者提供](img/bbac84d458beb0988bccd4961864dc1b.png)

应用演示。由作者提供

## 使用 Literal AI 进行大型语言模型（LLM）的可观察性

将可观察性功能集成到生产级应用程序中，例如我们的 Copilot 运行的语义研究引擎，通常需要确保应用程序在生产环境中的可靠性。我们将使用这个功能与 Literal AI 框架一起。

对于任何 Chainlit 应用程序，Literal AI 会自动开始监控应用程序并将数据发送到 Literal AI 平台。我们已经在创建 `search_engine.py` 脚本中的提示时初始化了 Literal AI 客户端。现在，每次用户与我们的应用程序交互时，我们将在 Literal AI 仪表板中看到日志。

## 仪表板

导航到 [Literal AI 仪表板](https://cloud.getliteral.ai/projects/)，从左侧面板中选择项目，然后点击 **可观察性**。您将看到以下功能的日志。

### 线程

一个线程代表助手与用户之间的对话会话。您应该能够看到用户在应用程序中进行的所有对话。

![Literal AI 线程。图片由作者提供](img/99c3bb1aff0af9d2af4046b40041b83f.png)

Literal AI 线程。图片由作者提供

在特定对话上进行扩展将提供关键细节，例如每个步骤花费的时间、用户消息的详细信息，以及详细说明所有步骤的基于树的视图。您还可以将对话添加到数据集中。

![Literal AI 线程概览。图片由作者提供](img/e035849dd2d16f7f1eb4779af49edb2c.png)

Literal AI 线程概览。图片由作者提供

### 运行

运行是代理或链采取的一系列步骤。这提供了每次执行链或代理时所有步骤的详细信息。使用此选项卡，我们可以获取每个用户查询的输入和输出。

![Literal AI 运行仪表板。图片由作者提供](img/4547ef685f37909114da719eed184825.png)

Literal AI 运行仪表板。图片由作者提供

您可以扩展运行，这将提供更多详细信息。再次，您可以将这些信息添加到数据集中。

![Literal AI 运行概览。图片由作者提供](img/39709921041e68d044602bd36e490481.png)

Literal AI 运行概览。图片由作者提供

### 代数

一个代数包含发送给大型语言模型（LLM）的输入及其完成。这提供了关键细节，包括用于完成的模型、令牌计数，以及如果已配置多个用户会话，请求完成的用户。

![Literal AI 代数概览。图片由作者提供](img/64d00d25ec073303a10612738b82434c.png)

Literal AI 代数概览。图片由作者提供

## Literal AI 中的提示评估

由于我们添加了 LangChain 集成，我们可以跟踪应用程序代码中创建和使用的每个提示的生成和线程。因此，每次链被用于用户查询时，都会在 Literal AI 仪表板上添加针对它的日志。这有助于查看哪些提示导致了特定的生成，并比较不同版本的性能。

![集成了可观察性功能的 Copilot 集成语义研究引擎应用程序。图片由作者提供](img/ddc1aeb5fdc8b6e2b77cdb8d9b6454a0.png)

集成了可观察性功能的 Copilot 集成语义研究引擎应用程序。图片由作者提供

## 结论

在本教程中，我展示了如何使用 LangChain、OpenAI 和 ChromaDB 的 RAG 功能创建一个语义研究论文引擎。此外，我还展示了如何为该引擎开发一个 Web 应用程序，集成了来自 Literal AI 的 Copilot 和可观察性功能。在现实世界的语言模型应用中，通常需要包含评估和可观察性来确保最佳性能。此外，Copilot 对于不同的软件应用来说可以是一个非常有用的功能，本教程可以作为了解如何为您的应用程序设置它的良好起点。

您可以从我的[GitHub](https://github.com/tahreemrasul/semantic_research_engine)上找到本教程的代码。如果您觉得这个教程有帮助，请考虑通过给它五十个赞来支持。您可以关注我，因为我会在分享关于 AI 空间中的工作演示、解释和有趣的项目时跟进。在[LinkedIn](https://www.linkedin.com/in/tahreem-r-20b7b8218/)和[X](https://twitter.com/tahreemrasul1)上打招呼！我在那里分享指南、代码片段和其他有用的内容。👋
