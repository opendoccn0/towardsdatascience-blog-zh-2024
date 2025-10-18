# 从短暂到持久：LangChain 构建聊天机器人的长期记忆

> 原文：[`towardsdatascience.com/from-ephemeral-to-persistence-with-langchain-building-long-term-memory-in-chatbots-57637afedbe6`](https://towardsdatascience.com/from-ephemeral-to-persistence-with-langchain-building-long-term-memory-in-chatbots-57637afedbe6)

在之前的一篇[文章](https://medium.com/data-science-at-microsoft/how-to-build-a-fine-tuned-customer-service-chatbot-with-python-and-openai-88e221e5bf36)中，我写到了我是如何使用 Python 和 OpenAI 创建一个对话聊天机器人的。然而，如果你使用过任何聊天机器人界面，如 ChatGPT 或 Claude 等，你会注意到，当会话关闭并重新打开时，记忆会被保留，你可以从上次离开的地方继续对话。这正是我在这篇文章中想要创造的经验。

我将使用 LangChain 作为我的基础，它提供了管理对话历史记录的出色工具，如果你想要通过构建链来转向更复杂的应用程序，它也非常出色。

* * *

## 代码可用性

在[`github.com/deepshamenghani/langchain_openai_persistence`](https://github.com/deepshamenghani/langchain_openai_persistence)可以找到这篇文章中所有内容的重写代码。

* * *

## 使用 LangChain 和 OpenAI 创建单个问答机器人

我将首先为用户创建一个循环，让他们为聊天机器人输入问题。我将把这个任务分配给变量`humaninput`。目前，我将用户输入的内容分配给`result`变量并打印出`result`。之后，我将连接到 OpenAI API 获取结果，并更新这个 while 循环以打印出客户端的结果。

```py
while True:
    humaninput = input(">> ")
    result = humaninput    
    print(result)
```

![图片](img/58df31fb053398da4976a8438f4b3941.png)

### 设置环境

在使用`pip install package_name`安装它们之后，我将导入以下包。

```py
from langchain_openai import ChatOpenAI
import os
import dotenv
```

### 连接到 OpenAI

我将在[OpenAI 平台](https://platform.openai.com/account/api-keys)上设置一个账户并生成一个唯一的 API 密钥。我将把这个 API 密钥存储在我的.env 文件中，命名为`OPENAI_API`以便访问。

![图片](img/cf5b27e59995147b77141761e8f46364.png)

我现在将连接到 OpenAI 客户端，开始创建聊天机器人的基本框架。

```py
dotenv.load_dotenv()
llmclient = ChatOpenAI(openai_api_key=os.getenv("OPENAI_API"))
```

### 创建聊天提示

我现在将创建一个聊天提示模板，它将人类消息转换为模板，传递给 llm 客户端以获取答案。聊天提示将提供上下文、指令和结构，以指导我发送给模型的输入。提示模板是可重用的结构，因此它们使得在对话中保持一致性以及向提示中添加动态内容变得容易。

在这里，我将创建一个简单的`ChatPromptTemplate`，它期望一个名为`humaninput`的变量。在`messages`列表中，我将包括一个`HumanMessagePromptTemplate`，它代表对话中的用户消息。

```py
from langchain_core.prompts import HumanMessagePromptTemplate, ChatPromptTemplate

prompt = ChatPromptTemplate(
    input_variables=["humaninput"],  
    messages=[
        HumanMessagePromptTemplate.from_template("{humaninput}") 
    ]
)
```

### 创建一个链

将链视为 LangChain 的基本构建块。它允许将多个组件组合成一个单一的、连贯的工作流程。虽然在这个场景中我创建了一个简单的链，但它们确实可以帮助创建复杂的多步骤过程，同时保持易于重用的模块化结构。

在我的特定场景中，我的链由三个组件组成：

1.  我之前创建的提示模板

1.  将接收提示以生成响应的 LLM。

1.  字符串输出解析器，以期望一致的输出格式进行工作。

这是链现在的样子：

> 应用提示 -> 聊天模型 -> 字符串输出

```py
from langchain_core.output_parsers import StrOutputParser

chain = prompt | llmclient | StrOutputParser()
```

### 更新结果

现在我有了这个链，我可以调用它来获取输出。`chain.invoke()`将`humaninput`通过我在链中定义的整个组件序列运行。所以，我将不再打印人类输入，而是现在打印我从 LLM 客户端收到的答案。

```py
while True:
    humaninput = input(">> ")
    result = chain.invoke({"humaninput": humaninput})   
    print(result)
```

### 将所有内容整合在一起

这是代码整合在一起的样子。当我运行它时，我可以直接与客户端交互并获得答案。创建单个对话聊天机器人的代码位于名为`main_base.py`的文件中。

```py
from langchain_openai import ChatOpenAI
from langchain_core.prompts import HumanMessagePromptTemplate, ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
import os
import dotenv

dotenv.load_dotenv()
llmclient = ChatOpenAI(openai_api_key=os.getenv("OPENAI_API"))

prompt = ChatPromptTemplate(
    input_variables=["humaninput"],  
    messages=[
        HumanMessagePromptTemplate.from_template("{humaninput}")  
    ]
)

chain = prompt | llmclient | StrOutputParser()

while True:
    humaninput = input(">> ")
    result = chain.invoke({"humaninput": humaninput})   
    print(result)
```

![图片](img/b4fdd4a9b66591b8ec977ba9348b29cf.png)

它正确回答了第一个问题，这是一个很好的开始。当我问第二个问题时，它是第一个问题的后续问题，它给出了一个随机答案，因为它没有任何历史。让我们继续创建一个对话机器人，以解决这个问题。

* * *

## 对话机器人

### 初始化内存

LangChain 提供了几个内存类别。我将使用`ConversationBufferMemory`来保留所有之前的交互而不进行任何总结。术语`memory_key="messagememory"`设置了访问内存的键，而`return_messages=True`参数告诉内存以消息列表的形式返回历史。

```py
from langchain.memory import ConversationBufferMemory

memory = ConversationBufferMemory(memory_key="messagememory", return_messages=True)
```

注意，`ConversationBufferMemory`存储整个对话历史，这可能在非常长的对话中并不总是理想的，可能会导致性能问题。还有其他类可以存储对话摘要，这可能在特定场景中表现良好。

### 更新带有消息占位符的提示模板

我现在将在我的提示模板中为对话历史引入一个消息占位符。我将使用`MessagesPlaceholder`，它允许提示随着对话的进展动态适应。

```py
from langchain_core.prompts import MessagesPlaceholder

prompt = ChatPromptTemplate(
    input_variables=["humaninput"],
    messages=[
        MessagesPlaceholder(variable_name="messagememory"),  
        HumanMessagePromptTemplate.from_template("{humaninput}")  
    ]
)
```

### 更新链以加载内存

现在需要将内存注入到提示链中。我将使用`RunnablePassthrough`来检索对话历史，将其纳入提示，发送到语言模型，然后格式化输出。这是链现在的样子：

> 加载内存 -> 应用提示 -> 聊天模型 -> 字符串输出

```py
from langchain_core.runnables import RunnablePassthrough

chain = (
    RunnablePassthrough.assign(
        messagememory=lambda x: memory.load_memory_variables({})["messagememory"]
    )
    | prompt  
    | llmclient  
    | StrOutputParser()  
)
```

### 将交互保存到内存中

现在在 while 循环中，每次有交互时，我都会将其保存到内存中。我将使用`memory.save_context()`将交互保存到`ConversationBufferMemory`。

```py
while True:
    humaninput = input(">> ")
    result = chain.invoke({"humaninput": humaninput})   
    print(result)
    memory.save_context({"humaninput": humaninput}, {"output": result})
```

### 将所有内容整合在一起

现在代码看起来是这样的。当我运行它时，我可以进行交互并保持持续的对话。创建持续对话聊天机器人的代码在名为`main_conversation.py`的文件中。

```py
from langchain_openai import ChatOpenAI
from langchain_core.prompts import HumanMessagePromptTemplate, ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain.memory import ConversationBufferMemory
from langchain_core.runnables import RunnablePassthrough
import os
import dotenv

dotenv.load_dotenv()
llmclient = ChatOpenAI(openai_api_key=os.getenv("OPENAI_API"))

memory = ConversationBufferMemory(memory_key="messagememory", return_messages=True)

prompt = ChatPromptTemplate(
    input_variables=["humaninput"],
    messages=[
        MessagesPlaceholder(variable_name="messagememory"),  
        HumanMessagePromptTemplate.from_template("{humaninput}")  
    ]
)

chain = (
    RunnablePassthrough.assign(
        messagememory=lambda x: memory.load_memory_variables({})["messagememory"]
    ) 
    | prompt  
    | llmclient 
    | StrOutputParser()  
)

while True:
    humaninput = input(">> ")
    result = chain.invoke({"humaninput": humaninput})   
    print(result)
    memory.save_context({"humaninput": humaninput}, {"output": result}) 
```

![图片](img/85acf2f44017da318dd44046e4c46598.png)

它正确地回答了每个问题。现在让我关闭这个会话，通过重新运行代码来重新启动会话。

![图片](img/84265526ccd41f15a22ef84cbedb9e81.png)

显然，它没有回忆起过去的会话。但如果你考虑任何可用的 AI 聊天机器人，期望是在你返回会话时能够继续对话。所以，让我们尝试实现这一点。

* * *

## 会话间的持久记忆

我现在将导入`FileChatMessageHistory`来将所有聊天存储到一个名为`messagememory.json`的外部 JSON 文件中，该文件保存在同一文件夹中。当我重新打开会话时，我将使用此文件重新加载聊天并从那里开始。

```py
from langchain_community.chat_message_histories import FileChatMessageHistory

memory = ConversationBufferMemory(
    chat_memory=FileChatMessageHistory("messagememory.json"),
    memory_key="messagememory",
    return_messages=True
)
```

这个简单的功能将过去的交互转变为持久的交互，可以在会话之间继续，提供长期上下文。

然而，如果你处理多个用户或非常长的对话，请注意考虑以下因素，因为这可能需要管理这些 JSON 文件。考虑数据库存储以获得更好的性能和可扩展性可能是一个好主意。将对话存储在文件中可能还需要额外的安全层。

### 将一切整合

现在代码看起来是这样的。当我运行它时，我可以在多个会话中进行交互并保持持续的对话。创建持久对话聊天机器人的代码在名为`main_persistence.py`的文件中。

```py
from langchain_openai import ChatOpenAI
from langchain_core.prompts import HumanMessagePromptTemplate, ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain.memory import ConversationBufferMemory
from langchain_core.runnables import RunnablePassthrough
from langchain_community.chat_message_histories import FileChatMessageHistory
import os
import dotenv

dotenv.load_dotenv()
llmclient = ChatOpenAI(openai_api_key=os.getenv("OPENAI_API"))

memory = ConversationBufferMemory(
    chat_memory=FileChatMessageHistory("messagememory.json"),
    memory_key="messagememory",
    return_messages=True
)

prompt = ChatPromptTemplate(
    input_variables=["humaninput"],
    messages=[
        MessagesPlaceholder(variable_name="messagememory"),  
        HumanMessagePromptTemplate.from_template("{humaninput}")  
    ]
)

chain = (
    RunnablePassthrough.assign(
        messagememory=lambda x: memory.load_memory_variables({})["messagememory"]
    ) 
    | prompt  
    | llmclient 
    | StrOutputParser()  
)

while True:
    humaninput = input(">> ")
    result = chain.invoke({"humaninput": humaninput})   
    print(result)
    memory.save_context({"humaninput": humaninput}, {"output": result}) 
```

![图片](img/babd86c0855a070ba7652feacd2b9645.png)

它正确地回答了每个问题。现在让我关闭这个会话，通过重新运行代码来重新启动会话。

![图片](img/9d673ebc4111fd09818677197a8bd548.png)

它现在能够在重新启动会话后继续对话。

## 接下来是什么！

在这篇文章中，我介绍了使用 LangChain 和 OpenAI 构建一个简单的问答机器人的过程，将其演变成一个具有记忆功能的对话机器人，最终将其转变为在会话之间保留对话的持久机器人。从这里，你可以通过以下方式扩展其功能：

+   与网络界面集成以实现更广泛的可访问性。您可以查看 – [使用 OpenAI、Python 和 Shiny 将 LLM 聊天机器人集成到您的 Web 应用程序中](https://medium.com/towards-data-science/incorporate-an-llm-chatbot-into-your-web-application-with-openai-python-and-shiny-fe78673a5d26)

+   添加特定的知识库，使机器人成为特定领域的专家。您可以查看 – [如何使用 Python 和 OpenAI 构建微调的客户支持聊天机器人](https://medium.com/data-science-at-microsoft/how-to-build-a-fine-tuned-customer-service-chatbot-with-python-and-openai-88e221e5bf36)

希望这篇教程能帮助你认识到 LangChain 在极大地简化构建具有长期记忆的对话机器人的过程中的力量。祝编码愉快！

* * *

重新创建本文中所有内容的代码可以在[`github.com/deepshamenghani/langchain_openai_persistence`](https://github.com/deepshamenghani/langchain_openai_persistence)找到。

如果你想，可以在[LinkedIn](https://www.linkedin.com/in/deepshamenghani/)上找到我。

* * *

本文中的所有图片均为作者创作，除非另有说明。
