# 使用 AI 代理自动化你的求职过程

> 原文：[`towardsdatascience.com/job-search-2-0-turbo-579e1bdb5177`](https://towardsdatascience.com/job-search-2-0-turbo-579e1bdb5177)

![使用 AI 代理的求职 - 作者的图像](img/f6cd14e3bf8cf67a574e46118c899bdc.png)

使用 AI 代理的求职 - 作者的图像

> 用户：AI 为我找到最适合我的个人资料的最好工作。AI：正在处理中...

* * *

## 目录

### 简介

1.  影响每个求职者的常见挑战（原因）

1.  AI 代理在优化求职过程中的关键作用（是什么）

1.  引入 AI 代理的功能（如何）

### 动手：实现 AI 驱动的求职搜索引擎

1.  项目结构

1.  框架

1.  工具

1.  数据

1.  任务

1.  代理

1.  LLM

1.  输出模型

1.  整合一切：团队

1.  结果分析

源代码 摘要 潜在改进 参考文献

* * *

求职可能很困难且耗时。可能需要数周甚至数月才能浏览职位列表，最终找到工作。

![求职者困难 - 作者的图像](img/f9c6bca1cb847d57298eadcfb968a846.png)

求职者困难 - 作者的图像

时间长度取决于许多因素，例如专业知识、角色需求、市场等，但根据美国劳工统计局（包括那些被动寻找工作的人）的失业数据表明，2024 年 3 月的平均持续时间是**[21.6 周 ~ 5 个月](https://www.bls.gov/news.release/empsit.t12.htm)**。

在人类时间尺度上，考虑到平均求职者寻找新工作所需的时间，这相当于在筛选数百份申请上浪费了大量无法挽回的宝贵时间。

提交的申请数量是获得工作的成功因素之一。一项研究结果将找到合适职位所需的平均申请数量定位为**[100–200+申请](https://movementtowork.com/how-many-applications-does-it-take-to-get-a-job/)**，尽管如此，根据市场、经济状况和申请者的专业知识，也可能存在异常值。一个人在寻找工作时投入的大量申请和努力，正是我们构建高效和可扩展解决方案以节省个人数千小时的动力所在。

* * *

## 每个求职者面临的常见挑战（原因）

![求职困难 - 由作者使用 OpenAI 的 DALLE-3 生成的图像](img/7c68b571aa9a7096cf8fd5b83c0f9075.png)

求职困难 - 由作者使用 OpenAI 的 DALLE-3 生成的图像

在一个充斥着职位列表的市场中找到最适合个人技能和需求的角色具有挑战性。如果你曾经处于这种位置，你就知道在浏览数百个列表、尝试压缩和匹配技能、薪资范围、先决条件要求等时是多么的紧张和疲惫。这个过程越长，一个人的动力就越低，他们放弃搜索并满足于更少的机会的可能性就越高。

找到合适角色的所需时间因个人经验、申请时机以及他们的技能在就业市场中的需求程度而异。其他不可控因素，如影响他们申请的行业和组织。

在本文中，我们解决的主要挑战是构建一个基于人工智能的职位搜索引擎，主要关注优化职位搜索和匹配过程，从而解决以下关键挑战：

**主要挑战**

+   **职位广告搜索**：传统上，筛选职位始于选择合适的广告平台。通过特定标准筛选职位，并通过消化所有内容来评估最终结果。为了更好的可达性，许多人选择在多个平台上工作。当一个人不得不在多个来源之间权衡并跟踪每个来源的位置时，困难就开始了。

+   **职位广告评估**：这个职位发布是否符合我的先前经验和技能集？我是否有所需的年数经验？它是否在正确的位置？我需要说哪种语言？薪资范围是否符合我的需求？角色的开始日期是什么时候？当评估职位广告是否符合个人要求时，这些问题会浮出水面。

+   **组织评估**：在职位筛选过程中，研究组织是一个常见的步骤。评估组织的常见标准包括员工评价、市场表现、声誉等。根据组织运营的市场，可以引入更多的基准或标准。如果你在寻找跨市场机会，考虑到需要考虑的所有因素，这一步骤可能会非常耗时。

+   **职位筛选**：在做出最终决定并筛选了成百上千的职位列表之后，你决定将少数几个通过筛选的职位列入候选名单。无论选择哪种方法，都需要基于某些标准进行某种评分策略，以对列表进行排序。这些是基于个人偏好和优先级的主观评分。你可以想象完成这项任务需要多少次职位列表的混合和匹配。

> *⚠️* **注意**：在寻找工作期间遇到的问题远比上述列表中提到的问题要大。上述列表是针对文章内容和解决方案范围的。

列出的挑战包括**重复性任务**、**需要强大的推理能力**和**大量内容需要消化**，以便得出明确的可执行清单。

这些任务完美地符合使用**LLM 驱动的代理**的关键特征。

* * *

## 人工智能代理在优化职位搜索过程中的关键作用（是什么..）

![代理工作流程 - 作者图片](img/65678f7532a3ac4fade443827efe3ebe.png)

代理工作流程 - 作者图片

想象一下雇佣成百上千个人来筛选职位广告、深入评估广告公司和它们的职位发布，并最终提供最适合你需求的推荐。这是一个建立在自动化和推理基础上的完整端到端流程，可以显著减少任何人花费在筛选在线职位广告上的时间。

让我们分析人工智能代理在自动化和个性化职位搜索和推荐方面的能力。我们将在后续章节中进一步探讨构建引擎。现在，我们关注**人工智能代理带来了什么**。

**1. 代理可以使用工具**

代理能够利用定义的工具来完成其任务。这包括提供更好的研究能力的工具，例如通过预定义的 API 访问互联网和请求数据。这扩展了代理与大量工具的接口能力，这些工具远远超出了它们训练的数据，并额外提供了用户能够使用所选工具包来编排代理如何解决特定任务的能力。

**2. 代理可以消化大量信息**

随着人工智能模型上下文窗口大小的增加（1ml+），甚至达到[无限上下文窗口](https://arxiv.org/abs/2401.01325)，代理可以消化和推理的信息量也在不断增长。如果正确分配，代理可以分析无限量的信息，并向用户提供最终总结版本。

**3. 代理可以推理**

尽管人工智能代理的[推理能力可能存在限制](https://arxiv.org/abs/2404.17513)，但越来越多地发布的新、改进和优化的模型正在缩小这一差距。考虑到当前的任务，即分析职位广告并将这些广告与基于某些参数的用户查询进行比较，这项任务可能被视为高度训练的人工智能代理的一个直接分析任务。

**4. 代理可以总结和结构化结果**

一个能够处理大量信息的工具很有价值，但当它无法以高效和结构化的方式提供这些信息时，其价值就会降低。人工智能代理容易产生幻觉，这可能会影响信息的总结和报告。提供精心设计的提示和额外的验证步骤确保代理以正确和可靠的结果完成任务。

**5. 代理可以协作**

代理被分配到与不同背景、角色和任务一起工作的差异，提供了一层支持从不同角度解决问题的可变性。代理之间的协作利用这种能力来优化最终交付给用户的结果。

**6. 代理可扩展**

动态分配大量代理以并行执行任务非常强大。当问题可以分解成更小的部分并由不同的代理处理时，这种方法特别出色。可以将大量代理分配到一批职位发布中，每个代理负责处理过程中的一个步骤，并将结果传递给下一个阶段。最后，代理可以收集结果以进行最终总结和结构化。这是构建快速且可扩展的分布式处理职位广告的一种方法，这些广告跨越多个渠道或来源。

我们如何将这些能力整合到我们的用例中？

* * *

## 将 AI 代理能力引入过程（如何..）

为了确保利用所有 AI 能力的解决方案，我们在过程的每一步都引入了代理。

![代理任务 - 由作者生成的图像](img/d5d5148078ae6b2a5ff6055ddea0b2dd.png)

代理任务 - 由作者生成的图像

1.  代理将使用工具来**检索**关于职位广告的信息。初始职位发布将基于用户查询进行检索。

1.  代理将根据用户的简历和查询为职位发布提供**评级**和评级背后的理由。

1.  代理将使用互联网访问工具来**研究**关于工作广告来源组织的有关信息，并根据这些信息为组织提供评级分数。

1.  代理最终将**总结**结果并根据预定义的模型**结构化**结果。

下一个部分将深入探讨利用列出的 AI 代理能力来构建职位搜索引擎。

* * *

## 实战教程：构建一个 AI 驱动的职位搜索引擎

在本节中，我们将逐步介绍完整的实现过程，并以分析最终结果和潜在改进结束。

## 项目结构

项目结构确保了功能性和组件之间的清晰分离，便于修改和调整代码以满足您的需求。它包括：

+   包含配置代理（角色、背景、背景故事）和任务（描述和预期输出）所需所有配置和参数的`configs`目录

+   包含测试职位搜索引擎所需所有数据的`data`目录

+   包含定义的预期输出模式模型的`models`目录

+   包含所需支持函数的`utils`目录

+   `agents_factory.py`和`tasks_factory.py`用于根据定义的配置动态生成代理和任务的实例。

```py
project/
├── configs
│ └── agents.yml # Agents configuration
│ └── tasks.yml # Tasks configurations
│
├── data
│ ├── sample_jobs.json # JSON file containing job listings
│ └── sample_resume.txt # Text file containing a resume
│
├── models
│ └── models.py #  ORM models
│
├── utils
│ └── utils.py # Utility functions and helpers
│
├── .env # containing all needed environment variables
│
├── agents_factory.py # Factory class for creating agent instances
├── tasks_factory.py # Factory class for creating task instances
│
└── main.py # Main
```

## 框架

该项目将利用[crewAI 框架](https://www.crewai.com/)来构建端到端应用程序。它提供了一个直观的界面来构建带有分配任务和特定工具的 AI 代理。它与其他可用的 AI 框架集成得非常好，因此非常适合本文的范围。

首先确保有一个 Python 环境（在我的情况下使用 python-3.11.9）可用，并安装包含所有所需工具的框架。

```py
pip install 'crewai[tools]'
```

安装`crewai[tools]`包应包括运行应用程序所需的所有包。

## 工具

![代理工具—由作者生成图像](img/e44231547cd3d3f9cf711b28476d6a32.png)

代理工具—由作者生成图像

代理将需要一套工具来完成分配的任务。工具分配给代理将取决于我们如何定义请求流架构以及信息如何从一个代理传输到另一个代理。

需要两个工具来测试我们的用例，这两个工具都在 crewAI 中可用。

**FileReadTool**

在生产规模上，当可以积累大量可靠的 API 提供工作数据时，首选的代理工具是那些可以与多个提供商接口并基于所选参数检索工作信息的工具。

对于我们应用程序的范围，我们将使用已经检索到的 JSON 响应`_`sample_jobs.json`_`，其中包含工作详情列表，以保持重点在展示解决方案上。

还提供了一个生成的简历`_`sample_resume.txt`_`，用于测试代理提供的评分。

**SerperDevTool**

代理将负责收集有关组织的资料并向用户提供评分反馈。此工具通过允许代理在互联网上搜索来支持此过程。要使用此工具，请确保您在[serper.dev](http://serper.dev)上创建一个账户以获取所需的 API 密钥并将其加载到环境中。

确保 API 密钥已在`.env`文件中定义。

```py
SERPER_API_KEY=<>
```

工具可以直接导入

```py
from crewai_tools import FileReadTool, SerperDevTool
```

添加工具并将它们分配给代理，可以使扩展应用程序范围并添加新功能变得非常快速和简单。

## 数据

`_``sample_jobs.json`_`包含了一个 JSON 响应，其中包含了一个列表，该列表包含了我们用例的测试数据中合成的 AI 生成的样本工作广告。

虽然文章中展示的工作数据是 JSON 格式，但它可以很容易地以任何其他格式提供给代理进行解析，例如以简单文本、PDF 或 Excel 文件存储的个人收集的工作描述数据文档。

充分利用搜索过程需要代理使用工具与工作平台 API 接口，以实现数据摄取过程的完全自动化和可扩展性。此类官方工作搜索 API 提供商的例子有[Glassdoor](https://www.glassdoor.com/developer/jobsApiActions.htm)或[Jooble](https://jooble.org/api/about)。

> *💡* 用户确保收集任何工作数据遵守提供商设定的服务条款**非常重要**。

```py
{
  "jobs": [
    {
      "id": "VyxlLGIsICxELGUsdixlLGwsbyxwLGUscixELGUsbSxhLG4sdCxTLHkscixhLGMsdSxzLGUsLCwgLE4=",
      "title": "Web Developer",
      "company": "Apple",
      "description": "As a Web Developer at CQ Partners, you will be a leader in the structuring, maintaining, and facilitating of websites and web-based applications...",
      "image": "<https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQAkPEjEwMeJizfsnGN-qUAEw8pmPdk357KIzsi&amp;s=0>",
      "location": "Syracuse, NY",
      "employmentType": "Full-time",
      "datePosted": "17 hours ago",
      "salaryRange": "",
      "jobProvider": "LinkedIn",
      "url": "<https://www.linkedin.com/jobs/view/web-developer-at-demant-3904417702?utm_campaign=google_jobs_apply&amp;utm_source=google_jobs_apply&amp;utm_medium=organic>"
    },
    {
      "id": "VyxlLGIsICxELGUsdixlLGwsbyxwLGUsciwsLCAsVSxYLC8sVSxJLCwsICxCLHIsYSxuLGQsaSxuLGc=",
      "title": "Web Developer, UX/UI, Branding, Graphics",
      "company": "Adobe",
      "description": "Degree required: Bachelor's degree in relevant field...",
      "image": "<https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSV7-v1EkEhWtAh8W8WaqPD6vMQG2uBi0GOOOmb&amp;s=0>",
      "location": "Columbia, MD",
      "employmentType": "Full-time",
      "datePosted": "1 day ago",
      "salaryRange": "",
      "jobProvider": "LinkedIn",
      "url": "<https://www.linkedin.com/jobs/view/web-developer-ux-ui-branding-graphics-at-adg-creative-3903771314?utm_campaign=google_jobs_apply&amp;utm_source=google_jobs_apply&amp;utm_medium=organic>"
    },
    ......
```

此外，还有一个包含为经验丰富的数据科学家生成的简历的 `_`sample_resume.txt`_` 文件。

您可以在 [Github](https://github.com/Husseinjd/job-search-2.0) 上获取文件的完整内容。

## **任务**

任务被分配给配备了正确工具和技能以完成它们的代理。

每个任务都定义了描述、预期的输出和负责完成它的代理。

```py
# configs/tasks.yml 

job_search:
  description: |
    find a list jobs that fulfill the following requirements: {query}
  expected_output: A structured output as a valid json with the list of jobs found with all their information. Make sure that field names are kept the same.

job_rating:
  description: |
    Using your tools to find the resume file information.  
    Provide an additional rating on the jobs you received in context according to the Resume information. 
    The rating is between 1-10 where 10 is the best fit. Every job should have a rating. 
    Additionally add a rating_description field that explains the reasoning behind the number of rating in 1 or 2 sentences.
    Make sure that all information about the jobs is also maintained in the output.
  expected_output:  A structured output as a valid json of the list of jobs found and their respective ratings. Make sure that field names are kept the same.

evaluate_company:
  description: |
    Using your tools find information about the company of jobs.
    Information can include company culture reviews, company financial reports, and stock performance. 
    provide an additional rating for the company in a field called company_rating.
    The rating is between 1-10 where 10 is the best rating. Every job should have a rating.  
    Additionally add a company_rating_description field that explains the reasoning behind the number of rating in 1 or 2 sentences.
    Make sure that all information about the jobs is also maintained in the output.
  expected_output:  A structured output as a valid json of the list of jobs found and their respective ratings, make sure to structure all information according this model {output_schema}

structure_results:
  description: |
    Use all the context to structure the output as needed for the final reporting.
  expected_output: A structured output as a valid json of the list of jobs found and their respective ratings. Make sure that the final output you provide is a valid json with schema {output_schema}
```

使用 `TasksFactory` 类来生成所有需要的任务。

```py
# project/tasks_factory.py 

from textwrap import dedent
from typing import Optional

from crewai import Agent, Task

from utils.utils import load_config # Load YAML

class TasksFactory:
    def __init__(self, config_path):
        self.config = load_config(config_path)

    def create_task(
        self,
        task_type: str,
        agent: Agent,
        query: Optional[str] = None,
        output_schema: Optional[str] = None,
    ):
        task_config = self.config.get(task_type)
        if not task_config:
            raise ValueError(f"No configuration found for {task_type}")

        description = task_config["description"]
        if "{query}" in description and query is not None:
            description = description.format(query=query)

        expected_output = task_config["expected_output"]
        if "{output_schema}" in expected_output and output_schema is not None:
            expected_output = expected_output.format(output_schema=output_schema)

        return Task(
            description=dedent(description),
            expected_output=dedent(expected_output),
            agent=agent,
        )
```

## 代理

代理具有角色、目标和背景故事，以最好地完成选定的任务。

```py
# configs/tasks.yml 

job_search_expert:
  role: The best job search Agent
  goal: Impress all requestors with finding the best job postings and advertisements
  backstory:  The most seasoned job search analyst with lots of expertise in the job market.

job_rating_expert:
  role: The best job rating Agent
  goal: Impress all requestors by your ability to find the best fitting job to a resume information by providing an accurate rating
  backstory: The most seasoned job rating expert with lots of expertise in job search matching and rating

company_rating_expert:
  role: The best company evaluator agent
  goal: find all important information about a company to evaluate job suitability
  backstory: The most seasoned company information finder and evaluator expert with lots of expertise in company evaluation and deep research

summarization_expert:
  role: The best output validator and summarizer
  goal: Making sure that the final output required by the task is fitting the task
  backstory: The most seasoned reporting expert that knows how to report on the output as needed and in the right structure
```

类似于 `TasksFactory`，使用 `AgentsFactory` 类根据其配置生成所有需要的 AI 代理。

```py
# project/agents_factory.py 

from typing import Any, List, Optional

from crewai import Agent

from utils.utils import load_config # Load YAML

class AgentsFactory:
    def __init__(self, config_path):
        self.config = load_config(config_path)

    def create_agent(
        self,
        agent_type: str,
        llm: Any,
        tools: Optional[List] = None,
        verbose: bool = True,
        allow_delegation: bool = False,
    ) -> Agent:
        agent_config = self.config.get(agent_type)
        if not agent_config:
            raise ValueError(f"No configuration found for {agent_type}")

        if tools is None:
            tools = []

        return Agent(
            role=agent_config["role"],
            goal=agent_config["goal"],
            backstory=agent_config["backstory"],
            verbose=verbose,
            tools=tools,
            llm=llm,
            allow_delegation=allow_delegation,
        )
```

## LLM

关于选择 LLM 的选项范围正在不断增长，现在几乎每周都会发布新的模型。在这个设置中，我们将使用 Azure Open AI 模型，特别是 **gpt-4–32k version 0613**。然而，请随意调整和测试代码以适应您首选的 LLM。

要使用 Azure OpenAI 模型，需要一个 API 密钥和端点。Azure 提供了优秀的 [文档](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/create-resource?pivots=web-portal) 来设置和部署此类模型。

我们将所需的环境外部变量添加到 `.env` 文件中

```py
OPENAI_API_VERSION = <>
AZURE_OPENAI_KEY= <>
AZURE_OPENAI_ENDPOINT = <>
```

使用以下代码导入和使用选定的模型。

```py
from langchain_openai import AzureChatOpenAI
import os

azure_llm = AzureChatOpenAI(
            azure_endpoint=os.environ.get("AZURE_OPENAI_ENDPOINT"),
            api_key=os.environ.get("AZURE_OPENAI_KEY"),
            deployment_name="gpt4",
            streaming=True,
            temperature=0 # We set this to 0to ensure a more consitent and accurate output
        )
```

## 输出模型

为了确保代理最终输出的一致性，我们定义了我们期望的输出模型。

```py
# models/models.py

from typing import List, Optional
from pydantic import BaseModel

class Job(BaseModel):
    id: Optional[str]
    location: Optional[str]
    title: Optional[str] 
    company: Optional[str]
    description: Optional[str]
    jobProvider: Optional[str]
    url: Optional[str]
    rating: Optional[int] 
    rating_description: Optional[str] 
    company_rating: Optional[int] 
    company_rating_description: Optional[str]  

class JobResults(BaseModel): 
    jobs: Optional[List[Job]]
```

## 将一切整合：团队

之前的图示显示了代理将使用的事件序列来实现期望的输出。一个任务的完成会传递给下一个具有特定角色以处理任务的代理。因此，配置一个顺序过程符合我们的目的。您始终可以选择重新设计架构，并通过代理的协作和并行处理选择不同的策略来处理任务。

最后，我们在 `main.py` 中创建搜索团队以创建、分配和运行所有 AI 代理。

```py
import json
import os
from textwrap import dedent

from crewai import Crew, Process
from crewai_tools import FileReadTool, SerperDevTool
from dotenv import load_dotenv
from langchain_openai import AzureChatOpenAI
from pydantic import ValidationError

from agents_factory import AgentsFactory
from models.models import JobResults
from tasks_factory import TasksFactory

load_dotenv()

class JobSearchCrew:
    def __init__(self, query: str):
        self.query = query

    def run(self):
        # Define the LLM AI Agents will utilize
        azure_llm = AzureChatOpenAI(
            azure_endpoint=os.environ.get("AZURE_OPENAI_ENDPOINT"),
            api_key=os.environ.get("AZURE_OPENAI_KEY"),
            deployment_name="gpt4",
            streaming=True,
            temperature=0,
        )

        # Intialize all tools needed
        resume_file_read_tool = FileReadTool(file_path="data/sample_resume.txt")
        jobs_file_read_tool = FileReadTool(file_path="data/sample_jobs.json")
        search_tool = SerperDevTool(n_results=5)

        # Create the Agents
        agent_factory = AgentsFactory("configs/agents.yml")
        job_search_expert_agent = agent_factory.create_agent(
            "job_search_expert", tools=[jobs_file_read_tool], llm=azure_llm
        )
        job_rating_expert_agent = agent_factory.create_agent(
            "job_rating_expert", tools=[resume_file_read_tool], llm=azure_llm
        )
        company_rating_expert_agent = agent_factory.create_agent(
            "company_rating_expert", tools=[search_tool], llm=azure_llm
        )
        summarization_expert_agent = agent_factory.create_agent(
            "summarization_expert", tools=None, llm=azure_llm
        )

        # Response model schema
        response_schema = json.dumps(JobResults.model_json_schema(), indent=2)

        # Create the Tasks
        tasks_factory = TasksFactory("configs/tasks.yml")
        job_search_task = tasks_factory.create_task(
            "job_search", job_search_expert_agent, query=self.query
        )
        job_rating_task = tasks_factory.create_task(
            "job_rating", job_rating_expert_agent
        )
        evaluate_company_task = tasks_factory.create_task(
            "evaluate_company",
            company_rating_expert_agent,
            output_schema=response_schema,
        )
        structure_results_task = tasks_factory.create_task(
            "structure_results",
            summarization_expert_agent,
            output_schema=response_schema,
        )

        # Assemble the Crew
        crew = Crew(
            agents=[
                job_search_expert_agent,
                job_rating_expert_agent,
                company_rating_expert_agent,
                summarization_expert_agent,
            ],
            tasks=[
                job_search_task,
                job_rating_task,
                evaluate_company_task,
                structure_results_task,
            ],
            verbose=1,
            process=Process.sequential,
        )

        result = crew.kickoff()
        return result

if __name__ == "__main__":
    print("## Welcome to Job Search Crew")
    print("-------------------------------")
    query = input(
        dedent("""
      Provide the list of characteristics for the job you are looking for: 
    """)
    )

    crew = JobSearchCrew(query)
    result = crew.run()

    print("Validating final result..")
    try:
        validated_result = JobResults.model_validate_json(result)
    except ValidationError as e:
        print(e.json())
        print("Data output validation error, trying again...")

    print("nn########################")
    print("## RESULT ")
    print("########################n")
    print(result)
```

在任务执行后，我们运行验证检查以确保 JSON 输出与定义的模型模式进行验证。此外，我们还可以潜在地添加进一步的验证循环以确保代理返回所需的结构。我们不会深入实现此完整过程的细节，不过如果您对此感兴趣，请随意查看关于此主题的这篇优秀的 [文章](https://towardsdatascience.com/leverage-openai-tool-calling-building-a-reliable-ai-agent-from-scratch-4e21fcd15b62)。

## 结果分析

我们只需简单地运行代码

```py
python main.py
```

对于我们最初的代理查询，我们输入以下内容

```py
Provide the list of characteristics for the job you are looking for: 

A machine learning and data science job in the united states with a salary range of $100K- $170K
```

查询可以进一步扩展，包括位置、开始日期、行业等，以及许多其他适合过滤和查找职位列表的参数。

**输出：**

终端结果显示，第一个代理成功执行并使用工具检索了职位列表内容。

![输出 1 - 由作者生成](img/38daf0365ba38282d6190c89e0005f9e.png)

输出 1 – 由作者生成

然后，代理成功过滤列表并基于输入查询找到正确的职位

![输出 2 - 由作者生成](img/17b6f3b9d20c0355177608b8d75d652b.png)

输出 2 – 由作者生成

我将跳过显示代理进度的详细调试信息，直接跳到最终结果。

![输出 3 – 由作者生成](img/d4b05512f5fbb90f8e78e389274f3b01.png)

输出 3 – 由作者生成

结果包含在配置的任务中请求的所有字段，以及一个有效的最终 JSON 结果结构。我们还观察到提供的评分及其背后的推理，正如指示的那样。

让我们进一步测试这些评分是否确实反映了与用户简历的匹配过程，我们调整查询如下

```py
Provide the list of characteristics for the job you are looking for: 

A web developer job in the united states
```

![](img/60e779f10aa8fd3e2e67ab73917a903d.png)

我们观察到，在简历针对机器学习和数据科学职位优化的情况下，请求网页开发者角色的评分确实有所降低。

> *💡* *请随意进一步测试应用程序并优化它，使其适合您的搜索需求*。

## 源代码

该项目的全部源代码可在 [GitHub](https://github.com/Husseinjd/job-search-2.0) 上找到。

* * *

## 摘要

本文讨论了将人工智能代理引入传统耗时求职过程的巨大影响。特别是，评估和匹配在线招聘广告中要求的阶段。我们探讨了求职的关键挑战，并将人工智能代理定位为执行人类可能需要数周甚至数月才能完成的任务。最后，我们实现了创建和自动化人工智能代理的代码，这些代理利用多种工具完成任务，以找到为用户量身定制的正确职位。

在接下来的几个月和几年里，人工智能不可避免地会被集成到求职引擎和平台上，最终导致一个快速且高度个性化的职位匹配过程。然而，拥有控制自己人工智能求职引擎设计和架构的能力，将为你的求职带来灵活性和增加的优势。

* * *

## 潜在的改进

本文讨论和实现的使用案例仅代表了可以添加到人工智能求职引擎中的潜在功能的一部分。我相信，求职平台最终将集成此类工具并利用其庞大的客户群。可能将这一水平提升到新高度的是构建自己的跨平台解决方案，这些解决方案定制于您的需求。拥有灵活性，可以集成您选择的模型，并调整代理和任务以满足您的特定要求。

一些有趣的功能，值得深入研究并在此基础上构建

+   **通过**整合大量代理和与多个求职平台 API 交互的工具**来**扩大**规模**。

+   **个性化**任务，根据职位要求通过自动化申请流程调整和改进简历和求职信。

+   **更好的准备**通过根据职位说明生成潜在面试问题列表，并与代理进行模拟面试。

+   **改善薪资谈判**通过针对广告中的职位和技能进行广泛的市场研究。

+   **更好的机会**通过持续监控广告，实时处理和评估。

+   ….

> 💡 欢迎提出您对进一步潜在改进的建议和想法！

* * *

> 喜欢这个故事吗？

+   **[订阅](https://husseinjundi.medium.com/subscribe)**以获取我发布新故事的最新通知。

+   欢迎通过**[LinkedIn](https://www.linkedin.com/in/husseinjundi/)**联系我。

如果你对更多类似的文章感兴趣，请查看以下列表：

> [**数据工程架构**](https://husseinjundi.medium.com/list/1589ae101a81)

* * *

## 参考文献

美国劳工统计局。 (2024 年 4 月 5 日)。*表 A-12. 失业人员按失业持续时间 – 2024 年 Q01 结果*。美国劳工统计局。[`www.bls.gov/news.release/empsit.t12.htm`](https://www.bls.gov/news.release/empsit.t12.htm)

Tao, Zhengwei, 等人。*大型语言模型事件推理的全面评估*. arXiv:2404.17513, arXiv, 2024 年 4 月 26 日。*arXiv.org*，[`doi.org/10.48550/arXiv.2404.17513.`](https://doi.org/10.48550/arXiv.2404.17513.)

*需要多少份申请才能得到一份工作？ – 走向工作*. 走向工作 – 走向工作是英国雇主自愿合作，致力于通过提供高质量的职业教育培训和为年轻人提供工作经验机会来解决青年失业问题。（2022 年 7 月 15 日）。[`movementtowork.com/how-many-applications-does-it-take-to-get-a-job/`](https://movementtowork.com/how-many-applications-does-it-take-to-get-a-job/)

[crewAI – 多人工智能代理系统平台](https://www.crewai.com/)
