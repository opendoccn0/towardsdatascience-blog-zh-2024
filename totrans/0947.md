# Python 中的递归揭秘

> 原文：[`towardsdatascience.com/recursion-in-python-demystified-d3b3b28ba121`](https://towardsdatascience.com/recursion-in-python-demystified-d3b3b28ba121)

### PYTHON 编程

![图片由 Nareeta Martin 在 Unsplash 提供](img/df679053a181f0ae37dc03d5483cb29d.png)

图片由[Nareeta Martin](https://unsplash.com/@splashabout?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供。

简而言之，递归函数是一个调用自身的函数。

这听起来可能很简单，但如果你尝试了解更多，你可能会发现对递归的解释并不那么简单。这是因为上面递归的随意定义并没有深入细节，要完全理解递归是如何工作的，你需要知道比这个简单句子传达的更多内容：

> 递归函数是一个调用自身的函数。

例如，查看[Wikipedia](https://en.wikipedia.org/wiki/Recursion_(computer_science))。其中充满了技术术语，解释远非简单，尤其是对于没有 IT 或数学相关教育的初学者来说。很难想象一个初学者仅根据这样的解释尝试实现自己的递归函数。

尽管一些递归函数乍一看可能很简单，但尝试实现你的第一个递归逻辑可能会非常困难。这可能是一项艰巨的任务，因为需要改变对问题的思考方式。

大多数数据科学家将编程任务视为一系列较小的步骤，最终达到解决方案。因为我们习惯了[迭代](https://en.wikipedia.org/wiki/Iteration)，所以我们可能会对这些两种完全不同的逻辑感到困惑：[迭代和递归](https://en.wikipedia.org/wiki/Recursion_(computer_science)#Recursion_versus_iteration)。

在这篇文章中，我想证明递归不必像它看起来那样令人畏惧。它不是要深入探讨递归的技术细节。相反，我将专注于递归的基本应用，突出它在某些任务中的实用价值。理解这种逻辑是有益的——特别是对于需要处理各种商业和计算逻辑的数据科学家来说——坦白说，你可以在不了解其所有技术复杂性的情况下使用递归。

我们将分析三个简单的递归函数：一个代表所谓的扁平递归模式，另外两个代表嵌套递归模式。其中之一可能是最常用的递归示例，即计算一个数的阶乘。然而，我认为另外两个可以帮助更好地理解递归——事实上，我写这篇文章是因为我想分享这两个函数，我认为它们在学习递归时特别有用。

下次你想或需要实现一个递归函数时，你可以回想这三个例子，希望它们能帮到你。当然，我无法保证你在阅读这篇文章后不会遇到任何关于递归的问题，因为对于尚未使用这种逻辑的人来说，这是一个相对复杂的概念，他们通常会使用大量的迭代。但是，从小步骤开始理解递归的旅程是好的，这篇文章可以成为你的第一步。

## 你是否应该了解递归？

这可能是最关键的问题。有些人认为递归是编码面试的一个很好的主题。正如卡洛斯·布朗在他的关于 Python 中递归的文章[《Python 中的递归：探索》](https://towardsdatascience.com/recursion-in-python-an-exploration-bfaa452d3260)中写道，

> 也许你是对的，递归只有在编码面试中才有用，否则就把它忘了吧。

为了通过学习递归提高在编码面试中的机会，这实际上并不是一个坏主意：如果在编程面试中因为缺乏这种知识而失败，那将是件令人难过的事情。一个不了解递归如何工作的数据科学家？这多么尴尬...

卡洛斯补充道，

> 然而，我认为学习不同的编程范式以及它们解析问题的方法最终会使你成为一个更好的数据科学家/程序员。学习一种新的范式会让你接触到新的思维方式以及不同的代码结构方式。

这一点确实如此。数据科学家处理数据，他们经常处理代表各种逻辑的算法——而且你非常幸运，永远不需要考虑递归任务。此外，我很难想象一个高级数据科学家不知道递归是什么以及它是如何工作的。

话虽如此，递归在比编码面试更多的情况下可能是有用的。有时递归任务可能非常简单，有时可能相当复杂。当它们很简单时，实现它们应该相对容易——而且生成的代码通常非常优雅。写一段优雅的代码不是很好吗？但是，当一个递归任务非常复杂时，也许花时间去思考如何将其逻辑转换为迭代会更好。生成的实现通常不那么优雅，但它的性能可能会显著提高。

在我的编码实践中，我经常遇到与分析嵌套 Python 对象相关的递归任务。例如，这些是嵌套字典——今天，我们将分析两个这样的例子，它们都涉及嵌套字典。

我可以从我的 Python 经验中给你一个实际的例子。递归在实现`[rounder](https://github.com/nyggus/rounder)` Python 包中起着关键作用：

> [**rounder: 在复杂的 Python 对象中四舍五入数字**](https://towardsdatascience.com/rounder-rounding-numbers-in-complex-python-objects-e4b6f3b563f8)

我希望你在阅读这篇文章后，分析一下 `rounder` 包的代码。该包的 `round_object()` 函数（及其针对不同舍入类型的几个对应函数）的工作方式与我们将要使用的递归方式相似：它遍历整个 Python 对象以查找数值，并使用用户提供的规则进行舍入，忽略非数值对象。

`rounder` 包展示了存在一些情况下递归既自然又有用。这就是为什么了解递归的工作原理很重要——同样，了解如何实现它也很重要。谁知道呢，也许有一天你将从事一个本质上需要递归的任务？当我开始思考实现 `rounder` 时，这正是这种情况：递归是思考它所完成的任务的一种自然方式。难道你不想为这种情形做好准备吗？

## 实现

### 扁平递归

下面，你将找到一个非常简单的递归函数。首先，我们将分析我们要完成的任务及其实现代码，然后我们将讨论解决方案。

想象一个 `dict[str, str]` 字典。它可以像这样：

```py
d = {
    "first": "This is the first sentence. Hello!",
    "second": "This is the second sentence."
              " The mid sentence.",
    "third": "And this is the third and the last"
             " sentence. Good bye!",
}
```

我们想要编写一个函数，用于分析给定键的值，因此用户需要提供该键（例如，`"first"`）。然而，当用户没有提供键时，我们希望函数分析字典中所有键的值。

字符串分析将很简单，这样函数就不会因为与我们的递归讨论无关的事情而过于复杂。因此，分析将只包括三个元素：

+   字符串的长度

+   字符串中唯一单词的数量

+   字符串中的空格数

这是执行此任务的函数：

```py
import re

def summarize_flat(dict[str, str], key=None) -> None:
    if key is None:
        for k in d.keys(): # Flag 1
            print(f"'{k}'")
            summarize_flat(d, k)
        return
    # Flag 2
    n_whitespaces = len(re.findall(r's', d[key]))
    print(
        f"  length      : {len(d[key])}",
        f"  unique words: {len(set(d[key]))}",
        f"  whitespaces : {n_whitespaces}",
        sep="n"
    )
```

我通常会把这个函数命名为 `summarize`，但我们需要区分这个代表扁平递归模式的函数，以及我们稍后将要分析的、代表嵌套递归模式的那个函数。

首先，让我们用这个函数处理 `"first"` 键：

```py
>>> summarize_flat(d, "first")
  length      : 34
  unique words: 16
  whitespaces : 5
```

现在对于所有键：

```py
>>> summarize_flat(d)
'first'
  length      : 34
  unique words: 16
  whitespaces : 5
'second'
  length      : 46
  unique words: 13
  whitespaces : 7
'third'
  length      : 54
  unique words: 19
  whitespaces : 10
```

注意：

1.  函数接受两个参数：一个字典 `d`（必需）和 `key`（可选，可以是字符串或 `None`）。

1.  如果 `key` 是 `None`，则函数不带特定键调用。在这种情况下，它遍历字典中的所有键，使用 `d.keys()`（标记 1）。对于每个键，函数打印键，然后以键作为新的 `key` 参数递归调用自身：`summarize_flat(d, key)`。

1.  如果 `key` 不是 `None`，则函数使用用户提供的键调用（标记 2）。它打印出对存储在 `d[key]` 中的字符串的分析结果。分析包括字符串的长度、字符串中的唯一单词数量以及字符串中的空格字符数量。

大多数递归函数都有其自己的特定性，这是由函数要执行的任务决定的。`summarize_flat()`函数的特定性如下。当你提供`key`，比如`summarize_flat(d, "mykey")`不会以递归的方式工作。它只是分析`d["mykey"]`中保留的字符串。然而，当以`key=None`调用时，`summarize_flat(d)`以递归方式运行：在一个循环中，它对每个键调用自身，因此打印出每个键下保留的值的分析。因此，该函数遍历字典中的所有键，并对每个键递归调用自身。这种递归行为允许它打印出字典中所有值的分析。

这种设计有效地利用了一个单一的功能，消除了对`summarize_key()`和`summarize()`等单独函数的需求。调用前者相当于调用`summarize_flat(d, "mykey")`，而调用后者相当于调用`summarize_flat(d)`。后一个函数将遍历字典的键，并对每个键调用`summarize_key()`。

许多递归函数遵循不同的模式：它们会反复调用自身，直到满足所谓的基例（也称为停止条件）。在这样的递归函数中，基例作为递归的终止点。当这个条件满足时，函数停止调用自身，并开始将值返回到调用栈。这种设计称为嵌套递归。

我们的功能也是递归的，但它代表了一种略有不同的模式。这是因为当`summarize_flat()`函数以`key=None`被调用时，它会用`d`的所有键调用自身，但这些调用不再调用`summarize_flat()`。这就是为什么我们可以将这种递归称为扁平递归而不是嵌套递归。

### 嵌套递归

既然我们已经了解了扁平递归的工作原理，让我们考虑嵌套递归。它是一个更复杂的模式，因为函数的每个后续调用都可以再次调用自身，一次又一次，从而创建一个调用栈。让我用一个与上面类似的例子来展示这一点。

想象一下，字典`d`可以是嵌套的，这意味着它的键可以是字符串或字符串的字典，如下所示：

```py
d2 = {
    "first": {
        "1a": "This is the first sentence. ",
        "1b": "Hello!"},
    "second": "This is the second sentence. The mid sentence.",
    "third": {
        "3a": "And this is the third and the last sentence.",
        "3b": "Good bye!"},
}
```

注意，它不再是`dict[str, str]`了，因为后面的`str`可以是一个字典。为了为这个字典创建一个类型提示，我们需要一个递归类型：

```py
from typing import Union

NestedDict = dict[str, Union[str, 'NestedDict']]
```

`NestedDict`是一个嵌套字典，其中键是字符串，值是字符串或嵌套字典。这正是我们希望我们的递归函数可以与之一起工作的类型。

尽管如此，使用这种类型会使事情变得复杂。这是因为 Python 不允许你检查参数化泛型类型的实例，例如`NestedDict`。因此，为了检查一个对象是否具有此类型，我们无法仅使用`isinstance()`；相反，我们必须为此检查实现我们自己的函数——但这不会解决我们的问题。由于这是一个与递归无关的相当复杂的复杂问题，在这篇文章中，我将从嵌套递归函数中删除类型提示。我们将在另一天讨论这个问题。

在`d2`中，三个键中有两个是字典，一个是字符串。`summarize_flat()`函数会为此字典崩溃：

```py
>>> summarize_flat(d2)
'first'
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "<stdin>", line 5, in summarize_flat
  File "<stdin>", line 10, in summarize_flat
  File "/usr/lib/python3.12/re/__init__.py", line 217, in findall
    return _compile(pattern, flags).findall(string)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
TypeError: expected string or bytes-like object, got 'dict'
```

这是因为`summarize_flat()`被设计为仅与`dict[str, str]`字典一起工作。我们需要修改函数，使其能够与`NestedDictionary`字典一起工作，即以递归的方式嵌套：当它发现考虑的键（例如，`key`）的值是字符串时，它会分析它；但是当这个值是字典时，它会为`d[key]`调用自身。

这是没有类型提示的实现：

```py
def summarize_nested(d, key=None):
    if key is None:
        for k in d.keys():
            if isinstance(d[k], dict):
                print("n", f"'{k}' is a dict:", sep="")
                summarize_nested(d[k])
                print()
            else:
                print(f"'{k}'")
                summarize_nested(d, k)
        return
    if isinstance(d[key], dict):
        print(f"'{key}' is a dict:")
        summarize_nested(d[key])
        return
    whitespaces = len(re.findall(r's', d[key]))
    print(
        f"  length      : {len(d[key])}",
        f"  unique words: {len(set(d[key]))}",
        f"  whitespaces : {whitespaces}",
        sep="n"
    )
```

这不再那么简单了，对吧？让我们将函数分解成几个部分，并这样分析它。

1.  函数首先检查`key`是否为`None`（标志 1）。如果是，它遍历字典`d`中的所有键。对于每个键，如果相应的值是字典（标志 2），`summarize_nested()`会通知这一点，并递归地调用自身，传入嵌套字典（`d[key]`）。

1.  如果值不是字典而是字符串（标志 3），函数会打印键并调用`summarize_nested()`以`key`为参数，因此分析字符串并打印其结果。

1.  如果`key`不是`None`，函数会检查键`key`下的值是否是字典。如果是（标志 4），函数会打印一条关于此的消息，并递归地用嵌套字典（`d[key]`）调用自身。否则（标志 5）——也就是说，当`d[key]`是字符串时，函数会分析这个字符串：这是函数的基本情况。

再次强调，这是一个嵌套递归模式，意味着如果函数在键`key`下找到一个值，它会为`d[key]`调用自身。如果`d[key]`是字符串，函数会分析它；如果是字典，函数会再次为这个字典调用自身。

在上面，我们只有一层嵌套，但无论是`d`还是嵌套在内的字典，也可以进行嵌套，以此类推。让我们考虑以下具有两层嵌套的字典示例：

```py
d2 = {
    "first": {
        "1a": "This is the first sentence. ",
        "1b": "Hello!"},
    "second": "This is the second sentence. The mid sentence.",
    "third": {
        "3a": "And this is the third and the last sentence.",
        "3b": "Good bye!"},
}
```

这是这些结果：

```py
>>> summarize_nested(d2)

'first' is a dict:
'1a'
  length      : 28
  unique words: 12
  whitespaces : 5
'1b'
  length      : 6
  unique words: 5
  whitespaces : 0

'second'
  length      : 46
  unique words: 13
  whitespaces : 7

'third' is a dict:
'3a'
  length      : 44
  unique words: 14
  whitespaces : 8
'3b'
  length      : 9
  unique words: 8
  whitespaces : 1
```

现在，让我们使用三个嵌套级别：

```py
d3 = {
    "first": {
        "1a": "This is the first sentence. ",
        "1b": "Hello!"},
    "second": "This is the second sentence. The mid sentence.",
    "third": {
        "3a": {
            "3a1": "And this is the third and the last sentence.",
            "3a2": "(At least I think it is.)"
        },
        "3b": "Good bye!"},
}
```

我们的`summarize_nested()`函数将适用于此字典：

```py
>>> summarize_nested(d3)

'first' is a dict:
'1a'
  length      : 28
  unique words: 12
  whitespaces : 5
'1b'
  length      : 6
  unique words: 5
  whitespaces : 0

'second'
  length      : 46
  unique words: 13
  whitespaces : 7

'third' is a dict:

'3a' is a dict:
'3a1'
  length      : 44
  unique words: 14
  whitespaces : 8
'3a2'
  length      : 25
  unique words: 15
  whitespaces : 5

'3b'
  length      : 9
  unique words: 8
  whitespaces : 1
```

`summarize_nested()`函数可以递归地探索任何深度的嵌套字典：这就是嵌套递归模式的工作方式。

*练习*：当任何值既不是字典也不是字符串时，这两个函数都不会工作。实现一个函数，简单地忽略这些值而不是抛出错误。

## 带返回值的递归函数

我们检查的两个函数都没有返回值；相反，它们打印输出。这简化了函数的实现，因为递归地捕获递归函数的输出可能会引入额外的复杂性。

最常用的递归任务是可能实现一个计算阶乘的函数。这可以按以下方式实现：

```py
def factorial(n: int) -> int: 
    if n == 1 or n == 0:
        return 1
    else:
        return (n * factorial(n - 1))
```

让我们分析一下：

1.  0 和 1 的阶乘是 1，所以如果 `n` 是 0 或 1，函数返回 1。这种情况是递归的 *基本情况*。

1.  对于任何其他正整数 `n`，函数递归地调用自身，参数为 `n-1`，然后乘以 `n`。这是通过递归地将 `n` 与 `n-1` 的阶乘相乘来计算 `n!`。

函数从 `n` 的值开始，递归地减少直到达到 1 – 也就是说，直到它调用 `factorial(1)`，这是基本情况。它展示了嵌套递归模式的常见例子：每次调用时，函数递归地调用自身（例如，`factorial(i)` 调用 `factorial(i-1)`），直到达到基本情况。

## 性能

递归通常为计算问题提供吸引人的解决方案，但由于函数调用的开销和栈溢出的风险，对于大的 `n` 值，它不一定具有高性能。使用迭代计算阶乘可能更高效。让我们检查一下，使用 `[perftester](https://github.com/nyggus/perftester)` 模块。你可以在这里阅读有关此类基准测试的内容：

> [**以简单方式基准测试 Python 函数：perftester**](https://towardsdatascience.com/benchmarking-python-functions-the-easy-way-perftester-77f75596bc81)

这是我们的基准测试代码¹：

```py
import perftester
from functools import partial

def factorial_recursion(n: int) -> int: 
    if n == 1 or n == 0:
        return 1
    else:
        return n * factorial_recursion(n-1)

def factorial_iteration(n: int) -> int:
    if n < 0:
        return None
    result = 1
    for i in range(1, n+1):
        result *= i
    return result

if __name__ == "__main__":
    for n in (5, 10, 20, 50):
        number = int(10_000_000 / n)
        bench = partial(
            perftester.time_benchmark,
            n=n,
            Number=number
        )
        t_iteration = bench(factorial_iteration)
        t_recursion = bench(factorial_recursion)
        perftester.pp({
            "n": n,
            "ratio recursion to iteration": 
                t_recursion["min"] / t_iteration["min"],
            "time iteration": t_iteration["min"],
            "time recursion": t_recursion["min"],
        })
```

下面是我在我 12 GB RAM 的 Windows 10 机器上使用 WSL 2 运行得到的结果：

```py
{'n': 2,
 'ratio recursion to iteration': 0.7756,
 'time iteration': 3.755e-07,
 'time recursion': 2.912e-07}
{'n': 3,
 'ratio recursion to iteration': 0.9755,
 'time iteration': 3.908e-07,
 'time recursion': 3.812e-07}
{'n': 4,
 'ratio recursion to iteration': 1.187,
 'time iteration': 3.873e-07,
 'time recursion': 4.597e-07}
{'n': 5,
 'ratio recursion to iteration': 1.275,
 'time iteration': 4.272e-07,
 'time recursion': 5.448e-07}
{'n': 10,
 'ratio recursion to iteration': 1.747,
 'time iteration': 5.774e-07,
 'time recursion': 1.009e-06}
{'n': 20,
 'ratio recursion to iteration': 2.078,
 'time iteration': 9.821e-07,
 'time recursion': 2.041e-06}
{'n': 50,
 'ratio recursion to iteration': 2.255,
 'time iteration': 2.279e-06,
 'time recursion': 5.138e-06}
```

时间（`"time iteration"` 和 `"time recursion"`）是两个函数在给定 `n` 下运行所需的平均时间，以秒为单位。然而，最有信息量的还是递归到迭代的比率，它显示了递归比迭代慢多少倍。

当 `n` 等于 2 时，迭代实际上更慢。对于 `n` 为 3 的情况，两个函数产生了更多或更少相同的结果。从 `n` 为 4 开始，递归更慢，`n` 越大，比率越大。

## 结论

了解递归是值得的，因为它是解决许多计算问题的自然解决方案。我希望这篇文章能帮助你理解递归是如何工作的。

让我们总结一下我们分析的两个递归模式：

+   在 *扁平递归* 中，一个函数调用自身，但后续的调用不再调用相同的函数。由于每次函数调用都导致单个后续调用，因此函数调用之间没有嵌套。

+   在 *嵌套递归* 中，一个函数调用自身，后续的调用也可能再次调用相同的函数。这创建了一个函数调用的嵌套结构，导致在递归终止之前有多个嵌套调用层。

就这样。本文旨在帮助您理解递归逻辑的复杂性。掌握递归可能仍然具有挑战性，但我希望您现在能够以更好的理解来处理递归问题。这是一个有吸引力的工具，递归函数通常比它们的迭代对应物更优雅。

然而，不要忘记潜在的性能问题。通常情况下，使用迭代更可取，原因有两点：它可以提供更好的性能和安全，因为递归可能导致栈溢出。尽管如此，在递归深度不是太深的情况下，迭代可能比递归慢，如阶乘示例所示。因此，当性能对您的递归任务很重要时，您应该对两种方法都进行基准测试，并选择更好的一个。

如果您想为嵌套递归函数使用类型提示，事情可能会变得复杂。这就是我们没有实现它们的原因。我不想引入这种额外的复杂性，因为它可能会让我们分心，偏离递归。我们将在另一篇文章中讨论这个话题，那将是一篇专门关于嵌套递归函数类型提示的文章。

## 脚注

¹ 我在分析代码中使用了部分函数来提高可读性。正如您在这段代码片段中可以看到的：

```py
for n in (5, 10, 20, 50):
    number = int(10_000_000 / n)
    bench = partial(
        perftester.time_benchmark,
        n=n,
        Number=number
    )
    t_iteration = bench(factorial_iteration)
    t_recursion = bench(factorial_recursion)
```

部分函数允许固定参数值，简化对应函数的调用。在我们的例子中，我们为`perftester.time_benchmark()`函数固定了`n`和`Number`的默认值，使调用更加简单：

```py
# Original - repetitive
t_iteration = perftester.time_benchmark(
    factorial_iteration,
    n=n,
    Number=number
)
t_recursion = perftester.time_benchmark(
    factorial_recursion,
    n=n,
    Number=number
)

# Partial function - clearer
bench = partial(
    perftester.time_benchmark,
    n=n,
    Number=number
)
t_iteration = bench(factorial_iteration)
t_recursion = bench(factorial_recursion)
```

这样，两种调用都使用了`bench()`来对`factorial_iteration()`和`factorial_recursion()`进行基准测试，突出了对两个函数进行基准测试的相同方法。

部分函数还有更多内容，我们将在未来的文章中进一步探讨。
