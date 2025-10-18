# 为 Python 项目提出的理想包原型

> 原文：[`towardsdatascience.com/a-proposed-perfect-package-prototype-for-python-projects-cf7c2e89c611`](https://towardsdatascience.com/a-proposed-perfect-package-prototype-for-python-projects-cf7c2e89c611)

![由 Luke Heibert 在 Unsplash 提供的图片](img/25bac020dfea42ee7968557b303781f1.png)

图片由[Luke Heibert](https://unsplash.com/@lukeheibert?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/a-lot-of-brown-boxes-that-are-open-gthSas4oYC0?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)提供

## 简介

在布局 Python 包的结构时，有许多选项需要考虑，有许多决策需要做出，但一旦这些设计选择被确定，就很难进行根本性的结构更改。

此外，如果用户已经开始在他们的项目中嵌入命名空间，那么你所做的任何更改都意味着那些用户需要更改他们的源代码。

因此，在最初为你的包做出良好的设计和布局决策至关重要。

### 问题

组织 Python 包有很多选项，因此找到正确的设计或至少一个不会在以后引起问题的设计可能具有挑战性。

### 机会

如果可以建立一个标准包布局来应对所有挑战，并在一个骨架项目中原型化，那么创建未来的包将变得快速简单，只需复制粘贴即可。

### 前进之路

可以建立理想包原型所需的要求，然后创建一个标准项目结构，以满足所有这些需求。

## 背景

我在过去几年里编写了许多 Python 包，并且每次都尝试修改项目结构，以期找到我理想的结构，但每个都或多或少存在不完美之处。

这导致我写下了一套关于我理想包结构的详细要求，并开始进行研究，以找到实现我所有愿望的方法。

## 要求

1.  要模仿流行、专业包的命名空间约定（例如`from statsmodels.regression.linear_model import RegressionResultsWrapper`）。

1.  将代码和类组织成一套结构良好的文件夹和文件中。

1.  对于暴露给包用户的命名空间，应反映一个良好的命名方案，如`statsmodels.regression.linear_model`，而不是盲目地遵循文件夹和文件名。

1.  子文件夹中的类能够引用和访问文件夹层次结构更高处的其他子文件夹和文件夹中的类。

1.  包含一个顶层文件夹，其中包含可以用于开发和测试包代码的 Jupyter 笔记本。

1.  包含一个顶层文件夹，其中包含组织成子文件夹的单元测试，这些单元测试可以发现包中的所有代码和类。

1.  要包含一个包含自动从所有包文件夹和子文件夹中的类 docstrings 生成的文档的顶级文件夹。

1.  为了避免在 Jupyter Notebooks、单元测试以及任何其他访问该包的项目中硬编码包位置。

## 验证解决方案的有效性

为了证明解决方案，我创建了一个包含 2 个测试类的空项目模板或骨架 -

+   `class BaseLearner()`是一个虚构的类，它被设计为一系列算法类的基类。

+   `class Fisher(BaseLearner)`是一个虚构的类，它将包含一个名为"Fisher"的算法的代码，该算法从`BaseLearner`（位于文件夹结构的完全不同部分）继承。

## 从结尾开始

这里是完成的项目/包结构的预览，它解决了所有要求，并为 2 个测试类提供了大纲（注意，`Fisher`类包含在`fisher_file.py`中，而`BaseLearner`类包含在`base_file.py`中）

![这是完美的包结构吗？图片由作者提供](img/d31f331324b9ce5fb5ad0c1c6ef4f7e0.png)

这是完美的包结构吗？图片由作者提供

## 那么大问题是什么？

这种结构似乎解决了所有要求，但这个结构存在一些需要关注的基本问题……

## 命名规范

给定包布局，导入`BaseLearner`的代码将是

`from common.base_file import BaseLearner`

而期望的导入是

`from ghpackage.common import BaseLearner`

因此，包使用者使用的命名规范将是不直观的，并且不会与像`from statsmodels.regression.linear_model import RegressionResultsWrapper`这样的标准相匹配。

## 相对和绝对引用

在`fisher_file.py`中，代码`from ghtestpackage.common import BaseLearner`将无法正常工作，因为此时引用是相对的。也就是说，`from ghtestpackage.common import BaseLearner`将尝试在`algorithms.ghtestpackage.common`中解析，但无法找到`BaseLearner`。

> 没有办法让导入回到顶级目录，然后再进入`ghtestpackage.common`。

## 这就是大问题

情况变得更糟。为了统一不同的要求，该包试图同时成为 3 种不同的事物：

1.  一个可以外部引用的包。

1.  Jupyter Notebooks 的执行环境。

1.  `pytest`单元测试的执行环境。

问题，或者说几乎不可能，是这 3 种不同的用例以不同的方式执行，并且从不同的相对位置开始执行。

当一个包被导入到 Python 程序中时，该包的起点是其父文件夹。可以通过考虑以下系统路径来看到这一点……
