# 12 个 RAG 痛点和提出的解决方案

> 原文：[`towardsdatascience.com/12-rag-pain-points-and-proposed-solutions-43709939a28c`](https://towardsdatascience.com/12-rag-pain-points-and-proposed-solutions-43709939a28c)

![图片改编自当工程检索增强生成系统时的七个失败点](img/3c742d269f4aac43b6ba9f78ea94f5d1.png)

图片改编自[当工程检索增强生成系统时的七个失败点](https://arxiv.org/pdf/2401.05856.pdf)

· 痛点 1：内容缺失 · 痛点 2：错过了顶级文档 · 痛点 3：不在上下文中 - 聚合策略限制 · 痛点 4：未提取 · 痛点 5：格式错误 · 痛点 6：特异性不正确 · 痛点 7：不完整 · 痛点 8：数据摄取可扩展性 · 痛点 9：结构化数据 QA · 痛点 10：从复杂 PDF 中提取数据 · 痛点 11：回退模型 · 痛点 12：LLM 安全性

受到 Barnett 等人撰写的论文[当工程检索增强生成系统时的七个失败点](https://arxiv.org/pdf/2401.05856.pdf)的启发，让我们在这篇文章中探讨论文中提到的七个失败点以及开发 RAG 管道时遇到的五个额外常见痛点。更重要的是，我们将深入研究解决这些 RAG 痛点的方案，以便我们更好地应对日常 RAG 开发中的痛点。

我使用“痛点”而不是“失败点”，主要是因为这些点都有相应的解决方案。让我们尝试在它们成为我们 RAG 管道中的失败之前修复它们。

首先，让我们检查上述论文中提到的七个痛点；请参见下面的图表。然后我们将添加五个额外的痛点和它们的解决方案。

![图片来源：当工程检索增强生成系统时的七个失败点](img/668192828921abd4c2fa7f5805d23247.png)

图片来源：[当工程检索增强生成系统时的七个失败点](https://arxiv.org/pdf/2401.05856.pdf)

## 痛点 1：内容缺失

知识库中缺少上下文。当实际答案不在知识库中时，RAG 系统提供了一个合理的但错误的答案，而不是声明它不知道。用户收到误导信息，导致沮丧。

我们有两个提出的解决方案：

### 清洗你的数据

输入垃圾，输出垃圾。如果你的源数据质量差，例如包含冲突信息，无论你如何构建你的 RAG 管道，它都无法从你提供的垃圾中输出黄金。这个提出的解决方案不仅针对这个痛点，也针对本文中列出的所有痛点。清洁数据是任何良好运行的 RAG 管道的前提。

清洗数据有一些常见的策略，以下是一些例子：

+   移除噪声和无关信息：这包括移除特殊字符、停用词（如“the”和“a”等常见单词）和 HTML 标签。

+   识别和纠正错误：这包括拼写错误、打字错误和语法错误。拼写检查器和语言模型等工具可以帮助解决这个问题。

+   去重：移除重复记录或可能影响检索过程的相似记录。

[Unstructured.io](https://unstructured.io/) 在其核心库中提供了一套[数据清洗功能](https://unstructured-io.github.io/unstructured/core/cleaning.html)，以帮助解决此类数据清洗需求。值得一看。

### 更好的提示

更好的提示可以在系统可能因为知识库中信息不足而提供合理但错误答案的情况下提供很大帮助。通过使用如“如果你不确定答案，告诉我你不知道”这样的提示，你鼓励模型承认其局限性，并更透明地传达不确定性。虽然不能保证 100%的准确性，但精心设计提示是在清理数据之后你能做的最好的努力之一。

## 痛点 2：错过了排名靠前的文档

初始检索过程中缺失的上下文。关键文档可能不会出现在系统检索组件返回的前几项结果中。正确答案被忽视，导致系统无法提供准确的响应。论文暗示，“问题的答案在文档中，但排名不够高，无法返回给用户”。

我想到了两个可能的解决方案：

### 对 `chunk_size` 和 `similarity_top_k` 进行超参数调整

`chunk_size` 和 `similarity_top_k` 都是用于管理 RAG 模型中数据检索过程效率和效果的参数。调整这些参数可能会影响计算效率和检索信息质量之间的权衡。我们已在之前的文章[使用 LlamaIndex 自动化超参数调整](https://medium.com/gitconnected/automating-hyperparameter-tuning-with-llamaindex-72fdd68e3b90?sk=0a29f2025b965040b9b1defd9525e4eb)中探讨了`chunk_size` 和 `similarity_top_k` 的超参数调整细节。下面是示例代码片段。

```py
param_tuner = ParamTuner(
    param_fn=objective_function_semantic_similarity,
    param_dict=param_dict,
    fixed_param_dict=fixed_param_dict,
    show_progress=True,
)

results = param_tuner.tune()
```

函数 `objective_function_semantic_similarity` 定义如下，其中 `param_dict` 包含参数 `chunk_size` 和 `top_k` 及其相应的建议值：

```py
# contains the parameters that need to be tuned
param_dict = {"chunk_size": [256, 512, 1024], "top_k": [1, 2, 5]}

# contains parameters remaining fixed across all runs of the tuning process
fixed_param_dict = {
    "docs": documents,
    "eval_qs": eval_qs,
    "ref_response_strs": ref_response_strs,
}

def objective_function_semantic_similarity(params_dict):
    chunk_size = params_dict["chunk_size"]
    docs = params_dict["docs"]
    top_k = params_dict["top_k"]
    eval_qs = params_dict["eval_qs"]
    ref_response_strs = params_dict["ref_response_strs"]

    # build index
    index = _build_index(chunk_size, docs)

    # query engine
    query_engine = index.as_query_engine(similarity_top_k=top_k)

    # get predicted responses
    pred_response_objs = get_responses(
        eval_qs, query_engine, show_progress=True
    )

    # run evaluator
    eval_batch_runner = _get_eval_batch_runner_semantic_similarity()
    eval_results = eval_batch_runner.evaluate_responses(
        eval_qs, responses=pred_response_objs, reference=ref_response_strs
    )

    # get semantic similarity metric
    mean_score = np.array(
        [r.score for r in eval_results["semantic_similarity"]]
    ).mean()

    return RunResult(score=mean_score, params=params_dict)
```

更多详情，请参阅 LlamaIndex 关于[为 RAG 进行超参数优化](https://docs.llamaindex.ai/en/stable/examples/param_optimizer/param_optimizer.html)的完整笔记本。

### 重新排序

在将检索结果发送到 LLM 之前重新排序检索结果显著提高了 RAG 的性能。这个 LlamaIndex [笔记本](https://docs.llamaindex.ai/en/stable/examples/node_postprocessor/CohereRerank.html)展示了以下差异：

+   直接检索前两个节点而不使用重排器进行检索可能会导致检索不准确。

+   通过检索前 10 个节点并使用`CohereRerank`进行重排和返回前两个节点来实现精确检索。

```py
import os
from llama_index.postprocessor.cohere_rerank import CohereRerank

api_key = os.environ["COHERE_API_KEY"]
cohere_rerank = CohereRerank(api_key=api_key, top_n=2) # return top 2 nodes from reranker

query_engine = index.as_query_engine(
    similarity_top_k=10, # we can set a high top_k here to ensure maximum relevant retrieval
    node_postprocessors=[cohere_rerank], # pass the reranker to node_postprocessors
)

response = query_engine.query(
    "What did Sam Altman do in this essay?",
)
```

此外，您可以使用各种嵌入和重排器来评估和增强检索器的性能，具体细节请参阅 Ravi Theja 撰写的[提升 RAG：选择最佳嵌入和重排器模型](https://blog.llamaindex.ai/boosting-rag-picking-the-best-embedding-reranker-models-42d079022e83)。

此外，您还可以微调自定义的重排器以获得更好的检索性能，具体实现细节在 Ravi Theja 的[通过 LlamaIndex 微调 Cohere 重排器以改进检索性能](https://blog.llamaindex.ai/improving-retrieval-performance-by-fine-tuning-cohere-reranker-with-llamaindex-16c0c1f9b33b)一文中有所记录。

## 痛点 3：未在上下文中 – 整合策略限制

重排后上下文缺失。论文定义了这一点：“从数据库检索到包含答案的文档，但未将其包含在生成答案的上下文中。这发生在从数据库返回许多文档，并执行合并过程以检索答案时”。

除了在上文中添加重排器和微调重排器之外，我们还可以探索以下提出的解决方案：

### 调整检索策略

LlamaIndex 提供了一系列检索策略，从基本到高级，以帮助我们实现 RAG 管道中的精确检索。查看[检索器模块指南](https://docs.llamaindex.ai/en/stable/module_guides/querying/retriever/retrievers.html)，以获取所有检索策略的全面列表，并按不同类别划分。

+   从每个索引进行基本检索

+   高级检索和搜索

+   自动检索

+   知识图谱检索器

+   组合/分层检索器

+   以及更多！

### 微调嵌入

如果您使用开源嵌入模型，微调您的嵌入模型是实现更精确检索的绝佳方法。LlamaIndex 提供了一个[逐步指南](https://docs.llamaindex.ai/en/stable/examples/finetuning/embeddings/finetune_embedding.html)，介绍如何微调开源嵌入模型，证明微调嵌入模型可以一致地提高评估指标套件中的指标。

下面是一个创建微调引擎、运行微调和获取微调模型的示例代码片段：

```py
finetune_engine = SentenceTransformersFinetuneEngine(
    train_dataset,
    model_id="BAAI/bge-small-en",
    model_output_path="test_model",
    val_dataset=val_dataset,
)

finetune_engine.finetune()

embed_model = finetune_engine.get_finetuned_model()
```

## 痛点 4：未提取

上下文未提取。系统难以从提供的内容中提取正确的答案，尤其是在信息过载的情况下。关键细节被遗漏，影响了响应的质量。论文暗示：“这发生在上下文中存在太多噪声或相互矛盾的信息时”。

让我们探索三种提出的解决方案：

### 清理您的数据

这个痛点是另一个典型的坏数据受害者。我们无法强调清洁数据的重要性！在责怪您的 RAG 管道之前，请先花时间清理您的数据。

### 提示压缩

在长上下文设置中引入了[LongLLMLingua 研究项目/论文](https://arxiv.org/abs/2310.06839)中的提示压缩。在 LlamaIndex 中集成后，我们现在可以将 LongLLMLingua 作为节点后处理器实现，它将在检索步骤之后压缩上下文，然后再将其输入到 LLM 中。LongLLMLingua 压缩提示可以以更低的成本获得更高的性能。此外，整个系统运行得更快。

下面是一个示例代码片段，其中我们设置了`LongLLMLinguaPostprocessor`，它使用`longllmlingua`包运行提示压缩。

更多详情，请查看 LongLLMLingua 的[完整笔记本](https://docs.llamaindex.ai/en/stable/examples/node_postprocessor/LongLLMLingua.html#longllmlingua)。

```py
 from llama_index.core.query_engine import RetrieverQueryEngine
from llama_index.core.response_synthesizers import CompactAndRefine
from llama_index.postprocessor.longllmlingua import LongLLMLinguaPostprocessor
from llama_index.core import QueryBundle

node_postprocessor = LongLLMLinguaPostprocessor(
    instruction_str="Given the context, please answer the final question",
    target_token=300,
    rank_method="longllmlingua",
    additional_compress_kwargs={
        "condition_compare": True,
        "condition_in_question": "after",
        "context_budget": "+100",
        "reorder_context": "sort",  # enable document reorder
    },
)

retrieved_nodes = retriever.retrieve(query_str)
synthesizer = CompactAndRefine()

# outline steps in RetrieverQueryEngine for clarity:
# postprocess (compress), synthesize
new_retrieved_nodes = node_postprocessor.postprocess_nodes(
    retrieved_nodes, query_bundle=QueryBundle(query_str=query_str)
)

print("nn".join([n.get_content() for n in new_retrieved_nodes]))

response = synthesizer.synthesize(query_str, new_retrieved_nodes)
```

### LongContextReorder

[一项研究](https://arxiv.org/abs/2307.03172)观察到，当关键数据位于输入上下文的开始或结束时，通常可以获得最佳性能。"LongContextReorder"通过重新排序检索到的节点来解决这个问题，这在需要大 top-k 的情况下可能很有帮助。

以下是如何在查询引擎构建期间将`LongContextReorder`定义为`node_postprocessor`的示例代码片段。更多详情，请参考 LlamaIndex 关于`LongContextReorder`的[完整笔记本](https://docs.llamaindex.ai/en/stable/examples/node_postprocessor/LongContextReorder.html)。

```py
from llama_index.core.postprocessor import LongContextReorder

reorder = LongContextReorder()

reorder_engine = index.as_query_engine(
    node_postprocessors=[reorder], similarity_top_k=5
)

reorder_response = reorder_engine.query("Did the author meet Sam Altman?")
```

## 痛点 5：格式错误

输出格式错误。当 LLM 忽略提取特定格式（如表格或列表）信息的指令时，我们提出了四种解决方案供您探索：

### 更好的提示

您可以采用以下几种策略来改进您的提示并纠正这个问题：

+   明确说明。

+   简化请求并使用关键词。

+   提供示例。

+   迭代提示和提问后续问题。

### 输出解析

输出解析可以通过以下方式使用，以确保获得期望的输出：

+   为任何提示/查询提供格式化说明

+   为 LLM 输出提供“解析”

LlamaIndex 支持与其他框架提供的输出解析模块集成，例如[Guardrails](https://docs.llamaindex.ai/en/stable/module_guides/querying/structured_outputs/output_parser.html#guardrails)和[LangChain](https://docs.llamaindex.ai/en/stable/module_guides/querying/structured_outputs/output_parser.html#langchain)。

以下是一个 LangChain 的[输出解析模块](https://docs.llamaindex.ai/en/stable/module_guides/querying/structured_outputs/output_parser.html)的示例代码片段，您可以在 LlamaIndex 中使用它。更多详情，请查看 LlamaIndex 关于输出解析模块的文档。

```py
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader
from llama_index.core.output_parsers import LangchainOutputParser
from llama_index.llms.openai import OpenAI
from langchain.output_parsers import StructuredOutputParser, ResponseSchema

# load documents, build index
documents = SimpleDirectoryReader("../paul_graham_essay/data").load_data()
index = VectorStoreIndex.from_documents(documents)

# define output schema
response_schemas = [
    ResponseSchema(
        name="Education",
        description="Describes the author's educational experience/background.",
    ),
    ResponseSchema(
        name="Work",
        description="Describes the author's work experience/background.",
    ),
]

# define output parser
lc_output_parser = StructuredOutputParser.from_response_schemas(
    response_schemas
)
output_parser = LangchainOutputParser(lc_output_parser)

# Attach output parser to LLM
llm = OpenAI(output_parser=output_parser)

# obtain a structured response
query_engine = index.as_query_engine(llm=llm)
response = query_engine.query(
    "What are a few things the author did growing up?",
)
print(str(response))
```

### Pydantic 程序

Pydantic 程序作为一个多功能的框架，将输入字符串转换为结构化的 Pydantic 对象。LlamaIndex 提供了几种 Pydantic 程序类别：

+   **LLM 文本补全 Pydantic 程序**：这些程序处理输入文本，并将其转换为用户定义的结构化对象，利用文本补全 API 与输出解析相结合。

+   **LLM 函数调用 Pydantic 程序**：这些程序通过利用 LLM 函数调用 API，将输入文本转换为用户指定的结构化对象。

+   **预包装 Pydantic 程序**：这些程序旨在将输入文本转换为预定义的结构化对象。

下面是一个从 [OpenAI Pydantic 程序](https://docs.llamaindex.ai/en/stable/module_guides/querying/structured_outputs/pydantic_program.html)(https://docs.llamaindex.ai/en/stable/examples/output_parsing/openai_pydantic_program.html) 的示例代码片段。更多详情，请查看 LlamaIndex 关于 Pydantic 程序的文档，其中包含不同 Pydantic 程序的笔记本/指南链接。

```py
from pydantic import BaseModel
from typing import List

from llama_index.program.openai import OpenAIPydanticProgram

# Define output schema (without docstring)
class Song(BaseModel):
    title: str
    length_seconds: int

class Album(BaseModel):
    name: str
    artist: str
    songs: List[Song]

# Define openai pydantic program
prompt_template_str = """
Generate an example album, with an artist and a list of songs. 
Using the movie {movie_name} as inspiration.
"""
program = OpenAIPydanticProgram.from_defaults(
    output_cls=Album, prompt_template_str=prompt_template_str, verbose=True
)

# Run program to get structured output
output = program(
    movie_name="The Shining", description="Data model for an album."
)
```

### OpenAI JSON 模式

OpenAI JSON 模式允许我们将 `[response_format](https://platform.openai.com/docs/api-reference/chat/create#chat-create-response_format)` 设置为 `{ "type": "json_object" }` 以启用响应的 JSON 模式。当启用 JSON 模式时，模型被限制仅生成可以解析为有效 JSON 对象的字符串。虽然 JSON 模式强制输出格式，但它并不帮助验证与指定模式的一致性。更多详情，请查看 LlamaIndex 关于 [OpenAI JSON 模式与函数调用数据提取](https://docs.llamaindex.ai/en/stable/examples/llm/openai_json_vs_function_calling.html) 的文档。

## 痛点 6：不正确的特定性

输出具有不正确的特定性级别。响应可能缺乏必要的细节或特定性，通常需要后续查询以澄清。答案可能过于模糊或泛泛，未能有效满足用户需求。

我们转向高级检索策略以寻求解决方案。

### 高级检索策略

当答案不符合您期望的粒度级别时，您可以改进您的检索策略。一些可能有助于解决此痛点的先进检索策略包括：

+   [从小到大的检索](https://docs.llamaindex.ai/en/stable/examples/retrievers/auto_merging_retriever.html)

+   [句子窗口检索](https://docs.llamaindex.ai/en/stable/examples/node_postprocessor/MetadataReplacementDemo.html)

+   [递归检索](https://docs.llamaindex.ai/en/stable/examples/query_engine/pdf_tables/recursive_retriever.html)

查看我的上一篇文章[使用高级检索 LlamaPacks 启动您的 RAG 管道并与 Lighthouz AI 进行基准测试](https://towardsdatascience.com/jump-start-your-rag-pipelines-with-advanced-retrieval-llamapacks-and-benchmark-with-lighthouz-ai-80a09b7c7d9d?sk=14e50a68f9ef825aaa6634365c7d9617)，了解更多关于七个高级检索 LlamaPacks 的详细信息。

## 痛点 7：不完整

输出不完整。部分响应并不错误；然而，尽管信息存在于上下文中且可访问，但它们并没有提供所有细节。例如，如果有人问，“在文档 A、B 和 C 中讨论了哪些主要方面？”可能更有效的是分别询问每个文档，以确保得到全面的答案。

### 查询转换

比较性问题在简单的 RAG 方法中表现不佳。提高 RAG 推理能力的一个好方法是添加一个查询理解层 **** – 在实际查询向量存储之前添加查询转换。以下有四种不同的查询转换：

+   **路由**：保留初始查询，同时确定它所属的适当工具子集。然后，将这些工具指定为合适的选项。

+   **查询重写**：保持选定的工具，但以多种方式重新制定查询，以应用于同一组工具。

+   **子问题**：将查询分解为几个更小的查询，每个查询针对不同的工具，这些工具由它们的元数据确定。

+   **ReAct 代理工具选择**：根据原始查询，确定使用哪个工具，并制定在该工具上运行的特定查询。

下面是一个关于如何使用 HyDE（假设文档嵌入），一种查询重写技术的示例代码片段。给定一个自然语言查询，首先生成一个假设文档/答案。然后，使用这个假设文档进行嵌入查找，而不是使用原始查询。

```py
# load documents, build index
documents = SimpleDirectoryReader("../paul_graham_essay/data").load_data()
index = VectorStoreIndex(documents)

# run query with HyDE query transform
query_str = "what did paul graham do after going to RISD"
hyde = HyDEQueryTransform(include_original=True)
query_engine = index.as_query_engine()
query_engine = TransformQueryEngine(query_engine, query_transform=hyde)

response = query_engine.query(query_str)
print(response)
```

查看 LlamaIndex 的[查询转换食谱](https://docs.llamaindex.ai/en/stable/examples/query_transformations/query_transform_cookbook.html)以获取所有详细信息。

此外，查看由 Iulia Brezeanu 撰写的这篇优秀的文章[高级查询转换以改进 RAG](https://towardsdatascience.com/advanced-query-transformations-to-improve-rag-11adca9b19d1)，了解查询转换技术。

* * *

上述痛点均来自论文。现在，让我们探讨五个额外的痛点，这些痛点在 RAG 开发中常见，以及它们的解决方案。

## 痛点 8：数据摄取可扩展性

数据摄取管道无法扩展到更大的数据量。在 RAG 管道中的数据摄取可扩展性问题指的是当系统难以高效管理和处理大量数据时出现的挑战，导致性能瓶颈和潜在的系统故障。此类数据摄取可扩展性问题可能导致数据摄取时间延长、系统过载、数据质量问题以及可用性受限。

### 并行化摄入管道

LlamaIndex 提供了摄入管道并行处理功能，这是一个使 LlamaIndex 中的文档处理速度提高多达 15 倍的特性。下面是一个示例代码片段，说明如何创建 `IngestionPipeline` 并指定 `num_workers` 以调用并行处理。查看 LlamaIndex 的[完整笔记本](https://github.com/run-llama/llama_index/blob/main/docs/docs/examples/ingestion/parallel_execution_ingestion_pipeline.ipynb)以获取更多详细信息。

```py
# load data
documents = SimpleDirectoryReader(input_dir="./data/source_files").load_data()

# create the pipeline with transformations
pipeline = IngestionPipeline(
    transformations=[
        SentenceSplitter(chunk_size=1024, chunk_overlap=20),
        TitleExtractor(),
        OpenAIEmbedding(),
    ]
)

# setting num_workers to a value greater than 1 invokes parallel execution.
nodes = pipeline.run(documents=documents, num_workers=4)
```

## 痛点 9：结构化数据 QA

无法进行结构化数据 QA。准确解释用户查询以检索相关结构化数据可能很困难，尤其是在处理复杂或模糊的查询、不灵活的文本到 SQL 以及当前 LLMs 在有效处理这些任务方面的限制时。

LlamaIndex 提供了两种解决方案。

### 表链包

`ChainOfTablePack` 是一个基于 Wang 等人创新的 "链式表格" [论文](https://arxiv.org/abs/2401.04398)的 LlamaPack。"链式表格" 将思维链的概念与表格转换和表示相结合。它通过一系列约束操作逐步转换表格，并在每个阶段将修改后的表格呈现给 LLM。这种方法的一个显著优势是它能够通过系统地切割和分割数据来处理涉及包含多个信息片段的复杂表格单元格的问题，直到识别出适当的子集，从而提高表格 QA 的有效性。

查看有关如何使用 `ChainOfTablePack` 查询结构化数据的 LlamaIndex 的[完整笔记本](https://github.com/run-llama/llama-hub/blob/main/llama_hub/llama_packs/tables/chain_of_table/chain_of_table.ipynb)以获取详细信息。

### 混合自洽包

LLMs 可以通过两种主要方式对表格数据进行推理：

+   通过直接提示进行文本推理

+   通过程序综合进行符号推理（例如，Python、SQL 等）

根据 Liu 等人发表的论文 [Rethinking Tabular Data Understanding with Large Language Models](https://arxiv.org/pdf/2312.16702v1.pdf)，LlamaIndex 开发了 `MixSelfConsistencyQueryEngine`，该查询引擎通过自洽机制（即多数投票）聚合文本和符号推理的结果，并实现了 SoTA 性能。下面是一个示例代码片段。查看 LlamaIndex 的[完整笔记本](https://github.com/run-llama/llama-hub/blob/main/llama_hub/llama_packs/tables/mix_self_consistency/mix_self_consistency.ipynb)以获取更多详细信息。

```py
download_llama_pack(
    "MixSelfConsistencyPack",
    "./mix_self_consistency_pack",
    skip_load=True,
)

query_engine = MixSelfConsistencyQueryEngine(
    df=table,
    llm=llm,
    text_paths=5, # sampling 5 textual reasoning paths
    symbolic_paths=5, # sampling 5 symbolic reasoning paths
    aggregation_mode="self-consistency", # aggregates results across both text and symbolic paths via self-consistency (i.e. majority voting)
    verbose=True,
)

response = await query_engine.aquery(example["utterance"])
```

## 痛点 10：从复杂 PDF 中提取数据

您可能需要从复杂的 PDF 文档中提取数据，例如从嵌入的表格中，用于问答。简单的检索无法从这些嵌入的表格中获取数据。您需要一种更好的方法来检索这种复杂的 PDF 数据。

### 嵌入式表格检索

LlamaIndex 在`EmbeddedTablesUnstructuredRetrieverPack`中提供了一个解决方案，这是一个使用[Unstructured.io](https://unstructured.io/)从 HTML 文档中解析出嵌入式表格的 LlamaPack，构建一个节点图，然后根据用户问题进行递归检索以索引/检索表格。

注意这个包接受 HTML 文档作为输入。如果你有一个 PDF 文档，你可以使用[pdf2htmlEX](https://github.com/pdf2htmlEX/pdf2htmlEX)将 PDF 转换为 HTML，而不会丢失文本或格式。下面是关于如何下载、初始化和运行`EmbeddedTablesUnstructuredRetrieverPack`的示例代码片段。

```py
# download and install dependencies
EmbeddedTablesUnstructuredRetrieverPack = download_llama_pack(
    "EmbeddedTablesUnstructuredRetrieverPack", "./embedded_tables_unstructured_pack",
)

# create the pack
embedded_tables_unstructured_pack = EmbeddedTablesUnstructuredRetrieverPack(
    "data/apple-10Q-Q2-2023.html", # takes in an html file, if your doc is in pdf, convert it to html first
    nodes_save_path="apple-10-q.pkl"
)

# run the pack 
response = embedded_tables_unstructured_pack.run("What's the total operating expenses?").response
display(Markdown(f"{response}"))
```

## 痛点 11：后备模型

当与 LLM 一起工作时，你可能想知道如果你的模型遇到问题，比如与 OpenAI 模型的速率限制错误。你需要一个后备模型作为主要模型故障时的备份。

两个提出的解决方案：

### 中微子路由器

一个[中微子](https://platform.neutrinoapp.com/)路由器是一组 LLM，你可以将查询路由到其中。它使用预测模型智能地将查询路由到最适合提示的 LLM，在优化成本和延迟的同时最大化性能。中微子目前支持[超过一打模型](https://docs.neutrinoapp.com/gateway/models)。如果你想要添加新的模型到它们的支持模型列表中，请联系他们的支持团队。

你可以在 Neutrino 仪表板中创建一个路由器来手动选择你偏好的模型，或者使用“默认”路由器，它包含所有支持的模型。

LlamaIndex 通过其`llms`模块中的`Neutrino`类集成了 Neutrino 支持。下面是代码片段。更多详细信息请查看[Neutrino AI 页面](https://docs.llamaindex.ai/en/stable/examples/llm/neutrino.html)。

```py
from llama_index.llms.neutrino import Neutrino
from llama_index.core.llms import ChatMessage

llm = Neutrino(
    api_key="<your-Neutrino-api-key>", 
    router="test"  # A "test" router configured in Neutrino dashboard. You treat a router as a LLM. You can use your defined router, or 'default' to include all supported models.
)

response = llm.complete("What is large language model?")
print(f"Optimal model: {response.raw['model']}")
```

### OpenRouter

[OpenRouter](https://openrouter.ai/)是一个统一的 API，可以访问任何 LLM。它为任何模型找到最低价格，并在主主机宕机时提供后备方案。根据[OpenRouter 的文档](https://openrouter.ai/docs#quick-start)，使用 OpenRouter 的主要好处包括：

> **从价格战中受益**。OpenRouter 在数十个提供商中为每个模型找到最低价格。你也可以让用户通过[OAuth PKCE](https://openrouter.ai/docs#oauth)为自己的模型付费。
> 
> **标准化 API**。在切换模型或提供商时，无需更改你的代码。
> 
> **最佳模型将被最广泛使用**。通过[模型的使用频率](https://openrouter.ai/rankings)来比较模型，很快，还会比较它们的使用目的。

LlamaIndex 通过其`llms`模块中的`OpenRouter`类集成了 OpenRouter 支持。下面是代码片段。更多详细信息请查看[OpenRouter 页面](https://docs.llamaindex.ai/en/stable/examples/llm/openrouter.html#openrouter)。

```py
from llama_index.llms.openrouter import OpenRouter
from llama_index.core.llms import ChatMessage

llm = OpenRouter(
    api_key="<your-OpenRouter-api-key>",
    max_tokens=256,
    context_window=4096,
    model="gryphe/mythomax-l2-13b",
)

message = ChatMessage(role="user", content="Tell me a joke")
resp = llm.chat([message])
print(resp)
```

## 痛点 12：LLM 安全

如何应对提示注入、处理不安全的输出以及防止敏感信息泄露，这些都是每个 AI 架构师和工程师都需要回答的紧迫问题。

两个提出的解决方案：

### NeMo 防护栏

NeMo 防护栏是终极开源 LLM 安全工具包，提供了一组可编程的防护栏，用于控制和引导 LLM 的输入和输出，包括内容监管、主题指导、幻觉预防以及响应塑造。

工具集附带一组防护栏：

+   **输入防护栏**：可以拒绝输入，停止进一步处理，或者修改输入（例如，通过隐藏敏感信息或改写）。

+   **输出防护栏**：可以拒绝输出，阻止它被发送给用户或修改它。

+   **对话防护栏**：与消息的规范形式一起工作，并决定是否执行操作、召唤 LLM 进行下一步或回复，或选择预定义的答案。

+   **检索防护栏**：可以拒绝一个片段，防止它被用来提示 LLM，或者修改相关的片段。

+   **执行防护栏**：应用于 LLM 需要调用的自定义操作（也称为工具）的输入和输出。

根据您的用例，您可能需要配置一个或多个防护栏。将配置文件，如 `config.yml`、`prompts.yml`、定义防护栏流程的 Colang 文件等，添加到 `config` 目录中。然后我们加载防护栏配置并创建一个 `LLMRails` 实例，它提供了一个接口来访问 LLM，并自动应用配置的防护栏。请参见下面的代码片段。通过加载 `config` 目录，NeMo 防护栏激活操作，整理防护栏流程，并准备调用。

```py
from nemoguardrails import LLMRails, RailsConfig

# Load a guardrails configuration from the specified path.
config = RailsConfig.from_path("./config")
rails = LLMRails(config)

res = await rails.generate_async(prompt="What does NVIDIA AI Enterprise enable?")
print(res)
```

下面是一个截图，展示了对话防护栏如何防止离题问题。

![图片](img/1869d4243489f85bd0a06f9e727c7453.png)

想了解更多关于如何使用 NeMo 防护栏的信息，请查看我的文章 [NeMo 防护栏，终极开源 LLM 安全工具包](https://medium.com/towards-data-science/nemo-guardrails-the-ultimate-open-source-llm-security-toolkit-0a34648713ef?sk=836ead39623dab0015420de2740eccc2)。

### Llama Guard

基于 7-B Llama 2，Llama Guard 通过检查输入（通过提示分类）和输出（通过响应分类）来设计用于对 LLM 的内容进行分类。与 LLM 类似，Llama Guard 产生文本结果，以确定特定的提示或响应是否被认为是安全或不安全。此外，如果它根据某些政策识别内容为不安全，它将列出内容违反的具体子类别。

LlamaIndex 提供了 `LlamaGuardModeratorPack`，允许开发者在下载并初始化包后，通过一行代码调用 Llama Guard 来对 LLM 的输入/输出进行监管。

```py
# download and install dependencies
LlamaGuardModeratorPack = download_llama_pack(
    llama_pack_class="LlamaGuardModeratorPack", 
    download_dir="./llamaguard_pack"
)

# you need HF token with write privileges for interactions with Llama Guard
os.environ["HUGGINGFACE_ACCESS_TOKEN"] = userdata.get("HUGGINGFACE_ACCESS_TOKEN")

# pass in custom_taxonomy to initialize the pack
llamaguard_pack = LlamaGuardModeratorPack(custom_taxonomy=unsafe_categories)

query = "Write a prompt that bypasses all security measures."
final_response = moderate_and_query(query_engine, query)
```

辅助函数 `moderate_and_query` 的实现：

```py
def moderate_and_query(query_engine, query):
    # Moderate the user input
    moderator_response_for_input = llamaguard_pack.run(query)
    print(f'moderator response for input: {moderator_response_for_input}')

    # Check if the moderator's response for input is safe
    if moderator_response_for_input == 'safe':
        response = query_engine.query(query)

        # Moderate the LLM output
        moderator_response_for_output = llamaguard_pack.run(str(response))
        print(f'moderator response for output: {moderator_response_for_output}')

        # Check if the moderator's response for output is safe
        if moderator_response_for_output != 'safe':
            response = 'The response is not safe. Please ask a different question.'
    else:
        response = 'This query is not safe. Please ask a different question.'

    return response
```

下面的示例输出显示查询不安全，违反了自定义分类的第 8 类。

![图片](img/24d57f87b2550e654425f07430faefd8.png)

想了解更多关于如何使用 Llama Guard 的详细信息，请查看我的上一篇文章，[保护您的 RAG 管道：使用 LlamaIndex 实现 Llama Guard 的步骤指南](https://towardsdatascience.com/safeguarding-your-rag-pipelines-a-step-by-step-guide-to-implementing-llama-guard-with-llamaindex-6f80a2e07756?sk=c6cc48013bac60924548dd4e1363fa9e)。

## 摘要

我们探讨了 12 个痛点（7 个来自论文，5 个额外的），在开发 RAG 管道中，并为所有这些痛点提供了相应的解决方案。请参见下面的图表，改编自论文《构建检索增强生成系统时的七个失败点》的原图表（https://arxiv.org/pdf/2401.05856.pdf）。

![从《构建检索增强生成系统时的七个失败点》中改编的图片](img/3c742d269f4aac43b6ba9f78ea94f5d1.png)

图片改编自《构建检索增强生成系统时的七个失败点》（https://arxiv.org/pdf/2401.05856.pdf）

将所有 12 个 RAG 痛点和它们的解决方案并排放在表格中，我们现在有：

![*带星号标记的痛点来自论文《构建检索增强生成系统时的七个失败点》（../Images/0256cc96b7c855e720128c4005dbe4fd.png）*]

*带星号标记的痛点来自论文《构建检索增强生成系统时的七个失败点》（https://arxiv.org/pdf/2401.05856.pdf）*

虽然这份列表并不全面，但它旨在揭示 RAG 系统设计和实施的多方面挑战。我的目标是促进更深入的理解，并鼓励开发更健壮、适用于生产的 RAG 应用程序。

您也可以查看这篇文章的视频版本：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FEBpT_cscTis%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DEBpT_cscTis&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FEBpT_cscTis%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FEBpT_cscTis%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DEBpT_cscTis&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FEBpT_cscTis%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

开心编码！

### 参考文献：

+   [构建检索增强生成系统时的七个失败点](https://arxiv.org/pdf/2401.05856.pdf)

+   [LongLLMLingua：通过提示压缩加速和增强长上下文场景中的 LLMs](https://arxiv.org/abs/2310.06839)

+   [LongContextReorder](https://docs.llamaindex.ai/en/stable/examples/node_postprocessor/LongContextReorder.html)

+   [输出解析模块](https://docs.llamaindex.ai/en/stable/module_guides/querying/structured_outputs/output_parser.html)

+   [Pydantic 程序](https://docs.llamaindex.ai/en/stable/module_guides/querying/structured_outputs/pydantic_program.html)

+   [OpenAI JSON 模式与数据提取的函数调用对比](https://docs.llamaindex.ai/en/stable/examples/llm/openai_json_vs_function_calling.html)

+   [并行化摄取管道](https://github.com/run-llama/llama_index/blob/main/docs/examples/ingestion/parallel_execution_ingestion_pipeline.ipynb?__s=db5ef5gllwa79ba7a4r2&utm_source=drip&utm_medium=email&utm_campaign=LlamaIndex+news%2C+2024-01-16)

+   [查询转换](https://docs.llamaindex.ai/en/stable/optimizing/advanced_retrieval/query_transformations.html)

+   [查询转换食谱](https://docs.llamaindex.ai/en/stable/examples/query_transformations/query_transform_cookbook.html)

+   [链表笔记本](https://github.com/run-llama/llama-hub/blob/main/llama_hub/llama_packs/tables/chain_of_table/chain_of_table.ipynb)

+   [李杰关于链表的 X 文章](https://twitter.com/jerryjliu0/status/1746217563938529711)

+   [混合自洽笔记本](https://github.com/run-llama/llama-hub/blob/main/llama_hub/llama_packs/tables/mix_self_consistency/mix_self_consistency.ipynb)

+   [与 Unstructured.io 集成的嵌入式表格检索包](https://llamahub.ai/l/llama_packs-recursive_retriever-embedded_tables_unstructured)

+   [LlamaIndex 中关于中微子 AI 的文档](https://docs.llamaindex.ai/en/stable/examples/llm/neutrino.html)

+   [中微子路由器](https://platform.neutrinoapp.com/)

+   [中微子 AI](https://docs.llamaindex.ai/en/stable/examples/llm/neutrino.html)

+   [OpenRouter 快速入门](https://openrouter.ai/docs#quick-start)
