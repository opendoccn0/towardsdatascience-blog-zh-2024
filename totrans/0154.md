# Awesome Plotly with Code Series (Part 6): Dealing with Long Axis Labels

> 原文：[`towardsdatascience.com/awesome-plotly-with-code-series-part-6-dealing-with-long-axis-labels-616821904c09`](https://towardsdatascience.com/awesome-plotly-with-code-series-part-6-dealing-with-long-axis-labels-616821904c09)

![使用 Dall-e 创建的图像](img/ac81f2884142ec0cb5d7e79506d5b6bf.png)

使用 Dall-e 创建的图像

*欢迎来到我的“使用代码的 Plotly”系列的第六篇文章！如果你错过了第一篇，你可以通过下面的链接查看，或者浏览我的“一篇统治所有”的文章，以跟随整个系列或其他我之前写过的主题。*

> [**使用代码的 Awesome Plotly 系列（第一部分）：柱状图的替代方案**](https://towardsdatascience.com/awesome-plotly-with-code-series-part-1-alternatives-to-bar-charts-125502587690)
> 
> [**所有我的文章都在这里**](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

### 简短总结：我为什么写这个系列

我创建可视化图表的首选工具是 Plotly。它极其直观，从叠加轨迹到添加交互性。然而，尽管 Plotly 在功能上表现出色，但它并没有提供“数据新闻”模板，无法直接生成经过润色的图表。

> 这就是本系列文章的用意所在——我将分享如何将 Plotly 的图表转换成时尚、专业级别的图表，以满足数据新闻标准。

*PS：除非另有说明，所有图像均由我本人创作。*

## 简介——让坐标轴标签为你服务（而不是与你作对）

当我们思考设计柱状图时，视觉焦点通常落在柱子上——它们的高度、颜色和排列。但尽管柱子显示了数值的大小，坐标轴才是告诉我们这些数值代表什么的依据。我们曾看到一些非常常见的坐标轴调整方法；例如，是否应该移除网格线，或者应该包含多少坐标刻度。

在这篇博客中，我想讨论与格式化数字和文本标签相关的设计决策。当你不得不处理长字符串或大量数字时，事情可能会变得复杂。我们如何呈现这些信息，而又不使柱子分散注意力？

### 我们将在本博客中涵盖哪些内容？

+   **场景 1：处理长的 y 轴标题。**为什么我们总是看到垂直 90 度旋转的文字？

+   **场景 2**：**处理表示大数量级的数值坐标轴。**当数值坐标轴处理如万亿这样的大数字时，如何进行缩放而不会使视觉效果过于拥挤。

+   **场景 3**：**处理长字符串。**当类别标签过长且格式不当时，以及是否旋转、缩写或用图标补充。

+   **场景 4**：**处理小字符串，但图表空间非常有限。**缩写是否是解决方案？

![图片](img/9a1d3a873108e9077486d02902f64583.png)

*一如既往，代码和链接到我的 GitHub 仓库将会在过程中提供。让我们开始吧！*

## 场景 1：臭名昭著的旋转 y 轴标题。

我一直想知道是谁决定将 y 轴文本旋转 90 度是一个好主意。首先，至少在西方国家，我们是自左向右阅读，而不是自下而上。其次，如果你旋转文本，你将不得不像驱魔的孩子一样阅读与你的眼睛平行的文本。第三，它可能会使图表显得拥挤——尤其是当你处理多个子图或小规模视觉时。垂直文本往往比应有的空间大，将其他重要元素推到一边或使图表显得杂乱。

即使在世界上最常用的绘图工具（Excel）中，你也有默认模板可以旋转你的 y 轴标题。难怪其他不太受欢迎的数据可视化工具包也效仿。

![Excel 模板的截图。如图所示，y 轴总是旋转 90 度。](img/c941b6fe6cff481edb321a189ad149a3.png)

Excel 模板的截图。如图所示，y 轴总是旋转 90 度。

在本系列的第一个帖子 *[使用代码的 Awesome Plotly 系列（第一部分）：柱状图的替代方案](https://medium.com/towards-data-science/awesome-plotly-with-code-series-part-1-alternatives-to-bar-charts-125502587690)* 中，我介绍了不旋转 y 轴的概念，尽管我没有详细说明。下面的第一张截图显示了`plotly.express`如何自动旋转 y 轴。第二张，移除了 y 轴标题，并将其水平添加到柱状图上方。

![旋转的 y 轴标题](img/39ae94df8450765430755fd9ad6030d5.png)

旋转的 y 轴标题

![水平方向的 y 轴标题](img/c34851aff22683802876e6a41a27560c.png)

水平方向的 y 轴标题

**为什么我认为水平调整更好？**

1.  最重要的原因是，我自然是从左到右阅读文本。

1.  此外，你可以利用额外的水平空间来实际写一个合适的描述性短语。

当然，这可能是一个微小的调整，你可能认为它不配在这个博客中占一个部分。但我不同意。我倾向于使用这种水平调整的图表，而且读者们对图表的可读性给予了积极的评价。我相信水平调整 y 轴对图表有很大帮助。

### 创建此图表的技巧

***如何移除 y 轴标题？***

+   很简单。在`fig.update_layout`中，告诉`yaxis`不可见。

```py
fig.update_layout(
        ...
        yaxis=dict(title="", visible=False),
    )
```

***如何将水平 y 轴标题放置在柱状图上方？***

+   **1.**，你需要强制在图表上方添加空白。这是通过在顶部添加边距来完成的。

```py
fig.update_layout(
        ...
        margin=dict(t=100, pad=0),
    )
```

+   **2.**，利用注释指定参考点和文本应绘制的坐标。

```py
fig.update_layout(
   annotations=[
      # Second paragraph annotation
      dict(
          text="Travel and tourism share of GDP in the EU-27 and the UK in 2023",
          xref="paper", yref="paper",
          x=0, y=1.07,
          showarrow=False,
          font=dict(size=14),
          align="left"
          ),
)
```

## 场景 2：当你处理许多数量级的数据标签时

你知道吗，[在西班牙语和英语中，十亿意味着完全不同的事情](https://vocal.media/trader/the-billion-confusion-why-billions-in-english-are-not-the-same-as-billions-in-spanish)？你也知道[不同国家的大数字分组方式也不同](https://en.wikipedia.org/wiki/Decimal_separator#:~:text=the%20decimal%20marker.-,Digit%20grouping,-%5Bedit%5D)吗？如果你知道（现在你因为我的告知而知道了），那么你就理解了在使用数据标签时清晰和具体的重要性。你不想因为使用了缩写标签或应该在点的地方用了逗号而造成任何误解。

让我们想象一下你面临以下场景。你想展示各国的总 GDP，但是，GDP 数字巨大！我们这里说的是美国的 27 万亿！

![数据来源：DataBank，世界发展指标](img/a76c74d02845a8f1aa6ca71f487e9f99.png)

数据来源：DataBank，[世界发展指标](https://databank.worldbank.org/reports.aspx?source=2&series=NY.GDP.MKTP.CD&country=&_gl=1*1jzomxe*_gcl_au*MTA2MTc2ODI5OS4xNzI2NDYxOTk4#)

问题是，你如何在图表中展示这些巨大的数字？让我们从一个基本的尝试开始，为观众提供完整的万亿。

**第一次尝试：写出组成万亿的所有零。**

在下面的图表中，我们确保了观众从数字的角度获得了完整的上下文…

![好吧，现在我知道了万亿有 12 个零。但现在我的眼睛只能盯着这 12 个零！](img/a17509e62927893d99bc6f8fefafb2de.png)

好吧，现在我知道了万亿有 12 个零。但现在我的眼睛只能盯着这 12 个零！

…但是，哦我的天，阅读这个图表是一种糟糕的体验。这里有太多的冗余零，它们没有给我提供任何额外的信息。而且它们占用了太多的空间！好，让我们转向我们的下一个尝试：缩写数字。

**第二次尝试：缩写万亿**

在这里，我们将打破提供清晰上下文的规则。因为我们不能从图表中占用太多的空间，我们将使用缩写来减少 y 轴标签。你可以在下面看到 25 万亿=25T。

![现在我遇到了相反的问题。我无法在心理上计算出万亿中的零的数量！](img/a026e3d733180d7e5d868fe427ad7476.png)

现在我遇到了相反的问题。我无法在心理上计算出万亿中的零的数量！

问题是什么？首先，万亿在不同的国家可能意味着不同的事情。即使不是这种情况，因为你的观众完全理解了万亿的概念，他们可能也必须真正坐下来，在心理上数零，才能告诉你万亿有 12 个零……换句话说，万亿的量级在小小的***T***符号中似乎丢失了。

**第三次也是最后一次尝试：使用缩写+上下文**

理想情况下，我们希望将第一次和第二次尝试结合起来。下面你可以看到我尝试这样做。

![图片](img/622f90932ab2dc4b95bea2067602b316.png)

### 如何创建此图表的技巧

***如何显示以 T 表示万亿（或其他根据数量级缩写的缩写）的数字？***

+   你实际上不需要做任何事情。Plotly 会自动使用默认的国际分组缩写数字。

***如何添加带注释的灰色框？***

+   你需要两个元素：1 个形状来绘制框，1 个注释来显示文本。

```py
fig.add_shape(
   type="rect",
   xref="x",
   yref="y",
   x0='India<br>🇮🇳 ',
   y0=25_000_000_000_000,
   x1='Canada<br>🇨🇦 ',
   y1=30_000_000_000_000,
   fillcolor="lightgrey",
   opacity=0.5,
   layer="below",
   line_width=0,
)

fig.add_annotation(
   x='China<br>🇨🇳 ',
   y=df[df['Country'] == 'US']['GDP'].values[0],
   text='The 🇺🇸  GDP is 27 trillion dollars. If you dont know<br>how many zeros that is, here it goes: <b>27,000,000,000,000</b>.',
   xref="x",
   yref="y",
   showarrow=True,
   arrowhead=0,
   ax=355,
   ay=0,
   arrowcolor='lightgrey',
   arrowwidth=1,
   borderpad=10,
   font=dict(family="Helvetica Neue", size=12),
   align='left',
)
```

## 场景 3：用长文本字符串表示类别

你是否足够幸运，在图表中有足够的空间来表示你的标签而无需调整它们的显示方式？太好了。等到你必须处理以下场景。想象一下，你正在展示关于英国劳动力在不同部门分布的数据。你得到了以下数据框。

![来源：英国政府，就业按部门统计数据](img/78c567f2afd73415641bb2461fb6ab11.png)

来源：英国政府，[就业按部门统计数据](https://www.ethnicity-facts-figures.service.gov.uk/work-pay-and-benefits/employment/employment-by-sector/latest/#download-the-data)

**第一次尝试：出现标签“旋转器”**

我写的是“旋转器”，而不是“终结者”。但我确信詹姆斯·卡梅隆是受到了“旋转器”的启发来创造 T-800……无论如何，请看一下下面的图表。我相信你理解为什么“旋转”不应该是一个用来标记 x 轴类别的工具。

![图片](img/6d2def5ff82c00dc1080014a0f268e12.png)

**最终尝试：将“旋转器”的修复变得简单——水平条形图。**

水平条形图为你的类别标签提供了充足的空间。此外，它们有助于从左到右的阅读。如果你还添加一些图标标签来轻松解码长文本，那么你将有一个易于阅读的图表来讲述故事。

![图片](img/429313bda24ae520a49c8026e75a4853.png)

### 如何创建此图表的技巧

***如何使图表水平？***

+   简单，使用 `orientation='h'`。

```py
fig = go.Figure(
        data=[
            go.Bar(
                x=df['Value'],
                y=y_,
                marker_color='darkblue',
                orientation='h',
                text=df['Value'].astype(str) + '%',
            )
        ]
    )
```

***如何添加表情符号到标签？***

+   在你的数据框中创建一个新列。表情符号被解释为文本。

![图片](img/26fd50e1b432d97175b1b5bb7930f2bc.png)

## 场景 4：何时可以使用缩写？

到目前为止，我们已经处理了标签相当长的场景。在大多数情况下，这些标签实际上不能缩小，因此上述技术应该会帮到你。但想象一下，你是一名记者，你有一个非常有限的空间来展示图表。你实际上有一个非常好的图表，**但它不适合你提供的空间。**

![想象一下，你不能使用博客文章的全部宽度来展示这个图表。你该如何解决这个问题？](img/468a6cfabc73d327ef356bbe83efe5dd.png)

想象一下，你不能使用博客文章的全部宽度来展示这个图表。你该如何解决这个问题？

在这种情况下，缩写可以真正帮助。有一些常见的字符串我们都可以理解，无需字典。例如，星期几，一年中的月份，甚至是 T 恤尺码。查看下面的图表，我将图表缩小到最小，但可读性仍然相当不错。

![](img/e27baceb857c738fa92ec802dcb2745e.png)

## 摘要

在这篇文章中，我们讨论了四个基本场景，以使轴标签在数据可视化中有效工作：

1.  **臭名昭著的旋转 y 轴标题。** 旋转 y 轴标签迫使读者倾斜头部。将标签水平对齐在图表上方可以提高可读性，并为更清晰、更详细的文本腾出空间。

1.  **处理轴上的大数值。** 当处理万亿这样的巨大数字时，最好将缩写与上下文信息相结合。避免不必要的零，并通过注释的上下文来澄清量级，确保读者不会误解数据或需要自己计算比例。

1.  **呈现具有长文本标签的分类。** 对于具有长字符串的分类数据，水平条形图为每个标签提供了充足的空间，减少了旋转的需要。添加图标可以使读者一眼就能识别分类。

1.  **在空间有限的情况下使用缩写。** 在显示空间有限的情况下，缩写可以是缩短字符串（如星期或月份）的实用解决方案。

### 代码在哪里可以找到？

在我的仓库和实时 Streamlit 应用中：

+   Git 仓库：[`github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main`](https://github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main)

+   [Streamlit 应用](https://plotly-great-examples-fs7ctvf5zhvw44nniybkcb.streamlit.app/)

### 致谢

+   数据来源：DataBank，[世界发展指标](https://databank.worldbank.org/reports.aspx?source=2&series=NY.GDP.MKTP.CD&country=&_gl=1*1jzomxe*_gcl_au*MTA2MTc2ODI5OS4xNzI2NDYxOTk4#) (CC BY 4.0)

+   英国政府，[按行业划分的就业统计](https://www.ethnicity-facts-figures.service.gov.uk/work-pay-and-benefits/employment/employment-by-sector/latest/#download-the-data)

## 进一步阅读

感谢您阅读这篇文章！如果您对我的其他文章感兴趣，这里有一篇文章收集了我所有其他博客文章，按主题组织：数据科学团队和项目管理，数据故事讲述，营销与出价科学以及机器学习与建模。

> [**所有我的文章都在一个地方**](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

## 请保持关注！

如果你想在我发布新文章时收到通知，请随意在 Medium 上关注我或订阅我的 Substack 通讯。此外，我很乐意在领英上与你聊天!

> [用我的最新数据科学文章通知我！](https://medium.com/@joparga3/subscribe)
> 
> [**Jose 的 Substack | Jose Parreño Garcia | Substack**](https://joseparreogarcia.substack.com/?r=48950f&utm_campaign=pub-share-checklist)

* * *

*最初发布于[`joseparreogarcia.substack.com`](https://substack.com/@joseparreogarcia).* 
