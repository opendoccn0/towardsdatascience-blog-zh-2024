# 向无限 LLM 上下文窗口迈进

> 原文：[`towardsdatascience.com/towards-infinite-llm-context-windows-e099225abaaf`](https://towardsdatascience.com/towards-infinite-llm-context-windows-e099225abaaf)

### 所有这一切都始于 GPT 拥有 512 个标记的输入上下文窗口。仅仅 5 年后，最新的 LLMs 就能够处理超过 1M 的上下文输入。极限在哪里？

![](img/0b73f55102b9348e96a9daab7658b89d.png)

我喜欢将**LLMs**（特别是模型的参数，即神经网络层的权重和注意力机制的权重）想象成一个庞大的记忆库，里面充满了关于世界的广泛信息，以及如何处理文本的语言知识。这就像模型在预训练期间（以及可选的微调期间）学习到的静态知识；这是一个所有与模型对话都可以重复使用的共同核心。另一方面，**输入上下文**是魔法发生的地方。这就像向模型传递一张带有特殊指示或信息的便条。这可以是从我们想要回答的问题到我们拥有的独特信息，甚至是与模型过去的聊天历史。这是给模型赋予个人记忆的一种方式。

## 上下文大小的演变

LLM 的一个关键特性是其输入上下文大小。它可以定义为语言模型在生成响应时考虑的单词数量（或更准确地说，是**[标记](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them)**）。上下文越长，可以传递给模型的“个人”信息（或“上下文”信息，因此得名）就越多。这就是为什么研究人员努力提供新技术，以使模型能够拥有更长和更长的上下文窗口。

OpenAI 于[2018 年 6 月](https://openai.com/research/language-unsupervised)宣布的第一个 GPT，其上下文大小仅为 512 个标记。其继任者 GPT-2，在几乎[1.5 年后](https://openai.com/research/gpt-2-1-5b-release)宣布，将上下文大小翻倍。随后出现了第一个流行明星级 LLM——GPT-3（于[2021 年 5 月](https://arxiv.org/pdf/2005.14165.pdf)宣布，但于[2021 年 11 月](https://openai.com/blog/api-no-waitlist)公开提供）——再次将其翻倍，达到 2048 个标记。随后是 GPT-3.5，其上下文大小为 16K 个标记。后续模型进一步推动了这些界限。

下面的图表显示了 OpenAI GPT 模型连续几代随时间演化的情况。请注意上下文大小的对数垂直刻度。直到 2022 年，OpenAI 是市场上唯一的游戏玩家。然而，他们通过训练具有越来越长上下文窗口的新模型来挑战自己。最近，他们被竞争对手赶上甚至超过了。在你继续前进之前，停顿一下。你能说出最近实现这一点的模型吗？它们在下面的图表中以灰色点标记（悬停在它们上面，以了解它们是什么）。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fdatawrapper.dwcdn.net%2FUyC7R%2F5%2F&display_name=Datawrapper&url=https%3A%2F%2Fdatawrapper.dwcdn.net%2FUyC7R%2F5%2F&image=https%3A%2F%2Fdatawrapper.dwcdn.net%2FUyC7R%2Fplain-s.png%3Fv%3D5&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=dwcdn`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fdatawrapper.dwcdn.net%2FUyC7R%2F5%2F&display_name=Datawrapper&url=https%3A%2F%2Fdatawrapper.dwcdn.net%2FUyC7R%2F5%2F&image=https%3A%2F%2Fdatawrapper.dwcdn.net%2FUyC7R%2Fplain-s.png%3Fv%3D5&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=dwcdn)

自 2023 年初以来，各种供应商提出了多样化的模型，这些模型提供了不同的上下文大小。然而，最大的供应商在提供具有仍在增长的上下文长度的 LLM（大型语言模型）方面展开了竞争。Mistral AI 的 Mixtral 8x7B 模型配备了 32K 的上下文大小。MosaicML 的 MPT-7B-StoryWriter-65k+模型配备了超过 65K 的上下文窗口。最新的模型，如谷歌的 Gemini 1.5 Pro 和 Anthropic 的 Claude 3，更是跃进了一大步，分别提供了惊人的 128K 和 200K 个 token（两者都有可能扩展到甚至 1M 个 token）。即使是微软最近也发布了 Phi-3 模型，其上下文窗口为 128K，而其所有前辈（Phi-1、Phi-1.5、Phi-2）的窗口仅为 2K。

这种进展不仅说明了技术进步，也表明了我们对与 AI 互动方式的根本转变——旨在提供越来越多个性化的信息，同时不失连贯性和上下文。

让我们更深入地看看 2023 年开始的新 LLM（大型语言模型）的爆炸式增长。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fdatawrapper.dwcdn.net%2FTUnwS%2F10%2F&display_name=Datawrapper&url=http%3A%2F%2Fdatawrapper.dwcdn.net%2FTUnwS%2F10%2F&image=https%3A%2F%2Fdatawrapper.dwcdn.net%2FTUnwS%2Fplain-s.png%3Fv%3D10&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=dwcdn`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fdatawrapper.dwcdn.net%2FTUnwS%2F10%2F&display_name=Datawrapper&url=http%3A%2F%2Fdatawrapper.dwcdn.net%2FTUnwS%2F10%2F&image=https%3A%2F%2Fdatawrapper.dwcdn.net%2FTUnwS%2Fplain-s.png%3Fv%3D10&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=dwcdn)

引人注目的是，来自不同供应商的模型在上下文大小上的巨大多样性。这些模型在其他关键特征上也存在显著差异，如它们的规模（即它们的参数数量——模型的“静态”部分的大小）。因此，人们可能会想知道是什么驱使这种多样性。在这里需要注意的是，上下文大小通常与模型的规模（以参数数量表示）相匹配。

LLMs（大型语言模型）在规模上的这种变化突显了向专门应用转变的重要趋势，而不是一刀切的方法。较小的 LLMs（称为小型语言模型 – SLMs）在训练和托管方面的成本显著降低。将它们微调并转化为专门的 SLMs 也更加经济高效，对于特定领域的相关任务，这些 SLMs 可能以极小的成本达到与 LLMs 相当的性能。

另一方面，存在一些旗舰级的大型 LLMs，它们的训练、托管和微调成本极高。然而，它们能够以相当的质量处理各种任务（需要微调）并具备更高的推理能力。

## 感知规模

因此，100K+个 token 的上下文窗口大小被认为是较大的，但具体意味着什么呢？为了了解这种大小提示中可以传递多少数据，请注意，100K 个 token 相当于：

+   英文文本约 165 页 A4 纸（假设 12pt 字体大小，1.5 行间距，每页 400-500 个单词，每个 token 约 3/4 个单词）

+   Python 中的 10K 行代码（loc）（假设每行代码约 10 个 token；基于自己的分析）

如果你想测试表示给定特定文本所需的 token 数量，可以使用来自 OpenAI 的免费工具：[OpenAI Tokenizer](https://platform.openai.com/tokenizer)。请注意，不同的 LLMs 使用不同的 tokenizer，因此结果可能会有所不同。

## 规模成本

规模的另一个方面是与使用如此大上下文相关的成本。截至 2024 年 4 月，通过 API（按 token 计费）传递 100K 个输入 token 的成本为：

+   Claude 3 Haiku 的费用为 0.025 美元（每 1M tokens 0.25 美元）

+   Command-R 的费用为 0.05 美元（每 1M tokens 0.50 美元）

+   Claude 3 Sonnet 的费用为 0.30 美元（每 1M tokens 3 美元）

+   Gemini 1.5 Pro 的费用为 0.70 美元（每 1M tokens 7 美元）

+   GPT 4 Turbo 的费用为 1.00 美元（每 1M tokens 10 美元）

+   Claude 3 Opus 的费用为 1.50 美元（每 1M tokens 15 美元）

备注：上述价格是针对输入 token 的。输出 token 的价格是输入 token 的 3 倍到 5 倍（取决于模型）。

重要的是要意识到**LLMs 是无状态的**，这意味着它们不会记住之前对话中传递给它们（在输入上下文中）的内容。因此，每次都必须在输入上下文中包含所有重要信息。

想象一个聊天机器人。它应该能够记住在对话中之前告诉它的内容。因此，随着每条新消息的到来，必须将迄今为止的对话历史传递给它。随着我们将所有过去的信息（以及模型响应）堆叠到输入上下文中，我们增加了处理每个连续问题的成本。因此，与基于 GPT 4 Turbo 或 Claude 3 Opus 等模型的机器人进行长时间对话，如果输入上下文中累积了不受约束的聊天历史，最终可能导致每条消息高达 1 美元的成本。这太贵了。

因此，虽然拥有这些非常长的上下文窗口听起来似乎合理，并且在某些特定场景中可能非常有用，但必须仔细考虑与之相关的成本。

## 社区驱动的上下文扩展

当基础模型的研究人员竞相为新的 LLM 提供越来越长的上下文窗口时，研究人员和开源社区中存在一个有趣的现象。他们可以访问开源的基础 LLM 模型（如 Llama 系列模型），并应用各种技术通过扩展它们的输入上下文窗口来创建基础模型的变体。

一个很好的例子是 Matt Shumer 最近对 Llama 3 模型的扩展，从原始的 8K 上下文窗口扩展到 16K 标记：[mattshumer/Llama-3–8B-16K](https://huggingface.co/mattshumer/Llama-3-8B-16K)。或者进一步扩展到 24K 上下文窗口（并针对角色扮演进行微调）：[openlynn/Llama-3-Soliloquy-8B](https://huggingface.co/openlynn/Llama-3-Soliloquy-8B)。甚至更多 – 到 64K：[winglian/Llama-3–8b-64k-PoSE](https://huggingface.co/winglian/Llama-3-8b-64k-PoSE)。

一种主流的上下文扩展技术是**RoPE**（旋转位置嵌入；详见[[2104.09864] RoFormer：带有旋转位置嵌入的增强 Transformer (arxiv.org)](https://arxiv.org/abs/2104.09864)以获取详细信息）。RoPE 将关于标记位置的信息嵌入到模型中，使模型能够理解即使在较长的文本片段中也能理解标记的顺序。它还根据每个标记在序列中的位置旋转位置嵌入。这种旋转为模型提供了一种一致的方式来识别标记位置，即使上下文窗口扩大也是如此。还有一些基于（或与）RoPE 的全新技术，例如：

+   **YaRN** – 详见[[2309.00071] YaRN：大型语言模型高效上下文窗口扩展 (arxiv.org)](https://arxiv.org/abs/2309.00071)研究论文以及[GitHub – jquesnelle/yarn](https://github.com/jquesnelle/yarn)以获取源代码和 Llama 2 扩展的示例

+   **PoSE** – 详见[[2309.10400] PoSE：通过位置跳过训练高效扩展 LLM 上下文窗口 (arxiv.org)](https://arxiv.org/abs/2309.10400)研究论文以及[GitHub – dwzhu-pku/PoSE](https://github.com/dwzhu-pku/PoSE)以获取源代码

+   **LongRoPE** – 详细内容请参阅 [[2402.13753v1] LongRoPE: Extending LLM Context Window Beyond 2 Million Tokens (arxiv.org)](https://arxiv.org/abs/2402.13753v1) 研究论文，源代码请见 [GitHub – jshuadvd/LongRoPE](https://github.com/jshuadvd/LongRoPE)

## 向无限上下文窗口迈进

有不同的方法可以扩展上下文窗口。一些作者声称具有无限扩展的能力。例如，正如 PoSE 的作者所陈述的：

> [...] 我们的方法可以潜在地支持无限长度，仅限于推理中的内存使用。

其他，如 [2401.01325] **LLM Maybe LongLM**: Self-Extend LLM Context Window Without Tuning (arxiv.org) 的作者声称：

> [...] 大型语言模型应该具有处理长上下文的内在能力。

我不会深入探讨这些方法的细节；我只是想强调，即将实现非常长上下文窗口的新记录。那么，限制在哪里？创建具有如此巨大上下文窗口的 LLM 是否有意义？

当然，有一些用例可以从这样大的上下文窗口中受益。想象一下，粘贴整个代码库（包括所有依赖项）的一些麻烦和复杂的库，并让 LLM 一次性分析它会有多方便。或者让 LLM 在上下文中回答与一些极其冗长的合同及其所有附件和相关文件相关的问题。对于这样的临时操作，具有巨大上下文窗口的 LLM 是完美的。

现在想象一个可以接受无限提示的大型语言模型，并且它还能记住所有之前的提示和生成的答案。嗯……这已经可行了。你可以为任何具有有限上下文窗口的 LLM 创建一个包装器，该包装器将内部存储所有处理过的提示及其答案，并且对于每个新的输入提示，都会用从其内部存储中检索到的相关信息来扩展它。

有没有觉得耳熟？这正是 RAG 的内容。如果你想了解更多关于这种技术的信息，我确实推荐阅读 [2312.10997] **Retrieval-Augmented Generation for Large Language Models: A Survey** (arxiv.org)，它解释了 RAG 是什么，详细审查了其构建模块，详细介绍了该领域的最新技术和方法，并介绍了评估框架和基准测试过程。

![来自 "Retrieval-Augmented Generation for Large Language Models: A Survey" 的朴素 RAG 解释器 | 来源：RAG-Survey/images/Survey/RAG_case.png 在 main](img/f19e6f0e1a7229c4c6d94763747463a6.png)

来自 "Retrieval-Augmented Generation for Large Language Models: A Survey" 的朴素 RAG 解释器 | 来源：[RAG-Survey/images/Survey/RAG_case.png 在 main](https://github.com/Tongji-KGLLM/RAG-Survey/blob/main/images/Survey/RAG_case.png)

## 最后的想法

当你尝试将大量信息放入 LLM 的输入上下文中时，回顾一下我们从 GPT-3 的 2048 个标记上下文窗口到 Claude 3 和 Gemini 1.5 Pro 等模型的 1M+上下文广阔视野的快速旅程。下一个要跨越的边界是什么？

在你对由极长上下文窗口带来的新颖可能性过于兴奋之前，请记住使用它们的成本。每个标记都很重要！

所以最终，也许一个可靠的 RAG（Retrieval-Augmented Generation）是一个更好的选择，尤其是在成本是一个重要因素的重量级企业/商业用例中。

* * *

## 🖐 🤓👉 有趣的事实

你有没有想过我们的记忆工作方式就像 LLM 的上下文窗口？对我来说，它类似于人类有限的短期记忆容量。就像 LLMs 可以在它们的上下文中管理一定数量的标记一样，人类的短期记忆通常可以一次容纳 7 条信息。这个神奇数字 7 不是一个单独项目的确切计数；它更多的是关于“信息块”。

以电话号码为例。你不是单独记住每个数字；你将它们分成组，使其更容易回忆。另一个类比是购物清单：你记住清单中的项目（或者甚至可能是严格相关的项目组），而不是它们名称或描述中的特定单词。这就是为什么你可能看到人们将复杂信息分解成可管理的块来更好地记住它们（另一方面，这也是标记化过程的一个非常好的类比）。这是我们甚至没有意识到就使用的技巧。

所以，下次当你试图记住购物清单或某人的电话号码时，把它想象成你大脑的上下文窗口在工作，就像一个大型语言模型（LLM）。这全部关乎于将信息块化并最大化在紧凑空间中能容纳的内容。

哦……如果你想知道为什么这个神奇数字是 7，请参考[神奇的数字七加减二 - 维基百科](https://en.wikipedia.org/wiki/The_Magical_Number_Seven,_Plus_or_Minus_Two)。
