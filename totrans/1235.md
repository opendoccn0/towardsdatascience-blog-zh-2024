# 使用多模态文档机器学习模型查询您的文档

> 原文：[`towardsdatascience.com/using-a-multimodal-document-ml-model-to-query-your-documents-9bb3a2199380`](https://towardsdatascience.com/using-a-multimodal-document-ml-model-to-query-your-documents-9bb3a2199380)

本文将讨论最近发布的带有模型权重和数据集的[阿里巴巴文档理解模型](https://github.com/X-PLUG/mPLUG-DocOwl?tab=readme-ov-file)。这是一个功能强大的模型，能够执行各种任务，如文档问答、信息提取和文档嵌入，因此在处理文档时是一个有用的工具。本文将本地实现该模型，并在不同的任务上测试它，以对其性能和实用性给出意见。

![本文将讨论文档理解领域的最新模型。图片由 ChatGPT 提供。OpenAI. (2024). ChatGPT (4) [大型语言模型]. https://chat.openai.com](../Images/9f575624c69bfd9570093aab96b8782e.png)

本文将讨论文档理解领域的最新模型。图片由 ChatGPT 提供。OpenAI. (2024). *ChatGPT* (4) [大型语言模型]. [`chat.openai.com`](https://chat.openai.com)

## 目录

· 动机 · 任务 · 本地运行模型 · 模型测试 ∘ 数据 ∘ 测试第一张，最左边的收据： ∘ 测试第二张，最右边的收据： ∘ 测试第一张，最左边的讲义： ∘ 测试第二张，最右边的讲义 · 我对该模型的想法 · 结论

## 动机

我写这篇文章的动机是测试最新的公开可用的机器学习模型。这个模型引起了我的注意，因为我一直在从事并将继续从事将机器学习应用于文档的工作。我之前也[写过一篇文章](https://medium.com/python-in-plain-english/empower-your-donut-model-for-receipts-with-self-annotated-data-51fc882b7229)，介绍了我与一个类似模型[Donut](https://github.com/clovaai/donut)的合作，该模型能够实现 OCR-free 的文档理解。我认为对文档进行视觉和文本提问的概念非常棒，所以我花时间与文档、理解模型以及测试它们的性能。这篇文章是我关于测试最新机器学习模型的系列文章的第二篇，您可以在下面阅读我关于使用 Chronos 进行时间序列预测的第一篇文章：

> [**如何使用亚马逊的新时间序列预测模型有效地预测时间序列**](https://towardsdatascience.com/how-to-effectively-forecast-time-series-with-amazons-new-time-series-forecasting-model-9e04d4ccf67e)

## 任务

该模型可用于[GitHub 仓库](https://github.com/X-PLUG/mPLUG-DocOwl/tree/main/DocOwl1.5)中提到的各种任务。在我看来，最令人兴奋的任务是文档 VQA 任务，您可以就文档提出问题，DocOwl 将为您提供答案。此外，您还可以进行信息提取，从文档中提取有意义的信息。如果您，例如，在其他需要特定数据格式的任务中使用提取的信息，例如存储文档的日期和时间，这将很有趣。

此外，您还可以使用模型进行图像描述，即要求模型描述文档的视觉内容。这可以用于将文档标记为不同的类别或为图像添加文本描述。

## 本地运行模型

要彻底测试模型的功能，您应该下载并在本地运行它。这允许您使用自己的 GPU，这可能会比在[HuggingFace Spaces](https://huggingface.co/spaces/mPLUG/DocOwl)上运行模型更快。

要使用模型，我遵循了[这个 GitHub 页面](https://github.com/X-PLUG/mPLUG-DocOwl/tree/main/DocOwl1.5)上的说明。首先，您需要使用以下命令克隆 Git 仓库：

```py
git clone https://github.com/X-PLUG/mPLUG-DocOwl.git
```

您现在必须下载模型，这可以通过几种方式完成。一种方式是安装 Git LFS（Git 大型文件系统）并使用 Git 克隆模型，这可以通过以下在[HuggingFace](https://huggingface.co/mPLUG/DocOwl1.5-Omni?clone=true)上给出的命令完成：

```py
git lfs install
git clone https://huggingface.co/mPLUG/DocOwl1.5-Omni
```

另一种下载模型的方式是直接从[HuggingFace 模型页面](https://huggingface.co/mPLUG/DocOwl1.5-Omni/tree/main)下载文件。

无论您选择哪种方法下载模型，最终都应该得到一个大约 20GB 的名为 DocOwl1_**5-Omni**的文件夹。请注意，这是功能最强大的模型，但您也可以下载以下按能力从低到高排序的模型：

+   DocOwl1.5-stage1

+   DocOwl1.5

+   DocOwl1.5-Chat

在下载模型后，您应该进入克隆的 Git 仓库目录，并创建一个新文件，在该文件中输入以下代码。确保您的新的文件存在于目录 */mPLUG-DocOwl/DocOwl1.5/* 中（其中 mPLUG-DocOwl 是运行 git clone 命令创建的文件夹）。

```py
from docowl_infer import DocOwlInfer
model_path="<path to folder containing the model>"
docowl=DocOwlInfer(ckpt_path=model_path, anchors='grid_9', add_global_img=True)
print('load model from ', model_path)
```

然后，您可以使用以下命令查询模型：

```py
image='./DocDownstream-1.0/imgs/DUE_Benchmark/DocVQA/pngs/rnbx0223_193.png'
query='What is the Compound Annual Growth Rate (CAGR) for total assets?'
answer=docowl.inference(image, query)
print(answer)
```

## 模型测试

### 数据

我将使用一些自己的文档数据来测试模型。首先，我有两张收据：

![我将使用收据来查询模型。图片由作者提供。作者也获得了收据。](img/6f7ab80fe5c8e97d532abbf28e0010ab.png)

我将使用收据来查询模型。图片由作者提供。作者也获得了收据。

第一张最左侧的收据在某处有些模糊，尽管整个收据仍然可读。第二张收据是用更放大后的图片拍摄的，这是一张对模型来说更容易解释的收据。请注意，这两张收据都是从挪威超市拍摄的，考虑到模型是在英语环境下训练的，这可能会引起模型问题。

我还将测试我在代尔夫特理工大学学习期间所做的某些讲义：

![我将用于查询模型的文档片段。图片由作者提供。文档也是由作者创建的](img/2dec4218aa764be13fa421b903f954cd.png)

我将用于查询模型的文档片段。图片由作者提供。文档也是由作者创建的，

讲义字体较小，还有一些手写数据，这可能会给模型带来问题。

使用收据和讲义是因为收据允许我使用数据图像（而非数字原生数据）来测试模型，而讲义则允许我测试数字原生数据，包括打印和手写数据。

我将接着测试这四份文档中的每一份。理想情况下，我会实施定量测试，以在大样本量上正确测试模型。然而，在这种情况下，由于我正在进行模型的表面测试，我将进行定性测试。定性测试意味着我将通过手动查询模型并反思模型的响应来判断模型的表现。这将使我能够了解模型的工作原理，尽管我无法对模型的表现得出任何具有统计意义的结论。

### 测试第一张，最左侧的收据：

**问题:** 这张收据来自哪家公司？

**DocOwl 响应:** rema 1000

**我的想法:** 正确，模型理解到用最大字体写的第一个名字是公司名称，并且正确读取了文本 "rema 1000"，这与收据上的其他文本大相径庭。

**问题:** 收据中最常见的商品是什么？请给出详细的解释。

**DocOwl 响应:** 最常见商品：Taffel Naturel 收据显示，最常见的购买商品是 "Taffel Naturel"，它在商品及其相应价格列表中出现。它列在 "TAFFEL" 类别下，是列表中唯一出现两次的商品，这表明客户购买了一次以上。

**我的想法:** 在这里，我测试了模型给出详细响应的能力，并且它成功地给出了接近正确答案。正确的答案应该是有两个最常见的商品：Taffel Naturell（它也拼错了单词 *Naturell*）

### 测试第二张，最右侧的收据：

**问题:** "收据上商品的总金额是多少？"

**DocOwl 响应:** 235.10

**我的想法:** 这是正确的答案。这很令人印象深刻，但模型仍然可以通过在收据上找到数字来找到答案。

**问题:** "收据上购买了多少件商品？"

**DocOwl 响应:** 8

**我的想法:** 这是一个难题，因为模型必须理解项目代表什么，然后计算项目的数量。此外，它必须排除所有其他部分，包括带有总数的最后一行。这非常令人印象深刻！该模型也仅训练以响应英文文档，并成功回答了挪威收据。

**问题:** 收据的日期和时间是什么？

**DocOwl 响应:** 02.10.23 18:29

**我的想法:** 再次，精确无误。此外，我喜欢 DocOwl 简洁直接的回答。这与我的经验形成对比，例如 Llama2，它总是喜欢在回答中添加很多不必要的文本。

### 测试最左侧的第一张讲义：

**问题:** 文档中哪些标题被粗体标记？

**DocOwl 响应:** 半梯度 TD 学习：使用 bootstrapping + 学习更快 - 线性模型的收敛 - 使用 Replay buffer - 使用目标网络 Naive online Q-learning：- 不稳定 - 时间差分算法（TD 误差是 bootstrapped）newQ = oldQ + a *(r* gamma) maxValue – ] det first QL larete on pb NTNU Online Q-learning：例如：半梯度 Q 学习 Deep Q-networks：- off policy - 在线 Q 算法的类别 - 使用 RB 和目标网络稳定 - 更新频率对效率/稳定性至关重要 仅用于离散空间，因为在连续空间中求解 Q(s)的最大值很困难 [/doc]

**我的想法:** 在这种情况下，模型误解了任务，但添加了比应该更多的信息。它以标题和一些标题下的文本作为回答。此外，响应中的几个书写错误突显了 OCR 免费文档理解的问题，这可能在使用 OCR 时表现得更好。

**问题:** 首个成功的深度强化学习算法是什么？

**DocOwl 响应:** 在线 Q-learning。

**我的想法:** 这是一个可以理解的回答，因为它读取“成功的深度强化学习算法”并期望答案在单词之后。然而，在这种情况下，正确的回答应该是 NFQ，考虑到成功的深度强化学习算法的文本。

### 测试最右侧的第二张讲义

**问题:** 文档中存在多少个图表？

**DocOwl 响应:** 4

**我的想法:** 很遗憾，这不正确，因为正确答案是两个。然而，由于文档难以解释，我认为这个错误并不关键。

**问题:** 绿色和蓝色颜色代表什么？

DocOwl 响应：分别是流、服务

**我的想法:** 考虑到模型必须理解颜色、阅读（我的丑陋）手写，并将颜色和手写之间的点连接起来，这很令人印象深刻。这表明模型对不同类型的任务已经很好地进行了泛化。

## **我的想法:** 关于模型的思考

在某些情况下，这是我在一段时间内看到的最令人印象深刻的模型。主要来说，这是关于模型在收据上的表现。然而，模型在处理讲义时遇到了困难，尽管我查询模型所使用的数据在理解上是有挑战性的。尽管如此，模型理解简单和复杂问题的能力，给出简洁的答案，以及适应给出更详细答案的能力，使得这个模型非常令人印象深刻。该模型在阅读收据或理解文档等几个应用领域可能具有革命性的影响。该模型灵活，在大多数情况下，都能给出你所寻找的精确答案。

这使得模型可以用于与文档聊天，并且可靠地输出仅必要的信息。这意味着你可以了解模型输出的结构，这允许你在其他任务中使用模型输出。一个例子是当被提示时，模型输出的日期和时间。你可以期待格式简洁，只包含将模型输出轻松转换为[DateTime 对象](https://docs.python.org/3/library/datetime.html)（假设日期在收据中相同）所必需的信息。

如果我要批评这个模型，那可能就只有它在英语中的可用性了。尽管它可以在其他语言中使用，就像您看到的它在挪威语中也能工作，但它对拼写错误的处理能力较弱。当使用不同的语言时，模型给出的响应准确性较低。这是可以预料的，但这也是模型的一个缺点。未来通过使模型多语言化，这个问题可以得到解决。在[GitHub](https://github.com/X-PLUG/mPLUG-DocOwl?tab=readme-ov-file)上，作者们表示他们计划创建一个包含中文和英文的多语言模型，但我还需要关于其他语言的更多信息。

## 结论

在这篇文章中，我展示了最新商业可用的文档理解模型之一。我讨论了该模型可以用于的不同任务以及如何在本地运行该模型。此外，我还通过使用不同的提示和文档查询模型进行了定性测试。这个测试突出了模型在某些任务上的出色表现，以及在测试模型时使用的收据上的出色表现。在更复杂的数据（如讲义）上，模型遇到了更多的困难，尽管这是由于数据的挑战性性质而预期的。总的来说，DocOwl 是一个出色的多模态文档理解模型。
