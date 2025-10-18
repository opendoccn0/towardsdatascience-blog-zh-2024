# 分块技术：提高 RAG 效果

> 原文：[`towardsdatascience.com/breaking-it-down-chunking-techniques-for-better-rag-3fd288bf25a0`](https://towardsdatascience.com/breaking-it-down-chunking-techniques-for-better-rag-3fd288bf25a0)

![分块是 RAG 系统的关键组成部分（来源：作者使用 FLUX 生成的 AI 图片）](img/389092a50a1f2de03ce7275a97f6ad2f.png)

分块是 RAG 系统的关键组成部分（来源：作者使用 FLUX 生成的 AI 图片）

## 前言：RAG 和知识库的需求

在短时间内，**大型语言模型（LLMs）**在现代语言处理任务中找到了广泛的应用，甚至为自主 AI 代理铺平了道路。你很可能听说过，即使没有亲自使用过，ChatGPT。ChatGPT 由一种名为大型语言模型的生成 AI 技术驱动。

**检索增强生成**，或**RAG**，已经成为应用生成 AI 领域最受欢迎的技术之一。尽管大型语言模型在生成文本方面展现了前所未有的能力，但它们的响应并不总是正确的。经过更仔细的观察，你可能会注意到 LLM 的响应受到次优信息和固有的记忆限制的困扰。[RAG 通过为 LLM 提供模型外部的信息来解决这些 LLM 的限制，从而使得 LLM 的响应更加可靠和可信。以下示例展示了 RAG 的基本概念。在这里，我们向 ChatGPT（手动）提供外部信息，使其能够准确响应。]

![ChatGPT 在接收到外部信息后会给出事实正确的答案（来源：作者图片）](img/e337521e8eaa7bf12a34c57d0d6fef3c.png)

ChatGPT 在接收到外部信息后，会给出事实正确的答案（来源：作者图片）

> 从外部来源检索相关信息，将其作为 LLM 的输入进行增强，从而使得 LLM 能够生成准确响应的技术被称为**[检索增强生成](https://www.manning.com/books/a-simple-guide-to-retrieval-augmented-generation?utm_source=kimothi&utm_medium=affiliate&utm_campaign=book_kimothi&a_aid=kimothi&a_bid=bf40dff6&chan=mm_linkedin&)**

* * *

要创建一个 RAG 系统，确保以编程方式向 LLM 提供对这些外部信息的访问非常重要。为了实现这种访问，一个**持久性知识库**成为 RAG 系统的有机组成部分。这个知识库作为系统的**非参数记忆**，可以从其中搜索和检索信息以提供给 LLM。*以下图示展示了这一过程。*

![非参数记忆的创建是任何 RAG 系统的关键前提条件（来源：作者图片）](img/1c048d8f30656f0fae97eebb9e5c6215.png)

非参数记忆的创建是任何 RAG 系统关键的前置条件（来源：作者图片）

知识库的创建可以总结为四个步骤 –

**数据加载**：连接到外部源并从源文档中解析信息。这些来源可以是文件系统、对象存储、CRM、CMS、第三方 API，甚至是结构化数据库如 SQL。您还可以拥有不同格式的文件，如 pdf、word、json、HTML 等。

![数据加载：连接到不同的来源并从各种文件类型中提取信息（来源：作者图片）](img/210948aec74acf55bdf8adf7f90f0fd8.png)

数据加载：连接到不同的来源并从各种文件类型中提取信息（来源：作者图片）

**数据拆分**：将长文本拆分成更小、更易于管理的尺寸或“块”。这个过程被称为“分块”。分块对于 RAG 系统知识库的高效创建至关重要。这将是本文的重点。

**数据转换**：将块转换成适合检索的格式。嵌入是一种流行的格式，用于存储用于检索的非结构化信息。您可以在以下文章中了解更多关于嵌入的信息。

> [**嵌入 – 上下文 AI 的蓝图**](https://pub.towardsai.net/embeddings-the-blueprint-of-contextual-ai-e72f6781028f)

**数据存储**：将信息存储在持久存储中，以便在 RAG 系统中进行实时检索。一种特殊类型的数据库已成为存储嵌入的流行选择。这些被称为向量数据库。

您可以在以下文章中了解更多关于创建知识库的信息

> [**从 LLMs 中获得最大收益：为检索增强生成构建知识大脑**](https://pub.towardsai.net/getting-the-most-from-llms-building-a-knowledge-brain-for-retrieval-augmented-generation-3c1568667742)

上文提到的四个步骤构成了 RAG 系统的**索引管道**。索引管道是一个“离线”过程，它创建用于与 RAG 系统实时交互的知识库。实时交互由**生成管道**促进，这两个管道共同构成了基本 RAG 系统的核心。

![索引管道为 RAG 系统创建知识库（来源：作者图片）](img/7e645bda303f6950f85636de12a97c72.png)

索引管道为 RAG 系统创建知识库（来源：作者图片）

* * *

虽然这四个步骤各自在构建或破坏 RAG 系统中扮演着各自的角色，但分块是一个常被忽视的步骤，因为它看起来很简单。在这篇文章中，我们将深入探讨分块，以突出其重要性、方法、高级技术、陷阱和实用方法。

* * *

## 理解分块：它是什么以及为什么我们要讨论它？

在认知心理学中，分块被定义为将个别信息片段组合成一个有意义整体的过程。([`psycnet.apa.org/record/2003-09163-002`](https://psycnet.apa.org/record/2003-09163-002))，而块是一组熟悉的基元集合。其理念是，分块是人类感知世界和记忆信息的一个基本技术。最简单的例子是我们如何记住像电话号码、信用卡号码、日期甚至 OTP 这样的长序列数字。我们不是记住整个序列，而是在我们的脑海中将其分解成块。

![认知心理学中的分块（来源：作者图片）](img/c3a00054091aee8d85c0125560e3c608.png)

认知心理学中的分块（来源：作者图片）

### RAG 中的分块是什么？

分块在 RAG 中的作用及其背后的理念与现实生活中有些相似。一旦从源中提取并解析了文本，而不是将其作为一个单一元素全部存储到记忆中，你会将其分解成更小的块。

> 将长文本分解成可管理的尺寸称为**分块**

### 分块的好处

分块有两个主要好处 - [两个主要好处](https://unstructured.io/blog/chunking-for-rag-best-practices) - 

+   它有助于更好地检索信息。如果一个块代表一个单一的想法（或事实），那么它比同一个块内有多个想法（或事实）时更有信心地被检索出来。

+   它有助于更好地生成。检索到的块包含专注于用户查询的信息，并且没有可能混淆 LLM 的其他文本。因此，生成更加准确和连贯。

除了这些两个好处之外，LLMs 还有两个局限性，而分块技术可以解决。

**LLMs 的上下文窗口**: 由于技术的固有性质，LLMs [一次可以处理的标记数（大致上，即单词数）有限](https://www.techtarget.com/whatis/definition/context-window)。这包括提示（或输入）中的标记数和完成（或输出）中的标记数。LLM 一次可以处理的总标记数称为上下文窗口大小。如果我们传递一个超过上下文窗口大小的输入，LLM 会选择忽略超过大小的所有文本。因此，小心传递给 LLM 的文本量变得非常重要。

**中间丢失问题**：即使在那些具有较长的上下文窗口的 LLM（Anthropic 的 Claude 3 的上下文窗口长达 200,000 个标记）中，也观察到准确读取信息的问题。已经注意到，[如果相关信息位于提示的中间部分，准确性会急剧下降](https://cs.stanford.edu/~nfliu/papers/lost-in-the-middle.arxiv2023.pdf)。通过只向 LLM 传递相关信息而不是整个文档，可以解决这个问题。

* * *

因此，块划分是创建你的 RAG 系统的一个基本步骤。现在让我们看看块是如何创建的。

## 基本块划分方法

### 固定大小块划分

一种非常常见的方法是预先确定块的大小以及块之间的重叠量[（参考：https://www.geeksforgeeks.org/how-to-chunk-text-data-a-comparative-analysis/）]。有几种块划分方法遵循固定大小块划分方法。

**基于字符的块划分**：块是基于固定数量的字符创建的

**基于标记的块划分**：块是基于固定数量的标记创建的。

**基于句子的块划分**：块由固定数量的句子定义

**基于段落的块划分**：通过将文本划分为固定数量的段落来创建块。

虽然基于字符和标记的块划分方法有助于保持块大小的连续性，但它们可能会通过突然分割单词或句子而导致意义的丢失。另一方面，虽然基于句子和段落的块划分方法有助于保留上下文，但它们会在块大小上引入变化。以下是一个使用[LangChain](https://js.langchain.com/v0.1/docs/modules/data_connection/document_transformers/)进行固定大小块划分的示例

```py
#import libraries
from langchain_text_splitters import CharacterTextSplitter
#Set the CharacterTextSplitter parameters
text_splitter = CharacterTextSplitter(
    separator="n",    #The character that should be used to split
    chunk_size=1000,   #Number of characters in each chunk
    chunk_overlap=200, #Number of overlapping characters between chunks
)

#Create Chunks
chunks=text_splitter.create_documents([data_transformed[0].page_content])

#Show the number of chunks created
print(f"The number of chunks created : {len(chunks}")

>>The number of chunks created : 64

In all, this method created 64 chunks. But what about the overlap. Let us check two chunks at random, say, chunk 4 and chunk 5\. We will compare the last 200 characters of chunk 4 with the first 200 characters of chunk 5.

chunks[4].page_content[-200:]

>> 'on was to be played from 9 February to 26 Marchn2023.[3][4] In July 2020 it was announced that due to the disruption of thenqualification schedule by the COVID-19 pandemic, the start of the tournament'

chunks[5].page_content[:200]

>> '2023.[3][4] In July 2020 it was announced that due to the disruption of thenqualification schedule by the COVID-19 pandemic, the start of the tournamentnwould be delayed to October.[5][6] The ICC rele'
```

* * *

### **基于结构的块划分**

块划分的目的是将有意义的资料放在一起。如果我们处理的是 HTML、Markdown、JSON 或甚至计算机代码形式的数据，那么根据结构而不是固定大小来分割数据更有意义。另一种块划分的方法是考虑提取和加载数据的格式。例如，Markdown 文件是根据标题组织的，用 Python 或 Java 等编程语言编写的代码是根据类和函数组织的，HTML 同样也是根据标题和部分组织的。对于这样的格式，可以采用专门的块划分方法。以下是基于[HTML 标题](https://python.langchain.com/api_reference/text_splitters/html.html)的块划分示例 –

```py
# Import the HTMLHeaderTextSplitter library
from langchain_text_splitters import HTMLHeaderTextSplitter

# Set url as the Wikipedia page link
url="https://en.wikipedia.org/wiki/2023_Cricket_World_Cup"

# Specify the header tags on which splits should be made
headers_to_split_on=[
    ("h1", "Header 1"),
    ("h2", "Header 2"),
    ("h3", "Header 3"),
    ("h4", "Header 4")
]

# Create the HTMLHeaderTextSplitter function
html_splitter = HTMLHeaderTextSplitter(headers_to_split_on=headers_to_split_on)

# Create splits in text obtained from the url
html_header_splits = html_splitter.split_text_from_url(url)
```

* * *

## 高级块划分技术

无论是固定大小还是结构化块划分方法，都无法考虑语义上下文。它们不考虑内容的实际含义。为了解决这些限制，已经引入了几种高级技术。

### **上下文丰富块划分**

[这种方法将较大文档的摘要添加到每个片段中，以丰富较小片段的上下文](https://adasci.org/chunking-strategies-for-rag-in-generative-ai/)。这使得 LLM 可以获取更多上下文，而不会添加太多噪声。它还提高了检索的准确性，并保持了片段之间的语义连贯性。这在需要更全面信息视图的场景中尤其有用。虽然这种方法增强了更广泛上下文的理解，但它增加了复杂性，并带来了更高的计算需求、增加的存储需求和可能的检索延迟。以下是如何使用 GPT-4o-mini、OpenAI 嵌入和 FAISS 进行上下文丰富的一个示例。

```py
#Loading text from Wikipedia page
from langchain_community.document_loaders import AsyncHtmlLoader
from langchain_community.document_transformers import Html2TextTransformer
url=https://en.wikipedia.org/wiki/2023_Cricket_World_Cup
loader = AsyncHtmlLoader (url)
data = loader.load()
html2text = Html2TextTransformer()
data_transformed = html2text.transform(data)
document_text=data_transformed[0].page_content

# Generating summary of the text using GPT-4o-mini model
summary_prompt = f"Summarize the given document in a single /
paragraphndocument: {document_text}" 
from openai import OpenAI
client = OpenAI()

response = client.chat.completions.create(
  model="gpt-4o-mini",
  messages= [
    {"role": "user", "content": summary_prompt}
      ]
)

summary=response.choices[0].message.content

# Creating Chunks using Recursive Character Splitter
from langchain_text_splitters import RecursiveCharacterTextSplitter
text_splitter = RecursiveCharacterTextSplitter(
chunk_size=1000,
chunk_overlap=200)
chunks=text_splitter.split_text(data_transformed[0].page_content)

# Enriching Chunks with Summary Data
context_enriched_chunks = [summary + "n" + chunk for chunk in chunks]

# Creating embeddings and storing in FAISS index
embedding = OpenAIEmbeddings(openai_api_key=api_key) #E
vector_store = FAISS.from_texts(context_enriched_chunks, embedding)
```

### 代理分块

在[代理分块](https://myscale.com/blog/benefits-agentic-chunking-love/)中，文本片段是基于目标或任务创建的。考虑一个希望分析客户评论的电子商务平台。将相关特定主题的评论放在同一片段中的方式是分块评论的最佳方式。同样，关键评论和正面评论可能被放在不同的片段中。为了实现这种分块，我们需要进行情感分析、实体提取和某种形式的聚类。这可以通过多智能体系统实现。代理分块仍然是研究和改进的活跃领域。

### 语义分块

格雷格·卡姆拉德特提出的这个想法质疑了固定大小分块方法的两个方面。

+   为什么我们应该有一个预定义的固定大小的分块？

+   为什么分块方法不考虑内容的实际含义？

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/GregKamradt/status/1737921395974430953&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/GregKamradt/status/1737921395974430953&image=)

为了解决这些问题，一种查看句子之间[语义相似度](https://python.langchain.com/v0.2/docs/how_to/semantic-chunker/)（或意义相似度）的方法被称为语义分块。它首先创建由三个句子组成的小组，然后将意义相似的组合并。为了找出意义相似度，这种方法使用嵌入（我们将在下一节 3.3 中讨论嵌入）。这仍然是一种实验性的分块技术。在 LangChain 中，您可以使用来自 langchain_experimental.text_splitter 库的 SemanticChunker 类。

![固定大小 vs 专用 vs 语义分块方法（来源：作者图片）](img/41da75401bc9f19ab22e1094b5853d46.png)

固定大小 vs 专用 vs 语义分块方法（来源：作者图片）

### 小到大的滑动窗口技术

[从小到大分块](https://towardsdatascience.com/advanced-rag-01-small-to-big-retrieval-172181b396d4)是一种分层分块方法，其中文本首先被分解成非常小的单元（例如，句子、段落），然后将这些小单元合并成更大的单元，直到达到所需的块大小。滑动窗口分块通过块之间的重叠来保持块边界之间的上下文。这个过程可以分为三个步骤 –

1.  将较长的文本划分为紧凑、有意义的单元，如句子或段落。

1.  将较小的单元合并成更大的块，直到达到特定的尺寸。一旦达到尺寸，这个块就被视为一个独立的文本段。

1.  当创建新的块时，在新的块的开头包含前一个块的一部分。这种重叠是维持上下文连续性的必要条件。

![从大到小滑动窗口分块（来源：作者图片）](img/d247d3ba03eabbaf9b8e651a32d1fc41.png)

从大到小滑动窗口分块（来源：作者图片）

* * *

## 块大小

[块的大小对 RAG 系统的质量有重大影响](https://www.llamaindex.ai/blog/evaluating-the-ideal-chunk-size-for-a-rag-system-using-llamaindex-6207e5d3fec5)。虽然大块提供了更好的上下文，但它们也携带了大量的噪声。另一方面，小块具有精确的信息，但可能会遗漏重要信息。例如，考虑一份 10,000 字的法律文件。如果我们将其分成 1,000 字的段落，每个块可能包含多个法律条款，这使得检索特定信息变得困难。相反，将其分成 200 字的段落可以更精确地检索单个条款，但可能会失去周围条款提供的上下文。通过实验不同的块大小可以帮助找到准确检索的最佳平衡。处理时间也取决于块的大小。因此，块大小对检索准确性、处理速度和存储效率有重大影响。理想的块大小因用例而异，取决于平衡因素，如文档类型和结构、用户查询的复杂性和期望的响应时间。没有一种适合所有情况的优化块大小的方法。通过实验和评估不同块大小在忠实度、相关性、响应时间等指标上的表现，可以帮助确定 RAG 系统的最佳块大小。随着数据或需求的变化，块大小优化可能需要定期重新评估。

* * *

## 使用元数据增强分块

定义元数据的一种常见方式是“关于数据的数据”。元数据描述其他数据。它可以提供有关数据的信息，如数据的描述、创建时间、作者等。虽然元数据对于管理和组织数据很有用，但在 RAG 的背景下，元数据增强了数据的可搜索性。以下是一些元数据在改进 RAG 系统中至关重要的方式 –

**元数据过滤**：添加时间戳、作者、类别等元数据可以增强分块。在检索时，可以在进行相似度搜索之前，首先通过相关的元数据信息过滤分块。这提高了检索效率，并减少了系统中的噪声。例如，使用时间戳过滤器可以帮助避免知识库中的过时信息。如果用户搜索“最新的 COVID-19 旅行指南”，通过时间戳进行元数据过滤确保只检索最新的指南，避免过时信息。

**元数据丰富化**：时间戳、作者、类别、章节、页码等是从文档中可以提取的常见元数据元素。然而，还可以构建更有价值的元数据项。这可以是分块的摘要，从分块中提取标签。一个特别有用的技术是反向假设文档嵌入。这涉及到使用语言模型生成可能的查询，这些查询可以由每个文档或分块回答。这些合成查询随后被添加到元数据中。在检索过程中，系统将用户的查询与这些合成查询进行比较，以找到最相关的分块。

* * *

## 父子结构

在父子文档结构中，文档是按层次组织的。父文档包含总体主题或摘要，而子文档则深入到具体细节。在检索过程中，系统可以先定位最相关的子文档，如果需要的话，再参考父文档以获取更多上下文。这种方法提高了检索的准确性，同时保持了更广泛的上下文。同时，这种层次结构在内存需求和计算负载方面可能带来挑战。

* * *

## 分块策略的选择

在创建索引管道的过程中，会提出哪些分块方法要使用，是使用单一方法还是多种方法，这些问题都是需要考虑的。没有明确的指南或规则来回答这些问题。然而，你正在开发的应用程序的一些特定功能可以指导你走向一个有效的策略。

### 内容的性质

你处理的数据类型可以指导分块策略。如果你的应用程序使用特定格式的数据，如代码或 HTML，建议使用专门的分块方法。不仅如此，无论你是在处理像白皮书和报告这样的长文档，还是处理像社交媒体帖子、推文等短形式内容，都可以指导分块大小和重叠限制。如果你使用的信息来源多样化，那么你可能需要针对不同的来源使用不同的方法。

### 用户查询的预期长度和复杂性

你的 RAG 启用系统可能收到的查询的性质也是块大小策略的决定因素。如果你的系统预期的是简短且直接的查询，那么与长而复杂的查询相比，你的块大小应该不同。在某些情况下，将长查询与短块匹配可能效率低下。同样，短查询与大型块匹配可能产生部分不相关的结果。

> [**《检索增强生成简单指南**](https://www.manning.com/books/a-simple-guide-to-retrieval-augmented-generation?utm_source=kimothi&utm_medium=affiliate&utm_campaign=book_kimothi&a_aid=kimothi&a_bid=bf40dff6&chan=mm_linkedin&)

### 应用和用例要求

你要解决的问题的使用案例的性质也可能决定最佳的块大小策略。对于直接问答系统，可能使用较短的块以获得精确的结果，而对于摘要任务，较长的块可能更有意义。如果你的系统需要将结果作为其他下游应用的输入，这也可能影响块大小策略的选择。

### 正在使用的嵌入模型

嵌入是无结构数据的向量表示。一旦文本被分块，它就被转换为数值形式。嵌入是流行的数据模式，因为它们有助于建立单词、短语和文档之间的语义关系。嵌入模型的选择也会影响分块的方式。

* * *

## 常见陷阱和注意事项

我们已经讨论了分块的一些方面。在执行 RAG 分块练习时，重复一些这些注意事项将是有益的。

### 子最优重叠

在句子或段落中间断开文本会导致块中意义丢失。为了减轻这种情况，使用重叠技术，如滑动窗口。这确保了上下文信息在连续的块中存在。然而，过多的重叠可能会引入冗余，导致处理效率低下和结果不一致。因此，平衡重叠窗口大小至关重要。

### 块大小不一致

固定大小分块有时受到批评，因为它不具备上下文意识。另一方面，像语义和代理分块这样的技术可以创建大小不一致的块。这导致信息不一致。较小的块可能携带的信息不足，而其他块可能用过多的文本使模型不堪重负。即使在采用可变大小分块策略时，也建议对块大小设置一些限制。

### 过度分块和不足分块

大块数据可能超过处理限制（例如，语言模型的标记限制），这可能导致忽略数据的一部分，而过于小的块则可能阻止模型看到足够多的上下文，从而在检索中造成延迟。

### 任务特定需求

分块不是一刀切的方法。对于实体识别，需要较小的分块，而对于摘要可能需要较大的分块。使用相同的分块方法处理不同的任务可能会导致次优结果。

* * *

## 分块的新兴趋势

分块是生成式 AI 的一个子领域，其发展速度与技术的演变一样快。在不久的将来值得关注的一些趋势是 –

+   分块上下文感知能力的提升

+   根据用例动态调整分块的自适应分块。

+   代理式分块向更复杂任务导向过程的演变。

+   多模态分块旨在不仅分割文本，还包括图像、音频和视频等其他非结构化数据形式。

+   与知识图谱的更深层次集成，以保持与更广泛概念的联系。

+   为边缘设备和低延迟系统提供实时和响应式的分块处理。

* * *

分块是创建生产级 RAG 系统的关键步骤。虽然固定宽度分块方法适合原型设计和开发更简单的系统，但生产级应用需要更高级的策略。随着生成式 AI 的演变，分块也在演变，因此发展关于分块策略的观点并针对不同用例进行实验是很重要的。

* * *

如果您想了解更多关于 RAG 的信息，请订阅《检索增强生成简单指南》的早期访问版。

> [**检索增强生成简单指南**](https://mng.bz/jXJ9)

* * *

*嗨！我是 Abhinav。*

*如果您是关注生成式 AI 和大型语言模型的人，让我们在 LinkedIn 上建立联系 – [`www.linkedin.com/in/abhinav-kimothi/`](https://www.linkedin.com/in/abhinav-kimothi/)*

* * *

如果您对 RAG 和生成式 AI 感兴趣，请阅读我的其他博客 –

> [**生成式 AI 术语 – 一个帮助你入门的演变分类法**](https://pub.towardsai.net/generative-ai-terminology-an-evolving-taxonomy-to-get-you-started-4ca487bfe2d8)
> 
> [**7 个用于改进 RAG 系统的检索指标**](https://pub.towardsai.net/7-retrieval-metrics-for-better-rag-systems-f04c098abbe7)
> 
> [**从 LLMs 中获得最大收益：构建用于检索增强生成的知识大脑**](https://pub.towardsai.net/getting-the-most-from-llms-building-a-knowledge-brain-for-retrieval-augmented-generation-3c1568667742)
