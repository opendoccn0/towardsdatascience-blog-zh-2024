# 5 个你必须在下一个数据科学项目中尝试的 PCA 可视化

> 原文：[`towardsdatascience.com/5-pca-visualizations-you-must-try-on-your-next-data-science-project-148ec3d31e4d`](https://towardsdatascience.com/5-pca-visualizations-you-must-try-on-your-next-data-science-project-148ec3d31e4d)

![由 Andrew Neel 在 Unsplash 上的照片](img/b07e19507fd31605a96909acdb2455c8.png)

由[Andrew Neel](https://unsplash.com/@andrewtneel?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

主成分分析（PCA）可以告诉你很多关于你的数据的信息。简而言之，它是一种降维技术，用于将高维数据集转换到可以可视化的空间中。

**但我想你已经有这个意识了。**如果没有，请查看我的[从头开始的指南](https://towardsdatascience.com/principal-component-analysis-pca-from-scratch-in-python-7f3e2a540c51)。

今天，我们只关心视觉效果。到文章结束时，你将知道如何创建和解读：

1.  解释方差图

1.  累积解释方差图

1.  2D/3D 成分散点图

1.  属性生物图

1.  加载得分图

## 开始 – PCA 可视化先决条件

我很乐意立即深入到可视化中，但你需要数据来跟随。本节涵盖了数据加载、预处理、PCA 拟合和一般的 Matplotlib 样式调整。

### 数据集信息

我使用的是[葡萄酒质量数据集](https://www.kaggle.com/datasets/yasserh/wine-quality-dataset)。它在 Kaggle 上免费提供，并受[创意共享许可](https://creativecommons.org/publicdomain/zero/1.0/)的许可。

这是你用 Python 加载后应该看到的样子：

```py
import numpy as np
import pandas as pd
from sklearn.preprocessing import StandardScaler
from sklearn.decomposition import PCA

data = pd.read_csv("data/WineQT.csv")
data.drop(["Id"], axis=1, inplace=True)
data.head()
```

![图像 1 - 葡萄酒质量数据集的头部（图片由作者提供）](img/cbe2a3f9eb40e9a4fde5b1fb5f22a091.png)

图像 1 – 葡萄酒质量数据集的头部（图片由作者提供）

PCA 假设数值特征没有缺失值，位于 0 附近，标准差为 1：

```py
X = data.drop("quality", axis=1)
y = data["quality"]

X_scaled = StandardScaler().fit_transform(X)

pca = PCA().fit(X_scaled)
pca_res = pca.transform(X_scaled)

pca_res_df = pd.DataFrame(pca_res, columns=[f"PC{i}" for i in range(1, pca_res.shape[1] + 1)])
pca_res_df.head()
```

![图像 2 - 应用 PCA 后的葡萄酒质量数据集（图片由作者提供）](img/01e57b5bb5a72b813c914965f8ffbddd.png)

图像 2 – 应用 PCA 后的葡萄酒质量数据集（图片由作者提供）

数据集现在已准备好进行可视化，但你制作的任何图表在最好的情况下看起来都很糟糕。让我们来修复这个问题。

### Matplotlib 可视化调整

我有一篇完整的文章涵盖了[Matplotlib 样式调整](https://betterdatascience.com/top-3-matplotlib-tips/)，所以在这里不要期待有深度。

下载你选择的 TTF 字体以跟随（我的字体是[Roboto Condensed](https://fonts.google.com/specimen/Roboto+Condensed)）并将`font_dir`中的路径替换为与你的操作系统上匹配的一个：

```py
import matplotlib.pyplot as plt
import matplotlib.font_manager as font_manager

import matplotlib_inline
matplotlib_inline.backend_inline.set_matplotlib_formats("svg")

font_dir = ["Roboto_Condensed"]
for font in font_manager.findSystemFonts(font_dir):
    font_manager.fontManager.addfont(font)

plt.rcParams["figure.figsize"] = 10, 6
plt.rcParams["axes.spines.top"] = False
plt.rcParams["axes.spines.right"] = False
plt.rcParams["font.size"] = 14
plt.rcParams["figure.titlesize"] = "xx-large"
plt.rcParams["xtick.labelsize"] = "medium"
plt.rcParams["ytick.labelsize"] = "medium"
plt.rcParams["axes.axisbelow"] = True
plt.rcParams["font.family"] = "Roboto Condensed"
```

现在，每当你绘制任何东西时，你都会得到看起来现代化的高分辨率图表。

那就是你需要开始制作出色的 PCA 可视化的所有内容。让我们深入到第一个可视化中。

## PCA 图#1：解释方差图

**问题：数据中每个主成分捕获了多少总方差？**

如果你也有同样的疑问，解释方差图就是你要找的地方。你通常会看到前几个成分覆盖了相当大的整体方差，但这可能取决于你开始时的特征数量。

一个具有 5 个特征的数组的第一个成分将比具有 500 个特征的数组的第一个成分捕获更多的总方差——duh。

```py
plot_y = [val * 100 for val in pca.explained_variance_ratio_]
plot_x = range(1, len(plot_y) + 1)

bars = plt.bar(plot_x, plot_y, align="center", color="#1C3041", edgecolor="#000000", linewidth=1.2)
for bar in bars:
    yval = bar.get_height()
    plt.text(bar.get_x() + bar.get_width() / 2, yval + 0.001, f"{yval:.1f}%", ha="center", va="bottom")

plt.xlabel("Principal Component")
plt.ylabel("Percentage of Explained Variance")
plt.title("Variance Explained per Principal Component", loc="left", fontdict={"weight": "bold"}, y=1.06)
plt.grid(axis="y")
plt.xticks(plot_x)

plt.show()
```

![Image 3 - 解释方差图（作者图片）](img/b02db43830ff39023d06c59ffb457f87.png)

图像 3 – 解释方差图（作者图片）

28.7%的总方差（来自 11 个特征）仅用一个成分就可以解释。换句话说，你可以在单条线（1D）上绘制整个数据集，同时仍然显示约三分之一的可变性。

## PCA 图表 #2：累积解释方差图

**问题**：我想降低数据的维度，但仍然想保留至少 90%的方差。我该怎么做？

最简单的答案是修改第一个图表，使其显示解释方差的累积总和。在代码中，只需迭代求和到当前项的值。

```py
exp_var = [val * 100 for val in pca.explained_variance_ratio_]
plot_y = [sum(exp_var[:i+1]) for i in range(len(exp_var))]
plot_x = range(1, len(plot_y) + 1)

plt.plot(plot_x, plot_y, marker="o", color="#9B1D20")
for x, y in zip(plot_x, plot_y):
    plt.text(x, y + 1.5, f"{y:.1f}%", ha="center", va="bottom")

plt.xlabel("Principal Component")
plt.ylabel("Cumulative Percentage of Explained Variance")
plt.title("Cumulative Variance Explained per Principal Component", loc="left", fontdict={"weight": "bold"}, y=1.06)

plt.yticks(range(0, 101, 5))
plt.grid(axis="y")
plt.xticks(plot_x)

plt.show()
```

![Image 4 - 累积解释方差图（作者图片）](img/b88934151653a6b411ca4d500f1d9842.png)

图像 4 – 累积解释方差图（作者图片）

因此，如果你想得到一个更窄的但至少捕获 90%方差的数组的第一个 7 个主成分。

## PCA 图表 #3：2D/3D 成分散点图

**问题**：我如何可视化高维数据集的记录之间的关系？我们一次无法看到超过 3 个维度。

你需要的是前两个或三个主成分的散点图。理想情况下，你应该用目标变量的不同值来着色数据点（假设是一个分类数据集）。

让我们分解一下。

### 2D 散点图

前两个成分捕获了约 45%的方差。这是一个相当大的数字，但二维散点图仍然无法解释超过一半的方差。这是需要记住的一点。

```py
total_explained_variance = sum(pca.explained_variance_ratio_[:2]) * 100
colors = ["#1C3041", "#9B1D20", "#0B6E4F", "#895884", "#F07605", "#F5E400"]

pca_2d_df = pd.DataFrame(pca_res[:, :2], columns=["PC1", "PC2"])
pca_2d_df["y"] = data["quality"]

fig, ax = plt.subplots()
for i, target in enumerate(sorted(pca_2d_df["y"].unique())):
    subset = pca_2d_df[pca_2d_df["y"] == target]
    ax.scatter(x=subset["PC1"], y=subset["PC2"], s=70, alpha=0.7, c=colors[i], edgecolors="#000000", label=target)

plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")
plt.title(f"Wine Quality Dataset PCA ({total_explained_variance:.2f}% Explained Variance)", loc="left", fontdict={"weight": "bold"}, y=1.06)

ax.legend(title="Wine quality")
plt.show()
```

![Image 5 - 前两个主成分的散点图（作者图片）](img/5ca1a3f67df08b3da79ab741c22987c7.png)

图像 5 – 前两个主成分的散点图（作者图片）

这很混乱，所以让我们尝试添加一个维度。

### 3D 散点图

添加一个额外的维度将解释方差增加到约 60%。请注意，3D 图表更难看，解释可能在一定程度上取决于图表的角度。

```py
total_explained_variance = sum(pca.explained_variance_ratio_[:3]) * 100
colors = ["#1C3041", "#9B1D20", "#0B6E4F", "#895884", "#F07605", "#F5E400"]

pca_3d_df = pd.DataFrame(pca_res[:, :3], columns=["PC1", "PC2", "PC3"])
pca_3d_df["y"] = data["quality"]

fig = plt.figure(figsize=(10, 10))
ax = fig.add_subplot(projection="3d")

for i, target in enumerate(sorted(pca_3d_df["y"].unique())):
    subset = pca_3d_df[pca_3d_df["y"] == target]
    ax.scatter(xs=subset["PC1"], ys=subset["PC2"], zs=subset["PC3"], s=70, alpha=0.7, c=colors[i], edgecolors="#000000", label=target)

ax.set_xlabel("Principal Component 1")
ax.set_ylabel("Principal Component 2")
ax.set_zlabel("Principal Component 3")
ax.set_title(f"Wine Quality Dataset PCA ({total_explained_variance:.2f}% Explained Variance)", loc="left", fontdict={"weight": "bold"})

ax.legend(title="Wine quality", loc="lower left")
plt.show()
```

![Image 6 - 前三个主成分的散点图（作者图片）](img/6f9915eabd7910b07f50a307160e63e1.png)

图像 6 – 前三个主成分的散点图（作者图片）

要改变视角，你可以玩弄 [view_init()](https://matplotlib.org/stable/api/_as_gen/mpl_toolkits.mplot3d.axes3d.Axes3D.view_init.html) 函数。它允许你以度为单位改变轴的仰角和方位角：

```py
ax.view_init(elev=<value>, azim=<value>)
```

![图像 7 - 调整 3D 散点图角度（作者图片）](img/ce782b2e6ca1ec2d416ad05b287d0d2c.png)

图像 7 – 调整 3D 散点图角度（作者图片）

或者，你可以使用像 Plotly 这样的交互式图表库，像正常人一样旋转图表。

## PCA 图表 #4：双图

**问题：** 我能查看原始变量是如何贡献并与主成分相关联的吗？

是的。令人烦恼的是，这种图表类型在 R 中制作起来要容易得多，但你又能怎么办。

```py
labels = X.columns
n = len(labels)
coeff = np.transpose(pca.components_)
pc1 = pca.components_[:, 0]
pc2 = pca.components_[:, 1]

plt.figure(figsize=(8, 8))

for i in range(n):
    plt.arrow(x=0, y=0, dx=coeff[i, 0], dy=coeff[i, 1], color="#000000", width=0.003, head_width=0.03)
    plt.text(x=coeff[i, 0] * 1.15, y=coeff[i, 1] * 1.15, s=labels[i], size=13, color="#000000", ha="center", va="center")

plt.axis("square")
plt.title(f"Wine Quality Dataset PCA Biplot", loc="left", fontdict={"weight": "bold"}, y=1.06)
plt.xlabel("Principal Component 1")
plt.ylabel("Principal Component 2")

plt.xlim(-1, 1)
plt.ylim(-1, 1)
plt.xticks(np.arange(-1, 1.1, 0.2))
plt.yticks(np.arange(-1, 1.1, 0.2))

plt.axhline(y=0, color="black", linestyle="--")
plt.axvline(x=0, color="black", linestyle="--")
circle = plt.Circle((0, 0), 0.99, color="gray", fill=False)
plt.gca().add_artist(circle)

plt.grid()
plt.show()
```

![图像 8 - 变量双图（作者图片）](img/9f56307298acb649d696e1188b7f5d73.png)

图像 8 – 变量双图（作者图片）

那么，你在看什么？在解释双图时，你应该知道以下几点：

+   **箭头方向：** 表示相应变量与主成分的对齐方式。指向同一方向的箭头表示正相关。指向相反方向的箭头表示负相关。

+   **箭头长度：** 显示变量对主成分的贡献程度。较长的箭头表示更强的贡献（变量解释的方差更多）。较短的箭头表示较弱的贡献（变量解释的方差较少）。

+   **箭头之间的角度：** 0°表示完美的正相关。180°表示完美的负相关。90°表示没有相关性。

从上面的图表中，你可以看到特征`sulphates`、`fixed acidity`和`citric accid`之间的高相关性。

## PCA 图表 #5：载荷得分图

**问题：** 原始数据集中哪些变量对每个主成分影响最大？

你可以通过可视化所谓的“载荷得分”来找出答案。这是一个表示原始变量对给定主成分权重的值。绝对值越高，表示影响越大。

这些基本上是与主成分的相关性，范围从-1 到+1。你通常不关心方向，只关心幅度。

```py
loadings = pd.DataFrame(
    data=pca.components_.T * np.sqrt(pca.explained_variance_), 
    columns=[f"PC{i}" for i in range(1, len(X.columns) + 1)],
    index=X.columns
)

fig, axs = plt.subplots(2, 2, figsize=(14, 10), sharex=True, sharey=True)
colors = ["#1C3041", "#9B1D20", "#0B6E4F", "#895884"]

for i, ax in enumerate(axs.flatten()):
    explained_variance = pca.explained_variance_ratio_[i] * 100
    pc = f"PC{i+1}"
    bars = ax.bar(loadings.index, loadings[pc], color=colors[i], edgecolor="#000000", linewidth=1.2)
    ax.set_title(f"{pc} Loading Scores ({explained_variance:.2f}% Explained Variance)", loc="left", fontdict={"weight": "bold"}, y=1.06)
    ax.set_xlabel("Feature")
    ax.set_ylabel("Loading Score")
    ax.grid(axis="y")
    ax.tick_params(axis="x", rotation=90)
    ax.set_ylim(-1, 1)

    for bar in bars:
        yval = bar.get_height()
        offset = yval + 0.02 if yval > 0 else yval - 0.15
        ax.text(bar.get_x() + bar.get_width() / 2, offset, f"{yval:.2f}", ha="center", va="bottom")

plt.tight_layout()
plt.show()
```

![图像 9 - 前四个主成分的载荷得分（作者图片）](img/cb8b7e0542001e00190bb8f58ca3e922.png)

图像 9 – 前四个主成分的载荷得分（作者图片）

如果第一个主成分解释了约 29% 的变异性，而`fixed accidity`特征具有高载荷得分（0.86），这意味着它是一个重要的特征，应该保留以进行进一步分析和预测建模。

这样，你可以通过修改载荷得分来将其用作特征选择技术。

## 总结 Python PCA 可视化

总结来说，PCA 是一个必须掌握的技术，用于降维和获得洞察。我们人类在解释长串数字方面很糟糕，所以可视化是必由之路。

多亏了 PCA，你可以用 2D/3D 图表可视化高维数据集。在这个过程中，你会丢失一些方差，所以请仔细解释你的可视化。

*在数据科学项目中，您使用哪些 PCA 可视化？* 请在下面的评论区域告诉我。

* * *

**[加入我的通讯录，以接收关于 Python、数据科学和机器学习的独家内容。](https://darioradecic.substack.com)**

> [**Dario 的 Substack | Dario Radecic | Substack**](https://darioradecic.substack.com/)

*原文发表于[`darioradecic.substack.com`](https://darioradecic.substack.com/p/top-5-pca-visualizations)。*
