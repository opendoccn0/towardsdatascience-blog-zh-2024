# 为什么 2024 年诺贝尔化学奖（AI 化学）如此重要

> 原文：[`towardsdatascience.com/why-the-2024-nobel-prize-in-ai-for-chemistry-matters-so-much-a06126cb5ca3`](https://towardsdatascience.com/why-the-2024-nobel-prize-in-ai-for-chemistry-matters-so-much-a06126cb5ca3)

**总之：因为这一诺贝尔奖背后的研究和开发不仅解锁了新的生物学，还解锁了新的计算机科学，所有这些都直接导致了人类在各个方面的进步。**

2024 年诺贝尔化学奖，授予利用 AI 在蛋白质结构预测和设计方面取得突破性进展的研究，反映了我们（化学与生物学交叉领域的科学家）正在经历的转型时刻。在另一个诺贝尔奖前一天颁发给那些开发了 AI 基础的人之后，这一点更加引人注目。

在其核心，利用 AI 可靠地预测蛋白质结构的能力正在重塑基础和应用生物研究。此外，DeepMind 和贝克教授蛋白质设计研究所的工作为许多其他领域奠定了基础，实际上是一个庞大的社区，可以在此基础上进行建设。您在我的总结中已经窥见一斑，但让我们深入探讨，因为我将引导您进入其他博客文章，我在那里更深入地探讨了这些子主题。

### **解锁基础生物研究**

实验性地确定蛋白质结构是一个缓慢而痛苦的过程。缓慢、耗时、昂贵，而且充满了挫折，因为许多蛋白质甚至无法以适合研究的形式生产。如 X 射线晶体学或冷冻电子显微镜等实验方法需要大量的资源、时间和精力，有时甚至完全失败。

这也是为什么我们科学家几十年来一直梦想着存在能够用 3D 分子模型以及它们的动态和相互作用形式的预测来取代所有昂贵且困难的实验工作的计算机程序。实际上，我们一直在梦想着这一点！在由一个专门的联盟 CASP 跟踪的几十年几乎没有任何进展之后，DeepMind 的 AlphaFold 2 打破了这一局面：

> [**结构预测关键评估（CASP）：超过 25 年追踪状态…**](https://lucianosphere.medium.com/the-critical-assessment-of-structure-prediction-casp-over-a-quarter-century-tracking-the-state-bde0a92b3680)
> 
> [**AlphaFold 博客文章指南**](https://lucianosphere.medium.com/guide-to-my-blog-articles-on-alphafold-39c10a7dad7f)

这些基于 AI 的分子结构预测已经改变了所谓的*结构生物学*（在原子水平上研究的生物学）的游戏规则，它允许科学家们快速确定（或者更确切地说，以高置信度*预测*）这些结构，甚至不需要极其强大的计算机。

此外，这一突破还解锁了之前由于实验瓶颈而受阻的整个生物学领域。

### **革命性应用**

在实际层面，可靠地预测蛋白质结构为药物发现和酶工程开辟了新的途径，彻底改变了制药和生物技术产业，以及医疗保健和生物技术制造。研究人员现在可以更快地设计新的药物、工业酶和其他生物技术应用，从而带来可以解决健康、能源和环境紧迫挑战的创新。

更不用说最新的 AlphaFold，版本 3，以及来自 Baker 教授（现在是诺贝尔奖获得者）实验室的结构预测软件，它们都能够处理和模拟蛋白质及其与许多其他生物相关分子的复合物的 3D 结构：

> [**AlphaFold 3 中的“化学直觉火花”——以及巨大的局限性！”**](https://towardsdatascience.com/sparks-of-chemical-intuition-and-gross-limitations-in-alphafold-3-8487ba4dfb53)
> 
> [**AlphaFold 和其他用于分子结构的 AI 工具超越蛋白质**](https://medium.com/advances-in-biological-science/alphafold-and-other-ai-tools-for-molecular-structure-go-beyond-proteins-65a909b9c5b0)

### **超越结构预测：蛋白质设计！**

这项诺贝尔奖的一个主要方面，尽管 DeepMind 的人也在从事这项工作，但并没有直接触及他们，那就是 AI 在从头设计全新蛋白质方面的飞跃。这个领域由 Baker 教授领导，他甚至在没有 AI 的情况下也取得了令人印象深刻的成果，AI 驱动的技术将其提升到了新的高度。设计新型蛋白质的能力具有深远的影响，从创造更有效的治疗方法到构建自然界中根本不存在的蛋白质功能。

通过这种方式，我们可以设计出远离自然界中任何潜在解决方案的药物、酶和其他分子。

你可以在这里了解更多关于蛋白质设计的知识：

> [**蛋白质设计机器学习时代，总结为四种关键方法**](https://towardsdatascience.com/the-era-of-machine-learning-for-protein-design-summarized-in-four-key-methods-d6f1dac5de96)

### 解锁新的 AI

DeepMind 与 AlphaFold 2 的合作产生了最显著的影响之一，正如他们在开创性的 *Nature* 期刊论文中概述的那样，那就是它解锁了新的数学框架、算法和概念，这些概念随后被更广泛的 AI 和科学界反复采用和改编。

在几个要素中，可能这些是关键的：

+   AlphaFold 2 成功的关键是其*Evoformer*模块，这是一个当时新颖的神经网络架构，显著推进了进化数据（多重序列比对，MSAs）的使用方式。传统上，MSAs 帮助科学家识别进化关系，但“离线”，即不是作为预测蛋白质结构的同一神经网络的一部分。这很有帮助，但 DeepMind 的创新解决了其缺点。事实上，AlphaFold 2 的 Evoformer 通过在整个网络中交换序列和结构表示之间的信息，迭代地改进预测。这个反馈循环使 AlphaFold 2 能够快速高效地达到高度准确的结构模型，即使是对于复杂的蛋白质，它利用 MSA 中包含的信息的方式也发生了根本性的变化，最重要的是，它更加稳健。

+   另一项关键创新是在神经网络中使用注意力机制，这使得 AlphaFold 2 能够将蛋白质建模为空间图，其中氨基酸被表示为节点。这种基于图的方法使系统能够以前所未有的方式推理蛋白质结构中的物理和进化相互作用。特别是，注意力机制使它能够理解蛋白质序列中相隔甚远但在空间上接近的氨基酸（蛋白质构建块）之间的结构关系。

AlphaFold 2 背后的创新架构，特别是其使用注意力机制和神经网络，为计算生物学设定了新的标准。这些进步不仅革命了蛋白质结构预测，还为解决其他领域的复杂问题提供了蓝图，例如基因组学、药物发现，甚至气候建模。

最重要的，通过公开其代码和方法，DeepMind 引发了一波创新浪潮，激励其他计算机科学家将类似技术应用于各个学科，以开发最先进的 AI 模型，进一步扩展了他们现在获得诺贝尔奖的工作范围。不幸的是，这种情况并没有发生在他们随后的模型 AlphaFold 3 中；但幸运的是，其他人正在取得进展：

> [**开源 AlphaFold 3“竞赛”中的首批获胜者出现**](https://pub.towardsai.net/first-winners-emerge-in-the-race-to-open-source-alphafold-3-a751d3abee7c)

* * *

*[www.lucianoabriata.com](https://www.lucianoabriata.com/) 我会写关于我广泛兴趣范围内的一切：自然、科学、技术、编程等。[通过电子邮件订阅以获取我的新故事](https://lucianosphere.medium.com/subscribe)。关于小型工作，请查看我的[服务页面](https://lucianoabriata.altervista.org/services/index.html)。您可以通过[这里](https://lucianoabriata.altervista.org/office/contact.html)与我联系。您可以通过[这里](https://paypal.me/LAbriata)给我小费。
