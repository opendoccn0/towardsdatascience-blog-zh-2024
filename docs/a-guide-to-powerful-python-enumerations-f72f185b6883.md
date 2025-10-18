# 《强大的 Python 枚举指南》

> 原文：[`towardsdatascience.com/a-guide-to-powerful-python-enumerations-f72f185b6883`](https://towardsdatascience.com/a-guide-to-powerful-python-enumerations-f72f185b6883)

### PYTHON 编程

![Python 枚举提供有用的数据类型。照片由 Waldemar 在 Unsplash 提供](img/cada6dc26554bf2276569f1ecf96be0f.png)

Python 枚举提供有用的数据类型。照片由 [Waldemar](https://unsplash.com/@waldemarbrandt67w?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

枚举类型在各种编程语言中使用，如 C、C#、C++、Java、Go、Rust – 当然，还有 Python。由于我不知名的原因，Python 枚举在数据科学家中未被充分重视且使用不足。我自己相对频繁地使用它们，并看到它们被使用 – 但肯定远远不够。我希望这篇文章能成为改变这种状况的一小步。

***

Python 枚举提供了过于强大的工具而无法忽视。如果一个人不知道枚举是如何工作的，他可能会认为它过于复杂 – 这就是为什么最好首先了解它们是如何工作的，然后再尝试使用它们。我希望在阅读这篇文章后，你会同意我的观点，不仅枚举不会使代码复杂化，而且它们可以使代码显著简化、缩短并减少错误 – 甚至更高效。

我们将使用数据科学中的一个特定示例来讨论枚举。为此，我们将定义并比较四个类，其中两个基于字符串组合和 `typing.Literal` 类型的组合，另外两个基于 `enum.Enum`，这是构成 Python 中枚举标准的标准库类。这四个类中的每一个都将旨在表示从多个可能模型中选择的时间序列模型，并且模型将由用户选择。

本文介绍了 Python 枚举的基础知识。它将为你提供足够的知识来使用这个编程工具，并在大多数此类类型提供最多益处的用例中从中受益。在你的日常工作中，这些基本知识将足够，但枚举还有更多内容。我将在未来的文章中讨论 Python 枚举的复杂性。

## Python 枚举简介

关于枚举的极好资源是官方 Python 文档：

> [**enum – 枚举支持**](https://docs.python.org/3/library/enum.html)

枚举（简称 *枚举*）是一种数据类型，允许定义一组命名值。它们被称为 *枚举*，因为枚举类型包含多个可能的成员，并且可以枚举它们。例如，这些可以是星期几：

+   周一（1）

+   周二（2）

+   周三至周六（3–6）

+   周日（7）

或者一年的月份：

+   一月（1）

+   二月（2）

+   三月至十一月（3–11）

+   十二月（12）

在这两个例子中，项目根据它们的自然顺序编号，值创建了一个有意义的有序项目列表。然而，有时枚举——尽管名称如此——不必枚举，例如：

+   颜色，例如，红色、绿色、蓝色

+   作物植物种类，例如，小麦、大麦、燕麦、玉米

+   一家公司的产品；例如，铅笔、圆珠笔、钢笔

如您所见，枚举是一种类型，它允许您定义一个具有多个选择的类型，无论是有序的还是无序的。

![](img/7e95a17b8b887ca2133d840b4bf2ed47.png)

### 警告：不要将枚举与 enumerate() 函数混淆！

注意，在 Python 中，“枚举”被理解为从 `enum` 模块的枚举类继承的类。因此，不要将这些枚举与内置的 `enumerate()` 函数混淆，后者的工作方式如下：

```py
>>> x = [1, 2, "AMAZING", 56]
>>> for index, value in enumerate(x):
...     print(f"Index {index}: value of {value}")
Index 0: value of 1
Index 1: value of 2
Index 2: value of AMAZING
Index 3: value of 56
```

![](img/7e95a17b8b887ca2133d840b4bf2ed47.png)

枚举不是唯一可以用于此类数据的类型，但它们有多个值得使用的原因。以下我们将基于我们的第一个枚举类进行分析：

```py
from enum import Enum

class DayOfWeek(Enum):
    MONDAY = 1
    TUESDAY = 2
    WEDNESDAY = 3
    THURSDAY = 4
    FRIDAY = 5
    SATURDAY = 6
    SUNDAY = 7
```

成员名称（`MONDAY`、`TUESDAY`、……）使用大写是一种标准。除非您有合理的理由不这样做，否则请使用它。

我们可以使用各种替代方案来代替这个枚举：

```py
# Global variables
MONDAY = 1
TUESDAY = 2
WEDNESDAY = 3
THURSDAY = 4
FRIDAY = 5
SATURDAY = 6
SUNDAY = 7

# Integers
1, 2, 3, 4, 5, 6, 7

# Strings
"Monday", "Tuesday", "Wednesday", ...

# List / tuple
DAYS = ["Monday", "Tuesday", "Wednesday", ...]

# Dict
DAYS = {1: "Monday", 2: "Tuesday", 3: "Wednesday", ...}
# or
DAYS = {"Monday": 1, "Tuesday": 2, "Wednesday": 3, ...}
```

让我们分析枚举类型的优点：

+   `DayOfWeek` 枚举类使代码更易于阅读和维护。它的成员是 `DayOfWeek.MONDAY`、`DayOfWeek.TUESDAY` 等等。

+   在上面，我使用了“成员”这个术语来描述类包含的元素，这确实是用来描述这个类中这七个枚举条目的官方术语。每个条目，如 `DayOfWeek` 中的 `MONDAY` 或 `TUESDAY`，被称为“枚举成员”或简称为“成员”。每个枚举成员都有一个名称和一个值。例如，`DayOfWeek.MONDAY` 的名称是 `MONDAY`，相应的值是 1，这是一个序号，表示该日在周中的位置。因此，“名称”一词指的是枚举成员的字符串标签；例如，`MONDAY`是第一个枚举成员的名称，“SUNDAY”是最后一个成员的名称。

+   类的定义非常清晰简单。每个成员的含义都是信息性的，这要归功于类的名称（`DayOfWeek`）以及每个成员的名称（`MONDAY`，`1`）。在某些情况下，值不传达任何特定的含义；它们只是枚举中的索引。否则，不仅名称，值也可以非常有意义。在我们的例子中，值传达了重要信息；我们将在稍后使用一个例子，其中值不仅具有意义，而且作为 Python 对象也非常有用。

+   一个类是枚举本身提供了一条重要的信息——这是上述所有替代方案都没有提供的信息：*这是一个特定类型的枚举*。例如，`DayOfWeek`枚举表明星期几是从 1 到 7 计数的，可以用整数值表示。虽然一些替代方案也传达了类似的信息，但枚举类型以最清晰的形式这样做——这正是它被设计来做的。

+   你可以通过`isinstance(value, DayOfWeek)`来检查一个特定的值是否具有`DayOfWeek`类型。

+   枚举有助于防止错误，因为枚举成员的数量是受限的。你不能使用除了在类定义中定义的值之外的任何值。正因为如此，用户不能传递一个未在类型（类）定义中定义的值而不引发错误。

+   当枚举作为整数存储时，它们可以使代码更高效——可能和整数本身一样高效，但更清晰。然而，如上所述，值也可以是其他对象，在这种情况下，每个成员将保持自己的对象。很快我们就会看到，这可以非常有帮助。

总结来说，枚举可以使代码更易读、可维护、高效，并且容易出错。

## 在 Python 中使用枚举

如上所示，创建 Python 枚举类很简单，其定义非常信息丰富（或者更确切地说，*可以*，这取决于如何定义）。使用枚举类也很简单：

```py
>>> DayOfWeek.TUESDAY
<DayOfWeek.TUESDAY: 2>
>>> day = DayOfWeek.TUESDAY
>>> day.name
'TUESDAY'
>>> day.value
2
```

枚举的一个优点是它们有一个内置的可能值的检查器：

```py
>>> DayOfWeek.TUESDAI
Traceback (most recent call last):
  ...
AttributeError: TUESDAI
```

因此，你不需要担心不正确的值。如果用户提供了一个不正确的值，代码将引发异常。所以，没有必要实现额外的运行时检查：它已经存在了。

让我们看看此类实例具有哪些属性：

```py
>>> dir(day)
['FRIDAY', 'MONDAY', 'SATURDAY', 'SUNDAY',
 'THURSDAY', 'TUESDAY', 'WEDNESDAY',
 '__class__', '__doc__', '__eq__', '__hash__',
 '__module__', 'name', 'value']
```

在这些属性中，我们通常使用值（在我们的例子中是星期几的名称）以及`name`和`value`，我们已经在上面使用过。然而，我们也应该查看类的属性（而不是其值）本身：

```py
>>> dir(DayOfWeek)
['FRIDAY', 'MONDAY', 'SATURDAY', 'SUNDAY', 'THURSDAY',
 'TUESDAY', 'WEDNESDAY', '__class__', '__contains__',
 '__doc__', '__getitem__', '__init_subclass__',
 '__iter__', '__len__', '__members__', '__module__',
 '__name__', '__qualname__']
```

这些并不是 Python 枚举的所有属性，但都是从用户角度出发最重要的属性。我在以下文章中讨论了这一点：

> [**别让 Python 的 dir()函数欺骗你！**](https://towardsdatascience.com/dont-let-the-python-dir-function-trick-you-3c42abbdb4d9)

你会看到，继承自`enum.Enum`类的类以及此类成员具有比`dir()`函数显示的更多属性。我们在这里不会详细分析这些属性，因为这种知识对于你在日常 Python 编码中使用枚举是不必要的。然而，我鼓励你进行这种分析，特别是如果你对枚举的复杂性感兴趣。

让我们考虑我们枚举类`DayOfWeek`的几个特性。正是这些特性使得 Python 枚举非常有用，帮助人们编写可读性和简洁性强的代码。

首先，这个类是可迭代的：

```py
>>> for day in DayOfWeek: print(day)
DayOfWeek.MONDAY
DayOfWeek.TUESDAY
DayOfWeek.WEDNESDAY
DayOfWeek.THURSDAY
DayOfWeek.FRIDAY
DayOfWeek.SATURDAY
DayOfWeek.SUNDAY
```

该类允许你通过字符串（例如，`"SUNDAY"`）使用括号（类似于字典的情况）访问值，这是一种在各种情况下都可能很有用的方法：

```py
>>> DayOfWeek["SUNDAY"]
<DayOfWeek.SUNDAY: 7>
>>> DayOfWeek["SUNDAI"]
Traceback (most recent call last):
  ...
KeyError: 'SUNDAI'
```

这将使你能够找到字符串是否表示了类的其中一个名称。你可以处理这个异常：

```py
>>> day = "SUNDAI"
>>> try:
...     DayOfWeek[day]
... except KeyError:
...     print(f"Incorrect day: {day}")
Incorrect day: SUNDAI
```

此外，我们的枚举类有一个内置方法，可以简化这样的验证。它实现了 `.__contains__()` 方法，因此我们可以使用 `in` 关键字来检查成员资格：

```py
>>> DayOfWeek.SUNDAY in DayOfWeek
True
>>> "SUNDAY" in DayOfWeek.__members__
True
>>> "SUNDAI" in DayOfWeek.__members__
False
```

然而，我们不能直接使用 `in` 关键字来检查值（在我们的例子中，这些是表示一周中天顺序的从 1 到 7 的整数）。我们可以间接地这样做，例如以下方式：

```py
>>> any(day.value == 7 for day in DayOfWeek)
True
```

这看起来并不像是最好的代码，但有时你可能希望使用它。你可以创建一个函数来帮助你完成这个任务：

```py
>>> def is_value_day(v):
...     return any(day.value == v for day in DayOfWeek)
>>> is_value_day(7)
True
>>> is_value_day(8)
False
```

由于这个函数与类直接相关，你可以将其作为类方法：

```py
class DayOfWeek(Enum):
    MONDAY = 1
    TUESDAY = 2
    WEDNESDAY = 3
    THURSDAY = 4
    FRIDAY = 5
    SATURDAY = 6
    SUNDAY = 7

    @classmethod
    def is_value_day(cls, v: int) -> bool:
        return any(day.value == v for day in cls)
```

让我们看看这个方法是如何工作的：

```py
>>> DayOfWeek.is_value_day(7)
True
>>> DayOfWeek.is_value_day(8) 
False
```

在`DayOfWeek`类中，我们使用了从 1 到 7 的值来表示星期几，但有时你可能更喜欢使用无序的值。这样做没有问题：

```py
class Options(Enum):
    ESCAPE = -1
    IGNORE = 0
    GETIN = 1
    COMMENT = 2
    QUESTION = 3
```

更重要的是，你可以使用非整数值：

```py
class Option(Enum):
    ESCAPE = "Esc"
    IGNORE = None
    GETIN = "Enter"
    COMMENT = "Ctrl+C"
    QUESTION = "Ctrl+Shift+Q"
```

让我们看看这个枚举类的实例比较是如何工作的：

```py
>>> from enum import Enum
>>> class Option(Enum):
...     ESCAPE = "Esc"
...     IGNORE = None
...     GETIN = "Enter"
...     COMMENT = "Ctrl+C"
...     QUESTION = "Ctrl+Shift+Q"
>>> option = Option.ESCAPE
>>> option
<Option.ESCAPE: 'Esc'>
>>> option == Option.ESCPAE
True
>>> option == Option["ESCAPE"]
True
>>> op = "Esc"
>>> any(o.value == op for o in Option)
True
>>> option == op
False
```

但：

```py
>>> option == Option[op]
Traceback (most recent call last):
  ...
KeyError: 'Esc'
```

有时，我们可能希望最后一个比较为真——换句话说，我们可能希望在比较中使用名称。然后，`op`（即 `Option.ESCAPE`）在与另一个 `Option.ESCAPE`、`"ESCAPE"` 以及 `"Esc"` 进行比较时都会返回 `True`。

当代码使用大量的字符串值而不是类的选项名称时，这可能很有用。正如我们在上面的代码块中所看到的，`enum.Enum` 实例的默认（内置）比较并不是使用它们的值，而是使用名称（如上代码块中重复所示）：

```py
>>> option == Option.COMMENT
True
>>> option == Option["COMMENT"]
True
```

为了实现这种比较行为，我们可以实现我们的自定义比较方法，使这种比较更简单。更好的是，我们可以重载默认的 `.__eq__()` 方法。以下是一个这样的实现示例：

```py
from enum import Enum
from typing import Any, Union

class Option(Enum):
    ESCAPE = "Esc"
    IGNORE = "None"
    GETIN = "Enter"
    COMMENT = "Ctrl+C"
    QUESTION = "Ctrl+Shift+Q"

    def __eq__(self, other: Any) -> bool:
        if isinstance(other, Option):
            return self.name == other.name
        if isinstance(other, str):
            return self.value == other
        return False
```

与之前不同，`Option.IGNORE` 的值是一个字符串，而不是 `None`。这是为了使比较更简单、更自然——否则，`Duplicate.IGNORE` 可能会等于一个 `None` 值，而不是一种不自然的行为。

该类通过了 `[mypy](https://mypy-lang.org/)` 静态检查。让我们看看这个 `.__eq__()` 方法是如何工作的：

```py
>>> option1 = Option.ESCAPE
>>> option1 == 1
False
>>> option1 == Option
False
>>> option1 == Option.ESCAPE
True
>>> option1 == Option["ESCAPE"]
True
>>> option1 == "Esc"
True
>>> option1 == "ESCAPE"
False
```

正如我们在前面的例子中所看到的，那个我们使用内置的 `.__eq__()` 方法比较 `Option` 值的例子，新的实现使得这些比较工作方式不同——之前两个比较都是负的，这次其中一个比较竟然是正确的：

```py
>>> option1 == "Esc"
True
>>> option1 == "ESCAPE"
False
```

*练习*：思考如果我们将 `.__eq__()` 方法改为以下内容，类会如何表现：

```py
def __eq__(self, other: Any) -> bool:
    if isinstance(other, Option):
        return self.name == other.name
    if isinstance(other, str):
        try:
            cond = Option[other] in Option
        except KeyError:
            cond = False
        return self.value == other or cond
    return False
```

既然我们知道我们可以将枚举类的值与字符串进行比较，也知道如何这样做——让我们思考一下是否应该这样做。也就是说，您是否应该重载 `.__eq__()` 方法来改变类值比较的行为？

这是一个非常合理的问题。通常，您应该避免为内置类如 `enum.Enum` 重载内置方法——因为基于内置方法的代码行为与基于自定义方法的代码不同。通常，重载对象不仅可能令人困惑，而且可能相当危险。您可以在以下文章中了解更多信息：

> [**Python 中的覆盖：棘手。危险。强大**](https://towardsdatascience.com/overwriting-in-python-tricky-dangerous-powerful-04b12a9b1a7e)

一方面，在某些用例中这可能非常有用，但另一方面，这样的代码可能对其他开发者来说显得困惑。因此，只有在您确信这会有帮助，并且代码不会令人困惑（或者至少不会太令人困惑）的情况下，才这样做。如果最终您决定这样做，请清楚地记录下来，最好使用令人信服的例子（使用 `doctest` 测试）。

我们已经涵盖了 Python 枚举的基础知识，还有一些更多内容。这应该足以让您开始使用这个工具。不要因为使用枚举类一两次就气馁。枚举相当具体，因此您可能需要花一些时间来欣赏它们。这将是一段值得的时间——一旦您掌握了枚举的概念，您就会享受使用它们。

虽然 Python 枚举还有很多其他内容，但我们在这里就结束了。与其深入挖掘，不如我想向您展示一个来自数据科学领域用例。我将向您展示枚举的一个实际例子，但我们也会将这个类与其他一些替代方案进行基准测试。我相当确信你们中的一些人已经开始思考枚举类型是否性能良好——让我们来验证这一点。

## Python 枚举的性能

并非所有 Python 枚举都性能良好。实际上，有些可能相当慢。这将取决于各种因素，但主要因素是它们的实现方式。在这篇文章中，我想向您展示枚举可以帮助实现非常高效且可读的代码——但您需要知道如何做到这一点（例如，要实现哪种枚举，如何实现与枚举相关的代码，等等）。

因此，枚举类的可读性与其实现相关——但性能并不如此。当性能很重要时，我们的任务是优化枚举类。本节展示了如何实现这一点的示例。

> 枚举类的可读性与其实现相关——但性能并不如此。

### 问题

让我们从问题的描述开始。我们想要实现一个类，该类将协调运行一个选定的预测模型，针对一个数据框（`df: pd.DataFrame`）和预测范围，即我们想要创建预测的周期数（`horizon: int`）；此外，用户还需要提供传递给模型的额外参数（`params: dict[str, Any]`）。

假设运行这样的模型意味着运行一个实现以下[接口](https://towardsdatascience.com/function-interfaces-in-python-4846ede71cd9)的函数：

```py
from typing import Any, Callable
import pandas as pd

ModelFunc = Callable[
    [pd.DataFrame, int, dict[str, Any]],
    pd.DataFrame
]
```

这个接口意味着以下功能：

+   接受以下参数：一个包含训练、验证和测试数据的 Pandas 数据框（将由函数分割），一个表示预测范围的整数值，以及一个包含任何数量额外参数的字典（任何类型），供模型使用；

+   返回一个包含预测的 Pandas 数据框。

我们将使用这个接口，而不会深入到模型的实现细节。这意味着任何实现这个接口的功能都可以在这里使用。我们将使用以下五个预测模型的函数模拟：

```py
# Moving average
def run_moving_average(
    df: pd.DataFrame,
    horizon: int,
    params: dict[str, Any]
) -> pd.DataFrame:
    return pd.DataFrame()

# Exponential smoothing
def run_exponential_smoothing(
    df: pd.DataFrame,
    horizon: int,
    params: dict[str, Any]
) -> pd.DataFrame:
    return pd.DataFrame()

# ARIMA
def run_ARIMA(
    df: pd.DataFrame,
    horizon: int,
    params: dict[str, Any]
) -> pd.DataFrame:
    return pd.DataFrame()

# TBATS
def run_TBATS(
    df: pd.DataFrame,
    horizon: int,
    params: dict[str, Any]
) -> pd.DataFrame:
    return pd.DataFrame()

# Prophet
def run_prophet(
    df: pd.DataFrame,
    horizon: int,
    params: dict[str, Any]
) -> pd.DataFrame:
    return pd.DataFrame()
```

由于这些函数实际上为空（它们只是返回一个空的 Pandas 数据框），在任何基准测试中，它们只会引入最小的开销。这样，在比较不同实现的概念时，我们将主要比较实现本身使用的开销。

### 基于字符串和 `typing.Literal` 的实现

在我们的第一个实现中，我们将使用模型的字符串表示（例如，`ARIMA` 将表示 ARIMA 模型）以及 `typing.Literal` 类型，它创建一个接受多个不同值的类型。您可以在这里了解相关信息：

> [**使用字面量进行 Python 类型提示**](https://towardsdatascience.com/python-type-hinting-with-literal-03c60ce42750)

在我们的案例中，我们将使用它来创建具有模型名称的 `ModelChoice` 字面量类型：

```py
from typing import Any, Callable, Literal

ModelChoice = Literal[
    "moving_average",
    "exponential_smoothing",
    "ARIMA",
    "TBATS",
    "Prophet"
]
```

（我们将在稍后使用从 `typing` 导入的其他对象。）用户将提供这些值之一，以便让应用程序知道它应该使用哪个模型。让我们创建负责这个的类：

```py
class ModelString:
    function_map: dict[ModelChoice, ModelFunc] = {
        "moving_average": run_moving_average,
        "exponential_smoothing": run_exponential_smoothing,
        "ARIMA": run_ARIMA,
        "TBATS": run_TBATS,
        "Prophet": run_prophet,
    }

    def __init__(
        self,
        model_name: ModelChoice
    ) -> None:
        if model_name not in self.function_map:
            raise NotImplementedError(
                f"Not implemented model: {model_name}"
            )
        self.model = self.function_map[model_name]
        self.model_name = model_name

    def run(
        self,
        df: pd.DataFrame,
        horizon: int,
        params: dict
    ) -> Any:
        return self.model(df, horizon, params)

    def __str__(self) -> str:
        return f"Instance of {self.model_name} model"
```

**警告**：请注意，我在这里使用带有后缀的类名（在这里，`ModelString` 中的 "String"）。我们需要这样做以区分两种类型的模型（基于字符串和枚举），但在生产代码中通常不会这样做；通常，`Model` 就足够了。

让我们分析这段代码：

+   *Instantiation*: 类的实例仅使用一个参数：`model_name`。提供的 `model_name` 值会被验证，以检查它是否是预期的选择之一，这些选择是从 `function_map` 字典中检索的，它是 `ModelString` 类的一个属性。我们可以使用 `get_args(ModelString)` 来代替，但会慢得多。当 `model_name` 不可识别时，会引发 `NotImplementedError`。对应所选模型的函数被分配给 `model` 属性。

+   *The* `.run()` *method*: 它调用保存在 `.model` 属性下的函数。请注意，这种方式，这个属性变成了 `ModelString` 类的静态方法（我们稍后会回到这一点）。

+   *The* `.__str__()` *method*: 它的定义是好的，否则类的实例将会有非信息性的字符串表示。这个方法是我们创建 `.model_name` 属性的原因，这也是为什么定义这个方法会增加实例化的一些开销，因为需要创建 `.model_name` 属性。

如上所述，`model` 成为一个静态方法，它调用相应的函数。如果你这样想，你会发现……我们实际上根本不需要 `.run()` 方法！让我们以下面的方式重新定义这个类：

```py
class ModelStringSimpler:
    function_map: dict[ModelChoice, ModelFunc] = {
        "moving_average": run_moving_average,
        "exponential_smoothing": run_exponential_smoothing,
        "ARIMA": run_ARIMA,
        "TBATS": run_TBATS,
        "Prophet": run_prophet,
    }

    def __init__(
        self,
        model_name: ModelChoice
    ) -> None:
        if model_name not in self.function_map:
            raise NotImplementedError(
                f"Not implemented model: {model_name}"
            )
        self.run: ModelFunc = self.function_map[model_name]
        self.model_name = model_name

    def __str__(self) -> str:
        return f"Instance of {self.model_name} model"
```

这两个定义并不等价，尽管两个类都会提供完全相同的结果。后者会稍微快一些，因为它没有通过 `.run()` 方法调用 `self.function_map[model_name]` 的额外开销。相反，它直接调用相应的函数（`self.function_map[model_name]`），这得益于保持同名属性 `.run`。我们很快将对这两种方法进行基准测试。

注意，我们可以为这些类使用 `__slots__`，因为它们的属性是可以固定的：我们不需要允许用户向类的实例添加新属性。

### 基于枚举的实现

让我们使用枚举来定义相应的类。它可能看起来像这样：

```py
class ModelEnum(Enum):
    MOVING_AVERAGE = 0
    EXPONENTIAL_SMOOTHING = 1
    ARIMA = 2
    TBATS = 3
    PROPHET = 4

    def run(
        self,
        df: pd.DataFrame,
        horizon: int,
        params: dict[str, Any]
    ) -> pd.DataFrame:
        return [
            run_moving_average,
            run_exponential_smoothing,
            run_ARIMA,
            run_TBATS,
            run_prophet,
        ]self.value
```

让我们分析这个类：

+   *Instantiation*: 当你创建类的值时，会创建类的实例，例如，`model = ModelEnum.PROPHET`。与常规类不同，我们无法使用类属性或额外的实例属性，因此我们将所有所需信息都保存在 `.run()` 方法中。

+   *The* `.run()` *方法*：这是一个常规的实例方法，它调用相应的函数。我决定使用一个列表并通过索引获取它的元素，这个索引对应于类定义中的模型值。这就是为什么你必须在这里使用从 0 开始并递增 1 的值。你也可以使用一个字典并使用模型的名称（例如，`"PROPHET"`），但这可能会更慢。请注意，与上面基于字符串的类的情况不同，每次我们调用该方法时，我们都需要获取相应的函数。这意味着当我们多次调用此模型时，会有额外的开销——在基于字符串的类中，`.run` 静态方法不需要这样做，因此它没有这种开销。

+   *没有实现* `.__str__()` *方法*：我们不需要这样做，因为枚举有自己的 `.__str__()` 和 `.__repr__()` 默认实现，并且它们对我们的目的来说已经足够了。你将得到 `'ModelEnum.PROPHET'` 或 `'<ModelEnum.PROPHET: 4>'`，分别。

在上述定义中，我们遵循了我们用于基于字符串的类的类似约定。但是枚举比这更强大。让我展示我在日常工作中如何定义这样的类。

首先，请注意我们使用了典型的枚举方法，即我们为每个模型使用了整数值。实际上，我们可以使用 *任何* 值，而不仅仅是整数。在我们的情况下，我们可以通过这样做来大大简化类：

```py
class ModelEnumSimple(Enum):
    MOVING_AVERAGE = run_moving_average
    EXPONENTIAL_SMOOTHING = run_exponential_smoothing
    ARIMA = run_ARIMA
    TBATS = run_TBATS
    PROPHET = run_prophet
```

你不会同意这是四个定义中最简单的一个吗？一切都很清晰，每个模型名称与其对应函数之间的联系也一目了然。

### 类的执行情况

我们将使用一些模拟值作为必需的参数：

```py
 >>> df = pd.DataFrame()
>>> h = 10
>>> params = {}
```

让我们看看这四个类是否以相同的方式工作：

```py
>>> ModelString("Prophet").run(df, h, params)
pandas.core.frame.DataFrame
>>> ModelStringSimple("Prophet").run(df, h, params)
pandas.core.frame.DataFrame
>>> ModelEnum.PROPHET.run(df, h, params)
pandas.core.frame.DataFrame
>>> ModelEnumSimple.PROPHET(df, h, params)
pandas.core.frame.DataFrame
```

这确实是我们预期的结果。请注意，对 `ModelEnumSimple` 类的调用是最简单和最短的（忽略类的名称）。

在最后一个类中，还有一件我喜欢的事情：它的默认 `repr` 表示形式。让我们看看这四个类各自有什么表示形式：

```py
>>> ModelString("Prophet")
<__main__.ModelString at 0x1cf91584890>
>>> ModelStringSimple("Prophet")
<__main__.ModelStringSimple at 0x1cf90514950>
>>> ModelEnum.PROPHET
<ModelEnum.PROPHET: 4>
>>> ModelEnumSimple.PROPHET
<function __main__.run_prophet(df: pandas.core.frame.DataFrame, horizon: int, params: dict[str, typing.Any]) -> pandas.core.frame.DataFrame>
```

为了展示这一点，我没有为任何类重载 `.__repr__()` 方法，所以这些都是默认的。这表明 `enum.Enum` 为其实例提供了非常有用的默认字符串表示，使用 `.__str__()` 和 `.__repr__()`。你可以在以下文章中了解更多关于这两个方法的信息：

> [**Python OPP，以及为什么 repr()和 str()很重要**](https://towardsdatascience.com/python-opp-and-why-repr-and-str-matter-1cff584328f4)

在我看来，`ModelEnumSimple` 类无疑是我们在四个实现中实现的最简单和最简洁的——我希望你会同意。在下一节中，我们将基准测试这四个模型。

## 基准测试

在这里，我们将在这两个上下文中基准测试这四个实现：实例化和运行一个模型。如果你想了解更多关于在 Python 中基准测试执行时间的信息，欢迎阅读以下两篇文章：

> [**使用 timeit 对 Python 代码进行基准测试**](https://towardsdatascience.com/benchmarking-python-code-with-timeit-80827e131e48)
> 
> [**以简单方式基准测试 Python 函数：perftester**](https://towardsdatascience.com/benchmarking-python-functions-the-easy-way-perftester-77f75596bc81)

在这篇文章中，我将使用 [IPython](https://ipython.org/) 的 `timeit` 魔法函数进行基准测试。

在基准测试期间，我将加载一个包含四个类定义的模块，以及以下作为参数使用的模拟对象：

```py
df = pd.DataFrame()
h = 10
params = {}
```

这些值根本不重要，因为，正如我们所知，这些函数什么都不做——它们接受三个参数（我们将使用上述的 `df`、`h` 和 `params` 的值）并返回一个空的数据框。这样，我们将测量通过四个类调用模型的开销——这正是我们想要基准测试的内容。在所有基准测试中，我们将使用 [Prophet 模型](https://facebook.github.io/prophet/)，尽管使用哪个模型没有区别。

我将在 Windows 10 Pro 机器上运行基准测试（4 个逻辑核心和 8 个物理核心，32 GB 内存），在 Visual Studio Code 中的 PowerShell 终端运行的 IPython 控制台中，使用 Python 3.11.6。

让我们从比较创建每个类实例所需的时间开始。我们将使用相对较多的运行次数，即 20 次实验重复，每次创建 2000 万个实例（一个接一个，每个后续实例覆盖前一个实例）。以下是结果：

![四个类的实例化基准。作者截图](img/e3e097ef4eaade417e83f9f5196eb056.png)

四个类的实例化基准。作者截图

两个枚举类在实例化方面肯定更快——大约快三倍。我们可以假设 `ModelEnum` 和 `ModelEnumSimple` 之间没有差异，尽管由于前者包含 `.run()` 方法定义，可能会有一些非常小的开销。`ModelString` 和 `ModelStringSimple` 之间的差异也可以忽略不计。

现在，让我们看看四个模型在调用相应函数的开销时间方面的比较（在我们的实验中，选择模型 Prophet）：

![从四个类中调用模型的基准。作者截图](img/01461c0fa2cc59831ab2cc303beaa9c1.png)

从四个类中调用模型的基准。作者截图

这次，我们可以看到 `ModelStringSimple` 模型比 `ModelString` 快，这是我们预期的。事实上，这正是我们定义更简单模型类的原因。

有趣的是，当调用其 `.run()` 方法时，`ModelEnum` 类比这两个类要慢。虽然它与 `ModelSimple` 之间的差异相当微小，但 `ModelStringSimple` 的速度提升是显而易见的。如果不是因为 `ModelEnumSimple` 类，我们可能会认为枚举类实际上更慢。

但这正是`ModelEnumSimple`展示其实力的地方。我们决定这是最简单和最简洁的类，现在我们也看到它也是最快速的！使用这个类调用模型函数比使用`ModelStringSimple`快两倍多，比使用剩下的两个类快 2.6 倍以上。

因此，很明显，在四个类中，它具有最简单和最简洁的定义，即`ModelEnumSimple`，它也是最快速的一个。与其他类相比，它似乎没有缺点。在这个练习中，这个类将是我的首选。当然，我们定义了一个简单的类，有时你可能需要在这样的类中实现更多方法。你应该根据需求设计你的工具，因此在这种情况下，一个自定义类可能比枚举更好选择。

当然，我们谈论的是数据科学和预测，运行预测模型可能需要相当长的时间。在这种情况下，我们观察到的这些小差异，以纳秒计算，可能非常小，通常可以忽略。然而，有时我们可以实现一个枚举类，它被频繁使用，其开销时间可以帮助我们节省相当多的时间——所以不要假设这些小差异总是可以忽略的。它们通常可以忽略，但这并不意味着它们总是可以忽略的。

## 结论

在上述章节中，我明确指出`ModelEnumSimple`类是我会选择的一个，这得益于它的优点以及实际上几乎没有缺点（假设这个类是在正确的上下文中使用的）。因此，让我们总结一下它的优点：

1.  *简洁性和可读性*。`ModelEnumSimple`类将类成员的名称（即`ModelEnumSimple.ARIMA`或`ModelEnumSimple.PROPHET`）直接映射到其对应的函数，这些名称代表预测模型。这是一个非常易于阅读的方法，因为它清楚地显示了哪个函数对应哪个模型，而不需要额外的逻辑或结构，这是其他三个类的定义所必须使用的。

1.  *易用性*。使用枚举类（无论是`ModelEnum`还是`ModelEnumSimple`）进行函数映射可以防止由于字符串字面量中的拼写错误而导致的可能错误，这在基于字符串的类（`ModelString`和`ModelStringSimple`）中更为常见。枚举值可以很容易地通过 IDE 和/或运行时进行检查，这降低了输入（或任何其他，无论如何）错误的几率。

1.  *性能*。`ModelEnumSimple`直接将枚举映射到相应的函数，这显著提高了性能。访问枚举成员通常比在字典中查找键更快，这是因为枚举成员在编译时解析为其对应的值，而字典键是在运行时解析的。

1.  *易出错*：`ModelEnumSimple`更不容易出错。枚举强制用户只能从一组有限的值中选择，这减少了由于无效输入导致的运行时错误。这与基于字符串的方法形成对比，在基于字符串的方法中，键入错误的字符串键可能会导致键错误或需要额外的错误处理。

总体来说，`ModelEnumSimple`类结合了清晰代码、性能效率和错误减少的优势。这些品质使其成为一个稳健的选择，尤其是在性能至关重要且需要最小化指定模型类型错误的情况下。

注意，当你需要从执行时间（以及内存方面）优化代码时，你应该首先对代码进行性能分析，然后再实现代码优化。然而，如果你可以使用一种既能产生最可读的代码，同时又有较小开销时间的方法，为什么还要考虑使用不同的方法呢？这就像是把所有优势都集中在一个地方——而这个地方是基于`enum.Enum`的类。

记住，然而，实现方式很重要。我之所以展示了`ModelEnum`和`ModelEnumSimple`这两个类，是有原因的。我想向你展示，仅仅使用枚举类是不够的。如果你想让它成为一个可读性强的类，并最小化使用它的开销时间，你需要注意实现方式。这不仅是因为运行时开销，还常常主要是因为可读性。比较这两个枚举类：`ModelEnumSimple`不仅更短，而且可读性也更强。每个模型与其功能之间的联系是清晰的——这在我们不能说的`ModelEnum`中，它使用了一个通过模型值索引这些功能的列表。这是一个更不直观的方法。

* * *

我们已经涵盖了 Python 枚举的基础知识。这个话题还有更多内容，你可以在官方 Python 文档中了解更多：

> [**枚举 – 枚举支持**](https://docs.python.org/3/library/enum.html)

你会找到一些额外的有趣工具，例如`StrEnum`类；`IntEnum`类；枚举标志（`enum.Flag`）；`auto()`函数；`[enum.property](https://docs.python.org/3/library/enum.html#enum.property)`，一个专门用于枚举的属性装饰器，以及更多。由于这些是更高级的枚举工具，我们将在专门的文章中讨论它们。

我希望我已经说服你使用 Python 枚举——或者至少尝试一下。它们的定义可以比任何其他方法都简单，这也是我非常喜欢枚举的原因。一旦你学会了如何使用它们——这篇文章的知识应该足够了——你就会发现枚举直观、简单且可读。

## 脚注

¹ 我们在这里并没有涵盖相当多的枚举主题。通过使用`enum.IntEnum`类，`ModelEnum`类也可以得到显著的改进，其值像整数一样工作。因此，我们就不必通过`self.value`来获取成员的值，因为`self`就足够了。我们将在后续关于 Python 枚举的文章中介绍`IntEnum`枚举，所以在这篇文章中我们没有讨论这种方法。
