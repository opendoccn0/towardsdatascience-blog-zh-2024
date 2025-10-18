# Python 和下划线 (_)

> 原文：[`towardsdatascience.com/python-and-the-underscore-82d7ce8706d`](https://towardsdatascience.com/python-and-the-underscore-82d7ce8706d)

### PYTHON 编程

![你会在 Python 代码中找到很多水平线，以下划线形式出现。图片由 Jussara Romão 在 Unsplash 上提供](img/f8a9681864f93e44144eb2d614d5a5d0.png)

你会在 Python 代码中找到很多水平线，它们以下划线的形式出现。图片由 [Jussara Romão](https://unsplash.com/@jussararomao?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上提供

下划线——即 `_` 字符——在 Python 编程中扮演着重要且有时相当具体的角色。每个 Python 程序员都应该了解其多功能性并理解如何在他们的编码中有效地利用下划线。从提高可读性和管理私有属性到在数据处理和国际化的特定功能中启用，下划线不仅仅是一个字符；它是 Python 语法中使用的重要字符之一，是 Python 语言中的基本工具。

本文分析了下划线在 Python 中的不同角色，探讨了常见和特定用途，使 `_` 成为 Python 语言中的基本字符。无论你是初学者还是高级程序员，理解下划线的用法将显著提高你的编码技能。

## 下划线使用场景

### 命名

下划线最常见且重要的用途可能是命名。根据 [PEP 8](https://peps.python.org/pep-0008/),

> 函数名应该是小写的，必要时用下划线分隔单词以提高可读性。
> 
> 变量名遵循与函数名相同的约定。

因此，下划线用于在 *函数和变量名* 中分隔单词。同样的约定也用于 *方法名* 和 *类实例变量*。

这是一种 Python 的习惯命名约定。以下是各种编程语言中使用的最重要的命名约定：

+   骆驼命名（`myVariableName`）：第一个单词小写，后续单词的首字母大写。用于：JavaScript、Java、C#、Swift。

+   帕斯卡命名（`MyVariableName`）：每个单词的首字母大写。用于：Python（类名）、C#、Pascal、Java、C++。

+   蛇形命名（`my_variable_name`）：单词全部小写，并用下划线分隔。用于：Python（变量和函数名）、Ruby。

+   撒泼命名（`MY_VARIABLE_NAME`）：所有字母大写，单词用下划线分隔。用于：Python（常量）、C、C++、Java。

+   麻花命名（`my-variable-name`）：单词全部小写，并用连字符分隔。用于：URL 和 CSS 类名。

+   匈牙利命名法（`iCount`、`strName`）：变量名使用前缀来指示类型或作用域。用于：较老的 C 和 C++ 代码。

以下是一些使用下划线的 Python 风格变量名的示例：

```py
write_to_database()
read_data()

df_history
df_actual
```

下划线在 Python 的命名中又扮演了另一个角色。根据[PEP 8](https://peps.python.org/pep-0008/#function-and-method-arguments)，如果你需要创建一个名称（例如，参数的名称）与保留名称冲突，可以在名称末尾添加下划线：

> 如果函数参数的名称与保留关键字冲突，通常最好在名称末尾添加单个下划线，而不是使用缩写或拼写错误。因此`class_`比`clss`更好。

常见的用法，例如，`class_`和`type_`。

下划线也用于常量名称。[PEP 8](https://peps.python.org/pep-0008/#constants)再次：

> 常量通常在模块级别定义，并使用全部大写字母，单词之间用下划线分隔。

这些是常量名称的三个例子：

```py
NO_OF_DAYS
SIGNIF_LEVEL
RUN_DEBUGGER
```

正如你所见，下划线在 Python 的命名中扮演着多种角色。其中一些比其他更重要——但关键是，Python 中使用的几个命名约定在很大程度上依赖于下划线。

然而，请记住，Python 类通常不使用下划线。所以，你不太可能将类命名为`book_publisher`而是`BookPublisher`。虽然有一些非常著名的例外，比如`list`或`dict`，但这并不意味着你应该自己制造这样的例外。

### Dunder（双下划线，或魔法）方法

这个角色也与命名有关，但这里我们谈论的是 Python 语言中的内部名称。你会在所谓的魔法方法的名称中看到很多下划线。这些是开始和结束都带有双下划线（`__`）的特殊方法。由于双下划线的使用，这些方法有时被称为“dunder”方法——就像双下划线中的“_d_ouble _under_score”。

Dunder 方法被 Python 语言的各种特性和语法所使用。它们名称中的双下划线是必不可少的，因为正是它们表明了这些方法是特殊的。这种命名约定防止自定义方法覆盖这些内置（魔法）方法。

这里是 Python 中 dunder 方法的几个例子：

+   `__init__`：负责创建类的实例。

+   `__str__`：定义了在对象上使用的`str()`和`print()`函数的行为；参见[这篇文章](https://towardsdatascience.com/python-opp-and-why-repr-and-str-matter-1cff584328f4)了解更多信息。

+   `__len__`：返回容器的长度。

+   `__getitem__`：允许并定义索引。

+   `__add__`, `__mul__`, 等：允许对象支持算术运算

注意，你不应该直接使用 dunder 方法；相反，它们是在 Python 解释器执行各种操作期间被调用的。例如，当你调用`len(x)`时，Python 内部调用`x.__len__()`。虽然你不应该使用后者，但它会正常工作：

```py
>>> x = [1, 2, 3]
>>> len(x)
3
>>> x.__len__()
3
```

最好不要定义新的自定义 dunder 方法。然而，覆盖现有的魔法方法或在自定义类中定义它们是可以的。

### 特殊属性

以双下划线开头和结尾的方法被称为魔法或 dunder，遵循此命名约定的属性通常被称为*特殊属性*。这些属性由 Python 自动创建和管理，提供有关对象的信息。以下是一些示例：

+   `__name__`：由模块、类、类方法和函数（有趣的是，使用`[functools.partial](https://docs.python.org/3/library/functools.html#functools.partial)`创建的偏函数没有这个属性）使用，以保存对象的名字。

+   `__doc__`：保存模块、类、方法或函数的文档字符串。

+   `__file__`：由模块使用，以存储从其中加载模块的文件路径。

### 虚拟变量

另一个常见的下划线用法是作为虚拟变量。这意味着下划线被用作一个名字来表示一个在当前代码中*不会*被使用的变量。

类似的情况在循环中经常使用，当我们不使用循环变量时。比较以下情况：

*使用循环变量：*

```py
>>> for i in range(1, 4):
...     print(f"number {i}")
1
2
3
```

*不要使用循环变量：*

```py
>>> for _ in range(3):
...     print("Zuma Cuma")
Zuma Cuma
Zuma Cuma
Zuma Cuma
```

当一个对象从函数或方法返回，而这个对象不需要被使用时，使用下划线来捕获这个对象也是一个好的实践，就像这里：

```py
def save(obj: Any, path: pathlib.Path) -> bool:
    # the object is saved,
    # with or without success
    if not success:
        return False
    return True

_ = save(obj, pathlib.Path("file.csv")
```

在这里，我们将`save()`的输出赋值给`_`，因为我们不需要在代码中使用这个输出。如果你需要使用它，你会这样做：

```py
saved = save(obj, pathlib.Path("file.csv")
```

通常，你将看到一种替代方案——在我看来，更糟糕的用法，其中完全忽略了输出：

```py
save(obj, pathlib.Path("file.csv")
```

我不喜欢这种方法，因为这样的代码稍微有点不清楚，因为它暗示`save()`函数没有返回任何内容。我只在函数返回`None`时忽略函数的输出，无论什么情况。

### 指示私有方法和属性

在面向对象编程中，Python 没有真正的私有方法或属性。你可以在这里了解这一点：

> [**Python 类中属性指示和藏猫猫隐私**](https://towardsdatascience.com/indication-and-hide-and-seek-privacy-of-attributes-in-python-classes-3f64f9d6da88)

尽管如此，你可以通过在名称前加单个（`_`）或双（`__`）下划线来指示用户哪些类方法或属性你想保持私有，阅读上面的文章了解区别。当你这样做时，就像告诉用户他们不应该在类外使用这些方法或属性。用户仍然可以这样做，但这取决于他们——他们被告知不应该这样做。

考虑以下类：

```py
class Me:
    def __init__(self, name, smile=":-D"):
        self.name = name
        self.smile = smile
        self._thoughts = []

    def say(self, what):
        return str(what)

    def _think(self, what):
        self._thoughts += what 
```

我们有一个名为`Me`的类，它代表，嗯，你。你可以创建自己，如下所示：

+   `.name`，一个公共属性 → 你的名字肯定是公开的

+   `.smile`，一个公共属性 → 你的微笑在外面可见，所以它是公开的

+   `._thoughts`，一个私有属性 → 你的想法肯定是私密的，不是吗？

如你所见，两个公共属性的命名没有使用下划线，而唯一的私有属性的名字以下划线开头。

现在让我们看看这些方法：

+   `.say()`，一个公共方法 → 当你说些什么时，人们可以听到你。

+   `._think()`, 一个私有方法 → 当你思考些什么时，那是你的私人想法；如果你想大声说出来，请使用公共的 `.say()` 方法，但如果你想保守你的想法，你应该使用私有 `_think()` 方法。

你可以创建一个公共方法来大声说出一个私有想法：

```py
def say_thought(self, which):
        return self._thoughts[which]
```

### 交互会话中的最后一个操作

在 Python 3 中，下划线还用于在解释器会话中存储最后一个操作的结果。当计算没有分配给变量名时，这可以快速使用上一个操作的结果进行新操作，非常有用。例如：

```py
>>> 1 + 2
3
>>> _ * 3
9
>>> y = 10
>>> _
9
>>> 100
>>> _
100
```

如你所见，下划线只保留最后一个非赋值操作的结果，即使它只是一个对象，而不进行任何计算（如上面代码块中的 `100`）。

### 格式化数值

截至 Python 3.6，下划线可以用作视觉分隔符，以改善大数值的可读性。这个特性对于大整数特别有帮助，但它也可以应用于浮点数。例如：

```py
>>> x = 1_000_000
>>> x
1000000
>>> 1.009_232_112
1.009232112
>>> 1_021_232.198_231_111  
1021232.198231111
```

虽然 _ 下划线 _ 通常用于大整数，但它也可以增强十进制值的可读性，尽管这种做法不太常见。

### `functools.singledispatch` 用例

在 `[functools.singledispatch](https://docs.python.org/3/library/functools.html#functools.singledispatch)` 中，下划线 (`_`) 通常用作函数名，以指示分派函数是匿名实现，用于处理特定类型。这种风格选择表明函数的名称无关紧要；相反，重要的是函数处理的类型。这种用法有助于保持命名空间的整洁，并强调逻辑直接与 `singledispatch` 机制相关联，而不是直接调用。以下是从 [PEP 443](https://peps.python.org/pep-0443/) 中的一个示例：

```py
>>> from functools import singledispatch
>>> @singledispatch
... def fun(arg, verbose=False):
...     if verbose:
...         print("Let me just say,", end=" ")
...     print(arg)
>>> @fun.register(int)
... def _(arg, verbose=False):
...     if verbose:
...         print("Strength in numbers, eh?", end=" ")
...     print(arg)
...
>>> @fun.register(list)
... def _(arg, verbose=False):
...     if verbose:
...         print("Enumerate this:")
...     for i, elem in enumerate(arg):
...         print(i, elem)
```

在这个设置中，`_` 用于实现特定类型的操作行为，而不在命名空间中添加未在其他地方使用的函数名称，从而避免混乱。

如果你想在上面的代码上使用静态检查器，如 `[MyPy](https://mypy-lang.org/)`，请注意它可能会抛出一个错误，表明你正在多次定义 `_`。解决这个问题最简单的方法是在定义 `_` 的行末添加 `# type: ignore` 注释。或者，你可以给当前称为 `_` 的函数命名，这将是 `functools.singledispatch` 的一个非典型方法。

### 国际化和本地化

国际化（通常缩写为 i18n）和本地化（缩写为 l10n）使应用程序能够适应不同的语言和地区，而无需进行工程更改。多亏了国际化，应用程序可以适应各种语言和地区，而无需修改其代码。另一方面，本地化通过添加特定地区的组件和翻译文本，帮助适应特定地区或语言的国际化软件。

在 Python 中，这两个过程可以使用`[gettext](https://docs.python.org/3/library/gettext.html)`模块来执行。它允许应用程序支持多种语言。

在`gettext`中，常见的做法是将下划线（`_`）用作`gettext`函数的别名，这标志着字符串需要翻译：

```py
>>> import gettext
>>> import locale

Set the locale to Polish:
>>> locale.setlocale(locale.LC_ALL, "pl_PL")

Set the path to the .mo translation files
and select the text domain:
>>> gettext.bindtextdomain(
...     "myapp",
...     "/path/to/my/locale/directory"
... )
>>> gettext.textdomain("myapp")

The underscore is typically used as an alias for gettext.gettext:
>>> _ = gettext.gettext

>>> _("Hello, World!")
Witaj, świecie!
```

在这里，`_()`将待翻译的文本包裹起来。当在具有翻译的 locale 中运行时，`gettext.gettext()`——以及因此`_()`——检索翻译后的字符串。使用下划线简单得多；比较：

```py
>>> gettext.gettext("Hello, World!")
Witaj, świecie!
>>> _("Hello, World!")
Witaj, świecie!
```

这对于应用程序广泛使用`gettext.gettext`——以及因此`_`——特别有帮助。

### 忽略解包中的值

在 Python 中，您可以使用下划线在解包序列时忽略不必要的值。这使得代码更简洁、更易读，因为您不需要在代码中定义根本不会使用的变量。

因此，可以将不需要的值赋给下划线（`_`），它充当一个废弃的变量：

```py
>>> a, _, b = (1, 2, 3)
>>> a
1
>>> b
3
```

在这里，`_`用于忽略中间的值（`2`）。

如果需要忽略多个值，尤其是在较长的序列中，可以使用带星号的下划线（`*_`）：

```py
>>> a, *_, b = [1, 2, 3, 4, 5]
>>> a
1
>>> b
5
```

我们将列表的第一个和最后一个值分别赋给`a`和`b`。其他值——`2`、`3`和`4`——被赋给`*_`，这意味着它们将被忽略并且不再使用。

使用下划线这种方式可以提高代码的可读性，因为它清楚地表明这些特定的值将不会被使用，因此不需要。这有助于保持代码及其读者专注于相关数据。此外，如果我们不打算使用这三个值，为什么还要将它们赋给变量呢？这违背了良好的编码风格。

## 结论

只是一个小小的字符，一行简短的代码，下划线在 Python 编程中是一个极其有用的字符。它有多种不同的用途，使它成为任何 Python 程序员的必备工具。它也是 Python 本身的一个重要元素，而且，很多时候，不知道`_`的含义可能会让您遇到麻烦——或者至少是对 Python 代码的理解出现误解。

我们已经涵盖了下划线最重要的用途；我可能忽略了一些不太重要的案例，但是，如果有，请在评论中告诉我们。无论如何，所有这些用途都使下划线成为 Python 编程中不可或缺的字符。它可能是*最*有用的字符，每个 Python 程序员都应该熟悉其各种用途。
