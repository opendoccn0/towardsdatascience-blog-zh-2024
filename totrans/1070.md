# 使用 GPT 进行文本生成

> 原文：[`towardsdatascience.com/text-generation-with-gpt-092db8205cad`](https://towardsdatascience.com/text-generation-with-gpt-092db8205cad)

![Aaron Burden 在 Unsplash 上的照片](img/1e8ccabb1431542516f62fe1569bc16e.png)

图片由 [Aaron Burden](https://unsplash.com/@aaronburden?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/fountain-pen-on-black-lined-paper-y02jEX_B0O0?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 提供

如果你从事数据科学或机器学习行业，你很可能之前听说过“生成式 AI”这个术语，它指的是能够创建新内容（如文本、图像或音频）的 AI 算法。在这篇文章中，我们将深入探讨生成式 AI 模型之一：GPT 模型。正如你可能已经猜到的，GPT 是 ChatGPT 的基础模型，可以生成文本序列。

具体来说，我们将简要讨论 GPT 模型的微调和文本生成过程。虽然现在有许多现成的库和平台我们可以用来处理这个任务，但它们通常抽象了许多实现细节，让我们对底层实际发生的事情感到好奇。

因此，我们将深入探讨微调和文本生成过程的底层细节。这意味着我们将全面涵盖所有内容，从数据预处理、模型构建、设置损失函数、微调过程，到模型微调后文本生成的逻辑。

那么，无需多言，让我们开始使用我们将用于微调 GPT 模型的数据集！

* * *

## 关于数据集

我们将要使用的数据集是 _**[TED-talk 数据集](https://huggingface.co/datasets/gigant/ted_descriptions)**_，我们可以直接从 HuggingFace Hub 下载。它列出的许可证为 CC-BY 4.0，因此无需担心版权问题。

```py
# Load all necessary libraries
!pip install datasets

import torch
import numpy as np
from torch import nn
from transformers import GPT2Tokenizer, GPT2Config, GPT2Model, GPT2PreTrainedModel
from torch.optim import AdamW
from datasets import load_dataset
from tqdm import tqdm
from torch.nn import functional as F

import matplotlib.pyplot as plt
import numpy as np
%matplotlib inline

device = 'cuda' if torch.cuda.is_available() else 'mps' if torch.backends.mps.is_built() else 'cpu'

dataset = load_dataset("gigant/ted_descriptions")
print(len(dataset['train']))

'''
Output:
5705
'''
```

总共，数据集包含 5705 条条目，每个条目包含一个 TED 事件的 URL（*url*）和描述（*descr*）。为了本文的目的，我们将仅使用 *descr* 部分作为训练数据来微调我们的 GPT 模型。

```py
print(dataset['train'][0])

'''
Output:
{'url': 'https://www.ted.com/talks/jen_gunter_how_your_sense_of_smell_helps_you_savor_flavor',
 'descr': "Eating pizza with a stuffy nose just isn't as satisfying -- 
          and there's a reason for that. Dr. Jen Gunter explains 
          how our ability to smell and taste work together to give us 
          a full sensory experience. So whether you're sniffing 
          the caramelized aroma of coffee, a whiff of trash or 
          a trillion other things, your brain knows exactly what's under 
          your nose. For more on how your body works, tune into her 
          podcast, Body Stuff with Dr. Jen Gunter, from the 
          TED Audio Collective."}
'''
```

在我们将每个描述用作模型微调的训练数据之前，我们需要在描述的末尾添加一个特殊的单词 `<|endoftext|>`。这个特殊单词在推理时间尤其有用，我们将在本文稍后详细讨论这个原因。现在，让我们将 `<|endoftext|>` 添加到数据集中每个描述的末尾。

```py
text_corpus = [f"{txt} <|endoftext|>" for i, txt in enumerate(dataset['train']['descr']) if txt != '']
print(text_corpus[0])

'''
Output:
Eating pizza with a stuffy nose just isn't as satisfying -- 
and there's a reason for that. Dr. Jen Gunter explains how our 
ability to smell and taste work together to give us a full 
sensory experience. So whether you're sniffing the caramelized aroma 
of coffee, a whiff of trash or a trillion other things, 
your brain knows exactly what's under your nose. For more on 
how your body works, tune into her podcast, Body Stuff with 
Dr. Jen Gunter, from the TED Audio Collective. <|endoftext|>
''' 
```

那就是我们数据集所需的所有内容！现在让我们继续进行分词过程。

* * *

## GPT 分词

我们的 GPT 模型，就像任何其他语言模型一样，不能直接处理原始文本作为输入。因此，我们需要将我们的文本输入转换为模型可以处理的数值特征。这个过程被称为分词。

![作者提供的图片](img/5e63ef2612cdbe2a8e332510f4599bbb.png)

图片由作者提供

有几种标记化方法。例如，BERT 使用 SentencePiece 方法对输入文本进行标记化，而 GPT 模型采用 BPE 方法。

BPE 代表字节对编码，这种方法将我们的文本转换为子词级别的数值特征，允许一个词可能具有多个标记。

要使用 BPE，我们首先需要收集我们训练数据中所有可用的单词。接下来，这种标记化方法将迭代地将可用单词中最频繁的字符配对，直到达到我们事先设置的预期词汇量。我们不会深入探讨这个标记化过程，因为这不是本文的主要焦点。然而，如果您想更详细地了解 BPE，您可以在[这里](https://huggingface.co/learn/nlp-course/chapter6/5?fw=pt)找到更多信息。

在实践中，我们可以使用 HuggingFace 上可用的 GPT 分词器轻松实现 BPE。下面是加载分词器的代码。

```py
tokenizer = GPT2Tokenizer.from_pretrained('gpt2', pad_token='<|pad|>') 
```

任何标记化方法，包括 GPT 分词器，在训练语言模型时都使用三个特殊标记：

+   `bos_token`：用于指示序列开头的特殊标记

+   `eos_token`：用于指示序列结束的特殊标记

+   `pad_token`：用于填充的特殊标记

默认情况下，GPT 分词器使用特殊标记`<|endoftext|>`来表示`bos_token`和`eos_token`，而`pad_token`被设置为可选，默认值为*None*。是否将`pad_token`分配给专用标记取决于我们的数据预处理方法。在本文中，我们将使用填充作为我们数据预处理方法的一部分来微调我们的 GPT 模型，您将在后面的部分中看到。因此，我们应该将`pad_token`分配给一个名为`<|pad|>`的专用标记，如您在上面的代码中看到的，我们已将`pad_token`分配给一个名为`<|pad|>`的专用标记。

现在我们已经初始化了分词器，我们可以开始对输入序列进行标记化过程。假设我们有以下序列：

```py
today is a beautiful day <|endoftext|><|endoftext|><|pad|><|pad|><|pad|>
```

我们可以使用以下代码对其进行标记化：

```py
inp_text = "today is a beautiful day <|endoftext|><|endoftext|><|pad|><|pad|><|pad|>"

tokenized_inp_text = tokenizer(inp_text)['input_ids']
print(tokenized_inp_text)

'''
Output:
[40838, 318, 257, 4950, 1110, 220, 50256, 50256, 50257, 50257, 50257]
''' 
```

如您所见，特殊标记具有特定的值：`<|endoftext|>`将被转换为 50256，而`<|pad|>`将被转换为 5027。这个标记化序列将成为我们在微调过程中的 GPT 模型的输入。

如果您愿意，我们还可以使用以下方法将标记化结果解码回我们的原始序列：

```py
print(' '.join(tokenizer.convert_ids_to_tokens(tokenized_inp_text)))

'''
Output:
today Ġis Ġa Ġbeautiful Ġday Ġ <|endoftext|> <|endoftext|> <|pad|> <|pad|> <|pad|>
''' 
```

* * *

## GPT 模型

GPT 代表 Transformer 的生成预训练模型。仅从其名称来看，您可能已经猜到著名的 Transformer 架构是这个模型的骨架。Transformer 架构中最关键的组件之一是 Transformer 层。本质上，一个 Transformer 层由以下组件组成：

1.  **注意力层**：这个层是 Transformer 架构中的基本组件，允许模型捕捉输入序列的语义意义。

1.  **残差和归一化层**：这一层有助于在模型训练过程中加快收敛速度。在 Transformer 层中，有两个这样的层。

1.  **前馈层**：一个常规的自连接神经网络层，位于第一和第二残差与归一化层之间。

![图片由作者提供](img/69c11eb29471477dec665420377fcf33.png)

图片由作者提供

GPT 模型由多个这种 Transformer 层堆叠组成，并附带多个变体和演变。

第一个 GPT 模型是在 2018 年由 OpenAI 推出的，而最新版本 GPT-4 则在 2023 年出现。GPT 的每个版本都比前一个版本有所改进，以下是 GPT 模型演变的概述：

+   **GPT-1**：这是由 OpenAI 在 2018 年推出的第一个 GPT 模型，拥有 117 个参数和 12 层 Transformer 层。

+   **GPT-2**：OpenAI 在 2019 年推出，作为 GPT-1 的改进版本，并附带几个变体。其参数范围从 1.17 亿到 15 亿，Transformer 层从 12 层到 48 层。

+   **GPT-3**：于 2020 年推出，作为 GPT-2 的改进版本，GPT-3 还具有几个变体。其参数范围从 1.25 亿到 1750 亿，Transformer 层从 12 层到 96 层。

+   **GPT-3.5**：OpenAI 推出，作为 GPT-3 的改进版本，并针对对话聊天进行了优化。在这个版本中，GPT-3 模型通过结合人类反馈强化学习（RLHF）来提高其生成文本和响应的鲁棒性。

+   **GPT-4**：作为 GPT-3 和 GPT-3.5 的改进版本，于 2023 年推出，这是 GPT 系列中最最新和最先进的模型。该模型的详细架构本身尚不为人知，但估计其参数数量达到万亿级别。

我们现在明白，GPT 模型由多个 Transformer 层堆叠组成。然而，当我们检查其架构时，GPT 模型看起来与其他基于 Transformer 的模型（如 BERT）非常相似。像 GPT 一样，BERT 也由多个 Transformer 层堆叠组成。

现在，问题来了：GPT 与其他基于 Transformer 的模型（如 BERT）有何不同？一个显著的区别是，GPT 是基于 Transformer 解码器的模型，而其他为文本分类、命名实体识别（NER）或问答等任务设计的模型则是基于 Transformer 编码器的。

在像 BERT 这样的基于 Transformer 编码器的模型中，Transformer 层堆叠中的注意力层以双向方式运行。这意味着它可以考虑整个输入序列，从第一个标记到最后一个标记，以确定特定标记的上下文。

![图片由作者提供](img/914167dcf55fc30af49d78523fe5d212.png)

图片由作者提供

注意力层的双向特性使得模型能够根据整个输入序列确定每个标记的上下文。这种特性使得该模型在文本分类方面很有用，例如确定评论的情感。

另一方面，在基于 Transformer-decoder 的模型如 GPT 中，注意力层以单向方式运行。这意味着在确定特定位置标记的上下文时，应仅考虑前导标记。

![Image by author](img/4f05138dbc785ce1af28d3644f9f9668.png)

Image by author

这种特性使得 GPT 模型具有自回归能力：它可以根据先前标记的上下文一次生成一个标记。

GPT 模型的上下文大小取决于版本。例如，GPT-1 模型的上下文大小为 512 个标记，GPT-2 为 1024，GPT-3 为 4096。这意味着例如 GPT-3 模型使用最多 4096 个前导标记来预测特定位置的标记。

既然我们已经讨论了理论，让我们深入了解微调 GPT 模型的实际过程！

由于 GPT-3、GPT-3.5 和 GPT-4 没有开源，并且它们的体积太大，不适合个人机器使用，因此我们将专注于使用 GPT-2 模型。这个模型由 OpenAI 开源，并在 HuggingFace 上可供我们使用。然而，我们将在下一节中讨论的微调和文本生成概念适用于任何 GPT 模型的变体。

![Image by author](img/3fc7914a9247b0b24e0c1e994158b0fe.png)

Image by author

如上图所示，GPT-2 模型有几个变体。GPT-2 小模型包含 12 层 Transformer-decoder，而超大模型包含 48 层 Transformer-decoder。

为了使一切尽可能简单并加快微调过程，我们将使用 GPT-2 小模型。

如上所述，该模型由 12 层 Transformer-decoder 组成，最后一层将为每个标记输出一个大小为 768 的向量嵌入。为了将这个向量嵌入映射到实际输出（下一个标记预测），我们需要在 Transformer-decoder 层的最后一层之上添加一个线性层。线性层的输出应等于 GPT-2 模型的词汇量大小，在我们的例子中是 50,258。

让我们借助 HuggingFace 库定义模型架构

```py
class GPT2_Model(GPT2PreTrainedModel):

    def __init__(self, config):

        super().__init__(config)

        self.transformer = GPT2Model.from_pretrained('gpt2')
        tokenizer = GPT2Tokenizer.from_pretrained('gpt2', pad_token='<|pad|>')

        # this is necessary since we add a new unique token for pad_token
        self.transformer.resize_token_embeddings(len(tokenizer))

        self.lm_head = nn.Linear(config.n_embd, len(tokenizer), bias=False)

    def forward(self, input_ids, attention_mask=None, token_type_ids=None):

        x = self.transformer(input_ids, attention_mask=attention_mask, token_type_ids=token_type_ids)[0]
        x = self.lm_head(x)

        return x
```

* * *

## GPT 模型微调

在本节中，我们将对上一节准备的 TED 数据集进行微调我们的 GPT-2 模型。第一步是定义 DataLoader 类以批量加载数据。然而，如果我们旨在批量加载数据，有一个重要的考虑因素：每个批次中的数据必须具有相同的序列长度。

我们训练数据中的每个描述文本长度不一，这是我们必须要解决的问题。一种解决方法是，在分词过程中应用`max_len`参数，确保序列长度超过`max_len`的文本将被截断到`max_len`。

为了设置一个合适的`max_len`参数值，让我们可视化我们数据集的序列长度分布。

```py
tokenized_inp_len = [len(tokenizer(txt)['input_ids']) for txt in text_corpus]

np.random.seed(42)
x = np.asarray(tokenized_inp_len)

plt.hist(x, density=False, bins=10)  
plt.ylabel('Count')
plt.xlabel('Token Length')
```

![作者图片](img/382cb20214066edc9356aad1183afa01.png)

作者图片

我们观察到，我们的大部分文本（如果不是全部）都少于 256 个标记。因此，我们可以将我们的`max_len`参数设置为 256。如果序列长度小于 256，那么该序列将使用我们在上一节中定义的填充标记进行填充，直到达到`max_len`。

让我们为我们的数据集创建一个批处理训练的数据加载器类。

```py
class TedDataset(torch.utils.data.Dataset):

  def __init__(self, input_data, tokenizer, gpt2_type="gpt2", max_length=256):

    self.texts = [tokenizer(data, truncation=True, max_length=max_length, padding="max_length", return_tensors="pt")
                    for data in input_data]

  def __len__(self):
    return len(self.texts)

  def __getitem__(self, idx):
    return self.texts[idx]
```

在我们微调模型之前，我们还需要进行一个步骤：定义损失函数。

对于损失函数，我们将使用标准的交叉熵损失函数，因为我们可以将下一个标记预测任务框架化为一个多类分类问题。这意味着给定一个输入标记，我们希望模型预测我们词汇表中最有可能出现的标记作为下一个标记来补充我们的输入标记。

为了训练一个用于下一个标记预测的模型，我们可以将我们的文本输入按顺序作为训练数据。例如，让我们考虑一个输入文本‘*这是文本*’，它包含四个单词。我们可以通过逐个单词地顺序移动文本将其拆分为三个训练数据，并使用下一个单词作为标签，如下面的图像所示。

![作者图片](img/304c63992e3d786466f7f270e30ed5c4.png)

![作者图片](img/382cb20214066edc9356aad1183afa01.png)

下面的代码在标记级别上执行与上述描述相同的逻辑。

```py
class CrossEntropyLossFunction(nn.Module):

    def __init__(self):

        super(CrossEntropyLossFunction, self).__init__()
        self.loss_fct = nn.CrossEntropyLoss()

    def forward(self, lm_logits, labels):

        shift_logits = lm_logits[..., :-1, :].contiguous()
        shift_labels = labels[..., 1:].contiguous()

        loss = self.loss_fct(shift_logits.view(-1, shift_logits.size(-1)), shift_labels.view(-1))

        return loss
```

现在我们可以微调我们的模型。

微调我们的 GPT-2 模型的训练脚本是一个标准的 PyTorch 脚本，你可能在许多教程中已经遇到过。然而，即使有 GPU 加速，训练我们的 GPT-2 模型也需要几个小时，以便在推理时间生成有意义的文本。

因此，你可以在训练过程中实施一些步骤，例如每 4 或 5 个 epoch 保存一次模型，以防在微调过程中出现错误。

如果你愿意，你也可以直接在这里[下载模型权重](https://example.org)并直接用于推理。

```py
def train(model, tokenizer, train_data, epochs, learning_rate, epsilon=1e-8):

    train = TedDataset(train_data, tokenizer)
    train_dataloader = torch.utils.data.DataLoader(train, batch_size=2, shuffle=True)

    optimizer = AdamW(model.parameters(),
                  lr = learning_rate,
                  eps = epsilon
                )
    criterion = CrossEntropyLossFunction().to(device)
    model = model.to(device)

    best_loss = 1000

    for epoch_i in range(0, epochs):

        total_train_loss = 0
        total_val_loss = 0
        for train_input in tqdm(train_dataloader):

            mask = train_input['attention_mask'].to(device)
            input_id = train_input['input_ids'].to(device)

            outputs = model(input_id,
                            attention_mask = mask,
                            token_type_ids=None
                            )

            loss = criterion(outputs, input_id)

            batch_loss = loss.item()
            total_train_loss += batch_loss

            loss.backward()
            optimizer.step()
            model.zero_grad()

        avg_train_loss = total_train_loss / len(train_dataloader)

        print(f"Epoch: {epoch_i}, Avg train loss: {np.round(avg_train_loss,2)}")

epochs = 35
learning_rate = 1e-5
configuration = GPT2Config()
gpt_model = GPT2_Model(configuration).to(device)

train(gpt_model, tokenizer, text_corpus, epochs, learning_rate)
```

* * *

## GPT 模型文本生成

现在我们已经微调了我们的模型，我们可以使用它来生成听起来像 TED 描述的文本，正如我们在训练数据中所展示的那样。为了使用 GPT 模型进行文本生成，我们需要了解几个步骤，我们将在本节中介绍这些步骤。

简而言之，我们 GPT 模型的输出是一个向量，其大小等于我们预先设置的词汇表大小。在我们的例子中，Hugging Face 中的 GPT-2 的 BPE 标记化已经训练了一个词汇表大小为 50,257，并且我们添加了一个特殊标记用于填充，使最终的词汇表大小达到 50,258。

在 Softmax 函数的帮助下，我们 GPT 模型的输出代表了在给定前一个标记的情况下，词汇表中每个标记作为下一个标记的概率。

![图片由作者提供](img/dfd9146fe63c342847e94a021fb2577c.png)

图片由作者提供

最后，我们将选择概率最高的标记作为预测。

现在，让我们更深入地探讨使用我们的 GPT 模型实现文本生成的实现过程。

默认情况下，GPT 模型不会停止生成新标记。因此，我们需要指定我们想要生成的最大标记数。

```py
max_new_tokens = 100
for _ in range(max_new_tokens):
```

除了指定模型生成的最大标记数之外，我们还需要添加一个约束，即一旦模型将`<|endoftext|>`标记作为下一个标记预测选中，模型就应该停止生成新的标记。这就是为什么在微调过程之前，我们需要将`<|endoftext|>`附加到每个训练数据末尾的原因。这个特殊标记将作为我们的 GPT 模型应该停止生成新标记的信号。

```py
max_new_tokens = 100
for _ in range(max_new_tokens):
  if idx[:,-1].item() != tokenizer.encode(tokenizer.eos_token)[0]:
      pass
  else:
      break
```

GPT 模型可以接受数千个前导标记作为上下文，但在我们的情况下，由于我们的文本最大序列长度为 256，因此我们可以将上下文大小设置为 256。这意味着我们的 GPT 模型将只使用最多 256 个前导标记作为上下文来预测下一个标记。

```py
max_new_tokens = 100
context_size = 256

for _ in range(max_new_tokens):
  if idx[:,-1].item() != tokenizer.encode(tokenizer.eos_token)[0]:
      # crop idx to the last block_size tokens
      idx_cond = idx[:, -context_size:]
  else:
      break
```

现在我们获取模型预测。通过使用 Softmax 函数，我们将得到词汇表中每个标记作为下一个标记的概率。

```py
max_new_tokens = 100
context_size = 256

for _ in range(max_new_tokens):
  if idx[:,-1].item() != tokenizer.encode(tokenizer.eos_token)[0]:
      # crop idx to the last block_size tokens
      idx_cond = idx[:, -context_size:]
      # get the predictions
      logits = model(idx_cond)
      # focus only on the last time step
      logits = logits[:, -1, :]
      # apply softmax to get probabilities
      probs = F.softmax(logits, dim=-1)
  else:
      break
```

我们当然可以选择概率最高的标记作为输出。然而，这会导致文本生成过于确定。我们不希望模型每次在上下文为“我 *有一个新的”时总是预测单词“*车*”。我们需要模型能够生成各种各样、却又真实存在的单词。

有几种方法可以用来避免在实际文本生成中的确定性。首先，我们使用称为`top_p`的方法。这是一种模型选择尽可能少的标记的方法，这些标记的累积概率占我们预先设置的参数***p***的一定比例。例如，如果我们设置`top_p`为 0.95，那么我们的模型将选择累积概率占概率质量 95%的最小标记数。

![图片由作者提供](img/08946d283ee47424536f4a2b5fb2d6cb.png)

图片由作者提供

要实现`top_p`，我们首先对 GPT 输出的概率进行排序。然后，我们计算其累积概率，并应用过滤器，只考虑累积概率占概率质量 95%的输出。

```py
max_new_tokens = 100
context_size = 256
top_p = 0.95

for _ in range(max_new_tokens):
  if idx[:,-1].item() != tokenizer.encode(tokenizer.eos_token)[0]:
      # crop idx to the last block_size tokens
      idx_cond = idx[:, -context_size:]
      # get the predictions
      logits = model(idx_cond)
      # focus only on the last time step
      logits = logits[:, -1, :]
      # apply softmax to get probabilities
      probs = F.softmax(logits, dim=-1)
      # sort probabilities in descending order
      sorted_probs, indices = torch.sort(probs, descending=True)
      # compute cumsum of probabilities
      probs_cumsum = torch.cumsum(sorted_probs, dim=1)
      # choose only top_p tokens
      sorted_probs, indices = sorted_probs[:, :probs_cumsum[[probs_cumsum < top_p]].size()[0] + 1], indices[:, :probs_cumsum[[probs_cumsum < top_p]].size()[0] +1]
  else:
      break 
```

我们可以将`top_p`方法与另一种称为`top_k`的方法结合起来，其中模型将只考虑概率最高的前***k***个标记。我们需要提前设置这个***k***参数。

![作者图片](img/f3ab572090a66f680845690124ad3da7.png)

作者图片

```py
max_new_tokens = 100
context_size = 256
top_p = 0.95
top_k = 10

for _ in range(max_new_tokens):
  if idx[:,-1].item() != tokenizer.encode(tokenizer.eos_token)[0]:
      # crop idx to the last block_size tokens
      idx_cond = idx[:, -context_size:]
      # get the predictions
      logits = model(idx_cond)
      # focus only on the last time step
      logits = logits[:, -1, :]
      # apply softmax to get probabilities
      probs = F.softmax(logits, dim=-1)
      # sort probabilities in descending order
      sorted_probs, indices = torch.sort(probs, descending=True)
      # compute cumsum of probabilities
      probs_cumsum = torch.cumsum(sorted_probs, dim=1)
      # choose only top_p tokens
      sorted_probs, indices = sorted_probs[:, :probs_cumsum[[probs_cumsum < top_p]].size()[0] + 1], indices[:, :probs_cumsum[[probs_cumsum < top_p]].size()[0] +1]
      # choose only top_k tokens
      sorted_probs, indices = sorted_probs[:,:top_k], indices[:,:top_k]
  else:
      break
```

With the application of `top_k` and `top_p`, instead of having to consider all of the tokens in our vocabulary, we will only end up with a small number of promising tokens to consider as the next token. The next step involves recalculating the softmax for this refined set of promising tokens and then randomly selecting one of them as the next token.

```py
max_new_tokens = 100
context_size = 256
top_p = 0.95
top_k = 10

for _ in range(max_new_tokens):
  if idx[:,-1].item() != tokenizer.encode(tokenizer.eos_token)[0]:
      # crop idx to the last block_size tokens
      idx_cond = idx[:, -context_size:]
      # get the predictions
      logits = model(idx_cond)
      # focus only on the last time step
      logits = logits[:, -1, :]
      # apply softmax to get probabilities
      probs = F.softmax(logits, dim=-1)
      # sort probabilities in descending order
      sorted_probs, indices = torch.sort(probs, descending=True)
      # compute cumsum of probabilities
      probs_cumsum = torch.cumsum(sorted_probs, dim=1)
      # choose only top_p tokens
      sorted_probs, indices = sorted_probs[:, :probs_cumsum[[probs_cumsum < top_p]].size()[0] + 1], indices[:, :probs_cumsum[[probs_cumsum < top_p]].size()[0] +1]
      # choose only top_k tokens
      sorted_probs, indices = sorted_probs[:,:top_k], indices[:,:top_k]
      # sample from the distribution
      sorted_probs = F.softmax(sorted_probs, dim=-1)
      idx_next = indices[:, torch.multinomial(sorted_probs, num_samples=1)].squeeze(0)
  else:
      break
```

现在我们有了下一个标记的预测，我们需要将其附加到当前上下文中，以形成预测下一个标记的更新上下文。

```py
max_new_tokens = 100
context_size = 256
top_p = 0.95
top_k = 10

for _ in range(max_new_tokens):
  if idx[:,-1].item() != tokenizer.encode(tokenizer.eos_token)[0]:
      # crop idx to the last block_size tokens
      idx_cond = idx[:, -context_size:]
      # get the predictions
      logits = model(idx_cond)
      # focus only on the last time step
      logits = logits[:, -1, :]
      # apply softmax to get probabilities
      probs = F.softmax(logits, dim=-1)
      # sort probabilities in descending order
      sorted_probs, indices = torch.sort(probs, descending=True)
      # compute cumsum of probabilities
      probs_cumsum = torch.cumsum(sorted_probs, dim=1)
      # choose only top_p tokens
      sorted_probs, indices = sorted_probs[:, :probs_cumsum[[probs_cumsum < top_p]].size()[0] + 1], indices[:, :probs_cumsum[[probs_cumsum < top_p]].size()[0] +1]
      # choose only top_k tokens
      sorted_probs, indices = sorted_probs[:,:top_k], indices[:,:top_k]
      # sample from the distribution
      sorted_probs = F.softmax(sorted_probs, dim=-1)
      idx_next = indices[:, torch.multinomial(sorted_probs, num_samples=1)].squeeze(0)
      # append new token ids
      idx = torch.cat((idx, idx_next), dim=1)
  else:
      break
```

我们可以将上面所做的一切步骤封装成一个函数。

```py
def generate(idx, max_new_tokens, context_size, tokenizer, model, top_k=10, top_p=0.95):

        for _ in range(max_new_tokens):
            if idx[:,-1].item() != tokenizer.encode(tokenizer.eos_token)[0]:
                # crop idx to the last block_size tokens
                idx_cond = idx[:, -context_size:]
                # get the predictions
                logits = model(idx_cond)
                # focus only on the last time step
                logits = logits[:, -1, :]
                # apply softmax to get probabilities
                probs = F.softmax(logits, dim=-1)
                # sort probabilities in descending order
                sorted_probs, indices = torch.sort(probs, descending=True)
                # compute cumsum of probabilities
                probs_cumsum = torch.cumsum(sorted_probs, dim=1)
                # choose only top_p tokens
                sorted_probs, indices = sorted_probs[:, :probs_cumsum[[probs_cumsum < top_p]].size()[0] + 1], indices[:, :probs_cumsum[[probs_cumsum < top_p]].size()[0] +1]
                # choose only top_k tokens
                sorted_probs, indices = sorted_probs[:,:top_k], indices[:,:top_k]
                # sample from the distribution
                sorted_probs = F.softmax(sorted_probs, dim=-1)
                idx_next = indices[:, torch.multinomial(sorted_probs, num_samples=1)].squeeze(0)
                # append new token ids
                idx = torch.cat((idx, idx_next), dim=1)
            else:
                break

        return idx
```

让我们生成一些 TED 描述。假设我们给我们的模型一个提示文本‘*人工智能将如何影响*’作为上下文。我们可以使用以下代码生成预测文本。

```py
gpt_model.eval()

prompt = "How will AI impact"
generated = torch.tensor(tokenizer.encode(prompt)).unsqueeze(0)
generated = generated.to(device)

sample_outputs = generate(generated,
                         max_new_tokens=100,
                         context_size=256,
                         tokenizer=tokenizer,
                         model=gpt_model,
                         top_k=10,
                         top_p=0.95)

for i, sample_output in enumerate(sample_outputs):
    print(f"{tokenizer.decode(sample_output, skip_special_tokens=True)}")
```

Cherry picking a little bit, below are a couple of examples of the text generated by the GPT-2 model after it has been trained for 35 epochs:

> 人工智能将如何影响世界？在这场引人深思的演讲中，未来学家胡安·恩里克兹提出了一种将科学与设计相结合的智能生命愿景——并论证了全球化以及人工智能解决公平、透明和可持续问题的必要性。

* * *

> 人工智能将如何影响我们的生活？在一场充满反乌托邦含义的演讲中，人工智能专家斯蒂芬·霍金提出了一些雄心勃勃的人工智能研究，一些现实的威胁以及一些现实可行的方法，我们可以帮助使未来的 AI 比我们更聪明、更好。

* * *

## 结论

在这篇文章中，我们学习了如何微调 GPT 模型以及如何使用它根据预先提供的上下文生成文本。我希望这篇文章能帮助你开始使用 GPT！

由于 GPT 模型具有生成文本的能力，我们还可以将其用于更高级的应用，例如聊天机器人，其中模型应根据提供的问题生成答案。

As usual, you can find the notebook containing all the code demonstrated in this article at _**[这个链接](https://github.com/marcellusruben/medium-resources/blob/main/GPT2_TextGeneration/GPT_2_Medium.ipynb)**_.
