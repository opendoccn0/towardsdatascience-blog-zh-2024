# 理解爱因斯坦符号和 einsum 乘法

> 原文：[`towardsdatascience.com/understanding-einsteins-notation-and-einsum-multiplication-a690bd4da0b2`](https://towardsdatascience.com/understanding-einsteins-notation-and-einsum-multiplication-a690bd4da0b2)

### 简介

机器学习高度依赖于线性代数运算，特别是，深入理解矩阵（或更精确地说，张量）之间的乘法操作至关重要。

我经常注意到，那些学习机器学习框架如 PyTorch 或 Tensorflow 的人在遇到张量大小不匹配的错误时会有很多问题。在这篇简短的文章中，我想对此进行一些澄清，并介绍 einsum 的使用。[einsum](https://numpy.org/doc/stable/reference/generated/numpy.einsum.html)。

### 从标量到张量

在机器学习中，我们根据数据的维度（dim）对数据进行区分。通常使用：

+   标量维度 = 0

+   向量维度 = 1

+   矩阵维度 = 2

+   张量维度 = 3（或更多）

![作者图片](img/4ec9ea8ee1fdc3af5b11f494026968a5.png)

作者图片

在 PyTorch 中，我们可以非常容易地创建这些数据类型。

```py
import torch

# Create a scalar tensor
scalar = torch.tensor(5.0)

# Print the scalar
print("Scalar:", scalar.item())
```

```py
# Create a vector tensor
vector = torch.tensor([1.0, 2.0, 3.0, 4.0])

# Print the vector
print("Vector:", vector)
```

```py
# Create a matrix tensor
matrix = torch.tensor([[1.0, 2.0], [3.0, 4.0]])

# Print the matrix
print("Matrix:n", matrix)
```

```py
# Create a 3D tensor
tensor_3d = torch.tensor([[[1.0, 2.0], [3.0, 4.0]], [[5.0, 6.0], [7.0, 8.0]]])

# Print the 3D tensor
print("3D Tensor:n", tensor_3d)
```

```py
# Create a 4D tensor
tensor_4d = torch.tensor([[[[1.0, 2.0], [3.0, 4.0]], [[5.0, 6.0], [7.0, 8.0]]]])

# Print the 4D tensor
print("4D Tensor:n", tensor_4d)
```

⚠ 注意，当我们讨论向量时，数学书籍强调行向量与列向量之间的区别很大。一个要么是行向量要么是列向量的向量只有一个维度 d。例如，维度 d = 4 的行或列向量将以以下方式表示。

![作者图片](img/89cd8fc4042ba07d9cb78ce429da2a44.png)

作者图片

然而，在编码框架中，向量以二维表示。行向量将有维度 (1,d)，列向量维度为 (d,1)，这与只有一个维度 d 完全不同。

这通常会导致广播时的错误。广播是由 Numpy 和 PyTorch 等库自动执行的操作，旨在尝试匹配两个张量的大小并执行代数运算。

例如，如果你在 PyTorch 中尝试对维度为 (4,1) 的数组与维度为 (1,4) 的数组进行求和，你会发现结果反直觉地具有维度 (4,4)。

![作者图片](img/324b0832a1e72404cc05d265a185f662.png)

作者图片

```py
x = torch.randn((4,1))
x
```

```py
y = torch.ones((4,))
y
```

```py
print((x+y).shape)
print((x+y))
```

关于广播的更多信息，我建议您阅读下一篇文章。

> [**PyTorch 中的广播**](https://medium.com/@krinaljoshi/broadcasting-in-pytorch-fc438ee04cc5)

### 切片张量

让我们考虑三维的张量。这样的张量可以用以下符号表示：X ~ (a,b,c)

因此，类型为 X ~ (2,3,2) 的张量表示我们有两个 3×2 大小的矩阵。

实际上，第一个数字表示批次的数量，第二个数字表示行的数量，第三个数字表示列的数量。

![作者图片](img/324e4fd13393d4e14f9c6b087985f8c6.png)

作者图片

我们现在可以使用下标来选择张量的一部分。例如，为了识别一个单个标量，我们可以使用 _X*122*，这表示第 1 个矩阵，第 2 行和第 2 列。

![图片由作者提供](img/4502770998a02f1d90dad11474583710.png)

图片由作者提供

让我们再举一个例子。对于一个大小为 X ~ (a,b,c) = (2,3,2)的张量，我们可以使用单个下标来表示一个切片（b,c），这意味着整个矩阵。

![图片由作者提供](img/92f19d5810c72d7f5b2c3f44e69840c6.png)

图片由作者提供

我们可以使用更复杂的符号来表示切片的一部分。

![图片由作者提供](img/9a2dd4eb4b7e2554061bcdfc94a65af6.png)

图片由作者提供

### 高阶操作

我假设你了解如何进行简单的矩阵乘法。以下动画清楚地总结了这一操作。

![来源：https://en.wikipedia.org/wiki/Matrix_%28mathematics%29#/media/File:MatrixMultiplication.png](img/3c85b85cac3f6dbd6e9e843c4b6572c8.png)

来源：[`en.wikipedia.org/wiki/Matrix_%28mathematics%29#/media/File:MatrixMultiplication.png`](https://en.wikipedia.org/wiki/Matrix_%28mathematics%29#/media/File:MatrixMultiplication.png)

简单的矩阵乘法可以推广到多个批次（当我们处理张量时）。例如，PyTorch 等大多数框架支持[批矩阵乘法](https://pytorch.org/docs/stable/generated/torch.bmm.html)（BMM）。

如果我们有两个矩阵 X ~ (n,a,b)和 Y~ (n,b,c)

然后我们计算 BMM 为[BMM(X,Y)]_i = X_i*Y_i ~ (n,a,c)

从视觉上看，这意味着乘以每个批次的对应矩阵。

![图片由作者提供](img/0438b42cee631a192b38ee3a226bb997.png)

图片由作者提供

### 爱因斯坦符号和 einsum

Einsum 是用于在机器学习框架中指定张量之间操作的基于字符串的表示法。

让我们以 BMM 公式为例，并将其改写为求和的形式。

![图片由作者提供](img/c8db1c1c113f0cd24868a00ee8338eca.png)

图片由作者提供

**工作原理**：

1.  **批维度。**对于每个批次 i，你执行矩阵乘法。

**2. 矩阵乘法。**对于结果张量 M 中的每个元素 M_ijk：

+   A_ijz 指的是 A 的第 i 个批次，第 j 行，第 z 列的元素。

+   B_izk 指的是 B 的第 i 个批次，第 z 行，第 k 列的元素。

**3. 求和。**

+   将所有 z（它跨越 A 和 B 的共享维度）对应的元素 A_ijz 和 B_izk 相乘。

+   将这些乘积相加以得到 M_ijk 的值

爱因斯坦符号试图通过假设任何出现在右侧但不在左侧的索引都是求和的来简化符号。

![图片由作者提供](img/606f2d6091270cf28ce108c75318334b.png)

图片由作者提供

因此，我们可以将下标顺序颠倒，并在 einsum 的字符串表示法中使用它们。

"***ijz,izk->ijk***" 框架将理解你想要如何计算你的乘法和求和。

使用转置轴变得简单，只需在 einsum 定义中切换轴即可：":***ijz,ikz->ijk***"

实际上执行此操作的 PyTorch 代码是

```py
torch.einsum("ijz,izk->ijk",x,y)
```

这应该会返回与简单点积相同的结果

```py
x@y
```

使用这种符号的优势在于，我们不需要记住 API 框架是如何工作的，或者广播如何影响我们的乘法，因为通过在 einsum 中指定输入和输出形状，框架将足够智能地理解我们想要做什么。

关于 einsum 的更多学习资源：

> [**Tim Rocktäschel**](https://rockt.github.io/2018/04/30/einsum)
> 
> [**理解 NumPy 的 einsum**](https://stackoverflow.com/questions/26089893/understanding-numpys-einsum)

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FpkVwUVEHmfI%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DpkVwUVEHmfI&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FpkVwUVEHmfI%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FpkVwUVEHmfI%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DpkVwUVEHmfI&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FpkVwUVEHmfI%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## 最后的想法

在这篇文章中，我们看到了如何使用标量、向量、矩阵和张量。特别是，我们关注了适合大规模并行实现的张量，例如使用 GPU 或更专业的硬件（例如 TPUs、IPUs）。

非常常见的是，那些初涉机器学习领域的人会立即遇到一个初步的障碍，即理解符号可能一开始看起来非常复杂，尤其是在神经网络的研究中。我希望这篇文章能带来一些清晰，并使你更好地理解 einsum 的使用和潜力，它通常在深度学习模型架构的实现代码库中使用，如现代 LLMs。

如果你喜欢这篇文章，请关注我的[Medium](https://medium.com/@marcellopoliti)！😁

💼 [领英](https://www.linkedin.com/in/marcello-politi/) ️| 🐦 [X (Twitter)](https://twitter.com/_March08_) | [💻](https://emojiterra.com/laptop-computer/) [网站](https://marcello-politi.super.site/)
