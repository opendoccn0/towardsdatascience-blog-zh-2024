# LLMs 的软件/硬件协同优化策略 – 第二部分（软件）

> 原文：[`towardsdatascience.com/sw-hw-co-optimization-strategy-for-llms-part-2-software-65ea2247481e`](https://towardsdatascience.com/sw-hw-co-optimization-strategy-for-llms-part-2-software-65ea2247481e)

随着新的 LLM 模型和特性的不断涌现（查看[hugging face LLM 排行榜](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard)），软件工具和库的发布速度正在加快。这种快速进步也在 AI 硬件领域激发了许多创新。从系统角度优化 LLM 时，重要的是要理解，尽管来自 Meta、Google、OpenAI、Nvidia、斯坦福和其他主要公司和研究机构的研究每天都在涌现，但软件堆栈/库不能立即将所有内容转换为硬件执行。只有一小部分软件特性可以支持，这需要几个月（约 6 个月）的开发才能投入生产。如果这些特性需要在 AI 硬件加速器中支持，那么在发生任何架构变化的情况下，开发周期会更长（2-4 年）。解决 LLMs 软件和硬件优化之间的这种差异是一个重大挑战，我们旨在通过这一系列文章来解决这个问题！

![作者图片](img/0878bd03bbe5b26490f45493f1a0dc4d.png)

作者图片

新兴的软件工具和库既适用于 LLM 训练也适用于推理。在这篇文章中，我们将特别关注 LLM 部署以及这些工具如何增强 LLM 性能的深入探讨。在未来的文章中，我们将深入研究 LLM 训练软件，如 deepspeed、Fairscale、colossal-AI 等。

之前，我讨论了 LLM 模型的改进并强调了新的研究特性。您可以通过回顾下面的讨论来刷新您的记忆

> [**大型语言模型（LLMs）的软件/硬件协同优化策略**](https://towardsdatascience.com/sw-hw-co-optimization-strategy-for-large-language-models-llms-855f20a14629)

LLMs，作为专门领域的人工智能模型，依赖于传统的 AI 堆栈将模型转换为机器代码，以便在 AI 硬件上执行。不同的硬件公司提供各自的软件堆栈，以促进 AI 推理。以下，我将展示三个主要的硬件供应商（Nvidia、AMD、Intel）及其相应的软件平台：

![作者图片](img/ce4da3a661771b293c6a9a00aa7ee5d8.png)

作者图片

### **传统 AI 软件堆栈**

如上表所示，Nvidia 通过其专有的 CUDA 软件生态系统在生成式 AI 领域中处于领先地位。它提供了一套强大的工具和库，如 cuDNN、cuBLAS 等，Nvidia 通过其图形处理单元加速了顶级 AI 用例。他们最近发布的 TensorRT-LLM 引入了一系列丰富的功能，如连续批处理、vLLM 和张量并行性，优化了 LLM。AMD 专注于 RoCm 以加强其强大的 AI 硬件，MI 2/300 系列产品。同时，Intel 推崇 oneAPI、oneDNN 和 OpenVINO API 和工具链，支持 Intel 的 CPU、GPU 和 NPU 平台上的 AI 模型，旨在实现 AI 硬件上的统一软件和开放生态系统。

将 LLM 应用于传统的 AI 软件堆栈首先是从启用基本函数和算子开始的。大多数算子通常都得到支持，因为 LLM 依赖于基于 Transformer 的架构，包括编码器/解码器。然而，某些新的算子，如位置编码，可能需要特别注意。以 TensorRT 为例，不支持的算子会回退到 PyTorch。然后，图被分割成两个区域：下图中灰色（在 PyTorch 上执行）和绿色（在 TensorRT 上执行）。灰色区域中算子数量过多表明性能不佳。

```py
import torch_tensorrt
#convert to tensorRT
trt_module = torch_tensorrt.compile(model, ir = "FX", ...)
#run inference
trt_module(x)
```

![来源：https://pytorch.org/](img/53daed2f62688f56383c36d54f9f846d.png)

来源：[`pytorch.org/`](https://pytorch.org/)

Nvidia 的 TensorRT 支持许多针对 DL 模型的优化，包括层和张量融合，将多个操作或层融合到一个内核中，以减少内存访问频率并提高性能；内核自动调优，选择最佳算法或层，批量大小以在目标硬件上实现最佳性能；混合精度，可以将 FP32 数据类型转换为 FP16/INT8 以实现快速推理。

不同的公司都有它们自己的实现来支持这些功能，这些功能在各种 AI 模型中是通用的，并不特定于 LLM，现在让我们深入了解与 LLM 相关的软件。

* * *

### ***加速 LLM SW 框架和库***

由于大型 LLM 对计算和内存的高需求，传统的 AI 软件堆栈在优化大型 LLM 方面存在不足。一些新兴的开源软件框架和库已经出现，以加速 LLM 推理，满足开发者的需求。以下表格中列出了一些流行的框架，并附有参考链接（Ref [1] [vLLM](https://github.com/vllm-project/vllm); Ref [2] [streamingLLM](https://github.com/mit-han-lab/streaming-llm); Ref [3] [FlexGen](https://github.com/FMInference/FlexGen#how-it-works); Ref [4] [OpenLLM](https://github.com/bentoml/OpenLLM); Ref [5] [DeepSpeed](https://www.microsoft.com/en-us/research/blog/deepspeed-accelerating-large-scale-model-inference-and-training-via-system-optimizations-and-compression/))

![作者总结的表格](img/60ffd42495247287b30b6173ad44e909.png)

作者总结的表格

顶级四个框架，由主要公司开发，与来自大学且针对特定功能的底部三个框架相比，提供了更广泛的功能。例如，vLLM 最初专注于分页 kv 注意力，逐渐扩展了对其他功能的支持。粗体加亮的特性表示在各种 LLM 框架中最常支持的特性。以下将深入探讨一些这些特性：

### 1. 连续批量（20+x 倍吞吐量）

在批量生成过程中，一些序列比其他序列更快地完成标记生成，导致在所有批量完成之前出现空闲时间。连续批量通过将新任务集成到完成较快的批量中来解决这个问题。它利用注意力掩码来屏蔽之前的序列，防止干扰。

![使用连续批量的四个序列示例。来源：如何通过连续批量在 LLM 推理中实现 23 倍吞吐量同时降低 p50 延迟（参考文献 [6]）](../Images/6d4fd1057b48a82e8c16c941096e4839.png)

使用连续批量的四个序列示例。来源：[如何通过连续批量在 LLM 推理中实现 23 倍吞吐量同时降低 p50 延迟](https://www.anyscale.com/blog/continuous-batching-llm-inference)（参考文献 [6]）

上图显示了连续批量的基本原理。与传统静态批量相比，每个序列将在不同的时间步结束，导致 GPU 利用不足。在这个特定示例中，序列 3 在 T5 结束，并在 T6、T7 和 T8 上浪费了 GPU 资源。为了解决这个问题，一旦检测到结束标记，就会插入一个新的序列（即 S5、S6、S7），以充分利用 GPU。

### 2. 模型并行（张量和管道并行）：

张量并行涉及将张量分割成多个子张量，每个设备管理一个子张量并执行计算。产生的部分结果被组合起来以产生最终结果。在下面的图中（参考文献 [7]），如果张量 B 垂直分割成两部分，矩阵 A 将乘以这两个部分。每个乘法都在一个单独的设备上执行，然后得到的部分输出 C 被连接起来以得到最终结果。

![张量并行示意图。来源：Colossal-AI（参考文献 [7]）](../Images/c1175ac0f6ccb7914758bafaf43ea6cd.png)

张量并行示意图。来源：[Colossal-AI](https://colossalai.org/docs/concepts/paradigms_of_parallelism/)（参考文献 [7]）

管道并行涉及根据层将模型分割成多个块，将每个块分配给一个单独的设备（GPU）。在正向传播过程中，中间激活或反向传播梯度被传输到另一个设备进行进一步处理，直到达到最终输出。这种方法利用多个设备同时工作以增强吞吐量，但需要在设备之间进行快速且无缝的通信。

![管道并行示意图。来源：Colossal-AI（参考文献 [7]）](../Images/fded0002e31a4a0514f5dd1f71780712.png)

管道并行示意图。来源：[Colossal-AI](https://colossalai.org/docs/concepts/paradigms_of_parallelism/)（参考文献[7]）

### 3.FlexGen（参考文献[8]）

Flexgen 引入了一种针对内存容量有限的受限计算平台的卸载策略。它通过利用 CPU、GPU 和磁盘的能力，优化内存和计算资源，识别高效的张量存储和访问模式。

![两种不同的 FlexGen 策略时间表演示。来源：FlexGen：使用单个 GPU 进行大型语言模型的高吞吐量生成推理（参考文献[8]）](../Images/87b07232cd9f1a339f6b139a4931c6ac.png)

两种不同的 FlexGen 策略时间表演示。来源：[FlexGen：使用单个 GPU 进行大型语言模型的高吞吐量生成推理](https://arxiv.org/pdf/2303.06865.pdf)（参考文献[8]）

与基于卸载的两种其他框架（DeepSpeed 零推理和 Hugging Face Accelerate）相比，FlexGen 提供了显著更高的吞吐量（下文图表所示）。

![FlexGen 带来 100 倍的最大吞吐量提升。来源：FlexGen：使用单个 GPU 进行大型语言模型的高吞吐量生成推理（参考文献[8]）](../Images/8993cdb3df4565d750ff094413378585.png)

FlexGen 带来 100 倍的最大吞吐量提升。来源：[FlexGen：使用单个 GPU 进行大型语言模型的高吞吐量生成推理](https://arxiv.org/pdf/2303.06865.pdf)（参考文献[8]）

除了上述提到的特性之外，新技术正在快速发展，一个值得注意的例子是苹果最近发布的卸载策略，利用闪存来加速 LLMs（参考文献[9]），使得模型运行大小达到可用 DRAM 的两倍，与 CPU 和 GPU 中的简单加载方法相比，推理速度分别提高了 4-5 倍和 20-25 倍。

* * *

### 关键信息

我在之前的[文章](https://medium.com/towards-data-science/sw-hw-co-optimization-strategy-for-large-language-models-llms-855f20a14629)中讨论了分页注意力和量化的基本概念。随着关于 LLM 模型和加速技术的新的研究迅速出现，各种组织正在开发支持它们的底层软件。**对于组织和开发者来说，根据他们的需求谨慎选择最合适的选项至关重要**。一个强大且高效的软件对于有效地实施这些加速技术、最大化 AI 硬件资源至关重要。

在我即将发布的文章中，我将深入探讨加速 LLMs 的高级 AI 硬件和内存技术。敬请关注！

### 参考文献

[1] vLLM：[`github.com/vllm-project/vllm`](https://github.com/vllm-project/vllm)

[2] streamingLLM：[`github.com/mit-han-lab/streaming-llm`](https://github.com/mit-han-lab/streaming-llm)

[3] FlexGen：[`github.com/FMInference/FlexGen#how-it-works`](https://github.com/FMInference/FlexGen#how-it-works)

[4] OpenLLM：[`github.com/bentoml/OpenLLM`](https://github.com/bentoml/OpenLLM)

[5] 微软研究博客：[DeepSpeed：通过系统优化和压缩加速大规模模型推理和训练](https://www.microsoft.com/en-us/research/blog/deepspeed-accelerating-large-scale-model-inference-and-training-via-system-optimizations-and-compression/)

[6] 凯德·丹尼尔，沈晨，梁毅和赖亚华，[如何通过连续批处理在 LLM 推理中实现 23 倍吞吐量同时降低 p50 延迟](https://www.anyscale.com/blog/continuous-batching-llm-inference)，Anyscale 博客，2023 年 6 月

[7] 李胜贵，马思琪，[并行范式](https://colossalai.org/docs/concepts/paradigms_of_parallelism/)，Colossal-AI 概念

[8] 应胜等，[FlexGen：使用单个 GPU 进行大型语言模型的高吞吐量生成推理](https://arxiv.org/pdf/2303.06865.pdf)，arxiv，2023 年 6 月

[9] 凯万·阿利扎德等，[LLM in a flash：使用有限内存高效进行大型语言模型推理](https://arxiv.org/abs/2312.11514)，arxiv，2023 年 12 月
