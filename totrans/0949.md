# 减少服务于大型语言模型的 Docker 镜像大小（第二部分）

> 原文：[`towardsdatascience.com/reducing-the-size-of-docker-images-serving-large-language-models-part-2-b7226a0b6514`](https://towardsdatascience.com/reducing-the-size-of-docker-images-serving-large-language-models-part-2-b7226a0b6514)

### 如何将“小型”Docker 镜像的大小再减少 10%

![由 Runway 生成的提示：船上装有两大一小两个集装箱。它们色彩鲜艳、生动、逼真。](img/0ae7295d5b26060518857e171937881c.png)

由 Runway 生成的提示：船上装有两大一小两个集装箱。它们色彩鲜艳、生动、逼真。

## 简介

这是对减少服务于大型语言模型的 Docker 镜像大小的主题的延续。[在我的上一篇文章](https://towardsdatascience.com/reducing-the-size-of-docker-images-serving-llm-models-b70ee66e5a76) [1] 中，我介绍了如何将 docker 镜像模型的大小从 7 GB 减少到 700 MB 以下。该解决方案通过将模型转换为 ONNX 格式并使用 `onnxruntime`（而非 `torch`）与 CPU 一起使用，消除了像 CUDA、cuDNN、cuBLAS、torch 和 triton 这样的重型库。

在这个故事中，我将介绍如何进一步将目标镜像的大小减少 10%。这可能会显得有些过度，因为 700 MB 已经是一个相对较小的镜像了。然而，这里提出的技巧可以更深入地了解服务于语言模型的 Docker 镜像。它们可以帮助理解运行模型所需的组件，并看到可能存在一些更轻量级的替代方案。

本故事中使用的脚本和资源也可在 GitHub [2] 上找到：

> [**GitHub – CodeNLP/codenlp-docker-ml：此存储库演示了如何创建一个小的 Docker 镜像…**](https://github.com/CodeNLP/codenlp-docker-ml)

***

## S-size Docker 镜像

让我们先回顾一下在 [1] 中提出的解决方案，它使我们能够将镜像大小减少到 700 MB 以下。

这里是实现 API 端点的 Python 代码：
