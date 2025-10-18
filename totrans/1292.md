# 为什么 Python 消耗这么多内存？

> 原文：[`towardsdatascience.com/why-does-an-integer-need-28-bytes-in-python-e8adf91f821f`](https://towardsdatascience.com/why-does-an-integer-need-28-bytes-in-python-e8adf91f821f)

![Canva.com 的图片](img/87c3c9f6016146e9bc5c07d4b610cbed.png)

Canva.com 的图片

我们都知道 Python 以其灵活性和动态特性而闻名。然而，您想过为什么它能实现这些，以及是否有任何牺牲吗？当然，编程语言的具体机制过于复杂，无法在一篇文章中解释清楚。相反，我想通过今天的例子来展示 Python 关于内存消耗的一个非常简单的例子。

在这篇文章中，我将向您展示如何测量一个变量占用的内存量以及 Python 中的一些开销，这些开销会导致相对较高的内存消耗。如果您不知道为什么 Python 需要一个简单的整数就需要至少 28 字节，请不要错过本节剩余内容。

## 1. 如何测量一个变量的内存使用量？

![Canva.com 的图片](img/19e027e0559016c243225f891d63b18a.png)

Canva.com 的图片

在我们开始浏览示例之前，我们需要一个测量内存使用的解决方案。否则，我的例子将不会令人信服。一旦我们知道了方法，我们也可以用它来测量我们在日常工作中自己的实现。

最简单的方法无疑是使用 Python 内置方法。那就是在`sys`模块中有一个名为`getsizeof()`的函数。当我们想要检查变量的尺寸时，它非常容易使用。

```py
import sys

x = [1, 2, 3, 4, 5]
print("Size of list:", sys.getsizeof(x), "bytes")
for item in x:
    print("Size of list item:", sys.getsizeof(item), "bytes")
```

![](img/c71683f2dab462a2179122fc7b2bde40.png)

我们可以看到该函数返回对象的大小。您可能会问为什么一个数字需要 28 字节，为什么所有项目的总和并不等于列表容器。让我尝试给您一些答案。

## 2. 为什么列表的大小不等于其所有项目大小之和？

![Canva.com 的图片](img/dd9cf1c9480e0fe2e1f90fae2c42c9a1.png)

Canva.com 的图片

事实上，`getsizeof()`函数只测量对象本身，而不测量它引用或包含的对象。所以，104 字节只意味着列表“容器”的大小。换句话说，它不包括其中的项目。

**容器**还包括**指针**，这些都是维护对象列表的“开销”。

![](img/23e1e65463654ce08b7697f3254d6348.png)

因此，104 字节甚至不包括这个列表中的数字元素。列表的总大小应该是 104 + 28*5 = **244 字节**。换句话说，当我们使用`sys.getsizeof()`函数来获取对象的内存大小时，如果对象有对其他对象的间接引用，它不会给出完整的大小。

现在还有更多的问题。让我一一回答。

## 3. 为什么 Python 中的整数需要 28 字节？

![Canva.com 的图片](img/e79963b6e7ddc502e9e0fc8733e40c84.png)

Canva.com 的图片

简短的回答是，显然，整数对象也有开销。但它们是什么？是因为数字作为一个项目在列表中吗？我们可以通过定义一个整数变量来验证这一点。

```py
import sys

n = 1
size = sys.getsizeof(n)
print(f"Size of the integer {n}: {size} bytes")
```

![图片](img/d88bdd25f76c4a65848dee9f353deeec.png)

是的，即使我们只测量一个常数，它仍然是 28 字节。

![图片](img/e243132b67387acc7ca3abc69a151966.png)

28 字节包括以下组件：

1.  引用计数（8 字节）

1.  类型指针（8 字节）

1.  大小（8 字节）

1.  整数值（4 字节）

上述任何 Python 对象都存在的所有“字段”都可以被认为是开销，并导致了简单整数 28 字节的大小。

为什么 Python 引入这些开销？当然，它们的存在肯定有它们的原因。让我们逐一讨论。

### 3.1 引用计数

第一个开销，“引用计数”，被 Python 用于垃圾回收。也就是说，每次对象被某个东西引用时，其引用计数将增加 1。Python 的垃圾回收过程将在引用计数变为 0 时释放内存。这意味着当前系统进程没有机会使用该对象，因为没有引用指向它。

让我们看看以下示例。

```py
import sys

a = [1, 2, 3]  # rc = 1
b = a          # rc = 2
c = a          # rc = 3

print(sys.getrefcount(a))  # rc = 4 (the function created a temp reference)

del b
print(sys.getrefcount(a))  # rc = 3

del c
print(sys.getrefcount(a))  # rc = 2

del a  # rc = 0, but we can't show that because there is no reference
```

![图片](img/28ebcb7c38f7e8f235f85946ee562fb1.png)

在上面的代码中，我们创建了一个列表并将其赋值给变量`a`。然后，我们定义了另外两个变量`b`和`c`来引用它。之后，我们可以使用`sys.getrefcount()`函数来检查变量`a`的引用计数。数字应该是 3，但由于函数本身在尝试访问其引用计数时会创建一个临时引用，所以输出的引用计数将是 4。

然后，我们删除了变量`b`，`a`的引用计数减少了 1。之后我们删除了变量`c`，`a`的引用计数再次减少了 1。最后，我们删除了变量`a`。实际上，它的引用计数现在应该是 0。然而，由于我们的程序已经移除了对它的所有引用，我们不能再访问它的引用了。

现在，变量`a`的引用计数为 0。垃圾回收过程将意识到为变量`a`分配的内存现在可以释放了。

如果你想了解更多关于 Python 垃圾回收机制的信息，请查看以下文章。

> [**Python 垃圾回收是如何工作的？**](https://towardsdatascience.com/how-does-python-garbage-collection-work-a5dc544d880d)

### 3.2 类型指针

与大多数使用静态类型（例如 C/C++和 Java）的编程语言不同，Python 以其动态类型而闻名。基本上，Python 允许对象在运行时灵活地改变其类型。请看下面的代码。

```py
# Initially, the variable is an integer
my_var = 1
print(f"my_var is an integer: {my_var}, type: {type(my_var)}")

# Change type to string
my_var = "Hello, world!"
print(f"my_var is now a string: '{my_var}', type: {type(my_var)}")

# Change type to list
my_var = [1, 2, 3, 4, 5]
print(f"my_var is now a list: {my_var}, type: {type(my_var)}")

# Change type to a dictionary
my_var = {"key": "value"}
print(f"my_var is now a dictionary: {my_var}, type: {type(my_var)}")

# Change type to a function
def my_function():
    return "I am a function"

my_var = my_function
print(f"my_var is now a function: {my_var}, type: {type(my_var)}")
```

![图片](img/af275b75e8ccf5ae68e39f0714e0fcf9.png)

在上面的代码中，我们多次重新定义了变量`my_var`，每次的类型都不同。这在 Python 中是完全正常的。然而，在大多数其他编程语言中，例如 Java，我们通常必须使用固定类型来定义变量。

```py
// Java Code
int myVar = 1
```

因此，为了拥抱这种灵活性，Python 不得不为这个“类型指针”再使用 8 个字节，以确保对象有一个可以在运行时改变的动态类型。换句话说，这个“类型指针”可以指向其他类型。

### 3.3 大小字段

再次强调，这也是由于 Python 的动态特性。Python 中许多类型变量的精度和长度是动态的。因此，Python 需要这个“开销”来存储这些信息。

这个“大小字段”将指示整数的精度。由于 Python 中的任意精度，变量的“大小”可能需要适应这个变量的增长，以支持更大的值或长度。

### 3.4 整数值

当然，这 28 个字节必须包括数字本身。默认情况下，Python 为整数值分配 4 个字节。在一个 64 位系统中，我相信我们大多数人现在都在使用，这意味着我们可以有的数字范围在-2³⁰+1 和 2³⁰-1 之间。下面是示例。

```py
n = 2**30-1
size = sys.getsizeof(n)
print(f"Size of the integer {n}: {size} bytes")

n = 2**30
size = sys.getsizeof(n)
print(f"Size of the integer {n}: {size} bytes")
```

![图片](img/cf96eac277a43dc58e7741becc48a818.png)

在上面的例子中，当我们尝试 2³⁰这个数字时，对象的总大小变成了 32 字节。这是因为 4 个字节不足以存储这个整数值，所以 Python 又给它分配了 4 个字节。

你的作业是验证另一个边界，-2³⁰+1。祝你好运 🙂

## 总结

![Canva.com 上的图片](img/20fd7b1c170240c1d9570a186a50baac.png)

Canva.com 上的图片

在这篇文章中，我讨论了为什么一个简单的整数在 Python 中需要 28 个字节来存储自己。基本上，大多数开销，如引用计数、大小信息和类型指针，都是 Python 为了使这种编程语言的灵活性和动态特性而引入的。

因此，虽然我们在 Python 中享受着这些便利，但始终有一些其他方面的牺牲。Python 为这样一个小的整数所需的内存大小将告诉我们，为什么当我们对低级控制，如内存敏感时，人们会建议使用其他编程语言。
