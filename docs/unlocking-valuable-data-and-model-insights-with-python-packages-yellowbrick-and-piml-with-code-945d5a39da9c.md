# 使用 Python 包 Yellowbrick 和 PiML 解锁有价值的数据和模型洞察力（附代码）

> 原文：[`towardsdatascience.com/unlocking-valuable-data-and-model-insights-with-python-packages-yellowbrick-and-piml-with-code-945d5a39da9c`](https://towardsdatascience.com/unlocking-valuable-data-and-model-insights-with-python-packages-yellowbrick-and-piml-with-code-945d5a39da9c)

![作者用 DALL-E 创建的图像](img/719d25140b33bf90f04f74cfb04b1c84.png)

作者用 DALL-E 创建的图像

> "我们重复做什么，就成为了什么。因此，卓越不是一次行为，而是一种习惯。" —— 威尔·杜兰特《哲学的故事》（1926 年）

本文将探讨*Yellowbrick*和 _PiML_ 的 Python 包如何帮助数据从业者更好地理解他们的数据和模型，解决各种数据和模型质量问题。即使在*LLMs*（大型语言模型）时代，这些模型可以执行许多数据科学任务，理解和利用如*Yellowbrick*和*PiML*这样的工具仍然很重要，原因如下：(a)它们提供了强大的数据模型视觉洞察力，(b)它们可以用作教育工具，特别是在分析模型性能的领域，(c)它们在成本和资源方面效率高，(c)它们提供数据隐私。所有培训和可视化都可以在内部进行，无需将数据传输到基于云的服务器。

我们将讨论的主题：

+   训练数据量是否足够用于分类任务

+   可视化分类性能受特定参数调整的影响

+   可视化聚类算法性能，包括聚类重叠和聚类距离。可视化特征在类别中的分布。

+   使用五种不同指标比较模型性能

+   全局和局部可解释性

+   识别模型的薄弱切片

+   模型可靠性分析

+   模型鲁棒性分析

+   模型分段诊断分析

## A. Yellowbrick

### A.1 分类

为了探索*Yellowbrick*的功能，我们将使用众所周知的公开数据集*wine*。它包含 178 行和 13 列。特征包括不同的葡萄酒特性，如‘颜色强度’、‘酒精’和‘苹果酸’含量。目标变量由表示 3 种葡萄酒类别的 0、1、2 表示。我们将首先使用葡萄酒数据集进行分类。我们将使用*RandomForestClassifier*，它给出了以下结果。
