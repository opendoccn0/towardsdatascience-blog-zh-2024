# 本周末你可以构建的 5 个 AI 项目（使用 Python）

> 原文：[`towardsdatascience.com/5-ai-projects-you-can-build-this-weekend-with-python-c57724e9c461`](https://towardsdatascience.com/5-ai-projects-you-can-build-this-weekend-with-python-c57724e9c461)

提高你的 AI 技能的最佳方式是通过 **构建项目**。然而，如果你是初学者，确定 *要构建什么* 可能会有点困难。在这里，我分享 5 个你可以快速构建的 AI 项目，分为三个复杂度级别。我将分解实现每个想法的步骤和所需的 Python 库。

* * *

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FtMiQIxSX64c%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DtMiQIxSX64c&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FtMiQIxSX64c%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FtMiQIxSX64c%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DtMiQIxSX64c&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FtMiQIxSX64c%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

初学者在思考项目想法时犯的第一个错误是，从问题“我如何使用这项新技术？”开始。虽然这可以是一个学习新工具的好方法，但还有更好的方法。

好的项目想法始于问题，“我能解决什么问题？”这不仅在与潜在雇主分享时是一个很好的故事，而且解决问题是 **将技术技能转化为价值**的方式。

以下项目都采用了以问题为先的方法。你可以直接采用这些想法并实现它们，或者（更好的方法是）将它们作为解决你个人面临的问题的灵感的来源。

## **1) 简历优化（初学者**）

申请工作时，适应不同的职位描述是一个既有效又耗时的工作部分。虽然几年前自动化这项任务可能是一个高级项目，但今天，随着大型语言模型的出现，这就像一个 [API 调用](https://towardsdatascience.com/cracking-open-the-openai-python-api-230e4cae7971)一样简单。

下面是如何实现这种自动化的分步说明。

1.  创建你简历的 Markdown 版本（注意：ChatGPT 可以为你完成这项工作）。

1.  尝试使用不同的提示模板，将你的 Markdown 简历和职位描述结合起来，输出一份新的 Markdown 格式的简历。

1.  使用 OpenAI 的 Python API 来提示 GPT-4o-mini 动态重写你的简历。

1.  使用 *markdown* 和 *pdfkit* 库（[pdfkit](https://pypi.org/project/pdfkit/)）分别将 [markdown](https://pypi.org/project/Markdown/) 文件转换为 HTML，然后再转换为 PDF。

**库**：[openai](https://pypi.org/project/openai/)，[markdown](https://pypi.org/project/Markdown/)，[pdfkit](https://pypi.org/project/pdfkit/)

虽然我们可以轻松地使用 ChatGPT 来做这个，但用 Python 实现这个的好处是我们可以轻松地扩展这个过程。以下是第 3 步的一些入门代码。

```py
import openai
openai.api_key = "your_sk"

# prompt (assuming md_resume and job_desciption have been defined)
prompt = f"""
I have a resume formatted in Markdown and a job description. 
Please adapt my resume to better align with the job requirements while 
maintaining a professional tone. Tailor my skills, experiences, and 
achievements to highlight the most relevant points for the position. 
Ensure that my resume still reflects my unique qualifications and strengths 
but emphasizes the skills and experiences that match the job description.

### Here is my resume in Markdown:
{md_resume}

### Here is the job description:
{job_desciption}

Please modify the resume to:
- Use keywords and phrases from the job description.
- Adjust the bullet points under each role to emphasize relevant skills and achievements.
- Make sure my experiences are presented in a way that matches the required qualifications.
- Maintain clarity, conciseness, and professionalism throughout.

Return the updated resume in Markdown format.

"""

# make api call
response = openai.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": prompt}
    ], 
    temperature = 0.25
)

# extract response
resume = response.choices[0].message.content
```

注意：ChatGPT 对于编写这样的简短代码片段（和提示）非常有帮助。如果你卡住了，尝试使用第 4 步。

## **2) YouTube 讲座摘要器（入门级）**

虽然我喜欢把技术演讲添加到我的 YouTube “稍后观看”播放列表中，但可能要过一段时间我才会看它们（如果我真的抽出时间的话 😅）。一个可以帮助这个的工具是观看视频并生成包含关键点的简洁摘要的工具。

这里有一种实现方法：

1.  使用正则表达式从视频链接中提取 YouTube 视频 ID

1.  使用视频 ID 通过*[youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/)*)提取转录内容

1.  尝试不同的 ChatGPT 提示，以有效地总结转录内容

1.  使用 OpenAI 的 Python API 自动化这个过程

**库**：[openai](https://pypi.org/project/openai/)，[youtube-transcript-api](https://pypi.org/project/youtube-transcript-api/)

从技术角度来看，这与第一个项目非常相似。然而，一个关键的区别是我们将需要自动提取视频转录内容，然后我们可以将其输入到 LLM 中。

这里有一些入门代码。

```py
import re
from youtube_transcript_api import YouTubeTranscriptApi

youtube_url = "video link here"

# extract video ID with regex
video_id_regex = r'(?:v=|/)([0-9A-Za-z_-]{11}).*'
match = re.search(video_id_regex, youtube_url)

if match:
    return match.group(1)
else:
    return None

# extract transcript
text_list = [transcript[i]['text'] for i in range(len(transcript))]
transcript_text = 'n'.join(text_list)
```

## **3) 自动组织 PDF（中级）**

我的“稍后观看”播放列表并不是我囤积技术信息的唯一地方。另一个缓存是我的桌面，上面布满了（118）篇研究论文。由于手动审查这些论文会非常耗时，让我们看看 AI 如何帮助。

可以构建一个工具，分析我桌面上每个 PDF 的内容，并根据主题将它们组织到文件夹中。[文本嵌入](https://towardsdatascience.com/text-embeddings-classification-and-semantic-search-8291746220be)可以将每篇论文转换成一个密集的向量表示，然后可以使用传统的机器学习算法（如 K-Means）对相似的文章进行聚类。

这里有一个更详细的分解：

1.  使用*[PyMuPDF](https://pypi.org/project/PyMuPDF/)*读取每篇研究文章的摘要

1.  使用*[sentence-transformers](https://pypi.org/project/sentence-transformers/)*库将摘要转换为文本嵌入并将它们存储在 Pandas DataFrame 中

1.  使用 sklearn 中你喜欢的聚类算法根据相似性对嵌入进行分组

1.  为每个聚类创建文件夹并将文件移动到相应的文件夹中。

**库**：[PyMuPDF](https://pypi.org/project/PyMuPDF/)*，_[sentence_transformers](https://pypi.org/project/sentence-transformers/)*，[pandas](https://pypi.org/project/pandas/)，[sklearn](https://pypi.org/project/scikit-learn/)

这个项目的关键步骤是生成[文本嵌入](https://towardsdatascience.com/text-embeddings-classification-and-semantic-search-8291746220be)。以下是一个使用 sentence_transformers 生成的代码片段。

```py
from sentence_transformers import SentenceTransformer

# load embedding model
model = SentenceTransformer("all-MiniLM-L6-v2")

# store abstracts in a list
abstract_list = ["abstract 1", "abstract 2"]

# calculate embeddings
embeddings = model.encode(abstract_list)
```

## **4) 多模态搜索（中级）**

几个月前，我帮助一家公司为一系列技术报告创建了一个基本的[RAG](https://towardsdatascience.com/how-to-improve-llms-with-rag-abdc132f76ac)系统。在搜索此类报告时遇到的挑战之一是，关键信息通常以**图表和图形的形式呈现，而不是文本**。

将这种视觉信息纳入搜索过程的一种方法是通过使用**多模态嵌入模型**在**共享空间中表示文本和图像**。

下面是一个基本的分解：

1.  给定一个 PDF 文件，将其分成几个部分，并使用*[PyMuPDF](https://pypi.org/project/PyMuPDF/)*提取图像。

1.  使用多模态嵌入模型（例如 [nomic-ai/nomic-embed-text-v1.5](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5)）将分块和图像表示为密集向量，并将它们存储在数据框中。

1.  对知识库中的所有 PDF 文件重复此操作。

1.  给定一个用户查询，将其通过用于知识库的相同嵌入模型。

1.  计算查询嵌入与知识库中每个项目的余弦相似度得分。

1.  返回顶级 k 结果。

***库**: [PyMuPDF](https://pypi.org/project/PyMuPDF/), [transformers](https://pypi.org/project/transformers/), [pandas](https://pypi.org/project/pandas/), [sklearn](https://pypi.org/project/scikit-learn/)*

本项目最重要的部分是如何对 PDF 文件进行分块。最简单的方法是使用固定字符数，并在分块之间留有一定的重叠。同时，捕捉每个分块的元数据，如文件名和页码，也是很有帮助的。

下面是一些基本的模板代码来实现这一点（由 ChatGPT 提供）。如果你遇到困难，可以尝试让它提取图像。

```py
import fitz  # PyMuPDF

def extract_text_chunks(pdf_path, chunk_size, overlap_size):
    # Open the PDF file
    pdf_document = fitz.open(pdf_path)
    chunks = []

    # Iterate through each page in the PDF
    for page_num in range(len(pdf_document)):
        page = pdf_document[page_num]
        page_text = page.get_text()

        # Split the text from the current page into chunks with overlap
        start = 0
        while start < len(page_text):
            end = start + chunk_size
            chunk = page_text[start:end]

            # Store the page number with the chunk
            chunks.append((page_num + 1, chunk))
            # Move to the next chunk with the overlap
            start += chunk_size - overlap_size

    return chunks

# Parameters for extraction
pdf_path = "your_file.pdf"
chunk_size = 1000  # Size of each text chunk in characters
overlap_size = 200  # Overlap size in characters

text_chunks = extract_text_chunks_with_page_numbers(pdf_path, chunk_size, overlap_size)

# Display the chunks with page numbers
for i, (page_number, chunk) in enumerate(text_chunks):
    print(f"Chunk {i + 1} (Page {page_number}):n{chunk}n{'-' * 50}")
```

## **5) 知识库 QA（高级）**

在过去的一年里，我帮助了近 100 家企业和个人构建 AI 项目。到目前为止，**人们最常询问的项目**是一个文档问答系统。在先前的项目基础上，我们可以直接实现这一功能。

如果我们已经将文档分块并存储在 DataFrame 中，我们可以将多模态搜索工具转换为多模态 RAG 系统。

下面是步骤：

1.  在知识库（如项目 4 中创建的）中进行搜索。

1.  将用户查询与顶级 k 搜索结果结合，并将它们传递给多模态模型。

1.  为 QA 系统创建一个简单的 Gradio 用户界面。

***库***: *[PyMuPDF](https://pypi.org/project/PyMuPDF/), [transformers](https://pypi.org/project/transformers/), [pandas](https://pypi.org/project/pandas/), [sklearn](https://pypi.org/project/scikit-learn/)*, *[together](https://pypi.org/project/together/)/[openai](https://pypi.org/project/openai/), [Gradio](https://pypi.org/project/gradio/)*

*注意：Llama 3.2 Vision 通过 Together AI 的 API 免费使用至 2025*

本项目本质上结合了项目 2 和 4。然而，它包括了用户界面的基本组件。为此，我们可以使用像**Gradio**这样的仪表板工具，它**允许我们用几行代码创建聊天 UI**。

这里有一个例子片段，改编自 Gradio 的[文档](https://www.gradio.app/guides/creating-a-chatbot-fast#add-multimodal-capability-to-your-chatbot)，展示了如何做到这一点。

```py
import gradio as gr
import time

def generate_response(message, history):
    """
        Your code for generating a response
    """
    return response

demo = gr.ChatInterface(
    fn=generate_response, 
    examples=[{"text": "Hello", "files": []}], 
    title="Echo Bot", 
    multimodal=True)

demo.launch()
```

## **接下来是什么？**

感谢像 ChatGPT 和[Cursor](https://www.cursor.com/)这样的工具，**现在构建 AI 项目变得从未如此之快**。过去几小时（如果不是几天）才能解决的问题，现在只需几分钟，借助高级编码助手就能解决。

我的临别忠告是利用这些工具**更快地学习**，并在你的项目选择中**大胆尝试**。对于项目，找到问题，并将实施时间限制在周末。

在评论区留下你的问题 :) 

* * *

我将举办一个（免费）的现场研讨会，主题是**如何构建项目 1 - 简历优化器**。👉 **[了解更多](https://maven.com/p/ba0e76/how-to-build-a-resume-optimizer-with-ai?utm_medium=ll_share_link&utm_source=instructor)**
