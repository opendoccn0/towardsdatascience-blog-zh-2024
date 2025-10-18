# 如何通过查询路由构建有用的 RAG。

> 原文：[`towardsdatascience.com/rags-with-query-routing-5552e4e41c54`](https://towardsdatascience.com/rags-with-query-routing-5552e4e41c54)

![图片由 Monstera Production 提供](img/d3a0031d7df244717d4eafb55b5a057a.png)

图片由[Monstera Production](https://www.pexels.com/photo/wind-rose-with-maps-on-table-7412085/)提供

单个提示无法处理所有事情，单一的数据源可能不适合所有数据。

这是在生产中常见但在演示中不常见的东西：

> 你需要多个数据源来检索信息。需要多个向量存储、图数据库，甚至 SQL 数据库。你还需要不同的提示来处理不同的任务。

如果是这样，我们就有问题。给定非结构化、通常模糊且格式不佳的用户输入，我们如何决定从哪个数据库检索数据？

如果，出于某种原因，你仍然认为这太简单了，这里有一个例子。

假设你有一个导游聊天机器人，一位旅行者询问五个地点之间的最佳旅行日程。让 LLM 回答可能会产生幻觉，因为 LLM 在基于位置的运算方面并不擅长。

相反，如果你将此信息存储在图数据库中，LLM 可能会生成一个查询来获取点之间的最短旅行路径。执行此查询将给 LLM 提供正确信息并做出有用的评论。

这个例子比较复杂，但生产级的应用可能需要多个向量存储。例如，你的应用可能是一个[多模态 RAG](https://developer.nvidia.com/blog/an-easy-introduction-to-multimodal-retrieval-augmented-generation/)。你可能需要处理不同类型的数据（文本、图像、音频）并使用不同的向量存储。

希望我已经说服你，多个数据源和路由是至关重要的。本文将讨论通常用于路由查询的两个基本技术。

在现实生活中的应用中，查询路由通常与查询翻译技术（如查询分解）相结合。本文也将涉及这一点。以下是我关于这个主题的其他一些帖子，供您复习。

> [**为什么基于位置的块分割会导致 RAG 性能不佳？**](https://towardsdatascience.com/semantic-chunking-for-rag-35b7675ffafd)
> 
> [**5 种经过验证的查询翻译技术，以提升您的 RAG 性能**](https://towardsdatascience.com/5-proven-query-translation-techniques-to-boost-your-rag-performance-47db12efe971)
> 
> [**高级递归和后续检索技术，以提升 RAG 性能**](https://towardsdatascience.com/advanced-retrieval-techniques-for-better-rags-c53e1b03c183)

## 从一个例子开始...

在此之前，让我们先建立一个虚构的例子。假设你已经构建了一个能够回答员工关于行政管理问题的聊天机器人——例如，他们的工资或与绩效相关的问题。

如果查询涉及员工福利、绩效评估、休假政策或任何直接与人力资源相关的话题，我们需要将查询路由到**人力资源向量存储**。另一方面，如果查询涉及薪资、工资明细、费用报销或其他财务事项，它应该被引导到**会计向量存储**。

这是测试我们其余工作的设置。

```py
from langchain_community.document_loaders import TextLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

def create_retriever_from_file(file_name):
    data = TextLoader(file_name).load()
    text_splitter = RecursiveCharacterTextSplitter(chunk_size=200, chunk_overlap=20)
    splits = text_splitter.split_documents(data)
    vectorstore = Chroma.from_documents(splits, embedding=OpenAIEmbeddings())
    return vectorstore.as_retriever()

hr_retriever = create_retriever_from_file("HR_Docs.txt")
accounts_retriever = create_retriever_from_file("Accounts_Docs.txt")
```

在上述代码中，我们创建了两个向量存储，一个用于人力资源，另一个用于财务。由于我们不直接与向量存储工作，而是将它们用作检索器，所以我们让函数返回向量存储作为检索器对象。我在这例子中使用了文本文件，但这甚至可以是真实应用中的数据管道。

## 查询路由的通俗方法

路由的一个简单方法是**关键词过滤**。你也可以使用**预训练的 SVM**来根据查询预测正确的向量存储以进行检索。但你的意思很清楚，对吧？我们试图找到一些单词，我们现有的知识告诉我们查询应该去哪里。

这里是一个代码实现。

```py
# Define keywords for HR and Finance queries
HR_KEYWORDS = [
    "benefits",
    "performance",
    "evaluations",
    "leave",
    "policies",
    "human resources",
    "HR",
]
ACCOUNTS_KEYWORDS = [
    "salary",
    "payroll",
    "expense",
    "reimbursements",
    "finance",
    "financial",
    "pay",
]

# Function to route query
def route_query(query: str) -> str:

    # Convert query to lowercase for case-insensitive matching
    query_lower = query.lower()

    # Check if any HR keywords are in the query
    if any(keyword in query_lower for keyword in HR_KEYWORDS):
        return hr_retriever

    # Check if any Finance keywords are in the query
    elif any(keyword in query_lower for keyword in ACCOUNTS_KEYWORDS):
        return finance_retriever

    # If no keywords are matched, return a default response
    else:
        return "Unknown category, please refine your query."

# Example queries
queries = [
    "What are the leave policies?",
    "How do I apply for performance evaluations?",
    "Can I get a breakdown of my salary?",
    "Where do I submit expense reimbursements?",
    "Tell me about the HR benefits available.",
]

# Route each query and retrieve the response
for query in queries:
    retriever = route_query(query)
    response = retriever.invoke(query)[0].page_content

    print(f"Query: {query}" + "n" + f"Response: {response}" + "n") 
```

上述代码完成了工作，但在许多方面都做得不够。

首先，它寻找关键词匹配。如果用户用不同的语言表达他们的关注点怎么办？其次，如果我们使用 ML 模型来预测路由，你的训练数据必须足够大。

这就是为什么我们使用更高级的技术，例如基于 LLM 的路由和语义相似度搜索，这些内容我们将在本文中讨论。

## 让大型语言模型（LLM）决定路线。

通过用 LLM 替换关键词搜索或 ML 模型，我们可以在上述方法中获得巨大的优势。

LLM 的一般知识通常足以将查询引导到正确的检索器。它应该很好地处理不同措辞的查询、拼写错误和歧义。

这里有一个总结性的图表：

![使用 LLM 逻辑路由查询以从正确的数据存储中检索信息。 - 图片由作者提供。](img/4e334491e20159ca13b5cf6077f7c298.png)

使用 LLM 逻辑路由查询以从正确的数据存储中检索信息。 – 图片由作者提供。

在这里考虑的一个最佳实践是使用结构化输出。结构化输出为我们提供了明确的响应，并教育 LLM 了解他们的选项。

让我们看看一个代码实现。

```py
 from pydantic import BaseModel, Field
from typing import Optional, Literal

from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnablePassthrough

# Section 1: Setup LLM and Configure Structured Output
class DataSource(BaseModel):
    datasource: Optional[Literal["hr", "accounts"]] = Field(
        title="Organization data source",
        description="Our organization bot has two data sources: HR and accounts",
    )

llm = ChatOpenAI()
structured_routing_llm = llm.with_structured_output(DataSource)

# Section 2: Routing Prompt Template
routing_prompt_template = ChatPromptTemplate.from_template("""
    You are good at routing questions to either accounts or HR departments.
    Which is the best department to answer the following question?
    If you can't determine the best department, respond with "I don't know".
    question: {question}
    department:
""")
routing_chain = routing_prompt_template | structured_routing_llm

# Section 3: Define Retriever Based on the Routed Department
def get_retriever(question):
    datasource = routing_chain.invoke(question).datasource

    hr_prompt_template = ChatPromptTemplate.from_template("""
        You are a human resources professional at Fictional, Inc.
        Respond to the following employee question in the context provided.
        If you can't answer the question with the given context, please say so.
        context: {context}
        question: {question}
    """)

    accounts_prompt_template = ChatPromptTemplate.from_template("""
        You are an accounts professional at Fictional, Inc.
        Respond to the following employee question in the context provided.
        If you can't answer the question with the given context, please say so.
        context: {context}
        question: {question}
    """)

    if datasource == "hr":
        print("HR")
        return hr_retriever, hr_prompt_template
    else:
        print("Accounts")
        return accounts_retriever, accounts_prompt_template

# Section 4: Answer the Question Using the Appropriate Chain
def answer_the_question(question: str) -> str:
    routing_output = routing_chain.invoke(question)
    retriever, prompt_template = get_retriever(routing_output)

    chain = (
        {"question": RunnablePassthrough(), "context": retriever}
        | prompt_template
        | llm
        | StrOutputParser()
    )

    return chain.invoke(question)

# Example usage
answer_the_question("How do I change my salary deposit information?")

>> 'Accounts'
>> 'You can change your salary deposit information by logging into the accounts portal and navigating to the payroll section. From there, you can enter your new bank account information and save the changes. Your salary will then be deposited into the new account each pay period.'
```

上述代码有四个部分和一个使用示例。第一部分定义了一个 Pydantic 对象，以告诉 LLM 所需的输出结构。这次，输出将是一个 DataSource 对象，而不是常规的响应。

第二部分是我们定义路由器的地方。在提示中，我们要求模型说“我不知道”，这样它就不会尝试回答任何随机的问题。

第三部分和第四部分检索正确的检索器对象，获取相关文档，并在检索的上下文中回答用户的问题。

### 基于 LLM 的逻辑查询路由的缺点

当用户的提问模糊不清时，基于 LLM 的逻辑路由是稳健的。然而，我们还需要解决其缺点。

使用大型语言模型（LLM）进行路由的最主要问题是**LLM 的先验知识可能对特定用例没有帮助**。大多数公开可用的 LLM 都是在通用知识上训练的。它们可能不理解特定组织的缩写、专有软件等。

此外，**LLM 的输出可能不一致**。尽管 LLM 可以更有效地路由模糊查询，但它有时会感到困惑。它还可能为不同来源的路由相同的查询，这质疑了其可靠性。

## 语义查询路由

这种方法相当直接。我们有一段代表每个数据源的文本。使用基于距离的方法，我们比较用户的输入和文本，并找到最相似的数据源。

如你所猜，段落必须准确地代表数据源，这样才能成功。我们通常使用提示词作为与文档比较的段落。

然而，**关于语义路由最有趣的事情是，我们可以在提示词中使用特定组织的术语**。因此，语义路由非常适合私有聊天机器人。

例如，你有一个专有软件“我的秘密”，允许员工私下讨论他们的担忧。基于 LLM 的方法对此一无所知。但语义相似度可以正确地路由它。

这里是一个示例工作流程：

![语义查询路由工作流程 - 作者图片](img/83036f9d4794c0dd9a4fc49e43d2d4c9.png)

语义查询路由工作流程 - 作者图片

正如我们在图中看到的，基于相似度的提示词选择器比较问题和提示词，并选择与问题最接近的提示词。根据选择的提示词，选择检索的向量存储。

这里是相同场景下语义查询路由的完整代码实现。

```py
# Section 1: Defining the prompts for each data source and embedd them. 
hr_template = """You're a human resources professional at Fictional, Inc.
Use the context below to answer the question that follows. 
If you need more information, ask for it.
If you don't have enough information in the context to answer the question, say so.
context: {context}
question: {query}
Answer:
"""

accounts_template = """You're an accounts manager at Fictional, Inc.
Use the context below to answer the question that follows. 
If you need more information, ask for it.
If you don't have enough information in the context to answer the question, say so.
context: {context}
question: {query}
Answer:
{query}"""

prompt_templates = [hr_template, accounts_template]
prompt_embeddings = openai_embeddings.embed_documents(prompt_templates)

# Section 3: Create the similarity-based prompt picker
def find_most_similar_prompt(input):
    # Embed the question
    query_embedding = openai_embeddings.embed_query(input["query"])

    # Pick the most similar prompt
    similarity = cosine_similarity([query_embedding], prompt_embeddings)[0]
    best_match = prompt_templates[similarity.argmax()]

    print(
        "Directing to the Accounts Department"
        if best_match == accounts_template
        else "Directing to the HR Department"
    )

    # Also pick the retriever
    retriever = accunts_retriever if best_match == accounts_template else hr_retriever

    # Create the prompt template with the choosen prompt and retriever
    prompt_template =  PromptTemplate.from_template(
        best_match, partial_variables={"context": retriever}
    )

    return prompt_template

# Section 4: Define the full RAG chain
chain = (
    {"query": RunnablePassthrough()}
    | RunnableLambda(find_most_similar_prompt)
    | ChatOpenAI()
    | StrOutputParser()
)

# Execute the chain
print(
    chain.invoke(
        """
        I need more budget to buy the software we need. 
        What should I do?
        """
    )
)

>> Directing to the Accounts Department
>> As an accounts manager at Fictional, Inc., you should create a budget proposal outlining the software needed, its cost, and the potential benefits to the company. Present this proposal to the appropriate department or upper management for their review and approval. Additionally, you can also explore cost-saving options or negotiate with the software provider for a better deal. 
```

在上面的代码中，我们定义了一个执行路由的函数。我们单独保留嵌入提示词的副本。当新的用户输入到来时，我们也嵌入它，并计算我们提示词集合之间的余弦相似度。最相似的提示词及其检索器被用来创建提示模板。

### 语义路由的缺点

语义路由的主要缺点是最大令牌大小限制了我们。对于[Open AI 模型，这是 8192 个令牌](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/embeddings?tabs=console)。这对较小的任务来说不是问题；一个大组织可能有多个专有缩写。因此，如果我们有更多像“我的秘密”这样的专有应用程序，这将占用提示词中的更多令牌。

除了令牌限制之外，较大的提示词还有另一个问题。由于我们计算用户输入和提示词之间的相似度，如果提示词太大，相似度分数可能不准确。

此外，语义路由在路由复杂私有查询方面的能力值得怀疑。与 MySecret 应用相关的查询应该发送到人力资源部门，因为它是员工关注倾听者。但如果有人询问为什么 MySecret 应用加载缓慢，它应该发送到 IT 团队。语义相似度方法可能无法路由此类查询。

## 最后的想法

单个提示无法处理所有事情，单一数据源可能不适合所有数据。

RAG 应用通常需要不同的向量存储和提示。还需要一个路由器，将查询路由到正确的向量存储。

逻辑路由和语义路由是两种流行的方法。我们已经通过代码示例讨论了它们，并讨论了每种方法的缺点。

我们可以采取一些措施来解决这些缺点，例如将它们与查询分解和生成多个答案相结合。但这些内容将留待未来的文章中讨论。

* * *

*感谢阅读，朋友！在**[LinkedIn](https://www.linkedin.com/in/thuwarakesh/)**、**[X](https://twitter.com/Thuwarakesh)**和**[Medium](https://thuwarakesh.medium.com/)**上向我打招呼。*
