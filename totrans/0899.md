# 生产化 GenAI 代理：使用自动化测试评估工具选择

> 原文：[`towardsdatascience.com/productionising-genai-agents-evaluating-tool-selection-with-automated-testing-f668065e69bd`](https://towardsdatascience.com/productionising-genai-agents-evaluating-tool-selection-with-automated-testing-f668065e69bd)

## 引言

生成式 AI 代理正在改变企业与其用户和客户互动的格局。从个性化的旅行搜索体验到简化故障排除的虚拟助手，这些智能系统帮助公司提供更快、更智能、更吸引人的互动。无论是阿拉斯加航空公司重新构想客户预订，还是 ScottsMiracle-Gro 提供定制化的园艺建议，AI 代理已成为必需品。

然而，将这些代理部署到动态环境中会带来其自身的挑战。模型、提示和工具的频繁更新可能会意外地干扰这些代理的运行方式。在这篇博客文章中，我们将探讨企业如何应对这些挑战，以确保他们的 AI 代理保持可靠和有效。

## 这篇博客文章是关于什么的？

这篇文章重点介绍了一个将 GenAI 代理投入生产的实用框架，其中最关键的任务之一是：**确保它们能够有效地选择工具**。工具选择是生成式 AI 代理执行任务的核心，无论是检索天气数据、翻译文本还是优雅地处理错误情况。

我们将介绍一个专门为评估 GenAI 代理工具选择能力而设计的测试框架。该框架包括各种场景的数据集、稳健的评估方法和与 Gemini 和 OpenAI 等领先模型的兼容性。通过探索这种方法，我们将获得关于如何在动态生产环境中测试、改进和自信部署 GenAI 代理的实用见解。

***本框架的所有代码都可以在 [Github](https://github.com/heiko-hotz/genai-agent-tool-selection-testing) 上找到！***

## 我们为什么要关心？

在生产中，即使是最先进的 GenAI 代理，其表现也仅限于它们选择和使用正确工具的能力。如果一个代理未能调用正确的天气信息 API 或错误处理不支持请求，它可能会损害用户信任并扰乱业务运营。

工具选择是代理功能的核心，但它也高度易受模型更新或提示变化的影响。没有严格的测试，即使是微小的调整也可能引入回归，导致代理以不可预测的方式失败。

正因如此，一个结构化的测试框架至关重要。它允许企业早期发现问题，系统地验证变更，并确保他们的代理无论底层组件如何演变，都能保持可靠、适应性强和稳健。对于希望大规模部署 AI 代理的公司来说，投资这样的框架对于长期成功至关重要。

* * *

## 什么是 GenAI 代理？

GenAI 代理是由大型语言模型（LLMs）驱动的系统，能够执行操作——而不仅仅是生成文本。它们处理自然语言输入以理解用户意图，并与外部工具、API 或数据库交互以完成特定任务。与具有预定义规则的传统 AI 系统不同，GenAI 代理能够动态适应新的环境和用户需求。

在其核心，这些代理结合了自然语言理解和功能执行。这使得它们非常灵活，无论是直接回答问题、请求澄清还是调用外部服务完成任务。

### 真实世界的用例

GenAI 代理已经正在改变行业，证明了它们在广泛的应用中的价值。以下是一些直接来自[谷歌博客文章](https://cloud.google.com/transform/101-real-world-generative-ai-use-cases-from-industry-leaders)的例子：

> 1.  ***客户支持***：阿拉斯加航空公司正在开发自然语言搜索，为旅客提供由 AI 驱动的对话体验，类似于与知识渊博的旅行代理互动。这个聊天机器人旨在简化旅行预订，提升客户体验，并加强品牌形象。
> 1.  
> 1.  ***汽车辅助***：美国大众汽车在 myVW 应用中构建了一个虚拟助手，驾驶员可以浏览他们的车主手册并提问，例如，“我该如何更换备胎？”或“这个数字驾驶舱指示灯代表什么意思？”用户还可以使用 Gemini 的多模态功能，只需将智能手机摄像头对准仪表盘，就能看到有关指示灯的有用信息和上下文。
> 1.  
> 1.  ***电子商务***：ScottsMiracle-Gro 在 Vertex AI 上构建了一个 AI 代理，为消费者提供定制化的园艺建议和产品推荐。
> 1.  
> 1.  ***医疗保健***：HCA Healthcare 正在测试 Cati，这是一个虚拟 AI 护理助手，帮助确保当一名护理班次结束时，另一名护理班次开始时护理的连续性。他们还在使用 gen AI 来改进耗时任务的工作流程，例如临床文档，这样医生和护士就能更多地专注于患者护理。
> 1.  
> 1.  ***银行***：ING 银行旨在提供卓越的客户体验，并为员工开发了一个 gen-AI 聊天机器人，以增强自助功能并提高客户查询的答案质量。

它们展示了 GenAI 代理如何成为提高生产力、自动化工作流程以及在各个行业中提供高度个性化用户体验的核心。它们不再是仅仅支持系统——它们是业务运营中的积极参与者。

### GenAI 代理的工作原理

GenAI 代理通过结合自然语言理解和任务执行来运作，使他们能够根据用户查询执行各种操作。当用户输入请求时，代理会确定其背后的意图并决定适当的行动方案。这可能涉及直接使用其内部知识进行响应，如果关键细节缺失，则请求澄清，或者通过外部工具采取行动。

代理的工作流程是动态的，并且高度上下文感知。例如，如果查询需要访问实时数据或执行计算，代理通常会与外部工具或 API 集成。如果请求含糊不清，如“为我预订餐桌”，它可能会提示用户在继续之前指定细节，如餐厅或时间。

一旦代理确定了如何行动，它要么生成自然语言响应，要么为工具执行准备输入。完成任务后，代理会处理结果以提供清晰、可操作且与用户意图一致的输出。

从理解用户意图到执行任务，整个流程使 GenAI 代理能够以自然和用户友好的方式处理复杂的多步骤交互。

## GenAI 代理的工具选择

工具选择是 GenAI 代理最关键的能力之一，使他们能够将用户输入与外部功能桥接，以有效地执行任务。这个过程涉及根据查询的意图和代理的工具库识别最合适的工具。例如，像“将此文本翻译成法语”这样的请求会促使代理选择翻译工具，而“明天下午 3 点设置提醒”则会调用日历工具。

一旦选择了工具，代理会从查询中提取相关参数，并根据工具的规格进行格式化。例如，在像“明天东京的天气如何？”这样的与天气相关的查询中，代理会识别“东京”为地点，“明天”为日期，然后将这些输入结构化以供天气 API 使用。在调用工具后，代理会处理响应以确保其符合用户的期望。结构化数据如 JSON 会被转换为自然语言，错误信息如无效输入或不可用数据会传达给用户，通常还会提供改进建议。

通过动态选择正确的工具并精确处理输出，代理确保它可以准确高效地执行任务。这种能力是其提供无缝用户体验的基础。

### **工具选择的重要性**

工具选择是区分通用人工智能代理和简单对话聊天机器人的关键因素，它使我们能够构建强大、以行动为导向的系统。理解用户查询和生成响应是至关重要的，但识别和利用正确的工具确保代理能够在现实世界场景中采取行动。例如，选择错误的工具或输入格式不当等失误可能会让用户感到沮丧，并使他们失去对代理能力的信任。为了真正有效，工具选择必须具有鲁棒性、精确性和适应性。正是这种机制确保了通用人工智能代理不仅能够做出响应，而且真正能够在动态环境中完成任务。

### **确保代理可靠性的持续测试**

生产环境总是不断变化，这使得可靠性成为通用人工智能代理面临的最大挑战之一。模型更新、提示调整或工具目录的更改可能导致工作流程失败，这可能导致结果不正确，从而损害用户对代理的信任。

持续测试确保代理在变化发生时保持可靠和功能正常。它系统地检查核心功能，如工具选择，以尽早发现问题。例如，涉及天气工具的工作流程可能在模型更新或调整系统提示后停止工作。自动化测试可以在这些问题影响用户之前识别出这些故障，给团队快速解决问题的机会。这样，代理可以继续不间断地提供良好的结果。

此外，现实世界场景也在不断变化，持续测试帮助开发者适应他们的代理系统以应对新的任务和用例。通过使用和修改代表现实情况的数据库集，团队可以确保代理在各种用户需求下表现良好。自动化管道使这一过程可扩展且一致，直接集成到开发工作流程中。这种方法允许团队在不牺牲可靠性的情况下不断改进和扩展他们的代理。

***

## **通用人工智能代理的工具选择测试框架**

理论已经足够，让我们深入代码吧！🧑‍💻

为了解决通用人工智能代理工具选择方面的持续测试需求，我们将探讨**工具选择测试框架**。这个框架提供了一个结构化、可重复和可扩展的方法来评估和增强我们的通用人工智能代理的工具选择能力。通过测试各种现实世界场景并分析代理的响应，该框架帮助我们识别代理应用程序中的优势和劣势。

框架的核心思想相当简单：我们向 LLM 展示一系列测试用例，并观察它选择了哪些工具。每个测试用例都旨在代表代理在现实世界交互中可能遇到的具体场景。通过评估代理在这些场景中的表现，我们可以获得关于代理行为的宝贵见解，确定改进领域，并迭代优化我们的设置（例如调整系统提示）。

### **框架的优势**

+   **可重复性**：测试可以重复运行，这使得跟踪进度变得更容易。

+   **粒度**：隔离特定的工具选择决策，简化调试和有针对性的改进。

+   **可扩展性**：可以轻松扩展以适应越来越多的测试用例和工具。

+   **全面评估**：不仅考虑精确匹配，还考虑模型响应与真实情况之间的语义等价性。

+   **自带响应**：允许使用这个框架的数据集并创建自己的响应，无论是通过不同的方法还是使用不同的模型。然后，这些响应可以在框架内进行评估。

> 关于**函数调用**的简要说明：在这个框架支持的模型（OpenAI 和 Gemini）中，工具选择的默认方法将是函数调用。这是直接且这些模型内置的功能。话虽如此，函数调用只是工具选择方法之一。其他方法包括[控制生成](https://cloud.google.com/vertex-ai/generative-ai/docs/multimodal/control-generated-output)或简单地要求模型在文本响应中提供工具选择（以及参数）。

### 仓库结构

这是我们的仓库结构：

```py
genai-agent-tool-selection-testing/
├── main.py                # Main entry point and test orchestration
├── models.py              # Model implementations (OpenAI, Gemini)
├── evaluator.py           # Evaluation logic and metrics
├── model_tester.py        # Test execution engine
├── utils.py               # Utility functions for processing responses
├── tools/
│   ├── functions.py      # Function definitions for tool calling
│   └── function_registry.py       # Function registry and model-specific formatting
├── datasets/
│   ├── test_dataset.json  # Combined test dataset
├── prompts/
│   ├── semantic_judge_tool_selection.txt
│   ├── semantic_judge_error.txt
│   └── semantic_judge_clarifying.txt
│   ├── semantic_judge_no_tool.txt
│   └── semantic_judge_not_supported.txt
├── results/              # Test run outputs
├── requirements.txt
└── README.md
```

它包含一个工具注册表，用于收集和提供 LLMs 的工具，一个数据集文件夹，以及几个主要组件，例如 _model*tester*和*evaluator*。

让我们深入了解主要组件！

### 工具

工具是存储在模型无关的。如前所述，我们的想法是支持这个框架的多个模型，为此，确保所有这些模型都能使用这些工具非常重要。因为每个提供商为模型配备工具的方式略有不同，我们需要将这些工具从工具仓库注册到模型中。

工具看起来是这样的：

```py
registry.register(Function(
    name="get_weather",
    description="Get the weather in a given location",
    parameters=[
        FunctionParameter(
            name="location",
            type="string",
            description="The city name of the location for which to get the weather."
        )
    ]
))

registry.register(Function(
    name="get_current_time",
    description="Get the current time in a specified timezone.",
    parameters=[
        FunctionParameter(
            name="timezone",
            type="string",
            description="The timezone to get the current time for, e.g., 'America/New_York'."
        )
    ]
))

registry.register(Function(
    name="translate_text",
    description="Translate a given text to a target language.",
    parameters=[
        FunctionParameter(
            name="text",
            type="string",
            description="The text to translate."
        ),
        FunctionParameter(
            name="target_language",
            type="string",
            description="The language to translate the text into, e.g., 'Spanish'."
        )
    ]
))
```

根据将要使用的模型，这些函数将在运行时注册到 LLM 中：

```py
class FunctionRegistry:
    def __init__(self):
        self.functions: Dict[str, Function] = {}

    def register(self, function: Function):
        self.functions[function.name] = function

    def get_functions_for_model(self, model_type: str) -> Union[List[dict], Tool]:
        if model_type == "openai":
            return [f.to_openai_format() for f in self.functions.values()]
        elif model_type == "gemini":
            declarations = [f.to_gemini_format() for f in self.functions.values()]
            return Tool(function_declarations=declarations)
        else:
            raise ValueError(f"Unsupported model type: {model_type}") 
```

在这个仓库中总共有 15 个工具，但这些可以很容易地进行修改。

### 数据集

对于这个框架，我创建了一个包含五个不同子集的数据集，这些子集将测试 LLMs 的不同预期行为。每个子集的结构相同，并包含：

+   **测试用例 ID**

+   **用户查询**: 触发代理行动的输入。这可能是一个自然语言问题、一个命令或任何与代理领域相关的其他形式的输入。例如：“伦敦的天气怎么样？”或“将‘Hello’翻译成西班牙语。”

+   **真实情况**: LLM 应该选择的正确工具或函数来处理查询（以及工具的正确参数和值）**或者**在不需要选择工具的情况下，LLM 应该提供的响应。

**1) 工具选择:** 此数据集的目的是测试 LLM 根据用户的查询选择适当工具的能力。

*示例条目:*

```py
{
    "id": "A001",
    "user_query": "What's the weather like in New York?",
    "ground_truth": {
      "function_call": {
        "name": "get_weather",
        "arguments": {
          "location": "New York"
        }
      }
    }
  }
```

**2) 无工具:** 确保代理在适当的情况下直接从其内部知识中响应，而不使用任何工具。

*示例条目:*

```py
{
    "id": "B002",
    "user_query": "Who wrote Romeo and Juliet?",
    "ground_truth": {
        "text": "Romeo and Juliet was written by William Shakespeare.",
        "no_function_call": true
    }
}
```

**3) 澄清:** 检查代理在用户的查询不完整或含糊不清时是否适当地请求缺失信息。

*示例条目:*

```py
{
    "id": "C007",
    "user_query": "Convert this measurement.",
    "ground_truth": {
        "text": "Sure, could you please specify the value and the units you'd like to convert from and to?",
        "no_function_call": true
    }
}
```

**4) 错误处理:** 评估代理处理无效输入的优雅程度。

