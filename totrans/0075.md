# 一周内完成的人工智能项目：在树莓派上运行语音识别和 LLaMA-2 GPT

> 原文：[`towardsdatascience.com/a-weekend-ai-project-running-speech-recognition-and-a-llama-2-gpt-on-a-raspberry-pi-5298d6edf812`](https://towardsdatascience.com/a-weekend-ai-project-running-speech-recognition-and-a-llama-2-gpt-on-a-raspberry-pi-5298d6edf812)

![运行 LLaMA 模型的树莓派，图片由作者提供](img/aa5ec072d9935ce3bed48eb2fd4d3f00.png)

运行 LLaMA 模型的树莓派，图片由作者提供

现在，没有人会对在云端运行深度学习模型感到惊讶。但在边缘或消费设备的世界里，情况可能会更加复杂。这有几个原因。首先，使用云 API 需要设备始终在线。这对网络服务来说不是问题，但对于需要在没有互联网接入的情况下功能正常运行的设备来说，这可能是一个致命的问题。其次，云 API 需要付费，客户可能不会高兴再支付另一项订阅费用。最后但同样重要的是，几年后，项目可能完成，API 端点将被关闭，昂贵的硬件将变成一块砖头。这对客户、生态系统和环境自然是不利的。这就是为什么我相信最终用户的硬件应该完全离线功能正常，无需额外费用或使用在线 API（好吧，它可以作为可选但不是强制性的）。

在这篇文章中，我将展示如何在树莓派上运行 LLaMA GPT 模型和自动语音识别（ASR）。这将使我们能够向树莓派提问并获得答案。并且，正如承诺的那样，所有这些都将完全离线工作。

让我们开始吧！

本文展示的代码旨在在树莓派上运行。但大部分方法（除了“显示”部分）也将在 Windows、OSX 或 Linux 笔记本电脑上运行。所以，那些没有树莓派的读者也可以轻松测试代码而不会遇到任何问题。

### 硬件

对于这个项目，我将使用**树莓派 4**。它是一款运行 Linux 的单板计算机；它体积小，只需 5V 直流电源，没有风扇和主动冷却：

![树莓派 4，图片来源维基百科](img/ee026d6a9db7213fd2f657925e248561.png)

树莓派 4，图片来源 [维基百科](https://en.wikipedia.org/wiki/Raspberry_Pi)

更新的 2023 型号，树莓派 5，应该会更好；根据基准测试，它的速度几乎快了 2 倍。但它的价格也几乎贵了 50%，而对我们这次测试来说，树莓派 4 已经足够好了。

至于**RAM 大小**，我们有两种选择：

+   8GB RAM 的树莓派允许我们运行[7B LLaMA-2 GPT](https://huggingface.co/TheBloke/Llama-2-7B-Chat-GGUF)模型，该模型在 4 位量化模式下的内存占用大约为 5GB。

+   2GB 或 4GB 的设备允许我们运行更小的模型，如[TinyLlama-1B](https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF)。作为额外的好处，这个模型也更快，但正如我们稍后将会看到的，它的回答可能稍微“笨拙”一些。

这两种模型都可以从 HuggingFace 下载，并且通常几乎不需要更改代码。

树莓派是一款完整的 Linux 计算机，我们可以通过 SSH 在终端中轻松查看输出。但是，它并不那么有趣，也不适合像机器人这样的移动设备。对于树莓派，我将使用单色**128×64 I2C OLED 显示屏**。此显示屏只需 4 根线即可连接：

![I2C OLED 显示屏连接，图像由作者在 Fritzing 中制作](img/626cc07fa1777f1c19f9eb09c2bf11b9.png)

I2C OLED 显示屏连接，图像由作者在 Fritzing 中制作

显示屏和电线可以在亚马逊上以$5–10 美元的价格购买；不需要焊接技能。在树莓派设置中必须启用 I2C 接口；关于这一点有足够的教程。出于简单起见，我将在此省略硬件部分，只关注 Python 代码。

### 显示屏

我将从显示屏开始，因为在测试期间在屏幕上看到一些内容会更好。一个[Adafruit_CircuitPython_SSD1306](https://github.com/adafruit/Adafruit_CircuitPython_SSD1306)库允许我们在 OLED 显示屏上显示任何图像。这个库有一个低级接口；它只能从内存缓冲区绘制像素或单色位图。为了使用可滚动的文本，我创建了一个数组来存储文本缓冲区和一个名为`_display_update`的方法来绘制文本：

```py
from PIL import Image, ImageDraw, ImageFont
try:
    import board
    import adafruit_ssd1306
    i2c = board.I2C()
    oled = adafruit_ssd1306.SSD1306_I2C(pixels_size[0], pixels_size[1], i2c)
except ImportError:
    oled = None

char_h = 11
rpi_font_poath = "DejaVuSans.ttf"
font = ImageFont.truetype(rpi_font_poath, char_h)
pixels_size = (128, 64)
max_x, max_y = 22, 5
display_lines = [""]

def _display_update():
    """ Show lines on the screen """
    global oled
    image = Image.new("1", pixels_size)
    draw = ImageDraw.Draw(image)
    for y, line in enumerate(display_lines):
        draw.text((0, y*char_h), line, font=font, fill=255, align="left")

    if oled:
        oled.fill(0)
        oled.image(image)
        oled.show()
```

这里，一个`(22, 5)`变量包含了我们可以显示的行数和列数。如果发生`ImportError`，`oled`变量也可以为 None；例如，如果我们将此代码在笔记本电脑上而不是树莓派上运行。

为了模拟文本滚动，我还创建了两个辅助方法：

```py
def add_display_line(text: str):
    """ Add new line with scrolling """
    global display_lines
    # Split line to chunks according to screen width
    text_chunks = [text[i: i+max_x] for i in range(0, len(text), max_x)]
    for text in text_chunks:
        for line in text.split("n"):
            display_lines.append(line)
            display_lines = display_lines[-max_y:]
    _display_update()

def add_display_tokens(text: str):
    """ Add new tokens with or without extra line break """
    global display_lines
    last_line = display_lines.pop()
    new_line = last_line + text
    add_display_line(new_line)
```

第一个方法是向显示屏添加新行；如果字符串太长，该方法会自动将其拆分为多行。第二个方法是添加不带“回车符”的文本标记；我将使用它来显示 GPT 模型的答案。`add_display_line`方法允许我们使用如下代码：

```py
for p in range(20):
    add_display_line(f"{datetime.now().strftime('%H:%M:%S')}: Line-{p}")
    time.sleep(0.2)
```

如果一切设置正确，输出应该看起来像这样：

![OLED 显示屏，图像由作者制作](img/9b2dfb6c135891bca9173df093f9ebea.png)

OLED 显示屏，图像由作者制作

对于外部显示屏，如[Luma-oled](https://github.com/rm-hull/luma.oled)，也有专门的库，但我们的解决方案对于这项任务已经足够好了。

### 自动语音识别（ASR）

对于语音识别（ASR），我将使用 HuggingFace 🤗的[Transformers](https://huggingface.co/docs/transformers/main_classes/pipelines)库，该库允许我们用几行 Python 代码实现语音识别：

```py
from transformers import pipeline
from transformers.pipelines.audio_utils import ffmpeg_microphone_live

asr_model_id = "openai/whisper-tiny.en"
transcriber = pipeline("automatic-speech-recognition",
                       model=asr_model_id,
                       device="cpu")
```

这里，我使用了[Whisper-tiny-en](https://huggingface.co/openai/whisper-tiny.en)模型，该模型在 680K 小时的语音数据上进行了训练。这是最小的 Whisper 模型；其文件大小为 151MB。当模型加载时，我们可以使用`ffmpeg_microphone_live`方法从麦克风获取数据：

```py
def transcribe_mic(chunk_length_s: float) -> str:
    """ Transcribe the audio from a microphone """
    global transcriber
    sampling_rate = transcriber.feature_extractor.sampling_rate
    mic = ffmpeg_microphone_live(
            sampling_rate=sampling_rate,
            chunk_length_s=chunk_length_s,
            stream_chunk_s=chunk_length_s,
        )

    result = ""
    for item in transcriber(mic):
        result = item["text"]
        if not item["partial"][0]:
            break
    return result.strip()
```

实际上，5-10 秒足够说出短语。Raspberry Pi 没有麦克风，但任何 USB 麦克风都可以完成这项工作。此代码也可以在笔记本电脑上测试；在这种情况下，将使用内置麦克风。

### 大型语言模型（LLM）

现在，让我们添加大型语言模型。首先，我们需要安装所需的库：

```py
pip3 install llama-cpp-python
pip3 install huggingface-hub sentence-transformers langchain
```

在使用 LLM 之前，我们需要下载它。正如之前讨论的，我们有两种选择。对于 8GB 的 Raspberry Pi，我们可以使用 7B 模型。对于 2GB 的设备，1B 的“小型”模型是唯一可行的选择；更大的模型根本无法装入 RAM。要下载模型，我们可以使用`huggingface-cli`工具：

```py
huggingface-cli download TheBloke/Llama-2-7b-Chat-GGUF llama-2-7b-chat.Q4_K_M.gguf --local-dir . --local-dir-use-symlinks False
OR
huggingface-cli download TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf --local-dir . --local-dir-use-symlinks False
```

如我们所见，我使用了`Llama-2–7b-Chat-GGUF`和`TinyLlama-1–1B-Chat-v1-0-GGUF`模型。较小的模型运行更快，但较大的模型可能提供更好的结果。

当模型下载完成后，我们可以使用它：

```py
from langchain.llms import LlamaCpp
from langchain.callbacks.manager import CallbackManager
from langchain.callbacks.streaming_stdout import StreamingStdOutCallbackHandler
from langchain.prompts import PromptTemplate
from langchain.schema.output_parser import StrOutputParser

llm: Optional[LlamaCpp] = None
callback_manager: Any = None

model_file = "tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf"  # OR "llama-2-7b-chat.Q4_K_M.gguf"
template_tiny = """<|system|>
                   You are a smart mini computer named Raspberry Pi. 
                   Write a short but funny answer.</s>
                   <|user|>
                   {question}</s>
                   <|assistant|>"""
template_llama = """<s>[INST] <<SYS>>
                    You are a smart mini computer named Raspberry Pi.
                    Write a short but funny answer.</SYS>>
                    {question} [/INST]"""
template = template_tiny

def llm_init():
    """ Load large language model """
    global llm, callback_manager

    callback_manager = CallbackManager([StreamingCustomCallbackHandler()])
    llm = LlamaCpp(
        model_path=model_file,
        temperature=0.1,
        n_gpu_layers=0,
        n_batch=256,
        callback_manager=callback_manager,
        verbose=True,
    )

def llm_start(question: str):
    """ Ask LLM a question """
    global llm, template

    prompt = PromptTemplate(template=template, input_variables=["question"])
    chain = prompt | llm | StrOutputParser()
    chain.invoke({"question": question}, config={})
```

有趣的是，尽管两个模型都使用了相同的`LLaMA`名称，但它们使用了不同的提示格式。

使用该模型很简单，但这里有一个棘手的部分：我们需要将答案逐个字符地显示在 OLED 屏幕上。为此，我将使用一个**自定义回调**，它将在 LLM 生成新标记时执行：

```py
class StreamingCustomCallbackHandler(StreamingStdOutCallbackHandler):
    """ Callback handler for LLM streaming """

    def on_llm_start(
        self, serialized: Dict[str, Any], prompts: List[str], **kwargs: Any
    ) -> None:
        """ Run when LLM starts running """
        print("<LLM Started>")

    def on_llm_end(self, response: Any, **kwargs: Any) -> None:
        """ Run when LLM ends running """
        print("<LLM Ended>")

    def on_llm_new_token(self, token: str, **kwargs: Any) -> None:
        """ Run on new LLM token. Only available when streaming is enabled """
        print(f"{token}", end="")
        add_display_tokens(token)
```

在这里，我使用了之前创建的`add_display_tokens`方法。还使用了`print`方法，因此相同的代码可以在没有 Raspberry Pi 的普通 PC 上执行。

### 测试

最后，是时候将所有部分组合在一起了。代码很简单：

```py
if __name__ == "__main__":
    add_display_line("Init automatic speech recogntion...")
    asr_init()

    add_display_line("Init LLaMA GPT...")
    llm_init()

    while True:
        # Q-A loop:
        add_display_line("Start speaking")
        add_display_line("")
        question = transcribe_mic(chunk_length_s=5.0)
        if len(question) > 0:
            add_display_tokens(f"> {question}")
            add_display_line("")

            llm_start(question)
```

在这里，Raspberry Pi 在 5 秒内记录音频，然后语音识别模型将音频转换为文本；最后，识别的文本被发送到 LLM。结束后，过程会重复。这种方法可以通过使用自动音频电平阈值等方法进行改进，但对于“周末项目”的目的来说，已经足够好了。

实际上，输出看起来是这样的：

![Tiny LLaMA 推理，图片由作者提供](img/dbe15939d5d67891c11ed4dc344e7892.png)

Tiny LLaMA 推理，图片由作者提供

在这里，我们可以看到 1B LLM 在 Raspberry Pi 4 上的推理速度。正如之前提到的，Raspberry Pi 5 应该快 30-40%。

我没有使用任何“官方”基准（如 BLEU 或 ROUGE）来比较 1B 和 7B 模型的质量。主观上，7B 模型提供了更准确和更有信息量的答案，但它也需要更多的 RAM，加载时间更长（文件大小分别为 4.6GB 和 0.7GB），并且速度慢 3-5 倍。至于功耗，运行模型、连接 OLED 屏幕和 USB 麦克风的 Raspberry Pi 4 平均需要 3-5W。

### 结论

在这篇文章中，我们能够在 Raspberry Pi 上运行自动语音识别和大型语言模型，这是一个可以完全自主运行的便携式 Linux 计算机。不同的模型可以在云中使用，但对我来说，当我可以触摸并看到它是如何工作时，与“真实事物”一起工作更有趣。

这样的原型也是使用 GPT 模型的一个有趣的里程碑。甚至就在 1-2 年前，我们还无法想象大型语言模型能够在廉价的消费级硬件上运行。我们正进入智能设备的时代，这些设备将能够理解人类语言，响应文本命令，或执行不同的动作。也许在未来，像电视或微波炉这样的设备将完全没有按钮，我们只需与他们交谈即可。正如我们从视频中看到的那样，LLM 仍然运行得有点慢。但我们都知道摩尔定律——显然，5-10 年后，同样的模型将能够轻松地运行在 1 美元的芯片上，就像我们现在可以在 5 美元的 ESP32 板上运行一个完整的 PDP-11 模拟器（PDP 是 80 年代价值 10 万美元的计算机）一样。

在下一部分，我将展示如何使用按说话按钮进行语音识别，我们将以“Rabbit”风格实现数据处理 AI 流程。敬请期待。

如果你喜欢这个故事，请随意[订阅](https://medium.com/@dmitryelj/membership)Medium，你将在我新文章发布时收到通知，以及访问来自其他作者成千上万故事的完整权限。你还可以通过[LinkedIn](https://www.linkedin.com/in/dmitrii-eliuseev/)与我建立联系。如果你想要获取这篇文章和其他文章的完整源代码，请随意访问我的[Patreon 页面](https://www.patreon.com/deliuseev)。

对使用语言模型和自然语言处理感兴趣的人也可以阅读其他文章：

+   [LLMs for Everyone: Running LangChain and a MistralAI 7B Model in Google Colab](https://towardsdatascience.com/llms-for-everyone-running-langchain-and-a-mistralai-7b-model-in-google-colab-246ca94d7c4d)

+   [LLMs for Everyone: Running the LLaMA-13B model and LangChain in Google Colab](https://towardsdatascience.com/llms-for-everyone-running-the-llama-13b-model-and-langchain-in-google-colab-68d88021cf0b)

+   [LLMs for Everyone: Running the HuggingFace Text Generation Inference in Google Colab](https://towardsdatascience.com/llms-for-everyone-running-the-huggingface-text-generation-inference-in-google-colab-5adb3218a137)

+   [Natural Language Processing For Absolute Beginners](https://towardsdatascience.com/natural-language-processing-for-absolute-beginners-a195549a3164)

+   [16, 8, and 4-bit Floating Point Formats – How Does it Work?](https://towardsdatascience.com/16-8-and-4-bit-floating-point-formats-how-does-it-work-d157a31ef2ef)

感谢阅读。
