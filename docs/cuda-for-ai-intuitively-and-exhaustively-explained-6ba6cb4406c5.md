# CUDA for AI – Intuitively and Exhaustively Explained

> 原文：[`towardsdatascience.com/cuda-for-ai-intuitively-and-exhaustively-explained-6ba6cb4406c5`](https://towardsdatascience.com/cuda-for-ai-intuitively-and-exhaustively-explained-6ba6cb4406c5)

### 人工智能 | GPU 编程 | AI 理论

![由 Daniel Warfield 使用 Midjourney 创作的 "Thread Master"。除非另有说明，所有图片均为作者所有。文章最初在 Intuitively and Exhaustively Explained 上发布。](img/519870e102295bbf1f81ffae2c6cb304.png)

"Thread Master" by Daniel Warfield using Midjourney. All images by the author unless otherwise specified. Article originally made available on [Intuitively and Exhaustively Explained](https://iaee.substack.com/).

在这篇文章中，我们将使用 CUDA 在 GPU 上训练 AI 模型，基本上是从零开始实现 AI，假设几乎没有先前的知识。

首先，我们将探讨现代计算机的一些核心组件，然后我们将深入 GPU，描述其是什么，如何工作，以及为什么它对 AI 有用。然后我们将介绍 CUDA 的基础知识。我们将描述 CUDA 是什么，并解释它如何使我们能够编写利用 CPU 和 GPU 的应用程序。一旦我们了解了 CUDA 编程的工作原理，我们将使用 CUDA 在分类任务上构建、训练和测试神经网络。

**这对谁有用？**任何想要深入彻底理解 AI 的人。

**这篇文章有多高级？**鉴于主题的复杂性，这篇文章可能更适合那些有一定机器学习经验的人。如果你没有机器学习经验，通过阅读这篇文章你也会学到很多东西。只需逐节阅读，并大量使用 Google。

**先决条件**：基本的软件开发技能。对 C++ 的了解可能有所帮助，但不是必需的。了解导数的通用概念也可能很有用。

**归属**：这篇文章主要受到两个教程的启发。这个精彩的 [YouTube CUDA 系列](https://www.youtube.com/watch?v=m0nhePeHwFs&list=PLKK11Ligqititws0ZOoGk3SW-TZCar4dK)，以及关于 [在 CUDA 中实现神经网络](https://web.archive.org/web/20231002022529/https://luniak.io/cuda-neural-network-implementation-part-1/) 的教程。

## 为什么学习 CUDA 是值得的

在我们深入这篇庞大的文章之前，我想回答一个可能许多数据科学家都在思考的问题：“为什么我要费心学习 CUDA，当我可以直接使用 PyTorch 时？”

PyTorch 是一个机器学习库，它允许在 GPU 上创建、训练和运行高级 AI 模型。在很大程度上，过去几年中许多快速 AI 进步得益于 PyTorch 的易用性和强大功能。

但是，在 AI 进步的前沿，PyTorch 并不是总是足够的。[Flash Attention](https://arxiv.org/pdf/2307.08691) 例如，通过重新设计 PyTorch 在 CUDA 中的注意力实现，将注意力的速度提高了 10 倍。本文不是关于 Flash Attention（我计划很快介绍它），而是触及了一个更大的趋势；随着 AI 作为一门学科的成熟，效率正变得越来越重要。

研究表明——更大的模型更好。AI 模型训练和服务的效率越高，它们可以变得越大，也就越有用。虽然 PyTorch 在推动技术前沿方面至关重要，但低级别的 CUDA 仍然是高效实现尖端 AI 的重要工具。

此外，PyTorch 使用 CUDA 与 GPU 交互，所以即使你使用 PyTorch，你可能在底层也使用了 CUDA。你可以在 CUDA 中创建定制的 PyTorch 功能，因此如果你已经使用 PyTorch，CUDA 可以是一项有用的技能。

## 现代计算机的组成。

![现代计算机的一个例子。此示例中使用的 3D 模型由 Daniel Cardona 的“Dream Computer Setup”命名，来源。](img/2bd55ed6f0f17fa2664318a3e8afb5a0.png)

现代计算机的一个例子。此示例中使用的 3D 模型由 Daniel Cardona 的“Dream Computer Setup”命名，[来源](https://skfb.ly/6QW96)。

尽管存在一些与此通用模型的不同之处（例如 [Groq](https://towardsdatascience.com/groq-intuitively-and-exhaustively-explained-01e3fcd727ab)），但 99% 的计算机都是由以下元素组成的：

![典型计算机的主要组件](img/d1733df85ce75eb19f6d6b8f52380940.png)

典型计算机的主要组件。

为了本文的目的（使用 CUDA 在 GPU 上实现 AI），我们主要关注理解主板、CPU、RAM 和 GPU。

主板是计算机的骨架。它本质上是一块大电路板，允许计算机的各个组件相互通信。

![主板，它将所有计算机组件连接在一起。](img/6fe5b527fc8b88a6f12e4495f2284b2a.png)

主板，它将所有计算机组件连接在一起。

主板中央是几乎所有现代计算机的跳动之心：CPU，或称为“中央处理单元”。CPU 负责执行运行程序所需的计算，因此是计算机最重要的组件之一。

![执行计算机主要计算任务的 CPU](img/6f037d8eae3a22c848201724c932213b.png)

执行计算机主要计算任务的 CPU。

由于 CPU 产生热量，CPU 通常被散热器覆盖，这就是为什么我们在这个渲染中看不到它。通常，CPU 看起来像一个底部有许多针脚的金属方块。

![英特尔 Xeon CPU 的图片。来源，由英特尔的使用条款授权。](img/e2d9ac1660e8c4e53b92a92dd1fced56.png)

一张英特尔 Xeon CPU 的图片。[来源](https://www.intel.com/content/www/us/en/newsroom/news/4th-gen-xeon-scalable-processors-max-series-cpus-gpus.html#gs.6oqtcz)，由[英特尔的使用条款](https://www.intel.com/content/www/us/en/legal/terms-of-use.html)授权。

RAM 非常靠近 CPU，它代表“随机存取存储器”。RAM 是 CPU 的工作内存，旨在允许快速访问相关信息。

![存储与 CPU 相关的信息的 RAM。](img/a69c1cc7a13d53c823b3119417f27a08.png)

RAM，它存储与 CPU 相关的信息。

许多计算机的另一个流行组件，也是本文的主题，是 GPU，或称为“图形处理单元”。在接下来的章节中，我们将详细介绍 GPU 的功能，但到目前为止，只需知道 GPU 旨在帮助 CPU 在特定类型的计算上即可。

![设计用于加速某些计算的 GPU。](img/c693e600e68dea28fed1dbbd9cdf727f.png)

设计用于加速某些计算的 GPU。

游戏爱好者喜欢他们的 GPU，所以这个组件被放在最前面；使用扁平电缆将卡与主板连接。

![示例中连接 GPU 到主板的扁平电缆。](img/d36e177110e8c56724dfbc8c8dbe8536.png)

示例中连接 GPU 到主板的扁平电缆。

与消费硬件领域的许多产品一样，这纯粹是美观问题。在企业环境中，GPU 会尽可能靠近其他组件，因此它可能直接安装到 PCI-E 端口上。

PCI-E，或称为“外围组件互连扩展”，是许多主板上的端口集合，允许 CPU 与外部设备通信。PCI-E 最常见的使用是连接 GPU，但 PCI-E 是一个灵活的接口；允许将存储设备、专用卡和其他设备连接到计算机。

![PCI-E 总线](img/37dbf4e6153b770dd7d1510d9e80037c.png)

PCI-E 总线

在许多方面，PCI-E 总线上的组件是计算机核心的“附加组件”。CPU 和 RAM 对于计算机的运行至关重要，而像 GPU 这样的设备则像是 CPU 可以激活以执行特定任务的工具。这种概念甚至在编程的最低级别仍然适用。因此，CPU 和 RAM 通常被称为“主机”，而 GPU 则被称为“设备”。

![CPU 和 RAM 是计算机的基本组件，有时统称为主机。CPU 可以调用 GPU 来协助某些任务，有时也称为设备。](img/4e8d8bac28dfe39b9216d083916ecfa8.png)

CPU 和 RAM 是计算机的基本组件，有时它们被统称为主机。CPU 可以调用 GPU 来协助完成一些任务，有时 GPU 也被称为设备。

结构上，如果我们移除 GPU 的外壳并检查其内部工作原理，我们会发现 GPU 在某种程度上类似于主机（CPU 和 RAM）。

![如果我们从 GPU 中移除风扇组件和散热器，我们可以看到 GPU 的底层结构。模型标题为“RTX 3060 TI Zotac Twin Edge OC (GPU Model)”由 ramyissa 创建。来源。](img/72469e2a2cd9091786d49e193d450727.png)

如果我们从 GPU 中移除风扇组件和散热器，我们可以看到 GPU 的底层结构。模型标题为“RTX 3060 TI Zotac Twin Edge OC (GPU Model)”由 ramyissa 创建。[来源](https://skfb.ly/oRRpF)。

到目前为止，澄清我们的定义是有意义的。虽然整个显卡通常被称为 GPU，但实际上 GPU 这个术语指的是显卡内部的处理器单元。

![虽然整个显卡的组装通常被称为 GPU，但实际上显卡的主要处理单元是 GPU。](img/8a985274b61c8810de4b605c37df9d2c.png)

虽然整个显卡的组装通常被称为 GPU，但实际上显卡的主要处理单元是 GPU。

除了 GPU 之外，显卡还有其他主要组件，如 vRAM，它是显卡的 CPU RAM 的等价物。

![显卡内部的 VRAM。](img/1bc6e704203bf71eaccd7f96d72e38c7.png)

显卡内部的 VRAM。

因此，我们得出本节的主要结论：设备（显卡）有一个处理单元和内存。主机（CPU 和 RAM）有一个处理单元和内存。**设备和主机都有独立工作的必要资源**。构建使用设备和主机的低级应用程序需要编程两个协作工作的实体。

可能会自然地出现一个问题：“如果设备和主机如此相似，只是一个计算模块和一些内存，为什么我们需要两者？”

## 为什么 GPU 在 AI 中很重要

要理解 GPU 的存在原因，首先更深入地了解 CPU 是有帮助的。我将快速浏览这一部分，但如果您想深入了解，我在另一篇文章中详细介绍了这些概念：

> [**Groq，以及 AI 的硬件——直观且全面解释**](https://towardsdatascience.com/groq-intuitively-and-exhaustively-explained-01e3fcd727ab)

CPU 由“核心”组成。核心是一个电路，设计用来非常快速地执行基本的数学运算。虽然简单，但核心可以执行的基本数学运算非常基础，结合许多这些简单的计算可以产生几乎任何可以想象到的数学运算。

现代 CPU 有多个这样的核心，这样 CPU 就可以同时处理多个任务。CPU 还具有不同类型的内存（称为缓存），其设计目的是加快 CPU 的速度。

![现代 CPU 的主要组件的框图。拥有多个核心使得现代计算机可以同时处理多个任务。](img/dbbb289e0ace3f9027bfb7463d363d24.png)

现代 CPU 的主要组件的框图。拥有多个核心使得现代计算机可以同时处理多个任务。

CPU 整个理念是尽可能快地运行程序，这可以被视为一系列操作。虽然 CPU 可以并行处理（称为多线程），但 CPU 的主要焦点是在连续计算中尽可能快。因此，CPU 的每个核心都设计为尽可能快地执行每个操作。

![](img/bc72fa1065dff27efca1cafbfbe6048d.png)![这正是 CPU 设计师试图实现的目标。其理念是通过尽可能快地运行程序中的任务来使程序更快。来自我的关于 AI 硬件的文章。](img/9180891c8d5d84b71ee05e6368b6c54a.png)

这正是 CPU 设计师试图实现的目标。其理念是通过尽可能快地运行程序中的任务来使程序更快。来自我的关于 [AI 硬件](https://medium.com/towards-data-science/groq-intuitively-and-exhaustively-explained-01e3fcd727ab) 的文章。

这种方法对于许多应用至关重要。有些计算必须一个接一个地完成，而加快这些计算的唯一方法就是尽可能快地完成每一步。然而，有些应用可以被并行化。

![CPU 通过使单个任务快速来使事物变得快速。GPU 通过并行执行任务来使事物变得快速。来自我的关于 AI 硬件的文章。](img/89ee9eef116a6362e87bc4f0d312d435.png)

CPU 通过使单个任务快速来使事物变得快速。GPU 通过并行执行任务来使事物变得快速。来自我的关于 [AI 硬件](https://medium.com/towards-data-science/groq-intuitively-and-exhaustively-explained-01e3fcd727ab) 的文章。

GPU 的理念不是优化单个计算，而是优化批量运行多个计算。一般来说，GPU 在特定计算上的速度远慢于 CPU，因此只有在有足够可以并行运行的计算时，GPU 才能真正发光发热。然而，当应用于正确的问题时，GPU 可以比 CPU 快 100 倍甚至 1000 倍。

![CPU 可以非常快速地完成单个计算，而 GPU 可以并行完成更多计算，但速度较慢。最终，GPU 可以完成更多的计算，但你必须等待它们完成。来自我的关于 AI 硬件的文章](img/f369ff58484c97b6c13dfb5add227ea1.png)

CPU 能够非常快速地完成单个计算，而 GPU 则能够在并行中完成更多的计算，但速度较慢。最终，GPU 可以完成更多的计算，但你必须等待它们完成。来自我关于[AI 硬件](https://medium.com/towards-data-science/groq-intuitively-and-exhaustively-explained-01e3fcd727ab)的文章

在关注并行计算方面，GPU 与 CPU 有两个核心差异：

1.  GPU 的核心数量比 CPU 多，但这些核心的能力较弱。这意味着 GPU 可以同时进行更多的计算，但这些计算通常速度较慢。

1.  GPU 被设置为允许使用 SIMD，即“单指令多数据”。基本上，一个控制电路控制 GPU 内的多个核心。

![CPU 和 GPU 的概念图。两者之间有许多相似之处，但在关注单个操作速度与并行性方面，对性能产生了重大影响。来自我关于 AI 硬件的文章](img/326733effdc98af6ad94ba8a97e4b396.png)

CPU 和 GPU 的概念图。两者之间有许多相似之处，但在关注单个操作速度与并行性方面，对性能产生了重大影响。来自我关于[AI 硬件](https://medium.com/towards-data-science/groq-intuitively-and-exhaustively-explained-01e3fcd727ab)的文章

原本 GPU 是为了渲染视频游戏中的图形而创建的，但随后其受欢迎程度急剧上升，从而推高了英伟达的估值。

![英伟达股价，来源。](img/c2432f747083d77a2d301c43da9e9b5d.png)

英伟达股价，[来源](https://www.google.com/search?q=NVIDIA+stock&oq=NVIDIA+stock&gs_lcrp=EgZjaHJvbWUyFQgAEEUYORiDARiRAhixAxiABBiKBTITCAEQABiDARiRAhixAxiABBiKBTITCAIQABiDARiRAhixAxiABBiKBTIQCAMQABiDARixAxiABDINCAcQABiDARixAxiABNIBCDIxODJqMGoxqAIAsAIA&sourceid=chrome&ie=UTF-8#cso=chart-annotations-carousel:444)。

这种爆炸性成功的理由很大程度上是因为一个偶然的巧合。事实上，除了图形之外，还有很多其他可以用 GPU 完成的有用事情。例如，AI 模型是 GPU 的完美用例，因为 AI 基本上是一系列简单且相对独立的计算。

![AI 模型简化的概念图。即使在这样一个简单的模型中，计算输出的 31 个顺序操作可以分解为 9 个并行步骤，理论上使模型运行速度快 2.4 倍。在实际应用中，当在 GPU 上运行时，真实的 AI 模型可以观察到 100 倍、1000 倍甚至更高的速度提升。来自 Groq 的文章](img/db5723ff7519dcd197418c4903217b6b.png)

人工智能模型的概念图简化。即使在这样一个简单的模型中，计算输出的 31 个顺序操作可以被分解成 9 个并行步骤，从理论上讲，使模型运行速度快 2.4 倍。在 GPU 上运行时，真实的 AI 模型可以看到 100 倍、1000 倍甚至更高的加速。参见我的关于[Groq](https://towardsdatascience.com/groq-intuitively-and-exhaustively-explained-01e3fcd727ab)的文章。

好的，所以我们理解了计算机的核心组件，也理解了为什么 GPU 在人工智能中很有用。让我们开始了解如何让 GPU 做事情。

## CUDA 简介

完整的代码可以在[这里](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/CUDA_cheet_sheet.ipynb)找到。

CUDA，或“计算统一设备架构”，是 NVIDIA 的并行计算平台。CUDA 本质上是一套构建在 CPU 上运行的应用程序的工具，并且可以与 GPU 接口进行并行数学运算。

运行 CUDA 最流行的语言可能是 C++，所以我们将使用它。不过，不用担心，我是一名主要使用 Python 的数据科学家，所以这篇文章中的 C++应该相当容易理解（并且希望不会成为资深 C++开发者的评判对象）。

我将使用 Google Colab 作为我的开发环境。有一个方便的 Jupyter 扩展，可以编译和运行 CUDA 代码，就像它是一个普通的代码块一样。这使得 Jupyter 能够连接到`nvcc`，NVIDIA 的 CUDA 编译器。幸运的是，对于 Google Colab 来说，`nvcc`已经设置好了，所以我们只需要安装和加载这个扩展。

```py
!pip install nvcc4jupyter
```

```py
%load_ext nvcc4jupyter
```

使用`nvcc4jupyter`，我们可以在单元块的顶部添加`%%cuda`来运行一段 CUDA 代码，就像运行一个普通的 Python 代码块一样：

```py
%%cuda

//we'll cover what all this stuff means soon
#include <stdio.h>

__global__ void hello(){
    printf("Hello from block: %u, thread: %un", blockIdx.x, threadIdx.x);
}

__host__ int main(){
    hello<<<2, 2>>>();
    cudaDeviceSynchronize();
}
```

![运行带有 %%cuda 的单元块的结果](img/e473fabf7a9817cd9ff99a01ef8885b8.png)

运行带有 %%cuda 的单元块的结果

在文章的一半左右，我们将采用一种稍微不同的方法来启动 CUDA，这样我们就可以在更复杂的项目上工作，但到目前为止，我们可以使用这种方法来探索 CUDA 是如何工作的。

### CUDA 内核和启动配置

CUDA 的第一个基本思想是内核。基本上，CUDA 内核是一个在 GPU 上并行运行多次的函数。在 CUDA 中，我们使用`__global__`关键字在函数定义之前定义内核。我们还可以使用`__host__`关键字定义在 CPU 上运行的代码。

```py
%%cuda
#include <stdio.h>

//this runs on the GPU because it's __global__
__global__ void hello(){
    printf("Hello from block: %u, thread: %un", blockIdx.x, threadIdx.x);
}

//this runs on the CPU because it's __host__
__host__ int main(){
    hello<<<2, 2>>>();
    cudaDeviceSynchronize();
}
```

因为这是 C++，所以首先执行的是`main`函数，它恰好位于 CPU（即主机）上。然后，在 CPU 上，首先被调用的代码行是`hello<<<2, 2>>>();`。这被称为启动配置，它将在 GPU 上启动 CUDA 内核`hello`。

在 CUDA 中，并行作业被组织成“线程”，其中线程是程序的一部分，可以在并行中工作。你可以在 GPU 上启动多个线程，它们可以一起工作来完成某些任务。

![多线程允许你将一个大任务分解成许多更小的、并行的任务。](img/456abf553b15f035603093d7247a4c94.png)

多线程允许你将一个大任务分解成许多更小的、并行的任务。

这些线程存在于一个称为“线程块”的东西中。在现代 GPU 上，每个线程块可以有 1024 个线程。同一线程块中的线程在 vRAM（GPU 的 RAM 等价物）中共享相同的地址空间，因此它们能够协作地在相同的数据上工作。

![线程块允许线程在相同的共享内存上协作工作](img/c669bcc39a675da593b2b6af4b212236.png)

线程块允许线程在相同的共享内存上协作工作

虽然每个块中只能有 1024 个线程，但你可以在 GPU 上排队许多线程块。

![可以在 GPU 上排队和准备执行大量线程块](img/a55da31f54b0c2e446af0e2a4b6c7332.png)

可以在 GPU 上排队和准备执行大量线程块

大多数 GPU 都有资源同时执行多个线程块。一个 GPU 可能一次只能执行两个线程块，而另一个可能能够执行八个。这意味着相同的 CUDA 代码可以同时利用大和小 GPU。

![一个示例，展示了小 GPU 和大型 GPU 在同一任务上工作。](img/19519e1224df94ac2ea570c50fa2b23e.png)

一个示例，展示了小 GPU 和大型 GPU 在同一任务上工作。

我们使用我们的启动配置来定义我们将使用多少线程和线程块。在三个尖括号`<<< >>>`内，我们指定线程块的数量作为第一个参数，每个块中的线程数作为第二个参数。

```py
%%cuda
#include <stdio.h>

__global__ void hello(){
    printf("Hello from block: %u, thread: %un", blockIdx.x, threadIdx.x);
}

__host__ int main(){
    //Launching out kernel across three thread blocks,
    //each consisting of two threads
    hello<<<3, 2>>>();
    cudaDeviceSynchronize();
}
```

![注意：因为这些操作是并行执行的，所以无法保证哪个会先完成。](img/fbe03701b7625acd80b3ea33ec0ba5df.png)

注意：因为这些操作是并行执行的，所以无法保证哪个会先完成。

因为内核在 GPU 上运行，为了将打印结果从 GPU 传回 CPU 以便在 jupyter 中显示，我使用`cudaDeviceSynchronize`等待 GPU 上的所有线程完成，这允许打印输出从设备传播到主机。

当你运行一个内核时，CUDA 会自动创建一些有用的变量。其中两个非常重要的变量是`blockIdx`和`threadIdx`。你可以使用这些变量来了解当前正在运行的哪个块和哪个线程。

线程块可以在最多三个维度上组织线程，而块本身也可以在最多三个维度上组织，这意味着`blockIdx`和`threadIdx`有`x`、`y`和`z`属性。

```py
%%cuda
#include <stdio.h>

__global__ void hello() {
    printf("Hello from block: (%u, %u, %u), thread: (%u, %u, %u)n", 
           blockIdx.x, blockIdx.y, blockIdx.z, 
           threadIdx.x, threadIdx.y, threadIdx.z);
}

int main() {
    // Define the dimensions of the grid and blocks
    dim3 gridDim(2, 2, 2);   // 2x2x2 grid of blocks
    dim3 blockDim(2, 2, 2);  // 2x2x2 grid of threads per block

    // Launch the kernel
    hello<<<gridDim, blockDim>>>();

    // Wait for GPU to finish before accessing on host
    cudaDeviceSynchronize();

    return 0;
}
```

![](img/0d5d73adb1436b0d6ec18e123e3ed040.png)

换句话说，CUDA 允许你在最多三个维度上构建计算网格，并通过`blockIdx`和`threadIdx`通知线程它在网格中的位置。我们将在未来的章节中更深入地探讨这个概念。

### 主机和设备之间的通信

要将数据发送到 GPU，我们首先可以使用`cudaMalloc`在 vRAM 中预留一些空间，我们可以使用`cudaMemcpy`在 RAM 和 vRAM 之间复制数据，当我们在 GPU 上完成时，我们可以使用`cudaFree`让 GPU 知道我们不再需要 vRAM 中的数据。数据已发送到 vRAM 后，我们可以在该数据上运行内核，然后将结果复制回 RAM，从而有效地使用 GPU 进行数学运算。

让我们探索这个将两个值发送到 GPU 的代码，使用 GPU 将这两个数字相加，然后将结果返回到 RAM 并打印结果。

```py
%%cuda
#include <iostream>
#include <cuda.h>

using namespace std;

// Defining the kernel
__global__ void addIntsCUDA(int *a, int *b) {
    a[0] += b[0];
}

// Running main on host, which triggers the kernel
int main() {
    // Host values
    int a = 1, b = 2;

    //printing expression
    cout << a << " + " << b <<" = ";

    // Device pointers (GPU)
    int *d_a, *d_b;

    // Allocating memory on the device (GPU)
    cudaMalloc(&amp;d_a, sizeof(int));
    cudaMalloc(&amp;d_b, sizeof(int));

    // Copying values from the host (CPU RAM) to the device (GPU)
    cudaMemcpy(d_a, &amp;a, sizeof(int), cudaMemcpyHostToDevice);
    cudaMemcpy(d_b, &amp;b, sizeof(int), cudaMemcpyHostToDevice);

    // Calling the kernel to add the two values at the two pointer locations.
    addIntsCUDA<<<1, 1>>>(d_a, d_b);

    // The addition function overwrites the a pointer with the sum. Thus
    // this copies the result.
    cudaMemcpy(&amp;a, d_a, sizeof(int), cudaMemcpyDeviceToHost);

    //printing result
    cout << a << endl;

    //freeing memory.
    cudaFree(d_a);
    cudaFree(d_b);

    return 0;
}
```

![上述代码的结果。a 和 b 的值被复制到 vRAM 中，GPU 计算总和并将结果写入 vRAM，然后总和被复制回 RAM。](img/3e2b65dbd7ba15c31b4bf320165533f5.png)

上述代码的结果。a 和 b 的值被复制到 vRAM 中，GPU 计算总和并将结果写入 vRAM，然后总和被复制回 RAM。

对于那些不熟悉 C++的人来说，像`*`和`&`这样的符号可能让你感到困惑。这些都与指针有关。基本上，你可以把 RAM 和 vRAM 都想象成一大堆值的数组。当代码`int a = 1, b = 2;`在 CPU 上触发时，RAM 中会分配两个位置来存储这两个值。

![当 a 和 b 被创建时，RAM 中为每个变量预留了一些位置。](img/0e4023f2587b3e8a4ecf554675634fcf.png)

当 a 和 b 被创建时，RAM 中为每个变量预留了一些位置。

这些值中的每一个都有一个地址。当我们调用`&a`或`&b`时，我们得到的是这些值的地址，而不是值本身。

![使用`&`获取值的地址](img/2dd0e2f8aa290445ea3790dd3cff14e7.png)

使用`&`获取值的地址

如果你想要跟踪一个地址作为变量，你可以使用`*`创建一个称为指针的东西。指针是内存中的数据，它指向内存中的其他数据。例如，如果我们运行了代码`int *pointer_to_a = &a`，我们就会在内存中创建一个位置，该位置保存与`a`对应的内存位置。

![为了演示目的，创建一个指向 a 的指针的结果。](img/4cf6317e9e87195cd58ca67a82f39926.png)

为了演示目的，创建一个指向 a 的指针的结果。

这种指向内存中数据的想法在底层计算中至关重要，因此也在 CUDA 中至关重要。因为我们处理的是两个独立的系统（设备和主机），所以我们通常创建指针，这些指针在两个内存空间之间进行指向。

在这个例子中，在我们创建整数之后，我们创建了两个指针

```py
// Device pointers (GPU)
int *d_a, *d_b;
```

这些是 CPU RAM 上的指针，最初没有值，但它们以`d_`命名，因为这些指针将存储 GPU vRAM 上数据的地址。

![此时 RAM 的概念图。在 RAM 上定义了两个空指针。](img/687d1f35feafbe05332b53b775ef883c.png)

此时 RAM 的概念图。在 RAM 上定义了两个空指针。

在这一点之后，我们调用`cudaMalloc`，它是设计用来在 GPU 的 vRAM 上分配一些内存空间的。

```py
// Allocating memory on the device (GPU)
cudaMalloc(&amp;d_a, sizeof(int));
cudaMalloc(&amp;d_b, sizeof(int));
```

![运行 cudaMalloc 对 vRAM 的影响](img/d54c0c4a746e7118b071b4ea533e7c13.png)

运行 cudaMalloc 对 vRAM 的影响

然而，为了实际使用这些内存位置，主机（CPU/RAM）需要知道它们。这就是为什么我们将`&d_a`和`&d_b`传递给`cudaMalloc`，我们正在告诉`cudaMalloc`在哪里存储新的 vRAM 分配在 RAM 上的原因。

![运行 cudaMalloc 对 vRAM 和 RAM 的影响](img/1c6607b76cf945b8546904ef8905609b.png)

运行 cudaMalloc 对 vRAM 和 RAM 的影响

因此，通过运行`cudaMalloc`，我们现在在 vRAM 上分配了空间，同时在 RAM 上有指针告诉我们这些空间在 vRAM 上的位置。

我们可以使用以下代码将`a`和`b`的值复制到 vRAM

```py
// Copying values from the host (CPU RAM) to the device (GPU)
cudaMemcpy(d_a, &amp;a, sizeof(int), cudaMemcpyHostToDevice);
cudaMemcpy(d_b, &amp;b, sizeof(int), cudaMemcpyHostToDevice);
```

这段代码告诉`cudaMemcpy`我们希望数据存储的位置（`d_a`和`d_b`）以及我们想要复制的数据的位置（`&a`和`&b`），以及我们是将数据从主机复制到设备还是相反。这导致`a`和`b`的值被复制到设备上。

![图片](img/ca0708050422058b0576ddb2fa1c01f0.png)

然后，当我们启动内核时，我们可以传递内核`d_a`和`d_b`，这样内核就知道哪些 vRAM 上的值需要被修改。

```py
// Calling the kernel to add the two values at the two pointer locations.
addIntsCUDA<<<1, 1>>>(d_a, d_b);
```

`addsIntsCUDA`在 GPU 上运行，它接受指针并将`b`中的值加到`a`中的值上

```py
// Defining the kernel
__global__ void addIntsCUDA(int *a, int *b) {
    a[0] += b[0];
}
```

![运行内核的结果](img/1b752bbad1ba9ce6fef2356427c38c33.png)

运行内核的结果

`d_a`指向的值随后被复制回 RAM，然后打印其值，从而打印出最终结果。

```py
// The addition function overwrites the a pointer with the sum. Thus
// this copies the result.
cudaMemcpy(&amp;a, d_a, sizeof(int), cudaMemcpyDeviceToHost);

//printing result
cout << a << endl;
```

![此时内存的状态。](img/bcc8b4ffe4834615780c3ddf8c6d3809.png)

此时内存的状态。

GPU 不知道 CPU 的程序即将结束，所以 GPU 上的值将一直保留，直到应用程序完成。对于这个小问题这并不重要，但如果你要重复 1 和 2 十亿次，你可能不希望一亿个 1 和 2 占用你的 vRAM 空间。因此，我们调用`cudaFree`来释放内存。

```py
//freeing memory.
cudaFree(d_a);
cudaFree(d_b);
```

![释放内存中两个空间后的 vRAM。](img/80d9258ef86665d157ebc6c67f074db4.png)

释放内存中两个空间后的 vRAM。

显然，这不是将两个数字相加的最有效方法，但我希望这能给你一个关于数据如何在 RAM 和 vRAM 之间传递的思路。在我们深入构建 AI 模型之前，我认为回顾一个稍微更高级的例子可能是有用的，这样我们才能真正感受到 CUDA 的掌握程度。

## 在 GPU 上并行化 CPU 程序

在前面的章节中，我们介绍了如何启动内核以及如何在主机和设备之间传输数据。让我们使用这些概念来并行化一个为 CPU 编写的程序。

下面是一个暴力实现，它尝试在点集的每个 3D 点中找到最近的另一个点。最终结果应该是一个列表，其中列表中的`i`位置的值应该是与`i`点最近的点的索引。所以，如果有三个点，点 1 最接近点 3，点 2 最接近点 3，点 3 最接近点 2，输出将看起来像`[3, 3, 2]`。以下是 CPU 上的实现：

```py
%%cuda
#include <iostream>
#include <ctime>
#include <cuda.h>
#include <cuda_runtime.h>
#include <device_launch_parameters.h>

using namespace std;

//brute force approach to finding which point
void findClosestCPU(float3* points, int* indices, int count) {
    // Base case, if there's 1 point don't do anything
    if(count <=1) return;
    // Loop through every point
    for (int curPoint = 0; curPoint < count; curPoint++) {
        // set as close to the largest float possible
        float distToClosest = 3.4028238f ;
        // See how far it is from every other point
        for (int i = 0; i < count; i++) {
            // Don't check distance to itself
            if(i == curPoint) continue;
            float dist_sqr = (points[curPoint].x - points[i].x) *
                (points[curPoint].x - points[i].x) +
                (points[curPoint].y - points[i].y) *
                (points[curPoint].y - points[i].y) +
                (points[curPoint].z - points[i].z) *
                (points[curPoint].z - points[i].z);
            if(dist_sqr < distToClosest) {
                distToClosest = dist_sqr;
                indices[curPoint] = i;
            }
        }
    }
}

int main(){

    //defining parameters
    const int count = 10000;
    int* indexOfClosest = new int[count];
    float3* points = new float3[count];

    //defining random points
    for (int i = 0; i < count; i++){
        points[i].x = (float)(((rand()%10000))-5000);
        points[i].y = (float)(((rand()%10000))-5000);
        points[i].z = (float)(((rand()%10000))-5000);
    }

    long fastest = 1000000000;

    cout << "running brute force nearest neighbor on the CPU..."<<endl;
    for (int i = 0; i <= 10; i++){
        long start = clock();
        findClosestCPU(points, indexOfClosest, count);
        double duration = ( clock() - start ) / (double) CLOCKS_PER_SEC;
        cout << "test " << i << " took " << duration << " seconds" <<endl;
    }

    return 0;
}
```

![在 CPU 上运行多次迭代](img/646011e59170587394adc3c1f9b788c6.png)

在 CPU 上运行多次迭代

为了在 GPU 上并行化此代码，我们需要在 vRAM 上获取这些点，然后在 GPU 上作为内核启动`findClosest`。

这是 GPU 上的并行化版本，让我们来了解一下：

```py
%%cuda
#include <iostream>
#include <ctime>
#include <cuda.h>
#include <cuda_runtime.h>
#include <device_launch_parameters.h>

using namespace std;

// Brute force implementation, parallelized on the GPU
__global__ void findClosestGPU(float3* points, int* indices, int count) {
    if (count <= 1) return;
    int idx = threadIdx.x + blockIdx.x * blockDim.x;
    if (idx < count) {
        float3 thisPoint = points[idx];
        float smallestSoFar = 3.40282e38f;

        for (int i = 0; i < count; i++) {
            if (i == idx) continue;

            float dist_sqr = (thisPoint.x - points[i].x) *
                             (thisPoint.x - points[i].x) +
                             (thisPoint.y - points[i].y) *
                             (thisPoint.y - points[i].y) +
                             (thisPoint.z - points[i].z) *
                             (thisPoint.z - points[i].z);
            if (dist_sqr < smallestSoFar) {
                smallestSoFar = dist_sqr;
                indices[idx] = i;
            }
        }
    }
}

int main() {
    // Defining parameters
    const int count = 10000;
    int* h_indexOfClosest = new int[count];
    float3* h_points = new float3[count];

    // Defining random points
    for (int i = 0; i < count; i++) {
        h_points[i].x = (float)(((rand() % 10000)) - 5000);
        h_points[i].y = (float)(((rand() % 10000)) - 5000);
        h_points[i].z = (float)(((rand() % 10000)) - 5000);
    }

    // Device pointers
    int* d_indexOfClosest;
    float3* d_points;

    // Allocating memory on the device
    cudaMalloc(&amp;d_indexOfClosest, sizeof(int) * count);
    cudaMalloc(&amp;d_points, sizeof(float3) * count);

    // Copying values from the host to the device
    cudaMemcpy(d_points, h_points, sizeof(float3) * count, cudaMemcpyHostToDevice);

    int threads_per_block = 64;
    cout << "Running brute force nearest neighbor on the GPU..." << endl;
    for (int i = 1; i <= 10; i++) {
        long start = clock();

        findClosestGPU<<<(count / threads_per_block) + 1, threads_per_block>>>(d_points, d_indexOfClosest, count);
        cudaDeviceSynchronize();

        // Copying results from the device to the host
        cudaMemcpy(h_indexOfClosest, d_indexOfClosest, sizeof(int) * count, cudaMemcpyDeviceToHost);

        double duration = (clock() - start) / (double)CLOCKS_PER_SEC;
        cout << "Test " << i << " took " << duration << " seconds" << endl;
    }

    // Freeing device memory
    cudaFree(d_indexOfClosest);
    cudaFree(d_points);

    // Freeing host memory
    delete[] h_indexOfClosest;
    delete[] h_points;

    return 0;
}
```

![在 GPU 上运行多次迭代。注意这些时间比在 CPU 上快几个数量级。](img/b93238030b1064af69417f312bf0b0bf.png)

在 GPU 上运行多次迭代。注意，这些时间比在 CPU 上快几个数量级。

它开始与 CPU 方法相同，我们创建了一堆随机点，我们需要对这些点进行排序。

```py
//defining parameters
const int count = 10000;
int* d_indexOfClosest = new int[count];
float3* d_points = new float3[count];

//defining random points
for (int i = 0; i < count; i++){
    d_points[i].x = (float)(((rand()%10000))-5000);
    d_points[i].y = (float)(((rand()%10000))-5000);
    d_points[i].z = (float)(((rand()%10000))-5000);
}
```

然后在 vRAM 上为点分配一些空间，以及存储我们的结果的地方。

```py
// Device pointers
int* d_indexOfClosest;
float3* d_points;

// Allocating memory on the device
cudaMalloc(&amp;d_indexOfClosest, sizeof(int) * count);
cudaMalloc(&amp;d_points, sizeof(float3) * count);
```

我们将点从 RAM 复制到 vRAM

```py
// Copying values from the host to the device
cudaMemcpy(d_points, h_points, sizeof(float3) * count, cudaMemcpyHostToDevice);
```

然后我们运行内核

```py
findClosestGPU<<<(count / threads_per_block) + 1, threads_per_block>>>(d_points, d_indexOfClosest, count);
```

内核本身只需要进行一些修改，就可以将其从 CPU 转换为 GPU。

```py
// Brute force implementation, parallelized on the GPU
__global__ void findClosestGPU(float3* points, int* indices, int count) {
    if (count <= 1) return;
    int idx = threadIdx.x + blockIdx.x * blockDim.x;
    if (idx < count) {
        float3 thisPoint = points[idx];
        float smallestSoFar = 3.40282e38f;

        for (int i = 0; i < count; i++) {
            if (i == idx) continue;

            float dist_sqr = (thisPoint.x - points[i].x) *
                             (thisPoint.x - points[i].x) +
                             (thisPoint.y - points[i].y) *
                             (thisPoint.y - points[i].y) +
                             (thisPoint.z - points[i].z) *
                             (thisPoint.z - points[i].z);
            if (dist_sqr < smallestSoFar) {
                smallestSoFar = dist_sqr;
                indices[idx] = i;
            }
        }
    }
}
```

首先，我们可以为每个线程分配一个单独的点，指定为`idx`。我们可以通过本质上计算当前正在执行的所有线程块中的哪个线程来实现这一点。

```py
int idx = threadIdx.x + blockIdx.x * blockDim.x;
```

我们可以使用这个唯一的 ID 将每个线程分配到特定的点。因此，线程`0`负责找到与点`0`最近的点，线程`50`找到与点`50`最近的点，等等。

通常会有太多的线程，因为可能没有足够的点来填满最后一个线程块，所以我们只评估有效的`idx`值

```py
int idx = threadIdx.x + blockIdx.x * blockDim.x;
if (idx < count) {
  ...
```

其余部分基本上相同，只是指针现在指向 vRAM 中的空间，而不是 RAM。

一旦内核执行完成，所有值都已更新，我们可以将它们复制回主机，然后对它们做任何我们想做的事情。

```py
// Copying results from the device to the host
cudaMemcpy(h_indexOfClosest, d_indexOfClosest, sizeof(int) * count, cudaMemcpyDeviceToHost);
```

就这样，我们在 GPU 上做了一些实实在在的工作。我们几乎准备好从头开始构建 AI 模型了，但首先，我想简要介绍一个超级重要的主题。

## NVIDIA 分析器

当在 CUDA 中实现复杂的并行化程序时，了解哪些类型的操作对性能影响最大是有用的。

我们可以在代码块的顶部调用`%%cuda`而不是`%% writefile findClosestGPU.cu`，将我们的 CUDA 代码块作为文本文件写入。然后我们可以使用`nvprof`来分析执行我们的 CUDA 代码的计算。

```py
!nvprof ./findClosestGPU.out
```

![nvprof 对我们 CUDA 代码的结果](img/9701542e90ad136ee055c6080779355b.png)

nvprof 对我们 CUDA 代码的结果

如所示，与内存相关的操作占据了该应用程序 99.19%的时间（`cudaMalloc`和`cudaDeviceSynchronize`）。我们不会在本教程中涉及优化，但一般来说，在进行 CUDA 编程时，大部分时间都花在优化内存和设备间通信上，而不是计算（这就是 Flash attention 如何通过 10 倍的速度提升尖端 AI）。

我们实际上不会在本教程的剩余部分使用分析器，但它是在实际构建自己的 CUDA 程序中的关键工具。现在，让我们在 CUDA 中从头开始构建人工智能。

![加入 IAEE](img/1a1947e4d9b5df0af55581c234f10d42.png)

[加入 IAEE](https://iaee.substack.com/)

## 定义“从头开始的人工智能”

当然，我不会出去开采硅来制作我自己的手工电脑芯片。在本教程中，我们将依赖许多现有的技术来实现人工智能。从硬核底层开发者的角度来看，CUDA 实际上是一个高级编程工具。然而，相对于大多数数据科学家在日常生活中所做的工作，我们基本上是从基础开始构建的。

要在 CUDA 中“从头开始”构建人工智能，我们将实现一些事情：

+   我们需要首先定义一些实用工具。我们将构建一个数据结构，帮助我们跟踪神经网络中数据的形状，我们将构建 CUDA 错误抽象以帮助我们进行调试，我们将构建矩阵抽象，并且我们将构建二元交叉熵。

+   一旦我们设置了所有实用工具，我们将构建一些构成模型本身的类。一个用于模型层的通用类，以及线性层、sigmoid 激活和 ReLU 激活的实现。

+   之后，我们将构建、训练和测试我们的模型。

如果听起来像很多工作，确实如此。但如果你是数据科学家，我认为你会发现从如此低级别查看这些实现对于概念理解非常有帮助，如果你是完全的新手数据科学家，不知道“ReLU”激活是什么，你即将学到很多。

在我们开始制作这些内容之前，我想简要讨论我们将如何编写这个功能。

完整的代码可以在[这里](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/NNInCUDA.ipynb)找到

## 本项目中 C++的结构

以前，我们在 Google Colab 的单元格块顶部使用`%%cuda`来运行 CUDA 代码。这是一个简单的方法，但这意味着我们需要在一个单元格块中运行所有代码。从现在开始，我们将使用单元格块来编写带有`%%writefile`魔法的文本文件，然后使用`nvcc`显式编译代码。

每当我们定义一些功能时，我们首先会定义一个头文件。这里是一个头文件的任意示例：

```py
%%writefile someClass.hh

// this is used so, if someClass gets imported multiple times across several
// documents, it only actually gets imported once.
#pragma once

class ClassWithFunctionality {
    // defining private things for internal use
private:
    // defining private data
    int someValue;
    int anotherValue;

    // defining private functions
    void privateFunction1();
    void privateFunction2();

    // defining things accessible outside the object
public:
    // defining public data
    int somePublicValue;
    int someOtherPublicValue;

    // defining public functions
    ClassWithFunctionality(int constructorInput);
    void doSomething1();
    void doSomething2();
};
```

如果你对这个不熟悉，不必过于担心。这是一个 C++的事情。我们定义一个头文件来基本上定义某个功能将具有的功能。然后，我们可以在相应的 CUDA 文件中实现这个功能：

```py
%%writefile someClass.cu

#include "someClass.hh"

// defining constructor
ClassWithFunctionality::ClassWithFunctionality(int constructorInput)
    : someValue(constructorInput), anotherValue(2), somePublicValue(3), someOtherPublicValue(4)
{}

void ClassWithFunctionality::doSomething1() {
    return;
}

void ClassWithFunctionality::doSomething2() {
    return;
}

void ClassWithFunctionality::privateFunction1() {
    return;
}

void ClassWithFunctionality::privateFunction2() {
    return;
}
```

如果你来自 Python 世界，你可能会觉得构造函数的语法有点奇怪。这使用了一种称为“初始化列表”的语法。基本上，这一行代码在创建类的实例时设置了所有东西的值。

```py
someValue(constructorInput), anotherValue(2), somePublicValue(3), someOtherPublicValue(4)
```

现在我们已经有了头文件和 CUDA 文件，但实际上我们无法运行它，因为没有`main`函数。这很有用，因为我们可以将它导入具有`main`函数的代码中（每个程序只能有一个），但这意味着我们需要迅速创建一个，以便我们可以测试我们的功能。

```py
%%writefile main.cu
#include <iostream>
#include "someClass.hh"

// testing SomeClass
int main(void) {
    ClassWithFunctionality example(3);
    std::cout << "it works!" << std::endl;
    return 0;
}
```

然后，为了实际运行这段代码，我们可以编译代码，运行它，将输出保存到文件中，然后使用以下代码块打印出文件。

```py
!nvcc someClass.cu main.cu -o outputFile.out
!./outputFile.out
```

![2c5e343855dc14dcf679b0f8465fd24a.png](img/2c5e343855dc14dcf679b0f8465fd24a.png)

现在我们已经解决了这个问题，我们可以定义我们的第一个功能。

## 工具 1：Shape

我们将要实现的 AI 将大量使用具有 2D 形状的矩阵。首先，我们可以定义一个名为`Shape`的数据结构，我们可以用它来跟踪 2D 大小。

```py
%%writefile shape.hh
#pragma once

struct Shape {
 size_t x, y;

 Shape(size_t x = 1, size_t y = 1);
};
```

```py
%%writefile shape.cu
#include "shape.hh"

Shape::Shape(size_t x, size_t y) :
 x(x), y(y)
{ }
```

```py
%%writefile main.cu
#include "shape.hh"
#include <iostream>
#include <stdio.h>

using namespace std;

//testing
int main( void ) {
    Shape shape = Shape(100, 200);
    cout << "shape x: " << shape.x << ", shape y: " << shape.y << endl;
}
```

```py
!nvcc shape.cu main.cu -o shape.out
!./shape.out
```

![0f215dfebe62ac220117c965b9a32557.png](img/0f215dfebe62ac220117c965b9a32557.png)

## 工具 2：NNException

如果 GPU 上出现问题，该问题可能需要一段时间才能传播回 CPU。这使得调试 CUDA 程序变得困难，因为错误可能会在奇怪的时间抛出。为了缓解这种情况，我们可以使用`cudaGetLastError()`来检查 GPU 上最近发生的错误。"NNException"是围绕`cudaGetLastError`构建的一个轻量级包装器，它允许我们在代码的任何地方检查 GPU 上是否有错误。

```py
%%writefile nn_exception.hh
#pragma once

#include <exception>
#include <iostream>

class NNException : std::exception {
private:
 const char* exception_message;

public:
 NNException(const char* exception_message) :
  exception_message(exception_message)
 { }

 virtual const char* what() const throw()
 {
  return exception_message;
 }

 static void throwIfDeviceErrorsOccurred(const char* exception_message) {
  cudaError_t error = cudaGetLastError();
  if (error != cudaSuccess) {
   std::cerr << error << ": " << exception_message;
   throw NNException(exception_message);
  }
 }
};
```

```py
%%writefile main.cu
//With error handling

#include "nn_exception.hh"
#include <cuda_runtime.h>

int main() {
    // Allocate memory on the GPU
    float* d_data;
    cudaError_t error = cudaMalloc((void**)&amp;d_data, 100 * sizeof(float));

    // Check for CUDA errors and throw an exception if any
    try {
        NNException::throwIfDeviceErrorsOccurred("Failed to allocate GPU memory");
    } catch (const NNException&amp; e) {
        std::cerr << "Caught NNException: " << e.what() << std::endl;
        return -1; // Return an error code
    }

    // Free the GPU memory
    error = cudaFree(d_data);

    // Check for CUDA errors again
    try {
        NNException::throwIfDeviceErrorsOccurred("Failed to free GPU memory");
    } catch (const NNException&amp; e) {
        std::cerr << "Caught NNException: " << e.what() << std::endl;
        return -1; // Return an error code
    }

    std::cout << "CUDA operations completed successfully" << std::endl;
    return 0; // Return success
}
```

```py
!nvcc main.cu shape.cu -o nnexception.out
!./nnexception.out
```

![703f9aecebb5245b4adb20ffe427ffc1.png](img/703f9aecebb5245b4adb20ffe427ffc1.png)

## 工具 3：Matrix

这个类抽象了一些设备与主机之间的通信，使得值矩阵可以轻松地在内存位置之间传递。它允许：

+   在 GPU 上为矩阵分配内存

+   在 CPU 上为矩阵分配内存

+   在 CPU 和 GPU 上为矩阵分配内存

+   如果尚未分配，则分配内存

+   将数据从 CPU RAM 复制到 GPU VRAM

+   将数据从 GPU VRAM 复制到 CPU RAM

+   重写以允许矩阵像数组一样索引

```py
%%writefile matrix.hh
#pragma once

#include "shape.hh"

#include <memory>

class Matrix {
private:
 bool device_allocated;
 bool host_allocated;

 void allocateCudaMemory();
 void allocateHostMemory();

public:
 Shape shape;

 std::shared_ptr<float> data_device;
 std::shared_ptr<float> data_host;

 Matrix(size_t x_dim = 1, size_t y_dim = 1);
 Matrix(Shape shape);

 void allocateMemory();
 void allocateMemoryIfNotAllocated(Shape shape);

 void copyHostToDevice();
 void copyDeviceToHost();

 float&amp; operator[](const int index);
 const float&amp; operator[](const int index) const;
};
```

```py
%%writefile matrix.cu
#include "matrix.hh"
#include "nn_exception.hh"

using namespace std;

Matrix::Matrix(size_t x_dim, size_t y_dim) :
 shape(x_dim, y_dim), data_device(nullptr), data_host(nullptr),
 device_allocated(false), host_allocated(false)
{ }

Matrix::Matrix(Shape shape) :
 Matrix(shape.x, shape.y)
{ }

void Matrix::allocateCudaMemory() {
 if (!device_allocated) {
  float* device_memory = nullptr;
  cudaMalloc(&amp;device_memory, shape.x * shape.y * sizeof(float));
  NNException::throwIfDeviceErrorsOccurred("Cannot allocate CUDA memory for Tensor3D.");
  data_device = std::shared_ptr<float>(device_memory,
            &amp;{ cudaFree(ptr); });
  device_allocated = true;
 }
}

void Matrix::allocateHostMemory() {
 if (!host_allocated) {
  data_host = std::shared_ptr<float>(new float[shape.x * shape.y],
             &amp;{ delete[] ptr; });
  host_allocated = true;
 }
}

void Matrix::allocateMemory() {
 allocateCudaMemory();
 allocateHostMemory();
}

void Matrix::allocateMemoryIfNotAllocated(Shape shape) {
 if (!device_allocated &amp;&amp; !host_allocated) {
  this->shape = shape;
  allocateMemory();
 }
}

void Matrix::copyHostToDevice() {
 if (device_allocated &amp;&amp; host_allocated) {
  cudaMemcpy(data_device.get(), data_host.get(), shape.x * shape.y * sizeof(float), cudaMemcpyHostToDevice);
  NNException::throwIfDeviceErrorsOccurred("Cannot copy host data to CUDA device.");
 }
 else {
  throw NNException("Cannot copy host data to not allocated memory on device.");
 }
}

void Matrix::copyDeviceToHost() {
 if (device_allocated &amp;&amp; host_allocated) {
  cudaMemcpy(data_host.get(), data_device.get(), shape.x * shape.y * sizeof(float), cudaMemcpyDeviceToHost);
  NNException::throwIfDeviceErrorsOccurred("Cannot copy device data to host.");
 }
 else {
  throw NNException("Cannot copy device data to not allocated memory on host.");
 }
}

float&amp; Matrix::operator[](const int index) {
 return data_host.get()[index];
}

const float&amp; Matrix::operator[](const int index) const {
 return data_host.get()[index];
}
```

```py
%%writefile main.cu
#include <iostream>
#include "matrix.hh"
#include "nn_exception.hh"

int main() {
    // Create a Matrix object with dimensions 10x10
    Matrix matrix(10, 10);

    // Allocate memory on both host and device
    matrix.allocateMemory();
    std::cout << "Memory allocated on host and device." << std::endl;

    // Initialize host data
    for (size_t i = 0; i < 100; ++i) {
        matrix[i] = static_cast<float>(i);
    }
    std::cout << "Host data initialized." << std::endl;

    // Copy data from host to device
    matrix.copyHostToDevice();
    std::cout << "Data copied from host to device." << std::endl;

    // Clear host data
    for (size_t i = 0; i < 100; ++i) {
        matrix[i] = 0.0f;
    }
    std::cout << "Host data cleared." << std::endl;

    // Copy data back from device to host
    matrix.copyDeviceToHost();
    std::cout << "Data copied from device to host." << std::endl;

    // Verify the data
    bool success = true;
    for (size_t i = 0; i < 100; ++i) {
        if (matrix[i] != static_cast<float>(i)) {
            success = false;
            break;
        }
    }

    if (success) {
        std::cout << "Test passed: Data verification successful." << std::endl;
    } else {
        std::cout << "Test failed: Data verification unsuccessful." << std::endl;
    }

    return 0;
}
```

```py
!nvcc main.cu matrix.cu shape.cu -o matrix.out
!./matrix.out
```

![0a0c60fdf588399f30bc25c75f6a8f11.png](img/0a0c60fdf588399f30bc25c75f6a8f11.png)

## 定义损失函数

现在我们达到了我们的第一个机器学习概念。

在这篇文章结束时，我们将在一个极其简单的问题上训练我们的 AI 模型。我们将在 2D 空间中创建一些随机点，如果这些点位于左下角或右上角象限，它们应该被分配一个标签`1`，如果它们位于右下角或左上角象限，它们应该有一个标签`0`。

![The modeling problem the model will be trying to solve.](img/0bee05ef83b7e77523aaba247c5257cb.png)

模型将要尝试解决的建模问题。

因此，我们将拟合我们的模型到一个“二元分类问题”上。给定一个点，我们希望模型输出两个值之一，`1` 或 `0`，给定一个二维向量。

为了训练我们的模型，我们需要实现一个叫做“损失函数”的东西。损失函数告诉模型它在输出预测时有多错误。想法是根据错误程度更新模型，使其在特定例子上更少错误。在查看许多点并更新模型以减少错误后，模型应该开始表现良好。

损失函数的一个重要特性是不仅要找出模型有多错误，还要知道哪些输出会更好。这是必要的，这样我们就可以找出如何更新模型参数以产生更好的输出。

我不会深入探讨这个损失函数的数学原理，我计划在另一篇文章中介绍。基本上，有一个叫做“二元交叉熵”的函数，给定一个二元预测，可以根据已知值计算这个预测有多错误。

![二元交叉熵，其中 y 是预测值（0–1）而 x 是真实值（0–1）。来自 PyTorch 文档。](img/c0a28288405d092620977d805890d051.png)

二元交叉熵，其中 y 是预测值（0–1）而 x 是真实值（0–1）。来自 [PyTorch 文档](https://pytorch.org/docs/stable/generated/torch.nn.BCELoss.html)。

关键的是，这个函数是“可微分的”，这意味着我们还可以计算增加我们的预测概率是否会得到更好的预测。我计划在另一篇文章中更详细地介绍这个数学原理，但到目前为止，我们可以假设这些方程，并在 GPU 上实现它们。

## CUDA 中的二元交叉熵

首先，我们可以查看我们的头文件，以了解需要什么。注意，有时“损失”也被称为“成本”，这就是为什么这个特定的函数被称为 BCECost。在机器学习中，“损失”和“成本”这两个术语可以互换，代表相同的概念。

```py
%%writefile bce_cost.hh
#pragma once
#include "matrix.hh"

class BCECost {
public:
 float cost(Matrix predictions, Matrix target);
 Matrix dCost(Matrix predictions, Matrix target, Matrix dY);
};
```

为了实现二元交叉熵建模，我们只需要实现两个函数：

+   一个用于计算给定输出列表的预测列表的损失（或成本）

+   一个用于计算损失导数。所以本质上是一个列表，“这个预测应该更大，这个预测应该更小”。

我们可以先实现每个函数作为一个可以在 GPU 上执行的内核，这样我们就可以并行化这个计算。这个内核计算损失：

```py
__global__ void binaryCrossEntropyCost(float* predictions, float* target,
                                       int size, float* cost) {
    int index = blockIdx.x * blockDim.x + threadIdx.x;

    if (index < size) {
        // Clamp predictions to avoid log(0)
        float pred = predictions[index];
        pred = fmaxf(fminf(pred, 1.0f - 1e-7), 1e-7);

        float partial_cost = target[index] * logf(pred)
                + (1.0f - target[index]) * logf(1.0f - pred);
        atomicAdd(cost, - partial_cost / size);
    }
}
```

以及这个内核计算损失的导数：

```py
__global__ void dBinaryCrossEntropyCost(float* predictions, float* target, float* dY,
                                        int size) {
    int index = blockIdx.x * blockDim.x + threadIdx.x;

    if (index < size) {
        // Clamp predictions to avoid division by zero
        float pred = predictions[index];
        pred = fmaxf(fminf(pred, 1.0f - 1e-7), 1e-7);

        dY[index] = -1.0 * (target[index] / pred - (1 - target[index]) / (1 - pred));
    }
}
```

这些内核都需要一个指向存储输出的指针，分别是 `float* cost` 和 `float* dY`。损失函数简单地将二元交叉熵函数应用于所有点，并将它们加在 `cost` 的位置。二元交叉熵函数的导数遍历所有点，并计算该点的导数，并存储在 `dY` 中，如果该值应该更高或更低。

这些内核实际上是通过 `BCECost` 类的 `cost` 和 `dCost` 方法调用的。

```py
//cost (or loss)
float BCECost::cost(Matrix predictions, Matrix target) {
 assert(predictions.shape.x == target.shape.x);

 float* cost;
 cudaMallocManaged(&amp;cost, sizeof(float));
 *cost = 0.0f;

 dim3 block_size(256);
 dim3 num_of_blocks((predictions.shape.x + block_size.x - 1) / block_size.x);
 binaryCrossEntropyCost<<<num_of_blocks, block_size>>>(predictions.data_device.get(),
                target.data_device.get(),
                predictions.shape.x, cost);
 cudaDeviceSynchronize();
 NNException::throwIfDeviceErrorsOccurred("Cannot compute binary cross entropy cost.");

 float cost_value = *cost;
 cudaFree(cost);

 return cost_value;
}

//derivative of cost (aka derivative of loss)
Matrix BCECost::dCost(Matrix predictions, Matrix target, Matrix dY) {
 assert(predictions.shape.x == target.shape.x);

 dim3 block_size(256);
 dim3 num_of_blocks((predictions.shape.x + block_size.x - 1) / block_size.x);
 dBinaryCrossEntropyCost<<<num_of_blocks, block_size>>>(predictions.data_device.get(),
                 target.data_device.get(),
                 dY.data_device.get(),
                 predictions.shape.x);
 NNException::throwIfDeviceErrorsOccurred("Cannot compute derivative for binary cross entropy.");

 return dY;
}
```

这两个函数在总体上表现相似，除了一个关键的区别。`cost` 创建自己的值并返回它，而 `dCost` 期望将输出 `dY` 作为输入并修改它。我们将在后面的章节中更深入地探讨为什么是这样。现在我们可以通过提供一些数据来玩转我们的损失函数。

```py
%%writefile main.cu
#include <iostream>
#include <vector>
#include "matrix.hh"
#include "bce_cost.hh"
#include "nn_exception.hh"

// Helper function to initialize a Matrix with data
void initializeMatrix(Matrix&amp; matrix, const std::vector<float>&amp; data) {
    for (size_t i = 0; i < data.size(); ++i) {
        matrix[i] = data[i];
    }
    matrix.copyHostToDevice();
}

int main() {
    // Define the size of the data
    const int size = 10;

    // Create predictions and target data
    std::vector<float> predictions_data = {0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 0.95};
    std::vector<float> target_data = {0, 0, 1, 0, 1, 0, 1, 1, 1, 0};

    // Create Matrix objects for predictions and targets
    Matrix predictions(size, 1);
    Matrix target(size, 1);
    predictions.allocateMemory();
    target.allocateMemory();

    // Initialize matrices with data
    initializeMatrix(predictions, predictions_data);
    initializeMatrix(target, target_data);

    // Compute the binary cross-entropy cost
    BCECost bce_cost;
    float cost_value = bce_cost.cost(predictions, target);
    std::cout << "Binary Cross-Entropy Cost: " << cost_value << std::endl;

    // Compute the gradient of the binary cross-entropy cost
    Matrix dY(size, 1);
    dY.allocateMemory();
    Matrix dCost_matrix = bce_cost.dCost(predictions, target, dY);
    dCost_matrix.copyDeviceToHost();

    // Print the gradient values
    std::cout << "Gradient of Binary Cross-Entropy Cost: ";
    for (int i = 0; i < size; ++i) {
        std::cout << dCost_matrix[i] << " ";
    }
    std::cout << std::endl;

    return 0;
}
```

```py
!nvcc main.cu matrix.cu shape.cu bce_cost.cu -o bce.out
!./bce.out
```

![note: 梯度是导数的另一种说法。](img/67fcb79f7cc36002659b4d79c1e59cf3.png)

note: 梯度是导数的另一种说法。

在这个测试中，我们给我们的损失函数提供了以下预测值：

```py
std::vector<float> predictions_data = {0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 0.95};
```

以及这些期望的值：

```py
std::vector<float> target_data = {0, 0, 1, 0, 1, 0, 1, 1, 1, 0};
```

当我们将这两个值输入到我们的导数损失函数中时，我们得到了以下结果：

```py
1.11, 1.25 -3.33, 1.66, -2.00, 2.50, -1.43, -1.25, -1.11, 20 
```

注意，当预测值大于目标值时，导数的结果是正的。当预测值小于目标值时，导数是负的。此外，预测错误越严重，导数的幅度（正或负）就越大。

损失导数的这种一般性质至关重要，因为它允许我们根据小问题以小的方式更新模型，根据大问题以大的方式更新模型，以及根据模型错误的方式以正确的方式更新模型。

## 定义模型

在前面的章节中，我们定义了我们的问题。给定二维空间中的一个点，我们的模型应该预测它是否在左下角或右上角（输出为 `0`），或者是否在右下角或左上角（输出为 `1`）。

![模型将尝试解决的建模问题。](img/0bee05ef83b7e77523aaba247c5257cb.png)

模型将尝试解决的建模问题。

为了真正使其工作，我们将使用神经网络。具体来说，我们将使用这个神经网络：

```py
//the neural network we'll ultimately define
NeuralNetwork nn;
nn.addLayer(new LinearLayer("linear_1", Shape(2, 30)));
nn.addLayer(new ReLUActivation("relu_1"));
nn.addLayer(new LinearLayer("linear_2", Shape(30, 1)));
nn.addLayer(new SigmoidActivation("sigmoid_output"));
```

在我们开始编写代码之前，让我们先了解一下每一层应该做什么。

### 线性层

这一层实际上是神经网络得名的原因。线性网络由一系列节点和边组成，其中每条边都有一些权重，每个节点都有一些偏差。当值通过线性层时，值会乘以权重，并添加偏差。

![](img/2b181797c602c52cdb0378df97725a3d.png)

### ReLU 激活

ReLU 激活函数是一种常见的激活函数，旨在向线性层添加非线性。通过将 ReLU 等非线性函数注入到线性网络中，它允许线性网络学习更复杂的关系。

![ReLU，它只是一个修正后的直线。任何输入（x 轴）都映射到输出（y 轴）](img/586168b4f62829986621276a2f768c6f.png)

ReLU，它只是一个修正后的直线。任何输入（x 轴）都映射到输出（y 轴）

### Sigmoid 激活

Sigmoid 与 ReLU 类似，但通常用作概率输出的激活函数。我们将使用此激活函数来创建最终输出。

![Sigmoid，它只是一个修正后的直线。任何输入（x 轴）都映射到输出（y 轴）](img/a175892425abaf165a9b0c1047e75c24.png)

Sigmoid，它只是一个修正后的直线。任何输入（x 轴）都映射到输出（y 轴）

## 定义一个层

为了使我们的工作更简单，我们将实现一个名为 `NNLayer` 的抽象类，所有层都将继承这个类。

```py
%%writefile nn_layer.hh
#pragma once

#include <iostream>
#include "matrix.hh"

class NNLayer {
protected:
 std::string name;

public:
 virtual ~NNLayer() = 0;

 virtual Matrix&amp; forward(Matrix&amp; A) = 0;
 virtual Matrix&amp; backprop(Matrix&amp; dZ, float learning_rate) = 0;

 std::string getName() { return this->name; };

};

inline NNLayer::~NNLayer() {}
```

每个 `NNLayer` 都将实现两个关键功能：

+   **forward:** 给定网络的输入，该层将计算传递给下一层的数据，最终产生预测。

+   **backprop:** 给定损失函数导数指示的更好输出，此函数会告知前一层如何更新其参数以产生更好的输出。

这两个步骤是现代机器学习的标志，几乎存在于每个前沿人工智能模型中。

![训练过程的概念图。来自我的 LoRA 文章。](img/2afc219c115e582876a91762ebb31d40.png)

训练过程的示意图。请参考我的[关于 LoRA 的文章](https://medium.com/towards-data-science/lora-intuitively-and-exhaustively-explained-e944a6bff46b)。

让我们根据 `NNLayer` 实现我们的第一个层

## 线性层

线性层是神经网络得名的原因，可能是项目中最复杂的模块。基本上，你可以将其视为一串节点（灵感来源于人脑中的神经元），这些节点相互连接以产生输出。

![回忆之前线性层的概念图。左边的这个小图将是一行三个线性层。我们正在实现单个线性层的功能。](img/2b181797c602c52cdb0378df97725a3d.png)

回忆之前线性层的概念图。左边的这个小图将是一行三个线性层。我们正在实现单个线性层的功能。

每个这些连接都有一个权重，每个神经元都有一个偏差。通过更新模型的权重和偏差，模型可以学习过滤输入以产生某些输出。对于给定的神经元，每个输入值都乘以相应的权重，所有这些值相加，然后加上偏差项。

这正是线性网络前向传播的 CUDA 内核所做的事情。

```py
//in this code W is the weight matrix, A is the input, Z is the output
//and b is the bias, then there are dimensions for the weight matrix
//and the input matrix.
__global__ void linearLayerForward( float* W, float* A, float* Z, float* b,
                                    int W_x_dim, int W_y_dim,
                                    int A_x_dim, int A_y_dim) {

    int row = blockIdx.y * blockDim.y + threadIdx.y;
    int col = blockIdx.x * blockDim.x + threadIdx.x;

    int Z_x_dim = A_x_dim;
    int Z_y_dim = W_y_dim;

    float Z_value = 0;

    if (row < Z_y_dim &amp;&amp; col < Z_x_dim) {
        for (int i = 0; i < W_x_dim; i++) {
            Z_value += W[row * W_x_dim + i] * A[i * A_x_dim + col];
        }
        Z[row * Z_x_dim + col] = Z_value + b[row];
    }
}
```

线性层还需要一个用于反向传播的内核，因此如果我们知道线性层输出应该如何变化，我们可以找出线性网络输入应该如何变化。

```py
//in this code W is the weight matrix, A is the input, dZ is the output
//of the linear layer should change, dA is how the input of the linear
//layer should change, then there are dimensions for the weight matrix
//and the input matrix.
__global__ void linearLayerBackprop(float* W, float* dZ, float *dA,
                                    int W_x_dim, int W_y_dim,
                                    int dZ_x_dim, int dZ_y_dim) {

    int col = blockIdx.x * blockDim.x + threadIdx.x;
    int row = blockIdx.y * blockDim.y + threadIdx.y;

    // W is treated as transposed
    int dA_x_dim = dZ_x_dim;
    int dA_y_dim = W_x_dim;

    float dA_value = 0.0f;

    if (row < dA_y_dim &amp;&amp; col < dA_x_dim) {
        for (int i = 0; i < W_y_dim; i++) {
            dA_value += W[i * W_x_dim + row] * dZ[i * dZ_x_dim + col];
        }
        dA[row * dA_x_dim + col] = dA_value;
    }
} 
```

这个计算相当直观。如果输出`dZ`应该变得更大，那么输入应该通过`dZ`乘以连接输入和输出的权重来变得更大。输入和输出之间的这种线性关系，其中线的斜率是权重，这就是为什么线性层被称为线性层的原因。

输入的变化是所有连接的输出加权变化的总和，如 for 循环中所示。

```py
for (int i = 0; i < W_y_dim; i++) {
  dA_value += W[i * W_x_dim + row] * dZ[i * dZ_x_dim + col];
}
```

为了实际更新模型的参数，我们可以创建两个额外的内核。一个用于更新模型的权重，另一个用于更新偏差。

```py
//in this code W is the weight matrix, A is the input, dZ is the output
//of the linear layer should change, dA is how the input of the linear
//layer should change, then there are dimensions for the weight matrix
//and the input matrix.
__global__ void linearLayerUpdateWeights(  float* dZ, float* A, float* W,
                                           int dZ_x_dim, int dZ_y_dim,
                                           int A_x_dim, int A_y_dim,
                                           float learning_rate) {

    int col = blockIdx.x * blockDim.x + threadIdx.x;
    int row = blockIdx.y * blockDim.y + threadIdx.y;

    // A is treated as transposed
    int W_x_dim = A_y_dim;
    int W_y_dim = dZ_y_dim;

    float dW_value = 0.0f;

    if (row < W_y_dim &amp;&amp; col < W_x_dim) {
        for (int i = 0; i < dZ_x_dim; i++) {
            dW_value += dZ[row * dZ_x_dim + i] * A[col * A_x_dim + i];
        }
        W[row * W_x_dim + col] = W[row * W_x_dim + col] - learning_rate * (dW_value / A_x_dim);
    }
}
```

```py
//in this code W is the weight matrix, A is the input, dZ is the output
//of the linear layer should change, dA is how the input of the linear
//layer should change, then there are dimensions for the weight matrix
//and the input matrix.
__global__ void linearLayerUpdateBias(  float* dZ, float* b,
                                        int dZ_x_dim, int dZ_y_dim,
                                        int b_x_dim,
                                        float learning_rate) {
    int index = blockIdx.x * blockDim.x + threadIdx.x;

    if (index < dZ_x_dim * dZ_y_dim) {
        int dZ_x = index % dZ_x_dim;
        int dZ_y = index / dZ_x_dim;
        atomicAdd(&amp;b[dZ_y], - learning_rate * (dZ[dZ_y * dZ_x_dim + dZ_x] / dZ_x_dim));
    }
}
```

这些在功能上完全相同。如果损失的反向传播表明模型的输出应该更大，那么该输出的权重和偏差都会尝试使输出更大。如果输出应该更小，那么权重和偏差会被更新，使得值更小。

这实际上是最关键的代码，其中权重被更新。

```py
for (int i = 0; i < dZ_x_dim; i++) {
    dW_value += dZ[row * dZ_x_dim + i] * A[col * A_x_dim + i];
}
W[row * W_x_dim + col] = W[row * W_x_dim + col] - learning_rate * (dW_value / A_x_dim);
```

你可能会想知道“如果一个权重对应一个输出，为什么我们需要迭代并一起添加到权重中的变化”？原因是因为我们在分批处理。分批处理的想法是，当你去训练一个模型时，你给它一个输入批次，并使用整个批次的结果来告知参数变化。这使得模型的更新既质量更高，又计算效率更高。

如果批次大小是 32，那么我们根据每个 32 个预测的效果来更新每个权重。这就是为什么我们需要遍历`dZ_x_dim`，因为那是批次维度。

对于批次中的特定示例，我们通过乘以输出应该改变的程度和输入的大小来计算权重应该如何改变。

```py
dW_value += dZ[row * dZ_x_dim + i] * A[col * A_x_dim + i];
```

为什么这是乘法的数学原理超出了这篇文章的范围，但它与`dZ`代表损失相对于线性层输出的梯度的这一事实有关。有一个叫做链式法则的东西，这是一个完整的概念，我将在未来的文章中更多地介绍这个主题的数学。现在，我们可以把这个当作理所当然的，并使用这个表达式来计算基于特定的批次示例应该如何改变权重。

一旦我们知道了权重应该如何改变（`dW_value`），我们就可以使用以下表达式来更新我们的权重：

```py
W[row * W_x_dim + col] = W[row * W_x_dim + col] - learning_rate * (dW_value / A_x_dim);
```

这个表达式中有两个重要的概念。一方面，我们使用学习率来改变我们更新模型的速度。这是机器学习中一个非常有用的参数，它允许我们根据单个训练批次来决定模型自我更新的程度。第二个关键的想法是我们也将`dW_value`除以批次的数量（`A_x_dim`）。我们这样做是为了将所有批次的累积转换为平均值。

我们可以使用这些内核来实现线性层的主要功能，但还需要实现一些其他样板代码才能让线性网络正常工作，如头文件所示。

```py
%%writefile linear_layer.hh
#pragma once
#include "nn_layer.hh"

class LinearLayer : public NNLayer {
private:
 const float weights_init_threshold = 0.01;

 Matrix W;
 Matrix b;

 Matrix Z;
 Matrix A;
 Matrix dA;

 void initializeBiasWithZeros();
 void initializeWeightsRandomly();

 void computeAndStoreBackpropError(Matrix&amp; dZ);
 void computeAndStoreLayerOutput(Matrix&amp; A);
 void updateWeights(Matrix&amp; dZ, float learning_rate);
 void updateBias(Matrix&amp; dZ, float learning_rate);

public:
 LinearLayer(std::string name, Shape W_shape);
 ~LinearLayer();

 Matrix&amp; forward(Matrix&amp; A);
 Matrix&amp; backprop(Matrix&amp; dZ, float learning_rate = 0.01);

 int getXDim() const;
 int getYDim() const;

 Matrix&amp; getWeightsMatrix();
    Matrix&amp; getBiasVector();
};
```

我们可以快速浏览这个功能：

+   **initializeBiasWithZeros:** 此函数将线性网络中所有节点的偏置参数设置为 0。

+   **initializeWeightsRandomly:** 此函数将线性网络的全部权重参数设置为介于 0 和 1 之间的随机正态分布值。

+   **computeAndStoreBackpropError:** 调用线性层反向传播内核。

+   **computeAndStoreLayerOutput:** 调用线性层前向计算内核。

+   **updateWeights:** 调用线性层更新权重内核。

+   **updateBias:** 调用线性层更新偏置内核。

如果你对实现感兴趣，请查看[这里](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/NNInCUDA.ipynb)的代码。

## 测试训练

我们还有更多工作要做，但到目前为止，我们有一个线性模型和损失函数，我们可以尝试训练一个简单的模型。

以下代码创建了一个输入`[0.1, 0.2, 0.3]`，然后训练模型输出`target[0] = 1.0`。我们可以调整目标值，看看我们能否让模型学习正确的输出。

```py
%%writefile main.cu
#include "linear_layer.hh"
#include "bce_cost.hh"
#include <iostream>
#include "matrix.hh"

void printMatrix(Matrix&amp; matrix, const std::string&amp; name) {
    matrix.copyDeviceToHost();
    std::cout << name << ":" << std::endl;
    for (int i = 0; i < matrix.shape.x * matrix.shape.y; ++i) {
        std::cout << matrix[i] << " ";
    }
    std::cout << std::endl;
}

int main() {
    // Define input dimensions and initialize the layer
    Shape input_shape(1, 3); // (1 rows, 3 columns, transposed vector)
    Shape weight_shape(3, 1); // shape of weights, resulting in a 1x1 output

    LinearLayer layer("test_layer", weight_shape);

    // Allocate memory for input and output
    Matrix input(input_shape);
    input.allocateMemory();
    input[0] = 0.1f; input[1] = 0.2f; input[2] = 0.3f;
    input.copyHostToDevice();

    // Allocate memory for target
    Matrix target(Shape(1, 1)); // 1x1 target matrix
    target.allocateMemory();
    target[0] = 1.0f;
    target.copyHostToDevice();

    // Print initial weights and biases
    printMatrix(layer.getWeightsMatrix(), "Initial Weights");
    printMatrix(layer.getBiasVector(), "Initial Biases");

    // Training loop
    for (int i = 0; i < 10; ++i) {
        // Perform forward pass
        Matrix&amp; output = layer.forward(input);
        output.copyDeviceToHost();

        // Print forward pass output
        std::cout << "Forward pass output:" << std::endl;
        for (int j = 0; j < output.shape.x * output.shape.y; ++j) {
            std::cout << output[j] << " ";
        }
        std::cout << std::endl;

        // Calculate BCE loss
        BCECost bce;
        float loss = bce.cost(output, target);
        std::cout << "Loss at iteration " << i << ": " << loss << std::endl;

        // Calculate gradient of BCE loss
        Matrix dZ(output.shape);
        dZ.allocateMemory();
        bce.dCost(output, target, dZ);

        // Perform backpropagation
        float learning_rate = 0.000001f;
        layer.backprop(dZ, learning_rate);
    }

    // Print updated weights and biases
    printMatrix(layer.getWeightsMatrix(), "Updated Weights");
    printMatrix(layer.getBiasVector(), "Updated Biases");

    return 0;
}
```

```py
!nvcc main.cu matrix.cu shape.cu bce_cost.cu linear_layer.cu -o ll.out
!./ll.out
```

让我们训练模型预测几个`target`值：

![训练预测 1.0](img/62d1ee96796c9fa7400e4fd7b39bddea.png)

训练预测 1.0

![训练预测 0.0](img/c69a89572f75cbb9f8ddcf71e250ab3a.png)

训练预测 0.0

如我们之前实现的二进制交叉熵所示，我们正在将预测值剪辑在 0 和 1 之间，以避免出现除以零的错误。

```py
//from the implementation of binary cross entropy
float pred = predictions[index];
pred = fmaxf(fminf(pred, 1.0f - 1e-7), 1e-7);
```

所以，根据我们定义的二进制交叉熵，预测值小于 0 在功能上等同于 0，预测值大于 1 在功能上等同于 1。这意味着在这个例子中，我们的线性网络正在正确地学习预测 1 和 0。

## Sigmoid 激活函数

使密集网络学会预测复杂事物的一个因素是激活函数的存在。如果我们只是将一系列线性层依次连接起来，输入将始终与输出保持线性关系，并且无法表达比直线更复杂的任何关系。我们添加非线性函数，如 sigmoid，以便模型的线性输出可以变成非线性值。

![从我的关于 YOLO by hand 的文章中](img/06107f6f1c16f7b1f0ce871a4426afab.png)

从我的关于[YOLO by h](https://medium.com/towards-data-science/yolo-by-hand-4c1ba2a9f72c)的文章中

如果你理解线性网络，激活函数的实现将非常简单。没有可学习的参数，它只是在前向和反向传播中非线性地映射值。在前向传播中，sigmoid 函数使用以下表达式：

![sigmoid 函数。来源。](img/d7e6dbb325a785e12d7d3402fc3d248c.png)

Sigmoid 函数。[来源](https://hausetutorials.netlify.app/posts/2019-12-01-neural-networks-deriving-the-sigmoid-derivative/)

在反向传播中，它使用这个表达式：

![sigmoid 函数的导数。来源。](img/a73c3dd45c48e6071b7b5c44fa3cdbed.png)

sigmoid 函数的导数。[来源](https://hausetutorials.netlify.app/posts/2019-12-01-neural-networks-deriving-the-sigmoid-derivative/)

因此，我们只需要在 CUDA 内核中实现这些函数，将它们放入`NNLayer`版本中，我们基本上就完成了。

```py
__device__ float sigmoid(float x) {
    return 1.0f / (1 + exp(-x));
}

__global__ void sigmoidActivationForward(float* Z, float* A,
                                         int Z_x_dim, int Z_y_dim) {

    int index = blockIdx.x * blockDim.x + threadIdx.x;

    if (index < Z_x_dim * Z_y_dim) {
        A[index] = sigmoid(Z[index]);
    }
}

__global__ void sigmoidActivationBackprop(float* Z, float* dA, float* dZ,
                                          int Z_x_dim, int Z_y_dim) {

    int index = blockIdx.x * blockDim.x + threadIdx.x;

    if (index < Z_x_dim * Z_y_dim) {
        dZ[index] = dA[index] * sigmoid(Z[index]) * (1 - sigmoid(Z[index]));
    }
}
```

在概念上这里没有太多新内容，但请随意[查看代码](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/NNInCUDA.ipynb)以深入了解。

## ReLU 激活函数

ReLU 基本上是同样的故事，但使用的是修正线性激活函数。修正线性就是一个有断点的直线。任何小于 x=0 的值都等于 0，任何大于 x=0 的值都等于 x。所以对于正值是一条直线，对于负值是 0。

```py
__global__ void reluActivationForward(float* Z, float* A,
                                      int Z_x_dim, int Z_y_dim) {

    int index = blockIdx.x * blockDim.x + threadIdx.x;

    if (index < Z_x_dim * Z_y_dim) {
        A[index] = fmaxf(Z[index], 0);
    }
}

__global__ void reluActivationBackprop(float* Z, float* dA, float* dZ,
                                       int Z_x_dim, int Z_y_dim) {

    int index = blockIdx.x * blockDim.x + threadIdx.x;

    if (index < Z_x_dim * Z_y_dim) {
        if (Z[index] > 0) {
            dZ[index] = dA[index];
        }
        else {
            dZ[index] = 0;
        }
    }
} 
```

与此类似，我跳过了一些样板代码，但概念上没有太多新内容。请随意[查看代码](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/NNInCUDA.ipynb)。

## 训练我们的模型

最后，我们到了这里。我们只剩下几件事情要实现。在我们结束之前，让我们回顾一下到目前为止我们所做的工作。我们有这些实用工具：

+   处理矩阵的抽象

+   处理错误的抽象

+   一个方便的小结构用于定义形状

+   二元交叉熵的实现，包括正向和反向传播

我们已经定义了所有的层：

+   一个全连接层，包括正向和反向传播

+   一个 sigmoid 激活函数，包括正向和反向传播

+   一个 ReLU 激活函数，包括正向和反向传播

现在我们可以将这些全部组合起来以训练模型。为此，我们将定义两个额外的抽象：

+   一个用于模型

+   一个用于数据集

首先，让我们定义模型。实现相当简单，你可以参考完整代码以获取所有细节。为了本文的目的，我们只需查看头文件。

```py
%%writefile neural_network.hh
#pragma once

#include <vector>
#include "nn_layer.hh"
#include "bce_cost.hh"

class NeuralNetwork {
private:
 std::vector<NNLayer*> layers;
 BCECost bce_cost;

 Matrix Y;
 Matrix dY;
 float learning_rate;

public:
 NeuralNetwork(float learning_rate = 0.01);
 ~NeuralNetwork();

 Matrix forward(Matrix X);
 void backprop(Matrix predictions, Matrix target);

 void addLayer(NNLayer *layer);
 std::vector<NNLayer*> getLayers() const;

};
```

模型由一系列层、损失函数、存储预测的场所（`Y`）、存储梯度的场所（`dY`）、学习率、正向传播函数、反向传播函数以及一些添加层和打印层的实用工具组成。

数据集也很直接。它定义了一组点，根据它们所在的象限将它们标记为`1`或`0`（这就是我们的简单神经网络将尝试学习的内容），然后提供了一些获取这些值的功能。

```py
%%writefile coordinates_dataset.hh
#pragma once

#include "matrix.hh"
#include <vector>

class CoordinatesDataset {
private:
 size_t batch_size;
 size_t number_of_batches;

 std::vector<Matrix> batches;
 std::vector<Matrix> targets;

public:

 CoordinatesDataset(size_t batch_size, size_t number_of_batches);

 int getNumOfBatches();
 std::vector<Matrix>&amp; getBatches();
 std::vector<Matrix>&amp; getTargets();

};
```

有了这些，我们终于可以编写我们的训练代码了：

```py
%%writefile main.cu
#include <iostream>
#include <time.h>

#include "neural_network.hh"
#include "linear_layer.hh"
#include "relu_activation.hh"
#include "sigmoid_activation.hh"
#include "nn_exception.hh"
#include "bce_cost.hh"

#include "coordinates_dataset.hh"

float computeAccuracy(const Matrix&amp; predictions, const Matrix&amp; targets);

int main() {

    srand( time(NULL) );

    CoordinatesDataset dataset(100, 21);
    BCECost bce_cost;

    NeuralNetwork nn;
    nn.addLayer(new LinearLayer("linear_1", Shape(2, 30)));
    nn.addLayer(new ReLUActivation("relu_1"));
    nn.addLayer(new LinearLayer("linear_2", Shape(30, 1)));
    nn.addLayer(new SigmoidActivation("sigmoid_output"));

    // network training
    Matrix Y;
    for (int epoch = 0; epoch < 1001; epoch++) {
        float cost = 0.0;

        for (int batch = 0; batch < dataset.getNumOfBatches() - 1; batch++) {
            Y = nn.forward(dataset.getBatches().at(batch));
            nn.backprop(Y, dataset.getTargets().at(batch));
            cost += bce_cost.cost(Y, dataset.getTargets().at(batch));
        }

        if (epoch % 100 == 0) {
            std::cout     << "Epoch: " << epoch
                        << ", Cost: " << cost / dataset.getNumOfBatches()
                        << std::endl;
        }
    }

    // compute accuracy
    Y = nn.forward(dataset.getBatches().at(dataset.getNumOfBatches() - 1));
    Y.copyDeviceToHost();

    float accuracy = computeAccuracy(
            Y, dataset.getTargets().at(dataset.getNumOfBatches() - 1));
    std::cout     << "Accuracy: " << accuracy << std::endl;

    return 0;
}

float computeAccuracy(const Matrix&amp; predictions, const Matrix&amp; targets) {
    int m = predictions.shape.x;
    int correct_predictions = 0;

    for (int i = 0; i < m; i++) {
        float prediction = predictions[i] > 0.5 ? 1 : 0;
        if (prediction == targets[i]) {
            correct_predictions++;
        }
    }

    return static_cast<float>(correct_predictions) / m;
}
```

```py
!nvcc main.cu matrix.cu shape.cu bce_cost.cu sigmoid_activation.cu relu_activation.cu linear_layer.cu coordinates_dataset.cu neural_network.cu -o main.out
!./main.out
```

![](img/3f7abc99f147851952fb9a51adc805f7.png)

简而言之，这段代码做了以下事情：

1.  定义我们的数据集和神经网络

```py
CoordinatesDataset dataset(100, 21);
BCECost bce_cost;

NeuralNetwork nn;
nn.addLayer(new LinearLayer("linear_1", Shape(2, 30)));
nn.addLayer(new ReLUActivation("relu_1"));
nn.addLayer(new LinearLayer("linear_2", Shape(30, 1)));
nn.addLayer(new SigmoidActivation("sigmoid_output"));
```

1.  将模型暴露于我们的数据 1000 次

```py
for (int epoch = 0; epoch < 1001; epoch++) {
```

1.  对于每个 epoch，它遍历所有数据批次，将批次通过模型生成一批预测，计算损失，并通过模型反向传播以更新参数。

```py
for (int batch = 0; batch < dataset.getNumOfBatches() - 1; batch++) {
    Y = nn.forward(dataset.getBatches().at(batch));
    nn.backprop(Y, dataset.getTargets().at(batch));
    cost += bce_cost.cost(Y, dataset.getTargets().at(batch));
}
```

1.  一旦完成，它就会将所有数据通过模型并计算模型的准确性。

```py
// compute accuracy
Y = nn.forward(dataset.getBatches().at(dataset.getNumOfBatches() - 1));
Y.copyDeviceToHost();

float accuracy = computeAccuracy(
        Y, dataset.getTargets().at(dataset.getNumOfBatches() - 1));
std::cout     << "Accuracy: " << accuracy << std::endl;
```

就这样，我们从头开始使用 CUDA 实现了一个简单的神经网络。

## 哇塞

即使你没有阅读这篇文章，也希望你没有在滚动到这个位置时伤到手指。在这篇文章中，我们做了很多。

+   我们简要讨论了为什么 CUDA 值得学习

+   我们回顾了计算机的所有主要组件，并发现主机（CPU 和 RAM）和设备（GPU 和 vRAM）本质上是可以独立工作但可以协同工作的演员。

+   我们讨论了为什么在人工智能背景下 GPU 很重要（它们在运行可并行化任务方面比 CPU 要好得多）。

+   然后，我们介绍了 CUDA，我们探讨了定义 CUDA 内核和执行启动配置，以及设备与主机之间的通信。

+   我们利用我们新获得的 CUDA 知识在 GPU 上并行化了一个简单的 CPU 程序。

+   我们简要探索了 NVIDIA 分析器，它允许我们了解 CUDA 程序中某些操作花费的时间。

+   我们定义了一些实用工具：Shape、NNException、Matrix 和 Binary Cross Entropy。

+   我们定义了模型的层：线性、Sigmoid 和 ReLU。

+   然后，最终，我们训练了我们的模型并观察到它具有学习简单任务的能力。

在未来的文章中，我将讨论如何将 CUDA 注入 PyTorch，以及一些使用 CUDA 来提高人工智能效率的论文。敬请期待！

## 加入 IAEE

在 IAEE，你可以找到：

+   长篇内容，就像你刚刚读到的这篇文章

+   基于我的数据科学家、工程总监和企业家经验的思想碎片

+   一个专注于学习人工智能的 discord 社区

+   每周由我主讲的讲座

![加入 IAEE](img/5a6e88dfbbb5e0c67dfe817837f1048a.png)

[加入 IAEE](https://iaee.substack.com/)
