# Scikit-learn 的 Dummy 模型

> 原文：[`towardsdatascience.com/the-dummy-models-of-scikit-learn-3001f54c48e9`](https://towardsdatascience.com/the-dummy-models-of-scikit-learn-3001f54c48e9)

Dummy 模型设置非常简单，同时还能提供检查机器学习模型性能的深刻见解。

在这篇文章中，我想解释 dummy 模型是什么以及如何在 scikit-learn 中使用它们。

![由 Nicolas Thomas 在 Unsplash 上的照片](img/2fc274af16d9ecb63f40f90edfcc8a80.png)

由[Nicolas Thomas](https://unsplash.com/@nicolasthomas?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

> 如果您喜欢或想用 scikit-learn 学习机器学习，请查看我关于这个神奇包的教程系列：
> 
> [**Sklearn 教程**](https://mocquin.medium.com/list/2e46a0e06b39)

*所有图片均为作者所有。*

## **什么是 dummy 模型？**

Dummy 模型是非常简单的模型，旨在用作基准来比较您的实际模型。基准只是某种参考点，以便进行比较。当您计算第一次交叉验证结果以估计模型性能时，您通常知道得分越高越好，如果第一次尝试得分相当高，那很好。但这种情况并不常见。

如果第一个准确度得分相当低——或者低于您想要的或预期的呢？这是否是因为数据？是否是因为您的模型？两者都是吗？我们如何快速知道我们的模型是否调得不好？

Dummy 模型旨在回答这些问题。它们的复杂性和“智能”非常低：想法是您可以与它们比较，看看您比“最愚蠢”的模型好多少。请注意，它们并不是故意预测愚蠢的值，它们只是做出最简单、非常简单的智能猜测。如果您的模型比 dummy 模型表现更差，您应该调整或完全更改您的模型。

一个简单的 dummy 回归器示例是始终预测训练目标的平均值，无论输入如何：这并不理想，但平均来说，它给出一个合理的简单猜测。如果您的实际模型比这个非常非常简单的方案表现更差，您可能需要审查您的模型。

## **Scikit-learn 中的 Dummy 模型**

scikit-learn 的 dummy 模型包相当简单：它只包含 2 个类：

+   一个`DummyClassifier`

+   一个`DummyRegressor`

![scikit-learn 中 dummy 模块的 API 文档相当简单。](img/28324a79485d7febd8edd99685c0f7ff.png)

scikit-learn 中 dummy 模块的 API 文档相当简单。

这些是暴露 scikit-learn 中**estimator API**的类：它们是实际模型，可以使用`.fit`方法从训练集中学习，并使用`.predict`方法根据新的输入预测目标。**换句话说，它们的工作方式与您使用 Pipeline 创建的典型模型一样**，例如。

注意，正如我们将在下面更详细地看到的那样，这两个虚拟估计器都接受一个 **`strategy`** 参数。这个策略允许创建不同的虚拟模型变体，例如，使用 `mean` 策略的虚拟回归器总是预测训练目标的平均值，或者允许我们指定模型应该始终预测的特定常量。

换句话说，sklearn 提供了多个虚拟回归器和多个虚拟分类器模型。

**对于大多数策略，虚拟估计器在训练时只使用 y 目标值，并且在预测时永远不会使用 X 测试集。**我们将在下面看到这一点。

## **虚拟回归器**

DummyRegressor 类可以使用 4 种不同的策略进行实例化，这些策略的名称相当直观。对于任何新的样本 x_i，这个虚拟模型简单地返回它在训练期间学习到的值，并且完全忽略样本的内容：

+   **`mean`**: 总是返回训练目标的平均值

+   **`median`**: 总是返回训练目标的中位数

+   **`quantile`**: 总是返回训练目标的指定分位数

+   **`constant`**: 总是返回一个指定的常量值

![DummyRegressor 策略的预测方法。](img/bb4b4b0a6d0f3cf78681ba77d3f95686.png)

DummyRegressor 策略的预测方法。

让我们专注于一个使用 `mean` 策略的例子。
