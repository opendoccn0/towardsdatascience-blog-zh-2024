# “化学直觉的火花”——以及 AlphaFold 3 的巨大局限性！

> 原文：[`towardsdatascience.com/sparks-of-chemical-intuition-and-gross-limitations-in-alphafold-3-8487ba4dfb53`](https://towardsdatascience.com/sparks-of-chemical-intuition-and-gross-limitations-in-alphafold-3-8487ba4dfb53)

![作者组成的图。](img/3673d291fabbac45a882dcb68347cedc.png)

作者组成的图。

### 目录

**– 引言**

+   **AlphaFold 3 是什么以及它如何区别于之前的版本** *超越蛋白质* *社区黑客努力 –* P**roblems With Proteins, Including Some That AlphaFold 2 Didn’t Suffer From

+   AlphaFold 3（不知道的）关于脂质物理化学的知识

+   膜中的蛋白质

+   蛋白-核酸复合物

+   蛋白质中的离子和金属位点 ***蛋白质中的金属离子*** – 讨论 和 结论 **对结构生物学家的影响** *对 AI 和数据科学爱好者的启示*

## 引言

就在 3 周前，AlphaFold 3 作为 DeepMind（以及 Isomorphic Lab，另一家与谷歌有关的公司）最新将 AI 应用于理解生物学原子层面问题的工具而诞生。正如我在一篇专门的文章中详细介绍的，AlphaFold 3 在蛋白质结构预测领域迈出了重要的一步，因为与它的前辈不同，它现在不仅可以解析和建模蛋白质及其相互之间的复合物，还可以解析和建模与离子、小分子和核酸的复合物：

> [**谷歌的 AI 公司再次出击：AlphaFold 3 现在覆盖了结构生物学的更多领域**](https://towardsdatascience.com/googles-ai-companies-strike-again-alphafold-3-now-spans-even-more-of-structural-biology-67fb8fd14305)

拥有这类工具（AlphaFold 3 虽然不是第一个也不是唯一一个，[正如我在这里报道的](https://medium.com/advances-in-biological-science/alphafold-and-other-ai-tools-for-molecular-structure-go-beyond-proteins-65a909b9c5b0)），生物学即将迎来一场新的革命。是的，通过最后一句话，我想要表达的是，AlphaFold 3 可能还没有达到那里，尽管它无疑标志着一个非常有希望的道路。如果我们有一天能够拥有一个真正准确可靠的 AlphaFold 3 版本，那么生物学、生物技术和制药的世界将永远改变。就像如果 AlphaFold 3 的任何替代方案解决了这个问题：

> [**AlphaFold 和其他 AI 工具在分子结构预测中超越了蛋白质**](https://medium.com/advances-in-biological-science/alphafold-and-other-ai-tools-for-molecular-structure-go-beyond-proteins-65a909b9c5b0)

现在，你可能认为你正在阅读的这篇文章的标题听起来有点像点击诱饵。我从微软的预印本中偷来了这个想法，其标题暗示 GPT-4 展示了“人工智能的火花”：

> [**挑衅性地说，微软研究人员表示他们在 GPT-4 中发现了“人工智能的火花”**](https://pub.towardsai.net/provocatively-microsoft-researchers-say-they-found-sparks-of-artificial-intelligence-in-gpt-4-e1120f8bd058)

而重点正是如此：我的标题旨在预测关于 DeepMind 最新生物分子结构预测模型的几个有趣观察，该模型似乎“学习”了一些基本的化学规则。但是，是的，正如我的标题所传达的，AlphaFold 3 甚至在一些相当简单的概念上犯了错误，包括一些 AlphaFold 2 处理得当的概念！继续阅读以了解所有这些内容，这些内容是从科学家在 AlphaFoldServer.com 上使用 AlphaFold 3 进行的大量测试中提炼出来的——目前这是唯一使用该程序的方式，因为尚未发布代码或可执行文件（本身就是一个严重的问题，你可以在[这里](https://medium.com/predict/a-race-just-began-to-open-source-alphafold-3-9b9d32d22f5e)了解更多信息)。

## AlphaFold 3 是什么以及它如何区别于前版本

在细胞内，蛋白质执行各种功能，包括催化反应、复制和转录 DNA、响应刺激、为细胞提供结构，以及更多。所有这些功能都依赖于蛋白质的三维结构，以及它们与其他成分构成的三维结构。同样，在生物技术和临床医学中，蛋白质作为酶、佐剂、笼子等是必不可少的。要深入了解蛋白质，以便操纵其功能以针对疾病、开发新产品，或者仅仅是为了在原子层面上理解生命，都需要我们了解它们在原子层面的三维结构。

传统上，确定蛋白质的结构非常费力，这也是为什么 AlphaFold 2 通过允许相当准确地预测蛋白质结构以及可靠的置信度分数而彻底改变了该领域。尽管这并没有真正取代实验，但它大大减少了进行实验结构确定的需求，甚至有助于实验的执行。你可以在我的一些以前的文章中了解更多关于 AlphaFold 2 的信息：

> [**AlphaFold 博客文章指南**](https://lucianosphere.medium.com/guide-to-my-blog-articles-on-alphafold-39c10a7dad7f)

### 超越蛋白质

蛋白质通常在复合体中发挥作用，与其他蛋白质、核酸（DNA/RNA）、离子以及构成底物、产物、调节剂、信使等各种小分子相互作用。理解这些复合体对于应用和基础生物学至关重要，因为例如，药物发现（即寻找或设计新药的过程）基于利用不同分子之间发生的相互作用。

与专注于单个蛋白质及其复合物但只考虑蛋白质成分的 AlphaFold 2 不同，AlphaFold 3 在统一框架内模型化生物分子相互作用，这个框架不仅包括蛋白质，还包括核酸、离子和小分子，使科学家能够模型化更完整的组装，更好地模拟生物分子如何相互作用。除了理解蛋白质之外的多种分子，AlphaFold 3 还引入了几个架构变化，这些变化有助于提高准确性、速度，并且据说减少了错误、问题和幻觉。AlphaFold 3 突显了谷歌对生物研究 AI 的深厚兴趣，这承诺通过特别提供全新的方法来寻找和设计临床化合物，如抗生素、癌症效应物等，在疾病理解和治疗方面取得突破。

现在对于 AlphaFold 3 所承诺的所有这些极其重要的应用来说，一个很大的限制是我们并不非常清楚它的效果如何。考虑到与 AlphaFold 3 论文修订相关的许多问题（参见[本文末尾此处](https://medium.com/towards-data-science/googles-ai-companies-strike-again-alphafold-3-now-spans-even-more-of-structural-biology-67fb8fd14305)），熟悉这个模型，尤其是它的能力和局限性，结果证明比 AlphaFold 2 要困难得多，因为 AlphaFold 3 并不那么开放，科学家们只能通过一个服务器使用它，这个服务器对运行次数和参数调整都有相当严格的限制。

> AlphaFold 3 承诺的所有应用的一个大限制是我们并不非常清楚它的效果如何。[这就是为什么目前正在进行的社区测试工作如此重要的原因。]

### 社区黑客努力

然而，在可能范围内，社区正在以非常富有想象力的方式大量尝试 AlphaFold 3（通过 AlphaFoldServer.com，这是使用此模型的唯一可能方式），并将结果发布到 X 的/ Twitter 的 AlphaFold 3 社区。我一直在密切关注这些帖子，并整理了一份长长的有趣报告列表，其中一些是积极的，一些是消极的。在这里，我将向您展示一些最近的成功案例，其中许多展示了“化学直觉的火花”，而其他一些则展示了重要的失败。这些观察结果共同强调了 AlphaFold 3 可能作为一个生成假设和加速工作的工具非常强大，但它仍然（非常！）远未成为实验的可靠替代品。

在我们深入探讨这篇帖子的丰富内容之前，如果你想了解更多关于学术界和谷歌为开源 AlphaFold 3 版本而进行的“战斗”，该版本可以比论文中展示的进行更深入的基准测试，请查看[这篇文章](https://medium.com/predict/a-race-just-began-to-open-source-alphafold-3-9b9d32d22f5e)。正如它所指出的，AlphaFold 3 的完全开源版本将允许研究人员更好地理解模型的工作原理，它的局限性和能力是什么，也许最终可以纠正一些问题和偏见，甚至可能扩展其能力。正如我在这里所发展的，许多科学家已经在 AlphaFold 3 服务器上尝试这样做，在可能运行的测试范围内对其进行黑客攻击。

## 首先，蛋白质的问题，包括 AlphaFold 2 没有遇到的一些问题

DeepMind 主要将 AlphaFold 3 作为一款理解蛋白质结构生物学之外的工具，但它们在其论文中也确实提到，它在蛋白质建模方面优于 AlphaFold 2，尤其是在蛋白质-蛋白质复合体方面。

然而，至少在两个主要方面已经报道了蛋白质建模的严重问题。首先，在模型发布后的第 1 天，哈佛大学的助理教授 Lucas Farnung 报告说，AlphaFold 3 将许多无结构区域折叠成螺旋状。后来许多其他用户也报告了相同的问题。幸运的是，正如 Farnung 本人所承认的，这些螺旋结构大部分被 AlphaFold 3 以低置信度（低 pLDDT）标记，因此不太可能得出错误的结果。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/LucasFarnung/status/1788258243074203685&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/LucasFarnung/status/1788258243074203685&image=)

有趣的是，过度生产螺旋结构的问题似乎影响了其他使用骨架扩散的蛋白质 AI 模型，如 Chroma 和 RoseTTAFold-AA。请注意，AlphaFold 2 不使用任何扩散元素，因此它没有这个问题。

第二种是一种相当“病态”的行为，这种问题在 AlphaFold 2 上就已经出现，但随后被 AlphaFold 2 修正了——多聚体，现在随着 AlphaFold 3 再次出现：有时，显然对于相当大的蛋白质来说，但这一点还不十分明确，多个本应形成复合体的蛋白质折叠在相同的空间中，从而实际上相互碰撞。德克萨斯大学奥斯汀分校的 Edward Marcotte 教授在 X/Twitter 上展示了一个相当清晰的例子：

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/edward_marcotte/status/1790111199197069518&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/edward_marcotte/status/1790111199197069518&image=)

正如他所说的，尽管结构在物理上是不可能的，AlphaFold 3 对这一预测相当自信。他进一步解释说，“很难判断 AF3 是否在使用先前已知的结构作为模板，因为服务器功能有限，无法选择不使用模板。”这使运行可能揭示所有这些发生原因的测试变得复杂，就像可以用开源的 AlphaFold 2 一样。

最后在这一节中，我将向您介绍 Jan Kosinski 的见解，他尝试使用 AlphaFold 3 网络服务器来建模一个由 PDB 发布的大型蛋白质复合物，这个复合物很可能是在 DeepMind 训练模型所使用的截止日期之后发布的。总结一下（查看他的帖子以获取详细信息），他发现尽管 AlphaFold 3 构建了一些良好的局部排列，但模型整体上与已知的（实验确定的）结构相差甚远。然而，从好的方面来看，他发现 AlphaFold 3 的质量评分是稳健的，这证实了只有局部排列和一些链间接触是可靠的，但并非许多其他结构特征。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/jankosinski/status/1790392794139533712&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/jankosinski/status/1790392794139533712&image=)

总结来说，这一节的第一部分告诉我们，即使是纯蛋白质建模 AlphaFold 3 仍未完全掌握，而且在某些问题上与 AlphaFold 2 相比处于不利地位。幸运的是，尽管如此，所有报告都一致显示质量估计是可靠的。

## AlphaFold 3（不知道的）关于脂质物理化学的知识

在 AlphaFoldServer 上可用于建模的有限分子集合中，有一些类别的脂质可用。首先近似地，你可以将脂质视为油，它们倾向于通过聚集成各种结构（如胶束、双层等）来与水分离。一些蛋白质可以反过来插入到这些结构中，例如所谓的“膜蛋白”。

这些分子在训练数据集中比蛋白质少得多，它们主要出现在与蛋白质结合的状态，而不是形成任何富含脂质的结构。因此，了解当多个脂质分子放在一起时 AlphaFold 3 的预测结果非常重要。研究人员和科学家的测试揭示了一些有趣的结果。

莱斯本大学助理教授和分子艺术家弗朗西斯科·恩古伊塔（Francisco Enguita）使用了 250 种脂质作为输入，并观察到 AlphaFold 3 能够生成具有惊人（且不切实际！）刚性的脂质构象的胶束状结构。这表明，尽管 AlphaFold 3 可以预测脂质组装的一些方面，但它可能过于简化了生物膜中脂质分子的流动和动态特性。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/fenguita/status/1789543098286039449&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/fenguita/status/1789543098286039449&image=)

此外，恩古伊塔还指出了一个特定的趋势：随着脂质分子数量的增加，模型倾向于促进胶束形成，但往往忽略了关键的蛋白质-脂质相互作用。这是一个重要的限制，因为许多生物膜依赖于脂质和蛋白质之间复杂的相互作用来正常工作。他还提到了每个入口脂质数量的限制，上限为 50 个配体分子，尽管可以通过在多个入口添加更多脂质来规避这一限制。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/fenguita/status/1789177480667959728&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/fenguita/status/1789177480667959728&image=)

卡雷尔·克拉普尼克·贝尔卡（Karel Krápník Berka），一位理论物理化学家和生物信息学家，进一步探讨了 AlphaFold 3 与游离脂肪酸的极限。他测试了三种类型脂肪酸的最大数量：油酸（OLA）、棕榈酸（PLM）和肉豆蔻酸（MYR）。他的发现相当引人注目：尽管 OLA 和 MYR 倾向于形成双层状结构，但 PLM 更倾向于形成胶束状结构。这种可变性突显了 AlphaFold 3 在处理不同脂质类型时的不一致性以及其对脂质物理化学的有限理解。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/caco3cz/status/1789758622920040698&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/caco3cz/status/1789758622920040698&image=)

总结来说，这些科学家分享的经验突出了 AlphaFold 3 在脂质建模中的几个关键局限性。首先，积极的一面是，该模型确实捕捉到了脂质的“油状”行为，因为它总是试图隐藏其疏水（即“不喜欢水”）的尾部，而将极性（即“喜欢水”）的头部暴露于溶剂中。然而，在负面方面，AlphaFold 3 以过于刚性的方式模拟脂质，未能捕捉到它们的自然灵活性，因此无法模拟生物膜的流动性。随着脂质数量的增加，似乎也存在一些偏向形成类似胶束的结构，可能会忽略其他重要的结构形成，如双层膜。

不幸的是，对每个条目中脂质数量的限制为模拟大型且更复杂的脂质组装带来了挑战。

需要记住的是，脂质在蛋白质数据银行中主要作为与蛋白质以少量结合的分子出现，很少形成大型的纯脂质组装。因此，要求 AlphaFold 3 正确构建这样的组装是过度的，这些测试只是简单地用来探测其局限性。

## 膜中的蛋白质

一些帖子进一步探讨了一个非常有趣的问题：AlphaFold 3 能有多好地预测蛋白质如何嵌入到膜中？看，许多蛋白质显示出具有油状特性的表面区域，这使得它们可以嵌入到膜中。

虽然有专门的方法和程序来计算蛋白质是否以及如何与膜相互作用，但当然很有兴趣知道 AlphaFold 3 是否“知道”一些关于这个的信息。因此，研究人员尝试将蛋白质与许多脂质分子一起运行……并得到了一些有趣的结果！

在这里，卡雷尔·克拉普尼克·贝尔卡（Karel Krápník Berka）向 AlphaFold 3 提供了具有对脂质有亲和力的α螺旋的蛋白质序列，以及几个油酸分子。他发现 AlphaFold 3 确实通过其专门的螺旋使蛋白质与油酸分子相互作用，这很有道理：

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/caco3cz/status/1788951918867268029&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/caco3cz/status/1788951918867268029&image=)

约翰·科辛斯基教授（Prof. Jan Kosinski）报告了另一种蛋白质的类似结果：

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/jankosinski/status/1789062090205921768&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/jankosinski/status/1789062090205921768&image=)

必斯塔法·特金纳博士（Dr. Mustafa Tekpinar）进一步表明，AlphaFold 3 能够正确组装由 5 个蛋白质副本组成的膜复合物：

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/mtekpinar/status/1789240497782804551&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/mtekpinar/status/1789240497782804551&image=)

