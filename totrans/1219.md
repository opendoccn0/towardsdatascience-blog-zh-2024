# 解放 Llama3 – 如何使用最新的大科技公司开源的 LLM

> 原文：[`towardsdatascience.com/unleash-llama3-how-you-can-use-the-latest-big-tech-open-source-llm-3bae9c3f5cd0`](https://towardsdatascience.com/unleash-llama3-how-you-can-use-the-latest-big-tech-open-source-llm-3bae9c3f5cd0)

，以及我对该模型性能的思考

Llama3 是 Meta 人工智能团队发布的最新模型。根据[Meta 关于 Llama3 的博客](https://ai.meta.com/blog/meta-llama-3/)，Llama3 在 63.2% 的案例中优于 GPT3.5 的指令人类评估。根据这个指标，Llama3 在典型 LLM 任务上的性能应该优于 GPT3.5。在这篇文章中，我将向您展示如何在您的计算机上运行 Llama3，运行不同的测试以了解其功能，并最终给出我对该模型的想法。

![代表 Llama 3 的 3 只 Llama。图片由 ChatGPT 提供。OpenAI. (2024)。ChatGPT (4) [大型语言模型]。https://chat.openai.com](../Images/6ce603701be31ef5612f6df4397623fe.png)

代表 Llama 3 的 3 只 Llama。图片由 ChatGPT 提供。OpenAI. (2024)。*ChatGPT* (4) [大型语言模型]。[`chat.openai.com`](https://chat.openai.com)

## 目录

· 目录 · 动机 · 本地实现模型 · 测试 Llama3 ∘ 测试 Llama 提供简洁答案的能力 ∘ 测试 Llama 返回正确格式化对象的能力 ∘ 测试信息提取能力 ∘ 测试 Llama 的编码能力 · 我对该模型的想法 · 结论

## 动机

我写这篇文章的动机是跟上机器学习的最新进展。Llama 3 是一家大科技公司发布的最新开源 LLM；因此，它是一个值得检查的有趣模型。Llama 3 也受到了很多炒作，根据[Llama 3 博文](https://ai.meta.com/blog/meta-llama-3/)称，该模型在大多数测试案例中优于 GPT3.5，因此它是一个值得测试的模型。

这篇文章是我关于机器学习中新发布模型的一系列文章之一。我之前写过关于亚马逊的[Chronos 时间序列预测模型](https://medium.com/towards-data-science/how-to-effectively-forecast-time-series-with-amazons-new-time-series-forecasting-model-9e04d4ccf67e)、阿里巴巴的[DocOwl 视觉语言模型](https://medium.com/towards-data-science/using-a-multimodal-document-ml-model-to-query-your-documents-9bb3a2199380)、[Open-Sora-plan 模型生成视频](https://medium.com/towards-data-science/how-to-generate-videos-with-open-sora-plan-video-generation-model-fdee4151ec90)，以及最后的 TinyLlama，您可以在下面的链接中查看：

> [**Tiny Llama – 性能评估与讨论**](https://towardsdatascience.com/tiny-llama-a-performance-review-and-discussion-a68d68bc2826)

通过保持对最新机器学习技术的更新，保持数据科学的相关性至关重要，这就是为什么我喜欢测试模型并撰写关于它们的文章。

## 在本地实现模型

在本节中，我将向您展示我认为在您的计算机上本地开始使用 Llama 3 的最简单方法之一。为此，您必须首先从[Ollama 网站](https://ollama.com/)下载 Ollama。然后，您必须使用以下命令安装 Ollama 的 pip 包：

```py
pip install ollama
```

这将安装[Ollama 包](https://ollama.com/library)，这样您就可以直接从 Python 运行 Ollama。下一步是决定您想使用哪个模型。如果您访问[Ollama 模型库](https://ollama.com/library)，您将看到几个不同的模型可供选择，例如：

+   Phi3

+   Llama 3

+   Wizardlm2

+   Mistral

等等。如果您点击这些模型中的任何一个，您将进入模型页面，在那里您可以查看许多可供下载的模型版本。对于 Llama 3，您首先可以访问[Llama 3 页面](https://ollama.com/library/llama3)并点击标签按钮，这将带您到所有可下载的 Llama 模型。我下载了一个量化到 Q4_0 的 8B 指令模型，它在带有 6GB VRAM 的 GTX1660 超级显卡上运行良好。指令模型意味着该模型经过微调以遵循用户给出的指令，量化使得模型更小，运行时所需的计算量更少。然而，您可以下载您偏好的任何模型，甚至可以下载 Llama3 的 70B 版本。但是，您应该意识到这个模型需要非常强大的 GPU 或一组（较小的）GPU 才能在合理的时间内运行。例如，如果您在带有 6GB VRAM 的正常显卡上给 70B 模型一个几百字的提示，它可能需要很长时间，我不建议这样做。

![ChatGPT 对 LLMs 相互竞争的想象。图由 ChatGPT。OpenAI。（2024）。ChatGPT（4）[大型语言模型]。https://chat.openai.com](../Images/f5709a5d77c24c5c495231193a77fcb5.png)

ChatGPT 对 LLMs 相互竞争的想象。图由 ChatGPT。OpenAI。（2024）。*ChatGPT*（4）[大型语言模型]。[`chat.openai.com`](https://chat.openai.com)

在决定您想使用哪个模型后，您可以使用以下 Python 代码来拉取模型：

```py
import ollama
ollama.pull("llama3:<tag>")
```

对于我的量化到 Q4_0 的 8B 指令模型，我使用以下代码来拉取模型：

```py
ollama.pull("llama3:8b-instruct-q4_0")
```

该模型的大小约为 4.34GB，*ollama.pull*命令将下载该模型。

然后，您可以使用以下函数来提示您的 Llama 3 模型：

```py
def prompt_llama3(prompt, system_prompt="You are a great question answering machine that answers in a concise manner."):
    if (len(system_prompt) > 0):
      response = ollama.chat(model='llama3:8b-instruct-q4_0', messages=[
            {'role': 'system','content': system_prompt},
            {'role': 'user','content': prompt},
          ])
    else:
      response = ollama.chat(model='llama3:8b-instruct-q4_0', messages=[
            {'role': 'user','content': prompt},
          ])

    return response["message"]["content"]
```

注意，我还提供了一个系统提示，这对于指导模型进行行为很有用。我还有一个 if-else 语句，因为*ollama.chat*命令不接受空的系统提示。

如此一来；现在，例如，您可以使用以下内容提示 Llama 3 模型：

```py
prompt_llama3("Which language model are you?", "You are an expert at answering questions in a concise manner")
```

这对我来说，输出以下内容：

```py
'I am LLaMA, a large language model trained by a team of researcher at Meta AI.'
```

## 测试 Llama3

为了测试 Llama3，我将执行与测试[TinyLlama 模型](https://medium.com/towards-data-science/tiny-llama-a-performance-review-and-discussion-a68d68bc2826)时类似的测试。我会要求模型执行不同的任务，并定性评估 Llama 3 模型的性能。然后，我将根据 Llama 3 对我的查询的响应来讨论结果。

### 测试 Llama 提供简洁答案的能力

对于语言模型能够给出简洁的答案来说，这通常是非常重要的。这是因为如果你有假设 LLM 输出具有特定格式的代码，LLM 应该只输出答案，而不是其他噪音。根据我的经验，Llama 2 经常会有很多问题，它的回答总是非常详细，我很难让 Llama 2 给出简洁的答案。为了测试我提供简洁答案的能力，我将提出一些可以用很少的词来回答的简单问题。此外，我将提供以下系统提示来鼓励简洁的答案：

> 你是一个优秀的问答机器，能够简洁地回答问题。

**提示：** 法国的首都是什么？只输出答案，不要输出其他内容

**Llama 3 响应：** ‘Paris’

**提示：** 圆周率的前五个数字是什么？只输出答案，不要输出其他内容

**Llama 3 响应：** ‘3.1415’

**提示**：美国有多少个州？只输出答案，不要输出其他内容。

**Llama 3 响应：** ”50′

**提示：** Meta 的 CEO 是谁？

**Llama 3 响应：** ‘Mark Zuckerberg’

**我的想法：**

Llama 3 在这里表现良好。它成功地精确地输出所有答案，没有任何不必要的附加信息。例如，如果你想要将输出用于未来的任务，这将是非常好的。例如，如果你需要从一个给定的问题中获取一个特定的数字，然后直接在后续的代码中使用这个数字。在这种情况下，你希望模型只响应数字，就像它在关于美国州数的提问中所做的那样。通常，语言模型除了数字之外，还会响应一些类似“这个数字是……”的内容，这使得直接使用 LLM 的输出进行其他任务变得更加困难。这个问题通常可以通过正则表达式来解决，但来自 LLM 的更简洁的答案会使问题变得容易得多！

### 测试 Llama 返回正确格式对象的能力

拥有一个能够以正确格式返回答案的语言模型是有益的。通常，JSON 格式是首选，因为 JSON 是表示信息的有用方式。因此，我将测试 Llama 3 返回答案作为 JSON 对象的能力。

我首先要求 Llama3 生成一些关于随机建筑的文本（没有系统提示）：

**提示**：写大约 500 字描述一座建筑。

**Llama 3 响应：**

```py
The majestic edifice stands tall and proud, its grandeur commanding attention from all who lay eyes on it. The Building of Elegance, as it is affectionately known, is an architectural masterpiece that has been a beloved landmark in the city for generations.

As you approach the structure, you can't help but be struck by its sheer scale and majesty. Rising high into the sky, the building's façade gleams with a subtle sheen, its cream-colored stones polished to perfection by years of gentle wear. The entrance, flanked by grandiose columns, is a symphony of ornate carvings and intricate moldings that seem to dance across the surface.

Stepping inside, you're enveloped in a warm, welcoming atmosphere. The lobby's high ceiling soars above you like a vaulted sky, adorned with delicate frescoes depicting scenes of mythological grandeur. A gleaming marble floor stretches out before you, reflecting the soft glow of overhead lights and casting a gentle sheen across the room.

To either side of the entrance, sweeping staircases curve upward like great wings, leading visitors to the various levels above. The air is filled with the soft hum of activity – whispers, footsteps, and the occasional rustle of papers – as people go about their daily lives within these hallowed halls.

As you look around, your gaze falls upon an array of stunning features. To one side stands a magnificent chandelier, its delicate crystals refracting light into a kaleidoscope of colors that seem to shift and shimmer with every movement. Nearby, a grand fountain bubbles and splashes, its gentle song providing a soothing accompaniment to the bustle below.

The building's interior is just as impressive as its exterior. Halls lined with gleaming wooden paneling stretch out in all directions, punctuated by occasional doorways leading to various offices, meeting rooms, or quiet nooks for contemplation. Every now and then, a stunning stained-glass window bursts forth from the stone walls, casting vibrant hues across the floor.

The Building of Elegance has been home to countless stories over the years – whispers of romance, triumphs of industry, and moments of quiet reflection. It is a place where memories are made, where dreams take shape, and where the passing of time is measured by the soft ticking of clockwork mechanisms hidden away in the walls.

As you wander through these hallowed halls, you can't help but feel a sense of reverence for this magnificent structure – a true gem of architecture that has stood the test of time. And as you look up at its soaring heights, you can't help but wonder what secrets it holds within its ancient stones, waiting to be discovered by those who come after.
```

然后我要求 Llama 3 将文本总结成 JSON 格式：

**提示：** 将以下文本总结成 JSON 格式。文本：{text}。

**Llama 3 响应：** 经过两次尝试，Llama 3 终于给出一个正确格式的 JSON 对象，如下所示：

```py
{'features': [{'type': 'exterior',
   'description': 'Majestic edifice stands tall and proud'},
  {'type': 'façade',
   'description': 'Cream-colored stones polished to perfection'},
  {'type': 'entrance',
   'description': 'Grandiose columns, ornate carvings, and intricate moldings'}],
 'interior': [{'type': 'lobby',
   'description': 'Warm, welcoming atmosphere with vaulted ceiling and marble floor'},
  {'type': 'staircases',
   'description': 'Sweeping staircases curve upward like great wings'},
  {'type': 'chandelier',
   'description': 'Magnificent chandelier with delicate crystals refracting light'},
  {'type': 'fountain',
   'description': 'Grand fountain bubbles and splashes, providing a soothing accompaniment'}],
 'hallways': [{'type': 'wooden paneling',
   'description': 'Halls lined with gleaming wooden paneling stretching out in all directions'},
  {'type': 'stained glass windows',
   'description': 'Stunning stained-glass windows bursting forth from stone walls, casting vibrant hues across the floor'}],
 'atmosphere': [{'type': 'reverence',
   'description': 'Sense of reverence for this magnificent structure – a true gem of architecture that has stood the test of time'},
  {'type': 'storytelling',
   'description': 'Home to countless stories over the years – whispers of romance, triumphs of industry, and moments of quiet reflection'}]}
```

**我的想法：**

不幸的是，我尝试了两次才得到一个有效的 JSON 对象，但在第二次尝试中，Llama 3 很好地总结了它生成的文本。需要运行代码两次才能得到正确的结果可能会出现问题，但与此同时，Llama 3 仍然设法创建了一个格式良好的 JSON 对象，这很令人印象深刻。在进一步尝试运行相同的代码时，Llama 3 大多数时候都能成功创建一个有效的 JSON 对象。然而，不幸的是，有时输出的 JSON 对象需要正确格式化。

### 测试信息提取能力

为了测试 Llama 3 的信息提取能力，我将向模型提供几百个单词的文本。然后，我将在文本的某个地方添加一些信息，并要求 Llama 3 从我这里提取该信息。这是一种测试 Llama 3 从其上下文中提取信息能力的好方法。我添加在重要信息周围的文本可以被认为是噪声。

我使用在最后一次测试中创建的建筑文本，然后我在文本中添加以下句子：

```py
The building is on floor 27\. 
```

为了确保 Llama 能够利用其上下文中的每一个单词，我向模型提供了文本开头三分之一处添加的句子、中间添加的句子以及后三分之一添加的句子。Llama3 在所有三个情况下都正确地响应了以下三个文本：

```py
1\. 'The Building of Elegance is on floor 27.'
2\. 'The majestic edifice stands tall and proud on the 27th floor.'
3\. 'The majestic edifice stands tall and proud on the 27th floor.'
```

这看起来非常好。Llama 3 可以正确地从文本中提取楼层号，无论楼层号信息放置在何处。我认为这展示了 Llama 如何正确地提取信息，这对于 LLMs 来说是一个重要的用例，我在下面关于创建 RAG 系统的文章中对此进行了更深入的探讨：

> [**如何创建 RAG 系统以获得对数据的强大访问权限**](https://towardsdatascience.com/how-to-make-a-rag-system-to-gain-powerful-access-to-your-data-caf4bb9186ea)

### 测试 Llama 的编码能力

同时，观察 Llama 编写代码时的表现也很有趣。因此，我将给 Llama 几个编码测试，看看它编写代码的能力如何。

**二分搜索**

我提示 Llama 3 进行以下操作：

```py
prompt = "Write a function for binary search in a sorted array."
system_prompt = "You are an expert coder"
prompt_llama3(prompt, system_prompt)
```

然后 Llama 输出了一个正确的二分搜索函数，如下所示：

```py
def binary_search(arr, target):
    low = 0
    high = len(arr) - 1

    while low <= high:
        mid = (low + high) // 2
        guess = arr[mid]

        if guess == target:
            return mid

        elif guess > target:
            high = mid - 1

        else:
            low = mid + 1

    return None
```

**正则表达式**

我随后要求模型执行一个可能更困难的任务，即创建一个正则表达式模式。我向 Llama 3 提供以下提示：

```py
prompt = "Write a python function that uses regex to find all the numbers in a string which are located after 2 capital letters and a period, and before two backslashes"
system_prompt = "You are an expert coder"
response = prompt_llama3(prompt, system_prompt)
```

它响应了以下函数：

```py
import re
def find_numbers(s):
    pattern = r'b[A-Z]{2}.([0-9]+){1,2}b'
    return [int(match) for match in re.findall(pattern, s)]
```

这正如预期的那样工作；例如，对于字符串，它正确地输出了以下数字：

```py
string = """
   AA.123this is arandom text BA.456this is another random text blablabla, smaller letter test LE.101this is a test
   """

find_numbers(string)
# [123, 456, 101]
```

应该注意的是，正则表达式中的 "b" 并不一定符合我提出的要求，但与此同时，我的提示可能需要更具体，以符合我想要的正则表达式模式的精确规范。

## 我对模型的看法

总体来说，在进行了 Llama 3 的一些表面测试之后，我对这个模型印象深刻。这样一个强大的大型语言模型对所有人免费开放使用真是太棒了。此外，该模型表现良好，尽管我应该对更复杂的任务进行测试，以真正检验 Llama 3 的能力。然而，值得一提的是，我认为 Llama 3 模型与 GPT-4 的能力相去甚远。我认为 Meta 并不是想用 Llama 3 打败 GPT-4，而是将 Llama 3 与 GPT3.5 进行比较，并展示 Llama 3 在某些基准测试中表现更佳。这一点值得注意，因为如果你需要模型执行更高级的任务，GPT-4 可能是一个更好的选择，尽管使用 GPT-4 需要付费。

Llama 3 拥有不错的编码能力。Llama 3 能够轻松编写二分查找函数，尽管这可能会更加令人印象深刻，因为网上有很多二分查找函数的代码。Llama 3 还创建了一个符合我需求的正则表达式模式。Llama 2 有一个针对编码的微调版本，因此我们可以期待 Llama 3 未来也会有类似的功能。一个针对编码微调的 Llama 3 在编码任务上自然会表现得更好，这可能会很有趣去测试。

## 结论

在这篇文章中，我讨论了新发布的 Llama 3 模型，并展示了其能力。首先，我讨论了与 Llama 3 合作的一些动机，即保持对机器学习领域快速发展的跟进很重要。其次，我展示了如何使用 Python 中的 Ollama 包轻松本地运行 Llama 3。然后，我进行了不同的测试，以了解 Llama 3 的能力，并对我对模型性能的看法进行了阐述。总的来说，Llama 3 是一个令人印象深刻且对开源社区来说非常重要的模型，它有助于不断改进今天可用的开源大型语言模型。

你也可以阅读我的文章，[WordPress](https://eivindkjosbakken.wordpress.com/)。
