# 使用开源 LLMs 与开放式书籍考试作斗争

> 原文：[`towardsdatascience.com/battling-open-book-exams-with-open-source-llms-c2225f3002d0`](https://towardsdatascience.com/battling-open-book-exams-with-open-source-llms-c2225f3002d0)

**免责声明** 这不是任何考试的作弊或黑客手段。这只是一个帮助你更好地准备课程考试的工具。请明智地使用它。

你好，我是 Jubayer Hossain，是 FAU-Erlangen 的一名硕士研究生。我的 ElectroMobility 项目包括机械研究、人工智能和编程课程。本学期我参加了 2 门课程，这些课程侧重于开放式书籍考试，所有讲座内容都提供在内。

由于我们愿意使用任何资源，而 LLMs 现在是一个大趋势，我计划在 Langchain 的帮助下实现一个基于 RAG 的开源 LLM，以帮助我进行内容搜索并更好地为考试做准备。

因此，不再多做解释，让我们继续进行项目计划。

### 项目计划

**首先**，我需要课程门户中提供的所有讲座幻灯片。大约有 16 个 PDF 幻灯片是我手动下载的。当然，我可以编写一个脚本来自动下载所有幻灯片，但对于只有 16 个幻灯片，我们可以同意手动操作会更快。

**第二**，我们需要选择一些开源模型。一个应该是嵌入模型，另一个是一个强大的 LLM，可以用作答案生成器。我选择了 Ollama 的*nomic-embed-text*作为我的嵌入模型。对于生成模型，让我们使用我们能够使用的最大免费模型，即*Llama3 70b 模型*。

但你问我如何在我的 GPU 上使用这个 700 亿参数模型。我拥有多个 A6000 吗？不！我将使用 Groq Cloud 作为我的服务器来使用 llama3–70b 模型。

> 要使用 Groq Cloud，请开设账户并从 Groq 获取免费的 API 密钥。您不需要任何卡片或支付即可使用 Groq 云免费版。

**第三**，让我们谈谈检索过程。它从将文档分成小块开始。对我而言，最好的分块技术就是将幻灯片分成页面。每一页解释了关于主题的基本概念，如果概念需要多个页面，信息就会跨越多个页面。但我们将使用页面来分块幻灯片，因为在检索过程中我们可以得到多个块。

文本从页面中提取出来，并通过嵌入模型传递。这将为页面上的信息创建一个嵌入向量。第一页的嵌入与下一页的嵌入进行相似度匹配。如果它们的嵌入向量非常不同，那么它们讨论的是不同的事情，因此它们属于不同的块。

我们将块索引到向量数据库中。对于这个项目，我正在使用 chromaDB。

**最后**，当向量存储准备好进行检索时，我们设置 LLM 接收带有上下文的查询。

### 导入和文件结构

我将所有的 pdf 幻灯片保存在一个名为 "pdfs" 的文件夹中。由于这是一个研究和开发项目，我将在 Jupyter 笔记本中完成所有的编码。以下是文件夹结构。

```py
.
├── RnD.ipynb
└── pdfs
    ├── 01_motivation_and_logistics.pdf
    ├── 02_computers.pdf
    ├── 03_data_representation (1).pdf
    ├── 04_floating_point_numbers.pdf
    ├── 05_memory_organisation.pdf
    ├── 06_branching_and_iterations.pdf
    ├── 07_abstraction_functions_tupels_lists.pdf
    ├── 08_recursion_and_dictionaries.pdf
    ├── 09_testing_debugging.pdf
    ├── 10_Object_Oriented_Programming.pdf
    ├── 11_Classes and Inheritance.pdf
    ├── 12_Program_efficiency_1.pdf
    ├── 13_Program_efficiency_2.pdf
    ├── 14_Searching_and_sorting.pdf
    ├── 15_trees.pdf
    └── 16_version_management_and_git.pdf
```

现在，让我们列出我们在这个项目中需要的包。使用 CLI 安装这些包，或者在尝试在 Jupyter 单元中运行时在命令前加上一个 !。

```py
pip install langchain chromadb langchain_core langchain_groq tqdm pypdf langchain_community matplotlib
```

```py
from tqdm import tqdm
from langchain_community.document_loaders import PyPDFLoader
from langchain_core.prompts import ChatPromptTemplate
from langchain_groq import ChatGroq
from langchain_community.vectorstores import Chroma
from langchain_community.embeddings import OllamaEmbeddings
```

### 选择和设置 LLM

如上所述，我正在使用 Ollama 的 "nomic-embed-text" 模型作为我的 vectorstore 的嵌入模型。为此，我们需要在你的本地机器上安装 Ollama。

什么是 Ollama？Ollama 是一个开源且免费的项目，它作为一个平台，可以在你的本地机器上运行 LLM。你可以从他们的官方 [网站](https://ollama.com/download) 安装 Ollama。它们适用于所有 3 个主要操作系统（Mac、Linux 和 Windows）。

我的 Ollama 安装在我的 WSL（Windows 子系统 for Linux）中。所以当我的 Ubuntu 终端运行时，我知道 Ollama 也在运行。

在你的 OS 中下载 Ollama 后，你可以使用以下命令拉取嵌入模型，

```py
ollama pull nomic-embed-text
```

这将从 Ollamahub 下载 274 MB 的模型到你的本地机器。这个模型不是一个 LLM，因为你不能直接与之聊天。它被称为嵌入模型，因为它返回输入字符串的嵌入向量。嵌入包含关于字符串的语义信息，通常用于在多个文本之间找到相似性。

对于我们的生成式 LLM，我们将使用从 [Groq 云](https://console.groq.com/) 提供的 Llama3–70b 模型。获取 API 密钥，安装 langchain_groq，然后你就可以在你的项目中使用它了。

让我们在笔记本中设置模型。

```py
embedding_model = OllamaEmbeddings(model="nomic-embed-text")
chat = ChatGroq(
    temperature=0,
    model="llama3-70b-8192",
    api_key=GROQ_API_KEY 
)
```

在 RAG 流程中，提示词非常重要，应该小心处理。在这里，我们使用 langchain 的 ChatPromptTemplate，可以将以下提示词格式化，以添加从 vectorstore 中检索到的上下文和用户查询，分别在 ‘{context}’ 和 ‘{question}’ 字段中。让我们设置提示词模板。

```py
PROMPT_TEMPLATE = """
You are a helpful university professor teaching Algorithms programming and Data structure course. 
Try to keep the answers short and to the point unless the question starts with explain, describe, or define.
Answer the question based only on the following context:
{context}
 - -
Answer the question based on the above context: {question}
"""
prompt_template = ChatPromptTemplate.from_template(PROMPT_TEMPLATE)
```

### 分块（非正常）

分块文本的最基本方式是使用 RecursiveTextSplitter，它将文档分成具有一些重叠的相等块。这并不理想，因为每个块的语义意义会混合在一起。

如上所述，我计划逐页分块每个 PDF。这意味着每个块将具有不同的长度。只要每个块的语义意义是独立的，这就可以了。

让我们进行一些数据可视化，以查看页面内容长度的变化。这是其中一张幻灯片中每页的字符数。

![由作者生成的图像。页面编号与字符数图。](img/82cc450111552061934f6d11b86ba755.png)

由作者生成的图像。页面编号与字符数图。

从图像中，我们可以看到字符长度有很大的变化。一些超过 600 个字符的页面太大，无法包含在一个块中（在我看来）。所以对于这些页面，我将递归地将它们分成具有 50%重叠的相等块。

让我们初始化向量存储并编写分块代码。

```py
vectorstore = Chroma(persist_directory="./apdr_lectures", embedding_function=embedding_model)
```

```py
text_splitter = RecursiveCharacterTextSplitter(
                chunk_size=300,
                chunk_overlap=150
            )

for pdf in tqdm(os.listdir(pdf_directory)):
    loader = PyPDFLoader(f"{pdf_directory}/{pdf}")
    pages = loader.load_and_split()
    # iterate over the pages but skip the first page
    for page in tqdm(pages[1:]):
        # if the page is empty, skip it
        if not page.page_content:
            continue
        # if the page length is more than 600 characters, split it into chunks
        if len(page.page_content) > 600:
            chunks = text_splitter.create_documents([page.page_content])
            vectorstore.add_documents(chunks)
        else:
            vectorstore.add_documents([page])
```

我跳过了幻灯片的第 1 页，它只包含整个幻灯片的标题，与生成针对特定查询的答案不相关。

代码正在遍历 PDF 列表，并使用 PyPDF 加载器加载它们。幻灯片被分成页面，如果字符长度不超过 600，则页面被分块。如果超过，则内容将进一步以 300 个字符的长度分块，重叠 150 个字符。很简单。

> 之后想到的另一项技术是基于代理的分块想法。并不完全像[Greg 的想法](https://www.youtube.com/watch?v=8OJC21T2SL4)，但它略有不同。计划是在整个页面的元数据中添加一行摘要或标题。我们的主要 LLM 将生成标题，并且也会使用嵌入模型嵌入。也许我会在下一篇文章中写关于这个的。

### 使用向量存储和 LLM 进行查询响应

现在是时候用关于主题的查询来最终测试模型了。这个过程是提出关于特定主题的具体问题，并查看分块检索是否正确完成。我们还要检查，在给定正确上下文的情况下，LLM 是否能够生成针对问题的正确答案。

让我们定义一个查询并根据嵌入获取相似文档。

```py
query_text = 'When is the exam?'
similar_docs = vectorstore.similarity_search(query_text, 3)
```

我忘记了考试日期。让我问问模型，因为我确信它在组织的幻灯片中提到了。

使用查询检索了 3 个最相似的块。块的内容被合并成一个单独的字符串。在上面的 PROMPT_TEMPLATE 中，合并的字符串传递到上下文字段，而查询传递到问题字段。

```py
# Combine context from matching documents
context_text = "nn - -nn".join([doc.page_content for doc in similar_docs])

# Create prompt template using context and query text
prompt = prompt_template.format(context=context_text, question=query_text)
```

最后的部分只是调用我们创建的提示的 LLM 模型。

```py
response = chat.invoke(prompt)
print(response.content)
```

```py
The exam is on Tuesday, 23.07.2024, 14:00-16:00.
```

### 改进计划

第一项将是使用基于代理的系统更改分块技术。这是我接下来要做的。

我还认为在这个用例中使用知识图更合适。因为知识图可以回答包括全局信息提取的问题。向量数据库通常可以回答本地问题。这意味着，要求我们的模型总结整个幻灯片将不起作用，因为只提取了 3 个块。一个幻灯片的信息被分块成超过 3 个块，所以所有信息都没有给 LLM，因此它不能产生有效的答案。

为了有效地研究每一张幻灯片，我必须编写一个脚本来向 LLM 发送摘要提示。这将根据提示从幻灯片列表中产生我需要的东西。所以提示工程也起着重要的作用。

如果你拥有 ChatGPT 的付费计划，使用最新的 GPT-4o 模型也可以提高 RAG 管道的生成性能。

可以对提取的相似文档进行提示重写、摘要和重新排序等技术，以向 LLM 提供我们问题的最佳内容。

我将使用其中的一些技术来在未来测试我的 RAG 管道。所以如果你想首先了解它，请务必关注我。

### 最后一句话

当涉及到形成新的 RAG 管道时，评估非常重要。然而，使用开源框架对特定用例进行评估并不容易，因为它们在通用用例中更有效。

提到的每一项改进都需要使用可量化的指标进行评估。不能只是，“我感觉模型做得更好”。

我正在回顾一些评估方法，以便更好地理解我对我的 RAG 模型所做的更改的有效性。一旦我得到一些好的结果展示给大家，我就会写一些关于那方面的内容。

请考虑为这篇文章鼓掌和评论，这对于 Medium 上的新作者来说帮助很大。

[Jubayer Hossain Ahad – Medium](https://medium.com/@jubayerhossainahad)

### 资源

+   langchain- [`www.langchain.com/`](https://www.langchain.com/)

+   Ollama: [`ollama.com/`](https://ollama.com/)

+   Greg Kamradt (Data Indy): [文本分割的 5 个层次用于检索 (youtube.com)](https://www.youtube.com/watch?v=8OJC21T2SL4&t=3242s&ab_channel=GregKamradt%28DataIndy%29)

+   Groq Cloud: [`console.groq.com/`](https://console.groq.com/)

+   Github: [zubu007 (zubayer hossain) (github.com)](https://github.com/zubu007)
