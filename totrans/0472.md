# 图神经网络第二部分。图注意力网络与 GCNs 的比较

> 原文：[`towardsdatascience.com/graph-neural-networks-part-2-graph-attention-networks-vs-gcns-029efd7a1d92`](https://towardsdatascience.com/graph-neural-networks-part-2-graph-attention-networks-vs-gcns-029efd7a1d92)

**欢迎来到关于 GNN 架构的第二篇文章！在前一篇文章中，我们通过在模型中使用图卷积网络（GCN）引入图结构，在 Cora 数据集上实现了令人瞩目的准确率提升。本文解释了图注意力网络（GATs），这是图神经网络的基本架构之一。我们能否通过 GAT 进一步提高准确率？**

首先，让我们谈谈 GATs 和 GCNs 之间的区别。然后我们训练一个 GAT，并将准确性与 GCN 和基本神经网络进行比较。

> 这篇博客文章是系列文章的一部分。你是 GNN 的新手吗？我建议你从[第一篇文章](https://medium.com/towards-data-science/graph-neural-networks-part-1-graph-convolutional-networks-explained-9c6aaa8a406e)开始，它解释了图、神经网络、数据集和 GCNs。

* * *

## 图注意力网络

在我之前的文章中，我们看到了 GCN 的实际应用。让我们更进一步，看看图注意力网络（GATs）。你可能还记得，GCN 对所有邻居一视同仁。对于 GATs 来说，情况则不同。GATs 允许模型为不同的邻居学习不同的重要性（注意力）分数。它们通过使用注意力机制来聚合邻居信息（这可能让你想起，这些机制也被用于[transformers](https://machinelearningmastery.com/the-transformer-attention-mechanism/)）。

这是如何工作的？在 GCN 中，我们只看了节点的*度*。另一方面，GATs 还考虑了*特征值*来为不同的邻居分配注意力分数。

因此，而不是对所有邻居一视同仁，引入了一种注意力机制，为不同的邻居分配不同的重要性级别。这使得网络能够关注图结构中最相关的部分，本质上是在进行预测时学习“看哪里”。

那么，GATs 中的注意力机制是如何工作的呢？让我们来分解一下。

### 第一步：计算注意力分数

对于每个节点，我们为每个相邻节点计算一个注意力分数。这个分数是衡量特定邻居的特征在更新当前节点特征时重要性的一个指标。这个分数是在训练过程中学习的，因此模型决定哪些节点对每个任务最重要。

> 在 GATs 中有多种计算注意力分数的方法。在这篇文章中，我解释的是[第二个版本](https://arxiv.org/abs/2105.14491)，而不是[第一个版本](https://arxiv.org/pdf/1710.10903)，因为这种方法大多数时候比原始方法更有效。

从数学上讲，给定一个节点 *i* 和它的邻居 *j*，注意力系数的计算如下：

**特征转换**我们从节点*i*和*j*的两个特征向量开始，第一步是应用共享权重矩阵*W*到特征上：

![图片](img/bb659aa81c1a07057be553897e2eda41.png)

接下来，将转换后的特征相加（在原始 GAT 版本中，特征是连接的）：

![图片](img/283bc2dd160dc08ab8d5e3c62ef6413f.png)

**分数计算**现在我们可以使用 LeakyReLU 函数计算原始（未归一化）的注意力分数：

![图片](img/d360e0d4e2d5050d3e6f2934f597e749.png)

### 第 2 步：归一化注意力分数

上一步的原始注意力分数通过 softmax 函数在节点*i*的所有邻居中归一化。这确保了系数易于解释（因为每个节点的系数之和为 1）：

![图片](img/9d364ba002cff7deac32daf019e56d34.png)

归一化的注意力系数决定了每个邻居*j*对节点*i*的新特征表示的贡献程度。

### 第 3 步：聚合邻居信息

最后，节点*i*的新特征表示是通过其邻居的转换特征的加权求和来计算的，其中权重由注意力系数给出：

![图片](img/044b09fb557daab7b31996374ba78a1d.png)

因此，我们现在得到了我们的注意力分数和更新的特征表示！让我们继续另一个 GATs 的重要方面，多头注意力。

### 多头注意力

就像 transformers 一样，GATs 通常使用*[多头注意力](https://paperswithcode.com/paper/attention-is-all-you-need)*来提高其性能。但多头注意力是什么意思，为什么它如此有益？

多头注意力指的是并行运行几个独立的注意力机制，或*头部*。每个这些头部独立地为节点的邻居计算注意力分数，学习专注于图结构或节点特征的不同方面。在这些头部处理完图之后，它们的输出要么连接，要么平均，以形成最终的节点表示。

所以使用多个头部而不是一个的关键原因之一是学习不同的模式，因为每个注意力头都有其可学习的参数，并且可以学习专注于邻居的不同部分。另一个原因是它稳定了训练过程。你可以将其与集成比较，其他头部可以补偿一个“噪声头部”。

![一个中心节点有 6 个邻居。两个不同的注意力头由蓝色和绿色箭头表示。箭头的粗细代表不同的重要性级别（注意力分数）。图片由作者提供。](img/5e289d558e65f5334b3e4267d442b35d.png)

一个中心节点有 6 个邻居。两个不同的注意力头由蓝色和绿色箭头表示。箭头的粗细代表不同的重要性级别（注意力分数）。图片由作者提供。

GATs 中多头注意力是如何实现的？第一步是每个注意力头独立地计算它自己的注意力分数和新的节点特征集。对于*N*个头，以及给定的节点*i*，我们将得到*N*个不同的特征变换集。接下来，所有输出都是连接（堆叠）或平均。连接更常见，因为它增加了模型的表达能力，但另一方面，输出维度会更大。平均有助于平滑不同头之间的差异。一个普遍的规则是，当它是网络中的隐藏层时使用连接，当它是最后一层时使用平均。当所有注意力头结合时，我们希望得到一个关于图的全面视图，因为不同的头对图中关系有不同的视角。

![根据 Dall·E 的多个头](img/3f6d558ed78e46dad41daefbae9fca04.png)

根据 Dall·E，使用多个头。

### PyTorch 实现

让我们在 Python 中实现一个 GAT，并在 Cora 数据集上对其进行训练。你可以使用与[前一篇帖子](https://medium.com/towards-data-science/graph-neural-networks-part-1-graph-convolutional-networks-explained-9c6aaa8a406e)相同的设置。

```py
from torch_geometric.nn import GATv2Conv  # use GATConv for the first GAT version
import torch
import torch.nn.functional as F

class GAT(torch.nn.Module):
    def __init__(self, input_dim, hidden_dim, output_dim, heads=8):
        super().__init__()
        self.gat1 = GATv2Conv(input_dim, hidden_dim, heads=heads)
        # for the last GAT layer we use concat=False to average the outputs of the heads
        self.gat2 = GATv2Conv(hidden_dim * heads, output_dim, heads=heads, concat=False)

    def forward(self, data):
        x, edge_index = data.x, data.edge_index
        x = F.dropout(x, p=0.3, training=self.training)
        x = F.elu(self.gat1(x, edge_index))
        x = F.dropout(x, p=0.3, training=self.training)
        x = self.gat2(x, edge_index)
        return F.log_softmax(x, dim=1)
```

回顾一下，MLP 和 GCN 的结果如下：

```py
MLP Test Accuracy: 54.35 ± 1.06
GCN Test Accuracy: 78.76 ± 0.38
```

我们会通过 GAT 来改进这一点吗？让我们运行代码（与之前的帖子相同）：

```py
for model_class in [MLP, GCN, GAT]:
    results[model_class.__name__] = []
    # same training loop as before...
```

模型正在训练……GAT 模型比 GCN 和 MLP 训练时间要长一些……

下面是结果：

```py
GAT Test Accuracy: 78.45 ± 1.11
```

GAT 的性能与 GCN 相当！这种情况可能发生，看起来对于 Cora 数据集来说，使用哪种模型并不重要。但我们没有对这两种模型进行任何微调，所以 GAT 最终可能更好。

> 根据[原始 GAT 论文](https://arxiv.org/pdf/1710.10903)（版本 1），GATs 在基准数据集上优于 GCNs。

## GATs 的考虑因素

虽然 GATs 在提高准确率方面显示出巨大的潜力（不是在这篇文章中，但最好相信[这篇论文](https://arxiv.org/pdf/1710.10903)），但还有一些事情需要注意：

+   GATs 中的注意力机制在计算和参数数量方面给模型增加了额外的复杂性。这使得 GATs 比 GCNs 更资源密集，训练速度更慢。

+   多头注意力有助于稳定训练，但仍然存在过拟合的风险，尤其是在使用许多注意力头或深层 GAT 架构时。使用像 dropout 和 early stopping 这样的技术可以帮助减轻这一点。

+   GATs 的一个优点是它们通过注意力分数提供可解释性。这些分数可以分析，以了解哪些节点在做出预测时最具影响力，从而对图结构提供见解。

+   另一点我在上一篇文章中没有提到的是如何微调 GNNs。微调 GNNs 的许多步骤与传统神经网络相似：测试不同的超参数值，并通过提前停止来防止过拟合。例如，在使用 GATs 时，你需要调整注意力头部的数量。节点和边特征的微小变化可能会影响 GNN 的性能，因此尝试不同的特征组合或创建新的特征可能会有所帮助。增加数据可以提高泛化能力。你可以通过向边添加噪声、随机删除节点或进行子图采样来实现这一点。

* * *

## 结论

GATs 通过引入为每个节点的邻居分配不同重要级别的注意力机制，将 GCNs 推进了一步。这种额外的灵活性使得 GATs 在很多情况下比 GCNs 能实现更好的性能。然而，这也带来了计算复杂性的增加以及需要调整额外的超参数，如注意力头部的数量。

GATs 和 GCNs 只是 GNNs 的两个基础架构。每个都有其优势和权衡，选择使用哪个取决于数据集和预测任务。对于许多任务，GATs 可以提供性能提升，尤其是在节点之间的关系不是均匀重要的情况下。

你对其他架构感兴趣吗？我还不确定我接下来会如何继续这两篇关于 GNNs 的博客文章。对于那些迫不及待的人，这里有一些其他有趣的架构和论文供你研究：

+   如果你正在寻找 GNN 模型的概述和一般设计流程，[这篇论文](https://arxiv.org/abs/1812.08434)是一个不错的起点。

+   **[关系图卷积网络](https://arxiv.org/abs/1703.06103) (R-GCNs)** 是 GCNs 的扩展。R-GCNs 专门设计用于处理边可以有不同的类型或关系的情况。R-GCNs 使用特定于关系的权重来处理不同类型的边及其独特的关系。

+   **[GraphSAGE](https://cs.stanford.edu/people/jure/pubs/graphsage-nips17.pdf)** 为每个节点采样固定数量的邻居，而不是像 GCNs 和 GATs 那样从所有邻居中聚合特征。它是一个用于高效、大规模图表示学习的有趣架构。

+   **[SEAL](https://proceedings.neurips.cc/paper_files/paper/2018/file/53f0d7c537d99b3824f0f99d62ea2428-Paper.pdf)** 是专门为链接预测设计的。它提取每个目标链接周围的局部子图，并显示出优异的性能。在这里你可以找到[GitHub 仓库](https://github.com/muhanzhang/SEAL)。

+   是否可能生成逼真的图？**[GraphRNN](https://arxiv.org/abs/1802.08773)** 使用自回归模型来模拟图生成，其中节点和边被视为基于时间的事件。

### 相关

> [**图神经网络第一部分：图卷积网络解析**](https://towardsdatascience.com/graph-neural-networks-part-1-graph-convolutional-networks-explained-9c6aaa8a406e)
> 
> [**优化连接：图内的数学优化**](https://towardsdatascience.com/optimizing-connections-mathematical-optimization-within-graphs-7364e082a984)
> 
> [**简化你的机器学习项目**](https://towardsdatascience.com/simplify-your-machine-learning-projects-ab171d19c9ef)
