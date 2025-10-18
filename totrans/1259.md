# 从太空中观看风暴：创建惊人视图的 Python 脚本

> 原文：[`towardsdatascience.com/watching-storms-from-space-a-python-script-for-creating-an-amazing-view-79d8bb2f5ff1`](https://towardsdatascience.com/watching-storms-from-space-a-python-script-for-creating-an-amazing-view-79d8bb2f5ff1)

## 目录

1.  **🌟 简介**

1.  🌐 **地球同步轨道环境卫星（GOES**）

1.  **🔍 AWS 中的 GOES 数据库**

1.  ⏳ **下载 GOES NetCDFs**

1.  📊 **GOES 图像可视化**

1.  **🎥 暴风雨延时摄影**

1.  **📄 结论**

1.  **📚 参考文献**

* * *

### **🌟 简介**

如果你正在关注新闻，目前的一个重大新闻就是关于即将袭击加利福尼亚州并影响中部和南部地区的强大风暴，被称为大气河流。大气河流是一股狭窄的风道，将热带集中的水蒸气（湿度）输送到其他地区。即将到来的风暴预计将给该州的部分地区带来大雨和严重的洪水。

昨晚，当我检查我的 Twitter 账户（现在称为 X）时，我看到了许多关于风暴的推文，以及展示和模拟加利福尼亚州降雨量的彩色地图。这些地图很快成为我写这个故事的动力。

在这篇文章中，我们将探讨如何下载地球同步卫星捕获的图像，并使用 Python 进行可视化。由于我们可以下载一系列时间间隔相对较短的照片，我们将扩展我们的代码来显示这些图像，就像动画（延时摄影）一样。希望你在阅读完这篇文章后，能感觉到自己站在一个固定的空间点，从上到下观看地球！

* * *

### 🌐 **地球同步轨道环境卫星（GOES**）

地球同步轨道环境卫星（GOES）是美国国家海洋和大气管理局（NOAA）和美国国家航空航天局（NASA）运营的一系列气象卫星。这些卫星位于特定位置，允许对特定地区的天气变化进行持续监测。

GOES 在监测飓风、龙卷风和风暴等现象中发挥着至关重要的作用。就空间和时间分辨率而言，最新一代的 GOES（GOES-R）配备高级基线成像仪（ABI）提供了具有多个光谱波段（可见光、近红外、微波和长波）的图像，分辨率为 0.5 到 2 公里，每 5 到 15 分钟在北美大陆（CONUS）地区捕捉数据。

* * *

### **🔍 AWS 中的 GOES 数据库**

GOES 图像可在 Amazon Web Services S3 上访问（请参阅此[[链接](https://noaa-goes18.s3.amazonaws.com/index.html)](https://registry.opendata.aws/noaa-goes/))，您可以通过此链接探索该桶。在本帖中，我们将重点关注 ABI-L1b-RadC，其中"ABI"代表高级基线成像仪（Advanced Baseline Imager）,"L1b"代表 1b 级数据，这是校准并地理定位的数据。"RadC"代表 CONUS 的辐射产品。您可以在以下链接中找到其他产品的详细描述：

[`docs.opendata.aws/noaa-goes16/cics-readme.html`](https://docs.opendata.aws/noaa-goes16/cics-readme.html)

根据该链接中提供的信息，如"cis-readme.htm"文件中提到的，原始（ABI）辐射数据（1b 级）的实时流和完整历史存档在 Amazon S3 上免费提供给任何人使用。

### ⏳ **下载 GOES NetCDFs**

在此步骤中，我们将学习如何连接到 S3 桶，检索可用文件列表，过滤 GOES netCDF 文件，并下载 netCDF 文件。让我们首先设置 Google Colab 环境，只安装一个库，并导入所需的库：

```py
pip install s3fs
```

```py
# Import libraries
import os
import s3fs
import numpy as np
from datetime import datetime
import xarray as xr
import matplotlib.pyplot as plt
```

接下来，我们将在主目录（在我的情况下是/content/）中创建三个文件夹来存储 GOES netCDF 文件、GOES 文件的"JPG"文件以及"Animation"文件夹中的时间流逝文件。

```py
# Create the folder names list
folder_names = ["GOES", "JPG", "Animation"]

# Iterate through the folder names and create the folders
for folder_name in folder_names:
    # Check if the folder doesn't exist, then create it
    if not os.path.exists(folder_name):
        os.makedirs(folder_name)
        print(f"Created folder: {folder_name}")
    else:
        print(f"Folder {folder_name} already exists")

GOES_dir=os.path.join('/content','GOES')
JPG_dir =os.path.join('/content','JPG')
Animation_dir =os.path.join('/content','Animation')
```

如果您探索 AWS S3 桶中的 GOES 图像，您会看到 GOES-18 的 ABI-L1b-RadC 图像以如下结构保存，每个小时一个：**noaa-goes18/ABI-L1b/RadC/Year/DOY/Hour**。

根据此结构，我们需要指定桶名称、产品级别和下载 netCDF 文件的时段：

```py
# Define the bucket and product
bucket = 'noaa-goes18' # other options: 'noaa-goes16', 'noaa-goes17', 'noaa-goes18'
product = 'ABI-L1b-RadC'

# Define the hour, day of the year and year
hour = 22
doy = 31    # day of the year
year = 2024
```

请记住，您还可以在桶名称中使用 GOES-16 和 GOES-17，但 GOES-18 在 1 月份本质上取代了 GOES-17。1 月 10 日之后，没有 GOES-17 的图像可用。

现在是时候连接到 S3 桶并获取此目录**noaa-goes18/ABI-L1b/RadC/Year/DOY/Hour**中可用的文件列表：

```py
# Connect to the S3 file system
fs = s3fs.S3FileSystem(anon=True)

# Define the master URL
master_url = f'{bucket}/{product}/{year}/{doy:03.0f}/{hour:02.0f}/'
print(master_url)

# Get the URLs for different channels
urls = fs.ls(master_url)
```

如果您打印"urls"，您会看到该文件夹中有许多文件。然而，对于可视化部分，我们只对三个通道感兴趣：红色、蓝色和绿色。需要注意的是，GOES 不捕获绿色带的图像。好消息是，有一种方法可以根据蓝色、红色和近红外（NIR）波段合成绿色带，我将在后面介绍。为了过滤这些三个通道（蓝色、红色和 NIR）的列表，我们可以选择文件名中包含"C01"（蓝色）,"C02"（红色）和"C03"（近红外波段）的文件：

```py
urls_C01 = []
urls_C02 = []
urls_C03 = []

urls_C01 = [url for url in urls if url.endswith('.nc') and 'C01' in url]
urls_C02 = [url for url in urls if url.endswith('.nc') and 'C02' in url]
urls_C03 = [url for url in urls if url.endswith('.nc') and 'C03' in url]

# Sort the URLs
urls_C01.sort()
urls_C02.sort()
urls_C03.sort()
```

我已将它们排序以确保图像的顺序正确，以便创建时间流逝部分。

在此步骤中，我们将开始下载每个列表（每个通道）中的第一个 netCDF 文件并将它们保存在我们的"GOES"文件夹中：

```py
# Define the paths for different channels
path_C01 = os.path.join(GOES_dir,urls_C01[0].split("/")[-1])
path_C02 = os.path.join(GOES_dir,urls_C02[0].split("/")[-1])
path_C03 = os.path.join(GOES_dir,urls_C03[0].split("/")[-1])

# Download the data for different channels
print("Starting...")

fs.download(urls_C01[0], path_C01)
print(f"{urls_C01[0]} has been downloaded")

fs.download(urls_C02[0], path_C02)
print(f"{urls_C02[0]} has been downloaded")

fs.download(urls_C03[0], path_C03)
print(f"{urls_C03[0]} has been downloaded")
```

如果您正确遵循此步骤，您将在您的 GOES 文件夹中找到这些文件：

![GOES 文件夹中保存的 netCDF 文件的快照。图片由作者提供](img/48f59614bd0147119addba1200af28f6.png)

GOES 文件夹中保存的 netCDF 文件的快照。图片由作者提供

* * *

### 📊 **GOES 图像的可视化**

现在我们有了蓝色、红色和近红外（NIR）的 netCDF 文件，我们可以使用 xarray 读取它们，并使用以下方法将数据提取为 NumPy 数组：

```py
# Open the downloaded data using xarray
Blue = xr.open_dataset(path_C01)
Red = xr.open_dataset(path_C02)
Nir = xr.open_dataset(path_C03)

# Extract the data arrays
Blue_array = Blue.Rad.data
Red_array = Red.Rad.data
Nir_array = Nir.Rad.data
```

如我之前提到的，ABI-L1b-RadC 中的原始数据是辐射值，最好将它们转换为反射率以标准化图像并确保一致性。这可以通过读取存储在数组中的 kappa 值来实现。将 kappa 乘以辐射值将得到反射率值。由于反射率值应在 0 到 1 的范围内，转换后可能会有一些像素变为负值或超过 1。在这种情况下，我们将剪裁这些值以确保它们在 0 到 1 的有效范围内：

```py
# Calculate the reflectance values
Blue_reflec = Blue.kappa0.data * Blue_array
Red_reflec = Red.kappa0.data * Red_array
Nir_reflec = Nir.kappa0.data * Nir_array

# Clip the reflectance values between 0 and 1
Blue_reflec_clip = np.clip(Blue_reflec, 0, 1)
Red_reflec_clip = np.clip(Red_reflec, 0, 1)
Nir_reflec_clip = np.clip(Nir_reflec, 0, 1)
```

在将原始数据转换为反射率后，我们可以应用伽玛校正来调整亮度。在可视化图像后，您可以随意更改此参数。通常，较低的伽玛值会产生较暗的图像，而较高的伽玛值会产生较亮的图像。

```py
# Apply gamma correction
gamma = 3
Blue_gamma = np.power(Blue_reflec_clip, 1/gamma)
Red_gamma = np.power(Red_reflec_clip, 1/gamma)
Nir_gamma = np.power(Nir_reflec_clip, 1/gamma)
```

现在，所有三个波段都已转换为反射率，并根据伽玛因子进行了亮度校正。如果您将蓝色和近红外波段的 xarray 与红色波段进行比较，您会发现红色波段具有不同的维度（6000 x 10000），与蓝色或近红外波段（3000 x 5000）相比。换句话说，红色波段具有更高的分辨率（0.5 公里），与蓝色和近红外波段（1 公里）相比。为了解决空间分辨率之间的一致性问题，我们可以将红色波段上采样到与蓝色和近红外波段相同的分辨率。这一步是必要的，因为我们旨在创建红色、绿色和蓝色通道的堆叠图像，以便以真实颜色可视化它。在以下行中，我们定义了一个函数来聚合红色波段：

```py
# Define a function to downsample the array
def downsample_array(input_array):
    # Calculate the dimensions of the output array
    output_rows = input_array.shape[0] // 2
    output_cols = input_array.shape[1] // 2

    # Reshape the input array into a 4D array, then compute the mean along the last two dimensions
    reshaped_array = input_array.reshape(output_rows, 2, output_cols, 2)
    output_array = reshaped_array.mean(axis=(1, 3))

    return output_array

# Downsample the Red_gamma array
Red_gamma_reshaped = downsample_array(Red_gamma)
```

如我之前提到的，GOES 没有绿色波段，创建合成绿色通道的一种方法是基于蓝色、红色和近红外波段的经验公式。在以下行中，我们使用这篇[论文](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2018EA000379)中提到的系数来创建绿色波段。接下来，我们将基于蓝色、合成绿色和红色波段创建堆叠图像：

```py
# Calculate the Green channel using the Red, Blue and Nir channels
# // Bah, M. K., Gunshor, M. M., &amp; Schmit, T. J. (2018). Generation of GOES-16 true color imagery without a green band. Earth and Space Science, 5, 549–558\. https://doi.org/10.1029/2018EA000379
G_gamma = 0.45 * Red_gamma_reshaped + 0.1 * Nir_gamma + 0.45 * Blue_gamma

# Combine the Red, Green and Blue channels to create the RGB array for the true color image
RGB = np.dstack([Red_gamma_reshaped, G_gamma, Blue_gamma]) 
```

现在我们有了 GOES 图像的堆叠 RGB，我们可以通过以下行进行绘图：

```py
# Plot the true color image
fig = plt.figure(figsize=(15, 12))

plt.imshow(RGB)

# Get the scan start time and format it
scan_start = datetime.strptime(Blue.time_coverage_start, '%Y-%m-%dT%H:%M:%S.%fZ')
Time = scan_start.strftime('%d %B %Y %H:%M')

# Add title and axis labels to the plot
plt.title(f'GOES-18 in True Color (RGB) : {Time}', fontweight='bold', fontsize=20)
plt.axis('off')

# Show the plot
plt.show()
```

保存的图像将是：

![基于 GOES-18 的真实颜色输出图像：2024 年 1 月 31 日 22:00 UTC（当地时间下午 2:00）](img/1e2ae3d871815c341787782c60f56317.png)

基于 GOES-18 的真实颜色输出图像：2024 年 1 月 31 日 22:00 UTC（当地时间下午 2:00）

您能在这张图像中看到向西海岸逼近的菠萝快车风暴吗？让我们在下一节创建这个风暴的动画，以可视化它在海洋中的移动。

* * *

### **🎥 风暴时间流逝**

在这一步，我们将下载更多由 GOES 捕捉的这场风暴的图像，并将每张图像放置在一个帧中，以观察风暴在几小时内移动的情况。所需的步骤与前面的部分类似，有一些小的变化。在按照上一节解释安装和导入库之后，您需要修改脚本中的小时数。我们将下载从 UTC 16:00 到 23:00 或当地时间上午 8:00 到下午 3:00 的这场风暴捕捉的图像。

```py
# Define the bucket and product
bucket = 'noaa-goes18' # other options: 'noaa-goes16', 'noaa-goes17', 'noaa-goes18'
product = 'ABI-L1b-RadC'

# Define the hour, day of the year and year
hours = range(16,24)
doy = 31    # day of the year
year = 2024
```

我们将获取这些小时的可用图像列表，并使用这些方法进行排序：

```py
# Connect to the S3 file system
fs = s3fs.S3FileSystem(anon=True)

urls_C01 = []
urls_C02 = []
urls_C03 = []

for hour in hours:
  # Define the master URL
  master_url = f'{bucket}/{product}/{year}/{doy:03.0f}/{hour:02.0f}/'
  print(master_url)

  # Get the URLs for different channels
  urls = fs.ls(master_url)

  urls_C01_hour = [url for url in urls if url.endswith('.nc') and 'C01' in url]
  urls_C02_hour = [url for url in urls if url.endswith('.nc') and 'C02' in url]
  urls_C03_hour = [url for url in urls if url.endswith('.nc') and 'C03' in url]

  urls_C01.extend(urls_C01_hour)
  urls_C02.extend(urls_C02_hour)
  urls_C03.extend(urls_C03_hour)

# Sort the URLs
urls_C01.sort()
urls_C02.sort()
urls_C03.sort()
```

由于 GOES-18 每 5 分钟捕捉一次图像（每小时 12 张图像），从上午 8 点到下午 3 点（7 * 12 = 84 张图像）将有大量图像，我们将通过下载每 15 分钟捕捉的图像（每小时 4 张图像）来减少数量，总共（7 * 4 = 28 张图像）。这个数量的图像足以满足我们的目的：

```py
for i in range(0,len(urls_C01),4):
  path_C01 = os.path.join(GOES_dir,urls_C01[i].split("/")[-1])
  path_C02 = os.path.join(GOES_dir,urls_C02[i].split("/")[-1])
  path_C03 = os.path.join(GOES_dir,urls_C03[i].split("/")[-1])

  print("Starting...")
  fs.download(urls_C01[i], path_C01)
  print(f"{urls_C01[i]} has been downloaded")
  fs.download(urls_C02[i], path_C02)
  print(f"{urls_C02[i]} has been downloaded")
  fs.download(urls_C03[i], path_C03)
  print(f"{urls_C03[i]} has been downloaded")
```

在这一步，您应该在 GOES 文件夹中拥有这些 netCDF 文件：

![GOES 文件夹中保存的 netCDF 文件快照。图片由作者提供。](img/edab5296007db48e4b3ed6b159304d61.png)

GOES 文件夹中保存的 netCDF 文件的快照。图片由作者提供。

与上一步类似，我们定义一个函数来重采样红色波段，因为它比蓝色和近红外波段的分辨率更高。我们还将定义一个包含我们讨论的所有校正（辐射率到反射率，调整亮度等）的绘图函数。

```py
# Define a function to downsample the array
def downsample_array(input_array):
    # Calculate the dimensions of the output array
    output_rows = input_array.shape[0] // 2
    output_cols = input_array.shape[1] // 2

    # Reshape the input array into a 4D array, then compute the mean along the last two dimensions
    reshaped_array = input_array.reshape(output_rows, 2, output_cols, 2)
    output_array = reshaped_array.mean(axis=(1, 3))

    return output_array

def plot_GOES(path_C01,path_C02,path_C03,jpg_folder):
  # Open the downloaded data using xarray
  Blue = xr.open_dataset(path_C01)
  Red = xr.open_dataset(path_C02)
  Nir = xr.open_dataset(path_C03)

  # Extract the data arrays
  Blue_array = Blue.Rad.data
  Red_array = Red.Rad.data
  Nir_array = Nir.Rad.data

  # Calculate the reflectance values
  Blue_reflec = Blue.kappa0.data * Blue_array
  Red_reflec = Red.kappa0.data * Red_array
  Nir_reflec = Nir.kappa0.data * Nir_array

  # Clip the reflectance values between 0 and 1
  Blue_reflec_clip = np.clip(Blue_reflec, 0, 1)
  Red_reflec_clip = np.clip(Red_reflec, 0, 1)
  Nir_reflec_clip = np.clip(Nir_reflec, 0, 1)

  # Apply gamma correction
  gamma = 3
  Blue_gamma = np.power(Blue_reflec_clip, 1/gamma)
  Red_gamma = np.power(Red_reflec_clip, 1/gamma)
  Nir_gamma = np.power(Nir_reflec_clip, 1/gamma)

  # Downsample the Red_gamma array
  Red_gamma_reshaped = downsample_array(Red_gamma)

  # Calculate the Green channel using the Red and Nir channels
  # // Bah, Gunshor, Schmit, Generation of GOES-16 True Color Imagery without a Green Band, 2018\. https://doi.org/10.1029/2018EA000379
  G_gamma = 0.45 * Red_gamma_reshaped + 0.1 * Nir_gamma + 0.45 * Blue_gamma

  # Combine the Red, Green and Blue channels to create the RGB array for the true color image
  RGB = np.dstack([Red_gamma_reshaped, G_gamma, Blue_gamma])

  # Plot the true color image
  fig = plt.figure(figsize=(15, 12))

  plt.imshow(RGB)

  # Get the scan start time and format it
  scan_start = datetime.strptime(Blue.time_coverage_start, '%Y-%m-%dT%H:%M:%S.%fZ')
  Time = scan_start.strftime('%d %B %Y %H:%M')

  # Add title and axis labels to the plot
  plt.title(f'GOES-18 in True Color (RGB) : {Time}', fontweight='bold', fontsize=20)
  plt.axis('off')

  # Save the plot as a JPEG file
  plt.savefig(os.path.join(f'/content/{jpg_folder}', scan_start.strftime('%Y_%m_%d_%H_%M') + '.jpg'), dpi=300, bbox_inches='tight')

  # Close the plot to free up memory
  plt.close(fig) 
```

我们可以在循环中调用这两个函数来绘制并保存从 GOES 下载并处理的所有图像到我们的 JPG 文件夹中。

```py
for i in range(0,len(urls_C01),4):
  path_C01 = os.path.join(GOES_dir,urls_C01[i].split("/")[-1])
  path_C02 = os.path.join(GOES_dir,urls_C02[i].split("/")[-1])
  path_C03 = os.path.join(GOES_dir,urls_C03[i].split("/")[-1])

  # Call the function
  plot_GOES(path_C01,path_C02,path_C03,jpg_folder='JPG')
```

如果您正确地遵循了这些步骤，您应该在您的文件夹中拥有这些 JPG 文件：

![JPG 文件夹中保存的图像快照。图片由作者提供。](img/b51f117191a754c7ab01c150ee46e2c5.png)

JPG 文件夹中保存的图像快照。图片由作者提供。

现在我们可以使用 Python 中的 Pillow 库从我们文件夹中保存的一系列图像创建动画：

```py
pip install pillow
```

```py
from PIL import Image
import os
import glob

# Replace 'path/to/folder' with the path to your folder containing the jpg images
folder_path = '/content/JPG'
output_gif = os.path.join('/content/Animation', 'GOES_animation.gif')

# Get a sorted list of all jpg files in the folder
file_list = sorted(glob.glob(os.path.join(folder_path, '*.jpg')))

# Set the desired dimensions for the images
width, height = 1500, 1200

# Read the images and store them in a list
frames = []
for file in file_list:
    frame = Image.open(file)

    # Resize the image
    frame = frame.resize((width, height), Image.ANTIALIAS)

    # Add a white background to the image
    background = Image.new('RGB', frame.size, (255, 255, 255))
    background.paste(frame)
    frame = background.convert('RGB')

    # Convert the image to P mode with a global color table
    frame = frame.convert('P', palette=Image.ADAPTIVE, colors=256)
    frames.append(frame)

# Save the frames as an animated GIF
if frames:
    frames[0].save(
        output_gif,
        save_all=True,
        append_images=frames[1:],
        duration=500,  # Set the duration between frames in milliseconds
        loop=0,  # Set the number of loops (0 means infinite)
        optimize=True,
    )
else:
    print("No jpg files found.")
```

输出将是一个动画，保存在您的动画文件夹中，显示 GOES 在 2024 年 1 月 31 日西海岸接近菠萝快车风暴时捕捉的真实颜色图像：

![图片](img/b5170c589d95d094be2e39979ac95709.png)

### **📄 结论**

通过每 5 分钟覆盖 CONUS 的 GOES 图像，可以监测天气现象，尤其是风暴和野火。这些图像是监测这些事件并预测未来几小时的重要资源。在这篇文章中，我们介绍了如何获取这些图像，下载并校正它们，基于其他波段创建合成绿色波段，可视化它们，并为监测被称为“菠萝快车风暴”的极端事件之一创建一个漂亮的动画。希望您喜欢阅读这个故事，如果您有任何问题，请随时联系。

* * *

### **📚 参考文献**

NOAA 地球同步轨道环境卫星 (GOES) 16、17 & 18 在 `2/3/2024` 从 [`registry.opendata.aws/noaa-goes`](https://registry.opendata.aws/noaa-goes) 访问

Bah, M. K., Gunshor, M. M., & Schmit, T. J. (2018). 无绿色带的 GOES-16 真彩色图像生成。*地球与空间科学*，5，549–558\. [`doi.org/10.1029/2018EA000379`](https://doi.org/10.1029/2018EA000379)

* * *

📱 在其他平台上与我联系，获取更多精彩内容！***[领英](https://www.linkedin.com/in/mahyar-aboutalebi-08a91943)***，***[ResearchGate](https://www.researchgate.net/profile/Mahyar-Aboutalebi)***，***[GitHub](https://github.com/Mahyarona)***，和 ***[Twitter](https://twitter.com/mahyarona?lang=en)***。

这里是通过这些链接可以获取的相关帖子：

> [**如何在 Python 中下载、处理和可视化气候数据**](https://medium.com/@mahyar.aboutalebi/how-to-download-process-and-visualize-climate-data-in-python-cfd6d8350322)
> 
> [**如何不写一行代码下载卫星图像**](https://medium.com/@mahyar.aboutalebi/how-to-download-satellite-images-without-writing-a-single-line-of-code-c08b1f910203)
> 
> [**使用地理空间大数据制作短视频的 Python 长脚本**](https://medium.com/@mahyar.aboutalebi/a-long-python-script-to-make-a-short-video-using-geospatial-big-data-9b0de4a7e47f)
> 
> [**使用 Python (Google Colab) 可视化地理空间野火烟雾数据**](https://medium.com/@mahyar.aboutalebi/hrrr-smoke-model-visualization-with-python-in-google-colab-7877e535e851)
