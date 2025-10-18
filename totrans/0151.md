# 神奇的 Plotly 代码系列（第三部分）：长尾中的条形图突出显示

> 原文：[`towardsdatascience.com/awesome-plotly-with-code-series-part-3-highlighting-bars-in-the-long-tails-8e5116e36003`](https://towardsdatascience.com/awesome-plotly-with-code-series-part-3-highlighting-bars-in-the-long-tails-8e5116e36003)

*欢迎来到我的“Plotly 代码系列”的第三篇！如果你错过了第一篇，你可以通过下面的链接查看，或者浏览我的“一篇文章统治所有”来跟随整个系列或其他我之前写过的主题。*

> [**神奇的 Plotly 代码系列（第一部分）：条形图的替代方案**](https://towardsdatascience.com/awesome-plotly-with-code-series-part-1-alternatives-to-bar-charts-125502587690)
> 
> [**所有我的文章都在这里**](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

### 简短总结一下我为什么要写这个系列

我创建可视化图表的常用工具是 Plotly。它非常直观，从叠加轨迹到添加交互性。然而，尽管 Plotly 在功能上表现出色，但它并没有提供“数据新闻”模板，可以直接生成精美的图表。

> 这就是本系列的作用所在——我将分享如何将 Plotly 的图表转换为时尚、专业级别的图表，以满足数据新闻标准。

*PS 1：我与 Plotly 没有任何关联。它只是我日常使用的开源库工具。此外，我从中获得了许多灵感，比如[AddTwoDigital](https://www.addtwodigital.com/resources)代理机构提供的内容（这里也没有任何关联，只是对免费可用内容的欣赏）。*

*PS 2：除非另有说明，所有图片均由我创作*

* * *

## 一个虽小但确实重要的条形图

当人们想到条形图时，他们通常会想到具体且易于检测的条形。但是，关于那些处于劣势、安静地坐在队伍末尾的小条形图呢？当然，它的价值可能很低，但它可以讲述一个引人入胜的故事。

然而，当一个小条形图被更大的条形图和数字包围时，突出显示它可能会很困难。在这篇文章中，我将向你展示如何使用 Plotly 给这个小而强大的条形图带来应有的关注。毕竟，在数据可视化中，不仅仅是关于大小；更重要的是其重要性！

### 在这篇博客中我们将涵盖哪些内容？

1.  你将看到仅仅给这些小条形图上色是不够的。

1.  你将看到我们如何使用“突出显示”的概念来使这些条形图脱颖而出。

*PS：一如既往，代码和 GitHub 仓库的链接将在过程中提供。让我们开始吧！*

## 仅给条形图上色是不够的

在我之前的帖子 *[神奇的 Plotly 代码系列（第二部分）：给条形图上色](https://towardsdatascience.com/awesome-plotly-with-code-series-part-2-colouring-bar-charts-c511b8a2a156)* 中，我们介绍了如何使用颜色对比来让读者关注条形图的特定区域。然而，那是在假设有一个足够大的条形可以实际看到颜色对比的情况下。

想象一下，我们正在查看一系列数据，其中较低的数字实际上是最佳结果。例如，在新冠疫情期间，每 10 万患者拥有低死亡率是我们的目标。世界上大多数国家在这个指标上数字很高，除了少数国家，例如中国。数据看起来就是这样。

![来源：我们的世界数据](img/92849c4db31020e7915d89fe3dbb6a96.png)

来源：[我们的世界数据](https://ourworldindata.org/)

你稍后会看到条形图的样子，但你可以查看下面的默认图表，看看中国和新西兰的条形与巴西条形相比有多小。巴西的死亡率是中国的 200 倍！！

![](img/0c03fb674523528445d5fb839fd76cd2.png)

### 理论：颜色对比应该是有用的，但我们如何使用它？

+   **颜色对比是一种先天的视觉属性。**人类大脑天生就会立即在我们周围的环境中找出差异。对于条形图来说，我们的大脑会自然地比较条形的大小和颜色。因此，通过为中国和新西兰使用不同的颜色，我们应该直接引导读者的注意力到它们各自的条形上。

+   **但是，**如果条形足够小，那么你如何上色其实并不重要。**你的大脑会试图关注它能检测到的条形的差异。例如，它会比较巴西和法国。

## 第一次尝试——给小条形上色

在下面的图表中，你会看到我们刚才提到的效果。根据最佳实践，我们用另一种颜色突出了新西兰和中国，并在条形旁边添加了它们的数据标签。然而：

+   由于条形的大小与巴西条形相比如此之小，实际上很难检测到不同的颜色。

+   事实上，每次我看到这个图表，虽然我的眼睛多少会被新西兰和中国吸引，但它们也会再次向上移动到更大的条形上。也许是因为我的大脑比较懒惰，但我确实需要集中注意力才能实际上保持我的眼睛专注于如此微小的条形。

![小条形上的颜色对比并不那么有效。](img/50e65f07f6993791180688cc85ad0bbd.png)

小条形上的颜色对比并不那么有效。

## 解决方案——突出显示

记得你回到学校或大学时，面对一本厚重的书或一大堆 A4 纸吗？它们都覆盖着文字，没有对比。在这种情况下我做了什么？拿出我的魔法荧光笔。

![由 Jonas Von Werne 在 Unsplash 上的照片](img/03ae339634be1703466d61c53c0be84b.png)

图片由 [Jonas Von Werne](https://unsplash.com/@jonasvonwerne?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/three-different-colored-batteries-sitting-next-to-each-other-SpfiUSE0xJc?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 提供

如果我们将此作为灵感，并牢记颜色对比如何帮助我们，那么我们可以考虑为中国和纽西兰添加突出显示的区域。下面是我的建议方案。

![一个微妙的变化可以带来更多的价值](img/d44db78a3c49d1a15e4b171bad45827c.png)

一个微妙的变化可以带来更多的价值

### 为什么我认为这个图表更好？

+   通过将新西兰和中国的宽度与巴西相同，我们在一个大区域中添加了颜色对比。我们的眼睛很容易就能检测到它。

+   此外，一旦眼睛检测到这种颜色对比并聚焦于新西兰和中国，它们现在在对比巴西时的工作就更容易了。这是因为我们不必一定从底部的细柱子滚动到顶部的粗柱子。我们已经有巴西的宽度与中国的和纽西兰的类别处于同一水平。

### 如何创建此图表的提示

***如何不同地着色柱子并添加特定的文本标签***

+   简单地使用列表解析来设置`marker_color`和`text`参数

```py
fig = go.Figure(
  data=[
      go.Bar(
        y=df['Entity'],
        x=df['Deaths'],
        marker_color=['rgb(18, 22, 122)' if c_ in ['China', 'New Zealand'] else 'lightgrey' for c_ in df['Entity']],
        orientation='h',
        text=[f'<b>{deaths:,.1}</b>' if entity in ['China', 'New Zealand'] else '' for deaths, entity in zip(df['Deaths'], df['Entity'])],
        textfont=dict(color='rgb(18, 22, 122)'),
        textposition='outside',
        showlegend=False,
      )
  ]
)
```

***如何突出显示中国和纽西兰***

+   **1st**，你需要确定中国所处的位置。记住，这是一个类别，因此我们需要找到中国在哪里被绘制。

+   **2nd**，一旦你有了这个，因为你想要创建一个矩形，你需要指定高度。为此，我们计算`y0`和`y1`。我是通过从索引中添加和减去 0.5 来做到这一点的。

+   **3rd**，添加一个形状，确保`layer="below"`

```py
china_index = df[df['Entity'] == 'China'].index[0]
y0 = china_index - 0.5
y1 = china_index + 0.5

fig.add_shape(
    type="rect",
    x0=0,
    x1=df['Deaths'].max(),
    y0=y0,
    y1=y1,
    fillcolor="rgba(18, 22, 122, 0.3)",
    opacity=0.5,
    layer="below",
    line_width=0,
)
```

## 摘要

在这篇文章中，我们探讨了如何使用 Plotly 在柱状图中使小但重要的柱子突出。当处理很小的柱子时，仅靠颜色对比可能不够，结合突出显示技术可以引导观众关注关键数据点。关键收获是什么？

> 有时，即使是最小的数据点也值得被看到

并且有了正确的视觉工具，它们确实可以。现在，你已经拥有了转换图表的技术，帮助那些长尾值闪耀。

### 代码在哪里可以找到？

在我的仓库和实时 Streamlit 应用中：

+   Git 仓库：[`github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main`](https://github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main)

+   [Streamlit 应用](https://plotly-great-examples-fs7ctvf5zhvw44nniybkcb.streamlit.app/)

### 数据来源

+   来源：[我们的世界数据](https://ourworldindata.org/) (CC BY 4.0)

## 进一步阅读

感谢您阅读这篇文章！如果您对我的其他书面内容感兴趣，这里有一篇文章收集了我所有其他博客文章，按主题组织：数据科学团队和项目管理、数据故事讲述、营销与投标科学以及机器学习与建模。

> [**所有我的文章都在一个地方**](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

## 请保持关注！

如果你想在我发布新内容时获得通知，请随意在 Medium 上关注我或订阅我的 Substack 通讯。此外，我很乐意在领英上与你聊天!

> [**用我的最新数据科学相关内容获得通知**](https://medium.com/@joparga3/subscribe)
> 
> [**何塞的 Substack | 何塞·帕雷诺·加西亚 | Substack**](https://joseparreogarcia.substack.com/?r=48950f&utm_campaign=pub-share-checklist)

* * *

*最初发布于[`joseparreogarcia.substack.com`](https://joseparreogarcia.substack.com/p/awesome-plotly-with-code-series-part-95a).* 
