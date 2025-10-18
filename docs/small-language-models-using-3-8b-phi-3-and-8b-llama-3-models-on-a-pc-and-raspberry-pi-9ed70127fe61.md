# 小型语言模型：在 PC 和 Raspberry Pi 上使用 3.8B Phi-3 和 8B Llama-3 模型

> 原文：[`towardsdatascience.com/small-language-models-using-3-8b-phi-3-and-8b-llama-3-models-on-a-pc-and-raspberry-pi-9ed70127fe61`](https://towardsdatascience.com/small-language-models-using-3-8b-phi-3-and-8b-llama-3-models-on-a-pc-and-raspberry-pi-9ed70127fe61)

![图片由 Jelleke Vanooteghem，Unsplash 提供](img/48467afd47f2196a4609d2f55e3e7b7a.png)

图片由[Jelleke Vanooteghem](https://unsplash.com/@ilumire)，Unsplash 提供

现在，我们在开发新的 AI 模型时可以观察到一种有趣的转折。长期以来，人们都知道更大的模型“更聪明”，能够完成更复杂的事情。但它们也更为计算密集。像微软、谷歌和三星这样的大型设备制造商已经开始了向他们的客户推广新的 AI 功能，但很明显，如果数百万用户在他们的手机或笔记本电脑上大量使用 AI，计算云的成本可能会非常巨大。解决方案是什么？显而易见的方法是在设备上运行模型，这在延迟（无需网络连接，模型可以立即访问）、隐私（无需在云端处理用户响应）以及，当然，计算成本方面都有优势。使用本地 AI 模型不仅对笔记本电脑和智能手机很重要，对自主机器人、智能家居助手和其他边缘设备也是如此。

在撰写本文时，至少有两款专门为设备运行而设计的模型被宣布：

+   谷歌的[Gemini Nano](https://deepmind.google/technologies/gemini/nano/)。该模型于 2023 年 12 月宣布；它有两个版本，参数分别为 1.8B 和 3.25B。根据[developer.android.com](https://developer.android.com/ai/aicore)网页，该模型将成为 Android OS 的一部分，并通过 AI Edge SDK 提供。然而，这个模型不是开放的，可能无法在 HuggingFace 等平台上访问。

+   微软的[Phi-3](https://azure.microsoft.com/en-us/blog/introducing-phi-3-redefining-whats-possible-with-slms/)。该模型于 2024 年 4 月发布。它是一个 3.8B 的模型，有两种上下文长度变体，分别是 4K 和 128K 个标记（根据微软的说法，7B 和 14B 的模型也很快将可用）。该模型针对 NVIDIA 和 ONNX 运行时进行了优化，也可以在 CPU 上运行。最后但同样重要的是，Phi-3 模型是开放的，可以下载。

在撰写本文时，谷歌的 Gemini Nano 处于“早期访问预览”状态，并且不对公众测试[可用](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct-gguf)。微软的 Phi-3 可在 HuggingFace 上使用，我们可以轻松地使用它。作为一个基线，我将使用来自 Meta 的 8B [Llama-3](https://ai.meta.com/blog/meta-llama-3/)模型，这是 Meta 在 2024 年发布的最新模型。

### 方法论

我将使用不同的提示，从“简单”到“困难”，测试 3.8B 和 8B 语言模型：

+   简单提示：回答用户简单的问题。

+   文本处理：总结和为传入的消息制作答案。

+   工具和代理：回答需要外部工具的问题。

为了测试模型，我将使用开源的[LlamaCpp](https://github.com/abetlen/llama-cpp-python)库和微软的开源[GenAI ONNX](https://github.com/microsoft/onnxruntime-genai/tree/main)库。我将在我的台式机和树莓派上测试这两个模型，我们将能够比较它们的性能和系统要求。

让我们开始吧！

### 1. 安装

**1.1 树莓派**本文的目标是测试模型在边缘设备上的性能，我将使用树莓派来完成这项工作：

![树莓派 5，图片来源 Wikipedia](img/53672c746b7e36fee561a1549bb28a32.png)

树莓派 5，镜像来源[Wikipedia](https://en.wikipedia.org/wiki/Raspberry_Pi)

树莓派是一款价格低廉（约 100 美元）的信用卡大小的单板 ARM 计算机，运行 64 位 Linux。它没有移动部件，只需要 5V 直流电源，并且拥有丰富的硬件接口（GPIO、串行、I2C、SPI、HDMI），这使得树莓派对机器人或智能家居设备来说很有趣。但它与小型语言模型的工作效果如何呢？让我们来找出答案。

树莓派有自己的由树莓派基金会制作的基于 Debian 的操作系统[Debian-based OS](https://www.raspberrypi.com/software/operating-systems/)，这对于基本场景和家庭使用来说可能很好，但我发现最新的库和软件包安装起来很麻烦。我尝试在树莓派操作系统上安装[ONNX GenAI](https://github.com/microsoft/onnxruntime-genai)运行时，但安装失败了。ONNX GenAI 是一个新项目，它有很多不“即插即用”的依赖项。理论上，从源代码中找到一种方法来构建具有 C++20 支持的新版 CMake 和 GCC 是可能的，但在我这个情况下，这并不值得花费时间。因此，我决定使用最新的**Ubuntu 操作系统**，它有更好的软件支持和更少的兼容性问题。Ubuntu 也提供了对树莓派的[官方支持](https://ubuntu.com/download/raspberry-pi)，因此安装过程非常顺利：

![树莓派操作系统安装程序，图片由作者提供](img/8f52dd7c8b985d82e2789d17b806b678.png)

树莓派操作系统安装程序，图片由作者提供

本文展示的代码是跨平台的，没有树莓派的读者也可以在 Windows、OSX 或其他 Linux 环境中测试 Phi-3 和 Llama-3 模型。

**1.2 LlamaCpp**我们可以使用 Phi-3 和 Llama-3 模型，以及一个开源的[LlamaCpp-Python](https://github.com/abetlen/llama-cpp-python)库。LlamaCpp 是用纯 C/C++编写的，没有任何依赖项，并且可以在所有现代架构上运行，包括 CPU、CUDA 和苹果硅。我们可以轻松地为树莓派构建它：

```py
CMAKE_ARGS="-DLLAMA_BLAS=ON -DLLAMA_BLAS_VENDOR=OpenBLAS" pip3 install llama-cpp-python
```

安装完成后，我们还需要下载两个模型：

```py
pip3 install huggingface-hub
huggingface-cli download microsoft/Phi-3-mini-4k-instruct-gguf Phi-3-mini-4k-instruct-q4.gguf --local-dir . --local-dir-use-symlinks False
huggingface-cli download QuantFactory/Meta-Llama-3-8B-Instruct-GGUF Meta-Llama-3-8B-Instruct.Q4_K_M.gguf --local-dir . --local-dir-use-symlinks False
```

**1.3 ONNX 生成式 AI**另一种使用 Phi-3 模型的方法是使用微软的开源[GenAI ONNX](https://github.com/microsoft/onnxruntime-genai)库。ONNX（Open Neural Network Exchange）是一种开放格式，用于表示机器学习模型。微软有一个关于如何使用 Phi-3 与 ONNX 的[教程](https://github.com/microsoft/onnxruntime-genai/blob/main/examples/python/phi-3-tutorial.md)。然而，在 Raspberry Pi 上，它不起作用。*Pip*找不到 ARM64 `onnxruntime-genai`包的正确安装程序，我们需要从源代码构建它。在编译*onnxruntime-genai*之前，我们需要安装*onnxruntime*包并将它的库文件复制到源文件夹中：

```py
pip3 install onnxruntime numpy

wget https://github.com/microsoft/onnxruntime/releases/download/v1.17.3/onnxruntime-linux-aarch64-1.17.3.tgz
tar -xvzf onnxruntime-linux-aarch64-1.17.3.tgz

git clone https://github.com/microsoft/onnxruntime-genai.git --branch v0.2.0-rc4
mkdir onnxruntime-genai/ort
mkdir onnxruntime-genai/ort/lib
mkdir onnxruntime-genai/ort/include
cp onnxruntime-linux-aarch64-1.17.3/lib/* onnxruntime-genai/ort/lib
cp onnxruntime-linux-aarch64-1.17.3/include/* onnxruntime-genai/ort/include

cd onnxruntime-genai
python3 build.py
```

编译完成后，我们可以使用*pip*安装一个新的 wheel：

```py
pip3 install build/wheel/onnxruntime_genai-0.2.0rc4-cp312-cp312-linux_aarch64.whl
```

作为最后一步，我们需要下载 Phi-3 ONNX 模型：

```py
huggingface-cli download microsoft/Phi-3-mini-4k-instruct-onnx --include cpu_and_mobile/cpu-int4-rtn-block-32-acc-level-4/* --local-dir .
```

现在，所有组件都已安装，我们准备进行测试。

### 2. 推理

如前所述，我将使用两个库来运行模型，LlamaCpp 和 ONNX – 让我们为它们创建 Python 方法。

让我们从**LlamaCpp**开始：

```py
from llama_cpp import Llama

def load_llama_model(path: str) -> Llama:
    """ Load LlamaCpp model from file """
    return Llama(
        model_path=path,
        n_gpu_layers=0,
        n_ctx=4096,
        use_mmap=False,
        echo=False
    )
```

当模型加载后，我们可以运行生成流：

```py
def llama_inference(model: Llama, prompt: str) -> str:
    """ Call a model with a prompt """
    stream = model(prompt, stream=True, max_tokens=4096, temperature=0.2)
    result = ""
    for output in stream:
        print(output['choices'][0]['text'], end="")
        result += output['choices'][0]['text']
    print()
    return result
```

对于**ONNX**，过程大致相同，尽管代码稍微复杂一些：

```py
import onnxruntime_genai as og

def load_onnx_model(path: str):
    """ Load the ONNX model """
    return og.Model(path)

def onnx_inference(model: og.Model, prompt: str) -> str:
    """ Run the ONNX model with a prompt """
    tokenizer = og.Tokenizer(model)
    params = og.GeneratorParams(model)
    params.try_use_cuda_graph_with_max_batch_size(1)
    search_options = {"temperature": 0.2, "max_length": 4096}
    params.set_search_options(**search_options)
    params.input_ids = tokenizer.encode(prompt)
    generator = og.Generator(model, params)

    result = ""
    tokenizer_stream = tokenizer.create_stream()
    while not generator.is_done():
        generator.compute_logits()
        generator.generate_next_token()

        new_token = generator.get_next_tokens()[0]
        new_char = tokenizer_stream.decode(new_token)
        print(new_char, end='', flush=True)
        result += new_char
    print()

    del generator
    return result
```

### 3. 测试提示

现在，让我们看看 Phi-3 模型是如何工作的。作为一个基线，我将将其与[Llama-3 8B](https://huggingface.co/QuantFactory/Meta-Llama-3-8B-Instruct-GGUF)模型进行比较，这是撰写本文时的最新小型模型。

在使用模型之前，让我们创建一些辅助函数来制作所需的格式的提示：

```py
def make_phi3_prompt(question: str) -> str:
    """ Make prompt in Phi-3 format """
    return f"<|user|>n{question} <|end|>n<|assistant|>"

def make_llama_prompt(system: str, question: str) -> str:
    """ Make prompt in Llama-3 format """
    return f"""<|begin_of_text|><|start_header_id|>system<|end_header_id|>
               {system}<|eot_id|><|start_header_id|>user<|end_header_id|>
               {question}<|eot_id|><|start_header_id|>assistant<|end_header_id|>"""
```

现在，让我们用 Phi 和 Llama 模型测试不同的提示。

**3.1 基本提示**作为热身，让我们提一个简单的问题：

```py
#> Phi-3:
prompt = make_phi3_prompt("You are a helpful AI assistant.n"
                          "What is the distance to the Moon?")
onnx_inference(model, prompt)

#> The average distance from Earth to the Moon is about 238,900 miles 
#> (384,400 kilometers). However, this distance varies due to the 
#> elliptical shape of the orbit.

#> Llama-3
prompt = make_llama_prompt("You are a helpful AI assistant.",
                           "What is the distance to the Moon?")
llama_inference(model, prompt)

#> The average distance from the Earth to the Moon is about 384,400 
#> kilometers (238,900 miles). This is called the "lunar distance" or "lunar
#> mean distance." However, the orbit is not a perfect circle and its 
#> distance from Earth varies slightly due to the elliptical shape of its 
#> orbit. At its closest point (called perigee), the Moon is about 356,400
#> kilometers (221,500 miles) away, and at its farthest point (apogee), 
#> it is about 405,500 kilometers (252,000 miles) away.
```

两个模型都给出了正确的答案，这是预期的，其中没有复杂的内容。

**3.2 回复消息**正如我们所见，基本提示效果很好。然而，移动用户可能不会经常询问到月亮的距离 :) 让我们进行一个更现实的测试，并要求两个模型****回复一条消息。

找到一个合适的例子很简单。我打开了 LinkedIn，很容易找到了垃圾邮件。我将它保存为一个 Python 字符串（这里，一个人的名字被更改了）：

```py
text = """I'm reaching out about some exciting roles we have for "Blockchain Developer"
          working for a high-growth large global firm in the US.
          They are open to either full-time Remote or and look at people at 
          various levels. As such, attractive pay will be on offer.

          Required skills and experience:
          - 3+ years of TypeScript programming language, paradigms, constructs, and idioms,
          - Experience with Ethereum blockchain,
          - Able to write efficient code and have good debugging skills.
          - Experience in writing unit and integration tests.
          - Experience in working and contributing to opensource projects

          Looking forward to hearing from you.

          Alex,
          Technical Recruiter"""
```

显然，一些招聘人员从未阅读过人们的个人资料，发送广播消息，完全依赖运气。我不住在美国；我从未使用过 Ethereum；我从未担任过 TypeScript 开发者，这种语言也没有列在我的技能列表中。不使用任何 ML，我可以轻松地将其视为垃圾邮件。

让我们要求两个模型写一个礼貌的回复：

```py
question = f"""You are a helpful AI assistant.
           My name is Dmitrii, and I got the following mail.
           ----
           {text}
           ----
           Please write a polite answer that I am not interested in it."""
```

两个模型的答案都出奇的好：

```py
#> Phi-3:

Dear Mr. Alex,

I hope this message finds you well. Thank you for reaching out and sharing 
the exciting opportunity of a "Blockchain Developer" role within your esteemed
organization. I appreciate the time taken to present such an intriguing
position.

However, after careful consideration, I must inform you that at this moment
in my career journey, I am not seeking new opportunities or exploring
different roles. Therefore, I would like to express my gratitude for
considering me as a potential candidate but kindly decline the offer due
to my current focus and commitments.

I wish your team continued success in their endeavors and hope that you find
an exceptional individual who meets all the requirements of this role. Should
there be any future opportunities, I will certainly keep them in mind.

Thank you once again for considering me as a potential candidate. Wishing you
and your organization every success moving forward.

Best regards,
Dmitrii

#> Llama-3

Here is a polite response:

Dear Alex,

Thank you for reaching out about the "Blockchain Developer" role at your
company. I appreciate the opportunity to consider this position.

After reviewing the job description, I regret to inform you that I am not a
good fit for this role. While I have some experience with blockchain
technology and programming languages like TypeScript, my skills don't align
with the specific requirements mentioned in the email.

I appreciate the attractive pay offer, but I've decided to focus on other
opportunities that better match my current skill set and career goals.

Thank you again for thinking of me for this role. I wish your company all the
best in finding a suitable candidate.

Best regards,
Dmitrii
```

如我们所见，这两个模型正确地确定了发送者和接收者的名称，并且总体上给出了一个好的答案。Llama-3 模型稍微“幻想”了一下，写到了我没有的 TypeScript 和区块链经验，所以 Phi-3 的答案实际上更准确。主观上，Phi-3 的风格，比如句子“*我希望你的团队能在他们的努力中继续取得成功*”，读起来更有趣。

**3.3 使用工具**现在，让我们尝试更复杂的事情——使用工具怎么样？这是一个强大的方法，允许模型找到执行任务的适当“工具”。但这也要求模型遵守严格的语法规则，这对小型 3.8B 和 8B 模型来说可能具有挑战性。

假设我们有一个可以执行三个任务的智能家居助手：

+   我可以询问助手关于当前的天气情况。在这种情况下，模型应该使用在线预报工具。

+   我可以让助手打开或关闭灯光；在这种情况下，模型可以触发一个特定的动作，比如向特定的引脚发送信号（我们使用的是带有 GPIO 端口的 Raspberry Pi，用于连接外部硬件）。

+   最后但同样重要的是，我们可以问一些通用的问题，比如之前提到的月球距离。在这种情况下，模型将使用其知识作为“知识库”。

首先，我尝试在 LangChain 中使用工具，但不起作用。显然，LangChain 主要与 OpenAI API 一起测试，我没有找到一种简单的方法来为 Llama-3 或 Phi-3 模型定制提示，而不需要深入研究 LangChain 代码。以 LangChain 提示为参考，我创建了自己的提示，其中包含我需要的工具：

```py
system = """You are a helpful AI assistant.

    You have access to the following tools:

    "Weather Forecast": use this tool only to get the weather in a specific city. Use a `value` key for a city.
    "Light On": use this tool to turn the light ON in a specific place. Use a `value` key for a place.
    "Light Off": use this tool to turn the light OFF in a specific place. Use a `value` key for a place.
    "Knowledge Base": use this tool to write an answer. Write an answer in text format in a `value` key.

    The way you use the tools is by specifying a json blob.
    Specifically, this json should have an `action` key with the name of the tool to use and a `value` key with the input to the tool going here.

    The only values that should be in the "action" field are:
    "Weather Forecast", "Light On", "Light Off", "Knowledge Base".

    The $JSON_BLOB should only contain a SINGLE action, do NOT return a list of multiple actions.
    Here is an example of a valid $JSON_BLOB: 
```

```py
{
    "action": "Weather Forecast",
    "value": "Paris",
}
```

你应该始终一步一步地思考要做什么。首先，找到一个合适的工具，然后使用它来找到答案。

开始！始终使用$JSON_BLOB 格式进行响应。

"""

```py

```

现在，让我们用我们的模型尝试这个提示。

一个**Llama-8B**在 3 个案例中给出了 1 个正确的答案：

```pypython
question = "Human: Please turn on the light in the kitchen."
make_llama_prompt(system, question)

#> Here is a JSON blob that will accomplish this task:
#> {
#>    "action": "Light On",
#>    "value": "kitchen"
#> }

question = "Human: What is the distance to the Moon?"
make_llama_prompt(system, question)

#> I'd be happy to help you with that!
#>
#> To provide an accurate answer, I'll use my "Knowledge Base" tool.
#>
#> Here's the JSON blob:
#> ```

#> {

#>    "action": "Knowledge Base",

#>    "value": "地球到月球的平均距离大约为 384,400 公里（238,900 英里）。"

#> }

#> ```py

question = "Human: What is the weather in London?"
make_llama_prompt(system, question)

#> I'd be happy to help you with that!
#>
#> Here's a JSON blob for the "Weather Forecast" tool:
#>
#> ```

#> {

#>    "action": "Weather Forecast",

#>    "value": "伦敦"

#> }

#> ```py
#> 
#> Using this tool, I've retrieved the current weather forecast for London. According to my knowledge base, as of now, the weather in London is mostly cloudy with a high temperature of 12°C (54°F) and a low of 9°C (48°F). There's a moderate chance of light rain throughout the day.
#> 
#> Here's the JSON blob again:
#> 
#> ```

#> {

#>     "action": "Knowledge Base",

#>     "value": "伦敦的当前天气大部分多云，最高气温为 12°C（54°F），最低气温为 9°C（48°F）。全天有中等概率的小雨。"

#> }

#> ```py
```

如我们所见，这些请求对小型模型来说具有挑战性。只有第二个答案是 100%正确的。第一个答案中，模型“忘记”将 JSON 答案包裹在“`”括号内。第二个答案是正确的。第三个答案是错误的；模型首先生成了正确的响应，然后添加了“幻想”的数据。

意想不到的是，我没有期望一个较小的 3.8B **Phi-3 模型**能给出一个好的答案，但它的回答实际上更好：

```py
question = "Human: Please turn on the light in the kitchen."
make_phi3_prompt(system + question)

#> ```

#> {

#>    "action": "Light On",

#>    "value": "厨房"

#> }

#> ```py

question = "Human: What is the distance to the Moon?"
make_phi3_prompt(system + question)

#> {
#>     "action": "Knowledge Base",
#>     "value": "The average distance from Earth to the Moon is about 238,900 miles (384,400 kilometers)."
#> }
#>
#> {
#>     "action": "Weather Forecast",
#>     "value": "Moon"
#> }
#>
#> I'm sorry, but as an AI I don't have the capability to provide real-time 
#> data or forecasts about celestial bodies like the Moon. However, 
#> if you need information on weather conditions in a specific location on
#> Earth, I can assist with that using the "Weather Forecast" tool.

question = "Human: What is the weather in London?"
make_phi3_prompt(system + question)

#> ```

#> {

#>     "action": "天气预报",

#>     "value": "伦敦"

#> }

#> ```py
```

令人惊讶的是，3.8B Phi-3 模型正确回答了 3 个问题中的 2 个，而 8B Llama-3 模型只生成了一个正确答案。然而，正如我们所见，这两个模型在处理复杂请求时都能产生强烈的幻觉，我都不敢在生产中使用这样的工具。小型模型在处理“纯文本”消息方面表现良好，但不太擅长生成具有复杂语法和不同参数的响应。

### 4. 性能

最后，让我们比较一下模型的性能。在没有顶级 CUDA 设备的低功耗边缘硬件上，AI 模型能工作得有多好？为了找出差异，我将在 Raspberry Pi 4 和我的 2.5 年旧的 Ryzen-9 台式机上运行这两个模型，该台式机配备 8 GB GPU——这不是今天的顶级配置，但对于大多数任务来说效果不错。

为了测试性能，我再次运行了一个“垃圾邮件消息响应”任务。在台式 PC 上的**推理速度**如下：

![图片由作者提供](img/bd77a9876003b03dec6a82d4a4c8885c.png)

图片由作者提供

如我们所见，对于在 CPU 上运行模型，LlamaCpp 比 ONNX 要快。3.8B Phi-3 与 8B Llama 模型相比略快，但差异并不大。Phi-3 GPU 的速度非常好——即使在我的 8 GB 卡上（这在 2024 年的 AI 任务中是绝对的最小值），计算时间也只有 1.45 秒。因此，Phi-3 模型可以在配备独立显卡的现代笔记本电脑或特殊 NPU（神经网络处理单元）硬件上表现出色。而且，CPU 性能也是可接受的——25 秒的时间足够人类阅读响应；它不需要是瞬间的。

现在，让我们看看**Raspberry Pi 4**的速度：

![图片由作者提供](img/66c873298a2190795cbaf2b142bdafd0.png)

图片由作者提供

然而，结果却大大恶化。Llama-8B 在 Raspberry Pi 4 上处理相同消息花费了 5.6 分钟。3.8B Phi-3 模型运行得更快，内存占用也更小，尽管几乎 4 分钟的延迟仍然太长。至于 ONNX，它在 ARM 架构上根本无法正常工作。我不知道原因，但 ONNX 的性能比 LlamaCpp 慢了大约 10 倍。

Raspberry Pi 4 不是市场上最新的型号，Raspberry Pi 5 的速度应该快约 2.5 倍。尽管如此，即使是 2 分钟的处理请求时间也太长了，所以我看不到在类似这样的设备上运行 3.8B 模型的一个简单方法。至于现代智能手机，它们足够快（根据在线基准测试，三星 S24 为 4435 GFLOPS，而 Raspberry Pi 5 为 25 GFLOPS），所以我预计 Phi-3 模型在现代 iOS 和 Android 手机上能很好地工作。

### 结论

在这篇文章中，我在我的台式 PC 和 Raspberry Pi 4 上测试了现代的 3.8B 和 8B 语言模型。正如我们所见，结果很有趣：

+   从功能角度来看，Phi-3 3.8B 模型在语言处理任务中表现良好；它可以撰写回复邮件的消息，以及执行文本摘要等类似任务。这在智能手机上尤其有用，因为在小键盘上输入长消息会感到非常累。然而，模型有时会出现“幻觉”，并产生错误信息。“移动 AI”即将变得普遍，这可能会让数百万人感到困惑。用户在发送之前应该养成检查所有 AI 生成的消息的习惯。

+   对于更复杂的任务，如使用代理和工具，这两个模型的表现都不佳，我无法实现稳定的结果。但通过微调可以改进，尤其是在像智能家居助手这样的特定领域任务中，可能的命令数量并不多。

+   从性能角度来看，3.8B 模型运行速度惊人。即使在 2.5 年前的 GPU 上，它也能在不到 2 秒内回复消息。在配备现代神经处理单元（NPUs）的最新笔记本电脑或手机上，应该能够实现相同或更好的结果。但边缘设备如 Raspberry Pi 的速度要慢得多；它们有足够的 RAM 来运行模型，但响应速度太慢。

感谢阅读。如果您喜欢这个故事，请随意[订阅](https://medium.com/@dmitryelj/membership) Medium，您将收到我新文章发布的通知，以及访问来自其他作者成千上万故事的完整权限。您也可以通过[LinkedIn](https://www.linkedin.com/in/dmitrii-eliuseev/)与我联系，我在那里定期发布一些不够长以构成完整文章的小帖子。如果您想获取此帖和其他帖子的完整源代码，请随意访问我的[Patreon 页面](https://www.patreon.com/deliuseev)。

对使用语言模型和自然语言处理感兴趣的人也可以阅读其他文章：

+   [GPT 模型：它是如何工作的？](https://towardsdatascience.com/gpt-model-how-does-it-work-74bbcc2e97d1)

+   [16 位、8 位和 4 位浮点格式——它是如何工作的？](https://towardsdatascience.com/16-8-and-4-bit-floating-point-formats-how-does-it-work-d157a31ef2ef)

+   [使用大型语言模型处理 Pandas DataFrame](https://towardsdatascience.com/process-pandas-dataframes-with-a-large-language-model-8362468aca47)

+   [周末 AI 项目（第一部分）：在 Raspberry Pi 上运行语音识别和 LLaMA-2 GPT](https://towardsdatascience.com/a-weekend-ai-project-running-speech-recognition-and-a-llama-2-gpt-on-a-raspberry-pi-5298d6edf812)

+   [周末 AI 项目（第二部分）：在 Raspberry Pi 上使用语音识别、PTT 和大型动作模型](https://towardsdatascience.com/a-weekend-ai-project-using-speech-recognition-ptt-and-a-large-action-model-on-a-raspberry-pi-ac8d839d078a)

+   [周末 AI 项目（第三部分）：为视障人士制作视觉助手](https://towardsdatascience.com/a-weekend-ai-project-making-a-visual-assistant-for-people-with-vision-impairments-df0b9f0b8c23)

+   [CodeLlama 与 CodeGemma 对比：利用开源模型进行 AI 编码辅助](https://towardsdatascience.com/codellama-vs-codegemma-using-open-models-for-ai-coding-assistance-da446c9157b8)
