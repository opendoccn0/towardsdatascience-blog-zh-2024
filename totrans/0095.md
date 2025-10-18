# 大型科技公司如何利用内容创作者，以及（试图）逍遥法外

> 原文：[`towardsdatascience.com/ai-and-copyright-do-you-suffer-from-being-an-artist-you-may-be-entitled-to-compensation-27c13312127d`](https://towardsdatascience.com/ai-and-copyright-do-you-suffer-from-being-an-artist-you-may-be-entitled-to-compensation-27c13312127d)

如果您正在阅读这篇文章，您就是内容创作者生态系统的一部分：要么是同行作家，要么是普通消费者，要么是 Medium 的订阅者。您帮助维持系统的运行，这意味着您对今天文章的主题有利益关系，这篇文章将全部关于版权问题和生成式 AI。

我已经对这个话题保持了一段时间的兴趣。作为一名作家以及每天与“通用人工智能”打交道的人，这样做符合我个人的和专业利益。当然，版权并不是与通用人工智能相关的唯一法律和伦理问题，通用人工智能也不是第一个引发此类问题的技术。然而，它以全新的规模吸引了公众的关注，这就是我今天深入探讨它的原因。

## 设置场景

让我们从关键利益相关者和关键问题开始。到目前为止，在关于生成式人工智能和版权法的讨论中，最积极的声音来自：

+   生成式 AI 模型的构建者，

+   模型输出的消费者，

+   以及内容生产者，其知识产权可能最终会出现在模型的训练数据中。

对于这些利益相关者，关键问题包括：

+   受版权保护的作品能否用作训练数据？

+   AI 生成的作品能否获得版权？

+   … 如果是这样，版权归谁所有？

本文将探讨第一个问题，以及“合理使用”这一关键概念，这是一个在版权讨论中始终处于核心地位的法律原则。我将使用针对 Stability AI、OpenAI 和 Meta 等公司的多项当前诉讼，来阐述一些可能用于评估一项活动是否构成合理使用的标准和考虑因素。

在后续的一篇或两篇文章中，我将以同样的方式探讨后两个问题。我不是律师，但我一直对这些问题非常感兴趣，我一定会包括大量的链接，以便您可以核实我的写作。如果您愿意，可以给我留言进行评论，或者开始关于这个话题的对话，如果这是您所喜欢的。现在，让我们深入探讨细节…

## 背景：问题所在

生成式 AI 是一个大生意。OpenAI 是世界上增长最快的科技公司之一，最近[收入超过了 20 亿美元](https://economictimes.indiatimes.com/tech/technology/openai-hits-2-billion-revenue-milestone-as-growth-skyrockets/articleshow/107545387.cms?from=mdr)，这在很大程度上得益于其 ChatGPT 的发布。不出所料，商业中最大的科技公司都在竞相追赶。

从积极的一面来看，这产生了一股令人难以置信的创新浪潮，并在一定程度上实现了强大人工智能技术的民主化。另一方面，它创造了对训练生成人工智能模型所需数据的无尽渴望[1]。例如，据报道，Meta 为了训练其大型语言模型而如此渴望文本数据，以至于它考虑购买出版社西蒙与舒斯特，以便获取其版权材料。据《纽约时报》最近的一项[调查](https://www.nytimes.com/2024/04/06/technology/tech-giants-harvest-data-artificial-intelligence.html)显示，一些生成人工智能公司“走捷径，忽视公司政策，甚至讨论违反法律”，包括 Meta，据说甚至有人讨论过简单地使用版权文本数据，并在之后处理任何诉讼。显然，正确许可此类内容所需的时间太长了。

在一个同样令人不安的例子中，报告引用了来自 OpenAI 的内部人士的说法，该公司为了获取额外的文本数据以训练 GPT 4，开发了一种语音识别工具，从 YouTube 视频中提取转录内容。这显然违反了 YouTube 的服务条款：一个据说当时 OpenAI 员工讨论过的事实，尽管如此，他们还是继续这样做。

说到违反规则：[AWS 正在调查 Perplexity AI](https://uk.pcmag.com/ai/153035/amazon-investigates-perplexity-ai-over-potential-data-scraping-violations)，该公司被指控未经同意抓取网站数据，在《福布斯》和《连线》杂志对 Perplexity 的模型输出提出警告之后。

这种对训练数据的渴望——无论是文本、图像、视频还是其他形式——在短期内不会消失。这意味着我们不太可能看到这类故事的结束，除非我们找到一种公平的方式来处理这个问题。如果你不认为自己是一位艺术家或内容创作者，你可能想知道这对你有什么影响。但请记住，*任何*你在网上生成的内容——比如 Instagram 上的照片、X 上的帖子或 LinkedIn 上的帖子——如果这些公司继续扩大他们可以抓取的范围，都可能潜在地进入通用人工智能模型的训练数据集中。

例如，《纽约时报》的调查详细说明了谷歌最近如何扩大其服务条款，允许其使用公开可用的 Google Docs、餐厅评论和其他在线内容来开发其 AI 模型。一个模型的训练数据越大、越多样化，它就能被训练得越强大。因此，通用人工智能模型可以以前所未有的速度产生内容，包括模仿特定创作者及其风格。这可能会对全球内容创作者构成威胁，[扰乱各种内容平台](https://sustainabletechpartner.com/topics/ai/generative-ai-lawsuit-timeline/)，包括你消费的平台。

因此，在明确了风险之后，让我们来探讨版权和通用人工智能的第一个关键问题。

## 受版权保护的作品能否用作训练数据？

关于这个问题的辩论主要集中在如何将法律原则“[合理使用](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwixhf_R5oeEAxW4gv0HHW4WDDcQFnoECBEQAw&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FFair_use&usg=AOvVaw0wR6EDb8dNitQb8yM__83E&opi=89978449)”应用于生成式 AI 模型的创建。合理使用原则允许在不获得版权所有者许可的情况下有限使用受版权保护的材料，前提是结果是“转换性的”，这意味着它增加了价值，对原始作品进行了评论，或服务于完全不同的目的。它允许像新闻报道、教学、评论和批评、*以及研究*这样的应用，这就是为什么许多生成式 AI 模型是由大学和非营利组织创建的，这些组织声称他们的目标是纯粹学术的。例如，[文本到图像模型 Stable Diffusion 是由慕尼黑路德维希-马克西米利安大学的机器视觉和学习小组开发的](https://www.lmu.de/en/newsroom/news-overview/news/revolutionizing-image-generation-by-ai-turning-text-into-images.html)；他们拥有 Stable Diffusion 的技术许可，但训练它的计算能力是由 Stability AI 提供的。

当此类模型商业化时，挑战就出现了。例如，虽然 Stable Diffusion 免费向公众发布，但 Stability.Ai 在其之上构建了[DreamStudio](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiGwqK-6YeEAxVIg_0HHXV5BoQQFnoECAcQAQ&url=https%3A%2F%2Fbeta.dreamstudio.ai%2F&usg=AOvVaw0mVZ37JjARi-BDBRX92DZE&opi=89978449)——一个简单的界面，使用户能够调用模型生成图像——并利用他们“共创”的事实筹集了数百万的风险投资资金[2, 3]。Stability 还可以通过让用户[付费获取图像积分](https://dreamstudio.ai/faq)从 DreamStudio 中赚钱。

在这种情况下，法院需要确定模型的输出是否足够具有转换性，仍然允许使用。一些最近的、正在进行的版权诉讼可以帮助我们了解这有多么困难。

首先，我们有三位艺术家针对 [Stability AI、Midjourney 和 DeviantArt](https://www.theverge.com/2023/1/16/23557098/generative-ai-art-copyright-legal-lawsuit-stable-diffusion-midjourney-deviantart) 的诉讼，该诉讼声称这些公司未经许可使用艺术家的作品来训练他们的生成式 AI 模型，侵犯了数百万艺术家的版权。其次，我们有多家 [新闻机构](https://www.nytimes.com/2024/04/30/business/media/newspapers-sued-microsoft-openai.html) 和 [作者](https://www.hollywoodreporter.com/business/business-news/sarah-silverman-openai-lawsuit-claims-judge-1235823924/) 对 OpenAI、微软和 Meta 提起的诉讼 [4]。这些案件中的指控包括不公平竞争、不正当获利、间接版权侵权（即知道并从侵权行为中受益）以及通过删除版权管理信息违反《数字千年版权法案》。在这些所有案件中，被告（即被起诉的 AI 公司）都大量依赖“转换性”研究作为辩护，并因此主张“合理使用”。因此，我们可以通过首先总结对这些公司的反对论点，然后是支持他们的论点，来开始理解合理使用原则的复杂性。

### 生成式 AI 公司可能遇到的问题：

让我们从关于 Stable Diffusion 的一些事实开始。它是在从互联网上抓取的图像链接及其 alt-text 描述的数据集上训练的，这些数据集在抓取时并未必要获得同意。由于该数据集具有非营利性、研究性质（由德国非营利组织 LAION 创建，即大规模人工智能开放网络），并且不存储图像本身（而是包含网页链接和相关抓取信息，如标题），因此可能被视为符合合理使用原则。然而，原告（即案件中的指控者）认为 [Stability AI 创建了未经授权的版权作品复制](https://casetext.com/case/andersen-v-stability-ai-ltd)，通过下载图像进行训练。换句话说，对公司的不满与公司未经授权使用可能原本可允许的来源有关。我们可以在针对 OpenAI 的诉讼中看到类似的问题：尽管 AI 研究人员多年来一直在使用公开爬取的大量文本数据集 [5]，但 OpenAI 被指控通过 [删除版权管理信息](https://www.hollywoodreporter.com/business/business-news/sarah-silverman-openai-lawsuit-claims-judge-1235823924/) 进行侵权，例如作者和标题，从其训练数据中 [6]。

对于 Stability AI 来说，另一个问题是他们的模型可以以高精度重新创建现有的表达和风格，这可能会构成所谓的“未经授权的衍生作品”。这对创作者来说是一个巨大的担忧，他们担心这些模型将能够在自己的领域内超越他们。因此，这个案例也包括了公开权的主张，声称图像生成模型的提供者可以通过能够复制某些艺术家的风格来获利（这个主张因为缺乏证据[被驳回](https://www.hollywoodreporter.com/business/business-news/artists-copyright-infringement-case-ai-art-generators-1235632929/)，即公司实际上正在这样做）。在针对 OpenAI 的案件中，该公司同样被指控不公平竞争和损害广告收入（对于其作品据说被 ChatGPT 复制的新闻提供者，从而将点击量从原始来源吸引走）。鉴于这样的投诉，任何这些模型提供者都很难通过声称他们的工作纯粹出于研究目的来为自己辩护，因为他们允许其模型的商业应用，包括 Stability AI 的 DreamStudio 应用和 OpenAI 的 ChatGPT。

内容创作者的最后一个指控是，复制他们作品的模型也可能损害他们的品牌。例如，新闻机构与 OpenAI 的案件中抱怨[ChatGPT 生成了误导性和有害的文章](https://www.reuters.com/legal/litigation/openai-hit-with-new-lawsuits-news-outlets-over-ai-training-2024-02-28/)——包括建议吸烟以缓解哮喘和推荐一个与儿童死亡有关的产品——并错误地将这些归咎于这些报纸，可能损害他们的声誉。

### 生成式 AI 公司如何才能安全（至少，目前是这样）：

现在转向支持 Stability AI 和 OpenAI 的论点：前者为图像复制的创建进行了辩护，称这种技术要求在原则上与人类学习和从现有材料中汲取灵感没有区别。他们还辩称，他们的模型不会记住训练图像，而是使用它们来学习关于物体的普遍特征——例如轮廓和形状——以及它们在现实世界中的相互关系。

Stability AI 还声称，由于一个理智的人通常无法判断哪些图像（如果有的话）对特定的输出有贡献，因此 Stable Diffusion 不会创建衍生作品。在涉及作者与 OpenAI 的案件中，原告辩称，如果他们能够证明他们的作品在模型训练数据中，那么他们不需要证明他们作品的衍生使用。他们认为，如果模型是在受保护的数据上训练的，那么它所有的作品都是衍生作品。然而，法官驳回了这一论点，坚持认为[他们仍然需要证明某些输出与他们的作品高度相似](https://www.hollywoodreporter.com/business/business-news/artists-copyright-infringement-case-ai-art-generators-1235632929/)。Stability AI 的一个有利点是，风格本身是不可版权的——只有具体的、具体的表达才是。

## 案例还在不断升温……

关于生成式 AI 和版权的法庭剧并不止于我上面讨论的案例。还有很多更多；我在这里简要总结几个，以重申这个话题是多么混乱……以及它将会变得更加混乱[7]。

**[Getty Images vs Stability AI](https://www.gtlaw.com.au/knowledge/getty-images-vs-stability-ai#:~:text=In%20mid-March%202024%2C%20Stability,(copyright%20and%20trade%20mark).):** 2023 年 5 月，Getty Images 起诉 Stability AI，指控其通过使用从 gettyimages 和 istock 抓取的图像来训练其模型，侵犯了其知识产权。Getty Images 声称，这两个数据库的创建成本几乎达到 10 亿美元，其中包括约 1.5 亿美元的许可费用来获取图像。据 Getty 称，由此产生的高质量、元数据丰富的图像已成为那些想要为 AI 模型获取训练数据的公司的诱人目标，其中一些图像也被用于上述提到的非营利性 LAION 数据集。

Getty 的指控是，训练 Stable Diffusion 涉及“从组装训练数据集到扩散过程，再到对个别用户提示的响应输出中的图像的连续复制链”。他们说，由此产生的模型输出与 Getty 自己的图像如此相似，有时甚至包括公司的水印。他们认为，这不仅证明了 Stability AI 复制了他们的版权材料，而且构成了商标侵权，以及所谓的“[假冒](https://www.stephensons.co.uk/site/businesses/srvcommercial/intellectual_property/passing-off)”行为。

Stability AI 反击称 Getty 没有抓住生成式 AI 的要点，即创造新的和独特的内容，而不是复制现有作品。Stability AI 承认在训练过程中使用了 Getty 图像，但提出了两个关键辩护。首先，他们说复制是临时的，发生在美国（可能试图利用那里较宽松的合理使用法律）。其次，他们认为即使模型输出与输入训练数据样本相似，也不构成版权侵犯。他们说，这有多个原因：首先，在训练阶段，Stability 表示没有记住输入数据的意图。其次，在使用训练模型时，他们说图像开始于随机噪声，因此不可能包含任何受版权保护的材料。最后，他们说输出图像的随机起始意味着相同的提示永远不会生成相同的输出，因此，没有特定的图像可以通过特定的提示生成，这意味着模型不能用来复制受版权保护的作品。面对 Getty 提供的输出图像与 Getty 图像高度相似的证据时，Stability 辩称这是由于用户故意尝试重新创建训练样本的行为，而不是由于模型本身。

**[音乐出版商与 Anthropic 的对峙](https://www.theverge.com/2023/10/19/23924100/universal-music-sue-anthropic-lyrics-copyright-katy-perry)：** 2023 年 10 月，三大音乐出版商——环球音乐出版集团、康科德音乐集团和 ABKCO——起诉 Anthropic，指控其使用受版权保护的歌词来训练其“Claude”语言模型，并允许其几乎逐字逐句地复制受版权保护的歌词。他们声称，即使没有提示重新创建现有作品，Claude 仍然使用与知名歌词极其相似的短语。他们还声称，尽管其他歌词分发平台付费许可歌词（从而在应予归因和补偿艺术家的情况下提供归因和补偿），但 Anthropic 经常省略关键的版权信息。

音乐出版商拒绝了 Anthropic 将受版权保护的材料用作“创新”的做法，指责他们公然盗窃。他们承认 Claude 有时会拒绝输出受版权保护的歌曲，但将此作为证据表明已经采取了防护措施，但并不令人满意。

作为回应，Anthropic 称其模型为“变革性的”，因为它为原始作品“增加了进一步的目的或不同的特征”。他们还声称，歌曲歌词只是 Claude 训练数据中的一小部分，因此，要合法许可它们——更不用说 Claude 的其他数据集——在实践和财务上都是不可行的。Anthropic 甚至指责原告有“[自愿行为](https://research.ceb.com/secondary-sources/area/privacy-and-information-security/15ilpx0000/eb11.24)”，这实际上是为 Claude 辩护，称其为“无辜”的自主机器，音乐制作人“攻击”它是为了迫使它重新创建受版权保护的内容。（类似地，OpenAI [声称纽约时报非法“黑客”ChatGPT](https://www.reuters.com/technology/cybersecurity/openai-says-new-york-times-hacked-chatgpt-build-copyright-lawsuit-2024-02-27/)以创建误导性证据来支持其案件）。

继续剖析此案，Anthropic 要求法庭驳回音乐出版商关于“不可弥补的损害”的指控，[因为出版商没有提供证据（例如自 Claude 发布以来的收入下降）来支持这一说法](https://www.reuters.com/legal/litigation/anthropic-fires-back-music-publishers-ai-copyright-lawsuit-2024-01-17/)。事实上，Anthropic 认为，诉讼要求的经济赔偿意味着损害*可以*量化，*因此*，它不是不可弥补的。最后，Anthropic [坚持认为，任何版权材料的意外输出都可以通过应用限制措施来修复](https://venturebeat.com/ai/anthropic-hits-back-at-music-publishers-in-ai-copyright-lawsuit-accusing-them-of-volitional-conduct/)。

**[程序员与微软、GitHub 和 OpenAI 的对决](https://www.theverge.com/2023/1/28/23575919/microsoft-openai-github-dismiss-copilot-ai-copyright-lawsuit)**：2023 年 1 月，程序员和律师马修·巴特里克（Matthew Butterick）与 Joseph Saveri Law Firm（该事务所代表了两起针对 OpenAI、Meta 和 Stability AI 的上述案件）联合提起集体诉讼，代表两位匿名软件开发者对微软、OpenAI 和 GitHub 提起诉讼。诉讼指控这些公司“进行前所未有的软件盗版”。

被指控的公司试图让投诉被驳回，称投诉没有显示违反任何可识别的权利，并且依赖于假设事件而不是伤害的真实证据。微软和 GitHub 还说，其基于 LLM 的代码辅助工具 Copilot 并不从任何现有的、公开可用的代码中提取，而是从开源代码示例中学习，以便提出建议。他们甚至指责原告通过要求为“他们自愿共享为开源的软件”支付金钱补偿来破坏开源理念。

关于此案是否可以继续审理的听证会将于本月举行，因此我会密切关注，并在案件进展时返回并更新这篇帖子。

## 那么，这些辩护能奏效吗？

也就是说，这些通用人工智能模型提供商能否说服法院，他们的努力构成了“合理使用”？或许可以。在 2015 年，作者协会诉谷歌一案中，“谷歌在声称仅在线上复制了作品的片段，并已对原始作品进行了转换，这使得其行为构成合理使用”之后，被允许扫描、数字化和在线数据库中的图书。Meta 使用这个例子来论证[在其 LLM 上使用受版权保护的数据应被允许](https://www.nytimes.com/2024/04/06/technology/tech-giants-harvest-data-artificial-intelligence.html)。

同时，Anthropic 坚持认为，他们的指控者实际上需要证明财务损害，这是另一种论点的例子——所谓的“基于损害的辩护”——通用人工智能公司可能会在主张合理使用之外尝试应用。例如，在针对微软和 OpenAI 的案件中，两家公司本质上都认为《纽约时报》未能证明实际损害或提供 LLM 驱动的聊天机器人损害了新闻流量或他们的订阅收入[8,9]。事实上，除了淡化任何损害之外，这些公司还表示，此类诉讼“[威胁着潜在的多万亿级 AI 产业的增长](https://www.reuters.com/legal/litigation/openai-hit-with-new-lawsuits-news-outlets-over-ai-training-2024-02-28/)。”他们可能确实是对的。并且以这种方式应用合理使用和基于损害的论点可能会加强他们的整体论据。

如果司法机构接受这些论点，那么它们可能会认为在训练中使用受版权保护作品的行为已经足够具有变革性，因为它产生了新的生产性模型。然而，可能还需要新的法规，为创作者提供将他们的作品从 AI 训练数据集中移除的方法。

## 总结

这篇帖子探讨了这样一个问题：受版权保护的数据是否可以用于训练 AI 模型？一个明确、具有法律约束力的答案可能不会很快出现，许多内容创作者和平台都在选择不等待答案。此外，他们还认识到这种对训练数据的渴望是一个建立新收入来源的机会。许多人正在与游戏中最主要的通用人工智能公司合作，这些公司本身也在努力吸引这样的合作伙伴。例如，最近泄露的 Open AI 提案演示文稿[泄露的 Open AI 提案演示文稿](https://www.adweek.com/media/openai-preferred-publisher-program-deck/)揭示了，除了财务补偿之外，该公司还为其合作伙伴提供在搜索结果中的优先位置以及在他们的作品在聊天中被展示时更大的品牌表达机会。

由于这些情境和商业压力，许多组织正在直接与通用人工智能巨头达成协议，允许使用他们的版权材料，并为此付费：

+   报纸和媒体公司，如 [美联社](https://apnews.com/article/openai-chatgpt-associated-press-ap-f86f84c5bcc2f3b98074b38521f5f75a)、[《金融时报》](https://www.ft.com/content/33328743-ba3b-470f-a2e3-f41c3a366613)、[Vox 媒体、时代杂志](https://www.axios.com/2024/06/27/openai-time-licensing-deal-chatgpt) 和 [Axel Springer](https://openai.com/blog/axel-springer-partnership)，Business Insider Politico 的母公司，都与 OpenAI 达成了这样的协议。

+   有传言 ([尚未证实](https://nationaltechnology.co.uk/Google_Reportedly_Agrees_AI_Content_And_Tech_Deals_With_News_Corp.php))，谷歌已同意每年支付超过 500 万美元给《华尔街日报》的所有者新闻集团，以[资助新闻集团开发与人工智能相关的内容和产品](https://www.theinformation.com/articles/as-tech-firms-prioritize-ai-in-news-dealings-other-deals-get-cut)。

+   Reddit 和谷歌达成了一项[每年价值约 6000 万美元的协议](https://fortune.com/2024/02/23/reddit-60m-deal-google-search-giant-train-ai-models-on-posts/)，允许谷歌使用 Reddit 的数据进行人工智能模型的训练。谷歌对 Reddit 丰富的存储文本内容感兴趣并不奇怪：大型语言模型需要能够处理各种文本数据，而新闻出版物将拥有大量经过精心编辑的文章，具有特定的新闻风格，但 Reddit 的数据将包含各种高质量文本以及充满俚语、拼写错误、标签、表情符号、HTML 代码和各种其他“噪音”，使其成为一个重要的学习来源。

这是不是一件好事？你有什么看法？就我个人而言，我对这些公司对内容创作者和出版物拥有的巨大权力感到沮丧和焦虑——这不仅让 Open AI 和其他公司在这样的谈判中占据上风，而且他们已经证明，如果没有达成任何协议，他们愿意简单地剽窃他人的内容 [10] ——但我很高兴媒体制作人至少从这种情况下得到了一些东西。

当然，这并不是关于通用人工智能和版权问题的讨论的终点。仍有两个关键问题需要解决：

+   人工智能生成的作品可以享有版权吗？

+   如果是这样，那么版权归谁所有？

未来文章将深入探讨这些问题。

凯瑟琳。

* * *

1. 根据这份 [CBNC 报告](https://www.cnbc.com/2024/05/03/ai-engineers-face-burnout-as-rat-race-to-stay-competitive-hits-tech.html)，人工智能竞赛也导致人工智能工程师出现倦怠，匆忙推出未经充分测试的产品，以及缺乏对安全和负责任的人工智能实践的考虑。

2. TechCrunch，2022 年 10 月 17 日：“[Stability AI，Stable Diffusion 背后的初创公司，融资 1.01 亿美元](https://techcrunch.com/2022/10/17/stability-ai-the-startup-behind-stable-diffusion-raises-101m/?guccounter=1&guce_referrer=aHR0cHM6Ly93d3cuZ29vZ2xlLmNvbS8&guce_referrer_sig=AQAAAJ96afCi3iys2xEK0e4afEiRNcYflD8ZpF-oVjYExViycNTNJxjAcGHNTnw7euwq8Uu-kbb1gJicTMae7qbLrsn3qyiC1Q0vHjXO-_B0j-UUQ82s_la-fx_lqW03sKQ31G-byvdOboXTh75c9OW6nElbPEXj-FjiyIgr0GiiOvo9)”

3. Sifted.eu，2023 年 4 月 21 日：“[泄露的演示文稿引发了对 Stability AI 向投资者 Series A 融资提案的质疑](https://sifted.eu/articles/stability-ai-fundraise-leak)”

4. 在平行案例中，[莎拉·西尔弗曼、克里斯托弗·戈登和理查德·卡德雷对 OpenAI 和 Meta 的诉讼](https://www.theverge.com/2023/7/9/23788741/sarah-silverman-openai-meta-chatgpt-llama-copyright-infringement-chatbots-artificial-intelligence-ai)，作者声称当被提示时，ChatGPT 可以总结他们的书籍，但遗漏了版权所有权信息。他们还指责 Meta 使用他们的作品来训练其 LLaMa 模型，因为 Meta 在一篇研究论文中列出了一份源数据库，而这个数据库实际上是基于一个非法的影子图书馆网站构建的。

5. 查看常用 NLP 数据集的列表，[请参阅此处](https://github.com/niderhoff/nlp-datasets)。

6. 注意：关于 OpenAI 故意从训练数据中删除版权信息的论点[最终未获准继续进行](https://www.reuters.com/legal/litigation/openai-hit-with-new-lawsuits-news-outlets-over-ai-training-2024-02-28/)，因为缺乏证据。

7. 要查看关于生成式 AI 和版权诉讼的全面、定期更新的时间线，请参阅[此处](https://sustainabletechpartner.com/topics/ai/generative-ai-lawsuit-timeline/)。

8. NYT，2024 年 3 月 4 日：“[微软寻求驳回《纽约时报》提起的部分诉讼](https://www.nytimes.com/2024/03/04/technology/microsoft-ai-copyright-lawsuit.html)”

9. NYT，2024 年 2 月 27 日：“[OpenAI 寻求驳回《纽约时报》的部分诉讼](https://www.nytimes.com/2024/02/27/technology/openai-new-york-times-lawsuit.html)”

10. 一些内容创作者由于在生成式 AI 版权斗争中缺乏力量，被迫退出游戏：例如，我关注的 Instagram 上的摄影师已经关闭了他们的账户，以防止 AI 在他们的作品上进行训练。虽然一些这样的艺术家[在“AI 悲观”投资组合应用程序中找到了新的家园](https://www.washingtonpost.com/technology/2024/06/06/instagram-meta-ai-training-cara/)，但毫无疑问，这些艺术家的受众和影响力在这个过程中受到了严重影响。
