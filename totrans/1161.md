# 使用 Transformer 进行时间序列预测

> 原文：[`towardsdatascience.com/time-series-prediction-with-transformers-2b64478a4cbd`](https://towardsdatascience.com/time-series-prediction-with-transformers-2b64478a4cbd)

自从 [ChatGPT](https://chat.openai.com/) 诞生以来，[大型语言模型](https://en.wikipedia.org/wiki/Large_language_model) (LLMs) 创造了巨大的炒作，甚至那些不在人工智能社区的人也知道。尽管需要理解 [LLMs 本质上只是序列预测模型](https://www.linkedin.com/posts/yann-lecun_i-have-claimed-that-auto-regressive-llms-activity-7045908925660950528-hJGk)，没有任何形式的智能或推理——但取得的结果无疑是极其令人印象深刻的，有些人甚至谈论这是“人工智能革命”的另一步。

对 LLMs 的成功至关重要的是它们的核心理念块，**Transformer**。在这篇文章中，我们将提供在 Pytorch 中使用它们的完整指南，特别关注时间序列预测。感谢您的光临，希望您能享受这次旅程！

![Tim Meyer 在 Unsplash 上的照片](img/b7c5a6d55bb0fc8b8942c8ac1e5de03b.png)

照片由 [Tim Meyer](https://unsplash.com/@timmeyer?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/yellow-chevrolet-coupe-close-up-photography-GIm7wxiAZys?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 上提供

可以争论说，通过 Transformer 解决的所有问题本质上都是时间序列问题。虽然这是真的，但在这里我们将特别关注连续序列和数据——例如预测疾病的传播或预测天气。与自然语言处理（[NLP](https://en.wikipedia.org/wiki/Natural_language_processing)）的突出应用相比，简单地说（如果在这个语境中允许使用这个词——开发一个像 ChatGPT 这样的模型并使其自然工作确实需要许多进一步的优化步骤和技巧）的区别在于连续的输入空间，而 NLP 使用的是离散标记。然而，除了这一点之外，基本构建块是相同的。

在这篇文章中，我们将从（简短的）理论介绍 Transformer 开始，然后转向在 Pytorch 中应用它们。为此，我们将讨论一个选定的例子，即预测正弦函数。我们将展示如何生成这些数据并正确预处理，然后使用 Transformer 来学习如何预测这个函数。稍后，我们将讨论当未来标记不可用时的推理方法，并通过将示例扩展到多维数据来结束这篇文章。

## Transformer 简介

本帖的目标是提供一个完整的实战教程，介绍如何在实际应用中使用 transformers，而不是从理论上介绍和解释这些有趣模型。相反，我想要参考[这篇精彩的文章](http://jalammar.github.io/illustrated-transformer/)和原始论文[1]（我们将在整篇文章中遵循其架构）以获取详细信息。

尽管如此，为了完整性，我们将简要介绍 transformers。Transformers 由编码器和解码器组成。编码器处理输入序列，解码器输出输出序列。一个主要例子是机器翻译，例如从法语翻译成英语：

![作者图片](img/4723c67072be04518b945519a79610ad.png)

作者图片

我们从高级概述开始，然后在第二步中增加细节和理解的层次。

### 概述

输入和输出序列，正如其名所示，由多个值或标记组成。与例如[循环神经网络（RNNs）](https://en.wikipedia.org/wiki/Recurrent_neural_network)（按顺序处理数据）不同，transformers 并行处理所有这些数据（它们的优势之一）。为此，每个标记被编码/嵌入到更高的维度以供后续处理。然后，我们向这个嵌入添加一些位置编码——一种识别元素顺序的方法。这是至关重要的，因为标记是并行处理的——如果没有这个，transformer 将无法理解数据的顺序。

这种表示随后由编码器和解码器处理——它们由简单的、重复的构建块组成：自注意力机制和前馈层。在编码器中，对于每个输入标记，我们关注输入序列中的所有其他标记并生成一个累积值。然后我们通过前馈层处理这个值并重复。解码器类似，但我们现在也关注输入序列中的标记——这意味着有两种类型的注意力：自注意力（解码器—解码器）和交叉注意力（解码器—编码器）。对于第一种模式，我们额外屏蔽未来的标记——这样解码器就不能通过查看未来的标记来“作弊”。

### 深入探讨

现在我们重复这个解释，但在这个过程中添加更多细节。让我们可视化编码器的输入：

![作者图片](img/3548ec9d824791ba9cf3a7df834abf92.png)

作者图片

如上所述，每个输入标记都会被嵌入，并且我们添加位置编码，从而得到编码器的输入。

接下来，让我们看看单个编码器层的内部结构：

![作者图片](img/c7ead98c57598178537398cdf2188227.png)

作者图片

我们看到块自注意力和前馈层。首先，通过自注意力，对于每个标记，我们生成其他标记的压缩表示——其上下文。核心是三个值：（Q）ueries、（K）eys 和（V）alues，这些值是通过当前输入标记的矩阵乘法获得的。给定一个标记作为查询，我们使用所有其他标记的关键值来确定这些分数。然后，我们通过它们的值乘以这些分数，并汇总。

示例：为了计算所有其他标记相对于标记 1 的注意力值，我们为所有其他标记`i`计算`q1 x ki`。然后我们通过值`vi`乘以这些分数（在经过一些省略的正常化后）得到结果处理值`z1`。

现在从视觉上：

![图片由作者提供](img/2a129f0f46f381b0f059f07dc28428b1.png)

图片由作者提供

在实践中，Transformer 使用多头注意力（MHA）——这简单意味着重复上述过程 N 次，并将结果值连接起来。

在此之后，接下来是前馈块，它简单地说是一个处理前一步输出值的全连接层。

这完成了一个编码器块——我们重复这个块多次（原始论文中为 6 次）。

在解码器一侧，我们做的是相同的——即也堆叠由自注意力层和前馈层组成的 M 个解码器层。如前所述，与编码器的区别是：

+   我们还关注最后编码层的所有生成表示。

+   我们在自注意力步骤中屏蔽值。即，在解码标记 i 时，我们不能关注标记 i+1，……，以避免作弊和简单地复制未来的输出。

总体来说，简化形式的完整模型可以可视化如下：

![图片由作者提供](img/57616bc0db26d92d6847295f00c27af9.png)

图片由作者提供

在这些理论基础的基础上，让我们转向在 Pytorch 中使用 Transformer 模型。如果您对某些内容还不是完全清楚，继续阅读可能是有益的——也许看到实际应用可以帮助澄清一些事情。

## Pytorch 中的 Transformer

在本节中，我们将展示如何在 Pytorch 中使用 Transformer——使用可用的[transformer 模块](https://pytorch.org/docs/stable/generated/torch.nn.Transformer.html)。由于模型已经实现，主要的“困难”是预处理输入和输出，并正确使用 Transformer。

### 玩具问题：预测正弦函数

让我们介绍我们将要解决的问题：我们希望训练我们的 Transformer 模型来预测一个有噪声的正弦函数。在本文的结尾，我们将展示如何将其扩展到多维输入和输出。

让我们创建一个名为`sine_generator.py`的脚本，以生成我们的训练数据，并将其保存到磁盘上，以便我们稍后可以加载它（注意：本文的完整代码也在此[repo](https://github.com/hermanmichaels/transformer_example)中提供）：

```py
from pathlib import Path

import numpy as np

def generate_data(data_path: Path, num_steps: int, interval: float = 0.1) -> None:
    x = np.linspace(0, num_steps * interval, num_steps)
    y = np.sin(x) + np.random.normal(0, 0.1, x.shape)

    np.savez(data_path, y=y)

generate_data("data.npz", 1000000)
```

因此，我们生成了 1.000k 个有噪声的正弦曲线数据点，其外观可能如下所示：

![作者图](img/a2e35f18fc1fc781f2de695d71c6e24a.png)

作者图

### 模型

使用 Pytorch 初始化模型实际上非常简单——我们可以直接使用可用的 [Transformer 模型](https://pytorch.org/docs/stable/generated/torch.nn.Transformer.html)，并在我们的代码中这样使用它：

```py
self.transformer = torch.nn.Transformer(nhead=num_heads, num_encoder_layers=num_layers, num_decoder_layers=num_layers, d_model=embed_dim, batch_first=True)
```

如我们所见，我们指定了头数、编码器/解码器层数、我们将要输入到转换器中的嵌入/特征维度，并指定输入/输出从批处理维度开始。

如果我们想要自定义这种行为或只使用模型的部分，可以使用 [编码器](https://pytorch.org/docs/stable/generated/torch.nn.TransformerEncoder.html) 和 [解码器](https://pytorch.org/docs/stable/generated/torch.nn.TransformerDecoder.html) 分别——但就我们的用例而言，完整的转换器就足够了。

### 准备数据

如前所述，本节和下一节可能是关于在实际中使用转换器和使它们“工作”的最有洞察力和相关的部分。首先，我们需要预处理和准备我们的数据，特别是决定输入和输出是什么。

让我们从机器翻译的例子开始：在这个例子中，我们有一个源 (`src`) 和一个目标 (`tgt`) 序列——`src` 是德语的原始句子，`tgt` 是其英文翻译。

编码器的输入是 `src`——即由 N 个标记组成的序列。自然地，一切都是批处理的，所以形状将是 `[bs, N, feat_dim]`（我们将在下一节中介绍特征维度）——你可能需要填充一些句子。

我们期望解码器生成形状为 `[bs, M, feat_dim]` 的 `tgt`。然而，解码器的输入是 `tgt` 向右移动一位——否则解码器可以直接将输入标记传递到每个步骤的输出。以下图形展示了这一点：

![作者图](img/b0d5126f77947bc669774fcf8380fcfb.png)

作者图

因此，在机器翻译和其他 NLP 任务中，解码器从特殊标记开始。

对于我们的例子，我们可以做类似的事情，但在这里我们遵循 [2] 并使用 `src` 的最后一个标记来开始解码器输入。

我们在代码中这样操作：

```py
def split_sequence(
    sequence: np.ndarray, ratio: float = 0.8
) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
    """Splits a sequence into 2 (3) parts, as is required by our transformer
    model.

    Assume our sequence length is L, we then split this into src of length N
    and tgt_y of length M, with N + M = L.
    src, the first part of the input sequence, is the input to the encoder, and we
    expect the decoder to predict tgt_y, the second part of the input sequence.
    In addition we generate tgt, which is tgt_y but "shifted left" by one - i.e. it
    starts with the last token of src, and ends with the second-last token in tgt_y.
    This sequence will be the input to the decoder.

    Args:
        sequence: batched input sequences to split [bs, seq_len, num_features]
        ratio: split ratio, N = ratio * L

    Returns:
        tuple[torch.Tensor, torch.Tensor, torch.Tensor]: src, tgt, tgt_y
    """
    src_end = int(sequence.shape[1] * ratio)
    # [bs, src_seq_len, num_features]
    src = sequence[:, :src_end]
    # [bs, tgt_seq_len, num_features]
    tgt = sequence[:, src_end - 1 : -1]
    # [bs, tgt_seq_len, num_features]
    tgt_y = sequence[:, src_end:]

    return src, tgt, tgt_y
```

### 嵌入、位置编码和掩码

现在我们需要将数据实际输入到转换器中。为此，我们首先需要嵌入我们的输入——即将一维正弦信号映射到更高的维度——即我们在初始化转换器时指定的维度。这里有几种选择，但在这里我们简单地使用一个线性层：

```py
embedding = torch.nn.Linear(
    in_features=in_dim, out_features=embed_dim
)

seq = embedding(seq)
```

接下来，我们需要应用位置编码。这目前不是 Pytorch 的部分，但有一些很好的实现可用，例如甚至在官方文档中：

```py
# Taken from https://pytorch.org/tutorials/beginner/transformer_tutorial.html,
# only modified to account for "batch first".
class PositionalEncoding(torch.nn.Module):
    def __init__(self, d_model: int, dropout: float = 0.1, max_len: int = 5000) -> None:
        super().__init__()
        self.dropout = torch.nn.Dropout(p=dropout)

        position = torch.arange(max_len).unsqueeze(1)
        div_term = torch.exp(
            torch.arange(0, d_model, 2) * (-math.log(10000.0) / d_model)
        )
        pe = torch.zeros(1, max_len, d_model)
        pe[0, :, 0::2] = torch.sin(position * div_term)
        pe[0, :, 1::2] = torch.cos(position * div_term)
        self.register_buffer("pe", pe)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """Adds positional encoding to the given tensor.

        Args:
            x: tensor to add PE to [bs, seq_len, embed_dim]

        Returns:
            torch.Tensor: tensor with PE [bs, seq_len, embed_dim]
        """
        x = x + self.pe[:, : x.size(1)]
        return self.dropout(x)
```

使用这种方法，我们的输入序列被处理如下：

```py
src = self.encoder_embedding(src)
src = self.positional_encoding(src)
```

在解码器端，我们执行相同的步骤，但还生成一个掩码以避免关注未来的时间步：

```py
# Generate mask to avoid attention to future outputs.
# [tgt_seq_len, tgt_seq_len]
tgt_mask = torch.nn.Transformer.generate_square_subsequent_mask(tgt.shape[1])
# Embed decoder input and add positional encoding.
# [bs, tgt_seq_len, embed_dim]
tgt = self.decoder_embedding(tgt)
tgt = self.positional_encoding(tgt)
```

生成的掩码是一个方阵，其中行 i 指定哪些标记 j 允许关注——因此掩码是一个“右移”一个单位的对角矩阵。

### 整合一切

现在，让我们把所有东西放在一起，训练我们的模型并可视化结果。

完整的模型（`model.py`）如下（为了完整地查看，我再次想提到[GitHub 仓库](https://github.com/hermanmichaels/transformer_example)）：

```py
import math

import torch

# Taken from https://pytorch.org/tutorials/beginner/transformer_tutorial.html,
# only modified to account for "batch first".
class PositionalEncoding(torch.nn.Module):
    def __init__(self, d_model: int, dropout: float = 0.1, max_len: int = 5000) -> None:
        super().__init__()
        self.dropout = torch.nn.Dropout(p=dropout)

        position = torch.arange(max_len).unsqueeze(1)
        div_term = torch.exp(
            torch.arange(0, d_model, 2) * (-math.log(10000.0) / d_model)
        )
        pe = torch.zeros(1, max_len, d_model)
        pe[0, :, 0::2] = torch.sin(position * div_term)
        pe[0, :, 1::2] = torch.cos(position * div_term)
        self.register_buffer("pe", pe)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """Adds positional encoding to the given tensor.

        Args:
            x: tensor to add PE to [bs, seq_len, embed_dim]

        Returns:
            torch.Tensor: tensor with PE [bs, seq_len, embed_dim]
        """
        x = x + self.pe[:, : x.size(1)]
        return self.dropout(x)

class TransformerWithPE(torch.nn.Module):
    def __init__(
        self, in_dim: int, out_dim: int, embed_dim: int, num_heads: int, num_layers: int
    ) -> None:
        """Initializes a transformer model with positional encoding.

        Args:
            in_dim: number of input features
            out_dim: number of features to predict
            embed_dim: embed features to this dimension
            num_heads: number of transformer heads
            num_layers: number of encoder and decoder layers
        """
        super().__init__()

        self.positional_encoding = PositionalEncoding(embed_dim)

        self.encoder_embedding = torch.nn.Linear(
            in_features=in_dim, out_features=embed_dim
        )
        self.decoder_embedding = torch.nn.Linear(
            in_features=out_dim, out_features=embed_dim
        )

        self.output_layer = torch.nn.Linear(in_features=embed_dim, out_features=out_dim)

        self.transformer = torch.nn.Transformer(
            nhead=num_heads,
            num_encoder_layers=num_layers,
            num_decoder_layers=num_layers,
            d_model=embed_dim,
            batch_first=True,
        )

    def forward(self, src: torch.Tensor, tgt: torch.Tensor) -> torch.Tensor:
        """Forward function of the model.

        Args:
            src: input sequence to the encoder [bs, src_seq_len, num_features]
            tgt: input sequence to the decoder [bs, tgt_seq_len, num_features]

        Returns:
            torch.Tensor: predicted sequence [bs, tgt_seq_len, feat_dim]
        """
        # if self.train:
        # Add noise to decoder inputs during training
        # tgt = tgt + torch.normal(0, 0.1, size=tgt.shape).to(tgt.device)

        # Embed encoder input and add positional encoding.
        # [bs, src_seq_len, embed_dim]
        src = self.encoder_embedding(src)
        src = self.positional_encoding(src)

        # Generate mask to avoid attention to future outputs.
        # [tgt_seq_len, tgt_seq_len]
        tgt_mask = torch.nn.Transformer.generate_square_subsequent_mask(tgt.shape[1])
        # Embed decoder input and add positional encoding.
        # [bs, tgt_seq_len, embed_dim]
        tgt = self.decoder_embedding(tgt)
        tgt = self.positional_encoding(tgt)

        # Get prediction from transformer and map to output dimension.
        # [bs, tgt_seq_len, embed_dim]
        pred = self.transformer(src, tgt, tgt_mask=tgt_mask)
        pred = self.output_layer(pred)

        return pred
```

主要的训练和测试循环（`main.py`）：

```py
import torch
from torch.utils.data import DataLoader

from model import TransformerWithPE
from utils import (
    load_and_partition_data,
    make_datasets,
    move_to_device,
    split_sequence,
    visualize,
)

BS = 512
FEATURE_DIM = 128
NUM_HEADS = 8
NUM_EPOCHS = 100
NUM_VIS_EXAMPLES = 1
NUM_LAYERS = 2
LR = 0.001

def main() -> None:
    # Load data and generate train and test datasets / dataloaders
    sequences, num_features = load_and_partition_data("data.npz")
    train_set, test_set = make_datasets(sequences)
    train_loader, test_loader = DataLoader(
        train_set, batch_size=BS, shuffle=True
    ), DataLoader(test_set, batch_size=BS, shuffle=False)

    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

    # Initialize model, optimizer and loss criterion
    model = TransformerWithPE(
        num_features, num_features, FEATURE_DIM, NUM_HEADS, NUM_LAYERS
    ).to(device)
    optimizer = torch.optim.Adam(model.parameters(), lr=LR)
    criterion = torch.nn.MSELoss()

    # Train loop
    for epoch in range(NUM_EPOCHS):
        epoch_loss = 0.0
        for batch in train_loader:
            optimizer.zero_grad()

            src, tgt, tgt_y = split_sequence(batch[0])
            src, tgt, tgt_y = move_to_device(device, src, tgt, tgt_y)
            # [bs, tgt_seq_len, num_features]
            pred = model(src, tgt)
            loss = criterion(pred, tgt_y)
            epoch_loss += loss.item()

            loss.backward()
            optimizer.step()

        print(
            f"Epoch [{epoch + 1}/{NUM_EPOCHS}], Loss: "
            f"{(epoch_loss / len(train_loader)):.4f}"
        )

    # Evaluate model
    model.eval()
    eval_loss = 0.0
    with torch.no_grad():
        for idx, batch in enumerate(test_loader):
            src, tgt, tgt_y = split_sequence(batch[0])
            src, tgt, tgt_y = move_to_device(device, src, tgt, tgt_y)

            # [bs, tgt_seq_len, num_features]
            pred = model(src, tgt)
            loss = criterion(pred, tgt_y)
            eval_loss += loss.item()

            if idx < NUM_VIS_EXAMPLES:
                visualize(src, tgt, pred, pred_infer)

    avg_eval_loss = eval_loss / len(test_loader)
    avg_infer_loss = infer_loss / len(test_loader)

    print(f"Eval Loss on test set: {avg_eval_loss:.4f}")

if __name__ == "__main__":
    main()
```

训练 100 个 epoch 后，我们在保留的测试集上可视化生成的预测：

![图由作者](img/1b677ae6dce96a94e17e7084bb1e44ba.png)

图由作者提供

![图由作者](img/2cfd1705e68dcb889728e78013bab999.png)

图由作者提供

在蓝色中，我们可视化了编码器的输入，在绿色中是模型需要继续预测的曲线，在红色中是实际预测。

如我们所见，模型已经成功地学会了预测正弦函数——并且观察模型学习到的去噪能力也很有趣。

### 推理

与变压器相关的一个常见问题是如何进行推理。是的，到目前为止展示的所有代码，我们的模型将很好地训练，并在测试集上产生良好的结果——也就是说，当以真实数据作为编码器/解码器输入（`src`/`tgt`）时，解码器生成的预测将非常接近预期的值（`tgt_y`）。这种方法被称为[教师强制](https://towardsdatascience.com/what-is-teacher-forcing-3da6217fed1c)——但这并不是“真实推理”中发生的事情！

在某个时间点，我们有了所有需要的历史数据，现在想要预测我们的时间序列在未来的演变。自然地，在这种情况下，我们没有解码器的任何输入。

在这个案例中，我们所做的是迭代生成解码器的输出：我们从一个空输出序列开始，其中只有第一个时间步被`src`的最后一个值填充。然后我们运行一个预测步骤，并将第一步生成的输出插入到输出序列的第 2 个位置——以此类推。由于我们正确地掩码了解码器的输入，所以输出序列的其余部分看起来如何（它是空的……）并不重要——解码器不会使用这些标记。

让我们在模型中添加一个`infer`函数，并修改我们的训练循环以在测试集上运行此操作：

```py
def infer(self, src: torch.Tensor, tgt_len: int, tgt: torch.Tensor) -> torch.Tensor:
    """Runs inference with the model, meaning: predicts future values
    for an unknown sequence.
    For this, iteratively generate the next output token while
    feeding the already generated ones as input sequence to the decoder.

    Args:
        src: input to the encoder [bs, src_seq_len, num_features]
        tgt_len (int): _description_ - TODO
        tgt (_type_): _description_

    Returns:
        torch.Tensor: inferred sequence
    """
    output = torch.zeros((src.shape[0], tgt_len + 1, src.shape[2])).to(src.device)
    output[:, 0] = src[:, -1]
    for i in range(tgt_len):
        output[:, i + 1] = self.forward(src, output)[:, i]

    return output[:, 1:]
```

![图由作者](img/fbb49b4a0f1a939cc3bf88a5c795edb2.png)

图由作者提供

![图由作者](img/fbcb979e09e9bc65cddb8e7a3ee550ae.png)

图由作者提供

在黄色中，我们现在绘制了这种迭代方法生成的预测——观察到在这个设置中，模型在预测函数方面也做得很好。

**协变量偏移**

在这个例子中，我们的模型在所有测试任务中都做得很好。然而，推理和与诱导测试分布一起工作有时可能会引起（大）问题。原因在于引入的分布/协变量偏移——我们通过从某个训练分布中采样样本来训练模型，而在运行推理时，模型诱导的分布是不同的。

这在模仿学习领域是一个大问题，其中一个突出的应用是自动驾驶。实际上，早在 20 世纪 90 年代初，就有研究表明，训练后跟随车道线的汽车有时会越界/超出其已知的训练分布[3]。后来，许多工作都解决了这个问题[4, 5]。

在自然语言处理领域，这似乎不会引起问题——而理解为什么对我来说是一个非常有趣的问题。不幸的是，这会超出这篇文章的范围，但一些常见的观点是：语言本质上是多模态的，训练数据量巨大——因此模型永远不会真正“耗尽”分布——而在模仿学习/自动驾驶中，我们通常只能看到良好的驾驶示例，例如在某个车道中心线周围。

这里讨论的例子（预测正弦函数），不是多模态的——但问题可能只是足够简单（或者我们的预测序列太短），以至于发生分布偏移。

因此，我将保持原样，但以讨论当遇到协变量偏移时可以做什么来结束这一节：

+   **使模型不具有自回归性**：模型“耗尽”分布的一个原因是自回归属性，即一个接一个地迭代生成一个数据点。对此的一个简单缓解方法是将模型改为非自回归的，即一次预测所有未来的数据点。例如，可以通过移除解码器，并通过一些全连接层预测`tgt`的所有点来实现。事实上，除了 ChatGPT 之外，还有许多语言模型，如[BERT](https://en.wikipedia.org/wiki/BERT_(language_model))或[LLama](https://ai.meta.com/blog/large-language-model-llama-meta-ai/)——它们使用不同的架构，如仅编码器架构和仅解码器架构（实际上，GPT-3.5 是一个仅解码器架构）。然而，自回归属性是所有（大多数）模型共有的，因此目前这似乎是 LLMs 的一个成功因素。

+   **添加噪声**：这是模仿学习中的一个流行缓解策略，由[5]和[6]推广。在训练过程中，我们故意向数据中添加噪声，使得模型接触到不同的分布。在我们的例子中，向解码器输入添加噪声可能是有帮助的，这样模型就能学会处理不完美的序列。

### 扩展到多维数据

为了总结这篇博客，我们将展示如何扩展我们的模型来处理多模态、多维数据。然而，这仅仅是将输入数据改变并应用相同的模型——因为我们已经设计它能够处理任意数量的输入和输出特征。

我们的数据是多维生成的：我们开始于两个不同频率的正弦曲线（`y1`和`y2`）。然后，我们通过叠加（乘法）这些函数来生成`y3`。

![作者提供的图](img/2c6ebc6be0a06d60d4d3d77818544880.png)

作者提供的图

在这个设置中，我们感兴趣的是预测`y3`。为此，我们将`y1`和`y2`视为辅助变量：我们当然可以直接预测`y3`，但了解`y1`和`y2`可能会帮助我们和模型更好地理解结果函数是如何形成的。

考虑到这一点，我们可以做出关于如何建模的设计选择：

+   我们要么只旨在预测`y3`，将`y1`和`y2`视为外生变量（即来自外部来源）。这种方式，我们需要解码器自己解开`y3`形成复杂关系的谜团——但也将预测简化为我们感兴趣的一个函数。

+   或者，我们可以简单地预测`y1`、`y2`和`y3`的所有值。这样，解码器可能会更好地学习理解`y3`是如何形成的（这通常是有益的——提示：多任务学习）。但我们也浪费了宝贵的编码器容量来学习纯粹是辅助任务的变量。

如同机器学习中的常见情况，没有绝对的对错，答案通常是通过经验找到的。在这里，我们选择了方案 2，因为这不需要对模型进行任何修改。但方案 1 也可以通过最小程度的调整来实现，我邀请大家尝试一下。

对于可视化，为了简单起见，我们只展示了我们感兴趣的变量`y3`：

![作者提供的图](img/374af299afdb510ced9827a5c63d17c8.png)

作者提供的图

![作者提供的图](img/53e59e713412becfc44bd334df96eb4a.png)

作者提供的图

而正如我们所观察到的，我们的 transformer 模型也很好地处理了三维数据。

## 结论

这就带我们来到了本篇博客的结尾。在本文中，我们展示了如何在 Pytorch 中使用 transformer 模型。

首先，我们从理论上介绍了 transformer。然后，我们转向使用 Pytorch 来实际应用它们。为了开始，我们选择了预测噪声正弦函数的简单问题。我们展示了如何在 Pytorch 中初始化一个 transformer，需要什么样的输入和输出形状，以及我们需要应用的其他技术来使其工作（特别是嵌入、位置编码和解码器掩码）。接下来，我们讨论了如何在未来标签不可用的情况下进行“实际”推理，并简要提到了分布偏移的问题。最后，我们展示了如何扩展我们的问题和模型来处理三维数据。

希望你喜欢这篇帖子——感谢阅读！正如所述，你可以在[Github](https://github.com/hermanmichaels/transformer_example)上找到完整的代码。

## 参考文献

[1] 注意力即是全部，2017 ([arXiv](https://arxiv.org/abs/1706.03762))

[2] 用于时间序列预测的深度 Transformer 模型：流感流行案例，2020 ([arXiv](https://arxiv.org/abs/2001.08317))

[3] ALVINN：神经网络中的自主陆地车辆，1988 ([NeurIPS 会议论文](https://proceedings.neurips.cc/paper/1988/file/812b4ba287f5ee0bc9d43bbf5bbe87fb-Paper.pdf))

[4] 将模仿学习和结构化预测简化为无后悔在线学习，2010 ([arXiv](https://arxiv.org/abs/1011.0686))

[5] DART：用于鲁棒模仿学习的噪声注入，2017 ([arXiv](https://arxiv.org/abs/1703.09327))

[6] ChauffeurNet：通过模仿最佳和合成最差来学习驾驶，2018 ([arXiv](https://arxiv.org/abs/1812.03079))
