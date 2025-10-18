# 2024 年诺贝尔奖：人工智能突破性进展获得大奖

> 原文：[`towardsdatascience.com/nobel-prizes-2024-artificial-intelligence-77a5a7027d5c`](https://towardsdatascience.com/nobel-prizes-2024-artificial-intelligence-77a5a7027d5c)

![人工智能生成的图像。](img/920237fbb8567116aa2b61c9d1d5f82e.png)

人工智能生成的图像。

自 1901 年首次颁发诺贝尔奖以来，每年的最后一段时间都成为了解不同领域杰出人物及其贡献的激动人心的时刻。

今年这个诺贝尔奖季节特别引人入胜——并且有些争议——这主要是因为对物理学和化学类别中人工智能进步的特殊认可。

本年度的奖项突出了人工智能的巨大潜力，并提出了关于科学学科本质的紧迫问题，因为在计算方法重新定义传统领域的一个时代。

在这篇文章中，我们旨在探讨人工智能在 2024 年诺贝尔奖中的作用，讨论事情平息后的争议，并邀请您就此事分享您的观点！

*人工智能能否成为未来诺贝尔奖类别中一个持久的存在？*

## 2024 年诺贝尔物理学奖

![来自 Alina Grubnyak 在 Unsplash 的图片](img/5bfdce076466558a9a718829a6eca198.png)

图片来自 [Alina Grubnyak](https://unsplash.com/es/@alinnnaaaa?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/es/fotos/fotografia-de-angulo-bajo-de-estructura-metalica-ZiQkhI7417A?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)

尽管计算机不能像人类那样“思考”，但现在的计算机算法可以模仿人类类似的功能，如记忆和学习。

**今年的获奖者约翰·霍普菲尔德和杰弗里·辛顿通过奠定基础，使得大约在 2010 年开始的机器学习革命成为可能**，从而帮助实现了这一点。

具体来说，诺贝尔奖的认可分别授予了他们在霍普菲尔德网络和玻尔兹曼机方面的**工作**。研究始于 20 世纪 80 年代，并在接下来的几十年中不断发展。

[诺贝尔奖基金会](https://www.nobelprize.org/prizes/physics/2024/press-release/) 为普通和专业人士提供了大量信息。因此，在这篇文章中，我将重点关注这些贡献获得诺贝尔奖的核心方面！

### 霍普菲尔德网络

尽管霍普菲尔德网络不是第一个神经网络，但它们被认为是早期有影响力的模型。

尤其是他们是最先使用循环、全连接架构来存储和检索模式的人之一，这使得它们与早期的模型如感知器（Perceptron）区分开来，感知器是单层且前馈的。

让我们探索霍普菲尔德网络背后的关键思想：

+   **记忆功能**：霍普菲尔德网络将模式作为记忆存储。给定不完整或噪声数据时，网络可以重新创建最接近存储的模式，这使得它在恢复损坏或不完整信息方面非常有用。

+   **二进制状态**：Hopfield 网络中的每个神经元都保持一个二进制状态（要么是 0 要么是 1）。

+   **能量景观**：模式以低能量状态存储。当呈现相似输入时，网络通过最小化其能量“移动”到最近的存储模式，**这与现代梯度下降背后的原理相似！**

+   **全连接**：每个神经元都与每个其他神经元连接，形成一个全连接网络。因此，每个神经元都会影响其他神经元。

+   **联想记忆**：这些网络中检索信息的方式类似于大脑中的联想记忆，允许我们从一个小线索中回忆起整个事件或对象。**Hopfield 网络在推进联想记忆模型方面至关重要！**

关于 Hopfield 网络的主要观点，你认为这个提议在物理学上值得诺贝尔奖吗？

* * *

### 玻尔兹曼机

虽然 Hopfield 网络可以从部分或噪声输入中回忆起存储的图案，但它们并不像生成模型那样生成新数据。

这就是**玻尔兹曼机**的情况，它们被认为是早期的生成模型，因为它们是第一批能够学习和表示输入数据上复杂概率分布的神经网络。

让我们回顾一下玻尔兹曼机的主要观点：

+   **概率学习**：玻尔兹曼机学习表示数据分布。因此，它们可以捕捉数据中的模式。

+   **随机节点**：与 Hopefield 网络一样，每个节点可以处于二进制状态。状态是根据连接节点的状态以概率确定的。

+   **可见和隐藏单元**：网络由可见单元（代表输入数据）和隐藏单元（代表潜在变量）组成。不同单元的使用允许它学习数据的深层表示。

+   **架构**：玻尔兹曼机是**全连接网络，但不是循环的**。

+   **能量函数**：学习过程还包括最小化一个能量函数。这种基于能量的方法指导了网络的学习过程，类似于 Hopfield 网络中使用的方法。

+   **数据生成**：一旦训练完成，玻尔兹曼机可以生成与训练数据相似的新数据样本。*这实际上是一个生成任务！*

概率学习概念和为玻尔兹曼机提出的基于能量的方法为更高级的生成模型，如变分自编码器（VAEs）和生成对抗网络（GANs）奠定了基础。

*对我来说，这听起来像是一个大玩家，不是吗？*

对于这些奖项的物理学基础的深入解释，我强烈推荐以下内容[Tim Lou](https://tim-lou.medium.com)：

> [**人工智能首次诺贝尔奖背后的科学**](https://towardsdatascience.com/the-science-behind-ais-first-nobel-prize-829c788f2202)

## 2024 年诺贝尔化学奖

![来自 Google DeepMind 在 Unsplash 的图片](img/a0c4e163e8239c79c0ce7c5188ef59d1.png)

图片来自[Google DeepMind](https://unsplash.com/es/@googledeepmind?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/es/fotos/un-grupo-de-objetos-de-diferentes-colores-en-una-mesa-UHiedDRzjgM?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)

继续讨论受 AI 影响的奖项，2024 年诺贝尔化学奖的一半授予了**DeepMind 的 Demis Hassabis 和 John Jumper，他们通过 AI 驱动的方 法对蛋白质科学做出了贡献**。具体来说，他们因*AlphaFold*的工作而获得认可。

***AlphaFold*是一个**能够准确预测蛋白质结构的工具**。这个工具对于药物开发和疾病研究等领域的进步至关重要。目前，该工具使用的方法是基于 AI 的，其预测结果可以通过在线数据库免费获取，使全球科学家受益！

### 变换器

Demis Hassabis 通过使用基于统计和物理的方法来分析蛋白质中的氨基酸如何相互作用并预测产生的蛋白质结构，使*AlphaFold*得以实现。然而，John Jumper 通过第二个版本*AlphaFold 2*进一步发展了它，通过整合基于**变换器的架构来更有效地预测蛋白质结构**，改进了该方法。

事实上，变换器是*AlphaFold 2*改进的关键。该模型使用两个主要的变换器模块：一个用于分析蛋白质中**氨基酸残基之间的关系**，另一个用于**评估氨基酸与更广泛的序列背景之间的关系**。这些变换器的迭代使用使模型能够逐步细化其对氨基酸在三维空间中相互作用的理解，并提出一致的蛋白质结构。

*变换器也是著名的大型语言模型背后的关键架构！*

* * *

## 诺贝尔争议

今年的奖项表彰了改变物理学、化学（以及生物学！）等学科的计算方法，并有可能使人工智能时代成为可能。

然而，最大的争议在于这些发现——尤其是获得物理学诺贝尔奖的那个——是否真正属于纯科学，或者应该归类于计算机科学。

*是否应该为计算机科学贡献创建一个新的诺贝尔类别？*

这个类别在奖项创建时并没有被阿尔弗雷德·诺贝尔预见，因为当奖项首次设立超过 100 年前，计算机科学的概念甚至还不存在…

* * *

对于化学奖来说，尽管*AlphaFold*的 AI 驱动的蛋白质折叠解决方案相当令人印象深刻，但有些人认为奖项应该认可其背后的人类驱动科学，而不是这个工具本身。

*依赖于现有数据而不是原始假设的人工智能，是否应该在传统科学领域获得认可？*

虽然奖项并不完全关注*AlphaFold*，但它庆祝了这个项目作为人工智能加速科学发现的里程碑。它展示了人工智能驱动的模型如何改变并加速研究。

最后，**在大数据集上训练的人工智能模型的作者权已被争论**。John Jumper 自己指出，AlphaFold 的成功也归功于多年努力贡献于数据库如蛋白质数据银行的科学家们。

*这样的作者归属公平吗？*

这仍然是奖项之后的关键问题！

## 最后的想法

首次——也许不是最后一次——由人工智能启发的科学突破以及导致其发展的思想，都获得了诺贝尔奖。

显然，Hopfield 网络和 Boltzmann 机器都是受物理学启发的模型，它们使人工智能成为可能。虽然 Hopfield 网络被认为是早期神经网络，对联想记忆做出了有希望的贡献，但 Boltzman 机器的生成能力使它们区别于早期的模型，如 Hopfield 网络，后者仅限于确定性联想记忆任务。

*C’mon, Boltzmann Machines were foundational for later generative models!*

另一方面，虽然承认 AlphaFold 是一个工具的事实，***Demis Hassabis***和***John Jumper***成功地利用人工智能预测了几乎所有已知蛋白质的结构，加快了数年的工作并重塑了传统流程。他们的贡献的影响不容忽视。

我看到了这些发现的有价值的影响，但也看到了争议……*你呢？你的看法是什么？*

*人工智能的炒作是否甚至影响了享有盛誉的诺贝尔奖？或者这是一个公正的归属？*

* * *

那就是全部了！非常感谢阅读！

我希望这篇文章能帮助你**理解今年诺贝尔奖对人工智能的影响**！

你也可以订阅我的**[Newsletter](https://medium.com/@andvalenzuela/subscribe)**，以保持对新内容的关注。

**特别是**，**如果你对人工智能的文章感兴趣**：

> [**What are Digital Twins?**](https://towardsdatascience.com/what-are-digital-twins-artificial-intelligence-65844333e25a)
> 
> [**5 Key Points to Unlock LLM Quantization**](https://medium.com/databites/key-points-llm-quantization-chatgpt-artificial-intelligence-8201ffcb33d4)
> 
> [**DALL-E 3: a step towards content policy moderation**](https://uxdesign.cc/dalle3-artificial-intelligence-openai-gpt4-b29d88fcf863)
