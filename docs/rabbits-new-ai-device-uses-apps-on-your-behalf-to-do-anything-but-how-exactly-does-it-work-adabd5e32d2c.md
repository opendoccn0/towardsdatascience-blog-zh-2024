# Rabbit 的新 AI 设备可以通过使用应用程序为你“做任何事情”——但它究竟是如何工作的？

> 原文：[`towardsdatascience.com/rabbits-new-ai-device-uses-apps-on-your-behalf-to-do-anything-but-how-exactly-does-it-work-adabd5e32d2c`](https://towardsdatascience.com/rabbits-new-ai-device-uses-apps-on-your-behalf-to-do-anything-but-how-exactly-does-it-work-adabd5e32d2c)

![所有图片由作者通过 Midjourney 和 DALL-E 提供](img/629d0024be8af3fcb53ff62c74250f39.png)

所有图片由作者通过 Midjourney 和 DALL-E 提供。

你只需按下一个按钮，说出你的想法。半秒钟后，r1 就会将你的指令转化为行动。如果你不喜欢语音命令，你可以摇晃 r1，屏幕上就会出现键盘。

r1 是由一家名为 Rabbit 的公司推出的一款新的人工智能设备。

它就像一部手机，但又不是手机。它更像是带有 AI 助手的宝可梦图鉴，可以“完成任务”。r1 可以为你预订旅行，更新电子表格，并根据冰箱里的食材推荐食谱。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/Nabil_Alouani_/status/1745925574676086795&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/Nabil_Alouani_/status/1745925574676086795&image=)

