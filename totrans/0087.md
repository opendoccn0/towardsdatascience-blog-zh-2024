# 高级递归和后续检索技术，以提升 RAG 性能

> 原文：[`towardsdatascience.com/advanced-retrieval-techniques-for-better-rags-c53e1b03c183`](https://towardsdatascience.com/advanced-retrieval-techniques-for-better-rags-c53e1b03c183)

没有一种比查询修改更好的方法来提升 LLM 的性能。

在我最近的一篇文章中，我讨论了五种查询翻译技术以及它们如何改进 RAG 应用中的检索过程。其中一种技术是查询分解。

> [**5 种经过验证的查询翻译技术，以提升您的 RAG 性能**](https://towardsdatascience.com/5-proven-query-translation-techniques-to-boost-your-rag-performance-47db12efe971)

这种出色的技术通过构建更详细的答案来创建子问题，以回答我们的初始查询。然后，这些子问题将被用于检索过程中。最终的 LLM 将每个问题和答案对作为上下文，生成对初始查询的全面回答。

本文讨论了两种其他促进技术，我们通常与查询分解结合使用以获得更好的结果。

第一种技术是**递归回答**，它涉及批量生成子问题，但递归地回答它们。第二种技术是**后续提问**。正如你可能猜到的，我们在每个阶段回答问题并生成后续问题。我经历过，第二种方法给出了更完整的答案，并且可以深入广泛的用户问题。

让我们从基本的查询分解工作流程开始，并在此基础上进行构建。

* * *

## 查询分解在 RAG 中是如何工作的？

让我们扩展我们对[查询分解](https://python.langchain.com/v0.1/docs/use_cases/query_analysis/techniques/decomposition/)的了解。

例如，如果你问一个 LLM，“Clickjacking 与 SQL 注入有何不同？”LLM 可能会给出一个通用的答案。然后，你决定从可靠来源，如[Django 的文档](https://docs.djangoproject.com/en/5.1/)页面检索信息。

然而，在检索过程中，而不是直接搜索具有“SSL 证书能否防止 SQL 注入攻击？”的文档，分开提问是有意义的。

> [**为什么基于位置的块分割在 RAG 中会导致性能不佳？**](https://towardsdatascience.com/semantic-chunking-for-rag-35b7675ffafd)

在这种情况下，我们的示例查询可以被拆分为“什么是 SSL 证书？”和“什么是 SQL 注入？”我们对这些单个问题进行 RAG 检索并生成答案。然后，我们将这些问题和答案对传递给最终的 LLM 来回答用户的初始问题。

下面的图表总结了我们刚才讨论的过程。

![RAG 中的查询分解 - 作者图片](img/a5efdfcf47c5ee15971dd49c79fbfccc.png)

RAG 中的查询分解 – 作者图片。

这种方法确保了 LLM 在非常细粒度的层面上拥有回答问题的所有必要细节。结果是比基本 RAG 得到的答案更加丰富。

下面是使用长链和 OpenAI 模型进行查询分解的代码实现。

```py
import os
from dotenv import load_dotenv

load_dotenv()
pyt

import bs4
from operator import itemgetter
from langchain_community.document_loaders import WebBaseLoader
from langchain_core.prompts import ChatPromptTemplate
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough

# 1\. Index the documents
# 1.1 Load the documents
web_loader = WebBaseLoader(
    web_paths=("https://docs.djangoproject.com/en/5.1/topics/security/",),
    bs_kwargs=dict(parse_only=bs4.SoupStrainer(id=("docs-content"))),
)
docs = web_loader.load()

# 1.2 Split the documents
text_splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    chunk_size=1000, chunk_overlap=100
)
splits = text_splitter.split_documents(docs)

# 1.3 Index the documents
vector_store = Chroma.from_documents(documents=docs, embedding=OpenAIEmbeddings())
retriever = vector_store.as_retriever()

# 2\. Helper functions
def output_parser(x):
    "This helper function parses the LLM output, prints it, and returns it."
    parsed_output = StrOutputParser().invoke(x)
    print("n" + parsed_output + "n")

    return parsed_output

def qa_constructor(questions: list[str]) -> str:
    qa_pairs = []
    for q in questions:
        r = chain.invoke(q)
        qa_pairs.append((q, r))

    qa_pairs_str = "n".join([f"Q: {q}nA: {a}" for q, a in qa_pairs]).strip()

    print("n" + "Generated QA pairs:")
    print(qa_pairs_str)

    return qa_pairs_str

# 3\. Create a basic RAG chain
# 3.1 Define the prompt template
rag_template = """
    Answer the question in the following context:
    {context}

    Question: {question}
    """

prompt_template = ChatPromptTemplate.from_template(rag_template)

# 3.2 Define the model
llm = ChatOpenAI(temperature=0.5)

# 3.3 Define the chain
chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt_template
    | llm
    | output_parser
)

# 4\. Create a decomposition chain
decomposition_template = """
Break the following user question into smaller, more specific questions.
Provide these subquestions separated by newlines. 
Do not rephrase if you see unknown terms.
Question: {question}
subquestions:
"""

decomposition_prompt_template = ChatPromptTemplate.from_template(decomposition_template)

decomposition_chain = (
    {"question": RunnablePassthrough()}
    | decomposition_prompt_template
    | llm
    | output_parser
    | (lambda x: x.split("n"))
    | qa_constructor
)

# 5\. Create the final RAG chain
decompsition_rag_template = """
    Answer the question in the following context:
    {context}

    Here are some background questions and answers that will help you answer the question:
    {qa_pairs}

    Question: {question}
    """

decomposition_prompt_template = ChatPromptTemplate.from_template(
    decompsition_rag_template
)

decomposition_rag_chain = (
    {
        "context": itemgetter("question") | retriever,
        "qa_pairs": itemgetter("question") | decomposition_chain,
        "question": RunnablePassthrough(),
    }
    | decomposition_prompt_template
    | llm
    | output_parser
)

# 6\. Invoke the chain
decomposition_rag_chain.invoke(
    {"question": "Can SSL certification prevent SQL injection attacks?"}
)
```

当我运行上述代码时，以下是 LLM 生成的子问题和答案：

```py
Q: - What is SSL certification?
A: SSL certification refers to the process of obtaining a Secure Sockets Layer (SSL) certificate for a website. This certificate is used to encrypt data transmitted between a user's browser and the website, ensuring that sensitive information such as login credentials, payment details, and personal information is secure and protected from unauthorized access. SSL certification is essential for establishing a secure connection and building trust with website visitors.
Q: - How does SSL certification work in terms of security?
A: SSL certification works by encrypting the data exchanged between a client and a server using secure sockets layer (SSL) or its successor, transport layer security (TLS). When a user connects to a website with an SSL certificate, their browser and the server establish a secure connection by exchanging encryption keys. This ensures that any data transmitted between the user and the website is encrypted and secure from eavesdroppers or malicious actors. Additionally, SSL certificates also verify the identity of the website, providing assurance to users that they are interacting with the legitimate website and not a fraudulent one. This helps prevent man-in-the-middle attacks and protects sensitive information such as login credentials, payment details, and personal data.
Q: - What is a SQL injection attack?
A: Answer: - A SQL injection attack is a type of attack where a malicious user is able to execute arbitrary SQL code on a database. This can result in records being deleted or data leakage.
Q: - How does a SQL injection attack work?
A: SQL injection is a type of attack where a malicious user is able to execute arbitrary SQL code on a database. This can result in records being deleted or data leakage. In the context of Django, querysets are protected from SQL injection since their queries are constructed using query parameterization. This means that a query's SQL code is defined separately from the query's parameters. Since parameters may be user-provided and therefore unsafe, they are escaped by the underlying database driver. However, developers should exercise caution when writing raw queries or executing custom SQL in Django, as these capabilities should be used sparingly and parameters should always be properly escaped to prevent SQL injection attacks.
Q: - Can SSL certification specifically prevent SQL injection attacks?
A: No, SSL certification cannot specifically prevent SQL injection attacks. SSL certification encrypts the data transmitted between the client and server, providing secure communication. However, SQL injection attacks occur when malicious SQL code is injected into a database query, taking advantage of vulnerabilities in the application's input validation. To prevent SQL injection attacks, developers should use parameterized queries, escape user input, and validate input data properly. Django's querysets are protected from SQL injection through query parameterization, which is a best practice for preventing such attacks.
```

下面是我们的最终答案：

> "不，SSL 证书不能防止 SQL 注入攻击。SSL 证书加密客户端和服务器之间传输的数据，提供安全的通信。然而，SQL 注入攻击发生在恶意 SQL 代码被注入到数据库查询中，利用应用程序输入验证中的漏洞。为了防止 SQL 注入攻击，开发者应使用参数化查询、转义用户输入并正确验证输入数据。Django 的查询集通过查询参数化受到 SQL 注入的保护，这是防止此类攻击的最佳实践。"

这个答案完整且非常有帮助。这就是为什么我们经常在 RAG 设计中使用查询分解。

但我们可以通过一些调整使其变得更好。

> [**3 种在生产中部署机器学习模型的方法**](https://towardsdatascience.com/3-ways-to-deploy-machine-learning-models-in-production-cdba15b00e)

* * *

## 递归回答问答对。

![](img/daf849fc4df445ce4caae5e67dd69235.png)

在递归回答技术中，我们将问题和每个子问题的答案反馈给其后续的子问题。LLM 可以访问之前说过的与相关子问题相关的内容。因此，子问题的答案将是一致的，不会重复。

上面的图表更清晰地说明了这个过程。正如我们所见，通过这项技术，我们与我们的 LLM 有三个接触点。首先，我们与 LLM 交谈以生成子问题。其次，我们与 LLM 交谈，使用检索到的内容和之前提出的问题和答案来生成答案。最后，我们的回答 LLM 使用我们生成的所有问题和答案对来生成对用户原始查询的最终答案。

下面是递归查询技术的代码实现。请注意，代码也被分成了三个小节。

```py
# 1\. Query decomposition
# ---------------------------------------------------
# Decomposition chain
decomposition_prompt = """
Break the following user question into smaller, more specific questions.
Provide these subquestions separated by newlines. 
Do not rephrase if you see unknown terms.
Question: {question}
subquestions:
"""

decomposition_prompt_template = ChatPromptTemplate.from_template(decomposition_prompt)

# Answer chain
decompositon_chain = (
    decomposition_prompt_template | llm | output_parser | (lambda x: x.split("n"))
)

questions = decompositon_chain.invoke(
    "Can SSL certification prevent SQL injection attacks?"
)

# 2\. Retrieval and Recursive answering
# ---------------------------------------------------
recursive_answering_prompt = """
You need to answer the questions below in the following context.
Question: {question}
Context: {context}

Here are any prior questions and your answers:
{qa_pairs}

Answer:
"""

recursive_answering_prompt_template = ChatPromptTemplate.from_template(
    recursive_answering_prompt
)

recursive_answering_prompt_chain = (
    {
        "question": itemgetter(
            "question",
        ),
        "context": itemgetter(
            "context",
        ),
        "qa_pairs": itemgetter(
            "qa_pairs",
        ),
    }
    | recursive_answering_prompt_template
    | llm
    | output_parser
)

def recursively_answer_questions(questions: list[str]) -> str:

    qa_pairs = ""
    for question in questions:
        docs = retriever.invoke(question)
        context = " ".join([doc.page_content for doc in docs])

        answer = recursive_answering_prompt_chain.invoke(
            {
                "question": question,
                "context": context,
                "qa_pairs": qa_pairs,
            }
        )

        qa_pairs += f"Q: {question}nA: {answer}n"

    return qa_pairs

# 3\. Final answering
# ---------------------------------------------------
final_prompt = """
Provide a comprehensive answer to the following question based on the subquestions you answered.
Question: {question}

Here are the subquestions and answers you provided:
{qa_pairs}

Answer: 
"""

final_prompt_template = ChatPromptTemplate.from_template(final_prompt)

final_prompt_chain = (
    {
        "question": itemgetter(
            "question",
        ),
        "qa_pairs": itemgetter(
            "qa_pairs",
        ),
    }
    | final_prompt_template
    | llm
    | output_parser
)

final_answer = final_prompt_chain.invoke(
    {
        "question": "Can SSL certification prevent SQL injection attacks?",
        "qa_pairs": qa_pairs,
    }
)

print(final_answer)
```

运行上述代码后，我们得到以下输出：以下是 LLM 生成的问答。

```py
Q: - What is SSL certification?
A: SSL certification stands for Secure Sockets Layer certification. It is a standard security technology that establishes an encrypted link between a web server and a browser. This link ensures that all data passed between the server and browser remains private and secure. SSL certification is essential for protecting sensitive information such as login credentials, payment details, and personal information exchanged on a website.
Q: - How does SSL certification work?
A: SSL certification works by establishing an encrypted link between a web server and a browser. This link ensures that all data passed between the server and browser remains private and secure. SSL certification is essential for protecting sensitive information such as login credentials, payment details, and personal information exchanged on a website.
Q: - What is a SQL injection attack?
A: A SQL injection attack is a type of attack where a malicious user is able to execute arbitrary SQL code on a database. This can result in records being deleted or data leakage. Django's querysets are protected from SQL injection since their queries are constructed using query parameterization. A query's SQL code is defined separately from the query's parameters. Since parameters may be user-provided and therefore unsafe, they are escaped by the underlying database driver. Django also gives developers power to write raw queries or execute custom SQL. These capabilities should be used sparingly, and you should always be careful to properly escape any parameters that the user can control. In addition, you should exercise caution when using `extra()` and `RawSQL`.
Q: - How do SQL injection attacks work?
A: SQL injection attacks work by allowing a malicious user to execute arbitrary SQL code on a database. This can result in records being deleted or data leakage. Django protects against SQL injection by constructing queries using query parameterization, where the SQL code is separate from the user-provided parameters. The parameters are escaped by the underlying database driver to prevent any unauthorized SQL execution. Developers should be cautious when using raw queries or custom SQL and ensure proper escaping of user-controlled parameters to prevent SQL injection vulnerabilities.
Q: - Can SSL certification effectively prevent SQL injection attacks?
A: SSL certification is a crucial component in securing a website by establishing an encrypted link between a web server and a browser. This encryption ensures that data exchanged between the server and browser remains private and secure. While SSL certification helps protect sensitive information like login credentials and payment details, it does not directly prevent SQL injection attacks. SQL injection attacks involve malicious users executing arbitrary SQL code on a database, potentially leading to data loss or leakage. Django, however, offers protection against SQL injection through query parameterization, where SQL code is separated from user-provided parameters and escaped by the underlying database driver. Developers should exercise caution when writing raw queries or custom SQL to prevent SQL injection vulnerabilities.
Q: - Are there other measures that can be taken to prevent SQL injection attacks?
A: Yes, there are additional measures that can be taken to prevent SQL injection attacks. One important measure is to always use parameterized queries when interacting with the database, as this helps prevent SQL injection by separating the SQL code from user-provided parameters. Additionally, developers should avoid using raw SQL queries and instead utilize Django's querysets to interact with the database safely. It is also crucial to properly escape any user-controlled input to prevent any unauthorized SQL execution. Regularly updating Django and database software to the latest versions can also help mitigate potential vulnerabilities. Conducting regular security audits and penetration testing can further enhance the security posture of the application and help identify any potential weaknesses that could be exploited by attackers.
```

下面是我们完整链产生的最终答案。

> 仅凭 SSL 证书并不能有效防止 SQL 注入攻击。虽然 SSL 证书对于确保 Web 服务器和浏览器之间数据传输的安全性至关重要，但它并没有直接解决 SQL 注入攻击所利用的漏洞。SQL 注入攻击涉及恶意用户在数据库上执行任意 SQL 代码，可能导致数据丢失或泄露。为了防止 SQL 注入攻击，开发者应实施额外的措施，例如使用参数化查询、避免使用原始 SQL 查询以及正确转义用户控制的输入。Django 通过查询参数化提供对 SQL 注入的保护，其中 SQL 代码与用户提供的参数分离，并由底层数据库驱动程序进行转义。定期更新软件、进行安全审计和渗透测试可以进一步增强应用程序的安全态势，并帮助识别和解决可能被攻击者利用的潜在漏洞。

如您所见，使用这种方法生成的答案更加全面。答案还建议如何通过软件更新、安全审计等来预防未来的安全威胁。

> [**我在几乎所有数据科学项目中使用的 5 个 Python 装饰器**](https://towardsdatascience.com/python-decorators-for-data-science-6913f717669a)

* * *

## 生成后续问题和答案

在前一种方法中，我们使用先前的问题和答案对作为上下文，按顺序生成和回答问题。这种方法通过提供更多有用的内容来改进了输出。

另一个有用的技术是按顺序生成问题。有时，如果领域是前沿的，而 LLM 对所问内容一无所知，它可能无法合理地分解用户问题。我们可以通过传递先前的问答对来帮助 LLM 提出更有意义的后续问题。

下面是生成后续问题的图示表示。

![](img/e7e4065ed6b8e75d34a52f0ab00c82e9.png)

让我们继续使用 Langchain 来实现这个功能。

```py
# 1\. Chain for answering the question and generate followup quesion
answer_and_followup_prompt = """
You need to answer the question below in the following context and generate a followup question.
Context: {context}
Question: {question}

Also, consider any prior questions and answers you've generated:
Prior questions and answers: {prior_qa}

Provide output as a dictionary with the following keys:
Answer,
Followup
"""

answer_and_followup_prompt_template = ChatPromptTemplate.from_template(
    answer_and_followup_prompt
)

answer_and_followup_chain = (
    {
        "context": itemgetter("context"),
        "question": itemgetter("question"),
        "prior_qa": itemgetter("prior_qa"),
    }
    | answer_and_followup_prompt_template
    | llm
    | output_parser
    | loads
)

# 2\. Recursive function to dive deep into the domain
def recursively_ask(question, prior_qa="", n=3):
    context = retriever.invoke(question)

    response = answer_and_followup_chain.invoke(
        {
            "context": context,
            "question": question,
            "prior_qa": prior_qa,
        }
    )

    answer, followup = response["Answer"], response["Followup"]

    prior_qa += f"Q:{question}nA:{answer}nn"
    n -= 1

    if n == 0:
        return prior_qa
    else:
        return recursively_ask(followup, prior_qa, n)

question = "Can SSL certification prevent SQL injection attacks?"
question_and_answers = recursively_ask(question, n=3)

# 3\. Final RAG execution
final_prompt = """
Provide a comprehensive answer to the following question based on the subquestions you answered.
Question: {question}

Here are the subquestions and answers you provided:
{qa_pairs}

Answer: 
"""

final_prompt_template = ChatPromptTemplate.from_template(final_prompt)

final_prompt_chain = (
    {
        "question": itemgetter(
            "question",
        ),
        "qa_pairs": itemgetter(
            "qa_pairs",
        ),
    }
    | final_prompt_template
    | llm
    | output_parser
)

final_answer = final_prompt_chain.invoke(
    {
        "question": question,
        "qa_pairs": question_and_answers,
    }
)
```

上述脚本同样分为三个部分。第一部分回答问题并生成后续问题。结构化输出是一个字典，我们使用 lang chain 的 loads 模块来解析它。

第二部分创建了一个递归函数。该函数在运行时使用我们提供的参数调用第一部分中创建的链。它使用响应中的后续问题再次调用自身。这个过程一直持续到用户设置的参数 n 达到零。最后，它输出所有问题、后续问题和它生成的答案。

下面是我们生成的后续问题和它们的答案：

```py
Q:Can SSL certification prevent SQL injection attacks?
A:SSL certification cannot prevent SQL injection attacks. SSL primarily encrypts data transferred between the client and server to prevent eavesdropping and tampering, but it does not protect against SQL injection attacks.

Q:What are some effective measures to prevent SQL injection attacks in a Django application?
A:Django's querysets are protected from SQL injection since their queries are constructed using query parameterization. A query's SQL code is defined separately from the query's parameters. Since parameters may be user-provided and therefore unsafe, they are escaped by the underlying database driver. Developers should also exercise caution when using extra() and RawSQL.

Q:What are some best practices for handling user input to further mitigate the risk of SQL injection attacks in a Django application?
A:To further mitigate the risk of SQL injection attacks in a Django application, it is recommended to use query parameterization for constructing queries, escape user-provided parameters, avoid writing raw queries or executing custom SQL unless necessary, and exercise caution when using extra() and RawSQL.
```

第三部分可能对你来说非常熟悉。大部分内容都保持完好。我们将生成的问答对传递给我们的初始问题。以下是我们的最终输出：

> 仅靠 SSL 认证无法防止 SQL 注入攻击。SSL 主要加密客户端和服务器之间传输的数据，以防止窃听和篡改，但它不能防止 SQL 注入攻击。为了防止 Django 应用程序中的 SQL 注入攻击，开发者应该利用 Django 的查询集，因为查询参数化可以防止 SQL 注入。查询参数化确保查询的 SQL 代码与查询的参数分开定义，这些参数由底层数据库驱动程序转义。此外，在 Django 应用程序中处理用户输入的最佳实践包括使用查询参数化来构建查询，转义用户提供的参数，避免编写原始查询或执行自定义 SQL（除非必要），以及在使用像 extra() 和 RawSQL 这样的函数时要谨慎。通过遵循这些最佳实践，开发者可以显著降低他们在 Django 应用程序中遭遇 SQL 注入攻击的风险。

这个输出甚至更全面。请注意，之前的输出中没有提到 extra() 和 RawSQL。

我在示例中使用的域相当流行，而且可能性很高，LLM 在没有 RAG 工作流程的情况下已经知道答案。但想象一下，你正在使用这种技巧处理你的私人数据。与其阅读所有内容然后决定要问 LLM 什么，这个工作流程会自动确定下一步要问什么。

> [**这就是我仅用 Python 创建令人惊叹仪表板的方法**](https://towardsdatascience.com/plotly-dashboards-in-python-28a3bb83702c)

* * *

## 最后的想法

LLMs 很强大，RAG 使它们更强大。你可以有千千万万种方法来改进 LLM。然而，RAG 中最根本的收益之一来自于你如何从你的数据源中检索数据。

查询分解是我最喜欢的方法之一，因为它可以为我们的最终答案带来新的视角。

在这篇文章中，我展示了两种进一步改进分解的技术。第一种适用于一般回答，第二种具有出色的钻取能力，并提供更全面的答案。

我想知道你最喜欢的技巧，或者你是如何修改和改进它的。请在评论中告诉我。

* * *

*感谢阅读，朋友！在**[LinkedIn](https://www.linkedin.com/in/thuwarakesh/)**、**[Twitter](https://twitter.com/Thuwarakesh)**和**[Medium](https://thuwarakesh.medium.com/)**上向我打招呼**。
