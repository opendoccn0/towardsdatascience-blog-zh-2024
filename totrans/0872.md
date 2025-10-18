# Pandas：我为一个主要开源项目做出贡献的经历

> 原文：[`towardsdatascience.com/pandas-my-experience-contributing-to-a-major-open-source-project-f5ab6d8c3bc0`](https://towardsdatascience.com/pandas-my-experience-contributing-to-a-major-open-source-project-f5ab6d8c3bc0)

### 开源

![由 Markus Winkler 在 Pexels 提供的照片](img/27f0414fc7d0c0012b742c1bac80f223.png)

照片由 [Markus Winkler](https://www.pexels.com/photo/smartphone-industry-writing-technology-12220470/) 在 [Pexels](https://www.pexels.com) 提供

**开源项目通常依赖于众多人的贡献来保持其无错误、安全、更新以及持续向前发展。**

**这些人是谁？嗯，“他们”可能就是你和我！除了需要一点时间和精力之外，没有什么能阻止我们做出贡献。那么，这值得我们的时间吗？如果我们决定尝试，具体涉及什么内容？**

**我决定通过向一个知名且广泛使用的开源库——*[Pandas](https://pandas.pydata.org/)*——贡献来经历这个过程。**

**希望我经历的过程能让你了解其中涉及的内容，并可能突出一种你可能也能贡献的方式。或者，至少，它将提供一个关于幕后发生什么的良好概念！**

* * *

## 引言

在我之前的一篇文章中，我提到了一个在使用 pandas 库生成 [箱线图](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.boxplot.html)时发现的错误。

我最初查找了这个错误，看看是否有人遇到了同样的问题。我发现了一个 stackoverflow 帖子，看起来是关于我遇到的问题：

> [**在 mplstyle 或 matplotlibrc 中设置箱线图参数**](https://stackoverflow.com/questions/51871585/set-boxplot-parameters-in-mplstyle-or-matplotlibrc)

那篇帖子已经有 6 年历史了，据我所知，在 pandas 的 [GitHub 问题跟踪器](https://github.com/pandas-dev/pandas/issues)上没有开放的错误报告。

> …所以我心想。为什么不尝试自己解决这个问题呢？

我一直知道开源项目是存在的，并且根据定义，人们**必须**为它们做出贡献。那么，我为什么不能尝试贡献呢？我一直在使用免费的库，为什么不回馈一些东西呢？

我也认为这将是一个有趣的过程，并给我一个机会看到像 pandas 这么大的开源项目是如何在内部运作的。

+   贡献的门槛有多高？

+   我能弄懂吗？

+   在有这么多不同贡献者的情况下，代码是像意大利面一样混乱，还是真的非常整洁？

+   他们是如何处理这么多贡献者的？

+   与维护者的互动如何？

+   …而且，我会把它搞乱吗！

好吧，事情发生了，让我们看看实际情况如何。

## “开源项目”究竟是什么？

就以防万一你需要入门指南…

如果一个项目是“开源”的，那么它本质上意味着项目中所使用的所有代码都是公开可访问的/可查看的。我会将这描述为“开源”的最基本描述。

> 项目中使用的所有代码都是公开可访问的

然而，有时开源项目附带的许可证允许代码免费用于任何目的（即商业用途、复制、调整、共享等）。例如，pandas 使用 [BSD 3-Clause License](https://github.com/pandas-dev/pandas/blob/main/LICENSE)，这是一个非常宽松的许可证。

这种许可性为合作打开了大门，开源项目通常托管在像 [GitHub](https://github.com/) 这样的门户上，这些门户旨在帮助协作、项目版本控制和跟踪。

## 提交错误报告

![由 Mohamed Hassan 在 Pixabay 上提供的图片](img/3d0e840a60d13f13bc776542d8cfd368.png)

图片由 [Mohamed Hassan](https://pixabay.com/users/mohamed_hassan-5229782/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=6641731) 在 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=6641731) 提供

我们为什么要谈论错误报告？我本来是打算修复东西，做贡献的吗？对吧？不仅仅是报告一个错误让别人来处理。

嗯，实际上并没有那么简单，正如我即将提到的，但值得注意的是，首先应该检查该错误是否已经被报告。

使用 pandas，你可以使用他们的 GitHub 仓库来搜索公开的“问题”：

> [**问题 · pandas-dev/pandas**](https://github.com/pandas-dev/pandas/issues)

我正是这样做的……但我没有在问题跟踪器中找到代表这个确切问题的任何内容。

### 错误报告还是修复？

由于没有报告，我是先提交一个解释问题的错误报告，还是尝试立即创建一个修复（通常称为“pull request”，稍后会更详细地介绍）？

最合理的行动方案是首先提交一个错误报告。这样做有优势，因为它为与项目的官方维护者（通常是知识渊博的人）审查问题提供了机会。像所有良好的合作一样，这可能会对适当的“修复”可能是什么样子有一些新的见解。

它也使得问题对整个社区永久可见。正如我所说，我打算修复的特定错误已经存在近六年了，这可能部分是因为它最初没有被报告给项目。

### 在提交报告之前…

由于这是我第一次为这样一个重要的公开项目做出贡献，我认为先看看我是否能够理解如何修复错误可能是个明智的选择，即使我最初只是打算提交一个错误报告。

所以我就这么做了。我审查了相关的代码（关于如何进行这一过程的更多细节稍后说明），并为问题找到了一个合适的修复方案。

然而，理解修复方案可能如何工作却给事情带来了麻烦，同时也突显了大型协作项目中的一个重要问题。

非常重要的是用户体验保持**一致**和**向后兼容**。作为一个库的最终用户，如果你一年前编写的代码突然在今天生成了一个看起来略有不同的图表，而没有警告，那将会非常令人烦恼。

结果表明，为了修复我发现的问题，几乎肯定会改变现状。因此，提交虫子报告并与维护者讨论是唯一的选择。

因此，我提交了虫子报告（如果你对具体问题感兴趣，我在虫子报告中详细说明了问题）：

> [**BUG：箱线图未应用 Matplotlib rcParams 设置的某些绘图元素颜色 · Issue…**](https://github.com/pandas-dev/pandas/issues/57709)

### 我等待着…

超过一个月半之后，还没有对虫子报告做出回应。

我在这里要明确指出。我并不是在抱怨没有人回应虫子报告。在协作开发中，优先级的选择是不可避免的，而那种问题可能现在不是优先考虑的。资源不是无限的（这是一个更多人参与的很好的论据！）

> 资源不是无限的（这是一个更多人参与的很好的论据！）。

由于虫子的性质（即没有一条清晰的简单修复路径），它可能需要更多的思考，或者需要某个目前无法参与项目的专家的技能。

为了进一步强调这一点，我在另一个虫子报告中找到了类似的讨论，其中提出的修复方案（某种程度上）被拒绝，因为现状将会改变：

> [**Hexbin 图忽略 matplotlib 默认颜色映射 · Issue #31871 · pandas-dev/pandas**](https://github.com/pandas-dev/pandas/issues/31871)

不论如何，我想要深入其中，所以我开始寻找一个可以修复的现有虫子。

## 寻找另一个可以工作的虫子

![2014 年发现的虫子截图 - 作者图片](img/9f0bf66bbbdb3a9f6a791a24355c97cf.png)

2014 年发现的虫子截图 – 作者图片

根据 pandas 问题跟踪器[`github.com/pandas-dev/pandas/issues`](https://github.com/pandas-dev/pandas/issues)，目前有“3.6k”个开放问题。选择很多。

我开始搜索那些虫子。我决定查看被标记为“可视化”的虫子，因为我根据之前调查的虫子已经对代码库的这个特定区域有了一定的了解。我还按日期排序，寻找那些存在已久的难题，因为这样我在熟悉和学习的过程中不太可能打扰到别人。

我最终决定着手一个已经有人提出拉取请求（即修复）的 bug，这个修复确实解决了问题，但从未被合并到主代码库中。

拉取请求没有被合并的原因是维护者要求进行一些更新，但这些更新从未提供。因此，这个过程从未完成。从技术角度来说，拉取请求已经“过时”。

这基本上意味着我已经有了问题的答案！尽管如此，这难道不是一种作弊，或者至少错过了挑战的要点吗？

实际上，这种情况非常适合第一次尝试。尽管我得到了解决方案，但我仍然必须遵循正确的系统和检查流程，以确保修复能够被纳入主代码库。这本身就是一个学习过程。

> 尽管我得到了解决方案，但我仍然必须遵循正确的系统和检查流程，以确保修复能够被纳入主代码库。

这通常意味着，作为第一步，建议为文档做出贡献，而不是直接修改代码库。

通过更新文档，你仍然需要经历相同的新和不熟悉的过程，但你不需要同时解决编码问题所带来的额外复杂性。

所以我有一个需要修复的 bug，接下来该做什么？

## 尝试我的第一个拉取请求

![Masaaki Komori 在 Unsplash 上的照片](img/498a823f3eb38e39fd4f92c57ee90835.png)

照片由 [Masaaki Komori](https://unsplash.com/@gaspanik?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/black-metal-gate-with-closed-signage-iaSzwYccV28?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 上提供

本节将概述我必须经历的流程，以便能够成功提交我的第一个“拉取请求”（或修复）到项目中。

这并不是要提供一个逐步指南，它只是旨在给你一个关于涉及流程的良好概述，以便使细节更加清晰。

### 什么是“拉取请求”？

“拉取请求”通常是向使用 git 版本控制系统的项目“提供”代码的方式。这是一个请求维护者将你的代码（在这种情况下是修复）拉入项目的主代码库。

***注意：**你需要对 [git](https://git-scm.com/) 有一定的了解，特别是与 [GitHub](https://github.com/) 一起工作，以便首先能够做出贡献。所以如果你不熟悉这些，我建议首先掌握使用 git 的基础知识。pandas 文档中有大量关于你需要使用的命令的具体指导，但了解 git 的工作原理仍然会有所帮助。*

### 设置

Pandas 为所有贡献者提供了一个非常全面且布局合理的指南，它确实是一个非常好的参考。它非常详细，并且会逐字逐句地引导你完成整个过程。正如你可以从下面的目录中看出的：

![pandas 贡献指南目录截图 - 作者提供](img/08be97a50f8251f4e6aa9245040bb849.png)

pandas 贡献指南目录截图 – 作者提供

如果你有些空闲时间，我强烈建议你阅读：

> [**为 pandas 贡献 – pandas 2.2.2 文档**](https://pandas.pydata.org/pandas-docs/stable/development/contributing.html)

总结来说，在深入修复错误（或甚至为文档做出贡献）之前，基本上需要设置一些事情：

1.  将 [pandas 开发分支](https://github.com/pandas-dev/pandas) 分叉到你的 GitHub 账户

1.  将你的分叉本地克隆到你的电脑上

1.  设置工作环境。这一步在他们的文档中有[详细说明](https://pandas.pydata.org/pandas-docs/stable/development/contributing_environment.html)。Pandas 推荐使用 [mamba](https://mamba.readthedocs.io/en/latest/index.html) 来创建你的工作环境，尽管支持许多不同的配置

1.  构建并安装从 GitHub 克隆的 pandas 开发版本 – 这基本上是一行代码就能完成

1.  创建一个新的 git "分支" 来处理你的问题

设置完成。现在是时候深入工作了。

### 找到错误的源头

最大的挑战是熟悉代码库，以及事物是如何布局的。尽管这也带来了一些优势，因为它迫使你理解事物是如何工作的，以及它们是如何相互配合的。

通过深入研究代码库，你会接触到解决编码问题的真实世界技术和方法。其中一些你可能以前从未见过。总的来说，我发现这是一个很好的学习经历。

> 错误现在已经迁移到了一个完全不同的文件，因此仍然需要一些调查。

在这个特定的情况下，正如我之前提到的，修复已经在原始的 pull request 中提供，并且已经过时。然而，因为我发现了一个在错误跟踪器中徘徊多年的错误，代码库在此期间已经发生了很大的变化。与修复相关的代码，以及因此的错误，现在已经迁移到了一个完全不同的文件，所以仍然需要一些调查。

### 修复错误

我应用了新的代码：

```py
# GH 7023 allow setting plot style when using errorbars
if style is not None:
    kwds["fmt"] = style
```

嗯，就是这样！这仅仅表明，努力并不一定是实际的调整，更多的是找到问题源头的大侦探工作。

然后，我检查了它是否具有预期的效果，通过检查它是否会移除错误。本质上，检查错误报告中提供的代码不再导致错误。

它完美地工作了！

### 编写和运行测试

原始 pull request 变得陈旧的主要原因是因为修复方案的作者没有提供任何测试。

> 在这个级别的协作项目中稳健的测试是**必不可少的**。

在这个级别的协作项目中，稳健的测试是**必不可少的**。这在 pandas 代码库中已经存在的广泛测试中表现得非常明显。

因此，第一个挑战是确保修复所做的更改不会破坏现有的测试。为此，pandas 项目使用[pytest](https://docs.pytest.org/en/8.0.x/contents.html)，实际上非常直接。运行 pytest 针对相关测试文件，并检查输出没有“失败”。例如：

```py
pytest pandas/tests/plotting/test_boxplot_method.py
```

![测试运行成功的示例 - 图片由作者提供](img/f3917d73fdc7f14b07cf4634301520bf.png)

测试运行成功的示例 – 图片由作者提供

如果一切顺利，那么通常你需要至少编写一个测试来确保刚刚修复的 bug 不会再次出现（即你不会遇到任何[回归](https://en.wikipedia.org/wiki/Software_regression)）

对于这个修复，我编写了以下测试：

```py
def test_errorbar_plot_line_style(self):
        def _check_line_style(ax, expected):
            for line_num, line_data in enumerate(ax.get_lines()):
                received = [
                    line_data.get_linestyle(),
                    line_data.get_color(),
                    line_data.get_marker(),
                    line_data.get_markeredgecolor(),
                    line_data.get_markerfacecolor(),
                ]
                assert received == expected[line_num]

        # GH 7023
        data1 = np.array([9, 3, 5, 1, 7])
        data2 = np.array([1, 2, 2, 8, 4])
        err1 = data1 * 0.1
        err2 = data2 * 0.1
        df = DataFrame({"data1": data1, "data2": data2})
        err_x = DataFrame({"data1": err1, "data2": err2})
        err_y = DataFrame({"data1": err2, "data2": err1})
        expected = [[":", "r", "o", "r", "r"], ["--", "g", "v", "g", "g"]]

        # check for single line
        ax = df["data1"].plot(xerr=err_x["data1"], yerr=err_y["data1"], style="or:")
        num_lines = len(ax.get_lines())
        _check_has_errorbars(ax, xerr=num_lines, yerr=num_lines)
        _check_line_style(ax, expected)

        # check for two lines on a single plot
        ax = df.plot(xerr=err_x, yerr=err_y, style=["or:", "vg--"], subplots=False)
        num_lines = len(ax.get_lines())
        _check_has_errorbars(ax, xerr=num_lines, yerr=num_lines)
        _check_line_style(ax, expected)

        # check for two lines, each on separate subplots
        axes = df.plot(xerr=err_x, yerr=err_y, style=["or:", "vg--"], subplots=True)
        for ax_num, ax in enumerate(axes):
            num_lines = len(ax.get_lines())
            _check_has_errorbars(ax, xerr=num_lines, yerr=num_lines)
            _check_line_style(ax, [expected[ax_num]])
```

代码量比实际的修复方案要多得多！然而，如果你不熟悉测试，做这件事确实能给你一个好的入门介绍，因为你可以在现有的代码库中访问到很多示例。

你可能还会注意到，方法`_check_has_errorbars`的代码没有出现在我的测试代码中。这是因为它是在测试仓库中的一个现有方法。

这种情况相当常见（甚至在主代码库的测试部分之外），可以提供很好的示例，说明如何编写好的方法/函数。这也减少了编写代码所需的工作量。

***注意：**在理论上，正确的做法是先编写测试，然后编写新的代码以使新测试通过。***

### 持续集成（CI）

现在我有一个满足所有测试的修复方案，甚至包括我写的那个新测试。是时候发起一个 pull request 了，对吧？

嗯，并不完全是这样。由于 pandas 项目的规模很大，贡献者众多，pandas 项目已经将持续集成（CI）纳入了他们的工作流程。

那么 CI 究竟是什么呢：

> 在[软件工程](https://en.wikipedia.org/wiki/Software_engineering)中，**持续集成**（**CI**）是将所有开发者的工作副本每天多次合并到共享的[主线](https://en.wikipedia.org/wiki/Trunk_(software))的实践。[1](https://en.wikipedia.org/wiki/Continuous_integration#cite_note-martinfowler-1)如今，它通常以触发带有测试的自动构建的方式实现。
> 
> –[wikipedia.org](https://en.wikipedia.org/wiki/Continuous_integration)

最后这部分在这里尤其相关：

> …自动构建和测试

当最终发送 pull request 时，它将自动进行检查。如果检查失败，则会被标记为失败，并自动阻止合并到主仓库。因此，最后需要做的事情是在发出 pull request 之前在本地运行这些检查以确保没有问题。

pandas 项目用简单的单行语句解决了这个问题：

```py
pre-commit run --hook-stage manual --all-files
```

再次，简单又容易。它甚至还会为你[lint](https://en.wikipedia.org/wiki/Lint_(software))代码。

***旁注：**_ pandas 项目是少数几个开始使用 [ruff linter](https://docs.astral.sh/ruff/) 的主要开源项目之一，这是一个用 [Rust](https://www.rust-lang.org/) 编写的，因此速度非常快！*

### 提交请求

![我的第一次向 Pandas 项目提交的“Pull Request”截图 - 作者图片](img/77e88e97472d524574728a3631e71fcc.png)

我的第一次向 Pandas 项目提交的“Pull Request”截图 - 作者图片

将你的本地分支推送到你的 GitHub 克隆版 pandas，然后点击在推送后自动出现在你的 GitHub 账户上的按钮。

填写一些关于 pull request 的详细信息，其中提供了模板和指导（见上图参考），然后完成。

最后，提交了！最终，仍然在那里无人问津，直到今天。

生活就是这样……所以我再次尝试了！

## 找到第二个需要修复的错误

与之前错误的相同标准。我发现以下内容：

![我找到的第二个需要修复的错误的截图 - 作者图片](img/8256ef3424de106d1bdf79782c574f26.png)

我找到的第二个需要修复的错误的截图 - 作者图片

揭秘！你可能注意到上图中的错误被标记为“已关闭”。这实际上意味着这次我收到了维护者的回复，并且 pull request 被合并了。

因此，现在让我们从第一次尝试的地方继续，看看剩余的过程是什么样的。

### pull request

![我的第二次向 Pandas 项目提交的“Pull Request”截图 - 作者图片](img/36d7f83f10c9b2b09283f189049bce44.png)

我的第二次向 Pandas 项目提交的“Pull Request”截图 - 作者图片

> [**BUG：修复使用带有多个分组的 `DataFrame` 的 `boxplot` 时的错误**](https://github.com/pandas-dev/pandas/pull/57985)

### 修复和测试

作为参考，最终通过的修复和测试看起来如下：

![被接受的代码中的修复（红色=删除，绿色=添加）- 作者图片](img/c8135dd22a7e5379327d6bc8e0fa2b64.png)

被接受的代码中的修复（红色=删除，绿色=添加）- 作者图片

测试：

```py
@pytest.mark.parametrize("group", ["X", ["X", "Y"]])
def test_boxplot_multi_groupby_groups(self, group):
    # GH 14701
    rows = 20
    df = DataFrame(
        np.random.default_rng(12).normal(size=(rows, 2)), columns=["Col1", "Col2"]
    )
    df["X"] = Series(np.repeat(["A", "B"], int(rows / 2)))
    df["Y"] = Series(np.tile(["C", "D"], int(rows / 2)))
    grouped = df.groupby(group)
    _check_plot_works(df.boxplot, by=group, default_axes=True)
    _check_plot_works(df.plot.box, by=group, default_axes=True)
    _check_plot_works(grouped.boxplot, default_axes=True)
```

_**注意：**_ 测试中提到的 `_check_plot_works` 方法是 pandas 测试仓库中的一个现有方法。始终记得在测试套件和主代码库中检查是否有任何可能有用的现有方法。不要重复已经完成的工作！_

## 与维护者的互动

提交 pull request 后，它需要由维护者进行审查。正如你可能已经注意到的，没有固定的响应时间表，所以请耐心等待！

开源项目另一个很好的特点是，甚至讨论都是公开的，所以如果你想了解我和维护者之间**确切**讨论了什么，你可以在这里自己阅读：

> [**BUG：修复在使用带有多个分组的预分组 `DataFrame` 时的 `boxplot` 错误**](https://github.com/pandas-dev/pandas/pull/57985)

没有私密消息，也没有离线讨论。所有讨论的内容都清晰可见。

### 预计会有变化

不要期望第一次（或真正地）就能完美解决问题，当维护者要求你更改某些内容时，也不要感到受冒犯。你的修复可能确实完美无缺，但可能不是最优的。或者，你可能没有维护者所拥有的关于项目的所有背景信息。

> …当维护者要求你更改某些内容时，不要感到受冒犯。

这正是发生在我身上的事情。如果你查看我最初提交的 pull request，你可以看到原始修复最终被完全更改了。原始修复看起来是这样的：

![初始 pull request 修复 - 作者图片](img/fa4a47106fec828c4955ee5b1a006b21.png)

初始 pull request 修复 – 作者图片

这是一个非常简单的修复，而且它成功了。本质上，"关键"需要是一个字符串，而在原始代码中它有时并不是字符串。`pprint_thing()` 是一个现有的 pandas 代码库方法，它将对象转换为字符串。

维护者有一个建议：

![修复建议 - 作者图片](img/b74814c3be21b4d7ba7c1377e1521186.png)

修复建议 – 作者图片

请记住，他提到的 `ret = pd.Series(dtype=object)` 这一行已经在代码库中存在，不是我写的。无论如何，他提出了一个更优的修复方案。

这是一个真正体现协作如何工作的绝佳例子：

+   我找到了并修复了这个问题（尽管不是最优的）

+   另一双更有经验的眼睛（维护者）设法提供了一种优化

+   我将建议以更新 pull request 的形式应用，这样维护者就可以专注于其他事情

如果没有我的初始努力，这个错误可能已经在错误跟踪器中存在很长时间了。它已经存在自 2016 年（8 年！）以来。然而，如果没有维护者的反馈，代码库在长期内可能会质量较低。**项目从这种结合和协作中受益。**

…最终，这个修复被合并到了 pandas 的主仓库中：

![修复最终被合并到主分支 - 作者图片](img/8a2ab93e15a9b552f3cda751f8a5db49.png)

修复最终被合并到主分支 – 作者图片

### 整理

现在所有内容都已合并，我正在工作的分支可以被删除：

![删除用于修复错误的分支 - 作者图片](img/d39f15700ef7e19a5da9e75efb911b73.png)

删除用于修复错误的分支 – 作者图片

…就这样！

## 为什么你也可能想做出贡献

![由 Clark Tibbs 在 Unsplash 上拍摄的照片](img/1f5b3ffc576c4f2ffa70c5ea794a6397.png)

由 [Clark Tibbs](https://unsplash.com/@clarktibbs?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/do-something-great-neon-sign-oqStl2L5oxI?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 拍摄的照片

经过这个过程，我强烈推荐尝试为开源项目做出贡献。不一定是 pandas，但我可以证明有广泛的文档来指导你，所以这可能是一个好的开始。

> 我强烈推荐尝试为开源项目做出贡献。

如果你没有接触过像 pandas 项目那样的大型真实世界代码库，这种经验尤其宝贵。

从我的角度来看，这绝对是一个大开眼界，也是一个极好的学习经历：

+   代码的结构以及文件树的布局

+   存在的广泛测试集可以保护代码库免受回归和错误的影响

+   自动测试和持续集成以简化工作流程

+   使用 pip/meson 进行开发中的性能提升，允许使用多核自动重建代码库

+   使用 git（和 GitHub）进行协作，并集成新代码

+   与其他项目贡献者进行协作和讨论

…是的，在某些情况下，代码看起来并不理想，有些零散。我认为在涉及这么多人时，这种轻微的碎片化是不可避免的。然而，我相信现有的系统在将这种碎片化降到最低方面做得很好。这绝对不是一件容易的事情。

还要记住，没有紧迫感，实际上有成千上万的错误可以贡献，每天都有新的错误出现。此外，正如你从我的贡献中可以看到，如果你选择正确的问题开始，代码更改可以非常小。或者，也可以为文档做出贡献，这比你想象的要重要得多。

## 结论

总体来说，这是一个极好的经历，让我对我和许多其他人经常使用的库的工作原理有了深刻的了解。

你真的可以对像 pandas 这样的大型项目的发展产生重大影响，这只需要一点耐心来熟悉情况，并捐赠一点你的时间。

> 你真的可以对像 pandas 这样的大型项目的发展产生重大影响。

你也可能从中受益，无论是提高编码技巧，还是改进你的项目测试和自动化系统。甚至你的 git 知识也可能得到提高，随着开源项目和一般协作的持续增长，这将是一项非常棒的技能。

我个人坚信，我会在未来找时间再次做出贡献。也许这次我会用更优化的代码！

* * *

…最后，我要快速感谢[Richard Shadrach](https://github.com/rhshadrach)对他的建议以及对我为 pandas 项目提交的第一个 pull request 的耐心。
