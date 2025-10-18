# FinalMLP：一个简单而强大的双流 MLP 模型，用于推荐系统

> 原文：[`towardsdatascience.com/finalmlp-a-simple-yet-powerful-two-stream-mlp-model-for-recommendation-systems-fc21f3e3fb3d`](https://towardsdatascience.com/finalmlp-a-simple-yet-powerful-two-stream-mlp-model-for-recommendation-systems-fc21f3e3fb3d)

*本文与 Rafael Guedes 共同撰写。*

## 简介

世界正朝着数字化时代演变，每个人只需点击一下就能几乎得到他们想要的一切。这些可访问性、舒适性和大量提供的利益给消费者带来了新的挑战。我们如何帮助他们从海量的选项中找到个性化的选择？这正是推荐系统发挥作用的地方。

推荐系统对于组织来说非常有用，可以帮助它们增加交叉销售和长尾商品的销售，并通过分析客户最喜爱的内容来改善决策。不仅如此，它们还可以通过学习过去的客户行为，在给定一组产品的情况下，根据特定的客户偏好对它们进行排序。使用推荐系统的组织在竞争中处于领先地位，因为它们提供了增强的客户体验。

在这篇文章中，我们专注于 FinalMLP，这是一个新模型，旨在提高在线广告和推荐系统中的点击率（CTR）预测。通过整合两个具有门控和交互聚合层等高级特征的多层感知器（MLP）网络，FinalMLP 优于传统的单流 MLP 模型和复杂的双流 CTR 模型。作者在基准数据集和现实世界的在线 A/B 测试中测试了其有效性。

除了提供 FinalMLP 的详细视图及其工作原理外，我们还介绍了如何实现和应用它到公共数据集上。我们在书籍推荐场景中测试了其准确性，并评估了其利用作者提出的双流架构解释预测的能力。

![图 1：FinalMLP - 一个双流推荐模型（作者与 DALL-E 共同创作）](img/3ecafdd61b7734c8963c28b71c46ab56.png)

图 1：FinalMLP – 一个双流推荐模型（作者与 DALL-E 共同创作）

如往常一样，代码可在我们的[GitHub](https://github.com/zaai-ai/lab)上找到。

## FinalMLP：在两个 MLP 之上实现（F）特征门控和（IN）交互（A）聚合（L）层

FinalMLP [1] 是一个基于 DualMLP [2] 的双流多层感知器（MLP）模型，通过引入 2 个新概念来增强它：

+   **基于门控的特征选择**增加了两个流之间的区分度，使每个流专注于从不同的特征集合中学习不同的模式。例如，一个流专注于处理用户特征，而另一个流专注于处理项目特征。

+   **多头双线性融合**通过建模特征交互来改进两个流输出的组合方式。这在使用依赖于线性运算（如求和或连接）的传统方法时可能不会发生。

![图 2：FinalMLP 架构（来源）](img/a35f7a89974406e86374b18e0aaccf0f.png)

图 2：FinalMLP 架构([来源](https://arxiv.org/pdf/2304.00902.pdf))

## 它是如何工作的？

如前所述，FinalMLP 是一个由两个简单且并行的 MLP 网络组成的双流 CTR 模型，用于从不同视角学习特征交互，它由以下关键组件组成：

**特征嵌入层**是将高维和稀疏的原始特征映射到密集数值表示的常用方法。无论是否为分类、数值还是多值，每个特征都被转换为一个嵌入向量，并在馈送到**特征选择**模块之前进行连接。

**分类特征**被转换为一个 one-hot 特征向量，并与一个具有词汇量大小*n*和嵌入维度*d*的可学习嵌入矩阵相乘，以生成其嵌入[3]。

**数值特征**可以通过以下方式转换为嵌入：1) 将数值值划分成离散特征，然后将其作为分类特征处理；2) 给定一个归一化的标量值*xj*，嵌入可以表示为*xj*与*vj*的乘积，其中*vj*是字段*j*中所有特征的共享嵌入向量[3]*。

**多值**特征可以表示为一个长度为*k*的值序列，该序列被转换为一个 one-hot 编码的向量，然后乘以一个可学习嵌入矩阵以生成其嵌入[3]。

![图 3：每种类型特征的嵌入创建（作者图片）](img/c3dd9902187b1588c26936ebd5b0c987.png)

图 3：每种类型特征的嵌入创建（作者图片）

**特征选择层**用于获取特征重要性权重，以抑制噪声特征并使重要特征对模型预测产生更大的影响。

如前所述，FinalMLP 使用**基于门控的特征选择**，这是一种具有门控机制的 MLP。它接收嵌入作为输入，并生成与输入相同维度的权重向量。通过将 sigmoid 函数应用于权重向量并乘以 2，生成一个范围为[0, 2]的向量，从而获得特征重要性权重。然后，通过特征嵌入和特征重要性权重的逐元素乘积获得加权特征。

此过程减少了两个流之间的同质学习，使得特征交互的互补学习更加充分。它独立应用于每个流，以区分每个流的特征输入，并允许它们专注于用户或项目维度。

![图 4：具有每个流路门控机制的独立 MLP 的特征选择过程（图片由作者提供）](img/fb78ca0c7d6be4a02b255b9d28c291f0.png)

图 4：具有每个流路门控机制的独立 MLP 的特征选择过程（图片由作者提供）

**流路级融合层** 是必需的，用于结合两个流路的输出以获得最终的预测概率。通常，结合两个输出依赖于求和或连接操作。然而，FinalMLP 的作者提出了一种双线性交互聚合层来结合两个输出，以获取线性组合可能无法获得的特征交互信息。

作者将 **双线性融合** 扩展到受 transformers 架构中的注意力层启发的 **多头双线性融合** 层。它用于减少计算复杂度并提高模型的扩展性。

双线性融合方程由以下内容组成：

![方程 1：双线性融合方程](img/02f3784a49a34efc7c0d737470286212.png)

方程 1：双线性融合方程

其中 σ 是 Sigmoid 函数，*b* 是偏置项，*o1* 是一个流路的输出。*w1* 是一个可学习的权重，应用于 *o1*，*o2* 是另一个流路的输出，*w2* 是应用于 *o2* 的可学习权重。最后，*w3* 是双线性项中的可学习矩阵，用于提取特征交互信息。如果 *w3* 被设置为全零矩阵，它将退化为传统的连接融合。

**双线性融合** 与 **多头双线性融合** 的区别在于，它不是使用两个流路的全向量进行双线性融合，而是将输出 *o1* 和 *o2* 切分成 *k* 个子空间。在每个子空间中执行双线性融合，然后汇总以输入 Sigmoid 函数，产生最终的概率。

![图 5：实际中的多头双线性融合（图片由作者提供）](img/c59a78a4f561d54af1a8727245bc8ff4.png)

图 5：实际中的多头双线性融合（图片由作者提供）

## 使用 FinalMLP 创建书籍推荐模型

在本节中，我们将在 [Kaggle](https://www.kaggle.com/datasets/arashnic/book-recommendation-dataset) 的公共数据集上实现 FinalMLP，该数据集在 [CC0：公共领域](https://creativecommons.org/publicdomain/zero/1.0/) 许可下。该数据集包含有关用户、书籍以及用户对书籍的评分的信息。

该数据集由以下内容组成：

+   `User-ID` – 识别用户

+   `Location` – 包含城市、州和国家的逗号分隔字符串，表示用户的地理位置

+   `Age` – 用户的年龄

+   `ISBN` – 书籍标识符

+   `Book-Rating` – 用户对特定书籍的评分

+   `Book-Title` – 书籍的标题

+   `Book-Author` – 书籍的作者

+   `Year-of-Publication` – 书籍出版的年份

+   `Publisher` – 出版书籍的编辑

我们将根据每本书对每个用户的关联性进行排序。之后，我们使用归一化折现累积增益（nDCG）来比较我们的排序与实际排序（根据用户给出的评分对书籍进行排序）。

nDCG 是衡量推荐系统质量的一个指标，通过测量基于相关性的结果排序来评估。它考虑了每个项目的相关性及其在结果列表中的位置，对排名较高的项目给予更多重视。nDCG 通过比较折现累积增益（DCG），它对排名较低的项目增益进行折现，与理想折现累积增益（iDCG），即给定完美排序的最高可能 DCG，来计算。这个归一化分数介于 0 和 1 之间，其中 1 代表理想的排序顺序。因此，nDCG 为我们提供了一种理解系统如何有效地向用户展示相关信息的方法。

我们首先导入库：

```py
%matplotlib inline
%load_ext autoreload
%autoreload 2
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np
import random
from sklearn.metrics import ndcg_score
from sklearn.decomposition import PCA
from sentence_transformers import SentenceTransformer
import os
import logging
from fuxictr.utils import load_config, set_logger, print_to_json
from fuxictr.features import FeatureMap
from fuxictr.pytorch.torch_utils import seed_everything
from fuxictr.pytorch.dataloaders import H5DataLoader
from fuxictr.preprocess import FeatureProcessor, build_dataset
import src
import gc
import os
```

然后，我们加载三个数据集并将它们合并成一个单一的数据集：

```py
books_df = pd.read_csv('data/book/Books.csv')
users_df = pd.read_csv('data/book/Users.csv')
ratings_df = pd.read_csv('data/book/Ratings.csv')

df = pd.merge(users_df, ratings_df, on='User-ID', how='left')
df = pd.merge(df, books_df, on='ISBN', how='left')
```

之后，我们进行一些探索性数据分析，以识别数据中的问题：

1.  移除用户未对书籍进行评分的观测值。

```py
df = df[df['Book-Rating'].notnull()]
```

1.  检查缺失值，并将缺失的`Book-Author`和`Publisher`替换为`unknown`类别。

```py
print(df.columns[df.isna().any()].tolist())

df['Book-Author'] = df['Book-Author'].fillna('unknown')
df['Publisher'] = df['Publisher'].fillna('unknown')
```

1.  移除关于书籍信息缺失的观测值。

```py
df = df[df['Book-Title'].notnull()]
```

1.  将非整数的`Year-of-Publication`替换为空值。

```py
df['Year-Of-Publication'] = pd.to_numeric(df['Year-Of-Publication'], errors='coerce')
```

1.  检查`Age`、`Year-of-Publication`和`Book-Rating`的分布，以识别异常值。

```py
plt.rcParams["figure.figsize"] = (20,3)
sns.histplot(data=df, x='Age')
plt.title('Age Distribution')
plt.show()

sns.histplot(data=df, x='Year-Of-Publication')
plt.title('Year-Of-Publication Distribution')
plt.show()
sns.histplot(data=df, x='Book-Rating')
plt.title('Book-Rating Distribution')
plt.show()
```

![图 6：数据分布（由作者制作）](img/843fd71f6c56e32d8f9db4cbabfcbbcd.png)

图 6：数据分布（由作者制作）

最后，我们通过以下方式清理数据：

+   将`age > 100`（这似乎是一个错误）替换为稍后处理的缺失值。

+   将上限限制为 2021 年，因为这是数据集在 Kaggle 上发布的时候，并将`Year-of-Publication <= 0`替换为稍后处理的缺失值。

+   移除`rating = 0`的观测值，因为这些书籍已被用户阅读但未评分。

+   从`Location`创建 3 个新特征（`city`、`state`、`country`）。由于城市信息过于杂乱，我们不会使用它。

+   为 FinalMLP 创建一个二进制标签，其中我们考虑评分高于 7 的书籍对用户来说是相关的。

```py
df['Age'] = np.where(df['Age'] > 100, None, df['Age'])

df['Year-Of-Publication'] = np.where(df['Year-Of-Publication'].clip(0, 2021) <= 0, None, df['Year-Of-Publication'])
df = df[df['Book-Rating'] > 0]
df['city'] = df['Location'].apply(lambda x: x.split(',')[0].strip()) # too noisy, we will not use
df['state'] = df['Location'].apply(lambda x: x.split(',')[1].strip())
df['country'] = df['Location'].apply(lambda x: x.split(',')[2].strip())
df['label'] = (df['Book-Rating'] > 7)*1
```

数据清理完成后，我们通过随机选择 70%的用户用于训练，10%用于验证，20%用于测试来将数据分为训练、验证和测试集。

```py
# create list with unique users
users = df['User-ID'].unique()

# shuffle list
random.shuffle(users)
# create list of users to train, to validate and to test
train_users = users[:int(0.7*len(users))]
val_users = users[int(0.7*len(users)):int(0.8*len(users))]
test_users = users[int(0.8*len(users)):]
# train, val and test df
train_df = df[df['User-ID'].isin(train_users)]
val_df = df[df['User-ID'].isin(val_users)]
test_df = df[df['User-ID'].isin(test_users)]
```

在将数据输入模型之前，我们将对数据进行一些预处理：

我们使用多语言编码器为文本特征`Book-Title`创建嵌入，并使用解释方差为 80%的 PCA 进行降维。

我们使用多语言编码器，因为标题是用不同语言编写的。注意，我们首先提取不同的`Book-Title`，以避免如果一本书被比另一本书更多的用户阅读时，对维度缩减产生偏差。

```py
# create embeddings
train_embeddings = utils.create_embeddings(train_df.copy(), "Book-Title")
val_embeddings = utils.create_embeddings(val_df.copy(), "Book-Title")
test_embeddings = utils.create_embeddings(test_df.copy(), "Book-Title")

# reduce dimensionality with PCA
train_embeddings, pca = utils.reduce_dimensionality(train_embeddings, 0.8)
val_embeddings = pca.transform(val_embeddings)
test_embeddings = pca.transform(test_embeddings)
# join embeddings to dataframes
train_df = utils.add_embeddings_to_df(train_df, train_embeddings, "Book-Title")
val_df = utils.add_embeddings_to_df(val_df, val_embeddings, "Book-Title")
test_df = utils.add_embeddings_to_df(test_df, test_embeddings, "Book-Title")
```

我们使用中位数填充数值特征的缺失值，并使用 MinMaxScaler 进行数据归一化。

```py
# set numerical columns
NUMERICAL_COLUMNS = [i for i in train_df.columns if "Book-Title_" in i] + ['Age', 'Year-Of-Publication']

# define preprocessing pipeline and transform data
pipe = utils.define_pipeline(NUMERICAL_COLUMNS)
train_df[NUMERICAL_COLUMNS] = pipe.fit_transform(train_df[NUMERICAL_COLUMNS])
val_df[NUMERICAL_COLUMNS] = pipe.transform(val_df[NUMERICAL_COLUMNS])
test_df[NUMERICAL_COLUMNS] = pipe.transform(test_df[NUMERICAL_COLUMNS])
```

在所有数据准备好输入 FinalMLP 之前，我们必须创建两个 yaml 配置文件：`dataset_config.yaml` 和 `model_config.yaml`。

`dataset_config.yaml` 负责定义模型中使用的特征。它还定义了它们的数据类型（在嵌入层中处理方式不同）以及训练、验证和测试集的路径。下面可以看到配置文件的主要部分：

```py
FinalMLP_book:
    data_root: ./data/book/
    feature_cols:
    -   active: true
        dtype: float
        name: [Age, Book-Title_0, Book-Title_1, Book-Title_2, Book-Title_3, Book-Title_4, Book-Title_5, Book-Title_6, Book-Title_7,
        Book-Title_8, ...]
        type: numeric
    -   active: true
        dtype: str
        name: [Book-Author, Year-Of-Publication, Publisher, state, country]
        type: categorical
        fill_na: unknown
    label_col: {dtype: float, name: label}
    min_categr_count: 1
    test_data: ./data/book/test.csv
    train_data: ./data/book/train.csv
    valid_data: ./data/book/valid.csv
```

`model_config.yaml` 负责设置模型的超参数。您还必须定义哪个流将处理用户特征，哪个流将处理项目特征。文件应定义如下：

```py
FinalMLP_book:
    dataset_id: FinalMLP_book
    fs1_context: [Age, state, country]
    fs2_context: [Book-Author, Year-Of-Publication, Publisher, Book-Title_0, Book-Title_1, Book-Title_2, Book-Title_3,
        Book-Title_4, Book-Title_5, ...]
    model_root: ./checkpoints/FinalMLP_book/
```

我们回到 Python，加载最近创建的配置文件。然后，我们创建特征映射（即每个分类特征中有多少类别，如果存在，如何替换不同特征中的缺失值等）。我们将 CSV 转换为 h5 文件。

```py
# Get model and dataset configurations
experiment_id = 'FinalMLP_book'
params = load_config(f"config/{experiment_id}/", experiment_id)
params['gpu'] = -1 # cpu
set_logger(params)
logging.info("Params: " + print_to_json(params))
seed_everything(seed=params['seed'])

# Create Feature Mapping and convert data into h5 format
data_dir = os.path.join(params['data_root'], params['dataset_id'])
feature_map_json = os.path.join(data_dir, "feature_map.json")
if params["data_format"] == "csv":
    # Build feature_map and transform h5 data
    feature_encoder = FeatureProcessor(**params)
    params["train_data"], params["valid_data"], params["test_data"] = 
        build_dataset(feature_encoder, **params)
feature_map = FeatureMap(params['dataset_id'], data_dir)
feature_map.load(feature_map_json, params)
logging.info("Feature specs: " + print_to_json(feature_map.features))
```

之后，我们可以开始我们模型的训练过程。

```py
model_class = getattr(src, params['model'])
model = model_class(feature_map, **params)
model.count_parameters() # print number of parameters used in model

train_gen, valid_gen = H5DataLoader(feature_map, stage='train', **params).make_iterator()
model.fit(train_gen, validation_data=valid_gen, **params)
```

最后，我们可以预测未见过的数据；我们只需将批量大小改为 1，就可以评分所有观测值。

```py
# to score all observations
params['batch_size'] = 1
test_gen = H5DataLoader(feature_map, stage='test', **params).make_iterator()
test_df['score'] = model.predict(test_gen)
```

我们选择了一个拥有多本书籍评分且每本书籍评分不同的客户，以实现没有平局的适当排名。由于我们错放了 2 本书，距离 1 个位置，其 nDCG 分数为 `0.986362`。

我们还使用了 Recall 来评估 FinalMLP。Recall 是一个衡量系统识别集合中所有相关项能力的指标，表示为检索到的相关项占总相关项的比例。当我们指定 Recall@K，例如 Recall@3 时，我们关注系统在 K 个推荐项中识别相关项的能力。这种调整对于评估用户主要关注前几个推荐的推荐系统至关重要。K 的选择（例如，3）取决于典型用户行为和应用程序的上下文。

如果我们查看这个客户的 Recall@3，我们有 100%，因为三本更相关的书籍被放置在前三个位置。

```py
true_relevance = np.asarray([test_df[test_df['User-ID'] == 1113]['Book-Rating'].tolist()])
y_relevance = np.asarray([test_df[test_df['User-ID'] == 1113]['score'].tolist()])

ndcg_score(true_relevance, y_relevance)
```

我们还计算了剩余测试集的 nDCG 分数，并将 FinalMLP 的性能与 CatBoost Ranker 进行了比较，如图 7 所示。尽管两个模型都表现相当好，但 FinalMLP 在这个测试集中表现略好，每个用户的平均 nDCG 为 `0.963298`，而 CatBoost Ranker 仅达到 `0.959977`。

![图 7：CatBoost Ranker 和 FinalMLP 的 nDCG 比较（图片由作者提供）](img/cf8813d9b580ff3d7eecce4d7aa55824.png)

图 7：CatBoost Ranker 和 FinalMLP 的 nDCG 比较（图片由作者提供）

在可解释性方面，此模型执行特征选择，这使我们能够提取权重向量。然而，解释和理解每个特征的重要性并不简单。请注意，在嵌入层之后，我们最终得到一个 930 维的向量，这使得将其映射回原始特征变得更加困难。尽管如此，我们可以通过提取每个流在先前提到的线性项和方程 2 所示的线性处理后的输出绝对值，来尝试理解每个流的重要性。

![方程 2：线性项](img/7fdb27baa0691917a5e25ff8f8fff885.png)

方程 2：线性项

为了做到这一点，我们需要更改`InteractionAggregation`模块，并添加以下代码行以提取每个步骤后的线性变换值：

```py
...           
    self.x_importance = []
    self.y_importance = []
  def forward(self, x, y):
          self.x_importance.append(torch.sum(torch.abs(self.w_x(x))))
          self.y_importance.append(torch.sum(torch.abs(self.w_y(y))))
...
```

训练完成后，我们可以预测并绘制每个流的线性变换产生的绝对值。如图 8 所示，物品流比用户流更重要。这是因为我们对物品有更多的特征，同时也因为用户特征相当通用。

![图 8：用户和物品流的重要性比较（作者提供）](img/1a43f5b39f4d81e03b622dd4ba6abce3.png)

图 8：用户和物品流的重要性比较（作者提供）

## 结论

推荐系统通过提供个性化推荐并赋予组织做出数据驱动决策的能力，从而增强用户体验，推动增长和创新。

在本文中，我们介绍了为推荐系统开发的最新模型之一。FinalMLP 是一个具有两个独立网络的深度学习模型。每个网络专注于两个不同视角中的一个：用户和物品。然后，从每个网络学习到的不同模式被输入到一个融合层，该层负责结合每个网络的学习成果。它创建了一个用户-物品对交互的单个视图，以生成最终得分。该模型在我们的用例中表现良好，击败了 CatBoost Ranker。

注意，算法的选择可能取决于你试图解决的问题和你的数据集。相互测试几种方法始终是一个好习惯。你也可以考虑测试 xDeepFM、AutoInt、DHEN 或 DLRM。

## 关于我

AI 领域的连续创业者和领导者。我为商业开发 AI 产品，并投资于专注于 AI 的初创公司。

[ZAAI 创始人](http://zaai.ai/) | [LinkedIn](https://www.linkedin.com/in/luisbrasroque/) | [X/Twitter](https://x.com/luisbrasroque)

## 参考文献

[1] Kelong Mao, Jieming Zhu, Liangcai Su, Guohao Cai, Yuru Li, Zhenhua Dong. FinalMLP：一种用于 CTR 预测的增强型双流 MLP 模型。arXiv:2304.00902，2023。

[2] 费家骏，朱子瑜，刘文磊，邓志东，李明阳，邓欢军，张硕. DuMLP-Pin: 一种用于集合特征提取的双 MLP 点积排列不变网络. arXiv:2203.04007, 2022.

[3] 朱杰明，刘金洋，杨帅，张琪，何秀强. BARS-CTR: 用于点击率预测的开源基准测试. arXiv:2009.05794, 2020.