弗朗西斯科·恩吉图塔教授（Prof. Francisco Enguita）展示了，就像上面提到的其他人一样，AlphaFold 3 能够根据蛋白质的序列和脂质列表正确地模拟膜内的蛋白质；然而，他也报告说，脂质数量的增加有利于形成类似胶束的结构，这会将蛋白质推出去，这在原则上是不预期的。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/fenguita/status/1789177480667959728&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/fenguita/status/1789177480667959728&image=)

## 蛋白质-核酸复合物

核酸，主要是 DNA 和 RNA，是生物学的核心，也是蛋白质相互作用的主题。理解蛋白质-核酸相互作用对于基础生物学以及现代生物技术都很重要，尤其是在基因编辑的 Crispr-Cas9 技术方面。

事实上，意大利特伦托大学的博士生马泰奥·西西亚尼（Matteo Ciciani）发现，AlphaFold 3 能够准确预测 Cas9 蛋白、特定 RNA 和目标 DNA 之间的复杂结构，即使在 AlphaFold 3 训练时蛋白质数据银行中可用的蛋白质与中间相似度的情况下：

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/matteo_ciciani/status/1788956790157144446&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/matteo_ciciani/status/1788956790157144446&image=)

在其他一些特别有趣的例子中，弗朗西斯科·恩吉图塔（Francisco Enguita）报告说，一种特殊类型的 RNA（称为 miRNA）及其处理这些核酸的蛋白质的模型可以为他的研究提供有用的见解：

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/fenguita/status/1788832778517135392&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/fenguita/status/1788832778517135392&image=)

