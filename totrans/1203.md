# 深入理解 JAX 中的自动微分：深入探讨

> 原文：[`towardsdatascience.com/understanding-automatic-differentiation-in-jax-a-deep-dive-179bbdf01e87`](https://towardsdatascience.com/understanding-automatic-differentiation-in-jax-a-deep-dive-179bbdf01e87)

欢迎来到 JAX 的世界，在这里微分是自动发生的，比凌晨 3 点充满咖啡因的程序员还要快！在这篇文章中，我们将深入探讨自动微分（AD）的概念，这是 JAX 的核心特性，我们将探讨为什么它对机器学习、科学计算以及任何需要导数的其他环境来说都是一个颠覆性的变革。JAX 的流行度最近有所增加，这得益于由可微分编程推动的科学机器学习领域的兴起。

但等等——在我们深入之前，让我们先提出基本问题。

+   什么是 JAX？

+   我们为什么一开始就需要自动微分？

+   最重要的是，JAX 是如何让它变得更酷（并且更容易）的？

别担心；您将带着微笑离开，并且希望您能在工具箱中找到一个新的工具，用于像专业人士一样处理导数。准备好了吗？让我们开始吧。

* * *

## 究竟什么是 JAX？

JAX 是由 Google 开发的库，旨在用于**高性能数值计算**和**机器学习研究**。在其核心，JAX 使得编写可微分、可并行化和可编译在 GPU 和 TPU 等硬件加速器上运行的代码变得极其容易。JAX 背后的原始团队与编写了**autograd 库**的人是同一批人。这是一个理解自动微分基本原理的绝佳库。因此，JAX 也继承了 autograd 的优点，并增加了有趣的功能。

但 JAX 不仅仅是工具箱中的另一个工具——它是一个工具，**用更高效的东西替换了您的工具箱**。

这就是 JAX 之所以出色的原因：

1.  **Autograd**：JAX 可以轻松计算函数的导数，无论其多么复杂。您只需用单个命令包装您的函数，然后——就有了梯度。

1.  **使用`vmap`进行向量化**：您可以在不重写代码的情况下向量化函数（使它们更快且对 GPU/TPU 友好）。

1.  **使用`jit`进行即时编译**：您的 Python 代码会神奇地编译成高度优化的机器代码，可以在 GPU 上运行。

1.  **Python 原生**：如果您了解 NumPy，您已经了解了 JAX 的 80%。这对我来说真的是一种解脱。

现在让我们一眼看穿 JAX，但我们在这里是为了它的主要魔法：**自动微分**。在接下来的几篇帖子中，我将很快发布，我们将更深入地探讨这些其他主题。

* * *

## 微分的需求：为什么有这么多的炒作？

### 一点数学（别担心，会很有趣）

在我们讨论 JAX 如何自动化微分之前，让我们先提醒自己为什么我们关心导数。

在数学中，**导数**衡量函数输入变化时函数的变化情况。这就像找出你的体重对披萨消费的敏感度（提示：非常敏感）。导数在机器学习中很有用，因为它们允许我们调整模型中的参数，如权重和偏差，以做出更好的预测。没有导数，我们在训练像神经网络这样的模型时将处于盲目状态。

![图片由 Lochie Blanch 在 Unsplash 上提供](img/56e25fbe80af7ddee695730c3715bb33.png)

图片由 [Lochie Blanch](https://unsplash.com/@litchland_photography?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上提供

在实际应用中：

+   在机器学习中，导数使我们能够使用**梯度下降**，这是优化算法的精髓。这是你的 AI 试图最小化错误并做出更好预测背后的数学。

+   在物理模拟中，导数让我们了解系统随时间如何演变——想想轨迹、动量和力。物理学中的所有主要方程都受偏微分方程（PDEs）和常微分方程（ODEs）的支配。

* * *

## 传统的微分方法

现在，有几种计算导数的方法：

1.  **符号微分**：这是你会用铅笔和纸（或者 SymPy 能为你做的）来做的事情。它使用微积分中的规则来计算导数。问题是符号微分可能会很快变得繁琐和混乱，尤其是对于复杂的函数。这就像试图遵循一个有 17 个不同步骤的食谱，突然意识到你在中途迷失了方向。最终的结果？通常比必要的复杂得多。

1.  **有限差分（数值微分）**：这种方法通过轻微扰动函数的输入并观察输出如何变化来近似导数。虽然这可能有效，但它很慢，容易出错，尤其是在浮点精度方面。想象一下试图通过随机对方向盘进行微小的调整来驾驶汽车。是的，你会到达某个地方，但过程会很艰难，你可能会过度纠正很多。

1.  **自动微分 (AD)**: 进入 AD – 这正是 JAX 发挥其优势的地方。与符号微分或数值微分不同，AD 通过使用巧妙的算法计算**精确**的**导数**，并将其直接应用于你的代码。这为你提供了**两者之最佳**：速度和精度。就像拥有一种超能力，你可以瞬间知道应该改变多少来得到你想要的结果。恰到好处的调整，不多也不少。

* * *

## JAX 的自动微分有何特别之处？

### 查看 AD 的内部结构

JAX 的自动微分并不神奇（尽管感觉像），它是通过利用微积分中的**链式法则**和将你的函数分解成基本操作（如加法、乘法等）来工作的。然后记录这些操作，并逐步计算梯度。

JAX 有两种自动微分的模式：

1.  **前向模式 AD**: 当你有**比输出更多的输入**时最佳。

1.  **反向模式 AD**: 当你有**比输入更多的输出**（如神经网络中）时最佳。在机器学习中这也被称为**反向传播**。

当你调用需要微分的 JAX 函数时，JAX 在幕后构建一个计算图，其中每个节点代表一个操作。然后它应用链式法则来计算每个变量的导数，**而你无需担心这一点**。

这个过程就像你早上喝咖啡一样高效。只需下单（编写函数），提供服务（JAX 计算梯度），然后享受（使用梯度来优化你的模型）。

接下来，我们将探讨如何使用 JAX 训练一个简单的机器学习模型的例子。

### 真实世界的例子：训练机器学习模型

假设你正在训练一个神经网络来预测房价（一个经典的机器学习任务）。你的损失函数（你想要最小化的）可能是预测价格和实际价格之间的差异。

困难的部分？这个损失函数依赖于几个参数（你的神经网络的权重），你需要找到这些权重的最优值。

你怎么做到这一点？通过计算损失函数关于权重的梯度，并在训练期间使用这些梯度来调整权重。

困难。但无需害怕，JAX 就在这里。它介入并使你的生活变得更轻松。

下面是这个过程在 JAX 中的样子：

```py
import jax.numpy as jnp
from jax import grad

# Define a simple loss function: mean squared error
def loss_fn(weights, inputs, targets):
    predictions = jnp.dot(inputs, weights)
    return jnp.mean((predictions - targets) ** 2)

# Get the gradient of the loss function with respect to weights
grad_loss_fn = grad(loss_fn)

# Initialize some fake data and weights
inputs = jnp.array([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])
targets = jnp.array([10.0, 20.0, 30.0])
weights = jnp.array([0.1, 0.2])

# Compute the gradient
grads = grad_loss_fn(weights, inputs, targets)
print("Gradients:", grads)
```

```py
Gradients: [-138.46667 -176.26666]
```

在这里，**grad()** 是一个神奇的 JAX 函数，它计算 `loss_fn` 关于权重的梯度。无需手动求导，无需烦恼。

注意这有多简单？你只需像没有计算导数一样编写你的代码，然后加上 **grad()** 就能得到你需要的东西。

* * *

## 为什么 JAX 的自动微分比其他替代方案更好

你可能会想，“但是，嘿，TensorFlow 和 PyTorch 也都有自动微分。我为什么要关心 JAX 呢？”

合理的问题。我的意思是，为什么你应该学习另一个框架。让我们来分析一下。

## 1. 函数转换强化

JAX 将**函数转换**的概念提升到了新的水平。例如：

+   **grad**: 计算梯度，正如我们所见。

+   **vmap**: 自动将你的函数向量化到多个输入。

+   **jit**: 即时编译，以实现超快执行。

令人兴奋的是，你可以堆叠这些转换。想象一下将 **grad()** 和 **jit()** 结合起来，将你的梯度计算编译成在 GPU 上运行更快的优化机器代码。没有其他库能如此无缝地做到这一点。

```py
from jax import jit

# JIT compile the gradient function
jit_grad_loss_fn = jit(grad_loss_fn)

# Compute the gradient with JIT optimization
grads = jit_grad_loss_fn(weights, inputs, targets)
print("JIT Optimized Gradients:", grads)
```

## 2. Pythonic 精美

虽然 TensorFlow 和 PyTorch 也非常强大，但它们通常要求你使用它们特定的语法和操作。使用 JAX，你几乎可以编写纯 Python/NumPy 代码，而 JAX 将在幕后处理所有的微分、优化和编译。

这就像有一个在你提出请求之前就知道你想要什么的个人助理。

## 3. 可组合性：转换一切

在 JAX 中，**一切都是函数转换**。你想要微分、优化或并行化一个函数？只需用正确的转换将其包装起来。需要计算高阶导数（如梯度的导数）？没问题——只需将**grad()**函数包裹在其自身周围。这为你提供了不可思议的灵活性和可组合性。

例如，要计算二阶导数，只需这样做：

```py
second_grad_loss_fn = grad(grad(loss_fn))

second_grads = second_grad_loss_fn(weights, inputs, targets)

print("Second Order Gradients:", second_grads)
```

## 4. 生态系统集成

JAX 可以无缝地集成到一个不断增长的工具生态系统中：

+   **Flax**：一个建立在 JAX 之上的神经网络库。

+   **Haiku**：另一个提供简单、模块化构建模型方式的神经网络库。

+   **Optax**：一个用于优化算法（如 Adam、SGD 等）的库。

这些库使得构建深度学习模型、优化它们并利用 JAX 的速度和灵活性变得更加容易。

* * *

## 使用`vmap`进行向量化：免费扩展规模

让我们谈谈 JAX AD 工具集中的另一个超级功能：**向量化**。

假设你有一个作用于单个数据点的函数，但你想将其应用于一批数据。在标准的 Python/NumPy 中，你可能需要写一个***for***循环，如下所示：

```py
def f(x):
    return x ** 2 + 1

# Apply f to a batch of data
data = jnp.array([1.0, 2.0, 3.0, 4.0])
results = jnp.array([f(x) for x in data])

print(results)
```

输出：

```py
[ 2\.  5\. 10\. 17.]
```

这工作得很好，但速度慢，没有利用现代硬件（如 GPU 或 TPU）。这时就出现了**vmap**：

```py
from jax import vmap

# Use vmap to vectorize the function
vectorized_f = vmap(f)
results = vectorized_f(data)

print(results)
```

输出：

```py
[ 2\.  5\. 10\. 17.]
```

嘣！**并行化**！现在，这个函数将运行得更快，尤其是在处理大型数据集和 GPU 上时。

事实上，**vmap**功能如此强大，以至于它可以完全取代编写批处理自定义循环的需求。这就像给你的代码戴上了一个喷气背包，然后看着它翱翔。在随后的文章中，我会更多地讨论**vmap**。

* * *

## 实际应用示例：使用 JAX 进行物理模拟

让我们暂时转换一下思路，想象你正在做一个物理模拟——比如说，模拟一个弹跳球。你想要跟踪球随时间的位置和速度。

在这种情况下，球的位置取决于其速度，而其速度取决于重力。如果你想模拟球轨迹，你需要计算导数：球的位置是如何随时间变化的？

这是在 JAX 中可能的做法：

```py
import jax
from jax import numpy as jnp
from jax import grad

# Define the ball's dynamics
def trajectory_fn(position, velocity, time, gravity=9.81):
    return position + velocity * time - 0.5 * gravity * time**2

# Define a loss function: distance from the ground at time t
def loss_fn(position, velocity, time):
    return jnp.abs(trajectory_fn(position, velocity, time))

# Get the gradient with respect to velocity
grad_loss_fn = grad(loss_fn, argnums=1)

initial_position = 0.0  
intial_velocity = 10.0  
time = 2.0  
grads = grad_loss_fn(initial_position, intial_velocity, time)

print("Gradient with respect to velocity:", grads)
```

我们得到以下结果：

```py
Gradient with respect to velocity: 2.0
```

在这里，我们使用 JAX 计算球轨迹相对于其速度的梯度。这可以用于微调模拟中的参数，甚至构建物理信息机器学习模型。

* * *

## 使用 JAX 处理复杂模型

现在，让我们想象你正在处理一个更复杂的模型——比如训练一个用于计算机视觉的大型神经网络。这个网络有数百万个参数，手动计算梯度将是一项巨大的任务。

然而，JAX 让这一切变得 **简单**。就像玩小孩的游戏一样。

对于大型模型，你可能会用 **jit( )** 包装你的训练循环，以确保它在具有优化性能的 GPU 上运行。你还会使用 **grad( )** 在反向传播期间自动计算梯度。工作流程可能看起来像这样：

```py
import jax
from jax import grad, jit
import jax.numpy as jnp

# Define your model. Here we are defining a neural network
def model_fn(weights, inputs):
    return jnp.dot(inputs, weights)

# Define the loss function
def loss_fn(weights, inputs, targets):
    predictions = model_fn(weights, inputs)
    return jnp.mean((predictions - targets) ** 2)

# Get the gradient of the loss function
grad_loss_fn = grad(loss_fn)

# JIT compile the gradient function for performance
jit_grad_loss_fn = jit(grad_loss_fn)

# Example usage with large inputs
inputs = jnp.ones((1000, 100))  # 1000 examples, 100 features
targets = jnp.ones((1000,))
weights = jnp.ones((100,))

# Compute gradients
grads = jit_grad_loss_fn(weights, inputs, targets)
print("Gradients for large model:", grads)
```

这给出了以下结果：

```py
Gradients for large model: [197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898 197.99898
 197.99898 197.99898]
```

这种方法允许你轻松地 **扩展** 你的模型，而无需担心底层数学。

* * *

## 总结：为什么你应该关注 JAX 中的 AD

到现在为止，我希望你已经相信 JAX 的自动微分不仅仅是一个令人愉快的功能——它是一个真正的超级力量。无论你是训练机器学习模型、进行科学计算还是模拟复杂的物理系统，AD 都可以使你的生活更简单、更快、更少出错。

+   JAX 是 **灵活的**：它几乎可以与任何你可以扔给它的函数一起工作。

+   JAX 是 **快速的**：有了像 **jit( )** 和 `vmap()` 这样的工具，你可以在不费吹灰之力的情况下在 GPU/TPU 上运行你的代码。

+   JAX 是 **简单的**：你不需要学习新的语法——如果你知道 Python，你已经完成了 90% 的工作。

手动计算导数或与繁琐的库作斗争的日子已经过去了。JAX 会支持你。

所以，继续前进——构建那个机器学习模型，模拟那个物理系统，或者优化那个损失函数。有了 JAX 的自动微分，你只需一个函数调用就能实现魔法。

* * *

+   如果你喜欢阅读这篇文章，请考虑给它点赞。你可以在一篇文章上点赞 **50** 次。

+   此外，考虑订阅我的个人资料。我会在那里分享更多这样的文章。
