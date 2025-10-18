# 周期函数的神经网络

> 原文：[`towardsdatascience.com/neural-networks-for-periodic-functions-648cfc940437`](https://towardsdatascience.com/neural-networks-for-periodic-functions-648cfc940437)

![Willian Justen de Vasconcellos 在 Unsplash 上的照片](img/be9277322126421c2a0aa5ea9620f568.png)

由[Willian Justen de Vasconcellos](https://unsplash.com/@willianjusten?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

神经网络被认为是任何函数的优秀逼近者——至少在我们不远离我们的数据集时。让我们看看这意味着什么。这里有一些数据：

![作者提供的图片](img/a38385068ddeba8680286cc677f99094.png)

作者提供的图片。

它不仅看起来像正弦波，实际上就是，只是加了一些噪声。现在我们可以训练一个具有 1 个隐藏层和 1000 个神经元的普通前馈神经网络，并使用 ReLU 激活。我们得到以下拟合：

![作者提供的图片](img/40d1c70f7b20e6e3135273bddf20377a.png)

作者提供的图片。

除了边缘部分，看起来相当不错。我们可以根据 Cybenko 的**通用逼近定理**通过在隐藏层添加更多神经元来修复这个问题。但我还想指出其他一些事情：

![作者提供的图片](img/6d0ec4aed05c52b12278a2e661a44ab4.png)

作者提供的图片。

我们现在可以争论，如果我们假设波形模式会继续在观察范围之外，这种外推行为是**不好的**。但如果没有领域知识或更多的数据可以依赖，它就只是这样一个：一个假设。

然而，在本篇文章的剩余部分，我们将**假设**我们可以在数据中捕捉到的任何周期性模式也会继续存在。在进行时间序列**建模**时，这是一个常见的假设，因为我们自然希望将预测延伸到未来。我们假设训练数据中观察到的任何季节性都会继续这样，因为如果没有额外的信息，我们还能说什么？在这篇文章中，我想向大家展示如何使用**基于正弦的激活函数**将这个假设嵌入到模型中。

但在我们深入探讨之前，让我们简要地深入了解一下基于 ReLU 的神经网络在一般情况下是如何外推的，以及为什么我们不应该像现在这样使用它们进行时间序列预测。

## 神经网络的外推

我们已经看到，随着我们离开数据集越远，我们的 ReLU 网络的输出变成了直线。这是一个普遍的模式，正如 Ziyin 等人在他们的论文**[神经网络无法学习周期函数及其修复方法](https://arxiv.org/abs/2006.08195)**中所示。他们证明了：

![来自他们的论文。](img/f954212014a13b7a123bcbf9f71f67a8.png)

来自他们的论文。

为了简化它，你可以将其读作 *f*(*z*·*u*) ≈ *z*·*W*·*u +* *b* 对于大的 *z*。这表明如果你在 ReLU 神经网络中插入绝对大的值——意味着非常远离 0——这个网络的行为就像一个线性函数。

如果输入和输出是一维的，例如在我们的例子中，我们可以设置 *u* = 1 并得到 *f*(*z*) ≈ *W*·*z + b* 对于大的 *z*，其中 *W* 是一个 1×1 矩阵，即一个实数。设置 *u* = -1，我们得到 *f*(-*z*) ≈ *W’*·*z + b* 对于大的 *z* 和一些其他的数 *W’*。这正是我们在边缘看到的。

### 基于 sigmoid 或 tanh 的网络

对于像 sigmoid 或 tanh 这样的有界激活函数，也有类似的情况：

![图片。](img/9dcec325dcc15395fc0cdc5db35e3260.png)![作者图片。](img/79626d6ff28796ef5a031c204183e1bd.png)

作者图片。

作者在

![来自他们的论文。](img/512117f69206194c5f1aace1cc8ddc8e.png)

来自他们的论文。

这意味着当远离 0 时，我们的模型的行为就像一个**常数函数** *f*(*z*·*u*) ≈ *v*，而不是 ReLU 情况下的更一般的线性函数。

虽然这一切都很有趣，但让我们来看看可以模拟周期行为的激活函数。

## 基于正弦的激活函数

从这里开始，有几种方法可以继续。最简单的事情就是使用 sin(*x*) 作为激活函数，看看会发生什么。Ziyin 等人对此进行了更多的思考，并建议使用他们所谓的**蛇函数** Snake(*x*) = *x* + sin²(*x*)，或者甚至 Snake*ₐ*(*x*) = *x* + sin²(*ax*) / *a*，如果你想要参数化它。

### 纯正弦

让我们构建一个只使用单个隐藏层，激活函数为正弦函数的模型。我将使用 TensorFlow 来实现它，但它如此简单，以至于你可以使用任何深度学习框架来跟随。

```py
import tensorflow as tf

model = tf.keras.Sequential([
    tf.keras.layers.Dense(1, activation=tf.math.sin),
    tf.keras.layers.Dense(1)
])

model.compile(
    loss="mse",
    optimizer=tf.keras.optimizers.AdamW() # AdamW is a better version of Adam, see here: https://arxiv.org/abs/1711.05101
) 
```

我们现在可以训练模型：

```py
X = tf.random.uniform((100000, 1), minval=-6, maxval=6)
y = tf.math.sin(X) + 0.1 * np.random.randn(100000, 1)

model.fit(
    X,
    y,
    validation_split=0.1,
    epochs=100,
    callbacks=[
        tf.keras.callbacks.EarlyStopping(patience=2, restore_best_weights=True), # stop whenever the validation mse does not improve in two epochs
        tf.keras.callbacks.ReduceLROnPlateau(patience=0) # lower learning rate if the validation mse does not improve
    ]
)
```

我们得到以下拟合：

![作者图片。](img/d55a72da7d734e837f7df31ae16eae14.png)

作者图片。

这就是我们进行时间序列预测时希望看到的样子！尽管左侧（过去）通常并不重要，但能够免费得到一个合理的外推也是一件好事。

**警告。**不要添加太多的隐藏节点，否则模型可能会捕捉到数据中不存在的季节性——经典的过拟合。看看如果我们使用 100 个隐藏节点会发生什么：

![作者图片。](img/0fc23ea626972bf710e72ef4ccbab39b.png)

作者图片。

除了短期季节性之外，模型还捕捉到了在训练时间下降的更大季节性。然而，我们知道这并不适用于我们的数据。

> 少即是多。

### 蛇函数

作者并没有为**静止**数据（我们目前拥有的数据）发明蛇函数。由于它对模型施加了一个趋势，它不会很好地与我们的数据一起工作。

```py
def snake(x):
    return tf.math.sin(x)**2 + x

model = tf.keras.Sequential([
    tf.keras.layers.Dense(5, activation=snake),
    tf.keras.layers.Dense(1)
])
```

训练这个模型会得到类似这样的结果：

![作者图片。](img/235a60080e58a53fd1b9c40be30e61fb.png)

图片由作者提供。

我们可以看到一个突然上升的趋势。但这实际上是蛇形函数设计的结果，即“+ *x*”项。然而，对于具有趋势的函数或时间序列，蛇形函数可以大放异彩。

作者还提出了一个**通用的*外推定理**：

![来自他们的论文。C¹函数具有连续的一阶导数。](img/118668e52ae28a6252c4a0f2335c7763.png)

根据他们的论文。C¹函数具有连续的一阶导数。

这与傅里叶近似定理类似，但并不相同，因为我们在这里使用的是蛇形函数，而不是纯正弦和余弦波。

## 带有趋势的时间序列

让我们假设我们现在想要预测一个时间序列，并且我们假设它

+   可能有很多季节性，如每小时、每月、每年，甚至是我们难以描述的一些周期，

+   一种趋势。

有很多经典的统计方法可以解决这个问题，例如[SARIMA](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average)或[三重指数平滑](https://en.wikipedia.org/wiki/Exponential_smoothing)，也称为 Holt-Winters。在神经网络方面，你可以使用循环神经网络、卷积或转换器。

然而，我不会深入探讨这些方法的细节，而是专注于我们的主要目标：构建简单的基于正弦的前馈神经网络。与上述许多方法不同，在这种情况下，我们不需要处理递归公式，而是直接建模我们的目标**直接**。让我们首先创建一些我们可以训练的数据。

```py
X = tf.cast(tf.range(50)[:, tf.newaxis], tf.float32)
y = 3*tf.math.sin(X) + 2*tf.math.sin(2*X) - tf.math.sin(3*X) + X + 0.1 * tf.random.normal((50, 1))
```

数据看起来是这样的：

![图片由作者提供。](img/d47e0c267376b4b93003dfbfd24b08ce.png)

图片由作者提供。

### 加法趋势 + 季节性模型

我们可以在 keras 中这样实现它：

```py
class AdditiveTrendAndSeasonalityModel(tf.keras.Model):
    def __init__(self, trend_model, seasonality_model):
        super().__init__()
        self.trend_model = trend_model
        self.seasonality_model = seasonality_model

    def call(self, x):
        return self.trend_model(x) + self.seasonality_model(x)

trend_model = tf.keras.Sequential([
    tf.keras.layers.Dense(5, activation="relu"),
    tf.keras.layers.Dense(1)
])

seasonality_model = tf.keras.Sequential([
    tf.keras.layers.Dense(5, activation=tf.math.sin),
    tf.keras.layers.Dense(1, use_bias=False)
])

model = AdditiveTrendAndSeasonalityModel(trend_model, seasonality_model)
```

现在，我们可以编译和训练模型了。

```py
model.compile(
    loss="mse",
    optimizer=tf.keras.optimizers.AdamW(learning_rate=0.0005)
)

model.fit(
    X,
    y,
    epochs=3000,
    callbacks=[tf.keras.callbacks.EarlyStopping(monitor="loss", patience=5)]
)
```

我们现在可以使用我们的模型进行外推：

![图片由作者提供。](img/c2f9ee7ff857067434edd3552eb697f8.png)

图片由作者提供。

我们模型的外推行为看起来很棒！趋势很线性，就像训练数据一样，但季节性模式可能更准确。模型提出的模式太简单了，尽管模型有机会学习真实的模式，因为我们给了它五个正弦激活节点。只需要三个就足够了。

**我也有过这样的经验，在基于正弦的神经网络中，初始化非常重要。有时，我们像上图所示的那样，能够快速收敛到一个好的模型。但有时，我们会陷入非常糟糕的局部最小值——这有点像碰运气。**

* * *

尽管如此，由于我们的模型由`trend_model`和`seasonality_model`组成，我们可以轻松地将我们的时间序列分解为趋势和季节性部分：

![图片由作者提供。](img/a7965083d4887244610aefb1eaee4b22.png)

图片由作者提供。

很好！如果你想在模型类中实现乘法趋势，只需将`+`替换为`*`。

## 结论

在这篇文章中，我们看到了神经网络的预测能力是由它们的激活函数决定的——这是一个许多人并不了解的事实。

此外，对于时间序列建模，我们看到了如何创建一个由趋势和季节性部分组成的简单神经网络，然后将它们相加，从而得到一个很好的分解。因为我们处理的是时间序列，所以预测能力至关重要。因此，我们必须小心选择激活函数。在我们的网络季节性部分，我们使用了正弦激活函数，因为它们使这个神经网络的部分周期化。

您也可以使用 Ziyin 等人提出的蛇形函数，但这样您将失去将时间序列分解为趋势和季节性成分的能力。但不妨试一试，如果这对您来说并不重要，而预测性能才是关键的话。

* * *

我希望您今天学到了一些新的、有趣且有价值的东西。感谢阅读！

> 如果您有任何问题，请通过[LinkedIn](https://www.linkedin.com/in/dr-robert-k%C3%BCbler-983859150/)联系我！

如果您想更深入地探索算法的世界，不妨尝试我的新书《All About Algorithms》！我仍在寻找作者！

> [**All About Algorithms**](https://allaboutalgorithms.com)
