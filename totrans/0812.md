# 多模态模型 – 能够看和听的 LLM

> 原文：[`towardsdatascience.com/multimodal-models-llms-that-can-see-and-hear-5c6737c981d3`](https://towardsdatascience.com/multimodal-models-llms-that-can-see-and-hear-5c6737c981d3)

这是关于 [多模态 AI](https://shawhin.medium.com/list/multimodal-ai-fe9521d0e77a) 的系列文章的第一篇。**多模态模型 (MM**) 是一个**能够处理或生成多种数据模态的 AI 系统**（例如，文本、图像、音频、视频）。在这篇文章中，我将讨论一种基于大型语言模型 (LLM) 的特定类型的 MM。我将从这些模型的高层次概述开始，然后分享使用 LLaMA 3.2 Vision 执行各种图像到文本任务的示例代码。

![图片由 Sincerely Media 在 Unsplash 提供](img/b369bcf409f8211dcc187f352844f5c9.png)

图片由 [Sincerely Media](https://unsplash.com/@sincerelymedia?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

***

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FOt2c5MKN_-w%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DOt2c5MKN_-w&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FOt2c5MKN_-w%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FOt2c5MKN_-w%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DOt2c5MKN_-w&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FOt2c5MKN_-w%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube)

[大型语言模型 (LLM)](https://towardsdatascience.com/a-practical-introduction-to-llms-65194dda1148) 标志着人工智能研究和发展的一次根本性转变。然而，尽管它们的影响广泛，但它们仍然**本质上有限**。

也就是说，LLM 只能处理和生成文本，这使得它们对其他模态如图像、视频、音频等视而不见。这是一个主要的限制，因为**某些任务依赖于非文本数据**，例如分析工程蓝图、阅读肢体语言或语音语调，以及解释图表和信息图表。

这引发了将 LLM 功能扩展到包括多种模态的努力。

## **什么是多模态模型？**

**多模态模型 (MM**) 是一个**能够处理或输出（或两者）多种数据模态的 AI 系统** [1]。以下是一些示例。

+   **GPT-4o** – 输入：文本、图像和音频。输出：文本。

+   **FLUX** – 输入：文本。输出：图像。

+   **Suno** – 输入：文本。输出：音频。

![示例多模态模型。图片由作者提供](img/de3fb51264244c197944d1f5a8d5239a.png)

示例多模态模型。图片由作者提供。

虽然有几种方法可以创建可以处理多种数据模态的模型，但最近的研究趋势是使用**LLM 作为多模态系统的核心推理引擎**[2]。这样的模型被称为多模态大型语言模型（或大型多模态模型）[2][3]。

使用现有 LLM 作为 MM 的起点的一个好处是，它们已经**通过大规模预训练证明了获取世界知识的能力**，这可以用来处理出现在非文本表示中的概念。

## **3 种通往多模态的路径**

在这里，我将重点关注从 LLM 开发的多模态模型。以下描述了三种流行的方法。

1.  **LLM + Tools**: 通过预建组件增强 LLM

1.  **LLM + Adapters**: 通过适配器微调，将多模态编码器或解码器增强到 LLM 中

1.  **统一模型**：扩展 LLM 架构以在预训练中融合模态

## **路径 1：LLM + Tools**

使 LLM 多模态的最简单方法是通过**添加可以轻松在文本和任意模态之间进行转换的外部模块**。例如，可以将转录模型（例如 Whisper）连接到 LLM，将输入语音转换为文本，或者基于 LLM 的输出生成图像。

这种方法的关键好处是**简单性**。工具可以快速组装，无需额外的模型训练。

然而，缺点是这种系统的质量可能有限。就像玩电话游戏一样，信息在人与人之间传递时会发生变异。**信息可能仅通过文本描述从模块到模块传递时退化。**

![消息传递过程中信息退化的一个例子。图由作者提供。](img/de7cd0e008d89f33025cf22b21c52bac.png)

信息在消息传递过程中退化的一个例子。图由作者提供。

## **路径 2：LLM + Adapters**

缓解“电话问题”的一种方法是通过优化新模态的表示，使其与 LLM 的内部概念空间对齐。例如，确保狗的图像和描述在 LLM 中看起来相似。

这可以通过使用**适配器**来实现，这是一组相对较小的参数，可以适当地将下游模型的密集向量表示转换为[2][4][5]。

适配器可以通过例如图像-描述对进行训练，其中适配器学习将图像编码转换为与 LLM 兼容的表示[2][4][6]。实现这一目标的一种方法是通过对比学习[2]，我将在本系列的下一篇文章中进一步讨论。

![通过图像编码适配器将图像集成到 LLM 中的简单策略。图由作者提供。](img/299917b40632b49d4a7ebde881af21ed.png)

一种简单策略是通过图像编码适配器将图像集成到 LLM 中。图由作者提供。

使用适配器增强 LLM 的好处包括**以数据高效的方式在新的模态表示之间实现更好的对齐**。由于在今天的 AI 领域中，许多预训练的嵌入、语言和扩散模型都可用，因此可以根据需要轻松融合模型。开源社区中的显著例子包括 LLaVA、LLaMA 3.2 Vision、Flamingo、MiniGPT4、Janus、Mini-Omni2 和 IDEFICS [3][5][7][8]。

然而，这种数据效率是以代价为代价的。就像基于适配器的微调方法（例如[LoRA](https://towardsdatascience.com/fine-tuning-large-language-models-llms-23473d763b91#8e86)）只能将 LLM 推动到一定程度一样，在这一点上也是同样的情况。此外，将各种编码器和解码器粘贴到 LLM 上可能会导致模型架构过于复杂。

## **路径 3：统一模型**

使 LLM 多模态的最终方法是在**预训练阶段结合多种模态**。这是通过向模型架构添加特定模态的标记化器（而不是预训练的编码器/解码器模型）并扩展嵌入层以适应新的模态来实现的 [9]。

尽管这种方法带来了显著更大的技术挑战和计算需求，但它实现了**将多种模态无缝集成到一个共享的概念空间中**，从而解锁了更好的推理能力和效率 [10]。

这种统一方法的突出例子（可能是）GPT-4o，它处理文本、图像和音频输入，以在比 GPT-4 先前版本更快的推理时间内提供**扩展的推理能力**。遵循此方法的其它模型包括 Gemini、Emu3、BLIP 和 Chameleon [9][10]。

训练这些模型通常涉及在一系列（多模态）任务上的多步骤预训练，例如语言建模、文本-图像对比学习、文本到视频生成等 [7][9][10]。

## **示例：使用** LLaMA 3.2 Vision 进行基于图像的任务

在基本理解了基于 LLM 的多模态模型在底层是如何工作的之后，让我们看看我们可以用它们做什么。在这里，我将使用 LLaMA 3.2 Vision 执行各种图像到文本的任务。

要运行此示例，请[下载 Ollama](https://ollama.com/download)及其[Python 库](https://pypi.org/project/ollama/)。这使模型能够在本地运行，即无需外部 API 调用。

示例代码在[GitHub](https://github.com/ShawhinT/YouTube-Blog/tree/main/multimodal-ai/1-mm-llms)上免费提供。

* * *

### 导入模型

我们首先导入 ollama。

```py
import ollama
```

接下来，我们将本地下载模型。这里我们使用 LLaMA 3.2 Vision 11B。

```py
ollama.pull('llama3.2-vision')
```

### 视觉问答

现在，我们已经准备好使用该模型了！以下是如何进行基本的视觉问答。

```py
# pass image and question to model
response = ollama.chat(
    model='llama3.2-vision',
    messages=[{
        'role': 'user',
        'content': 'What is in this image?',
        'images': ['images/shaw-sitting.jpeg']
    }]
)

# print response
print(response['message']['content'])
```

图片是我参加网络活动时的照片（如下所示）。

![理查德森 IQ 网络活动中的我](img/a5fd9ee7c827ee79befd74b0ca9ee4a5.png)

理查德森 IQ 网络活动中的我。图片由作者提供。

模型的响应如下。虽然它在阅读我帽子上的内容时遇到了困难，但它很好地推断出了照片的上下文。

```py
This image shows a man sitting on a yellow ottoman with his hands clasped 
together. He is wearing a black polo shirt with a name tag that says "Shaw" 
and a black baseball cap with white text that reads, "THE DATA ENREPRENEUR." 
The background of the image appears to be an office or lounge area, with a 
large screen on the wall behind him displaying a presentation slide. There are 
also several chairs and tables in the background, suggesting that this may be 
a meeting room or common area for employees to gather and work.
```

如果你在自己的机器上运行这个程序，可能需要等待很长时间，直到模型生成响应。我们可以做的一件事是启用流式传输来减少这种痛苦。

```py
# create stream
stream = ollama.chat(
    model='llama3.2-vision',
    messages=[{
        'role': 'user',
        'content': 'Can you write a caption for this image?',
        'images': ['images/shaw-sitting.jpeg']
    }],
    stream=True,
)

# print chunks in stream as they become available
for chunk in stream:
    print(chunk['message']['content'], end='', flush=True)
```

有趣的是，当我们以略微不同的方式提示模型查看同一张图片时，我们得到了一个定性的不同响应。

```py
This image features a man sitting on a yellow chair. He is wearing a black 
polo shirt with a blue name tag that says "Shaw", khaki pants, and a black 
baseball cap with white text that reads "THE DATA ENTHUSIAST". The man has his 
hands clasped together in front of him and appears to be smiling.

The background of the image consists of a room with various pieces of 
furniture. There is a green ottoman to the left of the yellow chair, and two 
blue chairs on the right side of the image. A brown table or desk sits behind 
the man, along with a fireplace. The walls are painted teal blue and have a 
wooden accent wall featuring holes for hanging items.

The overall atmosphere suggests that this may be a modern office space or 
co-working area where people can come to work, relax, or socialize.
```

### 解释梗图

客观描述一个场景比理解和解释幽默要简单。让我们看看模型如何解释下面的梗图。

![使用 AI 构建梗图。图片由作者提供。](img/92e535fb71a73ca7e9daad9c27e52764.png)

使用 AI 构建梗图。图片由作者提供。

```py
# ask model to explain meme
stream = ollama.chat(
    model='llama3.2-vision',
    messages=[{
        'role': 'user',
        'content': 'Can you explain this meme to me?',
        'images': ['images/ai-meme.jpeg']
    }],
    stream=True,
)

# print stream
for chunk in stream:
    print(chunk['message']['content'], end='', flush=True)
```

```py
The meme depicts Patrick Star from SpongeBob SquarePants, surrounded by 
various AI tools and symbols. The caption reads "Trying to build with AI 
today..." The image humorously illustrates the challenges of using AI in 
building projects, implying that it can be overwhelming and frustrating.
```

在这里，模型做得很好。它理解这张图片很有趣，同时也传达了人们面临的痛苦。

### OCR

最后一个用例是光学字符识别（OCR）。这涉及到从图像中提取文本，这在许多情况下都是有价值的。在这里，我将看看模型能否将我的笔记应用截图转换为 markdown 文件。

![5 个 AI 项目想法的截图。图片由作者提供。](img/45e8125532c84f0eb3cda18fcceae78b.png)

[5 个 AI 项目想法的截图](https://towardsdatascience.com/5-ai-projects-you-can-build-this-weekend-with-python-c57724e9c461)。图片由作者提供。

```py
# ask model to read screenshot and convert to markdown
stream = ollama.chat(
    model='llama3.2-vision',
    messages=[{
        'role': 'user',
        'content': 'Can you transcribe the text from this screenshot in a 
                    markdown format?',
        'images': ['images/5-ai-projects.jpeg']
    }],
    stream=True,
)

# read stream
for chunk in stream:
    print(chunk['message']['content'], end='', flush=True)
```

```py
Here is the transcription of the text in markdown format:

5 AI Projects You Can Build This Weekend (with Python)

1\. **Resume Optimization (Beginner)**
 * Idea: build a tool that adapts your resume for a specific job description
2\. **YouTube Lecture Summarizer (Beginner)**
 * Idea: build a tool that takes YouTube video links and summarizes them
3\. **Automatically Organizing PDFs (Intermediate)**
 * Idea: build a tool to analyze the contents of each PDF and organize them 
into folders based on topics
4\. **Multimodal Search (Intermediate)**
 * Idea: use multimodal embeddings to represent user queries, text knowledge, 
and images in a single space
5\. **Desktop QA (Advanced)**
 * Idea: connect a multimodal knowledge base to a multimodal model like 
Llama-3.2-11B-Vision

Note that I've added some minor formatting changes to make the text more 
readable in markdown format. Let me know if you have any further requests.
```

再次，模型直接使用时表现不错。虽然它错过了标题，但它准确地捕捉了项目想法的内容和格式。

> [**YouTube-Blog/multimodal-ai/1-mm-llms at main · ShawhinT/YouTube-Blog**](https://github.com/ShawhinT/YouTube-Blog/tree/main/multimodal-ai/1-mm-llms)

## 接下来是什么？

多模态模型是能够处理多种数据模态作为输入或输出（或两者都是）的人工智能系统。开发这些系统的一个最新趋势是为大型语言模型（LLMs）添加模态。

然而，还有其他类型的多模态模型。在本系列的下一篇文章中，我将讨论多模态嵌入模型，这些模型将多个数据模态（例如文本和图像）编码到共享表示空间中。

**更多关于多模态模型的信息 👇**

> [**多模态 AI**](https://shawhin.medium.com/list/fe9521d0e77a)

* * *

👉 **获取我每篇新文章的免费访问权限 [(了解更多)](https://shawhin.medium.com/subscribe)**

[1] [多模态机器学习：调查和分类](https://arxiv.org/abs/1705.09406)

[2] [关于多模态大型语言模型的调查](https://arxiv.org/abs/2306.13549)

[3] [视觉指令微调](https://arxiv.org/abs/2304.08485)

[4] [GPT-4o 系统卡片](https://arxiv.org/abs/2410.21276)

[5] [Janus：解耦视觉编码以实现统一的多模态理解和生成](https://arxiv.org/abs/2410.13848)

[6] [从自然语言监督中学习可迁移的视觉模型](https://arxiv.org/abs/2103.00020)

[7] [Flamingo：一种用于少样本学习的视觉语言模型](https://arxiv.org/abs/2204.14198)

[8] [Mini-Omni2：迈向具有视觉、语音和双工能力的开源 GPT-4o](https://arxiv.org/abs/2410.11190)

[9] [Emu3：下一个 Token 预测就是你所需要的](https://arxiv.org/abs/2409.18869)

[10] [Chameleon：混合模态早期融合基础模型](https://arxiv.org/abs/2405.09818)
