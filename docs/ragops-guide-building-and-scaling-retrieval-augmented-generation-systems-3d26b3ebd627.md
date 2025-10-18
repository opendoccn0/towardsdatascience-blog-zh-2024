# RAGOps 指南：构建和扩展检索增强生成系统

> 原文：[`towardsdatascience.com/ragops-guide-building-and-scaling-retrieval-augmented-generation-systems-3d26b3ebd627`](https://towardsdatascience.com/ragops-guide-building-and-scaling-retrieval-augmented-generation-systems-3d26b3ebd627)

### 学习检索增强生成

![RAG 操作（来源：作者使用 Dall-E 3 生成的图像）](img/291caa2e3fc5850c7524a04b528ea9e0.png)

RAG 操作（来源：作者使用[Dall-E 3](https://openai.com/index/dall-e-3/)生成的图像）

检索增强生成（RAG）可能是生成 AI 世界和由大型语言模型驱动的应用中最广泛应用的技巧之一，这也许不会让人感到惊讶。实际上，根据[DataBricks 报告](https://intelliarts.com/blog/retrieval-augmented-generation-language-models/#:~:text=As%20evidence%2C%20Databricks%20reports%20that,RAG%20seems%20more%20than%20beneficial.)，超过 60%的由 LLM 驱动的应用以某种形式使用了 RAG。因此，在全球 LLM 市场中，目前估值约为 60 亿美元，年增长率接近 40%（[来源](https://www.grandviewresearch.com/industry-analysis/large-language-model-llm-market-report)），RAG 无疑成为那些需要掌握的关键技巧之一。

建立一个 PoC RAG 管道在今天并不太具有挑战性。有现成的代码示例利用像[LangChain](https://github.com/abhinav-kimothi/A-Simple-Guide-to-RAG)或[LlamaIndex](https://docs.llamaindex.ai/en/stable/optimizing/production_rag/)这样的框架，以及像[RAGArch](https://www.llamaindex.ai/blog/ragarch-building-a-no-code-rag-pipeline-configuration-one-click-rag-code-generation-tool-powered-b6e8eeb70089?utm_source=chatgpt.com)、[HelloRAG](https://hellorag.ai/)等无代码/低代码平台。

> [**与文档对话：释放 LLMs 和 LangChain 的强大功能**](https://medium.com/@abhinavkimothi/conversing-with-documents-unleashing-the-power-of-llms-and-langchain-397838127fd)

另一方面，一个生产级的 RAG 系统由几个针对生成 AI 应用而特定的专用层组成，这些层补充了标准的软件架构。所有这些层堆叠在一起，并得到技术基础设施的支持，创建了一个健壮的 RAG 系统设计。我们将这称为 RAG 的操作堆栈，或称为***RAGOps 堆栈***。

* * *

在这篇博客文章中，我们将详细讨论 RAGOps 堆栈的组件。在深入探讨堆栈的各个层级之前，我们将通过快速介绍 RAG 和 RAG 系统的整体结构来构建一个背景。本博客将包括以下部分：

+   **检索增强生成简介** – 这一节将涵盖 RAG 的“是什么”和“为什么”，以及一些实际应用案例。

+   **RAG 系统的结构** – 在这里，我们将查看 RAG 管道的核心组件以及与 RAG 相关的一些挑战。

+   **RAG 操作栈**：本节将介绍核心 RAG 管道之外的 Ops 栈。

+   **关键层**：本节将讨论生产 RAG 系统必须的四个层。这些是数据层、模型层、部署层以及应用编排层。

+   **基本层**：本节涵盖了增强 RAG 系统性能、可靠性和安全性的重要层。这里包括提示层、缓存层、安全与隐私层以及评估与监控层。

+   **增强层**：本节涵盖了针对特定用例的一些层，如人机交互、可解释性、个性化等，这些层是根据业务需求定制的。

+   **最佳实践**：最后的讨论将关注某些挑战以及克服这些挑战的最佳实践。

如果您已经熟悉 RAG 管道并且对 RAGOps 栈更感兴趣，您可以跳过前两节，从第三部分开始阅读。我希望您会发现这篇文章像我在研究和撰写它时一样有趣。让我们开始吧。

* * *

在我们开始之前，请原谅我的一些无耻的自我推销。这篇博客基于我的书《检索增强生成简单指南》的第七章。如果您喜欢这里的内容，并希望构建能够充分发挥其潜力的上下文 AI 系统，这本书将是一个良好的起点。在 manning.com 上可以以折扣价提前获取。请点击以下我的联盟链接以获取您的副本。

> [**《检索增强生成简单指南》**](https://www.manning.com/books/a-simple-guide-to-retrieval-augmented-generation?utm_source=kimothi&utm_medium=affiliate&utm_campaign=book_kimothi&a_aid=kimothi&a_bid=bf40dff6&chan=mm_email)

* * *

## 检索增强生成简介

2022 年 11 月 30 日将被铭记为人工智能的一个分水岭时刻。OpenAI 发布了 ChatGPT，世界为之着迷。自那时起，我们已接近两年，像生成 AI、大型语言模型（LLMs）、transformers 这样的术语获得了前所未有的普及。这要归功于 LLMs 处理和生成自然语言（最初是文本，但现在甚至包括图像和其他数据模态）的非凡能力。

[LLMs 是利用称为 transformers 架构的架构在大量数据上训练的大型机器学习模型](https://medium.com/@abhinavkimothi/3-llm-architectures-f527ed781ba9)。鼓励您阅读更多关于 transformers 和 LLMs 的内容。为了理解 RAG，重要的是要了解 LLMs 旨在根据一系列单词预测下一个单词。

![一个 LLM 是根据一系列标记预测下一个标记的预测器。上图展示了 LLM 的“仅解码器”方法。（来源：作者图片）](img/505efa7d6d13d1d5e51e667a3e3cf536.png)

一个 LLM 是在给定一系列标记的情况下预测下一个标记的预测器。上面的插图显示了 LLMs 的“仅解码器”方法。（来源：作者图片）

* * *

*如果您感兴趣，Sebastian Raschka [新书](https://sebastianraschka.com/)深入探讨了 LLMs 的训练，非常值得一读。请点击以下我的联盟链接获取您的副本 -*

> [**从零开始构建大型语言模型**](https://www.manning.com/books/build-a-large-language-model-from-scratch?utm_source=kimothi&utm_medium=affiliate&utm_campaign=book_kimothi&a_aid=kimothi&a_bid=bf40dff6&chan=mm_email)

* * *

LLMs 的使用量激增。用户可以写电子邮件、为他们的 Instagram 照片添加标题、与 ChatGPT 进行轻松对话，甚至生成像这样的博客。然而，随着使用量的增加，期望也爆炸式增长。从高层次来看，任何 LLM 及其构建的应用程序都有三个期望。我们期望 LLMs 是**全面的**，即知道一切，是**最新的**，即与信息保持更新，并且每次都是**事实正确的**。另一方面，LLMs 的设计只是为了预测序列中的下一个单词。有三个主要限制阻止它们变得全面、最新和正确 –

+   **知识截止日期**：训练一个 LLM 既昂贵又耗时。它需要大量的数据，并且需要几周甚至几个月的时间来训练一个 LLM。因此，LLMs 训练所使用的数据并不总是最新的[知识截止日期](https://otterly.ai/blog/knowledge-cutoff/)。在此截止日期之后发生的任何事件都无法提供给模型。

+   **训练数据集限制**：正如我们之前所读到的，LLMs 已经在来自各种来源的大量数据上进行了训练，包括公开互联网。它们对非公开信息，如内部公司文件、客户信息、产品文件等，没有任何了解。LLMs 没有在非公开信息上进行训练。

+   **幻觉**：通常观察到 LLMs 提供的回答在事实上是不正确的。尽管在事实上是不正确的，但 LLMs 的回答听起来非常自信且合法。这种被称为“自信地撒谎”的特性，即[幻觉](https://www.ibm.com/topics/ai-hallucinations)，已被证明是 LLMs 最大的批评之一。

![LLMs 的期望与现实（来源：作者图片）](img/29c8ae402c7fa53f9176c316afa745ce.png)

LLMs 的期望与现实（来源：作者图片）

这意味着这项技术没有用吗？绝对不是——炒作现在已经平息。由于 LLM 在理解语言方面的巨大能力，它们可以以极高的效率消费和处理信息。如果你能将 LLM 指向信息源，它就可以处理这些信息，生成基于源信息的准确结果。这个信息源可以是你的公司文件、第三方数据库，甚至是互联网。

* * *

这是检索增强生成的核心思想，在 2024 年，它是生成式 AI 应用中最广泛使用的技术之一。

### 什么是 RAG？

简而言之，检索增强生成是一种技术，它为 LLM 提供可能没有但回答用户查询（或我们称之为生成式 AI 术语中的提示）所必需的信息。为了理解 RAG，让我们了解两个关于“记忆”的概念——

+   **[参数记忆](https://arxiv.org/abs/2005.11401)**：你可能知道，LLM 本身就是知识库的奇迹。基于它们训练的数据，它们存储了事实信息。这种存储的概念，是 LLM 固有的，也被称为‘**参数记忆**’或存储在模型参数中的记忆。但我们一直在讨论，这种参数记忆由于三个限制而不足。

+   **[非参数记忆](https://arxiv.org/abs/2005.11401)**：为了使 LLM 更有用，它们还需要存储在参数记忆之外的信息。这可以被视为‘**非参数记忆**’或不在模型参数中存储的记忆。

> 通过提供访问外部**非参数信息源**的方式，从而使得 LLM 能够生成对用户查询的准确响应的技术，被称为**检索增强生成**。

![从概念上讲，一个 LLM 如果能够访问非参数记忆，将能够提供全面、最新和正确的响应。这就是检索增强生成的理念。（来源：作者图片）](img/ed249caa2585cb58aa814ec853576991.png)

从概念上讲，一个 LLM 如果能够访问非参数记忆，将能够提供全面、最新和正确的响应。这就是检索增强生成的理念。（来源：作者图片）

> [**上下文至关重要：RAG 在语言模型中的重要性**](https://medium.com/the-rag-explorer/context-is-key-the-significance-of-rag-in-language-models-29a7e8610843)

在某种程度上，RAG 可以补充 LLM 内部知识，通过无限的外部非参数记忆。外部来源的数据可以引用以增加信任和可靠性。也已经证明，RAG 系统不太容易产生幻觉。让我们继续构建这个系统，看看 RAG 是如何工作的。

* * *

### 它是如何工作的？

系统的核心仍然是一个 LLM（可以是大型或小型，开源或专有，基础或微调）。我们都知道，当我们提示 LLM 时，它会生成一个响应。但我们一直在说，这些响应可能是次优和不准确的。如果我们能找到一种方法在信息存储库或知识库中搜索以获取准确的信息来源，然后将这些信息添加到提示中并传递给 LLM，我们就可以期待 LLM 生成准确且基于可验证来源的响应。

为了实现这种信息和检索，系统引入了一个检索组件。因此，现在过程的三个步骤变为：

+   准确信息的检索，

+   使用检索到的信息增强用户提示，

+   最后，使用 LLM 生成准确且具有上下文的相关响应。

![三步检索增强生成（来源：作者图片）](img/3f044c205effb18ce1e5c73bffe897aa.png)

三步检索增强生成（来源：作者图片）

* * *

### **RAG 的实际应用**

RAG 不仅仅是一个理论上的练习。如今，RAG 系统为搜索引擎如 Perplexity、Google 和 Bing，高级问答系统，以及客户支持机器人等对话代理提供动力。RAG 还使 AI 生成内容个性化，并在教育工具和法律研究等众多领域得到应用。

RAG 系统在生产中的某些用例包括 –

1.  **搜索引擎体验**：传统的搜索结果以按相关性排序的页面链接列表的形式显示。最近，[Google 搜索](https://blog.google/products/search/generative-ai-search/)、[Perplexity](https://www.perplexity.ai/)、[You.com](https://you.com/)已经使用 RAG 以自然语言呈现连贯的文本，并带有来源引用。事实上，搜索引擎公司现在正在构建以 LLM 为先的搜索引擎，其中 RAG 是算法的基石。甚至[ChatGPT 现在也有网络搜索模式](https://openai.com/index/introducing-chatgpt-search/)。

1.  **对话代理**：使用 RAG，LLM 可以被定制为产品/服务手册、领域知识、指南等。代理还可以根据用户的查询将用户路由到更专业的代理。[SearchUnify 有一个由 LLM+RAG 驱动的对话代理](https://www.searchunify.com/blog/introducing-searchunify-virtual-assistant-suva-an-llm-powered-chatbot-for-proactive-support/)，为他们的用户提供服务。

1.  **实时事件评论**：想象一下像体育或新事件这样的活动。检索器可以通过 API 连接到实时更新/数据，并将这些信息传递给 LLM 以创建虚拟评论员。这些还可以通过文本到语音模型进行增强。[IBM 利用这项技术为 2023 年美国公开赛进行了评论](https://www.sportsbusinessjournal.com/Articles/2023/08/29/us-open-ibm-usta.aspx#:~:text=AI%20Commentary%20is%20built%20across,generative%20and%20analytical%20AI%20output.).

1.  **内容生成**：LLM 最广泛的应用可能是在内容生成方面。使用 RAG，生成可以针对读者个性化，融入实时趋势，并具有上下文相关性。[Yarnit 是一个基于 AI 的内容营销平台，它使用 RAG 执行多项任务。](http://www.yarnit.app/)

1.  **个性化推荐：**推荐引擎在数字经济中已经是一个变革性的因素。LLM（大型语言模型）能够推动内容推荐领域的下一波进化。查看[Aman 的博客](https://aman.ai/recsys/LLM/)，了解 LLM 在推荐系统中的效用。

1.  **虚拟助手**：像 Siri、[Alexa](https://venturebeat.com/business/amazon-announces-new-generative-ai-version-of-alexa/)和其他虚拟个人助手现在正在使用 LLM 来增强用户体验。结合更多关于用户行为的上下文，这些助手可以变得高度个性化。

> [**创造影响：聚焦 6 个实用的检索增强生成应用案例**](https://medium.com/the-rag-explorer/creating-impact-a-spotlight-on-6-practical-retrieval-augmented-generation-use-cases-b76c41e3f276)

那么，你该如何构建一个呢？

* * *

## **RAG 系统的结构**

要构建一个支持 RAG（检索增强生成）的系统，需要组装几个组件。这包括创建和维护系统的非参数化记忆，或知识库。另一个必需的过程是促进实时交互的过程，通过向 LLM（大型语言模型）发送提示并接受其响应，中间包含检索和增强步骤。评估是另一个关键组件，确保系统的有效性。所有这些系统组件都需要一个强大的服务基础设施的支持。

### **RAG 管道概述**

检索、增强和生成组件构成了用户实时交互的**生成管道**。生成管道从知识库中检索信息。因此，建立能够创建和维护知识库的过程至关重要。这是通过另一个被称为**索引管道**的管道来完成的。

**索引管道**

用于为 RAG 应用创建知识库的流程集合形成了***索引管道***。它是一个非实时管道，定期更新知识库。索引管道可以概括为五个步骤——

**步骤 1 :** 连接到之前确定的外部来源

**步骤 2 :** 从这些文档中提取文档并解析文本

**步骤 3 :** 将长篇文本分解成更小的、易于管理的部分

**步骤 4 :** 将这些小块转换为合适的格式

**步骤 5 :** 存储这些信息

在以下博客中了解更多关于索引管道的信息 –

> [**上下文是关键：RAG 在语言模型中的重要性**](https://medium.com/the-rag-explorer/context-is-key-the-significance-of-rag-in-language-models-29a7e8610843)
> 
> [**分解它：更好的 RAG 的分块技术**](https://towardsdatascience.com/breaking-it-down-chunking-techniques-for-better-rag-3fd288bf25a0)

**生成管道**

用于从知识库中搜索和检索信息以生成对用户查询的响应的流程集合构成了***生成管道***。它促进了与用户的实时互动。这也可以归纳为五个步骤。

**步骤 1**：用户向我们的系统提出问题

**步骤 2**：系统搜索与输入问题相关的信息

**步骤 3**：检索与输入问题相关的信息，并将其添加到输入问题中

**步骤 4**：将这个问题 + 信息传递给 LLM

**步骤 5**：LLM 以上下文回答的形式作出回应

> [**更好的 RAG 系统的 7 个检索指标**](https://pub.towardsai.net/7-retrieval-metrics-for-better-rag-systems-f04c098abbe7)
> 
> [**RAG 价值链：大型语言模型信息增强中的检索策略**](https://generativeai.pub/rag-value-chain-retrieval-strategies-in-information-augmentation-for-large-language-models-3a44845e1e26)

下面的图示说明了两个管道结合形成 RAG 系统的核心。

![索引管道和生成管道结合形成核心 RAG 系统（来源：作者图片）](img/af78f518b4030b2e10d5bcc24c88de40.png)

索引管道和生成管道结合形成核心 RAG 系统（来源：作者图片）

* * *

### **RAG 系统的关键组件**

除了两个管道之外，我们还可以考虑 RAG 系统中需要的一些其他组件。

RAG 启用系统的核心组件包括 –

+   **数据加载** 组件：连接到外部来源，提取并解析数据

+   **数据拆分** 组件：将大块文本拆分成更小的、易于管理的部分

+   **数据转换** 组件：将文本数据转换为更合适的格式

+   **存储** 组件：将数据存储以创建系统的知识库

这四个组件以上完成了索引管道

![索引管道的四个组件有助于创建知识库（来源：作者图片）](img/951acf099760cb6fabbaca97c088ac54.png)

索引管道的四个组件有助于创建知识库（来源：作者图片）

+   **检索器**：负责从存储中搜索和获取信息

+   **LLM 设置**：负责生成对输入的响应

+   **提示管理**：允许增强检索到的信息到原始输入

这三个组件完成了生成管道

![生成管道的三个组件使得 RAG（Retrieval-Augmented Generation）系统的实时查询响应过程成为可能（来源：作者图片）](img/f4bc940103204f0f9db4e654c7782c29.png)

生成管道的三个组件使得 RAG（Retrieval-Augmented Generation）系统的实时查询响应过程成为可能（来源：作者图片）

+   **评估**组件：在部署前后衡量系统的准确性和可靠性

+   **监控**：跟踪 RAG 启用系统的性能并帮助检测故障

+   **服务基础设施**：除了促进部署和维护外，还确保各种系统组件的无缝集成以实现最佳性能。

其他组件包括**缓存**，有助于存储先前生成的响应以加速类似查询的检索，**安全措施**以确保符合政策、法规和社会责任，以及**安全性**以保护 LLM 免受如提示注入、数据中毒等攻击

![一个产品级 RAG 启用系统的核心组件（来源：作者图片）](img/63e5660a37a2cd2731eac25cbd4b4fa5.png)

一个产品级 RAG 启用系统的核心组件（来源：作者图片）

这种高级解剖结构是 RAG 强大操作堆栈背后的直觉。现在让我们更深入地探讨 RAGOps 堆栈。

* * *

如果你感兴趣，想用 LangChain 在 Python 中编写一个简单的 RAG 管道，请查看以下仓库 –

> [**GitHub – abhinav-kimothi/A-Simple-Guide-to-RAG: 这个仓库是示例的源代码**](https://github.com/abhinav-kimothi/A-Simple-Guide-to-RAG)

* * *

## **RAGOps 堆栈**

标准软件应用堆栈可能包括数据库、运行时、前端框架、操作系统、中间件等层。RAG 系统包括额外的组件。这些可能是索引管道的必要组件，如向量存储和嵌入模型。[知识图谱](https://www.ibm.com/topics/knowledge-graph#:~:text=IBM-,What%20is%20a%20knowledge%20graph?,illustrates%20the%20relationship%20between%20them.)正变得越来越流行的索引结构。生成组件可以有不同的语言模型。提示管理正变得越来越复杂。

RAG 和 LLM（大型语言模型）应用的生产生态系统仍在不断发展。早期工具和设计模式已经出现。RAGOps（RAG 操作）指的是在生产环境中部署、维护和优化 RAG 系统的操作实践、工具和流程

> **注意**：RAG，就像通用的生成式 AI 一样，是一项不断发展的技术，因此操作堆栈也在不断演变。您可能会发现不同的定义和结构。

RAGOps 堆栈可以被视为三个类别的层——

1.  **关键层**，这些层对于 RAG 系统的运行至关重要。如果这些层中的任何一个缺失或不完整，RAG 系统很可能会失败。

1.  **基本层**，这些层对于系统的性能、可靠性和安全性至关重要。这些基本组件将系统提升到为用户提供价值的标准。

1.  **增强层**，这些层可以提高系统的效率、可扩展性和可用性。这些组件用于使 RAG 系统变得更好，并且基于最终需求来决定。

![RAGOps 堆栈可以被视为三个类别的层（来源：作者图片）](img/2b65920c250d833f751d9d3245fc3743.png)

RAGOps 堆栈可以被视为三个类别的层（来源：作者图片）

* * *

让我们逐一讨论这些层。

## RAGOps 堆栈：关键层

关键层使 RAG 系统的两个核心管道——索引管道和生成管道得以运行。堆栈中有四个关键层。

### **数据层**

负责从源系统收集数据、将其转换为可用格式并存储以供高效检索的数据层。它可能包含三个组件——

1.  **数据摄取**组件从源系统（如数据库、内容管理系统、文件系统、API、设备等）以及互联网收集数据。**数据摄取工具**：[AWS Glue](https://aws.amazon.com/glue/)、[Azure Data Factory](https://azure.microsoft.com/en-in/products/data-factory/?ef_id=_k_CjwKCAiAl4a6BhBqEiwAqvrquuA3VVnprqCI2diCSwwl06WFJKM0ec-ZwB-nJZovpAKS0qZVnMY9LRoCvE8QAvD_BwE_k_&OCID=AIDcmmf1elj9v5_SEM__k_CjwKCAiAl4a6BhBqEiwAqvrquuA3VVnprqCI2diCSwwl06WFJKM0ec-ZwB-nJZovpAKS0qZVnMY9LRoCvE8QAvD_BwE_k_&gad_source=1&gclid=CjwKCAiAl4a6BhBqEiwAqvrqusTuzd1-FKdlR4pZ-zDk1Hsp8OmEVBi8ByAzVxDf7yOuOhhXHaXqbBoCiSMQAvD_BwE)、[Google Cloud Dataflow](https://cloud.google.com/shell/docs/cloud-shell-tutorials/deploystack/etl-pipeline?gad_source=1&gclid=CjwKCAiAl4a6BhBqEiwAqvrqusTuzd1-FKdlR4pZ-zDk1Hsp8OmEVBi8ByAzVxDf7yOuOhhXHaXqbBoCiSMQAvD_BwE)、Fivetran、Apache NiFi、[Apache Kafka](https://kafka.apache.org/)、Airbyte 是可用于使用的几种工具之一。对于快速原型设计和概念验证（PoC），LangChain 和 LlamaIndex 等框架内置了可以帮助连接到某些源并提取信息的函数。

1.  **数据转换**组件将摄取的数据从原始形式转换为可用的形式。分块、嵌入、清理、元数据创建等过程都是这一层的责任。**数据转换工具**：AWS Glue、Azure Data Factory、Google Cloud Dataflow、Fivetran、Apache NiFi、Apache Kafka、Airbyte、Apache Spark、dbt、[Unstructured.io](https://unstructured.io/)等。

1.  **数据存储**组件以允许快速高效检索的方式存储转换后的数据。这包括文档存储、向量存储和图存储。**数据存储工具**：[Pinecone 是一个完全托管的云原生服务向量数据库服务。Milvus、Qdrant 和 Chroma 是开源向量数据库之一](https://docs.google.com/spreadsheets/d/170HErOyOkLDjQfy3TJ6a3XXXM1rHvw_779Sit-KT7uc/edit?gid=0#gid=0)。像 redis、S3 等文档存储可以用来存储原始文件。[Neo4j](https://neo4j.com/blog/graphrag-manifesto/)是领先的图数据存储。

![数据层：通过从源系统（来源：作者图片）提取、转换和加载数据（ETL）来创建知识库](img/a8222ad3461a562bcec5ce20eb158741.png)

数据层：通过从源系统（来源：作者图片）提取、转换和加载数据（ETL）来创建知识库

强大的数据层是高效 RAG 系统的基石。当需要模型微调时，数据层也很有用。

* * *

### **模型层**

基础模型如 LLM、嵌入等使生成式 AI 应用成为可能。这些可以是服务提供商提供的开源或专有模型。一些可以自定义训练或微调。模型层的组件包括——

1.  **模型库**包含为应用程序选择的所有模型的列表。它可以包含预训练的 LLM（基础模型）、微调模型、嵌入模型和特定任务的模型。**模型**：像 OpenAI、Google 的 Gemini、Voyage AI、Cohere 这样的提供商提供了各种嵌入模型选择，并且可以通过 HuggingFace Transformers 使用大量开源嵌入模型。OpenAI 的 GPT 系列、Google 的 Gemini 系列、Anthropic 的 Claude 系列和 Cohere 的 Command R 系列是流行的专有 LLM。Meta 的 Llama 系列和 Mistral 是开源模型，已经获得了流行。

1.  **模型训练和微调**组件负责构建自定义模型和在自定义数据上微调基础模型。这通常用于特定任务的模型和领域适应性。**模型训练和微调工具**：HuggingFace、AWS SageMaker、Azure ML 等。

1.  **推理优化**组件负责快速且经济高效地生成响应。**推理优化工具**：ONNX 和 NVIDIA TensorRT-LLM 是流行的框架，用于优化推理。

![模型层：模型库是存储所有为应用选择模型的仓库，模型训练和微调与数据层交互以获取训练数据和训练自定义模型，而推理优化组件负责模型的高效服务（来源：作者图片）](img/e96c444cbd259c3264eed0a57616d73b.png)

模型层：模型库是存储所有为应用选择模型的仓库，模型训练和微调与数据层交互以获取训练数据和训练自定义模型，而推理优化组件负责模型的高效服务（来源：作者图片）

* * *

### **模型部署**

模型部署负责使 RAG 系统对应用层可用。它处理模型的基础设施。模型部署主要有四种方法——

1.  **完全托管部署**可以由专有模型提供商提供，其中模型部署、服务和扩展的所有基础设施都由这些提供商管理和优化。**完全托管服务提供商**：OpenAI、Google、Anthropic、Cohere、AWS SageMaker、Google Vertex AI、Azure Machine Learning、HuggingFace、Amazon Bedrock。

1.  **自托管部署**由云 VM 提供商启用。模型部署在私有云或本地，基础设施由应用开发者管理。**自托管解决方案**：VM 提供商如 AWS、GCP、Azure，以及硬件提供商如 Nvidia、Kubernetes 和 Docker 用于容器化，NVIDIA Triton 推理服务器用于推理优化。

1.  **本地/边缘部署**涉及在本地硬件或边缘设备上运行模型的优化版本，确保数据隐私、降低延迟和离线功能。**本地/边缘部署解决方案**：ONNX、TensorFlow Lite、PyTorch Mobile、GGML、NVIDIA TensorRT、GPT4All。

![模型部署层管理 RAG 系统中所有模型的托管和部署基础设施，以确保高效地提供服务（来源：作者图片）](img/37d2bea4cec5c14929615fbb123114e2.png)

模型部署层管理着 RAG 系统中所有模型托管和部署的基础设施，以确保高效地提供服务（来源：作者图片）

在数据和模型层的基础上，RAG 系统的大部分基本组件已经就绪。现在我们需要一个管理数据和模型之间协调的层。这是应用编排层的责任。

* * *

### **应用编排层**

应用编排层就像一个音乐指挥在交响乐团中引导一群音乐家。它负责管理系统中其他层之间的交互。编排层的主要组件包括——

1.  **查询编排**组件负责接收和编排用户查询。所有预处理查询优化步骤，如查询分类、查询扩展、查询重写等，都由该组件编排。

1.  **检索协调**组件托管各种检索逻辑。根据来自查询编排模块的输入，它将选择适当的检索方法（密集检索或混合检索等）并与数据层交互。

1.  **生成协调**组件接收来自前一个组件的查询和上下文，并协调所有检索后的步骤。其主要功能是与模型层交互并提示 LLM 生成输出。

1.  **多代理编排**组件用于处理多个代理的 RAG，其中多个代理处理特定任务。

1.  **工作流自动化**组件有时用于管理不同组件之间数据流和移动。

**编排框架和工具**：LangChain 和 LlamaIndex。微软的 AutoGen 和 CrewAI 是多代理编排的即将推出的框架。Apache Airflow 和 Dagster 是用于工作流自动化的流行工具。

![应用编排层接受来自应用层的用户查询并将响应发送回应用层。](img/213ac2c40465b5fb35bacd0475b908e0.png)

应用编排层接受来自应用层的用户查询并将响应发送回应用层。（来源：作者图片）

* * *

这四个关键层构成了核心的 RAG 系统。这个核心系统可以与终端软件应用层交互，该应用层作为 RAG 系统和用户之间的接口。应用层可以是自定义构建的，或者利用 Streamlit、Vercel 和 Heroku 等托管平台。

![核心 RAGOps 堆栈，其中数据、模型、模型部署和应用编排层与源系统和托管服务提供商交互，并与应用层协调以与用户接口（来源：作者图片）](img/85fdb305de4294350e6b780329c8062d.png)

核心 RAGOps 堆栈，其中数据、模型、模型部署和应用编排层与源系统和托管服务提供商交互，并与应用层协调以与用户接口（来源：作者图片）

* * *

下一个层次的层提高了 RAG 系统的可靠性、性能和可用性。

* * *

## **RAGOps 堆栈：必要层**

关键层不评估或监控系统。Web 应用程序也容易受到网络攻击。延迟和成本是生成 AI 领域日益增长的关注点。为了解决这些挑战并使 RAG 系统可行，必要的层提供了帮助。

### **提示工程**

关键的应用编排层负责协调 RAG 系统组件之间的协调，同时也管理发送到 LLMs 的提示（或指令）。虽然在小规模系统中，编排层可以独立管理提示，但在更复杂的系统中，提示的数量可能达到数百甚至数千。不良的提示会导致幻觉和不完美的响应。因此，一个单独的层对于制作和管理提示是必不可少的。Azure Prompt Flow、LangChain Expression Language (LCEL)、Weights & Biases prompts、PromptLayer 等工具都很有用。

***

### **评估层**

定期评估系统的检索准确性、上下文相关性、忠实度和答案相关性是确保响应质量所必需的。TruLens by TruEra、Ragas、Weights & Biases 是常用的评估平台和框架。ARISE、RAGAS、ARES 是流行的评估框架。

一篇之前的博客详细讨论了评估。如果您对此感兴趣，请阅读一下。

> [**停止猜测，衡量您的 RAG 系统以推动真正的改进**](https://towardsdatascience.com/stop-guessing-and-measure-your-rag-system-to-drive-real-improvements-bfc03f29ede3)

***

### **监控层**

虽然评估在系统开发过程中很有用，但持续的监控确保了系统的长期健康。观察处理链的执行对于理解系统行为和识别故障点至关重要。监控层除了跟踪常规系统指标，如资源利用率、延迟和错误率外，还评估流向语言模型的信息。ARISE、RAGAS、ARES 也是用于监控的评估框架。TraceLoop、TruLens 和 Galileo 是提供监控服务的提供商的例子。

### **LLM 安全和隐私**

软件安全是一个独立且广泛的领域。在 RAG 的背景下，还有一些额外的考虑因素出现。RAG 系统需要遵循所有数据隐私法规。AI 模型容易受到操纵和中毒的影响。提示注入是通过提示进行的恶意攻击，以获取敏感信息。应采用数据保护策略，如匿名化、加密、差分隐私。这被维护在安全和隐私层。Lakera、OWASP、Lasso Security 等是可以利用的工具。

### **缓存层**

生成式 AI 模型具有高昂的成本和固有的延迟。语义缓存常见查询可以在这方面起到一定控制作用，因此是 RAGOps 堆栈的一个重要组成部分。

***

这些基本层与关键层一起堆叠，创建了一个强大、准确且高性能的 RAG 系统。

![向关键的 RAGOps 堆栈添加必要的层，为用户应用构建一个健壮的 RAG 系统铺平了道路（来源：作者图片）](img/fc29d00e7384d2dda2ea3e5f2df30bb8.png)

向关键的 RAGOps 堆栈添加必要的层，为用户应用构建一个健壮的 RAG 系统铺平了道路（来源：作者图片）

* * *

在关键和必要的层之后，RAG 系统就可以投入使用。但是，根据正在开发的应用程序的需求，可能还需要一些其他组件。

* * *

## **通过可选层增强 RAG 系统**

增强层是 RAGOps 堆栈的可选部分，但根据用例环境，它们可以带来显著的收益。这些层专注于系统的效率和可用性。

### **人机交互**

提供关键监督以减少偏差和模型幻觉。这在需要近乎完美准确性的用例中变得至关重要。

### **成本优化**

这一层有助于高效地管理资源，这对于大规模系统尤为重要。

### **可解释性和可理解性**

这一层有助于提供系统决策的透明度，对于需要问责制的领域尤为重要。

### **协作和实验**

这一层提高了生产力和迭代改进。Weights and Biases 是一个流行的平台，有助于跟踪实验。

### **多模态层**

RAG 应用不再仅仅是文本。其他模态的数据，尤其是图像，现在已成为 RAG 应用的常规功能。这一层管理适配器，将多模态数据纳入 RAG 系统。

可能还有更多这样的层，用于满足反馈、个性化、扩展等需求。理念是堆栈应该是模块化和可扩展的。

* * *

在了解了关键、必要和增强层之后，您应该准备好组合一个技术堆栈来构建您的 RAG 系统。

* * *

## 影响工具选择的因素

有几个服务提供商、工具和技术，您可以在开发 RAG 系统中使用。在我们上面的讨论中，我们已经列举了这些例子。但是，如何评估选择哪个工具呢？根据您的需求，您应该考虑七个因素。

1.  **所需的可扩展性和性能：** 估计的体积和可接受的延迟水平应指导自动扩展、向量数据库和推理优化工具的选择。

1.  **与现有堆栈的集成：** 如果您的系统已经在 AWS、GCP 或 Azure 上运行，使用与这些平台良好集成的服务可以简化开发和维护。

1.  **成本效率：** 即使是按使用付费的模型，成本也会随着规模的扩大而迅速增加。在选择模型和部署策略时，请考虑这一点。

1.  **领域适应性**：系统开发所针对的领域的特殊性将对嵌入和语言模型的选择产生重大影响。它还将决定是否需要定制训练或微调。

1.  **供应商锁定约束**：生成式 AI 是一个不断发展的领域，目前还没有明确的赢家。尽可能使用可互操作的技术。这有助于保持灵活性。

1.  **社区支持**：访问资源、教程、故障排除和定期更新可以加速开发并减少调试时间。像 HuggingFace、LangChain 等拥有活跃社区的工具有可能提供频繁的更新、插件和第三方集成。

* * *

## **生产最佳实践**

在开发或部署过程中，甚至部署后，出现一些问题是不可避免的。尽管 RAG 仍处于初级阶段，但一些常见的错误和最佳实践的趋势已经出现。

### **解决延迟**

由于预检索、检索、重新排序等，RAG 系统增加了 LLM 固有的延迟。查询分类、混合检索过滤、限制相似性搜索和缓存有助于管理这种延迟。

### **减少幻觉**

尽管 RAG 旨在减少幻觉，但它们永远不能完全消除。对于高风险应用，添加生成后的验证和人工验证可能是必要的。

### **可扩展性策略**

随着用户数量和知识库中的数据量增长，RAG 系统可能会在可扩展性方面遇到困难。如果预计使用量会迅速增长，应采用自动扩展的向量数据库和云解决方案。

### **处理隐私和安全**

LLM 可能会暴露敏感数据和 PII。PII 屏蔽、数据编辑、隐私过滤器在 RAGOps 堆栈中开始发挥重要作用。

* * *

一个全面的 RAGOps 堆栈能够构建生产级的 RAG 系统。从 RAG 的介绍开始，我们深入探讨了 RAG 系统的结构，然后跳转到对 RAGOps 堆栈层次的详细讨论。这个领域正在快速发展，每周都有新技术和用例被引入。挑战也随之而来。因此，RAGOps 堆栈注定要不断发展。

你对这次在 stack 上的讨论有什么看法？你有没有发现这个框架中有些层次放错了或者缺失了？哪一部分你觉得最有趣？请在评论中告诉我。

如果你喜欢你所读到的内容，请鼓掌、评论并分享这篇博客给你的网络。

* * *

*本文基于我由 Manning Publications 出版的书籍《检索增强生成简单指南》（[A Simple Guide to Retrieval Augmented Generation](https://mng.bz/jXJ9)）。如果你感兴趣，不妨看看。*

> [**检索增强生成简单指南**](https://www.manning.com/books/a-simple-guide-to-retrieval-augmented-generation?utm_source=kimothi&utm_medium=affiliate&utm_campaign=book_kimothi&a_aid=kimothi&a_bid=bf40dff6&chan=mm_linkedin)

* * *

![](img/aa28b11a3bc6922f68c8cf78427bf610.png)

我的名字是 Abhinav，我希望能通过[LinkedIn](https://www.linkedin.com/in/abhinav-kimothi/)、[X](https://x.com/abhinav_kimothi)、[Instagram](https://www.instagram.com/akaiworks/)和[Medium](https://medium.com/@abhinavkimothi)与您保持联系。您还可以查看我的[linktree 获取其他资源](https://linktr.ee/abhinavkimothi)。

* * *

我撰写有关机器学习、LLMs、RAG 和 AI 代理的文章。如果您对此感兴趣，请查看我的其他博客——

> [**检索增强生成的分类法**](https://pub.towardsai.net/a-taxonomy-of-retrieval-augmented-generation-a39eb2c4e2ab)
> 
> [**超越朴素 RAG：构建更智能和可靠的 AI 系统的先进技术**](https://towardsdatascience.com/beyond-na%C3%AFve-rag-advanced-techniques-for-building-smarter-and-reliable-ai-systems-c4fbcf8718b8)
> 
> [**停止猜测，衡量您的 RAG 系统以驱动真正的改进**](https://towardsdatascience.com/stop-guessing-and-measure-your-rag-system-to-drive-real-improvements-bfc03f29ede3)
> 
> [**生成式 AI 术语 - 一个不断发展的分类法，助您入门**](https://pub.towardsai.net/generative-ai-terminology-an-evolving-taxonomy-to-get-you-started-4ca487bfe2d8)
> 
> [**从 LLMs 中获得最大收益：构建用于检索增强生成的知识大脑**](https://medium.com/the-rag-explorer/getting-the-most-from-llms-building-a-knowledge-brain-for-retrieval-augmented-generation-3c1568667742)
