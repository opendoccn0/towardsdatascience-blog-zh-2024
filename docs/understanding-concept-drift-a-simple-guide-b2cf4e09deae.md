# 理解概念漂移：简单指南

> 原文：[`towardsdatascience.com/understanding-concept-drift-a-simple-guide-b2cf4e09deae`](https://towardsdatascience.com/understanding-concept-drift-a-simple-guide-b2cf4e09deae)

![Rui Alves 在 Unsplash 上的图片](img/8e31d8fc19fb68b3e3c89cd7aa94308d.png)

图片由 [Rui Alves](https://unsplash.com/@asfotosde1enorme?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上提供

概念漂移检测和适应是监控基于 AI 系统的一个关键阶段。

在本文中，我们将：

+   描述概念漂移是什么以及它在时间依赖数据中是如何产生的

+   探索验证延迟及其对变化检测过程的影响

+   使用 scikit-multiflow 展示变化检测示例

* * *

## 简介

机器学习模型隐含地假设了稳定性。它们期望测试或生产样本的分布与训练集相同。

然而，这个假设在具有时间依赖结构的现实世界问题中几乎从未得到满足。

在现实世界环境中，数据的分布往往会随时间变化。这种变化被称为**概念漂移**，它发生在各种应用领域。在商业领域，由于季节性效应或新兴趋势，消费者对一项服务的兴趣可能会发生变化。在金融领域，经济的变化会导致支出或信贷条件的变化。

当发生变化时，预测系统需要能够检测并适应这些变化。未能做到这一点可能导致模型准确性和可靠性的大幅下降。

![变量均值变化的示例。图片由作者提供。](img/55802e600770395950a58c46e37b60bf.png)

变量均值变化的示例。图片由作者提供。

解决概念漂移涉及两个步骤：

+   检测分布中的变化

+   调整模型以适应新的概念

在本文中，我们将探讨第一步。让我们先描述可能发生的变化类型。

* * *

## 概念漂移的类型

监督学习涉及使用输入和输出数据构建模型。输出数据是您试图建模的目标变量（Y）。例如，银行是否应该向某个特定个人发放贷款。输入数据（X）是描述请求该贷款的人的解释变量，例如个人的薪水。

分布的变化可以反映在 X、Y 或两者上。通常，这些变化被归类如下：

+   **协变量偏移（又称虚拟漂移）**：当输入数据的分布发生变化，但输出数据的分布没有变化时。因此，对于给定的输入，你可以期望与之前相同的输出。以下是一个关于房价预测的例子。大多数训练集包含特定建筑风格的房屋。在测试期间，其他类型的建筑风格变得更加普遍。尽管输入数据发生了变化，但协变量（特别是建筑风格）与价格之间的关系保持不变；

![概念漂移和虚拟漂移的可视化。图片来源这里。](img/ce77bf50da088c82d5d69f9684a252f2.png)

概念漂移和虚拟漂移的可视化。图片来源[这里](http://www.liaad.up.pt/area/jgama/reviewCD_methods.pdf)。

+   **标签偏移**：这是协变量偏移的逆情况。输出数据的分布发生变化，但输入数据的分布没有变化；

+   **概念漂移**：发生在输入和输出数据之间的关系发生变化时。因此，对于之前相同的输入，你期望输出有不同行为。以下是一个例子，如果房价崩溃，协变量与价格之间的关系将发生变化。

这些类型的改变不是互斥的。例如，概念漂移可能伴随也可能不伴随协变量偏移。

在任何情况下，基础数据分布与用于训练模型的分布不同。因此，最优决策规则也可能发生变化，你应该更新你的模型。

### 概念漂移是否等同于异常检测？

还不完全是这样。

分布的变化反映了生成数据的过程的变化。例如，消费者行为的转变。异常样本是指与典型行为显著偏离的样本，其中典型行为由某些分布定义。

* * *

## 验证延迟和标签访问

![图片由 Markus Spiske 在 Unsplash 上拍摄](img/12c7907e87ef65f8d369c46a7a0eeed3.png)

图片由[Markus Spiske](https://unsplash.com/@markusspiske?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上拍摄

你如何检测概念漂移？

大多数变化检测方法都是基于跟踪模型的性能。损失（例如，错误率）随时间监控。然后，如果损失显著增加，则发生变化。这触发了某些适应机制以更新模型。例如，完整的重新训练过程。

为了计算损失，你需要知道你正在预测的样本的标签。但是，在实时系统中，这可能是过于乐观的。在某些情况下，在预测提供后，标签很少（如果有的话）变得可用。

样本处理与真实标签到达之间的这段时间被称为验证延迟。验证延迟取决于应用领域。然而，在现实世界中遇到这个值可以忽略不计的情况是很少见的。在某些情况下，验证延迟可能长达数周。

![说明验证延迟过程。图片由作者提供](img/11c76b4377c0d9c35f1cc60771d6f83a.png)

说明验证延迟过程。图片由作者提供

在某些领域，标注所有记录的成本很高。更常见的是，它需要一个具有领域专业知识的人类标注员。或者，系统处理大量数据，这阻止了它们的完整标注。

因此，你可能无法为所有记录获取标签。一些样本存在所谓的无限验证延迟。

下面的图表总结了不同的标签可用性场景。

![](img/3f58378a368c6ecb4d1262231e14f965.png)

因此，如果难以获取标签，基于性能的变化检测可能不适用。

假设存在显著的验证延迟，并且你等待标记大多数记录。当你检测到变化时，已经做出了很多错误的预测。这可能会严重影响业务方面。

总的来说，在实时系统中获取真实标签是一个挑战。

* * *

## 使用 scikit-multiflow 进行变化检测

让我们看看如何检测变化的例子。在这里，我们将关注跟踪分类器的误差。scikit-multiflow 库为此问题提供了几种解决方案。

让我们先创建一个示例数据流。

```py
from skmultiflow.data.sea_generator import SEAGenerator

stream = SEAGenerator(classification_function = 2, 
                      random_state = 112, 
                      balance_classes = False, 
                      noise_percentage = 0.28)

X, y = stream.next_sample(1000)
```

首先，我们从数据流中获取 1000 个样本。以下是这个数据集的一个样本：

![数据流样本。图片由作者提供。](img/a7556d61d9ebb97aa5add14a8e95aa18.png)

数据流样本。图片由作者提供。

然后，我们使用数据集训练一个自适应随机森林。scikit-multiflow 框架与 scikit-learn 类似。

```py
from skmultiflow.meta import AdaptiveRandomForestClassifier

model = AdaptiveRandomForestClassifier()

model.fit(X, y)
```

在模型训练完成后，我们准备监控其性能。ADWIN（即自适应窗口）是一种流行的监控方法。其想法是在处理数据流时存储模型误差。ADWIN 跟踪损失，并在损失显著增加时触发警报。

这是如何做的：

```py
from skmultiflow.drift_detection.adwin import ADWIN

# creating an instance of ADWIN
change_detector = ADWIN()

# processing each instance of the data stream
while stream.has_more_samples():
    # getting a new sample
    X_i, y_i = stream.next_sample()

    # making the prediction
    pred = model.predict(X_i)

    # computing the accuracy for the sample
    err = int(pred != y_i)

    # adding the accuracy result to ADWIN
    change_detector.add_element(err)

    # checking if change occurs
    if change_detector.detected_change():
        print('Detected change') 
```

如果变化检测器触发警报，你应该更新你的模型。

* * *

## 吸收要点

变化检测和适应对于保持模型更新很重要。变化可以以不同的方式发生：在输入数据、目标变量或两者之间。

在选择检测机制时，你应该考虑验证延迟——从做出预测到获取标签需要多长时间。

如果跟踪模型性能是可行的，scikit-multiflow 有几种方法可以做到这一点。

感谢您的阅读，我们下次故事再见！

### 参考文献

[1] scikit-multiflow [ADWIN 文档](https://scikit-multiflow.readthedocs.io/en/stable/api/generated/skmultiflow.drift_detection.ADWIN.html#skmultiflow.drift_detection.ADWIN)

[2] Gama, João, 等人. "概念漂移适应的综述." *ACM 计算调查 (CSUR)* 46.4 (2014): 1–37.
