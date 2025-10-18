# 如何有效地使用 Meta 的图像分割模型：SAM 2

> 原文：[`towardsdatascience.com/how-to-effectively-detect-objects-with-metas-image-segmentation-model-sam-2-630141595e68`](https://towardsdatascience.com/how-to-effectively-detect-objects-with-metas-image-segmentation-model-sam-2-630141595e68)

Segment Anything Model 2 是 Meta 的最新图像分割模型，能够检测和标记图像中的对象和代码。这篇文章将向您展示如何下载和使用该模型，并回顾该模型及其功能。使用图像分割模型是令人兴奋的，因为你可以立即看到模型的结果并了解其性能如何，因为分割是大脑擅长的一项任务。因此，你可以快速判断图像分割模型是否表现良好。

![这是一个将 SAM 2 应用于武士雕像的示例。该图像展示了 SAM 2 如何有效地检测图像中的不同对象。图片由作者提供。](img/32f056076a724dc8175c20b458e68fa5.png)

这是一个将 SAM 2 应用于武士雕像的示例。该图像展示了 SAM 2 如何有效地检测图像中的不同对象。图片由作者提供。

## 动机

我写这篇文章的动机是我关于跟上机器学习最新模型的一系列文章。SAM2 是 Meta 公司最近发布的一个模型，Meta 公司一直致力于生产先进的开源机器学习模型。我之前写过关于[亚马逊的 Chronos 预测模型](https://towardsdatascience.com/how-to-effectively-forecast-time-series-with-amazons-new-time-series-forecasting-model-9e04d4ccf67e)、[Llama3](https://medium.com/towards-data-science/unleash-llama3-how-you-can-use-the-latest-big-tech-open-source-llm-3bae9c3f5cd0)以及几个其他 AI 模型的文章。这篇文章将重点关注 SAM2，包括如何自己使用这个模型，可以将模型应用到哪些任务上，以及模型的性能如何。这个模型也是在 Apache 2.0 许可下发布的，这意味着你可以在商业环境中自由使用该模型，在我看来，这使得模型更加令人兴奋。

## 目录

· 动机 · 目录 · 实现和运行 SAM2 ∘ 使用通用目标检测运行 SAM 2 ∘ 使用 SAM 2 检测特定对象 · 测试 SAM 2 ∘ 图像 1 ∘ 图像 2 ∘ 图像 3 · 结论

## 实现和运行 SAM2

Meta [为设置 SAM2 本地环境提供了良好的文档](https://github.com/facebookresearch/segment-anything-2)，但我也会在这里包括运行 SAM 2 在您计算机上所需的几个步骤。

首先，你必须克隆包含代码的 Git 仓库：

```py
git clone https://github.com/facebookresearch/segment-anything-2.git
```

使用以下命令安装所需的包：

```py
cd segment-anything-2
pip install -e .
```

然后，你可以使用以下命令下载模型权重：

```py
cd checkpoints
./download_ckpts.sh
```

这将安装不同尺寸的四个 SAM 2 模型的权重。现在，有两种运行 SAM 2 的方式。

### 使用通用目标检测运行 SAM 2

这种运行 SAM 2 的方式意味着您只需输入一个图像，SAM 2 将检测并标记图像中的不同对象。您可以在 [Meta 为此方法提供的示例笔记本中查看。](https://github.com/facebookresearch/segment-anything-2/blob/main/notebooks/automatic_mask_generator_example.ipynb) 首先，将图像加载到一个 numpy 数组中。在这种情况下，_image*path* 变量是您计算机上本地图像的路径。

```py
image = PILImage.open(image_path)
image = np.array(image.convert("RGB"))
```

然后，您可以从 *segment-anything-2* 文件夹内部运行此代码。在我的情况下，我使用的是大型模型，但如果您使用的是不同的模型，请务必修改 _sam2*checkpoint* 和 _model*cfg* 变量。

```py
from sam2.build_sam import build_sam2
from sam2.automatic_mask_generator import SAM2AutomaticMaskGenerator

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
sam2_checkpoint = "./checkpoints/sam2_hiera_large.pt"
model_cfg = "sam2_hiera_l.yaml"
device = "cuda" if torch.cuda.is_available() else "cpu"
sam2 = build_sam2(model_cfg, sam2_checkpoint, device=device, apply_postprocessing=False)

mask_generator = SAM2AutomaticMaskGenerator(sam2)
masks = mask_generator.generate(image)
```

我建议在 GPU 上运行此操作，因为 CPU 上处理一张图片大约需要 14 分钟。运行上述代码后，您可以使用以下命令将模型输出打印到您的图像上：

```py
import matplotlib.pyplot as plt

def show_anns(anns, borders=True):
    if len(anns) == 0:
        return
    sorted_anns = sorted(anns, key=(lambda x: x['area']), reverse=True)
    ax = plt.gca()
    ax.set_autoscale_on(False)

    img = np.ones((sorted_anns[0]['segmentation'].shape[0], sorted_anns[0]['segmentation'].shape[1], 4))
    img[:, :, 3] = 0
    for ann in sorted_anns:
        m = ann['segmentation']
        color_mask = np.concatenate([np.random.random(3), [0.5]])
        img[m] = color_mask 
        if borders:
            import cv2
            contours, _ = cv2.findContours(m.astype(np.uint8), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE) 
            # Try to smooth contours
            contours = [cv2.approxPolyDP(contour, epsilon=0.01, closed=True) for contour in contours]
            cv2.drawContours(img, contours, -1, (0, 0, 1, 0.4), thickness=1) 

    ax.imshow(img)

plt.figure(figsize=(20, 20))
plt.imshow(image)
show_anns(masks)
plt.axis('off')
plt.show() 
```

### 运行 SAM 2 以检测特定对象

运行 SAM 2 的第二种方式是检测特定对象，Meta 的 [这个笔记本](https://github.com/facebookresearch/segment-anything-2/blob/main/notebooks/image_predictor_example.ipynb) 中有进一步说明。要运行这种方法，您需要输入一个图像和图像上的一个点，然后 SAM 2 将检测该点所标记的对象。首先，您必须加载模型并设置您之前加载的图像。

```py
from sam2.build_sam import build_sam2
from sam2.sam2_image_predictor import SAM2ImagePredictor
import matplotlib.pyplot as plt

sam2_checkpoint = "./checkpoints/sam2_hiera_large.pt"
model_cfg = "sam2_hiera_l.yaml"

sam2_model = build_sam2(model_cfg, sam2_checkpoint, device=device)
predictor = SAM2ImagePredictor(sam2_model)
predictor.set_image(image)
```

然后，您需要一些辅助函数来选择点和绘制 SAM 2 的结果：

```py
def show_mask(mask, ax, random_color=False, borders = True):
    if random_color:
        color = np.concatenate([np.random.random(3), np.array([0.6])], axis=0)
    else:
        color = np.array([30/255, 144/255, 255/255, 0.6])
    h, w = mask.shape[-2:]
    mask = mask.astype(np.uint8)
    mask_image =  mask.reshape(h, w, 1) * color.reshape(1, 1, -1)
    if borders:
        import cv2
        contours, _ = cv2.findContours(mask,cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE) 
        # Try to smooth contours
        contours = [cv2.approxPolyDP(contour, epsilon=0.01, closed=True) for contour in contours]
        mask_image = cv2.drawContours(mask_image, contours, -1, (1, 1, 1, 0.5), thickness=2) 
    ax.imshow(mask_image)

def show_points(coords, labels, ax, marker_size=375):
    pos_points = coords[labels==1]
    neg_points = coords[labels==0]
    ax.scatter(pos_points[:, 0], pos_points[:, 1], color='green', marker='*', s=marker_size, edgecolor='white', linewidth=1.25)
    ax.scatter(neg_points[:, 0], neg_points[:, 1], color='red', marker='*', s=marker_size, edgecolor='white', linewidth=1.25)   

def show_box(box, ax):
    x0, y0 = box[0], box[1]
    w, h = box[2] - box[0], box[3] - box[1]
    ax.add_patch(plt.Rectangle((x0, y0), w, h, edgecolor='green', facecolor=(0, 0, 0, 0), lw=2))    

def show_masks(image, masks, scores, point_coords=None, box_coords=None, input_labels=None, borders=True):
    for i, (mask, score) in enumerate(zip(masks, scores)):
        plt.figure(figsize=(10, 10))
        plt.imshow(image)
        show_mask(mask, plt.gca(), borders=borders)
        if point_coords is not None:
            assert input_labels is not None
            show_points(point_coords, input_labels, plt.gca())
        if box_coords is not None:
            # boxes
            show_box(box_coords, plt.gca())
        if len(scores) > 1:
            plt.title(f"Mask {i+1}, Score: {score:.3f}", fontsize=18)
        plt.axis('off')
        plt.show()
```

现在，您需要在图像上选择一个点。您可以通过更改 _input*point* 变量来改变点的位置，其中 x 坐标的增加意味着点更靠右，而 y 坐标的增加意味着点更靠下。我选择点位置的方式是通过试错（简单地打印带有点的图像，看到点最终的位置，并调整坐标）。

```py
input_point = np.array([[1500, 1175]])
input_label = np.array([1])

plt.figure(figsize=(10, 10))
plt.imshow(image)
show_points(input_point, input_label, plt.gca())
plt.axis('on')
plt.show() 
```

我输入了以下图像（来自我的东京之旅）和点：

![在图像上选择一个点以指示 SAM 2 应该检测哪个对象。图片由作者提供。](img/2be436a62a7bc552ce164ecd7443295f.png)

在一个点上选择图像以指示 SAM 2 应该检测哪个对象。图片由作者提供。

在这种情况下，SAM 2 很好地检测到了标志，如图像下方所示：

![SAM 2 检测并突出显示图像上标记的点所标记的对象。如图所示，SAM 2 表现良好。图片由作者提供。](img/92db18e373702d53e85cf70c48f04241.png)

SAM 2 检测并突出显示图像上标记的点所标记的对象。如图所示，SAM 2 表现良好。图片由作者提供。

## 测试 SAM 2

对 SAM 2 进行定量测试是困难的，因为这意味着我需要手动标注大量图片，这非常耗时。相反，正如我在关于新机器学习模型的文章中通常所做的那样，我将对该模型进行定性测试，并给出我对其性能的看法。我已经从我的亚洲之旅中挑选了几张图片来测试该模型。对于测试，我将使用可用的最大 SAM 2 模型([sam2_hiera_large.pt](https://dl.fbaipublicfiles.com/segment_anything_2/072824/sam2_hiera_large.pt))。

### 图片 1

首先，我测试了图片 1，展示了一位骑马的武士。我把指针放在马的脖子上，目的是让 SAM 2 检测到马，并可能检测到武士。正如你从中间的图片中可以看到的，SAM 2 准确地突出了马，但在处理武士时有些吃力。这显示了 SAM 2 在不确定是否应该突出两个相连物体时的一个难点。理想情况下，我认为 SAM 2 只会突出马，因为武士没有被标记。然而，SAM 2 也开始稍微突出一些武士，但未能完全突出整个武士，这显示了 SAM 可以改进的一个领域。然而，在最右边的图片中，SAM 2 几乎完美地突出了整个雕像，我认为这非常令人印象深刻，特别是它理解在读取雕像底部的楼梯时应该停止突出，并且它还准确地用马标记了武士，这是 SAM 2 在中间图像中遇到困难的地方。

![这是从我的日本之旅中拍摄的一张令人印象深刻的武士雕像的照片。我用指针标记了雕像上的马，在中间的图片中，你可以看到 SAM 2 突出了用指针标记的马，以及武士。在左边的图片中，SAM 2 试图突出整个雕像，包括脚部，它做得非常好，只有少数几个地方在突出时遗漏了。图片由作者提供。](img/c0d347d6996d0dbafbd6fa0c86378d04.png)

这是我从日本旅行中拍摄的一张令人印象深刻的武士雕像的照片。我用指针标记了雕像上的马，在中间的图片中，你可以看到 SAM 2 突出了用指针标记的马，以及武士。在左边的图片中，SAM 2 试图突出整个雕像，包括脚部，它做得非常好，只有少数几个地方在突出时遗漏了。图片由作者提供。

我还让 SAM 2 突出显示图像中的所有不同对象。总的来说，我认为 SAM 2 表现不错，尽管在某些方面肯定可以改进。然而，我认为 SAM 2 大多数错误都是可以理解的。例如，对于最右侧的建筑，SAM 2 用紫色标记了建筑物的顶部，而其余部分是绿色。一个完美的图像分割模型应该能够用相同的颜色标记整个建筑物，但如果你看原始图像（上图最左侧的图像），你可以看到建筑物的顶部是不同的颜色，这很可能解释了为什么 SAM 2 会这样进行分割。

![这是与上面相同的武士图像，SAM 2 被提示突出显示图像中的所有不同对象。总体而言，SAM 2 表现良好，有效地突出了图像的大部分区域，尽管在某些区域（如通往雕像的楼梯和右侧建筑用两种不同的颜色标记，紫色和绿色）表现不佳。图片由作者提供。](img/32f056076a724dc8175c20b458e68fa5.png)

这是与上面相同的武士图像，SAM 2 被提示突出显示图像中的所有不同对象。总体而言，SAM 2 表现良好，有效地突出了图像的大部分区域，尽管在某些区域（如通往雕像的楼梯和右侧建筑用两种不同的颜色标记，紫色和绿色）表现不佳。图片由作者提供。

### 图像 2

这是一个更具挑战性的分割图像，因为图像中几乎没有清晰的物体供 SAM 2 检测。在左侧图像中，我标记了一个区域（具体来说是稻田；在下面显示的完整图像中更容易看到），SAM 2 在中间和右侧图像中有效地突出了它。这张图像对 SAM 2 来说是一个有趣的挑战，因为物体的大小比上面的武士图像小得多。我认为这表明 SAM 2 在近距离图像和放大许多较小物体的图像上表现良好。

![将 SAM 2 应用到越南山谷的图像上。在左侧图像中，我用指针标记了一个稻田，SAM 2 在中间和右侧图像中有效地突出了它。图片由作者提供。](img/323395dee3aa3b63161de7fae8d38e8d.png)

将 SAM 2 应用到越南山谷的图像上。在左侧图像中，我用指针标记了一个稻田，SAM 2 在中间和右侧图像中有效地突出了它。图片由作者提供。

在下面的图像中，SAM 2 被提示检测图像中的所有对象。总体而言，这里的性能相当不错。SAM 2 可以很好地检测到一些对象，包括一些田野和云朵。然而，图像的大部分区域并未进行分割，这表明 SAM 2 在这个实例中更注重精确度而非召回率。这意味着 SAM 2 必须非常确信图像中的某个东西是对象，才会真正将其突出显示。这导致许多图像中的对象会被分割忽略，同时也有优点，即突出显示的对象更有可能是正确的。

![山谷的全景图像显示在上图。在这种情况下，SAM 2 被提示在图像中找到所有对象，并且图像的大部分区域未被突出显示。对于 SAM 2 决定突出显示的对象，它表现得相当不错。还应指出，这是一张难以进行分割的图像，因为它是从远处拍摄的，意味着许多对象将很小。此外，图像中的对象比例如武士图像中的对象要模糊，这使得图像分割变得更加困难。图片由作者提供。](img/20fc849eac137e3debc37815c28be497.png)

上图展示了山谷的全景图像。在这种情况下，SAM 2 被提示在图像中找到所有对象，并且图像的大部分区域未被突出显示。对于 SAM 2 决定突出显示的对象，它表现得相当不错。还应指出，这是一张难以进行分割的图像，因为它是从远处拍摄的，意味着许多对象将很小。此外，图像中的对象比例如武士图像中的对象要模糊，这使得图像分割变得更加困难。图片由作者提供。

### 图像 3

在我看来，与上面的图像相比，这是一张稍微容易进行图像分割的图像，因为图像中的对象更清晰。在最左边的图像中，我用指针标记了一个山丘，在中间的图像中，你可以看到 SAM 2 有效突出显示了山丘。在最右边的图像中，你也看到 SAM 2 在标记另一个山丘时表现良好。总体而言，我认为 SAM 2 在这张图像上的表现非常好。

![这张图像展示了越南的一些山丘。SAM 2 被提示在左边的图像中突出显示山丘，你可以在中间的图像中看到它有效地做到了这一点。SAM 2 在右边的图像中突出显示两个山丘时也表现良好。图片由作者提供。](img/768a6cfbbc981e90eda85092cf22533e.png)

这张图像展示了越南的一些山丘。SAM 2 被提示在左边的图像中突出显示山丘，你可以在中间的图像中看到它有效地做到了这一点。SAM 2 在右边的图像中突出显示两个山丘时也表现良好。图片由作者提供。

在下面的图片中，SAM 2 被提示突出显示图像中的所有对象，它做得很好，突出了图像中显示的许多山丘。它还有效地突出了图像右下角的道路（用紫色突出显示）。如前所述，SAM 2 仍然难以检测图像中的所有对象，尽管我认为考虑到一些山丘不是明显的对象，因此难以分割，这是可以接受的。

![这张图片展示了越南的一些山丘。在这个例子中，SAM 2 被提示突出显示图像中的所有对象，它做得很好。它有效地突出了山丘、一些田野和图像下部的道路。总体而言，SAM 2 在处理这张图片时表现非常出色。图片由作者提供。](img/3a2355eb870fe4e168471c6f444f3d81.png)

这张图片展示了越南的一些山丘。在这个例子中，SAM 2 被提示突出显示图像中的所有对象，它做得很好。它有效地突出了山丘、一些田野和图像下部的道路。总体而言，SAM 2 在处理这张图片时表现非常出色。图片由作者提供。

## 结论

本文向您展示了如何在本地上安装和运行 SAM 2 以进行图像分割。此外，我还对不同图像进行了定性测试，以观察其表现如何。我认为这些测试的主要收获是 SAM 2 在大多数任务上表现都非常出色。然而，它的表现并不像 [SAM 2 GitHub 页面](https://github.com/facebookresearch/segment-anything-2) 上的图像所暗示的那样好。然而，也有一些领域模型可以改进。其中一个是图像中经常有很多对象，SAM 2 无法检测到，而这些对象它本应该能够检测到的。此外，还有一些情况下 SAM 2 难以正确标记对象，例如当你看到武士图像时。然而，这只是一个小问题，并不是我在测试的所有图像中都普遍存在的问题。总体而言，SAM 2 是一个非常酷的模型，我推荐用于图像分割。
