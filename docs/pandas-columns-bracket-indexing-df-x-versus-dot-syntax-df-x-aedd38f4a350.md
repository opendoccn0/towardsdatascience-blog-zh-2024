# Pandas 列：括号索引（df[‘x’]）与点语法（df.x）

> 原文：[`towardsdatascience.com/pandas-columns-bracket-indexing-df-x-versus-dot-syntax-df-x-aedd38f4a350`](https://towardsdatascience.com/pandas-columns-bracket-indexing-df-x-versus-dot-syntax-df-x-aedd38f4a350)

### PANDAS FOR DATA SCIENCE

![点语法在 Python 中非常流行，同样在 Pandas 中也是如此。图片由 Alejandro Barba 在 Unsplash 提供](img/288bebd69fbe0ffa472cf47e6ca77627.png)

点语法在 Python 中非常流行，同样在 Pandas 中也是如此。图片由 [Alejandro Barba](https://unsplash.com/@albrb?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

当使用 Pandas 时，大多数数据科学家会选择 `df['x']` 或 `df["x"]` – 只要你坚持使用你选择的那一个，实际上哪一个都无所谓。你可以在这里了解更多信息：

> [**Python 中使用单引号（'）或双引号（"）？**](https://medium.com/pythoniq/so-single-or-double-quotes-in-python-47c2e7425f32)

因此，从现在开始，无论我在哪里写 `df["x"]`，它都将同样指代 `df['x']`。尽管如此，还有一个选择。你也可以选择 `df.x`。虽然这不是一个常见的选项，但如果列名是一个 [有效的 Python 标识符](https://docs.python.org/3/reference/lexical_analysis.html#identifiers)。¹

你选择的语法是否重要？这篇文章旨在解决这个问题，从两个最重要的观点来探讨：可读性和性能。

## 优点和缺点

这两种方法 – `df["x"]` 和 `df.x` – 是从数据框（这里指 `df`）访问列（这里指 `"x"`) 的常见方法。在数据科学领域，前者可能更频繁地被使用 – 至少我来自各种数据科学项目的经验表明是这样。

### 可读性和使用简单性

让我们考虑这些方法在可读性和简单性方面的优缺点：

1.  `df["x"]`: 这是显式的方法。这个选项允许使用带有空格或特殊字符的列名，或者更普遍地说，是无效的 Python 标识符。多亏了这个语法，你立即就能知道 `"x"` 是列名。然而，这可能是对眼睛来说可读性最差的版本：当你看到大量这样的代码时，你可能不得不面对眼前的视觉杂乱。

1.  `df.x`：这种方法提供了更简洁的语法，因为每次使用 `df.x`，你就能节省三个字符。当你更倾向于简洁的代码时，你会特别感激这一点。使用 `df.x`，就像访问 `df` 的任何常规属性一样（例如，`pd.DataFrame.shape`），包括方法（例如，`df.DataFrame.filter()`）。这可能会使代码的可读性降低，因为你不能立即看到特定的操作是访问列还是其他属性——你的大脑需要处理它。虽然对于这样一个方括号来说，这并不足以严重到需要考虑，但如果有大量这样的操作，这可能会成为一个显著的因素，降低代码的可读性，尽管这样的代码更简洁。你不能使用这种语法来处理无效的 Python 标识符的列。

### 性能

虽然 `df["x"]` 和 `df.x` 看起来相当相似，但在 Python 中，即使是这样的细微差别也可能影响性能，就像 `{}` 和 `dict()` 一样，前者明显更快。通常，选择更快的版本并不会在性能上带来很大的提升，但当你频繁使用此类代码且性能至关重要（例如在实现仪表板或 Web 应用时），选择更快的选项可能会有所不同。

让我们比较这两种版本的性能。我们将使用 `[timeit](https://docs.python.org/3/library/timeit.html)` 模块，关于这个模块你可以在这里阅读：

> [**使用 timeit 基准测试 Python 代码**](https://towardsdatascience.com/benchmarking-python-code-with-timeit-80827e131e48)

我们将使用以下代码：

```py
# brackets_vs_dots.py
import sys
from timeit import repeat

try:
    n = int(sys.argv[1])
except IndexError:
    n = 1

try:
    which_df = sys.argv[2]
except IndexError:
    which_df = "df"

print(f"Benchmarking {n} times (3 repeats) for {which_df}")

if which_df not in ("df", "df_small", "df_medium", "df_big"):
    raise ValueError(
        "Use 'df', 'df_small', 'df_medium' or 'df_big'"
        "as a dataframe name"
    )

setup = """import pandas as pd

df = pd.DataFrame({
    "x": [1.]*5 + [1.2]*5 + [3.]* 5 + [1, 5, 2, 3, 3],
    "y": [20.]*5 + [21.5]*5 + [35.]* 5 + [41, 15, 22, 13,13],
})

"""

if which_df == "df_small":
    setup += """df_small = df
for _ in range(49):
    df_small = pd.concat([df_small, df])
"""

if which_df == "df_medium":
    setup += """df_medium = df
for _ in range(499):
    df_medium = pd.concat([df_medium, df])
"""

if which_df == "df_big":
    setup += """df_big = df
for _ in range(4999):
    df_big = pd.concat([df_big, df])

"""

code1 = f'z = {which_df}["x"] + {which_df}["y"]'
code2 = f'z = {which_df}.x + {which_df}.y'

t1 = repeat(code1, setup=setup, number=n)
t2 = repeat(code2, setup=setup, number=n)

print(
    f" {code1}: {round(min(t1), 4)}", "n",
    f"{code2}: {round(min(t2), 4)}"
)
```

因此，我们将对四个数据框的两种语法版本进行基准测试：

+   `df`，包含 20 行

+   `df_small`，包含 1000 行

+   `df_medium`，包含 10,000 行

+   `df_big`，包含 100,000 行

要运行脚本，请使用以下 shell 命令，并带有两个命令行参数：

```py
$ python brackets_vs_dots.py 10000 df
```

第一个参数表示代码将被运行多少次；将执行三次重复（参见关于 `timeit` 的文章）。第二个参数表示我们想要基准测试哪个数据框。请注意，当你省略这两个参数时，基准测试将运行 `n=1` 和 `df`。仅使用此来检查代码是否工作。

这里是四个基准测试的结果，每个基准测试使用 10,000 次运行：

```py
Benchmarking 10000 times (3 repeats) for df
 z = df["x"] + df["y"]: 0.4877 
 z = df.x + df.y: 0.5507

Benchmarking 10000 times (3 repeats) for df_small
 z = df_small["x"] + df_small["y"]: 0.5296 
 z = df_small.x + df_small.y: 0.5683

Benchmarking 10000 times (3 repeats) for df_medium
 z = df_medium["x"] + df_medium["y"]: 0.5578 
 z = df_medium.x + df_medium.y: 0.615

Benchmarking 10000 times (3 repeats) for df_big
 z = df_big["x"] + df_big["y"]: 1.3203 
 z = df_big.x + df_big.y: 1.4058
```

很明显，括号语法比点语法更快，无论数据框的大小如何。

## 结论

那么，选择哪种语法重要吗？显然很重要。

在分析数据时，如果列是有效的 Python 标识符，我会选择点语法。如果不是，除了使用括号语法外别无选择。

我认为点语法更方便——首先，我节省了三个字符，也就是三次键盘敲击。当我需要频繁访问列时，使用点语法既简单又快捷。此外，这只是主观感受，我喜欢这样的代码。它视觉上更简洁——尽管我确实同意，当你使用括号语法时，你可以立即看到代码访问的是哪一列，而在点语法中这一点并不那么明显。

然而，当性能至关重要时，不要犹豫，使用括号语法。它更快。我实现了很多仪表盘，我知道即使是微小的性能提升也能帮助实现更好的响应性。否则，也就是说，当性能不是特别重要时，选择你认为更易读和方便的语法。

## 脚注

¹ 要判断一个字符串，比如 `string`，是否是有效的 Python 标识符，只需使用字符串的 `str.isidentifier()` 方法即可：

```py
>>> "_valid_identifier".isidentifier()
True
>>> "invalid identifier".isidentifier() 
False
```
