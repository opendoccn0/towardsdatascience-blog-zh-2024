# 欧盟地平线 H2020 资助资金去向何方？

> 原文：[`towardsdatascience.com/where-do-eu-horizon-h2020-fundings-go-79f31b59af7d`](https://towardsdatascience.com/where-do-eu-horizon-h2020-fundings-go-79f31b59af7d)

![](img/d0090213ff3236d050f2b9bc900842d6.png)

*所有图像均由作者创建。*

[地平线 2020](https://research-and-innovation.ec.europa.eu/funding/funding-opportunities/funding-programmes-and-open-calls/horizon-2020_en) 是欧盟从 2014 年至 2020 年的研究和创新资助计划，预算近 800 亿欧元，在大陆上以各种规模资助研究项目，涵盖从人类学到粒子物理学的各个主题。由于这些补助金通常资助国际研究，许多补助金都授予了合作方的联合努力。

在这篇文章中，我旨在探索关于 H2020 发布的丰富数据集的一些基本横截面，以简要概述这些欧盟资助的资金块是如何分布在这数千个行动者和数百个研究主题中的。为此，我将使用 [CORDIS](https://cordis.europa.eu/projects) 分享的数据。这些数据集，[由欧盟拥有](https://cordis.europa.eu/about/legal/en)，在 [Creative Commons Attribution 4.0 国际 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) 许可下授权，为任何对探索性数据科学或欧盟资助（或两者都是）感兴趣的人提供了一个绝佳的游乐场。

在这篇文章中，我首先进行探索性分析步骤，以捕捉数据集的主要趋势，例如最资助的主题和机构。然后，我展示了一种快速使用 Python 创建交互式地图可视化的方法，突出资助组织的空间和资金分布。虽然此地图将每个组织显示为一个独立实体，但欧盟资助计划高度建立在合作之上。因此，在本文的最后部分，我将构建并可视化资助实体的合作网络。

此外，这项分析旨在突出使用数据科学的不同分支来分析大规模政策结果的可能性，并建议在制定更好的未来政策和监测机制时纳入数据驱动措施。

## 1. 下载并解析数据

虽然 CORDIS 网站列出了超过 20 个不同的 [数据](https://data.europa.eu/data/datasets/cordish2020projects?locale=en) 文件，但我将只关注这里的部分。

包含一般 H2020 项目信息，例如包括参与组织和基于欧洲科学词汇（EuroSciVoc）分类的项目主题。

首先，让我们解析存储在 *organization.csv* 文件中的所有项目信息表：

```py
import pandas as pd

root = 'csv'

df_org = pd.read_csv(root + '/' + 'organization.csv', sep = ';', on_bad_lines='skip')
print('Number of records: ', len(df_org))
print('Number of organisations: ', len(set(df_org.organisationID)))
print('Number of projects: ', len(set(df_org.projectID)))
print(df_org.keys())
df_org = df_org[['projectID', 'projectAcronym', 'organisationID', 'name', 'city', 'country', 'geolocation', 'totalCost']]
df_org.head(3)
```

此代码块的输出：

![](img/196151275b30d7bd0e562022e4007412.png)

这个表格告诉我们，大约有 42k 个组织运行了超过 35k 个项目。178k 条记录的总数暗示着许多项目是由多方共同执行的，这表明可能存在一个潜在的网络。

此外，为了简化后续的分析步骤，我决定过滤这个表格的特征列，只保留了项目 ID 及其缩写，组织的 ID 和名称，它们所在的城市和国家，以及它们用经纬度坐标表示的地理位置，以及该组织在总项目中的总成本。

现在我们来看看包含每个项目主题统一科学分类的表格 – *euroSciVoc.csv*

```py
df_theme = pd.read_csv(root + '/' + 'euroSciVoc.csv', sep = ';', on_bad_lines='skip')
print('Number of records: ', len(df_theme))
print('Number of topic titles: ', len(set(df_theme.euroSciVocTitle)))
print('Number of projects: ', len(set(df_theme.projectID)))
df_theme.head(3)
```

这个代码块输出的结果：

![](img/eec7923c6da9e77968382008a708056a.png)

这个代码块输出的结果清楚地告诉我们，超过 10 万个项目被总共 1009 个不同的科学领域分类（*euroSciVocTitle*）标记。

## 2. 简单统计学

**顶级组织**

现在，让我们看看一些基本的统计数据，并创建这个数据集的各种顶级列表。首先，看看获得最多资助的机构和它们参与的独特项目数量：

```py
from collections import Counter

Counter(df_org[['projectID', 'name']].drop_duplicates().name).most_common(10)
```

这个代码块输出的结果，显示了机构的名称和频率：

![](img/2b620bcdde1710063e465bd24a949238.png)

**预算**

让我们检查分配的总资金量 – 注意，我们需要稍微清理一下 totalCost 列。

```py
def clean_cost(x):
    if type(x) is str:
        return float(x.replace(',', '.'))
    else:
        return x

df_org['totalCostClean'] = df_org['totalCost'].apply(lambda x: clean_cost(x))
df_org.head(3)
```

![](img/4188dad170760ad7befd5772895b59bb.png)

总计的 totalCost 似乎与官方的 80 亿以上声明相符：

```py
df_org['totalCostClean'].sum() / 10**9
```

这给出了 85.7 的结果，以十亿欧元为单位。

现在计算每个组织收到的总资金量：

```py
df_sum = df_org[['projectID', 'name', 'totalCostClean']].groupby(by = 'name').sum().sort_values(by = 'projectID', ascending = False)
df_sum.head(30)
```

![](img/5ee294b6237b529dfc7cf1f4e4fb35ee.png)

从这个表格中，我们还可以计算出法国国家科学研究中心（CENTRE NATIONAL DE LA RECHERCHE SCIENTIFIQUE CNRS）是唯一一个获得超过 10 亿欧元资金的机构，而威尼斯大学（UNIVERSITA CA’ FOSCARI VENEZIA）排名第 30，是获得最高资助机构中第一个获得不到 1000 万欧元的机构。

为了理解资金分配的扭曲程度，让我们计算一些额外的统计数据：

```py
print('Number of unique project fundings: ', len(df_sum))
print('Number of projects above EUR 1B:   ', len(df_sum[df_sum.totalCostClean>10**9]))
print('Number of projects above EUR 100M: ', len(df_sum[df_sum.totalCostClean>10**8]))
print('Number of projects above EUR 10M:  ', len(df_sum[df_sum.totalCostClean>10**7]))
print('Number of projects above EUR 1M:   ', len(df_sum[df_sum.totalCostClean>10**6]))
print('Number of projects between EUR 100k-1M:   ', len(df_sum[(df_sum.totalCostClean>10**5) | (df_sum.totalCostClean<10**6)]))
print('Number of projects below EUR 100k:   ', len(df_sum[df_sum.totalCostClean<10**5]))
```

这个代码块输出的结果：

![](img/677bf41573a496a18a9d53648ad568ff.png)

这个总结统计告诉我们，几乎没有极端高度资助的机构，而主体位于 100k-1M 之间，有近 13k 个机构的总资助量低于 100k。让我们也看看帕累托原则在这里是如何起作用的：

```py
print(df_sum[df_sum.totalCostClean>10**7].totalCostClean.sum()/10**9)
print(df_sum[df_sum.totalCostClean>10**6].totalCostClean.sum()/10**9)
```

这个代码块输出的结果：

![](img/3b092df2ac5b5d98c8a80d02af63b1ee.png)

这两个数字告诉我们，55%的总资金量流向了得分超过 1000 万欧元的组织，而整个 80 亿以上的资金中有 77%流向了得分超过 100 万欧元的组织。

**热门话题**

现在我们来看看哪些主题出现频率最高，同时也是获得最多资金的主题。出现频率最高的主题与以下项目数量相关：

```py
Counter(df_theme.euroSciVocTitle).most_common(10)
```

![图片](img/426048357f4098054cfe22c6efb7257c.png)

```py
df_project_funding = df_org[['projectID', 'totalCostClean']].groupby(by = 'projectID').sum()
df_theme.merge(df_project_funding, left_on = 'projectID', 
               right_index = True)[['euroSciVocTitle', 'totalCostClean']].groupby(
                by = 'euroSciVocTitle').sum().sort_values(by = 'totalCostClean', ascending = False).head(10) 
```

输出结果：

![图片](img/b811785aa960d3d3b395cc569e60074e.png)

总之，这张表显示，大部分资金投入了各种感官资源，而且总的来说，可再生能源和可持续性似乎是一个主要焦点。有趣的是，可能为了能够管理这么多困难的项目，管理活动似乎也位居榜首。

主题和组织

在探索性部分的最后部分，我为每个组织创建了主题配置文件：

```py
df_org_theme = df_org[['projectID', 'name']].merge(df_theme[['projectID', 'euroSciVocTitle']], left_on = 'projectID', right_on = 'projectID')
df_org_theme = df_org_theme.drop_duplicates()
org_theme_profile = df_org_theme.groupby(by = 'name').agg(list).to_dict()['euroSciVocTitle']
```

现在将最频繁的主题标签附加到每个组织 – 如果最频繁的标签数量相等，则随机选择：

```py
org_theme = {o : Counter(profile).most_common() for o, profile in org_theme_profile.items() }
org_theme
```

输出结果：

![图片](img/5a111f1c341adcd44cb6a2af03f33401.png)

虽然我希望得到干净的主题配置文件，但这些计数器反而显示了每个组织主题的随机分布，所以目前我将保持原样。

## 3. 空间维度

**静态地图视图**

在进行了一些总结统计之后，我想展示一个交互式地图，以可视化所有资助机构。此外，为了关注关键资助方并减少噪声，从现在起，我将专注于至少获得 100 万欧元总资助的组织。

```py
import geopandas as gpd
from shapely.geometry import Point

# let's get dictionaries containing the total funding and the geolocation of each organization
org_cost = df_org[['projectID', 'name', 'totalCostClean']].groupby(by = 'name').sum().sort_values(by = 'projectID', ascending = False).to_dict()['totalCostClean']
org_loc = df_org.set_index('name').to_dict()['geolocation']

# now transform the df_org table into a geodataframe and add the total funding for each entity
df_org_filt = df_org[df_org.totalCostClean>10**6]
gdf = df_org_filt[['name', 'geolocation']].drop_duplicates()
gdf[['latitude', 'longitude']] = gdf['geolocation'].str.split(',', expand=True)

gdf['latitude'] = pd.to_numeric(gdf['latitude'])
gdf['longitude'] = pd.to_numeric(gdf['longitude'])
geometry = [Point(xy) for xy in zip(gdf['longitude'], gdf['latitude'])]

gdf = gpd.GeoDataFrame(gdf, geometry=geometry)
gdf['totalCostClean'] = gdf.name.map(org_cost)

gdf.crs = 'EPSG:4326'
gdf = gdf[['name', 'totalCostClean', 'geometry']]
gdf = gdf[gdf.totalCostClean>10**6]

print(len(gdf))
gdf.head(3)
```

此单元格的输出结果：

![图片](img/6f16c2c5990f9ba336a5070939c67df3.png)

首先使用 Matplotlib 进行简单的绘图：

```py
f, ax = plt.subplots(1,1,figsize=(15,15))
gdf.plot( ax=ax, alpha = 0.1, markersize = 6)
ax.set_xlim([-40,50])
ax.set_ylim([22,70])
```

![图片](img/c1114dae6aff132fd3e8c9fc82961054.png)

看起来有些实体的位置位于欧洲大陆之外，所以我手动设置了 x 和 y 范围以获得更好的视角。现在，仍然使用 Matplotlib，我根据它们获得的总资助金额对点进行着色，使用对数刻度。

```py
from matplotlib.colors import LogNorm

f, ax = plt.subplots(1,1,figsize=(15,8))
gdf.plot(column = 'totalCostClean', ax=ax, alpha = 0.7, markersize = 10, cmap = 'RdYlGn_r', norm=LogNorm())
ax.set_xlim([-30,45])
cbar = plt.colorbar(ax.collections[0], ax=ax, orientation='vertical')
cbar.set_label('Value')
ax.set_ylim([28,71])
ax.axis('off')
```

此单元格的输出结果：

![图片](img/9d2a4c710a64e1d396e6f7278d740087.png)

**交互式地图视图**

这很好，但我们仍然无法真正看到细节。让我们使用 Folium 构建一个交互式版本，其中每个标记对应一个资助实体，并标注其名称和收到的总资助金额，以欧元百万为单位。

```py
import folium
import branca.colormap as cm 
import math 

# Create a Stamen Toner Background map centered at the world's approximate center
m = folium.Map(location=[47.450, 6.268], zoom_start=5, tiles='Cartodbdark_matter', zoomControl=False)

# Create a colormap based on the years with 'inferno' colormap
min_val = gdf['totalCostClean'].min()
max_val = gdf['totalCostClean'].max()

# Define a custom colormap using 'inferno' from Matplotlib
cmap = plt.get_cmap('inferno')

# Calculate color for each year within the range
def get_color(val):
    normed_val = (val - min_val) / (max_val - max_val)
    return plt.cm.colors.rgb2hex(cmap(normed_val))

# Iterate through the GeoDataFrame and add circle markers with radius based on mass
for index, row in gdf.iterrows():

    try:

        lat, lon = row['geometry'].y, row['geometry'].x
        val = row['totalCostClean']
        radius = 2 + math.sqrt(val / 10**6 )
        val2 = val/10**6
        val2 = str(round(val2, 2)) + 'M'
        name = row['name']
        name = ' '.join([n.title() for n in name.split(' ')])

        # Get the color based on the year using the custom colormap
        color = get_color(val)

        folium.CircleMarker(
            location=[lat, lon],
            radius=radius,
            color='none',  # Transparent line boundary
            fill=True,
            fill_color=color,
            fill_opacity=0.4,  # Lower fill opacity
            tooltip=f'Total funding: {val2} nn name: {name}'
        ).add_to(m)

    except:
        pass

m.save("map.html")  
m
```

当前的代码块将交互式地图输出到文件 map.html 中，以下是一个静态视图，展示了欧洲各地的资助实体：

![图片](img/40bca2b97e157e3b5e31f62d0b5b77a9.png)

## 4. 绘制组织网络图

合作统计

首先，筛选出那些获得超过 100 万欧元总资助的 5000 多个组织。然后，我将每个组织的项目列表（按项目 ID）附加到每个组织，以捕捉它们项目参与的完整配置文件。

然后，我定义了组织的网络如下。每个组织由一个节点表示，如果两个节点属于同一个项目，则它们之间有链接。因此，它们共享的项目越多，它们的连接就越强，其权重由共享项目的总数来衡量。

首先，创建一个合作列表：

```py
df_org_filt = df_org[df_org.totalCostClean>10**6]
df_org_g = df_org_filt.groupby(by = 'projectID').agg(list)[['name']]
collaborations = df_org_g.name.to_list()
collaborations[0:10]
```

结果：

![图片](img/9ec18a6a9333e850389f238c1269a472.png)

变量 *collaborations* 包含每个项目中参与者的列表。让我们快速查看项目规模分布，以参与组织的数量来衡量：

```py
collaboration_sizes = [len(c) for c in collaborations]
f, ax = plt.subplots(1,1,figsize=(6,4))
ax.hist(collaboration_sizes)
ax.set_yscale('log')
ax.set_xlabel('Size of collaboration')
ax.set_xlabel('Number of projects')
print(np.mean(collaboration_sizes))
print(np.median(collaboration_sizes))
print(np.max(collaboration_sizes))
print(len([c for c in collaboration_sizes if c == 1]) / len(collaboration_sizes))
```

输出统计信息和直方图：

![图片](img/6dc29df2b5c9d430983dcbe789abc4f0.png)![](img/6dc29df2b5c9d430983dcbe789abc4f0.png)

**构建图表**

基于这个快速直方图和底层数据，我们可以看到 84% 的项目只包含一个合作伙伴。*注意* – 这些是至少获得 100 万欧元资助的合作伙伴，这意味着有 16% 的项目有多个合作伙伴，无论是 2 个还是超过 50 个，他们至少获得了一百万欧元的资助。这听起来相当令人印象深刻，那么让我们看看这些合作伙伴有多少连接：

```py
edges = {}

for collaborators in collaborations:    
    if len(collaborators)>1:
        for idx, c1 in enumerate(collaborators):
            for c2 in collaborators[idx+1:]:
                if c1 != c2:
                    edge = 't'.join(sorted([c1, c2]))
                    if edge not in edges:
                        edges[edge] = 1
                    else:
                        edges[edge] += 1

len(edges) 
```

运行此代码块应产生 25216 条边。现在将这些 25k+ 边转换为 NetworkX 图对象：

```py
import networkx as nx

G = nx.Graph()

for edge, weight in edges.items():
    e1, e2 = edge.split('t')
    G.add_edge(e1, e2, weight = weight)

G.number_of_edges(), G.number_of_nodes()
```

在这里，我们得到了一个由 H2020 资助实体组成的网络，包含 3290 个节点和 25217 条连接它们的链接。使用接下来的两行，我试图使用 Matplotlib 来查看网络；然而，它运行了很长时间，看起来很糟糕，所以我决定将图表导出为 [Gephi](https://gephi.org) 格式，并使用该工具创建最终的可视化。

```py
f, ax = plt.subplots(1,1,figsize=(15,15))
nx.draw(G)
```

保存图表：

```py
nx.write_gexf(G, 'h2020.gexf')
```

一旦在 Gephi 中使用力布局可视化，我首先根据组织的国家为每个节点着色。如下所示，尽管图中节点簇清晰可见，但着色模式几乎完全随机。

![图片](img/f230bffea70706fac2c44338a4c52370.png)

因此，我决定运行一个模块度发现算法，该算法将节点分组到社区中 – 每个社区的定义是基于成员节点（在社区内）之间链接数量更多，而不是指向社区外部的链接数量。因此，每个社区代表紧密连接的节点簇。

![图片](img/fe2be75c5caa32b4a77cd37fbc3d9b07.png)

虽然当前分析旨在探索这个 H2020 数据集的基本情况，但进一步的研究可能旨在阐明将某些节点分组到社区中的原因和特征，以及这可能对政策和资金产生的影响。
