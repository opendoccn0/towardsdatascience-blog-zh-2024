# RCTs 中的空间挑战

> 原文：[`towardsdatascience.com/spatial-challenges-in-rcts-4a4d9ada5c59`](https://towardsdatascience.com/spatial-challenges-in-rcts-4a4d9ada5c59)

* * *

随机对照试验（RCTs）是研究因果关系和确定新治疗、干预措施和政策影响或有效性的标准方法。然而，其结果的可信度和适用性可能受到空间因素的影响（即与实施研究的地域背景相关的特征）。理解和解决这些空间问题，尤其是在现实世界应用治疗时，对于防止和减轻潜在扭曲和偏差至关重要。但究竟什么是这些空间因素，它们如何扭曲 RCT 的结果？更重要的是，研究人员如何有效地管理这些空间引起的变异，以保持其研究的完整性？

## 为什么空间因素很重要？

当我在 RCT（随机对照试验）的背景下提到空间因素时，我的意思是地理元素通常在这些研究中发挥作用，如果不考虑这些因素，可能会导致严重的误解释。这些因素可以包括地理位置的气候、人口密度、文化习俗、卫生基础设施，甚至社会经济条件。

空间异质性可能导致不同地区 RCT（随机对照试验）结果出现显著差异，这些差异并非纯粹归因于正在研究的治疗。这些差异带来了挑战，例如，在将研究结果推广到不同环境时。

让我们想象一种药物 *X* 在温带气候下效果良好，但由于疾病传播模式、药物储存条件或人群中的遗传差异，在热带气候下可能产生不同的效果。

在这种情况下，如果未考虑区域因素，("真实")结果可能会被掩盖。因此，药物 *X* 将在所有地区被错误地推荐，甚至直接威胁到热带地区人们的生命。

现在想象这是你的责任……这让你感觉如何？你认为空间因素重要吗？好吧，越来越清楚的是，RCTs 可能会产生不适用于所有情况的结果，导致无效或次优的建议。

解决空间因素确保研究人员的研究发现可以有效地转化为适应不同环境和人口特征的实用建议或政策。这揭示了设计尽可能具有代表性、包容性的研究的相关性，以适应这些因素引入的变异性。

空间因素可以通过多种方式影响 RCTs。例如：

+   *传染效应* => 治疗效应会溢出到附近的对照组或单位。这被称为空间传染或干扰，可能发生在对照组的个体与受影响组的个体互动或密切接触时。让我们模拟一下！

假设我们必须评估在特定平方区域内随时间实施程序*Z*的情况。我们预先定义了对照组和治疗组，治疗组最初主要位于网格的右下角四分之一。

这种设置使我们能够可视化在程序*Z*期间治疗组如何累积影响相邻单位（即，偶尔会有从治疗到未治疗单位的“波”干扰效应）。

为了简化，这里传染效应纯粹由治疗邻居的数量决定。如果是这样，我们可以模拟多种场景，例如，考虑后续波次中动态传染概率，其中传播概率（正向）取决于预定的受影响邻近细胞数量。

以下 Python 脚本基于您方便更改的任意参数（例如，颜色、网格大小、路径名、概率、种子）模拟传染的进展。要运行此脚本，您必须能够访问 numpy 和 matplotlib 库。

```py
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.colors as mcolors

def plot_grid(grid, title, filename):
    # Define custom colormap
    cmap = mcolors.ListedColormap(['#1f77b4', '#ff8000', '#ffb266'])
    bounds = [0, 0.5, 1.5, 2]
    norm = mcolors.BoundaryNorm(bounds, cmap.N)

    # Plotting
    plt.figure(figsize=(8, 5))
    plt.imshow(grid, cmap=cmap, norm=norm)
    plt.colorbar(ticks=[0, 1, 2], label='Group', 
                 format=plt.FuncFormatter(lambda val, loc: ['Control', 'Treatment', 'Interference'][loc]))
    plt.title(title)
    plt.grid(False)
    plt.savefig(filename)
    plt.close()

# Apply contagion based on neighboring treatment
def apply_contagion(grid, base_probability=0.3):
    new_grid = grid.copy()
    grid_size = grid.shape[0]
    for x in range(grid_size):
        for y in range(grid_size):
            # Adjust probability based on the number of contagion effect neighbors
            affected_neighbors = 0
            for dx in [-1, 0, 1]:
                for dy in [-1, 0, 1]:
                    if dx == 0 and dy == 0:
                        continue
                    nx, ny = x + dx, y + dy
                    if 0 &lt;= nx &lt; grid_size and 0 &lt;= ny &lt; grid_size and grid[nx, ny] == 2:
                        affected_neighbors += 1
            contagion_probability = base_probability + 0.05 * affected_neighbors

            # Apply contagion if the cell is initially untreated
            if grid[x, y] == 0:
                for dx in [-1, 0, 1]:
                    for dy in [-1, 0, 1]:
                        if dx == 0 and dy == 0:
                            continue
                        nx, ny = x + dx, y + dy
                        if 0 &lt;= nx &lt; grid_size and 0 &lt;= ny &lt; grid_size and grid[nx, ny] &gt; 0:
                            if np.random.rand() &lt; contagion_probability:
                                new_grid[x, y] = 2  # Mark as contagion effect
                                break
    return new_grid

def calculate_percentages(grid):
    total_cells = grid.size
    control_count = np.sum(grid == 0)
    treatment_count = np.sum(grid == 1)
    contagion_count = np.sum(grid == 2)
    return (control_count / total_cells * 100, treatment_count / total_cells * 100, contagion_count / total_cells * 100)

# Parameters
grid_size = 40
np.random.seed(0)

# Initialize the grid with treatment concentrated in the bottom-right quarter
initial_grid = np.zeros((grid_size, grid_size), dtype=int)
for x in range(grid_size):
    for y in range(grid_size):
        if x &gt;= grid_size // 2 and y &gt;= grid_size // 2:
            initial_grid[x, y] = np.random.choice([0, 1], p=[0.3, 0.7])  # Higher probability of treatment in the bottom-right
        else:
            initial_grid[x, y] = np.random.choice([0, 1], p=[0.9, 0.1])  # Mostly control in other areas

# Calculate percentages for the initial setup
control_percent, treatment_percent, contagion_percent = calculate_percentages(initial_grid)
print(f'Initial Setup: Control: {control_percent:.2f}%, Treatment: {treatment_percent:.2f}%, Interference: {contagion_percent:.2f}%')

# Generate initial setup image
plot_grid(initial_grid, 'Initial Setup: No Interference', '/Pathname/1initial_setup.png')

# First contagion wave
first_wave = apply_contagion(initial_grid, base_probability=0.3)
control_percent, treatment_percent, contagion_percent = calculate_percentages(first_wave)
print(f'First Wave: Control: {control_percent:.2f}%, Treatment: {treatment_percent:.2f}%, Interference: {contagion_percent:.2f}%')
plot_grid(first_wave, 'Outcome: First Contagion Wave', '/Pathname/2first_wave.png')

# Second contagion wave from the result of the first wave
second_wave = apply_contagion(first_wave, base_probability=0.3)
control_percent, treatment_percent, contagion_percent = calculate_percentages(second_wave)
print(f'Second Wave: Control: {control_percent:.2f}%, Treatment: {treatment_percent:.2f}%, Interference: {contagion_percent:.2f}%')
plot_grid(second_wave, 'Outcome: Second Contagion Wave', '/Pathname/3second_wave.png')

# Third contagion wave from the result of the second wave
third_wave = apply_contagion(second_wave, base_probability=0.3)
control_percent, treatment_percent, contagion_percent = calculate_percentages(third_wave)
print(f'Third Wave: Control: {control_percent:.2f}%, Treatment: {treatment_percent:.2f}%, Interference: {contagion_percent:.2f}%')
plot_grid(third_wave, 'Outcome: Third Contagion Wave', '/Pathname/4third_wave.png')
```

下面是我代码的输出。如您所注意到的，如果不纠正或考虑，实施程序*Z*的传染效应可能会导致随着时间的推移治疗范围更广泛。

![传染效应：我 Python 脚本的输出。](img/c9a07cbfb1fb0324a0c44baae7dc1144.png)

传染效应：我 Python 脚本的输出。

在初始设置中，对照组占面积的 73.6%，而治疗组则是剩余部分。

在传染的第一波中，对照组的干扰率为 22.4%。

在第二波中，该数字增加到 50.9%。

模拟结束时，几乎整个对照组都受到了治疗的影响：总面积的 67.3%发生了空间传染，对照组的面积减少到仅占 6.3%。

+   *治疗效应异质性* => 根据位置的不同，经济和社会环境的变化也可能改变相同干预措施的结果。

例如，考虑一项 RCT 研究，研究新农业技术对作物产量的影响。如果这项技术在随机选择的村庄实施，研究人员必须考虑土壤质量、气候条件和市场邻近性。这些变量可能在空间上有所不同，并影响技术的有效性，忽略它们可能导致对技术总体有效性的错误推断。

+   *外部有效性* => RCT 结果可能对其实施的具体位置敏感。这是对 RCT 方法最传统的批评之一。在这种情况下，结果推广到其他环境的能力有限，尤其是如果假设这些位置不是随机选择的。

## 在 RCT 中解决空间问题

到目前为止，您可能对我们的处理这些空间因素以避免推断偏差或因果误解的常见方法有疑问。

一些常见的技术包括：

+   *分层（地理）随机化* => 在随机分配处理之前，根据地理特征对样本进行分层。这种地理随机化减轻了空间自相关性的存在。它有助于我们最小化可能由于空间因素的分布不均而产生的偏差，从而确保每个层在处理组和对照组（即处理组和对照组在不同空间环境中“均匀”分布）中都有良好的代表性。

为了更好地理解，我邀请您查看我之前关于地理数据分析中空间交叉验证和合成控制与空间分析的几篇帖子。

> [**地理数据分析中的空间交叉验证**](https://medium.com/data-and-beyond/spatial-cross-validation-in-geographic-data-analysis-1579090dedf5)
> 
> [**合成控制和空间分析：因果和政策洞察**](https://medium.com/data-and-beyond/synthetic-control-and-spatial-analysis-insights-for-causality-and-policy-4a5a39d49c42)

以下 Python 脚本展示了地理随机化的一个示例。您可以根据需要更改平均收入、颜色、纬度、经度、人口密度和种子等参数。要运行此脚本，您必须能够访问 pandas、numpy 和 matplotlib 库。

```py
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Simulate data for 200 villages
np.random.seed(232)
data = {
    'village_id': range(1, 201),
    'latitude': np.random.uniform(-10, 10, 200),
    'longitude': np.random.uniform(-10, 10, 200),
    'average_income': np.random.uniform(1000, 5000, 200),
    'population_density': np.random.uniform(50, 500, 200)
}

# Create a DataFrame
villages = pd.DataFrame(data)

# Stratify villages into groups based on income and density quantiles
villages['income_strata'] = pd.qcut(villages['average_income'], 4, labels=False)
villages['density_strata'] = pd.qcut(villages['population_density'], 4, labels=False)

# Combine strata into a single stratification key
villages['strata'] = villages['income_strata'].astype(str) + villages['density_strata'].astype(str)

# Assign treatment randomly within each stratum
def assign_treatment(group):
    group['treatment'] = np.random.binomial(1, 0.5, size=len(group))  # 50% probability
    return group

villages = villages.groupby('strata').apply(assign_treatment)

# Plotting the villages with treatment assignment
plt.figure(figsize=(10, 6))
for _, row in villages.iterrows():
    color = 'blue' if row['treatment'] == 1 else 'red'
    marker = '^' if row['treatment'] == 1 else 'o'
    plt.scatter(row['longitude'], row['latitude'], color=color, marker=marker, s=50)
plt.title('Geographic Distribution of Villages by Treatment Assignment')
plt.xlabel('Longitude')
plt.ylabel('Latitude')
plt.grid(True)
plt.legend(['Treatment', 'Control'], loc='upper right')
plt.show()
```

下面是此代码的输出。

![地理随机化：我的 Python 脚本的输出。](img/388ed73a8836734abb6e8e7d1055cf5c.png)

地理随机化：我的 Python 脚本的输出。

+   *空间计量经济学方法* => 结合空间计量经济学技术，以考虑空间自相关性。特别是，我们可以使用空间滞后模型（SLMs）或空间误差模型（SEMs）来调整邻近单元或群体的影响。如果您还没有这样做，我邀请您阅读我之前关于使用 SEM 解决空间依赖性的帖子。

> [**解决空间依赖性**](https://towardsdatascience.com/addressing-spatial-dependencies-674c6d670071)

+   *聚类随机化* => 重点关注随机化群体，如社区、学校、村庄和地区，而不是个人。当存在个体层面的治疗组和未治疗组之间空间传播的风险，且干预措施旨在产生社区范围内的效果时，这种方法很有用。例如，如果个人可能相互影响，随机化整个集群可能将干预措施控制在可控的边界内，并减少干扰的可能性。

+   *调整空间异质性* => 使用多级建模或地理加权回归（GWR）等统计技术进行子组分析，以检验效果在不同地理环境中的变化情况。这可能会使我们更深入地了解随机对照试验结果的决定因素，并略微减少对外部有效性的担忧。

+   *地理信息系统（GIS）和空间分析* => 可视化和定量分析治疗效果的地域分布。在这种情况下，可以预先绘制研究区域的位置，并分析空间数据以简化模式的预识别，潜在的偏差和异常，这些都可能影响研究结果。我现在邀请您阅读另一篇文章，但这次是与空间分析中的五个关键技术相关。

> [**空间分析中的五个关键技术**](https://medium.com/data-and-beyond/five-key-techniques-in-spatial-analysis-676bfd9199c6)

## 一个真实案例：南非的“Thibela TB”试验

让我们用一个具有实际影响的例子来说明。这项试验是一个大规模的随机对照试验，旨在评估 2006 年至 2011 年期间南非金矿工中结核病（TB）发病率降低的社区范围异烟肼预防治疗（IPT）的效果（详情请参阅 Fielding 等，2011 年[Fielding et al., 2011](https://pubmed.ncbi.nlm.nih.gov/21193066/)和[Aurum 研究所](https://auruminstitute.org/affiliates/thibela-study#:~:text=The%20Thibela%20TB%20study%20was,those%20with%20HIV%2FAIDS%20or))。

在这里，空间因素包括地理、环境和社会经济。这些矿山以其高结核病发病率而闻名，这些发病率因拥挤的工作和生活环境以及高水平的二氧化硅粉尘暴露而加剧。在人口密集的矿山中的传播动力学可能会影响 IPT 干预的效果，需要在这些地方与人口较少的环境相比采取不同的策略。

在特定地区也存在高的人类免疫缺陷病毒（HIV）流行率。IPT 在预防 HIV 阳性个体中的结核病方面非常有效，但不幸的是，其效果并没有像预期的那样显著降低社区（矿山）层面的结核病发病率。

此外，随机对照试验（RCT）在不同的矿山和具有不同环境条件和医疗基础设施的集群中实施，所有这些都可能影响试验的结果。

然而，研究人员在解决一些空间问题时继续前进。如何？他们增加了对结核病发病率的监控，并追踪其在矿井内外的传播。他们还采用了聚类随机设计，其中采矿区域（或区域组）而不是个人被随机分配到控制组或治疗组。最后，他们根据矿井、HIV 状态和以前的结核病史对数据进行分层，以获得更好的理解并调整 IPT 在不同群体中的变量效应。

## 在最后...

空间因素确实可以显著影响 RCTs 的结果和解释。

在随机对照试验（RCTs）中承认并有效管理空间依赖性和地理变量对于发展稳健的推断和可靠的分析至关重要。这在将 RCT 发现转化为政策建议时尤其相关。

随着世界的日益互联互通，在研究中考虑空间因素的重要性只会增加，这加强了进行深思熟虑、精心设计的 RCTs 的需求，这些 RCTs 要考虑到我们生活的复杂世界。

* * *

*如果您抽出时间阅读这篇帖子并认为它有用，请与您的同行分享。您可以通过评论和/或联系我告诉我您的想法。不要犹豫，[联系我](https://[www.leonardojmaldonado.com](https://www.leonardojmaldonado.com/home)/contact)或直接在[LinkedIn](https://www.linkedin.com/in/leonardojmaldonado/)上打招呼。我的 X（以前是 Twitter）是[@ljmaldon](https://twitter.com/ljmaldon)。我的个人网站是 www.leonardojmaldonado.com*
