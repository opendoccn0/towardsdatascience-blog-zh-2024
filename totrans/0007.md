# 3 个关键调整将使你的 Matplotlib 图表准备好发布

> 原文：[`towardsdatascience.com/3-key-tweaks-that-will-make-your-matplotlib-charts-publication-ready-18e41eaac589`](https://towardsdatascience.com/3-key-tweaks-that-will-make-your-matplotlib-charts-publication-ready-18e41eaac589)

数据可视化比查看原始的、数值数据提供了更深入的见解。

然而，创建吸引人的图表需要时间和精力。Matplotlib 是 Python 中数据可视化的事实标准库。它简单易用，已经使用了数十年，你想要的一切都可以通过一次网络搜索找到。

但并非一切都那么美好。**Matplotlib 的可视化默认看起来非常糟糕**，作为数据专业人士，你将不得不转动许多齿轮才能得到可用的东西。今天文章的目标就是帮助你达到这个目标。

最后，你将得到一个可以粘贴到任何 Jupyter Notebook 中的代码片段。

## Matplotlib 默认样式的弊端是什么？

你不需要下载任何数据集来跟随。你将创建一个具有递增趋势和可重复季节性模式的合成时间序列数据集：

```py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Single season multiplier factors - for seasonality effect
seasonal_multipliers = [1.1, 1.3, 1.2, 1.5, 1.9, 2.3, 2.1, 2.8, 2.0, 1.7, 1.5, 1.2]
# Immitate 10 years of data
xs = np.arange(1, 121)

time_series = []
# Split to 10 chunks - 1 year each
for chunk in np.split(xs, 10):
    for i, val in enumerate(chunk):
        # Multiply value with seasonal scalar
        time_series.append(float(val * seasonal_multipliers[i]))

x = pd.date_range(start="2015-01-01", freq="MS", periods=120)
y = time_series      

print(x[-10:])
print(y[-10:])
```

![图片 1 - 时间序列数据（图片由作者提供）](img/23b6e4ba379a3c70b7ca9823b5899b08.png)

图片 1 – 时间序列数据（图片由作者提供）

由于 `dataset` 有日期作为索引，并且只有浮点值作为属性，你可以直接通过 `plt.plot()` 绘制整个数据集：

```py
plt.figure(figsize=(9, 6))
plt.plot(x, y)
plt.show()
```

![图片 2 - 默认的 matplotlib 图表（图片由作者提供）](img/2f918ad404190e93fbf379184a927a39.png)

图片 2 – 默认的 matplotlib 图表（图片由作者提供）

**它的一切都让人联想到 2002 年**。低分辨率。周围的框。字体大小。

几个调整就能解决的问题。

## 调整 #1 – 调整 rcParams 以设置整体主题

逐个调整每个图表是浪费时间的一种方式。

最后，你创建的大部分图表都将有一个基本的 **主题**。一次性声明并在所有地方重复使用它是有意义的。这就是 `rcParams` 的作用。

以下代码片段更改了许多设置，并确保你的图表以 SVG 格式渲染。如果你明确地将图表保存到磁盘上，这部分内容不会产生影响，但在笔记本环境中，这将产生巨大的差异：

```py
import matplotlib_inline
matplotlib_inline.backend_inline.set_matplotlib_formats("svg")

plt.rcParams.update({
    "figure.figsize": (9, 6),
    "axes.spines.top": False,
    "axes.spines.right": False,
    "font.size": 14,
    "figure.titlesize": "xx-large",
    "xtick.labelsize": "medium",
    "ytick.labelsize": "medium",
    "axes.axisbelow": True
})
```

现在，当你再次调用 `plt.plot()` 时，图表将看起来有些可接受：

```py
plt.plot(x, y)
plt.title("Sales Over Time")
plt.xlabel("Time Period")
plt.ylabel("Sales in 000")
plt.show()
```

![图片 3 - 调整图表主题（图片由作者提供）](img/b9debe32b905a2183d95898ca83f7958.png)

图片 3 – 调整图表主题（图片由作者提供）

还未完全达到目标，但这个想法只是设置一个基本主题。你不应该在 `rcParams` 中包含图表特定的指令。

## 调整 #2 – 将字体带入 21 世纪

你可以在 `rcParams` 中更改的另一件事是字体。

你可以从互联网上下载任何 TTF 字体，并通过 Matplotlib 的 `font_manager` 加载它。我将使用 [Roboto Condensed](https://fonts.google.com/specimen/Roboto+Condensed)，但你可以自由选择你喜欢的字体：

```py
import matplotlib.font_manager as font_manager

font_dir = ["/path/to/Roboto_Condensed"]
for font in font_manager.findSystemFonts(font_dir):
    font_manager.fontManager.addfont(font)

plt.rcParams.update({
    "font.family": "Roboto Condensed"
})
```

要验证字体是否已更改，只需重新运行之前提到的绘图代码片段即可：

```py
plt.plot(x, y)
plt.title("Sales Over Time")
plt.xlabel("Time Period")
plt.ylabel("Sales in 000")
plt.show()
```

![图像 4 - 更改字体（图片由作者提供）](img/5d98b00cbe62708fa37c53f6eafd00b6.png)

图像 4 – 更改字体（图片由作者提供）

关于整体主题更改的讨论就到这里。接下来，让我们具体讨论。

## 第 3 次调整 – 根据你的图表类型进行具体微调

不同的图表类型在微调时会有不同的首选方法。

对于折线图，你可以更改线条颜色和宽度，甚至可以添加填充区域部分，使图表看起来更像仪表盘。

下面代码片段中做出的其他更改纯粹是外观上的——标题位置和 y 轴限制：

```py
# 1\. Line color and width
plt.plot(x, y, color="#1C3041", linewidth=2)
# 2\. Add shaded area below the line
plt.fill_between(x, y, color="#1C3041", alpha=0.3)
# 3\. Change title location and font weight
plt.title("Sales Over Time", loc="left", fontdict={"weight": "bold"}, y=1.06)

plt.xlabel("Time Period")
plt.ylabel("Sales in 000")
plt.show()
```

![图像 5 - 最终图表（图片由作者提供）](img/b5d69b263bcd36240f88d31c85f07d1d.png)

图像 5 – 最终图表（图片由作者提供）

现在几乎是一个可以发布的可视化作品了！

几处特定的调整可以带来很大的不同，但如果没有打下坚实的基础，这一切都是不可能的。

## 总结

许多数据专业人士完全忽视了 Matplotlib，因为它的默认外观。

他们认为“这太模糊且糟糕，我不能把这样的视觉图表发给我的老板。”但现实与真相相去甚远。你可以更改一系列参数，最终得到一个可以带到任何地方的代码块——到每个脚本、笔记本和环境。

我鼓励你尝试调整参数，以进一步个性化整体外观和感觉，并在下面的评论部分分享你的偏好。

* * *

*[想要提升你的数据可视化技能？加入我的 Substack，与成千上万志同道合的人一起获取专家建议和独家内容。](https://darioradecic.substack.com/)*

> [**使用 Python 进行数据涂鸦 | 达里奥·拉代奇 | Substack**](https://darioradecic.substack.com/)

*最初发布于[`darioradecic.substack.com`](https://darioradecic.substack.com/p/you-need-to-fix-these-3-things-right)。*
