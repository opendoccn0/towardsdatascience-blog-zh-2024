# Pandas 中的 TSV：操作指南

> 原文：[`towardsdatascience.com/tsv-in-pandas-a-how-to-guide-1854b4b86c7f`](https://towardsdatascience.com/tsv-in-pandas-a-how-to-guide-1854b4b86c7f)

## 简介

TSV 是一种广泛用于存储表格数据的格式，但在处理文本数据和 Pandas 库时可能会令人困惑。有两个因素导致了这种困惑：

1.  TSV 与 CSV（一种用于存储数据的知名格式）非常相似，但它并不相同。

1.  Pandas 的默认设置与 TSV 格式不兼容。

在故事中，我简要讨论了困惑的来源，并展示了使用 Pandas 库处理 TSV 格式的最佳方法。

* * *

## TSV 格式

TSV [1] 是一种类似于 CSV 的简单文件格式。然而，有几个重要的区别：

1.  它使用制表符来分隔字段。

1.  它不允许字段中包含某些字符，即 **换行符** (`n`)、**制表符** (`t`) 和 **回车符** (`r`)。

1.  在字段中没有任何字段的引用或特殊字符的转义 [2]（至少对于原始格式而言）。

当处理文本字段时，第 2 点可能存在问题，因为它们可能包含被禁止的字符。处理被禁止字符的建议方法是使用任意文本替换它们，例如 ， ，和 。Pandas 不会为我们这样做。相反，Pandas 会引用包含被禁止字符的字段

* * *

## 使用 Pandas 加载 TSV

要使用 Pandas 库加载 TSV 文件，请使用 `read_csv` 方法，并将 `sep` 参数设置为 `t`。然而，这不足以正确加载 TSV，因为 Pandas 默认会删除引号。让我们看看以下 TSV 文件的例子：

```py
field
"quotted text"
text ends with a quote"
any text
```

要读取 TSV，我们将使用以下代码：

```py
import pandas as pd

df = pd.read_csv("sample_quotes.tsv", sep="t")
print(df)
```

输出：

```py
 field
0             quotted text
1  text ends with a quote"
2                 any text
```

你能发现什么问题吗？引号应该围绕第一个字段。Pandas 将引号视为特殊字符，用于转义整个字段。为了忽略这种行为，我们应该指定 `quoting` 参数为 `csv.QUOTE_NONE`，如下所示：

```py
import csv
import pandas as pd

df = pd.read_csv("sample_quotes.tsv", sep="t", quoting=csv.QUOTE_NONE)
print(df)
```

现在的输出看起来像这样：

```py
 field
0           "quotted text"
1  text ends with a quote"
2                 any text
```

这可能看起来像是一个小问题，但它可能导致数据中的严重错误。让我们考虑以下 TSV 文件：

```py
field
"quotted text
text ends with a quote
any text"
```

我们有三个文本片段。其中两个包含悬空引号。第一个有一个开头的引号，最后一个有一个结尾的引号。我们可以想象当我们将引用文本分割成更小的块时会出现这种情况。当我们使用默认方式加载这个 TSV 文件时，我们会得到以下结果：

```py
 field
0  quotted textntext ends with a quotenany text
```

这只是一个字段而不是三个。Pandas 将引号解释为包含换行符和字符的转义字段。

**这就是为什么在加载 TSV 文件时显式使用 `quoting=csv.QUOTE_NONE` 非常重要的原因**。

* * *

## 使用 Pandas 编写 TSV

使用 Pandas 编写 TSV 的第一个直觉是使用 `to_csv` 方法，并将分隔符设置为 `t`。不幸的是，这是一个错误的方法，因为，使用其默认参数，Pandas 不会正确处理 TSV 格式。有两个主要问题：

1.  Pandas 不会从字段中移除非法字符（n、t 和 r）。

1.  如果字段包含换行符或引号，Pandas 会转义整个字段或非法字符。

1.  Pandas 默认保存标题行和索引列。

第二和第三个问题可以通过设置相关参数 `quoting=csv.QUOTE_NONE` 和 `index=False, header=False` 来轻松解决。

第一个问题是我们必须自己解决的问题。有几种方法可以做到这一点。一种方法是通过应用一个函数来修改文本字段，用非法字符替换。以下是一个此类方法的示例实现：

```py
def tsv_friendly(field: Any) -> Any:
    if isinstance(field, str):
        for k, v in {"n": "<BR/>", "t": "<TAB/>", "r": "<RETURN/>"}.items():
            field = field.replace(k, v)
    return field
```

然后，要将数据框保存为 TSV 格式，请执行以下操作：

```py
text = "First linenSecond LinenLine with t tab."
df = pd.DataFrame([["a", text], ["b", None], ["c", 1.0], ["d", 1]])

df.map(tsv_friendly).to_csv("output.tsv", sep="t", quoting=csv.QUOTE_NONE, 
                                          index=False, header=False)
```

TSV 文件将包含以下内容：

```py
a First line<BR/>Second Line<BR/>Line with <TAB/> tab.
b 
c 1.0
d 1
```

使用 `index=False, header=False` 我也移除了默认保存的标题行和索引列。

这几乎解决了将数据框保存为有效 TSV 文件的问题。然而，还有一个小的陷阱。这不会对只有一个列和空行的数据框起作用。让我们考虑以下示例：

```py
df = pd.DataFrame([None, 1.0])

df.map(tsv_friendly).to_csv("output_fail.tsv", sep="t", quoting=csv.QUOTE_NONE, 
                                               index=False, header=False)
```

这将导致以下错误：

```py
_csv.Error: single empty field record must be quoted
```

* * *

## 为什么要在乎 TSV？

那么，如果数据不能总是正确地保存为 TSV 格式，为什么还要使用这种格式呢？如果你只从 Python 加载数据，这并没有额外的优势。然而，拥有有效的 TSV 文件可以打开使用 bash 或其他 shell 命令操作数据的机会。

这里有一些如何使用它的示例：

### 记录列表

```py
wc -l file.tsv
```

它之所以能工作，是因为在 TSV 中，每一行代表一个单独的记录。在 CSV 中，多行可以代表同一个记录，因为该格式允许换行符。

### 切片一列

```py
cut -f 2 file.tsv
```

它之所以能工作，是因为在 TSV 中，每个制表符代表一个字段分隔符。在 CSV 中没有转义的分隔符。使用 `cut` 按逗号分割 CSV 可能会产生无效的结果，因为一些逗号可能是转义的。`cut` 默认按 `t` 分割行。

### 计算值的频率

```py
cut -f 2 file.tsv | sort | uniq -c
```

它将输出类似以下的内容：

```py
 96 Cat
     48 Coyot
      4 Dingo
    181 Dog
     73 Fox
      4 Hyena
   1439 None
      4 Ocelot
    130 Pig
      8 Racoon
     37 Serval
      9 Wolve
```

* * *

## 摘要

TSV 是一种方便的表格数据存储格式。它对存储数据施加了一些限制（一些字符是非法的 - n、t 和 r）。同时，这些限制使得使用像 `wc`、`cut`、`grep` 等 shell 命令处理数据变得更加容易。如果你决定使用 Pandas 库，请确保记住如何正确处理该格式。

* * *

## 参考资料

1.  [`en.wikipedia.org/wiki/Tab-separated_values`](https://en.wikipedia.org/wiki/Tab-separated_values)

1.  [`www.iana.org/assignments/media-types/text/tab-separated-values`](https://www.iana.org/assignments/media-types/text/tab-separated-values)
