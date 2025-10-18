# 使用 Python 进行 BERTtopic 主题建模

> 原文：[`towardsdatascience.com/topic-modelling-with-berttopic-in-python-8a80d529de34`](https://towardsdatascience.com/topic-modelling-with-berttopic-in-python-8a80d529de34)

![照片由 Harryarts 在 Freepik 上提供](img/18bbfe26b69ee64bdd541050633610dc.png)

照片由 [Harryarts](https://www.freepik.com/author/harryarts) 在 [Freepik](https://www.freepik.com/free-vector/modern-molecules-background_1186441.htm#fromView=search&page=2&position=26&uuid=5e3b0934-0d71-4782-bbf7-d1e739b45b27) 提供

**主题建模**（即文本数据语料库中的主题识别）自 *潜在狄利克雷分配（LDA）* 模型 [发布](https://www.jmlr.org/papers/volume3/blei03a/blei03a.pdf) 以来发展迅速。然而，这个经典的主题模型并没有很好地捕捉词语之间的关系，因为它基于 [词袋模型](https://miningthedetails.com/LDA_Inference_Book/word-representations.html) 的统计概念。最近的基于嵌入的 *[Top2Vec](https://github.com/ddangelov/Top2Vec)* 和 *BERTopic* 模型通过利用预训练的语言模型来生成主题，解决了其缺点。

在这篇文章中，我们将使用 [Maarten Grootendorst（2022）](https://arxiv.org/abs/2203.05794) 的 **BERTopic** 来识别政治演讲记录中代表主题的术语。它在各种语料库的主题建模指标上优于大多数传统和现代主题模型，并在 [公司](https://maartengr.github.io/BERTopic/usecases.html#intelligent-virtual-assistants)、学术界 ([Chagnon, 2024](https://www.sciencedirect.com/science/article/pii/S2949719123000419)) 和公共部门中得到应用。我们将通过 Python 代码进行探索：

+   如何有效地预处理数据

+   如何创建一个二元主题模型

+   如何探索随时间变化的最高频率术语。

## 1. 示例数据

作为示例数据集，我们将使用在 *Attribution 4.0 国际许可* 下发布的 *[Empoliticon: 政治演讲-语境与情感数据集](https://www.kaggle.com/datasets/efatazher/empoliticon-political-speeches-context-and-emotion)*，它是 [Efat 等人（2023）](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10141612) 论文的一部分。它包含来自美国、英国、中国和俄罗斯的总统/总理的 2010 个演讲记录。为了使主题模型更加专注，该子集仅包括来自俄罗斯的 556 个领导人的演讲：

![来源：Emopoliticon: 政治演讲-语境与情感数据集](img/acb534657bdade41a88fa2b200077b9f.png)

来源：Emopoliticon: 政治演讲-语境与情感数据集

## 2. 数据预处理

与文本数据集一起工作很复杂。仅仅清理就需要几个步骤，应该系统地从数据集中删除所有不必要的信息。在此处检查此项目的所有 [要求](https://github.com/PetrKorab/Topic-Modelling-with-BERTtopic-in-Python/blob/main/requirements.txt)。

**2.1. 修复 mojibake 错误**

*Mojibake*是日语中用来形容由于字符编码错误而产生的令人困惑的文本的词汇。以下是一个示例：

![Mojibake 示例](img/59aeb3f698825279108c9ca4093ae051.png)

Mojibake 示例

在清洁的初期就包括这一步是有用的。纠正编码相关的错误很简单：
