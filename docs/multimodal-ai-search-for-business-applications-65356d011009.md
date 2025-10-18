# 商业应用的多模态 AI 搜索

> 原文：[`towardsdatascience.com/multimodal-ai-search-for-business-applications-65356d011009`](https://towardsdatascience.com/multimodal-ai-search-for-business-applications-65356d011009)

商务文档，例如复杂的报告、产品目录、设计文件、财务报表、技术手册和市场分析报告，通常包含多模态数据（包括文本以及如图表、图表、地图、照片、信息图表、图表和蓝图等视觉内容）。从这些文档中找到正确信息需要针对客户或公司员工提出的特定查询进行文本和相关图像的语义搜索。例如，公司的产品可能通过标题、文本描述和图像来描述。同样，一个项目提案可能包括文本、展示预算分配的图表、显示地理覆盖范围的地图以及过去项目的照片的组合。

准确且快速地搜索多模态信息对于提高商业生产力至关重要。商业数据通常以文本和图像格式分散在各种来源中，这使得高效检索所有相关信息变得具有挑战性。虽然生成式 AI 方法，尤其是那些利用 LLM 在商业中增强知识管理的方法（例如[检索增强生成](https://cloud.google.com/use-cases/retrieval-augmented-generation?hl=en)、[图 RAGs](https://microsoft.github.io/graphrag/)等）在访问多模态、分散的数据方面存在局限性。统一不同数据类型的方法允许用户使用自然语言提示查询不同的格式。这种能力可以惠及公司内的员工和管理层，并改善客户体验。它有多个用例，例如聚类相似主题和发现主题趋势、构建推荐引擎、与客户互动以提供更相关的内容、更快地获取信息以改善决策、提供用户特定的搜索结果、增强用户交互以感觉更直观和自然，以及减少查找信息所需的时间，仅举几例。

在现代 AI 模型中，数据被处理为称为嵌入的数值向量。称为*[嵌入模型](https://medium.com/@umairali.khan/the-power-of-embeddings-for-semantic-search-8883f3fe8ba2)*的专用 AI 模型将数据转换为数值表示，这些表示可以用于有效地捕捉和比较意义或特征中的相似性。嵌入对于语义搜索和知识映射极为有用，并成为今天复杂 LLMs 的基础骨干。

本文探讨了嵌入模型（尤其是随后介绍的多元模态嵌入模型）在商业应用中增强跨多种数据类型语义搜索的潜力。文章首先向不熟悉 AI 中嵌入如何工作的读者解释嵌入的概念。然后讨论多元模态嵌入的概念，解释如何将来自多种格式的数据组合成统一的嵌入，这些嵌入可以捕捉跨模态关系，对于与商业相关的信息搜索任务可能非常有用。最后，文章探讨了最近引入的用于商业应用语义搜索的多元模态嵌入模型。

### 理解嵌入空间与语义搜索

嵌入存储在一个向量空间中，其中相似的概念彼此靠近。想象嵌入空间就像一个图书馆，其中相关主题的书籍被放在一起。例如，在嵌入空间中，“desk”（书桌）和“chair”（椅子）的嵌入会彼此靠近，而“airplane”（飞机）和“baseball”（棒球）则会更远。这种空间排列使模型能够有效地识别和检索相关项目，并增强推荐、搜索和聚类等任务。

为了展示嵌入是如何计算和可视化的，让我们创建一些不同概念的分类。完整的代码可在[GitHub](https://github.com/umairalipathan1980/Multimodal-search-with-multimodal-embeddings.git)上找到。

```py
categories = {
    "Fruits": ["Apple", "Banana", "Orange", "Grape", "Mango", "Peach", "Pineapple"],
    "Animals": ["Dog", "Cat", "Elephant", "Tiger", "Lion", "Monkey", "Rabbit"],
    "Countries": ["Canada", "France", "India", "Japan", "Brazil", "Germany", "Australia"],
    "Sports": ["Soccer", "Basketball", "Tennis", "Baseball", "Cricket", "Swimming", "Running"],
    "Music Genres": ["Rock", "Jazz", "Classical", "Hip Hop", "Pop",  "Blues"],
    "Professions": ["Doctor", "Engineer", "Teacher", "Artist", "Chef", "Lawyer", "Pilot"],
    "Vehicles": ["Car", "Bicycle", "Motorcycle", "Airplane", "Train", "Boat", "Bus"],
    "Furniture": ["Chair", "Table", "Sofa", "Bed", "Desk", "Bookshelf", "Cabinet"],
    "Emotions": ["Happiness", "Sadness", "Anger", "Fear", "Surprise", "Disgust", "Calm"],
    "Weather": ["Hurricane", "Tornado", "Blizzard", "Heatwave", "Thunderstorm", "Fog"],
    "Cooking": ["Grilling", "Boiling", "Frying", "Baking", "Steaming", "Roasting", "Poaching"]

}
```

我现在将使用一个嵌入模型（Cohere 的*[embed-english-v3.0](https://docs.cohere.com/docs/multimodal-embeddings)*模型，这是本文的重点，将在示例之后详细讨论）来计算这些概念的特征嵌入，如下面的代码片段所示。运行此代码需要安装以下库。

```py
!pip install cohere umap-learn seaborn matplotlib numpy pandas regex altair scikit-learn ipython faiss-cpu
```

此代码计算上述概念的文本嵌入，并将它们存储在*NumPy*数组中。

```py
import cohere
import umap
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd

# Initialize Cohere client
co = cohere.Client(api_key=os.getenv("COHERE_API_KEY_2"))
# Flatten categories and concepts
labels = []
concepts = []
for category, items in categories.items():
    labels.extend([category] * len(items))
    concepts.extend(items)

# Generate text embeddings for all concepts with corrected input_type
embeddings = co.embed(
    texts=concepts,
    model="embed-english-v3.0",
    input_type="search_document"  # Corrected input type for text
).embeddings

# Convert to NumPy array
embeddings = np.array(embeddings)
```

嵌入可以具有数百或数千个维度，这些维度无法直接可视化。因此，我们将嵌入的维度降低，以便使高维数据可视觉解释。在计算嵌入后，以下代码使用 UMAP（*均匀流形近似和投影*）降维方法将嵌入映射到二维空间，以便我们可以绘制并分析相似概念是如何聚集在一起的。

```py
# Dimensionality reduction using UMAP
reducer = umap.UMAP(n_neighbors=20, random_state=42)
reduced_embeddings = reducer.fit_transform(embeddings)

# Create DataFrame for visualization
df = pd.DataFrame({
    "x": reduced_embeddings[:, 0],
    "y": reduced_embeddings[:, 1],
    "Category": labels,
    "Concept": concepts
})

# Plot using Seaborn
plt.figure(figsize=(12, 8))
sns.scatterplot(data=df, x="x", y="y", hue="Category", style="Category", palette="Set2", s=100)

# Add labels to each point
for i in range(df.shape[0]):
    plt.text(df["x"][i] + 0.02, df["y"][i] + 0.02, df["Concept"][i], fontsize=9)

plt.legend(loc="lower right")
plt.title("Visualization of Embeddings by Category")
plt.xlabel("UMAP Dimension 1")
plt.ylabel("UMAP Dimension 2")
plt.savefig("C:/Users/h02317/Downloads/embeddings.png",dpi=600)

plt.show()
```

下面是这些概念在二维空间中的嵌入可视化。

![不同概念在嵌入空间中的可视化（由作者创建的图像）](img/c0ee8349f0ca86bc576547c0c04d7cd4.png)

不同概念在嵌入空间中的可视化（由作者创建的图像）

在嵌入空间中，语义相似的项目被分组在一起，而意义遥远的概念则位于更远的位置（例如，国家与其他类别聚类得更远）。

为了说明如何在空间中将搜索查询映射到其匹配的概念，我们首先在向量数据库（FAISS 向量存储）中存储嵌入。接下来，我们以相同的方式计算查询的嵌入，并在嵌入空间中识别一个“邻域”，其中嵌入与查询的语义紧密匹配。这种接近性是通过查询嵌入与存储在向量数据库中的嵌入之间的欧几里得距离或余弦相似度来计算的。

```py
import cohere
import numpy as np
import re
import pandas as pd
from tqdm import tqdm
from datasets import load_dataset
import umap
import altair as alt
from sklearn.metrics.pairwise import cosine_similarity
import warnings
from IPython.display import display, Markdown
import faiss
import numpy as np
import pandas as pd
from sklearn.preprocessing import normalize
warnings.filterwarnings('ignore')
pd.set_option('display.max_colwidth', None)

# Normalize embeddings (optional but recommended for cosine similarity)
embeddings = normalize(np.array(embeddings))

# Create FAISS index
dimension = embeddings.shape[1]
index = faiss.IndexFlatL2(dimension)  # L2 distance, can use IndexFlatIP for inner product (cosine similarity)
index.add(embeddings)  # Add embeddings to the FAISS index

# Embed the query
query = "Which is the largest European country?"
query_embedding = co.embed(texts=[query], model="embed-english-v3.0", input_type="search_document").embeddings[0]
query_embedding = normalize(np.array([query_embedding]))  # Normalize query embedding

# Search for nearest neighbors
k = 5  # Number of nearest neighbors
distances, indices = index.search(query_embedding, k)

# Format and display results
results = pd.DataFrame({
    'texts': [concepts[i] for i in indices[0]],
    'distance': distances[0]
})
display(Markdown(f"Query: {query}"))
# Convert DataFrame to markdown format
def print_markdown_results(df):
    markdown_text = f"Nearest neighbors:nn"
    markdown_text += "| Texts | Distance |n"
    markdown_text += "|-------|----------|n"
    for _, row in df.iterrows():
        markdown_text += f"| {row['texts']} | {row['distance']:.4f} |n"
    display(Markdown(markdown_text))

# Display results in markdown
print_markdown_results(results)
```

这里列出了与查询最接近的前 5 个匹配项，按它们与查询嵌入在存储概念中的最小距离进行排序。

![表示查询与概念相似性的前 5 个最小距离（图片由作者提供）](img/56024c2c93fb63a8e217f1cf9cbb7146.png)

表示查询与概念相似性的前 5 个最小距离（图片由作者提供）

如所示，在给定概念中，法国是此查询的正确匹配。在可视化的嵌入空间中，查询的位置位于“国家”组内。

以下图展示了语义搜索的整个过程。

![使用文本嵌入的语义搜索描述（图片由作者提供）](img/d6c5a589e7cef84b25da3a7b0e6fd71c.png)

使用文本嵌入的语义搜索描述（图片由作者提供）

### 多模态嵌入

文本嵌入在语义搜索和检索增强生成（RAG）中得到了成功应用。为此目的，使用了几个嵌入模型，例如来自[OpenAI 的](https://platform.openai.com/docs/guides/embeddings)、[Google](https://cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-text-embeddings)、[Cohere](https://docs.cohere.com/v2/page/text-classification-using-embeddings)和其他模型。同样，在[Hugging Face](https://huggingface.co/)平台上也有几个开源模型，如[all-MiniLM-L6-v2](http://all-MiniLM-L6-v2)。虽然这些模型对于文本到文本的语义搜索非常有用，但它们无法处理图像数据，而图像数据是商业文档中重要的信息来源。此外，企业通常需要快速从文档或庞大的图像库中搜索相关图像，而这些图像可能没有适当的元数据。

一些多模态嵌入模型部分解决了这个问题，例如[OpenAI 的 CLIP](https://openai.com/index/clip/)，它连接文本和图像，可以用于识别图像中的各种视觉概念并将它们与名称关联。然而，它对文本输入的容量非常有限，对于纯文本或甚至文本到图像的检索任务表现不佳。

文本和图像嵌入模型的组合也用于将文本和图像数据聚类到不同的空间中；然而，它导致搜索结果较弱，偏向于仅文本数据。在多模态 RAGs 中，文本嵌入模型和多模态 LLM 的组合用于从文本和图像中回答问题。有关开发多模态 RAG 的详细信息，请阅读我的以下文章。

> [**将多模态数据集成到大型语言模型中**](https://towardsdatascience.com/integrating-multimodal-data-into-a-large-language-model-d1965b8ab00c)

多模态嵌入模型应该能够在单个数据库中包含图像和文本数据，与维护两个单独的数据库相比，这将降低复杂性。这样，模型将优先考虑数据背后的含义，而不是偏向于特定模态。

![一个多模态嵌入模型，将文本和图像嵌入存储在共享嵌入空间中（图片由作者提供）](img/659adbff83597f0ddf494c758b4e22a5.png)

一个多模态嵌入模型，将文本和图像嵌入存储在共享嵌入空间中（图片由作者提供）

通过将所有模态存储在单个嵌入空间中，该模型将能够将文本与相关图像连接起来，并在不同格式之间检索和比较信息。这种统一的方法增强了搜索的相关性，并允许在共享嵌入空间内更直观地探索相互关联的信息。

### 探索用于商业用例的多模态嵌入模型

[Cohere 最近推出了](https://cohere.com/blog/multimodal-embed-3)一个多模态嵌入模型，*Embed 3*，可以从文本和图像中生成嵌入并将其存储在统一的嵌入空间中。[根据 Cohere 的博客](https://cohere.com/blog/multimodal-embed-3)，该模型在各种多模态任务中表现出令人印象深刻的性能，例如零样本、文本到图像、图表和电子商务目录、设计文件等。

在本文中，我探讨了 Cohere 的多模态嵌入模型，用于文本到图像、文本到文本和图像到图像的检索任务，适用于客户通过在线产品目录使用文本查询或图像搜索产品的商业场景。在在线产品目录中使用文本到图像、文本到文本和图像到图像检索为企业和客户带来了许多优势。这种方法允许客户以灵活的方式搜索产品，无论是通过输入查询还是上传图像。例如，看到喜欢商品的客户可以上传照片，模型将检索与目录中所有产品细节相似的视觉相似产品。同样，客户可以通过描述产品的特征而不是使用确切的产品名称来搜索特定产品。

本用例涉及以下步骤。

1.  展示如何使用 _[LlamaParse](https://docs.llamaindex.ai/en/stable/llama_cloud/llama_parse/)_ 从产品目录中解析多模态数据（文本和图像）。

1.  使用 Cohere 的多模态模型*embed-english-v3.0*创建多模态索引。

1.  创建一个多模态检索器并对其进行给定查询的测试。

1.  使用提示模板创建一个多模态查询引擎，用于查询多模态向量数据库以执行文本到文本和文本到图像任务（组合）

1.  从向量数据库中检索相关图像和文本，并将其发送到 LLM 以生成最终响应。

1.  对图像到图像检索任务进行测试。

我使用 OpenAI 的 DALL-E 图像生成器创建了一个虚构公司的家具目录示例。该目录包含 36 个产品图像及其描述，分为 4 个类别。以下是产品目录第一页的快照。

![合成产品目录的第一页（由作者提供）](img/34946753ed8a9039c5f47ffda73ce512.png)

合成产品目录的第一页（由作者提供）

完整的代码和示例数据可在[GitHub](https://github.com/umairalipathan1980/Multimodal-search-with-multimodal-embeddings.git)上找到。让我们一步步讨论。

Cohere 的嵌入模型使用方式如下。

```py
model_name = "embed-english-v3.0"
api_key = "COHERE_API_KEY"
input_type_embed = "search_document" #for image embeddings, input_type_embed = "image"
# Create a cohere client.
co = cohere.Client(api_key)
text = ['apple','chair','mango']
embeddings = co.embed(texts=list(text),
                  model=model_name,
                  input_type=input_type_embed).embeddings
```

可以通过在他们的[网站](https://cohere.com/)上创建免费账户并使用 Cohere 的试用 API 密钥来测试该模型。

为了展示如何提取多模态数据，我使用*LlamaParse*从目录中提取产品图像和文本。这个过程在我之前的文章[这里](https://towardsdatascience.com/integrating-multimodal-data-into-a-large-language-model-d1965b8ab00c)中有详细说明。通过在*[Llama Cloud 网站](https://cloud.llamaindex.ai/)*上创建账户以获取 API 密钥，可以使用*LlamaParse*。免费的 API 密钥每天有 1000 页的信用额度。

运行本文中的代码需要安装以下库。

```py
!pip install nest-asyncio python-dotenv llama-parse qdrant-client
```

以下代码从环境文件（.*env*）中加载 Llama Cloud、Cohere 和 OpenAI 的 API 密钥。OpenAI 的多模态 LLM，*GPT-4o*，用于生成最终响应。

```py
import os
import time
import nest_asyncio
from typing import List
from dotenv import load_dotenv

from llama_parse import LlamaParse
from llama_index.core.schema import ImageDocument, TextNode
from llama_index.embeddings.cohere import CohereEmbedding
from llama_index.multi_modal_llms.openai import OpenAIMultiModal
from llama_index.core import Settings
from llama_index.core.indices import MultiModalVectorStoreIndex
from llama_index.vector_stores.qdrant import QdrantVectorStore
from llama_index.core import StorageContext
import qdrant_client
from llama_index.core import SimpleDirectoryReader
# Load environment variables
load_dotenv()
nest_asyncio.apply()

# Set API keys
COHERE_API_KEY = os.getenv("COHERE_API_KEY")
LLAMA_CLOUD_API_KEY = os.getenv("LLAMA_CLOUD_API_KEY")
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")
```

以下代码使用*LlamaParse*从目录中提取文本和图像节点。提取的文本和图像被保存到指定的路径。

```py
# Extract text nodes
def get_text_nodes(json_list: List[dict]) -> List[TextNode]:
    return [TextNode(text=page["text"], metadata={"page": page["page"]}) for page in json_list]

# Extract image nodes
def get_image_nodes(json_objs: List[dict], download_path: str) -> List[ImageDocument]:
    image_dicts = parser.get_images(json_objs, download_path=download_path)
    return [ImageDocument(image_path=image_dict["path"]) for image_dict in image_dicts]

# Save the text in text nodes to a file
def save_texts_to_file(text_nodes, file_path):
    texts = [node.text for node in text_nodes]
    all_text = "nn".join(texts)
    with open(file_path, "w", encoding="utf-8") as file:
        file.write(all_text)

# Define file paths
FILE_NAME = "furniture.docx"
IMAGES_DOWNLOAD_PATH = "parsed_data"

# Initialize the LlamaParse parser
parser = LlamaParse(
    api_key=LLAMA_CLOUD_API_KEY,
    result_type="markdown",
)

# Parse document and extract JSON data
json_objs = parser.get_json_result(FILE_NAME)
json_list = json_objs[0]["pages"]

#get text nodes
text_nodes = get_text_nodes(json_list)

#extract the images to a specified path
image_documents = get_image_nodes(json_objs, IMAGES_DOWNLOAD_PATH)

# Save the extracted text to a .txt file
file_path = "parsed_data/extracted_texts.txt"
save_texts_to_file(text_nodes, file_path)
```

这里是显示一个节点提取的文本和元数据的快照。

![由作者提供的 LlamaParse 提取的文本节点](img/433927b62a2b1b660c6d84ce54895cea.png)

由 LlamaParse 提取的文本节点（由作者提供）

我将文本数据保存到.*txt*文件中。以下是.*txt*文件中的文本内容。

![存储在.txt 文件中的文本快照（由作者提供）](img/9f1f4db5812c6a66e97a260dd35ba7fe.png)

.txt 文件中存储的文本快照（由作者提供）

这里是文件夹内解析数据的结构

![提取的产品图像及其文本描述](img/15c6f5162bc5017eb06d85cff63467cc.png)

提取的产品图像及其文本描述

注意，文本描述与它们各自的照片没有关联。目的是演示嵌入模型可以检索文本以及相关的图像，因为文本和相关的图像存储在共享的嵌入空间中，彼此靠近。

Cohere 的试用 API 允许有限的 API 速率（每分钟 5 个 API 调用）。为了嵌入目录中的所有图片，我创建了一个自定义类，将提取的图片以一定的延迟（30 秒，也可以测试更小的延迟）发送到嵌入模型。

```py
delay = 30
# Define custom embedding class with a fixed delay after each embedding
class DelayCohereEmbedding(CohereEmbedding):
    def get_image_embedding_batch(self, img_file_paths, show_progress=False):
        embeddings = []
        for img_file_path in img_file_paths:
            embedding = self.get_image_embedding(img_file_path)
            embeddings.append(embedding)
            print(f"sleeping for {delay} seconds")
            time.sleep(tsec)  # Add a fixed 12-second delay after each embedding
        return embeddings

# Set the custom embedding model in the settings
Settings.embed_model = DelayCohereEmbedding(
    api_key=COHERE_API_KEY,
    model_name="embed-english-v3.0"
)
```

以下代码从目录中加载解析后的文档，并创建一个多模态 *Qdrant* 向量数据库和索引（采用自 [LlamaIndex 实现](https://docs.llamaindex.ai/en/stable/examples/multi_modal/cohere_multi_modal/)）。

```py
# Load documents from the directory
documents = SimpleDirectoryReader("parsed_data", 
                                  required_exts=[".jpg", ".png", ".txt"], 
                                  exclude_hidden=False).load_data()

# Set up Qdrant vector store
client = qdrant_client.QdrantClient(path="furniture_db")
text_store = QdrantVectorStore(client=client, collection_name="text_collection")
image_store = QdrantVectorStore(client=client, collection_name="image_collection")
storage_context = StorageContext.from_defaults(vector_store=text_store, image_store=image_store)

# Create the multimodal vector index 
index = MultiModalVectorStoreIndex.from_documents(
    documents,
    storage_context=storage_context,
    image_embed_model=Settings.embed_model,
)
```

最后，创建了一个多模态检索器，从多模态向量数据库中检索匹配的文本和图像节点。检索到的文本节点和图像的数量由 _similarity_top*k* 和 _image_similarity_top*k* 定义。

```py
retriever_engine = index.as_retriever(similarity_top_k=4, image_similarity_top_k=4)
```

让我们测试一下针对查询“*帮我找一个带金属支架的椅子*”的检索器。一个辅助函数 _display_images* 绘制检索到的图片。

```py
###test retriever
from llama_index.core.response.notebook_utils import display_source_node
from llama_index.core.schema import ImageNode
import matplotlib.pyplot as plt
from PIL import Image

def display_images(file_list, grid_rows=2, grid_cols=3, limit=9):
    """
    Display images from a list of file paths in a grid.
    Parameters:
        - file_list: List of image file paths.
        - grid_rows: Number of rows in the grid.
        - grid_cols: Number of columns in the grid.
        - limit: Maximum number of images to display.
    """
    plt.figure(figsize=(16, 9))
    count = 0

    for idx, file_path in enumerate(file_list):
        if os.path.isfile(file_path) and count < limit:
            img = Image.open(file_path)
            plt.subplot(grid_rows, grid_cols, count + 1)
            plt.imshow(img)
            plt.axis('off')
            count += 1

    plt.tight_layout()
    plt.show()

query = "Find me a chair with metal stands"
retrieval_results = retriever_engine.retrieve(query)

retrieved_image = []
for res_node in retrieval_results:
    if isinstance(res_node.node, ImageNode):
        retrieved_image.append(res_node.node.metadata["file_path"])
    else:
        display_source_node(res_node, source_length=200)

display_images(retrieved_image)
```

下面显示了检索器检索到的文本节点和图像。

![多模态检索器检索到的文本节点和图像](img/0f78e4a3b6368813bdae00fa471fbb27.png)

多模态检索器检索到的文本节点和图像

这里检索到的文本节点和图像与查询嵌入相近，但并非所有都相关。下一步是将这些文本节点和图像发送到多模态 LLM 以精炼选择并生成最终响应。提示模板 _qa_tmpl*str* 指导 LLM 在此选择和响应生成过程中的行为。

```py
import logging
from llama_index.core.schema import NodeWithScore, ImageNode, MetadataMode

# Define the template with explicit instructions
qa_tmpl_str = (
    "Context information is below.n"
    "---------------------n"
    "{context_str}n"
    "---------------------n"
    "Using the provided context and images (not prior knowledge), "
    "answer the query. Include only the image paths of images that directly relate to the answer.n"
    "Your response should be formatted as follows:n"
    "Result: [Provide answer based on context]n"
    "Relevant Image Paths: array of image paths of relevant images only separated by comman"
    "Query: {query_str}n"
    "Answer: "
)

qa_tmpl = PromptTemplate(qa_tmpl_str)
# Initialize multimodal LLM
multimodal_llm = OpenAIMultiModal(model="gpt-4o", temperature=0.0, max_tokens=1024)
# Setup the query engine with retriever and prompt template
query_engine = index.as_query_engine(
    llm=multimodal_llm,
    text_qa_template=qa_tmpl,
    retreiver=retriever_engine
)
```

以下代码通过准备带有有效路径和元数据的图像节点来创建提示模板 _qa_tmpl*str* 的上下文字符串 _ctx_st_r。它还使用提示模板嵌入查询字符串。然后，将提示模板以及嵌入的上下文发送到 LLM 以生成最终响应。

```py
# Extract the underlying nodes
nodes = [node.node for node in retrieval_results]

# Create ImageNode instances with valid paths and metadata
image_nodes = []
for n in nodes:
    if "file_path" in n.metadata and n.metadata["file_path"].lower().endswith(('.png', '.jpg')):
        # Add the ImageNode with only path and mimetype as expected by LLM
        image_node = ImageNode(
            image_path=n.metadata["file_path"],
            image_mimetype="image/jpeg" if n.metadata["file_path"].lower().endswith('.jpg') else "image/png"
        )
        image_nodes.append(NodeWithScore(node=image_node))
        logging.info(f"ImageNode created for path: {n.metadata['file_path']}")

logging.info(f"Total ImageNodes prepared for LLM: {len(image_nodes)}")

# Create the context string for the prompt
ctx_str = "nn".join(
    [n.get_content(metadata_mode=MetadataMode.LLM).strip() for n in nodes]
)

# Format the prompt
fmt_prompt = qa_tmpl.format(context_str=ctx_str, query_str=query)

# Use the multimodal LLM to generate a response
llm_response = multimodal_llm.complete(
    prompt=fmt_prompt,
    image_documents=[image_node.node for image_node in image_nodes],  # Pass only ImageNodes with paths
    max_tokens=300
)

# Convert response to text and process it
response_text = llm_response.text  # Extract the actual text content from the LLM response

# Extract the image paths after "Relevant Image Paths:"
image_paths = re.findall(r'Relevant Image Paths:s*(.*)', response_text)
if image_paths:
    # Split the paths by comma if multiple paths are present and strip any extra whitespace
    image_paths = [path.strip() for path in image_paths[0].split(",")]

# Filter out the "Relevant Image Paths" part from the displayed response
filtered_response = re.sub(r'Relevant Image Paths:.*', '', response_text).strip()

display(Markdown(f"**Query**: {query}"))

# Print the filtered response without image paths
display(Markdown(f"{filtered_response}"))

if image_paths!=['']:
    # Plot images using the paths collected in the image_paths array
    display_images(image_paths)
```

以下是 LLM 为上述查询生成的最终（过滤后）响应。

![LLM 生成的最终（过滤后）响应（图片由作者提供）](img/c1768676f4d4bcd464dd099e3d3374f9.png)

LLM 生成的最终（过滤后）响应（图片由作者提供）

这表明嵌入模型成功地将文本嵌入与图像嵌入连接起来，检索到相关结果，然后由 LLM 进一步精炼。

下面显示了更多测试查询的结果。

![木质餐桌和木质椅子的搜索结果（图片由作者提供）](img/d51632b85f274cc37f5f939f6df59143.png)

木质餐桌和木质椅子的搜索结果（图片由作者提供）

![时尚办公桌的搜索结果（图片由作者提供）](img/14cf9b43714f96aeff2a42541e7451af.png)

搜索结果：时尚办公室桌子（作者提供的图像）

![经典、老式床头柜的搜索结果](img/9db8d21fdc229dc3d9bf5da11f4d5437.png)

搜索结果：经典、老式床头柜

现在，让我们测试一下多模态嵌入模型在图像到图像任务上的表现。我们使用一个不同的产品图像（不在目录中）并使用检索器来获取匹配的产品图像。以下代码使用修改后的辅助函数 _display*images* 获取匹配的产品图像。

```py
import matplotlib.pyplot as plt
from PIL import Image
import os

def display_images(input_image_path, matched_image_paths):
    """
    Plot the input image alongside matching images with appropriate labels.
    """
    # Total images to show (input + first match)
    total_images = 1 + len(matched_image_paths)

    # Define the figure size
    plt.figure(figsize=(7, 7))

    # Display the input image
    plt.subplot(1, total_images, 1)
    if os.path.isfile(input_image_path):
        input_image = Image.open(input_image_path)
        plt.imshow(input_image)
        plt.title("Given Image")
        plt.axis("off")

    # Display matching images
    for idx, img_path in enumerate(matched_image_paths):
        if os.path.isfile(img_path):
            matched_image = Image.open(img_path)
            plt.subplot(1, total_images, idx + 2)
            plt.imshow(matched_image)
            plt.title("Match Found")
            plt.axis("off")

    plt.tight_layout()
    plt.show()

# Sample usage with specified paths
input_image_path = 'C:/Users/h02317/Downloads/trial2.png'

retrieval_results = retriever_engine.image_to_image_retrieve(input_image_path)
retrieved_images = []
for res in retrieval_results:
    retrieved_images.append(res.node.metadata["file_path"])

# Call the function to display images side-by-side
display_images(input_image_path, retrieved_images[:2]) 
```

下面展示了输入和输出（匹配）图像的一些结果。

![输入图像和通过多模态检索器检索到的匹配图像（作者提供的图像）](img/38783a33ab6b251c38ec85a0fcff0bb1.png)

输入图像和通过多模态检索器检索到的匹配图像（作者提供的图像）

![输入图像和通过多模态检索器检索到的匹配图像（作者提供的图像）](img/84bfddeafb688a0f215b0b644f0a6017.png)

输入图像和通过多模态检索器检索到的匹配图像（作者提供的图像）

这些结果表明，这个多模态嵌入模型在文本到文本、文本到图像和图像到图像任务上表现出色。这个模型可以进一步探索用于具有大量文档的多模态 RAGs，以增强使用多种数据类型的检索体验。

此外，多模态嵌入模型在多种商业应用中具有很好的潜力，包括个性化推荐、内容审核、跨模态搜索引擎和客户服务自动化。这些模型可以使公司能够开发更丰富的用户体验和更高效的知识检索系统。

* * *

*如果您喜欢这篇文章，请为文章鼓掌，并在 Medium 和/或[LinkedIn](http://www.linkedin.com/in/uakhan80)上关注我* 

### GitHub

对于完整的代码参考，请查看我的仓库：

> [**GitHub – umairalipathan1980/Multimodal-search-with-multimodal-embeddings: 多模态信息…**](https://github.com/umairalipathan1980/Multimodal-search-with-multimodal-embeddings.git)
