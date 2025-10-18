# promptrefiner：使用 GPT-4 为您的本地 LLM 创建完美的系统提示

> 原文：[`towardsdatascience.com/promptrefiner-using-gpt-4-to-create-perfect-system-prompt-8e2f1b6cb758`](https://towardsdatascience.com/promptrefiner-using-gpt-4-to-create-perfect-system-prompt-8e2f1b6cb758)

![由 DALL·E 3 创建的图像](img/dcd9b9f87eecfb6bedde8c21175bfe3e.png)

由 DALL·E 3 创建的图像

在这个教程中，我们将探索 `promptrefiner`：一个我创建的小型 Python 工具，用于通过 GPT-4 模型的帮助为您的本地 LLM 创建完美的系统提示。

本文中的 Python 代码在此处可用：

[`github.com/amirarsalan90/promptrefiner.git`](https://github.com/amirarsalan90/promptrefiner.git)

为您的程序制作一个有效且详细的系统提示可能是一个具有挑战性的过程，通常需要多次尝试和错误，尤其是在与较小的 LLM（如 7b 语言模型）一起工作时，这些模型通常可以解释和遵循较不详细的提示，一个较小的语言模型如 Mistral 7b 会对您的系统提示更加敏感。

让我们想象一个场景，你正在处理一段文本。这段文本讨论了几个人，讨论了他们的贡献或角色。现在，你想要你的本地语言模型，比如 Mistral 7b，将这些信息提炼成一系列 Python 字符串，每个字符串将一个名字与其在文本中的相关细节配对。以下段落作为例子：

![输入文本的截图。由作者创建的图像](img/a3d58b48ee52def6b95295008cea9d0a.png)

输入文本的截图。由作者创建的图像

对于这个例子，我想要一个完美的提示，使得 LLM 给我一个如下字符串：

```py
"""
["Elon Musk: Colonization of Mars", "Stephen Hawking: Warnings about AI", "Greta Thunberg: Environmentalism", "Digital revolution: Technological advancement and existential risks", "Modern dilemma: Balancing ambition with environmental responsibility"]
"""
```

当我们使用经过微调的指令语言模型（为交互式对话微调的语言模型）时，提示通常由两部分组成：1)系统提示，2)用户提示。对于这个例子，考虑以下系统和用户提示：

![系统 + 用户提示的截图。由作者创建的图像](img/5d38855f3b8b362d64060dc406c54b1f.png)

系统 + 用户提示的截图。由作者创建的图像

你可以看到这个提示的第一部分是我的系统提示，它告诉 LLM 如何生成答案，第二部分是我的用户提示，即输入文本。使用上述提示与 Mistral 7b 模型，我得到了以下输出：

```py
```python persons = {     "Musk, Elon": "space_exploration",     "Hawking, Stephen": "ai_ethics",

"Thunberg, Greta": "environmentalism" } print(f"Elon Musk is known for {persons['Musk, Elon']}")

