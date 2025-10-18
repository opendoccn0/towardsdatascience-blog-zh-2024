# 网络科学快速指南

> 原文：[`towardsdatascience.com/a-quick-guide-to-network-science-709e516c6896`](https://towardsdatascience.com/a-quick-guide-to-network-science-709e516c6896)

在这篇文章中，我想列出一份简要但全面的材料推荐清单，以启动你在网络科学学习旅程中的学习。

在简要介绍网络科学领域之后，我将列出五本书，包括该领域的基础、技术，甚至实战编程组件。然后，我将继续介绍五个常用于网络科学的 Python 工具，为你网络科学的旅程奠定实践基础，并以我强烈推荐的五个教程结束这一选择。

## 网络科学是什么？

网络科学可能只是被称为连接的科学。任何复杂系统背后都隐藏着网络，从社会到城市到我们的神经系统。网络科学提供了一个通用的定量框架来分析和理解这些系统中的各种模式。今天的网络科学已经在从医学到人力资源、从多媒体到城市规划、从政策制定到欺诈检测的各个领域找到了应用。

这样的网络通常由离散数学领域的图来建模。这些图是节点和连接的抽象结构，构成了它们自己的科学领域，即图论。然而，对于任何数据科学家来说，真正有趣的部分在于我们将这些图形——数学骨骼——与数据相结合。在接下来的几节中，我将回顾过去近十年中我发现最有用的材料，以理解网络科学的理论概念和实际应用。

## 五本书

首先，我想简要介绍五本书，我相信这些书可以帮助你从历史和理论到技术和编码部分，开始网络科学的学习之旅。

**《链接》——阿尔伯特-拉斯洛·巴拉巴西（2002）**

我认为在许多人的观点中，网络科学的奠基之作是**《链接》**，由阿尔伯特-拉斯洛·巴拉巴西所著。这本书于 2002 年出版，由该领域的第一位先驱之一撰写，被企业、政治领袖和学者广泛使用。在 15 个章节中，恰当地称为“链接”，他描述了整个网络科学的起源以及科学研究如何开始使用数据针对现实生活中的网络。他深入探讨了所谓的“小世界”的出现，讨论了不同网络的弹性，剖析了互联网作为网络的多方面——以及更多。

在[这里](https://www.amazon.com/Linked-Everything-Connected-Business-Everyday/dp/0465085733)获取您的副本。

**《六度分隔》——邓肯·J·沃茨（2004）**

“六度分隔”这个术语，意味着在地球上随机挑选的每个人都可以通过五个人（和六个连接）连接起来，可能是网络科学中最著名的发现之一。虽然这个想法几乎有一个世纪的历史，但定量、基于数据的证据——以及我们生活的小世界的完整理论。这本书深入探讨了各种网络的本质，从计算机网络到恐怖组织、流行病到金融市场崩溃，为我们提供了一个令人耳目一新的视角，展示了网络在我们生活中的主要作用。

在[亚马逊](https://www.amazon.com/Six-Degrees-Science-Connected-Age-ebook/dp/B00256Z3B8/ref=sr_1_1?crid=2V2QOV1KZGNKW&dib=eyJ2IjoiMSJ9.6NqENnko-klKt96JIyHBNBb39CQ1oIRGAXzOreMECdBU6Apstes9Ppg4iZ7iGe61T3jxYujkGp4LEfY0lPV9R-Qgv9ac-6euhqkNSCj5dLxEInuUW_SF38iOBDuMxiUaRsn9n4VRxPdHLQc57iqvYQ.I_CZX5lJ34cQs0XVGMKOeTTkqTU8hBKRtqXYZM2107k&dib_tag=se&keywords=Six+Degrees+%3A+The+New+Science+of+Networks&qid=1732470651&s=books&sprefix=six+degrees+the+new+science+of+networks%2Cstripbooks%2C334&sr=1-1)购买你的副本。

**连接点线 – 米兰·亚诺索夫（2024**）

这部作品，比巴拉巴西学派晚了二十年，旨在深入探讨智能手机、应用程序和其他数字工具时代我们日常生活的相互关联性，从我们的社交互动到我们的工作习惯，追踪一切。因此，它为非技术但技术娴熟的读者提供了一个详细的预览，展示了网络——无论是社会、职业还是技术——如何出现、演变，有时甚至消失，并通过有趣和娱乐的例子来阐述这一点，从好莱坞精英之间的爱情三角关系到《权力的游戏》角色的命运。

在[亚马逊](https://www.amazon.com/Connecting-Dots-networks-algorithms-world/dp/B0DNYJ7KMQ)!上找到它！

**网络科学 – 阿尔伯特-拉斯洛·巴拉巴西（2016**）

虽然《链接》是任何对网络思维感兴趣的人的绝佳开胃菜，但 2016 年出版的《网络科学》是一本全面的网络科学教科书。这是为那些喜欢数学并渴望学习复杂网络背后的所有技术计算（通常根植于物理学）的人准备的。这本书附带一个免费的[在线网站](https://networksciencebook.com/)和许多动手练习。至于内容，它按时间顺序贯穿了该领域的演变，与《链接》相呼应——从该领域的诞生开始，然后深入探讨最广泛使用的网络建模类型，包括统计特性和网络中的度分布和社区检测等数学概念。

你可以在 [Amazon](https://www.amazon.com/Network-Science-Albert-L%C3%A1szl%C3%B3-Barab%C3%A1si/dp/1107076269/ref=sr_1_1?crid=1DKJS6KN507EP&dib=eyJ2IjoiMSJ9.uxcYfbmJRy8QMzCXljz4aD0bwGHg9sxg9-4cjWb_9WmUC1ZnC9BnQvxbnnbeT55L8sTA8IDGFi9XlV67l_2nK6SOZWUQS7E7j4hmczPnYWLsh6U6Bnmkx5MvRoMlALNUM9kf-hLjWF82SNg1kVdnyA.Cd-YZgfzP1RFPXzOqsfL-kKHYVpnWmXESni1dlcHnRw&dib_tag=se&keywords=barab%C3%A1si+networks+science&qid=1732469497&s=books&sprefix=barab%C3%A1si+network%2Cstripbooks%2C279&sr=1-1) 上找到这本大尺寸书籍。

**《Python 网络科学——大卫·尼克博克（2023）**》

这本书，副标题为“大卫·尼克博克使用网络科学、社会网络分析和机器学习探索我们周围的网络”，可能是你网络科学之旅的下一个完美步骤，因为这是一本完全技术性的 Python 网络分析食谱。通过遵循这本书的步骤，你将掌握从数据创建网络、可视化和分析它们、将它们与机器学习工具结合以及得出定量见解的必要技能——所有这些都在 Python 中完成。

在 [Amazon](https://www.amazon.com/Network-Science-Python-networks-analysis/dp/1801073694/ref=sr_1_1?crid=3INR4BK4PMU5V&dib=eyJ2IjoiMSJ9.Xko9LOrITrWCbp2f2Yr3njdW5AXMSdqzNmf3V2Mf-5IB371XAVOSvOt1ZyerGQaOu1zAPuE42eq5owHYCOKRKNlfdWhKvcaTTgSkZO-HbmIq8Bzw0XHWlUxPsUjC33sIkgCCrWJewF-kN1oeI5lOGlPqE5VxKqRFBw5_tzqkRIEh9DeC59_LPN38C5n2SHKLCpauhoVmIlt5FggwCL7lEsztkxGqkthBGit1wuw8_6A.n_3oDZxNTk083xT9np0fr2ndRO2JjBktmR-ZBCi0Alk&dib_tag=se&keywords=networks+science+in+python&qid=1732469750&s=books&sprefix=networks+science+in+python+david+krobrockner%2Cstripbooks%2C213&sr=1-1) 购买你的副本。

## 五个工具

现在我们正从网络科学的高级学习材料转向更实用的内容，我想将你的注意力引向五个工具，这些工具到目前为止一直是我在日常网络科学工具箱中最常使用的访客。

![来源：以下链接的文档](img/5490a5ade226f8216cc4d05650bb2758.png)

来源：以下链接的文档。

**[NetworkX](https://networkx.org/)** 是最常用且推荐使用的 Python 网络分析库。它非常易于使用，用户友好，几乎就像你在用英语说话一样。它还集成了 Matplotlib，允许你快速可视化你的网络——在适度美观的水平上。该包的一个主要缺点是其计算速度和性能——根据你运行算法的类型，对于较大的网络，它可能非常慢。

**[iGraph](https://igraph.org/)** 是我分析网络时第二常用的工具。虽然它是用 C 语言编写的，在 R 中使用相对容易，但在 Python 中使用 NetworkX 进行代码开发可能需要更多的挖掘。然而，对于较大的网络，这种额外的努力绝对值得——iGraph 代码的计算速度优于 NetworkX。

**[graph-tool](https://graph-tool.skewed.de/)** 是你寻找更高效率工具的选择，因为这个库是用 C++实现的。此外，它还提供了一系列网络操作和统计工具，在我的职业生涯中，社区检测可能是最有用的一个。

**[构建网络骨架](https://www.michelecoscia.com/?page_id=287)**：在现实生活中的网络中，我们经常面临噪声数据以及过于密集连接的网络，其中包含无数微弱的连接。为了修剪网络并提升那些微弱且大多是噪声的连接，我最喜欢的工具就是骨架包，它能够在尽可能保留网络节点的同时，有效地去除那些统计上不显著的连接。

**[Gephi](https://gephi.org/)** 可能是使用最广泛的网络可视化软件。这是一个免费、点击即用的工具，它能够很好地处理表格数据和各种图形数据格式。尽管其设计简单，但 Gephi 创建的网络（如本文开头所示）可以达到相当高的水平——有些甚至进入了著名的艺术展览。

## 五个教程

![图片由作者提供](img/f230bffea70706fac2c44338a4c52370.png)

图片由作者提供。

最后，在最为实用的层面，我想收集五篇关于网络科学的教程，在这些教程中，你可以快速测试和回顾通过之前材料所获得的所有技能和学到的所有概念。

**[使用 NetworkX 导航网络：Python 中图的简要指南](https://towardsdatascience.com/navigating-networks-with-networkx-a-short-guide-to-graphs-in-python-c16cbafe8063)** – 在这篇文章中，Diego Penilla 分享了他的专业知识，并介绍了 NetworkX 的基础知识。首先，概述了基础知识——如何从头创建网络以及如何在 Python 中自定义网络可视化。然后，他还概述了一系列核心网络概念，例如识别网络社区和在网络图中找到最短路径。这是一个很好的入门指南。这是一篇关于基本网络分析的文章。

**[如何使用 Gephi 创建网络可视化：一步步教程](https://medium.com/data-analytics-at-nesta/how-to-create-network-visualisations-with-gephi-a-step-by-step-tutorial-e0743c49ec72)**，正如标题所暗示的，Izzy Stweart 带你一步步了解如何使用 Gephi 创建有洞察力的网络可视化，并通过截图进行了很好的说明，这可以成为 Gephi 的一个很好的入门文章。这是一篇关于基本网络可视化的文章。

**[《权力的游戏 ⚔️ 🐉 第一部分：使用 Networkx、Pyvis 和社区检测可视化网络》](https://medium.com/@rubentak/game-of-thrones-%EF%B8%8F-part-1-visualising-networks-using-networkx-pyvis-and-community-detection-a4f8fb37571b?source=search_post---------16----------------------------)** 由 Rubentak 撰写，探讨了非常吸引人的幻想数据集，并以此为例，展示了在 Python 中进行网络可视化的各种技巧和窍门。这是一份很好的资料，可以加深你在 NetworkX 方面的专业知识，这是一篇关于高级网络可视化的文章。

**[在语言共现网络中检测社区](https://towardsdatascience.com/detecting-communities-in-a-language-co-occurrence-network-f6d9dfc70bab)** 由 Harry Bitten 撰写，关注网络科学中最广泛讨论和探索的话题之一——如何识别所谓的社区，即聚集在一起的节点群。这个教程依赖于 iGraph，因此它对于提高你对该库的技能也非常有帮助。这是一篇关于高级网络分析的文章。

**[绘制奥斯卡获奖者的联系图](https://towardsdatascience.com/mapping-out-the-connections-of-oscar-winners-2690a571fe7e)** 展示了我们可以如何结合网络爬取和网络分析来绘制可能是最大的免费在线超链接知识源——维基百科。虽然这个例子侧重于挖掘奥斯卡获奖者之间的隐藏关系——这篇文章还提供了一个通用的配方，说明如何从公共数据中构建知识图谱。这是一篇关于网络分析和数据的文章。

## 摘要

在这篇文章中，我简要介绍了五本书籍，以获得对网络科学的更高级见解，然后开始聚焦于五种广泛使用的网络分析工具和库，最后列出了五个可以直接复习之前材料中学到的所有技能和知识的实战示例。
