# 在 Python 的上下文中理解竞态条件

> 译文：[`towardsdatascience.com/理解 Python 上下文中的竞态条件-c76740a214d0`](https://towardsdatascience.com/understanding-race-conditions-in-the-context-of-python-c76740a214d0)

由作者在 Canva 中创建的图片

由作者在 Canva 中创建的图片

无论你是经常使用线程的 Python 用户，还是从未使用过线程技术但将来想尝试，都有一个概念我们无法回避。那就是线程安全。它指的是由多线程引起的许多不同类型的微妙错误。虽然我们从在多个线程中并发运行任务中获得了好处，但我们必须始终牢记线程安全，以避免这些错误。

在所有典型的多线程相关错误中，竞态条件是一个非常微妙且令人烦恼的一个。如果没有太多的线程并行运行，它可能不会轻易发生，这使得它更难调试。然而，如果我们真正理解了底层的原理，它也是一个可以避免的错误。

在这篇文章中，我将介绍什么是竞态条件以及为什么它可能发生。在 Python 中，GIL 使得它相对于大多数其他编程语言来说相对更健壮，但它仍然可能发生。在特定情况下，竞态条件在 Python 中可能不会发生，但我将找到一种保证重现这个错误的方法，并详细解释其机制。

## 1. 什么是竞态条件？

![由作者在 Canva 中创建的图片](img/595e6f6c8497ca1cc87619902b172df6.png)

原文：[`towardsdatascience.com/understanding-race-conditions-in-the-context-of-python-c76740a214d0`](https://towardsdatascience.com/understanding-race-conditions-in-the-context-of-python-c76740a214d0)

当我还是新手，多年前编写带有竞态条件错误的代码时，我很幸运，有人在 Stack Overflow 上指出了我的错误。然而，解释对我来说并不完全清楚。无论如何，我当时的基本理解如下。

> 我们不应该让多个线程在没有适当协调的情况下同时访问共享资源并修改它。

否则，将发生竞态条件，并且某些线程的结果将永远不会应用于共享资源。

例如，如果我们定义一个全局变量 `counter`，然后定义一个函数，这个函数只是简单地将 `1` 加到这个变量上 100k 次。然后，我们创建 10 个线程来并发运行这个函数。下面的代码是其实施。

```py
import threading

# Shared variable
counter = 0

# The function
def increment():
    global counter
    for _ in range(100000):
        counter += 1

# Create multiple threads
threads = []
for _ in range(10):
    thread = threading.Thread(target=increment)
    threads.append(thread)
    thread.start()

# Run all the threads and get the result
for thread in threads:
    thread.join()

print(f"Final counter value: {counter}")
```

在上面的代码中，我们使用了 `global counter` 来确保变量 `counter` 可以从 `increment()` 函数内部访问。然后，我们简单地使用 `threading` 模块创建 10 个线程并将它们放入一个列表中。最后，我们使用 `thread.join()` 方法等待直到所有线程完成。变量 `counter` 的最终值将被输出。

好的，在这个例子中，我们从不同的线程中执行了 `increment()` 函数 10 次。如果没有错误，变量 `counter` 的值应该是 100k x 10 = 1,000,000。

然而，上述代码中可能发生竞态条件错误，导致某些“增量”操作实际上并没有发生。所以，我们从变量`counter`得到的可能少于 100 万。

### 竞态条件错误的演示

当时，我试图找出为什么竞态条件错误可能发生的原因。互联网上有许多文章，但大多数都讲述与我上面提到的类似的概念。说实话，经过几年，我意识到了竞态条件错误的真正原因。所以，与其只告诉你概念，我更想通过图表演示一个典型的竞态条件案例。

首先，让我们看看只有一个线程的场景。

!["increment()"函数只有一个线程](img/d414589d29da68f254348d35b3cbf401.png)

"increment()"函数只有一个线程

当然，只有一个线程时肯定没有错误。步骤简单明了。

1.  将全局变量`counter`加载到函数的“局部”。

1.  加载常数 1，因为我们想将`+1`加到变量上。

1.  进行计算，`counter: 0 + 1 = 1`，因此变量`counter`的局部副本现在等于 1。

1.  将变量的局部副本保存回全局变量`counter`。

因此，全局变量`counter`将等于 1。

现在，让我们看看发生竞态条件错误的两个线程的场景。有两个线程都向变量`counter`加 1，所以结果值应该是 2，但下面的场景却错误地显示为 1。

![](img/61867f3ab8b1a7c2e88dade7b2e663d3.png)

当有两个线程时，Python GIL（全局解释器锁）可能在某个阶段锁定一些线程，这样其他线程就有机会被执行，而不是一直处于饥饿状态。只有当一个线程被锁定后，另一个线程才会开始。如果你对 Python 中多线程的工作原理更感兴趣，请查看下面的文章。

> [**Python 线程、进程和 GIL 的可能是最简单的教程**](https://towardsdatascience.com/dont-know-what-is-python-gil-this-may-be-the-easiest-tutorial-3b99805d2225)

现在，让我们回到图本身。问题始于加载全局变量`counter`的步骤。

![](img/e733599fd8e0718cfab2c5ea96368916.png)

是的，长话短说，`Thread2`在`Thread1`将结果保存回全局变量之前加载了变量`counter`。两个线程的“增量”计算在各自的线程中独立发生，并且它们在各自的局部作用域中得到了`counter = 1`的结果，因为`0+1=1`。因此，两个线程都将它们局部作用域中的结果`counter = 1`保存回全局变量`counter`。

在图中的例子中，特别是`Thread2`会再次用`counter = 1`覆盖`counter = 1`。所以，变量`counter`的最终结果将是 1，**尽管它应该是 2**。

好的。我希望上面的解释对你来说是有意义的。你好奇为什么我没有运行代码来重现竞态条件错误吗？这是一个好问题，我将在下一节中向你展示原因。

## 2. 为什么 Python 对竞态条件“稳健”？

![图片由作者在 Canva 中创建](img/8e869c1d253c770dd94bb495551c111a.png)

图片由作者在 Canva 中创建

好的。让我们运行一开始的代码。

![](img/bb8b79e6043c8cce73c1b3bc2e06cb92.png)

等一下，结果 `1,000,000` 实际上是正确的，这意味着竞态条件错误并没有发生。说实话，当我看到这个结果时我也很惊讶。最初，我怀疑错误没有发生是因为竞态条件是一种偶然发生的错误。所以我运行了代码大约 10 次更多，错误仍然没有发生。这不能用概率来解释。

最后，我在 `CPython` 仓库中找到了这个 pull request。

> [**bpo-29988: Only check evalbreaker after calls and on backwards edges. by markshannon · Pull Request…**](https://github.com/python/cpython/pull/18334)

事实上，这个 pull request 优化了 Python 解释器的行为。简而言之，这个在 **Python 3.10** 中的更改减少了 GIL 被释放或获取的频率。当步骤不太复杂时，例如加载一个常量数字并将其加到另一个数字上，GIL 会让它继续执行。因此，`increment()` 函数的一次运行已经变成了一个原子操作。当然，竞态条件就不会发生了。

然后，又提出了另一个问题，当 GIL 锁定一个线程并恢复另一个线程时？答案是“评估中断器”，这将在下一节中解释。

## 3. Python 中何时可能发生竞态条件？

![图片由作者在 Canva 中创建](img/d253078213c511a63dc8c0ad51c1b567.png)

图片由作者在 Canva 中创建

好的，从上一节中，我们知道 GIL 不会锁定线程，因为“加载一个常量数字”不是一个“评估中断器”。那么，评估中断器究竟是什么呢？

它指的是某些可能触发 GIL 释放锁并可能切换到另一个线程执行的操作类型。典型的评估中断器包括

+   I/O 操作，例如将数据写入文件、从网络接收数据等。

+   函数调用。例如，操作是调用另一个函数并希望将结果用于下一步。由于执行另一个函数更有可能是一个耗时的操作，这也是一个评估中断器。

+   循环或迭代开始。某些循环迭代可能运行时间较长，因此它们也可能是评估中断器。

好的。我们现在已经了解了典型的评估中断器有哪些。因此，我们现在可以尝试重现竞态条件错误了。

做这件事最简单的方法是将“加载常量数字”转换成一个函数。请看以下代码。

```py
import threading

# A shared variable
counter = 0

def one(): 
    return 1 

def increment():
    global counter
    for _ in range(100000):
        counter += one()

threads = []

# Create and start multiple threads
for _ in range(10):
    thread = threading.Thread(target=increment)
    threads.append(thread)
    thread.start()

# Wait for all threads to complete
for thread in threads:
    thread.join()

print(f"Final counter value: {counter}")
```

我们定义了一个函数`one()`，它仅仅返回一个数字 1。嗯，我知道这没有意义，但这是演示目的下最简单的方式。让我们执行它。

![图片](img/2f969505d61b16a93287f8dc8b42f458.png)

看见了吗，现在的结果是错误的，这表明竞态条件确实发生了。顺便说一下，如果你多次执行它，最终的计数器值应该会变化，因为竞态条件是一个可能发生的概率性错误。

## 摘要

![由作者在 Canva 中创建的图片](img/52acce58e6125d70815f7e21fe0b2142.png)

由作者在 Canva 中创建的图片

我希望上述所有内容都能帮助你理解在 Python 中什么是竞态条件错误以及它可能何时发生。此外，在 Python 3.10 中，一种优化使得 Python 在特定场景下对这种错误更加健壮。然而，我们仍然需要记住，错误可能在其他场景中发生。

这篇文章的目的不仅是为了介绍这个错误本身。通过彻底理解它，这些知识将帮助我们避免在开发过程中遇到这类错误。希望这能有所帮助！
