# 5 种经过验证的查询翻译技术，以提升您的 RAG 性能

> 原文：[`towardsdatascience.com/5-proven-query-translation-techniques-to-boost-your-rag-performance-47db12efe971`](https://towardsdatascience.com/5-proven-query-translation-techniques-to-boost-your-rag-performance-47db12efe971)

![由 travelnow.or.crylater 在 Unsplash 上的照片](img/aea071b59aad955c1b0c3d3de726efcb.png)

由[travelnow.or.crylater](https://unsplash.com/@travelnow_or_crylater?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

你不可能比假设用户会向 LLM 提出完美的问题更错了。与其直接执行，我们为什么不改进用户的问题？这就是查询翻译。

我们开发了一个应用程序，允许用户查询我们公司生产的所有文档。这些包括 PPT、项目提案、进度更新、交付物、文档等。这很了不起，因为过去许多类似的尝试都失败了。多亏了 RAG，这次前景非常看好。

我们进行了一次演示，每个人都兴奋地想要使用它。最初的推广是为一小批精选的员工。但我们注意到的情况并不那么令人兴奋。

这原本预计将改变我们的工作方式。但大多数用户只试用了这个应用程序几次，后来再也没有使用过。他们就像对待学校孩子的玩具项目一样放弃了这个应用程序。

日志显示结果令人满意。然而，我们与真正使用该应用程序的用户交谈，以确定真正的问题。我们从中学到的经验让我们开始思考*查询翻译技术*来克服用户输入中的歧义。

这里有一个例子情况。

有一个用户对我们的一位客户“XYZ”建议收购的时尚相关业务感兴趣。他的输入是：“XYZ 合作伙伴完成了哪些与时尚相关的收购？”应用程序搜索了我们的交付 PPT，并列出了一打公司的名单。然而，这个名单与用户期望的太不同了。XYZ 合作伙伴已经收购了（比如说）7 家时尚商店。但我们得到的名单上只有 4 家。这位既是用户也是测试员的人非常清楚已经进行了多少次收购。

没有什么好奇怪的，人们停止使用这个工具了。但是，多亏了逐步淘汰的推广技术，失去的信任是可以恢复的。

我们对应用程序进行了一系列更改以解决这个问题。一个关键更新是查询翻译。

这篇文章旨在介绍我们的不同查询翻译技术，但不是深入探讨。例如，这些技术中的一些可以与提示技术（如少样本提示和思维链）结合使用，以获得更好的结果。然而，这些技术将在未来的另一篇文章中介绍。

> [**高级递归和后续检索技术，以提升 RAG 性能**](https://towardsdatascience.com/advanced-retrieval-techniques-for-better-rags-c53e1b03c183)

让我们逐一探索这些技术。但在那之前，这里有一个基本的 RAG 示例。

* * *

## 基本 RAG 示例

所有 RAG 应用至少会包含一个数据库，通常是向量存储和语言模型。RAG 的基本理念很简单。在 LLM 使用其先验知识回答用户问题之前，它会搜索数据库以获取上下文信息，并生成更准确的回答。

下图展示了可能的最简单的 RAG 应用。

![基本 RAG 应用工作流程 - 图片由作者提供。](img/9919749f75f051447d7e2dc0196b9339.png)

基本 RAG 应用工作流程 - 图片由作者提供。

在简单的 RAG 应用中，只有一个与您的 LLM 模型进行通信。这可以是 [OpenAI GPT 模型](https://platform.openai.com/docs/models)、[Cohere](https://cohere.com/)，甚至是您本地托管的模型。

下面的代码实现了图中的步骤。我们将以此为基础构建本文中其他技术。

```py
# This is to securely load our secrets
from dotenv import load_dotenv
load_dotenv()

# 1\. Load the content
# -----------------------------------------
import bs4
from langchain_community.document_loaders import WebBaseLoader

loader = WebBaseLoader(
    web_paths=("https://docs.djangoproject.com/en/5.0/topics/performance/",),
    bs_kwargs=dict(
        parse_only=bs4.SoupStrainer(
            id="docs-content"
        )
    ),
)
doc_content = loader.load()

# 2\. Indexing
# -----------------------------------------
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings

text_splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    chunk_size=1000, chunk_overlap=200
)
docs = text_splitter.split_documents(doc_content)

vector_store = Chroma.from_documents(documents=docs, embedding=OpenAIEmbeddings())
retriever = vector_store.as_retriever()

# 3\. LLM 
# -----------------------------------------
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(temperature=0.5)

# 4\. RAG Chain
# -----------------------------------------
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

prompt = """
Answer the question in the below context:
{context}

Question: {question}
"""

prompt_template = ChatPromptTemplate.from_template(prompt)

chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt_template
    | llm
    | StrOutputParser()
)

# 5\. Invoking the chain
# -----------------------------------------
response = chain.invoke(
    "How can I improve site speed?",
)

print(response) 
```

在上面的代码中，我们使用基于 Web 的加载器从 Django 的文档页面加载页面并将其存储在 Chroma 向量存储中。您可以用不同的 Web 页面、本地文本文件、PDF 等进行尝试，而不是文档页面。

由于我们没有使用复杂的检索技术，我们直接将检索器传递给最终的 RAG 链。在我们的后续技术中，我们将传递另一个检索器链而不是检索器本身。本文的其余部分将介绍我们如何构建检索链。

> [**6 个用于创建桌面、Web 和甚至移动应用的 Python GUI 框架。**](https://towardsdatascience.com/5-python-gui-frameworks-to-create-desktop-web-and-even-mobile-apps-c25f1bcfb561)

* * *

## 回退提示

> 生成与更广泛上下文不矛盾的连贯答案。

回退提示与基本 RAG 非常相似。我们不是向用户提出一个初始问题，而是使用更广泛的问题从数据库中检索文档。

广泛的问题比具体的问题捕获更多的上下文信息。因此，最终的 LLM 可以向用户提供更多有帮助的信息，这些信息不会与更广泛的上下文相矛盾。

当初始查询过于具体和详细但缺乏整体视角时，这通常很有用。

![回退提示工作流程 - 图片由作者提供。](img/d2cfda90e8d304a545327f051b285f1a.png)

回退提示工作流程 - 图片由作者提供。

这是回退提示的代码实现。请注意，我们使用了一个不同的，在基本 RAG 示例中我们传递了一个检索器本身。

```py
# 4\. RAG Chain
# -----------------------------------------
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

# 4.1 Step back prompting
step_back_prompt = """
You are an expert software engineer. 
Your task is to rephrase the given question into a more general form that is easier to answer.

# Example 1
Question: How to improve Django performance?
Output: what factors impact web app performance?

# Example 2
Question: How to optimize browser cache in Django?
Output: What are the different caching options?

Question: {question}
Output:
"""

step_back_prompt_template = ChatPromptTemplate.from_template(step_back_prompt)

retrieval_chain = step_back_prompt_template | llm | StrOutputParser() | retriever

# 4.2 RAG chain
prompt = """
Answer the question in the below context.
Your response should be comprehensive and not contradicted with the following context.
If the context is not relevant to the question, say "I don't know":
{context}

Question: {question}
"""

prompt_template = ChatPromptTemplate.from_template(prompt)

rag_chain = (
    {"context": retrieval_chain, "question": RunnablePassthrough()}
    | prompt_template
    | llm
    | StrOutputParser()
)
```

回退提示对于需要关键上下文的应用很有帮助。LLM 将为相关问题提供一致的答案。

## HyDE（假设文档嵌入）

> 生成具有相关来源的丰富上下文答案

HyDE 是一种最近流行起来的文档检索技术。其理念是利用 LLM 的先验知识生成一个文档。然后，该文档从向量存储中检索相关上下文。

HyDE 的一个良好用例是当用户经常使用通俗易懂的语言来描述问题时，但向量存储中的信息非常技术化。此外，LLM 的描述包含更多关键词以检索相关信息。

例如，一个像“10 种提高 Django 性能的方法”这样的查询将提供一个全面的答案，包括成本影响、缓存、压缩等。

![HyDE 文档检索过程 - 图片由作者提供。](img/9b61c5302f03a4468e5476133e67394a.png)

HyDE 文档检索过程 - 图片由作者提供。

这是上述图示的代码实现。这次，我只提供了使用 HyDE 重新创建检索链的片段。

```py
# 4.1 HyDE prompting
hyde_prompt = """
You're an AI language assistant. 
Your task is to generate a more broader version of the question below.
By doing so, you're helping the user with more information.
Don't explain the question. Only provide a more broader version of it.
Question: {question}
Output:
"""

hyde_prompt_template = ChatPromptTemplate.from_template(hyde_prompt)

retrieval_chain = hyde_prompt_template | llm | StrOutputParser() | retriever
```

> [**在生产中部署机器学习模型的 3 种方法**](https://towardsdatascience.com/3-ways-to-deploy-machine-learning-models-in-production-cdba15b00e)

## 多查询

> 通过克服基于距离的搜索，检索更多文档并获得更多相关答案。

多查询是一种帮助克服向量存储中基于距离的搜索问题的技术。大多数向量存储使用余弦相似度来检索向量化的文档。只要文档有一些合理的相似性，这种方法就很好用。然而，当基于距离的相似性不存在时，检索过程就会不足。

在多查询方法中，我们要求 LLM 创建相同查询的多个版本。例如，一个像“如何加快 Django 应用的速度”的查询将被翻译成另一个版本，“如何提高基于 Django 的 Web 应用的性能？”这些查询一起将从向量存储中检索到更多相关文档。

作为中间步骤，在我们将这些文档传递给最终的 RAG-LLM 之前，我们必须先取一个独特的文档列表。这是因为有很高的可能性，多个查询会检索到相同的文档。如果传递所有重复的文档，就会达到 LLM 的令牌阈值，而没有达到任何好的效果。

![多查询检索工作流程 - 图片由作者提供。](img/659e76c8b920c3651cd4de1283fcdfbb.png)

多查询检索工作流程 - 图片由作者提供。

代码实现还有一个额外的功能，可以去除文档中的重复内容。其余部分与其他方法相同。

```py
from langchain.load import loads, dumps

def get_unique_documents(documents: list[list]) -> list:
    # Flatten list of lists, and convert each Document to string
    flattened_docs = [dumps(doc) for sublist in documents for doc in sublist]
    # Get unique documents
    unique_docs = list(set(flattened_docs))
    # Return
    return [loads(doc) for doc in unique_docs]

# 4.1 Multi-query prompting
multi_query_prompt = """
You are an AI language model assistant. 
Your task is to create five versions of the user's question to fetch documents from a vector database. 
By offering multiple perspectives on the user's question, your goal is to assist the user in overcoming some of the restrictions of distance-based similarity search. 
Give these alternative questions, each on a new line.
Question: {question}
Output:
"""

multi_query_prompt_template = ChatPromptTemplate.from_template(multi_query_prompt)

retrieval_chain = (
    multi_query_prompt_template
    | llm
    | StrOutputParser()
    | (lambda x: x.split("n"))
    | retriever.map()
    | get_unique_documents
)
```

> [**我在几乎所有数据科学项目中使用的 5 个 Python 装饰器**](https://towardsdatascience.com/python-decorators-for-data-science-6913f717669a)

## RAG-Fusion

> 更相关的文档在答案中扮演更重要的角色

RAG 融合在文档检索方面类似于多查询。再次，我们要求 LLM 生成初始查询的不同版本。然后我们分别检索这些版本的文档并将它们组合起来。

然而，在合并和去除文档的同时，我们也会根据它们的关联性对它们进行排名。以下是 RAG-fusion 过程的图示表示。

![RAG-fusion 工作流程 - 图片由作者提供。](img/8c7e46d4f36866300c3266acd428cf77.png)

RAG 融合工作流程 - 图像由作者提供。

除了去重之外，我们使用排名系统对文档进行排序。互逆融合排名（RRF）是一种巧妙的文档排名方法。

如果检索到的更多查询版本与最相关的文档相同，那么 RRF 会将其排名很高。如果某个特定文档只出现在其中一个查询版本中，并且与其它文档的相似度远低，那么 RRF 会将其排名很低。这样，我们就能获得更相关的信息并优先考虑。

```py
def reciprocal_rank_fusion(results: list[list], k=60):
    """ Reciprocal_rank_fusion that takes multiple lists of ranked documents 
        and an optional parameter k used in the RRF formula """

    fused_scores = {}

    for docs in results:
        for rank, doc in enumerate(docs):
            doc_str = dumps(doc)
            if doc_str not in fused_scores:
                fused_scores[doc_str] = 0
            previous_score = fused_scores[doc_str]
            fused_scores[doc_str] += 1 / (rank + k)

    reranked_results = [
        (loads(doc), score)
        for doc, score in sorted(fused_scores.items(), key=lambda x: x[1], reverse=True)
    ]

    return reranked_results

# 4.1 RAG-fusion prompting
multi_query_prompt = """
You are an AI language assistant. 
Your task is to generate 5 different versions of the user question.
By doing so, you're helping the user to overcome the limitations of distance-based similarity search.
Provide these alternative questions separated by newlines.
Question: {question}
Output:
"""

multi_query_prompt_template = ChatPromptTemplate.from_template(multi_query_prompt)

retrieval_chain = (
    multi_query_prompt_template
    | llm
    | StrOutputParser()
    | (lambda x: x.split("n"))
    | retriever.map()
    | reciprocal_rank_fusion
)
```

> [**这就是我仅用 Python 创建令人惊叹的仪表板的方法**](https://towardsdatascience.com/plotly-dashboards-in-python-28a3bb83702c)

## 分解

> 当回答复杂问题时，让 LLM 将其分解成小块并逐步构建答案。

有时，直接回答问题并不是最好的选择。解决更复杂任务的一个优秀方法是将其分解成小块并分别回答。

这不仅仅是一种 LLM 技术，对吧？

是的，我们在尝试将初始问题分解成多个子问题进行查询分解。回答这些子问题将提供回答初始查询的片段。

![RAG 中的查询分解 - 图像由作者提供。](img/a5efdfcf47c5ee15971dd49c79fbfccc.png)

RAG 中的查询分解 - 图像由作者提供。

正如你在图中看到的，我们为每个子问题检索相关文档并分别回答。然后我们将这些问答对传递给最终的 RAG-LLM。现在 LLM 有更细粒度的信息来解决复杂问题。

```py
# 4.1 Decomposition prompting
decomposition_template = """You are an AI language assistant. 
Your task break the following question into 5 sub questions.
By doing so, you're helping the user construct the final answer progressively.
Provide these alternative questions separated by newlines. 
Original question: {question}
Output: 
"""

decomposition_prompt_template = ChatPromptTemplate.from_template(decomposition_template)

def query_and_combine(questions: list[str]) -> str:
    print(questions)
    qa_pairs = []
    for q in questions:
        r = basic_rag_chain.invoke(q)
        qa_pairs.append((q, r))

    qa_pairs_str = "n".join([f"Q: {q}nA: {a}" for q, a in qa_pairs]).strip()

    print(qa_pairs_str)

    return qa_pairs_str

retrieval_chain = (
    {"question": RunnablePassthrough()}
    | decomposition_prompt_template
    | llm
    | StrOutputParser()
    | (lambda x: x.split("n"))
    | query_and_combine
)
```

### 最后的想法

从演示应用到生产，有许多步骤。其中不可避免的一步是查询翻译。

我们解决的问题在复杂程度上有所不同。用户的查询不完善需要考虑。检索过程的缺点应该得到解决。这些都是需要考虑的很多因素。

没有一种单一的方法可以挑选出最佳的查询翻译技术。在实际应用中，你可能需要结合多种技术来获得期望的输出。

* * *

> 感谢阅读，朋友！在**[LinkedIn](https://www.linkedin.com/in/thuwarakesh/)**、**[Twitter](https://twitter.com/Thuwarakesh)**和**[Medium](https://thuwarakesh.medium.com/)**上向我打招呼。
