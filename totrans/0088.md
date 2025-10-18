# Pytorch 中张量的高级选择

> 原文：[`towardsdatascience.com/advanced-selection-from-tensors-in-pytorch-f012e52eef80`](https://towardsdatascience.com/advanced-selection-from-tensors-in-pytorch-f012e52eef80)

在某些情况下，你可能需要使用 Pytorch 进行一些高级索引/选择，例如回答以下问题：“我如何根据 Tensor B 中指定的索引从 Tensor A 中选择元素？”

在这篇帖子中，我们将介绍此类任务中最常见的三种方法，即[torch.index_select](https://pytorch.org/docs/stable/generated/torch.index_select.html)，[torch.gather](https://pytorch.org/docs/stable/generated/torch.gather.html)和[torch.take](https://pytorch.org/docs/stable/generated/torch.take.html)。我们将详细解释它们，并相互对比。

![由 Jerin J 在 Unsplash 上的照片](img/7e6dd00ea967cbcae74e6180dc2c069e.png)

由[Jerin J](https://unsplash.com/de/@rejiie?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/de/fotos/zeitrafferfoto-von-lichtern-X5FDG7k5M94?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

诚然，这篇帖子的一个动机是我忘记了如何以及何时使用哪个函数，最终只能通过谷歌搜索，浏览[Stack Overflow](https://stackoverflow.com/)以及在我看来相对简短且不太有帮助的官方文档。因此，正如之前提到的，我们在这里对这些函数进行了深入研究：我们解释了何时使用哪个函数，给出了 2D 和 3D 的示例，并图形化地展示了结果选择。

我希望这篇帖子能对这些函数的清晰解释，并消除进一步探索的需要——感谢阅读！

现在，不再拖延，让我们逐一深入了解这些函数。对于所有这些函数，我们首先从一个 2D 示例开始，可视化结果选择，然后转向 3D 中稍微复杂一些的示例。此外，我们将用简单的 Python 重新实现执行的操作，这样你就可以将伪代码作为了解这些函数功能的另一个信息来源。最后，我们将以表格形式总结这些函数及其差异。

## torch.index_select

[torch.index_select](https://pytorch.org/docs/stable/generated/torch.index_select.html)在某一维度上选择元素，同时保持其他维度不变。也就是说：保留所有其他维度的所有元素，但根据索引张量在目标维度中选择元素。让我们用一个 2D 示例来演示这一点，其中我们在维度 1 上选择：

```py
num_picks = 2

values = torch.rand((len_dim_0, len_dim_1))
indices = torch.randint(0, len_dim_1, size=(num_picks,))
# [len_dim_0, num_picks]
picked = torch.index_select(values, 1, indices)
```

结果张量的形状为 `[len_dim_0, num_picks]`：对于沿着维度 0 的每个元素，我们从维度 1 中选择了相同的元素。让我们可视化这个：

![图片由作者提供](img/c09f9ba1fe72d23c6ea2882508b4326a.png)

图片由作者提供

现在我们转向三维空间。为此，我们更接近机器学习/数据科学的世界，并想象一个形状为 `[batch_size, num_elements, num_features]` 的张量：因此我们有 `num_elements` 个元素，每个元素有 `num_feature` 个特征，并且一切都是批处理的。使用 `torch.index_select`，我们可以为每个批处理/特征组合选择**相同的**元素：

```py
import torch

batch_size = 16
num_elements = 64
num_features = 1024
num_picks = 2

values = torch.rand((batch_size, num_elements, num_features))
indices = torch.randint(0, num_elements, size=(num_picks,))
# [batch_size, num_picks, num_features]
picked = torch.index_select(values, 1, indices)
```

有些人可能希望以代码的形式理解 `index_select` 的功能——因此，以下是使用简单的循环重新实现此函数的方法：

```py
picked_manual = torch.zeros_like(picked)
for i in range(batch_size):
    for j in range(num_picks):
        for k in range(num_features):
            picked_manual[i, j, k] = values[i, indices[j], k]

assert torch.all(torch.eq(picked, picked_manual))
```

## torch.gather

接下来，我们转向 [torch.gather](https://pytorch.org/docs/stable/generated/torch.gather.html)。`gather` 的行为与 `index_select` 类似，但现在所需维度中的元素选择依赖于其他维度——即，以我们的 ML 示例来说：对于每个批处理索引，对于每个特征，我们可以从“元素”维度选择不同的元素——我们根据另一个张量的索引从张量中选择元素。

在进行 ML 项目工作时，我经常遇到这种用例，一个具体的例子是根据某些条件从树中选择节点，每个节点由一些特征指定：然后我们生成一个索引选择矩阵，将元素放置在批处理维度中，并在特征维度上重复这些值。即：对于每个批处理索引，我们可以根据某些条件选择**不同的**元素——在我们的例子中，这个条件仅依赖于批处理索引——尽管它也可能依赖于特征索引。

但首先，让我们再次从 2D 示例开始：

```py
num_picks = 2

values = torch.rand((len_dim_0, len_dim_1))
indices = torch.randint(0, len_dim_1, size=(len_dim_0, num_picks))
# [len_dim_0, num_picks]
picked = torch.gather(values, 1, indices)
```

当可视化时，我们观察到，选择现在不再由直线特征，而是对于维度 0 上的每个索引，在维度 1 中选择不同的元素：

![作者图片](img/524d74207036d530753a479a78173938.png)

作者图片

基于此，让我们转向三维空间，并展示如何使用 Python 代码重新实现这个选择：

```py
import torch

batch_size = 16
num_elements = 64
num_features = 1024
num_picks = 5
values = torch.rand((batch_size, num_elements, num_features))
indices = torch.randint(0, num_elements, size=(batch_size, num_picks, num_features))
picked = torch.gather(values, 1, indices)

picked_manual = torch.zeros_like(picked)
for i in range(batch_size):
    for j in range(num_picks):
        for k in range(num_features):
            picked_manual[i, j, k] = values[i, indices[i, j, k], k]

assert torch.all(torch.eq(picked, picked_manual))
```

### torch.take

[torch.take](https://pytorch.org/docs/stable/generated/torch.take.html) 可能是这三个引入的函数中最容易理解的：它本质上将输入张量视为展平的，然后从该列表中选择元素。例如：当对一个形状为 [4, 5] 的输入张量应用 take，并选择索引 6 和 19 时，我们将获得展平张量的第 6 个和第 19 个元素——即，第 2 行的第 2 个元素和最后一个元素。

2D 示例：

```py
num_picks = 2

values = torch.rand((len_dim_0, len_dim_1))
indices = torch.randint(0, len_dim_0 * len_dim_1, size=(num_picks,))
# [num_picks]
picked = torch.take(values, indices)
```

如我们所见，我们现在只得到两个元素：

![作者图片](img/95da74b570ece59d2af17b72e6b68d00.png)

作者图片

下面的示例展示了三维选择及其后续的重新实现。请注意，索引张量现在可以具有任意形状，并且结果选择以这种形状给出：

```py
import torch

batch_size = 16
num_elements = 64
num_features = 1024
num_picks = (2, 5, 3)

values = torch.rand((batch_size, num_elements, num_features))
indices = torch.randint(0, batch_size * num_elements * num_features, size=num_picks)
# [2, 5, 3]
picked = torch.take(values, indices)

picked_manual = torch.zeros(num_picks)
for i in range(num_picks[0]):
    for j in range(num_picks[1]):
        for k in range(num_picks[2]):
            picked_manual[i, j, k] = values.flatten()[indices[i, j, k]]

assert torch.all(torch.eq(picked, picked_manual))
```

## 结论

在本文中，我们探讨了 Pytorch 中的三种常见选择方法：`torch.index_select`、`torch.gather` 和 `torch.take`。使用这些方法，我们可以根据某些条件从 Tensor 中选择或索引元素。对于所有这些方法，我们从一个简单的二维示例开始，并图形化地展示了选择结果。然后，我们转向一个相对复杂且更贴近现实的三维场景，在这个场景中，我们从形状为 `[batch_size, num_elements, num_features]` 的 Tensor 中进行选择——这在任何机器学习项目中都是一个常见的用例。

为了总结本文，我想通过一个表格来总结这些函数之间的区别——包含简短描述和示例形状。示例形状是根据之前提到的三维机器学习示例定制的，并将列出索引 Tensor 所需的形状，以及结果输出形状：

![](img/85545676adf446d28d111656ab038cde.png)

感谢阅读！
