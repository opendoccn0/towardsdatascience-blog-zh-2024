# AlphaFold 之外：LLM 在医学中的未来

> 原文：[`towardsdatascience.com/beyond-alphafold-the-future-of-llm-in-medicine-42c10e302183`](https://towardsdatascience.com/beyond-alphafold-the-future-of-llm-in-medicine-42c10e302183)

### |ALPHAFOLD3|LLMs|LLMs & MEDICINE|

![作者使用 AI 制作的图片](img/a7e8a9faa5d8d241f48982074f009324.png)

作者使用 AI 制作的图片

> 在真正的开源中，你有权掌控自己的命运。 —— 林纳斯·托瓦兹

AlphaFold3 虽然发布了，但在 DeepMind 并没有像预期那样受到热烈的欢迎。无论如何，这又是生物学面临的一场革命的一个新篇章。LLMs 正在改变医学和制药领域。在 AlphaFold2 发布三年后，计算生物学已经发生了变化，是时候进行一些思考了。

+   为什么 AlphaFold3 既是转折点，又是好坏参半的转折点？

+   为什么研究界如此失望？

+   风向如何变化？社区如何回应？

+   LLMs 在生物学中的未来会怎样？

**我们在本文中讨论这个问题。**

* * *

## AlphaFold3 的到来

当[AlphaFold2](https://www.nature.com/articles/s41586-021-03819-2)宣布时，它似乎标志着革命的曙光。近一个世纪以来，从蛋白质的结构预测其结构似乎是一项超出我们当前技术能力的工作。近五十年，计算生物学一直在试图理解决定蛋白质形态的神秘规则。

**2021 年，[AlphaFold2](https://www.nature.com/articles/s41586-021-03819-2)似乎已经[解决了问题](https://www.ebi.ac.uk/training/online/courses/alphafold/validation-and-impact/how-have-alphafolds-predictions-of-protein-structure-been-validated/)。** 的确，该模型在预测准确度上达到了前所未有的水平。社区对其潜力和对未来在研究和工业领域的影响感到兴奋。

> [**用生命之语：AlphaFold2 及其如何改变生物学**](https://towardsdatascience.com/speaking-the-language-of-life-how-alphafold2-and-co-are-changing-biology-97cff7496221)

![使用 AlphaFold2 进行的预测。图片来源：这里，许可证：这里](img/24112eaf4ebd81e98a5c8e4d4d4fda7f.png)

使用 AlphaFold2 进行的预测。图片来源：[这里](https://creativecommons.org/licenses/by/4.0/)，许可证：这里

**几天前，科学界再次兴奋起来：DeepMind 发布了[AlphaFold3](https://www.nature.com/articles/s41586-024-07487-w)。**

第一个问题可能是：如果蛋白质折叠问题被认为已经解决，为什么还需要新的 AlphaFold？

> 实际上，蛋白质折叠预测只是开始。

AlphaFold2 是革命性的，因为它在预测单链蛋白质结构方面表现出极高的准确性。然而，这既是蛋白质折叠问题的一个特殊情况，也是科学界对理解蛋白质结构的兴趣所在。

自从其发表以来，几个小组都对扩展 AlphaFold2 的功能感兴趣。例如，后来推出了一种名为 [AlphaFold-Multimer](https://www.biorxiv.org/content/10.1101/2021.10.04.463034v2) 的新版本，用于对蛋白质复合物进行预测。

![使用 AlphaFold-Multimer 预测的结构示例。图片来源：此处](img/be0d31eef9dd278a6d7560f24e333f0a.png)

使用 AlphaFold-Multimer 预测的结构示例。图片来源：[此处](https://www.biorxiv.org/content/10.1101/2021.10.04.463034v2.full)

> 这些成功引出了一个问题：是否可以在深度学习框架内准确预测包含更广泛生物分子（包括配体、离子、核酸和修饰残基）的复合物的结构——[来源](https://www.nature.com/articles/s41586-024-07487-w)

**AlphaFold2 的一个局限性是其无法预测相互作用。** 这是一个主要的局限性，因为蛋白质是充满连续相互作用的动态生态系统的引擎（与彼此相互作用，以及与许多其他大分子相互作用）。此外，开发药物需要了解药物与生物分子的相互作用。设计对目标蛋白质具有高亲和力的药物是计算化学的一个目标（而不想要的相互作用往往是副作用的原因）。**因此，自然地想象 AlphaFold3 是朝着这个目标发展的。**

> [**AlphaFold2 第一年：它改变了世界吗？**](https://towardsdatascience.com/alphafold2-year-1-did-it-change-the-world-499a5a38130a)

**当然，[AlphaFold3 是一项技术杰作](https://blog.google/technology/ai/google-deepmind-isomorphic-alphafold-3-ai-model/)。** 它减少了多序列比对（需要使用类似示例来预测蛋白质相互作用）的使用，并引入了一个新的[扩散模块](https://en.wikipedia.org/wiki/Diffusion_model)用于结构预测。换句话说，他们在简化 AlphaFold2 的同时提高了整体性能。由于使用生成扩散方法容易产生幻觉，这并不是一项容易的任务。

AlphaFold3 集成了用于预测特定相互作用的模型元素（因此你可以将其视为一个泛化或一个预测不同类型相互作用的单一模型）。此外，该模型的分辨率要高得多。

> 研究人员发现，AlphaFold3 在预测蛋白质及其配对的结构方面显著优于现有的软件工具——[来源](https://www.nature.com/articles/d41586-024-01383-z)

总结来说，AlphaFold3 在寻找新药方面比研究人员使用的广泛软件和模型表现更好。这都归功于一个模型。

尽管开发它使用了复杂的技巧，但一个问题仍然存在：

> AlphaFold3 是否会有其前一个版本相同的颠覆性影响？

## 社区的失望

> “我们必须在确保这一点可访问、对科学界有影响以及不损害 Isomorphic 追求商业药物发现能力之间取得平衡。” – Pushmeet Kohli，DeepMind 人工智能科学负责人，[来源](https://www.nature.com/articles/d41586-024-01383-z)

**AlphaFold3 可以在一个[专用服务器上访问](https://golgi.sandbox.google.com/about)**。只需上传序列，10 分钟后即可获得预测。每天的预测限制为 10 次。此外，您无法获得与可能药物结合的蛋白质结构。使用也受到限制：仅允许非商业应用。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FNSOz8B046m0%3Fstart%3D19%26feature%3Doembed%26start%3D19&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNSOz8B046m0&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FNSOz8B046m0%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FNSOz8B046m0%3Fstart%3D19%26feature%3Doembed%26start%3D19&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNSOz8B046m0&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FNSOz8B046m0%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

**当 AlphaFold2 发布时，整个代码都对所有研究人员开放。**但 AlphaFold3 附带的是“伪代码”，无论它多么详细，它都不容易重现模型。

传统上，最负盛名的科研期刊只接受同意发布代码（或至少承诺在请求时发布）的文章。虽然一直存在模糊性，但在这个案例中，从一开始就很清楚它不会被发布。

这引发了科学界的愤怒，最终导致了一封[公开批评信](https://zenodo.org/records/11206103)：

> 我们对《自然》杂志发布的 AlphaFold3 缺乏代码，甚至没有附带可执行文件感到失望。尽管 AlphaFold3 扩展了 AlphaFold2 的功能，包括小分子、核酸和化学修饰，但它发布时没有提供测试和使用该软件进行高通量测试的手段。 – [来源](https://zenodo.org/records/11206103)

意外地，[《自然》杂志对批评做出了回应](https://www.nature.com/articles/d41586-024-01463-0)，发表了一篇社论，解释了其同意在未提供代码或模型的情况下发布 AlphaFold3 的原因。

尽管谷歌和《自然》杂志都给出了合理的解释，但科学界并不满意。毕竟，谷歌及其未发布的内容对模型可能产生的影响和实用性构成了严重的限制。很难评估该模型的好坏，而且其未发布状态也不允许它像其前辈一样用于新的应用。

[`cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/pushmeet/status/1790086453520691657&image=`](https://cdn.embedly.com/widgets/media.html?type=text%2Fhtml&key=a19fcc184b9711e1b4764040d3dc5c07&schema=twitter&url=https%3A//x.com/pushmeet/status/1790086453520691657&image=)

也许批评产生了影响，以至于 DeepMind 承诺将模型发布用于学术研究。但到如今，损害已经造成。

**现在，我们有一个被背叛的社区**。这个社区曾庆祝 AlphaFold2 及其发布，现在正焦急地等待新版本的出现…

> **这个社区将如何回应？未来会发生什么？**

* * *

## 生物学 LLMs 的未来

**[AlphaFold2 引发了一场革命](https://www.nature.com/articles/s41591-021-01533-0)，但他并非唯一的英雄**。不久之后，又发布了其他能够准确预测蛋白质结构的模型。实际上，其他大型公司也对这个话题产生了兴趣（例如，META 的[ESMfold](https://www.biorxiv.org/content/10.1101/2022.07.20.500902v1.full)和 Salesforce 的[ProGen](https://www.nature.com/articles/s41587-022-01618-2)）。这些模型作为开源发布，并迅速被科学界采用。

![突出的 ESMfold 结构预测，与 AlphaFold2 的比较，以及与最近的 PDB 结构的比较。图片来源：这里](img/7394d4debfbed124e3f5175f005c1015.png)

突出的 ESMfold 结构预测，与 AlphaFold2 的比较，以及与最近的 PDB 结构的比较。图片来源：[这里](https://www.biorxiv.org/content/10.1101/2022.07.20.500902v1.full)

**尽管它们的准确性略低于 AlphaFold2，但它们的影响是显著的**。这主要有两个原因。它们更容易使用（部分原因是因为它们是两个 transformer，而不是 AlphaFold2 的复杂架构）并且也可在[HuggingFace](https://huggingface.co/docs/transformers/model_doc/esm)上使用。其次，它们运行速度更快。最后，[ESMfold](https://github.com/facebookresearch/esm)在推理中的使用成本比 AlphaFold2 低得多。

![ESMFold 与 AlphaFold2 的比较。图片来源：这里](img/373c28ef49230404181503a59b06e3db.png)

ESMFold 与 AlphaFold2 的比较。图片来源：[这里](https://www.biorxiv.org/content/10.1101/2022.07.20.500902v1.full)

AlphaFold2 是一个技术奇迹，但它对于预测蛋白质结构之外的应用来说，确实是一个真正的痛苦（正如任何想过在服务器之外使用它的人都知道）。进行[微调](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20transfer%20learning%3F)需要资源和专业知识。另一方面，其他两个模型则要轻得多，更容易进行微调。

> **研究人员已经注意到了这一点。**

尤其是在创建需要修改模型或进行一些[微调](https://github.com/SalvatoreRa/tutorial/blob/main/artificial%20intelligence/FAQ.md#:~:text=What%20is%20transfer%20learning%3F)的附加应用时。在生物医学科学中，只有当它被社区采用时，某项技术才真正成功：被复制、使用、修改和适应。

> [**LLMs 如何推动基因编辑革命**](https://towardsdatascience.com/how-llms-can-fuel-gene-editing-revolution-1b15663f697c)

这表明研究人员急于使用这些模型，并且对从它们中创建创新应用也感兴趣。如果他们觉得它们没有用或者使用起来不方便，他们就会毫不犹豫地放弃并遗忘（GitHub 就是一个巨大的生物信息学库的墓地[https://pub.towardsai.net/code-reproducibility-crisis-in-science-and-ai-fa2f2ec955b4]，这些库已经不再维护）。

> 但那么为什么到目前为止，开源模型只是那些由大公司发布的？

**训练这些模型相当昂贵。** 训练一个像 AlphaFold3 这样的模型在云计算中可能要花费高达一百万美元。拥有代码只是容易的部分，你还需要下载和处理复杂的数据集，更不用说训练本身的技术挑战了。

**这些模型以及训练的成本，然而，最终是可管理的方面。** 一些机构能够承担这些成本，开源社区甚至在更复杂的项目中也取得了成功。但有两个方面需要考虑。首先，AlphaFold2 让社区感到困惑；很少有人认为一个计算模型能够在蛋白质折叠方面取得这样的结果。其次，传统上蛋白质折叠和计算化学是非常实验相关的环境。

然而，如今学术研究准备得更好，更多的研究者拥有训练开源模型的计算技能。因此，那些能够以开源方式重现 AlphaFold3 的人已经开始追逐。 [OpenFold 联盟](https://openfold.io/)正在努力开发 OpenFold3 模型（DeepMind 模型的开源版本）。他们并非唯一，华盛顿大学也在[进行同样的工作](https://www.ipd.uw.edu/2021/07/rosettafold-accurate-protein-structure-prediction-accessible-to-all/)，还有像[lucidrains](https://github.com/lucidrains/alphafold3-pytorch)这样的独立项目。

> **不仅仅是重现 AlphaFold3**

**最近几个月出现了几个面向健康领域的开源模型**。研究人员对这些模型进行了微调，以获得能够[生成新序列](https://www.biorxiv.org/content/10.1101/2024.04.22.590591v1.full)的 LLM。这些模型还代表了原始解决方案，例如[蛋白质-语言模型](https://arxiv.org/abs/2405.12564v1)（结合大型语言模型和蛋白质模型的模型）。

![蛋白质到文本生成任务的示例。蛋白质由氨基酸序列表示。图片来源：此处](img/2e1f7353ebf8578da0242048ae39571a.png)

蛋白质到文本生成任务的示例。蛋白质由氨基酸序列表示。图片来源：[此处](https://arxiv.org/pdf/2405.12564v1)

LLM 在生物学中的另一个有趣应用是[ScGPT](https://www.nature.com/articles/s41592-024-02201-0)，这是一个专注于学习单细胞数据表示的模型。这可以用于目标发现（药物设计过程中的一个步骤）。

![图片来源：此处](img/d0ba1499ecc25c0b5a9653e19e53fc66.png)

图片来源：[此处](https://www.biorxiv.org/content/10.1101/2023.04.30.538439v1.full)

此外，还有其他有趣的示例或针对特定生物学/医学任务的训练模型，例如[组织学](https://arxiv.org/abs/2406.05074)、基因调控、[基因表达](https://www.biorxiv.org/content/10.1101/2023.01.11.523679v3)、[基因通路](https://www.nature.com/articles/s41592-021-01252-x)等。研究人员甚至正在尝试其他类型的 LLM，如[空间状态](https://arxiv.org/abs/2403.03234)或基于 RNN 的。

**这些模型向我们展示了未来的趋势。** 开源模型正被研究人员用于医学和生物学领域的应用。最初，AlphaFold2 和 ESMfold 等模型被用于推理来预测蛋白质的结构。这些结构随后被生物学家用于他们的出版物或假设生成。在第二阶段，当研究人员想要将这些模型适应特定任务时，他们会微调这些模型。或者，当他们需要不同的模型（而现有模型没有这些能力）时，他们会结合模型。

现在，我们正进入一个新的阶段。像[scGPT](https://www.nature.com/articles/s41592-024-02201-0)这样的模型表明，社区不再局限于简单地使用模型推理或简单地修改（微调、结合）它们。相反，当先前模型无法解决给定任务时，它将从头开始开发新模型。

**这些是革命的前提条件。** 研究人员不必等待某些大公司开发新模型（并希望他们以开源的形式发布），他们可以自己开发。在生物医学领域有许多应用，这对于这一点是有用的。因此，在研究应用中，将会有专门模型的爆炸式增长，其中许多是从头开始训练的。大公司将继续关注基础模型，但现在研究人员拥有创建模型甚至是大公司不感兴趣的应用模型的专长。

总结来说，像谷歌和 META 这样的公司将继续训练预测结构的模型（我们可能不久后就会看到 AlphaFold4）。一些资金充足的团队将尝试创建开源替代品（例如[RoseTTAFold](https://www.ipd.uw.edu/2021/07/rosettafold-accurate-protein-structure-prediction-accessible-to-all/)）。现在已经有（未来还将有更多）研究人员或生物技术公司，他们要么调整已发布的模型（微调、修改、特征提取、集成），要么从头开始创建小型模型。

**这表明 AlphaFold2 是点燃科学界的火花，但社区已经准备好继续革命。**

* * *

## 离别时的思考

> AlphaFold3 将成为一个“警示故事”，向学术界展示依赖像 DeepMind 这样的科技公司开发和分发工具（如 AlphaFold）的危险。“他们做了好事，但我们不应该依赖它，”AlQuraishi 说。“我们需要创建一个公共部门基础设施，以便在学术界能够做到这一点。” – [来源](https://www.nature.com/articles/d41586-024-01555-x)

**预测蛋白质的结构在生物医学领域具有巨大的应用意义。**它可以用于几乎无限的应用：理解病原体与宿主之间的相互作用，开发新的和更有效的药物，设计新的疫苗，以及理解癌症引起的分子变化。这场革命还扩展到其他领域，如创建减少环境污染的酶或生产能够抵抗全球变暖的作物。如果这场革命掌握在少数公司手中，我们将只能看到其潜在效益的一小部分。

AlphaFold2 已经证明了从序列预测结构的可行性。它不是研究的终点，因为它有几个局限性。AlphaFold3 填补了一些局限性，但它不可访问的事实并不限制其有用性。

这场革命分为三个阶段：

+   在第一阶段，研究人员直接使用 LLMs。主要是在推理阶段，并且在大多数情况下是通过专用服务器。这种使用主要是为了生成新的科学假设。

+   在第二阶段，模型被修改或适应以应对特殊情况。研究人员使用他们专有的数据进行模型微调，或者提取表示用于其他应用。随着更多模型的可用性，社区开始将它们组合成越来越复杂的流水线。

+   在第三阶段，几个小组开始从头开始创建模型。对于许多应用来说，从头开始训练模型比修改为其他目的训练的模型更便宜。

每个这些阶段都意味着在生物学中使用 LLMs（大型语言模型）的专业知识和资源的增加。如果社区最初被 AlphaFold2 的影响所取代，它很快就吸收了专业知识并开始投资 LLMs。结果是，今天许多研究人员为他们的需求创建专门的模型。

这种新的专业知识使研究人员能够创建针对他们专业领域的专用 LLMs。例如，专注于单克隆抗体的研究人员将能够构建 LLMs 来生成特定的新抗体的序列。他们可以进行现有模型的微调（例如，为 CRISPR 所做的[工作](https://arxiv.org/abs/2405.12564v1)），将其与条件生成语言模型（与这种方法类似的方法）相结合，或者从头开始创建。获得模型后，他们可以快速在实验室测试结果，并在必要时进行训练的优化。这种模型多样化将产生实验衍生品，新的数据生成将用于训练未来的模型。

当然，像 Google 和 META 这样的大公司正在投资生物学 LLM。然而，有一个生物技术和学术实验室的整个生态系统，可以使在生物学中使用语言建模的潜力成为现实。这也需要开源模型，这些模型可以由社区自由使用。今天，科学界对挑战的准备更加充分，未来开源模型将主导这一领域。这将允许在结构和功能上存在不同的模型，因为今天的专业知识更为普遍。

* * *

## TL;DR

+   AlphaFold2 标志着在展示 LLMs 在生物学和医学中可以产生重大影响方面的转折点。

+   Alphafold2 之所以产生如此大的影响，还因为它是以开源形式发布的。

+   AlphaFold3 不会对社区产生相同的影响，因为它是一个封闭源代码，因此研究人员无法自由使用。

+   开源模型使社区能够创建新的应用程序，能够将它们组合起来或使用它们来生成新的假设

+   研究社区过去主要是被动的（使用已发布的模型而不对其进行修改）。然而，今天，越来越多的模型甚至来自独立小组、小型生物技术和大学。这表明强大的开源社区也是活跃的。

+   在未来，只有开源的 LLMs 才会真正被研究人员采用。它们不仅会被用于医学和生物学领域的研究，还会被修改和适应以用于无限的应用。其他 LLMs 将被遗弃。

* * *

### 你怎么看？你认为 LLM 在生物学中的可能贡献是什么？请在评论中告诉我

* * *

## 如果您觉得这个话题很有趣：

*您可以查看我的其他文章，您也可以在**[LinkedIn](https://www.linkedin.com/in/salvatore-raieli/)**上与我建立联系或联系我。查看**[这个存储库](https://github.com/SalvatoreRa/ML-news-of-the-week)**，其中包含每周更新的 ML & AI 新闻。**我开放合作和项目**，您可以在 LinkedIn 上联系我。您还可以**免费订阅**以获取我发布新故事的通知。*

> [**每当 Salvatore Raieli 发布文章时，都会收到电子邮件**](https://salvatore-raieli.medium.com/subscribe)

*这里是到我的 GitHub 存储库的链接，我在其中收集与机器学习、人工智能等相关代码和许多资源。*

> [**GitHub – SalvatoreRa/tutorial：关于机器学习、人工智能、数据科学等的教程**](https://github.com/SalvatoreRa/tutorial)

*或者您可能对我的最近的文章感兴趣：*

> [**Clear Waters：LLM 在表面之下思考的内容**](https://levelup.gitconnected.com/clear-waters-what-an-llm-thinks-under-the-surface-9b21206e31dc)
> 
> [**HippoRAG：赋予大型语言模型人类记忆动态**](https://levelup.gitconnected.com/hipporag-endowing-large-language-models-with-human-memory-dynamics-0e3d64b90480)
> 
> [**图机器学习：图入门指南**](https://python.plainenglish.io/graph-ml-a-gentle-introduction-to-graphs-25b332d20e98)
> 
> [**LLM 真的能学习新事物吗**](https://levelup.gitconnected.com/can-a-llm-really-learn-new-things-d926b4502522)

## 参考文献

这里是撰写本文时参考的主要参考文献列表，仅引用了文章的第一作者姓名。

1.  朱佩，2021，使用 AlphaFold 进行高度准确的蛋白质结构预测，[链接](https://www.nature.com/articles/s41586-021-03819-2)

1.  阿布拉姆森，2024，使用 AlphaFold 3 准确预测生物分子相互作用的结构，[链接](https://www.nature.com/articles/s41586-024-07487-w)

1.  阿尔库拉伊什，2021，蛋白质结构预测革命，[链接](https://www.nature.com/articles/d41586-021-02265-4)

1.  埃文斯，2021，使用 AlphaFold-Multimer 进行蛋白质复合物预测，[链接](https://www.biorxiv.org/content/10.1101/2021.10.04.463034v2)

1.  林，2022，蛋白质序列的语言模型在进化尺度上实现准确的结构预测，[链接](https://www.biorxiv.org/content/10.1101/2022.07.20.500902v1.full)

1.  自然，2024，AlphaFold3——为什么《自然》在没有其代码的情况下发布它？[链接](https://www.nature.com/articles/d41586-024-01463-0)

1.  卡洛韦，2024，AlphaFold 的主要升级为药物发现提供助力，[链接](https://www.nature.com/articles/d41586-024-01383-z)

1.  杨，2023，AlphaFold2 及其在生物学和医学领域的应用，[链接](https://www.nature.com/articles/s41392-023-01381-z)

1.  贝特洛林，2023，AlphaFold2 前后：蛋白质结构预测概述，[链接](https://www.frontiersin.org/articles/10.3389/fbinf.2023.1120370/full)

1.  徐，2023，对 AlphaFold2 的适当解释，[链接](https://www.frontiersin.org/articles/10.3389/frai.2023.1149748/full)

1.  马达尼，2023，大型语言模型生成跨多样性的功能蛋白质序列，[链接](https://www.nature.com/articles/s41587-022-01618-2)

1.  鲁福洛，2024，通过模拟 CRISPR-Cas 序列宇宙设计高度功能性的基因组编辑器，[链接](https://www.biorxiv.org/content/10.1101/2024.04.22.590591v1.full)

1.  刘，2023，ProtT3：基于文本的蛋白质理解生成，[链接](https://arxiv.org/abs/2405.12564v1)

1.  内恰耶夫，2024，Hibou：用于病理学的基础视觉 Transformer 系列，[链接](https://arxiv.org/abs/2406.05074)

1.  崔，2023，scGPT：利用生成式 AI 构建单细胞多组学基础模型，[链接](https://www.biorxiv.org/content/10.1101/2023.04.30.538439v1.full)

1.  德拉·托雷，2023，构建和评估用于人类基因组学的鲁棒基础模型：核苷酸转换器，[链接](https://www.biorxiv.org/content/10.1101/2023.01.11.523679v3)

1.  阿夫塞克，2021，通过整合长程相互作用进行有效的基因表达预测，[链接](https://www.nature.com/articles/s41592-021-01252-x)

1.  Schiff, 2024, Caduceus: 双向等变长距离 DNA 序列建模, [链接](https://arxiv.org/abs/2403.03234)
