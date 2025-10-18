# 论文解读：Attention Is All You Need

> 原文：[`towardsdatascience.com/paper-walkthrough-attention-is-all-you-need-80399cdc59e1`](https://towardsdatascience.com/paper-walkthrough-attention-is-all-you-need-80399cdc59e1)

## 简介

正如标题所暗示的，在这篇文章中，我将使用 PyTorch 从头开始实现 Transformer 架构——是的，字面上从零开始。在我们深入之前，让我简要概述一下架构。Transformer 最初由 Vaswani 等人于 2017 年发表在题为"*Attention Is All You Need*"的论文中介绍[1]。这个神经网络模型旨在执行*seq2seq*（序列到序列）任务，它接受一个序列作为输入，并期望返回另一个序列作为输出，例如机器翻译和问答。

在 Transformer 被引入之前，我们通常使用基于 RNN 的模型，如 LSTM 或 GRU 来完成*seq2seq*任务。这些模型确实能够捕捉上下文，但它们是以顺序方式进行捕捉的。这种方法使得捕捉长距离依赖变得困难，尤其是在重要的上下文非常远离当前时间步的情况下。相比之下，Transformer 可以自由地关注它认为重要的序列的任何部分，而不会受到顺序处理的限制。

### Transformer 组件

下面图 1 展示了主要的 Transformer 架构。一开始可能会觉得有点吓人，但别担心——我将尽可能完整地解释整个实现。

![图 1. Transformer 架构[1].](../Images/6ae269b1bffbb8e8b994b1dbed4405d1.png)

图 1. Transformer 架构[1]。

你可以从图中看到，Transformer 由许多组件组成。左侧的大块被称为***编码器***，而右侧的被称为***解码器***。例如，在机器翻译的情况下，编码器负责捕捉原始句子的模式，而解码器则用于生成相应的翻译。

Transformer 能够自由关注特定单词的能力归因于存在***多头注意力***块，它通过比较序列中每个单词与序列中其他每个单词来工作。需要注意的是，尽管三个多头注意力块（用橙色突出显示）具有类似的目的，但它们并不完全相同。尽管如此，尽管注意力机制捕捉了单词之间的关系，但它并没有考虑到单词的顺序本身，这在 NLP 中实际上是非常关键的。因此，为了保留序列信息，我们采用所谓的***位置编码***。

我认为网络剩余的部分相当直接：***Add & Norm*** 块（用黄色标出）基本上是一个加法操作后跟归一化操作，***Feed Forward***（蓝色）只是一个线性层，***Input & Output Embedding***（红色）用于将输入单词转换为向量，解码器之后的 ***Linear*** 块（紫色）是另一个标准线性层，而 ***Softmax***（绿色）是负责在词汇表上生成概率分布以预测下一个单词的层。

* * *

## 导入和配置

现在，让我们开始实际编码，导入所需的模块：用于基本功能的基 `torch` 模块，用于初始化神经网络层的 `nn` 子模块，以及来自 `torchinfo` 的 `summary()` 函数，我将使用它来显示整个深度学习模型的详细信息。

```py
# Codeblock 1
import torch
import torch.nn as nn
from torchinfo import summary
```

之后，我将初始化 Transformer 模型的参数。第一个参数是 `SEQ_LENGTH`，其值设置为 200（在下面的代码块 2 中用 `#(1)` 标记）。这主要是因为我们希望模型能够捕捉到恰好 200 个标记的序列。如果序列更长，它将被截断。同时，如果它少于 200 个标记，将应用填充。顺便说一下，术语 *token* 本身并不一定对应一个单词，因为每个单词实际上可以被分解成几个标记。然而，我们在这里不会讨论这些预处理细节，因为本文的主要目标是实现架构设计。在这种情况下，我们假设序列已经过预处理，并准备好输入到网络中。后续的参数是 `VOCAB_SIZE_SRC`（`#(2)`）和 `VOCAB_SIZE_DST`（`#(3)`），其中前者表示在原始序列中可能出现的唯一标记的数量，而后者是对翻译序列的相同描述。值得注意的是，这些参数的数值是任意选择的。在实际应用中，序列长度可以从几百到几千个标记不等，而词汇量的大小通常从几万到几十万个标记。

```py
# Codeblock 2
SEQ_LENGTH     = 200    #(1)
VOCAB_SIZE_SRC = 100    #(2)
VOCAB_SIZE_DST = 120    #(3)

BATCH_SIZE = 1     #(4)
D_MODEL    = 512   #(5)
NUM_HEADS  = 8     #(6)
HEAD_DIM   = D_MODEL//NUM_HEADS    # 512 // 8 = 64    #(7)
HIDDEN_DIM = 2048  #(8)
N          = 6     #(9)
DROP_PROB  = 0.1   #(10)
```

仍然使用 Codeblock 2，这里我将 `BATCH_SIZE` 设置为 1 (`#(4)`)。实际上，你可以为批处理大小使用任何数字，因为它根本不影响模型架构。另一方面，`D_MODEL` 和 `NUM_HEADS` 参数则不能随意选择，因为 `D_MODEL` (`#(5)`) 必须能被 `NUM_HEADS` (`#(6)`) 整除。`D_MODEL` 本身对应于模型维度，实际上也等同于**嵌入维度**。这个概念意味着每个单独的标记都将被表示为一个大小为 512 的向量。同时，`NUM_HEADS=8` 意味着在 Multihead Attention 层内将有 8 个头。稍后，每个标记的 512 个特征将被均匀地分配到这 8 个注意力头中，因此每个头将负责处理 64 个特征（`HEAD_DIM`），如行 `#(7)` 所标记。`HIDDEN_DIM` 参数，其值设置为 2048 (`#(8)`)，表示 Feed Forward 块内部隐藏层的神经元数量。接下来，如果你回到图 1，你会注意到编码器和解码器旁边有一个符号 *N×*，这实际上意味着我们可以将它们堆叠 *N* 次。在这种情况下，我们将其设置为 6，如行 `#(9)` 所标记。最后，我们还可以通过 `DROP_PROB` 参数（`#(10)`）来控制 dropout 层的比率。

事实上，我上面设置的所有参数值都是从下图中展示的 Transformer 模型的**基础**配置中取出的。

![图 2. 我们将要实现的 Transformer 配置（用绿色突出显示）[1]。](../Images/a8df085a7e1cad5876ef8ad84a9961aa.png)

图 2. 我们将要实现的 Transformer 配置（用绿色突出显示）[1]。

* * *

## 输入与输出嵌入

由于所有参数都已初始化，我们将跳转到第一个组件：输入和输出嵌入。这两个的目的基本上是相同的，即把序列中的每个标记转换为其对应的 512 (`D_MODEL`)-维向量表示。它们的不同之处在于，输入嵌入处理原始句子中的标记，而输出嵌入则对翻译句子做同样的处理。下面的 Codeblock 3 展示了我是如何实现它们的。

```py
# Codeblock 3
class InputEmbedding(nn.Module):
    def __init__(self):
        super().__init__()
        self.embedding = nn.Embedding(num_embeddings=VOCAB_SIZE_SRC,  #(1) 
                                      embedding_dim=D_MODEL)

    def forward(self, x):
        print(f"originalt: {x.shape}")

        x = self.embedding(x)  #(2)
        print(f"after embeddingt: {x.shape}")

        return x

class OutputEmbedding(nn.Module):
    def __init__(self):
        super().__init__()
        self.embedding = nn.Embedding(num_embeddings=VOCAB_SIZE_DST,  #(3)
                                      embedding_dim=D_MODEL)

    def forward(self, x):
        print(f"originalt: {x.shape}")

        x = self.embedding(x)  #(4)
        print(f"after embeddingt: {x.shape}")

        return x
```

上面的`InputEmbedding()`和`OutputEmbedding()`类看起来是相同的。然而，如果你仔细观察两个类中的`nn.Embedding()`层（在标记为`#(1)`和`#(3)`的行），你会看到在`InputEmbedding()`中我将`num_embeddings`参数设置为`VOCAB_SIZE_SRC`（100），而在`OutputEmbedding()`中我们将其设置为`VOCAB_SIZE_DST`（120）。这种方法使我们能够处理具有不同词汇量的两种语言，在这种情况下，我们假设源语言和目标语言的唯一标记数分别为 100 和 120。接下来，两个类的`forward()`方法是完全相同的，它通过接受一个标记序列并返回由`self.embedding()`层产生的结果（`#(2)`和`#(4)`）来工作。在这里，我也打印出处理前后的张量维度，以便你更好地理解张量是如何实际处理的。

为了检查我们的代码是否正常工作，我们可以通过将一个虚拟张量通过网络来测试它。在下面的代码块 4 中，我们首先初始化`InputEmbedding()`层（`#(1)`），然后是一个单维数组的一批数组（`#(2)`）。这个数组是通过`torch.randint()`生成的，我配置它产生一个从 0 到`VOCAB_SIZE_SRC`（100）的随机整数序列，长度为`SEQ_LENGTH`（200）。之后，我们只需将`x_src`张量通过`input_embedding`层传递（`#(3)`）。

```py
# Codeblock 4
input_embedding = InputEmbedding()  #(1)

x_src = torch.randint(0, VOCAB_SIZE_SRC, (BATCH_SIZE, SEQ_LENGTH))  #(2)
x_src = input_embedding(x_src)  #(3)
```

你可以在输出中看到，最初长度为 200 的序列现在变成了 200×512。这表明我们的`InputEmbedding()`类成功地将 200 个标记的序列转换成了每个具有 512 维度的 200 个向量序列。

```py
# Codeblock 4 output
original        : torch.Size([1, 200])
after embedding : torch.Size([1, 200, 512])
```

我们也可以以与代码块 5 中所示完全相同的方式测试我们的`OutputEmbedding()`类。

```py
# Codeblock 5
output_embedding = OutputEmbedding()

x_dst = torch.randint(0, VOCAB_SIZE_DST, (BATCH_SIZE, SEQ_LENGTH))
x_dst = output_embedding(x_dst)
```

```py
# Codeblock 5 output
original        : torch.Size([1, 200])
after embedding : torch.Size([1, 200, 512])
```

除了输出嵌入层之外，你还可以在图 1 中看到它接受***右移输出***作为其输入。这基本上意味着原始句子中的当前标记对应于翻译句子中的下一个标记（即后续时间步的标记）。这种右移是必须进行的，因为翻译句子中的第一个位置是为所谓的*起始标记*保留的，它向网络发出信号，表明它是生成句子的开始。然而——正如我之前提到的，我们不会深入这种预处理步骤。在这里，我们假设代码块 5 中通过`output_embedding`层传递的`x_dst`张量已经包含了*起始标记*。请参见下面的图 3 以更好地理解这个概念。在这个例子中，左边的序列是一个英文句子，右边的序列是对应的右移输出序列在印度尼西亚语中。

![图 3. 右移输出序列的示意图 [2]。](../Images/5f89572b42c16aa8863618921d449ca3.png)

图 3. 右移输出序列的示意图 [2]。

* * *

## 位置编码

由于原始令牌序列已经通过输入和输出嵌入层进行处理，我们将向其中注入位置编码。架构中的 *加号* 符号表示操作是通过在位置编码值和输入和输出嵌入产生的张量之间执行逐元素加法来完成的。请参见下面图 4 中放大的 Transformer 模型。

![图 4. 位置编码通过逐元素加法注入到输入和输出嵌入中 [1].](../Images/0e23f2a05acb0fe10b11ee7e691d0f95.png)

图 4. 位置编码通过逐元素加法注入到输入和输出嵌入中 [1]。

根据原始论文，位置编码由以下方程定义，其中 *pos* 是序列轴上的当前位置，*i* 是 512 维 (`D_MODEL`) 令牌向量中元素的索引。

![图 5. 创建位置编码的方程 [1].](../Images/c058dbf65fc10b3b514a7c0dd9570080.png)

图 5. 创建位置编码的方程 [1]。

这个方程乍一看可能有些吓人，但实际的想法实际上非常简单。对于每个嵌入维度（`D_MODEL` 维向量），我们创建一个从 -1 到 1 的数字序列，沿着序列轴遵循正弦和余弦波模式。这个示意图在下面的图 6 中展示。

![图 6. 位置编码示意图 [2].](../Images/a109c20516823626cccd2d3fd2c97eb3.png)

图 6. 位置编码示意图 [2]。

橙色线条表示正弦波，绿色线条表示余弦波。位于特定嵌入维度中令牌处的波值将被取出，并与相应的嵌入张量值相加。此外，请注意，偶数嵌入维度（0、2、4、……）以及奇数嵌入维度（1、3、5、……）交替使用正弦和余弦模式，随着从左到右穿过嵌入维度，频率逐渐降低。通过做所有这些事情，我们允许模型保留有关所有令牌位置的信息。

这个概念的实现是在 `PositionalEncoding()` 类中完成的，您可以在代码块 6 中看到。

```py
# Codeblock 6
class PositionalEncoding(nn.Module):

    def forward(self):
        pos = torch.arange(SEQ_LENGTH).reshape(SEQ_LENGTH, 1)  #(1)
        print(f"postt: {pos.shape}")

        i = torch.arange(0, D_MODEL, 2)  #(2)
        denominator = torch.pow(10000, i/D_MODEL)  #(3)
        print(f"denominatort: {denominator.shape}")

        even_pos_embed = torch.sin(pos/denominator)  #(4)
        odd_pos_embed  = torch.cos(pos/denominator)  #(5)
        print(f"even_pos_embedt: {even_pos_embed.shape}")

        stacked = torch.stack([even_pos_embed, odd_pos_embed], dim=2)  #(6)
        print(f"stackedtt: {stacked.shape}")

        pos_embed = torch.flatten(stacked, start_dim=1, end_dim=2)  #(7)
        print(f"pos_embedt: {pos_embed.shape}")

        return pos_embed
```

上述代码可能看起来有些不寻常，因为我直接使用了 `forward()` 方法——省略了通常在处理 Python 类时包含的 `__init__()` 方法。这主要是因为在初始化 `PositionalEncoding()` 对象时不需要实例化任何神经网络层。要使用的配置参数本身被定义为全局变量（即 `SEQ_LENGTH` 和 `D_MODEL`），因此可以直接在 `forward()` 方法中使用。

前向传递中完成的所有过程都封装了图 5 中所示的方程。我在第`#(1)`行创建的`pos`变量与方程中的内容相对应，它本质上是一个从 0 到`SEQ_LENGTH`（200）的数字序列。我希望这些数字沿着嵌入张量的`SEQ_LENGTH`轴展开，因此我使用`reshape()`方法添加了一个新的轴。接下来，在第`#(2)`行，我将`i`数组初始化为从 0 到`D_MODEL`（512）的值，步长为 2。因此，将只生成 256 个数字。我这样做的原因是因为在后续步骤中，我想使用`i`数组两次：一次用于偶数嵌入维度，另一次用于奇数嵌入维度。然而，`i`数组本身不会直接用于这两个维度，相反，我们将使用它来计算方程中的整个分母（`#(3)`），然后再用于创建正弦（`#(4)`）和余弦波（`#(5)`）。到目前为止，我们已经有两个位置嵌入张量：`even_pos_embed`和`odd_pos_embed`。接下来我们要做的是将它们组合起来，使得结果张量具有如图 6 所示交替的正弦和余弦模式。这可以通过我在第`#(6)`行和`#(7)`行执行的小技巧来实现。

接下来，我们将运行以下代码来测试我们的`PositionalEncoding()`类是否正常工作。

```py
# Codeblock 7
positional_encoding = PositionalEncoding()

positional_embedding = positional_encoding()
```

```py
# Codeblock 7 output
pos            : torch.Size([200, 1])
denominator    : torch.Size([256])
even_pos_embed : torch.Size([200, 256])    #(1)
odd_pos_embed  : torch.Size([200, 256])    #(2)
stacked        : torch.Size([200, 256, 2])
pos_embed      : torch.Size([200, 512])    #(3)
```

在这里，我打印出`forward()`函数中的每一个步骤，以便你可以看到实际上在底层发生了什么。这个过程的主要思想是，一旦你得到了`even_pos_embed`（`#(1)`）和`odd_pos_embed`（`#(2)`）张量，接下来你需要做的是将它们合并，使得结果维度变为 200×512，正如代码块 7 输出中的第`#(3)`行所示。这个维度正好与我们在上一节中讨论的嵌入张量的大小相匹配（`SEQ_LENGTH`×`D_MODEL`），允许执行逐元素相加。

* * *

## 注意力机制

图 1 中用橙色突出显示的三个多头注意力块具有相同的基本概念，因此它们都具有相同的结构。以下图示显示了单个多头注意力块内部组件的形状。

![图 7. 多头注意力块内部的组件[1].](../Images/1f2fb9451cc3466154a72c0537c2c55c.png)

图 7. 多头注意力块内部的组件[1]。

上图中的缩放点积注意力块（紫色）本身也包含几个其他组件，你可以在下面的插图中看到。

![图 8. 缩放点积注意力块[1].](../Images/63004171e666703db346cde46f333864.png)

图 8. 缩放点积注意力块[1]。

![图 9. 图 8 中操作的正式数学表达式[1].](../Images/520c0debce22ecceba7fbe7bf451feef.png)

图 9. 图 8 中操作的正式数学表达式[1]。

让我们现在逐一分解所有这些内容。

### 缩放点积注意力

我将首先从缩放点积注意力块开始。在代码块 8 中，在`Attention()`类中实现它。

```py
 # Codeblock 8
class Attention(nn.Module):

    def create_mask(self):  #(1)
        mask = torch.tril(torch.ones((SEQ_LENGTH, SEQ_LENGTH)))  #(2)
        mask[mask == 0] = -float('inf')
        mask[mask == 1] = 0
        return mask.clone().detach()

    def forward(self, q, k, v, look_ahead_mask=False):  #(3)
        print(f"qttt: {q.shape}")
        print(f"kttt: {k.shape}")
        print(f"vttt: {v.shape}")

        multiplied = torch.matmul(q, k.transpose(-1,-2))  #(4)
        print(f"multipliedtt: {multiplied.shape}")

        scaled = multiplied / torch.sqrt(torch.tensor(HEAD_DIM))  #(5)
        print(f"scaledttt: {scaled.shape}")

        if look_ahead_mask == True:  #(6)
            mask = self.create_mask()
            print(f"maskttt: {mask.shape}")
            scaled += mask  #(7)

        attn_output_weights = torch.softmax(scaled, dim=-1)  #(8)
        print(f"attn_output_weightst: {attn_output_weights.shape}")

        attn_output = torch.matmul(attn_output_weights, v)  #(9)
        print(f"attn_outputtt: {attn_output.shape}")

        return attn_output, attn_output_weights  #(10)
```

与上一节中的`PositionalEncoding()`类类似，这里我也省略了`__init__()`方法，因为没有要实现的神经网络层。如果你看一下图 8，你会看到这个块只包含标准的数学运算。

`Attention()`类最初通过捕获四个输入来工作：**查询**(`q`), **键**(`k`), **值**(`v`)，以及一个布尔参数`look_ahead_mask`，正如行`#(3)`中所写的。**查询**、**键**和**值**基本上是三个具有相同形状的不同张量。在这种情况下，它们的维度都是 200×64，其中 200 是序列长度，64 是头维度。记住，`HEAD_DIM`的 64 这个值是通过将`D_MODEL`（512）除以`NUM_HEADS`（8）得到的。基于这个概念，现在你知道这里实现的`Attention()`类基本上包含了每个 8 个注意力头中进行的操作。

在缩放点积注意力块内部首先进行的处理过程是**查询**和**键**之间的矩阵乘法 (`#(4)`). 记住，我们需要将**键**矩阵转置，使其维度变为 64×200，这样它就可以与维度为 200×64 的**查询**相乘。这种乘法背后的思想是计算每个标记与所有其他标记之间的关系。这种乘法操作的输出通常被称为**未归一化注意力分数**或**注意力对数**，其中这个张量内部元素的方差仍然很高。为了缩放这些值，我们将张量除以头维度的平方根（√64），从而得到**缩放注意力分数**(`#(5)`). 实际的**注意力权重**张量是在我们通过 softmax 函数(`#(8)`）处理后获得的。最后，这个**注意力权重**张量随后与**值**(`#(9)`）相乘。 —— 这里就是魔法发生的地方：最初只是一个 64 维标记向量序列的`v`张量，现在变成了具有上下文感知的。这本质上意味着每个标记向量现在都富含了关于标记之间关系的信息，从而更好地理解整个句子。最后，这个`forward()`方法将返回上下文感知的标记序列(`attn_output`)和注意力权重(`attn_output_weights`)，正如在行`#(10)`中所写的。

### 前瞻掩码

关于上面第 8 个代码块，我没有解释的一点是 `create_mask()` 函数（`#(1)`）。这个函数的目的是生成所谓的 ***前瞻掩码***，这样模型就不能关注后续的单词——因此得名 *前瞻*。这个掩码将后来在解码器的第一个多头注意力块（***掩码多头注意力***块，见图 1）中实现。前瞻掩码本身基本上是一个高度和宽度为 `SEQ_LENGTH`（200）的方阵，如第 `#(2)` 行所示。由于绘制 200×200 的矩阵不可行，这里我仅给出一个长度为 7 个标记的相同示意图。

![图 10\. 一个长度为 7 的句子的前瞻掩码的示意图 [2]。](../Images/f806c562cf56f59594a415d77dd1875c.png)

图 10\. 一个长度为 7 的句子的前瞻掩码的示意图 [2]。

如上图所示，前瞻掩码本质上是一个三角形矩阵，其中其下半部分填充了零，而上半部分填充了 *-inf*（负无穷大）。在此，你需要记住 softmax 函数的一个属性：一个非常小的值通过它会被映射到 0。基于这个事实，我们可以将这些 *-inf* 值视为一个掩码，它不会允许任何信息通过，因为它最终会导致权重矩阵对相应的标记的注意力为零。通过使用这个矩阵，我们实际上迫使一个标记只关注自身和前一个标记。例如，来自查询轴的标记 3 只能关注标记 3、2、1 和 0（来自键轴）。这种技术在训练阶段非常有效，可以确保解码器不会依赖于未来的标记，因为它们在推理阶段是不可用的（因为标记将一个接一个地生成）。

说到实现，`create_mask()` 函数只有在 `look_ahead_mask` 参数设置为 `True` 时（代码块 8 中的 `#(6)`）才会被调用。之后，生成的掩码通过逐元素相加（`#(7)`）应用于 *缩放注意力分数* 张量（`scaled`）。通过这个操作，`scaled` 张量中与 0 相加的任何数字将保持不变，而用 *-inf* 掩码的数字也将变成 *-inf*，导致经过 softmax 后的输出为 0。

和往常一样，为了检查我们的缩放点积注意力机制和掩码过程是否正常工作，我们可以运行以下代码块。

```py
# Codeblock 9
attention = Attention()

q = torch.randn(BATCH_SIZE, SEQ_LENGTH, HEAD_DIM)
k = torch.randn(BATCH_SIZE, SEQ_LENGTH, HEAD_DIM)
v = torch.randn(BATCH_SIZE, SEQ_LENGTH, HEAD_DIM)

attn_output, attn_output_weights = attention(q, k, v, look_ahead_mask=True)
```

```py
# Codeblock 9 output
q                    : torch.Size([1, 200, 64])
k                    : torch.Size([1, 200, 64])
v                    : torch.Size([1, 200, 64])
multiplied           : torch.Size([1, 200, 200])  #(1)
scaled               : torch.Size([1, 200, 200])
mask                 : torch.Size([200, 200])
attn_output_weights  : torch.Size([1, 200, 200])
attn_output          : torch.Size([1, 200, 64])   #(2)
```

在上面的代码块 9 输出中，我们可以看到 `q`（200×64）和转置的 `k`（64×200）之间的乘积产生了一个大小为 200×200 的张量（编号（1））。缩放操作、掩码应用以及使用 softmax 函数的处理不会改变这个维度。在我们在 `attn_output_weights`（200×200）和 `v`（200×64）之间执行矩阵乘法之后，张量最终变回原始的 `q`、`k` 和 `v` 大小（200×64），结果现在存储在 `attn_output` 变量中（编号（2））。

* * *

### 多头自注意力

我们刚才讨论的缩放点积注意力机制实际上是多头注意力层的核心。在本节中，我们将讨论如何在所谓的多头*自*注意力层中实现它。之所以命名为*自*，本质上是因为要输入的*查询*、*键*和*值*都来自同一序列。Transformer 架构中实现自注意力机制的两个注意力块可以在图 11 中看到。我们可以看到，进入两个块的三条箭头都来自同一来源。

![图 11. 编码器中的多头自注意力块（左侧）和解码器中的掩码多头自注意力块（右侧）[1]。](../Images/0ac115a1f800a1df398f1030a318e8b9.png)

图 11. 编码器中的多头自注意力块（左侧）和解码器中的掩码多头自注意力块（右侧）[1]。

通常来说，自注意力层的目的是从同一序列中捕捉上下文（词语之间的关系）。在机器翻译的情况下，编码器（左侧）中的自注意力块负责对原始语言的句子进行此操作，而解码器（右侧）中的自注意力块则用于目标语言的句子。之前我提到过，我们需要在解码器的第一个注意力块中实现*前瞻*掩码。这主要是因为在推理阶段，解码器将逐个返回单词。因此，在训练阶段，掩码将阻止模型关注后续的单词。相比之下，编码器在训练和推理阶段都一次性接受整个序列。因此，我们不应该在这里应用*前瞻*掩码，因为我们希望模型基于整个句子来捕捉上下文，而不仅仅是基于之前的和当前的标记。

请查看下面的代码块 10，以了解我是如何实现自注意力块的。记住，它实际上是基于图 7 中的图示创建的。

```py
# Codeblock 10
class SelfAttention(nn.Module):

    def __init__(self, look_ahead_mask=False):  #(1)
        super().__init__()
        self.look_ahead_mask = look_ahead_mask

        self.qkv_linear = nn.Linear(D_MODEL, 3*D_MODEL)  #(2)
        self.attention = Attention()  #(3)
        self.linear = nn.Linear(D_MODEL, D_MODEL)  #(4)
```

我希望上面的 `SelfAttention()` 类更加灵活，以便我们可以使用它时带或不带掩码。为此，我定义了 `look_ahead_mask` 参数，默认设置为 False (`#(1)`). 接下来，这个类中将包含两个线性层。第一个线性层将放置在缩放点积注意力操作之前 (`#(2)`), 第二个线性层则放置在之后 (`#(4)`). 注意，第一个线性层 (`self.qkv_linear`) 被设置为接受大小为 `D_MODEL` (512) 的输入张量，并返回一个大小是输入三倍的张量（3 × 512 = 1536）。这实际上意味着每个最初表示为 512 维向量的标记，现在变成了 1536 维。这个操作的背后的想法是我们希望在缩放点积注意力操作中为每个 `query`、`key` 和 `value` 分配 512 维向量 (`#(3)`). 同时，第二个线性层 (`self.linear`) 被配置为接受每个标记的维度为 512 (`D_MODEL`) 的标记序列，并返回大小完全相同的另一个序列。这个层将后来被用来结合所有注意力头的信息。

现在，让我们转向 `SelfAttention()` 类的 `forward()` 方法。下面是它的样子。

```py
# Codeblock 11
    def forward(self, x):
        print(f"originaltt: {x.shape}")

        x = self.qkv_linear(x)  #(1)
        print(f"after qkv_lineart: {x.shape}")

        x = x.reshape(BATCH_SIZE, SEQ_LENGTH, NUM_HEADS, 3*HEAD_DIM)  #(2)
        print(f"after reshapett: {x.shape}")

        x = x.permute(0, 2, 1, 3)  #(3)
        print(f"after permutett: {x.shape}")

        q, k, v = x.chunk(3, dim=-1)  #(4)
        print(f"qttt: {q.shape}")
        print(f"kttt: {k.shape}")
        print(f"vttt: {v.shape}")

        attn_output, attn_output_weights = self.attention(q, k, v, 
                                                          look_ahead_mask=self.look_ahead_mask) #(5)
        print(f"attn_outputtt: {attn_output.shape}")
        print(f"attn_output_weightst: {attn_output_weights.shape}")

        x = attn_output.permute(0, 2, 1, 3)  #(6)
        print(f"after permutett: {x.shape}")

        x = x.reshape(BATCH_SIZE, SEQ_LENGTH, NUM_HEADS*HEAD_DIM)  #(7)
        print(f"after reshapett: {x.shape}")

        x = self.linear(x)  #(8)
        print(f"after lineartt: {x.shape}")

        return x
```

在这里，我们可以看到输入张量 `x` 直接通过 `self.qkv_linear` 层 (`#(1)`). 结果张量随后被重塑为 `BATCH_SIZE` × `SEQ_LENGTH` × `NUM_HEADS` × `3*HEAD_DIM`，如第 `#(2)` 行所示。接下来，使用 `permute()` 方法交换 `SEQ_LENGTH` 和 `NUM_HEADS` 轴 (`#(3)`). 这样的重塑和置换过程实际上是一个技巧，可以将 1536 维的标记向量分配到 8 个注意力头中，允许它们并行处理，而无需将它们分离成不同的张量。接下来，我们使用 `chunk()` 方法将张量分成 3 部分，这将对应该 `q`、`k` 和 `v` (`#(4)`). 需要注意的是，分割将操作在最后一个（标记嵌入）维度上，而序列长度轴保持不变。

准备好 *查询*、*键* 和 *值* 后，我们现在可以将它们全部一起通过缩放点积注意力块 (`#(5)`)。尽管注意力机制返回两个张量，但在这种情况下，我们只会将 `attn_output` 带到下一个处理步骤，因为它实际上包含的是具有上下文意识的标记序列（回想一下，`attn_output_weights` 只是一个包含标记之间关系的矩阵）。下一步要做的是在最终将其重塑回原始维度之前，交换回 `HEAD_DIM` 和 `SEQ_LENGTH` 轴 (`#(6)`)。如果你仔细看看这一行，你会看到 `NUM_HEADS` 是直接乘以 `HEAD_DIM` 的。这个操作有效地将来自 8 个注意力头的嵌入扁平化为一个单一维度，这在概念上类似于将每个头的输出连接起来，如图 7 所示。最后，为了实际上结合这 8 个头的信 息，我们需要将张量通过我们之前讨论过的另一个线性层 (`#(8)`)。我们可以将这个线性层中进行的操作视为一种让注意力头相互交互的方法，这导致更好的上下文理解。

让我们通过运行下面的代码块来测试代码。顺便说一下，这里我重新运行了所有之前的代码块，将 `print()` 函数的注释去掉，因为我只想关注我们刚刚创建的 `SelfAttention()` 类的流程。

```py
# Codeblock 12
self_attention = SelfAttention()

x = torch.randn(BATCH_SIZE, SEQ_LENGTH, D_MODEL)
x = self_attention(x)
```

```py
# Codeblock 12 output
original            : torch.Size([1, 200, 512])      #(1)
after qkv_linear    : torch.Size([1, 200, 1536])     #(2)
after reshape       : torch.Size([1, 200, 8, 192])   #(3)
after permute       : torch.Size([1, 8, 200, 192])   #(4)
q                   : torch.Size([1, 8, 200, 64])    #(5)
k                   : torch.Size([1, 8, 200, 64])    #(6)
v                   : torch.Size([1, 8, 200, 64])    #(7)
attn_output         : torch.Size([1, 8, 200, 64])    #(8)
attn_output_weights : torch.Size([1, 8, 200, 200])
after permute       : torch.Size([1, 200, 8, 64])    #(9)
after reshape       : torch.Size([1, 200, 512])      #(10)
after linear        : torch.Size([1, 200, 512])      #(11)
```

根据上面的输出，我们可以看到我们的张量成功通过了所有层。输入张量最初的大小为 200×512 (`#(1)`), 由于第一个线性层 (`#(2)`）的扩展，变成了 200×1536。张量的最后一个维度随后被均匀分配到 8 个注意力头上，每个头处理 192 维的标记向量 (`#(3)`）。交换 8 个注意力头轴与 200 个序列长度轴所做的排列本质上只是一个允许 PyTorch 并行为每个头进行计算的方法 (`#(4)`）。接下来，在 `#(5)` 到 `#(7)` 行，你可以看到每个 `q`、`k` 和 `v` 张量的维度为每个头 200×64，这与我们对代码块 9 的讨论相匹配。经过 `Attention()` 层的处理后，我们得到了 `attn_output` 张量，然后对其进行排列 (`#(9)`) 和重塑 (`#(10)`) 到原始输入张量维度。— 重要的是要注意，排列和重塑操作需要按照这个确切顺序执行，因为我们最初通过重塑然后排列改变了其维度。技术上，你可以不进行排列就恢复到原始维度，但那会搞乱你的张量元素。所以，你真的需要记住这一点。— 最后一步要做的是将张量通过 `SelfAttention()` 块中的第二个线性层，这个线性层根本不会改变张量的维度 (`#(11)`).

* * *

### 多头交叉注意力

如果使用自注意力层来捕捉同一序列中所有标记之间的关系，交叉注意力层则捕捉两个不同序列中标记之间的关系，即翻译句子和原始句子之间的关系。通过这样做，模型可以为翻译语言中的每个标记获取原始语言中的上下文。您可以在解码器的第二个多头注意力层中找到这种机制。下面是它的实际样子。

![图 12. 解码器中的多头交叉注意力块 [1]。](../Images/a0aa09808ed803c45c5cdcac6e6a8585.png)

图 12. 解码器中的多头交叉注意力块 [1]。

您可以在上面的图 12 中看到，进入注意力层的箭头来自不同的来源。左侧和中间的箭头是来自编码器的 *key* 和 *value*，而右侧的箭头是解码器本身的 *query*。我们可以将这种机制视为解码器从编码器查询信息。此外，请记住，由于编码器一次接受并读取整个序列，因此我们不需要为此注意力块实现 *look-ahead* 遮蔽，以便即使在推理阶段也能访问原始序列的完整上下文。

交叉注意力层的实现与自注意力略有不同。正如您在下面的代码块 13 中可以看到的，需要实现三个线性层。第一个是 `self.kv_linear`，它负责将来自编码器的张量（`#(1)`）的标记嵌入维度加倍。正如您可能已经猜到的，得到的张量将被分成两部分，每部分代表 *key* 和 *value*。第二个线性层命名为 `self.q_linear`，其输出张量将作为 *query*（`#(2)`）。最后，`self.linear` 层的作用与自注意力中的相同，即在不改变其维度的情况下结合所有注意力头的信息（`#(3)`）。

```py
# Codeblock 13
class CrossAttention(nn.Module):

    def __init__(self):
        super().__init__()

        self.kv_linear = nn.Linear(D_MODEL, 2*D_MODEL)  #(1)
        self.q_linear = nn.Linear(D_MODEL, D_MODEL)  #(2)
        self.attention = Attention()
        self.linear = nn.Linear(D_MODEL, D_MODEL)  #(3)
```

`CrossAttention()` 类的 `forward()` 方法接受两个输入：`x_enc` 和 `x_dec`，如代码块 14 中的行 `#(1)` 所示，其中前者输入表示来自编码器的张量，而后者表示来自解码器的张量。

```py
# Codeblock 14
    def forward(self, x_enc, x_dec):  #(1)
        print(f"x_enc originaltt: {x_enc.shape}")
        print(f"x_dec originaltt: {x_dec.shape}")

        x_enc = self.kv_linear(x_enc)  #(2)
        print(f"nafter kv_lineartt: {x_enc.shape}")

        x_enc = x_enc.reshape(BATCH_SIZE, SEQ_LENGTH, NUM_HEADS, 2*HEAD_DIM)  #(3)
        print(f"after reshapett: {x_enc.shape}")

        x_enc = x_enc.permute(0, 2, 1, 3)  #(4)
        print(f"after permutett: {x_enc.shape}")

        k, v = x_enc.chunk(2, dim=-1)  #(5)
        print(f"kttt: {k.shape}")
        print(f"vttt: {v.shape}")

        x_dec = self.q_linear(x_dec)  #(6)
        print(f"nafter q_lineartt: {x_dec.shape}")

        x_dec = x_dec.reshape(BATCH_SIZE, SEQ_LENGTH, NUM_HEADS, HEAD_DIM)  #(7)
        print(f"after reshapett: {x_dec.shape}")

        q = x_dec.permute(0, 2, 1, 3)  #(8)
        print(f"after permute (q)t: {q.shape}")

        attn_output, attn_output_weights = self.attention(q, k, v) #(9)
        print(f"nattn_outputtt: {attn_output.shape}")
        print(f"attn_output_weightst: {attn_output_weights.shape}")

        x = attn_output.permute(0, 2, 1, 3)
        print(f"after permutett: {x.shape}")

        x = x.reshape(BATCH_SIZE, SEQ_LENGTH, NUM_HEADS*HEAD_DIM)
        print(f"after reshapett: {x.shape}")

        x = self.linear(x)
        print(f"after lineartt: {x.shape}")

        return x
```

`x_enc` 和 `x_dec` 张量分别使用与 Self-Attention 层中类似的步骤进行处理，即通过线性层处理、重塑和置换。请注意，对这些两个输入张量进行的处理本质上是一样的。例如，行`#(2)`等同于行`#(6)`，行`#(3)`对应于行`#(7)`，行`#(4)`与行`#(8)`相匹配。我们应用`chunk()`方法将`x_enc`张量分割成*键*和*值*（`#(5)`），而在`x_dec`的情况下，我们不需要这样做，因为它将直接作为*查询*张量。接下来，我们将`q`、`k`和`v`输入到缩放点积注意力层（`#(9)`）。这实际上是解码器查询编码器信息的地方。此外，请记住，在这里我们不应该传递*前瞻*掩码参数，因为我们希望保持注意力权重未掩码。接下来，我认为我不需要解释剩余的步骤，因为这些步骤与我们在上一节中讨论的多头 Self-Attention 机制中的步骤完全相同。

现在，让我们通过传递虚拟的`x_enc`和`x_dec`张量来测试我们的`CrossAttention()`类。请参阅代码块 15 和下面的输出以获取详细信息。

```py
# Codeblock 15
cross_attention = CrossAttention()

x_enc = torch.randn(BATCH_SIZE, SEQ_LENGTH, D_MODEL)
x_dec = torch.randn(BATCH_SIZE, SEQ_LENGTH, D_MODEL)

x = cross_attention(x_enc, x_dec)
```

```py
# Codeblock 15 output
x_enc original      : torch.Size([1, 200, 512])     #(1)
x_dec original      : torch.Size([1, 200, 512])     #(2)

after kv_linear     : torch.Size([1, 200, 1024])    #(3)
after reshape       : torch.Size([1, 200, 8, 128])
after permute       : torch.Size([1, 8, 200, 128])
k                   : torch.Size([1, 8, 200, 64])   #(4)
v                   : torch.Size([1, 8, 200, 64])   #(5)

after q_linear      : torch.Size([1, 200, 512])
after reshape       : torch.Size([1, 200, 8, 64])
after permute (q)   : torch.Size([1, 8, 200, 64])   #(6)

attn_output         : torch.Size([1, 8, 200, 64])   #(7)
attn_output_weights : torch.Size([1, 8, 200, 200])
after permute       : torch.Size([1, 200, 8, 64])
after reshape       : torch.Size([1, 200, 512])     #(8)
after linear        : torch.Size([1, 200, 512])     #(9)
```

初始时，`x_enc` 和 `x_dec` 张量具有完全相同的维度，如上述输出中的行`#(1)`和`#(2)`所示。经过`self.kv_linear`层的处理后，`x_enc`的嵌入维度从 512 扩展到 1024（`#(3)`）。这意味着每个标记现在由一个 1024 维的向量表示。然后，这个张量被重塑、置换并分割，从而成为`k`和`v`。此时，这两个张量的嵌入维度已经分割成 8 个注意力头，准备好作为缩放点积注意力层的输入（`#(4)`和`#(5)`）。我们也对`x_dec`应用了重塑和置换步骤，但我们省略了分割过程，因为整个张量将作为`q`（`#(6)`）使用。随着处理完成，现在`q`、`k`和`v`张量具有完全相同的维度，这与我们在`SelfAttention()`块中早期所拥有的维度相同。通过`self.attention`层的处理，我们得到`attn_output`张量（`#(7)`），它将被置换并重塑回初始张量维度（`#(8)`）。最后，经过`self.linear`层（`#(9)`）的处理后，我们的张量现在包含已经具有原始语言上下文信息的翻译语言。

* * *

## 前馈块

我们之前关于注意力机制的讨论相当激烈，尤其是对于那些之前从未听说过这个概念的人来说——嗯，至少对我来说，当我第一次尝试理解这个想法时是这样的。为了让我们的大脑得到一点休息，让我们将注意力转移到 Transformer 最简单的组件上：前馈块。

在 Transformer 架构中，你会找到两个相同的前馈块——一个在编码器中，另一个在解码器中。请看下面的图 13，看看它们的位置。通过实现这样的前馈块，网络的深度会增加，可学习的参数数量也会增加。这使得网络能够捕捉到数据中的更复杂模式，从而不依赖于仅由注意力块提取的信息。

![图 13. 编码器（左）和解码器（右）中的前馈块（以蓝色突出显示）[1]。](../Images/8d763b1367f0dae2f4a993fa48ee945e.png)

图 13. 编码器（左）和解码器（右）中的前馈块（以蓝色突出显示）[1]。

上面的两个前馈块各自由两个线性层堆叠而成，中间有一个 ReLU 激活函数和一个 dropout 层。这种结构的实现非常简单，就像我在下面的代码块 16 中那样，只需将这些层一个接一个地堆叠起来即可。

```py
# Codeblock 16
class FeedForward(nn.Module):

    def __init__(self):
        super().__init__()

        self.linear_0 = nn.Linear(D_MODEL, HIDDEN_DIM)  #(1)
        self.relu = nn.ReLU()
        self.dropout = nn.Dropout(p=DROP_PROB)  #(2)
        self.linear_1 = nn.Linear(HIDDEN_DIM, D_MODEL)  #(3)

    def forward(self, x):
        print(f"originalt: {x.shape}")

        x = self.linear_0(x)
        print(f"after linear_0t: {x.shape}")

        x = self.relu(x)
        print(f"after relut: {x.shape}")

        x = self.dropout(x)
        print(f"after dropoutt: {x.shape}")

        x = self.linear_1(x)
        print(f"after linear_1t: {x.shape}")

        return x
```

在上面的代码块中，我有几个要点想要强调。首先，`self.linear_0` 层被配置为接受一个大小为 `D_MODEL`（512）的张量，并将其扩展到 `HIDDEN_DIM`（2048），如行 `#(1)` 所示。正如我之前提到的，我们这样做是为了让模型能够从数据集中提取更多信息。这个张量维度最终将由 `self.linear_1` 层（`#(3)`）缩小回 512，这有助于在整个网络中保持输入和输出维度的连续性。接下来，我们根据图 2 中提供的配置表将我们的 dropout 层的比率设置为 `DROP_PROB`（0.1）（`#(2)`）。至于 `forward()` 方法，我不会深入细节，因为它只是连接我们在 `__init__()` 方法中初始化的层。

如往常一样，我在这里通过传递一个大小为 `BATCH_SIZE`×`SEQ_LENGTH`×`D_MODEL` 的张量来测试 `FeedForward()` 类，如代码块 17 所示。

```py
# Codeblock 17
feed_forward = FeedForward()

x = torch.randn(BATCH_SIZE, SEQ_LENGTH, D_MODEL)
x = feed_forward(x)
```

```py
# Codeblock 17 output
original       : torch.Size([1, 200, 512])
after linear_0 : torch.Size([1, 200, 2048])  #(1)
after relu     : torch.Size([1, 200, 2048])
after dropout  : torch.Size([1, 200, 2048])
after linear_1 : torch.Size([1, 200, 512])   #(2)
```

我们可以从上面的输出中看到，每个标记的维度，最初是 512，由于 `self.linear_0` 层（`#(1)`），变成了 2048。这个张量的大小在最终由 `self.linear_1` 层（`#(2)`）压缩回 512 之前保持不变。

* * *

## 层归一化

我想要讨论的最后一个 Transformer 组件是你在整个编码器和解码器中都能看到的，即加和归一化块（如图 14 中的黄色所示）。

![图 14. 编码器包含两个加和归一化块，而解码器包含三个 [1]。](../Images/62178ff9bcf0e9ba3a0eac76b9c4e87b.png)

图 14. 编码器包含两个加和归一化块，而解码器包含三个 [1]。

如其名所示，这个块本质上包含一个逐元素加法和层标准化操作。然而，为了简化，在本节中，我只会关注归一化过程。逐元素加法将在我们组装整个 Transformer 架构时进行讨论。

在此情况下实现层标准化的目的是在经过前面的块处理后的张量上进行归一化。请注意，我们在这里使用的是*层*标准化，而不是*批*标准化。如果你还不熟悉层标准化，它本质上是在每个单独的标记上计算特征（嵌入维度）的统计量（即均值和方差）的归一化。这也就是为什么在图 15 中，我使用的所有嵌入维度的颜色对每个标记都是相同的。另一方面，在批标准化中，具有相同颜色的单元格在其批次和序列维度上跨越，这表明均值和方差是基于这些轴计算的。

![图 15. 批标准化和层标准化在四个序列批次上的工作原理图解，每个序列包含 8 个标记，这些标记表示为 6 维嵌入向量 [2][3].](../Images/a0e779afc050b1f6e1eec57f94abef6a.png)

图 15. 批标准化和层标准化在四个序列批次上的工作原理图解，每个序列包含 8 个标记，这些标记表示为 6 维嵌入向量 [2][3]。

你可以在代码块 18 中看到层标准化机制的实现。在`LayerNorm()`类的`__init__()`方法中，我需要初始化几个变量。首先，有一个称为*epsilon*（`#(1)`）的小数，我们需要定义它以防止在`#(8)`行可能发生的除以零错误。接下来，我们还需要初始化*gamma*（`#(2)`）和*beta*（`#(3)`）。这两个变量可以被视为线性回归中的权重和偏差，其中*gamma*负责缩放归一化后的输出，而*beta*用于平移。通过理解这个属性，如果我们把*gamma*固定为 1，把*beta*设为 0，那么归一化后的输出值就不会改变。然而，尽管我们确实使用这两个数字作为初始的*gamma*和*beta*，但我将`requires_grad`参数设置为`True`，以便它们会在训练过程中更新。

```py
# Codeblock 18
class LayerNorm(nn.Module):
    def __init__(self, eps=1e-5):
        super().__init__()
        self.eps = eps  #(1)
        self.gamma = nn.Parameter(torch.ones(D_MODEL), requires_grad=True)  #(2)
        self.beta = nn.Parameter(torch.zeros(D_MODEL), requires_grad=True)  #(3)

    def forward(self, x):  #(4)
        print(f"originalt: {x.shape}")

        mean = x.mean(dim=[-1], keepdim=True)  #(5)
        print(f"meantt: {mean.shape}")

        var = ((x - mean) ** 2).mean(dim=[-1], keepdim=True)  #(6)
        print(f"vartt: {var.shape}")

        stddev = (var + self.eps).sqrt()  #(7)
        print(f"stddevtt: {stddev.shape}")

        x = (x - mean) / stddev  #(8)
        print(f"normalizedt: {x.shape}")

        x = (self.gamma * x) + self.beta  #(9)
        print(f"after scaling and shiftingt: {x.shape}")

        return x
```

对于`forward()`方法，它最初通过接受张量`x`（`#(4)`）来工作。之后，我们从其中计算均值（`#(5)`）和方差（`#(6)`）。记住，因为我们想从每一行计算这些统计量，所以我们需要使用`dim=[-1]`（因为嵌入维度是张量的最后一个轴）。接下来，我们计算标准差（`#(7)`），以便获得归一化的张量（`#(8)`）。最后，这个归一化的张量将使用`self.gamma`和`self.beta`进行缩放，如第`#(9)`行所示。

由于 `LayerNorm()` 类已经成功构建，现在我们将运行以下代码块来检查我们的实现是否正确。

```py
# Codeblock 19
layer_norm = LayerNorm()

x = torch.randn(BATCH_SIZE, SEQ_LENGTH, D_MODEL)
x = layer_norm(x)
```

```py
# Codeblock 19 output
original    : torch.Size([1, 200, 512])
mean        : torch.Size([1, 200, 1])
var     : torch.Size([1, 200, 1])
stddev      : torch.Size([1, 200, 1])
normalized  : torch.Size([1, 200, 512])
after scaling and shifting  : torch.Size([1, 200, 512])
```

我们可以在上面的输出中看到，在 `LayerNorm()` 类内部进行的所有操作都不会改变张量的维度。`mean`、`var` 和 `stddev` 只是针对每一行（标记）计算出的统计数据，因此这些张量的嵌入维度折叠为 1。顺便说一下，如果你想知道为什么我们使用 `keepdim=True`，那是因为将其设置为 `False` 将会导致 `mean`、`var` 和 `stddev` 的维度为 1×200，而不是 1×200×1，这会导致这些张量在后续操作中不兼容。

* * *

## 整个 Transformer 架构

到目前为止，我们已经成功创建了 Transformer 架构的所有组件，因此它们现在可以准备组装。我们将首先组装编码器，然后是解码器，最后，我还会将这两个以及其他剩余的组件连接起来。

### 编码器

在编码器中需要按顺序放置四个块，分别是多头自注意力、层归一化、前馈网络和另一个层归一化。此外，还有两个残差连接，它们跳过了多头自注意力和前馈网络块。下面图 16 中可以看到详细的架构。

![图 16. 编码器块 [1]。](../Images/78ccca6f8a4b3a1f3a4382042ccbdae0.png)

图 16. 编码器块 [1]。

现在，让我们讨论以下代码块中的实现。

```py
# Codeblock 20
class Encoder(nn.Module):

    def __init__(self):
        super().__init__()

        self.self_attention = SelfAttention(look_ahead_mask=False)  #(1)
        self.dropout_0 = nn.Dropout(DROP_PROB)  #(2)
        self.layer_norm_0 = LayerNorm()         #(3)
        self.feed_forward = FeedForward()
        self.dropout_1 = nn.Dropout(DROP_PROB)  #(4)
        self.layer_norm_1 = LayerNorm()         #(5)

    def forward(self, x):
        residual = x
        print(f"original &amp; residualt: {x.shape}")

        x = self.self_attention(x)  #(6)
        print(f"after self attentiont: {x.shape}")

        x = self.dropout_0(x)  #(7)
        print(f"after dropouttt: {x.shape}")

        x = self.layer_norm_0(x + residual)  #(8)
        print(f"after layer normt: {x.shape}")

        residual = x
        print(f"nx &amp; residualtt: {x.shape}")

        x = self.feed_forward(x)  #(9)
        print(f"after feed forwardt: {x.shape}")

        x = self.dropout_1(x)
        print(f"after dropouttt: {x.shape}")

        x = self.layer_norm_1(x + residual)
        print(f"after layer normt: {x.shape}")

        return x
```

我在 `Encoder()` 类的 `__init__()` 方法中初始化了前面提到的四个块。记住，由于编码器一次读取整个输入序列，因此我们需要将 `look_ahead_mask` 参数设置为 `False`，这样每个标记都可以关注到所有其他标记（`#(1)`）。接下来，两个层归一化块分别初始化，我分别将它们命名为 `self.layer_norm_0` 和 `self.layer_norm_1`，如第 `#(3)` 和 `#(5)` 行所示。在这里，我还初始化了两个 dropout 层，如第 `#(2)` 和 `#(4)` 行所示，这些层将在每个归一化块之前放置。

在 `forward()` 方法中，我们首先将 `x` 张量复制到 `residual` 变量中，这样我们就可以在不会影响原始张量的情况下，使用多头自注意力层（`#(6)`）处理 `x`。接下来，我们将结果输出通过第一个 dropout 层（`#(7)`）。请注意，层归一化块不仅使用 dropout 层的输出张量。相反，我们在应用归一化步骤之前，还需要通过逐元素加法将 `residual` 张量注入到 `x` 中（`#(8)`）。之后，我们重复相同的流程，只是这次我们将多头自注意力块替换为前馈网络（`#(9)`）。

如果你还记得我之前创建的班级，你会注意到它们全部，特别是那些打算放在编码器和解码器内部的，都具有完全相同的输入和输出维度。我们可以通过将一个张量通过整个编码器架构来检查这一点，如下面的代码块 21 所示。你会在输出中看到，每个处理步骤的张量大小都是完全相同的。

```py
# Codeblock 21
encoder = Encoder()

x = torch.randn(BATCH_SIZE, SEQ_LENGTH, D_MODEL)
x = encoder(x)
```

```py
# Codeblock 21 output
original &amp; residual   : torch.Size([1, 200, 512])
after self attention  : torch.Size([1, 200, 512])
after dropout         : torch.Size([1, 200, 512])
after layer norm      : torch.Size([1, 200, 512])

x &amp; residual          : torch.Size([1, 200, 512])
after feed forward    : torch.Size([1, 200, 512])
after dropout         : torch.Size([1, 200, 512])
after layer norm      : torch.Size([1, 200, 512])
```

### 解码器

你可以在图 17 中看到的解码器架构比编码器略长。最初，传递到其中的张量将经过一个带掩码的多头自注意力层的处理。接下来，我们将得到的张量作为后续多头交叉注意力层的 *query* 输入。这个层的 *key* 和 *value* 输入将来自编码器的输出。最后，我们将张量通过前馈块传播。记住，在这里我们也将实现层归一化操作以及残差连接。

![图 17. 解码器块 [1].](../Images/79a3bd4dbc67879007dbcbb8a042a6ee.png)

图 17. 解码器块 [1].

说到代码块 22 中的实现，我们需要在 `__init__()` 方法中初始化两个注意力块。第一个是 `SelfAttention()`，带有 `look_ahead_mask=True` (`#(1)`)，第二个是 `CrossAttention()` (`#(3)`)。在这里，我还会应用我初始化在第 `#(2)`、`#(4)` 和 `#(5)` 行的 dropout 层。

```py
# Codeblock 22
class Decoder(nn.Module):
    def __init__(self):
        super().__init__()

        self.self_attention = SelfAttention(look_ahead_mask=True)  #(1)
        self.dropout_0 = nn.Dropout(DROP_PROB)  #(2)
        self.layer_norm_0 = LayerNorm()

        self.cross_attention = CrossAttention()  #(3)
        self.dropout_1 = nn.Dropout(DROP_PROB)  #(4)
        self.layer_norm_1 = LayerNorm()

        self.feed_forward = FeedForward()
        self.dropout_2 = nn.Dropout(DROP_PROB)  #(5)
        self.layer_norm_2 = LayerNorm()

    def forward(self, x_enc, x_dec):  #(6)
        residual = x_dec
        print(f"x_dec &amp; residualt: {x_dec.shape}")

        x_dec = self.self_attention(x_dec)  #(7)
        print(f"after self attentiont: {x_dec.shape}")

        x_dec = self.dropout_0(x_dec)
        print(f"after dropouttt: {x_dec.shape}")

        x_dec = self.layer_norm_0(x_dec + residual)  #(8)
        print(f"after layer normt: {x_dec.shape}")

        residual = x_dec
        print(f"nx_dec &amp; residualt: {x_dec.shape}")

        x_dec = self.cross_attention(x_enc, x_dec)  #(9)
        print(f"after cross attentiont: {x_dec.shape}")

        x_dec = self.dropout_1(x_dec)
        print(f"after dropouttt: {x_dec.shape}")

        x_dec = self.layer_norm_1(x_dec + residual)
        print(f"after layer normt: {x_dec.shape}")

        residual = x_dec
        print(f"nx_dec &amp; residualt: {x_dec.shape}")

        x_dec = self.feed_forward(x_dec)  #(10)
        print(f"after feed forwardt: {x_dec.shape}")

        x_dec = self.dropout_2(x_dec)
        print(f"after dropouttt: {x_dec.shape}")

        x_dec = self.layer_norm_2(x_dec + residual)
        print(f"after layer normt: {x_dec.shape}")

        return x_dec
```

同时，`forward()` 方法，尽管它基本上只是一系列依次放置的层，但有几个方面我需要强调。首先，这个方法接受两个输入参数：`x_enc` 和 `x_dec` (`#(6)`）。正如其名所示，前者是从编码器来的张量，而后者是我们从解码器前一层获得的一个。我们最初只处理 `x_dec` 张量，它使用第一个注意力 (`#(7)`) 和层归一化 (`#(8)`) 块进行处理。随着这个过程完成，我们现在使用 `x_enc` 和处理过的 `x_dec` 作为 `cross_attention` 层 (`#(9)`) 的输入，这是我们的模型融合编码器和解码器信息的地方。最后，得到的输出将被送入前馈块 (`#(10)`).

我们通过传递两个相同维度的张量来进行测试，以模拟实际的 `x_enc` 和 `x_dec`。根据以下代码块的输出，我们可以看到这两个张量成功通过了整个流程，这表明我们已经正确构建了解码器。

```py
# Codeblock 23
decoder = Decoder()

x_enc = torch.randn(BATCH_SIZE, SEQ_LENGTH, D_MODEL)
x_dec = torch.randn(BATCH_SIZE, SEQ_LENGTH, D_MODEL)

x = decoder(x_enc, x_dec)
```

```py
# Codeblock 23 output
x_dec &amp; residual      : torch.Size([1, 200, 512])
after self attention  : torch.Size([1, 200, 512])
after dropout         : torch.Size([1, 200, 512])
after layer norm      : torch.Size([1, 200, 512])

x_dec &amp; residual      : torch.Size([1, 200, 512])
after cross attention : torch.Size([1, 200, 512])
after dropout         : torch.Size([1, 200, 512])
after layer norm      : torch.Size([1, 200, 512])

x_dec &amp; residual      : torch.Size([1, 200, 512])
after feed forward    : torch.Size([1, 200, 512])
after dropout         : torch.Size([1, 200, 512])
after layer norm      : torch.Size([1, 200, 512])
```

### 结合编码器和解码器

既然我们已经成功创建了`Encoder()`和`Decoder()`类，我们现在可以进入这篇写作的最后一部分：将编码器连接到解码器，以及其他与之交互的组件。在这里，我提供了一个显示整个 Transformer 架构的图，供您参考，这样您就不需要滚动到图 1 来验证我们在代码块 24 和 25 中的实现。

![图 18. Transformer 架构（复制自图 1）[1]。](../Images/6ae269b1bffbb8e8b994b1dbed4405d1.png)

图 18. Transformer 架构（复制自图 1）[1]。

在下面的代码块中，我在`Transformer()`类内部实现了架构。在`__init__()`方法中，我们初始化输入和输出嵌入层（`#(1)`和`#(2)`）。这两个层负责将标记转换为它们对应的 512 维向量表示。接下来，我们初始化一个单独的`positional_encoding`层，它将被使用两次：一次用于嵌入输入标记，另一次用于嵌入输出标记。同时，初始化编码器（`#(4)`)和解码器（`#(5)`)块的方式略有不同，在这种情况下，我们使用了`nn.ModuleList()`。我们可以将其视为一个模块列表，我们将在正向传递过程中按顺序连接它们，在这种情况下，每个都会重复`N`（6）次。实际上，这正是我为什么将它们命名为`self.encoders`和`self.decoders`（带有`s`）的原因。在`__init__()`方法中最后需要做的事情是初始化`self.linear`层（`#(6)`），其中它将负责将 512 维标记嵌入映射到目标语言中所有可能的标记。我们可以将其视为一个分类任务，模型将根据它们的概率分数一次选择一个标记作为预测结果。

```py
# Codeblock 24
class Transformer(nn.Module):
    def __init__(self):
        super().__init__()

        self.input_embedding = InputEmbedding()  #(1)
        self.output_embedding = OutputEmbedding()  #(2)

        self.positional_encoding = PositionalEncoding()  #(3)

        self.encoders = nn.ModuleList([Encoder() for _ in range(N)])  #(4)
        self.decoders = nn.ModuleList([Decoder() for _ in range(N)])  #(5)

        self.linear = nn.Linear(D_MODEL, VOCAB_SIZE_DST)  #(6)
```

我们的`forward()`方法的工作方式有点不寻常。记住，整个 Transformer 接受两个输入：原始语言的序列和翻译语言*右移*的序列。因此，在下面的代码块 25 中，您将看到该方法接受两个序列：`x_enc_raw`和`x_dec_raw`（`#(1)`）。我使用的`_raw`后缀表示这是一个原始标记序列，即一系列整数，而不是已经转换为 512 维向量的标记。这种转换将在第`#(2)`和`#(5)`行进行。之后，我们将通过逐元素加法将位置编码注入到生成的张量中，这是在第`#(3)`行对要输入编码器的序列进行的，以及在第`#(6)`行对要传递给解码器的序列进行的。接下来，我们使用循环依次将编码器块的输出输入到后续的编码器中（`#(4)`）。我们也对解码器块做了类似的事情，除了每个解码器块都接受`x_enc`和`x_dec`（`#(7)`）。您现在需要注意到的是，要输入到解码器块中的`x_enc`仅来自最后一个编码器块的输出。同时，要输入到下一个解码器的`x_dec`张量始终是上一个解码器块产生的。— 您可以通过仔细查看第`#(7)`行来验证这一点，其中`x_dec`在每次迭代时都会更新，而`x_enc`则不会。— 最后，一旦解码器循环完成，我们将生成的张量传递给线性层（`#(8)`）。如果您查看图 18，您会注意到在这一点之后放置了一个 softmax 层。然而，我们在这里不会实现它，因为在 PyTorch 中它已经包含在损失函数中了。

```py
# Codeblock 25
    def forward(self, x_enc_raw, x_dec_raw):  #(1)
        print(f"x_enc_rawtt: {x_enc_raw.shape}")
        print(f"x_dec_rawtt: {x_dec_raw.shape}")

        # Encoder
        x_enc = self.input_embedding(x_enc_raw)  #(2)
        print(f"nafter input embeddingt: {x_enc.shape}")

        x_enc = x_enc + self.positional_encoding()  #(3)
        print(f"after pos encodingt: {x_enc.shape}")

        for i, encoder in enumerate(self.encoders):
            x_enc = encoder(x_enc)  #(4)
            print(f"after encoder #{i}t: {x_enc.shape}")

        # Decoder
        x_dec = self.output_embedding(x_dec_raw)  #(5)
        print(f"nafter output embeddingt: {x_dec.shape}")

        x_dec = x_dec + self.positional_encoding()  #(6)
        print(f"after pos encodingt: {x_dec.shape}")

        for i, decoder in enumerate(self.decoders):
            x_dec = decoder(x_enc, x_dec)  #(7)
            print(f"after decoder #{i}t: {x_dec.shape}")

        x = self.linear(x_dec)  #(8)
        print(f"nafter lineartt: {x.shape}")

        return x
```

随着`Transformer()`类的完成，现在我们可以用以下代码块来测试它。您可以在生成的输出中看到，我们的`x_enc_raw`和`x_dec_raw`成功通过了整个 Transformer 架构，这本质上意味着我们的网络最终准备好用于*seq2seq*任务了。

```py
# Codeblock 26
transformer = Transformer()

x_enc_raw = torch.randint(0, VOCAB_SIZE_SRC, (BATCH_SIZE, SEQ_LENGTH))
x_dec_raw = torch.randint(0, VOCAB_SIZE_DST, (BATCH_SIZE, SEQ_LENGTH))

y = transformer(x_enc_raw, x_dec_raw).shape
```

```py
# Codeblock 26 output
x_enc_raw              : torch.Size([1, 200])
x_dec_raw              : torch.Size([1, 200])

after input embedding  : torch.Size([1, 200, 512])
after pos encoding     : torch.Size([1, 200, 512])
after encoder #0       : torch.Size([1, 200, 512])
after encoder #1       : torch.Size([1, 200, 512])
after encoder #2       : torch.Size([1, 200, 512])
after encoder #3       : torch.Size([1, 200, 512])
after encoder #4       : torch.Size([1, 200, 512])
after encoder #5       : torch.Size([1, 200, 512])

after output embedding : torch.Size([1, 200, 512])
after pos encoding     : torch.Size([1, 200, 512])
after decoder #0       : torch.Size([1, 200, 512])
after decoder #1       : torch.Size([1, 200, 512])
after decoder #2       : torch.Size([1, 200, 512])
after decoder #3       : torch.Size([1, 200, 512])
after decoder #4       : torch.Size([1, 200, 512])
after decoder #5       : torch.Size([1, 200, 512])

after linear           : torch.Size([1, 200, 120])
```

更具体地谈谈流程，您可以看到，在整个编码器和解码器块中，张量维度是一致的。这种属性使我们能够轻松地扩展模型。例如，如果我们想增加模型复杂性以提高其理解更大数据集的能力，我们只需简单地堆叠更多的编码器和解码器。或者，如果您想让模型更高效，您只需减少这些块的数量。— 实际上，不仅编码器和解码器的数量，您基本上可以根据需要更改代码块 2 中定义的所有参数的值。

以下代码是一个可选步骤，但如果你想知道 Transformer 架构的整体结构是什么样的，您可以简单地运行它。

```py
# Codeblock 27
transformer = Transformer()
summary(transformer, input_data=(x_enc_raw, x_dec_raw))
```

```py
==========================================================================================
Layer (type:depth-idx)                   Output Shape              Param #
==========================================================================================
Transformer                              [1, 200, 120]             --
├─InputEmbedding: 1-1                    [1, 200, 512]             --
│    └─Embedding: 2-1                    [1, 200, 512]             51,200
├─PositionalEncoding: 1-2                [200, 512]                --
├─ModuleList: 1-3                        --                        --
│    └─Encoder: 2-2                      [1, 200, 512]             --
│    │    └─SelfAttention: 3-1           [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-2                 [1, 200, 512]             --
│    │    └─LayerNorm: 3-3               [1, 200, 512]             1,024
│    │    └─FeedForward: 3-4             [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-5                 [1, 200, 512]             --
│    │    └─LayerNorm: 3-6               [1, 200, 512]             1,024
│    └─Encoder: 2-3                      [1, 200, 512]             --
│    │    └─SelfAttention: 3-7           [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-8                 [1, 200, 512]             --
│    │    └─LayerNorm: 3-9               [1, 200, 512]             1,024
│    │    └─FeedForward: 3-10            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-11                [1, 200, 512]             --
│    │    └─LayerNorm: 3-12              [1, 200, 512]             1,024
│    └─Encoder: 2-4                      [1, 200, 512]             --
│    │    └─SelfAttention: 3-13          [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-14                [1, 200, 512]             --
│    │    └─LayerNorm: 3-15              [1, 200, 512]             1,024
│    │    └─FeedForward: 3-16            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-17                [1, 200, 512]             --
│    │    └─LayerNorm: 3-18              [1, 200, 512]             1,024
│    └─Encoder: 2-5                      [1, 200, 512]             --
│    │    └─SelfAttention: 3-19          [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-20                [1, 200, 512]             --
│    │    └─LayerNorm: 3-21              [1, 200, 512]             1,024
│    │    └─FeedForward: 3-22            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-23                [1, 200, 512]             --
│    │    └─LayerNorm: 3-24              [1, 200, 512]             1,024
│    └─Encoder: 2-6                      [1, 200, 512]             --
│    │    └─SelfAttention: 3-25          [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-26                [1, 200, 512]             --
│    │    └─LayerNorm: 3-27              [1, 200, 512]             1,024
│    │    └─FeedForward: 3-28            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-29                [1, 200, 512]             --
│    │    └─LayerNorm: 3-30              [1, 200, 512]             1,024
│    └─Encoder: 2-7                      [1, 200, 512]             --
│    │    └─SelfAttention: 3-31          [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-32                [1, 200, 512]             --
│    │    └─LayerNorm: 3-33              [1, 200, 512]             1,024
│    │    └─FeedForward: 3-34            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-35                [1, 200, 512]             --
│    │    └─LayerNorm: 3-36              [1, 200, 512]             1,024
├─OutputEmbedding: 1-4                   [1, 200, 512]             --
│    └─Embedding: 2-8                    [1, 200, 512]             61,440
├─PositionalEncoding: 1-5                [200, 512]                --
├─ModuleList: 1-6                        --                        --
│    └─Decoder: 2-9                      [1, 200, 512]             --
│    │    └─SelfAttention: 3-37          [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-38                [1, 200, 512]             --
│    │    └─LayerNorm: 3-39              [1, 200, 512]             1,024
│    │    └─CrossAttention: 3-40         [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-41                [1, 200, 512]             --
│    │    └─LayerNorm: 3-42              [1, 200, 512]             1,024
│    │    └─FeedForward: 3-43            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-44                [1, 200, 512]             --
│    │    └─LayerNorm: 3-45              [1, 200, 512]             1,024
│    └─Decoder: 2-10                     [1, 200, 512]             --
│    │    └─SelfAttention: 3-46          [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-47                [1, 200, 512]             --
│    │    └─LayerNorm: 3-48              [1, 200, 512]             1,024
│    │    └─CrossAttention: 3-49         [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-50                [1, 200, 512]             --
│    │    └─LayerNorm: 3-51              [1, 200, 512]             1,024
│    │    └─FeedForward: 3-52            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-53                [1, 200, 512]             --
│    │    └─LayerNorm: 3-54              [1, 200, 512]             1,024
│    └─Decoder: 2-11                     [1, 200, 512]             --
│    │    └─SelfAttention: 3-55          [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-56                [1, 200, 512]             --
│    │    └─LayerNorm: 3-57              [1, 200, 512]             1,024
│    │    └─CrossAttention: 3-58         [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-59                [1, 200, 512]             --
│    │    └─LayerNorm: 3-60              [1, 200, 512]             1,024
│    │    └─FeedForward: 3-61            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-62                [1, 200, 512]             --
│    │    └─LayerNorm: 3-63              [1, 200, 512]             1,024
│    └─Decoder: 2-12                     [1, 200, 512]             --
│    │    └─SelfAttention: 3-64          [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-65                [1, 200, 512]             --
│    │    └─LayerNorm: 3-66              [1, 200, 512]             1,024
│    │    └─CrossAttention: 3-67         [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-68                [1, 200, 512]             --
│    │    └─LayerNorm: 3-69              [1, 200, 512]             1,024
│    │    └─FeedForward: 3-70            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-71                [1, 200, 512]             --
│    │    └─LayerNorm: 3-72              [1, 200, 512]             1,024
│    └─Decoder: 2-13                     [1, 200, 512]             --
│    │    └─SelfAttention: 3-73          [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-74                [1, 200, 512]             --
│    │    └─LayerNorm: 3-75              [1, 200, 512]             1,024
│    │    └─CrossAttention: 3-76         [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-77                [1, 200, 512]             --
│    │    └─LayerNorm: 3-78              [1, 200, 512]             1,024
│    │    └─FeedForward: 3-79            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-80                [1, 200, 512]             --
│    │    └─LayerNorm: 3-81              [1, 200, 512]             1,024
│    └─Decoder: 2-14                     [1, 200, 512]             --
│    │    └─SelfAttention: 3-82          [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-83                [1, 200, 512]             --
│    │    └─LayerNorm: 3-84              [1, 200, 512]             1,024
│    │    └─CrossAttention: 3-85         [1, 200, 512]             1,050,624
│    │    └─Dropout: 3-86                [1, 200, 512]             --
│    │    └─LayerNorm: 3-87              [1, 200, 512]             1,024
│    │    └─FeedForward: 3-88            [1, 200, 512]             2,099,712
│    │    └─Dropout: 3-89                [1, 200, 512]             --
│    │    └─LayerNorm: 3-90              [1, 200, 512]             1,024
├─Linear: 1-7                            [1, 200, 120]             61,560
==========================================================================================
Total params: 44,312,696
Trainable params: 44,312,696
Non-trainable params: 0
Total mult-adds (Units.MEGABYTES): 44.28
==========================================================================================
Input size (MB): 0.00
Forward/backward pass size (MB): 134.54
Params size (MB): 177.25
Estimated Total Size (MB): 311.79
==========================================================================================
```

* * *

## 结束

今天关于 Transformer 及其 PyTorch 实现的教程就到这里。我想恭喜那些坚持阅读以上所有讨论的人，因为你们花了超过 40 分钟来阅读这篇文章！顺便说一句，如果你发现我的解释或代码中有任何错误，请随时评论。

希望你觉得这篇文章有用。感谢阅读，我们下次再见！

_P.S. 这里是[GitHub 仓库的链接](https://github.com/MuhammadArdiPutra/medium_articles/blob/main/Paper%20Walkthrough%20-%20Transformer.ipynb)._

* * *

## 参考文献

[1] Ashish Vaswani 等人. 注意力即是所需. Arxiv. [`arxiv.org/pdf/1706.03762`](https://arxiv.org/pdf/1706.03762) [访问日期：2024 年 9 月 29 日].

[2] 图片由作者原创。

[3] Sheng Shen 等人. PowerNorm：在 Transformer 中重新思考批量归一化. Arxiv. [`arxiv.org/abs/2003.07845`](https://arxiv.org/pdf/2003.07845) [访问日期：2024 年 10 月 3 日].
