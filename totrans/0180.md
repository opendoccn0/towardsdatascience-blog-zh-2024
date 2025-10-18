# 使用投机解码提升 LLM 推理速度

> 原文：[`towardsdatascience.com/boosting-llm-inference-speed-using-speculative-decoding-0cb0bf36d001`](https://towardsdatascience.com/boosting-llm-inference-speed-using-speculative-decoding-0cb0bf36d001)

### 简介

大型语言模型非常耗电，需要大量的 GPU 资源才能表现良好。然而，Transformer 架构并没有充分利用 GPU。

GPU 设计上可以并行处理事物，但 Transformer 架构是自动回归的。为了生成下一个标记，它必须查看所有之前的标记。Transformer 不允许你并行预测下一个`n`个标记。最终，这使得 LLM 的生成阶段相当慢，因为每个新的标记**必须**按顺序生成。投机解码是一种新颖的优化技术，旨在解决这一问题。

![每次前向传递都会由 LLM 生成一个新的标记](img/009b58a5b472c65deb82a6dd919eefa4.png)

每次前向传递都会由 LLM 生成一个新的标记

> 投机解码有几种不同的方法。本文中描述的技术使用的是双模型方法。

### 投机解码

投机解码通过拥有两个模型来实现，一个大型**主模型**和一个较小的**助手模型**。较小的助手模型首先生成一个包含 n 个标记的序列。然后主模型在单次前向传递中验证标记序列。

理念在于，由于助手模型较小，它将快速生成标记。主模型较大且更准确，不需要生成每个单独的标记。它只需要验证助手模型生成的标记。

例如，假设助手模型生成了以下 5 个标记。

![助手模型自动回归地生成标记，而主模型一次性验证所有标记](img/a0f2e7c9036d96c2d8e08f378c3a3ad3.png)

助手模型自动回归地生成标记，而主模型一次性验证所有标记

主模型将对所有 5 个标记执行单次前向传递。主模型的目的在于验证每个标记的*正确性*。如果根据主模型，其中一个标记是错误的，它将丢弃错误标记之后的整个序列。然后主模型将自动回归地用正确的标记填充剩余的序列。

![主模型从第一个错误标记开始丢弃序列的输出](img/61d7a506b6aeef8f463dfe34eac5bfe6.png)

主模型从第一个错误标记开始丢弃序列的输出

使用推测性解码，你将确保得到与单独运行主模型完全相同的输出。这是因为主模型会验证每个标记，并替换它认为不正确的标记。在理想情况下，如果辅助模型正确生成大多数标记，主模型将能够快速验证标记，从而缩短端到端生成时间。

### 实际中的推测性解码

许多流行的推理服务，如 TGI 和 vLLM，默认支持推测性解码。挑战在于找到合适的辅助模型和主模型。一般来说，选择具有相同架构和词汇的模型是好的。

对于这个教程，我们将使用 [Llama 3.1 70B Instruct](https://huggingface.co/meta-llama/Meta-Llama-3.1-70B-Instruct) 作为主模型，并使用 [Llama 3.1 8B Instruct](https://huggingface.co/meta-llama/Meta-Llama-3.1-8B-Instruct) 作为辅助模型。vLLM 支持这两个模型，因此我们将使用它作为推理服务。

### 安装 Python 必需的包并导入

```py
!pip install vllm==0.5.4

from vllm import SamplingParams
from vllm.engine.arg_utils import AsyncEngineArgs
from vllm.engine.async_llm_engine import AsyncLLMEngine
```

### 下载模型

```py
model_args = AsyncEngineArgs(
            model="meta-llama/Meta-Llama-3.1-70B-Instruct",
            speculative_model="meta-llama/Meta-Llama-3.1-8B-Instruct",
            trust_remote_code=True,
            tensor_parallel_size=4,
            max_num_seqs=8,
            dtype="half",
            use_v2_block_manager=True,
            enforce_eager=True
        )

llm_engine = AsyncLLMEngine.from_engine_args(model_args)
```

+   在引擎参数中，`model` 指定要使用的主模型，而 `speculative_model` 是辅助模型。

+   由于 70B 模型需要大约 140 GB 的 VRAM，我决定使用四个 GPU（A100 80GB），因此 `tensor_parallel_size` 设置为 4。

+   使用 `dtype=half` 加载权重时，使用的是 FP16 精度，与全 FP32 位精度相比，内存占用减少了一半。

+   对于这个推测性模型来说，`use_v2_block_manager` 和 `enforce_eager` 参数是必须的，以确保其正确运行。

+   使用 vLLMs `AsyncLLMEngine` 而不是常规的 LLM 类的主要原因在于 AsyncEngine 可以处理并发请求。

### 使用推测性解码进行推理

```py
import uuid
import asyncio

prompt = "Why is the earth flat?"
stream = True
max_tokens = 512
model_input = {"max_tokens": max_tokens}
sampling_params = SamplingParams(**model_input)

idx = str(uuid.uuid4().hex)
vllm_generator = llm_engine.generate(prompt, sampling_params, idx)

async def stream_tokens():
    full_text = ""
    async for request_output in llm_engine.generate(prompt, sampling_params, idx):
        if len(request_output.outputs) > 0:
            text = request_output.outputs[0].text
            delta = text[len(full_text):]
            full_text = text
            print(delta, end='', flush=True)
    print()

await stream_tokens()
```

+   在顶部，我们指定了通用参数，如 `prompt`、`max_tokens` 和 `stream`。为了轻松可视化性能提升，我们将 `stream=True` 设置为。

+   在 `stream_tokens` 函数中，我们有一个由 `llm_engine.generate` 调用返回的生成器对象。为了打印生成器的输出，我们需要异步地遍历它，因为我们的 LLM 引擎定义为异步。最后，我们取出生成的标记并打印它们。

### 性能结果

![](img/2087b9fd31df5cc7ec2202ea1c6246de.png)![](img/3722d65bcd3f57f03fe8bf3edb83817a.png)![vLLM Llama 3.1 70B 基准测试](img/4dcc508cac908a2ef1fa66555c01bb77.png)

vLLM Llama 3.1 70B 基准测试

**TPS**

+   在较低的并发情况下，我们看到性能提高了近 2 倍。

+   在较高的并发情况下，性能提升约为 30%。

**生成时间**

+   与 TPS 的性能提升相似，当使用推测性解码时，端到端延迟减少了一半。

+   随着并发用户数量的增加，生成时间会逐渐增加，但仍然比不使用 spec-dec 的情况低得多。

**TTFT**

+   实际上，TTFT 在使用推测性解码时表现更差。

+   原因在于，在主模型能够验证生成的标记之前，辅助模型必须生成这些标记。这会在最初消耗一些时间，导致 TTFT（Token Time to First Token）较高。

### 潜在挑战

投机解码可能看起来像是全垒打，尤其是在使用 vLLM 设置起来如此容易的情况下。然而，在使用这种推理加速技术时，有一些事情需要牢记。

1.  **选择合适的辅助模型和主模型**

并非所有大型语言模型在使用 spec-dec 时都相互兼容。例如，你不能将 llama 2 7B 作为辅助模型，将 llama 3 70B 作为主模型。

这是因为辅助模型和主模型必须共享相同的词汇。Llama 2 是在 32K 标记的词汇量上训练的，而 llama 3 的词汇量中有 128K 个标记。

1.  **辅助模型的大小很重要**

由于投机解码依赖于辅助模型来完成大部分繁重的工作，因此选择一个更快的辅助模型会导致更高的性能。

理想情况下，辅助模型应该具有非常少的参数，以便它可以快速生成标记。权衡是，较小的模型往往不太准确，这让我想到了第三点。

1.  **主模型接受率**

主模型具有高接受率至关重要。如果主模型持续拒绝辅助模型生成的多数标记，那么（较大的模型）现在必须自动回归生成剩余的序列。

这可能导致 TPS（每秒事务数）和整体生成时间大幅下降，因为同样的工作需要做两次。最好是尝试各种模型，看看哪一对的接受率最高。

> 在上面的例子中，对于 llama 3.1 70B 和 8B 对，主模型的接受率约为 70%。

### 结论

当涉及到 LLM 推理时，速度是一个重要因素，因为没有人愿意让用户等待。像投机解码这样的工具可以在保持高输出质量的同时提供一个很好的解决方案。

在这篇博客中，我们介绍了投机解码的基本原理以及如何使用 vLLM 来实现它。虽然它不是每个 LLM 用例的完美解决方案，但将其纳入工具箱总是好的。

希望你发现这篇帖子很有趣。感谢阅读！

* * *

### 喜欢这个故事吗？

*[免费订阅](https://medium.com/@het.trivedi05/subscribe)*

> [**每当 Het Trivedi 发布文章时，都会收到电子邮件**](https://medium.com/@het.trivedi05/subscribe)

### 图像

如果没有其他说明，所有图像均由作者创建。
