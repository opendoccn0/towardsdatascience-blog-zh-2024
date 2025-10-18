# 为什么基于位置的块分割在 RAG 中会导致性能不佳？

> 原文：[`towardsdatascience.com/semantic-chunking-for-rag-35b7675ffafd`](https://towardsdatascience.com/semantic-chunking-for-rag-35b7675ffafd)

邻近的元素仍然可能不同。

语言模型有一个上下文限制。对于较新的 OpenAI 模型，这个限制大约是 128k 个 token，大约 80k 个英文单词。这听起来可能对于大多数用例已经足够大了。然而，大型生产级应用通常需要引用超过 80k 个单词，更不用说图像、表格和其他非结构化信息了。

即使我们在上下文窗口中打包更多的不相关信息，LLM 的性能也会显著下降。

这就是 RAG 发挥作用的地方。RAG 从嵌入的源中检索相关信息，并将其作为上下文传递给 LLM。为了检索“相关信息”，我们应该将文档分割成块。因此，块分割在 RAG 管道中起着至关重要的作用。

块分割有助于 RAG 检索大型文档的特定部分。然而，块分割策略的微小变化可能会显著影响 LLM 生成的响应。

> [**如何使用查询路由构建有用的 RAGs**](https://towardsdatascience.com/rags-with-query-routing-5552e4e41c54)

分割文档有许多不同的方法。为了深入了解不同的块分割技术，我建议阅读汉·HELOIR，博士 ☕️的[最新文章](https://towardsdatascience.com/the-art-of-chunking-boosting-ai-performance-in-rag-architectures-acdbdb8bdc2b)。

在这篇文章中，我们将主要讨论两种特定的技术——最受欢迎的递归字符分割技术和语义文本分割。我相信语义分割被低估了，我们将找出原因。

## 广泛使用的块分割技术

递归字符分割是一种流行的块分割技术。它是一行代码，可以提供一些不错的结果。为什么人们会讨厌它？

```py
from langchain.text_splitter import RecursiveCharacterTextSplitter

text = """
Hydroponics is an intelligent way to grow veggies indoors or in small spaces. In hydroponics, plants are grown without soil, using only a substrate and nutrient solution. The global population is rising fast, and there needs to be more space to produce food for everyone. Besides, transporting food for long distances involves lots of issues. You can grow leafy greens, herbs, tomatoes, and cucumbers with hydroponics. 
"""

rc_splits = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    chunk_size=20, chunk_overlap=2
).split_text(text)

for split in rc_splits:
    print(split)
    print("n"*2 + "="*80 + "n"*2)
```

上述代码将在屏幕上按如下方式打印分割：

```py
================================================================================

In hydroponics, plants are grown without soil, using only a substrate and nutrient solution. The

================================================================================

The global population is rising fast, and there needs to be more space to produce food for everyone.

================================================================================

everyone. Besides, transporting food for long distances involves lots of issues. You can grow leafy

================================================================================

leafy greens, herbs, tomatoes, and cucumbers with hydroponics.

================================================================================
```

然而，递归字符分割在准确表示信息方面的能力有时会不足。为了理解这一点，首先，让我们谈谈递归字符分割是如何工作的。

递归字符分割器在等长的 token 处分割文本。然而，当存在逻辑边界时，如句号（.）、问号（?）或感叹号（!），它也会分割文本。由于固定长度分割，它可能无法捕获块应该拥有的整个主题。因此，使用窗口分割是有帮助的。也就是说，将每个块的起始点滑动到上一个分割的末尾之前一点。这会在块之间创建重叠。

这就是具有 20 个块大小和 2 个重叠窗口的递归字符分割器如何分割文本：

![递归字符分割 - 图像由作者提供](img/4d89b5ae624440e71a9919af8d291a99.png)

递归字符分割 - 图像由作者提供。

注意，这些块本身不一定有意义。以最后一个块为例。“叶菜类蔬菜、香草、番茄和黄瓜，采用水培。”就没有意义。

在实际应用中，你会选择较大的块大小，例如 1000。你也可以选择一个较大的重叠大小，例如 100，以包含尽可能多的句子。尽管如此，你可能无法将每个相关的句子一起捕获。

此外，相邻的两个句子根本不需要有任何关系。它们可能涉及两个不同的事物，即使它们在同一段落中。

因此，你必须了解你要分割的文本的语言学特性，以达到完美的块大小和重叠大小。这并不总是可能的。即使如此，你也只是在优化平均长度。你的分割可能仍然包含部分句子，与同一主题无关的句子，或者没有完全捕捉到主题。

这就是语义分割派上用场的地方。

简要说明。尽管在这篇文章中，我提倡使用语义分割，但我在我的一些项目中广泛使用了递归字符分割。这是因为它既简单又经济，如果你花点时间调整参数，就足够准确。

> [**5 种经过验证的查询翻译技术，以提升你的 RAG 性能**](https://towardsdatascience.com/5-proven-query-translation-techniques-to-boost-your-rag-performance-47db12efe971)

## 语义文本分割

两个连续的句子可能没有关系。在语义意义发生显著变化的地方分割文本更有意义。

语义文本分割不依赖于固定的标记大小。它是一种基于文本意义的更系统的方法来分割文本。除非我们指定最大值，否则块的大小可以变化。并且它包含完整的句子。

由于语义分割将文本分割成具有独特意义的块，并且包含完整的句子，因此通常不需要滑动窗口。

如果我们使用语义分割，同样的例子看起来会是这样。

![语义文本分割 - 图片由作者提供.](img/39aa8f4b47e608fe0899112ec425976d.png)

语义文本分割 – 图片由作者提供。

就我所知，没有现成的语义分割包，因此我们需要自己实现它。但这也是一个很好的机会来掌握概念并相应地进行修改。

这里是分割文档时涉及的步骤。但你可以进行修改，并以一千种其他方式完成它。

### 步骤一：将文本分割成句子/从一些初始块开始

语义分割是通过添加后续句子直到下一句的意义发生显著变化来工作的。为此，我们需要将文本分解成句子。

你可以通过许多方式做到这一点。一个简单的正则表达式分割就可以完成任务。如果不可以，你可以使用 NLTK 或 huggingface transformer 等工具进行高级使用。

```py
sentences = re.split(r"(?<=[.?!])s+", text)
initial_chunks = [
    {"chunk": str(sentence), "index": i} for i, sentence in enumerate(sentences)
]
```

此外，为了存储关于每个句子的额外信息，我们将其设置为字典列表而不是字符串列表。

### 步骤 II：将重叠的句子与片段结合

这是一个可选但很有帮助的步骤。语义分割可以与相邻的句子一起工作得更好，这些句子也被考虑用于相似度计算。但这是基于句子语义意义进行分组。在递归文本分割中并非如此，最终的片段也包含重叠的片段。

```py
# Function to combine chunks with overlapping sentences
def combine_chunks(chunks):
    for i in range(len(chunks)):
        combined_chunk = ""

        if i > 0:
            combined_chunk += chunks[i - 1]["chunk"]

        combined_chunk += chunks[i]["chunk"]

        if i < len(chunks) - 1:
            combined_chunk += chunks[i + 1]["chunk"]

        chunks[i]["combined_chunk"] = combined_chunk

    return chunks

# Combine chunks
combined_chunks = combine_chunks(initial_chunks)
```

### 步骤 III：创建每个句子/组合句子的嵌入

下一步是为我们的句子创建嵌入。如果你正在使用可选步骤 II，即句子组合，你可以使用这个字段进行嵌入。

对于嵌入，我正在使用 OpenAI 的嵌入模型，但你也可以使用你选择的任何嵌入模型。

```py
# Embed the combined chunks
chunk_embeddings = embeddings.embed_documents(
    [chunk["combined_chunk"] for chunk in combined_chunks]

    # If you haven't created combined_chunk, use the following.
    # [chunk["chunk"] for chunk in combined_chunks]
)

# Add embeddings to chunks
for i, chunk in enumerate(combined_chunks):
    chunk["embedding"] = chunk_embeddings[i]
```

我们将嵌入附加到片段上。由于我们将 initial_chunks 设置为字典列表，这很容易做到。

### 步骤 IV：计算片段之间的语义距离

下一个且最重要的步骤是计算距离。在之前的步骤中，我们已经创建了句子的向量表示。现在我们可以计算它们之间的余弦**相似度**。这将是一个介于 0 和 1 之间的数字。我们可以从这个数字中减去 1 来得到**距离**。

我们还在我们的 initial_chunks 列表中的每个片段中存储了到下一个句子的距离。

```py
def calculate_cosine_distances(chunks):
    distances = []
    for i in range(len(chunks) - 1):
        current_embedding = chunks[i]["embedding"]
        next_embedding = chunks[i + 1]["embedding"]

        similarity = cosine_similarity([current_embedding], [next_embedding])[0][0]
        distance = 1 - similarity

        distances.append(distance)
        chunks[i]["distance_to_next"] = distance

    return distances

# Calculate cosine distances
distances = calculate_cosine_distances(combined_chunks) 
```

上述代码计算了每个片段与其下一个片段之间的距离。现在我们可以在距离出现尖峰的地方分割片段。

### 步骤 V：找到距离下一个片段有尖峰的片段索引

找到尖峰很容易。我们可以使用 Numpy 的百分位数计算器来找到 threshold_value 并获取距离超过阈值的索引。

```py
import numpy as np

threshold_percentile = 90

threshold_value = np.percentile(cosine_distances, threshold_percentile)

crossing_points = [
    i for i, distance in enumerate(distances) if distance > threshold_value
]

len(crossing_points)

>> 5
```

一个好主意是可视化这些片段。下面的代码使用 seaborn 图表来显示这些片段。

```py
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np

def visualize_cosine_distances_with_thresholds_multicolored(
    cosine_distances, threshold_percentile=90
):
    # Calculate the threshold value based on the percentile
    threshold_value = np.percentile(cosine_distances, threshold_percentile)

    # Identify the points where the cosine distance crosses the threshold
    crossing_points = [0]  # Start with the first segment beginning at index 0

    crossing_points += [
        i
        for i, distance in enumerate(cosine_distances)
        if distance > threshold_value
    ]

    crossing_points.append(
        len(cosine_distances)
    )  # Ensure the last segment goes to the end

    # Set up the plot
    plt.figure(figsize=(14, 6))
    sns.set(style="white")  # Change to white to turn off gridlines

    # Plot the cosine distances
    sns.lineplot(
        x=range(len(cosine_distances)),
        y=cosine_distances,
        color="blue",
        label="Cosine Distance",
    )

    # Plot the threshold line
    plt.axhline(
        y=threshold_value,
        color="red",
        linestyle="--",
        label=f"{threshold_percentile}th Percentile Threshold",
    )

    # Highlight segments between threshold crossings with different colors
    colors = sns.color_palette(
        "hsv", len(crossing_points) - 1
    )  # Use a color palette for segments
    for i in range(len(crossing_points) - 1):
        plt.axvspan(
            crossing_points[i], crossing_points[i + 1], color=colors[i], alpha=0.3
        )

    # Add labels and title
    plt.title(
        "Cosine Distances Between Segments with Multicolored Threshold Highlighting"
    )
    plt.xlabel("Segment Index")
    plt.ylabel("Cosine Distance")
    plt.legend()

    # Adjust the x-axis limits to remove extra space
    plt.xlim(0, len(cosine_distances) - 1)

    # Display the plot
    plt.show()

    return crossing_points

# Example usage with cosine_distances and threshold_percentile
crossing_poings = visualize_cosine_distances_with_thresholds_multicolored(
    distances, threshold_percentile=bp_threashold
)
```

执行上述操作将生成如下所示的说明性图表：

![Seaborn 图表用于说明语义片段化 - 图片由作者提供.](img/e368d8330be83d80b4dbfa7b29991173.png)

Seaborn 图表用于说明语义片段化 - 图片由作者提供。

> [**高级递归和后续检索技术，以实现更好的 RAG**](https://towardsdatascience.com/advanced-retrieval-techniques-for-better-rags-c53e1b03c183)

## 将所有内容整合在一起

我们已经通过五个步骤创建了文本的语义片段。这无疑比递归字符分割的代码要多得多。但它也带来了其自身的优势。

让我们看看这两种方法在片段化方面的效果。我创建了一个关于人工智能益处的合成段落来阐述我的观点。以下是两种方法分割文本的方式。

原文：

```py
 Artificial intelligence is transforming various fields, from healthcare, where it enables early diagnosis and personalized treatments, to education, where AI tailors learning experiences to individual needs. In sustainability, AI helps optimize farming, reduce waste, and combat climate change through advanced predictions and resource management. Businesses are leveraging AI not just for automation but also to enhance decision-making and free up human creativity. AI is even making a mark in the creative arts, blending technology with artistic expression in new ways. While challenges exist, by focusing on ethical use, AI can amplify human abilities, improve our lives, and shape a smarter, more connected future.
```

递归字符分割：

```py
Artificial intelligence is transforming various fields, from healthcare, where it enables early diagnosis and personalized treatments, to education, where AI tailors learning experiences to individual needs. In sustainability, AI helps optimize farming, reduce waste, and combat climate change through

================================================================================

and combat climate change through advanced predictions and resource management. Businesses are leveraging AI not just for automation but also to enhance decision-making and free up human creativity. AI is even making a mark in the creative arts, blending technology with artistic expression in

================================================================================

technology with artistic expression in new ways. While challenges exist, by focusing on ethical use, AI can amplify human abilities, improve our lives, and shape a smarter, more connected future.

================================================================================
```

如你所见，递归分割在句子中间进行，而且通常每个片段后面没有单一的主题。让我们看看语义分割是如何做到这一点的。

语义分割：

```py
Artificial intelligence is transforming various fields, from healthcare, where it enables early diagnosis and personalized treatments, to education, where AI tailors learning experiences to individual needs.In sustainability, AI helps optimize farming, reduce waste, and combat climate change through advanced predictions and resource management.

================================================================================

Businesses are leveraging AI not just for automation but also to enhance decision-making and free up human creativity.AI is even making a mark in the creative arts, blending technology with artistic expression in new ways.While challenges exist, by focusing on ethical use, AI can amplify human abilities, improve our lives, and shape a smarter, more connected future.

================================================================================
```

语义分割只有两个块，句子都是完整的。第一个块讨论了由 AI 和可持续性转变的各种领域。第二个块讨论了 AI 如何转变商业。

与基于位置的、无意义的块划分相比，这更可取。然而，这里有一个需要注意的地方，那就是语义分割需要更大的文本来进行分割。这是因为当有更多数据点时，计算第 n 百分位数会更有意义。但是，我猜 RAG 应用通常有大量的文本，因此，语义分割更为合适。

## 最后的想法

递归字符分割是许多人的首选策略。它易于思考和实现。毕竟，它只是一行代码。

我必须承认，递归字符分割在大多数情况下都工作得很好。然而，它创建有意义的块的能力非常有限。你必须调整块大小和重叠参数以找到最佳平衡点。此外，如果你有多个来源，你可能每次都需要这样做。

语义块划分系统地分割文本，因此你不必担心参数。当然，你需要设置阈值百分位数，但你很少会遇到这个问题。语义块划分会将你的文本分割成有意义的段落。

关于语义块划分的一个考虑因素是过度使用嵌入 API。你需要注意与嵌入相关的成本。

在递归字符分割中，你机械地分割块，然后进行嵌入。在语义分割中，你将每个初始块嵌入以计算距离并创建实际的块。在将实际的块存储在向量存储中之后，你还需要再次将它们嵌入。

* * *

*感谢阅读，朋友！在**[LinkedIn](https://www.linkedin.com/in/thuwarakesh/)**、**[Twitter](https://twitter.com/Thuwarakesh)**和**[Medium](https://thuwarakesh.medium.com/)**上向我打招呼。*
