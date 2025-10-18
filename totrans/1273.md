# 什么是 Python 的 LEGB 规则？为什么它很重要？

> 原文：[`towardsdatascience.com/what-is-the-python-legb-rule-why-it-is-important-1fdcfecfd62f`](https://towardsdatascience.com/what-is-the-python-legb-rule-why-it-is-important-1fdcfecfd62f)

![由作者在 Canva 中创建的图像](img/0e8f1d677e05b305047d5b4c6bcb23ea.png)

由作者在 Canva 中创建的图像

与大多数其他编程语言一样，Python 也有不同的作用域，变量和函数在其中定义。当然，存在一些规则和层次结构来确保这些作用域之间的行为是确定的。例如，我们不能从函数外部访问函数内部的变量。

在我看来，Python 对对象的范围定义得非常清晰和直观。这有助于其易于学习和使用的特性。然而，如果 Python 开发者想要提高他们的技能，从新手成长为专家，**LEGB** 规则不能被绕过。

在这篇文章中，我将介绍描述 Python 中不同命名空间逻辑和行为的 LEGB 规则。之后，将给出一些技巧和最佳实践。因此，这篇文章不仅关于解释概念，还关于从规则中得出的设计含义和技巧。如果你对 LEGB 规则仍然不确定，不要错过！

## 1. Python 中的 LEGB 规则是什么？

![由作者在 Canva 中创建的图像](img/4da05d6b84004a251a88a7c63d0cf264.png)

由作者在 Canva 中创建的图像

在我们开始演示任何内容之前，当然，我们需要明确在 Python 中 **L**（局部）、**E**（包围）、**G**（全局）和 **B**（内置）分别是什么。它们是 Python 中对象的四个作用域，在编译和运行时扮演着关键角色。在本节中，我将为每个术语提供一个示例，使用最简单的代码。 

如果你已经了解它们，可以跳过这一部分。

### 1.1 局部作用域

如果你是一个 Python 新手，从未听说过“局部作用域”的概念，不要担心，我确信你绝对在局部作用域中使用过变量。这就是所谓的“局部变量”。非常典型地，函数内部的变量就是一个局部变量。

```py
def func():
    local_var = 10 # This is a local variable
    print(local_var)
```

在上述代码中，`local_var` 是一个局部变量。一个关键的标准是它**不能**在函数外部访问。

![](img/4a200daef77661c1d3f84e234dce6596.png)

虽然它只能在它的作用域内检查（例如，在一个函数内部），但有一个技巧可以检查当前局部作用域中有什么对象。那就是运行 `locals()` 函数。

```py
def func():
    local_var = 10
    print("Local Scope:", locals()) # Print all the objects in local scope

func()
```

![](img/f0e32762d54588e27932a5cc7ca5fbc1.png)

### 1.2 包围作用域

包围作用域非常特殊，因为它只存在于嵌套函数中。也就是说，当一个函数在另一个函数内部时，外部函数中定义的对象被称为包围作用域。

```py
def outer_func():
    outer_var = 20
    def inner_func():
        print(outer_var) 
    inner_func()
```

在这个例子中，`inner_func()` 函数是在 `outer_func()` 函数内部定义的。然后，`outer_var` 变量在 `outer_func()` 函数中定义。当然，它不能从 `outer_func()` 函数外部访问。然而，它仍然可以在 `inner_func()` 函数中访问。

![](img/616e5d6a4af7198fcaf961359b062702.png)

我知道封装函数并不常见，所以我会在文章的后面部分专门讨论这个话题。

### 1.3 全局作用域

只要你曾经使用过 Python，你就一定使用过全局作用域的对象，比如全局变量。每次我们定义任何没有“缩进”的东西，这些都在全局作用域中。

```py
global_var = 30

def func():
    print(global_var)
```

全局对象可以在程序的任何地方访问，例如在一个函数中，或者在另一个函数内部的函数中。

### 1.4 内置作用域

内置作用域包含了一些不需要定义的对象，因为它们是 Python 内建的。例如，我们可以使用 `len()` 函数在任何 Python 代码中获取字符串的长度。

```py
print(len('abc'))
```

实际上，Python 中许多内置函数并不为人所熟知，尽管其中一些非常有用。如果你感兴趣，请查看下面的文章。

> [**11 个你应该知道的 Python 内置函数**](https://towardsdatascience.com/11-python-built-in-functions-you-should-know-877a2c2139db)

## 2. 名称解析的顺序

![由作者在 Canva 中创建的图像](img/34fa135d2e4ffd7d5c98b719f279f6f6.png)

由作者在 Canva 中创建的图像

在我们理解了 LEGB 命名空间之后，我们需要知道的最重要规则是名称解析顺序。也就是说，当 Python 看到一个变量名时，它将首先查找局部作用域，然后是封装作用域，然后是全局作用域，最后是内置作用域。

### 展示 LEGB 名称解析顺序

我们可以使用下面的代码来演示这个 LEGB 规则。

```py
a = "Global"

def outer():
    a = "Enclosing"

    def inner():
        a = "Local"
        print("a - inner:", a)

    inner()
    print("a - outer:", a)

outer()
print("a - global:", a)
```

![](img/d46540d3f19c4dfb4364f3e9526a5ab1.png)

在 `inner()` 函数中，当我们打印变量 `a` 时，Python 会首先检查局部作用域，并且局部作用域中有一个 `a` 变量。所以，我们得到了局部版本的 `a`，尽管还有其他作用域中的 `a`。

然后，在 `outer()` 函数中，它不能访问 `inner()` 函数的局部作用域。因此，当我们打印变量 `a` 时，Python 从封装作用域中获取它。

在我们调用外部函数之后，当我们再次想要打印变量 `a` 时，全局作用域中只有一个 `a`。所以，这次我们可以从全局作用域中获取变量 `a`。

### 我们如何证明内置作用域是最后一个顺序？

在上面的例子中，没有内置作用域。我们可以写另一个代码示例来展示这一点。

```py
def test_print():
    print = "Shadowing built-in"
    try:
        print("This will throw an error because 'print' is now a string, not a function")
    except TypeError as e:
        print = globals()['__builtins__'].print
        print("Caught error:", e)

test_print()
```

在这个 `test_print()` 函数中，我们定义了一个名为 `print` 的变量，并将其赋值为一个字符串。然后，当我们调用 `print()` 函数时，会抛出异常，因为 `print` 现在是一个字符串，不再是函数。

![](img/50b34b0203da142cb35bc274979b3642.png)

等等，为什么我们可以在 except 块中再次使用`print()`函数呢？这是因为我们已经明确地从列表`globals()['__builtins__']`中获取了内置函数`print()`，并再次覆盖了它。因此，内置的`print()`函数始终存在，但由于我们定义了一个具有更高优先级的局部变量，它会被查找和使用。

## 3. 对性能和内存使用的影响

![由作者在 Canva 中创建的图片](img/ee36de23b9488887f730acccf6dc987c.png)

由作者在 Canva 中创建的图片

一旦我们理解了 LEGB 规则的顺序，就会更容易理解性能考虑因素。也就是说，只要有可能，我们应该尽量使用局部变量而不是全局变量。这将有助于使我们的程序更快。

例如，在下面的代码中，我们定义了一个函数来对一个变量进行一些计算，第一个版本是使用全局变量，而第二个版本使用局部变量。

```py
# Version 1 - Use Global Variable
sum_global = 0

def sum_numbers_global():
    global sum_global
    for number in range(1000000):
        sum_global += number

# Version 1 - Use Local Variable
def sum_numbers_local():
    local_sum = 0
    for number in range(1000000):
        local_sum += number
    return local_sum
```

让我们测试一下性能。

![图片](img/5d37c9b448de27ca53324f727df8a371.png)

这表明使用局部变量可以将性能提高约 30%。然而，在上面的例子中，我们必须在函数内部使用`global`关键字来显式访问全局变量。这在正常情况下并不常见。现在，让我们看看一些更常见的情况。

我相信你已经听说过**列表推导式**或者经常使用它。你是因为它更“Pythonic”还是因为它的可读性更好？你知道列表推导式的性能比相应的 for 循环更好吗？

例如，我们可以编写一个非常简单的 for 循环来将一些计算结果追加到列表中。

```py
factor = 2
results = []

for i in range(100):
    results.append(i * factor)
```

当然，这个简单的 for 循环可以轻松地重写为列表推导式。

```py
factor = 2
results = [i * factor for i in range(100)]
```

如果我们比较性能，可能会有很大的不同。

![图片](img/a4e82efc69a72e97a4ce34c77d447bc6.png)

列表推导式性能更好的一个主要原因是列表推导式会将变量`i`编译成一个局部变量，而 for 循环中的变量`i`是一个全局变量。

如果你想知道关于这个“for 循环”与“列表推导式”的详细解释，请查看这篇文章。

> [**Python 列表推导式不仅仅是语法糖**](https://towardsdatascience.com/python-list-comprehension-is-not-just-syntactic-sugar-346463b4853d)

## 4. 设计影响和最佳实践

![由作者在 Canva 中创建的图片](img/49e48b9fc930249970e86599fe188585.png)

由作者在 Canva 中创建的图片

现在，让我们看看基于我们对 LEGB 规则的了解的一些设计影响和最佳实践。

### 最小化全局命名空间的使用

当然，我们无法避免使用全局命名空间。然而，通过了解 LEGB 规则，我们可以最小化其使用。因此，这可能会导致更好的性能和线程安全。

假设我们需要在我们的应用程序中有一个项目列表。我们需要将一些逻辑封装到一些函数中。为了简单起见，让我们假设我们需要一个函数来向列表中添加项目，另一个函数来清除所有项目。

```py
items = []

def add_item(item):
    items.append(item)

def clear_items():
    global items
    items.clear()

add_item("apple")
add_item("banana")
print(items)

clear_items()
print(items)
```

![](img/ec38ef27f26523de095179b6e61fe2a9.png)

上述代码没有问题。它将正常工作。然而，如果我们将其放入一个更大规模的项目中，引入错误的风险会很高，并且会降低整个应用程序的可维护性。

例如，如果`items`列表在不同的地方被使用，可能会发生意外的修改。或者，我们定义的函数可能在多个地方被使用，这将导致并发问题。

因此，建议定义一个如下所示的类，所有风险都将得到缓解。

```py
class ItemManager:
    def __init__(self):
        self.items = []

    def add_item(self, item):
        self.items.append(item)

    def clear_items(self):
        self.items = []

# Test
manager = ItemManager()
manager.add_item("apple")
manager.add_item("banana")
print(manager.items)

manager.clear_items()
print(manager.items)
```

![](img/92ed820d30d37cf825075430e1eff3b2.png)

### 我们应该在何时使用封装命名空间？

在 LEGB 规则之外，封装命名空间可能是最不常见的一个。实际上，在某些场景中，它可能非常有用，例如帮助我们进一步减少全局变量的使用。

假设我们想要定义一个“计数器”来计算一个函数被调用的次数。在这种情况下，局部变量将无法满足这个需求。如果没有关于封装命名空间的知识，我们可能不得不使用全局变量，如下所示。

```py
call_count = 0

def function_to_track():
    global call_count
    call_count += 1
    # function logic
```

这当然能完成工作。然而，正如我之前提到的，我们可以通过使用封装变量来解决这个问题，如下所示。

```py
def call_counter(func):
    def wrapper(*args, **kwargs):
        wrapper.count += 1
        return func(*args, **kwargs)
    wrapper.count = 0
    return wrapper

@call_counter
def function_to_track():
    # function logic
    pass

function_to_track()
function_to_track()
print("Function was called", function_to_track.count, "times.")
```

好的，在这里我们定义了一个外部函数`call_counter(func)`，它定义了一个内部函数，将 1 加到`count`变量上，然后返回传入的函数。因此，内部函数将负责增加计数，而不改变传入函数的任何内容。然后，我们在封装命名空间中定义计数器，并将其初始化为 0。

我们如何使用这个封装函数？在 Python 中，我们可以很容易地将其用作“装饰器”。那就是`@call_counter`。`function_to_track()`将被作为参数传递给`func`。以下是运行后的输出。

![](img/7786777778adb84bfa1f3b0b3b468398.png)

### 避免覆盖内置对象

最后一点很简单。不要覆盖任何内置函数。

我知道有时我们喜欢用我们喜欢的名字来调用某个东西。尽管 Python 没有太多保留术语，这意味着我们可以覆盖内置函数或其他对象。然而，我建议永远不要这样做，以避免混淆和引入错误的风险。

![](img/88b61db2753ff0bb4825643d5cabcae0.png)

## 摘要

![图片由作者在 Canva 中创建](img/856da4df6b6543ba12fc82d25c02eaa4.png)

图片由作者在 Canva 中创建

好的。所以我想你一定理解了为什么理解 LEGB 规则，如名称解析的顺序，是如此重要。我希望我介绍的概念是有意义的，建议是有用的。

深入理解规则，不仅可以帮助我们提升整体表现并避免一些低效的设计，还能使我们避免一些陷阱，以便开发出更稳健的应用程序。
