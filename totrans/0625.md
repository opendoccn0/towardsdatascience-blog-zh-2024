# 如何测试图质量以提高图机器学习性能

> 原文：[`towardsdatascience.com/how-to-test-graph-quality-to-improve-graph-machine-learning-performance-ad63f4e5b3dc`](https://towardsdatascience.com/how-to-test-graph-quality-to-improve-graph-machine-learning-performance-ad63f4e5b3dc)

本文将向你展示如何测试你的拓扑图的质量

图是能够表示大量信息的数据结构。除了将数据样本单独表示为节点外，图还表示了数据之间的关系，封装了数据集中存储的更多信息。然而，在创建图时，验证图的质量是非常重要的，这正是我将在本文中讨论的如何做到这一点。

![通过这篇文章了解如何确保图的质量。图片由 ChatGPT 提供。“用放大镜查看一些节点”提示。ChatGPT，4，OpenAI，2024 年 2 月 25 日。https://chat.openai.com.](img/f39cd3ff859aa316a1b805aae5b62860.png)

通过这篇文章了解如何确保图的质量。图片由 ChatGPT 提供。“用放大镜查看一些节点”提示。*ChatGPT*，4，OpenAI，2024 年 2 月 25 日。[`chat.openai.com.`](https://chat.openai.com.)

## 动机

本文的动机是我正在为正在进行的项目创建图。这些图随后在我的流程中用于执行如图下流程图所示聚类。为了确保我的图正确无误，我希望有一个可以输出我创建的每个图的质量的测试。在机器学习项目中工作，验证你的结果和质量对于节省时间、修复错误以及确保你的数据流程正确运行至关重要。验证结果可以作为理智检查，这样你就可以确定如果机器学习算法没有按预期运行，问题不是图。

![我的机器学习项目的流程。图片由作者提供。](img/b8a0a281eeeb19ecf5e0912eece2cf20.png)

我的机器学习项目的流程。图片由作者提供。

此外，我还想缩小我将要讨论的范围。首先，当提到图时，我指的是纯粹由其拓扑结构定义的图结构，这意味着我只指的是数据之间的关系。一个纯粹由其拓扑结构定义的图可以用两个列表来表示。一个列表包含所有节点的索引，另一个列表包含所有边（也可能包括边的权重），一个二维列表，每行（源，目标，权重）。如果你的图是加权的，你可以忽略权重，或者将所有权重设置为 1。其次，我将做出的一个范围定义是，我正在使用我的图来区分不同的类别，这将在我在图上使用的测试类型中反映出来。仅由拓扑信息定义的图可以用于其他几个目的，如最短路径问题或链接预测，这些内容我将在后续文章中介绍。

![仅由拓扑信息定义的图。图片由作者提供。](img/43d25d2dd663b97b2eb7976d4899f714.png)

仅由拓扑信息定义的图。图片由作者提供。

## 目录

· 动机 · 目录 · 如何创建图 ∘ 找到数据集 ∘ 将数据集转换为图 · 测试 1：下游任务 ∘ 在什么情况下使用下游任务 ∘ 在什么情况下不使用下游任务 · 测试 2：图度量 ∘ 在什么情况下使用图度量 ∘ 在什么情况下不使用图度量 · 测试 3：视觉检查 ∘ 在什么情况下使用视觉检查 ∘ 在什么情况下不使用视觉检查 · 测试 4：Node2Vec + 聚类 ∘ 在什么情况下使用 Node2Vec + 聚类 ∘ 在什么情况下不使用 Node2Vec + 聚类 · 什么是一个好的图？ · 结论

## 如何创建图

首先，你需要一个可以测试的图。为此，你需要一个数据集来构建这个图，如果数据集本身不是一个图，你需要从数据中构建一个图。

### 找到数据集

[Kaggle](https://www.kaggle.com/) 上有许多您可以使用的免费数据集，人们创建并上传到该网站。在 Kaggle 上，您可以找到预先制作的图形数据集，以及您可以创建图形的数据集，例如[著名的 MNIST 数据集](https://www.kaggle.com/datasets/hojjatk/mnist-dataset)（这不是 MNIST 数据集的原始来源，但它表明 Kaggle 包含各种不同类型的免费数据集，您可以下载）。另一个选择是[斯坦福大学的网站](https://snap.stanford.edu/data/)，该网站上有许多高质量的数据集，例如[推特社交图](https://snap.stanford.edu/data/ego-Twitter.html)。您还可以使用[PyTorch](https://pytorch.org/vision/0.16/datasets.html)、[HuggingFace](https://huggingface.co/datasets)、[PapersWithCode](https://paperswithcode.com/datasets)和[GitHub](https://github.com/)等网站来查找开源数据集。要了解更多关于创建数据的信息，您可以阅读我下面关于创建强大嵌入的文章：

> [**如何从您的数据创建强大的嵌入以供您的 AI 使用**](https://towardsdatascience.com/how-to-create-powerful-embeddings-from-your-data-to-feed-into-your-ai-995d834479bb)

### 将您的数据集转换为图形

在您获得数据集之后，您接下来需要将其转换为由拓扑信息定义的图形。为此，您首先需要定义不同的数据样本。数据样本可以是 MNIST 中的图像，或者由价格、生产商和名称等不同属性定义的超市商品。

当您拥有数据样本后，您可以通过几种方法将它们转换为图形。其中一种方法是计算向量的余弦相似度。两个样本之间的相似度将代表样本之间的边，边的权重即为相似度。此外，您还可以在此处添加阈值，只有当边的权重超过一定阈值时才添加边。例如，两个数据样本之间必须至少有 0.9 的相似度，您才能在它们之间创建边。您也可以使用百分位数，例如，只有最相似的数据样本对的前 20%才能在它们之间创建边。然而，这里的一个重要注意事项是，由于您正在取数据的前百分比，边的权重将依赖于您的数据，而阈值将独立于您的数据。

```py
# code to create a graph based on a matrix of embeddings
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity
num_samples = 10
num_features = 10
embeddings = np.random.rand(num_samples, num_features) #10 data samples, each with a length of 10
similarity_matrix = cosine_similarity(embeddings)
edges = []
weights = []

# get top 50 percentile
threshold = np.percentile(similarity_matrix, 50)
for i in range(len(similarity_matrix)):
 for j in range(i+1, len(similarity_matrix)): #we only need the upper triangle of the matrix
  if similarity_matrix[i][j] >= threshold:
   edges.append((i, j)) #assuming we are looking at an undirectional graph
   weights.append(similarity_matrix[i,j])

# make a networkx graph with the edges and weights
G = nx.Graph()
G.add_nodes_from(range(num_samples))
for (source, destination), weight in zip(edges, weights):
 G.add_edge(source, destination, weight=weight)
nx.draw(G)
```

将绘制出如下图形：

![使用最相似的 20%节点创建的图形。请注意，由于我们只使用了前 50%，因此图形连接性不强。图片由作者提供。](img/cbfbaa0bf50d3b5a69dcb12fc821a7a3.png)

使用最相似的 20%节点创建的图形。请注意，由于我们只使用了前 50%，因此图形连接性不强。图片由作者提供。

最后，你也可以通过应用 KMeans 聚类来创建边，尽管对于我的用例来说，这并不推荐，因为我的图形的目标是应用聚类，因此我不希望我的图形依赖于另一种聚类方法。

![余弦相似度公式。图片由作者提供。](img/86e4a14deabc7c128c6bb35814ed2d09.png)

余弦相似度公式。图片由作者提供。

## 测试 1：下游任务

你可以使用下游任务来测试你图形的质量，通过应用不同的指标来计算性能。例如，你可以使用社区检测的下游任务，使用如 AMI、NMI 和 Rand 指数等指标。你可以使用的下游任务将取决于你使用图形的目的，我在另一篇《数据科学走向》文章中对此进行了更深入的探讨。[点击此处查看文章](https://medium.com/towards-data-science/how-to-improve-ai-performance-by-understanding-embedding-quality-8bcbcb37a60f)。由于我使用我的图形来区分不同的类别，因此我的下游任务将是社区检测（在由拓扑信息定义的图上应用聚类）。

在选择下游任务时，我也考虑了关于我的数据集的更多信息。定义我使用的数据集有两个主要属性：

1.  它是有权重的。这意味着我需要一个利用加权边的社区检测算法

1.  我需要检测特定的社区数量。因此，我的社区检测算法需要有一个选项来设置要检测的确切社区数量。

对于我的要求来说，谱聚类方法是一个完美的候选者，Scikit-Learn 有相应的代码[点击此处查看](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.SpectralClustering.html)。然后我可以使用以下代码来检测我图中的社区：

```py
# code to perform spectral clustering
import numpy as np
from sklearn.cluster import SpectralClustering
n_communities = 3
num_nodes = 10  # Number of nodes in your graph
similarity_matrix = np.random.rand(num_nodes, num_nodes)
# Since the similarity matrix should be symmetric, we symmetrize it
similarity_matrix = (similarity_matrix + similarity_matrix.T) / 2
np.fill_diagonal(similarity_matrix, 0)

sc = SpectralClustering(n_clusters=n_communities, affinity='precomputed', assign_labels='kmeans', random_state=42)
labels = sc.fit_predict(similarity_matrix)
```

你可以用以下方式将其绘制成图：

```py
# plot the graph with assigned labels
G = nx.Graph()
G.add_nodes_from(range(num_nodes))

# if you have your own edges, you can ignore the for loops here
edges = []
weights = []
for i in range(len(similarity_matrix)):
 for j in range(i+1, len(similarity_matrix)): #we only need the upper triangle of the matrix
   edges.append((i, j)) #assuming we are looking at an undirectional graph
   weights.append(similarity_matrix[i,j])

# add edges to graph
for (source, destination), weight in zip(edges, weights):
 G.add_edge(source, destination, weight=weight)
# draw graph
pos = nx.spring_layout(G, k=1)
nx.draw(G, pos, with_labels=True, node_color=labels)
```

这将绘制出如下所示的图：

![使用谱聚类进行图聚类。你可以看到用不同颜色定义的不同社区。图片由作者提供。](img/9139b5e217784575b04ca622a207a1d7.png)

使用谱聚类进行图聚类。你可以看到用不同颜色定义的不同社区。图片由作者提供。

然后你必须找到一些可以用来衡量下游任务表现如何的指标。由于我使用社区检测，自然可以使用的指标是 AMI、NMI 和 Rand 指数，以了解社区检测表现如何。然后你可以通过这些指标来解释图形的质量。然而，请注意，单个图形的指标并不一定意味着很多，但你可以比较不同图形的指标，以查看哪个图形表现最好。

注意，如果你使用社区检测，你应该确保你的图是连通的。也就是说，你只有一个节点岛屿，因此对于所有节点对，它们之间存在路径。如果一个图不是连通的，社区检测通常会表现不佳。

### 在以下情况下使用下游任务

+   当你有合适的下游任务进行测试时

+   当你想要一个关于图品质的相对度量

### 不要在以下情况下使用下游任务

+   你想要一个关于图品质的绝对度量

## 测试 2：图指标

你还可以使用不同的图指标来测试你图的品质。我之前写过两篇关于分析图网络的文章，一篇是关于基本图分析的文章[《分析图网络（第一部分）》](https://blog.devgenius.io/analyzing-graph-networks-part-1-50854fab1632)，另一篇是关于更高级分析的文章[《分析图网络（第二部分）》](https://blog.devgenius.io/analyzing-graph-networks-part-1-50854fab1632)。一般来说，你可以使用不同的指标，如度数或连通性，来理解你的图。这些指标与你的图品质的关系将取决于你的图是用于什么目的。例如，如果你使用你的图进行社区检测，高连通性可能是一个期望的特性。

此外，我还建议自己创建一些指标，你可以使用这些指标来理解你的图。当你有节点标签时，这里的一个建议是计算与相同标签的节点最连接的节点的百分比。这个指标的百分比越高，表示图越好，因为这个指标表明更多相似元素是连接的。

你可以根据你的图的使用案例创建自己的指标。这种做法的优势在于你可以定制指标以适应你的特定需求，这可以创建一个与你的图品质高度相关的指标。创建这样的指标，反过来又允许你快速了解哪些图比其他图更好，这可以节省你大量的时间和精力。

你使用的其他指标示例：

+   图中平均边权重

+   图中孤立节点的数量

+   图中节点岛屿的数量

![具有两个节点岛屿的示例图。岛屿 1 由图(0, 1, 4)组成，岛屿 2 由节点(2,3)组成。图片由作者提供](img/876516e9c6e59d1ebec3521ceac294d9.png)

一个具有两个节点岛屿的示例图。岛屿 1 由图(0, 1, 4)组成，岛屿 2 由节点(2,3)组成。图片由作者提供

### 当以下情况使用图指标

+   你可以找到一个合适的指标来表示你图的品质

### 当以下情况不使用图指标

+   图指标不能提供有意义的信息来解释你图的品质

## 测试 3：视觉检查

在机器学习中，通过视觉检查你的数据对于理解你所处理的数据集至关重要。同样的逻辑也适用于图形。为了理解你图形的质量，你应该使用视觉检查，使用像 [Graphviz](https://graphviz.org/)、[Gephi](https://gephi.github.io/) 或 [Cytoscape](https://cytoscape.org/) 这样的工具。你可以使用这些工具来更好地理解你图形的优缺点。

![在图片中，你可以看到之前用 Cytoscape 可视化的图形，节点颜色由它们的标签定义。标签相同的节点（0,1,4），以及标签相同的节点（2,3）。图片由作者提供。](img/e4bf8b0343726d5eae4bc2ecc87ce278.png)

在图片中，你可以看到之前用 Cytoscape 可视化的图形，节点颜色由它们的标签定义。标签相同的节点（0,1,4），以及标签相同的节点（2,3）。图片由作者提供。

当首次打开图形可视化工具时，你可能会被选项的数量以及有时不直观的设计所压倒。然而，如果你能完全理解这些工具的细节，这将给你带来强大的优势。我自己使用 Cytoscape。要在 Cytoscape 中可视化一个图形，我通常使用 Python 中的 NetworkX 定义一个图形，然后将其写入 .graphml 文件格式。这样就可以在 Cytoscape 中打开这个图形。

我在 Cytoscape 中使用的一些重要选项是：

+   **分析网络**。分析网络是顶部栏工具选项下的一个选项。分析网络选项为你提供了关于你图形的各种信息，如连通性和度。

+   **图形布局**。通过顶部栏中的布局菜单选择图形布局，尝试不同的布局，以查看哪个布局提供了最佳的可视化效果。

+   **选择相邻节点**。你可以在图形中通过右键单击一个节点，按下 *选择* 选项，然后选择 *选择第一个相邻节点* 选项来选择相邻节点。这将突出显示图形中的所有相邻节点，这对于理解连接了哪些类型的节点非常有用。

+   **节点信息着色**。为了进一步了解哪些节点是相连的，你可以通过节点属性来着色每个节点，例如，节点的标签。你可以通过转到侧边栏中的 *样式* 选项，选择 *节点* 选项卡，然后选择 *填充颜色* 选项来完成此操作。这允许你根据你选择的属性为节点分配颜色。

利用上述提到的某些选项，并在 Cytoscape 或你选择的任何其他图形可视化工具中测试不同的选项，是深入了解你图形的强大方式。反过来，这也是测试你图形质量的好方法，因为你可以发现你图形中的一些问题，这些问题你可以修复，以进一步提高你图形的质量。

![在 Cytoscape 中选择索引为 1 的节点的第一个邻居。你可以看到节点（0,4）是 1 的直接邻居节点，已被选中。对于更复杂的图，这可以用来通过 Cytoscape 理解图中的连通性。图片由作者提供。](img/8eef8df378b2d91229a0239bf0386172.png)

在 Cytoscape 中选择索引为 1 的节点的第一个邻居。你可以看到节点（0,4）是 1 的直接邻居节点，已被选中。对于更复杂的图，这可以用来通过 Cytoscape 理解图中的连通性。图片由作者提供。

视觉检查之所以有效，是因为你获得了对图外观的直观认识，并且可以突然发现图中你可能之前没有意识到的明显弱点。一个例子是通过查看每个节点的邻居节点，你可能看到那些节点根本不应该成为邻居（例如，如果你在计算边时混淆了相似性和距离，如本文前面所述，这种情况可能发生）。你可能在图中发现的另一个问题是孤立节点或节点岛屿的数量，这些节点是相互连接的，但并没有连接到主节点岛屿。

### 在以下情况下使用视觉检查

+   你想了解单个图的品质

### 不要在以下情况下使用视觉检查

+   你需要用于图品质的定量指标

## 测试 4：Node2Vec + 聚类

测试拓扑信息图品质的第三种方法是使用像[Node2Vec](https://arxiv.org/abs/1607.00653)这样的算法，将其从基于拓扑信息的图转换为节点嵌入。然后，你可以将 KMeans 或 DBScan 等经典聚类技术应用于节点嵌入，并使用 AMI、NMI 或 Rand 指数等指标来衡量聚类质量。

将由拓扑信息定义的图转换为节点嵌入是机器学习中的一个热门话题，基于随机游走的方法，如[DeepWalk](https://arxiv.org/abs/1403.6652)和[Node2Vec](https://arxiv.org/abs/1607.00653)是最常用的方法之一。将图转换为节点嵌入，允许你应用通常基于嵌入的质量测试，这些测试在[我的关于嵌入质量的文章](https://medium.com/towards-data-science/how-to-improve-ai-performance-by-understanding-embedding-quality-8bcbcb37a60f)中有更详细的描述。下面是用于为 NetworkX 图创建 Node2Vec 嵌入的 Python 代码：

```py
# get node2vec embeddings for a graph
!pip install node2vec

from node2vec import Node2Vec
# Generate walks
node2vec = Node2Vec(G, dimensions=64, walk_length=30, num_walks=200, workers=4)
model = node2vec.fit(window=10, min_count=1, batch_words=4)
embeddings = model.wv.vectors
```

当使用这个测试时，你应该意识到，应用于节点嵌入的聚类所输出的度量将依赖于你的算法将拓扑图转换为节点嵌入的质量。这是一个重要的弱点，你应该在解释输出结果时考虑到这一点。尽管如此，这个测试可以作为你在测试基于拓扑信息图时可以使用的额外选项。

![两个随机游走的示例，用绿色和紫色箭头突出显示。两个随机游走都从节点 F 开始，到达节点 C。绿色随机游走然后到达节点 B，然后回到节点 C，而紫色随机游走到达节点 D，然后到达节点 E。这是 Node2Vec 基于的概念，以及它是如何创建节点嵌入的。图片由作者提供。](img/4205463819d5d291c42d49775595d19d.png)

两个随机游走的示例，用绿色和紫色箭头突出显示。这两个随机游走都从节点 F 开始，到达节点 C。绿色随机游走然后到达节点 B，然后回到节点 C，而紫色随机游走到达节点 D，然后到达节点 E。这是 Node2Vec 基于的概念，以及它是如何创建节点嵌入的。图片由作者提供。

### 在以下情况下使用 Node2Vec + 聚类：

+   你想要一个测试来进一步了解你图表的质量

### 不要在以下情况下使用 Node2Vec + 聚类：

+   你需要一个不受其他因素（如本例中的 Node2Vec 算法）影响的度量标准

## 什么是好图的标志？

一张好图的定义将取决于图的用途。在绝对意义上，一张好图可以被定义为在它被设计完成的任务中表现良好的图。这听起来很模糊，但它强调了测试你图表质量的一个重要观点。图表质量测试应该反映图表执行的任务。有时，创建一个与最终任务 100%相关的测试是不可能的，这通常是由于缺乏可用的监督数据。因此，创建上述描述的其他测试可能是可行的途径。然而，你应该注意，当使用上述测试时，没有任何测试可以被视为图表质量的最终衡量标准。一个图表可能在测试中表现良好，但这可能是由于除了图表质量之外的其他原因，这说明了这些测试应该相互结合使用，并且也应该用来比较不同的图表。如果一个特定的图表在所有测试中都优于其他图表，你可以将其解释为你的图表质量更好的积极信号，尽管你应该始终带着怀疑的态度看待这些结果。最终，测试是为了更好地理解图表质量，但遗憾的是，它们不能给出一个确定的答案。

![根据 ChatGPT 生成的高质量图表。'你能生成一个高质量的拓扑图吗'提示。ChatGPT，4，OpenAI，2024 年 2 月 25 日。https://chat.openai.com.](img/37698d78adb4b1aa270779864adfefd1.png)

根据 ChatGPT 的定义，一个高质量的图。“你能制作一个高质量拓扑图的图片吗”提示。*ChatGPT*，4，OpenAI，2024 年 2 月 25 日。[`chat.openai.com.`](https://chat.openai.com.)

## 结论

在本文中，我向你展示了如何在网络上找到图数据集，以及如果数据尚未以图格式存在，你可以如何使用阈值或使用百分位数等方法将其转换为拓扑图。然后我描述了你可以通过以下测试来理解图：

+   下游任务

+   图指标

+   视觉检查

+   Node2Vec + 聚类

最后，我还提到了如何解释结果，以及什么因素使一个图变得优秀。

我希望你在本文中学到了一些有用的东西。

如果你想了解更多关于确保嵌入质量的信息，你可以阅读以下我的 Towards Data Science 文章：

> [**通过理解嵌入质量来提高 AI 性能的方法**](https://towardsdatascience.com/how-to-improve-ai-performance-by-understanding-embedding-quality-8bcbcb37a60f)

你也可以阅读我在[WordPress](https://eivindkjosbakken.wordpress.com/)上的文章。
