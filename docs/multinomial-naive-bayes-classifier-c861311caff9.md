# 多项式朴素贝叶斯分类器

> 原文：[`towardsdatascience.com/multinomial-naive-bayes-classifier-c861311caff9`](https://towardsdatascience.com/multinomial-naive-bayes-classifier-c861311caff9)

在这篇新的文章中，我们将尝试理解多项式朴素贝叶斯分类器的工作原理，并提供使用 Python 和 scikit-learn 的示例。

![](img/349fa9983ddaf1bdec27801b10b2e613.png)

我们将要看到：

+   什么是多项式分布：与依赖于假设高斯分布的高斯朴素贝叶斯分类器相反，多项式朴素贝叶斯分类器依赖于多项式分布。

+   创建依赖于贝叶斯定理的分类器的一般方法，同时假设在目标类别给定的情况下，输入特征是相互独立的。

+   多项式分类器是如何通过学习/估计每个类别的多项式概率来“拟合”的——使用平滑技巧来处理空特征。

+   如何计算新样本的概率，使用对数空间技巧来避免下溢。

*所有图片均为作者提供。*

## **理解多项式分布**

如果你已经熟悉多项式分布，你可以继续阅读下一部分。

![两个多项式分布（带有 10 个参数）的表示。这些表示了在文本评论中给定单词出现的概率。](img/701eab3acf23ddc63ef38ccbbfac222d.png)

两个多项式分布（带有 10 个参数）的表示。这些表示了在文本评论中给定单词出现的概率。

理解多项式朴素贝叶斯分类器的第一步是理解什么是**多项式分布**。

简单来说，它代表了可以有限次数出现的结果的实验的概率，并且重复 N 次，例如，掷一个有 6 个面的骰子 10 次，并计算每个面出现的次数。另一个例子是计算词汇表中每个单词在文本中出现的次数。

你也可以将多项式分布视为二项分布的扩展：除了抛掷有 2 种可能结果的硬币（二项分布）之外，你掷一个有 6 种结果的骰子（多项分布）。至于二项分布，所有可能结果的概率之和必须等于 1。因此，我们可以有：

+   对于公平硬币的二项分布：p(正面)+p(反面)=0.5+0.5=1

+   对于掷硬币的二项分布：p(正面)+p(反面)=0.3+0.7=1

+   对于公平骰子的二项分布：p(1)+p(2)+…+p(6)=1/6+1/6+…+1/6=1

+   对于掷骰子的多项式分布：p(1)+p(2)+…+p(6)=1/6+1/4+1/4+1/6+1/12+1/12=1

![多项式分布的示例。你可以将多项式分布视为实验 n 个可能输出的二项分布的扩展。](img/d54e42c2ef5c1bfb0085a9b79b1a5422.png)

多项式分布的例子。你可以将多项式分布视为二项式分布的扩展，适用于实验的 n 个可能输出。

我们可以使用 numpy 随机选择函数来模拟这种分布。例如，从带有偏置的骰子分布中抽取 100 个样本：

```py
loaded_dice_probs = [1/6, 1/4, 1/4, 1/6, 1/12, 1/12]
dice_faces = [1, 2, 3, 4, 5, 6]
n_try = 100
# Sample the distribution
sampled_loaded_dice = np.random.multinomial(n_try, loaded_dice_probs)
sampled_loaded_dice
#--> array([17, 26, 21, 18,  8, 10])
```

关于多项式分布，还有另一个重要的事项是概率质量函数。概率质量函数给出了从离散分布中观察到特定结果的概率。对于抛掷带有偏置的硬币 100 次，得到 64 次正面和 36 次反面的概率是：

![2-多项式分布（即二项式）的概率质量函数方程：计算得到 64 次正面和 36 次反面的概率（100 次尝试），假设硬币正面出现的概率为 0.3，反面出现的概率为 0.7。](img/8539673f86e9edc1f6e8307d0a7d0988.png)

2-多项式分布（即二项式）的概率质量函数方程：计算得到 64 次正面和 36 次反面的概率（100 次尝试），假设硬币正面出现的概率为 0.3，反面出现的概率为 0.7。

这实际上就是二项式定律（2-多项式定律）。对于多项式定律，我们得到多项式概率（p_1, …, p_n）和总尝试次数 N=x_1+…+x_n 的通用表达式：

![多项式分布的一般概率质量函数方程，其中 x_i 表示每个结果出现的次数，p_i 表示 1 次尝试得到该输出的概率。](img/c4867425551247dfb1c8fe4f15c17bb9.png)

多项式分布的一般概率质量函数方程，其中 x_i 表示每个结果出现的次数，p_i 表示 1 次尝试得到该输出的概率。

假设我们有一个带有偏置的骰子，并想评估这个骰子的分布是否为（1/6,1/4,1/4,1/6,1/12,1/12）。为此，我们抛掷骰子 100 次，得到 x1=12 个面 1，x2=15 个面 2，依此类推。然后我们可以计算观察到这种结果的概率：

![得到 1 12 次 & ... & 6 5 次，与相关的概率 1/6（1）,..., 1/12（6）相关。](img/a5511bd1af767a77b709facd7559a1df.png)

得到 1 12 次 & … & 6 5 次，与相关的概率 1/6（1）,..., 1/12（6）相关。

因此，这个例子展示了如何计算在给定相关概率（所有 pi）的情况下观察特定结果（所有 xi）的概率。这对于计算在分类问题中给定样本 X=(x1,…,xn)属于可能的概率分布 p=(p1,…,pn)的概率非常重要。

## **多项式分类方法**

高斯朴素贝叶斯和多项式朴素贝叶斯在它们的推理上实际上非常接近，主要区别在于对底层特征分布的假设：我们假设每个类别的每个特征都遵循高斯分布，而不是多项式分布。

![高斯方法和多项式方法在朴素贝叶斯分类器中的高级比较。总体推理是相似的，而在处理假设分布的特定方面有所不同。](img/cf5b9019410c2f4b60164f2f36c81428.png)

高斯方法和多项式方法在朴素贝叶斯分类器中的高级比较。总体推理是相似的，而在处理假设分布的特定方面有所不同。

如果你还没有阅读过，我强烈推荐阅读我关于高斯朴素贝叶斯分类器的帖子：

> [**朴素贝叶斯清晰解释**](https://towardsdatascience.com/naive-bayes-clearly-explained-880e00560050)

与高斯方法相比，在学习过程中估计分布参数的方式以及在预测过程中使用它们的方式都不同。但总体来说，过程是非常相似的。为了快速提醒，以下是一些重要步骤：

![](img/5139b9dec21aaf70c149b9704222c290.png)

1.  提出贝叶斯定理，它允许我们计算一个样本属于给定类别 y 的概率。

1.  创建一个空的分类器，该分类器计算新样本属于所有类别的概率，并返回概率最大的类别。

1.  以及 4. 为了能够计算贝叶斯方程的概率，我们执行以下操作：忽略分母 p(x)，因为它在比较每个类别时并不重要——然后我们需要使用每个类别中特征整体遵循多项式分布的假设来简化似然项。然后我们可以使用多项式分布的概率质量函数来计算给定样本属于某个类别的概率。

1.  然后，我们就有了所有工具来拟合我们的模型，通过学习每个类别的多项式分布参数。

1.  一旦模型拟合完成，我们可以使用概率质量函数（pmf）根据贝叶斯定理计算最终概率，并返回概率最高的类别。

对于前 2/3 步骤的更深入解释，请参阅关于高斯朴素贝叶斯分类器的文章。

让我们快速回顾一下在第 3 步留下的贝叶斯方程中的术语：

![给定样本 x 属于类别 yi 的概率与观察给定类别 yi 的概率成正比（不考虑观察到的 x），以及如果我们假设它属于类别 yi，观察样本 x 的条件概率。](img/809048d576c27665777453ebf3a25ed7.png)

给定样本 x 属于类别 yi 的概率与观察给定类别 yi 的概率成正比（不考虑观察到的 x），以及假设它属于类别 yi 时观察样本 x 的条件概率。

其中 p(y_i) 是任何样本属于类别 y_i 的概率，这简单地由数据集中每个类别的比例给出——而 p(x|y_i) 是在给定样本属于类别 y_i 的条件下，样本等于 x 的概率：这正是 PMF 给我们的。换句话说，样本 x 属于类别 y_i 的概率是：

![给定样本 x 属于类别 yi 的概率与类别先验概率（p(yi)）成正比，是关联的多项分布（pi 的）概率质量函数（PMF）对于样本 x 的乘积](img/cb9695c44104d289491e1997cba0a3a0.png)

给定样本 x 属于类别 yi 的概率与类别先验概率（p(yi)）成正比，是关联的多项分布（pi 的）概率质量函数（PMF）对于样本 x 的乘积。

其中 p_1i 是与特征 1 相关的类别 i 的多项式概率。

现在，就像我们从贝叶斯方程中移除了分母一样，我们可以移除 PMF 的前导分数，因为它也只依赖于 x 而不是类别，所以我们最终得到：

![给定样本 x 属于类别 yi 的概率与类别先验概率（p(yi)）成正比，是所有概率 pi 的乘积的 xi 次幂（对于样本 x，对于假设的多项分布 pis）](img/210e34adb4f57abc5de9a5471d15e174.png)

给定样本 x 属于类别 yi 的概率与类别先验概率（p(yi)）成正比，是所有概率 pi 的乘积的 xi 次幂（对于样本 x，对于假设的多项分布 pis）。

这意味着我们只需要估计每个类的多项式概率，然后我们就能计算出样本属于任何类的概率。

注意，我们不需要像高斯方法那样使用链式规则和独立性假设。用独立概率项的乘积来表示的另一种方法是写出：

![另一种看待给定样本 x 属于类别 yi 的概率的方法：与类别先验概率（p(yi)）成正比，是所有 j 的 p(xj|yi) 的乘积，即观察特征 j 的 xj 结果的概率，假设样本属于类别 yi](img/7aed0c9aa66e6bd78f627c8abf2f11af.png)

另一种看待给定样本 x 属于类别 yi 的概率的方法：与类别先验概率（p(yi)）成正比，是所有 j 的 p(xj|yi) 的乘积，即观察特征 j 的 xj 结果的概率，假设样本属于类别 yi。

## 使用平滑技巧估计多项式参数

现在我们知道了我们将如何计算给定样本属于类别 yi 的概率，我们需要估计多项式概率参数，包括正类和负类的分布。

为了做到这一点，我们将使用数据集的一部分，即“训练集”，来训练我们的模型，使其“学习”那些多项式参数。这部分解释了它是如何进行数值计算的。

**第一步也是最容易的一步是计算类别先验**，即观察类别 yi 的概率（无论样本 x 如何）。这是通过计算训练集中每个类别的比例来完成的。

![图片](img/6d37e643cceec65224d1db5d4db60c63.png)

**下一步是计算多项式参数**（正类和负类的 pj）。每个类别都是独立于其他类别处理的。对于每个类别，X 训练集对所有样本进行求和，因此我们计算一个“特征计数”向量：这个向量的分布是真实潜在分布的图像。然后，为了将特征计数向量转换为“有效”的多项式分布参数向量，我们将该向量除以总和。

![图片](img/d33fb43c8ef65ef01615fae4e8b68a55.png)

但如果某个词从未出现在某个类别中，比如单词“atrocious”从未出现在训练集的正样本部分？那么与正类别相关的概率**θ_atrocious**将为 0（分子将为 0），这将导致该样本属于正类别的整体概率也为 0：

![图片](img/cede7c18f9f705114fbb0245f90e5c14.png)

换句话说，仅仅因为单词“atrocious”在学习过程中从未出现过，这意味着任何新样本属于正类的概率为 0，无论该新样本的内容如何。

换句话说，我们不允许任何类别的多项式分布概率参数为 0；否则，该类别的总贝叶斯概率始终为 0。

为了避免这种情况，我们使用“平滑技巧”，即在估计概率参数时，分子和分母都添加一个α项。这样，即使某个特征（一个单词）对于所有样本都缺失，估计的学到的概率也不会是 0：

![使用平滑技巧，任何θpj 都不会为 0。](img/4525400dff5c63e23720174a707dc03f.png)

使用平滑技巧，任何**θpj**都不会为 0。

现在我们已经知道了如何正确估计多项式概率参数，我们可以继续预测新样本的类别。

## 计算预测值，在对数空间中进行以避免数值下溢

现在我们有了计算每个样本属于任何类别的概率所需的所有值，我们可以将这些数字输入并执行计算以预测类别。

![图片](img/a8662eeabb9bc48f75c2e10373c2427f.png)![](img/b2d8cab56eafe1e25d447e07305e4234.png)

假设输入数据集包含 1000 或 10000 列（想想文档词汇表中的所有单词），其中许多单词出现频率很低，使得它们的概率非常小。这将如何转化为计算给定类 y 的总概率：

![给定非常小的概率和巨大的发生次数，你能看到问题出现吗？](img/d058cad2bbded90575a3e3b04220b6a0.png)

给定非常小的概率和巨大的发生次数，你能看到问题出现吗？

其中 x_j 是样本 x 在列 j 的值，而 p_j 是该类多项分布参数 j 的概率。

让我们通过创建一个包含 300 个样本和 10000 个特征列的数据集来模拟这种情况，这些值介于 1 和 50 之间。在文本上下文中，这相当于 300 个具有 100000 个词汇的文档，其中每个文档中的每个单词出现次数在 1 到 50 之间。

```py
import numpy as np
J = 10000
nsamples = 300
X = np.random.choice(np.arange(1, 50), size=(nsamples,J)) 
# split into train and test (test has only 1 sample)
X_train, X_test = X[:-1], X[-1]
# estimate the distribution probabilities
feature_probs = X_train.sum(axis=0)/ X_train.sum()
print(feature_probs)
# [9.53780825e-05 1.05477725e-04 1.03631698e-04 ... 1.07925718e-04
# 1.09517582e-04 9.51506733e-05]
```

如您所见，相应的概率量级为 1e-4，这很小，但计算机已经使用并准备处理这样的数字，所以目前没有问题。但是，当计算一个样本属于一个类的概率时，问题就出现了，这个概率是通过将所有 p_j^{x_j} 相乘得到的，其中 p_j 是单词 j 的估计概率，x_j 是测试样本中单词 j 的出现次数。然后我们得到：

```py
# compute the probability for the test sample
print(feature_probs ** X_test)
print(np.prod(feature_probs ** X_test))
[1.37037886e-169 2.34731879e-064 5.34752484e-188 ... 1.84077019e-032
 1.72545280e-024 4.29538125e-069]
0.0
```

乘积的各个项介于 1e-24 和 1e-188 之间，这非常非常（非常！）小，已经接近常规计算机和数值包（如 numpy）可以处理的量级。计算这些数字的总体乘积（即 10000 个非常小的值的乘积），我们肯定会低于计算机可以处理的范围，最终得到 Python 识别为 0 的值。换句话说，从包含没有 0 的乘积中，我们最终得到 0。而且这种情况对所有类 y 都适用，使得选择最可能的类的最终比较变得不可能。

这个问题被称为数值下溢，其中变量的值非常接近 0，以至于我们失去了它们之间的任何精度和相对顺序。

为了规避这个下溢问题，技巧是在“对数空间”中进行所有计算，因为小值的对数只是一个负值，但不是小值（不是那么接近 0）。一般思路是取我们数量的对数，由于对数函数提供了有用的性质，我们甚至可以重写公式：

![对数函数的性质，这些性质在数值上用于处理极其小的值并简化计算。你可以添加一个性质，即如果 x<y，则 log(x)>log(y)。](img/40912ecd6dd6c86477fb11e21af3fa5b.png)

对数函数的性质，这些性质在数值上用于处理极其小的值并简化计算。你可以添加一个性质，即如果 x<y，则 log(x)>log(y)。

例如，样本 x 属于类 y 的概率是：

![](img/c1e9f2f1128582f815efddd6885a7723.png)

变为：

![计算所需概率的对数将非常小的值的乘积转换为“对数概率”的加权求和，这些“对数概率”不是太小，可以正确地由计算机处理。](img/7fa3c98e82f978f9cd7d469e1999b183.png)

计算所需概率的对数将非常小的值的乘积转换为“对数概率”的加权求和，这些“对数概率”不是太小，可以正确地由计算机处理。

换句话说，我们从一个非常大的非常小的值的乘积，转换为一个（常规）负值的加权求和。请注意，这仅因为对数是单调的（因此部分顺序得到保留）。

以下图像总结了在对数空间中预测新样本类别的计算过程：

![](img/4deada490845cec43ca6858d0a2be85d.png)

## **多项式朴素贝叶斯 Python 示例**

让我们首先使用已知分布创建一个单词的玩具数据集。我们将使用一个文本分类示例，但这可以应用于任何其他事物；它只是这个模型的良好示例，也是一个教科书示例。

将其想象成一个分类问题，我们想要使用预定义的 10 个词的词袋方法对客户评论进行排序：这意味着一个评论对应一个行样本，特征表示每个词在评论中出现的次数。在现实世界中，这个数据集将是你的数据提取和预处理的结果。

作为第一步，我们生成 2 个多项式分布：

![表示和创建 2 个多项式分布来表示一组 10 个词的正面和负面评论。](img/f53eeaadba3ddf844b44691c58be9836.png)

表示和创建 2 个多项式分布来表示一组 10 个词的正面和负面评论。

```py
 import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import MultinomialNB

# Define the vocabulary
vocabulary = ['good', 'bad', 'excellent', 'poor', 'great', 'terrible', 'awesome', 'awful', 'fantastic', 'horrible']
# here the learned vocabulary is set from the begining
# it is usually created with the dataset but for this we assume it is limited to this list

# Define probabilities for positive distribution
# note that probabilities for "bad" words are not 0, so they might appear in positive docs, and vice versa
# also, normalize probabilities to sum to 
positive_probs = np.array([0.3, 0.1, 0.5, 0.1, 0.4, 0.1, 0.6, 0.1, 0.5, 0.1])
negative_probs = np.array([0.1, 0.3, 0.1, 0.5, 0.1, 0.4, 0.1, 0.6, 0.1, 0.5])
positive_probs /= positive_probs.sum()
negative_probs /= negative_probs.sum()

# Let's plot each distribution
df = pd.DataFrame({'neg': negative_probs, 'pos': positive_probs},index=vocabulary)
df_melted = df.reset_index(names='word').melt(id_vars='word', value_vars=['pos', 'neg'], var_name="class", value_name="prob.")
g = sns.catplot(df_melted, y="prob.", hue="class", x='word', kind='bar')
g.ax.set_xticklabels(g.ax.get_xticklabels(), rotation=90, ha='center', va='top')
g.ax.set_title('True distrbutions')
```

![生成正面和负面评论的多项式分布（真实概率，我们通常无法访问这些概率）。](img/63ad3804ea75f1e5828de9962f3b66b8.png)

生成正面和负面评论的多项式分布（真实概率，我们通常无法访问这些概率）。

因此，到目前为止，我们只创建了 2 个多项式分布。现在是时候使用它们并从中采样以创建一个具有已知类别的实际数据集了。

![生成用于创建的 2 个类别的输入合成玩具数据集：正多项式分布和负多项式分布。因此，我们创建了一个包含从正多项式分布中采样的正面评论和从负多项式分布中采样的负面评论的 X,y 数据集。](img/72c0d0ad9b0561bf779cca8c35c07dd7.png)

生成用于创建的 2 个类别的输入合成玩具数据集：正多项式分布和负多项式分布。因此，我们创建了一个包含从正多项式分布中采样的正面评论和从负多项式分布中采样的负面评论的 X,y 数据集。

```py
# Generate random documents for each class
# create 1000 positive reviews and 1000 negative reviews : our dataset is balanced
# the length (=number of words=sum of each row) may vary between 5 and 15 words)
# note that the vocabulary of each review (=number of distinct word) may be different
n_samples = 1000
positive_docs = [' '.join(np.random.choice(vocabulary, size=np.random.randint(5, 15), p=positive_probs)) for _ in range(n_samples)]
negative_docs = [' '.join(np.random.choice(vocabulary, size=np.random.randint(5, 15), p=negative_probs)) for _ in range(n_samples)]

# Create labels
labels_positive = np.ones(n_samples, dtype=int)
labels_negative = np.zeros(n_samples, dtype=int)

# Combine documents and labels
documents = np.concatenate([positive_docs, negative_docs])
labels = np.concatenate([labels_positive, labels_negative])

plt.figure()
sns.heatmap(CountVectorizer(vocabulary=vocabulary).fit_transform(documents).toarray(), xticklabels=vocabulary, cbar_kws={'label':'word count'})#, cmap="copper")
```

![实际生成的样本。根据每个单词的出现次数，我们可以直观地看到前 1000 个样本属于正面类别，接下来的 1000 个样本属于负面类别。](img/04239f8cd17af42eb43c211c952d01b0.png)

实际生成的样本。根据每个单词的出现次数，我们可以直观地看到前 1000 个样本属于正面类别，接下来的 1000 个样本属于负面类别。

如您所见，我们生成了 2000 个样本，其中 1000 个样本来自正多项式分布，另外 1000 个来自负多项式分布。实际的“评论”（单词列表）使用 scikit-learn 的 CountVectorizer（本质上等同于标准的 collections.Counter）转换为数值矩阵。换句话说，我们有了我们的输入数据集 X 和相应的目标类别向量 y。在实践中，您的工作从这里开始，使用来自现实世界的数据集。

我们可以先手动估计分布参数，这类似于 scikit-learn 多项式模型在调用.fit 时所做的。如上所述，scikit-learn 实际上在“对数空间”中工作，概率并不是直接可用的。我们可以通过计算 thetas = (classifier.feature*count*.T / classifier.feature*count*.sum(axis=1)).T 来简单地计算学习到的概率。

```py
X_train, X_test, y_train, y_test = train_test_split(documents, labels, test_size=0.2, random_state=42, shuffle=True)

# Create a CountVectorizer to convert documents into a matrix of token counts
vectorizer = CountVectorizer(vocabulary=vocabulary)

# Fit and transform the training data
X_train_counts = vectorizer.fit_transform(X_train)

# Train a multinomial naive Bayes classifier
classifier = MultinomialNB(alpha=0)  # notice I use alpha=0 here because I control the dataset and know there are no "empty" feature
classifier.fit(X_train_counts, y_train)
for class_, count_, feature_count_ in zip(classifier.classes_, classifier.class_count_, classifier.feature_count_):
    print("For class", class_, "there were ", count_, "instance in the dataset. For those samples, the total counts for each word is", feature_count_)

# estimate distribution parametsers ourselves from scikit-learn stored attributes
thetas = (classifier.feature_count_.T / classifier.feature_count_.sum(axis=1)).T
print(thetas)
# sort by class
X_train_pos = X_train_counts[y_train==0]
X_train_neg = X_train_counts[y_train==1]
print(X_train_pos.sum(axis=0)/X_train_pos.sum(), X_train_neg.sum(axis=0)/X_train_neg.sum())

df = pd.DataFrame({'neg': thetas[0], 'pos': thetas[1]}, index=vocabulary)
df_melted = df.reset_index(names='word').melt(id_vars='word', value_vars=['pos', 'neg'], var_name="class", value_name="prob.")
g = sns.catplot(df_melted, y="prob.", hue="class", x='word', kind='bar')
g.ax.set_xticklabels(g.ax.get_xticklabels(), rotation=90, ha='center', va='top')
g.ax.set_title('Learned distrbutions')
```

```py
For class 0 there were  799.0 instance in the dataset. For those samples, the total counts for each word is [ 258\.  815\.  256\. 1274\.  294\. 1134\.  296\. 1618\.  264\. 1402.]
For class 1 there were  801.0 instance in the dataset. For those samples, the total counts for each word is [ 827\.  277\. 1306\.  281\. 1121\.  293\. 1618\.  228\. 1344\.  244.]
[[0.03389831 0.10708186 0.03363553 0.1673893  0.0386283  0.14899488
  0.03889108 0.21258705 0.03468664 0.18420707]
 [0.10969625 0.03674227 0.17323252 0.03727285 0.14869346 0.03886457
  0.21461732 0.03024274 0.17827298 0.03236504]]
[[0.03389831 0.10708186 0.03363553 0.1673893  0.0386283  0.14899488
  0.03889108 0.21258705 0.03468664 0.18420707]] 
[[0.10969625 0.03674227 0.17323252 0.03727285 0.14869346 0.03886457
  0.21461732 0.03024274 0.17827298 0.03236504]]
```

![基于训练集学习到的每个多项式分布的参数。如果您的数据干净且样本数量多，那么学习到的分布应该很好地反映真实的潜在分布。](img/53cde4560290db423a2a1b41e5bdcf7f.png)

基于训练集学习到的每个多项式分布的参数。如果您的数据干净且样本数量多，那么学习到的分布应该很好地反映真实的潜在分布。

由于我们的训练集包含大量样本，学习到的分布与用于生成它们的真实分布非常接近。

要理解这里的多项式分类是如何工作的，可以将候选类别的分布与样本的分布进行比较。粗略地说，分类器返回看起来最像样本分布的类别：

```py
x_new = vectorizer.transform(X_test)[0].toarray()[0]
x_normed = x_new / x_new.sum()

df = pd.DataFrame({'neg': thetas[1], 'pos': thetas[0], 'new':x_normed}, index=vocabulary)
df_melted = df.reset_index(names='word').melt(id_vars='word', value_vars=['pos', 'new', 'neg'], var_name="class", value_name='prob.')
g = sns.catplot(df_melted, y="prob.", hue="class", x='word', kind='bar')
g.ax.set_xticklabels(g.ax.get_xticklabels(), rotation=90, ha='center', va='top')
g.ax.set_title('Learned distrbutions along with new sample to predict')
```

![从视觉上看，我们可以说新样本看起来更像正面评论而不是负面评论。这种表示只是感受模型中实际计算发生的一种视觉方式。](img/4ad0a8c12045116dbabc704d0021af69.png)

从视觉上看，我们可以说新样本看起来更像正面评论而不是负面评论。这种表示只是感受模型中实际计算发生的一种视觉方式。

对于这个样本，我们可能会从视觉上预测为正面。但让我们使用 scikit-learn 模型提供的基于数值的决策：

```py
classifier.predict([x_new])
#--> array([0]) 
```

最后，我们可以检查并尝试手动重现模型在对数空间中进行的计算。请注意，当您在模型上使用.predict_proba 时，它只是对对数概率取指数：

```py
x_new = [vectorizer.transform(X_test)[0].toarray()[0]]

# class log prior
print(classifier.class_log_prior_)
print(np.log(classifier.class_count_/classifier.class_count_.sum()))

# feature log 
print(classifier.feature_log_prob_)
print(np.log(classifier.feature_count_.T / classifier.feature_count_.sum(axis=1)).T)

# final log  likelihood
print(classifier.predict_joint_log_proba(x_new))
jll = np.dot(x_new, np.log(classifier.feature_count_.T / classifier.feature_count_.sum(axis=1))) + np.log(classifier.class_count_/classifier.class_count_.sum())
print(jll)

# log prob.
print(classifier.predict_log_proba(x_new))
from scipy.special import logsumexp
log_prob_x = logsumexp(jll, axis=1) 
print(jll - np.atleast_2d(log_prob_x).T)
# last 3 lines are equivalent to normalizing the sum of probability in 'not-log-space': x_ = x_ / x_.sum()

# final prob
print(classifier.predict_proba(x_new))
print(np.exp(jll - np.atleast_2d(log_prob_x).T))

# actual source code around https://github.com/scikit-learn/scikit-learn/blob/5c4aa5d0d90ba66247d675d4c3fc2fdfba3c39ff/sklearn/naive_bayes.py#L105
```

```py
[-0.69439796 -0.69189796]
[-0.69439796 -0.69189796]
[[-3.38439026 -2.23416174 -3.3921724  -1.78743301 -3.25377008 -1.90384336
  -3.24699039 -1.54840375 -3.36140075 -1.69169478]
 [-2.21004013 -3.30382732 -1.75312052 -3.28949016 -1.9058684  -3.24767222
  -1.53889873 -3.4984992  -1.72443931 -3.4306766 ]]
[[-3.38439026 -2.23416174 -3.3921724  -1.78743301 -3.25377008 -1.90384336
  -3.24699039 -1.54840375 -3.36140075 -1.69169478]
 [-2.21004013 -3.30382732 -1.75312052 -3.28949016 -1.9058684  -3.24767222
  -1.53889873 -3.4984992  -1.72443931 -3.4306766 ]]
[[-16.67116009 -20.94229983]]
[[-16.67116009 -20.94229983]]
[[-0.01386923 -4.28500897]]
[[-0.01386923 -4.28500897]]
[[0.9862265 0.0137735]]
[[0.9862265 0.0137735]]
```

记住我们使用了 alpha=0 来方便手动重现计算，但因为这个是一个超参数，它可能需要调整（以及预处理步骤，将你的原始数据转换为格式良好的数据集）。

## 总结

从这篇文章中你应该记住的是：

+   多项式分布代表可以产生 N 个不同输出的实验，并且重复 M 次。把它看作是抛硬币的二项分布的推广，比如反复抛掷骰子并计算每个面的次数

+   多项式朴素贝叶斯分类器的整体思想与高斯朴素贝叶斯分类器非常相似，只是在拟合和预测计算上有所不同。需要记住的一个重要事情是，你的特征遵循这些分布之一

+   为了学习每个类别的多项式概率参数，我们只需将训练集沿特征求和，然后将结果除以该向量的和。这提供了概率的估计。使用平滑项可以处理空特征（例如，“糟糕”永远不会出现在正面评论中）。

+   为了预测新样本的类别，我们使用多项式分布的概率质量函数，并在“对数空间”中计算所有概率，以避免下溢和计算机无法处理的小数。

* * *

如果你喜欢这篇文章，请给它一个热烈的掌声，并查看我的一些其他文章：

> [**Sklearn 教程**](https://mocquin.medium.com/list/2e46a0e06b39)
> 
> [**数据科学和机器学习**](https://mocquin.medium.com/list/ba3fb2206051)
> 
> [**时间序列的傅里叶变换**](https://mocquin.medium.com/list/ed423e3f38ad)
> 
> [**科学/数值 Python**](https://mocquin.medium.com/list/9ce115122ab6)