“R1 出奇地轻巧，感觉比图片上看起来要好得多，”David Pierce [为 The Verge](https://www.theverge.com/2024/1/9/24030667/rabbit-r1-ai-action-model-price-release-date) 写道。“它的按钮点击感很好，这并不令人惊讶，因为这是来自 Teenage Engineering 的，整个设备握在手里也很舒服。”

好酷，但价格是多少？

$199. 无需订阅。无隐藏费用。

对于一个可以根据英语指令“做任何事情”的设备来说，这并不坏——但它是如何工作的？多亏了 LAM，这是 r1 背后的模型。LAM 代表大型行动模型，它是 Rabbit 人工智能秀的主角。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2F22wlLy7hKP4%3Fstart%3D36%26feature%3Doembed%26start%3D36&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D22wlLy7hKP4&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2F22wlLy7hKP4%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2F22wlLy7hKP4%3Fstart%3D36%26feature%3Doembed%26start%3D36&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D22wlLy7hKP4&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2F22wlLy7hKP4%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

* * *

## 什么是大型行动模型？

LAM 通过模仿将人类意图转化为行动。你向 LAM 展示一个特定的工作流程，它就会学习如何复制它。无需重复；一次操作即可。

> “我们开发了一个系统，可以推断和**在计算机应用程序上模拟人类行为**，可靠且快速地执行这些行为，非常适合部署在各种 AI 助手和操作系统[……]
> 
> 由**神经符号编程的最新进展**所推动，LAM 允许直接模拟各种应用程序的结构以及在其上执行的用户操作，**无需过渡表示，如文本**。[……]
> 
> 我们希望我们的努力能够帮助塑造**下一代自然语言驱动的消费者体验**。”
> 
> +   [Rabbit 的网站](https://www.rabbit.tech/research) [作者强调]。

在搜索栏中无需输入。无需点击。无需在标签页之间切换。LAM 会代表你完成这些操作。

“哦，这只是一个连接到多个 [API](https://en.wikipedia.org/wiki/API) 的应用程序，”你可能这么想，但你错了。LAM 使用 [UI](https://en.wikipedia.org/wiki/User_interface) 就像我们人类一样。“好吧，但，这有什么大不了的？”你可能问。

因为如果一个 AI 模型可以适应任何用户界面，它就可以做**任何事情**。

想象一下你五岁。是睡觉时间了，你的母亲坐在你旁边。她建议故事时间。你有两个选择。

1.  **你可以阅读一本书**：在这种情况下，这本书是一个 UI，允许你访问特定的故事。

1.  **你的母亲可以给你讲故事**：在这种情况下，你的母亲是一个 API，将你连接到特定故事的 内容。

如果你选择 API，你可以访问额外的功能，包括舒缓的声音、问答环节以及像“SPLASH”和“BOOM”这样的特殊音效。

这些额外功能并非免费。你必须遵守 API 设定的某些规则。例如，你的母亲可以要求你吃蔬菜以解锁故事时间。她也可以限制“重放”次数。

不同的 API？不同的规则。你的祖父可能要求你打扫房间，而你年长的姐姐可能要求你分享你的甜点。

如果你选择 UI（即书籍），你将拥有更少的功能，但更多灵活性。你可以设定速度并重复阅读故事。此外，“规则”简单明了，在书籍之间几乎不会改变。

简而言之，每个 API 都提供更多选项，但需要独特的规则集。UIs 功能较少，但提供更多自由和稳定性——它们在应用程序之间看起来相似。

类似 ChatGPT 的 AI 助手使用 API 来访问额外的功能，例如使用 DALL-E 进行图像生成和使用 Bing 进行网页浏览。然而，如果插件更改了它们的 API 规则，你将失去这些额外功能。

LAM 以不同的方式做事。它不使用中介，而是直接访问应用程序。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/Nabil_Alouani_/status/1745195708469203283&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/Nabil_Alouani_/status/1745195708469203283&image=)

并且是的，用户界面也会进化，但这种情况很少发生，因为应用程序不想打扰用户。此外，你可以通过试错快速猜测 UI 更新。相比之下，API 更新需要技术适应。

等等，你如何启用 LAM 使用应用程序？

你使用一个名为 Rabbit Hole 的网页门户。

Rabbit Hole 允许你选择 LAM 想要访问的应用程序。不用担心，LAM 不会存储你的登录数据；你的 ID 和密码仍然在应用程序一侧。同时，LAM 代表你行事，并对每个重要步骤请求确认。

Rabbit 已经在最流行的应用程序上训练了他们的模型，但你也可以教 LAM 新的动作。

例如，在 r1 演示中，Rabbit CEO Jessie Lyu 向 LAM 展示了如何在 Discord 上使用 Midjourney 生成一只可爱狗的图片。Jesse 随后要求 LAM 模仿相同的流程，但不是狗，而是要求一张兔子的图片。LAM 就这样做了。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2Fmw8O-nS75hM%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3Dmw8O-nS75hM&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2Fmw8O-nS75hM%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2Fmw8O-nS75hM%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3Dmw8O-nS75hM&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2Fmw8O-nS75hM%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

问题是：这一切如何在 200 美元的设备上实现？

* * *

## LAM 是否在 r1 设备内部？

Rabbit 没有透露他们的秘密配方，但他们给出了三个地方的提示——他们的演示、他们的网站和一篇技术博客。

到目前为止，这里是最重要的线索：

+   一次性支付 200 美元，无需订阅；

+   500 毫秒的快速响应时间（半秒）；

+   专注于神经符号编程（一种说法是算法）；

+   计算机视觉；

+   语音转文本和文本转语音；

+   自然语言界面（如 LLMs）。

前两个提示误导了成千上万的人。他们以为模型在 r1 设备上本地运行，因为没有订阅。

这意味着小巧的橙色 Pokédex 将托管一个强大的模型——除了强大的模型需要大量的存储和计算能力。换句话说，很难将“做任何事情”的功能压缩到智能手机一半大小的设备中。

在云端托管 LAM – 或者至少其一部分 – 要容易得多，这是一个兔子本人也在其网站上确认的假设。

> "我们相信，在终端用户手中实现智能是可行的**而不需要强大的客户端计算能力**。
> 
> 通过谨慎且安全地将大部分计算任务**卸载到数据中心**，我们打开了大量性能和成本优化的机会，使得前沿的交互式 AI 体验变得极为经济实惠。
> 
> **虽然神经符号 LAM 在云端运行，**但与之交互的硬件设备不需要昂贵且体积庞大的处理器**，**非常环保，并且功耗很低**。"
> 
> 随着与 LAM 相关的工作负载不断整合，**我们展望了一条专门构建服务器端和边缘芯片的道路**。
> 
> –[兔子的网站](https://www.rabbit.tech/research) [作者强调].

另一个线索是之前提到的 [David Pierce](https://www.theverge.com/authors/david-pierce) 的一句话。

"我在兔子的发布会后花了几分钟时间与 R1 交流，这是一件令人印象深刻的硬件产品，"[大卫说](https://www.theverge.com/2024/1/9/24030667/rabbit-r1-ai-action-model-price-release-date)。 "实际上只有一台设备（吕的）是可用的，而且即使那样，**也由于酒店 Wi-Fi 不稳定而无法发挥太多作用**。" [作者强调].

我们可以推断出，大部分，如果不是全部，的重负载都在基于云的模型中完成。这意味着 r1 通过 API 可以访问 LAM。

你可以说 r1 使用一个 API 来替代所有其他 API。

然而，关于 r1 的工作方式仍存在一些灰色地带。为了进一步解释，让我们将 r1 的堆栈分解成组件，并探索每个组件的作用。

* * *

## r1 = 本地 UI + (通过 API 的 LAM)

这个混乱的方程式意味着 r1 是一个连接到 LAM 的用户界面设备，通过互联网进行连接。

这就是为什么人们争论说 r1 可能“只是一个应用”而不是一个设备。从理论上讲，你可以构建一个能够完成 r1 所能做的一切的应用。

在这种情况下，你不需要专用设备，也不需要 Rabbit OS。Rabbit OS 是一个定制的操作系统，专门为连接 r1 到 LAM 而构建。

<iframe src="[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/WillHobick/status/1745569486055367138&image`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/WillHobick/status/1745569486055367138&image)" title="这是一个假版的 r1，*不能*在你的其他应用上执行操作。它只是“r1 作为应用”这一想法的示意图。" height="281" width="500">

如果 r1 只是一个托管在可爱的小设备上的“包装应用”，它的工作方式将与 ChatGPT 非常相似。每次你提问时，你都会在强大的模型上运行一个推理。推理是一个比较复杂的说法，意思是“让你的模型回答一个问题。”

你的模型生成的每个答案都需要计算资源，因此需要金钱。你可以争辩说，如今推理成本微不足道，但如果有成千上万的用户，费用可能会使公司陷入破产。

这就是为什么 OpenAI 限制了每个用户的每日使用量，即使是那些支付订阅费的用户。

同样，你从 r1 请求的每条指令都会给 Rabbit 带来一小笔费用。假设与 GPT-4 相同的定价，200 美元可以覆盖一到三年的 r1 使用。

这个计算假设每天有 10 次使用实例，每次由 3 次交互组成。虽然这个假设远不准确，但它提供了一个财务权衡的一般概念。

如果你还包括硬件成本，那么在每位用户成为 Rabbit 的运营成本之前，你只剩下不到两年的使用时间。

Rabbit 可能会认为这是一个积极的交易，因为他们可以用初始销售的收入来改进他们的产品并销售新版本。他们还可以希望推理成本会随着时间的推移而降低。

然而，故事还没有结束。另一个技术技巧可以使 Rabbit 的财务交易更加有利。

* * *

## r1 = 本地*(小型 LLM + 文本语音 + UI) + (通过 API 的 LAM)

r1 设备上可能托管着小型模型——一个小型微调的 LLM、一个文本到语音模型（TTS）和一个语音到文本模型（STT）。

**这些模型会快速生成中间响应给用户。**

当你要求 LAM 为食谱订购缺失的食材时，模型需要半秒钟才能说“让我看看。”这是本地 LLM 和语音转换模型制定即时响应。

同时，r1 通过在线 API 向 LAM 发送查询。从那里，LAM 接管，分析情况，并通过配送应用订购缺失的杂货。

同样，如果你说，“告诉我苹果的股价”，r1 的本地模型会回应：“正在搜索股价。”同时，r1 通过 LAM 运行查询以在网络上寻找答案。

最终的响应随后在屏幕上显示，并通过本地文本到语音模型大声读出。

这可以解释 r1 l 如何在 500 毫秒内对提示做出响应。**本地模型还可以通过提示工程优化发送给在线 LAM 模型的查询，以降低成本。**

在 r1 上运行的小型本地 LLM 的另一个优点是将简单对话转化为“免费功能”。

如果你向 r1 请求笑话、通用定义或拼写检查，本地 LLM 就足够了。从 Rabbit 的角度来看，他们提供了有用的服务，而没有额外花费金钱。

然后，每当你提出复杂问题时，LAM 就会接管。

说到这里，我们还没有解释 LAM 的主要功能。

* * *

## LAM 是如何执行操作的？

答案可能是一个名为 Robotic Process Automation 或[RPA](https://www.uipath.com/rpa/robotic-process-automation)的技术解决方案。

RPA 就像录制宏一样。您打开像 Microsoft Excel 这样的应用程序，按下“录制”按钮，然后执行一系列操作。程序会学习以相同的顺序模仿相同的操作——一旦您“保存”宏，您就可以随时“播放”它。

注意，RPA 可以模拟跨不同应用程序的任务。

例如，我的团队使用 RPA 从一系列应用程序中提取信息。我们不是进行单个搜索查询，而是使用一个 RPA 机器人导航不同的用户界面，以优雅的表格形式导出所需数据。

RPA 在处理枯燥重复的任务时表现得非常出色，但它几乎没有灵活性。如果其中一个用户界面改变了布局，机器人就会失败：它会点击错误的按钮或在错误的字段中提交数据。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FZcrYsE3jWvM%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DZcrYsE3jWvM&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FZcrYsE3jWvM%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FZcrYsE3jWvM%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DZcrYsE3jWvM&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FZcrYsE3jWvM%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

兔子可能投资了神经符号编程来解决灵活性问题。换句话说，他们编写了代码来设计 RPA 的灵活版本。

看看，在经典的 RPA 中，您无法预订不同日期的行程。这是因为 RPA 严格地按照您记录的任务进行复制——日期被硬编码到任务中。

使用 LAM，您可以更改日期、地点和访客数量。您还可以勾选早餐选项并向房东发送消息。

为了简单起见，让我们称这种技术为“灵活 RPA”。

灵活 RPA 是兔子能够负担得起不花大价钱构建人工智能助手的根本原因。大部分的智能都是算法性的——而算法执行起来很便宜。

* * *

## “LAM”中有一个 LLM。

r1 设备内部是否有一个小 LLM 仍有待讨论。但您可以 100%确信云托管的 LAM 附带了一个强大的大型语言模型。想想 GPT-3.5 这样的东西。

LAM 内部的 LLM 负责文本生成并将任务分配给 LAM 的其他组件。想象一下，它就像一个经理，负责所有谈话并将工作委托给不同的团队。

即使是一个不太强大的模型也能做到这一点，因为“生成性”不是 LAM 的首要任务。在语言方面，LAM 的关键特性是信息检索。

这就是为什么 LAM 必须配备良好的 RAG。

RAG 是检索增强生成的缩写。它是一个框架，允许 LLM（现在也包括 LAM）搜索相关信息以生成更好的答案。RAG 提高了准确性和上下文意识。

使用 RAG，你可以解锁“通过网络搜索查找答案”和“从研究论文中提取引言”等功能。

RAG 框架对于 LAM 特别有用，因为它：

1.  它允许集成外部信息。

1.  它通过从自然语言指令中检索关键数字和参数来帮助计算。

1.  将生成的答案置于相关上下文中。

1.  它通过使用过去的对话作为数据源来增强“记忆”。

1.  通过与可靠来源交叉检查输入来提高准确性。

***

## 让我们不要忘记计算机视觉

LAM 可以通过计算机视觉（CV）模块分析图像。目前尚不清楚它是作用于静态图片还是连续的视频流。

无论哪种方式，视觉都是一项繁重的计算，应该在云端进行。因此，可以安全地假设你只能在 r1 在线时执行“图像/视频查询”。

就像股价的例子一样，本地 LLM 在半秒内做出回应：“让我看看。”同时，云托管的 LAM 分析图像并做出相应的回应。

***

## LAM 简而言之

> LAM = LLM（具有良好的 RAG）+ 计算机视觉 + 灵活的 RPA（模拟人类用户）。

所有深度学习模型（LLMs、文本语音模型和计算机视觉）仅仅是接口。它们将自然语言转换为参数，这些参数被输入到类似 RPA 的软件中以执行操作。

繁重的计算工作由“常规软件”完成，这种软件比深度学习模型便宜得多。

![图片](img/5c05d257ca5dd058b249771c4cb56ddb.png)

***

## 为什么 Rabbit 做得正确？

他们考虑的是普通用户。他们不是为商业主和科研实验室建造 r1 来给人留下深刻印象。他们既建造了模型也建造了设备，为行人——那些不关心 AI 基准和模型参数数量的人——提供服务。

“我们的使命是创造最简单的计算机，”Rabbit 首席执行官 Jesse Lyu[说](https://www.youtube.com/watch?v=22wlLy7hKP4&ab_channel=rabbit)，“如此直观，以至于你不需要学习如何使用它。”

[链接](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//twitter.com/jessechenglyu/status/1746256834783326544&image=)

此外，Rabbit 既重视你的时间也重视你的隐私。该模型不会存储你的个人数据。而且与智能手机不同，r1 希望你在无意识地滚动时花费更少的时间。

换句话说，Rabbit 并不是在追求你的注意力。

当然，即将推出的宝可梦图鉴不会取代你的智能手机，但它已经促使大型科技公司进行创新。预计谷歌、苹果和亚马逊将推出他们智能扬声器和人工智能助手的更新版本。

无论接下来发生什么，用户都将受益，因为游戏正在从浪费时间转变为节省时间。

## 从兔子那里偷取的快速课程

无论你在数据、软件还是网页设计方面工作，你都在服务用户——所有用户都在寻求相同的东西。

简洁、高效和优雅。

产品不仅仅是技术解决方案。它们也是增强并与你用户日常生活产生共鸣的体验。

+   建立产品是为了给客户留下深刻印象，而不是给同事和竞争对手。

+   结合现有技术来创造新的技术。

+   最小化计算成本；最大化实用性。

+   即使你知道你会输，也要挑战现状。这就是推动创新的方式。

+   寻找与你的价值观相符的合作伙伴。

+   让它变得有用。

+   让它变得可爱。

+   让它变得有趣。

* * *

## 保持联系？

你可以通过**[订阅以获取电子邮件通知](https://nabil-alouani.medium.com/subscribe).**微笑也有效。

> **[想要在我的邮箱中收到我的独家 Medium 文章？点击下方一键订阅👇** _ 想要在我的邮箱中收到我的独家 Medium 文章？点击下方一键订阅👇 我每周发布关于 AI / LLM 的故事…nabil-alouani.medium.com](https://nabil-alouani.medium.com/subscribe)**

我也在**[领英](https://www.linkedin.com/in/nabil-alouani/)**和**[X](https://twitter.com/Nabil_Alouani_)**上活跃，并回复每一条信息。

对于提示工程（Prompt Engineering）的咨询，请通过以下邮箱联系我：**[邮箱地址.****
