# 实现 Anthropic 的上下文检索以获得强大的 RAG 性能

> 原文：[`towardsdatascience.com/implementing-anthropics-contextual-retrieval-for-powerful-rag-performance-b85173a65b83`](https://towardsdatascience.com/implementing-anthropics-contextual-retrieval-for-powerful-rag-performance-b85173a65b83)

[检索增强生成 (RAG)](https://wiki.example.org/retrieval_augmented_generation) 是一种强大的技术，它利用大型语言模型 (LLMs) 和向量数据库来创建更准确的用户查询响应。RAG 允许 LLMs 在响应用户查询时利用大型知识库，从而提高响应的质量。然而，RAG 也有一些缺点。一个缺点是 RAG 在检索用于响应用户查询的上下文时使用向量相似度。向量相似度并不总是一致的，例如，它可能难以处理独特的用户关键词。此外，RAG 还面临挑战，因为文本被分割成更小的块，这阻碍了 LLM 在响应查询时利用文档的完整上下文。[Anthropic 的文章](https://www.anthropic.com/news/contextual-retrieval)关于上下文检索试图通过使用 BM25 索引和向块添加上下文来解决这两个问题。

![在本篇文章中学习如何实现 Anthropic 的上下文检索 RAG。图片由 ChatGPT 提供。](img/540f2b1ec27f9903ea1187be6fb80d09.png)

在本篇文章中学习如何实现 Anthropic 的上下文检索 RAG。图片由 ChatGPT 提供。

## 动机

我写这篇文章的动机有两个。首先，我想测试机器学习中最新的模型和技术。对于任何 ML 工程师和数据科学家来说，跟上机器学习中的最新趋势对于最有效地解决他们每天遇到的现实世界问题至关重要。其次，我喜欢研究 RAG 系统，上下文检索是一个有趣的想法，可以提高我的 RAG 系统的性能。我计划在我目前正在工作的一个问题（以下章节中解释）上实现上下文检索，以看看上下文检索如何提高 LLM 响应用户查询的能力。Anthropic 也是一个领先的 AI 公司，因此我发现他们的文章特别有趣。这篇文章的主要内容灵感来自 [Anthropic 的上下文检索文章](https://www.anthropic.com/news/contextual-retrieval)。

如果你想了解更多关于基本 RAG 的信息，你可以阅读我关于这个主题的文章，链接如下：

> [**如何构建 RAG 系统以获得对数据的强大访问权限**](https://towardsdatascience.com/how-to-make-a-rag-system-to-gain-powerful-access-to-your-data-caf4bb9186ea)

## 目录

· 动机 · 我将应用上下文检索解决的问题 · 前置条件 · [带有上下文的块创建](#b36a) ∘ 实用性 ∘ 创建块 ∘ 上传到 Pinecone · BM25 索引 · 结合 BM25 和基于向量的块检索 · 结论

## 我将应用上下文检索解决的问题

我目前正在开发一个应用程序，允许用户搜索以前的法院判决或裁决。例如，这是一个最高法院的判决。在挪威的当前情况下，这些判决对公众来说并不容易获取。您主要有两个选择：支付昂贵的服务以允许在法院裁决和判决中进行搜索。在这里，您可以使用 [Lovdata.no](https://lovdata.no/)（单个用户每年费用为 12500 NOK/1169 USD！），或者 [Rettsdata.no](https://rettsdata.no/)，该网站没有公开列出其价格。一个免费的选择是 [Rettspraksis.no](https://rettspraksis.no/wiki/Forside)，本质上是一个关于挪威法院裁决的 Wiki。不幸的是，这里您只能进行直接搜索，并且有成千上万的裁决，这使得找到相关文献变得困难。因此，我的目标是创建一个更便宜的替代方案，使用户能够轻松地搜索和发现挪威的相关法院裁决。我之前已经获得了这些裁决的文本。在本文中，我旨在使用带有上下文检索的 RAG 系统使这些文本的内容易于获取。

## 前置条件

+   基础 Python 知识

+   访问 OpenAI API 密钥（您将使用 GPT-4o-mini，这是一个相对便宜的替代品）

+   Pinecone 账户（您可以使用他们的免费层）

![这是您将在本文中开发的流程。该流程展示了如何从语料库中创建块，并在用户查询时检索这些块。然后，从 BM25 和向量数据库中检索到的 Top K 块被组合起来，为 GPT 提供上下文以响应用户查询。图片由作者提供。](img/7574e57b486ba8116de6916a31a400ab.png)

这就是您将在本文中开发的流程。该流程展示了如何从语料库中创建块，并在用户查询时检索这些块。然后，从 BM25 和向量数据库中检索到的 Top K 块被组合起来，为 GPT 提供上下文以响应用户查询。图片由作者提供。

## 带有上下文的块创建

我在一个名为 _extracted_info_pages*filtered* 的文件夹中存储了 449 个文本文件，这些文本文件是我将通过上下文检索提供的。您可以在 [这个 Google Drive 文件夹](https://drive.google.com/drive/folders/1jt_Fq2k7J9L3rxGOTgXP4liT5AUvnmW-?usp=sharing) 中找到我使用的文本。我还有更多文件可用，但为了这篇文章，我正在使用它们的子集。这些数据是从 [Norges Høyesterett](https://www.domstol.no/no/hoyesterett/avgjorelser/) 提取的，并且在挪威由于是 [公共利益的文件](https://www.kopinor.no/opphavsrett/opphavsrett-p-123#:~:text=Av%20hensyn%20til%20allmennhetens%20behov,vern%20(%C3%A5ndsverklovens%20%C2%A7%2014) 而免于版权法（这意味着它可以用于商业用途）。

### 实用工具

我将从一些重要的实用文件开始。一般来说，使用这样的文件可以使你的代码更加模块化，更容易处理，所以我强烈建议在编写自己的代码时创建类似的文件。

我创建了一个 *constants.py* 文件来存储所有全局常量：

```py
CHUNK_SIZE = 500
CHUNK_OVERLAP = 100
TEXT_EMBEDDING_MODEL = "text-embedding-3-small"
GPT_MODEL = "gpt-4o-mini"

INPUT_TOKEN_PRICE = 0.15/1e6
OUTPUT_TOKEN_PRICE = 0.6/1e6 
```

我然后创建了两个实用文件，一个用于处理 OpenAI，名为 _openai*utility.py:*。

```py
 import os
import tiktoken
import streamlit as st
from openai import OpenAI
from langchain_openai import ChatOpenAI
from openai import OpenAI
from constants import INPUT_TOKEN_PRICE, OUTPUT_TOKEN_PRICE
from constants import TEXT_EMBEDDING_MODEL, GPT_MODEL

OPENAI_API_KEY = st.secrets["OPENAI_API_KEY"]
openai_client = OpenAI(api_key=OPENAI_API_KEY)

def count_tokens(text):
    encoding = tiktoken.encoding_for_model(TEXT_EMBEDDING_MODEL)
    tokens = encoding.encode(text)
    return len(tokens)

def get_embedding(text, model=TEXT_EMBEDDING_MODEL):
 return openai_client.embeddings.create(input = [text], model=model).data[0].embedding

def prompt_gpt(prompt):
    messages = [{"role": "user", "content": prompt}]
    response = openai_client.chat.completions.create(
        model=GPT_MODEL,  # Ensure correct model name is used
        messages=messages,
        temperature=0,
    )
    content = response.choices[0].message.content
    prompt_tokens = response.usage.prompt_tokens  # Input tokens (in)
    completion_tokens = response.usage.completion_tokens  # Output tokens (out)
    price = calculate_prompt_cost(prompt_tokens, completion_tokens)
    return content, price

def calculate_prompt_cost(input_tokens, output_tokens):
    return INPUT_TOKEN_PRICE * input_tokens + OUTPUT_TOKEN_PRICE * output_tokens
```

这只是一个发送 GPT 提示、创建嵌入等的标准代码。一般来说，我建议有一个这样的文件来轻松地与 OpenAI API 一起工作。请记住，将 _OPENAI_API*KEY* 常量更改为您自己的 API 密钥。

我还创建了一个名为 _vector_database*utility.py:* 的实用文件来处理向量数据库。

```py
from constants import CHUNK_OVERLAP, CHUNK_SIZE, TEXT_EMBEDDING_MODEL

import os
from utility.openai_utility import count_tokens
import tiktoken
import json

tokenizer = tiktoken.get_encoding("cl100k_base")

def split_text_into_chunks_with_overlap(text):
    tokens = tokenizer.encode(text)  # Tokenize the input text
    chunks = []
    # Loop through the tokens, creating chunks with overlap
    for i in range(0, len(tokens), CHUNK_SIZE - CHUNK_OVERLAP):
        chunk_tokens = tokens[i:i + CHUNK_SIZE]  # Include overlap by adjusting start point
        chunk_text = tokenizer.decode(chunk_tokens)
        chunks.append(chunk_text)
    return chunks

def load_all_chunks_from_folder(folder_path):
    chunks = []
    for chunk_filename in os.listdir(folder_path):
        with open(os.path.join(folder_path, chunk_filename), "r") as f:
            data = json.load(f)
            chunks.append(data)
    return chunks 
```

### 创建块

从这里开始，我在笔记本中创建块并将其上传到 Pinecone。首先，导入所需的包：

```py
import os
from jinja2 import Environment, FileSystemLoader
from tqdm.auto import tqdm
from utility.vector_database_utility import split_text_into_chunks_with_overlap
from utility.openai_utility import prompt_gpt, get_embedding
import json
import streamlit as st
```

注意，我正在使用 Streamlit 来存储我的机密信息，因为我可能会稍后将其发布为一个 Streamlit 应用程序。

然后我定义了存储和保存信息的超参数。

```py
DOCUMENT_FILEPATHS = r"Datahoyesteretts_dommerfilteredextracted_info_pages_filtered"
CHUNKS_SAVE_PATH = r"Datahoyesteretts_dommerfilteredchunks"
DOCUMENT_TYPE = "hoyesterettsdommer"
```

+   _**DOCUMENT_FILEPATHS**_ 应该是您从 Google Drive 下载的文档的路径（或您自己的文档）。

+   _**CHUNKS_SAVE_PATH**_ 是您想要存储块的位置。

+   _**DOCUMENT_TYPE**_ 用于在数据库和桶中进行过滤。

然后我设置了一个 [Jinja2](https://jinja.palletsprojects.com/en/3.1.x/) 环境。Jinja2 是一个用于处理提示的包，我在这个项目的工作中对其进行了测试。Jinja2 的主要优势是它允许你将提示存储在单独的文件中，并包含逻辑。例如，你可以在提示中包含 if 语句，比如是否包含提示的某些部分。这在处理更复杂的提示工程时非常有用。

```py
# Set up Jinja2 environment
file_loader = FileSystemLoader('./templates')
env = Environment(loader=file_loader)

def get_add_context_prompt(chunk_text, document_text):
 template = env.get_template('create_context_prompt.j2')
 data = {
  'WHOLE_DOCUMENT': document_text,  # Leave blank for default or provide a name
  'CHUNK_CONTENT': chunk_text  # You can set any score here
 }
 output = template.render(data)
 return output
```

我的 Jinja2 模板（存储提示的文件），存储在一个名为 *templates* 的文件夹中，并保存为名为 _create_context*prompt.j2* 的文件。文件看起来像这样：

```py
<document> 
{{WHOLE_DOCUMENT}} 
</document> 
Here is the chunk we want to situate within the whole document 
<chunk> 
{{CHUNK_CONTENT}} 
</chunk> 
Please give a short succinct context to situate this chunk within the overall document for the purposes of improving search retrieval of the chunk. Answer only with the succinct context and nothing else.
```

在这个例子中，我在提示中使用了两个变量（WHOLE_DOCUMENT 和 CHUNK_CONTENT），这些变量将在创建发送给 GPT 的每个提示时被替换。上面定义的函数 _get_add_context*prompt* 替换了这些变量。

然后我使用以下命令创建了一个用于保存块的文件夹：

```py
os.makedirs(CHUNKS_SAVE_PATH, exist_ok=True)
```

以下代码用于创建和存储块：

```py
document_filenames = os.listdir(DOCUMENT_FILEPATHS)
for filename in tqdm(document_filenames):
 with open(f"{DOCUMENT_FILEPATHS}/{filename}", "r", encoding="utf-8") as f:
  document_text = f.read()
 # now split text into chunks
 print(f"Current tot price: ", tot_price)
 chunks = split_text_into_chunks_with_overlap(document_text)
 for idx, chunk in enumerate(chunks):
  # store the chunk
  chunk_save_filename = f"{filename.split(".")[0]}_{idx}.json"
  chunk_save_path = f"{CHUNKS_SAVE_PATH}/{chunk_save_filename}"

  if os.path.exists(chunk_save_path):
   continue

  prompt = get_add_context_prompt(chunk, document_text)
  context, price = prompt_gpt(prompt)
  tot_price += price

  chunk_info = {
   "id" : f"{filename}_{int(idx)}",
   "chunk_text" : context + "nn" + chunk,
   "chunk_idx" : idx,
   "filename" : filename,
   "document_type": DOCUMENT_TYPE
  }

  with open(chunk_save_path, "w", encoding="utf-8") as f:
   json.dump(chunk_info, f, indent=4)
```

代码读取你从 Google Drive 下载的文本文件。它将文本分割成块，块的大小和重叠由 constants.py 文件中的常量决定。然后我检查块是否存在（如果存在，则转到下一个块），并提示 GPT-4o-mini 为我添加上下文。然后我将添加了上下文的块以及块索引和文件名作为元数据存储。

接下来，我取我们创建的块（带有上下文），为块文本创建嵌入，并将其存储在以下文件中：

```py
# go through each chunk, create an embedding for it, and save it the same folder

for chunk_filename in os.listdir(CHUNKS_SAVE_PATH):
 # load chunk
 with open(f"{CHUNKS_SAVE_PATH}/{chunk_filename}", "r", encoding="utf-8") as f:
  chunk_info = json.load(f)
  chunk_text = chunk_info["chunk_text"]
  chunk_text_embedding = get_embedding(chunk_text)
  chunk_info["chunk_embedding"] = chunk_text_embedding
 # save chunk
 with open(f"{CHUNKS_SAVE_PATH}/{chunk_filename}", "w", encoding="utf-8") as f:
  json.dump(chunk_info, f, indent=4)
```

### 上传到 Pinecone

最后，我将块上传到 Pinecone，这是一个向量数据库，你可以从中检索给定提示的最相关块。

我首先导入 Pinecone 和我的 API 密钥。如果你没有 Pinecone 的 API 密钥，你可以访问[Pinecone 网站](https://www.pinecone.io/)并创建一个免费账户。Pinecone 的免费层非常好，所以我推荐使用它。

```py
from pinecone import Pinecone
from pinecone_utility import PineconeUtility

PINECONE_API_KEY = st.secrets["PINECONE_API_KEY"]
```

你可以在 Pinecone 网站上创建一个索引。我给我的索引命名为*lov-avgjorelser*（在英语中大致翻译为“法律裁决”）。

```py
pinecone = Pinecone(api_key=PINECONE_API_KEY)
index_name = "lov-avgjorelser"
index = pinecone.Index(index_name)
```

接下来，你可以将这些块上传到 Pinecone。通常，你不应该直接将文本上传到 Pinecone。相反，我建议将每个块的文本分别存储（例如，在 AWS 上的 S3 桶中）。然后，当你从 Pinecone 检索块时，你可以使用块标识符在 S3 桶中找到块文本。然而，我这里将简单地将在桶中存储文本。请注意，Pinecone 中元数据的最大大小为 40kb，因此你直接在 Pinecone 中存储的文本量是有限的。

```py
# pinecone expects list of objects with: [{"id": id, "values": embedding, "metadata", metadata}]

# upload to pinecone
for chunk_filename in os.listdir(CHUNKS_SAVE_PATH):
 # load chunk
 with open(f"{CHUNKS_SAVE_PATH}/{chunk_filename}", "r", encoding="utf-8") as f:
  chunk_info = json.load(f)
  chunk_filename = chunk_info["filename"]
  chunk_idx = chunk_info["chunk_idx"]
  chunk_text = chunk_info["chunk_text"]
  chunk_info["chunk_embedding"] = chunk_text_embedding
  document_type = chunk_info["document_type"]

  metadata = {
   "filename" : chunk_filename,
   "chunk_idx" : chunk_idx,
   "chunk_text" : chunk_text,
   "document_type" : document_type
  }

  data_with_metadata = [{
   "id" : chunk_filename,
   "values" : chunk_text_embedding,
   "metadata" : metadata
  }]
  index.upsert(vectors=data_with_metadata)
```

恭喜，你现在已经通过 Pinecone 使带有上下文的块可访问了！

## BM25 索引

BM25 是一种用于索引文档的较老技术，它可以帮助在给定查询的情况下在语料库中找到最相关的文档。你可以在[这里](https://pub.aimind.so/understanding-the-bm25-ranking-algorithm-19f6d45c6ce)了解更多关于 BM25 的信息。从[Anthropic 关于上下文检索的文章](https://www.anthropic.com/news/contextual-retrieval)中，你可以了解到他们实现 BM25 作为一个独立的块检索算法，然后将从 BM25 和向量相似度搜索中检索到的块结合起来。这意味着我们可以将 BM25 作为一个完全独立的检索步骤来实现，用于我们制作的块。

你可以使用以下命令安装 BM25 包：

```py
pip install rank_bm25
```

以下代码用于使用 BM25 进行查询

```py
from rank_bm25 import BM25Okapi
from nltk.tokenize import word_tokenize
import nltk
from utility.vector_database_utility import load_all_chunks_from_folder

# Download the NLTK tokenizer if you haven't
nltk.download('punkt')
nltk.download('punkt_tab')

CHUNK_PATH = r"Datahoyesteretts_dommerfilteredchunks"
chunks = load_all_chunks_from_folder(CHUNK_PATH)

corpus = [chunk["chunk_text"] for chunk in chunks]

# Tokenize each document in the corpus
tokenized_corpus = [word_tokenize(doc.lower()) for doc in corpus] # should store this somewhere for easy retrieval
bm25 = BM25Okapi(tokenized_corpus)

def retrieve_with_bm25(query: str, corpus: list[str], top_k: int = 2) -> list[str]:
 tokenized_query = word_tokenize(query.lower())
 doc_scores = bm25.get_top_n(tokenized_query, corpus, n=top_k)
 return doc_scores

if __name__ == "__main__":

 query = "fyllekjøring"
 response = retrieve_with_bm25(query, corpus, top_k=10)
```

此代码每次运行函数时都会创建标记化的语料库，但更好的解决方案是将标记化的语料库存储在某个地方以便于加载。运行此文件的结果是按相关性从高到低排序的多个文档的文本，只显示 top_k 结果。

我还想在这里添加一个关于语言的注释。文本嵌入通常是双语的，这意味着用户可以用一种语言提示，即使块嵌入在另一种语言中，也能找到相关的块。然而，对于 BM25 来说并非如此，因为 BM25 依赖于精确的词匹配。考虑到检索到的块中有一半来自 BM25，另一半来自向量数据库，这不应该是一个问题。

## 结合 BM25 和基于向量的块检索

你可以使用之前编写的代码执行使用上下文检索的完整 RAG 搜索。我创建了一个名为 RagAgent 的新类，我使用它来执行 RAG。

类的定义如下：

```py
import streamlit as st
from openai import OpenAI
from pinecone import Pinecone
from typing import Optional, List
from utility.openai_utility import prompt_gpt, get_embedding

# NOTE this is the file where you made the bm25 index
from bm25 import retrieve_with_bm25

PINECONE_API_KEY = st.secrets["PINECONE_API_KEY"]

pc = Pinecone(api_key=PINECONE_API_KEY)
openai_client = OpenAI()
pinecone = Pinecone(api_key=PINECONE_API_KEY)

class RagAgent:
 def __init__(self, index_name):
  # load pinecone index
  self.index = pinecone.Index(index_name)

 def query_pinecone(self, query, top_k=2, include_metadata: bool = True):
  query_embedding = get_embedding(query)
  query_response = self._query_pinecone_index(query_embedding, top_k=top_k, include_metadata=include_metadata)
  return self._extract_info(query_response)

 def _query_pinecone_index(self, 
  query_embedding: list, top_k: int = 2, include_metadata: bool = True
 ) -> dict[str, any]:
  query_response = self.index.query(
   vector=query_embedding, top_k=top_k, include_metadata=include_metadata, 
  )
  return query_response

 def _extract_info(self, response) -> Optional[dict]:
  """extract data from pinecone query response. Returns dict with id, text and chunk idx"""
  if response is None: return None
  res_list = []
  for resp in response["matches"]:
   _id = resp["id"]
   res_list.append(
    {
    "id": _id,
    "chunk_text": resp["metadata"]["chunk_text"],
    "chunk_idx": resp["metadata"]["chunk_idx"],
    })

  return res_list

 def _combine_chunks(self, chunks_bm25, chunks_vector_db, top_k=20):
  """given output from bm25 and vector database, combine them to only include unique chunks"""
  retrieved_chunks = []
  # assume lists are ordered from most relevant docs to least relevant
  for chunk1, chunk2 in zip(chunks_bm25, chunks_vector_db):
   if chunk1 not in retrieved_chunks:
    retrieved_chunks.append(chunk1)
    if len(retrieved_chunks) >= top_k:
     break
   if chunk2 not in retrieved_chunks:
    retrieved_chunks.append(chunk2)
    if len(retrieved_chunks) >= top_k:
     break
  return retrieved_chunks

 def run_bm25_rag(self, query, top_k=2):

  chunks_bm25 = retrieve_with_bm25(query, top_k)
  chunks_vector_db = self.query_pinecone(query, top_k)

  combined_chunks = self._combine_chunks(chunks_bm25, chunks_vector_db)

  context = "n".join([chunk["chunk_text"] for chunk in combined_chunks])
  full_prompt = f"Given the following emails {context} what is the answer to the question: {query}"
  response, _ = prompt_gpt(full_prompt)
  return response 
```

类的解释：

+   我首先包含相关的导入和参数

+   `_query*pinecone*` 和 `__query_pinecone*index*` 函数是基本的 Pinecone 函数，你可以在 [Pinecone 文档](https://docs.pinecone.io/home) 中了解更多信息。

+   `__extract*info*` 函数从每个块中提取信息到预期的格式。

+   `__combine*chunks*` 函数通过简单地从每个检索到的块列表中选择第一个向量，将 BM25 和向量数据库检索到的块结合起来，确保没有选择重复的块。

+   `_run_bm25*rag*` 函数运行带有 BM25 和添加了上下文的块的上下文 RAG，利用了文章中提到的不同函数。

然后，你可以使用以下代码运行上下文 RAG。确保更新 index_name 为你的 Pinecone 索引名称。

```py
from rag_agent import RagAgent
index_name = "lov-avgjorelser"
rag_agent = RagAgent(index_name)
query = "Hva er straffen for fyllekjøring?"
rag_agent.run_bm25_rag(query, top_k=20)
```

GPT 给出了以下响应：

```py
'Straffen for fyllekjøring varierer avhengig av alvorlighetsgraden av overtredelsen og om det foreligger gjentakelse. Generelt kan straffen for fyllekjøring i Norge være bøter, fengsel, eller tap av førerrett. nnFor første gangs overtredelse kan straffen være bøter og/eller fengsel i inntil 6 måneder. Ved gjentakelse eller alvorlige tilfeller, som høy promille eller ulykker, kan straffen bli betydelig strengere, med fengsel i flere år. I tillegg kan det ilegges tap av retten til å føre motorvogn for en periode, avhengig av alvorlighetsgraden av overtredelsen. nnDet er viktig å merke seg at straffene kan variere basert på omstendighetene rundt den spesifikke saken, inkludert om det er registrert tidligere overtredelser.'
```

我尚未对上下文检索与标准 RAG 进行定量评估，因为这需要大量时间，并且很难客观评估语言模型的表现。然而，在使用上下文检索模型一段时间后，我可以从定性角度说，我已经注意到模型响应的改进。首先，当利基关键词是用户查询的一部分时，上下文 RAG 更能有效地检索相关文档。这是由于 BM25 索引的结果。此外，我还注意到，LLM 更能有效地利用上下文中的信息。例如，在标准 RAG 中，模型有时会使用与上下文无关的块中的信息（这是有道理的，因为模型没有块的上下文）。这可能导致模型响应中的幻觉。然而，在上下文 RAG 中，由于模型被赋予了每个块的上下文，幻觉问题显著减少。

## 结论

在这篇文章中，我讨论了如何为您的 RAG 系统实现上下文检索以及 Anthropic 提出的思想。首先，我讨论了我正在解决的问题，即使挪威的法院判决更加易于获取。然后，我使用了不同法院判决的文本，将其分成块，并使用 GPT-4o-mini 为每个块添加上下文。接着，我为每个块创建了嵌入，并将它们存储在 Pinecone 中。此外，我还创建了一个 BM25 索引，它与向量相似性一起用于检索最相关的块。这些块随后被 GPT 用于回答用户的提示，并使用块中的上下文。从定性测试来看，上下文检索是标准 RAG 的改进，两者都能更好地检索相关文档，并能更准确地响应用户查询。
