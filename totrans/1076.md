# 制造 Google 的算法

> 原文：[`towardsdatascience.com/the-algorithm-that-made-google-google-3bbc2cfa8815`](https://towardsdatascience.com/the-algorithm-that-made-google-google-3bbc2cfa8815)

在 20 世纪 90 年代末，两位斯坦福大学的研究生，拉里·佩奇和谢尔盖·布林，在他们进行博士研究时，遇到了一个有趣的想法。

拉里特别着迷于网页之间相互链接的方式。他将互联网视为一个庞大的引用网络，类似于学术论文如何相互引用。这激发了一个想法：**如果网页的重要性可以通过有多少其他网页链接到它来衡量呢？**但不仅如此——**那些链接网页的重要性也重要吗？**

对这个想法感到好奇，拉里开始构建一个后来被命名为"PageRank"的算法（巧妙地玩弄了他的姓氏）。该算法将每个指向网页的链接视为一个信任投票，但有一个转折——来自更重要页面的投票具有更大的权重。

谢尔盖·布林对拉里的概念感兴趣，加入了他的团队。他们一起从宿舍开始工作，构建一个将使用这种排名系统的搜索引擎。最初，他们称他们的项目为"BackRub"，因为其分析了反向链接。

随着他们的项目不断发展，他们意识到他们手中握着一些特别的东西。他们的搜索引擎产生的搜索结果比当时现有的搜索引擎要好得多。1998 年，他们决定从斯坦福大学请假，全职专注于他们的项目。

他们将他们的搜索引擎重命名为"Google"——这又是一个双关语，这次是数学术语"googol"（由 1 后面跟着 100 个零组成的数字）——反映了他们组织网络上大量信息的雄心。在投资者的初期资助下，包括一张在他们的车库办公室写的 10 万美元支票，Google 正式诞生。其余的就是历史了。

## 解构 PageRank

现在，让我们想象我们有 4 个高中生：艾米、鲍勃、查理和戴安娜。他们正在试图决定谁更酷，谁不那么酷，以及每个人的酷度取决于他们从其他人那里获得的多少支持。特别是，他们有一个 100 分的"酷"积分池，分给每个学生，因此每人 25 分。然后，每个学生需要将所有积分给予一个或多个学生。

假设如下：

+   艾米为鲍勃担保

+   鲍勃为艾米担保

+   查理为艾米和戴安娜担保

+   戴安娜为每个人担保

经过一轮之后：

+   艾米从鲍勃那里获得积分（25 分）和查理一半的积分（12.5 分），总计 37.5 分

+   鲍勃从艾米那里获得积分（25 分），总计 25 分

+   戴安娜获得查理一半的积分（12.5 分），总计 12.5 分

然后，积分再次重新分配，直到稳定下来。通过这种机制，越受欢迎，你的担保就越有价值。

这基本上就是 PageRank 的工作原理，只是用网站代替学生，用链接代替担保。

### PageRank 背后的数学原理

在其核心，PageRank 基于一个简单但非常有力的想法：一个网页的重要性可以通过指向它的链接的数量和质量来确定。这个概念可以分解为几个关键原则：

1.  每个指向页面的链接都是对该页面的信任投票。

1.  投票页面的重要性也很重要。

1.  一个页面发出的链接越多，每个链接的权重就越小。

首先，我们需要理解“随机游走者”的概念。想象一下，你漫无目的地在互联网上点击链接（我们都有过这样的经历，对吧？）。你从一个随机的页面开始，点击一个链接，然后又点击另一个，再点击另一个。偶尔，你会感到无聊，就输入一个新的网址。这种漫无目的的旅程就是我们所说的“随机游走者模型”。

一个网页的 PageRank 基本上是随机游走者在经过长时间的点击（理论上，无限长时间，但让我们不要过于哲学化）后最终停留在该页面的概率。

现在，这里就变得有趣了。PageRank 公式看起来是这样的：

![PageRank 公式 - 作者图片](img/2e5f42ab403e66023df6937a41100711.png)

PageRank 公式 – 作者图片

其中：

+   **PR(A)** 是页面 A 的 PageRank

+   **d** 是阻尼因子（通常是 0.85），它代表随机游走者继续点击链接而不是跳转到随机页面的概率。

+   **N** 是网络中页面的总数

+   **PR(T_i)** 是指向页面 A 的页面**T_i**的 PageRank

+   **C(T_i)** 是页面 T_i 的出链数量

+   **n** 是指向页面 A 的页面的数量

现在，让我们看看这个公式的两个部分：

![PageRank 公式中的左侧部分 - 作者图片](img/b02e9d9c43fe973f0bd4fb4d40cabb30.png)

PageRank 公式中的左侧部分 – 作者图片

这是我们的随机游走者无聊并直接跳转到页面 A 的概率。这就像掷一个有 N 个面的骰子（其中 N 是互联网上的页面数量）并落在页面 A 上。

![PageRank 公式中的正确部分 - 作者图片](img/48bf49fd18b37380af8919e7338f698e.png)

PageRank 公式中的正确部分 – 作者图片

这是主要内容。它代表了通过跟随链接到达页面 A 的概率。这个求和中的每一项都是指向 A 的页面的 PageRank，除以该页面的链接数量。

PageRank 也是递归的，这意味着页面 A 依赖于指向它的页面的 PageRank，而这些页面又依赖于指向它们的页面，以此类推。这就像是一场永无止境的流行度竞赛！

那么，我们实际上是如何计算这个的呢？我们使用一个迭代过程：

1.  首先，给每个页面一个相等的 PageRank（比如说 1/N）。

1.  使用我们的公式计算每个页面的新 PageRank 值。

1.  重复步骤 2，直到值在迭代之间变化不大。

现在，你可能正在想，“等等，那些没有外链的页面怎么办？或者那些只相互链接的页面呢？”很好的问题！这些就是我们所说的“悬空节点”和“排名陷阱”，它们可能会给我们的算法带来问题。

对于悬空节点（没有外链的页面），我们通常假设它们以平等的方式链接到所有其他页面。对于排名陷阱（只相互链接的页面组），随机跳跃因子（1-d）有助于防止它们囤积所有的 PageRank。

当处理 4 个页面时，这似乎很简单，但我们如何将其扩展到整个互联网呢？在这里，我们使用一些技巧来使其变得可管理：

1.  **稀疏矩阵表示**：大多数页面只链接到少数其他页面，因此我们可以通过只存储链接矩阵的非零元素来节省大量内存。

1.  **分布式计算**：我们可以将计算分散到多台计算机上，每台计算机处理网络的不同部分。

1.  **近似方法**：对于非常大的网络，我们可能会使用算法来给出 PageRank 的良好估计，而不必为每个页面精确计算。

并且记住，网络是不断变化的。新的页面被创建，旧的页面消失，链接被添加和删除。因此，Google（以及其他搜索引擎）需要不断更新他们的 PageRank 计算。

### 实际例子

让我们从一个小型的只有四个页面的网络开始，来说明 PageRank 在实际中是如何工作的。想象我们有页面 A、B、C 和 D，以下是他们链接的结构：

+   页面 A 链接到 B 和 C

+   页面 B 链接到 C 和 D

+   页面 C 链接到 A

+   页面 D 链接到 C

![4 个页面示例在知识图谱中的可视化 - 图片由作者提供](img/95fef3117d98952d32c31e16de3d85d9.png)

4 个页面示例在知识图谱中的可视化 – 图片由作者提供

现在，让我们逐步计算这些页面的 PageRank。我们将使用一个阻尼因子（d）为 0.85，这是实践中常用的典型值。

**第 1 步：初始化 PageRank**我们首先给每个页面一个相等的 PageRank。由于我们有 4 个页面，每个页面的 PageRank 从 1/4 = 0.25 开始。

![4 个页面中概率均等 - 图片由作者提供](img/ee6d6208014f6ef176d1c207517b19ad.png)

4 个页面中概率均等 – 图片由作者提供

**第 2 步：计算新的 PageRank 值**现在我们将使用每个页面的 PageRank 公式。记住，公式是：

![使用 PageRank 公式计算新的页面排名值 - 图片由作者提供](img/2e5f42ab403e66023df6937a41100711.png)

使用 PageRank 公式计算新的页面排名值 – 图片由作者提供

其中 N 是页面的总数（在我们的例子中是 4），Y 是链接到 X 的页面，C(Y)是 Y 的外链数量。

![4 个页面的计算第一次迭代 - 图片由作者提供](img/6a14b92261133f5ef270e33bb7bfe8ae.png)

4 个页面的计算第一次迭代 – 图片由作者提供

**第 3 步：迭代**现在我们使用这些新的 PageRank 值并重复计算。让我们再进行一次迭代：

![4 页的第二次计算迭代 - 作者图片](img/055b651e015afeaabe9085c9eca01ee8.png)

4 页的第二次计算迭代 - 作者图片

我们将继续这个过程，直到值收敛（迭代之间的变化非常小）。实际上，PageRank 算法由于 Google 矩阵（表示网络链接结构加上阻尼系数的矩阵）的性质而保证收敛。这个矩阵是随机的（每一列的总和为 1）且不可约的（任意两个页面之间都有路径），这保证了收敛到唯一解。

## 4: 从数学到代码

现在，是时候从理论转向实践，用 Python 在知识图谱上实现 PageRank。在这里，我们将：

1.  连接到 Neo4j 图数据库。

1.  创建一个小的示例图结构以了解基础知识。

1.  爬取 Wikipedia 页面的一部分以构建一个更大、更真实的链接网络。

1.  将这个网络加载到 Neo4j 中，为页面创建节点，为链接创建关系。

1.  从头开始用 Python 实现 PageRank 并在 Neo4j 中存储的图数据上运行它。

你可以在本节中找到的所有代码都在这个 Jupyter Notebook 上：

> [**rag-knowledge-graph/pagerank/demo.ipynb at main · cristianleoo/rag-knowledge-graph**](https://github.com/cristianleoo/rag-knowledge-graph/blob/main/pagerank/demo.ipynb)

### 设置 Neo4j 连接

首先，我们需要设置与我们的 Neo4j 数据库的连接。Neo4j 是一个图数据库，它将数据存储在节点（例如网页）和关系（例如超链接）中。连接到它允许我们存储我们的爬取数据并运行查询以构建 PageRank 所需的链接结构。如果你阅读了我之前的 Graph RAG 文章，你就已经知道如何设置它了，所以直接跳到代码。如果没有，让我们首先回顾 Neo4j 的安装过程。我们将使用 Neo4j，因为它提供了易于安装和免费本地托管（我没有与它有任何形式的联系）的选项。

要安装 Neo4j，只需访问[Neo4j 桌面下载页面](https://neo4j.com/download/)并点击下载。安装后打开**Neo4j 桌面**。登录或创建一个**Neo4j 账户**（激活软件所必需）。

登录后，创建一个**新项目**：

+   点击左上角的**`+`**按钮。

+   为你的项目命名（例如，“PageRank”）。

在你的项目中，点击**`添加数据库`**。选择**本地 DBMS**并点击**创建本地图**。

配置你的数据库：

+   **名称**：输入一个名称（例如，`neo4j`）。

+   **密码**：设置一个密码（例如，`pagerank`）。记住这个密码以备后用。

点击**创建**以初始化数据库。

现在，让我们继续到代码部分：

```py
from neo4j import GraphDatabase
import json
import wikipediaapi
import random
from tqdm import tqdm
from collections import deque
import numpy as np
```

我们导入`GraphDatabase`类来连接 Neo4j 数据库并对其运行查询。这将是我们处理知识图谱操作的主要类。

接下来，我们导入一系列 Python 库：`json`用于以 JSON 格式读取和写入数据，`wikipediaapi`用于访问维基百科页面，`random`用于随机选择链接，`tqdm`用于进度条，`deque`（一个双端队列）用于高效处理我们将像队列一样处理的列表，以及`numpy`用于数学运算。

```py
# Connect to Neo4j
uri = "bolt://localhost:7687"  # Change this to your Neo4j URI
username = "neo4j"  # Change this to your Neo4j username
password = "pagerank"  # Change this to your Neo4j password

driver = GraphDatabase.driver(uri, auth=(username, password))
```

让我们定义 Neo4j 实例的连接。在生产环境中，你会确保这些凭证是安全的，但为了我们的演示，我们会保持简单。

接下来，我们创建一个`driver`对象，它允许我们打开数据库会话并运行查询。想象一下，这是将你的 Python 代码“插入”到 Neo4j 数据库引擎中。

### 爬取维基百科

对于我们的示例，我们将从维基百科爬取 100 篇文章，从一个单独的文章开始。我们将跟随链接到其他文章，随机选择一些，并构建一个更大的链接网络。这模仿了我们之前讨论的随机游走模型，但我们不仅模拟随机游走者的旅程，我们还实际收集了链接本身。

```py
def crawl_wiki_network(start_title, max_articles=100, max_links_per_article=5):
    # Initialize Wikipedia API
    wiki = wikipediaapi.Wikipedia(
        'RAG Knowledge Graph ([[email protected]](/cdn-cgi/l/email-protection))',
        'en'
    )
```

这个`crawl_wiki_network` **** 函数从一个给定的维基百科文章开始，通过链接页面进行爬取。在其内部，我们创建一个维基百科 API 对象。这些参数标识了我们的应用程序和语言（在这种情况下是英语）。

```py
 # Track visited pages and links
    visited_pages = set()
    links_data = []
    pages_to_visit = deque([start_title])
```

让我们初始化`visited_pages = set()`来跟踪我们已经处理过的页面，这样我们就不重复工作了。接下来，`links_data = []`将存储我们发现的链接信息：从哪个页面来的链接，链接到哪个页面，以及一些上下文。

此外，我们从一个只包含一个页面的队列开始：我们开始的那一页（例如，“人工智能”）。我们将从队列中取出页面并探索它们。

```py
 with tqdm(total=max_articles) as pbar:
        while pages_to_visit and len(visited_pages) < max_articles:
            current_title = pages_to_visit.popleft()

            if current_title in visited_pages:
                continue
```

我们使用`tqdm`来显示一个漂亮的进度条，这样我们就能知道我们已经处理了多少篇文章，以及`max_articles`。只要还有要访问的页面，并且我们没有达到文章的限制，我们就继续爬取，通过`while`循环。

`popleft()`从我们的队列中移除下一个页面标题，如果我们已经看到这个页面，则跳过它以避免循环。

```py
 page = wiki.page(current_title)
            if not page.exists():
                continue
```

接下来，我们从维基百科获取页面，如果链接损坏，则跳过该页面。

```py
 visited_pages.add(current_title)
            pbar.update(1)
```

一次，当我们访问新页面时，我们会将其添加到`visited_pages`集合中，并更新我们的进度条，显示我们已经成功处理了另一篇文章。

```py
 # Get all links from the page
            page_links = list(page.links.items())

            # Randomly select a subset of links
            selected_links = random.sample(
                page_links, 
                min(max_links_per_article, len(page_links))
            )
```

接下来，我们获取当前页面上找到的所有链接，并随机选择一些链接，最多`max_links_per_article`。这模仿了我们的随机游走者不会跟随每个链接，而只会跟随少数几个链接的想法。

```py
 # Process selected links
            for link_title, link_page in selected_links:
                if link_page.exists():
                    # Add link to queue for future processing
                    pages_to_visit.append(link_title)

                    # Get the first paragraph as context
                    context = link_page.summary.split('n')[0] if link_page.summary else ""

                    links_data.append({
                        "from": current_title,
                        "to": link_title,
                        "context": context
                    })
```

接下来，我们遍历每个选定的链接，并对每个有效的链接（跳过之前提到的损坏的链接）：

+   我们将其添加到我们的队列中，以便在未来的迭代中探索它。

+   从链接页面提取一些上下文（如文本片段），如果需要的话，提供更多信息。

+   将“从 → 到”链接存储在`links_data`中。这些数据将帮助我们稍后在 Neo4j 中构建一个图，并最终运行 PageRank。

```py
return links_data
```

在我们达到最大文章数量或用完链接后，我们返回我们收集的所有链接数据。

### 保存爬取的网络

现在我们有一个返回链接数据的爬虫。让我们将其保存为 JSON 文件以供将来使用。

```py
def save_network(start_title, output_file="wikipedia_network.json"):
    links_data = crawl_wiki_network(start_title)
    if links_data:
        with open(output_file, 'w', encoding='utf-8') as f:
            json.dump(links_data, f, indent=2, ensure_ascii=False)
        print(f"Saved {len(links_data)} links to {output_file}")
```

此函数运行爬虫，获取返回的 `links_data`，并将其写入 JSON 文件。

```py
# You can start with any article
start_article = "Artificial intelligence"
save_network(start_article)
```

我们选择爬虫的起点——这里它是“人工智能”。我们可以选择任何文章开始链，并运行整个流程并保存结果。

_(当爬虫运行时，我们会看到一个进度条。最终，它会打印出类似：“已保存 495 个链接到 wikipedia*network.json”的信息。)*

### 将网络加载到 Neo4j 中

现在我们有一个充满链接数据的 JSON 文件，让我们将其加载到 Neo4j 中，这样我们就可以在那里存储和查询网络。这将使我们更容易处理更大的数据集，并在实现 PageRank 时进行高效的查找。

```py
def load_wiki_network(file_path="wikipedia_network.json"):
    # Read the JSON file
    with open(file_path, 'r', encoding='utf-8') as f:
        links_data = json.load(f)

    # Connect to Neo4j and load the data
    with driver.session() as session:
        # Create unique constraints if they don't exist
        session.run("CREATE CONSTRAINT page_name IF NOT EXISTS FOR (p:Page) REQUIRE p.name IS UNIQUE")

        # Create nodes and relationships
        for link in links_data:
            # Create or merge nodes and relationship
            session.run(
                """
                MERGE (from:Page {name: $from})
                MERGE (to:Page {name: $to})
                CREATE (from)-[:REFERENCES {context: $context}]->(to)
                """,
                parameters={"from": link["from"], "to": link["to"], "context": link["context"]}
            )

    print(f"Successfully loaded {len(links_data)} relationships into Neo4j")
```

`load_wiki_network` 函数接受 JSON 文件路径，并将链接数据加载到 Neo4j 中。它首先读取包含所有链接关系的 JSON 文件，并打开一个 Neo4j 会话，允许我们运行查询。接下来，我们对每个页面运行几个 Cypher 查询（知识图谱的 SQL）：

+   **`CREATE CONSTRAINT page_name IF NOT EXISTS`**：强制每个 `Page` 节点必须有一个唯一的 `name`，防止重复。

+   **`MERGE (from:Page {name: $from}) ...`**：`MERGE` 要么找到或创建一个节点。这确保我们不会多次创建相同的页面节点。

+   **`CREATE (from)-[:REFERENCES {context: $context}]->(to)`**：在这里，我们在两个页面之间创建一个 `REFERENCES` 关系。我们将 `context` 存储为一个属性。在真实场景中，这可能会帮助下游任务，如摘要或主题分析。

```py
load_wiki_network()
```

最后，我们将我们发现的全部链接加载到 Neo4j 中，从而形成一个丰富的网络，我们可以对其运行 PageRank。

*(运行后，我们可能会看到：“成功将 495 个关系加载到 Neo4j”)*

一旦我们有了我们的图，让我们可视化它。有几种方法可以可视化我们新创建的知识图谱，但可能最简单的是使用 Neo4j 浏览器。切换回 Neo4j 桌面，点击“打开”旁边的向下箭头，然后点击“Neo4j 浏览器”：

![Neo4j 桌面截图 - 作者提供](img/7d9636230e47b20296c055be61028f6c.png)

Neo4j 桌面截图 – 作者提供

一旦你进入系统，运行以下 Cypher 查询：

```py
MATCH (n) RETURN n
```

这将获取所有节点，并绘制我们的知识图谱。在我的情况下，我的图谱看起来像这样：

![包含随机维基百科主题的知识图谱 - 作者提供](img/2f62ee626512c46d9511f85b420b90a1.png)

包含随机维基百科主题的知识图谱 – 作者提供

### 重置图（可选）

如果在任何时候你想从头开始，你可以从 Neo4j 中清除所有数据：

```py
with driver.session() as session:
    session.run("MATCH (n) DETACH DELETE n")
    print("Graph has been reset - all nodes and relationships deleted.")
```

**`MATCH (n) DETACH DELETE n`** 找到所有节点 `n` 并删除它们及其关系。这是对图的一个完全重置。

### 在 Python 中实现 PageRank 算法

现在我们已经将页面和链接的图存储在 Neo4j 中，我们可以从头实现 PageRank。还记得数学是如何工作的吗？我们将应用我们描述的迭代方法，但这次是从我们的 Neo4j 数据库中读取真实数据。

```py
def get_pages(tx):
    result = tx.run("MATCH (p:Page) RETURN p.name AS name")
    return [record["name"] for record in result]

def get_links(tx):
    result = tx.run("MATCH (p1:Page)-[:LINKS_TO]->(p2:Page) RETURN p1.name AS from, p2.name AS to")
    links = {}
    for record in result:
        if record["from"] not in links:
            links[record["from"]] = []
        links[record["from"]].append(record["to"])
    return links
```

`get_pages(tx)` 运行 Cypher 查询以从数据库中获取所有页面名称。我们返回这些名称的列表。

`get_links(tx)` 查询所有 `LINKS_TO` 关系。我们构建一个字典，其中每个键是一个页面，每个值是它链接到的页面列表。这为我们提供了用于 PageRank 所需的出站链接结构。

```py
def page_rank(pages, links, damping_factor=0.85, max_iterations=100, tol=1.0e-6):
    n = len(pages)
    ranks = np.ones(n) / n
    page_index = {page: i for i, page in enumerate(pages)}
```

现在是时候创建一个处理 PageRank 算法的函数了。让我们先设置：

+   `n = len(pages)`**:** 页面的总数。

+   `ranks = np.ones(n) / n`**:** 初始化所有 PageRank 值相等，就像我们之前的例子一样，最初每个页面分配 1/N。

+   `page_index = {page: i ...}`**:** 从页面名称到其数组索引的映射索引。这有助于我们有效地存储和访问排名。

```py
for _ in range(max_iterations):
        new_ranks = np.zeros(n)
        for page, out_links in links.items():
            if out_links:
                share = ranks[page_index[page]] / len(out_links)
                for linked_page in out_links:
                    new_ranks[page_index[linked_page]] += share
            else:
                # If a page has no out-links, it is a "dangling node"
                # We distribute its rank evenly across all pages
                new_ranks += ranks[page_index[page]] / n
```

接下来，我们迭代多次，直到 PageRank 收敛或达到限制。每次迭代从一个空白开始。如果页面有出站链接，我们将它的当前排名分配给这些链接（就像分配“选票”）。

对于每个链接的页面，添加 PageRank 的“份额”。如果一个页面没有出站链接，它是一个悬挂节点。我们将它的排名平均分配给所有页面（这与我们之前讨论的理论上悬挂节点的修复相匹配）。

```py
 # Apply damping
        new_ranks = damping_factor * new_ranks + (1 - damping_factor) / n
```

记住我们的公式：

![PageRank 公式 - 作者图片](img/2e5f42ab403e66023df6937a41100711.png)

PageRank 公式 – 作者图片

第一部分 `(1-d)/N` 是“随机跳跃”概率。我们将累积的排名乘以 `d`，并将 `(1-d)/N` 项添加到每个页面。

```py
 if np.linalg.norm(new_ranks - ranks, 1) < tol:
            break
        ranks = new_ranks
```

接下来，我们计算新排名和旧排名之间的差异。如果这个差异（即“更新”）非常小，这意味着我们已经收敛。如果变化小于容差 `tol`，我们提前停止。我们的 PageRank 值已经稳定。否则，我们继续使用新排名进行另一轮迭代。

```py
return {page: ranks[page_index[page]] for page in pages}
```

最后，我们返回一个字典 `{page_name: page_rank_value}`，这使得我们可以轻松地看到哪些页面的 PageRank 最高。

```py
with driver.session() as session:
    pages = session.execute_read(get_pages)
    links = session.execute_read(get_links)
    ranks = page_rank(pages, links)
    print(ranks)
```

现在，让我们获取所有页面和链接，并在检索到的网络上运行我们的 PageRank 算法，打印出每个页面的 PageRank 分数。

### 回到数学

这段 Python 代码反映了我们之前讨论的数学。`page_rank` 函数本质上是在执行特征向量解的迭代计算。每次迭代对应于公式的一次应用：

`R(t+1) = d*M*R(t) + (1-d)*1/N`

其中 `M` 是我们的链接结构，`1/N` 是随机跳跃的均匀分布。如果你仔细查看代码，每次迭代都会以反映应用 `M` 然后添加 `(1-d)/N` 的方式更新 `new_ranks`。一旦 `new_ranks` 和 `ranks` 之间的差异非常小，我们就找到了我们的稳定向量：PageRank 值。

## 结论

现在，在我们过于兴奋之前，让我们记住 PageRank 并不完美，存在一些弱点：

+   **链接垃圾信息**：就像电子邮件垃圾信息一样，有些人试图通过创建虚假链接来操纵系统。

+   **“富者愈富”问题**：新网站起始的 PageRank 值较低，这使得它们更难提升排名。

搜索引擎如 Google 现在使用的是极其复杂的系统，远不止 PageRank。但 PageRank 的核心思想——即网络的本身结构包含有价值的信息——仍然是我们在网上组织和查找信息的基础。尤其是在 AI 领域，PageRank 正重新成为热门话题。例如，我们在图神经网络中看到 PageRank，这些神经网络使用类似 PageRank 的方法在复杂网络中传播信息，以及在图 RAG（检索增强生成）中，语言模型可以使用类似 PageRank 的算法来导航庞大的知识图谱。
