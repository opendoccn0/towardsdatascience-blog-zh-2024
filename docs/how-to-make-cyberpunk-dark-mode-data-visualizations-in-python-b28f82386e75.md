# 如何在 Python 中制作赛博朋克“深色模式”数据可视化

> 原文：[`towardsdatascience.com/how-to-make-cyberpunk-dark-mode-data-visualizations-in-python-b28f82386e75`](https://towardsdatascience.com/how-to-make-cyberpunk-dark-mode-data-visualizations-in-python-b28f82386e75)

我一直喜欢图表上有深色背景和霓虹线条，因为它们的美学，以及它们对某些视力障碍的改善的可访问性——在这篇文章中，我们将讨论如何在 Python 中创建一些非常酷且美观的赛博朋克风格图表。

（ps. 向我的早期分析经理致敬，他说我的图表很丑，不专业——你可能会讨厌这篇文章！👋）

![由我创建的图像，使用 DALL-E](img/86fbda8539f82fed0f535cebe26f22ea.png)

由我使用 DALL-E 创建的图像。

在 Chime，我的朋友 Maia Bittner 和我曾使用 Google Sheets 和 Excel 创建类似这样的图表，通过手动选择所有霓虹色来使我们的数据引人注目且吸引人。使用这种方法，您也可以轻松地在 Python 中生成它们！

现在，让我们看看如何使用 Palmer Penguins 数据集创建一些酷炫的赛博朋克风格霓虹数据可视化，您可以通过在 Python 笔记本中安装`palmerpenguins`直接访问该数据集。

> 💫 mplcyberpunk，一个在 matplotlib 之上创建“赛博朋克”风格图表的*"Python 包，只需额外 3 行代码。"*

首先，在继续之前，请确保安装我们将在本教程中需要的包，并按如下方式加载 penguins 数据集：

```py
pip install palmerpenguins
pip install mplcyberpunk
```

```py
from palmerpenguins import load_penguins
import matplotlib.pyplot as plt
import mplcyberpunk

# Load the penguin dataset
penguins = load_penguins()
```

现在，我们已经准备好将赛博朋克融入我们的图表中，这个包最适合与折线图一起使用，所以让我们看看不同企鹅物种的身体质量分布情况。

![由作者创建的图像。以下代码用于生成此数据可视化：](img/6635049d5aeb39af40d8e63a17a31766.png)

由作者创建的图像。以下代码用于生成此数据可视化：

```py
# Create the plot with the cyberpunk style
plt.style.use("cyberpunk")
fig, ax = plt.subplots(figsize=(10, 6))

# Define the colors for each species
species_colors = {
    'Adelie': 'cyan',
    'Chinstrap': 'magenta',
    'Gentoo': 'yellow'
}

# Plot KDE for body mass by species
for species in penguins['species'].unique():
    subset = penguins[penguins['species'] == species]
    sns.kdeplot(subset['body_mass_g'], ax=ax, lw=3, color=species_colors[species])

# Enhance with cyberpunk style
mplcyberpunk.add_glow_effects()

# Manually create legend handles and labels
handles = [plt.Line2D([], [], color=species_colors[species], label=species, linewidth=3) for species in penguins['species'].unique()]

# Create the legend
ax.legend(handles=handles, title='Species')
legend = ax.get_legend()
plt.setp(legend.get_texts(), color='white')

# Set the title and labels
ax.set_title('Body Mass Distribution by Species')
ax.set_xlabel('Body Mass (g)')
ax.set_ylabel('Density')
plt.show()
```

另一个如何在想要可视化时间序列数据的情况下创建独特且引人注目的赛博朋克风格图表的例子（使用虚拟数据创建的图表）——这个包中可用的发光效果特别适合时间序列和百分比变化图表：

![由作者创建的图像。](img/3cacb9aa936a1ef6cd789921c24a0e15.png)

由作者创建的图像。

* * *

Cyberpunk 包最适合与折线图一起使用，但这里有一个例子说明我们可以如何使用它来在散点图中可视化企鹅统计数据的相关性，这仍然看起来相当酷！

![由作者创建的图像。以下代码用于生成此数据可视化：](img/a1e066f4f20a737ed979a978bb64acb4.png)

由作者创建的图像。以下代码用于生成此数据可视化：

```py
# Create the plot with the cyberpunk style
plt.style.use('cyberpunk')
fig, ax = plt.subplots(figsize=(8, 6))
scatter = ax.scatter(penguins['flipper_length_mm'], penguins['body_mass_g'], s=30,
                     c=penguins['island'].astype('category').cat.codes, cmap='cool')

# Enhance the plot with cyberpunk style glow effect
mplcyberpunk.make_scatter_glow(ax)

# Set the title and labels
ax.set_title("Penguin Stats- Flipper Length vs Body Mass By Island")
ax.set_xlabel("Flipper Length (mm)")
ax.set_ylabel("Body Mass (g)")
plt.show()
```

* * *

总结来说，这个包是您 Python 数据可视化工具箱的一个很好的补充，可以提升那些无聊加基本的 matplotlib 图表。作为数据科学家和分析员，我们工作的一部分是吸引我们的观众，而创建引人注目的图表是其中一种方式。如果您尝试了这个，我很乐意听听您的反馈！如果您愿意尝试，请告诉我✨

向这个包的创建者 Dominik Haitz 致以崇高的敬意。您可以在 GitHub 上找到他的作品！👇

> [**GitHub – dhaitz/mplcyberpunk: "Cyberpunk 风格"的 matplotlib 图表**](https://github.com/dhaitz/mplcyberpunk)

* * *

如果您喜欢数据+AI，请查看我的其他故事！👇

感谢阅读。

> [**SQL 精通：数据专业人士的高级技巧**](https://towardsdatascience.com/sql-mastery-advanced-techniques-for-data-professionals-2400c0129c3a)
