# 使用 GeoPandas 精确比较地理区域

> 原文：[`towardsdatascience.com/precisely-compare-geographical-regions-with-geopandas-b7d4acadf83c`](https://towardsdatascience.com/precisely-compare-geographical-regions-with-geopandas-b7d4acadf83c)

### QUICK SUCCESS DATA SCIENCE

![一张用乌克兰面积着色的德克萨斯州地图（作者绘制）](img/c5d2e26fb3fbe233f18c8fc063d480fd.png)

一张用乌克兰面积着色的德克萨斯州地图（作者绘制）

我之前写过一篇关于如何通过叠加地图来比较地理区域大小，例如国家和州的文章。以下是一个使用德克萨斯州和乌克兰国家的例子：

![德克萨斯州和乌克兰叠加的地图（作者绘制）](img/879f9a56ad7449de65138d0f612ff5ae.png)

德克萨斯州和乌克兰叠加的地图（作者绘制）

这种方法很有效，除非区域形状有显著差异。例如，在以下图中，哪个更大：智利还是德克萨斯州？

![德克萨斯州和智利叠加的地图（作者绘制）](img/a9ddfb7b10b710bf705e6a737c9d3908.png)

德克萨斯州和智利叠加的地图（作者绘制）

这个问题导致 Medium 成员[Anurag](https://medium.com/@gusainanurag58)在文章上留下了以下（释义）评论：

> "是否可以用德克萨斯州的面积填充其他国家的区域？不同于只是将两个国家叠加在一起。我认为这样更容易观察和理解。"

这是一个有趣的建议，答案是肯定的。你可以做到。以下是一个例子，其中较大的区域智利被“填充”了德克萨斯州的面积：

![一张用智利面积着色的德克萨斯州地图（作者绘制）](img/a8763b97961c5c569dff40c44a861425.png)

一张用德克萨斯州面积着色的智利地图（作者绘制）

现在毫无疑问，智利比德克萨斯州大。当两个区域的形状非常不同或面积非常相似时，这是一个很实用的方法。

在这个*快速成功数据科学*项目中，我将向您展示如何使用 Python 将一个区域的地图用另一个区域的面积填充。

* * *

## 流程

这里是我们将使用的（非常）高级流程：

1.  获取两个区域的形状文件（多边形）

1.  计算它们的面积

1.  绘制最大区域的边界（地图）

1.  用彩色多边形填充地图

1.  逐渐减小多边形的大小，直到它和较小的区域一样大

我们将使用形状文件和 Python 的 GeoPandas 库来完成这些任务。有关形状文件和 GeoPandas 的概述，包括安装说明，请访问我的原始文章：

> [**使用 GeoPandas 比较国家大小**](https://towardsdatascience.com/comparing-country-sizes-with-geopandas-2ce027282ba0)

* * *

## 代码

以下代码以一个美国州和一个国家的 shapefile 为输入，确定哪个更大，并在较大区域的地图内绘制较小区域的面积，从左到右填充颜色。虽然这应该适用于大多数国家，但我们还将研究垂直方向的智利和加利福尼亚等国家和州的从下到上填充方法。

### 导入库

GeoPandas，就像 pandas 一样，建立在 Matplotlib 之上，因此我们将导入 Matplotlib 进行绘图。shapely 库将帮助我们移除着色区域，直到它与较小区域匹配。Matplotlib 和 shapely 都是 GeoPandas 的依赖项，并且与 GeoPandas 一起自动安装。

```py
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
import geopandas as gpd
from shapely.geometry import box
```

### 分配常量

为了方便，我们将在程序的顶部分配常量，这样它们将很容易找到和更改。这些包括状态和国家名称，一个用于从 3D 地球投影到 2D 地图的坐标参考系统（CRS），以及我们将用它来设置从着色多边形中剃去的切片宽度的整数。这个数字越大，切片越细，我们就能更准确地匹配较小区域的面积。

```py
# Constants
STATE = 'Texas'
COUNTRY = 'Chile'
CRS_STATE = 'EPSG:5070'  # Coordinate Reference System
CRS_COUNTRY = 'EPSG:20048'  # Coordinate Reference System
DIVISOR = 1_000  # Larger values increase accuracy and run time
```

> 参考之前提到的原始文章，了解更多关于坐标参考系统和 EPSG 代码的信息。
> 
> **提示**：要找到国家的 EPSG 代码，可以使用如“澳大利亚推荐的 EPSG 代码是什么？”之类的查询在线搜索。

### 选择和投影 shapefiles

GeoPandas 曾经附带[自然地球](https://www.naturalearthdata.com/) [公有领域](https://www.naturalearthdata.com/about/terms-of-use/)数据集，其中包含国家和州边界的 shapefiles。这已在 2024 年初被弃用，因此我们必须手动下载文件。

幸运的是，这很简单。只需导航到这个[网站](https://www.naturalearthdata.com/downloads/110m-cultural-vectors/)，然后点击下面高亮显示的黄色下载链接以获取州边界：

![点击高亮链接下载“州和省”shapefile（作者提供）](img/d3a2036cf88be0f5128d53dc48f86df5.png)

点击高亮链接下载“州和省”shapefile（作者提供）

要获取国家边界，点击下面的高亮链接：

![点击高亮链接下载“国家”shapefile（作者提供）](img/1fb95b6d60544ecb7388a27f4e5079b8.png)

点击高亮链接下载“国家”shapefile（作者提供）

将压缩文件移动到包含你的 Python 脚本或笔记本的文件夹中，然后运行以下代码：

```py
# Download the zipped files used below from:
# https://www.naturalearthdata.com/downloads/110m-cultural-vectors/
world = gpd.read_file('ne_110m_admin_0_countries.zip')
usa = gpd.read_file('ne_110m_admin_1_states_provinces.zip')

# Rename columns for consistency
world = world.rename(columns={'ADMIN': 'name'})

# Create GDFs for each region
state = usa[usa.name == STATE]
country = world[world['SOVEREIGNT'] == COUNTRY]

# Project to CRS
state = state.to_crs(CRS_STATE)
country = country.to_crs(CRS_COUNTRY)
```

国家 shapefile 被分配给`world`变量，并使用 GeoPandas 的`read_file()`方法加载。它太大，无法在这里显示，但如果你想查看内容，输入`world.head()`，就像你会为 pandas DataFrame 做的那样。

`world`和`usa` GeoDataFrame 分别使用不同的列名来表示国家和州的名称。这将在以后变得不方便，因此我们将`world`列名（"ADMIN"）设置为"name"。

接下来，我们根据`STATE`和`COUNTRY`常量创建状态和国家的 GeoDataFrame。

最后两行将形状文件转换为指定的 EPSG 坐标参考系统。

### 确定最大和最小区域

现在我们计算每个区域的面积，并确定哪个是最大的和最小的。

```py
# Calculate areas
area1 = state.geometry.area.sum()
area2 = country.geometry.area.sum()

# Determine biggest and smallest regions
biggest, smallest = ((state, country) if area1 >= area2 
                     else (country, state))
```

这里发生了什么？嗯，`state.geometry.area.sum()`这一行访问了`state` GeoDataFrame 的`geometry`列，其中包含代表州的几何形状（多边形）。

![GeoDataFrame 中几何列的玩具示例（作者提供）](img/a5d7d8eedfe5c5c0c35d357fa6c00faa.png)

GeoDataFrame 中几何列的玩具示例（作者提供）

`area`属性计算`geometry`列中每个多边形的面积。结果是面积值的*GeoSeries*。然后`sum()`方法将 GeoSeries 中的面积相加，以获得`state` GeoDataFrame 中几何形状的总面积。

> 几何形状的总面积将以 CRS 的单位表示。在这种情况下，我们使用平方米。

### 用较小区域填充地图

接下来，我们用形状适合的彩色多边形填充较大的区域地图。然后我们迭代地移除彩色多边形，直到其面积与表示较小区域的`target_area`变量匹配。

```py
# Create filled area
filled_area = biggest.unary_union

# Define target area
target_area = smallest.geometry.area.sum()

# Remove slices until the remaining area matches target
remaining_area = filled_area
while remaining_area.area > target_area:
    minx, miny, maxx, maxy = remaining_area.bounds
    slice_width = (maxx - minx) / DIVISOR
    slice_to_remove = box(maxx - slice_width, miny, maxx, maxy)
    remaining_area = remaining_area.difference(slice_to_remove)

# Convert remaining area to GeoDataFrame
remaining_area_gdf = gpd.GeoDataFrame({'geometry': [remaining_area]}, 
                                      crs=biggest.crs)
```

首先，我们创建一个与最大区域地图大小和形状相同的多边形。`unary_union`属性将`biggest` GeoDataFrame 中的所有几何形状合并成一个单一的几何形状，然后将其分配给变量`filled_area`。`target_area`代表最小区域的面积。

`remaining_area`变量是`filled_area`的一个副本，我们可以修改它，直到其面积与`target_area`值匹配。

`while`循环是使所有这一切成为可能的关键。只要剩余区域超过目标区域，它就会运行。循环体包括以下步骤：

+   `remaining_area.bounds`检索当前`remaining_area`的边界框坐标（minx, miny, maxx, maxy）。

+   `slice_width`被计算为边界框宽度的分数，由`DIVISOR`常量确定。

+   `slice_to_remove`使用存储在`slice_width`中的宽度，在边界框的右侧创建一个垂直的长方形切片（使用`shapely.geometry.box`）。

+   `remaining_area.difference(slice_to_remove)`从`remaining_area`中减去`slice_to_remove`，实际上是从右侧边缘移除一小部分。

这里是循环开始时最大、剩余区域和边界框多边形的视图：

![边界框以蓝色显示。迭代切片将从右侧开始并移动到左侧。（作者提供）](img/5e561b2168ec7db43337284bed3213a5.png)

边界框以蓝色显示。迭代切片将从右侧开始并向左移动。（作者）

一旦满足循环条件，`remaining_area`就转换为与`biggest`具有相同 CRS 的 GeoDataFrame（`remaining_area_gdf`）。现在我们准备好绘图了。

### 绘制结果

我们将使用 Matplotlib 将最大区域的地图与剩余区域多边形叠加。

```py
# Plot
fig, ax = plt.subplots(figsize=(10, 10))
biggest.boundary.plot(ax=ax, color='black')
remaining_area_gdf.plot(ax=ax, color='red', alpha=0.5)

# Add legend
smallest_name = smallest['name'].iloc[0]
red_patch = mpatches.Patch(color='red', 
                           alpha=0.5, 
                           label=smallest_name)
plt.legend(handles=[red_patch], loc='best')

# Customize plot
plt.xticks([])
plt.yticks([])
plt.title(f"{biggest['name'].iloc[0]} vs. {smallest_name} Area Comparison")

plt.show()
```

`biggest.boundary`代码访问`biggest` GeoDataFrame 的`boundary`属性。该属性返回一个包含 GeoDataFrame 中每个几何形状轮廓的 GeoSeries，这些轮廓形成了德克萨斯州的轮廓。

`Patch`类帮助我们手动构建一个带有矩形颜色块的图例，并将其附加到标签上。

这就是之前显示的输出：

![填充的智利地图（作者）](img/f522b0bd76f9c16926f55ba82a105930.png)

填充的智利地图（作者）

粉色区域的面积等同于德克萨斯州的面积。

考虑到智利的宽高比，从底部到顶部填充可能看起来更好。要切换填充方向，请更改`while`循环中的`slice_height`和`slice_to_remove`行，如下所示：

```py
 slice_height = (maxy - miny) / DIVISOR
    slice_to_remove = box(minx, maxy - slice_height, maxx, maxy)
```

现在，颜色填充从底部到顶部延伸，就像水填充滴管一样：

![从底部到顶部填充的智利（作者）](img/1cf371aa3517026d88b1b61dc13abf63.png)

从底部到顶部填充的智利（作者）

* * *

### 精细调整结果

记得我们的`DIVISOR`常量吗？这个值设置了每次`while`循环迭代从`remaining_area`多边形中移除的切片的*宽度*。如果这个值太小，切片会较厚，我们无法再现目标区域。如果太大，程序可能会运行得不必要地长。

为了检查常量的性能，我们将打印出目标值和剩余区域多边形的最终面积：

```py
# Check smallest vs. remaining area
print(f"Smallest area: {target_area:,} sq. meters")
print(f"Remaining area: {remaining_area.area:,} sq. meters")
```

```py
Smallest area: 691,287,205,135.4048 sq. meters
Remaining area: 691,007,387,015.6472 sq. meters
```

这非常接近。如果您想要更高的精度，请将`DIVISOR`常量更改为更大的数字，例如 1500 或 2000。

* * *

## 摘要

为了准确比较两个地理区域的面积，我们使用了 GeoPandas 和 shapefiles 将一个区域的地图轮廓填充上表示较小区域的彩色多边形。示例代码被设计用来比较美国*州*与其他*国家*，但可以很容易地适应州与州或国家与国家的比较。

* * *

*如果您觉得这篇文章有用并想支持我，请[买我一杯咖啡](https://buymeacoffee.com/r.lee.vaughan)。我保证我会喝的。*

![由 Mayumi Maciel 在 Unsplash 上的照片](img/79e1f2d597928ef9fd8b813f0886ebc3.png)

由[Mayumi Maciel](https://unsplash.com/@mayumimaciel?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/a-cup-of-coffee-with-steam-rising-out-of-it-L-qrDZ85eZ8?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

* * *

## 谢谢！

感谢阅读和点赞，并请未来继续关注我的更多*快速成功数据科学*项目。
