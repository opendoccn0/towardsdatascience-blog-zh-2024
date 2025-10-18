# 从本地到云端：估算开源 LLM 的 GPU 资源

> 原文：[`towardsdatascience.com/from-local-to-cloud-estimating-gpu-resources-for-open-source-llms-b4a015a0174f`](https://towardsdatascience.com/from-local-to-cloud-estimating-gpu-resources-for-open-source-llms-b4a015a0174f)

![来源](img/cc3879388842516e455f58e8f6c10ae0.png)

[来源](https://unsplash.com/fr/photos/gros-plan-dune-carte-video-sur-fond-jaune-ipVMl4H6g6o)

如果你像我一样，你可能会对最新的最优秀的开源 LLM 感到兴奋——从 Llama 3 到更紧凑的 Phi-3 Mini。但在你跳入部署你的语言模型之前，有一个至关重要的因素你需要计划：**GPU 内存**。判断失误，你那光鲜的新网络应用可能会窒息，运行缓慢，或者产生高昂的云服务账单。为了使事情更容易，我解释了什么是量化，并为你们准备了一份**2024 年的 GPU 内存规划速查表**——这是一份关于市场上最新的开源 LLM 的便捷总结，以及你在部署前需要了解的信息。

如果你不是会员，**[在此阅读](https://medium.com/towards-data-science/from-local-to-cloud-estimating-gpu-resources-for-open-source-llms-b4a015a0174f)**。

## **为什么需要估算 GPU 内存？**

在部署 LLM 时，猜测所需的 GPU 内存量是冒险的。太少，模型会崩溃。太多，你将无端浪费金钱。

> 在出行前了解这些内存需求就像知道你在长途旅行前汽车能装多少行李一样——它能节省麻烦并保持事情高效。

### **量化：它是为了什么？**

量化通过简化 LLM 权重的数值精度来影响其“大脑”，这些权重是模型生成文本和做出决策的关键。

1.  **内存和速度提升**：将精度从 32 位降低到 16 位或 8 位，可以减少内存使用并加快推理速度，使得在有限的 GPU 上部署更加高效。这就像减轻大脑的负担，以便更快地思考。

1.  **“思考力量”中的权衡**：使用更简单、精度较低的权重，模型可能会失去处理复杂或细微任务的能力，导致输出结果不准确或质量较低。

1.  **平衡效率和精度**：对于大多数应用，这种精度损失很小（例如文本摘要）。但对于需要精细细节的任务，影响可能更为显著（如解决复杂问题）。

### **估算 GPU 内存**

要估算 LLM 所需的 GPU 内存（M），请使用以下公式：

![来源](img/3ecc48112868dae537872717e7e70419.png)

[来源](https://techcommunity.microsoft.com/blog/machinelearningblog/fundamental-of-deploying-large-language-model-inference/4096881)

其中：

+   **M**：GPU 内存（以 GB 计）

+   **P**：模型参数数量（以十亿计）

+   **Q**：位精度（例如，8 位、16 位或 32 位）

+   **1.2**：额外内存需求的 20%额外系数

### **示例**

考虑使用 16 位精度（Q = 16）的 xAI 的 Grok-1 模型，该模型拥有 3140 亿个参数（P = 3140）：

![](img/8828592aa155983418b24898d2c23a6b.png)

因此，要在 16 位精度下部署 Grok-1，你需要惊人的 753.6 GB 的 GPU 内存。这清楚地显示了这些大规模模型的巨大资源需求！

## ***2024 年 GPU 内存规划速查表***

![由作者制作 - 此表提供了 2024 年即将推出的某些令人印象深刻的开源 LLM 的快照，突出了它们的规格和所需的 GPU 性能。](img/54cec3c273350388f516ad76f24702ae.png)

由作者制作 – 此表提供了 2024 年即将推出的某些令人印象深刻的开源 LLM 的快照，突出了它们的规格和所需的 GPU 性能。

从轻量级的模型如 OpenELM 到资源密集型的巨无霸如 Snowflake Arctic，上下文长度可达 128,000 个标记，使用 8 位精度可以大幅减少 GPU 内存需求，以便高效部署。

小型模型非常适合独立开发者或初创公司，而量化有助于在预算友好的硬件上实现大型模型。

## **简化你生活的关键要点**

1.  **降低精度可以节省大量资源**：使用 8 位精度可以大幅减少内存使用。但请注意，这可能会带来性能上的损失。这完全是关于权衡。

1.  **考虑额外开销**：公式中的 20%缓冲并不是为了好玩。它可以帮助你避免因内存不足而导致模型停滞等糟糕的情况。

1.  **选择适合你用例的正确模型**：如果你需要像文档摘要这样的应用的长上下文窗口，模型如 LWM 或 Jamba 可能是个不错的选择。但要注意它们的内存需求非常高。

## 结论

现在，你可以根据自己的需求进行自己的评估。如果你正在部署用于实时文本生成的模型，你不想出现延迟，更糟糕的是，整个应用程序崩溃。如果你在云端工作，优化 GPU 使用可以意味着随着时间的推移节省数千美元。这就是为什么理解这些内存估计非常重要。

* * *

## 喜欢这篇文章？这里有几种方式来表达你的喜爱：

+   **多次鼓掌** – 每一次都真正有帮助！👏

+   **关注**我在 Medium 上的内容，免费订阅以获取我的最新帖子。🗞️

+   让我们在**[LinkedIn](https://www.linkedin.com/in/maxime-jabarian/)**上建立联系，查看我在**[GitHub](https://github.com/MaximeJabarian)**上的项目，并在**[Twitter](https://x.com/Max_JB_AI)**上保持联系。

* * *

**参考文献**

[1] [Eugen Yan, Open LLMs: A Collection of Open-Source Models](https://github.com/eugeneyan/open-llms)

[2] [Hugging Face, Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard)

[3] [EleutherAI, Understanding Transformer Math](https://blog.eleuther.ai/transformer-math/)

[4] [Vokturz, Can It Run LLM?](https://huggingface.co/spaces/Vokturz/can-it-run-llm)

[5] [微软机器学习博客，部署大型语言模型推理基础](https://techcommunity.microsoft.com/blog/machinelearningblog/fundamental-of-deploying-large-language-model-inference/4096881)
