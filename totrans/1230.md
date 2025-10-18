# 使用 Rust 的速度安装 Python 库，速度提升高达 100 倍

> 原文：[`towardsdatascience.com/use-rusts-speed-to-install-python-libraries-up-to-100-times-faster-f25489434337`](https://towardsdatascience.com/use-rusts-speed-to-install-python-libraries-up-to-100-times-faster-f25489434337)

![Midjourney 生成的图像](img/92fc2c475b0cc7a6d9f59e2f889deee1.png)

Midjourney 生成的图像

对于数据科学家和 Python 程序员来说，`pip` 无需介绍。作为一个包管理器，它要么是我们寻找最佳解决方案的首选方案，要么是我们寻找最佳解决方案的起点。

小贴士警告 🚨：虽然 `pip` 不需要介绍，但我刚刚才知道它实际上代表“Pip Installs Packages”或“Preferred Installer Program”。

`pip` 不是唯一的包管理器。以下，你可以找到市场上最受欢迎的工具：

+   `pip` – Python 的标准包管理器，它也随 Python 预先安装。

+   `conda` – 一个专门为数据科学设计的包和环境管理系统。除了 Python 之外，它还可以安装用其他语言编写的包（例如，R）。

+   `poetry` – 它旨在通过提供诸如高效依赖解析和虚拟环境等特性来简化 Python 依赖管理。

+   `pipenv` – 这个工具将 `pip` 用于包安装与 `virtualenv` 用于创建隔离环境的功能结合起来。

正如这个 [XKCD 漫画](https://xkcd.com/927/) 所展示的，总有空间欢迎新成员加入！

今天，我们将探讨 `uv`，它声称比 `pip` 快 100 多倍。`uv` 作为 Python 包安装器、虚拟环境创建器和解析器。为了实现其惊人的速度，它是用 Rust 编写的。此外，它被设计为 `pip` 和 `pip-tools` 工作流程的即插即用替代品。

这听起来很有希望！在对其进行测试之前，让我们简要地谈谈安装程序和解析器之间的区别：

+   包安装器（例如，`pip`）用于在我们的环境中安装、更新和删除 Python 包。

+   包解析器（例如，`pip-tools`）通过生成精确的列表和解决版本冲突来确保依赖的一致性和可重复性。

在我们深入测试之前，值得提一下，我正在 M1 Mac Mini 上进行测试。关于基准测试的一般免责声明：它们周围存在一定程度的不确定性。为了获得更稳健的性能指标，这些测试需要多次重复。

## 尝试使用 `uv`

现在终于到了见证所有这一切的时刻。考虑到 `uv` 是 `pip` 的即插即用替代品，我们将执行几对命令来评估承诺的速度提升。我们将从创建虚拟环境开始。

在介绍和免责声明之后，我们终于可以安装 `uv`：

```py
curl -LsSf https://astral.sh/uv/install.sh | sh
```

或者我们可以更深入地探讨，用 `pip` 安装 `uv` 🤯：

```py
pip install uv
```

我们通过运行熟悉的命令来创建虚拟环境开始我们的比较：

```py
time python -m venv venv
```

![图片](img/1be631e65d814723d216068ac690e051.png)

然后，我们继续使用`uv`：

```py
time uv venv venv
```

![图片](img/019d01a30215bf6c9f7a34140427d0c2.png)

我们已经可以看到执行时间提高了大约 90 倍！此外，`uv`还输出了关于 Python 版本和如何激活环境的一些有用信息。

然后，我们使用以下命令激活环境：

```py
source venv/bin/activate
```

现在是时候安装一个库了。让我们选择一些我们将用于日常任务的库——`scikit-learn`。对于我们的测试来说，它附带了一些需要安装的依赖项。

我们从`pip`开始：

```py
time pip install scikit-learn --no-cache
```

![图片](img/0bda8f8264e87331e3cbaf93374d2482.png)

请注意，我们使用了`--no-cache`选项来避免在此处使用缓存。

然后，我们使用`uv`的等效命令：

```py
time uv pip install scikit-learn --no-cache
```

![图片](img/f772f2f6d4cd2c0cf6fc5bb0a081b895.png)

我们可以看到`uv`的安装速度大约快了 4 倍。虽然外观确实是个人的喜好问题，但我认为`uv`的输出更容易阅读且更美观。

对于下一个挑战，我们将安装多个需求。为此，我请我的好朋友 ChatGPT 为我创建了一个`requirements.txt`文件，其中包含数据科学中最受欢迎的 10 个 Python 库。这是建议的文件：

```py
numpy==1.26
pandas==2.2.1
scipy==1.12
matplotlib==3.8
seaborn==0.11.2
scikit-learn==1.4.0
tensorflow==2.15.0
torch==2.2.1 
statsmodels==0.14.1
plotly==5.19
```

我必须承认，我在撰写这篇文章的时候，将库的版本升级到了最新的版本。

为了确保缓存是干净的，我们可以使用`pip cache purge`或`uv cache clean`。

让我们安装需求：

```py
time pip install -r requirements.txt --no-cache
```

![图片](img/9134830666ba7734e68021298c75d906.png)

在使用`pip`安装需求之后，我们继续使用`uv`的等效命令：

```py
time uv pip install -r requirements.txt --no-cache
```

![图片](img/7e99e5458a0fa8e4c91ccf3f29a9cd27.png)

`uv`的安装速度比`pip`快了 3 倍。而且我们再次可以看到输出更加整洁。

对于最后的测试，我们将卸载所有库然后再次安装，这次使用缓存。

要从环境中卸载所有库，我们可以使用以下命令：

```py
pip freeze | xargs pip uninstall -y
```

如前所述，为了将其变成`uv`命令，我们只需在两个`pip`命令前加上`uv`。此外，我们还需要移除`-y`标志：

```py
uv pip freeze | xargs uv pip uninstall
```

在卸载库之后，我们再次安装它们，不使用`--no-cache`标志。

```py
time pip install -r requirements.txt
```

![图片](img/a1ea7f48fe7baf518bb8bcdc51f4a90e.png)

类似地，对于`uv`：

```py
time uv pip install -r requirements.txt
```

![图片](img/af6ac5d5d2cb993077e75faf72cbfcf1.png)

为了总结结果，我们可以查看以下表格：

![图片](img/0e00dea732c888d0368014c71e5773f2.png)

我们可以看到，在这两种情况下，`uv`都比`pip`快大约 3.5 倍。

## 总结

今天，我们探索了 Python 包管理器场景中的最新成员`uv`。尽管它是一个新工具，但它已经拥有广泛的功能，包括可编辑的安装、Git/URL/本地依赖项、约束文件、源分布等。

对于最终用户来说，最重要的是 `uv` 的速度以及它作为 `pip` 的即插即用替代品的无缝集成。幸运的是，后者消除了学习完全新的语法来管理环境的需求。大多数时候，我们只需要在 `pip` 前面加上 `uv`。

然而，重要的是要承认 `uv` 仍处于早期开发和成熟阶段。例如，由于其目前不支持 `pip` 的某些旧版特性（如 .egg 分发），它可能不适合所有项目。

总结来说，`uv` 是一个新工具，需要一些时间来观察它是否会被行业所采用。然而，鉴于使用基于 Rust 的工具以实现显著速度提升的趋势（例如，`polars`），`uv` 可能会是加入该群体另一个工具。我们很快就会看到结果！

如往常一样，任何建设性的反馈都十分欢迎。您可以通过 [LinkedIn](https://www.linkedin.com/in/eryklewinson/)、[Twitter](https://twitter.com/erykml1) 或在评论中联系我。

到下次见面时 👋

您可能还对以下内容感兴趣：

> [**用这 15 个隐藏宝石提升你的 Pandas 技能**](https://towardsdatascience.com/level-up-your-pandas-game-with-these-15-hidden-gems-1c6aded2060f)
> 
> [**Python 101 技术分析**](https://levelup.gitconnected.com/technical-analysis-with-python-101-18132a92617d)
> 
> [**使用 DVC 的实验跟踪跟踪你的回测**](https://towardsdatascience.com/keep-track-of-your-backtests-with-dvcs-experiment-tracking-38977cbba4a9)

## 参考文献

+   [`github.com/astral-sh/uv`](https://github.com/astral-sh/uv)

* * *

所有图片，除非另有说明，均为作者所有。
