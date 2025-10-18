# 变换器能否解决一切？

> 原文：[`towardsdatascience.com/can-transformers-solve-everything-0421ebaf9f8e`](https://towardsdatascience.com/can-transformers-solve-everything-0421ebaf9f8e)

变换器最著名的应用是在自然语言处理领域。它们最初是为在语言之间进行翻译而设计的，[1](https://arxiv.org/pdf/1706.03762) 现在最为人熟知的是它们在大型语言模型如 ChatGPT（生成预训练变换器）中的应用。

但自从它们被引入以来，变换器已经应用于越来越多的任务，并取得了巨大的成果。这包括图像识别、[2](https://arxiv.org/abs/2010.11929) 强化学习、[3](https://arxiv.org/abs/2106.013) [4](https://arxiv.org/abs/2312.03876) 和甚至天气预报。[4]

即使是使用变换器进行语言生成的看似具体任务也充满了惊喜，正如我们之前所看到的。大型语言模型具有涌现的特性，感觉比仅仅预测下一个单词更智能。例如，它们可能知道关于世界的各种事实，或者复制一个人的说话风格的细微差别。

变换器的成功使一些人提出了这样的问题：变换器是否能够做一切。如果变换器可以泛化到如此多的任务，那么不使用变换器还有什么理由呢？

显然，仍然有理由使用其他机器学习模型，以及如今常常被遗忘的非机器学习模型和人类智慧。但变换器确实具有一些独特的属性，并且迄今为止已经取得了令人难以置信的成果。也有相当多的数学和实证基础，使我们期待这种成功会持续下去。

那么，真正的问题不是“变换器能否解决一切？”相反，它是“为什么它们不能解决一切？”以下是一些不能的原因：

+   存在**计算限制**：我们可能还没有足够强大的计算机来计算某些事物，或者永远不会有。

+   此外，特别是在机器学习环境中，存在**数据限制**：我们可能缺乏足够的训练集来实际训练一个能够计算我们想要的东西的模型。

+   最后，存在**算法限制**：变换器可能不是我们想要完成的正确架构或算法。我们甚至可能需要发明正确的算法。

在这篇文章中，我们将探讨所有这些限制，包括一个将变换器与经典快速傅里叶变换算法进行时间序列比较的酷炫演示。

![变换器是否是统治一切的架构？彼得·杰克逊电影中 J. R. R. 托尔金的指环王描绘。图片来源：Peter J. Yost，CC BY-SA 4.0。](img/c0fdc8ea855d75c41360d85962705903.png)

Transformer 是否是统治所有架构的架构？这是 J.R.R.托尔金的《指环王》中彼得·杰克逊电影中的一幅描绘 J.R.R.托尔金的一枚戒指的图像。图片来源：[Peter J. Yost](https://commons.wikimedia.org/wiki/File:One_Ring_Blender_Render.png)，[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en)。

## 这不是第一次

在 Kaggle 上，XGBoost 通常在结构化数据竞赛中获胜，而各种类型的神经网络在非结构化数据竞赛中占据主导地位。[5](https://www.kdnuggets.com/2015/12/harasymiv-lessons-kaggle-machine-learning.html) 很长一段时间以来，人们都在问模型 X 是否是终结所有模型的模型，一个可以解决所有问题的模型。

令人惊讶的是，这些大胆的声明实际上有坚实的数学支持。最引人注目的是**万能逼近定理**，它表明神经网络可以逼近任何连续函数到任何程度的精确度：你只需要足够的神经元和非线性激活函数。实际上，你甚至可以用足够多的神经元在一个单层中做到这一点。[6](http://neuralnetworksanddeeplearning.com/chap4.html) 这个想法至少可以追溯到 1989 年。[7](https://www.sciencedirect.com/science/article/pii/0893608089900208)

如果我们追溯到更早，我们会发现 20 世纪 30 年代的丘奇-图灵论文。非正式地说，这是这样一个观点：任何可以计算的东西都可以由图灵机计算。[8](https://plato.stanford.edu/entries/church-turing/#CaseForChurTuriThes)

这也适用于 Transformer。实际上，在满足某些约束条件下，Transformer 在理论上能够逼近任何序列到序列的函数。[9](https://arxiv.org/abs/1912.10077) 这意味着，如果你在 Python 中有一个图灵机，在 PyTorch 中有一个神经网络，理论上你可以进行任何可能的计算。

如果是这样的话，为什么我们还没有计算一切呢？

这回到了约束：**计算约束**（计算能力不足）、**数据约束**（高质量数据不足）和**算法约束**（为问题使用错误的算法）。

## 缩放

Transformer 的数据、计算和能源约束，虽然不同，但紧密相连。即使我们有足够的数据在任务上训练 Transformer 模型，我们可能也没有足够的计算或能源来完成训练。所有这些都属于**缩放**问题。

如前所述，**理论上**Transformer 可以做很多事情。但要让 Transformer 在实际中做这些事情通常需要规模。这通常太昂贵了，使用更简单的模型可能更好。让我们看看 Transformer 缩放的将来，以确切地了解何时 Transformer 是一个更好的选择。

### 大型公司

ChatGPT 并不是在 GPT-2 之上的疯狂算法跳跃，GPT-2 产生了[这样的结果](https://www.harysdalvi.com/discord)。区别主要在于规模：更多的层，更多的参数，以及更多的训练。

因此，有人认为，随着变压器足够规模的扩展，我们将达到一个通用的变压器模型，它可以完成人类几乎任何类型的思考：这将就是**通用人工智能（AGI）**。这可能会大大减少对其他算法的需求，甚至可能减少对人类的需求。我们只需要更多的数据、更多的计算能力和更多的时间；或者，按照这种说法。

至于**数据**，我们可能还需要一段时间。据估计，大型语言模型（LLM）只训练了网络上所有数据的 1/30，这是一个巨大的数字，但仍有很大的扩展空间。此外，事实证明，在它们自己生成（**合成数据**）的数据上训练 LLM 可以提高性能。因此，通过让 LLM 自我改进，我们可能拥有的数据甚至比这些数字所暗示的还要多。[10](https://epochai.org/blog/can-ai-scaling-continue-through-2030)

**计算**本身可能也不会成为最大公司的限制因素。目前，GPU 在台积电（台湾半导体制造公司）的所有晶圆生产中仅占一小部分，这意味着我们还有大量的原材料剩余。[10](https://epochai.org/blog/can-ai-scaling-continue-through-2030)随着需求的增加，GPU 的生产可以相应扩大。

相反，**能源**可能是瓶颈。到 2030 年，预计需要 5000 倍扩展大型变压器模型，仅训练运行所需的电力需求预计将达到 60 亿瓦特。这既非常昂贵，又对环境有害。公司正在研究核能以解决这个问题，但存在各种障碍，尤其是监管方面的担忧。[10](https://epochai.org/blog/can-ai-scaling-continue-through-2030)

即使在不进行训练的情况下，运行 AI 模型也需要大量的电力。例如，在新的[OpenAI o1 模型](https://openai.com/o1/)中使用的思维链（CoT）推理技术可能会进一步增加推理成本。

### 小公司

小公司可能没有足够的资源从头开始训练 LLM，而且它们也不需要。如果一家小公司需要从大公司访问强大的变压器模型，它们可以选择付费查询或在本地上部署开源模型。

到目前为止，这些大型变压器模型主要都是 LLM（大型语言模型）。但未来，如果变压器真的能解决所有问题，我们可能会看到其他类型变压器的类似模型。

一些特定领域的变压器可能训练起来也不那么费时，因此初创公司可以构建并销售自己的内部变压器。我们已经看到像[Atmo](https://www.atmo.ai)这样的公司正在使用深度学习进行天气预报。虽然用于语言建模的变压器非常费时且速度慢，但 Atmo 的模型实际上比相应的气象物理模拟更快更准确。如果变压器能够推广到语言以外的广泛领域，我们可能会看到初创公司不仅使用大型公司的 LLM，而且构建他们自己的利基和创新变压器。

## 特定领域应用

变压器甚至可以做一些我们通常不使用机器学习做的事情，比如加法和减法[[11](https://arxiv.org/abs/2405.17399)]和实现哈希算法[[12](https://andrew.gr/stories/sha/)]。如果我们使用变压器来实现某种形式的 AGI（无论这意味着什么），那么自然地，我们就可以执行一系列这样的任务。这会使其他特定领域的模型过时吗？

在算术方面，变压器的最先进状态似乎是在 100 位数字上的 99%的准确性[[11](https://arxiv.org/abs/2405.17399)]。但有一种更好的算法用于加法和减法。它计算量最小，不需要训练数据，可以处理任何大小的数字，并且有 100%的准确性。它被称为…[加数字并进位](https://en.wikipedia.org/wiki/Adder_(electronics))。

在许多领域，速度、可解释性和 100%的准确性真的很重要。即使从技术上讲变压器可以产生相当的结果，变压器在这里总是会失败。这包括算术、密码学和数学证明验证。

那么这些领域似乎不受变压器的影响，对吧？

并非如此。确实，在特定子集的某些情况下，变压器模型只是完成工作的最佳工具。然而，其中一种情况可能是确定何时何地进行更传统的计算的任务！例如，变压器在编码方面比其他模型要好得多，所以从理论上讲，它们可以简单地编写程序来解决变压器本身不适合的任务。

在正确的设置下，它们可以与传统工具一起在协作反馈循环中做到这一点。以 Google DeepMind 的[AlphaProof](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/)为例。该系统结合了一个预训练的语言模型和[Lean](https://www.lean-lang.org)，一个可以验证数学证明的证明辅助工具。因此，而不是随机地输出一个证明，语言模型可以确保其证明是正确的，并在必要时进行调整。AlphaProof 在国际数学奥林匹克竞赛中获得了银牌，这是最困难且最负盛名的数学竞赛之一。

## 算法约束

我们所说的算法约束是什么意思？一般来说，这是这样一个想法，即在某些数据上训练的变压器可能不是我们解决给定问题的最佳算法。

实际上，这可能是隐藏的计算约束：也许变压器在技术上可以解决问题，但所需的数据和计算量远远超过更专业的算法。让我们看看这样一个案例。

### 演示：糟糕的算法意味着更多的计算

我们知道变压器很昂贵。但变压器的真正成本是多少？让我们通过模拟一个有噪声的时间序列并使用两种方法来提取信号来测试这一点：[快速傅里叶变换（FFT）](https://en.wikipedia.org/wiki/Fast_Fourier_transform)，这是一个众所周知的工具，以及一个变压器模型。

我们将使用信号的总共 5000 个数据点

![图片](img/1cf30a7f39e4ff490ad0bcf295045dd5.png)

加上标准差为 1/7 的高斯噪声。我们将将其分为 90%的训练数据和 10%的测试数据。

我们的反转器将是仅解码器，输入大小为 25 个数据点，隐藏维度为 8，前馈维度为 4，1 个注意力头和 1 层。我们将使用 128 个批次的批量大小，以 0.1 的学习率使用 Adam 优化器进行 1 个 epoch 的训练。对于一个像提取信号这样的简单时间序列任务来说，写下这些感觉非常荒谬，但就是这样。

![图片](img/bea6b602c8790381fcde90d7d64d198d.png)

哇……FFT 表现不错，但变压器绝对糟糕！让我们尝试将学习率降低到 0.01？

![图片](img/fe0c5e981d076f84f83bf5cfd6a5a0f9.png)

稍微好一点。让我们尝试用 20 个 epoch 来训练，而不是 1 个。

![图片](img/0963ae145781c8a09002518b16da18df.png)

变压器的预测频率和幅度略低，并且不如 FFT 解决方案平滑，但现在至少有了精神。至于定量性能，FFT 的均方根误差为 0.24，而变压器为 0.88。FFT 的表现要好得多，尤其是考虑到由于我们的 1/7 随机噪声，我们不会期望低于 0.14。

当然，FFT 在训练时间上也有优势。FFT 只需 0.11 秒就在所有训练数据上完成计算，而变压器需要 18.9 秒来训练所有 20 个 epoch。这一切都是为了更差的表现。

FFT 还有另一个好处：可解释性。我们可以查看内部并看到 FFT 所拾取的所有频率的幅度。

![图片](img/0a69a3c80b5a8540d4eeee8a204f83da.png)

如果我们回顾到原始方程，这个结果相当准确。

在现实世界中，你可能不会有一个像这样的数据集，其中传统的非机器学习模型显然是完美的选择，而不是机器学习或转换器。机器学习在**我们有数据，但当我们开始编写算法时甚至不知道从何开始**的情况下大放异彩。像转换器这样的神经网络在**非结构化数据**的情况下更加闪耀，在这些情况下我们没有很好的想法来计算我们自己的特征。但希望这个玩具示例演示了通用逼近定理，以及为什么它并不总是实践中的良好指南。要使用转换器匹配或超过 FFT 性能，我们需要更多的数据和计算。仅仅因为转换器**可以做任何事情**并不意味着它们**应该**这样做。

转换器也不是最终的边界。在可预见的未来，有像 Mamba 这样的令人兴奋的架构，有一天可能会取代转换器。[13](https://arxiv.org/abs/2312.00752) 很可能，它们仍然不会像转换器那样取代传统方法，原因也类似。

### Bad Data means Bad Algorithm

正如算法约束有时是计算约束的伪装一样，我们也可以将一些算法约束视为数据约束的伪装。

我的含义是：如果我们想用转换器或任何形式的机器学习来解决问题，我们通常从一个数据集开始。可能的情况是，**无论我们在数据集中的推理有多好**，即使我们最终有一个酷的机器学习算法，**也许我们实际上并没有解决我们最初必须解决的问题**。换句话说，赢得一个[癌症检测的 Kaggle 竞赛](https://www.kaggle.com/competitions/rsna-breast-cancer-detection)并不意味着你治愈了癌症。

以 Kaggle 的例子来说，为什么是这样的呢？答案当然是，检测癌症只是治愈癌症的一小部分。由于我们数据集的目标和标签，无论我们用更多数据如何细化我们的机器学习算法，我们的算法始终是仅设计用于检测癌症的算法。

这是一个不仅存在于转换器中，而且存在于所有机器学习中的问题。只有一个例外：如果我们训练一个**通用的机器学习算法**，它可以接受任何输入并产生适当的输出，那么这就不适用了。我们的算法将能够检测癌症**并且**治愈它。

问题是这是否适用于 LLMs。预测下一个单词真的是智能和创造性思维的代理，甚至达到治愈癌症的水平吗？我们已经看到简单的下一个单词预测任务似乎捕捉到了一些智能。但还有待观察这将走多远。

互联网确实包含一些需要推理的数据：你可能会看到像“苏格拉底是人。所有人都是凡人。因此……”这样的句子，并训练 LLM 继续下去。人类微调可以进一步细化这种能力，比基本的演绎推理更深入。但也许通过下一词预测来解决高级推理最终会变得难以处理，还需要更多。

## 结论

根据**万能逼近定理**，神经网络可以以任何程度的精度逼近任何连续函数。这意味着在理论上，是的，变压器可以解决所有时间序列问题。它们甚至可能在其他领域工作，比如图像。

然而，它们通常伴随着巨大的**计算成本**，可能需要**更多数据**，而我们能获取的数据。即使在变压器可以工作的案例中，传统模型通常在性能和成本方面都更优。

变压器仍然是一个强大的模型。虽然它们主要与 LLM 相关联，但初创公司也可以尝试构建更多**领域特定的变压器**。

通常，给定足够的数据，变压器或其他神经网络最终会很好地匹配其数据集。但在训练变压器或任何机器学习模型时，有时在数据集上的良好性能并不真的是成功。你可能必须问**解决这个数据集是否真的解决了人们的问题**。就像在 Kaggle 上解决乳腺癌数据集不会结束乳腺癌一样，解决下一词预测任务是否会解决 AGI 还有待观察。关于这个想法，有支持和反对的论点。[反对的观点](https://www.alignmentforum.org/posts/DvCLEkr9pXLnWikB8/some-arguments-against-strong-scaling)。

即使下一词预测不能解决 AGI，它至少是编码的有用工具。当与其他系统结合时，变压器可以更稳健地解决任务，甚至需要完美严谨性的数学证明。但**使用更传统的系统在这里是至关重要的**。

所以，是的，变压器可以解决一切。但它们可能不应该。

## 参考文献

变压器与 FFT 演示的 GitHub 地址为[crackalamoo/blog-demos](https://github.com/crackalamoo/blog-demos/tree/main/2024/transformers-vs-fft)。

1.  [Attention Is All You Need](https://arxiv.org/pdf/1706.03762) (Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser & Illia Polosukhin, 2017)

1.  [一张图片胜过 16×16 个词：大规模图像识别中的 Transformer](https://arxiv.org/abs/2010.11929) (Alexey Dosovitskiy, Lucas Beyer, Alexander Kolesnikov, Dirk Weissenborn, Xiaohua Zhai, Thomas Unterthiner, Mostafa Dehghani, Matthias Minderer, Georg Heigold, Sylvain Gelly, Jakob Uszkoreit & Neil Houlsby, Google Brain, 2020)

1.  [Transformer 是否是序列到序列函数的通用逼近器？](https://arxiv.org/abs/1912.10077) (Chulhee Yun, Srinadh Bhojanapalli, Ankit Singh Rawat, Sashank J. Reddi & Sanjiv Kumar, 2020)

1.  [扩展 Transformer 神经网络以实现熟练且可靠的短期天气预报](https://arxiv.org/abs/2312.03876) (Tung Nguyen, Rohan Shah, Hritik Bansal, Troy Arcomano, Sandeep Madireddy, Romit Maulik, Veerabhadra Kotamarthi, Ian Foster & Aditya Grover, 2023)

1.  [从 Kaggle 上 200 万个机器学习模型中学到的经验](https://www.kdnuggets.com/2015/12/harasymiv-lessons-kaggle-machine-learning.html) (Vasyl Harasymiv, KDnuggets, 2015)

1.  [神经网络可以计算任何函数的直观证明](http://neuralnetworksanddeeplearning.com/chap4.html) (Michael A. Nielsen, 神经网络与深度学习, 2019)

1.  [多层前馈网络是通用逼近器](https://www.sciencedirect.com/science/article/pii/0893608089900208) (Kurt Hornik, Maxwell Stinchcombe & Halbert White, 神经网络, 1989)

1.  [图灵-丘奇定理](https://plato.stanford.edu/entries/church-turing/#CaseForChurTuriThes) (斯坦福哲学百科全书, 1997–2023)

1.  [如何通过序列建模进行强化学习：决策 Transformer](https://arxiv.org/abs/2106.01345) (Lili Chen, Kevin Lu, Aravind Rajeswaran, Kimin Lee, Aditya Grover, Michael Laskin, Pieter Abbeel, Aravind Srinivas & Igor Mordatch, 2021)

1.  [AI 的扩展能否持续到 2030 年？](https://epochai.org/blog/can-ai-scaling-continue-through-2030) (Jaime Sevilla, Tamay Besiroglu, Ben Cottier, Josh You, Edu Roldán, Pablo Villalobos & Ege Erdil, Epoch AI, 2024)

1.  [使用正确嵌入进行算术运算的 Transformer](https://arxiv.org/abs/2405.17399) (Sean McLeish, Arpit Bansal, Alex Stein, Neel Jain, John Kirchenbauer, Brian R. Bartoldson, Bhavya Kailkhura, Abhinav Bhatele, Jonas Geiping, Avi Schwarzschild & Tom Goldstein, 2024)

1.  [手动实现 SHA Transformer](https://andrew.gr/stories/sha/) (Andrew Gritsevskiy)

1.  [Mamba：使用选择性状态空间的线性时间序列建模](https://arxiv.org/abs/2312.00752) (Albert Gu & Tri Dao, 2023)

* * *

*最初发布于[`www.harysdalvi.com`](https://www.harysdalvi.com/blog/can-transformers-solve-everything) 2024 年 10 月 1 日.*
