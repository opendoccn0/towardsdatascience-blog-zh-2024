# 快速介绍 Mojo——一个超级快速的 Python 超集

> 原文：[`towardsdatascience.com/a-quick-introduction-to-mojo-a-superset-of-python-that-is-super-fast-079c619036a7`](https://towardsdatascience.com/a-quick-introduction-to-mojo-a-superset-of-python-that-is-super-fast-079c619036a7)

![Image by 51581 on Pixabay](img/6fb21e0c4662c704b82d418131f02e1d.png)

Image by 51581 on Pixabay

2023 年出现了一种全新的语言叫做 Mojo，很快就引起了人们的广泛关注。它是由 Swift 编程语言的原始架构师 Chris Lattner 创建的。Mojo 被设计成 Python 的超集。其语法与 Python 非常相似，因此对 Python 开发者非常友好。

Mojo 是一种编译型语言，比 Python 快得多。它专门针对 ML/AI 相关的计算进行了优化，因此对于普通的 Python 开发者来说，学习它既有趣又有帮助。

在这篇文章中，我们将介绍 Mojo 的基本原理，并将其与 Python 中的对应部分进行比较。我相信当你将其语法和效率与 Python 进行比较时，你会对其感到惊讶。

* * *

### 为什么选择 Mojo

Mojo 目前是由 AI 公司[Modular](https://www.modular.com/)开发的专有编程语言，其目标是构建一个可扩展且统一的 AI 平台，该平台可以简化 AI 开发并增加灵活性和速度。Mojo 是为此平台开发的新语言，用于解决 AI 基础设施扩展和加速问题。它是第一个使用[MLIR](https://mlir.llvm.org/)构建的编程语言，MLIR 是一个理想的编译器基础设施，适用于包括现代 CPU 和 GPU 在内的异构硬件。简而言之，Mojo 是一种新的 AI 语言。

* * *

### Mojo 和 Python

Mojo 被设计成 Python 的超集（或高级版本），类似于 TypeScript 是 JavaScript 的超集，这对 JavaScript 是一个巨大的增强。因此，Python 开发者将很容易开始使用 Mojo。

Python 在 ML/AI 以及许多其他领域，尤其是在数据相关领域，是一种主导语言。然而，Python 在底层性能和全局解释器锁（GIL）方面存在不足，这些问题长期以来一直是 Python 开发者的头疼问题，也是人们说 Python 运行缓慢且不支持并发的一个尴尬原因。它们也是限制 Python 发展和使其最终成为胶水语言（所有核心功能都在其他更高效的编译语言如 C 中开发）的一个重要事实。

Mojo 旨在填补 Python 的流行和简单性与 C 和 Rust 等编译语言效率之间的差距。它积极拥抱 Python 社区，并通过在幕后隐藏所有复杂性（如编译和内存管理）来使语言易于学习和使用，以实现代码的高效执行。

在这篇文章中，我们将通过直接与 Python 进行比较来引导您了解 Mojo 的基础知识。我们将介绍语言的基础知识，如变量、函数和结构体。最后，我们将比较 Mojo 和 Python 在同一代码片段中的效率，以及如何在 Mojo 中直接运行 Python 代码。这样，您将更好地了解这种新语言，并能够看到它在您特定领域的使用潜力。

* * *

### 安装 Mojo

我们可以使用以下命令在 Linux 计算机上安装 Mojo：

```py
curl https://get.modular.com | sh - &amp;&amp; 
modular auth mut_73b76eabd7a04555be4daa751d3e7088

modular install mojo
```

其他平台的说明可以在[这里](https://developer.modular.com/signup?redirect=/download)找到。

安装完成后，你将在控制台中看到设置 Mojo 的说明：

![](img/6e2f38cff1a7db4dd2dcd939a773f72e.png)

复制并运行适合您 shell 的相应命令，您将能够运行 Mojo：

![](img/ba86ebac036abeea19ee0dffe96421a1.png)

`print` 命令的使用与 Python 相同，我们已经在 Mojo 中编写了第一个“Hello World”代码！

注意，要退出 Mojo REPL，我们应该输入一个冒号 `:` 加上 `quit`，而不是像 Python 中的 `quit()`，或者像 iPython 中的 `exit`。

* * *

### 变量

与 Python 中的情况类似，我们可以在 Mojo 中仅使用名称和值创建变量：

```py
 1> x = 1 
  2\.  
(Int) x = 1
```

以这种方式声明的变量是可变的，意味着其值可以被更改：

```py
 2> x = 2 
  3\. print(x) 
  4\.  
2
```

然而，由于 Mojo 是强类型化的，你不能改变变量的类型：

```py
 4> x = "a" 
  5\.  
[User] error: Expression [2]:1:5: cannot implicitly convert 'StringLiteral' value to 'Int' in assignment
x = "a"
```

仅使用名称和值声明变量是为了与 Python 保持一致，但在 Mojo 中这不被视为良好的实践。相反，应该使用 `var` 和 `let` 关键字：

+   `var` 用于定义可变变量。

+   `let` 用于定义不可变变量。

在上面显示的示例中，未使用 `var` 或 `let` 声明的变量是可变的，因为它默认为 `var`。

如果我们尝试更改由 `let` 定义的变量的值，将会引发错误：

```py
 1> let x = 1 
  2\. x = 2 
  3\. print(x) 
  4\.  
[User] error: Expression [0]:2:1: expression must be mutable in assignment
x = 2
```

虽然 Mojo 被设计成 Python 的“超集”，但目前它还不是。因此，它看起来像 Python，但有时语法可能不同。例如，类型注解的关键字不同：

```py
 1> var x: Int = 1 
  2\. var y: String = "a" 
  3\. var z: Bool = True
```

* * *

### 函数

Mojo 函数可以使用 `fn` 或 `def` 关键字声明。

> `fn` 声明强制执行类型检查和内存安全行为（Rust 风格），而 `def` 允许没有类型声明和动态行为（Python 风格）。

当我们使用 `def` 声明函数时，我们不需要指定参数类型和返回类型，并且可以仅使用名称和值创建变量，这与我们在 Python 中能做的完全一样：

```py
def sum_up(n):
    sum = 0
    for i in range(1, n+1):
        sum += i

    return sum
```

使用 `fn` 关键字定义的相同函数将是：

```py
fn sum_up(n: Int) -> Int:
    var sum: Int = 0
    for i in range(1, n+1):
        sum += i

    return sum
```

使用`fn`定义的函数是严格类型化的，并提供编译时检查以确保函数接收和返回正确的类型。支持`def`关键字只是为了让 Python 用户更容易理解 Mojo 的语法并开始使用它。在编写 Mojo 代码时，这并不被视为一个好的实践。当你阅读更多的 Mojo 代码时，你会看到几乎所有的函数都是使用`fn`关键字定义的。

* * *

### Mojo 结构体

Mojo 中的`struct`类似于 Python 中的`class`。它们都支持属性、方法、装饰器等。

让我们在 Python 中定义一个简单的类：

```py
class Dog:
    def __init__(self, name):
        self.name = name

    def run(self):
        print(f"{self.name} is running.")

dog = Dog('Teddy')
dog.run()
```

Mojo 中的对应结构体是：

```py
struct Dog:
    var name: String

    fn __init__(inout self, name: String):
        self.name = name

    fn run(self):
        print(self.name, " is running.")

let dog = Dog('Teddy')
dog.run()
```

这里的一些关键区别：

+   我们需要首先定义属性，然后在构造函数（`__init__()`）中分配值。

+   `__init__()`的第一个参数按照 Python 中的惯例称为`self`，并且它使用关键字`inout`定义，这意味着`self`是一个可变引用。这是一个复杂的概念，但在这篇文章中我们不需要深入探讨。

+   Mojo 目前不支持 f-string，因此我们需要使用常规的打印。

一旦你了解了变量和函数的基础知识，学习结构体的语法就很容易了，它可以被视为两者的结合。然而，Mojo 中的结构体是一个复杂的概念，如果你想要深入了解，它涵盖了 Mojo 中的所有内容。甚至像`Int`、`String`和`Bool`这样的基本类型在幕后也是结构体，这就是为什么它们的首字母大写，就像类/结构体一样。

* * *

### 比较 Python 和 Mojo 代码的效率

好的，既然我们已经了解了 Mojo 的基本语法，让我们比较一下 Python 和 Mojo 代码的效率，看看为什么它如此神奇并且最近吸引了如此多的关注。

让我们把以下代码放入一个名为`sum_up.py`的 Python 文件中：

```py
def sum_up(n):
    sum = 0
    for i in range(1, n+1):
        sum += i

    return sum

def main():
    print(sum_up(1000_000_000))

if __name__ == "__main__":
    main()
```

并将此代码放入一个名为`sum_up.mojo`的 Mojo 文件中：

```py
fn sum_up(n: Int) -> Int:
    var sum: Int = 0
    for i in range(1, n+1):
        sum += i

    return sum

fn main():
    print(sum_up(1000_000_000))
```

注意，对于 Mojo 文件，我们必须定义一个名为`main()`的函数作为入口点，但不需要调用它。

在 Linux 中，我们可以使用`time`命令来测量命令的执行时间。让我们先运行 Mojo 文件，否则，如果我们先运行 Python 文件，你可能会失去耐心 😅：

```py
$ time mojo sum_up.mojo 
500000000500000000

real    0m0,134s
user    0m0,161s
sys     0m0,004s
```

代码瞬间完成，不到一秒！

现在让我们用我们老朋友 Python 编写的相同代码来尝试：

```py
$ time python sum_up.py 
500000000500000000

real    0m41,312s
user    0m41,288s
sys     0m0,007s
```

这次耗时超过 40 秒。慢了 100 多倍！

根本原因在于 Mojo 是一种编译型语言，而 Python 是一种解释型语言。同样的代码在编译型语言中比在 Python 中快 100 倍并不令人惊讶。然而，语法如此类似于 Python 并且对 Python 用户如此友好确实令人惊讶。如果我们的数据处理和 ML/AI 代码能够通过最小的代码更改实现 100 倍的速度提升，那将是极好的。

* * *

### 在 Mojo 中直接运行 Python 代码

从长远来看，当 Mojo 成熟并成为 Python 的真实超集时，我们应该能够立即使用 Mojo 并直接用 Mojo 运行 Python 代码，就像我们可以在 TypeScript 中编写有效的 JavaScript 代码一样。

然而，目前我们只能在 Mojo 中导入 Python 模块，然后从 Mojo 代码中调用 Python 函数和与 Python 对象交互。让我们创建一个名为`call_python_in_mojo.mojo`的新文件，并导入上面创建的`sum_up.py`模块，然后在 Mojo 中直接运行它：

```py
from python import Python

fn main() raises:
    Python.add_to_path(".")
    let mypython = Python.import_module("sum_up")

    let result = mypython.sum_up(1000_000_000)
    print(result)
```

注意，我们需要添加 Python 模块的路径，以便 Mojo 可以找到它。我们可以使用以下命令运行此代码：

```py
time mojo call_python_in_mojo.mojo
```

你会发现速度与直接用 Python 运行代码相同，这有点令人失望。然而，需要注意的是，Mojo 仍然处于早期开发阶段，许多功能尚未实现。预计随着时间的推移，其可用性和与 Python 的集成将变得更好。

* * *

在这篇文章中，我们介绍了 Mojo 的基础知识，这是一种新的编程语言，旨在成为 Python 的超集，因此其语法与 Python 非常相似。我们体验了 Mojo 代码的简单语法和惊人的速度，这对于数据处理和机器学习来说非常有吸引力。

然而，Mojo 仍然非常新，尚未完全成熟。它还需要一些时间才能准备好供普通开发者在工作中使用。尽管如此，跟踪这种语言并不要落后于 AI 的新时代是值得的。当它准备好时，我们可以快速切换以提升我们的效率，这可能会成为一场变革性的事件。

* * *

### 相关文章：

+   [使用 mypy 和 pedantic 进行 Python 类型和验证](https://medium.com/@lynn-kwong/python-typing-and-validation-with-mypy-and-pydantic-a2563d67e6d)

+   [如何在 Python 中正确执行 shell 命令](https://medium.com/gitconnected/how-to-execute-shell-commands-properly-in-python-5b90c1a9213f)
