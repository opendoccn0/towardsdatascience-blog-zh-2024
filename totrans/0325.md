# 为数据科学家揭秘社交媒体

> 原文：[`towardsdatascience.com/demystifying-social-media-for-data-scientists-7f0c4314cc10`](https://towardsdatascience.com/demystifying-social-media-for-data-scientists-7f0c4314cc10)

对于渴望将他们的专业知识转化为引人入胜的社交媒体内容的内容创作者来说，这个领域可能显得令人生畏。再加上数据科学和人工智能这个复杂且快速发展的领域，努力建立个人品牌的数据科学家往往难以发声。无数小时精心制作的见解丰富的博客文章往往消失在在线算法的回音室中。但是，作为数据科学家，我们有一些自己的技巧可以利用，以帮助应对这个具有挑战性的内容创作景观！随着 AI 的最近进展，一个强大的新工具应运而生——RAG 系统。

## RAGs 不是布

RAGs 是生成 AI 领域的新热点，就像洗衣机中的布一样，它们通过帮助清理生成 AI 在训练时无法访问的信息来工作。RAG 代表检索增强生成，其想法是使用当前或专有信息来帮助为生成 AI 提示添加更多相关上下文。

以这种方式，RAGs 不仅有助于清理 GenAI 输出的知识，而且还有助于精炼和润色内容创作周期，确保内容更加相关。

但类比到此为止，因为与实际的清洁布不同，RAG 系统不仅有助于净化 GenAI 输出，而且还是指导 GenAI 产生更准确响应的一种方式。由于这些系统可以随着新信息的出现而更新，RAG 系统使 GenAI 能够持续学习和改进。因此，RAG 系统更像是一个与 GenAI 合作的伙伴，而不是清除脏内容的工具。想象一下，一个充当你的数字策展人和创意合作伙伴的系统。

为了展示这些系统的力量，我开发了一个 RAG 项目，该项目使用我现有的博客文章和趋势数据科学主题的精选 RSS 源来创建社交媒体帖子，这些帖子不仅加强了我的在线工作，而且增加了数据科学当前趋势的相关性。在这里，我的 RAG 系统变成了我的数字灯盏中的精灵，召唤出针对我的受众量身定制的引人入胜的社交媒体内容。

魔法在于两个智能模型的相互作用：

+   **检索模型**：将其视为一个数字杜威十进制分类系统。这个模型仔细地梳理我的博客文章，提取关键词并识别你的洞察力的精髓。

+   **生成模型**：一位训练有素的社交媒体文案大师。这个模型，凭借检索到的知识和对当前趋势的理解，将我的专业知识编织成吸引各种平台的引人入胜的故事。

## 我的社交媒体 RAG 项目

这里是用于开发我的社交媒体 RAG 系统的一般项目概述：

> 1.  将我的在线文章文本文件读取为 Python 字符串
> 1.  
> 1.  为内容块生成嵌入并将其存储在矢量数据库中
> 1.  
> 1.  从数据科学 RSS 源中提取当前数据
> 1.  
> 1.  利用生成式 AI 将 RSS 源总结为当前数据科学趋势
> 1.  
> 1.  从 RSS 源中抓取文章标题，并使用矢量数据库搜索匹配我自己的类似写作片段
> 1.  
> 1.  将步骤 4 和 5 合并为一个用于生成式 AI 的社会媒体提示

环境详情

+   Windows 11

+   Python==3.11

### 第 1 步：读取数据

当我刚开始涉足内容创作领域时，有人为我唱了一首有用的歌谣，大致是这样的：

“一切皆内容……”（唱着“一切皆精彩”的曲调）

这首歌谣一直在我耳边回荡。因此，我确保开发了一个有组织的在线内容库，包括我所有创建的内容。对于这个项目来说，这意味着我有一个包含所有我在 Medium 上发布的内容的文本文件目录（到目前为止大约有 64 篇文章）。

因此，我的 RAG 系统的第一步需要将这些文本文件读入内存，并执行一个非常简单的清理步骤。以下是代码：

```py
from glob import glob
from typing import List, Dict

def load_user_files(directory: str) -> List[str]:
  files = glob(directory+"/*/*.txt")
  texts = []
  for file in files:
    with open(file, "r", errors="ignore") as f:
      texts.append(f.read())
  return texts, files

def clean_texts(texts: List[str]) -> List[str]:
  processed_texts = []
  for text in texts:
    # Use appropriate cleaning steps here (e.g., punctuation removal, lowercase)
    processed_text = text.lower()
    processed_texts.append(processed_text)
  return processed_texts

# Read text and return text with file paths:

user_corpus, files = load_user_files("./medium/Published")
user_corpus = clean_texts(user_corpus)
```

### 第 2 步：块向量

一旦文件被读入内存，下一步就是将内容分块以开发块嵌入并将它们存储到矢量数据库中。嵌入是将文本转换为数值表示的过程，这些表示有助于以机器可读的格式捕获文本的意义。关于嵌入的更多信息，这里只是众多示例解释之一：

> [**机器学习中的嵌入是什么？**](https://medium.com/@evertongomede/what-are-embeddings-in-machine-learning-d7995b2451f9)

随着 RAG 系统在提升生成式 AI 能力方面的兴起和成功，市场上出现了几种矢量数据库解决方案。这些数据库经过优化，以高效的方式存储矢量嵌入，从而允许对已存储为嵌入的文档进行高度有效的搜索。这些数据库的一般思路是使用向量相似度搜索指标，如余弦相似度或 FAISS，来有效地匹配一个文本与另一个文本。

在这种情况下，我们希望能够将当前趋势的数据科学文章的标题与我在过去写过的类似内容相匹配。为了完成这个任务，我首先需要找到一种生成块及其相关嵌入的方法，并将它们存储在我的搜索优化的矢量数据库中。

由于我的项目范围较小，非常适合我个人的使用，我需要一个尽可能容易从本地设置中实现的轻量级矢量数据库。于是，就有了 VectorDB（我知道，这很原始 😊）。VectorDB 有点像矢量数据库中的 Sqlite。安装非常简单，只需使用 pip 即可：

```py
pip install vectordb
```

以下代码使用 vectordb 自动分块并从我的内容中提取嵌入，将链接附加到在线文章作为元数据，并将结果保存到数据库中的.db 文件：

```py
from vectordb import Memory

# Memory is where all content you want to store/search goes.
memory = Memory(memory_file = "./database/corpus.db")

# Save embeddings to a db file where links is a list of online article links
memory.save(user_corpus, metadata_list = links)
```

### 第 3 步：RSS 数据

现在我已经创建了向量存储，我需要获取关于数据科学当前趋势的数据。对于这个项目，我只使用了来自流行的 KDNuggets 网站的一个 RSS 源，但还有许多其他源可以被包含进来，以构建一个更加健壮的解决方案。以下是代码：

```py
import feedparser

#get rss feed data kdnuggets

url = "https://www.kdnuggets.com/feed"

feed = feedparser.parse(url)

feed_entries = []
for entry in feed.entries:
    feed_entries.append((entry.title, entry.link,entry.published, entry.summary))
```

### 第 4 步：当前趋势

因为我想我的新社交媒体内容能够对数据科学的当前趋势敏感，所以我接下来利用生成式 AI 分析 RSS 源中的文章标题，并生成一个描述数据科学当前趋势的单句。以下是代码：

```py
from openai import OpenAI

#create a string of current KDNugget article titles for RSS feed
titles = [x[0] for x in feed_entries]
titles = ', '.join(titles)

#summarize current trends with genai

client = OpenAI(api_key = SEC["openai_key"])

user_msg =
f"""
Below is a list of current title in data science separated by a comma.
Using the list of titles, summarize the current trend in data science in one sentence.
Current data science titles: {titles}
"""

response = client.chat.completions.create(model="gpt-3.5-turbo",
                                        messages=[{"role": "user", "content": user_msg}])
current_trend = response.choices[0].message.content
```

以下是 AI 根据 KDNuggets 的文章标题生成的单句总结：

> 当前数据科学趋势集中在提供免费资源、课程和项目来学习数据科学，以及 AI、Python 和结构化数据分析的重要性和应用日益增加。

### 第 5 步：向量搜索

现在我的内容已经被向量化，并且我有了一份关于数据科学当前趋势的流，我准备进行向量搜索。搜索过程将最新文章标题与我的个人内容中最相似的部分进行匹配：

```py
#performs search of vectordb with top article title as search query

result = memory.search(feed_entries[0][0], top_n=2)
snippet = result[0]["chunk"]
```

在[这个](https://www.kdnuggets.com/7-steps-to-landing-your-first-data-science-job?utm_source=rss&utm_medium=rss&utm_campaign=7-steps-to-landing-your-first-data-science-job)演示中，给定这篇文章的标题“7 Steps to Landing Your First Data Science Job”，我的向量搜索返回了我个人语料库中的以下片段：

“…让我们面对现实，我们热爱数据科学的一个原因是因为它现在很热门。从零售到废物管理，每个行业都在寻找数据科学家来帮助他们保持相关性。换句话说，这是一个赚钱的好方法。但如果你像我一样，你也在职业生涯的很大一部分时间里在业余时间学习数据科学。通过后巷互联网搜索代码、博客、免费教程，以及在笔记本电脑上花费无数小时修复错误……”

这个片段来自我几年前写的一篇文章，与 KDNuggets 的标题相比似乎是一个相当好的匹配：

> [**数据科学未来的企业家精神日益增强**](https://medium.com/geekculture/the-future-of-data-science-is-increasingly-entrepreneurial-18b03ab965ae)

### 第 6 步：社交媒体内容

我 RAG 系统的最后一步是使用前几步得到的数据来构建一个查询，以便生成式 AI 创建我可以与我的观众分享的社会媒体帖子。在下面的提示中，我使用参数{current_trend}、{summary}和{snippet}分别向生成式 AI 提供当前趋势的单句总结、最新 RSS 源文章的总结以及我自己的工作片段。提示要求生成式 AI 在创建 LinkedIn 的新社交媒体帖子时考虑这些信息：

> 以下是对当前数据科学趋势的总结，一篇数据科学领域的最新文章，以及我从一篇文章中摘录的相关片段。请总结我从所写文章中提供的摘录中的关键点。为 LinkedIn 撰写一篇社交媒体帖子，将我从摘录中提取的关键点与提供的最新出版物摘要的主题相结合，确保更新以反映当前的数据科学趋势。LinkedIn 帖子应富有洞察力，帮助观众通过创意应用来激发他们自己的工作。当前趋势：{current_trend} 数据科学文章摘要：{summary} 我的工作摘录：{snippet}

下面是 AI 生成的帖子：

> LinkedIn 帖子：数据科学的世界正迎来激动人心的时刻！不仅免费资源和课程使学习数据科学变得更加容易，而且该领域本身正变得更加创业化。从零售到废物管理，各个行业都在转向数据科学家以保持相关性。数据科学的快节奏性质和不断变化的格局使得自创业者变得极其宝贵。作为数据科学家，我们拥有自律、决心和坚韧不拔的精神，可以独立行动，自主学习，并成为我们自己的最佳支持者。这不仅仅是为了赚钱，更是为了开辟自己的道路，在这个激动人心的领域中留下自己的印记。#DataScience #Entrepreneurship #SelfStarters

总体来说，这是一个相当不错的输出，有助于跟踪当前趋势，同时与我自己的相关作品相联系。作为额外步骤，我可以附加从我自己的作品或 KDNugget 中的当前文章中获取的文章链接，以增强对观众的附加值。

## 下一步

在这个项目中，我展示了如何利用轻量级工具利用 RAG 系统构建我们自己的个人内容创作管道，这些管道既受个人内容的影响，也受更当前行业内容的影响。

但这只是触及了表面。确实，我们可以进行一些增强，以进一步改进和扩展该系统的功能和质量。例如，我们可以推导出不同的提示，专注于提供不同的方式来整合用于生成提示的数据点，以生成更细腻的社会媒体内容，例如：

+   **趋势话题转折**："最近围绕[trending topic]的讨论引起了我的兴趣。它与我文章中关于[相关主题]的有趣发现相呼应。这可能是解锁[令人震惊的含义]的关键？"

+   **个人洞察**："在[复杂的数据科学概念]的细微差别上感到困惑？我的文章通过[引人入胜的类比]来探讨它。点击加入‘啊哈！’之旅。"

此外，我们还可以在我们的专有内容上叠加更多分析，为我们的提示设计增加更多上下文。一个例子就是让生成式 AI 分析我们的作品以确定语气、语言使用和语义。然后，我们可以将这些额外的数据点附加到每个文档块上，并将它们传递给提示，以实现可能更好地模仿我们语言使用的输出风格。

最后，我们还可以通过微调我们自己的生成模型来进一步增强我们的解决方案。这样做需要设置一个与特定输出风格相匹配的提示的训练数据集，然后用该数据集训练现有的 AI 模型。尽管需要额外的努力，但结果可能会提升输出质量，使大规模自动化社交媒体生成成为现实。

## 结论

RAG 不仅仅是产出内容；它是放大你的声音，让你在动态的数据科学社区中成为思想领袖。在一个 AI 在数据分析内容创作方面表现出色的时代，真正的区别在于我们带来的独特见解和视角。RAG 让我们能够通过引人入胜的叙述分享这些见解，确保我们的声音在不断演变的数字领域中产生共鸣。

记住，真正的魔法不仅在于我们分析的数据，还在于我们围绕它编织的故事。有了 RAG 作为你的数字合著者，你将一次又一次地吸引观众并塑造对话。

* * *

喜欢学习数据科学、职业发展、生活或糟糕的商业决策吗？了解更多关于我的信息[这里](http://fastdatascience.ai/)。
