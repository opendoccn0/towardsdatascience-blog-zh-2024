# 视觉 Transformer（ViT）论文解读

> 原文：[`towardsdatascience.com/paper-walkthrough-vision-transformer-vit-c5dcf76f1a7a`](https://towardsdatascience.com/paper-walkthrough-vision-transformer-vit-c5dcf76f1a7a)

## **引言**

视觉 Transformer（通常简称为 ViT）可以被视为计算机视觉领域的突破。在视觉相关任务中，通常使用基于 CNN 的模型来解决，迄今为止，这些模型始终优于任何其他类型的神经网络。直到 2020 年，Dosovitskiy 等人发表了一篇题为“*An Image is Worth 16×16 Words: Transformers for Image Recognition at Scale*”的论文[1]，它提供了比 CNN 更好的能力。

CNN 中的单个卷积层通过使用核来提取特征。与输入图像相比，核的大小相对较小，因此它只能捕获该小区域内的信息。换句话说，我们可以简单地说，它专注于提取局部特征。为了理解图像的全局上下文，需要堆叠多个卷积层。ViT 通过直接从初始层捕获全局信息来解决此问题。因此，在 ViT 中堆叠多个层可以实现更全面的信息提取。

![图 1. 通过堆叠多个卷积层，CNN 可以实现更大的感受野，这对于捕获图像的全局上下文至关重要[2].](../Images/2a0550e621cd57e9f11d33aced1f2092.png)

图 1. 通过堆叠多个卷积层，CNN 可以实现更大的感受野，这对于捕获图像的全局上下文至关重要[2]。

***

## 视觉 Transformer 架构

如果你曾经学习过 Transformer，你应该熟悉编码器和解码器这两个术语。在 NLP 中，特别是对于机器翻译等任务，编码器负责捕获输入序列中标记（即单词）之间的关系，而解码器则负责生成输出序列。在 ViT 的情况下，我们只需要编码器部分，其中它将图像的每个补丁视为一个标记。按照同样的思路，编码器将找到补丁之间的关系。

整个视觉 Transformer 架构在图 2 中展示。在我们深入代码之前，我将在以下几节中解释架构的每个组件。

![图 2. 视觉 Transformer 架构[1].](../Images/3390e69c8beeb6f5855ff20dc85fd2ff.png)

图 2. 视觉 Transformer 架构[1]。

### 补丁展平与线性投影

根据上图，我们可以看到首先要做的第一步是将图像分割成块。所有这些块排列成序列。每个单独的块随后被展平，每个块形成一个一维数组。这些标记的序列随后通过线性投影被投射到一个更高维的空间。在这个时候，我们可以将投影结果类比为自然语言处理中的词嵌入，即表示单个单词的向量。从技术上讲，线性投影过程可以使用简单的 MLP 或卷积层来完成。我将在后面的实现中对此进行更多解释。

### 类别标记 & 位置嵌入

由于我们正在处理分类任务，我们需要在投影的块序列前面添加一个新的标记。这个标记被称为*类别标记*，它将通过为每个块分配重要性权重来聚合其他块的信息。需要注意的是，块展平和线性投影会导致模型丢失空间信息。为了解决这个问题，我们为所有标记——包括类别标记——添加了位置嵌入，这样就可以重新引入空间信息。

### 变换器编码器 & MLP 头

在这个阶段，张量现在已准备好被输入到变换器编码器块，其详细结构可以在图 2 的右侧看到。这个块由四个组件组成：层归一化、多头注意力、另一个层归一化和 MLP 层。还值得注意的是，这里实现了两个残差连接。变换器编码器块左上角的*L×*表示它将根据要构建的模型大小重复*L*次。

最后，我们将编码器块连接到 MLP 头。请注意，要前向传递的张量仅来自类别标记部分。MLP 头本身由一个全连接层和一个输出层组成，其中输出层中的每个神经元代表数据集中可用的一个类别。

### 视觉变换器变体

在其原始论文中提出了三种 ViT 变体，即 ViT-B、ViT-L 和 ViT-H，如图 3 所示，其中：

+   层数 (*L*): 变换编码器的数量。

+   隐藏大小 (*D*): 表示单个块所需的嵌入维度。

+   MLP 大小：MLP 隐藏层中的神经元数量。

+   头数：多头注意力层中的注意力头数量。

+   参数：模型的参数数量。

![图 3.三种视觉变换器变体的细节 [1]。](../Images/f4278d9cb0fbaea32936120d69568b23.png)

图 3.三种视觉变换器变体的细节 [1]。

在本文中，我将使用 PyTorch 从头开始实现 ViT-Base 架构。顺便说一下，该模块本身实际上也提供了几个预训练的 ViT 模型[3]，即 _vit_b*16*、_vit_b*32*、_vit_l*16*、_vit_l*32*和 _vit_h*14*，其中这些模型的后缀数字表示使用的补丁大小。

* * *

## 从零开始实现 ViT

现在我们开始有趣的部分，编码！——首先要做的事情是导入模块。在这种情况下，我们将仅依赖 PyTorch 功能来构建 ViT 架构。从`torchinfo`加载的`summary()`函数将帮助我们显示模型的详细信息。

```py
# Codeblock 1
import torch
import torch.nn as nn
from torchinfo import summary
```

### 参数配置

在代码块 2 中，我们将初始化几个变量来配置模型。这里我们假设单个批次中要处理的图像数量仅为 1，其维度为 3×224×224（标记为`#(1)`）。我们将使用的是 ViT-Base 变体，这意味着我们需要将补丁大小设置为 16，注意力头数量设置为 12，编码器数量设置为 12，以及嵌入维度设置为 768（`#(2)`）。使用此配置，补丁的数量将是 196（`#(3)`）。这个数字是通过将 224×224 大小的图像分割成 16×16 的补丁得到的，它形成了 14×14 的网格。因此，对于单个图像，我们将有 196 个补丁。

我们还将使用 0.1 的比率用于 dropout 层。（`#(4)`）。值得注意的是，在论文中并没有明确提到 dropout 层的使用。然而，由于在使用这些层时可以被视为构建深度学习模型的标准实践，因此我仍然实现了它。此外，我们假设数据集中有 10 个类别，因此我相应地设置了`NUM_CLASSES`变量。

```py
# Codeblock 2
#(1)
BATCH_SIZE   = 1
IMAGE_SIZE   = 224
IN_CHANNELS  = 3

#(2)
PATCH_SIZE   = 16
NUM_HEADS    = 12
NUM_ENCODERS = 12
EMBED_DIM    = 768
MLP_SIZE     = EMBED_DIM * 4    # 768*4 = 3072

#(3)
NUM_PATCHES  = (IMAGE_SIZE//PATCH_SIZE) ** 2    # (224//16)**2 = 196

#(4)
DROPOUT_RATE = 0.1
NUM_CLASSES  = 10
```

由于本文的主要重点是实现模型，因此我将不会讨论如何实际训练它。然而，如果你想要这样做，你需要确保你的机器上安装了 GPU，因为它可以使训练过程变得更快。下面的代码块 3 用于检查 PyTorch 是否成功检测到你的 Nvidia GPU。

```py
# Codeblock 3
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print(device)
```

```py
# Codeblock 3 output
cuda
```

* * *

### 补丁展平与线性投影实现

我之前提到过，可以使用简单的 MLP 或卷积层来完成补丁展平和线性投影操作。在这里，我将在`PatcherUnfold()`和`PatcherConv()`类中实现这两个操作。稍后，你可以在主 ViT 类中选择任何一个来实现。

让我们从 `PatcherUnfold()` 开始，其详细信息可以在代码块 4 中查看。在这里，我在标记为 `#(1)` 的行使用了一个 `nn.Unfold()` 层，其 `kernel_size` 和 `stride` 为 `PATCH_SIZE`（16）。使用这种配置，该层将对输入图像应用非重叠滑动窗口。在每一步中，补丁内部将被展平。查看下面的图 4 以了解此操作的示意图。在该图的情况下，我们使用核大小和步长为 2 对大小为 4×4 的图像应用展开操作。

```py
# Codeblock 4
class PatcherUnfold(nn.Module):
    def __init__(self):
        super().__init__()
        self.unfold = nn.Unfold(kernel_size=PATCH_SIZE, stride=PATCH_SIZE)    #(1)
        self.linear_projection = nn.Linear(in_features=IN_CHANNELS*PATCH_SIZE*PATCH_SIZE, 
                                           out_features=EMBED_DIM)    #(2)
```

![图 4\. 在 4×4 图像上应用核大小和步长为 2 的展开操作。](img/b228a94c3e860a3a5339de843f6aed32.png)

图 4\. 在 4×4 图像上应用核大小和步长为 2 的展开操作。

接下来，使用标准的 `nn.Linear()` 层（`#(2)`）执行线性投影操作。为了使输入与展平的补丁匹配，我们需要为 `in_features` 参数使用 `IN_CHANNELS*PATCH_SIZE*PATCH_SIZE`，即 16×16×3 = 768。然后使用 `out_features` 参数确定投影结果维度，我将其设置为 `EMBED_DIM`（768）。重要的是要注意，投影结果和展平的补丁具有完全相同的维度，这是由 ViT-B 架构指定的。如果您想实现 ViT-L 或 ViT-H，则应将投影结果维度分别更改为 1024 或 1280，此时大小可能不再与展平的补丁相同。

由于 `nn.Unfold()` 和 `nn.Linear()` 层已经初始化，现在我们必须使用下面的 `forward()` 函数连接这些层。需要注意的一点是，展开张量的第一轴和第二轴需要使用 `permute()` 方法（`#(1)`）进行交换。这本质上是因为我们想要将展平的补丁视为一个标记序列，类似于在 NLP 模型中处理标记的方式。我还打印出代码块中每个单独过程的形状，以帮助您跟踪数组维度。

```py
# Codeblock 5
    def forward(self, x):
        print(f'originalt: {x.size()}')

        x = self.unfold(x)
        print(f'after unfoldt: {x.size()}')

        x = x.permute(0, 2, 1)    #(1)
        print(f'after permutet: {x.size()}')

        x = self.linear_projection(x)
        print(f'after lin projt: {x.size()}')

        return x
```

到目前为止，`PatcherUnfold()` 类已经完成。为了检查它是否正常工作，我们可以尝试用随机值张量喂入它，这模拟了一个大小为 224×224 的单个 RGB 图像。

```py
# Codeblock 6
patcher_unfold = PatcherUnfold()
x = torch.randn(1, 3, 224, 224)
x = patcher_unfold(x)
```

您可以在下面看到输出，我们的原始图像已成功转换为形状 1×196×768，其中 1 代表单个批次中的图像数量，196 表示序列长度（补丁数量），768 是嵌入维度。

```py
# Codeblock 6 output
original        : torch.Size([1, 3, 224, 224])
after unfold    : torch.Size([1, 768, 196])
after permute   : torch.Size([1, 196, 768])
after lin proj  : torch.Size([1, 196, 768])
```

这就是使用 `PatcherUnfold()` 类实现补丁展平和线性投影的方法。我们实际上可以使用 `PatcherConv()` 实现相同的功能，下面的代码展示了这一点。

```py
# Codeblock 7
class PatcherConv(nn.Module):
    def __init__(self):
        super().__init__()
        self.conv = nn.Conv2d(in_channels=IN_CHANNELS, 
                              out_channels=EMBED_DIM, 
                              kernel_size=PATCH_SIZE, 
                              stride=PATCH_SIZE)

        self.flatten = nn.Flatten(start_dim=2)

    def forward(self, x):
        print(f'originaltt: {x.size()}')

        x = self.conv(x)    #(1)
        print(f'after convtt: {x.size()}')

        x = self.flatten(x)    #(2)
        print(f'after flattentt: {x.size()}')

        x = x.permute(0, 2, 1)    #(3)
        print(f'after permutett: {x.size()}')

        return x
```

这种方法可能看起来不像之前的那样直接，因为它实际上并没有展平补丁。相反，它使用了一个具有 `EMBED_DIM`（768）个核的卷积层，这产生了一个 14×14 的具有 768 个通道的图像（`#(1)`）。为了获得与 `PatcherUnfold()` 相同的输出维度，我们然后展平空间维度（`#(2)`）并交换结果张量的第一和第二轴（`#(3)`）。查看下面的代码块 8 的输出，以查看每个步骤后的详细张量形状。

```py
# Codeblock 8
patcher_conv = PatcherConv()
x = torch.randn(1, 3, 224, 224)
x = patcher_conv(x)
```

```py
# Codeblock 8 output
original                : torch.Size([1, 3, 224, 224])
after conv              : torch.Size([1, 768, 14, 14])
after flatten           : torch.Size([1, 768, 196])
after permute           : torch.Size([1, 196, 768])
```

此外，值得注意的是，在 `PatcherConv()` 中使用 `nn.Conv2d()` 比在 `PatcherUnfold()` 中分别进行展开和线性投影更高效，因为它将这两个步骤合并为一个操作。

* * *

### 类标记与位置嵌入实现

在所有补丁都被投影到嵌入维度并排列成序列之后，下一步是将类标记放在序列中的第一个补丁标记之前。这个过程被包裹在 `PosEmbedding()` 类内部，如代码块 9 所示。

```py
# Codeblock 9
class PosEmbedding(nn.Module):
    def __init__(self):
        super().__init__()
        self.class_token = nn.Parameter(torch.randn(size=(BATCH_SIZE, 1, EMBED_DIM)), 
                                        requires_grad=True)    #(1)
        self.pos_embedding = nn.Parameter(torch.randn(size=(BATCH_SIZE, NUM_PATCHES+1, EMBED_DIM)), 
                                          requires_grad=True)    #(2)
        self.dropout = nn.Dropout(p=DROPOUT_RATE)  #(3)
```

类标记本身是使用 `nn.Parameter()` 初始化的，这本质上是一个权重张量（`#(1)`）。这个张量的大小需要与嵌入维度以及批大小相匹配，以便它可以与现有的标记序列连接。这个张量最初包含随机值，这些值将在训练过程中更新。为了允许它更新，我们需要将 `requires_grad` 参数设置为 `True`。同样，我们还需要使用 `nn.Parameter()` 来创建位置嵌入（`#(2)`），但形状不同。在这种情况下，我们将序列维度设置为比原始序列多一个标记，以容纳我们刚刚创建的类标记。不仅如此，在这里我还初始化了一个 dropout 层，其速率与我们之前指定的相同（`#(3)`）。

之后，我将把这些层连接到下面的代码块 10 中的 `forward()` 函数。该函数接受的张量将使用 `torch.cat()` 与 `class_token` 连接，正如标记为 `#(1)` 的行所写的。接下来，我们将在得到的输出和位置嵌入张量（`#(2)`）之间执行逐元素加法，然后再通过 dropout 层（`#(3)`）。

```py
# Codeblock 10
    def forward(self, x):

        class_token = self.class_token
        print(f'class_token dimtt: {class_token.size()}')

        print(f'before concattt: {x.size()}')
        x = torch.cat([class_token, x], dim=1)    #(1)
        print(f'after concattt: {x.size()}')

        x = self.pos_embedding + x    #(2)
        print(f'after pos_embeddingt: {x.size()}')

        x = self.dropout(x)    #(3)
        print(f'after dropouttt: {x.size()}')

        return x
```

如同往常，让我们尝试将一个张量通过这个网络进行前向传播，以查看它是否按预期工作。请记住，`pos_embedding` 模型的输入本质上是由 `PatcherUnfold()` 或 `PatcherConv()` 产生的张量。

```py
# Codeblock 11
pos_embedding = PosEmbedding()
x = pos_embedding(x)
```

如果我们仔细观察每个步骤的张量维度，我们可以观察到张量 `x` 的大小最初是 1×196×768。在类标记被添加到它之后，维度变为 1×197×768。

```py
# Codeblock 11 output
class_token dim         : torch.Size([1, 1, 768])
before concat           : torch.Size([1, 196, 768])
after concat            : torch.Size([1, 197, 768])
after pos_embedding     : torch.Size([1, 197, 768])
after dropout           : torch.Size([1, 197, 768])
```

* * *

### Transformer 编码器实现

如果我们回到图 2，可以看到 Transformer 编码器块由四个组件组成。我们将在下面的 `TransformerEncoder()` 类中定义所有这些组件。

```py
# Codeblock 12
class TransformerEncoder(nn.Module):
    def __init__(self):
        super().__init__()

        self.norm_0 = nn.LayerNorm(EMBED_DIM)    #(1)

        self.multihead_attention = nn.MultiheadAttention(EMBED_DIM,    #(2) 
                                                         num_heads=NUM_HEADS, 
                                                         batch_first=True, 
                                                         dropout=DROPOUT_RATE)

        self.norm_1 = nn.LayerNorm(EMBED_DIM)    #(3)

        self.mlp = nn.Sequential(    #(4)
            nn.Linear(in_features=EMBED_DIM, out_features=MLP_SIZE),    #(5)
            nn.GELU(), 
            nn.Dropout(p=DROPOUT_RATE), 
            nn.Linear(in_features=MLP_SIZE, out_features=EMBED_DIM),    #(6) 
            nn.Dropout(p=DROPOUT_RATE)
        )
```

在标记为 `#(1)` 和 `#(3)` 的行中，两个归一化步骤是通过 `nn.LayerNorm()` 实现的。请注意，我们这里使用的层归一化与在 CNN 中常见的批量归一化不同。批量归一化通过归一化一个批次中所有样本的单个特征值来工作。而层归一化中，单个样本中的所有特征都将被归一化。查看下面的图 5 以更好地说明这一概念。在这个例子中，我们假设每一行代表一个单个样本，而每一列代表一个单个特征。相同颜色的单元格表示它们的值被一起归一化。

![图 5. 批量归一化和层归一化之间的差异示意图。批量归一化在批量维度上归一化，而层归一化在特征维度上归一化。](img/e2635f4a387ad3df300fef6e2e7ff3db.png)

图 5. 批量归一化和层归一化之间的差异示意图。批量归一化在批量维度上归一化，而层归一化在特征维度上归一化。

随后，我们在代码块 12 中标记为 `#(2)` 的行初始化了一个 `nn.MultiheadAttention()` 层，输入大小为 `EMBED_DIM`（768）。`batch_first` 参数设置为 `True` 以指示批次维度位于输入张量的 0-轴。一般来说，多头注意力本身允许模型同时捕捉图像块之间的各种关系。多头注意力中的每一个 *head* 都关注这些关系的不同方面。随后，该层接受三个输入：查询、键和值，这些都是计算所谓的注意力权重所必需的。通过这样做，该层可以理解每个块应该关注其他每个块的程度。换句话说，这种机制允许该层捕捉两个或更多块之间的关系。ViT 中使用的注意力机制可以被视为整个模型的核心，因为这个组件本质上允许 ViT 在图像识别任务中超越 CNN 的性能。

Transformer 编码器内部的 MLP 组件是通过 `nn.Sequential()` (`#(4)`）构建的。在这里，我们实现了两个连续的线性层，每个线性层后面都跟着一个 dropout 层。我们还需要在第一个线性层之后立即放置 GELU 激活函数。第二个线性层没有使用激活函数，因为它的目的只是将张量投影回原始嵌入维度。

现在是时候连接我们刚刚使用以下代码块初始化的所有层了。

```py
# Codeblock 13
    def forward(self, x):

        residual = x    #(1)
        print(f'residual dimtt: {residual.size()}')

        x = self.norm_0(x)    #(2)
        print(f'after normtt: {x.size()}')

        x = self.multihead_attention(x, x, x)[0]    #(3)
        print(f'after attentiontt: {x.size()}')

        x = x + residual    #(4)
        print(f'after additiontt: {x.size()}')

        residual = x    #(5)
        print(f'residual dimtt: {residual.size()}')

        x = self.norm_1(x)    #(6)
        print(f'after normtt: {x.size()}')

        x = self.mlp(x)    #(7)
        print(f'after mlptt: {x.size()}')

        x = x + residual    #(8)
        print(f'after additiontt: {x.size()}')

        return x
```

在上面的`forward()`函数中，我们首先将输入张量`x`存储到`residual`变量中（`#(1)`），其中它被用来创建残差连接。接下来，我们在将其输入到多头注意力层之前对输入张量进行归一化（`#(2)`）。正如我之前提到的，这个层以查询、键和值作为输入。在这种情况下，张量`x`将被用作三个参数的参数。注意，我在同一行代码中也写了`[0]`。这本质上是因为`nn.MultiheadAttention()`对象返回两个值：注意力输出和注意力权重，在这种情况下我们只需要前者。接下来，在`#(4)`行标记的行，我们执行了多头注意力层输出和原始输入张量的逐元素加法。然后，在第一次残差操作完成后，我们直接使用当前的张量`x`（`#(5)`）更新`residual`变量。第二个归一化操作在`#(6)`行进行，在将张量输入到 MLP 块（`#(7)`）并执行另一个逐元素加法操作（`#(8)`）之前。

我们可以使用下面的代码块 14 来检查我们的 Transformer 编码器块实现是否正确。记住，`transformer_encoder`模型的输入必须是`PosEmbedding()`产生的输出。

```py
# Codeblock 14
transformer_encoder = TransformerEncoder()
x = transformer_encoder(x)
```

```py
# Codeblock 14 output
residual dim            : torch.Size([1, 197, 768])
after norm              : torch.Size([1, 197, 768])
after attention         : torch.Size([1, 197, 768])
after addition          : torch.Size([1, 197, 768])
residual dim            : torch.Size([1, 197, 768])
after norm              : torch.Size([1, 197, 768])
after mlp               : torch.Size([1, 197, 768])
after addition          : torch.Size([1, 197, 768])
```

你可以在上面的输出中看到，在每个步骤之后，张量的维度没有发生变化。然而，如果你仔细观察代码块 12 中 MLP 块是如何构建的，你会注意到其隐藏层在`#(5)`行被扩展到了`MLP_SIZE`（3072）。然后我们直接将其投影回原始维度，即`EMBED_DIM`（768），在`#(6)`行。

* * *

### MLP Head 实现

我们将要实现的最后一个类是`MLPHead()`。就像 Transformer 编码器块内部的 MLP 层一样，`MLPHead()`也由全连接层、GELU 激活函数和层归一化组成。这个类的整个实现可以在下面的代码块 15 中看到。

```py
# Codeblock 15
class MLPHead(nn.Module):
    def __init__(self):
        super().__init__()

        self.norm = nn.LayerNorm(EMBED_DIM)
        self.linear_0 = nn.Linear(in_features=EMBED_DIM, 
                                  out_features=EMBED_DIM)
        self.gelu = nn.GELU()
        self.linear_1 = nn.Linear(in_features=EMBED_DIM, 
                                  out_features=NUM_CLASSES)    #(1)

    def forward(self, x):
        print(f'originaltt: {x.size()}')

        x = self.norm(x)
        print(f'after normtt: {x.size()}')

        x = self.linear_0(x)
        print(f'after layer_0 mlpt: {x.size()}')

        x = self.gelu(x)
        print(f'after gelutt: {x.size()}')

        x = self.linear_1(x)
        print(f'after layer_1 mlpt: {x.size()}')

        return x
```

有一个需要注意的事项是，第二个全连接层实际上是整个 ViT 架构的输出（`#(1)`）。因此，我们需要确保神经元的数量与我们要在数据集上训练的模型中可用的类别数量相匹配。在这种情况下，我假设我们有`EMBED_DIM`（10）个类别。此外，值得注意的是，我没有在最后使用 softmax 层，因为如果你真的想训练这个模型，`nn.CrossEntropyLoss()`已经实现了这一点。

为了测试`MLPHead()`模型，我们首先需要将 Transformer 编码器块产生的张量进行切片，如图 16 代码块中`#(1)`行所示。这本质上是因为我们想要获取与之前添加到补丁标记序列前面的类别标记对应的标记序列中的 0-th 元素。

```py
# Codeblock 16
x = x[:, 0]    #(1)
mlp_head = MLPHead()
x = mlp_head(x)
```

```py
# Codeblock 16 output
original                : torch.Size([1, 768])
after norm              : torch.Size([1, 768])
after layer_0 mlp       : torch.Size([1, 768])
after gelu              : torch.Size([1, 768])
after layer_1 mlp       : torch.Size([1, 10])
```

当运行代码块 16 中的测试代码时，现在我们可以看到最终的张量形状是 1×10，这正是我们预期的。

* * *

### 整个 ViT 架构

到目前为止，所有 ViT 组件都已成功创建。因此，我们现在可以使用它们来构建整个视觉 Transformer 架构。查看下面的代码块 17，看看我是如何做到这一点的。

```py
# Codeblock 17
class ViT(nn.Module):
    def __init__(self):
        super().__init__()

        #self.patcher = PatcherUnfold()
        self.patcher = PatcherConv()    #(1) 
        self.pos_embedding = PosEmbedding()
        self.transformer_encoders = nn.Sequential(
            *[TransformerEncoder() for _ in range(NUM_ENCODERS)]    #(2)
            )
        self.mlp_head = MLPHead()

    def forward(self, x):

        x = self.patcher(x)
        x = self.pos_embedding(x)
        x = self.transformer_encoders(x)
        x = x[:, 0]    #(3)
        x = self.mlp_head(x)

        return x
```

关于上述代码，我想强调几点。首先，在行`#(1)`中，我们可以使用`PatcherUnfold()`或`PatcherConv()`，因为它们都具有相同的作用，即进行补丁展平和线性投影步骤。在这种情况下，我使用后者而没有特定原因。其次，Transformer 编码器块将被重复`NUM_ENCODER`（12）次（`#(2)`），因为我们将要实现图 3 中所述的 ViT-Base。最后，别忘了切片由 Transformer 编码器输出的张量，因为我们的 MLP 头只会处理输出中的类别标记部分（`#(3)`）。

我们可以使用以下代码测试我们的 ViT 模型是否正常工作。

```py
# Codeblock 18
vit = ViT().to(device)
x = torch.randn(1, 3, 224, 224).to(device)
print(vit(x).size())
```

你可以看到，输入维度为 1×3×224×224 的数据已经被转换成了 1×10，这表明我们的模型按预期工作。

*注意：你需要注释掉所有的打印语句，以便输出看起来更简洁，如下所示。*

```py
# Codeblock 18 output
torch.Size([1, 10])
```

此外，我们还可以使用我们在代码开头导入的`summary()`函数查看网络的详细结构。你可以观察到总参数数量大约为 8600 万，这与图 3 中所述的数量相匹配。

```py
# Codeblock 19
summary(vit, input_size=(1,3,224,224))
```

```py
# Codeblock 19 output
==========================================================================================
Layer (type:depth-idx)                   Output Shape              Param #
==========================================================================================
ViT                                      [1, 10]                   --
├─PatcherConv: 1-1                       [1, 196, 768]             --
│    └─Conv2d: 2-1                       [1, 768, 14, 14]          590,592
│    └─Flatten: 2-2                      [1, 768, 196]             --
├─PosEmbedding: 1-2                      [1, 197, 768]             152,064
│    └─Dropout: 2-3                      [1, 197, 768]             --
├─Sequential: 1-3                        [1, 197, 768]             --
│    └─TransformerEncoder: 2-4           [1, 197, 768]             --
│    │    └─LayerNorm: 3-1               [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-2      [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-3               [1, 197, 768]             1,536
│    │    └─Sequential: 3-4              [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-5           [1, 197, 768]             --
│    │    └─LayerNorm: 3-5               [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-6      [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-7               [1, 197, 768]             1,536
│    │    └─Sequential: 3-8              [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-6           [1, 197, 768]             --
│    │    └─LayerNorm: 3-9               [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-10     [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-11              [1, 197, 768]             1,536
│    │    └─Sequential: 3-12             [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-7           [1, 197, 768]             --
│    │    └─LayerNorm: 3-13              [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-14     [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-15              [1, 197, 768]             1,536
│    │    └─Sequential: 3-16             [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-8           [1, 197, 768]             --
│    │    └─LayerNorm: 3-17              [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-18     [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-19              [1, 197, 768]             1,536
│    │    └─Sequential: 3-20             [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-9           [1, 197, 768]             --
│    │    └─LayerNorm: 3-21              [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-22     [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-23              [1, 197, 768]             1,536
│    │    └─Sequential: 3-24             [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-10          [1, 197, 768]             --
│    │    └─LayerNorm: 3-25              [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-26     [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-27              [1, 197, 768]             1,536
│    │    └─Sequential: 3-28             [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-11          [1, 197, 768]             --
│    │    └─LayerNorm: 3-29              [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-30     [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-31              [1, 197, 768]             1,536
│    │    └─Sequential: 3-32             [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-12          [1, 197, 768]             --
│    │    └─LayerNorm: 3-33              [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-34     [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-35              [1, 197, 768]             1,536
│    │    └─Sequential: 3-36             [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-13          [1, 197, 768]             --
│    │    └─LayerNorm: 3-37              [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-38     [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-39              [1, 197, 768]             1,536
│    │    └─Sequential: 3-40             [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-14          [1, 197, 768]             --
│    │    └─LayerNorm: 3-41              [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-42     [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-43              [1, 197, 768]             1,536
│    │    └─Sequential: 3-44             [1, 197, 768]             4,722,432
│    └─TransformerEncoder: 2-15          [1, 197, 768]             --
│    │    └─LayerNorm: 3-45              [1, 197, 768]             1,536
│    │    └─MultiheadAttention: 3-46     [1, 197, 768]             2,362,368
│    │    └─LayerNorm: 3-47              [1, 197, 768]             1,536
│    │    └─Sequential: 3-48             [1, 197, 768]             4,722,432
├─MLPHead: 1-4                           [1, 10]                   --
│    └─LayerNorm: 2-16                   [1, 768]                  1,536
│    └─Linear: 2-17                      [1, 768]                  590,592
│    └─GELU: 2-18                        [1, 768]                  --
│    └─Linear: 2-19                      [1, 10]                   7,690
==========================================================================================
Total params: 86,396,938
Trainable params: 86,396,938
Non-trainable params: 0
Total mult-adds (Units.MEGABYTES): 173.06
==========================================================================================
Input size (MB): 0.60
Forward/backward pass size (MB): 102.89
Params size (MB): 231.59
Estimated Total Size (MB): 335.08
==========================================================================================
```

* * *

我认为这基本上就是关于视觉 Transformer 架构的所有内容了。如果你在代码中发现了任何错误，请随时评论。

本文所使用的所有代码也都可以在我的 GitHub 仓库中找到。[这里是链接](https://github.com/MuhammadArdiPutra/medium_articles/blob/main/Paper%20Walkthrough%20-%20Vision%20Transformer%20(ViT).ipynb)。

感谢阅读，希望你在今天学到了一些新东西！

* * *

## 参考文献

[1] Alexey Dosovitskiy 等人. 一张图像等于 16×16 个单词：大规模图像识别的 Transformer. Arxiv. [`arxiv.org/pdf/2010.11929`](https://arxiv.org/pdf/2010.11929) [访问日期：2024 年 8 月 8 日].

[2] Haoning Lin 等人. 使用多尺度全卷积网络进行光学遥感图像的海洋语义标注. Research Gate. [`www.researchgate.net/publication/316950618_Maritime_Semantic_Labeling_of_Optical_Remote_Sensing_Images_with_Multi-Scale_Fully_Convolutional_Network`](https://www.researchgate.net/publication/316950618_Maritime_Semantic_Labeling_of_Optical_Remote_Sensing_Images_with_Multi-Scale_Fully_Convolutional_Network) [访问日期：2024 年 8 月 8 日].

[3] 视觉 Transformer. PyTorch. [`pytorch.org/vision/main/models/vision_transformer.html`](https://pytorch.org/vision/main/models/vision_transformer.html) [访问日期：2024 年 8 月 8 日].

* * *

如果你喜欢这篇文章，并且想要学习 OpenCV 和图像处理，请查看我在 Udemy 上的**全面课程：[使用 OpenCV 进行图像处理](https://www.udemy.com/course/image-processing-with-opencv-bahasa-indonesia)**。你将获得实践经验并掌握基本技巧。
