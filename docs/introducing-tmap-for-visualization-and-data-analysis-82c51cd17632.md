# 介绍 tmap 用于可视化和数据分析

> 原文：[`towardsdatascience.com/introducing-tmap-for-visualization-and-data-analysis-82c51cd17632`](https://towardsdatascience.com/introducing-tmap-for-visualization-and-data-analysis-82c51cd17632)

* * *

## 简介

并非每个数据科学家都必须在 Python 或 R 之间做出选择。我经常看到关于这个问题的讨论，有些令人烦恼，有些相当有趣。但事实是，现在和将来都会有许多数据科学家能够使用这两种语言，因为他们不需要部署任何东西或把整个应用程序上线。他们只需要分析一些数据，并创建一个简单的演示文稿，如果你愿意，就是老式的 PowerPoint。

最近，我需要这样做。我必须获取一些包含 *纬度* 和 *经度* 信息的几个数据点，分析这些点并构思出良好的数据故事来详细阐述我的见解。

我必须说我喜欢使用 R。我认为这种语言易于编码，并且包构建得相当好。我宝库中的一个就是 `tmap` 库。

> 我宝库中的一个库是 **`tmap`**。

**主题地图**，或简称为 `tmap`，是一个在 R 中构建的库，用于处理空间数据，其名称中的 *主题* 意味着我们可以使用气泡、面状图和图层等资源来自定义和可视化数据，基于 [图形语法](https://info5940.infosci.cornell.edu/notes/dataviz/grammar-of-graphics/)，因此与 `ggplot2` 类似，根据库创建者的说法。

在这篇帖子中，我们将回顾基础知识，帮助你快速掌握使用这个优秀工具构建地图，为你提供一个坚实的基础来创建可视化并继续学习以创建更完善的地图。

让我们导入一些库并开始工作。提醒一下，如果你没有这些库，只需使用 `install.packages("name_of_the_library")` 在你的 R Studio 中安装它。

```py
library(tidyverse) # for data manipulation
library(tmap) # for map visualization
library(sf) # for shapefile manipulation
```

## 基础知识

当使用 `tmap` 时，你需要有可以在地图上绘制的数据。通常，纬度和经度变量就足够了。但当然，如果你有一个包含每个需要可视化的区域的多边形形状文件的文件，这将大大有助于创建更完善的视图。

`tmap` 的最基本要求是它需要形状文件对象才能绘制某些内容。让我们看看如何创建它。

### 形状文件

*形状文件* 通常用于地理空间数据分析。这个对象就像一个数据框，但它可以存储诸如位置、几何形状和点、线或多边形的属性等向量。

为了更清楚地说明，想象一下，形状文件是一个数据集，它存储一个包含笛卡尔位置（点）、街道（线）或确定区域（多边形）的地图上的列。

有时候，你可能会在分析的开始阶段就有一个形状文件。以 `tmap` 库下 GPL 3.0 许可证中存在的 `World` 数据集为例。

```py
# Load the dataset "World"
data("World")

# Checking the data type
> class(World)
[1] "sf"         "data.frame"
```

这已经是一个形状文件。如果我们进一步查看数据，我们会看到它几乎就像一个常规数据集，但它增加了一个名为 `geometry` 的额外列，其中包含每个国家多边形的向量，这使得可以在地图上玩转和创建可视化。

![几何列：创建地图上每个国家形状的向量。图片由作者提供。](img/331d92e4287235ab62453c793fe0f93d.png)

几何列：创建地图上每个国家形状的向量。图片由作者提供。

现在让我们看看如何在 `tmap` 中使用那个文件。

### "Hello Plot"

`tmap` 中图表的 *Hello World* 简单。

我们将每个图表都以 `tm_shape()` 函数开始，该函数的作用是告诉库正在绘制哪个形状文件（`World`）。然后，我们必须添加（`+`）我们想要绘制的形状类型，在这种情况下是多边形。因此，我们使用 `tm_polygons`。这就是我们的第一个图表！

```py
# Plotting the World Map
tm_shape(World) +
  tm_polygons()
```

![第一个 tmap 图表。图片由作者提供。](img/bef880e094e0b7bb95978ba813776cae.png)

第一个 tmap 图表。图片由作者提供。

现在这个地图非常无聊，它没有告诉我们任何东西。从那里，我们需要继续添加更多参数和层，才能真正理解我们的数据。

### 渐变色地图

让我们从添加颜色开始。在 `tmap` 中创建一个 *渐变色* 地图相当简单。我们只需要将感兴趣的变量作为参数传递给 `tm_polygons`。

```py
# Plotting a coropleth of the World Map based on life expectancy
tm_shape(World) +
  tm_polygons(col= 'life_exp')
```

接下来是结果。

![按国家生活期望的渐变色地图。图片由作者提供。](img/66f50b645d7daf67ba1f2c488fe177e2.png)

按国家生活期望的渐变色地图。图片由作者提供。

注意到 `tmap` 甚至会自动添加按组分的图例。如果需要，这是可定制的，但很棒的是，库已经为我们做了这件事，因为它可以在数据探索过程中节省一些时间。

从上面的地图中，现在很容易看出人们在哪里生活得更久，比如澳大利亚、日本、北美和西欧。看到整个美国现在几乎全部超过 60 岁左右，这真是个令人愉快的事情。

### 添加其他元素

如前所述，`tmap` 是关于层级的。向我们的图表中添加元素很容易。继续在 *World* 图表上，让我们添加一些更多元素。

我们可以添加一些大小根据人口变化的正方形。以下是创建该视图的方法：我们只需添加 `tm_dots` 函数并传递 `size= 'pop_est'` 参数。在代码中，我们还在 `alpha` 中添加了一些不透明度，并将默认的圆形形状改为正方形。

```py
# "Hello Plot" with colors and squares
tm_shape(World) +
  tm_polygons(col= 'life_exp') +
  tm_dots(size= 'pop_est', alpha=0.5, shape=15)
```

![渐变色和点。图片由作者提供。](img/e198fd64ec1d7141fe5bbb55cbf76ac5.png)

渐变色和点。图片由作者提供。

我们可以玩转这些元素，比如添加不同的调色板（`palette`），使用 `scale` 参数通过数字乘以符号大小。添加文本同样简单，使用 `tm_text`。

```py
# Plot with many elements
tm_shape(World) + #main shape
  tm_polygons(col= 'life_exp') + #polygon for choropleth
  tm_dots(col= 'black', size= 'pop_est', scale=2.5, alpha=0.5, shape=15) + # squares
  tm_text(text= 'iso_a3', size=0.5, just = 'bottom') #text
```

![渐变色、点和文本。图片由作者提供。](img/b502f22476e2fe4973c8d8b23b67ad99.png)

面图、点状图和文本。图片由作者提供。

这张图形显然很繁忙，甚至有些令人眼花缭乱，但这只是为了展示可能性。

在继续我们的分析时，我们可以质疑*是什么使得一些国家的预期寿命高于其他国家？* 可能是人均 GDP 在影响它。从逻辑上思考，如果一个人有更多的钱，那么他们能够负担更好的医疗保健是可以预期的。

那么，让我们并排绘制两个面图并比较预期寿命和人均 GDP。我们可以使用`tm_facets`函数做到这一点。

```py
# Plot with facet
tm_shape(World) + #main shape
  tm_polygons(col= c('gdp_cap_est', 'life_exp'), 
              style='quantile', palette= 'Blues') + #polygon for choropleth
  tm_facets(nrow=2)
```

代码将显示以下图形。

![使用 tmap 进行分面：轻松比较预期寿命和人均 GDP。图片由作者提供。](img/b55e1cca18ed9cdc9b25e07cf8b982c0.png)

使用 tmap 进行分面：轻松比较预期寿命和人均 GDP。图片由作者提供。

通过这个结果，更容易看到两个变量之间的相似性。那些人均 GDP 较深的蓝色国家，很多时候也会用较深的蓝色阴影来表示预期寿命。

### 添加交互性

到目前为止，我们只使用了`tmap`的`"plot"`模式。但更有趣、更华丽的是，这个包还提供了交互式地图。要使用它，我们只需在绘制任何图形之前运行此代码。

```py
tmap_mode("view")
```

然后，当我们再次运行最后一段用于面图代码——但现在只是将国家代码、预期寿命和人均 GDP 添加到`popup.vars`中，这里就是交互式结果。

```py
# Plot with facet
tm_shape(World) + #main shape
  tm_polygons(col= c('gdp_cap_est', 'life_exp'), 
              style='quantile', palette= 'Blues',
              popup.vars=c(Country= 'iso_a3', Life_Exp= 'life_exp', GDP_capita='gdp_cap_est')) + #polygon for choropleth
  tm_facets(nrow=2)
```

![Tmap 交互模式。图片由作者提供。](img/6e0407a3ab597268df8d26335f01ad85.png)

Tmap 交互模式。图片由作者提供。

这是这个库我最喜欢的功能之一。让我们继续前进。

## 分析伦敦的汽车事故

我们知道并非每个数据集都会是形状文件。事实上，大多数都不是。因此，我们必须有一种方法来处理只提供经纬度变量的数据集。这就是`sf`包派上用场的地方。

以这个数据框**[UrbanGB](https://archive.ics.uci.edu/dataset/550/urbangb+urban+road+accidents+coordinates+labelled+by+the+urban+center)**为例，它包含大不列颠的城市道路事故坐标，可在 UCI 存储库的 Creative Commons 许可下获得。

由于数据量相当大，我只为伦敦的一个小部分进行了过滤，仅用于教育目的。

```py
# Load accidents lat/long and labels datsets
df <- read_csv(path, col_names = c("Longitude", "Latitude"))
labels <- read_csv(path2, col_names = c("labels"))

# Bind both datasets and filter to part of London
df2 <- df %>% 
  bind_cols(labels) %>% 
  filter(Latitude > 51.49 &amp; Latitude < 51.55 &amp;
            Longitude > -0.20 &amp; Longitude < -0.02)
```

![数据集提取。图片由作者提供。](img/1d1504d269b68b6d96a02b4aa81d34ef.png)

数据集提取。图片由作者提供。

一旦被加载为`df2`，类别类型是*tibble*，它不会被`tmap`读取。如果我们尝试绘制一个基本形状，它将不起作用。

```py
# error
tm_shape(df2) +
  tm_dots(col= 'label')

Error: Object df2 is neither from class sf, stars, Spatial, Raster, 
nor SpatRaster.
```

为了解决这个错误，我们可以简单地将数据转换成*形状文件*。使用`st_as_sf()`函数来做这件事很简单，我们给出数据集名称，`coords`是纬度和经度坐标变量，而`crs`参数是地理空间坐标系统的代码，4326 是最常用的 GPS 代码。

```py
# We must transform the file to a Shapefile object
sf_df <- st_as_sf(x = df2, 
                  coords = c("Longitude", "Latitude"), 
                  crs = 4326)
```

一旦我们运行代码，我们将有一个新的变量 `geometry`，它是特定 *经纬度* 位置的矢量，并且数据类现在是 *shapefile*。

![从数据集创建的 shapefile。图片由作者提供。](img/45b87cbdca90532fe1a00ce58bb77c6d.png)

从数据集创建的 shapefile。图片由作者提供。

我们已经准备好绘制点。使用相同的代码，我们可以绘制伦敦市中心发生车祸的位置的点。

```py
# plot points
tm_shape(sf_df) +
  tm_dots(alpha=0.2, col='red', 
          border.col='gray90', #border color 
          border.alpha=0.1) #border opacity
```

![伦敦市中心的车祸。图片由作者提供。](img/f56e62b18302dad982c578b0c7fa5d36.png)

伦敦市中心的车祸。图片由作者提供。

接下来，我们将添加一些旅游景点作为参考。我们可以通过加载一个新的数据集 `attractions`，将其转换为 shapefile，并在 `tmap` 代码中添加一个新的 shape 来实现这一点。

```py
# Load the attractions file
attractions <- read_csv(path3)

# Transform to Shapefile for plotting
attractions_sf <- st_as_sf(x = attractions, 
                  coords = c("longitude", "latitude"), 
                  crs = 4326)

# plot points
tm_shape(sf_df) + # car accidents data
  tm_dots(alpha=0.3, col='red', #dots configs for the car crashes
          border.col='gray90', 
          border.alpha=0.1) +
  tm_shape(attractions_sf) + #attractions data
  tm_symbols(size = 2, col='blue') #config for the attractions points
```

下面的地图是上述代码将显示的内容。请注意，由于我们绘制了 **两个 shapefile**，我们获得了添加或从可视化中删除图层的能力。

![包含多个 shapefile 的 Tmap：图层。图片由作者提供。](img/32c43d6e73c5c274f5b3eadd849e1875.png)

包含多个 shapefile 的 Tmap：图层。图片由作者提供。

进一步来说，我们可以使用函数 `tm_markers()` 来绘制按邻近性分组的点。它显示落入某个区域内的点的总和。

```py
# plot markers
tm_shape(sf_df) +
  tm_markers(size=0.25, alpha=0.75)+
  tm_shape(attractions_sf) + #attractions data
  tm_symbols(size = 2, col='blue') #config for the attractions points
```

交互性非常出色，使人们能够了解事故发生较多或较少的子区域，并上升到街道级别。

![tm_markers() 动作。图片由作者提供。](img/97372a100158565d59afacb94e9f1e45.png)

tm_markers() 动作。图片由作者提供。

人们可以找到一个有问题的角落，例如，例如 *Marylebone Road* 与 *Baker Street* 的交汇处，那里我们记录了 34 起事故。

![街角车祸。图片由作者提供。](img/e2f08de91c42c0b88d6cbf27487ea9d8.png)

街角车祸。图片由作者提供。

### 缓冲区分析

此外，还有最后一件事要做，那就是快速缓冲区分析。缓冲区分析是指我们确定一个位于指定距离内的点周围区域。这就是缓冲区。

> **缓冲区分析是指我们确定一个位于指定距离内的点周围区域**。

这种类型的分析对我们来说可能很有趣，可以看到事件是如何围绕我们的兴趣点发生的。在这种情况下，伦敦旅游景点周围发生了多少车祸。

这里的代码只从 `attractions` 中提取经纬度，然后我们创建一个 `SpatialPoints` 对象，接着进行到欧几里得点的转换（`spTransform`），以便缓冲函数能够工作。然后我们使用 `gBuffer` 创建缓冲区，以 500 米的半径围绕景点。

```py
# To use buffer analysis, we need just lat/long info in a Shapefile
attr_latlong <- attractions %>% select(-1)

# Convert to Shapefile
attr <- SpatialPoints(coords = attr_latlong,
                          proj4string = CRS("+proj=longlat"))

# Convert distances to euclidean, for gBuffer function to work properly
attr_UTM <- spTransform(x = attr,
                            CRSobj = CRS("+init=epsg:22523"))

# Buffer Analysis: distance from a point
buffer_attractions <- gBuffer(spgeom = attr_UTM,
                              width = 500,
                              byid = TRUE)
```

我们可以使用 `buffer_attractions` 对象在一个 shape 中将其绘制到图形中。

```py
# Plot graphic + buffer
tm_shape(buffer_attractions) + # buffer
  tm_borders(col = "darkred") + #buffer border
  tm_fill(col = "blue",  alpha = 0.1)+ #buffer fill
  tm_shape(attractions_sf) + # attractions  
  tm_dots(size=0.5, col='blue')+ # attractions points
  tm_shape(sf_df) + # car accidents data
  tm_dots(alpha=0.3, col='red', #dots configs for the car crashes
          border.col='gray90', 
          border.alpha=0.1)
```

因此，这就是结果。

![车祸 + 旅游景点 + 缓冲区。图片由作者提供。](img/2be4983b38c34dd2263766851d26f600.png)

汽车事故 + 旅游景点 + 缓冲区。图由作者提供。

这是一个信息丰富的观点。英国广播公司大厦、威斯敏斯特教堂和议会大厦是我们注意到更多事故重叠缓冲区的地方。

最后，让我们看看分析完成后如何导出地图。

### 保存地图

要保存地图，代码相当简单。我们可以使用 `tmap_save()` 函数，文件名使用的扩展名将决定地图是否是交互式的。

```py
# Saving Maps
to_save = tm_shape(sf_df) +
  tm_markers(size=0.25, alpha=0.75)+
  tm_shape(attractions_sf) + #attractions data
  tm_symbols(size = 2, col='blue') #config for the attractions points

# save an image
tmap_save(to_save, filename = "My_Map.png")

# save as interactive HTML file
tmap_save(to_save, filename = "My_Map.html")
```

![本地保存的文件。图由作者提供。](img/39e76d741035d3e5ed101ed80f5569aa.png)

本地保存的文件。图由作者提供。

## 在你离开之前

这是对 `tmap` 的简要介绍，它是 R 语言的一个优秀的地图库。

该库在涉及地理空间数据的许多分析中非常有用，因为它提供了易于使用的强大功能。基本上，我们只需要一个 shapefile。其余的只是根据需要构建图层。

作为总结：

+   地图需要一个 shapefile 才能工作

+   基本绘图由一个 shapefile 和一个几何形状组成，例如 `tm_shape() + tm_dots()`

+   多边形是地图上的区域

+   线是河流或街道

+   点是位置（经纬度）

+   `tmap_mode('plot')` 用于简单的绘图，静态的。

+   `tmap_mode('view')` 用于交互式绘图。

这里是 GitHub 上的代码：

> [**Studying/R/TMAP at master · gurezende/Studying**](https://github.com/gurezende/Studying/tree/master/R/TMAP)

如果你喜欢这个内容，请关注我获取更多内容，并订阅我的通讯。

> [**Gustavo Santos – Medium**](https://gustavorsantos.medium.com/)

还可以在 LinkedIn 上找到我，[这里](https://www.linkedin.com/in/gurezende/).

## 参考文献

> [**UCI 机器学习仓库**](https://archive.ics.uci.edu/dataset/550/urbangb+urban+road+accidents+coordinates+labelled+by+the+urban+center)
> 
> [**RPubs**](https://rpubs.com/gzbib/ghida)
> 
> [**tmap: vignettes/tmap-getstarted.Rmd**](https://rdrr.io/cran/tmap/f/vignettes/tmap-getstarted.Rmd)
> 
> [**Shapefile**](http://tinyurl.com/shapefile-definition)

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FKwy-7rb3v-A%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DKwy-7rb3v-A&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FKwy-7rb3v-A%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FKwy-7rb3v-A%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DKwy-7rb3v-A&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FKwy-7rb3v-A%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)
