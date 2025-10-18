# 与 Pandas 数据框无缝集成的四个可视化库

> 原文：[`towardsdatascience.com/four-visualisation-libraries-that-seamlessly-integrate-with-pandas-dataframe-b0dd851966c2`](https://towardsdatascience.com/four-visualisation-libraries-that-seamlessly-integrate-with-pandas-dataframe-b0dd851966c2)

![由作者在 Canva 中创建的图片](img/7d4165f8de90d7ccbd8f9e93e7bcf675.png)

图片由作者在 Canva 中创建

## 简介

几周前，我写了一篇文章，介绍了如何使用 Pandas 直接绘制其数据框，而不需要导入任何数据可视化库。实际上，它默认使用 Matplotlib 作为“绘图后端”。

> [**当 Pandas 足够用于数据可视化时，你不需要 Matplotlib**](https://towardsdatascience.com/you-dont-need-matplotlib-when-pandas-is-enough-for-data-visualisation-38d5680197a5)

实际上，Pandas 绘图后端就像是一个 API，其他库可以实现。因此，除了 Matplotlib 之外，还有许多其他令人惊叹的库可以被设置为后端。这意味着它们都可以作为可视化工具使用，当我们直接绘制 Pandas 数据框时。

在这篇文章中，我将介绍四个实现 Pandas 数据框后端 API 的库。因此，它们可以直接从数据框中绘制，甚至不需要导入。

## 0\. 准备工作

如前所述，一些 Python 数据可视化库甚至可以更好地与 Pandas 数据框集成。通常，它们支持 Pandas 绘图后端。通常，我们可以设置以下选项来更改后端可视化库。

```py
pd.options.plotting.backend = "<library_name>"
```

在我们演示这些库之前，让我们先导入 Pandas 模块并定义一个简单的 Pandas 数据框。

```py
import pandas as pd

# Sample DataFrame
df = pd.DataFrame({
    'Index': range(10),
    'Value': [x**2 for x in range(10)]
})
```

## 1\. Matplotlib

默认情况下，Pandas 绘图后端是 Matplotlib。这正是为什么我们可以直接使用 Matplotlib 绘制数据框的原因。

```py
df.plot(x='Index', y='Value', kind='line', title='matplotlib as backend');
```

![截图由作者创建](img/eaf1b18b41e2f1fbdb2d146d26263f11.png)

截图由作者创建

Matplotlib 不需要详细介绍。它被认为是 Python 中最基础的数据可视化工具之一。它的 API 相对底层，因此有很多空间来自定义展示方式，但大多数时候，我们可能需要付出更多努力才能做到这一点。

## 2\. Plotly

这是我最喜欢的 Python 数据可视化工具。它直接支持 Pandas 绘图后端。如果你还没有在你的环境中安装它，确保在使用之前安装。

```py
pip install plotly
```

然后，我们只需将选项设置为 `plotly`。在使用之前，我们甚至不需要导入它。

```py
pd.options.plotting.backend = "plotly"

df.plot(x='Index', y='Value', title='Plotly as backend')
```

![截图由作者创建](img/9dafe1421914735668392bc43c00a63e.png)

截图由作者创建

Plotly 的关键特性是其交互性。如图下 GIF 所示，我只演示了其选择和缩放手势。还有更多等待你去发现。

![由作者创建的 GIF](img/82bd9c079e733cc5c06197d164a3f3c4.png)

由作者创建的 GIF

除了这些，在我看来，Plotly 是 Python 中最容易使用的可视化工具之一。它支持大量可视化类型，并为我们实现了高级 API。大多数时候，我们只需要提供几个参数就能得到令人惊叹的图表。如果您从未尝试过，强烈推荐。

## 3. hvPlot

hvPlot 库可能相对不太为人所知。然而，我发现它与 Plotly 非常具有竞争力。它也非常交互式。当然，在我们能够使用它之前，需要安装这个库。

```py
pip install hvplot
```

类似地，由于 hvPlot 支持 Pandas 绘图后端，我们不需要导入它。下面的代码可以直接从 Pandas 数据框中绘图。

```py
pd.options.plotting.backend = "hvplot"

df.plot.line(x='Index', y='Value', title='hvPlot as backend')
```

![作者创建的截图](img/679f6446d45c0cbfbd4bb8b294d73f6d.png)

作者创建的截图

除了`df.plot.line`，hvPlot 还支持大多数常见的图表类型，如散点图、柱状图、直方图、箱线图甚至小提琴图。然而，要“启用”更多类型的图表，如小提琴图，我们需要从 hvPlot 导入一些方法，如下所示。

```py
import hvplot.pandas
```

完整的代码片段如下。请注意，语法从`df.plot`更改为`df.hvplot`，以便使用 hvPlot 的扩展方法。

```py
import numpy as np
import hvplot.pandas

df = pd.DataFrame({
    'Group': ['A', 'B', 'A', 'B', 'A', 'B', 'A', 'B', 'A', 'B'],
    'Values': np.random.randn(10)
})

violin_plot = df.hvplot.violin(y='Values', by='Group')
display(violin_plot)
```

![作者创建的截图](img/a07900ff2ed5b6d16ca91bfddb86ea23.png)

作者创建的截图

## 4. Bokeh

Bokeh 是 Python 中最受欢迎且功能强大的可视化库之一。它专为交互式图表设计。它也因其精美的展示而闻名。让我们看看如何将其启用为 Pandas 绘图后端。

当然，如果您还没有安装它，请运行`pip`来安装。

```py
pip install bokeh
```

需要注意的是，最新的 Pandas（v2.1.4）似乎与最新的 Bokeh（v3.5.1）不兼容。当我们想使用 Bokeh 作为 Pandas 绘图后端时，为了避免冲突，我们可以将其降级到 Bokeh（v2.4.3），如下所示。

```py
pip install bokeh==2.4.3
```

这就是为什么尽管 Bokeh 是一个很棒的库，但并不特别推荐它的原因。希望这个兼容性问题可以在以后得到解决。

安装库后，绘制数据框的代码如下，与其他的代码没有太大区别。

```py
pd.set_option('plotting.backend', 'pandas_bokeh')

df.plot_bokeh(x="Index", y="Value", kind="line", title="Boken as backend")
```

![作者创建的截图](img/d2c7f2d2063999c3f95f1021131a6474.png)

作者创建的截图

在调查使其工作期间，我发现不同环境中的行为可能会有所不同。如果您发现图表没有显示，可能需要明确要求 Bokeh 在笔记本环境中输出。在这种情况下，我们必须导入 Bokeh。

```py
import pandas_bokeh
pandas_bokeh.output_notebook()

pd.set_option('plotting.backend', 'pandas_bokeh')
df.plot_bokeh(x="Index", y="Value", kind="line", title="Boken as backend")
```

## 摘要

![Canva 中作者创建的图像](img/4053a4140a37fce9f84ced8d9d3609dc.png)

Canva 中作者创建的图像

在本文中，我介绍了四个支持 Pandas 绘图后端的可视化库。它们应该是与 Pandas 数据框集成的最容易的库。除了默认的 Matplotlib 之外，还有更多交互性和美观的库可供选择。Plotly、hvPlot 和 Bokeh 是其中最好的几个。希望这篇文章能帮助您轻松地绘制 Pandas 数据框。
