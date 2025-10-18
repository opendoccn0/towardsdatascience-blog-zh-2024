# 使用 Pydeck 可视化 3D 空间数据

> 原文：[`towardsdatascience.com/visualizing-3d-spatial-data-with-pydeck-b7f58a936c67`](https://towardsdatascience.com/visualizing-3d-spatial-data-with-pydeck-b7f58a936c67)

在这篇文章中，我想向您介绍一个名为 [PyDeck](https://deckgl.readthedocs.io/en/latest/) 的 Python 包，这是一个在 Python 中创建 3D 地图的优秀工具。作为一个例子，我将使用覆盖布达佩斯市的 3D 建筑模型数据库。

*所有图像均由作者创建。*

## 访问建筑数据

数据来源于公开可用的 [布达佩斯开放数据图集](https://atlo.team/boda/)，您可以通过此处访问。虽然网站使用匈牙利语，但一旦您找到“Épületmagasság”部分并点击以“geojson”开头的按钮，您应该能够下载 geojson 文件，该文件用英语和 Python 都可以很好地阅读。

![来源](img/a70446f1a4d0fb8bebc3833b7e1b1dce.png)

来源

快速下载后，让我们打开文件并快速浏览一下：

```py
# import geopandas 
import geopandas as gpd

# parse the building height data set
gdf = gpd.read_file('epuletmagassag.geojson')
gdf.plot()
len(gdf)
```

此单元格的输出：

![](img/5aeccc6f0e4663d7f620edb7aab9712c.png)

图像显示，建筑占地面积——总共超过 350k 个——散布在布达佩斯市各处。现在，让我们直接快速查看数据结构：

```py
gdf.head(3)
```

![](img/801fec3202007dbf77256ec8e6e7d26e.png)

为了进一步使用，从这个表格中提取两个信息：包含建筑高度信息的 DN 列，以及包含建筑占地面积几何形状的几何信息。

## 数据准备

一旦您解析了包含 350k 行的 GeoDataframe，您也会意识到对于快速演示来说，这有点太多了。所以，为了确保我们可以专注于这里的一个酷炫且高效的视觉，我决定将数据集缩小到布达佩斯市中心的第 5 区。为此，让我们使用 [OSMnx](https://osmnx.readthedocs.io/en/stable/) 下载该区的行政边界，然后切割出相应的占地面积。

```py
#Import all the libraries we use
import osmnx as ox  

# Download the administrative boundary of the 1st district of Budapest
admin_district = ox.geocode_to_gdf('5th district, Budapest')
admin_district.plot()
```

第 5 区的轮廓：

![](img/0ea294f31dc17f242793cba22a4ab81a.png)

```py
# filter out the bulding footprints that fall into my selected districts
gdf2 = gpd.overlay(gdf, admin_district)

len(gdf2)
```

这个叠加的 GeoDataFrame 显示我们成功过滤了数据——现在我们只有大约 8k 个占地面积。

顺便说一下，以下快速直方图告诉我们，在该区域内只有三个占地面积超过 60 米——经过数据框过滤后，结果是两座建筑——大教堂和议会。与我当地的知识相匹配，确实，它们是该地区的两个标志性——也是最高的——建筑。

```py
gdf2.DN.hist()
gdf2[gdf2.DN>60][['DN', 'name_1']]
```

![](img/2478057f5eea8d97327d69932c15d210.png)

## 创建可视化

首先，让我们通过将每个建筑的颜色设置为红色来创建一个更基本的 3D 建筑地图版本。使用 Pydeck 时，最好使用 RGB 代码。此外，通过更改 view_state，我们可以设置地图的中心以及缩放级别。

```py
import pydeck as pdk

layer = pdk.Layer(
    'PolygonLayer',
    data=gdf2,
    get_polygon='geometry.coordinates',
    extruded=True,
    get_elevation='DN',  
    get_fill_color = [255, 0, 0],
)

view_state = pdk.ViewState(
    latitude=47.499919,
    longitude=19.0530236,
    zoom=13, 
)

# Create the 3D map
r = pdk.Deck(layers=[layer], initial_view_state=view_state)
r
```

![](img/f597886d0ce0bac6b343a92e86b6a00f.png)

然后，我们可以进一步微调图表，例如，通过改变高度比例尺使高度差异更加明显，导出一个缩放参数，我们可以将其纳入着色中。这样，我们可以根据任何参数着色建筑模型，或者改变线条颜色。

```py
import math

# do the scaling
max_val = max(gdf2.DN)
gdf2['scaled'] = [0.2 + (d/max_val) for d in gdf2.DN.to_list()]

# add the data
layer = pdk.Layer(
    'PolygonLayer',
    data=gdf2,
    get_polygon='geometry.coordinates',
    extruded=True,
    get_elevation='DN', 
    elevation_scale=4,  
    get_line_color=[255, 255, 255],
    get_fill_color="[255, 0, scaled * 255]"

)

# set the view state
view_state = pdk.ViewState(
    latitude=47.499919,
    longitude=19.0530236,
    zoom=13, 
)

# Create the 3D map
r = pdk.Deck(layers=[layer], initial_view_state=view_state)
r
```

![](img/042cd7bb14c36b15eeb4e95914c76909.png)

最后，通过调整相机方向设置进一步微调视图状态，并将输出保存为 html 文件。

```py
import math

# do the scaling
max_val = max(gdf2.DN)
gdf2['scaled'] = [0.2 + (d/max_val) for d in gdf2.DN.to_list()]

# add the data
layer = pdk.Layer(
    'PolygonLayer',
    data=gdf2,
    get_polygon='geometry.coordinates',
    extruded=True,
    get_elevation='DN', 
    elevation_scale=4,  
    get_line_color=[255, 255, 255],
    get_fill_color="[255, 0, scaled * 255]"

)

# set the view state
view_state = pdk.ViewState(
    latitude=47.499919,
    longitude=19.0530236,
    zoom=14, 
    pitch=45, # controls the angle of the camera relative to the ground
    bearing = 30 # controls the rotation of the camera around the vertical axis

)

# Create the 3D map
r = pdk.Deck(layers=[layer], initial_view_state=view_state)
r.to_html('test.html') 
r
```

![](img/0ddb12edce2f6ed73c51e1c9de198ea5.png)

## 结论

正如这个示例所示，Python 在创建揭示各种洞察力的视觉图中可以出人意料地有用，例如三维空间中的建筑高度和其他参数。

如果你想进一步提高你的地理空间 Python 技能，请查看我的全新书籍，**[地理空间数据科学基础 – 101 实用 Python 技巧和窍门！](https://www.amazon.com/dp/B0DJ2HBWJY)**
