# Big O – 实用方法

> 原文：[`towardsdatascience.com/big-o-a-practical-approach-319a6a3c8b27`](https://towardsdatascience.com/big-o-a-practical-approach-319a6a3c8b27)

![来源：https://www.pexels.com/photo/wooden-picnic-bench-beside-the-lake-9367323/](img/f33e3f5ce8f5376d6ba62adafde6021a.png)

来源：[`www.pexels.com/photo/wooden-picnic-bench-beside-the-lake-9367323/`](https://www.pexels.com/photo/wooden-picnic-bench-beside-the-lake-9367323/)

通过这篇文章，我旨在提高我们数据专业人士的 Big O 素养。我们经常在软件工程（SWE）和数据领域之间进行比较。虽然这两个领域都应用了一些最佳实践（如版本控制、错误处理和测试），但根据我的个人经验，数据角色似乎在编写高效代码方面落后于 SWE 角色。更具体地说，是实施和检查高效代码的心态。我个人过去曾经犯过这样的错误——如果我的脚本中的代码按预期运行并优雅地处理错误，我会认为它是“完整的”。我相信任何创建生产级代码的人，无论职位如何，都有责任确保他们的代码在运行时是高效的。

我知道在数据相关领域有许多人已经实施了 Big O 的最佳实践。通过与同行交流，这些人大多是那些与软件工程师紧密合作的个体，因此他们处于能够“吸收”这些方法的位置。这与那些在孤岛式数据团队工作的人形成对比。虽然我只能推测为什么这种最佳实践在数据领域没有得到如此迅速的采用，但我认为很大一部分原因在于我们到达当前职位所走的路径。我自己，作为一个“职业转换者”进入数据领域（我之前在保险行业工作），Big O 和高效代码的概念并没有包含在我所学习的任何课程中。只有当我开始在一个非常小的数据团队中作为专业数据科学家工作时，我才开始意识到编写高效代码的影响。那些在笔记本中运行所有实验并依赖软件工程师或 ML-Ops 专业人员将他们的代码和模型部署到生产环境中的数据专业人士，也会处于类似的位置，因为代码优化并不一定属于他们的职责范围（尽管我真的认为它应该如此）。

我们推送到生产的每一行代码都应该有目的，通常这个目的就是运行一个进程或某种形式的 I/O 操作。这些进程需要花费金钱（许多云计算计费模型遵循“按使用付费”的业务模式）。即使是像 Go 语言中可用的优秀 linters 也不会告诉你如何重新配置你的低效代码…

我写这篇文章的目的是希望激发你，鼓励你在编写/审查自己的代码或他人的代码时，稍微转变一下思维方式。最终，我相信更多的数据专业人士应该问自己以下问题：“我的代码是否高效？”

对于那些刚开始学习大 O 符号（发音为“big oh”）的人来说，我还会提供一个关于大 O 符号是什么以及如何将其应用于流行算法以使我们的代码更高效的概述。

再次强调，我的目的是让你思考如何改进你的代码，从而在各自的领域变得更加全面和高效。即使你是一个经验丰富的专业人士，有很多年的编码经验，我认为这篇文章仍然会对你有所帮助。本文中的代码仅作为参考，以展示实现可能的样子。看到不同时间复杂度的代码表示，在我学习这个主题时帮助最大，所以我将采用同样的方法。如果你能通过使用大 O 符号客观地讨论你代码的性能——我将认为这是一个胜利。如果你养成确保你的代码和同伴的代码高效的习惯……那就更好了 🙂

也请随意将这篇文章加入书签，用作参考文档。

让我们开始吧。

* * *

我发现对大 O 定义的理解存在一个普遍的误解。我们并不是试图定义代码块运行的速度有多快——这个问题涉及到太多未知变量——我们在运行哪个版本的 Python，你的机器有多快，你有多少 CPU，从磁盘访问加载代码到 Python 解释器的速度有多快，你的 RAM 有多快，你从内存中获取变量的速度有多快等等。等等？相反，我们是在回答以下问题：

> 随着输入大小的增长，运行这段代码需要多长时间？

最终，当我们编写代码时，我们希望构建的软件运行得快，即使在处理大量数据时也能保持快速。

熟悉大 O 符号主题的人可能已经见过类似下面的图像。对于那些刚开始学习这个主题的人来说——绿色被认为是好的。具有这些时间复杂度的算法在输入大小增长时扩展得很好。红色是坏的。再次强调，目的是观察随着输入大小的增长，运行时间是如何变化的：

![](img/15652cb8c6a3ce8384c87fc60d38e97f.png)

这里是上述可视化的代码——你可以随意调整这些值：

```py
import matplotlib.pyplot as plt
import numpy as np
import math
import scipy.special

inputs = np.linspace(1, 5, 100)
inputs_for_factorial = np.linspace(1, 5, 20)  # Reduce range for factorial - as this would take a while otherwise

runtime_O_1 = np.ones_like(inputs)
runtime_O_n = inputs
runtime_O_nlogn = inputs * np.log(inputs)
runtime_O_n2 = np.square(inputs)
runtime_O_2n = np.power(2, inputs)
runtime_O_n_fact = scipy.special.factorial(inputs_for_factorial)

plt.figure(figsize=(12, 8))

plt.plot(inputs, runtime_O_1, color='green')
plt.text(5, 1, 'O(1)', color='black', va='center', ha='right')

plt.plot(inputs, runtime_O_n, color='green')
plt.text(5, 5, 'O(n)', color='black', va='center', ha='right')

plt.plot(inputs, runtime_O_nlogn, color='orange')
plt.text(5, 5*np.log(5), 'O(n log n)', color='black', va='center', ha='right')

plt.plot(inputs, runtime_O_n2, color='red')
plt.text(5, 25, 'O(n²)', color='black', va='center', ha='right')

plt.plot(inputs, runtime_O_2n, color='red')
plt.text(5, 32, 'O(2^n)', color='black', va='center', ha='right')

plt.plot(inputs_for_factorial, runtime_O_n_fact, color='red')
plt.text(5, scipy.special.factorial(5), 'O(n!)', color='black', va='center', ha='right')

plt.title('Time Complexities of Various Runtimes')
plt.xlabel('Inputs')
plt.ylabel('Time')
plt.yscale('log') 

plt.grid(True)
plt.show()
```

我们这样写大 O 符号：

**O(公式**）

其中**公式**描述了算法的运行时间随着输入大小的增长。

例如：

+   **O(n)** – 线性

+   **O(n²)** – 平方

+   **O(2^n)** – 指数

+   **O(n!)** – 阶乘

随着输入大小的增加，算法完成所需的时间通常会增加（但并非所有情况都如此，我稍后会解释）。函数变慢的速度是它们的 Big O 类别。因此，从上述图表的解释中，我们了解到变慢最快的算法（最差的算法）是 **O(2^n)** 和 **O(n!)**。

让我们看看一些算法及其相应的计算时间。请注意，我在本文的其余部分中交替使用数组（array）和列表（list）这两个词。

* * *

## O(n)

我们将从最常见的一个开始——**O(n)**。

任何其步骤数量与输入大小以相同速度增长的算法都被认为是 **O(n)**。例如，假设我们有一个随机整数值的列表：

```py
my_list = [4,1,5,2,3]
```

检查此列表中最大值的算法具有 **O(n)** 的时间复杂度。我们知道这是因为我们需要遍历列表中的每个项目一次以找到我们的最大值。随着列表大小的增加，算法需要遍历列表中每个单独项目所需的步骤数量也会增加。这个过程看起来可能如下所示：

1.  将 _max*number* 设置为负无穷大

1.  对于列表中的每个数字，将其与 _max*number* 值进行比较。如果它更大，则将 _max*number* 设置为新值。

1.  _max*number* 现在是这个列表中的最大数字

以下是一个代码实现：

```py
def find_max(numbers):
    # Initialize the maximum value to negative infinity
    max_number = float('-inf')
    for num in numbers:
        if num > max_number:
            max_number = num
    return max_number
```

然后，我们将我们的列表传递到上述函数中，它将输出最大值。

当我们使用这个函数处理越来越大输入时，函数运行的时间将以稳定的线性速度增加。例如，如果您的机器在包含 5 个项目的列表上运行算法需要 10 毫秒，那么在包含 6 个项目的列表上搜索将需要 12 毫秒：

### find_max(1 item) = 2 毫秒

### find_max (2 items) = 4 毫秒

### find_max (3 items) = 6 毫秒

### find_max (4 items) = 8 毫秒

### find_max (5 items) = 10 毫秒

### find_max(6 items) = 12 毫秒

等等。

* * *

## O(n²)

**O(n²)** 或平方阶也是野外相当常见的。一个算法会落入这个类别的常见方式是使用嵌套循环，其中每个循环的迭代次数等于输入中的项目数量。这个算法的一个流行实现被称为“冒泡排序”。我们有一个随机、无序的数字数组。算法的目标是通过比较列表中的相邻元素并在它们顺序错误时交换它们，将数组从小到大排序。一个实现可能如下所示：

```py
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        swapped = False
        for j in range(0, n-i-1):
            if arr[j] > arr[j+1]:
                # Swap the elements if they are in the wrong order
                arr[j], arr[j+1] = arr[j+1], arr[j]
                swapped = True
        # If no swaps were made in the inner loop, the list is already sorted
        if not swapped:
            break
```

在我上面的实现中，外层循环负责遍历我们的输入列表。它运行**n**次（n 是输入列表的大小）。内层循环负责比较列表中相邻的项目，并在必要时（如果 j+1 处的项目小于 j）交换它们。在最坏的情况下，内层循环也会运行**n**次——如果列表中的所有元素都是无序的，则需要为每个项目进行比较和交换，从而导致二次行为。总的迭代次数变为**n* n**，结果为**O(n²)**。随着输入大小的增加，外层和内层循环（在最坏的情况下）都需要处理更多的操作，从而导致算法越来越慢。

假设算法在输入为 10 个元素时运行需要 1 秒钟，以下估计将适用：

### bubble_sort(包含 100 个元素的列表) = 100 秒

### bubble_sort (包含 1,000 个元素的列表) = 10,000 秒

### bubble_sort (包含 10,000 个元素的列表) = 1,000,000 秒

欢迎查看文章顶部的图表，以查看**O(n²)**运行时间的可视化表示——你会看到随着输入大小的增加，它变得越来越糟糕。

* * *

## O(2*n)…以及为什么我们应该忽略 2

我会在这里重复自己，以便传达这个观点。在 Big O 表示法中，我们通常不关心常数。想想看——我们是在描述算法的理论增长速率——运行时间的**变化**，而不是在特定机器上的实际运行时间。考虑以下函数：

```py
def print_names_once(names):
    for name in names:
        print(name)

def print_names_twice(names):
    for name in names:
        print(name)
    for name in names:
        print(name)
```

在上面的例子中，_print_names*once()*的运行时间将是 _print_names*twice()*的一半。你可以声明 _print_names*twice()*的运行时间为**O(2*n)**，但信不信由你，我们不在乎！再次强调——在 Big O 中，我们关注的是运行时间的**变化**，而不是运行时间本身。这两个算法的运行时间都是**O(n)**——因为增长速率与输入大小成直接比例。

以下是一个可视化表示，使其更清晰：

![](img/2c7c22db3761603e507f6ecfe1093d87.png)

你可以看到整体运行时间为**O(2*n)**更高——我们绘制的点的斜率比**O(n)**陡峭得多。例如，在 5 个输入的情况下，O(n)需要 5 秒钟来运行。O(2*n)需要 10 秒钟。在 Big O 中，我们不在乎这个整体运行时间，我们只关心运行时间的**变化**。正如你所看到的，两个图都是线性的，因此可以表示为 O(n)。

* * *

## O(1)

**O(1)**意味着无论我们的算法的输入有多大，运行时间都不会改变。在 Python 中，实现这种方法的常见方式是通过简单的字典查找。让我们看看一个例子：

```py
fruit_dict = {
    "apple": 1,
    "banana": 2,
    "cherry": 3,
    "date": 4,
    "fig": 5
}

def find_fruit_id(fruit_dict, fruit_name):
    try:
        return fruit_dict[fruit_name]
    except KeyError:
        return None
```

通过传入我们的 `_fruit*dict*` 和水果名称，我们只需简单地查找该特定水果的关联 *id*。当以这种方式实现时，字典操作的运行时间将保持恒定，无论输入字典的大小如何。当然，如果我们使用不同的方法，通过循环遍历我们的列表并检查有效的键[value]对，时间复杂度将增加到 **O(n)**，其中 **n** 是字典的大小。在最坏的情况下，循环将不得不遍历我们的整个列表以找到正确的键及其关联的值。

* * *

## O(log(n))

**O([log](https://en.wikipedia.org/wiki/Logarithm)(n))** 是我们将要查看的下一个算法类别。这些算法比 **O(1)** 略慢，但比 **O(n)** 快得多。这个算法组的运行时间变化随着输入大小（**n**）的增加而增加，但仅根据输入的对数：

![](img/258526d825d07c16361cc3464ee9854f.png)

二分查找是一种常见的算法，其时间复杂度为 **O(log(n))**。该算法的目标是在有序整数列表（数组）中查找目标值。简而言之，二分查找不会遍历整个数组，而是将数组分成两部分（在中间），根据目标值是否高于或低于中位数，设置一个新的中位数。在每次迭代中，我们实际上是在将搜索空间的大小减半。这大大减少了算法找到目标值所需的步骤数量。该算法的可视化可以在[这里](https://www.mathwarehouse.com/programming/gifs/binary-vs-linear-search.php)找到。

Python 中的实现如下：

```py
def binary_search(target, arr):
    low = 0
    high = len(arr) - 1
    while low <= high:
        median = (low + high) // 2
        if arr[median] < target:
            low = median + 1
        else:
            high = median - 1
    return low != len(arr) and arr[low] == target
```

注意我们如何在每次循环迭代中分配一个新的中位数，并根据目标值是否高于或低于搜索空间内的中位数，将低边界或高边界移动一半以缩小搜索空间。 

让我们再看一个算法。然后我将简要介绍关于多项式时间与指数时间的一些笔记，以及进一步阅读的建议。

* * *

## 优化斐波那契

希望前面的例子足以说明如何使用大 O 符号表示各种算法的时间复杂度，并让你思考某些优化可能如何工作。我们将要查看的最后一个算法相当简单，但我真的很想展示我在介绍中提到的思维方式的转变是如何有用的（“我的代码性能如何？”）。我们将查看[斐波那契数列](https://www.mathsisfun.com/numbers/fibonacci-sequence.html)。更具体地说，我们将查看两种不同的实现，这样我们可以看到优化的影响以及思考代码的性能如何对计算时间和成本产生重大影响。

**慢速实现 – 0(2^n)**

```py
def fib_slow(n):
    if n == 0:
        return 0
    if n == 1:
        return 1
    return fib_slow(n - 1) + fib_slow(n - 2)
```

在上述实现中，我们递归地调用 _fib_slow()函数…两次！因此，时间复杂度呈指数增长。虽然当输入值较低（<25）时函数仍然可以工作，但在此之后时间急剧增加。

**让我们看看快速实现 – 它是 O(n)**

```py
def fib_fast(n):
    if n <= 1:
        return n
    current = 0
    parent = 1
    grandparent = 0
    for i in range(0, n - 1):
        current = parent + grandparent
        grandparent = parent
        parent = current
    return current
```

在这个实现中，时间复杂度是从我们实现的循环中得出的。随着输入大小（**n**）的增加，我们的循环需要完成的步骤更多，因此复杂度被表示为**O(n)**。

这里是我的图表，比较了两个函数运行时间的变化：

![](img/20b281b205d5caee4bccf5b4ee058b89.png)

如您所见，大约在**n=26**时，_fib_slow()_ 的实现真正开始加速…但不是以好的方式。

下面是我的实验，您可以自己运行以可视化两种实现的比较。您需要等待一段时间才能运行，但请随意尝试不同的输入，看看它如何影响图表的输出：

```py
import timeit
import matplotlib.pyplot as plt

input_values = list(range(1, 40, 5))

slow_times = []
fast_times = []

for n in input_values:
    slow_time = timeit.timeit(lambda: fib_slow(n), number=10)
    fast_time = timeit.timeit(lambda: fib_fast(n), number=10)
    slow_times.append(slow_time)
    fast_times.append(fast_time)

plt.figure(figsize=(10, 6))
plt.plot(input_values, slow_times, label='fib_slow', marker='o', linestyle='-')
plt.plot(input_values, fast_times, label='fib_fast', marker='o', linestyle='-')
plt.xlabel('Input Size (n)')
plt.ylabel('Time (seconds)')
plt.title('Performance Comparison of Fibonacci Functions')
plt.legend()
plt.grid(True)
plt.show()
```

* * *

## 结论

之前的实验让我们了解了将算法从指数时间转换为多项式时间有多有效。在指数时间内运行的算法表现极差，您可以从运行之前的实验中注意到，输入大小的微小变化将对运行时间的改变产生巨大影响。

我希望这个关于大 O 的概述以及各种时间复杂性的视觉表示对您有所帮助。再次强调，我坚信这是我们数据专业人士可以改进的地方——这始于心态的微小转变，检查自己并确保我们编写的代码是高效的。

对于进一步阅读，我建议：

1.  [NP（非确定性多项式时间）的定义和进一步阅读。这是一组可以在多项式时间内验证但不必定在多项式时间内解决的问题。最终，计算机科学中的未解问题是“所有 NP 问题真的是 P 问题吗？”](https://en.wikipedia.org/wiki/NP_(complexity))

1.  [一些但不是所有 NP 问题都是 NP 完全问题](https://en.wikipedia.org/wiki/NP-completeness)

1.  [一篇更详细的维基百科文章，介绍了时间复杂度背后的数学原理](https://en.wikipedia.org/wiki/Time_complexity#Polynomial_time)

1.  [一些关于大 O 时间复杂度的酷炫可视化](https://cooervo.github.io/Algorithms-DataStructures-BigONotation/)

1.  [一篇关于不同代码优化方法的非常见解性的阅读材料](https://sites.google.com/a/case.edu/hpcc/guides-and-training/helpful-references/programming/code-optimization)

* * *

*所有图像除非另有说明，均属于作者所有。*
