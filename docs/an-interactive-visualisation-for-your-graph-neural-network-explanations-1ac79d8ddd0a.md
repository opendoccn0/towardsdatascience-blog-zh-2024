# 为你的图神经网络解释创建交互式可视化

> 原文：[`towardsdatascience.com/an-interactive-visualisation-for-your-graph-neural-network-explanations-1ac79d8ddd0a`](https://towardsdatascience.com/an-interactive-visualisation-for-your-graph-neural-network-explanations-1ac79d8ddd0a)

..

![图片由作者提供。PubMed 数据集网络由 530 个节点和 778 条边组成，使用 gravis 绘制](img/92d00e504e0a35b1323d7a20a8891e97.png)

图片由作者提供。PubMed 数据集网络由 530 个节点和 778 条边组成，使用 gravis 绘制

## 引言

我在日常工作中使用图神经网络，由于缺乏合适的网络可视化工具，在尝试解释和审查新训练模型的输出时，我浪费了许多天。

因此，这激发了我写这篇文章，在这里我提供了一份逐步指南，介绍如何在 Python 中创建一个完全交互式的 GNN 模型解释网络可视化，**无需**依赖昂贵的第三方解决方案。

我们从这样的静态图表开始：

![图片由作者提供。使用 torch-geometric 生成的默认绘图。图是静态的，当图变得复杂时，布局不清晰，节点/边的重要性不明显。](img/fc76dc885f51071101dbcd3f97e0f152.png)

图片由作者提供。使用 torch-geometric 生成的默认绘图。图是静态的，当图变得复杂时，布局不清晰，节点/边的重要性不明显。

到像这样的交互式和有洞察力的可视化：

![图片由作者提供。使用 gravis 生成的交互式绘图。节点可以拖放，点击节点可以显示其特征和重要性。绿色表示更高的重要性，蓝色表示较低的重要性。](img/96d6b3f927e6d4c70957c4ea4ffcf807.png)

图片由作者提供。使用 gravis 生成的交互式绘图。节点可以拖放，点击节点可以显示其特征和重要性。绿色表示更高的重要性，蓝色表示较低的重要性。

这种可视化将不同于现有方法（例如`matplotlib`、`networkx`），因为它将允许我们：

+   拖放节点。

+   点击节点和边以显示特征重要性值。

+   根据重要性对节点和边进行着色。

+   根据模型预测对节点应用不同的形状。

+   使用菜单面板动态更改显示设置。

同时：

+   实现方便。

+   与 Python 中常用的网络分析包`networkx`兼容。

+   提供对图大小（我们不是为生产制作，但我们至少需要它处理数百个节点）的适度良好的可扩展性。

## 我们将涵盖以下内容

+   安装和设置

+   解释示例节点分类任务、数据集以及我们将在本文中使用的模型。

+   使用`torch-geometric`解释 GNN 的快速入门，以及解释对象的外观。

+   创建可视化的逐步指南。

本文将 ***不会*** 解释 GNN 的基本原理或这里使用的解释算法，因为已经有 *很多* 文章和视频已经做了这个工作。

我选择模型和算法是任意的，可以替换为您选择的任何模型。

此外，我选择了在教程中经常出现的示例，以便熟悉它们的人可以直接进入可视化部分，节省一些时间。

您还可以在此处找到与本文配套的 Jupyter Notebook [这里](https://github.com/bl3e967/medium-gnn-explanation-and-visualisation)：

> [**GitHub – bl3e967/medium-gnn-explanation-and-visualisation**](https://github.com/bl3e967/medium-gnn-explanation-and-visualisation)

…您可以在阅读本文时将其打开在旁边。

那么，介绍就到这里，让我们开始吧。

## 安装和设置

### 软件包

为了让我们开始，我们首先需要安装我们的依赖项。

我们将使用`torch`和`torch-geometric`来训练我们的 GNN。

我们还将安装一些额外的 torch 相关依赖项，这些依赖项是我们稍后将要使用的辅助函数所必需的。

```py
pip install torch torch_geometric
pip install torch-sparse torch-scatter -f https://data.pyg.org/whl/torch-{your-torch-version}+cpu.html
```

对于可视化，我们使用`gravis`，

```py
pip install gravis
```

我最喜欢的可视化包。有关此包提供的更多信息，我在[这里](https://towardsdatascience.com/the-new-best-python-package-for-visualising-network-graphs-e220d59e054e)详细介绍了它：

> [**用于可视化网络图的最新最佳 Python 包**](https://towardsdatascience.com/the-new-best-python-package-for-visualising-network-graphs-e220d59e054e)

最后是一些额外的依赖项：

```py
pip install numpy scikit-learn matplotlib networkx
```

## 任务、数据集和模型

在我们开始可视化之前，我们需要（1）一个示例任务和（2）一个模型来解释。

### 多类节点分类任务

我们将使用 _**[PubMed 数据集](https://paperswithcode.com/dataset/pubmed)**_¹ (CC BY-SA)，这是一个与糖尿病相关的 PubMed²数据库中科学出版物的引用网络。

每个出版物属于三个匿名类别之一，我们的模型的任务是预测每个出版物的正确类别。

### **数据集描述**

我提供了 PubMed 数据集来源的描述：

> 数据集由一个大型网络组成，包含 19.7K 个节点和 88.7K 条边。每个节点都有一个来自包含 500 个独特单词的字典的 TF/IDF 加权词向量。

因此，每个节点代表一篇出版物，边代表两个出版物之间的链接，其中存在引用关系，特征表示单词。

这是一个相当小的数据集——有 19.7K 个节点，但它只指定了 60 个节点用于训练，500 个用于验证，1000 个用于测试。其余的是我们不用于训练或推理的连接。

### 下载并预处理数据

我们将使用`torch-geometric`数据集实现，它可以在一行代码中为您下载和预处理数据。

```py
from torch_geometric.datasets import Planetoid

data_train = Planetoid(root="./data/", name='PubMed').data

print(data_train)
```

```py
Data(x=[19717, 500], edge_index=[2, 88648], y=[19717], train_mask=[19717], val_mask=[19717], test_mask=[19717])
```

您可以看到数据对象包含几个属性。以下是它们的含义分解：

+   `x` : 节点特征，形状为 `[number_of_nodes, number_of_features]`

+   `edge_index` : 一个形状为 `[2, number_of_edges]` 的边列表，定义了 `from_node` 和 `to_node` 的连接。节点表示为在 `x` 中可以找到节点对应特征值的索引值。

+   `y` : 标签，形状为 `[number_of_nodes]`，可以取值 `[0, 1, 2]`

+   `train_mask`、`val_mask`、`test_mask`：一个形状为 `[number_of_nodes]` 的布尔张量，指示在 `x` 中相应索引的节点是否用于训练/验证/测试。每个掩码中元素的总和分别为 60、500 和 1000。

### **模型**

为了解释一个 GNN，显然我们需要一个训练好的模型。我们可以使用以下代码定义一个简单的两步图注意力网络。我已经根据这篇[论文](https://paperswithcode.com/paper/graph-attention-networks)设置了超参数。

```py
class GAT(torch.nn.Module):
    def __init__(self, input_dim):
        # fix hparams according to paper
        self.n_heads = 8
        self.dropout = 0.6
        self.hidden_dim = 8
        self.num_classes = 3

        super(GAT, self).__init__()
        self.conv1 = GATConv(input_dim, self.hidden_dim, heads=self.n_heads)
        self.conv2 = GATConv(
            self.n_heads * self.hidden_dim, self.num_classes, heads=1
        )

    def forward(self, x, edge_index, adj=None):
        # Layer 1
        x = self.conv1(x, edge_index)
        x = F.dropout(F.elu(x), p=self.dropout, training=self.training)

        # Layer 2
        x = self.conv2(x, edge_index)
        x = F.dropout(F.elu(x), p=self.dropout, training=self.training)
        return F.softmax(x, dim=1)
```

我们现在可以使用以下代码进行训练。您也可以通过我提供的笔记本复制训练过程。

首先，我们定义单个训练-验证迭代的操作。

```py
def train(model, data, optimizer):
    # initialise
    model.train()
    optimizer.zero_grad()

    # optimize
    out = model(data.x, data.edge_index)
    loss = F.nll_loss(out[data.train_mask], data.y[data.train_mask])
    loss.backward()
    optimizer.step()

    return loss.item()

def val(model, data):
    # compute loss
    model.eval()
    out = model(data.x, data.edge_index)
    loss = F.nll_loss(out[data.val_mask], data.y[data.val_mask])

    # compute metrics
    pred = out.argmax(dim=1)
    acc = (pred[data.val_mask] == data.y[data.val_mask]).sum().item() / data.val_mask.sum().item()

    return acc, loss.item()
```

我们通过定义超参数、模型和优化器来设置训练：

```py
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

# initialise model
num_node_features = data_train['x'].shape[1]
model = GAT(num_node_features)

# Push to GPU if availble
model.to(device)
data_train = data_train.to(device)

# initialise optimizer for training
LEARNING_RATE = 0.01
WEIGHT_DECAY = 1E-5
optimizer = torch.optim.Adam(
    model.parameters(), 
    lr=LEARNING_RATE, 
    weight_decay=WEIGHT_DECAY
)
```

现在，我们运行训练循环。

```py
train_loss_vals = []
val_loss_vals = []
acc_vals = []

n_epochs = 100
for epoch in range(n_epochs):
    # train val iteration
    train_loss = train(model, data_train, optimizer)
    acc, val_loss = val(model, data_train)

    # keep track of metrics 
    train_loss_vals.append(train_loss)
    val_loss_vals.append(val_loss)
    acc_vals.append(acc)

    print(f'Epoch: {epoch:03d}, Loss: {val_loss:.4f}, Accuracy: {acc:.4f}')
```

下面是损失曲线和准确率图：

![图片由作者提供。训练和验证损失曲线](img/1a7506e23b506bfb7fd792bee48aae4d.png)

图片由作者提供。训练和验证损失曲线

![图片由作者提供。验证准确率随训练轮次的变化](img/7d91a0c645203cb3acf43fd26cfbf67a.png)

图片由作者提供。验证准确率随训练轮次的变化

对于本文的目的，我们只需要一个足够好的模型，所以我们不会进一步进行超参数优化。

## 如何解释模型

1.  **初始化解释器对象**

`torch_geometric` 提供了多种解释算法，在这篇文章中，我将使用 `GNNExplainer`。您可以在[这里](https://pytorch-geometric.readthedocs.io/en/latest/tutorial/explain.html)找到 `torch-geometric` 支持的所有解释算法及其用例。

```py
from torch_geometric.explain import Explainer, GNNExplainer

explainer = Explainer(
    model=model,
    algorithm=GNNExplainer(epochs=200),
    explanation_type='model',
    node_mask_type='attributes',
    edge_mask_type='object',
    model_config=dict(
        mode='multiclass_classification',
        task_level='node',
        return_type='probs',
    ),
)
```

+   我们使用 `node_mask_type = 'attributes'` 来获取特征级别的权重值分解（即节点上每个特征的权重值）。

+   `edge_mask_type = 'object'` 为我们提供了边缘级别的权重值（即每个边缘的权重值）。如果我们有边缘级别的特征，我们可以将其更改为 `'attributes'` 以获取特征级别的权重值。

1.  **样本节点及其局部邻域**

我们使用 `NeighbourLoader` 类来采样一个节点及其局部邻域，这是我们想要解释的。

```py
from torch_geometric.loader import NeighborLoader

loader = NeighborLoader(
    data=data_train,
    num_neighbors=[10, 10],
    input_nodes=data_train.test_mask, # sample from the test set only
)
```

`num_neighbors` 参数指定了每个跳数要采样多少个邻居。所以，如果 `num_neighbors=[10,10]`，这意味着我们在网络中随机采样两个跳数深，第一个跳数最多 10 个节点，第二个跳数最多 10 个节点。

![图片由作者提供。这是一个在图上对 _num_neighbors = [3, 3]进行邻居采样的例子，源节点（蓝色）在第一跳中有 5 个节点，后续节点有 1 到 4 个邻居。在每一跳中，最多随机采样三个邻居。](../Images/b2e0226b2fd142f516628115b5c5a5f2.png)

图片由作者提供。这是一个在图上对`_num_neighbors = [3, 3]`进行邻居采样的例子，源节点（蓝色）在第一跳中有 5 个节点，后续节点有 1 到 4 个邻居。在每一跳中，最多随机采样三个邻居。

由于我们想要绘制一些有趣的东西，我们将遍历`loader`以找到至少有 40 个节点的示例子图。

```py
for batch in loader:
    if batch['x'].shape[0] > 40).any():
        break
print(batch)
```

```py
Data(x=[97, 500], edge_index=[2, 110], y=[97], train_mask=[97], val_mask=[97], test_mask=[97], n_id=[97], e_id=[110], input_id=[1], batch_size=1)
```

我们最终得到了一个由 97 个节点和 110 条边组成的双层图。

1.  **运行解释算法**

我们现在可以在我们的采样图上运行解释算法，解释索引为 0 的节点：

```py
explanation = explainer(batch.x, batch.edge_index, index=0)
print(explanation)
```

```py
Explanation(node_mask=[97, 500], edge_mask=[110], prediction=[97, 3], target=[97], index=[1], x=[97, 500], edge_index=[2, 110])
```

## 解释对象

`Explanation`对象由以下属性组成（为了简洁，我排除了我们不需要考虑的任何属性）：

```py
Explanation(
  node_mask=[97, 500], # Node importance mask, shape [#nodes, #features]
  edge_mask=[110],     # Edge importance mask, shape [#edges]
  prediction=[97, 3],  # The predicted prob values, shape [#nodes, #classes]
  target=[97],         # The class predictions by the model, shape [#nodes]
  ...
  x=[97, 500],         # node features [#nodes, #features]
  edge_index=[2, 110]  # edge connections [2, #edges]
)
```

+   **节点掩码**：这包含图中每个节点中每个特征的权重值。这是我们初始化`Explainer`对象时指定`node_mask_type='attributes'`的结果。所有特征的重要性值之和等于节点级别的重要性。

+   **边掩码**：这包含每个边的权重值，我们将其设置为`edge_mask_type='object'`。如果我们的数据集有边特征，那么就像我们对节点所做的那样，我们可以将`edge_mask_type='attributes'`设置为获取特征级别的权重。

+   **预测**：模型的输出。在我们的案例中，我们的模型提供概率值。

+   **目标**：模型预测的类别。注意，这并不是标签。

## 可视化我们的解释

给定一个模型、一个网络和一个解释，我们可以开始将所有内容组合成一个交互式可视化。

## 第一步：将解释转换为 NetworkX 图对象

我们首先将我们的解释对象转换为`networkx`图对象，因为后者与我们的可视化包`gravis`兼容。完成此操作的完整代码如下。

```py
from torch_geometric.utils import to_networkx

# store labels into the explanation object - we want to use it in our vis.
# store it as 'label' and not 'y' - gravis expects 'y' to store coords
explanation['label'] = batch['y']

# rename 'x' as gravis expects 'x' to store coords
explanation['node_features'] = batch['x']

# convert the explanation into a networkx graph object.
g = to_networkx(
  explanation, 

  # these attributes are unique to the graph, so are graph attributes
  graph_attrs=['node_mask', 'edge_mask', 'target', 'label'], 

  # the node features are unique for each node, so are node attributes.
  node_attrs=['node_features']
)
```

让我们分解一下。

首先，`explanation`对象包含我们可视化所需的所有内容，除了标签`y`。

标签将作为我们节点级显示的一部分很有用，所以我们手动添加了它。

```py
explanation['label'] = batch['y']
```

注意，我们将在键`label`下保存标签，而不是`y`。同样，我们将特征值`x`重命名为`node_features`。

```py
explanation['node_features'] = batch['x']
```

这是因为`gravis`期望键`x`和`y`是坐标。如果我们不这样做，节点将固定在奇怪的位置。

最后，我们使用`to_networkx`函数将`explanation`转换为`networkx.DiGraph`实例，同时指定在转换过程中要保留的属性。

```py
# convert the explanation into a networkx graph object.
g = to_networkx(
  explanation, 

  # these attributes are unique to the graph, so are graph attributes
  graph_attrs=['node_mask', 'edge_mask', 'target', 'label'], 

  # the node features are unique for each node, so are node attributes.
  node_attrs=['node_features']
)
```

+   `node_mask`和`edge_mask`是确定节点和边的颜色和粗细所必需的。

+   `node_features`和`y`是我们希望在用户点击节点时显示的有用信息。

+   我们需要`target`来根据模型预测设置节点形状。记住，`target`存储的是预测的类，而不是标签。

到目前为止，在`gravis`中绘制这将给我们以下图表：

```py
import gravis as gv

gv.d3(g, graph_height=700)
```

![作者图片。我们的网络初始绘图](img/4f7bacc7cb8ea01ec4ffae6cc1078415.png)

作者图片。我们的网络初始绘图

## 第 2 步：添加节点和边颜色

接下来，让我们根据节点和边的重要性来着色它们。我们可以使用以下辅助函数从`node_mask`和`edge_mask`中提取这些信息。

```py
def set_node_level_imoprtance(g):
    '''Get node level importance'''
    # sum over each feature importance per node to get the overall node importance
    node_level_importance = np.array(g.graph['node_mask']).sum(axis=1)

    # assign the importance value to each node as an attribute
    node_level_importance_dict = { i : node_level_importance[i] for i in g.nodes }
    nx.set_node_attributes(g, node_level_importance_dict, name="importance")

def set_edge_level_importance(g):
    '''Get edge level importance'''
    edge_level_importance = g.graph['edge_mask']

    # assign the importance value to each edge as an attribute
    edge_level_importance_dict = { edge : edge_level_importance[i] for i, edge in enumerate(g.edges) }
    nx.set_edge_attributes(g, edge_level_importance_dict, name="importance")
```

对于节点，我们有一个形状为`[#nodes, #features]`的张量，因此我们通过对每个节点的单个特征值求和来获取节点级别的权重。

```py
node_level_importance = np.array(g.graph['node_mask']).sum(axis=1)
```

同时，`edge_mask`已经在边级别上（`shape = [#edges]`），所以我们不需要求和。

```py
edge_level_importance = g.graph['edge_mask'] 
```

然后，我们希望将重要性值映射到颜色图上。在这个例子中，我们使用`matplotlib`中的`winter`颜色图——绿色表示对最终预测类的积极贡献，而蓝色表示消极贡献。

![作者图片，使用 Matplotlib 生成。低值映射到蓝色，高值映射到绿色。](img/bce8288fc9dd3a0c5be35e77c6a35f6c.png)

作者图片，使用 Matplotlib 生成。低值映射到蓝色，高值映射到绿色。

要做到这一点，我们使用这个有用的实用工具类将数值转换为`RGB`字符串：

```py
from matplotlib import cm
import matplotlib.pyplot as plt
import matplotlib as mpl

class MplColorHelper:
    def __init__(self, cmap_name, start_val, stop_val):
        self.cmap_name = cmap_name
        self.cmap = plt.get_cmap(cmap_name)
        self.norm = mpl.colors.Normalize(vmin=start_val, vmax=stop_val)
        self.scalarMap = cm.ScalarMappable(norm=self.norm, cmap=self.cmap)

    def get_rgba(self, val):
        return self.scalarMap.to_rgba(val, bytes=True)

    def get_rgb_str(self, val):
        r, g, b, a = self.get_rgba(val)
        return f"rgb({r},{g},{b})"
```

我们需要做的只是指定用于缩放颜色图的 min-max 值，然后计算`RGB`字符串，并将其分配给每个节点。

```py
def set_node_colors(g, cmap='winter'):
    '''Set colours based on importance values'''

    # scale our colourmap to be between the min-max importance
    vals = nx.get_node_attributes(g, 'importance').values()
    min_val, max_val = min(vals), max(vals)

    # initialise colour helper
    node_color_generator = MplColorHelper(cmap, min_val, max_val)

    # get rgb string for each node
    node_colors = { 
        node : node_color_generator.get_rgb_str(data['importance']) for node, data in g.nodes(data=True) 
    }
    nx.set_node_attributes(g, node_colors, name='color')
```

对于边也是如此。

```py
def set_edge_colors(g, cmap='winter'):
    '''Set colours based on importance values'''
    # scale our colourmap to be between the min-max importance
    vals = nx.get_edge_attributes(g, 'importance').values()
    min_val, max_val = min(vals), max(vals)

    # initialise colour helper
    edge_color_generator = MplColorHelper(cmap, min_val, max_val)

    # get rgb string for each edge
    edge_colors = {
        (u, v) : edge_color_generator.get_rgb_str(data['importance']) for u, v, data in g.edges(data=True)
    }
    nx.set_edge_attributes(g, edge_colors, name='color')
```

现在我们绘制我们的图——`gravis`会自动通过查找`color`属性来推断颜色。

我们还可以通过使用`node_size_data_source`和`edge_size_data_source`参数来根据重要性设置节点和边的大小。

```py
set_node_level_importance(g)
set_node_colors(g)

set_edge_level_importance(g)
set_edge_colors(g)

gv.d3(
    g, 

    graph_height=700,

    # we now have importance values to use to size nodes
    node_size_data_source='importance',
    use_node_size_normalization=True,
    node_size_normalization_min=15,
    node_size_normalization_max=35,

    # we also have importance values to use to size edges
    edge_size_data_source='importance',
    use_edge_size_normalization=True,
    edge_size_normalization_min=1,
    edge_size_normalization_max=5,

    # we tweak the vizualisation parameters to prevent nodes
    # from overlapping too much. 
    use_collision_force=True,
    collision_force_radius=50,
    collision_force_strength=1
)
```

哇！现在我们已经根据它们的重要性着色并调整了节点和边的大小。

![作者图片。与较小的蓝色节点相比，较大、较绿的节点的重要性更高。](img/bb593072b747b79a8a7fc9c09e1746dd.png)

作者图片。与较小的蓝色节点相比，较大、较绿的节点的重要性更高。

## 3. 根据模型预测添加节点形状

我们希望通过使用不同的节点形状来表示模型预测，从而在我们的图中添加额外的信息层。我们通过利用存储在`target`中的类预测来实现这一点：

```py
def set_node_shapes(g, class_to_label_map:dict):
    target = g.graph['target']
    for i, node in enumerate(g.nodes()):
        g.nodes[node]['shape'] = class_to_label_map[target[i]]
```

对于每个节点，我们根据`target`值设置一个名为`shape`的节点属性；每个类期望的形状通过`class_to_label_map`提供。

```py
# node shapes according to their predicted class
class_to_label_map = {
    0 : 'dot',
    1 : 'rectangle',
    2 : 'hexagon',
}

set_node_level_importance(g)
set_node_colors(g)
set_node_shapes(g, class_to_label_map)

set_edge_level_importance(g)
set_edge_colors(g)

# this remains the same as before
gv.d3(
    g, 
    graph_height=700,
    node_size_data_source='importance',
    use_node_size_normalization=True,
    node_size_normalization_min=15,
    node_size_normalization_max=35,
    edge_size_data_source='importance',
    use_edge_size_normalization=True,
    edge_size_normalization_min=1,
    edge_size_normalization_max=5,
    use_collision_force=False,
    collision_force_radius=50,
    collision_force_strength=1,
)
```

![作者图片。我们的网络现在以形状可视化。圆形表示类别 0，矩形表示类别 1，六边形表示类别 2。](img/d73d693042ba87ecd3dfe93fc9ec5405.png)

作者图片。我们的网络现在以形状可视化。圆形表示类别 0，矩形表示类别 1，六边形表示类别 2。

哇，我们立刻就能看到每个节点的预测类别了！

我们可以看到节点 0 被预测为类别 2（六边形），并且它被涂成明亮的绿色，而它的直接邻居则更接近蓝色。

这似乎表明出版物的内容是导致预测的主要因素之一。

这让我们想知道节点 0 的特征重要性看起来像什么——看到这种分解不是很好吗？让我们看看我们如何在下一节中做到这一点。

## 4. 点击节点和边时显示重要性信息

`gravis`在显示底部提供了一个信息面板，默认情况下它只显示节点标签。

![图片由作者提供。信息面板在点击节点 0 后显示节点标签。](img/cc5434902aece88b591f9bfda2c24860.png)

图片由作者提供。信息面板在点击节点 0 后显示节点标签。

我们可以做得更好。对于节点，让我们用以下内容填充这个显示：

+   标签

+   节点级别的重要性

+   特征及其重要性

对于边：

+   边级别的重要性

对于节点，我们每个特征都有重要性值。我们从`node_mask`中解包这个值，并将其保存到每个节点的`feature_importance`属性下：

```py
def set_feature_level_importance_per_node(g):
    feature_level_importance = g.graph['node_mask']
    feature_level_importance_per_node = {
        node : feature_level_importance[node] for node in g.nodes
    }
    nx.set_node_attributes(g, feature_level_importance_per_node, name='feature_importance')
```

接下来，通过为每个节点和边添加一个`click`属性来设置实际的信息面板内容，这个属性被构建为一个`str`。

为了保持整洁，我们声明了一个名为`ClickComponents`的类。

```py
class ClickComponents():
    HEADER_COMPONENT = "Importance Values:"
    LABEL_COMPONENT = "Label: {}"
    NEWLINE = "n"

    NODE_HEADER = LABEL_COMPONENT + NEWLINE + HEADER_COMPONENT + NEWLINE
    EDGE_HEADER = HEADER_COMPONENT + NEWLINE

    NODE_ATTRIBUTION_ROW = "Node Importance: {}" + NEWLINE
    EDGE_ATTRIBUTION_ROW = "Edge Importance: {}" + NEWLINE
```

我们就是用这个来构建我们的`str`，如下所示：

![如何使用每个 ClickComponent 属性来构建字符串内容的说明图。](img/7e597c6e2b9db4bc62a750b871dca8d4.png)

如何使用每个 ClickComponent 属性来构建字符串内容的说明图。

```py
def set_node_click_display(g, feature_names:list[str]):
    for _, data in g.nodes(data=True):
        # initialise click information as empty string. 
        data['click'] = ""

        # add label information (first two lines)
        data['click'] += ClickComponents.NODE_HEADER.format(data['label'])

        # set header + node importance value (third line)
        node_attribution = data['importance']
        data['click'] += ClickComponents.NODE_IMPORTANCE_ROW.format(node_attribution)

        # set feature level importance values 
        # (remaining lines, one for each feature)
        vals = data['feature_importance']
        idx = np.argsort(vals)              # default ascending order
        descending_order_idx = idx[::-1]    # change to descending order
        ordered_vals = np.array(vals)[descending_order_idx]
        ordered_names = np.array(feature_names)[descending_order_idx]

        for name, val in zip(ordered_names, ordered_vals):
            data['click'] += ClickComponents.FEATURE_IMPORTANCE_ROW.format(name, val)
```

对于边，它很简单：

```py
 def set_edge_click_display(g):
    for _, _, data in g.edges(data=True):
        # set header + edge attribution value
        edge_attribution = data['importance']
        data['click'] = ClickComponents.EDGE_HEADER
        data['click'] += ClickComponents.EDGE_IMPORTANCE_ROW.format(edge_attribution)

        # No feature level importance values for edges. 
```

注意，对于节点，我们有一个`feature_names`参数。

对于`PubMed`数据集，我们不知道原始特征名称或值，但对你自己的模型，你可以在预处理中轻松保留这些信息并传递进来。在这里，我们只是给它一个任意的名字。

```py
import gravis as gv

set_node_level_importance(g)
set_node_colors(g)
set_node_shapes(g)
set_feature_level_importance_per_node(g)

set_node_label(g)
# add made up feature names
set_node_click_display(g, [f"Feature {i}" for i in range(500)])

set_edge_level_importance(g)
set_edge_colors(g)
set_edge_click_display(g)
```

现在，当我们点击节点 0 时，显示效果如下：

![图片由作者提供。节点 0 的特征重要性分解。](img/a6529fd2f522e0e2febe73dedbe830e0.png)

图片由作者提供。节点 0 的特征重要性分解。

记住，我们的节点特征是词向量，所以这里的每个特征都对应于在出版物中用作节点 0 的某个单词，所以从这个显示中，我们就能看到模型认为哪些单词是重要的。

可惜，我们手头没有这些信息，但我希望你能理解我们能做什么以及这会有多有用。

## 干得好——你已经有一个完全交互式的网络图可视化了

![图片由作者提供](img/96d6b3f927e6d4c70957c4ea4ffcf807.png)

图片由作者提供

我将在这里[留出](https://towardsdatascience.com/the-new-best-python-package-for-visualising-network-graphs-e220d59e054e)空间，让你自己探索`gravis`提供的功能。如果你需要更多细节，我还在这里专门写了一篇关于`gravis`的文章。

> [**可视化网络图的最新最佳 Python 包**](https://towardsdatascience.com/the-new-best-python-package-for-visualising-network-graphs-e220d59e054e)

一些你可以查看的提示：

### 探索右侧的设置栏。

+   你可以使用“数据选择”选项卡更改每个节点的文本。默认情况下，它显示节点 ID，但可以更改为我们添加到`networkx`图对象中的任何值，如标签或重要性值。

+   你可以通过“布局算法”选项卡更改图表布局算法的参数。这对于更复杂的图表来说非常方便。

### **修改代码**

+   尝试修改上述代码以绘制其他类型的图表，例如异构图。你可以在上面的文章中找到帮助你的代码。

+   使用不同的解释算法或模型，或者利用代码显示不同的内容，例如知识图谱。

![作者图片。相同的图表，现在显示的是重要性值而不是节点 ID。](img/f07fd147cb82a682d5b25173b48b5ecb.png)

作者图片。相同的图表，现在显示的是重要性值而不是节点 ID。

如果你喜欢我的文章，请给我点赞并分享给任何可能感兴趣的人。

如果你在阅读这里有任何想要我在另一篇文章中更详细地探讨的内容，请留下一些建议的评论！

## 参考文献

**[1]** 加利略·马克·纳马塔，本·伦敦，莉斯·盖图尔，伯特·黄。*基于查询驱动的主动调查进行集体分类。在图挖掘和学习国际研讨会(MLG)，*爱丁堡，苏格兰，2012.3

**[2]** 由美国国家医学图书馆提供。[`www.nlm.nih.gov/databases/download/terms_and_conditions.html`](https://www.nlm.nih.gov/databases/download/terms_and_conditions.html)
