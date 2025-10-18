# 利用图数据库的力量增强您的网络分析

> 原文：[`towardsdatascience.com/enhance-your-network-with-the-power-of-a-graph-db-82c6c838c0a8`](https://towardsdatascience.com/enhance-your-network-with-the-power-of-a-graph-db-82c6c838c0a8)

![](img/9fb2d6274aa8c1a5b9f3523f28e949f5.png)

## 内容

1.  **简介** *(如果您愿意可以跳过)*

1.  **设置与安装**

1.  **从 `networkx` 迁移到 Memgraph DB**

1.  **按特征值调整节点大小**

1.  **按特征值着色边**

1.  **下一步**

## 简介

到目前为止，我已经向您展示了在 Python 中创建完全交互式网络可视化的最便捷方法，代码量最少。

现在是时候更进一步了 – 将图数据库整合到我们的网络可视化中。

在这篇文章中，我向您介绍一个兼容 Python 的图数据库，**您可以在 5 分钟内设置好**。

它将允许您获得拥有图数据库的所有好处，同时：

+   允许您创建一个完全交互式的可视化，您可以点击节点和边来查看它们的属性，还可以拖放它们。

+   实现方便 – 不需要太多代码（如 Dash），但足够强大和灵活，适用于大多数用例。

+   与 Python 中常用的网络包兼容，如 `networkx`。

+   免费使用且开源。

如往常一样，这篇文章所附带的 Python 代码可以在这里找到：

> [bl3e967/medium-articles：我 Medium 文章的配套代码。（github.com）](https://github.com/bl3e967/medium-articles)

任何其他代码都将在这篇文章中提供，并且可以完全复制。

让我们开始吧。

*如果您也想找到一个快速便捷的 Python 软件包来生成交互式可视化，即使没有图数据库，请参阅以下文章：*

> [**绘制交互式网络图的两大最佳工具**](https://medium.com/@bl3e967/the-two-best-tools-for-plotting-interactive-network-graphs-8d352aa894d4)
> 
> [**用于可视化网络图的最新最佳 Python 软件包**](https://towardsdatascience.com/the-new-best-python-package-for-visualising-network-graphs-e220d59e054e)
> 
> [**用于图神经网络解释的交互式可视化**](https://towardsdatascience.com/an-interactive-visualisation-for-your-graph-neural-network-explanations-1ac79d8ddd0a)

*本文中使用的所有图片均由作者创作，除非另有说明。*

## 设置与安装

我们将要讨论的软件包叫做 **[Memgraph](https://memgraph.com/)**，这是一个带有我们需要的可视化功能的开源图数据库。

安装 Memgraph 有许多方法，我们将使用 [docker](https://memgraph.com/docs/getting-started) 来安装，这是默认且最简单的方式。

对于 **Linux** 和 **Mac** 用户：

```py
curl https://install.memgraph.com | sh
```

对于 **Windows** 用户，您可以使用

```py
iwr https://windows.memgraph.com | iex
```

### **但是！**

Windows 用户，我建议您使用 WSL（Windows Subsystem for Linux）在您的计算机上模拟 Linux，然后使用 Linux 安装命令。

我建议这样做，因为我们需要安装的一些其他依赖项在 Linux 上安装比在 Windows 上更容易（相信我，我试过两种方法）。

设置 WSL 的步骤可以在本文末尾找到，并且来自微软的说明在这里：[安装 WSL | 微软学习](https://learn.microsoft.com/en-us/windows/wsl/install)

最后，我们还需要一些其他依赖项：

```py
pip install --user pymgclient
pip install gqlalchemy
pip install networkx
```

`gqlalchemy`是连接 Memgraph DB 和 Python 的包，而`pymgclient`是这个依赖项，也是 Windows 上难以安装的包。

## **从 Networkx 迁移到 Memgraph DB**

首先，我们将探讨如何使用`gqlalchemy`将`networkx`图数据迁移到 Memgraph。其他格式也受支持，例如`torch_geometric`对象，我们将在后面的文章中介绍。支持的完整格式列表可以在这里找到：

> [数据迁移（memgraph.com）](https://memgraph.com/docs/data-migration)

### 虚拟数据

首先，我们使用`networkx`模拟一个虚拟图：

```py
def get_new_test_digraph(num_nodes:int=50):
    test_graph = nx.scale_free_graph(n=num_nodes, seed=0, alpha=0.5, beta=0.2, gamma=0.3)

    # append node properties
    nx.set_node_attributes(
        test_graph, dict(test_graph.degree()), name='degree'
    )
    nx.set_node_attributes(
        test_graph, 
        nx.betweenness_centrality(test_graph),
        name='betweenness_centrality'
    )

    for node, data in test_graph.nodes(data=True):
        data['node_identifier'] = str(uuid.uuid4())
        data['feature1'] = np.random.random()
        data['feature2'] = np.random.randint(0, high=100)
        data['feature3'] = 1 if np.random.random() > 0.5 else 0

    # append edge properties
    for _, _, data in test_graph.edges(data=True):
        data['feature1'] = np.random.random()
        data['feature2'] = np.random.randint(0, high=100)

    return test_graph
```

我们最终将得到一个无标度网络的模拟有向图。

实例化我们的测试图给我们以下静态、简单的图：

```py
import networkx as nx

test_graph = get_new_test_digraph() # default 50 nodes
nx.draw(test_graph)
```

![作者提供的图像。使用 networkx 默认绘图方式绘制的我们的虚拟图的静态图。](img/542914e7ce77d41d2b05594065fe085c.png)

作者提供的图像。使用 networkx 默认绘图方式绘制的我们的虚拟图的静态图。

我们为每个节点添加以下属性：

+   `node_identifier`：一个`uuid`，用于唯一标识每个节点

+   `feature1`：一个在 0 和 1 之间均匀分布的模拟特征。

+   `feature2`：一个在 0 到 100 之间的整数值的模拟特征。

+   `feature3`：一个布尔特征，可以是 0 或 1。

+   `betweenness_centrality`：通过一个节点经过的最短路径的数量（使用最小-最大缩放归一化）。

+   `degree`：边的数量

同样，我们为边添加与节点相同的定义的属性`feature1`和`feature2`。

现在，让我们继续创建一个使用图数据库的交互式可视化。

### 将数据导出到 Memgraph

我们定义以下函数，该函数将给定的`networkx`图对象导出到我们的 Memgraph 数据库中。

```py
from gqlalchemy import Memgraph
from gqlalchemy.transformations.translators.nx_translator import NxTranslator

def export_nx_to_memgraph(g:nx.Graph, db:Memgraph):
    translator = NxTranslator()
    for query in list(translator.to_cypher_queries(g)):
        db.execute(query)
```

然后，我们可以运行以下代码来导出我们的`test_graph`实例。确保 Memgraph 正在 docker 中运行。

```py
memgraph = Memgraph() # get memgraph connection
memgraph.drop_database() # start from clean slate, empty the db.Why Use a Graph Database?

export_nx_to_memgraph(test_graph, memgraph)
```

我们在我们的浏览器中转到`localhost:3030`以找到我们的 Memgraph Lab 实例。

![Memgraph UI 的截图](img/beede43ae03e6881b3dbc4c29ab129df.png)

Memgraph UI 的截图

我们可以在“Cypher 编辑器”标签中运行[Cypher 查询](https://en.wikipedia.org/wiki/Cypher_(query_language))；运行以下

```py
MATCH (n) - [r] -> (m)
RETURN n, r, m
```

将返回我们图中的所有节点和边。

![Memgraph UI 的标注截图。节点/边属性为蓝色，物理按钮为红色，物理引擎参数为绿色。](img/189c5d6b99e54f967c740261ba6d860b.png)

标记的 Memgraph UI 截图。节点/边属性为蓝色，物理按钮为红色，物理引擎参数为绿色。

这为我们提供了一个完全交互式的网络可视化，您可以在其中：

+   点击一个节点或边，以在右侧显示属性显示（高亮蓝色）

+   点击左下角的“物理”按钮以激活显示的力导向图物理引擎（高亮红色）

+   通过点击右侧的齿轮符号（高亮绿色）来更改物理引擎参数

但我们不能就此止步。

我们希望通过为每个节点和边着色和调整大小，根据它们在我们数据科学项目中的重要性来使我们的可视化更具信息量。

让我们看看我们能为一些假设用例做些什么。

## 根据特征值调整每个节点的大小

假设我们的任务是识别可能产生大量垃圾内容的欺诈社交网络账户，并且我们的假设是它们将在我们的网络中充当中心节点（即，它们将努力连接尽可能多的账户以发送垃圾信息）。

可以考虑使用介数中心性来挑选出这样的账户——值越高，它们的重要性就越大。

对于我们的可视化，我们希望根据这个指标来调整节点的大小，使得充当中心节点的节点将比其他节点更大。

我们通过 Memgraph 会话中的“图形样式编辑器”标签来完成此操作：

![Memgraph UI 中的图形样式编辑器标签，高亮红色。](img/7ec5098b14261536a623e1f89824e443.png)

在 Memgraph UI 中，按 Tab 键进入图形样式编辑器，高亮红色。

在这里，我们可以使用 Memgraph 的[图形样式脚本语言（memgraph.com）](https://memgraph.com/docs/data-visualization/graph-style-script)创建符合我们需求的自定义可视化样式，我发现它相当容易且直观学习。

我们需要做的是告诉图形可视化，“*如果一个节点具有属性* `betweenness_centrality`，*根据其值调整大小。*”

```py
@NodeStyle HasProperty(node, "betweenness_centrality") {

  // The minimum size of a node
  Define(minSize, 2)

  // The maximum size of a node
  Define(maxSize, 100)

  // By how much to scale the node size
  Define(scalingFactor, Sub(maxSize, minSize))

  // Compute nodeSize = minSize + betweenness_centrality * (maxSize - minSize)
  Define(
    nodeSize, 
    Add(
      Mul(Property(node, "betweenness_centrality"), scalingFactor),
      minSize
    )
  )

  // Set the node size according to our computation
  size: nodeSize

}
```

这段代码给出了以下结果：

![Memgraph UI 中的样式比较。默认节点大小样式（左），以及根据介数中心性调整的节点大小（右）](img/e90cbe1f7bcd766e24b0ee91054a80f9.png)

Memgraph UI 中的样式比较。默认节点大小样式（左），以及根据介数中心性调整的节点大小（右）

您现在可以使用“保存样式”将此样式保存下来，以便在其他查询中使用。您也可以在保存时将其设置为默认样式。当您想要为不同的分析/特征工程/数据探索使用不同的样式选项时，这很方便。

您需要使用“应用”按钮来应用您对样式的任何更改。

![包含加载和保存样式按钮（红色）以及应用更改到可视化按钮（绿色）的图形样式表。](img/826e77dcde8b54cc9cba812c169dcb25.png)

图形样式表带有加载和保存样式的按钮（红色），以及应用更改到可视化的按钮（绿色）

## 根据特征值着色边缘

现在，让我们假设我们的假设特征`feature1`在边上是上游异常检测模型生成的概率得分。

任何接近 1 的值的边都是意外的连接，你想要检查哪些节点适用以及它们连接到谁。

我们的推理是，垃圾邮件账户通常连接到随机选择的账户，并且没有真正的理由一开始就连接。

我们可以从检查所有得分大于 0.9 的边开始。

+   为了使识别这样的边更直观，我们将它们涂成红色。

+   此外，类似于我们对边的处理，我们希望对于超过 0.9 的边使用更粗的线条，以便它们在视觉上从其他边中脱颖而出。

```py
 @EdgeStyle HasProperty(edge, "feature1") {

  // declare our threshold variable
  Define(maxThreshold, 0.9)  

  // Flag any edges that have values exceeding threshold as red, else black.
  Define(edgeColor, 
      If(
        Greater(Property(edge, "feature1"), maxThreshold), 
        red,
        black
      )
    )

  // Thicken any edges that have values exceeding threshold.
  Define(edgeWidth,
    If(
        Greater(Property(edge, "feature1"), maxThreshold), 
        2,
        0.5
      )
  )

  color: edgeColor
  color-hover: Lighter(edgeColor)
  color-selected: Darker(edgeColor)
  width: edgeWidth

}
```

我们可以编写这个简单的边缘样式来生成下面的图表：

![我们的网络中，异常连接的边被涂成红色。](img/9fb2d6274aa8c1a5b9f3523f28e949f5.png)

我们的网络中，异常连接的边被涂成红色。

我们立即看到，许多意外的连接都集中在图表右侧大节点的邻近区域。

这立即为我们提供了一个有趣的洞察，我们可以据此进行垃圾邮件账户检测项目的开发。

注意，这些都是假设场景，底层数据都是随机生成的。

## 下一步

现在你已经设置了 Memgraph，并且已经设置了基本的可视化样式，现在是时候让你自己释放这个工具的真正潜力了。

你已经看到了一个示例，展示了具有图形数据库后端的完全交互式可视化对于数据科学家是多么有用。为什么不进一步探索 Memgraph 并尝试以下操作：

1.  尝试运行从 Python 执行的[Cypher 查询](https://memgraph.com/docs/client-libraries/python#query-the-database)，并可视化那些仅使用 Python 本身无法实现的复杂子网络，例如时序图或大型异构网络。

1.  使用图形样式编辑器创建自定义样式，以适应你的不同 EDA 用例、特征工程或子网络。

1.  在这里探索我们在这篇文章中没有涵盖的不同样式选项：[Memgraph Lab 中的数据可视化](https://memgraph.com/docs/data-visualization)，或者关注我的下一篇文章，它将涵盖数据科学家常用的用例。

如果你有任何特定的用例想要看到，请在评论部分留下你的建议。

如果你喜欢这篇文章，请帮助我们作者，给我们尽可能多的点赞（最多 50 个！）。

## 附录

### 设置 WSL

简单地打开`cmd`或`powershell`，使用以下命令安装 WSL：

```py
wsl --install
```

你可以通过在`cmd`或`powershell`中输入命令`wsl`来激活它。

Windows 上的 Docker 安装应该已经与 WSL 兼容，如果不兼容，请前往`设置 > 通用 > 使用基于 WSL2 的引擎`。这将允许你在 WSL 环境中使用 Docker，并使你能够使用 Linux 安装命令。
