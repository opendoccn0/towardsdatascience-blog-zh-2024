# JAX 中的自动向量化

> 原文：[`towardsdatascience.com/automatic-vectorization-in-jax-801e53dfe99c`](https://towardsdatascience.com/automatic-vectorization-in-jax-801e53dfe99c)

JAX 以其处理数学计算和机器学习的速度、效率和灵活性而闻名。但它的一个不太为人所知的超级能力——可以让你摆脱编写无穷无尽的循环和模板代码的能力——是**自动向量化**。

![照片由 Hamish 在 Unsplash 提供](img/82d58c2dffe429996da674a1291089b4.png)

照片由 [Hamish](https://unsplash.com/@el_ham?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

如果你曾经编写过处理数组或批量数据的代码，你就知道优化并行性是多么的繁琐。但有了 JAX 的**`vmap`**（向量映射）函数，你可以告别那些丑陋的循环，迎来简洁、高效和并行化的代码。

在这篇文章中，我们将深入探讨 JAX 中的自动向量化。我们将探讨向量化是如何工作的，为什么它对于加速计算至关重要，以及如何利用 JAX 的`vmap`避免编写显式的循环。在这个过程中，我们将探讨一些真实世界的例子，并展示一些代码，这将让你更加喜爱 JAX。

准备好了吗？让我们开始吧！

* * *

## 向量化是怎么回事？

在我们深入探讨 JAX 的具体内容之前，让我们先来谈谈一般意义上的**向量化**。在传统的编程中，你可能会在循环中一次处理一个数据点。例如，如果你想对一个数组的每个元素应用一个函数，你可能会使用一个`for`循环遍历每个元素并计算结果。类似于以下这样的代码：

```py
x = [1, 2, 3, 4, 5]
y = []

for i in x:
    y.append(i**2)

print(y)
```

我们得到的结果如下：

```py
[1, 4, 9, 16, 25]
```

对于小数据量来说，这没问题，但当你处理大型数组或复杂的计算（如深度学习模型）时，这种方法很快就会变得低效。当你本可以一次性处理整个数组时，你却在浪费 CPU 周期逐个元素迭代！

## 进入向量化

**向量化**是指在数组（或数据批次）上同时执行操作，而不是逐个处理元素。其理念是，现代 CPU 和 GPU 被设计成可以并行处理这类批量操作。像 NumPy、TensorFlow 和 PyTorch 这样的库鼓励使用向量化，因为它比编写显式循环要快得多。

例如，你可以使用 NumPy 重写上面的示例，以利用向量化：

```py
import numpy as np

# NumPy: apply the function to the whole array at once
x = np.array([1, 2, 3, 4, 5])
y = x**2

print(y)
```

我们得到以下输出：

```py
[ 1  4  9 16 25]
```

在这种情况下，NumPy 不是通过遍历`x`来循环，而是一次性对整个数组应用操作，这要快得多。

* * *

## JAX 的向量化有何特别之处？

我的意思是，这是一个自然而然会提出的问题，因为我们已经有了用于向量化的 NumPy。

JAX 通过使用 **`vmap`** 自动向量化这一概念，并对其进行超级强化。你不必手动重构你的代码来向量化它，`vmap` 使得将任何函数应用于数组或数据批次变得简单，而不需要编写单个循环。而且最好的部分是？JAX 的 `vmap` 与 JAX 工具箱中的所有其他工具（如 **JIT 编译**、**自动微分** 和 **并行性**）配合得很好。

让我们从基础知识开始。

* * *

## `vmap` 的魔法：让循环消失

在 JAX 中，**`vmap`** 代表 **向量映射**。它允许你将函数逐元素（或批量）应用于数组或输入批次，而无需手动编写循环。你可以将 `vmap` 视为一个自动的 `for` 循环，但它不是顺序执行，而是并行执行。`vmap` 的美妙之处在于它可以与所有你熟悉和喜爱的其他 JAX 功能（如 `jit` 和 `grad`）组合使用。

让我们通过一个简单的例子来说明我的意思：

### 没有使用 `vmap`：循环方法

```py
import jax.numpy as jnp

# Define a simple function
def square(x):
    return x**2

# Create an array of inputs
x = jnp.array([1.0, 2.0, 3.0, 4.0])

# Manually apply the function to each element
y = jnp.array([square(x_i) for x_i in x])

print(y)
```

```py
[ 1\.  4\.  9\. 16.]
```

在这里，我们通过循环手动将 `square` 函数应用于 `x` 的每个元素。但你可以看到，这对大型数据集来说并不理想。循环是顺序的，这意味着它很慢，尤其是对于更大的数组。

### 使用 `vmap`：向量化的方法

现在，让我们使用 **`vmap`** 来 ***向量化这个函数*** 并将其应用于整个数组，而无需我们自己编写循环：

```py
import jax
import jax.numpy as jnp

# Define the same simple function
def square(x):
    return x**2

# Vectorize the function using vmap
vectorized_square = jax.vmap(square)

# Apply the vectorized function to the array
x = jnp.array([1.0, 2.0, 3.0, 4.0])
y = vectorized_square(x)
print(y)
```

嘣！不再有显式的循环！**`vmap`** 自动将 `square` 函数映射到整个数组，并行应用并返回结果。它更简洁、更快、更可扩展。

* * *

## 为什么 `vmap` 是一大亮点：最佳并行化

当你使用 `vmap` 时，你不仅避免了编写循环的麻烦。你通过 JAX 设计在 CPU、GPU 和 TPUs 上高效工作而解锁了真正的性能提升。当你使用 `vmap` 向量化操作时，JAX 可以将它们调度到你的硬件上并并行运行。

这在处理机器学习中的 **批处理** 时尤其强大。你不必遍历批次中的每个样本并应用你的模型或函数，你可以将整个操作向量化，让 JAX 处理它。

让我们通过一个简单的神经网络例子来进一步理解这一点。

* * *

## 向量化神经网络预测

想象你有一个简单的神经网络，你想预测一批输入数据的输出。没有 `vmap`，你将编写一个循环一次预测一个输入。但有了 `vmap`，你可以一次预测整个批次，最大化硬件的效率。

这里是你可能定义一个简单的神经网络前向传递的方式：

```py
import jax.numpy as jnp

# Define a simple neural network
def forward(params, x):
    w, b = params
    return jnp.dot(x, w) + b

# Create random parameters (weights and bias)
params = [jnp.array([[1.0, 2.0], [3.0, 4.0]]), jnp.array([0.5, 0.5])]

# Define a batch of inputs
inputs = jnp.array([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])

# Manually apply the forward pass to each input
outputs = jnp.array([forward(params, x) for x in inputs])

print(outputs)
```

我们得到：

```py
[[ 7.5 10.5]
 [15.5 22.5]
 [23.5 34.5]]
```

这里，我们有一个简单的神经网络，具有权重矩阵 `w` 和偏置 `b`。我们手动将 `forward` 函数应用于批次中的每个输入。

但使用 `vmap`，我们可以避免编写循环，并自动向量化前向传递：

```py
import jax

# Vectorize the forward pass function using vmap
vectorized_forward = jax.vmap(forward, in_axes=(None, 0))

# Apply the vectorized function to the batch of inputs
outputs = vectorized_forward(params, inputs)

print(outputs)
```

输出：

```py
[[ 7.5 10.5]
 [15.5 22.5]
 [23.5 34.5]]
```

## 这里发生了什么？

+   **`in_axes`** 参数告诉 `vmap` 要向量化函数的哪些参数。在这种情况下，`params` 对于所有输入都保持不变（因此我们将它的 `in_axes` 设置为 `None`），而 `inputs` 沿着第 0 轴（行，代表不同的输入样本）进行批处理。

+   JAX 自动将 `forward` 函数应用于批次中的每个样本，从而得到一个输出批次——所有这些都不需要写循环！

这不仅更简洁，而且速度也更快，尤其是如果你在使用 GPU 或 TPU。JAX 在幕后处理所有并行性，使你的代码既优雅又高效。

* * *

## 高级 `vmap`：向量化多个输入

你还可以使用 `vmap` 来向量化接受多个参数的函数。例如，假设我们有一个计算两个向量点积的函数。我们可以将这个函数向量化以处理向量批次：

```py
import jax

# Define a function that computes the dot product of two vectors
def dot_product(x, y):
    return jnp.dot(x, y)

# Create two batches of vectors
x_batch = jnp.array([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])
y_batch = jnp.array([[0.5, 1.5], [2.0, 3.0], [4.0, 5.0]])

# Vectorize the dot product function to handle batches of inputs
vectorized_dot_product = jax.vmap(dot_product)

# Apply the vectorized function to the batches
results = vectorized_dot_product(x_batch, y_batch)

print(results)
```

```py
[ 3.5 18\.  50\. ]
```

在这里，`x_batch` 和 `y_batch` 都是向量批次，`vmap` 将 `dot_product` 函数应用于来自批次的每个向量对。

## 控制要向量化的轴

你还可以使用 `in_axes` 参数来控制每个输入应该向量化的轴。例如，如果你想对某个输入的第二轴和另一个输入的第一轴进行向量化，你可以在 `in_axes` 中指定这一点。

这里有一个例子，我们在不同的轴上进行了向量化：

```py
import jax

# Define a function that adds two arrays
def add_arrays(x, y):
    return x + y

# Create two arrays
x = jnp.array([[1.0, 2.0], [3.0, 4.0]])
y = jnp.array([5.0, 6.0])

# Vectorize across different axes: the 0th axis of x, and 1st axis of y
vectorized_add = jax.vmap(add_arrays, in_axes=(0, None))

# Apply the vectorized function
result = vectorized_add(x, y)
print(result)
```

```py
[[ 6\.  8.]
 [ 8\. 10.]]
```

在这种情况下，`vmap` 应用在 `x` 的第 0 轴（行）上，而不是对 `y` 进行向量化（因此，`None`）。这种级别的控制使 `vmap` 对于广泛的用例来说非常灵活。

* * *

## 将 `vmap` 与 `jit`、`grad` 和更多功能组合

JAX 的酷之处在于一切都能很好地协同工作。你可以将 `vmap` 与 **JIT 编译**、**自动微分**和其他转换结合使用。

例如，假设你想计算一个向量化函数的梯度。没问题！你可以将 `vmap` 和 `grad` 一起使用：

```py
import jax

# Define a simple quadratic function
def f(x):
    return x**2

# Vectorize the function
vectorized_f = jax.vmap(f)

# Compute the gradient of the vectorized function
vectorized_grad = jax.vmap(jax.grad(f))

# Create an array of inputs
x = jnp.array([1.0, 2.0, 3.0])

# Apply the vectorized gradient function
grads = vectorized_grad(x)

print(grads)
```

```py
[2\. 4\. 6.]
```

在这里，我们使用 `vmap` 将 `grad(f)` 应用到数组 `x` 的每个元素上。结果是 `f` 在 `x` 的每个点上的梯度。

你甚至可以将 **`jit`** 加入其中，使事情变得更快速：

```py
# Apply both vmap and jit
vectorized_grad_jit = jax.jit(jax.vmap(jax.grad(f)))

# Now, apply the JIT-compiled, vectorized gradient function
grads_jit = vectorized_grad_jit(x)

print(grads_jit)
```

```py
[2\. 4\. 6.]
```

使用 **`vmap`**、**`grad`** 和 **`jit`** 一起工作，你可以并行处理大量计算，梯度自动计算并编译以实现最大效率。

* * *

## 结论：让 JAX 使用 `vmap` 承担繁重的工作

JAX 的 **`vmap`** 自动向量化是处理大型数据集、机器学习模型或数学计算的人员最强大的功能之一。它消除了编写显式循环的需要，允许你编写更简洁、更紧凑的代码，同时利用并行硬件的全部功能。

总结：

+   **向量化**是指并行地对整个数组或数据批次应用操作，这比使用循环要快得多。

+   JAX 的**`vmap`**允许你自动向量化任何函数，这意味着你可以在不写任何循环的情况下将其应用于数据批次。

+   **`vmap`**可用于从简单的元素级操作到复杂的神经网络训练的任何东西，并且它可以与其他 JAX 工具如**`jit`**和**`grad`**无缝集成。

+   通过使用**`vmap`**，你可以避免编写样板代码，让 JAX 处理优化你的计算以实现并行性和性能的繁重工作。

所以，下次当你发现自己正在编写`for`循环时，停下来问问自己：**我能用`vmap`吗？**答案很可能是肯定的，你的代码（以及你的硬件）都会感谢你！
