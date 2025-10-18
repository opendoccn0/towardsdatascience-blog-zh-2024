# 量化 Mistral 7B 与 TinyLlama 在资源受限系统中的应用

> 原文：[`towardsdatascience.com/quantized-mistral-7b-vs-tinyllama-for-resource-constrained-systems-a6ce4ab95b03`](https://towardsdatascience.com/quantized-mistral-7b-vs-tinyllama-for-resource-constrained-systems-a6ce4ab95b03)

![由作者根据提示使用 Canva 生成](img/2e0b54fd82eab374a76da20ffa9bed9d.png)

由作者根据提示使用 Canva 生成

随着一家法国初创公司 Mistral 推出的开源语言模型 Mistral 7B 的引入，像 ChatGPT 和 claude.ai 这样的专有模型所展现的令人惊叹的性能现在也向开源社区开放了。为了探索在资源受限系统上使用此模型的可行性，其 *量化* 版本已被证明在保持出色性能的同时。

尽管在先前的 [研究](https://medium.com/@heelara/querying-internal-documents-using-mistral-7b-with-context-of-ensemble-retrievers-f40aadaf8a6e) 中，2 位量化的 Mistral 7B 模型以优异的成绩通过了精度测试，但在 Mac 上平均需要大约 2 分钟的时间来回答问题。现在出现了 TinyLlama [1]，这是一个紧凑的 1.1B 语言模型，它在 30 万亿个标记上进行了预训练，具有与 Llama 2 相同的架构和分词器。它旨在针对资源受限的环境。

在本文中，我们将比较量化 Mistral 7B 与量化 TinyLlama 1.1B 在集成检索增强生成 (RAG) 设置中问答能力的准确性和响应时间性能。

**内容** 使能技术 系统架构 环境设置 实现 结果与讨论 最终思考

## 使能技术

此测试将在配备 8GB RAM 的 MacBook Air M1 上进行。由于其有限的计算和内存资源，我们正在采用这些 LLMs 的量化版本。本质上，量化涉及使用更少的位来表示模型的参数，这有效地压缩了模型。这种压缩导致内存使用减少、执行时间加快和能源效率提高，但以精度为代价。我们将使用 2 位量化的 Mistral 7B Instruct 和 5 位量化的 TinyLlama 1.1B Chat 模型，以 [GGUF](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md) 格式进行这项研究。GGUF 是一种二进制格式，旨在快速加载和保存模型。为了加载这样的 GGUF 模型，我们将使用 `llama-cpp-python` 库，这是一个 `llama.cpp` 库的 Python 绑定。

检索增强生成（RAG）是在响应生成之前，通过引用其训练数据源之外的权威知识库来增强 LLM 输出的过程。一个 RAG 应用程序由一个检索系统组成，用于从语料库中检索相关文档片段，以及一个 LLM，使用检索到的片段作为上下文来生成响应。由于检索器是 RAG 的主要部分，它对整体问答（QA）系统性能有重大影响。LangChain 是一个强大的框架库，用于与 LLM 一起工作，它包括接受检索器列表作为输入的 `EnsembleRetriever`。后者基于 *互反排名融合* 算法对结果进行集成和重新排序。通过利用不同算法的优势，我们之前已经证明它实现了更好的准确率[3]。在本文中，我们将以 0.3:0.7 的比例结合 BM25 检索器和 FAISS 检索器。

为了将这些使能者整合在一起，现在让我们看看系统架构。

## 系统架构

我们将重用我们之前文章中引入的模块化架构，如下所示：

![图 1. 我们集成 RAG 应用程序的系统架构。图片由作者提供](img/ef5675a15cff5c6c088596002042e621.png)

**图 1.** 我们集成 RAG 应用程序的系统架构。图片由作者提供

该 QA 系统有三个模块，分别是：

+   第一个模块涉及加载和向量化在线 PDF 文档。

+   第二个模块涉及加载量化后的 LLM，实例化一个 FAISS 检索器和创建一个包含 FAISS 和 BM25 检索器的集成检索器实例。然后是创建一个包含 LLM、集成和自定义提示的检索链。

+   第三个模块作为 RAG 的辅助模块。它通过计算 *余弦相似度* 和 *模型响应时间* 来帮助客观地衡量 LLM 在一系列问题上的性能。

在查看实现之前，让我们准备环境。

## 环境设置

这里使用的 Python 版本是 3.10.5。我们将创建一个虚拟环境来管理这个项目。为了创建和激活环境，让我们执行以下操作：

```py
python3.10 -m venv mychat
source mychat/bin/activate
```

让我们继续安装所有必需的库（这将安装相当数量的依赖库）：

```py
pip install langchain==0.0.259
pip install faiss-cpu
pip install rank_bm25
pip install sentence_transformers
CMAKE_ARGS="-DLLAMA_METAL=on" FORCE_CMAKE=1 pip install --upgrade --force-reinstall llama-cpp-python --no-cache-dir
```

由于 langchain 最近已经重构，我们代码中使用的特定版本在上文中已显示。为了在 M1 处理器上使用具有硬件加速的 `llama-cpp-python` 库，上方的最后一个安装命令启用了 *Metal* 支持。使用 Metal，计算将在 GPU 上运行。

`faiss-cpu` 是一个库，用于使用 CPU 而不是 GPU 进行密集向量的高效相似性搜索和聚类。`rank_bm25` 也称为 Okapi BM25，是一个排名函数，用于估计文档对给定搜索查询的相关性。`sentence-transformers` 提供了计算句子和其他内容的嵌入的简单方法。

我们现在可以查看代码了。

## 实现

根据我们的系统架构，有 3 个模块，分别是 `LoadVectorize`、`LLMPerfMonitor` 和 `main` 模块。前两个模块未做任何修改，直接从我们的[先前研究](https://medium.com/@heelara/querying-internal-documents-using-mistral-7b-with-context-of-ensemble-retrievers-f40aadaf8a6e#5858)中复用。第一个模块加载的样本文档是最近发布的 600 多页加速设备指南，称为 SteelHead。

要加载任一 LLM，我们将使用一些典型模型参数实例化一个 `LlamaCpp` 实例。模型 GGUF 文件本身已预先下载并保存到特定目录。加载 Mistral 7B Instruct 或 TinyLlama Chat 模型只需指定 `LlamaCpp` 实例的 `model_path` 属性的不同值。然后，我们将创建一个具有 FAISS 和 BM25 检索器的 `EnsembleRetriever` 实例。最后，使用 `LLamaCpp` 实例、集成检索器和提示创建一个 `RetrievalQA` 链。

Mistral 提示遵循以下模板：

`<s>[INST] {context} [/INST]</s>{question}`

whereas TinyLlama 提示遵循以下格式：

`<|system|>{context}</s><|user|>{question}</s><|assistant|>`

因此，以下代码列表表示 TinyLlama 应用程序的 `main` 模块。

```py
# main.py
from langchain.retrievers import EnsembleRetriever
from langchain.chains import RetrievalQA
from langchain.prompts import PromptTemplate
from langchain.llms import LlamaCpp
import LoadVectorize
import LLMPerfMonitor
import timeit

# Prompt template 
qa_template = """<|system|>
You are a friendly chatbot who always responds in a precise manner. If answer is 
unknown to you, you will politely say so.
Use the following context to answer the question below:
{context}</s>
<|user|>
{question}</s>
<|assistant|>
"""

# Create a prompt instance 
QA_PROMPT = PromptTemplate.from_template(qa_template)

llm = LlamaCpp(
    model_path="../models/tinyllama_gguf/tinyllama-1.1b-chat-v1.0.Q5_K_M.gguf",
    temperature=0.01,
    max_tokens=2000,
    top_p=1,
    verbose=False,
    n_ctx=2048
)
# load doc, vectorize and create retrievers
db,bm25_r = LoadVectorize.load_db()
faiss_retriever = db.as_retriever(search_type="mmr", search_kwargs={'fetch_k': 3}, max_tokens_limit=1000)
r = 0.3 # ensemble ratio
ensemble_retriever = EnsembleRetriever(retrievers=[bm25_r,faiss_retriever],weights=[r,1-r])
# Custom QA Chain 
qa_chain = RetrievalQA.from_chain_type(
    llm,
    retriever=ensemble_retriever,
    chain_type_kwargs={"prompt": QA_PROMPT}
)

# List of questions 
qa_list = LLMPerfMonitor_EN.get_questions_answers()
print('model;question;cosine;resp_time')
for i,query in enumerate(qa_list[::2]):
   start = timeit.default_timer()
   result = qa_chain({"query": query})
   cos_sim = LLMPerfMonitor_EN.calc_similarity(qa_list[i*2+1],result["result"])
   time = timeit.default_timer() - start # seconds
   print(f'bm25-{r:.1f}_f-{1-r:.1f};Q{i+1};{cos_sim:.5};{time:.2f}')
```

## 结果与讨论

为了理解响应的准确性，我们计算了模型响应与专家样本答案之间的余弦相似度。为了说明，以下是针对两个模型提出的问题：

> SteelHead 对于 IPv6 优化流量何时引入了完全透明支持？

这个问题的答案是 *SteelHead RiOS v9.7*。以下是每个模型的响应。

> ***Mistral：*** 从 RiOS 9.7 版本开始，支持 IPv6 地址配置，具有端口透明度和完全透明模式；然而，只有在选择“优化”>“网络服务：对等规则”页面上的“启用增强 IPv6 自动发现”复选框时，IPv6 透明度才受支持。
> 
> ***TinyLlama：*** 从 RiOS 9.7 版本开始，SteelHead 为 IPv6 优化流量引入了完全透明支持，这是 RiO 软件的最新版本。

两个大型语言模型（LLM）都能够识别正确的代码版本。然而，两个响应都包含了额外的细节，因此并不完全准确。这对 TinyLlama 来说是个好兆头。所有 10 个问题的准确性都已在图 2 中的树状图中体现。树状图适用于表示具有固有层次结构的数据，并且可以使用矩形的面积以及颜色阴影来区分所选指标的量级。

![图 2. 展示所有问题模型准确率的树状图。图片由作者提供](img/afe3acfb6e771c54c88f1c9505ccf372.png)

**图 2.** 展示所有问题模型准确率的树状图。图片由作者提供

蓝色调越浅，余弦值越高，表明准确性越高。基于上述分析，Mistral 7B 的准确性优于 Tinyllama。与前者的包围矩形相比，前者的包围矩形呈现出浅蓝色调。两个模型在问题 #7 上的余弦值都是最差的。然而，当手动检查它们的回答时，两个模型都给出了好的答案，但与专家答案相比使用了不同的词汇，这影响了它们的相似度。

图 3 展示了 LLM 在响应时间方面的差异。这里有一个明显的赢家。TinyLlama 的响应时间比 Mistral 7B 小一个数量级。所有 TinyLlama 的响应在颜色刻度底部都是浅米色，以及比 Mistral 7B 的矩形小得多。

![图 3. 展示所有问题中模型响应时间的树状图。图片由作者提供](img/50474bb98b353c3cfd166d709ffeca0d.png)

**图 3**. 展示所有问题中模型响应时间的树状图。图片由作者提供

根据所选问题的结果，TinyLlama 在准确性方面表现合理。更重要的是，它能够比更准确的 Mistral 7B 模型更快地做出回应。正如所声称的，TinyLlama 看起来确实是一个在资源受限系统上表现良好的模型。

## 最后的想法

自从几个月前推出 Mistral 7B 模型以来，开源的 LLM 在其准确性方面经历了巨大的飞跃。即使这个模型没有在您的内部文档上进行训练，我们也能在检索增强生成（RAG）设置中利用其能力。然而，在资源受限的环境中运行如此大的模型并不完全可行。量化技术在这里帮了我们的大忙，通过减少模型参数使用的位数来实现。此外，还引入了具有更小资源占用量的模型，用于此类受限环境，TinyLlama 就是其中之一。

在本文中，我们比较了量化 Mistral 7B Instruct 与 TinyLlama 1.1B Chat 在准确性以及它们的问题响应时间方面的表现。在准确性方面，较大的模型 Mistral 7B 仍然优于 TinyLlama。然而，在响应时间方面，TinyLlama 的响应速度比 Mistral 7B 快一个数量级。在一个实例中，TinyLlama 的响应比 Mistral 7B 早了 17 次。因此，如果一个应用程序可以容忍一些准确性的下降，TinyLlama 完全适合用于资源受限的系统。

感谢您的阅读！

## 参考文献

[1] [`huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0`](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0) [2] [`python.langchain.com/docs/modules/data_connection/retrievers/ensemble`](https://python.langchain.com/docs/modules/data_connection/retrievers/ensemble) [3] [使用来自集成检索器的上下文，用 Mistral 7B 查询内部文档](https://medium.com/@heelara/querying-internal-documents-using-mistral-7b-with-context-of-ensemble-retrievers-f40aadaf8a6e)
