# 一种真实世界的新颖方法，用于增强推荐系统中的多样性

> 原文：[`towardsdatascience.com/a-real-world-novel-approach-to-enhance-diversity-in-recommender-systems-7968655d4581`](https://towardsdatascience.com/a-real-world-novel-approach-to-enhance-diversity-in-recommender-systems-7968655d4581)

### 推荐系统

![作者生成的 DALLE 图像](img/f5123be6c6e3916d853599e123fbf4ee.png)

作者生成的 DALLE 图像

### 两种推荐系统之间的选择

经过几周勤奋的工作，你终于有一个应得的空闲夜晚，可以尽情享受一顿美餐。两个朋友提供了餐厅推荐。一个朋友倾向于坚持传统的选择，很少冒险进入未知领域。一旦一个笑话落地，他们就会不断地重复，略有变化。虽然他们的品味是可靠的，但他们的推荐从未让你彻底印象深刻。这个第一个伙伴就像一个受**长尾问题**困扰的推荐系统；他们推荐的是大多数人可靠且可口的流行餐厅，但并不一定符合个人口味。

相反，还有那种总是拥抱风险的伙伴，他们随意地提出想法。你总是想知道他们的品味偏好。虽然他们推荐了一些令人印象深刻的餐厅，但也加入了一些相当糟糕的选项，所有这些都被同样的热情所传递。第二个伙伴就像一个推荐系统，它随意地提出建议，偶尔会有令人愉快的惊喜，但也会有失望。你晚上会跟随谁的建议？

在我的文章“[超越准确性：在长期用户保留中拥抱惊喜和新颖性](https://towardsdatascience.com/beyond-accuracy-embracing-serendipity-and-novelty-in-recommendations-for-long-term-user-retention-701a23b1cb34)”中，我讨论了超越仅仅准确性指标的重要性，以解决长尾问题并提升用户的推荐体验。在这篇文章中，我将讨论我在 Headspace Health 担任机器学习工程师时遇到的一个真实世界的实现案例。虽然有一篇在[Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/)下发布的[论文](https://thesai.org/Publications/ViewPaper?Volume=14&Issue=11&Code=IJACSA&SerialNo=2)深入探讨了实现过程，但我将解释每个决策背后的理由，并分享我们在过程中遇到的意外发现。

![由 Daniel Korpai 在 Unsplash 上的照片](img/a95829579ec8fa65afaa358b68d8306f.png)

图片由[Daniel Korpai](https://unsplash.com/@danielkorpai?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/person-holding-black-smartphone-aUmq85-2V7I?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)提供

### 问题

Headspace Health 拥有一个出色的内容创作团队，制作了大量多样化的内容。然而，我们的推荐系统严重受到长尾问题的影响，这意味着大量高质量的内容仍然被隐藏或未被发现。这为用户探索和参与设置了障碍，尤其是在发现新内容对于持续兴趣和增长至关重要的领域。显然，解决这一挑战对于提升用户体验和确保我们的平台在支持个人健康目标方面的有效性至关重要。

### 初始模型 – 为什么选择 TiSASRec？

我们的推荐系统采用了 **TiSASRec** 模型，代表时间间隔感知顺序推荐。

顺序推荐模型是一种在建议项目时考虑用户交互 **顺序** 的推荐系统。这与仅考虑项目本身或用户的整体偏好，而不考虑其动作顺序的传统模型形成对比。然而，顺序模型通常不会明确考虑这些交互之间的 **时间间隔**。

TiSASRec 的创建是为了 **强调时间间隔的重要性** 并修改了注意力机制以优先考虑与当前时间相关的信息。虽然 TiSASRec 最初优于之前的模型，但它逐渐开始 **偏向于较短、更受欢迎的内容，而不是较长、更专业的内容**。这种趋势导致推荐内容随着时间的推移变得重复和可预测。

### 解决方案

我们的目标是在不引入过多随机性或不一致性的情况下提高推荐内容的多样性。鉴于我们对 TiSASRec 的信心，我们采取了一种利用其捕获的上下文洞察力同时增强多样性的方法。我们的解决方案包括在模型输出周围实施一个包装器，我们称之为 "**语义采样**"。

![Dawit 在 Unsplash 上的照片](img/8b33a9d3c1d4e6705766e7ab09abdecf.png)

照片由 [Dawit](https://unsplash.com/@oneminch?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/a-cell-phone-with-a-picture-of-a-plant-on-the-screen-jeSjmGcuTRg?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 上提供

语义采样涉及从模型输出推荐标题和预告中提取语言嵌入。随后，我们计算了输出与库中所有其他内容片段之间的余弦相似度。内容选择基于包括与原始推荐语义相似度、流行度和各种基于多样性的指标在内的多种因素。

这种方法使我们能够扩大内容覆盖范围，同时确保与用户的关联性。

![图 2. 创用 CC BY 4.0 国际许可](img/4d7a547d7678932e2a2edb0865b31bdb.png)

图 2\. [Creative Commons Attribution 4.0 International License](https://thesai.org/Downloads/Volume14No11/Paper_2-Semantic_Sampling_Enhancing_Recommendation_Diversity.pdf)

### 选择正确的嵌入模型

我们通过检查余弦相似度分数的分布，对不同嵌入模型进行了测试。鉴于内容的健康导向性，我们预计相似度分数的范围会较窄。然而，我们旨在找到一个嵌入模型，它能够产生更广泛的分数范围，同时仍然表现出左偏分布，这与我们的预期相符。

最终，我们选择了 LaBSE，因为其分布符合我们的标准。这一决定还得到了 LaBSE 在释义相似度任务中出色表现的进一步支持，使其成为我们推荐系统的合适选择。

### 评估

一致认为，我们的最终目标仍然集中在参与度上。我们预计参与度可能会出现潜在的初始下降，但假设随着利基内容对相关群体的可见性提高，参与度将长期改善。然而，在增强内容可见性和多样性指标的同时保持参与度仍然是一个巨大的胜利。在最佳情况下，用户会遇到新内容并体验到愉快的惊喜，从而产生“意外发现”的感觉。相反，最坏的情况是用户注意到他们依赖的个性化内容有所下降，导致兴趣和信任的丧失。因此，除了参与度指标外，我们还跟踪了“超越准确性”的指标，包括覆盖率、熵、稀有性和列表内多样性（ILD），如前文所述。

为了评估性能，我们在 42 天的时间里进行了一项涉及大约 140,000 名控制用户和 140,000 名处理用户的 A/B 测试。主要指标是内容启动率，定义为用户与内容互动的次数除以内容向用户展示的次数。

### 结果

实施旨在增强推荐多样性的方法在现实世界中产生了显著积极的结果。

![图 3\. Creative Commons Attribution 4.0 International License 3.](img/23263a037b868fb79c4645d613aacc45.png)

图 3\. [Creative Commons Attribution 4.0 International License](https://thesai.org/Downloads/Volume14No11/Paper_2-Semantic_Sampling_Enhancing_Recommendation_Diversity.pdf) 3.

![表 I. Creative Commons Attribution 4.0 International License](img/3316c1c1ce28815806c5723a5b0618e2.png)

表 I. [Creative Commons Attribution 4.0 International License](https://thesai.org/Downloads/Volume14No11/Paper_2-Semantic_Sampling_Enhancing_Recommendation_Diversity.pdf)

### 高级性能摘要

+   覆盖率提高了 13.5–26.7%

+   熵提高了 19.2–22.1%

+   稀有性提高了 562.8–765.9%

+   ILD 提高了 2.8–8.8%

+   内容启动率提高了 2.26%

![表 II. Creative Commons Attribution 4.0 国际许可](img/68ec93c706b5a16b3e0f17624eeaf0d0.png)

表 II. [Creative Commons Attribution 4.0 国际许可](https://thesai.org/Downloads/Volume14No11/Paper_2-Semantic_Sampling_Enhancing_Recommendation_Diversity.pdf)

在所有指标上，引入语义采样后，性能提升明显。值得注意的是，我们之前被忽视的内容库中大约有 20%的内容现在被展示给用户。此外，尽管我们最初预期可能会有所下降，但内容启动次数的统计显著增加是一个令人愉快的惊喜。这一积极结果强调了所实施方法的有效性，证明了它不仅能够提高推荐多样性，还能在实验期间驱动用户参与度。

### 局限性

然而，尽管其有效性显著，但一个值得注意的局限性是可能忽视高度细分的内容或主题，这些内容或主题在当前的推荐中未得到代表。与图书馆中其他项目语义相似度较低的内容可能仍然未被发掘。这里有探索替代途径的机会，以解决这一差距，并进一步增加我们推荐的包容性和全面性。

![DALLE 由作者生成的图像](img/65c17ccb3b42a8ce93df4d5052d39395.png)

DALLE 由作者生成的图像

### 结论

本工作强调了理解用户行为以及个性化与偶然体验之间动态互动的重要性。我们采用的基于语义相似性的方法，相较于仅依赖基于多样性的度量标准进行重采样的方法，提供了一个更为细腻的解决方案。通过确保采样内容与用户偏好的项目在主题上具有相似性，我们保持了推荐的相关性和一致性。这一措施防止了引入可能对用户兴趣显得不协调或不相关的内容的可能性。关于个性化与偶然性之间平衡的研究，是推荐系统领域的研究人员和从业者探索的一个迷人的领域。我希望能激发进一步的创新，以改进推荐算法，更好地满足个人偏好，同时仍然引入新颖和意外的内容。
