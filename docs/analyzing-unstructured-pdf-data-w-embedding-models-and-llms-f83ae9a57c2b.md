# 使用嵌入模型和 LLMs 分析非结构化 PDF 数据

> 原文：[`towardsdatascience.com/analyzing-unstructured-pdf-data-w-embedding-models-and-llms-f83ae9a57c2b`](https://towardsdatascience.com/analyzing-unstructured-pdf-data-w-embedding-models-and-llms-f83ae9a57c2b)

![作者提供的图片](img/4d24e0c2ca5719361cfa5ab22462a22a.png)

作者提供的图片

我们生活在一个数据极其混乱的世界中，几乎任何数据科学家或分析师都知道这一点。几乎不可避免的是，你开始的数据科学项目的最困难部分将是获取、打包和清理数据，以便你可以提供见解。然而，对于大多数公司和个人来说，问题并不仅仅是获取数据（数据很多），而是对非结构化和混乱数据的打包和清理。

以一家上市公司 SEC 文件的 PDF 为例。在这些文件内部有数百页详细介绍了重要的公司信息。此外，新的文件按季度和年度创建，从公司上市开始，直到最近的文件。这如此多的数据，但并非传统意义上的数据。这些文件包含表格、图表、摘要、解释等等。分析这些文件的问题不在于其中信息不足（有时这可能确实如此），但更大的问题是找到一种**快速且简单的方法**来提取对**单个用户**来说最重要的所有细节。最后一部分可能是最重要的部分：单个用户。我可能认为重要的东西，另一个人可能不关心，那么我们如何构建一个可以动态查询这个非结构化数据源的东西呢？这正是我希望在这篇文章中详细讨论的内容。

**注意：** 我以 SEC 文件为例，但我将要分享的代码和方法几乎可以应用于你拥有的几乎所有非结构化数据（例如，说明书、食谱、网站摘录等）。

## **库安装与设置**

```py
from langchain_community.document_loaders import PyMuPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter

from pymilvus import MilvusClient, model

from ollama import Client
```

在深入探讨我们将如何构建这个工具的实质内容之前，这些是我们开始之前需要安装和导入的必要库和包。随着我们通过脚本工作，我将详细描述每个库的用途。 

## PDF 加载/解析

我将要使用的确切 SEC 文件是苹果公司的 2023 年 10K 年度报告。所有上市公司的 SEC 文件都是公共领域，你可以通过以下链接下载此确切文件：

[`investor.apple.com/sec-filings/sec-filings-details/default.aspx?FilingId=17028298`](https://investor.apple.com/sec-filings/sec-filings-details/default.aspx?FilingId=17028298)

我们首先需要做的是读取我们的 SEC 文件并解析文档中的文本。为此，我们将利用 LangChain 的**PyMuPDFLoader**包。市面上有各种各样的 PDF 加载器，但根据我的经验，这个包在满足我需求方面总是表现最佳，因此我们将用它来完成这个项目。以下代码片段展示了如何加载文档，其中`_filePath`是我们 SEC 文件的本地文件路径。

```py
loader = PyMuPDFLoader(file_path)
aapl_sec_filing_pages = loader.load()
```

在将 PDF 加载到我们的环境中后，我们需要将文档分割成 LLM 可以消化的块。我们将使用另一个 LangChain 函数**RecursiveCharacterTextSplitter**来完成这项工作。为了这个项目的目的，我们将使用 1000 个标记的块大小，以及 100 个块的重叠。我已经定义了一个函数来完成这项工作：

```py
def text_split_documents(documents):
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=1000,
        chunk_overlap=100,
        length_function=len
    )

    return splitter.split_documents(documents)
```

定义我们的函数后，我们只需使用以下代码将此函数应用于加载的 PDF：

```py
split_filing = text_split_documents(aapl_sec_filing_pages)
```

**RecursiveCharacterTextSplitter**函数将返回文本块及其来源（文档名称和页码）。这些是我们稍后需要使用的信息，当我们将上下文和来源输入到 LLM 时。为了从`_splitFiling`中提取信息，我们将对数据进行一些转换：

```py
document_content = [chunk.page_content for chunk in split_filing]
document_source_names = [(chunk.metadata['source'].split('/')[-1] + f" (pg. {chunk.metadata['page']})") for chunk in split_filing]
```

这将存储页面内容和来源，我们稍后将从这些列表中进行索引。

到目前为止，我们已经完全加载并分块了我们的 SEC 文件数据。下一步将是上传并存储这些信息到我们的向量数据库，我们的 LLM 将从其中提取信息来回答用户的问题。

## 创建和填充我们的向量数据库

对于这个项目，我正在使用**Milvus**作为我们的向量数据库工具，然而还有很多其他的选择。在处理过程中使用向量数据库是至关重要的，因为我们需要一种方式来高效地存储我们的文本块，同时以有利于计算文本相似性的方式存储这些信息。我不会在这里过多地详细介绍，因为向量数据库的话题相当广泛，但如果您有兴趣了解更多，我可以提供一篇解释得很好的博客链接：

> [**什么是向量数据库，为什么你需要一个？**](https://lakefs.io/blog/what-is-vector-databases/)

首先，我们需要初始化我们的 MilvusClient，这将允许我们创建我们的**集合**（可以将其视为数据库）。我们还需要定义我们的嵌入函数，这实际上是我们将用于生成文本嵌入值的模型。我们可以使用以下代码来完成：

```py
client = MilvusClient("aapl_10k.db")
embedding_fn = model.DefaultEmbeddingFunction()
```

此代码使用了 Milvus 默认的嵌入函数，这是一个**paraphrase-albert-small-v2**嵌入模型的实现。需要注意的是，您可以使用任何您想要的嵌入模型，只需将`_embeddingFn`替换为您选择的模型即可。

**注意：** 我发现[multilingual-e5-large](https://huggingface.co/intfloat/multilingual-e5-large)嵌入模型是其中最好的、免费的、开源的嵌入模型之一。

下一步是将我们的文档通过嵌入函数进行编码，并将这些嵌入插入到向量数据库中。以下代码片段首先对文档进行编码，然后创建我们的向量数据库，最后将我们的编码文档插入到数据库中：

```py
vectors = embedding_fn.encode_documents(document_content)
dims = embedding_fn.dim

client.create_collection(
    collection_name="aapl_10k_collection",
    dimension=dims
)

data = [
    {"id": i, "vector": vectors[i], "text": document_content[i]}
    for i in range(len(vectors))
]

client.insert(collection_name="aapl_10k_collection", data=data)
```

## 查询我们的向量数据库

到目前为止，我们已经成功地将我们的数据编码并上传到向量数据库。下一步将是使用我们可能关于苹果 SEC 文件的问题来查询我们的数据库。这一步很简单，可以使用以下代码片段来完成：

```py
questions = ["What was Apple's net income this year?"]
query_vectors = embedding_fn.encode_queries(questions)

res = client.search(
    collection_name="aapl_10k_collection",
    data=query_vectors,
    limit=5, # change this to number of results you desire
    output_fields=["id", "text"],
)
```

在这种情况下，“questions”是一个我们需要用我们的问题列表填充的变量。为了测试目的，我已经预先填充了一个关于苹果收入的问题。这次搜索的响应将是一个包含*k*个文本块（及其 ID）的列表，这些文本块与您的问题最相关。我默认*k*为 5，但您可以将其更改为您想要的任何值。

## 生成 LLM 响应

这个过程的最后一步是将我们的上下文块喂给我们的 LLM 进行分析和回答我们的问题。对于这个最后部分，我将使用 Ollama，这是一个允许您在您的计算机上本地使用 Llama 3 的工具。如果您想使用不同的 LLM，请只需修改代码以调用您选择的 LLM。

## 如果您没有 Ollama…

运行 Ollama 非常简单直接。

**第 1 步：** 下载 Ollama（以下链接）

> [**Ollama**](https://ollama.com/)

**第 2 步：** 导航到下载的文件并打开它。您应该看到这个提示，点击“下一步”

![图片](img/218691f3d42b0b7780bfede8b9f773ed.png)

**第 3 步：** 点击“安装”，在此之后您可能需要输入您的计算机密码

![图片](img/97a9ee8fdea200b16b2a00cdcd30c7d7.png)

**第 4 步：** 将以下片段复制并粘贴到您的终端中，以确认安装成功：*ollama run llama3*。如果成功，您应该能够直接在您的终端中使用 Llama 3。

**注意：** 在执行任何 LLM 代码之前，请确保 Ollama 应用程序正在运行，如果没有，它将失败。

## 如果您已经拥有 Ollama…

以下代码片段从我们的向量数据库中获取响应，并制定一个 LLM 提示来回答原始问题（s）。

```py
llm_responses = []
q_num = 0
for q in res:
    context = []
    sources = []
    for chunk in q:
        sources.append(chunk['id'])
        context.append(chunk['entity']['text'])

    PROMPT_TEMPLATE = f"""
You are a financial analyst who has extensive knowledge of financial markets and 
specialize in understanding SEC filings. You are only given the following chunks of context to 
answer any questions:

{context}"""

    client = Client(host='http://localhost:11434')
    response = client.chat(model='llama3', messages=[
        {
            'role': 'system',
            'content': PROMPT_TEMPLATE,
        },
        {
            'role': 'user',
            'content': questions[q_num],
        }
    ])

    sources_str = ""

    for idx in sources:
        sources_str += document_source_names[idx] + ', '

    output_str = "Answer: "

    output_str += response['message']['content']

    output_str += 'nSources: ' + sources_str

    llm_responses.append(output_str)
    q_num += 1

q_count = 1
for answr in llm_responses:
    print(f'------------------------------------------------Question {q_count}:------------------------------------------------n')
    print(answr)
    print('n')
    q_count += 1
```

## LLM 输出

这里是我们 LLM 的结果！您可以看到，我们的 LLM 能够轻松回答我们提出的问题，并提供详细的输出，同时附上使用的信息来源。在文章末尾，**我已包括一个链接到我的 GitHub，您可以在那里完全下载所有代码，我已经将其模块化并设置为仅使用下面的函数调用运行：**

![图片](img/fce51335920ce8035fdd78830ba6d447.png)

> [**PDF_LLM_Code**](https://github.com/JustinL1229/aapl_sec_pdf_llm/blob/main/sec_filing_llm.ipynb)

## 结论

如果你已经阅读到这里，恭喜你，感谢你的阅读！希望你觉得这篇文章有用且有趣。我上面提供的代码片段可以很容易地根据你的用例进行更改，并鼓励每个人都尝试将其应用于大量的其他用例。我没有涵盖的是合并多个 PDF 文档，但这可以通过调整 PDF 解析代码轻松完成。

*免责声明：除非另有说明，所有图片均为作者所有*
