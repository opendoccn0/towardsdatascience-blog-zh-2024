# 实施生成和分析模型以创建和丰富 RAGs 的知识图谱

> 原文：[`towardsdatascience.com/implementing-generative-and-analytical-models-to-create-and-enrich-knowledge-graphs-for-rags-35b1ae701a4d`](https://towardsdatascience.com/implementing-generative-and-analytical-models-to-create-and-enrich-knowledge-graphs-for-rags-35b1ae701a4d)

检索增强生成（RAG）系统是生成式 AI 和基于检索技术的先进组合。RAGs 的目的是通过将*外部检索数据*纳入生成过程来提高生成文本的质量。这种集成的基础是应用**知识图谱**，它在许多方面显著增强了 RAGs 的功能。让我们了解在 RAGs 中使用知识图谱的优势：

![RAGs 中使用知识图谱的优势：（作者）](img/8a415820b064ecb3e8d367e9d18b9d88.png)

RAGs 中使用知识图谱的优势：（作者）

1.  *可靠的领域语料库:* 知识图谱是有结构的数据库，存储和排列不同领域实体的事实、关系和语义信息。它们提供了一个大型、特定领域的语料库，以支持 RAG 系统，以便检索相关数据。

1.  *减轻文本生成中的幻觉:* 采用生成式 AI 的一个显著缺点是“幻觉”的普遍存在——这表示产生不准确或欺骗性信息，冒充事实。通过知识图谱，RAG 系统在将事实纳入生成内容之前，先对其进行验证步骤。这也可以表现为“可解释性”，如果需要的话。

1.  *响应性能优化:* 知识图谱通过促进上下文感知检索来增强 RAG 系统的性能。它们使系统能够理解单个事实以及功能组件之间的相互关系。

1.  *动态知识综合:* 知识图谱可以存储与数据相关的时间戳，并确保在变化和演变剧烈的领域使用最新和更新的信息，确保生成的内容准确反映了最新和最精确的信息。

> 知识图谱对于检索增强生成系统至关重要，而不仅仅是补充。这些基础设施组件提高了数据检索效率，减少了内容生成错误，并更新了信息输出。RAGs 在 AI 驱动的内容生成中变得更加可靠和有效。

创建和增强知识图谱不再是手动任务。多个生成和分析模型通过嵌入新的推断事实来创建新的知识图谱并增强现有知识。事实嵌入将事实（通常包括实体及其关系）转换为连续向量的低维空间。知识图谱中的事实不过是三元组（实体 1，关系，实体 2）。这些三元组被嵌入到向量空间中，其中相关的几何关系准确地代表了知识图谱内的语义关系。在本文（系列）中，我们探讨了用于创建和丰富这些知识图谱的生成、分析和混合模型。

*****免责声明**：我受到了一些专注研究中的杰出工作的启发，请检查本文底部参考文献。请注意，目前正在对 RAG 效率的测量准确性进行基准测试研究*

本文的第一部分包含以下章节：

1.  **第一部分**：了解所有可利用的模型[生成、分析和混合]，这些模型可用于创建和丰富图

1.  **第二部分**：比较和对比优势、局限性、适用任务、技术栈、复杂性和实现方法

1.  **第三部分**：对于每个生成模型，考虑一个真实世界的数据集，并使用动手编码和指导来实现它。*[本文将仅关注三个生成模型]*

最后，评估图的最佳输出，并使用它来增强你的 RAG。参考我之前的文章[如何在 RAG 中使用知识图谱](https://medium.com/@sunila-gollapudi/using-knowledge-graphs-to-enhance-retrieval-augmented-generation-rag-systems-14197efc1bab)和[如何结合文本和知识嵌入以实现性能更好的 RAG](https://medium.com/towards-data-science/combine-text-embeddings-and-knowledge-graph-embeddings-in-rag-systems-5e6d7e493925)。

* * *

> **第一部分**

## 创建和丰富知识图谱的模型

为了增强或创建新的知识图谱，可以使用许多生成和分析模型。在本节中，我们将列出所有模型，并了解当这些模型应用于图数据时，每个模型帮助实现的任务。

![创建和丰富知识图谱的模型（按作者）](img/99aa17d9bea7eb1baa311d0ac0c2420a.png)

创建和丰富知识图谱的模型（按作者）

**生成模型**

生成模型专门设计用于生成**新的图**数据，这些数据超出了训练集中学习到的内容。理解结构的潜在分布是完成此任务所必需的。通常，它们在需要创建独特图结构的情况下实现，例如在**合成图生成或数据增强**的情况下。本文涵盖的生成模型包括**GraphRNN**、**VAE**和**扩散模型**。

**分析模型**

在图上应用分析模型以分析数据和生成见解。这些模型不会生成新的图，但有助于理解和探索现有图中的结构和特征信息，用于分类、预测和聚类等任务。本文涵盖的一些分析模型包括 GNN、GAT 和知识图谱嵌入模型。

**混合模型（生成和分析模型）**

模型如 GAE 具有分析和生成图的能力。它们获得具有分析价值的表示，可用于图数据的重建或生成，使它们成为图机器学习工具箱中的灵活工具。

> **第二部分**

## 模型比较

每个模型都有其独特的优势和用途。选择合适的模型取决于手头的特定任务和需要处理的图数据的固有属性。通过全面理解领域问题，我们可以部署针对特定要求的最有效模型，并采用适合的实现技术栈。

![比较模型以创建和增强知识图谱（作者提供）](img/1e8a5823f8f4bdce9f3075aae85192b9.png)

比较模型以创建和增强知识图谱（作者提供）

在以下章节中，我们将实现每个生成模型并评估图输出。下面选取的示例故意使用更简单的情况以简化概念的解释。

### **药物-蛋白数据集 [SNAP]**

> 考虑中的数据集：*BioSNAP 药物-蛋白数据：[`snap.stanford.edu/biodata/datasets/10015/10015-ChG-TargetDecagon.html`](https://snap.stanford.edu/biodata/datasets/10015/10015-ChG-TargetDecagon.html)

提供的数据集包含关于药物及其相应靶蛋白的数据，这些数据通过生物学实验或药理学研究得到了验证。这个数据集是全面的，包含药物和基因节点数据。

**SNAP 数据集是 BSD 许可证，可用于学术和商业用途。**

* * *

> **第三部分 – 生成模型**

### 生成模型 3.1

## GraphRNN [图循环神经网络] 用于图

GraphRNN 是一种创新方法，它利用循环神经网络（RNNs）创建复杂和逼真的图。传统的图生成方法通常依赖于预先建立的模型或启发式方法，这些方法可能无法捕捉到现实世界图中观察到的复杂模式。

> GraphRNN 是一种生成模型，它专门开发用于通过利用现有图数据集获得的知识来创建图。GraphRNN 使用 RNNs 有效地模拟图生成的顺序过程，使其能够捕捉图的局部和全局结构特性。这种方法与传统方法有所不同。

从上面的比较表中，我们可以看到 GraphRNN 通过利用现有图的数据库，在生成新的图结构方面非常有效。现在，我将指导您通过一个使用 GraphRNN 生成基本图的示例。

在这里，我提出一个详细的策略来推进这个数据集：

![GraphRNN 生成新的知识图谱 [作者]](../Images/7ed4c8e018e97ffe1ede7b654375cf2b.png)

GraphRNN 生成新的知识图谱 [作者]

**先决条件：** 安装所需的库：PyTorch、Networkx 和 matplotlibp

**步骤 1：下载和处理数据**

使用上述链接从上述 bioSMAP 数据集链接下载药物-蛋白质数据集。我从完整数据集的子集中提取数据并加载以创建初始知识图谱。

```py
import pandas as pd

file_path = '/content/sample_data/Drug-Protein-Small.csv'
data = pd.read_csv(file_path)
print(data.head())
```

加载的数据集输出如下：

```py
 Drug           Protein  Interaction
0  CID000003488   1559.0          1.0
1  CID000003488   8647.0          0.0
2  CID000077992   3351.0          0.0
3  CID000077992   3350.0          1.0
4  CID000077992   3352.0          1.0
```

**步骤 2：构建知识图谱**

在理解数据结构之后，我们将继续构建一个图，该图以视觉方式表示药物和靶点及其相互作用。我们将使用 NetworkX 框架构建图。我们将使用 Python 库（如 NetworkX）将此数据转换为图结构。在这个表示中，节点是药物和蛋白质，边是相互作用。

```py
import networkx as nx
import matplotlib.pyplot as plt

G = nx.from_pandas_edgelist(data, 'stitch_id', 'protein_id', create_using=nx.Graph())

def visualize_graph(graph, title="Graph Visualization"):
    plt.figure(figsize=(10, 10))
    pos = nx.spring_layout(graph)
    nx.draw(graph, pos, with_labels=True, node_color='lightblue', edge_color='#3b0a45', node_size=100, font_size=6)
    plt.title(title)
    plt.show()

visualize_graph(G, "Initial Drug-Protein Interaction Graph")
```

数据集初始图的输出如下：

![药物-蛋白质数据集的初始图 [作者]](../Images/d4ba1cfddce2e4e810ed946c5fdd6892.png)

药物-蛋白质数据集的初始图 [作者]

**步骤 3：实现 GraphRNN**

*3.1 将图转换为 GraphRNN 模型的邻接矩阵，并将标签存储以打印新图：*

```py
# Assuming 'Drug' and 'Protein' columns exist with a binary interaction column 'Interaction'

# If you pivot this data to create the graph (optional depending on your approach)
interaction_matrix = data.pivot_table(index='Drug', columns='Protein', values='Interaction', fill_value=0)

# Create index-to-label mapping
index_to_label = {i: drug for i, drug in enumerate(interaction_matrix.index)}

# You might also need to map proteins if they are columns and involved in graph generation
protein_index_to_label= {i + l: protein for i, protein in enumerate(interaction_matrix.columns)}
```

*3.2 定义和训练 GraphRNN 模型*

**模型实例化：** 输入层、隐藏层和输出层的大小已确定。输入大小和输出大小均为 99，这很可能反映了邻接矩阵（图中包含 99 个节点）。

**优化器，损失函数：** Adam 优化器因其效率和自适应学习率而成为流行的神经网络训练器。对于二分类，使用 BCELoss（二元交叉熵损失）损失函数。此函数衡量实际值与预测概率之间的差异，非常适合图链接预测。

```py
import torch.nn as nn

class GraphRNN(nn.Module):
    def __init__(self, input_size, hidden_size, output_size):
        super(GraphRNN, self).__init__()
        self.rnn = nn.GRU(input_size=input_size, hidden_size=hidden_size, batch_first=True)
        self.fc = nn.Linear(hidden_size, output_size)

    def forward(self, x):
        x, _ = self.rnn(x)  # Ignore hidden state
        x = self.fc(x)
        return torch.sigmoid(x)  # Use sigmoid to output probabilities

# Instantiate the model
model = GraphRNN(input_size=99, hidden_size=64, output_size=99)
```

**训练循环：** 网络使用具有不同图结构的邻接矩阵的 adj_tensor 进行了 200 个周期的训练。对每个邻接矩阵进行正向传递，并将损失与实际矩阵进行比较。此损失调整模型权重。每 10 个周期累积并打印损失，以跟踪训练进度并评估模型重建输入图的效果。这种设置对于将每个图表示为序列或序列集的图数据任务来说是典型的，目标是准确预测或重建。

```py
# Train the model (simplified example)
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
criterion = nn.BCELoss()  # Use Binary Cross-Entropy loss for binary classification

# Assuming batch size of 1 for simplicity
for epoch in range(200):  # Training for 200 epochs
    total_loss = 0
    for adj_t in adj_tensor:
        optimizer.zero_grad()
        output = model(adj_t.unsqueeze(0))  # Add batch dimension
        loss = criterion(output, adj_t.unsqueeze(0))
        loss.backward()
        optimizer.step()
        total_loss += loss.item()
    if (epoch + 1) % 10 == 0:
        print(f'Epoch {epoch+1}, Loss: {total_loss/len(adj_tensor)}')
```

协作笔记本的输出如下：

```py
Epoch 10, Loss: 0.00032655306752374857
Epoch 20, Loss: 4.582361790851038e-05
Epoch 30, Loss: 1.8102605722423036e-05
Epoch 40, Loss: 8.829843779099662e-06
Epoch 50, Loss: 4.680652554353318e-06
...
Epoch 200, Loss: 3.369176377562367e-09
```

**步骤 5：整合新发现的结果**

最后，让我们使用训练好的模型创建一个新的图

```py
with torch.no_grad():
    new_adj = model(torch.zeros(1, 99, 99))  # Start with a zero matrix
# Generate the graph (assuming you already have 'new_adj' from your VAE model)
new_graph = nx.from_numpy_array(new_adj.squeeze().numpy() > 0.5)

# Apply the label mapping to the nodes
new_graph = nx.relabel_nodes(new_graph, protein_index_to_label)
new_graph = nx.relabel_nodes(new_graph, index_to_label)

visualize_graph(new_graph, "Newly created Graph using GraphRNN")
```

![使用 GraphRN 创建的新图 [作者](https://miro.medium.com/1*D0nEwc0soNevCjqKJTSY8g.png)]

> 整个过程涉及加载真实世界数据集，创建图，可视化它，训练 GraphRNN 模型，并利用该模型生成新的潜在药物-蛋白质相互作用。这种方法利用真实世界数据有效地应用生成图模型，非常适合研究计算药物发现领域中的新相互作用。

* * *

### 生成模型 3.2

## [VAE] 图的变分自动编码器

**变分自动编码器**是一种在贝叶斯推理框架内运行的生成模型。它们使用深度学习技术来获取关于训练数据潜在概率分布的知识。一个 VAE 由两个主要组件组成：

1.  **编码器**负责将输入数据压缩成一系列潜在变量，通常使用一系列神经网络层。编码器提供表示数据的概率分布的参数。

1.  **解码器**组件利用神经网络从压缩形式（称为潜在表示）重构输入数据。

> 在训练过程中，参数被微调以最小化重建损失，该损失评估解码器从潜在表示中重现输入数据的准确性，以及 Kullback-Leibler 散度，它衡量两个概率分布之间的差异。

**在图中使用 VAE 的好处**

+   **创建独特的图结构：**VAEs 能够通过获取现有图中发现的复杂分布的知识来生成新的图数据。这在探索潜在新结构可以产生有价值见解的领域特别有价值，例如在药物发现或社交网络分析领域。

+   使用**数据增强**技术，可以生成新的图实例以增强训练数据集并提高基于图的机器学习模型的性能。

+   **特征提取：**通过将图压缩到潜在空间，VAEs 能够将图属性编码到压缩表示中。这可以为各种下游任务提供价值，包括图分类或聚类。

**实现知识图谱 VAE 的步骤指南*****

![VAEs 用于生成新的或丰富知识图谱 [作者]](../Images/72dc2285e5f2451e18e5c9014e15e02c.png)

VAEs 用于生成新的或丰富知识图谱 [作者]

******重要提示：**预置要求，步骤 1 和步骤 2，遵循在 GraphRNN 部分中解释的相同说明。*

**步骤 3：实现 VAE 模型**

在这一步，我们建立了变分自动编码器（VAE）的架构，它在获取图的邻接矩阵的潜在表示中起着关键作用。

*3.1 定义 VAE 模型*

在这一步，我们定义了用于图邻接矩阵潜在表示的变分自编码器（VAE）的架构。训练 VAE 包括优化编码器和解码器的参数，以最小化输入邻接矩阵与其重建之间的损失。VAE 由两个主要组件组成：编码器和解码器。

**编码器**编码器的主要任务是压缩输入数据，例如表示药物-蛋白质相互作用的邻接矩阵，到一个更紧凑和集中的形式，称为潜在空间。这是通过利用一系列线性（全连接）层并应用非线性激活（本例中为 ReLU）来逐渐降低输入数据的维度来实现的。编码器的最终输出由捕获重建输入数据所需信息的潜在变量组成。

代码定义了一个具有以下层的编码器：

1.  **输入层**接受输入数据，它表示邻接矩阵的维度。

1.  **隐藏层**：一系列降低维度的层，使用 ReLU 激活函数进行非线性处理，并增强模型的复杂性。

1.  **潜在空间层**是编码器的最后一层，它产生数据的潜在表示。

**解码器**解码器的功能是尽可能准确地使用潜在表示重建原始输入数据。这个过程涉及通过逐步增加潜在表示的维度来逆转编码过程，以匹配原始输入大小。解码器的输出是一个重建的邻接矩阵，在最后一层使用 sigmoid 激活函数来确保输出值落在 0 到 1 的范围内，这对于图邻接矩阵中的二进制数据来说是非常理想的。

解码器的结构类似于编码器，通过使用潜在变量反向重建邻接矩阵。

1.  从**潜在变量**开始，初始化潜在输入层。

1.  **隐藏层**将维度恢复到其原始大小。

1.  **输出层**生成重建的邻接矩阵，使用 sigmoid 激活函数确保输出值限制在 0 到 1 的范围内。

> 这个框架使 VAE 能够获取图结构的简洁描述，并生成在训练过程中遇到的具有统计相似性的新图。

```py
import torch
from torch import nn, optim

class VAE(nn.Module):
    def __init__(self, input_dim):
        super(VAE, self).__init__()
        self.encoder = nn.Sequential(
            nn.Linear(input_dim, 100),
            nn.ReLU(),
            nn.Linear(100, 50),
            nn.ReLU(),
            nn.Linear(50, 20)  # This will output the latent dimension
        )
        self.decoder = nn.Sequential(
            nn.Linear(20, 50),
            nn.ReLU(),
            nn.Linear(50, 100),
            nn.ReLU(),
            nn.Linear(100, input_dim),
            nn.Sigmoid()  # Use sigmoid to ensure outputs are between 0 and 1
        )

    def forward(self, x):
        z = self.encoder(x)
        return self.decoder(z)

# Initialize the VAE
input_dim = interaction_matrix.shape[1]  # number of proteins
vae = VAE(input_dim=input_dim)
```

**步骤 3.2 训练 VAE**

训练 VAE 需要优化编码器和解码器的参数，以最小化输入邻接矩阵与其重建之间的损失。所使用的损失函数是二元交叉熵损失，它非常适合在图邻接矩阵中常见的二进制数据。

训练过程使用了一个名为 Adam 的优化器，以其在处理稀疏梯度方面的效率以及在调整不同权重的学习率方面的适应性而闻名。**二元交叉熵损失**量化了邻接矩阵中观察到的值与解码器生成的预测值之间的差异

训练运行指定数量的周期，代表整个数据集的一次完整遍历。在每个周期中，使用 optimizer.zero_grad() 将优化器的梯度设置为零。将输入张量通过 VAE 可以得到模型的重建邻接矩阵。

+   将重建的输出与原始输入进行比较，以计算损失。

+   Loss.backward() 通过反向传播更新模型权重。

+   优化器使用梯度更新模型参数（optimizer.step()）。

+   损失值在整个训练过程中显示，以跟踪进度并进行调整，例如更改学习率或周期。

```py
optimizer = torch.optim.Adam(vae.parameters(), lr=0.001)
criterion = nn.BCELoss()
epochs = 100
input_tensor = torch.tensor(adjacency_matrix, dtype=torch.float32)

for epoch in range(epochs):
    optimizer.zero_grad()
    outputs = vae(input_tensor)
    loss = criterion(outputs, input_tensor)
    loss.backward()
    optimizer.step()
    if epoch % 10 == 0:
        print(f'Epoch {epoch}, Loss: {loss.item()}')
```

输出与 oss 函数/周期的结果如下：

```py
Epoch 0, Loss: 0.6963541507720947
Epoch 10, Loss: 0.6716635227203369
Epoch 20, Loss: 0.6221835613250732
Epoch 30, Loss: 0.48909738659858704
Epoch 40, Loss: 0.23997312784194946
```

> 训练过程允许 VAE 高效地将图的结构信息编码到潜在空间中，然后解码以重建图。重建的质量可以作为模型性能及其使用学习分布生成逼真图的容量的指标。

**步骤 5：生成新的图**

使用训练好的模型生成新的图。

```py
with torch.no_grad():
    sample = torch.randn(1, 64)  # Generate a random latent vector
    generated_matrix = vae.decoder(sample)
    print(generated_matrix)
```

新生成的邻接矩阵的输出如下。使用这个矩阵创建一个新的图。

```py
tensor([[0.4930, 0.4707, 0.4603, 0.4887, 0.5281, 0.5275, 0.4841, 0.4661, 0.5138,
         0.4350, 0.4646, 0.4732, 0.4951, 0.5150, 0.4886, 0.4639, 0.4906, 0.4774,
         0.5030, 0.4478, 0.5161, 0.4951, 0.4475, 0.5236, 0.5367, 0.4726, 0.5264,
         0.4875, 0.5230, 0.5047, 0.4568, 0.4803, 0.4753, 0.4704, 0.4897, 0.5096,
         0.5130, 0.4968, 0.5014, 0.4583, 0.4765, 0.5401, 0.5193, 0.5270, 0.5005,
         0.4927, 0.5322, 0.5051, 0.5398, 0.5179, 0.4905, 0.5042, 0.5142, 0.5199,
         0.5199, 0.5213, 0.5105, 0.4526, 0.5220, 0.5568, 0.5225, 0.4491, 0.5013,
         0.5148]])
```

### 生成模型 3.3

## 图的扩散模型

扩散模型是模拟信息、行为或状态通过网络传播的计算框架。它们在广泛的领域中得到了广泛的应用，如流行病学、社交网络分析、市场营销等。在图方面，扩散模型为实体（节点）之间的相互作用以及网络中关系的传播提供了有价值的见解。

根据它们如何模拟通过网络传播信息、行为或状态，有不同方式对扩散模型进行分类。以下是一些最常见的类型。在这篇文章中，我们将实现图上的 *独立级联模型*。

![扩散模型分类 [作者]](../Images/cbc6afd5b9fc495f5f885a758803db81.png)

扩散模型分类 [作者]

**独立级联（IC）模型**是一个广泛使用的扩散模型，通常用于模拟信息、行为或疾病在网络中的传播。这个模型，连同线性阈值模型，在社会网络分析和流行病学中被广泛利用，以深入了解个人或节点之间的影响或传染的传播。在图中实现扩散模型

这里简要概述了在图中利用扩散模型的方法：

![使用扩散模型增强图的信息实现步骤 [作者]](../Images/f81abfc35024d59b2b1a61f12b915405.png)

使用扩散模型增强图的信息实现步骤 [作者]

**步骤 1：初始图表示**

使用 NetworkX 在 Python 中实现独立级联模型，模拟引用网络中的扩散过程。考虑 AI 论文和引用数据。[!0 篇论文被考虑]

![为 RAG 创建和丰富知识图谱的生成和分析模型实现 [作者]](../Images/d2baaf29761a051ec7ca713bc6f679b9.png)

为 RAG 创建和丰富知识图谱的生成和分析模型实现 [作者]

**步骤 2**：扩散过程

我们定义了模拟扩散过程的**独立级联模型**函数。

+   **激活**：对于指定的概率（`prob=0.3`）。每个激活的节点都可以激活其非激活的邻居

+   **传播**：最近激活的节点在下一轮中努力激活其休眠的邻居。

+   添加新节点：不时地，额外的节点被纳入图中，以模拟新研究论文的加入

```py
def independent_cascade_with_new_nodes(G, seeds, prob=0.3):
    new_edges = []
    new_nodes = []
    activated_nodes = set(seeds)
    newly_activated_nodes = set(seeds)

    while newly_activated_nodes:
        next_activated_nodes = set()
        for node in newly_activated_nodes:
            neighbors = set(G.successors(node)) - activated_nodes
            for neighbor in neighbors:
                if random.random() < prob:
                    next_activated_nodes.add(neighbor)
                    new_edges.append((node, neighbor))

            # Adding new nodes with a certain probability
            if random.random() < prob:
                new_node = f"Paper {chr(75 + len(new_nodes))}"  # Generate a new paper name starting from 'K'
                new_nodes.append(new_node)
                G.add_node(new_node)
                new_edge = (node, new_node)
                new_edges.append(new_edge)
                next_activated_nodes.add(new_node)

        newly_activated_nodes = next_activated_nodes
        activated_nodes.update(newly_activated_nodes)
```

```py
 return new_edges, new_node
```

**步骤 3**：通过迭代改进图和细化

在扩散过程中发现的新边被纳入图中，通过额外的连接丰富了图。这我们在两个迭代中都可以看到。

```py
# First iteration of the diffusion process
new_edges, new_nodes = independent_cascade_with_new_nodes(G, seeds)
print("New edges identified through diffusion:", new_edges)
print("New nodes added through diffusion:", new_nodes)
G.add_edges_from(new_edges)

# Update labels to include new nodes
for new_node in new_nodes:
    papers[new_node] = new_node

# Visualize the enhanced graph
visualize_graph(G, "Enhanced Citation Network after First Iteration", 'lightgreen')

# Second iteration of the diffusion process
new_edges, new_nodes = independent_cascade_with_new_nodes(G, seeds)
print("New edges identified in the second iteration:", new_edges)
print("New nodes added in the second iteration:", new_nodes)
G.add_edges_from(new_edges)

# Update labels to include new nodes
for new_node in new_nodes:
    papers[new_node] = new_node

# Visualize the further enhanced graph
visualize_graph(G, "Enhanced Citation Network after Second Iteration", 'lightcoral')
```

第一次迭代的输出：

```py
New edges identified through diffusion: [('Paper A', 'Paper K'), ('Paper B', 'Paper D'), ('Paper D', 'Paper F'), ('Paper K', 'Paper L'), ('Paper F', 'Paper H'), ('Paper H', 'Paper J'), ('Paper H', 'Paper M'), ('Paper J', 'Paper N')]
New nodes added through diffusion: ['Paper K', 'Paper L', 'Paper M', 'Paper N']
```

![应用扩散模型第一次迭代的输出 [作者]](../Images/564cb13b68339b0ec847596a6fc74e6d.png)

应用扩散模型第一次迭代的输出 [作者]

第二次迭代的输出：

```py
New edges identified in the second iteration: [('Paper A', 'Paper C'), ('Paper A', 'Paper K'), ('Paper K', 'Paper L'), ('Paper K', 'Paper K')]
New nodes added in the second iteration: ['Paper K']
```

![应用扩散模型第二次迭代的输出 [作者]](../Images/fdc14f2ddf52eb483b4992360c1572c1.png)

应用扩散模型第二次迭代的输出 [作者]

> **扩散模型**在洞察信息、行为或状态在网络中的传播方面发挥着关键作用。通过将您的数据表示为图并应用这些模型，您可以发现之前未知的关系，丰富您的知识图谱，并更深入地理解数据中的模式。对于那些对建模疾病传播、分析社交网络或研究新技术采用感兴趣的人来说，扩散模型提供了一个坚实的框架来探索和洞察扩散过程。

## 摘要

本文探讨了知识图谱如何增强 RAG。我们探讨了拥有信息丰富的知识图谱的重要性以及可以用来创建或改进它们的各种模型。这是该系列的第一部分，我们将深入研究三种生成模型的实际应用：GraphRNN、VAE 和扩散模型。在下一篇文章中，我们将展示三种分析模型 GNN、GAT 和知识图谱嵌入的实现。

## 参考文献和引用

1.  [`arxiv.org/abs/1802.08773`](https://arxiv.org/abs/1802.08773) – GraphRNN 论文

1.  [`academic.oup.com/bioinformatics/article/36/2/603/5542390`](https://academic.oup.com/bioinformatics/article/36/2/603/5542390)

1.  [`arxiv.org/abs/2312.16890`](https://arxiv.org/abs/2312.16890) / [`github.com/HKUDS/DiffKG`](https://github.com/HKUDS/DiffKG)

1.  [`link.springer.com/chapter/10.1007/978-3-031-00126-0_15`](https://link.springer.com/chapter/10.1007/978-3-031-00126-0_15)

**本文中使用的药物数据集的引用**

+   Zitnik, M.; Rok Sosič, S.M.; Leskovec, J. BioSNAP 数据集：斯坦福生物医学网络数据集集合。2018\. 在线可用：**[`snap.stanford.edu/biodata`](http://snap.stanford.edu/biodata)**（访问日期：2022 年 7 月 22 日）。
