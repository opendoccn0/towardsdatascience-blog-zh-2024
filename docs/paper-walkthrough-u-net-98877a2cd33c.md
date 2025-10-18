# 论文解读：U-Net

> 原文：[`towardsdatascience.com/paper-walkthrough-u-net-98877a2cd33c`](https://towardsdatascience.com/paper-walkthrough-u-net-98877a2cd33c)

## U-Net 简介

当我们谈论图像分割时，不应忘记 U-Net，这是一种由 Ronneberger 等人[1]在 2015 年首次提出的神经网络架构。这个模型最初旨在对医学图像进行分割任务。后来，其他研究人员发现这个架构实际上也可以用于通用语义分割任务。此外，还可以利用该模型进行其他任务，如超分辨率（即将低分辨率图像上采样到更高分辨率）和扩散（即从噪声生成图像）。在这篇文章中，我想向您展示如何使用 PyTorch 从头开始实现 U-Net。您可以在图 1 中看到整个 U-Net 架构。通过观察这个结构，我认为这个网络得名的原因非常直观。

![图 1. U-Net 架构[1]。](../Images/2ab00e4b5870c45e54fd21bfa2bd860e.png)

图 1. U-Net 架构[1]。

架构中有几个关键组件。首先，有一个收缩路径，也称为编码器。这个组件负责将输入图像的空间维度从 572×572 逐渐缩小到 64×64。然而，请注意，每个下采样阶段的通道数翻倍，以补偿由于空间维度减少而导致的信息损失。相比之下，扩展路径（解码器）在减少通道数的同时将特征图扩展到更大的空间维度。尽管架构对称，但重要的是要注意，最终上采样阶段产生的输出在图像分辨率方面与输入不同。

编码器和解码器之间有两种类型的连接，即瓶颈和残差路径。网络的瓶颈部分对应于最后一个池化层和第一个转置卷积层之间的所有内容，即图 1 中显示的网络的最底层。同时，残差路径是帮助网络保留编码器中的高分辨率特征的灰色箭头（因为仅仅依赖瓶颈会导致空间信息的大量损失）。此外，我将其命名为残差路径的原因主要是因为它与 ResNet 中提出的不同。在那个架构中，我们在合并过程中执行逐元素求和，而在 U-Net 的情况下，我们则是将两个张量连接起来。

* * *

## 使用 PyTorch 实现 U-Net

我为这个项目做了三个导入：用于标准数学功能的 PyTorch 基础模块（`torch`）、用于加载神经网络层的 `nn` 子模块，以及从 `torchinfo` 中取出的 `summary()` 函数，用于打印出模型的详细信息。

```py
# Codeblock 1
import torch
import torch.nn as nn
from torchinfo import summary
```

### 编码器

现在模块已经成功加载，我们实际上可以开始编码了。让我们首先从编码器开始。在下面的图 2 中，所有属于编码器的组件都以绿色突出显示。如果你仔细观察这些编码器阶段，你会看到每个阶段都由两个连续的 3×3 卷积层组成，后面跟着一个 2×2 最大池化层。由于所有这些阶段执行的过程基本上是相同的，我们可以将每个阶段组合在一起并重复四次这个过程。

![图 2。U-Net 的编码器部分由四个下采样阶段组成 [2]。](../Images/0c1a200fe233ab1020b3cd262ebc4de6.png)

图 2。U-Net 的编码器部分由四个下采样阶段组成 [2]。

两个卷积层的堆叠在下面的代码块 2 和 3 中的 `DoubleConv()` 类中实现。在这里，我初始化了两个层（`conv_0` 和 `conv_1`）以及它们对应的批量归一化层（`bn_0` 和 `bn_1`）。实际上，批量归一化的使用在原始 U-Net 论文中并没有提到。然而，我仍然会实现它，因为通常它可以使模型获得更好的精度。在这篇文章中，我将只专注于演示如何实现 U-Net 架构。所以，如果你想真正训练这个模型，最好同时使用和不用批量归一化来验证我的假设是否正确。此外，如果你决定不使用批量归一化，确保你将卷积层的 `bias` 参数更改为 `True`（在代码块 2 中标记为 `#(1)` 和 `#(2)` 的行）。这基本上是因为如果你使用批量归一化，卷积层使用偏差项就没有意义了，因为归一化层会取消偏差。

```py
# Codeblock 2
class DoubleConv(nn.Module):
    def __init__(self, in_channels, out_channels):
        super().__init__()

        self.conv_0 = nn.Conv2d(in_channels=in_channels, 
                                out_channels=out_channels, 
                                kernel_size=3, bias=False)    #(1)
        self.bn_0 = nn.BatchNorm2d(num_features=out_channels)

        self.conv_1 = nn.Conv2d(in_channels=out_channels,
                                out_channels=out_channels, 
                                kernel_size=3, bias=False)    #(2)
        self.bn_1 = nn.BatchNorm2d(num_features=out_channels)

        self.relu = nn.ReLU(inplace=True)
```

由于所有层以及 ReLU 激活函数都已初始化，现在我们需要使用 `forward()` 函数将它们连接起来。提醒一下：在处理 CNN 时正确的层序列是 Conv-BN-ReLU，这正是我下面实现的架构。为了使过程更清晰，我在每个卷积操作之后也打印出了张量的维度。

```py
# Codeblock 3
    def forward(self, x):
        print(f'originaltt: {x.size()}')

        x = self.conv_0(x)
        x = self.bn_0(x)
        x = self.relu(x)
        print(f'after first convt: {x.size()}')

        x = self.conv_1(x)
        x = self.bn_1(x)
        x = self.relu(x)
        print(f'after second convt: {x.size()}')

        return x
```

我们可以运行代码块 4 来检查我们的 `DoubleConv()` 是否正常工作。在这里，我将网络设置为接受 1 通道图像并输出 64 通道图像，正如在标记为 `#(1)` 的行中所写的。随机数字的张量（`#(2)`），我们假设它是一个图像，其维度为 1×1×572×572。这个张量的每个轴分别代表单个批次中的图像数量、颜色通道数、图像高度和图像宽度。

```py
# Codeblock 4
double_conv = DoubleConv(in_channels=1, out_channels=64)    #(1)
x = torch.randn((1, 1, 572, 572))    #(2)
x = double_conv(x).size()
```

```py
# Codeblock 4 output
original                : torch.Size([1, 1, 572, 572])
after first conv        : torch.Size([1, 64, 570, 570])
after second conv       : torch.Size([1, 64, 568, 568])
```

上述输出显示，在每次卷积层之后，输入图像的高度和宽度都减少了两个像素，这与图 1 中第一个两个卷积过程所写的内容完全一致（572 到 570 和 570 到 568）。这种减少主要是由于 3×3 的内核大小和在卷积操作之前没有填充。

* * *

之前我提到，每个下采样阶段都由两个卷积层和一个最大池化层组成。到目前为止，我们已经成功实现了`DoubleConv()`类内部的两个卷积层，但还没有添加池化操作。现在我将创建一个新的类名为`DownSample()`，它封装了这两个卷积和池化操作。详细的代码如下所示。

```py
# Codeblock 5
class DownSample(nn.Module):
    def __init__(self, in_channels, out_channels):
        super().__init__()

        self.double_conv = DoubleConv(in_channels=in_channels, 
                                      out_channels=out_channels)    #(1)
        self.maxpool = nn.MaxPool2d(kernel_size=2, stride=2)    #(2)

    def forward(self, x):
        print(f'originaltt: {x.size()}')

        convolved = self.double_conv(x)
        print(f'after double convt: {convolved.size()}')

        maxpooled = self.maxpool(convolved)
        print(f'after poolingtt: {maxpooled.size()}')

        return convolved, maxpooled    #(3)
```

我认为上述代码中`__init__()`函数内部的内容非常直观。首先，我们使用了`DoubleConv()`类，该类的输入和输出通道数量可调节（`#(1)`），其次，我们使用了`nn.MaxPool2d()`层，其中`kernel_size`和`stride`参数的值均为 2（`#(2)`）。使用这种池化配置，产生的空间维度将缩小两倍。

仔细查看`forward()`函数，特别是标记为`#(3)`的行，你可以看到我们返回了双卷积层的输出（`convolved`）和池化层的输出（`maxpooled`）。我这样做的原因是因为每个下采样阶段都有两个分支：`convolved`是直接传输到解码器上采样阶段的张量，而`maxpooled`是将被带入后续层的张量。在下面的图中，`convolved`以粉色突出显示，而`maxpooled`以青色突出显示。

![图 3. 通过残差连接（粉色）直接传输到解码器的特征图以及将被输入到后续层的特征图（青色）[2]。](../Images/268508b15b5e2e0dbbe3a0058540559e.png)

图 3. 通过残差连接（粉色）直接传输到解码器的特征图以及将被输入到后续层的特征图（青色）[2]。

接下来，我们将通过运行下面的代码块 6 来检查我们刚刚创建的`DownSample()`类是否正常工作。这里我假设我们正在初始化第一个下采样阶段，它包括两个卷积层以及一个池化层。图 1 中写道，这个阶段的输出应该具有 284 的高度和宽度以及 64 个通道。我们做到了。

```py
# Codeblock 6
down_sample = DownSample(in_channels=1, out_channels=64)
x = torch.randn((1, 1, 572, 572))
x = down_sample(x)
```

```py
# Codeblock 6 output
original                : torch.Size([1, 1, 572, 572])
after double conv       : torch.Size([1, 64, 568, 568])
after pooling           : torch.Size([1, 64, 284, 284])
```

* * *

### 解码器

现在，让我们跳转到编码器的对应部分，即解码器。U-Net 的这一部分实际上逆转了编码器所做的下采样过程。因此，解码器内部的过程也被称为上采样。架构中的四个上采样阶段在下面的图 4 中以橙色突出显示。每个上采样阶段都包含一个转置卷积层，然后是两个连续的标准卷积层。在 U-Net 的情况下，转置卷积负责将图像的空间维度加倍，同时它也将通道数减半。同时，在后续步骤中使用标准卷积层是为了保持通道数，同时细化特征。

![图 4。解码器中的四个上采样阶段[2]。](../Images/13d165b33d7c52339170a7c7411b2657.png)

图 4。解码器中的四个上采样阶段[2]。

然而，实际上它并不像说的那样简单，因为我们还需要考虑残差路径是如何连接到每个上采样阶段的。主要思想实际上很简单：只需连接即可。但使其变得有些棘手的是，每个下采样阶段产生的特征图比上采样阶段产生的特征图要大。例如，如果你看图 1 中第一（最上面的）残差路径，你会看到来自编码器的特征图的空间维度是 568×568，而解码器中的是 392×392。因此，为了使连接成为可能，来自编码器的特征图需要被裁剪，以便两个张量的尺寸相匹配。在下面的代码块 7 中，我创建了一个名为`crop_image()`的函数来执行此操作。

```py
# Codeblock 7
def crop_image(original, expected):    #(1)

    original_dim = original.size()[-1]    #(2)
    expected_dim = expected.size()[-1]    #(3)

    difference = original_dim - expected_dim    #(4)
    padding = difference // 2    #(5)

    cropped = original[:, :, padding:original_dim-padding, padding:original_dim-padding]    #(6)

    return cropped
```

此函数接受两个张量：`original`和`expected`（`#(1)`）。前者指的是来自编码器的张量，而后者对应于已经位于解码器中的张量。所以基本上，我想将`original`张量的尺寸裁剪到与`expected`张量相同。在标记为`#(2)`和`#(3)`的行中，我使用简单的索引来获取两张图像的宽度。在这种情况下，我们不需要获取高度，因为它只是与宽度相同。接下来，我们计算`original`图像和`expected`图像之间的宽度差异，以确定应该裁剪多少`original`图像（`#(4)`）。在`#(5)`行，我们将`difference`除以二，因为我们想用这个结果数字作为填充，确保裁剪区域在所有方面都是对称的。最后，我们实际上使用`#(6)`行的代码来裁剪`original`图像。

* * *

一旦 `crop_image()` 函数完成，我们可以继续到 `UpSample()` 类，它封装了整个上采样阶段。您可以在下面的代码块 8 中看到，我在 `nn.ConvTranspose2d()` 层之后初始化了另一个 `DoubleConv()` 块。由于我们希望生成的图像在空间上是输入的两倍大，因此我们需要将 `kernel_size` 和 `stride` 都设置为 2，如第 `#(1)` 行所示。图 5 说明了如果您还不熟悉转置卷积层的工作原理，它的工作方式。

```py
# Codeblock 8
class UpSample(nn.Module):
    def __init__(self, in_channels, out_channels):
        super().__init__()

        self.conv_transpose = nn.ConvTranspose2d(in_channels=in_channels,
                                                 out_channels=out_channels, 
                                                 kernel_size=2, stride=2)    #(1)
        self.double_conv = DoubleConv(in_channels=in_channels,
                                      out_channels=out_channels)
```

![图 5. 2×2 输入图像和 2×2 卷积核以及步长为 2 的转置卷积操作示例（结果为 4×4 图像）[3]。](../Images/e135100593b5ee3c78eb443798d6222e.png)

图 5. 2×2 输入图像和 2×2 卷积核以及步长为 2 的转置卷积操作示例（结果为 4×4 图像）[3]。

在 `UpSampling()` 类的 `forward()` 函数中，我们可以从代码块 9 中看到它接受两个输入，其中 `x` 是主流程中的张量，而 `connection` 是直接来自编码器 (`#(1)`). 初始时，我们对张量 `x` (`#(2)`) 应用转置卷积。然后，我们将 `connection` 和 `x` 都放入 `crop_image()` 函数中，使得 `connection` 的空间维度将与 `x` 相同 (`#(3)`). 在裁剪完成后，两个张量沿着通道维度进行连接。为了实现这一点，我们需要使用 `torch.cat()` 并设置 `dim=1` (`#(4)`). 最后，我们在返回之前通过 `DoubleConv()` 块传递张量 (`#(5)`).

```py
# Codeblock 9
    def forward(self, x, connection):    #(1)
        print(f'x originalttt: {x.size()}')
        print(f'connection originaltt: {connection.size()}')

        x = self.conv_transpose(x)    #(2)
        print(f'x after conv transposett: {x.size()}')

        cropped_connection = crop_image(connection, x)    #(3)
        print(f'connection after croppedt: {x.size()}')

        x = torch.cat([x, cropped_connection], dim=1)    #(4)
        print(f'after concatenationtt: {x.size()}')

        x = self.double_conv(x)    #(5)
        print(f'after double convtt: {x.size()}')

        return x
```

现在我们通过运行以下代码块来检查我们的 `UpSample()` 类是否正常工作。对于这个例子，我将模拟第一个上采样阶段，其中来自瓶颈层的张量表示为 `x` (`#(2)`), 而来自最后一个下采样阶段的张量表示为 `connection` (`#(3)`). 在这里，我将 `UpSampling()` 阶段设置为接受 1024 通道的图像并返回 512 通道 (`#(1)`). 如果我们的实现是正确的，生成的图像应该具有 52 的宽度和高度。

```py
# Codeblock 10
up_sample = UpSample(1024, 512)    #(1)

x = torch.randn((1, 1024, 28, 28))    #(2)
connection = torch.randn((1, 512, 64, 64))    #(3)

x = up_sample(x, connection)
```

```py
# Codeblock 10 output
x original                      : torch.Size([1, 1024, 28, 28])    #(1)
connection original             : torch.Size([1, 512, 64, 64])     #(2)
x after conv transpose          : torch.Size([1, 512, 56, 56])     #(3)
connection after cropped        : torch.Size([1, 512, 56, 56])     #(4)
after concatenation             : torch.Size([1, 1024, 56, 56])    #(5)
after double conv               : torch.Size([1, 512, 52, 52])     #(6)
```

在上面的输出中，我们可以观察到，在张量 `x` 经过转置卷积处理后，其维度从 1×1024×28×28 (`#(1)`) 变为 1×512×56×56 (`#(3)`). 张量 `connection` 初始的维度为 1×512×64×64 (`#(2)`)，并且成功裁剪为 1×512×56×56 (`#(4)`). 在这一点上，由于 `x` 和 `connection` 都有 512 个通道，它们连接后的总通道数变为 1024 (`#(5)`). 最后，张量被转换为 1×512×52×52 (`#(6)`), 这符合我们的预期。

* * *

### 完整的 U-Net 架构

到目前为止，我们已经创建了 `DoubleConv()`、`DownSample()` 和 `UpSample()` 类。接下来，我们将使用它们全部来构建整个 U-Net 架构。请查看下面的代码块 11，看看我是如何做到这一点的。

```py
# Codeblock 11
class UNet(nn.Module):
    def __init__(self, in_channels=1, num_classes=2):    #(1)
        super().__init__()

        # Encoder    #(2)
        self.downsample_0 = DownSample(in_channels=in_channels, out_channels=64)
        self.downsample_1 = DownSample(in_channels=64, out_channels=128)
        self.downsample_2 = DownSample(in_channels=128, out_channels=256)
        self.downsample_3 = DownSample(in_channels=256, out_channels=512)

        # Bottleneck    #(3)
        self.bottleneck   = DoubleConv(in_channels=512, out_channels=1024)

        # Decoder    #(4)
        self.upsample_0   = UpSample(in_channels=1024, out_channels=512)
        self.upsample_1   = UpSample(in_channels=512, out_channels=256)
        self.upsample_2   = UpSample(in_channels=256, out_channels=128)
        self.upsample_3   = UpSample(in_channels=128, out_channels=64)

        # Output    #(5)
        self.output = nn.Conv2d(in_channels=64, out_channels=num_classes, kernel_size=1)
```

在标记为`#(1)`的行中，我将默认输入通道数设置为 1，将类别数设置为 2，与论文中解释的原始 U-Net 架构相匹配（参见图 1 以验证第一层和最后一层）。换句话说，这个模型默认接受灰度图像并输出二值分割。尽管如此，如果您想利用该模型进行更复杂的分割任务，您当然可以更改这个数字。

接下来，我们通过堆叠四个下采样阶段（`#(2)`）来创建编码器。在这里，您需要确保`DownSample()`阶段输入通道的数量与前一阶段的输出通道数量相同。这一原则也适用于解码器中的上采样阶段（`#(4)`）。然而，随着网络在编码器中的加深，通道数量通常会增加，但在解码器中，随着我们接近输出，通道数量会减少。

对于瓶颈部分，我们将使用`DoubleConv()`块，因为它本质上只是两个卷积层的堆叠（`#(3)`）。最后，我们使用标准`nn.Conv2d()`为输出层设置 1×1 的核大小，并将输出通道数设置为类别数（`#(5)`）。顺便说一下，如果您对图像分割模型不熟悉，类别的数量实际上对应于输出层的通道数，每个通道代表一个特定的区域。例如，如果您有天空、地面和物体的区域，您需要将输出通道数设置为 3：一个通道用于天空，一个用于地面，一个用于物体。这可以理解为将输出图像中的每个像素分类为这些类别之一。

现在所有 U-Net 组件都已初始化，我们可以在下面的`forward()`函数中定义网络的流程。

```py
# Codeblock 12
    def forward(self, x):
        print(f'originaltt: {x.size()}')

        convolved_0, maxpooled_0 = self.downsample_0(x)    #(1)
        print(f'maxpooled_0tt: {maxpooled_0.size()}')

        convolved_1, maxpooled_1 = self.downsample_1(maxpooled_0)    #(2)
        print(f'maxpooled_1tt: {maxpooled_1.size()}')

        convolved_2, maxpooled_2 = self.downsample_2(maxpooled_1)    #(3)
        print(f'maxpooled_2tt: {maxpooled_2.size()}')

        convolved_3, maxpooled_3 = self.downsample_3(maxpooled_2)    #(4)
        print(f'maxpooled_3tt: {maxpooled_3.size()}')

        x = self.bottleneck(maxpooled_3)
        print(f'after bottleneckt: {x.size()}')

        upsampled_0 = self.upsample_0(x, convolved_3)    #(5)
        print(f'upsampled_0tt: {upsampled_0.size()}')

        upsampled_1 = self.upsample_1(upsampled_0, convolved_2)    #(6)
        print(f'upsampled_1tt: {upsampled_1.size()}')

        upsampled_2 = self.upsample_2(upsampled_1, convolved_1)
        print(f'upsampled_2tt: {upsampled_2.size()}')

        upsampled_3 = self.upsample_3(upsampled_2, convolved_0)
        print(f'upsampled_3tt: {upsampled_3.size()}')

        x = self.output(upsampled_3)
        print(f'final outputtt: {x.size()}')

        return x
```

在代码中，我想强调几点。首先，记住下采样阶段返回两个输出：`convolved`和`maxpooled`（在`#(1)`到`#(4)`行）。在后续的上采样阶段中，我们将`x`与`convolved_3`（在`#(5)`行）配对，将`upsampled_0`与`convolved_2`（在`#(6)`行）配对，依此类推，直到剩余的阶段。这种配对是至关重要的，因为每个上采样阶段的输出是通过将前一阶段的特征图与相应的编码器特征图组合而产生的。

我们可以使用以下代码块来测试我们刚刚创建的`UNet()`类。您可以看到，流中的每个张量维度都与原始论文中写明的维度相匹配（参见图 1）。这实际上意味着我们已经正确实现了 U-Net 架构。

```py
# Codeblock 13
unet = UNet()
x = torch.randn((1, 1, 572, 572))
x = unet(x)
```

```py
# Codeblock 13 output
original                : torch.Size([1, 1, 572, 572])
convolved_0             : torch.Size([1, 64, 568, 568])
maxpooled_0             : torch.Size([1, 64, 284, 284])
convolved_1             : torch.Size([1, 128, 280, 280])
maxpooled_1             : torch.Size([1, 128, 140, 140])
convolved_2             : torch.Size([1, 256, 136, 136])
maxpooled_2             : torch.Size([1, 256, 68, 68])
convolved_3             : torch.Size([1, 512, 64, 64])
maxpooled_3             : torch.Size([1, 512, 32, 32])
after bottleneck        : torch.Size([1, 1024, 28, 28])
upsampled_0             : torch.Size([1, 512, 52, 52])
upsampled_1             : torch.Size([1, 256, 100, 100])
upsampled_2             : torch.Size([1, 128, 196, 196])
upsampled_3             : torch.Size([1, 64, 388, 388])
final output            : torch.Size([1, 2, 388, 388])
```

为了显示详细的架构，包括参数数量、模型大小等，我们可以使用我们之前导入的`summary()`函数。

```py
# Codeblock 14
summary(unet, input_size=(1,1,572,572))
```

```py
==========================================================================================
Layer (type:depth-idx)                   Output Shape              Param #
==========================================================================================
UNet                                     [1, 2, 388, 388]          --
├─DownSample: 1-1                        [1, 64, 568, 568]         --
│    └─DoubleConv: 2-1                   [1, 64, 568, 568]         --
│    │    └─Conv2d: 3-1                  [1, 64, 570, 570]         576
│    │    └─BatchNorm2d: 3-2             [1, 64, 570, 570]         128
│    │    └─ReLU: 3-3                    [1, 64, 570, 570]         --
│    │    └─Conv2d: 3-4                  [1, 64, 568, 568]         36,864
│    │    └─BatchNorm2d: 3-5             [1, 64, 568, 568]         128
│    │    └─ReLU: 3-6                    [1, 64, 568, 568]         --
│    └─MaxPool2d: 2-2                    [1, 64, 284, 284]         --
├─DownSample: 1-2                        [1, 128, 280, 280]        --
│    └─DoubleConv: 2-3                   [1, 128, 280, 280]        --
│    │    └─Conv2d: 3-7                  [1, 128, 282, 282]        73,728
│    │    └─BatchNorm2d: 3-8             [1, 128, 282, 282]        256
│    │    └─ReLU: 3-9                    [1, 128, 282, 282]        --
│    │    └─Conv2d: 3-10                 [1, 128, 280, 280]        147,456
│    │    └─BatchNorm2d: 3-11            [1, 128, 280, 280]        256
│    │    └─ReLU: 3-12                   [1, 128, 280, 280]        --
│    └─MaxPool2d: 2-4                    [1, 128, 140, 140]        --
├─DownSample: 1-3                        [1, 256, 136, 136]        --
│    └─DoubleConv: 2-5                   [1, 256, 136, 136]        --
│    │    └─Conv2d: 3-13                 [1, 256, 138, 138]        294,912
│    │    └─BatchNorm2d: 3-14            [1, 256, 138, 138]        512
│    │    └─ReLU: 3-15                   [1, 256, 138, 138]        --
│    │    └─Conv2d: 3-16                 [1, 256, 136, 136]        589,824
│    │    └─BatchNorm2d: 3-17            [1, 256, 136, 136]        512
│    │    └─ReLU: 3-18                   [1, 256, 136, 136]        --
│    └─MaxPool2d: 2-6                    [1, 256, 68, 68]          --
├─DownSample: 1-4                        [1, 512, 64, 64]          --
│    └─DoubleConv: 2-7                   [1, 512, 64, 64]          --
│    │    └─Conv2d: 3-19                 [1, 512, 66, 66]          1,179,648
│    │    └─BatchNorm2d: 3-20            [1, 512, 66, 66]          1,024
│    │    └─ReLU: 3-21                   [1, 512, 66, 66]          --
│    │    └─Conv2d: 3-22                 [1, 512, 64, 64]          2,359,296
│    │    └─BatchNorm2d: 3-23            [1, 512, 64, 64]          1,024
│    │    └─ReLU: 3-24                   [1, 512, 64, 64]          --
│    └─MaxPool2d: 2-8                    [1, 512, 32, 32]          --
├─DoubleConv: 1-5                        [1, 1024, 28, 28]         --
│    └─Conv2d: 2-9                       [1, 1024, 30, 30]         4,718,592
│    └─BatchNorm2d: 2-10                 [1, 1024, 30, 30]         2,048
│    └─ReLU: 2-11                        [1, 1024, 30, 30]         --
│    └─Conv2d: 2-12                      [1, 1024, 28, 28]         9,437,184
│    └─BatchNorm2d: 2-13                 [1, 1024, 28, 28]         2,048
│    └─ReLU: 2-14                        [1, 1024, 28, 28]         --
├─UpSample: 1-6                          [1, 512, 52, 52]          --
│    └─ConvTranspose2d: 2-15             [1, 512, 56, 56]          2,097,664
│    └─DoubleConv: 2-16                  [1, 512, 52, 52]          --
│    │    └─Conv2d: 3-25                 [1, 512, 54, 54]          4,718,592
│    │    └─BatchNorm2d: 3-26            [1, 512, 54, 54]          1,024
│    │    └─ReLU: 3-27                   [1, 512, 54, 54]          --
│    │    └─Conv2d: 3-28                 [1, 512, 52, 52]          2,359,296
│    │    └─BatchNorm2d: 3-29            [1, 512, 52, 52]          1,024
│    │    └─ReLU: 3-30                   [1, 512, 52, 52]          --
├─UpSample: 1-7                          [1, 256, 100, 100]        --
│    └─ConvTranspose2d: 2-17             [1, 256, 104, 104]        524,544
│    └─DoubleConv: 2-18                  [1, 256, 100, 100]        --
│    │    └─Conv2d: 3-31                 [1, 256, 102, 102]        1,179,648
│    │    └─BatchNorm2d: 3-32            [1, 256, 102, 102]        512
│    │    └─ReLU: 3-33                   [1, 256, 102, 102]        --
│    │    └─Conv2d: 3-34                 [1, 256, 100, 100]        589,824
│    │    └─BatchNorm2d: 3-35            [1, 256, 100, 100]        512
│    │    └─ReLU: 3-36                   [1, 256, 100, 100]        --
├─UpSample: 1-8                          [1, 128, 196, 196]        --
│    └─ConvTranspose2d: 2-19             [1, 128, 200, 200]        131,200
│    └─DoubleConv: 2-20                  [1, 128, 196, 196]        --
│    │    └─Conv2d: 3-37                 [1, 128, 198, 198]        294,912
│    │    └─BatchNorm2d: 3-38            [1, 128, 198, 198]        256
│    │    └─ReLU: 3-39                   [1, 128, 198, 198]        --
│    │    └─Conv2d: 3-40                 [1, 128, 196, 196]        147,456
│    │    └─BatchNorm2d: 3-41            [1, 128, 196, 196]        256
│    │    └─ReLU: 3-42                   [1, 128, 196, 196]        --
├─UpSample: 1-9                          [1, 64, 388, 388]         --
│    └─ConvTranspose2d: 2-21             [1, 64, 392, 392]         32,832
│    └─DoubleConv: 2-22                  [1, 64, 388, 388]         --
│    │    └─Conv2d: 3-43                 [1, 64, 390, 390]         73,728
│    │    └─BatchNorm2d: 3-44            [1, 64, 390, 390]         128
│    │    └─ReLU: 3-45                   [1, 64, 390, 390]         --
│    │    └─Conv2d: 3-46                 [1, 64, 388, 388]         36,864
│    │    └─BatchNorm2d: 3-47            [1, 64, 388, 388]         128
│    │    └─ReLU: 3-48                   [1, 64, 388, 388]         --
├─Conv2d: 1-10                           [1, 2, 388, 388]          130
==========================================================================================
Total params: 31,036,546
Trainable params: 31,036,546
Non-trainable params: 0
Total mult-adds (Units.GIGABYTES): 167.34
==========================================================================================
Input size (MB): 1.31
Forward/backward pass size (MB): 1992.61
Params size (MB): 124.15
Estimated Total Size (MB): 2118.07
==========================================================================================
```

* * *

这标志着我们对 U-Net 架构的探索结束。如果您发现任何错误，特别是关于实现方面的错误，请随时留言。我很乐意听到您的反馈。

为了您的参考，本文中使用的所有代码都可以在我的 GitHub 仓库中找到，[您可以通过这里找到它](https://github.com/MuhammadArdiPutra/medium_articles/blob/main/Paper%20Walkthrough%20-%20U-Net.ipynb)。

感谢您的阅读！

* * *

## 参考文献

[1] Olaf Ronneberger 等人。U-Net：用于生物医学图像分割的卷积网络。Arxiv。[`arxiv.org/pdf/1505.04597`](https://arxiv.org/pdf/1505.04597) [访问日期：2024 年 8 月 21 日]。

[2] 图像基于 [1] 由作者创建。

[3] 图像最初由作者创建。
