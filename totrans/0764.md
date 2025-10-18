# 许多文章告诉你 Python 技巧，但很少告诉你为什么

> 原文：[`towardsdatascience.com/many-articles-tell-you-python-tricks-but-few-tell-you-why-d4953d24e80b`](https://towardsdatascience.com/many-articles-tell-you-python-tricks-but-few-tell-you-why-d4953d24e80b)

![Image by Annette from Pixabay](img/2f6069ab7262c528c453625553f41c46.png)

图片由[Annette](https://pixabay.com/users/anncapictures-1564471/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=2034146)在[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=2034146)提供

只做了一次简单的搜索，就很容易找到许多试图告诉我们许多 Python 技巧的文章。它们要么更“Pythonic”，要么使我们的程序更快。这些文章没有错，因为大多数技巧都非常实用。事实上，我自己也写过很多这类文章。

然而，这类文章常常受到批评，因为其中没有适用于所有场景的技巧。这也是事实。在我看来，更重要的是理解这些技巧存在的原因，这样我们才能理解何时使用它们，何时不使用它们。

在这篇文章中，我将挑选其中三个，并详细解释其背后的机制。

## 1. 更快地连接字符串

![Image by 浩一 萩原 from Pixabay](img/7b7acb5027364506c57c224e34340b10.png)

图片由[浩一 萩原](https://pixabay.com/users/u_dg9pheol-9978493/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3644538)在[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3644538)提供

你通常如何连接字符串？

例如，假设我们有一个需要连接在一起的字符串列表。

```py
strs = ['Life', 'is', 'short,', 'I', 'use', 'Python']
```

当然，最直观的方法将是循环列表，并使用`+`运算符将所有子字符串与空格连接起来。

```py
def join_strs(strs):
    result = ''
    for s in strs:
        result += ' ' + s
    return result[1:]

join_strs(strs)
```

![](img/b9e4a997d8b0550377d438e25269fc25.png)

在上述代码中，我们简单地定义了一个空字符串，并持续地向这个字符串中追加一个空格和列表中的一个子字符串。最终，我们从第 2 个字符开始返回结果字符串，以便删除前导空格。

然而，在这种情况下，我们有一个更好的方法来实现它。那就是使用`join()`函数，如下所示。

```py
def join_strs_better(strs):
    return ' '.join(strs)

join_strs_better(strs)
```

![](img/8de80e68bff8c37a34218ce9b363add4.png)

它不仅更易读，而且速度更快。下面是性能比较。

![](img/785cb562a50459dc64995b4b439c2db8.png)

### 为什么使用`join()`函数会更快？

首先，让我们看看第一种方法（使用 for 循环和`+`运算符）的步骤。

1.  **对于每个循环，字符串在列表中找到**

1.  **Python 执行器解释表达式`result += ' ' + s`并为空格`' '`申请一个内存地址。**

1.  **然后，执行器意识到需要将空白与字符串连接，因此它将为字符串 `s` 申请内存地址，第一次循环中是 "Life"。**

1.  **对于每个循环，执行器需要申请两次内存地址，一次用于空白，一次用于字符串**

1.  **有 12 次内存分配**

然后，让我们看看使用 `join()` 函数的步骤。

1.  **执行器会计算列表中的字符串数量。共有 6 个。**

1.  **这意味着用于连接列表中字符串的字符串需要重复 5 次（6-1=5）。**

1.  **它知道总共需要 11 个内存空间，所以所有这些都会一次性申请并预先分配。**

1.  **将字符串排序，并返回结果。**

因此，很明显，内存分配次数的减少是性能提升的主要原因。

如果你想查看带有插图的综合解释，请查看我之前的一篇文章。

> [**在 Python 中不要使用 "+" 连接字符串**](https://towardsdatascience.com/do-not-use-to-join-strings-in-python-f89908307273)

### 一些额外说明

就以防有人可能争论，我不建议在所有字符串连接场景中使用 `join()` 函数。假设我们只是在数据分析脚本中将两个字符串连接起来，请简单地做如下操作 `my_str = "A" + "B"`。这实际上更易读。从性能角度来看，也不会带来太多价值。除非我们连接字符串的次数达到数千次。

此外，如果你的子字符串不在集合中，不要仅仅因为想使用 `join()` 函数就创建列表。实际上，初始化列表的开销远大于我们使用 `join()` 函数所能获得的收益。

## 2. 更快地创建列表

![Image by Leslie Zambrano from Pixabay](img/e6a817e305ae98f1c1756013104cbdd0.png)

图片由 [Leslie Zambrano](https://pixabay.com/users/reginaemellis-1237250/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=859302) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=859302)

在 Python 中，列表无疑是使用最灵活的数据结构，毫无疑问，但创建空列表的方式不止一种。

有些人认为使用 `list()` 更易读，而像 `[]` 这样的字面量方式只是盲目追求所谓的 "Pythonic"。实际上，这两种创建列表的方式是不同的机制，后者更快。

```py
my_list_1 = list()
my_list_2 = []
```

![](img/886fd3327513d41ae07ebc202da14cb9.png)

### 为什么使用字面量方式更快？

为什么这些步骤不同？我们可以利用内置模块 `dis` 将它们反汇编成字节码，

```py
from dis import dis

dis("[]")
dis("list()")
```

![](img/ce4a2a1f2a70c4934f5b37056ebde88a.png)

当我们使用 `[]` 时，字节码显示只有两步。

1.  `BUILD_LIST` – 非常直观，就是构建一个 Python 列表

1.  `RETURN_VALUE` – 返回值

非常简单，对吧？当 Python 解释器看到表达式 `[]` 时，它就知道需要构建一个列表。所以，这非常直接。

那么 `list()` 呢？

1.  `LOAD_NAME` – 尝试找到对象 "list"

1.  `CALL_FUNCTION` – 调用“list”函数来构建 Python 列表

1.  `RETURN_VALUE` – 返回值

每次我们使用一个有名称的东西时，Python 解释器都会在现有变量中搜索该名称。顺序是局部作用域 -> 包含作用域 -> 全局作用域 -> 内置作用域。这次搜索肯定需要一些时间，这在很大程度上影响了性能。

如果你对机制的更详细解释感兴趣，请查看下面的文章。

> [**不，[] 和 list() 在 Python 中是不同的**](https://towardsdatascience.com/no-and-list-are-different-in-python-8940530168b0)

## 3. 使用 "Set" 但不使用 "List"

![Image by Gina Janosch from Pixabay](img/5154548aef7e4ba5efaa2faa62454915.png)

Image by [Gina Janosch](https://pixabay.com/users/gina_janosch-782007/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=809356) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=809356)

如前所述，列表在 Python 中非常常用。然而，你是否曾想过我们是否应该使用其他东西？我们知道 Python 列表为其项有顺序，但如果顺序不重要呢？例如，有时我们只需要某种“容器”，Python 集合就能满足我们所有的需求。在这种情况下，集合的性能将远优于列表。

让我们定义一个具有完全相同值的列表和集合。

```py
my_list = list(range(100))
my_set = set(range(100))
```

所以，它们都将包含从 0 到 99，总共 100 个整数。唯一的区别是数据结构类型。现在，假设我们想要检查数字“99”是否在容器中，并比较性能。

![](img/f76797f87c604f0b34930527ecd4210a.png)

可以看到，列表的性能可能会根据它需要扫描多远而变化。在上面的例子中，如果我们正在测试“0”是否在列表中，性能几乎与集合相同。如果我们测试中间的“50”，性能会变差。如果我们测试最后一个元素，它将比任何其他场景都要慢得多。

另一方面，集合的性能通常很稳定。无论我们测试哪个数字，性能都不会改变。

### 为什么集合的性能比列表好？

简短的回答是，列表和集合的数据结构完全不同。虽然 Python 集合使用哈希表实现，Python 列表是一个典型的数组。

哈希表看起来是什么样子？一般来说，值将被输入到一个**哈希函数**中，这个哈希函数将原始值转换成另一个值，该值将用作哈希表的索引。

![验证“值 3”是否存在](img/8e384cbee384b6c0c0caa9b181162f28.png)

验证“值 3”是否存在

当我们试图找到一个值时，它将被再次输入到函数中。因此，我们直接获取索引，并立即使用该索引从哈希表中获取相应的值。

![Python 列表中的值](img/c660a1a5e2064265b22ed99c2400d2b6.png)

Python 列表中的值

现在，让我们来看看 Python 列表，它是一种数组类型的数据结构。列表中的项目按照固定顺序链接在一起。

![验证“值 3”是否存在](img/9bc44f998f42631609d3b50021fc14e9.png)

因此，当我们寻找某个特定值时，必须从列表的开始处开始检查每个项目，直到找到目标时间（或者在未匹配的情况下到达末尾）。

因此，最幸运的情况是第一个项目正好是我们想要的，结果将立即返回。最坏的情况是我们寻找的项目是最后一个。这也解释了为什么我们在列表中尝试寻找 0、50 和 99 时性能会有所不同。

## 摘要

![由 Theodor Moise 来自 Pixabay 的图片](img/7b467b883791b37ed6518f9c0294d2c5.png)

![由 Theodor Moise 来自 Pixabay 的图片](https://pixabay.com/users/moise_theodor-2099584/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1216853) ![来自 Pixabay 的图片](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1216853)

在这篇文章中，我选择了三种流行的 Python 技巧，并尽力解释背后的原因。为什么它有效，为什么性能更好。这也有助于我们决定何时使用这些技巧，何时实际上并不必要。

这个系列将继续，并且随着未来工作的进行，将揭示更多的“技巧”。欢迎订阅，以免错过它们。

> 除非另有说明，所有图像均由作者提供
