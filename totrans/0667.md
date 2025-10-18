# 使用 Rerankers 提高 RAG 性能

> 原文：[`towardsdatascience.com/improving-rag-performance-using-rerankers-6adda61b966d`](https://towardsdatascience.com/improving-rag-performance-using-rerankers-6adda61b966d)

![由作者使用 Stable Diffusion XL 创建](img/d29b5eb0a75119c7afd627f7ef1724e4.png)

由作者使用 Stable Diffusion XL 创建

### 简介

RAG 是工程师在构建 LLM 应用时首先尝试的工具之一。它易于理解且易于使用。使用向量搜索的主要动机是收集足够的相关上下文，以便 LLM 的输出质量更高。

尽管向量搜索可以开箱即用表现得相当不错，但仍然有许多情况其结果并不准确。例如，使用向量嵌入时，`top k`的结果可能不包含所有相关信息。为了弥补这一点，可以将`top k`的值设置得更大。然而，这也带来了一系列新的问题。

![文档数量超过了 LLM 上下文窗口的大小](img/d22ca27694acc0df4132c9d5e8f6752e.png)

文档数量超过了 LLM 上下文窗口的大小

尽管 LLMs 支持更大的上下文窗口，但你可以容纳的信息量是有限的。`top k`值越高，将所有内容都放入上下文中的难度就越大。尽管嵌入是根据余弦相似度排序的，但这并不保证最相关的内容会在顶部。这部分的理由是向量搜索通常依赖于预先计算的嵌入，这些嵌入可能无法完全捕捉到查询特定的相关性。

这些限制突显了需要一种方法来进一步精炼和重新排序检索到的结果，使其根据特定查询的相关性进行排序。这正是更复杂的排名技术发挥作用的地方。

### Rerankers 的目的

为了解决向量搜索的限制，可以将 rerankers 作为额外的数据过滤器纳入你的 RAG 管道中。本质上，reranker 是一个交叉编码模型，旨在以高精度计算两段文本之间的相似度。rerankers 在具有排名特定损失函数的文本对上训练，这些损失函数直接优化排名性能。

Rerankers 输出一个**分数**，表示文本之间的相似度。这个分数是通过直接比较文本片段来计算的，因此它通常比计算向量之间的语义相似度更准确。rerankers 可以考虑到诸如语义意义、上下文以及向量嵌入可能遗漏的微妙含义等因素。

![Rerankers 计算两段文本之间的分数](img/b6f0a7092742d0b0c410b1c65594be8d.png)

Rerankers 计算两段文本之间的分数

> 如果 rerankers 如此出色，为什么一开始还要使用向量嵌入呢？

重排器虽然更准确，但比向量相似度计算慢得多。因此，重排器通常在计算了向量相似度之后作为第二次遍历使用。这种两阶段方法结合了向量搜索的速度和重排器的精度。以下是流程图：

![第一阶段是语义相似度，第二阶段是使用重排器](img/5bb057abf9666a5514b3c44a46dfbd87.png)

第一阶段是语义相似度，第二阶段是使用重排器

## 在实践中使用重排器

在本节中，我将展示如何在一些文档上使用开源重排器([BGE Reranker Large](https://huggingface.co/BAAI/bge-reranker-large))，在这种情况下，[奥德赛的篇章](https://www.gutenberg.org/cache/epub/13725/pg13725-images.html)。我们将执行以下步骤：

1.  从文档中提取文本并将其分解成多个片段

1.  为每个文本片段创建向量嵌入

1.  获取与输入查询相似的嵌入

1.  重排嵌入以获取最相关的内容

### **安装和导入 python 需求**

```py
pip install PyMuPDF
pip install pytesseract
pip install langchain
```

```py
import fitz
from PIL import Image
import pytesseract
from langchain.text_splitter import RecursiveCharacterTextSplitter
from transformers import AutoTokenizer, AutoModel
import torch
```

对于这个教程，我们将使用 pytesseract python 包对文本执行 OCR，然后使用 langchain 的文本分割器创建文本片段。

### 文档解析和分块

```py
def parse_document(document_path: str):
  texts = []
  text_splitter = RecursiveCharacterTextSplitter(chunk_size=400, chunk_overlap=40)

  pdf_document = fitz.open(document_path)
  page_numbers = list(range(1, 39))
  for page_number in page_numbers:
    page = pdf_document.load_page(page_number)
    pix = page.get_pixmap(dpi=300)
    img = Image.frombytes("RGB", [pix.width, pix.height], pix.samples)
    text = pytesseract.image_to_string(img)
    chunked_texts = text_splitter.split_text(text)
    texts.extend(chunked_texts)
  return texts
```

这里发生的情况：

+   我们创建了一个名为 `texts` 的空列表，它将保存我们的分块文本。我们还从 langchain 实例化了一个 `RecursiveCharacterTextSplitter`，以使分块更容易。

+   接下来，使用 fitz 我们可以打开任何 PDF 文件。

+   然后，我们逐页处理 PDF 页面。这里使用 pytesseract 从每个图像中提取文本。

+   最后，使用 Langchain 文本分割器将提取的文本分块。

### 设置嵌入模型

嵌入模型有助于快速找到与查询最相似的文本片段。开源嵌入模型，如[BGE large](https://huggingface.co/BAAI/bge-large-en-v1.5)可以提供很好的结果。

```py
def setup_embedding_model():
  tokenizer = AutoTokenizer.from_pretrained('BAAI/bge-large-en-v1.5')
  model = AutoModel.from_pretrained('BAAI/bge-large-en-v1.5')
  model.eval()
  model.to("cuda")
  return tokenizer, model

def create_embedding(texts, tokenizer, model):
  encoded_input = tokenizer(texts, padding=True, truncation=True, return_tensors='pt').to("cuda")
  with torch.no_grad():
    model_output = model(**encoded_input)
    sentence_embeddings = model_output[0][:, 0]
    sentence_embeddings = torch.nn.functional.normalize(sentence_embeddings, p=2, dim=1)
    return sentence_embeddings.tolist()
```

发生的情况：

+   `setup_embedding_model` 函数从 hugging face 下载 bge-large-en-v1.5 模型和分词器，并将其加载到 GPU 内存中。

+   `create_embedding` 函数接收一个文本列表作为输入，并通过模型传递它，输出一个向量嵌入列表。

### 仅使用嵌入进行输出测试

在我们实现重排器部分之前，让我们看看仅使用嵌入可以得到什么结果。这将作为基线，并允许我们比较重排器的结果。

```py
chunked_texts = parse_document("./odyssey_stories.pdf")
embedding_tokenizer, embedding_model = setup_embedding_model()
embeddings = create_embedding(chunked_texts, embedding_tokenizer, embedding_model)
```

```py
query = "Why was Odysseus stuck with Calypso?"
query_embedding = create_embedding([query], embedding_tokenizer, embedding_model)
```

```py
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity

similarity = cosine_similarity(query_embedding, embeddings)
similarity = similarity[0]

indexed_numbers = list(enumerate(similarity))
sorted_indexed_numbers = sorted(indexed_numbers, key=lambda x: x[1], reverse=True)
sorted_indices = [index for index, number in sorted_indexed_numbers]

top_k = 10
print(f"Original query: {query} n")
for i in sorted_indices[:top_k]:
  print(texts[i])
  print("n")
```

发生的情况：

+   使用之前定义的函数，我们将分块文本并为每个片段创建向量嵌入。

+   输入查询 *为什么奥德修斯和卡吕普索在一起？* 也被转换为一个嵌入，以便我们可以检查与其他片段的语义相似度。

+   使用余弦相似度，打印出与输入查询最近的 k 个向量。

这里是运行上述代码的输出：

```py
Original query: Why was Odysseus stuck with Calypso?

Calypso of the braided tresses was a goddess feared by
all men. It was to her island that the piece of wreckage to
which Odysseus clung drifted on the ninth dark night after his
ship was wrecked.

At night the island looked black and gloomy, but at
morning light, when Odysseus felt life and strength coming
back to him, he saw that it was a beautiful place.

When he had reached the island of Calypso, he walked
through the meadows of violets to the cave. But Odysseus was
not there. Down by the rocky shore he sat, looking wistfully
over the wide sea, while the tears rolled down his face and
dripped on the sand. Calypso was in the cave, weaving with
her golden shuttle, and singing a sweet song. Food and wine

Odysseus knew that Calypso was a goddess that all
men feared, but he soon found that he had nothing to fear from
her, save that she should keep him in her island for evermore.
She tended him gently and lovingly until his weariness and
weakness were gone and he was as strong as ever.

For nine days and nights he was tossed by the waves.
On the night of the ninth day the mast drifted to the shores of
an island, and Odysseus, little life left in him, crawled on to
the dry land.

Then Odysseus told her of his imprisonment in the
island of Calypso, of his escape, of the terrible storm that
shattered his raft, and of how at length he reached the shore
and met with Nausicaa.

"It was wrong of my daughter not to bring thee to the
palace when she came with her maids," said the king.

But Odysseus told him why it was that Nausicaa had
bade him stay behind.

But although he lived by the meadows where the
violets and wild parsley grew, and had lovely Calypso to give
him all that he wished, Odysseus had a sad and heavy heart.

"Stay with me, and thou shalt never grow old and never
die," said Calypso.
```

虽然所有块都与奥德修斯和卡吕普索有关，但前 5 个块并不真正包含回答问题的所需信息。向量搜索可以帮助找到最相似的内容，但这不一定是**最相关**的内容。在创建嵌入时，原始文本中的一些信息会丢失。因此，有可能前 k 个向量不包含所有相关信息。

### 添加第二阶段：重排器

为了解决相关性问题，我们可以将 top k 增加到更大的数字。但现在，信息量可能太多，可能不适合 LLM 的上下文窗口。

为了从 top k 块中过滤出最相关的内容，我们可以使用重排器。为了与嵌入模型良好配合，BAAI 还创建了一个重排器模型 [BAAI/bge-reranker-large](https://huggingface.co/BAAI/bge-reranker-large)。

```py
def setup_reranker():
  tokenizer = AutoTokenizer.from_pretrained('BAAI/bge-reranker-large')
  model = AutoModelForSequenceClassification.from_pretrained('BAAI/bge-reranker-large')
  model.eval()
  model.to("cuda")
  return tokenizer, model

def run_reraker(text_pairs, tokenizer, model):
  with torch.no_grad():
      inputs = tokenizer(text_pairs, padding=True, truncation=True, return_tensors='pt', max_length=512).to("cuda")
      scores = model(**inputs, return_dict=True).logits.view(-1, ).float()
      return scores.tolist()
```

```py
reranker_tokenize, reranker_model = setup_reranker()
```

```py
pairs = []
for index in sorted_indices[:top_k]:
  pairs.append([query, texts[index]])

scores = run_reraker(pairs, reranker_tokenize, reranker_model)
paired_list = list(zip(sorted_indices[:top_k], scores))
sorted_paired_list = sorted(paired_list, key=lambda x: x[1], reverse=True)
reranked_indices = [index for index, value in sorted_paired_list]
reranked_values = [value for index, value in sorted_paired_list]

print(f"Original query: {query} n")

for i in reranked_indices:
  print(texts[i])
  print("n")
```

发生了什么：

+   与嵌入模型设置的方式类似，重排器也被实例化了。

+   重排器期望输入成对的文本。`pairs` 是一个列表，每个元素包含输入查询文本和来自前 k 个块中的文本。

+   这个重排器输出一系列分数，表示输入查询与文本块之间的相关性。分数和文本块被压缩在一起并排序，使得最相关的块位于列表顶部。

以下是重排后的输出：

```py
Original query: Why was Odysseus stuck with Calypso? 

But a great homesickness was breaking the heart of
Odysseus. He would rather have had one more glimpse of his
rocky little kingdom across the sea, and then have died, than
have lived for ever and for ever young in the beautiful,
flowery island.

"Stay with me, and thou shalt never grow old and never
die," said Calypso.

Day after day he would go down to the shore and stare
with longing eyes across the water. But eight years came and
went, and he seemed no nearer escape.

Then the god of the sea stirred up against him a wave
more terrible than any that had gone before, and with it smote
the raft. Like chaff scattered by a great wind, so were the
planks and beams of the raft scattered hither and thither. But
Odysseus laid hold on a plank and bestrode it, as he might
have ridden a horse. He stript off his wet clothes and wound

Calypso of the braided tresses was a goddess feared by
all men. It was to her island that the piece of wreckage to
which Odysseus clung drifted on the ninth dark night after his
ship was wrecked.

At night the island looked black and gloomy, but at
morning light, when Odysseus felt life and strength coming
back to him, he saw that it was a beautiful place.

Odysseus knew that Calypso was a goddess that all
men feared, but he soon found that he had nothing to fear from
her, save that she should keep him in her island for evermore.
She tended him gently and lovingly until his weariness and
weakness were gone and he was as strong as ever.

But although he lived by the meadows where the
violets and wild parsley grew, and had lovely Calypso to give
him all that he wished, Odysseus had a sad and heavy heart.
```

使用重排器后，我们得到的块与进行语义搜索时得到的块大致相同。然而，每个块的位置已经改变。前 5 个重排块与输入查询的相关性比早期的语义搜索结果要高得多。

### 结论

回到整体情况，使用 RAG 的主要原因是提高 LLM 的输出质量。使用语义相似性的向量嵌入是一种快速有效的提升 RAG 性能的方法。然而，当处理数百万份文档的规模时，向量搜索往往不足，收集相关上下文变得困难。

为了进一步提高 RAG 管道的性能，重排器可以轻松集成，以确保最相关的内容被输入到 LLM 中。重排器提供了更高的准确性，但代价是额外的延迟。因此，两阶段 RAG 管道有效地结合了语义搜索和重排器，以实现速度和准确性的良好平衡。

到此为止，再见。

* * *

### 喜欢这个故事吗？

*考虑[免费订阅](https://medium.com/@het.trivedi05/subscribe)*。

> [**每当 Het Trivedi 发布时，都会收到电子邮件**](https://medium.com/@het.trivedi05/subscribe)

### 图片

如果没有其他说明，所有图像均由作者创建。

### 参考文献列表

+   《奥德赛》的故事：[`www.gutenberg.org/cache/epub/13725/pg13725-images.html`](https://www.gutenberg.org/cache/epub/13725/pg13725-images.html)（Project Gutenberg 许可证）
