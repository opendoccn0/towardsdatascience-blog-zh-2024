# Python 装饰器非常有用，但何时使用它们？

> 原文：[`towardsdatascience.com/python-decoration-is-very-useful-but-when-to-use-them-e4f5faab43ec`](https://towardsdatascience.com/python-decoration-is-very-useful-but-when-to-use-them-e4f5faab43ec)

作为 Python 中最独特的特点之一，装饰器可能并不容易理解。然而，无论你是数据科学家、数据工程师还是 Web 开发者，它都将为我们的开发提供极大的便利。

几年前，我写了一篇关于 Python 装饰器的教程文章。如果你想要了解一些关于 Python 装饰器的基础知识，这篇文章非常推荐。

> [**Python 装饰器的最简单教程**](https://towardsdatascience.com/the-simplest-tutorial-for-python-decorator-dadbf8f20b0f)

在这篇文章中，我将总结 Python 装饰器的五种不同使用场景。希望这能给你一些关于何时以及为什么我们应该使用装饰器的想法。

## 1. 快速入门 – 函数装饰器

让我们从 Python 装饰器的基本使用模式开始，即函数装饰器。

假设我们正在开发一个数据分析应用程序。我们想知道某些数据处理函数运行需要多长时间。请查看以下模拟的数据处理函数。

```py
def process_data(data):
    time.sleep(2) # Simulate the elapse time for data processing
    print(f"Done, data is processed.")

data = [1,2,3] # Simple dummy data
```

为了演示目的，我们可以创建一个简单的列表作为模拟数据。我们还可以跳过真实的“数据处理”实现，并使用休眠函数来模拟函数中发生的事情。这也模拟了我们想要测量的“经过时间”。

现在，让我们先不考虑装饰器。我们可以简单地编写如下代码来测量`process_data()`函数的性能。

```py
import time

start_time = time.time()
process_data(data)
end_time = time.time()
print(f"The function executed in {end_time - start_time:.3f} seconds")
```

我们首先需要导入`time`模块。然后，我们可以获取运行函数之前的起始时间戳，接着运行函数。函数执行完毕后，我们可以获取结束时间戳。这两个时间戳之间的差异将是经过的时间。我还将其四舍五入到小数点后三位以提高可读性。

### 为什么在这里需要装饰器？

上述示例效果很好。但是，如果我们有多个像`process_data()`这样的函数需要多次测量，我们是否应该在应用程序的每个地方都写上开始时间和结束时间？

使用 Python 的**装饰器**，我们不必重复自己。要编写一个装饰器以实现与上述完全相同的结果，我们只需将代码放入嵌套函数中，如下所示。

```py
def performance_metrics(func):

    def wrapper(*args):
        start_time = time.time()
        func(*args)
        end_time = time.time()
        print(f"{func.__name__} executed in {end_time - start_time:.3f} seconds")

    return wrapper
```

在这个嵌套函数中，参数`func`指的是装饰器将要装饰的函数。在我们的例子中，这意味着`process_data()`函数。

然后，在`wrapper()`函数中，我们定义装饰器应该做什么。基本上，代码与我们在上一个示例中做的脚本完全相同，只是我们必须使用`func`来调用原始函数。

在`wrapper(*args)`函数中，我们只是从`process_data(data)`函数中获取所有变量，并将其传递给`func`，以确保我们使用其原始参数执行它。如果您不理解`*args`的魔法，请查看下面的文章。

> [**你真的了解 Python 中的*args 吗？**](https://towardsdatascience.com/do-you-really-know-args-in-python-1e3402c77190)

因此，我们准备好了可以使用的`performance_metrics`装饰器。下面的代码展示了如何使用它。

```py
@performance_metrics
def process_data(data):
    time.sleep(2)
    print(f"Done, data is processed.")

process_data(data)
```

太好了！所以，无论是`process_data()`函数还是其他任何东西，我们都可以添加这个装饰器，它将帮助我们测量执行时间并输出。

## 2. 方法装饰器

现在，让我们看看 Python 装饰器的第二种用法。没有什么神奇的，在我们展示了我们可以在 Python 函数上使用装饰器之后，很自然地会问我们是否可以在类方法上使用它。显然，答案是肯定的。

假设我们必须在类内部编写一个方法来做某事，但我们仍然想测量它的性能。为了实现这一点，我们可以直接将装饰器添加到类方法上。是的，不用担心命名空间，这是正确的方法。

```py
class DataProcessor:
    @performance_metrics
    def process_data(self, data):
        time.sleep(2)
        print(f"Done, data is processed.")

# Test code
processor = DataProcessor()
print(processor.process_data(data))
```

## 3. 类装饰器

现在，如果我们想在一个类的所有方法上使用`performance_metrics`装饰器怎么办？是的，这当然是可以做到的。当然，我不会告诉你一个一个地添加装饰器到方法上。这是一个具有灵活性的选项，但我想要展示的是类装饰器。

我们可以定义一个类级别装饰器如下。

```py
def performance_for_all_methods(cls):
    for name, method in cls.__dict__.items():
        if callable(method):
            setattr(cls, name, performance_metrics(method))
    return cls
```

请注意，我们在这个类装饰器`performance_for_all_methods`内部使用了`performance_metrics`函数装饰器。参数`cls`代表它装饰的类。

在 Python 中，我们可以从类中获取所有定义，例如属性和方法。这个概念与其他编程语言（如 Java）中的“反射”类似。从字典中，我们可以获取工具的名称和工具本身。然后，我们需要检查这个工具是否是一个方法，因为它可能是一个属性或其他东西。我们只需要检查它是否可以通过运行`callable(method)`来调用。

然后，我们可以使用`setattr()`函数“程序化”地将`performance_metrics`装饰器添加到类的每个方法上。

现在，让我们定义一个带有装饰器的示例类和虚拟方法。

```py
def performance_for_all_methods(cls):
    for name, method in cls.__dict__.items():
        if callable(method):
            setattr(cls, name, performance_metrics(method))
    return cls

@performance_for_all_methods
class DataAnalysis:
    def clean_data(self, data):
        time.sleep(1)
        print(f"Done, data is cleaned.")

    def analyze_data(self, data):
        time.sleep(3)
        print(f"Done, data is analyzed.")

# Testing the decorated class
analysis = DataAnalysis()
analysis.clean_data(data)
analysis.analyze_data(data)
```

工作得很好！

请注意，这个演示旨在向您展示我们可以在类级别装饰器中做很多可定制的事情，所以不要局限于示例中的用例。尝试自己探索更多用例！

## 4. 堆叠装饰器

你知道我们可以给一个函数添加多个装饰器吗？我想称之为“堆叠装饰器”，希望这能说得通。

假设我们还想添加一个装饰器以确保记录错误。为了演示目的，我将只使用 stdout 日志记录而不是写入文件。

```py
import logging

# Setup basic configuration for logging
logging.basicConfig(level=logging.DEBUG, format='%(asctime)s - %(levelname)s - %(message)s')

# The new decorator for logging
def log_exceptions(func):
    def wrapper(*args):
        try:
            func(*args)
        except Exception as e:
            logging.exception(f"An error occurred in {func.__name__}: {str(e)}")
            raise  # Re-raise the exception after logging
    return wrapper
```

在上面的代码中，我们定义了一个新的装饰器，称为`log_exceptions`。在`wrapper()`函数中，我们将函数的执行放在一个 try-except 块中，以捕获任何可能发生的错误。如果有错误，使用`logging`模块以特定格式记录异常。在实践中，我们应该将错误记录到文件中，但为了这个演示，让我们让它简单一些。

一个重要的亮点是，我们需要添加`raise`语句来重新引发错误。否则，错误将被完全处理，整个过程将被视为成功。

现在，让我们在`process_data()`函数中添加一个额外的模拟，以模拟如果数据为空将引发自定义错误的情况。

```py
@performance_metrics
@log_exceptions
def process_data(data):
    # Simulate a condition that could raise an error
    if not data:
        raise ValueError("No data provided")
    # Simulate data processing delay
    time.sleep(2)
    print(f"Data processed with {len(data)} records")
```

看！我们已经添加了`performance_metrics`装饰器和`log_exceptions`装饰器。在函数内部，我们添加了对无数据场景的额外模拟。

让我们先使用有效数据测试它。

它成功了！结果与之前的例子保持不变。然而，如果我们故意将一个空的`data`传递给函数，第二个`log_exceptions`将显示其影响。

```py
process_data([])
```

请注意，截图中的绿色框中突出显示的内容是日志输出的确切内容。

## 5. 参数化装饰器

现在，假设我们不想在数据为空时抛出错误，而只是给出警告。然而，我们希望使用装饰器中的参数来控制警告行为。也就是说，如果我们启用此功能，装饰器将检测数据是否为空并给出警告。或者，如果此功能被禁用，则不显示警告。

看看我们如何定义一个装饰器来做到这一点。

```py
import time
import logging

logging.basicConfig(level=logging.DEBUG, format='%(asctime)s - %(levelname)s - %(message)s')

def performance_metrics(warn_on_empty=True):
    def decorator(func):
        def wrapper(*args):
            if warn_on_empty and not args[0]:
                logging.warning(f"No data provided to {func.__name__}. Execution halted.")
                print("Execution halted due to no data.")
            start_time = time.time()
            result = func(*args)
            end_time = time.time()
            elapsed_time = end_time - start_time
            print(f"{func.__name__} executed in {elapsed_time:.3f} seconds")
            return result
        return wrapper
    return decorator
```

请不要被 3 级嵌套函数吓到。如果你看看两个内部函数`decorator(func)`和`wrapper(*args)`，它们与我们上面定义的原始`performance_metric`装饰器完全一样。当然，为了满足新的要求，我们必须在`wrapper(*args)`函数中添加以下功能。

那就是添加 if 条件来检查布尔变量`warn_on_empty`是否为真（意味着警告功能已启用），并且第一个参数（在我们的例子中，这将将是`data`变量）为空。

我们可以回到使用我们原来的`process_data(data)`函数。同时，别忘了添加我们新的带参数的装饰器，并启用它。

```py
@performance_metrics(warn_on_empty=True)
def process_data(data):
    time.sleep(2)
    print(f"Done, data is processed.")
```

让我们先使用有效数据运行该函数。

与之前的行为没有不同。装饰器只会输出性能指标。

现在，让我们尝试将一个空列表传递给函数。

警告信息显示，因为数据为空。这正是我们想要的。

如果你愿意，我们还可以通过将`warn_on_empty`设置为 false 来测试禁用该功能。

```py
@performance_metrics(warn_on_empty=False)
def process_data(data):
    time.sleep(2)
    print(f"Done, data is processed.")

# Test code
process_data([])
```

太好了，参数按预期工作。如果你现在理解了这一点，请随意做你的作业，尝试将参数化装饰器用于其他目的。例如，添加一个超时参数，如果数据处理时间超过一定秒数，则终止线程。

## 摘要

在这篇文章中，我介绍了 Python 装饰器的五种常见和典型用法。从基本的函数装饰器到堆叠和参数化装饰器。希望这能提供一些关于我们何时可以或应该使用装饰器的想法。

当然，我并不是在说服你到处使用装饰器。当我们应该使用它来降低复杂性并使我们的代码整洁有序，还是它可能会产生更多开销或降低可读性时，这将由你自己的判断来决定。祝编码愉快！
