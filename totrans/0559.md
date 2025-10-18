# 如何从你的数据中创建强大的嵌入以供你的 AI 使用

> 原文：[`towardsdatascience.com/how-to-create-powerful-embeddings-from-your-data-to-feed-into-your-ai-995d834479bb`](https://towardsdatascience.com/how-to-create-powerful-embeddings-from-your-data-to-feed-into-your-ai-995d834479bb)

从你的数据中创建高质量的嵌入对于你的 AI 系统的有效性至关重要。本文将展示你可以使用的不同方法，将你的数据从图像、文本和音频等格式转换为强大的嵌入，这些嵌入可以用于你的机器学习任务。你创建高性能嵌入的能力将对你的 AI 系统的性能产生重大影响，因此学习和理解如何制作高质量的嵌入是至关重要的。

![从照片中创建嵌入。图像由 ChatGPT 制作。"制作一个 AI 从照片中创建嵌入的图像"提示。ChatGPT，4，OpenAI，2024 年 2 月 18 日。https://chat.openai.com.](img/5eb5be26a13ebb6649fa7a9a35103f5b.png)

从照片中创建嵌入。图像由 ChatGPT 制作。"制作一个 AI 从照片中创建嵌入的图像"提示。*ChatGPT*，4，OpenAI，2024 年 2 月 18 日。[`chat.openai.com.`](https://chat.openai.com.)

## 引言

本文的动机在于，从你的数据中创建好的嵌入对于大多数 AI 系统至关重要，因此这是你经常需要做的事情，创建更好的嵌入是提高你所有未来 AI 系统的好方法。创建嵌入的使用案例包括聚类、相似性搜索和异常检测等任务，所有这些都可以从更好的嵌入中获得巨大好处。本文将探讨计算嵌入的两种主要方法；使用在线模型或训练你自己的模型，这两者都将在本文的后续部分中讨论。

![创建嵌入的流程。首先检索你的数据，例如可以是图像、文本或音频数据。将数据输入到嵌入模型中，该模型输出生成的嵌入。图像由作者使用 Whimsical.com 制作。](img/57be9c0737b44357ae18ed38ec8dc80a.png)

创建嵌入的流程。首先检索你的数据，例如可以是图像、文本或音频数据。将数据输入到嵌入模型中，该模型输出生成的嵌入。图像由作者使用[Whimsical.com](https://whimsical.com/)制作。

## 目录

· 引言 · 目录 · 动机和用例 · 使用 PyTorch 模型创建嵌入 · 使用 HuggingFace 模型创建嵌入 ∘ 方法 1 ∘ 方法 2 · 使用 GitHub 创建嵌入 · 使用付费模型创建嵌入 · 创建你自己的嵌入 ∘ 自编码器 ∘ 在下游任务上训练你自己的模型 · 创建嵌入时的典型错误 ∘ 忘记使用预训练模型 ∘ 许可 · 结论

## 使用 PyTorch 模型创建嵌入

创建嵌入的一个更简单的方法是利用[PyTorch 模型库](https://pytorch.org/vision/stable/models.html)中的嵌入模型。这个库为你提供了访问一系列预训练模型的便捷途径，这些模型可以直接使用。这意味着你可以在自己的数据上使用这些模型，而无需对模型进行训练。

如果你想要为你的图像获取嵌入，例如可以使用 2015 年引入的[ResNet 模型](https://arxiv.org/abs/1512.03385)。确保你已经安装了 PyTorch（你可以在[PyTorch 网站](https://pytorch.org/)上这样做），然后你可以运行以下代码，部分来自[PyTorch 模型库教程](https://pytorch.org/vision/stable/models.html)。

```py
from torchvision.models import resnet50, ResNet50_Weights
from PIL import Image as PILImage

# Initialize the Weight Transforms
resnet50(weights=ResNet50_Weights.DEFAULT)

img = PILImage.open("image1.jpg")

# Initialize the Weight Transforms
weights = ResNet50_Weights.DEFAULT
preprocess = weights.transforms()

# Apply it to the input image
img_transformed = preprocess(img)

# Initialize model
weights = ResNet50_Weights.DEFAULT
model = resnet50(weights=weights)

# Set model to eval mode
model.eval()
model(img_transformed.unsqueeze(0)).detach().numpy()
```

其中 image1.jpg 可以是任何你想要的图像。我使用了[这个 Unsplash 上的图像](https://unsplash.com/photos/black-laptop-computer-turned-on-on-table-vpOeXr5wmR4)作为输入到我的模型中的图像，这就是你下面看到的图像。

![James Harrison 在 Unsplash 上的照片](img/19ae70c790bb84fa73743450e024e7a0.png)

[James Harrison](https://unsplash.com/@jstrippa?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/black-laptop-computer-turned-on-on-table-vpOeXr5wmR4?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

运行代码后的结果是形状为(1,1000)的张量，看起来像这样：

![使用 ResNet 50 模型对上述图像进行编码的嵌入输出。假设你使用了相同的模型，你可以期待看到类似的结果。图片由作者提供。](img/51e07edd63585da6ad899898f6010a45.png)

使用 ResNet 50 模型对上述图像进行编码的嵌入输出。假设你使用了相同的模型，你可以期待看到类似的结果。图片由作者提供。

你可以在 PyTorch 的[模型库网站](https://pytorch.org/vision/stable/models.html)上找到其他模型，那里你可以找到图像分类、目标检测和视频分类等下游任务上的模型。

PyTorch 模型库的优势在于其易用性。假设你已经使用了 PyTorch 框架，许多强大的模型只需一行代码即可供你使用。尽管预训练模型不一定能生成最佳嵌入，但它们仍然能够在许多机器学习任务上实现高性能，我也有过使用像 ResNet 这样的旧模型，在创建图像嵌入等简单任务上仍然表现良好的经验。因此，我建议不要低估这些模型的力量。

![ResNet 18 模型架构。图片由作者提供。](img/384a460da51063d2e882521a82e87772.png)

ResNet 18 模型架构。图片由作者提供。

## 使用 HuggingFace 模型创建嵌入

如果你想查看更高级和最新的模型，我推荐你访问[HuggingFace 网站](https://huggingface.co/blog)。HuggingFace 是一个网站，许多最新的机器学习模型都上传在这里供大家使用。在 HuggingFace 上，你可以获取用于各种下游任务的不同模型。你可以从 HuggingFace 获取的主要模型类型包括：

+   多模态模型

+   计算机视觉

+   自然语言处理

+   音频

+   表格

+   强化学习

模型类型来自[HuggingFace 模型网站](https://huggingface.co/models)，在那里你还可以查看每种模型类型的进一步下游任务。

要从 HuggingFace 模型中提取嵌入，你应该知道模型通常是如何上传的。作者通常上传两种类型的模型。

1.  **基础模型**。这些是嵌入模型，没有训练最终层以执行下游任务，如句子分类。基础模型通常在标题*模型*下。所以如果你想找到 RoBERTa 基础模型，你会在*RobertaModel*中查找。下面图片左侧展示了基础模型的示例。

1.  **微调模型**。这些是基础模型，加上一些训练用于执行下游任务的最终层。如果你想从这些模型中提取嵌入，你必须从模型的隐藏状态中提取嵌入，忽略模型的最终层。通常有几个微调模型，它们以.命名。例如，如果你想为序列分类下游任务找到 RoBERTa，你会在*RobertaForSequenceClassification*中查找。下面图片右侧展示了微调模型的示例。

![展示基础模型（左侧）和针对下游任务微调模型（右侧）之间差异的图示。基础模型是一个嵌入模型，输出一个一维嵌入，在这种情况下，是一个表示图像的 784 个元素的数组。微调模型输出最终预测，在这种情况下，可能是预测图像是一只猫的模型。如果你想使用微调模型来创建嵌入，你只需要使用模型右侧的前两层，因此输出是一个一维向量。图片由作者使用 Whimsical.com 和 Draw.io 制作。](img/a0341f9a70d674fa3262cb0f9676d8ac.png)

展示基础模型（左侧）和针对下游任务微调模型（右侧）之间差异的图示。基础模型是一个嵌入模型，输出一个一维嵌入，在这种情况下，是一个表示图像的 784 个元素的数组。微调模型输出最终预测，在这种情况下，可能是预测图像是一只猫的模型。如果你想使用微调模型来创建嵌入，你只需要使用模型右侧的前两层，因此输出是一个一维向量。图片由作者使用[Whimsical.com](https://whimsical.com/)和[Draw.io](https://app.diagrams.net/)制作。

在我使用 HuggingFace 模型的经历中，两种类型的模型都可以工作，因此我建议测试两种模型。如果你只想要嵌入，Base 模型可能是最终的正确选择，但有时在最终层进行微调后，嵌入可能会变得更好，特别是如果微调任务与你使用嵌入的目的相关。因此，建议测试两种类型的模型，考虑到 HuggingFace 模型的易用性，这通常不是一个需要大量努力的任务。因此，花额外的时间测试两种模型可以是一个有价值的时间利用方式。

例如，如果我想获取文本嵌入，我会这样做：

### 方法 1

1.  前往[HuggingFace](https://huggingface.co/models) Transformers 网站

1.  在左侧（如果需要滚动）找到*文本模型*，并按下其中一个模型

1.  在你按下所选的下游任务后，我会按右上角的*最多下载*或*趋势*排序

这将为你提供所选模型的全面概述。你还可以在下面的其他方法中找到一些模型，但请注意，你通常会对每个模型看到更少的信息，并且你会看到更多来自社区成员（不一定是最初的模型作者）的模型

### 方法 2

1.  前往[HuggingFace 模型网站](https://huggingface.co/models)

1.  在左侧找到*文本模型*（如果需要滚动），并按下适合的下游任务。例如，对于文本嵌入，我会尝试*文本分类*和*句子相似度*任务

1.  在你按下所选的下游任务后，我会按右上角的*最多下载*或*趋势*排序

例如，你可以使用以下代码使用基础 Roberta 模型创建文本嵌入，用于句子*使用 Roberta 模型进行嵌入*：

```py
# embedding with base roberta model
from transformers import AutoTokenizer, RobertaModel
import torch

sentence = "Embedding using the Roberta model"

tokenizer = AutoTokenizer.from_pretrained("roberta-base")
model = RobertaModel.from_pretrained("roberta-base", add_pooling_layer=True)

inputs = tokenizer(sentence, return_tensors="pt")
outputs = model(**inputs)

embedding = outputs.pooler_output
```

这将输出一个形状为（1×768）的张量

如果你想要使用针对序列分类微调的 Roberta 模型创建文本嵌入，可以使用以下代码：

```py
# embedding from fine-tuned roberta model for sequence classification
import torch
from transformers import AutoTokenizer, RobertaForSequenceClassification
sentence = "Embedding using the Roberta model"

tokenizer = AutoTokenizer.from_pretrained("cardiffnlp/twitter-roberta-base-emotion")
model = RobertaForSequenceClassification.from_pretrained("cardiffnlp/twitter-roberta-base-emotion", output_hidden_states=True)

inputs = tokenizer(sentence, return_tensors="pt")

with torch.no_grad():
    outputs = model(**inputs)

embedding = torch.mean(outputs["hidden_states"][-1], dim=1) #grabbing the last hidden layer, and applying mean pooling to get embedding
```

这也将输出一个形状为（1×768）的张量。

你可以在[HuggingFace 网站](https://huggingface.co/docs/transformers/model_doc/roberta#overview)上了解更多关于 Roberta 模型的信息。

* * *

HuggingFace 是一个有用的网站，因为研究论文的作者通常会将其模型发布在 HuggingFace 上，这对于进一步的研究非常重要，既可以验证论文中取得的结果，也可以允许在现有研究的基础上进行进一步的研究。因此，HuggingFace 是 AI 研究发展的主要贡献者，并且是一个你可以利用来查找最新公共可用模型的网站。

HuggingFace 的另一个有用特性是它能够及时更新最新的模型。这是我注意到 PyTorch 模型库和 HuggingFace 模型之间最大的区别。这是因为 HuggingFace 更频繁地更新最新的公开可用机器学习模型。

## 使用 GitHub 创建嵌入

另一种寻找可以为您的 AI 系统创建良好嵌入的模型的方法是使用 GitHub。许多作者会上传训练模型所需的代码，以及 GitHub 上下载模型权重的链接。如果 GitHub 上有模型权重，它们通常也会在 HuggingFace 上，在这种情况下，您可以自然地使用上述方法，但有时这不幸地并不总是如此。使用 GitHub 上的模型通常比使用 HuggingFace 上的模型需要更多的努力，但如果您在 GitHub 上找到一个特别有用的模型，这可能值得投入时间。

在 GitHub 上找到好模型可能会有困难。一种常见的寻找模型的方法是简单地通过 Google 搜索您要查找的任务，一个 GitHub 仓库可能会出现在搜索结果中。另一种方法是搜索科学文章数据库，如[Google Scholar](https://scholar.google.com/)或[ArchiveX](https://arxiv.org/)，以找到包含良好模型的科学论文。这些论文通常会包括包含代码和模型权重的 GitHub 仓库。

然而，在 GitHub 上找到好模型的最佳方式是使用 Meta 的[[PapersWithCode](https://paperswithcode.com/)](https://paperswithcode.com/)网站。PapersWithCode 突出了包含代码的发表科学文章的不同科学研究。因此，在 PapersWithCode 上，您可以找到适合您特定用例的好模型，然后找到该模型的代码。我还建议选择*浏览最新技术*标签，以查看当前选择任务的最佳模型。使用这种方法，您可以找到一些特别好的模型，您可以使用这些模型为您的数据集创建嵌入。我会使用的创建嵌入的模型流程是：

![从 PapersWithCode 寻找最佳嵌入模型的流程图。图片由作者使用 Whimsical.com 制作](img/98bb5b25600c2c0ccafb5dff7afce154.png)

从 PapersWithCode 寻找最佳嵌入模型的流程图。图片由作者使用[Whimsical.com](https://whimsical.com/)制作

## 使用付费模型创建嵌入

如果您想要最佳的嵌入效果，通常使用付费在线 API 是最佳选择。多家公司提供此类 API，例如[Microsoft Azure](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/embeddings?tabs=console)、[Google Cloud](https://cloud.google.com/vertex-ai/docs/generative-ai/embeddings/get-text-embeddings)或[OpenAI](https://platform.openai.com/docs/guides/embeddings)。这些嵌入的成本自然会根据您使用的模型以及您想要嵌入的数据量而有所不同。如果您只是在从事一个爱好项目，并确保您不会过度使用嵌入 API，我认为成本可以相当合理。例如，OpenAI 提供了一种带有*text-embedding-3-small*模型的文本嵌入 API，每美元可以提供大约 3750 万个单词！（这是根据[OpenAI 网站](https://platform.openai.com/docs/guides/embeddings/embedding-models)上的定价计算的，每美元 62500 页，假设每页 800 个标记，即 800*0.75=每页 600 个单词，因此 62500*600=每美元 3750 万个单词）。除非您要嵌入大量文本，否则这相当便宜。

使用付费 API 嵌入服务有几个优点：

1.  这些嵌入模型的使用非常简单。您需要获取一个 API 密钥，然后可以使用您选择的公司网站上的示例代码，这样您就有了嵌入。

1.  这些嵌入模型是专门训练以提供有意义的嵌入的。与许多其他训练用于执行下游任务的模型相比，这通常会产生更高质量的嵌入。

1.  您将能够访问最先进的状态模型，这些模型通常在 HuggingFace 等网站上无法免费获得。这意味着付费 API 生成的嵌入质量通常可以达到最佳水平。

在这里，我想在使用付费 API 时提醒大家。首先，很容易失去对 API 使用的跟踪，如果不加以控制，可能会产生高昂的费用。因此，我强烈建议您在使用 API 时保持高度警觉，因为每次使用都会产生费用。此外，完全理解定价模型可能很困难。例如，您通常不知道确切发送给 API 的单词数量，这可能导致 API 的费用与您预期的不同。因此，我建议提前计算 API 使用产生的费用，以确保您不会遇到任何意外费用。最后，您还必须始终确保您的 API 密钥安全，并确保它不会落入错误的手中，这可能会产生高昂的费用。

## 创建您自己的嵌入

我将要讨论的最后一个创建嵌入的方法是从零开始创建自己的嵌入。使用这种方法可能会有难度，并且你很可能无法复制先前方法的嵌入质量，因为创建一个好的嵌入模型需要大量的计算能力。然而，制作自己的嵌入可以是一个重要的学习经验，以全面理解嵌入是如何工作的，以及它们可以用于什么，这就是为什么我也推荐这种方法。下面，我将展示两种创建自己嵌入的方法。

### 自动编码器

自动编码器是接受输入，例如图像，将其缩小到较低维度，然后尝试从较低维度重新创建输入数据的模型。[GeeksForGeeks](https://www.geeksforgeeks.org/implementing-an-autoencoder-in-pytorch/?ref=lbp)已经创建了一篇关于它是如何工作以及如何创建自己的自动编码器的优质文章，我推荐阅读。作为一个训练自己的自动编码器的例子，你需要掌握大量的图像，例如 MNIST 数据集，你可以[从这里下载](https://www.kaggle.com/datasets/hojjatk/mnist-dataset)。然后，你可以通过使用线性层（编码器）将每个图像缩小到较低维度，并使用另一组线性层（解码器）重新创建相同的图像来训练模型。训练完成后，你只能使用缩小线性层（编码器）作为你图像的嵌入。

![一个自动编码器架构。前两层是编码器，后两层是解码器。图片由作者提供。](img/f67224dcd41d4416780b0c3dc7534d92.png)

一个自动编码器架构。前两层是编码器，后两层是解码器。图片由作者提供。

### 在下游任务上训练自己的模型

创建自己嵌入的另一种方法是训练一个模型，例如图像分类。同样，你可以下载[MNIST 数据集](https://www.kaggle.com/datasets/hojjatk/mnist-dataset)，并创建一个图像分类网络，你可以在[这个 PyTorch 教程](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html)中了解它。训练完成后，你可以忽略图像分类模型中的最终分类层，以获得嵌入。

为了更好地理解这一点，我将通过 Python 代码示例来展示。首先，定义一个模型架构，如下例所示，我接受一个(28×28)的图像，并输出 10 个类中的一个预测，类似于 MNIST 问题。

```py
import torch
import torch.nn as nn
import torch.nn.functional as F

class SimpleCNN(nn.Module):
    def __init__(self):
        super(SimpleCNN, self).__init__()
        self.conv1 = nn.Conv2d(1, 32, kernel_size=3, padding=1)
        self.conv2 = nn.Conv2d(32, 64, kernel_size=3, padding=1)
        self.pool = nn.MaxPool2d(2, 2)
        self.fc1 = nn.Linear(64 * 7 * 7, 128)
        self.fc2 = nn.Linear(128, 10)

    def forward(self, x):
        x = F.relu(self.conv1(x))
        x = self.pool(x)
        x = F.relu(self.conv2(x))
        x = self.pool(x)
        x = x.view(-1, 64 * 7 * 7)
        x = F.relu(self.fc1(x))
        x = self.fc2(x)
        return x

    def predict(self, x):
        #return class that is predicted
        return torch.argmax(self.forward(x), dim=1)

    def get_embedding(self, x):
        with torch.no_grad(): #we don't need gradients for the embedding
            x = F.relu(self.conv1(x))
            x = self.pool(x)
            x = F.relu(self.conv2(x))
            x = self.pool(x)
            x = x.view(-1, 64 * 7 * 7)
            x = F.relu(self.fc1(x))
            return x
```

在这里，你可以看到如何使用微调模型来检索嵌入。要为模型获取类别预测，你会使用 *predict* 方法，该方法输出一个介于 0–9 之间的数字。然而，如果你只想获取图像的嵌入，你可以使用 _get*embedding* 方法，该方法类似于 *forward* 方法（用于训练模型），使用了大量的模型层，但 _get*embedding* 方法忽略了最终的完全连接层 *self.fc2*，因此，而不是输出一个介于 0–9 之间的数字，_get*embedding* 方法输出一个形状为 (1×128) 的向量，这可以作为输入图像的嵌入使用。

因此，要使用上面定义的模型，你需要训练模型，例如使用 [这个 PyTorch 教程](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html)，通过前向函数进行训练。训练后，你可以使用 get_embedding 函数为图像获取有意义的嵌入。

## 创建嵌入时的典型错误

我还想提到一些在创建嵌入时可能会犯的典型错误。这些是在我为我的数据集创建嵌入时犯过的错误。

### 忘记使用预训练模型

这一点可能听起来很明显，但例如，当使用 PyTorch 或 HuggingFace 模型时，可能会犯错误，即检索到一个非预训练模型，这本质上只是一个具有一组随机初始化权重的模型架构。因此，每次你获取一个模型时，请确保它是该模型的预训练版本

### 许可证

如果你使用模型进行非商业用途，这通常不是问题，公开可用的模型大多数情况下至少会有一个个人或学术许可。然而，如果你在公司工作或想将嵌入用于商业用途，你必须了解你使用的模型的许可。具有非商业许可的模型不能以任何方式用于商业目的，因此在使用模型之前，你应该小心检查其许可。寻找允许商业使用的许可，如 [MIT 许可证](https://opensource.org/license/mit/) 或 [Apache 2.0 许可证](https://www.apache.org/licenses/LICENSE-2.0)。

## 结论

在这篇文章中，你了解到了你可以使用不同的方法来获取数据的嵌入。嵌入对于你将使用的任何 AI 模型都很有用，并且可以从所有数据类型（如图像、文本和音频）中创建嵌入。我提到的用于计算嵌入的不同方法包括：

+   PyTorch 模型

+   HuggingFace 模型

+   GitHub 模型

+   支付的 API，如 Google、Microsoft 或 OpenAI

+   创建自己的嵌入

这些方法中的任何一种都可以用来将你的数据转换为嵌入，然后可以用于诸如聚类、相似性搜索或分类等任务。

如果你想继续学习更多关于嵌入的内容，你可以阅读我关于理解嵌入和图质量的 Towards Data Science 文章：

> [**通过理解嵌入质量来提高 AI 性能的方法**](https://towardsdatascience.com/how-to-improve-ai-performance-by-understanding-embedding-quality-8bcbcb37a60f)
> 
> [**如何测试图质量以提高图机器学习性能**](https://towardsdatascience.com/how-to-test-graph-quality-to-improve-graph-machine-learning-performance-ad63f4e5b3dc)

你也可以阅读我在[WordPress](https://eivindkjosbakken.wordpress.com/)上的文章。
