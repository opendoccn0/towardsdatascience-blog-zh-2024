# 为（大量）乐趣和（一点）利润创建 OpenAI GPTs

> 原文：[`towardsdatascience.com/creating-openai-gpts-for-lots-of-fun-and-a-little-profit-331471490ccf`](https://towardsdatascience.com/creating-openai-gpts-for-lots-of-fun-and-a-little-profit-331471490ccf)

![自定义 GPTs，使用 AI 图像创建程序 DALL-E 3 创建的图像，并由作者编辑](img/62fab95752f1b313f6bd1aa2872a22af.png)

**自定义 GPTs**，使用 AI 图像创建程序 DALL-E 3 创建的图像，并由作者编辑

OpenAI 在 2023 年 11 月 6 日的 [DevDay 会议](https://devday.openai.com/) 上宣布了让客户构建他们自己的 "GPTs" 的意图。那天，他们在 [相应的博客](https://openai.com/blog/introducing-gpts) 上说了以下内容。

> 我们正在推出可以创建用于特定目的的 ChatGPT 定制版本，称为 GPTs。GPTs 是任何人创建定制版 ChatGPT 的新方法，使其在日常生活中的特定任务、工作中或家中更有帮助，然后与他人分享这个创作。例如，GPTs 可以帮助你学习任何桌面游戏的规则，帮助教你的孩子数学，或者设计贴纸。 – OpenAI

创建 ChatGPT 的定制版本听起来很棒。但有一个注意事项：你必须拥有 GPT Plus 或企业账户才能使用新的 GPT。费用从每月 20 美元起。然而，如果其他 GPT Plus 用户与你的定制 GPT 互动，OpenAI 会根据用户互动的数量支付给你一小笔版税。

## 创建自定义 GPTs

我在上个月尝试了定制版的 GPT，以了解该系统的优势和局限性。我创建了一个名为 [RobGon 对话助手](https://chat.openai.com/g/g-DI97m2tie-robgon-dialog-writer) 的创意写作聊天机器人，它建议基于公共领域文学的新对话。我还创建了两个版本的聊天机器人，用于根据公共领域的歌曲生成音乐和弦进行。第一个版本是 [RobGon 和弦作曲家](https://chat.openai.com/g/g-vhOw6CxJK-robgon-chord-composer)，它从简单的文本文件中加载相关的歌曲数据。第二个版本是 [RobGon 和弦作曲家 Presto](https://chat.openai.com/g/g-XqMjnLJ2N-robgon-chord-composer-presto)，它通过我编写的自定义服务获取歌曲数据。

### 检索增强生成

大型语言模型（LLMs），如 ChatGPT，在回答用户问题之前能够访问外部数据时通常表现更好。这种技术被称为检索增强生成（RAG）[1]。RAG 系统不仅依赖于 LLM 的内部记忆，还可以找到并注入可能帮助语言模型处理用户查询的相关文本数据。

这些检索系统可以以不同的方式工作。一种方法是基于用户的查询使用语义文本搜索，在先前索引的数据库中找到任何相关材料 [2]。另一种方法是通过运行 LLM 来构建查询，通过 API 获取相关信息。这两种类型的 RAG 系统都适用于自定义 GPT。我尝试了这两种方法，如以下章节中解释的我的和弦创作 GPT。

下面是一个展示我所有三个自定义 GPT 组件的图解。

![自定义 GPT 的组件和数据流，作者图解](img/48234423d37208b01927314d3e6762e3.png)

**自定义 GPT 的组件和数据流**，作者图解

对于右上角的对话助手来说，这很简单。我创建了一个系统提示，鼓励 GPT 系统利用公有领域的文学作品来帮助用户编写新的对话。我不传递外部数据。语言模型使用其内置的内存进行参考。

我利用增强的 Wikifonia Leadsheet 数据集 (OpenEWLD) 为两个和弦创作聊天机器人。这是一个包含 500 首公有领域歌曲的和弦、旋律和元数据的数据库。歌曲以 [MusicXML](https://www.w3.org/2021/06/musicxml40/) 格式存储，我将其转换为更简单的音乐文本格式，称为 [ABC 符号](https://abcnotation.com/)。我使用 GPT-3.5 Turbo 获取歌曲的流派和风格，并将数据保存为文本和逗号分隔值 (CSV) 格式。

第一个和弦创作器使用 OpenAI 内置的 GPT 文本检索系统来查找相关数据，并有一个系统来回答用户问题。这种数据类型在 GPT 系统中被称为“知识”。第二个和弦创作器调用我创建的定制 Flask 服务来搜索相关数据以帮助回答问题。这种检索方法在系统中被称为“动作”。这些创作器有独特的系统提示来引导语言模型准确、有帮助地回答用户问题。第二个和弦创作器还使用该服务生成可播放的 MIDI 文件，以听和弦进行的声音。

## 创建用于创意写作的 GPT

创建一个简单的 GPT 很容易。不需要编程。OpenAI 为创建 GPT 制作出一个出色的对话用户界面。我只是回答了几个问题，测试、改进并发布它。

如上所述，自定义 GPT 仅适用于 ChatGPT Plus 订阅，每月费用为 20 美元。作为好处，升级还可以访问额外的功能，如 GPT-4、GPT-4 Vision 和 DALL-E 3。

### 创建我的第一个 GPT

下面是我创建第一个自定义 GPT 的步骤。

![](img/21b55b72bd1b34738e220ac5dd01b8a0.png)![创建 GPT 的用户界面，作者截图](img/8b74e5f54ad25682039a18eaef87ea36.png)

**创建 GPT 的用户界面**，作者截图

我登录了我的 ChatGPT Plus 账户，并在屏幕左上角的**探索 GPTs**按钮和右上角的**创建**按钮上点击，如上图所示。

![GPT Builder 屏幕截图，作者截图](img/8821536af13844270b5e4ffb09e94f62.png)

**GPT Builder 屏幕截图**，作者截图

点击创建按钮将我带到 GPT Builder 屏幕，我在那里完成了所有工作。屏幕的左侧显示了两种模式，**创建**和**配置**。右侧显示了 GPT 进度的实时预览。

创建 GPT 的详细说明[在此](https://help.openai.com/en/articles/8554397-creating-a-gpt)。

### 使用 GPT Builder 进行工作

我使用创建模式创建了第一个 GPT，即对话界面。我将展示我与 GPT Builder 的完整对话，然后之后添加我的评论。

> *Rob: 创建一个创意写作助手，它将借鉴公共领域的对话来帮助用户创作新材料。*
> 
> *GPT Builder:* 如何称呼它为文学伴侣？这对你来说合适吗？
> 
> *Rob: 称它为 RobGon 对话助手*
> 
> *GPT Builder:* 这是我为 RobGon 对话助手创建的个人资料图片，以羽毛笔和一本书的手绘风格为特色。您喜欢吗，或者您希望做任何修改？

![RobGon 对话助手的初始个人资料图片，使用 AI 图像生成程序 DALL-E 3 创建的图像](img/a923e89e13e2aeb2ec4acc0bc788e829.png)

**RobGon 对话助手的初始个人资料图片**，使用 AI 图像生成程序 DALL-E 3 创建的图像，作者

> *Rob: 显示带有鲜艳颜色和粗黑轮廓的项目。没有灯泡，但上方显示红色、绿色和蓝色的文字气球，下方是一本书和羽毛笔。*
> 
> *GPT Builder:* 我已根据您的指示更新了个人资料图片，强调鲜艳的颜色和粗黑轮廓，上面有红色、绿色和蓝色的文字气球，上方是一本书和羽毛笔，全部采用波普艺术风格。您觉得这怎么样？

![使用作者创建的 AI 图像生成程序 DALL-E 3 创建的图像](img/6d1b0f7bc22c10a9b95e95a2dd81f0d6.png)

使用 AI 图像生成程序 DALL-E 3 创建的图像，作者

> *Rob: 太棒了！*
> 
> *GPT Builder:* 太棒了！现在，让我们完善 RobGon 对话助手如何最好地为您服务。您希望它关注哪种对话或文学作品，或者它应该如何与您互动，以使您的写作过程更顺畅？
> 
> *Rob: 用户应描述他们的角色以及他们试图表达的内容。你应该回忆一些公共领域的相关作品，以激发新角色如何互动。提供你借鉴的任何作品的参考，包括标题和作者。*
> 
> *GPT Builder:* 我已经更新了说明，以便更好地满足您的需求。现在，当您描述您的角色及其意图的对话时，RobGon 对话助手将借鉴相关的公共领域作品来启发您的角色如何互动，并为每个建议提供带有标题和作者的参考。

![](img/de563b709c10645189aa6eecff1e30de.png)

我稍微测试了一下，发现它工作得足够好。关于这一点，我稍后会详细介绍。然后，我通过点击**保存**按钮发布了 GPT，选择发布给**所有人**，选择**写作**类别，并点击**确认**。

我发现与 GPT Builder 的对话进行得非常顺利。尽管我不喜欢它为我新 GPT 提出的名字建议，也不喜欢它使用 DALL-E 3 创建的初始图像，但它很快就接受了我的修改并产生了良好的结果。

当它问我系统应该如何工作时，它收集了系统提示所需的内容，这些内容我可以在**设置**标签页下的**说明**中找到。以下是它根据我们的互动构建的提示。

> ***说明：*** RobGon 对话助手专门帮助用户通过从公共领域文学中汲取灵感来创建新的对话。当用户描述他们的角色及其意图的互动时，我会回忆相关的作品来启发新角色可能如何互动，并为这些作品提供带有标题和作者的参考。我的目标是丰富用户的创意写作，通过整合古典对话的深度和多样性，根据描述的角色个性、场景和主题定制建议。我确保所有建议都保持合法可分享，并明确归功于原始作者，用真实性和历史丰富性增强用户的写作。

这些说明似乎捕捉到了我对助手的意图。有趣的是，系统以第一人称编写了说明，这在我从头开始编写系统提示时通常不会这么做。这个机器人似乎很有信心它能确保引用的材料将是“合法可分享的”。因为机器人没有连接到外部来源来检查这一点，所以它似乎夸大了它能做的事情。

我不喜欢它提供的四个“对话开头”：

+   *帮助我创作一个历史场景的对话。*

+   *建议一个经典文学中的浪漫对话。*

+   *提供神秘场景的对话。*

+   *提供一个 19 世纪的机智对话示例。*

我打算让 GPT 从旧公共领域作品中汲取新对话，为当前作品注入新内容。这些示例没有展示这一点。

我有两个选项来纠正这一点。我可以选择手动输入新的对话开头，这我可以在**配置**标签页上做到，或者使用**创建**标签页上的对话编辑器。我选择了后者。

> *GPT Builder:* 欢迎回来！RobGon 对话助手应该做得更好吗？有什么需要改变的地方？
> 
> *Rob: 调整对话开头，以展示为当前设置编写新对话的示例。不要提及任何过时的内容。*
> 
> *GPT Builder:* 我已更新对话开头，以专注于为现代背景创建新的对话，避免提及过时的主题。您还有其他需要调整的吗？

这很简单。以下是更新的对话开头。

+   *为在大型超市购物的情侣编写对话。*

+   *写两个侦探之间的对话。*

+   *在虚拟现实游戏中编写对话。*

+   *生成一次长途旅行的对话。*

这些看起来要好得多。没有更多过时的引用，而且它包含了一些当代的引用，比如大型超市和虚拟现实游戏。

使用 GPT Builder 的完整说明[在此](https://help.openai.com/en/articles/8770868-gpt-builder)。

### 运行对话助手

运行新的 GPT 很简单。只需从左侧的固定 GPT 列表中选择它，并给出一个提示。例如，以下是第一个对话开头的摘录。

> *Rob: 为在大型超市购物的情侣编写对话。*
> 
> *RobGon 对话助手:* 受经典互动启发的现代改编，想象一对情侣，Alex 和 Jamie，在宽敞的大型超市的通道中穿梭。他们的互动可以从简·奥斯汀的《傲慢与偏见》中伊丽莎白·班纳特和达西先生的机智对话中汲取灵感，混合着路易莎·梅·奥尔科特的《小妇人》中乔·马奇和教授贝赫之间的实用性和伙伴关系。然而，对话将根植于当代背景，反映一起在大零售空间中导航的怪癖。
> 
> Alex: (举起一包巨大的卫生纸) “我们真的需要这么多吗？我们的公寓可不是仓库。”
> 
> Jamie: (笑着) “这叫经济实惠，亲爱的。而且，它不会过期。嘿，把它看作是一种锻炼设备。谁还需要哑铃？”
> 
> Alex: “对了，没有什么比一箱二十四包的两层卫生纸更能说明‘家庭健身房’了。”
> 
> （他们继续前进，Jamie 推着购物车，Alex 在手机上翻阅着清单。）
> 
> …
> 
> 这个对话捕捉了现代情侣互动的本质——轻松愉快、充满爱意，并扎根于日常生活的现实，就像启发他们的文学情侣一样，但针对大型超市的独特环境进行了调整。

这相当不错，尽管《傲慢与偏见》和《小妇人》并不是经典文学中的深层次作品。然而，我确实喜欢它们对现代背景的改编。请注意，这读起来更像是一个带有场景指示的剧本，而不是文学作品。当然，作家可以随心所欲地使用它，并将其融入自己的写作风格。如果您想查看完整的对话，可以[在此](https://github.com/robgon-art/custom-gpts/blob/main/dialog%20in%20a%20big-box%20store.md)阅读。

下面的链接允许你尝试我的新 GPT。免责声明：如果你使用我的任何自定义 GPTs，我将从 OpenAI 获得一小笔佣金，而不会对你造成任何费用。

> [**ChatGPT – RobGon 对话助手**](https://chat.openai.com/g/g-OlHp31UAL-robgon-dialog-assistant)

## 创建用于创作音乐和弦的 GPTs

对于我下一组 GPTs，我从包含公共领域歌曲旋律、和弦和元数据的 OpenEWLD 数据集开始。我之前在 Medium 上的 [AI-tunes](https://towardsdatascience.com/ai-tunes-creating-new-songs-with-artificial-intelligence-4fb383218146) 项目中使用了这个数据集。

在 [Google Colab](https://colab.research.google.com/github/robgon-art/custom-gpts/blob/main/RobGon_Chord_Composer_ABC_Song_Analysis.ipynb) 中工作，我下载了数据集，并使用 Wim Vree 的 [转换工具](https://wim.vree.org/svgParse/xml2abc.html) 将 MuscXML 格式的歌曲转换为 ABC 符号。

### 和弦的 ABC 符号

下面是数据集中的一首示例歌曲的 ABC 符号，由 Harry Warren 演唱的 "We’re In The Money"。

```py
X:1
T:We're In The Money
C:Harry Warren
M:2/2
K:C
"C" z E G3/2 E/ |"Dm7" F"G7" G3 |"C" z E G3/2 E/ |"Dm7" F"G7" G3 
"C" z e"C+" e3/2 c/ | %5 | "F" d c d"Ab7" c |"C" e c"Dm7" c"G7" d
"C" c2 z2 |"C" z E G3/2 E/ |"Dm7" F"G7" G3 | %10
"C" z E G3/2 E/ |"Dm7" F"G7" G3 |$"C" z e"C+" e3/2 c/
"F" d c d"Ab7" c |"C" e c"Dm7" c"G7" d | %15
"C" c2 z2 |"C" c2 z2 |$ z"Cmaj7" e d/c/B/A/ |"Cmaj7" B B z/ c A/
"Cmaj7" B B2 c |"Cmaj7" B4 |$ %21
"Cmaj7" z e d/c/B/A/ |"Cmaj7" B B z/ B B/ |"Bb" _B B"A7" A A
"Ab7" _A A"G7" G z |$ %25 | "C" z E G3/2 E/ |"Dm7" F"G7" G3
"C" z E G3/2 E/ |"Dm7" F"G7" G3 |$"C" z e"C+" e3/2 c/ | %30
"F" d c d"Ab7" c |"C" e c2"G7" d |"C" c3 z | %33
```

你可以看到 ABC 符号相当简洁。X 是歌曲编号，T 是标题，C 是作曲家，M 是节拍，K 是音乐调性。接下来是引号内的和弦和没有引号的旋律。小节定义了歌曲的节拍。百分号后面的数字表示小节编号。

我对这个项目只感兴趣和弦，所以我编写了一些 Python 代码来提取并保留和弦。以下是同一首歌曲的简化版本。

```py
X:1
T:We're In The Money
C:Harry Warren
M:2/2
K:C
||C|Dm7 G7|C|Dm7 G7|C C+|F Ab7|C Dm7 G7|C|C|
|Cmaj7|Cmaj7|Cmaj7|Cmaj7|Cmaj7|Cmaj7|Bb A7|Ab7 G7|
|C|Dm7 G7|C|Dm7 G7|C C+|F Ab7|C G7|C|
```

### 生成歌曲元数据

为了方便我的聊天机器人检索歌曲，我使用 GPT-3.5-turbo 为每首歌曲生成带有流派和风格的元数据。以下是我创建元数据时使用的提示。

```py
Given this song in ABC format, create lists for genres and styles.
{abc_content}
Return with:
genres: <comma-separated list of genres>
styles: <comma-separated list of styles>
```

其中 {abc_content} 被替换为 ABC 符号中的歌曲。以下是 "We’re in the Money" 的结果。

```py
genres: jazz, musical
styles: big band, swing
```

这些结果准确无误，因为这首曲子来自一部名为“1933 年的淘金者”的音乐电影，并且是一首摇摆时代的爵士乐歌曲。OpenEWLD 数据集中的歌曲相当知名，所以 GPT-3.5-turbo 没有困难地从其数字记忆中背诵出元数据。

然后，我将数据以纯文本和 CSV 格式保存，以便用于新的 GPTs。

### 设置新的 GPT

为了设置和弦创作 GPTs，我遵循了上面提到的创意写作配方。下面是新 GPT 的样子。

![](img/ad1d9f74a111904b5bbe1622f8c0357d.png)

自动配置系统很好地创建了一个个人资料图片、系统提示和起始对话。

### 添加知识

我需要的额外步骤仅仅是上传包含歌曲信息的文本文件作为知识，并在系统提示中添加一行说明如何使用它。

![](img/6aeeac36d6ac589830b060a2a40d2fa0.png)

我使用 GPT Builder 屏幕的 **配置** 选项卡中的 **上传文件** 按钮将 publice_domain_songs.txt 文件添加到系统中。

每个 GPT 可以有最多 20 个文件。每个文件的大小最多为 512 MB。当你上传文件时，系统将文本拆分为块并创建语义嵌入，以便在需要时召回文本块以帮助回答问题。

我还向系统提示中添加了这一行，以确保系统知道如何使用数据文件。

> 在回答请求之前先搜索相关知识。如果进阶建议来自数据集，请列出歌曲标题和作曲家。

关于 GPT 知识功能的更多信息请[在此](https://help.openai.com/en/articles/8843948-knowledge-in-gpts)查看。

### 运行和弦作曲器

![RobGon 和弦作曲器，作者截图](img/27249f17764ea525bc57ad616efa1442.png)

**RobGon 和弦作曲器**，作者截图

上面的截图显示系统似乎运行良好。我要求它为情歌建议和弦进行，它提出了 Leo Friedman 的音乐和 Beth Slater Whitson 的歌词的“Let Me Call You Sweetheart”副歌和弦变体。作为参考，以下是原始的和弦进行。

```py
C                                    F    A7   D7
Let me call you "Sweetheart," I'm in love with you.

G7                               C    Cdim G7
Let me hear you whisper that you love me   too.
```

你可以看到机器人建议的进行与建议的进行相似，但并不相同。

```py
C - C7 - F - A7 - D7 - G7 - C
```

它添加了一个 C7，这是可以的，但它没有显示短语结尾的 Cdim G7 部分。主要区别在于和弦的持续时间，在建议的和弦进行中显示为等时间。然而，一个人类作曲家可以与这个新的进行合作，并找出如何调整时间以适应他们的需求。

## 扩展和弦作曲器

在我的第三个项目中，我将和弦作曲器 GPT 扩展到调用自定义服务以获取参考作品。我还添加了下载 MIDI 文件的功能，以便用户可以听到新的和弦进行。我称这个版本为 RobGon 和弦作曲器 Presto。以下是一个系统组件图。

![RobGon 和弦作曲器 Presto 的组件和数据流，作者制图](img/abe924747c83cfb6d92db3bb114aa115.png)

**RobGon 和弦作曲器 Presto 的组件和数据流**，作者制图

与上面描述的和弦作曲器类似，我从 OpenEWLD 数据集中的公有领域歌曲开始。在将文件从 MusicXML 转换为 ABC 格式后，我从 GPT-3.5 Turbo 获取流派和风格信息，并将其保存为 CSV 格式。我设置了一个自定义 Flask 服务，该服务处理基于流派和风格列表的歌曲查询。结果返回到 GPT 以生成建议的和弦模式。该系统还可以使用自定义服务创建生成的和弦进行的 MIDI 文件，以便用户可以听到其声音。

### 使用自定义服务

我为 Flask 服务编写了 Python [代码](https://github.com/robgon-art/custom-gpts/blob/main/robgon-gpt/main.py) ****，该服务使用 Pandas 库读取 CSV 文件，并在调用者通过 URL 传递一系列流派和风格时搜索歌曲。服务将结果以 JSON 数据返回。

我考虑过在 Microsoft Azure、Amazon Web Services (AWS) 或 Google Cloud Platform (GCP) 上运行此服务。GCP 在其 Cloud Run 平台上提供永久的“免费层”托管。只要我的服务每月处理请求少于 200 万次，并且保持在他们的 [CPU 和内存使用限制](https://cloud.google.com/run/pricing#tables)之下，在他们的 [Tier 1](https://cloud.google.com/run/pricing#tier-1) 区域运行是免费的。

### 部署服务

在 Google Cloud Run 上部署我的 Flask 服务很简单。我遵循 [Google 的说明](https://cloud.google.com/run/docs/quickstarts/build-and-deploy/deploy-python-service)来运行一个“Hello world”服务，然后添加了用于搜索歌曲的 Python 代码。

![Google Cloud Run UI，作者截图](img/c442d1310a5c234d985925588917c5f7.png)

**Google Cloud Run UI**，作者截图

我将我使用的 Python 库添加到 requirements.txt 文件中，包括 music21、pandas、numpy 和 markdown2。

```py
Flask==3.0.0
gunicorn==20.1.0
Werkzeug==3.0.1
music21
pandas
numpy
markdown2
```

然后，我在 Cloud Run 上使用 Docker 部署了我的服务。

### 测试操作

在设置并部署所有这些之后，我测试了系统。以下是一个示例 URL。

```py
https://server/song_search?genre=jazz&amp;style=blues,ballad
```

这里是前两个结果。我最多将结果限制为五个。

```py

    {
        "chords": "||Ebmaj7||Bb7||Ebmaj7||D7||G|Gmaj7|G7|Cmaj7|Eb|Bb7|Ebmaj7||Eb|Bb7|Eb6|Bb9sus4|Ab Bb7||Eb||Fm7|Bb7sus4 Bb7|Ebmaj7||Fm7|Bb7sus4|Ebmaj7||D7|Gm|C7|Fm|E7 A7|Ab7 Dbm|Bb7|^D.S. al Coda|Eb Ab7|Eb|",
        "composer": "Jerome  Kern",
        "genres": "jazz, pop, musical",
        "key": "Eb",
        "meter": "2/2",
        "styles": "ballad, swing, show tune",
        "title": "Remind Me"
    },
    {
        "chords": "||F/C C||G7||||C Dm7 D#dim|C/E C G7/D C7/E|F||C G7/D|C/E Eb7|G/D G#dim|D7/A D7|G7 Gdim|G7 ^N.C.|F/C C||G7|||^F5b5|E7 E7b5/B|A7|Dm7|Dm7b5|C/G F Fm6|C ^N.C.|G7||C Cdim||G7 ^N.C.|C F Fm||C|",
        "composer": "Peter De Rose",
        "genres": "jazz, big band, classic pop",
        "key": "C",
        "meter": "4/4",
        "styles": "swing, ballad",
        "title": "Have You Ever Been Lonely"
    },
```

两者在流派列表中都有爵士乐，在风格列表中都有民谣和摇摆。

### **配置 GPT 操作**

在我在 Google Cloud Run 上部署和测试我的 Flask 服务后，我在我的 GPT 中配置了一个操作，以调用我的服务以按需获取一些歌曲数据。

![OpenAI 的 Edit GPT Actions UI，作者截图**OpenAI 的 Edit GPT Actions UI**，作者截图需要几个配置步骤才能使其工作。我配置了 Flask 服务检查的认证 API 密钥。使用密钥可以防止未授权使用服务。我为我的服务编写了架构，该架构指定了端点和参数。我还编写了一个隐私政策页面，OpenAI 要求我向用户告知我的服务可能捕获的任何个人信息。然后，我通过在说明中添加以下文本来更新系统提示。> *公共领域歌曲的数据库作为操作可用。该网络服务允许搜索歌曲的流派和风格。*> > *它将返回数据库中最多五首歌曲，以下信息：和弦：使用 "|" 标记小节的和弦；作曲家：作曲家；流派：逗号分隔的列表中的音乐流派；调式：音乐调式；拍号：时间签名；风格：逗号分隔的列表中的音乐风格；标题：歌曲标题*> > *在回答请求之前搜索数据库。使用一个或多个结果组合来创建一个受公共领域歌曲启发的新的和弦进行。用户典型的结果将是四或八个小节。如果进度建议来自此数据集，列出歌曲标题和作曲家（如果有）。*这些说明告诉系统如何调用我的自定义服务以及如何处理返回的数据。### 测试和弦作曲家 Presto 我使用了上次相同的提示来测试更新的和弦作曲家：“为爱情歌曲建议一个进行曲。”![RobGon 和弦作曲家 Presto，截图由作者提供](img/a1306e88dd7c13345d2acb8887e0e2da.png)

**RobGon 和弦作曲家 Presto**，截图由作者提供

在系统开始打字之前，它通过一个带有紫色勾号的提示通知连接到我的服务。然后它告诉我它使用了乔治·格什温的“如果你能得到它就是好事”作为参考。系统说这是一个八小节的进行曲，但在文本中显示了 16 个小节。然而，当我下载并播放 MIDI 文件时，它只有八个小节，每个小节有两个和弦。

![爱情歌曲的和弦进行曲，图片由作者提供](img/944f518c8f511220396375d89e737102.png)

**爱情歌曲的和弦进行曲**，图片由作者提供

这就是这首曲子的声音。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fw.soundcloud.com%2Fplayer%2F%3Furl%3Dhttps%253A%252F%252Fapi.soundcloud.com%252Ftracks%252F1777167042%26show_artwork%3Dtrue&display_name=SoundCloud&url=https%3A%2F%2Fsoundcloud.com%2Frobgonsalves%2Fprogression-for-a-love-song%3Fsi%3D2d09fa9b51da41ebb292764a0a040742%26utm_source%3Dclipboard%26utm_medium%3Dtext%26utm_campaign%3Dsocial_sharing&image=https%3A%2F%2Fi1.sndcdn.com%2Fartworks-blti3nfG3laGbjva-4U4CyQ-t500x500.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=soundcloud`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fw.soundcloud.com%2Fplayer%2F%3Furl%3Dhttps%253A%252F%252Fapi.soundcloud.com%252Ftracks%252F1777167042%26show_artwork%3Dtrue&display_name=SoundCloud&url=https%3A%2F%2Fsoundcloud.com%2Frobgonsalves%2Fprogression-for-a-love-song%3Fsi%3D2d09fa9b51da41ebb292764a0a040742%26utm_source%3Dclipboard%26utm_medium%3Dtext%26utm_campaign%3Dsocial_sharing&image=https%3A%2F%2Fi1.sndcdn.com%2Fartworks-blti3nfG3laGbjva-4U4CyQ-t500x500.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=soundcloud)

前四个小节听起来很棒，但后半部分似乎有些偏离。Cmaj7 Fmaj7 的转换似乎提前了半音。我可以自己修复它，或者让机器人来做。无论如何，这为创作新歌提供了一个不错的起点。

在尝试了两个和弦作曲家之后，我发现直接信息检索方法的 Presto 版本比依赖知识查找的版本表现更好。Presto 版本在找到更多合适的参考歌曲后，通常会更加精确。

使用 GPT 动作的进一步说明[在此](https://platform.openai.com/docs/actions/introduction)。

## 结论

我对自定义 GPT 的探索突出了 AI 与创造力的交汇点，主要通过对话助手和弦作曲家等项目的实践。这些工具作为有益的伙伴，通过借鉴公共领域作品以获取灵感，丰富了创作过程。虽然访问这些聊天机器人需要付费，但 AI 与创造力的结合提供了潜在回报，并为艺术创作开辟了新的维度。

我在附录中提供了所有三种 GPT 的链接，包括一个名为 RobGonBot 的额外助手，它可以回答关于我所有 Medium 文章的问题。

## 源代码和 Colab

本项目的源代码可在[GitHub](https://github.com/robgon-art/custom-gpts)上找到。我将其发布在[CC BY-SA 许可](https://creativecommons.org/licenses/by-sa/4.0/)下。

![Attribution-ShareAlike](img/75d11b7acab2a3a626cafbc8d3c8bd0a.png)

Attribution-ShareAlike

## 致谢

我要感谢 Jennifer Lim 在项目中的帮助。

## 参考文献

[1] P. Lewis 等人，[用于知识密集型 NLP 任务的检索增强生成](https://proceedings.neurips.cc/paper/2020/file/6b493230205f780e1bc26945df7481e5-Paper.pdf) (2020)，Advances in Neural Information Processing Systems 33: 9459–9474

[2] H. T. Nguyen，D. H. Phuc，和 E. Cambria (2019)，[使用词嵌入和外部知识源学习短文本语义相似度](https://www.sciencedirect.com/science/article/abs/pii/S095070511930317X) 知识系统 182: 104842

[3] D. Thulke 等人，[从非结构化知识中进行高效检索增强生成以用于面向任务的对话](https://arxiv.org/pdf/2102.04643.pdf) (2021)，arXiv 预印本 arXiv:2102.04643

## 附录

这里提供了本文中描述的三种 GPT 的链接，包括最后的额外机器人。

### RobGon 对话助手

> [**ChatGPT – RobGon 对话助手**](https://chat.openai.com/g/g-OlHp31UAL-robgon-dialog-assistant)

### RobGon 和弦作曲家

> [**ChatGPT – RobGon 和弦作曲家**](https://chat.openai.com/g/g-vhOw6CxJK-robgon-chord-composer)

### RobGon 和弦作曲家 Presto

> [**ChatGPT – RobGon 和弦作曲家 Presto**](https://chat.openai.com/g/g-XqMjnLJ2N-robgon-chord-composer-presto)

### RobGonBot

> [**ChatGPT – RobGonBot**](https://chat.openai.com/g/g-b1kqByRsT-robgonbot)
