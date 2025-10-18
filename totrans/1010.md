# Python 中的切片：全面指南

> 原文：[`towardsdatascience.com/slicing-in-python-a-comprehensive-guide-a609c3bb877c`](https://towardsdatascience.com/slicing-in-python-a-comprehensive-guide-a609c3bb877c)

### PYTHON 编程

![图片由 freestocks 在 Unsplash 上提供](img/a2e41a75bede5ec3b0ca18782d3aa7c4.png)

图片由 [freestocks](https://unsplash.com/@freestocks?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上提供

Python 提供了多种数据容器，其中最流行的是列表。从更高层次来看，它是在容器中依次保持对象的序列。因此，我们需要一种机制来访问此类容器的特定元素——这种机制称为 *索引*。它的工作方式如下面的代码块所示，对于列表和元组来说，它以完全相同的方式工作：

```py
>>> objects = [
...     'Zen',
...     float('nan'),
...     25,
...     None,
...     ValueError,
...     ValueError(),
... ]
>>> objects[0]
'Zen'
>>> objects[1]
nan
>>> objects[-1]
ValueError()
>>> objects[-2]
<class 'ValueError'>
```

索引允许访问容器中的单个元素——然而，我们通常需要访问的不仅仅是单个元素。实现这一目标的机制称为 *切片*。

切片是 Python 中最强大和最方便的特性之一，它允许访问和操作序列的各个部分——列表、元组、字符串、数组和数据框，以及自定义的。在数据科学中，切片是您需要掌握的关键工具之一，因为没有它，您将无法完成许多需要操作数据容器的任务。

然而，在数据科学背景下，与切片相关的问题略有不同——虽然它与列表和元组以相同的方式工作，但它对 NumPy 数组和 Pandas 数据框来说并不适用。你还需要意识到，如果自定义类实现了索引和切片，这不一定与列表/元组或其他实现索引和切片的数据容器以相同的方式工作。

因此，以下是一切数据科学家都应该拥有的关于切片的基本知识：

+   列表和元组（基本的 Python 数据容器）中切片是如何工作的。

+   它在单维和多维 NumPy 数组中是如何工作的。

+   Pandas 数据框中它是如何工作的。

+   如何阅读和理解自定义类中切片的工作方式。

+   如何实现一个实现切片的自定义类。

对于高级数据科学家来说，这可能还不够。然而，有了这个基本的信息集，你就可以开始处理实现切片的对象了。如果你需要更高级的技术，你将准备好学习和使用它。

因此，今天，你将学习到一组关键的工具，这些工具对于在数据科学中最重要数据容器中使用切片至关重要。特别是，我们将探讨它与列表和元组、NumPy 数组和 Pandas 数据框是如何工作的。然而，请注意，我们不会讨论 *索引*，而是 *切片*。

我们还将介绍如何在自定义类中实现切片，为你提供在项目中扩展此功能所需的工具。为此，我们将实现一个 `NamedList` 类，一个类似列表的数据容器，使用户能够像常规列表一样索引和切片它，但也可以通过元素标签来实现。

## 切片的基本知识

让我们从 Python 中切片的基本知识开始。这将是一般知识，你可以用它来切片不同类型的数据容器。

范围，即基本切片，是一种根据索引提取序列子集的技术。切片的完整语法是 `sequence[start:stop:step]`，但你不必每次都使用所有元素：

+   `start` 是切片的起始索引。对于 `step` 的正值，省略它相当于使用索引 `0`，意味着从容器的开始处开始。对于 `step` 的负值，省略 `start` 相当于使用索引 `-1`，意味着从容器的末尾开始。

+   `stop` 表示切片停止的位置，意味着切片中要包含的最后一个元素是 `stop-1`。对于 `step` 的正值，省略它相当于使用容器中的最后一个索引加一，意味着切片在容器的末尾结束。对于 `step` 的负值，省略 `stop` 相当于使用索引 0，意味着在容器的第一个元素处结束。

+   `stop` 表示切片停止的位置，意味着切片中要包含的最后一个元素是 `stop-1`。对于 `step` 的正值，省略它相当于使用容器中的最后一个索引加一，意味着切片在容器的末尾结束（技术上，Python 使用序列的长度，即最后一个索引之后的一个）。对于 `step` 的负值，省略 `stop` 相当于使用索引 `0`，意味着在容器的第一个元素处结束。

+   `step` 表示切片中每个索引之间的间隔。省略它意味着使用默认值 `1`，意味着切片将包括从起始索引到停止索引之间的所有元素。负值的 `step` 将反转切片的方向（因此 `stop` 需要小于 `start`）。

Python 使用以下约定进行切片（包括范围）：取范围/切片的第一个元素，但不包括最后一个。记住这一点，特别是如果你来自使用不同约定的语言，如 R。与 Python 不同，R 的索引从 `1` 开始，而不是 `0`，其范围包括最后一个元素。

让我们通过各种基于索引的切片技术来举例说明。

### 基本切片

```py
>>> my_list = list(range(10))
>>> my_list[:3]
[0, 1, 2]
>>> my_list[7:]
[7, 8, 9]
>>> my_list[2:5]
[2, 3, 4]
>>> my_list[2:3]
[2]
```

注意 `my_list[2]` 和 `my_list[2:3]` 之间的区别，前者返回 `2`，后者返回一个包含一个元素的列表 `[2]`。

### 负索引

```py
>>> my_list[-3:]
[7, 8, 9]
>>> my_list[-3:-1]
[7, 8]
```

### 带步长的切片

```py
>>> my_list[1:8:2]
[1, 3, 5, 7]
```

步长为负值表示反转顺序：

```py
>>> my_list[::-1] # reverse the sequence
[9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
>>> my_list[::-2]
[9, 7, 5, 3, 1] # take every second element and reverse the sequence
```

### 切片中的不存在索引

注意，无论何时你在索引时使用一个不存在的索引，Python 都会抛出一个错误：

```py
>>> my_list = list(range(10))
>>> my_list[20]
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
IndexError: list index out of range
```

然而，您可以在范围/切片中使用不存在的元素：

```py
>>> my_list[7:20] 
[7, 8, 9]
>>> my_list[700:999]
[]
```

因此，总结一下：

+   切片允许您检索数据序列的子集。

+   `start`表示要包含在切片中的第一个索引。

+   `stop`表示停止索引，因此要包含的最后一个元素是索引`stop-1`上的元素。

+   `step`允许跳过元素和/或反转序列。

+   负数索引允许相对于序列的末尾进行切片。

+   您可以在范围/切片中使用不存在的索引。

## 使用`slice`对象

当您使用`sequence[start:stop:step]`时，Python 会调用`sequence.__getitem__(slice(start, stop, step))`。如您所见，范围被转换成了一个所谓的`slice`对象。您自己也可以这样做，也就是说，您可以使用`sequence[slice(start, stop, step)]`代替`sequence[start:stop:step]`。

`slice`对象提供了一种不同的切片技术。它使您能够保留如何切片数据序列的信息——这是使用范围无法做到的。您可以使用内置的`slice`类创建切片对象，它接受`start`、`stop`和`step`参数。它们的意义与我们在上面用于范围的相应元素相同。`slice`对象在切片参数需要重用或在您的代码中传递时特别有用。

```py
>>> s = slice(9, 2, -2)
>>> my_list[s]
[2, 3, 4]
>>> my_list[s] == my_list[9:2:-2]
True
```

> `slice`对象在切片参数需要重用或在您的代码中传递时特别有用。

与范围类似，您可以在切片中使用不存在的索引：

```py
>>> my_list = list(range(10))
>>> my_list[slice(7, 20)] 
[7, 8, 9]
>>> my_list[slice(700, 999)]
[]
```

记住，`[:n]`由`slice(None, n)`切片表示——每当我们可以省略范围中的某个特定元素时，我们都需要在相应的`slice`对象中使用`None`来表示该元素：

```py
>>> my_list[slice(None, 4)]
[0, 1, 2, 3]
```

您可能会想知道，是否应该使用`slice`对象而不是范围。这样做，但仅当您需要重用这些对象时。这是因为`slice`对象创建成本较高，所以如果您只使用一次，使用范围来切片序列会更快。

让我们进行一个简单的基准测试，使用内置的`timeit`模块（阅读[这里](https://towardsdatascience.com/benchmarking-python-code-with-timeit-80827e131e48)了解此类基准测试）：

```py
from timeit import repeat

setup = 'sequence = range(10)'
code_range = 'sequence[9: 2: -2]'
code_slice = 'sequence[slice(9, 2, -2)]'

N = 10_000_000
R = 10

time_range = repeat(code_range, setup=setup, number=N, repeat=R)
time_slice = repeat(code_slice, setup=setup, number=N, repeat=R)

def mean_time(x):
    return round(sum(x) / len(x), 3)

def min_time(x):
    return round(min(x), 3)

print(
    'Range:',
    f' {min_time(time_range) = }',
    f'{mean_time(time_range) = }',
    'Slice:',
    f'{min_time(time_slice) = }',
    f'{mean_time(time_slice) = }',
    sep='n'
)
```

这些是我机器上的结果（Windows 10，32 GB RAM，4 个物理和 8 个逻辑核心，Python 3.11）：

```py
Range:
 min_time(time_range) = 1.832
mean_time(time_range) = 2.059
Slice:
 min_time(time_slice) = 2.436
mean_time(time_slice) = 2.533
```

如我们所见，创建一个`slice`对象并使用它比使用相应的范围要慢。然而，当我们使用已经创建的`slice`对象时，会发生什么呢？在上面的代码中，让我们改变定义`setup`、`code_range`和`code_slice`的三个行：

```py
setup = 'sequence = range(10); s = slice(9, 2, -2)'
code_range = 'sequence[9: 2: -2]'
code_slice = 'sequence[s]'
```

在这种配置下，使用`slice`对象比使用范围稍微快一点：

```py
Range:
 min_time(time_range) = 1.79 
mean_time(time_range) = 1.907
Slice:
 min_time(time_slice) = 1.555
mean_time(time_slice) = 1.63 
```

因此，请记住，仅在您需要保留和/或重用`slice`对象时才使用它们。

当你需要保留它时？想象你需要从一个标准格式的字符串中提取子字符串。你知道这些子字符串总是位于相同的位置——你可以为每个子字符串创建一个切片，如果你需要从许多字符串中提取这些子字符串，这将特别高效。

### 合并切片对象

你不能直接将两个或多个`slice`对象相加，以组合它们的范围成为一个单一的`slice`对象。`slice`对象本身不支持加法或连接，因为它们代表序列的特定切片，而不是序列本身。

如果你想要使用两个或多个切片简单地获取序列的所有元素，只需将它们用于元素并组合生成的序列。然而，如果你不想重复相同的元素（在切片部分或全部重叠的情况下），这就不起作用了。我们需要一个自定义函数，这就是它：

```py
def apply_slices(sequence, *slices):
    all_indices = range(len(sequence))
    indices = []

    for s in slices:
        current_indices = list(all_indices[s])
        for idx in current_indices:
            if idx not in indices:
                indices.append(idx)

    return [sequence[i] for i in indices]
```

让我们考虑几个示例。让我们从一个非常简单的例子开始：

```py
>>> my_list = list(range(20))
>>> slice1 = slice(1, 5) # [1, 2, 3, 4]
>>> slice2 = slice(3, 7) # [3, 4, 5, 6]
>>> apply_slices(my_list, slice1, slice2)
[1, 2, 3, 4, 5, 6]
```

我们看到这适用于基本配置。让我们考虑两个更高级的例子：

```py
>>> my_list = list(range(20))
>>> slice1 = slice(2, 15, 2)  # [2, 4, 6, 8, 10, 12, 14]
>>> slice2 = slice(15, 2, -3) # [15, 12, 9, 6, 3]
>>> apply_slices(my_list, slice1, slice2)
[2, 4, 6, 8, 10, 12, 14, 15, 9, 3]
```

```py
>>> my_list = list(range(20))
>>> slice1 = slice(0, 10, 2)   # [0, 2, 4, 6, 8]
>>> slice2 = slice(5, 15, 3)   # [5, 8, 11, 14]
>>> slice3 = slice(20, 10, -2) # [19, 17, 15, 13, 11]
>>> apply_slices(my_list, slice1, slice2, slice3)     
[0, 2, 4, 6, 8, 5, 11, 14, 19, 17, 15, 13]
```

## 切片列表、元组和字符串

现在我们已经介绍了切片的基础知识，让我们看看在 Python 中最常见的三个内置序列类型（列表、元组和字符串）中，范围和切片是如何工作的。

### 列表

列表是 Python 中最常用的数据序列。它们是可变的，这意味着在创建后可以更改其内容——我们将通过切片来了解如何做到这一点。

*检索切片*

```py
>>> my_list = list(range(10))
>>> my_list[2:5]
[2, 3, 4]
>>> my_list[:3]
[0, 1, 2]
>>> my_list[7:]
[7, 8, 9]
>>> my_list[::2]
[0, 2, 4, 6, 8]
>>> my_list[::-1]  # reversing the list
[9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

下面是使用相应的`slice`对象执行相同操作的结果：

```py
>>> s = slice(2, 5)
>>> my_list[s]
[2, 3, 4]
>>> s = slice(None, 3)
>>> my_list[s]
[0, 1, 2]
>>> s = slice(7, None)
>>> my_list[s]
[7, 8, 9]
>>> s = slice(None, None, 2)
>>> my_list[s]
[0, 2, 4, 6, 8]
>>> s = slice(None, None, -1)
>>> my_list[s]
[9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

注意，当你从列表中检索一个切片时，Python 会创建一个新的列表，这是原始列表切片的副本。注意：

```py
>>> my_list = list(range(10))
>>> my_slice = my_list[2:5]
>>> my_slice
[2, 3, 4]
```

修改切片不会影响原始列表：

```py
>>> my_slice[0] = 10
>>> my_slice
[10, 3, 4]
>>> my_list
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

同样，修改原始列表不会影响切片：

```py
>>> my_list[2] = 20
>>> my_list
[0, 1, 20, 3, 4, 5, 6, 7, 8, 9]
>>> my_slice
[10, 3, 4]
```

*向列表的切片赋值*

列表是可变的，因此你可以为列表的切片分配新的值：

```py
>>> my_list[2:5] = ['a', 'b', 'c']
>>> my_list
[0, 1, 'a', 'b', 'c', 5, 6, 7, 8, 9]

>>> my_list[:3] = ['x', 'y']
>>> my_list
['x', 'y', 'a', 'b', 'c', 5, 6, 7, 8, 9]

>>> my_list[5:] = [10, 11, 12]
>>> my_list
['x', 'y', 'a', 'b', 'c', 10, 11, 12]

>>> my_list[::2] = [1, 2, 3, 4]
>>> my_list
[1, 'y', 2, 'b', 3, 10, 4, 12]
```

你可以使用`slice`对象执行相同的操作：

```py
>>> my_list = list(range(10))

>>> s = slice(2, 5)
>>> my_list[s] = ['a', 'b', 'c']
>>> my_list
[0, 1, 'a', 'b', 'c', 5, 6, 7, 8, 9]

>>> s = slice(None, 3)
>>> my_list[s] = ['x', 'y']
>>> my_list
['x', 'y', 'a', 'b', 'c', 5, 6, 7, 8, 9]

>>> s = slice(5, None)
>>> my_list[s] = [10, 11, 12]
>>> my_list
['x', 'y', 'a', 'b', 'c', 10, 11, 12]

>>> s = slice(None, None, 2)
>>> my_list[s] = [1, 2, 3, 4]
>>> my_list
[1, 'y', 2, 'b', 3, 10, 4, 12]
```

有趣的是，新值的长度不需要与被替换的切片的长度匹配，但新值必须是一个序列。这就是用较短的序列替换切片的工作方式：

```py
>>> my_list = list(range(10))
>>> len(my_list)
10
>>> s = slice(4, None)
>>> my_list[s] = [1]
>>> my_list
[0, 1, 2, 3, 1]
>>> len(my_list)
5
```

用更长的序列替换切片时，你会得到以下结果：

```py
>>> my_list = list(range(10))
>>> len(my_list)
10
>>> s = slice(4, 7)
>>> my_list[s] = [20, 30, 40, 50, 60]
>>> my_list
[0, 1, 2, 3, 20, 30, 40, 50, 60, 7, 8, 9]
>>> len(my_list)
12
```

### 元组

与列表不同，元组是不可变的：一旦创建，就不能更改其内容。因此，你可以切片元组以创建新的元组，但不能修改其内容。与列表的情况一样，切片元组会导致创建一个新的元组。

*检索切片*

```py
>>> my_tuple = tuple(range(10))
>>> my_tuple[2:5]
(2, 3, 4)
>>> my_tuple[:3]
(0, 1, 2)
>>> my_tuple[7:]
(7, 8, 9)
>>> my_tuple[::2]
(0, 2, 4, 6, 8)
>>> my_tuple[::-1]  # reversing the tuple
(9, 8, 7, 6, 5, 4, 3, 2, 1, 0)
```

这里是使用`slice`对象执行相同操作的结果：

```py
>>> s = slice(2, 5)
>>> my_tuple[s]
(2, 3, 4)
>>> s = slice(None, 3)
>>> my_tuple[s]
(0, 1, 2)
>>> s = slice(7, None)
>>> my_tuple[s]
(7, 8, 9)
>>> s = slice(None, None, 2)
>>> my_tuple[s]
(0, 2, 4, 6, 8)
>>> s = slice(None, None, -1)
>>> my_tuple[s]
(9, 8, 7, 6, 5, 4, 3, 2, 1, 0)
```

如前所述，由于元组的不可变性，你不能为元组的切片分配新的值。尝试这样做会导致`TypeError`：

```py
>>> my_tuple[4:5] = [100]
Traceback (most recent call last):
  ...
    my_tuple[4:5] = [100]
        ~~~~~~~~^^^^^
TypeError: 'tuple' object does not support item assignment
```

### 字符串

字符串是不可变的字符序列。因此，就像元组一样，创建后不能修改。切片字符串会创建一个新的字符串。

*检索切片*

```py
>>> my_string = 'abcdefghij'
>>> my_string[2:5]
'cde'
>>> my_string[:3]
'abc'
>>> my_string[7:]
'hij'
>>> my_string[::2]
'acegi'
>>> my_string[::-1]  # reversing the string
'jihgfedcba'
```

这里是使用 `slice` 对象执行相同操作的例子：

```py
>>> s = slice(2, 5)
>>> my_string[s]
'cde'
>>> s = slice(None, 3)
>>> my_string[s]
'abc'
>>> s = slice(7, None)
>>> my_string[s]
'hij'
>>> s = slice(None, None, 2)
>>> my_string[s]
'acegi'
>>> s = slice(None, None, -1)
>>> my_string[s]
'jihgfedcba'
```

与元组一样，你不能给字符串的切片分配新值。这将导致 `TypeError`。

## 切片 NumPy 数组

[NumPy](https://numpy.org/) 数组是数据科学中用于 Python 数值计算的一种强大数据结构。你可以创建一维和二维数组，并且二维数组的索引可能相当复杂。NumPy 数组支持高级切片技术。在核心上，它们与 Python 列表切片相似，但在多维数组的情况下，切片可能变得相当复杂。

切片一维 NumPy 数组与切片 Python 列表相似，所以让我们使用之前的例子。

```py
>>> import numpy as np
>>> arr = np.array(range(10))
>>> arr[2:5]
array([2, 3, 4])
>>> arr[:3]
array([0, 1, 2])
>>> arr[7:]
array([7, 8, 9])
>>> arr[::2]
array([0, 2, 4, 6, 8])
>>> arr[::-1]  # reversing the array
array([9, 8, 7, 6, 5, 4, 3, 2, 1, 0])
```

你也可以使用 `slice` 对象：

```py
# Using slice objects
>>> s = slice(2, 5)
>>> arr[s]
array([2, 3, 4])
>>> s = slice(None, 3)
>>> arr[s]
array([0, 1, 2])
>>> s = slice(7, None)
>>> arr[s]
array([7, 8, 9])
>>> s = slice(None, None, 2)
>>> arr[s]
array([0, 2, 4, 6, 8])
>>> s = slice(None, None, -1)
>>> arr[s]
array([9, 8, 7, 6, 5, 4, 3, 2, 1, 0])
```

在多维 NumPy 数组的情况下，你可以通过指定由逗号分隔的切片来切片每个维度。让我们从二维数组开始：

```py
>>> arr2d = np.array(
...     [[0, 1, 2, 3],
...      [4, 5, 6, 7],
...      [8, 9, 10, 11],
...      [12, 13, 14, 15]]
... )
```

让我们从切片行开始：

```py
>>> arr2d[1:3]
array([[ 4,  5,  6,  7],
       [ 8,  9, 10, 11]]) 
```

现在让我们来切片列：

```py
>>> arr2d[:, 1:3]
array([[ 1,  2],
       [ 5,  6],
       [ 9, 10],
       [13, 14]])
```

现在，让我们同时切片行和列，使用范围和 `slice` 对象：

```py
>>> arr2d[1:3, 1:3]
array([[ 5,  6],
       [ 9, 10]])

>>> row_slice = slice(1, 3)
>>> col_slice = slice(1, 3)
>>> arr2d[row_slice, col_slice]
array([[ 5,  6],
       [ 9, 10]])
```

切片三维数组当然会更复杂一些：

```py
>>> arr3d = np.array([[[ 0,  1,  2], [ 3,  4,  5]], 
                      [[ 6,  7,  8], [ 9, 10, 11]], 
                      [[12, 13, 14], [15, 16, 17]]])

# Slicing along the first axis
>>> arr3d[1:]
array([[[ 6,  7,  8],
        [ 9, 10, 11]],
       [[12, 13, 14],
        [15, 16, 17]]])

# Slicing along the second axis
>>> arr3d[:, 1:]
array([[[ 3,  4,  5]],
       [[ 9, 10, 11]],
       [[15, 16, 17]]])

# Slicing along the third axis
>>> arr3d[:, :, 1:]
array([[[ 1,  2],
        [ 4,  5]],
       [[ 7,  8],
        [10, 11]],
       [[13, 14],
        [16, 17]]])

# Using slice objects for three dimensions
>>> slice1 = slice(1, None)
>>> slice2 = slice(None, 1)
>>> slice3 = slice(1, 3)
>>> arr3d[slice1, slice2, slice3]
array([[[ 7,  8]],
       [[13, 14]]])
```

如你所见，你可以沿任何维度切片数组，并组合切片来访问子数组（数组的子集）。注意，对于多维数组，使用 `slice` 对象使得切片可重用——但它也使得代码更易读。

NumPy 数组和列表工作方式的一个重要区别是，前者创建了一个视图，而不是一个新的 NumPy 数组。注意：

```py
>>> arr
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
>>> reversed_arr = arr[s]
>>> reversed_arr
array([9, 8, 7, 6, 5, 4, 3, 2, 1, 0])
>>> reversed_arr[2:4] = 99
>>> reversed_arr
array([ 9,  8, 99, 99,  5,  4,  3,  2,  1,  0])
>>> arr
array([ 0,  1,  2,  3,  4,  5, 99, 99,  8,  9])
```

如你所见，`reversed_arr` 是一个视图，所以改变它的元素（在这里，我们对其切片进行了操作）意味着改变原始数组 `arr` 中相应的元素。

上面的例子中的代码看起来比切片一维列表要复杂得多。然而，我们可以创建多维列表，然后切片也会变得复杂。因此，在多维 NumPy 数组的情况下，代码的复杂性主要来自数组的复杂性（主要是其维度），而不是切片本身的复杂性。

## 切片 Pandas DataFrame

[Pandas](https://pandas.pydata.org/) 是 Python 中用于数据操作和分析的一个强大库。它可能是 Python 数据科学中最常用的库，很难想象一个在 Python 中工作的数据科学家不熟悉 Pandas。

Pandas 中最重要的数据结构是 DataFrame (`pd.DataFrame`)。它以可读和易于理解的形式表示表格数据。

DataFrame 允许进行灵活的索引和切片操作。正如我们处理 NumPy 数组一样，我们将考虑 Pandas DataFrame 的行和列的切片。我们还将探索使用 `.loc` 和 `.iloc` 索引器进行切片，前者是基于标签的索引器，而后者是基于位置的索引器。

让我们先创建一个我们将要使用的样本 DataFrame：

```py
>>> import pandas as pd
>>> data = {
...     'A': range(10),
...     'B': range(10, 20),
...     'C': range(20, 30),
...     'D': range(30, 40)
... }
>>> labels = [
...     'a', 'b', 'c', 'd', 'e',
...     'f', 'g', 'h', 'i', 'j'
... ]
>>> df = pd.DataFrame(data, index=labels)
>>> df
   A   B   C   D
a  0  10  20  30
b  1  11  21  31
c  2  12  22  32
d  3  13  23  33
e  4  14  24  34
f  5  15  25  35
g  6  16  26  36
h  7  17  27  37
i  8  18  28  38
j  9  19  29  39
```

### 切片行

在索引和切片 Pandas DataFrame 时，你可以使用两种类型的索引：

+   `iloc`索引器，它允许基于整数位置进行索引

+   `loc`索引器，它允许基于标签位置进行索引

前者始终是一个整数，表示位置索引。换句话说，它表示数据框中行的位置，从行`0`开始。后者工作方式不同：您可以使用数字或字符串为每一行命名，然后使用这个名称——称为标签——来访问特定的行。

使用`iloc`进行位置切片

您会看到这种类型的切片与 Python 中的标准索引非常相似。您可以通过提供索引位置的范围来切片行：

```py
>>> df.iloc[2:5]
   A   B   C   D
c  2  12  22  32
d  3  13  23  33
e  4  14  24  34
```

但您也可以使用一个`slice`对象：

```py
>>> row_slice = slice(2, 5)
>>> df.iloc[row_slice]
   A   B   C   D
c  2  12  22  32
d  3  13  23  33
e  4  14  24  34
```

使用`loc`进行标签切片

标签切片是我们上面没有讨论的内容。它使用行标签而不是行位置。这种方法可能看起来比基于位置索引的方法稍微不自然一些——但它以相同的方式工作：只需提供起始索引的标签、停止索引的标签和步长即可。所以，唯一的区别是您需要使用索引的标签而不是它们的位次。

您可以使用一个范围：

```py
>>> df.loc['c':'e']
   A   B   C   D
c  2  12  22  32
d  3  13  23  33
e  4  14  24  34
```

并创建一个`slice`对象：

```py
>>> row_slice = slice('c', 'e')
>>> df.loc[row_slice]
   A   B   C   D
c  2  12  22  32
d  3  13  23  33
e  4  14  24  34
```

如您所见，这两种方法基本上以相同的方式工作。根据我的经验，您在使用`loc`时可能遇到的主要问题是忘记您应该使用标签而不是整数位置。一旦您掌握了这种区别，您可能会发现这两种方法在不同的场景下同样重要且有用。

### 切片列

列切片也可以以类似的方式完成，同时使用`iloc`和`loc`。

使用`iloc`进行位置切片

您可以通过索引位置切片列，使用一个范围：

```py
>>> df.iloc[:, 1:3]
    B   C
a  10  20
b  11  21
c  12  22
d  13  23
e  14  24
f  15  25
g  16  26
h  17  27
i  18  28
j  19  29
```

并创建一个`slice`对象：

```py
>>> slice_cols = slice(1, 3)
>>> df.iloc[:, slice_cols]
    B   C
a  10  20
b  11  21
c  12  22
d  13  23
e  14  24
f  15  25
g  16  26
h  17  27
i  18  28
j  19  29
```

使用`loc`进行标签切片

对于列，一个更直观且肯定更频繁的方法是使用标签——即列名。这种切片与行切片非常相似：

```py
# Slicing columns by column names
>>> df.loc[:, 'B':'C']
    B   C
a  10  20
b  11  21
c  12  22
d  13  23
e  14  24
f  15  25
g  16  26
h  17  27
i  18  28
j  19  29
```

您当然也可以使用一个`slice`对象：

```py
>>> slice_cols = slice('B', 'C')
>>> df.loc[:, slice_cols]
    B   C
a  10  20
b  11  21
c  12  22
d  13  23
e  14  24
f  15  25
g  16  26
h  17  27
i  18  28
j  19  29
```

### 同时切片行和列

您可以将行和列切片结合起来，检索原始数据框的特定子集。您可以使用`iloc`或`loc`索引器——但还有一种方法可以将它们结合起来。我将在最后展示这种方法。

使用`iloc`进行位置切片

通过索引位置同时切片行和列：

```py
>>> df.iloc[2:5, 1:3]
    B   C
c  12  22
d  13  23
e  14  24
```

并使用`slice`对象：

```py
>>> row_slice = slice(2, 5)
>>> col_slice = slice(1, 3)
>>> df.iloc[row_slice, col_slice]
    B   C
c  12  22
d  13  23
e  14  24
```

使用`loc`进行标签切片

让我们通过标签的范围来同时切片行和列：

```py
>>> df.loc['c':'e', 'B':'C']
    B   C
c  12  22
d  13  23
e  14  24
```

和`slice`对象：

```py
>>> row_slice = slice('c', 'e')
>>> col_slice = slice('B', 'C')
>>> df.loc[row_slice, col_slice]
    B   C
c  12  22
d  13  23
e  14  24
```

将范围和`slice`对象结合

将列的范围（行）与行的`slice`对象（列）结合没有问题：

```py
>>> df.loc['c':'e', col_slice]
    B   C
c  12  22
d  13  23
e  14  24
>>> df.loc[row_slice, 'B':'C']
    B   C
c  12  22
d  13  23
e  14  24
```

将`loc`、`iloc`、范围和`slice`对象结合

如果您需要将`loc`和`iloc`结合起来——例如，当您需要为行提供位置索引而列提供名称时——您不能在一次使用`loc`或`iloc`时完成。但您可以在所需的任何配置中将它们结合起来。考虑以下示例——以同样的方式，您可以使用所需的任何配置：

```py
>>> df.iloc[2:5].loc[:, 'B':'C']
    B   C
c  12  22
d  13  23
e  14  24
>>> df.iloc[slice(2, 5)].loc[:, slice('B', 'C')]
    B   C
c  12  22
d  13  23
e  14  24
>>> df.loc[slice('c', 'e'].loc[:, 'B':'C']
    B   C
c  12  22
d  13  23
e  14  24
>>> df.loc['c':'e'].iloc[:, 1:3]
    B   C
c  12  22
d  13  23
e  14  24
```

### 切片 MultiIndex 数据框

Pandas 支持行和列的 `MultiIndex`。简单来说，你可以将 `MultiIndex` 数据框视为具有多个索引级别的数据框，因此具有层次结构。

对于此类数据框的切片稍微复杂一些——毫不奇怪，因为此类数据框本身更复杂，导致数据框的结构更复杂。

首先，让我们创建一个具有多级索引的数据框，以便在我们的例子中使用：

```py
>>> import pandas as pd
>>> import numpy as np
>>> arrays = [
...     np.array(['bar', 'bar', 'baz',
...               'baz', 'foo', 'foo',
...               'qux', 'qux']),
...     np.array(['one', 'two', 'one',
...               'two', 'one', 'two',
...               'one', 'two'])
... ]
>>> df = pd.DataFrame(np.random.randn(8, 4), index=arrays)
>>> df # doctest: +SKIP
                0         1         2         3
bar one -0.577668 -1.139747  0.496755 -0.446453
    two -0.605031  1.680358  0.883295  1.708469
baz one  1.451471  1.550376  0.696019  0.448952
    two -0.426963  0.832027  1.228606 -0.951508
foo one -0.153662  0.119935 -1.082593  0.574666
    two  1.469598  1.481410 -0.355338 -0.420283
qux one -1.538192 -0.099278 -0.379863  0.998112
    two  0.087206  1.406255 -0.520470  0.703503
```

（我们不得不跳过 `doctest`，因为在代码的每次运行中，数据框将包含不同的伪随机数。）

`df` 数据框有两级索引行：第一级包含四个索引（`'bar'`、`'baz'`、`'foo'` 和 `'qux'`），第二级包含两个索引：`'one'` 和 `'two'`。你可以对每个级别以及两个级别都使用切片。

这就是如何通过索引的第一级来选择行的方式：

```py
>>> df.loc['bar'] # doctest: +SKIP
            0         1         2         3
one -0.577668 -1.139747  0.496755 -0.446453
two -0.605031  1.680358  0.883295  1.708469
```

在这个例子中，`df.loc['bar']` 选择了索引第一级为 `'bar'` 的所有行。同样的方式，你可以对数据框进行切片：

```py
>>> df.loc['bar':'baz'] # doctest: +SKIP
                0         1         2         3
bar one -0.577668 -1.139747  0.496755 -0.446453
    two -0.605031  1.680358  0.883295  1.708469
baz one  1.451471  1.550376  0.696019  0.448952
    two -0.426963  0.832027  1.228606 -0.951508
```

当使用 `df.loc[slice('bar', 'baz')]` 时，你会得到相同的效果。

接下来是一个更高级的概念：为了通过第二个索引级别进行索引而不指定第一个级别，需要使用 `.xs()` 方法：

```py
>>> df.xs('one', level=1) # doctest: +SKIP
                0         1         2         3
bar one -0.577668 -1.139747  0.496755 -0.446453
baz one  1.451471  1.550376  0.696019  0.448952
foo one -0.153662  0.119935 -1.082593  0.574666
qux one -1.538192 -0.099278 -0.379863  0.998112
>>> df.xs('two', level=1)# doctest: +SKIP
      0         1         2         3
bar two -0.605031  1.680358  0.883295  1.708469
baz two -0.426963  0.832027  1.228606 -0.951508
foo two  1.469598  1.481410 -0.355338 -0.420283
qux two  0.087206  1.406255 -0.520470  0.703503
```

注意，常规的范围在这里不起作用：

```py
>>> df.xs('one':'two', level=1) 
  File "<stdin>", line 1
    df.xs('one':'two', level=1)
               ^
SyntaxError: invalid syntax
```

然而，`slice` 对象将：

```py
>>> df.xs(slice('one', 'two'), level=1)# doctest: +SKIP
            0         1         2         3
bar -0.577668 -1.139747  0.496755 -0.446453
bar -0.605031  1.680358  0.883295  1.708469
baz 1.451471  1.550376  0.696019  0.448952
baz -0.426963  0.832027  1.228606 -0.951508
foo -0.153662  0.119935 -1.082593  0.574666
foo 1.469598  1.481410 -0.355338 -0.420283
qux -1.538192 -0.099278 -0.379863  0.998112
qux 0.087206  1.406255 -0.520470  0.703503
```

这里，我们得到了整个数据框，因为我们只有两个二级标签，但我确信你明白了这个要点。注意，结果数据框没有 `MultiIndex`，因此可能难以处理——我们完全失去了第二级，这在大多数情况下是相当不幸的。

你也可以同时切片索引的两个级别：

```py
>>> df.loc[('bar':'baz', 'one')] # doctest: +SKIP
0    0.680878
1    1.177134
2   -1.054265
3   -0.681924
Name: (bar, one), dtype: float64
```

这选择了索引第一级为 `'bar'` 且第二级为 `'one'` 的特定行。

### 概述

如您所见，Pandas 数据框支持使用 `iloc` 进行基于位置的索引和 `loc` 进行基于标签的索引的强大且灵活的切片操作。您可以切片行、列或两者以检索数据框的子集。您可以使用范围和 `slice` 对象——但请记住，如果您只使用特定的切片一次，后者将意味着代码运行得更慢。然而，在一种情况下，即使用 `.xs()` 方法时，常规的范围不起作用，您需要使用 `slice` 对象。

由于我们正在讨论 Pandas 数据框，你应该记住切片列的一个重要限制。每次当你为一个切片指定列的范围时，你假设：

+   在位置切片的情况下，这些特定的列始终位于数据框中的相同位置，

+   在基于标签的切片的情况下，列确实有这些特定的名称，并且它们在数据框中的位置与定义切片时的顺序相同。

在数据科学中，这些假设可能是危险的。因此，在可能的情况下，你应该优先提供一串列名而不是它们的切片。这样，实际上并不重要的是数据框是否有这种特定的结构——重要的是它有这些特定的列，它们的位置并不重要。看：

```py
>>> df_reordered = df.filter(['B', 'C', 'A', 'D'])
>>> cols = ['B', 'C', 'D']
>>> df_reordered.loc[:, cols]
    B   C   D
a  10  20  30
b  11  21  31
c  12  22  32
d  13  23  33
e  14  24  34
f  15  25  35
g  16  26  36
h  17  27  37
i  18  28  38
j  19  29  39
```

然而，当你使用一个范围（或`slice`对象）时，你可能会感到惊讶：

```py
>>> df_reordered.loc[:, 'B':'D']
    B   C  A   D
a  10  20  0  30
b  11  21  1  31
c  12  22  2  32
d  13  23  3  33
e  14  24  4  34
f  15  25  5  35
g  16  26  6  36
h  17  27  7  37
i  18  28  8  38
j  19  29  9  39
```

这给我们数据科学带来了一个重要的教训：在可能的情况下，避免对数据进行特定的结构假设。相反，使用一种将提供（或执行）你所需要的功能的方法，而无需做出这样的假设。

> 在可能的情况下，避免对数据的特定结构做出假设。相反，使用一种将提供（或执行）你所需要的功能的方法，而无需做出这样的假设。

因此，在可能的情况下，避免对数据框的特定结构做出假设。相反，提供所需的行或列的序列。

> 在可能的情况下，避免对数据框的特定结构做出假设。相反，提供所需的行或列的序列。

还有一件事。与 NumPy 数组一样，Pandas 数据框的切片是一个视图，而不是一个新的数据框：

```py
>>> import pandas as pd
>>> df = pd.DataFrame(
...     {
...         'A': range(3),
...         'B': range(3, 6),
...         'C': range(6, 9),
...         'D': range(9, 12)
...     },
...     index=['a', 'b', 'c']
... )
>>> df
   A  B  C   D
a  0  3  6   9
b  1  4  7  10
c  2  5  8  11
>>> df_slice = df.loc['a':'c', 'B':'D']
>>> df_slice
   B  C   D
a  3  6   9
b  4  7  10
c  5  8  11
>>> df_slice.loc[:, 'B'] = 99
>>> df_slice
    B  C   D
a  99  6   9
b  99  7  10
c  99  8  11
>>> df
   A   B  C   D
a  0  99  6   9
b  1  99  7  10
c  2  99  8  11
```

## 自定义序列的切片

你可以为自定义的序列类似对象（数据容器）实现切片机制。为了做到这一点，你需要在你的类中实现所需的特殊方法。这样，这样的类将支持与 Python 内置切片语法集成的切片。

这些方法是`__getitem__`和`__setitem__`方法。前者应该允许处理`slice`对象。如果你的序列是可变的，`__setitem__`方法也应该处理它们。

### 创建可切片的自定义序列

让我们实现一个带标签的列表。为了使其名称与命名元组保持一致，我们将它命名为`NamedList`。目的是使用户能够使用位置索引和标签索引来索引和切片其实例——就像一个常规列表一样。你将看到，实现这种机制将给类增加一些复杂性。

这是此类的一个示例实现：

```py
from typing import Union, Any

IndexType = Union[int, slice, str]

class IncorrectLabelsError(Exception):
    """Exception raised for incorrect labels in NamedList."""

class NamedList:
    """A labeled list.

    This custom sequence class supports both positional
    and label-based indexing.
    """

    def __init__(self, values: list[Any], labels: list[str]):
        if len(values) != len(labels):
            raise IncorrectLabelsError(
                'Values and labels must be of the same length.'
            )
        self.values = values
        self.labels = labels
        self.label_to_index = {
             label: idx
             for idx, label in enumerate(labels)
         }

    def _convert_label_slice_to_index_slice(
        self,
        label_slice: slice
    ) -> slice:
        """Convert a label-based slice to an index-based slice."""
        start_label = label_slice.start
        stop_label = label_slice.stop
        step = label_slice.step

        start_idx = (
            self.label_to_index[start_label]
            if start_label is not None else None
        )
        stop_idx = (
            self.label_to_index[stop_label] + 1
            if stop_label is not None else None
        )
        return slice(start_idx, stop_idx, step)

    def __getitem__(
        self,
        index: Union[IndexType, list[str]]
    ) -> Union[Any, 'NamedList']:
        if isinstance(index, int):
            return self.values[index]
        elif isinstance(index, slice):
            if self._is_start_or_stop_str(index):
                index = self._convert_label_slice_to_index_slice(index)
            return NamedList(self.values[index], self.labels[index])
        elif isinstance(index, str):
            idx = self.label_to_index[index]
            return self.values[idx]
        elif isinstance(index, list):
            if all(isinstance(i, str) for i in index):
                idxs = [self.label_to_index[i] for i in index]
                return NamedList([self.values[i] for i in idxs], index)
            else:
                raise TypeError(
                    'All elements of the list with labels '
                    'must be strings.'
                )
        else:
            raise TypeError('Invalid argument type.')

    def __setitem__(self, index: IndexType, value: Any) -> None:
        if isinstance(index, int):
            self.values[index] = value
        elif isinstance(index, slice):
            if self._is_start_or_stop_str(index):
                index = self._convert_label_slice_to_index_slice(index)
            if isinstance(value, NamedList):
                self.values[index] = value.values
                self.labels[index] = value.labels
            elif isinstance(value, list):
                self.values[index] = value
            else:
                raise TypeError(
                    'Assigned value must be a list or NamedList.'
                )
        elif isinstance(index, str):
            idx = self.label_to_index[index]
            self.values[idx] = value
        else:
            raise TypeError('Invalid argument type.')

    @staticmethod
    def _is_start_or_stop_str(index: slice) -> bool:
        start_is_str = isinstance(index.start, str)
        stop_is_str = isinstance(index.stop, str)
        return start_is_str or stop_is_str

    def __repr__(self) -> str:
        return (
            f'NamedList(values={self.values},'
            f' labels={self.labels})'
        )
```

让我们使用这个类：

```py
>>> values = [10, 20, 30, 40, 50]
>>> labels = ['a', 'b', 'c', 'd', 'e']
>>> nl = NamedList(values, labels)
>>> nl['c']
30
>>> nl[['b', 'e']]
NamedList(values=[20, 50], labels=['b', 'e'])
```

现在，让我们看看它是如何与切片一起工作的：

```py
>>> nl[2:4]
NamedList(values=[30, 40], labels=['c', 'd'])
>>> nl[['b', 'e']]
NamedList(values=[20, 50], labels=['b', 'e'])
>>> nl[slice('a', 'c')]
NamedList(values=[10, 20, 30], labels=['a', 'b', 'c'])
```

这就是设置的工作方式，包括切片：

```py
>>> nl['b'] = 25
>>> nl[1] = 15
>>> nl[1:3] = NamedList([35, 45], ['b', 'c'])
>>> nl
NamedList(values=[10, 35, 45, 40, 50], labels=['a', 'b', 'c', 'd', 'e'])
```

注意，创建`NamedList`实例的切片会创建一个新的对象，而不是一个视图：

```py
>>> values = [10, 20, 30, 40, 50]
>>> labels = ['a', 'b', 'c', 'd', 'e']
>>> nl = NamedList(values, labels)
>>> nl_slice = nl[slice('a', 'd')]
>>> nl_slice
NamedList(values=[10, 20, 30, 40], labels=['a', 'b', 'c', 'd'])
>>> nl_slice['b'] = 99
>>> nl_slice
NamedList(values=[10, 99, 30, 40], labels=['a', 'b', 'c', 'd'])
>>> nl
NamedList(values=[10, 20, 30, 40, 50], labels=['a', 'b', 'c', 'd', 'e'])
```

正如你所见，更新一个切片并没有影响原始的`NamedList`。因此，在这个上下文中，我们的命名列表的行为与列表和元组相同——实例的切片创建了一个新对象——而不是像 NumPy 数组或 Pandas 数据框，它们的切片创建的是视图而不是新对象。

让我们分析一下代码。该类支持基于位置和基于标签的索引和切片。当需要处理具有有意义标签的元素序列时，这种功能非常有用。

注意，我们实现了一个自定义异常类[`IncorrectLabelsError`](https://towardsdatascience.com/should-we-use-custom-exceptions-in-python-b4b4bca474ac)，当用户提供了错误的标签时使用。

`.__init__()`方法使用`values`和`labels`初始化`NamedList`。它检查`values`和`labels`列表的长度是否相同；如果不相同，它将引发`IncorrectLabelsError`。该方法还创建一个字典`label_to_index`，用于将标签映射到它们对应的索引。

为了将标签切片转换为位置索引切片，我们实现了一个`._convert_label_slice_to_index_slice()`方法。它将`start`和`stop`标签映射到它们各自的索引，并使用这些索引创建一个新的`slice`对象。如果没有这个方法，这个类就不能与标签切片一起工作——尽管它可以与索引切片一起工作。注意，我们把这个方法设为私有，因为用户不应该使用它——它仅用于内部使用。

`.__getitem__()`方法旨在处理使用各种类型的索引检索元素：

+   *整数索引*：该方法返回指定位置上的值。

+   *切片*：如果需要，该方法将基于标签的切片转换为基于索引的切片。如果切片已经是位置切片，它将直接切片`values`和`labels`列表。最终，该方法返回一个新的包含切片值和标签的`NamedList`。

+   *字符串标签*：该方法使用标签来查找相应的索引，返回该索引的值。

+   *标签列表*：该方法将标签转换为索引，返回一个新的包含相应值和标签的`NamedList`。

+   如果提供的索引类型不受支持，该方法将引发`TypeError`。

现在，让我们看看`.__setitem__()`方法，它处理使用各种类型的索引和切片进行值赋值：

+   *整数索引*：该方法设置指定位置上的值。

+   *切片*：如果需要，该方法将基于标签的切片转换为基于索引的切片。它支持从另一个`NamedList`或标准列表中分配值。

+   *字符串标签*：该方法使用字符串标签来查找相应的索引，设置该索引的值。

+   如果提供的索引类型或分配的值类型不受支持，该方法将引发`TypeError`。

注意名为`._is_start_or_stop_str()`的私有静态方法。这是一个辅助方法，用于避免在`.__getitem__()`和`.__setitem__()`方法中重复相同的代码。多亏了这个方法，这些类的代码更短、更干净。该方法有一个独立且信息丰富的名称，这使得代码易于阅读。我们可以通过以下行来避免使用它：

```py
if isinstance(index.start, str) or isinstance(index.stop, str):
```

我之所以没有这样做，是因为这么长的行（代码 76 个字符加上缩进）在这个文章中看起来不太好。我可以将它们拆分：

```py
if (
    isinstance(index.start, str)
     or isinstance(index.stop, str)
):
```

但是，我决定使用一个私有静态方法可以使代码更简洁。然而，通常情况下，不要害怕这些长行，因为它们符合最严格的 Python 行长度限制，即 79 个字符。

最后，我们实现了 `.__repr__()` 方法，以提供实例的字符串表示。

**注意**：`NamedList` 类扩展了 Python 的切片和索引功能，以支持对数据的基于位置和基于标签的访问。实现的切片功能在数据科学中可能特别有用，因为数据元素具有有意义的标签，这可以使得代码更加直观和易读。然而，*不要使用这个类*！它肯定没有优化，因此会非常慢。我在这里展示它只是为了说明我们如何为自定义数据容器实现切片机制。

## 结论

在本文中，我们探讨了 Python 中可用于各种数据结构的切片技术，从基本的列表和元组到更复杂的 NumPy 数组和 Pandas 数据框。我们看到了切片如何强大和灵活，它允许高效且直观地操作数据。

我们特别关注了切片操作，这涉及到使用 `start:stop:step` 语法或切片对象来选择连续的元素子集。切片操作不同于索引，它包括布尔索引和 NumPy 数组以及 Pandas 数据框和序列的复杂索引等方法。不要混淆这两种技术，因为它们可以以不同的方式完成，并且用于实现不同的目的。

当你可以使用范围而不是切片对象时，请这样做——它会更快，并且通常——尽管不是总是如此，正如我们通过三维 NumPy 数组所看到的——更易读。当需要保留并重复使用切片时，请使用切片对象。有趣的是，我们发现有一种情况是范围不起作用，而相应的切片对象却可以——这是在 `pd.DataFrame.xs()` 方法中，我们使用它来切片 Pandas 数据框的第二级，具有两级 MultiIndex——或者更一般地说，用于切片 Pandas 数据框的特定级别。

重要的是，我们已经讨论了切片的限制。在数据科学中，我们应该始终努力实现尽可能健壮的代码，有时切片操作可能不够健壮，可能会导致意外的行为。这是因为切片假设数组或数据框中的列或行以特定顺序排列，改变这种顺序可能会改变切片的输出。因此，在可能的情况下，最好使用直接列名而不是它们的切片，除非你确定这样的切片始终是正确的。

> 在数据科学中，我们应该始终努力实现尽可能健壮的代码，有时切片操作可能不够健壮，可能会导致意外的行为。

对于行的情况，通常来说风险要小得多，因为我们很少像对列那样对特定的行产生强烈的依赖。然而，当行具有有意义的标签时——例如，国家名称——这种情况可能会发生。你可以使用以下规则：如果在转置数据框后得到一个有意义的数据框，行标签和列标签一样重要。在这种情况下，在切片这些行之前请三思。

我们还讨论了如何在自定义数据容器中实现切片，即`NamedList`类。我们实现了一种机制，它扩展了典型的 Python 切片，以支持基于位置和基于标签的索引。然而，请注意，这个类并不是为了性能优化，而是纯粹为了教育目的。希望这个例子能帮助你掌握在需要在你自定义数据容器中实现切片时的操作方法。

感谢阅读，祝您切片愉快！
