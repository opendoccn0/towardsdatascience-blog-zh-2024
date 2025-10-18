# 理解 Shiny for Python 的两种面貌：核心和 Express

> 原文：[`towardsdatascience.com/understanding-the-two-faces-of-shiny-for-python-core-and-express-7a6450b8bd59`](https://towardsdatascience.com/understanding-the-two-faces-of-shiny-for-python-core-and-express-7a6450b8bd59)

![由 Vincent van Zalinge 在 Unsplash 上拍摄的照片](img/c10acf2dc7bf1158a04225ffcf667302.png)

[Vincent van Zalinge](https://unsplash.com/@vincentvanzalinge?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/two-giraffe-illustration-4Mu2bXIsn5Y?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 上的照片

Posit 正在以非常快的速度在 Python 领域建立其影响力。[Shiny for Python](https://shiny.posit.co/blog/posts/shiny-python-general-availability/) 去年宣布推出，随后不久又发布了 [Shiny Express 宣布](https://shiny.posit.co/blog/posts/shiny-express/)。但如果你是 Shiny 或 Python 世界的初学者，你应该先学习哪个工具，以及如何无缝地从一种工具切换到另一种工具？在这篇文章中，我将介绍 Shiny 的“核心”和“Express”的结构分解及其关键区别。

* * *

## 所有 Shiny 事物是什么？

> Shiny "核心"

Shiny for Python 是一个用于在 Python 中构建交互式网络应用的框架。在这篇文章中，我将介绍 Core Shiny 的一些基础组件，但如果你想要深入了解并学习如何使用 Shiny Core 从基础到样式构建网络应用，请查看我关于这个主题的[上一篇文章](https://medium.com/towards-data-science/learn-shiny-for-python-with-a-puppy-traits-dashboard-cc65f05e88c4)。

> Shiny "Express"

Shiny Express 被设计成使开始使用 Shiny 变得更加容易，并使用最少的样板代码编写简单的应用程序。

> 如果核心已经存在，为什么还需要 Express？

根据 Posit 的说法，Shiny Core 比其他 Python 网络应用框架具有很大的优势，这得益于其效率。例如，当用户输入内容时，Streamlit 会重新渲染整个应用程序脚本，而 Shiny 只会重新执行需要更新的应用程序部分。Shiny 还提供了一系列强大且不断发展的功能，用于构建复杂的网络应用。

然而，Streamlit 的优势在于它易于启动和运行，可以快速构建原型并快速迭代。Shiny Express 是 Posit 对 Shiny Core 缺失的这种特定优势的回应，将两者的最佳特性结合起来——效率和快速原型设计。

那么，让我们来看看它们是如何构建的。

* * *

## 设置 Python 环境

+   安装 Shiny for Python 扩展（适用于 VSCode）

+   通过运行 `pip install shiny` 安装所需的包。

* * *

## 开始使用 Shiny 应用程序

这个基础命令使得使用 Shiny 模板开始变得非常容易。

```py
Shiny create --help
```

![](img/6d148645659244dcae3cf550ec667042.png)

此命令将打开各种 Shiny 模板的选项。这些初始选项在 Core 和 Express 之间没有区别。

我将选择基本-app 模板并运行命令`shiny create -t basic-app.` 当我运行此命令时，我会得到创建 Shiny Express Web 应用程序的选项，如果选择否，则默认创建 Core 应用程序模板。

```py
shiny create -t basic-app
```

![](img/bbd40f096f15e85cd6dc0369ea15c33e.png)

无论是哪种选项，都会在所选目录中创建一个名为 basic-app 的文件夹，并包含一个`app.py`文件。让我们比较`app.py`文件的内容。

* * *

## 比较 app.py 文件结构

下面是 Core 和 Express 的对比，包括`app.py`文件及其输出。输出看起来很相似，但主要区别在于`app.py`如何结构化`ui`和`server`函数。

> Shiny Core:

在 Shiny Core 中，类似于 R Shiny，`app.py`文件中有一个`ui`和`server`组件。`ui`包含应用程序的前端，而`server`逻辑处理后端。

![](img/07d228d6b612ad1d142d83396241fbd2.png)

在上面的应用程序中，`ui`有这三个组件：

+   `ui.panel.title`用于创建“Hello Shiny”标题。

+   `ui.input.slider`用于创建 N 值的滑块。

+   `ui.output_text_verbatim`将从服务器逻辑中提取文本输出并原样显示。

服务器有以下组件

+   `render.text`用于定义计算 N*2 的逻辑，并将其作为文本字符串传递给`ui`函数，在前端显示。

> Shiny Express:

另一方面，Shiny Express 没有将`ui`和`server`函数分开。前端和后端逻辑以单个代码块序列的形式流动，如下所示。

![](img/6f06ea77beab67a7e086891761ab3307.png)

该应用程序的组件有

+   `ui.panel.title`用于创建“Hello Shiny”标题。

+   `ui.input.slider`用于创建 N 值的滑块。

+   `render.text`用于定义计算 N*2 的逻辑，并将其直接作为文本字符串显示，而不是传递给任何`ui`函数。

在 Express 中，运行的任何内容都会按照命令执行的顺序显示。在 Core 中，`ui`函数具有前端显示内容的顺序，与`server`端步骤的顺序无关。这种差异将在下一个如何向每个应用程序添加新组件的示例中变得更加清晰。

* * *

## 向 Web 应用程序添加新组件

我现在将向我的 Web 应用程序添加第二个标题、滑块和文本输出。让我们先看看在 Shiny Core 中这会是什么样子。

> Shiny Core:

除了现有的组件外，在`ui`函数内部，我将添加以下三个组件：

+   `ui.panel.title`用于创建“更多滑块”标题。

+   `ui.input.slider`用于创建 Z 值的滑块。

+   `ui.output_text_verbatim`将从服务器逻辑中提取文本输出并原样显示。

在`server`函数内部，我将添加以下组件：

+   使用 `render.text` 定义计算 Z*3 的逻辑，并将其作为文本字符串传递给 `ui` 函数。

这是 Shiny Core 现在的完整代码和输出看起来像这样：

![](img/5bbd603d30b0e8a543e504559330f9bc.png)

> Shiny Express:

另一方面，在 Shiny Express 中，由于没有 `ui` 和 `server` 函数的分离，我将根据我希望在网页应用程序中看到的方式，将前端和输出组件添加到我的代码中。

![](img/67feec9ce992e1812485ef8dcb6c443e.png)

* * *

## 这些差异为什么很重要？

虽然这看起来像是应用结构方法上的微小差异，但我相信这对这两种方法所能激发的场景类型有重大影响。例如：

> 开发场景

+   Shiny Express 允许快速原型设计，与 Streamlit 的优势相一致。在编写代码时，你不需要过多关注结构，而真正关注的是你希望信息在应用程序中呈现的流程。

+   另一方面，Shiny Core 提供了一种非常结构化的方法，虽然一开始创建起来可能耗时，但随着应用规模的扩大，效果良好。

> 学习能力

+   Shiny Express 学习起来更快，因此它可以是进入 Shiny 世界的一个很好的第一步。

+   Shiny Core 需要一些时间来学习和适应其结构，但随着应用规模的扩大和超越原型设计，它值得付出努力。

* * *

## 将代码从一种格式翻译到另一种格式

在 Shiny for Python 文档页面上，所有/大多数代码片段都已更新，包括 Core 和 Express 的示例。例如，在下面的创建下拉菜单的示例中，有两个代码标签页，每个标签页对应 Shiny 的一个方面。

![](img/e0152343436106f0314f63b8a913eade.png)

* * *

## 现在 Express 已经到来，Shiny Core 是否会消失？

不。根据 Posit 的 [公告](https://shiny.posit.co/blog/posts/shiny-express/)，Shiny Express 并不会消失。以下是其中的一些片段，表明它们都将继续服务于构建满足从原型到生产所有用户场景的网页应用程序。

![](img/75d47347ef6651a409b3bd0bd9924d3f.png)

公告还明确了这两个是如何相互配合的。

![](img/f1d61373c04376563e285b168f11903d.png)

* * *

## 从哪里开始？

+   首先考虑你追求的场景，因为 Shiny Express 非常适合原型设计，而 Shiny Core 如果你需要结构来创建复杂的应用程序则非常出色。

+   如果你来自 Streamlit 背景，Shiny Express 是一个很好的入门点。

+   如果你来自 Shiny R 背景，那么 Core Shiny 的结构将非常熟悉，便于开始使用。

+   Shiny Core 的学习曲线较陡峭，因此 Shiny Express 可以作为一个好的入门框架。

我希望这篇文章已经向您清晰地解释了 Shiny Core 和 Shiny Express 之间的区别，以及如何开始使用它们中的任何一个。请密切关注 Posit 从 Python 工具中不断发展的生态系统。

> 如果您想深入了解从基础到样式的构建使用 Core Shiny 的应用程序，请查看我关于该主题的[上一篇文章](https://medium.com/towards-data-science/learn-shiny-for-python-with-a-puppy-traits-dashboard-cc65f05e88c4)，我在其中创建了一个“谁是最佳狗狗”的网页应用程序。

* * *

如果您愿意，可以在[LinkedIn](https://www.linkedin.com/in/deepshamenghani/)上找到我。

* * *

本文中的所有图片均为作者所有，除非另有说明。
