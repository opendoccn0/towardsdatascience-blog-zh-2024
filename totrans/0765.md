# 绘制奥斯卡获奖者之间的联系

> 原文：[`towardsdatascience.com/mapping-out-the-connections-of-oscar-winners-2690a571fe7e`](https://towardsdatascience.com/mapping-out-the-connections-of-oscar-winners-2690a571fe7e)

![图片](img/ec4ffe0528a2a764936aae7bca6e30e3.png)

在这篇简短的文章中，我使用公共维基百科数据、Python 编程和网络分析来提取和绘制奥斯卡获奖演员和女演员的网络。

*所有图片均由作者创作。*

## 1. 维基百科作为数据源

维基百科作为最大的免费、众包在线百科全书，在各个公共领域提供了极其丰富的数据源。其中许多领域，从电影到政治，都涉及各种网络层次，表达着不同类型的社会现象，如合作。由于即将到来的奥斯卡颁奖典礼，这里我展示了奥斯卡获奖演员和女演员的例子，说明了我们可以如何使用简单的 Python 方法将维基站点转换为网络。

## 2. 收集获奖者名单

首先，让我们看看例如[所有奥斯卡获奖演员的维基列表](https://en.wikipedia.org/wiki/Category:Best_Actor_Academy_Award_winners)是如何构建的：

![所有奥斯卡获奖演员的维基列表](img/dbcbb73af4e73f4184ca8c9e2f25667b.png)

[所有奥斯卡获奖演员的维基列表](https://en.wikipedia.org/wiki/Category:Best_Actor_Academy_Award_winners)

这个子页面很好地展示了所有曾获得奥斯卡奖并被授予维基个人资料的人（很可能是粉丝没有遗漏任何演员和女演员）。在本文中，我专注于表演，这可以在以下四个子页面中找到——包括主演和配角：

```py
urls = { 'actor'         :'https://en.wikipedia.org/wiki/Category:Best_Actor_Academy_Award_winners',
         'actress'       : 'https://en.wikipedia.org/wiki/Category:Best_Actress_Academy_Award_winners',
         'supporting_actor'   : 'https://en.wikipedia.org/wiki/Category:Best_Supporting_Actor_Academy_Award_winners',
         'supporting_actress' : 'https://en.wikipedia.org/wiki/Category:Best_Supporting_Actress_Academy_Award_winners'} 
```

现在，让我们编写一个简单的代码块，检查这四个列表中的每一个，并使用[urllib](https://docs.python.org/3/library/urllib.html)和[beautifulsoup](https://pypi.org/project/beautifulsoup4/)这两个包提取所有艺术家的名字：

```py
from urllib.request import urlopen
import bs4 as bs
import re

# Iterate across the four categories
people_data = []

for category, url in urls.items():

    # Query the name listing page and parse it
    sauce = urlopen(url).read()
    soup  = bs.BeautifulSoup(sauce,'lxml')

    # Search for all URLs - trick: we will see that all lists start with 'Academy Award for...' and then the category name
    # which will serve as a stop signal
    its_a_person = False
    for a in soup.find_all('a', {'href': re.compile('/wiki/')}):

        if 'Categories' == a.text:
            its_a_person = False

        if its_a_person:    
            people_data.append({'name'     : a.text, 
                                'category' : category})

        if 'Academy Award for Best ' + category.replace('_', ' ').title() == a.text:
            its_a_person = True 
```

当将这些数据转换为以下代码片段的 Pandas DataFrame 时，数据收集的结果如下：

```py
import pandas as pd
df = pd.DataFrame(people_data)
df
```

![奥斯卡获奖演员和女演员列表，包括主演和配角。](img/160eaa1d0d94deb7691e12024af4a0f2.png)

奥斯卡获奖演员和女演员列表，包括主演和配角。

## 3. 下载艺术家资料

一旦我们有了每个人的名字，我们就可以下载他们的完整资料——例如，使用[Wikipedia API](https://pypi.org/project/Wikipedia-API/)下载他们的维基页面全文或摘要。

让我们初始化 API：

```py
import wikipediaapi

wiki_wiki = wikipediaapi.Wikipedia('Oscar Network Project', 'en')
wiki_wiki = wikipediaapi.Wikipedia( 'en')
```

准备文件夹以存储数据，并将艺术家名字放入列表中：

```py
import os
folderout_1 = 'wiki_page_summary'
folderout_2 = 'wiki_page_content' 

if not os.path.exists(folderout_1):  os.makedirs(folderout_1)
if not os.path.exists(folderout_2):  os.makedirs(folderout_2)

names = df.name.to_list()
```

现在，让我们看看 API 是如何工作的，例如，当查询杰克·尼科尔森时：

```py
page = wiki_wiki.page('Jack Nicholson')
page.summary
```

这个代码块的结果是尼科尔森维基页面的摘要文本：

![杰克·尼科尔森的维基页面摘要。](img/e77805dcdd18e798d3312a493d177f91.png)

杰克·尼科尔森的维基页面摘要。

同样，我们还可以查询每位演员和女演员维基页面的全文。现在，使用这个，让我们快速编写一个循环，遍历所有艺术家名称，并保存他们的简介和全文：

```py
for idx, name in enumerate(names):

    if idx%10==0:
        print(idx)

    if not os.path.exists(folderout_2 + '/' + name ):

        page = wiki_wiki.page(name)

        fout = open(folderout_1 + '/' + name , 'w')
        fout.write(page.summary)
        fout.close()

        fout = open(folderout_2 + '/' + name , 'w')
        fout.write(page.text)
        fout.close() 
```

为了双重检查，运行以下代码单元格，应该会获取到 314 个资料：

```py
print(len(os.listdir(folderout_1)))
print(len(os.listdir(folderout_1)))
```

## 4. 构建网络

**快速回顾：** 首先，我们收集了主要演员和女演员的名单。然后，我从维基百科下载了每位艺术家的完整文本资料，其中包含他们生活和职业的详细描述。同时，这些文章绝不是标准化的词汇文章；可以合理假设，粉丝集体智慧和热情编辑他们喜爱的明星维基百科页面，结果产生了一个相对同质化的文章库。

这些文章，因此，据说是包括了这些明星的重大生活事件，包括他们的奖项，甚至更多，他们与其他名人（包括维基百科中出现的奥斯卡获奖演员和女演员）的各种遭遇。

现在我们已经到了这里：我的网络逻辑是计算每位艺术家的简介文本中提及奥斯卡获奖池中其他艺术家的次数。因此，这个网络中的节点是奥斯卡获奖艺术家，如果他们的简介相互引用，则它们之间有链接，连接强度与这些引用的数量成比例。

让我们用 Python 来看看这个！首先，将输入数据加载到字典中：

```py
names_texts = {}

for name in [f for f in os.listdir(folderout_2) if '.DS' not in f]:
    with open(folderout_2 + '/' + name) as myfile:
        names_texts[name] = myfile.read().split('External links')[0]

len(names_texts)
```

现在计算每个名称在每个简介文本中的出现次数，如果有超过 0 个匹配，则将两位艺术家的名称对添加到我们定义的[NetworkX](https://networkx.org/)图对象中：

```py
import networkx as nx

G = nx.Graph()

edges = {}
for name1, text1 in names_texts.items():
    for name2, text2 in names_texts.items():

        if name1 != name2:

            weight = text1.count(name2) + text2.count(name1)
            if weight &gt; 0:
                #print(name1, name2, weight)
                G.add_edge(name1, name2, weight = weight)

print(G.number_of_nodes(), G.number_of_edges())
```

这个代码块输出在奥斯卡网络中，我们有 307 个节点和 2,368 条边，这意味着有七位演员或女演员在图中没有与其他人相连，而其他人总共拥有超过 2000 个连接。

让我们首先使用最简单的内置绘图器来观察网络：

```py
nx.draw(G)
```

结果：

![奥斯卡网络，第一版。](img/a2bc7802f47e6f4f81323c462b0b6b4f.png)

奥斯卡网络，第一版。

它在视觉上并不吸引人；现在，我们真的能从这张图中推断出什么吗？让我们尝试使用 Matplotlib 底层命令调整 NetworkX 的视觉呈现，看看我们会得到什么：

```py
import matplotlib.pyplot as plt

f, ax = plt.subplots(1,1,figsize=(13,13))
node_degrees = dict(G.degree())
node_sizes = [v * 20 for v in node_degrees.values()]  
pos = nx.spring_layout(G, k = 1.4) 
nx.draw(G, pos, with_labels=True, node_size=node_sizes, alpha = 0.7)
```

![奥斯卡网络，第二版。](img/a046f57ad3fc27187cbb5e9b152df8da.png)

奥斯卡网络，第二版。

在这里，我们终于看到了一些结构；一些节点比其他节点有更多的连接（中心节点），而网络外围有许多弱连接的艺术家。

尽管如此，我们已经达到了目标——本文的目标是展示如何根据维基百科数据构建演员和女演员的网络，这正是我们刚刚获得的！最后，一个在[Gephi](https://gephi.org/)中单独创建的结束图，它将成为我下一篇文章的一部分，展示更多关于图的细节和洞察：

![奥斯卡网络，第三版](img/cbf1c4b96824d3973c1197d19379fc7c.png)

奥斯卡网络，第三版。
