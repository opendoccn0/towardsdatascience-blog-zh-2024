# 使用 SAM2 模型在卫星图像中进行田界检测

> 原文：[`towardsdatascience.com/field-boundary-detection-in-satellite-imagery-using-the-sam2-model-b556aa97bf7a`](https://towardsdatascience.com/field-boundary-detection-in-satellite-imagery-using-the-sam2-model-b556aa97bf7a)

![](img/c6dd233bb1cd5cbe4774f63e3a8030e8.png)

## 目录

1.  **🌟 简介**

1.  **🏷️ Segment Anything Model**

1.  🚀 **设置 Google Colab**

1.  🛰️ **加载清晰的 Sentinel-2 图像**

1.  🌍 **在 Sentinel-2 图像上应用 SAM2**

1.  **📄 结论**

1.  **📚 参考资料**

* * *

### **🌟 简介**

手动绘制田界是最耗时的工作之一，其准确性取决于执行此操作的人的表现。然而，准确的边界检测在许多领域都有应用。例如，假设你想训练一个机器学习算法来分析卫星图像中的植被指数与农田产量之间的关系。你需要的第一输入是农田的 shapefile，这通常需要手动绘制。绘制一个 shapefile 可能只需要几分钟，但如果你需要为 1,000 个农田绘制边界呢？这时过程就会变得非常耗时，这就是自动提取边界技术变得极其有价值的地方——节省数小时的工作。

在本教程中，我将演示如何使用由吴秋生博士开发的基于 Segment Anything Model（SAM）第一版和第二版的 segment-anything-py 和 segment-geospatial Python 包，我使用它们从清晰的 Sentinel-2 图像中检测并导出所有田界。所有代码均在 Google Colab 上编写和测试，这使得任何人都可以轻松复制步骤。如果这听起来很有趣，请继续阅读！

### **🏷️ Segment Anything Model**

我已经发表了一篇关于 Segment Anything Model 及其工作原理的文章。如果你对了解这个分割模型背后的基础知识感兴趣，请随意查看以下文章：

> [**哪种版本的 Segment Anything Model (SAM)可以检测更多对象？（Python）**](https://medium.com/@mahyar.aboutalebi/which-version-of-the-segment-anything-model-sam-can-detect-more-objects-python-2bc7d3d80234)

在本教程中，我将专注于将 SAM2 应用于农田上空捕获的卫星图像。有关该模型的更多详细信息，请参阅[`ai.meta.com/blog/segment-anything-2/`](https://ai.meta.com/blog/segment-anything-2/)和

[`samgeo.gishub.org/`](https://samgeo.gishub.org/)

### 🚀 **设置 Google Colab**

与我之前的帖子类似，所有代码都将使用 Python 编写并在 Google Colab 平台上进行测试，这样你就可以跟随步骤而无需安装各种软件和编译器。由于运行 SAM 需要 GPU，请确保通过点击“运行时”选项卡，选择“更改运行时类型”，然后选择“TPUv4”。此外，你还需要使用 pip 命令安装以下包：

```py
pip install pandas rasterio
```

### 🛰️ **加载清晰的 Sentinel-2 图像**

在设置好 Google Colab 之后，我们需要一块农田的航空图像。我在这个教程中使用了 Sentinel-2 图像，但你也可以使用任何以蓝色、绿色和红色顺序（蓝色、绿色、红色）保存的卫星图像。如果你在本地驱动器上没有合适的图像，并且想使用我使用的相同图像，只需遵循我大约一年前在 Google Colab 上发布的关于下载 Sentinel-2 图像的教程：

> [**使用 Google Colab 在 Python 中下载 Sentinel-2 图像（更新于 2023 年 11 月）](https://medium.com/@mahyar.aboutalebi/downloading-sentinel-2-imagery-in-python-with-google-colab-updated-nov-2023-f21d75a92407)

并使用以下信息检索相同的图像：

图像信息（S2B_MSIL2A_20240806T184919_N0511_R113_T10SFH）：

```py
url_dataspace = "https://catalogue.dataspace.copernicus.eu/odata/v1"

satellite = "SENTINEL-2"
level = "S2MSI2A"

aoi_point = "POINT(-121.707902 38.368628)"

cloud_cover = 10

start_date = "2024-07-15"
end_date = "2024-08-10"
start_date_full =start_date+"T00:00:00.000Z"
end_date_full = end_date +"T00:00:00.000Z"
```

通过遵循这些步骤，你应该在你的内容文件夹中有三个单独的波段（红色、绿色和蓝色）以 JP2 格式，如下面的图像所示：

![内容文件夹中 Sentinel-2 图像的红色、绿色和蓝色波段，作者提供](img/a97ed82a991515f7b71292c8140a206e.png)

内容文件夹中 Sentinel-2 图像的红色、绿色和蓝色波段，作者提供

### 🌍 **在 Sentinel-2 图像上应用 SAM2**

将 SAM2 应用于卫星图像相对简单，但需要额外的步骤来为模型准备图像。第一步是将下载的场景裁剪以关注我们的感兴趣区域（AOI），因为整个场景可能包括我们不感兴趣进行分割的区域，例如城市地区、海洋、湖泊、山脉或森林。此外，Google Colab 的资源可能不足以处理整个场景。为了创建一个较小的 AOI，我们可以在农业区域内定义一个点，并设置该点周围大约 5 公里的缓冲区。

第二步是将裁剪的图像以蓝色、绿色和红色（"BGR"）的顺序保存，因为算法期望这个顺序而不是通常的"RGB"。最后，将输出保存为 GeoTIFF 格式，因为算法不接受 JP2 格式的文件。以下代码定义了一个围绕点的缓冲区，基于边界框裁剪红色、绿色和蓝色波段，并以 BGR 顺序将输出保存为 GeoTIFF 格式：

```py
import rasterio
from rasterio.merge import merge
from rasterio.plot import show
from rasterio.mask import mask
from shapely.geometry import Point, box
from shapely.wkt import loads as load_wkt
import geopandas as gpd
from pyproj import CRS, Transformer
import numpy as np
import os

def clip_and_merge_jp2_files(blue_jp2, green_jp2, red_jp2, aoi_point_wkt, buffer_radius_km, output_tiff):
    # Parse the AOI point from WKT
    aoi_point = load_wkt(aoi_point_wkt)

    # Open the JP2 files
    with rasterio.open(blue_jp2) as blue_src, 
         rasterio.open(green_jp2) as green_src, 
         rasterio.open(red_jp2) as red_src:

        # Get the CRS of the JP2 files 
        jp2_crs = blue_src.crs

        # Create a GeoDataFrame for the AOI point 
        aoi_gdf = gpd.GeoDataFrame({'geometry': [aoi_point]}, crs="EPSG:4326")

        # Reproject the AOI point to the JP2 CRS 
        if aoi_gdf.crs != jp2_crs:
            aoi_gdf = aoi_gdf.to_crs(jp2_crs)

        # Create a buffer around the AOI point (in meters)
        buffer_radius = buffer_radius_km * 1000  # Convert km to meters
        aoi_buffer = aoi_gdf.geometry.buffer(buffer_radius).iloc[0]

        # Convert the buffer to a bounding box
        minx, miny, maxx, maxy = aoi_buffer.bounds
        bbox = box(minx, miny, maxx, maxy)

        # Convert the bbox to a GeoDataFrame
        bbox_gdf = gpd.GeoDataFrame({'geometry': [bbox]}, crs=jp2_crs)

        # Clip each band using the bbox
        blue_clipped, blue_transform = mask(blue_src, bbox_gdf.geometry, crop=True)
        green_clipped, green_transform = mask(green_src, bbox_gdf.geometry, crop=True)
        red_clipped, red_transform = mask(red_src, bbox_gdf.geometry, crop=True)

        # Update the metadata 
        meta = blue_src.meta.copy()
        meta.update({
            "driver": "GTiff",
            "height": blue_clipped.shape[1],
            "width": blue_clipped.shape[2],
            "transform": blue_transform,
            "count": 3,  # We have three bands: B, G, R
            "dtype": blue_clipped.dtype
        })

        # Merge the bands into a single array
        merged_bgr = np.stack([blue_clipped[0], green_clipped[0], red_clipped[0]])

        # Save the merged BGR image as a GeoTIFF
        with rasterio.open(output_tiff, 'w', **meta) as dst:
            dst.write(merged_bgr)

        print(f"Clipped and merged image saved as {output_tiff}")

blue_jp2 = 'T10SFH_20240806T184919_B02_10m.jp2'
green_jp2 = 'T10SFH_20240806T184919_B03_10m.jp2'
red_jp2 = 'T10SFH_20240806T184919_B04_10m.jp2'  
buffer_radius_km = 1.5
output_tiff = 'BGR_20240806.tif'
aoi_point = "POINT(-121.707902 38.368628)" #AOI point (longitude, latitude)

clip_and_merge_jp2_files(blue_jp2, green_jp2, red_jp2, aoi_point, buffer_radius_km, output_tiff)
```

运行代码后，你应该能在你的内容文件夹中看到裁剪的图像：

![在内容文件夹中按蓝色、绿色和红色顺序保存的裁剪图像，作者提供](img/f0aee437c74558ec548e4366ee28c3b2.png)

在内容文件夹中按蓝色、绿色和红色顺序保存的裁剪图像，作者提供

要显示裁剪的图像，你可以运行以下代码：

```py
import matplotlib.pyplot as plt

def plot_tiff(tiff_file):
    # Open the tiff file
    with rasterio.open(tiff_file) as src:

        b_band = src.read(1)  
        g_band = src.read(2)  
        r_band = src.read(3)  

    # Stack the bands into a single numpy array
    rgb = np.dstack((r_band, g_band, b_band))

    # Normalize the bands to the range [0, 1] (for display)
    rgb = rgb.astype(np.float32)
    rgb /= np.max(rgb)

    # Plot the image
    plt.imshow(rgb)
    plt.axis('off')  # Hide the axis
    plt.show()

plot_tiff('BGR_20240806.tif')
```

输出应该看起来像这样：

![在 RGB 下捕获的 Sentinel-2 图像的快照，作者提供](img/29323bc4bff0cafbe094a03cd3a51c7b.png)

在 RGB 下捕获的 Sentinel-2 图像的快照，作者提供

下载图像后，下一步是裁剪并保存图像为可接受的格式。我们需要更改图像格式，因为算法需要 8 位无符号格式，而裁剪的图像是浮点格式。以下脚本将转换格式并将图像保存为 8 位无符号：

```py
def convert_to_8bit(input_tiff, output_tiff):
    with rasterio.open(input_tiff) as src:
        blue = src.read(1)
        green = src.read(2)
        red = src.read(3)

        # Normalize the float values to 0-255 and convert to 8-bit unsigned integers
        blue_8bit = np.clip((blue - np.min(blue)) / (np.max(blue) - np.min(blue)) * 255, 0, 255).astype(np.uint8)
        green_8bit = np.clip((green - np.min(green)) / (np.max(green) - np.min(green)) * 255, 0, 255).astype(np.uint8)
        red_8bit = np.clip((red - np.min(red)) / (np.max(red) - np.min(red)) * 255, 0, 255).astype(np.uint8)

        # Define metadata 
        profile = src.profile
        profile.update(
            dtype=rasterio.uint8,
            count=3,
            compress='lzw'
        )

        # Write the new 8-bit data to the output file
        with rasterio.open(output_tiff, 'w', **profile) as dst:
            dst.write(blue_8bit, 1)
            dst.write(green_8bit, 2)
            dst.write(red_8bit, 3)

input_tiff = 'BGR_20240806.tif'
output_tiff = 'BGR_20240806_8bit.tif'
convert_to_8bit(input_tiff, output_tiff)
```

第三步是将我们的图像（在 UTM 坐标中）保存为地理坐标（纬度和经度）。运行以下代码来完成此操作：

```py
 from rasterio.warp import calculate_default_transform, reproject, Resampling

def convert_to_latlong(input_tiff, output_tiff):
    with rasterio.open(input_tiff) as src:
        transform, width, height = calculate_default_transform(
            src.crs, 'EPSG:4326', src.width, src.height, *src.bounds)
        kwargs = src.meta.copy()
        kwargs.update({
            'crs': 'EPSG:4326',
            'transform': transform,
            'width': width,
            'height': height
        })

        with rasterio.open(output_tiff, 'w', **kwargs) as dst:
            for i in range(1, src.count + 1):
                reproject(
                    source=rasterio.band(src, i),
                    destination=rasterio.band(dst, i),
                    src_transform=src.transform,
                    src_crs=src.crs,
                    dst_transform=transform,
                    dst_crs='EPSG:4326',
                    resampling=Resampling.nearest)

input_tiff = 'BGR_20240806.tif'
output_tiff = 'BGR_20240806_reproj.tif'
convert_to_latlong(input_tiff, output_tiff)
```

最后一步取决于您如何部署和使用 SAM 算法。有两种模式可供选择：**自动和手动**。在自动模式下，算法只需要我们已导出的准备好的图像（一个带有地理坐标的 8 位无符号格式裁剪 BGR 图像）。在手动模式下，您可以在每个对象上添加一个点，这通常有助于算法产生更准确的结果，并使用用户点识别的对象进行分割。

要在自动模式下运行算法，您可以跳过以下部分，直接跳转到“**SAM 自动模式**”。但是，如果您还想使用手动模式，请添加以下脚本，它允许您点击图像并将您的点存储在纬度和经度中。

```py
from localtileserver import get_folium_tile_layer, TileClient,get_leaflet_tile_layer
import ipyleaflet
from shapely.geometry import Point
from ipyleaflet import Map, Marker, ImageOverlay
from ipywidgets import Output, VBox
from IPython.display import display
import matplotlib.pyplot as plt
from PIL import Image

geotiff_path = 'BGR_20240806_reproj.tif'

# Create a TileClient object
client = TileClient(geotiff_path)

# Create a TileLayer using the client
tiff_layer = get_leaflet_tile_layer(client, name='GeoTIFF')

# Get the bounds of the GeoTIFF
bounds = client.bounds()
center = ((bounds[0] + bounds[1]) / 2, (bounds[2] + bounds[3]) / 2)

# Create an ipyleaflet map
m = Map(center=center, zoom=14)

# Add the TileLayer to the map
m.add_layer(tiff_layer)

# Create a list to store the clicked points
clicked_points = []

# Create an output widget to capture map click events
output = Output()

# Function to handle clicks on the map
def handle_click(**kwargs):
    if 'type' in kwargs and kwargs['type'] == 'click':
        latlon = kwargs.get('coordinates')
        if latlon:
            lat, lon = latlon
            clicked_points.append(Point(lon, lat))
            marker = Marker(location=(lat, lon))
            m.add_layer(marker)
            with output:
                print(f"Point added: {lat}, {lon}")

# Add the click handler to the map
m.on_interaction(handle_click)

# Display the map and output widget
display(VBox([m, output])) 
```

如果您运行代码，将出现一个交互式地图，允许您点击它。每次点击后，点将以蓝色标记标记，如下所示：

![作者可视化所选农场的点](img/527fcb8993b7dcfe98cc61e251f8a1fc.png)

作者可视化所选农场的点

要查看地图上您所选点的坐标，只需运行以下代码：

```py
clicked_points
```

在我的情况下，输出如下：

```py
[<POINT (-121.709 38.371)>,
 <POINT (-121.716 38.371)>,
 <POINT (-121.717 38.37)>,
 <POINT (-121.717 38.368)>,
 <POINT (-121.717 38.366)>,
 <POINT (-121.709 38.366)>,
 <POINT (-121.709 38.369)>,
 <POINT (-121.7 38.371)>,
 <POINT (-121.701 38.369)>,
 <POINT (-121.7 38.367)>,
 <POINT (-121.697 38.375)>,
 <POINT (-121.715 38.377)>,
 <POINT (-121.718 38.379)>,
 <POINT (-121.72 38.363)>,
 <POINT (-121.699 38.362)>]
```

您也可以使用以下方式将您的坐标保存为 geopackage 格式：

```py
# Function to export the points to a GeoPackage
def export_to_gpkg(points, output_path):
    """Export points to a GeoPackage."""
    gdf = gpd.GeoDataFrame(geometry=points, crs="EPSG:4326")
    gdf.to_file(output_path, driver="GPKG")

output_gpkg_path = 'output.gpkg'
export_to_gpkg(clicked_points, output_gpkg_path)
```

### SAM 自动模式

如前所述，如果您的输入图像符合 SAM 算法要求的格式，在 Google Colab 平台上运行该算法相对简单。由于我们已经完成了所有必要的步骤——下载、裁剪、格式化、更改波段顺序和调整数据类型，现在我们的图像已准备就绪，是时候执行 SAM 并查看结果了。在本节中，我们将重点关注 SAM 的自动模式，安装由吴秋生博士开发的地理空间版本的 SAM，选择预训练模型，并可视化结果。要启动 SAM，只需安装以下包并加载这些库：

```py
pip install -U segment-geospatial
```

```py
import leafmap
from samgeo import SamGeo2, regularize,SamGeo
```

安装 segment-geospatial 包大约需要 5 到 10 分钟，所以在运行该行时请耐心等待。安装完包并导入库后，我们可以选择预训练模型，并通过以下配置使用 SAM 选择自动模式：

```py
sam = SamGeo2(
    model_id="sam2-hiera-large",
    automatic=True,
)
```

在可视化分割图像之前，最后一步是使用我们的图像，定义输出名称，并使用以下代码运行算法：

```py
image = 'BGR_20240806_8bit.tif'
mask = 'segment_auto.tif'
sam.generate(image, mask)
```

最后一行将生成 segment_auto.tif 文件，该文件位于内容文件夹中。

现在我们有了结果，我们可以使用 split map 来可视化原始图像和分割图像。在这个地图中，右侧显示 RGB 的原始卫星图像，而左侧显示 SAM 在自动模式下生成的分割图像：

```py
m = leafmap.Map()
m.add_raster(image, layer_name="Image")
m.split_map(
    'segment_auto.tif',
    image,
    left_label="auto_mask",
    right_label="Aerial imagery",
    left_args={"colormap": "tab20", "nodata": 0, "opacity": 0.7},
)
m
```

结果将是：

![作者可视化 SAM2 在自动模式下的分割图像](img/d58f8cba47f67fe35b80f6e71f1132ce.png)

作者可视化 SAM2 在自动模式下的分割图像

如地图所示，使用此类图像和自动模式，SAM 能够分割几个区块，但在这个框架中错过了大多数区块。在下一步中，我们将使用手动模式来查看手动选择区块是否能帮助提高精度。

### SAM 的手动模式

由于自动模式在分割卫星图像中的农田边界方面不太成功，我们将再次在手动模式下运行算法。在这里，我们将提供位于几个农田内的点，并要求模型根据这些点分割出被识别的对象。步骤与上一节（自动模式）类似，只有一个例外：添加用户的输入。要将点输入到算法中，它们的坐标应从 geopackage (.gpkg) 文件中提取并格式化为列表。以下代码将 geopackage 文件转换为运行带有我们点的 SAM 所需格式：

```py
import geopandas as gpd

def convert_gpkg_to_point_coords_batch(gpkg_file):

    gdf = gpd.read_file(gpkg_file)

    if not all(gdf.geometry.geom_type == 'Point'):
        raise ValueError("The GeoPackage file must contain only point geometries.")

    point_coords_batch = [[point.x, point.y] for point in gdf.geometry]

    return point_coords_batch

gpkg_file = "output.gpkg"
point_coords_batch = convert_gpkg_to_point_coords_batch(gpkg_file)
print(point_coords_batch)
```

在配置文件中，只需将自动变量设置为 False：

```py
sam = SamGeo2(
    model_id="sam2-hiera-large",
    automatic=False,
)

sam.set_image(image)
```

然后，使用 sam.predict_by_points 根据之前选择的点运行算法。输出将保存在您的内容文件夹中的 mask.tif。

```py
sam.predict_by_points(
    point_coords_batch=point_coords_batch,
    point_crs="EPSG:4326",
    output="mask.tif",
    dtype="uint8",
)
```

与自动模式类似，我们可以使用 leafmap 库中的 split map 功能来并排显示分割图像和原始图像：

```py
m = leafmap.Map()
m.add_raster(image, layer_name="Image")
m.add_circle_markers_from_xy(
    'output.gpkg', radius=3, color="red", fill_color="yellow", fill_opacity=0.8
)
m.split_map(
    'mask.tif',
    image,
    left_label="masks",
    right_label="Aerial imagery",
    left_args={"colormap": "tab20", "nodata": 0, "opacity": 0.7},
)
m
```

输出将是：

![作者可视化基于地图上用户选择的点的 SAM2 分割图像](img/b15e1a0ae80b34f3e00ff0bf4d09f31a.png)

作者可视化基于地图上用户选择的点的 SAM2 分割图像

如图中所示，随着输入点的增加，SAM2 在检测区域边界方面的性能显著提高，这有助于限制图像中的段落数量。然而，在少数几个区块中出现了几个绿色斑块，代表属于某些区域但被排除在段落数之外的区域。这种种植区域的排除可能会对结果产生重大影响，导致基于分割区域边界计算出的面积低估。

### **📄 结论**

Segment Anything Model (SAM)的第二版是一个强大的无监督算法，可以自动为任何图像创建分割层，类似于大约一年前发布的第一个版本。该算法有潜力应用于与检测和计数对象相关的众多 AI 和 ML 项目。然而，像任何算法一样，它需要在各种主题上进行评估，以了解它在哪些方面表现良好，在哪些方面存在局限性。这种评估提供了改进机会的见解。

在这个故事中，我作为用户在卫星图像上测试了 SAM2 来检测田界。我发现自动模式只检测到几个区块，但通过用户输入的点，性能显著提高。然而，一些区域仍然被排除在田界之外。提高图像分辨率或根据植被指数将图像从 RGB 转换为单波段，或者更改预训练模型可能会提高算法的性能。

希望您喜欢阅读这个故事。请随时分享您的评论、反馈和问题。

### **📚 参考文献**

科普尼克斯哨兵数据[2024]用于哨兵数据

科普尼克斯服务信息[2024]用于科普尼克斯服务信息。

Wu, Q., & Osco, L. (2023). samgeo: 使用 Segment Anything Model (SAM)分割地理空间数据的 Python 包。*开源软件杂志*，8(89)，5663。[`doi.org/10.21105/joss.05663`](https://doi.org/10.21105/joss.05663)

Osco, L. P., Wu, Q., de Lemos, E. L., Gonçalves, W. N., Ramos, A. P. M., Li, J., & Junior, J. M. (2023). Segment Anything Model (SAM)在遥感应用中的研究：从零到一跳。*国际应用地球观测与地理信息杂志*，124，103540。[`doi.org/10.1016/j.jag.2023.103540`](https://doi.org/10.1016/j.jag.2023.103540)

[`ai.meta.com/blog/segment-anything-2/`](https://ai.meta.com/blog/segment-anything-2/)

[`samgeo.gishub.org/`](https://samgeo.gishub.org/)

📱 在其他平台上与我联系，获取更多有趣的内容！***[领英](https://www.linkedin.com/in/mahyar-aboutalebi-08a91943)***，***[ResearchGate](https://www.researchgate.net/profile/Mahyar-Aboutalebi)***，***[GitHub](https://github.com/Mahyarona)***，以及***[Twitter](https://twitter.com/mahyarona?lang=en)***。

这里是通过这些链接可以找到的相关帖子：

> [**在这张航空影像中到底有多少辆车？让我们从头开始用 YOLOv8 计数！**](https://towardsdatascience.com/how-many-cars-are-in-this-aerial-imagery-lets-count-them-with-yolov8-from-scratch-7c24a3919d21)
> 
> [**如何在卫星图像中检测洪水，案例研究：迪拜洪水**](https://towardsdatascience.com/how-to-detect-floods-in-satellite-imagery-case-study-dubai-flooding-831cdf425a22)
> 
> [**使用卫星图像追踪大盐湖的萎缩（Python）**](https://towardsdatascience.com/tracking-the-great-salt-lakes-shrinkage-using-satellite-images-python-d8b3b04538cf)
