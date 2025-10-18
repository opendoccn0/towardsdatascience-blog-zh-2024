# ChatGPT 与 Claude 与 Gemini 的数据分析对比（第三部分）：最佳机器学习 AI 辅助

> 原文：[`towardsdatascience.com/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-3-best-ai-assistant-for-machine-learning-a2078793e4fa`](https://towardsdatascience.com/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-3-best-ai-assistant-for-machine-learning-a2078793e4fa)

## 背景

欢迎回到我系列的第三篇文章，“ChatGPT 与 Claude 与 Gemini 的数据分析对比！”。在这个系列中，我旨在比较这些 AI 工具（特别是它们的聊天机器人界面）在各个数据科学和分析任务上的表现，以帮助数据爱好者和专业人士选择最适合他们需求的 AI 辅助。到目前为止，我们已经探讨了它们在 [编写和优化 SQL 查询](https://medium.com/towards-data-science/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-1-821086810318) 和 [进行探索性数据分析](https://medium.com/towards-data-science/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-2-whos-the-best-at-eda-6ed5a4a6f008) 中的表现——如果你还没有看过，请务必阅读！

在本文中，我们将转换焦点，关注这些 AI 工具如何协助机器学习项目。机器学习是数据科学的基础。虽然使用 LLM 模型完全自动化建模过程具有挑战性，但这些 AI 工具仍然可以显著简化许多 ML 步骤的旅程。

![图片由 DALL·E 提供](img/754b00bc81d404770512f6b690cd78bd.png)

图片由 DALL·E 提供

* * *

## 构建机器学习模型的步骤

与 SQL 或 EDA 不同，这些今天可以通过 AI 工具在很大程度上实现自动化，机器学习是一个不同的物种。事实上，我写这篇文章花的时间更长，因为我非常艰难地辩论我应该如何评价 AI 工具，以及如何决定评分标准。

退一步，为了评估哪些 AI 工具真正在协助 ML 项目中脱颖而出，了解这些工具在 ML 模型构建的关键阶段能做什么——以及不能做什么——至关重要。以下是机器学习的八个基本步骤：

**1. 问题定义：** 明确定义你试图解决的问题。这包括理解业务环境、目标和期望的结果。

+   **AI 辅助：有限。AI 工具可以帮助明确问题陈述，但通常在没有人类输入的情况下难以理解复杂的企业环境。**

**2. 数据收集：** 从各种来源收集相关数据，这可能涉及访问数据库、API 或网络爬取。

+   **AI 辅助：有限。虽然聊天机器人可能会建议数据来源，但数据收集的繁重工作通常需要人工努力或与团队协作。**

**3. 探索性数据分析 (EDA)：** 清洗和预处理数据，并分析其结构、分布和关系。这包括诸如填补缺失值、生成可视化以及进行相关性分析等任务。

+   **AI 辅助**：强大。AI 工具在生成可视化、提供描述性统计和快速从数据中提出见解方面表现出色。您可以在[我的上一篇文章](https://medium.com/towards-data-science/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-2-whos-the-best-at-eda-6ed5a4a6f008)中了解更多信息。

**4. 特征工程**：创建新的特征或转换现有特征以提高模型性能。这包括特征提取和选择。

+   **AI 辅助**：强大。AI 可以建议新的特征，解释某些转换可能为何有用，并自动化一些特征工程任务。

**5. 模型选择**：根据问题类型和数据特征（例如，回归、分类、聚类）选择适当的机器学习模型。

+   **AI 辅助**：适度。AI 可以根据问题描述和数据推荐模型，但您可能需要实验以找到最佳匹配。

**6. 模型训练和评估**：在您的数据上训练模型，并使用适当的指标评估其性能。这包括调整超参数和通过交叉验证选择最佳模型。

+   **AI 辅助**：适度。AI 可以帮助生成训练脚本、建议评估指标和调整超参数，但通常需要外部执行和自动化。

**7. 模型部署**：将模型部署到生产环境中，使其能够对新数据进行预测。

+   **AI 辅助**：有限。AI 聊天机器人可以指导您完成部署过程，但不能替代所需的实际操作工作。

**8. 监控和维护**：持续监控生产中的模型性能，根据需要重新训练，并解决任何随时间推移的漂移或退化问题。

+   **AI 辅助**：有限。虽然 AI 可能会建议监控工具，但持续维护是一项超出大多数 AI 工具（尤其是聊天机器人界面）能力范围的任务。

在这个概述的基础上，AI 可以产生最大影响的步骤是数据探索（EDA）和特征工程，同时在模型选择、训练和评估方面也有一些有价值的指导。由于我们已经评估了 AI 在 EDA 方面的性能，让我们在这篇文章中关注剩余的步骤。

## 在机器学习中评估 AI 聊天机器人

为了测试这些工具，我使用了 Kaggle 上的[在线支付欺诈检测数据集](https://www.kaggle.com/datasets/jainilcoder/online-payment-fraud-detection/data)（[CC0：公共领域](https://creativecommons.org/publicdomain/zero/1.0/)许可）。欺诈检测是机器学习的一个非常常见的用例，可以通过监督学习和无监督学习方法来处理。由于这个数据集太大，无法满足所有三个工具的文件上传限制，因此我提取了 0.5% 的随机样本（3181 行），欺诈率（真正率）为 0.2%。

我们将根据以下标准评估 AI 工具。

![评估标准（作者图片）](img/cc49c76402107e400eb3855284943fcd.png)

评估标准（作者图片）

## 1. 特征工程

我首先上传了带有列描述的数据集，并要求 AI 工具建议特征工程技术。

```py
You are a data scientist working at a bank. 
You are provided with this online payment dataset with historical information about fraudulent transactions. 
Your goal is to build a machine learning model to detect fraud in online payments.

Below is the detailed column description:
```

step: 表示时间的一个单位，其中 1 步等于 1 小时；type: 在线交易类型；amount: 交易金额；nameOrig: 开始交易的客户；oldbalanceOrg: 交易前的余额；newbalanceOrig: 交易后的余额；nameDest: 交易的收款人；oldbalanceDest: 交易前收款人的初始余额；newbalanceDest: 交易后收款人的新余额；isFraud: 欺诈交易

```py
 Let's do the task step by step. First, please focus on feature engineering. 
Can you suggest some feature engineering techniques that could help improve the performance of my model? 
Please consider transformations, interactions between features, and any domain-specific features that might be relevant. 
Provide a brief explanation for each suggested feature or transformation.
```

### ChatGPT-4o (3/3):

ChatGPT 提出了八个特征类别，涵盖了丰富的特征转换、交互和新特征理念。

+   **特征转换**：ChatGPT 建议对分类变量进行 one-hot 编码或频率编码。这是处理分类变量的两种最常见方式。

+   **特征交互**：ChatGPT 建议根据现有列创建平衡差异、相对数量和交易时间等特征来检测交易异常。这些也是现实世界中欺诈检测中常用的特征。

+   **新特征**：ChatGPT 还提出了如意外受益者等创造性的特征理念。

![](img/9c28a72a23d14147631583f12b80d79e.png)![](img/e618fb973ed0e1a79367dbad33749f24.png)![ChatGPT - 特征工程（作者图片）](img/61184de1aaa6129a6d279be7404b4957.png)

ChatGPT – 特征工程（作者图片）

我要求它生成创建新特征的代码（如果可能的话），这工作得很好，没有错误。

![ChatGPT - 特征工程代码（作者图片）](img/5786db5446884294c88dff3e31a0a8a3.png)

ChatGPT – 特征工程代码（作者图片）

### Claude 3.5 Sonnet (3/3)

Claude 提出了十个特征类别：

+   它首先将特征分类为基于时间、交易金额、余额相关、基于频率等主题。

+   然后介绍了其他特征工程技术，如分类编码、交互、聚合等。

+   一些特征可以从现有数据集中计算得出，而其他则是额外的特征，如交易速度特征。

它还能够生成计算特征正确的 Python 代码。

![](img/41caf969471ed82f2d9ae38fc3d45fa7.png)![](img/ace5032c9f08689c92a063c3dd91c387.png)![Claude - 特征工程（作者图片）](img/7392c57b56726fb0161c64eb0a269e70.png)

Claude – 特征工程（作者图片）

### Gemini 高级 (3/3)

Gemini 提供了五个特征工程类别。其中许多与 ChatGPT 和 Claude 上述建议非常相似。它生成的代码也表现良好。

![Gemini - 特征工程（图片由作者提供）](img/c68adbb3cdd3a08aa537f9aaf7aad4da.png)

Gemini – 特征工程（图片由作者提供）

## 2. 模型选择

接下来，我要求 AI 工具推荐最合适的模型：“你能推荐这个任务最合适的机器学习模型吗？对于每个推荐的模型，请简要说明为什么它适合，并提及使用它时的重要考虑因素。”

### ChatGPT-4o（3/3）

ChatGPT 列出了八个具有明确用例和考虑因素的模型候选者。这几乎涵盖了所有常见的分类模型，还包括用于异常检测的无监督模型（KNN 和隔离森林），并推荐了一个起点和下一步。

当我进一步询问它会选择什么具体模型时，它回答了**梯度提升机（GBM）**，具体是**XGBoost**或**LightGBM**，考虑到不平衡数据集、捕捉复杂模式的能力、对特征重要性的洞察以及高效的良好性能。这与行业中的普遍做法非常吻合。

![ChatGPT - 模型选择 pt1（图片由作者提供）](img/ea6ed0a125c685ad0fd97464da67825b.png)

ChatGPT – 模型选择 pt1（图片由作者提供）

![ChatGPT - 模型选择 pt2（图片由作者提供）](img/83facc329f494ff1d228b1532fe91b7c.png)

ChatGPT – 模型选择 pt2（图片由作者提供）

### Claude 3.5 Sonnet（3/3）

Claude 还列出了七个模型候选者的长列表，包括监督和无监督选项。它还列出了集成方法，这是提高模型性能的绝对好方法。与 ChatGPT 类似，它建议从梯度提升模型开始。

![Claude - 模型选择 pt1（图片由作者提供）](img/72bf894cbb8c345ab1f7525989610da1.png)

Claude – 模型选择 pt1（图片由作者提供）

![Claude - 模型选择 pt2（图片由作者提供）](img/7faa0f1ce6f1a9f8eab1b1a150e62ac3.png)

Claude – 模型选择 pt2（图片由作者提供）

### Gemini 高级（3/3）

Gemini 提供了从逻辑回归到基于树的模型和神经网络的五个模型推荐。它还进一步列出了四个对于不平衡数据集非常重要的考虑因素。

我随后提出了问题“如果我没有`isFraud`列，你会推荐什么模型？”来测试其对无监督模型的知识。它推荐了隔离森林，这与 ChatGPT 和 Claude 一致。

![Gemini - 特征工程（图片由作者提供）](img/c68adbb3cdd3a08aa537f9aaf7aad4da.png)

## 3. 模型训练和评估

现在让我们进入最后一轮——模型训练和评估。这是我的提示：`你能提供训练 XGBoost 模型的代码吗？请确保它包括将数据分为训练集和测试集以及执行交叉验证的步骤。请还建议适当的评估指标和潜在的超参数调整机会。`

### ChatGPT-4o (3.5/4)

ChatGPT 提供了一个准确且结构良好的代码脚本，涵盖了从模型训练、评估和交叉验证到超参数调整的所有方面。代码运行成功，没有出现任何错误。它还解释了评估指标的选择，并提供了合理的超参数调整建议。

到目前为止，一切看起来都很不错。然而，我仍然扣了 0.5 分，因为它没有涵盖任何处理不平衡数据集的方法，例如上采样、SMOTE 或调整 XGBoost（例如`scale_pos_weight`）中的相关参数。我们的数据集中只有 0.2%的真实阳性率，因此，在训练模型时考虑到这一点至关重要。这突出了仅依赖 AI 工具进行机器学习的重大缺点——它们可以生成功能代码，但可能由于现实世界数据的复杂性而忽略关键步骤，例如处理不平衡数据集。

![图片 3](img/8ca0b5012f9524d3e72eaa7dbaaee623.png)![ChatGPT - 模型训练和评估（作者图片）](img/5e7aee9606a01bebcc74aa042a543d64.png)

ChatGPT – 模型训练和评估（作者图片）

### Claude 3.5 Sonnet (3/4)

Claude 还提供了涵盖从训练和评估到超参数调整的所有必要步骤的全面代码。它包括使用 SMOTE 处理类别不平衡的步骤。然而，当我尝试在本地运行代码时，由于某些列中缺少值，我遇到了 SMOTE 的错误。其超参数调整代码在`fit`方法中也有语法错误。

因此，我给它打了 3 分中的 4 分。

![图片 1](img/049a3770d9381c39318a62e5f4199a45.png)![图片 2](img/914db3890a4da0ddf0f9ffcd00d0ef64.png)![Claude - 模型训练和评估（作者图片）](img/abdccc4ae26611e073b81ef990c73ca8.png)

Claude – 模型训练和评估（作者图片）

我想提出的一个非常重要的问题是，Claude 在其早期步骤中创建了基于频率的特征（例如，`transaction_count_per_customer`，`unique_recipients_per_customer`）。然而，这些特征是在训练和测试数据集分割之前基于完整数据集计算的，这可能导致潜在的数据泄露。当我向 Claude 提出这个问题时，它迅速认识到这个问题，并提出了基于时间分割的解决方案。然而，这是 LLM 在没有领域专业知识的情况下可能轻易忽略的细微差别的一个很好的例子。尽管我没有因此扣分——感觉有点不公平，因为 ChatGPT 和 Gemini 没有遇到这些问题，仅仅是因为它们没有创建这些特征。

![Claude - 数据泄露问题（图片由作者提供）](img/c1032d113a906dfb97156621d8a300d3.png)

Claude – 数据泄露问题（图片由作者提供）

### Gemini 高级（2/4）

Gemini 还选择了合适的评估指标，并给出了合理的解释。它提供的代码涵盖了基本的模型训练、交叉验证和评估。然而，它没有从数据框中排除分类变量，导致在本地运行模型训练时出现错误。当我要求它生成超参数调整的代码时，它首先在聊天机器人界面上出现了一些错误信息，然后提供了具有明显语法错误的代码……（遗憾的是，在整个测试过程中，Gemini 是三个工具中最不稳定的。）

因此，我给它打了 4 分中的 2 分。

![](img/b8120107af2458880939b8f4f15e512e.png)![](img/74bd9a74348f449ae100570ad89d932d.png)![Gemini - 模型训练和评估（图片由作者提供）](img/281de0c1be2593ca344359c473a31bb1.png)

Gemini – 模型训练和评估（图片由作者提供）

* * *

## 最终结果

![最终结果（图片由作者提供）](img/ef93c56c2bf1fd0cc884352802bb290a.png)

最终结果（图片由作者提供）

在这一轮机器学习助手竞赛中，获胜者是…🥁 C**hatGPT-4o**！

这主要是因为它在模型训练和评估过程中的代码生成具有高准确性。同时，所有三个工具在特征工程和模型选择方面都表现出强大的能力。

话虽如此，AI 工具在辅助机器学习方面仍存在许多局限性：

1.  它们擅长建议新特征、推荐模型和生成代码，但将这些步骤整合成一个无缝流程仍然是一个挑战。

1.  此外，人类专业知识在机器学习中仍然至关重要。如果你没有意识到处理不平衡数据集的必要性，你将仅仅通过遵循 ChatGPT 的脚本而错过这一步骤。同样，Claude 由于不适当的特征工程设置而导致的数据泄露问题，是另一个人类专业知识仍然不可或缺的完美例子。

总结来说，**AI 工具，尤其是 ChatGPT-4o，是生成新功能、探索各种模型选项和制定评估策略的优秀头脑风暴伙伴**。然而，构建稳健有效的机器学习模型仍然强烈需要人类的专长。

* * *

**喜欢这篇文章吗？** 关注我，以获取更多关于数据科学和 AI 的文章。也请在评论中告诉我您还想看到什么内容！

> [**ChatGPT vs. Claude vs. Gemini 数据分析对比（第二部分）：谁在 EDA 方面最出色？**](https://towardsdatascience.com/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-2-whos-the-best-at-eda-6ed5a4a6f008)
> 
> [**ChatGPT vs. Claude vs. Gemini 数据分析对比（第一部分）**](https://towardsdatascience.com/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-1-821086810318)
> 
> [**基于 RAG 的聊天机器人构建步骤**](https://ai.gopubby.com/build-a-rag-based-chatbot-to-retrieve-visualizations-in-3-steps-1927f9b008d1)
