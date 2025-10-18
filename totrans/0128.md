# Apple M2 Max GPU vs Nvidia V100 (Part 2): Big Models and Energy Efficiency

> 原文：[`towardsdatascience.com/apple-m2-max-gpu-vs-nvidia-v100-part-2-big-models-and-energy-efficiency-3377000472d2`](https://towardsdatascience.com/apple-m2-max-gpu-vs-nvidia-v100-part-2-big-models-and-energy-efficiency-3377000472d2)

在我的**[上一篇文章](https://medium.com/towards-data-science/apple-m2-max-gpu-vs-nvidia-v100-p100-and-t4-8b0d18d08894)**中，我比较了 M2 Max GPU 与 Nvidia V100、P100 和 T4 在 MLP、CNN 和 LSTM 训练上的表现。结果显示，M2 Max 可以表现出色，在小型模型训练上超过了 Nvidia GPU。但正如文章中所述：

> […] 这些指标只能考虑与测试中使用的类似神经网络类型和深度。

因此，这一部分测试的是更大型的模型，专注于 CNN，并将 M2 Max 与之前测试过的最强大的 GPU 进行比较：Nvidia V100。

在这次测试中考虑的另一个点是**内存管理**。虽然 Nvidia GPU 在内存传输上浪费了很多时间，但 M2 Max GPU 可以直接访问统一内存，因此在训练模型之前不需要任何延迟。由于，正如前文所示的结果，这对于在少量 epoch 上训练的小型模型来说有很大影响，因此我们为了比较纯训练时间，排除了这一效应。

为了这个目的，我们在十个 epoch 上训练模型，但不是使用总的训练时间，而是从第二个 epoch 到最后一个 epoch 的平均每步训练时长。这去除了初始化和内存传输的开销，这也部分地反映在第一个 epoch 中。

最后，但如今最为关键的一点是，训练大型模型时 GPU 所消耗的**能量**。正如我们将在此展示的，**这正是 M2 Max 真正改变游戏规则的地方**。

在这篇文章中，您将找到以下测试：

+   在**[CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)**上训练四个参数量从 122,570 到 1,649,482 的定制 CNN，批处理大小从 32 到 1024

+   在**[CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)**上训练**[ResNet50](https://arxiv.org/abs/1512.03385)**模型，批处理大小从 32 到 1024

然后，在两种情况下，我将比较：

+   原始训练性能（epoch 持续时间以毫秒计）

+   每个 epoch 的能量消耗

+   两个 GPU 之间的能效比

## 设置

本章是对**[上一篇文章](https://medium.com/towards-data-science/apple-m2-max-gpu-vs-nvidia-v100-p100-and-t4-8b0d18d08894)**的快速回顾。

让我们先比较 M2 Max 的规格与 M1 的规格。

![比较 M2 Max 与 M1 规格](img/4aa3c0dbfb18ebbf792bdfbbe6a13fd6.png)

比较 M2 Max 与 M1 规格

*M2 Max 拥有 30 个 GPU 核心，因此我们估计其从 38 个 GPU 核心版本的 13.6 TFLOPS 中得出了 10.7 TFLOPS。*

这里列出了测试环境和 TensorFlow 版本。请注意，与之前的文章相比，Google Colab 将 TensorFlow 版本升级到了 2.15。

![基准设置](img/4baa86ba6ac8e60408692f3988670810.png)

基准设置

M2 Max 上的环境是使用**[Miniforge](https://github.com/conda-forge/miniforge)**创建的。安装的包仅包括以下这些：

```py
conda install python=3.10
pip install tensorflow-macos==2.12
pip install tensorflow-metal==0.8.0
conda install pandas
```

要启用 GPU 使用，请使用**[TensorFlow PluggableDevices](https://blog.tensorflow.org/2021/06/pluggabledevice-device-plugins-for-TensorFlow.html)**安装由苹果公司分发的**[tensorflow-metal](https://developer.apple.com/metal/tensorflow-plugin/)**包。请注意，**[Metal](https://developer.apple.com/metal/)**加速也适用于**[PyTorch](https://developer.apple.com/metal/pytorch/)**和**[JAX](https://developer.apple.com/metal/jax/)**。

苹果公司表示

> 通过更新 Metal 后端支持，您可以使用新功能（如自定义内核和混合精度训练）更快地训练更广泛的网络。

## 模型

训练是在四个定制的卷积神经网络（CNN）和**[ResNet50](https://arxiv.org/abs/1512.03385)**模型上进行的。

四个定制 CNN 模型定义如下。

```py
def create_models():
    models = []

    models.append(tf.keras.models.Sequential([
            tf.keras.layers.Conv2D(32,(3,3),activation = 'relu',input_shape=train_images.shape[1:]),
            tf.keras.layers.MaxPooling2D((2,2)),
            tf.keras.layers.Conv2D(64,(3,3),activation = 'relu'),
            tf.keras.layers.MaxPooling2D((2,2)),
            tf.keras.layers.Conv2D(64,(3,3),activation = 'relu'),
            tf.keras.layers.Flatten(),
            tf.keras.layers.Dense(64,activation='relu'),
            tf.keras.layers.Dense(10)
            ]))

    models.append(tf.keras.models.Sequential([
            tf.keras.layers.Conv2D(32,3,activation = 'relu',padding='same',input_shape=train_images.shape[1:]),
            tf.keras.layers.MaxPooling2D(2),
            tf.keras.layers.Conv2D(64,3,activation = 'relu',padding='same'),
            tf.keras.layers.MaxPooling2D(2),
            tf.keras.layers.Conv2D(128,3,activation = 'relu',padding='same'),
            tf.keras.layers.MaxPooling2D(2),
            tf.keras.layers.Flatten(),
            tf.keras.layers.Dense(64,activation='relu'),
            tf.keras.layers.Dense(10)
        ]))

    models.append(tf.keras.models.Sequential([
            tf.keras.layers.Conv2D(32,3,activation = 'relu',padding='same',input_shape=train_images.shape[1:]),
            tf.keras.layers.MaxPooling2D(2),
            tf.keras.layers.Conv2D(64,3,activation = 'relu',padding='same'),
            tf.keras.layers.Conv2D(64,3,activation = 'relu',padding='same'),
            tf.keras.layers.MaxPooling2D(2),
            tf.keras.layers.Conv2D(128,3,activation = 'relu',padding='same'),
            tf.keras.layers.Conv2D(128,3,activation = 'relu',padding='same'),
            tf.keras.layers.Flatten(),
            tf.keras.layers.Dense(64,activation='relu'),
            tf.keras.layers.Dense(10)
        ]))

    models.append(tf.keras.models.Sequential([
               tf.keras.layers.Conv2D(64,7,activation = 'relu',padding='same',input_shape=train_images.shape[1:]),
               tf.keras.layers.MaxPooling2D(2),
               tf.keras.layers.Conv2D(128,3,activation = 'relu',padding='same'),
               tf.keras.layers.Conv2D(128,3,activation = 'relu',padding='same'),
               tf.keras.layers.MaxPooling2D(2),
               tf.keras.layers.Conv2D(256,3,activation = 'relu',padding='same'),
               tf.keras.layers.Conv2D(256,3,activation = 'relu',padding='same'),
               tf.keras.layers.MaxPooling2D(2),
               tf.keras.layers.Flatten(),
               tf.keras.layers.Dense(128,activation='relu'),
               tf.keras.layers.Dropout(0.5),
               tf.keras.layers.Dense(64,activation='relu'),
               tf.keras.layers.Dropout(0.5),
               tf.keras.layers.Dense(10)
           ]))

    return models
```

_ 由于分类交叉熵损失定义中 from*logits=True，因此最终层不使用 softmax 激活函数。*

他们使用以下优化器和损失函数。

```py
model.compile(optimizer='adam',
              loss=tf.keras.losses.SparseCategoricalCrossentropy(from_logits=True),
              metrics=['accuracy'])
```

**[ResNet50](https://arxiv.org/abs/1512.03385)**模型实例化如下：

```py
model = tf.keras.applications.ResNet50(
    include_top=True,
    weights=None,
    input_shape=(32, 32, 3),
    classes=10)
```

定制 CNN 和**[ResNet50](https://arxiv.org/abs/1512.03385)**的参数数量如下：

![每个模型的参数数量](img/0f3a1c954e17919f37d786b0500e3b92.png)

每个模型的参数数量

## 结果

下面的结果基于消除内存传输和初始化开销的测量。由于 M2 Max 具有统一的内存架构，这种开销在少量轮次训练中为其提供了显著优势。

这种比较更准确地反映了通常超过 50 个轮次模型训练的全球预期性能差异。

### 定制 CNN 性能

让我们先比较 M2 Max 和 V100 每轮平均训练时间。

![每轮平均训练时间](img/a83f13e7794e854b09bf4505aa0ebac0.png)

每轮平均训练时间

模型 0、1 和 2 每轮的平均训练时间非常接近，但 V100 始终略占优势。

对于模型 3，V100 明显优于 M2 Max 的性能。

现在我们来比较 V100 比 M2 Max 快多少倍。

![V100 比 M2 Max 快多少倍](img/896a691981dee982eeaaaaf76e7c5893.png)

V100 比 M2 Max 快多少倍

![V100 比 M2 Max 快多少倍（总结）](img/6f59e8439bf09525ca238ea397ebe397.png)

V100 比 M2 Max 快多少倍（总结）

在每个 CNN 模型和每个测试批大小上，V100 始终比 M2 Max 快，平均快 1.24 到 2.28 倍。

一个人会问：

> 模型 0 与之前文章中使用的是相同的，但这里的结果不同；为什么？

如开头所述，之前的文章考虑了整个训练时间，包括初始化和内存传输，所以整个*fit*函数的持续时间。它也只考虑了非常少的轮次（5 轮次，但这个开销可以使 M2 Max 在 10 或 20 轮次时具有优势）。这里的测量更适合评估更多轮次的训练，并考虑更大的模型。

虽然差异可能看起来令人失望，但实际上相当小。**此外，当我们考虑能耗时，结果的变化是显著的**。

### 定制 CNN 能耗

在运行性能测试时，我们还测量了 GPU 的能耗（详情见文章末尾）。

下面的图表显示了每个模型/批量大小训练组合的**M2 Max GPU 能耗（瓦特**）。第一个峰值对应于批量大小为 32 的模型 0。第五个峰值对应于批量大小为 1024 的模型 0。最后一个峰值是批量大小为 1024 的模型 3。

![M2 Max 能耗（瓦特）](img/25df8122599b279816df8382b9c661cb.png)

M2 Max 的能耗（瓦特）

下面的图表显示了每个模型/批量大小训练组合的**V100 Max GPU 能耗（瓦特**）。

![V100 能耗（瓦特）](img/97c4e6acdb46a2a728cc73b3a35b9f23.png)

V100 的能耗（瓦特）

我们可以很容易地观察到，**V100 的能耗始终远高于 M2 Max**，无论训练组合如何。

在我们的数据中，我们还可以观察到，当 GPU 不进行任何操作时，能耗如下：

+   V100：24W 到 25W

+   M2 Max：16mW 到 33mW

因此，当什么也不做时，仅仅让计算机运行，V100 大约消耗 24W，而 M2 Max 平均消耗 24mW，**所以低一千倍**。我们还必须注意，V100 运行在没有 GUI 和屏幕的服务器上，**而 M2 Max 管理着一个 5K Retina Display**。

在隔离峰值并计算各自的平均能耗后，我使用它来计算每轮次的平均能耗（焦耳）。

作为提醒，**[瓦特](https://en.wikipedia.org/wiki/Watt)**是功率的单位，等于每秒一焦耳。我不使用千瓦时，因为这有时理解得不好（因为“小时”的存在）。此外，千瓦时更多地用作计费单位，而焦耳更多地用作更容易理解的物理单位。

这里是这些测量的结果。

![每轮次的焦耳](img/414c27652e7f8bca21d38034fb39f63c.png)

每轮次的焦耳

我们观察到：

+   在任何情况下，V100 的能耗都比 M2 Max 高得多

+   批量大小越小，能耗差异越显著

+   与 V100 相比，M2 Max 的能耗在批量大小方面表现出更稳定的消耗。

下面是 V100 消耗比 M2 Max 多多少倍的能量。

![V100 比 M2 max 消耗多少倍的能量](img/100094c2470eaa0183db83eff71024b8.png)

V100 比 M2 Max 消耗多少倍的能量

根据模型和批处理大小，V100 消耗的能量比 M2 Max 多 2 到 14 倍。模型越大，差异越小。

下表给出了确切的范围。

![V100 比 M2 max 消耗多少倍的能量](img/9b181c40a8119cca5c71e0ce1b6f1f27.png)

V100 比 M2 max 消耗多少倍的能量

M2 Max 消耗的能量更少，但我们之前观察到 V100 在这些模型上运行也更快。有人可能会说，每个 Epoch 消耗两倍多的能量但速度快三倍，使得 V100 在全局上更高效。

因此，我计算了一个能效比来确定 M2 Max 比 V100 高效多少倍。这在图表中表示为“V100 比 M2 Max 低效多少倍”，为了方便起见。

其公式如下。

![能效比](img/a6ad59e8c8bd635567c9705c158ef1ad.png)

能效比

下面的条形图显示了比率。

![V100 比 M2 max 低效多少倍](img/31dd3b4da7e5f7b79604dd0b4ea78b32.png)

V100 比 M2 max 低效多少倍

这些结果清楚地表明，M2 Max 比 V100 能效更高。

+   对于模型 0、1 和 2，M2 Max 在所有批处理大小下都比 V100 能效更高。

+   对于批处理大小为 32 的情况，M2 Max 在所有情况下都比 V100 能效更高。

+   唯一一个 V100 略微更高效的情况是对于批处理大小为 512 和 1024 的模型 3。

下表给出了确切的范围。

![V100 比 M2 max 低效多少倍](img/e46ee2d5e9706aed75c1929f8a986302.png)

V100 比 M2 max 低效多少倍

平均而言，M2 Max 比 V100 能效高 1.21 到 6.84 倍，使用模型 0 时甚至可以超过 11 倍。

## ResNet50

之前的结果显示，当模型大小增加时，M2 Max 和 V100 相对于每个 Epoch 的能量消耗和效率的差异会减小。

让我们通过执行相同的测试来验证**[ResNet50](https://arxiv.org/abs/1512.03385)**，这是一个拥有超过 2300 万个参数的更大模型。

让我们首先比较 M2 Max 和 V100 每个 Epoch 的平均训练时间。

![每个 Epoch 的平均训练时间](img/b6842e16c917b28f3d63788e25069908.png)

每个 Epoch 的平均训练时间

每个 Epoch 的平均训练时间非常接近，但 V100 在批处理大小达到 128 时始终略占优势，从批处理大小为 512 开始，这种优势变得更加显著。

现在我们来比较 V100 比 M2 Max 快多少倍。

![V100 比 M2 max 快多少倍](img/f45e0ee7369c7c30d3940bf710931d07.png)

V100 比 M2 Max 快多少倍

下表给出了确切的范围。

![V100 比 M2 Max 快多少倍](img/b625f865214e7d4f9264694a5577edc2.png)

V100 比 M2 Max 快多少倍

对于每个测试的批处理大小，V100 总是比 M2 Max 快，平均快 1.13 到 3.27 倍。**但我们也注意到，对于默认的 TensorFlow 批处理大小 32 和常用的批处理大小 64，V100 的优势非常小。**

### 能耗

在运行性能测试时，我们还测量了 GPU 能耗（详情见文章末尾）。

下面的图表显示了每个批处理大小下**M2 Max 和 V100 GPU 能耗（瓦特）**。

![ResNet50 训练能耗](img/5813aa7ef1f5981ab4846bf483852513.png)

ResNet50 训练能耗

V100 比 M2 Max 消耗更多的能量并不令人惊讶。随着批处理大小的增加，这两个模型消耗的电量都会增加，但训练时间同时减少，因此整体训练能耗会降低。

现在让我们比较每个 Epoch 的焦耳消耗。

![ResNet50 每个 Epoch 的焦耳消耗](img/7d18a4deea04853405ab513de7902c67.png)

ResNet50 每个 Epoch 的焦耳消耗

对于批处理大小高达 128 的情况，V100 在每个 Epoch 中消耗的能量比 M2 Max 多得多。当批处理大小为 512 和 1024 时，这种差异会减小。

这里展示了 V100 比 M2 Max 消耗更多能量的次数。

![ResNet50 GPU 训练能耗比较](img/1d307d53bab268174e9583fba03cc14b.png)

ResNet50 GPU 训练能耗比较

根据批处理大小，V100 比 M2 Max 消耗的能量多 1.5 到 7.5 倍。

下面的表格给出了确切的范围。

![ResNet50 GPU 训练能耗比较](img/bcbe006846ccb3e3c9a6f278d39a17d8.png)

ResNet50 GPU 训练能耗比较

现在，让我们比较它们的能效。

![V100 比 M2 Max 低效多少倍](img/5136d9bd8d83fe49d8e912e2676c3747.png)

V100 比 M2 Max 低效多少倍

这些结果清楚地表明，M2 Max 在批处理大小为 128 时比 V100 更高效，然后对于批处理大小为 512 和 1024 时，V100 变得更为高效。

下面的表格给出了确切的范围。

![V100 比 M2 Max 低效多少倍](img/58219a28f746c878d3264e15190f491e.png)

V100 比 M2 Max 低效多少倍

平均而言，M2 Max 比 V100 高效 2.7 倍，甚至可以比 V100 高效 6.7 倍以上。

## 结论

**[上一篇文章](https://medium.com/towards-data-science/apple-m2-max-gpu-vs-nvidia-v100-p100-and-t4-8b0d18d08894)**比较了整个*fit*函数处理过程中的 GPU 性能，包括模型初始化和为小型模型在几个 Epoch 中的数据加载。在这种情况下，M2 Max 比 V100 快。对于日常的小型实验，M2 Max 是训练深度学习模型的好选择。

问题是：对于更大的模型和高 epoch 数量，发生了什么？能源消耗如何？

这篇文章比较了 M2 Max GPU 和 V100 在更大定制模型和 CIFAR-10 上完全训练 ResNet50 的性能和能耗。为了仅考虑纯 GPU 计算部分，而不是完整的 *fit* 函数，我们测量了每个 epoch 的时间，移除了总是更长的第一个 epoch，然后计算每个 epoch 的平均训练时间。这个过程消除了内存交换效应和两个环境中的 CPU 之间的差异。

在纯性能方面，结果显示：

+   V100 总是比 M2 Max 快。

+   模型越大，差异越大，特别是对于批处理大小为 512 和 1024 的情况。

+   但令人惊讶的是，当模型规模大幅增加时，比较定制模型 3（1.6M 个参数）与 ResNet50（23M 个参数）在批处理大小为 32 和 64 的情况下，两个 GPU 之间的差异变得非常小，在 ResNet50 中，V100 的速度大约快 1.13 倍，而模型 3 的速度则快 1.7 和 2.1 倍。

这些结果单独让我们认为 V100 对于训练模型来说比 M2 Max 更有趣，但考虑到能耗，观点发生了变化。

我们测量了每个 GPU 在每个模型和批处理大小下每个 epoch 消耗的焦耳数。我们还计算了一个能效比，以考虑与更高能耗相关的训练时间节省。

+   M2 Max 的能耗比 V100 低 1.5 到 14 倍，具体取决于模型，包括 ResNet50 和批处理大小。当批处理大小增加时，这种差异会减小。

+   M2 Max 在处理最小模型时总是比 V100 更高效。

+   在 ResNet50 上，M2 Max 的效率比 V100 高得多，直到批处理大小为 128。

+   对于定制模型，平均而言，M2 Max 的效率比 V100 高 1.21 到 6.84 倍，使用模型 0 时甚至可以超过 11 倍。

+   对于 ResNet50，平均而言，M2 Max 的效率是 V100 的 2.7 倍，甚至可以达到 6.7 倍。

M2 Max 由于其非常低的能耗，是个人绿色 AI 设置的完美选择。它在训练过程中保持安静和冷却。在房间里，Intel/NVidia 的配置在噪音和热量方面则是另一回事。

更普遍地说，一个新的趋势正在出现。对于绿色超级计算，ARM CPU，如 **[SiPearl](https://sipearl.com/en)** Reha，比旧的 Intel x86 更现代，性价比更高，用于构建标量节点。甚至 Nvidia 也正在进入 ARM 世界，推出 **[Grace](https://www.nvidia.com/en-us/data-center/grace-cpu/)**，以提供低能耗的替代方案。

因此，作为结论

+   对于那些不考虑对地球影响而只追求速度的人来说，Nvidia 会更快，但与能耗差异相比，这种速度差异非常微小。

+   对于关心环保或绿色 AI 的人，以及那些等待更长一点时间来完成训练的人，基于 ARM 的架构如 M2 Max 是可行的选择。

**关于速度与能耗的最终讨论**：只有在训练任务（单个训练或超参数搜索）持续数天或数周时，更快才至关重要。但在这些情况下，在我们的研究中，我们通常在**[Jean-Zay](http://www.idris.fr/eng/jean-zay/jean-zay-presentation-eng.html)**超级计算机上运行我们的任务，而不是个人电脑。

在大多数个人电脑使用中，模型训练对于一个任务来说最多持续几个小时。所以问题是：我能否等待 2 小时而不是 1 小时来获取我的结果？知道我的 2 小时任务消耗的能量要少得多。

我更关心环保 AI 而不是纯粹的速度。所以我的选择很明显：我将选择 ARM，对于小型的训练任务，以及对于一些不需要 GPU 的生产系统上的推理（具有**[Ampere M128–30](https://amperecomputing.com/products/processors)**的实例），也许很快，甚至对于需要超级计算机的任务（**[SiPearl](https://sipearl.com/en)**），知道在这种情况下 GPU 节点仍然基于 NVIDIA，至少目前是这样。

* * *

## 如何捕获 GPU 功耗

通过命令行工具可以捕获 NVIDIA GPU 或 Apple M 的功耗。

我使用了 NVIDIA 的 __ th_e nvidia-sm_i 命令行，对于 M2 Max，我使用了显示许多详细 CPU 和 GPU 统计信息（包括它们的能耗）的 MacOSX _powermetric_s 命令。

它包括每秒调用命令并将输出捕获到文件中。

### Nvidia 功率捕获

对于 NVIDIA，在**[Google Colab](https://colab.research.google.com)** Pro 上，我首先创建一个 shell 脚本来每秒捕获 V100 的能耗：

```py
# create shell file
!echo '# !/bin/bash' > capture_nvidia_smi.sh
!echo 'nvidia-smi --query-gpu=timestamp,power.draw --format=csv --loop-ms=1000 > v100_big_models_gpu_power.txt' >> capture_nvidia_smi.sh
!chmod u+x capture_nvidia_smi.sh
```

我运行它并捕获其 PID：

```py
!nohup ./capture_nvidia_smi.sh &amp;
!pgrep -a nvidia
```

然后，我开始整个训练序列：

```py
!python v100-performance-benchmark-big-models.py | tee v100_performance_benchmark_big_models.txt
```

*tee*命令允许我将训练输出捕获到文件中，这对于计算平均 epoch 持续时间很有用。同时，它将输出显示到笔记本上，以便我可以监控进度。一旦过程完成，我使用*kill*命令停止能耗捕获。我使用前一步骤中的*pgrep*命令找到进程的 PID。

```py
!kill -9 795
```

能耗文件看起来像这样：

```py
2023/12/17 18:49:17.547, 230.71 W
2023/12/17 18:49:18.548, 218.37 W
2023/12/17 18:49:19.550, 172.18 W
2023/12/17 18:49:20.551, 223.94 W
2023/12/17 18:49:21.553, 227.75 W
```

然后，我将它解析（每个批次大小一个文件）以创建包含时间和瓦特的 dataframe。

```py
 power_df_v100 = pd.read_csv(f'v100_resnet50_gpu_power_{batch_size}.txt')
    power_df_v100.columns=['timestamp','Watts']
    power_df_v100['timestamp'] = pd.to_datetime(power_df_v100['timestamp'])
    power_df_v100['Watts'] = power_df_v100['Watts'].apply(lambda x: float(x[:-2]))
```

### M2 Max 功率捕获

对于 M2 Max，我运行这个每秒捕获 GPU 能耗的第一个命令：

```py
sudo powermetrics -s gpu_power -i1000 -n-1
```

然后，我使用类似于之前的*tee*从 Python 文件中运行整个训练。

训练结束时，我使用*Ctrl-C*从 shell 停止功率捕获。以下是一个 ResNet50 测试（每个批次大小一个文件）的示例，其中*powermetrics*显示毫瓦（mW）的功率：

```py
*** Sampled system activity (Sun Dec 17 12:56:33 2023 +0100) (1003.00ms elapsed) ***

**** GPU usage ****

GPU HW active frequency: 1398 MHz
GPU HW active residency: 100.00% (444 MHz:   0% 612 MHz:   0% 808 MHz:   0% 968 MHz:   0% 1110 MHz:   0% 1236 MHz:   0% 1338 MHz:   0% 1398 MHz: 100%)
GPU SW requested state: (P1 :   0% P2 :   0% P3 :   0% P4 :   0% P5 :   0% P6 :   0% P7 :   0% P8 : 100%)
GPU SW state: (SW_P1 :   0% SW_P2 :   0% SW_P3 :   0% SW_P4 :   0% SW_P5 :   0% SW_P6 :   0% SW_P7 :   0% SW_P8 :   0%)
GPU idle residency:   0.00%
GPU Power: 40697 mW

*** Sampled system activity (Sun Dec 17 12:56:34 2023 +0100) (1003.19ms elapsed) ***

**** GPU usage ****

GPU HW active frequency: 1398 MHz
GPU HW active residency:  99.98% (444 MHz: .02% 612 MHz:   0% 808 MHz:   0% 968 MHz:   0% 1110 MHz:   0% 1236 MHz:   0% 1338 MHz:   0% 1398 MHz: 100%)
GPU SW requested state: (P1 :   0% P2 :   0% P3 :   0% P4 :   0% P5 :   0% P6 :   0% P7 :   0% P8 : 100%)
GPU SW state: (SW_P1 :   0% SW_P2 :   0% SW_P3 :   0% SW_P4 :   0% SW_P5 :   0% SW_P6 :   0% SW_P7 :   0% SW_P8 :   0%)
GPU idle residency:   0.02%
GPU Power: 41935 mW
```

然后，我简单地解析它（每个批次大小一个文件）以创建包含时间和瓦特的 dataframe。

```py
 with open(f'm2_resnet50_gpu_power_{batch_size}.txt') as f:
        gpu_power_strings = f.readlines()

    gpu_power_timestamps = [str(datetime.strptime(x[33:53],'%b %d %H:%M:%S %Y')) for x in gpu_power_strings if 'Sampled system activity' in x]
    gpu_power_list_mW = [int(x[11:-4]) for x in gpu_power_strings if 'GPU Power' in x]

    power_df_m2 = pd.DataFrame({
        'timestamp': gpu_power_timestamps,
        'Watts':np.array(gpu_power_list_mW)/1000
    })
```

然后，我过滤了数据，以保留与运行 epochs 相对应的最高功耗区域。

M2 Max 非常稳定，因此平均功耗不需要调整；我们可以使用硬触发水平（瓦特）来识别 GPU 何时在进行训练。但 Nvidia 非常不稳定，因为触发水平会随时间变化，尤其是在我们连续进行多次训练时，例如为四个自定义模型数据捕获。

低功耗与高功耗之间的过渡也可以较慢，这意味着我们可以捕捉到略高于触发水平但远低于最高水平的许多值，这意味着 GPU 尚未运行训练代码。因此，为了消除这种水平变化和过渡阶段的影响，我只保留了超过分位数 0.3 的值：

```py
power_list_filtered = power_list[power_list>=np.quantile(power_list,0.3)]
```

这种分位数方法仅适用于自定义模型测试。由于四个模型和批量大小是在单个程序中一起训练的，所以我们只有一个文件需要处理。然而，对于 ResNet50，每个批量大小都分别进行了训练，因此这种分位数方法是不必要的。相反，我手动选择了捕捉区域，并避免了功耗的过渡。

你现在可以使用相同的方法来捕捉你的功耗。

* * *

## 来源

**图像和代码**：本工作中的所有图像和代码均为作者创作，除非明确声明否则。

**数据集许可证**：[CIFAR-10](https://www.cs.toronto.edu/~kriz/cifar.html)根据此[论文](https://proceedings.neurips.cc/paper/2021/file/793bc52a941b3951dfdb85fb04f9fd06-Supplemental.pdf)在 MIT 许可证下授权，但通常，其许可证是未知的，如[paperswithcode](https://paperswithcode.com/dataset/cifar-10)中所示。

[1] Krizhevsky, Alex. [从微型图像中学习多层特征。](https://www.cs.toronto.edu/~kriz/learning-features-2009-TR.pdf) (2009).
