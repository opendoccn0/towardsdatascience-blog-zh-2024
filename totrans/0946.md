# 递归 – 数据科学家用到的数据结构与算法

> 原文：[`towardsdatascience.com/recursion-data-structures-algorithms-for-data-scientists-1f74a54a3086`](https://towardsdatascience.com/recursion-data-structures-algorithms-for-data-scientists-1f74a54a3086)

* * *

递归是计算机科学中最著名的概念之一，因为它非常有趣！

在这篇文章中，我将解释递归及其不同类型，并展示一些著名的例子。

## 什么是递归？

递归是指一个函数调用自身，但输入通常会改变。因此，当函数调用自身时，它被称为递归函数。

你实际上是将问题分解成更多的小问题，这些小问题独立解决，但逐步逐步地加在一起。

几乎每个递归函数都可以写成循环格式，但递归的框架通常更加优雅！

一个 [俄罗斯套娃](https://en.wikipedia.org/wiki/Matryoshka_doll) 可以被认为是一个递归，因为每个娃娃都包含另一个娃娃，然后那个娃娃又包含另一个等等。

从技术上讲，递归可以无限进行，但通常有一些停止条件来防止这种情况。否则，计算机很快就会耗尽内存！

通常，一个递归函数有两个要素：

+   ***基本情况** – 不需要递归的终止场景。*

+   ***递归情况** – 实际的递归过程。*

## 阶乘

一个常见的例子是阶乘函数：

![由作者在 LaTeX 中创建的方程](img/7e385bef7a85d6776d797907e9178004.png)

方程由作者在 LaTeX 中创建。

你可以看到这是递归的，因为阶乘函数多次调用自身。

所以，如果我们有 *n = 4*，那么输出将会是 *4*3*2*1 = 24*。可以看到我们是如何调用 *factorial(n-1)* 过程的。

下面是一个实现阶乘递归函数的例子。我们为 *factorial(0)* 和 *factorial(1)* 设置了基本情况，因为这些返回 1。否则，我们应用递归部分。

```py
def factorial(n):
    # Base case: if n is 0 or 1, return 1
    if n <= 1:
        return 1
    # Recursive case: multiply n by the factorial of n-1
    else:
        return n * factorial(n - 1)
```

这个过程是一个单分支递归的例子，因为我们只调用了一次函数。下面的图解说明了这一点。

![由作者绘制的图解](img/55b8753a5cf817a4d2ea1800e3d985ec.png)

图由作者绘制。

这个函数的时间复杂度是 *O(n)*，因为我们调用 *factorial* 函数 *n* 次。

空间复杂度也是 *O(n)*，因为我们调用 *factorial* 函数 *n* 次并在内存中。

## 斐波那契序列

斐波那契序列是一个过程，其中下一个数字是前两个数字的和：0, 1, 1, 2, 3, 5, 8, …

![由作者在 LaTeX 中创建的方程](img/e1048f9638886f3382d512f8baa88aa8.png)

方程由作者在 LaTeX 中创建。

因为我们调用了函数两次，这是一个两分支递归的例子。下面的函数说明了这一点：

```py
def fibonacci(n):
    # Base cases: return 0 if n is 0, and 1 if n is 1
    if n == 0:
        return 0
    elif n == 1:
        return 1
    # Recursive case: sum of the two previous Fibonacci numbers
    else:
        return fibonacci(n - 1) + fibonacci(n - 2)
```

下面是一个说明这个过程的图解：

![由作者绘制的图解](img/0c6699b2d79c2110d2f347d42282390e.png)

图由作者绘制。

每个函数都需要不断递归地调用两个函数，因此这就是我们得到两个分支的地方。

两个分支的递归的时间复杂度计算稍微复杂一些。然而，你可以看到，当我们向下遍历树时，计算的数量会翻倍。

树中的节点总数是 *2^n*，因此时间复杂度也是 *O(2^n)*，因为这是我们需要的总函数调用数。

## 递归与迭代

如前所述，你不必使用递归；你可以通过迭代实现相同的结果。下面是阶乘和斐波那契序列的迭代代码示例。

```py
def factorial(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result
```

```py
def fibonacci(n):
    if n == 0:
        return 0
    elif n == 1:
        return 1

    prev, curr = 0, 1
    for _ in range(2, n + 1):
        prev, curr = curr, prev + curr
    return curr
```

因此，问题来了，我们应该在何时使用迭代而不是递归？

通常来说，迭代实际上比递归更高效。然而，递归是一种更简洁、更优雅的实现方式。所以，这实际上完全取决于具体场景。

## 摘要及进一步思考

递归是计算机科学中的一个关键概念，它是指一个函数在满足基本案例或终止条件之前，使用修改后的输入调用自身。递归函数有不同的类型，如单分支和双分支。一个单分支的例子是只有一个递归调用的阶乘函数。另一方面，斐波那契序列使用双分支递归，其中每个函数调用会再调用两个函数，从而导致指数级的时间复杂度。

## 另一件事！

我提供一对一的辅导电话，我们可以聊任何你需要的事情——无论是项目、职业建议，还是只是确定你的下一步。我在这里帮助你前进！

[**1:1 与 Egor Howell 的辅导通话**]

*职业指导、工作建议、项目帮助、简历审查*topmate.io](https://topmate.io/egorhowell/1203300)

## 与我联系

+   [**YouTube**](https://www.youtube.com/@egorhowell)

+   [**LinkedIn**](https://www.linkedin.com/in/egorhowell/)

+   [**Instagram**](https://www.instagram.com/egorhowell/)

+   [**网站**](https://egorhowell.com/)
