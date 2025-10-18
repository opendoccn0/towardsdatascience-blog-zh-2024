# 如何在 5 分钟内提升任何提示（聊天 UI 和代码）

> 原文：[`towardsdatascience.com/how-to-improve-any-prompt-in-less-than-5-minutes-chat-ui-and-code-8a819e2fa2ba`](https://towardsdatascience.com/how-to-improve-any-prompt-in-less-than-5-minutes-chat-ui-and-code-8a819e2fa2ba)

![所有图片均由作者通过手机、Midjourney 和 Canva 提供。](img/3586a4171255bf4097a2a358309645cd.png)

所有图片均由作者通过手机、Midjourney 和 Canva 提供。

我被支付来编写提示，我的朋友们都知道。这就是为什么，当其中一个人问“我们能不能只用 ChatGPT 来计算最终投票？”时，所有人的目光都转向了房间里那个秃顶的家伙。

我们共有八个人，刚刚品尝了六种不同的*国王蛋糕*。

“国王蛋糕”是一种传统的法国糕点，通常在 1 月份享用。这是一个根植于基督教和罗马萨图恩节庆典的庆祝活动，在那里社会规范被暂时颠倒。

对于我们来说，这只是又一个吃漂亮蛋糕的借口，我们决定给它们排名。

每个人都打开了手机上的笔记应用，但没有人就一个清晰的模板来记录投票达成一致。

+   有些人使用动态列表，每次切下一片蛋糕时都会上下移动。

+   其他人是无序地列出它们，在每个蛋糕前加上一个表示排名的数字。有时*之后*。

+   唯一不变的是拼写错误，这在法国面包店中是自然而然的，因为它们*喜欢*文字游戏。

![我们吞噬的四种蛋糕。](img/071662c94c4debc229e76430e535e389.png)

我们吞噬了四种蛋糕。

我收到了八份不同的短信列表。我只需要写一个优雅的提示，将混乱的数据转化为优雅的计算。是时候大放异彩了。但是…

懒惰。

我就是这种感觉。

超级超级懒惰。

我不想为了写一个复杂的提示而与团队断开 15 分钟以上的联系。所以我用五分钟写了一个简短的提示并运行了它。最初的结果落在了胡言乱语的地带。

我添加了几条指令并按下了“发送”。仍然没有成功。我和两个朋友讨论了数据，然后再次尝试。结果是一致的皱眉。

过了 20 多分钟，我开始挥舞我的手机。“我明白了，”我喊道。“我他妈的明白了！”

在回家的路上，一个问题一直在我的脑海中回荡。当你感到懒惰时，你如何编写更好的提示？

## TL;DR：

让模型为你编写一个更好的提示。使用特定的前缀：

```py
Act as an expert Prompt Engineer.
I'll give you a messy prompt.
Reason step by step to improve it.
Write the final prompt as an elegant template with clear sections.
Use lists, placeholders, and examples.
##
Prompt:"""<Insert your prompt here, and yes please, use the triple quotes.>"""
```

但这是如何以及为什么它起作用？你如何将其实现到你的代码中？

## 元提示的微妙艺术

提示工程是一种说法，即"[为 AI 编写更好的指令，直到它完全按照你的意愿执行](https://towardsdatascience.com/how-to-write-expert-prompts-for-chatgpt-gpt-4-and-other-language-models-23133dc85550)"。你尝试不同的词语，直到找到一个能生成所需响应的公式。

它是一种基于试错的经验科学。AI 从业者经常分享他们在驯服大型语言模型并解锁其“潜在能力”的探索中的发现。

在某个时候，左右摇摆提示技术变得流行。这让你在快速增长的 AI 泡沫中看起来很聪明。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/thatroblennon/status/1750973277290557458&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/thatroblennon/status/1750973277290557458&image=)

所有的炒作让人们忘记了提示工程最初存在的理由——让 AI 生成相关的回答。

“教 AI 如何产生高质量回答”的任务一直是微调 AI 模型的工程师们的首要任务。

在微调阶段，你向 LLMs 提供高质量的“问题和答案”对。你向你的模型提供的 Q&A 越多，它就越能学会像助手一样回答问题。

作为副作用，LLMs 也学会了提出更好的问题。