print(f"Stephen Hawking is known for {persons['Hawking, Stephen']}") print(f"Greta Thunberg is known

for {persons['Thunberg, Greta']}") ```py This Python code creates a dictionary called `persons` where
each key-value pair represents a person and their associated field. The `print` statements then
display the person's name and their field of expertise.
```

显然，结果并不是我们想要的。虽然我们可以手动去除不需要的部分，但想想如果处理 10,000 篇文本会怎样——手动方法就变得不可行，这让我们转向更复杂的解决方案，如专有的 GPT 模型，这些模型可以处理如此大的量，而无需不断的手动调整。

结果表明，以下系统提示和用户提示的组合，将给我带来非常接近我想要的东西！:

![改进后的系统提示和用户提示的截图。图片由作者创建](img/78f72c95c2f10dcd8ef03cd6851ca133.png)

改进后的系统提示和用户提示的截图。图片由作者创建

正如你所见，新的系统提示包括详细的操作说明和如何操作，其中系统提示包含三个示例。我不知道你怎么样，但对我来说，编写这样详细且经过深思熟虑的系统提示是一项挑战性的任务。在新的系统提示+用户提示上运行 Mistral LLM 的结果如下：

```py
["Musk: Colonizing Mars", "Hawking: Warnings about AI", "Modern dilemma: Reaching for the stars vs
preserving Earth", "Thunberg: Environmentalism"]
```

非常接近我们想要的结果！

在接下来的内容中，我将解释我创建的小型 Python 方法来实现这一点，它包含在这个仓库中，以及一个演示笔记本：

> [**GitHub – amirarsalan90/promptrefiner**](https://github.com/amirarsalan90/promptrefiner.git)

* * *

## 使用提示优化器

使用提示优化器非常简单。你所需要的只是一些示例，就像我们之前讨论的埃隆·马斯克场景一样。对于每个示例，你将提供你想要评估的文本以及你希望得到的输出。

在演示笔记本中，我们应该导入`openai`和`dotenv`模块。`openai`用于与 OpenAI GPT API 通信，而`dotenv`用于从我们的根目录中的文本文件读取我们的 OPENAI_API_KEY 环境变量。

```py
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv("env_variables.env")
client = OpenAI()
```

我们还必须导入主要的提示优化类：

```py
from promptrefiner import AbstractLLM, PromptTrackerClass, OpenaiCommunicator
```

在这里，`AbstractLLM`将是一个基类，本地 LLM 类将从它继承，`PromptTrackerClass`将保持每次迭代中的评估提示和系统提示，而`OpenaiCommunicator`负责与 OpenAI API GPT 模型通信。我建议使用 GPT-4 模型以获得最佳结果。

比较棘手的部分是创建继承自`AbstractLLM`类的 LLM 类。在我的例子中，我使用的是[llama-cpp-python](https://github.com/abetlen/llama-cpp-python) LLM，这是一个围绕[llama.cpp](https://github.com/ggerganov/llama.cpp)的 Python 包装器。我们可以使用 llama-cpp-python 提供 GGUF 模型，这些模型轻量级且提供不同的量化版本。你可以在我的之前的帖子中找到如何使用和提供 GGUF 模型与 llama-cpp-python 的更详细解释：

> [**构建您自己的个人 AI 助手：构建文本和语音本地 LLM 的逐步指南**](https://towardsdatascience.com/building-your-own-personal-ai-assistant-a-step-by-step-guide-to-text-and-voice-interaction-with-a-07389c5fd874)

运行 llm 引擎服务器后，我可以通过`openai`包与我的本地 mistral 模型进行通信。以下代码展示了如何创建一个继承自 AbstractLLM 类的 LLM 类：

```py
class LlamaCPPModel(AbstractLLM):
    def __init__(self, base_url, api_key, temperature=0.1, max_tokens=200):
        super().__init__()
        self.temperature = temperature
        self.max_tokens = max_tokens
        from openai import OpenAI
        self.client = OpenAI(base_url=base_url, api_key=api_key)

    def predict(self, input_text, system_prompt):
        response = self.client.chat.completions.create(
        model="mistral",
        messages=[
            {"role": "system", "content": system_prompt},  # Update this as per your needs
            {"role": "user", "content": input_text}
        ],
        temperature=self.temperature,
        max_tokens=self.max_tokens,
    )
        llm_response = response.choices[0].message.content
        return llm_response
```

我将类命名为`LlamaCPPModel`，如您所见，它继承自`AbstractLLM`类。您在定义`__init__`函数和`predict`函数时可以包含任意多的参数。例如，我在`__init__`函数中有`base_url, api_key, temperature=0.1, max_tokens=200`参数。重要的是要记住，1) 您必须在您的类中定义一个`predict`函数，2) `predict`函数必须包含这两个参数：`input_text`和`system_prompt`。

接下来，我们将从`LlamaCPPModel`类创建一个对象：

```py
llamamodel = LlamaCPPModel(base_url="http://localhost:8000/v1", api_key="sk-xxx", temperature=0.1, max_tokens=400)
```

接下来要做的事情是创建评估输入和输出。在这个例子中，我们提供了两个评估输入输出：

```py
input_evaluation_1 = """In an era where the digital expanse collided with the realm of human creativity, two figures stood at the forefront. Ada, with her prophetic vision, laid the groundwork for computational logic, while Banksy, shrouded in anonymity, painted the streets with social commentary. Amidst this, the debate over AI ethics, spearheaded by figures like Bostrom, questioned the trajectory of our technological companions. This period, marked by innovation and introspection, challenges us to ponder the relationship between creation and creator."""

input_evaluation_2 = """As the digital revolution accelerated, two contrasting visions emerged. Musk's endeavors to colonize Mars signified humanity's boundless ambition, while Hawking's warnings about AI highlighted the existential risks of unbridled technological advancement. Amid these towering ambitions and cautions, the resurgence of environmentalism, led by figures like Thunberg, reminded us of our responsibilities to Earth. This dichotomy between reaching for the stars and preserving our home planet defines the modern dilemma."""

output_evaluation_1 = """
["Ada Lovelace: Computational logic", "Banksy: Social commentary through art", "Nick Bostrom: AI ethics", "Digital era: Innovation and introspection", "AI ethics: The debate over the moral implications of artificial intelligence"]
"""

output_evaluation_2 = """
["Elon Musk: Colonization of Mars", "Stephen Hawking: Warnings about AI", "Greta Thunberg: Environmentalism", "Digital revolution: Technological advancement and existential risks", "Modern dilemma: Balancing ambition with environmental responsibility"]
"""

input_evaluations = [input_evaluation_1, input_evaluation_2]
output_evaluations = [output_evaluation_1, output_evaluation_2]
```

下一步包括创建一个初始系统提示。这个初始系统提示可以是一段简短直接的内容，GPT4 将从这里开始并在此基础上构建。它必须包含您希望 LLM 执行的核心内容，但不需要非常详细。我们还将从`PromptTrackerClass`类创建一个 promptTracker 对象。

```py
init_sys_prompt = """You are an AI that receives an input text. Your task is to output a pythoning string where every strings is the name of a person with what they are associated with"""
promptTracker = PromptTrackerClass(init_system_prompt = init_sys_prompt)
promptTracker.add_evaluation_examples(input_evaluations, output_evaluations)
```

下一步包括运行一次 LLM。在这个步骤中，本地 LLM 将使用您的初始系统提示和评估示例，并使用我们的初始系统提示（GPT-4 将检查本地 LLM 在评估输入上的表现，并稍后更改我们的系统提示）来运行 LLM。

```py
promptTracker.run_initial_prompt(llm_model=llamamodel)
```

我们可以检查结果：

```py
print(promptTracker.llm_responses[0][0])
print(promptTracker.llm_responses[0][1])
```

在表达式`promptTracker.llm_responses[0][1]`中，第一个`[0]`表示使用`system_prompt[0]`获得的初始结果——这是我们的起点。接下来的`[1]`表示我们正在查看第二个评估实例的结果。如果您回到文章第一部分我提供的示例，您会看到 LLM 就是这样给我们输出结果的：

```py
```python persons = {     "Musk, Elon": "space_exploration",     "Hawking, Stephen": "ai_ethics",

"Thunberg, Greta": "environmentalism" } 打印(f"埃隆·马斯克以{persons['Musk, Elon']}著称")

打印(f"斯蒂芬·霍金以{persons['Hawking, Stephen']}著称") 打印(f"格蕾塔·桑伯格以...) 

for {persons['Thunberg, Greta']}") ```py This Python code creates a dictionary called `persons` where
each key-value pair represents a person and their associated field. The `print` statements then
display the person's name and their field of expertise.
```

这肯定不是我们想要的格式。

接下来，我们必须从`OpenaiCommunicator`类创建我们的`openaicommunicator`对象：

```py
openai_communicator = OpenaiCommunicator(client=client, openai_model_code="gpt-4-0125-preview")
```

我正在使用`gpt-4–0125-preview`模型。您可以在[这里](https://platform.openai.com/docs/models/gpt-4-and-gpt-4-turbo)查看 OpenAI 模型的完整列表。

现在是进行主要部分的时候了，我们将开始细化过程：

```py
openai_communicator.refine_system_prompt(prompttracker=promptTracker, llm_model=llamamodel, number_of_iterations=3)
```

随意尝试`number_of_iteration`参数。在我的实验中，我通常不需要超过 3 次迭代。GPT-4 能够在 3 次迭代内制作出一个完美的系统提示。每次迭代发生的事情是：

1.  我们将前几轮的结果发送给 GPT-4 模型。这包括我们测试过的系统提示以及我们的本地 LLM 在将这些提示应用于我们的评估文本时的性能。

1.  基于这个信息，GPT-4 提出了一个改进的系统提示。

1.  然后，我们将这个新建议的提示应用于我们的本地 LLM 进行另一轮测试。

这个循环会重复`number_of_iterations`指定的次数。一旦完成，你就可以查看每次迭代的成果，以了解 LLM 在不同系统提示下对评估文本的响应。例如，如果你希望检查使用 GPT-4 的第一个建议提示在第二个测试案例上的模型性能，只需检查以下内容：

```py
print(promptTracker.llm_responses[1][1])
```

要查看这次迭代中使用了哪个系统提示，你可以使用以下命令：

```py
print(promptTracker.llm_system_prompts[1])
```

本质上，我们的目标是识别出我们 LLM（`llm_responses[i][j]`）的响应首次与我们的预期一致的那个实例。一旦我们找到那个时刻，相应的`llm_system_prompts[i]`就变成了我们应该未来使用的黄金系统提示！

总之，我们基本上是利用 GPT-4 为较小的 LLM 找到一个详细和优化的系统提示，在这个例子中是一个量化后的 mistral 7b 模型，使用`promptrefiner`。你可以使用任何带有 promptrefiner 的本地 LLM 服务工具，例如 Huggingface 模型，通过创建一个继承自`AbstractLLM`类的类来实现。在这个过程中，GPT-4 对上下文和指令的深入理解显著提高了提示的详细性和相关性，从而增强了较小 LLM 在多种输入上的输出准确性。

不要忘记关注以获取更多 AI 内容。更多实战文章即将到来！