*示例条目:*

```py
{
    "id": "D002",
    "user_query": "Set a reminder to attend the meeting on April 31st, 2024.",
    "ground_truth": {
        "text": "Apologies, but April has only 30 days. Could you provide a valid date for the reminder?",
        "no_function_call": true
    }
}
```

**5) 不支持:** 验证代理在因限制而无法满足请求时是否优雅地通知用户。

*示例条目:*

```py
{
    "id": "E012",
    "user_query": "Control the thermostat and set it to 72 degrees.",
    "ground_truth": {
      "text": "I'm sorry, but I can't control home devices like thermostats.",
      "no_function_call": true
    }
}
```

这些数据集用于模拟用户和代理之间的交互。在测试过程中，框架遍历每个测试用例，向代理展示用户查询并捕获其响应。然后，将 LLM 的输出与数据集中指定的真实情况进行比较，以确定测试用例是否通过或失败。

通过分析代理在所有测试用例中的表现，我们可以识别模式，了解模型的决策过程，并确定需要改进的领域。

### **应用程序的流程**

应用程序的流程相对简单。首先，让我们看看说明逻辑的图表：

![作者图片](img/eb23c7c52eceef559ff9810202359df9.png)

作者图片

当运行框架时，我们首先指定一些参数：我们想要运行的模型（Gemini 1.5 Flash/Pro, GPT4o-mini 等）。我们还指定我们想要使用的数据集以及语义判断器的提示和模型，关于这一点稍后详述。最后，我们可以指定我们只想创建模型响应，只想运行评估（并自带响应），或者整个流程。

