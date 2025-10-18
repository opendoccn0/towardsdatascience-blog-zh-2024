# 如何构建和组织 Streamlit 应用程序

> 原文：[`towardsdatascience.com/how-to-structure-and-organise-a-streamlit-app-e66b65ece369`](https://towardsdatascience.com/how-to-structure-and-organise-a-streamlit-app-e66b65ece369)

![由作者生成的图像。它代表从左边的混乱到右边的有序。](img/42a5df9e0ea61328997ac8e26a3d2343.png)

由作者生成的图像。它代表从左边的混乱到右边的有序。

如果你正在使用一个超出几个简单脚本和数据文件的 Python 项目，你会知道随着项目的发展可能会产生哪些头疼的问题。这可能导致一个杂乱的文件夹，其中包含输入文件、中间文件与多个 Python 文件和/或笔记本文件混合在一起，甚至还有项目文档。这可能会让你在寻找所需的数据或函数时感到困难。

你可能想跟随以下视频进行学习。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FMdjMC0PLJ2s%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DMdjMC0PLJ2s&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FMdjMC0PLJ2s%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FMdjMC0PLJ2s%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DMdjMC0PLJ2s&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FMdjMC0PLJ2s%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

现在有大量文章详细介绍了如何构建 Python 项目，这些文章非常详细。然而，当涉及到 **[Streamlit](https://streamlit.io/)**（我非常喜欢的快速开发基于 Web 的应用程序的 Python 工具之一）时，我很难找到关于如何最佳地构建 Streamlit 应用的信息。

因此，我编写了这篇文章，提出了一种可能的构建 Streamlit 应用的结构方式，以防止它变成一团糟的文件杂乱。

这里提出的 **[Streamlit](https://streamlit.io/)** 应用程序文件夹结构和 **[Streamlit cookiecutter](https://github.com/andymcdgeo/cookiecutter-streamlit)** 模板并不是构建应用程序的唯一方式。还有许多其他因素需要考虑，例如你正在构建的应用程序类型以及该应用程序是为谁而设计的。我鼓励你根据自己的应用程序使用本文中的建议，并根据你的需求进行调整。

## 创建 Streamlit 应用的起点

当我开始使用 **[Streamlit](https://streamlit.io/)** – 尤其是当我并不完全清楚自己想要达到什么目标或者我在进行实验时 – 我通常会从一个简单的目录和一个单独的 `app.py` 文件开始。

```py
streamlit_app 
└── app.py
```

这很好，因为我们可以将所有代码放入 `app.py` 中，然后通过在浏览器中运行命令 `streamlit run app.py` 来启动应用程序。

这个简单的文件夹和单个文件可能会突然扩展到多个文件，因为数据是从相关来源收集或从主 `app.py` 文件生成的。

```py
streamlit_app
├── app.py
├── data1.csv
├── random_data_file.csv
└── output.csv
```

然而，总会有这样一个时刻，`app.py` 中的代码开始变得难以驾驭、杂乱无章，应用程序文件夹中充满了具有不同名称的多个数据文件。

## 创建 Streamlit 项目文件夹结构

### 分离输入和输出数据位置

一旦应用程序达到不再是一次性实验的程度，我就会开始添加一些结构。这不仅有助于保持整洁的工作空间，而且还有助于我在以后找到文件时的精神状态！

在主应用程序目录中，我通常首先创建输入数据和输出数据的子目录。这些将用于存储应用程序运行所需的任何文件，以及任何分析产生的任何文件。

```py
streamlit_app/ 
├── data/ 
│ ├── data1.csv 
│ └── random_data_file.csv 
├── output/ 
│ └── results.csv 
└── app.py
```

### 向 Streamlit 应用程序添加多个页面

当使用 **[Streamlit](https://streamlit.io/)** 构建基于网络的程序时，很容易连续向 `app.py` 添加部分和功能。

很快，这会导致一个非常庞大且难以导航的 Python 文件。

解决这一问题的另一种方法是将信息拆分为多个页面。这不仅可以改善应用程序的外观和感觉，还可以提高用户体验。

```py
streamlit_app/
├── data/
│ ├── data1.csv
│ └── random_data_file.csv
├── output/
│ └── output.csv
├── pages/
│ ├── Page_1.py
│ └── Page_2.py
└── app.py
```

Streamlit 有一种处理多个页面的好方法，那就是创建一个名为 pages 的子文件夹，并将 `.py` 文件放在那里。我之前在以下文章中介绍了这一点。

> [**创建真正的多页面 Streamlit 应用程序 – 新方法（2022）**](https://towardsdatascience.com/creating-true-multi-page-streamlit-apps-the-new-way-2022-b859b3ea2a15)

### 创建可重用组件

一旦创建了多个页面，可能会有一些可重用的代码段，你希望在多个页面中使用。处理这一问题的方法之一是创建**[组件](https://streamlit.io/components)**。这些可以包括特殊的图表、小部件，甚至包含关键应用程序设置的侧边栏，这些都可以轻松地从应用程序的多个位置调用。

```py
streamlit_app/
├── data/
│ ├── data1.csv
│ └── random_data_file.csv
├── output/
│ └── output.csv
├── pages/
│ ├── Page_1.py
│ └── Page_2.py
├── src/
│ └── components/
│   ├── sidebar.py
│   └── special_graph_widget.py
└── app.py
```

### 将功能代码从 UI 代码中分离

最后，为了减少 `app.py` 的大小，可以将关键功能（可能包括方程、数据加载或图表生成）提取到源（`src`）子文件夹中。这允许 `app.py` 和任何页面只包含用于生成关键 UI 功能和显示的代码。

```py
streamlit_app/
├── data/
│ ├── data1.csv
│ └── random_data_file.csv
├── output/
│ └── output.csv
├── pages/
│ ├── Page_1.py
│ └── Page_2.py
├── src/
│ ├── components/
│ │ ├── sidebar.py
│ │ └── special_graph_widget.py
│ └── calculations/
│   ├── simple_maths.py
│   └── trig_functions.py
└── app.py
```

### 添加测试

在开发代码或应用程序时，你需要确保它按预期工作，尤其是如果你修改了函数。

确保你对函数或它所依赖的其他函数所做的任何更改的一种方法是在该代码周围编写测试。

有几个 Python 测试框架，如**[PyTest](https://docs.pytest.org/)**和**[unittest](https://docs.python.org/3/library/unittest.html)**，它们易于使用，甚至可以作为持续集成工作流程的一部分进行自动化。

```py
streamlit_app/
├── data/
│ ├── data1.csv
│ └── random_data_file.csv
├── output/
│ └── output.csv
├── pages/
│ ├── Page_1.py
│ └── Page_2.py
├── src/
│ ├── components/
│ │ ├── sidebar.py
│ │ └── special_graph_widget.py
│ └── calculations/
│ ├── simple_maths.py
│ └── trig_functions.py
├── tests/
│ └── calculations/
│   ├── test_simple_maths.py
│   └── test_trig_functions
└── app.py
```

### 额外文件夹：图片、资产和 CSS

随着你的 Streamlit 项目进展，可能需要在你的页面上包含公司标志和其他相关图片。这些可以轻松地分离到一个名为“assets”的子文件夹中，并进一步细分为它们是`images`还是自定义的`css`。

```py
streamlit_app/
├── assets/
│ ├── css/
│ │ └── custom_style.css
│ └── images/
│   ├── logo.png
│   └── header.png
├── data/
│ ├── data1.csv
│ └── random_data_file.csv
├── output/
│ └── output.csv
├── pages/
│ ├── Page_1.py
│ └── Page_2.py
├── src/
│ ├── components/
│ │ ├── sidebar.py
│ │ └── special_graph_widget.py
│ └── calculations/
│ ├── simple_maths.py
│ └── trig_functions.py
├── tests/
│ ├── test_simple_maths.py
│ └── test_trig_functions
└── app.py
```

## Cookiecutter

每次你想创建一个新的 Streamlit 应用时，手动创建上述结构可能会很繁琐和耗时——这意味着你更有可能最终得到一个混乱的文件夹。

为了使创建 Streamlit 应用的过程更简单，我们可以使用一个名为**[cookiecutter](https://cookiecutter.readthedocs.io/en/stable/)**的库。这个库允许你轻松地根据模板创建项目——其中有许多可用的模板，从**[Django 应用](https://github.com/cookiecutter/cookiecutter-django)**到**[标准 Python 库](https://github.com/audreyfeldroy/cookiecutter-pypackage)**。

通过使用**c[ookiecutter](https://cookiecutter.readthedocs.io/en/stable/)**，你可以重新创建一个包含上述所有目录和文件的模板，包括：`data/`、`output/`、`pages/`、`src/`，甚至`tests/`。这可以根据你的需求或项目的需求进一步修改。

一旦设置好模板，并且你准备好开始一个新的 Streamlit 项目，在终端中调用一个命令就是一个简单的流程：

```py
cookiecutter location/of/the/template
```

这将为你的新 Streamlit 应用填充所有必要的文件夹和文件。

## Streamlit Cookiecutter 模板

在学习**[cookiecutter](https://cookiecutter.readthedocs.io/en/stable/)**的过程中，我想创建自己的模板，它能够重现上述结构。你可以通过以下链接访问它，并且我非常欢迎人们为此做出贡献和扩展。

> [**GitHub – andymcdgeo/cookiecutter-streamlit**](https://github.com/andymcdgeo/cookiecutter-streamlit)

要使用模板，首先确保你已经安装了 streamlit 和 cookie-cutter。

然后你打开终端或命令提示符，并输入以下内容：

```py
cookiecutter https://github.com/andymcdgeo/cookiecutter-streamlit.git
```

这将随后提出一系列问题，这些问题将帮助确定将生成哪些文件夹和文件。

![Cookiecutter streamlit 问题。图片由作者提供。](img/4eb01f2f3e5b82dfe058a63a6671cdfb.png)

Cookiecutter streamlit 问题。图片由作者提供。

请注意，这仍然是一个正在进行中的项目，我欢迎任何反馈以帮助改进模板。

## 通过 MacOS 终端创建 Streamlit 应用文件夹结构

如果你正在使用 Mac，可以直接在终端中使用以下行进行操作。这将创建一系列目录和子目录，它们与上面的文件夹和文件结构非常相似。

这些可以存储在你的笔记应用中，并在需要时粘贴到终端窗口。

这也可以转换成一个 bash 脚本，以帮助进一步自动化这个过程。

```py
mkdir -p streamlit_app/{data,output,pages,src/{components,calculations},tests/calculations}
touch streamlit_app/data/data1.csv streamlit_app/data/random_data_file.csv
touch streamlit_app/output/output.csv
touch streamlit_app/pages/Page_1.py streamlit_app/pages/Page_2.py
touch streamlit_app/src/components/sidebar.py streamlit_app/src/components/special_graph_widget.py
touch streamlit_app/src/calculations/simple_maths.py streamlit_app/src/calculations/trig_functions.py
touch streamlit_app/tests/calculations/test_simple_maths.py streamlit_app/tests/calculations/test_trig_functions.py
touch streamlit_app/app.py
```

## 摘要

确保你的 Streamlit 应用组织良好，这可以在开发应用时帮助你保持理智，或者提供一个很好的起点，节省你从头创建新文件夹结构的时间。使用 cookiecutter 模板，例如**[Streamlit Cookiecutter 模板](https://github.com/andymcdgeo/cookiecutter-streamlit)**，可以帮助自动化这个过程，并在创建应用时让你有一个更好的开始。

如果你喜欢 cookiecutter 模板或对改进有建议，请随时在**[GitHub 仓库](https://github.com/andymcdgeo/cookiecutter-streamlit)**上留下评论或新的案例。

* * *

*感谢阅读。在你离开之前，你绝对应该订阅我的内容，并将我的文章放入你的收件箱。**[你可以在这里做到！](https://andymcdonaldgeo.medium.com/subscribe)** 此外，如果你喜欢这个内容并想表达你的感激之情，请考虑给它一些点赞.*
