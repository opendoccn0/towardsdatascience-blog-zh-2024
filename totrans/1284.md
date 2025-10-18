# 为什么高级 RAG 方法对 AI 的未来至关重要？

> 原文：[`towardsdatascience.com/why-are-advanced-rag-methods-crucial-for-the-future-of-ai-462e0dc5a208`](https://towardsdatascience.com/why-are-advanced-rag-methods-crucial-for-the-future-of-ai-462e0dc5a208)

目前在 MongoDB 担任解决方案架构师，我受到与同事[Fabian Valle](https://www.linkedin.com/in/fabian-valle-24b22b149/)、[Brian Leonard](https://www.linkedin.com/in/wbrianleonard/)、[Gabriel Paranthoen](https://www.linkedin.com/in/gabriel-paranthoen-0355047a/overlay/about-this-profile/)、[Benjamin Flast](https://www.linkedin.com/in/benjamin-flast/)和[Henry Weller](https://www.linkedin.com/in/henryweller/)的深入对话的启发，撰写了这篇文章。

免费链接[在此](https://medium.com/towards-data-science/why-are-advanced-rag-methods-crucial-for-the-future-of-ai-462e0dc5a208?sk=2d433d33dc5e3f56cf2e9e88a03e92db) => 请帮助点赞此[LinkedIn 帖子](https://www.linkedin.com/posts/hanheloiryan_why-are-advanced-rag-methods-crucial-for-activity-7149839096859828224-SAbm?utm_source=share&utm_medium=member_desktop).

## 简介

检索增强生成（RAG）代表了生成 AI 领域的一项重大进步，它将高效的数据检索与大型语言模型的力量相结合。

在其核心，RAG 通过**采用向量搜索**来挖掘相关和现有数据，**将检索到的信息与用户的查询相结合**，然后通过像 ChatGPT 这样的**大型语言模型**进行处理。

这种 RAG 方法确保生成的响应不仅精确，而且反映当前信息，大大减少了输出中的不准确或“幻觉”。

然而，随着 AI 应用领域的扩展，对 RAG 的需求变得更加复杂和多样化。尽管基本 RAG 框架稳健，但可能已不足以满足不同行业和不断发展的用例的细微需求。**这正是高级 RAG 技术发挥作用的地方。**这些增强方法针对特定挑战进行定制，提供更精确、更灵活和更高效的信息处理。

## 理解 RAG 技术

### 基本 RAG 的本质

检索增强生成（RAG）将数据管理与智能查询相结合，以增强 AI 的响应准确性。

+   **数据准备：**它从用户上传数据开始，然后数据被‘分块’并存储与嵌入中，为检索建立基础。

+   **检索：**一旦提出问题，系统就会采用向量搜索技术来挖掘存储的数据，精确地定位相关信息。

+   **LLM 查询**：检索到的信息随后用于为语言模型（LLM）提供上下文，通过将上下文与问题融合来准备最终提示。结果是基于提供的丰富、上下文化的数据生成的答案，展示了 RAG 产生可靠、信息丰富回答的能力。

整个过程，如本图所示，强调了 RAG 对可靠数据处理和上下文感知答案生成的重视，这对于高级人工智能应用至关重要。

![基本 RAG 架构](img/4c125072449b7349224f474b9f3bc170.png)

基本 RAG 架构

如果你想了解更多关于基本 RAG 的信息，可以参考我的上一篇文章。

> [**从零到英雄：使用 MongoDB 和 Langchain 构建 AI 生成式聊天机器人**](https://ai.gopubby.com/from-zero-to-hero-building-a-generative-ai-chatbot-with-mongodb-and-langchain-83ce4947cad1)

随着人工智能技术的进步，RAG 的能力也得到了提升。先进的 RAG 技术已经出现，推动了这些模型所能达到的界限。这些进步不仅关乎更好的检索或更流畅的生成，还包括一系列改进，包括对上下文的增强理解、更复杂的细微查询处理，以及无缝集成多种数据源的能力。

## 技术一：自查询检索

自查询检索是人工智能驱动数据库系统中的尖端技术，通过自然语言理解增强数据查询。例如，如果你有一个产品目录数据集，你想搜索“一件黑色皮短裙，价格低于 20 美元”。你不仅想要对产品描述进行语义搜索，还可以利用对产品子类别和价格的过滤。

![基本 RAG 架构](img/7cecf292235cf189c8c8b6a496de58d1.png)![](img/6f1605f4f240100632b151c18879e5f4.png)

1.  **自然语言查询处理**：该过程从大型语言模型（LLM）解释用户的自然语言查询开始，提取意图和上下文。

1.  **元数据字段信息**：为了实现这一点，在文档中提供关于元数据字段的信息至关重要。这些元数据定义了数据的结构和属性，指导了有效查询和过滤器的构建，确保了准确和相关的搜索结果。

1.  **查询构建**：接下来，LLM 构建一个结构化查询，结合了向量搜索的语义元素和元数据过滤器的精确性。

1.  **执行查询**：这个结构化查询应用于 MongoDB 的向量搜索，对语义相似性和元数据相关性进行结果过滤。

通过从自然语言构建结构化查询，自查询检索确保了数据获取的效率和精确性，因为它可以同时考虑语义元素和元数据。

```py
import openai
import pymongo
from bson.json_util import dumps

# OpenAI API key setup
openai.api_key = 'your-api-key'

# Connect to MongoDB
client = pymongo.MongoClient('mongodb://localhost:27017/')
db = client['your_database']
collection = db['your_collection']

# Function to use GPT-3.5 for interpreting natural language query and outputting a structured query
def interpret_query_with_gpt(query):
    response = openai.Completion.create(
        model="gpt-3.5-turbo",
        prompt=f"Translate the following natural language query into a MongoDB vector search query:nn'{query}'",
        max_tokens=300
    )
    return response.choices[0].message.content

# Function to execute MongoDB vector search query
def execute_query(query):
    structured_query = eval(query)  # Caution: Use eval carefully
    results = collection.aggregate([structured_query])
    return dumps(list(results), indent=4)

# Example usage
natural_language_query = "Find documents related to AI advancements"
structured_query = interpret_query_with_gpt(natural_language_query)
results = execute_query(structured_query)
print(results)
```

## 技术二：高级 RAG 中的父子关系（又称自动合并）

在高级 RAG 系统中，父子关系概念将数据检索提升到新的水平。这种方法涉及将大型文档分割成更小、更易于管理的部分——父文档及其相应的子文档。

1.  **父子文档动态**：大型文档被分解为父文档和子文档。父文档提供更广泛的上下文，而子文档提供具体细节。

1.  **向量化以提高精度**：每个子文档都被向量化，创建一个独特的数字档案，有助于精确的数据检索。

1.  **查询处理和上下文响应**：当接收到查询时，它会与这些向量化的子文档进行匹配。系统不仅检索最相关的子文档，还会引入父文档以提供额外的上下文。这种方法确保响应不仅精确，而且富含上下文信息。

1.  **增强型大型语言模型集成**：然后，将子文档和父文档的详细信息输入到大型语言模型（LLM），如 ChatGPT，以生成既准确又具有上下文意识的响应。

1.  **在 MongoDB 中的实现**：利用 MongoDB 的向量搜索，这种技术提供了一种导航大型数据集的精细方法，确保快速且富含上下文的响应。

这种技术通过提供更细腻和上下文丰富的数据检索方法来解决基础 RAG 的局限性，这对于理解更广泛上下文是关键复杂查询至关重要。

![](img/ddc5582e0294e1080e4584f7d60d6f11.png)

```py
from langchain.document_loaders import PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
# Initialize the text splitters for parent and child documents
parent_splitter = RecursiveCharacterTextSplitter(chunk_size=2000)
child_splitter = RecursiveCharacterTextSplitter(chunk_size=200)
# Function to process PDF document and split it into chunks
def process_pdf(file):
    loader = PyPDFLoader(file.name)
    docs = loader.load()
    parent_docs = parent_splitter.split_documents(docs)

    # Process parent documents
    for parent_doc in parent_docs:
        parent_doc_content = parent_doc.page_content.replace('n', ' ')
        parent_id = collection.insert_one({
            'document_type': 'parent',
            'content': parent_doc_content
        }).inserted_id

        # Process child documents
        child_docs = child_splitter.split_documents([parent_doc])
        for child_doc in child_docs:
            child_doc_content = child_doc.page_content.replace('n', ' ')
            child_embedding = embeddings.embed_documents([child_doc_content])[0]
            collection.insert_one({
                'document_type': 'child',
                'content': child_doc_content,
                'embedding': child_embedding,
                'parent_ref': parent_id
            })
    return "PDF processing complete"

# Function to embed a query and perform a vector search
def query_and_display(query):
    query_embedding = embeddings.embed_documents([query])[0]

    # Retrieve relevant child documents based on query
    child_docs = collection.aggregate([{
        "$vectorSearch": {
            "index": "vector_index",
            "path": "embedding",
            "queryVector": query_embedding,
            "numCandidates": 10
        }
    }])

    # Fetch corresponding parent documents for additional context
    parent_docs = [collection.find_one({"_id": doc['parent_ref']}) for doc in child_docs]
    return parent_docs, child_docs
from langchain.llms import OpenAI
# Initialize the OpenAI client
openai_client = OpenAI(api_key=OPENAI_API_KEY)

# Function to generate a response from the LLM
def generate_response(query, parent_docs, child_docs):
    response_content = " ".join([doc['content'] for doc in parent_docs if doc])
    chat_completion = openai_client.chat.completions.create(
        messages=[{"role": "user", "content": query}],
        model="gpt-3.5-turbo"
    )
    return chat_completion.choices[0].message.content
```

对于完整的代码片段，您可以参考我之前的文章：

> [**告别基础 RAG：拥抱 MongoDB 向量搜索的高级检索**](https://ai.gopubby.com/byebye-basic-rag-embracing-advanced-retrieval-with-mongodb-vector-search-47b550be2c59)

## 技巧 3：交互式 RAG – 问答

由 [Fabian Valle](https://www.linkedin.com/in/fabian-valle-24b22b149/) 开发，MongoDB 销售创新项目负责人，交互式 RAG 代表了 AI 驱动搜索能力的最前沿。这种技术通过允许用户实时主动影响检索过程，增强了传统 RAG，从而实现更定制化和精确的信息发现。

![图表由作者绘制](img/8f52739163eb263dcb22a192e2bf78d3.png)

图表由作者绘制

1.  **动态检索策略**：用户可以实时调整检索参数，例如块大小或来源数量，以优化特定查询的结果。

1.  **增强交互性的函数调用**：函数调用 API 的集成允许 RAG 系统与外部数据源和服务交互，提供最新和相关的信息。

1.  **交互式问答功能：** 此功能使用户能够用自然语言提问，系统随后使用向量搜索处理这些问题，以找到最相关的信息，随后由 GPT-3.5 或 GPT-4 这样的语言模型生成有见地的回答。

1.  **持续学习：** 交互式 RAG 系统从每次交互中学习，随着时间的推移不断改进其知识库，这确保了后续的回答更加准确和具有上下文。

第三种技巧展示了高级 RAG 方法对于未来 AI 应用的重要性，它提供了一种动态、自适应且以用户为中心的信息检索和处理方法。你可以在 Fabian 的博客中找到详细的代码片段。

> [**使用 MongoDB Atlas + 函数调用 API 实现交互式 RAG | MongoDB**](https://www.mongodb.com/developer/products/atlas/interactive-rag-mongodb-atlas-function-calling-api/)

## 技巧 4：高级 RAG 中的上下文压缩

上下文压缩解决了从充满无关文本的文档中检索相关信息的挑战。它通过根据查询上下文压缩文档来适应查询的不确定性，确保只有相关信息通过语言模型，这提高了回答质量并降低了成本。

1.  **上下文压缩机制：** 此方法通过根据查询的上下文压缩检索到的文档来优化检索过程，这意味着它只返回与用户请求最相关的信息。

1.  **高效数据处理：** 通过上下文压缩文档，系统最小化了语言模型的负载，从而实现更快且成本效益更高的操作。

1.  **使用文档压缩器实现：** 使用基础检索器和文档压缩器，如 Longchain 的 LLMChainExtractor，系统会过滤初始文档，根据其与查询的相关性缩短内容或完全删除文档。

1.  **增强查询相关性：** 结果是一组包含高度相关信息的压缩文档，语言模型可以使用这些文档生成精确的回答，而无需筛选无关内容。

这种方法，如 MongoDB 的首席解决方案架构师 Brian Leonard 的工作中所强调，展示了 Langchain Python 代码在创建高效和专注的 AI 检索系统中的实用性。关于上下文压缩的深入探讨，Leonard 的博客提供了有价值的见解和示例。

> [**使用 LangChain 和 MongoDB 轻松实现语义搜索 | MongoDB**](https://www.mongodb.com/developer/languages/python/semantic-search-made-easy-langchain-mongodb/)

## 结论

在总结中，我们探讨了高级 RAG 方法的领域，探讨了它们在 AI 革命中的关键作用。像自我查询检索、父子关系、交互式 RAG 和上下文压缩等技术，展示了当我们结合类似人类的理解和机器的精确度时，可能的艺术。在 AI 思想领袖的指导下和他们在实践中开创的应用，我们站在了一个未来的前沿，在这个未来中，AI 不仅仅回答我们的问题——它理解它们，包括上下文。这就是高级 RAG 引导我们走向一个更直观、响应更迅速、更准确的 AI 的未来。

* * *

## 在你离开之前！🦸🏻 ‍♀️

如果你喜欢我的故事，并想支持我：

1.  如果你认为这篇文章有价值，并希望表示支持，**[请点赞这篇 LinkedIn 帖子](https://www.linkedin.com/posts/hanheloiryan_why-are-advanced-rag-methods-crucial-for-activity-7149839096859828224-SAbm?utm_source=share&utm_medium=member_desktop)**。你还可以在 LinkedIn 帖子中找到免费友链。**你的参与将帮助扩大这篇文章的影响力，你的支持是我极大的动力。✍🏻 🦾❤️ 🔭

1.  关注我的[Medium](https://medium.com/@han.heloir)、[LinkedIn](https://www.linkedin.com/in/hanheloiryan/)并[订阅](https://medium.com/@han.heloir/about)以获取我的最新文章🫶

1.  为我的文章鼓掌 50 次，这真的会对我有很大帮助。👏

## 如果你对这个主题感兴趣，还有更多文章可以阅读。

> [**多模态 AI 是零售的未来吗？**](https://levelup.gitconnected.com/is-multi-modal-ai-the-future-of-retail-23477c06a399)
> 
> [**Gen AI 项目背后的故事：全面分析 LLM 技术成本**](https://medium.com/predict/behind-gen-ai-project-a-comprehensive-llm-technologies-costs-analysis-a45f581513b6)
> 
> [**从零到英雄：使用 MongoDB 和 Langchain 构建生成式 AI 聊天机器人**](https://ai.gopubby.com/from-zero-to-hero-building-a-generative-ai-chatbot-with-mongodb-and-langchain-83ce4947cad1)
> 
> [**AutoGen 和 MongoDB 魔法：你的企业级检索代理入门指南**](https://medium.com/predict/autogen-and-mongodb-magic-your-beginner-guide-to-setup-an-enterprise-level-retrieval-agent-8155785e1354)
> 
> [**MongoDB 和 Langchain 魔法：你的生成式 AI 应用入门指南**](https://medium.com/artificial-corner/mongodb-and-langchain-magic-your-beginners-guide-to-setting-up-a-generative-ai-app-with-your-own-d1f90027d116)