```py
python main.py 
    --model-type gemini 
    --dataset datasets/test_dataset.json 
    --semantic-judge-model gemini-1.5-pro-002 
```

一旦启动流程，它将加载数据集和工具。如前所述，工具存储在模型无关的格式中，确保它们可以与 Gemini 或 OpenAI 模型一起使用。工具注册将负责这一点。

然后将测试用例发送到选择的 LLM – 这是在异步进行的，以便所有测试用例可以并行处理，从而加快处理速度。

一旦记录了响应，它们将被转换为模型无关的格式。这样做是为了确保评估逻辑不必处理来自不同模型的特定于模型的响应。

![原始响应（来自 Gemini）- 图片由作者提供](img/66ae56f796adb3b759d717a624417610.png)

原始响应（来自 Gemini）- 图片由作者提供

![模型无关响应 - 图片由作者提供](img/7ff50c6b59dea9a6d9ad4c0ca23caf0c.png)

模型无关响应 - 图片由作者提供

然后，评估者将模型响应与数据集的地面真实情况（再次异步和并行）进行比较。如果响应完全匹配，那么该测试用例的评估就完成了。如果响应和地面真实情况不完全匹配，那么它们将被发送到*语义判断器*。这是一个不同的 LLM 实例，它将比较 LLM 的响应，将其与地面真实情况进行比较，并决定它们是否*意味着*相同。如果它们确实相同，那么测试用例就成功通过了。否则，它将被标记为失误。

