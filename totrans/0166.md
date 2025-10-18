# BERT – 直观且全面解释

> 原文：[`towardsdatascience.com/bert-intuitively-and-exhaustively-explained-48a24ecc1c8a`](https://towardsdatascience.com/bert-intuitively-and-exhaustively-explained-48a24ecc1c8a)

在这篇文章中，我们将讨论“从 Transformer 获取的双向编码器表示”（BERT），这是一个旨在理解语言的模型。虽然 BERT 与 GPT 等模型类似，但 BERT 的重点是理解文本，而不是生成文本。这在各种任务中很有用，比如评估产品评论的积极程度，或者预测问题的答案是否正确。

在我们深入探讨 BERT 之前，我们将简要讨论 Transformer 架构，它是 BERT 的直接灵感来源。利用这种理解，我们将深入探讨 BERT，讨论它是如何构建和训练的，以及如何通过利用对语言的普遍理解来解决各种问题。最后，我们将从头开始创建一个 BERT 模型，并使用它来预测产品评论是正面还是负面。

**这篇文章对谁有用？** 任何想要全面理解 AI 最前沿状态的人。

**这篇文章的难度如何？** 文章的前部分对所有水平的读者都易于理解，而涉及从头开始实现的后续部分则相对高级。根据需要提供补充资源。

**先决条件：** 在阅读实现部分之前，我强烈建议您了解 PyTorch 的基本概念。您可以在以下链接了解更多关于 PyTorch 的信息：

> [**AI 初学者指南 – 直观且全面解释**](https://towardsdatascience.com/ai-for-the-absolute-novice-intuitively-and-exhaustively-explained-7b353a31e6d7)

对 Transformer 和多头自注意力机制的理解可能对后续章节有所帮助，但不是必需的。

## Transformer 简述

到目前为止，我已经详细介绍了 Transformer 和其衍生架构。

* * *

> [**Transformer – 直观且全面解释**](https://towardsdatascience.com/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)
> 
> [**多头自注意力机制 – 手动实现**](https://towardsdatascience.com/multi-headed-self-attention-by-hand-d2ce1ae031db)
> 
> [**GPT – 直观且全面解释**](https://towardsdatascience.com/gpt-intuitively-and-exhaustively-explained-c70c38e87491)
> 
> [**Flamingo – 直观且全面解释**](https://towardsdatascience.com/flamingo-intuitively-and-exhaustively-explained-bf745611238b)

* * *

让我们回顾一下重点。

在其最基本的形式中，Transformer 是一种“编码器/解码器”风格的模型。当你将某物放入 Transformer 中时，编码器会将输入总结成一些意义丰富且抽象的表示，解码器使用这些表示来生成输出。

![编码器-解码器风格模型的核心思想。编码器将输入转换为某种抽象表示，并将其传递给解码器以进行生成。在这个特定的例子中，编码器和解码器一起工作，将英语短语翻译成法语。详情请见我的关于 transformers 的文章。](img/9a1686fcdea65c0cce3ac665c3803bdf.png)

编码器-解码器风格模型的核心思想。编码器将输入转换为某种抽象表示，并将其传递给解码器以进行生成。在这个特定的例子中，编码器和解码器一起工作，将英语短语翻译成法语。详情请见[我的关于 transformers 的文章](https://towardsdatascience.com/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)。

Transformer 使用各种 AI 构建块来完成这个过程，这可以从其架构图中看出。

![The transformer diagram. source](img/d9282add8ccb4b25acb61756cefd6ce6.png)

Transformer 图。[来源](https://arxiv.org/pdf/1706.03762.pdf)

首先，输入嵌入将单词转换为向量。这把难以进行数学运算的单词转换成更容易进行数学运算的数字。

![Word to vector embedding. From my article on transformers.](img/b3677d529f0b311c2b20da6adb094a67.png)

词到向量嵌入。详情请见[我的关于 transformers 的文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)。

然后，我们创建与每个输入位置相对应的向量，并将这些位置向量添加到词向量中。因此，每个结果向量都包含关于词及其位置的信息。

![根据其位置，向词向量中添加不同值的不同向量。详情请见我的关于 transformers 的文章。](img/4a5cc7980511dc22c626c940c207e6e1.png)

不同位置的不同值向量被添加到词向量中。详情请见[我的关于 transformers 的文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)。

对输入短语应用了称为多头自注意力的过程。这个相对复杂的操作在很大程度上是 transformer 的标志性特征。我们将在稍后详细讨论，但到目前为止，我们只能说多头自注意力机制使得输入序列中的每个词都与输入序列中的每个其他词进行交互。输出是对输入的抽象且意义丰富的表示。

![多头自注意力允许输入与自身交互，创建一个代表整个输入的复杂矩阵。详情请见我的关于 transformers 的文章。](img/93142e0ee4bad54452cb331f20c562a3.png)

多头自注意力允许输入与自身交互，创建一个复杂的矩阵，代表整个输入。来自[我的关于变换器的文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)。

多头自注意力机制是一个复杂的操作。为了使模型训练更容易，一些较老和简单的输入结构被添加到注意力机制的输出中，以保留一些这种简单表示。这被称为跳连接。

![跳连接的概念图。来自我的关于变换器的文章。](img/7ff681f93bd9679d8023369b9270e209.png)

跳连接的概念图。来自[我的关于变换器的文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)。

然后，这些可能分布得非常广泛的价值，通过一个称为“归一化”的过程被压缩成一个合理的分布。在注意力机制之后，神经网络被应用于数据。

整个过程产生了一个与输入形状相似但更加复杂和抽象的输出。

![编码器的任务是代表输入以最优方式供解码器使用。解码器的任务是生成输出。来自我的关于变换器的文章。](img/224194db81300557f44d00dfb9349f82.png)

编码器的任务是代表输入以最优方式供解码器使用。解码器的任务是生成输出。来自[我的关于变换器的文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)。

“解码器”本质上与编码器具有相同的核心组件，但其目标不同。当编码器将输入上下文化成编码时，解码器使用编码来构建输出。

简而言之，这就是变换器。我们省略了很多内容，如果你想要了解更多，可以自由地查看一些链接。不过，现在我们可以开始深入挖掘 BERT 的核心思想。

## 编码器与解码器风格模型

原始的变换器像烟花一样点燃了人工智能。从它作为英语到法语翻译模型的朴素起点，它已经扩展成为价值数十亿美元产业的基石。当变换器被发明时，它继承了当时机器学习的许多流行概念化。特别是，将语言建模视为“序列到向量到序列”的任务。

![不同类型序列建模的一些应用的概念图。序列到序列可能是指预测文本的下一个单词以完成文本。序列到向量可能是指评估客户对评论的满意度。向量到序列可能是指将图像压缩成向量，并要求模型以文本序列的形式描述该图像。序列到向量到序列可能是指文本翻译，其中你需要理解一个句子，将其压缩成某种表示，然后在不同的语言中构建该压缩表示的翻译。来自我的关于变压器的文章。](img/b69e7809e8217d8a99e8b3935d69510a.png)

几种不同类型序列建模应用的概念图。序列到序列可能是指预测文本的下一个单词以完成文本。序列到向量可能是指评估客户对评论的满意度。向量到序列可能是指将图像压缩成向量，并要求模型以文本序列的形式描述该图像。序列到向量到序列可能是指文本翻译，其中你需要理解一个句子，将其压缩成某种表示，然后在不同的语言中构建该压缩表示的翻译。来自[我的关于变压器的文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)。

这是在变压器之前流行的循环神经网络中的一种流行概念化，它是变压器思想宝库的衍生品，因此被构建为“序列到向量到序列”建模的变体，这就是编码器和解码器本质上所做的事情。

在变压器在流行之后，出现了一个新的研究时代（并且至今仍在持续），这个时代鼓励了围绕变压器架构的广泛实验。从这个研究中涌现出的一个最强烈的想法是“仅编码器”和“仅解码器”风格模型的概念。

GPT 就是这样一种“仅解码器”风格模型。本质上，仅解码器风格模型只是变压器的右半部分。而不是将输入馈送到编码器，GPT 将输入馈送到解码器，然后使用该解码器生成输出。

![GPT 的概念图，一个仅解码器模型，生成输出。来自我的关于 GPT 的文章。](img/614cc25500179caa1632caeada077f88.png)

GPT 的概念图，一个仅解码器模型，生成输出。来自[我的关于 GPT 的文章](https://medium.com/towards-data-science/gpt-intuitively-and-exhaustively-explained-c70c38e87491)。

这种更简单的架构有一些关键优势，尤其是在训练方面，这使得模型能够更容易地从大量文本数据中学习。

虽然仅解码器模型在流行度上爆炸式增长，但“仅编码器”模型在构建高级 AI 系统中也是一个重要的工具。回想一下，编码器和解码器几乎相同，唯一的区别在于它们的工作；编码器将输入总结成一个抽象的、意义丰富的表示，而解码器生成文本。

那么，“仅编码器”转换器的目的是将一些输入序列总结成一个抽象的、密集的、意义丰富的表示。而不是专门为文本生成创建这种表示，仅编码器转换器的目的是创建一个对各种任务都通用的表示。

BERT 是最著名的仅编码器模型，擅长需要一定语言理解水平的任务。

## BERT – 来自转换器的双向编码器表示

在转换器出现之前，如果你想预测一个答案是否回答了问题，你可能使用像 LSTM 这样的循环策略。

![循环模型的一般概念，这是一种在连续输入中自我馈入的模型。来自我的关于转换器的文章。](img/ee83e83c29f6f3adb7a843b9b90b752d.png)

循环模型的一般概念，这是一种在连续输入中自我馈入的模型。[来自我的关于转换器的文章](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)。

这种方法的一个问题是信息局部性。LSTM 通过序列传递信息以创建一个向量，该向量代表模型的预测。因此，序列中距离较远的信息更难相互作用。这有点像孩子们玩传声筒游戏。序列越长，模型就越容易忘记重要但遥远的信息，因为信息被迫通过连续的输入与其他信息相互作用。

AI 研究人员做了各种尝试来减轻信息局部性的问题。他们使用反向方向的循环网络来尝试将“双向”理解烘焙到模型中，使模型能够向前和向后看。

![双向循环网络的示意图：从左到右和从右到左的网络](img/0747f10a2e85d29f2f9559fe7b0368b2.png)

双向循环网络的示意图：从左到右和从右到左的网络

此外，还有一些策略，如层次循环网络，试图使用先前层的总结来保留更多的长距离信息。

![同时双向和层次循环网络的示意图](img/63214bcff5588724078d4f52ca01e4f8.png)

同时双向和层次循环网络的示意图

虽然这些策略可以暂时解决该问题，但并没有真正解决。最终，循环网络在空间上是有依赖性的。

变压器的一个有趣之处在于它们处理长输入序列中信息的能力。如果序列中的两个词相互关联，那么变压器可以不管它们相隔多远，一起操作这两个词。这要归功于自注意力机制。

自注意力机制分析输入，然后构建一个矩阵，该矩阵说明输入中的哪些词与哪些其他词相关。然后，它使用该矩阵允许代表这些词的向量相互交互。

![自注意力机制允许任何输入与任何其他输入任意交互。通常，输入最多与自身交互，以及附近的标记，但这并不一定如此。](img/91d8a9450f36e8e980a42959c47bc058.png)

自注意力机制允许任何输入与任何其他输入任意交互。通常，输入最多与自身交互，以及附近的标记，但这并不一定如此。

这也是 BERT 命名中包含“双向”一词的原因之一。虽然循环网络可以通过结合左右分析来执行弱双向性，但变压器能够实现任意双向性。实际上，我认为将 BERT 风格的变压器称为“全向”可能更好，但“OERT”听起来并不顺口。

这种思维方式的转变帮助 BERT 一夜之间取得了成功。发布后，它彻底击败了几个之前由循环策略主导的成熟基准。这种性能提升很可能是由于 BERT 允许输入序列中的元素任意交互的能力，而不是对空间邻近性有强烈的偏见。

另一个原因是它的训练方式，我们将在下一节中介绍。

## 训练一个 BERT 模型

BERT 风格的模型采用了一种双管齐下的训练方法，称为“预训练”和“微调”。

* * *

*摘自[我的关于 LoRA 的文章](https://medium.com/towards-data-science/lora-intuitively-and-exhaustively-explained-e944a6bff46b)，这是一种微调方法*。

随着机器学习领域的不断进步，对模型性能的期望也在增加；需要更复杂的机器学习方法来满足对更高性能的需求。在机器学习的早期，构建一个模型并在单次传递中训练它是可行的。

![训练，在最简单的意义上。你从一个未训练的模型开始，给它数据，然后得到一个性能良好的模型。](img/1c15591984261b6b1604cd6aa88062b9.png)

训练，在最简单的意义上。你从一个未训练的模型开始，给它数据，然后得到一个性能良好的模型。

这仍然是一种针对简单问题的流行策略，但对于更复杂的问题，将训练视为两个部分——“预训练”然后“微调”可能是有用的。一般想法是在大量数据集上进行初始训练，然后在定制数据集上对模型进行细化。

![预训练和微调，典型训练策略的改进](img/05425ea7d8fe53c9c084db0f632ffa0a.png)

预训练和微调，典型训练策略的改进。

这种“预训练”然后“微调”的策略可以允许数据科学家利用多种形式的数据，并使用大型预训练模型来完成特定任务。因此，预训练然后微调是一种常见且极其强大的范式。

* * *

BERT 使用一个预训练步骤，旨在鼓励模型理解语言的一般性，然后允许进行微调，以便模型学习特定任务。首先，让我们来谈谈预训练。

### BERT 预训练

BERT 同时在两个目标上进行预训练：“遮盖语言建模”，类似于填空，以及“句子预测”，这本质上是在询问模型预测两个句子是否相互有逻辑关系。

对于句子预测，想象一下我们有一些文本，我们可以将其分解成一系列句子。

```py
['I am sad.',
 'I ate a bagle, but I'm still hungry.',
 'I don't like being hungry.',
 'But, I know I'll be eating again soon!',
 'I think I'll go to Fudruckers.'
 'I'm not sure if Fudruckers has bagles, though.'
]
```

首先，我们可以取两个句子，其中我们知道第二个句子跟在第一个句子后面，并将它们放在一起。

```py
('I am sad.', 'I ate a bagle, but I'm still hungry')
```

我们还可以将两个不连续的句子组合在一起。

```py
('I am sad.', 'I'm not sure if Fudruckers has bagles, though.')
```

然后，我们可以构建一个包含句子相互之间有或没有连续性的数据集。这可以通过包含许多句子的大量文本语料库来完成。

```py
Follows | Sentences
------------------
True    | ('I am sad.', 'I ate a bagle, but I'm still hungry')
False   | ('I am sad.', 'I'm not sure if Fudruckers has bagles, though.')
...
```

因此，我们已经为句子预测创建了一个数据集。如果我们将人工智能模型应用于这个任务，它必须对语言有足够的理解，以判断句子之间是否有意义。

我们还可以通过在数据集中随机替换单词为遮盖符来添加遮盖语言建模。

```py
Follows | Sentences
------------------
True    | ('I [MASK] sad.', 'I ate a bagle, but I'm still hungry')
False   | ('I am sad.', 'I'm not sure if Fudruckers [MASK] bagles, though.')
...
```

因此，对于给定的输入，模型在预训练期间将有两个任务：

1.  预测第二个句子是否跟在第一个句子后面。

1.  预测被遮盖的单词应该是什么。

理念是，如果你对大量文本这样做，模型将被迫对语言有一个坚实的整体理解。它能够理解到足够的程度，以判断句子组合在一起时是否有意义，并且可以使用上下文线索来理解哪些单词应该存在于遮盖的部分中。

为了做出这些预测，BERT 在传统的编码器风格转换器模型上添加了一些东西。首先，BERT 有一些特殊的标记，称为“效用标记”，它们被放置在序列中，以便这两个句子可以在输入中表示。首先，它在序列的开头添加了一个标记 `[CLS]`，稍后将被用于分类序列是否为正面的下一句对。然后，添加了标记 `[SEP]` 到输入中，以将两个句子分开。正如之前讨论的那样，标记 `[]` 也存在。

```py
'[CLS] I [MASK] sad. [SEP] I ate a bagle, but I'm still hungry'
```

这些标记为了可解释性而表示为文本，但现实中它们是数字。输入被分解为一系列数字，其中每个数字代表序列中的一个单词或效用标记。

```py
# a conceptual demonstration of tokenizing the input as a list of numbers.
[CLS] = 101
I     = 1023
[MASK]= 103
sad   = 39842
[SEP] = 102
I     = 1023
ate   = 8907
a     = 213
bagle = 208756
but   = 9867
I'm   = 2367
still = 7893
hungry= 55678
```

（实际上，标记化是使用子词进行的，但我们将在这个实现中介绍这一点）

因此，在预训练中，我们给我们的 BERT 风格模型这些标记，并要求它预测两件事：句子是否相关，以及应该填充在掩码位置的内容是什么？然后根据它预测错误的程度来更新模型。

### BERT 微调

BERT 预训练过程的酷之处在于，你可以将一大段文本暴露给模型，让模型形成对语言的非常稳健的理解。微调步骤利用这种理解并将其应用于特定问题。

精调的确切过程取决于你试图针对的数据类型。让我们以情感分析为例。

假设我们有一个包含产品评论的数据集，其中包含评论的标题、评论正文以及评论是正面还是负面的信息。

```py
Positive | Title                 | Body
------------------------------------------------------------------------
True     | Eureka!               | I finally found something that works!
False    | Not good              | Broke after first use
...
```

这个数据集可以被转换成与我们的原始数据集类似的形式（根据你正在微调的数据集，你可能选择不同的重新表示方式）。

```py
Positive | Sequence
------------------------------------------------------------------------
True     | [CLS] Eureka! [SEP] I finally found something that works!
False    | [CLS] Not good [SEP] Broke after first use
...
```

然后，我们可以像在预训练中做的那样再次训练我们的模型，但这次是在这个新的、更具体的数据集上。通过训练，模型将学会将其对下一句预测的理解转化为对序列是正面还是负面评论的理解。

通常，当在不同的目标上进行微调时，替换“预测头”是一个好主意。我有一篇文章讨论了这个话题，在这里。

> [**使用投影头进行自监督学习**](https://towardsdatascience.com/self-supervised-learning-using-projection-heads-b77af3911d33)

在 BERT 风格的模型中，人们使用密集网络将对应于`[CLS]`标记的输出转换为句子是否相互关联的真或假预测。投影头替换的想法是用随机初始化的组件替换那个学习组件。不需要模型去学习预测下一个句子，你只需用一个新的随机初始化的神经网络替换用于分类的神经网络。这通常使模型更容易转向学习新领域。

![抛弃最终预测神经网络特定逻辑的概念图。这是针对图像分类任务的，但理论是相似的。来自我关于投影头的文章。](img/57d93457dda9916bc96b489b407f5399.png)

抛弃最终预测神经网络特定逻辑的概念图。这是针对图像分类任务的，但理论是相似的。[来自我关于投影头的文章](https://medium.com/towards-data-science/self-supervised-learning-using-projection-heads-b77af3911d33)。

如果你对投影头不完全理解，不用担心，我们将在实现中更详细地介绍它。让我们更仔细地探索 BERT 的输入和输出，然后开始编码。

## BERT 的输入

回想一下，我们使用标记化将单词转换为数字。

```py
# a conceptual demonstration of tokenizing the input as a list of numbers.
[CLS] = 101
I     = 1023
[MASK]= 103
sad   = 39842
[SEP] = 102
I     = 1023
ate   = 8907
a     = 213
bagle = 208756
but   = 9867
I'm   = 2367
still = 7893
hungry= 55678
```

这些数字随后通过称为“嵌入”的过程转换为向量。本质上，我们创建了一个大集合的随机向量，其中每个可能的标记都有一个向量，然后我们使用相应的向量在序列中使用该标记时。我们的大查找表中的向量值在训练过程中随机初始化并更新。

![BERT 中将标记序列转换为向量序列的过程。这是在许多 transformer 风格架构中的一种常见方法。](img/8c7d8bbc855222499c332ba2f374770c.png)

在 BERT 中将标记序列转换为向量序列的过程。这在许多 transformer 风格的架构中是一种常见的方法。

就像传统的 transformer 一样，向量被添加到这些词向量中，以嵌入关于单词位置的信息，但与原始 transformer 不同，BERT 使用学习到的位置编码。基本上，我们为输入序列中的每个位置创建一个随机向量，并将其添加到词向量中。这些位置向量在训练过程中也会更新。

![在标记化查找表之上，我们还为输入序列中的每个位置创建向量，这些向量被添加到词向量中。这允许模型学习表示单词的意义以及这些单词的位置。](img/c6f34f508c046960e36e286978c64018.png)

在标记化查找表之上，我们还为输入序列中的每个位置创建向量，并将它们添加到单词向量中。这允许模型学习表示单词的意义以及这些单词的位置。

这在现代转换器中是一个常见的通用策略，但 BERT 还向每个单词添加了一个表示该单词属于两个句子中的哪一个的向量，这并不太典型。

![BERT 中也进行了句子级别的嵌入。为每个句子创建随机向量并添加到模型中，以便让模型知道一个单词来自哪个句子。](img/b09f98639cf0e69d2a699fec7473c384.png)

BERT 中也进行了句子级别的嵌入。为每个句子创建随机向量并添加到模型中，以便让模型知道一个单词来自哪个句子。

一旦对单词和位置信息进行了编码，序列将通过传统的编码器风格转换器块传递，以产生抽象和复杂的输出。我们将在实现中进一步介绍这一点。

![带有位置和句子嵌入的单词向量通过一个或多个编码器块传递，以创建输入的密集和意义丰富的表示。](img/7d91f343647bd0af0f2df9a7ff37933c.png)

带有位置和句子嵌入的单词向量通过一个或多个编码器块传递，以创建输入的密集和意义丰富的表示。

然后，在 BERT 中，输入通过编码器块后同时发生两件事：

1.  对应于`[CLS]`标记的输出向量通过一个密集网络传递，生成一个预测，判断句子二是否跟在句子一之后。

1.  所有被掩码的标记都通过一个神经网络传递，以预测原始掩码单词是什么。

![BERT 风格模型的输入和输出概念图。最后，对应于[CLS]标记的输出将用于下一句预测，并且任何被掩码的标记（在这种情况下只有一个）将通过一个密集网络来生成标记预测。](../Images/e8455979d6d5216492a4fe532731d582.png)

BERT 风格模型的输入和输出概念图。最后，对应于`[CLS]`标记的输出将用于下一句预测，并且任何被掩码的标记（在这种情况下只有一个）将通过一个密集网络来生成标记预测。

自然地，一个全新的模型在这两方面都不擅长，但通过在许多示例中更新模型的参数，模型开始足够理解语言以解决这两个问题。更重要的是，然而，擅长解决这些问题自然地赋予模型对语言的理解，这可以在其他任务中加以利用。

![加入 IAEE](img/ffc3581c914a732ab1482e52df62f26d.png)

[加入 IAEE](https://iaee.substack.com/)

## 从零开始实现 BERT

我们已经涵盖了所有高级概念，让我们来构建一个 BERT 模型。

我们将使用 PyTorch 在维基百科文章的数据上构建和预训练我们的 BERT 模型（[[许可](https://huggingface.co/datasets/fancyzhx/amazon_polarity)](https://huggingface.co/datasets/legacy-datasets/wikipedia)）。然后，我们将在情感分析任务上微调我们的模型（许可）。

完整代码可以在[这里](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/BERTFromScratch.ipynb)找到。

### 设置维基百科预训练数据集

好吧，我们将使用 Huggingface 的出色 `datasets` 库来下载我们的数据。我们还将使用 `nltk`（自然语言工具包）来根据句子划分我们的维基百科文章。

```py
!pip install datasets
!pip install nltk
```

维基百科数据集相当大，我不想在玩这篇文章的时候坐着等待，所以我选择以流式模式加载数据集，这样我就可以获取数据集的一个子集。

```py
from datasets import load_dataset
#the dataset is big, to make things easier we're going to be streaming a subset
dataset = load_dataset("wikipedia", "20220301.en", trust_remote_code=True, streaming=True)
```

我还打算通过 `nltk` 安装 `punkt`，这是一个我们将用于从文章中提取句子的句子分词器。

```py
import nltk
nltk.download('punkt')
```

现在我们可以继续下载一些数据并提取一些句子。

```py
"""Breaking wikipedia articles into sentences and paragraphs
"""

import itertools

num_articles = 10000
#getting n articles
articles = list(itertools.islice(dataset_iter, num_articles))

#getting paragraphs
paragraphs = []
for article in articles:
    paragraphs.extend(article['text'].splitlines())

#filtering paragraphs so they're hopefully actually paragraphs
paragraps = [p for p in paragraphs if len(p)>50]

#dividing paragraphs into sentences
divided_paragraphs = []
for p in paragraphs:
    divided_paragraphs.append(nltk.sent_tokenize(p))

#only using paragraphs with 3 or more sentences
divided_paragraphs = [pls for pls in divided_paragraphs if len(pls)>=3]
divided_paragraphs
```

你可能会注意到我首先将文章按照换行符分成段落，我使用 `nltk` 将这些段落转换为句子，并且我只使用了包含三个或更多句子的段落。这只是我实验的一些简单的数据工程，似乎往往能让我得到一些可以玩弄的不错的数据。在这个代码块的最后，我们有 `divided_paragraphs`，这是一个包含段落的列表，而这些段落本身又是句子列表。

```py
#the content of divided_paragraphs
[['Anarchism is a political philosophy and movement that is sceptical of authority and rejects all involuntary, coercive forms of hierarchy.',
  'Anarchism calls for the abolition of the state, which it holds to be unnecessary, undesirable, and harmful.',
  'As a historically left-wing movement, placed on the farthest left of the political spectrum, it is usually described alongside communalism and libertarian Marxism as the libertarian wing (libertarian socialism) of the socialist movement, and has a strong historical association with anti-capitalism and socialism.'],
 ['Humans lived in societies without formal hierarchies long before the establishment of formal states, realms, or empires.',
  'With the rise of organised hierarchical bodies, scepticism toward authority also rose.',
  'Although traces of anarchist thought are found throughout history, modern anarchism emerged from the Enlightenment.',
  "During the latter half of the 19th and the first decades of the 20th century, the anarchist movement flourished in most parts of the world and had a significant role in workers' struggles for emancipation.",
  'Various anarchist schools of thought formed during this period.',
  'Anarchists have taken part in several revolutions, most notably in the Paris Commune, the Russian Civil War and the Spanish Civil War, whose end marked the end of the classical era of anarchism.',
  'In the last decades of the 20th and into the 21st century, the anarchist movement has been resurgent once more.'],
...
]
```

这对于很多原因来说都很有用。原始文章的数据有点混乱，有很多语法上不正确但在线网站上却很有意义的东西。通过只保留段落，我们可以相当确信段落内的句子确实以一种有意义的方式依次排列。

现在我们实际上有了句子批次，这些句子依次排列，我们可以使用这些数据来制作正负句子对，其中一半的句子对属于一起，另一半则不包含。

```py
"""Using the paragraph data to construct paris of following sentences
and pairs of random sentences
"""

import random

positive_pairs = []
negative_pairs = []

num_paragraphs = len(divided_paragraphs)

for i, paragraph in enumerate(divided_paragraphs):
    for j in range(len(paragraph)-1):
        positive_pairs.append((paragraph[j], paragraph[j+1]))
        rand_par = i
        while rand_par == i:
            rand_par = random.randint(0, num_paragraphs-1)
        rand_sent = random.randint(0, len(divided_paragraphs[rand_par])-1)
        negative_pairs.append((paragraph[j], divided_paragraphs[rand_par][rand_sent]))
```

在这个代码块的最后，我们得到了两个句子对的列表，一个列表包含属于一起的句子，另一个则不包含。

```py
# positive_pairs

[('Anarchism is a political philosophy and movement that is sceptical of authority and rejects all involuntary, coercive forms of hierarchy.',
  'Anarchism calls for the abolition of the state, which it holds to be unnecessary, undesirable, and harmful.'),
 ('Anarchism calls for the abolition of the state, which it holds to be unnecessary, undesirable, and harmful.',
  'As a historically left-wing movement, placed on the farthest left of the political spectrum, it is usually described alongside communalism and libertarian Marxism as the libertarian wing (libertarian socialism) of the socialist movement, and has a strong historical association with anti-capitalism and socialism.'),
 ('Humans lived in societies without formal hierarchies long before the establishment of formal states, realms, or empires.',
  'With the rise of organised hierarchical bodies, scepticism toward authority also rose.'),
 ('With the rise of organised hierarchical bodies, scepticism toward authority also rose.',
  'Although traces of anarchist thought are found throughout history, modern anarchism emerged from the Enlightenment.'),
 ('Although traces of anarchist thought are found throughout history, modern anarchism emerged from the Enlightenment.',
  "During the latter half of the 19th and the first decades of the 20th century, the anarchist movement flourished in most parts of the world and had a significant role in workers' struggles for emancipation."),
 ("During the latter half of the 19th and the first decades of the 20th century, the anarchist movement flourished in most parts of the world and had a significant role in workers' struggles for emancipation.",
  'Various anarchist schools of thought formed during this period.'),
 ('Various anarchist schools of thought formed during this period.',
  'Anarchists have taken part in several revolutions, most notably in the Paris Commune, the Russian Civil War and the Spanish Civil War, whose end marked the end of the classical era of anarchism.'),
...
]
```

```py
# negative_pairs

[('Anarchism is a political philosophy and movement that is sceptical of authority and rejects all involuntary, coercive forms of hierarchy.',
  'Wycliffite teachings on the Eucharist were declared heresy at the Blackfriars Council of 1382.'),
 ('Anarchism calls for the abolition of the state, which it holds to be unnecessary, undesirable, and harmful.',
  'While Erdoğan declared being against antisemitism, he has been accused of invoking antisemitic stereotypes in public statements.'),
 ('Humans lived in societies without formal hierarchies long before the establishment of formal states, realms, or empires.',
  "In 1939, DeMille's Union Pacific was successful through DeMille's collaboration with the Union Pacific Railroad."),
 ('With the rise of organised hierarchical bodies, scepticism toward authority also rose.',
  "that father and son each bore the same double name, or that Abiathar officiated during his father's lifetime and in his father's stead—have been supported by great names, but have not been fully accepted."),
 ('Although traces of anarchist thought are found throughout history, modern anarchism emerged from the Enlightenment.',
  'The most common example of a conventional double is the takeout double of a low-level suit bid, implying support for the unbid suits or the unbid major suits and asking partner to choose one of them.'),
 ("During the latter half of the 19th and the first decades of the 20th century, the anarchist movement flourished in most parts of the world and had a significant role in workers' struggles for emancipation.",
  'The 1930s and 1940s were marked by instability and emergence of populist politicians, such as five-time President José María Velasco Ibarra.'),
...
]
```

这样，我们就基本设置了预训练数据集。

### 分词

为了将数据输入到我们的模型中，我们需要以某种方式将我们的句子转换为向量。在这个过程中，我们将使用 Huggingface 的预训练分词器。基本上，制作这个的人看了一堆文本，并确定了存在的文本中最频繁的组成部分，然后定义了这些文本组成部分为“词汇”。我们可以使用它将文本分解成单个标记。

首先，我们下载分词器，

```py
from transformers.models.bert.tokenization_bert_fast import BertTokenizerFast
tokenizer = BertTokenizerFast.from_pretrained("google-bert/bert-base-uncased")
```

我们可以将一个示例句子通过分词器来查看它的内容。

```py
"""Playing around with the tokenizer
"""
sentence = "Here's a weird word: Withoutadoubticus."
print(f'original sentence: "{sentence}"')
demo_tokens = tokenizer([sentence])
print(f"token IDs: {demo_tokens['input_ids']}")
tokens = tokenizer.convert_ids_to_tokens(demo_tokens['input_ids'][0])
print(f'token values: {tokens}')
```

```py
original sentence: "Here's a weird word: Withoutadoubticus."
token IDs: [[101, 2182, 1005, 1055, 1037, 6881, 2773, 1024, 2302, 9365, 12083, 29587, 1012, 102]]
token values: ['[CLS]', 'here', "'", 's', 'a', 'weird', 'word', ':', 'without', '##ado', '##ub', '##ticus', '.', '[SEP]']
```

如您所见，分词器将我们的句子拆分成单个组件，这些组件可能包括将单个单词拆分成多个组件。这被称为子词分词，意味着分词器在其词汇表中既有单词也有单词组件。这很重要，因为它允许分词器将复杂单词表达为一系列分词。

分词不是本文的重点，所以我们假设其他部分。最终，分词器将一系列文本转换为大量数字。

## 探索特殊分词

因为我们使用的是为 BERT 风格模型预制的分词器，我们的分词器有一些对我们有用的特殊分词。

```py
tokenizer
```

```py
BertTokenizerFast(name_or_path='google-bert/bert-base-uncased', vocab_size=30522, model_max_length=512, is_fast=True, padding_side='right', truncation_side='right', special_tokens={'unk_token': '[UNK]', 'sep_token': '[SEP]', 'pad_token': '[PAD]', 'cls_token': '[CLS]', 'mask_token': '[MASK]'}, clean_up_tokenization_spaces=True),  added_tokens_decoder={
 0: AddedToken("[PAD]", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
 100: AddedToken("[UNK]", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
 101: AddedToken("[CLS]", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
 102: AddedToken("[SEP]", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
 103: AddedToken("[MASK]", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
}
```

+   `[PAD]`, `0`，用于填充过短的句子，使我们能够填充模型上下文长度。

+   `[UNK]`, `100`，允许 BERT 使用未知分词对任何未知值进行编码。这可能包括非 ASCII 字符，例如。

+   `[CLS]`, `101`，这是一个特殊的类别分词，我们将将其放在序列的开头。

+   `[SEP]`, `102`，这是一个特殊的分词，用于指定输入中句子的分隔。

+   `103`，我们将使用它来屏蔽输入数据，使 BERT 通过屏蔽语言建模来学习。

我们将在下一节中使用这些信息来正确构建模型输入。

## 定义训练批次

现在我们能够对数据进行分词，并且我们了解了我们可以访问的特殊分词，我们可以将我们的正负句子对转换成批次数据，这些数据我们可以用来训练模型。

每个批次将包含 128 个单个句子对示例，其中 64 个是正对，64 个是负对。为了使我们的模型相对较小，加快训练速度，我们将我们的模型上下文窗口设置为 64 个分词。因此，在这个过程的最后，我们将得到一个形状为`[number_of_batches x 128(batch_size) x 64(sequence_length)]`的张量。

这里是用于实现这一点的代码：

```py
from tqdm import tqdm
import torch
from multiprocessing import Pool, cpu_count

#defining the device the data ends up living on
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

#number of examples in the batch
batch_size = 128  # should be divisible by 2
#sequence length of model
max_input_length = 64

#defining parallelizable function for processign batches
def process_batch(batch_index):
    #establishing bounds of the batch
    start_index = batch_index * batch_size
    end_index = start_index + batch_size

    if end_index > len(positive_pairs):
        return None, None, None

    #getting the sentence pairs of the batch, and if they're pos or neg
    sentence_pairs = []
    is_positives = []

    # Creating positive pairs
    sentence_pairs.extend(positive_pairs[start_index:start_index + int(batch_size / 2)])
    is_positives.extend([1] * int(batch_size / 2))

    # Creating negative pairs
    sentence_pairs.extend(negative_pairs[start_index + int(batch_size / 2):end_index])
    is_positives.extend([0] * int(batch_size / 2))

    # Defining outputs
    # At the end of the day we need to know three things:
    #   - the tokens for the sequences in a batch
    #   - which sentence the tokens belong to, for positional encoding
    #   - if the examples in the batch are positive or negative
    # these keep track of the first two
    batch_sentence_location_tokens = []
    batch_sequence_tokens = []

    # Tokenizing pairs
    for sentence_pair in sentence_pairs:
        sentence1 = sentence_pair[0]
        sentence2 = sentence_pair[1]

        # Tokenizing both sentences
        tokens = tokenizer([sentence1, sentence2])
        sentence1_tokens = tokens['input_ids'][0]
        sentence2_tokens = tokens['input_ids'][1]

        # Trimming down tokens
        if len(sentence1_tokens) + len(sentence2_tokens) > max_input_length:
            sentence1_tokens = [101] + sentence1_tokens[-int(max_input_length / 2) + 1:]
            sentence2_tokens = sentence2_tokens[:int(max_input_length / 2) - 1] + [102]

        # Creating sentence tokens
        sentence_tokens = [0] * len(sentence1_tokens) + [1] * len(sentence2_tokens)

        # Combining and padding
        pad_num = max_input_length - (len(sentence1_tokens) + len(sentence2_tokens))
        sequence_tokens = sentence1_tokens + sentence2_tokens + [0] * pad_num
        sentence_location_tokens = sentence_tokens + [1] * pad_num

        # Adding to batch
        batch_sequence_tokens.append(sequence_tokens)
        batch_sentence_location_tokens.append(sentence_location_tokens)

    return torch.tensor(batch_sentence_location_tokens), torch.tensor(batch_sequence_tokens), torch.tensor(is_positives)

# Determine the number of batches
num_batches = len(positive_pairs) // batch_size

# Use a Pool of workers equal to the number of CPU cores
with Pool(processes=cpu_count()) as pool:
    results = list(tqdm(pool.imap(process_batch, range(num_batches)), total=num_batches))

# Filter out None results from the process_batch function
results = [result for result in results if result[0] is not None]

# Unpack results into batches
sentence_location_batches, sequence_tokens_batches, is_positives_batches = zip(*results)

# Stack tensors into final batches
sentence_location_batches = torch.stack(sentence_location_batches).to(device)
sequence_tokens_batches = torch.stack(sequence_tokens_batches).to(device)
is_positives_batches = torch.stack(is_positives_batches).to(device)
```

这段代码很多，请随意挑选。这主要是移动数据，所以我认为没有必要描述每一个小细节。然而，我认为讨论构建最终将成为模型输入的部分代码是有用的。

```py
# Trimming down tokens
if len(sentence1_tokens) + len(sentence2_tokens) > max_input_length:
    sentence1_tokens = [101] + sentence1_tokens[-int(max_input_length / 2) + 1:]
    sentence2_tokens = sentence2_tokens[:int(max_input_length / 2) - 1] + [102]
```

在这里，我有两个分词后的句子，并且我让它们都适应模型的序列长度。如果句子太长，我选择保留第一个句子的结尾和第二个句子的开头。这应该仍然允许长输入被模型合理地解释。

```py
# Creating sentence tokens
sentence_tokens = [0] * len(sentence1_tokens) + [1] * len(sentence2_tokens)
```

在这里，我创建了一个向量，其长度与第一个句子的长度相同，而第二个句子的长度为 1。我们将使用这个向量在构建模型时帮助我们进行位置编码。

```py
# Combining and padding
pad_num = max_input_length - (len(sentence1_tokens) + len(sentence2_tokens))
sequence_tokens = sentence1_tokens + sentence2_tokens + [0] * pad_num
sentence_location_tokens = sentence_tokens + [1] * pad_num
```

然后我们构建我们的输出。我们将句子标记组合在一起，如果组合长度小于模型长度，我们添加一些填充标记。如果我们添加填充标记，我们说填充标记属于第二句，以便于理解。所以，从概念上讲，事件序列看起来可能像这样：

```py
#example sentences
sentence1 = 'Hello World!'
sentence2 = 'This is an example!'

#breaking up into tokens
sentence1_tokens = ['[CLS]', 'Hello', 'World', '!']
sentence2_tokens = ['[CLS]', 'This', 'is', 'an', 'example', '!']

#those tokens have IDs
sentence1_token_ids = [101, 1340, 87345, 1332]
sentence2_token_ids = [101, 4589, 988, 874, 13598, 1332]

#we can combine the token ID's together, and add a pad in between them.
#also we dont need the CLS token for sentence two
sequence_token_ids = [101, 1340, 87345, 1332, 102, 4589, 988, 874, 13598, 1332]

#constructing sentence tokens for positional encoding
#note how they correspond to the sequence token ids
sent_location_tokens=[0,   0,    0,     0,    1,   1,    1,   1,   1,     1   ]

#pad, if necessary, with 0's for the tokenids and 1's for the sent locations
```

实事求是地说，我没有花很多时间验证这段代码。在编写的过程中，我意识到有一些怪癖会导致各种序列出现不一致的标记。我将把这个留作读者的练习。从现实的角度来看，如果我们正在构建一个能够理解自然语言的模型，它应该足够聪明，能够处理一些微小的格式怪癖。如果你想自己构建一个超级棒的 BERT 模型，你可能想要改进这段代码。

无论如何，最终我们得到的是一系列的标记 ID 序列，每个序列对应两个句子，我们得到一个编码标记属于第一句还是第二句的向量，并且我们还跟踪这些例子中哪些是批次内的正负对。

```py
# A conceptual breakdown of the data we have

#shape: [num_batches x batch_size x seq_length]
batch_tokens = [
[101, 1100, 87345, 1332,  102, 4589, 988, 874, 13598, 1332, 0,    0,    0],
[101, 987,  1332,  87345, 873, 4589, 102, 874, 13598, 1332, 1399, 1324, 1246],
...
]

#shape: [num_batches x batch_size x seq_length]
batch_location = [
[0,0,0,0,1,1,1,1,1,1,1,1,1],
[0,0,0,0,0,0,1,1,1,1,1,1,1],
...
]

#shape: [num_batches x batch_size]
batch_is_postive_lables = [
1,
0
]
```

## 创建屏蔽函数

回想一下，BERT 同时训练两个建模目标：下一句预测和屏蔽语言建模。我们已经有第一个目标所需的所有数据，所以现在我们需要构建第二个目标。

我之前略过了屏蔽语言建模的一些细节；现在让我们来详细了解一下这些细节。

### 细节 1

基本上，这个想法是接受一些序列，随机屏蔽某些标记，然后让模型根据周围的文本猜测该标记应该是什么。

`The quick brown fox jumped over the lazy dog.`

因此，我们将构建一个函数，该函数接受一个输入序列，并在该序列中随机屏蔽掉一些值。然而，我们的输入序列比一个简单的句子要复杂得多，我们有一个与两个句子对应的标记列表，并且包含特殊标记。

`[CLS] 这里是一个著名的句子。 [SEP] The quick brown fox jumped over the lazy dog. [pad] [pad] [pad]`

在构建我们的屏蔽函数时，我们不希望无意中屏蔽掉像 `[CLS]`、`[SEP]` 和 `[PAD]` 这样的特殊标记。我们只想屏蔽掉与句子本身对应的标记。

### 细节 2

在我们深入探讨之前，还有一个怪癖值得注意。在 BERT 论文中，他们实际上并没有用 `[CLS]` 标记替换每个屏蔽的单词。

在我们训练好模型后，`[CLS]` 标记在模型实际使用和进行推理时将永远不会出现。如果我们只训练模型在 `[CLS]` 标记上，它可能会学会忽略在理解序列时可能很重要的其他单词。因此，当我们决定随机屏蔽一个标记时，我们通常会用 `[CLS]` 标记来替换它，但有时我们也会保留原始标记值，有时我们会用完全随机的标记来替换屏蔽的标记。

这个想法是，这应该使模型更加批判性地思考输入，并考虑每个标记，而不仅仅是`[MASK]`标记，都是重要的。

```py
# a conceptual breakdown of masking without always using the mask token
orig_sequence   = 'The quick brown fox jumped over the lazy dog.'
masked_sequence = 'The [MASK] brown fox jumped over the lazy asparagus'
masked_tokens = ['[MASK]', 'fox', 'asparagus']
original_toks = ['quick',  'fox', 'dog']
```

希望这个例子能更清楚地说明这个概念。在这里，我们遮蔽了三个词，“quick”（快）、“fox”（狐狸）和“dog”（狗），但是通过不总是使用遮蔽标记，遮蔽语言建模目标变得更加丰富，因为模型还需要确认某些词在输入上下文中是有意义的，而其他词则没有意义。在原始的 BERT 论文中，他们决定在输入中遮蔽 15%的词。在这 15%中，80%被替换为`[MASK]`，10%被替换为随机词，10%则完全不替换。我们将在我们的实现中使用这些概率。

**实现遮蔽**

好的，我们已经讨论了这些特性，下面是遮蔽代码：

```py
#listing out vocab for random token masking
vocab = tokenizer.get_vocab()
valid_token_ids = list(vocab.values())

def mask_batch(batch_tokens, clone=True):
    if clone:
        batch_tokens = torch.clone(batch_tokens)

    # Define the percentage of tokens to potentially mask
    replace_percentage = 0.15

    # Define tokens that should not be replaced
    excluded_tokens = {0, 100, 101, 102, 103}

    # Create a mask to identify tokens that are eligible for replacement
    eligible_mask = ~torch.isin(batch_tokens, torch.tensor(list(excluded_tokens)).to(device))

    # Count the number of eligible tokens
    num_eligible_tokens = eligible_mask.sum().item()

    # Calculate the number of tokens to potentially mask
    num_tokens_to_mask = int(num_eligible_tokens * replace_percentage)

    # Create a random permutation of eligible token indices
    eligible_indices = eligible_mask.nonzero(as_tuple=True)
    random_indices = torch.randperm(num_eligible_tokens)[:num_tokens_to_mask]

    # Create a probability distribution for replacement
    replacement_probs = torch.tensor([0.8, 0.1, 0.1])  # Probabilities for [103, random token, leave unchanged]
    replacement_choices = torch.multinomial(replacement_probs, num_tokens_to_mask, replacement=True)

    # Vector to store if a token was masked (0: not masked, 1: masked)
    masked_indicator = torch.zeros_like(batch_tokens, dtype=torch.int32)

    # Apply replacements based on sampled choices
    for i, idx in enumerate(random_indices):
        row = eligible_indices[0][idx]
        col = eligible_indices[1][idx]

        #replacing with [MASK]
        if replacement_choices[i] == 0:
            batch_tokens[row, col] = 103
            masked_indicator[row, col] = 1
        #replacing with random token
        elif replacement_choices[i] == 1:
            batch_tokens[row, col] = random.choice(valid_token_ids)
            masked_indicator[row, col] = 1
        #not replacing at all
        elif replacement_choices[i] == 2:
            masked_indicator[row, col] = 1

    return batch_tokens, masked_indicator

batch_tokens, masked_indicator = mask_batch(sequence_tokens_batches[0])
batch_tokens
```

这个函数最终会输出遮蔽标记及其位置。因为一个“遮蔽”标记可能实际上不是`[MASK]`标记，我们需要单独跟踪遮蔽标记的位置，而不是标记值本身。

## 嵌入

好的，我们已经完成了设置训练数据集所需的所有基本准备工作。我们有了批次的标记，有关这些标记存在于哪些句子中的信息（句子 1 或句子 2），以及这些成对标记是否属于一起，还有一个可以接受一批标记并对其进行遮蔽的函数。

现在，我们实际上可以开始构建模型了。

第一步是嵌入。BERT 风格的模型，作为变换器的衍生品，期望每个单词都由一个高维向量来表示。模型将使用这些向量来推理单词，使其（希望）能够对输入文本有一个强大的理解。因此，我们需要将我们的标记（只是整数）转换为这些高维向量。

![回想一下，在 BERT 风格的模型中，我们结合来自单词、位置和句子的向量来为输入中的每个元素构建一个向量。](img/b09f98639cf0e69d2a699fec7473c384.png)

回想一下，在 BERT 风格的模型中，我们结合来自单词、位置和句子的向量来为输入中的每个元素构建一个向量。

模型的嵌入部分将负责将标记转换为向量以及通过查找表添加位置信息。我们将为每个可能的标记定义随机向量，为每个输入位置定义随机向量，以及为两个句子输入定义随机向量。我们将用这些随机向量替换标记和位置，并使用它们来表示一个标记及其位置。自然地，由于我们使用的是完全随机的数据，它最初会做得不好，但这些随机值将成为模型的可学习参数，因此模型将学会如何为标记和位置编码创建好的向量。

下面是使这一切成为现实的 PyTorch 代码：

```py
import torch.nn as nn
import torch

vocab_size = tokenizer.vocab_size
d_model = 256
n_segments = 2

class Embedding(nn.Module):
    def __init__(self):
        super(Embedding, self).__init__()
        self.tok_embed = nn.Embedding(vocab_size, d_model)  # token embedding
        self.pos_embed = nn.Embedding(max_input_length, d_model)  # position embedding
        self.seg_embed = nn.Embedding(n_segments, d_model)  # segment(token type) embedding
        self.norm = nn.LayerNorm(d_model)

    def forward(self, x, seg):
        seq_len = x.size(1)
        pos = torch.arange(seq_len, dtype=torch.long).to(device)
        pos = pos.unsqueeze(0).expand_as(x)  # (seq_len,) -> (batch_size, seq_len)
        embedding = self.tok_embed(x) + self.pos_embed(pos) + self.seg_embed(seg)
        return self.norm(embedding)

e = Embedding()
e.to(device)
```

在这里，我们说我们将用长度为`256`的向量来表示单词，参数`d_model=256`，我们说我们处理两个句子，`n_segments=2`。如果你想要疯狂一点，我想你可以尝试三个或更多的句子输入，但在这个例子中我们保持两个。

我们可以通过这个模块传递一批数据，看看我们得到什么。

```py
dummy_embedding = e(sequence_tokens_batches[0], sentence_location_batches[0])
print(dummy_embedding.shape)
print(dummy_embedding)
```

```py
torch.Size([128, 64, 256])
tensor([[[-0.4109,  0.1544,  0.3778,  ..., -1.9995,  1.3578,  0.3117],
         [-0.5452, -0.7935, -0.6296,  ...,  1.0046, -0.1871, -0.3125],
         [-2.2820,  0.4665, -1.1026,  ..., -0.5876,  1.4205, -1.5876],
         ...,
         [ 1.2866,  0.9395,  0.7138,  ...,  0.4223,  0.3374,  0.6935],
         [-0.3787,  1.4489, -0.7226,  ...,  0.3139,  0.3640,  0.4926],
         [ 1.1291,  1.4248, -0.2899,  ...,  0.8080,  0.7977,  1.4257]],

        [[-0.4109,  0.1544,  0.3778,  ..., -1.9995,  1.3578,  0.3117],
         [-0.9470, -0.4977, -1.0789,  ...,  0.5366,  0.5290, -1.7874],
         [-1.5527, -0.2966, -0.3398,  ..., -0.5468,  1.3547, -0.6128],
         ...,
         [ 1.2866,  0.9395,  0.7138,  ...,  0.4223,  0.3374,  0.6935],
         [-0.3787,  1.4489, -0.7226,  ...,  0.3139,  0.3640,  0.4926],
         [ 1.1291,  1.4248, -0.2899,  ...,  0.8080,  0.7977,  1.4257]],

        [[-0.4109,  0.1544,  0.3778,  ..., -1.9995,  1.3578,  0.3117],
         [-0.9972,  0.2936, -0.3921,  ...,  0.1695, -0.2766, -1.4312],
         [-2.2029, -1.5211, -1.3297,  ..., -0.6648,  2.2392, -0.1643],
         ...,
         [ 1.2866,  0.9395,  0.7138,  ...,  0.4223,  0.3374,  0.6935],
         [-0.3787,  1.4489, -0.7226,  ...,  0.3139,  0.3640,  0.4926],
         [ 1.1291,  1.4248, -0.2899,  ...,  0.8080,  0.7977,  1.4257]],

        ...,
```

看起来不错！批处理大小为 128，序列长度为 64，但现在每个标记都是一个长度为 256 的向量。记住，这个输出只对应于一个批处理。

## 多头自注意力

*这个部分更深入一些，并假设对[multi-headed self-attention](https://medium.com/towards-data-science/multi-headed-self-attention-by-hand-d2ce1ae031db)有一定的了解。如果你是新手，可以随意浏览或跳过，这对于理解 BERT 整体不是基本的。如果你想更好地理解这个部分，可以查看我的关于[transformers](https://medium.com/towards-data-science/transformers-intuitively-and-exhaustively-explained-58a5c5df8dbb)的文章和关于多头自注意力的文章。*

BERT 是一个 Transformer 风格的模型，所以多头自注意力是一个关键组件。因为它很重要，我们将从头开始实现它。为什么不呢？

到目前为止，我已经多次介绍过多头自注意力（MHSA）这个主题，我和它就像老朋友一样，意外地多次看到彼此赤裸，以至于我们知道了彼此屁股的形状。如果你觉得“哇，这信息太多了，就像那个类比一样”，那么使用[PyTorches MHSA 实现](https://pytorch.org/docs/stable/generated/torch.nn.MultiheadAttention.html)。无论如何，它总是更高效的。

对于勇敢的人，让我们深入探讨。

首先，我们可以实现一个单独的注意力头。我们假设查询、键和值已经创建好了，所以我们可以快速完成这个任务。这没有任何可学习的参数，那些将在多头自注意力机制中实现，作为子组件使用。

```py
import numpy as np

class ScaledDotProductAttention(nn.Module):
    def __init__(self):
        super(ScaledDotProductAttention, self).__init__()

    def forward(self, Q, K, V):
        #Q, K, V of size [batch x sequence_length x dim]
        scores = torch.matmul(Q, K.transpose(-1, -2)) / np.sqrt(Q.shape[1])
        attn = nn.Softmax(dim=-1)(scores)
        context = torch.matmul(attn, V)
        return context, attn

#sanity checking
q = torch.tensor([[[1.1,1.3],[0.9,0.8]]]).to(device)
k = torch.tensor([[[0.9,1],[0.2,2.1]]]).to(device)
v = torch.tensor([[[1.1,1.3],[0.9,0.8]]]).to(device)
sample = ScaledDotProductAttention().to(device)
sample(q,k,v)
```

```py
(tensor([[[0.9771, 0.9927],
          [0.9912, 1.0280]]], device='cuda:0'),
 tensor([[[0.3854, 0.6146],
          [0.4559, 0.5441]]], device='cuda:0'))
```

对于熟悉 MHSA 的人来说，请注意，这里没有掩码。如果你使用预制的 MHSA 实现，你几乎肯定会需要指定某种形式的掩码，因为 MHSA 几乎总是用于需要掩码注意力的上下文中。在 BERT 中，尽管如此，我们希望每个输入标记都能关注到其他所有输入标记，所以我们根本不需要掩码。

实际上，将这变成多头自注意力有点麻烦，主要是因为无聊的数据工程原因。我们需要将一批示例转换成查询、键和值，然后这些需要进一步分成多个头。这意味着我们实际上有两个轴需要并行化自注意力；批处理维度和一个新的头维度。

为了使这个工作正常，我决定将这两个维度压缩成一个维度，并将批量和头维度的组合视为仅仅是批维度。因为 PyTorch 自动通过假设它是批维度来并行化 0th 维度，我们可以通过将这两个维度压缩成一个维度来有效地并行化批量和头维度。

在我实际实现 MHSA 之前，我尝试了这些形状变换，对几个例子进行了实验，并想出了一些我认为有效的方法。

```py
#defining sample value matrix
#[batch_size x sequence_len x (query_key_dim * n_heads)]
#in this matrix, [0,1,2,3] represents the values for 2 heads across a single word vector
samp_val = torch.tensor([[[0,1,2,3],[4,5,6,7]],[[0,-1,-2,-3],[-4,-5,-6,-7]]])

#dividing into two heads
#[batch_size x sequence_len x query_key_dim x n_heads]
samp_val = samp_val.view(2,2,2,2)

#moving the head dimension next to the batch dimension
#[batch_size x n_heads x sequence_len x query_key_dim]
samp_val = samp_val.permute(0, 3, 1, 2)

#combining batch and head dimension
#[batch_size*n_heads x sequence_len x query_key_dim]
samp_val = samp_val.reshape(-1, 2, 2)

#that would be the input into mhsa, which would give back the same shape output
#now I want to unpack the mhsa back into the original shape
#[batch_size x sequence_len x (query_key_dim * n_heads)]
#if I do this right, the values should be exactly identical

#seperating heads
#[batch_size x n_heads x sequence_len x query_key_dim]
samp_val = samp_val.reshape(2,2,2,2)

#moving the head dimension to the end
#[batch_size x sequence_len x query_key_dim x n_heads]
samp_val = samp_val.permute(0, 2, 3, 1)

#combining the last dim to effectively concatonate the result of the heads
#[batch_size x sequence_len x query_key_dim*n_heads]
samp_val = samp_val.reshape(2, 2, -1)
samp_val
```

```py
#note how it's the same as the input. That implies
#that the transformations went well
tensor([[[ 0,  1,  2,  3],
         [ 4,  5,  6,  7]],

        [[ 0, -1, -2, -3],
         [-4, -5, -6, -7]]])
```

现在我已经从概念上明确了这些变换，我可以使用它们来构建 MHSA

```py
import torch
import torch.nn as nn

# Define constants
n_heads = 3
query_key_dim = 64
value_dim = 64

class MultiHeadSelfAttention(nn.Module):
    def __init__(self):
        super(MultiHeadSelfAttention, self).__init__()
        # Defining the linear layers that construct the query, key, and value
        self.W_Q = nn.Linear(d_model, query_key_dim * n_heads)   # Projects input to [batch x sequence x (q/k_dim*num_heads)]
        self.W_K = nn.Linear(d_model, query_key_dim * n_heads)   # Projects input to [batch x sequence x (q/k_dim*num_heads)]
        self.W_V = nn.Linear(d_model, value_dim * n_heads)       # Projects input to [batch x sequence x (v_dim*num_heads)]
        self.dot_prod_attn = ScaledDotProductAttention()         # Parameterless system that calculates attention
        self.proj_back = nn.Linear(value_dim * n_heads, d_model) # Projects final output of mhsa back into model dimension

    def forward(self, embedding):

        # passing embedding through dense networks
        qs = self.W_Q(embedding)  # [batch_size x sequence_len x (query_key_dim * n_heads)]
        ks = self.W_K(embedding)  # [batch_size x sequence_len x (query_key_dim * n_heads)]
        vs = self.W_V(embedding)  # [batch_size x sequence_len x (value_dim * n_heads)]

        #dividing out heads
        #[batch_size, sequence_len, q/k/v_dim, n_heads]
        qs = qs.view(batch_size, max_input_length, query_key_dim, n_heads)
        ks = ks.view(batch_size, max_input_length, query_key_dim, n_heads)
        vs = vs.view(batch_size, max_input_length, value_dim, n_heads)

        #moving the head dimension next to the batch dimension
        #[batch_size x n_heads x sequence_len x q/k/v_dim]
        qs = qs.permute(0, 3, 1, 2)
        ks = ks.permute(0, 3, 1, 2)
        vs = vs.permute(0, 3, 1, 2)

        #combining batch and head dimension
        #[batch_size*n_heads x sequence_len x q/k/v_dim]
        qs = qs.reshape(-1, max_input_length, query_key_dim)
        ks = ks.reshape(-1, max_input_length, query_key_dim)
        vs = vs.reshape(-1, max_input_length, value_dim)

        #passing batches/heads of self attention through attn
        #[batch_size*n_heads x sequence_len x q/k/v_dim]
        head_results, _ = self.dot_prod_attn(qs,ks,vs)

        #seperating heads
        #[batch_size x n_heads x sequence_len x v_dim]
        head_results = head_results.reshape(batch_size,n_heads,max_input_length,value_dim)

        #moving the head dimension to the end
        #[batch_size x sequence_len x query_key_dim x n_heads]
        head_results = head_results.permute(0, 2, 3, 1)

        #combining the last dim to effectively concatonate the result of the heads
        #[batch_size x sequence_len x query_key_dim*n_heads]
        head_results = head_results.reshape(batch_size, max_input_length, -1)

        #projecting result of head back into model dimension
        return self.proj_back(head_results)

# Example usage
sample_embeddings = torch.tensor([[[1.1] * d_model] * max_input_length] * batch_size).to(device)
print("Sample embeddings shape:", sample_embeddings.shape)

sample = MultiHeadSelfAttention().to(device)
output = sample(sample_embeddings)
print('Output shape of mhsa:', output.shape)
```

```py
# the output should be the same size as the input

Sample embeddings shape: torch.Size([128, 64, 256])
Output shape of mhsa: torch.Size([128, 64, 256])
```

在这里，我定义了一些我们将在训练中使用的常量。`n_heads`指定每个 MHSA 块中存在多少个注意力头，`query_key_dim`指定查询和键向量的大小，`value_dim`指定值向量的大小。

MHSA 有四组参数：

```py
self.W_Q = nn.Linear(d_model, query_key_dim * n_heads)   # Projects input to [batch x sequence x (q/k_dim*num_heads)]
self.W_K = nn.Linear(d_model, query_key_dim * n_heads)   # Projects input to [batch x sequence x (q/k_dim*num_heads)]
self.W_V = nn.Linear(d_model, value_dim * n_heads)       # Projects input to [batch x sequence x (v_dim*num_heads)]
self.proj_back = nn.Linear(value_dim * n_heads, d_model) # Projects final output of mhsa back into model dimension
```

这些都是密集线性网络。三个将模型的张量转换为 MHSA 的输入，一个将 MHSA 的输出转换回建模所需的形状。

我觉得这一点经常被忽略，我在很多之前的文章中也犯了这个错误。这些都是“点积密集网络”，这是 PyTorch 中的默认设置。基本上，这些适用于你空间中的所有向量，并假设最后一个维度是向量维度。所以如果你有一个形状为`[batch_size x sequence_length x input_dim]`的输入，并且你想将其转换为形状为`[batch_size x sequence_length x output_dim]`的输出，你可以使用`nn.Linear(input_dim, output_dim)`。这个网络具有将一个向量转换为另一个向量的参数，所以当你将其应用于输入时，你实际上是在所有`[batch_size x sequence_length]`向量上运行相同的模型。这意味着词向量之间没有交互，它们只是被重新表示为不同长度的新向量。

我们使用这些网络将我们的输入投影到查询、键和值

```py
# passing embedding through dense networks
qs = self.W_Q(embedding)  # [batch_size x sequence_len x (query_key_dim * n_heads)]
ks = self.W_K(embedding)  # [batch_size x sequence_len x (query_key_dim * n_heads)]
vs = self.W_V(embedding)  # [batch_size x sequence_len x (value_dim * n_heads)]
```

然后我们通过我们的重塑操作，通过 MHSA，然后重塑并输出结果。因此，我们已经为我们的 BERT 模型实现了多头自注意力。

## 点积前馈

我们已经在多头自注意力的查询、键和值的构建中实现了点积前馈，但这个过程也应用于模型标记本身，按照经典的 transformer 架构

![注意，在原始的 transformer 中，前馈操作是在编码器块（左侧的块）中的多头自注意力之后进行的。来源](img/d9282add8ccb4b25acb61756cefd6ce6.png)

注意，在原始的 transformer 中，前馈操作是在编码器块（左侧的块）中的多头自注意力之后进行的。[来源](https://arxiv.org/pdf/1706.03762.pdf)

就像在多头自注意力中一样，这将对每个单词向量单独应用神经网络，允许模型学习根据需要操纵单个向量。

```py
d_ff = 4*d_model

class PoswiseFeedForwardNet(nn.Module):
    def __init__(self):
        super(PoswiseFeedForwardNet, self).__init__()
        self.fc1 = nn.Linear(d_model, d_ff)
        self.fc2 = nn.Linear(d_ff, d_model)

    def forward(self, x):
        # (batch_size, len_seq, d_model) -> (batch_size, len_seq, d_ff) -> (batch_size, len_seq, d_model)
        return self.fc2(torch.nn.functional.gelu(self.fc1(x)))
```

在这个特定的实现中，我们使用神经网络将向量扩展到其长度的四倍，应用非线性激活函数，然后将这些数据压缩回原始模型维度长度（在这个例子中是 256）。

如果你对这个主题不熟悉，我在[这篇文章](https://medium.com/towards-data-science/ai-for-the-absolute-novice-intuitively-and-exhaustively-explained-7b353a31e6d7)中描述了非线性激活函数。基本上，我们允许我们的模型将每个单词向量拉伸成更大的表示，允许模型以多种方式表示每个向量，然后我们通过一个函数将更大的表示传递过去，该函数以复杂的方式操纵向量。模型可以学习利用大量复杂表示来创建更好的词向量，然后这些向量被压缩回原始建模维度。

## 编码器块

现在我们已经搞定了多头自注意力和点积前馈，我们可以实现整个编码器块。

```py
class EncoderBlock(nn.Module):
    def __init__(self):
        super(EncoderBlock, self).__init__()
        self.mhsa = MultiHeadSelfAttention()
        self.pwff = PoswiseFeedForwardNet()

    def forward(self, x):
        mhsa_output = self.mhsa(x)
        skip1 = mhsa_output + x
        pwff_output = self.pwff(skip1)
        skip2 = skip1+pwff_output
        return skip2
```

这里我们：

1.  通过多头自注意力机制传递输入

1.  将原始输入添加到 MHSA 的输出中，结合两者，创建第一个跳过连接。

1.  将其通过点积前馈层传递

1.  将点积前馈层的输出添加到之前的跳过连接输出中，创建第二个跳过连接。

跳过连接背后有许多有趣的原理，但就我们的目的而言，我们可以这样说：它们通过将简单和更复杂的信息结合起来，帮助模型更容易地学习，允许模型利用这两者来发挥其优势。

想起来，我可能应该添加层归一化。如果你做得恰当，你可能会想在第二个跳过连接后通过 `torch.nn.LayerNorm` 来做。无论如何，就这个演示而言，这是一个小细节，所以随便吧。让我们转到有趣的部分，实际上构建 BERT 吧！

## 构建 BERT

我们已经到达了。我们可以把所有的拼图放在一起来构建一个 BERT 模型。

```py
n_layers = 1

class BERT(nn.Module):
    def __init__(self):
        super(BERT, self).__init__()
        #for converting tokens into vector embeddings
        self.embedding = Embedding()
        #encoder blocks
        self.encoder_blocks = nn.ModuleList([EncoderBlock() for _ in range(n_layers)])
        #for decoding a word vector (or tensor of them) into token predictions
        self.decoder = nn.Linear(d_model, tokenizer.vocab_size, bias=False)
        #for converting the first output token into a binary classification
        self.classifier = nn.Linear(d_model, 1, bias=False)

    def forward(self, x, seg, masked_token_locations):

        #x of shape [batch x seq_len x model_dim]
        embeddings = self.embedding(x, seg)
        x = embeddings
        for block in self.encoder_blocks:
            x = block(x)

        #passing first token through classifier
        clsf_logits = self.classifier(x[:,0,:])

        #passing masked tokens through decoder
        masked_token_embeddings = embeddings[masked_token_locations.bool()]
        token_logits = self.decoder(masked_token_embeddings)

        return clsf_logits, token_logits
```

如果你理解了我们之前已经创建的两个主要子组件，BERT 就相当直接了：

1.  它有一个嵌入子模块，将输入的 token_ids 转换为向量

1.  它包含一系列编码器块，这些块通过操作输入来创建密集且意义丰富的表示。在底层，这些块由多头自注意力和点积前馈层组成。

唯一的新事物是`解码器`和`分类器`，这些用于将最后编码层输出的某些向量转换为预测。`分类器`查看第一个输入标记，在输入中总是 `[CLS]`（我们就是这样设置数据的）并预测输入中的句子是否属于一起。

```py
#for every example in the batch, this takes the first vector and 
#passes it to the classifier linear netowrk for prediction.
clsf_logits = self.classifier(x[:,0,:])
```

注意分类器被定义为一个输出大小为 1 的线性网络。

```py
#for converting the first output token into a binary classification
self.classifier = nn.Linear(d_model, 1, bias=False)
```

这是因为我们正在进行二元分类（是或否）。预测值超过 0.5 将被解释为真，而预测值小于 0.5 将被解释为假。

`decoder`做类似的事情，但它查看所有掩码标记，并且不是做出真或假的预测，而是必须预测应该在那里的是什么标记。因此，输出长度为`tokenizer.vocab_size`，这意味着我们预测，在所有标记中，哪个标记是一个特定的掩码词。

输出被称为"logits"的原因是一个微妙的少量数据科学话题。如果你有兴趣，可以自由地谷歌一下 logits 和概率之间的区别。此外，我仅使用一个解码器块来加速训练（`n_layers`）。如果你自己构建 BERT 模型，我预计至少会有几个解码器块堆叠在一起。

然后，我们就构建了一个 BERT 模型。现在我们需要在我们的数据上对其进行预训练。

## 预训练 BERT

如果你已经熟悉 PyTorch（如果你已经走到这一步，我多少会假设你是的。如果不是，那也很好！），你可能会认出这段代码。现在我们的模型和数据已经设置好了，实际的训练过程相当直接。

```py
import torch
import torch.nn as nn
import torch.optim as optim
from tqdm import tqdm

model = BERT().to(device)
token_criterion = nn.CrossEntropyLoss()  # Expect indices, not one-hot vectors
classification_criterion = nn.BCEWithLogitsLoss()  # For logits directly
optimizer = optim.Adam(model.parameters(), lr=0.001)

#keeping track of the losses across all epochs
losses = [[]]

#these epochs can take a while, keeping it at a fairly small number
for epoch in range(4):
    for sequence_batch, location_batch, classtarg_batch in tqdm(zip(sequence_tokens_batches, sentence_location_batches, is_positives_batches)):
        # Zeroing out gradients from last iteration
        optimizer.zero_grad()

        # Masking the tokens in the input sequence
        masked_tokens, masked_token_locations = mask_batch(sequence_batch)

        # Generating class and masked token predictions
        clsf_logits, token_logits = model(masked_tokens, location_batch, masked_token_locations)

        # Setting up target for masked token prediction
        masked_token_targets = sequence_batch[masked_token_locations.bool()]

        # Calculating loss for next sentence classification
        loss_clsf = classification_criterion(clsf_logits.squeeze(), classtarg_batch.float())

        # Calculating loss for masked language modeling
        loss_mlm = token_criterion(token_logits, masked_token_targets)

        # Combining losses
        loss = loss_mlm + loss_clsf

        #keeping track of loss across the current epoch
        losses[-1].append(float(loss))

        # Backpropagation
        loss.backward()
        optimizer.step()

    print(f'=======Epoch {epoch} Completed=======')
    print(f'average loss in epoch: {np.mean(losses[-1])}')
    losses.append([])
```

工作中的亮点：

1.  我们定义我们的模型，并将其放置在设备（GPU）上。

1.  我们定义"标准"，这些是计算从掩码语言模型和下一个句子预测中损失的函数。

1.  我们定义一个优化器，它将查看损失有多大，并相应地更新模型。

1.  我们在 n 个 epoch 中遍历所有数据，在这种情况下是 4。

1.  我们遍历数据的所有批次。

1.  我们使用我们之前定义的掩码函数随机掩码我们的批次。

1.  我们将掩码标记、位置信息和掩码标记的位置信息通过模型运行。我们得到对下一个句子预测的预测以及模型认为每个掩码标记应该是什么的预测。

1.  我们将我们的预测通过每个相应的标准，与应该有的输出，来计算损失。

1.  我们调用`loss.backward()`来计算模型应该如何改变以减少在这个特定示例中的错误。

1.  我们允许优化器根据模型在此批次上的表现来更新模型

最后，我们可以看到，随着损失值的持续下降，模型在数据上有所改进。

```py
7318it [13:50,  8.81it/s]
=======Epoch 0 Completed=======
average loss in epoch: 7.652484150003233
7318it [13:50,  8.81it/s]
=======Epoch 1 Completed=======
average loss in epoch: 7.468071281339797
7318it [13:50,  8.81it/s]
=======Epoch 2 Completed=======
average loss in epoch: 7.4392927800674
7318it [13:49,  8.82it/s]
=======Epoch 3 Completed=======
average loss in epoch: 7.4234244145145505
```

在这个背景下，损失是一个抽象概念，通常表示模型有多错误，但没有理想的损失值。在这个环境中，只要数字在下降，就意味着模型正在变得不那么错误，这意味着模型正在学习理解文本。如果我们有一个更大的模型、更多的数据，并且训练时间更长，那么这个数字很可能会在许多个 epoch 中持续下降，使模型在理解文本方面变得非常好。

## 微调

因此，我们现在有一个对文本有一定理解的 BERT 模型。让我们用它来做点事情。

`amazon_polarity` 数据集是来自亚马逊的一个公开数据集，其中包含有关评论是否为正面的信息。它包含大量评论标题、评论内容和标签，说明评论是正面还是负面。

```py
"""Loading the dataset and printing out an example
"""
fine_tune_ds = load_dataset("fancyzhx/amazon_polarity")
for elem in fine_tune_ds['train']:
    print(elem)
    break
```

```py
{'label': 1, 'title': 'Stuning even for the non-gamer', 'content': 'This sound track was beautiful! It paints the senery in your mind so well I would recomend it even to people who hate vid. game music! I have played the game Chrono Cross but out of all of the games I have ever played it has the best music! It backs away from crude keyboarding and takes a fresher step with grate guitars and soulful orchestras. It would impress anyone who cares to listen! ^_^'}
```

我们将使用这些数据来微调我们的 BERT 模型，以预测评论是正面还是负面。

首先，我们需要将数据转换为在 BERT 模型中有意义的格式。这个过程的确切方法可能因任务而异。幸运的是，这个数据集由句子对（标题和内容）组成，因此我们可以像之前格式化预训练数据一样格式化微调数据。参见上一节“定义训练批次”以了解这种方法的分析。

```py
"""Turning the data from the amazon dataset into something compatible with BERT
"""
def preprocess_data(data, max_num = 100000):
    data_tokens = []
    data_positional = []
    data_targets = []

    #unpacking data
    for i, elem in enumerate(data):

        #tokenizing the title and content
        sentence1 = elem['title']
        sentence2 = elem['content']
        tokens = tokenizer([sentence1, sentence2])
        sentence1_tokens = tokens['input_ids'][0]
        sentence2_tokens = tokens['input_ids'][1]

        # Trimming down tokens
        if len(sentence1_tokens) + len(sentence2_tokens) > max_input_length:
            sentence1_tokens = [101] + sentence1_tokens[-int(max_input_length / 2) + 1:]
            sentence2_tokens = sentence2_tokens[:int(max_input_length / 2) - 1] + [102]

        # Creating sentence tokens
        sentence_tokens = [0] * len(sentence1_tokens) + [1] * len(sentence2_tokens)

        # Combining and padding
        pad_num = max_input_length - (len(sentence1_tokens) + len(sentence2_tokens))
        sequence_tokens = sentence1_tokens + sentence2_tokens + [0] * pad_num
        sentence_location_tokens = sentence_tokens + [1] * pad_num

        data_tokens.append(sequence_tokens)
        data_positional.append(sentence_location_tokens)
        data_targets.append(elem['label'])

        if i > max_num: break

    return torch.tensor(data_positional), torch.tensor(data_tokens), torch.tensor(data_targets)

#processing data into modeling data
train_pos, train_tok, train_targ = preprocess_data(fine_tune_ds['train'])
test_pos, test_tok, test_targ = preprocess_data(fine_tune_ds['test'])

#moving training to device
train_pos = train_pos.to(device)
train_tok = train_tok.to(device)
train_targ = train_targ.to(device)

#moving testing to device
test_pos = test_pos.to(device)
test_tok = test_tok.to(device)
test_targ = test_targ.to(device)
```

在微调之前，让我们用随机初始化的模型替换分类器。这允许我们保留 BERT 的一般语言理解能力，但在进行分类的模型部分从头开始，这是很好的，因为我们正在分类完全不同的事物。

```py
# Replacing classification head with a new head
# the new training objective is still binary classification,
# except these parameters will be used to decide if a
# review was positive or negative
model.classifier = nn.Linear(d_model, 1, bias=False).to(device)

# resetting the optimizer to have access to the parameters of the new head
optimizer = optim.Adam(model.parameters(), lr=0.001)
```

然后，我们可以运行之前的相同训练代码，但针对微调数据集和带有新分类头的预训练模型。在这里，我们不在乎掩码语言建模目标，所以我将原始标记传递给模型而不是掩码标记。如果你想正确地做这件事，你会人工创建一个全零的掩码，但我没有这个想法。

```py
ft_losses = [[]*1]

for epoch in range(5):
    for i in tqdm(range(0, train_pos.shape[0], batch_size)):

        if i+batch_size>=train_pos.shape[0]:
            break

        #getting batch
        train_pos_batch = train_pos[i:i+batch_size]
        train_tok_batch = train_tok[i:i+batch_size]
        train_targ_batch = train_targ[i:i+batch_size]

        # Zeroing out gradients from last iteration
        optimizer.zero_grad()

        # Masking the tokens in the input sequence
        masked_tokens, masked_token_locations = mask_batch(train_tok_batch)

        # Generating class and masked token predictions
        clsf_logits, token_logits = model(train_tok_batch, train_pos_batch, masked_token_locations)

        # Setting up target for masked token prediction
        masked_token_targets = sequence_batch[masked_token_locations.bool()]

        # Calculating loss for next sentence classification
        loss_clsf = classification_criterion(clsf_logits.squeeze(), train_targ_batch.float())

        # Combining losses
        loss = loss_clsf

        ft_losses[-1].append(float(loss))

        # Backpropagation
        loss.backward()
        optimizer.step()

    print(f'=======Epoch {epoch} Completed=======')
    print(f'average loss in epoch: {np.mean(ft_losses[-1])}')
    losses.append([])
```

实际上，当我运行这个模型时，我忘记更改任何代码，所以我仍然在优化掩码语言建模以及优化正面或负面评论的分类。我相信你可以尝试那种策略，可能会有一些好处，让模型更好地理解评论中使用的特定文本类型。

无论如何，模型变得更好了

```py
100%|█████████▉| 781/782 [01:13<00:00, 10.60it/s]
=======Epoch 0 Completed=======
average loss in epoch: 5.904687740433384
100%|█████████▉| 781/782 [01:13<00:00, 10.65it/s]
=======Epoch 1 Completed=======
average loss in epoch: 5.426271478894731
100%|█████████▉| 781/782 [01:13<00:00, 10.57it/s]
=======Epoch 2 Completed=======
average loss in epoch: 5.234847757687082
100%|█████████▉| 781/782 [01:13<00:00, 10.60it/s]
=======Epoch 3 Completed=======
average loss in epoch: 5.128661873245972
100%|█████████▉| 781/782 [01:13<00:00, 10.61it/s]
=======Epoch 4 Completed=======
average loss in epoch: 5.058861758614319
```

这个数据集有一个测试集，因此我们可以应用这个微调过的 BERT 模型来查看它在分类之前从未见过的评论时的表现如何。

```py
is_correct = []
predicted_class = []
original_class = []

for i in tqdm(range(0, test_pos.shape[0], batch_size)):

    if i+batch_size>=test_pos.shape[0]:
            break

    #getting batch
    test_pos_batch = test_pos[i:i+batch_size]
    test_tok_batch = test_tok[i:i+batch_size]
    test_targ_batch = test_targ[i:i+batch_size]

    #making prediction, not masking anything
    clsf_logits, _ = model(test_tok_batch, test_pos_batch, torch.zeros(test_pos_batch.shape))

    #converting logits to probabilities then rounding to classifications
    res = torch.sigmoid(clsf_logits).round().squeeze()

    #keeping track of the original class (positive or negative) and if the model was correct
    original_class.extend(np.array(test_targ_batch.to('cpu')))
    is_correct.extend(np.array((res == test_targ_batch).to('cpu')))
    predicted_class.extend(np.array(res.detach().to('cpu')))

#accuracy
sum(list(is_correct))/len(is_correct)
```

```py
0.7686259603072984
```

因此，我们得到了一个能够以 77% 的准确率分类评论是正面还是负面的模型。这可能听起来并不那么令人印象深刻，但在这个例子中使用的 BERT 模型几乎可以忽略不计。如果你使用更多的编码器块、更大的模型维度，并调整一些其他模型参数，我认为你很容易就能超过 90%。事实上，如果你已经走到这一步，我认为你应该尝试一下。

## 结论

另一篇大文章，希望你喜欢！

在这篇文章中，我们简要回顾了 BERT 的前身——Transformer，然后探讨了 Transformer 的编码器组件如何用于理解文本，以及 BERT 如何通过掩码语言建模和下一句预测来鼓励在预训练过程中的文本理解。然后我们讨论了如何对该模型进行微调，通常是在模型内部交换投影头之后，将那种通用的文本理解应用于特定问题。

在我们覆盖了理论之后，我们实际上创建了一个 BERT 风格的模型。我们探讨了分词、数据处理、嵌入、多头自注意力、点积前馈、预训练和微调。在那个过程的最后，我们创建了一个 BERT 风格的模型，在维基百科文章上训练它以理解文本，然后微调它以判断产品评论是正面还是负面。

## 直观且详尽的解释

在 IAEE，您可以找到：

+   长篇内容，就像您刚才阅读的文章一样

+   基于我的数据科学家、工程总监和企业家经验的思想碎片

+   一个专注于学习 AI 的 Discord 社区

+   定期讲座和办公时间

![加入 IAEE](img/6e43b0b8608602d5c6ef02d349091e4d.png)

[加入 IAEE](https://iaee.substack.com/)
