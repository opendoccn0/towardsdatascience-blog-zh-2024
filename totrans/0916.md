# MkDocs 中的 Python 代码 Playground

> 原文：[`towardsdatascience.com/python-code-playground-in-mkdocs-cc05eddceb63`](https://towardsdatascience.com/python-code-playground-in-mkdocs-cc05eddceb63)

受到现场编码 Playground 的启发，用户可以在网站上直接编码，而不是下载编程语言或软件，那么在 MkDocs 文档中拥有它，并且以“即插即用”模式提供你的 Python 包，岂不是酷毙了？

> 文档至少应该包含用户和技术指南，以及术语表和发布说明。但如果读者可以直接在文档中与代码交互，那么**文档就可以真正地活起来**！

在网上搜索了一番后，我意识到使用 JavaScript 设置编码 Playground 更容易，而我的 MkDocs 文档和整个代码库都是用 Python 编写的。经过多次搜索，我找到了[这个论坛](https://github.com/squidfunk/mkdocs-material/discussions/3563)，上面有我想要的内容，但 Playground 被硬编码为与另一个 Python 包一起工作。我决定将其改编为一个**通用解决方案**，并将逐步详细说明需要什么以及可以调整什么以适应你。

> 注意：这些是[Playground](https://bigtree.readthedocs.io/en/stable/playground/)和我的[代码库](https://github.com/kayjan/bigtree)的链接。更多有用的链接可以在本文末尾的“相关链接”部分找到。

## 解决方案概述

除了 Playground 正常工作所需的设置文件外，还需要修改 MkDocs 配置和 Markdown 文件，如果您的文档托管在这些平台上，则还需要将它们与 Read the Docs 和 GitHub pages 集成。

### Playground 设置

Playground 需要 4 个文件，它们的作用将在未来的章节中详细说明，即它们是：

+   `docs/_static/playground.css`：Playground 的 CSS

+   `docs/_static/playground.js`：Playground 的 JS

+   `docs/_static/playground.py`：用于 Mkdocs 配置

+   `docs/_static/playground_whl.py`：用于获取 Python 包 WHL 文件，在运行时生成另一个 JS 文件

### MkDocs 配置更改

在`mkdocs.yml`文件中，Playground 将利用`pymdownx.superfences` Markdown 扩展。

```py
# mkdocs.yml
markdown_extensions:
  - pymdownx.superfences:
      custom_fences:
        - name: py
          class: 'highlight'
          format: !!python/object/apply:docs._static.playground.color_command_formatter
            kwds:
              init: |
                from bigtree import *
          validator: !!python/name:docs._static.playground.color_command_validator
```

这里有一些需要注意的重要事项，

+   名称`py`表示 Markdown 的使用或定义方式。

+   我在这里初始化了`from bigtree import *`，以便默认情况下 Playground 可以访问我的 Python 包中的所有函数，如果不这样做，则可以将其留空。

+   这引用了`docs/_static/playground.py`文件中的`color_command_formatter`和`color_command_validator`函数。

在 MkDocs 配置中需要进行的另一个更改是引用 Playground 的 CSS 和 JS 文件。

```py
extra_css:
  - _static/playground.css

extra_javascript:
  - _static/playground-config.js  # generated in runtime by playground_whl.py
  - _static/playground.js
  - https://cdn.jsdelivr.net/pyodide/v0.25.1/full/pyodide.js  # open source
```

### MkDocs Markdown 文件更改

当然，如果没有解释如何在实际文档中使用它们，所有设置说明又有什么用呢？通过`py`扩展，Playground 可以轻松添加到 Markdown 文件中——就这么简单！

```py
## Playground

```py play

# 您的代码在此

```py

```

### 与 Read the Docs / GitHub Pages 集成

如果您的文档与 Read the Docs 或 GitHub Pages 集成，我添加了一行代码来运行`docs/_static/playground_whl.py`文件，该文件在运行时获取 Python 包 WHL 文件并生成 MkDocs 所需的`playground-config.js`文件。

```pyyaml
# .readthedocs.yaml
jobs:
  pre_build:
    - python docs/_static/playground_whl.py
```

* * *

> 到目前为止，您已经完成了 80%，剩下的只是复制粘贴剩余的文件！

剩余的文件单独使用时运行良好，因为它们没有硬编码（*主要*）。如果您想更改默认文本，例如，可以对其进行调整。在此之前，将详细说明每个文件的目的。

### `playground.css`文件

> 目的：控制游乐场的视觉和感觉

实话实说，我只是从源代码中复制粘贴了 CSS 文件，因为游乐场的布局看起来很好，我不想冒破坏任何东西的风险。

### `playground.js`文件

> 目的：控制游乐场的布局，并提取用于处理的`playground.py`文件代码

此文件从源代码中进行了大量编辑，以删除硬编码的部分以适应另一个 Python 包 – 目前，它足够通用，可以重用。

我不是 JavaScript 专家，但初步检查代码告诉我，此脚本提取游乐场中的代码，由 Python 解释器进行处理。此文件还控制游乐场在运行后的布局 – 如果您想更改任何布局或游乐场的文本。

### `playground.py`文件

> 目的：解释和执行代码，并在游乐场中显示结果

此文件也从源代码中进行了大量编辑，以删除硬编码的部分，现在适合重用。

虽然颜色格式化和验证函数在 MkDocs 的 Markdown 扩展中使用，但此脚本包含更多函数。其他函数逐行解释和执行代码，同时忽略所有非代码行，例如换行符和注释。这也是为什么在执行后，游乐场中的换行符和注释不会显示在结果页面上 – 这是我发现的一个 bug。

此文件还控制游乐场在运行前的初始布局 – 如果您想更改任何布局，您需要修改此文件**以及**js 文件。

### `playground_whl.py`文件

> 目的：编译相关的 WHL 信息，并在运行时生成包含此信息的 JS 脚本。

此文件**不适合重用**，应修改以适应您的目的。

游乐场的 Python 解释器在解释和执行代码时需要 Python 包作为“背景信息”。这是通过使其引用 WHL 文件来完成的 – 类似于您使用`pip install`安装 Python 包的方式。

原始实现将开源 WHL 文件下载到其本地文件夹，并在其本地文件夹中构建 Python 包为 WHL 文件。然后 Python 解释器引用本地文件夹中的 WHL 文件。这种方法不推荐，并且对我无效，原因如下：

1.  这需要安装额外的 Python 包以运行命令行操作

1.  这需要将 WHL 文件安装到本地文件夹

1.  安装 WHL 文件适用于 GitHub 页面，但不适用于 Read the Docs

从原始实现改编，我决定通过在线 URL 引用 WHL 文件。这意味着：

1.  开源 WHL 文件保持其在线参考 URL

1.  Python 包必须上传到 PyPI，然后使用 `requests` 库查询 PyPI API 以获取 WHL 文件的最新 URL

那部分是“硬编码”的，是指向我的 `bigtree` Python 包以查询 PyPI API – 将这部分修改为安装任何你选择的 Python 包以配合你的游戏场使用！

* * *

快乐地玩你的游戏场！

## 相关链接

+   我在 MkDocs 上的 Python 游戏场：[`bigtree.readthedocs.io/en/stable/playground/`](https://bigtree.readthedocs.io/en/stable/playground/)

+   我的代码库：[`github.com/kayjan/bigtree`](https://github.com/kayjan/bigtree)

+   我的关联合并请求：[`github.com/kayjan/bigtree/pull/259`](https://github.com/kayjan/bigtree/pull/259)

+   改编自 Coloraide：[`github.com/facelessuser/coloraide`](https://github.com/facelessuser/coloraide)
