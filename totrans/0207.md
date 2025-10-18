# 构建自己的 AI 群聊：探索定制宇宙和角色之旅

> 原文：[`towardsdatascience.com/building-your-own-ai-group-chat-a-journey-into-custom-universes-and-characters-73634ee0253b`](https://towardsdatascience.com/building-your-own-ai-group-chat-a-journey-into-custom-universes-and-characters-73634ee0253b)
> 
> 欢迎阅读这篇文章，我将向您展示我是如何创建一个沉浸式的 AI 群聊的。作为一名 LLM 工程师，我对随处可见的典型一对一 AI 聊天并不满意——所以在我空闲时间，我着手创建了一个 AI 群聊，用户可以与**多个角色同时互动**，在任何可想象的宇宙中，而不需要花费任何费用。

如果你不是会员，**[请在此处阅读](https://medium.com/towards-data-science/building-your-own-ai-group-chat-a-journey-into-custom-universes-and-characters-73634ee0253b?sk=fceb7066fc7fa6ff5c64122d3cdb9217)**。

在第一部分，我将向您介绍同时与多个角色互动的想法。然后，我们将探讨我使用的工具——Python、Ollama、React、FastAPI 和开源大型语言模型（LLMs）。最后，您将获得所有构建自定义宇宙和角色的技巧和见解，以我的代码作为起点，还有一些改进的想法（因为这只是个有趣的副项目）。

## 为什么构建一个 AI 群聊？

![图片由作者提供](img/bfc5010a0db978f8ea9121e526f9cfbb.png)

图片由作者提供

大多数聊天机器人提供一对一的互动，这可能会感觉受限，并且不再提供很多原创性。通过创建 AI 群聊，对话变得充满活力和吸引力，具有多个不同的观点。多个角色可以**不仅与用户互动，还可以相互互动**，模拟一个每个人都想表达自己关于任何话题的“感受”的真实群组讨论。我想让这个应用具有适应性，以便任何人都可以尝试自己的宇宙和角色，而无需从头开始。无论你对幻想领域、科幻银河系，还是完全原创的世界感兴趣，这个项目都是你想象力的游乐场（就像对我一样！）。

* * *

## 技术栈

+   **前端**：使用 React 和 Chakra UI 构建响应式和直观的用户界面。

+   **后端**：使用 FastAPI 和 Python 处理 API 请求和管理对话逻辑。

+   **LLMs**：由[Ollama](https://ollama.ai/)提供动力的开源模型，可在本地**100%**生成逼真的角色响应。

## 开始：克隆仓库并运行应用

为了让事情变得简单，你可以**[克隆我的 GitHub 仓库](https://github.com/MaximeJabarian/ai-group-chat/tree/main)**，其中包含您需要的所有代码，然后设置库。

### 第 1 步：克隆仓库

```py
git clone https://github.com/MaximeJabarian/ai-group-chat.git
cd ai-group-chat
```

这里是项目主要组件的结构：

```py
ai-group-chat/
│
├── backend/
│   ├── backend.py          # Main FastAPI backend code
│   └── bots_config.json    # Configuration for AI characters
│
├── frontend/
│   ├── public/
│   │   ├── index.html      # Main HTML file for React app
│   │   └── images/         # Directory for static images
│   │
│   ├── src/
│   │   ├── App.js          # Main React component
│   │   └── ChatBubbles.css # Styles for chat bubbles
│   │
│   └── package.json        # Node.js dependencies
│
├── venv/                   # Python virtual environment (not tracked in git)
│
├── run_app.py              # Script to run the entire application
└── requirements.txt        # Python dependencies for backend
```

### 第 2 步：为前端安装 Node.js 和 npm

在继续之前，请确保您的系统已安装**Node.js**和**npm**（Node 包管理器）。您可以从[`nodejs.org`](https://nodejs.org/)下载它们，然后检查安装情况：

```py
node -v 
npm -v
```

此外，转到`frontend/`目录并安装必要的 Node.js 依赖项：

```py
cd frontend
npm install
```

### 第 3 步：设置后端所需的 Python 库

为了避免您的电脑上出现任何冲突，我建议在根目录`ai-group-chat/`下为应用程序创建一个新的环境：

```py
python -m venv venv # Create a virtual environment and activate it
source venv/bin/activate  # On Windows, use 'venvScriptsactivate'
pip install -r requirements.txt # Install the required Python packages
```

### 第 4 步：运行 Web 应用程序

在运行应用程序之前，请确保**Ollama**应用程序已安装并本地运行。您需要下载您计划使用的 LLM 模型，例如`llama3.1`或任何其他模型。如果您是 Ollama 的新用户，在继续之前请查看这篇**[文章](https://medium.com/@maximejabarian/building-a-local-llms-app-with-streamlit-and-ollama-llama3-phi3-511d519c95fe)**。然后，运行以下命令：

```py
ollama pull <model-name>
```

一旦设置好模型，您就可以使用单个命令运行整个应用程序——前端和后端：

```py
python run_app.py 
```

### 第 5 步：更新角色和头像

1.  **编辑角色形象**：打开位于`backend`目录中的`bots_config.json`文件，然后使用您自己的信息更新角色数组，甚至可以更新模型：

```py
{
  "characters": [
    {
      "name": "Maul",
      "model": "llama3.1",
      "personality": "Calm, calculating, driven by a desire for power and revenge."
    },
    {
      "name": "Yoda",
      "model": "llama3.1",
      "personality": "Wise, cryptic, speaks in reversed syntax."
    }
  ]
}
```

1.  **更新头像**：将您的图像文件放在前端`public/images`目录中。确保图像的命名与您的角色名称一致。例如，对于“Yoda”：

```py
public/images/yoda.png
```

## 使用 React（App.js 文件）构建用户界面

### 1. 角色选择面板

在这个项目中，我选择了 React 而不是 Streamlit 来创建一个更友好和交互式的界面。然而，如果您觉得 Streamlit 更适合您的需求，请随意将后端与 Streamlit 集成，如果您想学习应用程序的完整逻辑而没有任何 React 知识，这将更容易。

用户可以选择最多四个角色进行聊天。以下是`frontend/src/App.js`中的设置方式：

```py
<Box w="200px" bg="gray.800" p={4} color="white">
  {/* Left panel with a width of 200px, dark background, and white text */}

  <Text mb={4} fontSize="xl" fontWeight="bold">Select Characters:</Text>
  {/* Title for the character selection section with extra-large font and bold weight */}

  {/* Display checkbox and Avatar */}
  {botList.map((bot, index) => (
    <Flex key={index} alignItems="center" mb={2}>
      <Checkbox
        isChecked={activeBots.includes(bot.name)}
        onChange={() => toggleBot(bot.name)}
        colorScheme="teal"
      />
      <Avatar
        name={bot.name}
        src={`/images/${bot.name.toLowerCase()}.png`}
        ml={2}
      />
      <Text ml={2}>{bot.name}</Text>
    </Flex>
  ))}
</Box>
```

### 2. 处理用户消息

有效地管理状态至关重要。React 钩子用于管理消息和活动机器人：

```py
const [messages, setMessages] = useState([]); 
// Stores chat messages

const [userMessage, setUserMessage] = useState(""); 
// Holds current user input

const [activeBots, setActiveBots] = useState([]); 
// Tracks selected active bots

const handleSendMessage = () => {
  if (userMessage.trim() === "") return;

  const newMessage = { speaker: "User", text: userMessage };
  setMessages([...messages, newMessage]);
  setUserMessage("");
  // Send message to backend
};
```

### 3. 清晰显示消息

聊天窗口区分用户消息和机器人响应：

```py
<Box className="chat-container">
  {messages.map((msg, index) => (
    <Flex key={index} justify={msg.speaker === "User" ? "flex-end" : "flex-start"} mb={4}>
      {msg.speaker !== "User" &amp;&amp; (
        <Avatar
          name={msg.speaker}
          src={`/images/${msg.speaker.toLowerCase()}.png`}
          mr={2}
        />
      )}
      <Box
        bg={msg.speaker === "User" ? "blue.500" : "gray.200"}
        color={msg.speaker === "User" ? "white" : "black"}
        p={3}
        borderRadius="md"
        maxW="60%"
      >
        <Text>{msg.text}</Text>
      </Box>
    </Flex>
  ))}
</Box>
```

## 使用 FastAPI（backend.py 文件）构建后端

### 1. 定义角色和个性

角色定义在`backend/bots_config.json`文件中，不要给出过长的个性描述，因为根据您使用的 LLM，这可能会减慢响应时间：

```py
{
  "characters": [
    {
      "name": "Maul",
      "model": "llama3.1",
      "personality": "Calm, calculating, driven by a desire for power and revenge."
    },
    {
      "name": "Chewbacca",
      "model": "llama3.1",
      "personality": "Gruff, loyal, communicates through growls and roars."
    },
    {
      "name": "Yoda",
      "model": "llama3.1",
      "personality": "Wise, cryptic, speaks in reversed syntax."
    }
  ]
}
```

### 2. 生成答案

`backend/backend.py`文件负责从 JSON 文件中加载角色配置，为每个角色生成真实的响应，并使用 FastAPI 处理聊天请求。FastAPI 因其速度和简单性而被使用。

1.  **加载配置**：后端读取`bots_config.json`文件以加载角色详情，如名称、模型和个性。

1.  **生成响应**：一个 `build_prompt` 函数根据每个角色的个性和对话历史创建定制的提示，确保响应与角色的特性相符。这也使得角色之间可以相互讨论，而不仅仅是与用户每次都进行交流。

1.  **处理聊天请求**：`/chat` 端点处理用户消息和对话历史，使用适当的 LLM 模型动态生成活跃角色的响应。

```py
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from typing import List, Dict, Any
from llama_index.core.llms import ChatMessage
from llama_index.llms.ollama import Ollama
from typing import Optional
import logging
import json
import os

# configurations are loaded
config_path = os.path.join(os.path.dirname(__file__), 'bots_config.json')
with open(config_path, 'r') as f:
    bot_config = json.load(f)
    characters = bot_config["characters"]

# Dynamically create bot variables
bots = []
for idx, character in enumerate(characters, start=1):
    bots.append({
        "name": character['name'],
        "model": character['model'],
        "personality": character['personality']
    })

logging.basicConfig(level=logging.INFO)

app = FastAPI()

# Set allowed origins for CORS
origins = [
    "http://localhost:3000",  
    "http://127.0.0.1:3000", 
]

# Add CORS middleware to enable React interface requests
app.add_middleware(
    CORSMiddleware,
    allow_origins=origins, 
    allow_credentials=True,
    allow_methods=["*"],  
    allow_headers=["*"],  
)

# Fetches bots and generates LLM response with error handling.
@app.get("/bots")
def get_bots():
    return bots

async def generate_response(model_name: str, prompt: str) -> str:
    """
    Function to generate a response from an Ollama template.
    """
    try:
        llm = Ollama(model=model_name, request_timeout=120.0)
        response = ""

        for r in llm.stream_chat([ChatMessage(role="user", content=prompt)]):
            response += r.delta
        return response.strip()

    except Exception as e:
        logging.error(f"Error with the model {model_name}: {str(e)}")
        raise e

# Generating Authentic Responses
def build_prompt(bot_name: str, personality: str, conversation_history: List[Dict[str, Any]]) -> str:
    """
    Build a prompt for the bot using the full conversation history and its personality.
    """
    prompt = f"You are {bot_name}, {personality}.n"

    for message in conversation_history:
        if 'speaker' in message and 'text' in message:
            speaker = message['speaker']
            text = message['text']
            prompt += f"{speaker} says: '{text}'n"

    prompt += "Respond without using asterisks to indicate actions or non-verbal cues, and in a way that stays true to your personality and reflects a realistic, dynamic conversation as if you were participating in a casual group chat."
    return prompt

class Message(BaseModel):
    text: str
    conversation_history: List[Dict[str, Any]]
    active_bots: Optional[List[str]] = None  # New field for active bots

# Handling Chat Requests
@app.post("/chat")
async def chat(message: Message):
    try:
        user_message = message.text
        conversation_history = message.conversation_history or []
        active_bots = message.active_bots or [bot['name'] for bot in bots]  # Default to all bots if none specified

        # Log the received conversation history
        logging.info(f"Conversation history received: {conversation_history}")

        # **Ensure we add the user's message only once**
        valid_conversation_history = [
            msg for msg in conversation_history
            if isinstance(msg, dict) and "speaker" in msg and "text" in msg
        ]

        # Append the user's message to the conversation history **only once** 
        if not valid_conversation_history or valid_conversation_history[-1]["speaker"] != "User":
            valid_conversation_history.append({"speaker": "User", "text": user_message})

        responses = []
        bot_responses = []

        for bot in bots:
            if bot['name'] not in active_bots:
                continue

            bot_name = bot['name']
            model_name = bot['model']
            personality = bot['personality']

            prompt = build_prompt(bot_name, personality, valid_conversation_history)
            logging.info(f"Prompt generated for {bot_name}: {prompt}")
            bot_response = await generate_response(model_name, prompt)

            bot_responses.append({'speaker': bot_name, 'text': bot_response})
            responses.append({
                "bot": bot_name,
                "response": bot_response
            })

        # Update conversation history with bot responses
        valid_conversation_history.extend(bot_responses)

        # Return responses and updated conversation history if needed
        return {
            "responses": responses,
        }

    except Exception as e:
        logging.error(f"Error processing the request: {str(e)}")
        raise HTTPException(status_code=500, detail=f"Internal server error: {str(e)}")
```

## 高效使用 LLM 的一般技巧

### 1. 了解模型的能力

在将 LLM 集成到你的项目之前，熟悉其优势和局限性。这有助于设定现实的期望并设计有效的提示（Llama3.1, Mistral7, Phi3, Gimini2…）。要了解输入窗口长度如何影响每个模型的质量和延迟，请查看这篇**[文章](https://medium.com/generative-ai/how-to-find-ideal-open-source-llm-for-rag-based-chatbots-2806ebe8618e)**。

### 2. 设计有效的提示

LLM 的输出质量很大程度上取决于提供的提示。花时间完善提示以引发期望的**行为**。考虑以下方面：

+   **清晰度**：明确你期望模型的角色和行为。

+   **上下文**：提供足够的上下文以引导模型的响应。

+   **指令**：使用清晰的指令来塑造输出。

### **3. 优化性能和降低延迟**

LLM 可能资源密集，因此优化性能是关键：

a. **延迟挑战**：随着与多个角色的对话进行，由于聊天历史的增长，延迟往往会增加。为了解决这个问题，可以减少或总结与每个请求一起发送的对话历史，以帮助保持响应性。

b. **机器人消息**：目前，所有机器人消息都仅在所有角色生成响应后显示，这导致延迟。一个更有效的方法是修改前端以在消息准备好后立即显示每个角色的消息。在前端和后端之间实现流机制，以及异步处理，将进一步增强实时交互。

## 结论

你已经成功运行了第一个 AI 群聊应用，使用自定义角色和宇宙，通过 Ollama、React 和 FastAPI，允许用户与多个 AI 驱动的角色互动。我希望这个项目能激发你进一步探索，重新构想新的宇宙！我非常好奇看到你创造了什么，以及你是如何在此基础上扩展的，请在评论中告诉我。如果感兴趣，欢迎联系我进行合作改进！

感谢阅读！

有问题或需要帮助？只需给我发消息——我在这里帮助你！

* * *

## 喜欢这篇文章？这里有几种方式表达你的喜爱：

+   **鼓掌** 50 次——每一次都真的有帮助！👏

+   **关注**我在 Medium 上的账号，并免费订阅以获取我的最新文章。🗞️

+   在**[LinkedIn](https://www.linkedin.com/in/maxime-jabarian/)**上与我建立联系，查看我的项目在**[GitHub](https://github.com/MaximeJabarian)**上，并在**[Twitter](https://x.com/Max_JB_AI)**上保持联系

* * *

## 参考文献

[1] [FastAPI 文档（2023）](https://fastapi.tiangolo.com/)

[2] [React 官方网站（2023）](https://reactjs.org/)

[3] [Chakra UI 文档（2023）](https://chakra-ui.com/)

[4] [Ollama：开放大型语言模型（2023）](https://ollama.ai/)

[5] [LlamaIndex 文档（2023）](https://gpt-index.readthedocs.io/)
