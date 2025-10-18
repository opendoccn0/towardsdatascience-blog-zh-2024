# CatBoost：用于推荐系统、分类和回归的梯度提升树

> 原文：[`towardsdatascience.com/catboost-gradient-tree-boosting-for-recommender-systems-classification-and-regression-2f04f573a79e`](https://towardsdatascience.com/catboost-gradient-tree-boosting-for-recommender-systems-classification-and-regression-2f04f573a79e)

## 引言

在当今信息过载和产品种类繁多的数字世界中，能够帮助客户找到他们需要和喜欢的东西，可能是一个重要的因素，使我们的公司脱颖而出，并在竞争中取得领先。

推荐系统可以增强数字体验，促进对相关信息或产品的搜索。在其核心，这些系统利用数据驱动算法来分析用户偏好、行为和交互，将原始数据转化为针对个人口味和偏好的有意义的推荐。

在本文中，我详细解释了梯度提升树在分类、回归和推荐系统中的应用。我还介绍了 CatBoost，这是一个用于梯度提升树的领先库，以及它是如何处理分类特征的。最后，我解释了 YetiRank（一个排名损失函数）的工作原理以及如何使用 CatBoost Ranker 在书籍推荐数据集中实现它。

![图 1：使用梯度提升树推荐书籍（由作者使用 DALL-E 生成）](img/4f9845463395bd61b471f00bcc5b81c1.png)

图 1：使用梯度提升树推荐书籍（由作者使用 DALL-E 生成）

如往常一样，代码可在 [Github](https://github.com/rjguedes8/catboost_ranker) 上找到。

## 梯度提升树

提升的思想基于这样的假设：一系列的弱学习者的组合可以和强学习者一样好，甚至更好 [1]。弱学习者是一种算法，其性能至少略好于随机选择，在梯度提升树的情况下，弱学习者是决策树。这些在提升设置中的弱学习者被训练以处理比前一个更复杂的观察结果，它们无法解决的问题。这样，新的弱学习者可以专注于在更复杂的模式上自我发展。

### AdaBoost

对于二分类，第一个取得巨大成功的提升算法是 **AdaBoost** [2]。AdaBoost 中的弱学习者是一个具有单个分割的决策树，它通过给更难分类的观察结果赋予更多权重来工作。新的弱学习者按顺序添加，以将其训练集中在更复杂的模式上。最终预测是通过所有弱学习者的加权多数投票来完成的，权重由它们的个别准确性决定。

**AdaBoost 二分类解释**

考虑这个分类问题，我们想要根据客户自上次访问以来过去的天数（最近性）、客户在过去 30 天内来我们商店的次数（频率）以及客户在过去 30 天内花费的金额（货币价值）来预测客户是否会流失。最初，每个观察都有相同的权重（1/4），即数据集中观察数量的倒数。

![表 1：分类数据集](img/0f21dd521ec6d5db07f7f88626a37a9e.png)

表 1：分类数据集

如前所述，AdaBoost 由深度为 1 的决策树组成。我们为每个特征创建一个决策树，然后计算每棵树的**基尼指数**。基尼指数最低的树将成为我们的第一棵树。由于在我们的情况下，所有特征都产生相同的基尼指数，因此让我们使用**最近性**作为第一棵树。

![图 2：第一个弱学习器的结果（由作者制作）](img/4706c016f73cbc07f34f10cc25896f77.png)

图 2：第一个弱学习器的结果（由作者制作）

第一个弱学习器能够正确分类 4 个客户中的 3 个，现在我们可以计算每个观察的新权重。首先，我们计算这个弱学习器的重要性，它由以下方程给出：

![方程 1：弱学习器重要性](img/9b5a79b5a61cebae444789a04c509400.png)

方程 1：弱学习器重要性

重要性是错误分类数据的所有权重的总和，根据我们的例子，**总误差**为 1/4，因为我们只错误分类了一个样本，最终结果约为 0.55。

现在，我们可以根据以下方程计算我们观察的新权重：

![方程 2：新样本权重](img/9e7249f221172bc20220a3938ce79283.png)

方程 2：新样本权重

根据方程，错误分类样本的权重为 0.43，而正确分类样本的权重为 0.14。由于所有权重的总和必须为 1，因此它们被归一化，这意味着错误分类样本的权重为 0.51，而正确分类样本的权重为 0.16。新的权重将使我们能够创建桶来构建新的数据集。错误分类样本的权重更高，因此选择它的概率也更高，这使得第二个弱学习器专注于学习那个模式。

![表 2：桶](img/bba3ab1c97f7b0a7af91198c29022079.png)

表 2：桶

最后，根据 0 到 1 之间的随机选择创建一个新的数据集。假设 AdaBoost 选择的 4 个随机数是 0.10、0.70、0.98 和 0.40，这意味着我们将有一个包含 1x 客户 1、2x 客户 4 和 1x 客户 3 的数据集。整个过程会重复进行，直到达到低训练误差。

### 从 AdaBoost 到梯度树提升

AdaBoost 进一步发展为一个称为 **梯度树提升法** [3] 的数值优化问题，其目标是通过对添加新的弱学习器进行顺序优化来最小化模型的损失。使用梯度下降法来最小化损失，这扩展了技术以支持回归和多类分类。损失函数取决于我们想要解决的问题的类型。例如，对于回归，我们可以使用平均绝对误差 (MAE) 或均方根误差 (RMSE)，而对于分类，我们可以使用对数损失 (LogLoss) 或交叉熵。

**梯度树提升法解释回归**

让我们想象这样一个回归问题，我们想要根据浴室数量、卧室数量、停车场数量、房屋大小以及一个表示是否有空调的二进制变量来预测房屋价格。

![表 3：回归分析的样本数据集](img/a5499a3b5b902f8cf4bb1159dcb85602.png)

表 3：回归分析的样本数据集

现在，让我们考虑一个具有 2 个估计器（弱学习器）的梯度树提升法算法，其最大深度为 2，而不是 AdaBoost 中的 1（可以使用不同的最大深度和估计器数量来避免过拟合或欠拟合）。

首先要做的事情是预测我们数据集的平均价格，即 301k 美元。然后，我们计算平均价格与实际价格之间的差异，得到残差。

![表 4：回归分析中 GTB 的第一步](img/d0e63208200dc7df3b376da6c6b369b7.png)

表 4：回归分析中 GTB 的第一步

第一个估计器将尝试通过预测残差来改进误差。为此，它使用 `area` 进行第一次分割，第二次分割使用 `air conditioning` 和 `parking lots`，预测结果为 109k 美元，399k 美元，51k 美元和 -201k 美元。

真实值是 104k 美元，49k 美元，-1k 美元和 -151k 美元，这意味着我们需要预测 5k 美元，50k 美元，50k 美元和 -50k 美元的残差，以便第二个估计器减少实际价格与预测价格之间的差异。第二个估计器用于第一次分割的 `#bedrooms`，第二次分割的 `#bathrooms` 和 `area`，预测结果为 5k 美元，30k 美元，50k 美元和 -30k 美元。

最终预测将是预测值的加权总和：平均数、估计器 1 和 2，如图 3 所示，它们根据学习率进行加权。

![图 3：使用学习率为 1 的梯度树提升法在实际中的应用（图像由作者制作）](img/1af89a7ed92e32694c01201e4e600ced.png)

图 3：使用学习率为 1 的梯度树提升法在实际中的应用（图像由作者制作）

## CatBoost

CatBoost [4] 是一个梯度提升工具包，它通过结合有序提升和一种创新处理分类特征的方法，承诺解决大多数现有梯度提升算法实现中存在的目标泄漏问题。

CatBoost 避免在编码分类特征时泄漏的方式是从按顺序处理数据开始，即一次处理一行。CatBoost 不使用 **总体均值** 进行编码，而是使用一个定义的 **Prior**（通常为 0.05，可以在模型的超参数中设置），该 Prior 被加到具有相同类别和正目标值的样本数量（*OptionCount*）除以具有相同类别的先前行数（*n*）加 1。

![方程式 3：用于分类中编码分类值的公式](img/7ae962e68f9ada73d123329608ae95ba.png)

方程式 3：用于分类中编码分类值的公式

让我们使用之前的分类示例，并添加一个分类特征 `性别` 使用 CatBoost 逻辑进行编码。因此，在我们的情况下，第一行的编码值将是 0.05，因为我们没有之前的组合 `M-Churn`，并且这是第一个 `性别 = M` 的行，第二行也是同样的情况。对于第三行，我们已经看到了组合 `F-Churn`，因此，编码值是 (1+0.05)/(1+1) = 0.525。对于最后一行，由于没有 `性别 = M` 的 `Churn = 1`，其编码值是 (0+0.05)/(1+1) = 0.025。

![表格 5：使用 CatBoost 对分类中的分类特征进行编码](img/8776d58cec53512b9acdc9ba9374d123.png)

表格 5：使用 CatBoost 对分类中的分类特征进行编码

当涉及到回归时，过程类似，但不是计算组合 `正标签-类别` 出现的次数，而是将目标值相加，并计算该特定类别的某种移动平均值。

![方程式 4：用于回归中编码分类值的公式](img/10fde24d972a946ebf70c6ceb0779184.png)

方程式 4：用于回归中编码分类值的公式

让我们使用之前的回归示例，并编码 `空调` 特征。当值为 1 时，第一行的编码将是 301.25，因为该标签的 Sum Target 为 0，如果我们假设 Prior 等于训练数据集中目标值的平均值。对于第二行，情况相同。然而，对于第三行，Sum Target 是 350k，而 *n* 也是 1，这意味着编码值将是 (350+301.25)/(1+1) = 325.63k。按照相同的逻辑，第四行的编码值是 317.08k。

![表格 6：使用 CatBoost 对回归中的分类特征进行编码](img/2863720d53f7f2b93a0d6a1c6abbac05.png)

表格 6：使用 CatBoost 对回归中的分类特征进行编码

## CatBoost 排序器

我之前提到过，CatBoost 分类器的损失函数可以是 LogLoss 或交叉熵，而 CatBoost 回归的损失函数可以是 RMSE、MAE 或甚至分位数。然而，当涉及到 CatBoost 排序器时，损失函数必须是一个排序函数，如 YetiRank [5]。

YetiRank 的方程式如下：

![公式 4：YetiRank 损失函数](img/ccc3d9862f38f98f087c86c23a8fe7d7.png)

公式 4：YetiRank 损失函数

，其中索引*(i, j)*遍历查询检索到的所有文档对，*wij*是给定文档对的权重，*xi*和*xj*是排名函数对查询和文档*i*和*j*的预测。这个梯度提升优化问题试图最小化实际文档向量与预测向量之间的差异。

权重*wij*在排名文档方面起着最重要的作用。它是通过以下公式根据 100 次随机排列的分数来计算的：

![公式 5：新分数计算](img/41b2ac76b5e54e0bb32f336ca74e8bb6.png)

公式 5：新分数计算

，其中*ri*是一个在[0, 1]上均匀分布的随机变量。文档根据新的分数重新排名，每对连续文档的权重使用公式 1/*R*计算，其中*R*是两个中排名最高的文档的排名。

在完成所有 100 次试验后，至少在一个试验中连续出现的每一对文档都将有一个非零累积权重，其余所有文档对的权重将为 0。

考虑表 6 中的示例，在第一次排列之后，每本书都有一个新的分数。这些分数改变了排名，使得书籍 8 位于第 1 位，书籍 23 位于第 2 位，书籍 2 位于第 3 位，而书籍 14 保持在第 4 位。现在，我们计算排列 1 的权重，这对`8–23`的权重将是 1/1，对`2–14`的权重将是 1/3。

按照保持原始排名的排列 100 的逻辑，对`2–23`这对的权重将是 1/1，对`8–14`这对的权重将是 1/3。

![表 6：成对权重计算](img/5a9c08701f5e6fc89de5a5924635493c.png)

表 6：成对权重计算

在所有排列完成后，每一对的累积权重是所有排列中权重的总和。如果一个对在任何排列中都不是连续放置的，那么它将具有 0 权重。

![表 7：最终权重计算](img/a74a0438fc349e2032b570f702f190a0.png)

表 7：最终权重计算

## 带有 CatBoost Ranker 的推荐系统

在本节中，我将在[kaggle](https://www.kaggle.com/datasets/arashnic/book-recommendation-dataset)的公共数据集上实现 CatBoost Ranker，该数据集遵循[CC0：公共领域](https://creativecommons.org/publicdomain/zero/1.0/)许可。此数据集包含有关用户、书籍以及用户对书籍给出的评分的信息。我们将尝试根据每个用户的关联性对书籍进行排名。之后，我们使用 nDCG 来比较我们的排名与实际排名，实际排名是通过根据用户给出的评分对书籍进行排序得到的。

最终数据集由以下内容组成：

+   `用户-ID` – 识别一个用户

+   `位置` – 由城市、州和国家组成的逗号分隔的字符串

+   `年龄` – 用户的年龄

+   `ISBN` – 书籍标识符

+   `Book-Rating` – 用户对特定书籍的评分

+   `Book-Title` – 书籍标题

+   `Book-Author` – 书籍作者

+   `Year-of-Publication` – 书籍发布的年份

+   `Publisher` – 出版书籍的编辑

我们首先导入库：

```py
%matplotlib inline
import pandas as pd
from catboost import CatBoostRanker, Pool
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np
import random
from sklearn.metrics import ndcg_score
from category_encoders.cat_boost import CatBoostEncoder
from sklearn.decomposition import PCA
from sentence_transformers import SentenceTransformer
```

然后，我们加载三个数据集并将它们合并为一个数据集：

```py
books_df = pd.read_csv('data/Books.csv')
users_df = pd.read_csv('data/Users.csv')
ratings_df = pd.read_csv('data/Ratings.csv')

df = pd.merge(users_df, ratings_df, on='User-ID', how='left')
df = pd.merge(df, books_df, on='ISBN', how='left')
```

我们执行一些探索性数据分析以识别数据中的问题：

1.  移除用户未阅读书籍的观测值。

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

1.  检查`Age`、`Year-of-Publication`和`Book-Rating`的分布以识别异常。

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

![图 4：数据分布（由作者制作）](img/843fd71f6c56e32d8f9db4cbabfcbbcd.png)

图 4：数据分布（由作者制作）

1.  通过以下方式清理数据：

+   将`age > 100`（似乎是一个错误）替换为缺失值，由 CatBoost 处理。

+   将`Year-of-Publication <= 0`替换为中位数值，并将上限限制为 2021 年，因为这是数据集在 kaggle 上发布的时间。

+   移除`rating = 0`的观测值，因为这些书籍已被用户阅读但未评分。

+   从`Location`创建 3 个新特征（`city`、`state`、`country`）。由于城市信息过于杂乱，我们将不使用它。

```py
df['Age'] = np.where(df['Age'] > 100, None, df['Age'])

df['Year-Of-Publication'] = np.where(df['Year-Of-Publication'] <= 0, np.nanmedian(df['Year-Of-Publication']), df['Year-Of-Publication']).clip(0, 2021).astype(str)

df = df[df['Book-Rating'] > 0]

df['city'] = df['Location'].apply(lambda x: x.split(',')[0].strip()) # too noisy, we will not use
df['state'] = df['Location'].apply(lambda x: x.split(',')[1].strip())
df['country'] = df['Location'].apply(lambda x: x.split(',')[2].strip())
```

数据集清理完毕后，我们通过随机选择 70%的用户用于训练，10%用于验证，20%用于测试，将数据分为训练、验证和测试集。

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

之后，我们应用一些预处理：

1.  我们使用多语言编码器对文本特征`Book-Title`创建嵌入，并使用 PCA 降低维度，解释 80%的方差。我们使用多语言编码器，因为标题是用不同语言编写的。

```py
# model to create embeddings
model = SentenceTransformer("paraphrase-multilingual-MiniLM-L12-v2")

# train, val and test embeddings
training_books = train_df.loc[:, ["ISBN", "Book-Title"]].drop_duplicates()
val_books = val_df.loc[:, ["ISBN", "Book-Title"]].drop_duplicates()
test_books = test_df.loc[:, ["ISBN", "Book-Title"]].drop_duplicates()

train_embeddings = model.encode(training_books["Book-Title"].tolist(), normalize_embeddings=True)
val_embeddings = model.encode(val_books["Book-Title"].tolist(), normalize_embeddings=True)
test_embeddings = model.encode(test_books["Book-Title"].tolist(), normalize_embeddings=True)

# reduce dimensionality with PCA
pca = PCA(n_components=0.8, random_state=42)
train_embeddings = pca.fit_transform(train_embeddings)
val_embeddings = pca.transform(val_embeddings)
test_embeddings = pca.transform(test_embeddings)

# join embeddings to dfs
train_embeddings_df = pd.DataFrame(train_embeddings)
train_embeddings_df.columns = [f"Book-Title_{i}" for i in train_embeddings_df.columns]
training_books = pd.merge(training_books.reset_index(drop=True), train_embeddings_df, left_index=True, right_index=True)
train_df = pd.merge(train_df, training_books, on=["ISBN", "Book-Title"])

val_embeddings_df = pd.DataFrame(val_embeddings)
val_embeddings_df.columns = [f"Book-Title_{i}" for i in val_embeddings_df.columns]
val_books = pd.merge(val_books.reset_index(drop=True), val_embeddings_df, left_index=True, right_index=True)
val_df = pd.merge(val_df, val_books, on=["ISBN", "Book-Title"])

test_embeddings_df = pd.DataFrame(test_embeddings)
test_embeddings_df.columns = [f"Book-Title_{i}" for i in test_embeddings_df.columns]
test_books = pd.merge(test_books.reset_index(drop=True), test_embeddings_df, left_index=True, right_index=True)
test_df = pd.merge(test_df, test_books, on=["ISBN", "Book-Title"])
```

1.  由于在 CatBoost Ranker 中，分类特征使用 One-Hot 编码进行编码，我们将使用 category_encoders 中的 CatBoostEncoder 强制执行之前解释的回归编码。

```py
CATEGORICAL_FEATURES = ['Book-Author', 'Year-Of-Publication', 'Publisher', 'state', 'country']
TARGET = ['Book-Rating']

encoder = CatBoostEncoder()
train_df[CATEGORICAL_FEATURES] = encoder.fit_transform(train_df[CATEGORICAL_FEATURES], train_df[TARGET])
val_df[CATEGORICAL_FEATURES] = encoder.transform(val_df[CATEGORICAL_FEATURES])
test_df[CATEGORICAL_FEATURES] = encoder.transform(test_df[CATEGORICAL_FEATURES])
```

现在，我们使用以下方式定义 CatBoost 池用于训练、验证和测试数据集：

+   我们想要一起使用的数据以及特征

+   标签

+   应用于计算 YetiRank 分数的列，即对于每个用户，CatBoost 将为该用户计算书籍的最佳排名。

```py
# features
EXCLUDE_FEATURES = ['city', 'Image-URL-S', 'Image-URL-M', 'Image-URL-L', 'User-ID', 'ISBN', 'Location', 'Book-Title', 'Book-Rating']
FEATURES = [feat for feat in train_df.columns if feat not in EXCLUDE_FEATURES]

# Catboost Ranker requires sorting by groupid, i.e, same groupid should be placed consecutive in the dataset
train_df = train_df.sort_values(by='User-ID')
val_df = val_df.sort_values(by='User-ID')
test_df = test_df.sort_values(by='User-ID')

# training pool
train_pool = Pool(
    data=train_df[FEATURES],
    label=train_df[TARGET],
    group_id=train_df["User-ID"].tolist(), # YetiRank applied to User-ID as query and books as documents
)

# validation pool
val_pool = Pool(
    data=val_df[FEATURES],
    label=val_df[TARGET],
    group_id=val_df["User-ID"].tolist(), # YetiRank applied to User-ID as query and books as documents
)

# testing pool
test_pool = Pool(
    data=test_df[FEATURES],
    group_id=test_df["User-ID"].tolist(), # YetiRank applied to User-ID as query and books as documents
)
```

最后，只是训练、预测和计算 nDCG 分数。为了计算 nDCG，我选择了一个对多本书进行了评分且每本书评分不同的客户，以实现没有平局的适当排名。

```py
# train and predict
model = CatBoostRanker(loss_function="YetiRank", verbose=100)
model.fit(train_pool, eval_set=val_pool, early_stopping_rounds=100)
test_df["score"] = model.predict(test_pool)

# score
true_relevance = np.asarray([test_df[test_df['User-ID'] == 3542][TARGET[0]].tolist()])
y_relevance = np.asarray([test_df[test_df['User-ID'] == 3542]['score'].tolist()])
ndcg_score(true_relevance, y_relevance) 
```

用户 3542 的 nDCG 为`0.99553213`，这相当不错！

从特征重要性图表中，我们可以看到`state`、从`Book-Title`和`Publisher`创建的嵌入对排名预测的影响更大。

```py
feature_importance = model.get_feature_importance(data=train_pool, verbose=0)
```

![图 5：CatBoost Ranker 特征重要性（由作者制作）](img/9568837bc26d7475208fd01922a351d0.png)

图 5：CatBoost Ranker 特征重要性（图像由作者制作）

## 结论

总之，推荐系统对于组织的重要性不容忽视。这些智能算法不仅通过提供个性化推荐来增强用户体验，而且赋予组织做出数据驱动决策的能力，这些决策可以推动增长和创新。

在这篇文章中，我们展示了梯度树提升在不同问题上的工作原理以及它们如何应用于推荐系统。该算法不仅提供强大的推荐，还可以与可解释的解决方案如 SHAP 值相结合，以了解为什么做出这样的推荐。

**保持联系**：[LinkedIn](https://www.linkedin.com/in/rafaelguedes97/)，[Medium](https://medium.com/@rjguedes97)

## 参考文献

[1] 何志远，林丹臣，劳托马斯，吴米克。梯度提升机：综述。arXiv:1908.06951，2019。

[2] Yoav Freund，Robert E. Schapire。在线学习的决策理论推广及其在提升中的应用。计算机与系统科学杂志 55，119139（1997）。

[3] Friedman, Jerome H. "Greedy Function Approximation: A Gradient Boosting Machine." *The Annals of Statistics* 29, no. 5 (2001): 1189–1232\. [`www.jstor.org/stable/2699986.`](http://www.jstor.org/stable/2699986.)

[4] 柳德米拉·普罗霍伦科娃，格列布·古谢夫，亚历山大·沃罗比耶夫，安娜·维罗尼卡·多罗古什，安德烈·古林。CatBoost：具有类别特征的未偏斜提升。arXiv:1706.09516，2017。

[5] 安德烈·古林，伊戈尔·库拉连科，德米特里·帕夫洛夫。使用 YetiRank 赢得雅虎学习排序挑战赛的迁移学习赛道。JMLR：研讨会和会议论文集 14（2011）63–76
