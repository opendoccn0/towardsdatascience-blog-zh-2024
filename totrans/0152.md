# 极佳的 Plotly 与代码系列（第四部分）：分组条形图与多色条形图

> 原文：[`towardsdatascience.com/awesome-plotly-with-code-series-part-4-grouping-bars-vs-multi-coloured-bars-645410403ef8`](https://towardsdatascience.com/awesome-plotly-with-code-series-part-4-grouping-bars-vs-multi-coloured-bars-645410403ef8)

*欢迎来到我的“Plotly 与代码”系列的第四篇文章！如果你错过了第一篇，你可以在下面的链接中查看，或者浏览我的“一篇涵盖所有内容的文章”来跟随整个系列或其他我之前写过的主题。*

> [**绝佳的 Plotly 与代码系列（第一部分）：条形图的替代方案**](https://towardsdatascience.com/awesome-plotly-with-code-series-part-1-alternatives-to-bar-charts-125502587690)
> 
> [**所有我的文章都在一个地方**](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

### 简短总结一下我为什么要写这个系列

我创建可视化图表的首选工具是 Plotly。它非常直观，从叠加轨迹到添加交互性。然而，尽管 Plotly 在功能上表现出色，但它并没有提供“数据新闻”模板，无法直接生成精美的图表。

> 正是这个系列的作用所在——我将分享如何将 Plotly 的图表转换成时尚、专业级别的图表，以满足数据新闻标准。

## 将会破坏你图表的类别配色

你是否曾试图将三个维度塞入条形图中，却发现结果令人沮丧？今天，我们将解决一个既微妙又强大的挑战：使用颜色在你的条形图中表示子类别。使用颜色来区分额外的一层信息是一种常见的方法。例如，在条形图中，你可以轻松地表示两个维度，但你没有第三个轴来表示第三个维度。这就是颜色可以发挥作用的地方。但是，如果没有周密的计划，颜色可能会迅速使你的图表变得杂乱无章，模糊你的信息。

### 在这篇博客中我们将涵盖哪些内容？

1.  你将看到一个例子，说明无差别配色如何损害你的故事。

1.  你还会看到，即使使用相同的无差别颜色，你仍然可以重新设计条形图，使其更易于阅读。

1.  还将有一个例子，说明颜色的使用非常有意义，例如，用红-黄-绿来表示项目进度。但是，条形的排序很重要。

1.  最后，你将看到我对从图表中移除颜色但仍表示第三个（甚至第四个！）维度的看法。

*PS：和往常一样，代码和我 GitHub 仓库的链接将在过程中提供。让我们开始吧！*

## 由于排序问题，这种配色让我头疼！

想象一下，如果你为一家健康组织工作，并希望在国家级别进行吸烟率调查。为了开始你的故事叙述，你希望能够：

1.  按降序排列，展示吸烟率最高的国家。

1.  此外，你还需要展示相关的洲。

![来源：世界银行，我们的世界数据](img/e7e526f954e3ff9672b378eb69c1ace5.png)

来源：世界银行，[我们的世界数据](https://ourworldindata.org/)

让我们从第一个实现开始。我们使用`plotly.express`并得到这个图表。颜色组合糟糕极了！！

![我的头好痛……](img/eeef91b41824095ee159ded487cf873f.png)

我的头好痛……

**我认为这个图表有哪些问题？**

1.  最重要的问题是，在不考虑其他维度的情况下对一维进行排序使得事情变得如此复杂！

1.  对于每一个柱状图，我必须通过查看图例来解码颜色编码。

1.  如果我想了解哪个非洲国家的吸烟率最高，我需要花费一些时间来扫描，才能知道是南非。

1.  由于大脑炸弹，我实际上只能处理图表的顶部和底部，并且只能快速找出巴布亚新几内亚、印度尼西亚、埃塞俄比亚和尼日利亚的吸烟率。

1.  由于柱状图的高度，顶部柱状图的实际吸烟率值很难推断。我知道巴布亚新几内亚和印度尼西亚的吸烟率很高，但我无法告诉你它们的准确吸烟率。

![问题总结](img/a21f273a1507e315826edee92694fce1.png)

问题总结

## 正确的方向：首先排序，然后着色。

我们提到，在不考虑其他维度的情况下对一维进行排序会使事情变得复杂。对前一个图表的一个解决方案是始终先排序。想法如下：

1.  如果你的颜色代码代表大洲，那么请确保 y 轴首先按大洲排序。

1.  然后在每个大洲内部，你可以决定按吸烟率进行排序。

1.  如果你现在应用颜色，每个国家集更容易与大洲识别。

![图片](img/080fe1a42bf98901314532a031865933.png)

虽然第一个图表中的一些问题仍然存在，但这个小变化在消化图表方面产生了巨大的差异。

## 提升到专业水平

**主要问题 1：颜色可能具有意义**

我对使用颜色进行分类有疑问：我们的大脑有时可能会给这些颜色赋予意义。例如，我们应该将红色解释为负面吗？为什么非洲被涂成绿色？

***解决方案。*** *除非你真的需要颜色来传达信息，否则请以灰色作为起点。*

**主要问题 2：但我如何在没有颜色的情况下表示第三维度？**

好吧，这就是我们需要思考人类大脑如何工作的地方。为什么你想让读者从柱状图滚动到颜色代码图例（反之亦然）来找出一个国家属于哪个大洲？为什么不简单地在国家旁边写上大洲名称？

***解决方案。** 使用双层深轴创建父子级分类*

结合这两个想法，我们可以得到以下这样的图表。

![图片](img/6c0d0a4d9ef734d2c1b047f1083184ce.png)

**为什么我认为这个图表更好？**

1.  大洲更容易识别，因此在解码任何颜色图例时不需要动脑筋。

1.  通过按大洲对国家进行排序，很容易回答哪些是各大洲的顶级吸烟国家。

1.  即使使用 1 种颜色很无聊，我故意这样做是为了不过度代表任何特定国家。如果你想突出一些（比如说前 5 个吸烟国家），请选择另一种颜色，就像我们在[之前的帖子](https://towardsdatascience.com/awesome-plotly-with-code-series-part-2-colouring-bar-charts-c511b8a2a156)中所做的那样。

1.  由于图表的高度，通过添加实际的数据标签，就没有必要从 x 轴滚动到每个单独的条形并解析条形在哪里结束。

1.  更清晰的标题和副标题。

![](img/b14153291f470df64f2f63877588fc8e.png)

### 如何创建此图的技巧

***如何创建双 y 轴？***

+   **1**. 给图表留出较大的左边距空间。这意味着图表将从左侧开始有一个巨大的空白。

```py
fig.update_layout(margin=dict(l=250))
```

+   **2**. 我们将基于子图创建一个图表。主要思路是为每个大洲创建一个条形图，然后将它们堆叠在一起。

```py
fig = make_subplots(
        rows=len(continents),
        cols=1,
        shared_xaxes=True,
        vertical_spacing=0.02
    )
```

+   **3**. 为了确保每个国家都按大洲绘制，通过循环为每个大洲添加一个轨迹，并将其附加到每一行。

```py
for i, continent in enumerate(continents):
   continent_df = df[df['continent'] == continent]
   fig.add_trace(
         go.Bar(
          x=continent_df['smoking_rate'],
          y=continent_df['country'],
          orientation='h',
          text=continent_df['smoking_rate'],
          textposition='inside',
          textangle=0,
          textfont=dict(color='black'),
          marker_color='lightgrey',
        ),
    row=i + 1,
    col=1
)
```

+   **4**. 为了在各个大洲轨迹的中间写上大洲名称，我们需要使用注释。

+   `yref` → 我们告诉 plotly 以 `y{i+1}` 轨迹作为起点。例如，如果 `i=0`，那么 plotly 会查看第一个大洲。

+   `x` 和 `y` → 这些引用的是你想要写文本的坐标位置。

+   对于 x 轴来说很容易，从图表的起点（记住，已经添加了左边距）开始，减去 0.45。

+   对于 y 轴，我们找到每个大洲的中点。在这种情况下，因为每个 continent_df 只包含 5 条记录，所以中点是 3。因此，它将寻找每个大洲第 3 位的国家，并在其旁边写上文本。

```py
for i, continent in enumerate(continents):
    continent_df = df[df['continent'] == continent]
    fig.add_annotation(
      xref='paper',
      yref='y' + str(i + 1),
      xanchor='right',
      x=-0.45,  
      y=continent_df['country'].iloc[len(continent_df) // 2],
      text=continent,
      showarrow=False,
      font=dict(size=12)
    )
```

+   **5**. 如果你想添加分隔国家的花哨线条，只需调整每个子图的 y 轴即可。

```py
for i in range(len(continents)):
   fig.update_yaxes(
       showline=True,
       linecolor='lightgrey',
       linewidth=1,
       ticklabelposition='outside',
       ticklen=7,
       tickcolor='white',
       row=i + 1,
       col=1
   )
```

## 状态更新的 RAG 颜色

许多利益相关者习惯于在谈论进度更新时使用红-黄-绿。我为那些色盲的人感到抱歉，[因为区分这三种颜色真的很困难](https://venngage.com/blog/color-blind-friendly-palette/)。但现实是，即使是交通灯也在使用这些颜色，这就是为什么对于很多人来说，RAG 颜色选择会立即在他们的脑海中闪现。

想象一下，你必须面对一个进度状态更新的演示。你拥有的数据看起来像下面这样。看看你的目标是展示 4 个维度！不是像上面的吸烟率图表那样的 3 个维度，而是 4 个维度！

![数据来源：由我合成](img/dd41024428ebede2e055f6b8f9b9a168.png)

数据来源：由我合成

## 无差别的 RAG 颜色仍然令人痛苦

记得按吸烟率排序的国家图表吗？你可能会争辩说…“当然，那个图表伤害了大脑…你让我把一个大陆映射到一种颜色上，这并不直观。我可以完美地处理 3 种 RAG 颜色！”

好吧，就是这样。

![图片](img/d04954437e6e2f36808c971663c453d6.png)

**我认为这个图表有哪些问题？**

1.  类似于国家-大陆图表，这个进度-目标图表因为只按一个维度（进度）排序，而没有考虑颜色编码的维度（目标），所以有点难以消化。

1.  作为利益相关者，我真正想看到的是表现高于、等于或低于目标的部门集群。这样就可以很容易地发现需要帮助的地方。

1.  一个人可能会非常困惑，为什么部门 3 会有“绿色”状态，而它对目标的进度只有大约 63%。这是因为我们遗漏了需要添加到图表中的第四维。

1.  作为利益相关者，我也想看到与目标的确切进度。在当前的图表中，我们必须解读这些数字。

## 一点小的改变有所帮助，但并没有完全覆盖所有问题

如前所述，为了完整性，再次检查一个按两个维度排序的例子。这个图表的可读性更好，但上述提到的问题仍然存在。

![图片](img/3967e7592a85e291450fc86b8d61fdf2.png)

## 添加一个第四维而不造成额外的杂乱

**主要问题 1：作为一个利益相关者，我希望看到每个部门的指标。**

由于每个部门的目标是动态的，我们需要找出一种方法来显示进度数据点，而不引入额外的杂乱。此外，如果这个进度可以显示在每个进度旁边，这将极大地帮助带来进度与目标之间的“接近”维度。

***解决方案。*** *我建议为每个进度添加一个标记。在这种情况下，我选择了一条垂直线。*

**主要问题 2：作为一个利益相关者，我希望看到具体的进度和目标数字。**

一种解决方案是在条形图中绘制数字，就像我们在吸烟率图表中所做的那样。但是，考虑到有时目标线非常接近条形图的末端，文本可能会重叠，难以阅读。

***解决方案。*** *我建议在图表的右侧垂直添加进度和目标“文本”。*

![你甚至可以在文本部分添加更多细节，例如百分比差异，但在这个例子中，我只保留了进度与目标数字。](img/c252f969f471974af5279f2eb5ea875f.png)

你甚至可以在文本部分添加更多细节，例如百分比差异，但在这个例子中，我只保留了进度与目标数字。

**为什么我认为这个图表更好？**

1.  部门根据其目标进行聚类，因此很容易看出谁的表现高于或低于预期。

1.  虽然 RAG 颜色会在心理上与性能相对应，但我已经为每个部门添加了实际的标签。

1.  现在用“线条”与“条形”来比较目标与进度非常容易。

1.  此外，通过添加对齐到右侧的实际数字，可以轻松读取具体的进度和目标。无需使用 x 轴作为参考来解码数值。

1.  清晰的标题和副标题

![图片](img/bb41aedb41c9f9061799dc3bd702e156.png)

### 如何创建此图表的技巧

***如何在条形图中添加垂直线标记？***

+   **第 1 步**，创建一个散点图，其中你定义标记的形状。在这种情况下，我选择了垂直线。此外，给轨迹命名，以便我们在图例中显示它。

```py
fig.add_trace(
   go.Scatter(
      x=category_df['target'],
      y=category_df['department'],
      mode='markers',
      marker=dict(line_color='grey', line_width=2, 
                  symbol='line-ns', size=15,),
      showlegend=True if i == 0 else False,
      name='Yearly target',
    ),
    row=i + 1,
    col=1
)
```

+   **第 2 步**，水平显示图例

```py
fig.update_layout(
    ...,
    legend=dict(
            orientation='h',
            x=0,
            y=-0.05,
            xanchor='right',
            yanchor='top',
            font=dict(color='grey')
        ),
)
```

***如何在图表的右侧添加文本数字？***

+   **第 1 步**，确保你在图表的右侧有足够的空间。我通过强制 x 轴比所需更宽来实现这一点。例如，我强制 x 轴延伸到 140（即使进度维度只到 88.2）

```py
fig.update_xaxes(
   showticklabels=False,
   showline=False,
   zeroline=False,
   range=[0, 140], # <-----
   row=i + 1,
   col=1
)
```

+   **第 2 步**，创建一个连接的文本列。实际上，你可以通过使用 HTML 代码来为这个列中的部分文本着色

```py
category_df['text'] = category_df.apply(
  lambda x: f"<span style='color: {color_};'>{x['progress']}</span> vs {x['target']}",
  axis=1
)
```

+   **第 3 步**，创建一个“虚拟”散点图，隐藏标记并只显示文本。我已经告诉 Plotly 在固定的 x 轴值处显示文本。

```py
fig.add_trace(
   go.Scatter(
      x=[100] * len(category_df),
      y=category_df['department'],
      mode='text',
      text=category_df['text'],
      textposition='middle right',
      showlegend=False,
   ),
   row=i + 1,
   col=1
)
```

## 摘要

在这篇文章中，我们介绍了为什么着色不应该成为显示多个类别的默认方式。颜色可能会引起意外的含义。此外，如果颜色在图表上散布，看起来就像奇怪的彩虹。

1.  主要的解决方案是关于在两个维度上进行排序的想法。首先，是你打算用颜色编码的维度。然后，是你打算显示升序/降序的维度。

1.  支持这种排序的第二个解决方案是使用整齐对齐的文本。这是人类在阅读时真正理解事物的方式，所以充分利用它吧！

1.  最后，我们还看到了如何通过额外的标记将第四维添加到图表中。在这里我们很幸运，因为第四维也是 x 轴的直接表示，所以我们能够用垂直线展示它。如果第四维完全不相关，我们就需要改变我们的方法（我们将在另一篇文章中介绍）。

### 代码在哪里可以找到？

在我的仓库和实时 Streamlit 应用中：

+   Git 仓库：[`github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main`](https://github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main)

+   [Streamlit 应用](https://plotly-great-examples-fs7ctvf5zhvw44nniybkcb.streamlit.app/)

### 致谢

+   世界银行，[我们的世界数据](https://ourworldindata.org/) (CC BY 4.0)

+   如何在设计中使用色盲友好调色板 ([文章](https://venngage.com/blog/color-blind-friendly-palette/))

## 进一步阅读

感谢阅读这篇文章！如果您对我的其他书面内容感兴趣，这里有一篇文章收集了我所有其他博客文章，并按主题组织：数据科学团队和项目管理、数据故事讲述、营销与投标科学以及机器学习与建模。

> [**所有我的书面文章都在一个地方**](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

## 请继续关注！

如果您想在我发布新的书面内容时收到通知，请随意在 Medium 上关注我或订阅我的 Substack 通讯。此外，我很乐意在 LinkedIn 上与您聊天!

> [**获取关于数据科学的最新书面内容通知**](https://medium.com/@joparga3/subscribe)
> 
> [**Jose 的 Substack | Jose Parreño Garcia | Substack**](https://joseparreogarcia.substack.com/?r=48950f&utm_campaign=pub-share-checklist)

* * *

*最初发布于[`joseparreogarcia.substack.com`](https://joseparreogarcia.substack.com/p/free-version-awesome-plotly-with-bf4?r=48950f)。*
