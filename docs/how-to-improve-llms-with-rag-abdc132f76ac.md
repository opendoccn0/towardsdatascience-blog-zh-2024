# 如何通过 RAG 提高 LLM

> 原文：[`towardsdatascience.com/how-to-improve-llms-with-rag-abdc132f76ac`](https://towardsdatascience.com/how-to-improve-llms-with-rag-abdc132f76ac)

本文是关于在实践中使用大型语言模型的一个[更大系列](https://shawhin.medium.com/list/large-language-models-llms-8e009ae3054c)的一部分。在[上一篇文章](https://towardsdatascience.com/qlora-how-to-fine-tune-an-llm-on-a-single-gpu-4e44d6b5be32)中，我们使用 QLoRA 将 Mistral-7b-Instruct 微调以响应 YouTube 评论。尽管微调后的模型在回应观众反馈时成功捕捉到了我的风格，但其对技术问题的回答并没有匹配我的解释。在这里，我将讨论如何通过检索增强生成（即 RAG）来提高 LLM 的性能。

![原始的 RAG 系统。图片来自 Canva。](img/883f1a0b046090f06081491eba20e773.png)

原始的 RAG 系统。图片来自 Canva。

* * *

大型语言模型（LLMs）在存储和部署大量知识以响应用户查询方面展现出了令人印象深刻的能力。虽然这已经使得像 ChatGPT 这样的强大 AI 系统的创建成为可能，但这种方式压缩世界知识有两个关键限制。

**首先**，LLM 的知识是静态的，即当新信息可用时不会更新。**其次**，LLM 可能对在训练数据中不突出的细分和专业知识“理解”不足。这些限制可能导致模型对用户查询的响应不理想（甚至可能是虚构的）。

我们可以减轻这些限制的一种方法是通过一个专业且可变的知识库来增强模型，例如客户常见问题解答、软件文档或产品目录。这有助于创建更稳健和适应性强的 AI 系统。

**检索增强生成**，或称**RAG**，是此类方法之一。在此，我提供一个对 RAG 的高级介绍，并分享使用 LlamaIndex 实现 RAG 系统的 Python 代码示例。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FYlz779Op9Pw%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DYlz779Op9Pw&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FYlz779Op9Pw%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FYlz779Op9Pw%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DYlz779Op9Pw&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FYlz779Op9Pw%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## **什么是 RAG？**

LLM 的基本用法包括提供提示并获取响应。

![大型语言模型（LLM）的基本用法，即输入提示，输出响应。图片由作者提供。](img/e52a1c0422cd4805c032b17d31e17eca.png)

大型语言模型（LLM）的基本用法，即输入提示，输出响应。图片由作者提供。

**RAG 通过向基本流程添加一个步骤来工作**。具体来说，执行一个检索步骤，根据用户的提示，从外部知识库中提取相关信息，并将其注入到提示中，然后再传递给 LLM。

![RAG 系统概述。图片由作者提供。](img/2c8690feec70f37963061e4d905eccd8.png)

RAG 系统概述。图片由作者提供。

## **我们为什么关心**

注意到 RAG 并没有从根本上改变我们使用 LLM 的方式；它仍然是*提示输入和响应输出*。RAG 只是增强了这个过程（因此得名）。

这使得**RAG 成为改进基于 LLM 的系统的一种灵活且相对简单的方法**。此外，由于知识存储在外部数据库中，更新系统知识就像在表中添加或删除记录一样简单。

### **为什么不微调？**

本系列之前的文章讨论了[微调](https://towardsdatascience.com/fine-tuning-large-language-models-llms-23473d763b91)，这是将现有模型适应特定用例的过程。虽然这是赋予 LLM（大型语言模型）专业知识的一种替代方法，但根据经验，**微调在实现这一点上似乎不如 RAG（检索增强生成）有效** [1]。

## **如何工作**

RAG 系统有两个关键元素：一个**检索器**和一个**知识库**。

### **检索器**

检索器接收用户提示并从知识库中返回相关项。这通常使用所谓的**文本嵌入**来实现，这是文本在概念空间中的数值表示。换句话说，这些是**代表给定文本*意义*的数字**。

文本嵌入可以用来计算用户查询与知识库中每个项之间的相似度得分。这个过程的结果是**每个项与输入查询的相关性排名**。

检索器可以提取最相关的 k 个（例如 k=3）项，并将它们注入到用户提示中。这个增强的提示随后被传递到 LLM 进行生成。

![检索步骤概述。图片由作者提供。](img/eb8ab3b723fb141d1122480c0b971751.png)

检索步骤概述。图片由作者提供。

### **知识库**

RAG 系统的下一个关键元素是知识库。这个知识库**存储了您希望提供给 LLM 的所有信息**。虽然为 RAG 构建知识库有无数种方法，但在这里我将专注于从一组文档中构建一个。

该过程可以分解为**4 个关键步骤** [2,3]。

1.  **加载文档** – 这包括收集一组文档并确保它们处于可解析的格式（更多内容将在后面介绍）。

1.  **文档块化—**由于 LLM 的上下文窗口有限，文档必须分成更小的块（例如，256 或 512 个字符长）。

1.  **嵌入块** – 使用文本嵌入模型将每个块转换为数字。

1.  **加载到向量数据库**— 将文本嵌入加载到数据库中（也称为向量数据库）。

![知识库创建概述。图片由作者提供。](img/de4d3df3d814e42d661915bcd26ee9c0.png)

知识库创建概述。图片由作者提供。

## **一些细节**

虽然构建 RAG 系统的步骤在概念上很简单，但一些细节可能会使在现实世界中构建一个更加复杂。

**文档准备**——RAG 系统的质量取决于从源文档中提取有用信息的能力有多强。例如，如果一个文档未格式化且充满图像和表格，那么解析起来会比格式良好的文本文件更困难。

**选择合适的块大小**——我们之前已经提到了由于 LLM 上下文窗口的需要而进行分块的原因。然而，还有两个额外的分块动机。

**首先**，它降低了（计算）成本。你注入到提示中的文本越多，生成完成所需的计算就越多。**其次**是性能。对于特定查询的相关信息往往集中在源文档中（通常，一句话就能回答一个问题）。分块有助于最小化传递给模型的不相关信息[4]。

**改进搜索** – 虽然文本嵌入提供了一种强大且快速的方式进行搜索，但它并不总是像人们希望的那样有效。换句话说，它可能返回与用户查询“相似”但无法帮助回答查询的结果，例如，“*洛杉矶的天气怎么样？*”可能会返回“*纽约的天气怎么样？*”。

最简单的方法是通过良好的文档准备和分块来减轻这一点。然而，对于某些用例，可能需要额外的搜索改进策略，例如为每个块使用**元标签**，采用**混合搜索**，它结合了基于关键词和基于嵌入的搜索，或者使用**重排器**，这是一个专门计算两段输入文本相似度的模型。

## **示例代码：使用 RAG 改进 YouTube 评论响应器**

在对 RAG 的工作原理有基本了解之后，让我们看看如何在实践中使用它。我将基于[上一篇文章](https://towardsdatascience.com/qlora-how-to-fine-tune-an-llm-on-a-single-gpu-4e44d6b5be32)中的例子，我在其中使用 QLoRA 微调了 Mistral-7B-Instruct 以响应 YouTube 评论。我们将使用 LlamaIndex 将 RAG 系统添加到之前微调的模型中。

示例代码在[Colab 笔记本](https://colab.research.google.com/drive/1peJukr-9E1zCo1iAalbgDPJmNMydvQms?usp=sharing)中免费提供，可以在提供的（免费）T4 GPU 上运行。本例的源文件可在[GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/tree/main/LLMs/rag)中找到。

🔗 [Google Colab](https://colab.research.google.com/drive/1peJukr-9E1zCo1iAalbgDPJmNMydvQms?usp=sharing) | [GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/tree/main/LLMs/rag)

* * *

### **导入**

我们首先安装并导入必要的 Python 库。

```py
!pip install llama-index
!pip install llama-index-embeddings-huggingface
!pip install peft
!pip install auto-gptq
!pip install optimum
!pip install bitsandbytes
# if not running on Colab ensure transformers is installed too
```

```py
from llama_index.embeddings.huggingface import HuggingFaceEmbedding
from llama_index.core import Settings, SimpleDirectoryReader, VectorStoreIndex
from llama_index.core.retrievers import VectorIndexRetriever
from llama_index.core.query_engine import RetrieverQueryEngine
from llama_index.core.postprocessor import SimilarityPostprocessor
```

### **设置知识库**

我们可以通过定义我们的嵌入模型、块大小和块重叠来配置我们的知识库。在这里，我们使用 BAAI 提供的~33M 参数[bge-small-en-v1.5](https://huggingface.co/BAAI/bge-small-en-v1.5)嵌入模型，该模型可在 Hugging Face hub 上找到。此[文本嵌入排行榜](https://huggingface.co/spaces/mteb/leaderboard)上还有其他嵌入模型选项。

```py
# import any embedding model on HF hub
Settings.embed_model = HuggingFaceEmbedding(model_name="BAAI/bge-small-en-v1.5")

Settings.llm = None # we won't use LlamaIndex to set up LLM
Settings.chunk_size = 256
Settings.chunk_overlap = 25
```

接下来，我们加载我们的源文档。在这里，我有一个名为"*[articles](https://github.com/ShawhinT/YouTube-Blog/tree/main/LLMs/rag/articles)*"的文件夹，其中包含我写的 3 篇关于[fat tails](https://towardsdatascience.com/pareto-power-laws-and-fat-tails-0355a187ee6a)的 Medium 文章的 PDF 版本。如果在 Colab 中运行此代码，您必须从[GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/tree/main/LLMs/rag)下载文章文件夹，并将其手动上传到您的 Colab 环境中。

对于此文件夹中的每个文件，下面的函数将读取 PDF 中的文本，根据之前定义的设置将其拆分为块，并将每个块存储在名为*documents*的列表中。

```py
documents = SimpleDirectoryReader("articles").load_data()
```

由于博客是直接从 Medium 下载为 PDF 格式，它们更像是一个网页而不是格式良好的文章。因此，某些部分可能包含与文章无关的文本，例如网页标题和 Medium 文章推荐。

在下面的代码块中，我精炼了文档中的块，移除了文章正文前后的大部分块。

```py
print(len(documents)) # prints: 71
for doc in documents:
    if "Member-only story" in doc.text:
        documents.remove(doc)
        continue

    if "The Data Entrepreneurs" in doc.text:
        documents.remove(doc)

    if " min read" in doc.text:
        documents.remove(doc)

print(len(documents)) # prints: 61
```

最后，我们可以将精炼后的块存储在向量数据库中。

```py
index = VectorStoreIndex.from_documents(documents)
```

### **设置 Retriever**

在我们的知识库就绪后，我们可以使用 LlamaIndex 的*VectorIndexRetreiver()*创建一个检索器，该检索器返回与用户查询最相似的 3 个块。

```py
# set number of docs to retreive
top_k = 3

# configure retriever
retriever = VectorIndexRetriever(
    index=index,
    similarity_top_k=top_k,
)
```

接下来，我们定义一个查询引擎，该引擎使用检索器和查询返回一组相关块。

```py
# assemble query engine
query_engine = RetrieverQueryEngine(
    retriever=retriever,
    node_postprocessors=[SimilarityPostprocessor(similarity_cutoff=0.5)],
)
```

### **使用查询引擎**

现在，在我们的知识库和检索系统设置完成后，让我们使用它来返回与查询相关的块。在这里，我们将传递与上一篇文章中询问 ShawGPT（YouTube 评论响应者）相同的[技术问题](https://medium.com/towards-data-science/qlora-how-to-fine-tune-an-llm-on-a-single-gpu-4e44d6b5be32)。

```py
query = "What is fat-tailedness?"
response = query_engine.query(query)
```

查询引擎返回一个包含文本、元数据和相关块索引的响应对象。下面的代码块返回了此信息的更易读版本。

```py
# reformat response
context = "Context:n"
for i in range(top_k):
    context = context + response.source_nodes[i].text + "nn"

print(context)
```

```py
Context:
Some of the controversy might be explained by the observation that log-
normal distributions behave like Gaussian for low sigma and like Power Law
at high sigma [2].
However, to avoid controversy, we can depart (for now) from whether some
given data fits a Power Law or not and focus instead on fat tails.
Fat-tailedness - measuring the space between Mediocristan
and Extremistan
Fat Tails are a more general idea than Pareto and Power Law distributions.
One way we can think about it is that "fat-tailedness" is the degree to which
rare events drive the aggregate statistics of a distribution. From this point of
view, fat-tailedness lives on a spectrum from not fat-tailed (i.e. a Gaussian) to
very fat-tailed (i.e. Pareto 80 – 20).
This maps directly to the idea of Mediocristan vs Extremistan discussed
earlier. The image below visualizes different distributions across this
conceptual landscape [2].

print("mean kappa_1n = " + str(np.mean(kappa_dict[filename])))
    print("")
Mean κ (1,100) values from 1000 runs for each dataset. Image by author.
These more stable results indicate Medium followers are the most fat-tailed,
followed by LinkedIn Impressions and YouTube earnings.
Note: One can compare these values to Table III in ref [3] to better understand each
κ value. Namely, these values are comparable to a Pareto distribution with α
between 2 and 3.
Although each heuristic told a slightly different story, all signs point toward
Medium followers gained being the most fat-tailed of the 3 datasets.
Conclusion
While binary labeling data as fat-tailed (or not) may be tempting, fat-
tailedness lives on a spectrum. Here, we broke down 4 heuristics for
quantifying how fat-tailed data are.

Pareto, Power Laws, and Fat Tails
What they don't teach you in statistics
towardsdatascience.com
Although Pareto (and more generally power law) distributions give us a
salient example of fat tails, this is a more general notion that lives on a
spectrum ranging from thin-tailed (i.e. a Gaussian) to very fat-tailed (i.e.
Pareto 80 – 20).
The spectrum of Fat-tailedness. Image by author.
This view of fat-tailedness provides us with a more flexible and precise way of
categorizing data than simply labeling it as a Power Law (or not). However,
this begs the question: how do we define fat-tailedness?
4 Ways to Quantify Fat Tails
```

### **将 RAG 添加到 LLM**

我们首先从 Hugging Face hub 下载[微调模型](https://medium.com/towards-data-science/qlora-how-to-fine-tune-an-llm-on-a-single-gpu-4e44d6b5be32)。

```py
# load fine-tuned model from hub
from peft import PeftModel, PeftConfig
from transformers import AutoModelForCausalLM, AutoTokenizer

model_name = "TheBloke/Mistral-7B-Instruct-v0.2-GPTQ"
model = AutoModelForCausalLM.from_pretrained(model_name,
                                             device_map="auto",
                                             trust_remote_code=False,
                                             revision="main")

config = PeftConfig.from_pretrained("shawhin/shawgpt-ft")
model = PeftModel.from_pretrained(model, "shawhin/shawgpt-ft")

# load tokenizer
tokenizer = AutoTokenizer.from_pretrained(model_name, use_fast=True)
```

作为基线，我们可以看到模型在没有文章上下文的情况下对技术问题的响应。为此，我们使用 lambda 函数创建一个提示模板，该模板接受一个观众评论并返回一个用于 LLM 的提示。有关此提示来源的更多详细信息，请参阅本系列的[上一篇文章](https://towardsdatascience.com/qlora-how-to-fine-tune-an-llm-on-a-single-gpu-4e44d6b5be32#5aad)。

```py
# prompt (no context)
intstructions_string = f"""ShawGPT, functioning as a virtual data science 
consultant on YouTube, communicates in clear, accessible language, escalating 
to technical depth upon request. It reacts to feedback aptly and ends 
responses with its signature '–ShawGPT'.

ShawGPT will tailor the length of its responses to match the viewer's comment, 
providing concise acknowledgments to brief expressions of gratitude or 
feedback, thus keeping the interaction natural and engaging.

Please respond to the following comment.
"""

prompt_template = lambda comment: f'''[INST] {intstructions_string} n{comment} n[/INST]'''
comment = "What is fat-tailedness?"

prompt = prompt_template(comment)
print(prompt)
```

```py
[INST] ShawGPT, functioning as a virtual data science consultant on YouTube, communicates in clear, accessible language, escalating to technical depth upon request. It reacts to feedback aptly and ends responses with its signature '–ShawGPT'. ShawGPT will tailor the length of its responses to match the viewer's comment, providing concise acknowledgments to brief expressions of gratitude or feedback, thus keeping the interaction natural and engaging.

Please respond to the following comment.

What is fat-tailedness? 
[/INST]
```

接下来，我们可以使用下面的代码将这个提示传递给模型。

```py
model.eval()

inputs = tokenizer(prompt, return_tensors="pt")
outputs = model.generate(input_ids=inputs["input_ids"].to("cuda"), 
                          max_new_tokens=280)

print(tokenizer.batch_decode(outputs)[0])
```

这是模型的响应（无上下文）。

```py
Great question!

Fat-tailedness is a statistical property of a distribution. In simple terms, 
it refers to the presence of extreme outliers or heavy tails in the 
distribution.

For instance, consider the distribution of heights in a population. A normal 
distribution would have most people clustered around an average height with a 
few people deviating slightly from the mean. However, in a fat-tailed 
distribution, you would observe a larger number of people being significantly 
taller or shorter than the average.

In finance, fat-tailedness is often used to describe the presence of extreme 
market moves or outliers in financial returns. It's an important concept in 
risk management and financial modeling.

I hope this explanation helps! Let me know if you have any questions.
–ShawGPT
```

尽管响应的风格和格式都很棒，但模型对厚尾性的解释与我视频[视频](https://www.youtube.com/playlist?list=PLz-ep5RbHosVrT89BRNX-IGKHYxvx9wqi)和[博客系列](https://towardsdatascience.com/pareto-power-laws-and-fat-tails-0355a187ee6a)中的定义有所不同。

让我们看看当我们包含适当的上下文时，模型响应会发生什么。为此，我们创建了一个另一个提示模板，它也可以接受来自 RAG 系统的上下文。

```py
# prompt (with context)
prompt_template_w_context = lambda context, comment: f"""[INST]ShawGPT, functioning as a virtual data science consultant on YouTube, communicates in clear, accessible language, escalating to technical depth upon request. 
It reacts to feedback aptly and ends responses with its signature '–ShawGPT'. 
ShawGPT will tailor the length of its responses to match the viewer's comment, providing concise acknowledgments to brief expressions of gratitude or feedback, 
thus keeping the interaction natural and engaging.

{context}
Please respond to the following comment. Use the context above if it is helpful.

{comment}
[/INST]
"""
```

接下来，我们将查询引擎和视图评论中的上下文提示传递给模型。

```py
prompt = prompt_template_w_context(context, comment)

inputs = tokenizer(prompt, return_tensors="pt")
outputs = model.generate(input_ids=inputs["input_ids"].to("cuda"), max_new_tokens=280)

print(tokenizer.batch_decode(outputs)[0])
```

这是新的响应（带有上下文）。

```py
Great question!

Fat-tailedness is a property of a distribution that describes how much the 
presence of extreme values (rare events) affects the overall statistics of the 
distribution.

In the context of the video, the author discusses how Mediocristan and 
Extremistan distributions differ in terms of fat-tailedness. Mediocristan 
distributions have a relatively small impact from extreme values, while 
Extremistan distributions are heavily influenced by extreme values.

The author also mentions that fat-tailedness is a more general concept than 
specific distributions like Pareto or Power Laws. Instead, it lives on a 
spectrum ranging from thin-tailed (Gaussian) to very fat-tailed (Pareto 80-20).

I hope that helps clarify things a bit! Let me know if you have any questions.
–ShawGPT
```

这比没有上下文的响应更好地捕捉了我对厚尾性的解释，甚至指出了 Mediocristan 和 Extremistan 的利基概念。

> [**Google Colaboratory**](https://colab.research.google.com/drive/1peJukr-9E1zCo1iAalbgDPJmNMydvQms?usp=sharing)

## **接下来是什么？**

在这里，我提供了一个面向初学者的 RAG 介绍，并分享了如何使用 LlamaIndex 实现它的具体示例。RAG 使我们能够通过可更新和特定领域的知识来改进 LLM 系统。

尽管最近的人工智能炒作主要集中在构建 AI 助手上，但一种强大（但不太受欢迎）的创新来自文本嵌入（即我们过去用来检索的东西）。在系列文章的下一篇文章中，我将更详细地探讨**文本嵌入**，包括它们如何用于**语义搜索**和**分类任务**。

**更多关于 LLMs 👇**

> [**大型语言模型 (LLMs)**](https://shawhin.medium.com/list/8e009ae3054c)

* * *

## 资源

**连接**: [我的网站](https://shawhintalebi.com/) | [预约通话](https://calendly.com/shawhintalebi)

**社交**: [YouTube 🎥](https://www.youtube.com/channel/UCa9gErQ9AE5jT2DZLjXBIdA) | [LinkedIn](https://www.linkedin.com/in/shawhintalebi/) | [Instagram](https://www.instagram.com/shawhintalebi)

**支持**: [买我一杯咖啡](https://www.buymeacoffee.com/shawhint) ☕️

> [**免费获取我写的每一篇新故事**](https://shawhin.medium.com/subscribe)

* * *

[1] [RAG > FT (经验)](https://github.com/openai/openai-cookbook/blob/main/examples/Question_answering_using_embeddings.ipynb)

[2] [LlamaIndex 网络研讨会：构建生产级 LLM 应用，第一部分（与 Anyscale 共同主持）](https://www.youtube.com/watch?v=efbn-3tPI_M)

[3] [LlamaIndex 文档](https://docs.llamaindex.ai/en/stable/understanding/loading/loading.html)

[4] [LlamaIndex 网络研讨会：使 RAG 生产就绪](https://www.youtube.com/watch?v=Zj5RCweUHIk&list=WL&index=4)
