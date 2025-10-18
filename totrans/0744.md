# LLM 微调 – 常见问题解答

> 原文：[`towardsdatascience.com/llm-fine-tuning-faqs-200442827c99`](https://towardsdatascience.com/llm-fine-tuning-faqs-200442827c99)

去年，我发表了一篇关于 [微调大型语言模型 (LLM)](https://towardsdatascience.com/fine-tuning-large-language-models-llms-23473d763b91) 的文章。令我惊讶的是，这成了我阅读量最高的博客之一，并导致我与客户就他们的微调问题和 AI 项目进行了几十次对话。在这里，我将总结这些对话中最常问的问题和我的回答。

![图源自 Canva.](img/96a175ca3c921f2bb0682b00933f66cd.png)

图源自 Canva。

* * *

## **什么是微调？**

我喜欢将 **[微调](https://towardsdatascience.com/fine-tuning-large-language-models-llms-23473d763b91)** 定义为 **从一个现有的（预训练的）模型开始，至少训练一个模型参数以适应特定的用例**。

重要的是要注意定义中的 "*至少训练一个模型参数*" 部分。有些人会定义微调而不包含这种细微差别（包括我在某些时候）。然而，这区分了微调与其他方法，如提示工程或前缀微调，这些方法在不修改其内部操作的情况下调整模型的行为。

> [**微调大型语言模型 (LLM)**](https://towardsdatascience.com/fine-tuning-large-language-models-llms-23473d763b91)

## **何时不进行微调**

人们倾向于认为 LLM 工程技术，如提示工程、RAG 和微调，都存在于一个光谱上，其中微调是这些其他方法的客观上更强大的版本。**然而，这是误导的**。

任何方法的**有效性将取决于用例的细节**。例如，微调在为 LLM 提供专业知识方面不如 [检索增强生成 (RAG)](https://towardsdatascience.com/how-to-improve-llms-with-rag-abdc132f76ac) 有效 [1]。

当我们考虑训练数据量时，这很有道理。例如，Llama 3.1 8B 在大约 15T 个标记 *(~1M 部小说)* 上进行了训练 [2]。一个 *健壮* 的微调数据集可能包含 1M 个标记（由每个约 1000 个标记组成的 1000 个示例），这大约是 **1000 万倍更小**！因此，与预训练期间学习到的知识相比，微调数据集中的任何 *知识* 都是微不足道的。

## **何时进行微调？**

这并不是说微调没有用。微调 AI 助手的中心好处是 **降低推理成本** [3]。

将 LLM 的输出适应特定应用的标准方式是**[提示工程](https://towardsdatascience.com/prompt-engineering-how-to-trick-ai-into-solving-your-problems-7ce1ed3b553f)**。在此方法中，**用户构建提示以从模型中获得有用的响应**。虽然这提供了一种简单灵活的方式来调整模型响应，但有效的提示可能需要详细描述所需任务以及模型可以模仿的几个示例，如下所示。

```py
--Example Prompt (before fine-tuning)--

You are an expert sentiment analysis tool. Given a text, classify its 
sentiment as "Positive," "Negative," or "Neutral." Here are some examples:

Examples
Text: "I absolutely love the new design of this product! It's user-friendly 
and looks amazing." Sentiment: Positive

Text: "The service was terrible. I had to wait for over an hour, and the staff 
was rude." Sentiment: Negative

Text: "The movie was okay. It wasn't particularly exciting, but it wasn't bad 
either." Sentiment: Neutral

Text: "I'm so happy with the customer support I received. They resolved my 
issue quickly." Sentiment: Positive

Text: "The meal was bland, and I wouldn't recommend it to anyone." Sentiment: 
Negative

Text: "The weather is unpredictable today." Sentiment: Neutral

Now analyze the following text:
Text: "[Your input text here]" Sentiment:
```

另一方面，微调可以通过直接在示例上训练模型来压缩提示的大小。较短的提示意味着推理时使用的标记更少，从而降低计算成本并加快模型响应速度[3]。例如，经过微调后，上述提示可以压缩为以下内容。

```py
--Example Prompt (after fine-tuning)--

You are an expert sentiment analysis tool. Given a text, classify its 
sentiment as "Positive," "Negative," or "Neutral."

Analyze the following text:
Text: "[Your input text here]" Sentiment:
```

## **RAG 与微调有何不同**？

我们已经提到了 RAG 和微调表现良好的情况。然而，鉴于这是一个常见问题，值得再次强调每种方法何时效果最佳。

**RAG**是指我们将**相关上下文注入 LLM 的输入提示中，以便它可以生成更有用的响应**。例如，如果我们有一个特定领域的知识库（例如，内部公司文档和电子邮件），我们可能会识别与用户查询最相关的项目，以便 LLM 能够以准确和易于理解的方式综合信息。

> [**如何使用 RAG 改进 LLM**](https://towardsdatascience.com/how-to-improve-llms-with-rag-abdc132f76ac)

这里提供了一些关于何时使用每种方法的指导。

+   **RAG**：任务所需的知识在网络上不常见或不可用，但可以存储在数据库中

+   **微调**：任务所需的知识已经内置到模型中，但您想减少提示大小或提高响应质量

+   **RAG + 微调**：任务需要专业知识，我们希望减少提示大小或提高响应质量

注意，这些方法不是相互排斥的。事实上，Facebook 研究人员最初提出的原始 RAG 系统就是使用微调来更好地利用检索到的信息生成响应[4]。

## **我该如何选择模型**？

大多数最先进的语言模型都是在类似的数据集上以类似的方式进行训练。因此，**在用例中，可比模型的性能差异通常可以忽略不计**。

然而，性能只是对人工智能项目重要的许多考虑因素之一。其他还包括隐私、技术要求和成本。

### **开放式权重与闭式权重？**

开放式权重模型的参数对公众是可访问的，而闭式权重模型的参数则不是。

+   **开放式权重模型**：Llama (Meta), Mistral, Gemma (Google), Phi (Microsoft)

+   **闭式权重模型**：GPT 3+ (OpenAI), Claude (Anthropic), Gemini (Google)

在决定采用开放权重与封闭权重时，主要考虑因素是**隐私**和**灵活性**。例如，一些项目可能对用户数据可以发送到何处有严格的规定，这可能会使只能通过 API 访问的模型无效。

另一方面，一些用例需要比封闭权重模型 API 提供的更大的灵活性，例如在模型中重新训练特定参数或访问中间模型表示。

### **有多大？**

另一个关键问题是应该使用多大规模的模型。这涉及到**模型性能和推理成本之间的权衡**。

我推荐的方法是先从大的模型开始，以确认期望的性能是可实现的，然后逐渐探索更小和更小的模型，直到性能低于所需水平。从这里，可以根据用例评估哪种尺寸选择提供最大的投资回报率。

### **指令微调还是基础模型？**

今天的最流行的大型语言模型都经历了**指令微调**。在这个过程中，一个**初始的基础模型被微调以响应用户查询**。

我遇到的大多数商业案例都涉及**人工智能聊天机器人或助手**。对于这类应用，**指令微调模型是最佳选择**。

然而，在某些情况下，直接使用基础模型可能效果更好。具体来说，如果**大型语言模型（LLM）不用于问答或对话任务**。

## **如何准备微调数据？**

虽然大部分注意力都集中在模型排行榜和微调方法上，但这些相对于训练数据集的质量来说是次要的。换句话说，你用于微调模型的数据将是其性能的关键驱动因素。

根据我的经验，大多数客户都希望制作一个"*定制聊天机器人*"或"*ChatGPT for X*"。在这些情况下，最佳的微调方法是所谓的**监督微调**。这包括**生成一组示例查询-响应对**，从中模型可以被微调。

例如，如果我想微调一个 LLM 来回答[YouTube](https://youtu.be/4RAvJt3fWoI?t=1813)上的观众问题，我需要收集一组包含问题和我的相关回答的评论。关于这个具体例子，可以在 YouTube 上查看代码演示。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2F4RAvJt3fWoI%3Fstart%3D1813%26feature%3Doembed%26start%3D1813&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D4RAvJt3fWoI&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2F4RAvJt3fWoI%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2F4RAvJt3fWoI%3Fstart%3D1813%26feature%3Doembed%26start%3D1813&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D4RAvJt3fWoI&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2F4RAvJt3fWoI%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## **高级微调**

本文的大部分内容都集中在调整大型语言模型以创建人工智能助手。尽管这种用例很受欢迎，但这只是模型微调的相对狭窄应用。

### 分类

我们还可以通过**微调语言模型**来进行分类任务，例如分类支持票据等级、检测垃圾邮件或确定客户评论的情感。这种经典的微调方法被称为**迁移学习**，其中我们**替换语言模型的头部以执行新的分类任务**。

### 文本嵌入

微调还可以应用于**[文本嵌入](https://towardsdatascience.com/text-embeddings-classification-and-semantic-search-8291746220be)**，这是目前最常用于在 RAG 系统中形成向量数据库的。现成的文本嵌入模型的一个主要缺点是它们可能在特定领域的语言或术语上表现不佳。为特定领域微调文本嵌入模型可以帮助克服这一点。

### 压缩

**[模型压缩](https://towardsdatascience.com/compressing-large-language-models-llms-9f406eea5b5e)**旨在**在不牺牲性能的情况下减小 LLM 的大小**。虽然这不一定符合上述微调定义，但它与*适应特定用例的模型*的精神相同。三种流行的压缩技术包括量化、剪枝和知识蒸馏。

## 接下来是什么？

在这里，我总结了过去 12 个月收到的最常见的微调问题。虽然微调不是所有 LLM 用例的万能药，但它具有关键优势。

如果文章中没有涵盖到你的问题，请在评论区留言，我会分享我的想法 🙂

* * *

**我的网站**: [`www.shawhintalebi.com/`](https://www.shawhintalebi.com/)

> [**大型语言模型（LLMs）**](https://shawhin.medium.com/list/8e009ae3054c)

[1] [`arxiv.org/abs/2312.05934`](https://arxiv.org/abs/2312.05934)

[2] [Llama 3 论文](https://arxiv.org/abs/2407.21783)

[3] [OpenAI API 文档](https://platform.openai.com/docs/guides/fine-tuning)

[4] [原始 RAG 论文](https://arxiv.org/abs/2005.11401)
