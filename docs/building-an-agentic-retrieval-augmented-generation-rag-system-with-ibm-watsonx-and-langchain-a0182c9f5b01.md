# 使用 IBM Watsonx 和 Langchain 构建代理检索增强生成（RAG）系统

> 原文：[`towardsdatascience.com/building-an-agentic-retrieval-augmented-generation-rag-system-with-ibm-watsonx-and-langchain-a0182c9f5b01`](https://towardsdatascience.com/building-an-agentic-retrieval-augmented-generation-rag-system-with-ibm-watsonx-and-langchain-a0182c9f5b01)

人工智能（AI）领域，特别是在生成式 AI 领域，最近取得了显著进展。大型语言模型（LLM）在这方面真正实现了变革。构建 LLM 应用的一种流行方法是将检索增强生成（RAG）与利用组织数据的生成能力相结合。代理是引入 LLM 应用中自主行为的一种流行且有用的方式。

**什么是代理 RAG？**

代理 RAG 代表了 AI 系统的高级进化，*其中自主代理利用 RAG 技术来增强其决策和响应能力*。与通常依赖于用户输入来触发动作的传统 RAG 模型不同，代理 RAG 系统采用了一种主动方法。这些代理自主寻找相关信息，分析它并使用它来生成响应或采取特定行动。代理配备了一套*工具*，并且可以根据给定问题*明智地选择和使用适当的工具*。

这种主动行为在许多用例中特别有价值，例如客户服务、研究协助和复杂问题解决场景。通过将 LLM 的生成能力与高级检索系统相结合，代理 RAG 提供了一种更有效的 AI 解决方案。

**使用代理的 RAG 的关键特性**

**1. 任务分解**：

代理可以将复杂任务分解为可管理的子任务，逐步处理检索和生成。这种方法增强了最终输出的连贯性和相关性。

**2. 上下文意识**：

RAG 代理在整个交互过程中保持上下文意识，确保检索到的信息与正在进行的对话或任务相一致。这导致更连贯和上下文适当的响应。

**3. 灵活的检索策略**：

代理可以根据上下文调整其检索策略，例如在密集检索和稀疏检索之间切换或采用混合方法。这种优化平衡了相关性和速度。

**4. 反馈循环**：

代理通常包含机制来使用用户反馈来改进未来的检索和生成，这对于需要持续学习和适应的应用至关重要。

**5. 多模态能力**：

高级 RAG 代理开始支持多模态能力，处理和生成各种媒体类型（文本、图像、视频）的内容。这种多功能性对于各种用例很有用。

**6. 可扩展性**：

代理架构使 RAG 系统能够高效扩展，在管理大规模检索的同时保持内容质量，使其适用于企业级应用。

**7.可解释性**：

一些 RAG 代理被设计为提供其决策的解释，尤其是在高风险应用中，这增强了系统输出的信任度和透明度。

这篇博客文章是一个入门教程，它指导用户通过使用 **Langchain** 和 **IBM Watsonx.ai**（用于嵌入和生成能力）以及通过 **IBM Watsonx.data** 提供的 **Milvus** 向量数据库服务（用于存储向量化的知识块）来构建一个代理 RAG 系统。为此教程，我们创建了一个 ReAct 代理。

**步骤 1：包安装**

让我们先安装必要的 Python 包。这些包括 Langchain、IBM Watson 集成、milvus 集成包和 BeautifulSoup4 用于网络抓取。

```py
%pip install langchain
%pip install langchain_ibm
%pip install BeautifulSoup4
%pip install langchain_community
%pip install langgraph
%pip install pymilvus
%pip install langchain_milvus
```

**步骤 2：导入**

接下来，我们导入所需的库以设置环境和配置我们的 LLM。

```py
import bs4
from Langchain.tools.retriever import create_retriever_tool
from Langchain_community.document_loaders import WebBaseLoader
from Langchain_core.chat_history import BaseChatMessageHistory
from Langchain_core.prompts import ChatPromptTemplate
from Langchain_text_splitters import CharacterTextSplitter
from pymilvus import MilvusClient, DataType
import os, re
```

在这里，我们正在导入用于网络抓取、聊天历史、文本拆分和向量存储（milvus）的模块。

**步骤 3：配置环境变量**

我们需要为 IBM Watsonx 设置环境变量，这些变量将用于访问由 Watsonx.ai 提供的 LLM。

```py
os.environ["WATSONX_APIKEY"] = "<Your_API_Key>"
os.environ["PROJECT_ID"] = "<Your_Project_ID>"
os.environ["GRPC_DNS_RESOLVER"] = "<Your_DNS_Resolver>"
```

请确保用您的实际凭据替换占位符值。

**步骤 4：初始化 Watsonx LLM**

在设置好环境后，我们使用特定参数初始化 IBM Watsonx LLM 以控制生成过程。在这里，我们使用 watsonx.ai 的 ***mistralai/mixtral-8x7b-instruct-v01*** 模型，并通过 ChatWatsonx 类。

```py
from Langchain_ibm import ChatWatsonx

llm = ChatWatsonx(
    model_id="mistralai/mixtral-8x7b-instruct-v01",
    url="https://us-south.ml.cloud.ibm.com",
    project_id=os.getenv("PROJECT_ID"),
    params={
            "decoding_method": "sample",
            "max_new_tokens": 5879,
            "min_new_tokens": 2,
            "temperature": 0,
            "top_k": 50,
            "top_p": 1,
        }
)
```

此配置设置了 LLM 以进行文本生成。我们可以在[这里](https://ibm.github.io/watson-machine-learning-sdk/model.html)调整推理参数以生成所需的响应。有关模型推理参数及其允许值的信息，请参阅此处。

**步骤 5：加载和拆分文档**

我们从网页加载文档并将它们拆分成块以方便高效检索。生成的块存储在我们已配置的 milvus 实例中。

```py
loader = WebBaseLoader(
    web_paths=("https://lilianweng.github.io/posts/2023-06-23-agent/",),
    bs_kwargs=dict(
        parse_only=bs4.SoupStrainer(
            class_=("post-content", "post-title", "post-header")
        )
    ),
)
docs = loader.load()
text_splitter = CharacterTextSplitter(chunk_size=1500, chunk_overlap=200)
splits = text_splitter.split_documents(docs)
```

此代码从指定的网页抓取内容，然后将内容拆分成更小的段，这些段将随后被索引以供检索。

**免责声明**：我们已经确认该网站允许抓取，但在抓取之前始终要检查网站权限是很重要的。网站可能会更新其政策，因此请确保您的行为符合其使用条款和相关规定。

**步骤 6：设置检索器**

我们建立与 Milvus 的连接以存储文档嵌入并启用快速检索。

```py
from AdpativeClient import InMemoryMilvusStrategy, RemoteMilvusStrategy, BasicRAGHandler

def adapt(number_of_files=0, total_file_size=0, data_size_in_kbs=0.0):
    strategy = InMemoryMilvusStrategy()
    if(number_of_files > 10 or total_file_size > 10 or data_size_in_kbs > 0.25):
        strategy = RemoteMilvusStrategy()
    client = strategy.connect()
    return client

client = adapt(total_size_kb)
handler = BasicRAGHandler(client)
retriever = handler.create_index(splits)
```

此功能根据数据的大小决定是否使用内存中或远程 Milvus 实例，以确保可扩展性和效率。

BasicRAGHandler 类在高级别上涵盖了以下功能：

· 使用通过 IBM Watsonx.data 提供的 Milvus 向量数据库初始化处理程序，允许与 Milvus 进行交互。

· 在 Milvus 中生成文档嵌入，定义模式，并创建索引以实现高效检索。

· 将文档、它们的嵌入和元数据插入到 Milvus 的一个集合中。

**步骤 7：定义工具**

在设置检索系统后，我们现在将检索器定义为一种工具。这个工具将被 LLM 用于执行基于上下文的信息检索。

```py
tool = create_retriever_tool(
    retriever,
    "blog_post_retriever",
    "Searches and returns excerpts from the Autonomous Agents blog post.",
)
tools = [tool]
```

**步骤 8：生成响应**

最后，我们现在可以生成对用户查询的响应，利用检索到的内容。

```py
from langgraph.prebuilt import create_react_agent
from Langchain_core.messages import HumanMessage

agent_executor = create_react_agent(llm, tools)

response = agent_executor.invoke({"messages": [HumanMessage(content="What is ReAct?")]})
raw_content = response["messages"][1].content
```

在本教程（[代码链接](https://github.com/LakshmiN5/RAG-watsonx/tree/main)）中，我们展示了如何使用 Langchain 和 IBM Watsonx 构建一个示例 Agentic RAG 系统。Agentic RAG 系统标志着人工智能领域的一项重大进步，它将大型语言模型（LLM）的生成能力与复杂检索技术的精确性相结合。它们能够自主提供上下文相关且准确的信息，这使得它们在各个领域变得越来越有价值。

随着对更智能和交互式人工智能解决方案的需求不断上升，掌握将 LLM 与检索工具集成的技能将变得至关重要。这种方法不仅提高了人工智能响应的准确性，还创造了一种更动态和以用户为中心的交互，为下一代人工智能应用铺平了道路。

**注意：** ***此内容与 IBM 无关，也未获得 IBM 的认可。这不是官方的 IBM 文档。这是一个出于个人兴趣而进行的个人项目，信息共享是为了造福社区。***
