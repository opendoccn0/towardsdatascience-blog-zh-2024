# Python 数据分析：我们了解现代艺术家多少？

> 原文：[`towardsdatascience.com/python-data-analysis-what-do-we-know-about-modern-artists-40f8a66f7235`](https://towardsdatascience.com/python-data-analysis-what-do-we-know-about-modern-artists-40f8a66f7235)

关于流行和当代文化，可能会有不同的观点；它不仅是日常生活中的重要组成部分，而且还是一个价值数十亿美元的商业。成千上万的艺术家在不同的流派中创作新作品——我们能否从中发现有趣的模式呢？确实可以，在这篇文章中，我将展示一种提取、分析和可视化维基百科数据的方法。

为什么选择维基百科？有几个原因。首先，它是一个开源百科全书，由很多人支持，一个艺术家的知名度越高，关于他或她的详细文章出现的可能性就越高。其次，几乎每个维基百科页面都有指向其他页面的超链接；这使我们能够追踪那些用肉眼难以察觉的不同模式。例如，我们可以看到一组在特定流派中表演的艺术家，甚至创作关于特定主题的歌曲。

### 方法论

为了进行分析，我将实施几个步骤：

+   收集数据。我将使用一个开源的[Wikipedia](https://github.com/goldsmith/Wikipedia)库来完成这项工作。数据将被保存为一个[NetworkX](https://github.com/networkx/networkx)图，其中每个节点代表一个维基百科页面，每条边代表从一个页面到另一个页面的链接。

+   预处理。维基百科页面包含大量信息，但并非所有数据都与我们的分析相关。例如，关于[电子游戏音乐家](https://en.wikipedia.org/wiki/List_of_video_game_musicians)的页面不仅包含对音乐家的链接，还包含对“Duke Nukem”或“Call of Duty”等游戏的链接。我将使用一个 AI 大型语言模型（LLM）将所有节点分组到不同的类别中。

+   数据分析。借助 NetworkX 库，我们将能够找到类别中最受欢迎或最重要的节点。

+   数据可视化。这是一个独立的大主题，我将在下一部分中发布。我将展示如何使用 NetworkX 和 D3.js 绘制图形。

让我们开始吧！

### 1. 收集数据

这篇文章专注于艺术家的信息，因此作为一个起点，我使用了[音乐家列表](https://en.wikipedia.org/wiki/Lists_of_musicians)维基百科页面。这个页面有很多额外信息，所以我只保存了需要的部分到一个文本文件中：

```py
# A
List of acid rock artists
List of adult alternative artists
...

# W
List of West Coast blues musicians
```

我还创建了一个辅助方法来将此文件加载到 Python 列表中：

```py
def load_links_file(filename: str) -> List:
    """ Load list of Wikipedia links from a text file """
    with open(filename, "r", encoding="utf-8") as f_in:
        root_list = filter(lambda name: len(name.strip()) > 1 and name[0] != "#", f_in.readlines())
        root_list = list(map(lambda name: name.strip(), root_list))
    return root_list
```

要读取[Wikipedia](https://github.com/goldsmith/Wikipedia/)页面，我将使用一个名为 Wikipedia 的（显而易见）开源 Python 库。相同的链接可以放置在不同的页面上，因此使用 Python `lru_cache`来加快加载速度是有意义的：

```py
from functools import lru_cache
import wikipedia

@dataclass
class PageData:
    """ Wikipedia page data """
    url: str
    title: str
    content: str
    links: List

@lru_cache(maxsize = 1_000_000)
def load_wiki_page(link_name: str) -> Optional[PageData]:
    """ Load Wikipedia page """
    try:
        page = wikipedia.page(link_name)
        return PageData(page.url, page.title, page.content, page.links)
    except Exception as exc:
        print(f"load_wiki_page error: {exc}")
    return None
```

在维基百科库的帮助下，这个过程很简单。作为第一步，我将从文本文件中加载链接列表。每个维基百科链接（例如，[环境音乐艺术家列表](https://en.wikipedia.org/wiki/List_of_ambient_music_artists)）包含 10-100 个名字。结果，我将得到大约 2000 个维基百科页面的总列表（我将这个列表保存到了`pop_artists.txt`文件中）。作为第二步，我将再次使用`load_wiki_page`函数，节点和边将被保存到图中：

```py
def load_sub_pages(graph: nx.Graph, page_data: PageData):
    """ Add all links as graph nodes and edges """
    for link_name in page_data.links:
        sub_title = link_name
        graph.add_node(sub_title)
        graph.add_edge(page_data.title, sub_title)

# Create graph
G = nx.Graph()

root_list = load_links_file("pop_artists.txt")
# Retrieve
for artist_name in root_list:
    page_data = load_wiki_page(artist_name)
    if page_data:
        G.add_node(page_data.title)
        load_sub_pages(G, page_data)

# Save to file
nx.write_gml(G, "graph.gml")
```

尽管代码很简单，但这个过程需要很长时间。页数很多，维基百科 API 在世界上也不是最快的。实际上，数据收集大约花费了一天时间（我使用了树莓派来完成这个任务），输出的 GML 文件大小约为 200 MB。

当图被保存时，我们可以在 Jupyter Notebook 中看到其节点：

```py
nodes = [(name, len(G.edges(name))) for name in G.nodes()]

df_nodes = pd.DataFrame(nodes, columns=['Name', 'Edges'])
display(df_nodes.sort_values(by=["Edges"], ascending=False))
```

在这里，我还根据边的数量对所有图节点进行了排序。如果一切操作正确，输出应该看起来像这样：

![图片](img/0d2707acac11b040ef26f221a364352d.png)

### 2.1 预处理

在第一步中，我们收集了关于各种艺术家的数据并据此制作了一个图，但实际上，它目前并不很有用。例如，在截图中，我们可以看到“Hip Hop Music”、“AllMusic”和“United States”这些节点。所有这些术语显然属于不同的主题，单独分析它们会更好。本文专注于艺术家，为了进行更详细的分析，我决定将所有节点分为 7 个类别：

```py
categories = [
    "person", "place", "country",
    "music style", "music instrument", "music band",
    "other"
]
```

现在，我们需要为每个图节点找到一个合适的类别。然而，说起来容易做起来难。对于每个维基百科艺术家的页面，“links”对象是一个扁平的 Python 列表，它可以包含从音乐乐器到 LGBT 权利的任何内容，而且没有简单的方法来区分链接的不同子组。为“Hip hop”或“London”这样的单词找到类别是一个 NLP（自然语言处理）问题，所以我决定使用大型语言模型（LLM）为每个单词找到类别。

我决定为这个任务使用一个免费的 Llama-3 8B 模型。经过一些测试，我创建了以下提示：

```py
categories_str = ', '.join(categories)

prompt_template = f"""
You are a music expert.
You have {len(categories)} categories: {', '.join(categories)}.
I will give you a list of words. Write the category for each word.
Write the output in the JSON format [{{word: category}}, ...].
Here is the example.

Words:
Rap; John; Billboard Top 100

Your Answer:
[
  {{"Rap": "music style"}},
  {{"John": "person"}},
  {{"Billboard Top 100": "other"}},
]

Now begin! Here is the list of words:
---
_ITEMS_
---

Now write the answer.
"""
```

我已经写了一篇关于使用 LLM 处理 Pandas 数据框的文章；读者可以在此处找到更多详细信息：

> [**使用大型语言模型处理 Pandas 数据框**](https://towardsdatascience.com/process-pandas-dataframes-with-a-large-language-model-8362468aca47)

使用那篇文章中的代码，我可以在几行代码中处理数据框：

```py
# Load graph
G = nx.read_gml("graph.gml")

# Create dataframe 
nodes = [(name, len(G.edges(name))) for name in G.nodes()]
df_nodes = pd.DataFrame(nodes, columns=['Name', 'Edges'])

# Filter
edge_threshold = 400
df_top_nodes = df_nodes[df_nodes["Edges"] > edge_threshold].copy()

# Process
df_top_nodes["Type"] = llm_map(df_top_nodes["Name"], batch_size=10)
```

这里，我使用了两个技巧：

+   首先，我只处理具有许多边的图节点。原因很简单——我想找到图中最重要的节点，而具有少量边的节点将被排除在顶级之外。我们可以处理所有节点，这并没有什么不好，但使用 LLM 处理 900,783 个节点将花费太多时间和/或金钱。

+   我在处理时使用了 10 个小批量。正如我们从提示中可以看到的，我要求模型创建一个 JSON 作为响应，结果证明 8B Llama-3 模型并不擅长这一点。Llama-3 的上下文长度为 8,192 个令牌，理论上它可以处理相当长的提示。然而，它并不工作得很好，当文本大小增加时，模型开始出错。例如，它可以产生这种类型的 JSON，它几乎看起来像正常的 JSON，但中间缺少了冒号，Python 解析器再也无法解码它：

```py
[
  {"Rap": "music style"},
  {"John"  "person"},
  {"Billboard Top 100": "other"},
  ...
]
```

通常，处理过程在 Google Colab 中需要 30-60 分钟，具体取决于所选的 GPU 类型和项目数量。8B 模型的 RAM 需求较小，可以使用免费 Colab 账户完成任务。拥有 OpenAI 密钥的读者也可以使用它；结果会更准确，但处理将不再免费。

处理完成后，我们可以将数据框中的新`type`字段保存回图中：

```py
for index, row in df_top_nodes.iterrows():
    node_name, node_type = row['Name'], row['Type']
    if node_type is not None:
        nx.set_node_attributes(G, {node_name: node_type}, "type")

nx.write_gml(G, "graph_updated.gml")
```

### **2.2 评估**

我们知道语言模型并不完美，即使是大型模型。让我们将数据重新加载到数据框中并验证结果：

```py
G = nx.read_gml("graph_updated.gml")

nodes = [(name, len(G.edges(name)), data["type"]) for name, data in G.nodes(data=True)]

df_nodes = pd.DataFrame(nodes, columns=['Name', 'Edges', 'Type'])
display(df_nodes.sort_values(by=["Edges"], ascending=False)[:20])
```

在这里，`Type`列包含我们从 LLM 获得的结果。我还根据边的数量对节点进行了排序，并显示了前 20 项。结果如下：

![图片](img/cf0d903dab115ea3c9137739f47c0254.png)

如我们所见，它已经足够好了，尤其是考虑到我使用了免费模型来查找分类。然而，结果并不总是准确的，我们可以进行一些可选的修复。例如，Llama-3 模型决定“MTV”是一个地点。一般来说，这可能是对的，但在音乐行业背景下，这并不是最佳选择。我们可以手动修复它：

```py
fix_nodes = {
    "MTV": "other",
    "Latin Church": "other",
    ...
}
nx.set_node_attributes(G, fix_nodes, "type")
```

无论如何，8B Llama-3 模型完成了大部分工作，只有少数节点（在我的代码中大约有 30 个）需要手动修复。如前所述，读者也可以使用 OpenAI 或任何其他公共 API——结果会更准确，但处理将不再免费。

### 3.1 分析

最后，我们接近了有趣的部分——让我们看看我们能从我们的维基百科艺术家数据中获取哪些数据。作为提醒，我保存了来自[现代音乐家列表](https://en.wikipedia.org/wiki/Lists_of_musicians)的所有维基百科页面，并将所有页面及其内部链接放入图中。在 LLM 的帮助下，我将图节点分为五类：“人物”、“地点”、“国家”、“音乐风格”、“乐器”、“音乐乐队”和“其他”。

我将首先检查的参数称为**度中心性**。节点的度中心性是指它连接到的节点比例。使用 NetworkX，我们可以一行代码就得到它：

```py
degree_centrality = nx.degree_centrality(G)
display(degree_centrality)

#> {'Rapping': 0.00138, '106 and Park': 3.3304, ... 
#   '2013 Billboard Music Awards': 1.22116e-05}
```

使用这些数据，让我们找出**最受欢迎的 20 种音乐风格**：

```py
nodes = [(name, data) for name, data in G.nodes(data=True) if data["type"] == "music style"]
node_names = [name for name, _ in nodes]
node_centrality = [degree_centrality[name] for name, _ in nodes]
node_edges = [len(G.edges(name)) for name, _ in nodes]

df_centrality = pd.DataFrame({
    "Name": node_names,
    "Centrality": node_centrality,
    "Edges": node_edges

})
display(df_centrality.sort_values(by=["Centrality"], ascending=False)[:20]) 
```

输出结果如下：

![图片](img/5911d18d57daa3d3c32225f4fa1d6d6b.png)

我们也可以在图形中看到：

![音乐风格柱状图，图片由作者提供](img/276a6cb6edb24f0c1a897d932165e3d4.png)

音乐风格柱状图，图片由作者提供

显然，这个"维基百科上最受欢迎的"列表并不代表特定流派活跃听众的数量，而是*它在维基百科上的流行度*。也许看看这些值是否相关是有趣的，但这并不容易做到——不同流派在不同国家和媒体类型（流媒体、销售等）中的流行度各不相同。无论如何，读者都可以将这个结果与本国图表进行比较。

现在我们来显示**维基百科上艺术家的前 20 名**。代码是相同的，我只是将类别过滤器更改为"person。"输出看起来是这样的：

![](img/d890dd393244022d7bb648a6937df30c.png)

在这里，我们可以看到数据处理中的一个有趣错误。一些名字，如"耶稣"或"宙斯"，显然不是艺术家，以及美国教授[诺姆·乔姆斯基](https://en.wikipedia.org/wiki/Noam_Chomsky)。LLM 正确地将这些节点识别为"人物"，而这些链接可能出现在一些音乐家的页面上。至于真正的艺术家，[碧昂丝](https://en.wikipedia.org/wiki/Beyonc%C3%A9)在我们的名单上位居榜首，接近印度作曲家[A. R. 拉曼](https://en.wikipedia.org/wiki/A._R._Rahman)；其他名字的读者可以自行验证。

我们的"维基百科评分"与现代听众的收听偏好有何关联？我比较了这个表格与[2024 年 Spotify 上最受欢迎的艺术家](https://en.wikipedia.org/wiki/List_of_most-streamed_artists_on_Spotify)的维基百科页面。有趣的是，相关性并不大。例如，碧昂丝在我们的评分中排名第一，但在 Spotify 上排名 22 位；像弗兰克·辛纳屈、猫王或席琳·迪翁这样的许多其他名字根本不在 Spotify 的榜首。为什么会这样？好吧，我有两个想法：

+   在流媒体服务上听音乐主要是"被动"的。听众并没有积极地去了解艺术家，也不会阅读或添加有关他们的信息到维基百科。这就像是在背景中播放的收音机，人们实际上并不关心此刻正在播放哪首曲目。更不用说，当前的播放列表可能是由 Spotify 推荐系统生成的，而不是由听众自己生成的。

+   艺术家的"维基百科评分"与听众数量没有太大关系，而是与该艺术家对音乐和整个社会的贡献有关。例如，我认为现在没有多少人会积极收听弗兰克·辛纳屈的音乐，但他在文化、音乐产业和其他艺术家作品中的贡献显然是巨大的。

总之，结果很有趣，可以进行更深入的研究。

下一个有趣的指标是**中间中心性**——它衡量的是在节点之间最短路径上充当桥梁的节点。在音乐产业中，这可能是一位在几个不同流派中表演的艺术家。

我们可以使用 NetworkX 来测量中间中心性：

```py
node_types = nx.get_node_attributes(G, "type")

def filter_node(node: str):
    """ Get nodes of particular type """
    return node_types[node] == "person"

Gf = nx.subgraph_view(G, filter_node=filter_node)

betweenness_centrality = nx.betweenness_centrality(Gf)
```

至于结果，唉，它不起作用，至少在我的电脑上是这样。寻找最短路径需要大量的计算，即使是几千个节点，也需要太长时间，而我也没有足够的耐心来得到最终结果。我不知道是否有更优化的库，也许带有 CUDA 支持；如果有人知道答案，请随时在评论中留言。

### **3.2 社区检测**

在这篇文章中最后有趣的事情是尝试社区检测。如果一个图中的节点可以被分组到节点集合中，那么这个图被认为具有社区结构。例如，让我们找到在不同流派中表演的艺术家群体。

首先，让我们过滤一下图：

```py
node_types = nx.get_node_attributes(Gf, "type")

def filter_node(node: str):
    """ Get nodes of particular types """
    return node_types[node] in ("person", "music style")

Gf = nx.subgraph_view(Gf, filter_node=filter_node)
```

NetworkX 有许多不同的算法[用于寻找社区](https://networkx.org/documentation/stable/reference/algorithms/community.html)；让我们尝试其中的一些。

**Girvan**–**Newman** 算法通过逐步从原始图中移除边来检测社区：

```py
communities_generator = nx.community.girvan_newman(Gf)
for com in itertools.islice(communities_generator, 7):
    communities_list = com

print(communities_list)
#> ({'A. D. King', 'A. R. Rahman', 'Adam', 'Admiral', ... },
#   {'Cheyenne', 'Jesse James'}, ... }
```

自然地，手动估计数百个项目的分离质量是困难的，但我们可以以可视化的形式来完成。在我的情况下，结果并不完美：

![Girvan–Newman 分组可视化，图片由作者提供](img/c7fc3c1bfdacc39f7b86268156ca2694.png)

Girvan–Newman 分组可视化，图片由作者提供

如我们所见，该算法只检测到了图中的最大“块”和几个外围的短“字符串”。

让我们尝试另一种方法。一种**贪婪模块度最大化**算法使用 Clauset-Newman-Moore 贪婪模块度最大化来寻找社区：

```py
communities_list = nx.community.greedy_modularity_communities(Gf,cutoff=10)
```

结果看起来是这样的：

![贪婪模块度分组可视化，图片由作者提供](img/dd6b47c230fb2a0bdc4d8277322faebc.png)

贪婪模块度分组可视化，图片由作者提供

使用 D3.JS 进行手动验证表明，这个结果要有趣得多。例如，很容易在图的左侧看到一个单独的群体，他们在[K-pop](https://en.wikipedia.org/wiki/K-pop)（韩国流行）风格下表演：

![图可视化，图片由作者提供](img/763be05e3388c0bfafa98a0c3b05d121.png)

图可视化，图片由作者提供

另一个有趣的节点组包含的不是艺术家，而是哲学家，这也是一个有趣的现象：

![图可视化，图片由作者提供](img/e7a12b4d184d8a2bf31bc5c98b75ab7f.png)

图可视化，图片由作者提供

自然地，也可以找到其他类型的社区；例如，可以按城市、国家或他们演奏的乐器来分组不同的艺术家。可能分类的列表也可以扩展。

### 结论

在这篇文章中，我描述了从维基百科页面制作图表的过程。为了进行这项分析，我收集了一个包含大约 900K 个节点、包含现代艺术家信息（页面和链接）的图。我还使用 AI 处理这些节点，将它们分为不同的类别。在开源[NetworkX](https://github.com/networkx/networkx)库的帮助下，我们可以在该图中找到有趣的模式，并找到最重要的节点。

现在，现代社会中的每一位有影响力的人都有一个维基百科页面。不同的页面相互连接，对这些数据的分析对于社会科学、音乐学和文化遗产人类学来说可能很重要。至于结果，它们很有趣。例如，最流行艺术家的“维基百科顶级评分”并不符合 Spotify 的顶级评分。这让我感到惊讶，而且思考粉丝访问（或更新）他们所听艺术家维基百科页面的频率可能会很有趣。

显然，这种分析不仅适用于艺术家，还可以用于政治、体育和其他领域。

对于对社交数据分析感兴趣的人来说，也欢迎阅读其他文章：

+   [探索性数据分析：我们了解 YouTube 频道的情况如何](https://towardsdatascience.com/exploratory-data-analysis-what-do-we-know-about-youtube-channels-3688c5cbc438)

+   [德国住房租赁市场：使用 Python 进行探索性数据分析](https://medium.com/towards-data-science/housing-rental-market-in-germany-exploratory-data-analysis-with-python-3975428d07d2)

+   [人们关于气候写了些什么：Python 中的 Twitter 数据聚类](https://medium.com/towards-data-science/what-people-write-about-climate-twitter-data-clustering-in-python-2fbbd2b95906)

+   [使用 Python 进行探索性数据分析：我们如何在 Twitter 帖子中找到时间模式？](https://medium.com/towards-data-science/finding-temporal-patterns-in-twitter-posts-exploratory-data-analysis-with-python-8aac618c8699)

+   [Python 数据分析：我们了解流行歌曲的情况如何？](https://blog.devgenius.io/python-data-analysis-what-do-we-know-about-pop-songs-b6197d85d4)

如果你喜欢这个故事，请随意[订阅](https://medium.com/@dmitryelj/membership)Medium，你将在我新文章发布时收到通知，以及访问来自其他作者成千上万故事的完整权限。你还可以通过[LinkedIn](https://www.linkedin.com/in/dmitrii-eliuseev/)与我建立联系。如果你想要获取这篇和其他文章的完整源代码，请随意访问我的[Patreon 页面](https://www.patreon.com/deliuseev)。

感谢阅读。
