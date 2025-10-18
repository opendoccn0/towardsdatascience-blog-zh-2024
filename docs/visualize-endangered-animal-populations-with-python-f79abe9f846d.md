# 使用 Python 可视化濒危动物种群

> 原文：[`towardsdatascience.com/visualize-endangered-animal-populations-with-python-f79abe9f846d`](https://towardsdatascience.com/visualize-endangered-animal-populations-with-python-f79abe9f846d)

### 快速成功数据科学

![Mathias Appel 的原始图像（CC0 1.0 Universal）](img/aeb32e4cb913cb196648a52e7a3fbfca.png)

原始图像由 Mathias Appel 拍摄 ([CC0 1.0 Universal](https://commons.wikimedia.org/wiki/File:Red_Panda_(31350780004).jpg))

*数据新闻学* 是一种利用数据分析、可视化和解释来讲述引人入胜且富有信息性故事的新闻领域。与数据科学家一样，数据记者利用数据和统计技术来揭示数据集中的趋势、模式和见解。当做得好的时候，他们的工作为新闻报道提供了背景和深度。

2008 年，*世界自然基金会日本* 开展了一场 [获奖](https://www.artofit.org/2020/11/24/populations-of-endangered-species-depicted-by-the-number-of-pixels/) 印刷宣传活动，该活动使用 *[图像像素化](https://en.wikipedia.org/wiki/Pixelation)* 来描绘濒危物种的种群。每张濒危动物的图片都被破坏，直到其像素数等于该物种现有成员的数量。图像越像素化、越不清晰，剩余的动物就越少。

这是一种吸引人们对许多物种困境的关注的好方法，[其他人](https://www.boredpanda.com/endagered-animals-pixels-extinction/?utm_source=bing&utm_medium=organic&utm_campaign=organic) 也复制了这次活动。在这个 *快速成功数据科学* 项目中，我们将编写代码，让您能够使用 *Python 图像库 (PIL)* 的 *Pillow* 分支重现这项获奖技术。

我们还将完善流程，以显示动物的 *原始* 和 *修改后* 的图片。当（遗憾的是）动物在修改后的图像中不再可识别时，这种设计很有用。以下是一个使用濒危的加利福尼亚秃鹰的例子：

![加利福尼亚秃鹰（公有领域，美国鱼类和野生动物管理局）](img/c901831f29059917d31a207b3cdfb691.png)

加利福尼亚秃鹰 ([公有领域，美国鱼类和野生动物管理局](https://commons.wikimedia.org/wiki/File:Gymnogyps_californianus_-Bitter_Creek_National_Wildlife_Refuge,_California,_USA_-flying-8.jpg))

右侧图像中的每个像素代表一只活着的秃鹰。这是一种展示剩余数量之少的强大方式。

* * *

## **涵盖的关键编程主题**

在这个项目中，我们将涵盖三个重要的编程技能：

+   如何编程式地从互联网加载图像。

+   如何使用 Pillow 编程式地操作图像。

+   如何编程式地为不同大小的图像添加注释。

* * *

## **您需要什么**

要运行代码，您需要 Pillow 和 Matplotlib 第三方库、濒危动物的图像以及每种动物今天存活的数量。

### 安装库：

要安装 **Pillow**，请使用：

`python3 -m pip install - upgrade Pillow`

或者，如果你是 Anaconda 用户：

`conda install pillow`

或者

`conda install -c anaconda pillow`

要安装 **NumPy** 和 **Matplotlib**，请使用：

`pip install numpy matplotlib`

或者

`conda install numpy matplotlib`

### 人口统计

由于人口估计差异很大，我使用来自维基百科、_[世界自然基金会](https://www.worldwildlife.org/species/directory?direction=desc&sort=extinction_status)_、[史密森尼](https://nationalzoo.si.edu/animals)和几个其他来源的报告值“三角测量”了一些数字。虽然不是“官方”的，但这些计数将使我们能够检查一系列像素化结果。

+   黑足狐狸：800

+   山 gorilla：1,000

+   黑犀牛：5,500

+   红熊猫：10,000

> 确定给定物种的存活个体数量是困难的。虽然统计大型哺乳动物，如大象的数量相对容易，但追踪每一只小狐狸是一个挑战。报告也是一个问题，因为一些来源只计算野生的动物，而其他来源包括动物园和繁殖中心的动物。

### 数字图像

找到图片的好地方是 *[维基共享资源](https://commons.wikimedia.org/wiki/Category:Images)*，这是一个免费使用的图片、声音、视频和其他媒体的媒体库。我已经选择了一些文件，但如果你想使用不同的动物，请在维基共享资源中搜索该动物，选择一张图片，点击 ***下载*** 按钮，并复制 ***文件 URL***（以下图中以灰色突出显示）。

![维基共享资源下载对话框，文件 URL 以灰色突出显示（原始老虎图像由 B_cool 提供，来自维基共享资源（CC By 2.0 Deed）)](img/35986aa5d6b4312394e0c9c93510ba6b.png)

[维基共享资源](https://commons.wikimedia.org/wiki/File:Panthera_Tigris_Jacksoni_(Malayan_Tiger).jpg) 下载对话框，文件 URL 以灰色突出显示（原始老虎图像由 [B_cool](https://www.flickr.com/people/34323424@N00) 提供，来自维基共享资源 ([CC By 2.0 Deed](https://creativecommons.org/licenses/by/2.0/deed.en)))

* * *

## 流程

工作流程如下：

1.  创建包含动物名称、图像文件 URL 和剩余动物数量的 Python 列表。

1.  使用 `urllib` 从互联网上加载图像。

1.  使用 PIL 打开、调整大小和重采样（像素化）图像。

1.  使用 PIL 连接原始图像和像素化图像。

1.  使用 NumPy 和 Matplotlib 标记并显示成对的图像。

* * *

## 代码

以下代码是在 JupyterLab 中编写的。如果你使用 JupyterLab，我建议你在 *输出单元格* 中 *禁用滚动*，这样你就不需要滚动来查看像素化的图片。在单元格中右键点击并选择 *禁用输出滚动*。如果你使用的是经典 Jupyter Notebook，选择 *单元格 > 当前输出 > 切换滚动*。

### 导入库

我们将使用`urllib`从*维基共享资源*加载图像，使用 PIL 调整图像大小和像素化图像，使用 Matplotlib 向图像添加文本（标签），并使用 NumPy 将图像的像素数据转换为 NumPy 数组，以便使用 Matplotlib 显示。

```py
import urllib.request
import numpy as np
import matplotlib.pyplot as plt
from PIL import Image
```

### 列出输入数据

我们需要包含动物名称、它们的图像 URL 以及每种物种在野外和圈养中存活数量的 Python 列表。这些列表中每个项目的顺序应该是*相同*的。也就是说，如果“黑足狐狸”在其中一个列表中是第一个，那么与之相关的项目应该在其他列表中也是第一个。

```py
# List of endangered animals:
animals = ['Black-footed Ferret', 'Mountain Gorilla', 
           'Black Rhino', 'Red Panda']
# List of image file locations on Wikipedia Commons:
pics = [
    'https://upload.wikimedia.org/wikipedia/commons/c/cf/Mustela_nigripes_2.jpg',
    'https://upload.wikimedia.org/wikipedia/commons/5/50/'
    'Mountain_Gorilla%2CBwindi%2C_Uganda_%2815135296098%29.jpg',
    'https://upload.wikimedia.org/wikipedia/commons/3/35/'
    'Black_Rhino_%2815797036788%29.jpg',
    'https://upload.wikimedia.org/wikipedia/commons/8/81/'
    'Red_Panda_%2831350780004%29.jpg'
]

# List of number of specimens believed to exist:
remaining = [800, 1_000, 5_500, 10_000]
```

如前所述，所有图像均来自*维基共享资源*。以下表格提供了归属信息。

![图像归属（作者）](img/fee0dee67e25509822853716afad083d.png)

图像归属（作者）

### 定义一个用于加载图像的函数

由于工作流程将涉及使用循环处理多个图像，因此我们首先定义一个用于加载图像的函数，然后定义另一个用于操作它们的函数。

以下函数接受一个 URL 作为参数，使用`urllib`打开地址，使用 PIL 的`Image`模块加载图像，然后返回`Image`对象。

```py
def load_image(url):
    """Open an image URL and return a PIL image object."""
    with urllib.request.urlopen(url) as url_response:
        img = Image.open(url_response)
    return img
```

### 定义一个用于操作图像的函数

接下来，我们定义了一个工作函数，该函数将重新采样每张动物图像，使其具有（大约）与剩余动物相同的像素数。之后，我们将创建一个新图像，左边是原始图像，右边是像素化图像。代码之后的详细描述如下。

```py
def create_pixelated_image(original_img, num_remaining):
    """Return original and pixelated images side-by-side."""
    # Determine scalar for pixelating original image:
    ini_size = original_img.size
    ini_num_pixels = ini_size[0] * ini_size[1]
    scalar = (num_remaining / ini_num_pixels) ** 0.5

    # Resize the original image:
    im_resample = original_img.resize((round(ini_size[0] * scalar), 
                                       round(ini_size[1] * scalar)),
                                      resample=0)

    # Resample back to the original image:
    im_rescale = im_resample.resize((ini_size[0], 
                                     ini_size[1]),
                                    resample=Image.NEAREST)

    # Bundle the original and pixelated images:
    im_merge = Image.new('RGB', (2 * ini_size[0], ini_size[1]))
    im_merge.paste(original_img, (0, 0))
    im_merge.paste(im_rescale, (ini_size[0], 0))

    return im_resample, im_merge
```

我们使用原始图像和剩余动物数量作为参数定义了该函数。接下来，我们使用 PIL 获取初始图像的大小（`ini_size`）。这是一个包含*宽度*和*高度*的元组。然后我们将这些值相乘以获取总像素数。我们将此值除以剩余动物的数量，并取其平方根以产生一个*缩放因子*（`scalar`）。

接下来，我们通过缩放原始图像的宽度和高度来重新采样原始图像。这个重新采样的图像会太小，难以轻易看到，因此我们使用“最近邻”采样将其重新缩放回原始图像的大小，这保留了它的像素化特性。

为了比较*原始*图像和*像素化*版本，我们将图像捆绑在一起。第一步是创建一个名为`im_merged`的新图像，其宽度是原始图像的两倍。然后我们将原始图像（`im`）粘贴到这个新图像的左侧，并将缩放后的像素化图像（`im_rescale`）粘贴到右侧。

> **注意：**虽然编写执行单一任务的*短小*函数被认为是最佳实践，但有时这可能会变得尴尬。例如，在先前的函数中，`ini_size`和`_original_img`变量在整个过程中被使用。重构为多个函数需要这些变量要么被*重复计算*，要么*重复传递*作为参数。（后者可能会触发来自 linters 的`redefining name from outer scope`警告）。由于此函数中的所有任务都属于创建最终图像的范畴，因此将它们捆绑在同一个函数中可以减少您需要编写的代码量，以及其复杂性。

### 使用循环构建最终图像

为了完成代码，我们将遍历我们的三个输入列表（`animals`、`pics`、`remaining`）中的数据，并使用内置的`zip()`函数将它们链接在一起。代码的详细解释将在代码之后。

```py
# Zip and loop through previous lists and load images:
for animal, pic, num in zip(animals, pics, remaining):
    im = load_image(pic)

    # Pixelate image and display with original image:
    im_resampled, im_merged = create_pixelated_image(im, num)

    # Add text and display using Matplotlib:
    fig, ax = plt.subplots(figsize=(12, 6))
    ax.imshow(np.asarray(im_merged))

    # Hide x and y-axis labels and ticks:
    ax.set_xticks([])
    ax.set_yticks([])
    ax.set_xticklabels([])
    ax.set_yticklabels([])

    # Assign the text to overlay on the image:
    textstr1 = f"{animal}"
    textstr2 = f"{num:,} is too few"

    # Set the text box properties as a dictionary:
    props = {"boxstyle": 'round', 
             "facecolor": 'wheat', 
             "alpha": 0.7}

    # Place a text box in the upper left of each paired image:
    ax.text(0.01, 0.98, textstr1, transform=ax.transAxes, 
            fontsize=12, verticalalignment='top', bbox=props)
    ax.text(0.51, 0.98, textstr2, transform=ax.transAxes, 
            fontsize=12, verticalalignment='top', bbox=props)

    # Print stats and display the merged image:
    # print(f"nResampled size: {im_resampled.size[0] * im_resampled.size[1]}")
    # print(f"{animal}: {num} remaining.")    
    plt.show()
```

在开始`for`循环后，我们调用了预定义的函数。我们首先从列表中加载一个图像，然后调用`create_pixelated_image()`函数，该函数生成最终图像。请注意，我们将重采样图像（`im_resampled`）作为*可选*的质量控制步骤返回，以便我们可以检查像素数与剩余动物数（在当前注释掉的最终打印调用中）之间的数量。

虽然使用 PIL 显示图像很容易，但用吸引人的文本（如动物的名称和剩余数量）注释它们并不容易。为了便于这样做，我们使用了 Matplotlib 来注释和显示最终图像。

在设置好图形（`fig`）和坐标轴（`ax`）对象后，我们使用 NumPy 的`asarray()`方法将 PIL 对象转换为 NumPy 数组，然后使用 Matplotlib 的`imshow()`方法显示它。后者在*2D 规则栅格*上显示数据，即作为图像。

接下来，我们关闭了坐标轴的刻度和标签，并为样本名称和剩余样本数量分配了文本变量。为了将它们放置在吸引人的框中，我们创建了一个属性字典（`props`），并将其传递给 Matplotlib 的`text()`方法，用于放置文本字符串。左侧的图像将包含动物的名称，而像素化的右侧图像将包含剩余样本的数量。

`text()`函数的两个重要参数是`transform=ax.transAxes`和`bbox=props`。第一个参数让 Matplotlib 知道您希望使用*相对*的 x 和 y 坐标（称为*坐标轴坐标*）。结果值范围从 0 到 1，其中 0.5 将是图像的一半。

使用坐标轴坐标是放置文本在每个图像上的*相同相对位置*的秘密。否则，文本字符串会随着 x 或 y 限制的变化而移动。有关更多信息，请参阅[变换教程](https://matplotlib.org/stable/users/explain/artists/transforms_tutorial.html#transforms-tutorial)。

`bbox`参数告诉 Matplotlib 如何绘制包含文本的*边界框*。我选择在这里使用框，以便文本在每张图像不断变化的环境中更加明显。

最后一段代码，目前已被注释，用于比较重采样（像素化）图像中的像素数量与剩余动物的数量。由于像素必须是*整数*，有时这些值会有点偏差，如下表所示。

![质量控制表格比较动物数量与像素数量（作者提供）](img/c25db287591955e480a1b23a1b7519e1.png)

质量控制表格比较动物数量与像素数量（作者提供）

如果您对匹配结果不满意，尝试裁剪图像（宽度 * 高度 = 像素数量）。

这是最终显示。所有图像绘制可能需要几秒钟。

![最终合并的显示（作者提供）](img/8622efc85ab828e230209cd70581bff3.png)

最终合并的显示（作者提供）

理论上，您可能希望将图像裁剪得尽可能靠近动物，这样您就不会在背景上“浪费”像素。然而，您需要权衡这一点与构图和“艺术性”的损失。

***

## 摘要

最终图像代表了一些非常有效的数据新闻。想到每个重采样的图像中的每个像素都代表着一头活着的动物，这令人感到震惊。更令人震惊的是，考虑到其中一些动物生活在动物园中，这使得野生繁殖种群变得更小。

幸运的是，通过像*世界自然基金会（World Wildlife Fund for Nature Inc.）*这样的组织的努力，一些濒危动物的种群——包括在*像素人口（Population by Pixel）*活动中展示的动物——近年来一直在增加。

> 如果您是数据新闻的粉丝，考虑订阅*《经济学人》（The Economist）*杂志。订阅者会收到电子邮件和其他链接，这些链接提供了关于他们的数据记者如何运作的幕后洞察，包括他们如何设计每周的杂志封面。在*[discountmags.com](https://www.discountmags.com/)*可以找到负担得起的订阅。

***

## **谢谢！**

感谢阅读，并关注我以获取未来的更多*快速成功数据科学（Quick Success Data Science）*项目。为了帮助我选择内容，请向下滚动并在您觉得这篇文章有用或引人入胜时鼓掌。