Jan Kosinski 的测试也极为有趣，这些测试表明 AlphaFold 3 不仅能够产生蛋白质-DNA 结合的合理模型，还能产生损害蛋白质对 DNA 特定识别的突变模型！

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/jankosinski/status/1788532231939453015&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/jankosinski/status/1788532231939453015&image=)

在这里，Jan Kosinski 展示了 AlphaFold 3 如何正确预测 DNA 修复酶（以下示例中的 MutS）旨在识别 DNA 中的碱基错配，并将修复酶定位在正确的位置以便进行作用：

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/jankosinski/status/1788283743423045642&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/jankosinski/status/1788283743423045642&image=)

同一作者进行的其他测试证实了预期，就像蛋白质一样，AlphaFold 3 在预测复杂 RNA 分子的结构方面并不完美：

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/jankosinski/status/1790839094915788911&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/jankosinski/status/1790839094915788911&image=)

## 蛋白质中的离子和金属位点

离子是来自溶解在水中的盐的单个离子或小离子团。例如，当氯化钠（NaCl）这种食盐溶解在水中时，你再也看不到它了，因为它已经解离成单个的 Na+ 和 Cl- 离子，与水形成了一个均匀的相。通常，没有蛋白质或核酸预测程序会模拟离子，尽管在许多情况下它们非常重要。例如，核酸通常会结合镁，许多蛋白质含有对稳定结构重要的金属离子，如钙，或者像锌、铜、铁等其他对它们执行其功能重要的金属离子。

