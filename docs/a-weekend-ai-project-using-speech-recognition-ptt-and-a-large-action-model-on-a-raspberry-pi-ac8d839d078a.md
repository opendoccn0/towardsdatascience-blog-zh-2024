# 一个周末的 AI 项目：在树莓派上使用语音识别、PTT 和大型动作模型

> 原文：[`towardsdatascience.com/a-weekend-ai-project-using-speech-recognition-ptt-and-a-large-action-model-on-a-raspberry-pi-ac8d839d078a`](https://towardsdatascience.com/a-weekend-ai-project-using-speech-recognition-ptt-and-a-large-action-model-on-a-raspberry-pi-ac8d839d078a)

![图片由作者提供](img/e35ce1dbf223b7dffb74ba279796adfa.png)

图片由作者提供

在 2024 年初，几乎所有技术评论员都写了关于 Rabbit R1 的文章——这是第一个售价 199 美元的便携式“AI 助手”。根据作者的说法，它使用“神经符号编程”和 LAM（“大型动作模型”）来执行不同的任务。但它是如何工作的呢？最好的办法就是自己制作原型！

对于之前从未听说过 Rabbit R1 的读者，可以在 YouTube 上找到很多类似的评论：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FHy2r7luwS10%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DHy2r7luwS10&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FHy2r7luwS10%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FHy2r7luwS10%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DHy2r7luwS10&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FHy2r7luwS10%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

本文还受到了 Nabil Alouani 的帖子启发，他对如何制作 Rabbit R1 进行了有趣的分析：

> [**Rabbit 的新 AI 设备可以通过应用为你做任何事情——但它是如何工作的？**](https://towardsdatascience.com/rabbits-new-ai-device-uses-apps-on-your-behalf-to-do-anything-but-how-exactly-does-it-work-adabd5e32d2c)

我将用 Python 代码实现类似的想法，并观察它在实际的树莓派硬件上的工作情况以及需要解决哪些挑战。

在我们开始之前，一个小提示：我与 Rabbit 团队或其销售没有关联。

### 组件

在这篇文章中，我们将制作一个包含多个组件的 AI 助手：

+   一个麦克风 **** 和**一个**按谈（PTT）按钮。

+   自动语音识别（ASR），可以将录音音频数据转换为文本。

+   一个在设备上本地运行的小型语言模型。该模型将解析由 ASR 识别的文本中的动作。

+   如果动作对本地模型来说是未知的，设备将调用公共 API。在这里，将有两个选项：我们将使用 OpenAI API（对于那些有密钥的人）和 LLaMA 模型（对于那些想要免费解决方案的人）。

+   结果（本地模型的动作或“大”模型的文本响应）将在设备屏幕上显示。

本文中的代码是为树莓派编写的，但也可以在普通 PC 上测试。现在，让我们开始吧！

### 硬件

对于这个项目，我将使用 Raspberry Pi 4，这是一款运行 Linux 的单板计算机。树莓派拥有大量的 GPIO（通用输入/输出）引脚，这使我们能够连接不同的硬件。它是便携的，只需要 5V 直流电源。我还将连接一个 128×64 OLED 显示屏和一个按钮；连接图如下所示：

![布线图，图片由作者制作，使用 Fritzing 制作](img/dfc1ea17fb5942a3f2abdccd1a0ba852.png)

布线图，图片由作者制作，使用 Fritzing 制作

在撰写本文时，树莓派的价格约为 80-120 美元，具体取决于型号（RPi 5 速度更快但更贵）和 RAM 大小（至少需要 4GB 才能运行语言模型）。显示屏、按钮和一套电线可以在亚马逊上额外购买 10-15 美元。对于声音录制，任何 USB 麦克风都可以完成工作。树莓派的设置很简单；关于这一点有足够的教程。重要的是要提到，Raspbian 有 32 位和 64 位版本。我们需要 64 位版本，因为大多数现代 Python 库不再提供 32 位版本。

现在，让我们谈谈软件部分。

### 按键对讲（PTT）

在树莓派上实现 PTT 模式相对简单。正如我们可以从布线图中看到的那样，PTT 按钮连接到其中一个引脚（在我们的例子中，是引脚 21）。为了读取其值，我们首先需要导入 GPIO 库并配置引脚：

```py
try:
    import RPi.GPIO as gpio
except (RuntimeError, ImportError):
    gpio = None

button_pin = 21
gpio.setup(button_pin, gpio.IN, pull_up_down=gpio.PUD_UP)
```

在这里，我将引脚 21 设置为“输入”并启用了上拉电阻。上拉意味着当按钮未按下时，输入通过内部电阻连接到“电源”，其值等于“1”。当按钮被按下时，输入值等于“0”（因此 Python 代码中的值将相反：“1”表示按钮未按下，“0”表示否则）。

当输入引脚配置完成后，我们只需要一行代码来读取其值：

```py
value = gpio.input(button_pin)
```

为了使编码更容易，我创建了一个`GPIOButton`类，它允许我记住最后一个按钮状态。通过比较状态，我可以轻松地检测按钮是否被按下或释放：

```py
class GPIOButton:
    def __init__(self, pin_number: int):
        self.pin = pin_number
        self.is_pressed = False
        self.is_pressed_prev = False
        if gpio is not None:
            gpio.setup(self.pin, gpio.IN, pull_up_down=gpio.PUD_UP)

    def update_state(self):
        """ Update button state """
        self.is_pressed_prev = self.is_pressed
        self.is_pressed = self._pin_read(self.pin) == 0

    def is_button_pressed(self) -> bool:
        """ Button was pressed by user """
        return self.is_pressed and not self.is_pressed_prev

    def is_button_hold(self) -> bool:
        """ Button still pressed by user """
        return self.is_pressed and self.is_pressed_prev

    def is_button_released(self) -> bool:
        """ Button released by user """
        return not self.is_pressed and self.is_pressed_prev

    def reset_state(self):
        """ Clear the button state """
        self.is_pressed = False
        self.is_pressed_prev = False

    def _pin_read(self, pin: int) -> int:
        """ Read pin value """
        return gpio.input(pin) if gpio is not None else 0
```

这种方法还允许我们为没有树莓派的人创建一个“**虚拟按钮**”。例如，这个“按钮”在应用程序启动后的前 5 秒被按下：

```py
class VirtualButton(GPIOButton):
    def __init__(self, delay_sec: int):
        super().__init__(pin_number=-1)
        self.start_time = time.monotonic()
        self.delay_sec = delay_sec

    def update_state(self):
        """ Update button state: button is pressed first N seconds """
        self.is_pressed_prev = self.is_pressed
        self.is_pressed = time.monotonic() - self.start_time < self.delay_sec
```

使用“虚拟按钮”，此代码可以轻松地在 Windows、Mac 或 Linux PC 上测试。

### 声音录制和语音识别

在 PTT 按钮的帮助下，我们可以录制声音。为此，我将使用 Python 的`soundcard`库。我将使用 0.5 秒的块来录制音频；这种精度对我们的任务来说已经足够了：

```py
import soundcard as sc

class SoundRecorder:
    """ Sound recorder class """
    SAMPLE_RATE = 16000
    BUF_LEN_SEC = 60
    CHUNK_SIZE_SEC = 0.5
    CHUNK_SIZE = int(SAMPLE_RATE*CHUNK_SIZE_SEC)

    def __init__(self):
        self.data_buf: np.array = None
        self.chunks_num = 0

    def get_microphone(self):
        """ Get adefault microphone """
        mic = sc.default_microphone()
        logging.debug(f"Recording device: {mic}")
        return mic.recorder(samplerate=SoundRecorder.SAMPLE_RATE)

    def record_chunk(self, mic: Any) -> np.array:
        """ Record a new chunk of data """
        return mic.record(numframes=SoundRecorder.CHUNK_SIZE)

    def start_recording(self, chunk_data: np.array):
        """ Start recording a new phrase """
        self.chunks_num = 0
        self.data_buf = np.zeros(SoundRecorder.SAMPLE_RATE * SoundRecorder.BUF_LEN_SEC, dtype=np.float32)
        self._add_to_buffer(chunk_data)

    def continue_recording(self, chunk_data: np.array):
        """ Continue recording a phrase """
        self.chunks_num += 1
        self._add_to_buffer(chunk_data)

    def get_audio_buffer(self) -> Optional[np.array]:
        """ Get audio buffer """
        if self.chunks_num > 0:
            logging.debug(f"Audio length: {self.chunks_num*SoundRecorder.CHUNK_SIZE_SEC}s")
            return self.data_buf[:self.chunks_num*SoundRecorder.CHUNK_SIZE]
        return None

    def _add_to_buffer(self, chunk_data: np.array):
        """ Add new data to the buffer """
        ind_start = self.chunks_num*SoundRecorder.CHUNK_SIZE
        ind_end = (self.chunks_num + 1)*SoundRecorder.CHUNK_SIZE
        self.data_buf[ind_start:ind_end] = chunk_data.reshape(-1)
```

使用 PTT 按钮和录音机，我们可以实现“智能助手”管道的第一部分：

```py
ptt = GPIOButton(pin_number=button_pin)

recorder = SoundRecorder()
with recorder.get_microphone() as mic:
    while True:
        new_chunk = recorder.record_chunk(mic)
        ptt.update_state()

        if ptt.is_button_pressed():
            # Recording started
            recorder.start_recording(new_chunk)
        elif ptt.is_button_hold():
            recorder.continue_recording(new_chunk)
        elif ptt.is_button_released():
            buffer = recorder.get_audio_buffer()
            if buffer is not None:
                # Recording is finished
                # ...

            # Ready for a new phrase
            ptt.reset_state()
```

完整的代码在文章末尾展示，但这一部分已经足够让人理解。在这里，我们有一个无限的“main”循环。麦克风始终处于活跃状态，但只有在按下按钮时才开始录音。当 PTT 按钮释放时，音频缓冲区可以用于语音识别。

**自动语音识别（ASR）**在我的上一篇文章中已经描述过：

> [**一个周末的 AI 项目：在树莓派上运行语音识别和 LLaMA-2 GPT**](https://towardsdatascience.com/a-weekend-ai-project-running-speech-recognition-and-a-llama-2-gpt-on-a-raspberry-pi-5298d6edf812)

为了使文本更短，我将不再重复代码；读者可以自行查看之前的部分。

### 显示屏

在这个项目中，我使用了一个小型 1.4 英寸 128×64 OLED 显示屏，可以在亚马逊上以$3-5 美元的价格购买。代码已经在之前的文章中展示过。我只做了一些小的重构，并将所有方法放入`OLEDDisplay`类中：

```py
class OLEDDisplay:
    """ Display info on the I2C OLED screen """
    def __init__(self):
        self.pixels_size = (128, 64)
        ...
        self.app_logo = Image.open("bunny.png").convert('1')
        if adafruit_ssd1306 is not None and i2c is not None:
            self.oled = adafruit_ssd1306.SSD1306_I2C(self.pixels_size[0],
                                                     self.pixels_size[1],
                                                     i2c)
        else:
            self.oled = None        

    def add_line(self, text: str):
        """ Add new line with scrolling """

    def add_tokens(self, text: str):
        """ Add new tokens with or without extra line break """

    def draw_record_screen(self, text: str):
        """ Draw logo and text """
        logging.debug(f"Draw_record_screen: 33[0;31m{text}33[0m")
        if self.oled is None:
            return

        image = Image.new("1", self.pixels_size)
        img_pos = (self.pixels_size[0] - self.image_logo.size[0])//2
        image.paste(self.image_logo, (img_pos, 0))
        draw = ImageDraw.Draw(image)
        text_size = self._get_text_size(text)
        txt_pos = (self.pixels_size[0]//2 - text_size[0]//2,
                   self.pixels_size[1] - text_size[1])
        draw.text(txt_pos, text, font=self.font, fill=255, align="center")

        self._draw_image(image)

    def _get_text_size(self, text):
        """ Get size of the text """
        _, descent = self.font.getmetrics()
        text_width = self.font.getmask(text).getbbox()[2]
        text_height = self.font.getmask(text).getbbox()[3] + descent
        return (text_width, text_height)

    def _draw_image(self, image: Image):
        """ Draw image on display """
```

我还添加了一个`draw_record_screen`方法，它显示“兔子”标志和文本，指示 PTT 按钮是否被按下。文本对于其他状态信息也很有用。连接到树莓派的显示屏看起来像这样：

![OLED 显示屏和 PTT，图片由作者提供](img/a3b33a1faefac4110bf79ad3c1c71d77.png)

OLED 显示屏和 PTT，图片由作者提供

闪烁是视频录制中的伪影；它对人类眼睛是不可见的。而且我不是视觉艺术家；对于我的绘画技巧表示歉意 😉

如前文所述，这段代码可以在没有树莓派的情况下在普通 PC 上测试。在这种情况下，`oled`变量为 None，并且只使用标准的`logging.debug`输出。

### 大型动作模型

现在我们正在接近有趣的部分——让我们来玩玩 LLMs。我们人工智能助手的逻辑将会很简单：

+   我们从麦克风获取这个短语。

+   我们使用一个小型语言模型来解析这个短语，该模型在设备上本地运行。

+   如果短语对应特定的动作，助手将执行该动作（例如，它可以通过向智能 LED 灯发送命令来打开灯光）。只有当动作未知时，助手才会请求一个“大”模型来帮助。

在设备上本地运行模型是至关重要的，原因很简单：云 API 不是免费的。例如，在撰写本文时，原始 Rabbit R1 的价格是$199，正如他们在网站上承诺的那样，“无需订阅。”为了使其可行，尽可能地在本地运行尽可能多的操作是很重要的。对于我们的人工智能助手，我们将采用相同的方法。

作为玩具示例，让我们假设我们只有一个动作，我们的人工智能助手只能开关灯光。一个可能的 LLM 提示来检测这个动作可能看起来像这样：

```py
You are the user assistant.
If the user wants to switch on the light, write only LIGHT ON.
If the user wants to switch off the light, write only LIGHT OFF.
In any other case write only I DON'T KNOW.
Example.
User: Switch on the light. Assistant: LIGHT ON. 
User: Switch off the light. Assistant: LIGHT OFF.
User: Open the door. Assistant: I DON'T KNOW.
Now read the following user text. Write only a short answer.
USER: {question}
ASSISTANT:
```

在实际使用案例中，可能会有很多操作，一个小型的 RAG 数据库将得到最适合用户请求的提示，但对我们来说，这已经足够好了。

要在树莓派上使用语言模型，让我们创建`LLM`类。我还创建了`LLMAction`类，包含我们 3 个可能的动作：

```py
from langchain.callbacks.streaming_stdout import StreamingStdOutCallbackHandler
from langchain.prompts import PromptTemplate
from langchain.schema.output_parser import StrOutputParser
from langchain_community.llms import LlamaCpp

class LLMAction:
    """ Available actions """
    UNKNOWN = 0
    LIGHTS_ON = 1
    LIGHTS_OFF = 2

    @staticmethod
    def get_action(response: str) -> int:
        """ Get action from the text response """

        actions = [(LLMAction.LIGHTS_ON, "LIGHT ON"),
                   (LLMAction.LIGHTS_OFF, "LIGHT OFF")]
        for action, action_text in actions:
            if action_text.lower() in response.lower():
                return action
        return LLMAction.UNKNOWN

class LLM:
    """ LLM interaction """
    def __init__(self):
        self.model_file = "..."
        self.llm = LlamaCpp(
            model_path=self.model_file,
            temperature=0.1,
            max_tokens=8,
            n_gpu_layers=0,
            n_batch=256,
            callback_manager=CallbackManager([StreamingStdOutCallbackHandler()]),
            verbose=True,
        )

    def get_action_code(self, question: str) -> int:
        """ Ask LLM a question and return the action code """
        res_str = self._inference(question)
        return LLMAction.get_action(res_str)

    def _inference(self, question: str) -> str:
        """ Ask LLM a question """
        template = self._get_prompt_template()
        prompt = PromptTemplate(template=template, input_variables=["question"])
        chain = prompt | self.llm | StrOutputParser()
        resp = chain.invoke({"question": question}, config={}).strip()
        return resp

    def _get_prompt_template(self) -> str:
        """ Get prompt for different models """
        if "tinyllama" in self.model_file:
            return """<|system|>
                You are the user assistant. If the user wants to switch on the light, write only LIGHT ON. 
                If the user wants to switch off the light, write only LIGHT OFF. In any other case write only I DON'T KNOW.
                Example.
                User: Switch on the light. Assistant: "LIGHT ON". 
                User: Switch off the light. Assistant: "LIGHT OFF".
                User: Open the door. Assistant: "I DON'T KNOW".
                Now answer this user question. Please write only LIGHT ON, LIGHT OFF or I DON'T KNOW.
                </s>
                <|user|>
                {question}</s>
                <|assistant|>"""
        ...
```

这里，我使用 `[LlamaCpp](https://python.langchain.com/docs/integrations/llms/llamacpp)` 加载了一个语言模型，并创建了`_inference`方法来获取响应。重要的是要提到，不同的模型有不同的提示语法，所以根据模型名称，我选择不同的提示。LlamaCpp 库非常适合我们的任务，因为它是用纯 C/C++编写的，并且可以在没有 CUDA GPU（树莓派没有）的情况下工作。

我们可以使用哪个模型？答案并不简单，因为树莓派的计算资源相当有限。没有 GPU，CPU 推理速度也慢。实际上，当在树莓派上运行模型时，我们被限制在 1–2B 的模型；否则，推理会花费太多时间。“小型大型语言模型”听起来像是一个悖论，但在这个案例中，选择相当有限。在 HuggingFace 上，我找到了 3 个大约适合树莓派的模型：[1B Tiny Vicuna](https://huggingface.co/afrideva/Tiny-Vicuna-1B-GGUF)，[1.1B Tiny Llama](https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF)，和[2.7B Phi-2](https://huggingface.co/TheBloke/phi-2-GGUF)。

为了找到最佳的小型模型，让我们做一个**小型基准测试**。为了测试我们的 3 个动作，我创建了 12 个短语，每种类型 4 个：

```py
qa_pairs = [("Switch on the light", LLMAction.LIGHTS_ON),
            ("Switch on the light please", LLMAction.LIGHTS_ON),
            ("Turn on the light", LLMAction.LIGHTS_ON),
            ("Turn on the light please", LLMAction.LIGHTS_ON),
            ("Switch off the light", LLMAction.LIGHTS_OFF),
            ("Switch off the light please", LLMAction.LIGHTS_OFF),
            ("Turn off the light", LLMAction.LIGHTS_OFF),
            ("Turn off the light please", LLMAction.LIGHTS_OFF),
            ("Buy me the ticket", LLMAction.UNKNOWN),
            ("Where is the nearest library?", LLMAction.UNKNOWN),
            ("What is the weather today?", LLMAction.UNKNOWN),
            ("Give me a receipt of an apple pie", LLMAction.UNKNOWN)]
```

在运行代码之前，我们需要使用`huggingface-cli`工具下载模型：

```py
huggingface-cli download afrideva/Tiny-Vicuna-1B-GGUF tiny-vicuna-1b.q4_k_m.gguf --local-dir . --local-dir-use-symlinks False
huggingface-cli download TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf --local-dir . --local-dir-use-symlinks False
huggingface-cli download TheBloke/phi-2-GGUF phi-2.Q4_K_M.gguf --local-dir . --local-dir-use-symlinks False
huggingface-cli download TheBloke/Llama-2-7b-Chat-GGUF llama-2-7b-chat.Q4_K_M.gguf --local-dir . --local-dir-use-symlinks False
```

这里，我也下载了 7B Llama-2 模型作为“参考”来查看它是否表现更好。

树莓派 4 上的**测试结果**如下：

```py
Tiny Vicuna 1B: accuracy: 66%, avg.time per response: 4.2s
Tiny Llama 1.1B: accuracy: 0%, avg.time per response: 4.9s
Phi-2 2.7B: accuracy: 75%, avg.time per response: 24.6s
Llama-2 7B: accuracy: 83%, avg.time per response: 19.3s
```

结果很有趣。首先，我对 Tiny Llama 模型的 0%准确率感到惊讶。结果是它仍然可以提供答案，但只是不准确。例如，Tiny Llama 可以用“用户：开灯”来回应“Turn on the light”，这“有点”正确，关键短语可以很容易地找到。其次，有趣的是看到 7B Llama-2 比 2.7B Phi-2 运行得更快。第三，对模型来说，“最难”的是最后一组问题；几乎所有尝试的模型都试图自己给出答案，而不是写“我不知道。”。而且有趣的是，不仅是一个“小型”模型，谷歌 Bard 也犯了同样的错误：

![谷歌 Bard 结果，图片由作者提供](img/1d30b1010fc6a5498cfa81d584a67986.png)

谷歌 Bard 结果，图片由作者提供

无论如何，我们可以在树莓派上使用 1–2B 的模型，但有两个挑战。首先，正如我们所见，树莓派 4 的速度不够快。模型是可行的，但推理需要 4 秒，这有点慢。树莓派 5 应该快近 2 倍，但即使是 2 秒也是一个显著的延迟。其次，小型 LLM 通常不够准确。对我们原型来说这不是问题，但对于生产设备，需要微调。

在获得测试结果后，思考 Rabbit R1 开发者如何实现他们的 LLM 也是很有趣的。在 R1 的描述中，我看到了“500 毫秒”的响应时间。正如我们从结果中看到的那样，这个时间限制确实具有挑战性。当然，我不知道真正的答案，尽管我可以做出一些有根据的猜测。

+   他们创建了自己的小型 0.1–0.5B 语言模型，仅关注用户操作，并在合成数据集上对其进行训练。

+   他们使用单独的芯片来加速处理。像“Intel Neural Compute Stick”这样的设备已经为人所知多年，也许有现代协处理器能够运行 LLM 计算（这种方法并不新鲜；我们这代人还可以回忆起 Intel 8087 数学协处理器；）。

+   他们不仅使用了 LLM。文本解析也可以使用“经典”Python 工具，如正则表达式、编码规则等；结合所有方法可能是有益的。

最后但同样重要的是，根据规格，Rabbit R1 配备了一款相当不错的 MediaTek MT6765 八核处理器，在某些测试中比我的 Raspberry Pi 4 快得多（4–8 倍）。所以，也许 1B 模型在这个 CPU 上也足够快。

### 云模型

如前所述，如果本地模型不知道答案，它将返回“我不知道”的响应，在这种情况下，我们将问题转发给它的“大哥”。让我们这么做吧！

在 Raspberry Pi 上使用云模型很简单。我将创建一个 `OpenAILLM` 类，正如其名称所暗示的，它使用 OpenAI API：

```py
from langchain_openai import OpenAI

OPENAI_BASE_URL = "..."
OPENAI_API_KEY = "KEY_HERE"

class OpenAILLM:
    """ OpenAI API Handler """
    def __init__(self):
        self.llm = OpenAI(openai_api_key=OPENAI_API_KEY,
                          base_url=OPENAI_BASE_URL)
        self.template = """You are a helpful assistant.
                           Make a short answer to the question.
                           Question: {question}
                           Answer:"""

    def inference(self, question: str, callback: Callable):
        """ Ask OpenAI model a question """
        prompt = PromptTemplate(template=self.template,
                                input_variables=["question"])

        chain = prompt | self.llm | StrOutputParser()
        for token in chain.stream({"question": question}):
            callback(token)
```

在这里，我使用流模式和一个 `callback` 处理器来更新 OLED 显示，因此答案将逐个字符立即出现。

读者可以在代码中看到 `OPENAI_API_KEY` 变量。如果我们没有 OpenAI 订阅，我们能做什么呢？嗯，LlamaCPP 是一个很好的库，它也提供了一种[解决方案](https://llama-cpp-python.readthedocs.io/en/latest/server/)。它可以通过本地实例**模仿 OpenAI** **API**，我们可以在另一台 PC 上运行。例如，我可以通过以下命令在我的台式机上运行一个 7B Llama-2 模型：

```py
python3 -m llama_cpp.server --model llama-2-7b-chat.Q4_K_M.gguf --n_ctx 16192 --host 0.0.0.0 --port 8000
```

之后，我只需要在代码中将 `OPENAI_BASE_URL` 调整为类似“[`192.168.1.10:8000/v1`](http://192.168.1.10:8000/v1)”的内容。有趣的是，OpenAI 库仍然需要一个密钥（有一个内部检查，密钥不能为空），但通用的数字“42”已经足够好了 😉

顺便说一句，在我们的原型中，我们首先使用本地模型以降低云成本，但那些拥有 OpenAI 密钥且不关心价格的读者也可以使用 API 调用来解析本地操作。这不会免费，但会更快更准确。在这种情况下，可以将 `LLM` 类稍作修改，以便向 OpenAI 发送操作提示，而不是使用 LlamaCPP 模型。

### 结果

最后，是时候将所有部分组合在一起了！最终的代码看起来是这样的：

```py
if __name__ == "__main__":    
    display = OLEDDisplay()
    display.add_line("Init automatic speech recogntion...")    
    asr = ASR()

    display.add_line("Init GPT model...")
    llm = LLM()

    ptt = GPIOButton(pin_number=button_pin)
    if gpio is None:
        ptt = VirtualButton(delay_sec=5)

    def on_recording_finished(audio_buffer: np.array):
        """ Recording is finished, process the audio data """
        question = asr.transcribe(audio_buffer)
        display.add_line(f"> {question}n")

        # Process
        action = llm.get_action_code(question)
        if action != LLMAction.UNKNOWN:
            process_action(action)
        else:
            process_unknown(question)

        display.add_line("nReturn back in 5s...n")
        time.sleep(5)

    def process_action(action: int):
        """ Process dummy action """
        ...

    def process_unknown(question: str):
        """ Ask OpenAI the question """
        display.add_line("n")
        # Stream an answer
        openai_llm = OpenAILLM()
        openai_llm.inference(question=question,
                             callback=display.add_tokens)

      # Main loop
      recorder = SoundRecorder()
      with recorder.get_microphone() as mic:
          ptt.reset_state()
          display.draw_record_screen("PTT READY")
          while True:
              new_chunk = recorder.record_chunk(mic)
              ptt.update_state()

              if ptt.is_button_pressed():
                  display.draw_record_screen("PTT ON")
                  recorder.start_recording(new_chunk)
              elif ptt.is_button_hold():
                  recorder.continue_recording(new_chunk)
              elif ptt.is_button_released():
                  display.draw_record_screen("PLEASE WAIT...")
                  buffer = recorder.get_audio_buffer()
                  on_recording_finished(buffer)

                  # Ready again
                  ptt.reset_state()
                  display.draw_record_screen("PTT READY")
```

实际上，它的工作方式是这样的。

执行本地操作：

![作者图片](img/80c2f27dc885195dee9a9c2fc4791123.png)

作者图片

在这里，我使用了一个虚拟动作；连接到智能灯或使用树莓派的继电器屏蔽将远远超出本文的范围。

从远程 LLM 获取答案：

![图片由作者提供](img/045544442201636533109481ba0b6f69.png)

图片由作者提供

在这里，我使用了一个在我桌面运行的 LLaMA-2 模型作为 OpenAI 的替代品。我们还可以看到，与在树莓派上本地运行的模型相比，响应速度要快得多。

### 结论

在这个“周末”项目中，我们基于树莓派制作了一个智能助手，它可以执行不同的功能：

+   它允许我们使用按铃说话按钮和语音识别。

+   它可以运行一个能够检测不同用户动作的本地语言模型。

+   如果用户请求的内容未知于本地 LLM，它可以“请求”一个更强大的远程模型。在我们的案例中，可以使用 OpenAI API 或兼容的本地服务器。

如我们所见，制作这样一个项目面临着许多挑战。大型语言模型需要大量的计算能力，这对便携式设备来说是一个挑战。获得良好的结果不仅需要一个微调好的模型，还需要足够强大的硬件来快速运行该模型（如果助手在 20 秒延迟后收到响应，没有人会对“智能助手”的响应感兴趣）。云 API 速度快，但不是免费的，找到硬件成本、计算速度、销售价格和云成本之间的平衡可能很棘手。

如果你喜欢这个故事，请随意[订阅](https://medium.com/@dmitryelj/membership)Medium，你将在我新文章发布时收到通知，以及访问来自其他作者成千上万故事的完整权限。你也可以通过[LinkedIn](https://www.linkedin.com/in/dmitrii-eliuseev/)与我联系。如果你想要获取这个和其他帖子的完整源代码，请随意访问我的[Patreon 页面](https://www.patreon.com/deliuseev)。

对使用语言模型和自然语言处理感兴趣的人也可以阅读其他文章：

+   [《周末 AI 项目（第一部分）：在树莓派上运行语音识别和 LLaMA-2 GPT》](https://towardsdatascience.com/a-weekend-ai-project-running-speech-recognition-and-a-llama-2-gpt-on-a-raspberry-pi-5298d6edf812)

+   [《人人可用的 LLM：在 Google Colab 中运行 LangChain 和 MistralAI 7B 模型》](https://towardsdatascience.com/llms-for-everyone-running-langchain-and-a-mistralai-7b-model-in-google-colab-246ca94d7c4d)

+   [《人人可用的 LLM：在 Google Colab 中运行 LLaMA-13B 模型和 LangChain》](https://towardsdatascience.com/llms-for-everyone-running-the-llama-13b-model-and-langchain-in-google-colab-68d88021cf0b)

+   [《人人可用的 LLM：在 Google Colab 中运行 HuggingFace 文本生成推理》](https://towardsdatascience.com/llms-for-everyone-running-the-huggingface-text-generation-inference-in-google-colab-5adb3218a137)

+   [自然语言处理入门](https://towardsdatascience.com/natural-language-processing-for-absolute-beginners-a195549a3164)

+   [16 位、8 位和 4 位浮点格式 – 它是如何工作的？](https://towardsdatascience.com/16-8-and-4-bit-floating-point-formats-how-does-it-work-d157a31ef2ef)

感谢阅读。
