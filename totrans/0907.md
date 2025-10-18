# PyEnv & Poetry 教程：终极数据科学设置

> 原文：[`towardsdatascience.com/pyenv-poetry-tutorial-ultimate-data-science-setup-af0de6d47355`](https://towardsdatascience.com/pyenv-poetry-tutorial-ultimate-data-science-setup-af0de6d47355)

* * *

我不是 **[Anaconda](https://www.anaconda.com/)** 的超级粉丝。它是一个介绍数据科学和 Python 生态系统的优秀工具，但我发现它的安装太笨拙且侵入性太强。

这也是为什么我更喜欢使用 **[PyEnv](https://github.com/pyenv/pyenv)** 来管理 Python，以及 **[Poetry](https://python-poetry.org/)** 来管理依赖。这个组合对我真的很有效，因为它们都是轻量级的，相对较小，且易于理解的技术。

在这篇文章中，我想给你一个简短的教程，教你如何开始使用 PyEnv 和 Poetry 为你的项目做准备！

> **注意：** 本指南将针对 MacOS 和 Unix 用户，但 PyEnv 和 Poetry 也为其他操作系统提供了指南。

## PyEnv

### 什么是它？

那么，什么是 PyEnv？它是 Python Environment 的缩写，是一个管理 Python 版本的工具。正如创建者在他们的 **[GitHub 页面](https://github.com/pyenv/pyenv)** 上引用的那样：

> pyenv 允许你轻松地在多个 Python 版本之间切换。它简单、不显眼，遵循 UNIX 传统，即单用途工具做一件事很好。

PyEnv 允许你在多个目录和项目中拥有并指定不同的 Python 版本，以确保平滑的依赖管理。

如果你只有一个 Python 版本，并且将所有内容都安装在这个版本中，那将会是一场噩梦，因为这会导致后续的包版本冲突。

### 安装

这一部分假设你了解终端/shell 及其基本命令。如果你想了解更多，请查看我之前的文章。

> [**Linux 中的 Shell 是什么？**](https://towardsdatascience.com/an-introduction-to-the-shell-676ee5b899df)

我建议通过 **[Homebrew](https://brew.sh/)** 安装 PyEnv。这被称为“MacOS 的缺失包管理器”，对于任何在 Mac 上编码的人来说都非常有用。

你可以使用他们网站上的命令安装 Homebrew：

```py
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

通过运行 `brew help` 验证 Homebrew 是否已安装（你应该会得到 brew 命令及其使用方法的列表）。

然后，安装 PyEnv。

```py
brew install pyenv
```

通过运行 `pyenv --version` 验证 PyEnv 是否已安装。

大多数现代 Mac 都预装了 **[Zsh](https://en.wikipedia.org/wiki/Z_shell)** 作为默认的命令行解释器，所以我假设你的电脑使用的是 `.zshrc` 文件。

要将 PyEnv 放入你的 `PATH` 中，你首先需要在终端中运行以下三个命令。

```py
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo '[[ -d $PYENV_ROOT/bin ]] &amp;&amp; export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
```

让我们分解它们在做什么：

```py
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
```

+   将 `export PYENV_ROOT="$HOME/.pyenv"` 添加到 `~/.zshrc` 文件中。

+   `PYENV_ROOT` 是一个环境变量，指向 `pyenv` 安装的目录，通常在主目录下的 `.pyenv` 中。

```py
echo '[[ -d $PYENV_ROOT/bin ]] &amp;&amp; export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
```

+   将 `[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"` 添加到 `~/.zshrc` 文件中。

+   它检查目录 `$PYENV_ROOT/bin` 是否存在 (`[[ -d $PYENV_ROOT/bin ]]`)。如果存在，它将 `$PYENV_ROOT/bin` 添加到 `PATH`。

+   这确保了 `pyenv` 被包含在你的 shell 的搜索路径中，允许你使用 `pyenv` 命令。

```py
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
```

+   将 `eval "$(pyenv init -)"` 添加到 `~/.zshrc` 文件中。

+   `eval "$(pyenv init -)"` 在你启动新 shell 时初始化 `pyenv`。它设置环境变量和函数，以便 `pyenv` 可以正确管理你的 Python 版本。

确保你打开一个新的终端窗口或重新启动 shell，以确保这些更改生效。下面是你在 `.zshrc` 文件中的行示例。忽略这里的其他内容，只看最后三行。

![你的 .zshrc 文件应该看起来像什么样子。](img/e8bbedb115df06c8ab0aa2f7cd06b3cb.png)

你的 .zshrc 文件应该看起来像什么样子。

你也可以运行 `where pyenv` 来确保 PyEnv 二进制文件位于正确的位置。

### 使用方法

要安装 Python 版本，你需要使用 `pyenv install` 命令。

```py
pyenv install 3.11.4
```

你可以通过运行 `pyenv install -l` 来查看所有 Python 版本。

要查看你的已安装 Python 版本，请运行 `pyenv versions`。下面是我的样子。

![我的 Python 版本。](img/fda68c0b6de7371b71d91d3a77029806.png)

我的 Python 版本。

注意，在我的当前目录（家目录）中，`system` Python 是当前设置的。我可以使用以下命令更改 Python 版本：

+   `pyenv shell <version>` – 仅在当前 shell 会话中选中

+   `pyenv local <version>` – 某个目录的 Python 版本

+   `pyenv global <version>` – 用户的全局 Python 版本

如果我现在运行 `pyenv global 3.11.4` 然后运行 `pyenv versions`

![我的 Python 版本和 PyEnv 全局命令](img/a09b348d18c56d16dc080da06044b349.png)

我的 Python 版本和 PyEnv 全局命令。

看看我的 Python 版本现在是 3.11.4。

如果我只是想更改这个目录的 Python 版本，我本可以使用 `pyenv local <version>` 命令，如下所示：

![我的 Python 版本和 PyEnv 本地命令。](img/b44fe4adcd00c76d83404aa2d6ff46da.png)

我的 Python 版本和 PyEnv 本地命令。

这就是你需要知道的所有命令，以有效地使用 PyEnv！

### 它是如何工作的？

你可能想知道 PyEnv 实际上是如何工作的。嗯，作者在 [GitHub 页面](https://github.com/pyenv/pyenv?tab=readme-ov-file#usage) 上给出了一个很好的总结：

> 在高层次上，pyenv 通过注入到你的 `PATH` 中的 shim 可执行文件拦截 Python 命令，确定你的应用程序指定的哪个 Python 版本，并将你的命令传递给正确的 Python 安装。

`PATH` 是一个变量，包含当你执行 `python` 或 `pip` 等命令时搜索的所有目录。例如，我的 `PATH` 在调用 `echo $PATH` 命令后看起来像这样。

```py
/Users/egorhowell/.pyenv/shims
/opt/homebrew/bin:/opt/homebrew/sbin
/Users/egorhowell/.local/bin
/usr/local/bin
/System/Cryptexes/App/usr/bin
/usr/bin:/bin:/usr/sbin
/sbin
/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/local/bin
/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/bin
/var/run/com.apple.security.cryptexd/codex.system/bootstrap/usr/appleinternal/bin
/Applications/iTerm.app/Contents/Resources/utilities
```

注意我的 `PATH` 的第一行，它是一个 **[shim](https://en.wikipedia.org/wiki/Shim_(computing))**，它将任何 Python 命令重定向到 PyEnv。

## Poetry

### 什么是它？

现在我们已经安装了我们的 Python 版本，现在是时候获取我们的包和依赖项管理器了。

对于这个，我们将使用 Poetry。[官方网站将 Poetry 描述为](https://python-poetry.org/docs/)：

> Poetry 是一个用于 Python 依赖管理和打包的工具。它允许你声明你的项目所依赖的库，并且它会为你管理（安装/更新）它们。Poetry 提供了一个锁文件以确保可重复安装，并且可以构建你的项目以进行分发。

与其他包管理器相比，Poetry 有许多优点，并且这个 [Reddit 线程](https://www.reddit.com/r/learnpython/comments/xjyz13/why_use_poetry_instead_of_requirementstxt_files/) 提供了一个很好的概述。

我喜欢它，因为它易于使用、可靠且轻量级。正如我一开始所说的，conda 对我来说很重，而 poetry 非常方便。

### 安装

我们将安装 Poetry 到我的 **[Medium-Articles git 仓库](https://github.com/egorhowell/Medium-Articles)**。首先，我将设置本地 Python 版本 `pyenv local 3.11.8`。

![图片](img/d017c3155b51afe1a206b35bbe8f0ed0.png)

要安装 Poetry，请运行以下命令。

```py
curl -sSL https://install.python-poetry.org | python -
```

在这里，`python` 是我们使用 PyEnv 设置的 Python 版本。

要检查 Poetry 是否已安装，请运行 `poetry --version`，你应该一切就绪！

> 安装的其他方法，你可以在 Poetry [网站](https://python-poetry.org/docs/#installation) 上查看。

### 使用方法

要启动一个 poetry 环境，你可以运行 `poetry new project`，但由于我已经有了一个现有项目，我将调用 `poetry init`。

在回答完所有问题后，你应该会在当前项目目录中看到一个 `pyproject.toml` 文件，我们将使用这个文件。如果你打开它，文件应该看起来像这样。

```py
[tool.poetry]
name = "medium-articles"
version = "0.1.0"
description = "Poetry environmment for my medium blogs code"
authors = ["Egor Howell <[[email protected]](/cdn-cgi/l/email-protection)>"]
readme = "README.md"

[tool.poetry.dependencies]
python = "³.11"

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

`pyproject.toml` 并非 Poetry 的原生文件，而是 [Python 和 Pep](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/) 本身。

要添加包和依赖项，我们只需在 `tool.poetry.dependencies` 部分指定它们。一个例子如下：

```py
[tool.poetry]
name = "medium-articles"
version = "0.1.0"
description = "Poetry environmment for my medium blogs code"
authors = ["Egor Howell <[[email protected]](/cdn-cgi/l/email-protection)>"]
readme = "README.md"

[tool.poetry.dependencies]
python = "³.11"
numpy = "¹.21.4"

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

你也可以使用 `poetry add` 命令添加它们：

```py
poetry add pandas
```

它应该会显示在你的 `pyproject.toml` 文件中

```py
[tool.poetry]
name = "medium-articles"
version = "0.1.0"
description = "Poetry environmment for my medium blogs code"
authors = ["Egor Howell <[[email protected]](/cdn-cgi/l/email-protection)>"]
readme = "README.md"

[tool.poetry.dependencies]
python = "³.11"
numpy = "¹.21.4"
pandas = "².2.2"

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

在你添加完所有依赖项后，你可以运行 `poetry install`，这样 poetry 就可以开始在你的环境中安装所有包及其依赖项了。

你可以通过运行 `poetry env info` 命令来检查它是否正确安装。

```py
Virtualenv
Python:         3.11.8
Implementation: CPython
Path:           /Users/egorhowell/Library/Caches/pypoetry/virtualenvs/medium-articles-lMbxnF7V-py3.11
Executable:     /Users/egorhowell/Library/Caches/pypoetry/virtualenvs/medium-articles-lMbxnF7V-py3.11/bin/python
Valid:          True

Base
Platform:   darwin
OS:         posix
Python:     3.11.8
Path:       /Users/egorhowell/.pyenv/versions/3.11.8
Executable: /Users/egorhowell/.pyenv/versions/3.11.8/bin/python3.11
```

这将创建一个包含所有包及其依赖关系的 `poetry.lock` 文件。这是你将用于未来启用可重复环境的文件，对于版本控制也很重要。

你可以使用 `poetry run python your_script.py` 来执行你的代码。

另一个选择是使用 `poetry shell`，这将让你进入 poetry 环境，避免每次你想执行命令时都需要指定 `poetry run`。

我将其设置为 PyCharm 中的默认环境，以使过程无摩擦。有关如何操作的指南，请参阅[这里](https://www.jetbrains.com/help/pycharm/poetry.html#poetry-env)。

### 其他功能

许多其他实用功能使 Poetry 变得非常出色，例如：

+   你可以按组管理依赖，例如，你可能只有测试你的项目或构建模型所需的依赖。

+   你可以使用 `poetry update` 更新所有依赖到最新版本。

+   将你的项目和依赖发布到 PyPi 轮和包中。

你可以在[这里](https://python-poetry.org/docs/cli/)找到完整的列表，以及所有 Poetry 命令。

## 摘要

Poetry 和 PyEnv 是管理项目的两个优秀工具，我推荐你尝试它们。它们使用简单且轻量级，因此你可以专注于构建你的模型，而不是不断处理依赖错误。

## 参考文献

+   *[深入 PyEnv 教程](https://realpython.com/intro-to-pyenv/).* 

+   *[PyEnv GitHub 文档](https://github.com/pyenv/pyenv)*

+   *[Poetry 教程文档](https://python-poetry.org/).* 

+   *[Poetry GitHub 文档](https://github.com/python-poetry/poetry)*

+   *[关于 Poetry 的另一篇优秀教程](https://realpython.com/dependency-management-python-poetry/)*

## 另一件事！

我有一个免费的通讯，**[Dishing the Data](https://dishingthedata.substack.com/)**，我在其中作为实践中的数据科学家分享每周的技巧和建议。此外，当你订阅时，你将获得我的**免费数据科学简历**！

> [**Dishing The Data | Egor Howell | Substack**](https://newsletter.egorhowell.com/)

## 与我联系！

+   **[领英](https://www.linkedin.com/in/egorhowell/),** **[X (Twitter)](https://twitter.com/EgorHowell)**, 或 **[Instagram](https://www.instagram.com/egorhowell/)**.

+   我的**[YouTube](https://www.youtube.com/@egorhowell) [频道](https://www.youtube.com/@egorhowell)**，学习技术数据科学和机器学习概念！
