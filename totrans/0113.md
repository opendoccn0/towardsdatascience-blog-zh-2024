# 从照片中移除游客的简单方法

> 原文：[`towardsdatascience.com/an-easy-way-to-remove-tourists-from-photos-8cf18e1c569d`](https://towardsdatascience.com/an-easy-way-to-remove-tourists-from-photos-8cf18e1c569d)

### 快速成功数据新闻学

![DALL-E3 拍摄的泰姬陵照片](img/182863e9c53a883a695dea9f36033ce9.png)

DALL-E3 拍摄的泰姬陵照片

如果你拍摄著名地标或进行任何天体摄影，你可能知道*图像堆叠*。这是一个过程，你拍摄许多静止的照片，然后将它们堆叠（平均）在一起以去除噪声或其他不需要的元素。

这些技术可以移除任何在照片地点移动的东西，包括人。例如，Adobe Photoshop 有一个“人群移除”脚本，可以神奇地消失非静止物体。它依赖于一个称为*中值*的统计平均值，它只是按从小到大的顺序排列的数字列表中的“中间”值。

此过程需要多张照片。这些照片最好使用三脚架固定的相机拍摄，以便你想要移除的对象从一张图像到下一张图像改变位置，而背景保持不变。你通常需要大约 20 秒间隔的 10 到 30 张照片，或者从视频中提取的类似间隔的帧。

使用*平均值*，你*求和*数字并除以总数。使用*中值*，你*排序*数字并选择中间值。

在以下图中，显示了一行五张图像，每张图像中都有相同的像素位置被勾勒出来。第四张图像捕捉到了一只黑色乌鸦飞过。如果你用平均值堆叠，鸟的存在会持续存在。但如果你对图像进行中值堆叠——也就是说，对红色、绿色和蓝色通道进行排序并取中间值——你将得到每个通道的背景值（255）。鸟的痕迹不复存在。

![具有相同像素高亮及其 RGB 值显示的五张图像。中值堆叠移除了黑色像素（来自作者[Impractical Python Projects](https://a.co/d/fH1yfgi)）](../Images/bd9aa3d6627b3c028006bb664900defd.png)

五张具有相同像素高亮的图像及其 RGB 值显示。中值堆叠移除了黑色像素（来自作者[Impractical Python Projects](https://a.co/d/fH1yfgi)）

当你使用中值平均时，虚假值会被推到列表的末端。这使得移除异常值变得容易，例如天文照片中的卫星和地标照片中的游客，只要包含异常值（在相同位置）的图像数量少于图像总数的一半。

带着这些知识，我们可以编写一个图像堆叠程序。为了原型设计，我们将使用五张合成月球图像，每张图像都“损坏”了一架飞过的飞机。我们将使用 URL 地址直接从[GitHub 仓库](https://github.com/rlvaugh/Impractical_Python_Projects/tree/master/Chapter_15/moon_cropped)加载这些图像。

![用于测试中值堆叠方法的合成月亮照片（作者来自《不切实际的 Python 项目》）](img/e49e3101807b4c5021875d3c892945a6.png)

用于测试中值堆叠方法的合成月亮照片（作者来自[《不切实际的 Python 项目》](https://a.co/d/fH1yfgi)）

我们的目标是编写一个 Python 程序，完全从照片中移除飞机，只留下月亮的图像。我保证这会比 PhotoShop 订阅便宜得多！

* * *

## 代码

以下代码是在 JupyterLab 中编写的，并按单元格逐个展示。第一部分使用了 Pillow 库；第二部分使用更复杂的 OpenCV 库重复了该过程。

### 导入库

使用 Python 堆叠图像有多种方法。我们将从最简单的方法开始，使用名为*[Pillow](https://pypi.org/project/pillow/)*的轻量级（且免费）第三方 Python 模块。它是已停止维护的*Python Imaging Library (PIL)*的后续项目。

Pillow 模块“分支”了 PIL 仓库，并升级了 Python 3 的代码。你可以在 Windows、macOS 和 Linux 上使用 Pillow，它支持包括 PNG、JPEG、GIF、BMP 和 TIFF 在内的许多图像格式。它提供了标准的图像处理程序，例如改变单个像素、遮罩、处理透明度、过滤和增强以及添加文本。但 Pillow 真正的优势在于它能够轻松编辑多张图片。

安装 Pillow 很简单。要使用 pip 工具，请访问这个[网站](https://pillow.readthedocs.io/en/stable/installation/basic-installation.html)。对于 Anaconda，使用`conda install pillow`。

> 注意：大多数主要的 Linux 发行版都包含在之前包含 PIL 的软件包中的 Pillow，所以你可能已经系统上安装了 Pillow。无论你的平台如何，如果 PIL 已经安装，在安装 Pillow 之前你需要先卸载它。

为了从 URL 地址读取图像，我们需要`requests`库来发送 HTTP/1.1 请求，以及来自`io`模块的`BytesIO`类。

当你使用`requests`下载图像时，图像数据以*二进制流*的形式接收。为了使用 PIL 库将此二进制流作为图像打开，它必须被转换成一个文件对象。`BytesIO`类提供了一种在内存中像文件一样处理二进制数据（字节）的方法。

Python 的`io`模块是预安装的，但你需要使用以下任一方式安装`requests`：

`pip install requests`

或

`conda install requests`

我们还需要 Python 的数值包[NumPy](https://numpy.org/install/)及其标准可视化包[Matplotlib](https://matplotlib.org/stable/install/index.html)。你可以在之前的超链接中找到安装说明。

```py
import numpy as np
import matplotlib.pyplot as plt
import requests
from io import BytesIO
from PIL import Image
```

为了向后兼容，Pillow 仍然以`PIL`的形式导入。

### 加载和转换图像

下一个单元格使用 Pillow 的 `Image.open()` 方法从 GitHub 加载五张图像，并将它们存储在一个列表中。此方法返回一个类类型为 `PIL.PngImagePlugin.PngImageFile` 的对象。

要计算图像的中值，我们需要使用 NumPy 的 `array()` 方法将它们转换为 NumPy 数组。

```py
# Load images:
image_urls = ['https://bit.ly/3Z1A7VL',
              'https://bit.ly/3z9G48n',
              'https://bit.ly/3zckWyl',
              'https://bit.ly/3zcl0hz',
              'https://bit.ly/3Xb5tXi']
images = []

for url in image_urls:
    response = requests.get(url)
    img = Image.open(BytesIO(response.content))
    images.append(img)

# Convert images to numpy arrays
image_arrays = [np.array(img) for img in images]
```

注意我们如何在 `Image.open()` 方法中应用了 `BytesIO` 类，因为这个方法期望一个文件对象。

### 在您的机器上存储的图像处理

当处理存储在您计算机上的图像时，您不需要之前用于从 URL 地址导入的代码。您只需引用您的文件夹路径或将图像移动到与笔记本或脚本相同的文件夹中。如果您在机器上存储了月亮图片，这将看起来像这样：

```py
# How to load images stored in the same folder as your code:
image_files = ['moon_1.png', 'moon_2.png', 
               'moon_3.png', 'moon_4.png', 
               'moon_5.png']

images = [Image.open(img) for img in image_files]
```

我们将在整个项目的剩余部分继续使用 URL 方法。

### 创建中值图像

下一个单元格中的代码将我们的图像列表（存储为 NumPy 数组）堆叠起来，计算每个像素的中值，然后将这个堆叠数组转换回 PIL 格式以进行显示。

```py
# Stack images along a new dimension:
stacked_images = np.stack(image_arrays, axis=-1)

# Compute the median along the new dimension:
median_image = np.median(stacked_images, axis=-1).astype(np.uint8)

# Convert the median image back to PIL format:
median_image_pil = Image.fromarray(median_image)
```

在第一步中，`np.stack()` NumPy 方法沿着一个新轴连接数组序列。轴只是 NumPy 执行操作的一个维度。例如，一维数组是一个数字的线性序列。二维数组是一个矩阵。在这里，`axis=-1` 参数指定新轴应添加为结果数组的 *最后一个* 维度。

因此，如果您有多个二维图像（灰度）或三维图像（彩色），此行将它们组合成一个具有额外维度的单个数组。这个新维度将包含所有不同的图片，让您能够对它们执行操作。

接下来，我们使用 NumPy 的 `median()` 方法计算这个新维度上的中值。我无需告诉你它做什么。输出是一个 NumPy 的 `[uint8](https://numpy.org/doc/stable/user/basics.types.html)` 数据类型的单个图像。

最后，我们使用 PIL 的 `Image.fromarray()` 方法将中值堆叠的图像转换为 PIL 格式以进行显示。

### 显示堆叠的图像

最后一个单元格使用 Matplotlib 的 `imshow()` 方法显示图像。

```py
# Display the result in Jupyter Notebook:
plt.imshow(median_image_pil)
plt.axis('off')  # Hide the axis
plt.show()
```

这是结果。尽管每个输入图像都包含飞机轮廓，但最终图像却是纯月亮。

![中值堆叠的月亮图像（作者提供）](img/6337f0c088825f4888adc1f0d50feecb.png)

中值堆叠的月亮图像（作者提供）

这种方法的一个优点是，这张月亮图像的每一部分都是真正的月亮图像，而不同于一些“猜测”模糊背景的 AI 技术。当然，如果您只有一张图像，AI 方法是您的唯一解决方案。

### 使用 OpenCV 堆叠图像

[OpenCV](https://opencv.org/) 是 Python 最受欢迎的计算机视觉库。它比 Pillow 复杂得多，但如果您是 OpenCV 用户，这里有一种方法（这假设图像存储在您的代码相同的文件夹中）：

```py
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the images:
image_files = ['moon_1.png', 'moon_2.png', 
               'moon_3.png', 'moon_4.png', 
               'moon_5.png']

images = [cv2.imread(img) for img in image_files]

# Stack images along a new dimension:
stacked_images = np.stack(images, axis=-1)

# Compute the median along the new dimension:
median_image = np.median(stacked_images, axis=-1).astype(np.uint8)

# Display the result in Jupyter Notebook:
plt.imshow(cv2.cvtColor(median_image, cv2.COLOR_BGR2RGB))
plt.axis('off')  # Hide the axis
plt.show()
```

由于 OpenCV 默认将图像视为 NumPy 数组，因此与 Pillow 相比，所需的转换和代码更少。

### 移除游客

那么，这段代码是如何移除游客的呢？以下是从泰姬陵的一个例子：

![输入图片（原始图片来自 Rowan Heuvel、Ben White、Jonathon Reed、Tim Bogdanov、Daniel Chekanov 和 Suhyeon Choi 在 Unsplash）](img/f6706d46360263e90b04b7c99e91bbbb.png)

输入图片（原始图片来自 Rowan Heuvel、Ben White、Jonathon Reed、Tim Bogdanov、Daniel Chekanov 和 Suhyeon Choi 在 Unsplash）

![清理游客的泰姬陵照片（原始照片由 Rowan Heuvel 在 Unsplash 上拍摄）](img/247fa32d8b752230cfa067387c76e4fe.png)

清理游客的泰姬陵照片（原始照片由 Rowan Heuvel 在 Unsplash 上拍摄）

这种技术的局限性是存在的。如果你曾经去过泰姬陵、比萨斜塔或许多其他著名地标，你肯定注意到了它们不仅仅是人多，而是*过度饱和*！在这些条件下拍一张没有游客的照片需要另一种古老的（而且痛苦的）摄影技巧：黎明时分出现！

* * *

## 概要

*中值堆叠*允许你从静态图像中移除*短暂元素*，例如游荡的游客。这些短暂元素被视为*异常值*，包含异常值（在相同位置）的图像数量应少于总图像数量的一半。

在这个项目中，我们使用了 Python 的 Pillow 和 OpenCV 库来执行中值堆叠。想了解更多图像堆叠程序，请查看我的书籍，《不切实际的 Python 项目》，可在网上和像 Barnes and Noble 这样的书店找到。

> [**《不切实际的 Python 项目：有趣的编程活动让你变得更聪明》](https://a.co/d/6tiD6qz)

* * *

## 感谢！

感谢阅读和点赞，并请关注我，未来还有更多*快速成功数据科学*和*快速成功数据新闻学*文章。
