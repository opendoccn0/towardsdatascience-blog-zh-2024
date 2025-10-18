# 减小服务于大型语言模型的 Docker 镜像的大小

> 原文：[`towardsdatascience.com/reducing-the-size-of-docker-images-serving-llm-models-b70ee66e5a76`](https://towardsdatascience.com/reducing-the-size-of-docker-images-serving-llm-models-b70ee66e5a76)

（第一部分）

![由 Dominik Lückmann 在 Unsplash 提供的图片](img/9e13d603441cd35134638fb642d156c0.png)

图片由[Dominik Lückmann](https://unsplash.com/@exdigy?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供

## 简介

基于 Transformer 的模型，如**BERT**、**RoBERTa**或**T5**，为自然语言处理中的许多定制问题提供了最先进的解决方案。在生产环境中交付模型的一种常见方式是构建一个提供模型 API 的 Docker 镜像。该镜像封装了所需的依赖项、模型本身以及使用模型处理输入数据的代码。与大型生成模型（GenAI）相比，这些模型相对较小，**从 0.5 到 2 GB**。然而，当你按照直接的方式将模型作为 Docker 镜像部署时，你可能会对镜像的大小感到惊讶，其**可以达到 8 GB**。你是否想过为什么目标镜像如此之大，以及是否有方法可以减小其大小？在这个故事中，我将讨论为什么 Docker 镜像可能如此之大，以及如何减小其大小。

故事中使用的 Python 脚本和 Docker 文件的示例也在此存储库[1]中可用：

> [**GitHub – CodeNLP/codenlp-docker-ml: 此存储库演示了如何创建一个小的 Docker 镜像…**](https://github.com/CodeNLP/codenlp-docker-ml)

* * *

## 基线 Docker 镜像

让我们为语言检测模型构建一个简单的 Docker 镜像。以下是构建模型的一些假设：

+   我将使用一个训练好的模型：`papluca/xlm-roberta-base-language-detection` [2]。

+   我将利用 GPU 以获得最佳性能。

+   我将使用 FastAPI 提供一个简单的端点来处理单个文本。

这是构建镜像的 Dockerfile：
