# 将宝可梦世界进行映射：基于栖息地的相遇网络分析

> 原文：[`towardsdatascience.com/mapping-the-pok`](https://towardsdatascience.com/mapping-the-pok)

![由 Michael Rivera 在 Unsplash 上的照片](img/97805221787c786148bb9ef7fd9b525b.png)

图片由[Michael Rivera](https://unsplash.com/@gojomike?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上提供

## 简介

网络分析是一种强大而直接的方法，可以有意义地理解各种实体的关系、连接和分组。从社交媒体的角度来看，人们可以使用网络分析来了解哪些个人资料具有最有意义的连接；一家电子商务公司可以利用其网络分析来了解产品之间的浏览关系；一家公司可以通过分析电子邮件往来了解哪些团队经常合作，等等！如果你正在处理的数据类似于网络，那么无疑可以应用网络分析。

本文将介绍通过 Python 进行网络分析，你可以从网络分析中获得的一些实用见解，以及一个与热门电视和游戏系列《宝可梦》相关的有趣项目！

## 什么是网络分析

![由 DALL-E 生成的图像](img/b7783f40c0f0b53bac2653a27cf469ea.png)

由 DALL-E 生成的图像

注意，关于这个主题有几种定义；然而，*健康心理学和行为医学*杂志有一篇文章，其中包含一个定义，总结了我们在本文中将如何执行网络分析（NA）的视角：

> 网络由变量（节点）之间关系（边）的图形表示组成。网络分析提供了估计复杂关系模式和网络结构的能力，可以通过分析网络结构来揭示网络的核心特征。[1]

换句话说，NA 是一种数学驱动的可视化方法，它允许人们理解数据集中观察到的复杂关系。可视化本身是一组*节点*，这些节点通过线条相互连接。*节点*可以代表人、地点、动物、产品等。连接它们的线条代表两个*节点*之间存在的某种关系。这些也被称为*边*。除了可视化之外，我们还可以使用各种算法和度量来了解哪些*节点*最中心化，哪些*边*在*节点*之间创建了最多的连接，并在我们的主网络中隔离子网络（或社区）。

## 在 Python 中入门

首先，我们将导入 Networkx 库，创建一个 Networkx 图对象，并使用虚构数据创建一个网络图。如果你正在跟随本文，并且尚未安装这些库，请确保安装本文中提到的任何库。请查看下面的图像：

```py
import networkx as nx

G = nx.Graph()
G.add_edges_from([('A', 'B'), ('A', 'C'),('A','D'),('C','E'),
                  ('C','F'),('B','H'),('H','I'),('D','J'),
                  ('A','K'),('D','K'),('B','I'),('J','A'),
                  ('F','E'),('G','C'),('G','E')])

nx.draw(G, with_labels=True,node_color='lightblue', font_color='black', font_weight='bold')
```

![由作者提供的图像](img/97e88d86e94c30b62ae96fd24e289a11.png)

图片由作者提供

你对这个图有什么观察？让我们从基础开始。蓝色圆圈内的字母代表我们数据中的节点。相互连接的线条是边。从更实际的角度来看，让我们假设这些数据代表一个社交媒体网站。节点可以代表个人资料，而边可以代表社交媒体上通过边连接的两个个人资料作为朋友。

现在我们已经了解了基础知识，让我们更进一步。哪些节点或边是最重要的？有没有一种方法可以量化节点或边的的重要性？从这张图来看，我们能否轻易地指出任何子网络或社区？让我们深入探讨以下这些概念。

### 亲近中心性

我们如何确定一个节点的重要性？一种方法是用称为亲近中心性的度量。NetworkX 文档将节点（u）的亲近中心性定义为：

> 所有 n-1 个可达节点到 u 的平均最短路径距离的倒数。[2]

![来自 NetworkX 文档中 closeness_centrality 方法部分的图片](img/928196e62761a824876d179ce19a85bc.png)

来自 [NetworkX 文档](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.closeness_centrality.html#networkx.algorithms.centrality.closeness_centrality) 中 closeness_centrality 方法部分的图片

换句话说，具有最高亲近中心性得分的节点是在你不得不从任何给定节点到另一个节点平均穿越时，你将经过最多的节点。

从社交媒体的角度来考虑这个问题。假设你是一名试图吸引尽可能多粉丝的网红。你希望尽可能多地建立联系，而实现这一目标的一种方式可能是与其他特定领域内具有高度中心性的个人建立联系，这些联系对你来说是有意义的。追求这些*中心*联系将最大化你个人资料的可见度，因为你更有可能被推荐为朋友或与其他众多个人建立联系。

回顾我们上面的模拟网络，哪个节点具有最高的亲近中心性得分？我认为*节点 A*具有最高的亲近中心性得分，因为它似乎位于所有其他节点的中心。让我们使用 Python 中的 _closeness*centrality* 方法来检索以下得分：

```py
nx.closeness_centrality(G)
```

![作者提供的图片](img/610cc4944ed3b667ca6db6d3a7e9cfc1.png)

作者提供的图片

### 边介数中心性

之间的一些连接或*边*是否比其他连接更相关？回顾我们的图，是否有任何边突出？A ~ B 和 A ~ C 的边突出，因为它们连接了特定的节点簇。回到我们关于量化重要性的原始观点，我们可以通过称为*边介数中心性*的度量来实现这一点。NetworkX 如下定义：

> 边 𝑒 的介数中心性是所有成对最短路径通过 e 的分数之和 [3]

![来自 NetworkX 文档中 edge_betweenness_centrality 方法部分的图片](img/323468b0128b4466e3418cb44e981758.png)

来自 [NetworkX 文档](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.edge_betweenness_centrality.html) 中 edge_betweenness_centrality 方法部分的图片

更实际地说，边的边介数中心性越高，在查看所有节点之间的最短路径时，它被遍历的次数就越多。它们是我们网络中保持连接的关键桥梁。

让我们考虑另一个现实世界的例子，说明边介数中心性如何有用。假设你正在查看来自各种实体之间交易的资金数据。你将此数据制成网络，代表各种实体，边代表经常相互交易的实体。通过查看具有最高边介数中心性的边，你实际上会发现连接这个准金融系统的关键连接。从某种意义上说，可以了解哪些实体或机构具有最大的影响力，因为移除它们可能会破坏资金流动。

我们如何计算边介数中心性？回到我们的原始示例，我们可以使用 NetworkX 的 _edge_betweenness*centrality* 方法。让我们看看我对边 A~B 和 A~C 的判断是否正确。

```py
nx.edge_betweenness_centrality(G)
```

![由作者提供的图片](img/72ccc90c1124d7f47296a1cdc0ed5fe3.png)

由作者提供的图片

### 社区

虽然我们的图非常易于阅读且相对较小，但现实世界的数据往往非常稳健且庞大（通常称为大数据）。这可能会使网络图非常大且难以阅读。因此，查看网络中的网络或社区可能会有所帮助*.*

使用我们的图，可能很容易看出哪些节点簇代表一个社区，例如节点 H、I 和 B。然而，为了在真实数据上正确缩放，我们需要算法化地进行；因此，我将引导读者了解 Girvan-Newman 算法。

NetworkX 文档详细阐述了该算法的工作原理：

> Girvan-Newman 算法通过逐步从原始图中移除边来检测社区。在每一步中，算法移除“最有价值”的边，传统上是最高的介数中心性边 [4]

如前所述，此算法是迭代的；因此，当我们实现它时，我们将逐步逐个移除具有最高边介数中心性的边，直到我们得到一个用肉眼就能看懂的社区图。有效使用此算法的关键是不要创建太多没有意义的社区，同时另一方面，也不要创建太多社区，这实际上会在我们的数据中产生更多噪声。

再次，让我们用 Python 来实现这个功能。这将涉及更多步骤，但我们会逐步分解。首先，我们将导入 Pyvis 和 Matplotlib，因为我希望这些图表更美观且可定制。Pyvis 库与 NetworkX 创建的 Network graph 对象协同工作，使我们能够创建看起来更好的网络图。Matplotlib 将被用来为社区创建颜色图。使用这些库，我们将主要遍历我们图中的所有节点，根据我们识别的它们所在的社区进行着色。

我们将使用 NetworkX 中的 girvan_newman()函数来找到数据中的社区。这里的关键功能是，此函数返回一个迭代器。因此，我们将使用 Python 中的*next()*函数来遍历算法识别的社区。回顾我们的网络图，我个人看到三个不同的社区，所以我们将迭代三次。请注意，在现实世界的数据中，这可能需要一些尝试和错误。

最后，请注意，我们的最终结果是包含一个小部件的 HTML 文件，允许用户更改我们图中的一些元素。如果你在跟随，一定要享受这个过程！

```py
from networkx.algorithms.community import girvan_newman
from pyvis.network import Network
import matplotlib.pyplot as plt
import matplotlib.colors as mcolors

# Apply the Girvan-Newman algorithm
communities = girvan_newman(G)
# Get the first set of communities
first_level_communities = next(communities)
second_level_communities = next(communities)
third_level_communities = next(communities)

# Convert to a list of sets
communities_list = [list(community) for community in second_level_communities]

# Create a Pyvis network
net = Network(notebook=True)

# Add nodes with community information
color_map = plt.get_cmap('viridis')

colors = [mcolors.rgb2hex(color_map(i / len(communities_list))) for i in range(len(communities_list))]
for i, community in enumerate(communities_list):
    for node in community:
        net.add_node(node, label=str(node), color=colors[i])

# Add edges
for edge in G.edges():
    net.add_edge(edge[0], edge[1])

# # Enable buttons for interactive customization
net.show_buttons(filter_=['nodes', 'edges', 'physics'])

# # Save the network as an HTML file
net.show("network_graph.html")
```

![由作者提供的图片](img/eae0330a1e7a962688062aac3c92dca7.png)

由作者提供的图片

上述社区有意义吗？我认为是的！注意边 A~B 和 A~C 是连接社区的关键边。再次提醒，你可以尝试调整并观察在添加更多或更少的网络时，使用 Girvan-Newman 算法会发生什么。

## 宝可梦网络

是时候开始我们的宝可梦项目了！在这个项目中，我们将查看宝可梦游戏系列的数据。如果你对宝可梦不熟悉，特别是游戏系列，不用担心；我会在下面简要介绍。宝可梦世界由被称为宝可梦的人和生物组成。其中一些人，被称为训练师，会捕捉、养育并与其他训练师战斗宝可梦。这是游戏系列的一个重要部分。在游戏中，宝可梦可以在许多栖息地被发现，如水、草地、森林、洞穴等。在这个项目中，我们将基于宝可梦在游戏中的栖息地构建宝可梦的网络分析。

### 数据

对于数据，我们将使用[PokeAPI](https://pokeapi.co/)，它几乎包含了与宝可梦游戏相关的所有数据点。在这个项目中，我们将主要对*encounters*端点感兴趣，它将提供我们可以在游戏中找到某个宝可梦的位置。使用这些信息，我们可以合并并创建多个宝可梦之间的连接，从而创建一个网络！

目前，有数千种宝可梦可供选择；然而，每个游戏通常只包含来自单一世代和一些来自前几代的宝可梦。这可能会使我们的网络偏向于早期世代的宝可梦，因为它们可能会在后续游戏中继续出现。让我们看看一款游戏的数据以及我童年的最爱——宝可梦水晶版。这款游戏包含第一代和第二代的宝可梦，因此我们将首先导入这些世代的宝可梦名称。我创建了一个函数，通过使用 *generation* 端点方便地导入按世代划分的宝可梦列表。接下来，我们将遍历第一代和第二代的所有宝可梦名称，并从 *encounters* 端点提取各种详细信息，以创建一个主数据框。我们将从数据框中隔离出宝可梦水晶版的详细信息。最后，我们将执行自连接以创建一个数据框，其中每行包含在至少一个共同栖息地中找到的两个宝可梦，以及一个 _num_of*habitats* 列，显示宝可梦组合在多少个共同栖息地中被找到。当我们构建网络分析对象时，最终的输出格式将非常重要。为了方便起见，我已经将此工作流程汇总为以下三个函数！

```py
import requests
import pandas as pd

def get_pokemon_by_gen(gen):
  try:
    url = f'https://pokeapi.co/api/v2/generation/{gen}/'
    response = requests.get(url)
    data = response.json()
    pokemon_list = [pokemon['name'] for pokemon in data['pokemon_species']]
  except:
    print(f'Generation {gen} does not exist.')
  return pokemon_list

def import_pokemon_multi_gen(gen_list):
  pokemon_list_for_df = []
  location_area_list = []
  version_details_list = []

  poke_lists = []
  for gen in gen_list:
    pokemon_list = get_pokemon_by_gen(gen = gen)
    poke_lists.extend(pokemon_list)

  for pokemon in poke_lists:
    encounter_url = f'https://pokeapi.co/api/v2/pokemon/{pokemon.lower()}/encounters'
    response = requests.get(encounter_url)
    encounter_data = response.json()
    for encounter in range(len(encounter_data)):
      location = encounter_data[encounter]
      location_name = location['location_area']['name']
      version_details = location['version_details']
      for version in range(len(version_details)):
        version_name = version_details[version]['version']['name']
        pokemon_list_for_df.append(pokemon)
        location_area_list.append(location_name)
        version_details_list.append(version_name)

  master_pokemon_df = pd.DataFrame({'Pokemon': pokemon_list_for_df,
                                  'Location_Area': location_area_list,
                                  'Location_Version': version_details_list})
  return master_pokemon_df

def create_pokemon_edgelist_df(pokemon_df):
  # Self-join to create pairs of Pokemon and count common habitats
  common_habitats_edges = (
      pokemon_df.merge(pokemon_df_crystal, on='Location_Area', suffixes=('_1', '_2'))  # Self-join on Location_Area
      .query('Pokemon_1 != Pokemon_2')  # Exclude pairs of the same Pokemon
      .groupby(['Pokemon_1', 'Pokemon_2']).size().reset_index(name='num_of_habitats')  # Count unique habitats for each pair
  )

  # Rename columns
  common_habitats_edges.columns = ['pokemon_1', 'pokemon_2', 'num_of_habitats']

  # Drop Duplicates
  common_habitats_edges['pair'] = common_habitats_edges.apply(lambda row: tuple(sorted([row['pokemon_1'], row['pokemon_2']])), axis=1)
  common_habitats_edges = common_habitats_edges.drop_duplicates(subset='pair').drop(columns='pair')
  common_habitats_edges = common_habitats_edges.reset_index(drop=True)

  return common_habitats_edges
```

```py
master_pokemon_df = import_pokemon_multi_gen(gen_list = [1,2])
pokemon_df_crystal = master_pokemon_df[master_pokemon_df['Location_Version'] == 'crystal']
pokemon_edgelist = create_pokemon_edgelist_df(pokemon_df = pokemon_df_crystal)
pokemon_edgelist.head()
```

![由作者提供的图片](img/c3742616aa4ecfbc78409cc1b6611bb3.png)

由作者提供的图片

### 构建网络

我们已经回顾了在 Python 中构建网络图以及我们可以对其执行的各种度量。现在，我们将将我们的工作合并到一个单一的对象中，该对象接受类似于上面的 DataFrame，并执行端到端的网络分析。

这个网络分析对象将具有以下方法：

+   创建一个 NetworkX 图对象

+   返回我们讨论过的排序后的中心性分数 DataFrame

+   使用给定的 Girvan-Newman 社区数量构建 Pyvis 网络图。

+   包含一个逻辑，根据节点的连接数调整节点大小

对于本节，我期望读者至少对面向对象编程（OOP）有入门级的理解。如果你对 OOP 不熟悉，不用担心；我们将逐个部分介绍这个对象，如果你跟着代码一起做，我想你会发现你甚至没有意识到就学会了 OOP！

### 初始化函数

就像任何对象一样，我们将从初始化函数开始，当创建新对象时会被调用。这里我们将设置我们的初始属性，特别是我们称之为 edgelist_df 的部分。之前，我们创建了一个名为 _common_habitats*edges.* 的 DataFrame。这个 DataFrame 实际上是我们所称的 Pandas 边列表格式。我们可以使用这种格式的 DataFrame 通过 from_pandas_edgelist 方法创建一个 NetworkX 图对象，我们将在构建第一个方法时讨论这个方法。其余的属性保留用于网络图，这个对象将能够创建。

```py
class NetworkGraph():
  def __init__(self,edgelist_df,width,height,bgcolor,font_color):

    self.edgelist_df = edgelist_df
    self.width = width
    self.height = height
    self.bgcolor = bgcolor
    self.font_color = font_color
    self.G = None

    ## Centrality DFs
    self.betweenness_df = None
    self.closeness_df = None

    ## Communities
    self.community_map = None
```

### `_create_network_graph*object*` 方法

此方法将使用我们的 edgelist_df 属性创建一个 NetworkX 图对象。它还将检索我们之前讨论过的边介数和接近中心性得分，并以 DataFrame 的格式返回。这将方便我们快速提取这些得分用于我们的节点和边。你可能会看到我们尚未审查的内容：节点度数。节点度数代表节点与其他节点之间的所有连接。我们将使用这些度数得分来调整我们节点的大小。换句话说，连接更多的节点在我们的最终网络图中将更大。

```py
 def community_graph_html(self,num_communities,html_filename):
    if self.G == None:
      raise ValueError("Network graph object not created yet.")
    else:

      # Get communities at the specified level
      communities = get_communities_at_level(G = self.G, level = num_communities)

      # Assign community IDs to nodes
      community_map = {}
      for community_id, community in enumerate(communities):
          for node in community:
              community_map[node] = community_id
      self.community_map = community_map

      # Create a PyVis network
      net = Network(notebook=True)
      net.from_nx(self.G)

      # Get a colormap from matplotlib
      cmap = plt.get_cmap('tab20')
      norm = mcolors.Normalize(vmin=0, vmax=len(communities)-1)

      # Customize node properties
      for node in net.nodes:
          node_id = node['id']
          community_id = community_map[node_id]
          color = mcolors.rgb2hex(cmap(norm(community_id)))  # Convert colormap value to hex color
          node['color'] = color
          node['size'] = self.G.degree[node_id]  # Scale size for better visibility

      net.show_buttons(filter_=['nodes', 'edges', 'physics'])

      # Generate and show the network graph
      net.show(html_filename)
```

### community_graph_html 方法

最后，我们有 community_graph_html 方法。除了创建一个网络图，它还将使用 Girvan-Newman 算法识别的社区对节点进行着色编码。如前所述，该算法是迭代的，因此我们必须通过试错来确定多少社区是有意义的。在这一步，我们还将填充 community_map 属性。这将代表我们网络中所有宝可梦及其对应社区的字典。

### 整合一切

我们的数据已经导入，我们的网络对象已经创建。让我们通过回顾节点（宝可梦）和边（宝可梦之间的连接）的最高接近性和边介数中心性得分来开始我们的网络分析。

```py
pokemon_na = NetworkAnalysis(edgelist_df = pokemon_edgelist,width = "100%",height = "1200px",bgcolor = 'white',font_color = 'black')
pokemon_na.create_network_graph_object()
```

### 中心性

```py
pokemon_na.closeness_df.sort_values(by='centrality',ascending = False).head()
```

![作者提供的图片](img/8aa221306f962f3ceb46b4a241c952c0.png)

作者提供的图片

Magikarp 是我们最中心的节点。在我们的上下文中，这意味着它有很高的倾向与游戏中的几乎所有其他宝可梦处于同一栖息地。对于列表中的下一个四个宝可梦来说，情况也是如此。对于在宝可梦水晶版游戏中花费无数小时的人来说，这并不令人惊讶。宝可梦 Magikarp 几乎可以在游戏中的每个水域栖息地找到。此外，像 Rattata 这样的宝可梦几乎在所有类似草的栖息地中都能遇到。不出所料，这两只宝可梦在我们的中心性得分列表中位居前列。

### 边介数

```py
pokemon_na.betweenness_df.sort_values(by='centrality',ascending = False).head()
```

![作者提供的图片](img/1b336bb24a66c3f27faefb32fdb394a2.png)

作者提供的图片

顶边介数中心性得分异常低。这立刻让我意识到这个网络极其互联，没有任何一条边能将一个社区连接到另一个社区。在寻找我们数据中的社区时，这可能会成为一个问题。尽管有这个洞见，让我们来看看最高得分。再一次，这正是在这里我的个人领域知识可以发挥作用的地方。我知道宝可梦系列中的 Swinub、Sneasel、Jynx 和 Delibird 只存在于宝可梦水晶版游戏中的特定洞穴中。Golbat 也存在于这个洞穴和游戏中的几个其他栖息地。因此，这些*Golbat 边*代表了连接其他四个宝可梦和整个网络的桥梁。

### 可视化网络和寻找社区

我们终于到了我们都期待的时刻。是时候可视化我们的宝可梦网络图了。我们将使用之前创建的 create_network_graph_object；然而，我们必须指定一个特定的社区数量。根据我们的边介数结果，我们可能看不到很多不同的社区。因此，我们将通过 Girvan-Newman 算法将我们的数据分为两个社区。请注意，我将 num_communities 参数设置为 *一个* 来这样做。如果您在跟随，在 HTML 文件中创建此函数的图像下方有几个小部件。请确保尝试不同的选项以优化图形的美观性！

```py
pokemon_na.community_graph_html(num_communities=1,html_filename='Pokemon_comm_graph.html')
```

![由作者提供的图片](img/0b671162dcf30cef17d6e9ee63ce9fa8.png)

由作者提供的图片

如我所料，我没有在这个图中看到很多不同的社区。还记得之前提到的 Golbat 边吗？有趣的是，如果你仔细观察图的右上角，算法实际上确实将这四个连接作为一个单独的社区分组。

另一方面，注意如何看到魔鲶是最大的节点，并且看起来是最中心的。这无疑反映了魔鲶节点的高中心性得分。

如果我在这里停止我们的分析，那将是对读者的一种不公。从我的角度来看，这个图很嘈杂，很难得出任何见解。让我们尝试通过宝可梦的常见栖息地连接在上百分位数中过滤我们的数据。我们将利用 numpy 通过百分位数逻辑进行过滤，并创建一个新的网络分析。

经过一些尝试和错误，我过滤了至少在上 90% 百分位数中的共同栖息地边。这是图形变得更容易阅读的甜蜜点。此外，我添加了一个额外的社区，看看数据会怎样，因为图形仍然没有显示出更多的额外不同社区。我敦促读者尝试调整社区数量，以探索数据是如何被划分的！

```py
import numpy as np
pokemon_edgelist_filtered = pokemon_edgelist[pokemon_edgelist.num_of_habitats > np.percentile(pokemon_edgelist.num_of_habitats, 90)].reset_index(drop=True)

pokemon_na = NetworkAnalysis(edgelist_df = pokemon_edgelist_filtered,width = "100%",height = "100%",bgcolor = 'white',font_color = 'black')
pokemon_na.create_network_graph_object()
pokemon_na.community_graph_html(num_communities=2,html_filename='Pokemon_comm_graph_filtered.html')
```

![由作者提供的图片](img/32d9eb16e7e4f4e2d7f6bc27722aa406.png)

由作者提供的图片

## 结论

我希望您喜欢我对网络分析的看法，并享受探索宝可梦世界的乐趣！网络分析提供了无限的可能性，以及只有通过这个故事中讨论的技术才能获得的独特见解。不要害怕在另一组数据上尝试这一点！

* * *

*如果您喜欢这个故事，请在这里[关注我](https://medium.com/@jaingle77)，以获取更多关于数据科学、Python、机器学习、金融、A/B 测试等内容的故事！*

* * *

*[BSD 3-Clause "New" or "Revised" License](https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md)*

*版权所有 © 2013–2023 Paul Hallett 和 PokéAPI 贡献者 ([`github.com/PokeAPI/pokeapi#contributing`](https://github.com/PokeAPI/pokeapi#contributing))。宝可梦和宝可梦角色名称是任天堂的商标。*

*版权所有。*

* * *

### 参考文献

1.  *Hevey, David. "网络分析：简要概述与教程。" 美国国家医学图书馆，健康心理学与行为医学，2018 年 9 月 25 日，[www.ncbi.nlm.nih.gov/pmc/articles/PMC8114409/。(http://www.ncbi.nlm.nih.gov/pmc/articles/PMC8114409/)*

1.  NetworkX. (n.d.). 亲近度中心性. In *NetworkX 文档*. Retrieved June 11, 2024, from [`networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.closeness_centrality.html#networkx.algorithms.centrality.closeness_centrality`](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.closeness_centrality.html#networkx.algorithms.centrality.closeness_centrality).

1.  NetworkX. (n.d.). 边界介数中心性. In *NetworkX 文档*. Retrieved June 11, 2024, from [`networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.closeness_centrality.html#networkx.algorithms.centrality.closeness_centrality`](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.edge_betweenness_centrality.html).

1.  NetworkX. (n.d.). Girvan-Newman. In *NetworkX 文档*. Retrieved June 11, 2024, from [`networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.centrality.closeness_centrality.html#networkx.algorithms.centrality.closeness_centrality`](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.community.centrality.girvan_newman.html).
