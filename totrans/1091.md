# Llama 的演变：从 Llama 1 到 Llama 3.1

> 原文：[`towardsdatascience.com/the-evolution-of-llama-from-llama-1-to-llama-3-1-13c4ebe96258`](https://towardsdatascience.com/the-evolution-of-llama-from-llama-1-to-llama-3-1-13c4ebe96258)

*本文与 Rafael Guedes 共同撰写。*

## 简介

Meta 已经发布了其大型语言模型（LLM）Llama 的三个主要版本，以及一个较小的更新（版本 3.1）。Llama 在 2023 年初的首次发布标志着自然语言处理（NLP）开源社区的一大步。Meta 通过分享其最新的 LLM 版本，一直致力于这个社区。

为了确保正确性，我们应该区分开放和开源的 LLM。开源软件传统上在其特定的公共使用和修改许可下提供其源代码。在 LLM 的背景下，开放 LLM 通常会公开模型权重和初始代码。同时，开源 LLM 还会以许可协议的方式分享整个训练过程，包括训练数据。今天的大多数模型，包括 Meta 的 Llama，都属于开放 LLM 类别，因为它们没有发布用于训练的数据集。

Llama 经历了三次关键架构迭代。版本 1 在原始 Transformer 架构中引入了几个改进。版本 2 在更大的模型中实现了分组查询注意力（GQA）。版本 3 将 GQA 扩展到较小的模型，引入了一个更高效的分词器并扩大了词汇量。版本 3.1 没有改变核心架构。更大的变化是训练数据的清理过程、更长的上下文长度以及额外支持的语言。

本文探讨了 Llama 的架构演变，突出了关键进展及其对未来 LLM 的影响。它以一个实际实验结束，比较了 Llama 2 和 Llama 3，使用推理速度、答案长度和相对答案质量（RAQ）框架 [1] 等指标评估它们在特定任务上的性能。RAQ 提供了一个基于其相对于真实答案的准确性的客观排名框架来测试 LLM 的答案，这使得它对于评估特定用例特别有用。

![图 1：Llama 系列（作者与 DALL-E 合作）](img/9beb300693fe8d3504a166928fbc4090.png)

图 1：Llama 系列（作者与 DALL-E 合作）

和往常一样，代码可在我们的 [GitHub](https://github.com/zaai-ai/lab) 上找到。

## Llama：一个开源 LLM 系列

### Llama 1：第一个模型

这个系列的第一款模型，Llama 1 [2]，是基于 Vaswani 等人在 2017 年开发的编码器-解码器 Transformer 架构构建的。它（并且至今仍然是）NLP 领域的一项重大突破，也是所有 LLM 模型的骨干架构。

Llama 1 在其核心架构中使用了它，并结合了几个改进，例如：

**预归一化**

受到 GPT3 [4] 架构中实现的训练稳定性改进的启发，Llama 1 也归一化了每个 transformer 子层的输入，而不仅仅是输出，如图 2 所示。

![图 2：原始和 Llama 1 架构之间的差异，其中子层 transformer 中的每个输入都被归一化（作者图片）](img/5926913adf85d8a09b24fdf532ea40c6.png)

图 2：原始和 Llama 1 架构之间的差异，其中子层 transformer 中的每个输入都被归一化（作者图片）

此外，他们用 RMSNorm [5] 替换了传统的 LayerNorm 函数，这更具有计算效率，同时保持了训练稳定性和增加了模型收敛性。

RMSNorm 由于其作者证明了 LayerNorm 的好处来自于缩放不变性而不是重新中心不变性，因此实现了更好的效率。这一洞察使他们能够从归一化过程中去除均值计算，使其更简单、同样有效且效率显著更高。

![图 3：LayerNorm 和 RMSNorm 之间的方程差异（作者图片）](img/de42ab55dcc9e01233df4c60e2bbe289.png)

图 3：LayerNorm 和 RMSNorm 之间的方程差异（作者图片）

**SwiGLU 激活函数**

关于激活函数，作者决定用 SwiGLU [6] 函数替换众所周知的 ReLU，该函数已被证明可以提高模型性能。这两个函数之间的主要区别是：

+   ReLU 将所有负值转换为 0，如果它是正的，则返回相同的值。

+   SwiGLU 有一个可训练的参数β，它控制插值的程度。随着β的增加，行为变得越来越类似于 ReLU，如图 4 所示。

![图 4：ReLU 和 SwiGLU 的行为差异，其中当β=100 时，ReLU 和 SwiGLU 重叠。](img/aa7e312b0c5e907e7131f044063d6e91.png)

图 4：ReLU 和 SwiGLU 的行为差异，其中当β=100 时，ReLU 和 SwiGLU 重叠。

**旋转位置嵌入**

位置嵌入对于 LLMs 至关重要，因为 Transformer 架构是无序的。这意味着它将以相同的方式表示两个句子，即使它们使用相同的单词，但顺序不同，含义也不同。例如，以下句子如果没有应用位置嵌入，对于 Transformer 来说将具有相同的意义：

> *句子 1：Llama 2 比 Llama 1 好 句子 2：Llama 1 比 Llama 2 好*

原始论文 [3] 实现了通过两个正弦函数（正弦和余弦）表示的**绝对位置嵌入**。序列中的每个位置都有一个独特的位置嵌入，该嵌入在词嵌入中相加，确保具有相同单词的两个句子并不意味着相同的事情。

为了解释的方便，我们可以考虑将句子中的单词用一维向量而不是多维向量进行编码。如图 5 所示，在两个句子中，单词"1"和"2"在词嵌入中的表示值是相同的。然而，在添加位置编码后，它们分别用不同的值表示（0.88 → 1.04 和 0.26 → 0.1）。

![图 5：绝对位置嵌入（作者图片）](img/0e01b946015af32e8ca2d81a7a2a3f2e.png)

图 5：绝对位置嵌入（作者图片）

虽然它已经解决了 Transformers 无序不变性的问题，但它仍然创建了相互独立的独立位置嵌入。结果是，两个位置之间的邻近性没有被建模。这意味着从模型的角度来看，位置 1 和 2 与位置 1 和 500 之间的相关性没有差异。我们知道这不是事实，因为理论上位置 1 和 2 的单词之间的相似性必须高于位置 1 和 500 的单词之间的相似性。

旋转位置嵌入[7]（RoPE）可以解决这个问题，并通过通过旋转词嵌入来表示序列中的每个位置来建模单词的相对位置。让我们用之前的例子：*‘Llama 2 is better than Llama 1’，* 并假设现在的词嵌入有 2 个维度。单词 _better_ 将由基于其位置 *m (4)* 和常数 θ 的原始 2D 向量的 2D 旋转向量表示，如图 6 所示。

![图 6：旋转位置嵌入，原始向量根据其位置（m=4）和常数 θ 转换为新的向量（作者图片）](img/09f14310e2f31686ba33d47e5ef287d8.png)

图 6：旋转位置嵌入，原始向量根据其位置（m=4）和常数 θ 转换为新的向量（作者图片）

这种方法允许我们保持单词之间的相对距离，因为即使我们在原始句子中添加更多单词，两个向量之间的相似性仍然保持不变。想象一下这个例子，我们在句子中添加两个单词，*‘The LLM Llama 2 is better than Llama 1’，* 位置 *better* 和 *than* 有不同的位置（4 & 5 → 6 & 7），但由于旋转量相同，两个向量之间的相似性也保持不变（左图中的向量点积与右图中的相同）。

![图 7：旋转嵌入在保持标记之间相对距离方面的能力（作者图片）](img/66ea0a6e139295d4d448a8fa0c631a39.png)

图 7：旋转嵌入在保持标记之间相对距离方面的能力（作者图片）

### Llama 2：Llama 1 的进化形式

Llama 2 [8] 保留了在 Llama 1 上对原始 Transformer 架构所做的所有架构更改，并将上下文长度从 2048 增加到 4096，并将更大的模型（34B 和 70B）的 Multi-Head Attention（MHA）[9]替换为 Grouped-Query Attention（GQA）[10]。

MHA（多头注意力）是 Transformers 的一个瓶颈，因为需要大量的内存资源来加载所有的注意力查询、键和值头。有两种不同的方法来克服这个问题：

1.  多查询注意力 [9] (MQA) 通过仅在注意力层使用单个键和值但多个查询头来显著减少所需的内存，但这个解决方案可能会导致质量下降和训练不稳定，使得其他开放型 LLM（如 T5）不选择这种方法。

1.  GQA 通过将查询值分为*G*组（GQA-G），每组共享一个键和值头来置于 MHA 和 MQA 之间。GQA-1 表示所有查询都聚合在一个组中，因此与 MQA 相同，而 GQA-*H（H = 头数）则相当于 MHA，其中每个查询都被视为一个组。这种方法将键和值头的数量减少到每个查询组一个键和一个值。它减少了键值缓存的大小，因此减少了需要加载的数据量。这种比 MQA 更为适度的减少加速了推理速度，并在解码过程中减少了内存需求，质量接近 MHA，速度几乎与 MQA 相同。

![图 8：不同 MHA、GQA 和 MQA 方法的概述（作者制图）](img/7a27a07264e684a2d40bc1f44881981e.png)

图 8：不同 MHA、GQA 和 MQA 方法的概述（作者制图）

### Llama 3: 尺寸和分词

Llama 3 [11] 将上下文长度从 4096 增加到 8192，并将 GQA 扩展到较小的模型（8B）。除此之外，作者将分词器 Sentence Piece [12]替换为 OpenAI 模型中使用的 TikToken [13]。由于它有 128k 个标记的词汇量，而不是 32k，这显著提高了模型性能。

两个分词器之间的主要区别在于，TikToken 在输入标记是词汇表的一部分时忽略字节对编码（BPE）[14]合并规则。想象一下，`generating`是词汇表的一部分。它将作为一个标记返回，而不是来自将单词拆分为最小单位`generat`ing 和`ing`的两个标记。

### Llama 3.1：最新的（也是最大的）发布

2024 年 7 月发布的 Llama 3.1 引入了上下文长度（128K 个标记）和八种额外语言的重大飞跃。发布的关键部分之一是更大的模型 Llama 3.1 405B。在此之前，开放型 LLM 通常以低于 100B 的规模发布。

最后，下表总结了演变情况：

![表 1：比较 Llama 在上下文长度、词汇量大小、训练数据大小和它们支持的语言方面的演变。](img/013f2c2091886fed12a6d375e9ee01e7.png)

表 1：比较 Llama 在上下文长度、词汇量、训练数据大小和它们支持的语言方面的演变。

## Llama 2 与 Llama 3：模型比较

在本节中，我们将 Llama2 和 Llama 3 应用于名为 SQuAD 的 CC BY-SA 4.0 许可下的问答数据集，该数据集可以在[这里](https://huggingface.co/datasets/rajpurkar/squad)找到。这个阅读理解数据集包含关于一组维基百科文章的问题。根据上下文，模型应该能够检索到问题的正确答案。对我们用例来说，三个更重要的字段是：

+   `question` – 模型应该回答的问题。

+   `context` – 模型需要从中提取答案的背景信息。

+   `answers` – 对问题的文本答案。

评估过程将包括三个定量指标：一个用于评估推理速度，第二个用于确定答案长度，第三个用于评估准确性。对于后者，我们使用 RAQ [1]。RAQ 根据它们与真实答案的接近程度，使用一个独立的 LLM 对 Llama 2 和 Llama 3 的答案进行排名。

我们首先以`.gguf`格式下载这两个模型，以便在 CPU 上运行，并将它们放在`model/`文件夹下。

我们使用了每个模型的指令版本，并进行了 4 位量化：

+   `nous-hermes-Llama-2-7b.Q4_K_M.gguf` 来自 [`huggingface.co/TheBloke/Nous-Hermes-Llama-2-7B-GGUF`](https://huggingface.co/TheBloke/Nous-Hermes-Llama-2-7B-GGUF)

+   `Meta-Llama-3-8B-Instruct-Q4_K_M.gguf` 来自 [`huggingface.co/NousResearch/Meta-Llama-3-8B-Instruct-GGUF`](https://huggingface.co/NousResearch/Meta-Llama-3-8B-Instruct-GGUF)

之后，我们导入所有库以及我们的生成器，该生成器接收我们想要使用的模型作为参数。

```py
import os
import seaborn as sns
import matplotlib.pyplot as plt
import scikit_posthocs as sp
import pandas as pd
import utils

from dotenv import load_dotenv
from generator.generator import Generator
from datasets import load_dataset
Llama2 = Generator(model='Llama2')
Llama3 = Generator(model='Llama3')
load_dotenv('env/var.env')
```

此类负责导入在 config.yaml 文件中定义的模型参数，具有以下特征：context_length 为 1024，temperature 为 0.7，max_tokens 为 2000。

```py
generator:
  Llama2:
    llm_path: "model/Llama-2-7b-32k-instruct.Q4_K_M.gguf"
  Llama3:
    llm_path: "model/Meta-Llama-3-8B-Instruct-Q4_K_M.gguf"
  context_length: 1024
  temperature: 0.7
  max_tokens: 2000
```

此外，它还创建了提示模板，该模板使用 LangChain。它根据模板格式化查询和上下文，然后再将其传递给 LLM 以获取响应。

```py
from langchain import PromptTemplate
from langchain.chains import LLMChain
from langchain.llms import LlamaCpp

from base.config import Config
class Generator(Config):
    """Generator, aka LLM, to provide an answer based on some question and context"""
    def __init__(self, model) -> None:
        super().__init__()
    # template
        self.template = """
            Use the following pieces of context to answer the question at the end.
            {context}
            Question: {question}
            Answer:
        """
   # load llm from local file
        self.llm = LlamaCpp(
            model_path=f"{self.parent_path}/{self.config['generator'][model]['llm_path']}",
            n_ctx=self.config["generator"]["context_length"],
            temperature=self.config["generator"]["temperature"],
        )
        # create prompt template
        self.prompt = PromptTemplate(
            template=self.template, input_variables=["context", "question"]
        )
    def get_answer(self, context: str, question: str) -> str:
        """
        Get the answer from llm based on context and user's question
        Args:
            context: most similar document retrieved
            question: user's question
        Returns:
            llm answer
        """
        query_llm = LLMChain(
            llm=self.llm,
            prompt=self.prompt,
            llm_kwargs={"max_tokens": self.config["generator"]["max_tokens"]},
        )
        return query_llm.run({"context": context, "question": question})
```

加载了 LLM 之后，我们从 HuggingFace 获取 SQuAD 数据集并进行洗牌，以确保在问题主题方面有足够的多样性。

```py
squad = load_dataset("squad", split="train")
squad = squad.shuffle()
```

现在，我们可以循环 30 个问题和上下文，并记录上述指标。

```py
for i in range(30):
    context = squad[i]['context']
    query = squad[i]['question']
    answer = squad[i]['answers']['text'][0]

    # Llama 2
    answer_Llama2, words_per_second, words = utils.get_llm_response(Llama2, context, query)
    Llama2_metrics["words_per_second"].append(words_per_second)
    Llama2_metrics["words"].append(words)

    # Llama 3
    answer_Llama3, words_per_second, words = utils.get_llm_response(Llama3, context, query)
    Llama3_metrics["words_per_second"].append(words_per_second)
    Llama3_metrics["words"].append(words)

    # RAQ
    llm_answers_dict = {'Llama2': answer_Llama2, 'Llama3': answer_Llama3}
    rank = utils.get_gpt_rank(answer, llm_answers_dict, os.getenv("OPENAI_API_KEY"))
    Llama2_metrics["rank"].append(rank.index('1')+1)
    Llama3_metrics["rank"].append(rank.index('2')+1)
```

函数`get_llm_response`接收加载的 LLM、上下文和问题，并返回 LLM 答案和定量指标。

```py
def get_llm_response(model: Generator, context: str, query: str) -> Tuple[str, int, int]:
    """
    Generates an answer from a given LLM based on context and query
    returns the answer and the number of words per second and the total number of words
    Args:
        model: LLM
        context: context data
        query: question
    Returns:
        answer, words_per_second, words
    """
    init_time = time.time()
    answer_llm = model.get_answer(context, query)
    total_time = time.time()-init_time
    words_per_second = len(re.sub("[^a-zA-Z']+", ' ', answer_llm).split())/total_time
    words = len(re.sub("[^a-zA-Z']+", ' ', answer_llm).split())
    return answer_llm, words_per_second, words
```

在完成评估后，我们绘制了指标并观察到 Llama 3 比 Llama 2 快，平均每秒生成约 1.1 个单词，而 Llama 2 的平均每秒生成 0.25 个单词。关于答案长度，Llama 3 生成的答案更长，平均为 70 个单词，而 Llama 2 7B 生成的回答平均为 15 个单词。最后，根据相对答案质量（RAQ）框架，Llama 3 实现了最佳平均排名，约为 1.25，而 Llama 2 的表现较差，平均排名约为 1.8。

![图 9：模型比较（图片由作者提供）](img/941ff3c9d766399b310aab8c3ddc7e18.png)

图 9：模型比较（图片由作者提供）

表 2 展示了 Dunn 事后检验的结果，该检验比较了不同语言模型的性能。每个单元格表示相应模型之间性能差异在 5%的显著性水平下是否具有统计学意义。“显著”表示具有统计学意义的差异（p 值≤0.05），而“不显著”表示没有统计学意义的差异（p 值>0.05）。根据 Dunn 检验结果，Llama 3 的性能与 Llama 2 有显著差异。

```py
p_values = sp.posthoc_dunn([Llama2_metrics['rank'], Llama3_metrics['rank']], p_adjust='holm')
p_values > 0.05
```

![表 2：LLM 集合中排名差异的重要性](img/ec951904b51bede148cc7d63b17f99c0.png)

表 2：LLM 集合中排名差异的重要性。

最后，从定性的角度分析，我们分析了两个模型对一个问题的回答。它们都成功地根据以下背景正确回答了问题，“‘所有新建和改造项目在能源代码要求上的改进目标将是多少百分比？’”：

> **背景：**‘西北大学要求所有新建筑都必须获得 LEED 认证。埃文斯顿校园的 Silverman Hall 于 2010 年获得了金牌 LEED 认证；芝加哥校园的 Wieboldt Hall 于 2007 年获得了金牌 LEED 认证，而埃文斯顿校园的福特汽车公司工程设计中心于 2006 年获得了银牌 LEED 认证。在技术上可行的情况下，新建和改造项目将设计为至少比能源代码要求提高 20%。大学在 2008-09 学年初发布了埃文斯顿校园框架计划，概述了埃文斯顿校园未来发展的计划。该计划不仅强调建筑的可持续性建设，还讨论了通过优化步行和自行车通道来改善交通。自 1990 年以来，西北大学一直实施全面的回收计划。每年在西北大学回收的超过 1500 吨，这代表了校园产生废物的 30%。此外，大学所有的景观废物都进行了堆肥。’*

尽管如此，如下所示，Llama 2 通过开始说答案不在上下文中，并以包含答案的上下文段落结束，从而自相矛盾。相反，Llama 3 在上下文中识别出答案，并提供了简洁且正确的答案。

> ***Llama 2 回答：*** ‘在给定的段落中没有提到所有新的建筑和翻新项目在能源代码要求上的目标改进百分比。然而，提到“新的建筑和翻新项目将被设计为在技术上可行的情况下至少提高 20%超过能源代码要求。”*
> 
> ***Llama 3 回答：*** ‘根据提供的上下文，所有新的建筑和翻新项目将旨在在技术上可行的情况下至少提高 20%超过能源代码要求。’*

## 结论

Llama 模型的演变显示了持续的创新轨迹，旨在提高 LLM 的效率、性能和多功能性。从 Llama 1 开始，它引入了基础性的变化，如使用 RMSNorm 进行输入归一化和更平滑的激活函数，每个后续版本都是基于这些进步的。

Llama 2 通过使用 GQA 优化推理效率，为 Llama 3 的更大改进奠定了基础。Llama 3 通过将 GQA 扩展到更小的模型，采用具有更大词汇量的更高效分词器，将上下文长度加倍，以及显著增加训练数据，扩展了这些能力。

Llama 3.1 的最新发布标志着一个新的里程碑。它进一步将上下文长度扩展到 128K 个令牌，增加了对更多语言的支持，并引入了迄今为止最大的开放模型——405B 模型。

Llama 各个版本的这些增强导致了具有卓越适应性的模型，适用于各种应用。到目前为止，Llama 模型已被下载超过 3 亿次，而将 Llama 模型集成到数千个利用私有 LLM 能力的产品的过程才刚刚开始。具有讽刺意味的是，Llama 现在在推进开放 AI 方面走在前列，占据了 OpenAI 曾经占据的更加开放的位置。

## 关于我

人工智能领域的连续创业者和领导者。我为商业开发 AI 产品，并投资于专注于 AI 的初创公司。

[ZAAI 创始人](http://zaai.ai/) | [LinkedIn](https://www.linkedin.com/in/luisbrasroque/) | [X/Twitter](https://x.com/luisbrasroque)

## 参考文献

[1] Luís Roque, Rafael Guedes. "从研究到生产：相对答案质量（RAQ）和 NVIDIA NIM。" *《数据科学走向》*。[Medium](https://medium.com/@luisroque/research-to-production-relative-answer-quality-raq-and-nvidia-nim-15ce0c45b3b6)，2024。

[2] Hugo Touvron, Thibaut Lavril, Gautier Izacard, Xavier Martinet, Marie-Anne Lachaux, Timothée Lacroix, Baptiste Rozière, Naman Goyal, Eric Hambro, Faisal Azhar, Aurelien Rodriguez, Armand Joulin, Edouard Grave, Guillaume Lample. "Llama: Open and Efficient Foundation Language Models." *arXiv preprint* arXiv:2302.13971, 2023.

[3] Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, Illia Polosukhin. "Attention Is All You Need." *arXiv preprint* arXiv:1706.03762, 2017.

[4] Tom B. Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared Kaplan, Prafulla Dhariwal, Arvind Neelakantan, Pranav Shyam, Girish Sastry, Amanda Askell, Sandhini Agarwal, Ariel Herbert-Voss, Gretchen Krueger, Tom Henighan, Rewon Child, Aditya Ramesh, Daniel M. Ziegler, Jeffrey Wu, Clemens Winter, Christopher Hesse, Mark Chen, Eric Sigler, Mateusz Litwin, Scott Gray, Benjamin Chess, Jack Clark, Christopher Berner, Sam McCandlish, Alec Radford, Ilya Sutskever, Dario Amodei. "Language Models are Few-Shot Learners." *arXiv preprint* arXiv:2005.14165, 2020.

[5] Biao Zhang, Rico Sennrich. "Root Mean Square Layer Normalization." *arXiv preprint* arXiv:1910.07467, 2019.

[6] Noam Shazeer. "GLU Variants Improve Transformer." *arXiv preprint* arXiv:2002.05202, 2020.

[7] Jianlin Su, Yu Lu, Shengfeng Pan, Ahmed Murtadha, Bo Wen, Yunfeng Liu. "RoFormer: Enhanced Transformer with Rotary Position Embedding." *arXiv preprint* arXiv:2104.09864, 2021.

[8] Hugo Touvron, Louis Martin, Kevin Stone, Peter Albert, Amjad Almahairi, Yasmine Babaei, Nikolay Bashlykov, Soumya Batra, Prajjwal Bhargava, Shruti Bhosale, Dan Bikel, Lukas Blecher, Cristian Canton Ferrer, Moya Chen, Guillem Cucurull, David Esiobu, Jude Fernandes, Jeremy Fu, Wenyin Fu, Brian Fuller, Cynthia Gao, Vedanuj Goswami, Naman Goyal, Anthony Hartshorn, Saghar Hosseini, Rui Hou, Hakan Inan, Marcin Kardas, Viktor Kerkez, Madian Khabsa, Isabel Kloumann, Artem Korenev, Punit Singh Koura, Marie-Anne Lachaux, Thibaut Lavril, Jenya Lee, Diana Liskovich, Yinghai Lu, Yuning Mao, Xavier Martinet, Todor Mihaylov, Pushkar Mishra, Igor Molybog, Yixin Nie, Andrew Poulton, Jeremy Reizenstein, Rashi Rungta, Kalyan Saladi, Alan Schelten, Ruan Silva, Eric Michael Smith, Ranjan Subramanian, Xiaoqing Ellen Tan, Binh Tang, Ross Taylor, Adina Williams, Jian Xiang Kuan, Puxin Xu, Zheng Yan, Iliyan Zarov, Yuchen Zhang, Angela Fan, Melanie Kambadur, Sharan Narang, Aurelien Rodriguez, Robert Stojnic, Sergey Edunov, Thomas Scialom. "Llama 2: Open Foundation and Fine-Tuned Chat Models." *arXiv preprint* arXiv:2307.09288, 2023.

[9] Noam Shazeer. "Fast Transformer Decoding: One Write-Head is All You Need." *arXiv preprint* arXiv:1911.02150, 2019.

[10] Joshua Ainslie, James Lee-Thorp, Michiel de Jong, Yury Zemlyanskiy, Federico Lebrón, Sumit Sanghai. "GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints." *arXiv preprint* arXiv:2305.13245, 2023.

[11] Meta AI. "介绍 Llama 3." [Meta AI 博客](https://ai.meta.com/blog/meta-llama-3/), 2024.

[12] Kudo Taku, Richardson John. "SentencePiece: 一种简单且语言无关的神经网络文本处理子词标记器和去标记器。" *arXiv 预印本* arXiv:1808.06226, 2018.

[13] OpenAI. "TikToken." [GitHub](https://github.com/openai/tiktoken).

[14] Sennrich Rico, Haddow Barry, Birch Alexandra. "使用子词单元进行罕见词的神经机器翻译。" *arXiv 预印本* arXiv:1508.07909, 2015.
