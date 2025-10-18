# 是的，即使在 ChatGPT 时代，你仍然需要老派的 NLP 技能

> 原文：[`towardsdatascience.com/yes-you-still-need-old-school-nlp-skills-in-the-age-of-chatgpt-a26a47dc23d7`](https://towardsdatascience.com/yes-you-still-need-old-school-nlp-skills-in-the-age-of-chatgpt-a26a47dc23d7)

# 是的，在 ChatGPT 时代，你仍然需要 NLP 技能

![大型语言模型需要新的技能，但同样重要的是不要忘记旧技能，比如如何准备 LLM 应该使用的文本数据。来源：Markus Winkler 在 Unsplash。](img/1726ac4988ea724e683cda90db372245.png)

大型语言模型需要新的技能，但同样重要的是不要忘记旧技能，比如如何准备 LLM 应该使用的文本数据。来源：[Markus Winkler](https://unsplash.com/@markuswinkler) 在 Unsplash。

当我刚开始攻读计算语言学硕士学位时，我所认识的人甚至没有人对自然语言处理（NLP）有丝毫的了解。连我自己也不例外 [1]。快进四年，现在当我提到我在 NLP 领域工作时，大约一半的时间我只能得到困惑的眼神 [2]。多亏了大量的媒体炒作，大多数人现在都知道有一种叫做大型语言模型的东西，它们可以用文本做很多令人惊叹且非常有用的事情。对我而言，向人们解释我的工作变得容易多了（只要我告诉他们“基本上就是 ChatGPT”）。但最近，这也让我陷入了沉思。

我是 2022 年（真的，在 AI 年代这相当于 20 年）出版的《数据科学和 AI 教科书》的编辑，[Data Science and AI textbook](https://www.amazon.com/Handbook-Data-Science-AI-Analytics/dp/1569908869)。为了准备今年即将出版的第三版，我需要更新我的 NLP 章节。当我坐下来阅读我当年关于神经网络、序列到序列模型以及这个令人头疼的新技术“Transformer”的描述时，我注意到一个惊人的事实：这一切都感觉如此“老套”。所有关于统计机器学习方法的讨论？过时了。而我用 Python 解释如何进行文本预处理的代码片段？就像一个来自过往时代的奇异文物。

![我学习 NLP 时使用的计算机。来源：Jason Leung 在 Unsplash](img/236e40ed7f81eab46718f05b01b8968f.png)

我学习 NLP 时使用的计算机。来源：[Jason Leung](https://unsplash.com/@ninjason?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/turned-off-macintosh-monitor-VeUSCLJrLf4?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)

我开始担心，是否有人会发现我旧有的热情仍然相关？或者我是否需要为了我们关于生成式 AI 和基础模型的新篇章而放弃一切 [3]？我坚信基本的 NLP 技能仍然很重要，并且任何真正在“传统”NLP 领域工作过的人都会同意这一点。但对于一个新手读者呢？对于一个完全的编程新手，或者可能是一个想要加入所有酷孩子行列的统计学家或软件开发者呢？他们会想阅读关于网络爬虫、标记化和编写正则表达式解析器的乐趣 [4] 吗？

在我看来，他们应该这样做。

## 为什么你仍然需要学习“传统”NLP

### **并非每个人都需要聊天机器人**

LLM 擅长利用它们庞大的世界“知识”和创造力来生成新颖、长篇的内容，其中可能存在多个正确答案。但许多数据用例寻求的是与此相反的东西。它们需要从非结构化数据中提取具体、具体的信息，通常只有一个正确答案。当然，LLM 也能做到这一点：如果我把客户咨询电子邮件复制到聊天机器人中，并要求它将客户详情和咨询主题提取为 JSON 字符串，它就能做到。但一个命名实体识别（NER）模型也能做到，而且可能具有更低的延迟，更容易评估，并且可能更容易解释。它的输出格式也将得到保证，而与 LLM 相比，我需要验证响应确实是有效的 JSON [5]。

因此，虽然 LLM 在原型设计一个将实体识别作为其阶段之一的管道时可能很有用，但最终结果可能使用传统的监督学习模型更实用。当然，你需要一个标记的训练数据集来做这件事，但这是 LLM 的一个优点：它可以为你生成这些数据 [6]！

### **并非每个人都在使用 ChatGPT（至少现在还不是**）

在世界最大研究组织的头条新闻和新闻稿之外，那些正在使用 LLM（大型语言模型）端到端解决 NLP（自然语言处理）问题的公司，许多公司还没有达到这一步，即使他们的用例*可能*会从 LLM 中受益。其中一些公司正在探索这项技术能做什么，其他一些公司甚至正在构建它们第一个由 LLM 驱动的解决方案，但许多人正在意识到将此类产品投入生产的挑战。

最佳实践和既定的设计模式尚未存在，供开发者参考。许多旨在帮助构建 LLM 系统的新工具还不够稳健，不能依赖。在多次调用 LLM 时出现的复杂性和延迟问题，以及将 LLM 连接到外部工具时的安全问题，可能会极大地减缓开发速度。最后，难以确定如何评估 LLM 的输出，这使得衡量解决方案的价值变得更加困难，因此，对于一些公司来说，用 LLM 解决特定问题的持续研发工作变得更加难以证明 [7]。

### **你不能一次性抛弃所有旧解决方案**

你知道那句俗语，“如果它没坏，就别修它？”许多公司的 NLP 系统运行得很好。这些公司没有动力从头开始使用通用人工智能，而且如果他们真的决定尝试 LLMs，很可能是首先解决全新的问题（可能是用传统方法无法解决的问题）。因此，在现有使用“传统”NLP 技术的解决方案完全过时之前，可能需要相当长的时间（如果真的发生的话）。同时，这些公司将需要维护其现有的 NLP 系统在生产中的运行。这意味着他们仍然需要知道如何调试文本预处理管道、评估 NLP 模型，甚至可能从文本数据中提取新特征，以不断改进他们现有的系统。

### **LLMs 也需要 NLP，好吗？**

训练或微调你自己的 LLM 将需要收集、清理和格式一致的文本数据。你需要 NLP 技能来做这件事。如果你想过滤输入数据、提示或模型输出中的有害内容，你也需要 NLP，因为你将实施类似关键词过滤器或内容分类模型的东西。如果你想对 LLMs 的响应进行质量控制，在检测到质量低的情况下将人类拉入循环：这样的任务有时仍然使用传统的 NLP 技术和监督模型来完成。

建立一个检索增强生成（RAG）应用怎么样？在这个架构中，你向语言模型提供一个文档知识库，它将从其中提取信息来创建其答案。为此，你可能需要尝试不同的嵌入方法、文档分段策略（称为“分块”），以及文档块之间应该允许多少重叠，以确保所有相关信息都保留给 LLM，但内容窗口不会立即填满。NLP 技能也能帮助你解决这些问题，8。

## 自然语言处理（NLP）和大型语言模型（LLMs）如何协同工作

我实际上不喜欢“GPT 时代”这个说法。对我来说，它表明了很多人对大型语言模型的狭隘关注，以及这种关注带来的对经过验证的 NLP 方法的盲点。它似乎暗示，在可预见的未来，LLMs 将是我们解决所有问题的全部需求。但我觉得这种态度源于“解决问题的方法在寻找问题”（[solutions looking for problems](https://www.forbes.com/sites/stephanieburns/2019/05/28/solution-looking-for-a-problem/)]），这就是你最终得到[不需要任何 AI 的 AI 咖啡机](https://www.reddit.com/r/ProgrammerHumor/comments/xi8k54/german_ad_artificial_intelligence_the_4_most_used/?rdt=34460)，以及真正的（也就是说，我绝对没有编造）文章询问[AI 是否会永远改变我们的冰箱方式](https://www.electrafixbc.ca/articles/smart-home.html) [9]？

最后，没有人能确切地知道这一切会如何发展。但我觉得 LLMs（大型语言模型）将成为处理文本数据的多工具之一。所以对于任何梦想进入 NLP（自然语言处理）领域的人来说，我有一些混合的消息要告诉你。是的，你将能够玩转所有的新玩具，但你也必须学习正则表达式，[10]。

### **一些最后的想法和有用的资源**

1. 结果是，纯粹靠运气，我在完美的时机进入了 NLP 领域。整个领域正处于[自己的 ImageNet 时刻](https://www.ruder.io/nlp-imagenet/)。[用词进行数学运算](https://blog.dataiku.com/arithmetic-properties-of-word-embeddings)很酷，神经网络（非常有帮助地）发展了[选择性健忘](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwj_mNb0o_uDAxUj2QIHHa-QDYwQFnoECBkQAQ&url=https%3A%2F%2Fcolah.github.io%2Fposts%2F2015-08-Understanding-LSTMs%2F&usg=AOvVaw1dMFRgFSsCqWUhz5v5uTyh&opi=89978449)，每个人都对[芝麻街](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwib0tfvpPuDAxWs0QIHHdTdA1oQFnoECBMQAQ&url=https%3A%2F%2Fwww.deeplearning.ai%2Fthe-batch%2Finside-ais-muppet-empire%2F&usg=AOvVaw0T3Ex2dUsE-rhFoQgLwTxP&opi=89978449)赞不绝口。这既令人着迷，又有趣，而且令人自豪的是看到每个人都想学习我所学习的东西，每个公司都在招聘像我这样的技能。我开始[教学](https://www.linkedin.com/learning/natural-language-processing-nlp-mit-python-werkzeuge-und-methoden/ein-praxisnaher-einstieg-in-die-werkzeuge-und-methoden-des-natural-language-processing?resume=false)，谈论和写作关于 NLP 的内容，甚至最终[尝试向澳大利亚最著名的喜剧演员解释聊天机器人](https://youtu.be/F6fWwWTSNZ4?t=508)，吉姆·杰弗里斯。但尽管如此，像我父母这样的人还是无法理解我在做什么。现在他们几乎每天都能在新闻中听到这些内容。

2。嘿，只要没有人认为我指的是*另一个* NLP，我就很满意了。

3. 顺便说一句，我负责我们关于基础模型、生成式 AI 和 LLMs 的新章节，它们过时的速度比我写完它们的速度还快！（例如，看看这篇讨厌的论文 [this pesky paper](https://arxiv.org/abs/2312.00752)，它介绍了一种用于基础模型的新架构，速度快且性能好，或者看看这篇 [this one](https://arxiv.org/pdf/2402.00854.pdf)，它提出了将 LLMs 与符号 AI 结合起来的想法，在我甚至读完它之前可能就已经过时了！）

4. 当然，我所说的“编写正则表达式解析器”是指“重写和调试正则表达式解析器，以及一般性地质疑最初让你陷入这种境地的生命选择。”

5. 实体识别通常被表述为一个序列标注任务，模型架构将被固定以确保输出在原始输入序列中的每个标记对应一个标签。相比之下，LLM 返回一个字符串，该字符串必须被解析和验证。这里有一篇来自前同事的教程，展示了如何做到这一点，即如何使用 Pydantic 来"[强制和验证 LLM 输出](https://xebia.com/blog/enforce-and-validate-llm-output-with-pydantic/)"。

6. NLP 库 spaCy 的马修·霍尼巴尔（Matthew Honnibal）在 "[反对 LLM 极端主义](https://explosion.ai/blog/against-llm-maximalism)" 一文中提出了使用大型语言模型（LLMs）来训练其替代品的好案例，并提供了逐步推荐的步骤。强烈推荐阅读。

7. 考虑到将基于 LLM 的系统投入生产的挑战，可以考虑函数调用型 LLM 或代理系统这一具体案例。这些系统可能非常有用，但也会带来许多操作上的障碍，包括管理复杂的流程、保持满意的安保水平以及评估系统的有效性。来自 [Gradient Flow](https://open.substack.com/pub/gradientflow) 的本·洛里卡（Ben Lorica）在这篇文章 "[扩展 AI 边界：LLM 中函数调用的兴起](https://gradientflow.substack.com/p/expanding-ai-horizons-the-rise-of?utm_source=post-email-title&publication_id=20983&post_id=140599035&utm_campaign=email-post-title&isFreemail=true&r=2095af&utm_medium=email)" 中涵盖了所有这些内容以及更多。

8. 另一篇优秀的文章 "[通过大型语言模型提高 Adyen 的运营效率](https://www.adyen.com/knowledge-hub/operational-efficiency-llms)" 正好讨论了这一点：使用 NLP 技术来支持基于 LLM 的应用。例如，查看关于 RAG 的部分。

9. 我确实见过一些在冰箱中实际应用的 AI 用例。只是这种说法让我感到不舒服。

10. 正如 ChatGPT 那样巧妙地表达，b(?:[Ss][uc]{2}[kx]s?stos[bB]es[yY]ou)b
