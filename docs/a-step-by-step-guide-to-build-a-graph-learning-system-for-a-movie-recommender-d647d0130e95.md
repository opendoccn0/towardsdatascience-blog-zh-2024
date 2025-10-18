# 建立电影推荐系统图学习系统的分步指南

> 原文：[`towardsdatascience.com/a-step-by-step-guide-to-build-a-graph-learning-system-for-a-movie-recommender-d647d0130e95`](https://towardsdatascience.com/a-step-by-step-guide-to-build-a-graph-learning-system-for-a-movie-recommender-d647d0130e95)

免费阅读[链接](https://medium.com/towards-data-science/a-step-by-step-guide-to-build-a-graph-learning-system-for-a-movie-recommender-d647d0130e95?sk=4c39bc15314a8b0c1130e2c47b6a9d30)！请享受阅读。 🙂

## 图建模

一个[图](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics))是表示实体之间关系的一种方式，使用节点表示实体，使用边表示它们之间的连接。这种结构非常灵活，可以应用于广泛的[现实世界](https://www.linkedin.com/pulse/graph-theory-unraveling-real-life-problems-connecting-nelson-vega/)问题。例如，我可以创建一个包含两个节点的简单图，一个是用户节点，另一个是电影节点，其中用户节点给电影节点一个 4.5 的评分（即边关系）。

![一个简单的电影评分图（图片由作者提供）](img/4f439e91fa3be4d6f379151404ee06d1.png)

一个简单的电影评分图（图片由作者提供）

通过将数据和它们之间的关系建模为图，可以捕捉到丰富和复杂的模式，这使得图建模成为许多建模应用的合理方法。

## 推荐系统

推荐系统已成为我们数字体验的一个基本组成部分。无论是建议“你可能喜欢的电影”、“符合你兴趣的新闻”还是“你可能认识的人”，这些系统为许多面向客户的软件产品提供了动力。

它们在各个行业中得到了广泛应用，帮助企业个性化服务、整合资源，并最终为用户提供更好的体验。

传统上，推荐系统依赖于[协同过滤或基于内容的策略](https://developers.google.com/machine-learning/recommendation/collaborative/basics)。更高级的方法利用强化学习。如果你对这个主题感兴趣，我之前的文章有涉及。

> [**基于 TF-Agent 和 MovieLens 数据集的强化学习推荐系统**](https://medium.com/@yuchengtsai84/reinforcement-learning-based-recommender-systems-using-tf-agent-and-movielens-dataset-ebbf40b3a1a2)

对于推荐系统来说，最著名的数据库之一是[MovieLens](https://grouplens.org/datasets/movielens/100k/)数据库，它为许多推荐模型提供了一个[基准](https://paperswithcode.com/sota/collaborative-filtering-on-movielens-1m)。

在这篇博客文章中，我将使用 MovieLens 数据集，并将推荐问题框架化为图学习算法，以探索推荐的新方法。具体来说，我将探讨其在链接回归任务中的实际应用，使用[PyTorch Geometric](https://pytorch-geometric.readthedocs.io/en/latest/index.html)。

## 图节点和边构建

为特定应用构建图框架通常是最具挑战性和最重要的步骤。在其最简单的形式中，图由节点（表示实体）和边（表示这些实体之间的关系）组成。每个节点和边都可以有属性，这些属性本质上是从数据集中提取的特征。这些属性可以是数值的（如年龄、价格）或分类的（如类型、地区）。这听起来可能有点抽象！所以，让我们通过使用 MovieLens 数据集作为例子来使其更具体。

MovieLens 数据集非常适合这个目的，因为它简单且非常适合教程。它只有五个列：`user_id`、`movie_id`、`title`、`genre`和`rating`。

![MovieLens 数据集的表结构（作者图片）](img/d70a4416c2cc1c9b56ccbaad8f01a989.png)

MovieLens 数据集的表结构（作者图片）

我们的目标是预测用户可能会给电影打的评分。现在，对于`user_id`和`movie_id`，由于它们只是用户和电影的 ID，所以我不需要进行任何特征工程。但对于`title`列，我正在应用句子转换器来生成文本嵌入。对于`genre`，我使用分类来捕捉不同类型的电影。

让我们进一步分解，以了解每个部分如何适合图构建。我将使用以下包。

```py
pip install sentence-transformers
pip install toml
pip install types-toml
pip install torch==2.3.1+cu121 -f https://download.pytorch.org/whl/torch_stable.html
pip install torch-scatter torch-sparse -f https://data.pyg.org/whl/torch-2.3.1+cu121.html
pip -q install torch_geometric
```

## 特征工程

在深入图构建之前，我将在这里定义三个常见的特征工程操作，包括嵌入、分类和编号。

首先，`TokenEmbedding`使用来自[SentenceTransformers](https://sbert.net/)库的预训练模型将列字符串转换为嵌入。

```py
# token_embedding.py

from typing import Any

import pandas as pd
import torch
from sentence_transformers import SentenceTransformer  # type: ignore

class TokenEmbedding(object):
    """
    The 'TokenEmbedding' encodes raw column strings into embeddings.
    """

    def __init__(self, df: pd.DataFrame, model_name: str = "all-MiniLM-L6-v2", device: Any = None) -> None:
        self.df = df
        self.device = device
        self.model = SentenceTransformer(model_name, device=device)

    @torch.no_grad()
    def __call__(self, df: pd.DataFrame) -> Any:
        x = self.model.encode(
            df.values,
            show_progress_bar=True,
            convert_to_tensor=True,
            device=self.device,
        )
        return x.cpu()
```

第二，`CategoricalColumn`处理分类数据，特别是对于值由竖线(`|`)分隔的列。它构建一个独热编码的张量，其中每一行对应一个数据点，每一列对应一个唯一的类别。

```py
# categorical_column.py

import pandas as pd
import torch

class CategoricalColumn(object):
    """
    The 'CategoricalColumn' splits the raw column strings by 'sep' and converts
    # individual elements to categorical labels.
    """

    def __init__(self, df: pd.DataFrame, sep: str = "|"):
        self.df = df
        self.sep = sep

    def __call__(self, df: pd.DataFrame) -> torch.Tensor:
        category = set(g for col in df.values for g in col.split(self.sep))
        mapping = {genre: i for i, genre in enumerate(category)}

        x = torch.zeros(len(df), len(mapping))
        for i, col in enumerate(df.values):
            for genre in col.split(self.sep):
                x[i, mapping[genre]] = 1
        return x
```

第三，`NumericalColumn`将数值列转换为 PyTorch 的 tensor，这是在`__call__`方法中实现的。

```py
# numerical_column.py

from typing import Any, Optional

import pandas as pd
import torch

class NumericalColumn(object):
    # The 'NumericalColumn' takes the raw column values and converts them to
    # PyTorch tensors.
    def __init__(self, df: pd.DataFrame, dtype: Optional[Any] = None) -> None:
        self.df = df
        self.dtype = dtype

    def __call__(self, df: pd.DataFrame) -> torch.Tensor:
        return torch.from_numpy(df.values).to(self.dtype)
```

## 将表格 CSV 数据转换为图的节点和边

本节专注于加载数据并将其转换为与[PyTorch Geometric](https://pytorch-geometric.readthedocs.io/en/latest/)兼容的格式。让我们分解每个函数的作用。首先，我将使用`load_node_csv`和`load_edge_csv`函数加载数据，这些函数从 pandas 数据框中读取数据，并根据上一节中定义的数据类型的列应用特征操作。

一旦创建了节点，`assign_node_property` 就会分配它们在图中的属性。如果节点特征或嵌入可用（例如，电影特征），它们将存储在节点的 `x` 属性中。否则，该函数仅根据映射记录节点的数量。`assign_edge_property` 将属性分配给边，类似于处理节点属性的方式。它设置 `edge_index`，这定义了节点之间的连接，以及任何可能代表特征或标签（如评分）的 `edge_label` 属性。最后，`graph_split_by_link` 处理将图的边分割成训练、验证和测试集。它使用 PyTorch Geometric 的 `RandomLinkSplit` 根据边类型（即用户对电影的评分和反向边）来划分图的边。

```py
# create_graph.py 

from typing import Any, Dict, List, Optional, Tuple

import pandas as pd
import torch
import torch_geometric.transforms as T  # type: ignore
from torch_geometric.data import HeteroData  # type: ignore

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

def read_csv(path: str, index_col: str, is_sample: bool = True) -> pd.DataFrame:
    df = pd.read_csv(path, index_col=index_col)
    if is_sample:
        return df.sample(frac=0.00001, random_state=1)
    return df

def load_node_csv(df: pd.DataFrame, encoders: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
    node_mapping = {index: i for i, index in enumerate(df.index.unique())}
    node_embedding = None
    if encoders is not None:
        node_name_tmp = [encoder(df[col]) for col, encoder in encoders.items()]
        node_embedding = torch.cat(node_name_tmp, dim=-1)
    return {"node_embedding": node_embedding, "node_mapping": node_mapping}

def load_edge_csv(df: pd.DataFrame, **kwargs: Any) -> Dict[str, Any]:
    df.reset_index(inplace=True)
    src = [kwargs["src_mapping"][index] for index in df[kwargs["src_index_col"]]]
    dst = [kwargs["dst_mapping"][index] for index in df[kwargs["dst_index_col"]]]
    edge_index = torch.tensor([src, dst])

    edge_label = None
    if kwargs["encoders"] is not None:
        edge_attrs = [encoder(df[col]) for col, encoder in kwargs["encoders"].items()]
        edge_label = torch.cat(edge_attrs, dim=-1)

    return {"edge_index": edge_index, "edge_label": edge_label}

def assign_node_property(
    data: HeteroData, node_name: str, is_feature_available: bool, node_tensor: Dict[str, Any]
) -> HeteroData:
    if is_feature_available:
        data[node_name].x = node_tensor[node_name]["node_embedding"]
        return data

    data[node_name].num_nodes = len(node_tensor[node_name]["node_mapping"])
    return data

def assign_edge_property(
    data: HeteroData, src_name: str, dst_name: str, relation: str, edge_properties: Dict[str, Any]
) -> HeteroData:
    data[(src_name, relation, dst_name)].edge_index = edge_properties["edge_index"]
    data[(src_name, relation, dst_name)].edge_label = edge_properties["edge_label"]
    return data

def graph_split_by_link(
    data: HeteroData, edge_types: List[Tuple[str, str, str]], rev_edge_types: List[Tuple[str, str, str]]
) -> Dict[str, Any]:

    # Perform a link-level split into training, validation, and test edges:
    train_data, val_data, test_data = T.RandomLinkSplit(
        num_val=0.1,
        num_test=0.1,
        neg_sampling_ratio=0,
        edge_types=edge_types,
        rev_edge_types=rev_edge_types,
        add_negative_train_samples=False,
    )(data)

    return {
        "train_data": train_data,
        "val_data": val_data,
        "test_data": test_data,
        "data": data,
    }
```

## 电影推荐中的图学习

[图卷积](https://distill.pub/2021/gnn-intro/) 允许节点或边交换信息。例如，突出显示的节点（节点 2）通过边从其四个相邻的邻居节点（节点 1、3、4 和 5）接收信息。可以将选定的池化操作（即最大值、平均值、总和）应用于这些边信息和节点本身，并更新这个突出显示的节点。在这种情况下，操作是求和。这个过程类似于 2D 图像卷积。然而，主要区别在于图像卷积有一个固定的网格大小（即一个像素有 8 个相邻像素），而图中的一个节点连接到它的节点大小是可变的。

![作者从其来源标注的图像：https://distill.pub/2021/gnn-intro/](img/a274c4196a5b7c5b29e4fecafd2379ff.png)

作者从其来源标注的图像：[`distill.pub/2021/gnn-intro/`](https://distill.pub/2021/gnn-intro/)

本节中的脚本设置了一个使用 PyTorch 中的 [图神经网络 (GNN)](https://towardsdatascience.com/graph-attention-networks-in-python-975736ac5c0c) 进行链接推理的管道。它使用基于 GNN 的编码器来生成节点嵌入，并使用解码器来预测节点之间的关系（或边）。在这个用例中，节点是用户和电影，边是电影评分。`GNNEncoder` 类使用 `[SAGEConv](https://pytorch-geometric.readthedocs.io/en/latest/generated/torch_geometric.nn.conv.SAGEConv.html)` 构建一个简单的 GNN 模型，其中

1.  第一层（`conv1`）将节点特征投影到由 `hidden_channels` 定义的高维空间中，并将输出通过 ReLU 激活传递，以引入非线性。

1.  第二层（`conv2`）进一步转换节点嵌入，将它们投影到由 `out_channels` 定义的空間中。

`EdgeDecoder` 类预测电影评分在 1 到 5 之间，其中它将边两端的节点嵌入连接起来，并通过一个线性层传递。然后，`Model` 类将编码器和解码器连接起来。它还使用了 `to_hetero`，将 GNN 模型转换为可以处理异构图的形式，其中可以有多个类型的节点和边。

由于目标是进行电影评分预测，加权均方误差（MSE）损失对于这个回归任务是一个合理的选择，可以根据目标值对数据点应用不同的权重。

```py
# gnn_link_inference.py

from typing import Any, Dict, Tuple

import torch
import torch.nn.functional as F
from torch.fx.proxy import Proxy
from torch.nn import Linear
from torch_geometric.data.hetero_data import HeteroData  # type: ignore
from torch_geometric.nn import SAGEConv, to_hetero  # type: ignore

class GNNEncoder(torch.nn.Module):
    def __init__(self, hidden_channels: int, out_channels: int) -> None:
        super().__init__()
        self.conv1 = SAGEConv((-1, -1), hidden_channels)
        self.conv2 = SAGEConv((-1, -1), out_channels)

    def forward(self, x: Proxy, edge_index: Proxy) -> Proxy:
        x = self.conv1(x, edge_index).relu()
        x = self.conv2(x, edge_index)
        return x

class EdgeDecoder(torch.nn.Module):
    def __init__(self, hidden_channels: int, task: str) -> None:
        super().__init__()
        self.task = task
        self.lin1 = Linear(2 * hidden_channels, hidden_channels)
        if self.task == "regression":
            self.lin2 = Linear(hidden_channels, 1)

    def forward(self, z_dict: Dict[str, torch.Tensor], edge_label_index: torch.Tensor) -> torch.Tensor:
        row, col = edge_label_index
        if self.task == "regression":
            z = torch.cat([z_dict["src"][row], z_dict["dst"][col]], dim=-1)
            z = self.lin1(z).relu()
            z = self.lin2(z)
            z = z.view(-1)
        return z

class Model(torch.nn.Module):
    def __init__(self, data: HeteroData, hidden_channels: int, out_channels: int, task: str) -> None:
        super().__init__()
        self.data = data
        self.task = task
        self.encoder = GNNEncoder(hidden_channels=hidden_channels, out_channels=out_channels)
        self.encoder = to_hetero(self.encoder, data.metadata(), aggr="sum")
        self.decoder = EdgeDecoder(hidden_channels=hidden_channels, task=self.task)

    def forward(
        self,
        x_dict: Dict[str, torch.Tensor],
        edge_index_dict: Dict[Tuple[str, str, str], torch.Tensor],
        edge_label_index: torch.Tensor,
    ) -> torch.Tensor:
        z_dict = self.encoder(x_dict, edge_index_dict)
        return self.decoder(z_dict, edge_label_index)

def compute_weight(use_weighted_loss: bool, graph_data: Dict[str, Any]) -> Any:
    if use_weighted_loss:
        weight = torch.bincount(graph_data["train_data"]["src", "dst"].edge_label)
        return weight.max() / weight
    return None

def weighted_mse_loss(pred: torch.Tensor, target: torch.Tensor, weight: Any = None) -> Any:
    weight = 1.0 if weight is None else weight[target].to(pred.dtype)
    return (weight * (pred - target.to(pred.dtype)).pow(2)).mean()

def train(model: Model, optimizer: Any, graph_data: Dict[str, Any], task: str) -> float:
    model.train()
    optimizer.zero_grad()
    pred = model(
        graph_data["train_data"].x_dict,
        graph_data["train_data"].edge_index_dict,
        graph_data["train_data"]["src", "dst"].edge_label_index,
    )
    target = graph_data["train_data"]["src", "dst"].edge_label
    if task == "regression":
        weight = compute_weight(use_weighted_loss=False, graph_data=graph_data)
        loss = weighted_mse_loss(pred, target, weight)
    loss.backward()
    optimizer.step()
    return float(loss)

@torch.no_grad()
def test(data: HeteroData, model: Model, task: str) -> float:  # type: ignore
    model.eval()
    pred = model(data.x_dict, data.edge_index_dict, data["src", "dst"].edge_label_index)
    if task == "regression":
        pred = pred.clamp(min=0, max=5)
        target = data["src", "dst"].edge_label.float()
        rmse = F.mse_loss(pred, target).sqrt()
        return float(rmse)
```

## 训练 MovieLens 图

本节中的脚本将之前章节中定义的所有模块文件编织在一起，允许构建用户-电影-评分图。它是为 MovieLens 数据集中使用的列名定制的。`create_graph_link_inference` 是我将用于模型训练的主要函数。应该清楚，节点和边是从 csv 文件的不同列中构建的。然后，根据数据类型应用特征工程。

```py
# assemble_link_inference_graphy.py

from typing import Any, Dict

import torch
import torch_geometric.transforms as T  # type: ignore
from torch_geometric.data import HeteroData  # type: ignore

import (
    categorical_column,
    numerical_column,
    token_embedding,
)
import create_graph

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

def create_graph_link_inference(cfg: Any) -> Dict[str, Any]:
    df_movie = create_graph.read_csv(path=cfg.options.movie_path, index_col="movieId", is_sample=False)
    df_rating = create_graph.read_csv(path=cfg.options.rating_path, index_col="userId", is_sample=False)
    src_node: Dict[str, Any] = dict()
    dst_node: Dict[str, Any] = dict()
    edge_properties: Dict[str, Any] = dict()

    src_node["src"] = create_graph.load_node_csv(df=df_rating)
    dst_node["dst"] = create_graph.load_node_csv(
        df=df_movie,
        encoders={
            "title": token_embedding.TokenEmbedding(df=df_movie, device=device),
            "genres": categorical_column.CategoricalColumn(df=df_movie, sep="|"),
        },
    )

    edge_properties["src_dst"] = create_graph.load_edge_csv(
        df=df_rating,
        src_index_col="userId",
        src_mapping=src_node["src"]["node_mapping"],
        dst_index_col="movieId",
        dst_mapping=dst_node["dst"]["node_mapping"],
        encoders={"rating": numerical_column.NumericalColumn(df=df_rating, dtype=torch.long)},
    )
    data = HeteroData()
    data = create_graph.assign_node_property(
        data=data, node_name="src", is_feature_available=False, node_tensor=src_node
    )
    data = create_graph.assign_node_property(
        data=data, node_name="dst", is_feature_available=True, node_tensor=dst_node
    )
    data = create_graph.assign_edge_property(
        data=data, src_name="src", dst_name="dst", relation="rates", edge_properties=edge_properties["src_dst"]
    )

    data["src"].x = torch.eye(data["src"].num_nodes, device=device)

    del data["src"].num_nodes

    # Add a reverse ('dst', 'rev_rates', 'src') relation for message passing:
    data = T.ToUndirected()(data)
    del data["dst", "rev_rates", "src"].edge_label  # Remove "reverse" label.
    graph_data = create_graph.graph_split_by_link(
        data=data, edge_types=[("src", "rates", "dst")], rev_edge_types=[("dst", "rev_rates", "src")]
    )
    return graph_data
```

### 配置文件

由于图学习可以根据具体问题的框架非常灵活：它可以是由图中的实体（节点、边或图）和任务（回归和分类）的任何组合。为了准备所有可能的情况，我创建了用于传递配置的数据类，这可以强制进行数据类型检查，创建参数的层次结构，并使未来的实验管理更加容易。

```py
# base.py

from dataclasses import asdict, dataclass
from typing import Any, Dict

import toml
import torch
import (
    assemble_link_inference_graph,
    gnn_link_inference,
)

@dataclass
class ModelArgsBase:
    """
    Defines model arguments for each of the models
    """

    def to_dict(self) -> Dict:
        return asdict(self)

@dataclass
class GNNLinkRegression(ModelArgsBase):
    learning_rate: float = 0.001
    epochs: int = 301

@dataclass
class ModelOptionsBase:
    movie_path: str = "/Users/yutsai84/Downloads/movies.csv"
    rating_path: str = "/Users/yutsai84/Downloads/movies.csv"
    num_workers: int = 1
    task: str = "regression"
    data_source: str = "movielens"

    def to_dict(self) -> Dict:
        return asdict(self)

class TrainingException(Exception):
    pass

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

MODEL_MAPPING = {
    "GNNLinkRegression": model_dataclasses.GNNLinkRegression,
}

@dataclass
class TrainingConfig:
    """
    Acts as input for a model
    """

    model_name: str
    model_args: Any
    options: Any

    @classmethod
    def from_toml(cls, config_file: str) -> Any:
        try:
            with open(config_file, "r") as f:
                config = toml.load(f)
        except Exception as e:
            log.exception("Error loading toml file", config_file=config_file, error=str(e))
            raise TrainingException("Error loading toml file")

        try:
            model_args = config["training_config"]["model_args"]
            options = config["training_config"]["options"]
            model_name = config["training_config"]["model_name"]
        except KeyError:
            log.exception("Error with contents of config file", config_file=config_file, **config)
            raise TrainingException("Error with contents of config file")

        args = MODEL_MAPPING.get(model_name, None)

        if args is None:
            raise TrainingException(f"Invalid model name for training: {model_name}")

        options = model_dataclasses.ModelOptionsBase(**options)
        model_args = args(**model_args)

        return cls(model_name=model_name, model_args=model_args, options=options)

def train_model(
    cfg: Any,
) -> None:
    """
    main function that triggers the training pipeline
    """
    graph_data = assemble_link_inference_graph.create_graph_link_inference(cfg=cfg)
    model = gnn_link_inference.Model(
        data=graph_data["data"], hidden_channels=32, out_channels=32, task=cfg.options.task
    ).to(device)

    with torch.no_grad():
        model.encoder(graph_data["train_data"].x_dict, graph_data["train_data"].edge_index_dict)

    optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

    for epoch in range(1, cfg.model_args.epochs):
        loss = gnn_link_inference.train(
            model=model, optimizer=optimizer, graph_data=graph_data, task=cfg.options.task
        )
        train_rmse = gnn_link_inference.test(
            data=graph_data["train_data"], model=model, task=cfg.options.task
        )
        val_rmse = gnn_link_inference.test(data=graph_data["val_data"], model=model, task=cfg.options.task)
        test_rmse = gnn_link_inference.test(data=graph_data["test_data"], model=model, task=cfg.options.task)
```

### 执行

最后，我使用了一个[toml](https://python-poetry.org/docs/pyproject/)文件来触发执行。请将 MovieLens 数据集下载到您的本地文件系统中，并将`movie_path`和`rating_path`替换为您保存文件的位置。然后，在 shell 中运行`poetry run cli:run train from-config --config_file "gnn_link_regression.toml"`。

图模型训练了 300 个 epoch。最初，训练集、验证集和测试集的 RMSEs 大约为 3.5。

```py
{"message": "log model training and testing", "level": "INFO", "epoch": "001", "loss": "12.4919", "train": "3.5121", "val": "3.5098", "test": "3.5112"}
```

最后，RMSEs 降低到 0.91–0.94。

```py
{"message": "log model training and testing", "level": "INFO", "epoch": "300", "loss": "0.8405", "train": "0.9164", "val": "0.9477", "test": "0.9366"}
```

训练和评估这个小型数据集大约需要 2 分钟，但与[papers 的基准](https://paperswithcode.com/sota/collaborative-filtering-on-movielens-100k)相比，RMSEs 是合理的。

与传统的基于内容或协同过滤方法相比，图学习通过节点和边的构建显式地强制节点之间的关系。甚至可以执行[图分析和识别社区（聚类）](https://towardsdatascience.com/community-detection-algorithms-9bd8951e7dae)，其中具有相似属性（特征）的节点或边应该彼此靠近，这使得图建模成为一个易于解释模型的有吸引力的方法。

就这样。如果你读到这儿，感谢你的陪伴！ 🙂

```py
# gnn_link_regression.toml

[training_config]
model_name = "GNNLinkRegression"

[training_config.options]
movie_path = "/Users/yutsai84/Downloads/movies.csv" # replace it to your local file
rating_path = "/Users/yutsai84/Downloads/ratings.csv" # replace it to your local file
task = "regression"
data_source = "movielens"

[training_config.model_args]
learning_rate = 0.01
epochs = 301
```

```py
# cli
import sys
import click
import base

@click.group()
def run() -> None:
    pass

@run.group()
def train() -> None:
    pass

@train.command()
@click.option(
    "--config_file",
    "config_file",
    required=True,
    help="Enter the full file path to model configuration yaml file.",
)
def from_config(config_file: str) -> None:
    """
    This script runs the training steps for a given model as specified in the
    config file.
    Example command: poetry run cli:run train from-config
    --config_file "gnn_link_regression.toml"
    """
    training_config = base.TrainingConfig.from_toml(config_file)
    model_name, model_args = training_config.model_name, training_config.model_args
    log.info(
        f"{model_name} training underway",
        **model_args.to_dict(),
        workflow_arguments=sys.argv,
    )

    base.train_model(cfg=training_config)
    log.info(
        f"{model_name} training completed",
        **model_args.to_dict(),
    )

if __name__ == "__main__":
    run()
```

## 结论

该博客演示了构建用于电影评分预测和推荐的图卷积网络的端到端工作代码。它为从原始 csv 文件构建图数据集铺平了道路，为电影推荐等链接预测任务做好准备。通过将数据加载和处理成异构图格式，包括节点特征和边关系，这些脚本使得处理复杂的多关系数据集变得容易。此外，它将图分为训练集、验证集和测试集，使其准备好用于图神经网络模型。尽管我只介绍了电影推荐的链接预测，但这个框架可以扩展到节点分类、图分类等更多功能。参见另一篇有趣的[文章](https://towardsdatascience.com/graph-convolutional-networks-introduction-to-gnns-24b3f60d6c95)！如果你对了解图学习可以取得哪些成果感兴趣，[斯坦福 CS-224w](https://medium.com/stanford-cs224w)已经提供了一群有才华的学生提出的精彩想法。感谢阅读，祝你构建你的第一个图推荐系统好运。
