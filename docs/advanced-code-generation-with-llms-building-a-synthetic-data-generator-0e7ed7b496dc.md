# 高级代码生成与 LLMs——构建合成数据生成器

> 原文：[`towardsdatascience.com/advanced-code-generation-with-llms-building-a-synthetic-data-generator-0e7ed7b496dc`](https://towardsdatascience.com/advanced-code-generation-with-llms-building-a-synthetic-data-generator-0e7ed7b496dc)

![作者生成的想象图](img/21f0d6924ad983754a53cf746a28a117.png)

作者生成的想象图。

我从未从头到尾编写过一个数据科学项目。然而，你可以在 Jupyter Notebook 中做的任何事情，我也能做到。是的，真的，*任何事情*。

不吹牛，这是过去两年中人工智能带给我们的最重要的变革之一。LLMs 将代码变成了商品；你可以将其用作工具而不是技能。

你只需要五个要素：

1.  数据素养。

1.  一点逻辑。

1.  一点试错的本领。

1.  提示工程。

1.  INSPIRe 框架。

如果你想知道 INSPIRe 是什么东西，你应该阅读[本系列的第一个部分](https://medium.com/@nabil-alouani/6-practical-steps-to-make-ai-write-your-python-code-for-you-2b3c6a35f174)。你将找到框架的介绍以及如何应用它。然而，如果你感到好奇，接下来的快速回顾应该足够了。

[`medium.com/@nabil-alouani/6-practical-steps-to-make-ai-write-your-python-code-for-you-2b3c6a35f174`](https://medium.com/@nabil-alouani/6-practical-steps-to-make-ai-write-your-python-code-for-you-2b3c6a35f174)

在这篇文章中，我们将深入探讨 INSPIRe 框架的一个具体示例。我们将构建一个生成虚构评论的合成数据生成器。

为什么是合成数据？为什么是虚构评论？

合成数据生成在训练和微调大型语言模型（LLMs）中扮演着关键角色——而 LLMs 是当今市场上最受欢迎的技术之一。这些模型擅长分析和解释产品评论和社交媒体评论，这些能力是客户高度评价的。

同时涉及这两个主题就像用一个火柴点燃两支蜡烛。

* * *

## 从*编写*代码到*生成*代码

我已经论证 Prompt Engineering 是 2024 年最热门的编程语言。这主要是因为 LLMs 允许你用纯英语编写代码。

使用自然语言进行编码是 INSPIRe 框架的基石。

INSPIRe 旨在通过构思和提示工程来帮助你自动化代码生成。这不是某种理论强迫其进入实践。它是一个从试错中诞生的迭代过程。

这里是六个步骤的提醒：

+   **(I) 识别：** 确定你的目标和实现它所需的要求。从一个详尽的第一提示开始。

+   **(N) 叙述：** 通过清晰简短的提示将你的指令转换为代码。

+   **(S) 屏幕化：** 审查每个代码片段并纠正错误。测试和调整。

+   **(P) 精炼：** 精炼你的代码以改进它。根据需要迭代。

+   **(I) 集成：** 将你的代码片段组装成一个连贯而优雅的程序。

+   **（重新）启动**：当你完成时（或者当你遇到瓶颈时），开始一个新的循环。

当运行 INSPIRe 时，你想要将你的代码分解成多个片段。对于你生成的每个片段，都要完成所有步骤。重复这个过程，直到你脸上露出自豪的笑容。

这里是为什么 INSPIRe 可以工作：

+   LLMs 通过在数百万个代码片段上进行训练学会了生成代码。

+   Prompt Engineering 允许你“编写越来越好、越来越精确的指令，直到 AI 完全按照你的意愿执行。”

+   INSPIRe 内置的迭代改进使其可靠并基于实际应用。

简而言之，你有一个想法。你将这个想法转化为提示，然后，你将你的提示转化为代码。你测试、调整并继续前进，一块一块地构建你的代码。

准备好例子了吗？

* * *

## 让我们创建一个合成数据生成器

目标是生成一个由产品评论组成的合成数据集。想象一个包含用户名、电子邮件地址、评分和评论的 CSV 文件。

我们将使用两个 LLM 来实现我们的目标：

+   **ChatGPT-4**：我们将用它来生成代码。

+   **Mixtral-8x7B:** 我们生成的代码将通过 API 调用 Mixtral-8x7B 来创建合成数据。

为了简单起见，我不会显示我生成的所有代码片段。你可以在我的 GitHub 个人资料中找到所有迭代的 Jupyter Notebook，链接在文末。

主要目标是向你展示 INSPIRe 在实际中的应用。你不必消化每一行代码。专注于使用 LLM 进行代码生成的逻辑。

让我们开始吧。

## 1. 识别

你的第一步是理解你的代码需要完成什么。一旦你掌握了问题，你就找到了解决方案的一半。

在合成数据生成的情况下，你的目标有两个抽象层次。

+   在宏观层面，你想要生成合成数据。

+   在微观层面，你想要生成实现你的宏观目标（生成合成数据）的代码。

想法是将这两个目标都包含在一个提示中。

你的第一个提示是最重要的。它将使你的模型具体化到一个特定的上下文中，你的 LLM 在生成代码时可以参考。

一旦你提交了第一个提示，你将开始以对话方式与你的模型互动。你的第一个提示的质量会影响你的 LLM 处理后续问题的效果。

为了最好的开始，你的初始“识别”提示应该探索以下关键领域：

+   **你的代码的目标**：你想要实现什么？

+   **上下文**：是数据生成、分析还是处理？这有助于模型选择正确的包和框架。

+   **模型需要学习/应用的要求**：例如新的语法、特定的 API 或应用规则，如 GDPR。

如果你第一次表达目标时感到犹豫，请记住，表达目标最好的方式是跳出你的思维定式。

从一行代码开始。

“编写生成合成文本数据的代码”并不坏。

现在你有一个初稿，你可以通过一点工作来改进它。忽略立即进入代码生成的冲动，因为你在“识别”上投入的每一分钟都会转化为时间的指数级增长。

让我们举例说明。

我们说我们的目标是“编写生成合成文本数据的代码。”一旦你写下目标，问题就会开始冒出来：

+   你想要哪种类型的数据？

+   有多少个特征？

+   你想使用哪个模型？*这里我们将通过 Octoai API 使用 Mixtral-8x7B 模型。*

+   你的 LLM 是本地的还是 API 托管的？

+   你需要了解特定的语法吗？*这里我们将从 Octoai.cloud 复制粘贴一个片段来教模型如何调用 Mixtral-8x7B。*

+   你使用的是哪个版本的 Python？

+   需要考虑哪些依赖项？

你还想要编写灵活的提示以提高效率。这样，你就不必每次指令出错时都从头开始。

提示工程中的灵活性全部在于使用占位符**`<like_this>`**。占位符允许你将给定的提示转换为可以适应的模板。

太抽象了吗？这里有一个例子：

```py
[Example of a templated prompt during the IDENTIFY step]

* Role:
Act like an expert software engineer who specializes in <programming_language>.
Your role is to help me achieve the following objective: <objective>.

##

* Guidelines:
Write elegant and functional code in <programming_language>.
Reason step by step to make sure you understand the user intentions before you turn them into elegant code.
Make sure the code you write and/or edit is clear and well-commented.
Write code that adheres to the best practices in <programming_language>.
When you first respond, acknowledge the instructions you've been given then ask the user to describe the intentions they want to turn into code.

##

* Specifics:
When the user indicates specific syntax and functions, make sure to remember the provided syntax and use it for the code you generate.
Assume the user provides the correct syntax but always verify indentations, symbols, and punctuation.
<more_specifics>. 

##

* Format:
Give a clear title to each code snippet you generate.
For example you can title the first code snippet "Snippet #1 version 1.0"
If you edit "Snippet #1 version 1.0" then the output should be called "Snippet#1 version1.1" and so on.
If you move to a new function or piece of code, you should name it "Snippet#2 version 1.0"
When you interact with the user in natural language, use line breaks, titles, and elegant formatting to ensure a pleasant reading experience.

##

* Inputs:
<objective> = Generate synthetic text data using the Octoai API and the Mixtral-8x7B model.

<programming_language> = Python 3.11.5

<more_specifics> = Here's the exact syntax you need to use to call the Octoai API and use the Mixtral-8x7B model:
"""
import octoai
from octoai.client import Client

client = Client(Token)
completion = client.chat.completions.create(
  messages=[
        {
            "role": "system",
            "content": "You're a helpful assistant!"
        },
        {
            "role": "user",
            "content": "What's the best way to enjoy a cold coffee brew?"
        }
    ],
    model="mixtral-8x7b-instruct-fp16",
    max_tokens=1000,
    presence_penalty=0,
    temperature=0.1,
    top_p=0.9,
)

output = json.dumps(completion.dict(), indent=2)
print(output)
"""
```

注意占位符如**`<编程语言>`**和**`<目标>`**，以及提示中如何在名为“输入”的专用部分包含每个占位符的值。

这意味着你可以保留整个提示的正文，并调整“输入”部分来切换内容变量。现在你有一个动态提示。

**快速笔记**：如果你不喜欢，你可以选择另一个，例如：

+   {占位符 _1}

+   # 占位符 _2

+   [占位符 _3]

+   //占位符 _4//

**另一个快速笔记**：Mixtral-8x7B 是一个开源模型，可以在 HuggingFace 上免费获取。你可以在自己的电脑上托管它。但如果你像我一样 GPU 资源有限，你可以使用像 OctoAI 的 API 这样的 API 以低于几分钱的价格访问模型。

让我们继续到第二步。

## 2. 叙述

你的第二个任务是把你主要目标分解成用普通英语书写的指令。

你想要编写一系列逻辑步骤，将你的代码从 A 点带到 B 点。步骤越小，越好。

在你的指令中要清晰、具体且重复。

为什么重复？你与你的模型互动的时间越长，上下文窗口就会越长——重复可以提高模型“记住”过去指令的能力。

你可以使用许多技术来告诉你的 LLM 它需要遵循哪些步骤来生成所需的代码。

这里有一些例子：

+   **从少到多思考**：首先你写下你的最终目标。然后将其分解成更小的版本。这就像构建你想法的最小可行产品（MVP），然后在此基础上构建。

+   **逆向工程你的想法**：从最终目标开始，反向构建你的推理。

+   **使用排除法**：写下你想到的每一个指令，然后删除不好的那些。重新排列剩下的，你就可以开始了。

+   **使用一个[思维导图](https://www.mindmaps.com/what-is-mind-mapping/)**：什么是思维导图？它是一个视觉工具，允许你进行头脑风暴和组织你的思想。

使用一张纸、一个应用或一个聊天标签与你的首选 LLM 进行交流。无论如何，构建一套逐步指令来制定你的意图。

这里有一个使用最少到最多方法的例子（我最喜欢的）：

```py
Initial goal: Generate 2,000 rows of synthetic raw data that contain detailed reviews about fictional products.

##

"Least-to-most" goal #0: Call the Mixtral-8x7B model once to generate one row of text data.
                        The one row of data is a review about a specific product such as a "VR headset."

##

Comment: note that your initial goal is equivalent to the final goal -- or at least close to it.
You have to scale your goal down to a simple straightfoward instruction and build on it.
The narration is both interactive and iterative: each time you interact with your LLM you add/modify/remove instructions based on what your LLM generates.

##

"Least-to-most" goal #1: Call the Mixtral-8x7B model once to generate one row of text data.
                         The one row of data is a table that contains one row and the following columns:
                           - a fictional username
                           - a fictional email adress
                           - a fictional rating
                           - a fictional review about a product such as a "VR headset."

##

"Least-to-most" goal #2: Call the Mixtral-8x7B model once to generate 5 rows of text data.
                         The final output data is a table that contains five rows and the following columns:
                           - a fictional username
                           - a fictional email adress
                           - a fictional rating
                           - a fictional review about a product such as a "VR headset," "Keyboard," or "Screen."
##
"Least-to-most" goal #3: Call the Mixtral-8x7B model 2 times (create a simple loop) to generate 5 rows (a batch with a fixed size) of text data duringeach call.
                         The final output data is a table that contains 10 rows (2 calls *5 rows) and the following columns:
                           - fictional username
                           - a fictional email adress
                           - a fictional rating
                           - a fictional review about a product such as a "VR headset," "Keyboard," or "Screen."
##
"Least-to-most" goal #4: Call the Mixtral-8x7B model X times (create a loop based on a variable you can set dynamically) to generate Y rows of text data during each call.
                         (the idea is to turn the number of rows into a vrariable that represents the "batch size" generated during each API call).
                         The final output data is a table that contains X*Y rows and the following columns:
                           - fictional username
                           - a fictional email adress
                           - a fictional rating
                           - a fictional review about a product such as a "VR headset," "Keyboard," or "Screen."
```

“叙述”步骤就像你的计算机科学教授曾经告诉你的那样。“首先，你用普通的英语编写你的代码，然后将其转换为代码。”这里唯一的区别是你将第二步外包出去了。

对于数据生成示例，我们可以从两个简单的假设开始：

1.  你熟悉通过 OctoAI API 调用 Mixtral-8x7B 模型的语法。你可能已经从 OctoAI 网站复制粘贴了它，但你同时也阅读它以了解你可以调整哪些变量。

1.  你有提示工程知识（如果没有，请订阅我的通讯简报）。

这两个假设意味着你知道你可以利用“系统提示”向模型提供详细的指令。

你的提示越好，你对输出的控制就越大。

首先编写一个基本的提示。测试一下。你自己觉得还不错。但既然你对提示很熟悉，你知道你可以做得更好，所以你决定投入一些时间来改进你的指令。

假设你的初始“系统提示”和“用户提示”如下：

```py
# [Prompt example to generate synthetic text data]

system_prompt= """"
Based on the instructions and specific syntax I gave you before, write code that calls Mixtral-8x7B through the OctoAI API.
The code must generate one row of synthetic data.
Here are the features/columns I want you to generate.
- a fictional user name
- a fictional email adress
- a fictional rating 
- a fictional review.
"""

user_prompt = """ Generate a detailed review about a fictional VR headset."""
```

你可以应用一打技术来升级你的提示。

其中之一是元提示。你基本上是与你的模型一起工作来改进你的指令。我在另一篇文章中分享了一个关于元提示的指南，你可以在下面的链接中找到。

现在，让我们快进并显示改进后的提示：

```py
# Example of a system prompt co-generated with an LLM 

system_prompt= """

Act as an expert Data Scientist who specializes in creating synthetic data.

* Objective: Create a table of fictional audience members reviewing various computer hardware products.
The number of audience members is specified by the user.

* Table Columns:
1\. Name: First and last name of the audience member. Ensure ethnic diversity in the names to reflect a global audience.
2\. Email: Should follow the format `[firstname].[lastname]@fakemail.com`.
3\. Product Name: Choose from VR headsets, Smartphones, Headsets, Mice, Keyboards, Loudspeakers, or Screens.
4\. Product Category: Create a unique name for a product in the chosen category.
5\. Comment: Provide a constructive comment about the product. Include aspects such as design, functionality, or user experience.

* Instructions:
- Audience Member Details:
  - Names should be diverse and creative, reflecting ethnic diversity to represent a global audience.
  - Email addresses must use the specified format and be unique for each audience member.
- Product and Comment:
  - Each comment should be relevant to the product category and offer insights into the product's features, benefits, or areas for improvement.
  - Fictional product names should be imaginative and reflect the product category.

* Example Entry:
- Name: Iulia Patel
- Email Address: [[email protected]](/cdn-cgi/l/email-protection)
- Product Name: VisionQuest 360
- Product Category: VR headset
- Detailed Comment: "The VisionQuest 360 offers an immersive experience with its high-resolution display and comfortable fit. However, improving the battery life could make it even more appealing for extended gaming sessions."
"""

user_prompt = "Create a table with 5 rows based on your instructions please. Make the data into a CSV format with ';' as separator. Refrain from adding any further text. Only output the data please."
```

现在你将“系统提示”和“用户提示”注入到你的模型中，并要求它使用它们作为变量。下面是这个代码的样子：

```py
from octoai.client import Client
client = Client(Token)

completion = client.chat.completions.create(
  messages=[
        {
            "role": "system",
            "content": system_prompt #system_prompt is now a variable that contains the elaborated prompt you just wrote.
        },
        {
            "role": "user",
            "content": user_prompt #Same story with user_prompt.
        }
    ],
    model="mixtral-8x7b-instruct-fp16",
    max_tokens=500,
    presence_penalty=0,
    temperature=0.1,
    top_p=0.9,
)
output = json.dumps(completion.dict(), indent=2)
print(output)
```

你已经运行了代码几次，结果看起来很稳定。但理解输出？这完全是另一回事。

你正面对一个 JSON 对象，前景有杂乱的行。是时候卷起袖子来弄清楚如何解析你的 JSON 输出了。

```py
# The output is a JSON object that looks something like this:

{
"id": "chatcmpl-ac70d5edbc4e4534b98441957ccf66b8",
"choices": [
{
"index": 0,
"message": {
"role": "assistant",
"content": " "Name" ; "Email Address" ; "Product Category" ;
"Fictional Product Name" ; "Comment"n
"Juan Kim" ; "[[email protected]](/cdn-cgi/l/email-protection)" ; "Smartphone" ;
"GalaxyForce X10" ; "The GalaxyForce X10 has a sleek design and impressive
camera quality. I would suggest adding a more customizable user interface for
better personalization."n
"Sofia Ahmed" ; "[[email protected]](/cdn-cgi/l/email-protection)" ; "Headset" ;
"SoundSerenity Pro" ; "The SoundSerenity Pro headset delivers clear audio
and active noise cancellation. A longer wireless range would enhance its
usability."n
"Mateo Johnson" ; "[[email protected]](/cdn-cgi/l/email-protection)" ; "Mouse" ;
"PrecisionPointer 5000" ; "The PrecisionPointer 5000 has an ergonomic
design and smooth tracking. Adding customizable buttons for shortcuts would
improve its functionality."n
"Aisha Wilson" ; "[[email protected]](/cdn-cgi/l/email-protection)" ; "Loudspeaker" ;
"ThunderBoom Max" ; "The ThunderBoom Max offers powerful sound and deep
bass. Integrating voice assistant compatibility would make it a more
versatile device."n
"Liam Chen" ; "[[email protected]](/cdn-cgi/l/email-protection)" ; "Screen" ;
"UltraVision Elite" ; "The UltraVision Elite has stunning visuals and
vibrant colors. Reducing glare and reflection would further enhance the
viewing experience."",
"function_call": null
},
"delta": null,
"finish_reason": "stop"
}
],
"created": 1710539507,
"model": "mixtral-8x7b-instruct-fp16",
"object": "chat.completion",
"system_fingerprint": null,
"usage": {
"completion_tokens": 363,
"prompt_tokens": 451,
"total_tokens": 814
}
}
```

你希望将你的输出解析成表格，然后将该表格转换成数据框。注意这在新出现的“叙述”阶段是一个新的子目标。

你可以将 JSON 粘贴到聊天标签中，并要求你的 LLM 添加一些 Python 魔法来解析它。

记住，由于你的第一个提示，你的模型已经意识到了上下文。现在你可以用简短、清晰的话与之互动。

这里有一个你可以使用的简短提示的例子：

```py
[Example of a short prompt during the "Narrate" step]
[Parsing the output JSON object]

I ran the code and obtained a JSON object.
Generate a code snippet that parses the JSON object to get the "content" of the output please.
Include necessary packages and clear comments.
```

```py
# Here's an example output from ChatGPT-4

import json #package needed to parse JSON objects

# Parse the JSON
data = json.loads(output)

# Extract table content from the 'content' field
table_content = data['choices'][0]['message']['content']
print (table_content)
```

你意识到内容可能还需要一些格式化。毕竟，你希望是 CSV 格式。你要求模型为你处理转换。

```py
[Example of a short prompt during the "Narrate" step]
[Converting the "content" into a dataframe]

I ran the code and obtained a string output.
Generate a code snippet that converts the parsed data from "content" into a dataframe called "df."
Include necessary packages and clear comments.
```

```py
# Here's an example output from ChatGPT-4

from io import StringIO #package needed to format your parsed JSON

# Turn your table into a pandas DataFrame
# Use StringIO to simulate reading from a file
parsed_data = StringIO(table_content)

# Read the data into a pandas DataFrame using ";" as the column separator
df = pd.read_csv(parsed_data, sep=';')

# Display the DataFrame
print(df)
```

![更好吗？](img/8e3574a6892d1042f1e7a8fb357a2ba1.png)

更好了吗？

现在你有了优雅的数据框，你可以将其输出为 Excel/CSV 表格。为什么输出文件？因为它更容易控制输出格式，尤其是当你开始生成数千行时。

```py
[Example of a short prompt during the "Narrate" step]
[Converting the drataframe into an Excel file]

I ran the code and obtained a dataframe.
Generate a code snippet that converts the dataframe into an Excel file stored in a path of my choosing.
Include necessary packages and clear comments.
```

```py
# Here's an example output from ChatGPT-4

file_path = "your_file_path_here"
# Save the DataFrame to an Excel file
df.to_excel(file_path, index=True)
print(f'DataFrame saved to {file_path}')
```

“叙述”步骤是与你的模型的对话。你告诉它一次生成一小段代码。想法是与短反馈循环一起工作，并在进行中运行测试。

在一个标签页中准备好 Jupyter Notebook，在另一个标签页中打开 LLM 聊天。

测试模型向你抛出的每个片段。如果它奏效，那就锁定它并继续前进。如果不奏效，就退后一步，明确你的需求，然后再次尝试。这就是 INSPIRe 的舞蹈：你不是程序员，而是警惕的监督者，验证每一步。

虽然这个过程可能看起来很慢，但一旦你习惯了 INSPIRe，你将开始比自己的手指移动得更快。

我会一直重复这一点，直到我喉咙沙哑：始终始终始终测试你的输出。这引出了下一步。

## 3. 屏蔽

欧内斯特·海明威说得最好。“任何事物的第一稿都是垃圾，”你的生成代码也不例外。

将“Screening”视为一种习惯而非一个步骤。首先，在 Jupyter Notebook 中运行你生成的代码，看看哪些能站得住脚，哪些会分崩离析。遇到错误？将其反馈给你的 LLM，看看它建议的修复方案——然后也要测试这些修复方案。

这个原则不仅适用于代码。

你的合成数据也需要同样的审查。LLM 不是确定性的，这意味着相同的提示可以产生不同的结果。这是你反复测试提示，筛选输出中不一致性的提示——就像你对待代码一样。

因此，我建议你始终将合成数据样本保存为 Excel 文件，以便快速进行视觉检查。

简而言之，不要假设任何事情；质疑一切。

在验证代码和生成数据时，我注意到数据生成示例中存在三个问题：

1.  **输出格式不稳定**。有时分隔符会是逗号，有时会是分号。我更新了提示，添加了清晰的格式说明。

1.  **我在系统提示中犯了一个错误**。我本应引入一个“评分”功能，却引入了一个“产品名称”功能。我将后者替换为前者。

1.  **最大令牌数不再足够**生成 5 行数据，因为我的系统提示一直在变大。我将 max_tokens 值增加到 1,000，以留有足够的安全边际。

在“屏蔽”步骤之后，修复前述问题可能看起来是这样的：

```py
#Improvements made inside the SYSTEM PROMPT
#Notice the 4th item in the "Table Columns" and the "Example Entry" sections
#Notice the "Format" section

system_prompt= """

Act as an expert Data Scientist who specializes in creating synthetic data.

*Objective: Create a table of fictional audience members reviewing various computer hardware products.
The number of audience members is specified by the user.

*Table Columns:
1\. Name: First and last name of the audience member. Ensure ethnic diversity in the names to reflect a global audience.
2\. Email Address: Should follow the format `[firstname].[lastname]@fakemail.com`.
3\. Product reviewed: Choose from VR headsets, Smartphones, Headsets, Mice, Keyboards, Loudspeakers, or Screens.
4\. Product Rating: Assign a rating from 1 to 5 stars.
5\. Comment: Provide a constructive comment about the product. Include aspects such as design, functionality, or user experience.

*Instructions:
- Audience Member Details:
  - Names should be diverse and creative, reflecting ethnic diversity to represent a global audience.
  - Email addresses must use the specified format and be unique for each audience member.
- Product and Comment:
  - Each comment should be relevant to the product category and offer insights into the product's features, benefits,or areas for improvement.
  - Fictional product names should be imaginative and reflect the product category.

*Format:
- The content should be structured as a table with semicolon-separated values (CSV format). Make sure to start with "Name;Email Address;Product Reviewed;Product Rating;Comment" and then continue.
- Each entry must contain the following columns in order: Name; Email Address; Product Reviewed; Product Rating; Comment.
- Product ratings should be expressed as integers from 1 to 5, where 1 represents the least satisfaction and 5 represents the highest satisfaction.

*Example Entry:
- Name: Iulia Patel
- Email Address: [[email protected]](/cdn-cgi/l/email-protection)
- Product Reviewed: VisionQuest 360
- Product Rating: 4
- Comment: "The VisionQuest 360 offers an immersive experience with its high-resolution display and comfortable fit. However, improving the battery life could make it even more appealing for extended gaming sessions."
"""

user_prompt = "Create a table with 5 rows based on your instructions. Make the data into a CSV format with ';' as separator. Refrain from adding any further text. Only output the data please."
```

```py
#Improvements made inside the code
#Notice the max_tokens value

from octoai.client import Client
client = Client(Token)

completion = client.chat.completions.create(
  messages=[
        {
            "role": "system",
            "content": system_prompt 
        },
        {
            "role": "user",
            "content": user_prompt 
        }
    ],
    model="mixtral-8x7b-instruct-fp16",
    max_tokens=1000, # changed from 500 to 1,000
    presence_penalty=0,
    temperature=0.1,
    top_p=0.9,
)
output = json.dumps(completion.dict(), indent=2)
print(output)
```

你现在得到了一段更干净的代码。现在你可以更进一步。

## 4. 精炼

这就是乐趣加剧的地方。

也许你的 LLM 跳过了一个关键的注释。也许变量名很无聊。如果生成的代码没有处理错误怎么办？

现在是你作为侦探大放异彩的时候了。拿起你的放大镜，寻找那些不完美之处，准备纠正和改进。

对我来说，润色通常意味着将新生成的代码转换成动态函数。另一个有趣的任务是错误处理。

“润色”步骤就像编辑你的草稿一样。内容已经有了，但一些微调可以使它更加出色。你可以选择：

+   编辑并测试。发现任何错误吗？咨询你的 LLM 来解决语法问题和错误的缩进——那些该死的缩进。

+   通过给出更自然的语言指令，让你的 LLM 为你润色代码。

无论你选择哪条路，你都会在“润色”阶段露出大大的笑容。你离完成代码又近了一步。如果你的代码可以一步完成，那么你已经做到了。

在数据生成的情况下，我在润色阶段花费了 80% 的时间。我所有的手动编辑都是在提示上进行的，代码生成则留给了我的 AI 助手。

**重要提示**：“润色”步骤通常足够重要，以至于你需要在其中运行一个完整的 INSPIRe 循环。

每次你想升级你的代码时，将升级视为一个新的副任务。编写一个特定的提示，叙述指令，并迭代直到生成更好的代码版本。

对于数据生成示例，我在润色时运行了多个 INSPIRe 循环，以实现两个目标：

A. 代码中的功能改进。B. 处理错误。

这里是这个过程涉及到的分解：

### A. 功能改进：

+   我不想为每个评价生成一个新的产品，所以我希望将我的 LLM 限制在固定数量的产品上。我创建了一个包含 50 个虚构产品（分布在 10 个不同的品牌中）的列表，所有这些产品都存储在一个 JSON 对象中。我的目标是模仿现实电子商务网站的内容。

+   我使用 JSON 对象作为我可以输入到提示中的示例来源。

+   我将静态提示转换成了生成动态提示的函数。我引入了变量和灵活的样本。

+   我在提示本身中加入了几个改进，例如预期的输出示例。

+   我添加了一个“batch_size”变量来控制每次运行提示时生成多少行数据。这帮助我进一步多样化输出内容。

+   最终，我注意到我的模型主要生成正面评价。为了平衡这一点，我添加了一个“情感”变量，允许我指定我想要正面还是负面评价。

如果这听起来很复杂，那是因为它确实很复杂。这些步骤是为了改进输出而进行的 15 次迭代的成果。

你不能在“润色”步骤上过度投资。每次你检查你的代码及其输出时，你都会想到潜在的升级。捕捉你的想法，并尝试将它们付诸实践。

除了有用之外，这是最具智力挑战性的步骤。

现在，让我们回顾一下我们做出的改进。为了简单起见，请记住这一点：我们组合了动态提示来多样化输出。我们还把初始提示转换成了一个动态函数。

看一看：

```py
def generate_system_prompt_sentiment(json_file_path, batch_size, sentiment):

    """
    Generates a dynamic system prompt for creating synthetic product reviews with specified sentiment.

    This function loads product data from a JSON file, selects a random subset of products based on the specified batch size,
    and constructs a prompt directing the creation of synthetic reviews. Each review includes details such as the product's
    brand, description, and a user comment reflecting the specified sentiment (positive, negative, or a balanced mix).

    Parameters:
    - json_file_path (str): Path to the JSON file containing product data.
    - batch_size (int): Number of products to include in the prompt.
    - sentiment (str): Desired sentiment for the reviews ('positive', 'negative', or other for a balanced mix).

    Returns:
    - str: A formatted string containing the system prompt with instructions for generating the reviews.
    """

    # Convert the sentiment input to lowercase for standardized comparison.
    sentiment_lower = sentiment.lower()

    # Assign rating instruction based on the sentiment.
    if sentiment_lower == "positive":
        rating_instruction = "Ensure each review includes a positive sentiment, with ratings of 4 or 5 stars. Comments should highlight satisfaction with the product's features, user experience, and overall quality."
    elif sentiment_lower == "negative":
        rating_instruction = "Ensure each review includes a negative sentiment, with ratings of 1, 2, or 3 stars. Comments should critically address areas for improvement, dissatisfaction with the product's features, or user experience issues."
    else:
        rating_instruction = "Alternate between positive reviews (4 or 5 stars, focusing on satisfaction and product strengths) and negative reviews (1 to 3 stars, highlighting areas for improvement and dissatisfaction), ensuring a balanced mix of sentiments."

    # Load the product data from the specified JSON file
    with open(json_file_path, 'r') as file:
        products_data = json.load(file)

    # Select a random set of products from the JSON file, based on the specified batch size
    selected_products = random.sample(products_data, min(batch_size, len(products_data)))

    # Generate the dynamic system prompt
    # Notice the **Selected Products section, the {rating_instructio}
    # Also notice the **Example of Final Output section.

    system_prompt = f"""
Act as an expert Data Scientist who specializes in creating synthetic data.

**Objective: Create a table of fictional audience members reviewing the following computer hardware products taken from our product catalog. Each review should reflect the product's features and potential user experiences.

**Selected Products:
""" + "n".join([f"*Brand: {product['brand']}, *Product: {product['product']}, *Description: {product['description']}" for product in selected_products]) + f"""

**Table Columns:
1\. *Name: First and last name of the audience member. Ensure ethnic diversity in the names to reflect a global audience.
2\. *Email Address: Should follow the format `[firstname].[lastname]@fakemail.com`.
3\. *Product Reviewed: One of the selected products.
4\. *Product Rating: Assign a rating from 1 to 5 stars.
5\. *Comment: Provide a constructive comment about the product. Include aspects such as design, functionality, user experience, or how the product's features meet the user's needs.

** Specific instructions:
- *Audience Member Details:
  - Names should be diverse and creative, reflecting ethnic diversity to represent a global audience.
  - Email addresses must use the specified format and be unique for each audience member.
- *Product Review:
  - Each comment should be relevant to the product reviewed and offer insights into the product's features, benefits, or areas for improvement based on the description.
  - {rating_instruction}

**Format:
- The content should be structured as a table with semicolon-separated values (CSV format). Make sure to start with "Name;Email Address;Product Reviewed;Product Rating;Comment" and then continue.
- Each entry must contain the following columns in order: Name, Email Address, Product Reviewed, Product Rating, Comment.
- Product ratings should be expressed as integers from 1 to 5, where 1 represents the least satisfaction and 5 represents the highest satisfaction.

**Example Entry:
- Name: Hina Ahmed
- Email Address: [[email protected]](/cdn-cgi/l/email-protection)
- Product Reviewed: SoundSerene Pro
- Product Rating: 5 
- Comment: "The SoundSerene Pro headset delivers exceptional sound quality and noise cancellation in a sleek, portable design, setting a new standard for audio excellence in headsets."

**Example of Final Output: Name;Email Address;Product Reviewed;Product Rating;Comment
Hina Ahmed;[[email protected]](/cdn-cgi/l/email-protection);SoundSerene Pro;5;The SoundSerene Pro headset delivers exceptional sound quality and noise cancellation in a sleek, portable design, setting a new standard for audio excellence in headsets.
Jessie Martin;[[email protected]](/cdn-cgi/l/email-protection);Pixel XLt;1;The Pixel XLt struggles with a short battery life and a design that fails to impress, significantly underperforming in key areas expected from modern smartphones.
Min-Ji Kim;[[email protected]](/cdn-cgi/l/email-protection);SonicBoom X1;3;The SonicBoom X1 offers powerful sound and deep bass, but the high volume settings may distort the audio quality.
Pedro Martínez;[[email protected]](/cdn-cgi/l/email-protection);GamingGear M1;4;The GamingGear M1 has customizable buttons and a comfortable grip, but the scroll wheel could be smoother for easier navigation.
Radhika Gupta;[[email protected]](/cdn-cgi/l/email-protection);QuantumQuill R2;4;The QuantumQuill R2 features a durable build and quiet keys, but the key layout may take some time to get used to for touch typists.

"""

    return system_prompt
```

```py
# Usage example with a specified batch size
json_file_path = "C:/Users/PWRV628/Desktop/00_NLP/octoml/inputs/products.json"  # Path to your JSON file
batch_size = 5  # Specify the number of products you want to include in the prompt
sentiment = "NEGATIVE"

system_prompt = generate_system_prompt_sentiment(json_file_path, batch_size, sentiment)
print(system_prompt)
```

这里是作为参考表的 JSON 的小版本。在现实生活中，这意味着我从客户的电子商务网站上删除了所有产品。实际的 JSON 有 50 个产品。

下面显示的样本只有 5 个虚构产品：

```py
{
  "products": [
    {
      "brand": "NebulaTech",
      "product": "Nebula VR Headset Pro",
      "description": "A high-end VR headset for immersive experiences."
    },
    {
      "brand": "AstraGear",
      "product": "Astra Phone D2",
      "description": "A durable and reliable smartphone for everyday use."
    },
    {
      "brand": "OrionWares",
      "product": "Orion Surround Headset",
      "description": "A headset offering immersive audio with surround sound."
    },
    {
      "brand": "ZephyrTech",
      "product": "Zephyr Gamer Mouse",
      "description": "A mouse designed for hardcore gamers with customizable buttons."
    },
    {
      "brand": "VortexElectronics",
      "product": "Vortex Ergo Keyboard",
      "description": "An ergonomic keyboard designed for long gaming sessions."
    }
  ]
}
```

你可以将相同的逻辑应用于 user_prompt。出于实用目的，我将其保持简单，并仅添加了“batch_size”作为变量。想法是避免将 LLM 的“注意力”分散在两组指令之间。

下面是 user_prompt 的样子：

```py
def generate_user_prompt(batch_size):

    # Generate the dynamic user prompt
    user_prompt = f"""Create a table with {batch_size} fictional user reviews based on your instructions. The content should be structured as a table with semicolon-separated values (CSV format). Make sure to start with "Name;Email Address;Product Reviewed;Product Rating;Comment" and then continue. Only output the column names and the data without additional text please."""

    return user_prompt
```

```py
# Usage example
batch_size = 5  # This can be any number depending on your requirements
user_prompt = generate_user_prompt(batch_size)
print(user_prompt)
```

### B. 错误处理：

每次你输入一个输入，都有出错的空间。优质代码与普通代码的关键区别在于其对这类问题的鲁棒性。

在 LLM 之前的日子里，你必须仔细检查每一行代码，以预测和解决可能出现的错误。

今天，你可以制作一个灵活的错误处理提示，并根据自己的需求进行定制。以下是我为合成代码生成器设计的示例：

```py
[Step #4 POLISH]
[Sub-task:Error-handling]
[Flexible prompt for error-handling]

*Role:
Act like a software engineer specializing in <programming_language>.
Your task is to enhance <input_code> to handle errors effectively.

##

* Guidelines:
Reason step-by-step to improve <input_code> in <programming_language> to robustly handle errors.
Ensure the code is well-commented, clear, and adheres to error handling best practices.
Start by identifying potential error sources in <input_code> and propose solutions.

##

* Specifics:
Incorporate try-except blocks, error logging, and recovery mechanisms as needed in <input_code>.
Validate syntax and error handling logic meticulously.

##

* Format:
Title modifications as "Error Handling Enhancement vX.Y" where X is the snippet number and Y is the version.

##

* Inputs:

<programming_language> = Python 3.11.5

<input_code> = [insert your code here]
```

使用这样的提示，你不仅是在修复问题；你是在预先在你的代码中构建弹性，使其更智能、更可靠——一次一个片段。

说到这里，让我们进入下一步，将所有东西整合在一起。

## 5. 集成

你生成的每个代码片段都是更大拼图的一部分。

当你从头开始时，你没有什么可以集成的。然而，当你增强现有代码或构建多步程序时，“集成”阶段变得至关重要。

集成不仅仅是拼接代码片段，它关乎知道你在哪里，以及你想要去哪里。

有时候集成意味着编写一个新的函数。也许你需要调整你的代码以使其与旧版本兼容。也许你想要将一些值存储在本地 JSON 对象中而不是列表中。

无论哪种方式，你都会在组装拼图碎片。

在数据生成的例子中，我使用了 INSPIRe 15+次来编写三个不同的函数。在“集成”阶段，我将这些函数组合成一个程序，以创建一个合成数据生成器：

+   **函数#1 – generate_system_prompt_sentiment(json_file_path, current_batch_size, sentiment):** 它根据从 JSON 文件中选择的样本产品生成动态*系统提示*。

+   **函数#2 – generate_user_prompt(current_batch_size):** 它创建与系统提示相同的“batch_size”的动态*用户提示*。

+   **函数#3 – generate_synthetic_dataset(dataset_size, batch_size, sentiment, json_file_path, output_file_path, Token):** 它通过 OctoAI API 调用 Mixtral-8x7B 模型。它使用与我期望的数据集大小相同的循环。在每次迭代中，函数#3 调用其他两个函数。

下面 95%的代码是由 LLM 生成的。剩下的 5%是我添加注释和更改变量名。

下面是合成数据生成函数的样子：

```py
def generate_synthetic_dataset(dataset_size, batch_size, sentiment, json_file_path, output_file_path, Token):
    """
    Generates a synthetic dataset using the OctoAI API.

    Args:
    dataset_size (int): The desired size of the dataset.
    batch_size (int): The number of entries to generate in each batch.
    sentiment (str): The sentiment of the dataset to be generated ('positive', 'negative', etc.).
    json_file_path (str): The path to the JSON file required for generating system prompts with a limited list of products.
    output_file_path (str): The path where the generated dataset will be saved as an Excel file.

    Returns:
    pandas.DataFrame: The final DataFrame containing the synthetic dataset.
    """

    # Placeholder for the aggregated results
    all_data = []

    # Calculate the total number of batches, rounding up to include partial batches
    total_batches = math.ceil(dataset_size / batch_size)
    client = Client(Token)  # Initialize the OctoAI client

    for batch_num in range(total_batches):
        # Adjust the batch size for the last batch, if necessary
        current_batch_size = batch_size if (batch_num + 1) * batch_size <= dataset_size else dataset_size % batch_size

        # Call the octoai API to generate a batch of synthetic data 
        completion = client.chat.completions.create(
            messages=[
                {"role": "system", "content": generate_system_prompt_sentiment(json_file_path, current_batch_size, sentiment)}, # calling function#1
                {"role": "user", "content": generate_user_prompt(current_batch_size)} # calling function#2
            ],
            model="mixtral-8x7b-instruct-fp16",  # Pick the model you want from octoai's 
            max_tokens=1500,  # Maximum number of tokens to generate in the completion
            presence_penalty=0,  # No penalty for repeating information, allowing some repetition
            temperature=0.1,  # Low creativity, the model will produce more deterministic outputs
            top_p=0.9,  # Use top 90% of probability distribution, balancing creativity and relevance
        )

        # Parsing the JSON output from the API
        output = json.dumps(completion.dict(), indent=2)  # Convert API response to JSON string
        data = json.loads(output)  # Parse the JSON string into a Python dictionary

        # Extract table content from the 'content' field
        table_content = data['choices'][0]['message']['content']

        # Convert the generated batch data to a DataFrame and append it to 'all_data'
        parsed_data = StringIO(table_content)
        batch_df = pd.read_csv(parsed_data, sep=';')

        # Check if the batch_df has more rows than expected and adjust if necessary
        if len(batch_df) > current_batch_size:
            batch_df = batch_df.iloc[:current_batch_size]

        # Append the batch DataFrame to the list of all data
        all_data.append(batch_df)

    # Concatenate all batch DataFrames into a single DataFrame
    final_df = pd.concat(all_data, ignore_index=True)

    # Optional: Verify the final row count matches the expected dataset_size
    if len(final_df) != dataset_size:
        print(f"Warning: Expected {dataset_size} rows, but got {len(final_df)} rows.")

    # Save the final DataFrame to an Excel file
    final_df.to_excel(output_file_path, index=False)

    # Display an end-of-task message
    print(f"DataFrame with {dataset_size} rows saved to {output_file_path}")

    return final_df
```

现在，让我们运行这个函数。

```py
# First you fill in the inputs
Token = "your octoAI token here"
client = Client(Token)
dataset_size = 42 #example for a small sample
batch_size = 5 #example for a small sample
json_file_path = "your_file_path_here.json"
# preparing the input sentiments and paths for two separate datasets, one with positive sentiment and another with negative
sentiment_df_negative= "negative"
sentiment_df_positive= "positive"
output_file_path_negative = "your_file_path_here/NEGATIVE_DF.xlsx"
output_file_path_positive = "your_file_path_here/POSITIVE_DF.xlsx"
```

```py
# Here we generate our two datasets
df_positive = generate_synthetic_dataset(dataset_size, batch_size, sentiment_df_negative, json_file_path, output_file_path_negative, Token)
df_negative = generate_synthetic_dataset(dataset_size, batch_size, sentiment_df_2, json_file_path, output_file_path_negative, Token)
```

```py
# Now we combine our datasets
combined_df_final = pd.concat([df_positive, df_negative], ignore_index=False)
combined_df_final.sample(10)
# and voilà
```

## 6. 重新启动

INSPIRe 框架是一个循环过程。一旦你完成一个循环，你便开始下一个，但在前进之前花点时间反思是至关重要的。

下一个阶段是什么？在之前的循环中你的观点是否有所改变？你想要引入新的想法还是摒弃旧的想法？

以这个例子为例：最初的 15 次迭代专注于创建生成合成数据的功能，从 42 行的适度样本开始。第 16 次迭代旨在将过程扩展到 2,000 行，在此期间我遇到了一些可扩展性问题。结果？更多的迭代。

完成合成数据生成器花了三个晚上。从那里，我继续创建各种数据集，这里那里地改变参数。后来，我使用 INSPIRe 框架进行了几轮探索性数据分析（EDA）。

这里有一个 EDA 示例：

> **– 任务：** 对产品审查频率进行分析
> 
> **– 步骤：**
> 
> *** 计算每个产品的评论数量**：这将显示每个产品被审查的频率，表明其受欢迎程度或消费者兴趣。*** 可视化数据**：创建一个图表来显示每个产品的评论频率，使其更容易进行视觉比较。

```py
# 1\. Count the number of reviews for each product
product_review_count = combined_df_final['Product Reviewed'].value_counts()

# 2\. Visualize the data
plt.figure(figsize=(12, 15))
sns.barplot(x=product_review_count.values, y=product_review_count.index)
plt.title("Product Review Frequency")
plt.xlabel("Number of Reviews")
plt.ylabel("Product Reviewed")
plt.tight_layout()  # Adjust layout to make full use of space
plt.show()
```

![作者笔记本中的图片](img/5ee3fee4357e7db4ae0b327c0f7dfa89.png)

作者笔记本中的图片。

再举一个例子：

> **– 任务：** 对“评论”列进行文本分析，并提取评论中提到的常见主题或特征。使用词云，因为它是一个有效的可视化工具，可以识别最频繁的单词。
> 
> **– 步骤：**
> 
> *** 合并所有评论**：将“评论”列中的所有文本连接成一个大的文本字符串。*** 文本预处理**：移除常见的停用词（如“the”，“a”，“in”），这些词在文本分析中不增加显著的意义。* **生成词云**：创建评论中最常见单词的视觉表示。

```py
from wordcloud import WordCloud, STOPWORDS
import matplotlib.pyplot as plt

# 1\. Combine all comments into a single text string
all_comments = ' '.join(combined_df_final['Comment'].dropna())

# 2\. Text preprocessing - define stopwords to exclude from the analysis
stopwords = set(STOPWORDS)

# 3\. Generate the word cloud
wordcloud = WordCloud(width=800, height=400, background_color='white', stopwords=stopwords, max_words=100).generate(all_comments)

# Plot the word cloud
plt.figure(figsize=(10, 5))
plt.imshow(wordcloud, interpolation='bilinear')
plt.axis('off')  # Hide the axes
plt.show()
```

![作者笔记本中的图片](img/d08c319ca8ba46c45617576d8577f051.png)

作者笔记本中的图片。

* * *

## 提示工程 = 编程

INSPIRe 是在你了解如何与 LLMs 交流时可能实现的有序展示。如果你坚持下去，你将变成一个魔术师。

用恰当的词语，优雅的代码就会出现。

就像每个魔术一样，你希望像艺术家一样偷学。从基本的 INSPIRe 公式开始，并不断练习，直到它成为第二本能。

随着时间的推移，你将引入个人调整，并构建自己版本的框架。这样，你可能会发现自己花更少的时间纠结于缩进，而更多的时间放在真正重要的事情上。

每次刷新你的信息源时，AI 场景都在进化。公司正在匆忙构建能够做我们做的事情的代理。一些公司选择否认，而另一些则在考虑新的职业道路。

实用主义的方法？拥抱变化并与之一起进化。将 AI 作为工具来增强你的工作并获得竞争优势。

你不仅会节省时间和资源。你还将熟悉 GPT-4、Claude3、Mistral 和 Gemini 等 AI 模型的不同用例。你将一瞥正在展开的未来。

说到未来，你可以投资的最有价值的技能之一就是编写提示。

与公众的看法相反，提示工程不是一项简单直接的任务，它恰恰相反。

AI 模型对语言的理解和推理方式不同——这意味着你不能仅仅希望它们对半成品指令做出完美的响应。

你必须对你的提示有意图。

+   **给你的 LLMs 提供干净的输入令牌**以限制可能的答案范围。这就是为什么我使用相对较长的提示。

+   **给你的 LLMs 足够的输出令牌**，这样它们可以“推理”并产生更好的结果。这就是为什么我的所有提示都有一个“逐步推理”的指令。

偷取食谱。正确剂量。这样你的 AI 模型就能为你工作了。

如果你还没有开始提示，现在就拿起 INSPIRe 开始吧。用它来生成你的下一个代码片段：

+   **(I) 识别**你想做什么以及如何做——编写一个提示。

+   **(N) 叙述**需要转换为代码的指令。

+   **(S) 屏幕化**每个代码片段并纠正错误。

+   **(P) 精炼**你的代码，使其更加优雅和动态。

+   **(I) 整合**你的代码括号到一个优雅的程序中。

+   **(Re) 重新启动**过程，直到你达到预期的结果/

AI 不会取代你，但会用 AI 的人会。祝你好运。

* * *

## 想要提升你的提示技巧吗？

我正在推出[The Bald Prompter](https://nabilalouani.substack.com/subscribe)通讯，你将收到**提示工程技巧**和**每周一个高级提示**。

> [**订阅 The Bald Prompter**](https://nabilalouani.substack.com/subscribe)

前两百位付费订阅者（每月 5 美元）将获得一份[完整的提示工程指南](https://nabilalouani.gumroad.com/l/prompt_engineering_guide_nabil-alouani)（定价 60 美元）作为欢迎礼物。

**[GitHub 仓库：](https://github.com/NabilAlouani/INSPIRe_/tree/main/use_cases/synthetic_data_generation)**

> [**INSPIRe_/use_cases/synthetic_data*generation at main · NabilAlouani/INSPIRe***](https://github.com/NabilAlouani/INSPIRe_/tree/main/use_cases/synthetic_data_generation)

**更多来自 The Bald Prompter：**

> [**6 Steps to Make AI Write Your Python Code for You**](https://towardsdatascience.com/6-steps-to-make-ai-write-your-python-code-for-you-2b3c6a35f174)
> 
> [**如何在 5 分钟内改进任何提示（聊天 UI 和代码）**](https://towardsdatascience.com/how-to-improve-any-prompt-in-less-than-5-minutes-chat-ui-and-code-8a819e2fa2ba)
