# 如何在 RAGs 的块分割中实现接近人类水平的性能

> 原文：[`towardsdatascience.com/agentic-chunking-for-rags-091beccd94b1`](https://towardsdatascience.com/agentic-chunking-for-rags-091beccd94b1)

好的块能做出好的 RAGs。

块分割、嵌入和索引是 RAGs 的关键方面。使用适当的块分割技术的 RAG 应用程序在输出质量和速度方面表现良好。

在构建大型语言模型（LLM）管道时，我们使用不同的策略来分割文本。递归字符分割是最流行的技术。它使用固定标记长度的滑动窗口方法。然而，这种方法并不能保证它可以在其窗口大小内充分包含一个主题。此外，还有风险，即部分上下文会落入不同的块中。

我还喜欢另一种技术，那就是语义分割。语义分割会在两个连续句子之间有显著变化时打断文本。它没有长度限制。因此，它可以包含很多句子，或者非常少的句子。但它更有可能更准确地捕捉到不同的主题。

即使是语义分割方法也有问题。

> 如果远离彼此的句子在意义上更接近，会怎样？

语义分割未能解决这个问题。如果有人谈论政治，突然谈论气候变化，然后又回到谈论政治，语义分割可能会创建三个块。如果你或我手动分割，我们只会创建两个块——一个用于政治，另一个用于气候变化。

如果你想了解我们如何在 Python 中实现语义分割，这里有一篇我最近写的关于这个主题的文章。

> [**为什么基于位置的块分割会导致 RAGs 性能不佳？**](https://towardsdatascience.com/semantic-chunking-for-rag-35b7675ffafd)

我们的大多数自发思维都是这样的。我们在不同的方向上转变，然后又回到主题。因此，分割这样的文档不可避免地需要更智能的方法。

如果你试图嵌入人们说话的记录、播客，或者在你事先不知道内容的情况下做出有根据的假设，递归字符分割和语义分割都不会有所帮助。

这就是为什么我们需要一种代理分割方法。一个能够像我们一样行动并更积极地创建块的代理。

## 代理块分割是如何工作的？

> 在代理块分割中，一个大型语言模型（LLM）会处理段落中的每一句话，并将其分配到具有相似句子的块中，如果没有匹配的块，则会创建一个新块。

我们使用代理块分割来解决递归字符分割和语义分割的局限性。它之所以有效，是因为它不是依赖于固定的标记长度或语义意义的改变，而是积极地评估每一句话并将其分配到块中。正因为如此，代理块分割可以将文档中相隔甚远的两个相关句子分组。

但为了使这可行，这两个句子必须是独立的完整句子。考虑以下例子。

> 1969 年 7 月 20 日，宇航员尼尔·阿姆斯特朗在月球上行走。他正在领导 NASA 的阿波罗 11 号任务。阿姆斯特朗著名地说：“这是人类迈出的一小步，却是人类的一大步”，当他踏上月球表面时。

在代理块化中，传递给代理的句子没有上下文信息。在上面的段落中，第二句话“他正在领导 NASA 的阿波罗 11 号任务”并没有引用其前面的句子。因此，LLM 无法确定这个句子中的“他”指的是谁。因此，这个段落应该转换成以下类似的内容。

> 1969 年 7 月 20 日，宇航员尼尔·阿姆斯特朗在月球上行走。
> 
> 尼尔·阿姆斯特朗正在领导 NASA 的阿波罗 11 号任务。
> 
> 尼尔·阿姆斯特朗著名地说：“这是人类迈出的一小步，却是人类的一大步”，当他踏上月球表面时。

这个过程通常被称为 *命题化*。

现在，LLM 可以逐句检查并分配给一个块或创建一个新块，如果它不相关的话。这是可能的，因为每一句话都有一个主题。

## 实现代理块化

现在，我们大致了解了代理块化是如何工作的。我们还知道，句子需要被命题化才能使其工作。

然而，实现这一目标的方法有很多种；没有哪个单一包能为我们完成所有工作。

我经常使用**[Greg Kamradt 的 GitHub 仓库](https://github.com/FullStackRetrieval-com/RetrievalTutorials/tree/d2da20552446179779c74ccc9e232e77ba981659)**。但 Greg 的代码只是实现代理分割的成千上万种方法之一。如果你对块化技术感兴趣，Greg 创建了一个优秀的教程。我敦促你在这里查看[这里](https://youtu.be/8OJC21T2SL4?si=MqtsqGvmIcIkzfXr)。

在我们深入实施步骤之前，这是我们的初始设置。

让我们从命题化开始。

### *命题化文本*

如我们现在所理解的命题化，我们可以创建自己的提示，让 LLM 为我们完成这项工作。幸运的是，一个[优秀的提示](https://smith.langchain.com/hub/wfh/proposal-indexing?organizationId=65e2223e-316a-5256-b012-5033801a97fa)托管在 Langchain 中心。

让我们提取提示模板，创建一个 LLM 链，并对其进行测试。

```py
obj = hub.pull("wfh/proposal-indexing")

# You can explore the prompt template behind this by running the following:
# obj.get_prompts()[0].messages[0].prompt.template

llm = ChatOpenAI(model="gpt-4o")

# A Pydantic model to extract sentences from the passage
class Sentences(BaseModel):
    sentences: List[str]

extraction_llm = llm.with_structured_output(Sentences)

# Create the sentence extraction chain
extraction_chain = obj | extraction_llm

# Test it out
sentences = extraction_chain.invoke(
    """
    On July 20, 1969, astronaut Neil Armstrong walked on the moon . 
    He was leading the NASA's Apollo 11 mission. 
    Armstrong famously said, "That's one small step for man, one giant leap for mankind" as he stepped onto the lunar surface.
    """
)

>>['On July 20, 1969, astronaut Neil Armstrong walked on the moon.',
 "Neil Armstrong was leading NASA's Apollo 11 mission.",
 'Neil Armstrong famously said, "That's one small step for man, one giant leap for mankind" as he stepped onto the lunar surface.']
```

上述代码使用 Pydantic 模型来提取句子。这是从文本中提取结构化输出的推荐方法。

但在大段文本中，我们无法非常有效地做到这一点。一句话中的“他”可能指的是尼尔·阿姆斯特朗，但在不同的段落中，“他”可能指的是亚历山大·格拉汉姆·贝尔。这取决于文件的内容。

因此，一个好的想法是将文本分成段落，并在每个段落中进行命题化。

```py
paragraphs = text.split("nn")

propositions = []

for i, p in enumerate(paragraphs):
    propositions = extraction_chain.invoke(p

    propositions.extend(propositions)
```

上述代码片段将在每个段落的上下文中创建一个命题列表。

### 使用 LLM 代理创建块。

现在，有了比例分配，我们有了单个句子；它们各自表达自己的意思。文档已准备好由代理进行处理。

代理在这里做了一些事情。

代理从一个名为`chunks`的空字典开始，其中存储它创建的所有块。每个块包含具有相似主题的命题。代理的目标是将这些命题分组到以下格式的块中：

```py
{
    "12345": {
        "chunk_id": "12345",
        "propositions": [
            "The month is October.",
            "The year is 2023."
        ],
        "title": "Date &amp; Time",
        "summary": "This chunk contains information about dates and times, including the current month and year.",
    },
    "67890": {
        "chunk_id": "67890",
        "propositions": [
            "One of the most important things that I didn't understand about the world as a child was the degree to which the returns for performance are superlinear.",
            "Teachers and coaches implicitly told us that the returns were linear.",
            "I heard a thousand times that 'You get out what you put in.'"
        ],
        "title": "Performance Returns",
        "summary": "This chunk contains information about performance returns and how they are perceived differently from reality.",
    }
}
```

当代理遇到一个新的命题时，它会将其添加到现有的块中，如果没有找到合适的块，则创建一个新块。是否将现有块匹配的决定基于传入的命题和块的当前摘要。

此外，如果向块中添加了新的命题，代理可以更新块的摘要和标题以反映新信息。这确保了随着块的发展，元数据保持相关。

让我们一步步地编写代码。

**第一步：创建块的函数**

当我们第一次开始时，没有任何块。因此，我们必须创建一个块来存储我们的第一个命题。不仅如此。我们需要一个函数，当代理决定需要为命题创建一个新块时，我们可以定义一个函数来做这件事。

```py
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(temperature=0)

chunks = {}

def create_new_chunk(chunk_id, proposition):
    summary_llm = llm.with_structured_output(ChunkMeta)

    summary_prompt_template = ChatPromptTemplate.from_messages(
        [
            (
                "system",
                "Generate a new summary and a title based on the propositions.",
            ),
            (
                "user",
                "propositions:{propositions}",
            ),
        ]
    )

    summary_chain = summary_prompt_template | summary_llm

    chunk_meta = summary_chain.invoke(
        {
            "propositions": [proposition],
        }
    )

    chunks[chunk_id] = {
        "summary": chunk_meta.summary,
        "title": chunk_meta.title,
        "propositions": [proposition],
    }
```

我们在函数外部存储块，因为它被这个和其他函数多次更新。

在上述代码中，我们使用 LLM 为我们创建块标题和摘要。这是列表中第一个命题的摘要。

**第二步：将命题添加到块中的函数**

当我们扫描文档时，每个后续块都需要添加到块中。当我们添加块时，标题和摘要可能或可能不会准确地反映其内容。因此，我们重新评估它们并在必要时重写它们。

```py
from langchain_core.pydantic_v1 import BaseModel, Field

class ChunkMeta(BaseModel):
    title: str = Field(description="The title of the chunk.")
    summary: str = Field(description="The summary of the chunk.")

def add_proposition(chunk_id, proposition):
    summary_llm = llm.with_structured_output(ChunkMeta)

    summary_prompt_template = ChatPromptTemplate.from_messages(
        [
            (
                "system",
                "If the current_summary and title is still valid for the propositions return them."
                "If not generate a new summary and a title based on the propositions.",
            ),
            (
                "user",
                "current_summary:{current_summary}nncurrent_title:{current_title}nnpropositions:{propositions}",
            ),
        ]
    )

    summary_chain = summary_prompt_template | summary_llm

    chunk = chunks[chunk_id]

    current_summary = chunk["summary"]
    current_title = chunk["title"]
    current_propositions = chunk["propositions"]

    all_propositions = current_propositions + [proposition]

    chunk_meta = summary_chain.invoke(
        {
            "current_summary": current_summary,
            "current_title": current_title,
            "propositions": all_propositions,
        }
    )

    chunk["summary"] = chunk_meta.summary
    chunk["title"] = chunk_meta.title
    chunk["propositions"] = all_propositions
```

上述函数将命题添加到现有的块中。同样，我们使用另一个 LLM 调用以决定是否更改标题和摘要。为了简化生活，我们配置了具有严谨模型的 LLM，以便输出现在是一个结构化对象而不是随机文本。

**第三步：将命题推入相关块**的代理

尽管我们定义的两个函数完成了工作，但它们不知道现有的块是否足够好以容纳传入的命题。如果有，我们必须使用相应的`chunk_id`和命题调用`add_proposition`函数。如果没有，我们需要调用`create_new_chunk`函数来创建一个。

以下函数实现了这一点。

```py
def find_chunk_and_push_proposition(proposition):

    class ChunkID(BaseModel):
        chunk_id: int = Field(description="The chunk id.")

    allocation_llm = llm.with_structured_output(ChunkID)

    allocation_prompt = ChatPromptTemplate.from_messages(
        [
            (
                "system",
                "You have the chunk ids and the summaries"
                "Find the chunk that best matches the proposition."
                "If no chunk matches, return a new chunk id."
                "Return only the chunk id.",
            ),
            (
                "user",
                "proposition:{proposition}" "chunks_summaries:{chunks_summaries}",
            ),
        ]
    )

    allocation_chain = allocation_prompt | allocation_llm

    chunks_summaries = {
        chunk_id: chunk["summary"] for chunk_id, chunk in chunks.items()
    }

    best_chunk_id = allocation_chain.invoke(
        {"proposition": proposition, "chunks_summaries": chunks_summaries}
    ).chunk_id

    if best_chunk_id not in chunks:
        best_chunk_id = create_new_chunk(best_chunk_id, proposition)
        return

    add_proposition(best_chunk_id, proposition)
```

上述函数使用 LLM 来决定是否创建一个新块或将命题推入现有的一个。它还调用相应的函数来完成这项工作。

这是对代理块划分的简化代码和解释。您需要在过程中做出许多设计决策。例如，您可以选择进行相似度搜索，而不是让 LLM 比较摘要和传入的命题。

## 最后的想法

代理块划分无疑是文档块划分的一种强大技术。就像语义块划分一样，它创建了有意义的块。但它更进一步，即使句子相隔很远，也会为某个主题添加句子。

主要考虑因素是它调用的 LLM（大型语言模型）次数——每次调用都需付费并增加处理过程的延迟。已知代理分块是一种缓慢且昂贵的分块策略。因此，在进行大型项目时，你必须留意你的预算。
