# 使用 gRAG 通过 LLMs 查询知识图谱的方法

> 原文：[`towardsdatascience.com/how-to-query-a-knowledge-graph-with-llms-using-grag-38bfac47a322`](https://towardsdatascience.com/how-to-query-a-knowledge-graph-with-llms-using-grag-38bfac47a322)

![展示知识图谱的图像，其中包含相互连接的节点和边缘，背景为科技感渐变——由作者使用 DALL-E 生成](img/7d12ba16f1d750b057cb2c67ea6597fe.png)

展示知识图谱的图像，其中包含相互连接的节点和边缘，背景为科技感渐变——由作者使用 DALL-E 生成

你可能没有意识到，但你与知识图谱（KGs）的互动比你想象的要频繁得多。它们是许多现代搜索引擎、大型语言模型（LLMs）的检索增强生成（RAG）系统以及各种查询工具背后的技术。但知识图谱究竟是什么，为什么它们对这些技术如此关键？让我们深入探讨。

## 知识图谱简介

知识图谱（KG）是一种结构化信息表示，它捕捉现实世界中的实体及其之间的关系。想象一个网络，其中每个点代表一个实体——例如产品、人或概念——而连接它们的线条则代表它们之间共享的关系。这个相互连接的网状结构使得对数据的语义理解更加丰富，其重点不仅在于单个信息片段，还在于这些片段如何相互关联。

### 节点

知识图谱的核心是节点（实体）。为了说明这一点，让我们考虑使用公开可用的亚马逊玩具产品数据集构建一个知识图谱，这个数据集将是我们在实际应用中稍后要使用的。在这样的数据集中我们可能会发现什么？

自然地，我们会拥有产品。在我们的知识图谱中，数据集中的每个产品都成为一个节点。这个产品节点包括关于该物品的所有信息，例如其描述、价格、库存数量和评分。

![Neo4j 中的产品节点图像——作者提供](img/e7917fd7312b99dd08335fa22128afe5.png)

Neo4j 中的产品节点图像——作者提供

但我们不仅能表示产品这样的实体。知识图谱是灵活的，允许我们根据需要创建尽可能多的节点类型。例如，由于每个产品都有一个制造商，我们也可以为每个制造商创建节点。制造商节点可能包括公司名称、位置和联系方式等属性。

### 边缘

然而，节点大多数时候可以通过彼此连接。例如，一个产品节点可以连接到一个制造商节点，因为制造商生产该产品，而产品是由制造商生产的。这种关系在知识图谱中被称为边缘。

边是定义两个实体之间关系的链接，在知识图谱中，这些关系被明确建模和存储。这与传统的数据库关系型数据库有显著不同，在传统数据库中，这些关系通常在查询时间通过 JOIN 操作推断出来。

考虑产品与其制造商之间的关系。在关系型数据库中，我们会在查询期间通过连接表将产品与其制造商关联起来。然而，在知识图谱中，我们通过在产品节点和制造商节点之间创建边来直接指定这种关系。

![2 个产品节点通过边连接到 1 个制造商节点 – 图片由作者提供](img/c2c6eee9d86d2e67ecbf14f2d27e741f.png)

2 个产品节点通过边连接到 1 个制造商节点 – 图片由作者提供

以我们的玩具数据集为例，我们知道每个产品都与一个制造商相关联。因此，我们可以创建一个“由...制造”的边，将产品节点与其对应的制造商节点连接起来，表示谁生产了该产品。例如，产品“DJI Phantom 2 with H3–3D Gimbal”将通过这条边连接到制造商“DJI”。

边本身可以携带属性，提供关于它们所表示关系的额外上下文。关注从产品到制造商的“由...制造”关系，我们可能包括一个如“since”的属性，它表示建立制造关系的日期。

## 知识图谱背后的数学

好的，你现在应该已经了解了 KGs 的基础知识，但让我们更进一步，看看数学是如何发挥作用的。此外，在我们的例子中，我们将使用自然语言查询知识图谱，为了实现这一点，我们需要引入两个额外的组件：**嵌入**和**余弦相似度**。

一个知识图谱 **G** 是一个有向、带标签的图，可以形式化表示为：

![知识图谱公式 – 图片由作者提供](img/389354853e72a697a823ef12bd808f10.png)

知识图谱公式 – 图片由作者提供

位置：

+   **V** 是顶点或节点的集合。

+   **E⊆V×V** 是边的集合，表示节点之间的关系。

+   **ϕV:V→A_V** 是一个将节点映射到其属性的函数。

+   **ϕE:E→A_E** 是一个将边映射到其属性的函数。

每个节点 **v ∈ V** 代表一个实体或概念，可以由一组属性来表征。从数学上讲，一个节点可以定义为：

![节点公式 – 图片由作者提供](img/be86df0ecbede9bcb3650e0bbb7bdb76.png)

节点公式 – 图片由作者提供

位置：

+   **id_v** 是节点的唯一标识符。

+   **A_v = { (k,a_k) ∣ k ∈ K_v }** 是一组属性值对，其中 **K_v** 是节点 **v** 的属性键集合。

例如，一个产品可能看起来像：

![产品节点 – 图片由作者提供](img/2660c5c428dcb6cd81fab6cda9a6ce0d.png)

产品节点 – 图片由作者提供

接下来，一个边 **e ∈ E** 表示两个节点之间的关系，定义为：

![Edge Formula – 图片由作者提供](img/35371f456ead95b802e67c45649c6e56.png)

Edge Formula – 图片由作者提供

其中：

+   **v_i, v_j ∈ V** 是源节点和目标节点。

+   **r_ij** 是关系类型（例如，**MANUFACTURED_BY**，**BELONGS_TO**）。

+   **A_e = { (k, a_k) ∣ k ∈ K_e }** 是与边相关联的属性-值对集合。

例如，一个边表示一个产品是由一个制造商制造的：

![Edge example – 图片由作者提供](img/c64084c29cf713e082101c61eb9c1922.png)

Edge example – 图片由作者提供

其中 **A_e** 可能包括：

![Edge properties – 图片由作者提供](img/f62b56be753002c74dcf996a0519f597.png)

Edge properties – 图片由作者提供

### 嵌入和向量表示

到目前为止，我们的知识图谱既有结构化（数值）数据，也有非结构化（文本）数据。然而，数学在处理文本方面并不十分有效。为了实现语义搜索和自然语言查询，我们需要将文本数据转换为数值向量表示。这就是**嵌入**施展其魔力的地方**。**我们将我们知识图谱中的文本数据转换为嵌入，同样也适用于我们的自然语言查询。

> 一个**嵌入**是将离散对象（如单词、短语或文档）映射到连续向量空间的一种映射。在这个空间中，语义相似的项目彼此靠近。这是通过在大规模文本语料库上训练机器学习模型来实现的，以学习单词或短语出现的模式和上下文。

一个嵌入函数 **ϕ** 将文本描述映射到高维向量空间 **R^n** 中的点：

![Embedding Function – 图片由作者提供](img/c94110f3fa1922647bcd25ea48af9240.png)

Embedding Function – 图片由作者提供

其中：

+   **T** 是所有可能的文本数据集合（例如，产品描述，查询）。

+   **n** 是嵌入空间的维度，这可以从几百到几千个维度不等，具体取决于模型

嵌入是我们在架构中不可或缺的元素，因为它们允许我们对文本数据进行数学运算。通过将文本表示为向量，我们可以计算不同文本片段之间的距离和相似度。这种能力对于语义搜索等任务至关重要，在这些任务中，我们希望找到与用户查询在语义上相似的产品，即使使用的确切词语不同。此外，你会发现不同的嵌入模型可以带来非常不同的结果。在你的 AI 应用中，考虑探索几个模型，看看哪一个能带来最佳结果。该领域的知名公司包括 OpenAI、Gemini 和 Voyage。

### 余弦相似度

现在我们已经将我们的查询和节点嵌入，我们需要找到一种方法来计算查询和节点之间的相似度。最流行的方法之一是**余弦相似度**。

余弦相似度衡量的是内积空间中两个非零向量之间的余弦值。它提供了一个归一化的相似度度量，与向量的幅度无关。

给定两个向量 **A,B ∈ R^n**，余弦相似度 **cos⁡θ** 定义为：

![余弦相似度 - 图片由作者提供](img/fe9f7953b607d31480293b5183633f3d.png)

余弦相似度 - 图片由作者提供

余弦相似度的值介于-1 到 1 之间，其中 1 表示向量在方向上完全相同（最大相似度），0 表示正交（无相似度），-1 表示方向完全相反的向量（意义相反）。在从文本数据生成的嵌入的上下文中，余弦相似度的值通常介于 0 到 1 之间，因为嵌入的分量通常是非负的。

要计算查询嵌入和产品嵌入之间的余弦相似度，我们遵循以下步骤：

**计算点积**:

![计算点积 - 图片由作者提供](img/5e50f887696b1049661cd86d0bd5bdcf.png)

计算点积 - 图片由作者提供

**计算范数**:

![计算范数 - 图片由作者提供](img/348089bfeefa1cb1d510c4167ec837da.png)

计算范数 - 图片由作者提供

**计算余弦相似度**：

![计算余弦相似度 - 图片由作者提供](img/fe9f7953b607d31480293b5183633f3d.png)

计算余弦相似度 - 图片由作者提供

假设我们有两个嵌入：

![嵌入向量 A 和 B - 图片由作者提供](img/f91df5c546d7b298faecc99ab43b051b.png)

嵌入向量 A 和 B - 图片由作者提供

计算点积：

![A 和 B 的点积计算 - 图片由作者提供](img/6b25b02dbd656e2d60fada5528aa7963.png)

计算 A 和 B 的点积 - 图片由作者提供

计算范数：

![计算 A 和 B 的范数 - 图片由作者提供](img/ae2c7ec7142f241c72af8a28f900093f.png)

计算 A 和 B 的范数 - 图片由作者提供

计算余弦相似度:

![计算余弦相似度 - 图片由作者提供](img/99c8c8d4bca5ca301a27a03aa79127d1.png)

计算余弦相似度 - 图片由作者提供

### 边遍历的数学建模

在知识图谱的高级应用中，我们通常不仅想要考虑实体之间的语义相似度（由嵌入捕获），还想要考虑图本身的结构。这涉及到如何建模我们遍历边的方式——围绕具有最高相似度的节点进行遍历——以理解网络中不同节点之间的关系和重要性。

**邻接矩阵表示**：为了在数学上表示知识图谱的结构，我们使用**邻接矩阵**。假设我们的图 **G** 有 **n** 个节点。邻接矩阵 **A** 是一个 **n×n** 的矩阵，其中每个元素 **A_ij** 表示是否存在从节点 **v_i** 到节点 **v_j** 的直接连接（边）：

![邻接矩阵 - 图片由作者提供](img/5781101da224a1d57c46a930982eff10.png)

邻接矩阵 - 图片由作者提供

考虑一个有三个产品的简单图：

+   **产品 A** (v1)

+   **产品 B** (v2)

+   **产品 C** (v3)

假设：

+   产品 A 与产品 B 相关。

+   产品 B 与产品 C 相关。

邻接矩阵 **A** 将会是：

![邻接矩阵 A - 作者图片](img/a323f269f3c969ba7bf947e2dafe07b8.png)

邻接矩阵 A – 作者图片

这个矩阵帮助我们计算路径并确定图中节点之间的连接方式。

**随机游走和转换概率**接下来，为了分析我们从一个节点移动到另一个节点的可能性，我们使用**随机游走**的概念。在随机游走中，从一个节点开始，我们随机选择一个出边来跟随到下一个节点。

我们定义**转换概率矩阵** **P** 来表示从一个节点移动到另一个节点的概率：

![转换概率矩阵公式 - 作者图片](img/aba2009157730ee95fa2cac9c2164e63.png)

转换概率矩阵公式 – 作者图片

其中：

+   **A_ij** 是节点 **v_i** 和 **v_j** 之间的邻接。

+   **∑A_ik** 是从节点 **v_i** 出发的总出边数。

这个公式将邻接矩阵标准化，使得每一行的和为 1，将其转换成一个概率分布。

使用之前的邻接矩阵 **A**：

![邻接矩阵 A - 作者图片](img/a323f269f3c969ba7bf947e2dafe07b8.png)

邻接矩阵 A – 作者图片

计算 **P**：

+   对于节点 **v1**：出边总和 = **A12 + A13 = 1 + 0 = 1**

![节点 v1 计算图 - 作者图片](img/696360d4162d468b2156811f272e4d15.png)

节点 v1 计算图 – 作者图片

+   对于节点 **v2**：出边总和 = **A23 = 1**

![节点 v2 计算图 - 作者图片](img/df10d3672d0a1a48fa6f32c06b6f5233.png)

节点 v2 计算图 – 作者图片

+   对于节点 **v3**：没有出边，所以概率为零。

转换概率矩阵 P：

![转换概率矩阵 - 作者图片](img/b9e6cc9acca4798bc1c7f2ef3c422b1b.png)

转换概率矩阵 – 作者图片

**个性化 PageRank 算法**最后，**个性化 PageRank** 算法允许我们计算图中每个节点的相关性得分，同时考虑图的结构和个性化（偏好）向量。

使用迭代公式计算 PageRank 向量 π：

![个性化 PageRank 公式 - 作者图片](img/707146573db9a897a342dcf18a48bd36.png)

个性化 PageRank 公式 – 作者图片

其中：

+   **α** 是**传送概率**，通常设置为 0.15。它表示跳回到一个个性化起始点的概率，而不是跟随出边。

+   **π0** 是**个性化向量**，表示我们的起始偏好或节点的相对重要性。

+   **P^T** 是转换概率矩阵 **P** 的转置。

+   **π** 是包含节点相关性得分的 PageRank 向量。

** teleportation** 确保随机游走者有机会根据我们的偏好跳转到任何节点，防止它们陷入无出度边的汇节点（没有出边的节点）。

**整合嵌入与图结构** 为了有效地推荐产品或检索信息，我们需要将语义相似性（来自嵌入）——衡量产品描述在意义上与用户查询的匹配程度——与图相关性（来自 PageRank）——反映产品在图结构中的重要性，考虑关系和连通性——结合起来。我们为每个产品 **p** 定义一个**复合得分** **S(p)**：

![复合得分公式 - 图像由作者提供](img/21cb8a563de59c9dff0033e7d4b1818a.png)

复合得分公式 – 图像由作者提供

其中：

+   **λ** 是介于 0 和 1 之间的加权参数，用于平衡语义相似性和图相关性的重要性。如果 λ=1，排名完全依赖于语义相似性。如果 λ=0，则完全依赖于图相关性。λ=0.5 这样的值会给两者赋予相同的权重。

+   **cos⁡θ** 是查询嵌入与产品嵌入之间的**余弦相似度**。

+   **π** 是产品 **p** 的**PageRank 得分**。

假设，我们有一个用户查询，其中嵌入已经计算。产品嵌入及其与查询的余弦相似度如下：

+   **产品 A**：cos⁡θ =0.8

+   **产品 B**：cos⁡θ=0.6

+   PageRank 得分 πA=0.3

+   PageRank 得分 πB=0.7

当 λ=0.5 时：

![产品 A 和 B 复合得分 - 图像由作者提供](img/be45d936eef7db49223f3e6ee98f0242.png)

产品 A 和 B 复合得分 – 图像由作者提供

尽管产品 A 的语义相似度更高，但由于其更大的图相关性，产品 B 的整体得分更高。因此，在推荐中，产品 B 将被排名更高。

## 知识图谱的益处

**语义理解** 知识图谱最显著的益处之一是它们能够捕捉不同实体之间复杂的关系和上下文。这种能力使得大型语言模型能够以更符合人类思维方式的方式对数据进行推理。知识图谱不是将数据点视为孤立的信息片段，而是通过显式关系将实体相互连接，从而提供对数据的丰富语义理解。

例如，想象一个空调知识图谱。单个 **产品** 节点不仅仅是一个独立的项目；它与 **制造商**、**特性**、**类别** 和 **子类别** 相连接。这种相互连接性使得系统能够理解特定的空调与其他实体（如品牌、提供的特性——例如“节能”或“遥控”——以及它所属的类别，如“便携式空调”）相关联。这种语义丰富性的深度使得系统能够对用户查询提供更准确和上下文感知的响应，从而显著提升用户体验。

**灵活性**知识图谱的另一个优点是其固有的灵活性。它们允许轻松添加新的节点或关系，而无需对现有模式进行重大修改。这一特性在数据不断演变的动态环境中尤其有益。

例如，假设我们决定将**客户评论**纳入我们的知识图谱。我们可以简单地添加新的**评论**节点，并建立如**REVIEWED_BY**这样的关系，将**产品**节点连接到**客户**节点。无需重新设计整个数据模型或迁移现有数据。这种适应性使得知识图谱非常适合那些需求和数据结构不断变化的应用。

**高效查询**知识图谱针对实体间关系的查询进行了优化，这使得数据检索更加高效——尤其是对于涉及多个相互连接实体的复杂查询。当处理在传统数据库中可能变得繁琐的复杂查询时，这种效率变得尤为明显。

考虑一个场景，我们想要找到所有由“CoolTech Industries”制造的具有“节能”功能的空调。在传统的关系型数据库中，执行此查询需要跨多个表进行复杂的 JOIN 操作，这可能既耗时又消耗资源。

相比之下，知识图谱显著简化了这一过程：

1.  **从制造商节点开始**：首先定位`name = "CoolTech Industries"`的**制造商**节点。

1.  **遍历关系**沿着**MANUFACTURED_BY**边移动以找到所有连接的**产品**节点。

1.  **按特征过滤**对于这些产品，遍历**HAS_FEATURE**边以识别连接到`name = "Energy Efficient"`的**特征**节点的那些节点。

这种直接遍历关系消除了进行昂贵的 JOIN 操作的需求，从而实现了更快、更高效的查询。能够无缝地导航于相互连接的数据不仅提高了性能，还增强了从复杂数据关系中提取洞察力的能力。

## 实际应用：使用嵌入构建和查询知识图谱

在本节中，我们将使用一个公开的[亚马逊玩具产品数据集](https://www.kaggle.com/datasets/PromptCloudHQ/toy-products-on-amazon) ([许可协议](https://creativecommons.org/licenses/by-sa/4.0/))来创建一个知识图谱。我们将添加嵌入以实现语义搜索，并使用自然语言查询数据库。到本节结束时，你将了解如何构建知识图谱，添加嵌入，以及执行语义搜索以找到与自然语言查询匹配的产品。

### 设置环境

在我们开始之前，请确保你已经安装并配置了必要的工具：

**克隆仓库**数据集和代码可在 GitHub 仓库 [rag-knowledge-graph](https://github.com/cristianleoo/rag-knowledge-graph) 中找到。将此仓库克隆到您的本地机器上：

```py
git clone https://github.com/cristianleoo/rag-knowledge-graph.git
```

如果您不喜欢使用终端，或者您没有安装 git，请点击此链接并下载仓库：

> [**GitHub – cristianleoo/rag-knowledge-graph**](https://github.com/cristianleoo/rag-knowledge-graph)

**安装 Neo4j**[下载](https://neo4j.com/download/?utm_source=GSearch&utm_medium=PaidSearch&utm_campaign=Evergreen&utm_content=AMS-Search-SEMCE-DSA-None-SEM-SEM-NonABM&utm_term=&utm_adgroup=DSA&gad_source=1&gclid=Cj0KCQiAoae5BhCNARIsADVLzZfw0vpWmdrWBAPirQbj7S9bdao_udYYZMGo7L9Ej1ZvTib8s4PXxlkaAmimEALw_wcB) 并从官方网站安装 Neo4j。遵循针对您操作系统的特定安装说明。

**启动 Neo4j 服务器**安装完成后，启动 Neo4j 服务器。您可以通过 Neo4j Desktop 应用程序或通过命令行运行服务器：

```py
neo4j start
```

记下您将用于数据库的密码，因为我们将在后续步骤中使用它

**安装所需的 Python 库**导航到克隆的仓库目录，设置虚拟环境。使用 `pip` 安装所需的库：

```py
cd rag-knowledge-graph
python -m venv venv
source venv/bin/activate  # On Windows, use venvScriptsactivate
pip install -r requirements.txt
```

### 第一步：加载数据集并进行预处理

我们首先导入必要的库并加载数据集。

```py
import pandas as pd
pd.set_option('display.max_columns', None)
from IPython.display import display
import matplotlib.pyplot as plt
import networkx as nx
from py2neo import Graph, Node, Relationship
import google.generativeai as genai
import time
from tqdm import tqdm
from ratelimit import limits, sleep_and_retry
import os
```

**加载数据集**

```py
df = pd.read_csv('dataset/products.csv')
df.head()
```

在这里，我们使用 `pandas` 读取包含亚马逊玩具产品的 CSV 文件，并显示前几行：

```py
uniq_id                                   product_name  ... sellers
0  eac7efa5dbd3d667f26eb3d3ab504464                      Hornby 2014 Catalogue  ... {"seller"=>[{"Seller_name_1"=>"Amazon.co.uk", ...
1  b17540ef7e86e461d37f3ae58b7b72ac  FunkyBuys® Large Christmas Holiday Express...  ... {"seller"=>{"Seller_name_1"=>"UHD WHOLESALE", ...
2  348f344247b0c1a935b1223072ef9d8a   CLASSIC TOY TRAIN SET TRACK CARRIAGES LIGHT...  ... {"seller"=>[{"Seller_name_1"=>"DEAL-BOX", "Sel...
3  e12b92dbb8eaee78b22965d2a9bbbd9f        HORNBY Coach R4410A BR Hawksworth Corridor  ... NaN
4  e33a9adeed5f36840ccc227db4682a36  Hornby 00 Gauge 0-4-0 Gildenlow Salt Co. Steam...  ... NaN

[5 rows x 18 columns]
```

**数据概览**我们检查数据集以了解其结构和识别缺失值。

```py
for col in df.columns:
    print(f"{col:<50} | {df[col].isna().sum() / len(df):>6.2%} missing | {df[col].nunique():>6} unique values | {df[col].dtype}")
```

这将打印出：

```py
uniq_id                                           |  0.00% missing | 10000 unique values | object
product_name                                      |  0.00% missing | 9964 unique values | object
manufacturer                                      |  0.07% missing | 2651 unique values | object
price                                             | 14.35% missing | 2625 unique values | object
number_available_in_stock                         | 25.00% missing |   89 unique values | object
number_of_reviews                                 |  0.18% missing |  194 unique values | object
number_of_answered_questions                      |  7.65% missing |   19 unique values | float64
average_review_rating                             |  0.18% missing |   19 unique values | object
amazon_category_and_sub_category                  |  6.90% missing |  255 unique values | object
customers_who_bought_this_item_also_bought        | 10.62% missing | 8755 unique values | object
description                                       |  6.51% missing | 8514 unique values | object
product_information                               |  0.58% missing | 9939 unique values | object
product_description                               |  6.51% missing | 8514 unique values | object
items_customers_buy_after_viewing_this_item       | 30.65% missing | 6749 unique values | object
customer_questions_and_answers                    | 90.86% missing |  910 unique values | object
customer_reviews                                  |  0.21% missing | 9901 unique values | object
sellers                                           | 30.82% missing | 6581 unique values | object
```

从这里，我们可以看到缺失值的百分比、唯一值的数量以及每列的数据类型。这有助于我们确定哪些列是关键的，以及如何处理缺失数据。

**数据清洗和预处理**我们通过提取有用信息和处理缺失值来清洗数据。

```py
# Extract currency symbol and price into separate columns
df['currency'] = df['price'].str.extract(r'([⁰-9]+)')
df['price_value'] = df['price'].str.extract(r'(d+.?d*)').astype(float)
df['stock_type'] = df['number_available_in_stock'].str.extract(r'([⁰-9]+)')
df['stock_availability'] = df['number_available_in_stock'].str.extract(r'(d+.?d*)')

# Clean up average review rating
df['average_review_rating'] = df['average_review_rating'].str.replace(' out of 5 stars', '').astype(float)
# Clean up number of reviews
df['number_of_reviews'] = df['number_of_reviews'].str.replace(',', '').fillna(0).astype(int)
```

特别是，我们从 `price` 和 `number_available_in_stock` 列的字符串中提取数值，这样我们就可以将这些列作为 int 和 float 处理。

然后，我们清理 `average_review_rating` 和 `number_of_reviews` 列，以确保它们是数值型。

我们删除不必要的列并处理缺失数据。

```py
# Drop irrelevant columns
df = df.drop(['price', 'number_available_in_stock', 'customers_who_bought_this_item_also_bought',
              'items_customers_buy_after_viewing_this_item', 'customer_questions_and_answers', 'sellers'], axis=1)

# Drop rows with essential missing data
df.dropna(subset=['product_information', 'price_value', 'description', 'amazon_category_and_sub_category'], how='any', inplace=True)
```

在这个例子中，我们删除了一些特征以简化问题。然而，在生产环境中，您可能希望保留尽可能多的相关特征，因为它们可能为分析和模型提供有价值的见解。

我们再次检查数据以确保其清洁。

```py
# Fill missing values with defaults
df['amazon_category_and_sub_category'] = df['amazon_category_and_sub_category'].fillna('')
df['manufacturer'] = df['manufacturer'].fillna('Unknown')
df['number_of_answered_questions'] = df['number_of_answered_questions'].fillna(0.0)
df['average_review_rating'] = df['average_review_rating'].fillna(0.0)
df['description'] = df['description'].fillna('')
df['product_description'] = df['product_description'].fillna('')
df['product_information'] = df['product_information'].fillna('')
df['customer_reviews'] = df['customer_reviews'].fillna('')
df['stock_availability'] = df['stock_availability'].astype(float).fillna(0.0)
df['stock_type'] = df['stock_type'].fillna('Out of stock')
```

接下来，我们在分类列中使用默认字符串填充缺失值，在数值列中使用零值，这样我们就不将空值带入我们的知识图谱（KG）中。

```py
# Function to combine product title and description
def complete_product_description(row):
    return f"Product Title: {row['product_name']}nProduct Description: {row['product_description']}"

# Apply the function to create a new column
df['description_complete'] = df.apply(complete_product_description, axis=1)

# Display the first few rows
df.head()
```

最后，我们定义一个名为`complete_product_description`的函数，它接受 DataFrame 中的一行，并将`product_name`和`product_description`合并成一个字符串。然后我们将此函数应用于 DataFrame `df`中的每一行，创建一个名为`description_complete`的新列。这个新列包含每个产品的完整描述，我们将在以后用于生成嵌入。

让我们调用`df.head()`，显示数据框的前几行以验证新列是否已正确添加。

```py
uniq_id                                   product_name  ...                                 description_complete
0  eac7efa5dbd3d667f26eb3d3ab504464                      Hornby 2014 Catalogue  ...  Product Title: Hornby 2014 CataloguenProduct Description: Hornby 2014 Catalogue Box Contains 1 x Hornby 2014 Catalogue
1  b17540ef7e86e461d37f3ae58b7b72ac  FunkyBuys® Large Christmas Holiday Express...  ...  Product Title: FunkyBuys® Large Christmas Holiday Express Festival Deluxe Railway Train SetnProduct Description: Size Name:Large FunkyBuys® Large Christmas Holiday Express Festival Deluxe Railway Train Set Light Up with Realistic Sounds Xmas Tree Decoration For Kids Gift
2  348f344247b0c1a935b1223072ef9d8a   CLASSIC TOY TRAIN SET TRACK CARRIAGES LIGHT...  ...  Product Title: CLASSIC TOY TRAIN SET TRACK CARRIAGES LIGHT ENGINE SOUNDS KIDS XMAS GIFTnProduct Description: BIG CLASSIC TOY TRAIN SET TRACK CARRIAGE LIGHT ENGINE SOUNDS KIDS XMAS GIFT This is a classic train set with a steam engine that features working headlights and realistic engine sounds. The tracks can be assembled in various configurations. Great gift for kids.
3  e12b92dbb8eaee78b22965d2a9bbbd9f        HORNBY Coach R4410A BR Hawksworth Corridor  ...  Product Title: HORNBY Coach R4410A BR Hawksworth Corridor 3rdnProduct Description: Hornby 00 Gauge BR Hawksworth 3rd Class W 2107 Corridor Coach R4410A
4  e33a9adeed5f36840ccc227db4682a36  Hornby 00 Gauge 0-4-0 Gildenlow Salt Co. Steam...  ...  Product Title: Hornby 00 Gauge 0-4-0 Gildenlow Salt Co. Steam Locomotive R9671nProduct Description: Hornby RailRoad 0-4-0 Gildenlow Salt Co. Steam Locomotive R9671

[5 rows x 13 columns]
```

### 第 2 步：连接到 Neo4j 并准备数据库

我们连接到我们的 Neo4j 图数据库，其中我们将存储知识图谱。

```py
# Connect to Neo4j (adjust credentials as needed)
graph = Graph("bolt://localhost:7687", auth=("neo4j", "YOUR_PASSWORD")) # replace this with your password

# Clear existing data (optional)
graph.run("MATCH (n) DETACH DELETE n")
```

使用`py2neo`库，我们建立与 Neo4j 数据库的连接。将`"YOUR_PASSWORD"`替换为您的实际 Neo4j 密码。命令`graph.run("MATCH (n) DETACH DELETE n")`删除数据库中所有现有的节点和关系，为我们新的知识图谱提供一个干净的起点。此步骤是可选的但推荐执行，以避免与现有数据冲突。

### 第 3 步：创建知识图谱

我们为产品、制造商和类别创建节点，并在它们之间建立关系。

```py
def create_knowledge_graph(df):
    # Create unique constraints
    try:
        # For Neo4j 5.x and later
        graph.run("CREATE CONSTRAINT product_id IF NOT EXISTS FOR (p:Product) REQUIRE p.uniq_id IS UNIQUE")
        graph.run("CREATE CONSTRAINT manufacturer_name IF NOT EXISTS FOR (m:Manufacturer) REQUIRE m.name IS UNIQUE")
        graph.run("CREATE CONSTRAINT category_name IF NOT EXISTS FOR (c:Category) REQUIRE c.name IS UNIQUE")
    except Exception as e:
        # For Neo4j 4.x
        try:
            graph.run("CREATE CONSTRAINT ON (p:Product) ASSERT p.uniq_id IS UNIQUE")
            graph.run("CREATE CONSTRAINT ON (m:Manufacturer) ASSERT m.name IS UNIQUE")
            graph.run("CREATE CONSTRAINT ON (c:Category) ASSERT c.name IS UNIQUE")
        except Exception as e:
            print(f"Warning: Could not create constraints: {e}")

    for _, row in df.iterrows():
        # Create Product node
        product = Node(
            "Product",
            uniq_id=row['uniq_id'],
            name=row['product_name'],
            description=row['product_description'],
            price=float(row['price_value']),
            currency=row['currency'],
            review_rating=float(row['average_review_rating']),
            review_count=int(row['number_of_reviews']),
            stock_type=row['stock_type'] if pd.notna(row['stock_type']) else None,
            description_complete=row['description_complete']
        )

        # Create Manufacturer node
        manufacturer = Node("Manufacturer", name=row['manufacturer'])

        # Create Category nodes from hierarchy
        categories = row['amazon_category_and_sub_category'].split(' > ')
        previous_category = None
        for cat in categories:
            category = Node("Category", name=cat.strip())
            graph.merge(category, "Category", "name")
            if previous_category:
                # Create hierarchical relationship between categories
                rel = Relationship(previous_category, "HAS_SUBCATEGORY", category)
                graph.merge(rel)
            previous_category = category
        # Merge nodes and create relationships
        graph.merge(product, "Product", "uniq_id")
        graph.merge(manufacturer, "Manufacturer", "name")
        # Connect product to manufacturer
        graph.merge(Relationship(product, "MANUFACTURED_BY", manufacturer))
        # Connect product to lowest-level category
        graph.merge(Relationship(product, "BELONGS_TO", previous_category))
# Create the knowledge graph
create_knowledge_graph(df)
```

此`create_knowledge_graph`函数遍历数据框`df`中的每一行。对于每个产品：

+   我们创建一个具有`uniq_id`、`name`、`description`、`price`、`currency`、`review_rating`、`review_count`、`stock_type`和`description_complete`等属性的`Product`节点。

+   我们根据`manufacturer`字段创建一个`Manufacturer`节点。

+   我们处理`amazon_category_and_sub_category`字段以创建`Category`节点的层次结构。我们通过`>`分隔符拆分类别，并为每个类别级别创建节点。

+   我们在类别之间建立`HAS_SUBCATEGORY`关系来表示层次结构。

+   我们在产品和其制造商之间创建`MANUFACTURED_BY`关系，以及在产品和最具体的类别之间创建`BELONGS_TO`关系。

+   我们使用`graph.merge`确保仅在节点和关系不存在时创建它们，防止在图中出现重复。

### 第 4 步：查询知识图谱并可视化结果

现在，让我们运行一个示例查询以从图中检索数据并可视化它。

```py
def run_query_with_viz(query, title, viz_query=None):
    print(f"n=== {title} ===")
    # Run and display query results as a DataFrame
    results = graph.run(query).data()
    df = pd.DataFrame(results)
    display(df)

    # Create visualization
    plt.figure(figsize=(12, 8))
    G = nx.Graph()
    # Add nodes and edges
    for record in results:
        product_name = record['Product']
        manufacturer_name = record['Manufacturer']
        G.add_node(product_name, label=product_name[:30], type='Product')
        G.add_node(manufacturer_name, label=manufacturer_name, type='Manufacturer')
        G.add_edge(product_name, manufacturer_name)
    # Draw graph
    pos = nx.spring_layout(G)
    nx.draw_networkx_nodes(G, pos, nodelist=[n for n, attr in G.nodes(data=True) if attr['type'] == 'Product'],
                           node_color='lightblue', node_size=500, label='Products')
    nx.draw_networkx_nodes(G, pos, nodelist=[n for n, attr in G.nodes(data=True) if attr['type'] == 'Manufacturer'],
                           node_color='lightgreen', node_size=700, label='Manufacturers')
    nx.draw_networkx_edges(G, pos)
    nx.draw_networkx_labels(G, pos)
    plt.title(title)
    plt.legend()
    plt.axis('off')
    plt.show()

# Find most expensive products
query1 = """
MATCH (p:Product)-[:MANUFACTURED_BY]->(m:Manufacturer)
RETURN m.name as Manufacturer, p.name as Product, p.price as Price
ORDER BY p.price DESC
LIMIT 5
"""
run_query_with_viz(query1, "Most Expensive Products")
```

你可能会注意到我们正在创建另一个名为`run_query_with_viz`的函数。我们这样做不仅仅是为了创建函数，而是因为这将允许我们同时对数据库运行查询并创建一个辅助函数来绘制结果。然而，你也可以在 Neo4j 中运行查询并获得更好的可视化效果。

在该函数中，我们运行 Cypher 查询并在 pandas DataFrame 中显示结果。我们使用 NetworkX 和 Matplotlib 处理可视化方面，显示产品和制造商之间的关系。

然后，我们调用该函数并传递一个查询以检索最昂贵的 5 个产品及其制造商和价格。这将返回：

```py
=== Most Expensive Products ===
Manufacturer Product Price
0 DJI DJI Phantom 2 with H3-3D Gimbal 995.11
1 Sideshow Indiana Jones - 12 Inch Action Figures: Indian... 719.95
2 AUTOart Autoart 70206 - Aston Martin V12 Vantage - 201... 648.95
3 Bushiroad Weiss Schwarz Extra Booster Clannad Vol.3 629.95
4 Dragon Panzer II - Kpfw - Ausf.C - DX'10 - 1:6th Scale 592.95
Number of visualization records: 10
```

![最昂贵产品可视化 – 图像由作者提供](img/e64c7643416bc52ee20ee7f428dd7021.png)

最昂贵产品可视化 – 图像由作者提供

在这种情况下，输出 DataFrame 显示了前 5 个最昂贵产品的制造商、产品和价格。可视化是一个图表，其中产品节点连接到制造商节点，不同的颜色代表不同的节点类型。

### 第 5 步：生成和存储嵌入

我们生成产品描述的嵌入以实现语义搜索。为此部分，您需要获取 Google AI Studio 的 API 密钥。别担心，这是完全免费的，获取一个只需要几分钟：

> [**获取 Gemini API 密钥 | Google AI 开发者**](https://ai.google.dev/gemini-api/docs/api-key)

```py
# Configure the embedding API (replace with your actual API key)
os.environ["GOOGLE_API_KEY"] = "your_api_key_here"
genai.configure(api_key=os.getenv("GOOGLE_API_KEY"))

# Test the embedding API
result = genai.embed_content(
    model="models/text-embedding-004",
    content="What is the meaning of life?",
    task_type="retrieval_document",
    title="Embedding of single string"
)
# Print a portion of the embedding vector
print(str(result['embedding'])[:50], '... TRIMMED]')
```

我们通过配置 `genai` 库并使用您的 API 密钥（将 `"your_api_key_here"` 替换为您的实际密钥）来设置嵌入 API。我们通过为样本文本生成嵌入并打印嵌入向量的部分来测试嵌入 API，以验证其是否正常工作。

```py
[-0.02854543, 0.044588115, -0.034197364, -0.004266 ... TRIMMED]
```

此输出显示了样本文本嵌入向量的开头。向量的实际长度为 768，因为这是 *text-embedding-004* 的维度。然而，请注意，不同的嵌入算法可能有不同的维度数。因此，它们可能提供不同的结果。

接下来，我们定义函数以生成产品描述的嵌入并将它们存储在知识图谱中。

```py
# Rate limiter decorator
@sleep_and_retry
@limits(calls=1500, period=60)
def get_embedding(text):
    try:
        result = genai.embed_content(
            model="models/text-embedding-004",
            content=text,
            task_type="retrieval_document",
        )
        return result['embedding']
    except Exception as e:
        print(f"Error getting embedding: {e}")
        return None

def add_embeddings_to_products(batch_size=50):
    # Get the total number of products to process
    total_query = """
    MATCH (p:Product)
    WHERE p.description_embedding IS NULL
      AND p.description IS NOT NULL
    RETURN count(p) AS total
    """
    total_result = graph.run(total_query).data()
    total_to_process = total_result[0]['total'] if total_result else 0
    print(f"Total products to process: {total_to_process}n")
    total_processed = 0
    # Initialize tqdm progress bar
    with tqdm(total=total_to_process, desc='Processing products', unit='product') as pbar:
        while True:
            # Get batch of products
            query = """
            MATCH (p:Product)
            WHERE p.description_embedding IS NULL
              AND p.description IS NOT NULL
            RETURN p.uniq_id AS id, p.description AS description
            LIMIT $batch_size
            """
            products = graph.run(query, parameters={'batch_size': batch_size}).data()
            if not products:
                break
            # Process each product in the batch
            for product in products:
                try:
                    if product['description']:
                        embedding = get_embedding(product['description'])
                        if embedding:
                            # Update product with embedding
                            graph.run("""
                            MATCH (p:Product {uniq_id: $id})
                            SET p.description_embedding = $embedding
                            """, parameters={
                                'id': product['id'],
                                'embedding': embedding
                            })
                    total_processed += 1
                    pbar.update(1)  # Update the progress bar
                except Exception as e:
                    print(f"Error processing product {product['id']}: {e}")
            # Add a small delay between batches
            time.sleep(1)
    print(f"nTotal products processed: {total_processed}")
    return total_processed
# Add embeddings to products
print("Adding embeddings to products...n")
total_processed = add_embeddings_to_products()
print(f"nProcess completed. Total products processed: {total_processed}")
```

`get_embedding` 通过使用 `ratelimit` 库来尊重 API 速率限制，检索给定文本的嵌入。

`add_embeddings_to_products` 函数：

+   获取需要嵌入的产品总数。

+   以批处理方式处理产品，为其描述生成嵌入。

+   使用新嵌入更新图中的 `Product` 节点。

+   使用进度条来显示处理状态。

+   在批次之间添加一个小延迟，以遵守 API 速率限制。

```py
Adding embeddings to products...

Total products to process: 7434
Processing products:   0%|          | 0/7434 [00:00<?, ?product/s]
Processing products: 100%|██████████| 7434/7434 [27:20<00:00, 4.53product/s]
Total products processed: 7434
Process completed. Total products processed: 7434
```

输出显示所有产品都已处理，并添加了嵌入。

### 第 6 步：验证嵌入

我们检查现在有多少产品有嵌入。

```py
# Verify embeddings
print("nVerifying embeddings:")
result = graph.run("""
MATCH (p:Product)
WHERE p.description_embedding IS NOT NULL
RETURN count(p) as count
""").data()
print(f"Products with embeddings: {result[0]['count']}")
```

此 Cypher 查询计算 `description_embedding` 不为空的 `Product` 节点的数量。我们打印计数以验证嵌入已成功添加到产品中。

```py
Verifying embeddings:
Products with embeddings: 7434
```

这确认了所有产品现在都有嵌入。

### 第 7 步：执行语义搜索

我们使用嵌入来根据用户的自然语言查询执行语义搜索。

```py
def semantic_search(query_text, n=5):
    # Get query embedding
    query_embedding = get_embedding(query_text)
    if not query_embedding:
        print("Failed to get query embedding")
        return []

    # Search for similar products using dot product and magnitude for cosine similarity
    results = graph.run("""
    MATCH (p:Product)
    WHERE p.description_embedding IS NOT NULL
    WITH p,
    reduce(dot = 0.0, i in range(0, size(p.description_embedding)-1) |
    dot + p.description_embedding[i] * $embedding[i]) /
    (sqrt(reduce(a = 0.0, i in range(0, size(p.description_embedding)-1) |
    a + p.description_embedding[i] * p.description_embedding[i])) *
    sqrt(reduce(b = 0.0, i in range(0, size($embedding)-1) |
    b + $embedding[i] * $embedding[i])))
    AS similarity
    WHERE similarity > 0
    RETURN
    p.name as name,
    p.description as description,
    p.price as price,
    similarity as score
    ORDER BY similarity DESC
    LIMIT $n
    """, parameters={'embedding': query_embedding, 'n': n}).data()
    return results

# Test the search with debug info
print("nTesting semantic search:")
results = semantic_search("Give me a set of cards", n=2)
print(f"nNumber of results: {len(results)}")
for r in results:
    print(f"nProduct: {r.get('name', 'No name')}")
    print(f"Price: ${r.get('price', 'N/A')}")
    print(f"Score: {r.get('score', 'N/A'):.3f}")
    desc = r.get('description', 'No description')
    print(f"Description: {desc}")
```

函数 `semantic_search` 为用户的查询生成嵌入。它使用 Cypher 查询计算查询嵌入与每个产品描述嵌入之间的余弦相似度。由于 Neo4j 的标准库可能没有内置的余弦相似度函数，我们使用点积和模长手动计算它。然后，它过滤出具有正相似度分数的产品，并按相似度排序返回前 `n` 个结果。

我们使用查询“给我一组卡片”测试了该功能，并打印出结果，包括产品名称、价格、相似度得分和描述。

```py
Testing semantic search:

Number of results: 2
Product: Yu-Gi-Oh Metal Raiders Booster
Price: $9.76
Score: 0.852
Description: 9 Cards Per Pack.
Product: AKB48 Trading Card Game &amp; Collection vol.1 Booster (15packs)
Price: $12.25
Score: 0.827
Description: 15 packs, 6 cards per pack.
```

这个输出显示，语义搜索成功检索到了与卡组相关的产品，即使确切的措辞与查询不同。

## 结论

在这个练习中，我们加载并预处理了一个亚马逊玩具产品数据集。接下来，我们通过添加产品、制造商和节点以及它们之间的关系创建了知识图谱。对于每个节点，我们为产品描述生成了嵌入并将其存储在知识图谱中。最后，我们使用嵌入执行语义搜索，以找到匹配自然语言查询的产品。

在这个应用中，我展示了使用余弦相似度实现的图 RAG 的基本示例。它的简单性也带来了它的局限性。这可能不是你想要用于你业务的东西。相反，考虑使用利用 PageRank 算法或其他检索函数的更先进的方法。或者考虑使用像 Llama Index 或 Langchain 这样的易于使用的框架，它们提供了与嵌入模型和 Neo4j 的无缝集成。关于这个话题的更多文章即将到来！
