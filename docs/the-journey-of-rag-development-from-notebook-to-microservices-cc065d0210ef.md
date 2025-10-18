# RAG 开发之旅：从笔记本到微服务

> 原文：[`towardsdatascience.com/the-journey-of-rag-development-from-notebook-to-microservices-cc065d0210ef`](https://towardsdatascience.com/the-journey-of-rag-development-from-notebook-to-microservices-cc065d0210ef)

![由作者使用 DALL-E 3 生成的图像](img/af0d09b541bfd79f1735d4db9600e941.png)

由作者使用 DALL-E 3 生成的图像

在探索企业 RAG 的过程中，本文探讨了如何从在 Colab 笔记本中开发的 RAG 管道 POC 中构建 RAG 微服务。我们采取以下方法：

+   使用 LlamaIndex 的 `create-llama` 命令行工具生成样板 RAG 微服务。

+   开发两个微服务：`ingestion-service` 和 `inference-service` 以覆盖 RAG 的两个主要阶段。

+   将 Colab 笔记本中的代码逻辑转换为微服务。

+   将 Milvus 向量数据库集成到我们的新微服务中。

+   将 NeMo Guardrails 添加到 `inference-service` 以添加对用户输入、LLM 输出、主题审查和与 LlamaIndex 集成的自定义操作的防护措施。

## 笔记本

由于其易用性、可访问性和免费使用，Colab 笔记本是快速原型设计的完美选择。

例如，[这个 Colab 笔记本](https://colab.research.google.com/drive/1EvyAIflOtyAwNbtghNv0i2asSHuPV-VN?usp=sharing)演示了如何在 RAG 管道中使用元数据替换 + 节点句子窗口，这作为 [NVIDIA AI Enterprise 用户指南](https://docs.nvidia.com/ai-enterprise/latest/pdf/nvidia-ai-enterprise-user-guide.pdf) 的聊天机器人。

`SentenceWindowNodeParser` 是一个工具，可以用来创建考虑周围单词和句子的句子表示。它将文档分解成单个句子，并捕获周围的句子，构建一个更丰富的画面。现在，想象一下需要翻译或总结这个丰富段落。进入 `MetadataReplacementNodePostProcessor`。它仔细地将孤立句子替换为它们的周围上下文，创建一个更平滑、更全面的理解。这种方法对于大型文档特别有用，因为在这些文档中掌握细微差别至关重要。

由于我们知道重排器有助于提高检索准确性，我们添加了 `CohereRerank` 作为节点后处理器之一。

我们的 POC 已经完成，我们准备继续我们生产 RAG 之旅的下一步。

## 两个微服务

遵循一些关键的微服务设计原则，如单一职责、松散耦合和关注点分离，我们将从我们的一个笔记本中创建两个微服务：

+   `ingestion-service`：处理数据加载、索引和将嵌入存储到向量数据库中。

+   `inference-service`：处理检索和生成。

一个 RAG 应用是一个多阶段管道。我们将我们的 RAG 管道根据其独特的功能划分为两个独立的微服务。从高层次来看，`ingestion-service` 主要负责数据加载、索引并将嵌入写入向量数据库。另一方面，`inference-service` 主要关注 RAG 管道的检索和生成方面。这两个主要阶段的可扩展性、可用性、可维护性和弹性各不相同，因此将 RAG 管道分割成两个不同的微服务是一个优选方案。

![图片改编自 LlamaIndex 关于 RAG 概念的文档](img/a1ce1e51b19f51b92a63eabc474bfa70.png)

图片改编自[LlamaIndex 关于 RAG 概念的文档](https://docs.llamaindex.ai/en/stable/getting_started/concepts.html)

根据您的用例，如果是一个小型简单的 RAG，拥有独立的 `ingestion-service` 的开销可能会超过其带来的好处；让一个微服务处理两个主要阶段：摄取和推理，是完全可行的。

然而，如果您预计您的 RAG 管道会有大量数据或查询，数据摄取和索引可能会非常计算密集。将这些摄取任务分割到单独的 `ingestion-service` 中可以提高 `inference-service` 的性能。因此，拥有两个微服务可以帮助您的 RAG 管道高效扩展。

在本文中，我们将实现 `ingestion-service` 和 `inference-service`。

现在，让我们深入了解开发我们新微服务细节。

## 命令行工具，`create-llama`

`create-llama` 是一个命令行工具，用于生成 LlamaIndex 应用。由 [Marcus Schiesser](https://www.linkedin.com/in/marcusschiesser/) 制作，`create-llama` 是创建 RAG 微服务的样板代码的便捷方式。只需运行以下命令即可开始构建您的应用：

```py
npx create-llama
```

您将收到一系列问题提示，以帮助指导您的 RAG 微服务创建。以下是我创建我们的 `inference-service` 微服务的示例。

![](img/1297330c9ac9ed12fc06236c3763b14b.png)

如 `create-llama` 提示的回答所示，我们为我们的 `inference-service` 选择以下技术栈：

+   **后端使用 FastAPI**：FastAPI 是一个现代的 Web 框架，用于创建提供高性能、自动验证、交互式文档、支持异步操作和依赖注入的 Python API。FastAPI 以其易用性、速度和简化开发的功能而闻名。

+   **前端使用 NextJS**：NextJS 是一个基于 React 的开源框架，专门设计用于构建快速、高性能且对搜索引擎优化友好的 Web 应用程序。它通过提供一系列工具和约定来简化 React 开发，以处理常见的任务，如路由、数据获取、渲染、图像优化等。

同样，我们使用 `create-llama` 来启动我们的 `ingestion-service`：

![图片](img/d2907b50ae6b6c75bcb48811a157f72d.png)

一旦 `create-llama` 完成，我们新 RAG 微服务的壳就准备好了。下面是 `inference-service` 的示例文件结构截图。

![图片](img/bee347cc8744a90a9e2808d3f471c5b8.png)

使用 FastAPI，你可以在网上找到许多建议的项目结构，这些结构比标准更多。我喜欢 `create-llama` 生成的结构；让我们保持这个文件结构。

现在，让我们进一步探索我们的 RAG 微服务开发。

## Milvus 作为向量数据库

在笔记本中的 POC 测试中，我们没有使用任何向量数据库，因为我们已经成功运行了使用元数据替换 + 节点句子窗口和 Cohere 重新排序；我们没有必要强制要求使用向量数据库来管理嵌入以进行简单的 POC。然而，在微服务中，我们希望通过引入向量数据库来正确管理嵌入。我们选择了 Milvus。

为什么选择 Milvus？

[Milvus](https://github.com/milvus-io/milvus) 是一个开源的云原生向量数据库，专为大规模相似性搜索应用设计。它因其令人印象深刻的特性和功能而越来越受欢迎，包括可扩展性、高性能、灵活的数据处理和成本效益。

此外，Milvus 通过其 GPU 启用版本来提供 GPU 加速。这意味着你可以利用 GPU 的处理能力来实现显著的性能提升，尤其是在：

+   **搜索：** GPU 加速可以显著加快相似性搜索查询的速度，尤其是在处理大规模数据集和高维向量时。

+   **索引构建：** 使用 GPU 可以加速索引的构建（如 HNSW、IVFFL），从而减少准备数据以进行高效搜索所需的时间。

总体而言，Milvus 中的 GPU 加速对于处理大规模工作负载和需求较高的搜索应用非常有价值。

在 Zilliz Cloud（[Zilliz Cloud](https://cloud.zilliz.com/signup?utm_source=google&utm_medium=cpc&utm_campaign=Brand_Zilliz_Search&utm_content=Zilliz_Cloud_SKAG&utm_term=zilliz%20cloud&utm_campaign=Brand_Zilliz_Search&utm_source=adwords&utm_medium=ppc&hsa_acc=3636806625&hsa_cam=20126268396&hsa_grp=149842899315&hsa_ad=658536737960&hsa_src=g&hsa_tgt=kwd-1798686554316&hsa_kw=zilliz%20cloud&hsa_mt=e&hsa_net=adwords&hsa_ver=3&gclid=CjwKCAiAlcyuBhBnEiwAOGZ2S2fQ9cOFI8n4B-n0eJ5CNERYgk2KHvV3PbNgM-RM9xZ5OjQ_qK8JIBoCx78QAvD_BwE)）上实验 Milvus 是最简单的方法，这是一个完全托管的 Milvus 版本。遵循其 [快速入门指南](https://docs.zilliz.com/docs/quick-start) 来启动 Milvus 集群并为我们的微服务创建一个新的集合 `ai_enterprise`。

`ingestion-service` 和 `inference-service` 都需要访问 Milvus – 一个用于写入，另一个用于读取。

我们将 Milvus 连接详情存储在 `backend` 目录下的 `.env` 文件中。现在，我们的 `.env` 文件看起来如下所示。请根据您 RAG 管道的配置自由修改值：

```py
# OpenAI
MODEL=gpt-3.5-turbo-0125
OPENAI_API_KEY=sk-###

# Milvus
MILVUS_API_KEY=###
MILVUS_URI="https://###.api.gcp-us-west1.zillizcloud.com"
MILVUS_COLLECTION="ai_enterprise"
MILVUS_DIMENSION=1536

# Cohere
COHERE_API_KEY=###
```

### ingestion-service

从 `ingestion-service` 端，我们将利用 `create-llama` 模板附带的一个关键文件，`generate.py`。让我们向其中添加 Milvus 写入逻辑：

+   `generate.py`：此文件在 `./data` 目录中生成我们的 PDF 文档的嵌入，并将它们保存到 Milvus 集合中。请参阅下面的代码片段以了解 `generate_datasource` 函数。

```py
def generate_datasource():

    try:
        milvus_uri = os.getenv("MILVUS_URI")
        milvus_api_key = os.getenv("MILVUS_API_KEY")
        milvus_collection = os.getenv("MILVUS_COLLECTION")
        milvus_dimension = int(os.getenv("MILVUS_DIMENSION"))

        if not all([milvus_uri, milvus_api_key, milvus_collection, milvus_dimension]):
            raise ValueError("Missing required environment variables.")

        # Create MilvusVectorStore 
        vector_store = MilvusVectorStore(
            uri=milvus_uri,
            token=milvus_api_key,
            collection_name=milvus_collection,
            dim=milvus_dimension, # mandatory for new collection creation
            overwrite=True, # mandatory for new collection creation 
        )

        # Create StorageContext 
        storage_context = StorageContext.from_defaults(vector_store=vector_store)

        # create the sentence window node parser
        node_parser = SentenceWindowNodeParser.from_defaults(
            window_size=3,
            window_metadata_key="window",
            original_text_metadata_key="original_text",
        )

        documents = SimpleDirectoryReader("data").load_data()
        nodes = node_parser.get_nodes_from_documents(documents)
        index = VectorStoreIndex(nodes, storage_context=storage_context, embed_model=embed_model)

    except (KeyError, ValueError) as e:
        raise ValueError(f"Invalid environment variables: {e}")
    except ConnectionError as e:
        raise ConnectionError(f"Failed to connect to Milvus: {e}")
```

### inference-service

从 `inference-service` 端，我们将利用 `create-llama` 模板附带的另一关键文件，`index.py`。让我们向其中添加 Milvus 读取逻辑：

+   `index.py`：当需要定义索引和查询引擎时，会调用此文件。它加载由 `ingestion-service` 创建的现有 Milvus 集合，创建索引，并定义查询引擎。

```py
load_dotenv()

def get_index_and_query_engine():

    model = os.getenv("MODEL", "gpt-3.5-turbo")
    llm=OpenAI(model=model)

    cohere_api_key = os.environ["COHERE_API_KEY"]
    cohere_rerank = CohereRerank(api_key=cohere_api_key, top_n=2) # return top 2 nodes from reranker

    try:
        milvus_uri = os.getenv("MILVUS_URI")
        milvus_api_key = os.getenv("MILVUS_API_KEY")
        milvus_collection = os.getenv("MILVUS_COLLECTION")
        milvus_dim = os.getenv("MILVUS_DIMENSION")

        if not all([milvus_uri, milvus_api_key, milvus_collection]):
            raise ValueError("Missing required environment variables.")

        # load the existing collection
        vector_store = MilvusVectorStore(
            uri=milvus_uri,
            token=milvus_api_key,
            collection_name=milvus_collection,
            dim=milvus_dim,
            overwrite=False,
        )

        index = VectorStoreIndex.from_vector_store(vector_store)

        query_engine = index.as_query_engine(
            similarity_top_k=2,
            llm=llm,
            # the target key defaults to `window` to match the node_parser's default
            node_postprocessors=[
                MetadataReplacementPostProcessor(target_metadata_key="window"),
                cohere_rerank
            ],
        )

    except (KeyError, ValueError) as e:
        raise ValueError(f"Invalid environment variables: {e}")
    except ConnectionError as e:
        raise ConnectionError(f"Failed to connect to Milvus: {e}")

    return query_engine
```

一旦实现了向量数据库，让我们将 NeMo Guardrails 添加到我们的 `inference-service` 中，因为这个微服务与最终用户接口，我们需要确保守卫在输入/输出/主题审查方面配置正确。

## NeMo Guardrails

在我们上一篇文章中，我们探讨了将 NeMo Guardrails 添加到 RAG 管道的实现细节，[NeMo Guardrails，终极开源 LLM 安全工具包](https://medium.com/towards-data-science/nemo-guardrails-the-ultimate-open-source-llm-security-toolkit-0a34648713ef?sk=836ead39623dab0015420de2740eccc2)。现在让我们尝试在我们的新 `inference-service` 中实现它。

我们复制了包含四个守卫配置文件的 `config` 目录，这些文件来自我们上一篇文章的 [GitHub 仓库](https://github.com/wenqiglantz/nemo-guardrails-llamaindex-rag/tree/main/config)，并将其添加到 `inference-service` 的 `backend/app` 目录下。我们需要更改的唯一文件是 `actions.py`，在那里我们定义了一个自定义操作以将 LlamaIndex 与 NeMo Guardrails 集成。

```py
from typing import Optional
from nemoguardrails.actions import action
from llama_index.core.base.base_query_engine import BaseQueryEngine
from llama_index.core.base.response.schema import StreamingResponse
from app.engine.index import get_index_and_query_engine

# Global variable to cache the query_engine
query_engine_cache = None

def init():
    global query_engine_cache  # Declare to use the global variable
    # Check if the query_engine is already initialized
    if query_engine_cache is not None:
        print('Using cached query engine')
        return query_engine_cache

    query_engine_cache = get_index_and_query_engine()

    return query_engine_cache

def get_query_response(query_engine: BaseQueryEngine, query: str) -> str:
    """
    Function to query based on the query_engine and query string passed in.
    """
    response = query_engine.query(query)
    if isinstance(response, StreamingResponse):
        typed_response = response.get_response()
    else:
        typed_response = response
    response_str = typed_response.response
    if response_str is None:
        return ""
    return response_str

@action(is_system_action=True)
async def user_query(context: Optional[dict] = None):
    """
    Function to invoke the query_engine to query user message.
    """
    user_message = context.get("user_message")
    print('user_message is ', user_message)
    query_engine = init()
    return get_query_response(query_engine, user_message)
```

如您所见，主调用了 `index.py` 中的 `get_index_and_query_engine` 函数来获取执行用户查询的索引和查询引擎。

`config` 目录下的其他三个文件，`config.yml`、`prompts.yml` 和 `bot_flows.co` 保持不变，因为这是与上一篇文章相同的 AI 企业聊天机器人，流程和提示保持不变。

现在所有主要组件都已就绪，让我们将它们连接起来，并通过 FastAPI 暴露端点。

## 定义 FastAPI 应用和路由器

对于 `inference-service`，在 `backend` 目录下的 `main.py` 类中，我们定义了 FastAPI `app`，并在应用程序上包含 `chat_router`，使其端点可通过 `/api/chat` 路径前缀访问。路由器将相关的 API 端点分组在一起。在我们的情况下，我们只定义了一个路由器，`chat_router`。

```py
app = FastAPI()

app.include_router(chat_router, prefix="/api/chat")
```

在`chat.py`类中，我们在`chat_router`上定义了一个`POST`端点。它接收包含用户查询的`data`。关键逻辑在于`RailsConfig`的构建和通过传递`config`定义`LLMRails`。我们调用其`generate_async`函数来进行问答。

```py
from typing import List
from fastapi import APIRouter, HTTPException, status
from llama_index.core.llms import MessageRole
from pydantic import BaseModel
from nemoguardrails import LLMRails, RailsConfig

chat_router = r = APIRouter()

class _Message(BaseModel):
    role: MessageRole
    content: str

class _ChatData(BaseModel):
    messages: List[_Message]

@r.post("")
async def chat(data: _ChatData):
    # check preconditions and get last message
    if len(data.messages) == 0:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="No messages provided",
        )
    lastMessage = data.messages.pop()
    if lastMessage.role != MessageRole.USER:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Last message must be from user",
        )

    # Load a guardrails configuration from the specified path.
    config = RailsConfig.from_path("./app/config")
    rails = LLMRails(config)

    # call generate_async
    response = await rails.generate_async(prompt=lastMessage.content)

    return response
```

对于`ingestion-service`，我们有两种触发数据摄取的方式：

+   调用`python app/engine/generate.py`。

+   通过导航到 API 的 swagger UI，即[`localhost:8000/docs`](http://localhost:8000/docs)，触发对端点`/api/ingestion`的 POST 调用。

请记住，这两个微服务处理的是一个相当简单的用例，它们仅作为入门级。请随意自定义和扩展这些微服务，以包含您的特定领域需求。

## 微服务启动

到目前为止，我们这两个微服务的草稿状况良好。让我们尝试启动它们，看看它们是否按预期工作。

### ingestion-service

我们运行以下命令以启动`ingestion-service`。

```py
python -m venv venv
.venvScriptsactivate # source venv/scripts/activate for mac
poetry install
poetry shell
python app/engine/generate.py
```

如果一切顺利，你应该会看到以下 Milvus 集合`ai_enterprise`通过 Zilliz Cloud 填充：

![](img/6168faa161a10ea5a527eb59e0be8dde.png)

我们的数据源文档已成功加载、索引，并将其嵌入持久化到`ai_enterprise` Milvus 集合中。

### inference-service

我们启动了`inference-service`的后端和前端以启动微服务：

```py
# backend
python -m venv venv
.venvScriptsactivate # source venv/scripts/activate for mac
cd backend
poetry install
poetry shell
python main.py
```

```py
# frontend
npm install
npm run dev
```

现在，让我们启动我们的聊天机器人 UI 并问几个问题：

![](img/d1802449e9d52bb1821ac8788c7cafe7.png)![](img/85cf062fa843f83c7c77618e433dc03d.png)

非常令人印象深刻！我对 NeMo Guardrails 的表现感到满意。

## 摘要

在本文中，我们探讨了从单个笔记本到两个微服务的 RAG 之旅。具体来说，我们涉及了以下主题：

+   `create-llama`命令行工具，用于启动新的微服务开发。

+   构建两个微服务，`ingestion-service`和`inference-service`，以涵盖 RAG 的两个主要阶段。

+   将 GPU 加速的 Milvus 向量数据库集成到我们新的微服务中。

+   将 NeMo Guardrails 添加到`inference-service`中，为用户输入、LLM 输出、主题审查和与 LlamaIndex 集成的自定义操作添加防护措施。

这只是我们探索企业 RAG 堆栈的开始。我计划在接下来的几周内继续这个博客系列，以便我们可以更深入地探讨企业 RAG 的许多方面。让我们继续添加更多功能到我们今天构建的 RAG 入门级。

本文的完整源代码可以在[我的 GitHub 仓库](https://github.com/wenqiglantz/rag-notebook-to-microservices)中找到，其中包含 Colab 笔记本和两个微服务。

编程愉快！

### 参考文献：

+   [create-llama，一个用于生成 LlamaIndex 应用的命令行工具](https://blog.llamaindex.ai/create-llama-a-command-line-tool-to-generate-llamaindex-apps-8f7683021191)

+   [Milvus GitHub 仓库](https://github.com/milvus-io/milvus)

+   [NVIDIA AI Enterprise 用户指南](https://docs.nvidia.com/ai-enterprise/latest/pdf/nvidia-ai-enterprise-user-guide.pdf)

+   [NeMo Guardrails，终极开源 LLM 安全工具包](https://medium.com/towards-data-science/nemo-guardrails-the-ultimate-open-source-llm-security-toolkit-0a34648713ef?sk=836ead39623dab0015420de2740eccc2)
