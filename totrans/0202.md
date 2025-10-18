# 构建、评估和跟踪本地高级 RAG 系统 | Mistral 7b + LlamaIndex + W&B

> 原文：[`towardsdatascience.com/building-evaluating-and-tracking-a-local-advanced-rag-system-mistral-7b-llamaindex-w-b-5c9c69059f92`](https://towardsdatascience.com/building-evaluating-and-tracking-a-local-advanced-rag-system-mistral-7b-llamaindex-w-b-5c9c69059f92)

### 探索在您的计算机上构建高级 RAG 系统。包含代码的完整循环步骤指南。

![作者提供的图像 | Mistral + LlamaIndex + W&B](img/ae3b904bb521875b7dee9499f902f2bc.png)

作者提供的图像 | Mistral + LlamaIndex + W&B

**检索增强生成 (RAG**) 是一种强大的 NLP 技术，它将大型语言模型与对知识的选择性访问相结合。它通过提供我们文档中的相关上下文片段来减少 LLM 的幻觉。本文的目的是展示如何使用本地运行的 LLM 构建您的 RAG 系统，可以使用哪些技术来改进它，以及最后如何在 W&B 中跟踪实验和比较结果。

## 简介

我们将涵盖以下关键方面：

1.  **构建**一个使用 Mistral-7b 和 LlamaIndex 的基线本地 RAG 系统。

1.  **评估**其在**忠实度**和**相关性**方面的性能。

1.  **端到端跟踪**实验使用 Weights & Biases (W&B)。

1.  实施高级 RAG 技术，例如分层节点和重新排序。

包括详细注释和完整代码的完整笔记本可在 GitHub 上找到：[`github.com/kinivi/AlchemyLab/blob/main/Advanced_RAG/Encahnced.ipynb`](https://github.com/kinivi/AlchemyLab/blob/main/Advanced_RAG/Encahnced.ipynb)。

## **🏠 构建本地 RAG 系统**

![由 DALLE 生成的图像 | 本地 LLM](img/3971935ae82e1a9e4b26691af02ad8f7.png)

由 DALLE 生成的图像 | 本地 LLM

首先，安装 LlamaIndex 库。我们将从设置环境和加载实验所需的文档开始。LlamaIndex 支持各种自定义数据加载器，允许灵活的数据集成。

```py
# Loading the PDFReader from llama_index
from llama_index import VectorStoreIndex, download_loader

# Initialise the custom loader
PDFReader = download_loader("PDFReader")
loader = PDFReader()

# Read the PDF file
documents = loader.load_data(file=Path("./Mixtral.pdf"))p
```

现在我们可以设置我们的 LLM。由于我使用的是 M1 的 MacBook，因此使用 **llama.cpp** 非常有用。它原生支持 Metal 和 Cuda，允许在有限的 RAM 下运行 LLM。要安装它，您可以参考他们的[官方仓库](http://llama.cpp)或尝试运行：

> *⚠️ 注意此命令适用于 MacOS ⚠️*

```py
git clone https://github.com/ggerganov/llama.cpp
cd llama.cpp
make 
```

在这里，我们使用 Mistral-7b 模型。为了使这个实验更快且对每个人开放，我将使用模型的量化版本。我强烈推荐检查**[QuIP](https://cornell-relaxml.github.io/quip-sharp/)**量化的[模型](https://huggingface.co/ikawrakow/various-2bit-sota-gguf/tree/main)，因为它们支持高达**2 位量化**，且在质量上损失极低。

```py
from llama_index import (
    SimpleDirectoryReader,
    VectorStoreIndex,
    ServiceContext,
)
from llama_index.llms import LlamaCPP
from llama_index.llms.llama_utils import (
    messages_to_prompt,
    completion_to_prompt,
)

llm = LlamaCPP(
    # You can pass in the URL to a GGML model to download it automatically
    model_url="https://huggingface.co/ikawrakow/various-2bit-sota-gguf/blob/main/mistral-7b-2.20bpw.gguf",
    # optionally, you can set the path to a pre-downloaded model instead of model_url
    model_path=None,
    temperature=0.1,
    max_new_tokens=512,
    # llama2 has a context window of 4096 tokens, but we set it lower to allow for some wiggle room
    context_window=3900,
    generate_kwargs={},
    # set to at least 1 to use GPU
    model_kwargs={"n_gpu_layers": 1},
    # transform inputs into Llama2 format
    messages_to_prompt=messages_to_prompt,
    completion_to_prompt=completion_to_prompt,
    verbose=False,
)
```

接下来，我们将对文档进行矢量化处理，创建一个向量数据库，并设置我们的检索系统。

### 步骤 #1 | ServiceContext

ServiceContext 负责管理 LlamaIndex 中模型和回调的生命周期。我们使用所需的设置进行配置，使用本地模型进行嵌入。LlamaIndex 将自动检测可用的 GPU。LlamaIndex 还将自动检测必要的 GPU，所以如果你使用带有 M 处理器的 Mac，无需担心。

```py
# Setting up the ServiceContext with the language model and embedding model
embed_model = "local:BAAI/bge-small-en-v1.5"
service_context = ServiceContext.from_defaults(
    llm=llm, 
    embed_model=embed_model, 
    callback_manager=callback_manager
)
```

### 第 2 步 | **VectorStore**

LLAMAIndex 中的 VectorStore 负责分块、嵌入和存储文档向量。我们在这里创建和配置它。

```py
# Creating the VectorStoreIndex for document handling
index = VectorStoreIndex.from_documents(documents, service_context=service_context)

# Converting the index to a query engine for retrieval
query_engine = index.as_query_engine()
```

### 让我们测试

```py
def query_and_display(question):
    response = query_engine.query(question)
    display_response(response)

query_and_display("Who wrote Mixtral paper?")
query_and_display("What is Sparse MoE?")
query_and_display("How many experts are used in Sparse MoE?")
```

**`最终回应:`** *《Mixtral》论文是由包括 Albert Q. Jiang、Alexandre Sablayrolles 等研究人员组成的团队撰写的。*

**`最终回应:`** *稀疏混合专家（MoE）是指一种神经网络架构，其中输入序列中的每个标记都由多个子网络或专家处理……*

**`最终回应:`** _ 上下文没有提供在 Sparse MoE 中使用专家的具体数量。**🚩 🚩 🚩（实际上——它是，8 是一个正确的答案）_

## 🔎 评估

![由 DALLE 生成的图像 | 评估我们的 RAG 系统](img/6f413597971a5c729e9b4ae87fef128c.png)

由 DALLE 生成的图像 | 评估我们的 RAG 系统

好的，它工作了。但效果如何？我们现在进入评估阶段，我们将使用指标和另一个 LLM 来评估我们的 RAG 设置的性能。

为了评估我们的 RAG 系统，我们关注两个关键指标：**忠实度**和**相关性**。忠实度衡量你的生成答案与检索到的上下文的一致性，确保它是基于事实的，而不是虚构的。另一方面，相关性评估你的答案是否真正有效地解决了用户的查询，即使它不是上下文的逐字复制。

> **将忠实度视为准确性，将相关性视为有用性——两者对于一个真正有帮助的 RAG 系统都至关重要。**

### 第 1 步 | 生成问题

为了评估——我们需要问题。让我们说实话——我们懒得自己写。所以让我们使用 LlamaIndex 中已可用的 QuestionsGenerator + GPT-3.5 API 来为我们生成它们。或者，你可以使用你本地的 LLM 模型。只需简单地替换`llm`对象。

```py
# Setting up the documents and generating questions for evaluation
random_documents = copy.deepcopy(documents)

# Shuffling the documents and selecting 5 random documents. Just to make the evaluation quicker
random.shuffle(random_documents)
random_documents = random_documents[:5]

# GPT can be replaced with locall llm 
llm_eval = OpenAI(temperature=0, model="gpt-3.5-turbo")

# New service context because of GPT API usage. You can use the old context 
service_context = ServiceContext.from_defaults(
    llm=llm_eval, 
    embed_model=embed_model, 
)

# Generating questions from the documents for evaluation
data_generator = DatasetGenerator.from_documents(
    random_documents, service_context=service_context, num_questions_per_chunk=2
)

# Applying nest_asyncio to run async code in Jupyter
nest_asyncio.apply()
eval_questions = data_generator.generate_questions_from_nodes()
```

我们完成了！

```py
eval_questions[:3]

['What is the purpose of the Agieval benchmark mentioned in the context information?',
 'How does the Mixture-of-experts with expert choice routing approach contribute to the field of neural information processing systems?',
 'How does the distribution of selected experts vary across different domains in the routing analysis?']
```

### 第 2 步 | 获取指标

我们使用`BatchEvalRunner`和`FaithfulnessEvaluator`以及`RelevancyEvaluator`进行评估。`BatchEvalRunner`旨在同时处理多个查询。这种批量处理能力在评估我们的 RAG 系统与大量问题相对抗时特别有用。

```py
# Running the evaluation using BatchEvalRunner
from llama_index.evaluation import (
    BatchEvalRunner,
    FaithfulnessEvaluator,
    RelevancyEvaluator,
)

# Creating the evaluators using eval_llm 
faithfulness_evaluator = FaithfulnessEvaluator(service_context=service_context_eval)
relevancy_evaluator = RelevancyEvaluator(service_context=service_context_eval)

# Batch runner for faster processing
runner = BatchEvalRunner(
    {"faithfulness": faithfulness_evaluator, "relevancy": relevancy_evaluator},
    workers=8,
)

# Getting results 
eval_results = await runner.aevaluate_queries(
    index.as_query_engine(), queries=eval_questions
) 
```

现在检查**相关性**和**忠实度**的结果。

```py
# Make a dataframe from the results.
faithfulness_df = pd.DataFrame.from_records([eval_result.dict() for eval_result in eval_results["faithfulness"]])
relevancy_df = pd.DataFrame.from_records([eval_result.dict() for eval_result in eval_results["relevancy"]])

# We need score!
faithfulness_df["score"].mean(), relevancy_df["score"].mean()

>> (0.9166666666666666, 0.9166666666666666)
```
