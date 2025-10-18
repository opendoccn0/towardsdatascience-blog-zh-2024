# 使用 LLM 从头开始构建知识图谱

> 原文：[`towardsdatascience.com/building-a-knowledge-graph-from-scratch-using-llms-f6f677a17f07`](https://towardsdatascience.com/building-a-knowledge-graph-from-scratch-using-llms-f6f677a17f07)

### 使用 LLM 将你的 Pandas 数据框转换为知识图谱。从头开始构建你自己的 LLM 图构建器，实现 LangChain 的 LLMGraphTransformer，并对你的知识图谱进行问答。

![来自维基百科的关于 1000 部电影的知识图谱 - 图片由作者提供](img/f091836f390d60b5ca788a974905608a.png)

来自维基百科的关于 1000 部电影的知识图谱——图片由作者提供

在今天的 AI 世界中，知识图谱变得越来越重要，因为它们使得 LLM 背后的许多知识检索系统成为可能。许多公司的数据科学团队都在大力投资检索增强生成（RAG），因为它是一种提高 LLM 输出准确性和防止幻觉的有效方式。

但不仅如此；就个人而言，图-RAG 正在使人工智能领域民主化。这是因为在此之前，如果我们想要定制一个模型以适应某个用例——无论是为了娱乐还是商业——我们会有三种选择：在用例所属的行业数据集上预训练模型，以提供更大的数据集曝光；在特定数据集上微调模型；以及上下文提示。

至于预训练，这个选项成本极高且技术性强，对于大多数开发者来说不是一个选择。

微调比预训练更容易，尽管微调的成本取决于模型和训练语料库，但通常是一个更经济的选择。这曾是大多数人工智能开发者的首选策略。然而，每周都会发布新的模型，你需要不断微调新的模型。

第三个选项涉及在提示中直接提供知识。然而，这仅在模型学习所需的知识相对较小的情况下才有效。尽管模型的上下文正在变得越来越庞大，但回忆一个元素的正确性与提供的上下文大小成反比。

三个选项中没有一个听起来是正确的。模型是否有其他选项来学习所有必需的知识，以便在特定任务或主题上专业化？没有。

但是，模型不需要一次性学习所有知识，因为当我们询问 LLM 时，我们很可能试图获取一个或几个信息片段。这时，图-RAG 就出现了，通过提供基于查询的信息检索，检索所需的信息，而不需要任何进一步的训练。

让我们来看看**Graph-RAG**的样子：

+   **图构建**：在这里，我们从数据源创建节点（实体）和边（关系），并将它们加载到我们的知识图谱中。这通常是一个更手动的过程，我们使用查询语言，通常是 OpenCypher，上传实体并将它们通过边相互连接。

+   **节点索引**：这一步涉及到创建一个数据结构，使我们能够有效地检索数据。在知识图谱中，这通常涉及到创建一个向量搜索索引，其中每个索引都与一个向量嵌入相关联。

+   **图检索器**：在这里，我们构建一个检索函数，使我们能够计算相似度得分并检索最相关的节点，这些节点将被用作 LLM 提供答案的上下文。在最简单的情况下，我们计算查询的余弦相似度，将其转换为向量嵌入，并检索向量索引中的所有向量嵌入。

+   **RAG 评估**：最后一步是实际测量 LLM 的准确性和性能。在实验过程中，它有助于评估不同的 LLMs 和 RAG 框架在你的特定用例中的表现。

现在我们已经对 RAG 管道的整体构成有了了解，我们可能会被吸引直接尝试复杂的数学函数来进行图检索，以确保尽可能高的信息检索准确性。但是……等等。我们还没有知识图谱。这一步可能看起来像是数据科学中的经典数据清洗和预处理步骤（无聊……）。但是，如果告诉你有一个更好的替代方案呢？一个引入更多科学和自动化的选项。确实，最近的研究集中在如何自动化知识图谱的构建，因为这一步对于良好的信息检索至关重要。想想看，如果 KG 中的数据不好，你的图-RAG 将无法达到最先进的性能。

在这篇文章中，我们将深入探讨第一步：如何在实际上不构建知识图谱的情况下构建知识图谱。

## 从 CSV 到知识图谱

现在，让我们通过一个实际例子来使事情更加具体。让我们解决一个最重要的存在性问题：看哪部电影？……你有多少次因为工作无聊和疲惫，唯一能做的就是看电影？你开始浏览电影，直到你意识到两个小时已经过去了。

为了解决这个问题，让我们使用一个[维基百科电影数据集](https://www.kaggle.com/datasets/jrobischon/wikipedia-movie-plots)来创建一个知识图谱，并与知识图谱进行对话。首先，让我们通过使用 LLMs 实现一个“从头开始”的解决方案。然后，让我们看看通过 LangChain（截至 2024 年 11 月仍处于实验阶段）的最新实现，LangChain 是最受欢迎且功能强大的 LLM 框架之一，以及另一个流行的 LlamaIndex 解决方案。

让我们从 Kaggle 下载这个公共数据集（[许可证：CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)）：

> [**维基百科电影情节**](https://www.kaggle.com/datasets/jrobischon/wikipedia-movie-plots)

或者如果你很懒，可以直接克隆我的 GitHub 仓库：

> [**GitHub – cristianleoo/rag-knowledge-graph**](https://github.com/cristianleoo/rag-knowledge-graph)

文件夹`knowledge-builder`包含我们将在这篇文章中涵盖的 Jupyter Notebook 和数据。

### 前提条件

在我们开始之前，我们需要访问 Neo4j 桌面和 LLM API 密钥或本地 LLM。如果你已经有了它们，请随意跳过这一部分并转到操作部分。如果没有，让我们设置它们，不用担心，这将是完全免费的。

有几种方式可以利用 Neo4j，但为了简单起见，我们将使用 Neo4j 桌面，因此我们将本地托管数据库。但这是一个小数据集，所以运行这个应用程序不会破坏你的笔记本电脑。

要安装 Neo4j，只需访问[Neo4j 桌面下载页面](https://neo4j.com/download/?utm_source=GSearch&utm_medium=PaidSearch&utm_campaign=Evergreen&utm_content=AMS-Search-SEMCE-DSA-None-SEM-SEM-NonABM&utm_term=&utm_adgroup=DSA&gad_source=1&gclid=CjwKCAiAxea5BhBeEiwAh4t5K2poPd-WtFHvrB6_1SD4ON3P9iVZ4SIZSqrdqDDWPsc7A5bqGwFiVBoCPfcQAvD_BwE)，然后点击下载。安装后打开**Neo4j 桌面**。登录或创建一个**Neo4j 账户**（激活软件所必需）。

登录后，创建一个**新项目**：

+   点击左上角的**`+`**按钮。

+   为你的项目命名（例如，“Wiki Movie KG”）。

在你的项目中，点击**`添加数据库`**。选择**本地数据库管理系统**并点击**创建本地图**。

配置你的数据库：

+   **名称**：输入一个名称（例如，`neo4j`）。

+   **密码**：设置一个密码（例如，`ilovemovies`）。请记住这个密码以备后用。

点击**创建**以初始化数据库。

接下来，让我们转到我们的 LLM。运行这个笔记本的首选方式是使用 Ollama。**Ollama**是一个本地托管的 LLM 解决方案，它允许你轻松地在你的笔记本电脑上下载和设置 LLMs。它支持许多开源 LLMs，包括 Meta 的 Llama 和 Google 的 Gemma。我更喜欢这一步，因为运行本地 LLM 是免费的（不包括笔记本电脑的退化/能源成本），是私有的，而且更有趣。

要下载 Ollama，请访问[Ollama 的官方网站](https://ollama.ai/)，并下载适用于你操作系统的安装程序。安装后打开**Ollama**应用程序。

打开终端并使用以下命令列出可用的模型：

```py
ollama list
```

安装并运行一个模型。我们将使用`qwen2.5-coder:latest`，这是一个在代码任务上微调的 70 亿参数语言模型。

```py
ollama run qwen2.5-coder:latest
```

验证安装：

```py
ollama list
```

你现在应该看到：

```py
qwen2.5-coder:latest
```

另一个免费替代方案是 Google 的 Gemini，它每天允许我们运行 1500 个请求。实际上，这个解决方案比之前的方案表现更好，因为我们使用了一个更大、更强大的模型。然而，你可能遇到限制，这取决于你每天执行脚本的次数。

要获取 Gemini 的免费 API 密钥，请访问[网站](https://www.googleadservices.com/pagead/aclk?sa=L&ai=DChcSEwiL4OC_neSJAxV-cEcBHSPmEjUYABAAGgJxdQ&co=1&ase=2&gclid=CjwKCAiAxea5BhBeEiwAh4t5K-5Er62K62POougv5RZFpAglDFSVg43SrYLQM6MWWPP9LuJpTrnjTRoCNo4QAvD_BwE&ei=SlU6Z8KoOdWt5NoP0oio6QY&ohost=www.google.com&cid=CAESVuD2RgfXSVKvkdgIqHdVxFkchLNjCfya9TRqTM6SsW3mXjsq4CFoeiUD5rFUM47GMTu1RN9W0JE9DzrlzBDI75iT7oDTASAPGQU8SpT5_Z6M101LwjzM&sig=AOD64_3PJYSJ7hFfGD_flW0QfFen0Mypnw&q&sqi=2&nis=4&adurl&ved=2ahUKEwjC9dq_neSJAxXVFlkFHVIEKm0Q0Qx6BAgLEAE)并点击“获取 API 密钥”。然后按照说明复制生成的 API 密钥。我们稍后会使用它。

### 从零开始构建图形构建器

让我们从导入项目所需的几个库开始：

```py
# Type hints
from typing import Any, Dict, List, Tuple

# Standard library
import ast
import logging
import re
import warnings

# Third-party packages - Data manipulation
import pandas as pd
from tqdm import tqdm

# Third-party packages - Environment &amp; Database
from dotenv import load_dotenv
from neo4j import GraphDatabase

# Third-party packages - Error handling &amp; Retry logic
from tenacity import retry, stop_after_attempt, wait_exponential

# Langchain - Core
from langchain.chains import GraphCypherQAChain
from langchain.prompts import PromptTemplate
from langchain_core.documents import Document

# Langchain - Models &amp; Connectors
from langchain_google_genai import ChatGoogleGenerativeAI, GoogleGenerativeAI
from langchain_ollama.llms import OllamaLLM

# Langchain - Graph &amp; Experimental
from langchain_community.graphs import Neo4jGraph
from langchain_experimental.graph_transformers import LLMGraphTransformer

# Suppress warnings
warnings.filterwarnings('ignore')

# Load environment variables
load_dotenv()
```

正如您所看到的，LangChain 在代码组织方面做得不好，导致有很多行导入。让我们分解一下我们正在导入的库：

1.  **`os` 和 `dotenv`**：帮助我们管理环境变量（如数据库凭证）。

1.  **`pandas`**：用于处理和加工电影数据集。

1.  **`neo4j`**：这个库将 Python 连接到 Neo4j 图形数据库。

1.  **`langchain`**：提供用于处理语言模型（LLMs）和图的工具。

1.  **`tqdm`**：为打印语句添加了漂亮的 UI。我们将使用它来在循环中显示进度条，以便我们知道还剩下多少处理工作。

1.  **`warnings`**：抑制不必要的警告，以获得更干净的输出。

我们加载了电影数据集，其中包含来自世界各地的 34,886 部电影的信息。该数据集在[Kaggle](https://www.kaggle.com/datasets/jrobischon/wikipedia-movie-plots)上公开发布([许可证：CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/))。然而，如果您克隆了我的 GitHub 仓库，数据集将已经存在于数据文件夹中：

```py
movies = pd.read_csv('data/wiki_movies.csv') # adjust the path if you manually downloaded the dataset
movies.head()
```

在这里，我们可以看到以下功能：

+   *发行年份：* 电影发行年份

+   *标题：* 电影标题

+   _ 起源/种族：电影的起源（即美国、宝莱坞、泰米尔等）_

+   *导演：* 导演

+   *剧情：* 主要演员和女演员

+   *类型：* 电影类型

+   *维基页面：* 从中抓取剧情描述的维基百科页面的 URL

+   *剧情：* 电影剧情的长篇描述

通过查看这些特征，我们可以迅速提出我们希望在 KG 中看到的某些标签和关系。由于这是一个电影数据集，电影将是其中之一。此外，我们可能对查询特定演员和导演感兴趣。因此，我们为节点结束于三个标签：电影、演员和导演。当然，我们可以包括更多的标签。然而，为了简化，我们在这里停止。

为了简化起见，让我们稍微清理一下这个数据集，并提取前 1000 行：

```py
def clean_data(df: pd.DataFrame) -> pd.DataFrame:
    """Clean and preprocess DataFrame.

    Args:
        data: Input DataFrame

    Returns:
        Cleaned DataFrame
    """
    df.drop(["Wiki Page"], axis=1, inplace=True)

    # Drop duplicates
    df = df.drop_duplicates(subset='Title', keep='first')

    # Get object columns
    col_obj = df.select_dtypes(include=["object"]).columns

    # Clean string columns
    for col in col_obj:
        # Strip whitespace
        df[col] = df[col].str.strip()

        # Replace unknown/empty values
        df[col] = df[col].apply(
            lambda x: None if pd.isna(x) or x.lower() in ["", "unknown"] 
            else x.capitalize()
        )

    # Drop rows with any null values
    df = df.dropna(how="any", axis=0)

    return df

movies = clean_data(movies).head(1000)
movies.head()
```

在这里，我们正在删除包含维基百科页面链接的`Wiki Page`列。但是，请随意保留它，因为这可以是`Movie`节点的一个属性。接下来，我们通过标题删除所有重复项，并清理所有*字符串*（`object`）列。最后，我们只保留前 1000 部电影。

由于我们的知识图谱将托管在 Neo4j 上，让我们设置一个辅助类来建立连接并提供有用的方法：

```py
class Neo4jConnection:
    def __init__(self, uri, user, password):
        self.driver = GraphDatabase.driver(uri, auth=(user, password))

    def close(self):
        self.driver.close()
        print("Connection closed")

    def reset_database(self):
        with self.driver.session() as session:
            session.run("MATCH (n) DETACH DELETE n")
            print("Database resetted successfully!")

    def execute_query(self, query, parameters=None):
        with self.driver.session() as session:
            result = session.run(query, parameters or {})
            return [record for record in result]
```

在初始化（`__init__`）中，我们使用数据库 URL（`uri`）、用户名和密码设置与 Neo4j 数据库的连接。我们将在初始化类时传递这些变量。

方法**`close`**终止与数据库的连接。

**`reset_database`** 使用 Cypher 命令`MATCH (n) DETACH DELETE n`删除数据库中的所有节点和关系。

**`execute_query`** 执行给定的查询（如添加电影或检索关系）并返回结果。

接下来，让我们使用辅助类连接到数据库：

```py
uri = "bolt://localhost:7687"
user = "neo4j"
password = "your_password_here"
conn = Neo4jConnection(uri, user, password)
conn.reset_database()
```

默认情况下，`uri`和`user`将与上面提供的匹配。至于`password`，这将是你在创建数据库时定义的密码。此外，让我们**`reset_database`**以确保我们从一张干净的桌面上开始，通过删除任何现有数据。

如果你在数据库中遇到任何与 APOC 未安装相关的错误，请转到 Neo4j -> 点击数据库 -> 插件 -> 安装 APOC：

![Neo4j Desktop - 图像由作者提供](img/7c63871aa5f7a9e4bd4171af713474f9.png)

Neo4j Desktop – 图像由作者提供

我们现在需要将数据集中的每部电影转换成我们图中的一个节点。在本节中，我们将手动完成，而在下一节中，我们将利用 LLM 为我们完成这项工作。

```py
def parse_number(value: Any, target_type: type) -> Optional[float]:
    """Parse string to number with proper error handling."""
    if pd.isna(value):
        return None
    try:
        cleaned = str(value).strip().replace(',', '')
        return target_type(cleaned)
    except (ValueError, TypeError):
        return None

def clean_text(text: str) -> str:
    """Clean and normalize text fields."""
    if pd.isna(text):
        return ""
    return str(text).strip().title()
```

让我们创建两个简短的功能 – **`parse_number`和`clean_text`** – 将数据转换为数值列的数字，并正确格式化文本列。如果转换失败（例如，如果值是空的），它们将返回数值列的`None`，对于对象列返回空字符串。

接下来，让我们创建一个迭代加载数据到我们的知识图谱中：

```py
def load_movies_to_neo4j(movies_df: pd.DataFrame, connection: GraphDatabase) -> None:
    """Load movie data into Neo4j with progress tracking and error handling."""

    logger = logging.getLogger(__name__)
    logger.setLevel(logging.INFO)

    # Query templates
    MOVIE_QUERY = """
        MERGE (movie:Movie {title: $title})
        SET movie.year = $year,
            movie.origin = $origin,
            movie.genre = $genre,
            movie.plot = $plot
    """

    DIRECTOR_QUERY = """
        MATCH (movie:Movie {title: $title})
        MERGE (director:Director {name: $name})
        MERGE (director)-[:DIRECTED]->(movie)
    """

    ACTOR_QUERY = """
        MATCH (movie:Movie {title: $title})
        MERGE (actor:Actor {name: $name})
        MERGE (actor)-[:ACTED_IN]->(movie)
    """

    # Process each movie
    for _, row in tqdm(movies_df.iterrows(), total=len(movies_df), desc="Loading movies"):
        try:
            # Prepare movie parameters
            movie_params = {
                "title": clean_text(row["Title"]),
                "year": parse_number(row["Release Year"], int),
                "origin": clean_text(row["Origin/Ethnicity"]),
                "genre": clean_text(row["Genre"]),
                "plot": str(row["Plot"]).strip()
            }

            # Create movie node
            connection.execute_query(MOVIE_QUERY, parameters=movie_params)

            # Process directors
            for director in str(row["Director"]).split(" and "):
                director_params = {
                    "name": clean_text(director),
                    "title": movie_params["title"]
                }
                connection.execute_query(DIRECTOR_QUERY, parameters=director_params)

            # Process cast
            if pd.notna(row["Cast"]):
                for actor in row["Cast"].split(","):
                    actor_params = {
                        "name": clean_text(actor),
                        "title": movie_params["title"]
                    }
                    connection.execute_query(ACTOR_QUERY, parameters=actor_params)

        except Exception as e:
            logger.error(f"Error loading {row['Title']}: {str(e)}")
            continue

    logger.info("Finished loading movies to Neo4j")
```

了解上述 Cypher 查询的两个重要关键字是`MERGE`和`SET`。

**`MERGE`** 确保节点或关系存在；如果不存在，则创建它。因此，它结合了`MATCH`和`CREATE`子句，其中`MATCH`允许我们在图中搜索特定结构，而`CREATE`用于创建节点和关系。因此，`MERGE`首先检查我们正在创建的节点/边是否存在，如果不存在，则创建它。

在上面的函数中，我们使用`MERGE`为每部电影、导演和演员创建一个节点。特别是，由于我们有演员的特征（Star1、Star2、Star3 和 Star4），我们为每个列创建一个演员节点。

接下来，我们创建两个关系：一个从导演到电影（`DIRECTED`），一个从演员到电影（`ACTED_IN`）。

**`SET`**用于更新节点或边的属性。在这种情况下，我们为电影节点提供了年份、评分、类型、时长和概述；以及导演和演员的名称属性。

此外，请注意我们使用特殊符号`$`来定义一个参数。

接下来，让我们调用函数并加载所有电影：

```py
load_movies_to_neo4j(movies, conn)
```

加载所有 1000 部电影大约需要一分钟。

一旦执行完成，让我们运行一个 Cypher 查询来检查电影是否正确上传：

```py
query = """
MATCH (m:Movie)-[:ACTED_IN]-(a:Actor)
RETURN m.title, a.name
LIMIT 10;
"""
results = conn.execute_query(query)
for record in results:
    print(record)
```

这个查询现在应该看起来很熟悉。我们使用**`MATCH`**在图中找到模式。

+   `(m:Movie)`: 匹配标签为 "Movie" 的节点。

+   `[:ACTED_IN]`: 匹配类型为 "ACTED_IN" 的关系。

+   `(a:Actor)`: 匹配标签为 "Actor" 的节点。

此外，我们还使用了**`RETURN`**来指定要显示的内容——在这种情况下，是电影标题和演员名字，以及**`LIMIT`**来限制结果只显示前 10 个匹配项。

你应该得到一个类似这样的输出：

```py
[<Record m.title='Daniel Boone' a.name='William Craven'>,
 <Record m.title='Daniel Boone' a.name='Florence Lawrence'>,
 <Record m.title='Laughing Gas' a.name='Bertha Regustus'>,
 <Record m.title='Laughing Gas' a.name='Edward Boulden'>,
 <Record m.title="A Drunkard'S Reformation" a.name='Arthur V. Johnson'>,
 <Record m.title='The Adventures Of Dollie' a.name='Arthur V. Johnson'>,
 <Record m.title='A Calamitous Elopement' a.name='Linda Arvidson'>,
 <Record m.title='The Adventures Of Dollie' a.name='Linda Arvidson'>,
 <Record m.title='The Black Viper' a.name='D. W. Griffith'>,
 <Record m.title='A Calamitous Elopement' a.name='Harry Solter'>]
```

好的，这个代表电影和演员的 10 条记录列表确认了电影已经上传到 KG 中。

接下来，让我们看看实际的图。切换到 Neo4j Desktop，选择你为这个练习创建的电影数据库，并使用 Neo4j Browser 打开。这将打开一个新标签页，你可以在其中运行 Cypher 查询。然后，运行以下查询：

```py
MATCH p=(m:Movie)-[r]-(n)
RETURN p
LIMIT 100;
```

你现在应该能看到类似这样的内容：

![手动知识图谱 - 作者图片](img/986a2c45ae776a8176307464f0859984.png)

手动知识图谱 - 作者图片

非常酷，对吧？

然而，这确实需要一些时间来探索数据集，做一些清理，并手动编写 Cypher 查询。但是，看在 Chat GPT 时代的份上，当然，我们不需要再这样做，除非你想这么做。多种方法展示了自动化此过程的几种方式。在下一节中，我们将创建一个利用 LLM 的基本方法。

### 创建自定义 LLM 来自动化数据上传

在本节中，我们创建了一个自定义流程，其中 LLM 自动根据数据集生成节点定义、关系和 Cypher 查询。这种方法也可以应用于其他 Dataframes，并自动识别模式。然而，请考虑它可能无法与现代解决方案（如 LangChain 的 LLMGraphTransformer）相匹配，我们将在下一节中介绍。相反，使用本节来了解一个可能的“从头开始”的工作流程，发挥创意，并稍后设计你自己的`Graph-Builder`。确实，如果当前**SOTA**（*State-Of-The-Art*）方法有一个主要限制，那就是对数据性质和模式的敏感性非常高。因此，能够跳出思维定势至关重要，无论是从头设计你的 Graph-RAG 框架，还是能够将现有的 SOTA Graph-RAG 适应你的需求。

现在，让我们开始，设置我们将用于此练习的 LLM。你可以使用 LangChain 支持的任何 LLM 来完成这个练习，只要它足够强大，能够匹配良好的性能。

两种免费方法：Gemini，使用他们的`Gemini Flash`模型每天免费 1500 次请求，以及`Ollama`，它允许您轻松地在笔记本电脑上下载开源模型并设置一个 API，您可以使用 LangChain 轻松调用它。我测试了 Gemini 和自定义 Ollama 模型，尽管 Gemini 保证了优越的性能，但我强烈建议您为了学习目的选择 Ollama，因为与“您自己的”LLM 玩耍只是更酷。

在 Ollama 示例中，我们将使用`qwen2.5-coder 7B`，这是针对代码特定任务进行微调的，在代码生成、推理和修复方面表现出色。根据您的内存可用性和笔记本电脑性能，您可以下载 14B 或 32B 版本，这将保证更高的性能。

让我们初始化模型：

```py
# llm = GoogleGenerativeAI(model="gemini-1.5-flash", google_api_key=api_key) # if you are using Google API
llm = OllamaLLM(model="qwen2.5-coder:latest")
```

如果您选择 Gemini 作为解决方案，取消注释第一行代码，并注释第二行。此外，如果您选择 Gemini，请记住提供 API 密钥。

让我们先提取数据集的结构并定义节点及其属性：

```py
node_structure = "n".join([
    f"{col}: {', '.join(map(str, movies[col].unique()[:3]))}..." 
    for col in movies.columns
])
print(node_structure)
```

对于数据集中的每一列（例如，`Genre`，`Director`），我们显示一些样本值。这使 LLM 了解数据格式以及每列的典型值。

```py
Release Year: 1907, 1908, 1909...
Title: Daniel boone, Laughing gas, The adventures of dollie...
Origin/Ethnicity: American...
Director: Wallace mccutcheon and ediwin s. porter, Edwin stanton porter, D. w. griffith...
Cast: William craven, florence lawrence, Bertha regustus, edward boulden, Arthur v. johnson, linda arvidson...
Genre: Biographical, Comedy, Drama...
Plot: Boone's daughter befriends an indian maiden as boone and his companion start out on a hunting expedition. while he is away, boone's cabin is attacked by the indians, who set it on fire and abduct boone's daughter. boone returns, swears vengeance, then heads out on the trail to the indian camp. his daughter escapes but is chased. the indians encounter boone, which sets off a huge fight on the edge of a cliff. a burning arrow gets shot into the indian camp. boone gets tied to the stake and tortured. the burning arrow sets the indian camp on fire, causing panic. boone is rescued by his horse, and boone has a knife fight in which he kills the indian chief.[2], The plot is that of a black woman going to the dentist for a toothache and being given laughing gas. on her way walking home, and in other situations, she can't stop laughing, and everyone she meets "catches" the laughter from her, including a vendor and police officers., On a beautiful summer day a father and mother take their daughter dollie on an outing to the river. the mother refuses to buy a gypsy's wares. the gypsy tries to rob the mother, but the father drives him off. the gypsy returns to the camp and devises a plan. they return and kidnap dollie while her parents are distracted. a rescue crew is organized, but the gypsy takes dollie to his camp. they gag dollie and hide her in a barrel before the rescue party gets to the camp. once they leave the gypsies and escapes in their wagon. as the wagon crosses the river, the barrel falls into the water. still sealed in the barrel, dollie is swept downstream in dangerous currents. a boy who is fishing in the river finds the barrel, and dollie is reunited safely with her parents...
```

**生成节点**接下来，我们使用 LL**M 提示模板**来指导模型如何提取节点及其属性。让我们先看看整个代码的样子：

```py
# Setup logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def validate_node_definition(node_def: Dict) -> bool:
    """Validate node definition structure"""
    if not isinstance(node_def, dict):
        return False
    return all(
        isinstance(v, dict) and all(isinstance(k, str) for k in v.keys())
        for v in node_def.values()
    )

@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=4, max=10))
def get_node_definitions(chain, structure: str, example: Dict) -> Dict[str, Dict[str, str]]:
    """Get node definitions with retry logic"""
    try:
        # Get response from LLM
        response = chain.invoke({"structure": structure, "example": example})

        # Parse response
        node_defs = ast.literal_eval(response)

        # Validate structure
        if not validate_node_definition(node_defs):
            raise ValueError("Invalid node definition structure")

        return node_defs

    except (ValueError, SyntaxError) as e:
        logger.error(f"Error parsing node definitions: {e}")
        raise

# Updated node definition template
node_example = {
    "NodeLabel1": {"property1": "row['property1']", "property2": "row['property2']"},
    "NodeLabel2": {"property1": "row['property1']", "property2": "row['property2']"},
    "NodeLabel3": {"property1": "row['property1']", "property2": "row['property2']"},
}

define_nodes_prompt = PromptTemplate(
    input_variables=["example", "structure"],
    template=("""
        Analyze the dataset structure below and extract the entity labels for nodes and their properties.n
        The node properties should be based on the dataset columns and their values.n
        Return the result as a dictionary where the keys are the node labels and the values are the node properties.nn
        Example: {example}nn

        Dataset Structure:n{structure}nn

        Make sure to include all the possible node labels and their properties.n
        If a property can be its own node, include it as a separate node label.n
        Please do not report triple backticks to identify a code block, just return the list of tuples.n
        Return only the dictionary containing node labels and properties, and don't include any other text or quotation.

        """
    ),
)

# Execute with error handling
try:
    node_chain = define_nodes_prompt | llm

    node_definitions = get_node_definitions(node_chain, structure=node_structure, example=node_example)
    logger.info(f"Node Definitions: {node_definitions}")
except Exception as e:
    logger.error(f"Failed to get node definitions: {e}")
    raise
```

在这里，我们首先使用`logging`库设置日志，这是一个 Python 模块，用于在执行过程中跟踪事件（如错误或状态更新）：

```py
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
```

我们使用**`basicConfig`**来配置日志以显示级别为`INFO`或更高的消息，并初始化**`logger`**实例，我们将在整个代码中用它来记录消息。

这一步其实不是必需的，您可以将其替换为简单的打印语句。然而，这是一个好的工程实践。

接下来，我们创建一个函数来验证 LLM 生成的节点：

```py
def validate_node_definition(node_def: Dict) -> bool:
    """Validate node definition structure"""
    if not isinstance(node_def, dict):
        return False
    return all(
        isinstance(v, dict) and all(isinstance(k, str) for k in v.keys())
        for v in node_def.values()
    )
```

函数的输入是一个字典，其中键是节点标签（例如，`Movie`），值是属性字典（例如，`title`，`year`）。

首先，该函数检查`node_def`是否为字典，并验证字典中的每个值也是字典，并且这些字典中的所有键都是字符串。然后，如果结构有效，它返回**`True`**。

接下来，我们创建一个函数来调用 LLM 链并实际生成节点：

```py
@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=4, max=10))
def get_node_definitions(chain, structure: str, example: Dict) -> Dict[str, Dict[str, str]]:
    """Get node definitions with retry logic"""
    try:
        # Get response from LLM
        response = chain.invoke({"structure": structure, "example": example})

        # Parse response
        node_defs = ast.literal_eval(response)

        # Validate structure
        if not validate_node_definition(node_defs):
            raise ValueError("Invalid node definition structure")

        return node_defs
```

如果您不熟悉装饰器，您可能会想知道`@retry(...)`的作用。将其视为围绕实际`get_node_definitions`函数的包装函数。在这种情况下，我们调用`retry`装饰器，该装饰器会在发生错误时自动重试函数。

+   **`stop_after_attempt(3)`**：重试最多 3 次。

+   **`wait_exponential`**：在重试之间添加递增的延迟（例如，4s，8s，16s）。

我们函数的输入是：

+   **`chain`**：LangChain 流程（提示 + LLM）。我们将在后面定义链。

+   **`structure`**：数据集结构（列和样本值）。

+   **`example`**：一个示例节点定义，以指导 LLM。

接下来，**`chain.invoke`** 将 `structure` 和 `example` 发送到 LLM 并以字符串形式接收响应。**`ast.literal_eval`** 将字符串响应转换为 Python 字典。

我们使用 `validate_node_definition` 检查解析的字典是否为正确的格式，如果结构无效，则引发 `ValueError`。

```py
except (ValueError, SyntaxError) as e:
    logger.error(f"Error parsing node definitions: {e}")
    raise
```

如果响应无法解析或验证，错误将被记录，并且函数将引发异常。

接下来，让我们向 LLM 提供一个提示模板以指导节点生成任务：

```py
define_nodes_prompt = PromptTemplate(
    input_variables=["example", "structure"],
    template=("""
        Analyze the dataset structure below and extract the entity labels for nodes and their properties.n
        The node properties should be based on the dataset columns and their values.n
        Return the result as a dictionary where the keys are the node labels and the values are the node properties.nn
        Example: {example}nn
        Dataset Structure:n{structure}nn
        Make sure to include all the possible node labels and their properties.n
        If a property can be its own node, include it as a separate node label.n
        Please do not report triple backticks to identify a code block, just return the list of tuples.n
        Return only the dictionary containing node labels and properties, and don't include any other text or quotation.
    """),
)
```

注意，我们提供了本节开头定义的节点结构以及如何生成节点字典的示例：

```py
node_example = {
    "NodeLabel1": {"property1": "row['property1']", "property2": "row['property2']"},
    "NodeLabel2": {"property1": "row['property1']", "property2": "row['property2']"},
    "NodeLabel3": {"property1": "row['property1']", "property2": "row['property2']"},
}
```

在示例中，键是节点标签（例如，`Movie`，`Director`），值是映射到数据集列的属性字典（例如，`row['property1']`）。

接下来，让我们执行链：

```py
try:
    node_chain = define_nodes_prompt | llm
    node_definitions = get_node_definitions(node_chain, structure=node_structure, example=node_example)
    logger.info(f"Node Definitions: {node_definitions}")
except Exception as e:
    logger.error(f"Failed to get node definitions: {e}")
    raise
```

在 LangChain 中，我们使用结构 `prompt | llm | ...` 创建链，该结构将提示模板与 LLM 结合，形成一个流程。我们使用 **`get_node_definitions`** 来获取和验证节点定义。

如果过程失败，错误将被记录，并且程序将引发异常。

如果过程成功，它将生成类似的内容：

```py
INFO:__main__:Node Definitions: {'Movie': {'Release Year': "row['Release Year']", 'Title': "row['Title']"}, 'Director': {'Name': "row['Director']"}, 'Cast': {'Actor': "row['Cast']"}, 'Genre': {'Type': "row['Genre']"}, 'Plot': {'Description': "row['Plot']"}}
```

**生成关系**：一旦定义了节点，我们确定它们之间的关系。再次让我们先看看整个代码的样子：

```py
class RelationshipIdentifier:
    """Identifies relationships between nodes in a graph database."""

    RELATIONSHIP_EXAMPLE = [
        ("NodeLabel1", "RelationshipLabel", "NodeLabel2"),
        ("NodeLabel1", "RelationshipLabel", "NodeLabel3"),
        ("NodeLabel2", "RelationshipLabel", "NodeLabel3"),
    ]

    PROMPT_TEMPLATE = PromptTemplate(
    input_variables=["structure", "node_definitions", "example"],
    template="""
        Consider the following Dataset Structure:n{structure}nn

        Consider the following Node Definitions:n{node_definitions}nn

        Based on the dataset structure and node definitions, identify relationships (edges) between nodes.n
        Return the relationships as a list of triples where each triple contains the start node label, relationship label, and end node label, and each triple is a tuple.n
        Please return only the list of tuples. Please do not report triple backticks to identify a code block, just return the list of tuples.nn

        Example:n{example}
        """
)

    def __init__(self, llm: Any, logger: logging.Logger = None):
        self.llm = llm
        self.logger = logger or logging.getLogger(__name__)
        self.chain = self.PROMPT_TEMPLATE | self.llm

    def validate_relationships(self, relationships: List[Tuple]) -> bool:
        """Validate relationship structure."""
        return all(
            isinstance(rel, tuple) and 
            len(rel) == 3 and 
            all(isinstance(x, str) for x in rel)
            for rel in relationships
        )

    @retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=4, max=10))
    def identify_relationships(self, structure: str, node_definitions: Dict) -> List[Tuple]:
        """Identify relationships with retry logic."""
        try:
            response = self.chain.invoke({
                "structure": structure, 
                "node_definitions": str(node_definitions), 
                "example": str(self.RELATIONSHIP_EXAMPLE)
            })

            relationships = ast.literal_eval(response)

            if not self.validate_relationships(relationships):
                raise ValueError("Invalid relationship structure")

            self.logger.info(f"Identified {len(relationships)} relationships")
            return relationships

        except Exception as e:
            self.logger.error(f"Error identifying relationships: {e}")
            raise

    def get_relationship_types(self) -> List[str]:
        """Extract unique relationship types."""
        return list(set(rel[1] for rel in self.identify_relationships()))

# Usage
identifier = RelationshipIdentifier(llm=llm)
relationships = identifier.identify_relationships(node_structure, node_definitions)
print("Relationships:", relationships)
```

由于此代码需要一些额外的操作来生成节点，我们将代码组织在一个类中 - `RelationshipIdentifier` – 以封装关系提取、验证和记录的所有逻辑。

我们使用类似的逻辑，因此我们提供了一个关系示例：

```py
RELATIONSHIP_EXAMPLE = [
    ("NodeLabel1", "RelationshipLabel", "NodeLabel2"),
    ("NodeLabel1", "RelationshipLabel", "NodeLabel3"),
    ("NodeLabel2", "RelationshipLabel", "NodeLabel3"),
]
```

在这里，每个关系都是一个包含以下内容的元组：

+   **起始节点标签**：源节点的标签（例如，`Movie`）。

+   **关系标签**：连接类型（例如，`DIRECTED_BY`）。

+   **结束节点标签**：目标节点的标签（例如，`Director`）。

接下来，我们定义实际的提示模板：

```py
PROMPT_TEMPLATE = PromptTemplate(
    input_variables=["structure", "node_definitions", "example"],
    template="""
        Consider the following Dataset Structure:n{structure}nn

        Consider the following Node Definitions:n{node_definitions}nn

        Based on the dataset structure and node definitions, identify relationships (edges) between nodes.n
        Return the relationships as a list of triples where each triple contains the start node label, relationship label, and end node label, and each triple is a tuple.n
        Please return only the list of tuples. Please do not report triple backticks to identify a code block, just return the list of tuples.nn

        Example:n{example}
        """
)
```

在这种情况下，我们有三个输入变量：

+   **`structure`**：数据集结构，列出列和样本值。我们在本节开头定义了它。

+   **`node_definitions`**：节点标签及其属性的字典。这些是上一节中 LLM 生成的节点。

+   **`example`**：以元组格式表示的示例关系。

接下来，我们使用三个属性初始化类：

```py
def __init__(self, llm: Any, logger: logging.Logger = None):
    self.llm = llm
    self.logger = logger or logging.getLogger(__name__)
    self.chain = self.PROMPT_TEMPLATE | self.llm
```

+   **`llm`**：处理提示的语言模型（例如，GPT-3.5 Turbo）。

+   **`logger`**：可选；记录进度和错误（如果未提供，则默认为标准记录器）。

+   **`self.chain`**：将提示模板与 LLM 结合以创建可重用的流程。

同样地，我们创建一个方法来验证生成的关联关系：

```py
def validate_relationships(self, relationships: List[Tuple]) -> bool:
    """Validate relationship structure."""
    return all(
        isinstance(rel, tuple) and 
        len(rel) == 3 and 
        all(isinstance(x, str) for x in rel)
        for rel in relationships
    )
```

该方法检查每个项目是否为元组，如果每个元组恰好包含三个元素，并且所有元素都是字符串（例如，节点标签或关系类型）。最后，如果满足条件，则返回 `TRUE`，否则返回 `FALSE`。

接下来，我们创建一个方法来调用链并生成关系：

```py
@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=4, max=10))
def identify_relationships(self, structure: str, node_definitions: Dict) -> List[Tuple]:
    """Identify relationships with retry logic."""
    try:
        response = self.chain.invoke({
            "structure": structure, 
            "node_definitions": str(node_definitions), 
            "example": str(self.RELATIONSHIP_EXAMPLE)
        })

        relationships = ast.literal_eval(response)

        if not self.validate_relationships(relationships):
            raise ValueError("Invalid relationship structure")

        self.logger.info(f"Identified {len(relationships)} relationships")
        return relationships
```

我们再次使用重试装饰器在失败的情况下重新尝试 LLM 链，并像我们在节点生成中调用它一样调用链。

此外，我们使用**`ast.literal_eval`**将 LLM 的字符串输出转换为 Python 列表，并使用`validate_relationships`确保输出格式正确。

```py
except Exception as e:
    self.logger.error(f"Error identifying relationships: {e}")
    raise
```

如果方法失败，它记录错误并重试过程，最多 3 次。

最后一个方法返回唯一的关系标签（例如，`DIRECTED_BY`，`ACTED_IN`）：

```py
def get_relationship_types(self) -> List[str]:
    """Extract unique relationship types."""
    return list(set(rel[1] for rel in self.identify_relationships()))
```

它调用`identify_relationships`方法来获取关系列表。然后，它从每个元组中提取第二个元素（关系标签），使用`set`来删除重复项，并将结果转换回列表。

现在，终于到了生成关系的时候了：

```py
identifier = RelationshipIdentifier(llm=llm)
relationships = identifier.identify_relationships(node_structure, node_definitions)
print("Relationships:", relationships)
```

如果 LLM 在 3 次尝试内成功，它将返回一个类似以下格式的关系的列表：

```py
INFO:__main__:Identified 4 relationships
Relationships: [('Movie', 'Directed By', 'Director'), ('Movie', 'Starring', 'Cast'), ('Movie', 'Has Genre', 'Genre'), ('Movie', 'Contains Plot', 'Plot')]
```

**生成 Cypher 查询**：在定义了节点和关系后，我们创建 Cypher 查询将它们加载到 Neo4j 中。该过程遵循与节点生成和关系生成类似的逻辑。然而，我们定义了更多步骤进行验证，因为生成的输出将被用于将数据加载到我们的 KG 中。因此，我们需要最大化成功的机会。让我们首先看一下整个代码：

```py
class CypherQueryBuilder:
    """Builds Cypher queries for Neo4j graph database."""

    INPUT_EXAMPLE = """
    NodeLabel1: value1, value2
    NodeLabel2: value1, value2
    """

    EXAMPLE_CYPHER = example_cypher = """
    CREATE (n1:NodeLabel1 {property1: "row['property1']", property2: "row['property2']"})
    CREATE (n2:NodeLabel2 {property1: "row['property1']", property2: "row['property2']"})
    CREATE (n1)-[:RelationshipLabel]->(n2);
    """

    PROMPT_TEMPLATE = PromptTemplate(
    input_variables=["structure", "node_definitions", "relationships", "example"],
    template="""
        Consider the following Node Definitions:n{node_definitions}nn
        Consider the following Relationships:n{relationships}nn
        Generate Cypher queries to create nodes and relationships using the node definitions and relationships below. Remember to replace the placeholder values with actual data from the dataset.n
        Include all the properties in the Node Definitions for each node as defined and create relationships.n
        Return a single string with each query separated by a semicolon.n
        Don't include any other text or quotation marks in the response.n
        Please return only the string containing Cypher queries. Please do not report triple backticks to identify a code block.nn

        Example Input:n{input}nn

        Example Output Cypher query:n{cypher}
    """
)

    def __init__(self, llm: Any, logger: logging.Logger = None):
        self.llm = llm
        self.logger = logger or logging.getLogger(__name__)
        # self.chain = LLMChain(llm=llm, prompt=self.PROMPT_TEMPLATE)
        self.chain = self.PROMPT_TEMPLATE | self.llm

    def validate_cypher_query(self, query: str) -> bool:
        """Validate Cypher query syntax using LLM and regex patterns."""

        VALIDATION_PROMPT = PromptTemplate(
            input_variables=["query"],
            template="""
            Validate this Cypher query and return TRUE or FALSE:

            Query: {query}

            Rules to check:
            1\. Valid CREATE statements
            2\. Proper property formatting
            3\. Valid relationship syntax
            4\. No missing parentheses
            5\. Valid property names
            6\. Valid relationship types

            Return only TRUE if query is valid, FALSE if invalid.
            """
        )

        try:
            # Basic pattern validation
            basic_valid = all(re.search(pattern, query) for pattern in [
                r'CREATE (',  
                r'{.*?}',    
                r')-[:.*?]->'
            ])

            if not basic_valid:
                return False

            # LLM validation
            validation_chain = VALIDATION_PROMPT | self.llm
            result = validation_chain.invoke({"query": query})

            # Parse result
            is_valid = "TRUE" in result.upper()

            if not is_valid:
                self.logger.warning(f"LLM validation failed for query: {query}")

            return is_valid

        except Exception as e:
            self.logger.error(f"Validation error: {e}")
            return False

    def sanitize_query(self, query: str) -> str:
        """Sanitize and format Cypher query."""
        return (query
                .strip()
                .replace('n', ' ')
                .replace('  ', ' ')
                .replace("'row[", "row['")
                .replace("]'", "']"))

    @retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=4, max=10))
    def build_queries(self, node_definitions: Dict, relationships: List) -> str:
        """Build Cypher queries with retry logic."""
        try:
            response = self.chain.invoke({
                "node_definitions": str(node_definitions),
                "relationships": str(relationships),
                "input": self.INPUT_EXAMPLE,
                "cypher": self.EXAMPLE_CYPHER
            })

            # Get response inside triple backticks
            if '```' in response:

                response = response.split('```py')[1]

            # Sanitize response
            queries = self.sanitize_query(response)

            # Validate queries
            if not self.validate_cypher_query(queries):
                raise ValueError("Invalid Cypher query syntax")

            self.logger.info("Successfully generated Cypher queries")
            return queries

        except Exception as e:
            self.logger.error(f"Error building Cypher queries: {e}")
            raise

    def split_queries(self, queries: str) -> List[str]:
        """Split combined queries into individual statements."""
        return [q.strip() for q in queries.split(';') if q.strip()]

# Usage
builder = CypherQueryBuilder(llm=llm)
cypher_queries = builder.build_queries(node_definitions, relationships)
print("Cypher Queries:", cypher_queries)
```

我们提供一个提示模板来帮助 LLM：

```py
PROMPT_TEMPLATE = PromptTemplate(
    input_variables=["structure", "node_definitions", "relationships", "example"],
    template="""
        Consider the following Node Definitions:n{node_definitions}nn
        Consider the following Relationships:n{relationships}nn
        Generate Cypher queries to create nodes and relationships using the node definitions and relationships below. Remember to replace the placeholder values with actual data from the dataset.n
        Include all the properties in the Node Definitions for each node as defined and create relationships.n
        Return a single string with each query separated by a semicolon.n
        Don't include any other text or quotation marks in the response.n
        Please return only the string containing Cypher queries. Please do not report triple backticks to identify a code block.nn

        Example Input:n{input}nn

        Example Output Cypher query:n{cypher}
    """
)
```

现在我们向提示提供四个输入：

+   **`structure`**: 数据集结构上下文。

+   **`node_definitions`**: 生成的节点及其属性。

+   **`relationships`**: 生成的节点之间的边。

+   **`example`**: 格式化参考的示例查询。

```py
def __init__(self, llm: Any, logger: logging.Logger = None):
    self.llm = llm
    self.logger = logger or logging.getLogger(__name__)
    self.chain = self.PROMPT_TEMPLATE | self.llm
```

我们以与关系类相同的方式初始化该类。

接下来，我们定义一个验证方法来检查生成的输出：

```py
def validate_cypher_query(self, query: str) -> bool:
    """Validate Cypher query syntax using LLM and regex patterns."""

    VALIDATION_PROMPT = PromptTemplate(
        input_variables=["query"],
        template="""
        Validate this Cypher query and return TRUE or FALSE:

        Query: {query}

        Rules to check:
        1\. Valid CREATE statements
        2\. Proper property formatting
        3\. Valid relationship syntax
        4\. No missing parentheses
        5\. Valid property names
        6\. Valid relationship types

        Return only TRUE if query is valid, FALSE if invalid.
        """56
    )

    try:
        # Basic pattern validation
        basic_valid = all(re.search(pattern, query) for pattern in [
            r'CREATE (',  
            r'{.*?}',    
            r')-[:.*?]->'
        ])

        if not basic_valid:
            return False

        # LLM validation
        validation_chain = VALIDATION_PROMPT | self.llm
        result = validation_chain.invoke({"query": query})

        # Parse result
        is_valid = "TRUE" in result.upper()

        if not is_valid:
            self.logger.warning(f"LLM validation failed for query: {query}")

        return is_valid

    except Exception as e:
        self.logger.error(f"Validation error: {e}")
        return False
```

此方法执行两个验证步骤。首先是一个基本的正则表达式验证：

```py
basic_valid = all(re.search(pattern, query) for pattern in [
    r'CREATE (',  
    r'{.*?}',    
    r')-[:.*?]->'
])
if not basic_valid:
    return False
```

这确保查询包含必要的 Cypher 语法：

+   **`CREATE`**: 确保节点和关系正在创建。

+   **`{.*?}`**: 确保包含属性。

+   **`-[:.*?]->`**: 确保关系格式正确。

然后，它使用 LLM 进行高级验证：

```py
validation_chain = VALIDATION_PROMPT | self.llm
result = validation_chain.invoke({"query": query})
is_valid = "TRUE" in result.upper()
```

验证在提示中指定，我们要求 LLM 确保我们有：

1.  有效的 CREATE 语句

1.  正确的属性格式化

1.  有效的关联语法

1.  没有缺失的括号

1.  有效的属性名称

1.  有效的关联类型

尽管我们现在应该处于良好的状态，但让我们添加一个方法，进一步清理生成的输出：

```py
def sanitize_query(self, query: str) -> str:
    """Sanitize and format Cypher query."""
    return (query
            .strip()
            .replace('n', ' ')
            .replace('  ', ' ')
            .replace("'row[", "row['")
            .replace("]'", "']"))
```

尤其是我们正在删除不必要的空格以及换行符（`n`），并修复与数据集引用相关的潜在格式问题（例如，`row['property1']`）。

请考虑根据您使用的模型更新此方法。较小的模型可能需要更多的清理。

接下来，我们定义一个查询调用方法：

```py
@retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=4, max=10))
    def build_queries(self, node_definitions: Dict, relationships: List) -> str:
        """Build Cypher queries with retry logic."""
        try:
            response = self.chain.invoke({
                "node_definitions": str(node_definitions),
                "relationships": str(relationships),
                "input": self.INPUT_EXAMPLE,
                "cypher": self.EXAMPLE_CYPHER
            })

            # Get response inside triple backticks
            if '```' in response:

                response = response.split('```py')[1]

            # Sanitize response
            queries = self.sanitize_query(response)

            # Validate queries
            if not self.validate_cypher_query(queries):
                raise ValueError("Invalid Cypher query syntax")

            self.logger.info("Successfully generated Cypher queries")
            return queries

        except Exception as e:
            self.logger.error(f"Error building Cypher queries: {e}")
            raise
```

这种方法与关系构建类中的方法类似，唯一的区别是增加了以下内容：

```py
if '```' in response:

    response = response.split('```py')[1]
```

在这里，语言模型可能提供额外的 Markdown 格式来指定它是一个代码块。如果语言模型的响应中存在此内容，我们只检索三重反引号内的代码。

接下来，我们定义一个方法来将单个 Cypher 查询字符串拆分为单独的语句：

```py
def split_queries(self, queries: str) -> List[str]:
    """Split combined queries into individual statements."""
    return [q.strip() for q in queries.split(';') if q.strip()]
```

例如，这个 Cypher 查询：

```py
CREATE (n1:Movie {title: "Inception"}); CREATE (n2:Director {name: "Nolan"});
```

这将变成这样：

```py
["CREATE (n1:Movie {title: 'Inception'})", "CREATE (n2:Director {name: 'Nolan'})"]
```

这将非常有用，这样我们就可以遍历查询列表。

最后，我们初始化类并生成 Cypher 查询：

```py
builder = CypherQueryBuilder(llm=llm)
cypher_queries = builder.build_queries(node_definitions, relationships)
print("Cypher Queries:", cypher_queries)
```

如果成功，输出将如下所示：

```py
INFO:__main__:Successfully generated Cypher queries
Cypher Queries: CREATE (m:Movie {Release_Year: "row['Release Year']", Title: "row['Title']"}) CREATE (d:Director {Name: "row['Director']"}) CREATE (c:Cast {Actor: "row['Cast']"}) CREATE (g:Genre {Type: "row['Genre']"}) CREATE (p:Plot {Description: "row['Plot']"}) CREATE (m)-[:Directed_By]->(d) CREATE (m)-[:Starring]->(c) CREATE (m)-[:Has_Genre]->(g) CREATE (m)-[:Contains_Plot]->(p)
```

最后，我们遍历数据集并针对每一行执行生成的 Cypher 查询。

```py
logs = ""
total_rows = len(df)

def sanitize_value(value):
    if isinstance(value, str):
        return value.replace('"', '')
    return str(value)

for index, row in tqdm(df.iterrows(), 
                      total=total_rows,
                      desc="Loading data to Neo4j",
                      position=0,
                      leave=True):

    # Replace placeholders with actual values
    cypher_query = cypher_queries
    for column in df.columns:
        cypher_query = cypher_query.replace(
            f"row['{column}']", 
            f'{sanitize_value(row[column])}'
        )

    try:
        # Execute query and update progress
        conn.execute_query(cypher_query)
    except Exception as e:
        logs += f"Error on row {index+1}: {str(e)}n"
```

注意，我们定义了一个空字符串变量 `logs`，我们将使用它来捕获潜在的失败。此外，我们添加了一个用于传递给行输入中每个值的清理函数：

```py
def sanitize_value(value):
    if isinstance(value, str):
        return value.replace('"', '')
    return str(value)
```

这将防止包含双引号的字符串破坏查询语法。

接下来，我们遍历数据集：

```py
for index, row in tqdm(df.iterrows(), 
                      total=total_rows,
                      desc="Loading data to Neo4j",
                      position=0,
                      leave=True):

    # Replace placeholders with actual values
    cypher_query = cypher_queries
    for column in df.columns:
        cypher_query = cypher_query.replace(
            f"row['{column}']", 
            f'{sanitize_value(row[column])}'
        )

    try:
        # Execute query and update progress
        conn.execute_query(cypher_query)
    except Exception as e:
        logs += f"Error on row {index+1}: {str(e)}n"
```

正如我在练习开始时提到的，我们使用 `tqdm` 添加一个看起来很棒的进度条来可视化已处理的行数。我们将 `df.iterrows()` 传递给 `tqdm` 以遍历 DataFrame，提供索引和行数据。**`total=total_rows`** 由 `tqdm` 用于计算进度。我们添加**`desc="Loading data to Neo4j"`** 以提供进度条的标签。最后，**`position=0, leave=True`** 确保进度条在控制台中保持可见。

接下来，我们将像 `row['column_name']` 这样的占位符替换为实际的数据集值，通过在 `sanitize_value` 函数中传递每个值来执行查询。

让我们检查我们的数据集是否已上传。切换到 Neo4j 浏览器，并运行以下 Cypher 查询：

```py
MATCH p=(m:Movie)-[r]-(n)
RETURN p
LIMIT 100;
```

在我的情况下，语言模型生成了以下图谱：

![由作者生成的自定义语言模型知识图谱 - 图片由作者提供](img/3d8cb859af0eff17a7a7b275e341bb25.png)

Custom LLM generated Knowledge Graph – Image by Author

这与手动上传的知识图谱非常相似。对于一个朴素的语言模型来说，这还不错，对吧？尽管这需要相当多的代码，但现在我们可以为多个数据集重用它，更重要的是，我们可以将其作为基础来创建更复杂的语言模型图构建器。

在我们的例子中，我们没有通过提供实体、关系和属性来帮助我们的 LLM。然而，考虑添加它们作为示例，以提高 LLM 的性能。此外，现代方法利用思维链来提出额外的节点和关系，这使得模型按顺序推理输出以进一步改进它。另一种策略是提供行样本，以更好地适应每行提供的值。

在下一个示例中，我们将看到 LangChain 的 Graph-RAG 的现代实现。

### LLMGraphTransformer 与 LangChain

为了使我们的图更智能，我们使用 LangChain 从文本描述中提取实体（电影、演员等）和关系。`LLMGraphTransformer` 被设计成**使用语言模型将基于文本的文档转换为图文档**。

让我们先初始化它：

```py
llm_transformer = LLMGraphTransformer(
    llm=llm,
)
```

提供的 LLM 与我们用于自定义图构建器的是同一个。在这种情况下，我们使用默认参数，以给模型自由实验节点、边和属性。然而，有几个参数值得了解，以可能进一步提高该算法的性能：

+   **`allowed_nodes`** 和 **`allowed_relationships`**：我们尚未指定，因此默认情况下，所有节点和关系类型都是允许的。

+   **`strict_mode=True`**：如果指定了约束，则确保输出中只包含允许的节点和关系。

+   **`node_properties=False`**：禁用节点的属性提取。

+   **`relationship_properties=False`**：禁用关系的属性提取。

+   **`prompt`**：传递一个 `ChatPromptTemplate` 来自定义 LLM 的上下文。这与我们在自定义 LLM 中所做的是类似的。

这个算法的一个缺点是它相当慢，尤其是考虑到我们没有提供节点和关系列表。因此，我们将只使用数据集中可用的 1000 行中的 100 行来加快速度：

```py
df_sample = df.head(100)  # Reduce sample size for faster processing
```

接下来，让我们准备我们的数据集。我们说"`LLMGraphTransformer`被设计成**将基于文本的文档转换为图文档**"，这意味着我们需要将我们的 pandas 数据框转换为文本：

```py
df_sample = movies.head(100)

documents = []
for _, row in tqdm(df_sample.iterrows(), 
                   total=len(df_sample), 
                   desc="Creating documents",
                   position=0, 
                   leave=True):
    try:
        # Format text with proper line breaks
        text = ""

        for col in df.columns:
            text += f"{col}: {row[col]}n"

        documents.append(Document(page_content=text))

    except KeyError as e:
        tqdm.write(f"Missing column: {e}")
    except Exception as e:
        tqdm.write(f"Error processing row: {e}")
```

这将把每一行转换为文本，并将其添加到 LangChain 的 `Document` 对象中，该对象与 LangChain 的 `LLMGraphTransformer` 兼容。

接下来，我们运行 LLM 并开始生成：

```py
graph_documents = await llm_transformer.aconvert_to_graph_documents(documents)
```

注意，在这种情况下，我们使用 `await` 和 `aconvert_to_graph_documents` 而不是 `convert_to_graph_documents` 来异步处理文档，从而在大型应用中实现更快的执行。

接下来，请耐心等待，因为这需要几分钟（约 30 分钟）。一旦转换完成，让我们打印生成的节点和关系：

```py
print(f"Nodes:{graph_documents[0].nodes}")
print(f"Relationships:{graph_documents[0].relationships}")
```

在我的情况下，我得到了以下内容：

```py
Nodes:[Node(id="Boone's cabin", type='Cabin', properties={}), Node(id='Boone', type='Boone', properties={}), Node(id='Indian maiden', type='Person', properties={}), Node(id='Indian chief', type='Chief', properties={}), Node(id='Florence Lawrence', type='Person', properties={}), Node(id='William Craven', type='Person', properties={}), Node(id='Wallace mccutcheon and ediwin s. porter', type='Director', properties={}), Node(id='Burning arrow', type='Arrow', properties={}), Node(id='Boone', type='Person', properties={}), Node(id='Indian camp', type='Camp', properties={}), Node(id='American', type='Ethnicity', properties={}), Node(id="Boone's horse", type='Horse', properties={}), Node(id='None', type='None', properties={}), Node(id='an indian maiden', type='Maiden', properties={}), Node(id='William craven', type='Cast', properties={}), Node(id='florence lawrence', type='Cast', properties={}), Node(id='Swears vengeance', type='Vengeance', properties={}), Node(id='Daniel Boone', type='Person', properties={}), Node(id='Indians', type='Group', properties={}), Node(id='Daniel boone', type='Title', properties={}), Node(id="Daniel Boone's daughter", type='Person', properties={})]
Relationships:[Relationship(source=Node(id='Daniel Boone', type='Person', properties={}), target=Node(id='Daniel boone', type='Title', properties={}), type='TITLE', properties={}), Relationship(source=Node(id='Daniel Boone', type='Person', properties={}), target=Node(id='American', type='Ethnicity', properties={}), type='ORIGIN_ETHNICITY', properties={}), Relationship(source=Node(id='Daniel Boone', type='Person', properties={}), target=Node(id='Wallace mccutcheon and ediwin s. porter', type='Director', properties={}), type='DIRECTED_BY', properties={}), Relationship(source=Node(id='William Craven', type='Person', properties={}), target=Node(id='William craven', type='Cast', properties={}), type='CAST', properties={}), Relationship(source=Node(id='Florence Lawrence', type='Person', properties={}), target=Node(id='florence lawrence', type='Cast', properties={}), type='CAST', properties={}), Relationship(source=Node(id="Daniel Boone's daughter", type='Person', properties={}), target=Node(id='an indian maiden', type='Maiden', properties={}), type='BEFRIENDS', properties={}), Relationship(source=Node(id='Boone', type='Person', properties={}), target=Node(id='Indian camp', type='Camp', properties={}), type='LEADS_OUT_ON_A_HUNTING_EXPEDITION', properties={}), Relationship(source=Node(id='Indians', type='Group', properties={}), target=Node(id="Boone's cabin", type='Cabin', properties={}), type='ATTACKS', properties={}), Relationship(source=Node(id='Indian maiden', type='Person', properties={}), target=Node(id='None', type='None', properties={}), type='ESCAPES', properties={}), Relationship(source=Node(id='Boone', type='Person', properties={}), target=Node(id='Swears vengeance', type='Vengeance', properties={}), type='RETURNS', properties={}), Relationship(source=Node(id='Boone', type='Person', properties={}), target=Node(id='None', type='None', properties={}), type='HEADS_OUT_ON_THE_TRAIL_TO_THE_INDIAN_CAMP', properties={}), Relationship(source=Node(id='Indians', type='Group', properties={}), target=Node(id='Boone', type='Boone', properties={}), type='ENCOUNTERS', properties={}), Relationship(source=Node(id='Indian camp', type='Camp', properties={}), target=Node(id='Burning arrow', type='Arrow', properties={}), type='SET_ON_FIRE', properties={}), Relationship(source=Node(id='Boone', type='Person', properties={}), target=Node(id='None', type='None', properties={}), type='GETS_TIED_TO_THE_STAKE_AND_TOURED', properties={}), Relationship(source=Node(id='Indian camp', type='Camp', properties={}), target=Node(id='Burning arrow', type='Arrow', properties={}), type='SETS_ON_FIRE', properties={}), Relationship(source=Node(id='Indians', type='Group', properties={}), target=Node(id="Boone's horse", type='Horse', properties={}), type='ENCOUNTERS', properties={}), Relationship(source=Node(id='Boone', type='Person', properties={}), target=Node(id='Indian chief', type='Chief', properties={}), type='HAS_KNIFE_FIGHT_IN_WHICH_HE_KILLS_THE_INDIAN_CHIEF', properties={})]
```

接下来，是时候将生成的图文档添加到我们的知识图谱中。我们可以通过利用 Neo4j 的 LangChain 集成来实现这一点：

```py
graph = Neo4jGraph(url=uri, username=user, password=password, enhanced_schema=True)
graph.add_graph_documents(graph_documents)
```

让我们将图连接存储在`graph`变量中，传递与你在应用程序开始时使用的相同 URL、用户名和密码。然后，让我们调用`add_graph_documents`方法将所有图文档添加到我们的数据库中。

一旦过程完成，让我们再次切换到 Neo4j 浏览器，并检查我们新的知识图谱。

如往常一样，运行以下查询以查看知识图谱：

```py
MATCH p=(m:Movie)-[r]-(n)
RETURN p
LIMIT 100;
```

在我的情况下，知识图谱看起来是这样的：

![由`LLMGraphTransformer`生成的知识图谱 - 图像由作者提供](img/672806f7249c947538f6d3d6a8ae4d0b.png)

由**`LLMGraphTransformer`**生成的知识图谱 – 图像由作者提供

嗯，这就是一个知识图谱。

但我们还没有完成。你可能还记得，我们的任务是实际上查询知识图谱以帮助我们找到电影。在这篇文章中，我将提供一个简单的文本到 Cypher 的方法，该方法将利用 LLM 生成 Cypher 查询，运行 Cypher 查询，并使用检索到的信息作为上下文来回答用户查询。然而，请考虑这只是一个简单的方法，我们将在未来的文章中探讨更高级的检索方法。

首先，让我们刷新图的架构，因为我们将会用它来向 LLM 解释我们的知识图谱：

```py
graph.refresh_schema()
```

现在，是时候设置 QA 链了：

```py
# llm = ChatGoogleGenerativeAI(
#     model="gemini-1.5-pro",
#     temperature=0,
#     max_tokens=None,
#     timeout=None,
#     max_retries=2,
#     api_key=api_key
# )

CYPHER_GENERATION_TEMPLATE = """Task:Generate Cypher statement to query a graph database.
Instructions:
Use only the provided relationship types and properties in the schema.
Do not use any other relationship types or properties that are not provided.
Schema:
{schema}
Note: Do not include any explanations or apologies in your responses.
Do not respond to any questions that might ask anything else than for you to construct a Cypher statement.
Do not include any text except the generated Cypher statement.
Return every node as whole, do not return only the properties.

The question is:
{question}"""

CYPHER_GENERATION_PROMPT = PromptTemplate(
    input_variables=["schema", "question"], template=CYPHER_GENERATION_TEMPLATE
)

chain = GraphCypherQAChain.from_llm(
    llm, 
    graph=graph, 
    verbose=True, 
    allow_dangerous_requests=True, 
    return_intermediate_steps=True,
    cypher_prompt=CYPHER_GENERATION_PROMPT
)
```

如果你正在使用 Gemini，请确保通过取消注释顶部的`llm`变量来切换到聊天模型。

在上面的代码中，我们向 LLM 提供了一个提示以帮助它生成，并传递了图变量中的图架构。

最后，让我们向它提出一个问题：

```py
chain.run("Give me an overview of the movie titled David Copperfield.")
```

在我的情况下，输出如下：

```py
Generated Cypher:
MATCH p=(n:Title {id: 'David Copperfield'})-[*1..2]-()
RETURN p
Full Context:
[{'p': [{'id': 'David Copperfield'}, 'TITLE', {'id': 'David Copperfield'}]}, {'p': [{'id': 'David Copperfield'}, 'TITLE', {'id': 'David Copperfield'}, 'CAST_IN', {'id': 'Florence La Badie'}]}, {'p': [{'id': 'David Copperfield'}, 'TITLE', {'id': 'David Copperfield'}, 'RELEASE_YEAR', {'id': '1911'}]}, {'p': [{'id': 'David Copperfield'}, 'TITLE', {'id': 'David Copperfield'}, 'GENRE', {'id': 'Drama'}]}, {'p': [{'id': 'David Copperfield'}, 'TITLE', {'id': 'David Copperfield'}, 'DIRECTED', {'id': 'Theodore Marston'}]}, {'p': [{'id': 'David Copperfield'}, 'TITLE', {'id': 'David Copperfield'}, 'ORIGIN_ETHNICITY', {'id': 'American'}]}, {'p': [{'id': 'David Copperfield'}, 'TITLE', {'id': 'David Copperfield'}, 'CAST_IN', {'id': 'Mignon Anderson'}]}, {'p': [{'id': 'David Copperfield'}, 'TITLE', {'id': 'David Copperfield'}, 'CAST_IN', {'id': 'William Russell'}]}, {'p': [{'id': 'David Copperfield'}, 'TITLE', {'id': 'David Copperfield'}, 'CAST_IN', {'id': 'Marie Eline'}]}]
INFO:httpx:HTTP Request: POST http://127.0.0.1:11434/api/generate "HTTP/1.1 200 OK"

> Finished chain.
'David Copperfield is a 1911 American drama film directed by Theodore Marston. The movie stars David Copperfield, Florence La Badie, Mignon Anderson, William Russell, and Marie Eline in various roles. It provides an overview of the life and adventures of David Copperfield through the eyes of his various companions and experiences.'
```

通过设置`verbose=True`，我们输出中间步骤：生成的 Cypher 查询和提供的上下文。

## 结论

这篇文章介绍了构建知识图谱的现代方法。首先，我们探索了传统方法，并对 Cypher 语言进行了概述，然后创建了一个 Naïve LLM 图构建器来自动化图构建过程，以匹配手动过程期间达到的性能。最后，我们更进一步，介绍了 LangChain 的`LLMGraphTransformer`，它显著提高了我们的知识图谱。然而，这仅仅是我们的图 RAG 之旅的开始，特别是我们的图构建之旅。还有许多其他现代方法我们需要探索和从头开始构建，我们将在未来的文章中这样做。

此外，我们上面讨论的策略还没有考虑到 Graph-RAG 的第二个组成部分：图检索器。尽管改进实际的图也会提高检索性能，但我们还没有从检索的角度去思考。例如，按照我们现在采取的方向，标签、节点、边和属性越多越好。然而，这实际上使得检索器函数识别要检索的正确信息变得更加困难。确实，现代方法也考虑在知识图谱中遵循树结构，通过创建宏观区域并将其进一步分解成微观区域来帮助检索。

到目前为止，我希望你能在不同的数据集上测试所有这些代码，并发挥创意来定制我们的朴素 LLM 图构建器。虽然`LLMGraphTransformer`看起来是一个非常方便的选择，可以用最少的代码加快灵活的图构建器，但这种方法需要更多的时间来构建我们的知识图谱。此外，从头开始构建将确保你掌握并完全理解 Graph-RAG 背后的每一个组件。

准备在未来的文章中了解更多关于 Graph-RAG 的内容！
