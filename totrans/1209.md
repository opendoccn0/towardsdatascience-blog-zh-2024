# 在 Transformer 中理解位置嵌入：从绝对到旋转

> 原文：[`towardsdatascience.com/understanding-positional-embeddings-in-transformers-from-absolute-to-rotary-31c082e16b26`](https://towardsdatascience.com/understanding-positional-embeddings-in-transformers-from-absolute-to-rotary-31c082e16b26)

Transformer 的关键组件之一是**位置嵌入**。你可能会问：为什么？因为 Transformer 中的自注意力机制是对称不变的；这意味着它计算输入序列中每个标记从其他标记接收到的注意力量，但它不考虑标记的顺序。事实上，*注意力机制将序列视为一个标记袋*。因此，我们需要另一个组件，称为位置嵌入，它考虑标记的顺序并影响标记嵌入。但不同的位置嵌入类型有哪些？它们是如何实现的？

在这篇文章中，我们探讨了三种主要类型的位置嵌入，并深入探讨了它们的实现。

**以下是本篇文章的目录：**

1.  概述和背景

1.  绝对位置嵌入

+   2.1 学习方法

+   2.2 固定方法（正弦波）

+   2.3 代码示例：RoBERTa 实现

1.  相对位置嵌入

+   3.1. 通俗解释

+   3.2. 技术解释

+   3.3 代码示例：Transformer-XL 实现

1.  旋转位置嵌入（RoPE）

+   4.1. 通俗解释

+   4.2. 技术解释

+   4.3. 相对性的数学证明

+   4.4 高维旋转矩阵

+   4.5 代码片段：Roformer 实现

1.  结论

1.  参考文献

## 1. 概述和背景

在自然语言处理（NLP）中，序列中单词的顺序对于理解意义非常重要，就像对人类一样。如果顺序被打乱，意义就会完全改变。考虑 *"Sam sits down on the mat"* 和 *"The mat sits down on Sam"*，其中一次重新排序会完全改变意义。

Transformer 是许多现代自然语言处理（NLP）系统的核心，它们并行处理所有单词。这种并行处理发生在注意力机制中，它们计算每个标记从输入上下文中的其他标记接收到的注意力分数。虽然并行性在本质上对效率有很大帮助，但它导致模型失去了所有关于单词顺序的概念。因此，Transformer 有一个额外的组件，称为位置嵌入，它创建包含标记在序列中位置或顺序概念的向量。

存在着许多不同类型的位置嵌入。三种主要且广为人知的是绝对位置嵌入、相对位置嵌入和旋转位置嵌入（RoPE）。

## 2. 绝对位置嵌入

绝对位置嵌入就像给句子中的每个标记分配一个唯一的数字。在实践中，我们为序列中的每个位置创建一个向量。在最简单的情况下，每个标记的位置嵌入是一个除了标记位置索引外其他位置为零的 one-hot 向量。然后我们在将它们输入到 Transformer 之前将这些位置嵌入向量添加到标记嵌入中。

例如，在句子“我是一名学生”中，有 4 个标记。每个标记都得到一个唯一的位置嵌入向量。假设嵌入维度是 3。那么第一个标记“我”将得到 one-hot 编码`[1, 0, 0]`，第二个得到`[0, 1, 0]`，依此类推。

虽然 one-hot 编码是一种直接传达位置嵌入概念的方法，但在实践中，有更好的方法来实现绝对位置嵌入。所有不同的实现都简单有效，但它们可能难以处理非常长的序列或比它们训练的序列更长的序列。

让我们来看看这些实现。

### 2.1 实现方法

绝对位置嵌入的实现通常涉及创建一个大小为“词汇*嵌入*维度”的查找表。这意味着对于词汇表中的每个标记，查找表中都有一个条目，并且该条目是“嵌入*维度”维度的。

存在两种主要的绝对位置嵌入类型：

1.  **学习得到的**：在学习方法中，嵌入向量是随机初始化的，然后在训练过程中进行训练。这种方法在原始的 Transformer 论文[5]以及 BERT、GPT 和 RoBERTa 等流行模型中得到了应用。很快，我们将在代码中看到一个这个方法的例子。这种方法的一个缺点是，它可能无法很好地泛化到训练过程中看到的序列长度之外，仅仅是因为查找表中没有这些位置条目。

**2. 固定**：这种方法，也称为**正弦位置编码**，在开创性的“Attention Is All You Need”论文[5]中提出。这种方法使用不同频率的正弦和余弦函数为每个位置创建独特的模式。这种编码的公式如下：

![正弦位置编码 - 图像由作者提供](img/1379f298e6bf75d5e0840ef04ab528a2.png)

正弦位置编码 – 图像由作者提供

在上述公式中，*PE*是位置嵌入，`d`是模型的维度，也称为嵌入维度。基本上，位置嵌入向量对于偶数索引处的`pos`位置由`sin`控制，而对于奇数索引由`cos`控制。

这种方法的一个关键优势是它能够外推到训练过程中未遇到的序列长度；这当然在处理不同大小的输入时提供了很大的灵活性。

无论类型（学习得到的或固定的），一旦创建了绝对位置嵌入，它们就会被添加到标记嵌入中：

![图片由作者提供](img/02fa17c5c12af089bebba031bd6f821d.png)

图片由作者提供

让我们一起看看 RoBERTa 模型源代码中的学习位置嵌入。代码取自 HuggingFace 代码仓库[这里](https://github.com/huggingface/transformers/blob/main/src/transformers/models/roberta/modeling_roberta.py)。

```py
class RobertaEmbeddings(nn.Module):

    # Copied from transformers.models.bert.modeling_bert.BertEmbeddings.__init__
    def __init__(self, config):
        super().__init__()
        self.word_embeddings = nn.Embedding(config.vocab_size, config.hidden_size, padding_idx=config.pad_token_id)
        self.position_embeddings = nn.Embedding(config.max_position_embeddings, config.hidden_size)
        self.token_type_embeddings = nn.Embedding(config.type_vocab_size, config.hidden_size)

        # self.LayerNorm is not snake-cased to stick with TensorFlow model variable name and be able to load
        # any TensorFlow checkpoint file
        self.LayerNorm = nn.LayerNorm(config.hidden_size, eps=config.layer_norm_eps)
        self.dropout = nn.Dropout(config.hidden_dropout_prob)
        # position_ids (1, len position emb) is contiguous in memory and exported when serialized
        self.position_embedding_type = getattr(config, "position_embedding_type", "absolute")
        self.register_buffer(
            "position_ids", torch.arange(config.max_position_embeddings).expand((1, -1)), persistent=False
        )
        self.register_buffer(
            "token_type_ids", torch.zeros(self.position_ids.size(), dtype=torch.long), persistent=False
        )

        # End copy
        self.padding_idx = config.pad_token_id
        self.position_embeddings = nn.Embedding(
            config.max_position_embeddings, config.hidden_size, padding_idx=self.padding_idx
        )

    def forward(
        self, input_ids=None, token_type_ids=None, position_ids=None, inputs_embeds=None, past_key_values_length=0
    ):
        if position_ids is None:
            if input_ids is not None:
                # Create the position ids from the input token ids. Any padded tokens remain padded.
                position_ids = create_position_ids_from_input_ids(input_ids, self.padding_idx, past_key_values_length)
            else:
                position_ids = self.create_position_ids_from_inputs_embeds(inputs_embeds)

        if input_ids is not None:
            input_shape = input_ids.size()
        else:
            input_shape = inputs_embeds.size()[:-1]

        seq_length = input_shape[1]

        # Setting the token_type_ids to the registered buffer in constructor where it is all zeros, which usually occurs
        # when its auto-generated, registered buffer helps users when tracing the model without passing token_type_ids, solves
        # issue #5664
        if token_type_ids is None:
            if hasattr(self, "token_type_ids"):
                buffered_token_type_ids = self.token_type_ids[:, :seq_length]
                buffered_token_type_ids_expanded = buffered_token_type_ids.expand(input_shape[0], seq_length)
                token_type_ids = buffered_token_type_ids_expanded
            else:
                token_type_ids = torch.zeros(input_shape, dtype=torch.long, device=self.position_ids.device)

        if inputs_embeds is None:
            inputs_embeds = self.word_embeddings(input_ids)
        token_type_embeddings = self.token_type_embeddings(token_type_ids)

        embeddings = inputs_embeds + token_type_embeddings
        if self.position_embedding_type == "absolute":
            position_embeddings = self.position_embeddings(position_ids)
            embeddings += position_embeddings
        embeddings = self.LayerNorm(embeddings)
        embeddings = self.dropout(embeddings)
        return embeddings
```

注意在 `__init__` 方法中的以下行是如何使用随机值初始化学习到的位置嵌入的：

```py
self.position_embeddings = nn.Embedding(config.max_position_embeddings, config.hidden_size)
```

然后在 `forward` 方法中，将位置嵌入添加到标记嵌入中

```py
if self.position_embedding_type == "absolute":
    position_embeddings = self.position_embeddings(position_ids)
    embeddings += position_embeddings
```

让我们一起在一个文本输入上运行代码，看看结果：

```py
from transformers import RobertaConfig

config = RobertaConfig()

print(config)
```

```py
RobertaConfig {
  "attention_probs_dropout_prob": 0.1,
  "bos_token_id": 0,
  "classifier_dropout": null,
  "eos_token_id": 2,
  "hidden_act": "gelu",
  "hidden_dropout_prob": 0.1,
  "hidden_size": 768,
  "initializer_range": 0.02,
  "intermediate_size": 3072,
  "layer_norm_eps": 1e-12,
  "max_position_embeddings": 512,
  "model_type": "roberta",
  "num_attention_heads": 12,
  "num_hidden_layers": 12,
  "pad_token_id": 1,
  "position_embedding_type": "absolute",
  "transformers_version": "4.31.0",
  "type_vocab_size": 2,
  "use_cache": true,
  "vocab_size": 50265
}
```

正如你在上面打印的配置参数中看到的，我们有 `"position_embedding_type": "absolute"`，我们看到上下文窗口长度为 `512`："max_position_embeddings": 512"。让我们获取一个 `RobertaEmbedding` 对象：

```py
emb = RobertaEmbeddings(config)
print(emb)
```

```py
RobertaEmbeddings(
  (word_embeddings): Embedding(50265, 768, padding_idx=1)
  (position_embeddings): Embedding(512, 768, padding_idx=1)
  (token_type_embeddings): Embedding(2, 768)
  (LayerNorm): LayerNorm((768,), eps=1e-12, elementwise_affine=True)
  (dropout): Dropout(p=0.1, inplace=False)
)
```

你在上面看到 `RobertaEmbedding` 层，有一个 `(word_embeddings): Embedding(50265, 768, padding_idx=1)`，这是一个形状为 `50265*768` 的随机初始化的嵌入矩阵；这意味着词汇量大小为 `50265`，每个嵌入向量是 `768` 维的。

然后我们看到 `(position_embeddings): Embedding(512, 768, padding_idx=1)`，这是位置嵌入向量，它们再次随机初始化，并且是 `768` 维向量。注意这个嵌入矩阵的大小是 `512*768`，这表明我们将只有 `512` 个位置的位置嵌入。因此，如果在推理时出现超过 `512` 个标记的序列，我们就没有为其学习到的位置嵌入！！这是我们之前讨论过的学习绝对位置嵌入的一个注意事项。

让我们取一个序列并喂给嵌入层：

```py
from transformers import RobertaTokenizer

# Initialize the tokenizer
tokenizer = RobertaTokenizer.from_pretrained("roberta-base")

sentence = "The quick brown fox jumps over the lazy dog."

# Tokenize the sentence
tokens = tokenizer.tokenize(sentence)

print(tokens)

# Get the input IDs
input_ids = tokenizer.encode(sentence, add_special_tokens=True)

print("nInput IDs:", input_ids)
```

它会打印以下内容：

```py
['The', 'Ġquick', 'Ġbrown', 'Ġfox', 'Ġjumps', 'Ġover', 'Ġthe', 'Ġlazy', 'Ġdog', '.']

Input IDs: [0, 133, 2119, 6219, 23602, 13855, 81, 5, 22414, 2335, 4, 2]
```

注意序列有 12 个标记。我们将其传递到嵌入层：

```py
input_tensor = torch.tensor(input_ids).reshape((1,-1))
emb(input_ids=input_tensor)
```

```py
tensor([[[-0.7226, -2.3475, -0.5119,  ..., -1.3224, -0.0000, -0.9497],
         [-0.4094,  0.7778,  1.8330,  ...,  0.1183, -0.3897, -1.8805],
         [-0.7342, -1.6158,  0.2465,  ..., -0.0000, -1.4895, -0.8259],
         ...,
         [-0.2884, -3.0506,  0.6108,  ...,  0.8692,  0.9901,  0.6638],
         [ 0.6423, -2.1128,  1.2056,  ...,  0.2799,  0.5368, -1.0147],
         [-0.4305, -0.4462, -1.2317,  ...,  0.4016,  1.8494, -0.2363]]],
       grad_fn=<MulBackward0>)
```

输出张量是标记嵌入和从相应的嵌入矩阵检索到的位置嵌入的和。

## 3. 相对位置嵌入

相对位置嵌入关注序列中标记之间的距离关系，而不考虑标记的确切位置。

### 3.1 普通解释

考虑句子 *"我是一名学生"*. "我" 的确切位置是 1，"学生" 的确切位置是 4。这些都是标记的绝对位置。相对位置嵌入不考虑这些，它只考虑 "我" 与 "学生" 相距 3 个距离，与 "是" 相距 1 个距离。

相对位置嵌入在处理较长的序列时具有优势，并且能更好地泛化到训练期间未见过的序列长度。我们很快就会看到。

一些使用相对位置嵌入的显著模型包括 Transformer-XL [1]、T5（文本到文本迁移变换器）[2]、DeBERTa（解码增强的 BERT 与解耦注意力）[3] 以及带有相对位置嵌入的 BERT [4]。您可以随意阅读这些论文中的任何一篇，以了解它们是如何实现相对位置嵌入的。

### 3.2 技术说明

首先，与添加位置嵌入到标记嵌入的绝对位置嵌入不同，**相对位置嵌入创建表示标记之间相对距离的矩阵**。例如，如果标记 *i* 位于位置 2，而标记 *j* 位于位置 5，则相对位置是 *j−i=3*。

然后相对位置嵌入修改注意力分数，以包含关于相对位置的信息。正如您所知，在自注意力机制中，注意力分数是在成对的标记之间计算的。因此，相对位置嵌入根据相对位置或通过为每个可能的相对距离引入一个可学习的嵌入，向注意力分数中添加一个偏置项。

这种方法的常见实现是在注意力分数中添加一个相对位置偏置。如果 *A* 是注意力分数矩阵，则添加一个相对位置偏置矩阵 *B*：

![图片由作者提供](img/824322f5469b57296ef72ace354937dd.png)

图片由作者提供

在这里，*Qi* 和 *Kj* 分别是标记 *i* 和 *j* 的查询和键向量，_d*k* 是键向量的维度，而 *Bij* 是基于相对位置 *j−i* 的偏置项。

### 3.3 代码示例：Transformer-XL 实现

下面是一个简单的代码示例，说明如何在 PyTorch 中实现相对位置嵌入。这种实现接近 Transformer-XL 的实现。要查看他们的代码仓库，请参阅[这里](https://github.com/kimiyoung/transformer-xl)。

```py
import torch
import torch.nn as nn

class RelativePositionalEmbedding(nn.Module):
    def __init__(self, max_len, d_model):
        super(RelativePositionalEmbedding, self).__init__()
        self.max_len = max_len
        self.d_model = d_model
        self.relative_embeddings = nn.Embedding(2 * max_len - 1, d_model)

    def forward(self, seq_len):
        # Generate relative positions
        range_vec = torch.arange(seq_len)
        range_mat = range_vec[None, :] - range_vec[:, None]
        clipped_mat = torch.clamp(range_mat, -self.max_len + 1, self.max_len - 1)
        relative_positions = clipped_mat + self.max_len - 1
        return self.relative_embeddings(relative_positions)

class RelativeSelfAttention(nn.Module):
    def __init__(self, d_model, num_heads, max_len):
        super(RelativeSelfAttention, self).__init__()
        self.num_heads = num_heads
        self.d_k = d_model // num_heads
        self.query = nn.Linear(d_model, d_model)
        self.key = nn.Linear(d_model, d_model)
        self.value = nn.Linear(d_model, d_model)
        self.relative_pos_embedding = RelativePositionalEmbedding(max_len, d_model)
        self.softmax = nn.Softmax(dim=-1)

    def forward(self, x):
        batch_size, seq_len, d_model = x.size()
        Q = self.query(x).view(batch_size, seq_len, self.num_heads, self.d_k)
        K = self.key(x).view(batch_size, seq_len, self.num_heads, self.d_k)
        V = self.value(x).view(batch_size, seq_len, self.num_heads, self.d_k)

        # Compute standard attention scores
        scores = torch.einsum('bnqd,bnkd->bnqk', Q, K) / (self.d_k ** 0.5)

        # Get relative position embeddings
        rel_pos_embeddings = self.relative_pos_embedding(seq_len)
        rel_scores = torch.einsum('bnqd,rlkd->bnqk', Q, rel_pos_embeddings)

        # Add relative position scores
        scores += rel_scores
        attn_weights = self.softmax(scores)

        # Compute the final output
        output = torch.einsum('bnqk,bnvd->bnqd', attn_weights, V).contiguous()
        output = output.view(batch_size, seq_len, d_model)
        return output 
```

我们可以使用以下参数来调用它：

```py
seq_len = 10
d_model = 512
num_heads = 8
max_len = 20

x = torch.randn(32, seq_len, d_model)  # Batch of sequences
attention = RelativeSelfAttention(d_model, num_heads, max_len)
output = attention(x)
```

注意，`seq_len`（序列长度）指的是特定批次输入序列的实际长度。`seq_len` 对于每个批次都是不同的。

然而，`max_len`（最大长度）是一个预定义的值，表示模型将考虑的最大相对位置距离。此值决定了模型将学习的相对位置的范围。如果 `max_len` 设置为 20，则模型将为从 `-19` 到 `19` 的相对位置提供嵌入。

注意，这就是为什么 `self.relative_embeddings = nn.Embedding(2 * max_len - 1, d_model)` 被设置为这个大小，以便容纳由 `max_len` 定义的范围内所有可能的相对位置。

**现在，让我们解释一下代码：**

第一类模型如下创建一个大小为 `2 * max_len - 1` 的可学习嵌入矩阵。在正向函数中，对于给定的序列，它从 `relative_embeddings` 矩阵中检索相应的嵌入。

```py
class RelativePositionalEmbedding(nn.Module):
    def __init__(self, max_len, d_model):
        super(RelativePositionalEmbedding, self).__init__()
        self.max_len = max_len
        self.d_model = d_model
        self.relative_embeddings = nn.Embedding(2 * max_len - 1, d_model)

    def forward(self, seq_len):
        # Generate relative positions
        range_vec = torch.arange(seq_len)
        range_mat = range_vec[None, :] - range_vec[:, None]
        clipped_mat = torch.clamp(range_mat, -self.max_len + 1, self.max_len - 1)
        relative_positions = clipped_mat + self.max_len - 1
        return self.relative_embeddings(relative_positions)
```

第二类（即以下内容），接受一个序列（即 `x`）并计算查询、键和值矩阵。请注意，每个注意力头都有自己的 Q、K 和 V；这就是为什么所有这些矩阵的形状都是 `(batch_size, seq_len, self.num_heads, self.d_k)`。

```py
class RelativeSelfAttention(nn.Module):
    def __init__(self, d_model, num_heads, max_len):
        super(RelativeSelfAttention, self).__init__()
        self.num_heads = num_heads
        self.d_k = d_model // num_heads
        self.query = nn.Linear(d_model, d_model)
        self.key = nn.Linear(d_model, d_model)
        self.value = nn.Linear(d_model, d_model)
        self.relative_pos_embedding = RelativePositionalEmbedding(max_len, self.d_k)
        self.softmax = nn.Softmax(dim=-1)

    def forward(self, x):
        batch_size, seq_len, d_model = x.size()
        Q = self.query(x).view(batch_size, seq_len, self.num_heads, self.d_k).transpose(1, 2)
        K = self.key(x).view(batch_size, seq_len, self.num_heads, self.d_k).transpose(1, 2)
        V = self.value(x).view(batch_size, seq_len, self.num_heads, self.d_k).transpose(1, 2)

        # Compute standard attention scores
        scores = torch.einsum('bhqd,bhkd->bhqk', Q, K) / (self.d_k ** 0.5)

        # Get relative position embeddings
        rel_pos_embeddings = self.relative_pos_embedding(seq_len)  # (seq_len, seq_len, d_k)
        rel_pos_embeddings = rel_pos_embeddings.transpose(0, 2).transpose(1, 2)  # (d_k, seq_len, seq_len)
        rel_scores = torch.einsum('bhqd,dqk->bhqk', Q, rel_pos_embeddings)

        # Add relative position scores
        scores += rel_scores
        attn_weights = self.softmax(scores)

        # Compute the final output
        output = torch.einsum('bhqk,bhvd->bhqd', attn_weights, V).contiguous()
        output = output.transpose(1, 2).reshape(batch_size, seq_len, d_model)
        return output 
```

这行代码 `scores = torch.einsum('bhqd,bhkd->bhqk', Q, K) / (self.d_k ** 0.5)` 是一种强大的简写方式，用于简洁地指定复杂的张量操作。在此上下文中，它用于计算查询向量和键向量之间的点积。方程 `'bhqd,bhkd->bhqk'` 可以解释如下：

+   `b`: 批处理大小。

+   `h`: 注意力头数。

+   `q`: 查询序列长度。

+   `k`: 键序列长度（通常与查询序列长度在自注意力中相同）。

+   `d`: 每个头的深度（即 `self.d_k`）。

`einsum` 符号 `'bhqd,bhkd->bhqk'` 指定计算`Q`和`K`的最后一个维度的点积，同时保留其他维度。

下一个代码行，`rel_pos_embeddings = self.relative_pos_embedding(seq_len)` 获取序列中所有现有相对距离的相对位置嵌入；这就是为什么它的形状是 `(seq_len, seq_len, d_k)`。然后我们将其转置以改变形状为 `(d_k, seq_len, seq_len)`。下一行 `rel_scores = torch.einsum('bhqd,dqk->bhqk', Q, rel_pos_embeddings)` 计算相对位置嵌入对自注意力机制中注意力分数的贡献。*这就是我们之前看到的方程中的相对位置偏置矩阵 B。*

最后，我们将矩阵 B 添加到原始注意力分数中：

```py
# Add relative position scores
scores += rel_scores
attn_weights = self.softmax(scores)
```

然后乘以值矩阵 *V* 以获得输出：

```py
# Compute the final output
output = torch.einsum('bhqk,bhvd->bhqd', attn_weights, V).contiguous()
output = output.transpose(1, 2).reshape(batch_size, seq_len, d_model)
return output
```

## 4. 旋转位置嵌入

旋转位置嵌入，通常称为 RoPE（旋转位置嵌入），是一种巧妙的方法，结合了绝对和相对嵌入的一些优点。这种方法在 Roformer 论文[6]中提出。

### 4.1 普通解释：

RoPE 背后的关键思想是通过在高维空间中旋转词向量来编码位置信息。旋转量取决于单词或标记在序列中的位置。

> 这种旋转有一个整洁的数学属性：任何两个单词之间的相对位置可以通过一个单词的向量相对于另一个单词旋转了多少来轻松计算。因此，虽然每个单词根据其绝对位置获得独特的旋转，但模型也可以轻松地确定相对位置。

RoPE 有几个优点：它比绝对位置嵌入更有效地处理更长的序列。它自然地结合了绝对和相对位置信息。并且，如我们稍后所见，它计算效率高且易于实现。

### 4.2 技术解释：

给定一个标记嵌入和该标记的位置，绝对位置嵌入计算一个位置嵌入并将其添加到标记嵌入中：

![作者图片](img/0f61e8208094d96d4990044201064918.png)

作者图片

然而，在旋转位置嵌入中，给定一个标记嵌入及其位置，它产生了一个新的嵌入，其中包含位置信息：

![图片由作者](img/4a5512c3949bfc3e8f04c89964a83b5a.png)

图片由作者提供

让我们看看这是如何计算的。简而言之（我们很快会展开讨论）：

> 给定一个标记，RoPE 根据其在序列中的位置对其相应的键和查询向量应用旋转。这种旋转是通过将向量与 *旋转矩阵* 相乘来实现的。然后，旋转后的键和查询向量被用来以通常的方式计算注意力分数（点积后跟 softmax），并且变压器中的其余计算如常进行。

让我们看看旋转矩阵是什么，以及它是如何应用于查询和键向量的。

**旋转矩阵**：二维空间中的旋转矩阵（最简单的情况）如下，其中 θ 是任意角度：

![带有角度 θ 的旋转矩阵 - 图片由作者](img/dd2c43cdac91bb4bba0fbb5310a3ba00.png)

带有角度 θ 的旋转矩阵 – 图片由作者提供

如果你将上述矩阵与二维空间中的向量相乘，那么它只会改变向量的角度，并保持向量的长度不变。你同意吗？

![旋转矩阵和向量 x 的乘积 - 图片由作者](img/d12abc0229f3216486a4dc129817d16c.png)

旋转矩阵和向量 x 的乘积 – 图片由作者提供

我们可以看到旋转向量的范数与原始向量相同。让我们来做数学运算：

![旋转矩阵保持向量范数 - 图片由作者](img/3180310395ff7d20e5cb591116276ad4.png)

旋转矩阵保持向量范数 – 图片由作者提供

**现在，它是如何应用于键和查询向量的？**

注意到查询向量是查询矩阵和标记嵌入的乘积，即：

![查询向量 - 图片由作者](img/fd4fcb4b1eeb35b5738ca08831fe7170.png)

查询向量 – 图片由作者提供

现在如果我们将其应用于旋转矩阵，我们就是在旋转查询向量。

![旋转矩阵和查询向量的乘积 - 图片由作者](img/c1fce2be3eb54fd4788ebe52cc95e2d3.png)

旋转矩阵和查询向量的乘积 – 图片由作者提供

**但是，它究竟是如何包含位置信息的呢？**

伟大的问题。在上述所有数学中，我们都假设标记 *x* 发生在位置 1！如果它发生在任意位置 *m*，那么旋转矩阵将包含 *m*：

![图片由作者](img/8d43296f65025a63fdf715759e8e1469.png)

图片由作者提供

### 4.3 相对性的数学证明

现在，**让我们证明旋转位置嵌入（RoPE）是相对的**。为了做到这一点，我们需要证明两个标记之间的注意力分数只取决于它们的相对位置，而不是绝对位置。

1.让我们定义 ROPE 操作如下：

![ROPE 函数定义 - 图片由作者](img/fb267e700f877d28dad9e8c81a50a2a2.png)

ROPE 函数定义 – 图片由作者提供

2.考虑位于位置 `m` 和 `n` 的两个标记：

![作者图片](img/0b5ad5535a05faf758bc3203833f75e8.png)

作者图片

3.我们计算注意力分数为它们的点积：

![注意力分数 - 作者图片](img/661a5a8428d0b92c4705db75777954bf.png)

注意力分数 – 作者图片

让我们将其展开如下：

![注意力分数 - 作者图片](img/ce37f504c3e0ce436f1c7fc21c89c12b.png)

注意力分数 – 作者图片

1.  旋转矩阵具有以下美好的性质：

![旋转矩阵的性质 - 作者图片](img/f3d68810289fe7ef3adeefd2f7967ef3.png)

旋转矩阵的性质 – 作者图片

1.  因此，注意力分数变为以下：

![注意力分数 - 作者图片](img/74574eaf31a9c4414ff49f04ab767c8b.png)

注意力分数 – 作者图片

如你所见，分数是相对位置的函数，即位置 `m` 和 `n` 之间的位置差。

### 4.4 高维度的旋转矩阵

更多的时候，模型的嵌入维度不是 2。它通常比 2 大得多。那么旋转矩阵会如何变化？Roformer 论文[6]中的作者提出了以下组合：

![d 维度的旋转矩阵 - 作者图片](img/b41d3ab78adc11f8bc32366d14a1d1cb.png)

d 维度的旋转矩阵 – 作者图片

也就是说，对于位置 *m* 和嵌入维度 *d*，旋转矩阵由 *d/2* 个 2x2 的旋转矩阵组成。额外的好处是，由于这种构造是稀疏的，作者[6]推荐了一种计算其与标记嵌入向量 *x* 的乘积的计算效率高的方法。

![旋转矩阵乘以向量 x 的有效计算 - 作者图片](img/29279bc86eefc386e7f83ad617eac80c.png)

旋转矩阵乘以向量 x 的有效计算 – 作者图片

### 4.5 代码片段：Roformer 实现

旋转位置嵌入（RoPE）的代码实现相当全面。对于详细概述，请参阅完整的代码仓库[这里](https://github.com/huggingface/transformers/blob/main/src/transformers/models/roformer/modeling_roformer.py#L308)，但我想要强调计算 RoPE 的核心功能，该功能封装在以下方法中：

```py
def apply_rotary_position_embeddings(sinusoidal_pos, query_layer, key_layer, value_layer=None):
    # https://kexue.fm/archives/8265
    # sin [batch_size, num_heads, sequence_length, embed_size_per_head//2]
    # cos [batch_size, num_heads, sequence_length, embed_size_per_head//2]
    sin, cos = sinusoidal_pos.chunk(2, dim=-1)
    # sin [θ0,θ1,θ2......θd/2-1] -> sin_pos [θ0,θ0,θ1,θ1,θ2,θ2......θd/2-1,θd/2-1]
    sin_pos = torch.stack([sin, sin], dim=-1).reshape_as(sinusoidal_pos)
    # cos [θ0,θ1,θ2......θd/2-1] -> cos_pos [θ0,θ0,θ1,θ1,θ2,θ2......θd/2-1,θd/2-1]
    cos_pos = torch.stack([cos, cos], dim=-1).reshape_as(sinusoidal_pos)
    # rotate_half_query_layer [-q1,q0,-q3,q2......,-qd-1,qd-2]
    rotate_half_query_layer = torch.stack([-query_layer[..., 1::2], query_layer[..., ::2]], dim=-1).reshape_as(
        query_layer
    )
    query_layer = query_layer * cos_pos + rotate_half_query_layer * sin_pos
    # rotate_half_key_layer [-k1,k0,-k3,k2......,-kd-1,kd-2]
    rotate_half_key_layer = torch.stack([-key_layer[..., 1::2], key_layer[..., ::2]], dim=-1).reshape_as(key_layer)
    key_layer = key_layer * cos_pos + rotate_half_key_layer * sin_pos
    if value_layer is not None:
        # rotate_half_value_layer [-v1,v0,-v3,v2......,-vd-1,vd-2]
        rotate_half_value_layer = torch.stack([-value_layer[..., 1::2], value_layer[..., ::2]], dim=-1).reshape_as(
            value_layer
        )
        value_layer = value_layer * cos_pos + rotate_half_value_layer * sin_pos
        return query_layer, key_layer, value_layer
    return query_layer, key_layer
```

注意这一行 `query_layer = query_layer * cos_pos + rotate_half_query_layer * sin_pos` 是根据前文提到的有效计算方法进行计算的。

## 结论：

在这篇文章中，我们回顾了三种主要类型的位置嵌入：绝对位置嵌入、相对位置嵌入和旋转位置嵌入。绝对位置嵌入提供了一种直接编码位置信息的方法，并有两种方法：学习法和固定法。相对位置嵌入专注于标记之间的相对距离。这种方法在 Transformer-XL 和 DeBERTa 等模型中使用。最后，创新的旋转位置嵌入（RoPE）结合了绝对位置嵌入和相对位置嵌入的优点，为编码位置信息提供了一种更高效和可扩展的解决方案。

* * *

感谢阅读。

如果您有任何问题或建议，请随时联系我：邮箱：[[email protected]](/cdn-cgi/l/email-protection) 领英：[`www.linkedin.com/in/minaghashami/`](https://www.linkedin.com/in/minaghashami/)

* * *

## 参考文献：

1.  [《Transformer-XL: Attentive Language Models Beyond a Fixed-Length Context》由戴志航等著](https://arxiv.org/abs/1901.02860)

1.  [《Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer》由 Colin Raffel 等著](https://arxiv.org/abs/1910.10683)

1.  [《DeBERTa: Decoding-enhanced BERT with Disentangled Attention》由彭程等著](https://arxiv.org/abs/2006.03654)

1.  [《Enhancing Pre-trained Language Representations with Rich Supervision》由方晓宇等著](https://aclanthology.org/P19-1226/)

1.  [《Attention Is All You Need》由 Ashish Vaswani 等著](https://arxiv.org/abs/1706.03762)

1.  [Roformer: Enhanced Transformer With Rotary Position Embedding](https://arxiv.org/pdf/2104.09864)
