# 四步构建自定义自托管 Llama3 应用程序

> 原文：[`towardsdatascience.com/four-simple-steps-to-build-a-custom-self-hosted-llama3-application-8d1ef139b36f`](https://towardsdatascience.com/four-simple-steps-to-build-a-custom-self-hosted-llama3-application-8d1ef139b36f)

![来源：作者（象形文字）。](img/7d3377a3a32ff722b175d4173fe88e87.png)

来源：作者（象形文字）。

## 背景：LLM 应用程序

在最近几个月里，我们见证了开发大型语言模型（LLM）应用程序解决方案的激增。以下是流行的方法。

### 1. 基于云的在线平台

如 OpenAI 的 GPT4 和 Huggingface Space 等平台允许开发者专注于提示工程和交互设计，无需配置硬件、环境和网络框架。然而，它们有以下局限性：

+   **与个人或商业信息相关的**隐私问题。

+   **延迟**是由于远程服务器和共享 GPU 资源池。

+   **远程应用程序编程接口（API）调用或按需服务器的**费用。

### 2. 托管自托管应用程序

依赖于托管堆栈或框架（如 [Ollama](https://github.com/ollama/ollama)+[OpenWebUI](https://github.com/open-webui/open-webui)）的自托管应用程序提供用于在本地运行各种 LLM 应用程序的现成模板。这个解决方案引起了人们的关注，因为最先进的 Llama 3（8B）模型可以轻松地在配备 16G GPU 的 PC 上运行。然而，该解决方案受以下限制：

+   **设置和维护**的复杂性。

+   由于定制化有限，**灵活性不足**。

### 3. 自定义自托管应用程序

为了克服托管自托管解决方案的限制，一个替代方案是创建自定义自托管应用程序，这些应用程序在整个堆栈中使用自定义构建的组件。

本文将通过一个简单但常见的案例介绍此解决方案：在本地开发 Llama 3 聊天助手并将其公开访问。我们通过直接使用 Huggingface 的推理 API、Tornado 网络框架以及原生的 JS/HTML/CSS 编写代码来确保定制化。最后，使用 Ngrok 反向代理将应用程序公开给公众。让我们开始这个最小化的“全栈”开发过程！

![图 1. 自定义自托管应用程序的解决方案。来源：作者。](img/e004e40e443bca5d41f3f5551e185175.png)

图 1. 自定义自托管应用程序的解决方案。来源：作者。

## 开发自定义自托管应用程序的步骤

### 1. LLM 开发：使用 Huggingface 的推理管道

第一步是创建一个模型推理管道以生成聊天响应。我们使用 Huggingface 的 `transformer` 库加载指令微调的 Llama-8B 模型。为了将模型适配到 16G GPU，我们应用了 4 位量化。

```py
from transformers import AutoTokenizer, AutoModelForCausalLM, BitsAndBytesConfig
import torch

model_id = "meta-llama/Meta-Llama-3-8B-Instruct"
tokenizer = AutoTokenizer.from_pretrained(model_id)
# Quantization for decreasing memory consumption
quantization_config = BitsAndBytesConfig(load_in_4bit=True)
model = AutoModelForCausalLM.from_pretrained(
    model_id,
    device_map="auto",
    torch_dtype=torch.bfloat16,
    cache_dir="models",
    quantization_config=quantization_config
)
```

`generate_response`函数执行模型推理流程。除了对最新消息做出响应外，聊天还会根据综合对话历史与用户互动。这个功能被称为上下文管理，可以通过维护不同用户的`dict`类型的消息列表（`conversation_histories`）简单实现。请记住，通过应用`tokenizer.apply_chat_template`来调整消息以符合指令格式。

```py
def generate_response(user_id: str,
                      new_message: str,
                      conversation_histories: dict,
                      tokenizer,
                      model):
    # Retrieve the past messages for this user
    history = conversation_histories.get(user_id, [])

    # Add the new user message to the history
    history.append({"role": "user", "content": new_message})

    # Apply the chat template to make the message follow the instruction format
    input_ids = tokenizer.apply_chat_template(
        history,
        add_generation_prompt=True,
        return_tensors="pt"
    ).to(model.device)

    try:
        # Generate a response from the model
        outputs = model.generate(
            input_ids,
            max_new_tokens=256,
            do_sample=True,
            temperature=0.6,
            top_p=0.9,
            eos_token_id=[tokenizer.eos_token_id, tokenizer.convert_tokens_to_ids("<|eot_id|>")]
        )

        # Extract the model's latest response
        response = tokenizer.decode(outputs[0], skip_special_tokens=True)
        response = response.split("assistantn")[-1].strip()

        # Append system response to history
        history.append({"role": "system", "content": response})
        conversation_histories[user_id] = history

        return response
    except Exception as e:
        print(f"Error during model interaction: {e}")
        return "Sorry, I encountered an error. Could you please rephrase or try again later?"
```

### 2. 后端开发：使用 Tornado 的网络服务

一个网络框架将模型推理结果传递给网络服务。在这里，我们使用`Tornado`，它通过实现请求处理器来创建网络服务 API。当访问网页时，`MainHandler`会渲染网页，而`ChatHandler`会将用户的消息发送给 LLM 以获取响应。一旦下面的程序运行，就会启动一个网络服务来持续监听传入的请求。

```py
import tornado.ioloop
import tornado.web
import json

# Store conversation histories for context management
conversation_histories = {}

class MainHandler(tornado.web.RequestHandler):

    def get(self):
        self.render("web/index.html")

class ChatHandler(tornado.web.RequestHandler):

    def post(self):
        data = json.loads(self.request.body)
        user_id = data.get('user_id', '')
        user_input = data.get('message', '')
        response = generate_response(user_id, user_input, conversation_histories, tokenizer, model)
        self.write({'response': response})

def make_app():
    return tornado.web.Application([
        (r"/", MainHandler),
        (r"/chat", ChatHandler),
        (r"/(style.css)", tornado.web.StaticFileHandler, {"path": "web/"}),
        (r"/(script.js)", tornado.web.StaticFileHandler, {"path": "web/"})
    ])

if __name__ == "__main__":
    app = make_app()
    app.listen(8888)
    tornado.ioloop.IOLoop.current().start()
```

### 3. 前端开发：使用原生 JS/HTML/CSS 的聊天 UI

前端聊天 UI 与后端网络服务协同工作，创建一个交互式应用程序。尽管 Python 中有许多低代码 UI 工具，如[Panel](https://panel.holoviz.org/)和[PyWebIO](https://www.pyweb.io/)，但在这个演示中，使用原生的 JS/HTML/CSS 代码更容易。简单的 UI 布局包括动态对话框和静态消息输入，如图 2 所示。

![图 2. LLM 助手 UI。来源：作者。](img/c0220dbd9bc888b55ff79075b8b29049.png)

图 2. LLM 助手 UI。来源：作者。

下面的`html`和`js`文件如下。在`html`文件中，导入了`showdown.min.js`库，以便在对话框中嵌入输出 Markdown 内容。`js`文件由四个部分组成：（1）一个`getUserId`函数，用于创建或访问当前用户 ID，（2）一个`sendMessage`函数，用于将消息喂给 LLM 模型并获取响应，（3）一个`addMessageToChatbox`函数，用于将新响应追加到对话框中，（4）一个`addEventListener`函数，用于显示助手的开场白消息。

```py
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Chatbot</title>
    <link rel="stylesheet" href="style.css">
    <script src="https://cdn.jsdelivr.net/npm/showdown/dist/showdown.min.js"></script>
</head>
<body>
    <div class="chat-container">
        <div id="chatbox" class="chatbox"></div>
        <input type="text" id="user_input" placeholder="Type your message here..." autofocus>
        <button onclick="sendMessage()">Send</button>
    </div>
    <script src="script.js"></script>
</body>
</html>
```

```py
function getUserId() {
    let userId = localStorage.getItem('user_id');
    if (!userId) {
        userId = 'uid' + Math.random().toString(36).substr(2, 9); // Generate a simple UID
        localStorage.setItem('user_id', userId);
    }
    return userId;
}

function sendMessage() {
    var userInput = document.getElementById("user_input");
    var message = userInput.value.trim();
    var userId = getUserId(); // Retrieve user ID when needed

    if (message === "") {
        return;
    }

    addMessageToChatbox(message, "user-message");

    fetch('/chat', {
        method: 'POST',
        body: JSON.stringify({ 'user_id': userId, 'message': message}),
        headers: {
            'Content-Type': 'application/json'
        }
    }).then(response => response.json())
    .then(data => {
        addMessageToChatbox(data.response, "system-message");
    }).catch(error => {
        console.error('Error:', error);
    });

    userInput.value = "";
    userInput.focus();
}

function addMessageToChatbox(message, className) {
    var chatbox = document.getElementById("chatbox");
    var msgDiv = document.createElement("div");
    msgDiv.className = "message " + className;
    var converter = new showdown.Converter();
    var html = converter.makeHtml(message);
    msgDiv.innerHTML = html;
    chatbox.appendChild(msgDiv);
    chatbox.scrollTop = chatbox.scrollHeight;
}

document.addEventListener('DOMContentLoaded', function() {
    addMessageToChatbox("Hello! I am your local LLM assistant. How can I help you today?", "system-message");
});
```

### 4. 部署：使用 Ngrok 的代理服务器

要通过公共 URL 将 LLM 应用程序暴露给互联网，典型的方法包括[端口转发](https://en.wikipedia.org/wiki/Port_forwarding)、[虚拟专用网络](https://en.wikipedia.org/wiki/Virtual_private_network)和[反向代理服务器](https://en.wikipedia.org/wiki/Reverse_proxy)。最方便的方法是反向代理服务器，它将用户请求直接导向适当的后端服务器，而无需修改网络设置或处理潜在的安全风险。在这里，我们介绍了[Ngrok](https://ngrok.com/)，这是一个流行的反向代理工具，用于提供应用程序和 API。部署我们的 LLM 应用程序的步骤如下：

+   从[`ngrok.com/download`](https://ngrok.com/download)下载 Ngrok 命令行界面（CLI）。

+   在 CLI 中连接您的账户：

```py
ngrok config add-authtoken <your token>
```

+   通过创建一个随机的公共 URL 并将其映射到本地 API `http://localhost:8888` 来将应用程序上线：

```py
ngrok http http://localhost:8888
```

+   从 CLI 中的“转发”信息中检查公共 URL 并监控请求：

![图 3. 在 Ngrok 中为本地服务创建公共 URL。来源：作者。](img/171472476dea21d17517e58e57c27952.png)

图 3. 在 Ngrok 中为本地服务创建公共 URL。来源：作者。

最后，在部署后，我通过手机上的公共 URL 访问 LLM 应用，如图 4 所示。

![图 4. 手机上的基于 Web 的 LLM 应用。来源：作者。](img/bf258a60dbad720a7dae095ff2c5c344.png)

图 4. 手机上的基于 Web 的 LLM 应用。来源：作者。

## 摘要

自定义自托管 LLM 应用在优化性能和成本的同时保持定制化。通过利用 Huggingface API、Tornado、JS/HTML/CSS 和 Ngrok，本文展示了通过自定义处理从后端到前端的每个阶段，构建 Llama 3 聊天助手应用的四个简单步骤。它提供了一个具有高度灵活性和可扩展性的个人 LLM 应用演示的最小解决方案。我期待探索更多加速 LLM 应用开发的工具。
