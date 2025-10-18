# 神奇的 Plotly 代码系列（第二部分）：条形图的着色

> 原文：[`towardsdatascience.com/awesome-plotly-with-code-series-part-2-colouring-bar-charts-c511b8a2a156`](https://towardsdatascience.com/awesome-plotly-with-code-series-part-2-colouring-bar-charts-c511b8a2a156)

.

![使用 Dall-e 生成的图像](img/ef60a7ca9cb0f8994d4f641e72d6311c.png)

使用 Dall-e 生成的图像

*欢迎来到我的“Plotly 代码系列”的第二篇文章！如果你错过了第一篇，你可以通过下面的链接查看，或者浏览我的“一篇统治所有”的文章，以跟随整个系列或其他我之前写过的主题。*

> [**神奇的 Plotly 代码系列（第一部分）：条形图的替代方案**](https://towardsdatascience.com/awesome-plotly-with-code-series-part-1-alternatives-to-bar-charts-125502587690)
> 
> [**所有我的文章都在这里**](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

### 简短总结一下我为什么要写这个系列

我创建可视化图表的常用工具是 Plotly。它非常直观，从叠加轨迹到添加交互性。然而，尽管 Plotly 在功能上表现出色，但它并没有提供“数据新闻”模板，可以直接生成精美的图表。

> 这就是本系列的作用所在 – 我将分享如何将 Plotly 的图表转换为时尚、专业级别的图表，以满足数据新闻标准。

### 我们将在本博客中涵盖哪些内容？

1.  我们应该在什么时候只使用一种颜色来绘制所有条形图？

1.  如果我们想要突出显示一个条形，我们应该怎么做？

1.  一种向观众传达条形图中存在“数据问题”的方法。

1.  在条形图中展示基准值的一种可能方式。

### 简介 – 有颜色，故事总是不那么枯燥

大多数数据可视化库或工具有一个共同点：如果你在条形图中绘制一个数据系列，那么应该只使用一种颜色。你需要**积极努力**才能将条形着色不同。我的孩子在幼儿园就能做到，因为他喜欢给形状上色，但嘿，他才 4 岁。我们是成年人，需要恰当地传达信息。

然而，因为我们**确实**需要讲述一个故事，有时这个故事需要突出显示某个特定内容。这就是颜色发挥作用的地方。通过仔细选择颜色，我们可以为我们的观众制作出超级强大且引人入胜的图表。

和往常一样，代码和 GitHub 仓库的链接将在过程中提供。让我们开始吧！

*PS 1：我与 Plotly 没有任何关联。它只是我日常使用的开源库工具。此外，许多灵感来自像[AddTwoDigital](https://www.addtwodigital.com/resources)代理机构提供的内容等开源内容（这里也没有任何关联，只是对免费可用内容的欣赏）。*

*PS 2：除非另有说明，所有图像均由我创作。*

* * *

## 单色条形以避免偏见

如介绍中所述，许多数据可视化工具默认会用一种颜色为单个系列着色。Plotly 也不例外。

### 理论：没有对比为人类大脑自己得出结论打开了大门。

+   **对比是一种先天的视觉属性**。人类大脑天生能够立即识别出环境中存在的差异。应用于柱状图，如果存在*无颜色对比*，人类大脑会寻找其他类型的不同；例如，更大的或更小的柱子。因此，在没有颜色对比的情况下，没有无意识的暗示去关注一个元素而不是另一个元素。

+   **颜色可能有意义**。当我们无目的地使用多种颜色时，大脑可能会错误地将意义赋予这些颜色，导致意想不到的解释。如果你的目标是中立地呈现事实，那么不要使用颜色强调一个数据点而不是另一个数据点。

### plotly.express 示例——默认为 1 种颜色

想象一下你正在做一个关于南美国家的演示。你希望尽可能保持公正，并且从视觉角度来看，对所有国家进行平等对待可能非常重要。这是你可以访问的数据：

![来源：世界银行，我们的世界数据](img/e15dd611f7d7a62d29601ac71350bd05.png)

来源：世界银行，[我们的世界数据](https://ourworldindata.org)

使用这些数据，你可能构建一个简单的默认柱状图，如下所示。

![图表不错，但可以改进。](img/9af5145326249ba6a17764fb1823b105.png)

图表不错，但可以改进。

**我认为这个图表有哪些问题？**

总的来说，上述默认的`plotly.express`实际上相当不错，但可以进行一些改进。

1.  冗余的坐标轴标题

1.  很难准确指出每个国家的 GDP 人均金额。

![图片](img/7e31dc0b5d672b6c2fd160d9660cf914.png)

### plotly.go 示例（s）——改进的柱状图

由于这个单色柱状图很简单，使用`plotly.graph_objects`进行修改的地方不多，但仍有改进的空间。

![一个更好的单色柱状图设计](img/cb57caa30436a6bebd687bbddf0469fd.png)

一个更好的单色柱状图设计

**为什么我认为这个图表更好？**

1.  通过不使用坐标轴标题来减少杂乱。

1.  移除 x 轴并添加具体值有助于用户直接了解人均 GDP，而无需上下滚动查看。

1.  添加国旗表情符号可能会增加杂乱，但国旗实际上是广为人知的符号，可以帮助读者立即识别一个国家，而无需阅读完整的国家名称文本。

1.  在可能的情况下，始终添加数据的来源。

![改进总结](img/31af1ad007d880ce60ad5320d460044c.png)

改进总结

* * *

## 使用 1 种颜色突出显示

![由 Unsplash 上的 Mitchell Luo 拍摄的照片](img/e7a6bd4dc8b8470cc0837f1f4b002711.png)

由[Mitchell Luo](https://unsplash.com/@mitchel3uo?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/black-and-pink-plastic-tool-iy5W_VgYuUA?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

当你实际上想让你的观众关注特定类别时，你需要采取一些措施。你最好的选择是利用颜色对比，因为它是一个先注意的视觉属性。

假设我们想要讲述一个关于乌拉圭在人均 GDP 方面取得巨大成功，而委内瑞拉却面临挑战的故事。为了使用`plotly.express`突出这些国家，已经需要手动定义颜色类别。因此，我将直接跳到使用`plotly.graph_objects`。请查看下面的两个截图。

![突出乌拉圭](img/09cdc2e19663c9ed12aa94002719a249.png)

突出乌拉圭

![突出委内瑞拉](img/8271f2e131bb5d26b099f83b75fb984b.png)

突出委内瑞拉

**我们在这张图表中做了哪些改变？**

1.  首先，除了我们想要突出的国家外，我们为所有国家使用了灰色。对于乌拉圭，我们使用了特定的 RGB 蓝色旗帜颜色。对于委内瑞拉，我们选择了特定的红色 RGB 颜色，因为红色也可以传达某种“不好”的含义。

1.  我们除了想要突出的条形图外的所有具体数据标签都已删除。

1.  我们已经重新包含了 x 轴。鉴于我们删除了数据标签，我们仍然希望观众能够比较条形图。但我们真正想要的是让所有目光立即聚焦到突出的条形图上。

1.  与第一张图表中简单的标题“南美洲人均 GDP”相比，我们通过标题和副标题向观众明确指出我们想要强调的内容。

![改进总结](img/88dac83faf1c0328a9c8d670f166f83a.png)

改进总结

### 创建此图表的技巧

***如何在条形图中自定义颜色和文本？***

+   颜色、文本和文本位置的选择可以在`go.Bar()`对象内轻松配置。

```py
# Choose a colour for Uruguay and for the rest
marker_color_ = ['rgba(85, 181, 229, 1)' if c_ == 'Uruguay' else 'lightgrey' for c_ in df['Entity']]

# Depends on how your dataframe is formatted. In my case, I had to divide by 1_000, format to 1 floating point and add the "k" and the "$" symbols. For the rest of countries, just leave blank.
text_ = [f"<b>${val / 1000:,.1f}k</b>" if c_ == 'Uruguay' else '' for val, c_ in zip(df['GDP per capita'], df['Entity'])]
# Because only 1 value from text_ will be shown (the rest are blank values), we dont need a list comprehension to define the text position.
textposition = 'outside'
fig = go.Figure(
    data=[
        go.Bar(
            y=df['Entity_emoji'],
            x=df['GDP per capita'],
            marker_color=marker_color_,
            text=text_,
            textposition=textposition,
            orientation='h',
            showlegend=False,
        )
    ]
)
```

***如何隐藏或显示 x 轴？***

+   如果你想控制是否显示 x 轴，可以在`fig.update_layout()`内部配置`xaxis`参数。

```py
if remove_xaxis:
    xaxis_ = dict(visible=False)
else:
    xaxis_ = dict(
        title='',
        showline=True,
        linecolor='lightgrey',
        linewidth=1,
    )

fig.update_layout(
  ...,
  xaxis=xaxis_,
)
```

* * *

## 告诉观众由于数据质量要小心。

![使用 Dall-e 创建的图像](img/1d7640546eba23c784cf095778021441.png)

使用 Dall-e 创建的图像

作为数据讲述者，你有多少次遇到过可疑的数据点？有多少次你在文档或图表中犹豫是否要提及它？我提供了一种基于*对比*的解决方案。

我们可以使用另一种颜色来表示数据问题，但这样你可能会用到三种颜色：1 种用于突出条形图（比如蓝色），1 种用于其余的条形图（比如灰色），以及 1 种用于有数据问题的条形图（比如红色）。如果我们仍然坚持使用尽可能少的颜色规则怎么办？

一种替代方案可能是使用**图案填充**来表示数据中的异常。在下面的屏幕截图中，我使用了与其他国家相同的灰色条纹图案填充。

![突出乌拉圭，同时确保观众知道可能存在巴拉圭的问题](img/ee78317e2844267653fb6d7779ee05d4.png)

突出乌拉圭，同时确保观众知道可能存在巴拉圭的问题。

### 如何创建此图表的技巧

***如何用图案填充条形图？***

+   **1st，**条形图对象有`marker_pattern_shape`参数。为了指定如何填充条形图，我使用了“/”来表示条纹，空白表示告诉 Plotly 我不希望填充条形图。

```py
pattern_shape_ = ['/' if c_ == 'Paraguay' else '' for c_ in df['Entity']]

fig = go.Figure(
    data=[
        go.Bar(
            y=df['Entity_emoji'],
            x=df['GDP per capita'],
            marker_color=marker_color_,
            marker_pattern_shape=pattern_shape_,
            text=text_,
            textposition=textposition,
            orientation='h',
            showlegend=False,
        )
    ]
)
```

+   2nd，我们需要在图例中添加图案填充，以便读者可以理解这个图案填充是什么。关键在于创建一个“虚拟”轨迹，其中没有数据被绘制，但你确实想在图例中显示轨迹名称。

```py
fig.add_trace(go.Bar(
    x=[None],  # Dummy value for the x-axis
    y=[None],  # Dummy value for the y-axis
    marker=dict(
        color='rgba(211, 211, 211, 0.5)',
        pattern_shape='/'
    ),
    showlegend=True,
    name='Data Quality Issue',
    legendgroup='Data Quality Issue',
    hoverinfo='none',  # Disable hover info for the dummy bar
))

fig.update_layout(
  ...,
  legend=dict(x=1,
              y=0,
              xanchor='right',
              yanchor='bottom',
              orientation='h'
              ),
)
```

* * *

## 与基准值对比突出

在我[之前的文章](https://towardsdatascience.com/awesome-plotly-with-code-series-part-1-alternatives-to-bar-charts-125502587690)中，我们使用不同的颜色突出了一个基准值。这很好，但如果你*也*想突出一个特定的国家，那么你将处于与突出图案填充相同的情况：你需要三种颜色。如果我们想只使用两种颜色，最佳选项是添加一个点线来表示基准。

![突出乌拉圭，同时添加与基准相关的相关数据点和标题](img/1d8a70df4ecb6af99bf28938e0711379.png)

突出乌拉圭，同时添加与基准相关的相关数据点和标题

### 如何创建此图表的技巧

***如何使用垂直线添加参考基准***

```py
median_ = df['GDP per capita'].median()
fig.add_vline(
  x=median_, 
  line_dash='dot', 
  line_color='darkgrey', 
  line_width=1,
  annotation_text=f'Median GDP per capita (${median_ / 1000:,.1f}k)', 
  annotation_position='bottom right',
  layer='below'
)
```

* * *

## 摘要

在这篇博客中，我们进行了一个“101 色条形图着色”练习。始终记住...

> *颜色是传达信息的一种工具，**不是为了让图表看起来漂亮。***

因此，稀疏地使用它比随意使用颜色有更强的效果。事实上，我们最后两个例子展示了我会更愿意使用其他对比元素，如图案填充和基准线，而不是在图表中添加更多颜色。

### 代码在哪里可以找到？

在我的仓库和实时 Streamlit 应用中：

+   Git 仓库：[`github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main`](https://github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main)

+   [Streamlit 应用](https://plotly-great-examples-fs7ctvf5zhvw44nniybkcb.streamlit.app/)

### 数据来源

+   世界银行，[我们的世界数据](https://ourworldindata.org)（CC BY 4.0）

## 进一步阅读

感谢阅读这篇文章！如果您对我的其他书面内容感兴趣，这里有一篇文章收集了我所有其他博客文章，按主题组织：数据科学团队和项目管理、数据故事讲述、营销与投标科学以及机器学习与建模。

> [所有我的文章都在一个地方](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

## 保持关注！

如果你想在我发布新内容时收到通知，请随意在 Medium 上关注我或订阅我的 Substack 通讯。此外，我很乐意在 LinkedIn 上聊天!

> [用我的最新数据科学相关内容通知我！](https://medium.com/@joparga3/subscribe)
> 
> [Jose 的 Substack | Jose Parreño Garcia | Substack](https://joseparreogarcia.substack.com/?r=48950f&utm_campaign=pub-share-checklist)

* * *

*最初发布于[`joseparreogarcia.substack.com`](https://joseparreogarcia.substack.com/p/free-version-awesome-plotly-with-ded?r=48950f).* 
