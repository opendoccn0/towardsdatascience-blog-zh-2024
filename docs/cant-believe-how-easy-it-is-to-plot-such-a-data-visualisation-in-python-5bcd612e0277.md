# 让你的 Python 数据可视化图表更加“圆润”

> 原文：[`towardsdatascience.com/cant-believe-how-easy-it-is-to-plot-such-a-data-visualisation-in-python-5bcd612e0277`](https://towardsdatascience.com/cant-believe-how-easy-it-is-to-plot-such-a-data-visualisation-in-python-5bcd612e0277)

![由作者生成的图表](img/63fc455e3dce30060bacb094ca2e6004.png)

由作者生成的图表

如果你的工作包括在图表上绘制数据以展示洞察力，你可能听说过 Circos 图，因为它有华丽的展示效果。实际上，它不仅外观好看，而且在可视化复杂关系方面也非常出色，例如在基因组研究中基因之间的联系。当然，在一般的可视化用例中，还有一些好处，比如更有效地利用空间，用循环突出模式等。

你可能认为绘制 Circos 图可能很困难，但我会说不是。有了名为 `PyCirclize` 的神奇可视化工具，你可以在 Python 中极其容易地做到这一点。

在这篇文章中，我将逐步向你展示如何绘制一个非常基本的 Circos 图。在下一篇文章中，我将添加一些实际用例和更复杂的图表，使用这个库。

我们不要在如何安装库上浪费太多时间。它可以通过 `pip` 轻易地添加到你的 Python 环境中。

```py
$ pip install pycirclize
```

## 1. 快速入门

![Image by Sekau67 from Pixabay](img/b85d7868ef9a2d25d5b4e1de8751dae0.png)

图片由 [Sekau67](https://pixabay.com/users/sekau67-804654/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=6552970) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=6552970)

在我们绘制第一个 Circos 图之前，先看看它是如何工作的。

当然，在所有这些之前，我们需要从库包中导入 `Circos` 模块。

```py
from pycirclize import Circos
```

通常，我们希望圆圈有多个扇区。我们需要使用扇区元数据初始化一个 Circos 对象。在传递给 `Circos` 构造函数之前，扇区需要在字典中定义。

```py
# Initialize circos sectors
sectors = {"A": 1, "B": 2, "C": 3, "D": 4}
circos = Circos(sectors, space=5)
```

`space` 指定了我们想要在扇区之间添加多少填充。如果设置为零，这将变成一个“饼图”。

接下来，循环遍历扇区，并使用我们想要显示的内容渲染每个扇区。

```py
for sector in circos.sectors:
    sector.axis(lw=2)
    sector.text(f"Sector: {sector.name}={sector.size}", size=15)
```

`sector.axis()` 告诉库绘制每个扇区的边界。`lw=2` 表示“线宽”设置为 2，比默认值更粗。然后，`sector.text()` 函数显示每个扇区的图例。`sector.name` 是我们之前定义的扇区字典的键，而 `sector.size` 是字典的值，它定义了扇区的大小。我们传递的大小将被归一化，所以我们不需要担心这一点。

最后，我们需要绘制它。下面的代码将完成这个任务。

```py
fig = circos.plotfig()
```

这里是效果和完整的代码片段。

![图片](img/b827029309387edf0e9d2190c19f9168.png)

```py
from pycirclize import Circos

# Initialize circos sectors
sectors = {"A": 1, "B": 2, "C": 3, "D": 4}
circos = Circos(sectors, space=5)

# Loop the sectors and generate the graph
for sector in circos.sectors:
    sector.axis(lw=2)
    sector.text(f"Sector: {sector.name}={sector.size}", size=15)

# Plot it
fig = circos.plotfig()
```

## 2. 基本用法 - 可视化流量

![Image by Harut Movsisyan from Pixabay](img/6631278ffcc823760a8051277627780f.png)

图片由 [Harut Movsisyan](https://pixabay.com/users/harutmovsisyan-2839589/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1492099) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1492099)

现在，让我们看看如何使用这个库创建一个实用的 Circos 图表。我将模拟一个现实世界的问题。

假设我们有一个交叉路口的交通数据集。我们想要可视化从每个方向进入这个交叉路口的车辆数量。

首先，我们需要从 PyCirclize 库中导入`Circos`图表类型。然后，让我们也导入 Numpy 来生成一些虚拟数据。

```py
from pycirclize import Circos
import numpy as np
```

接下来，让我们创建四个方向和代表一天 24 小时的 x 轴。

```py
# Sectors represent different directions of the intersection,
# with the x-axis representing 24 hours of the day
sectors = {"North": 24, "East": 24, "South": 24, "West": 24}
circos = Circos(sectors, space=5)
```

然后，在`circos.sectors`的每个扇区的循环中，我们需要模拟`x`（24 小时）和`y`（车辆数量）。

```py
### Please be advised that the code below needs to run in the sectors for-loop

# Simulate x (24 hours) and y (number of vehicles)
x = np.linspace(0, 24, 24)
y = np.random.randint(10, 1000, 24)  # Simulated hourly vehicle numbers
```

作为第一步，让我们添加一个柱状图，如下所示。元组`(10, 50)`表示我们希望圆从中心向外延伸 10 个像素开始，并在第 50 个像素处停止。在这个环形区域内，将渲染柱状图。

```py
# Plot bars for the number of vehicles passed the intersection
bar_track = sector.add_track((10, 50))
bar_track.bar(x, y)
```

下面是效果，相当酷。

> 请注意，代码需要放入 for 循环中。此外，在最后需要调用`circos`对象的`plotfig()`方法。如果您不确定，请向下滚动以获取**保证可运行的完整代码片段**。

![](img/735f40caf81e040f8b3e364a0d032847.png)

接下来，让我们添加折线图来显示流量趋势。这次，扇区从第 60 个像素开始，到第 100 个像素结束。回想一下，柱状图是在第 50 个像素结束的，所以这两个环形形状之间将有 10 像素的填充。

此外，`xticks_by_interval(1)`将确保每小时都有刻度。

```py
# Plot a line chart showing traffic volume trends throughout the day
line_track = sector.add_track((60, 100))
line_track.xticks_by_interval(1)
line_track.line(x, y)
```

这里是效果。

![](img/b8e70213b7426e8c0e8da031fc8052d6.png)

太好了！现在，让我们添加扇区的缺失标题。也就是说，城市中已经在`sectors`字典中的区域。

```py
# Plot sector name for identification
sector.text(sector.name, r=110, size=15)
```

`r=110` 表示文本应该在第 110 个像素处渲染，这为折线图留下了另外 10 个像素。大小控制字体大小。

![](img/cd7ac8ebf9f7ccc2231c03adfeacb4c9.png)

如果我们希望图表被扇区包围，我们可以调用`.axis()`函数来实现。

```py
# Add enclosed axis of the charts in the sectors
line_track.axis()
bar_track.axis()
```

![](img/53c05a8d422eadd8a5b6cc5a4ca11d2f.png)

这里是方便您的完整代码片段。它将生成上面的图表。

```py
from pycirclize import Circos
import numpy as np
np.random.seed(0)

# Sectors represent different areas in a city, with the x-axis representing 24 hours of the day
sectors = {"North": 24, "East": 24, "South": 24, "West": 24}
circos = Circos(sectors, space=5)

for sector in circos.sectors:
    # Simulate x (24 hours) and y (number of vehicles)
    x = np.linspace(0, 24, 24)
    y = np.random.randint(10, 1000, 24)  # Simulated hourly vehicle numbers

    # Plot bars for the number of vehicles passed the intersection
    bar_track = sector.add_track((10, 50))
    bar_track.bar(x, y)

    # Plot a line chart showing traffic volume trends throughout the day
    line_track = sector.add_track((60, 100))
    line_track.xticks_by_interval(1)
    line_track.line(x, y)

    # Plot sector name for identification
    sector.text(sector.name, r=110, size=15)

    # Add enclosed axis of the charts in the sectors
    line_track.axis()
    bar_track.axis()

fig = circos.plotfig()
```

## 摘要

![Image by Foundry Co from Pixabay](img/70005075c197b4c4e6348d669624d67c.png)

图片由 [Foundry Co](https://pixabay.com/users/foundry-923783/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=862993) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=862993)

在这篇文章中，我展示了 PyCirclize 库的表面功能。基本上，我介绍了什么是 Circos 图以及为什么有时我们会想使用它。我还模拟了一个关于可视化交叉路口不同方向交通量的真实世界用例，以展示使用这个库在 Python 中生成此类图表是多么容易。

我们已经看到这个库如何通过几行代码将数据集渲染成吸引人的洞察力图表，但这只是其能力的一小部分。因此，我下周的文章将再次深入探讨这个库。将有更复杂的图表，当然，还会模拟和展示真实世界的例子。请查看以下文章！

> [**Python 中展示多对多比例的可能是最好的数据可视化**](https://towardsdatascience.com/probably-the-best-data-visualisation-for-showing-many-to-many-proportion-in-python-40bdd24365d5)

请考虑订阅我的更新并接收电子邮件，这样您就不会错过像这篇文章这样的内容！

> 除非另有说明，所有图像均由作者提供
