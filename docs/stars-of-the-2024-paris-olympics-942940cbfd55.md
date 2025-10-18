# 2024 年巴黎奥运会的明星

> 原文：[`towardsdatascience.com/stars-of-the-2024-paris-olympics-942940cbfd55`](https://towardsdatascience.com/stars-of-the-2024-paris-olympics-942940cbfd55)

我们刚刚见证了在巴黎举行的 2024 年奥运会的精彩三周，数百万人在观看直播并为他们的最爱加油。同时，我们看到了家喻户晓的名字再次大放异彩，新一代的统计运动员也崭露头角。

作为一名好奇的数据科学家，我开始思考这些背后的集体意见是如何演变的——哪些运动最受欢迎，哪些运动员正在崛起？为了给这些数据提供支持，我决定从维基百科进行广泛的数据收集，包括维基百科资料和查看次数信息，然后比较不同体育项目的流行度以及顶级运动员。下面，请找到我的结果和所有必要的 Python 代码来重现这些。

*所有图片均由作者创建。*

## 维基百科上的奥运项目

首先，让我们访问 2024 年夏季奥运会的维基百科网站，并使用 requests 库下载它。然后，我使用 BeautifulSoup 包从 html 中提取信息——即所有夏季运动及其维基百科网站链接的列表。为了提取运动项目，我还遵循了我的手动观察——运动项目从艺术游泳开始，以摔跤结束。

现在，让我们看看如何执行这些步骤，并提取今年夏季奥运会的每个运动项目的名称和维基百科资料网址：

```py
# libraries needed for the scraping
import requests
from bs4 import BeautifulSoup
import re

# the source urls
url = 'https://en.wikipedia.org/wiki/2024_Summer_Olympics'

# Send a request to the website and get the HTML content
response = requests.get(url)
html_content = response.content

# Parse the HTML content using BeautifulSoup
soup = BeautifulSoup(html_content, 'html.parser')
```

```py
# Extract summer sports
is_sport = False
sports_urls = {}

for res in soup.find_all('a', href=True):

    res_text = str(res)
    if 'Artistic swimming' in res_text:
        is_sport = True

    if is_sport:
        url = 'https://en.wikipedia.org/' + res['href']
        print(res.text, ' -- ', url)
        sports_urls[res.text] = url

    if 'Wrestling' in res_text:
        break
```

以下代码块将输出属于今年奥运会的所有夏季奥运项目的名称和相应的维基百科网址如下：

![图片](img/0907b736efcf8f2a06cf6104605ff5be.png)

## 不同体育项目的整体流行度

在我们有了今年奥运会的完整运动项目列表以及它们的当前维基百科资料后，让我们来看看它们的流行度。我们可以通过使用[mwviews](https://github.com/mediawiki-utilities/python-mwviews)库来实现这一点，它提供了一个灵活的 API，可以下载各种时间尺度和分辨率的维基百科网站查看次数信息。

我将数据收集的截止日期定在比赛结束，为了能够收集一个合适的基线，我提前两个月开始。此外，我使用每日分辨率来收集信息。

```py
# init the API
from mwviews.api import PageviewsClient
import pandas as pd

p = PageviewsClient(user_agent="[[email protected]](/cdn-cgi/l/email-protection)> Sport analysis")
domain = 'en'

# download the data
sports_data = {}
sports_count = {}

for sport, url in sports_urls.items():

    page = url.split('wiki/')[-1]
    data = []
    for a,b in p.article_views(domain + '.wikipedia', [page], granularity='daily', start='20240611', end='20240811').items():
        data.append({'date' : a, 'count' : b[page]})

    df = pd.DataFrame(data)
    print(sport, ' -- ', sum(df['count']))
    df['page'] = page
    sports_data[sport] = df
    sports_count[sport] = sum(df['count'])
```

以下代码块下载每个运动项目的维基百科网站每日查看次数，并将它们存储在字典 sports_data 中，同时输出每个运动项目在此期间的总查看次数如下：

![图片](img/7246f981b62b31494283b401cbaf9881.png)

让我们在柱状图上可视化这些查看次数信息，并创建今年奥运会的整体流行度比较：

```py
import matplotlib.pyplot as plt
import numpy as np

# Sorting the data by values in descending order
sorted_sports_data = dict(sorted(sports_count.items(), key=lambda item: item[1], reverse=True))

# Extracting the keys and values
sports = list(sorted_sports_data.keys())
values = list(sorted_sports_data.values())

# Creating the bar chart
fig, ax = plt.subplots(figsize=(10, 8))
colors = plt.cm.Set1(np.linspace(0, 1, len(sports)))  # Using a colormap appropriate for Olympics colors

bars = ax.barh(sports, values, color=colors)
ax.set_xlabel('Values')
ax.set_title('Olympic Sports Data')

# Inverting the y-axis to show the highest value on top
ax.invert_yaxis()

plt.show()
```

![图片](img/25f5983b3016fa717d7a81cb7cf71194.png)

## **体育流行度时间序列**

虽然整体比较显示了明显的赢家，如足球、田径和篮球，但这些运动的时空演变对于粉丝来说同样有趣且具有揭示性。所以，让我们利用我们数据的每日分辨率，并可视化每个运动的时间序列：

```py
import matplotlib.pyplot as plt
from matplotlib.colors import ListedColormap
import seaborn as sns

# Use seaborn style for better aesthetics
sns.set(style='whitegrid')

# Create a larger figure for better readability
f, ax = plt.subplots(1, 1, figsize=(12, 8))

# Use a colormap for the Olympic Games
olympic_colors = sns.color_palette("Set3", n_colors=len(sports_data))

# Plot each sport with a corresponding color from the colormap
for (sport, data), color in zip(sports_data.items(), olympic_colors):
    ax.plot(data['date'], data['count'], label=sport, color=color)

# Adjust the legend to avoid overlapping with the plot
ax.legend(loc='center left', bbox_to_anchor=(1, 0.5), ncol=2)

# Set plot titles and labels
ax.set_title('Sports Participation Over Time', fontsize=16)
ax.set_xlabel('Date', fontsize=14)
ax.set_ylabel('Count', fontsize=14)

# Rotate x-axis labels for better readability
plt.xticks(rotation=45)

# Show the plot
plt.tight_layout()
plt.show()
```

![图片](img/0234865ab23c0137c6c6b32da849b37a.png)

这张图显示了每个运动都似乎存在的非常有趣的模式。一旦比赛开始，受欢迎度就急剧上升；然而，在快速饱和之后，随着比赛的结束，维基百科的兴趣也随之消失。让我们更仔细地看看前 10 名。

```py
df_sport_ranking = pd.DataFrame(sports_count.items(), columns = ['sport', 'Wiki view count']).sort_values(by = 'Wiki view count', ascending = False)
top10 = set(df_sport_ranking.head(10).sport)

sns.set(style='whitegrid')

f, ax = plt.subplots(1, 1, figsize=(12, 8))

# Use a colormap for the Olympic Games
olympic_colors = sns.color_palette("Set3", n_colors=len(sports_data))

# Plot each sport with a corresponding color from the colormap
for (sport, data), color in zip(sports_data.items(), olympic_colors):
    if sport in top10:
        ax.plot(data['date'], data['count'], label=sport, color=color)

# Adjust the legend to avoid overlapping with the plot
ax.legend(loc='center left', bbox_to_anchor=(1, 0.5), ncol=2)

# Set plot titles and labels
ax.set_title('Sports Participation Over Time', fontsize=16)
ax.set_xlabel('Date', fontsize=14)
ax.set_ylabel('Count', fontsize=14)

# Rotate x-axis labels for better readability
plt.xticks(rotation=45)

# Show the plot
plt.tight_layout() 
```

![图片](img/771476800722774e5ce8e61908f8cf14.png)

## 奖牌获得者

在继续分析巴黎 2024 年奥运会的受欢迎度和成功情况时，让我们获取奖牌获得者的信息。幸运的是，维基百科也有一个关于这个的[页面](https://en.wikipedia.org/wiki/List_of_2024_Summer_Olympics_medal_winners)，我将在下面的代码块中收集和处理这些信息。代码块将返回获得金牌、银牌和铜牌的运动员名单。

```py
medal_url = 'https://en.wikipedia.org/wiki/List_of_2024_Summer_Olympics_medal_winners'

response = requests.get(medal_url)
html_content = response.content
soup = BeautifulSoup(html_content, 'html.parser')
```

```py
def get_url(text):
    soup_text = BeautifulSoup(str(text), 'html.parser')
    athlete_links = soup_text.find_all('a', href=True)
    athlete_links = [a for a in athlete_links if '2024' not in str(a)]
    return athlete_links

def contains_numbers(string):
    return bool(re.search(r'd', string))   

def add_medalists(medal_list, medal_html):
    for athlete_link in get_url(medal_html):
        medal_list.append((athlete_link.text, 'https://en.wikipedia.org/' + athlete_link['href']))

url = 'https://en.wikipedia.org/wiki/List_of_2024_Summer_Olympics_medal_winners'

# Send a request to the webpage
response = requests.get(url)
html_content = response.content

# Parse the HTML content using BeautifulSoup
soup = BeautifulSoup(html_content, 'html.parser')

# Find all the tables with medal winners
tables = soup.find_all('table', class_='wikitable')

# Initialize lists to hold names and URLs of gold medal winners
golds = []
silvers = []
bronzes = []

# Iterate over each table to find gold medal winners
for idx, table in enumerate(tables):

    rows = table.find_all('tr')
    data = []
    for row in rows:
        cells = row.find_all('td')

        if len(cells)==4:
            event, gold, silver, bronze = cells
            add_medalists(golds, gold)
            add_medalists(silvers, silver)
            add_medalists(bronzes, bronze)

        if len(cells)==7:
            gold, silver, bronze = [c for c in cells][1::2]
            add_medalists(golds, gold)
            add_medalists(silvers, silver)
            add_medalists(bronzes, bronze)

        if len(cells)==6:
            print([c.text for c in cells])    

for athlete_link in get_url(gold):
    golds.append((athlete_link.text, 'https://en.wikipedia.org/' + athlete_link['href']))

for athlete_link in get_url(silver):
    silvers.append((athlete_link.text, 'https://en.wikipedia.org/' + athlete_link['href']))

for athlete_link in get_url(bronze):
    bronzes.append((athlete_link.text, 'https://en.wikipedia.org/' + athlete_link['href']))
```

结果的奖牌数量，以及一个快速验证的例子：

```py
# Total number of medal-winners
print('Number of gold medalists: ', len(golds))
print('Number of silver medalists: ', len(silvers))
print('Number of bronze medalists: ', len(bronzes))
print()

# Double-checking the 3 golds and 1 silver of Biles
print('Golds:')
for (name, link) in golds:
    if 'Simone B' in name:
        print(link)

print('Silvers:')
for (name, link) in silvers:
    if 'Simone B' in name:
        print(link)
```

输出结果：

![图片](img/44a06b7c787d58cdaeb338a9ce311b63.png)

## 奖牌获得者受欢迎度

最后，让我们将所有前面的部分放在一起，绘制获奖运动员的受欢迎度时间序列。首先，让我们看看在比赛中谁最受欢迎。

```py
athletes_links = {}

for athlete, link in golds: athletes_links[athlete] = link
for athlete, link in silvers: athletes_links[athlete] = link
for athlete, link in bronzes: athletes_links[athlete] = link

print()
print('Number of medal winning atheltes: ', len(athletes_links))
print()
```

从这个代码单元：获得奖牌的运动员数量：1959

```py
atheletes_data = {}
atheletes_count = {}

for idx, (athlete, url) in enumerate(athletes_links.items()):

    if idx % 100 == 0:
        print(idx)

    try:

        page = url.split('wiki/')[-1]
        data = []
        for a,b in p.article_views(domain + '.wikipedia', [page], granularity='daily', start='20240611', end='20240811').items():
            data.append({'date' : a, 'count' : b[page]})

        df = pd.DataFrame(data)
        #print(athlete, ' -- ', sum(df['count']))
        df['page'] = page
        atheletes_count[sport] = df
        atheletes_data[sport] = sum(df['count'])

    except:
        pass

print('Number of medal-winning athletes with measurable Wiki popularity: ', len(atheletes_data))
```

在收集了 1500 多名运动员的受欢迎度概况后，让我们看看前 20 名：

```py
df_athlete_ranking = pd.DataFrame(atheletes_count.items(), columns = ['athlete', 'Wiki view count']).set_index('athlete').sort_values(by = 'Wiki view count', ascending = False)
df_athlete_ranking.head(20)
```

![图片](img/33a3742c49779d7ef85d289a29bb0c0e.png)![图片](img/2cef6171a42bb13c803154dc6ad7d36f.png)

让我们进一步放大，并绘制前 98 名的图表，这也很好地突出了不同事件的时机。这个图表更像是插图，因为我移除了坐标轴——然而，它提供了一个有趣的概览，并允许你选择你最喜欢的运动员。

![图片](img/5eb765cc265e01e8d04355b23b438d44.png)

## 结论

这篇简短的文章旨在展示如何从维基百科收集集体受欢迎度信息并将其应用于比较各种实体——在本例中是奥运运动和运动员。虽然这个话题是时效性和令人兴奋的，但这些方法可以进一步应用于在维基百科上映射任何类型的知识，从名人到热门科学领域，并从学术研究到市场研究中利用。
