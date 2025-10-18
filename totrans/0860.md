# 使用 Python 优化数据分析中的内存消耗 – 从 400 到 0.1

> 原文：[`towardsdatascience.com/optimizing-memory-consumption-for-data-analytics-using-python-from-400-to-0-1-4085108af497`](https://towardsdatascience.com/optimizing-memory-consumption-for-data-analytics-using-python-from-400-to-0-1-4085108af497)

![由作者在 Canva 创建](img/ad29b220c5d56d640ebac8b178334293.png)

由作者在 Canva 创建

有很多文章告诉我们如何提高我们代码的性能。当然，性能是关键的，尤其是在我们使用 Python 进行数据分析活动时。

然而，我已提出内存消耗在处理大型数据集或有限硬件资源运行我们的作业时也很重要，有时甚至更重要。

在这篇文章中，我将介绍几种在常见数据分析活动中减少内存消耗而不会降低性能的有效技巧。

## 1. 内存消耗测量

![由作者在 Canva 创建](img/3fc7356e30a9a9d747f8d1f4f89c3101.png)

由作者在 Canva 创建

在我能够分享任何减少内存消耗的技巧之前，我们需要测量它的方法。上周，我写了一篇文章，详细介绍了几种测量内存消耗的方法。如果你感兴趣，请查看。

> [**如何评估我的 Python 代码的内存消耗**](https://towardsdatascience.com/how-i-assess-the-memory-consumption-of-my-python-code-7e890c0b2709)

如果你不想阅读上面的文章，那也行。我会列出本文中将要使用的方法。

### 1.1 Python 内置的“获取大小”

Python 有一个内置的函数可以测量变量的内存消耗。这个函数在`sys`模块中。请参见下面的示例。

```py
import sys
x = [1, 2, 3, 4, 5]
print(f"Size of list: {sys.getsizeof(x)} bytes")
```

![](img/b94ab689316590bcd683a97339f74a00.png)

### 1.2 内存分析器

大多数时候，我们可能会遇到更复杂的情况。而不是测量单个变量的大小，我们可能对在整个执行过程中内存消耗看起来如何更感兴趣。

在这种情况下，我们可以利用一些第三方库，例如**内存分析器**。我们还可以从 PyPI 中再次安装它。

```py
pip install memory_profiler
```

让我们尝试一个简单的例子，并使用内存分析器来测量内存消耗。

```py
from memory_profiler import memory_usage

def my_function():
    a = 'Towards Data Science' * (10**7)
    return a

mem_usage = memory_usage((my_function,))
print(f"Memory usage: {max(mem_usage) - min(mem_usage)} MB")
```

![](img/5d1dc10da03e74a74aaddaf00d246433.png)

在上面的代码中，我们从`memory_profiler`模块导入了`memory_usage`函数。然后，我们可以创建一个示例函数`my_function()`并让它执行消耗一些内存的计算。

之后，我们调用`memory_usage()`函数并将函数名传递给它。请注意，该函数接受一个**元组**作为其参数。该元组将函数名作为其第一个元素。在函数名之后，我们可以传递函数需要的参数。但所有参数都需要放入另一个嵌套元组中。

## 2. 使用生成器而不是列表

![由作者在 Canva 中创建](img/e0fd3e2d14be631018aa322b6d0838bc.png)

由作者在 Canva 中创建

你一定在其他文章中看到过这个建议。它们告诉你使用生成器而不是列表来提高效率。然而，在我的文章中，我将不仅给你建议，还会提供示例和证据。

在做任何事情之前，让我们创建一个函数来模拟数据处理工作。

```py
def process_with_list(size):
    data = [i for i in range(size)]
    result = sum(data)
    return result
```

函数接受一个参数来决定模拟的大小。函数体使用`size`参数来生成一个 Python 列表并计算其总和。

现在，让我们重写这个函数，保持与列表版本相同的一切，但使用生成器。

```py
def process_with_generator(size):
    data = (i for i in range(size))
    result = sum(data)
    return result
```

为了确保它们产生相同的结果，我们可以运行它们。

```py
size = 10**7
process_with_list(size)
process_with_generator(size)
```

![](img/a3f58fd06696c0cd5f1b20cb880e3932.png)

现在，让我们检查这两个实现的内存消耗和性能。

```py
import time
from memory_profiler import memory_usage
```

让我们导入`time`模块来测量函数的执行时间。此外，我们需要导入`memory_profiler`库来测量两个函数的内存消耗。请记住，如果你还没有安装它，请运行`pip install memory_profiler`。

```py
# List version implementation
print("Metrics for the list version")
start_time = time.time()
mem_usage = memory_usage((process_with_list, (size,)), interval=0.1)
end_time = time.time()

print(f"Using lists:")
print(f"Memory usage: {max(mem_usage) - min(mem_usage):.2f} MB")
print(f"Execution time: {end_time - start_time:.2f} secondsn")
```

```py
# Generator version implementation
print("Metrics for the generator version")
start_time = time.time()
mem_usage = memory_usage((process_with_generator, (size,)), interval=0.1)
end_time = time.time()

print(f"Using generators:")
print(f"Memory usage: {max(mem_usage) - min(mem_usage):.2f} MB")
print(f"Execution time: {end_time - start_time:.2f} seconds")
```

上面的两个代码片段结构完全相同，它们将分别测量函数。**性能测量**是通过在函数执行前后获取时间戳来完成的。然后，通过`memory_profiler`的`memory_usage()`函数来测量函数执行的内存消耗。

这里是结果。

![](img/4b3e612e801cd59f70175c5199e5488d.png)

可以看到，性能即将相似，但内存消耗差异显著！想象一下，如果我们处理的是更大的数据集，这个小优化可以为我们节省几个 GB 的 RAM 资源。这意味着金钱，尤其是在我们使用基于云的 PAGY 资源时。

> 如果你对为什么生成器的内存消耗与列表如此不同感兴趣，请告诉我；我可能会写另一篇文章进行深入探讨。

## 3. 高效的数据结构

![由作者在 Canva 中创建](img/38ae0203c833394720e668adf89d8ec3.png)

由作者在 Canva 中创建

另一个重要的优化来减少内存消耗是考虑我们使用的数据结构。尽管 Python 列表和集合是很好的例子，但我希望在我的文章中提供更多实用的例子。

如果你是一名数据分析师或数据科学家，你一定使用过 Pandas 进行数据处理。当我们处理临时数据分析和 EDA 任务时，使用更方便的方法是完全正常的。然而，如果我们的代码是解决方案或应用程序的一部分，需要部署到生产环境，我们必须仔细考虑内存消耗。

让我们使用 Pandas 模拟一个数据处理函数。为了简化案例，下面的代码将仅创建一个包含一些数字的 Pandas DataFrame，然后计算所有数字的总和。

```py
def process_with_dataframe(size):
    data = pd.DataFrame({'numbers': range(size)})
    result = data['numbers'].sum()
    return result
```

我猜你可能和我一样。在使用 Pandas 时，我们喜欢使用 DataFrame 解决所有问题。然而，对于这样一个数字容器，我们也可以使用 Pandas Series 来实现这一点。

```py
def process_with_series(size):
    data = pd.Series(range(size))
    result = data.sum()
    return result
```

再次强调，两个函数的结果必须相同。请放心。

![图片](img/3bfb29bff1c0e685baed65746a933745.png)

然后，让我们测量性能和内存使用情况。

```py
size = 10**7

# Metrics for DataFrame version
start_time = time.time()
mem_usage_dataframe = memory_usage((process_with_dataframe, (size,)), interval=0.1)
end_time = time.time()
dataframe_time = end_time - start_time
dataframe_memory = max(mem_usage_dataframe) - min(mem_usage_dataframe)

print(f"Using DataFrame:")
print(f"Memory usage: {dataframe_memory:.2f} MB")
print(f"Execution time: {dataframe_time:.2f} seconds")

# Metrics for Series version
start_time = time.time()
mem_usage_series = memory_usage((process_with_series, (size,)), interval=0.1)
end_time = time.time()
series_time = end_time - start_time
series_memory = max(mem_usage_series) - min(mem_usage_series)

print(f"Using Series:")
print(f"Memory usage: {series_memory:.2f} MB")
print(f"Execution time: {series_time:.2f} seconds")
```

测量方法与上述列表 v.s. 生成器示例中的方法完全相同。以下是结果。

![图片](img/6591536575d58aa9093b9793657a2394.png)

可以看出，使用 Series 的性能略优于使用 DataFrame。更重要的是，Series 函数的内存消耗大约是 DataFrame 函数的一半！

这种更有效的内存使用的主要原因是 DataFrame 和 Series 之间的数据结构差异。基本上，DataFrame 将同时具有行和列，而 Series 只关注列，因此与前者相比，它的开销更少。

如果这样的代码是生产环境中的解决方案的一部分，它可能每年都能节省很多钱。

## 4. 在 Pandas 中使用分类类型

![由 Canva 作者创建](img/87e0fe8baf263ebf7180f7724cb51f7b.png)

由 Canva 作者创建

我想强调的另一个技巧是 Pandas 中的分类类型。作为 Python 中最受欢迎的数据分析库之一，你可能或可能不知道，除了像 "int"、"string" 和 "float" 这样的常规数据类型之外，还有一个 "分类类型" 可用。

基本上，当我们有一个统计上为分类类型的列，但该列中的值实际上是字符串时，将列从字符串类型转换为分类类型将显著减少内存消耗。

例如，请参阅下面的代码，该代码生成一个示例 DataFrame。列 `A` 是分类类型，其值是从列表中的四个字符串中随机选择的。

```py
import pandas as pd
import numpy as np
import sys

df = pd.DataFrame({
    'A': np.random.choice(['foo', 'bar', 'baz', 'qux'], size=size),
    'B': range(10**7)
})
```

这次，我们不需要使用内存分析器，因为使用 `sys.getsizeof()` 函数测量 DataFrame 的大小会容易得多。

```py
mem_before = sys.getsizeof(df)
print(f"Memory usage for string type: {mem_before / (1024 * 1024):.2f} MB")
```

![图片](img/394c0912c725bdda57f1a2ac12151ead.png)

它显示 DataFrame 的大小为 648.5MB。当然，这些都占用了我们的内存。

现在，让我们将列 `A` 转换为分类类型并再次进行测量。

```py
# Convert column A to categorical type
df['A'] = df['A'].astype('category')

mem_after = sys.getsizeof(df)
print(f"Memory usage for categorical: {mem_after / (1024 * 1024):.2f} MB")
```

![图片](img/6126dd334f5eca26f53d17e51154ff01.png)

将列从字符串类型转换为分类类型后，内存消耗降至 87%！

### 为什么分类类型需要更少的空间？

理解背后的原因并不困难。我们可以使用 `df['A'].cat` 来访问分类列的一些特殊属性。

```py
df['A'].cat.categories
```

![图片](img/c3d3ca8fa14e7072e1ef5d1b92b59c69.png)

我们可以看到，该列分别存储了类别的字符串值。然后，让我们通过访问`codes`属性来看看“编码”。

```py
df['A'].cat.codes[:10]
```

我放置`[:10]`的原因是为了限制输出中的行数，因为我们在这个数据框中有 10⁷行。

```py
print(f"Row Num | Coden{df['A'].cat.codes[:10]}")
```

![由作者在 Canva 中创建](img/ebb62ecebbf12408f91d9514e61dc971.png)

可以看出，分类类型列将使用分类字符串列表的索引来编码字符串值。换句话说，而不是重复 10⁷次字符串值，它们被转换成小的整数，这显然会需要更少的内存空间。

另一个需要注意的是，我们只应该将分类类型用于分类类型列。换句话说，如果你的列是自由文本，将其转换为分类类型是没有意义的，这可能会增加更多的复杂性。

一些例子，如“国家名称”、“城市名称”和“性别”是作为分类类型的好例子，而“名字”和“地址”则不应该分类。列的基数是决定列是否应该分类的重要标准。如果这个列中的大多数值在这个列中重复多次，它应该是分类的。否则，它不应该。

## 摘要

![由作者在 Canva 中创建](img/c28d230b22922a0dd147cade1a1d0cb3.png)

由作者在 Canva 中创建

在这篇文章中，我首先介绍了两种测量我们代码内存消耗的方法。然后，有四个有效的建议。如果我们适当地使用它们，它们将帮助我们减少内存使用。因此，我们正在开发的解决方案将能够在相对较少的硬件资源上运行，以降低成本。有时，我们甚至可以将一个永远挂起的代码脚本转换成可运行的。希望这能有所帮助！
