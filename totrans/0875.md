# 神经风格迁移的论文概述

> 原文：[`towardsdatascience.com/paper-walkthrough-neural-style-transfer-fc5c978cdaed`](https://towardsdatascience.com/paper-walkthrough-neural-style-transfer-fc5c978cdaed)

## 简介

最近，由于公开可用的 AI 模型，如 ChatGPT、Gemini、Claude 等的发布，"生成式 AI" 这个术语在全球范围内成为了一个热门话题。众所周知，它们的初始能力仅限于理解和生成文本，但很快它们也获得了在图像上执行相同任务的能力。更具体地说，关于图像数据的生成模型，实际上有大量的模型变体可供选择，其中每一个都有其特定的用途。到目前为止，我已经在 Medium 上发表了一些关于图像数据生成 AI 的文章，例如 [Autoencoder](https://becominghuman.ai/the-deep-autoencoder-in-action-digit-reconstruction-bf177ccbb8c0) 和 [Variational Autoencoder (VAE)](https://becominghuman.ai/using-variational-autoencoder-vae-to-generate-new-images-14328877e88d)。在今天的文章中，我将讨论另一个迷人的生成算法：神经风格迁移。

神经风格迁移（NST）最初由 Gatys 等人在 2015 年发表的一篇题为 "*A Neural Algorithm of Artistic Style*" 的论文中提出 [1]。论文中解释说，他们的主要目标是把一幅图像（通常是绘画）的艺术风格转移到另一幅图像上，因此得名“风格迁移”。请看下面图 1 中的示例，作者将左上角的图片用不同的画作进行了重新风格化。

![图 1\. 将 NST 应用于原始图像（左上角）并使用 J.M.W. Turner 的《弥诺陶洛斯的沉船》（右上角），文森特·梵高的《星夜》（左下角），以及爱德华·蒙克的《呐喊》（右下角）的风格 [1]。](../Images/06e8598e724c67834fda98888a10b90c.png)

图 1\. 将 NST 应用于原始图像（左上角）并使用 *《弥诺陶洛斯的沉船》*（右上角）由 J.M.W. Turner 创作的风格，《星夜》（左下角）由文森特·梵高创作，《呐喊》（右下角）由爱德华·蒙克创作 [1]。

* * *

## NST 的理念

这篇研究的作者解释说，图像的内容和风格可以通过 CNN 进行分离。这本质上意味着如果我们有两个图像，我们可以从第一个图像中提取内容，从第二个图像中提取艺术风格。通过结合它们，我们可以获得一个新的图像，它保留了第一个图像的内容，但用第二个图像的风格进行绘制。在初始步骤中执行的内容和风格分离是基于这样一个事实，即 CNN 中通常较浅的层专注于提取低级特征，例如边缘、角和纹理，而较深的层则负责捕获高级特征，例如类似于特定对象的模式。实际上，我们可以将低级特征视为图像的风格，而将高级特征视为图像的内容。

为了利用这种行为，我们需要有三个图像：*内容图像*、*风格图像*和*生成图像*。*内容图像*是风格将会用来自*风格图像*的艺术图案替换的那个图像。在过程中，*内容*和*风格图像*实际上都没有被修改，因为这两个图像将作为基准真相。另一方面，*生成图像*是我们将基于*内容图像*的内容信息和*风格图像*的风格信息进行修改的那个图像。最初，*生成图像*可以是随机噪声或*内容图像*的克隆。在训练过程的后期，我们将逐渐更新这个图像内部的像素值，使其在*内容*和*风格图像*之间最小化差异。

### NST 架构

根据论文，NST 的骨干是 VGG-19 模型。三个图像在网络中的流动可以在下面的图 2 中看到。

![图 2. 在预训练的 VGG19 模型[2]中生成、风格和内容图像的流动。](../Images/611c1641036de583447184d26c339615.png)

图 2. 在预训练的 VGG19 模型[2]中**生成**、**风格**和**内容图像**的流动。

上面的 VGG-19 网络最初通过同时接受我们的*内容*、*风格*和*生成图像*来工作。内容图像（蓝色）将从网络的开始处理到 _conv4*2*层。对于风格图像（绿色），我们也从输入层传递它，但对于这个图像，我们将从 _conv1*1*、_conv2*1*、_conv3*1*、_conv4*1*和 _conv5*1*中提取特征图。同样，*生成图像*（橙色）也通过网络传递，我们将从用于*内容*和*风格图像*的相同层中提取特征图。此外，我们还可以在图中看到，所有在 _conv5*1*之后的层都不是必须实现的，因为我们的图像不会通过这些层。

### 内容与风格损失

在 NST 中实现了两个损失函数，即 *内容损失* 和 *风格损失*。正如其名所示，*内容损失* 用于计算 *内容图像* 和 *生成图像* 之间的差异。通过最小化这个损失，我们将在 *生成图像* 中保留 *内容图像* 的内容信息。在上面的图 2 中，*内容损失* 将应用于由蓝色和相应的橙色箭头（从 _conv4*2* 层出来的两个箭头）产生的特征图。同时，*风格损失* 用于计算 *风格图像* 和 *生成图像* 的特征图之间的差异，即绿色和相应的橙色箭头之间的差异。通过最小化 *风格损失*，我们的 *生成图像* 应该在艺术图案方面与 *风格图像* 相似。

从数学的角度讲，*内容损失* 可以使用图 3 中显示的公式来定义。在公式中，*P* 代表与 *内容图像 p* 对应的特征图。同时，*F* 是从 *生成图像 x* 中获得的特征图。输入参数 *l* 表示特征图 *P* 和 *F* 来自同一层，在这种情况下，它指的是 _conv4*2* 层。顺便说一下，如果你经常与回归模型一起工作，你应该熟悉这个公式，因为它本质上只是一个均方误差 (MSE)。

![图 3. 内容损失的数学定义 [1]。](../Images/8560d97f1c15739527d671a76c212db9.png)

图 3. **内容损失** 的数学定义 [1]。

关于风格损失，我们可以使用图 4 中的公式来计算。该公式将每个层 *l* 的 *风格损失 E* 与加权因子 *w* 相加。

![图 4. 计算整体风格损失的公式 [1]。](../Images/51db768adb77778ea454ee5aa1d12faa.png)

图 4. 计算整体风格损失的公式 [1]。

每个层的 *风格损失* 本身在图 5 中的公式中定义，实际上它只是一个专门用于计算从 *风格图像 A* 的特征图到 *生成图像 G* 的特征图的 Gram 矩阵之间差异的 MSE 函数。如果你还不熟悉 *Gram 矩阵*，不要担心，我将在下一节中讨论它。

![图 5. 从单个特征图计算风格损失的公式 [1]。](../Images/729b24992d5454b01b3b0b6d26da08a9.png)

图 5. 从单个特征图计算风格损失的公式 [1]。

既然我们已经有了计算*内容*和*风格损失*的想法，我们现在可以将它们结合起来形成*总损失*。您可以在图 6 中看到，*内容*和*风格损失*之间的求和是通过加权参数*α*和*β*完成的。这两个系数允许我们控制损失函数的强调程度。所以，如果我们想强调内容，我们可以增加*α*，或者如果我们想让风格更占主导地位，我们可以为*β*使用更高的值。

![图 6. 计算总损失的公式 [1]。](../Images/433cf83c1c119935b65d32ce6f2c6c50.png)

图 6. 计算总损失的公式 [1]。

在训练阶段后期，基于 VGG 的网络权重将被冻结，这意味着我们不会进一步训练模型。相反，我们将使用损失函数的值来更新*生成图像*的像素值。正因为如此，"训练"这个词实际上并不是描述这个过程的最佳方式，因为网络本身并没有经过训练。一个更好的词是"优化"，因为我们的目标是优化生成的图像。所以，从现在开始，我将使用"优化"这个词来指代这个过程。

### Gram 矩阵

在上一节中，我提到计算*风格损失*时，是在 Gram 矩阵上而不是在平面特征图上进行的 MSE 计算。我们计算 Gram 矩阵的原因是因为它是一种有效的方法来提取关于特征图内两个或更多通道之间相关性的信息。查看图 7 和图 8 以了解 Gram 矩阵是如何构建的。在这个示例中，我假设我们的特征图有 8 个通道，每个通道的空间维度为 4×4。我们首先需要做的是展平空间维度并将通道垂直堆叠，如下所示。

![图 7. 展平空间维度 [2]。](../Images/326f634a2e02bc59d868b28c0ce6aae4.png)

图 7. 展平空间维度 [2]。

之后，得到的数组将与其转置相乘以构建实际的 C×C（在这种情况下为 8×8）大小的 Gram 矩阵。这种矩阵乘法操作会导致特征图失去其空间信息，但作为回报，它捕捉了通道之间的相关性，代表了与其艺术风格相对应的纹理和模式。因此，现在我们为什么需要使用 Gram 矩阵来计算*风格损失*应该已经非常清晰了。

![图 8. 通过将空间展平的特征图与其转置相乘获得 Gram 矩阵 [2]。](../Images/ea059408ceaa3e53e21030ae48f4c510.png)

图 8. 通过将空间展平的特征图与其转置相乘获得 Gram 矩阵 [2]。

* * *

## 从零开始实现 NST

既然我们已经理解了 NST 背后的定理，现在我们将开始编写代码。我们首先需要做的是导入所有必需的模块。

```py
# Codeblock 1
import os
import torch

import torch.nn as nn
import torch.optim as optim
import torchvision.models as models
import matplotlib.pyplot as plt

from PIL import Image
from tqdm import tqdm
from torchvision import transforms
from torchvision.models import VGG19_Weights
from torchvision.utils import save_image
```

这些模块相当标准。我相信如果你有训练 PyTorch 模型的经验，它们应该不会让你感到困惑。但如果你还不熟悉它们，也不要担心，因为我们会在进行过程中确保你理解它们的使用。

接下来，我们将检查我们的计算机是否安装了 GPU。如果安装了，代码将自动将`'cuda'`分配给`device`变量。尽管这个 NST 实现可以在没有 GPU 的情况下工作，但我强烈建议你不要这样做，因为进行 NST 优化在计算上非常昂贵。

```py
# Codeblock 2
device = torch.device('cuda' if torch.cuda.is_available else 'cpu')
```

### 参数初始化

对于这个优化任务，我们需要配置几个参数，具体细节可以在下面的代码块 3 中看到。

```py
# Codeblock 3
IMAGE_SIZE    = 224    #(1)
EPOCHS        = 20001  #(2)
LEARNING_RATE = 0.001  #(3)
ALPHA         = 1      #(4)
BETA          = 1000   #(5)
```

在这里，我将`IMAGE_SIZE`设置为 224，如第`#(1)`行所示。我选择这个数字的原因很简单，因为它与原始 VGG 输入形状相匹配。实际上，如果你想让图像具有更高的分辨率，技术上是可以使用更大的尺寸的。然而，请记住，这会导致优化过程变得更长。

接下来，我将`EPOCHS`设置为 20,001（`#(2)`），是的，多出了那个 1。我必须承认这个数字有点奇怪，但实际上它只是一个技术细节，让我能够在第 20,000 个 epoch 得到结果。好吧，你稍后会知道。关于`EPOCHS`的一个重要注意事项是，更高的数字并不一定意味着对每个人来说结果都更好。这本质上是由于生成式 AI 的性质，在某个点上它只是个人偏好的问题。在优化过程的后期，即使我使用了较大的`EPOCHS`值，我仍会在特定间隔保存生成的图像，这样我就可以选择我最喜欢的结果。

对于`LEARNING_RATE`（`#(3)`），0.001 基本上是我经常用于这个参数的数字。然而，从理论上讲，改变这个数字应该会影响优化过程的速度。最后，对于`ALPHA`（`#(4)`)和`BETA`（`#(5)`），我配置它们以 1/1000 的比例。论文中提到，如果我们使用更小的比例（即，将`BETA`设置得更高），会导致艺术风格过于突出，使得图像内容不太明显。请看下面的图 9，看看不同的*α/β*比例如何影响生成的图像。

![图 9. 使用不同的 alpha/beta 比例生成的图像[1]。当比例设置为 1/100,000 时，风格图像似乎非常突出（最左侧）。此外，随着我们向更深层次移动，艺术风格变得更加复杂。](../Images/e541c57eaeaf4f51c3279c94f0087644.png)

图 9. 使用不同的 alpha/beta 比例生成的图像[1]。当比例设置为 1/100,000 时，风格图像似乎非常突出（最左侧）。此外，随着我们向更深层次移动，艺术风格变得更加复杂。

### 图像加载与预处理

在参数初始化之后，我们现在将继续进行图像加载和预处理函数。下面是代码块 4 的实现。

```py
# Codeblock 4
def load_image(filename):

    transform = transforms.Compose([
        transforms.Resize(IMAGE_SIZE),  #(1)
        transforms.ToTensor(),  #(2)
        transforms.Normalize(mean=[0.485, 0.456, 0.406],  #(3)
                             std=[0.229, 0.224, 0.225])
    ])

    image = Image.open(filename)  #(4)
    image = transform(image)  #(5)
    image = image.unsqueeze(0)  #(6)

    return image
```

这个函数通过接受要加载的图像文件名来工作。在实际加载图像之前，我们在函数内部首先使用 `transforms.Compose()` 定义预处理步骤，这包括调整大小（#(1)）、转换为 PyTorch 张量（#(2)）和归一化（#(3)）。我这里使用的归一化参数是从 ImageNet 的均值和标准差获得的，即预训练的 VGG-19 所训练的数据集。通过使用相同的配置，我们允许预训练模型以最佳性能运行。

图像本身是通过 PIL 的 `Image.open()` 函数加载的（#(4)）。然后，我们直接使用我们刚才定义的转换步骤对其进行预处理（#(5)）。最后，我们应用 `unsqueeze()` 方法来创建批处理维度。尽管在这种情况下，每个批处理中只有一个图像，但仍然需要添加这个维度，因为 PyTorch 模型基本上是为处理一批图像而设计的。

我们将使用维多利亚图书馆的图片和星夜这幅画。下面图 10 显示了它们未经处理的原始形式。

![图 10. 我在 2015 年拍摄的维多利亚图书馆的图片（左）[2] 将被用作内容和生成图像，而文森特·梵高的星夜画作（右）[3] 将作为风格图像。](../Images/dca150ad720b390710b2f164d8f77f1f.png)

图 10. 我在 2015 年拍摄的维多利亚图书馆的图片（左）[2] 将被用作 **内容** 和 **生成** **图像**，而文森特·梵高的星夜画作（右）[3] 将作为 **风格** **图像**。

现在我们将使用上面定义的 `load_image()` 函数来加载这些图像。详情请见代码块 5。

```py
# Codeblock 5
content_image = load_image('Victoria Library.jpg').to(device)  #(1)
style_image = load_image('Starry Night.jpg').to(device)  #(2)
gen_image = content_image.clone().requires_grad_(True)  #(3)
```

在这里，我使用维多利亚图书馆的图片作为 *内容图像*（#(1)），而画作将作为 *风格图像*（#(2)）。在这种情况下，相同的维多利亚图书馆图片也将用于 *生成图像*（#(3)）。正如我之前提到的，可以使用随机噪声来生成它。然而，我决定不这样做，因为根据我的实验，我发现由于某些原因，*内容图像*的信息没有正确地传递到 *生成图像* 中。在这里，我们还需要对 *生成图像* 应用 `requires_grad_(True)`，以便允许其像素值通过反向传播进行更新。

我们可以通过运行以下代码来检查图像是否已正确加载和预处理。你可以在生成的输出中看到，现在两张图像的高度都是 224 像素，这正是我们之前设置的。`transforms.Resize()` 函数会自动调整宽度以保持宽高比，确保图像看起来成比例。此外，你可能还会注意到它们的颜色变暗了，这是由归一化过程引起的。

```py
# Codeblock 6
plt.imshow(content_image.permute(0, 2, 3, 1).squeeze().to('cpu'))
plt.show()

plt.imshow(style_image.permute(0, 2, 3, 1).squeeze().to('cpu'))
plt.show()
```

![图 11. 两张图像已成功加载并预处理（来自代码块 6 的输出）[2]。](../Images/d19a88e86c648d4d94772a43f58daebc.png)

图 11. 两张图像已成功加载并预处理（来自代码块 6 的输出）[2]。

### 修改 VGG-19 模型

在 PyTorch 中，可以使用 `models.vgg19()` 容易地加载 VGG-19 架构。由于我们想使用其预训练版本，我们需要将 `VGG19_Weights.IMAGENET1K_V1` 传递给 `weights` 参数。如果你是第一次运行代码，它将自动开始下载权重，大约 550 MB。

```py
# Codeblock 7
models.vgg19(weights=VGG19_Weights.IMAGENET1K_V1)
```

在我们实际修改架构之前，我想让你先看看下面的完整版本。

```py
# Codeblock 7 output
VGG(
  (features): Sequential(
    (0): Conv2d(3, 64, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (1): ReLU(inplace=True)
    (2): Conv2d(64, 64, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (3): ReLU(inplace=True)
    (4): MaxPool2d(kernel_size=2, stride=2, padding=0, dilation=1, ceil_mode=False)
    (5): Conv2d(64, 128, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (6): ReLU(inplace=True)
    (7): Conv2d(128, 128, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (8): ReLU(inplace=True)
    (9): MaxPool2d(kernel_size=2, stride=2, padding=0, dilation=1, ceil_mode=False)
    (10): Conv2d(128, 256, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (11): ReLU(inplace=True)
    (12): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (13): ReLU(inplace=True)
    (14): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (15): ReLU(inplace=True)
    (16): Conv2d(256, 256, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (17): ReLU(inplace=True)
    (18): MaxPool2d(kernel_size=2, stride=2, padding=0, dilation=1, ceil_mode=False)
    (19): Conv2d(256, 512, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (20): ReLU(inplace=True)
    (21): Conv2d(512, 512, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (22): ReLU(inplace=True)
    (23): Conv2d(512, 512, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (24): ReLU(inplace=True)
    (25): Conv2d(512, 512, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (26): ReLU(inplace=True)
    (27): MaxPool2d(kernel_size=2, stride=2, padding=0, dilation=1, ceil_mode=False)
    (28): Conv2d(512, 512, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (29): ReLU(inplace=True)
    (30): Conv2d(512, 512, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (31): ReLU(inplace=True)
    (32): Conv2d(512, 512, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (33): ReLU(inplace=True)
    (34): Conv2d(512, 512, kernel_size=(3, 3), stride=(1, 1), padding=(1, 1))
    (35): ReLU(inplace=True)
    (36): MaxPool2d(kernel_size=2, stride=2, padding=0, dilation=1, ceil_mode=False)
  )
  (avgpool): AdaptiveAvgPool2d(output_size=(7, 7))
  (classifier): Sequential(
    (0): Linear(in_features=25088, out_features=4096, bias=True)
    (1): ReLU(inplace=True)
    (2): Dropout(p=0.5, inplace=False)
    (3): Linear(in_features=4096, out_features=4096, bias=True)
    (4): ReLU(inplace=True)
    (5): Dropout(p=0.5, inplace=False)
    (6): Linear(in_features=4096, out_features=1000, bias=True)
  )
)
```

我必须承认，我在图 2 中展示的 VGG-19 架构有点过于简化。然而，从某种意义上说，这个想法实际上是相同的，即我们将从 _conv4*2* 层获取 *内容图像* 的输出，以及从 _conv1*1*、_conv2*1*、_conv3*1*、_conv4*1* 和 _conv5*1* 获取 *风格图像* 的输出。在上面的代码块 7 输出中，_conv4*2* 对应于第 21 层，而用于 *风格图像* 的五个层分别对应于第 0、5、10、19 和 28 层。我们将根据这个要求修改预训练模型，如下面的 `ModifiedVGG()` 类所示。

```py
# Codeblock 8
class ModifiedVGG(nn.Module):
    def __init__(self):
        super().__init__()

        self.layer_content_idx = [21]  #(1)
        self.layer_style_idx = [0, 5, 10, 19, 28]  #(2)

        #(3)
        self.model = models.vgg19(weights=VGG19_Weights.IMAGENET1K_V1).features[:29]

    def forward(self, x):

        content_features = []  #(4)
        style_features = []    #(5)

        for layer_idx, layer in enumerate(self.model):
            x = layer(x)  #(6)

            if layer_idx in self.layer_content_idx:
                content_features.append(x)  #(7)

            if layer_idx in self.layer_style_idx:
                style_features.append(x)  #(8)

        return content_features, style_features  #(9)
```

在类内部，我们首先创建 `__init__()` 方法。在这里，我们指定了将要从中提取特征图的层的索引，如第 `#(1)` 和 `#(2)` 行所示。预训练的 VGG-19 模型在第 `#(3)` 行初始化。请注意，在这里我使用 `[:29]` 来获取从开始到第 28 层的所有层。这基本上是因为对于这个 NST 任务，只需要将张量流到网络的末端。

接下来，在`forward()`方法内部，我们首先分配了两个列表，一个用于存储来自*内容图像*（`#(4)`）的特征图，另一个用于存储来自*风格图像*（`#(5)`）的特征图。由于 VGG 架构仅由顺序层组成，我们可以使用典型的`for`循环进行前向传播。使用这种方法，前一层特征图将直接输入到下一层（`#(6)`）。每当相应的`if`语句返回`True`时，`content_features`（`#(7)`）和`style_features`（`#(8)`）列表都将附加一个特征图。值得注意的是，对于*内容图像*的`if`语句只会被调用一次，因为我们只想保留第 21 层的特征图。尽管有这种行为，但我仍然在循环中实现了它，以便于灵活性，这样你就可以根据需要从多个层中获取内容特征图。

`content_features`和`style_features`列表将是我们的`forward()`方法的返回值（`#(9)`）。稍后，如果你将*内容图像*输入到网络中，你只需取第一个输出。如果你将*风格图像*输入到其中，那么你可以取第二个输出。每次你将*生成图像*输入到网络中时，你都需要取两个输出。

现在，我们可以通过将`content_image`和`style_image`通过`ModifiedVGG()`类来检查我们的类是否正常工作。下面是代码块 9 的详细信息。

```py
# Codeblock 9
modified_vgg = ModifiedVGG().to(device).eval()  #(1)

content_features = modified_vgg(content_image)[0]  #(2)
style_features = modified_vgg(style_image)[1]  #(3)

print('content_features lengtht:', len(content_features))
print('style_features lengtht:', len(style_features))
```

```py
# Codeblock 9 output
content_features length : 1
style_features length   : 5
```

在上述代码中，我们首先初始化我们刚刚创建的模型（`#(1)`）。记住，由于我们不会进一步训练网络，我们需要使用`eval()`方法冻结其权重。接下来，我们现在可以前向传播*内容*（`#(2)`）和*风格图像*（`#(3)`）。如果我们打印出两个输出的元素数量，我们可以看到`content_features`只包含一个元素，而`style_features`包含 5 个元素，其中每个元素都对应于所选层的特征图。

为了使底层过程更清晰，我想展示存储在两个列表中的特征图。为此，你需要遵循一些技术细节。— 嗯，这实际上是我们每次想要使用 PyTorch 显示处理过的图像时都需要做的事情。— 如代码块 10 所示，由于 PyTorch 将张量的通道维度放置在第一个轴上，我们需要使用`permute()`方法将其与最后一个轴交换，以便 Matplotlib 可以显示它。接下来，我们还需要使用`squeeze()`来删除批次维度。由于`_conv4*2*`层实现了 512 个内核，我们的内容图像现在表示为 512 个通道的特征图，每个通道存储有关图像内容的不同信息。为了简化，我将只显示前 5 个通道，这可以通过简单的索引方法实现。

```py
# Codeblock 10
plt.imshow(content_features[0].permute(0, 2, 3, 1).squeeze()[:,:,0].to('cpu').detach())
plt.show()

plt.imshow(content_features[0].permute(0, 2, 3, 1).squeeze()[:,:,1].to('cpu').detach())
plt.show()

plt.imshow(content_features[0].permute(0, 2, 3, 1).squeeze()[:,:,2].to('cpu').detach())
plt.show()

plt.imshow(content_features[0].permute(0, 2, 3, 1).squeeze()[:,:,3].to('cpu').detach())
plt.show()

plt.imshow(content_features[0].permute(0, 2, 3, 1).squeeze()[:,:,4].to('cpu').detach())
plt.show()
```

下面是经过 VGG 网络从输入层到**conv4*2**层处理后维多利亚图书馆的样子。尽管这些表示是抽象的，可能看起来难以直观解释，但它们包含了网络用于重建内容的重要信息。

![图 12. VGG-19 网络所有层处理后的内容图像的可视化，直至 conv4_2 层，分别从左到右显示通道 0、1、2、3 和 4（来自代码块 10 的输出）[2]。](../Images/23f46acf4ee077ff76dbb4a849e07b1c.png)

图 12. VGG-19 网络所有层处理后的内容图像的可视化，直至**conv4_2**层，分别从左到右显示通道 0、1、2、3 和 4（来自代码块 10 的输出）[2]。

使用相同的机制，我们还可以显示从输入层到五个选定层处理后的*风格图像*。如果你检查原始的 VGG 论文[4]，你会看到由**conv1*1**、**conv2*1**、**conv3*1**、**conv4*1**和**conv5*1**产生的特征图分别是 64、128、256、512 和 512。在下面的代码中，我随意选择每个特征图中的一个通道进行显示。

```py
# Codeblock 11
plt.imshow(style_features[0].permute(0, 2, 3, 1).squeeze()[:,:,60].to('cpu').detach())
plt.show()

plt.imshow(style_features[1].permute(0, 2, 3, 1).squeeze()[:,:,12].to('cpu').detach())
plt.show()

plt.imshow(style_features[2].permute(0, 2, 3, 1).squeeze()[:,:,71].to('cpu').detach())
plt.show()

plt.imshow(style_features[3].permute(0, 2, 3, 1).squeeze()[:,:,152].to('cpu').detach())
plt.show()

plt.imshow(style_features[4].permute(0, 2, 3, 1).squeeze()[:,:,76].to('cpu').detach())
plt.show()
```

你可以在生成的输出中看到，*风格图像*在初始层中非常清晰，表明这些层的特征图对保留风格信息是有用的。然而，值得注意的是，从更深层的特征中提取风格信息也是为了保留更高阶的艺术风格的重要。这一观点实际上在图 9 中得到证明，其中艺术风格在**conv3*1**层比在**conv1*1**层看起来更复杂。

![图 13. 风格图像依次通过 VGG-19 网络处理至 conv1_1、conv2_1、conv3_1、conv4_1 和 conv5_1 层，分别从左到右（来自代码块 11 的输出）[2]。](../Images/1f31321da5ac22a3e217ade65113949f.png)

图 13. 风格图像依次通过 VGG-19 网络处理至**conv1_1**、**conv2_1**、**conv3_1**、**conv4_1**和**conv5_1**层，分别从左到右（来自代码块 11 的输出）[2]。

### 创建 Gram 矩阵

在使用 MSE 计算损失之前，*风格*和*生成图像*的特征图都将被转换为 Gram 矩阵。图 7 和 8 中先前展示的 Gram 矩阵计算在下面的`compute_gram_matrix()`函数中实现。这个函数的工作方式相当直接。它首先将空间维度展平（`#(1)`），然后得到的张量与其转置进行矩阵乘法（`#(2)`）。

```py
# Codeblock 12
def compute_gram_matrix(feature_map):
    batch_size, num_channels, height, width = feature_map.shape

    feature_map_flat = feature_map.view(num_channels, height*width)  #(1) 
    gram_matrix = torch.matmul(feature_map_flat, feature_map_flat.t())  #(2)

    return gram_matrix
```

现在，我将实际应用这个函数来计算我们之前存储在`style_features`列表中的*风格图像*特征图的 Gram 矩阵。此外，我还会可视化它们，以便你能更好地理解这个矩阵。查看下面的代码块 13，看看我是如何做到这一点的。

```py
# Codeblock 13
style_features_0 = compute_gram_matrix(style_features[0])
style_features_1 = compute_gram_matrix(style_features[1])
style_features_2 = compute_gram_matrix(style_features[2])
style_features_3 = compute_gram_matrix(style_features[3])
style_features_4 = compute_gram_matrix(style_features[4])

plt.imshow(style_features_0.to('cpu').detach())
plt.show()

plt.imshow(style_features_1.to('cpu').detach())
plt.show()

plt.imshow(style_features_2.to('cpu').detach())
plt.show()

plt.imshow(style_features_3.to('cpu').detach())
plt.show()

plt.imshow(style_features_4.to('cpu').detach())
plt.show()
```

![图 14。来自风格图像（代码块 13 的输出）的不同特征图的 Gram 矩阵[2]。](../Images/54fdebbf2c2655fa82b970bc0cc1e376.png)

图 14。来自风格图像（代码块 13 的输出）的不同特征图的 Gram 矩阵[2]。

图 14 中显示的输出与图 8 中的插图相一致，其中每个矩阵的大小与对应特征图中的通道数相匹配。这些矩阵内部的颜色本身表示两个通道之间的相关性得分，其中较高的值用较浅的颜色表示。实际上，我们从这些矩阵中无法得出太多解释。然而，请记住，它们包含图像中的风格信息。我们在这里唯一能看到的是从左上角到右下角的细微对角线。这种模式是有意义的，因为通道与其自身（对角线元素）之间的相关性通常高于不同通道之间的相关性（非对角线元素）。

### 损失函数与优化器

*生成图像*的像素强度值将根据*内容*和*风格损失*的加权总和进行更新。正如我之前提到的，这两个损失函数实际上是相同的：均方误差。由于这个原因，我们不需要为它们创建单独的函数。同时，对于优化器，有很多资料建议我们应该使用 L-BFGS 优化器进行 NST。然而，我在论文中并没有找到任何关于它的明确信息。因此，我认为我们使用任何优化器都是完全可以的。在这种情况下，我将只使用 Adam。

在下面的代码块中，我从头开始实现 MSE 损失函数，并从 PyTorch 模块初始化 Adam 优化器。你需要注意的一件事是，我们需要将我们的*生成图像*传递给`params`参数，而不是模型的权重。这样，每次优化步骤都会更新`gen_image`的像素值，同时保持模型权重不变。

```py
# Codeblock 14
def MSE(tensor_0, tensor_1):
    return torch.mean((tensor_0-tensor_1)**2)

optimizer = optim.Adam(params=[gen_image], lr=LEARNING_RATE)
```

### 反归一化函数

如果我们回到图 11，您会注意到*内容*和*样式图像*在归一化后颜色变得奇怪。因此，我们需要对生成的*图像*应用所谓的去归一化过程，以便颜色恢复到原始状态。我们在下面的`denormalize()`函数中实现了这个机制。`mean`（`#(1)`）和`std`（`#(2)`）参数与代码块 4 中归一化过程中使用的相同值。使用这两个值，我们在行（`#(3)`）上执行操作，将像素值从围绕 0 的中心重新缩放到其原始范围。

```py
# Codeblock 15
def denormalize(gen_image):
    mean = torch.tensor([0.485, 0.456, 0.406], device=device).view(1, 3, 1, 1)  #(1)
    std = torch.tensor([0.229, 0.224, 0.225], device=device).view(1, 3, 1, 1)  #(2)

    gen_image = gen_image*std + mean  #(3)

    return gen_image
```

### NST 优化

由于我们已经准备好了所有必要的组件，现在我们将它们编译成一个单独的函数，我将其命名为`optimize()`。请参阅下面的代码块 16a、16b 和 16c 以获取详细信息。

```py
# Codeblock 16a
def optimize():

    #(1)
    content_losses = []
    style_losses = []
    total_losses = []

    for epoch in tqdm(range(EPOCHS)):
        content_features = modified_vgg(content_image)[0]  #(2)
        style_features = modified_vgg(style_image)[1]  #(3)

        gen_features = modified_vgg(gen_image)
        gen_features_content, gen_features_style = gen_features  #(4)
```

这个函数最初通过分配 3 个空列表来工作，每个列表用于跟踪`content`、`style`和`total loss`（`#(1)`）。在每个 epoch 中，我们将*内容*、*样式*和*生成图像*通过我们之前创建的修改后的 VGG 网络传递。记住，对于*内容图像*，我们只提取内容特征（`#(2)`），而对于*样式图像*，我们只取其样式特征（`#(3)`）。这基本上是我为什么分别使用`[0]`和`[1]`索引器来获取这两个特征的原因。至于生成图像，我们需要其内容和样式特征，因此我们将它们分别存储在`gen_features_content`和`gen_features_style`中（`#(4)`）。

我之前提到，我们的三个输入图像是同时处理的。然而，在上面的代码中，我是逐个喂入它们的。不用担心这种实现上的差异，因为这只是技术问题。我实际上这样做只是为了简化，这样您可以更好地理解整个 NST 优化算法。

```py
# Codeblock 16b
        content_loss = 0  #(1)
        style_loss = 0  #(2)

        for content_feature, gen_feature_content in zip(content_features, gen_features_content):
            content_loss += MSE(content_feature, gen_feature_content)  #(3)

        for style_feature, gen_feature_style in zip(style_features, gen_features_style):

            style_gram = compute_gram_matrix(style_feature)  #(4)
            gen_gram = compute_gram_matrix(gen_feature_style)  #(5)

            style_loss += MSE(style_gram, gen_gram)  #(6)

        total_loss = ALPHA*content_loss + BETA*style_loss  #(7)
```

仍然在同一个循环中，我们将*内容*和*样式*损失设置为 0，如代码块 16b 中的行`#(1)`和`#(2)`所示。之后，我们遍历*内容图像*和*生成图像*的所有内容特征来计算 MSE（`#(3)`）。再次提醒您，这个循环只会迭代一次。我们为样式特征创建类似的循环，在这种情况下，我们在计算 MSE（`#(6)`）和将其累加到`style_loss`之前，从*样式图像*（`#(4)`）和*生成图像*（`#(5)`）中计算每个样式特征的 Gram 矩阵。在获得`content_loss`和`style_loss`之后，我们使用之前设置为 1 和 1000 的`ALPHA`和`BETA`系数对它们进行加权。

`optimize()`函数尚未完成。我们将在下面的代码块 16c 中继续它。实际上，以下代码仅实现了训练 PyTorch 模型的常规步骤。在这里，我们使用`zero_grad()`方法清除优化器跟踪的梯度（`#(1)`），然后在当前 epoch 计算新的梯度（`#(2)`）。然后，我们使用`step()`方法根据梯度值更新可训练参数（`#(3)`），在我们的情况下，这些可训练参数指的是*生成图像*中的像素强度。

```py
# Codeblock 16c
        optimizer.zero_grad()  #(1)
        total_loss.backward()  #(2)
        optimizer.step()  #(3)

        #(4)
        content_losses.append(content_loss.item())
        style_losses.append(style_loss.item())
        total_losses.append(total_loss.item())

        #(5)
        if epoch % 200 == 0:
            gen_denormalized = denormalize(gen_image)
            save_image(gen_denormalized, f'gen_image{epoch}.png')

    return content_losses, style_losses, total_losses
```

之后，我们将当前 epoch 中获得的全部损失值添加到之前初始化的列表中（`#(4)`）。这一步不是强制性的，但我还是这样做，因为我想展示我们的损失值是如何随着优化过程的迭代而变化的。最后，我们每 200 个 epoch 对生成的图像进行反归一化并保存，以便我们可以选择最喜欢的结果（`#(5)`）。

优化函数完成后，我们现在将使用下面的代码运行它。在这里，我将损失值存储在`content_losses`、`style_losses`和`total_losses`列表中。坐下来放松，让 GPU 混合*内容*和*风格*图像。在我的情况下，我使用带有 Nvidia P100 GPU 的 Kaggle Notebook，完成 20,001 个优化步骤大约需要 15 分钟。

```py
# Codeblock 17
losses = optimize()
content_losses, style_losses, total_losses = losses
```

最后，在过程完成后，我们成功地用梵高的《星夜》风格重新绘制了维多利亚图书馆的图片。你可以在下面的图中看到，*风格图像*的效果在后续的 epoch 中变得更加明显。

![图 15. 从左到右分别为第 0 个、5000 个、10000 个、15000 个和 20000 个 epoch 的 NST 优化结果 [2]。](../Images/ccc44c55b15ffab2cc1d30aa991b042d.png)

图 15. 从左到右分别为第 0 个、5000 个、10000 个、15000 个和 20000 个 epoch 的 NST 优化结果 [2]。

谈到图 16 中的训练进度，三个图表的垂直轴代表损失值，而水平轴表示 epoch。 – 好吧，你可能在这里注意到一些不寻常的事情。 – 当我们训练一个深度学习模型时，我们通常希望损失值随着训练的进行而降低。对于*风格*和*总损失*来说，这确实是情况。然而，奇怪的是，*内容损失*的损失值却在增加。

这种现象发生是因为我们的*生成图像*是用*内容图像*的克隆初始化的，这意味着我们的初始*内容损失*为 0。随着训练的进行，*风格图像*的艺术风格逐渐被注入到*生成图像*中，导致*风格损失*降低，但同时也使得*内容损失*增加。这完全是有道理的，因为*生成图像*逐渐从*内容图像*演变而来。从理论上讲，如果我们用随机噪声初始化*生成图像*，我们可以在后续的时期预期到初始的*内容*和*风格损失*都有较高的值，最终在随后的时期中降低。

```py
# Codeblock 18
plt.title('content_losses')
plt.plot(content_losses)
plt.show()

plt.title('style_losses')
plt.plot(style_losses)
plt.show()

plt.title('total_losses')
plt.plot(total_losses)
plt.show()
```

![图 16. 当生成的图像初始化为与内容图像相同时的训练进度图。](img/a4c9cd2011b2ae0100f0d94e6d7ac2ae.png)

图 16. 当生成的图像初始化为与内容图像相同时的训练进度图。

* * *

这基本上就是我所能解释的关于 NST 理论及其实现的所有内容。如果您对此文章有任何想法，请随时评论。感谢阅读，祝您有个愉快的一天！

_P.S. 您可以在我的 GitHub 仓库中找到本文使用的代码。[这里是链接](https://github.com/MuhammadArdiPutra/medium_articles/tree/main/Paper%20Walkthrough%20-%20Neural%20Style%20Transfer%20(NST))._

* * *

## 参考文献

[1] Leon A. Gatys, Alexander S. Ecker, Matthias Bethge. 艺术风格的神经算法. Arxiv. [`arxiv.org/pdf/1508.06576`](https://arxiv.org/pdf/1508.06576) [访问日期：2024 年 10 月 6 日].

[2] 图片由作者原创创建。

[3] 文森特·梵高 – 星夜 – 谷歌艺术项目. 维基共享资源. [`commons.wikimedia.org/wiki/File:Van_Gogh_-_Starry_Night_-_Google_Art_Project.jpg`](https://commons.wikimedia.org/wiki/File:Van_Gogh_-_Starry_Night_-_Google_Art_Project.jpg) [访问日期：2024 年 10 月 7 日].

[4] Karen Simonyan, Andrew Zisserman. 非常深的卷积神经网络用于大规模图像识别. Arxiv. [`arxiv.org/pdf/1409.1556`](https://arxiv.org/pdf/1409.1556) [访问日期：2024 年 10 月 11 日].