首先，一个相当糟糕但富有洞察力的例子。伦敦玛丽女王大学的讲师 Wojciech Kopec 观察到，当你向 AlphaFold 3 提供许多离子时，它开始将它们放置在 X 射线结构中已知被水分子占据的位置。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/wojciechkopec3/status/1788862252726018071&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/wojciechkopec3/status/1788862252726018071&image=)

如柏林自由大学和微软探索人工智能在化学和结构生物学应用团队的弗兰克·诺伊（Frank Noe）评论的那样，“*这是一种结构预测方法，而不是物理模拟器*。”然后他又进一步解释：“*它确实学习了一些物理/化学知识，但它并没有被训练去预测与 PDB 条目非常不同的物理条件和分子设置*。”当其他人回应时，我认为尝试一下仍然值得，看看会发生什么，并了解模型知道多少，即使这可能非常有限！

在另一种类型的测试中，澳大利亚昆士兰大学的蒂莫西·迪格南（Prof. Timothy Duignan）教授发现，AlphaFold 3 可以大致正确地分离溶液中的某些离子，而对于其他离子则失败——即使更复杂的模拟方法也做不到这一点。

在结束这一节时，重要的是要强调 AlphaFold 3 既没有打算也没有预期能够正确地模拟多个离子系统，而只是模拟蛋白质和核酸特定区域的少量结合离子。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/TimothyDuignan/status/1789594142789820578&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/TimothyDuignan/status/1789594142789820578&image=)

