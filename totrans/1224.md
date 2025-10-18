# 解锁洞察：随机森林用于 PCA 和特征重要性

> 原文：[`towardsdatascience.com/unlocking-insights-random-forests-for-pca-and-feature-importance-2d0d1b4adb70`](https://towardsdatascience.com/unlocking-insights-random-forests-for-pca-and-feature-importance-2d0d1b4adb70)

![来源：https://www.pexels.com/photo/a-tractor-on-a-crop-18410308/](img/073fd4c3e0c287305b5897a1dc7d986e.png)

来源：[`www.pexels.com/photo/a-tractor-on-a-crop-18410308/`](https://www.pexels.com/photo/a-tractor-on-a-crop-18410308/)

在如此多的关注都集中在生成式 AI 和庞大的神经网络上时，很容易忽视那些经过时间考验的机器学习算法（它们其实并不算老……）。我甚至敢说，对于大多数商业案例来说，一个简单的机器学习解决方案会比大多数复杂的 AI 实现走得更远。不仅 ML 算法的扩展性极好，远低于模型复杂度（在我看来）使它们在大多数情况下更优越。更不用说，我也发现跟踪这类 ML 解决方案的性能要容易得多。

在这篇文章中，我们将使用经典的机器学习解决方案来解决一个经典的机器学习问题。更具体地说，我将展示如何仅用几行代码就能使用随机森林分类器在数据集中识别特征重要性。我将首先演示这种技术的有效性。然后，我将采用“回归基础”的方法来展示这种方法是如何工作的，通过从头创建决策树和随机森林，并在过程中对模型进行基准测试。

我发现，在专业环境中，机器学习项目的初期阶段尤为重要。一旦项目可行性得到利益相关者（那些付账的人）的认可，他们就会希望看到投资回报。可行性讨论的一部分将涉及数据：是否有足够的数据，数据质量是否高等等。等等。关于数据的分布和质量的一些答案只能在初步分析之后才能得出。这里展示的技术假设你已经完成了初步的可行性评估，并且你准备进入下一步。此时，我们需要问自己的主要问题是：我可以在保持模型性能的同时移除多少特征。减少我们模型特征（维度）的数量有许多好处，包括但不限于：

+   降低模型复杂性

+   更快的训练时间

+   降低多重共线性（相关特征）

+   噪声减少

+   提高模型性能

使用随机森林技术，我们将得到一个清晰地显示每个特征在解释我们的目标（例如，泰坦尼克号乘客是否死亡……是的，我在使用泰坦尼克号数据集！）中的重要性的图表。我们还将有一个初步的原型模型，该模型适合我们的数据，可用于进一步的预测。虽然这只是一个原型，但它将很好地作为未来实验的基准，并将向利益相关者证明项目值得他们的时间和金钱！这是在项目初期阶段获得动力的好方法。

另一方面，这项技术也可能表明需要进一步的努力来创建新的数据点/特征或从外部来源收集它们，以便您的模型更好地学习特征与目标（您试图预测的内容）之间的关系。 

让我们开始吧

* * *

## 实现随机森林

决策树及其集成对应物（随机森林）通常不需要对特征进行预处理（仅进行一些编码）。决策树将根据一定的标准选择最佳的特征来分离数据。这个标准被称为[基尼不纯度](https://www.learndatasci.com/glossary/gini-impurity/)。我们将在稍后的章节中介绍，当我们从头开始构建决策树时。此外，决策树对特征的分布或它们之间的关系没有假设。决策树能够根据阈值对特征空间进行分区，使其对数据的分布具有鲁棒性。决策树对异常值也具有鲁棒性。正如我们稍后将要看到的，它们在每个节点基于二元决策来分割数据。异常值可能会影响特定节点的分割阈值，但不太可能对单个树的整体性能产生重大影响。我们将继续探讨如何通过取一组决策树的平均预测来获得性能提升，从而使用称为袋装法的技巧创建随机森林。

您需要进行的唯一调整是预处理和特征编码。请随意根据需要调整我的代码。

我们将首先从 Kaggle 导入我们的数据集。当导入 Kaggle 数据集时，您需要确保您的登录凭据存储在您的机器上的此位置：

```py
~/.kaggle/kaggle.json
```

*kaggle.json*文件包含您的 API 密钥。如果您是从零开始，只需在[Kaggle](https://www.kaggle.com/)上注册，访问您的账户设置，转到 API 部分并点击“创建新令牌”。这将把*kaggle.json*文件存储在您的下载文件夹中。要移动到正确的位置，只需打开您的命令行界面（我在使用我的 Mac 终端）并输入以下命令：

```py
mv ~/Downloads/kaggle.json ~/.kaggle/
```

您可以通过输入以下命令来验证文件是否已移动：

```py
ls ~/.kaggle/
```

您应该能看到*kaggle.json*文件。

现在我们已经设置了 API 凭证，让我们导入所有必要的库。如果你收到任何关于模块未找到的错误，只需运行 pip 安装该库。如果你遇到困难，快速进行一次谷歌搜索应该足够了。

```py
import pandas as pd
import numpy as np
np.set_printoptions(linewidth=130)
from pathlib import Path
import zipfile,kaggle
from numpy import random
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import mean_absolute_error
```

接下来，我们将导入我们的数据并分配训练/测试数据。

```py
path = Path('titanic')
kaggle.api.competition_download_cli(str(path))
zipfile.ZipFile(f'{path}.zip').extractall(path)

df = pd.read_csv(path/'train.csv')
tst_df = pd.read_csv(path/'test.csv')
modes = df.mode().iloc[0]
```

接下来，我们将处理一些简单的预处理工作。同样，根据您个人的需求调整此代码。我们将填充空值，将票价转换为对数票价（这主要是个人的偏好，正如我们之前讨论的，决策树对异常值和数据分布具有鲁棒性）。我们还设置了“登船”和“性别”列的分类转换。

```py
def process_data(df):
    df['Fare'] = df.Fare.fillna(0)
    df.fillna(modes, inplace=True)
    df['LogFare'] = np.log1p(df['Fare'])
    df['Embarked'] = pd.Categorical(df.Embarked)
    df['Sex'] = pd.Categorical(df.Sex)

process_data(df)
process_data(tst_df)
```

然后，我们将识别我们的分类、连续和依赖变量：

```py
cats=["Sex","Embarked"]
conts=['Age', 'SibSp', 'Parch', 'LogFare',"Pclass"]
dep="Survived"
```

接下来，我们需要分割我们的数据并应用分类转换：

```py
random.seed(42)
trn_df,val_df = train_test_split(df, test_size=0.25)
trn_df[cats] = trn_df[cats].apply(lambda x: x.cat.codes)
val_df[cats] = val_df[cats].apply(lambda x: x.cat.codes)
```

然后，我们分配我们的自变量（x）和因变量（y）：

```py
def xs_y(df):
    xs = df[cats+conts].copy()
    return xs,df[dep] if dep in df else None

trn_xs,trn_y = xs_y(trn_df)
val_xs,val_y = xs_y(val_df)
```

现在，我们已经准备好使用 sklearn 的 RandomForestClassifier()类来拟合我们的随机森林。这个类的好处是它有一个名为 _feature_importances__ 的底层方法，它允许我们识别并绘制特定特征对乘客生存率影响的程度，这是本练习的最终目标。我们还将通过获取 _mean_absolute*error:*来获得我们模型的性能基准。

```py
rf = RandomForestClassifier(100, min_samples_leaf=5)
rf.fit(trn_xs, trn_y);
mean_absolute_error(val_y, rf.predict(val_xs))
# 0.18834080717488788
```

让我们绘制我们的发现：

```py
pd.DataFrame(dict(cols=trn_xs.columns, imp=rf.feature_importances_)).plot('cols', 'imp', 'barh');
```

![我们的随机森林模型的特征重要性图](img/07acb4609d5906ab580df0e6142ff620.png)

我们随机森林模型的特征重要性图

所以，这就是我们得到的结果。我们可以看到，性别在预测乘客生存率方面是最重要的特征。在这个阶段，我们可以决定继续使用我们已有的特征，同时尝试不同的算法，以我们的随机森林模型作为性能基准。或者，如果我们的模型的预测性能较弱，我们可以选择进行更多的特征工程。虽然我们只在一个非常小的数据集上使用了这种方法，但它具有非常好的可扩展性。想象一下，如果你有一个具有 1000+个特征的数据库，使用这种方法，你可以快速提取顶级特征，并制定一个最佳项目进展的计划。

* * *

## 在底层...

现在我们已经了解了如何在数据集中实现随机森林以展示特征重要性，让我们了解我们是如何达到这一点的。我们将从手动创建一个决策树开始，然后逐步进行。

我们知道，性别是我们数据集中最重要的特征，用于理解乘客的生存率。我们可以通过创建一些测量特定二分分割的*不纯度*的评分函数来手动测试这一点。不纯度表示我们的特定特征（例如性别）的分割在多大程度上创建了两个组，其中每个组中的行彼此相似或不相似。目标是通过对特征进行分割来减少不纯度，从而最好地解释我们的特征与目标之间的关系。在我们的先前的随机森林示例中，单个决策树选择在“性别”列上进行分割，因为它创建了具有最少类别（生存和未生存）混合的子集，从而减少了预测结果的总体不确定性（不纯度）。二分分割是决策树的第一块基石，其中每个特征都会进行二分分割。

我们将通过计算因变量的标准差来衡量组内行的相似性。如果标准差较高，这意味着行彼此之间差异更大。然后我们将此乘以行数，因为更大的值组比更小的值组有更大的影响：

```py
def side_score(side, y):
    tot = side.sum()
    if tot<=1: return 0
    return y[side].std()*tot
```

现在，我们可以通过将左右两侧的分数相加来计算分割点的分数：

```py
def score(col, y, split):
    lhs = col<=split
    return (side_score(lhs,y) + side_score(~lhs,y))/len(y)
```

我们可以通过将阈值设置为 0.5 来检查性别列的不纯度分数。在我们的数据中，女性乘客表示为 0，男性表示为 1。

```py
score(trn_xs["Sex"], trn_y, 0.5)
# 0.40787530982063946
```

对于其他特征，阈值不太明确。我们可以通过实现一个滑块来设置一个实验，以检查我们的其他分类或常量变量，看看这如何影响数据的不纯度。记住，我们希望在每次分割时都减少不纯度/增加数据的纯度：

```py
def iscore(nm, split):
    col = trn_xs[nm]
    return score(col, trn_y, split)

from ipywidgets import interact
interact(nm=conts, split=15.5)(iscore);
```

在这一点上，我们可以尝试调整滑块。我仅将其应用于连续变量，但你也可以在分类变量上测试它。正如你所想象的那样，为我们的每个特征都这样做是非常耗时的。让我们编写一个函数，以便我们能够找到列的最佳分割点。我们将想要制作一个所有可能分割点（该字段的唯一值）的列表，并找到 score()最低的点：

```py
def min_col(df, nm):
    col,y = df[nm],df[dep]
    unq = col.dropna().unique()
    scores = np.array([score(col, y, o) for o in unq if not np.isnan(o)])
    idx = scores.argmin()
    return unq[idx],scores[idx]

min_col(trn_df, "Age")
# (6.0, 0.478316717508991)
```

太好了。我们在训练集的“年龄”列上找到了最佳分割点，为 6，其不纯度分数为 0.478…

让我们将这个想法应用于所有列：

```py
cols = cats+conts
{o:min_col(trn_df, o) for o in cols}
# {'Sex': (0, 0.40787530982063946),
# 'Embarked': (0, 0.47883342573147836),
# 'Age': (6.0, 0.478316717508991),
# 'SibSp': (4, 0.4783740258817434),
# 'Parch': (0, 0.4805296527841601),
# 'LogFare': (2.4390808375825834, 0.4620823937736597),
# 'Pclass': (2, 0.46048261885806596)}
```

因此，显然，性别<=0 是我们能使用的最佳分割点，因为这时我们的不纯度分数最低。虽然这些结果并不完全反映我们最初的随机森林示例（可以理解，因为我们只使用了一小部分数据，并且没有使用任何集成方法），但它仍然表明我们正在正确的道路上。我们实际上重新创建了一个基本的[OneR 分类器](https://www.saedsayad.com/oner.htm)版本。

* * *

## 遍历我们的决策树

要从这里继续前进，理解最优的初始分割在“性别”列上非常重要。让我们手动移动到下一级，在这个级别上，我们在将数据分割为男性和女性之后，决定每个组的下一个最优分割。你可以看到这是怎么回事。我们通过遍历到下一级来组装决策树的构建块。为了做到这一点，我们移除了“性别”从可能的分割列表中。然后我们需要将我们的数据分割为男性或女性，并为这两个组找到最优分割（具有最低杂质分数的分割）。让我们来做。

我们将移除“性别”列并分割我们的数据。这本质上是我们决策树中的第一个二进制分割：

```py
cols.remove("Sex")
ismale = trn_df.Sex==1
males,females = trn_df[ismale],trn_df[~ismale]
```

现在我们找到男性的最佳分割：

```py
{o:min_col(males, o) for o in cols}
# {'Embarked': (0, 0.3875581870410906),
# 'Age': (6.0, 0.3739828371010595),
# 'SibSp': (4, 0.3875864227586273),
# 'Parch': (0, 0.3874704821461959),
# 'LogFare': (2.803360380906535, 0.3804856231758151),
# 'Pclass': (1, 0.38155442004360934)}
```

以及女性的最佳分割：

```py
{o:min_col(females, o) for o in cols}
# {'Embarked': (0, 0.4295252982857327),
# 'Age': (50.0, 0.4225927658431649),
# 'SibSp': (4, 0.42319212059713535),
# 'Parch': (3, 0.4193314500446158),
# 'LogFare': (4.256321678298823, 0.41350598332911376),
# 'Pclass': (2, 0.3335388911567601)}
```

对于男性，最佳的下一次二进制分割是年龄<=6 岁，对于 Pclass<=2 的乘客是女性。这就是我们的杂质分数最低的地方。

我们刚刚手动创建了我们第一个决策树。我们可以重复这个过程，为现在创建的四个子组中的每一个创建新的附加规则。然而，幸运的是，我们不需要重新发明轮子。有许多开源库为我们做了繁重的工作。让我们重复同样的过程，但使用现有的库，并绘制我们的输出决策树以比较我们的发现：

```py
from sklearn.tree import DecisionTreeClassifier, plot_tree
import matplotlib.pyplot as plt

model = DecisionTreeClassifier(max_leaf_nodes=4).fit(trn_xs, trn_y)
plt.figure(figsize=(20, 10))
plot_tree(model, feature_names=trn_xs.columns, filled=True, max_depth=3, rounded=True, precision=2)
plt.show()
```

![决策树图](img/5a6d7d0a88d51f89b8f30337274cd34f.png)

决策树图

太棒了，我们得到了与手动分割相同的结果。让我们测量这个模型的性能：

```py
mean_absolute_error(val_y, model.predict(val_xs))
# 0.2242152466367713
```

如预期的那样，这个模型比我们最初创建的随机森林集成模型要差。我们图中的每个节点显示了有多少行/样本符合特定的规则集，并显示了有多少乘客丧生或幸存。Gini 分数与我们在之前创建的评分函数非常相似。它定义如下：

```py
def gini(cond):
    act = df.loc[cond, dep]
    return 1 - act.mean()**2 - (1-act).mean()**2
```

其中，它计算从一组中随机选择两行时，每次都会得到相同的 *Survived* 结果的概率。如果组内所有数据都相同，则概率为 1.0。如果它们都不同，则评分为 0.0。

* * *

## 更大的树…

让我们创建一个更大的决策树，看看这如何影响性能：

```py
model = DecisionTreeClassifier(min_samples_leaf=50).fit(trn_xs, trn_y)
plt.figure(figsize=(20, 10))
plot_tree(model, feature_names=trn_xs.columns, filled=True, rounded=True, precision=2)
plt.show()
```

![更大的决策树图](img/cee838e42d3f355ddb58db0508b5d36e.png)

更大的决策树图

我们现在将测量更大模型的性能：

```py
mean_absolute_error(val_y, model.predict(val_xs))
# 0.18385650224215247
```

因此，这个模型优于我们的初始模型。然而，由于我们的数据集很小，我会对此持保留态度。

* * *

## 手动构建随机森林…

最后，让我们手动创建我们自己的随机森林分类器。我们将通过创建大量的单个决策树来实现这一点，这些决策树使用我们之前覆盖的 sklearn learn 方法。然后，我们将所有单个决策树输出的平均值。再次强调，这里的想法是通过平均不相关的模型的预测，我们减少了预测的错误。关键词是“不相关”。我们需要确保我们的每个决策树都在我们数据的一个独特子集上训练。因此，在个体层面上，每个决策树的表现将略好于平均水平。它可能会预测过高或过低。通过平均大量个体、无偏见、不相关的决策树的预测，我们能够非常接近真实的目标值。这是因为大量不相关随机错误的平均值是零。非常酷。这种技术被称为 bagging。让我们将其放入代码中。

首先，我们处理在数据的新随机子集上创建决策树的过程：

```py
def get_tree(prop=0.75):
    n = len(trn_y)
    idxs = random.choice(n, int(n*prop))
    return DecisionTreeClassifier(min_samples_leaf=5).fit(trn_xs.iloc[idxs], trn_y.iloc[idxs])
```

现在我们创建尽可能多的树：

```py
trees = [get_tree() for t in range(100)]
```

现在我们获得所有树的平均预测：

```py
all_probs = [t.predict(val_xs) for t in trees]
avg_probs = np.stack(all_probs).mean(0)

mean_absolute_error(val_y, avg_probs)
# 0.22524663677130047
```

这是一种几乎与文章开头我们用于随机森林分类器的底层方法相同的方法。唯一的区别是，sklearn 还为每个分割选择一个随机的列子集。

* * *

## 结论

所以，这就是我们得到的结果。我们已经涵盖了帮助你理解数据集中最重要的特征的基本构建块。我希望你能够应用这种方法，快速在数据科学项目中取得进展。如前所述，由于我们的数据集很小，因此本文中每个模型的性能基准应该带着一点盐来考虑。尽管如此，这种方法扩展得非常好，是获得可解释基准的绝佳方式。

和往常一样，如果您有任何问题或想要讨论文章中提到的任何内容，请告诉我。

干杯！

* * *

*除非另有说明，所有图像均属于作者所有。*
