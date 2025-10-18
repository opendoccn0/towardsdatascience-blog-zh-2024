# Python 中的路径表示

> 原文：[`towardsdatascience.com/path-representation-python-712d37917f9d`](https://towardsdatascience.com/path-representation-python-712d37917f9d)

与文件系统打交道是那些乍一看似乎微不足道，却可以轻易让经验丰富的开发者措手不及的任务之一。我必须承认——我犯过不少错误。我遇到的最常见的反模式之一就是将文件路径在 Python 中表示为字符串。

*是时候重新思考这种方法了。*

在今天的文章中，我们将探讨为什么使用字符串（甚至`os`模块）作为文件路径是**灾难的配方**。我们将深入研究最佳实践，并看看`pathlib`包如何帮助您编写更干净、更易于维护的代码。

* * *

### 为什么使用字符串作为路径是一个糟糕的想法

如果您曾经参与过需要在不同操作系统上运行的项目，您就知道处理路径的痛苦。不同的系统有不同的路径表示方式。基于 Unix 的系统（如 Linux 和 macOS）使用正斜杠`/`，而 Windows 使用反斜杠“\”。这是一个小细节，但如果您不小心，它可能会导致大麻烦。

```py
# Unix (e.g. Linux, OSX, etc.)
/home/this/is/a/path/to/a/directory

# Windows
C:homethisisapathtoadirectory
```

我曾经花费数小时调试一个在 Mac 上运行得完美无缺的脚本，但当一位同事在 Windows 上运行时却完全崩溃。问题？当然是文件路径。我将路径硬编码为字符串，假设它们在任何系统上都会表现相同。

这里的问题是代码的可移植性。如果您使用字符串来表示路径，您将需要编写条件逻辑来处理不同的操作系统。这不仅会使您的代码变得混乱，还引入了不必要的复杂性。

```py
# This is a bad practice
import platform

if platform.system() == 'Windows':
    filepath = 'C:homethisisapathtoadirectory'
else:  # e.g. 'Darwin' for OSX or 'Linux'
    filepath = '/home/this/is/a/path/to/a/directory'
```

最糟糕的部分？这还没有结束。假设您需要连接两个路径。使用普通的**字符串连接**可能会导致无效的路径，尤其是如果其中一个字符串以斜杠结尾。

*相信我，我经历过。*

```py
path_1 = '/this/is/a/path/'
path_2 = '/another/path'

# filepath = '/this/is/a/path//another/path'
filepath = path_1 + path_2
```

* * *

### 为什么 OS 模块不是解决方案

到这个时候，一些读者可能会想，“但`os`模块怎么样？”是的，使用`os.path.join()`可以帮助您避免字符串连接的一些陷阱。然而，它**远非完美的解决方案**。

```py
import os

path_1 = '/this/is/a/path/'
path_2 = '/another/path'

# filepath = '/another/path'
filepath = os.path.join(path_1, path_2)
```

虽然这避免了双斜杠的问题，但`os`模块中的路径仍然是字符串。这意味着您仍然需要处理字符串操作的所有限制和复杂性。需要提取父目录？想要检查文件是否存在？您将需要编写大量额外的代码来完成这些基本任务。

在我早期的 Python 生涯中，我严重依赖`os`模块，认为它是路径操作的万能解决方案。但随着我的项目复杂性增加，我的路径相关错误也越来越多。

* * *

### pathlib 来拯救！

这就是 `pathlib` 的用武之地。它是 Python 标准库的一部分，旨在使文件系统路径操作变得轻而易举。`pathlib` 的美妙之处在于它能够将路径表示为对象——纯路径用于计算操作，具体路径用于 I/O 操作。

![Pathlib 将路径表示为对象 - 来源：Python 文档（许可协议为 PSF 许可）](img/031697d45cc700633d77da6e04351bc1.png)

Pathlib 将路径表示为对象 - 来源：[Python 文档](https://docs.python.org/3/library/pathlib.html)（许可协议为 [PSF 许可](https://docs.python.org/3/license.html#psf-license)）

例如，让我们考虑以下使用 `pathlib` 库简单地构建 `Path` 的代码块：

```py
import pathlib

path = pathlib.Path('folder') / 'subfolder' / 'another_subfolder'

print(path)
print(type(path))
```

此代码的输出将取决于操作系统：

+   在 Unix 系统（Linux 或 macOS）上：

```py
# The output when running it on Unix systems (Linux or OSX, for example)

folder/subfolder/another_subfolder
<class 'pathlib.PosixPath'>
```

+   在 Windows 上

```py
# The output when running it on Windows systems

foldersubfolderanother_subfolder
<class 'pathlib.WindowsPath'>
```

这种基于您正在运行的操作系统自动处理路径的方式是一个变革。而且好处不止于此。

* * *

### Pathlib 为什么如此强大？

当涉及到在 Python 中处理文件路径时，`pathlib` 提供了一系列功能，这些功能不仅超越了仅仅修复字符串和 `os` 模块的不足。以下是 `pathlib` 作为最佳工具的关键原因。

1.  **处理当前工作目录（cwd）**不再需要担心您的脚本是否会在 Windows 或 Unix 上运行。`Pathlib` 会为您处理。

```py
from pathlib import Path

print(Path.cwd())
# On Unix: PosixPath(/Users/gmyrianthous/test)
# On Windows: WindowsPath(C:Usersgmyrianthoustest)
```

**2. 以编程方式创建新目录**

```py
from pathlib import Path

Path('new_directory').mkdir()
```

如果新创建的目录已经存在，上述代码片段将失败。如果您想忽略这个失败，可以在调用 `mkdir()` 方法时指定相应的参数；

```py
Path('new_directory').mkdir(exist_ok=True)
```

**3. 检查文件是否存在**为了检查特定文件是否在文件系统中存在，您首先必须构建一个 `Path`，然后使用路径对象上的 `exists()` 方法：

```py
from pathlib import Path

file = Path('my_directory') / 'data.txt'
print(file.exists())
```

**4. 列出目录内容**要列出目录内容，您可以调用 `iterdir()`，它将返回一个迭代器：

```py
from pathlib import Path

filepath = Path('folder') / 'subfolder'
content = filepath.iterdir()
```

如果文件路径预期将包含大量路径和文件，那么我建议您逐个遍历迭代器中的文件，以避免将所有内容加载到内存中。

或者，如果您预期内容量相对较小，可以直接将迭代器转换为列表：

```py
from pathlib import Path

filepath = Path('folder') / 'subfolder'
content = list(filepath.iterdir())
```

* * *

### 最后的想法

在处理看似简单的任务，如文件路径操作时，很容易忽略最佳实践。我知道我就是这样。但随着您的项目增长，这些“小”事情可以成为主要的痛点。投入时间学习和使用像 `pathlib` 这样的工具，从长远来看将会有回报，让您免受头痛和潜在错误的影响。

因此，如果您仍然使用字符串在 Python 中表示路径，那么是时候进行切换了。您的未来自我（以及您的队友）会感谢您的。
