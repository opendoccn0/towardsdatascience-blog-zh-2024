# 停止猜测，衡量你的 RAG 系统以驱动真正的改进

> 原文：[`towardsdatascience.com/stop-guessing-and-measure-your-rag-system-to-drive-real-improvements-bfc03f29ede3`](https://towardsdatascience.com/stop-guessing-and-measure-your-rag-system-to-drive-real-improvements-bfc03f29ede3)

大型语言模型（LLMs）的进步吸引了世界的想象力。随着 OpenAI 在 2022 年 11 月发布的[ChatGPT](https://chatgpt.com/)，像生成 AI 这样的先前不为人知的术语进入了公共话语。在很短的时间内，LLMs 在现代语言处理任务中找到了广泛的应用，甚至为[自主 AI 代理](https://www.promptingguide.ai/research/llm-agents)铺平了道路。有些人称之为技术的一个分水岭时刻，并将其与互联网的诞生或电灯的发明相提并论。因此，绝大多数的企业领导者、软件开发人员和企业家都在积极追求利用 LLMs 来获得优势。

检索增强生成，或称 RAG，是塑造应用生成人工智能领域的关键技术。这一新颖的概念由 Lewis 等人在其开创性论文*[检索增强生成在知识密集型 NLP 任务中的应用](https://arxiv.org/abs/2005.11401)*中提出，RAG 迅速成为了一个基石，增强了大型语言模型输出的可靠性和可信度。

* * *

在这篇博客文章中，我们将深入探讨评估 RAG 系统的细节。但在那之前，让我们通过了解 RAG 的需求和概述 RAG 管道的实现来设定背景。

## LLMs 的诅咒

尽管 LLMs 拥有巨大的能力，但它们也带来了一系列挑战。许多用户开始将 ChatGPT 作为信息来源使用，就像 Google 的替代品。用户期望从 LLMs 中获得知识和智慧，但 LLMs 实际上是[预测下一个单词/标记的复杂预测者](https://www.ibm.com/topics/large-language-models)。

![LLMs 是下一个单词/标记的预测者（来源：作者图片）](img/36f25131294f941ed4454607ffb8852e.png)

LLMs 是下一个单词/标记的预测者（来源：作者图片）

因此，用户开始遇到系统中的明显弱点。LLMs 的回应往往受到次优信息和固有的记忆限制的困扰。随着世界意识到 LLMs 神奇的文字生成能力，它也意识到了它们的“幻觉”——[LLMs 自信地生成错误信息的倾向](https://www.ibm.com/topics/ai-hallucinations)。关于可靠性和信任的问题开始迅速出现。

LLMs 本质上存在三个主要局限性：

### 1. 知识截止日期

训练一个 LLM 是一个昂贵且耗时的过程。需要大量的数据，并且需要几周甚至几个月的时间来训练一个 LLM。[因此，LLM 所训练的数据并不总是最新的](https://otterly.ai/blog/knowledge-cutoff/)。例如，OpenAI 最新的 GPT4o，更新于 2024 年 5 月 13 日，其知识截止到 2023 年 10 月。在此知识截止日期之后发生的事件，模型无法获取。因此，如果我们提出一个问题（不进行网络浏览），“谁赢得了 2024 年斯坦利杯决赛？”模型将没有这方面的信息。

![来源：作者在其[`chat.openai.com`](https://chat.openai.com)账户上的截图](../Images/eaeea6a4c9c63820e1a2d6ac57976e1e.png)

来源：作者在其[`chat.openai.com`](https://chat.openai.com)账户上的截图

这并不理想，但至少 ChatGPT 在回答中是诚实的。

### 2. 幻觉

经常观察到，大型语言模型（LLM）提供的回答在事实上是错误的。尽管在事实上是错误的，LLM 的回答听起来却非常自信且合法。这种被称为“自信地撒谎”的特性，即幻觉，已被证明是 LLM 最大的批评之一。提出相同的问题，“谁赢得了 2024 年斯坦利杯决赛？”有时会导致幻觉。

![来源：作者在其[`chat.openai.com`](https://chat.openai.com)账户上的截图](../Images/956a6f7fdd2f7325257c6085c82b8ab7.png)

来源：作者在其[`chat.openai.com`](https://chat.openai.com)账户上的截图

这是有问题的。实际上，2024 年斯坦利杯是由佛罗里达美洲豹队通过击败埃德蒙顿油工队赢得的。这里的 LLM 自信地给出了一个完全不准确的答案。

### 3. 知识局限性

正如我们已经读到的，LLM 已经在来自各种来源的大量数据上进行了训练，包括公开互联网。它们对非公开信息一无所知，例如内部公司文件、客户信息、产品文档等。因此，不能期望 LLM 对任何关于它们的问题做出回应。如果我直接通过 ChatGPT 询问 GPT 4o 关于订单状态，它无法回答，因为它没有这方面的信息。

![来源：作者在其[`chat.openai.com`](https://chat.openai.com)账户上的截图](../Images/093f7537c5f820bab39701b7c64f40d9.png)

来源：作者在其[`chat.openai.com`](https://chat.openai.com)账户上的截图

如果系统产生了幻觉并给出了错误的回答，情况可能会更糟。

* * *

实践者期望 AI 是**全面的**，即知道一切，**最新的**，即跟上趋势，并且每次都**正确**。然而，这些局限性引起了很大的关注，批评者迅速否定了大型语言模型的应用性。

![生成式 AI 的期望与现实（来源：作者图片）](img/92f6234df7e3caa0aa6106b7742d038f.png)

生成式 AI 的期望与现实（来源：作者图片）

* * *

## 检索增强生成的承诺

结果表明，上述限制可以通过一个相对简单的方法来解决。如果你能找到一种方法向 LLM 提供信息来源，LLM 就能够处理这些信息并生成准确的结果。继续以我们的斯坦利杯决赛为例，如果你在提示中粘贴[维基百科上斯坦利杯文章的引言部分](https://en.wikipedia.org/wiki/2024_Stanley_Cup_Finals)，ChatGPT 就能给出正确的答案。

![上下文就是你需要的所有东西（来源：作者图片）](img/aa91fe30f11f54a831b036b96f2346f3.png)

上下文就是你需要的所有东西（来源：作者图片）

这并不令人惊讶，因为大型语言模型（LLM）以其语言处理能力而闻名。[上面的例子可能看起来有些幼稚，但这正是检索增强生成（Retrieval Augmented Generation）的基本理念](https://mng.bz/jXJ9)。

> 如果你向 LLM 提供上下文，LLM 将生成符合全面性、时效性和正确性期望的事实性回答。

挑战在于以编程方式执行这个想法，以规模和效率允许用户从系统中提取价值。

### 1. 什么是 RAG？

如其名所示，检索增强生成，分为三个步骤...

+   **检索**与用户提示相关的信息，来自 LLM 之外的数据源

+   **增强**用户提示，将外部信息作为输入传递给 LLM

+   然后，LLM **生成**一个更准确的结果。

![检索增强生成（来源：作者图片）](img/453c697b6c0fbde96eb6bcb5fa9b19b7.png)

检索增强生成（来源：作者图片）

RAG 的简单定义可以是——

> 从外部数据源检索与用户提示相关的信息，将其作为输入增强 LLM，从而使得 LLM 能够生成准确回答的技术被称为**[检索增强生成](https://www.manning.com/books/a-simple-guide-to-retrieval-augmented-generation?utm_source=kimothi&utm_medium=affiliate&utm_campaign=book_kimothi&a_aid=kimothi&a_bid=bf40dff6&chan=mm_linkedin)**

### 2. RAG 是如何工作的？

要执行 RAG 的想法，向 LLM 提供外部信息的访问权限是重要的。为了实现这一点，一个**持久性知识库**成为 RAG 系统的一个基本组成部分。这个知识库作为系统的**非参数记忆**，可以从其中搜索和检索信息以提供给 LLM。*以下图示说明了 RAG 系统的实时交互步骤。*

![非参数记忆的创建是任何 RAG 系统的关键先决条件（来源：作者图片）](img/7af9528f468b922d149f4d8db7e56fe3.png)

非参数记忆的创建是任何 RAG 系统关键的前提条件（来源：作者图片）

要创建 RAG 系统，两个管道特性是核心——

+   索引管道为 RAG 系统创建知识库。

+   生成管道促进与知识库的实时交互。

### 3. 索引管道——为 RAG 系统创建知识库。

如果来自不同来源的信息——

+   收集在单一位置，RAG 启用系统将运行得最好。

+   以单一格式存储。

+   将信息分解成小块。

由于外部数据源的性质不同，需要创建一个综合的知识库。为了解决这个问题，我们需要采取一系列步骤来创建和维护一个结构良好的知识库。这同样是一个五个步骤的过程，如下所示。

1.  连接到之前识别的外部来源。

1.  从这些文档中提取文档并解析文本。

1.  将长篇文本拆分成更小的、可管理的部分。

1.  将这些小块信息转换成合适的格式。

1.  存储这些信息。

这些促进知识库创建的步骤构成了**索引管道**。

![索引管道覆盖创建 RAG 知识库的步骤](img/7e645bda303f6950f85636de12a97c72.png)

索引管道覆盖创建 RAG 知识库的步骤。

为了完成这五个步骤，索引管道由四个组件组成——

+   **数据加载**组件：连接到外部来源，提取并解析数据。下面的代码展示了使用 LangChain 的文档加载器加载外部 URL。

```py
#Installing bs4 package
%pip install bs4==0.0.2 --quiet

#Importing the AsyncHtmlLoader
from langchain_community.document_loaders import AsyncHtmlLoader

#This is the url of the wikipedia page on the 2023 Cricket World Cup
url="https://en.wikipedia.org/wiki/2023_Cricket_World_Cup"

#Invoking the AsyncHtmlLoader
loader = AsyncHtmlLoader (url)

#Loading the extracted information
data = loader.load()

#Install html2text
%pip install html2text==2024.2.26 –quiet

#Import Html2TextTransformer
from langchain_community.document_transformers import Html2TextTransformer

#Assign the Html2TextTransformer function
html2text = Html2TextTransformer()

#Call transform_documents
data_transformed = html2text.transform_documents(data)

print(data_transformed[0].page_content)
```

+   **数据拆分**组件：将大块文本拆分成更小的、可管理的部分。下面的代码展示了文本拆分或“分块”的过程。

```py
#Installing lxml
%pip install lxml==5.2.2 --quiet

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

from langchain_text_splitters import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000, chunk_overlap=200
)

chunks = text_splitter.split_documents(html_header_splits)
```

在这里了解更多关于分块的需求和技术——

> [**分解它：更好的 RAG 分块技术**](https://towardsdatascience.com/breaking-it-down-chunking-techniques-for-better-rag-3fd288bf25a0)

+   **数据转换**组件：将文本数据转换成更合适的格式。下面的代码使用预训练的嵌入模型将文本数据转换为向量形式。

```py
# Install the Sentence Transformers library
%pip install sentence_transformers ==2.7.0 --quiet

# Import HuggingFaceEmbeddings from embeddings library
from langchain_community.embeddings import HuggingFaceEmbeddings

# Instantiate the embeddings model. The embeddings model_name can be changed as desired
embeddings = HuggingFaceEmbeddings(model_name="sentence-transformers/all-MiniLM-l6-v2")

# Create embeddings for all chunk
chunk_embedding = embeddings.embed_documents([chunk.page_content for chunk in chunks])
```

你可以在这里了解更多关于嵌入的信息——

> [**嵌入 - 上下文 AI 的蓝图**](https://pub.towardsai.net/embeddings-the-blueprint-of-contextual-ai-e72f6781028f)

+   **存储**组件：将数据存储以创建系统的知识库。FAISS（Facebook AI 相似性搜索）是一个用于存储和检索向量嵌入的索引。

```py
# Install FAISS-CPU
%pip install faiss-cpu==1.8.0 --quiet

# Import FAISS class from vectorstore library
from langchain_community.vectorstores import FAISS

# Import OpenAIEmbeddings from the library
from langchain_openai import OpenAIEmbeddings

# Set the OPENAI_API_KEY as the environment variable
import os
os.environ["OPENAI_API_KEY"] = <YOUR_API_KEY>

# Chunks from Section 3.3
chunks=chunks

# Instantiate the embeddings object
embeddings=OpenAIEmbeddings(model="text-embedding-3-large")

# Create the database
db=FAISS.from_documents(chunks,embeddings)
```

为了实际应用，索引管道是一个离线或异步管道。这意味着索引管道在用户提问时不会实时激活——相反，它是预先创建的，并定期更新。

你可以在这些文章中了解更多关于生成管道的信息——

> [**从 LLM 中获得最大收益：构建检索增强生成知识脑**](https://pub.towardsai.net/getting-the-most-from-llms-building-a-knowledge-brain-for-retrieval-augmented-generation-3c1568667742)

### 4. 生成管道 – 生成上下文 LLM 响应

为了利用这个知识库进行准确和上下文相关的响应，创建了一个包括检索、增强和生成步骤的生成管道。当用户提供输入时，生成管道负责提供上下文响应。检索器从知识库中搜索最合适的信息。用户问题通过这些信息进行增强，并作为输入传递给 LLM 以生成最终响应。

![生成管道概述，包含三个组件，即检索、增强和生成](img/33bd221efc4317971d820258a009f14b.png)

生成管道概述，包含三个组件，即检索、增强和生成

生成管道由三个组件组成 –

+   **检索器**：负责从存储中搜索和获取信息。以下是在索引管道中创建的 FAISS 索引加载后简单检索器的代码片段。

```py
# Install the langchain openai library
%pip install langchain-openai==0.1.6

# Install the FAISS CPU library
%pip install faiss-cpu==1.8.0.post1

# Import FAISS class from vectorstore library
from langchain_community.vectorstores import FAISS

# Import OpenAIEmbeddings from the library
from langchain_openai import OpenAIEmbeddings

# Set the OPENAI_API_KEY as the environment variable
import os
os.environ["OPENAI_API_KEY"] = <YOUR_API_KEY>

# Instantiate the embeddings object
embeddings=OpenAIEmbeddings(model="text-embedding-3-large")

# Load the database stored in the local directory
db=FAISS.load_local("../../Assets/Data", embeddings, allow_dangerous_deserialization=True)

# Original Question
query = "Who won the 2023 Cricket World Cup?"

# Ranking the chunks in descending order of similarity
docs = db.similarity_search(query)
```

你可以在此处了解更多关于检索器的信息 –

> [**RAG 价值链：大型语言模型信息增强中的检索策略**](https://generativeai.pub/rag-value-chain-retrieval-strategies-in-information-augmentation-for-large-language-models-3a44845e1e26)

+   **提示管理**：允许通过检索信息来增强原始提示。以下是一个增强提示的示例，其中包含查询和检索到的上下文。

```py
# Creating the prompt
augmented_prompt=f"""

Given the context below answer the question.

Question: {query} 

Context : {retrieved_context}

Remember to answer only based on the context provided and not from any other source. 

If the question cannot be answered based on the provided context, say I don't know.

"""
```

+   **LLM 设置**：负责生成对输入的响应。以下是通过将增强提示传递给 OpenAI gpt-4o 模型进行的生成示例。

```py
# Importing the OpenAI library
from openai import OpenAI

# Instantiate the OpenAI client
client = OpenAI()

# Make the API call passing the augmented prompt to the LLM
response = client.chat.completions.create(
  model="gpt-4o",
  messages= [
    {"role": "user", "content": augmented_prompt}
    ]
)

# Extract the answer from the response object
answer=response.choices[0].message.content

print(answer)
```

* * *

上面的代码片段以及本博客中的其余部分可在以下 GitHub 仓库中找到。

![`github.com/abhinav-kimothi/A-Simple-Guide-to-RAG`](img/d28d11dd3f8a0e301d55003b5c90a153.png)

[`github.com/abhinav-kimothi/A-Simple-Guide-to-RAG`](https://github.com/abhinav-kimothi/A-Simple-Guide-to-RAG)

> [**GitHub – abhinav-kimothi/A-Simple-Guide-to-RAG：此存储库是示例的源代码**](https://github.com/abhinav-kimothi/A-Simple-Guide-to-RAG)

* * *

就这样！通过向 LLM 提供 LLM 未训练过的信息，我们创建了一个可以回答任何问题、引用来源（如果需要）且不太容易产生幻觉的系统。

![RAG 通过创建一个几乎无限的内存来提高用户对 LLM 响应的信心（来源：作者图片）](img/901a93be8f124a8568f33ecf01904312.png)

RAG 通过创建一个几乎无限的内存来提高用户对 LLM 响应的信心（来源：作者图片）

* * *

## 系统现在是否足够好了？

我们迄今为止所讨论的内容可以被称为 RAG 的天真实现。天真 RAG 可能会受到不准确性的影响。它可能在正确检索和排序信息方面效率低下。LLM 可以忽略检索到的信息，仍然进行幻觉。构建 PoC RAG 管道并不特别复杂。通过在有限数量的示例上进行简短的训练和验证即可实现。然而，为了增强其鲁棒性，在准确反映生产用例的数据集上进行彻底测试是必不可少的。RAG 管道可能会出现自己的幻觉。这可能是由于 –

+   检索器未能检索整个上下文或检索了无关的上下文

+   尽管提供了上下文，LLM 仍然不考虑它

+   LLM 不是回答查询，而是从上下文中选择无关信息

![RAG 系统可能会出现自己的幻觉（来源：作者图片）](img/42730a0dd40abd6d39e086f6b9d452af.png)

RAG 系统可能会出现自己的幻觉（来源：作者图片）

检索和生成是两个需要从评估角度特别关注的流程。这是因为这两个步骤会产生可评估的输出。（虽然索引和增强会影响输出，但它们本身并不产生可衡量的结果）我们可以对这两个流程提出一些问题，例如 –

**检索** –

+   从知识库中检索上下文的效果如何？

+   这与查询相关吗？

+   有多少噪音（无关信息）存在？

**生成** –

+   生成的响应有多好？

+   响应是否基于提供的上下文？

+   响应与查询相关吗？

* * *

RAG 评估有三个关键推动因素 – 框架、基准和指标。

**框架**是设计用来促进评估的工具，它提供了评估过程的自动化和数据生成。它们通过提供一个结构化的环境来测试 RAG 系统的不同方面，从而简化评估过程。它们是灵活的，可以适应不同的数据集和指标。

**基准**是标准化的数据集及其评估指标，用于衡量 RAG 系统的性能。基准为比较不同的 RAG 方法提供了一个共同的基础。基准通过考虑一组固定的任务及其评估标准来确保评估的一致性。例如，HotpotQA 侧重于多跳推理和检索能力，使用精确匹配和 F1 分数等指标。基准用于建立性能基线并识别特定任务或领域的优势/劣势

开发者可以使用框架将评估集成到他们的开发过程中，并使用基准来比较他们的开发与既定标准。框架和基准都计算**指标**，这些指标专注于检索和 RAG 质量评分。我们将在下一节讨论指标，然后再讨论基准和框架。

## RAG 评估的“三冠王”

在 RAG 评估的讨论中，普遍存在三个质量评分维度。这些质量评分衡量检索和生成的质量。

1.  **上下文相关性**：这个维度评估检索到的信息或上下文与用户查询的相关程度。它计算从知识库中检索上下文的精确度和召回率等指标。

1.  **答案忠实度**（也称为扎根性）：这个维度评估系统生成的答案是否使用了检索到的信息。

1.  **答案相关性**：这个维度评估系统生成的答案与原始用户查询的相关程度。

![RAG 评估的三元组（来源：灵感来自 https://truera.com/ai-quality-education/generative-ai-rags/what-is-the-rag-triad/）](img/a721fdd3f2a1b2b25bd2cec6ba0721e8.png)

RAG 评估的三元组（来源：灵感来自[`truera.com/ai-quality-education/generative-ai-rags/what-is-the-rag-triad/`](https://truera.com/ai-quality-education/generative-ai-rags/what-is-the-rag-triad/)))

让我们更详细地看看这些内容。

### **1. 上下文相关性 – 介于检索到的信息（上下文）和用户查询（提示）之间**

被检索器搜索和检索的信息是否与用户提出的问题最相关？检索到不相关信息的结果是，无论 LLM 有多好，如果增强的信息不好，响应将是不理想的。

被检索到的上下文应只包含与查询或提示相关的信息。为了评估上下文的相关性，定义了一个指标‘S’。‘S’是指检索到的上下文中与回答查询或提示相关的句子数量。

![](img/5f187b33bd043bcf39be0bb319a90d5e.png)![上下文相关性评估检索到的信息与查询的相关程度（来源：作者图片）](img/afeae4b01f6a2601ea726d05d7205b29.png)

上下文相关性评估检索到的信息与查询的相关程度（来源：作者图片）

### 2. 答案忠实度：**介于最终响应（答案）和检索到的信息（上下文）之间**

LLM 在生成响应时是否考虑了所有检索到的信息？尽管 RAG 旨在减少幻觉，但系统可能仍然会忽略检索到的信息。

忠实度首先识别回答中提出的“断言”数量，并计算这些“断言”在上下文中存在的比例。

![图片](img/f4f13de85e547e8ac0df5f3f2cfb885b.png)![回答忠实度评估生成的回答与检索上下文的接近程度（来源：作者图片）](img/b9a77087dd2bebb9c7479202d4c91494.png)

回答忠实度评估生成的回答与检索上下文的接近程度（来源：作者图片）

忠实度不是事实准确性的完整衡量标准，但它只评估对上下文的扎根程度。

忠实度的逆指标是**幻觉率**，它可以计算响应中生成的断言在检索上下文中不存在的比例。

与忠实度相关的另一个指标是**覆盖率**。覆盖率衡量上下文中相关断言的数量，并计算生成回答中存在的相关断言的比例。这衡量了检索段落中的相关信息有多少被包含在生成的答案中。

![图片](img/a60ab35d15e75cdefb1e668bbb65d48b.png)

### **3. 回答相关性：最终回答（答案）与用户查询（提示）之间**

最终的回答是否与用户最初提出的问题一致？为了评估系统的整体有效性，需要评估最终回答与原始问题的相关性。

对于这个指标，可以为初始查询或提示生成一个回答。为了计算分数，然后提示 LLM 为生成的回答生成多个问题。然后计算这些问题和原始问题之间的平均余弦相似度。其概念是，如果答案正确地回答了初始问题，LLM 应该从中生成与之匹配的问题。

![图片](img/481de2d22dd0622dd07a37a154483583.png)![答案相关性是通过原始问题和合成问题之间余弦相似度的平均值来计算的。（来源：作者图片）](img/de7245ef83804aa9e51149059c545e8e.png)

答案相关性是通过原始问题和合成问题之间余弦相似度的平均值来计算的。（来源：作者图片）

这三个指标及其衍生指标构成了 RAG 质量评估的核心。这三个指标相互关联，有时会涉及权衡。高上下文相关性通常会导致更高的忠实度，因为系统可以访问更多相关信息。然而，高忠实度并不总是保证高答案相关性。一个系统可能忠实地复制检索段落中的信息，但未能直接回答查询。在不考虑忠实度的前提下优化答案相关性可能会导致看似合适的回答，但包含幻觉或错误信息。

## **理解检索指标**

虽然 RAG 评估的三要素全面地审视了整个 RAG 系统，但单独评估检索组件也是值得追求的。检索指标不仅用于 RAG，而且在各种其他应用领域都有适用性，如网络和搜索引擎、电子商务产品搜索和个性化推荐、社交媒体广告检索、归档系统、数据库、虚拟助手等。 

![检索质量是 RAG 管道的第一个故障点（来源：作者图片）](img/4bea792f8fbe0fe731f691945ec92aa0.png)

检索质量是 RAG 管道（来源：作者图片）的第一个故障点。

主要的检索评估指标包括准确率、精确度、召回率、F1 分数、平均倒数排名（MRR）、平均平均精度（MAP）和归一化折现累积增益（nDCG）。下表总结了这些指标。

![信息检索指标及其适用性的总结](img/f0109f25d2bd8fb96cbd68b0d1a16557.png)

信息检索指标及其适用性的总结

我已经详细介绍了这些指标。如果您想了解更多信息，请阅读以下博客。

> [**7 个检索指标，以构建更好的 RAG 系统**](https://pub.towardsai.net/7-retrieval-metrics-for-better-rag-systems-f04c098abbe7)

***

我们讨论的大多数指标都涉及相关文档的概念。例如，精确度是检索到的相关文档数除以检索到的总文档数。随之而来的问题是——一个人如何确定一个文档是相关的？

简单的答案是人工评估方法。主题专家查看文档并确定相关性。人工评估引入了主观性，因此人工评估是由专家小组而不是个人进行的。但人工评估在规模和成本方面是有限的。

任何能够可靠地建立相关性的数据，因此变得极其有用。真实信息是已知为真实或正确的信息。在 RAG 和生成式 AI 领域，真实信息是一组准备好的提示-上下文-响应或问题-上下文-响应示例，类似于监督机器学习中的标记数据。为您的知识库创建的真实信息数据可用于评估您的 RAG 系统。

如何创建真实数据？它可以被视为一次性的练习，其中一组专家创建这些数据。然而，从文档中手动生成数百个 QCA（问题-上下文-答案）样本可能既耗时又费力。此外，如果知识库是动态的，真实数据也需要更新。由人类创建的问题可能面临挑战，难以达到全面评估所需的复杂程度，这可能会影响评估的整体质量。

大型语言模型可以用来解决这些挑战。合成数据生成使用 LLM 从知识库中的文档生成多样化的问题和答案。LLM 可以根据知识库中的文档提示创建各种问题，如简单问题、多上下文问题、条件问题、推理问题等。

* * *

## 交易工具 - RAG 评估框架

框架为 RAG 评估提供了一个结构化的方法。它们可以用来自动化评估过程。一些框架甚至可以帮助生成合成真实数据。虽然新的评估框架将持续被引入，但我们将以 RAGAs 作为一个示例框架。

## **聚焦 RAGAs（检索增强生成评估）**

检索增强生成评估或 RAGAs 是由 Exploding Gradients 开发的一个框架，它评估 RAG 系统的检索和生成组件，而不依赖于大量的人工标注。RAGAs 有助于——

+   合成生成一个测试数据集，可以用来评估 RAG 管道

+   使用指标来衡量管道的性能

+   监控生产中的应用质量

### 1. 合成测试数据集生成（真实数据）

我们讨论了创建一个真实数据集以进行评估的必要性。虽然这可以手动创建，但 RAGAs 提供了从知识库中的文档生成此数据集的功能。

RAGAs 使用一个 LLM 来完成这项工作。它分析知识库中的文档，并使用 LLM 从知识库的块中生成种子问题。这些问题基于知识库中的文档块，这些块作为问题的上下文。另一个 LLM 用于生成这些问题的答案。这就是它如何根据知识库中的文档生成问题-上下文-答案数据的方式。RAGAs 还有一个进化模块，可以创建更难的问题，如多上下文、推理、条件等，以进行更全面的评估

![使用 RAGAs 生成合成真实数据](img/6827dca2c29447a7391f33fc8532c197.png)

使用 RAGAs 生成合成真实数据

下面的示例从 2023 年板球世界杯的维基百科页面创建了一个合成数据集。

```py
#Importing the AsyncHtmlLoader
from langchain_community.document_loaders import AsyncHtmlLoader

#This is the url of the wikipedia page on the 2023 Cricket World Cup
url="https://en.wikipedia.org/wiki/2023_Cricket_World_Cup"

#Instantiating the AsyncHtmlLoader
loader = AsyncHtmlLoader (url)

#Loading the extracted information
data = loader.load()

from langchain_community.document_transformers import Html2TextTransformer

#Instantiate the Html2TextTransformer function
html2text = Html2TextTransformer()

#Call transform_documents
data_transformed = html2text.transform_documents(data)

# Import necessary libraries
from ragas.testset.generator import TestsetGenerator
from ragas.testset.evolutions import simple, reasoning, multi_context
from langchain_openai import ChatOpenAI, OpenAIEmbeddings

# Instantiate the models
generator_llm = ChatOpenAI(model="gpt-4o-mini")
critic_llm = ChatOpenAI(model="gpt-4o-mini")
embeddings = OpenAIEmbeddings()

# Create the TestsetGenerator
generator = TestsetGenerator.from_langchain(
    generator_llm,
    critic_llm,
    embeddings
)

# Call the generator
testset = generator.generate_with_langchain_docs(
data_transformed, 
test_size=20, 
distributions={ 
simple: 0.5, 
reasoning: 0.25, 
multi_context: 0.25}
)
```

### 2. 重建 RAG 管道

从上面创建的测试数据集中，我们将使用 *问题* 和 _ 真实* 信息。我们将把 *问题* 传递给我们的 RAG 管道并生成 *答案*。我们将比较这些 *答案* 与 _ 真实* 信息以计算评估指标。首先，让我们重新创建我们的 RAG 管道

```py
## Retrieval Function

# Import FAISS class from vectorstore library
from langchain_community.vectorstores import FAISS

# Import OpenAIEmbeddings from the library
from langchain_openai import OpenAIEmbeddings

def retrieve_context(query, db_path):
    embeddings=OpenAIEmbeddings(model="text-embedding-3-large")

 # Load the database stored in the local directory
    db=FAISS.load_local(db_path, embeddings, allow_dangerous_deserialization=True)

    # Ranking the chunks in descending order of similarity
    docs = db.similarity_search(query)
    # Selecting first chunk as the retrieved information
    retrieved_context=docs[0].page_content

    return str(retrieved_context)

## Augmentation Function

def create_augmeted(query, db_path):

    retrieved_context=retrieve_context(query,db_path)

    # Creating the prompt
    augmented_prompt=f"""

    Given the context below answer the question.

    Question: {query} 

    Context : {retrieved_context}

    Remember to answer only based on the context provided and not from any other source. 

    If the question cannot be answered based on the provided context, say I don't know.

    """

    return retrieved_context, str(augmented_prompt)

## RAG function

# Importing the OpenAI library
from openai import OpenAI

def create_rag(query, db_path):

    augmented_prompt=create_augmeted(query,db_path)

    # Instantiate the OpenAI client
    client = OpenAI()

    # Make the API call passing the augmented prompt to the LLM
    response = client.chat.completions.create(
    model="gpt-4o",
    messages= [
        {"role": "user", "content": augmented_prompt}
    ]
    )

    # Extract the answer from the response object
    answer=response.choices[0].message.content

    return retrieved_context, answer
```

### 3. 评估

我们将首先使用我们的 RAG 管道生成合成测试数据中的问题的答案。然后，我们将比较这些答案与真实答案。我们首先生成答案

```py
# Create Lists for Questions and Ground Truths from testset
questions_list=testset.to_pandas().question.to_list()
gt_list=testset.to_pandas().ground_truth.to_list()

answer_list=[]
context_list=[]

# Iterate through the testset to generate response for questions
for record in testset.test_data:

# Call the RAG function
rag_context, rag_answer=create_rag(record.question,db_path)
ground_truth=record.ground_truth
answer_list.append(rag_answer)
context_list.append([rag_context])

# Create dictionary of question, answer, context and ground truth
data_samples={
    'question':questions_list,
    'answer':answer_list,
    'contexts': context_list,
    'ground_truth':gt_list
}
```

对于 RAGAs，评估集需要以 Dataset 格式。Dataset 是来自 HuggingFace 的轻量级库。

```py
# Import the Datasets library
from datasets import Dataset

# Create Dataset from the dictionary
dataset = Dataset.from_dict(data_samples)

#Import all the libraries
from ragas import evaluate

from ragas.metrics import (
    answer_relevancy,
    faithfulness,
    context_recall,
    context_precision,
    context_entity_recall,
    answer_similarity,
    answer_correctness
)

from ragas.metrics.critique import (
    harmfulness, 
    maliciousness, 
    coherence, 
    correctness, 
    conciseness
)

# Calculate the metrics for the dataset 

result = evaluate(
    dataset,
    metrics=[
        context_precision,
        faithfulness,
        answer_relevancy,
        context_recall,
        context_entity_recall,
        answer_similarity,
        answer_correctness,
        harmfulness, 
        maliciousness, 
        coherence, 
        correctness, 
        conciseness

    ],
)
```

结果看起来像

```py
{
    "context_precision": 0.749999999925,
    "faithfulness": 0.39583333333333337,
    "answer_relevancy": 0.5376135644777853,
    "context_recall": 0.6,
    "context_entity_recall": 0.4677380943262032,
    "answer_similarity": 0.8603128301847682,
    "answer_correctness": 0.5283911977374367,
    "harmfulness": 0.0,
    "maliciousness": 0.1,
    "coherence": 0.5,
    "correctness": 0.55,
    "conciseness": 0.55
}
```

您还可以访问 [RAGAs 的官方文档](https://docs.ragas.io/en/stable/) 获取更多信息。RAGAs 计算了一组有助于评估 RAG 管道质量的指标。RAGAs 使用 LLM 来执行这个相对主观的任务。例如，为了计算给定问题-上下文-答案记录的忠实度，RAGAs 首先将答案分解成简单的陈述。然后，对于每个陈述，它都会询问 LLM 该陈述是否可以从上下文中推断出来。LLM 提供了 0 或 1 的响应，并附上原因。这个过程会重复几次。最后，忠实度被计算为 LLM 判断为忠实（即 1）的陈述的比例。使用基于 LLM 的方法还计算了其他几个指标。这种在评估任务中使用 LLM 的方法也被称为 [LLM 作为裁判](https://arxiv.org/abs/2306.05685) 方法。这里的一个重要观点是，这种评估的准确性也取决于用作裁判的 LLM 的质量。

虽然 RAGAs 获得了普及，但还有其他框架，如 [ARES](https://github.com/stanford-futuredata/ARES)，[TruLens](https://www.trulens.org/)，[DeepEval](https://docs.confident-ai.com/)，[RAGChecker](https://github.com/amazon-science/RAGChecker) 等，这些框架也得到了 RAG 开发者的认可。框架提供了一种标准化的方法来自动化评估您的 RAG 管道。您选择的评估框架应取决于您的用例需求。对于快速且易于理解的评估，RAGAs 可能是您的选择。对于跨多个领域和问题类型的鲁棒性，ARES 可能更适合。大多数专有服务提供商（向量数据库、LLM 等）都有自己的评估功能，您可以使用。您也可以开发自己的指标。

## 基准测试 – 您的 RAG 系统如何？

基准是标准化的数据集，其评估指标用于衡量 RAG 系统的性能。基准为比较不同的 RAG 方法提供了一个共同的基础。通过考虑一组固定的任务及其评估标准，基准确保了评估的一致性。RAG 基准是一组标准化任务，以及一个用于比较不同 RAG 系统在检索相关信息和生成准确响应效率的数据集。自 2023 年 RAG 开始流行以来，基准的创建数量激增，但在此之前就已经有用于问答任务的基准。下表总结了流行的 RAG 基准。

![图片](img/395bddbb9fae9c9a97a37050aea8bedb.png)

## RAG 评估中的局限性和最佳实践

在用于评估 RAG 的框架和基准方面已经取得了很大进展。评估的复杂性源于检索和生成组件之间的相互作用。在实践中，对人类判断的依赖性很大，这些判断是主观的，难以扩展。以下是一些常见挑战和一些指导方针，以帮助应对这些挑战。

### 缺乏标准化指标

对于评估 RAG 系统最佳指标的问题，尚未达成共识。在检索方面，通常测量精确度、召回率和 F1 分数，但这些指标并不能完全捕捉生成响应的细微差别。同样，常用的生成指标如 BLEU、ROUGE 等，也无法完全捕捉 RAG 所需的上下文感知能力。使用针对 RAG 特定的指标，如答案相关性、上下文相关性和忠实度进行评估，可以引入 RAG 评估所需的必要细微差别。然而，即使是这些指标，也没有标准的计算方法，每个框架都引入了自己的方法。

**最佳实践**：比较不同框架在 RAG 特定指标上的结果。有时，根据用例更改计算方法可能是合理的。

### 过度依赖 LLM 作为评判者

RAG 特定指标（在 RAGAs、ARES 等）的评估依赖于使用 LLM 作为评判者。LLM 被提示或微调以将响应分类为相关或不相关。这增加了 LLM 执行此任务的能力复杂性。可能对于您特定的文档和知识库，LLM 在评判方面可能不太准确。另一个问题是自我参照问题。如果评判 LLM 与您的系统中的生成 LLM 相同，可能会得到更有利的结果。

**最佳实践**：从评判 LLM 中抽取几个结果，并评估这些结果是否与通常理解的商业实践一致。为了避免自我参照问题，确保使用与生成 LLM 不同的评判 LLM。如果使用多个评判 LLM 并汇总其结果，也可能有所帮助。

### 缺乏用例主观性

大多数框架在评估方面采用通用方法。它们可能无法捕捉到与你的用例相关的任务的客观性质（内容生成与聊天机器人、问答等）。

**最佳实践**：关注特定用例的指标来评估质量、连贯性、实用性等。通过用户反馈、众包或专家评分等技术，将人工判断融入你的工作流程中。

### 基准是静态的

大多数基准是静态的，并且没有考虑到信息的演变性质。RAG 系统需要适应实时信息的变化，而这目前还没有得到有效的测试。缺乏对 RAG 模型如何随时间从新数据中学习和适应的评估。大多数基准是领域无关的，这可能无法反映你特定领域 RAG 系统的性能。

**最佳实践**：使用针对你领域定制的基准。基准的静态性质是有限的。不要过度依赖基准，并使用定期更新的数据来补充基准的使用。

### 可扩展性和成本

评估大规模 RAG 系统比评估基本的 RAG 管道更复杂。它需要大量的计算资源。基准和框架通常也不考虑像延迟和效率这样的指标，这些对于实际应用至关重要。

**最佳实践**：在评估时仔细采样测试案例。融入工作流程来衡量延迟和效率。

* * *

在这篇博客文章中，我们全面探讨了评估指标、框架和基准，这些将帮助你评估 RAG 管道。我们使用了 RAGAS 来评估我们一直在构建的管道。你现在已经熟悉了使用索引管道创建 RAG 知识脑，使用生成管道实现实时交互，并使用框架和基准评估你的 RAG 系统。

你在评估 RAG 时使用了哪些其他评估标准？你对 RAG 的经验如何？请告诉我。

* * *

这篇博客基于书籍 "[A Simple Guide to Retrieval Augmented Generation](https://mng.bz/jXJ9)" 的信息。如果你对了解更多关于 RAG 的内容感兴趣，请订阅早期访问。

> [**A Simple Guide to Retrieval Augmented Generation**](https://mng.bz/jXJ9)

* * *

*嗨！我是 Abhinav。*

*如果你是关注生成式 AI 和大型语言模型的人，让我们在 LinkedIn 上建立联系 – [`www.linkedin.com/in/abhinav-kimothi/`](https://www.linkedin.com/in/abhinav-kimothi/)*

* * *

阅读我的其他博客 –

> [**Breaking It Down : Chunking Techniques for Better RAG**](https://towardsdatascience.com/breaking-it-down-chunking-techniques-for-better-rag-3fd288bf25a0)
> 
> [**生成式 AI 术语 – 一个帮助你入门的演变分类法**](https://pub.towardsai.net/generative-ai-terminology-an-evolving-taxonomy-to-get-you-started-4ca487bfe2d8)
> 
> [**从 LLMs 中获取最大收益：构建用于检索增强生成的知识大脑**](https://pub.towardsai.net/getting-the-most-from-llms-building-a-knowledge-brain-for-retrieval-augmented-generation-3c1568667742)
