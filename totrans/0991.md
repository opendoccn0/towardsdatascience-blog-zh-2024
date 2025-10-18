# SentenceTransformer：计算句子嵌入的模型

> 原文：[`towardsdatascience.com/sentencetransformer-a-model-for-computing-sentence-embedding-e8d31d9e6a8f`](https://towardsdatascience.com/sentencetransformer-a-model-for-computing-sentence-embedding-e8d31d9e6a8f)

在这篇帖子中，我们探讨了 2019 年发布的 SentenceTransformer [1]，它具有双编码器架构，并将 BERT 调整为产生高效的句子嵌入。

BERT（双向编码器 Transformer 表示）建立在所有 NLP 任务都依赖于标记/单词的意义这一理念之上。BERT 的训练分为两个阶段：1）预训练阶段，BERT 学习语言的一般意义；2）微调阶段，BERT 在特定任务上进行训练。

![图片来源于[3]](../Images/10a1663258e2756ef6557fc89574cadc.png)

图片来源于[[3](https://arxiv.org/pdf/1810.04805.pdf)]

BERT 在学习单词/标记的意义方面非常出色。但是，它在学习句子意义方面并不擅长。因此，它在某些任务上表现不佳，例如句子分类和句子成对相似度。

由于 BERT 产生标记嵌入，从 BERT 获取句子嵌入的一种方法是对所有标记的嵌入进行平均。SentenceTransformer 论文[1]表明，这种方法产生的句子嵌入质量非常低，几乎与获取 GLOVE 嵌入一样差。这些嵌入没有捕捉到句子的意义。

![图片由作者提供](img/7f280b5ee1dd7fb105fe819fc78f4636.png)

图片由作者提供

为了从 BERT 创建有意义的句子嵌入，SentenceTransformer 在少数与句子相关的任务上训练 BERT，例如：

1.  NLI（自然语言推理）：这项任务接收两个输入句子，并输出“蕴涵”、“矛盾”或“中性”。在“蕴涵”的情况下，句子 1 蕴涵句子 2。在“矛盾”的情况下，句子 1 与句子 2 矛盾。在第三种情况下，即“中性”，两个句子之间没有关系。

1.  STS（句子文本相似度）：这项任务接收两个句子并决定它们的相似度。通常使用余弦相似度函数来计算相似度。

1.  三元组数据集

## 在 NLI（分类目标）上训练 BERT

SentenceTransformer 使用 Siamese 网络在 NLI 任务上训练 BERT。Siamese 意味着孪生，它由两个结构完全相同且共享权重的网络组成。

![图片由作者提供](img/28d1a6ae518364a6f57a5955184c552b.png)

图片由作者提供

第一句句子 u 传递到第一个网络，第二句句子 v 传递到第二个网络。每个 BERT 后的平均池化会平均每个标记嵌入，得到一个 768 维的句子嵌入。我们可以称之为 emb(u)和 emb(v)。最后，我们将以下三个向量连接起来：`emb(u)`，`emb(v)`，`emb(u)-emb(v)`。这会得到一个 3*768 维的向量。然后我们通过一个密集层将其映射到 3 个神经元，使用 softmax 激活。每个神经元对应于蕴涵、矛盾或中性。

![图片来自 [1]](../Images/c47dbe068482db18f4f12ffa3b8273a9.png)

图片来自 [1]

为了训练这个网络，我们使用交叉熵损失。

## 在 STS (回归目标)上训练 BERT

句子文本相似度任务接收两个句子并计算它们的相似度。在 STS 上微调 BERT 的网络架构如下。它仍然是一个对齐网络，顶部有平均池化。

![作者图片](img/a009f7d631c3570dde5efef785dff4af.png)

作者图片

在 u 和 v 通过 BERT 和平均池化层后，我们得到 `emb(u)` 和 `emb(v)`，它们都是 768 维的。然后我们计算它们之间的余弦相似度，这将是一个范围在(-1,1)之间的分数。

为了训练这个网络，我们最小化真实相似度和预测相似度之间的平方误差损失。

## 在三元组数据集上训练 BERT (三元组目标)

在三元组目标中，模型接收一个锚点数据点，一个与锚点相关或接近的正样本，以及一个与锚点无关的负样本。

在文本域中收集这些数据，我们可以从文档中随机选择一个句子作为锚点，选择其后的句子作为正样本，并从不同的段落中随机选择一个句子作为负样本。

现在的关键是训练网络，使得锚点和正样本之间的距离即 `|a-p|` 仍然小于锚点和负样本之间的距离即 `|a-n|`。我们经常设置一个间隔 `eps` 并说 **我们希望 `|a-p|` 小于 `|a-n| - eps`。所以** 如果 `|a-p|<|a-m|-eps` 则 `loss=0` 。换句话说，如果 `|a-p|-|a-m|+eps < 0` 则 `loss=0` ，否则 `loss>0` 。

因此，损失函数变为：`Loss: = max (0, |a-p|-|a-m|+eps)`

![作者图片](img/3d228a27281e37907ceeed5e5f138ef9.png)

作者图片

提醒一下，上面解释的**三元组损失**是**对比损失**的一个更高级版本，其中我们输入模型两个句子 `a` 和 `b`，它们要么相似，要么不相似。对比损失定义为以下：

+   如果 `a` 和 `b` 相似，则我们最小化 `|a-b|` 。

+   如果它们不相似，则我们最大化 `|a-b|` 。如果它们的距离大于一个阈值 `m` 即 `|a-b| > m` ，那么我们不再最大化它（对我们来说足够不同）。因此，如果 `-|a-b| <-m` 或换句话说 `m-|a-b| <0` ，则我们的损失为零。

因此，损失函数变为 `y |a-b| + (1-y) max(0, m-|a-b|)` 其中 `y=1` 如果相似，否则 `y=0`。

在三元组损失上训练的网络通常比使用对比损失训练的相同网络收敛得更快。

## 在推理时间

无论我们使用什么方法对 BERT 进行句子理解任务的微调，在训练模型后，我们使用其中一个塔（BERT + pooling 层）为训练语料库中的所有句子创建句子嵌入。我们将所有内容保存在索引结构中。

然后在推理时间，我们将查询句子通过相同的模型，获取嵌入，然后从索引数据结构中检索这个句子的 K 个最近邻。KNN 相似度的度量通常是余弦相似度。

## 代码中的 SentenceTransformer

让我们使用*mrpc*（Microsoft Paraphrasing Corpus）[4]来训练一个句子转换器。这个数据集包含两个句子和一个标签，表示两个句子是否具有相同的意义。

要使用 SentenceTransformer，我们首先安装库：

```py
!pip install sentence_transformers
```

然后我们构建模型。构建模型非常简单，它包括三个步骤：

1.  加载现有的语言模型

1.  在标记上构建一个 pooling 层

1.  使用模块参数将上述两个步骤连接起来，并将其传递给 sentenceTransformer

让我们将这个步骤转化为代码：

```py
# Define model
## Step 1: use an existing language model
word_embedding_model = models.Transformer('bert-base-uncased')

## Step 2: use a pool function over the token embeddings
pooling_model = models.Pooling(word_embedding_model.get_word_embedding_dimension(), 
                               pooling_mode = 'cls',
                               pooling_mode_cls_token=True, 
                               pooling_mode_mean_tokens = False)

## Join steps 1 and 2 using the modules argument
model = SentenceTransformer(modules=[word_embedding_model, pooling_model])
```

在这段代码中，我们使用 BERT 模型作为 transformer。然后我们使用 pooling 层中的 CLS 标记来获取嵌入。

接下来，让我们加载数据集。我们使用 MRPC 数据集，该数据集位于[CC-by-V4 许可](https://huggingface.co/datasets?license=license:cc-by-4.0)；这是一个常见的开源许可，即 Creative Common（CC）许可。

```py
from datasets import load_dataset

dataset = load_dataset("glue", "mrpc")
```

![作者图片](img/d1e0b2727ec96bde05c45e53db3b1a89.png)

作者图片

您可以看到数据集由三个分割组成；每个分割包含两个句子和一个标签。我们构建训练数据作为一个`InputExample`的列表。每个`InputExample`将*texts*和*label*作为参数。

```py
# Format training data
train_examples = []
for example in dataset['train']:
    train_examples.append(InputExample(texts=[example['sentence1'], example['sentence2']], label=float(example['label'])))
```

我们然后将这个 _train*examples*列表传递给一个数据加载器：

```py
train_dataloader = DataLoader(train_examples, shuffle=True, batch_size=4)
```

接下来，我们选择训练损失：

```py
train_loss = losses.ContrastiveLoss(model=model)
```

现在，我们转向制作评估数据集：

```py
# Format evaluation data
sentences1 = []
sentences2 = []
scores = []
for example in dataset['validation']:
    sentences1.append(example['sentence1'])
    sentences2.append(example['sentence2'])
    scores.append(float(example['label'])) 
```

我们使用*binaryClassificationEvaluator*进行评估。请参阅完整的评估列表[这里](https://www.sbert.net/docs/package_reference/evaluation.html)。

```py
evaluator = evaluation.BinaryClassificationEvaluator(sentences1, sentences2, scores)
```

我们然后通过调用 fit 函数来训练模型：

```py
# Start training
model.fit(
    train_objectives=[(train_dataloader, train_loss)], 
    evaluator=evaluator,
    evaluation_steps=500,
    epochs=1, 
    warmup_steps=0,
    output_path='./sentence_transformer/',
    weight_decay=0.01,
    optimizer_params={'lr': 0.00004},
    save_best_model=True,
    show_progress_bar=True,

)
```

现在您的模型已经训练好了，您可以对任何特定的句子计算句子嵌入，如下所示：

```py
sentences = ['This is just a random sentence on a friday evenning', 'to test model ability.']

#Sentences are encoded by calling model.encode()
embeddings = model.encode(sentences)

print(embeddings)
```

如果您想计算模型在测试数据上的准确率，可以执行以下操作：

```py
from sentence_transformers import util

correct = 0
for row in dataset['test'].select(range(100)):
    u = model.encode(row['sentence1'])
    v = model.encode(row['sentence2'])
    cos_score = util.cos_sim(u, v)[0].numpy()[0]
    if cos_score > 0.5 and row['label'] == 1:
        correct += 1
    if cos_score <= 0.5 and row['label'] == 0:
        correct += 1

print(correct/100)
```

这将计算准确率，即正确预测的总数除以测试数据点的数量。

## 结论

在这篇帖子中，我们探讨了 sentenceTransformer 库和论文，并了解了它是如何解决从 BERT 计算句子嵌入的问题。SentenceTransformer 通过在 Siamese 和 Triplet 架构中对三个与句子相关的数据集（NLI、STS 和 triplet 数据集）进行微调，确保模型学习到有意义的句子嵌入。

* * *

如果您有任何问题或建议，请随时联系我：邮箱：[[email protected]](/cdn-cgi/l/email-protection) 领英：[`www.linkedin.com/in/minaghashami/`](https://www.linkedin.com/in/minaghashami/)

## 参考文献

1.  [Sentence-BERT: 使用 Siamese BERT-Networks 的句子嵌入](https://arxiv.org/abs/1908.10084)

1.  [sbert 仓库](https://www.sbert.net/docs/training/overview.html)

1.  [BERT: 用于语言理解的深度双向变换器预训练](https://arxiv.org/abs/1810.04805)

1.  [`huggingface.co/datasets/glue/viewer/mrpc`](https://huggingface.co/datasets/glue/viewer/mrpc)

1.  [交叉编码器 vs 双向编码器](https://www.sbert.net/examples/applications/cross-encoder/README.html)
