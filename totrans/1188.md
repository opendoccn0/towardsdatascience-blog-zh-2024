# 使用卫星图像追踪大盐湖的萎缩（Python）

> 原文：[`towardsdatascience.com/tracking-the-great-salt-lakes-shrinkage-using-satellite-images-python-d8b3b04538cf`](https://towardsdatascience.com/tracking-the-great-salt-lakes-shrinkage-using-satellite-images-python-d8b3b04538cf)

![基于从 2014 年到 2023 年的无云 Landsat-8 图像的大盐湖区域时间序列，由作者可视化](img/93e5985480aaadf9cbe653619423a97b.png)

基于从 2014 年到 2023 年的无云 Landsat-8 图像的大盐湖区域时间序列，由作者可视化

## 目录

1.  🌅 **大盐湖萎缩问题简介**

1.  💾 **下载 Landsat-8 图像**

1.  📈 **大盐湖区域时间序列统计文件**

1.  ⚙️ **处理 Landsat-8 图像**

1.  🗺️ **大盐湖图像可视化**

1.  **🎥 大盐湖萎缩时间序列**

1.  📉 **分类图像中的大盐湖区域时间序列**

1.  ⚖️ **比较统计文件和图像中的时间序列**

1.  **📄 结论**

1.  **📚 参考文献**

* * *

### 🌅 **大盐湖萎缩问题简介**

美国犹他州的大盐湖正经历长期的萎缩。根据几份报告，与 1986 年的最大面积相比，湖泊萎缩了超过 30%。关于这个湖泊水位下降的原因，提到了几个，包括气候变化和农业用水分配。

关于气候变化因素，据报道，降水模式已经改变，温度上升，这两者都导致了积雪减少和湖泊入流减少。

关于第二个原因，过去几年城市和农业区域都有所扩大。城市和农业部门需求的增加进一步导致了水位的下降。

长期的下降对生态系统有影响，尤其是对空气和水质量。湖床区域的暴露增加了空气和水质量的风险，因为会释放灰尘和盐分。

由于情况是动态的，并且有关于追踪水位下降的持续讨论，我决定写这篇帖子来展示我们可以如何使用卫星图像来监测湖泊表面积的变化，作为萎缩的指标。

我使用了 2014 年至 2023 年间 Landsat-8 捕获的所有图像，并在 Google Colab 中使用 Python 进行分析。如果你对提取过去任何时期湖泊表面积的时间序列，或者将这种方法应用于其他湖泊感兴趣，这篇博客文章就是为你准备的。

* * *

### 💾 **下载 Landsat-8 图像**

对于下载 Landsat-8 图像，我使用了一个名为 AρρEEARS 的 Web 应用程序。您可以通过这个 Web 应用程序下载您感兴趣区域（AOI）的卫星图像。图像将被裁剪，并提供元数据和统计文件。您只需为 AOI 绘制一个多边形，选择产品，并选择开始和结束日期。我已经写了一篇关于这个 Web 应用程序的帖子，在这里：

> [**如何不写一行代码下载卫星图像**](https://medium.com/@mahyar.aboutalebi/how-to-download-satellite-images-without-writing-a-single-line-of-code-c08b1f910203)

对于这篇帖子，我在大盐湖周围绘制了一个多边形，选择了 Landsat-8 ARD 产品，并将开始和结束时间设置为覆盖 2014 年至 2023 年夏季（六月、七月和八月）的时期。只考虑夏季捕获的图像的决定基于两个原因：（1）夏季获得较少云层的图像的可能性更高，（2）它限制了总的图像数量，从而限制了计算时间。由于我们正在下载这些月份内所有年份的 Landsat-8 图像，因此结果（湖泊的估计表面积）在不同年份之间是可比的。

**数据政策：** 根据 USGS 网站，“*从 USGS 下载的 Landsat 数据没有限制；可以按需使用或重新分发*”（***[[链接](https://lpdaac.usgs.gov/data/data-citation-and-policies/)](https://www.usgs.gov/faqs/are-there-any-restrictions-use-or-redistribution-landsat-data#:~:text=There%20are%20no%20restrictions%20on%20Landsat%20data%20downloaded,it%20can%20be%20used%20or%20redistributed%20as%20desired.)**）以及“*所有 LP DAAC 当前数据和通过 LP DAAC 获取的产品没有再利用、销售或重新分发的限制*”（***链接***）。

* * *

### 📈 统计文件中 The Great Salt Lake Area 的时间序列

在 AρρEEARS 提交请求后，你有两种方法来估算湖泊的表面积。选项 1 是使用在统计 CSV 文件中报告的预计算的水像素数量，选项 2 是通过处理分类图像来计数水像素，我稍后会解释。要选择选项 1，从 AρρEEARS 下载两个文件：“L08–002-QA-PIXEL-CU-Statistics-QA.csv”和“L08–002-QA-PIXEL-CU-lookup.csv”。

让我们快速查看每个文件：

![L08–002-QA-PIXEL-CU-Statistics-QA.csv 的快照，图片由作者提供](img/844ae0ce44417609e751cfe3f477840a.png)

L08–002-QA-PIXEL-CU-Statistics-QA.csv 的快照，图片由作者提供

![L08–002-QA-PIXEL-CU-lookup.csv 的快照，图片由作者提供](img/5cad01e7cb6ccda75337518f83f89ba4.png)

L08–002-QA-PIXEL-CU-lookup.csv 的快照，图片由作者提供

如您在第一个文件“L08–002-QA-PIXEL-CU-Statistics-QA.csv”中看到的，每个图像（行）中每个类别（列）的像素数量都被报告了。为了解码这些列名，我们需要第二个文件，即“L08–002-QA-PIXEL-CU-lookup.csv”。如果您过滤标记为‘Water’的列，您可以找到对应的水像素的类别名称（列）：

![L08–002-QA-PIXEL-CU-lookup.csv 过滤后的水像素快照，图片由作者提供](img/626665061887ecb4f698f771ed0abe0e.png)

L08–002-QA-PIXEL-CU-lookup.csv 过滤后的水像素快照，图片由作者提供

我们可以看到，考虑用于水类别的代码是 21890、21952、22146、22208、54662、54724、54918、54980。因此，如果我们只从“L08–002-QA-PIXEL-CU-Statistics-QA.csv”中选择这些列，并获取计数像素的总和，我们就可以可视化过去 10 年大盐湖区域的时序图。让我们编写一个 Python 脚本来绘制这个图表：

```py
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.dates as mdates

csv_file_path = 'L08-002-QA-PIXEL-CU-Statistics-QA.csv'

# Column names for the water class
selected_columns = ['21890', '21952', '22146','22208','54662','54724','54918','54980']

# Read the CSV file into a pandas DataFrame
df = pd.read_csv(csv_file_path)

# Convert the 'date' column to datetime format
df['date'] = pd.to_datetime(df['Date'])

# Select the water column
selected_data = df[['Date'] + selected_columns]

# Calculate the summation for each row
selected_data['sum'] = selected_data[selected_columns].sum(axis=1)

# Plotting
plt.figure(figsize=(10, 6))
plt.plot(selected_data['Date'], selected_data['sum'], marker='o', linestyle='-', color='b')

plt.title('Summation of Water Pixles Over Time')
plt.ylabel('Sum')
plt.grid(True)

locator = mdates.MonthLocator() 
plt.gca().xaxis.set_major_locator(locator)

plt.xticks(rotation=45) 
plt.tight_layout()  
plt.show()
```

输出将是：

![大盐湖上 Landsat-8 图像中分类为水的总水像素的时间序列（2014 年至 2023 年），图片由作者提供](img/dad0dc0435aabab91f88142221c74f89.png)

大盐湖上 Landsat-8 图像中分类为水的总水像素的时间序列（2014 年至 2023 年），图片由作者提供

> **然而，这个图表并不很有信息量！为什么？**

如果我们绘制每个图像中分类为水的像素数量，不能保证每个 Landsat 图像可以覆盖整个湖泊。此外，我们正在过滤掉多云像素。换句话说，即使 Landsat 图像覆盖了整个湖泊，如果湖上有云，则分类为水的干净像素数量会低估整个湖泊的表面积。以下两个图像作为这两个问题的示例：

![2015 年 7 月 1 日（左）和 2015 年 6 月 22 日（右）在大盐湖上捕获的 landsat-8 图像，图片由作者提供](img/f4bfda665e399377e1bb7f886196f845.png)

2015 年 7 月 1 日（左）和 2015 年 6 月 22 日（右）在大盐湖上捕获的 landsat-8 图像，图片由作者提供

如您在此处所见，左边的图像（2015 年 7 月 1 日）没有覆盖整个湖泊并且已被部分裁剪。基于这张图像计算湖泊面积可能会误导，因为它可能会显示时间序列中的显著下降。至于右边的图像（2015 年 6 月 22 日），虽然它覆盖了整个湖泊，但水像素的数量可能不会为计算面积提供准确的信息。如图所示，多云像素已被过滤掉，导致湖泊表面积的低估。

此外，时间序列图并不具有信息性，因为它显示了每个图像的总水像素，这使得观察整体下降趋势变得具有挑战性

为了修复这些问题，我们需要稍微修改代码。首先，我们不会绘制每张图像中的水像素数量，而是聚合数据，并获取每年报告的水像素最大计数。其次，我们将使用以下转换绘制湖泊面积（平方公里）：

*湖泊面积（平方公里）= (Landsat 像素大小) x (水像素数量) / 10⁶*

**Landsat 像素大小 = 30m x 30m*

```py
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.dates as mdates
from scipy.stats import linregress

csv_file_path = 'L08-002-QA-PIXEL-CU-Statistics-QA.csv'

# Column names for water pixels
selected_columns = ['21890', '21952', '22146', '22208', '54662', '54724', '54918', '54980']

# Read the CSV file into a pandas DataFrame
df = pd.read_csv(csv_file_path)

# Convert the 'date' column to datetime format
df['date'] = pd.to_datetime(df['Date'])

# Extract the year from the 'date' column
df['year'] = df['date'].dt.year

# Select the columns
selected_data = df[['year'] + selected_columns]

# Calculate the summation for each row
selected_data['sum'] = selected_data[selected_columns].sum(axis=1)

# Calculate the maximum value for each year
max_values_per_year = selected_data[['year','sum']].groupby('year').max()

# Convert to area (sqKm)
max_values_per_year['area']=max_values_per_year['sum']*30*30/1000000

# Plotting
plt.figure(figsize=(12, 6))
plt.bar(max_values_per_year.index, max_values_per_year['area'], color='lightblue', label='Max Area Per Year')
plt.plot(max_values_per_year.index, max_values_per_year['area'], marker='o', linestyle='-', color='b', label='Trend Line')

# Linear regression for trend line
slope, intercept, _, _, _ = linregress(max_values_per_year.index, max_values_per_year['area'])
trend_line = slope * max_values_per_year.index + intercept

# Displaying the trend equation
plt.plot(max_values_per_year.index, trend_line, color='red', linestyle='--', label=f'Trend Line: y = {slope:.4f}x + {intercept:.4f}')

plt.xticks(fontweight='bold')
plt.yticks(fontweight='bold')

plt.title('Maximum Area of The Great Salt Lake Per Year')
plt.ylabel('Max Area (SqKm)', fontsize=12, fontweight='bold')
plt.grid(True)
plt.legend(loc='center')
plt.show()
```

图表将如下所示：

![从 2014 年到 2023 年大盐湖区域的时间序列数据，由统计文件派生。图片由作者提供](img/d3e225aca9ede4a4b84f4b7a495f33d2.png)

从 2014 年到 2023 年大盐湖区域的时间序列数据，由统计文件派生。图片由作者提供

> 改进了，但仍存在不准确的可能性。

我们在代码中的调整，尤其是数据的聚合，已经很有帮助。然而，结果可能仍然不准确，因为我们从每年捕获的所有图像中提取了湖泊的最大面积。例如，让我们考虑 2015 年最佳清晰图像有 15%的云。当云被过滤掉时，我们最终低估了湖泊的表面积 15%。

为了解决这个问题，我们需要与湖泊上捕获的原始分类图像一起工作。具体来说，我们应该下载所有分类图像，并在每年的每张图像上叠加被分类为水的像素。这个过程将使我们能够为每年的湖泊创建最准确的无云图像，并准确提取表面积。我们将在下一节中介绍这种方法。

* * *

### ⚙️ **处理 Landsat-8 图像**

在本节和下一节中，我们不会处理统计文件，而是将使用 Landsat-8 的实际分类图像。

您可以手动从 AρρEEARS 或通过 API 下载名为 L08.002_QA_PIXEL_CU_doy_aid0001 的文件。如果您选择使用 API，请在搜索字段中键入“QA_Pixel”，然后选择所有文件，并在 AρρEEARS 中点击“下载”。然后，您可以通过以下代码通过 API 下载文件：

第一步：创建文件夹

```py
import os

# List of folder names
folders = ['QA', 'Clear_Image', 'Map', 'Animation']

base_path = '/content'  

# Create folders
for folder in folders:
    folder_path = os.path.join(base_path, folder)
    os.makedirs(folder_path, exist_ok=True)
    print(f"Folder '{folder}' created at '{folder_path}'")
```

第二步：设置您的令牌

```py
import os
import requests

response = requests.post('https://appeears.earthdatacloud.nasa.gov/api/login', auth=('YOUR USERNAME', 'YOUR PASSWORD'))
token_response = response.json()
token = token_response['token']
```

第三步：读取文本文件中保存的 URL 并下载文件：

```py
txtfile = 'Great-Salt-Lake-download-list.txt' 
filenames = [] # list to store filenames
urls = [] # list to store URLs without filename

with open(txtfile) as file:
    for line in file:
        url = line.strip() # remove newline character
        filename_index = url.find('L08.002') # get index of filename
        url_without_filename = url[:filename_index-1] # get URL without filename
        print(url_without_filename)
        filename = url[filename_index:] # get filename
        print(filename)

        response = requests.get(url_without_filename,
                                headers={'Authorization': 'Bearer {0}'.format(token)},
                                allow_redirects=True,
                                stream=True)
        dest_dir = "/content/QA"
        filepath = os.path.join(dest_dir, filename)
        os.makedirs(os.path.dirname(filepath), exist_ok=True)

        # write the file to the destination directory
        with open(filepath, 'wb') as f:
          for data in response.iter_content(chunk_size=8192):
            f.write(data)
```

这些代码创建文件夹，设置您的令牌，并从 AppEARS 服务器下载到您的 QA 文件夹中的分类 Landsat-8 图像。

在第一步中，我们创建了四个文件夹：QA、Clear_Image、Map 和 Animation。其中，“QA”文件夹用于存放原始分类图像，“Clear_Image”文件夹用于保存每年湖泊的无云图像，“Map”文件夹用于存储基于无云图像的大盐湖地图，“Animation”文件夹用于保存时间序列文件。

如果您正确遵循这些步骤，您应该会在您的目录中有“QA_Pixel”文件：

![下载图像后的 QA 文件夹快照。图片由作者提供](img/61c251ec2d6ae1a23bc5b446c513164b.png)

下载图像后的 QA 文件夹快照。图片由作者提供。

现在我们已经将图像分类到我们的目录中，我们需要将这些图像叠加起来，保留每年被分类为水的像素，并将这些栅格层保存为 Geotiff 文件。这个过程可以通过以下方式完成：

```py
import os
import numpy as np
import rasterio
from datetime import datetime
import matplotlib.pyplot as plt
from matplotlib.colors import ListedColormap
import pandas as pd

# Define the QA values to keep
qa_values = [21890, 21952, 22146, 22208,54662, 54724, 54918, 54980]

# List all files in the folder
qa_folder = '/content/QA'
all_files = os.listdir('/content/QA')

# Loop over year
for year in range(2014,2024):
  print(year)

  # Initialize an empty array to store the water pixels
  water_pixels = None

  # Filter files based on the condition 
  QA_list = [file for file in all_files if str(year) in file]
  for QA_filename in QA_list:
    if QA_filename.endswith('.tif'):
      date_str = QA_filename.split('_')[4][3:]
      date_obj = datetime.strptime(date_str, '%Y%j')
      date = date_obj.date()
      print('Processing date:', date)

      # Read the QA tif files
      qa_file = os.path.join(qa_folder, QA_filename)

      with rasterio.open(qa_file) as qa_src:
        # Read the data and metadata from the tif files
        qa_data = qa_src.read(1)

        # Skip if all the values are nan
        qa_data_zeros = np.all(qa_data == 1)

        if qa_data_zeros:
          continue

        profile = qa_src.profile

        # Replace water values  with 2 and make the rest NaN
        qa_data = qa_data.astype(float)  # Convert to float dtype

        qa_data[np.isin(qa_data, qa_values)] = 2
        qa_data[~np.isin(qa_data, [2])] = np.nan

        # Add the water pixels to the array
        if water_pixels is None:
          water_pixels = qa_data.copy()
        else:
          water_pixels = np.nanmax(np.stack([water_pixels, qa_data]), axis=0)

        # Create a new raster with the water pixel
        profile.update(count=1)
        with rasterio.open(f'/content/Clear_Image/Great_Salt_Lake_{year}.tif', 'w', **profile) as dst:
          dst.write(water_pixels.reshape(profile['height'], profile['width']), 1) 
```

脚本首先定义代表水像素的 QA 值，然后列出指定 QA 文件夹中的文件。接下来，脚本初始化一个数组来存储每年水像素，并遍历从 2014 年到 2023 年的年份。对于给定年份的每个 QA 文件，它读取文件，将水值替换为任意数字（我在代码中使用的是 2），并将其余设置为 NaN。然后它更新水像素数组，创建一个新的包含水像素的栅格，并将其写入“Clear_Image”文件夹中的 Geotiff 文件。

以下动画说明了脚本如何保持大盐湖上 Landsat-8 图像中的水像素，以生成 2021 年的无云图像。

![通过水像素完成创建 2021 年无云图像的动画。图片由作者提供](img/779b113085056d56f48e5ce9c6942f4f.png)

通过水像素完成创建 2021 年无云图像的动画。图片由作者提供

执行代码后，你应该在你的目录中保存了每年完整且无云的大盐湖图像。

![处理图像后 Clear Image 文件夹的快照。图片由作者提供](img/ee44c20d9409d474869163b7bed92d12.png)

处理图像后 Clear Image 文件夹的快照。图片由作者提供。

* * *

### 🗺️ 大盐湖图像的可视化

在计算湖泊表面积之前，让我们绘制我们在上一步导出的栅格文件，以检查无云图像并可视化湖泊面积从 2014 年到 2023 年的变化。

```py
import os
import matplotlib.pyplot as plt
import rasterio

def plot_raster_files(folder_path):
    # Get a list of all raster files in the folder
    raster_files = [f for f in os.listdir(folder_path) if f.endswith('.tif')]
    raster_files.sort()

    # Set up subplots
    rows, cols = 2, 5  
    fig, axes = plt.subplots(rows, cols, figsize=(15, 8))

    # Loop through raster files and plot them in subplots
    for i, file_name in enumerate(raster_files):
        date_str = file_name.split('_')[3][0:5]
        file_path = os.path.join(folder_path, file_name)
        print(file_path)

        # Open the raster file
        with rasterio.open(file_path) as src:
            # Read raster data
            raster_data = src.read(1)

            # Plotting
            ax = axes[i // cols, i % cols]
            cmap = ListedColormap(['white', 'blue'])
            ax.imshow(raster_data, cmap=cmap, vmin=0, vmax=2)
            ax.set_title(date_str)
            ax.set_xticks([])
            ax.set_yticks([])

    # Adjust layout for better visualization
    plt.tight_layout()
    plt.show()

Geotiff_folder = '/content/Clear_Image'
plot_raster_files(Geotiff_folder)
```

输出将如下所示：

![基于 2014 年至 2023 年无云 Landsat-8 图像的大盐湖面积，由作者可视化](img/cbda8098d422933f30dea15ad12d8a76.png)

基于 2014 年至 2023 年无云 Landsat-8 图像的大盐湖面积，由作者可视化

首先，我们可以看到这些图像覆盖了整个湖泊，且无云，解决了我们在基于统计文件绘制湖泊面积时间序列时讨论的问题。其次，我们可以看到最大面积出现在 2016 年或 2017 年，而最小面积出现在 2022 年。

* * *

### 🎥 大盐湖萎缩的时间序列图

为了动态可视化大盐湖表面积的变化，我们可以导出湖泊的单个地图并将它们按顺序排列，以从 2014 年到 2023 年创建时间序列图。这可以通过以下方式完成：

第 1 步：从无云 GeoTIFF 文件中导出单个地图。

```py
# List all files in the folder
Geotiff_folder = '/content/Clear_Image'
all_files = os.listdir(Geotiff_folder)

# Loop over files
for Lake_filename in all_files:
    if Lake_filename.endswith('.tif'):
      date_str = Lake_filename.split('_')[3][0:4]

      # Open the raster file
      with rasterio.open(os.path.join(Geotiff_folder,Lake_filename)) as src:
        # Read raster data
        raster_data = src.read(1)
        cmap = ListedColormap(['white','blue'])
        plt.imshow(raster_data,cmap=cmap, interpolation='nearest', vmin=0, vmax=2)
        plt.title(f'Great Salt Lake {date_str}')
        # Turn off the axis
        plt.axis('off')
        # Save the plot to a file 
        plt.savefig(f'/content/Map/{date_str}.png')
```

第 2 步：将这些地图合并以创建时间序列图。

```py
from PIL import Image
import os
import glob

folder_path = '/content/Map'
output_gif = os.path.join('/content/Animation', 'Lake_animation.gif')

# Get a sorted list of all jpg files in the folder
file_list = sorted(glob.glob(os.path.join(folder_path, '*.png')))

# Set the desired dimensions for the images
width, height = 700, 500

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

frames[0].save(output_gif,save_all=True,append_images=frames[1:],
        duration=500,  # Set the duration in milliseconds
        loop=0,        # Set the number of loops (0 means infinite)
        optimize=True)
```

时间序列图将如下所示：

![基于 2014 年至 2023 年无云 Landsat-8 图像的大盐湖面积时间序列图，由作者可视化](img/93e5985480aaadf9cbe653619423a97b.png)

基于从 2014 年到 2023 年的无云 Landsat-8 图像的大盐湖区域时间序列，由作者可视化

> 观察一下 2019 年至 2022 年之间发生的显著变化！

* * *

### 📉 **分类图像中的大盐湖区域时间序列**

与我们根据统计数据文件（选项 1）提取的湖泊表面积时间序列数据的部分类似，我们现在可以从无云 Landsat-8 图像中估计表面积。在下面的脚本中，我们读取无云 GeoTIFF 文件，计算水像素数量，将它们转换为平方公里表面积，并绘制时间序列及其趋势。

```py
import os
import re
import rasterio
import matplotlib.pyplot as plt
from scipy.stats import linregress

folder_path = "/content/Clear_Image"
value_to_count = 2

files = [f for f in os.listdir(folder_path) if f.endswith('.tif')]
files.sort()

data = {'dates': [], 'pixel_counts': []}

for file in files:
    with rasterio.open(os.path.join(folder_path, file)) as src:
        array = src.read(1) 
        pixel_count = (array == value_to_count).sum()
        date = file.split('_')[3][0:4]
        data['dates'].append(date)
        data['pixel_counts'].append(pixel_count)

# Create a DataFrame
df = pd.DataFrame(data)

# Convert to area (sqKm)
df['area']=df['pixel_counts']*30*30/1000000

# Plotting
plt.figure(figsize=(12, 6))
plt.bar(df['dates'], df['area'], color='lightblue', label='Max Area Per Year')
plt.plot(df['dates'], df['area'], marker='o', linestyle='-', color='b', label='Trend Line')

# Linear regression for trend line
slope, intercept, _, _, _ = linregress(df.index, df['area'])
trend_line = slope * df.index + intercept

# Displaying the trend equation
plt.plot(df.index, trend_line, color='red', linestyle='--', label=f'Trend Line: y = {slope:.1f}x + {intercept:.1f}')

plt.xticks(fontweight='bold')
plt.yticks(fontweight='bold')

plt.title('Maximum Area of The Great Salt Lake Per Year')
plt.ylabel('Max Area (SqKm)', fontsize=12, fontweight='bold')
plt.grid(True)
plt.legend(loc='center')
plt.show()
```

图表将如下所示：

![2014 年至 2023 年大盐湖区域的时间序列数据，来源于无云 Landsat-8 图像。图片由作者提供](img/5ff03d25170d6da211b8af9868fb762d.png)

2014 年至 2023 年大盐湖区域的时间序列数据，来源于无云 Landsat-8 图像。图片由作者提供

与我们基于统计数据文件所展示的图表相比，这个图表的主要区别在于它代表了我们可以从原始 Landsat-8 图像中估计的最准确的湖泊表面积。它显示了从 2014 年到 2016 年没有显著变化，2017 年和 2019 年（从约 4800 平方公里增加到约 5300 平方公里）有轻微扩张，但从 2019 年到 2022 年有显著下降（从约 5300 平方公里减少到约 4100 平方公里）。从 2022 年到 2023 年，我们再次观察到图表中的跳跃（从约 4100 平方公里增加到约 4700 平方公里），这很可能是由于去年收到的大量降雨，使得这一年变得湿润。

* * *

### ⚖️ **比较从统计数据文件和图像中提取的时间序列**

如前所述，仅根据 QA 统计数据文件分析表面积可能会产生误导，因为它没有补偿湖面上多云像素的过滤器，导致低估了面积。为了比较从统计数据文件计算出的表面积和从分类的 Landsat-8 图像中估计出的表面积，让我们将两者都绘制在同一布局上，看看如果我们只依赖统计数据文件，会发生多少低估：

```py
# Based on Images
import os
import re
import rasterio
import matplotlib.pyplot as plt
folder_path = "/content/Clear_Image"
value_to_count = 2

files = [f for f in os.listdir(folder_path) if f.endswith('.tif')]
files.sort()

data = {'dates': [], 'pixel_counts': []}

for file in files:
    with rasterio.open(os.path.join(folder_path, file)) as src:
        array = src.read(1) 
        pixel_count = (array == value_to_count).sum()
        date = file.split('_')[3][0:4]
        data['dates'].append(date)
        data['pixel_counts'].append(pixel_count)

# Create a DataFrame
df_image = pd.DataFrame(data)

# Convert 'Column1' from string to numeric
df_image['year'] = pd.to_numeric(df_image['dates'])

# Convert to area (sqKm)
df_image['area']=df_image['pixel_counts']*30*30/1000000

# Based on Statistics
csv_file_path = 'L08-002-QA-PIXEL-CU-Statistics-QA.csv'

# Column names for water pixels
selected_columns = ['21890', '21952', '22146', '22208', '54662', '54724', '54918', '54980']

# Read the CSV file into a pandas DataFrame
df_stat = pd.read_csv(csv_file_path)

# Convert the 'date' column to datetime format
df_stat['date'] = pd.to_datetime(df_stat['Date'])

# Extract the year from the 'date' column
df_stat['year'] = df_stat['date'].dt.year

# Select the columns
selected_data = df_stat[['year'] + selected_columns]

# Calculate the summation for each row
selected_data['sum'] = selected_data[selected_columns].sum(axis=1)

# Calculate the area for each year based on statistics
statistics_area_per_year = selected_data[['year','sum']].groupby('year').max()

# Convert to area (sqKm)
statistics_area_per_year['area']=statistics_area_per_year['sum']*30*30/1000000

# Convert the index to a list of integers
years = statistics_area_per_year.index.astype(int).tolist()

# Plotting
plt.figure(figsize=(10, 6))

# Plotting based on Images
plt.plot(df_image['year'], df_image['area'], label='Area of The Great Salt Lake using Images', marker='o')
plt.bar(df_image['year'], df_image['area'], color='lightblue')

# Plotting based on Statistics
plt.plot(years, statistics_area_per_year['area'], label='Area of The Great Salt Lake using Statistics', marker='o')
plt.bar(years, statistics_area_per_year['area'], color='lightcoral')

# Setting labels and title
plt.ylabel('Area (sqKm)')
plt.title('Comparison of Area based on Images and Statistics')
plt.legend()
```

脚本将每种方法报告的水像素数量转换为平方公里表面积，并绘制它们。生成的图表将如下所示：

![2014 年至 2023 年大盐湖区域的时间序列数据，来源于无云 Landsat-8 图像（选项 2）和统计数据文件（选项 1）。图片由作者提供](img/af7587845e55be89582290ec358fd354.png)

2014 年至 2023 年大盐湖区域的时间序列数据，来源于无云 Landsat-8 图像（选项 2）和统计数据文件（选项 1）。图片由作者提供

图表展示了从每种方法计算出的表面积：橙色线和红色条形图代表统计文件（选项 1），而蓝色线和条形图代表无云图像（选项 2）。如图所示，统计文件使我们能够追踪湖泊表面积增加或减少的一般模式。然而，如前所述，统计文件导致低估，从 2020 年的 150 平方公里到 2015 年的 1000 平方公里。2020 年从统计和云层无图像计算出的表面积之间的最小差异表明，2020 年捕获的 Landsat 图像几乎无云，覆盖了湖泊的大部分区域，解释了统计文件和云层无估计的像素计数相近。相反，2015 年的显著差异表明，2015 年 Landsat-8 在湖泊上捕获的最佳清晰图像仍然有许多多云像素或没有覆盖整个湖泊。

* * *

### **📄 结论**

卫星图像的一个应用是监测物体或景观的变化。在本研究中，我们使用了 2014 年至 2023 年间由 Landsat-8 捕获的图像来分析大盐湖表面积的波动，该地区由于过去几十年中显著萎缩而一直受到密切监测。我试图通过比较从两种不同方法估计的湖面面积，来突出细微误差如何导致我们的分析中出现误导和不准确的信息。这项分析显示，大盐湖出现了显著的萎缩，2019 年至 2022 年间约为 20%，2014 年至 2022 年间为 10%。有趣的是，2023 年的多雨年份在湖泊的恢复中发挥了关键作用，显示出 10%的增长。然而，2023 年之后的恢复仍然不确定，无法保证 2024 年会有进一步的改善。

* * *

### **📚 参考文献**

*从 2014 年到 2023 年的 Landsat-8 图像于 2024 年 2 月 20 日从[`lpdaac.usgs.gov`](https://lpdaac.usgs.gov,)检索，使用的是由美国地质调查局地球资源观测与科学（EROS）中心南达科他州苏福尔斯的 NASA EOSDIS 陆地过程分布式主动存档中心（LP DAAC）维护的[AppEEARS](https://appeears.earthdatacloud.nasa.gov)。2018 年*。

* * *

📱 在其他平台上与我联系，获取更多有趣的内容！ ***[LinkedIn](https://www.linkedin.com/in/mahyar-aboutalebi-08a91943)***，***[ResearchGate](https://www.researchgate.net/profile/Mahyar-Aboutalebi)***，***[Github](https://github.com/Mahyarona)***，和***[Twitter](https://twitter.com/mahyarona?lang=en)***。

通过以下链接可以找到相关帖子：

> [**卫星可以看到看不见的熔岩流和活跃的野火，但这是如何实现的？（Python）**](https://towardsdatascience.com/satellites-can-see-invisible-lava-flows-and-active-wildires-but-how-python-371915464d1c)
> 
> [从太空观看风暴：一个创建惊人视图的 Python 脚本](https://towardsdatascience.com/watching-storms-from-space-a-python-script-for-creating-an-amazing-view-79d8bb2f5ff1)
> 
> [一个长 Python 脚本，用于使用地理空间大数据制作短视频](https://medium.com/@mahyar.aboutalebi/a-long-python-script-to-make-a-short-video-using-geospatial-big-data-9b0de4a7e47f)
> 
> [Lexcube! 通过 Python 实现地理空间大数据的 3D 可视化](https://towardsdatascience.com/3d-visualization-of-geospatial-big-data-by-lexcube-python-a57512cabd69)
