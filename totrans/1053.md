# 通过数据视角看夏季奥运会

> 原文：[`towardsdatascience.com/summer-olympic-games-through-the-lens-of-data-2dadd05993fc`](https://towardsdatascience.com/summer-olympic-games-through-the-lens-of-data-2dadd05993fc)

今年在巴黎举行的夏季奥运会即将到来，所以我想以数据科学家的身份深入研究奥运会的史实，否则不太深入地了解奥运体育细节的人会这样做。

也就是说，依靠公开的维基百科数据，我想找出哪些国家在过去是奥运会的最大明星，以及彼此之间最大的竞争对手。特别是，我收集了每个国家获得的金牌、银牌和铜牌的总数，并按个人运动项目细分。然后，我将奖牌总数放在全球地图上，使用奖牌-运动项目配置文件来构建和可视化一个类似的国家网络，展示具有相似运动配置文件的国家竞争集群。

让我们从构建数据集开始吧！

*所有图片均由作者创建。*

## 1\. 数据库

### 1\. 1\. 获取完整的奥运国家列表

首先，我寻找了名为**[所有时间奥运会的奖牌榜](https://en.wikipedia.org/wiki/All-time_Olympic_Games_medal_table)**的维基百科网站，该网站简要概述了每个国家的奥运表现历史，包括指向每个国家详细历史的参考链接。首先，我提取了以下指向每个国家详细配置文件的 URL：

```py
# libraries needed for the scraping
import requests
from bs4 import BeautifulSoup
import re

# the source urls
url = 'https://en.wikipedia.org/wiki/All-time_Olympic_Games_medal_table'

# Send a request to the website and get the HTML content
response = requests.get(url)
html_content = response.content

# Parse the HTML content using BeautifulSoup
soup = BeautifulSoup(html_content, 'html.parser')

# Find all <a> tags with the specific URL pattern which matches country-level sites
pattern = re.compile(r'/wiki/[^"]+_at_the_Olympics')

# Extract the URLs
urls = []
for a_tag in soup.find_all('a', href=pattern):
    url = a_tag['href']
    urls.append('https://en.wikipedia.org' + url)
urls = sorted(list(set(urls)))
print('Number of urls:' , len(urls))   

# Print the extracted URLs
for url in urls[0:10]:
    print(url)
```

国家级别的 URL 数量及其前十个示例：

![图片](img/cfd15e1c34ce58c1b21679743f872280.png)

### 1.2\. 下载每个国家的奖牌数量

现在，让我们使用这些国家级别的 URL 来首先下载每个国家的奖牌概要配置文件。作为一个示例，让我们看看希腊的概要配置文件是什么样的。我们可以看到，在总共 121 枚奖牌中，有 35 枚金牌、45 枚银牌和 41 枚铜牌。

![希腊奖牌概要配置文件。来源：https://en.wikipedia.org/wiki/Greece_at_the_Olympics](img/c0a6e52d29a477f8f3c350c0eb5bdb9f.png)

希腊奖牌概要配置文件。来源：[`en.wikipedia.org/wiki/Greece_at_the_Olympics`](https://en.wikipedia.org/wiki/Greece_at_the_Olympics)

现在，让我们下载所有国家的概要配置文件，然后展示这些概要配置文件看起来是什么样子。

```py
countries_medals = {}

for idx, url in enumerate(urls):

    # Get teh country's name
    country = url.split('/')[-1].split('_at')[0]  

    # Send a request to the website and get the HTML content
    response = requests.get(url)
    html_content = response.content

    # Parse the HTML content using BeautifulSoup
    soup = BeautifulSoup(html_content, 'html.parser')

    # Extract the medal counts
    medals = {}
    for dt, dd in zip(soup.find_all('dt'), soup.find_all('dd')):
        medal_type = dt.text.strip()
        try:
            count = int(dd.text.strip())
            medals[medal_type] = count
        except:
            pass

    # Save the medal data
    countries_medals[country] = medals

# re-oreganize and show the results
countries_medals_winners = {c : medals for c, medals in countries_medals.items() if 'Total' in medals and medals['Total'] > 0}
print(len(countries_medals_winners))

from itertools import islice
dict(islice(countries_medals_winners.items(), 5)) 
```

这个单元格的输出显示，有 154 个国家至少获得了一枚奖牌，以及这些国家的五个示例国家配置文件。

![图片](img/419c3ecd569424d6172d3f5641fd166e.png)

### 1.3\. 获取示例国家的运动-奖牌配置文件

现在我们已经有了每个国家的概要配置文件（将在本文后面使用）——是时候仔细看看这些结果的运动级别细分了。再次，让我们看看维基百科上的希腊是什么样的：

![希腊的夏季体育奖牌配置文件。来源：https://en.wikipedia.org/wiki/Greece_at_the_Olympics](img/583e1c830497c908a3004590da70ee20.png)

希腊的夏季体育奖牌配置文件。来源：[`en.wikipedia.org/wiki/Greece_at_the_Olympics`](https://en.wikipedia.org/wiki/Greece_at_the_Olympics)

现在，让我们使用 Python 收集这些数据。一个早期警告——一些国家可能会更复杂，并引发错误，所以我会将它们收集到一个专门的列表中。此外，我还会测试从初始配置文件和从体育级别分解中来的奖牌总数是否匹配。

```py
import pandas as pd
countries_profiles = {}
mismatch_errors = {}
errors = []

for url in urls:

    try:

        # Check if the country has medals
        country = url.split('/')[-1].split('_at')[0]
        if country in countries_medals_winners:

            # Send a request to the website and get the HTML content
            response = requests.get(url)
            html_content = response.content

            # Parse the HTML content using BeautifulSoup
            soup = BeautifulSoup(html_content, 'html.parser')
            tables = soup.find_all('table', {'class': 'wikitable'})

            for table in tables:

                if 'sport' in table.text.lower():   

                    # Extract table headers
                    headers = []
                    for th in table.find_all('th'):
                        headers.append(th.get_text(strip=True))

                    # Create the sport profile DF
                    data = []
                    headers = headers[0:5]
                    headers[0] = 'Sport'
                    print(headers)
                    for tr in table.find_all('tr')[1:-1]:
                        cells = tr.find_all(['td', 'th'])
                        row = [cell.get_text(strip=True) for cell in cells]
                        row = [row[0]] + [int(r) for r in row[1:]]

                        if len(row)>0:
                            data.append({h : row[idx] for idx, h in enumerate(headers)})

                    df_profile = pd.DataFrame(data)
                    df_profile = df_profile.set_index('Sport')

                    #display(df_profile)
                    countries_profiles[country] = df_profile

                    print(country)
                    print('Number of medals from the summary pages: ', countries_medals_winners[country]['Total'])
                    print('Number of medals from the sport profile: ', df_profile['Total'].sum())
                    if countries_medals_winners[country]['Total'] != df_profile['Total'].sum():
                        print('MEDAL COUNT MISMATCH ERROR')
                        mismatch_errors[country] = url
                    print()
                    break  

    except:
        print('ERROR: ', country, url)
        errors.append((country, url))
        pass
```

该单元格输出的示例：

![图片](img/0efebf9d5a883caf0a07783beb49e6c5.png)

此数据收集步骤的汇总统计：

```py
print('Number of medal-winning countries', len(countries_medals_winners))
print()
print('Results in collecting country-level sport medal profiles:')
print('Number of errors: ', len(errors))
print('Number of mismatches: ', len(mismatch_errors))
```

![图片](img/028fa001f60c9153bf8a7c861d3a3e02.png)

在这里，我们可以看到有七个错误——有奥运奖牌的国家，但我的脚本无法收集它们的配置文件。让我们在下一节中清理这些错误。

### 1.4. 清理体育级别奖牌配置文件错误

首先，让我们打印出所有有直接错误的国家级别 URL：

```py
for err in errors:
    print(err[0], err[1], countries_medals_winners[err[0]]['Total'])
```

![图片](img/1c70e0aabfcd83194852b8a8d9eb2adb.png)

关于错误，我们可以从 URL 中看到，在 7 个中只有 4 个是实际的国家。然后，当我们点击这些 URL 时，我们很快就会了解到埃及和爱沙尼亚根本不具备他们维基上的那种表格信息。然后，结果也显示，尽管印度和巴基斯坦在某些方面有这种信息，但他们的网站结构与其它完全不同。

在这一点上，如果这是一个严肃的咨询或研究项目，我可能会为每个单独编写脚本。然而，现在我们只想看到酷炫且可靠的数据地图，没有任何风险股东价值；我只是让 ChatGPT 收集这些信息，并以以下数据结构输出。这也是一个很好的例子，说明了像维基百科这样的精简、维护良好的数据源如何对我们产生误导，这突出了在数据处理管道中稳健性和数据清理的重要性。让我们添加基于 ChatGPT 的清理数据：

```py
# Define the dictionaries for each country
egypt_medals = {
    'Swimming': {'Gold': 2, 'Silver': 4, 'Bronze': 1, 'Total': 7},
    'Field hockey': {'Gold': 1, 'Silver': 0, 'Bronze': 0, 'Total': 1}
}

estonia_medals = {
    'Swimming': {'Gold': 2, 'Silver': 4, 'Bronze': 1, 'Total': 7},
    'Field hockey': {'Gold': 1, 'Silver': 0, 'Bronze': 0, 'Total': 1}
}

pakistan_medals = {
    'Swimming': {'Gold': 2, 'Silver': 4, 'Bronze': 1, 'Total': 7},
    'Field hockey': {'Gold': 1, 'Silver': 0, 'Bronze': 0, 'Total': 1}
}

india_medals = {
    'Swimming': {'Gold': 2, 'Silver': 4, 'Bronze': 1, 'Total': 7},
    'Field hockey': {'Gold': 1, 'Silver': 0, 'Bronze': 0, 'Total': 1}
}

# Convert each dictionary to a DataFrame
countries_profiles['Egypt'] = pd.DataFrame.from_dict(egypt_medals, orient='index').rename_axis('Sport')
countries_profiles['Estonia'] = pd.DataFrame.from_dict(estonia_medals, orient='index').rename_axis('Sport')
countries_profiles['Pakistan'] = pd.DataFrame.from_dict(pakistan_medals, orient='index').rename_axis('Sport')
countries_profiles['India'] = pd.DataFrame.from_dict(india_medals, orient='index').rename_axis('Sport')
```

### 1.5. 清理体育配置级别奖牌计数不匹配错误

现在也看看奖牌编号不匹配的错误：

```py
for country, url in mismatch_errors.items():
    print(url)
```

![图片](img/219394011abe91ad7ad53a605f77030b.png)

经过清理了十几个示例后，我的结论是，主要差异来自于并非所有表格仅包含夏季游戏奖牌。因此，下一项任务是收集所有夏季运动，并过滤所有奖牌配置文件，仅限于夏季奖牌配置文件。

首先，我手动结合了维基百科和 ChatGPT，收集了夏季运动列表，然后清理了字典。如下代码块所示，这导致了涵盖整个夏季奥运会历史的 35 种不同的运动。

```py
summer_olympic_sports = [
    'Archery',
    'Athletics',
    'Badminton',
    'Baseball',
    'Softball',
    'Basketball',
    'Boxing',
    'Canoeing',
    'Cycling',
    'Diving',
    'Equestrian',
    'Fencing',
    'Field hockey',
    'Football',
    'Golf',
    'Gymnastics',
    'Handball',
    'Judo',
    'Karate',
    'Modern pentathlon',
    'Rowing',
    'Rugby sevens',
    'Sailing',
    'Shooting',
    'Skateboarding',
    'Sport climbing',
    'Surfing',
    'Swimming',
    'Table tennis',
    'Taekwondo',
    'Tennis',
    'Triathlon',
    'Volleyball',
    'Weightlifting',
    'Wrestling'
]

print(' Number of summer sports: ', len(set(summer_olympic_sports)), 'n',
      'Number of sports in the Wiki data: ', len(set(all_sports)), 'n',
      'Their overlap: ', len(set(summer_olympic_sports).intersection(set(all_sports))))

countries_profiles_clean = {}
for country, profile in countries_profiles.items():
    if 'Gold' in profile.keys():
        countries_profiles_clean[country.replace('_', ' ')] = profile[profile.index.isin(summer_olympic_sports)]

countries_medals_winners_summer = {}
for country, profile in countries_profiles_clean.items():
    total_d = profile.sum().to_dict()
    total_d= {k : v for k, v in total_d.items() if k in ['Gold', 'Silver', 'Bronze', 'Total']}
    countries_medals_winners_summer[country] = total_d 
```

![图片](img/c7662aeb4cd399a1e65e7e2a1963492e.png)

到这一步结束时，我们正式完成了相当繁琐的数据收集和清理过程——现在我们可以开始进行有趣的分析和可视化部分。

## 2. 分析

### 2.1 最顶尖的奥运国家

首先，让我们对我们的数据集做一些基本的统计分析——显示总奖牌数量最多的前 10 个国家，并绘制金牌国家——金牌数量最多的前 10 个国家。

```py
df_summary = pd.DataFrame(countries_medals_winners_summer).T
df_summary.index = [i.replace('_', ' ') for i in list(df_summary.index)]
df_summary.sort_values(by = 'Total', ascending = False).head(10)
```

![图片](img/eebfbcbb2dcdd1ebeb3a0d943bacc786.png)

```py
df_summary.sort_values(by = 'Gold', ascending = False).head(10)
```

![图片](img/a63174ca8247d80a76e45f553ae879af.png)

这两个列表显示，英国和法国似乎在统治奥运会，而中国在相对获得金牌数量方面是最好的。让我们进一步探讨这些相关性。

### 2.2 国家层面特征，相关性

要包含这个维度，首先，我导入了一个世界地图，存储为 GeoPandas 的内置数据集，来源于自然地球。（注意：GeoPandas 的最新版本中没有它，所以我在这里也添加了我的版本）。这个数据集包含了每个国家的地理边界作为多边形以及估计的人口和 GDP 水平，我们可以将这些与奖牌统计数据进行对比。

然后，我清理了一些国家名称，以匹配基于维基百科的国家名称和自然地球的名称。此外，在这里我将专注于至少获得 10 枚奖牌的国家，以使半自动名称匹配变得更容易。

```py
import geopandas as gpd
print(gpd.__version__)

# parse the country-level data table
world = gpd.read_file(gpd.datasets.get_path('naturalearth_lowres'))
display(world.head())

# test the country name lists of the Wiki and Natural Earth data sets
countries_1 = set(world.name)
countries_2 = set(df_summary[df_summary.Total>9].index)
print(len(countries_1), len(countries_2), len(countries_1.intersection(countries_2)))
print('Country name mismatches:')
print(countries_2.difference(countries_1))

# country name clean-up
matches = {
    'Chinese Taipei': 'Taiwan',
    'Czech Republic': 'Czechia',
    'Dominican Republic': 'Dominican Rep.',
    'Great Britain': 'United Kingdom',
}

for v1, v2 in matches.items():
    world.name = world.name.str.replace(v2, v1)

df_merged = df_summary.merge(world, left_index = True, right_on = 'name')
df_merged.head()
```

代码块输出的结果：

![图片](img/a09b8b626d94931e64d48d4a8051f982.png)

现在我们只剩下计算国家层面特征的关联矩阵：

```py
df_merged.corr()
```

![图片](img/5ef02f54b8df553cde3fb052c5e1c29b.png)

从总体上看，金牌、银牌和铜牌的数量高度相关，这表明并没有真正的“金牌国家”总是获胜，而是暗示了奖牌分配的偶然性——然而，要确定这一点，还需要进一步的统计测试。

然而，有趣的是，我们看到任何类型的奖牌数量与一个国家的人口之间只有非常低的（0.25）相关性。人们可能会期望体育是公平的——潜在的顶尖运动员群体越大，在各个体育项目中表现出色的机会就越好。这可能适用于每个国家的一到两个体育项目；然而，总体趋势表明，与其说是人口，不如说是金钱——用 GDP 估计表示——推动了奥运会的成功。

### 2.3 奥运会地图

现在，让我们使用地理数据和奖牌信息的组合地图，创建显示每个国家根据获得的金牌、银牌和铜牌数量颜色的奥运会地图。为此，我们依赖于 GeoPandas 的绘图功能与 Matplotlib 的结合。

首先，让我们为三种类型的奖牌创建合适的颜色图。

```py
import matplotlib.pyplot as plt
import numpy as np
from matplotlib.colors import LinearSegmentedColormap

# Define the colors for the gradients
colors_gold = ["#FFFFFF", "#FFD700"]  # White to Gold
colors_silver = ["#FFFFFF", "#C0C0C0"]  # White to Silver
colors_bronze = ["#FFFFFF", "#CD7F32"]  # White to Bronze

# Create the colormaps
cmap_gold = LinearSegmentedColormap.from_list("WhiteToGold", colors_gold)
cmap_silver = LinearSegmentedColormap.from_list("WhiteToSilver", colors_silver)
cmap_bronze = LinearSegmentedColormap.from_list("WhiteToBronze", colors_bronze)

# Create a gradient image
gradient = np.linspace(0, 1, 256)
gradient = np.vstack((gradient, gradient))

# Plot the gradients
fig, axes = plt.subplots(nrows=3, figsize=(6, 6))

axes[0].imshow(gradient, aspect='auto', cmap=cmap_gold)
axes[0].set_title('White to Gold')
axes[0].axis('off')

axes[1].imshow(gradient, aspect='auto', cmap=cmap_silver)
axes[1].set_title('White to Silver')
axes[1].axis('off')

axes[2].imshow(gradient, aspect='auto', cmap=cmap_bronze)
axes[2].set_title('White to Bronze')
axes[2].axis('off')

plt.tight_layout()
plt.show()
```

![图片](img/2bd69ca301a1b1bad0eae900eaa3b8f3.png)

接下来，将合并的地理空间数据转换为视觉上吸引人的地图投影，Mollweidwe 投影系统：

```py
gdf_merged = gpd.GeoDataFrame(df_merged)
gdf_merged.crs = 4326
gdf_merged = gdf_merged.to_crs('ESRI:54009')
```

然后，进行地图制作：

```py
f, ax = plt.subplots(1,1,figsize=(12,4))
gdf_merged.plot(column = 'Gold', ax=ax, cmap = cmap_gold, edgecolor = 'w', linewidth = 0, legend = True)

ax.set_title('Number of Gold medals per country', fontsize = 17, pad = 20)
ax.get_xaxis().set_visible(False)
ax.get_yaxis().set_visible(False)

fig.patch.set_facecolor('#2f2f2f')
ax.set_facecolor('#2f2f2f')
```

![选择挪威](img/09d028dcf9202be381b1cf11e091dbb1.png)

```py
f, ax = plt.subplots(1,1,figsize=(12,4))
gdf_merged.plot(column = 'Silver', ax=ax, cmap = cmap_silver, edgecolor = 'w', linewidth = 0, legend = True)

ax.set_title('Number of Silver medals per country', fontsize = 17, pad = 20)
ax.get_xaxis().set_visible(False)
ax.get_yaxis().set_visible(False)

fig.patch.set_facecolor('#2f2f2f')
ax.set_facecolor('#2f2f2f')
plt.savefig('silver.png', bbox_inches = 'tight', dpi = 200)
```

![选择意大利](img/70254a9b1b8f62c9a6f066d8d1e87e69.png)

```py
f, ax = plt.subplots(1,1,figsize=(12,4))
gdf_merged.plot(column = 'Bronze', ax=ax, cmap = cmap_bronze, edgecolor = 'w', linewidth = 0, legend = True)

ax.set_title('Number of Bronze medals per country', fontsize = 17, pad = 20)
ax.get_xaxis().set_visible(False)
ax.get_yaxis().set_visible(False)

fig.patch.set_facecolor('#2f2f2f')
ax.set_facecolor('#2f2f2f')
plt.savefig('bronze.png', bbox_inches = 'tight', dpi = 200)
```

![选择挪威](img/fbac5658b88232edefef23071d124a29.png)

### **2.4. 国家的相似度网络**

作为这篇文章的最后一部分，我根据获奖体育项目的数量创建了国家的相似度配置文件。在这个网络中，每个国家由一个节点表示，如果两个国家曾在同一运动项目中获得过奖牌，则它们之间有链接。它们在同一运动项目中获得奖牌的次数越多，它们的联系就越强，这暗示着它们是更大的竞争对手。在更多运动项目中，存在这样的竞争对手，并且国家之间的整体联系就越强。为了创建这个网络，我将使用以下 NetworkX 库。

```py
# first, store the links in a dictionary
edges = {}

for country1, profile1 in countries_profiles_clean.items():
    profile1 = profile1.drop(columns = ['Total'])

    for country2, profile2 in countries_profiles_clean.items():
        profile2 = profile2.drop(columns = ['Total'])
        profile_merg = profile1.merge(profile2, left_index = True, right_index = True)
        if len(profile_merg)>0:
            correlation = profile_merg[['Gold_x', 'Silver_x', 'Bronze_x']].corrwith(profile_merg[['Gold_y', 'Silver_y', 'Bronze_y']].sum(axis=1)).mean()
            correlation = correlation * np.mean([len(profile1), len(profile2)])
            if correlation>0:
                edge = 't'.join(sorted([country1, country2]))
                edges[edge] = correlation
```

```py
# import networks and turn the dictionary-based edge list into a graph
import networkx as nx

G = nx.Graph()
for e, w in edges.items():
    e1, e2 = e.split('t')
    G.add_edge(e1, e2, weight = w)

# export the graph
nx.write_gexf(G, 'olympic_competition_network.gexf')

G.number_of_nodes(), G.number_of_edges()
```

结果网络包含大约 100 个原始通过 2300 个相似度链接连接的 150 个获奖者中的国家。为了可视化，我过滤了这些数据，得到了以下图，通过选择自我网络，我们可以突出显示具有最相似夏季奥运会奖牌运动项目配置文件的国家。

![选择意大利](img/142c5ec9b9f02527b074710e9d1f2ab8.png)![意大利的选择](img/77e28b0c822ee742fa23d87df668adfa.png)

意大利的选择。

![挪威的选择](img/eea439f378cf3591e14c18ca79c7ca05.png)

挪威的选择。

## 局限性和结论

这篇文章详细展示了我们如何从维基百科收集数据，以及理论上完全统一和结构化的维基信息可以以相当不同的形式出现。这样，我们经历了一系列数据清洗和预处理步骤，这些步骤高度反映了数据收集在现实生活中的困难。

然后，结合其他一些数据清洗步骤，我们能够绘制出各国金牌、银牌和铜牌地图，并定义了一个捕捉国家奖牌获奖体育项目相似性的相似度网络。虽然这个网络可能不如[其他一些](https://towardsdatascience.com/dune-a-hidden-network-5ed9dea5c52f)那样壮观，但它的细节无疑可以讲述奥运历史和不同国家的实力。此外，通过结合更高级的网络过滤和骨干技术，以及将国家层面的比较扩展到时间纪元，这个网络可以进一步改进。

如果你想了解更多关于如何在 Python 中创建漂亮的地图的信息，请确保查看我全新的书籍，**[地理空间数据科学基础 – 101 实用 Python 技巧和窍门！](https://books.apple.com/hu/book/geospatial-data-science-essentials/id6566194853)**