### 蛋白质中的金属离子

许多蛋白质具有高度特异性的金属离子结合位点，这些位点可以具有结构或功能作用。在蛋白质中预测这些位点至关重要，这是一个涉及找到蛋白质中哪些原子将与金属离子相互作用以及如何相互作用的问题，即从几何形状、键合强度等方面来说。

瑞士洛桑联邦理工学院（EPFL）的博士研究生西蒙·杜尔（Simon Duerr）将 AlphaFold 3 作为一个工具，与其他专门为此目的设计的工具一起预测含有金属离子的蛋白质结构进行了比较。他发现 AlphaFold 3 与专用工具一样好，甚至对改变金属离子结合的突变敏感。此外，当使用比预期与蛋白质紧密结合的金属离子更多的金属离子时，AlphaFold 3 将多余的离子拟合到与基本物理化学相符的位置。此外，结合金属离子的残基采取与结合一致的构象。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/simonduerr/status/1797543430287216766&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/simonduerr/status/1797543430287216766&image=)

杜尔进一步指出，然而，AlphaFold3 仍然对其在训练期间看到的有序蛋白质存在偏见，并且它无法预测金属结合引起的构象变化。同样，它也无法推广到训练期间未见过的新的金属结合基序。

杜尔刚刚发布了一篇预印本，详细描述了他的测试结果，链接如下：

