# 如何使用 Open-Sora-Plan 视频生成模型生成视频

> 原文：[`towardsdatascience.com/how-to-generate-videos-with-open-sora-plan-video-generation-model-fdee4151ec90`](https://towardsdatascience.com/how-to-generate-videos-with-open-sora-plan-video-generation-model-fdee4151ec90)

在这篇文章中，您将学习如何使用[Open-Sora-Plan 视频生成](https://github.com/PKU-YuanGroup/Open-Sora-Plan?tab=readme-ov-file)模型[1]，这是一个强大的模型，允许您创建自己的视频，正如您在[OpenAI Sora](https://openai.com/sora)中看到的那样。我将讨论您可以应用该模型的不同任务，例如生成动画视频和创建合成数据集。然后我将分享我对该模型性能的看法，并讨论其优缺点。最终，您应该对这个模型能带来的效用有一个更清晰的了解。

![Open-Sora-Plan 根据提示“撰写文章”生成的图像。该模型似乎理解了提示，因为它展示了纸张上的手写，但图像质量较低。图像由作者使用 Open-Sora-Plan 模型制作。](img/9bc26fbbe728351673adf31277223f39.png)

Open-Sora-Plan 根据提示“撰写文章”生成的图像。该模型似乎理解了提示，因为它展示了纸张上的手写，但图像质量较低。图像由作者使用 Open-Sora-Plan 模型制作。

## 动机

我写这篇文章的动机是，作为一名数据科学家，保持对机器学习最新模型的学习是非常重要的。跟上人工智能的持续进步需要时间和努力。因此，我在一系列文章中提到了我在[PapersWithCode](https://paperswithcode.com/)、[GitHub](https://github.com/)和[HuggingFace](https://huggingface.co/blog)等页面上发现的几个有潜力的模型。在发现一个模型有趣之后，我会亲自测试它，看看它是否可以帮助我正在处理的工作或个人项目。如果模型可能有益，我就会考虑将其应用于我需要的任务。

跟上最新模型对于了解人工智能的持续进步至关重要。这也使我在解决未来问题时更加得心应手，因为我将更加了解可以用来解决问题的潜在模型。我在发现最新 AI 模型系列中的第一篇文章是关于使用亚马逊的 Chronos 模型进行时间序列预测的[文章](https://towardsdatascience.com/how-to-effectively-forecast-time-series-with-amazons-new-time-series-forecasting-model-9e04d4ccf67e)，我的第二篇文章是关于令人惊叹的 DocOwl 视觉-语言模型，我强烈推荐您在下面查看：

> [**使用多模态文档机器学习模型查询您的文档**](https://towardsdatascience.com/using-a-multimodal-document-ml-model-to-query-your-documents-9bb3a2199380)

## 目录

· 动机 · 你可以将模型应用于的任务 · 在本地运行模型 ∘ 安装模型 ∘ 创建视频 · 测试模型 ∘ 测试 1：东京街道上的女士 ∘ 测试 2：金毛猎犬 ∘ 测试 3：阅读书籍的年轻人 · 我对该模型的想法 · 结论 · 参考文献

## 你可以将模型应用于的任务

考虑到这是一个视频生成模型，你可以将此模型应用于的主要任务是创建新的视频。然而，这些图像可以用作多种用途。一个用途的例子是创建图像或 GIF，就像我在这篇文章中给出的第一张图像一样，它是用 Open-Sora-Plan 模型创建的。创建这样的图像可以创造出美丽的艺术作品，与你自己制作视频相比，可以节省大量的时间。

创建合成数据集是生成模型另一个有趣的用例。合成数据集可以快速生成大量数据集，然后你可以使用这些数据集来训练你的机器学习模型。我之前在创建合成数据方面做了很多工作，例如微调你的 OCR 引擎，你可以在下面的内容中了解更多。

> [**如何创建合成数据集以微调你的 OCR**](https://pub.towardsai.net/how-to-make-a-synthesized-dataset-to-fine-tune-your-ocr-3573f1a7e08b)

生成合成数据通常会比手动生成和标注数据集快得多，这使得合成数据生成模型在视频生成方面成为一个令人兴奋的应用场景。然而，你应该意识到，让模型生成你数据集所需的确切类型的图像可能会很棘手。但如果你能成功做到这一点，一个大型、高质量的数据集可以迅速创建。

视频生成还可以用于创建动画电影。这是一个有趣的用例，因为今天创建动画电影是一个劳动密集型过程，人类必须投入大量精力来设计动画世界。使用视频生成模型可以更快地完成这项工作。然而，这里也有一些问题。第一个问题是视频生成模型的输出必须符合我们今天在动画电影中看到的行业标准。很少有人愿意观看低于当前标准的动画电影，因此模型必须足够好，以匹配今天动画电影的质量。

第二个问题是创建你想要的精确视频。视频生成模型是一个黑盒，这意味着尽管 Open-Sora-Plan 项目是完全开源的，但仍然很难理解模型内部发生了什么。在某些情况下，给定一个提示，生成你想要的精确视频可能会很困难。处理这个问题的一种方法是通过提示进行视频编辑，这是视频生成模型可以应用的另一个任务。

## 在本地运行模型

### 安装模型

Sora 模型的作者在[GitHub 页面](https://github.com/PKU-YuanGroup/Open-Sora-Plan)上解释了如何在本地运行该模型。然而，我仍将提供一个在您的计算机上本地运行模型的最简方法。

首先，使用以下命令克隆并进入 GitHub 仓库：

```py
git clone https://github.com/PKU-YuanGroup/Open-Sora-Plan
cd Open-Sora-Plan
```

您应该使用以下命令安装所需的软件包：

```py
pip install -e .
```

在您安装了所有必需的软件包之后，您可以使用以下命令运行代码：

```py
python -m opensora.serve.gradio_web_server
```

这将在本地启动一个[Gradio UI](https://www.gradio.app/)元素，该元素在本地主机地址上运行。在您的网页浏览器中打开此 localhost 地址，您可以使用它来本地创建视频。Gradio UI 将看起来像下面的图片：

![运行 Open-Sora-Plan 模型时看到的 Gradio 演示。图片由作者提供。](img/d868b73ecf1e6a39c20aae3c7985b451.png)

运行 Open-Sora-Plan 模型时看到的 Gradio 演示。图片由作者提供。

当您第一次运行代码时，它将为您从 HuggingFace 下载模型。该模型大约有 22GB，所以请确保您的计算机可以容纳它。在我的情况下，我的笔记本电脑上空间不足，因此我不得不连接一个外置 SSD。要将模型直接下载到 SSD（而不是到您的*.cache*目录），您可以进入位于：_Open-Sora-Planopensoraservegradio_web*server.py*的文件，并将四个‘cache_dir’字符串更改为您想要存储模型的目录，例如‘E:’，如果 E 是您的外置驱动器。

### 创建视频

我然后输入提示“撰写文章”，并将其转换为 GIF 格式以在 Medium 上显示，我得到了：

![从提示“撰写文章”生成并运行 50 个样本步骤的 Open-Sora-Plan 视频。如您所见，在这种情况下，结果并不太令人印象深刻。视频由作者使用 Open-Sora-Plan 制作。](img/be87daacdc9c4c89a67fea3a3ccb4e95.png)

由作者使用 Open-Sora-Plan 生成的“撰写文章”提示和运行 50 个样本步骤的视频。如您所见，在这种情况下，结果并不太令人印象深刻。视频由作者使用 Open-Sora-Plan 制作。

您还可以调整模型的某些参数：

+   **样本步骤** – 模型将采样的步骤数。请注意，如果您增加这个数值，推理时间将会增加。作者建议创建图像时使用 50 步，制作视频时使用 150 步。

+   **指导尺度** – 这个变量表示您给予模型多少创造性自由。数字越小，Open-Sora-Plan 将拥有更多的创造性自由，这意味着视频将越少与您的提示相对应。而数字越大，生成的视频将与提示更加对应。

+   **生成图像** – 如果您只想生成图像而不是视频，就像我在文章中给出的第一张图像那样。

## 测试模型

我不会通过给出各种提示来测试模型并观察其表现。我还会通过查看 Sora 模型的样本并使用相同的提示来生成使用 OpenSora 模型的视频来比较 OpenAI Sora 模型。不幸的是，由于版权原因，我无法直接在这篇文章中展示 OpenAI Sora 的视频。不过，我将会直接链接到一个你可以看到 OpenAI Sora 模型结果的页面。

### 测试 1：东京街道上的女士

[来自 OpenAI 网站的 OpenAI Sora 示例](https://openai.com/sora)（向下滚动到您看到的第一个视频）

![这是一位女士在东京街道上走动的视频。由作者使用 Open-Sora-Plan 模型制作。](img/93861ada09fb66e2fa3189cad3095621.png)

这是由作者使用 Open-Sora-Plan 模型制作的关于一位女士在东京街道上走动的视频。

这个视频很有趣。我的初步想法是，模型正确地设置了背景中的标志和街道上走动的女士，这表明模型很好地理解了世界以及世界如何用文字来描述。视频开头的人类看起来也很自然。然而，几秒钟后，模型失去了对物理世界的跟踪，你看到女士有一些不自然的动作。尽管如此，这看起来仍然很令人印象深刻，并且场景让我想起了相应的 OpenAI 视频。

### 测试 2：金毛猎犬

[来自 YouTube 的 OpenAI Sora 示例](https://youtu.be/HK6y8DAPN_0?si=0E8foBRZa_wiEv8e&t=21)

Open-Sora-Plan 示例：

![这是一些金毛猎犬的视频。由作者使用 Open-Sora-Plan 模型制作。](img/1f56d950586da6078311140a31047266.png)

这是由作者使用 Open-Sora-Plan 模型制作的一些金毛猎犬的视频。

哇，这个视频比上一个视频更有说服力。Open-Sora-Plan 模型将构成金毛猎犬的细节做得几乎完美，为狗创造了一个逼真的世界。视频中的两只最接近的狗看起来非常令人印象深刻，而背景中的狗则相互融合并稍微模糊。

### 测试 3：一位年轻人正在读书

[来自 YouTube 的 OpenAI Sora 示例](https://youtu.be/HK6y8DAPN_0?si=azeN4ip0iRzqr2qt&t=277)

Open-Sora-Plan 示例：

![](img/defa209f002ed9535a390744197a6ded.png)

再次，模型通过在云中放置一个看起来年轻的男子和一本书来理解查询，这很令人印象深刻。不幸的是，这个男子的脸看起来相对扁平，就像二维一样，并且模型在创建人类脚的准确表示方面有些吃力。但我仍然认为，模型在这里做得非常出色！

## 我对这个模型的想法

我认为这是一个有趣的项目，使得视频生成模型对公众更加易于访问。作者在网站上提供的示例看起来制作精良且准确，尽管目前视频相对较短，仅限于几秒钟。

当观察模型的表现时，我看到一个主要的优势和一个主要的弱点。优势在于模型理解它所收到的提示。要求模型展示一位女士在街道上行走，视频里就确实出现了这样的环境。当我要求一个写文章的视频时，它创造了一个有人手、钢笔和笔记本的世界。这证明了模型的文本方面工作得很好。

然而，主要的弱点是模型无法创建在我们物理世界中能够工作的视频。例如，在一位女士在东京街道上行走视频的开始，一切看起来都很正常。然后，大约一秒后，存在于我们世界中的物理定律（而非数字世界中的），完全消失了。模型需要帮助理解我们世界的物理特性。自然地，这在视频生成模型中是一个挑战。尽管如此，如果模型对物理世界有更深入的理解，它很快就能创建出超逼真的视频。

![如果 Open-Sora-Plan 模型能够进一步掌握我们世界的物理特性，它就能达到其全部潜力。照片由 Igor Omilaev 在 Unsplash 提供](img/216b1fda50e8cc1f829b81f5f987be5a.png)

如果 Open-Sora-Plan 模型能够进一步掌握我们世界的物理特性，它就能达到其全部潜力。照片由 [Igor Omilaev](https://unsplash.com/@omilaev?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/two-hands-touching-each-other-in-front-of-a-pink-background-gVQLAbGVB6Q?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 提供

你对模型性能的解释将取决于你的期望。如果你期望这个模型的表现与 OpenAI Sora 相当，你将感到满意，因为 Open-Sora-Plan 生成的视频远未达到 OpenAI Sora 的质量。然而，如果不将这个模型与 OpenAI Sora 进行比较，这确实是一项令人印象深刻的工作。能够运行一个能够创建完全合成视频的开源项目是令人惊讶的，GitHub 仓库的作者们做了巨大的工作。此外，我期待看到这个仓库将如何改进。

考虑在他们的 [GitHub ReadMe 页面](https://github.com/PKU-YuanGroup/Open-Sora-Plan?tab=readme-ov-file)上给出的任务列表中为 Open-Sora-Plan 项目做出贡献。尽管 Open-Sora-Plan 模型的性能远远不及 OpenAI Sora 模型，但 Open-Sora-Plan 模型有很大的潜力。能够创建一个开源的视频生成工具在许多场景中可能非常有用，例如内容创作。然而，意识到危险至关重要，例如深度伪造。然而，对抗深度伪造日益严重的问题的一个强大方法就是了解今天 AI 模型的能力，这使得识别深度伪造变得更加容易。

## 结论

在这篇文章中，我讨论了 Open-Sora-Plan 开源视频生成模型。我讨论了你可以将模型应用于的不同任务，以及如何在你的电脑上本地运行该模型。此外，我还对一系列提示进行了测试，以确定其功能。最后，我也表达了我对该模型的个人观点。总的来说，该模型的表现远远不及 OpenAI Sora，但 Open-Sora-Plan 是一个非常令人印象深刻的工程项目。我期待模型性能的进一步改进。开源视频生成领域有很大的潜力，这可以极大地造福许多人。

你也可以阅读我在 [WordPress](https://eivindkjosbakken.wordpress.com/) 上的文章。

## 参考文献

[1] PKU-Yuan 实验室 & Tuzhan AI 等 (2024). *Open-Sora-Plan*. GitHub. [`doi.org/10.5281/zenodo.10948109`](https://doi.org/10.5281/zenodo.10948109)
