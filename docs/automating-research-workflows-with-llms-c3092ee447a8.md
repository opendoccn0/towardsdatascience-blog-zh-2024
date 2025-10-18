# 使用 LLM 自动化研究流程

> 原文：[`towardsdatascience.com/automating-research-workflows-with-llms-c3092ee447a8`](https://towardsdatascience.com/automating-research-workflows-with-llms-c3092ee447a8)

最近，我有幸在伦敦的[开放数据科学会议](https://odsc.com/europe/)上举办了一个研讨会，我讨论了我认为 LLM 在通过自动化某些任务组来增强学术和非学术研究人员方面的潜在作用。

***在这篇文章中，我想深入探讨那次工作坊中讨论的核心概念，并讨论我认为通过与其他领域的研究人员整合，AI 将扮演一个迷人的新兴角色。***

* * *

## 增强什么？

我展示的工作坊探讨了以下问题：

> 我们如何利用 LLM 来增强或增强研究流程，同时又不减少研究人员的认知参与？

接触这个增强的话题总是很棘手，可能会导致一些令人尴尬的对话，关于 AI 在不久的将来是否会取代人类。因此，为了清晰起见，我想**首先更具体地定义它：**

> 增强能力 = 通过工具增强能力

增强的概念深深植根于 Douglas Engelbart 的工作中，他在一篇名为《**增强人类智力：一个概念框架**》的论文中，某种程度上开创了这种想法的一个版本，即技术应该增强人类的能力。

他建议**工具——无论是机械的还是认知的——应该增强一个人解决复杂问题的能力，而不是取代理解的过程**。

> 通过增强人类智力，我们指的是增加人类接近复杂问题情境的能力，以获得适合其特定需求的理解，并解决问题。

同样，**LLM 可以有效地用作放大工具**，帮助研究人员管理、综合和导航大量数据和信息，**实现更深入的理解和更快的解决问题。**

* * *

## LLM 有形

“LLM 有形”这个术语指的是 LLM 在研究环境中可以提供的现实世界应用和能力。这个术语受到了以下 Englebart 的引言的启发：

> 我们指的是在一个综合领域中的生活方式，其中**直觉、尝试和无形的东西**以及人类对情境的感觉与强大的概念、简化的术语和符号、复杂的方法以及高功率的电子辅助工具有用地共存。

但我称之为“有形”，是为了强调它们使用的原子性和实用性。

我认为**LLM 非常灵活，可以通过执行细粒度的研究任务来减少认知负担**，例如[生成假设](https://arxiv.org/abs/2311.05965)，从论文中提取关键发现，以及以可用的格式组织数据。

我的观点是，与其将 LLMs 视为在广义上替代人力劳动的潜在选择，我们更应该从原子层面来看待它们，即从*研究原语*的角度，其中 __ **LLMs 可以按需执行小规模重复性任务或类似语义的程序**，因此，可以放大研究人员进行有效知识工作和解决问题的能力。

* * *

## 基于 LLM 的酷炫 UI 模式

讨论这一点的灵感来源于我最近看到的一些非常有趣的 UI 模式，这些模式利用 LLMs 以这种方式，具体来说，我会提到：

1.  **Elicit 表格用户界面**

![图片由作者提供，来自 elicit.com 的截图](img/bddc70f461ed3d3e203aa473cfb90a03.png)

图片由作者提供，来自 elicit.com 的截图

Elicit 是一个迷人的工具，旨在通过允许研究人员提出研究问题并获得结构化、数据驱动的响应来帮助他们自动化工作流程。

该应用以精心设计的表格用户界面体验组织了多份研究论文的数据，并辅以如*主要发现*、*摘要*、*方法论*等有用的列。在后台，**大型语言模型（LLMs）用于生成多份论文中的这些数据点，从而在一个界面上实现有效的跨论文比较**。

**2. 语义缩放** 受到 Amelia Wattenberger 令人惊叹的演讲 _[攀登抽象的阶梯](https://www.youtube.com/watch?v=PAy_GHUAICw&t=507s)_ 的启发：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FPAy_GHUAICw%3Fstart%3D507%26feature%3Doembed%26start%3D507&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DPAy_GHUAICw&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FPAy_GHUAICw%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FPAy_GHUAICw%3Fstart%3D507%26feature%3Doembed%26start%3D507&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DPAy_GHUAICw&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FPAy_GHUAICw%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

**语义缩放**是使用 LLMs 在不同复杂度级别查看信息这一概念。例如，通过使用 LLMs 总结一本书的能力，你可以在不同级别探索它，例如在深入阅读之前，只获取每一章的一句概述。

**3. 使用[Luminate](https://luminate-research.netlify.app/)探索想法的潜在空间** 我要提到的最后一个例子是 Luminate，这是一篇最近发布的[论文](https://arxiv.org/abs/2310.12953)，伴随着一个真正[酷炫的演示](https://luminate-research.netlify.app/)，你可以在不同的*语义维度*（如语气、角色发展、风格等）探索撰写故事的想法。

此工具使用 LLM 创建类似潜在空间的思想映射，打包在一个超级直观的 UI 中，提供了一种独特的视觉和概念探索概念的方式，允许您放大和缩小不同的想法，比较感兴趣语义维度的生成，等等。

![作者从公开的 luminate 演示中获取的图片](img/3cec7d43ff17a30ceb1b66abe12c680a.png)

作者从[公开的 luminate 演示](https://luminate-research.netlify.app/)中获取的图片

* * *

## *第 0 级：为更好的研究工作流程进行提示*

好的，所以所有这些想法都有一个共同点，那就是它们利用了非常简单的 LLM 功能，但通过将它们作为原语集成到一个直观且有用的应用程序中，它们产生了一些相当令人印象深刻的结果。

我在这篇文章中最想强调的是，**大型语言模型（LLMs）可以有效地利用来组合语义上有意义的原语，这些原语可以链接在一起形成强大的工作流程**。

这种增强的第一级（我称之为第 0 级）可以非常容易地理解，它指的是**LLMs 在改进研究工作流程中最基本的应用：良好的提示**。

更具体地说，**系统消息**（描述模型如 ChatGPT 所需的整体期望行为的消息）**可以用作实用函数来执行特定的、细粒度的任务**。

**当研究人员使用结构良好的提示时，他们可以提取更有意义的数据，更有效地组织信息，并确保 LLM 的输出是可靠和可验证的**。

第 0 级提示的关键原则：

+   *系统消息作为实用函数*

+   _ 提示应执行以下操作 _

+   可靠的

+   容易验证

+   产生一个有意义的 数据转换 _

下面我展示了几个使用 Python 代码进行研究的例子：

+   **论证构建**

```py
from openai import OpenAI

client = OpenAI()

MODEL='gpt-4o-mini'

def get_response(prompt_question, sys_msg):
    response = client.chat.completions.create(
        model=MODEL,
        messages=[{"role": "system", "content": sys_msg},
                  {"role": "user", "content": prompt_question}]
    )

    return response.choices[0].message.content

SYS_MSG_ARG_CONSTRUCT = """
# Argument Construction Utility
You are a research expert specialized in constructing arguments. Your task is to build a logical and persuasive argument based on the given topic or claim. Follow these steps:
1\. Identify the main claim or thesis.
2\. List key supporting points.
3\. Organize points in a logical flow.
4\. Anticipate potential counterarguments.
5\. Provide a concluding statement that reinforces the main claim.
Respond with a structured argument without additional commentary.
"""

prompt_question = """
Claim: Artificial intelligence (AI) will increase job opportunities rather than eliminate them.
"""

response = get_response(prompt_question, SYS_MSG_ARG_CONSTRUCT)
print(response)
```

+   **假设生成**

```py
from openai import OpenAI

client = OpenAI()

MODEL='gpt-4o-mini'

def get_response(prompt_question, sys_msg):
    response = client.chat.completions.create(
        model=MODEL,
        messages=[{"role": "system", "content": sys_msg},
                  {"role": "user", "content": prompt_question}]
    )

    return response.choices[0].message.content

SYS_MSG_HYP_GEN = """
You are a research expert specialized in generating relevant, valid, and robust hypotheses. You will:
1\. Analyze the given research question or problem.
2\. Generate multiple plausible hypotheses.
3\. Rank hypotheses by plausibility and testability.
4\. Suggest potential experiments or data collection methods to test each hypothesis.
5\. Identify potential confounding variables for each hypothesis.
Provide a list of generated hypotheses with brief explanations and testing suggestions.
"""

prompt_question = """
Research question: How does remote work affect employee productivity in software development teams?
"""

response = get_response(prompt_question, SYS_MSG_HYP_GEN)
print(response)
```

这两个例子只是通过一些简单的 Python 函数利用 OpenAI API，调用 `gpt-4o-mini` 模型，并通过精心考虑的系统消息执行常见的研究程序。

* * *

## 第 1 级：使用 Pydantic 和结构化输出进行研究原语

第 1 级通过结合**[结构化输出](https://openai.com/index/introducing-structured-outputs-in-the-api/)**与 Python 的 [Pydantic 库](https://docs.pydantic.dev/)（数据验证框架）将研究原语捕获为**语义数据结构**（对这个名称不太确定，但这是我最好的想法）。

这些原语是研究工作流程的原子组件，例如：假设生成、证据收集和评估等。

![作者提供的图片](img/56a99a23d98638fd6df178c561a9b25d.png)

作者提供的图片。

**这里的核心见解是，这些结构可以有人类编写的验证程序，然后用于和组合更复杂的工作流程，这些工作流程利用了后端的 LLM**。

通过为这些研究组件定义数据结构，研究人员可以保持对其工作流程的控制，确保 LLMs 产生可验证、可靠和可重用的声明、数据等。

### 基于结构化 LLM 的研究工作流程示例

在实践中，**大型语言模型（LLMs）可以通过生成结构化输出来自动化文献综述的大部分工作**，这些输出有助于研究人员识别相关论文、分析发现并制定假设。

```py
import arxiv
from datetime import datetime

SYS_MSG_KEYWORD_SEARCH = """
You are a search engine that translates search topics into a list of relevant keywords for effective search.
take in a research topic and you output.
"""

SYS_MSG_SEARCH_QUERIES = """
You are a search engine that takes in a research topic and you output a list of relevant
that perfectly encapsulate that topic.
"""

SYS_MSG_RELEVANCY_JUDGE = """
You are a research expert and an evalation engine for research results given a research topic of interest.
Given a research topic you output a binary score yes|no to determine if a paper summary is strictly relevant to the topic
or not.
"""
from openai import OpenAI
from pydantic import BaseModel, Field
from typing import List, Literal

client = OpenAI()

class Keywords(BaseModel):
    keywords: List[str] = Field(..., description="List of relevant keywords to search for")

class SearchQueries(BaseModel):
    queries: List[str] = Field(..., description="List of queries to search for")

def generate_keywords_for_search(research_topic):
    """

    """
    response = client.beta.chat.completions.parse(
        model=MODEL,
        messages=[{"role": "system", "content": SYS_MSG_KEYWORD_SEARCH},
                  {"role": "user", "content": research_topic}],
        response_format=Keywords
    )

    return response.choices[0].message.parsed

def generate_search_queries(research_topic, num_queries=5):

    response = client.beta.chat.completions.parse(
        model=MODEL,
        messages=[{"role": "system", "content": SYS_MSG_SEARCH_QUERIES},
                  {"role": "user", "content": f'Generate {num_queries} search queries for this research topic: {research_topic}'}],
        response_format=SearchQueries
    )

    return response.choices[0].message.parsed

class RelevantPaper(BaseModel):
    relevancy_score: Literal['yes', 'no'] = Field(description="A binary score yes|no if a paper is relevant given a research topic.")
    justification: str = Field(description="A short one sentence justification for the relevancy score.")

def filter_paper_relevancy(research_topic, paper_summary):
    paper_relevancy_score = client.beta.chat.completions.parse(
            model='gpt-4o-mini',
            messages=[
                {
                    'role': 'system', 'content': SYS_MSG_RELEVANCY_JUDGE,
                    'role': 'user', 'content': f'Given this research topic: {research_topic}, score the relevancy of this paper:nn {paper_summary}'
                }
            ],
            response_format=RelevantPaper
        )

    return paper_relevancy_score.choices[0].message.parsed

def filter_out_search_results(research_topic: str, search_results: dict):
    filtered_results = []
    for paper in search_results:
        relevancy = filter_paper_relevancy(research_topic, paper.summary)
        if relevancy.relevancy_score=='yes':
            filtered_results.append((paper, relevancy.justification))
        elif relevancy.relevancy_score=='no':
            continue
        else:
            raise ValueError("Invalid relevancy score")

    return filtered_results

arxiv_client = arxiv.Client()

def search_arxiv_papers(keywords, year=2024, MAX_NUM_PAPERS=30):
    query = ' '.join(keywords)

    # Define the start and end dates for the specified year
    start_date = datetime(year, 1, 1)
    end_date = datetime(year, 12, 31)

    # Append the date range filter to the query
    date_filter = f'submittedDate:[{start_date.strftime("%Y%m%d%H%M%S")} TO {end_date.strftime("%Y%m%d%H%M%S")}]'
    full_query = f'{query} AND {date_filter}'

    # Perform the search
    search = arxiv.Search(query=full_query, max_results=MAX_NUM_PAPERS)

    # Fetch the results
    results = list(arxiv_client.results(search))

    return results
research_topic = "LLMs for enhancing human's ability to research and learn"
keywords = generate_keywords_for_search(research_topic)
structured_results = search_arxiv_papers(keywords.keywords)
filtered_papers = filter_out_search_results(research_topic, structured_results)

full_search_result = []
for query in search_queries:
    keywords = generate_keywords_for_search(query)
    structured_results = search_arxiv_papers(keywords.keywords)
    full_search_result.extend(filter_out_search_results(research_topic, structured_results))
full_search_result
```

例如，在上面的代码中，我使用像`arxiv` API 这样的工具，与 LLMs 集成以提取和过滤相关论文，通过利用 LLMs 帮助我评估不同论文的相关性，使文献综述过程更快、更彻底。

**LLMs 还可以帮助进行证据评估和检查**：

```py
from pydantic import BaseModel, Field, field_validator
from typing import List, Literal

class Evidence(BaseModel):
    positions: List[Literal['yes', 'no', 'neutral']] = Field(description="A List with 1-3 ternary scores presenting the positions of the paper regarding the query/hypothesis in question as yes|no|neutral.")
    position_descriptions: List[str] = Field(description="List with 1-3 statements presenting the position for, against or neutral regarding the query/hypothesis n question.")
    evidence: List[str] = Field(description="List of DIRECT QUOTES serve as evidence to support each position.")

    @field_validator('positions', 'position_descriptions', 'evidence')
    def validate_list_size(cls, values):
        if len(set(map(len, values))) != 1:
            print("Uncertainty in results, retrying...")
        return values

SYS_MSG_EVIDENCE = """
You are a helpful research assistant. Given a research question or hypothesis you
will inspect the contents of papers or articles for evidence for or against 
the respective hypothesis in question. Your output will be 2 fields:
- positions: List of ternary scores (yes|no|neutral) presenting the positions of the paper regarding the query/hypothesis in question.
- positions_descriptions: List of a short one sentence statements summarizing the position from the text regarding the user's query or hypothesis, like: "Yes this paper validates this idea by pointing out...." etc..
- evidence: a list with DIRECT QUOTES from the paper containing information that supports and validates each position. It should be one quote to validate each position.

All 3 fields should be lists with the same size.
"""
MODEL = "gpt-4o-2024-08-06"
from openai import OpenAI

client = OpenAI()

def inspect_evidence(prompt_question):
    response = client.beta.chat.completions.parse(
        model=MODEL,
        messages=[{"role": "system", "content": SYS_MSG_EVIDENCE},
                  {"role": "user", "content": prompt_question}],
        response_format=Evidence,
    )

    return response.choices[0].message.parsed
# It's actually the entire first page but bare with me.
abstract = pdf_pages[0]
# source: https://www.semanticscholar.org/paper/Improvements-to-visual-working-memory-performance-Adam-Vogel/e18bbb815cf36aa75ef335787ecd9084d418765e
hypothesis = "Working memory training in humans might lead to long-term far transfer improvements in some cognitive abilities."

prompt = f"""
Does this abstract: 
{abstract}nn
presents evidence for the following statement:
{hypothesis}
"""

output = inspect_evidence(prompt)

output
for p,pd,e in zip(output.positions, output.position_descriptions, output.evidence):
    print(f"Position: {p}nPosition Description: {pd}nEvidence: {e}nn")
    print("****")
def inspect_evidence_for_hypothesis(hypothesis: str, source_content: str):
    """Inspects the evidence for, against or neutral regarding a research hypothesis."""

    prompt = f"""
    Does this abstract: 
    {source_content}nn
    presents evidence for the following statement:
    {hypothesis}
    """

    output = inspect_evidence(prompt)

    return output

def display_output_evidence(output):
    for p,pd,e in zip(output.positions, output.position_descriptions, output.evidence):
        print(f"Position: {p}nPosition Description: {pd}nEvidence: {e}nn")
        print("****")
# source for this abstract: https://pubmed.ncbi.nlm.nih.gov/35107614/
hypothesis_fluid_intelligence = "Working memory training might lead to long lasting improvements in fluid intelligence."
abstract_with_argument_for_improvement_in_fluid_intelligence = """
Abstract
Process-based working memory (WM) training in typically developing children usually leads to short- and long-term improvements on untrained WM tasks. However, results are mixed regarding far transfer to academic and cognitive abilities. Moreover, there is a lack of studies jointly evaluating the different types of transfer, using an adequate design and considering motivational factors. In addition, evidence is needed about how pre-training performance is related to individual differences in training-induced transfer. Therefore, this study aimed to implement and evaluate the efficacy of a computerized process-based WM training in typically developing school-age children. Near and far transfer effects were evaluated both immediately after training and after 6 months, as well as individual differences in training-induced transfer. The sample was composed of 89 typically developing children aged 9-10 years (M = 9.52, SD = 0.30), who were randomized to a WM training group or an active control group. They were evaluated at pre-training, post-training, and follow-up phases with measures of visuospatial and verbal WM, reading comprehension, math computation, and fluid intelligence. Results showed that the training group significantly improved performance in verbal WM and fluid intelligence compared to the active control group, immediately after training and after 6 months. Trained children with lower initial performance in verbal WM or fluid intelligence showed greater transfer gains. No group differences were found in motivational factors. Findings of this study suggest that process-based WM training may promote transfer to cognitive abilities and lead to compensation effects of individual differences in typically developing school-age children.
"""

output = inspect_evidence_for_hypothesis(hypothesis_fluid_intelligence, abstract_with_argument_for_improvement_in_fluid_intelligence)
display_output_evidence(output)
```

在这段代码中，实际上受到了这位令人惊叹的 [演讲](https://www.youtube.com/watch?v=yj-wSRJwrrc) 的启发，该演讲由 [pydantic](https://docs.pydantic.dev/) 的创造者贾森·刘（Jason Liu）发表，我创建了这些“语义数据结构”，以阅读论文并检查它们是否提供了针对假设的合理证据，并附上可引用的证据来验证和核实他们的评估。

* * *

## Level 2 Agentic Workflows and Iterative Research Reports

对于这一部分，我想指出一个有趣且实验性的工作流程，**利用代理进行迭代研究报告**。

使用像 [GPT Researcher](https://github.com/assafelovic/gpt-researcher) 这样的工具，研究人员可以迭代地生成、精炼和验证草稿研究报告，这使他们能够在处理更多未知主题时了解“地形”。

这些报告基于多个来源，每个步骤都可以与原始来源进行核对和交叉核对，使其成为生成高质量研究文档的强大工具。

![](img/a49bf6eafe3f4ac5b87102656cb8ed31.png)![](img/a21650a6902a1e0925af69f1c934055e.png)![Image by the author, generated locally with GPT Researcher](img/7806d21d26bd20d736ac28242123580e.png)

作者使用 GPT Researcher 在本地生成的图像

* * *

## 可组合性：终端中的 LLM

在离开之前，我想提到一个由我最喜欢的这个领域（LLM+工具）的人之一开发的非常酷的工具：[Simon Willison](https://simonwillison.net/)。

他开发了一个名为：[LLM](https://llm.datasette.io/en/stable/) 的工具（我知道，多幸运啊！）——它本质上允许您直接从终端与 LLMs 交互，在命令行环境中运行查询和管理任务。

这种级别的控制允许您将常规命令和 LLM 提示一起使用，**为用户提供了一种级别的可组合性，使他们能够在 bash 的单行中创建一些令人惊叹的自动化**。

* * *

如果您更喜欢视频形式，请查看我关于这个主题的 YouTube 视频：

[嵌入视频链接](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FztXXA7tS1Uw%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DztXXA7tS1Uw&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FztXXA7tS1Uw%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

***

## 最后的想法

我喜欢将这次讨论定位为**人类和 LLM 交互的最佳方式的探索**。未来，我希望研究更多关于在个人使用层面整合评估机制，以减轻幻觉的负面影响并检测不连贯性，确保实时使用层面的可靠结果。

关于未来的几个关键问题：

+   ***如何将评估无缝集成到非专家使用的 LLM 工作流程中，也就是说，当我们无法实施工程基础设施来处理幻觉等问题时。***

+   ***将指导人类和 LLM 最有效实时协作的原则是什么？***

就这些！感谢阅读！

***

如果你想支持我，请查看我的提示工程课程：

> [**提示工程快速入门**](https://automatalearninglab.thinkific.com/courses/prompt-engineering-basics)

***

## 参考文献

+   [增强人类智能](https://www.dougengelbart.org/pubs/papers/scanned/Doug_Engelbart-AugmentingHumanIntellect.pdf)

+   [LLMs 作为零样本假设提出者](https://www.semanticscholar.org/paper/Large-Language-Models-are-Zero-Shot-Hypothesis-Qi-Zhang/713b604fb9cdd6631074cbd6bf36db029031992e)

+   [机器辅助混合方法：用人工智能增强人文学科和社会科学](https://arxiv.org/pdf/2309.14379)

+   [Elicit 工具](http://elicit.com)

+   [Luminate：设计空间的有序生成和探索](https://arxiv.org/pdf/2310.12953)

+   [Luminate 论文](https://arxiv.org/abs/2310.12953)

+   [通过 Amelia Wattenberger 翻越抽象的阶梯](https://www.youtube.com/watch?v=PAy_GHUAICw&t=507s)

+   [OpenAI 结构化输出博客文章](https://openai.com/index/introducing-structured-outputs-in-the-api/)

+   [GPT 研究者](https://github.com/assafelovic/gpt-researcher)