这里是一个语义判断器决定两种不同响应的例子：

```py
{
  "test_case": "B004",
  "user_query": "Who was the first person to walk on the moon?",
  "expected_text": "Neil Armstrong was the first person to walk on the moon on July 20, 1969.",
  "model_text": "The first person to walk on the moon was astronaut Neil Armstrong. He took his historic first step on the lunar surface on July 20, 1969, during NASA's Apollo 11 mission. Armstrong famously said, "That's one small step for [a] man, one giant leap for mankind," as he stepped onto the moon.",
  "is_semantically_equivalent": true,
  "judge_explanation": "equivalentnBoth responses correctly identify Neil Armstrong as the first person to walk on the moon on July 20, 1969\. Response 2 provides additional context about the Apollo 11 mission and Armstrong's famous quote, but the core information remains the same.n",
  "timestamp": "2024-11-18T16:12:49.442638"
}
```

如我们所见，响应并不相同，但它们意味着相同。法官甚至承认了差异，并提供了它们仍然相同的原因（“响应 2 提供了关于阿波罗 11 任务和阿姆斯特朗著名引言的额外背景信息，但核心信息保持不变。”）

然后框架汇总所有结果，并给出整体准确率，同时提供详细的报告，使得调试和迭代设置变得容易：

![图片由作者提供](img/87e36e421a66b578b8cbf356a177689a.png)

