# 猫头鹰的秘密网络

> 原文：[`towardsdatascience.com/the-secret-network-of-owls-d55e7b2c4910`](https://towardsdatascience.com/the-secret-network-of-owls-d55e7b2c4910)

你知道 8 月 4 日是国际猫头鹰意识日吗？我也不知道，直到无聊地浏览可爱的猫头鹰表情包，这让我来到了这个[网站](https://www.daysoftheyear.com/days/international-owl-awareness-day/)。然后，正如我们最近在我们的花园里发现了一窝可爱的猫头鹰，我想在维基百科上查看它们——结果令人震惊地看到，维基上有[254 种猫头鹰被记录](https://en.wikipedia.org/wiki/List_of_owl_species)，这是我们最喜欢的免费开放获取的知识来源。唯一合理的下一步是将这些资料转化为数据可视化，以便更好地理解国际猫头鹰景观。

也就是说，我将自动下载猫头鹰物种的完整列表以及它们的维基百科资料。然后，我将使用文本匹配和网络 X 图分析库来提取猫头鹰物种的相似性网络，然后进行可视化。这样，我们将有一个猫头鹰物种的视觉表示，这使得解释不同物种之间的关系变得容易得多。

此外，虽然这里讨论的猫头鹰主题是及时的，但方法和步骤可以轻松地适应我们想要涵盖的任何其他主题，并将其转化为依赖于公开可用的维基百科数据库的知识图。

*所有图像均由作者创建。*

## 1. 收集猫头鹰物种列表

第一步是快速收集所有列出的猫头鹰物种的名称，这些名称被整洁地上传到维基百科上的这个表格中：

![来源：https://en.wikipedia.org/wiki/List_of_owl_species](img/f7a75b79e1d4e2c8972c2ae522cf6a63.png)

来源：[`en.wikipedia.org/wiki/List_of_owl_species`](https://en.wikipedia.org/wiki/List_of_owl_species)

为了获取这个表格的内容，我首先使用请求库下载了 HTML 源代码，然后快速使用[Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)提取了所有相关信息，如下所示。正如代码单元格的输出所示，我能够获取到所有 254 种猫头鹰的名称。

```py
# import the necessary libraries
from urllib.request import urlopen
import bs4 as bs

# take the url from wikipedia
url = 'https://en.wikipedia.org/wiki/List_of_owl_species'

# download and parse the html source
sauce = urlopen(url).read()
soup  = bs.BeautifulSoup(sauce,'lxml')

# extract the owl names from the relevant tags within the table
# note: the 'td' tags will also contain the binomial names, which I 
# managed to filter out by simply dropping all elements which as any
# year-looking objects in it (since no owl species were discoverd in the 2000s,
# filtering for '1' is just enough)
tags = soup.find_all('td')
tags = [t for t in tags if 'href' in str(t)]
owls = []

for t in tags:
    if '1' not in t.text:
        owls.append(t.text)

len(owls)
```

这个单元格应该输出包含所有猫头鹰名称的列表长度为 254。注意：在这里，我只提取了它们的普通名称，因为，正如你将在下一节中看到的，这已经足够下载它们的维基百科资料。

## 2. 下载每种猫头鹰物种的维基百科资料

现在我们已经拥有了猫头鹰物种的完整列表，每种都由它们的普通名称描述，让我们使用[Wikipedia API](https://pypi.org/project/Wikipedia-API/)下载它们的资料页面，并将它们的文本内容保存以供以后使用。

让我们开始设置并执行一个示例查询：

```py
# importing the api
import wikipediaapi

# setting up the api connection
wiki_wiki = wikipediaapi.Wikipedia('owl-miniproject')

# preparing a folder to save our colleted data
import os
folderout = 'wiki_page_content' 

if not os.path.exists(folderout):  
    os.makedirs(folderout)

# a test sample
page = wiki_wiki.page('Greater sooty owl')
page.text[0:1000]
```

输出是大型烟灰猫头鹰资料页面的前 1000 个字符：

![](img/a05853177e0d601715a06b305316c233.png)

为了比较，你还可以在维基百科上找到这个：

![来源：https://en.wikipedia.org/wiki/Greater_sooty_owl](img/46e1f47dc651101c6a3959f39efd956c.png)

来源：[`en.wikipedia.org/wiki/Greater_sooty_owl`](https://en.wikipedia.org/wiki/Greater_sooty_owl)

现在，让我们下载所有资料：

```py
for idx, owl in enumerate(owls) :

    if idx%10==0:
        print(idx)

    if not os.path.exists(folderout + '/' + owl ):
        page = wiki_wiki.page(owl)
        fout = open(folderout + '/' + owl , 'w')
        fout.write(page.text)
        fout.close()
```

这将产生 254 个文本文件，每个文件都包含相应猫头鹰物种的完整文本资料。现在，在最后一节，让我们将其转换为图。

## 3. 构建猫头鹰网络

在这里，首先，我们将解析之前下载的包含猫头鹰资料的文本数据。

然后，在两个 for 循环中，我们以成对的方式比较每种猫头鹰物种，并计算它们的相似度，即我们图中的连接强度，通过两种物种资料之间的交叉引用总数。这受到第一种物种在第二种物种资料中提及的次数以及相反情况的影响。为了构建图，我们使用[NetworkX](https://networkx.org)。

```py
# let's store the textual profile of each owl in the following dictionary
names_texts = {}
for name in [f for f in os.listdir(folderout) if '.DS' not in f]:
    with open(folderout + '/' + name) as myfile:
        names_texts[name] = myfile.read().split('External links')[0]

# import networkx as create an empty graph object
import networkx as nx
G = nx.Graph()

# now build the graph by pair-wise comparing each owl profile
edges = {}
for name1, text1 in names_texts.items():
    for name2, text2 in names_texts.items():

        if name1 != name2:

            weight = text1.count(name2) + text2.count(name1)
            if weight > 0:
                G.add_edge(name1, name2, weight = weight)

# finally, let's show the size of the graph we built
print(G.number_of_nodes(), G.number_of_edges())
```

接下来，我使用了 Matplotlib 和 NetworkX 来快速可视化这个图：

```py
import matplotlib.pyplot as plt

# Define the node size proportional to the node degree
node_sizes = [100 * nx.degree(G, node) for node in G.nodes()]

# Define the edge width proportional to the edge weight
edge_widths = [G[u][v]['weight'] for u, v in G.edges()]

# Get positions for the nodes using a force layout
pos = nx.spring_layout(G, k = 0.6)

# Draw the nodes with labels
f, ax = plt.subplots(1,1,figsize=(10,10))

nx.draw_networkx_nodes(G, pos, node_size=node_sizes, node_color='lightblue', ax = ax)
nx.draw_networkx_labels(G, pos, font_size = 5, ax = ax)

# Draw the edges with widths proportional to the weights
nx.draw_networkx_edges(G, pos, width=edge_widths, ax = ax)

ax.axis('off')
```

![图片来源](img/a91c2550998c2d4a56b16d8cbb8f31c7.png)

然而，由于这个图是在 Python 中绘制的（只需几行代码），所以这个图相当混乱，所以我再次尝试，并在[Gephi](https://gephi.org)（如何做到这一点的教程即将推出）中可视化它。结果如下：

![图片来源](img/77086e53aa63e084164a9f33505f27f9.png)

我们得到的图在揭示这些伟大的猫头鹰物种如何形成更大的群体方面实际上非常有趣和有揭示性——即使我们是鸟类学家。最大的一个以欧洲鹰鸮为中心，主要包含生活在欧洲和亚洲的物种。我们可能还会看到另一个包含各种鸮鸟的大集群——结果证明鸮鸟是小型到中型的猫头鹰。我们还看到一个独立的图组件，包含各种袋鼠鸮，它们是澳大利亚和新西兰的栖息地猫头鹰，而右下角的网络集群主要包含在森林中常见的矮小猫头鹰，从热带雨林到干旱森林和山区。

虽然通过进行这次快速的知识图谱分析，我当然没有成为猫头鹰专家。然而，我确实比以前学到了更多关于猫头鹰的知识。

这也突显了网络分析和知识图谱在如何快速探索任何领域（从科学到艺术，从商业到人力资源）方面的力量，通过结合数据处理和可视化，并为更高级的分析步骤以及领域专家合作开辟空间。
