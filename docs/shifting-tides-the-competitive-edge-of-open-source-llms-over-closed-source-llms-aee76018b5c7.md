# 潮流转变：开源 LLM 相对于闭源 LLM 的竞争优势

> 原文：[`towardsdatascience.com/shifting-tides-the-competitive-edge-of-open-source-llms-over-closed-source-llms-aee76018b5c7`](https://towardsdatascience.com/shifting-tides-the-competitive-edge-of-open-source-llms-over-closed-source-llms-aee76018b5c7)

![图片由 Yoko Saito 在 Unsplash 提供](img/3ac7b832a52ff0e4714d13f04831b794.png)

图片由[Yoko Saito](https://unsplash.com/@yokosaito?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供

自从 ChatGPT 发布激发了开发者使用大型语言模型（LLM）构建应用程序的兴趣以来，特别是 OpenAI 的专有闭源基础模型，一直在市场上占据主导地位。为 ChatGPT 提供动力的 OpenAI 基础模型 gpt-3.5-turbo，通常是编程教程中的默认 LLM。2023 年，a16z[1]对 70 位企业 AI 领导者进行的调查显示，大约 80%的企业市场份额属于闭源，其中大部分归 OpenAI 所有。

然而，较小的开源模型已经开始受到欢迎，并可能很快取代较大的闭源模型。主要原因是开源 LLM 的能力正在迎头赶上。闭源模型的主要优势，即性能，现在正在迅速减弱。此外，上述调查受访者还列出了其他因素，如数据安全、可定制性和成本，这些因素使得开源 LLM 成为企业中比闭源 LLM 更具吸引力的替代品。根据同一项调查[1]，一些企业 AI 决策者甚至计划在来年实现 50/50 的分割。因此，我们已经有理由期待，到 2024 年，将会有显著的趋势转向在较小的开源模型上部署用例。

![当前和预期在企业中开源与闭源 LLM 的市场份额（图像由作者根据[1]中“企业使用哪些模型提供商？”图中的数据提供）](../Images/198627852b1a7810b2263a7858144a5e.png)

当前和预期在企业中开源与闭源 LLM 的市场份额（图像由作者根据[1]中“企业使用哪些模型提供商？”图中的数据提供）

## 性能

到目前为止，闭源专有基础模型在性能上优于开源模型，但这种主要优势正在迅速减弱。虽然最初专有模型比开源模型更强大，但开源模型已经变得更加先进，性能差距正在迅速缩小。这是因为训练和实验的门槛已经从大型研究机构下降到较小的研究机构，甚至个人。因为已经开发了成本效益的微调策略，如[低秩适应（LoRA）](https://arxiv.org/abs/2106.09685)，使得高质量的基础模型对公众开放，几乎任何有想法、一些时间和性能良好的笔记本电脑的人都可以生成和分发其新变体。

![随时间推移开源与闭源 LLM 能力的比较（受此 Tweet 启发）](img/8ca942a76d819e38d4ddc60e9e41a8c7.png)

随时间推移开源与闭源 LLM 能力的比较（受此[Tweet](https://twitter.com/heyBarsee/status/1654946945624858626/photo/1)启发）

开源模型迅速缩小性能差距的一个很好的例子是[Meta 的 Llama](https://llama.meta.com/)模型。2023 年 3 月，Meta 决定开源 Llama 模型。这推动了模型能力的进步：Llama 发布后一个月内，一群爱好者和研究人员改进了模型并创建了各种定制版本，其中许多是在彼此之上构建的。几乎一年后，Meta 发布了 Llama 3，现在它在[LMSYS 排行榜](https://chat.lmsys.org/?leaderboard)上排名前十。

## 数据安全

开源模型可以自托管，因此提供了控制和数据安全方面的明显优势，这对于企业来说尤为重要。在企业中生产化生成式 AI 应用需要解决敏感用例的数据安全问题。特别是那些在高度监管行业运营的企业，如银行、医疗保健和生命科学，可能会有监管要求。因此，许多企业不愿意与闭源模型提供商共享其敏感或专有数据，尤其是如果无法保证数据不会被用于重新训练 LLM，从而存在数据泄露的风险。

这些担忧可以通过虚拟专用云（VPC）环境或完全本地的自托管环境来解决。虽然许多闭源模型提供商提供 VPC 集成，但自托管仅适用于开源模型。然而，对在本地运行 LLM 框架的兴趣迅速增加，例如[Ollama](https://ollama.com/)，这已经是开发者构建本地管道的第一个迹象。

![基于 2023 年 6 月至 2024 年 3 月期间 Google Trends 数据，全球对搜索词“ollama”的兴趣。100 是该词的最高流行度值。](img/9d33e5d9630592c585edc23d6c526b33.png)

基于从 2023 年 6 月至 2024 年 3 月期间 Google Trends 数据的搜索词“ollama”的全球兴趣。[data from Google Trends between June 2023 and March 2024](https://trends.google.com/trends/explore?date=2023-06-01%202024-03-31&q=ollama&hl=en)。100 是该词的最高流行度值。

## 可定制性

另一个需要考虑的因素是通过微调到特定行业、业务或用例来定制基础模型。未来，我们可以预期大多数组织将开发定制模型，通过减少所需的标记数量来提高准确性、降低延迟和成本，从而使解决方案更具可扩展性。虽然有一些从头开始训练的定制模型，例如[彭博 GPT](https://arxiv.org/abs/2303.17564)，用于金融用例，但这对于许多组织来说不是一个可行的解决方案。开发所谓的基座模型需要技术专长和计算资源，这些通常只有大型研究机构才能获得。相反，通过添加可堆叠的改进，如指令微调或 LoRA，对特定用例进行预训练基础模型的微调是一种更可行的方法。

虽然许多专有模型可以进行微调，但开源模型比闭源模型提供更多的灵活性。在微调开源模型时，甚至可以使用更小、更轻量级的 LLM，这些模型在经过特定用例的微调后，可以达到与大型专有模型相似的性能。此外，在开发 LLM 驱动的应用程序时，较小的模型可以更快地进行迭代，从而缩短上市时间。

## 成本

最后，开源模型可能比闭源模型更具成本效益，尤其是在大规模的生产用例中。虽然闭源模型的主要成本因素是推理成本，但开源模型的成本在于自托管，这些模型通常免费使用。尽管自托管基础设施的设置和维护最初可能导致更高的成本，但在规模扩大时可能更具成本效益。此外，能够利用更小的微调模型，企业可以更好地控制托管成本，因为它们资源消耗较少，从而降低成本。

另一方面，专有模型的推理成本与利用率呈线性增长。根据 a16z 调查[1]，企业经常想避免与闭源模型提供商锁定，其中一个原因是面临意外价格政策变化的风险。正如 a16z 调查[1]中的一个受访者所说，“得到准确的答案值得花钱”，但很明显，当有免费、无限制的替代方案时，专有模型将变得不那么有吸引力。

![封闭源与开源 LLM 在利用率方面的成本比较。（灵感来源于 Sergei Savvov 的“你不需要托管 LLM，对吧？”)](img/59f04e9faafafd5dd7e84056f4deb353.png)

封闭源与开源 LLM 在利用率方面的成本比较。（灵感来源于 Sergei Savvov 的["你不需要托管 LLM，对吧？"](https://betterprogramming.pub/you-dont-need-hosted-llms-do-you-1160b2520526)）

* * *

如 Hugging Face 上的[博客文章](https://huggingface.co/blog/2023-in-llms)所称呼的，2023 年是“开源发布的一年”，我们已看到封闭源模型提供商在策略上的转变迹象。正如 Meta 发布的 Llama 3，发布后排名榜单前 5，这证明了模型提供商从开源其模型中获益。尽管 OpenAI 仍然以 GPT-4 领先排行榜，但我们尚未看到他们向开源模型转变的任何动作。相反，他们已经启用了[较小模型的定制](https://openai.com/blog/introducing-improvements-to-the-fine-tuning-api-and-expanding-our-custom-models-program)。同时，谷歌正在尝试复制 Meta 对其 Llama 模型所做的事情。正如泄露的谷歌内部备忘录[2]所预示的，谷歌旨在建立一个创新发生的平台，以巩固其作为思想领袖和方向制定者的地位。因此，我们可以看到谷歌发布了与其专有 Gemini 模型并行的开源替代品 Gemma。此外，他们通过[Kaggle 竞赛](https://www.kaggle.com/competitions/data-assistants-with-gemma)推动其发展，以鼓励社区发布 Gemma 的变体。

![Llama-3–70b-Instruct 在 LMSYS Chatbot Arena 排行榜上排名第 5，截至 2024 年 4 月 19 日为唯一开源模型](img/a4d8130552ccb550392dca3f23cd7993.png)

Llama-3–70b-Instruct 在[LMSYS Chatbot Arena 排行榜](https://chat.lmsys.org/?leaderboard)上排名第 5，这是截至 2024 年 4 月 19 日的唯一开源模型

总结来说，我们预计在不久的将来，封闭源模型在受欢迎程度上会向开源模型转变。正如讨论的那样，四个关键因素是性能、数据安全、可定制性和成本。

* * *

## 喜欢这个故事吗？

[**免费订阅**](https://medium.com/subscribe/@iamleonie)以获取我发布新故事的提醒。

> [**每当 Leonie Monigatti 发布内容时，都会收到电子邮件**](https://medium.com/@iamleonie/subscribe)

*在[LinkedIn](https://www.linkedin.com/in/804250ab/)*、[Twitter](https://twitter.com/helloiamleonie)和[Kaggle](https://www.kaggle.com/iamleonie)!*上找到我！

## 参考文献

### 文献资料

[1] [Sarah Wang](https://a16z.com/author/sarah-wang/)和[Shangda Xu](https://a16z.com/author/shangda-xu/)在 Andreessen Horowitz（2024）。[企业构建和购买生成式 AI 的 16 项变化](https://a16z.com/generative-ai-enterprise-2024/)。（访问日期：2024 年 4 月 20 日）。

[2] [Dylan Patel](https://substack.com/@semianalysis) 和 [Afzal Ahmad](https://substack.com/profile/112610384-afzal-ahmad) 在 (2023) 中。 [谷歌搜索 "我们没有任何护城河，OpenAI 也没有"](https://www.semianalysis.com/p/google-we-have-no-moat-and-neither).

### 图片

如果没有其他说明，所有图片均由作者创作。