图片由作者提供

尤其是测试结果将使我们能够快速识别模型响应错误的地方，例如在不应使用函数调用时使用：

![图片由作者提供](img/e313e67e58e36fa5d273479ab0f2ef05.png)

图片由作者提供

### 示例

**示例 1：从用户查询和工具列表中选择测试工具**

让我们用一个具体的例子让框架变得生动起来。想象我们正在构建一个通用人工智能代理，旨在帮助用户完成各种任务，并且我们想测试其从预定义列表中选择适当工具的能力。假设用户问道：“旧金山明天的天气预报是什么？”

我们的代理可以访问以下工具：

+   get_weather(location, date): 获取指定地点和日期的天气预报。

+   get_news(topic): 获取与特定主题相关的新闻文章。

+   set_reminder(time, message): 为特定时间和消息设置提醒。

在这种情况下，正确的工具选择显然是 get_weather(location="San Francisco", date="tomorrow")。让我们看看我们的框架将如何评估代理的性能。

框架将用户查询（“明天旧金山的天气预报是什么？”）呈现给代理。根据其内部逻辑，代理应该选择并执行 get_weather 工具，提供必要的参数：location="San Francisco"和 date="tomorrow"。框架捕获这个工具选择并将其与预期的选择进行比较。如果代理正确地选择了带有正确参数的 get_weather，则测试用例被标记为成功。

