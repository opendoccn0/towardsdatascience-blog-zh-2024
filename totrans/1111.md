# 深度 CNN 背后的数学——AlexNet

> 原文：[`towardsdatascience.com/the-math-behind-deep-cnn-alexnet-738d858e5a2f`](https://towardsdatascience.com/the-math-behind-deep-cnn-alexnet-738d858e5a2f)

![由 DALL-E 生成的图像](img/dbe473cd3bc750eab29d3f56bffc2360.png)

由 DALL-E 生成的图像

卷积神经网络（CNN）是一种专门为处理结构化数组数据（如图像）而设计的深度神经网络。CNN 通过直接从图像的像素数据中识别模式来工作，消除了手动特征提取的需要。它们在理解图像中的空间层次结构方面特别强大，利用可学习的滤波器在数据块上处理数据，从而保留了像素之间的空间关系。

这些网络在涉及大量视觉数据的任务中非常有效，广泛应用于从图像和视频识别到实时物体检测的各种应用中，在人脸识别技术和自动驾驶汽车等进步中扮演着关键角色。

在本文中，我们将探讨 AlexNet，这是一种具有里程碑意义的 CNN 架构，对计算机视觉领域产生了重大影响。以其在各种视觉识别任务上的稳健性能而闻名，AlexNet 利用深度学习直接解释复杂图像。我们将分解其操作背后的数学原理和驱动它的编码框架。

* * *

**索引**

**· 1: 简介**

**· 2: AlexNet 架构概述** ∘ 2.1: 一般层结构 ∘ 2.2: 输出层和 Softmax 分类

**· 3: AlexNet 组件的深入分析** ∘ 3.1: ReLU 非线性 ∘ 3.2: 在多个 GPU 上训练 ∘ 3.3: 局部响应归一化 ∘ 3.4: 重叠池化 ∘ 3.5: 完全连接层和 Dropout ∘ 3.6: Dropout

**· 4: 训练过程和优化** ∘ 4.1: 随机梯度下降参数 ∘ 4.2: 初始化 ∘ 4.3: 调整学习率的策略

**· 5: 使用 Python 构建 AlexNet** ∘ 5.1: AlexNet 类 ∘ 5.2: 提前停止类 ∘ 5.3: 训练器类 ∘ 5.4: 数据预处理 ∘ 5.5: 模型训练和评估

**· 6: 结论**

**· 附加资源**

* * *

## 1: 简介

![由 DALL-E 生成的图像](img/5fb5b0564dc248e90636bb502a46302e.png)

由 DALL-E 生成的图像

AlexNet 是一个开创性的深度学习网络，在 2012 年赢得 ImageNet 大规模视觉识别挑战赛之后声名鹊起。由 Alex Krizhevsky、Ilya Sutskever 和 Geoffrey Hinton 开发，AlexNet 将顶级 5 的错误率从之前的最佳值 26.2%降低到 15.3%，为该领域设定了新的基准。这一成就突出了使用 ReLU 激活、GPU 加速和 dropout 正则化来管理复杂图像分类任务在大型数据集上的 CNN 的有效性。

模型由几个层组成，这些层已成为今天大多数深度学习 CNN 的标准。这些包括卷积层、最大池化、dropout、全连接层和一个 softmax 输出层。该模型的成功证明了通过创新的设计和训练方法，更深层次的网络架构的实用性。

在本文中，我们将分解支撑 AlexNet 的复杂设计和数学原理。我们还将回顾 AlexNet 的训练过程和优化技术，并使用 PyTorch 从头开始构建它。

## 2：AlexNet 架构概述

![AlexNet 架构 - 作者图片](img/27c2a10d3068e0cce5b267191c414779.png)

AlexNet 架构 - 作者图片

### 2.1：一般层结构

AlexNet 的架构巧妙地通过分层系统提取特征，其中每一层都基于前一层的输出以细化特征提取过程。以下是其层和功能的详细分解：

**输入图像** 模型处理调整大小为 227×227 像素的输入图像。每个图像有三个通道（红色、绿色和蓝色），反映了标准的 RGB 编码。

**层配置** 它由八个主要层组成，这些层学习权重，其中五个是卷积层，剩下的三个是全连接层。在这些层之间，为了提高学习效率和对抗过拟合，策略性地应用了激活函数、归一化、池化和 dropout。

**卷积层** 初始层使用 96 个大小为 11x11x3 的核（过滤器），以 4 像素的步长与输入图像进行卷积。这个大的步长大小显著减少了输出空间体积的大小，使得网络从第一层开始就具有计算效率。

第一层的输出在达到第二个卷积层之前进行归一化和最大池化，该层由 256 个大小为 5x5x48 的核组成。使用 48 个特征图每个对应于从前一层的单独过滤输出，这使得这一层能够有效地混合特征。

第三个卷积层没有跟随池化或归一化，这通常有助于保持从前一层继承的特征图丰富性。它包括 384 个大小为 3x3x256 的核，直接连接到第二层的输出，增强了网络捕捉复杂特征的能力。

第四个卷积层与第三个层的配置相似，但使用 384 个大小为 3x3x192 的核，增强了网络的深度而不改变层的空间维度。

最终的卷积层使用 256 个大小为 3x3x192 的核，之后是一个最大池化层，这有助于降低维度并提供对学习到的特征的旋转和位置不变性。

**全连接层**第一个全连接层是一个具有 4096 个神经元的密集层。它接受前一个卷积层的展平输出（转换为 1D 向量）并将其投影到高维空间，以学习特征的非线性组合。

第二个全连接层也有 4096 个神经元，并包括 dropout 正则化。Dropout 通过在训练过程中随机将一部分输入单元设置为零来帮助防止过拟合，这鼓励网络学习更鲁棒的特征，这些特征不依赖于任何小批次的神经元。

最终的全连接层包含 1000 个神经元，每个神经元对应 ImageNet 挑战中的一个类别。此层对于类别预测至关重要，并且通常使用 softmax 函数来推导分类概率。

### 2.2：输出层和 Softmax 分类

AlexNet 的最后一层是一个 softmax 回归层，通过将第三全连接层的 logits 应用 softmax 函数，输出 1000 个类别标签的分布。

Softmax 函数如下所示：

![Softmax 函数 - 图片由作者提供](img/2fd276368674a96c350d0d8543713499.png)

Softmax 函数 – 图片由作者提供

其中 *zi* 是来自最终全连接层的每个类别的 logits 或原始预测分数。

此层本质上通过比较每个类别的指数化分数与所有类别的指数化分数之和，将分数转换为概率，突出最可能的类别。

Softmax 层不仅输出这些概率，而且在训练期间形成交叉熵损失的基础，该损失衡量预测概率分布与实际分布（真实标签）之间的差异。

## 3：AlexNet 组件的深入分析

### 3.1：ReLU 非线性

矩形线性单元（ReLU）已成为深度神经网络的标准激活函数，尤其是像 AlexNet 这样的 CNN。它的简单性使得模型能够更快地训练并更有效地收敛，与使用 sigmoid 或 tanh 函数的网络相比。

ReLU 的数学表示简单明了：

![ReLU 函数 - 图片由作者提供](img/65559e73e4149e42e876ffec9aad79c7.png)

ReLU 函数 – 图片由作者提供

此函数在 x 为正时输出 x；否则，输出零。

![ReLU 图 - 图片由作者提供](img/d6168ed6290263715257b33454f36544.png)

ReLU 图 – 图片由作者提供

从图形上看，它看起来像一个线性增加的斜坡函数，对于所有正输入都是线性的，对于负输入是零。

**Sigmoid 相对于 Tanh 的优势**ReLU 相对于传统的激活函数（如 sigmoid）有多个优势：

![Sigmoid 函数 - 图片由作者提供](img/07aa65ad597c0271af04a0e1de210f7f.png)

Sigmoid 函数 – 图片由作者提供

和双曲正切：

![双曲正切函数 - 图片由作者提供](img/ce83172ed4a57dd44f3771b44fffdbb4.png)

双曲正切函数 – 图片由作者提供

ReLU 通过解决梯度消失问题，帮助神经网络**更快地收敛**。这个问题在 sigmoid 和 tanh 函数中发生，当输入变得很大（无论是正方向还是负方向）时，梯度变得非常小（接近零）。这个小的梯度会显著减慢训练速度，因为它在反向传播期间对权重的更新非常少。相比之下，ReLU 函数的梯度要么是 0（对于负输入），要么是 1（对于正输入），这简化并加快了梯度下降过程。

它**促进了激活的稀疏性**。由于它为其输入域的一半输出为零，它本质上产生稀疏的数据表示。稀疏表示似乎比密集表示（如 sigmoid 或 tanh 函数通常产生的）更有益，特别是在大规模图像识别任务中，数据固有的维度非常高，但信息部分相对较低。

此外，ReLU 涉及**更简单的数学运算**。对于任何输入值，这个激活函数只需要一个最大值操作，而 sigmoid 和 tanh 则涉及更复杂的指数函数，计算成本更高。ReLU 的这种简单性导致了更快的计算性能，尤其是在在大数据集上训练深度神经网络时特别有益。

由于 ReLU 函数的负部分被置零，它避免了 sigmoid 或 tanh 函数中看到的不按非线性方式变化的输出问题。这一特性允许网络更干净地模拟数据，并避免训练动态中的潜在陷阱。

### 3.2：在多个 GPU 上训练

![使用标准并行 C++进行多 GPU 编程 – Nvidia](img/a5019f88b66e2a27ff7fa8fd3309b86f.png)

[使用标准并行 C++进行多 GPU 编程 – Nvidia](https://developer.nvidia.com/blog/multi-gpu-programming-with-standard-parallel-c-part-1/)

AlexNet 是利用并行 GPU 训练的先驱卷积神经网络之一，它管理着其深度和计算密集型架构。该网络同时运行在两个 GPU 上，这是其设计中的一个核心部分，极大地提高了其性能和实用性。

**层间分布**AlexNet 的层分布在两个 GPU 之间。每个 GPU 处理卷积层中一半的神经元激活（核）。具体来说，第三层的核接收来自第二层所有核图的输入，而第四和第五层只接收来自同一 GPU 上的核图的输入。

**跨 GPU 通信**GPU 需要在特定层进行通信，以结合它们的输出进行进一步处理。这种跨 GPU 通信对于整合并行计算的结果至关重要。

**选择性连接**AlexNet 中并非每个层都跨越两个 GPU 进行连接。这种选择性连接减少了 GPU 之间传输的数据量，降低了通信开销，提高了计算效率。

这种将数据集和网络模型不仅分割在两个 GPU 上的策略，使得 AlexNet 能够处理比在单个 GPU 上运行时更多的参数和更大的输入大小。额外的处理能力使得 AlexNet 能够高效地处理其 6000 万个参数，以及在大规模图像分类任务中训练深度网络所需的广泛计算。

使用多个 GPU 进行更大批次的训练更为可行。更大的批次在训练期间提供更稳定的梯度估计，这对于高效训练深度网络至关重要。虽然这不是使用多个 GPU 的直接结果，但能够使用更大的批次和更快的迭代时间有助于对抗过拟合。网络在更短的时间内经历更多样化的数据集，这增强了其从训练数据泛化到未见数据的能力。

### 3.3：局部响应归一化

在 AlexNet 中，局部响应归一化（LRN）是一种在图像分类任务中发挥关键作用的归一化策略。这项技术应用于 ReLU 非线性激活函数的输出。

> LRN 旨在鼓励***侧抑制***，这是一种生物学过程，其中激活的神经元抑制同一层中相邻神经元的活性。这种机制遵循“胜者为王”的原则，其中表现出相对高活动的神经元抑制其周围的较不活跃神经元。这种动态允许相对于其局部邻域的最显著特征得到增强，同时抑制较不显著的特征。

LRN 层通过抑制当其局部相邻神经元表现出高活动时神经元的响应，通过一种类似侧抑制的方式为每个神经元计算一个归一化输出。

给定一个神经元在特征图*i*中位置(*x*, *y*)处的活动*ax*，*yi*，响应归一化活动*b*，*yi*由以下公式给出：​​

![局部响应归一化公式 - 图片由作者提供](img/8746ee4cf80a41cc220eebe96fe74bdd.png)

局部响应归一化公式 - 图片由作者提供

其中：

+   *ax*, *yi* 是通过在位置 (*x*, *y*) 应用核 *i* 并然后应用 ReLU 函数来计算的神经元的活性。

+   *N* 是该层的核总数。

+   求和遍历同一空间位置处的 *n* 个相邻核映射，*N* 是核的总数。

+   *k*, *α*, *β* 是预定的超参数，其值是预先确定的（在 AlexNet 中，通常 *n*=5, *k*=2, *α*=10e−4, *β*=0.75）。

+   *bx*, *yi* 是神经元的归一化响应。

局部响应归一化（LRN）旨在实现相邻神经元之间的一种局部抑制，这种抑制是受生物神经元中发现的侧抑制概念的启发。这种抑制在几个关键领域发挥着至关重要的作用：

**活动调节**LRN 通过惩罚缺乏周围支持的大激活来防止任何单个特征图压倒网络的响应。这种相邻激活的平方和求和确保没有单个特征不成比例地影响输出，增强了模型在各种输入上的泛化能力。

**对比归一化**通过强调相对于其邻居突出的模式，LRN 在视觉处理中类似于对比归一化。这个特性更有效地突出了图像中的关键局部特征，有助于视觉区分过程。

**误差率降低**在 AlexNet 中引入 LRN 有助于降低 ImageNet 分类任务中的 top-1 和 top-5 误差率。它管理神经元的较高活动水平，从而提高了网络的总体鲁棒性。

### 3.4: 重叠池化

重叠池化是卷积神经网络（CNNs）中用于减少输入数据空间维度的技术，简化计算并有助于控制过拟合。它通过允许池化窗口重叠来修改标准的非重叠（传统）最大池化。

**传统最大池化**在传统最大池化中，输入图像或特征图被划分为独立的、非重叠的区域，每个区域对应于池化滤波器的大小，通常是 2×2。对于这些区域中的每一个，都确定最大像素值并将其输出到下一层。这个过程通过从非重叠邻域中选择最突出的特征来减少数据维度。

例如，假设池化大小（z）为 2×2，步长（s）为 2 像素，滤波器在输入场中横向移动 2 像素，纵向移动 2 像素。步长 2 确保滤波器处理的区域之间没有重叠。

**AlexNet 中的重叠池化**AlexNet 中使用重叠池化，涉及将步长设置得小于池化大小。这种方法允许池化区域重叠，意味着相同的像素可能被包含在多个池化操作中。它增加了特征映射的密度，并通过层帮助保留更多信息。

例如，使用 3×3 的池化大小和 2 像素的步长。这种配置意味着，尽管池化滤波器更大（3×3），但它每次滑动到图像或特征图上时只移动 2 个像素。因此，相邻的池化区域共享一列或一行像素，这些像素被多次处理，从而增强了特征整合。

### 3.5：全连接层和 Dropout

在 AlexNet 的架构中，经过几个卷积和池化层的阶段后，网络中的高级推理是通过全连接层完成的。全连接层在从卷积层提取特征图到最终分类的过渡中起着至关重要的作用。

全连接（FC）层将前一层中的所有神经元（无论是另一个全连接层的输出，还是池化或卷积层的展平输出）连接到它包含的每个神经元。在 AlexNet 中，在卷积和池化层之后有三个全连接层。

AlexNet 中的前两个全连接层各有 4096 个神经元。这些层在将先前层识别的局部、过滤特征整合到全局、高级模式中起着关键作用，这些模式可以表示输入中的复杂依赖关系。最终的全连接层有效地充当分类器：对于每个类别标签有一个神经元（ImageNet 为 1000 个），它输出网络对输入图像类别的预测。

这些层中的每个神经元都应用 ReLU（修正线性单元）激活函数，除了输出层，它使用 softmax 函数将输出 logits（每个类别的原始预测分数）映射到类别的概率分布上。

最终池化或卷积层的输出通常在输入到全连接层之前进行展平。这个过程将 2D 特征图转换为 1D 特征向量，使它们适合通过传统的神经网络技术进行处理。然后，最终层的 softmax 函数根据通过网络学习到的特征组合，为每个类别标签分配概率，从而对输入图像进行分类。

### 3.6：Dropout

Dropout 是一种正则化技术，用于防止神经网络过拟合，在像 AlexNet 这样的大型网络中尤其有效。过拟合发生在模型学习到特定于训练数据的模式，但这些模式不能推广到新数据时。

在 AlexNet 中，Dropout 应用于前两个全连接层的输出。这些层中的每个神经元都有一个概率*p*（通常设置为 0.5，即 50%）被“丢弃”，这意味着它及其所有传入和传出连接将暂时从网络中移除。

如果你想要深入理解 Dropout 的数学和代码，我强烈建议你查看我之前文章的第 3.4 节：

> [**深度神经网络微调背后的数学**](https://towardsdatascience.com/the-math-behind-fine-tuning-deep-neural-networks-8138d548da69)

## 4: 训练过程与优化

### 4.1: 随机梯度下降参数

在 AlexNet 中，使用随机梯度下降（SGD）来优化训练过程中的网络。这种方法根据损失函数的误差梯度更新网络的权重，其中参数的有效调整，如批量大小、动量和权重衰减，对于模型的表现和收敛至关重要。在今天的文章中，我们将使用 Pytorch 实现的 SGD，我们将涵盖这种流行优化技术的概览。如果你对底层视图感兴趣，挖掘其数学原理，并从头开始构建优化器，请参阅这篇文章：

> [**随机梯度下降：数学和 Python 代码**](https://towardsdatascience.com/stochastic-gradient-descent-math-and-python-code-35b5e66d6f79)

现在我们来探讨 SGD 的主要组件以及在 AlexNet 中使用的设置：

**批量大小** 批量大小，即用于计算模型权重一次更新的损失函数梯度的训练示例数量，在 AlexNet 中设置为 128。这个大小在计算效率——因为更大的批量需要更多的内存和计算——和误差估计的准确性之间取得了平衡，而误差估计的准确性得益于更多示例的平均值。

选择 128 的批量大小有助于稳定梯度估计，使更新更加平滑和可靠。虽然更大的批量通过减少梯度计算中的噪声为每个更新提供更清晰的信号，但它们也需要更多的计算资源，并且有时可能从训练数据到新情况的一般化效果较差。

**动量** SGD 中的动量有助于加速正确方向的更新并平滑优化器的路径。它通过结合前一次更新向量的部分来修改更新规则。在 AlexNet 中，动量值为 0.9，这意味着前一次更新向量的 90%贡献于当前更新。这种高水平的动量加快了向损失函数最小值的收敛速度，这在处理小但一致的梯度时特别有用。

使用动量确保更新不仅朝着正确的方向移动，而且沿着损失函数拓扑中具有一致梯度的表面积累速度。这一方面对于有效地逃离任何潜在的低浅局部最小值或鞍点至关重要。

**权重衰减** 权重衰减作为一种正则化项，通过将权重值的一部分添加到损失函数中来惩罚大权重。AlexNet 将此参数设置为 0.0005，以防止权重变得过大，这可能导致网络参数众多时过拟合。

在像 AlexNet 这样的复杂模型中，权重衰减是必不可少的，因为这些模型由于其高容量而容易过拟合。通过惩罚权重的幅度，权重衰减确保模型不会过度依赖少数几个高权重的特征，从而促进更通用的模型。

AlexNet 权重的更新规则可以描述如下：

![AlexNet 更新公式 - 作者图片](img/4c67cfcfd2fc62d27bbe309b607e26a6.png)

AlexNet 更新公式 – 作者图片

这里：

+   *vt* 是前一步的动量增强更新向量。

+   *μ*（对于 AlexNet 为 0.9）是动量因子，增强先前更新的影响。

+   *ϵ* 是学习率，决定更新步长的大小。

+   ∇*L* 表示权重损失函数的梯度。

+   *λ*（对于 AlexNet 为 0.0005）是权重衰减因子，通过惩罚大权重来降低过拟合的风险。

+   *w* 表示权重本身。

这些设置有助于确保网络不仅学习效率高，而且在已见和未见数据上都能实现稳健的性能，优化训练的速度和准确性，同时保持良好的泛化能力。

### 4.2：初始化

正确初始化权重和偏置以及仔细调整学习率对于训练深度神经网络至关重要。这些因素影响网络收敛的速度以及其在训练和验证数据集上的整体性能。

**权重初始化**

![](img/8cef1a08743f80ba763fd74511736511.png)

在 AlexNet 中，卷积层的权重从零均值高斯分布初始化，标准差为 0.01。这种狭窄的标准差防止任何单个神经元最初就压倒输出，确保权重初始化的均匀尺度。

同样，全连接层中的权重从高斯分布初始化。特别关注该分布的方差，以保持层间输出方差的统一，这对于保持深层网络的稳定性至关重要。

为了更好地理解这个过程，让我们从零开始用 Python 构建 AlexNet 的初始化：

```py
import numpy as np

def initialize_weights(layer_shapes):
    weights = []
    for shape in layer_shapes:
        if len(shape) == 4:  # This is a conv layer: (out_channels, in_channels, filter_height, filter_width)
            std_dev = 0.01  # Standard deviation for conv layers
            fan_in = np.prod(shape[1:])  # product of in_channels, filter_height, filter_width
        elif len(shape) == 2:  # This is a fully connected layer: (out_features, in_features)
            # He initialization: std_dev = sqrt(2\. / fan_in)
            fan_in = shape[1]  # number of input features
            std_dev = np.sqrt(2\. / fan_in)  # Recommended to maintain variance for ReLU
        else:
            raise ValueError("Invalid layer shape: must be 4D (conv) or 2D (fc)")

        # Gaussian initialization
        weight = np.random.normal(loc=0, scale=std_dev, size=shape)
        weights.append(weight)

    return weights

# Example usage:
layer_shapes = [
    (96, 3, 11, 11),  # Conv1 Layer: 96 filters, 3 input channels, 11x11 filter size
    (256, 96, 5, 5),  # Conv2 Layer: 256 filters, 96 input channels, 5x5 filter size
    (384, 256, 3, 3), # Conv3 Layer: 384 filters, 256 input channels, 3x3 filter size
    (384, 384, 3, 3), # Conv4 Layer: 384 filters, 384 input channels, 3x3 filter size
    (256, 384, 3, 3), # Conv5 Layer: 256 filters, 384 input channels, 3x3 filter size
    (4096, 256*6*6),  # FC1 Layer: 4096 output features, (256*6*6) input features
    (4096, 4096),     # FC2 Layer: 4096 output features, 4096 input features
    (1000, 4096)      # FC3 (output) Layer: 1000 classes, 4096 input features
]

initialized_weights = initialize_weights(layer_shapes)
for idx, weight in enumerate(initialized_weights):
    print(f"Layer {idx+1} weights shape: {weight.shape} mean: {np.mean(weight):.5f} std dev: {np.std(weight):.5f}")
```

`initialize_weights`函数接受一个描述每层权重维度的元组列表。卷积层期望四个维度（过滤器数量、输入通道、过滤器高度、过滤器宽度），而全连接层期望两个维度（输出特征、输入特征）。

在卷积层中，标准差固定为`0.01`，与原始 AlexNet 配置一致，以防止任何单个神经元输出过载。

全连接层使用 He 初始化（对于使用 ReLU 激活的层是良好实践），其中标准差调整为`sqrt(2/fan_in)`以保持输出方差一致，促进深层网络中的稳定学习。

对于在`layer_shapes`中定义的每一层，权重都是从以零为中心的高斯（正态）分布中初始化的

**偏差初始化**某些卷积层中的偏差被设置为 1，尤其是在跟随 ReLU 激活的层中。这种初始化将神经元输出推入 ReLU 函数的正值范围，确保它们从训练开始就是活跃的。其他层中的偏差初始化为 0，以从中性输出开始。

类似于某些卷积层，全连接层中的偏差也被设置为 1。这种策略通过确保神经元最初处于激活的正相，有助于防止训练开始时的神经元死亡。

### 4.3: 调整学习率的策略

AlexNet 的初始学习率为 0.01。这个速率足够高，可以允许对权重进行显著的更新，从而在不会太高以至于风险学习过程发散的情况下，促进快速初始进展。

在训练过程中，学习率在预定的点以 10 的倍数减少。这种方法被称为“步进衰减”。在 AlexNet 中，这些调整通常发生在验证错误率不再显著下降时。在这些点上降低学习率有助于细化权重调整，促进更好的收敛。

从较高的学习率开始有助于模型更有效地克服潜在的局部最小值。随着网络开始稳定，降低学习率有助于它进入更广泛、更平坦的最小值，这对于对新数据的泛化通常更好。

随着训练的进行，降低学习率允许进行更精细的权重调整。这种逐步细化不仅有助于模型更好地拟合训练数据，还提高了它在验证数据上的性能，确保模型不仅仅是记住训练示例，而是真正从它们中学习泛化。

## 5: 在 Python 中构建 AlexNet

在本节中，我们详细介绍了使用 PyTorch 在 Python 中逐步重建 AlexNet 的过程，提供了对类架构、其初始设置、训练程序和评估技术的见解。

我建议您保持这个 Jupyter Notebook 打开并易于访问，因为它包含了我们今天将要涵盖的所有代码：

> [**models-from-scratch-python/Deep CNN – AlexNet/demo.ipynb at main ·…**](https://github.com/cristianleoo/models-from-scratch-python/blob/main/Deep%20CNN%20-%20AlexNet/demo.ipynb)

### 5.1: AlexNet 类

让我们从构建 AlexNet 主类开始：

```py
# PyTorch for creating and training the neural network
import torch
import torch.nn as nn
import torch.optim as optim
from torch.utils.data.dataset import random_split

# platform for getting the operating system
import platform

# torchvision for loading and transforming the dataset
import torchvision
import torchvision.transforms as transforms

# ReduceLROnPlateau for adjusting the learning rate
from torch.optim.lr_scheduler import ReduceLROnPlateau

# numpy for numerical operations
import numpy as np

# matplotlib for plotting
import matplotlib.pyplot as plt

class AlexNet(nn.Module):
    def __init__(self, num_classes=1000):
        super(AlexNet, self).__init__()
        self.features = nn.Sequential(
            nn.Conv2d(3, 64, kernel_size=11, stride=4, padding=2),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(kernel_size=3, stride=2),
            nn.Conv2d(64, 192, kernel_size=5, padding=2),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(kernel_size=3, stride=2),
            nn.Conv2d(192, 384, kernel_size=3, padding=1),
            nn.ReLU(inplace=True),
            nn.Conv2d(384, 256, kernel_size=3, padding=1),
            nn.ReLU(inplace=True),
            nn.Conv2d(256, 256, kernel_size=3, padding=1),
            nn.ReLU(inplace=True),
            nn.MaxPool2d(kernel_size=3, stride=2),
        )
        self.avgpool = nn.AdaptiveAvgPool2d((6, 6))
        self.classifier = nn.Sequential(
            nn.Dropout(),
            nn.Linear(256 * 6 * 6, 4096),
            nn.ReLU(inplace=True),
            nn.Dropout(),
            nn.Linear(4096, 4096),
            nn.ReLU(inplace=True),
            nn.Linear(4096, num_classes),
        )

    def forward(self, x):
        x = self.features(x)
        x = self.avgpool(x)
        x = torch.flatten(x, 1)
        x = self.classifier(x)
        return x
```

**初始化**`class AlexNet(nn.Module)`

```py
class AlexNet(nn.Module):
    def __init__(self, num_classes=1000):
        super(AlexNet, self).__init__()
```

`AlexNet`类继承自`nn.Module`，这是 PyTorch 中所有神经网络模块的基类。在 PyTorch 中创建任何新的网络架构都是通过子类化`nn.Module`来实现的。

初始化方法定义了当实例化 AlexNet 对象时应该如何构建。它可选地接受一个参数 `num_classes` 以允许输出类数的灵活性，默认为 1000，这在 ImageNet 任务中很典型。

**特征层**

```py
self.features = nn.Sequential(
        nn.Conv2d(3, 64, kernel_size=11, stride=4, padding=2),
        nn.ReLU(inplace=True),
        nn.MaxPool2d(kernel_size=3, stride=2),
        nn.Conv2d(64, 192, kernel_size=5, padding=2),
        nn.ReLU(inplace=True),
        nn.MaxPool2d(kernel_size=3, stride=2),
        nn.Conv2d(192, 384, kernel_size=3, padding=1),
        nn.ReLU(inplace=True),
        nn.Conv2d(384, 256, kernel_size=3, padding=1),
        nn.ReLU(inplace=True),
        nn.Conv2d(256, 256, kernel_size=3, padding=1),
        nn.ReLU(inplace=True),
        nn.MaxPool2d(kernel_size=3, stride=2),
    )
```

这里定义了 AlexNet 的卷积层。`nn.Sequential` 容器包装了一系列层，数据按照它们添加的顺序通过这些层。

```py
nn.Conv2d(3, 64, kernel_size=11, stride=4, padding=2)
```

第一层是一个 2D 卷积层 (`nn.Conv2d`)，具有 3 个输入通道（RGB 图像）和 64 个输出通道（特征图），核大小为 11×11，步长为 4，每侧填充 2。这一层处理输入图像并开始特征提取。

```py
nn.ReLU(inplace=True)
```

然后，我们传递 ReLU 激活函数，它引入了非线性，允许模型学习复杂模式。`inplace=True` 参数通过直接修改输入来帮助节省内存。

```py
nn.MaxPool2d(kernel_size=3, stride=2)
```

最大池化层减少了输入特征图的空间维度，使模型对输入图像中特征的位置更加鲁棒。它使用大小为 3×3 的窗口和步长为 2。

随后是额外的 `nn.Conv2d` 和 `nn.MaxPool2d` 层，这些层进一步精炼和压缩特征表示。每个卷积层通常通过池化增加特征图的数量同时减少其维度，这种模式有助于从空间输入抽象到包含更多语义信息的特征。

**自适应池化和分类器**

```py
self.avgpool = nn.AdaptiveAvgPool2d((6, 6))
```

`self.avgpool` 自适应池化特征图到固定大小 6×6，这对于匹配全连接层的输入大小要求是必要的，允许网络处理各种输入维度。

```py
self.classifier = nn.Sequential(
        nn.Dropout(),
        nn.Linear(256 * 6 * 6, 4096),
        nn.ReLU(inplace=True),
        nn.Dropout(),
        nn.Linear(4096, 4096),
        nn.ReLU(inplace=True),
        nn.Linear(4096, num_classes),
    )
```

在这里，我们定义了另一个名为 `classifier` 的顺序容器，它包含网络的完全连接层。这些层负责根据卷积层提取的抽象特征进行最终分类。

`nn.Dropout()` 以 0.5 的概率随机将输入张量的一些元素置零，每个前向调用都会这样做，这有助于防止过拟合。

`nn.Linear(256 * 6 * 6, 4096)` 将自适应池化层的展平特征图重塑为大小为 4096 的向量。它通过学习权重将每个输入连接到每个输出。

最后，`nn.ReLU` 和 `nn.Dropout` 调用进一步精炼学习路径，分别提供非线性激活点和正则化。最终的 `nn.Linear` 层将维度从 4096 减少到 `num_classes`，输出每个类别的原始分数。

**正向方法**

```py
def forward(self, x):
        x = self.features(x)
        x = self.avgpool(x)
        x = torch.flatten(x, 1)
        x = self.classifier(x)
        return x
```

`forward` 方法决定了网络的正向传递的执行：

+   `x = self.features(x)` 通过卷积层处理输入以进行初始特征提取。

+   `x = self.avgpool(x)` 对特征应用自适应池化以标准化其大小。

+   `x = torch.flatten(x, 1)`将输出展平为向量，为分类做准备。

+   `x = self.classifier(x)`将展平的向量通过分类器运行以生成每个类的预测。

### 5.2: 早期停止类

在机器学习模型的训练过程中使用`EarlyStopping`类来停止训练过程，当验证损失不再改善时。这种方法对于防止过拟合和通过在最佳时间停止训练来节省计算资源至关重要。

```py
class EarlyStopping:
    """
    Early stopping to stop the training when the loss does not improve after

    Args:
    -----
        patience (int): Number of epochs to wait before stopping the training.
        verbose (bool): If True, prints a message for each epoch where the loss
                        does not improve.
        delta (float): Minimum change in the monitored quantity to qualify as an improvement.
    """
    def __init__(self, patience=7, verbose=False, delta=0):
        self.patience = patience
        self.verbose = verbose
        self.counter = 0
        self.best_score = None
        self.early_stop = False
        self.delta = delta

    def __call__(self, val_loss):
        """
        Args:
        -----
            val_loss (float): The validation loss to check if the model performance improved.

        Returns:
        --------
            bool: True if the loss did not improve, False if it improved.
        """
        score = -val_loss

        if self.best_score is None:
            self.best_score = score
        elif score < self.best_score + self.delta:
            self.counter += 1
            if self.counter >= self.patience:
                self.early_stop = True
        else:
            self.best_score = score
            self.counter = 0
```

**初始化**

```py
def __init__(self, patience=7, verbose=False, delta=0):
        self.patience = patience
        self.verbose = verbose
        self.counter = 0
        self.best_score = None
        self.early_stop = False
        self.delta = delta
```

`EarlyStopping`类通过几个参数初始化，这些参数配置了其操作：

`patience`确定在停止训练之前等待验证损失改进的 epoch 数。默认设置为 7，允许模型在损失景观中的潜在平台期有所余地。

`verbose`控制类的输出；如果设置为 True，它将在损失没有改善的每个 epoch 打印一条消息，在训练期间提供清晰的反馈。

`delta`设置构成损失改进的阈值，有助于微调早期停止机制的敏感性。

**可调用方法**

```py
def __call__(self, val_loss):
    score = -val_loss

    if self.best_score is None:
        self.best_score = score
    elif score < self.best_score + self.delta:
        self.counter += 1
        if self.counter >= self.patience:
            self.early_stop = True
    else:
        self.best_score = score
        self.counter = 0
```

`__call__`方法允许`EarlyStopping`实例用作函数，这简化了其集成到训练循环中。它根据当前 epoch 的验证损失评估模型性能是否有所改进。

方法首先将验证损失转换为应最大化的分数；这是通过取反损失（`score = -val_loss`）来完成的，因为较低的损失更好。如果是第一次评估（`self.best_score is None`），则方法将当前分数设置为初始`best_score`。

如果当前分数小于`self.best_score`加上一个小的`delta`，表明没有显著改进，则`counter`递增。这个计数器跟踪过去没有改进的 epoch 数。如果`counter`达到`patience`阈值，则触发`early_stop`标志，表示应该停止训练。

相反，如果当前分数显示有所改进，该方法将使用新的分数更新`self.best_score`并将`counter`重置为零，反映未来改进的新基线。

此机制确保训练过程仅在经过指定数量的 epoch 且没有实质性改进后才会停止，从而优化训练阶段并防止过早停止，这可能导致模型欠拟合。通过调整`patience`和`delta`，用户可以校准早期停止对训练性能变化的敏感度，使他们能够根据特定场景和数据集进行定制。这种定制对于在可用的计算资源和时间内实现最佳模型至关重要。

### 5.3: 训练器类

训练器类包含了整个训练工作流程，包括遍历时代、管理训练循环、处理反向传播以及实现早期停止协议以优化训练效率和效果。

```py
class Trainer:
    """
    Trainer class to train the model.

    Args:
    -----
        model (nn.Module): Neural network model.
        criterion (torch.nn.modules.loss): Loss function.
        optimizer (torch.optim): Optimizer.
        device (torch.device): Device to run the model on.
        patience (int): Number of epochs to wait before stopping the training.
    """
    def __init__(self, model, criterion, optimizer, device, patience=7):
        self.model = model
        self.criterion = criterion
        self.optimizer = optimizer
        self.device = device
        self.early_stopping = EarlyStopping(patience=patience)
        self.scheduler = ReduceLROnPlateau(self.optimizer, 'min', patience=3, verbose=True, factor=0.5, min_lr=1e-6)
        self.train_losses = []
        self.val_losses = []
        self.gradient_norms = []

    def train(self, train_loader, val_loader, epochs):
        """
        Train the model.

        Args:
        -----
            train_loader (torch.utils.data.DataLoader): DataLoader for training dataset.
            val_loader (torch.utils.data.DataLoader): DataLoader for validation dataset.
            epochs (int): Number of epochs to train the model.
        """
        for epoch in range(epochs):
            self.model.train()
            for images, labels in train_loader:
                images, labels = images.to(self.device), labels.to(self.device)

                self.optimizer.zero_grad()
                outputs = self.model(images)
                loss = self.criterion(outputs, labels)
                loss.backward()
                self.optimizer.step()

            self.train_losses.append(loss.item())

            val_loss = self.evaluate(val_loader)
            self.val_losses.append(val_loss)
            self.scheduler.step(val_loss)
            self.early_stopping(val_loss)

            # Log the training and validation loss
            print(f'Epoch {epoch+1}, Training Loss: {loss.item():.4f}, Validation Loss: {val_loss:.4f}')

            if self.early_stopping.early_stop:
                print("Early stopping")
                break

    def evaluate(self, test_loader):
        """
        Evaluate the model on the test dataset.

        Args:
        -----
            test_loader (torch.utils.data.DataLoader): DataLoader for test dataset.

        Returns:
        --------
            float: Average loss on the test dataset.
        """
        self.model.eval()
        total_loss = 0
        with torch.no_grad():
            for images, labels in test_loader:
                images, labels = images.to(self.device), labels.to(self.device)

                outputs = self.model(images)
                loss = self.criterion(outputs, labels)
                total_loss += loss.item()

        return total_loss / len(test_loader)

    def accuracy(self, test_loader):
        """
        Calculate the accuracy of the model on the test dataset.

        Args:
        -----
            test_loader (torch.utils.data.DataLoader): DataLoader for test dataset.

        Returns:
        --------
            float: Accuracy of the model on the test dataset.
        """
        self.model.eval()
        correct = 0
        total = 0
        with torch.no_grad():
            for images, labels in test_loader:
                images, labels = images.to(self.device), labels.to(self.device)

                outputs = self.model(images)
                _, predicted = torch.max(outputs.data, 1)
                total += labels.size(0)
                correct += (predicted == labels).sum().item()

        return correct / total

    def plot_losses(self, window_size=100):
        # Compute moving averages
        train_losses_smooth = self.moving_average(self.train_losses, window_size)
        val_losses_smooth = self.moving_average(self.val_losses, window_size)

        # Plot
        plt.plot(train_losses_smooth, label='Train Loss')
        plt.plot(val_losses_smooth, label='Validation Loss')
        plt.legend()
        plt.grid()
        plt.title('Losses')

    def moving_average(self, data, window_size):
        return np.convolve(data, np.ones(window_size)/window_size, mode='valid')
```

**初始化**

```py
def __init__(self, model, criterion, optimizer, device, patience=7):
    self.model = model
    self.criterion = criterion
    self.optimizer = optimizer
    self.device = device
    self.early_stopping = EarlyStopping(patience=patience)
    self.scheduler = ReduceLROnPlateau(self.optimizer, 'min', patience=3, verbose=True, factor=0.5, min_lr=1e-6)
    self.train_losses = []
    self.val_losses = []
    self.gradient_norms = []
```

训练器类通过初始化神经网络模型、损失函数、优化器以及模型将运行的设备（CPU 或 GPU）来初始化。这种设置确保所有模型计算都导向适当的硬件。

它还配置了早期停止和学习率降低策略：

+   **早期停止**：监控验证损失，如果在给定数量的时代内没有改进，则停止训练（`patience`）。

+   **ReduceLROnPlateau**：当验证损失停止改进时降低学习率，这有助于通过在权重空间中采取更小的步长来微调模型。

在这里，`train_losses`和`val_losses`分别收集训练和验证阶段的每个时代的损失，以便进行性能跟踪和后续分析。`gradient_norms`可用于存储梯度的范数，这对于调试和确保梯度既不会消失也不会爆炸是有用的。

**训练方法**

```py
def train(self, train_loader, val_loader, epochs):
    for epoch in range(epochs):
        self.model.train()
        for images, labels in train_loader:
            images, labels = images.to(self.device), labels.to(self.device)

            self.optimizer.zero_grad()
            outputs = self.model(images)
            loss = self.criterion(outputs, labels)
            loss.backward()
            self.optimizer.step()

        self.train_losses.append(loss.item())

        val_loss = self.evaluate(val_loader)
        self.val_losses.append(val_loss)
        self.scheduler.step(val_loss)
        self.early_stopping(val_loss)

        # Log the training and validation loss
        print(f'Epoch {epoch+1}, Training Loss: {loss.item():.4f}, Validation Loss: {val_loss:.4f}')

        if self.early_stopping.early_stop:
            print("Early stopping")
            break
```

`train`方法协调在指定数量的时代内进行模型训练。它处理数据批次，执行反向传播以更新模型权重，并在每个时代的末尾使用验证集评估模型性能。

在每个时代之后，它记录训练和验证损失，并在必要时更新学习率。如果触发早期停止条件，循环可能会提前中断，这是在评估验证损失后检查的。

**评估和精度方法**

```py
def evaluate(self, test_loader):
    self.model.eval()
    total_loss = 0
    with torch.no_grad():
        for images, labels in test_loader:
            images, labels = images.to(self.device), labels.to(self.device)

            outputs = self.model(images)
            loss = self.criterion(outputs, labels)
            total_loss += loss.item()

    return total_loss / len(test_loader)

def accuracy(self, test_loader):
    self.model.eval()
    correct = 0
    total = 0
    with torch.no_grad():
        for images, labels in test_loader:
            images, labels = images.to(self.device), labels.to(self.device)

            outputs = self.model(images)
            _, predicted = torch.max(outputs.data, 1)
            total += labels.size(0)
            correct += (predicted == labels).sum().item()

    return correct / total
```

`evaluate`方法评估模型在给定数据集（通常是验证或测试集）上的性能，并返回平均损失。此方法将模型设置为评估模式，遍历数据集，计算每个批次的损失，并计算所有批次的平均损失。

`accuracy`通过比较预测标签与实际标签来计算模型在给定数据集上的准确率。此方法以评估模式处理数据集，使用模型的预测来计算正确预测的数量，并返回准确率百分比。

**可视化实用方法**

```py
def plot_losses(self, window_size=100):
        # Compute moving averages
        train_losses_smooth = self.moving_average(self.train_losses, window_size)
        val_losses_smooth = self.moving_average(self.val_losses, window_size)

        # Plot
        plt.plot(train_losses_smooth, label='Train Loss')
        plt.plot(val_losses_smooth, label='Validation Loss')
        plt.legend()
        plt.grid()
        plt.title('Losses')

    def moving_average(self, data, window_size):
        return np.convolve(data, np.ones(window_size)/window_size, mode='valid')
```

此方法可视化训练和验证损失，在指定的时代窗口内平滑处理以更清晰地突出趋势，例如损失随时间减少或模型开始过拟合的潜在点。

### 5.4：数据预处理

为了有效地训练 AlexNet 模型，适当的数据预处理是必要的，以符合模型的输入要求，特别是 AlexNet 最初设计时所采用的维度和归一化标准。

**转换**

```py
transform = transforms.Compose([
    transforms.Resize((224, 224)),  # Resize the images to 224x224 for AlexNet compatibility
    transforms.ToTensor(),  # Convert images to PyTorch tensors
    transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))  # Normalize the tensors
])
```

`transforms.Resize((224, 224))` 调整图像大小至 224×224 像素，以匹配 AlexNet 模型所需的输入大小，确保所有输入图像尺寸相同。

`transforms.ToTensor()` 将图像从 PIL 格式或 NumPy 数组转换为 PyTorch 张量，这是必要的一步，因为 PyTorch 模型期望输入为张量格式。

`transforms.Normalize((0.5, 0.5, 0.5), (0.5, 0.5, 0.5))` 对图像张量进行归一化；这种特定的归一化将所有三个通道（RGB）的均值和标准差调整为 0.5，有效地将像素值缩放到 [-1, 1] 的范围。这一步至关重要，因为它标准化了输入，有助于模型的学习过程。

**加载数据集**

```py
trainset = torchvision.datasets.CIFAR10(root='./data', train=True,
                                        download=True, transform=transform)

testset = torchvision.datasets.CIFAR10(root='./data', train=False,
                                       download=True, transform=transform)

classes = ('plane', 'car', 'bird', 'cat', 'deer', 'dog', 'frog', 'horse', 'ship', 'truck')
```

在这里，我们加载 CIFAR-10 数据集用于训练和测试。你可能想知道为什么我们没有选择 ImageNet 数据集，因为 ImageNet 数据集因其广泛用于训练参加 ImageNet 挑战的模型而闻名。原因是实际操作：ImageNet 需要大量的计算资源和较长的训练时间，我不建议在标准笔记本电脑上尝试。相反，我们选择了 CIFAR-10 数据集，该数据集包含 60,000 张 32×32 的彩色图像，分布在 10 个不同的类别中，每个类别有 6,000 张图像。

*免责声明：[CIFAR-10 数据集](https://www.cs.toronto.edu/~kriz/cifar.html)是开源的，可在 MIT 许可证下使用。此许可证允许广泛的使用自由度，包括商业应用。*

**分割和数据加载器**

```py
train_split = 0.8
train_size = int(train_split * len(trainset))
val_size = len(trainset) - train_size
train_dataset, val_dataset = random_split(trainset, [train_size, val_size])

train_loader = torch.utils.data.DataLoader(train_dataset, batch_size=64, shuffle=True)
val_loader = torch.utils.data.DataLoader(val_dataset, batch_size=64, shuffle=False)
test_loader = torch.utils.data.DataLoader(testset, batch_size=64, shuffle=False)
```

训练数据被分为 80% 用于训练和 20% 用于验证。这种做法在调整模型以适应未见数据时很常见，有助于提高模型泛化能力。

为训练、验证和测试数据集创建了 `DataLoader` 对象，批大小为 64。训练数据启用随机排序以确保随机性，这有助于模型通过减少从数据顺序中学习虚假模式的机会而更有效地学习。

**数据可视化**

```py
dataiter = iter(train_loader)
images, labels = next(dataiter)

def imshow(img):
    img = img / 2 + 0.5  # unnormalize
    npimg = img.numpy()
    plt.imshow(np.transpose(npimg, (1, 2, 0)))
    plt.show()

imshow(torchvision.utils.make_grid(images[:5]))
print(' '.join('%5s' % classes[labels[j]] for j in range(5)))
```

首先，我们需要对图像进行反归一化（`img = img / 2 + 0.5`）。在这里，`imshow` 将其从张量转换为 NumPy 数组，并改变维度的顺序以适应 `matplotlib.pyplot.imshow()` 的期望。

然后，我们显示数据集中的前 5 张图像：

![CIFAR-10 数据集中的前 5 张图像 - 图像由作者提供](img/3b2553bb3a8857d6021362da327ed3f1.png)

CIFAR-10 数据集中的前 5 张图像 – 图像由作者提供

### 5.5：模型训练和评估

最后，我们为 AlexNet 模型设置训练环境，执行训练过程，并使用 PyTorch 在测试数据集上评估模型的性能。

但首先，我们需要确保使用最佳的计算资源（CPU 或 GPU），以最大化性能效率。

```py
# Check the system's operating system
if platform.system() == 'Darwin':  # Darwin stands for macOS
    try:
        device = torch.device('cuda')
        _ = torch.zeros(1).to(device)  # This will raise an error if CUDA is not available
    except:
        device = torch.device('mps' if torch.backends.mps.is_built() else 'cpu')
else:
    device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
```

在这里，我们识别系统是否为 macOS（‘Darwin’），并尝试为使用配置 CUDA。如果 CUDA 不可用，这在没有 NVIDIA GPU 的 macOS 上很常见，它将选择可用的 MPS（Apple 的 Metal Performance Shaders），否则使用 CPU。

在除 macOS 以外的操作系统上，它直接尝试使用 CUDA，如果 CUDA 不可用，则默认使用 CPU。

**模型、损失函数和优化器初始化**接下来，我们初始化 AlexNet 模型，指定计算设备，并设置损失函数和优化器：

```py
model = AlexNet(num_classes=10).to(device)
criterion = nn.CrossEntropyLoss()
optimizer = optim.SGD(model.parameters(), lr=0.01, momentum=0.9)
```

创建了一个具有 10 个类别的`AlexNet`实例，并立即将其转移到确定的设备（GPU 或 CPU）。这确保了模型的所有计算都在指定的设备上执行。

在训练中使用了 CrossEntropyLoss 函数，这对于多类分类问题来说是典型的。

SGD（随机梯度下降）优化器使用模型的参数、学习率为 0.01 和动量为 0.9 初始化。这些是许多基于视觉任务的起始标准值。

**训练模型**模型在指定数量的 epoch 上进行训练，以批处理方式处理数据，计算损失，执行反向传播，并根据验证损失应用早期停止：

```py
trainer = Trainer(model, criterion, optimizer, device, patience=7)
trainer.train(train_loader, val_loader, epochs=50)
```

`train`方法使用训练和验证数据加载器对模型进行 50 个 epoch 的训练。该方法仔细处理数据加载器中的批次，计算损失，执行反向传播以更新权重，并定期使用验证数据集评估模型，如果没有观察到验证损失的改进，则实现早期停止。

**模型评估**在训练后，使用以下方法在测试集上评估模型的性能：

```py
test_loss = trainer.evaluate(test_loader)
print(f'Test Loss: {test_loss:.4f}')

accuracy = trainer.accuracy(test_loader)
print(f'Test Accuracy: {accuracy:.2%}')
```

最后，训练和验证损失被可视化以监控模型的学习进度：

```py
trainer.plot_losses(window_size=3)
```

这行代码调用了`plot_losses`方法来可视化训练和验证损失。损失值在一个窗口（本例中为 3 个数据点）内进行了平滑处理，以更好地可视化趋势而不会受到噪声的影响。运行此代码后，您应该期望以下损失：

![训练与验证损失图 - 作者图片](img/7d1b04cf7ccec6cc500c5a9a06f340e9.png)

训练与验证损失图 – 作者图片

如上图所示，模型训练在第 21 个 epoch 后停止，因为我们设置了耐心参数为 7，且在第 14 个 epoch 后验证损失没有改进。请注意，这个设置是为了教育目的，所以目标不是超越 AlexNet。

鼓励您通过增加 epoch 数量或耐心度来调整设置，以查看验证损失是否可能进一步下降。此外，您还可以应用一些更改和更新来提升 AlexNet 的性能。尽管由于我们的 30 分钟限制，我们不会在这篇文章中涵盖这些调整，但您可以探索各种高级技术，这些技术可以优化模型性能。

对于那些对进一步实验感兴趣的人来说，尝试调整学习率、微调网络架构或使用更高级的正则化方法。你可以在本文中探索更多优化和微调技术：

> [**深度神经网络微调背后的数学**](https://towardsdatascience.com/the-math-behind-fine-tuning-deep-neural-networks-8138d548da69)

## 6: 结论

AlexNet 在神经网络设计和训练技术的演变中起到了关键作用，在深度学习领域树立了一个重要的里程碑。它创新性地使用了 ReLU 激活函数、重叠池化和 GPU 加速训练，显著提高了神经网络的效率和效果，为模型架构设定了新的标准。

AlexNet 引入的 dropout 和数据增强策略解决了过拟合问题，并提高了神经网络的泛化能力，使它们在各种任务中更加鲁棒和灵活。这些技术已成为现代深度学习框架的基础，影响了后续的一系列创新。

## 补充资源

Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2012). *ImageNet 分类中的深度卷积神经网络*。神经信息处理系统进展。[`www.image-net.org/challenges/LSVRC/2012/supervision.pdf`](http://www.image-net.org/challenges/LSVRC/2012/supervision.pdf)

LeCun, Y., Bengio, Y., & Hinton, G. (2015). 深度学习。*自然*，521(7553)，436–444。[`doi.org/10.1038/nature14539`](https://doi.org/10.1038/nature14539)

Cristian Leo (2024). 卷积神经网络背后的数学，[`medium.com/towards-data-science/the-math-behind-convolutional-neural-networks-6aed775df076`](https://medium.com/towards-data-science/the-math-behind-convolutional-neural-networks-6aed775df076)

* * *

你已经看到了文章的结尾。恭喜！希望你喜欢这篇文章，如果喜欢，请点赞并关注我，因为我将定期发布类似的文章。我的目标是从头开始重建所有最流行的算法，并使机器学习对每个人来说都触手可及。
