# 地球科学中的 Python：一项必备技能

> 原文：[`towardsdatascience.com/python-in-geoscience-an-essential-skill-df2e8fafab03`](https://towardsdatascience.com/python-in-geoscience-an-essential-skill-df2e8fafab03)

![数字地下 - 将地球科学和编程相结合。由 DALLE 3 生成的图像](img/7cfc8e796a08eb927378c479f3ed204c.png)

数字地下——将地球科学和编程相结合。由 DALLE 3 生成的图像

在地球科学领域，Python 越来越受欢迎，通常被推荐为任何对学习编程语言感兴趣的人的起点。它可以用于研究和开发，创建自定义应用程序来自动化工作流程，也可以在学习地球科学主题时作为辅助工具。

例如，在测井学中，有时很难理解阿奇方程的参数如何影响最终结果。尤其是如果你是初学者的话。

编程在地球科学中并不是一个新现象。在石油和天然气行业中，许多地球科学专业人士编写自己的代码或算法是很常见的。通常这会是早期的语言，如 FORTRAN 和 C。一些资深专业人士至今仍喜欢使用这些语言来创建自己的应用程序。然而，它们往往难以操作，对于新手程序员来说也不容易理解。

这就是 Python 发挥作用的地方。

由于其易于阅读和编写的特性，Python 是初学者的优秀语言，并且可以访问大量的开源库。甚至包括测井学在内的多个地球科学学科。不仅如此，互联网上还有大量的免费教程。

如果你仍然不确定学习 Python 是否值得，我将涵盖 5 个我认为它是值得学习的好技能的原因。这是针对那些不确定是否应该开始学习 Python 或从哪里开始的人，然而，它同样可以帮助那些已经开始学习并且对学习更多感兴趣的人。

## 易于学习和编写

正如上面提到的，Python 是初学者的优秀语言，特别是对于那些有地球科学和测井学背景的人来说。

这是因为它的语法易于阅读和编写。

例如，如果我们想执行一个简单的 for 循环——一个遍历特定条件并对每次迭代执行操作的循环，我们会编写：

```py
for i in range(5):
 print(i)
```

这将返回：

```py
0
1
2
3
4
```

如果我们用 C++来做同样的事情，我们需要编写以下代码：

```py
for(int i = 0; i < 5; i++)
 { std::cout << i << std::endl; }
```

我们可以立即看出，如果你不是 C++开发者，理解额外的语法会变得困难得多，并且需要更长的时间来解析。

上述代码片段之间的一个关键区别是，在 Python 中，我们不需要声明变量的类型。而 C++则需要声明 i 是一个整数。

这得益于 Python 是动态类型的。这意味着变量的类型可以在运行时确定，甚至在代码运行时还可以改变。例如，变量可以一开始是整数，后来变成字符串。

这对新手来说是个好消息，然而，对于习惯于静态类型的经验丰富的开发者来说，可能会有些不安。

## 研究与开发

![地球科学研究与人工智能的结合。由 DALLE3 生成的图像。](img/060132dde866db9a84bf4a3900fa105e.png)

地球科学研究与人工智能的结合。由 DALLE3 生成的图像。

使用 Python 分析大量井场数据集的过程可以变得简单。例如，pandas 和 numpy 等库简化了分析和处理此类数据的过程。

Jupyter Notebooks 提供了一个极好的地方来发展和扩展想法。不仅如此，它们还可以用来记录你的思维过程和任何你使用的方程式及其来源。这些笔记本可以与你的同事分享，甚至可以作为研究或会议论文的基础。

在编写代码时，你可能觉得 Jupyter Notebooks 有点限制，或者随着单元格数量的增加，开始变得复杂。正是在这个阶段，当我开发研究想法时，我会转而用脚本或自定义库编写代码，这样就可以从不同的位置多次调用。帮助我加快这一过程的一种方法是通过创建交互式前端。这允许我创建和显示关键参数以及任何输出。

图书馆，如[Streamlit](https://streamlit.io/)，提供了一种快速简单的方法来创建友好的用户界面，无需学习 HTML、CSS 和 JavaScript。

由于有大量的开源 Python 库，研究和开发过程可以加快。特别是在进行高级数据分析时。例如，你不必从头开始编写快速傅里叶变换，可以轻松地从 X 库中导入，然后应用于你的数据集。同样，在机器学习方面，你也不必从头开始，因为许多流行的算法已经实现在了 Scikit-Learn 等库中。

## 提升地球科学和岩石物理学的学习

当学习像岩石物理学这样的学科，其中包含许多方程式时，拥有一个可以轻松实验并可视化关键参数变化影响的平台会很有帮助。

![在 Streamlit 中开发的一个简单的孔隙率计算器，可用于探索不同参数的影响。图片由作者提供。](img/94bd483fbfa0418ce1357ff379b41f54.png)

在 Streamlit 中开发的一个简单的孔隙率计算器，可用于探索不同参数的影响。图片由作者提供。

例如，当您刚开始学习测井学时，您将了解 Archie 水饱和度方程。这个方程包含许多参数，如 a（曲折度指数）、m（胶结指数）和 n（饱和度指数），理解每个参数如何影响最终的水饱和度可能很困难。

了解它们影响的一种方法是在 Jupyter Notebook 中使用以下代码创建一个交互式示例。

```py
import ipywidgets as widgets
from IPython.display import display
import numpy as np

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

这将在您的 Jupyter Notebook 中创建以下设置，并且每次您修改一个参数，输出都会更新，从而允许您探索不同参数的影响。

![在 Jupyter Notebook 中探索 Archie 水饱和度方程的示例。图像由作者提供。](img/174d72940b2a1f5963df8104c1bb540b.png)

在 Jupyter Notebook 中探索 Archie 水饱和度方程的示例。图像由作者提供。

这个简单的例子可以进一步修改并应用于合成数据甚至真实数据，以帮助您更好地理解该方程。

## 地球科学和测井学 Python 库

如上所述，Python 拥有一系列开源且功能强大的库，可以使数据处理变得更加容易。

Pandas 可以用于加载、存储和分析以表格格式存储的数据。

Matplotlib 非常适合创建数据可视化。它可能一开始看起来会生成无聊和基本的图表，但只要有耐心和专注，它可以被操纵生成数据分析中常用的任何类型的图表。

除了这些库之外，还有许多特定于地球科学和测井学的库，包括：

**[LASIO](https://lasio.readthedocs.io/en/latest/)**: 一个简单而强大的库，可以轻松地将 .las 文件加载到可工作的 Python 格式。

```py
import lasio

# Load a LAS file
las = lasio.read("example.las")

# Print the header information
print("Well Information:")
print(las.well)
print("nCurve Information:")
print(las.curves)
print("nParameter Information:")
print(las.params) 
```

**[DLISIO](https://dlisio.readthedocs.io/en/stable/)**: 由 Equinor 开发的一个库，用于简化加载和探索复杂结构 DLIS 文件的过程。

```py
import dlisio

# Load a DLIS file
with dlisio.load("example.dlis") as file:
    # Assuming there's at least one frame
    for d in file:
        # Print logical file information
        print("Logical File:")
        print(d.describe())

        # Access and print specific frame information if needed
        for frame in d.frames:
            print("nFrame Information:")
            print(frame.describe())
```

**[Welly](https://pypi.org/project/welly/)**: 一个有用的库，提供了一系列用于处理井日志数据的工具，包括加载 LAS 文件、数据质量检查、生成井日志图等。

```py
from welly import Well

# Load a LAS file using Welly
well = Well.from_las("example.las")

# Display a summary of the well
print(well)
```

**[StripLog](https://code.agilescientific.com/striplog/)**: 一个用于生成、处理和分析地层和年代地层学地下地层图的库。

**[GemPy](https://www.gempy.org/)**: 用于创建复杂 3D 结构地质模型的库，可以考虑到地质结构，包括断层、褶皱和不整合。

## 职业发展

![地球科学和编程领域未来职业的道路。图像由 DALLE3 生成。](img/ab3ebef45b71d936c1c861498dc221bb.png)

地球科学和编程领域未来职业的道路。图像由 DALLE3 生成。

对于地球科学专业人士来说，石油和天然气行业经历各种繁荣与萧条周期并非秘密。尽管并非你的过错，你可能会发现你在当前职位上的时间已经结束。

在良好的学习时期利用 Python 学习是有益的，尤其是如果你正在寻找转向不同角色或行业的职业转变。Python 是数据科学和机器学习大多数职位的基本技能。在简历/求职信上拥有 Python 可以不仅展示你的技能，还可以展示你对自我发展和跟上最新技术的承诺。

为了进一步在你的简历或求职信中证明这项技能，强烈建议在 GitHub 账户上创建一些示例项目。然后你可以向潜在雇主展示你如何将 Python 应用于实际技能。有许多文章详细介绍了如何为潜在雇主创建一个出色的 GitHub 个人资料。

承认，**[我的 GitHub 个人资料](https://github.com/andymcdgeo/Petrophysics-Python-Series)** 中确实有一些项目组织得不够好。但我确保突出的是我的 Python 和地球物理系列。这个系列展示了我在过去几年中构建的一些笔记本，这些笔记本探索了 Python 如何与地球物理数据集一起使用。这包括使用 matplotlib 创建简单的测井图，到应用机器学习算法来预测缺失数据。

除了在简历上看起来不错之外，如果你已经以易于访问的方式在 Jupyter 笔记本中记录了你的学习内容，那么你就有了一份出色的未来参考指南。

## 摘要

Python 是一项值得学习的技能，尤其是在地球科学领域。它不仅可以帮助你的日常工作，还可以帮助你改善未来的职业选择，如果你希望改变行业或工作。本文已经涵盖了学习 Python 将带来的一些好处。

此外，已经有一些 Python 开源库可以帮助那些在石油和天然气行业以及更广泛的地球科学领域工作的人。当你超越基本课程材料时，这些是很好的起点，因为这些工具可以直接应用于你正在从事的工作或项目。

* * *

*感谢阅读。在你离开之前，你绝对应该订阅我的内容，并将我的文章放入你的收件箱。**[你可以在这里做到！](https://andymcdonaldgeo.medium.com/subscribe)** 此外，如果你喜欢这个内容并想表达你的感激之情，考虑给它一些掌声。
