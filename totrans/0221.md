# 与 AI 一起庆祝：在树莓派上从 Mistral 和 LLaVA 获得的中国新年建议

> 原文：[`towardsdatascience.com/celebrate-with-ai-chinese-new-year-tips-from-mistral-and-llava-on-raspberry-pi-ffef598ecf30`](https://towardsdatascience.com/celebrate-with-ai-chinese-new-year-tips-from-mistral-and-llava-on-raspberry-pi-ffef598ecf30)

## 简介

欢迎来到这篇文章，在这里传统节日与尖端技术相遇。随着我们接近中国农历新年，这是享受节日时期并从我们的 AI 助手那里获得一些文化建议的完美时刻，无论是来自 Mistral AI 的大语言模型还是像 LLaVA 这样的多模态模型。

这篇文章的特色在于，我们将把提到的模型部署到低成本的小型边缘设备——树莓派上，使先进的 AI 技术即使在厨房里也能触手可及，就像许多其他家用电器一样。

随着我们步入龙年，利用普通设备上的小型 AI 模型享受节日气氛是一个激动人心的时刻。如果你之前从未使用过树莓派或生成式 AI，请不要担心；在这篇文章中，我将带你一步步完成这个项目，从零开始到精通。

让我们开始吧！

![由 Jeyakumaran Mayooresan 在 Unsplash 上的照片](img/28de9b60d6955d8c0f650661cd81b433.png)

照片由[Jeyakumaran Mayooresan](https://unsplash.com/@jaydraws2019?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)拍摄

## 硬件先决条件

如你所理解，这篇文章将需要一些基本的硬件。以下是你需要的东西：

1.  **树莓派 5-8 GB：**我单独购买了树莓派，花费了 129 欧元。或者，你也可以购买一个包含以下所有组件的入门套件。

1.  **微型存储卡：**SD 卡越大、速度越快越好。我选择了“SanDisk 128 GB MicroSDXC + SD 适配器，A2 应用性能高达 190 MB/s，Class 10，U3，V30”。这张微型 SD 卡花费了我 27 欧元。

1.  **微型 HDMI 转换器：**用于显示。我购买了最实惠的选项，大约 4 欧元。

1.  **风扇（可选）：**用于冷却 CPU。最初我没有购买风扇，但随着我的 CPU 变得过热，我的 AI 模型开始运行得更慢，我意识到散热风扇可能会提高性能。我今天早上刚刚购买了一个，你将在我的下一篇文章中看到我可爱的风扇。😊

1.  **27 W USB-C 电源供应器：**这花费了我 20 欧元。

要使这个项目运行起来，你可能在欧洲需要花费 160€至 180€。现在，让我们快速看一下我们配备硬件和所有必要设备的树莓派。

![](img/5cdbeb748614f81c2fd0004261c0d26f.png)![作者所需的所有硬件](img/23a7f9915b851c0cce4878d471db5395.png)

作者所需的所有硬件

你可以参考以下图片了解外围设备的详细信息。Raspberry Pi 有 4 个 USB 端口：2 个支持 5Gbps 传输速率的 USB 3.0 端口，非常适合高速设备，还有 2 个 USB 2.0 端口，非常适合连接鼠标和键盘。

Raspberry Pi 还提供两个 micro HDMI 端口，允许您同时连接两个显示器。专用电源端口用于连接电源。

在 Raspberry Pi 5 的另一侧，有一个用于 microSD 卡的插槽，我们将在此处下载和安装操作系统。

![图片](img/6e34212325d876e49a15751a5f16a5e9.png)![图片](img/67e401793ec97dcb87b5f88eb71751b8.png)![Raspberry PI 5 的照片由作者拍摄](img/d72847b75f9ba987e8fb3a94487cdebf.png)

Raspberry PI 5 的照片由作者拍摄

## 准备 Raspberry OS 镜像

要从 SD 卡启动 Raspberry Pi，我们首先需要下载 Raspberry Pi 提供的 imager 软件，可在[`www.raspberrypi.com/software/`](https://www.raspberrypi.com/software/)找到。

此软件用户友好且易于使用。在您的笔记本电脑上下载并安装后，将 SD 卡插入笔记本电脑的卡读卡器。然后您可以使用该软件将 Raspberry Pi OS 烧录到 SD 卡上。

首先，我们应该选择 Raspberry Pi 设备、操作系统和存储。你可以继续使用以下屏幕截图显示的选项。

![图片](img/49fc305ea25d2b637bd4576052f47020.png)![作者拍摄的照片](img/a56421b659dd45df7ce7fdd59970ef91.png)

作者拍摄的照片

然后，我们可以点击下一步来设置一些定制设置，如以下屏幕截图所示。

![图片](img/d688c59e733700a56b19263da92c5c59.png)![图片](img/e3d03f969a677cd49f03de6a41a4e48c.png)![图片](img/a2c1c71670659cc0355e91fd982e0487.png)![作者定制设置](img/cdb2dadacf34d85c818b2ecde736237d.png)

作者的定制设置

完成定制设置后，我们可以按照以下步骤烧录 SD 卡。

![SD 卡写入中](img/db8085d5c69024dd0455d6b42ea5d757.png)

烧录 SD 卡。

## 启动 Raspberry Pi 并安装必要的工具

准备好 SD 卡后，我们可以将其插入 Raspberry Pi。启动并等待几分钟，熟悉的 Linux（Debian）桌面界面将出现在屏幕上。我非常欣赏这种干净直观的 UI，因为它易于使用。

![图片](img/fdd9119a245f4b169db5c5cd97b830b3.png)

一旦我的 Raspberry Pi 启动并运行，我会运行以下命令以获取我的 Raspberry Pi 的 IP 地址，然后我使用我的笔记本电脑通过 SSH 连接到 Raspberry Pi。

如果您想在 Raspberry Pi 上直接运行以下所有命令而不使用 SSH 连接，这也是可行的。

```py
#run on raspberry Pi
ifconfig
```

![图片](img/2b5e3204cbf69bb10f843c2d43581b7a.png)

```py
# Run on my laptop 
ssh my_user_name@raspberry_pi_ip_adress
```

## 在 Raspberry Pi 上安装 Docker

通过 SSH 连接到我的树莓派后，我将运行以下命令来安装 Docker。我需要 Docker，因为它是安装 Web UI 所必需的，这允许我们与我们的 AI 助手交互。

```py
sudo apt-get update &amp;&amp; sudo apt-get upgrade
```

![](img/93e245e4aa86e3b449c4d3b3475ec795.png)

我将通过几个简单的命令引导您安装 Docker。首先，我们下载适当的脚本以在树莓派上安装 Docker。使用以下命令下载安装脚本：

```py
curl -fsSL https://get.docker.com -o get-docker.sh
```

接下来，使用以下命令执行脚本：

```py
sudo sh get-docker.sh
```

![作者已安装 Docker](img/fba3fde4ddc5b72ee8910aa1da1231bf.png)

作者已安装 Docker

安装完成后，将非 root 用户添加到 Docker 组是一个好习惯。这允许他们运行 Docker 命令而无需 root 访问。

这就是您可以将用户添加到 Docker 组的方法。请注意，您需要注销并重新通过 SSH 登录到您的树莓派，以便更改生效：

```py
sudo usermod -aG docker [user_name]

exit
```

通过 SSH 重新连接到您的树莓派：

```py
ssh my_user_name@raspberry_pi_ip_adress
```

现在，通过执行以下命令来测试非 root 用户是否可以运行 Docker：

```py
docker run hello-world
```

您可以在下面的屏幕截图中看到，Docker 已正确安装并可以为非 root 用户运行。

![作者通过非 root 用户运行 Docker](img/3b97526293b9a949d47cbe479ab3a0bc.png)

作者通过非 root 用户运行 Docker

## 安装 Ollama、Mistral AI 和 LLaVA

现在，让我们开始激动人心的部分：安装我们的 AI 模型。首先，我们将安装 Ollama。

Ollama 是一种技术解决方案，它使用户能够直接在自己的设备上操作大型语言模型（LLMs），例如个人电脑和树莓派。这个平台赋予用户自定义和训练模型的能力，通过本地处理信息来确保数据隐私，而不是依赖于外部服务器。它支持各种模型，包括 Llama 2 和 Code Llama，使得高级 AI 工具无需与第三方服务共享敏感信息即可使用。

在这个项目中，我们将安装两个模型：Mistral 和 LLaVA。

### 安装 Ollama

要安装 Ollama，我们首先运行以下命令来下载和安装 Ollama。

```py
curl https://ollama.ai/install.sh | sh
```

![](img/504675fc9403f7896b45eb477bc15504.png)

安装 Ollama 后，通过访问您的树莓派网络浏览器的 [`127.0.0.1:11434/`](http://127.0.0.1:11434/) 来检查它是否正常工作。请记住，根据您的配置，端口号可能不同，默认情况下我们使用端口 11434。

![](img/3409533b184482cc3265b45a12a09bac.png)

### 安装 Mistral AI

安装 Ollama 后，让我们继续下载不同的 AI 模型。首先，我使用以下命令下载了 Mistral。您可以在 Ollama 网站上找到 Mistral 模型的更多选项。

```py
ollama run mistral
```

![](img/fca9716936f6cfcf21ab4cd33df15ad9.png)

一旦我们完成 mistral AI 模型的下载，我们就可以直接在命令行中向 LLM 模型提问。这里我问道：“2024 年的春节是哪一天？”我得到了正确的答案，春节开始于 2 月 10 日，星期六。

![通过作者使用 Ollama 运行 Mistral AI](img/fe71cc8f375eb3da7f4d09da510bba03.png)

通过作者使用 Ollama 运行 Mistral AI

### 安装 LLaVA

我们感兴趣的第二个模型是 LLaVA。LLaVA 是一个新颖的、端到端训练的大型多模态模型，它将视觉编码器与 Vicuna 结合，用于通用视觉和语言理解。让我们按照下载 Mistral 的方式继续下载 LLaVA。

```py
ollama run llava
```

![图片](img/a61033bd4bc6b5a631cf63017a5abea7.png)![通过作者使用 Ollama 运行 LLaVA](img/9f5fc3592990f057b37686aee3b9a836.png)

通过作者使用 Ollama 运行 LLaVA

### 安装 Ollama Web UI

为了使与 AI 助手的交互更加直观和视觉化，我决定使用 Ollama Web UI。

Ollama Web UI 是一个完整的界面，旨在增强个人设备上与大型语言模型（LLMs）的交互。其用户友好的设计灵感来自 ChatGPT。用户可以轻松管理和切换多个 AI 模型，进行多模态交互，并通过高级对话参数定制他们的体验。

要安装 Ollama，由于我们已经安装了 Docker，你可以简单地运行以下命令。

```py
docker run -d --network=host -v ollama-webui:/app/backend/data -e OLLAMA_API_BASE_URL=http://127.0.0.1:11434/api --name ollama-webui --restart always ghcr.io/ollama-webui/ollama-webui:main
```

![图片](img/78c9336701ac7874c16e8226182b2a3f.png)

一旦 Ollama Web UI 的 docker 启动并运行，现在让我们回到 Raspberry Pi UI，我们可以在 docker 中启动 Web UI 后访问[`localhost:8080`](http://HTTP://localhost:8080)。

## 在 Raspberry Pi 上运行 AI 助手

当我通过[`localhost:8080`](http://HTTP://localhost:8080)打开 Ollama Web UI 时，我需要做的第一件事是注册。这一步对于保留我与 AI 模型的聊天历史和出于安全原因都是重要的。

![图片](img/eb77d7fa403ffe6be1957c510cb64f20.png)

一旦我注册并登录到我的 Ollama web UI，这是我看到的第一个视图。因为我们已经下载了两个 AI 模型，Mistral AI 和 LLaVA，我可以直接选择我想要交互的模型。

![图片](img/b471fd5510e0b233ce92bba736fd0c01.png)![图片](img/1a3e41ce6b6c3b93dbdd534f58bed295.png)

### Mistral AI 问答

在探索 Mistral AI 功能的过程中，我提出了以下问题：“我们春节期间吃什么？”

通过 Ollama Web UI 访问的 Mistral AI，向我提供了一个完整的列表，详细介绍了与春节相关的传统菜肴。

这不仅展示了 Mistral AI 理解和处理查询的能力，还展示了其广泛的知识库。响应中包括像饺子这样的经典菜肴，象征着财富，还有鱼，代表着富足，以及其他菜肴。每一道菜都附有对其文化意义的简要解释，展示了 Mistral AI 在春节期间等重大节日作为教育和烹饪指导工具的潜力。

![图片 3](img/f5beb0a24246cb7d84dd80db41bce60b.png)

### LLaVA 问答

在与 Mistral AI 讨论后，我被做一些中国传统菜的想法所启发。然而，我可以用冰箱里的什么来做呢？这就是 LLaVA 展示其肌肉和魔法的地方。

我拍了一张冰箱的照片，我问：“这里是我冰箱的照片，我能为中国新年做什么菜？”LLaVA 首先分析了照片中的内容，然后提出了几个我可以利用冰箱里的食材做的中国新年菜肴。春卷和饺子是我的最爱。

![图片 1](img/4608c7c9b8c0918eefb0fd32b0be2c9f.png)![图片 2](img/3d6180f953a0874bf5a9b89b5a526862.png)

## 结论

这篇文章旨在展示人工智能技术的进步，表明即使是像 Raspberry Pi 这样的基本硬件也能运行一些最先进的 AI 模型，如 Mistral AI 和 LLaVA。

使用这个简单、分步的指南，无论你对 Raspberry Pi 或 AI 的了解程度如何，都可以在不到一个小时的时间内设置自己的 AI 助手。

在我们庆祝中国新年之际，探索这个指南，看看你如何用一点 AI 风格来迎接节日。带着这个技术奇迹迎接新的一年，让它为你的庆祝活动带来智慧、幸福和繁荣。

* * *

## 在你离开之前！🦸🏻‍♀️

1.  如果你觉得这篇文章有价值，并希望表达你的支持，**请‘点赞’[这篇 LinkedIn 帖子](https://www.linkedin.com/posts/hanheloiryan_celebrate-with-ai-chinese-new-year-tips-activity-7159988129712521216-yfz0?utm_source=share&utm_medium=member_desktop)**。你还可以在 LinkedIn 帖子中找到免费友链。**你的参与将有助于扩大这篇文章的影响力，你的支持对我来说是一个巨大的激励。✍🏻 🦾❤️

1.  为我的文章鼓掌 50 次，这真的会帮助我很多，并推动这篇文章被更多人看到。👏

1.  关注我的[Medium](https://medium.com/@han.heloir)、[LinkedIn](https://www.linkedin.com/in/hanheloiryan/)并[订阅](https://medium.com/@han.heloir/about)，以获取我的最新文章🫶

## 如果你对这个主题感兴趣，还有更多文章可以阅读。

> [**无代码 GenAI 代理工作流程编排：AutoGen Studio 与本地 Mistral AI 模型**](https://towardsdatascience.com/no-code-genai-agents-workflow-orchestration-autogen-studio-with-local-mistral-ai-model-7566546a16d9)
> 
> [**利用向量搜索赋能风力涡轮机诊断：AI 在制造业中的变革性作用**](https://ai.gopubby.com/empowering-wind-turbine-diagnostics-with-vector-search-ais-transformative-role-in-manufacturing-ee6cb9c74878)
> 
> [**多模态 AI 是零售的未来吗？**](https://levelup.gitconnected.com/is-multi-modal-ai-the-future-of-retail-23477c06a399)
> 
> [**为什么高级 RAG 方法对 AI 的未来至关重要？**](https://towardsdatascience.com/why-are-advanced-rag-methods-crucial-for-the-future-of-ai-462e0dc5a208)
