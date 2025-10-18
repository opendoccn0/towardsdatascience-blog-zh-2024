# 使用 CrewAI 代理编程 Arduino

> 原文：[`towardsdatascience.com/programming-an-arduino-with-crewai-agents-3ac5ad200fdf`](https://towardsdatascience.com/programming-an-arduino-with-crewai-agents-3ac5ad200fdf)
> 
> 你可以在这个[GitHub 仓库](https://github.com/neural-maze/crewai_llama3_arduino)中找到这个教程的代码。

虽然我不认为自己是 Arduino 编程的专家，但我真的很喜欢在业余时间搭建电子项目。所以有一天，一个想法突然闪现：**我对 AI 和 Arduino 都有一些了解，那么把它们结合起来怎么样呢？**

在过去几周对**[CrewAI](https://www.crewai.com/) [1]** 进行实验后，我想出了以下实验：**将 CrewAI 与 Arduino 连接起来**。此外，我认为使用一些本地 LLM（如**[Ollama](https://ollama.com/) [2]**提供的）也会很有趣。

但是，在我们开始编写代码之前，你可能对 Arduino 不太熟悉。所以，让我们从基础知识开始。

* * *

## 什么是 Arduino？

![来源：由 Spencer 在 Unsplash 上的图片](img/01d9f8e857ddad0f52cfb05f2b0f8117.png)

来源：由[Spencer](https://unsplash.com/es/@spen)在[Unsplash](https://unsplash.com/es)上的图片

**[Arduino](https://www.arduino.cc/en/about) [3]** 是一个小型可编程计算机，允许你构建自己的电子项目，从基本的闪烁 LED 电路到能够移动的高级机器人。

简单来说，当使用 Arduino 平台时，你需要了解有两个主要的“部分”需要处理。

### 1. 板子

![来源：由 manseok_Kim 在 Pixabay 上的图片](img/bd57eed19c85555c5595fa90c3db75e9.png)

来源：由[manseok_Kim](https://pixabay.com/users/manseok_kim-1005494/)在[Pixabay](https://pixabay.com/es/)上的图片

Arduino 板是**物理硬件**，它承载着微控制器芯片，这是主要组件。这个芯片**运行**你通过代码提供的指令。

### 2. 编程

![来源：由 Uday Awal 在 Unsplash 上的图片](img/bbae29ba8bedac0a9941f02796ad2fe3.png)

来源：由[Spencer](https://unsplash.com/es/@spen)在[Unsplash](https://unsplash.com/es)上的图片

你使用 Arduino 编程语言（基于 C/C++）编写代码，称为**草图**。这些草图指导 Arduino 执行什么操作，比如**打开灯光**、**读取传感器数据**或**控制伺服电机**。

例如，这是点亮 LED 一秒钟，然后关闭一秒钟，重复进行的代码草图。

```py
void setup() {
  pinMode(11, OUTPUT);
}

void loop() {
  digitalWrite(11, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(11, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
} 
```

我不会深入探讨草图编程的细节，因为这超出了本教程的范围，但如果你对这个迷人的世界感兴趣，我建议你浏览一下**[Arduino 教程](https://www.arduino.cc/en/Tutorial/HomePage) [4]**。

* * *

## 构建简单的电路

![一个使三个 LED 闪烁的电路（来源：作者）](img/24b1a6454dd4a5cf964cdb275991d754.png)

使三个 LED 闪烁的电路（来源：作者图片）

为了探索 LLMs 和 Arduino 之间的联系，我选择了一个简单的项目：**制作三个 LED 循环闪烁**。你可以在上面的图片中看到电路设置。

现在电路已经设置好，下一步的逻辑步骤就是手动编写一个草图来控制 LED。然而，**这正是我们想要使用 LLMs 自动化的**！

因此，我们不会自己编写代码，而是让 CrewAI 代理来处理编程。同样，我们不会手动编译和上传代码到 Arduino，而是让另一个 CrewAI 代理来处理这个过程。

## 实现代理团队

![展示两个代理的图表（来源：作者图片）](img/d524682d8cc9ecff5cbb422695a19b2c.png)

展示两个代理的图表（来源：作者图片）

让我们关注上面的图表，它概述了我们即将构建的 CrewAI 应用程序。

如你所见，设置很简单，包括**[两个代理](https://docs.crewai.com/core-concepts/Agents/) [5]**：**草图程序代理**和**Arduino 上传代理**。第一个代理将接收电路及其预期行为的描述，然后生成一个草图文件——它有一个`.ino`扩展名。第二个代理将编译生成的草图并将代码上传到 Arduino。

让我们详细检查每个代理。

### 草图程序代理

在本文前面，我提到我们将使用本地 LLMs。为此，我们将使用 Ollama。

> 如果你不太熟悉 Ollama，[马修·贝尔曼有一个关于它的非常好的视频](https://www.youtube.com/watch?v=rIRkxZSn-A8&t=33s&ab_channel=MatthewBerman) [6]。

要将 Ollama 与 CrewAI 集成，只需在定义代理之前添加以下几行。

```py
from langchain_openai import ChatOpenAI

llama3 = ChatOpenAI(
    model="llama3",
    base_url="http://localhost:11434/v1"
)
```

注意，我正在使用**[Llama 3](https://ai.meta.com/blog/meta-llama-3/) [7]**模型。如果你想做同样的事情，确保它在 Ollama 中已下载。如果没有，你可以通过运行以下简单命令来下载它。

```py
ollama pull llama3
```

现在，是时候向你展示代理实现了。

```py
sketch_programmer_agent = Agent(
    role="Sketch Programmer",
    goal=dedent(
        """Write a Sketch script for Arduino that 
        lights a red led in digital pin 11, 
        a blue led in digital pin 10 and a green 
        led in digital pin 9 with a time
        between the three of 1 second."""),
    backstory=dedent(
        """
        You are an experienced Sketch programmer 
        who really enjoys programming Arduinos
        """
    ),
    verbose=True,
    allow_delegation=False,
    llm=llama3,
)
```

代理的目标包括我们已实现的电路信息以及其预期行为。此外，你还会注意到代理正在使用`llama3`作为 LLM。

分配给这个代理的任务如下。[任务](https://docs.crewai.com/core-concepts/Tasks/) [8]。

```py
sketch_programming_task = Task(
    description=dedent(
        "Write a Sketch script that can be immediately 
        uploaded to an Arduino. Just the Arduino code, 
        nothing else."),
    expected_output=dedent(
        "A plain Sketch script that can be copy and pasted
         directly into the Arduino CLI"),
    agent=sketch_programmer_agent,
    output_file="./tmp/tmp.ino",
)
```

注意`output_file`属性。这是至关重要的，因为**草图程序代理**会将生成的代码保存到`./tmp/tmp.ino`文件中。

### Arduino 上传代理

现在之前的代理已经生成了草图文件，**Arduino 上传代理**需要编译它并将其上传到 Arduino。我们如何实现这一点？

**解决方案是使用自定义工具**。

> 你可以按照**[这个 CrewAI 文档](https://docs.crewai.com/how-to/Create-Custom-Tools/) [9]**学习如何实现自己的自定义工具。

```py
import re
import subprocess

from crewai_tools import BaseTool

class CompileAndUploadToArduinoTool(BaseTool):
    name: str = "CompileAndUploadToArduinoTool"
    description: str = """Compiles and Uploads an Arduino Sketch script 
                          to an Arduino"""
    ino_file_dir: str = "The directory that contains the ino file"
    board_fqbn: str = "The board type, e.g. 'arduino:avr:uno'"
    port: str = "The port where the Arduino is connected"

    def __init__(self, ino_file_dir: str, board_fqbn: str, port: str, **kwargs):
        super().__init__(**kwargs)
        self.ino_file_dir = ino_file_dir
        self.board_fqbn = board_fqbn
        self.port = port

    def _fix_ino_file(self):
        """
        This is a helper method for fixing the output .ino file 
        when Llama3 adds some unintended text  that invalidates
        the compilation.
        """
        with open(f"{self.ino_file_dir}/tmp.ino", "r") as f:
            content = f.read()

        pattern = r'```.*?n(.*?)```py'
        match = re.search(pattern, content, re.DOTALL).group(1).strip()

        with open(f"{self.ino_file_dir}/tmp.ino", "w") as f:
            f.write(match)

    def _run(self):
        self._fix_ino_file()

        try:
            subprocess.check_call([
                "arduino-cli", "compile", "--fqbn", 
                self.board_fqbn, self.ino_file_dir
            ])
            subprocess.check_call([
                "arduino-cli", "upload", "--port", 
                self.port, "--fqbn", self.board_fqbn, self.ino_file_dir
            ])
        except subprocess.CalledProcessError:
            return "Compilation failed"

        return "Code successfully uploaded to the board"
```

此工具期望有三个参数：

+   `ino_file_dir`: 包含草图目录。记住我们使用的是 **tmp** 目录。

+   `board_fqbn`: 板型。我使用的是 Arduino UNO，因此我的板型是 **arduino:avr:uno**，但你的情况可能不同。

+   `port`: Arduino 连接的端口。我的连接到端口 **/dev/cu.usbmodem1201**。

当代理使用工具（通过访问 `_run` 方法）时，它将编译代码，然后将其上传到 Arduino。您可以在下面的代理实现中查看 – 在这种情况下，我使用了 GPT-4，因为它在使用工具时表现更好：

```py
tool = CompileAndUploadToArduinoTool(
    ino_file_dir="./tmp",
    board_fqbn="arduino:avr:uno",
    port="/dev/cu.usbmodem1201"
)

arduino_uploader_agent = Agent(
    role="Arduino Uploader Agent",
    goal="""Your goal is to compile and upload the 
            received arduino script using a tool""",
    backstory=dedent(
        """
        You are a hardware geek.
        """
    ),
    verbose=True,
    allow_delegation=False,
    tools=[tool]
)
```

这就是分配给代理的任务。

```py
arduino_uploading_task = Task(
    description=dedent(
        "Compile and Upload the the Sketch script into the Arduino"),
    expected_output=dedent(
        """Just compile the code and upload it into the Arduino"""),
    agent=arduino_uploader_agent,
)
```

* * *

## 结果

花了一些时间，但我们现在已经组装了构建我们的 CrewAI 应用程序所需的所有组件。是时候组建团队了。

```py
from crewai import Crew
from dotenv import load_dotenv

from agents import sketch_programmer_agent, arduino_uploader_agent
from tasks import sketch_programming_task, arduino_uploading_task

load_dotenv()

crew = Crew(
            agents=[sketch_programmer_agent, arduino_uploader_agent],
            tasks=[sketch_programming_task, arduino_uploading_task],
        )

result = crew.kickoff()

print(result)
```

如果您想看到代理的实际操作，您可以在以下视频中查看我的实验。它还包含了对本文中涵盖的所有内容的逐步解释，所以如果您觉得它有帮助，不妨试试！

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2F2VpRcF7pqug%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D2VpRcF7pqug&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2F2VpRcF7pqug%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2F2VpRcF7pqug%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D2VpRcF7pqug&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2F2VpRcF7pqug%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## 参考文献

[1] [CrewAI 主页](https://www.crewai.com/)

[2] [Ollama 主页](https://ollama.com/)

[3] [关于 Arduino](https://www.arduino.cc/en/about), Arduino 文档

[4] [Arduino 教程](https://docs.arduino.cc/tutorials/), Arduino 文档

[5] [核心概念：代理](https://docs.crewai.com/core-concepts/Agents/), CrewAI 文档

[6] [使用 Ollama 构建一个完全本地的 "ChatGPT 克隆"](https://www.youtube.com/watch?v=rIRkxZSn-A8&t=33s&ab_channel=MatthewBerman), Matthew Berman

[7] [介绍 Meta Llama 3：迄今为止最强大的公开可用的 LLM](https://ai.meta.com/blog/meta-llama-3/), Meta 博客

[8] [核心概念：任务](https://docs.crewai.com/core-concepts/Tasks/), CrewAI 文档

[9] [创建自定义工具](https://docs.crewai.com/how-to/Create-Custom-Tools/), CrewAI 文档

* * *

**喜欢这篇文章吗？如果您想保持联系并阅读类似的内容，您可以在以下位置找到我** 👇👇👇

💼 **[LinkedIn](https://www.linkedin.com/in/moteropedrido/)**

🐦 **Twitter**

👨‍💻 **[Github](https://github.com/MichaelisTrofficus)**

📺 **[YouTube](https://www.youtube.com/@TheNeuralMaze)**
