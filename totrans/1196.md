# 用一行代码将你的 Python 函数转换为装饰器

> 原文：[`towardsdatascience.com/turn-your-python-function-into-a-decorator-with-one-line-of-code-1ebd738f31c0`](https://towardsdatascience.com/turn-your-python-function-into-a-decorator-with-one-line-of-code-1ebd738f31c0)

你想写一个装饰器但记不起语法吗？装饰器有一个相当复杂的语法，涉及大量的样板代码。在这篇文章中，我们将展示编写装饰器的一种更简单的方法。这种方法将更短、更清晰、更易于阅读。让我们开始编码！

* * *

## 创建装饰器的默认方式

下面的代码是创建装饰器的默认方式。它测量装饰的函数运行的时间。查看 [这篇文章](https://mikehuls.medium.com/six-levels-of-python-decorators-1f12c9067b23) 了解装饰器的深入探讨。

```py
def timer(name:str) -> Callable:
    def decorator(func:Callable) -> Callable:
        @wraps(func)
        def decorator_implementation(*args, **kwargs):
            try:
                print(f"TIMER:   {name} start")
                strt = time.perf_counter()
                return func(*args, **kwargs)
            finally:
                print(f"TIMER:   {name} finished in {time.perf_counter() - strt}")
        return decorator_implementation
    return decorator
```

这样我们可以像这样使用我们的代码：

```py
@timer(name="test")
def my_func(name:str, age:int) -> str:
    return f"{name} is {age} years old"

my_func(name="mike", age=34)
# TIMER:   test start
# mike is 34 years old
# TIMER:   test finished in 5.299999999998532e-06
```

* * *

### 这种方法有什么问题？

个人来说，我从来记不起如何编写装饰器，总是不得不从旧项目中复制粘贴代码。我认为这是因为难以阅读的语法，它涉及 3 个嵌套函数，这使得装饰器更难理解。让我们来看看如何简化它。

> [**Python 的 args, kwargs 以及传递参数给函数的所有其他方式**](https://towardsdatascience.com/python-args-kwargs-and-all-other-ways-to-pass-arguments-to-your-function-bd2acdce72b5)

* * *

## 编写装饰器的更简单方法

下面的实现与前面部分中的装饰器执行完全相同的功能，但只需要一个函数。它更易于阅读，我们只需要添加 `@contextmanager` 装饰器，并通过 `yield` 将函数转换为生成器。

```py
@contextmanager
def timer(name:str) -> Generator:
    try:
        print(f"TIMER:   {name} start")
        strt = time.perf_counter()
        yield
    finally:
        print(f"TIMER:   {name} finished in {time.perf_counter() - strt}")
```

总的来说，我们可以以完全相同的方式使用这个函数：

```py
@timer(name="AS DEC")
def my_func(name:str, age:int) -> str:
    return f"{name} is {age} years old"

my_func(name="mike", age=34)
# TIMER:   AS DEC start
# mike is 34 years old
# TIMER:   AS DEC finished in 5.399999999995686e-06
```

* * *

### 作为上下文管理器的功能

个人而言，我发现新的函数更易于阅读和理解。我们需要进行一些简单的修改，但它们提供了很多功能。装饰函数变得更容易，我们甚至可以将装饰器函数（如上面的例子中的 `timer`）用作装饰器 *和* **上下文管理器**：

```py
with timer(name='ctx_manager'):
    print("In context-manager")

# TIMER:   ctx_manager start
# In context-manager
# TIMER:   ctx_manager finished in 4.200000000002813e-06How is this possible?
```

> [**Python 上下文管理器绝对入门**](https://towardsdatascience.com/understanding-python-context-managers-for-absolute-beginners-4873b6249f16)

* * *

### 装饰器和上下文管理器的组合

我们甚至可以在同一个块中使用同一个装饰器函数作为装饰器 *和* 上下文管理器：

```py
with timer(name='as ctx'):
    fn_with_ctx_decorator(name="john", age=42)
    print("In context-manager")

# TIMER:   as ctx start
# TIMER:   AS DEC start
# john is 42 years old
# TIMER:   AS DEC finished in 3.7000000000023126e-06
# In context-manager
# TIMER:   as ctx finished in 3.0000000000002247e-05
```

> [**如何使用 Python 布隆过滤器仅用 77MB 存储和查询 1 亿条项目**](https://towardsdatascience.com/how-to-store-and-query-100-million-items-using-just-77mb-with-python-bloom-filters-6b3e8549f032)

* * *

## 这是如何工作的？

在底层，`contextlib` 通过使用 `@contextmanager` 将我们的装饰器函数包装在一个对象中，该对象既可以作为装饰器也可以作为上下文管理器。这种工作方式相当技术性，非常有趣，需要单独的文章来解释。[关注我](https://mikehuls.medium.com)以保持关注！

对于本文的范围来说，知道 `contextlib` 使用 `@contextmanager` 装饰器将我们的装饰器函数转换为可以同时用作装饰器和上下文管理器的对象就足够了。

* * *

### 缺点

尽管新的装饰器为我们提供了很多功能，但也有一些缺点。最突出的一点是，在我们的装饰器函数中，我们无法访问我们实际装饰的函数。我们也没有访问其参数和关键字参数的能力。这阻止了我们修改这些变量，但在我看来，这通常是很少需要做的事情。

第二个缺点是，装饰器函数*必须*是一个生成器函数。这意味着它必须在某个地方`yield`。这可能会迫使你重写一些代码。

> [**Python: **init** 不是构造函数：Python 对象创建的深入探讨**](https://towardsdatascience.com/python-init-is-not-a-constructor-a-deep-dive-in-python-object-creation-9134d971e334)

* * *

## **结论**

使用 `@contextmanager`，编写装饰器既简单又易于阅读。它处理了很多样板代码，甚至还可以作为上下文管理器。缺点是，由于所有这些自动化和“底层的魔法”，你失去了对函数及其参数的一些控制。

`contextlib` 在底层的工作方式相当复杂，值得单独写一篇文章，所以如果你感兴趣，请[关注我](https://mikehuls.substack.com)！

我希望这篇文章像我希望的那样清晰，但如果不是这样，请告诉我我可以做些什么来进一步澄清。同时，请查看我关于各种编程相关主题的**[其他文章](https://mikehuls.com/articles)**，例如这些：

+   [Git 初学者指南：通过视频游戏理解 Git](https://mikehuls.medium.com/git-for-absolute-beginners-understanding-git-with-the-help-of-a-video-game-88826054459a)

+   [创建并发布您自己的 Python 包](https://mikehuls.medium.com/create-and-publish-your-own-python-package-ea45bee41cdc)

+   [使用 FastAPI 在 5 行代码内创建快速、自动文档、易于维护和使用的 Python API](https://mikehuls.medium.com/create-a-fast-auto-documented-maintainable-and-easy-to-use-python-api-in-5-lines-of-code-with-4e574c00f70e)

开心编码！

— Mike

*P.S: 喜欢我在做的事情吗？[关注我](https://mikehuls.medium.com/)!*

> [**Mike Huls – Medium**](https://mikehuls.medium.com)
