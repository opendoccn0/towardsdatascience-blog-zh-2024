# 自动微分（AutoDiff）：带示例的简要介绍

> 原文：[`towardsdatascience.com/automatic-differentiation-autodiff-a-brief-intro-with-examples-3f3d257ffe3b`](https://towardsdatascience.com/automatic-differentiation-autodiff-a-brief-intro-with-examples-3f3d257ffe3b)

在目前最常用的框架中

![由 Bozhin Karaivanov 在 Unsplash 上拍摄的照片](img/246dd08ed7e975d1ec12ecbc6615e865.png)

由 [Bozhin Karaivanov](https://unsplash.com/@bkaraivanov?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上拍摄的照片

## 微分在现代机器学习优化中的基本作用

机器学习的核心在于损失/目标函数的优化。这个优化过程严重依赖于计算这些函数相对于模型参数的梯度。正如 Baydin 等人在他们全面的调查[1]中阐述的那样，这些梯度指导了优化算法（如随机梯度下降（SGD））中的迭代更新：

*θₜ₊₁ = θₜ – α ∇θ L(θₜ)*

位置：

+   θₜ 表示步骤 t 时的模型参数

+   α 是学习率

+   ∇_θ L(θₜ) 表示损失函数 L 关于参数 θ 的梯度

这个简单的更新规则掩盖了在具有数百万甚至数十亿参数的深度神经网络中计算梯度的复杂性。

* * *

## 2. 微分三角

微分通常可以以三种主要方式执行。**符号**、**数值**和**自动**微分。我们现在将简要讨论它们之间的区别。

### 2.1 符号微分

*符号*微分涉及数学表达式的操作，以产生精确的导数。如果你曾经上过任何微积分的入门课程，这种方法一定是你第一次接触微分。虽然它提供了精确的结果，但它往往会导致表达式膨胀，这使得它在机器学习中典型的复杂、嵌套函数中不实用[1]。

考虑函数 *f(x) = x⁴ + 3x² + 2x*。符号微分将产生：

*f'(x) = 4x³ + 6x + 2*

虽然这对于具有清晰解析闭形式的简单函数来说是可管理的，但想象一下具有数千个非线性性和多个跳跃连接、分支、头部的神经网络的复杂性吧！

### 2.2 数值微分

数值微分使用有限差分近似导数，遵循导数的正式定义，即：

*f'(x) ≈ f(x + h) – f(x) / h*

此方法简单地尝试通过**赋予** *h* **一个非常小的值**并计算它对 *f* 输出的影响来计算 *f’* 的近似值。虽然实现起来很简单，但它很容易受到截断误差（对于大的 h）和舍入误差（对于小的 h）的影响[2]。此外，它的计算成本随着输入变量数量的增加而急剧增加，因为每个输入 xᵢ 都需要单独调用函数。

### 2.3 自动微分

与前两种方法相比，自动微分（简称**AutoDiff**）在符号方法和数值方法之间取得了平衡，通过系统地应用**链式法则**到基本操作和函数，有效地计算精确的导数（达到机器精度）。简而言之，[链式法则](https://tutorial.math.lamar.edu/classes/calci/chainrule.aspx)基本上说，复合函数的导数是其组成部分函数导数的乘积。从数学上讲，如果我们有两个函数 *y = f(u*) 和 *u = f(x*), 我们有：

***dy/dx = dy/du × du/dx***

其中：

+   *dy/dx* 是 *y* 对 *x* 的导数（我们试图找到的整体导数 - 在深度学习模型的情况下，*y* 通常是最终损失，而 *x* 是目标权重）

+   *dy/du* 是 *y* 对中间变量 *u* 的导数

+   *du/dx* 是中间变量 *u* 对 *x* 的导数

利用链式法则，以及我们接下来将要讨论的一些实现细节，我们可以以非常优化的方式计算梯度。

* * *

## 3. AutoDiff 模式：前向和反向

自动微分可以通过两种实际方法实现，即**前向**模式和**反向**模式微分，每种方法根据使用情况都有一些计算上的优势和劣势。

### 3.1 前向模式

前向模式 - 也称为从左到右 - 自动微分在函数评估的同时计算**方向导数**。它对于具有少量输入和大量输出的函数特别有效 [3]。

从数学上讲，对于一个函数 y = f(x) 其中 x ∈ ℝⁿ 和 y ∈ ℝᵐ，前向模式在一边计算雅可比-向量积：

![](img/6f3000a4920f7ce9ddc2660455a9c441.png)

W[here](https://maximerobeyns.com/of_vjps_and_jvps) ***J*** 是雅可比矩阵，***dot{x}*** 是种子向量。有关雅可比-向量积的详细解释，请参见此处。

让我们实现一个简单的前向模式 AD：

```py
class Dual:
    def __init__(self, value, derivative):
        self.value = value
        self.derivative = derivative # works as dot{x}

    def __add__(self, other):
        return Dual(self.value + other.value, self.derivative + other.derivative)

    def __mul__(self, other):
        return Dual(self.value * other.value, 
                    self.value * other.derivative + self.derivative * other.value)

    def __pow__(self, n):
        return Dual(self.value ** n, 
                    n * (self.value ** (n-1)) * self.derivative)
def f(x):
    return x**4 + 3*x**2 + 2*x

x = Dual(2.0, 1.0)  # x = 2, dx/dx = 1 (~> dot{x})
result = f(x)

print(f"f(2) = {result.value}, f'(2) = {result.derivative}")
# Output: f(2) = 42.0, f'(2) = 58.0
```

如所示，前向自动微分在评估函数时**与其导数**一起增强每个中间变量。它涉及用**原始中间值及其导数的元组（也称为原值与导数的配对）**替换通过函数流动的各个浮点值。

要计算函数对输入变量的偏导数，我们必须为每个感兴趣的输入变量运行**单独的前向传递**，并设置相应的种子为 1。前向模式自动微分产生相应的雅可比矩阵 ***J*** 的一列。

对于二维输入 ***x ∈ R²***，将 ***dot{x}*** 设置为 [1, 0] 得到 ***J*** 的第一列，这是对 *x₁* 的偏导数；将其设置为 [0, 1] 得到第二列，这是对 *x₂* 的偏导数。

Ari Seff 在他的**[AutoDiff 视频中](https://youtu.be/wG_nF1awSSY?t=305)**解释得很好。

### 3.2 反向模式

反向模式自动微分是当前主要深度学习框架中使用的 AD 方法，它通过从输出开始**向后**通过**[计算图（见[6]）](https://simple-english-machine-learning.readthedocs.io/en/latest/neural-networks/computational-graphs.html)**传播导数，然后应用链式法则直到遍历整个图**来计算梯度。它对于具有许多输入和少量输出的函数特别有效，这是神经网络中的典型情况 [3]。

反向模式计算向量-雅可比乘积，这在 PyTorch 的“**使用`autograd`进行向量微积分”**部分中有所解释 [这里](https://pytorch.org/tutorials/beginner/blitz/autograd_tutorial.html)。

这里是一个反向模式自动微分简化的实现：

```py
class Node:
    def __init__(self, value):
        self.value = value
        self.grad = 0
        self._backward = lambda: None # this is defined as the forward mode is done based on the computation graph. 
        self._prev = set()

    def __add__(self, other):
        other = other if isinstance(other, Node) else Node(other)
        out = Node(self.value + other.value)
        out._prev = {self, other}
        def _backward():
            self.grad += out.grad
            other.grad += out.grad
        out._backward = _backward
        return out

    def __mul__(self, other):
        other = other if isinstance(other, Node) else Node(other)
        out = Node(self.value * other.value)
        out._prev = {self, other}
        def _backward():
            self.grad += other.value * out.grad
            other.grad += self.value * out.grad
        out._backward = _backward
        return out

    def __pow__(self, n):
        out = Node(self.value ** n)
        out._prev = {self}

        def _backward():
            self.grad += n * (self.value ** (n-1)) * out.grad 

        out._backward = _backward
        return out

def backward(node):
    topo = []
    visited = set()
    def build_topo(v):
        if v not in visited:
            visited.add(v)
            for child in v._prev:
                build_topo(child)
            topo.append(v)

    build_topo(node)
    node.grad = 1
    for node in reversed(topo):
        node._backward()

# Example usage
x = Node(2.0)

y = x**4 + 3*x**2 + 2*x

backward(y)

print(f"f(2) = {y.value}, f'(2) = {x.grad}")
# Output: f(2) = 42.0, f'(2) = 58.0
```

此实现构建一个计算图，然后在调用输出上的`backward`方法时反向遍历它，以计算梯度，模拟深度学习框架中使用的流程。

当我们考虑具有许多输入（参数）和少量输出（在机器学习中通常是单个损失值）的函数时，**正向**和**反向**模式在计算复杂度上的**关键区别**变得明显，这使得反向模式成为深度学习的首选选择 [1]。原因是，在正向模式中，为每个输入元素 xᵢ计算梯度需要通过计算图进行**单独**的前向遍历。

* * *

## 4. 实现策略：运算符重载与源代码转换

### 4.1 运算符重载

运算符重载，如我们之前的示例所示，重新定义了数学运算以计算结果及其导数。这是 PyTorch 和许多基于 Python 的 AD 库所采用的方法 [4]。

### 4.2 源代码转换

源代码转换分析修改源代码以插入导数计算。虽然实现起来更复杂，但它可以导致更优化的代码，尤其是在**静态**计算图的情况下 [1]。像 Tapenade 这样的工具就使用这种方法。

这里有一个源代码转换可能如何工作的概念示例：

```py
# Original function
def f(x):
    return x**4 + 3*x**2 + 2*x

# Transformed function (conceptual, not actual code)
def f_and_gradient(x):
    # Forward pass
    t1 = x**2
    t2 = t1**2
    t3 = 3 * t1
    t4 = 2 * x
    y = t2 + t3 + t4

    # Backward pass
    dy = 1
    dt4 = dy
    dt3 = dy
    dt2 = dy
    dt1 = 2 * x * dt3 + 2 * t1 * dt2
    dx = 4 * x**3 * dy + 6 * x * dy + 2 * dy

    return y, dx 
```

这种转换版本在单次代码遍历中计算函数值及其梯度。如您所见，它对于大规模应用（如深度学习）来说，灵活性和可扩展性并不高。

* * *

## 5. AutoDiff 在野：PyTorch vs. JAX

### 5.1 PyTorch

PyTorch 使用动态计算图，在操作执行时即时构建。这允许网络架构的灵活性，并便于调试 [5]。

```py
import torch

def f(x):
    return x**4 + 3*x**2 + 2*x

x = torch.tensor([2.0], requires_grad=True)
y = f(x)
y.backward()
print(f"f(2) = {y.item()}, f'(2) = {x.grad.item()}")
# Output: f(2) = 42.0, f'(2) = 58.0
```

PyTorch 的`autograd`引擎在有向无环图（DAG）中记录操作，其中叶子是输入张量，根是输出张量。在反向传递过程中，它通过遍历此图来计算梯度 [5]。

为了更详细地解释 PyTorch 的 autograd 是如何工作的，我强烈推荐观看 Andrej Karpathy 的**[神经网络：从零到英雄](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)**播放列表中的第一个视频。

### 5.2 JAX

由谷歌研究开发的 JAX，一方面使用静态计算图，并利用 XLA（加速线性代数）进行高效编译以实现更好的性能。它提供了自动微分、向量化以及编译的函数转换，如`grad`、`vmap`和`jit`[4]。

```py
import jax
import jax.numpy as jnp

@jax.jit
def f(x):
    return x**4 + 3*x**2 + 2*x

df = jax.grad(f)

x = 2.0
print(f"f(2) = {f(x)}, f'(2) = {df(x)}")
# Output: f(2) = 42.0, f'(2) = 58.0

# Vectorized computation
vdf = jax.vmap(df)
x_vec = jnp.array([1.0, 2.0, 3.0])

print(f"f'(x) for x=[1,2,3]: {vdf(x_vec)}")
# Output: f'(x) for x=[1,2,3]: [10\. 58\. 154.]
```

JAX 的方法允许在 GPU 和 TPU 等加速器上高效编译和执行[4]。查看 JAX 开发者提供的**["自动微分食谱"(The Autodiff Cookbook)](https://jax.readthedocs.io/en/latest/notebooks/autodiff_cookbook.html)**，以更深入地了解他们的实现。

注意到 PyTorch 的实现需要首先进行一次前向传递，然后随着反向计算，梯度变得可访问，而在 JAX 中，可以在任何定义的函数上调用`jax.grad`转换，而无需手动调用该函数本身。

* * *

## 6. 自动微分的一些高级主题

### 6.1 高阶导数

需要注意的一点是，自动微分不仅限于一阶导数。通过将 AD 应用于其自身输出，我们可以计算高阶导数。这对于使用二阶信息（Hessians）的优化算法，如牛顿法，至关重要。

在 JAX 中，特别是，计算高阶导数相当直接：

```py
import jax
import jax.numpy as jnp

def f(x):
    return x**4 + 3*x**2 + 2*x

ddf = jax.grad(jax.grad(f))
x = 2.0

print(f"f''(2) = {ddf(x)}")
# Output: f''(2) = 102.0
```

只需在您的函数上两次调用`grad`函数转换即可。

### 6.2 向量-雅可比积（VJPs）和雅可比-向量积（JVPs）

VJPs（向量-雅可比积）和 JVPs（雅可比-向量积）分别是反向和正向模式自动微分（AD）的基本构建块。理解这些操作对于实现高效的定制梯度至关重要。

JAX 为这些操作提供了显式函数：

```py
import jax
import jax.numpy as jnp

def f(x):
    return jnp.array([x**2, x**3])

x = 2.0
y, vjp_fn = jax.vjp(f, x)

print(f"VJP: {vjp_fn(jnp.array([1.0, 1.0]))[0]}")

primal, jvp_fn = jax.jvp(f, (x,), (1.0,))
print(f"JVP: {jvp_fn}")

# Output:
# VJP: 16.0
# JVP: [4\. 12.]
```

### 6.3 通过迭代过程进行 AD

将 AD 应用于迭代过程，如优化循环或循环神经网络，需要谨慎处理以避免过度使用内存。使用检查点和可逆计算等技术来平衡内存使用和计算成本[1]。

* * *

## 7. 自动微分对深度学习的影响

自动微分，尤其是**反向**模式 AD，在深度学习革命中发挥了关键作用。它允许高效地计算与损失值相关的数百万个参数的梯度。这种效率使得训练越来越复杂的模型成为可能，推动了自然语言处理、计算机视觉和强化学习等领域的发展[2]。

一些需要提到的关键影响：

1.  **架构灵活性**：AD 允许研究人员轻松地实验新型网络架构，而无需手动推导梯度。

1.  **计算效率**：逆模式 AD 使得训练具有数百万或数十亿参数的非常深的网络成为可能。

1.  **高阶优化**：易于访问高阶导数，使得更复杂的优化技术变得可行。

1.  **自定义可微操作**：研究人员可以定义自定义可微操作，扩展可能模型架构的范围。

## 8. 结论与未来方向

自动微分已成为机器学习不可或缺的工具，使得越来越复杂的模型训练成为可能。随着我们推动人工智能的边界，AD 研究出现了几个令人兴奋的方向：

1.  **概率编程的 AD**：扩展 AD 以处理概率计算并实现更灵活的贝叶斯推理。

1.  **可微编程**：超越传统神经网络，使整个程序可微。

1.  **硬件特定优化**：针对专用 AI 硬件定制 AD 算法。

1.  **稀疏和结构化计算的 AD**：开发针对科学计算中常见的稀疏或结构化问题的有效 AD 技术。

随着这些领域的发展，我们可以期待 AutoDiff 在推动机器学习和人工智能领域继续发挥关键作用。

## 参考文献

[1] Baydin, A. G., Pearlmutter, B. A., Radul, A. A., & Siskind, J. M. (2018). 自动微分在机器学习中的应用：综述。Journal of Machine Learning Research, 18, 1–43.

[2] Grosse, R. (2019). 自动微分。CSC421/2516 讲义，多伦多大学。

[3] Andmholm. (2023). 什么是自动微分。Hugging Face 博客。

[4] JAX 团队. (2024). 自动微分与 JAX 生态系统. JAX 文档。

[5] PyTorch 团队. (2024). Autograd：自动微分. PyTorch 教程。

[6] [`simple-english-machine-learning.readthedocs.io/en/latest/neural-networks/computational-graphs.html`](https://simple-english-machine-learning.readthedocs.io/en/latest/neural-networks/computational-graphs.html)
