# 多模态 RAG：使用 AI 处理任何文件类型

> 原文：[`towardsdatascience.com/multimodal-rag-process-any-file-type-with-ai-e6921342c903`](https://towardsdatascience.com/multimodal-rag-process-any-file-type-with-ai-e6921342c903)

这是关于多模态 AI 的[更长的系列文章](https://shawhin.medium.com/list/multimodal-ai-fe9521d0e77a)中的第三篇文章。在前面的文章中，我们讨论了[多模态 LLM](https://towardsdatascience.com/multimodal-models-llms-that-can-see-and-hear-5c6737c981d3)和[嵌入模型](https://towardsdatascience.com/multimodal-embeddings-an-introduction-5dc36975966f)，分别。在这篇文章中，我们将结合这些想法，以实现多模态 RAG 系统的开发。我将首先回顾关键概念，然后分享实现此类系统的示例代码。

![Canva 图片。](img/72dafa5956e648550a30acb8574cde07.png)

Canva 图片。

* * *

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FY7pNmocrmi8%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DY7pNmocrmi8&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FY7pNmocrmi8%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FY7pNmocrmi8%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DY7pNmocrmi8&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FY7pNmocrmi8%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube)

类似于 GPT、LLaMA 和 Claude 这样的语言模型通过预训练学习大量的世界知识。这使得它们成为解决定制问题和回答复杂问题的强大工具。

然而，**即使是最先进的语言模型也可能存在知识盲区**。这包括组织内部的专有信息、模型预训练数据收集之后发生的事件，以及互联网上不常见的专业知识。

尽管这种无知限制了模型的即插即用能力，但有一种**流行的技术可以克服这些限制**：检索增强生成（简称 RAG）。

## **什么是 RAG？**

**RAG** 是一种通过动态提供相关上下文来**提高模型响应质量**的方法。以下是一个这种情况下可能有所帮助的例子。

假设我忘记了昨天会议上同事提到的 Python 库的名字。这不是 ChatGPT 可以帮助我的事情，因为它不知道会议的内容。

然而，RAG 可以通过以下方式帮助解决这个问题：自动提取我的问题（例如，“Rachel 在昨天的会议上提到的那个 Python 库叫什么名字？”），然后提供我的原始查询和会议记录给一个大型语言模型（LLM）。

![RAG 系统的基本设计。图片由作者提供。](img/38d244ce3dd422d1c7aba287d9d0872a.png)

RAG 系统的基本设计。图片由作者提供。

## **多模态 RAG**

尽管使用 RAG（检索即生成）来提升 LLM（大型语言模型）可以解锁多个实际应用场景，但在某些情况下，相关信息存在于非文本格式中，例如图像、视频、图表和表格。在这种情况下，我们可以更进一步，构建**多模态 RAG 系统**，即**能够处理文本和非文本数据的 AI 系统**。

多模态 RAG 能够实现比仅文本传达更复杂的推理。例如，它可以分析某人的面部表情和语音语调，为会议记录提供更丰富的背景信息。

![多模态 RAG 系统的基本设计。图由作者提供。](img/30c0c17ccd1a7e125c17a6fdb887007a.png)

多模态 RAG 系统的基本设计。图由作者提供。

## **MRAG 的 3 个级别**

虽然有几种方法可以实现多模态 RAG（MRAG）系统，但在这里我将专注于三种基本策略，这些策略在复杂程度上逐渐增加。

1.  将模态转换为文本。

1.  仅文本检索 + MLLM

1.  多模态检索 + MLLM

以下讨论假设**您已经对[RAG](https://towardsdatascience.com/how-to-improve-llms-with-rag-abdc132f76ac)和多模态模型有基本了解**。以下文章讨论了这些主题：RAG、[多模态 LLM](https://towardsdatascience.com/multimodal-models-llms-that-can-see-and-hear-5c6737c981d3)和[多模态嵌入](https://towardsdatascience.com/multimodal-embeddings-an-introduction-5dc36975966f)。

### **第 1 级：将模态转换为文本**

使 RAG 系统成为多模态的一种简单方法是在将新模态存储到知识库之前将其转换为文本。这可能只是将会议录音转换为文本记录，使用现有的多模态 LLM（MLLM）生成图像标题，或将表格转换为可读的文本格式（例如.csv 或.json）。

![MRAG 第 1 级的视觉概述。图由作者提供。](img/9bdee4f799ae328d5fccaa43e413e8b3.png)

MRAG（多模态检索即生成）第 1 级的视觉概述。图由作者提供。

这种方法的关键优势在于它**对现有 RAG 系统的影响最小**。此外，通过明确生成非文本模态的文本表示，可以更好地控制要提取的数据特征。例如，分析图表的标题可能包括描述和关键见解。

当然，这种策略的缺点是**模型的响应不能直接使用非文本数据**，这意味着从图像到文本的转换可能会创建一个关键的信息瓶颈。

### **第 2 级：仅文本检索 + MLLM**

另一种方法是生成知识库中所有项目的文本表示，例如描述和元标签，用于检索，但将**原始模态传递给多模态 LLM（MLLM）**。例如，图像元数据用于检索步骤，相关的图像传递给模型进行推理。

![MRAG 二级的视觉概述。图片由作者提供。](img/6e587e03c93490dd0898e2b9e83c472d.png)

MRAG 二级视觉概述。图片由作者提供。

这保持了第一级的大部分优点，同时缓解了其局限性。具体来说，知识库中条目的文本特征可以针对搜索进行优化，但下游模型可以使用每个条目原始模态的全部丰富性。

与此方法的关键区别在于它需要一个**MLLM**，这是一个**能够处理非文本数据的 LLM**。这解锁了更高级的推理能力，如 GPT-4o 或 LLaMA 3.2 Vision 等模型所展示的。

### **三级：多模态检索 + MLLM**

尽管我们可以在一级和二级检索过程中使用基于关键词的搜索，但使用所谓的**向量搜索**是一种常见的做法。这包括**生成知识库中条目的向量表示（即嵌入）**，然后通过计算输入查询与知识库中每个条目之间的相似度分数来执行搜索。

传统上，这要求查询和知识库条目都是基于文本的。然而，正如我们在本系列的[前一篇文章](https://towardsdatascience.com/multimodal-embeddings-an-introduction-5dc36975966f)中看到的，存在**多模态嵌入模型**，这些模型**生成文本和非文本数据的对齐向量表示**。

因此，我们可以使用多模态嵌入来执行多模态检索。这与基于文本的向量搜索方式相同，但现在嵌入空间将相似概念独立于其原始模态地定位。然后，可以将此类检索策略的结果直接传递给 MLLM。

![MRAG 三级视觉概述。图片由作者提供。](img/1d8c8a731b9b748228378f15517d18a0.png)

MRAG 三级视觉概述。图片由作者提供。

## **示例代码：多模态博客问答助手**

在对多模态 RAG 的工作原理有基本了解之后，让我们看看我们如何构建这样的系统。在这里，我将创建一个可以访问本系列前两篇博客中的文本和图表的问题回答助手。

本例的 Python 代码在[GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/tree/main/multimodal-ai/3-multimodal-rag)中免费提供。

* * *

### 导入与数据加载

我们首先导入一些有用的库和模块。

```py
import json
from transformers import CLIPProcessor, CLIPTextModelWithProjection
from torch import load, matmul, argsort
from torch.nn.functional import softmax
```

接下来，我们将从[多模态 LLMs](https://towardsdatascience.com/multimodal-models-llms-that-can-see-and-hear-5c6737c981d3)和[多模态嵌入](https://towardsdatascience.com/multimodal-embeddings-an-introduction-5dc36975966f)博客文章中导入文本和图像块。这些保存为.json 文件，可以加载到 Python 中作为字典列表。

```py
# load text chunks
with open('data/text_content.json', 'r', encoding='utf-8') as f:
        text_content_list = json.load(f)

# load images
with open('data/image_content.json', 'r', encoding='utf-8') as f:
        image_content_list = json.load(f)
```

虽然我不会在这里回顾数据准备过程，但我使用的代码在[GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/blob/main/multimodal-ai/3-multimodal-rag/1-data_prep.ipynb)中。

我们还将加载 _text_content*列表*和 _image_content*列表*中每个项目的多模态嵌入（来自 CLIP）。这些嵌入以 pytorch 张量的形式保存。

```py
# load embeddings
text_embeddings = load('data/text_embeddings.pt', weights_only=True)
image_embeddings = load('data/image_embeddings.pt', weights_only=True)

print(text_embeddings.shape)
print(image_embeddings.shape)

# >> torch.Size([86, 512])
# >> torch.Size([17, 512])
```

打印这些张量的形状，我们看到它们是通过 512 维嵌入表示的。我们有 86 个文本块和 17 个图像。

### 多模态搜索

在加载我们的知识库后，我们现在可以定义一个用于向量搜索的查询。这包括使用 CLIP 将输入查询转换为嵌入。我们这样做与[上一篇文章](https://towardsdatascience.com/multimodal-embeddings-an-introduction-5dc36975966f)中的示例类似。

```py
# query
query = "What is CLIP's contrastive loss function?"

# embed query (4 steps)
# 1) load model
model = CLIPTextModelWithProjection.from_pretrained("openai/clip-vit-base-patch16")
# 2) load data processor
processor = CLIPProcessor.from_pretrained("openai/clip-vit-base-patch16")
# 3) pre-process text
inputs = processor(text=[text], return_tensors="pt", padding=True)
# 4) compute embeddings with CLIP
outputs = model(**inputs)

# extract embedding
query_embed = outputs.text_embeds
print(query_embed.shape)

# >> torch.Size([1, 512])
```

打印形状，我们看到有一个表示查询的单个向量。

要在知识库上执行向量搜索，我们需要做以下事情。

1.  计算查询嵌入与所有文本和图像嵌入之间的相似度。

1.  通过 softmax 函数将相似度重新缩放，使其范围从 0 到 1。

1.  对缩放后的相似度进行排序，并返回前 k 个结果。

1.  最后，过滤结果，只保留高于预先定义的相似度阈值的项。

下面是代码中对文本块的样子。

```py
# define k and simiarlity threshold
k = 5
threshold = 0.05

# multimodal search over articles
text_similarities = matmul(query_embed, text_embeddings.T)

# rescale similarities via softmax
temp=0.25
text_scores = softmax(text_similarities/temp, dim=1)

# return top k filtered text results
isorted_scores = argsort(text_scores, descending=True)[0]
sorted_scores = text_scores[0][isorted_scores]

itop_k_filtered = [idx.item() 
                    for idx, score in zip(isorted_scores, sorted_scores) 
                    if score.item() >= threshold][:k]
top_k = [text_content_list[i] for i in itop_k_filtered]

print(top_k)
```

```py
# top k results

[{'article_title': 'Multimodal Embeddings: An Introduction',
  'section': 'Contrastive Learning',
  'text': 'Two key aspects of CL contribute to its effectiveness'}]
```

在上面，我们看到的是顶部文本结果。注意，尽管*k*=5，但我们只有一个项目。这是因为第 2-5 个项目低于 0.1 的阈值。

有趣的是，这个项目似乎对我们的初始查询“CLIP 的对比损失函数是什么？”没有帮助。这突出了向量搜索**一个关键挑战**：与给定查询相似的项目不一定有助于回答它。

我们可以减轻这种问题的一种方法是对我们的搜索结果施加较少的严格限制，通过增加*k*并降低相似度*阈值*，然后希望 LLM 可以确定哪些是有帮助的，哪些是没有帮助的。

要做到这一点，我首先会将向量搜索步骤打包成一个 Python 函数。

```py
def similarity_search(query_embed, target_embeddings, content_list, 
                      k=5, threshold=0.05, temperature=0.5):
    """
       Perform similarity search over embeddings and return top k results.
    """
    # Calculate similarities
    similarities = torch.matmul(query_embed, target_embeddings.T)

    # Rescale similarities via softmax
    scores = torch.nn.functional.softmax(similarities/temperature, dim=1)

    # Get sorted indices and scores
    sorted_indices = scores.argsort(descending=True)[0]
    sorted_scores = scores[0][sorted_indices]

    # Filter by threshold and get top k
    filtered_indices = [
        idx.item() for idx, score in zip(sorted_indices, sorted_scores) 
        if score.item() >= threshold
    ][:k]

    # Get corresponding content items and scores
    top_results = [content_list[i] for i in filtered_indices]
    result_scores = [scores[0][i].item() for i in filtered_indices]

    return top_results, result_scores
```

然后，设置更包容的搜索参数。

```py
# search over text chunks
text_results, text_scores = similarity_search(query_embed, text_embeddings, 
                    text_content_list, k=15, threshold=0.01, temperature=0.25)

# search over images
image_results, image_scores = similarity_search(query_embed, image_embeddings, 
                    image_content_list, k=5, threshold=0.25, temperature=0.5)
```

这产生了 15 个文本结果和 1 个图像结果。

```py
1 - Two key aspects of CL contribute to its effectiveness
2 - To make a class prediction, we must extract the image logits and evaluate 
which class corresponds to the maximum.
3 - Next, we can import a version of the clip model and its associated data 
processor. Note: the processor handles tokenizing input text and image 
preparation.
4 - The basic idea behind using CLIP for 0-shot image classification is to 
pass an image into the model along with a set of possible class labels. Then, 
a classification can be made by evaluating which text input is most similar to 
the input image.
5 - We can then match the best image to the input text by extracting the text 
logits and evaluating the image corresponding to the maximum.
6 - The code for these examples is freely available on the GitHub repository.
7 - We see that (again) the model nailed this simple example. But let's try 
some trickier examples.
8 - Next, we'll preprocess the image/text inputs and pass them into the model.
9 - Another practical application of models like CLIP is multimodal RAG, which 
consists of the automated retrieval of multimodal context to an LLM. In the 
next article of this series, we will see how this works under the hood and 
review a concrete example.
10 - Another application of CLIP is essentially the inverse of Use Case 1\. 
Rather than identifying which text label matches an input image, we can 
evaluate which image (in a set) best matches a text input (i.e. query)—in 
other words, performing a search over images.
11 - This has sparked efforts toward expanding LLM functionality to include 
multiple modalities.
12 - GPT-4o - Input: text, images, and audio. Output: text.FLUX - Input: text. 
Output: images.Suno - Input: text. Output: audio.
13 - The standard approach to aligning disparate embedding spaces is 
contrastive learning (CL). A key intuition of CL is to represent different 
views of the same information similarly [5].
14 - While the model is less confident about this prediction with a 54.64% 
probability, it correctly implies that the image is not a meme.
15 - [8] Mini-Omni2: Towards Open-source GPT-4o with Vision, Speech and Duplex 
Capabilities
```

![图像搜索结果](img/17acbbb4e5aa37d4da846e6f016f7333.png)

图像搜索结果。

### 提示 MLLM

尽管这些文本项目结果中的大多数似乎对我们的查询没有帮助，但图像结果正是我们所寻找的。尽管如此，鉴于这些搜索结果，让我们看看 LLaMA 3.2 Vision 对这个查询的响应。

我们首先将搜索结果结构化为格式良好的字符串。

```py
text_context = ""
for text in text_results:
    if text_results:
        text_context = text_context + "**Article title:** " 
                                              + text['article_title'] + "n"
        text_context = text_context + "**Section:**  " 
                                              + text['section'] + "n"
        text_context = text_context + "**Snippet:** " 
                                              + text['text'] + "nn"
```

```py
image_context = ""
for image in image_results:
    if image_results:
        image_context = image_context + "**Article title:** " 
                                          + image['article_title'] + "n"
        image_context = image_context + "**Section:**  " 
                                          + image['section'] + "n"
        image_context = image_context + "**Image Path:**  " 
                                          + image['image_path'] + "n"
        image_context = image_context + "**Image Caption:** " 
                                          + image['caption'] + "nn"
```

注意伴随每个文本和图像项目的元数据。这将帮助 LLaMA 更好地理解内容的上下文。

接下来，我们将文本和图像结果交错在一个提示中。

```py
# construct prompt template
prompt = f"""Given the query "{query}" and the following relevant snippets:

{text_context}
{image_context}

Please provide a concise and accurate answer to the query, incorporating 
relevant information from the provided snippets where possible.

"""
```

最终的提示非常长，所以这里不会打印它。然而，它可以在 GitHub 上的[示例笔记本](https://github.com/ShawhinT/YouTube-Blog/blob/main/multimodal-ai/3-multimodal-rag/2-mrag_example.ipynb)中完全显示。

最后，我们可以使用[ollama](https://ollama.com/)将这个提示传递给 LLaMA 3.2 Vision。

```py
ollama.pull('llama3.2-vision')

response = ollama.chat(
    model='llama3.2-vision',
    messages=[{
        'role': 'user',
        'content': prompt,
        'images': [image["image_path"] for image in image_results]
    }]
)

print(response['message']['content'])
```

```py
The image depicts a contrastive loss function for aligning text and image 
representations in multimodal models. The function is designed to minimize the 
difference between the similarity of positive pairs (text-image) and negative 
pairs (text-text or image-image). This loss function is commonly used in CLIP, 
which stands for Contrastive Language-Image Pre-training.

**Key Components:**

*   **Positive Pairs:** Text-image pairs where the text describes an image.
*   **Negative Pairs:** Text-text or image-image pairs that do not belong to 
the same class.
*   **Contrastive Loss Function:** Calculates the difference between positive 
and negative pairs' similarities.

**How it Works:**

1\.  **Text-Image Embeddings:** Generate embeddings for both text and images 
using a multimodal encoder (e.g., CLIP).
2\.  **Positive Pair Similarity:** Calculate the similarity score between each 
text-image pair.
3\.  **Negative Pair Similarity:** Calculate the similarity scores between all 
negative pairs.
4\.  **Contrastive Loss Calculation:** Compute the contrastive loss by 
minimizing the difference between positive and negative pairs' similarities.

**Benefits:**

*   **Multimodal Alignment:** Aligns text and image representations for better 
understanding of visual content from text descriptions.
*   **Improved Performance:** Enhances performance in downstream tasks like 
image classification, retrieval, and generation.
```

模型正确地识别出图像中包含所需信息，并解释了其工作的一般直觉。然而，它**误解了正负对的意义**，认为负对对应于相同模态的一对。

虽然我们一步一步地讲解了实现细节，但我使用 Gradio 将所有内容打包成一个漂亮的 UI，并在 GitHub 仓库上的这个[notebook](https://github.com/ShawhinT/YouTube-Blog/blob/main/multimodal-ai/3-multimodal-rag/3-mrag_UI.ipynb)中。

> [**YouTube-Blog/multimodal-ai/3-multimodal-rag at main · ShawhinT/YouTube-Blog**](https://github.com/ShawhinT/YouTube-Blog/tree/main/multimodal-ai/3-multimodal-rag)

## 结论

多模态 RAG 系统可以综合存储在多种格式的知识，扩展了人工智能的可行性。在这里，我们回顾了开发此类系统的 3 种简单策略，然后看到了一个多模态博客问答助手的示例实现。

尽管这个例子对于这次演示来说足够好，但搜索过程存在明显的局限性。可能改善这一点的技术包括使用**重排器来细化相似度搜索结果**，并通过**微调的多模态嵌入**来提高搜索质量。

如果你想看到关于这些主题的后续帖子，请在评论中告诉我 🙂

**更多关于多模态模型的信息 👇**

> [**多模态人工智能**](https://shawhin.medium.com/list/fe9521d0e77a)

* * *

**我的网站**: [`www.shawhintalebi.com/`](https://www.shawhintalebi.com/)

[1] [RAG](https://towardsdatascience.com/how-to-improve-llms-with-rag-abdc132f76ac)

[2] [多模态 LLMs](https://towardsdatascience.com/multimodal-models-llms-that-can-see-and-hear-5c6737c981d3)

[3] [多模态嵌入](https://towardsdatascience.com/multimodal-embeddings-an-introduction-5dc36975966f)