> [**使用共折叠方法预测金属-蛋白质相互作用：现状**](https://www.biorxiv.org/content/10.1101/2024.05.28.596236v1)

## 讨论和结论

很明显，尽管 AlphaFold 3 取得了许多进步，但它仍然面临几个挑战；特别是，它似乎在建模仅蛋白质的系统方面并不比 AlphaFold 2 好得多——实际上犯了一些它的前辈不会犯的错误。

另一方面，AlphaFold 3 能够学习一些它本不应该学习的化学/物理知识，我称之为“化学直觉的火花”。这些体现在模型生成蛋白质-核酸复合物中准确的局部排列和重新排列的能力上，例如在核酸分子对中引入碱基不匹配时；还有在存在可以自我组装的多种脂质时，意外地能够模拟脂质-脂质和蛋白质-脂质相互作用，甚至预测一些（即使是非常粗略的）离子行为方面。

正如你们在这里看到的无数例子中所示，社区驱动的努力来测试和推动 AlphaFold 3 的边界是无价的。尽管这些实验受到对模型有限访问的限制，但它们提供了对其能力和局限性的关键见解。

最近作为预印本发布的非常有趣的基准测试将 AlphaFold 3 应用于关注结合能的数据集，揭示了它学习独特信息并与力场、基于轮廓和其他深度学习方法协同工作，以预测突变对蛋白质-蛋白质相互作用的影响。该工作的作者结论是，AlphaFold 3 通过学习更平滑的能量景观来捕捉突变的全局效应，但缺乏力场方法提供的详细原子建模，他们提出将这些方法结合起来可能是一个有希望的未来方向：

> [**AlphaFold3，预测突变对蛋白质-蛋白质相互作用影响的秘密配方**](https://www.biorxiv.org/content/10.1101/2024.05.25.595871v1.full)

除了进一步测试 AlphaFold 3 的功率和局限性之外，对 AlphaFold 3 开源版本的持续推动至关重要，因为它将允许研究人员更好地理解和改进该模型，就像他们对之前的版本所做的那样。

### **针对结构生物学家**

接下来，给那些希望从 AlphaFold 3 在实验或计算结构生物学研究中的调查中受益的最终用户的信息。AlphaFold 3 显然是一个强大的工具，可能会显著推进生物分子结构预测，可能不如 AlphaFold 2 那么大——那个确实是革命性的——但确实开辟了几个有趣的途径。然而，它仍然只是一个工具，而不是终极解决方案，需要持续的实验验证和改进。像往常一样，对于这类工具，保持平衡的视角至关重要，既要认识到其突破性的潜力，也要认识到其当前的局限性。

### **对 AI 和数据科学爱好者的影响**

对于对 AI 和数据科学感兴趣但不是结构生物学的人来说，这也包含了一条信息。与它的前辈不同，但类似，AlphaFold 3 是一个相当复杂的 AI 工具，集成了大量非常现代的概念，无疑是技术的前沿。因此，每个在 AI 领域工作的人都可以通过尝试理解该模型的工作原理、它学到了什么（这里有一个特殊点，因为我打算展示！）、它的优势和局限性等，找到一些有价值的信息。

尤其是 AlphaFold 3 预测复杂生物分子相互作用的能力展示了深度学习解决复杂问题的潜力，在此案例中应用于科学领域，但从原则上讲，适用于任何数据丰富的其他领域。然而，尽管 AlphaFold 3 拥有令人印象深刻的性能，但其局限性也突显了进一步思考如何改进 AI 模型的重要性。

另一个值得学习的是对 AlphaFold 3 开源版本的持续推动，这强调了社区合作和透明度在推进研究（在此案例中为 AI 研究）中的角色。这不仅仅局限于自然科学领域的 AI 模型；例如，我们已经看到 Meta 的 LLAMA 大型语言模型和 OpenAI 的 Whisper 模型都是开源的。

对于 AI 爱好者来说，AlphaFold 3 是 AI 对我们世界产生真正变革性潜力的又一例证。

* * *

***[www.lucianoabriata.com](https://www.lucianoabriata.com/)** 我会写关于我广泛兴趣范围内的一切：自然、科学、技术、编程等。**通过电子邮件订阅以获取我的新故事**[Subscribe to get my new stories](https://lucianosphere.medium.com/subscribe)。**关于小型工作咨询**，请查看我的**[服务页面](https://lucianoabriata.altervista.org/services/index.html)**。您可以通过**[这里联系我](https://lucianoabriata.altervista.org/office/contact.html)**。您还可以**[在这里给我打赏](https://paypal.me/LAbriata)**.*