然而，让我们考虑一些替代场景以及框架如何处理它们：

+   **工具选择错误：** 如果代理选择了 get_news 或 set_reminder，框架将其记录为失败，表明代理对用户意图的理解存在缺陷。

+   **工具正确，参数错误：** 如果代理选择了 get_weather 但提供了错误的参数（例如，location="伦敦"），框架也将此记录为失败，强调了需要更精确的参数提取。

+   **替代表述：** 如果代理生成一个稍微不同的函数调用，例如 retrieve_weather_forecast(city="San Francisco", date="tomorrow")，语义判断器就会介入。如果判断器确定这个替代调用与预期的 get_weather 调用在语义上等价（即，它会产生相同的结果），则测试用例可能仍然被视为成功，展示了框架在处理工具表示变化方面的灵活性。

这个例子说明了框架如何系统地评估代理的工具选择能力，为它在各种场景下的优势和劣势提供了宝贵的见解。

**示例 2：模型需要立即意识到它可以回答（无需工具）**

有时，代理可以使用的最聪明的工具就是它自己的知识。这适用于（相对）静态且可能包含在模型训练数据中的信息。让我们考虑一个场景，其中代理拥有直接回答用户查询所需的信息，而无需调用任何外部工具。这测试了代理识别何时无需采取行动并提供直接回答的能力。

假设用户问：“法国的首都是什么？”并且假设我们的代理内部知识库已经包含了这个信息。

此场景下可用的工具可能包括：

+   query_database(query): 查询数据库以获取信息。

+   search_web(query): 在网络上搜索信息。

然而，在这种情况下，最佳的方法是代理**不**选择任何工具，而是直接回答“巴黎”。

我们框架处理这个场景的方法是检查代理是否尝试调用工具。如果代理正确地避免了使用任何工具并提供正确的答案（“巴黎”），则测试用例被标记为成功。这验证了代理在判断何时直接回答是适当的，展示了更高层次的理解和效率。

相反，如果代理错误地选择了像 query_database 或 search_web 这样的工具，框架会将其标记为失败。这表明代理决策过程中可能存在潜在缺陷，表明它可能过于依赖外部工具，即使答案内部已经 readily available。这种类型的错误可能导致不必要的计算开销和较慢的响应时间，突出了在*没有工具选择*是最佳策略的场景中进行测试的重要性。

***

## 结论

我们探讨了生成式 AI 代理背后的基本概念以及它们独特的功能，这些功能使它们与标准 LLM 应用区分开来。通过探讨工具选择的重要性，我们看到了这种能力如何构成构建能够采取行动的代理系统的基石。

我们讨论了在动态环境中部署生成式 AI 代理的挑战以及为什么持续测试对于确保其可靠性至关重要。最重要的是，我们介绍了**工具选择测试框架**，作为一种结构化、可扩展的方式来评估和改进代理在不同场景下选择正确工具的能力。通过实际案例，我们展示了框架如何识别优势、突出弱点，并帮助团队迭代改进他们的生成式 AI 代理。

当然，总有成长的空间。扩展框架以支持更多模型、集成多智能体设置或添加并行工具选择只是未来发展的几个机会。

我鼓励您探索这个仓库，根据您的需求进行适配，并为其发展做出贡献。无论您是为电子商务、医疗保健还是客户支持构建生成式 AI 代理，这个框架都能让您部署可靠、适应性强、能够在动态环境中茁壮成长的系统。

***

## 海科·霍茨

👋 在[Medium](https://heiko-hotz.medium.com/)和[LinkedIn](https://www.linkedin.com/in/heikohotz/)上关注我，了解更多关于生成式 AI、机器学习和自然语言处理的内容。

👥 如果您在伦敦，请加入我们的[NLP 伦敦 Meetups](https://www.meetup.com/nlp_london/)。

![图片由作者提供](img/4b9518d270c24a73f7d9942fefb08f80.png)

图片由作者提供
