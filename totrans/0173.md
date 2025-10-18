# 双词云动画展示数据故事

> 原文：[`towardsdatascience.com/bigram-word-cloud-animates-your-data-stories-753649d5cf4d`](https://towardsdatascience.com/bigram-word-cloud-animates-your-data-stories-753649d5cf4d)

![来源：AnimatedWordCloud 库。图片由作者提供。](img/66930d7ed75b143ab906fe6d4551e32c.png)

来源：[AnimatedWordCloud](https://pypi.org/project/AnimatedWordCloud) 库。图片由作者提供。

**动画词云**以一系列图像的形式在视频文件中显示 n-gram 频率（文本语料库中的单词及其后续单词）随时间的变化。****它**对在源文本中出现频率更高的单词给予更大的重视，但它将数据集缩放以适应不同的数据集。原始的视觉方法使用了经典的 [词云](https://www.datacamp.com/tutorial/wordcloud-python) 的直观逻辑，并为图表添加了时间维度。它被设计用来探索在多个时期收集的文本数据集（称为** __ "时间序列文本数据"**）。

[Michael Kane](https://github.com/thisIsMikeKane) 开发了动画词频的核心框架，并将 *AnimatedWordCloud* (AWC) 库将可视化方法付诸实践。__ 新版本带来了重要更新：

+   ***数据缩放***：现在它更好地与不同大小和词频的文本数据集一起工作。

+   将 _n*gram* 参数（= 2）扩展以生成 ***双词云***

+   ***效率提升***（每个时期现在节省 220 帧，改进 Y 轴等）。

本文将简要介绍如何从产品评论的文本数据集中创建双词云动画。阅读我的 [主要框架](https://medium.com/python-in-plain-english/animated-word-cloud-a-novel-way-for-the-visualization-of-word-frequencies-6505418acbb3) 和 [单词](https://medium.com/p/1889fdeb97b8) 教程，了解更多关于动画词云的信息。

## 2. 应用场景

AWC 的早期版本已经被用来讲述以下故事：

+   **经济研究趋势**：自 1900 年以来发表在 A 类经济学期刊上的研究。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2F-2gH7Xfn0AI%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D-2gH7Xfn0AI&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2F-2gH7Xfn0AI%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2F-2gH7Xfn0AI%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D-2gH7Xfn0AI&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2F-2gH7Xfn0AI%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

+   **欧洲中央银行 (ECB) 通讯**：自欧元区启动以来，ECB 经济学家和研究人员的公开演讲。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FoOgEpGtsJaI%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DoOgEpGtsJaI&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FoOgEpGtsJaI%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FoOgEpGtsJaI%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DoOgEpGtsJaI&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FoOgEpGtsJaI%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## 3\. 双词动画词云

### 3.1\. 如何安装库

在新的**Python 3.8**虚拟环境中安装库以避免依赖冲突。它依赖于 Python 3.8，因为其可视化[要求](https://github.com/PetrKorab/Animated-Word-Cloud/blob/main/requirements.txt)。要使用 pip 安装，请使用以下命令：

```py
pip install AnimatedWordCloud
```

### 3.2\. 数据

对于 AWC 双词练习，我们将使用来自**Hugging Face**的**[亚马逊狗粮评论](https://huggingface.co/datasets/NiyatiC/amazon_food_reviews)**数据集，该数据集在[Apache-2.0 许可](https://github.com/huggingface/datasets/blob/main/LICENSE)下发布。示例子集涵盖了 2020-01-01 至 2021-04-16 的 305 条评论，可以从[这里](https://github.com/PetrKorab/Animated-Word-Cloud/tree/main/examples)下载。

下面是数据的样貌：

![图 3\. 亚马逊狗粮评论数据集](img/e3920e44538a127b50148ac1bf9e8722.png)

图 3\. 亚马逊狗粮评论数据集

### 3.3\. 产品评论分析

**产品评论**是公司非常有用的信息来源，因为它们包含了关于客户对产品（或服务）满意度的定性信息。

文本挖掘分析可以揭示具有**正面和负面意义**的双词组合，以及指示产品满意度**重要因素**的双词组合。阅读我之前关于使用 n-gram 和情感分析进行[客户满意度测量](https://towardsdatascience.com/customer-satisfaction-measurement-with-n-gram-and-sentiment-analysis-547e291c13a6)的 TDS 文章以了解更多信息。

> 发现具有正面意义的高频双词组合，例如，“highly satisfied”，“fast delivery”或“great service”，以及具有负面意义的双词组合，例如“poor quality”或“damaged products”，可能表明存在阻碍公司增长的重要问题。

现在，让我们为文本评论生成一个按**月频率**的双词动画词云，清理数据中的**英语停用词**，并去除其他**冗余字符串**（例如：“years old”，“year old”，“every day”，“Amazon”）：
