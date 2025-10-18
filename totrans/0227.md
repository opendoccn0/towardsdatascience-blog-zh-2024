# 图表之战 - 堆积条形图与热图

> 原文：[`towardsdatascience.com/chart-wars-stacked-bar-chart-vs-heatmap-959423de6fee`](https://towardsdatascience.com/chart-wars-stacked-bar-chart-vs-heatmap-959423de6fee)

### 快速成功数据科学

![ChatGPT 图像](img/415ade2aec66a099d786e0b224a0e893.png)

ChatGPT 图像

快速 - 你有两个共享一个 _ 单个 _ 数值变量的 __ 分类变量，比较它们最好的可视化方法是什么？

如果你认为“堆积条形图”，这是可以理解的。毕竟，你当时是在时间压力下。

然而，堆积条形图可能会很快变得混乱。以下是一个使用一些*劳工统计局* [公有领域](https://www.bls.gov/bls/linksite.htm)数据的例子。两个分类变量是*支出类型*（如食物和交通）和*年龄段*。数值变量是*总支出百分比*。

![堆积条形图（作者绘制）](img/b06adbd076e970ba39f65a065b682df9.png)

堆积条形图（作者绘制）

很容易看出最大的总体支出，但即使用放大镜也很难按年龄段细分。而且 x 轴的值超过了 100%。

使用分组条形图稍微好一些，但阅读起来仍然很费劲：

![分组条形图（作者绘制）](img/522408151ede51dd664dfd1a0631136c.png)

分组条形图（作者绘制）

当我看到这样的图表时，我怀疑作者是否知道自己在做什么，或者他们是否故意试图模糊数据。

另一个选择是热图。热图是数据可视化技术，使用颜色在二维空间中显示值。以下是之前的数据以热图的形式呈现：

![热图（作者绘制）](img/2df18cead23e2996292b0d98e6483aaf.png)

热图（作者绘制）

与条形图相比，热图有几个改进。首先，它很吸引人，而繁忙的条形图则令人反感。每个单元格大小相同，因此小项目不会消失在视线之外。还有空间显示实际值。

你可以一眼看出最大的支出，并且详细的分级很明显。显著差异突出，颜色变化很小的行意味着所有年龄组的支出水平相似。

很容易看出*住房*是最大的支出，并且在整个一生中保持一致。*食物*也是恒定的。*交通*从青年到老年缓慢下降；*医疗保健*大致翻三倍；*保险*急剧下降；而*现金捐赠*（如对子女和慈善机构的捐赠）稳步增加。

在下一节中，我将回顾我是如何使用 Python、pandas 和 Plotly Express 创建这个热图的。

* * *

## 热图代码

以下代码将 CSV 文件加载为 pandas DataFrame，然后使用 Plotly Express 将其绘制为热图。输入数据是 2021 年*[消费者支出调查](https://www.bls.gov/cex/tables-getting-started-guide.htm#section2)*的简略版，由 __ 美国人口普查局*编制。

> **注意：**由于我删除了像*阅读*、*烟草*和*杂项*这样的低影响类别，支出百分比列的总和不会达到 100%。

### 导入库和加载文件

在这个项目中，我们将使用第三方库[pandas](https://pandas.pydata.org/pandas-docs/stable/getting_started/install.html)和[Plotly Express](https://pypi.org/project/plotly-express/)。您可以在前面的超链接中找到安装说明。

我们将使用其 URL 地址从 GIST 加载 CSV 文件。然后，我们将 DataFrame 的索引设置为“支出类型”列，以便于绘图。

```py
import pandas as pd
import plotly_express as px

# Read in a CSV file as a DataFrame:
df = pd.read_csv('https://bit.ly/3RsVQkF', header=1)
df.set_index('Expenditure Type', inplace=True)
display(df)
```

![完整的 DataFrame（作者提供）](img/157635dc6759d83cae3c56bc6a320ff7.png)

完整的 DataFrame（作者提供）

这些值代表每个类别在总支出中的百分比。再次强调，这些值不会完全加起来达到 100%，因为我省略了一些较小的类别。

### 绘制热图

[Plotly Express](https://plotly.com/python/plotly-express/)与 Plotly 库的关系类似于 Seaborn 与 Matplotlib：更友好、更温和的绘图选择。Plotly Express 可以帮助您用最少的代码构建各种可视化。

以下代码比典型的 Plotly Express 代码更冗长，因为添加了带注释的单元格值。我还使用了一个*灰色*颜色刻度代替之前的黄色-橙色-棕色（`YlOrBr`）刻度。

```py
# Create the heatmap:
fig = px.imshow(df, 
                labels=dict(x="Age Bracket", 
                            y="Expenditure Type", 
                            color="Expenditure Pct"),
                color_continuous_scale='Greys',
                title='<br><br>
                       2021 Expenditure (Percent) by Age Bracket')

# Annotate cell values:
for i, expenditure_type in enumerate(df.index):
    for j, age_bracket in enumerate(df.columns):
        fig.add_annotation(x=j, y=i, 
                           text=str(df.loc[expenditure_type, age_bracket]), 
                           showarrow=False)
fig.update_annotations(font=dict(family="Arial", 
                                 size=12, 
                                 color="firebrick"))

# Set figure size and margins:
fig.update_layout(width=600, height=1000, 
                  margin=dict(l=20, r=10, t=20, b=20))

# Set axis labels to bold:
fig.update_yaxes(tickfont_family="Arial Black")
fig.update_xaxes(tickfont_family="Arial Black")

# Turn off color scale:
fig.update(layout_coloraxis_showscale=False)
```

热图是通过 Plotly Express 的`imshow()`方法生成的。它的参数包括 DataFrame；x-y 标签和热图单元格颜色（作为字典数据类型传递）；一个颜色刻度；以及一个标题。

注意标题字符串开头的 HTML 换行符（`<br>`）。如果没有这些，Plotly Express 的默认设置会将标题无端地放置在热图矩阵上方很高处。有人需要对此提出投诉。

这里唯一不太直观的代码是用于注释单元格的`for`循环。将单元格的值作为文本添加是可选的，因为颜色刻度可以处理这一点，但我发现这极大地改善了图形。这个过程是遍历两个分类列，并使用 Plotly 的`add_annotations()`方法来发布值。

> 这里有一个你可能知道的技巧：ChatGPT 和其他免费 LLM 在编写像这个循环这样的代码片段方面非常出色。我不再需要在网上挖掘关于我很少使用的晦涩事物的说明。虽然这最终可能会损害计算机程序员的就业前景，但对于像我这样的科学家来说，这是一个福音！哦，快乐的一天！

代码的其余部分格式化了图形并关闭了颜色刻度，因为有了注释，这些不再需要。

这里是使用灰色-红色颜色方案的热图：

![重新着色的热图（作者提供）](img/fd45b443d150e49ffd19a00cd4e1165f.png)

作者重新着色的热图

Plotly Express 生成*动态*可视化，具有如弹出*悬停窗口*等有用功能。这些窗口在光标经过所选图形元素（如热图单元格）时显示信息：

![活跃的悬停窗口（作者提供）](img/8a70908a84cdc4e4582fcbc898109eeb.png)

活跃的悬停窗口（作者提供）

这些悬停窗口在颜色或标注难以辨认时增加了清晰度。它们还允许您显示其他信息，例如 DataFrame 列中未直接包含的值。

* * *

## 摘要

热图使用二维网格和颜色渐变来可视化数据点的强度。它们对于揭示模式和相关性、识别热点以及同时比较多个变量非常有用。

与堆积条形图等竞争性可视化相比，热图仍然易于接近。因为它们的单元格大小都相同，小的贡献者不会被“缩放掉”，所有数据点都可以标注以增强清晰度。

Plotly Express 有一个内置方法，可以轻松地从 pandas DataFrame 创建热图。其悬停窗口功能帮助您查询显示并显示存储在 DataFrame 中的附加数据。

* * *

## 数据故事讲述

您最重要的数据可视化决策是选择正确的*图表类型*。如果您在这个决策上遇到困难，请访问*[从数据到可视化](https://www.data-to-viz.com/)*网站和*数据故事讲述*[图表指南](https://www.storytellingwithdata.com/chart-guide)。这两个网站都是数据科学家的有用资源。

* * *

## 更好的堆积条形图

堆积条形图并非全然不好。一种称为“Marimekko”图表的变体可以相当令人愉悦：

> [**使用 Python 制作美观且实用的 Marimekko 图表**](https://python.plainenglish.io/make-beautiful-and-useful-marimekko-plots-with-python-3c4c450c67b5)

* * *

## 感谢！

感谢阅读，并请关注我，未来将有更多*快速成功数据科学*项目。
