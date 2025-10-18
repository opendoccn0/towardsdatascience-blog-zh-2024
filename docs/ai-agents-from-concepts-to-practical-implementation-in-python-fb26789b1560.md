# AI 代理 – 从概念到 Python 中的实际应用

> 原文：[`towardsdatascience.com/ai-agents-from-concepts-to-practical-implementation-in-python-fb26789b1560`](https://towardsdatascience.com/ai-agents-from-concepts-to-practical-implementation-in-python-fb26789b1560)

## 动机

如非洲谚语所说：

> 单独行动，我们走得更快。一起行动，我们走得更远。

这也与这样一个观点相关，即没有人可以成为每个领域的专家。团队合作和有效委派任务对于取得巨大成就变得至关重要。

相似的原则也适用于大型语言模型（LLMs）。我们不是让单个 LLM 处理复杂任务，而是可以结合多个 LLMs 或`AI 代理`，每个都专注于特定领域。

这种策略可以导致更稳健的系统，产生更高品质的结果。

在这篇文章中，你将学习：

+   什么是`AI 代理`

+   为什么值得考虑它们来解决现实世界的用例

+   如何从头开始创建完整的`AI 代理`系统

## 系统的一般工作流程

在深入任何编码之前，让我们清楚地了解本文中构建的系统的主要组件。

![自主 AI 代理工作流程（图片由作者提供）](img/f716cad828b36e95deebaed937b2961b.png)

自主 AI 代理工作流程（图片由作者提供）

+   工作流程总体上有四个代理，每个都有一套专门的技能集。

+   首先，用户的请求提交到系统中。

+   `Agent 1`或`视频分析器`使用外部工具如`YouTube 频道搜索`对互联网进行深入研究，以找到关于用户请求的相关信息。该代理的结果被发送到下一个代理进行进一步处理。

+   `Agent 2`或`博客文章撰写者`利用之前的结果撰写一篇全面的博客文章。

+   与`Agent 2`、`Agent 3`和`Agent 4`类似，它们也分别创建了吸引人的 LinkedIn 帖子和推文。

+   `Agent 2`、`Agent 3`和`Agent 4`的响应被保存到不同的 Markdown 文件中，这些文件可以被最终用户使用。

## 为什么我们应该关注 AI 代理而不是单个提示 LLMs？

如果你记得我写的关于使用 LLMs 进行文档解析的文章，你会注意到这个请求的任务是单块的，这意味着 LLM 被分配了一个单一的目标：`数据提取`。

这种方法在处理更复杂、多步骤的任务时局限性很明显。以下是一些局限性的示例：

### 1. 任务执行的灵活性

+   `单个提示 LLMs`需要为每个任务仔细编写提示，当期望从初始任务要求发生变化时，可能难以更新。

+   `AI 代理`将复杂性分解为子任务，调整其行为，而无需在提示工程上投入大量努力。

### 2. 任务连续性和上下文保留

+   `单个提示 LLMs`可能会在之前的交互中丢失重要的上下文。这是因为它们主要在单个对话轮次的约束内运行。

+   `AI 代理`提供了在不同交互中保持上下文的能力，每个代理都可以参考先前代理的响应来完成它们预期执行的任务。

### 3. 专业化与交互

+   经过广泛的微调后，`单次提示的 LLM`可能具有特定的领域专业知识，这可能需要时间和财务上的投入。

+   与此同时，`AI 代理`可以被设计成一组专业模型，每个模型专注于特定任务，例如`研究员`、`博客作者`、`社交媒体专家`。

### 4. 网络访问

+   `单次提示的 LLM`依赖于预定义的知识库，这可能导致知识库过时，进而引发幻觉或访问受限。

+   `AI 代理`具有访问互联网的能力，这使它们能够提供更及时的信息，从而做出更好的决策。

## 构建内容创作工作流程

在本节中，我们将探讨如何利用`代理工作流程`来创建一个系统，该系统能够在深入研究用户主题后撰写博客文章、LinkedIn 内容、Twitter 帖子。

如果你更倾向于视频导向，我将在另一边等你。请考虑订阅我的频道！

[YouTube 视频](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FNDIkQ3jises%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNDIkQ3jises&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FNDIkQ3jises%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

* * *

### 代码结构

代码的结构如下：

```py
project
   |
   |---Multi_Agents_For_Content_Creation.ipynb
   |
  data
   |
   |---- blog-post.md
   |---- linkedin-post.md
   |---- tweet.md
```

+   `project`文件夹是根文件夹，包含`data`文件夹和笔记本

+   `data`文件夹目前为空，但在整体工作流程执行后应包含以下三个 Markdown 文件：`blog-post.md`、`linkedin-post.md`和`tweet.md`

+   每个 Markdown 文件都包含相应代理执行的任务结果

## 创建具有其角色和任务的代理

现在我们已经在前几节中探讨了每个代理的角色，让我们看看如何实际创建它们，以及它们的角色和任务。

在此之前，让我们先设置好实现那些角色和任务所需的前提条件。

### 前提条件

代码在 Google Colab 笔记本中运行，我们只需要两个库：`openai`和`crewai[tools]`，它们可以按照以下方式安装。

```py
%%bash
pip -qqq install 'crewai[tools]'
pip -qqq install youtube-transcript-api
pip -qqq install yt_dlp
```

在成功安装库之后，下一步是导入以下必要的模块：

```py
import os
from crewai import Agent
from google.colab import userdata
from crewai import Crew, Process
from crewai_tools import YoutubeChannelSearchTool
from crewai import Task
```

每个代理都利用 OpenAI 的 `gpt-4o` 模型，我们需要通过以下方式设置通过我们的 `OPENAI API KEY` 访问模型：

```py
OPENAI_API_KEY = userdata.get('OPEN_AI_KEY')
model_ID = userdata.get('GPT_MODEL')
os.environ["OPENAI_API_KEY"] = OPENAI_API_KEY
os.environ["OPENAI_MODEL_NAME"] = model_ID
```

![环境变量及其值（图片由作者提供）](img/a6e3da41bf50aa17b9ffa111a867ea4f.png)

环境变量及其值（图片由作者提供）

+   首先，我们使用内置的 `userdata.get` 函数从 Google Colab secrets 中访问 `OPEN_AI_KEY` 和 `GPT_MODEL`。

+   然后，我们使用 `os.environ` 函数设置 `OPEN AI KEY` 和 `gpt-4o` 模型。

+   在完成上述两个步骤之后，使用模型创建代理应该不会出现任何问题。

### 代理及其角色

使用 `Agent` 类，我们可以通过主要提供以下属性来创建代理：`role`、`goal`、`backstory` 和 `memory`。

只有 `Agent 1` 或 `Video Analyzer` 有这些额外的属性：`tools` 和 `allow_delegation`。

大多数这些属性都是不言自明的，但让我们了解它们的意义。

+   `role` 就像是一个职位名称，定义了代理的确切角色。例如，`Agent 1` 的角色是 `Topic Researcher`。

+   `goal` 告诉代理它的 `role` 角色是什么

+   `backstory` 通过使其具体化来更详细地阐述代理的角色

+   `memory` 属性是一个布尔值。当设置为 `True` 时，它允许代理记住、推理，并从过去的交互中学习。

+   `tools` 是一个列表，列出了代理执行任务时使用的工具

+   `allow_delegation` 是一个布尔值，表示代理的结果是否必须委托给其他代理进行进一步处理。

现在，让我们创建我们每个代理。

但是

在此之前，我们设置第一个代理需要使用的工具，以探索我的个人 YouTube 频道。

这是通过 `YouTubeChannelSearchTool` 类实现的，通过提供处理 `@techwithzoum`。

```py
# The tool used by the topic researcher
youtube_tool = YoutubeChannelSearchTool(youtube_channel_handle='@techwithzoum')
```

1.  **代理 1 – 主题研究员**

```py
topic_researcher = Agent(
    role='Topic Researcher',
    goal='Search for relevant videos on the topic {topic} from the provided YouTube channel',
    verbose=True,
    memory=True,
    backstory='Expert in finding and analyzing relevant content from YouTube channels, specializing in AI, Data Science, Machine Learning, and Generative AI topics.',
    tools=[youtube_tool],
    allow_delegation=True
)
```

+   我们首先定义代理的角色为 `Topic Researcher`。

+   然后我们要求代理使用提供的 `{topic}` 来查找提及该主题的相关视频。

+   最后，我们的第一个代理被定义为使用 YouTube 搜索工具寻找和分析关于 AI、数据科学、机器学习和生成式 AI 主题的相关内容的专家。

当前代理定义的伟大之处在于属性值的微小变化。一旦理解了这一点，就不需要对下一个代理的定义进行解释。

**2. 代理 2 – 博客撰写者**

```py
blog_writer = Agent(
    role='Blog Writer',
    goal='Write a comprehensive blog post from the transcription provided by the Topic Researcher, covering all necessary sections',
    verbose=True,
    memory=True,
    backstory='Experienced in creating in-depth, well-structured blog posts that explain technical concepts clearly and engage readers from introduction to conclusion.',
    allow_delegation=False
)
```

**3. 代理 3 – 领英帖子创建者**

```py
# LinkedIn Post Agent
linkedin_post_agent = Agent(
    role='LinkedIn Post Creator',
    goal='Create a concise LinkedIn post summary from the transcription provided by the Topic Researcher.',
    verbose=True,
    memory=True,
    backstory='Expert in crafting engaging LinkedIn posts that summarize complex topics and include trending hashtags for maximum visibility.',
    allow_delegation=False
)
```

**4. 代理 4 – 推特帖子创建者**

```py
twitter_agent = Agent(
    role='Twitter Content Creator',
    goal='Create a short tweet from the transcription provided by the Topic Researcher that capture key points and insights',
    verbose=True,
    memory=True,
    backstory='Specializes in distilling complex information into concise, impactful tweets that resonate with a tech-savvy audience.',
    allow_delegation=False
)
```

我们注意到最后三个代理没有委托他们的任务。这是因为他们的结果没有被其他代理处理。

完美！现在我们的代理已经准备好了解对他们有什么期望了，这是通过 `Task` 类来实现的。

### 任务

人类在接收到执行这些任务的指令后，会执行任务以交付某些东西。

同样适用于代理，成功执行这些任务并交付结果所需的属性如下：

+   `description` 对应于对代理需要执行的操作的清晰描述。描述越清晰，模型的输出就越好

+   `expected_output` 是从代理期望得到的结果的文本描述

+   `agent` 是执行特定任务的代理占位符

+   `tools` 与 `role` 部分中的定义类似，并非每个代理都使用工具。在我们的案例中，只有 `Topic Researcher` 使用工具

+   `output_file` 是文件名及其格式。这仅适用于需要将任务结果输出为文件（如 Markdown）的代理，在这种情况下，文件名可以是 `blog-post.md`，用于 `Blog Writer`

让我们深入了解每个代理的这些任务的 Python 实现。

1.  **代理 1 – 主题研究员**

```py
research_task = Task(
    description="Identify and analyze videos on the topic {topic} from the specified YouTube channel.",
    expected_output="A complete word by word report on the most relevant video found on the topic {topic}.",
    agent=topic_researcher,
    tools=[youtube_tool]
)
```

**2. 代理 2 – 博客撰写者**

```py
blog_writing_task = Task(
    description=""" Write a comprehensive blog post based on the transcription provided by the Topic Researcher.
                    The article must include an introduction , step-by-step guides, and conclusion.
                    The overall content must be about 1200 words long.""",
    expected_output="A markdown-formatted of the blog",
    agent=blog_writer,
    output_file='./data/blog-post.md'
)
```

**3. 代理 3 – LinkedIn 帖子创建者**

```py
linkedin_post_task = Task(
    description="Create a LinkedIn post summarizing the key points from the transcription provided by the Topic Researcher, including relevant hashtags.",
    expected_output="A markdown-formatted of the LinkedIn post",
    agent=linkedin_post_agent,
    output_file='./data/linkedin-post.md'
)
```

**4. 代理 4 – Twitter 帖子创建者**

```py
twitter_task = Task(
    description="Create a tweet from the transcription provided by the Topic Researcher, including relevant hastags.",
    expected_output="A markdown-formatted of the Twitter post",
    agent=twitter_agent,
    output_file='./data/tweets.md'
)
```

对于每个代理，属性都是不言自明的，并且结果的

+   第一个代理是最后三个代理使用的原始文本数据

+   第二个代理是一个名为 `blog-post.md` 的 Markdown 文件

+   第三个代理也是一个名为 `linked-post.md` 的 Markdown 文件

+   最后一个代理与名称 `tweets.md` 相同

## 代理开始工作的时间

最后一步编排我们的代理作为一个团队，以正确执行以下任务：

```py
my_crew = Crew(
    agents=[topic_researcher, linkedin_post_agent, twitter_agent, blog_writer],
    tasks=[research_task, linkedin_post_task, twitter_task, blog_writing_task],
    verbose=True,
    process=Process.sequential,
    memory=True,
    cache=True,
    max_rpm=100,
    share_crew=True
)
```

+   `agents` 对应于所有我们的代理列表

+   `tasks` 是每个代理要执行的任务列表

+   我们将 `verbose` 设置为 `True` 以获得完整的执行跟踪

+   `max_rpm` 是我们团队每分钟可以执行的最大请求数量，以避免速率限制

+   最后，`share_crew` 表示代理正在共享资源以执行他们的任务。这对应于第一个代理将其响应与其他代理共享。

在编排代理后，是时候使用 `kickoff` 函数触发它们了，该函数接受一个包含输入的字典作为参数。在这里，我们正在搜索我录制的关于 `GPT3.5 Turbo Fine-tuning with Graphical Interface` 的视频

```py
topic_of_interest = 'GPT3.5 Turbo Fine-tuning and Graphical Interface'
result = my_crew.kickoff(inputs={'topic': topic_of_interest})
```

上述代码的成功执行生成了我们上面指定的所有三个 Markdown 文件。

这里显示了每个文件的内容结果。作为一个录制视频的人，这完美地对应了教程中涵盖的内容。

![](img/bd5665aba4fd993da83cc4be165e3a31.png)

`博客代理` 没有提供百分百的逐步指南，让用户执行代码时不会遇到问题，但它提供了对教程范围的深入了解。

对于 `LinkedIn` 和 `Twitter` 的帖子，结果非常出色！

你可以在 `[ai_agents_outputs](https://github.com/keitazoumana/LLMs/tree/main/ai_agents_outputs)` 文件夹中检查所有文件的内容。

## 自信不包括控制 – 评估这些代理！

我对代理的上述评估是基于我对内容的个人熟悉程度。然而，在部署到生产之前，需要更客观和可扩展的评估方法变得至关重要。

下面是一些高效评估这些 AI 代理的策略。

+   `基准测试`可以用来评估每个代理在多种任务上的性能，使用如`GLUE`和`FLASK`等已建立的数据库，允许与不同的最先进模型进行标准化比较。

+   `事实准确性测量`评估代理在多个领域对各种问题提供事实性回答的能力。

+   `上下文感知相关性评分`可以用来量化代理的响应与给定提示的匹配程度。

可以利用多个框架来执行这些评估，其中一些包括：

+   `DeepEval`是一个开源工具，用于量化 LLM 在多种指标上的性能。

+   `MMLU（大规模多任务语言理解）`是一个框架，它测试模型在多种主题上的表现，包括零样本和单样本设置。

+   `OpenAI 评估`也是一个用于评估 LLM 或任何使用 LLM 构建的系统的框架。

## 结论

本文简要概述了如何利用 AI 代理有效地完成高级任务，而不是提示单个大型语言模型执行相同任务。

希望这个简短的教程帮助你获得了新的技能集，并且完整的代码[可在我的 GitHub 上找到](https://github.com/keitazoumana/LLMs/blob/main/Multi_Agents_For_Content_Creation.ipynb)，请订阅我的[YouTube 频道](https://www.youtube.com/@techwithzoum)以支持我的内容。

此外，如果你喜欢阅读我的故事并希望支持我的写作，考虑[成为 Medium 会员](https://zoumanakeita.medium.com/membership)。每月 5 美元的承诺，你将解锁 Medium 上故事的无限访问。

你想买我一杯咖啡 ☕️吗？→ [点这里](http://www.buymeacoffee.com/zoumanakeig)！

随意关注我的[推特](https://twitter.com/zoumana_keita_)，或者在[领英](https://www.linkedin.com/in/zoumana-keita/)上打招呼。讨论 AI 相关内容总是令人愉快！
