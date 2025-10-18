# 使用 Python 探索和理解石油物理学中的方程

> 原文：[`towardsdatascience.com/using-python-to-interactively-explore-and-understand-equations-in-petrophysics-705b3db8b2ab`](https://towardsdatascience.com/using-python-to-interactively-explore-and-understand-equations-in-petrophysics-705b3db8b2ab)

![使用 Python 探索石油物理学方程。图像由 DALLE-3 生成。](img/851eaaef014e0e383d227e5364f06841.png)

使用 Python 探索石油物理学方程。图像由 DALLE-3 生成。

当你学习一个具有众多方程和关系的专业技术主题，如石油物理学时，有时很难理解所有参数是如何相互关联的。

在我多年前开始从事石油物理学时，我使用 Excel 探索了一些常见的方程，例如阿奇水饱和度方程。这是一种理解每个参数对计算结果影响的好方法。

在本文中，我们将使用 Python 探索三种不同的方法，我们可以通过这些方法学习和理解不同参数对方程的影响。所使用的示例方程是阿奇水饱和度（Sw）方程，该方程用于计算岩石中充满水的孔隙体积。这可以用来推断岩石中存在多少烃。

如果你对石油物理学不熟悉，那么相同的流程和示例可以应用于你选择的任何方程。你可能需要调整最终示例以显示你想要看到的数据。

## 简单方程作为函数

探索方程最简单的方法是创建一个包含计算的函数。这个函数将接受多个参数，每个参数都分配了一个默认值。

通过为参数提供默认值，它允许我们调用我们想要更改的参数，而不是每次都输入它们。例如，如果我们想更改 `rt` 参数，我们可以这样调用函数：`archie_sw(rt=100)`

```py
def archie_sw(a=1, phi=0.15, m=2, rw=0.2, rt=200, n=2):
    Sw = ((a / phi**m) * (rw / rt))**(1/n)
    return Sw
```

然而，首先，如果我们调用函数而不提供任何参数，则将使用默认值。

```py
archie_sw()
```

这将返回一个 Sw 值：

```py
0.21081851067789195
```

如果我们更改一些参数，例如曲折度（`a`）和孔隙率（`phi`）参数：

```py
archie_sw(a=1.2, phi=0.25)
```

我们将得到一个新的 Sw 值

```py
0.13856406460551018
```

虽然这是一种探索阿奇方程参数的好方法，但每次更改值并重新运行单元格（s）可能会变得非常繁琐和耗时。

## 使用 ipywidgets 创建交互性

而不是每次我们想要更改一个参数时都必须重新运行并调用函数，我们可以在笔记本中使用交互式小部件。

这是通过从 **ipywidgets** 导入小部件并设置与每个参数相关联的多个子小部件来完成的。

首先，我们需要导入一些模块，第一个是来自 `ipywidgets` 的 `widgets`，为了在笔记本中显示我们的小部件，我们必须导入 `IPython.display` 的 `display`。

接下来，我们声明我们的 Archie 含水饱和度方程及其相关参数。然后，该函数在 `update_widget` 函数中被调用，该函数将

最后，我们可以设置我们想要显示的小部件，包括它们的类型、默认值以及它们接受的值范围。

```py
import ipywidgets as widgets
from IPython.display import display

# Archie's Equation function
def archie_sw(a, PHI, m, Rw, Rt, n):
    Sw = ((a / PHI**m) * (Rw / Rt))**(1/n)
    return Sw

# Interactive widget
def update_widget(a=1, PHI=0.2, m=2, Rw=0.1, Rt=2, n=2):
    Sw = archie_sw(a, PHI, m, Rw, Rt, n)
    print(f"Water Saturation (Sw): {Sw:.2f}")

widgets.interact(update_widget, 
                 a=widgets.FloatSlider(value=1, min=0.1, max=5, step=0.1, description='a:'),
                 PHI=widgets.FloatSlider(value=0.2, min=0.01, max=0.4, step=0.01, description='PHI:'),
                 m=widgets.FloatSlider(value=2, min=1, max=4, step=0.1, description='m:'),
                 Rw=widgets.FloatSlider(value=0.1, min=0.01, max=1, step=0.01, description='Rw:'),
                 Rt=widgets.FloatSlider(value=2, min=1, max=100, step=1, description='Rt:'),
                 n=widgets.FloatSlider(value=2, min=1, max=4, step=0.1, description='n:'))
```

当我们在笔记本中运行上面的单元格时，会显示以下交互式滑块。

![使用 ipywdigets 交互式更改关键 Archie 参数。图片由作者提供。](img/d3125939d15b737340d58153561c6680.png)

使用 ipywdigets 交互式更改关键 Archie 参数。图片由作者提供。

当调整任何滑块时，结果 Sw 会自动更新。

## 在 Jupyter 中使用 ipywidgets（数据框 + 对数图）

在处理岩石物理解释时，我们通常处理的是连续数据，而不是单个数据点。如果我们想探索每个参数及其对单个 Sw 值的影响，先前的方法定义了简单性。

我们可以通过使用一些真实世界的数据并创建一个基本的对数图来扩展我们上面所做的工作，该图会在任何参数更改时更新。

在这个例子中，我们从公开可用的 Volve 数据集中获取了一个孔隙率（`phi`）曲线和一个电阻率（`rt`）曲线。这两者都是 Archie 含水饱和度方程的必要输入。

然后我们可以调整剩余的参数，以展示对整个储层段的影响。

在最顶层的子图（轨迹）中，我们展示了使用默认参数计算出的含水饱和度，这为我们提供了一个基线。这个结果与使用交互式参数计算的结果并排绘制。

![交互式小部件来展示关键参数对 Archie 含水饱和度方程的影响。图片由作者提供。](img/fa7c34dbf8c959ad74fec61ee525e2de.png)

交互式小部件来展示关键参数对 Archie 含水饱和度方程的影响。图片由作者提供。

要生成上面的图表，你可以使用以下代码。

```py
import pandas as pd
import matplotlib.pyplot as plt
import ipywidgets as widgets
from IPython.display import display

df = pd.read_csv('../data/Volve/15_9-19.csv', usecols=['DEPTH','PHIT', 'GR','RT'], na_values=-999)

#Extract a small depth interval
df = df.query('3800 <= DEPTH <= 4100')

def archie_sw(a=1, phi=0.15, m=2, rw=0.2, rt=200, n=2):
    Sw = ((a / phi**m) * (rw / rt))**(1/n)
    return Sw

df['SW_ARCH_BASE'] = df.apply(lambda row: archie_sw(phi=row['PHIT'], rt=row['RT']), axis=1)

@widgets.interact(a=(0.5, 1.5, 0.05),
                  m=(1.5, 2.5, 0.05),
                  rw = (0.1, 10, 0.1),
                  n=(1.5, 2.5, 0.05))                  
def update_plot(a=1, m=2, rw=1, n=2):
    depth = df['DEPTH']

    df['SW_ARCH_NEW'] = df.apply(lambda row: archie_sw(phi=row['PHIT'], rt=row['RT'], 
                                                      a=a,
                                                      m=m,
                                                      rw=rw,
                                                      n=n), axis=1)

    fig, ax = plt.subplots(nrows=4, ncols=1, sharex=True, figsize=(20, 10))

    ax[0].plot(depth, df['SW_ARCH_BASE'], c='k')
    ax[0].plot(depth, df['SW_ARCH_NEW'], c='red')
    ax[0].fill_between(depth, 1, df['SW_ARCH_NEW'], color='green')
    ax[0].fill_between(depth, 0, df['SW_ARCH_NEW'], color='skyblue')

    ax[1].plot(depth, df['RT'], c='k')
    ax[2].plot(depth, df['PHIT'])
    ax[3].plot(depth, df['GR'], c='green')

    ax[0].set_ylim(0, 1.0)
    ax[1].semilogy()
    ax[2].set_ylim(0, 0.5)
    ax[3].set_ylim(0, 150)

    ax[0].set_ylabel('SW')
    ax[1].set_ylabel('RT')
    ax[2].set_ylabel('PHIT')
    ax[3].set_ylabel('Gamma')

    plt.show()
```

## 摘要

你能将学习过程变得越互动，你保留所学习信息的可能性就越大。

在这篇文章中，我展示了三种不同但简单的方法，你可以使用 Python 来帮助你理解石油物理学中的一个基本方程。通过在最终示例中允许参数交互，我们可以探索它们对真实世界数据的影响。

## 使用的数据集

本教程中使用的数据是 Equinor 在 2018 年发布的 Volve 数据集的一个子集。有关数据集的完整详细信息，包括许可证，可以在以下链接中找到

[Volve 场数据集下载 – Equinor](https://www.equinor.com/energy/volve-data-sharing?source=post_page-----ef7dfed94077--------------------------------)

Volve 数据许可证基于 CC BY 4.0 许可证。有关许可证协议的完整详细信息可以在以下链接中找到：

[`cdn.sanity.io/files/h61q9gi9/global/de6532f6134b9a953f6c41bac47a0c055a3712d3.pdf?equinor-hrs-terms-and-conditions-for-licence-to-data-volve.pdf`](https://cdn.sanity.io/files/h61q9gi9/global/de6532f6134b9a953f6c41bac47a0c055a3712d3.pdf?equinor-hrs-terms-and-conditions-for-licence-to-data-volve.pdf=)

* * *

*感谢阅读。在离开之前，你绝对应该订阅我的内容，以便将我的文章直接发送到你的邮箱。**[你可以在这里做到！](https://andymcdonaldgeo.medium.com/subscribe)** 此外，如果你喜欢这个内容并想表达你的感谢，考虑给它一些点赞。*
