# 从数据到仪表板：使用 Dash Leaflet 和 SeaRoute 可视化古代海上丝绸之路…

> 原文：[`towardsdatascience.com/from-data-to-dashboard-visualizing-the-ancient-maritime-silk-road-with-dash-leaflet-and-searoute-ac8a521ac4e9`](https://towardsdatascience.com/from-data-to-dashboard-visualizing-the-ancient-maritime-silk-road-with-dash-leaflet-and-searoute-ac8a521ac4e9)

![由 Annie Spratt 在 Unsplash 上拍摄的照片](img/05233d96642035a3fdd1e04bc06ae926.png)

由 [Annie Spratt](https://unsplash.com/@anniespratt?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 拍摄的照片

我在攻读博士学位的过程中遇到的一个棘手的问题是为船只从一个港口到另一个港口的航线创建一个交互式地图可视化。从起点港口到目的地港口的航线应该是一条完全在海上行驶的路径，而不穿越任何陆地。令人惊讶的是，这个看似简单的任务在尝试从头开始用 Python 实现（🤷‍♀️）时证明相当具有挑战性。虽然有一些商业解决方案，如 Marine Traffic，可以执行类似任务，但我长时间寻找开源替代方案，但一直未能找到。最终，在 2022 年底，SeaRoute 库发布了 Python 版本（之前它只适用于 Java），这使我的生活变得容易多了。在这篇文章中，我将指导你通过创建一个交互式地图可视化过程，允许你使用 Dash Leaflet 和 SeaRoute Python 库显示海路。

* * *

## Dash、Dash Leaflet 和 SeaRoute 是什么？

Dash 是一个强大的 Python 框架，用于构建交互式仪表板，它基于 React.js 构建，并集成了 Python 的所有计算能力。如果你想快速了解 Dash 是什么以及你可以用它做什么，以及如何创建你的第一个 Dash 应用程序并让它运行起来，你可以看看我之前写过的这篇文章。如果你是 Dash 的新手，我建议你先阅读这篇文章…

> [**从数据到仪表板：使用 Dash 可视化 NBA 球员统计数据 🏀**](https://betterprogramming.pub/from-data-to-dashboard-visualizing-nba-player-stats-with-dash-a382150263a2)

在这篇文章中，我将展示如何使用 Dash Leaflet 库，以及 SeaRoute 库，以古代海上丝绸之路路线为例。

Dash Leaflet 是一个广泛的地图可视化 Python 库，它允许你将交互式 Leaflet 风格的地图集成到 Dash 应用程序中——在 Dash 生态系统中基本上是 Leaflet.js 的包装器。它提供了创建和自定义地图的组件，具有各种功能，如标记、多边形、弹出窗口和图层。

SeaRoute 是一个用于计算海上两点之间路径的 Python 库——比如说，例如在休斯顿和鹿特丹港口之间。看起来，为了在 Python 中从头开始计算这个路径，你需要做一些疯狂的事情，比如获取代表海洋区域的海洋形状文件（例如 [Maritime Boundaries](https://github.com/lifewatch/marineregions-issues)），并在地图上绘制它们，然后计算起点和终点之间的测地线路径，并将其限制为仅穿越那些海洋区域。这是一个相当复杂的工作，主要是因为目前还没有一个统一、标准的数据来源，因为每个国家可能以不同的格式和来源提供自己的数据，在某些情况下数据可能不完整。如果你问我，这似乎只是为了可视化而做的大量工作。那么，一个需要美丽地图可视化的女孩在这个生活中应该做什么呢😠？幸运的是，SeaRoute 库在 2022 年底发布解决了这个问题，使我们能够轻松地计算用于可视化的海上路径，如下面的地图所示😇。

![计算海上两点之间的路径（图片由作者提供）](img/ac3991ff05bbfb55a940beee65fdec70.png)

计算海上两点之间的路径（图片由作者提供）

因此，我在这篇帖子的剩余部分的目标是：

1.  使用 SeaRoute 计算海上两点之间的路径坐标，

1.  使用 Dash Leaflet 在地图上可视化路径，

1.  将一切整合到 Dash 应用中，

同时使用海上丝绸之路路线作为例子。

让我们开始吧！🤸‍♀️️

* * *

## 那么，海上丝绸之路呢？

海上丝绸之路（[Maritime Silk Road](https://en.wikipedia.org/wiki/Maritime_Silk_Road)）是古代连接亚洲、非洲和欧洲大陆上各种文明的重要海上贸易路线。它是更广泛且更知名的丝绸之路网络的一部分，该网络包括陆地和海上路线，并促进了东西方之间的贸易、文化交流和思想、技术的传播。

起源于中国汉朝（公元前 206 年 – 公元 220 年），海上丝绸之路在唐朝（618–907 年）和宋朝（960–1279 年）达到顶峰。中国船员冒险穿越南海和印度洋，与东南亚、印度、阿拉伯半岛、东非以及更远地区的商人进行丝绸、瓷器、茶叶和其他商品的贸易。作为回报，中国进口香料、贵金属、宝石和异国商品，丰富了其文化和经济。海上丝绸之路的衰落始于 14 世纪左右，随着海上贸易路线的改变和新贸易路线的出现。到 17 世纪，传统的丝绸之路和海上丝绸之路路线在很大程度上已经消失，因为新的全球贸易路线出现，欧洲占据了主导地位。

沿着海上丝绸之路的一些指示性路线（我们将在本帖的剩余部分在地图上可视化）包括：

+   泉州 > 马六甲 > 卡利卡特 > 亚丁 > 亚历山大

+   广州 > 马尼拉 > 文莱 > 苏门答腊 > 雅加达 > 新加坡

+   杭州 > 宁波 > 长崎 > 釜山 > 福冈 > 大阪

+   广州 > 河内 > 岘港 > 新加坡 > 科伦坡 > 马斯喀特

+   厦门 > 台湾 > 冲绳 > 横滨 > 神户 > 长崎 > 釜山

SeaRoute 库还提供了其他一些有趣的计算。例如，我们可以计算路线的长度或给定速度的旅行持续时间。对于这篇帖子，让我们考虑一艘中国古船（在海上丝绸之路时期常用的船只）以平均 5 节的速度航行。

![康熙皇帝巡视，18 世纪初，清朝，中国。（公有领域 https://commons.wikimedia.org/wiki/File:Kangxi-Reise.jpg）](img/629127b1a78e5f6d172fd9c90899326d.png)

康熙皇帝巡视，18 世纪初，清朝，中国。（公有领域 [`commons.wikimedia.org/wiki/File:Kangxi-Reise.jpg`](https://commons.wikimedia.org/wiki/File:Kangxi-Reise.jpg))

* * *

## 构建我们的 Dash 应用程序

### 设置环境

在做任何事情之前，我们需要确保安装了必要的库。这些是 Dash、Dash-Leaflet 和 SeaRoute，我们可以使用 pip 轻松安装它们：

```py
pip install dash dash-leaflet searoute
```

然后，我们可以通过以下方式导入它们：

```py
import dash
from dash import dcc, html
import dash_leaflet as dl
from dash.dependencies import Input, Output
from searoute import SeaRoute
```

接下来，我们可以简单地通过以下方式初始化一个空的 Dash 应用程序实例：

```py
app = dash.Dash(__name__)
```

通常，Dash 应用程序包括两个主要组件：布局和回调。布局组件定义了应用程序的视觉和结构部分，而回调组件描述了应用程序的交互性。但在进一步深入了解应用程序布局之前，我们需要确保所需的数据是可用的。

### 导入数据

首先，我创建了一个表格，其中包含一些海上丝绸之路的指示性港口，以及它们各自的坐标和简要描述。港口坐标是指示性的，并来源于 OpenStreetMap，在 Open Database License (ODbL) 下使用。

![海上丝绸之路的指示性港口（图片由作者提供）](img/0c399a37a1cfd84bd125bca3511ec726.png)

海上丝绸之路的指示性港口（图片由作者提供）

```py
 import pandas as pd

# Constructing the table with ports, coordinates, and descriptions
ports_data = {
    'Port': ['Aden', 'Alexandria', 'Brunei', 'Busan', 'Calicut', 
             'Colombo', 'Da Nang', 'Guangzhou', 'Hakata', 'Hangzhou',
             'Hanoi', 'Jakarta', 'Kobe', 'Malacca', 'Manila', 
             'Muscat', 'Nagasaki', 'Ningbo', 'Okinawa', 'Osaka',
             'Quanzhou', 'Singapore', 'Surabaya', 'Taiwan', 'Xiamen', 'Yokohama'],
    'Country': ['Yemen', 'Egypt', 'Brunei', 'South Korea', 'India', 
                'Sri Lanka', 'Vietnam', 'China', 'Japan', 'China',
                'Vietnam', 'Indonesia', 'Japan', 'Malaysia', 'Philippines',
                'Oman', 'Japan', 'China', 'Japan', 'Japan',
                'China', 'Singapore', 'Indonesia', 'Taiwan', 'China', 'Japan'],
    'Latitude': [12.799, 31.2001, 4.5353, 35.1796, 11.2588,
                 6.9271, 16.0544, 23.1291, 33.5904, 30.2741,
                 21.0285, -6.2088, 34.6901, 2.1896, 14.5995,
                 23.6102, 32.7467, 29.8683, 26.2041, 34.6937,
                 24.8798, 1.3521, -7.2575, 23.6978, 24.4798, 35.4437],
    'Longitude': [45.0289, 29.9187, 114.7277, 129.0756, 75.7804,
                  79.8612, 108.2022, 113.2644, 130.4017, 120.1551,
                  105.8542, 106.8456, 135.1955, 102.2501, 120.9842,
                  58.5922, 129.8734, 121.544, 127.6476, 135.5023,
                  118.5876, 103.8198, 112.7521, 120.9605, 118.0894, 139.638],
    'Description': ['Important hub on the Red Sea trade route', 'Major Mediterranean port, link to Europe', 'Key stop for spice trade, Islamic influence', 'Korean gateway to the Silk Road', 'Flourishing trade center, spice trade hub',
                    'Key port for Indian Ocean trade routes', 'Vital port during the Champa Kingdom', 'Ancient Chinese trading port, known as Canton', 'Important Japanese port for Silk Road trade', 'Grand Canal's end point, Silk production hub',
                    'Capital of Vietnam, ancient trading city', 'Capital of Indonesia, key port in Java', 'Important Japanese port, gateway to Kyoto', 'Strategic strait, crossroads of trade', 'Center of Spanish trade in Asia',
                    'Important Arabian Sea trading post', 'Japanese gateway to the world, Dutch trading', 'Major seaport, vital to Chinese trade', 'Key stopover for East Asia trade routes', 'Major Japanese port, historic trading center',
                    'Major Chinese port, key trade hub', 'Strategic strait, major trading post', 'Java's major port, key for Indonesian trade', 'Island stop for maritime trade', 'Historic Chinese port, gateway to Fujian', 'Major Japanese port, opened to foreign trade']
}

ports = pd.DataFrame(ports_data)
```

此外，我定义了一些我想在地图上可视化的指示性路线（港口序列），并将它们存储在一个 DataFrame 中：

```py
route_1 = ['Quanzhou','Malacca','Calicut','Aden','Alexandria']
route_2 = ['Guangzhou','Manila','Brunei','Surabaya','Jakarta','Singapore']
route_3 = ['Hangzhou','Ningbo','Nagasaki','Busan','Hakata','Osaka']
route_4 = ['Guangzhou','Hanoi','Da Nang','Singapore','Colombo','Muscat']
route_5 = ['Xiamen','Taiwan','Okinawa','Yokohama','Kobe','Nagasaki','Busan']

routes = pd.DataFrame({
    'Route': ['route_1', 'route_2', 'route_3', 'route_4', 'route_5'],
    'Port_Sequence': [route_1, route_2, route_3, route_4, route_5]
})
```

* * *

### 计算路线

为了形成所需的计算，我假设一个通用的 `route_var` 变量代表任何路线，并将该路线中包含的相应港口名称和坐标结构在一个 DataFrame 中。更具体地说，此代码最初遍历给定路线中的港口，并检索它们的坐标和描述。

```py
route_rows = [] 

for port in route_var: # Iterating over ports in route
  port_name = port
  lat = ports.loc[ports['Port'] == port, 'Latitude'].iloc[0]
  lon = ports.loc[ports['Port'] == port, 'Longitude'].iloc[0]
  row = {'Port': port_name, 'lat': lat, 'lon': lon}
  route_rows.append(row)

route_df = pd.concat([pd.DataFrame(row, index=[0]) for row in route_rows], ignore_index=True)
```

首先，从地图可视化开始，我们可以使用 Dash-Leaflet 库的 `dl.Marker()`、`dl.Tooltip` 和 `dl.LayerGroup()` 组件轻松创建一个地图对象，用于将港口作为标记进行可视化，如下所示：

```py
 # Create map object from calculated port markers
    markers = []
    for i in range(len(route_df)):
        # Create tooltip for each port marker
        tooltip = route_df.loc[i, 'Port'] + ', ' + ports.loc[ports['Port'] == route_df.loc[i, 'Port'], 'Description'].iloc[0]
        markers.append(  # Calculate markers
            dl.Marker(
                position=(route_df.loc[i, 'lat'], route_df.loc[i, 'lon']),
                children=[dl.Tooltip(tooltip)]
            )
        )
    cluster = dl.LayerGroup(children=markers)
```

![使用 Dash - Leaflet 获取的标记（图片由作者提供）](img/d0b9144bdc48613ee9a4cca6eeb31ace.png)

使用 Dash – Leaflet 获取的标记（图片由作者提供）

以这种方式，我们最初使用`dl.Marker()`创建标记，并使用`dl.Tooltip()`为每个选定路线的港口添加工具提示。然后，我们使用`dl.LayerGroup()`将这些标记组合成一个单独的图层组。`LayerGroup()`组件用于将多个地图元素（如标记）组合成一个单独的图层。这使我们能够集体管理和控制这些元素。例如，我们可以通过一个用户操作显示或隐藏所有标记，而不是逐个选择标记。

接下来进行海上路径计算，可以使用 SeaRoute 库实现，如下所示：

```py
# Calculate path at sea
markers_line = []
length = 0
duration_hours = 0
for i in range(0, len(route_df) - 1):
    origin = [route_df.loc[i, 'lon'], route_df.loc[i, 'lat']]
    destination = [route_df.loc[i+1, 'lon'], route_df.loc[i+1, 'lat']]
    searoutes_coords = sr.searoute(origin, destination, append_orig_dest=True, speed_knot=2)
    searoutes_coords_transposed = [[coord[1], coord[0]] for coord in searoutes_coords['geometry']['coordinates']]
    markers_line += searoutes_coords_transposed

    length += searoutes_coords['properties']['length']
    duration_hours += searoutes_coords['properties']['duration_hours']
duration_days = duration_hours / 24
```

如前所述，SeaRoute 库还允许我们计算各种其他属性，例如给定速度的路线距离和航行时间，如下所示。注意在`sr.searoute()`函数中速度是如何定义为`speed_knot = 5`的。

使用 SeaRoute 计算地图坐标后，我们可以使用`dl.Polyline()`组件在地图上可视化它们。此外，我们可以使用`dl.PolylineDecorator()`组件添加箭头以指示线路方向。我在`patterns`变量中从头定义了一个简单的箭头。

```py
# Create map object for calculated path at sea
line = dl.Polyline(
    positions=markers_line,
    smoothFactor=1.0,
    color='ForestGreen',
    weight=1,
    lineCap='round',
    lineJoin='round'
)
patterns = [dict(offset='5%', repeat='30px', endOffset='10%', arrowHead=dict(pixelSize=8, polygon=False, pathOptions=dict(stroke=True, color='ForestGreen', weight=1, opacity=10, smoothFactor=1)))]
dline = dl.PolylineDecorator(children=line, patterns=patterns)
```

![使用 SeaRoute 和 Dash – Leaflet 得到的航线（作者图片）](img/361d190c9005a2bc5aea5f7a189552d9.png)

使用 SeaRoute 和 Dash – Leaflet 得到的航线（作者图片）

此外，我认为为每个选定的路线重新计算地图的中心和边界是合适的。这样，地图将为用户每次选择的路线重新聚焦，确保标记和线路适当地显示。

```py
# Calculate bounds
min_lat = min(lat for lat, lon in markers_line) - 2
max_lat = max(lat for lat, lon in markers_line) + 2
min_lon = min(lon for lat, lon in markers_line) - 2
max_lon = max(lon for lat, lon in markers_line) + 2
bounds = [[min_lat, min_lon], [max_lat, max_lon]]

# Calculate centroid
x, y = zip(*markers_line)
centroid = [sum(x) / len(x), sum(y) / len(y)]
```

最后，我将所有这些元素封装到一个函数中。

```py
# Define function for calculating map markers and path at sea of route ports
def get_route_line(route_var):

    route_rows = [] 
    for port in route_var: # Iterating over ports in route
        port_name = port
        lat = ports.loc[ports['Port'] == port, 'Latitude'].iloc[0]
        lon = ports.loc[ports['Port'] == port, 'Longitude'].iloc[0]
        row = {'Port': port_name, 'lat': lat, 'lon': lon}
        route_rows.append(row)

    route_df = pd.concat([pd.DataFrame(row, index=[0]) for row in route_rows], ignore_index=True)

    # Create map object from calculated port markers
    markers = []
    for i in range(len(route_df)):
        # Create tooltip for each port marker
        tooltip = route_df.loc[i, 'Port'] + ', ' + ports.loc[ports['Port'] == route_df.loc[i, 'Port'], 'Description'].iloc[0]
        markers.append(  # Calculate markers
            dl.Marker(
                position=(route_df.loc[i, 'lat'], route_df.loc[i, 'lon']),
                children=[dl.Tooltip(tooltip)]
            )
        )
    cluster = dl.LayerGroup(children=markers)

    # calculate path at sea
    markers_line = []
    length = 0
    duration_hours = 0
    for i in range(0, len(route_df) - 1):
        origin = [route_df.loc[i, 'lon'], route_df.loc[i, 'lat']]
        destination = [route_df.loc[i+1, 'lon'], route_df.loc[i+1, 'lat']]
        searoutes_coords = sr.searoute(origin, destination, append_orig_dest=True, speed_knot=2)
        searoutes_coords_transposed = [[coord[1], coord[0]] for coord in searoutes_coords['geometry']['coordinates']]
        markers_line += searoutes_coords_transposed

        length += searoutes_coords['properties']['length']
        duration_hours += searoutes_coords['properties']['duration_hours']
    duration_days = duration_hours / 24

    # create map object for calculated path at sea
    line = dl.Polyline(
        positions=markers_line,
        smoothFactor=1.0,
        color='ForestGreen',
        weight=1,
        lineCap='round',
        lineJoin='round'
    )
    patterns = [dict(offset='5%', repeat='30px', endOffset='10%', arrowHead=dict(pixelSize=8, polygon=False, pathOptions=dict(stroke=True, color='ForestGreen', weight=1, opacity=10, smoothFactor=1)))]
    dline = dl.PolylineDecorator(children=line, patterns=patterns)

    # Calculate bounds
    min_lat = min(lat for lat, lon in markers_line) - 2
    max_lat = max(lat for lat, lon in markers_line) + 2
    min_lon = min(lon for lat, lon in markers_line) - 2
    max_lon = max(lon for lat, lon in markers_line) + 2
    bounds = [[min_lat, min_lon], [max_lat, max_lon]]

    # Calculate centroid
    x, y = zip(*markers_line)
    centroid = [sum(x) / len(x), sum(y) / len(y)]

    return cluster, dline, centroid, bounds, duration_daysThus
```

* * *

### 创建布局

定义了`get_route_line()`函数后，我们现在可以构建应用的布局组件。我的目标是创建一个类似于下面图片的布局：

![我们的 Dash 应用布局草图（作者图片）](img/bb9c5df0a1ce3833d50871642460b824.png)

我们的 Dash 应用布局草图（作者图片）

更具体地说，我想整合以下内容：

+   路线选择容器，包括一个下拉菜单用于选择路线，以及显示每条路线的信息，例如选定的路线、假设的船舶速度和估计的航行时间。

+   地图可视化，显示选定路线的港口和相应的海上路径。

下拉面板可以定义为如下：

```py
# Left pane for dropdown and route information
    html.Div([
        html.H1('Ancient Maritime Silk Road'),
        html.Div([
            dcc.Dropdown(
                id='route_dropdown',
                options=[{'label': route, 'value': route} for route in routes['Route']],
                placeholder='Select a route'
            )
        ], style={'display': 'block', 'height': '30%', 'justify-content': 'center', 'color': 'gray'}),
        html.Div(id='route_info', style={'height': '100%'})
    ], style={'display': 'inline-block', 'height': '100%', 'width': '15%', 'background-color': '#17408B', 'color': 'white', 'padding': '2%', 'position': 'relative'}),
```

更具体地说，下拉菜单由我们之前定义的路线 DataFrame 填充。此外，路线信息面板最初为空，并在我们从下拉菜单中选择路线后通过回调填充。

关于地图可视化，可以定义为如下：

```py
# Right pane for the map
    html.Div([
        dl.Map(children=dl.LayersControl(
            [
                dl.BaseLayer(dl.TileLayer(url='https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png'), id='map_base', checked=True, name='Base Map')
            ] +
            [
                dl.Overlay(children=[], id='route_lines', checked=True, name='Route Direction'),
                dl.Overlay(children=[], id='route_markers', checked=True, name='Ports')
            ]
        ), id='routess_map', zoom=3)
    ], style={'display': 'inline-block', 'height': '100%', 'width': '85%', 'background-color': 'white', 'box-sizing': 'border-box'})
]
```

注意 `dl.Map()` 组件如何包含我们选择的底图（通过 `dl.BaseLayer()` 组件定义）以及任何其他使用 `dl.Overlay()` 定义的地图对象。在这里，`dl.Overlay()` 初始为空，一旦我们使用之前定义的 `get_route_line()` 函数从下拉菜单中选择了一条路线，它将被填充。

最后，下拉菜单和地图容器都可以被纳入父容器中，分配给应用的布局组件：

```py
# Initiate Dash app
app = Dash(__name__)

# Define the layout
app.layout = html.Div([
    # Left pane for dropdown and route information
    html.Div([
        html.H1('Ancient Maritime Silk Road'),
        html.Div([
            dcc.Dropdown(
                id='route_dropdown',
                options=[{'label': route, 'value': route} for route in routes['Route']],
                placeholder='Select a route'
            )
        ], style={'display': 'block', 'height': '30%', 'justify-content': 'center', 'color': 'gray'}),
        html.Div(id='route_info', style={'height': '100%'})
    ], style={'display': 'inline-block', 'height': '100%', 'width': '15%', 'background-color': '#17408B', 'color': 'white', 'padding': '2%', 'position': 'relative'}),

    # Right pane for the map
    html.Div([
        dl.Map(children=dl.LayersControl(
            [
                dl.BaseLayer(dl.TileLayer(url='https://{s}.basemaps.cartocdn.com/light_all/{z}/{x}/{y}{r}.png'), id='map_base', checked=True, name='Base Map')
            ] +
            [
                dl.Overlay(children=[], id='route_lines', checked=True, name='Route Direction'),
                dl.Overlay(children=[], id='route_markers', checked=True, name='Ports')
            ]
        ), id='events_map', zoom=3)
    ], style={'display': 'inline-block', 'height': '100%', 'width': '85%', 'background-color': 'white', 'box-sizing': 'border-box'})
], style={'display': 'flex', 'height': '100vh', 'width': '100vw', 'position': 'fixed', 'margin': '-8px', 'justify-content': 'center', 'boxSizing': 'border-box'})
```

![Dash 应用的完整布局（图片由作者提供）](img/081ba7bf613827ca3ca0eb1eb64084d8.png)

Dash 应用的完整布局（图片由作者提供）

* * *

### 设置回调

现在我们已经设置了 Dash 应用的布局，我们的下一步是定义其交互性。当我们从下拉菜单中选择一条路线时，相应的标记和线条应该出现在地图上，以及相应的路线信息。这可以通过一个回调函数实现，如下所示：

```py
@app.callback(
    Output('route_markers', 'children'),
    Output('route_lines', 'children'), 
    Output('routes_map', 'center'), 
    Output('routes_map', 'bounds'),
    Output('route_info', 'children'),
    Input('route_dropdown', 'value')
)
def update_map_lines(selected_route):
    if selected_route is None:
        bounds = [[-50, -80], [50, 80]]
        centroid = [0, 0]
        return [], [], centroid, bounds, []
    else:
        route_var = routes.loc[routes['Route'] == selected_route, 'Port_Sequence'].iloc[0]
        cluster, dline, centroid, bounds, duration_days, length = get_route_line(route_var)

        route_name = selected_route.replace('_', ' ').title()
        route_info = [
            html.P([html.B("Route: "), route_name]),
            html.P([html.B("Distance: "), f"{length:.0f} km"]),
            html.P([html.B("Speed: "), "2 knots"]),
            html.P([html.B("Duration: "), f"{duration_days:.0f} days"]),           
        ]

        return cluster, [dline], centroid, bounds, route_info
```

此回调使用我们之前创建的 `get_route_line()` 函数来创建标记和线路地图对象，重新计算地图的中心和边界，以及计算要显示的路线信息。

* * *

### 测试应用

在定义了布局和回调组件之后，我们的应用就准备好了，我们可以通过编写以下代码来启动它：

```py
if __name__ == '__main__':
    app.run_server(debug=True)
```

然后，我们可以运行整个应用文件。如果一切操作正确，我们将得到如下所示的内容：

![](img/4262e4271a8b01c7b0a3eac6ea0fa95b.png)

✨看，就这样✨

Dash 应用在本地服务器上运行，可以通过显示的 URL 通过网页浏览器访问。这样，我们可以查看和调试我们应用的完整功能实例。

![我们的最终 Dash 应用（图片由作者提供）](img/25f33f2fc5c54a625020c0367dc112a5.png)

我们最终的 Dash 应用（图片由作者提供）

* * *

## 在我心中

在数据分析与可视化领域，像 Dash 这样的定制报告工具因其灵活性和易用性而越来越受欢迎。与提供许多预构建可视化选项的自服务工具（如 Power BI 或 Tableau）不同，Dash 提供了对报告设计和功能的完全控制。这使得能够创建完全定制的报告和可视化，以满足特定的用户需求。

例如，本文中展示的地图可视化如果使用现成的数据可视化工具创建，将会非常困难，甚至不可能。如果我们使用 Tableau 等工具，将需要分别计算和存储路线坐标，然后在地图上可视化它们。即使如此，创建一个有向线也会相当繁琐。这种程度的定制凸显了为什么 Dash 正越来越成为数据专业人士的首选。

* * *

✨感谢阅读！✨

* * *

## 喜欢这篇文章？让我们成为朋友吧！

**📰***[Substack](https://datacream.substack.com/)*** 💌* **[Medium](https://medium.com/@m.mouschoutzi)*** 💼***[LinkedIn](https://www.linkedin.com/in/mariamouschoutzi/)*** ☕***[请给我买杯咖啡](http://buymeacoffee.com/mmouschoutzi)!*****

或者，查看我的其他数据科学帖子：

> [**迈克尔·斯科特是世界最好的老板吗？**](https://contributor.insightmediagroup.io/was-michael-scott-the-worlds-best-boss-e5fd26074061)
> 
> [**能放下多少只宝可梦？**](https://contributor.insightmediagroup.io/how-many-pok%C3%A9mon-fit-84f812c0387e)
