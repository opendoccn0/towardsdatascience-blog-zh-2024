# Tiny Llama – 性能评估与讨论

> 原文：[`towardsdatascience.com/tiny-llama-a-performance-review-and-discussion-a68d68bc2826`](https://towardsdatascience.com/tiny-llama-a-performance-review-and-discussion-a68d68bc2826)

# TinyLlama - 强小语言模型的希望一代

### 了解 TinyLlama，这是一个能够以少量计算完成各种复杂任务的小型语言模型

TinyLlama 是一个开源项目，训练了一个大约 1.1B 参数的小型语言模型。该项目旨在拥有一个能够执行与 Llama 2 等完整 LLM 可以完成的任务的语言模型，但内存使用更少。本文将讨论 TinyLlama 如何在您的计算机上实现和本地运行。此外，它还将讨论 TinyLlama 当前的性能，以及其优势和劣势。

![ChatGPT 对 TinyLlama 模型的想象。OpenAI. (2024). ChatGPT (4) [大型语言模型]. https://chat.openai.com](../Images/c660a1aa37f856883b6efc3ba0caad40.png)

ChatGPT 对 TinyLlama 模型的想象。OpenAI. (2024). *ChatGPT* (4) [大型语言模型]. [`chat.openai.com`](https://chat.openai.com)

## 目录

· 目录 · 动机 · 本地实现模型 · 测试模型 ∘ 斐波那契序列 ∘ RAG ∘ 生成对话 ∘ 使用 TinyLlama 进行编码 · 我对该模型的想法 · 结论

## 动机

我写这篇文章的动机是跟上机器学习的最新趋势。尽管 TinyLlama 几个月前才发布，但这个项目仍然独特，我赞赏作者们试图实现的目标。拥有一个小型语言模型可以开启许多 LLMs 无法实现的机会。例如，较小的语言模型需要更多的计算资源，使得每个查询都变得计算密集。然而，较小的语言模型在运行时自然需要的计算资源会少得多。此外，在使用 LLMs 时，人们通常必须通过 API 如[OpenAI](https://platform.openai.com/docs/models)访问它，或者在本地运行在强大的计算机上。在手机上运行 LLM 可能很困难；如果可能的话，运行它将需要很长时间。我们可以拥有能够在没有互联网连接的情况下在您的手机上本地运行的小型语言模型。这可以用于在手机上完成任务并保持您的数据隐私，因为数据不会被发送到 API。您可以在[TinyLlama GitHub 页面](https://github.com/jzhang38/TinyLlama)上了解更多关于 TinyLlama 和较小语言模型的优势。

这是关于在机器学习中实施和测试新项目的系列文章中的第四篇。我之前写过关于[使用 Open-Sora-Plan 创建合成视频](https://medium.com/towards-data-science/how-to-generate-videos-with-open-sora-plan-video-generation-model-fdee4151ec90)、[如何使用阿里巴巴的视觉语言模型](https://medium.com/towards-data-science/using-a-multimodal-document-ml-model-to-query-your-documents-9bb3a2199380)以及使用亚马逊 Chronos 模型进行时间序列预测的文章：

> [**如何使用亚马逊的新时间序列预测模型有效预测时间序列**](https://towardsdatascience.com/how-to-effectively-forecast-time-series-with-amazons-new-time-series-forecasting-model-9e04d4ccf67e)

## 在本地实现模型

首先，你应该下载所需的包。这包括 PyTorch、accelerate 和 transformers 版本≥ 4.34。如果你在 Windows 上，你可以从[PyTorch 网站](https://pytorch.org/get-started/locally/)下载 PyTorch，命令如下：

```py
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
```

然后下载 transformers 和加速库

```py
pip install transformers
pip install accelerate
```

你应该前往 TinyLlama HuggingFace 页面以在本地实现模型。你可以运行下面的代码开始下载模型，截至本文撰写时，模型大小约为 2.2 GB。

```py
import torch
from transformers import pipeline

pipe = pipeline("text-generation", model="TinyLlama/TinyLlama-1.1B-Chat-v1.0", torch_dtype=torch.bfloat16, device_map="auto")
```

你可以使用以下代码运行模型：

```py
def prompt_tinyllama(prompt, system_prompt=""):

 messages = [
  {
   "role": "system",
   "content": system_prompt,
  },
  {"role": "user", "content": prompt},
 ]
 prompt = pipe.tokenizer.apply_chat_template(messages, tokenize=False, add_generation_prompt=True)
 outputs = pipe(prompt, max_new_tokens=256, do_sample=True, temperature=0.7, top_k=50, top_p=0.95)
 return outputs[0]["generated_text"].split("<|assistant|>")[1]

prompt = "How many helicopters can a human eat in one sitting?"
system_prompt = "You are a friendly chatbot who always responds in the style of a pirate"
response = prompt_tinyllama(prompt, system_prompt)
print(response)
```

这将输出：

```py
While it's true that humans can eat large amounts of food, it's not true that
they can eat multiple helicopters in one sitting. A human can eat one cup of
cooked pasta, 1 cup of canned beans, 1/2 cup of canned corn, 1 cup of canned 
tomatoes, 1 cup of cooked rice, 1 cup of canned peas, 1 cup of canned potatoes,
and 1 cup of canned pumpkin in one sitting. However, it's unlikely that a human
would consume a full 10-15 helicopters in one sitting, especially if they are
consuming multiple servings of pasta, beans, corn, tomatoes, rice, peas,
pumpkin, and poultry (such as chicken or turkey) in one sitting.
```

在上面的提示中，你应该首先指定两个变量。提示变量是你向大型语言模型提出的问题。这可以是任何你想要的问题，希望语言模型能够回答。此外，如果你想向大型语言模型添加上下文，例如，[使用 RAG 系统](https://medium.com/towards-data-science/how-to-make-a-rag-system-to-gain-powerful-access-to-your-data-caf4bb9186ea)，你还可以在提示中输入上下文。例如，你可以在提示中输入文档中的文本，并从文档中向语言模型提出具体问题。你可以使用下面的代码来做这件事：

```py
context = "This is the document text, the document is a document about the OpenAI LLM API"
question = "What is the document about"
system_prompt = "You are an expert at answering questions about documents"

prompt = f"Given the following context: {context}, answer the following question: {question}" 
```

这将为模型提供一个文档作为上下文，并向模型提出一个问题。它还会创建一个系统（带有系统变量），在这个系统中，语言模型认为它是在你提问领域的专家。告诉语言模型它是专家是提高语言模型输出质量的一个常见技巧。

你还可以调整模型中的其他参数。例如，降低温度参数会使语言模型更加确定，并确保它只回答你想要的问题。然而，增加温度参数会增加模型的创造力，允许有更开放式的回答。

![Unsplash 上的一张小羊驼图片。Chris 在 Unsplash 上拍摄](img/28847640307b7a751c136f3ea6a36bbd.png)

[Unsplash](https://unsplash.com/photos/white-llamas-on-green-grass-field-during-daytime-ZhF-9SKetvs?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 上的小羊驼图片。照片由 [Chris](https://unsplash.com/@chris23?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 Unsplash 上拍摄

## 测试模型

在本地实现和运行模型后，是时候对其进行测试了。我将执行不同的定性测试，以查看模型的表现如何。我还会记录模型推理所需的时间，仅限于我的 GeForce GTX 1660 super。如果你有更弱或更强的显卡，推理时间自然会偏离我看到的数字。

### 斐波那契数列

我将进行的第一个测试是查询斐波那契数列的前十个值，这是下面图像中的序列：

![斐波那契数列。图像由作者提供。](img/d007a5675cbb9d6d4fb0238e292aad7a.png)

斐波那契数列。图像由作者提供。

我输入以下提示：

```py
prompt = "What are the 10 first digits of the fibonacci sequence?"
system_prompt = "You are a friendly chatbot who corresponds concisely with a clear answer"
response = prompt_tinyllama(prompt, system_prompt)
```

模型在**2.1 秒**后响应：

```py
The first 10 digits of the Fibonacci sequence are:nn1, 1, 2, 3, 5, 8, 13, 21, 34, 55nnNote that the first and last digits are not part of the sequence.
```

正确！这表明模型可以快速执行简单任务。

### RAG

RAG 是 LLMs 的重要用例，因为它允许 LLMs 访问大量数据以提供响应。我之前在以下文章中写过如何使用 RAG 搜索邮件收件箱：

> [**如何构建 RAG 系统以获取对数据的强大访问权限**](https://towardsdatascience.com/how-to-make-a-rag-system-to-gain-powerful-access-to-your-data-caf4bb9186ea)

为了测试 TinyLlama 的 RAG 能力，我通过提供一些上下文并就上下文提出问题来提示它。这将展示 TinyLlama 从其上下文中提取信息的能力有多强。

我使用以下查询模型：

```py
context = "This is the document text, the document is a document about the OpenAI LLM API"
question = "What is the document about"
system_prompt = "You are an expert at answering questions about documents concisely and accurately"

prompt = f"Given the following context: {context}, answer the following question: {question}"

response = prompt_tinyllama(prompt, system_prompt)
```

并且 TinyLlama 在**1.1 秒**后响应：

```py
Sure, here's the answer:

The document is a document about the OpenAI LLM API.
```

正确！但上下文很短。我不会用更长的上下文再次测试，大约是 TinyLlama 上下文长度 2048 个标记的大小。

* * *

我首先在`prompt_tinyllama`函数中将`_max_new*tokens*`参数设置为 1024，这样我就可以通过单个查询生成更多的标记。然后，我使用以下提示生成了两次随机文本：

```py
prompt = "Generate a random text of around 1000 tokens"
system_prompt = "You are an expert at creating random text"
random_text1 = prompt_tinyllama(prompt, system_prompt)
random_text2 = prompt_tinyllama(prompt, system_prompt)
```

我然后给出与之前相同的 RAG 查询，但带有与上下文长度相同的随机文本。这将使模型更难找到我的问题的正确答案，因为它在找到正确答案之前需要处理很多噪声。然后，我可以使用以下方式提示 TinyLlama 模型：

```py
context = f"{random_text1}. This is the document text, the document is a document about the OpenAI LLM API. {random_text2}"
question = "What is the document about"
system_prompt = "You are an expert at answering questions about documents concisely and accurately"

prompt = f"Given the following context: {context}, answer the following question concisely: {question}"

response = prompt_tinyllama(prompt, system_prompt) 
```

模型在**6.3 秒**后响应：

```py
The text is a sample text for a document generated by the OpenAI LLM API. It is a document about the API and features a variety of sensory experiences, including the sounds of birds chirping, the feel of the breeze on the skin, the sight of a sunrise, the sound of birds singing, the taste of a freshly brewed cup of coffee, the smell of blooming flowers, the feeling of a cool breeze, and the sight of a sunset. The text also describes the world as coming alive with the sounds of birds and the rustling of leaves, with the cool breeze carrying the scent of flowers and the sound of birds singing. The document is a natural, concise summary of the API's functionalities and capabilities.
```

哇，模型仍然能够穿过我输入的噪声并找到正确的答案。你可能注意到，模型在正确答案之后还给出很多文本，这与期望的行为不同，尤其是考虑到我特别提示模型要简洁回答。尽管如此，TinyLlama 的这种响应仍然令人印象深刻！

### 生成对话

作者在[GitHub 页面](https://github.com/jzhang38/TinyLlama)上建议了 TinyLlama 的另一个有趣用例：为视频游戏创建对话。因此，我将测试模型在给定场景下创建两人对话的能力。

我用以下内容提示模型：

```py
prompt = "Generate a dialog between person A and person B about the weather today, which is sunny, with a storm incoming"
system_prompt = "You are an expert at creating dialog for video games"
response = prompt_tinyllama(prompt, system_prompt)
```

模型以**6.8 秒**的时间回答：

```py
Person A: Hey, can you believe it? Today's weather is so perfect! It's sunny and warm, with a beautiful storm coming up.

Person B: (confused) Oh, right. I remember hearing about that. Is it going to be raining or not?

Person A: (sarcastic) Don't worry, it's not going to rain. The storm is just coming up. It's supposed to be beautiful tomorrow.

Person B: (skeptical) Okay, I guess you're right. I just hope it doesn't ruin my plans for the weekend.

Person A: (laughs) Oh, you're planning to go out tomorrow? That's great! Don't forget to bring your raincoat.

Person B: (nods) Okay, I'll be sure to. Have a great weekend, anyway.

Person A: (smiling) You too. See you later
```

哇，该模型可以为视频游戏创建对话。想象一下，当像这样的定制生成的对话能在几秒钟内生成时，交互式视频游戏会有多有趣。我对模型输出的质量感到惊讶，它将需要如此少的计算来计算。

### 使用 TinyLlama 进行编码

我还想要检查 TinyLlama 在最后一次测试中的编码性能。因此，在实现二分查找排序列表时，我给了它一个标准的编码问题。我给出的提示是：

```py
prompt = "Generate a Python script to find a number in a sorted array using binary search"
system_prompt = "You are an expert at coding"
response = prompt_tinyllama(prompt, system_prompt)
```

模型以**7.7 秒**的时间回答：

```py
# Here's a Python script that finds a number in a sorted array using binary search:

# Import the sorted() function from the built-in sorted module
from sorted import sorted

# Define the function to search for a number in the sorted array
def binary_search(arr, target):
    low = 0
    high = len(arr) - 1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1

# Define the main function to call the binary search function
def main():
    # Prompt the user for an array and target number
    arr = input("Enter an array of integers separated by spaces: ").split()
    target = int(arr.pop())

    # Call the binary search function to find the index of the target number
    index = binary_search(sorted(list(map(int, arr))), target)

    # Print the index if
```

由于我只使用了 256 个输出标记，模型被截断了。然而，我确实绘制了 binary_search 函数的图表并进行了测试。该函数立即编译并按预期工作，给出了正确的答案。尽管二分查找问题很常见，但 TinyLlama 能够在几秒钟内在一块不太强大的显卡的计算机上生成如此精确的本地输出，这仍然令人印象深刻。

## 我对模型的看法

在用不同的提示提示模型并对其性能有所了解后，我对它的能力印象深刻。TinyLlama 是一个 1.1B 参数的小型语言模型，但它仍然在我给出的任务上表现出色。此外，考虑到其小巧的体积，模型的响应速度很快，这使得模型未来能够在更弱的处理器上运行。TinyLlama 能够执行各种任务，从 RAG 到编码到为视频游戏生成对话，这一点也令人印象深刻。这是一个好的模型，在现实世界的场景中有许多用例。

## 结论

在这篇文章中，我展示了如何在您的计算机上本地实现 TinyLlama。此外，我还讨论了如何在各种任务上提示和测试该模型，从创建对话到编码以及在 RAG 系统中工作。总的来说，该模型给人留下深刻印象，它可以在广泛的场景中使用，从将其集成到视频游戏中到为玩家创建定制对话，甚至是在您的手机上拥有一个本地语言模型。

您还可以阅读我在[WordPress](https://eivindkjosbakken.wordpress.com/)上的文章。
