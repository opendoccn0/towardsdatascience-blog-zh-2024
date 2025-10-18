# 从零开始构建卷积神经网络（CNNs）

> 原文：[`towardsdatascience.com/building-a-convolutional-neural-network-cnns-from-scratch-3cfa453f9594`](https://towardsdatascience.com/building-a-convolutional-neural-network-cnns-from-scratch-3cfa453f9594)

机器学习之所以如此有趣的一个原因是它允许我们将计算逻辑应用于以前无法触及的领域。虽然计算机在处理数组和整数方面非常有效，但它们在处理涌现属性方面传统上不太擅长。例如，你不能只看屏幕上的一个像素就知道图像是一只狗。你必须综合大量的数据点。

在过去十年中，计算机科学家通过创建计算机视觉模型——特别是卷积神经网络（CNNs）——来弥合这一差距。今天，我将展示如何将它们应用于图像分类。

实际世界数据的分类对于将机器学习技术集成到更典型的软件系统中非常有用。如果你从事电子商务，你可能使用这些信息来自动分类新产品。如果你从事医学，你可能使用这些信息来判断 X 射线或 MRI 是否与需要手术的先前图像相似。最后，如果你在驾驶车辆并希望安全驾驶，图像分类是目标检测和碰撞避免的关键部分。

让我们深入探讨！

* * *

## 卷积神经网络的部分

### 卷积

让我们先解释一下什么是卷积。在数学中，卷积是将两个集合应用一个操作并创建第三个集合的方法。我们之所以在图像模型中使用这种方法，是因为我们的数据非常适合这个公式。例如，最初的卷积将一个集合作为我们的输入图像，第二个集合作为我们训练模型所拥有的权重，第三个集合作为下一层的输出。

![卷积的 Gif 图（前两个集合在此可视化）— WikiMedia Foundation](img/69706814997b794c3e570552829f873a.png)

卷积的 Gif 图（前两个集合在此可视化）— [WikiMedia Foundation](https://commons.wikimedia.org/wiki/File:Convolution_arithmetic_-_Padding_strides.gif)

卷积通常改变深度维度（通道）上的输入，而在应用适当的填充时，空间维度（x,y）保持不变。为了更好地理解这一点，让我们探索一个尺寸为`(width_x, width_y, 3)`的图像示例。Width_x 是我们图像的宽度，width_y 是我们的高度，3 代表我们的每个颜色通道：1 代表红色，1 代表绿色，1 代表蓝色（RGB 格式）。

现在我们对这些颜色通道执行一个深度为 64 的卷积，我们将创建一个 64 的输出。这导致输出维度现在从`(width_x, width_y, 3)`变为`(width_x, width_y, 64)`。如果深度通道大于或小于输入，这将是有效的。

### 非线性

虽然大量数据是好的，但并非所有数据都是平等的。因此，我们不希望我们的模型对处理的所有数据都给予同等关注。在神经网络中，当数据应该通过时，神经元才会激活。类似于 Transformer 架构，CNN 使用非线性激活函数来确定哪些神经元应该激活。这些函数通常是相同的，例如 GeLU 和 ReLU。

![作者提供的图像 – ReLU 示例](img/4fe2f285eb635ab7eb0fa1434bb1ba63.png)

作者提供的图像 – ReLU 示例

### 池化

池化通常不在 Transformer 架构中看到，尽管它在 CNN 中至关重要。除了使用非线性来确定哪些神经元激活外，我们还使用池化层来减少传递的信息量。这里的平衡是在减少数据维度的同时，不丢失关于关键特征的信息。

![作者提供的图像 – 最大池化示例](img/b82d3b9e28ce0480b43da791aa815594.png)

作者提供的图像 – 最大池化示例

### 批标准化

这个函数是一种“稳定”我们学习的方式。基本思想是假设神经元激活将主要遵循正态分布，因此我们可以使用高斯方法使激活分布拟合到正态曲线。通过拟合这个曲线，你减少了某一块数据被赋予巨大激活的可能性，从而最终导致整个模型走向错误的方向。

[了解更多关于批标准化的信息，请参阅这篇优秀的博客。](https://medium.com/analytics-vidhya/understanding-the-math-behind-batch-normalization-algorithm-part-1-ad5948631ab7)

## 主要开源图像模型

现在我们有了词汇表，让我们来考察一些主要的图像模型，看看这些概念是如何结合在一起的。

### VGG

![作者提供的图像 – VGG-16 架构，其中红色代表最大池化层，蓝色代表线性层](img/cd292757b2077c7139dc27457267adaf.png)

作者提供的图像 – VGG-16 架构，其中红色代表最大池化层，蓝色代表线性层

视觉几何组 (VGG) 是最早实现高精度准确率的主要图像数据集（ImageNet）的模型之一。VGG 比今天许多其他架构都要简单 – 主要关注空间层次（想象图像中的位置）而不是基于时间或频率的方法。在上图中，我们可以看到有多个卷积层，其空间维度通过池化层（以红色显示）减小。最后，在最末尾，我们有一系列线性层，这将给出最终的分类。

### ResNet

![作者提供的图像 – ResNet9，其中红色块代表最大池化层，蓝色代表线性层](img/0cc3121318ddeaf218fb93af2de63fe0.png)

作者提供的图像 – ResNet9，其中红色块代表最大池化层，蓝色代表线性层

微软创建了 ResNet[2]，也是作为 ImageNet 比赛的一部分。这个模型的主要洞察力是关于训练更深的模型（具有更多层的模型）。在 ResNet 之前，存在梯度消失的问题。因为每一层都需要依赖于最后一层输入的梯度，所以有这么多梯度最终会导致早期层没有更新发生。因此，性能会很糟糕——就像你只是在训练模型的一小部分一样。

微软通过添加残差来解决这个问题——这是前一层输入的一部分，将被处理以创建下一层的输出。这直接将信息传递给下一层，即使它们的梯度无关紧要，前层的梯度也能传递信息。因此，更多的权重得到更新，我们避免了梯度消失的问题。

![作者提供的图像 - 残差的可视化](img/ec5c3103f3ff14c9c0ac6e823b818192.png)

作者提供的图像 – 残差的可视化

### 架构比较

ResNet 比 VGG 更新，而且也很常见。在单独的数据集[3]上比较这两个架构，看起来 ResNet 更准确，所以我将选择这个。

## 训练数据集

![作者提供的图像 - MNIST-Fashion 随机样本的屏幕截图](img/8227a602ba02420959245db428da0cc3.png)

作者提供的图像 – MNIST-Fashion 随机样本的屏幕截图

现在我们有了我们的基础模型，我们需要一个好的数据集来训练。MNIST-Fashion 数据集在这个领域经常被使用，因为它有 MIT 许可，[公开可用](https://github.com/zalandoresearch/fashion-mnist?tab=readme-ov-file)，并且有大量的数据（总共 60k 张图像）。

就像任何优秀的数据科学家一样，我们在开始训练之前需要理解我们的数据。查看条目，我们发现我们的数据由 10 个类别的数据（T 恤、裤子、开衫、连衣裙、外套、凉鞋、衬衫、运动鞋、包、踝靴）组成，每个图像都是 28 x 28 像素。因为图像是灰度的，所以我们只有一个颜色通道。

## 代码

现在我们已经理解了理论和我们要训练的数据，让我们开始编写实现代码！

在我开始之前，我想向 Jovian 团队表示感谢，[他们的优秀 PyTorch 教程](https://jovian.ai/aakashns/05b-cifar10-resnet)极大地启发了下面的代码。

### ResNet9

由于我们的 MNIST-Fashion 数据集的相对低分辨率，我们的模型中将会有较少的池化操作。这是因为每次你进行池化操作，你都会进一步减少空间维度。由于初始图像大小仅为 28 像素，你实际上可以过度处理图像，导致我们模型的最后几层得不到足够的信号。

让我们深入了解如何在 PyTorch 中实现这一点：

```py
class ResNet9(nn.Module):
    def __init__(self, in_channels, num_classes):
        super().__init__()

        self.conv1 = self.conv_block(in_channels, 64)
        self.conv2 = self.conv_block(64, 128, pool=True)
        self.res1 = nn.Sequential(self.conv_block(128, 128), self.conv_block(128, 128))

        self.conv3 = self.conv_block(128, 256, pool=True)
        self.conv4 = self.conv_block(256, 512, pool=True)
        self.res2 = nn.Sequential(self.conv_block(512, 512), self.conv_block(512, 512))

        self.classifier = nn.Sequential(nn.MaxPool2d(3), 
                                        nn.Flatten(), 
                                        nn.Linear(512, num_classes))

    def training_step(self, batch):
        images, labels = batch 
        out = self(images)                  
        loss = F.cross_entropy(out, labels) 
        return loss

    def validation_step(self, batch):
        images, labels = batch 
        out = self(images)                    
        loss = F.cross_entropy(out, labels)   
        acc = accuracy(out, labels)           
        return {'val_loss': loss.detach(), 'val_acc': acc}

    def validation_epoch_end(self, outputs):
        batch_losses = [x['val_loss'] for x in outputs]
        epoch_loss = torch.stack(batch_losses).mean()   
        batch_accs = [x['val_acc'] for x in outputs]
        epoch_acc = torch.stack(batch_accs).mean()      
        return {'val_loss': epoch_loss.item(), 'val_acc': epoch_acc.item()}

    def epoch_end(self, epoch, result):
        print("Epoch [{}], last_lr: {:.5f}, train_loss: {:.4f}, val_loss: {:.4f}, val_acc: {:.4f}".format(
            epoch, result['lrs'][-1], result['train_loss'], result['val_loss'], result['val_acc']))

    def conv_block(self, in_channels, out_channels, pool=False):
        layers = [nn.Conv2d(in_channels, out_channels, kernel_size=3, padding=1), 
                nn.BatchNorm2d(out_channels), 
                nn.ReLU(inplace=True)]
        if pool: 
            layers.append(nn.MaxPool2d(2))
        return nn.Sequential(*layers)

    def forward(self, xb):
        out = self.conv1(xb)
        out = self.conv2(out)
        out = self.res1(out) + out
        out = self.conv3(out)
        out = self.conv4(out)
        out = self.res2(out) + out
        out = self.classifier(out)
        return out
```

让我们深入了解上面的两个函数：`conv_block`和`forward`。

`conv_block`定义了我们模型中每个卷积操作所执行的操作。根据这个模块在模型中的位置，我们会有 3 层或 4 层。每个卷积块都会使用一个二维卷积，其中核大小始终为 3×3，填充为 1。完成这一步后，我们将执行批量归一化以稳定激活。最后，我们将使用 ReLU 函数来激活前向传播中的某些神经元。`inplace`参数告诉我们我们正在直接修改输入张量（这是一种内存优化）。最后，如果我们想在这里进行池化操作，我们将使用一个 2×2 的 MaxPool，从而将我们的空间维度减少 50%。

`forward`函数告诉模型如何进行前向传播，因此在这里我们编码 ResNet 架构。我们经过 4 个卷积块（conv1 中有 1 个，conv2 中有 1 个，res1 中有 2 个），然后将 conv2 的输出添加回 res1 的输出。当人们谈论残差网络时，他们谈论的就是这个操作。我们再次重复这个模式，然后将输出传递到最后的线性层，以给出我们的分类结果。

注意，我们的分类器中的最大池化操作是处理该点图像可能的最大尺寸。通过每个阶段，我们开始的数据维度是(28x28x1)，然后变为(28x28x64)，接着是(14x14x128)，然后是(14x14x128)，然后是(7x7x256)，然后是(3x3x512)。我们的分类器最终使用一个 3×3 的核进行处理，这是(3x3x512)数据可以处理的最大的核。

### 数据加载器

数据加载器是必要的，以确保我们的数据始终在正确的位置。PyTorch 希望我们指定某些数据应该位于哪个设备上。为了确保我们的数据始终在我们需要的地方，我们将使用 DeviceDataLoader 来确保每个批次都被移动到正确的设备进行处理。我们还有一个函数来清除设备的缓存，并让我们知道我们有权访问哪个设备。我们设置了一个设备使用层次结构。如果 CUDA 可用，我们将始终使用它。如果没有，那么我们将检查 Apple Silicon 是否可用，然后默认使用 CPU。

```py
import torch

def get_default_device():
    """Pick GPU if available, else CPU"""
    if torch.cuda.is_available():
        return torch.device("cuda")
    elif torch.backends.mps.is_available():
        return torch.device("mps")
    else:
        return torch.device("cpu")

def clear_cache():
    if torch.cuda.is_available():
        torch.cuda.empty_cache()
    elif torch.backends.mps.is_available():
        torch.mps.empty_cache()

def to_device(data, device):
    """Move tensor(s) to chosen device"""
    if isinstance(data, (list,tuple)):
        return [to_device(x, device) for x in data]
    return data.to(device, non_blocking=True)

class DeviceDataLoader():
    """Wrap a dataloader to move data to a device"""
    def __init__(self, dl, device):
        self.dl = dl
        self.device = device

    def __iter__(self):
        """Yield a batch of data after moving it to device"""
        for b in self.dl: 
            yield to_device(b, self.device)

    def __len__(self):
        """Number of batches"""
        return len(self.dl)

device = get_default_device()
print(f"running on {device}")
```

### 训练循环

这是我们大部分计算将要进行的函数，所以让我们深入探讨。我们首先清空缓存以确保内存中没有不必要的任何数据。接下来，我们设置我们的优化器和调度器。

优化器在每次批次后计算梯度并执行反向传播以更新模型的权重。我们有不同的策略来寻找梯度，如 Adam、AdamW、随机梯度下降等。虽然我们默认设置为 SGD，但我发现 AdamW 在这个特定设置上优于 Adam 和 SGD（关于这一点稍后详述）。

调度器负责选择特定 epoch 的学习率。学习率是我们梯度乘以以更新速率的 epsilon。你可以想象类似`Wn += Gradient * Lr`的东西。因此，学习率越高，模型的变化就越剧烈。随着时间的推移，研究人员发现，在整个训练过程中变化学习率会产生最佳结果。这通常遵循开始时学习率较高，结束时较低的模式。我们正在使用 OneCycleLR，它将在训练的 30%时间内将学习率增加到我们设定的最大值，然后缓慢降低到零。

```py
def get_lr(optimizer):
    for param_group in optimizer.param_groups:
        return param_group['lr']

def fit_one_cycle(epochs, max_lr, model, train_loader, val_loader, 
                  weight_decay=0, grad_clip=None, opt_func):
    clear_cache()
    history = []

    optimizer = opt_func(model.parameters(), max_lr, weight_decay=weight_decay)
    sched = torch.optim.lr_scheduler.OneCycleLR(optimizer, max_lr, epochs=epochs, 
                                                steps_per_epoch=len(train_loader),
                                                pct_start=0.3)

    for epoch in range(epochs):
        model.train()
        train_losses = []
        lrs = []
        for batch in train_loader:
            loss = model.training_step(batch)
            train_losses.append(loss)
            loss.backward()

            if grad_clip: 
                nn.utils.clip_grad_value_(model.parameters(), grad_clip)

            optimizer.step()
            optimizer.zero_grad()

            lrs.append(get_lr(optimizer))
            sched.step()

        result = evaluate(model, val_loader)
        result['train_loss'] = torch.stack(train_losses).mean().item()
        result['lrs'] = lrs
        model.epoch_end(epoch, result)
        history.append(result)
    return history
```

训练完成后，我们希望了解我们的模型现在表现如何。我们在这里使用验证训练集在每个 epoch 后进行基准测试。我们将使用验证数据做两件事：评估过拟合和性能。如果我们看到验证准确率停滞不前，而训练准确率上升，这表明我们可能过拟合了。在这种情况下，训练损失会继续下降，而验证损失保持不变。相反，如果验证和训练损失继续一起下降，那么我们可以推断信号仍在被训练，我们可以继续训练更多的 epochs。最后，如果训练和验证指标都达到平台期，那么我们可以推断我们正在达到数据或架构的极限（这是 ResNet 作者开始工作的点）。

### 验证

验证和推断完成的模型将看起来几乎相同。我们首先告诉 torch 不要存储任何梯度，因为我们不需要任何反向传播。然后我们将模型设置为评估模式，并最终以批量的方式在验证集上运行模型。注意，我们每次都在整个验证集上运行验证。这确保了 epochs 之间的比较是一致的。

```py
@torch.no_grad()
def evaluate(model, val_loader):
    model.eval()
    outputs = [model.validation_step(batch) for batch in val_loader]
    return model.validation_epoch_end(outputs)
```

### 数据增强

为了提高准确率，我们通常寻求以某种方式增强我们的数据。这有两个原因。首先，我们在训练的数据中有了更多的多样性，因此模型可以看到它可能在现实世界中遇到的更多不完美之处。其次，通过将这些变化添加到训练集中，我们也为它提供了更多的训练数据。

在增强时，我们需要找到一个平衡点，以确保原始图像的特征仍然保留，以便模型进行学习。一个很好的经验法则是，如果你对图像一无所知，那么模型可能很难处理。

```py
basic_tfms = tt.Compose([tt.ToTensor(), tt.Normalize(*stats)])
train_fms = tt.Compose([tt.RandomCrop(28, padding=4, padding_mode='reflect'), 
                         tt.RandomHorizontalFlip(p=0.5), 
                         tt.RandomVerticalFlip(p=0.5),
                        tt.ToTensor(), 
                        tt.Normalize(*stats,inplace=True)])
```

在我的情况下，我发现拥有两组训练数据可以得到最佳的准确率：一组是经过最小修改的，另一组是图像随机水平翻转和垂直翻转的。[在此处查看我编写的比较数据增强的代码](https://github.com/matthewjgunton/resnet9/blob/main/augmentation_ablation.ipynb)。

![作者提供的图像 - 比较一组训练数据的不同数据增强](img/0bee861ac4e571060d37137894fdc90b.png)

作者提供的图片 – 比较一组训练数据的不同数据增强

![作者提供的图片 - 比较两组训练数据的不同数据增强（1 组无变化，1 组指定增强）](img/b9e7fde02398a6207728a573396c74bc.png)

作者提供的图片 – 比较两组训练数据的不同数据增强（1 组无变化，1 组指定增强）

### 超参数

最后，以下是我在最高准确率的基础上选择的超参数。我通过系统测试选择了参数范围，从迭代次数开始，然后是学习率、权重衰减，最后是优化器函数。

```py
epochs = 16
max_lr = 0.007
grad_clip = 0.1
weight_decay = 1e-4
opt_func = torch.optim.AdamW
```

[在此处查看我编写的用于比较超参数的代码](https://github.com/matthewjgunton/resnet9/blob/main/hyperparameter_ablation.ipynb).

### 训练结果

![作者提供的图片 - 比较两组训练数据的不同数据增强（1 组无变化，1 组指定增强）](img/b9e7fde02398a6207728a573396c74bc.png)

作者提供的图片 – 训练运行过程中的准确率与迭代次数的关系图

![作者提供的图片 - 训练运行过程中的损失与迭代次数的关系图](img/941d1bbf0b23f22468da4a5ca709e088.png)

作者提供的图片 – 训练运行过程中的损失与迭代次数的关系图

在训练上述超参数后，我发现我们的模型通常达到了 94.8%的准确率，尽管其他运行可以达到 95%。从上面的图表中，我们可以看到一些我们可能想要改进的地方。最有趣的是，训练和损失率在大约相同的时间达到了平台期。这表明我们可能已经达到了当前架构性能提升的极限。一些值得探讨的地方包括增加模型中间的通道大小，调整我们的调度器以使用余弦退火，并为第一批次添加预热期。

## 结束语

在结束语中，卷积神经网络（CNN）是一种非常强大的机器学习类型。我们从头开始在该 MNIST-Fashion 数据集上训练了一个模型。当您将这些模型应用到更多领域时，您将需要重新考虑哪种架构最好，如何修改它，以及您拥有的数据。

要查看我用于训练的所有 Jupyter Notebooks，您可以访问下面的 GitHub 链接。

> [**GitHub – matthewjgunton/resnet9**](https://github.com/matthewjgunton/resnet9)

现在是构建模型的一个激动人心的时刻！

* * *

[1] Rao, A., ["使用 ResNets、正则化和数据增强在 PyTorch 中分类 CIFAR10 图像"](https://jovian.ai/aakashns/05b-cifar10-resnet) (2021), Jovian

[2] He, K., et al., ["用于图像识别的深度残差学习"](https://arxiv.org/abs/1512.03385) (2015), arXiv

[3] Anwar, A., ["AlexNet、VGGNet、ResNet 和 Inception 之间的区别](https://towardsdatascience.com/the-w3h-of-alexnet-vggnet-resnet-and-inception-7baaaecccc96) (2019), Towards Data Science
