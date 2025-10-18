# 令人惊叹的 Plotly 与代码系列（第一部分）：柱状图的替代方案

> 原文：[`towardsdatascience.com/awesome-plotly-with-code-series-part-1-alternatives-to-bar-charts-125502587690`](https://towardsdatascience.com/awesome-plotly-with-code-series-part-1-alternatives-to-bar-charts-125502587690)

## 系列介绍

数据可视化在讲述和理解故事方面发挥着至关重要的作用。我一直对数据新闻业中使用的简洁、注释丰富的图表着迷——那些能够立即以任何人都能够理解的方式传达复杂想法的视觉呈现。

我还深受像 Cole Nussbaumer Knaflic 的书籍《用数据讲故事》[1]这样的资源的启发，它提供了创建清晰、有影响力的可视化所必需的最佳实践，强调了一种简约的方法，这种方法去除了不必要的元素。她的方法是将重点放在真正重要的事情上，确保数据的故事在没有干扰的情况下闪耀。

然后是 AddTwoDigital，这是一家专注于数据故事讲述的数字机构。[他们开源了一系列关于数据可视化最佳实践的博客文章](https://www.addtwodigital.com/resources) [2]，展示了从简单的柱状图到更复杂、令人着迷的信息图表的一切。他们的内容是一个充满灵感的宝库，从他们的例子中总能学到一些典型数据可视化书籍中没有的新知识。

最后，我创建可视化的首选工具是 Plotly。它非常直观，从叠加轨迹到添加交互性。然而，虽然 Plotly 在功能上表现出色，但它并没有提供“数据新闻”模板，可以直接提供经过抛光的图表。

> 正是这一系列文章的用武之地——**我将分享如何将 Plotly 强大的功能转化为简洁、专业级别的图表，以满足数据新闻业的标准**。

*PS 1：我与 Cole Nussbaumer 的书和 AddTwoDigital 机构没有任何关联。但他们的内容是我的数据可视化圣经。我将大量借鉴他们的想法和概念，但将通过 Plotly 将它们实现出来*。

*PS 2：此外，我与 Plotly 也没有任何关联。它只是我日常使用的开源库工具*。

*PS 3: 所有图片除非另有说明，均为本人创作*

## 超越柱状图：寻找更好的数据可视化方法

柱状图是数据可视化的一个基本元素，但在某些情况下，它们可能不是最佳选择。在这篇文章中，我们将探讨两个柱状图表现不佳的具体案例：

1.  **比较多个类别**——随着类别的数量增加，在柱状图之间进行准确的比较变得更加困难，图表可能会迅速变得杂乱。

1.  **时间序列数据**——柱状图不适用于展示随时间变化的趋势，而线图或面积图可以提供更清晰的图案和变化图景。

### "如何阅读"博客

本博客中的每个示例都将遵循一致的结构：

1.  **理论**：对数据可视化概念的简要介绍。

1.  `plotly.express` **演示**。使用 Plotly Express 生成的超级基本的图表，展示了你将获得什么。

1.  `plotly.graph_objects` **优化**。调整图表以达到期望的结果。有很多手动优化，但与`plotly.express`相比，结果令人惊叹。

1.  代码和链接到我的 GitHub 仓库将在博客的末尾提供。

让我们开始吧！

## 太多的类别 = 比较混淆

柱状图是最广泛使用的图表类型之一，因为它们擅长比较离散数据类别。然而，如果一个柱状图包含太多的类别，我们的大脑很难处理柱状图可能包含的所有信息。这阻碍了图表讲述好故事的能力。

### 理论：人类大脑如何处理柱状图。

1.  **扫描和比较大小**。人脑在比较长度和高度方面非常出色。实际上，长度是一个先天的视觉属性，也就是说，我们的大脑在理解长度时不需要“脑力”。我们的眼睛自然会扫描柱状图的顶部，并快速估计它们的相对高度。这种顶部到顶部的比较使我们能够立即掌握哪些类别具有更高的或更低的值，而无需读取确切数字（读取数字**不是**先天的视觉属性）。

1.  **模式识别**。大脑天生擅长识别模式。在柱状图中，它寻找重复的视觉线索，如相似大小的柱子群或高度之间的鲜明对比。它还通过从左到右（或从上到下）处理视觉元素来实现这一点。这种从左到右的扫描使得按顺序心理排序和比较类别变得容易，尤其是当它们按逻辑排列时（例如，按大小或时间）。

1.  **对比敏感度**。我们的大脑对对比也非常敏感，这有助于区分柱子之间的差异。例如，如果一个柱子比其他柱子显著更高，这种视觉对比会立即吸引注意力，使得异常值或关键数据点容易被发现。

### 理论：有多少柱状图算是“太多”？

> 行业中的最佳实践者谈论的是**最多 12 个柱子**。

例如，科勒·努斯鲍默建议避免包含超过 10-12 个类别的柱状图。斯蒂芬·福尔在其著作《给我看数字》[3]中建议，在大多数情况下，将柱子的数量控制在 15 个以下，以避免认知过载。

**但是，如果你确实需要超过这 12 个柱子怎么办？**

有几个选择：（1）将数据拆分成多个图表（如科勒·N.建议）或（2）使用点图（如斯蒂芬·F.建议）。

在我看来，可能存在一些情况，即使在一个图表中超过 12 个条形也能工作。例如，如果人类的大脑天生就理解有更多类别的群体；例如，一天中的 24 小时，欧盟的 27 个国家，或者稍微极端一点，美国的 50 个州。

### The plotly.express example – 27 bars in a bar chart

让我们考虑你实际上需要显示超过 12-15 个条形的情况。想象一下，你正在向一个专家听众展示，他们期望图表中代表所有 27 个欧盟国家。使用`plotly.express`，你可以在非常少的行中构建下面的图表。

![不是一个糟糕的图表，但可以改进。](img/8e6bdf8a7c70fe8c3409f5863c7e687b.png)

这不是一个糟糕的图表，但可以改进。

**我认为这个图表有哪些问题？**

1.  由于 x 轴的宽度很大（27 个类别），我总是不得不将视线向左滚动才能看到“IE”或“PL”国家的 y 轴值。

1.  我可以将一些国家分为高低，但有一些国家我无法区分彼此。

1.  轴标题需要清理，消除甚至旋转（y 轴标题需要我变成驱魔的孩子……）

1.  有一个“平均”列，但很难辨认出来。

1.  标题和副标题太小，难以阅读。

![问题总结](img/21927f77bcf6900d6c602ab05fe6dae3.png)

问题总结

### The plotly.go example(s) – an improved bar chart

保持想要展示条形图的意图，我们可以对条形图进行调整，使其更易于阅读。请查看建议的新条形图布局。

![一个设计更好的条形图](img/9b782e61cb242537887bec133f456747.png)

一个设计更好的条形图

**为什么我认为这个图表更好？**

1.  标题和副标题更大，在图表文本中突出显示。

1.  将 y 轴标题稍微移至图表上方并左对齐主标题，使其更容易阅读。此外，我们通过消除 x 轴标题来减少杂乱。

1.  “平均”列清晰可见。它还有助于区分高于和低于平均值的各国。另一种选择可能是消除这个条形，并根据它们是否高于或低于平均值来着色条形。

1.  已将 y 轴数据标签添加到每个条形，以便轻松区分大小相近的条形。此外，无需左右滚动寻找 y 轴值。

1.  如国家 ISO 代码的 emoji 这样的视觉提示也有助于。

1.  添加了一个带有链接的“来源”注释。这始终是最佳实践，以便任何人都可以打开详细数据/笔记本/报告。

1.  一张图片也可以帮助设定上下文。在这种情况下，很明显我们正在谈论欧盟国家。此外，我们使用了 EE 国旗的蓝色 RGB 代码来着色条形。

![改进总结](img/9ced10aa70225924b548c83e7fdd4c65.png)

改进总结

## 介绍点状图图表：比较类别的更清洁的替代方案

当你有多个类别要比较时，**点图**可以提供比条形图更干净、更有效的替代方案。点图不是用条形来表示值，而是使用连续尺度上的简单点，减少视觉杂乱，更容易关注实际数据。有了点图，比较变得更加直接，因为眼睛可以快速评估轴上每个点的位置，而不会被条形的长短所分散。以下是可能的点图的截图。

![一个最终提出的点图](img/d45377ebc048973c940e4be56bc3a92b.png)

一个最终提出的点图

**为什么我认为这个图更好？**

1.  点图直接引导观众的注意力到数据点（点），而不是整个条形的长度，从而允许更干净、更不杂乱的比较。

1.  使用表示平均值的水平线以及彩色点，可以另一种方式清楚地划分国家。我们可以在条形图中使用相同的方法，但我感觉给大条形上色可能比给点上色更容易分散注意力。

### 如何创建此图的技巧

（1）彩色点用**散点图**表示。**

```py
fig.add_trace(
  go.Scatter(
      x=df_filtered['ISO_Code_with_emoji'],
      y=df_filtered['y2023'],
      mode='markers+text',
      marker=dict(
          color=['rgb(255, 204, 0)' if y > avg_value else 'rgb(0, 51, 153)' 
                 for y in df_filtered['y2023']],
          size=18
      ),
      text=df_filtered['y2023'].round(1),
      textposition='top center'
    )
  )
```

（2）要**添加垂直线**连接点与它们的 x 轴类别，你可以通过添加***形状***来实现

```py
for i, row in df_filtered.iterrows():
  fig.add_shape(
      type='line',
      x0=row['ISO_Code_with_emoji'],
      x1=row['ISO_Code_with_emoji'],
      y0=0,
      y1=row['y2023'],
      line=dict(color='lightgrey', width=2),
      layer="below",
  )
```

（3）要添加**水平线**，而不是使用形状，使用**add_hline**

```py
fig.add_hline(
    y=avg_value,
    line=dict(color='grey', dash='dot', width=0.5),
    annotation_text=f'Average: {avg_value:.1f}%',
    annotation_position='top right', layer="below",
  )
```

（4）**花时间更新布局**：

+   提供***边距***空间以包含***注释***

+   使用*注释*来表示副标题、图表上方的 y 轴标题和来源。关键元素是`xref="paper", yref="paper"`然后调整`x`和`y`值。

+   隐藏 y 轴。

```py
fig.update_layout(
  title=dict(
      text='The tourism trap',
      y=1, x=0,
      xanchor='left', yanchor='top',
      font=dict(family="Helvetica Neue", size=24),
  ),
  annotations=[
      # First paragraph annotation
      dict(
          text="10 countries are more heavily reliant on international tourism than the global average",
          xref="paper", yref="paper",
          x=0, y=1.18,
          showarrow=False,
          font=dict(size=18),
          align="left"
      ),
      # Second paragraph annotation
      dict(
          text="Travel and tourism share of GDP in the EU-27 and the UK in 2023",
          xref="paper", yref="paper",
          x=0, y=1.07,
          showarrow=False,
          font=dict(size=14),
          align="left"
      ),
      # Footer annotation
      dict(
          text="Source: Statista, <a href='https://www.statista.com/statistics/1228395/travel-and-tourism-share-of-gdp-in-the-eu-by-country/'>Share of travel and tourism's total contribution to GDP report</a>",
          xref="paper", yref="paper",
          x=0, y=-0.19,
          showarrow=False,
          font=dict(size=12),
          align="left"
      )
  ],
  images=[
      dict(
          source="https://upload.wikimedia.org/wikipedia/commons/b/b7/Flag_of_Europe.svg",
          xref="paper", yref="paper",
          x=1, y=1.05,
          sizex=0.2, sizey=0.2,
          xanchor="right", yanchor="bottom",
      )
  ],
  font=dict(family="Helvetica Neue"),
  yaxis=dict(title="", visible=False),
  xaxis=dict(title="",
             showline=True,
             linecolor='lightgrey',
             linewidth=3,
             type='category',
             ),
  margin=dict(t=100, pad=0),
  height=600,
  width=1000,
)
```

## 条形图不是时间序列的理想选择

使用条形图进行时间序列是极端的类别数量。记住我们说过 12-15 是一个理想数字吗？尽管我们设法为 27 个类别创建了一个好的条形图，但这是可以接受的，因为 27 个类别代表了欧盟的国家数量。但是当处理时间序列时，我们正在处理数十或数百个条形。

### 理论：人类大脑如何期望处理时间序列信息。

显示时间序列数据的目标是（1）**突出显示随时间的变化趋势**，以便观众可以轻松地看到增长、下降或季节性等模式，以及（2）**显示数据点之间的平滑过渡**，确保变化无论是否渐进或突然都能清晰地可视化。条形图由于其本质，专注于离散比较而不是数据的连续流动，这使得它们不太适合时间序列可视化。

1.  **跟踪随时间的变化和趋势。** 人类大脑天生就擅长追踪运动和检测变化，这就是为什么我们期望时间序列数据显示信息的连续流动。而不是关注单个数据点，大脑寻找整体趋势——数据是增加、减少还是波动。这就是为什么线形图有助于在心理上“连接点”并看到一个数据点如何导致下一个。

1.  **模式识别。** 就像在寻找柱状图的簇一样，大脑在识别模式方面非常出色，但在这里它特别寻找规律间隔和周期性运动。例如，如果数据中有一个重复的模式——比如每周的销售高峰或季节性变化——大脑会迅速锁定这些周期。

1.  **平滑噪声并关注趋势。** 在时间序列数据中，小的波动（噪声）可能会分散对整体趋势的注意力。人类大脑倾向于关注大局，自然地平滑出小的变化并突出显著的变化。这就是为什么连续的视觉化，如线形图，对于时间序列数据来说效果更好：它们引导大脑关注整体运动而不是单个数据点。柱状图通过强调离散的条形，无法平滑出这种噪声，使得观众更难看到整体的故事。 

### The plotly.express example – a wall of colour blinds the eye

![调整并检测时间序列趋势中的几个低谷需要一些时间。](img/3c631bad4f5cbcba7562bcce843f1191.png)

调整并检测时间序列趋势中的几个低谷需要一些时间。

**我认为这个图表有哪些问题？**

1.  有这么多条形……使其成为一个蓝色的实心块。

1.  某些时期的强调不足。

1.  在趋势波动很大的地方杂乱（见 1900 年至 1960 年）

![问题的总结](img/62c5bc143ce5962e7e2c52864cd03597.png)

问题的总结

### The plotly.go example(s) – an improved bar chart

如前所述，让我们展示一个可能的改进后的柱状图。

![一个更好的设计的柱状图](img/deba45f4f8a46136bb5709f3b68e901a.png)

一个更好的设计的柱状图

**为什么我认为这个图表更好？**

1.  轴标题已清理。

1.  添加了数据源。

1.  通过使用两种不同深度的蓝色，在真实寿命预期和预测寿命之间有清晰的区分。

1.  通过注释突出 20 世纪初寿命预期的大波动。这些注释甚至有一个链接可以导航到维基百科并了解更多关于这个时期的信息。

![改进的总结](img/9986d37550dffa5e220b0baee2a27c9e.png)

改进的总结

### 线形图 – 时间序列的默认图表

现在，是“专业”版本。线形图是我们通常应该为时间序列数据构建的图表。

![一个最终提出的线形图](img/8bd51f439e0f8ededc1748a1b78b6827.png)

一个最终提出的线形图

**为什么我认为这个图表更好？**

1.  首先，蓝色的墙不见了。这意味着我们的眼睛不需要主动消除这种视觉噪音，以便专注于图表的其他区域。

1.  有线条可以帮助人眼不被波动所淹没。例如，检查 1900 年到 1915 年。使用折线图，你的大脑处理的是周期性增加，但使用条形图，那是非常困难的。

1.  我在注释中引用的年份中添加了视觉提示，如粗标记和粗线条。这有助于直接将文本与特定线条部分联系起来。使用条形图，你看到的是一个大致的区域，但无法精确指出特定的年份。

![改进总结](img/6af02a1a604dc491f03d5169e496b77a.png)

改进总结

### 如何创建此图表的技巧

(1) 为了区分实际与预测的线条，为主折线图添加 1 条轨迹，为预测折线图添加 1 条轨迹。

```py
prior_2022_country_data = (df[df['country'] == country]
                           .query("year <= 2023"))
```

```py
fig.add_trace(go.Scatter(
    x=prior_2022_country_data['year'],
    y=prior_2022_country_data['life_expectancy'],
    mode='lines',
    line=dict(dash='solid', color='rgb(0, 51, 153)'),
    showlegend=False,
))
```

```py
post_2022_country_data = (df[df['country'] == country]
                          .query("year >= 2023"))
fig.add_trace(go.Scatter(
    x=post_2022_country_data['year'],
    y=post_2022_country_data['life_expectancy'],
    mode='lines',
    line=dict(dash='dot', color='rgba(0, 51, 153, 0.5)'),
    showlegend=False,
))
```

(2) 为了突出特定的年份，为想要突出的每个年份添加 1 条轨迹。

```py
def _highlight_years(df, specific_years):
    specific_years_data = df[(df['country'] == country) &amp; (df['year'].isin(specific_years))]
    fig.add_trace(go.Scatter(
        x=specific_years_data['year'],
        y=specific_years_data['life_expectancy'],
        mode='lines+markers',
        line=dict(width=5.5, color='rgb(0, 51, 153)'),
        marker=dict(
            size=8,
            color='white',
            line=dict(color='rgb(0, 51, 153)', width=4)
        ),
        showlegend=False,
    ))
```

```py
_highlight_years(df, [1917, 1918, 1919, 1920, 1921, 1922])
_highlight_years(df, [1933])
_highlight_years(df, [1941, 1942, 1943, 1944, 1945])
```

## 总结

总结来说，选择适合你数据的正确可视化可以显著提高清晰度和参与度。虽然条形图有其位置，但点图和折线图通常为比较类别或可视化时间序列提供了更干净、更直观的替代方案。

### 代码在哪里可以找到？

在我的仓库和实时 Streamlit 应用中：

+   Git 仓库：[`github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main`](https://github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main)

+   [Streamlit 应用](https://plotly-great-examples-fs7ctvf5zhvw44nniybkcb.streamlit.app/)

### 致谢

+   [1] Cole Nussbaumer。[用数据讲故事的书。](https://www.storytellingwithdata.com/books)

+   [2] AddTwoDigital 代理。[不多条形图文章。](https://www.addtwodigital.com/add-two-blog/2021/6/16/rule-17-not-too-many-bars)

+   [3] Stephen Few。[给我看数字的书。](https://www.goodreads.com/book/show/543936.Show_Me_the_Numbers)

## 进一步阅读

感谢阅读这篇文章！如果你对我的其他书面内容感兴趣，这里有一篇文章收集了我所有其他博客文章，按主题组织：数据科学团队和项目管理、数据讲故事、营销与出价科学以及机器学习与建模。

> [**所有我的书面文章都在这里**](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

## 请保持关注！

如果你想在发布新的书面内容时收到通知，请在 Medium 上关注我或订阅我的 Substack 通讯。此外，我很乐意在领英上与你聊天!

> [**获取关于数据科学的最新书面内容通知**](https://medium.com/@joparga3/subscribe)
> 
> [**Jose 的 Substack | Jose Parreño Garcia | Substack**](https://joseparreogarcia.substack.com/?r=48950f&utm_campaign=pub-share-checklist)

* * *

*原文发表于[`joseparreogarcia.substack.com`](https://joseparreogarcia.substack.com/p/awesome-plotly-with-code-series-part?r=48950f).*
