# 内存高效的嵌入

> 原文：[`towardsdatascience.com/memory-efficient-embeddings-d637cba7f006`](https://towardsdatascience.com/memory-efficient-embeddings-d637cba7f006)

![照片由 Kostiantyn Vierkieiev 在 Unsplash 上提供](img/ecd39944686ee1c2c55a328878b1592c.png)

照片由 [Kostiantyn Vierkieiev](https://unsplash.com/@kostiantynvierkieiev?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上提供

在处理分类数据时，初学者往往会求助于**one-hot 编码**。这通常是可以的，但如果你处理的是成千上万甚至数百万个类别，这种方法就变得**不可行**。这有以下原因：

1.  **维度增加：** 对于每个类别，你都会得到一个额外的特征。这可能导致**维度诅咒**。数据变得更加稀疏，模型可能会遭受计算复杂性的增加和泛化性能的下降。

1.  **语义丢失：** one-hot 编码将每个类别视为一个独立特征，忽略了类别之间任何潜在的语义关系。我们失去了原始分类变量中存在的有意义的关系。

这些问题出现在自然语言处理（我们有一堆单词）或推荐系统（我们有一堆客户和/或文章）的领域，并且可以通过**嵌入**的帮助来解决。然而，如果你有很多这样的嵌入，你的模型对内存的需求可能会激增到几个吉字节。

在这篇文章中，我想向你展示几种减少这种内存占用痕迹的方法。其中一种方法来自一篇有趣的论文[使用互补分区进行内存高效推荐系统的组合嵌入](https://arxiv.org/abs/1909.02107) by Shi 等人。我们还将进行一些实验，看看这些方法在评分预测任务中的表现如何。

## 嵌入

简而言之，我们想要的是长度为*d*的短而密集的向量，而不是长而稀疏的向量——我们的嵌入。嵌入维度*d*是一个我们可以自由选择的超参数。

![](img/c4903e4e869cbe1ffb425949125d51c1.png)![左：one-hot 编码，右：嵌入。图片由作者提供。](img/fc8d6851495ec21c3857bdbbaf1a0f99.png)

左：one-hot 编码，右：嵌入。图片由作者提供。

嵌入是短且应捕捉类别某些意义的实值向量。这些实数是在训练过程中学习的。对于 TensorFlow 中的具体实现，请参阅我的另一篇文章：

> [**基于嵌入的推荐系统简介**](https://towardsdatascience.com/introduction-to-embedding-based-recommender-systems-956faceb1919)

### 模型大小

嵌入非常棒，一旦你使用了它们，你就再也不想回去了。然而，如果你有很多类别，你必须为每个类别存储一串实数。你可以想象一个包含 6 个类别、维度为 4 的小嵌入表，如下所示：

![图由作者。](img/38708a5ef1ee7d888fea4ee18e5b886c.png)

图由作者提供。

通常情况下，对于 *N* 个类别和维度 *d*，该表的大小为 *N* ⋅ *d*，这也是内存需求来源的地方。

这个表的大小很容易失控：在我的工作中，我构建了一个基于嵌入的推荐系统，为超过一百万的客户提供服务。推荐系统的大小通常是**700 MB**，这使得在某些地方部署模型变得困难，例如 BigQuery。[这里](https://cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-tensorflow#limitations)你可以读到，模型的最大大小限制为 450 MB。所以，让我们看看我们如何大约将这个模型的大小减半！

## 简单技巧以减少嵌入表大小

有几种方法可以使这个表变小，但通常情况下，会有权衡：

> 减少表大小会降低你的模型性能。

尽管如此，我们仍然可以尝试在内存和任务性能之间找到最佳平衡点——可能是一个 50 MB 的模型，准确率达到 91%，比一个 10 GB 的模型准确率达到 93%要好。让我们看看我们如何实现这一点。

### 降低维度

减少内存的最简单方法可能是减少维度 *d*。

![图由作者。](img/afbb79a6e89cdeeef964a3af7203d083.png)

图由作者提供。

这可能效果很好，但一旦你的维度变得太低，你的模型可能就不再足够表达了。想象一下将维度降低到 *d* = 1，例如。如果你处理的是数百万个类别，你可能会丢失很多信息。尽管如此，有些人喜欢以**目标编码**的形式进行这种极端压缩。

### 哈希技巧

另一种方法是通过将几个类别分组在一起来减少类别数量 *N*。你可以有系统地做，例如，将你认为相当相似的几个类别组合在一起。这可能是一项大量工作，因此人们经常使用**哈希函数**来找到随机的分组。

![图由作者。](img/b9ca0034e375397a9269075b35a399d0.png)

图由作者提供。

在这两种情况下，不同的类别可以获取相同的嵌入。这通常会使学习好的嵌入变得更加困难，因为你可能会混淆行为本质上不同的类别。

![行数越少意味着一些类别必须共享相同的嵌入。图由作者。](img/3023808dc221c3ffe5f753da65f60429.png)

行数越少意味着一些类别必须共享相同的嵌入。图由作者提供。

### 降低浮点精度

我之前省略了一件事，那就是浮点数本身的大小。我们可以将我们的嵌入下采样到 float16，甚至 float8。表格**大小**保持不变，但每个单元格的**位数减少了**。如果你使用 float16，这会给你 50% 的减少率，如果你使用 float8，则是 75%。

注意，[不建议直接将所有 float32 转换为 float16](https://www.tensorflow.org/api_docs/python/tf/keras/backend/set_floatx)，因为这可能会引起训练不稳定，即你在训练时得到 NaN。

## 组合嵌入

让我们转向 Shi 等人撰写的论文[使用互补分区进行内存高效推荐系统的组合嵌入](https://arxiv.org/abs/1909.02107)。在他们的论文中，他们描述了一种比**哈希技巧**更好的节省内存的方法。

在我们深入探讨它是如何工作的之前，让我们简要回顾一下我们如何使用我们的**正常嵌入**。让我们假设 *N* 个类别从 0 编号到 *N* – 1。如果我们想检索类别 *i* 的嵌入，我们只需查找矩阵的第 *i* 行，并将这个向量作为嵌入输出。完成。

### 想法

他们提出了他们方法的许多不同版本，但让我们从他们所谓的**商-余数技巧**开始。在这里，他们创建了两个包含维度 *d* 的**较小表格**。让我们假设一个表格的大小为 *M*，另一个为 *N / M*。为了一个数值示例，让我们假设我们有 *N* = 100 个类别，并设置 *M* = 20。那么我们有两个嵌入表格，一个大小为 20，另一个大小为 5。

![图片由作者提供。](img/8d417e6ede9be2a0907e60edc9175c74.png)

图片由作者提供。

让我们再次假设我们的 *N* 个类别从 0 编号到 *N* – 1，并且我们想要获取类别 *i* 的嵌入。想法是查找**两个****组合嵌入**——每个表格一个——并将这两个嵌入组装成一个最终的嵌入，例如通过逐分量相加或相乘。作者建议**相乘**它们。

因此，我们使用两个更小的表格创建了一个嵌入。总共，我们只需要存储 *M ⋅ d +* (*N* / *M*) *⋅ d =* (*M + N* / *M*) *⋅ d* 个数字，这总是小于 *N ⋅ d*。

### 他们的算法

我们如何知道应该查找较小表格中的哪些嵌入呢？嗯，做一下**带余数的除法**！假设我们需要某个类别编号为 *i* 的嵌入。如果你还记得你的学生时代，你就会知道我们可以找到两个数 *q* 和 *r*，使得 *i = q ⋅ M + r*。*q* 被称为商，而 *r* 是余数。

例如，取 *i* = 77。我们可以将 77 写成 **3** ⋅ 20 + **17**，这里的**商 3**和**余数 17**是我们在较小表格中查找组合嵌入的索引。

通常，我们得到以下算法：

![从他们的论文中。m = M, D = d, |S| = N. 中间带点的圆圈表示向量的逐元素乘法，也称为 Hadamard 积。](img/7fdfa2b4f60cb06bebff2355ac59524c.png)

从他们的论文中。m = M, D = d, |S| = N。中间带点的圆圈表示向量的逐元素乘法，也称为 Hadamard 积。

那么 *j* = 57 呢？没问题，**2** ⋅ 20 + **17**。在这里，我们可以看到类别 *i* 和 *j* 如何共享相同的 **余数嵌入** 17，这将类别 *i* = 77 和 *j* = 57 相关联。然而，它们的商嵌入不同，因此最终的嵌入也不同。

### 减少增益

你可以通过 `i // M` 和 `i % M` 轻松地得到商和余数。我喜欢这个想法，因为它简单易懂且易于实现。如果你想通过这种方法最小化内存使用，你必须最小化函数 *f*(*M*) = *M + N* / *M* 在 *M* 上的值。如果我们忽略 *M* 是一个整数的事实，我们可以对 *f* 求导得到 *f*‘(*M*) = 1 – *N* / _M_²，如果我们解 *f*‘(*M*) = 0，我们得到 *M* = √*N.* 在这种情况下，**两个表** 大约具有 **相同的长度**。

这意味着我们只需要存储大约 √_N ⋅ d 而不是旧的 *N ⋅ d* 值，这是一个巨大的提升。如果你想再次使用这些数字，我们可以将 100 *⋅ d* 值降低到 ***2 ⋅* √10*0 ⋅ d =* 2*0⋅ d* 值，即 **减少了 80**%，与 **d** 无关。如果你认为这已经很多了，那么就插入更大的 *N* 值，这在使用嵌入时通常是情况。对于 *N = 10,000*，我们已经有了 98% 的巨大减少！

**但请记住，这种压缩级别可能会显著降低性能。使用内存最优的均匀分割并不总是最佳选择。从模型性能的角度来看，不均匀的分割 *M* ≠ √*N* 可能会更好**。***

### 推广

你可以轻松地推广这个想法。对于一个给定的索引 *i*，只需将其以某种方式分成两个较小的数字。为什么是两个？你也可以分成更多——比如说 *k* 个数字，并应用相同的逻辑。一种方法是利用[中国剩余定理](https://en.wikipedia.org/wiki/Chinese_remainder_theorem)，这听起来比实际情况要复杂。基本上，你选择一些数字 _M_₁, _M_₂, …, *Mₙ*（称为模数），使得

1.  它们之间没有公共因子，

1.  它们的乘积大于 *N*。

这些是技术要求，以确保两个不同的类别 *i* 和 *j* 获得不同的组合嵌入，就像在商-余数的情况下一样。

然后，你只需计算 `i % M_1` , `i % M_2` , …, `i % M_n` ，这样你就有 *n* 个索引可以在 *n* 个大小为 _M_₁, _M_₂, …, *Mₙ* 的更小表中查找。内存需求因此简单为 (_M_₁ + _M_₂ + … + *Mₙ*) *⋅ d*，如果模数都大约是 *ⁿ*√*N 的大小，这可以低至 *n* *⋅ ⁿ*√*N ⋅ d*。作为一个数值示例，取 *N* = 100，*n* = 5。在这种情况下，减少大约为 87%。对于 *N* = 10,000 和 *n* = 5，我们得到大约 99.7% 的内存需求减少。

再次提醒，如果这还不够的话！你可能需要选择不同的数字，这会降低减少量，但会提高模型的性能。

## TensorFlow 中的实现

在我们将此逻辑实现于 TensorFlow 之前，让我们确保大家都处于同一认知水平。让我们回顾一下如何在 TensorFlow 中使用嵌入层：

```py
import tensorflow as tf

N = 100
d = 64

embedding_layer = tf.keras.layers.Embedding(N, d)
X = tf.constant([1, 2, 3])

print("Output shape:", embedding_layer(X).shape)
print("Embedding table shape:", embedding_layer.get_weights()[0].shape)

# Output:
# Output shape: (3, 64)
# Embedding table shape: (100, 64)
```

### 商余层

到目前为止，一切都很简单。现在让我们实现商余技巧。以下代码应该对你来说是有意义的。`X` 是一个包含大量整数的张量（一个数组）。在 `call` 方法中，我们计算商和余数，并从组合表 `quotient_embedding` 和 `remainder_embedding` 中查找相应的值。

```py
class DivisionCompositionEmbedding(tf.keras.layers.Layer):
    def __init__(self, input_dim, output_dim, divisor, **embedding_layer_kwargs):
        super().__init__()
        self.input_dim = input_dim
        self.output_dim = output_dim
        self.divisor = divisor

        self.quotient_embedding = tf.keras.layers.Embedding(input_dim // divisor, output_dim, **embedding_layer_kwargs)
        self.remainder_embedding = tf.keras.layers.Embedding(divisor, output_dim, **embedding_layer_kwargs)

    def call(self, X):
        quotient_embedding = self.quotient_embedding(X // self.divisor)
        remainder_embedding = self.remainder_embedding(X % self.divisor)

        return quotient_embedding * remainder_embedding
```

你现在可以像使用其他任何层一样使用这个层。

```py
N = 100
d = 64
M = 20

embedding_layer = DivisionCompositionEmbedding(N, d, M)
X = tf.constant([1, 2, 3])
print("Output shape:", embedding_layer(X).shape)
print("First embedding table shape:", embedding_layer.get_weights()[0].shape)
print("Second embedding table shape:", embedding_layer.get_weights()[1].shape)

# Ouput:
# Output shape: (3, 64)
# First embedding table shape: (5, 64)
# Second embedding table shape: (20, 64)
```

### 中国剩余层

这个也很简单。只需看：

```py
class ChineseRemainderCompositionEmbedding(tf.keras.layers.Layer):
    def __init__(self, input_dim, output_dim, moduli, **embedding_layer_kwargs):
        super().__init__()
        self.input_dim = input_dim
        self.output_dim = output_dim
        self.moduli = moduli

        self.embeddings = [tf.keras.layers.Embedding(modulus, output_dim, **embedding_layer_kwargs) for modulus in moduli]
        self.multiply = tf.keras.layers.Multiply()

    def call(self, X):
        embeddings = [embedding(X % modulus) for embedding, modulus in zip(self.embeddings, self.moduli)]

        return self.multiply(embeddings)
```

让我们再次检查使用方法：

```py
N = 100
d = 64
Ms = (7, 11, 13)

embedding_layer = ChineseRemainderCompositionEmbedding(N, d, Ms)
X = tf.constant([1, 2, 3])
print("Output shape:", embedding_layer(X).shape)
print("First embedding table shape:", embedding_layer.get_weights()[0].shape)
print("Second embedding table shape:", embedding_layer.get_weights()[1].shape)
print("Third embedding table shape:", embedding_layer.get_weights()[2].shape)

# Output:
# Output shape: (3, 64)
# First embedding table shape: (7, 64)
# Second embedding table shape: (11, 64)
# Third embedding table shape: (13, 64)
```

## 性能结果

作者使用了 Criteo Ad Kaggle 竞赛数据集来测试他们的点击率预测模型。它有 13 个密集特征和 26 个分类特征。他们使用了两种不同的神经网络架构来测试他们的方法：DCM 和 DLRM。以下是他们的一个结果：

![图 4（来自他们的论文）：在 5 次试验中训练 DCN（左）和 Facebook DLRM（右）网络时，验证损失与迭代次数的关系。均值和标准差都被绘制出来。"Full Table" 对应于使用完整嵌入表（不使用哈希）的基线，"Hash Trick" 指的是哈希技巧，"Q-R Trick" 指的是商余技巧（带有逐元素乘法）。请注意，哈希技巧和商余技巧导致模型大小大约减少 4 倍。](img/2349256773c94f7b54c706894deeb96c.png)

图 4（来自他们的论文）：在 5 次试验中训练 DCN（左）和 Facebook DLRM（右）网络时，验证损失与迭代次数的关系。均值和标准差都被绘制出来。"Full Table" 对应于使用完整嵌入表（不使用哈希）的基线，"Hash Trick" 指的是哈希技巧，"Q-R Trick" 指的是商余技巧（带有逐元素乘法）。请注意，哈希技巧和商余技巧导致模型大小大约减少 4 倍。

你可以看到，哈希技巧和商余技巧产生了更小的模型，但商余技巧的压缩方法似乎更好。对于这个特定的数据集和这些模型，哈希技巧的嵌入比商余技巧的嵌入对模型性能的损害更大。他们在论文中有更多的图表，确保查看！

不幸的是，作者**忘记比较他们新的嵌入层与简单的维度或精度降低方法**。如果只是将*d*减少 80%，例如，将会很有趣看到会发生什么。

### 我的实验

我还通过构建一个简单的推荐器来对[MovieLens 20M 数据集](https://grouplens.org/datasets/movielens/20m/)进行了实验。这个数据集充满了用户以 1 到 5 颗星的形式对电影的评分。我构建了一个回归模型，

1.  嵌入了一个用户，

1.  嵌入了一个电影，

1.  连接这些嵌入，

1.  使用线性层输出一个单一的数字。

这里是代码：

```py
import tensorflow as tf

class Model(tf.keras.Model):
    def __init__(self, user_model, movie_model):
        super().__init__()
        self.user_model = user_model
        self.movie_model = movie_model
        self.concatenate = tf.keras.layers.Concatenate()
        self.linear = tf.keras.layers.Dense(1, activation="sigmoid")

    def call(self, X):
        concat = self.concatenate([self.user_model(X[:, 0]), self.movie_model(X[:, 1])])
        return 4.5 * self.linear(concat) + 0.5
```

注意，你可以将嵌入层传递给模型，这样我就可以尝试一个完整的（正常）嵌入层，也可以尝试哈希、商余和中国剩余技巧。

然后，你可以使用[polars](https://pola.rs/)这样加载数据：

```py
# !pip install polars

import polars as pl

TRAIN_SET_SIZE = 19_000_000
EMBEDDING_DIM = 8
BATCH_SIZE = 1024

ratings = (
    pl.scan_csv(
        "ml-20m/ratings.csv",
    )
    .with_columns(pl.col("userId").rank(method="dense").alias("userId_encoded"), pl.col("movieId").rank(method="dense").alias("movieId_encoded"))
    .collect()
    .sample(fraction=1.0, shuffle=True, seed=0)
)

train = ratings.head(TRAIN_SET_SIZE)
evaluation = ratings.tail(-TRAIN_SET_SIZE)

X_train = train.select(["userId_encoded", "movieId_encoded"]).cast(pl.Int32).to_numpy()
y_train = train.select(["rating"]).to_numpy()
X_evaluation = evaluation.select(["userId_encoded", "movieId_encoded"]).cast(pl.Int32).to_numpy()
y_evaluation = evaluation.select(["rating"]).to_numpy()

train_ds = tf.data.Dataset.from_tensor_slices((X_train, y_train)).batch(BATCH_SIZE).cache().prefetch(tf.data.AUTOTUNE)
evaluation_ds = tf.data.Dataset.from_tensor_slices((X_evaluation, y_evaluation)).batch(BATCH_SIZE).cache().prefetch(tf.data.AUTOTUNE)
```

注意，我使用了相当小的嵌入维度 8，因此进一步降低性能变得困难。我们仍然可以将它降低到 1 维，这会产生 87.5%的最大内存减少率。

我创建了一个小的训练函数

```py
def train(user_model, movie_model):
    model = Model(user_model, movie_model)
    model.compile(loss="mse", optimizer="adam")
    model.fit(train_ds, epochs=3, validation_data=evaluation_ds, callbacks=[tf.keras.callbacks.EarlyStopping()])
    print(model.summary())

    return model
```

我的结果：

![在偶数情况下，我选择了 M = N0.5，即最大压缩。在奇数情况下，我使用了 M = N0.8。对于中国剩余，我使用了大约 200 的 3 个模数。图片由作者提供。](img/b9e09201d49110d4f78e0d55be2a2b4b.png)

在偶数情况下，我选择了 M = *N**0.5，即最大压缩。在奇数情况下，我使用了 M = N**0.8。对于中国剩余，我使用了大约 200 的 3 个模数。图片由作者提供。

我可以复制出作者提出的方法确实比简单的哈希技巧要好。但最大的惊喜是，即使将维度减少到 1，也能得到与原始模型相当的性能模型。**免费**地实现了 87%的性能提升，**在模型性能**和**代码更改**方面。哇。

我并不是说简单的维度降低方法也会对作者有效，但看到与他们的方法相比会发生什么将会很有趣。我将发送消息并更新文章，以便在收到答案时进行更新。

**注意：**我也尝试使用 float16 代替 float32，但遇到了上述数值问题，训练无法完成。

## 结论与讨论

在这篇文章中，我们看到了嵌入是编码分类数据的巧妙工具。然而，这些嵌入可能导致难以部署的大型模型，因此了解减少嵌入表大小的措施是很好的。

首先，我们讨论了一些简单的方法，例如

+   减少表格的宽度（减少*d*）

+   减少表格的高度（减少*N*，哈希技巧）

+   减少单元格的内存（更少的浮点精度）

然后，我通过 Shi 等人介绍了一个新的想法。我们不再使用一个大的表格，而是使用几个小的表格，并将它们拼接起来以得到我们期望的结果。这与

+   每个类别都有一个嵌入，并且

+   随机组合类别以赋予它们相同的嵌入（哈希）

在他们的方法中，一个类别会得到几个组合嵌入，然后可以相乘，例如，以得到最终的嵌入。每个组合嵌入都被多个类别使用，这与哈希技巧类似。然而，作者创建的方法确保两个不同类别的最终嵌入不会相同，这与我们在完整哈希表中的情况类似。

> 这是一个你可以拥有的好方法，但我的实验表明，你永远不应该忘记简单的解决方案。

* * *

我希望你在今天学到了一些新的、有趣的和有价值的东西。感谢阅读！

> *如果您有任何问题，请通过[LinkedIn](https://www.linkedin.com/in/dr-robert-k%C3%BCbler-983859150/)联系我！*

如果你想更深入地了解算法的世界，试试我的新书《All About Algorithms》！我仍在寻找作家！

> [**All About Algorithms**](https://allaboutalgorithms.com)
