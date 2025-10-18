# TARNet 和 Dragonnet：S-与 T-学习者之间的因果推断

> 原文：[`towardsdatascience.com/tarnet-and-dragonnet-causal-inference-between-s-and-t-learners-0444b8cc65bd`](https://towardsdatascience.com/tarnet-and-dragonnet-causal-inference-between-s-and-t-learners-0444b8cc65bd)

![图片由 Geranimo 在 Unsplash 提供](img/00548173da0ecf3c225deda8a107b361.png)

图片由 [Geranimo](https://unsplash.com/@geraninmo?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

现在构建机器学习模型相对容易，但通常，做出好的预测还不够。更重要的是，我们想要对 **干预** 做出 **因果** 陈述。知道一个客户会离开我们的公司是很准确的，但知道如何处理它——例如发送优惠券——会更好。这要复杂一些，我在另一篇文章中解释了基础知识。

> [**因果推断的简单方法**](https://towardsdatascience.com/easy-methods-for-causal-inference-bb5d3da4f8ca)

我建议你在继续之前阅读这篇文章。我向你展示了如何在你的一些特征形成一个 **充分调整集** 时，轻松地得出因果陈述，我将在本文的其余部分也假设这一点。

估计使用所谓的 **元学习器**。其中，有 S-和 T-学习者，每个都有自己的缺点。在这篇文章中，我将向你展示另一种方法，这可以被视为这两种元学习器之间的权衡，可以给你更好的结果。

## **回顾：元学习器**

假设你有一个数据集 (*X*, *t*, *y*)，其中 *X* 表示一些特征，*t* 是一个独特的二元处理，而 *y* 是结果。让我们简要回顾一下 S-和 T-学习者的工作原理以及它们何时表现不佳。

### S-学习者

如果你使用 S-学习者，你固定一个模型 *M* 并在数据集上训练它，使得 *M*(*X*, *t*) ≈ y。然后，你计算

> 处理效应 = M(X, 1) – M(X, 0)

就这样。

![图片由作者提供。](img/378ea697a9a1478f9baf5e8046104097.png)

图片由作者提供。

这种方法的缺点是模型可能会选择完全忽略特征 *t*。这通常发生在你已经有数百个特征在 X 中，而 *t* 在这些噪声中淹没的情况下。如果发生这种情况，处理效应都将为零，尽管处理 *t* 和结果 *y* 之间可能存在因果关系。

### T-学习者

在这里，你固定 **两个** 模型 _M_₀ 和 *M₁*，并训练 M₀ 使得 M₀*(X₀*) ≈ _y₀_ 和 M₁*(X₁*) ≈ y₁。在这里，__ (X₀*, y₀) 和 (X₁*, y₁) 是数据集 (*X*, *t*, y) 的子集，其中 t = 0 和 t = 1 分别。然后，你计算

> 处理效应 = M₁(X) – M₀(X)。

![图片由作者提供。](img/5442efca3a6546cd9896688073e9e325.png)

图片由作者提供。

在这里，如果两个数据集中有一个太小，就会出现问题。例如，如果没有很多治疗，那么(_X_₁, _y_₁)将会非常小，模型 _M_₁可能无法很好地泛化。

## TARNet

TARNet（Treatment-Agnostic Representation Network 的缩写）是由 Shalit 等人在他们的论文[Estimating individual treatment effect: generalization bounds and algorithms](https://arxiv.org/abs/1606.03976)中提出的一个简单的神经网络架构。你可以简要地描述它为一个 S-学习者**被迫使用治疗特征*t**，因为它已经嵌入到架构中。以下是它是如何工作的：

![注意：在这篇文章中，我通过删除他们的度量 IPM 稍微简化了他们的模型。但仍然效果很好。图片由作者提供。](img/417b579874f69283da7004304a547a72.png)

**注意：** 在这篇文章中，我通过删除他们的度量 IPM 稍微简化了他们的模型。但仍然效果很好。图片由作者提供。

你可以看到，首先有一些前馈层来预处理输入。然后，**明确使用** `t` 来决定在右侧选择哪个子网络。请注意，我们将在训练期间仅使用此操作。如果我们有一个训练好的模型，我们可以使用该模型同时输出两个版本——对于`t` = 1 和`t` = 0 的预测——然后从中减去。

### TensorFlow 中的实现

我们现在将学习如何实现它。如果你了解 TensorFlow，你会看到它很简单，不需要很多代码。我将定义一个元模型，它执行以下操作：

1.  接收一个输入，并用`common_model`处理它。

1.  将结果通过`control_model`和`treatment_model`进行处理。

1.  如果`t` = 0，则输出`control_model`的结果；如果`t` = 1，则输出`treatment_model`的结果。

```py
import tensorflow as tf

class TARNet(tf.keras.Model):
    def __init__(self, common_model, control_model, treatment_model):
        super().__init__()
        self.common_model = common_model
        self.control_model = control_model
        self.treatment_model = treatment_model

    def call(self, inputs):
        x, t = inputs

        # Step 1
        split_point = common_model(x)

        # Step 2
        control = self.control_model(split_point)
        treatment = self.treatment_model(split_point)

        # Step 3
        concat = tf.concat([control, treatment], axis=1)
        indices = tf.concat([tf.reshape(tf.range(len(t)), (-1, 1)), t], axis=1)
        selected_output = tf.gather_nd(concat, indices)
        return selected_output
```

你可以传入任何你喜欢的基模型。例如，如果你有你的特征`X`、一个专门的待遇向量`t`以及标签`y`，你可以这样实例化和拟合它：

```py
common_model = tf.keras.Sequential(
    [
        tf.keras.layers.Dense(10, activation="relu"),
        tf.keras.layers.Dense(10, activation="relu"),
    ],
)

treatment_model = tf.keras.Sequential(
    [
        tf.keras.layers.Dense(10, activation="relu"),
        tf.keras.layers.Dense(1),
    ],
)

control_model = tf.keras.Sequential(
    [
        tf.keras.layers.Dense(10, activation="relu"),
        tf.keras.layers.Dense(1),
    ],
)

tar = TARNet(common_model, treatment_model, control_model)
tar.compile(loss="mse")

tar.fit(x=(X, t), y=y, epochs=3)
```

* * *

现在，有什么比两个头的神经网络更好？对，三个头的神经网络！

![由作者使用 Leonardo AI 创建。](img/cf9e5d1a32910adb2b9b9cea5b22d8ed.png)

由作者使用 Leonardo AI 创建。

## Dragonnet

Dragonnet 是 Shi 等人于 2019 年在论文[Adapting Neural Networks for the Estimation of Treatment Effects](https://arxiv.org/abs/1906.02120)中开发的 TARNet 的一个精巧的小扩展。它基于以下直觉：

> 你不需要 X 本身，只需要与预测是否给予治疗相关的 X 的信息。

我知道这非常抽象，但由于我们没有涵盖关于因果关系的理论来使这个陈述精确，所以我不会随意在你面前放随机公式。如果你感兴趣，可以在论文中找到它们。

作者们这样描述他们的方法：

![来自他们的论文。](img/d48c78df407f91096754ff1e8a4337a8.png)

来自他们的论文。

在这里，*g*(*x*) = P(*t* = 1 | *Z* = z)，即给予治疗的可能性，也称为**倾向得分**。*Q*是对于*t* = 1 和*t* = 0 的预测，就像在 TARNet 中一样。

如果你想了解如何实现 Dragonnet，可以在作者版本**[这里](https://github.com/claudiashi57/dragonnet/blob/2e51b2478854df389893bac85430bca5b70f5a26/src/experiment/models.py)**找到。

* * *

通过添加一个计算接受治疗概率的第三个头，以使其网络**正则化**，使其比以前更稳健地估计提升。网络被迫提炼出原始数据*X*的良好表示*Z*，以便中间的头可以做出关于倾向得分的良好预测。

他们通过使用合成数据进行实验来量化，并总结如下：

![来自他们的论文。](img/863b615c0c167f610865544ea7c17851.png)

来自他们的论文。

## 结论

我们已经看到，S-和 T-学习者可以被视为计算因果影响的两个极端。两者都有其缺点，有时在中间找到一个平衡点可能是有益的。

TARNet 和 Dragonnet 填补了这一空白——它们的功能类似于 S-Learner，但有一个机制迫使它们显式地使用处理变量。这可能会带来性能的提升，但正如经常发生的那样：没有免费的午餐，在因果推断中也是如此。可能会有一些情况下 S-或 T-学习者表现最佳，但了解提升建模的替代方法仍然很重要。

* * *

我希望你在今天学到了一些新的、有趣且有价值的东西。感谢阅读！

> *如果你有任何问题，请在[LinkedIn](https://www.linkedin.com/in/dr-robert-k%C3%BCbler-983859150/)!*上联系我！

如果你想深入了解算法的世界，可以尝试我的新出版物《All About Algorithms》！我仍在寻找作家！

> [**All About Algorithms**](https://allaboutalgorithms.com)
