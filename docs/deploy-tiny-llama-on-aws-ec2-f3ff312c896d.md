# 在 AWS EC2 上部署 Tiny-Llama

> 原文：[`towardsdatascience.com/deploy-tiny-llama-on-aws-ec2-f3ff312c896d`](https://towardsdatascience.com/deploy-tiny-llama-on-aws-ec2-f3ff312c896d)

![Tiny-Llama 标志（来源：https://github.com/jzhang38/TinyLlama）](img/6f446a203421827a890c9a9b0e3c67bb.png)

Tiny-Llama 标志（来源：[`github.com/jzhang38/TinyLlama`](https://github.com/jzhang38/TinyLlama))

### 简介

我一直认为，即使世界上最好的项目，如果人们无法使用它，那么它的价值也不大。这就是为什么学习如何部署机器学习模型非常重要。在本文中，我们专注于在 AWS 实例 EC2 上部署一个小型大型语言模型 Tiny-Llama。

我在这个项目中使用的工具列表：

+   [Deepnote](https://deepnote.com/): 是一个基于云的笔记本，非常适合协作数据科学项目，也适合原型设计

+   [FastAPI](https://fastapi.tiangolo.com/): 使用 Python 构建 API 的 Web 框架

+   [AWS EC2](https://aws.amazon.com/pm/ec2/?gclid=CjwKCAiAqNSsBhAvEiwAn_tmxcAUKn_yNi6eSU_EJAZAV5z3kUQ4SzQmrv-xK9Jj0xkFLd9ahM84ihoCljcQAvD_BwE&trk=be8ffa73-d198-48a9-8728-2fdd4b8a06a0&sc_channel=ps&ef_id=CjwKCAiAqNSsBhAvEiwAn_tmxcAUKn_yNi6eSU_EJAZAV5z3kUQ4SzQmrv-xK9Jj0xkFLd9ahM84ihoCljcQAvD_BwE:G:s&s_kwcid=AL!4422!3!494972673739!e!!g!!aws%20ec2!12196406589!115425120925): 是一种提供大量云计算计算能力的网络服务

+   [Nginx](https://nginx.org/en/): 是一个 HTTP 和反向代理服务器。我使用它将 FastAPI 服务器连接到 AWS

+   [GitHub](https://github.com/): GitHub 是一个软件项目的托管服务

+   [HuggingFace](https://huggingface.co/): 是一个平台，用于托管和协作无限多的模型、数据集和应用。

### 关于 Tiny Llama

> [**GitHub – jzhang38/TinyLlama: The TinyLlama project is an open endeavor to pretrain a 1.1B Llama…**](https://github.com/jzhang38/TinyLlama)

[TinyLlama-1.1B](https://github.com/jzhang38/TinyLlama) 是一个旨在在 3 万亿个标记上预训练 1.1B Llama 的项目。它使用与 [Llama2](https://ai.meta.com/llama/) 相同的架构。

今天的的大型语言模型具有令人印象深刻的性能，但在硬件方面却极其昂贵。在许多领域，我们的硬件资源有限：想想智能手机或卫星。因此，有许多研究致力于创建更小的模型，以便它们可以在边缘部署。

这里有一些正在流行的“小型”模型的列表：

+   移动 VLM（多模态）

+   Phi-2

+   Obsidian（多模态）

> [**GitHub – NousResearch/Obsidian: Maybe the new state of the art vision model? we’ll see 🤷‍♂️**Ma_ybe the new state of the art vision model? we’ll see 🤷‍♂️ – GitHub – NousResearch/Obsidian: Maybe the new state of…git_hub.com](https://github.com/NousResearch/Obsidian)
> 
> [**Phi-2：小型语言模型的惊人力量**](https://www.microsoft.com/en-us/research/blog/phi-2-the-surprising-power-of-small-language-models/)
> 
> [**MobileVLM : A Fast, Strong and Open Vision Language Assistant for Mobile Devices**](https://arxiv.org/abs/2312.16886)

我将使用 Tiny-Llama，因为我没有在 AWS 上进行推理的 GPU，除非我愿意为此付费，而且更大的模型在 CPU 上返回答案会花费太长时间。

### 开发 FastAPI 服务

在部署我们的项目之前，当然我们需要创建它。如果您愿意，可以直接使用我的 [GitHub 仓库](https://github.com/March-08/tiny-llama-ec2) 并跳过本文的第一部分。

所以我首先做的事情是去 GitHub 创建一个新的存储库，我将称之为 tiny-llm-ec2（对于图片中名称的拼写错误表示歉意）。

![创建新的存储库（图片由作者提供）](img/eea9927f838d8960a8daad5656660389.png)

创建新的存储库（图片由作者提供）

现在，您可以将 HTTP 连接 URL 复制，克隆存储库，并用您喜欢的 IDE（VScode ❤️）打开它。

![](img/2bdcee7db9f5d34a9b515ed81723be63.png)

让我们创建一个 requirements.txt 文件，并在其中添加以下包。

```py
fastapi==0.108.0
uvicorn==0.25.0
transformers==4.36.2
einops==0.7.0
accelerate==0.25.0
pydantic==2.5.3
pydantic_core==2.14.6
```

要从需求文件中同时安装所有包，请在您的终端上运行此命令。

```py
pip install -r requirements.txt
```

太棒了。现在我们可以开始编码了！👨‍💻

我想要实例化 tiny-llama-1B 模型。模型和 *模型卡* 可以在 [HuggingFace(HF) 的此链接](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0) 上轻松找到。

模型卡非常重要，因为它们帮助我们用户很好地了解模型的工作原理和使用方法。这就是为什么我总是怀疑那些没有良好描述的 HuggingFace 上的项目。

现在，只需简单地遵循 HF 模型卡上的说明，我创建了一个函数，该函数根据输入查询生成答案。我所有这些都在一个名为 *model.py* 的新文件中完成。

第一次使用该模型时，它将花费很长时间，因为它需要从 Hugging Face 下载。

请记住，我在 CPU 上运行此模型，因为我们将在没有 GPU 访问的 AWS 上使用免费实例化。

```py
# Install transformers from source - only needed for versions <= v4.34
# pip install git+https://github.com/huggingface/transformers.git
# pip install accelerate

import torch
from transformers import pipeline

def model_query(query: str):
    pipe = pipeline(
        "text-generation",
        model="TinyLlama/TinyLlama-1.1B-Chat-v1.0",
        torch_dtype=torch.bfloat16,
        device_map="cpu",
    )

    # We use the tokenizer's chat template to format each message - see https://huggingface.co/docs/transformers/main/en/chat_templating
    messages = [
        {
            "role": "system",
            "content": "You are a friendly chatbot who always funny and interesting. You only reply with the actual answer without repeating my question.",
        },
        {"role": "user", "content": f"{query}"},
    ]
    prompt = pipe.tokenizer.apply_chat_template(
        messages, tokenize=False, add_generation_prompt=True
    )
    outputs = pipe(
        prompt,
        max_new_tokens=256,
        do_sample=True,
        temperature=0.7,
        top_k=50,
        top_p=0.95,
    )

    output = outputs[0]["generated_text"]
    return output

if __name__ == "__main__":
    print(model_query("tell me a joke about politicians"))
```

现在完美了，我们有了我们的函数。我们唯一要做的就是 **创建一个 Web 服务**，允许您通过 **API** 使用此函数，这样任何人都可以连接并使用该模型。

有几个框架可以做到这一点，例如，[Flask](https://flask.palletsprojects.com/en/3.0.x/) 和 [Django](https://www.djangoproject.com/)，但在这里我将使用 [FastAPI](https://fastapi.tiangolo.com/)。

我创建了一个 *main.py* 文件，在其中设置我的 API 的端点。

```py
from fastapi import FastAPI
from model import model_query
from pydantic import BaseModel

class Query(BaseModel):
    prompt: str

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello!"}

@app.post("/query")
async def root(query: Query):
    res = model_query(query=query.prompt)
    return {"message": f"{res}"}
```

您可以看到，在这种情况下，最重要的 API 是位于 "/query" 路径下的那个。它期望输入一个上面定义的类型为 Query 的对象，基本上是一个包含提示的 JSON 对象，并返回一个包含模型消息的 JSON。

要启动 FastAPI 服务，只需使用以下终端命令。

```py
uvicorn main:app --reload
```

将会显示一个链接，您可以点击它来访问我们刚刚在 localhost 上创建的服务。

![FastAPI 服务（图片由作者提供）](img/fa50d31d2536c7af7af7ecf665dae59b.png)

FastAPI 服务（图片由作者提供）

如果你点击那个链接，你应该会看到一个设置在主 API 路由 "/" 上的消息屏幕。

![图片由作者提供](img/93a1f3bd3b427cd24cca407489ff0133.png)

图片由作者提供

FastAPI 的一个非常有用的功能是，在 URL 旁边键入 *"/docs"* 会显示我们开发的全部 API，并允许我们使用它们，而无需使用像 [Postman](https://www.postman.com/) 这样的外部服务。

![FastAPI 端点（图片由作者提供）](img/790e6c866bd4873019a4636c651cb5d0.png)

FastAPI 端点（图片由作者提供）

然后尝试使用此界面的 *查询 API*，只需点击它。使用它非常直观，我们需要填写之前定义的查询对象的 JSON 字段。

我将请求模型给我讲一个笑话！

（记住，第一次下载模型将需要很长时间）

![查询 API（图片由作者提供）](img/620b765ab01b02abf0b701a6b94b1586.png)

查询 API（图片由作者提供）

现在来看看模型的响应。

![模型响应（图片由作者提供）](img/b57b4c0294c19d2a0790ad8949aaf1bb.png)

模型响应（图片由作者提供）

你会注意到模型的响应不是很清晰，因为输入查询被重复了。如果你想进一步处理输出并解析它，你可以这样做，但这不是本文的目的，所以我不想在这方面浪费太多时间。

项目准备好了，现在我们需要将所有内容保存到 GitHub。我们使用以下命令推送代码。

```py
git add . 
git commit -m "feat: api endpoints for model query"
git push origin main
```

现在检查 GitHub 上的仓库是否是最新的，就像我的情况一样。

![推送代码（图片由作者提供）](img/77b41a2824644839a1d56aeb8037f3b6.png)

推送代码（图片由作者提供）

### 在 AWS EC2 实例上部署

了解可用于部署您的模型的各种选项非常重要。有不同提供商，包括 Google、Microsoft 和 AWS。这些提供商根据您需要的成本和要求提供不同的解决方案。

我选择基于 AWS 而不是任何特定原因来写这篇文章，只是因为它在商业世界中非常普遍且需求量大。尽管我认为对于个人或与朋友合作的项目来说，它仍然成本高昂。

EC2 是一项服务，允许我们租用一个具有某些资源（在术语上，指的是 RAM、CPU、GPU 等）的虚拟机。非常容易扩展，因为只需几点击，我们就可以请求更多资源进行扩展。一旦我们创建了一个实例，我们就有了一个终端，我们可以在其中正常工作，就像在本地一样，因此它不需要特殊技能。

让我们部署！

当然，我们需要在 AWS 上创建一个免费账户并登录到基本控制台。你应该会看到一个像下面的屏幕。

现在点击“EC2”这个词。如果你看不到它，你可以使用搜索栏搜索它。

![图片由作者提供](img/6bcfce7c306e75593f01bd090ccce388.png)

图片由作者提供

在以下图像中，你可以看到我们如何为我们的项目创建一个新的实例。然后点击“启动实例”按钮。

![作者图片](img/9c98fb0c8e59a85c0b7d6bc9beeba3e8.png)

作者图片

现在我们需要为我们的实例设置一些简单的设置。让我们先定义一个名称。我将称之为“fastapi_server”。然后我们将操作系统镜像设置为 Ubuntu。

![作者图片](img/3d1dc03476435027c3f782c80b08f04c.png)

作者图片

注意，我们使用的是“t3_micro”实例类型，它提供免费层。因此，我们可以免费测试应用程序。如果我们超出允许的限制，我们将根据使用情况付费。如果它不支持该模型，我们可以轻松地使用一个稍微强大一点的实例。

此外，我们还需要为 SSH 连接创建一个密钥对。所以让我们点击*创建新密钥对*。

![作者图片](img/501d3193f75e7a5b43ad8004820b6d4b.png)

作者图片

你将看到这个屏幕，其中你必须命名密钥对。我将使用名称“fastapi_ec2_pair。”（它呈红色，因为我已经使用该名称创建了一个密钥）。让我们保留其余的默认设置并生成密钥。你应该看到浏览器正在下载一个文件，然后我们需要在工作目录中使用它。

![作者图片](img/bfe87f3396604ccb273fc4dc0bb2c33e.png)

作者图片

现在我们应该从每个选项（SSH、HTTP 和 HTTPS）启用流量。最后，启动实例。

![作者图片](img/40d876e0d496a5bcad543433b91d040b.png)

作者图片

让我们通过点击“查看所有实例”来可视化我们的实例。

![作者图片](img/0dc6df421fea1eb8dc76b8d568a6cabb.png)

作者图片

在这里，你可以看到我的新实例！让我们点击它以可视化配置。

![作者图片](img/04f17c22314dca134f27aa5fad0a3745.png)

作者图片

可以连接到整个互联网的此实例的 IP 地址在文本“Public_IPv4_address”下可见。在我的情况下是 13.48.46.248。

![作者图片](img/00d2891c4d942811b05a5d810491a574.png)

作者图片

让我们看看点击生成的 IP 地址会发生什么。我们确实看到了一个错误，因为我们的实例是空的，里面没有项目。

![作者图片](img/3ca2a82977addad93bac1f4642a58a69.png)

作者图片

在之前的屏幕上，关于我们的 AWS 实例的屏幕，右上角有一个带有条目*连接*的选项卡。如果我们点击它，它会解释如何通过 SSH 连接连接到创建的实例。

![作者图片](img/035d0e476282455ede6a2b4c3975d2e2.png)

作者图片

对于下一步，我们应该稍微使用一下终端。如果你不熟悉基本的终端命令，你可以[查阅此指南](https://www.freecodecamp.org/news/command-line-for-beginners/)。

在你的笔记本电脑中创建一个文件夹，从该文件夹通过 SSH 连接到 AWS。将你之前生成的密钥粘贴到其中。

![作者图片](img/99571c6d6ea36f290ee58fcb907e1f13.png)

作者图片

现在打开终端，并在该文件夹中定位它。

我们使用 chmod 命令更改包含密钥的文件的权限。

```py
chmod 400 fastapi_ec2_key.pem 
```

复制你在 AWS *连接屏幕*（上方两张图片）中找到的连接字符串。

在我的情况下，这是字符串： (如果它询问你是否确定要连接，请输入 yes)

```py
ssh -i "fastapi_ec2_key.pem" [[email protected]](/cdn-cgi/l/email-protection)
```

我们现在正在进入 AWS 实例，基本上是一个空的 Linux 机器。

![图片由作者提供](img/e1dbb133d0d1b449674b22ec663343eb.png)

图片由作者提供

让我们在机器上更新所有仓库。

```py
sudo apt-get update
```

我们必须安装 pip 和 nginx。我们需要 pip 来安装我们项目中所有的 Python 库。而 nginx 简而言之是一个服务，它允许我们将 FastAPI 服务与 AWS 实例生成的 IP 地址连接起来。所以当人们访问 IP 地址时，他们会被重定向到 FastAPI。

```py
sudo apt install -y python3-pip nginx
```

确保安装成功。

现在，我们需要创建一个配置文件来配置 nginx。因此，我们使用 Vim 创建一个新文件。

```py
sudo vim /etc/nginx/sites-enabled/fastapi_nginx
```

如果你从未使用过 VIM，可能会有些棘手。使用"i"切换到写入模式，写下你想要的任何内容。

要保存并退出，请按"esc"，然后"："并输入"wq" + 回车，以保存并退出。

我在这里提供了一个[仓库，你可以学习如何使用 VIM](https://github.com/iggredible/Learn-Vim?tab=readme-ov-file)。

在这个文件中，我们写下以下设置

```py
server {
 listen 80;
 server_name 16.171.176.76;
  location / {
  proxy_pass http://127.0.0.1:8000;
 }
}
```

这里是我的终端截图。

![图片由作者提供](img/e9325316e2441aba6134005c4e9f8498.png)

图片由作者提供

现在，我们需要重新启动 nginx 服务以加载新设置。

```py
sudo service nginx restart
```

我们几乎完成了！现在在这个实例中，我们可以克隆我们的 GitHub 项目。要克隆：

```py
git clone http_link_of_yout_github_project
```

进入克隆的项目

```py
cd tiny-llm-ec2/
```

安装我们在需求中包含的库。

```py
pip install -r requirements.txt
```

### 安装错误？

你可能会因为我们的实例资源有限，而所需的库太大而出现错误。在这种情况下，我建议你一次安装一个库使用 pip。

此外，因为我们只需要在 CPU 上安装 PyTorch，所以我们可以只安装 CPU 版本，而不是完全安装 torch。

这样你应该能够安装所有内容。

```py
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu
```

```py
pip install uvicorn
```

```py
pip install fastapi
```

```py
pip install transformers
```

```py
pip install accelerate
```

现在我们使用 uvicorn 启动网络服务，然后是创建的 API。

```py
python3 -m uvicorn main:app
```

如果我们访问 IP 地址，我们会看到一个黑色屏幕。这是因为在我们使用的 FastAPI 中，我们没有设置通过 HTTPS 访问的能力，默认情况下只支持 HTTP。

![图片由作者提供](img/b543c01ba5b96c3b9d9c9bef4941cdd0.png)

图片由作者提供

然后我们将 URL 更改为*[`ip`](http://ip)*

现在我们应该看到初始的 FastAPI 消息。如果我们输入 URL *[`ip/docs`](http://ip/docs)*，我们可以使用 API。

![图片由作者提供](img/075bfabbf1d6b4a1d7d9be24a28d192a.png)

图片由作者提供

如果我们使用查询 API，我们可以在终端看到模型将被下载。在这个时候，你可能会有问题，因为 EC2 实例太小，无法在内存中支持整个模型。

### 内存错误？

我们能做的就是更改实例并使用更大的一个。停止你的实例，然后点击**操作 -> 实例设置 ->更改实例类型**。

选择一个 t3.medium 实例，它为你提供更多的内存，并保存。重新激活实例。

现在，然而，IP 地址将会改变，所以请使用新的 IP 地址重新修改 nginx 设置。

```py
sudo vim /etc/nginx/sites-enabled/fastapi_nginx
```

保存后，请务必记得重新启动 nginx。

```py
sudo service nginx restart
```

### 超时错误？

你可能会遇到另一个错误。由于我们使用 CPU 上的 LLM，服务器运行时间较长，默认情况下可能会出现超时错误。让我们更改 nginx 设置以更改最大超时时间，并将其设置为 3 分钟。

所以，我们再次更改设置：

```py
sudo vim /etc/nginx/sites-enabled/fastapi_nginx
```

让我们将之前写好的设置更改为以下内容，其中我们指定等待响应的时间更长（请注意写你的 IP 而不是我的）。

```py
server {
    listen 80;
    server_name 16.171.176.76;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 180s;  # Set to 3 minutes (180 seconds)
    }
}
```

```py
sudo service nginx restart
```

现在最后，如果我们启动 uvicorn，一切应该都能完美运行！

```py
python3 -m uvicorn main:app
```

你将能够等待一段时间后使用 API 并获取你的模型响应！

![图片由作者提供](img/12bf6eb2af7541436059052ff6abd767.png)

图片由作者提供

我们终于做到了！

部署模型永远不是一件简单的事情，但它是创建可以使用的产品的必要条件。如果你实际上不打算使用这个项目，请记住在最后终止你的 EC2 实例，以避免支付不必要的费用。

![图片由作者提供](img/c03e40b3d8907402d90a5adcf45708dc.png)

图片由作者提供

## 最后的想法

多年来，我认为机器学习的唯一有趣部分就是模型的创建和训练。但在实际应用中，如果你不让人（无论是客户还是公众）使用你所构建的东西，那么这一切都是无用的。

理解如何部署模型是管道的关键部分，需要特定的技能，这些技能绝对不是微不足道的。我希望这篇文章能帮助你理解如何在 AWS 上设置实例以部署你的机器学习模型。

如果你对这个文章感兴趣，请关注我在 [Medium](https://medium.com/@marcellopoliti)! 😁

💼 [领英](https://www.linkedin.com/in/marcello-politi/) ️| 🐦 [推特](https://twitter.com/_March08_) | [💻](https://emojiterra.com/laptop-computer/) [网站](https://marcello-politi.super.site/)
