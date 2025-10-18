# 将多模态数据集成到大型语言模型中

> 原文：[`towardsdatascience.com/integrating-multimodal-data-into-a-large-language-model-d1965b8ab00c`](https://towardsdatascience.com/integrating-multimodal-data-into-a-large-language-model-d1965b8ab00c)

大型语言模型（LLM）有一个知识截止日期，无法回答关于其知识库中不存在的数据的查询。例如，LLM 无法回答关于去年公司会议记录的数据查询。同样，LLM 容易产生幻觉并提供看似合理的错误答案。

为了克服这个问题，检索增强生成（RAG）解决方案变得越来越流行。RAG 的主要思想是将外部文档集成到大型语言模型（LLM）中，并引导其行为只从外部知识库中回答问题。这是通过将文档（们）分割成更小的片段，计算每个片段的嵌入（数值表示），并将嵌入存储在专门的向量数据库中的索引来实现的。

![RAG 工作流程：查询被转换为嵌入，通过检索模型与向量数据库匹配，并通过 LLM 结合检索数据以生成响应（图片由作者提供）](img/21a6a7555a42fead930f8089fed30ec4.png)

RAG 工作流程：查询被转换为嵌入，通过检索模型与向量数据库匹配，并通过 LLM 结合检索数据以生成响应（图片由作者提供）。

### 上下文检索 RAG

将用户的查询与向量数据库中的小片段匹配的过程通常效果良好；然而，它存在以下问题：

+   一个问题的答案可能需要多个片段，这些片段可能相隔甚远。由于上下文丢失，无法找到所有相关的片段。例如，考虑一个法律文件的提问：“Alpha A 公司和 Beta B 公司之间合伙终止的条件是什么？”文件中的一个片段可能写着：“*协议可能在特定条件下终止*”。然而，由于缺乏任何上下文信息（没有公司名称），这个片段在检索过程中无法被选中。

+   对于某些问题，传统的“最佳匹配”搜索可能比语义搜索更有效，特别是对于精确匹配。例如，在一个电子商务文档中，使用语义搜索方法回答查询“*产品 ID 是 ZX-450 的产品是什么？*”可能会带来关于几个产品的信息，但可能会遗漏确切的“*ZX-450*”产品。

+   从向量数据库检索到的信息被传递给 LLM，LLM 根据查询生成最终答案。在这个过程中，LLM 必须决定生成最终答案的最合适的片段。检索到的片段过多可能会导致响应中包含不相关信息。因此，LLM 必须有一个排名机制。

针对这些问题，Anthropic 最近介绍了一种 [方法](https://www.anthropic.com/news/contextual-retrieval) 来为每个片段添加上下文，这种方法在性能上比简单的 RAG 有显著提升。在将文档分割成片段后，这种方法首先通过将片段连同整个文档作为上下文发送给 LLM，为每个片段分配一个简短的上下文。随后，带有上下文的片段被保存到向量数据库中。他们进一步将上下文片段与 *最佳匹配* 结合使用，利用 *[bm25 检索器](https://pub.aimind.so/understanding-the-bm25-ranking-algorithm-19f6d45c6ce)*，该检索器使用 BM25 方法搜索文档，以及一个重新排序模型，该模型根据检索到的每个片段的相关性为其分配排名分数。

### 带有上下文检索的多模态 RAG

尽管性能有了显著提升，但 Anthropic 仅证明了这些方法在文本上的适用性。许多文档中的信息丰富来源是图像（图表、图形）和复杂表格。如果我们只从文档中解析文本，我们将无法深入了解文档中的其他模态。包含图像和复杂表格的文档需要高效的解析方法，这不仅包括从文档中正确提取它们，还包括理解它们。

使用 Anthropic 的最新模型 (*claude-3–5-sonnet-20240620*) 为文档中的每个片段分配上下文可能会在大型文档的情况下产生高昂的成本，因为它涉及到在每个片段中发送整个文档。尽管 Claude 的 [提示缓存](https://www.anthropic.com/news/prompt-caching) 技术可以通过缓存 API 调用之间的常用上下文来显著降低这种成本，但成本仍然比 OpenAI 的成本效益模型如 *gpt-4o-mini* 高得多。

本文讨论了 Anthropic 方法的扩展，如下所述：

+   使用 *LlamaParse* 从文本到表格再到图像，将所有内容提取到结构良好的 Markdown 中。

+   与使用文本分割器将文档分割成片段不同，这里使用节点解析器将文档解析成 *节点*。这不仅仅涉及分割文本，还包括理解文档的结构、语义和元数据。

+   OpenAI 的极具成本效益的 LLM *gpt-4o-mini* 和嵌入模型 *text-embedding-3-small* 用于为每个节点分配上下文、生成最终响应以及计算节点的嵌入。

在 Anthropic 关于上下文检索的[博客文章](https://www.anthropic.com/news/contextual-retrieval)之后，我在 GitHub[链接](https://github.com/lesteroliver911/contextual-doc-retrieval-opneai-reranker?tab=readme-ov-file)上找到了一个部分实现。然而，它使用了传统的分块和*LlamaParse*，而没有使用最近引入的[高级模式](https://www.llamaindex.ai/blog/introducing-llamaparse-premium)。我发现 Llamaparse 的高级模式在提取文档中的不同结构方面效率显著。

Anthropic 的上下文检索[实现](https://github.com/run-llama/llama_parse/blob/main/examples/multimodal/multimodal_contextual_retrieval_rag.ipynb)也可以在[GitHub](https://github.com/run-llama/llama_index/blob/main/docs/docs/examples/cookbooks/contextual_retrieval.ipynb)上找到，它使用了*LlamaIndex*抽象；然而，它没有实现多模态解析。在撰写本文时，一个更近期的实现来自*LlamaIndex*，它使用了带有上下文检索的多模态解析。这个实现使用了 Anthropic 的 LLM（*claude-3–5-sonnet-2024062*）和[Voyage 的嵌入模型](https://docs.voyageai.com/docs/embeddings)（*voyage-3*）。然而，它们没有探索 Anthropic 博客文章中提到的*最佳搜索 25*和*重新排序*。

本文讨论的上下文检索实现是一个低成本的多模态 RAG 解决方案，通过 BM[2](https://github.com/run-llama/llama_index/blob/main/docs/docs/examples/cookbooks/contextual_retrieval.ipynb)5 搜索和重新排序，提高了检索性能。基于上下文检索的多模态 RAG（CMRAG）的性能也与基本 RAG 和*LlamaIndex*的上下文检索实现进行了比较。一些功能从以下链接经过必要的修改后进行了重用：[1](https://colab.research.google.com/drive/1PcuVqUQjacMt18p8LwODnjbsXOFMurwa?usp=sharing#scrollTo=s-bxSMSa-qJe)，2，[3](https://github.com/run-llama/llama_parse/blob/main/examples/multimodal/multimodal_contextual_retrieval_rag.ipynb)，[4](https://github.com/lesteroliver911/contextual-doc-retrieval-opneai-reranker?tab=readme-ov-file)。

**该实现代码可在 GitHub 上找到**[GitHub](https://github.com/umairalipathan1980/Multimodal-contextual-RAG.git)。

本文实现 CMRAG 所使用的整体方法如下所示：

![解析的节点在保存到向量数据库之前被分配上下文。上下文检索涉及结合嵌入（语义搜索）和 TF-IDF 向量（最佳匹配搜索），然后通过重新排名模型进行重新排序，并由 LLM 生成最终响应。（图片由作者提供）](img/3e9460280ef0d282e6ccc20021cca962.png)

在保存到向量数据库之前，解析的节点被分配上下文。上下文检索涉及结合嵌入（语义搜索）和 TF-IDF 向量（最佳匹配搜索），然后通过重排模型进行重新排序，并由 LLM 生成最终响应。（图片由作者提供）

让我们深入了解 CMRAG 的逐步实现。

### 多模态解析

运行本文讨论的代码需要安装以下库。

```py
!pip install llama-index ipython cohere rank-bm25 pydantic nest-asyncio python-dotenv openai llama-parse
```

运行整个代码需要导入的所有库都在[GitHub 笔记本](https://github.com/umairalipathan1980/Multimodal-contextual-RAG.git)中提及。对于这篇文章，我使用了芬兰的[移民关键数据](https://emn.fi/wp-content/uploads/EMN_maahanmuuton-tunnusluvut_2023-EN-1.pdf)（根据 CC By 4.0 许可，允许重用），其中包含多个图表、图像和文本数据。

*LlamaParse* 提供使用供应商的多模态模型（例如 *gpt-4o*）进行[多模态解析](https://docs.cloud.llamaindex.ai/llamaparse/features/multimodal)的功能，以处理文档提取。

```py
parser = LlamaParse(
  use_vendor_multimodal_model=True
  vendor_multimodal_model_name="openai-gpt-4o"
  vendor_multimodal_api_key=sk-proj-xxxxxx
)
```

在此模式下，文档每一页都截取了屏幕截图，然后根据提取 Markdown 的指示发送到多模态模型。每页的 Markdown 结果被汇总为最终输出。

近期推出的*[LlamaParse Premium 模式](https://www.llamaindex.ai/blog/introducing-llamaparse-premium)*提供了高级的多模态文档解析，将文本、表格和图像提取到结构良好的 Markdown 中，同时显著减少了缺失内容和幻觉。可以通过在*[Llama Cloud](https://cloud.llamaindex.ai/)*平台创建免费账户并获得 API 密钥来使用它。免费计划每天提供解析 1,000 页。

LlamaParse 的高级模式使用方法如下：

```py
from llama_parse import LlamaParse
import os

# Function to read all files from a specified directory
def read_docs(data_dir) -> List[str]:
    files = []
    for f in os.listdir(data_dir):
        fname = os.path.join(data_dir, f)
        if os.path.isfile(fname):
            files.append(fname)
    return files

parser = LlamaParse(
    result_type="markdown",
    premium_mode=True,
    api_key=os.getenv("LLAMA_CLOUD_API_KEY")
)

files = read_docs(data_dir = DATA_DIR) 
```

我们从指定的目录中读取文档，使用解析器的 `_get_json*result*()` 方法解析文档，并使用解析器的 `_get*images*()` 方法获取图像字典。随后，节点被提取并发送到 LLM，使用 `_retrieve*nodes*()` 方法根据整体文档分配上下文。包括获取图像字典在内的该文档（60 页）的解析过程耗时 5 分钟 34 秒（一次性过程）。

```py
print("Parsing...")
json_results = parser.get_json_result(files)
print("Getting image dictionaries...")
images = parser.get_images(json_results, download_path=image_dir)
print("Retrieving nodes...")
```

![报告的第四页（来源：移民关键数据）](img/ce85989fee3e709b394f640a4af0c6ad.png)

报告的第四页（来源：[移民关键数据](https://emn.fi/wp-content/uploads/EMN_maahanmuuton-tunnusluvut_2023-EN-1.pdf)）

```py
json_results[0]["pages"][3] 
```

![报告中由 JSON 结果的第一个节点表示的第四页（图片由作者提供）](img/a5a4099c317afd4ace7641b07319209c.png)

报告中的第四页由 JSON 结果的第一个节点表示（图片由作者提供）

### 上下文检索

通过 _retrieve*nodes*()函数从解析的 _josn*results.*中提取单个节点及其相关图像（屏幕截图）。每个节点都发送到**assign*context*()函数，以及所有节点（以下代码中的*doc*变量）。**assign*context*()函数使用提示模板 _CONTEXT_PROMPT*TMPL*（从[此来源](https://github.com/lesteroliver911/contextual-doc-retrieval-opneai-reranker?tab=readme-ov-file)采用并修改）为每个节点添加简洁的上下文。这样，我们将元数据、Markdown 文本、上下文和原始文本整合到节点中。

以下代码显示了 _retrieve*nodes*()函数的实现。两个辅助函数 __get_sorted_image*files*()和 _get_img_page*number*()分别按页面和图像的页面编号获取排序后的图像文件。整体目标是不要仅仅依赖于原始文本，像简单的 RAGs 那样生成最终答案，而是要考虑元数据、Markdown 文本、上下文、原始文本以及检索到的节点的整个图像（节点元数据中的图像链接）来生成最终响应。

```py
# Function to get page number of images using regex on file names
def get_img_page_number(file_name):
    match = re.search(r"-page-(d+).jpg$", str(file_name))
    if match:
        return int(match.group(1))
    return 0

# Function to get image files sorted by page
def _get_sorted_image_files(image_dir):
    raw_files = [f for f in list(Path(image_dir).iterdir()) if f.is_file()]
    sorted_files = sorted(raw_files, key=get_img_page_number)
    return sorted_files

# Context prompt template for contextual chunking
CONTEXT_PROMPT_TMPL = """
You are an AI assistant specializing in document analysis. Your task is to provide brief, relevant context for a chunk of text from the given document.
Here is the document:
<document>
{document}
</document>

Here is the chunk we want to situate within the whole document:
<chunk>
{chunk}
</chunk>

Provide a concise context (2-3 sentences) for this chunk, considering the following guidelines:
1\. Identify the main topic or concept discussed in the chunk.
2\. Mention any relevant information or comparisons from the broader document context.
3\. If applicable, note how this information relates to the overall theme or purpose of the document.
4\. Include any key figures, dates, or percentages that provide important context.
5\. Do not use phrases like "This chunk discusses" or "This section provides". Instead, directly state the context.

Please give a short succinct context to situate this chunk within the overall document to improve search retrieval of the chunk. 
Answer only with the succinct context and nothing else.

Context:
"""

CONTEXT_PROMPT = PromptTemplate(CONTEXT_PROMPT_TMPL)

# Function to generate context for each chunk
def _assign_context(document: str, chunk: str, llm) -> str:
    prompt = CONTEXT_PROMPT.format(document=document, chunk=chunk)
    response = llm.complete(prompt)
    context = response.text.strip()
    return context

# Function to create text nodes with context
def retrieve_nodes(json_results, image_dir, llm) -> List[TextNode]:
    nodes = []
    for result in json_results:
        json_dicts = result["pages"]
        document_name = result["file_path"].split('/')[-1]
        docs = [doc["md"] for doc in json_dicts]  # Extract text
        image_files = _get_sorted_image_files(image_dir)  # Extract images
        # Join all docs to create the full document text
        document_text = "nn".join(docs)
        for idx, doc in enumerate(docs):
            # Generate context for each chunk (page)
            context = _assign_context(document_text, doc, llm)
            # Combine context with the original chunk
            contextualized_content = f"{context}nn{doc}"
            # Create the text node with the contextualized content
            chunk_metadata = {"page_num": idx + 1}
            chunk_metadata["image_path"] = str(image_files[idx])
            chunk_metadata["parsed_text_markdown"] = docs[idx]

            node = TextNode(
                text=contextualized_content,
                metadata=chunk_metadata,
            )
            nodes.append(node)
    return nodes
# Get text nodes
text_node_with_context = retrieve_nodes(json_results, image_dir, llm)First page of the report (image by author)First page of the report (image by author)
```

这里是报告第一页对应节点的描述。

![添加了上下文和元数据的节点（图片由作者提供）](img/b414977182ee9c3be9b77f87098f486f.png)

添加了上下文和元数据的节点（图片由作者提供）

### 使用 BM25 和重排增强上下文检索

所有带有元数据、原始文本、Markdown 文本和上下文信息的节点随后被索引到一个向量数据库中。为节点创建 BM25 索引并保存到 pickle 文件中以供查询推理。处理后的节点也保存起来以供后续使用（_text_node_with*context.pkl*）。

```py
 # Create the vector store index
    index = VectorStoreIndex(text_node_with_context, embed_model=embed_model)
    index.storage_context.persist(persist_dir=output_dir)
    # Build BM25 index
    documents = [node.text for node in text_node_with_context]
    tokenized_documents = [doc.split() for doc in documents]
    bm25 = BM25Okapi(tokenized_documents)
    # Save bm25 and text_node_with_context
    with open(os.path.join(output_dir, 'tokenized_documents.pkl'), 'wb') as f:
        pickle.dump(tokenized_documents, f)
    with open(os.path.join(output_dir, 'text_node_with_context.pkl'), 'wb') as f:
        pickle.dump(text_node_with_context, f)
```

我们现在可以使用以下管道初始化查询引擎来提出查询。但在那之前，以下提示被设置为引导 LLM 的行为以生成最终响应。初始化一个多模态 LLM（*gpt-4o-mini*）来生成最终响应。此提示可以根据需要进行调整。

```py
# Define the QA prompt template
RAG_PROMPT = """
Below we give parsed text from documents in two different formats, as well as the image.

---------------------
{context_str}
---------------------
Given the context information and not prior knowledge, answer the query. Generate the answer by analyzing parsed markdown, raw text and the related
image. Especially, carefully analyze the images to look for the required information.
Format the answer in proper format as deems suitable (bulleted lists, sections/sub-sections, tables, etc.)
Give the page's number and the document name where you find the response based on the Context.

Query: {query_str}
Answer: """

PROMPT = PromptTemplate(RAG_PROMPT)

# Initialize the multimodal LLM
MM_LLM = OpenAIMultiModal(model="gpt-4o-mini", temperature=0.0, max_tokens=16000)
```

### 在查询引擎中整合整个管道

以下*QueryEngine*类实现了上述工作流程。BM25 搜索中的节点数量（_top_n*bm25*）和重排器重新排序的结果数量（_top*n*）可以根据需要调整。BM25 搜索和重排可以通过在 GitHub 代码中切换 _best_match*25*和 _re*ranking*变量来选择或取消选择。

这里是*QueryEngine*类实现的总体工作流程。

1.  找到查询嵌入

1.  使用基于向量的检索从向量数据库中检索节点

1.  使用 BM25 搜索检索节点（*如果选择*）

1.  结合来自 BM25 和基于向量的检索的节点。找到唯一的节点数量（移除重复项）

1.  应用重排以重新排序组合结果（*如果选择*）。在这里，我们使用 Cohere 的*rerank-english-v2.0*重排器模型。您可以在[Cohere 网站](https://dashboard.cohere.com/api-keys)上创建账户以获取试用 API 密钥。

1.  从与节点关联的图像创建图像节点

1.  从解析的 Markdown 文本创建上下文字符串

1.  将节点图像发送到多模态 LLM 进行解释。

1.  通过将文本节点、图像节点描述和元数据发送到 LLM 生成最终响应。

```py
# DeFfine the QueryEngine integrating all methods
class QueryEngine(CustomQueryEngine):
    # Public fields
    qa_prompt: PromptTemplate
    multi_modal_llm: OpenAIMultiModal
    node_postprocessors: Optional[List[BaseNodePostprocessor]] = None

    # Private attributes using PrivateAttr
    _bm25: BM25Okapi = PrivateAttr()
    _llm: OpenAI = PrivateAttr()
    _text_node_with_context: List[TextNode] = PrivateAttr()
    _vector_index: VectorStoreIndex = PrivateAttr()

    def __init__(
        self,
        qa_prompt: PromptTemplate,
        bm25: BM25Okapi,
        multi_modal_llm: OpenAIMultiModal,
        vector_index: VectorStoreIndex,
        node_postprocessors: Optional[List[BaseNodePostprocessor]] = None,
        llm: OpenAI = None,
        text_node_with_context: List[TextNode] = None,
    ):
        super().__init__(
            qa_prompt=qa_prompt,
            retriever=None,
            multi_modal_llm=multi_modal_llm,
            node_postprocessors=node_postprocessors
        )
        self._bm25 = bm25
        self._llm = llm
        self._text_node_with_context = text_node_with_context
        self._vector_index = vector_index

    def custom_query(self, query_str: str):
        # Prepare the query bundle
        query_bundle = QueryBundle(query_str)

        bm25_nodes = []
        if best_match_25 == 1:  # if BM25 search is selected
            # Retrieve nodes using BM25
            query_tokens = query_str.split()
            bm25_scores = self._bm25.get_scores(query_tokens)
            top_n_bm25 = 5  # Adjust the number of top nodes to retrieve
            # Get indices of top BM25 scores
            top_indices_bm25 = bm25_scores.argsort()[-top_n_bm25:][::-1]
            bm25_nodes = [self._text_node_with_context[i] for i in top_indices_bm25]
            logging.info(f"BM25 nodes retrieved: {len(bm25_nodes)}")
        else:
            logging.info("BM25 not selected.")

        # Retrieve nodes using vector-based retrieval from the vector store
        vector_retriever = self._vector_index.as_query_engine().retriever
        vector_nodes_with_scores = vector_retriever.retrieve(query_bundle)
        # Specify the number of top vectors you want
        top_n_vectors = 5  # Adjust this value as needed
        # Get only the top 'n' nodes
        top_vector_nodes_with_scores = vector_nodes_with_scores[:top_n_vectors]
        vector_nodes = [node.node for node in top_vector_nodes_with_scores]
        logging.info(f"Vector nodes retrieved: {len(vector_nodes)}")

        # Combine nodes and remove duplicates
        all_nodes = vector_nodes + bm25_nodes
        unique_nodes_dict = {node.node_id: node for node in all_nodes}
        unique_nodes = list(unique_nodes_dict.values())
        logging.info(f"Unique nodes after deduplication: {len(unique_nodes)}")

        nodes = unique_nodes

        if re_ranking == 1:  # if re-ranking is selected
            # Apply Cohere Re-ranking to rerank the combined results
            documents = [node.get_content() for node in nodes]
            max_retries = 3
            for attempt in range(max_retries):
                try:
                    reranked = cohere_client.rerank(
                        model="rerank-english-v2.0",
                        query=query_str,
                        documents=documents,
                        top_n=3  # top-3 re-ranked nodes
                    )
                    break
                except CohereError as e:
                    if attempt < max_retries - 1:
                        logging.warning(f"Error occurred: {str(e)}. Waiting for 60 seconds before retry {attempt + 1}/{max_retries}")
                        time.sleep(60)  # Wait before retrying
                    else:
                        logging.error("Error occurred. Max retries reached. Proceeding without re-ranking.")
                        reranked = None
                        break

            if reranked:
                reranked_indices = [result.index for result in reranked.results]
                nodes = [nodes[i] for i in reranked_indices]
            else:
                nodes = nodes[:3]  # Fallback to top 3 nodes
            logging.info(f"Nodes after re-ranking: {len(nodes)}")
        else:
            logging.info("Re-ranking not selected.")

        # Limit and filter node content for context string
        max_context_length = 16000  # Adjust as required
        current_length = 0
        filtered_nodes = []

        # Initialize tokenizer
        from transformers import GPT2TokenizerFast
        tokenizer = GPT2TokenizerFast.from_pretrained("gpt2")

        for node in nodes:
            content = node.get_content(metadata_mode=MetadataMode.LLM).strip()
            node_length = len(tokenizer.encode(content))
            logging.info(f"Node ID: {node.node_id}, Content Length (tokens): {node_length}")
            if not content:
                logging.warning(f"Node ID: {node.node_id} has empty content. Skipping.")
                continue
            if current_length + node_length <= max_context_length:
                filtered_nodes.append(node)
                current_length += node_length
            else:
                logging.info(f"Reached max context length with Node ID: {node.node_id}")
                break
        logging.info(f"Filtered nodes for context: {len(filtered_nodes)}")

        # Create context string
        ctx_str = "nn".join(
            [n.get_content(metadata_mode=MetadataMode.LLM).strip() for n in filtered_nodes]
        )

        # Create image nodes from the images associated with the nodes
        image_nodes = []
        for n in filtered_nodes:
            if "image_path" in n.metadata:
                image_nodes.append(
                    NodeWithScore(node=ImageNode(image_path=n.metadata["image_path"]))
                )
            else:
                logging.warning(f"Node ID: {n.node_id} lacks 'image_path' metadata.")
        logging.info(f"Image nodes created: {len(image_nodes)}")

        # Prepare prompt for the LLM
        fmt_prompt = self.qa_prompt.format(context_str=ctx_str, query_str=query_str)

        # Use the multimodal LLM to interpret images and generate a response
        llm_response = self.multi_modal_llm.complete(
            prompt=fmt_prompt,
            image_documents=[image_node.node for image_node in image_nodes],
            max_tokens=16000
        )

        logging.info(f"LLM response generated.")

        # Return the final response
        return Response(
            response=str(llm_response),
            source_nodes=filtered_nodes,
            metadata={
                "text_node_with_context": self._text_node_with_context,
                "image_nodes": image_nodes,
            },
        )

# Initialize the query engine with BM25, Cohere Re-ranking, and Query Expansion
query_engine = QueryEngine(
    qa_prompt=PROMPT,
    bm25=bm25,
    multi_modal_llm=MM_LLM,
    vector_index=index,
    node_postprocessors=[],
    llm=llm,
    text_node_with_context=text_node_with_context
)
print("All done")
```

使用 OpenAI 模型，尤其是 *gpt-4o-mini* 的一个优点是上下文分配和查询推理运行的成本低得多，上下文分配时间也小得多。尽管 OpenAI 和 Anthropic 的基本层都很快达到 API 调用的最大速率限制，但 Anthropic 基本层的重试时间变化很大，可能会太长。使用 *claude-3–5-sonnet-20240620* 对本文件前 20 页的上下文分配过程，在提示缓存的情况下大约需要 170 秒，花费了 20 美分（输入 + 输出令牌）。而 *gpt-4o-mini* 相比 Claude 3.5 Sonnet，输入令牌便宜了大约 20 倍，输出令牌便宜了大约 25 倍。[OpenAI 声称实现了提示缓存](https://platform.openai.com/docs/guides/prompt-caching#:~:text=Caching%20is%20available%20for%20prompts,depending%20on%20the%20prompt's%20length.)，这对于重复内容是自动适用于所有 API 调用的。

相比之下，整个文档（60 页）中节点的上下文分配通过 *gpt-4o-mini* 完成，大约需要 193 秒，且没有重试请求。

在实现 *QueryEngine* 类之后，我们可以按照以下方式运行查询推理：

```py
original_query = """What are the top countries to whose citizens the Finnish Immigration Service issued the highest number of first residence permits in 2023?
Which of these countries received the highest number of first residence permits?"""
response = query_engine.query(original_query)
display(Markdown(str(response)))
```

这是此查询的 Markdown 响应。

![查询响应（作者提供的图像）](img/d2723f73c7026588c8627f257ecedcbd.png)

查询响应（作者提供的图像）

查询响应中引用的页面如下。

![上述查询中引用的页面之一（第 9 页）。提取的信息显示在红色矩形中（来源：[移民关键数据](https://emn.fi/wp-content/uploads/EMN_maahanmuuton-tunnusluvut_2023-EN-1.pdf))](../Images/3a0d1355e57cdcfb1b69535a6b613de4.png)

上述查询中引用的页面之一（第 9 页）。提取的信息显示在红色矩形中（来源：[移民关键数据](https://emn.fi/wp-content/uploads/EMN_maahanmuuton-tunnusluvut_2023-EN-1.pdf))

现在让我们比较基于 gpt-4o-mini 的 RAG（LlamaParse 付费模式 + 上下文检索 + BM25 + 重新排序）与基于 Claude 的 RAG（LlamaParse 付费模式 + 上下文检索）的性能。我还实现了一个简单的基线 RAG，可以在 GitHub 的笔记本中找到。以下是三个要比较的 RAG。

1.  在 LlamaIndex 中使用 *SentenceSplitter* 将文档分割成块（_chunk*size* = 800，_chunk*overlap*= 400），创建向量索引和向量检索的简单 RAG。

1.  CMRAG (*claude-3–5-sonnet-20240620*, *voyage-3*) – LlamaParse 付费模式 + 上下文检索

1.  CMRAG (*gpt-4o-mini, text-embedding-3-small*) – LlamaParse 付费模式 + 上下文检索 + BM25 + 重新排序

为了简化，我们分别将这些 RAG 称为 RAG0、RAG1 和 RAG2。以下是报告中的三页，我从每页中向每个 RAG 提出了三个问题（每页一个问题）。红色矩形突出显示的区域显示了真实情况或正确答案应该来自的地方。

![文档的第 4 页（来源：移民关键数据）](img/e3873bcded6d45de184b8b0261bac8b2.png)

文档的第 4 页（来源：[移民关键数据](https://emn.fi/wp-content/uploads/EMN_maahanmuuton-tunnusluvut_2023-EN-1.pdf)）

![文档的第 12 页（来源：移民关键数据）](img/5015a0ac979fec8b501808217cd2987e.png)

文档的第 12 页（来源：[移民关键数据](https://emn.fi/wp-content/uploads/EMN_maahanmuuton-tunnusluvut_2023-EN-1.pdf)）

![文档的第 20 页（来源：移民关键数据）](img/5d8d25ace51fe1e80eddfe4249ad53f3.png)

文档的第 20 页（来源：[移民关键数据](https://emn.fi/wp-content/uploads/EMN_maahanmuuton-tunnusluvut_2023-EN-1.pdf)）

这里是针对每个问题的三个 RAG 的响应。

![基本 RAG、基于 Claude 的 CMRAG 和基于 gpt-4o-mini 的 CMRAG 的比较（作者图片）](img/b863c5f51561b904df3c807b764f34cf.png)

基本 RAG、基于 Claude 的 CMRAG 和基于 gpt-4o-mini 的 CMRAG 的比较（作者图片）

可以看出，RAG2 的表现非常出色。对于第一个问题，RAG0 提供了一个错误的答案，因为这个问题是从图像中提出的。RAG1 和 RAG2 都为这个问题提供了正确的答案。对于其他两个问题，RAG0 无法提供任何答案。而 RAG1 和 RAG2 都为这些问题提供了正确的答案。

总体而言，由于集成了 BM25、重新排序和更好的提示，RAG2 的性能在很多情况下与 RAG1 相当，甚至更好。它为上下文多模态 RAG 提供了一个成本效益高的解决方案。在这个管道中可能的一个集成是假设性文档嵌入（*hyde*）或查询扩展。同样，开源嵌入模型（如*all-MiniLM-L6-v2*）和/或轻量级 LLM（如*gemma2*或*phi-3-small*）也可以探索，以使其更具成本效益。

* * *

*如果您喜欢这篇文章，请为文章鼓掌，并在 Medium 和/或[LinkedIn](http://www.linkedin.com/in/uakhan80)上关注我* 

* * *

### GitHub

对于完整的代码参考，请查看我的仓库：

> [**GitHub – umairalipathan1980/Multimodal-contextual-RAG: 多模态上下文 RAG**](https://github.com/umairalipathan1980/Multimodal-contextual-RAG.git)
