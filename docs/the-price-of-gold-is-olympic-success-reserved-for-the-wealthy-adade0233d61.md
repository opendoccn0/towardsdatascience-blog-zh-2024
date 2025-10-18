# 金牌的价格：奥运成功是否只为富裕国家保留？🥇

> 原文：[`towardsdatascience.com/the-price-of-gold-is-olympic-success-reserved-for-the-wealthy-adade0233d61`](https://towardsdatascience.com/the-price-of-gold-is-olympic-success-reserved-for-the-wealthy-adade0233d61)

![由作者使用 GPT-4o 生成的图像](img/b6c9974685cfd2cb8b1fc6577730e92a.png)

由作者使用 GPT-4o 生成的图像

很久以前，我自己也是一名运动员——当我还是个小女孩的时候，我进行过一点韵律体操。在雅典 2004 年奥运会期间，我记得连续几个小时坐在电视机前，敬畏地观看每一场韵律体操比赛，俄罗斯的两名运动员赢得了金牌和银牌。

到今天，我仍然非常喜欢观看各种体操比赛——我确实享受了西蒙·拜尔斯在巴黎 2024 年奥运会上每一刻的表现，赢得了许多枚奖牌。然而，当时没有引起我注意，但现在却让我深思的是，在如此体育赛事中，富裕和强大的国家赢得大量奖牌是多么普遍。当一个来自不太富裕国家的运动员登上奖牌台时，这真的很令人惊讶。比如，想想阿尔及利亚的拳击手[伊曼·哈利夫](https://en.wikipedia.org/wiki/Imane_Khelif)，或者巴基斯坦的标枪投掷手[阿尔沙德·纳迪姆](https://en.wikipedia.org/wiki/Arshad_Nadeem)，他们在一些意想不到的事件中赢得了各自运动项目的金牌。

赢得奥运金牌是否只需要出生在富裕和强大的国家？绝对不是——这肯定需要大量的努力、奉献、痛苦、牺牲和忍受许多事情，以至于非职业运动员甚至无法想象。 

> *🍨* **[DataCream](https://datacream.substack.com/)** 是一份提供数据驱动文章和关于数据、技术、人工智能和机器学习的观点的通讯。如果你对这些主题感兴趣，请**在此订阅**[here](https://datacream.substack.com/)**。

*但这真的有帮助吗？* 哦，我敢打赌它确实有帮助。大约在 2010 年，我大约 15 岁的时候，我甚至有机会成为希腊团体韵律体操队的一员。由于当时希腊经济正处于严重的经济衰退中，这真是一种接地气的经历——体操联合会欠教练们超过一年的工资，体育馆里没有供暖或空调，支持设施如淋浴间和更衣室一片混乱，医生和物理治疗师们出于好心帮助运动员。你可以想象，我在那里一分钱都没有赚到。💸 在经历了几年的体操地狱之后，我更有动力致力于接受良好的教育，成为一名 STEM 女孩。

![你曾是韵律体操垫上的作者，那些日子 🎀  (图片由作者提供)](img/a3c2fab7e435c3e893fdca64e968f8bf.png)

你曾是韵律体操垫上的作者，那些日子 🎀 (图片由作者提供)

但并非每个人都能获得 STEM 教育的替代方案，或者任何替代方案。并非所有运动员都能成为像西蒙·拜尔斯(Simone Biles)那样的超级巨星或像阿什拉德·纳迪姆(Arshad Nadeem)那样的异类。事实上，许多运动员只能利用他们有限的资源工作，如果他们在自己的运动项目中真正非凡，他们可能会获得某种形式的商业赞助来支付账单。然而，在像希腊这样的国家，大多数人得到的只是未实现的天赋——本可以成为但从未真正实现或将会实现的东西。当然，金钱不能替代天赋或努力工作，但它确实可以从许多方面帮助运动员：教练、设施、医疗保健、成为一名真正的全职运动员——实际上任何事情。

因此，在这篇文章中，我收集了一些关于奥运奖牌和国家指标的数据，并试图找出：

> 奥运会成功是否与国家财富指标相关？

让我们看看！🤸‍♀️

## 奥运会冠军是否出生在富裕家庭？

### 设置环境 💻

如往常一样，我们首先需要做的是打开一个新的 Jupyter Lab 笔记本——我将使用 Jupyter Lab，因为它与 Plotly 可视化库配合得很好。在所有其他事情之前，我们需要确保安装了必要的库。这些将是用于机器学习模型的`scikit-learn`（`sklearn`的一部分）和用于可视化的`Plotly`，我们可以通过 pip 轻松安装它们：

```py
pip install plotly scikit-learn
```

接下来，我们将这些库导入到我们的 Jupyter Lab 笔记本中，以及`pandas`、`sqlite3`、`numpy`和`math`，这些将帮助我们进行分析：

```py
import sqlite3
import pandas as pd
import numpy as np
import math

import plotly.express as px
import plotly.graph_objects as go

from sklearn.linear_model import Lasso
from sklearn.model_selection import train_test_split
from sklearn.metrics import r2_score, mean_squared_error
```

### 获取数据🍳

我将利用这个[数据集](https://www.kaggle.com/datasets/youssefismail20/olympic-games-1994-2024?resource=download&SSORegistrationToken=CfDJ8F_DuqmsDTJPtLCFEKPd8dzS8DEPH8Yt1udOmB26MGm75iCs8AUqQ-FM3SF4KgRcLlmzyBf-ZVu-rC7O_Z-cPIjTGrVSzVfD3eX9MX9W8UAUOpdObkAhNTyswRtOFJohtrtvNblhxLXj8LfBdQy57SkhhA4tu98tVFqPcjHIqUWn2O8W7Md7yWBMyRl2FYOOpEIxrsL3ERuH8WZHb2TnAAgt44ajDMcYwitp53Yb6IasGD54rfLxXu0pvwHj60bn_IfmOsFYfkSAUymZGNF1AtTSyyMOw1q305XdzPKdt1I5Tva4qTZFn7Qkc7lAdJ4HkHaCbD-aCrNIg1H1DFuO_RkwhXkOew&DisplayName=Maria+Mouschoutzi&select=Olympic_Games_%281994-2024%29.db)，它包含了 1994 年至 2024 年所有奥运会的每个国家获得的奖牌数量信息。该数据集受[Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)许可，允许商业使用。

数据组织在一个 SQLite 数据库中，每个奥运会的比赛信息都存储在一个单独的表中。我们可以通过以下方式在 Python 中轻松访问数据库和相应的表：

```py
connection = sqlite3.connect('Olympic_Games_(1994-2024).db')
table_query = "SELECT name FROM sqlite_master WHERE type='table';"
tables = pd.read_sql_query(table_query, connection)
```

然而，提供的数据集没有包含关于每个事件是夏季奥运会还是冬季奥运会的信息，因此我尝试手动添加这些信息。

```py
# Years for Summer and Winter Olympics
summer_years = {
'1996', '2000', '2004', '2008', '2012', '2016', '2020', '2024'
}
winter_years = {
 '1994', '1998', '2002', '2006', '2010', '2014', '2018', '2022'
}
```

然后将所有内容合并成一个单独的数据框...

```py
all_tables_list = []

# Loop through all tables and load each into a dataframe
for table_name in tables['name']:

    query = f"select * from {table_name}"
    df = pd.read_sql_query(query, connection)
    parts = table_name.split('_')
    city = parts[0]  
    year = next((part for part in parts if part.isdigit() and len(part) == 4), None)  # Find the first 4-digit year

    if year in summer_years:
        season = 'Summer'
    elif year in winter_years:
        season = 'Winter' 

    df['City'] = city
    df['Year'] = year
    df['Season'] = season
    df['initial_table_name'] = table_name

    # Append dataframe to the list
    all_tables_list.append(df)

combined_df = pd.concat(all_tables_list, ignore_index=True)
connection.close()
```

我们可以通过以下方式查看我们刚刚创建的数据框：

```py
combined_df.head()
```

![作者图片](img/efc028b852f5d508ab309494fd06008f.png)

作者图片

* * *

我还将利用世界银行开放数据提供的 GDP、人均 GDP、人口规模和按国家划分的贫困人口比例，这些数据在[CC-BY 4.0](https://datacatalog.worldbank.org/public-licenses?_gl=1*22t3du*_gcl_au*MTk2MTc2MTk1NS4xNzI0OTIxNDY1#cc-by)许可下。

GDP（国内生产总值）是指在一定时期内一个国家边界内生产的所有商品和服务的总货币价值，被认为是衡量一个国家经济的关键指标。

分别地，人均 GDP 代表一个国家每个人的平均经济产出。以这种方式，它提供了一个国家生活水平和经济生产力的近似衡量标准，尽管如此，它并没有考虑收入不平等。

贫困人口比例****表示一个国家每天生活在一定金额以下的人口百分比。在分析贫困人口比例时，我将利用 2017 年国际价格下的 2.15 美元、3.65 美元和 6.85 美元的指标。这些阈值有助于有效地区分极端贫困和中等收入国家面临的各种经济困难水平：

+   **每天 2.15 美元**：代表极端贫困，个人难以满足基本生存需求。

+   **每天 3.65 美元**：反映更高水平的贫困，常用于评估中低收入国家的贫困状况。

+   **每天 6.85 美元**：表明上中等收入国家的贫困状况，捕捉那些面临经济挑战但不是极端贫困的国家。

为了做到这一点，我分别下载了以下指数的历史数据，并以 XLS 格式格式化，将每个以下指标格式化为单独的工作表。

+   [GDP（当前美元）](https://data.worldbank.org/indicator/NY.GDP.MKTP.CD)

+   [人均 GDP（当前美元）](https://data.worldbank.org/indicator/NY.GDP.PCAP.CD)

+   [人口](https://data.worldbank.org/indicator/SP.POP.TOTL)

+   [每天 2.15 美元的贫困人口比例（2017 年 PPP）（人口百分比）](https://data.worldbank.org/indicator/SI.POV.DDAY)

+   [每天 3.65 美元的贫困人口比例（2017 年 PPP）（人口百分比）](https://data.worldbank.org/indicator/SI.POV.LMIC)

+   [每天 6.85 美元的贫困人口比例（2017 年 PPP）（人口百分比）](https://data.worldbank.org/indicator/SI.POV.UMIC.GP)

接下来，我将 XLS 文件加载到我的笔记本中：

```py
# Load country indicator data
file_path = 'country_indicators.xlsx'

gdp_df = pd.read_excel(file_path, sheet_name='GDP')
gdp_pc_df = pd.read_excel(file_path, sheet_name='GDP_PC')
pop_df = pd.read_excel(file_path, sheet_name='Population')
phr_685_df = pd.read_excel(file_path, sheet_name='PHR_6.85')
phr_365_df = pd.read_excel(file_path, sheet_name='PHR_3.65')
phr_215_df = pd.read_excel(file_path, sheet_name='PHR_2.15')
```

* * *

我还做了将奖牌数据集中的国家奥林匹克委员会（NOC）代码映射到经济指标数据集的 3 位 ISO 国家代码的脏活。

NOC 是代表参加奥运会的每个运动员团体的三位字母缩写。通常，NOC 与 3 位字母的 ISO 国家代码相同，但并非总是如此。一些 NOC 代表的是未完全被承认为独立国家的地区。例如，波多黎各、香港和关岛有自己的 NOC，并在奥运会上分别参赛，尽管它们分别是美国和中国领土。即使是与实际联合国国家对应的 NOC，NOC 代码和国家代码也并不总是相同 🤷‍♀️。例如，德国的 NOC 是‘GER’，但国家代码是‘DEU’。

因此，我尽力将 NOC 与相应的国家代码相匹配。这是我使用的映射——对于其他所有国家，我考虑 NOC 与 3 位字母的 ISO 国家代码相同。

```py
noc_to_iso_mapping = {
    'GER': 'DEU',  # Germany
    'SUI': 'CHE',  # Switzerland
    'NED': 'NLD',  # Netherlands
    'TPE': 'TWN',  # Chinese Taipei (Taiwan)
    'POR': 'PRT',  # Portugal
    'MAS': 'MYS',  # Malaysia
    'BRN': 'BHR',  # Bahrain
    'BUR': 'BFA',  # Burkina Faso
    'GRE': 'GRC',  # Greece
    'URU': 'URY',  # Uruguay
    'GRN': 'GRD',  # Grenada
    'SLO': 'SVN'   # Slovenia
}
```

最后，我将所有内容合并到一个单独的数据框中。为此，我认为每个奥运项目的奖牌数量应该与上一年度的国家指标相关联。例如，2024 年巴黎奥运会与 2023 年的国家指标相关联。对于奥运奖牌与国家指标之间的相关性分析，我只会关注夏季奥运会。

```py
# List of dataframes and corresponding value names
dataframes = {
    'gdp_df': 'GDP',
    'gdp_pc_df': 'GDP per Capita',
    'pop_df': 'Population',
    'phr_685_df': 'Poverty Headcount Ratio at $6.85 a day',
    'phr_365_df': 'Poverty Headcount Ratio at $3.65 a day',
    'phr_215_df': 'Poverty Headcount Ratio at $2.15 a day'
}

# For each Olympic year, map with the country indicators of the previous year
years_mapping = {str(int(year) - 1): year for year in summer_years}

# Loop through each dataframe
for df_name, value_name in dataframes.items():
    df = globals()[df_name] 
    df = df[['Country Code'] + list(years_mapping.keys())].copy()  # Select relevant columns
    df.rename(columns=years_mapping, inplace=True)  

    # Melt
    df_melted = df.melt(id_vars=['Country Code'], var_name='Year', value_name=value_name)

    # Add NOC using the NOC/ Coundty Code mapping
    df_melted['NOC'] = df_melted['Country Code'].map(noc_to_iso_mapping).fillna(df_melted['Country Code'])

    globals()[df_name + '_melted'] = df_melted  

# Merge everything into a single dataframe
combined_data = combined_df.copy()
melted_dfs = ['gdp_df_melted', 'gdp_pc_df_melted', 'pop_df_melted', 'phr_685_df_melted', 'phr_365_df_melted', 'phr_215_df_melted']

for melted_df_name in melted_dfs:
    melted_df = globals()[melted_df_name] 
    value_name = dataframes[melted_df_name.replace('_melted', '')] 

    combined_data = pd.merge(
        combined_data,
        melted_df[['NOC', 'Year', value_name]], 
        left_on=['NOC', 'Year'],
        right_on=['NOC', 'Year'],
        how='left'
    )
combined_data = combined_data.dropna().reset_index(drop = True)

country_code_mapping = gdp_df[['Country Code', 'Country Name']].drop_duplicates().set_index('Country Code')['Country Name'].to_dict()
combined_data['Country Code'] = combined_data['NOC'].map(noc_to_iso_mapping).fillna(combined_data['NOC'])
combined_data['Country Name'] = combined_data['Country Code'].map(country_code_mapping)
```

我们的数据框应该看起来像这样：

![作者图片](img/096c90fabfaa76e43499515374c3814a.png)

作者图片

* * *

### 谁赢得了所有的奥运奖牌？🏅

现在我们已经准备好了数据，让我们来看看今年奥运会——2024 年巴黎奥运会的奖牌分布。我们可以通过以下方式轻松创建一个堆叠条形图：

```py
# Filter 2024 Paris Olympics 
df_2024_paris = combined_df[(combined_df['Year'] == '2024') &amp; (combined_df['City'].str.lower() == 'paris')]
# Sort by total number of medals and only keep top 20 
top_20_countries = df_2024_paris.sort_values(by='Total', ascending=False).head(20)
# Melt
df_melted = top_20_countries.melt(id_vars=['NOC'], value_vars=['Gold', 'Silver', 'Bronze'], 
                                  var_name='Medal Type', value_name='Count')
# Custom fancy colors per medal type
custom_colors = {
    'Gold': 'GoldenRod',
    'Silver': 'Silver',
    'Bronze': 'Lightsalmon'
}
# Plotly stacked bar chart 
fig = px.bar(
    df_melted,
    x='NOC',
    y='Count',
    color='Medal Type',
    color_discrete_map=custom_colors,
    title='Top 20 Countries by Total Medal Counts for 2024 Olympics in Paris',
    labels={'Count': 'Medal Count', 'NOC': 'NOC'},
)
fig.show()
```

![作者图片](img/445a4829f6d709c175e6c460532d11d6.png)

作者图片

接下来，我研究了历史上获得最多奖牌的国家。为了有效地可视化这些数据，我绘制了历史上获得最多奖牌的前 5 个国家的**撞击图**。特别是，撞击图显示了每个变量在特定时间点的排名。因此，它使我们能够轻松地传达哪些国家在历史上主导着奥运奖牌榜。为了在 Plotly 中创建撞击图，我们将使用以下函数：

```py
def create_bump_chart_with_ranks(df, season, olympic_years, top_n=5):

    # Convert Year to numeric
    df['Year'] = pd.to_numeric(df['Year'])

    # Calculate total medals per NOC
    total_medals_df = df.groupby('NOC')['Total'].sum().reset_index()

    # Calculate ranks for top countries
    top_countries = total_medals_df.nlargest(top_n, 'Total')
    top_df = df[df['NOC'].isin(top_countries['NOC'])]
    top_df['Rank'] = top_df.groupby('Year')['Total'].rank(ascending=False, method='dense')
    top_df = top_df[top_df['Rank'] <= top_n]

    # Sort by year
    top_df = top_df.sort_values('Year')
    fig = go.Figure()

    # Add lines and markers for each country
    for country in top_df['NOC'].unique():
        country_df = top_df[top_df['NOC'] == country]
        fig.add_trace(go.Scatter(
            x=country_df['Year'],
            y=country_df['Rank'],
            mode='lines+markers+text',
            text=country_df['Rank'],
            textposition='top center',
            marker=dict(size=10, line=dict(width=2)),
            name=country
        ))

    fig.update_yaxes(autorange='reversed')

    # Adjust layout 
    fig.update_layout(
        title=f'Rank Changes Over Time for Top {top_n} Countries - {season} Olympics',
        xaxis_title='Year',
        yaxis_title='Rank (1 is highest)',
        yaxis=dict(tickmode='linear', tick0=1, dtick=1),
        xaxis=dict(
            type='linear',
            tickmode='array',
            tickvals=sorted(list(olympic_years)),  # Convert the set to a sorted list for tick values
            ticktext=[str(year) for year in sorted(list(olympic_years))]
        ),
        showlegend=True
    )
    fig.show()
```

然后，我分别绘制了夏季和冬季奥运会的成绩：

```py
summer_df = combined_df.loc[combined_df['Season'] == 'Summer'].copy() 
create_bump_chart_with_ranks(summer_df, "Summer", summer_years)
```

![作者图片](img/17817c9aec1388fde4d60791e2226ed6.png)

作者图片

撞击图显示，美国在夏季奥运会上一直保持领先地位。中国（CHN）和俄罗斯（RUS）也是一贯的强队，经常占据第二和第三的位置，直到 2022 年俄罗斯被禁止参加该赛事。

```py
winter_df = combined_df.loc[combined_df['Season'] == 'Winter'].copy() 
create_bump_chart_with_ranks(winter_df, "Winter", winter_years)
```

![作者图片](img/75991afaf3a545a912ae86ab3e1c1c1a.png)

作者图片

在冬季奥运会上，德国（GER）、美国和挪威（NOR）似乎是最主要的几个国家。

### 所有获奖者都富有吗？💰

首先，我研究了奖牌总数与不同国家指标之间的相关性。

```py
corr_df = combined_data[['Total', 'GDP', 'GDP per Capita', 'Population',
                         'Poverty Headcount Ratio at $6.85 a day',
                         'Poverty Headcount Ratio at $3.65 a day',
                         'Poverty Headcount Ratio at $2.15 a day']]

# Calculate correlation with country indicators
correlations = corr_df.corr()['Total'][1:] 
print(correlations)
```

![作者图片](img/c6a815657d2d52e8acb9d694f67a7eb3.png)

图片由作者提供

GDP 与奖牌总数之间存在强烈的正相关关系，表明 GDP 较高的国家往往能赢得更多奖牌，这可能是由于有更多的资源用于训练、设施和运动员发展。除此之外，人口规模与奖牌总数之间也存在中等程度的正相关关系。一个可能的解释是，人口较多的国家可能有更大的潜在运动员库，这有助于赢得更多奖牌。此外，与所有三个贫困人口比例都存在弱负相关关系，表明贫困率较高可能与赢得较少奖牌相关。

由于奖牌总数与国家 GDP 高度相关，我认为运行回归模型并查看其与数据的拟合情况也很有趣。

```py
features = ['GDP']
target = 'Total'

X = combined_data[features]
y = combined_data[target]

# Split training and test sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Lasso Regression model
lasso_model = Lasso(alpha=0.1) 
lasso_model.fit(X_train, y_train)
y_pred = lasso_model.predict(X_test)

# Evaluate
mse = mean_squared_error(y_test, y_pred)
rmse = math.sqrt(mse)
r2 = r2_score(y_test, y_pred)

print(f'MSE: {mse}')
print(f'RMSE: {rmse}')
print(f'R2: {r2}')
```

![图片由作者提供](img/117c8cfc50da4d8b1921bda02925f129.png)

图片由作者提供

R2 得分为 0.71，表明 GDP 与获得奖牌数之间存在中等强度的关系。MSE 为 205.82，RMSE 为 14.35，表明虽然模型捕捉了整体趋势，但 GDP 本身无法解释一些变异。尽管如此，GDP 无疑是每个国家获得奖牌总数的一个强大驱动力，

我们还可以在 Plotly 中绘制回归模型的结果：

```py
# Create scatter plot
fig = px.scatter(combined_data, x='GDP', y='Total', trendline='ols')

# Adjust layout
fig.update_layout(
    title='Relationship between Total Medals and GDP_total',
    xaxis_title='GDP_total',
    yaxis_title='Total Medals'
)
fig.data[1].update(line=dict(color='red', dash='dot'))
fig.show()
```

![图片由作者提供](img/dd72d2ea0a94e102037abe809364dd06.png)

图片由作者提供

最后，为了理解为什么贫困人口比例与奖牌总数之间没有更强的相关性，我将它们绘制在散点图上。特别是，贫困比率为$6.85 的值在图表的 x 轴上可视化，贫困比率为$3.65 的值通过气泡大小表示，贫困比率为$2.15 的值通过颜色刻度显示。

```py
hover_template = (
    "Country Name: %{customdata[1]}<br>"
    "Total Medals: %{y}<br>"
    "Year: %{customdata[0]}<br>"
    "City: %{customdata[2]}<br>"
    "Poverty Ratio at $6.85/day: %{x}<br>"
    "Poverty Ratio at $3.65/day: %{marker.size}<br>"
    "Poverty Ratio at $2.15/day: %{marker.color}<extra></extra>"
)
custom_data = combined_data[['Year', 'Country Name', 'City']]

# Create a bubble chart 
fig = px.scatter(
    combined_data,
    x='Poverty Headcount Ratio at $6.85 a day',
    y='Total',
    size='Poverty Headcount Ratio at $3.65 a day',  
    color='Poverty Headcount Ratio at $2.15 a day', 
    title='Bubble Chart: Medals vs. Poverty Headcount Ratios',
    labels={
        'Poverty Headcount Ratio at $6.85 a day': 'Poverty Ratio at $6.85/day',
        'Poverty Headcount Ratio at $3.65 a day': 'Poverty Ratio at $3.65/day',
        'Poverty Headcount Ratio at $2.15 a day': 'Poverty Ratio at $2.15/day',
        'Total': 'Total Medals',
    },
    size_max=30,  
    custom_data=custom_data 
)
fig.update_traces(hovertemplate=hover_template)
fig.update_layout(
    width=1400,   
    height=600    
)
fig.show()
```

![图片由作者提供](img/c4386da55b98491f508c883f1d60d267.png)

图片由作者提供

有趣的是，该图显示，历史上在奥运会上表现出色的中国和俄罗斯，在许多奥运会事件中也表现出较高的贫困人口比例。该图还显示，极端贫困率的国家，如埃塞俄比亚或乌兹别克斯坦，偶尔也能获得多个奖牌。

## 在我心中

那么，*奥运成功是否只为富裕国家所保留*？哦，我认为大部分是这样的。相关性分析清楚地表明，一个国家的 GDP 是推动该国在奥运会上表现的一个不可否认的主要因素。富裕的国家通常有更多的资源投资于体育基础设施、训练设施和运动员发展项目。然而，其他因素也起着至关重要的作用。例如，像俄罗斯或中国这样的国家，尽管贫困水平较高，但似乎将国家投资于体育项目、设施和运动员训练作为国家自豪感和国际声望的一部分。除此之外，特定的运动，如埃塞俄比亚的长跑或乌兹别克斯坦的摔跤，可以为资源非常有限的国家提供机会，因为它们有文化传统或自然天赋。然而，GDP 仍然是一个不容忽视的重要驱动因素。

* * *

✨感谢阅读！✨

* * *

## 喜欢这篇帖子？让我们成为朋友！

**📰***[Substack](https://datacream.substack.com/)*** 💌* **[Medium](https://medium.com/@m.mouschoutzi)*** 💼***[LinkedIn](https://www.linkedin.com/in/mariamouschoutzi/)*** ☕***[Buy me a coffee](http://buymeacoffee.com/mmouschoutzi)!*****

或者看看我的其他数据科学教程：

> [**从数据到仪表板：使用 Dash Leaflet 和 SeaRoute 可视化古代海上丝绸之路…**](https://contributor.insightmediagroup.io/from-data-to-dashboard-visualizing-the-ancient-maritime-silk-road-with-dash-leaflet-and-searoute-ac8a521ac4e9)
> 
> [**迈克尔·斯科特是世界最好的老板吗？**](https://contributor.insightmediagroup.io/was-michael-scott-the-worlds-best-boss-e5fd26074061)
