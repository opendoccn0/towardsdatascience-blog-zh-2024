# 6 步让你用 AI 写 Python 代码

> 原文：[`towardsdatascience.com/6-steps-to-make-ai-write-your-python-code-for-you-2b3c6a35f174`](https://towardsdatascience.com/6-steps-to-make-ai-write-your-python-code-for-you-2b3c6a35f174)

![由作者生成的图像。](img/597ebfd92890916d422102a202cc26ae.png)

由作者生成的图像。

AI 不会取代你，但会取代那些写更好提示的人。

我就是这样告诉我的软件工程中的数据科学朋友的。有些人对此不屑一顾。“当然，AI 不能生成多步代码，”他们会说。其他人则会笑。“得了吧，这只能对初学者有用！”

但很快，他们都会寻求提示工程技巧。

到 2022 年底，大型语言模型已经将代码生成从最终目标转变为一种你可以随时使用的廉价资源。交易很简单：提示输入；代码输出。

那个你必须写每一行并查找错误的时代已经过去了。如果你学会了如何与 AI 交流，你就可以外包大部分的代码生成——这里的“大部分”是指 90%。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FfjHtjT7GO1c%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DfjHtjT7GO1c&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FfjHtjT7GO1c%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FfjHtjT7GO1c%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DfjHtjT7GO1c&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FfjHtjT7GO1c%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

我是一个糟糕的程序员。语法是我的最大敌人，对我来说，地狱之路是由缩进铺就的。像 Devin 这样的 AI 解决方案很快就会取代我——除非我找到一种方法来扭转局面。

正因如此，我整理了 INSPIRe 框架。想法是将 AI 转变为一个盟友，它为我做工作，而不是代替我，而是为了我。

每次我需要处理数据集或生成一个合成数据集时，我都会使用 INSPIRe 用英语编写我的代码。我唯一的干预就是更改文件路径、变量名和管理导入。

但等等，你可能说，还有什么可做的？

逻辑。规划。大局。Devin 做不到的事情。

AI 模型就像天才实习生：他们在技术上很有天赋，但完全脱离现实世界。他们缺乏领域专业知识，他们的商业意识根本不存在。

所有 AI 模型做的就是遵循指令——在这方面，它们胜过人类。然而，没有目标的指令只是空话。

是人类的存在将技术能力与实际价值相匹配。人们害怕 AI 在执行方面表现出色，而他们应该感到兴奋。

如果你能够可靠地将技术任务外包出去，你就能腾出时间来关注更大的图景。然而，许多数据专家还没有跟上这个趋势。这意味着你有一个等待你去抓住的竞争优势。

充分利用空闲时间，加快速度，学习新技能，并创造更多价值。

亲手编写所有代码就像你在车库里有艘宇宙飞船，但你却坚持每天乘坐公交车。

那么，问题来了：你知道如何驾驶宇宙飞船吗？

* * *

## INSPIRe 框架是什么？

INSPIRe 是提示工程和创意的结合。生成想法，编写提示。编写提示，生成代码。测试并重复。

INSPIRe 是一个你可以遵循的六个步骤的循环，以生成生产就绪的代码。想法是使用巧妙的提示并将它们与一个清晰的过程结合起来。

下面是每个步骤的总结：

**I – 确定：** 你的第一步是确定你的目标和需求。你的目标可能是一个任务，比如“编写生成合成数据的代码。”一个需求可能是一个你的 LLM 之前没有“见过”的特定语法。→ **将你的目标和需求转换成一个灵活的提示**。

**N – 叙述：** 你的第二步是将你的目标分解成用自然语言编写的指令。“叙述”是一个迭代过程，你通过与你的模型进行对话的方式修改或完成你的代码。→ **始终从一个简单的代码片段开始，并在此基础上构建**。

**S – 屏幕操作：** 第三步全部关于验证。打开你的 Jupyter Notebook 或 VS Code 环境，进行筛选仪式。复制粘贴你的代码，插入文件路径，然后点击“运行”。如果出现错误信息，尝试修复问题。你也可以咨询你的 LLM 以获得帮助。重复操作，直到你的代码按预期工作。→ **测试和调整你的代码，一次只处理一个代码片段**。

**P – 精炼：** 第四步有多种形式。你可能将你的代码转换成一系列函数。也许你会改进错误处理。如何减少运行时间？“精炼”充满了智力挑战，因为这是你将代码从“OK”提升到“WOW”的阶段。→ **通过迭代改进来精炼你的代码**。

**I – 集成：** 第五步是合并你的代码片段，无论是旧的还是新的。如果你是从零开始，可能没有什么可以集成的。真正的挑战和乐趣在于将现有代码与新片段结合起来。→ **确保你的代码片段能够通过更多的尝试和错误相匹配**。

**Re – 重新启动：** 最后一步是你回到起点。有时，你会遇到障碍，那时你将从零开始。但更常见的是，随着你开发代码，你会产生新的想法。实施它们。→ **一旦完成一个代码片段，就开始一个新的循环来生成下一个**。INSPIRe 在短周期使用时效果最佳。

还有两件事：

+   使用 INSPIRe，**测试输出必须是你的常伴之物**。运行每一行代码并检查结果。让我们养成这个习惯，好吗？

+   **你可以在 INSPIRE 循环内部运行 INSPIRe 循环**。例如，你可以在“润色”步骤中运行一个完整的循环，将一段代码转换为函数。这个过程有点像《盗梦空间》，但你永远不会迷路，因为你总是回到起点。

INSPIRe 不是一个魔法配方，可以将半成品指令变成完整的程序。相反，它是一种从试错中诞生的方法——而且你不能不思考就应用它。

你需要保持精神上的投入并亲自动手。

代码生成比“嘿，LLM，你能完成我的代码吗？”要复杂得多。

你需要开发系统，比如编写优雅的提示，将问题分解成更简单的任务，并在边缘场景测试你的代码。

我构建了 INSPIRe 框架来帮助我自己——现在也帮助你——开发这样的系统。这是一个适合初学者的框架，但一旦你将其整合到你的工作流程中，你就能将大部分代码生成外包给 AI。

我的代码 90% 是 AI 生成的 / 10% 是人工生成的。这部分的理由是我比较懒惰，另一部分是因为我在提示工程方面比写代码要强得多。

谈及提示工程（Prompt Engineering），你可以在文章末尾找到一份完整的指南，以防你对提示的艺术不太熟悉。

* * *

## INSPIRe 是如何工作的？

INSPIRe 简而言之就是编写提示并测试输出。

你不断地与你的 AI 模型互动，告诉它要做什么。你投入的提示越多，从长远来看你将节省更多的时间。

但不要期望这会很容易。你的最初尝试将充满混乱的错误和过时的语法。但如果你坚持使用 INSPIRe 几天，你将在编码速度上创造新的记录。

到现在为止，你可能想知道哪些大型语言模型（LLM）与 INSPIRe 配合得最好——答案是“很多”。

INSPIRe 是一个灵活的框架，旨在利用迄今为止最强大的 LLM 的力量，如 ChatGPT-4、Claude 3、Le Chat 和 Gemini Advanced。

这些模型已经“看过”数百万个代码片段，并记住了底层模式。此外，他们消耗的大量数据使他们精通多种编程语言。

在这篇文章中，我们将选择 Python，因为它是数据相关任务中最常用的语言（也因为这是我目前唯一使用的语言）。

你可以从头到尾运行 INSPIRe 来生成一段代码。但如果你将你的项目拆分成多个代码片段并逐一迭代，效果会更好。

好吧，关于可解释性和错误信息呢？

它也内置在框架中。

如果你有一行代码的问题，你可以向你的模型请求解释。此外，如果你正确地提示你的模型，你将能够引入优雅的错误处理技术。

如果不起作用，请查找相关文档，将其粘贴到聊天窗口中，并重新提出您的问题。

我们将应用 INSPIRE 到两个示例中：

+   **首先，一个简单示例**：目标是展示代码生成在单个 INSPIRe 循环中的工作方式。想象它就像一个“Hello world!”示例。

+   **其次，一个复杂示例**：这个例子更为详尽。目的是向您展示 INSPIRe 如何处理生成合成文本数据等复杂任务。[在此找到它。](https://medium.com/@nabil-alouani/6-practical-steps-to-make-ai-write-your-python-code-for-you-2b3c6a35f174)

这两个例子都存储在我的 GitHub 个人资料上的 Jupyter 笔记本中。您还可以找到数据集和更多资源。您需要的所有链接都可在文章末尾找到。

此外，您不需要在第一次阅读时理解每个步骤的每个细节。关注整体逻辑，您会做得很好。

准备好了吗？

* * *

## 让我们用一个简单的例子来尝试 INSPIRe。

假设您的目标是生成允许您处理文本数据集的代码。想象一下从电子商务网站抓取的样本。想象产品评论和其他信息，如评分和用户 ID。

您想进行基本的情感分析和探索性数据分析。

您打开一个 LLM 聊天窗口，然后就开始了。

## 1. 识别

首先，编写一个初始提示，捕捉您目标的前提以及实现该目标所需的内容。

让我们将前提分解为三个核心要素：

+   **指定 LLM 的角色和上下文**：在这里，您将模型定位在特定的上下文中，例如“数据科学”或“Web 开发”。

+   **编写清晰的指令**：您越精确，LLM 的输出就越好。您可以使用的一个提高性能的小技巧是要求您的模型始终“逐步思考”。

+   **添加具体信息**：提供文档和示例，教授您的模型特定的语法，例如调用新的 API，并指定参数，如要导入哪些包。

在编写第一个提示时，请记住，最有效的提示技术之一是使用占位符。

占位符使编辑您的提示更加容易。它们还允许您将提示转换为可重用的模板。您无需从头开始重写提示，只需用新值填充即可。

下面是一个灵活提示的示例。注意提示中的占位符，如 **`<programming_language>`** 和 **`<objective>`**。

```py
[Step #1 -The IDENTIFY prompt]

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
Refrain from generating code during your first response.

##

* Specifics:
When I indicate specific syntax and functions, make sure to remember the provided syntax and use it for the code you generate.
Assume I always provide the correct syntax but always verify my indentations, symbols, and punctuation.
<more_specifics>. 

##

* Format:
Give a clear title to each code snippet you generate.
For example you can title the first code snippet "Snippet #1 version 1.0"
If you edit "Snippet #1 version 1.0" then the output should be called "Snippet#1 version1.1" and so on.
If you move to a new function or piece of code, you should name it "Snippet#2 version 1.0"
When you interact with me in natural language, use line breaks, titles, and elegant formatting to ensure a pleasant reading experience.

##

* Inputs:
<objective> = Write code that takes an Excel file as input and manipulate it.
You'll receive more detailed instructions in a later step.

<programming_language> = Python 3.11.5

<more_specifics> = You'll receive the dataset and the instructions after you acknowledge the instructions.

##
```

您是否注意到 **`<objective>`** 的模糊性？

“识别”的想法是向您的 LLM 提供上下文，但不要过多细节。在后续步骤中，您将有足够的空间来具体说明。目前，专注于为您的模型设定理解当前任务的环境。

事实上，当响应“识别”提示时，您的 LLM 可能会提出一些问题，以帮助它更好地理解上下文。

这里有两个我在运行 INSPIRe 时经常遇到的问题：

+   “你需要帮助安装任何 Python 库吗？”

+   “你在 Python 中处理 Excel 文件时有没有特定的库偏好，比如 pandas 或 openpyxl？”

一旦你回答了这些问题，你就能移动到“讲述”步骤。

## 2. 讲述

在这里，你的任务是把你想要的**`<objective>`**分解成用普通英语书写的详细指令。

**旁注：**接受重复。在你的提示中重复自己不是错误，而是一个特性。每次你在后续提示中重写一个指令，你都在“提醒”模型保持方向。

这里是一个“讲述”提示的例子：

```py
[Step #2 -The NARRATE prompt]

Write a code snippet that takes an Excel file as input and manipulate it using the pandas library.
The Excel file contains a synthetic dataset made of product reviews.
Load the Excel file into a data frame.
Add a column called "Sentiment" and fill it according to the following rule: Ratings from 1 to 3 are considered 'Negative" and ratings of 4 and 5 are considered "Positive."
Add a column called Rating and fill it with random numbers from 1 to 5.
```

最后一条指令是我自己的一个真正的错误。我以为我的样本数据集没有“评分”列，但我错了。有一个叫做“产品评分”的列。

我在“屏幕”步骤中发现了错误，我们一会儿会看到。

同时，这里是最初的模型输出：

```py
import pandas as pd
import numpy as np

# Function to load the Excel file and manipulate the data
def process_excel_file(file_path):
    # Load the Excel file into a DataFrame
    df = pd.read_excel(file_path)

    # Add the 'Sentiment' column based on 'Product Rating'
    df['Sentiment'] = df['Product Rating'].apply(lambda x: 'Positive' if x >= 4 else 'Negative')

    # Add a 'Rating' column with random numbers from 1 to 5
    df['Rating'] = np.random.randint(1, 6, df.shape[0])

    return df

# Example usage
# Replace 'path_to_your_excel_file.xlsx' with the actual file path
file_path = "path_to_your_excel_file.xlsx"
processed_df = process_excel_file(file_path)

# Display the first few rows of the processed DataFrame
print(processed_df.head())
```

是时候测试输出结果了，这意味着是时候进行“屏幕”步骤了。

## 3. 屏幕

在这里，你将你的代码复制粘贴到 Jupyter Notebook 中，替换你的文件路径，然后按“运行”。这时你才意识到你添加了一个没人要求的额外列。

在“屏幕”步骤中，你可以自己编辑代码，或者要求模型为你编辑。

在这个例子中，需要做出两个调整：

1.  删除不必要的“评分”列；

1.  显示数据框（df）的“样本”而不是它的“头部”。

这里是 LLM 生成的更新后的代码：

```py
import pandas as pd
import numpy as np

# Function to load the Excel file and manipulate the data
def process_excel_file(file_path):
    # Load the Excel file into a DataFrame
    df = pd.read_excel(file_path)

    # Add the 'Sentiment' column based on 'Product Rating'
    df['Sentiment'] = df['Product Rating'].apply(lambda x: 'Positive' if x >= 4 else 'Negative')

    return df

# Example usage
# Replace 'path_to_your_excel_file.xlsx' with the actual file path
file_path = "path_to_your_excel_file.xlsx"
processed_df = process_excel_file(file_path)

# Display the first few rows of the processed DataFrame
print(processed_df.sample(5)) #changed from print(processed_df.head()) to print(processed_df.sample(5))
```

现在替换你的文件路径并运行更新后的代码。

感觉像是 Déjà vu 吗？

这是因为 INSPIRe 是围绕测试和调整构建的。你大部分的点击将是复制粘贴，每次都会让你的大脑中充满多巴胺。

即使你的代码运行正常，兴奋感也不会消失，因为你知道你还有很长的路要走。你知道你可以改进和优化。

这就带我们来到了“润色”步骤。

## 4. 润色

在这个步骤中，你的任务是让你的代码更加健壮、高效和优雅。润色的可能性与代码行数一样多。

在我们的代码片段的情况下，很容易找到两个改进点：

1.  让代码处理所需列缺失的情况。在这种情况下显示错误消息。

1.  让代码同时处理 Excel 文件和 CSV 文件。如果文件类型不符合要求，显示错误消息。

说到错误处理，这里有一个模板提示，你可以用来引入更好的错误处理：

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

将错误处理作为“润色”步骤的一个基本部分。这是一个非常低成本的投入，每次运行代码都会产生复利效应。

回到我们的代码，这是在错误处理会话之后润色后的代码：

```py
import pandas as pd
#Notice how the LLM knew we don't need the NumPy package anymore

# Function to determine the file type and appropriately load the data
def load_data(file_path):
    if file_path.endswith('.xlsx'):
        return pd.read_excel(file_path)
    elif file_path.endswith('.csv'):
        return pd.read_csv(file_path)
    else:
        raise ValueError("Unsupported file format. Please provide an Excel or CSV file.")

# Function to process the file and add the 'Sentiment' column
def process_file(file_path):
    # Load the data with the appropriate function based on file type
    df = load_data(file_path)

    # Check if the 'Product Rating' column exists
    if 'Product Rating' not in df.columns:
        raise KeyError("'Product Rating' column not found in the provided file.")

    # Add the 'Sentiment' column based on 'Product Rating'
    df['Sentiment'] = df['Product Rating'].apply(lambda x: 'Positive' if x >= 4 else 'Negative')

    return df

# Example usage
# Replace 'path_to_your_file.xlsx' or 'path_to_your_file.csv' with the actual file path
file_path =  "path_to_your_excel_file.xlsx / path_to_your_csv_file.csv"
processed_df = process_file(file_path)

# Display a sample of rows taken of the processed DataFrame
print(processed_df.sample(5))
```

猜猜你的下一步行动是什么？

确实。

复制粘贴你的更新后的代码并测试它。这两个动作是瞬间完成的，很容易被忽略。然而，它们是 INSPIRe 的核心。那么大脑是什么呢？当然是你和你的提示。

一旦你完成了验证，你就可以进行第五步。

## 5. 集成

在我们的例子中，我们从零开始编写代码片段，因此我们不需要这一步。

在其他（大多数？）情况下，你想要检查依赖关系和变量名。在将新的代码片段附加之前，确保你的新代码片段与其前辈保持一致。

是的，“集成”也涉及到很多测试。

我对测试非常超级超级烦人，原因很简单。如果有两个或更多的累积错误进入你的生成代码，你就输了。你最终会花费你用 INSPIRe 节省的时间来调试。

好吧，你可能说，我会测试每一行代码。现在这位秃顶的提示者先生会做什么？

## 6. 重新启动

你的第一次 INSPIRe 迭代完成了。恭喜你。你已经得到了一个可以直接使用的功能代码片段。

然而，你并不能就此结束，尤其是当你脑海中有很多想法的时候。

你决定编写另一个代码片段，因此你开始另一个 INSPIRe 循环。

这次，你将要求模型为你刚刚处理的数据帧编写一个基本的探索性数据分析（EDA）。

由于你已经与 ChatGPT/Claude3/LeChat/Gemini 一起生成代码，你有两个选项。

+   选项#1：在同一聊天标签页上继续；

+   选项 #2：与模型开始新的讨论。

如果你选择后者，请确保将你的最新代码片段插入到聊天窗口中。这样你就能让它知道这是之前工作的延续。

无论你选择哪个选项，你总会回到“识别”步骤并编写一个新的提示。

这里有一个例子：

```py
[Step #1 -The IDENTIFY prompt]

* Role:
Act like an expert Data Scientist who specializes in <programming_language>.
Your role is to help me achieve the following objective: <objective>.

##

* Guidelines:
Write elegant and functional code in <programming_language>.
Reason step by step to make sure you understand the user intentions before you turn them into elegant code.
Make sure the code you write and/or edit is clear and well-commented.
Write code that adheres to the best practices in <programming_language>.
When you first respond, acknowledge the instructions you've been given then ask the user to describe the intentions they want to turn into code.
Refrain from generating code during your first response.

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
<objective> = Conduct a basic EDA on the modified dataset to visualize the distribution of product ratings, count of reviews by sentiment, and average product rating by sentiment.

<programming_language> = Python 3.11.5

<more_specifics> = Take into account the dataframe I loaded alongside the prompt.
The code you'll generate is a continuation of the the following code:
[Insert your previous code here]
```

为了简单起见，让我们快速前进一点。

想象一下，你花了一个小时运行几个 INSPIRe 循环。到那时，你会得到以下内容：

```py
# Import necessary libraries for EDA and text analysis
import matplotlib.pyplot as plt
import seaborn as sns
from wordcloud import WordCloud, STOPWORDS

# Let's assume 'processed_df' is the DataFrame we obtained from the previous step
# If not, you should load/process your data accordingly

## DISTRIBUTION OF SENTIMENTS AND PRODUCT RATINGS

# 1\. Set a visual style for seaborn
sns.set(style="whitegrid")

# 2\. Create the figure and axes for a 1x2 grid of plots
fig, ax = plt.subplots(1, 2, figsize=(16, 6))

# 3\. Plot the distribution of sentiments
sns.countplot(x='Sentiment', data=processed_df, ax=ax[0], palette="viridis")
ax[0].set_title('Distribution of Sentiments')
ax[0].set_xlabel('Sentiment')
ax[0].set_ylabel('Count')

# 4\. Plot the distribution of product ratings
sns.countplot(x='Product Rating', data=processed_df, ax=ax[1], palette="cividis")
ax[1].set_title('Distribution of Product Ratings')
ax[1].set_xlabel('Product Rating')
ax[1].set_ylabel('Count')

plt.tight_layout()  # Adjust layout to prevent overlap and ensure everything fits well

## TEXT ANALYSIS 

# 1\. Combine all comments into a single text string
all_comments = ' '.join(processed_df['Comment'].dropna())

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

![产品评分和情感分布的基本 EDA 示例。（图片由作者提供）](img/a3db8fa5deec76747fa20781805296ed.png)

产品评分和情感分布的基本 EDA 示例。（图片由作者提供）

![基于评论的文本分析示例。（图片由作者提供）](img/d08c319ca8ba46c45617576d8577f051.png)

基于评论的文本分析示例。（图片由作者提供）

哇，这就是 INSPIRe 框架在实际操作中的样子。

对于仅仅几个代码片段来说，这似乎是很多工作。但随着时间的推移和重复，你会学会组合步骤，跳过一些，并对其他步骤进行迭代。

一旦你习惯了 INSPIRe，你将会更快地完成。你将节省时间，不再需要手动编写代码。相反，你将专注于制定解决方案和策略。你可以承担新的项目，或者为想要参加的机器学习课程腾出空间。

说到效率，以下是一些你将在过程中（重新）学习的关键点：

+   使用灵活的提示并将其保存为模板。

+   使用元提示来改进你的提示（更多内容请参考这里）。

+   永远不要将专有数据上传到大型语言模型中；使用合成数据的样本代替。

+   测试模型给出的每一个代码片段。每一个。单个。代码片段。

+   每次遇到障碍时，都要从头开始。

* * *

## INSPIRe 的局限性

INSPIRe 可以是一个“无损失，全赢”的交易。它加快了代码生成速度，并帮助你捕捉错误。然而，由于它需要几个小时的学习，很容易忽视这个框架。

每个拥有 Instagram 用户名的人可能都会给你提供更快的解决方案。但一旦你将这些“解决方案”应用到实际例子中，它们就会失效。它们不过是一些半成品演示。

相比之下，INSPIRe 是基于试错发展而来的。它是一系列经过测试的技术，旨在帮助你更快地移动并保持在一个不断变得疯狂的工作市场上的竞争力。

还要记住，INSPIRe 并不是一成不变的。它是一个灵活的框架，你可以根据自己的偏好进行适配。事实上，INSPIRe 的理想版本就是你自己微调后的版本。

当你将 INSPIRe 作为自己的工具时，你可能会遇到至少六个限制——但不用担心，你可以克服每一个。

+   **缺乏 Python 知识**：如果你不知道 Python 可以做什么，你的指令就不会起作用。确保掌握基础知识，并关注新版本。

+   **新语法**：每天都会发布新的包和函数。由于代码生成助手可能不会识别这些更新，养成提供文档和代码示例的习惯，以便让你的 AI 助理熟悉新的语法。

+   **提示工程**：LLM 是强大的工具，但它们无法读取你的思想。学会明确地表达精确的提示，以提高你的输出质量。

+   **创意**：INSPIRe 需要明确的目标定义和解决问题的技巧。我喜欢使用从少到多的推理方法，但有许多有用的方法。选择一个并坚持下去。

+   **多步骤程序**：直接要求你的大型语言模型（LLM）一次性生成一个完整的程序是很诱人的。但通常会因为 LLM 在规划方面表现不佳而失败。你需要一步一步地引导它们。

+   **合规/抵抗**：这是同一枚硬币的两个面。你可能会过度依赖 LLM 并跳过验证。你也可能会坚持手动编写代码以感到有用。避免自我陷阱，专注于重要的事情：完成任务。

* * *

## 他们会比 AI 更信任你

INSPIRe 是一种用纯英文编写代码的方法。你所需要的只是一个良好的逻辑感以及微妙的试错艺术。换句话说，你负责思考，让机器负责写作。

这可能是大多数技术工作的未来。我们每个人都将拥有一支由 AI 助理组成的微小军队为我们工作，我们将管理他们并验证他们的工作。我们将是回路中的人类。

INSPIRe 让你窥见了那个未来。

当然，像 Cognition AI 这样的公司会继续开发像 Devin 这样的完全自动化的代理。但即便如此，你仍然需要人类的干预；有人需要编写提示并将这些部分组合起来。

不要低估我们这个物种。

确实，我们人类在专业化方面很糟糕，但我们有一个我们视为理所当然的惊人天赋。我们可以规划。我们可以将大目标分解成一系列小步骤，并在过程中进行调整。

在代码生成的情况下，这关乎设定方向，调整课程，并确保结果与我们最好的利益相一致。

机器是强大的工具，但没有人类的手来引导它们，它们就毫无价值，只是一堆废料。正是人类创造力和机器能力的相互作用推动了世界的发展。

欢迎来到代码生成的时代。

* * *

## 想要提升提示技巧吗？

我正在推出[Bald Prompter](https://nabilalouani.substack.com/subscribe)时事通讯，您将收到提示工程技巧，以及每周一个高级提示。

> [**订阅 Bald Prompter**](https://nabilalouani.substack.com/subscribe)

前两百位付费订阅者（每月 5 美元）将获得一份完整的[提示工程指南](https://nabilalouani.gumroad.com/l/prompt_engineering_guide_nabil-alouani)（定价为 60 美元）作为欢迎礼物。

**[GitHub 仓库：](https://github.com/NabilAlouani/INSPIRe_/tree/main/use_cases/data_analysis)**

> [**INSPIRe_/use_cases/data*analysis at main · NabilAlouani/INSPIRe***](https://github.com/NabilAlouani/INSPIRe_/tree/main/use_cases/data_analysis)

**相关阅读：**

> [**使用 LLMs 进行高级代码生成 – 构建合成数据生成器**](https://towardsdatascience.com/advanced-code-generation-with-llms-building-a-synthetic-data-generator-0e7ed7b496dc)
> 
> [**如何在 5 分钟内改进任何提示（聊天 UI 和代码）**](https://towardsdatascience.com/how-to-improve-any-prompt-in-less-than-5-minutes-chat-ui-and-code-8a819e2fa2ba)
