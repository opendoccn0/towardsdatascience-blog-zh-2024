# 一个周末 AI 项目：在 Android 手机上运行 LLaMA 和 Gemma AI 模型

> 原文：[`towardsdatascience.com/a-weekend-ai-project-running-llama-and-gemma-ai-models-on-the-android-phone-47a261d257a7`](https://towardsdatascience.com/a-weekend-ai-project-running-llama-and-gemma-ai-models-on-the-android-phone-47a261d257a7)

现在，“移动 AI”是一个快速发展的趋势。智能手机变得更加强大，大型模型变得更加高效。一些客户可能希望等待手机制造商添加新功能，但我们可以自己使用最新的 AI 模型吗？确实可以，而且结果很有趣。在这篇文章中，我将展示如何在 Android 手机上运行 LLaMA 和 Gemma 大型语言模型，我们将看到它是如何工作的。像往常一样，在我所有的测试中，所有模型都将本地运行，不需要云 API 或支付。

让我们开始吧！

### Termux

我们测试的第一个组件是[Termux](https://wiki.termux.com/wiki/Main_Page)，这是一个作为 Android 应用程序制作的完整 Linux 终端。它是免费的，并且不需要 root 权限；所有 Linux 组件都在 Termux 文件夹中独立运行。Termux 可以从[Google Play](https://play.google.com/store/apps/details?id=com.termux)下载，但在撰写本文时，那个版本相当旧，Termux 中的“pkg update”命令已经不再工作。一个更新的版本可以在[F-Droid](https://f-droid.org/en/packages/com.termux/)网站上以 APK 的形式获得；它运行良好，我没有遇到任何问题。

当 Termux 安装在手机上时，我们可以运行它并看到一个标准的 Linux 命令行界面：

![Termux 窗口，图片由作者提供](img/09ae4952d002656e06424a802a4ca5b0.png)

Termux 窗口，图片由作者提供

理论上，我们可以在手机上直接输入所有命令，但在小键盘上打字不方便。一个更好的方法是安装 SSH；这可以通过使用“pkg install”来完成：

```py
pkg update
pkg upgrade
pkg install openssh
```

之后，我们可以在 Termux 中通过运行`sshd`命令来启动 SSH 守护进程。我们还需要获取用户名并设置 SSH 密码：

```py
sshd
whoami
#> u0_a461
passwd
#> Enter new password
...
```

现在，我们可以使用任何 SSH 客户端连接到手机：

```py
ssh -p 8022 [[email protected]](/cdn-cgi/l/email-protection)
```

在这里，8022 是 Termux SSH 的默认端口，“u0_a461”是我们从“whoami”命令中获取的用户名，而“192.168.100.101”是手机在本地 Wi-Fi 网络中的 IP 地址。

连接完成后，我们就准备好测试不同的 LLM 了。下面展示的所有命令都应该在手机上通过 SSH 执行。

### Llama.CPP

我们将要测试的第一个项目是[Llama.CPP](https://github.com/ggerganov/llama.cpp)。我经常使用它，因为它非常适合在不同硬件上测试 LLM。Llama.CPP 几乎可以在任何地方工作——在 CPU、CUDA 或 Apple Silicon 上。原始的 Llama.CPP 是用 C++编写的，但我会使用一个 Python 库，它更容易使用。让我们安装所需的包和库：

```py
pkg install tur-repo libopenblas libandroid-execinfo ninja binutils
pkg install python3 python-numpy build-essential cmake clang git
pip3 install llama-cpp-python huggingface-hub
```

`huggingface-hub`包对于下载模型很有用。在我们的第一次测试中，我将使用**LLaMA 7B**模型：

```py
huggingface-cli download TheBloke/Llama-2-7B-Chat-GGUF llama-2-7b-chat.Q4_K_M.gguf --local-dir . --local-dir-use-symlinks False
```

现在我们已经准备好使用该模型了：

```py
from llama_cpp import Llama

llm = Llama(model_path="llama-2-7b-chat.Q4_K_M.gguf",
            n_gpu_layers=0,
            n_ctx=1024,
            echo=True)

question = input(">>> Enter your question: ")
template = f"""<s>[INST] <<SYS>>
You are an expert, please answer the question.
<</SYS>>
{question}[/INST]"""

stream = llm(template, stream=True, max_tokens=256, temperature=0.2)
for output in stream:
    print(output['choices'][0]['text'], end="")
```

在这里，`n_gpu_layers` 参数设置为 0，因为在 Termux 中我们没有 GPU 支持。哪种智能手机足够好以运行 7B 模型？在手机上运行代码之前，我检查了 Google Colab 中的结果，资源消耗相当适中：

![运行 LLaMA 7B 模型，作者截图](img/e3ed29cbab5c34ae2bdd26f74de45eac.png)

运行 LLaMA 7B 模型，作者截图

如我们所见，内存消耗相当小，理论上，这个模型几乎可以在带有 4-6 GB RAM 的几乎所有现代手机上运行。

但显然，下一个大问题是速度。老实说，我并没有期望在智能手机上的 7B 模型有任何良好的性能。但令人惊讶的是，它运行得足够好。这是一个未经编辑的视频，展示了实际的速度：

![LLaMA 7B 推理，作者图片](img/09d27d3b06aca19a18104039c326c1cc.png)

LLaMA 7B 推理，作者图片

Llama.CPP 内存效率高；它不会在 RAM 中加载整个模型。只要有足够的空闲存储空间，我们甚至可以运行 **一个 70B 模型**（其文件大小约为 40 GB！）。它可以在智能手机上运行，但相同答案的推理时间约为 15 分钟。当然，这没有实际需求，但结果仍然很有趣。令人惊讶的是，一个 70B 参数的模型可以在口袋设备上完全离线运行（仅作参考，GPT 3.5 模型有 175B 参数）。

现在，让我们测试另一种类型的模型。

### Gemma.CPP

在撰写本文时，Gemma 是最新的大型语言模型之一；它在 2024 年 2 月由 [Google 介绍](https://blog.google/technology/developers/gemma-open-models/)。这个模型有几个有趣的原因：

+   根据 Google 的说法，Gemma 模型在其大小上提供了最先进的性能。例如，在 MMLU（大规模多任务语言理解）基准测试中，Gemma 7B [优于](https://storage.googleapis.com/deepmind-media/gemma/gemma-report.pdf) LLaMA2 13B（64.3 比 54.8 分），而 Gemma 2B 模型与 LLaMA 7B 相比仅略差（42.3 比 45.3 分）。

+   与 7B 模型相比，2B 模型应该要快得多，这对于移动设备来说可能是至关重要的。

+   [Gemma 的许可](https://blog.google/technology/developers/gemma-open-models/)允许商业使用，[Gemma.CPP](https://github.com/google/gemma.cpp) 客户端（正如其名所示）是用 C++ 编写的。这使得移动开发者可以在 Android Studio 或 XCode 中将其作为库原生构建，并在智能手机应用程序中使用此模型。

那么，让我们看看它实际上是如何工作的！与 LLaMA 一样，我将使用 Termux 控制台。首先，我们需要下载并安装 Gemma.CPP：

```py
pkg install wget cmake git clang python3
wget https://github.com/google/gemma.cpp/archive/refs/tags/v0.1.0.tar.gz
tar -xvzf v0.1.0.tar.gz
cd gemma.cpp-0.1.0
cd build
cmake ..
make -j4 gemma
cd ../../
```

要获取对模型的访问权限，我们需要登录 Kaggle，转到[模型页面](https://www.kaggle.com/models/google/gemma/frameworks/gemmaCpp)，并接受许可协议。手动将模型文件复制到智能手机上也是可能的，但[Kagglehub](https://github.com/Kaggle/kagglehub) Python 库提供了一个更方便的方式来完成这项工作。

首先，我们需要安装包：

```py
pip3 install packaging kagglehub
```

现在，我们可以编写一个简单的程序来下载模型，并在智能手机上运行它：

```py
import os, kagglehub

os.environ["KAGGLE_USERNAME"] = "..."
os.environ["KAGGLE_KEY"] = "..."

model_path = kagglehub.model_download('google/gemma/gemmaCpp/2b-it-sfp')
print("Path:", model_path)
```

`KAGGLE_USERNAME`和`KAGGLE_KEY`参数可以从免费访问令牌中复制，该令牌可以在 Kaggle 设置中生成。

下载完成后，我们将获得路径，看起来像“*/data/data/com.termux/…/gemmaCpp/2b-it-sfp/2*”。现在，让我们编写一个 shell 脚本来运行推理：

```py
model_path=/data/data/com.termux/files/home/.cache/kagglehub/models/google/gemma/gemmaCpp/2b-it-sfp/2

./gemma.cpp-0.1.0/build/gemma --model 2b-it --tokenizer $model_path/tokenizer.spm --compressed_weights $model_path/2b-it-sfp.sbs
```

最后，我们准备好运行脚本。输出看起来像这样：

![Gemma 2B 推理，图片由作者提供](img/e6be96be2076db0026988cd5189c0b34.png)

Gemma 2B 推理，图片由作者提供

的确，它运行得足够快，结果看起来也很准确。7B 和 2B 模型的 RAM 消耗分别为 9.9GB 和 4.1GB。

### 结论

在这篇文章中，我们测试了 Llama.CPP 和 Gemma.CPP 开源项目，并能够在 Android 智能手机上运行 2B、7B 甚至 70B 参数模型。正如我们所看到的，在智能手机上运行现代 LLM 是可行的。在撰写本文时，即使是预算 199 美元的手机也拥有大约 8GB 的 RAM 和 256GB 的存储空间，因此 2GB 的模型几乎可以在每部现代手机上运行，而不仅仅是顶级手机。

为什么这很重要？大型语言模型可以轻松地在云端运行，但云基础设施需要花钱，客户将直接或间接地为云 API 生成的每个令牌付费。在本地运行模型可以降低成本，并允许开发者制作更便宜或甚至免费的应用程序。

从开发的角度来看，Llama.CPP 和 Gemma.CPP 项目都是用 C++编写的，没有外部依赖，并且可以与 Android 或 iOS 应用程序（在撰写本文时，我已经看到至少一个适用于 Android 的 APK 应用程序和 iOS 的 Testflight 服务中的应用程序）原生编译。Termux 控制台也是进行测试的有意思的工具；它允许开发者可以在智能手机和 Google Colab 上使用相同的 Python 代码，这对于快速原型设计来说可能很方便。

感谢阅读。如果您喜欢这个故事，请随意[订阅](https://medium.com/@dmitryelj/membership)Medium，您将在我发布新文章时收到通知，以及访问其他作者数千个故事的完整权限。您也可以通过[LinkedIn](https://www.linkedin.com/in/dmitrii-eliuseev/)与我建立联系。如果您想获取本文和其他帖子的完整源代码，请随意访问我的[Patreon 页面](https://www.patreon.com/deliuseev)。

对使用语言模型和自然语言处理感兴趣的人也可以阅读其他文章：

+   [GPT 模型：它是如何工作的？](https://towardsdatascience.com/gpt-model-how-does-it-work-74bbcc2e97d1)

+   [16 位、8 位和 4 位浮点格式 – 它是如何工作的？](https://towardsdatascience.com/16-8-and-4-bit-floating-point-formats-how-does-it-work-d157a31ef2ef)

+   [一个周末的 AI 项目（第一部分）：在树莓派上运行语音识别和 LLaMA-2 GPT](https://towardsdatascience.com/a-weekend-ai-project-running-speech-recognition-and-a-llama-2-gpt-on-a-raspberry-pi-5298d6edf812)

+   [一个周末的 AI 项目（第二部分）：在树莓派上使用语音识别、PTT 和大型动作模型](https://towardsdatascience.com/a-weekend-ai-project-using-speech-recognition-ptt-and-a-large-action-model-on-a-raspberry-pi-ac8d839d078a)

+   [一个周末的 AI 项目（第三部分）：为视力受损人士制作视觉助手](https://towardsdatascience.com/a-weekend-ai-project-making-a-visual-assistant-for-people-with-vision-impairments-df0b9f0b8c23)
