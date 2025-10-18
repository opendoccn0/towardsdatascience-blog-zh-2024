# RAG 101：分块策略

> 原文：[`towardsdatascience.com/rag-101-chunking-strategies-fdc6f6c2aaec`](https://towardsdatascience.com/rag-101-chunking-strategies-fdc6f6c2aaec)

### 解锁您 RAG 工作流程的完整潜力

### 为什么、何时以及如何进行分块以增强 RAG

![如何分割球体？（使用 Cava 生成）](img/c6e1f1c44313a35780564bbd0e5b6939.png)

我们如何分割球体？（使用 Cava 生成）

大型语言模型在一次请求中可以处理的令牌最大数量被称为上下文长度（或上下文窗口）。下表显示了截至 2024 年 9 月的所有版本的 GPT-4 的[上下文长度](https://platform.openai.com/docs/models/gpt-4-turbo-and-gpt-4)（截至 2024 年 9 月）。虽然随着每次迭代和每个新模型的推出，上下文长度都在增加，但我们能提供给模型的信息仍然有限。此外，输入的大小与由 LLM 生成的响应的上下文相关性之间存在负相关关系，短而集中的输入比包含大量信息的长上下文产生更好的结果。这强调了将我们的数据分解成更小、更相关的块的重要性，以确保 LLM 能给出更合适的响应——至少直到 LLM 能够处理大量数据而无需重新训练。