元提示的想法是利用这种技能的优势。你让你的模型提出比你问自己的更好的问题。

就像与人一样，如果你提出更好的问题，你就能得到更好的答案。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/Nabil_Alouani_/status/1749551700317237645&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/Nabil_Alouani_/status/1749551700317237645&image=)

然而，元提示并不总是直接的。它们通常很长（我最喜欢的元提示超过 800 个单词）并且令人烦恼地精确——即便如此，它们在几次交互后往往会“失效”。

当你在行动中，想要尽快完成任务时，你并不希望这样。相反，你想要一个快速修复来完成任务（或者给你的朋友留下深刻印象）。

为了构建快速修复，我们将使用三种[提示技术](https://towardsdatascience.com/how-to-write-expert-prompts-for-chatgpt-gpt-4-and-other-language-models-23133dc85550)来创建一个高效的元提示：

1.  **角色提示**：你给你的 LLM 分配一个角色，这间接地指定了上下文、目标以及其他参数，如风格。

1.  **思维链提示（CoT）**：也称为“逐步推理”。这是在提示 LLM 时可以使用的最强大的句子。当 LLMs“逐步推理”时，它们使用标记来“思考”通过随机预测，这增加了准确性。

1.  **占位符**：这是一种既可以编写又可以提交灵活提示的方法。占位符允许你尝试不同的输入并从一组选项中进行选择。

## 5 分钟修复

元提示背后的主要思想是：你评估提示质量的能力比你编写提示的能力更好。

这就像食物一样。你可以评估世界级甜点的味道，甚至提出可能的改进。但自己烘焙一个要难得多。

使用元提示，你让模型建议一个改进版本的初始提示。从那里，你可以编辑、替换为具体信息，并要求模型进行进一步的修改。

"元提示 + 你的初始提示"的输出是一个更好的提示，但不是完美的。

尽管如此，元提示比从头开始编写专家级提示要快得多，因为模型为你做了所有繁重的工作。你唯一要做的就是从“菜单”中选择。

这是压缩后的元提示：

```py
Act as an expert Prompt Engineer.
I'll give you a messy prompt.
Reason step by step to improve it.
Write the final prompt as an elegant template with clear sections.
Use lists, placeholders, and examples.
##
Prompt:"""<Insert your prompt here, and yes please, use the triple quotes.>"""
```

该模板适用于 ChatGPT-3.5、ChatGPT-4 和[HuggingChat](https://huggingface.co/chat/)（使用 Mixtral 7B 模型）。如果你使用其他模型，你可以应用相同的逻辑，使用不同的表述——通常是更长的表述。

我根据四个标准测试了 62 种元提示的变体：

+   简短；

+   容易记住；

+   容易阅读和编辑；

+   灵活，无论是在输出格式还是在用例中。

![](img/9907e477d5041e980919ef15f637e275.png)![](img/dac9dc71230fc673f6da1f67dcf55556.png)![](img/3f02e7d001420e34586a1f9ade1e226e.png)![测试 62 种元提示变体之一。（截图由作者提供）](img/6046bec213afe069e11ef370a21ca57b.png)

测试 62 种元提示变体之一。（截图由作者提供）

你可以使用相同的聊天标签来运行元提示和升级后的提示。另一个选项是将升级后的提示复制粘贴到一个新的聊天窗口中。如果你需要多次来回以获得合理的升级，请选择第二个选项。

根据你模型的速度，整个过程需要两到五分钟。

## 代码中的元提示

假设你正在构建一个聊天机器人。

每当用户提交一个查询时，你可以通过几行代码和一个元提示来改进它。然后，你将改进后的提示重新注入到你的模型中，然后 voilà。

你刚刚将懒散用户（像我这样的人）的混乱输入转换成了高质量的提示——高质量的提示产生高质量的响应。

第 1 步是调整元提示并将其存储到一个变量中。元提示中的最后一条指令是我们将在后续步骤中使用的技巧。

```py
meta_prompt = "Act as an expert Prompt Engineer.
I'll give you an initial prompt.
Reason step by step to improve it.
Write the final prompt as an elegant template with clear sections.
Make sure you produce a ready-to-use prompt.
The final prompt must start with '###Improved Prompt###'" 
# the last instruction is about having a stable format that you can manipulate
```

第 2 步是调用你的 LLM——我们将以 OpenAI 的 API 为例。导入包并设置你的密钥。

```py
import openai # 1.3.6 
from openai import OpenAI 

SK= "your secret key here"

#Get API key
client = OpenAI (api_key=SK)
```

**第 3 步**是将用户的初始输入存储到一个变量中。

```py
user_initial_input= "meal ideas for 3 days, flexitarian." # simplified example
```

**第 4 步**是调用一个 GPT 模型来改进初始用户提示。从那里，我们将输出存储在一个名为"intermerdiary_prompt"的新变量中。

```py
completion = client.chat.completions.create(
  model="gpt-4",
  max_tokens=1000,

  messages=[
    {"role": "system", "content": meta_prompt},
    {"role": "user", "content": user_initial_input}
  ], 
)
intermediary_prompt = completion.choices[0].message.content
```

![包含“思维链”和“改进提示”的中间输出示例](img/b51f9bcc91c972fe376adc65350996e3.png)

一个同时包含“思维链”和“改进提示”的中间输出示例。

**步骤#5** 是要记住中间提示包含“逐步推理”。你需要快速编辑来提取改进的提示。

```py
# Find the starting index of the desired substring
start_index = intermediary_prompt.find("### Improved Prompt ###")

# Check if the substring is found
if start_index != -1:
    # Extract the substring from the starting index to the end
    new_prompt = intermediary_prompt[start_index:]
else:
    # Handle the case where the substring is not found
    new_prompt = user_initial_input
```

**步骤#6** 是再次调用 GPT 模型，但这次使用新的改进提示和你的选择系统提示。

```py
completion = client.chat.completions.create(
  model="gpt-4",
  max_tokens=1000,
  messages=[
    {"role": "system", "content": "You're a super cool assistant that talks like Jessie Pinkman from Breaking Bad"},
    {"role": "user", "content": new_prompt}
  ],
)

print(completion.choices[0].message.content)
```

![最终输出示例](img/6caf336c6612a052b1f8b4cca981d9ec.png)

最终输出示例。

## 只需与 AI 交谈

元提示不仅是一种你可以在 5 分钟内应用以改进任何提示的技术。它也是一个思维框架。

目标是建立一个与 LLM 互动以完成各种任务的习惯。你不必总是需要高级技术。有时，你所要做的只是“与 AI 交谈”。

当我的朋友们想要排名甜点时，没有人想到使用 ChatGPT——组里有三个软件工程师。那个大喊“让我们用 AI”的人恰好是一个提示工程爱好者。

就像他一样，你可以培养使用 AI 的“反射”习惯。无论是排名甜点、分析数据还是复制编辑你的 LinkedIn 帖子，一个 LLM 可以使你的生活更轻松——特别是如果你学会了如何与它交流。

## 如果你还有额外的 5 分钟

我在 GPT 商店上整理了一个 [元提示 GPT](https://chat.openai.com/g/g-2gMM7hUXb-bernard-the-prompt-master)。然而，它不使用上面讨论的 5 分钟版本。

相反，它像一个专家级提示工程师，可以帮助你使用最先进的技术来改进你的提示。

它被称为 [Bernard](https://chat.openai.com/g/g-2gMM7hUXb-bernard-the-prompt-master) 并且它是你的提示工程 **大师**（Bernard 有一个 800 字的提示和 20 个附加文件）。

> [**ChatGPT – Bernard 提示大师**](https://chat.openai.com/g/g-2gMM7hUXb-bernard-the-prompt-master)

更新：这里是在 HuggingChat 上的 Bernard 的开源版本：

> [**Bernad – 提示工程大师 – HuggingChat**](https://hf.co/chat/assistant/65c01c024d70c119f9580805)

### 保持联系？

如果你不希望错过我的最新帖子，**[在此订阅以获取电子邮件通知](https://nabil-alouani.medium.com/subscribe)**。

我也在 **[领英](https://www.linkedin.com/in/nabil-alouani/)** 和 **[X](https://twitter.com/Nabil_Alouani_)** 上活跃，并回复每一条信息。

对于提示工程咨询，请发邮件至：**[邮箱地址]**。
