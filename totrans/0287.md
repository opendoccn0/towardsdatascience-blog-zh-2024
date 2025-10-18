# 使用命名 Lambda 函数进行数据分析

> 原文：[`towardsdatascience.com/data-analysis-with-named-lambda-functions-86e095153058`](https://towardsdatascience.com/data-analysis-with-named-lambda-functions-86e095153058)

### PYTHON 编程

![Lambda 函数在数据科学中非常有用——不仅仅是匿名函数。图片由 Daniel Monteiro 在 Unsplash 上提供](img/c028eea75272787cd077e8bdf6b23233.png)

Lambda 函数在数据科学中非常有用——不仅仅是匿名函数。图片由[Daniel Monteiro](https://unsplash.com/@danielmonteirox?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供

技术上，你不应该使用命名的`lambda`函数，因为这就像给一个本质上无名的函数命名一样：

> [**你应该使用 lambda 定义命名 Python 函数吗？**](https://towardsdatascience.com/should-you-define-named-python-functions-using-lambda-fb5806c0898b)

在实际代码中，尤其是在生产环境中，我*从不*做这样的事情——你也不应该这样做。`lambda`函数仅限于特定的情况——这些特定的情况*不包括*命名匿名函数。

这就是我上面引用的文章中写的内容：

> 我真心希望我已经说服了你。即使这两种类型的函数定义在你看来都同样不错——即使如此，我也不会使用命名的`lambda`定义。这是因为使用它们，你并不会得到任何好处，同时还有可能让其他人不同意你的观点。即使这样还不能说服你，记住这样做你是在违反 PEP8。

这一切都是真的。但是……

## 数据分析代码是例外吗？

可能是。我的意思是，那些没有人会看到的分析代码*是*例外，因为你真的不需要遵循整洁代码的规则。关键是让代码工作，然后忘记它。

让我们明确一点。我说的不是你保存以供重用的分析代码，无论是 Python 脚本还是笔记本。我指的是你在 Python 会话中使用的代码——然后你只是简单地关闭会话并忘记代码。代码已经消失，而且永远不会有人再看到它。

如果是这样的话，谁会在意呢？为什么我不能定义一个命名的`lambda`函数，如果它比常规的`def`定义更快、更易读呢？我看不出这样做有任何障碍，所以坦白说，我经常定义命名的`lambda`函数。

到目前为止，没有人知道。现在你知道了。

## 为什么？

我就不能直接使用常规的函数定义吗？我为什么要这样做？

是的，我可以。但我这样做有几个原因：

+   实现一个`lambda`函数通常比实现相应的`def`定义的函数更快。它少几个字符，当定义只占一行时，这可能会产生影响。

+   我经常发现`lambda`单行代码比相应的`def`定义的函数更易读。这是一个主观的事情，也许与我实现的大量`lambda`函数有关。

+   我喜欢 Python。我喜欢它的语法。我喜欢它的语法糖。我还喜欢 Python 的单行代码！实现一个有趣的`lambda`单行代码常常给我带来乐趣和愉悦，我喜欢在 Python 中编程的乐趣。

+   我喜欢`lambda`表达式。我理解这样的`lambda`函数。有时它们甚至在我看来比相应的传统`def`定义更简单。

它可以看起来像这样：

![](img/49cdcfba2b1f98d7fb975c86d53949f1.png)

当然，我可以以传统的方式定义`n_of_unique`：

```py
def n_of_unique(d, col):
    return len(d[col].unique())
```

我甚至可以添加类型提示：

```py
def n_of_unique(d: pd.DataFrame, col: str) -> int:
    return len(d[col].unique())
```

在一个交互式 Python 会话中，这三个版本的工作方式完全相同。当我在一个 Python（或 IPython）会话中交互式分析数据时，我通常不会麻烦：我会选择使用`lambda`函数。由于我将其分配给一个名称（这里，`n_of_unique`），它就不再是匿名函数了。

如果我在整个会话中都与`df`数据框一起工作，并且不想每次都提供它的名称作为参数，有时我会这样做：

```py
n_of_unique = lambda col: len(df[col].unique())
```

注意，这个函数使用了当前存储在`df`名称下的数据框。如果这个数据框发生变化，函数将使用变化后的数据框：

![](img/7040418ced94c520025be41f8d25fbaf.png)

这之所以有效，是因为这个版本的`n_of_unique()`使用了其外部作用域中的一个变量，即`df`数据框。

当然，你可以使用常规的`def`定义来做同样的事情。`lambda`函数定义并不能让你做更多；它们只是可以更短。

## 结论

我不会宣称在交互式 Python 会话中*应该*使用命名的`lambda`函数——而是说，这并没有真正错误。这只是单次分析代码，这样的函数定义非常方便；为什么不使用它们呢？

因此，在分析数据时，如果你像我一样觉得这样的定义清晰，不要害怕使用命名的`lambda`函数。对我来说，它们既清晰又实用，因为它们在一行中输入的字符更少。当然，你可以写一个单行的`def`定义，但在我看来，它可读性较差：

```py
# lambda one-liner
n_of_unique = lambda d, col: len(d[col].unique())

# def one-liner
def n_of_unique(d, col): return d, col: len(d[col].unique())
```

如果你不喜欢`lambda`函数定义或者认为它们难以阅读，不要使用它们。最重要的是，当你打算与他人共享代码时——即使是你未来的自己——也不要使用它们。

我们正在讨论`lambda`函数的特定用法。即使你不想那样使用它们，也请记住，`lambda`定义在许多其他场景中非常有用。一个例子是非默认排序的数据容器，就像这里：

```py
>>> x = [('a', 1), ('b', 3), ('c', 2)]
>>> sorted(x)
[('a', 1), ('b', 3), ('c', 2)]
>>> sorted(x, key=lambda i: i[1])               
[('a', 1), ('c', 2), ('b', 3)]
```

正如你所见，我们定义了如何对元组的`x`列表进行排序：按第二个元素排序。如果没有提供`key`，排序将使用元组的第一个元素。你将在 Python 中发现更多需要知道如何使用`lambda`的情况。当然，即使在这里你也可以使用`def`定义的函数：

```py
>>> def take_2nd_el(t): return t[1]
>>> sorted(x, key=take_2nd_el)
[('a', 1), ('c', 2), ('b', 3)]
```

或者你可以使用一个属性获取器：

```py
>>> from operator import itemgetter
>>> sorted(x, key=itemgetter(1))
[('a', 1), ('c', 2), ('b', 3)]
```

但我仍然更喜欢上面简洁的`lambda`定义。

* * *

不要低估 Python 的匿名函数，它们是通过`lambda`语句创建的。很可能你用得越多，它们对你来说就越容易阅读，你也越想使用它们。

如果你发现自己处于这种情况，周围没有人来检查你正在做的事情，尝试在交互式 Python 会话中使用命名的`lambda`函数。谁知道呢，也许你会觉得它们和我一样有用？

如果你确实这样做了，你不需要向你所认识的人炫耀。不要像我一样，让每个人都知道我在 Python 中使用命名的`lambda`函数，尽管我自己写过[一篇文章声称你不应该这样做](https://towardsdatascience.com/should-you-define-named-python-functions-using-lambda-fb5806c0898b)……享受使用它们吧，但请在自己的电脑上舒适地使用它们。
