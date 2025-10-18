# 使用符号回归在您的数据中找到隐藏的规律

> 原文：[`towardsdatascience.com/find-hidden-laws-within-your-data-with-symbolic-regression-ebe55c1a4922`](https://towardsdatascience.com/find-hidden-laws-within-your-data-with-symbolic-regression-ebe55c1a4922)

![由 NASA 在 Unsplash 提供的照片](img/0a7ae11becdb382330eed37c081e14ff.png)

由[NASA](https://unsplash.com/@nasa?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供的照片

作为机器学习从业者，我们通常有一个数据集（*X*，*y*），我们想要找到一个函数*M*——也称为模型——使得*M*(*X*) ≈ *y*。通常，我们并不关心*M*的**函数形式**。**就我们而言，****我们的模型可以是神经网络、基于树的算法，或者完全不同的事物——只要测试集上的性能好，我们就满意。

然而，如果我们使用这些复杂的模型，我们可能会错过有趣的模式，甚至可能错过我们数据中的**基本物理定律或经济规律**。为了做得更好，我将向您展示如何使用**符号回归**来构建模型。这些模型具有仅由几个项组成且可以轻松（重新）在任何地方实现的特性。让我们看看我是什么意思。

## 物理实验

让我们假设我们是一位实验物理学家，并想找出当我们从某个高度*h*扔下物体时，物体落地所需的时间。例如，如果您从*h* = 1.5 米的高度扔下一个（足够重以至于不受空气阻力影响的）物体，它将需要大约*t* = 0.55 秒才能落地。试试看！

然而，这仅适用于地球，或其他具有*重力加速度*为*g =* 9.8067 m/s²的天体。例如，月球的重力加速度为 1.625 m/s²，从 1.5 米的高度扔下相同的物体，落地所需的时间会更长，大约为 1.36 秒，这与您从电影中了解到的应该是一致的。

现在，我们的任务是找到一个**通用公式*t*(*h*, *g*)**，它告诉我们物体落地所需的时间。这不过是构建一个模型，该模型接受高度*h*和重力加速度*g*的值，并预测时间*t*。*亲爱的物理学家们，请耐心等待我。* 😃

### 收集数据并训练模型

让我们假设我们正驾驶我们的宇宙飞船在空中飞行，并从不同的高度和不同的行星上扔下一些东西，总是测量它们落地所需的时间。以下是测量的前几行：

![作者提供的图片](img/29c9bf22b43e5029f9e64741c9987142.png)

作者提供的图片。

我们现在可以将其分为训练集和测试集，然后训练一个标准的机器学习模型。

```py
import pandas as pd
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import train_test_split

data = pd.read_csv("https://raw.githubusercontent.com/Garve/towards_data_science/main/Symbolic%20Regression/free_fall.csv")
X = data[["h", "g"]]
y = data["t"]
X_train, X_test, y_train, y_test = train_test_split(X, y, random_state=123)

rf = RandomForestRegressor(random_state=123).fit(X_train, y_train)
print(rf.score(X_test, y_test))

# Output:
# 0.9874788707086176
```

太棒了，所以我们已经构建了一个很好地学习了潜在模式的模型。但是…那个模式是什么？

### 模型解释

很难说，因为模型中实际存在的公式相当复杂。我们可以尝试使用**Shapley 值**来看看它学到了什么。对于这篇文章来说，了解它们并不是真的有必要，但如果你仍然感兴趣，我建议查看我的其他文章：

> [**Shapley Values Clearly Explained**](https://towardsdatascience.com/shapley-values-clearly-explained-a7f7ef22b104)

基本上，它们让你确定**不同的特征如何驱动模型输出**。使用令人惊叹的库`shap`，你可以做以下事情：

```py
# !pip install shap
import shap

te = shap.TreeExplainer(rf, feature_names=["h", "g"])
shapley_values = te(X)
shap.plots.scatter(shap_values=shapley_values)
```

![图片由作者提供。](img/78c2207bfa7e2603d5c6a55370a8a41f.png)

图片由作者提供。

在左侧，你可以看到*h*的更高值导致模型输出更高，即*t*的更高值。在右侧，你可以看到根据模型，*g*的更低值产生更高的*t*值。这两个观察结果都是有意义的：如果我们从更高的地方扔下物体，它到达地面的时间会更长。如果物体受到更强的重力作用，它会更快地到达地面。

通常，我们对这样的结果感到满意，并且可以部署模型。尽管如此，我们可以争论这种方法的几个问题：

+   模型相当复杂，没有**理论上的洞察力**，

+   因此，我们必须**将其作为 scikit-learn 模型部署**，即****我们不能轻易地重新实现它，当我们的部署服务不喜欢 scikit-learn 模型时。

让我们看看我们如何构建另一个模型来修复这两个问题。

## 符号回归

我们可以利用一种称为**符号回归**的技术，该技术试图找到描述数据的**简单代数表达式**。例如，在一个具有特征 _x_₁、_x_₂和 _x_₃以及目标*y*的集合上的模型训练输出可以是*y* = √_x_₁ + sin(_x_₂/(_x_₃+1))或*y* = exp(_x_₁²) – _x_₂。让我们看看它在我们的“自由落体”数据集上的表现如何。

有许多用于符号回归的包，例如[gplearn](https://gplearn.readthedocs.io/en/stable/)和[PySR](https://github.com/MilesCranmer/PySR)。在这里我将使用 gplearn，因为它稍微容易一些使用，但遗憾的是它已经两年没有更新了。PySR 正在积极开发中，但底层使用 Julia，因此你还有一个依赖项。

### 符号回归拟合

首先，让我们通过`pip install gplearn`安装 gplearn。然后，我们可以定义一个`SymbolicRegressor`并指定一组操作——例如加法或取对数——它可以在公式中使用。

```py
from gplearn.genetic import SymbolicRegressor

sr = SymbolicRegressor(
    function_set=(
        "add",
        "sub",
        "mul",
        "div",
        "sqrt",
        "log",
        "abs",
        "neg",
    ),
    random_state=0,
)

sr.fit(X_train, y_train)
```

模型现在试图找到一个公式，

+   是简单的，但是

+   也很好地描述了数据，即，损失很小。

在我的情况下，这是结果：

![图片由作者提供。](img/31875dd5f45e8172c9e21b6b7293b440.png)

图片由作者提供。

这是不太美观的版本，

![图片由作者提供。](img/18b16bf9d34c63dafb3ad09b4fbf4191.png)

图片由作者提供。

由于 _x_₀ = *h* 和 _x_₁ = *g*。除了拥有超过 0.999 的**测试 _r_²**之外，这实际上是一个**正确的物理公式**，它描述了无空气阻力的自由落体运动！你也许还能在文献中找到等效公式 *h* = 0.5·*g*·_t_²。

> 我们重新发现了聪明的物理学家数百年前发现的东西，但我们没有任何物理知识！

不要只听我的。PySR 的作者们[发表了一篇论文](https://arxiv.org/abs/2305.01582)，在其中他们展示了可以重新发现多少更多的物理定律。在第 16 页，你可以看到这个表格：

![来自 https://arxiv.org/pdf/2305.01582.pdf.](img/bbee47161a256042f822e285d1f50148.png)

来自 [`arxiv.org/pdf/2305.01582.pdf`](https://arxiv.org/pdf/2305.01582.pdf).

在这一列中，你可以看到一些符号回归库。在左侧，有物理定律。单元格中的分数是重新发现的正确表达式数量除以总试验次数。以下是公式：

![来自 https://arxiv.org/pdf/2305.01582.pdf.](img/8a31a41f90f247a20febcdb8d7464d71.png)

来自 [`arxiv.org/pdf/2305.01582.pdf`](https://arxiv.org/pdf/2305.01582.pdf).

普朗克定律和里德伯公式对于任何库来说都太难发现了。然而，（只有）PySR 在其它情况下做得很好。gnlearn 没有被包括在比较中。

### 这种魔法是如何工作的？

因此，我们模型的函数形式可以非常疯狂。这与神经网络中发生的情况有根本的不同，在神经网络中，公式本身是固定的，只有参数被调整。或者与基于树的算法，如梯度提升，其结果总是分段常数函数。

简而言之，人们使用**进化算法**作为底层，这些算法在这个文章中太长了，无法涵盖。这些是高度随机和启发式的过程，分析起来非常困难。尽管如此，在实践中它们可以工作得相当好，正如我们上面所看到的。如果你想看一篇关于进化算法的入门文章，可以查看我的另一篇：

> [**Python 中的可扩展进化算法示例**](https://towardsdatascience.com/an-extensible-evolutionary-algorithm-example-in-python-7372c56a557b)

如果你现在不想阅读它，这里是我们当前用例的要点：

1.  从一些简单的随机公式开始，例如 *t = h*，*t = g²，t = g + h，t = √h，…*

1.  使用损失函数，例如均方误差，来检查它们有多好。

1.  选择一些最好的公式并将它们**组合**起来，例如将 *t = h* 和 *t = g²* 组合起来可以得到 *t = h + g²*。或者将 *t = √h* 和 *t = h·g* 组合起来可以得到 *t = √(h·g*)。

1.  你也可以**变异**它们，例如将 *t = √(h·g*) 稍微改变为 *t = √(h + g*)。

1.  现在，你有一组新的公式，可以再次回到步骤 1。或者，如果你已经发现了一个非常好的公式，就可以停止了。

这些步骤如何实现取决于你使用的库。你在设计这些步骤时拥有很大的自由度，这使得编写这些算法变得非常有趣。PySR 的作者们也在他们的论文[《他们的进化算法版本》](https://arxiv.org/abs/2305.01582)中描述了他们的具体版本。

## 结论

在这篇文章中，我们看到了构建具有意义公式的模型是多么容易。在我们的例子中，测试集的性能不仅更好。

> 由于我们的模型只是一个简单的公式，所以使用这个模型在任何地方都是简单的。

例如，你可以去 SQL 中编写这个：

```py
SELECT
  h,
  g,
  SQRT(2 * h / g) AS t_pred
FROM
  your_table
```

and here we go! 你也可以轻松地将这个公式重新实现为你选择的任何编程语言中。

当然，公式不一定总是简短或很好地描述数据。在这种情况下，你总是可以添加更多算法可以选择的操作，比如正弦函数、指数函数，或者你可以甚至创建你自己的小构建块。这有助于再次创建一个清晰的公式。

* * *

我希望你在今天学到了一些新的、有趣的和有价值的东西。感谢阅读！

> *如果你有任何问题，请在[LinkedIn](https://www.linkedin.com/in/dr-robert-k%C3%BCbler-983859150/)!* 上联系我！

如果你想要更深入地探索算法的世界，不妨尝试我的新书《All About Algorithms》！我仍在寻找作者！

> [**All About Algorithms**](https://allaboutalgorithms.com)
