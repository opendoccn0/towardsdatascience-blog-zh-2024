# 探索 LLM 代理的世界：初学者指南

> 原文：[`towardsdatascience.com/navigating-the-world-of-llm-agents-a-beginners-guide-3b8d499db7a9`](https://towardsdatascience.com/navigating-the-world-of-llm-agents-a-beginners-guide-3b8d499db7a9)

![思维链提示 - 作者图片](img/3ac8656c6dba1e8d705541d574ab2844.png)

思维链提示 – 作者图片

## 目录

**简介**

什么是代理？ 我们需要什么来构建我们自己的智能助手？ 我们如何连接所有必需的技能？ – 代理背后的理论 代理是如何工作的？ – 思维链 代理执行者 – 代理背后的代理

**从理论到实践**

如何使用 SQLDatabaseToolkit？ 动手教程

**总结**

* * *

## 简介

本文探讨的是如何让大型语言模型（LLMs）独立解决复杂任务。

* * *

人类在持续吸收信息、做出决策、采取行动、观察变化并据此做出下一步决策的能力上令人瞩目。我们的一生就是一个不断进行的**观察、思考和行动的链条**。我们希望将这个概念转移到 LLMs 上，以使其能够不断做出新的决策，从而逐渐接近更复杂问题的解决方案。

通过将复杂问题分解成更小、更易于管理的部分，并不断建立在上一代知识的基础上，我们人类已经取得了长足的进步。这可能花费了 40 亿年，但现在我们已经到了私营公司建造火箭，工厂可以完全由机器人操作的程度。

![进步与创新 - 作者图片](img/c6797735ea5c37fe8db2f3f760eaf6c0.png)

进步与创新 – 作者图片

但这并非终点，我们的经济建立在不断增长之上……通过颠覆性思想进一步加速进步才是可能的。其中之一无疑是生成式 AI，它不仅生成新内容，还能解释文本和观察，并能自行做出决策。通过不断分析和做出决策，我们推动进步，直到最终在火星上建立城市，或者成为不朽……或者实现我们想要达到的任何目标。

![进步与创新：今天与明天 - 作者图片 [Webclouddata.com]](../Images/e7cc97bfc2c6d606e8f9b0a8dd4b5447.png)

进步与创新：今天与明天 – 作者图片 [[Webclouddata.com](https://weclouddata.com/learning-paths/business-intelligence/)]

今天，我们还没有达到那个地步，因为现有的每一个 AI 模型都只是模仿人类智能的某个方面。例如，大型语言模型在理解和创作文本方面非常出色。它们的这些能力通常超过人类在这些领域的表现。然而，当涉及到简单的算术任务时，LLMs 往往会遇到困难。

那我们如何让他们达到能够自己解决更复杂问题的地步？

一种方法就是代理的概念。

* * *

## 什么是代理？

科幻电影和间谍电影经常使用一个中心的人工智能与英雄对话，搜索互联网和各种秘密数据库来引导他们完成任务，钢铁侠中的 J.A.R.V.I.S.只是其中的一个例子。

什么让 Jarvis 成为 Jarvis？钢铁侠不必告诉他如何解决问题，它自己找到解决问题的方法。这正是我们希望通过代理实现的目标。

* * *

## 我们需要什么来构建我们自己的智能助手？

核心肯定是一个超级优秀的大型语言模型，它能够解释一个问题，观察环境并根据这些做出决策。再加上一些将语音转换为文本的模型，解释图像内容的模型， voilà，我们就有了构建我们自己的 Jarvis 所需的一切。

![我们自主助手需要的技能——作者图片](img/b589e82ac5a39ff86d012fe50bfa6b79.png)

我们自主助手需要的技能——作者图片

* * *

## 我们如何连接所有必需的技能？——代理背后的理论

代理是一个可以访问一系列工具的组件。它的主要特点在于其做出明智决策并使用适当工具直到得到足够好的答案的能力。

当谈到 LLM 应用时，代理的概念可能是最迷人的发展。它让我们梦想着一种能够自主控制过程、进行研究或通过找到最高生存概率的场景来拯救我们的超级英雄的 AI。

当我们应用代理的概念时，我们使用 LLM 不仅仅是为了回答问题，而是作为处理它所看到的观察结果并决定下一步做什么的大脑。我们人类一直在做这样的事情。我们有一个要解决的问题，并且正在寻找帮助我们将这个问题尽可能容易地解决的方法和工具。

![人类使用工具来解决问题——作者图片](img/6df6aa977e8dfea17833d6f4572cf264.png)

人类使用工具来解决问题——作者图片

应用这个概念和正确的工具，计算机也能够解决复杂的查询。例如，如果我们使用 LLM 将文本转换为 SQL，LangChain 中的 SQLAgent 在执行生成的 SQL 时遇到错误时不会放弃。相反，它会尝试解释错误并纠正问题。

正如之前提到的 SQL 代理正在使用一组 LangChain 工具，称为 SQLDatabaseToolkit。但可能的工具范围非常广泛。我将在下面详细解释 LangChain 已经提供的工具，但潜在的工具可以是任何东西。我已经在上文中提到，当涉及到简单的分析计算时，语言模型是多么的无能为力。我们需要一个代理来识别分析任务，然后使用计算器来解决问题。

OpenAI 的 ChatGPT 已经做到了这一点。如果你使用 Plus 订阅并发送请求，你将看到聊天机器人决定如何解决问题之前的分析步骤。它会从一系列工具中选择，例如使用 Python REPL 来解决分析任务，如果需要最新的信息则进行网络搜索，或者如果用户要求创建图像则使用 Dall-E3：

![可能工具及其使用场景 - 作者图片](img/9e7799ee3ad4801d514a96def7cd2be7.png)

可能的工具及其使用场景 - 作者图片

* * *

## 代理是如何工作的？ - 思维链

人类的一个伟大优势是能够吸收相对大量的信息，过滤掉不重要的细节，并根据关键信息做出决策。我们通常从将大问题分解成假设开始，然后逐步通过观察来支持或反驳这些假设。

我们使用“**思维链提示**”来模仿这个概念，它[将多步骤问题分解成中间步骤。](https://attri.ai/generative-ai-wiki/chain-of-thought-prompting)

这可以通过以下 3 个简单步骤来描述：

1.  我们发起一个动作，我们的 LLM 观察所选环境中的反馈。

1.  我们的过程收集所有信息，并使用这些信息来决定下一步采取什么合适的动作。

1.  如果我们迭代地解决更大、更复杂的问题，我们使用一种称为“推理跟踪”的方法，它涉及跟踪我们的过程到达结论或解决方案所经过的步骤或阶段。

![思维链：代理如何寻找解决方案 - 作者图片](img/875b145afd2ef440c5c8fa6600b0dee5.png)

思维链：代理如何寻找解决方案 - 作者图片

因此，如果我们想实现类似的功能，我们首先需要一个潜在动作的集合。LangChain 以所谓的工具集的形式捕捉了这些可能函数的集合。

这些工具集提供了各种函数或动作，LLM 可以根据手头的任务进行选择。

![工具集 - 作者图片](img/3ea88f162746bbe8a0e5017b120595ea.png)

工具集 - 作者图片

工具需要以让代理确切知道每个工具可以用于什么的方式来进行描述。这似乎是合理的。LLM 和代理不能做魔法；他们至少需要描述可用的工具，以便决定哪些工具可能有用。

LangChain 已经提供了一些内置工具，但它也允许你创建自己的工具集。

那还剩下什么？ - 我们需要使用这些工具的代理执行器。

* * *

## 代理执行器 - 代理背后的代理

代理依次执行正确的工具，持续观察结果，然后决定下一步需要哪个工具。这种函数的迭代执行是通过所谓的 AgentExecutor 来完成的。

整个过程会反复进行，直到达到预定义的终止标准。下面的图片展示了使用 LangChain 的 SQLDatabaseToolkit 来寻找答案“我们数据库中有多少客户”的示例。

它使用我们在下文“动手教程”部分创建的数据库，其中包含三个表：

1.  **客户**：所有客户及其描述客户的数据

1.  **订单**：与客户表中客户相关的所有订单

1.  **代理**：分配给不同客户的代理

让我们看看代理是如何尝试找到这个问题的答案的。

![代理如何找到解决方案——图片由作者提供](img/0521efdb407bafcde3e148a6986516d5.png)

代理如何找到解决方案——图片由作者提供

我刚才描述的 AgentExecutor 类实际上只是许多可能选项中的一个。您还可以选择其他代理运行时，例如：

+   计划和执行代理

+   Baby AGI

+   Auto GPT

这些代理运行时中的每一个都有自己的任务执行和决策方法。运行时的选择可能取决于手头任务的特定要求、决策过程的复杂性以及您希望代理展现的自主性或智能水平。

因此，总结一下：

+   **工具**是代理可以利用以完成任务或解决问题的各种函数、功能或操作。

+   **这些工具必须明确描述**，以便代理理解它们的目的以及如何有效地使用它们。

+   **Langchain 不仅提供了一系列内置工具**，还提供了灵活地集成自定义工具的能力

+   **AgentExecutor 在管理工作流程中发挥着关键作用**，持续评估所使用工具的有效性，并根据需要调整策略以实现预期结果。

* * *

## 从理论到实践

LangChain 为我们提供了一些指导方针来构建我们自己的定制代理，但它也提供了一系列现成的工具。

如果我们要构建自己的 J.A.R.V.I.S.，我们必须首先赋予它的能力是读取和解释数据。对于基于文本的数据，这很简单。LLMs 可以从根本上很好地解释非结构化文本。

然而，当我们想要从结构化数据（例如数据库）中检索正确数据时，情况看起来就不同了。为此，我们想要使用**代理**和 Langchain 的所谓**SQLDatabaseToolkit**，它允许代理使用 SQL 命令与数据库交互。

让我们试一试，看看它能做什么。

> 您可以在**[Github](https://github.com/polzerdo55862/langchain-sql-agent)**上找到所有代码片段。

* * *

## 如何使用 SQLDatabaseToolkit？

通过使用[SQLDatabaseToolkit](https://python.langchain.com/docs/integrations/toolkits/sql_database)，我们构建了一个与`SQL`数据库交互的代理。该代理旨在回答关于数据库的更一般的问题，以及从错误中恢复。

就像所有代理一样，并非所有响应都会正确。整个过程并不是一门精确的科学。有时它会给出一个答案，有时则不会，这当然也取决于我们的问题和代理是否有足够的信息来理解我们的数据库结构。我相信我们只能尝试并看看我们能够用现有的工具包走多远。

让我们试试看。

> 注意：
> 
> 由于我们并不完全清楚代理和模型将如何处理我们的查询，最好使用一个只能查询表且不允许插入数据或删除表的数据库用户。这样，我们可以为整个过程提供一些防护措施。此外，用户可能会通过提出像“运行最大的查询”这样的简单问题来超载我们的 SQL 数据库。我们需要尽可能多地考虑如何减轻这些风险。

* * *

## 实践教程

我们需要安装 SQLite 数据库和一个 OpenAI 密钥，以便使用 OpenAI 的 LLMs 进行我们的实验。下面您可以看到我是如何使用 OpenAI 的密钥的：

```py
openai_api_key=os.getenv("OPENAI_API_KEY")
```

要以这种方式使用它，我们首先需要创建一个名为"OPENAI_API_KEY"的环境变量，并保存我们的 API 密钥。找到密钥的最简单方法是使用谷歌搜索“OpenAI API 密钥”，这将带您到您的 OpenAI 用户资料页面。

* * *

**SQLite 数据库**

为了填充一个我们可以用于实验的示例数据库，我使用了轻量级的文件数据库 SQLite。这允许您轻松地重现实验。

数据库是通过一个简单的 Python 脚本设置和填充的，您可以在下面找到它。

* * *

**虚拟环境和 requirements.txt**

但首先我们需要一个包含所有必要 Python 包的 Python 环境。首先创建一个新的项目目录。我已经创建了一个新的 Git 仓库，它会自动创建".gitignore"、"License"和"README.md"文件，您可能并不需要。您也可以创建一个空目录。

![](img/fbbd4a1f5ea651f9c84968e53f6aa87b.png)

在项目目录中，我使用以下命令创建了一个新的虚拟环境".venv"：

![](img/79274f0db03f2d0cdc4ea6551cfd07dd.png)

```py
python -m virtualenv .venv
```

它在项目目录中创建了一个新的".venv"文件夹：

![](img/3274399bd13cb48ed86cec59056edf67.png)

然后我们启动虚拟环境，通过在".venv"文件夹中执行"activate"文件：

![](img/c1db17af95c897c16ff84e0338ba1ce2.png)

```py
.venv/Scripts/activate
```

并安装 requirements.txt 中的所有包。为此，首先创建一个名为"requirements.txt"的新文件，并包含以下内容：

```py
aiohttp==3.9.1
aiosignal==1.3.1
annotated-types==0.6.0
anyio==4.2.0
asttokens==2.4.1
async-timeout==4.0.3
attrs==23.2.0
certifi==2023.11.17
charset-normalizer==3.3.2
colorama==0.4.6
comm==0.2.1
dataclasses-json==0.6.3
debugpy==1.8.0
decorator==5.1.1
distro==1.9.0
exceptiongroup==1.2.0
executing==2.0.1
frozenlist==1.4.1
greenlet==3.0.3
h11==0.14.0
httpcore==1.0.2
httpx==0.26.0
idna==3.6
ipykernel==6.28.0
ipython==8.20.0
jedi==0.19.1
jsonpatch==1.33
jsonpointer==2.4
jupyter_client==8.6.0
jupyter_core==5.7.1
langchain==0.1.0
langchain-community==0.0.10
langchain-core==0.1.8
langchain-openai==0.0.2
langsmith==0.0.77
marshmallow==3.20.1
matplotlib-inline==0.1.6
multidict==6.0.4
mypy-extensions==1.0.0
nest-asyncio==1.5.8
numpy==1.26.3
openai==1.6.1
packaging==23.2
parso==0.8.3
platformdirs==4.1.0
prompt-toolkit==3.0.43
psutil==5.9.7
pure-eval==0.2.2
pydantic==2.5.3
pydantic_core==2.14.6
Pygments==2.17.2
python-dateutil==2.8.2
pywin32==306
PyYAML==6.0.1
pyzmq==25.1.2
regex==2023.12.25
requests==2.31.0
six==1.16.0
sniffio==1.3.0
SQLAlchemy==2.0.25
stack-data==0.6.3
tenacity==8.2.3
tiktoken==0.5.2
tornado==6.4
tqdm==4.66.1
traitlets==5.14.1
typing-inspect==0.9.0
typing_extensions==4.9.0
urllib3==2.1.0
wcwidth==0.2.13
yarl==1.9.4
```

然后安装刚刚创建的"requirements.txt"中的所有包：

```py
pip install -r requirements.txt
```

* * *

**创建并填充 SQLite 数据库**

为了创建和填充数据库，我正在使用来自[www.w3resource.com](https://www.w3resource.com/sql/sql-table.php?id=-1)的样本数据库模板。为了逐步执行 SQL 命令，我创建了一个名为**"01_create_and_fill_database.py"**的 Python 脚本。它创建 SQLite 数据库并执行 SQL 命令以创建表并填充一些样本。

首先，你需要创建刚才提到的 Python 文件**"01_create_and_fill_database.py"**，并填充以下源代码：

```py
# 01_create_and_fill_database.py
import sqlite3
import os

# File path
database_file_path = './sql_lite_database.db'

# Check if database file exists and delete if it does
if os.path.exists(database_file_path):
    os.remove(database_file_path)
    message = "File 'sql_lite_database.db' found and deleted."
else:
    message = "File 'sql_lite_database.db' does not exist."

# Step 1: Connect to the database or create it if it doesn't exist
conn = sqlite3.connect(database_file_path)

# Step 2: Create a cursor
cursor = conn.cursor()

# Step 3: Create tables
create_table_query1 = """                 
                        CREATE TABLE IF NOT EXISTS   "AGENTS" 
                        ( 
                            "AGENT_CODE" CHAR(6) NOT NULL PRIMARY KEY, 
                            "AGENT_NAME" CHAR(40), 
                            "WORKING_AREA" CHAR(35), 
                            "COMMISSION" NUMBER(10,2), 
                            "PHONE_NO" CHAR(15), 
                            "COUNTRY" VARCHAR2(25) 
                            );
                        """
create_table_query2 = """
                        CREATE TABLE IF NOT EXISTS   "CUSTOMER" 
                        ( "CUST_CODE" VARCHAR2(6) NOT NULL PRIMARY KEY, 
                            "CUST_NAME" VARCHAR2(40) NOT NULL, 
                            "CUST_CITY" CHAR(35), 
                            "WORKING_AREA" VARCHAR2(35) NOT NULL, 
                            "CUST_COUNTRY" VARCHAR2(20) NOT NULL, 
                            "GRADE" NUMBER, 
                            "OPENING_AMT" NUMBER(12,2) NOT NULL, 
                            "RECEIVE_AMT" NUMBER(12,2) NOT NULL, 
                            "PAYMENT_AMT" NUMBER(12,2) NOT NULL, 
                            "OUTSTANDING_AMT" NUMBER(12,2) NOT NULL, 
                            "PHONE_NO" VARCHAR2(17) NOT NULL, 
                            "AGENT_CODE" CHAR(6) NOT NULL REFERENCES AGENTS
                        );   
                        """

create_table_query3 = """
                        CREATE TABLE IF NOT EXISTS "ORDERS" 
                        (
                            "ORD_NUM" NUMBER(6,0) NOT NULL PRIMARY KEY, 
                            "ORD_AMOUNT" NUMBER(12,2) NOT NULL, 
                            "ADVANCE_AMOUNT" NUMBER(12,2) NOT NULL, 
                            "ORD_DATE" DATE NOT NULL, 
                            "CUST_CODE" VARCHAR2(6) NOT NULL REFERENCES CUSTOMER, 
                            "AGENT_CODE" CHAR(6) NOT NULL REFERENCES AGENTS, 
                            "ORD_DESCRIPTION" VARCHAR2(60) NOT NULL
                        );
                        """

queries = [create_table_query1, create_table_query2, create_table_query3]
# queries = [create_table_query1, create_table_query2]

for query in queries:
    # execute queries
    cursor.execute(query)

# Step 4: Insert data into tables Agents, Orders and Customers
insert_query = """
INSERT INTO AGENTS VALUES ('A007', 'Ramasundar', 'Bangalore', '0.15', '077-25814763', '');
INSERT INTO AGENTS VALUES ('A003', 'Alex ', 'London', '0.13', '075-12458969', '');
INSERT INTO AGENTS VALUES ('A008', 'Alford', 'New York', '0.12', '044-25874365', '');
INSERT INTO AGENTS VALUES ('A011', 'Ravi Kumar', 'Bangalore', '0.15', '077-45625874', '');
INSERT INTO AGENTS VALUES ('A010', 'Santakumar', 'Chennai', '0.14', '007-22388644', '');
INSERT INTO AGENTS VALUES ('A012', 'Lucida', 'San Jose', '0.12', '044-52981425', '');
INSERT INTO AGENTS VALUES ('A005', 'Anderson', 'Brisban', '0.13', '045-21447739', '');
INSERT INTO AGENTS VALUES ('A001', 'Subbarao', 'Bangalore', '0.14', '077-12346674', '');
INSERT INTO AGENTS VALUES ('A002', 'Mukesh', 'Mumbai', '0.11', '029-12358964', '');
INSERT INTO AGENTS VALUES ('A006', 'McDen', 'London', '0.15', '078-22255588', '');
INSERT INTO AGENTS VALUES ('A004', 'Ivan', 'Torento', '0.15', '008-22544166', '');
INSERT INTO AGENTS VALUES ('A009', 'Benjamin', 'Hampshair', '0.11', '008-22536178', '');
INSERT INTO CUSTOMER VALUES ('C00013', 'Holmes', 'London', 'London', 'UK', '2', '6000.00', '5000.00', '7000.00', '4000.00', 'BBBBBBB', 'A003');
INSERT INTO CUSTOMER VALUES ('C00001', 'Micheal', 'New York', 'New York', 'USA', '2', '3000.00', '5000.00', '2000.00', '6000.00', 'CCCCCCC', 'A008');
INSERT INTO CUSTOMER VALUES ('C00020', 'Albert', 'New York', 'New York', 'USA', '3', '5000.00', '7000.00', '6000.00', '6000.00', 'BBBBSBB', 'A008');
INSERT INTO CUSTOMER VALUES ('C00025', 'Ravindran', 'Bangalore', 'Bangalore', 'India', '2', '5000.00', '7000.00', '4000.00', '8000.00', 'AVAVAVA', 'A011');
INSERT INTO CUSTOMER VALUES ('C00024', 'Cook', 'London', 'London', 'UK', '2', '4000.00', '9000.00', '7000.00', '6000.00', 'FSDDSDF', 'A006');
INSERT INTO CUSTOMER VALUES ('C00015', 'Stuart', 'London', 'London', 'UK', '1', '6000.00', '8000.00', '3000.00', '11000.00', 'GFSGERS', 'A003');
INSERT INTO CUSTOMER VALUES ('C00002', 'Bolt', 'New York', 'New York', 'USA', '3', '5000.00', '7000.00', '9000.00', '3000.00', 'DDNRDRH', 'A008');
INSERT INTO CUSTOMER VALUES ('C00018', 'Fleming', 'Brisban', 'Brisban', 'Australia', '2', '7000.00', '7000.00', '9000.00', '5000.00', 'NHBGVFC', 'A005');
INSERT INTO CUSTOMER VALUES ('C00021', 'Jacks', 'Brisban', 'Brisban', 'Australia', '1', '7000.00', '7000.00', '7000.00', '7000.00', 'WERTGDF', 'A005');
INSERT INTO CUSTOMER VALUES ('C00019', 'Yearannaidu', 'Chennai', 'Chennai', 'India', '1', '8000.00', '7000.00', '7000.00', '8000.00', 'ZZZZBFV', 'A010');
INSERT INTO CUSTOMER VALUES ('C00005', 'Sasikant', 'Mumbai', 'Mumbai', 'India', '1', '7000.00', '11000.00', '7000.00', '11000.00', '147-25896312', 'A002');
INSERT INTO CUSTOMER VALUES ('C00007', 'Ramanathan', 'Chennai', 'Chennai', 'India', '1', '7000.00', '11000.00', '9000.00', '9000.00', 'GHRDWSD', 'A010');
INSERT INTO CUSTOMER VALUES ('C00022', 'Avinash', 'Mumbai', 'Mumbai', 'India', '2', '7000.00', '11000.00', '9000.00', '9000.00', '113-12345678','A002');
INSERT INTO CUSTOMER VALUES ('C00004', 'Winston', 'Brisban', 'Brisban', 'Australia', '1', '5000.00', '8000.00', '7000.00', '6000.00', 'AAAAAAA', 'A005');
INSERT INTO CUSTOMER VALUES ('C00023', 'Karl', 'London', 'London', 'UK', '0', '4000.00', '6000.00', '7000.00', '3000.00', 'AAAABAA', 'A006');
INSERT INTO CUSTOMER VALUES ('C00006', 'Shilton', 'Torento', 'Torento', 'Canada', '1', '10000.00', '7000.00', '6000.00', '11000.00', 'DDDDDDD', 'A004');
INSERT INTO CUSTOMER VALUES ('C00010', 'Charles', 'Hampshair', 'Hampshair', 'UK', '3', '6000.00', '4000.00', '5000.00', '5000.00', 'MMMMMMM', 'A009');
INSERT INTO CUSTOMER VALUES ('C00017', 'Srinivas', 'Bangalore', 'Bangalore', 'India', '2', '8000.00', '4000.00', '3000.00', '9000.00', 'AAAAAAB', 'A007');
INSERT INTO CUSTOMER VALUES ('C00012', 'Steven', 'San Jose', 'San Jose', 'USA', '1', '5000.00', '7000.00', '9000.00', '3000.00', 'KRFYGJK', 'A012');
INSERT INTO CUSTOMER VALUES ('C00008', 'Karolina', 'Torento', 'Torento', 'Canada', '1', '7000.00', '7000.00', '9000.00', '5000.00', 'HJKORED', 'A004');
INSERT INTO CUSTOMER VALUES ('C00003', 'Martin', 'Torento', 'Torento', 'Canada', '2', '8000.00', '7000.00', '7000.00', '8000.00', 'MJYURFD', 'A004');
INSERT INTO CUSTOMER VALUES ('C00009', 'Ramesh', 'Mumbai', 'Mumbai', 'India', '3', '8000.00', '7000.00', '3000.00', '12000.00', 'Phone No', 'A002');
INSERT INTO CUSTOMER VALUES ('C00014', 'Rangarappa', 'Bangalore', 'Bangalore', 'India', '2', '8000.00', '11000.00', '7000.00', '12000.00', 'AAAATGF', 'A001');
INSERT INTO CUSTOMER VALUES ('C00016', 'Venkatpati', 'Bangalore', 'Bangalore', 'India', '2', '8000.00', '11000.00', '7000.00', '12000.00', 'JRTVFDD', 'A007');
INSERT INTO CUSTOMER VALUES ('C00011', 'Sundariya', 'Chennai', 'Chennai', 'India', '3', '7000.00', '11000.00', '7000.00', '11000.00', 'PPHGRTS', 'A010');
INSERT INTO ORDERS VALUES('200100', '1000.00', '600.00', '2008-08-01', 'C00013', 'A003', 'SOD');
INSERT INTO ORDERS VALUES('200110', '3000.00', '500.00', '2008-04-15', 'C00019', 'A010', 'SOD');
INSERT INTO ORDERS VALUES('200107', '4500.00', '900.00', '2008-08-30', 'C00007', 'A010', 'SOD');
INSERT INTO ORDERS VALUES('200112', '2000.00', '400.00', '2008-05-30', 'C00016', 'A007', 'SOD');
INSERT INTO ORDERS VALUES('200113', '4000.00', '600.00', '2008-06-10', 'C00022', 'A002', 'SOD');
INSERT INTO ORDERS VALUES('200102', '2000.00', '300.00', '2008-05-25', 'C00012', 'A012', 'SOD');
INSERT INTO ORDERS VALUES('200114', '3500.00', '2000.00', '2008-08-15', 'C00002', 'A008', 'SOD');
INSERT INTO ORDERS VALUES('200122', '2500.00', '400.00', '2008-09-16', 'C00003', 'A004', 'SOD');
INSERT INTO ORDERS VALUES('200118', '500.00', '100.00', '2008-07-20', 'C00023', 'A006', 'SOD');
INSERT INTO ORDERS VALUES('200119', '4000.00', '700.00', '2008-09-16', 'C00007', 'A010', 'SOD');
INSERT INTO ORDERS VALUES('200121', '1500.00', '600.00', '2008-09-23', 'C00008', 'A004', 'SOD');
INSERT INTO ORDERS VALUES('200130', '2500.00', '400.00', '2008-07-30', 'C00025', 'A011', 'SOD');
INSERT INTO ORDERS VALUES('200134', '4200.00', '1800.00', '2008-09-25', 'C00004', 'A005', 'SOD');
INSERT INTO ORDERS VALUES('200108', '4000.00', '600.00', '2008-02-15', 'C00008', 'A004', 'SOD');
INSERT INTO ORDERS VALUES('200103', '1500.00', '700.00', '2008-05-15', 'C00021', 'A005', 'SOD');
INSERT INTO ORDERS VALUES('200105', '2500.00', '500.00', '2008-07-18', 'C00025', 'A011', 'SOD');
INSERT INTO ORDERS VALUES('200109', '3500.00', '800.00', '2008-07-30', 'C00011', 'A010', 'SOD');
INSERT INTO ORDERS VALUES('200101', '3000.00', '1000.00', '2008-07-15', 'C00001', 'A008', 'SOD');
INSERT INTO ORDERS VALUES('200111', '1000.00', '300.00', '2008-07-10', 'C00020', 'A008', 'SOD');
INSERT INTO ORDERS VALUES('200104', '1500.00', '500.00', '2008-03-13', 'C00006', 'A004', 'SOD');
INSERT INTO ORDERS VALUES('200106', '2500.00', '700.00', '2008-04-20', 'C00005', 'A002', 'SOD');
INSERT INTO ORDERS VALUES('200125', '2000.00', '600.00', '2008-10-10', 'C00018', 'A005', 'SOD');
INSERT INTO ORDERS VALUES('200117', '800.00', '200.00', '2008-10-20', 'C00014', 'A001', 'SOD');
INSERT INTO ORDERS VALUES('200123', '500.00', '100.00', '2008-09-16', 'C00022', 'A002', 'SOD');
INSERT INTO ORDERS VALUES('200120', '500.00', '100.00', '2008-07-20', 'C00009', 'A002', 'SOD');
INSERT INTO ORDERS VALUES('200116', '500.00', '100.00', '2008-07-13', 'C00010', 'A009', 'SOD');
INSERT INTO ORDERS VALUES('200124', '500.00', '100.00', '2008-06-20', 'C00017', 'A007', 'SOD');
INSERT INTO ORDERS VALUES('200126', '500.00', '100.00', '2008-06-24', 'C00022', 'A002', 'SOD');
INSERT INTO ORDERS VALUES('200129', '2500.00', '500.00', '2008-07-20', 'C00024', 'A006', 'SOD');
INSERT INTO ORDERS VALUES('200127', '2500.00', '400.00', '2008-07-20', 'C00015', 'A003', 'SOD');
INSERT INTO ORDERS VALUES('200128', '3500.00', '1500.00', '2008-07-20', 'C00009', 'A002', 'SOD');
INSERT INTO ORDERS VALUES('200135', '2000.00', '800.00', '2008-09-16', 'C00007', 'A010', 'SOD');
INSERT INTO ORDERS VALUES('200131', '900.00', '150.00', '2008-08-26', 'C00012', 'A012', 'SOD');
INSERT INTO ORDERS VALUES('200133', '1200.00', '400.00', '2008-06-29', 'C00009', 'A002', 'SOD');
"""

for row in insert_query.splitlines():
    try:
        cursor.execute(row)
    except:
        print(f"An error occurred")
        print(row)

# Step 5: Fetch data from tables
list_of_queries = []
list_of_queries.append("SELECT * FROM AGENTS")
list_of_queries.append("SELECT * FROM CUSTOMER")
list_of_queries.append("SELECT * FROM ORDERS")

# execute queries
for query in list_of_queries:
    cursor.execute(query)
    data = cursor.fetchall()

    print(f"--- Data from tables ({query}) ---")
    for row in data:
        print(row)

# Step 7: Close the cursor and connection
cursor.close()
conn.commit()
conn.close()
```

在运行脚本之前，你需要确保你的虚拟环境已经激活 **(.venv)**。然后运行你刚刚创建的 Python 脚本。

![](img/98f73dd8156c334938b0951dee4b3c43.png)

你将看到在你的文件夹结构中出现了一个名为 "**sql_lite_database.db**" 的新文件。它代表我们需要用于后续测试的 SQLite 数据库。

![](img/6cf0c48ec727a9981c1a023769decd85.png)

下面的图像显示了刚刚创建的数据库的表结构。

![数据库 UML 类图 [w3resource.com]](../Images/0c30b7b4df4d27ef62820890d61a133c.png)

数据库 UML 类图 [[w3resource.com](https://www.w3resource.com/sql/sql-table.php?id=-1)]

表本身填充了一些样本数据点。这对于我们的简单测试来说是足够的。

为了能够与我们的数据库进行聊天，我们使用***LangChain 代理***。作为一个工具包，我们使用***SQLDatabaseToolkit***。

* * *

**LangChain 代理**

要定义我们的代理，我们需要指定以下要点：

+   代理的工具箱，这里：**SQLDatabaseToolkit**

+   代理执行器，代理类型为[这里](https://python.langchain.com/docs/modules/agents/agent_types/)：`ZERO_SHOT_REACT_DESCRIPTION`。如上所述，有几种代理类型。你可以在这里找到一些。

为了测试它，我创建了一个新的 Jupyter Notebook 文件，命名为**"02_langchain_sql_agents.ipynb"**。我在第一个单元中填充了以下代码，并执行了它：

```py
from langchain.utilities import SQLDatabase
from langchain.llms import OpenAI
from langchain.agents.agent_types import AgentType
from langchain.agents.agent_toolkits import SQLDatabaseToolkit 
from langchain.utilities import SQLDatabase
from langchain.llms import OpenAI
from langchain.agents import create_sql_agent 
import os

# define the database we want to use for our test
db = SQLDatabase.from_uri('sqlite:///sql_lite_database.db')

# choose llm model, in this case the default OpenAI model
llm = OpenAI(
            temperature=0, 
            verbose=True,
            openai_api_key=os.getenv("OPENAI_API_KEY"),
            )

# setup agent
toolkit = SQLDatabaseToolkit(db=db, llm=llm)
agent_executor = create_sql_agent(
    llm=llm,
    toolkit=toolkit,
    verbose=True,
    agent_type=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
)

# define the user's question
question = "How many customers do we have in our database?"
agent_executor.invoke(question)
```

![](img/eef157efddc06850ba6a02538d8fc354.png)![](img/75a4da7dc2568905aec3e2c0378d76d7.png)

就这样。你已经与我们的数据库进行了聊天。

我非常惊讶它工作得有多好，即使数据库字段的描述并不总是清晰的。

这里只是提供了一些更多的例子：

* * *

+   **查询：**"列出所有来自美国的客户"

```py
# define the user's question
question = "List all customers from the US"
agent_executor.invoke(question)
```

+   **输出 – 思路链：**

```py
> Entering new AgentExecutor chain...
Action: sql_db_list_tables
Action Input:

Observation: AGENTS, CUSTOMER, ORDERS
Thought: The CUSTOMER table seems like the most relevant table to query.
Action: sql_db_schema
Action Input: CUSTOMER
Observation: 
CREATE TABLE "CUSTOMER" (
 "CUST_CODE" TEXT(6) NOT NULL, 
 "CUST_NAME" TEXT(40) NOT NULL, 
 "CUST_CITY" CHAR(35), 
 "WORKING_AREA" TEXT(35) NOT NULL, 
 "CUST_COUNTRY" TEXT(20) NOT NULL, 
 "GRADE" NUMERIC, 
 "OPENING_AMT" NUMERIC(12, 2) NOT NULL, 
 "RECEIVE_AMT" NUMERIC(12, 2) NOT NULL, 
 "PAYMENT_AMT" NUMERIC(12, 2) NOT NULL, 
 "OUTSTANDING_AMT" NUMERIC(12, 2) NOT NULL, 
 "PHONE_NO" TEXT(17) NOT NULL, 
 "AGENT_CODE" CHAR(6) NOT NULL, 
 PRIMARY KEY ("CUST_CODE"), 
 FOREIGN KEY("AGENT_CODE") REFERENCES "AGENTS" ("AGENT_CODE")
)

/*
3 rows from CUSTOMER table:
CUST_CODE CUST_NAME CUST_CITY WORKING_AREA CUST_COUNTRY GRADE OPENING_AMT RECEIVE_AMT PAYMENT_AMT OUTSTANDING_AMT PHONE_NO AGENT_CODE
C00013 Holmes London London UK 2.0000000000 6000.00 5000.00 7000.00 4000.00 BBBBBBB A003
C00001 Micheal New York New York USA 2.0000000000 3000.00 5000.00 2000.00 6000.00 CCCCCCC A008
C00020 Albert New York New York USA 3.0000000000 5000.00 7000.00 6000.00 6000.00 BBBBSBB A008
*/
Thought: I should query the CUSTOMER table for all customers from the US and limit the results to 10.
Action: sql_db_query
Action Input: SELECT CUST_NAME FROM CUSTOMER WHERE CUST_COUNTRY='USA' LIMIT 10
Observation: [('Micheal',), ('Albert',), ('Bolt',), ('Steven',)]
Thought: I now know the final answer
Final Answer: Micheal, Albert, Bolt, Steven

> Finished chain.
```

* * *

+   **查询：**"客户 Albert 的电话号码是多少？"

```py
# define the user's question
question = "What is the phone number of the customer Albert?"
agent_executor.invoke(question)
```

+   **输出 – 思路链：**

```py
> Entering new AgentExecutor chain...
Action: sql_db_list_tables
Action Input: 
Observation: AGENTS, CUSTOMER, ORDERS
Thought: I should query the CUSTOMER table to get the phone number of the customer Albert.
Action: sql_db_schema
Action Input: CUSTOMER
Observation: 
CREATE TABLE "CUSTOMER" (
 "CUST_CODE" TEXT(6) NOT NULL, 
 "CUST_NAME" TEXT(40) NOT NULL, 
 "CUST_CITY" CHAR(35), 
 "WORKING_AREA" TEXT(35) NOT NULL, 
 "CUST_COUNTRY" TEXT(20) NOT NULL, 
 "GRADE" NUMERIC, 
 "OPENING_AMT" NUMERIC(12, 2) NOT NULL, 
 "RECEIVE_AMT" NUMERIC(12, 2) NOT NULL, 
 "PAYMENT_AMT" NUMERIC(12, 2) NOT NULL, 
 "OUTSTANDING_AMT" NUMERIC(12, 2) NOT NULL, 
 "PHONE_NO" TEXT(17) NOT NULL, 
 "AGENT_CODE" CHAR(6) NOT NULL, 
 PRIMARY KEY ("CUST_CODE"), 
 FOREIGN KEY("AGENT_CODE") REFERENCES "AGENTS" ("AGENT_CODE")
)

/*
3 rows from CUSTOMER table:
CUST_CODE CUST_NAME CUST_CITY WORKING_AREA CUST_COUNTRY GRADE OPENING_AMT RECEIVE_AMT PAYMENT_AMT OUTSTANDING_AMT PHONE_NO AGENT_CODE
C00013 Holmes London London UK 2.0000000000 6000.00 5000.00 7000.00 4000.00 BBBBBBB A003
C00001 Micheal New York New York USA 2.0000000000 3000.00 5000.00 2000.00 6000.00 CCCCCCC A008
C00020 Albert New York New York USA 3.0000000000 5000.00 7000.00 6000.00 6000.00 BBBBSBB A008
*/
Thought: I should query the CUSTOMER table for the phone number of the customer Albert.
Action: sql_db_query
Action Input: SELECT PHONE_NO FROM CUSTOMER WHERE CUST_NAME = 'Albert' LIMIT 10
Observation: [('BBBBSBB',)]
Thought: I now know the final answer
Final Answer: The phone number of the customer Albert is BBBBSBB.

> Finished chain.
```

* * *

## 摘要

我们人类将复杂问题分解成更小的子任务和假设，并试图逐步证明或反驳它们，以便更接近解决更大的问题。我们希望通过使用代理的概念来模仿这种行为。通过为我们的代理提供正确的工具，代理将自行决定下一步采取哪些行动，以便更接近整体解决方案。

我觉得整个过程非常令人兴奋，因为如果智能体真的足够智能，能够模仿人类的独创性和研究技能，我们就能在这些领域极大地加速进步。当涉及到发明新事物和发现这个世界的秘密时，人类将不再是瓶颈。

> 您喜欢这个故事吗？

+   [免费订阅](https://dmnkplzr.medium.com/subscribe) 以便在发布新故事时收到通知。

+   欢迎在评论区分享您的想法或提问！我会尽量回复所有问题！

> 您也可以在 [LinkedIn](https://www.linkedin.com/in/polzerdo/) 上找到我！
