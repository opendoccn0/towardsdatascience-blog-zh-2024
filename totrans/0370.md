# 使用 Yolo-NAS 进行简单对象检测

> 原文：[`towardsdatascience.com/easy-object-detection-with-yolo-nas-51f9931be979`](https://towardsdatascience.com/easy-object-detection-with-yolo-nas-51f9931be979)

YOLO（您只需看一次）彻底改变了计算机视觉领域。YOLO 的第一个版本由 Joseph Redmon 等人于 2016 年发布[`arxiv.org/abs/1506.02640`](https://arxiv.org/abs/1506.02640)，在速度和准确率方面都打破了基准。当涉及到对象检测时，YOLO 一直是数据科学家和机器学习工程师的首选，也是分割图像中实体的首选模型。

自从它推出以来，YOLO 经历了许多新的迭代，改进了之前版本的一些缺点，例如：

+   改进了底层深度学习模型的架构。

+   实现了改进性能的替代方案，例如数据增强技术。

+   将原始 YOLO 代码迁移到使用*pytorch*训练和部署框架。

+   改进了小对象的检测机制。

YOLO 的最后一个版本是 YOLO v9 ([`arxiv.org/abs/2402.13616`](https://arxiv.org/abs/2402.13616))。需要注意的一个重要事项是，每个计算机视觉和对象检测模型都是基于两个参数进行评估的：**准确率**（由与计算机视觉分割相关的指标定义）和**速度**（由推理中的延迟定义）。以下是如何评估 CV 算法的一个示例：

![不同 YOLO 模型与 EfficientDet 的比较 – 图片来源：https://blog.roboflow.com/yolov5-is-here/](img/3e789b5a0b631efaa469bccd636db469.png)

不同 YOLO 模型与 EfficientDet 的比较 – 图片来源：[`blog.roboflow.com/yolov5-is-here/`](https://blog.roboflow.com/yolov5-is-here/)

在这个例子中，我将向您展示如何在图像和视频上运行您自己的 YOLO 模型，以便您可以进行对象检测和分割。我正在执行的整个代码链接在这里，在这个[Google Colab 笔记本](https://colab.research.google.com/drive/1haLyNBz1i-bhh4GPizY-vsRABXs7srOQ?usp=sharing)中。

部分代码和博客文章受到了这个[出色的笔记本](https://colab.research.google.com/drive/1q0RmeVRzLwRXW-h9dPFSOchwJkThUy6d?usp=sharing)的启发，作者是[Harpreet Sahota](https://datascienceharp.medium.com/)。

让我们开始吧！

* * *

## 加载模型

我们将开始训练我们自己的计算机视觉模型…

当然不是，那将是浪费时间 😊

我们将首先加载一个大型 YOLO 模型的预训练版本。在这种情况下，我们将使用一个具有 NAS（[神经架构搜索](https://en.wikipedia.org/wiki/Neural_architecture_search)）的 YOLO 实现。神经架构搜索是神经网络优化技术的一种常见实现，旨在改善深度学习模型中参数的自动选择。

我们将使用的模型是在 COCO 数据集（[上下文中的常见物体](https://cocodataset.org/#home)）上训练的。这些权重已经包含了一个非常好的基线，用于在图像上检测物体。

首先，让我们将我们需要的一些库添加到我们的环境中，即：

+   `torchinfo`，一个用于可视化我们的神经网络架构的辅助工具；

+   `super_gradients`，我们将使用它来加载我们的模型；

```py
!pip install torchinfo
!pip install super_gradients
```

接下来，我们将加载我们需要的函数和库：

```py
from super_gradients.training import models
from torchinfo import summary
import torch
```

_ 注意：如果你在使用 google colab 并且在安装 `super_gradients` 后收到重启内核的提示，请执行它。这是在该环境中使用 `super_learners` 时已知的问题之一 _

然后，我们首先使用 `super_gradients` 将我们的 COCO 预训练模型加载到内存中：

```py
# Using Yolo NAS Large
yolo_nas_l = models.get("yolo_nas_l", pretrained_weights="coco")
```

太棒了！我们已经将预训练模型存储在 `yolo_nas_l` 中。使用 `models` 选择这些 YOLO 的预训练版本非常简单。

`torchinfo` 给我们提供了一个非常酷的模型架构视图：

```py
summary(model=yolo_nas_l,
        input_size=(16, 3, 640, 640),
        col_names=["input_size", "output_size", "num_params", "trainable"],
        col_width=20,
        row_settings=["var_names"]
)
```

出于好奇，如果你想检查 YOLO 架构（来自原始论文），请查看下面的图像：

![图像来源：https://www.researchgate.net/publication/329038564_Complexity_and_accuracy_analysis_of_common_artificial_neural_networks_on_pedestrian_detection](img/a44625484e4514839574601f98b7f358.png)

图像来源：[`www.researchgate.net/publication/329038564_Complexity_and_accuracy_analysis_of_common_artificial_neural_networks_on_pedestrian_detection`](https://www.researchgate.net/publication/329038564_Complexity_and_accuracy_analysis_of_common_artificial_neural_networks_on_pedestrian_detection)

下面是我们 YOLO NAS 模型的架构预览：

![YOLO-NAS 模型预览 - 图像由作者提供.](img/0e645d73c73005b17097af24e8056d20.png)

Yolo-NAS 模型预览 – 图像由作者提供。

在加载了 YOLO 权重后，是时候玩转图像分割了！

* * *

## 图像分割

让我们从一张以桌子为中心，周围环绕着各种物体的简单图像开始。在这张图像中，我们可以看到：

+   两把椅子

+   一张桌子

+   两个台灯

+   一台电脑

+   耳机

+   一株植物

![图像 1 - 图像由 dawidliberadzki 在 Unsplash 提供](img/8ca117216a0cae624be7c52eb740b542.png)

图像 1 – 图像由 [dawidliberadzki](https://unsplash.com/pt-br/@dawidliberadzki) 在 Unsplash 提供

在我们的代码中，我们只请求模型置信度超过 55% 的边界框。只有这些项目的标签将显示在分割图像中。

```py
url = "https://images.unsplash.com/photo-1476365518243-f738bf58443d?q=80&amp;w=2787&amp;auto=format&amp;fit=crop&amp;ixlib=rb-4.0.3&amp;ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D"
yolo_nas_l.predict(url, conf=0.55).show()
```

![带有 YOLO 标注的图像 - 图像由作者提供](img/7f2dbb72c67486bc360fddf86e581ddc.png)

带有 YOLO 标注的图像 – 图像由作者提供

太好了！我们的模型能够自信地检测到椅子、笔记本电脑、桌子和植物（尽管它错过了台灯、耳机和那个高科技的壶）。让我们看看如果我们降低置信度阈值会发生什么：

```py
url = "https://images.unsplash.com/photo-1476365518243-f738bf58443d?q=80&amp;w=2787&amp;auto=format&amp;fit=crop&amp;ixlib=rb-4.0.3&amp;ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D"
yolo_nas_l.predict(url, conf=0.40).show()
```

![带有 YOLO 标注的图像（40% 置信度）- 图像由作者提供](img/1df3c2675008c45c0612bc743dea07fa.png)

带有 YOLO 标注的图像（40% 置信度）– 图像由作者提供

啊，有趣！降低我们的阈值导致了我们第一次误分类的实例。在这种情况下，耳机被错误地识别为电脑鼠标。降低阈值不可避免地会导致物体检测和分割中的更多错误。

让我们尝试一个更拥挤场景的图像：

![图像由 madebyvadim @unsplash.com 提供](img/d92277b18ea55821ac82d3637f4422c3.png)

图像由 [madebyvadim](https://unsplash.com/pt-br/@madebyvadim) @unsplash.com 提供

我们的 YOLO 模型将分割哪些物体？由于此图像有更多元素，我将降低推理的置信度：

```py
url = "https://images.unsplash.com/photo-1496664444929-8c75efb9546f?q=80&amp;w=2940&amp;auto=format&amp;fit=crop&amp;ixlib=rb-4.0.3&amp;ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D"
yolo_nas_l.predict(url, conf=0.3).show()
```

![带有 YOLO 标注（30% 置信度）的图像 - 图像由作者提供](img/86ecad199d7872cf878d7e488af06ebe.png)

带有 YOLO 标注（30% 置信度）的图像 – 图像由作者提供

如我们所见，YOLO 在分割某些物体方面失败了 – 尤其是较小/较细的物体。尽管如此，性能相当不错，尤其是对于如此拥挤的图像。为了提高某些性能，[使用与您的用例相关的图像进行迁移学习](https://kikaben.com/yolov5-transfer-learning-dogs-cats/) 非常重要。

**现在，使用 `super_gradients`，我们正在抽象化大部分实际准备和预测我们图像边界界限的代码。** 如果你想深入了解这些模型的基础，请查看文章 *[从我的 Pytorch 介绍系列训练计算机视觉算法](https://medium.com/towards-data-science/pytorch-introduction-training-a-computer-vision-algorithm-c17ed96e64d5?sk=74bd56317df5a7910d5f0efa5578b7dc)。*

在下一节中，我们将学习如何使用 YOLO-NAS，但在此处是用于视频分割。

* * *

对于本节，我将使用 YouTube 上的一个交通短视频：

![交通视频 - https://www.youtube.com/watch?v=CftLBPI1Ga4](img/bcc6ed955c59ca069ee804e5c66bcaa6.png)

交通视频 – [`www.youtube.com/watch?v=CftLBPI1Ga4`](https://www.youtube.com/watch?v=CftLBPI1Ga4)

我们首先将这段视频下载到我们的 Google Colab 环境中。我们也可以通过使用 `IPython` 的便捷 `YoutubeVideo` 函数来显示视频：

```py
from IPython.display import YouTubeVideo

video = YouTubeVideo('CftLBPI1Ga4')
display(video)
```

为了下载我们的视频，我将使用 *[youtube-dl](https://github.com/ytdl-org/youtube-dl)*：

```py
video_url = f'https://www.youtube.com/watch?v=CftLBPI1Ga4'

!pip install -U "git+https://github.com/ytdl-org/youtube-dl.git"
!python -m youtube_dl -f 'bestvideo[ext=mp4]+bestaudio[ext=m4a]/mp4' "$video_url"
```

我们几乎一切准备就绪。我们只需设置分割视频的输出路径，然后就可以通过 YOLO 模型传递我们的视频了！

```py
input_video_path = f"/content/Cars, Busy Streets, City Traffic - No Copyright Royalty Free Stock Videos-CftLBPI1Ga4.mp4"
output = "traffic.mp4"
```

一切准备就绪！让我们运行我们的分割模型：

```py
device = 'cuda' if torch.cuda.is_available() else "cpu"
yolo_nas_l.to(device).predict(input_video_path).save(output)
```

*注意：此代码的运行可能需要一些时间，具体取决于您本地系统的配置和 Google Colab 上 GPU 的可用性*

.. 就这样！你可以在我的 YouTube 频道 "The Data Journey" 上查看分割视频 [`youtu.be/-7j4eJorJSY`](https://youtu.be/-7j4eJorJSY)。这里有一个酷的预览：

![分段交通视频 - 图像由作者提供](img/bb6f31f27680b8cf3f2d6b4d16c8a035.png)

分段交通视频 – 图像由作者提供

* * *

YOLO 模型非常强大！你只需几行代码就可以非常快地使用它们来分割图像或视频。使用我在这里展示的代码，玩转你自己的媒体和实验这个优秀的计算机视觉模型非常简单。

正如你可能注意到的，尤其是在复杂图像或视频中，YOLO 基础模型仍然存在一些需要纠正的缺陷。正如我提到的，这可以通过模型微调得到很好的改善。查看这篇 [帖子](https://medium.com/@yongsun.yoon/fine-tuning-yolov8-using-custom-dataset-generated-by-open-world-object-detector-5724e267645d) 获取更多信息。

如果你对深度学习的基石是如何工作的感到好奇，请随意查看我的 *pytorch* 介绍系列，这应该会给你一个关于深度学习基础的很好概述：

+   [张量基础](https://towardsdatascience.com/pytorch-introduction-tensors-and-tensor-calculations-412ff818bd5b?sk=2cf4d44549664fc647baa3455e9d78e8);

+   [使用 Pytorch 创建一个简单的线性模型。](https://towardsdatascience.com/pytorch-introduction-building-your-first-linear-model-d868a8681a41)

+   [学习如何使用非线性激活函数以及如何解决非线性问题。](https://towardsdatascience.com/pytorch-introduction-enter-nonlinear-functions-4dd893845592)

+   [使用自定义数据。](http://We’ve seen how to use custom data in the context of the library.)

+   [训练计算机视觉算法。](https://medium.com/towards-data-science/pytorch-introduction-training-a-computer-vision-algorithm-c17ed96e64d5?sk=74bd56317df5a7910d5f0efa5578b7dc)

感谢您阅读这篇帖子！再次感谢 Harpreet 提供了出色的 [notebook](https://colab.research.google.com/drive/1q0RmeVRzLwRXW-h9dPFSOchwJkThUy6d?usp=sharing)。

如果你想阅读/查看更多与 AI 和 DS 相关的内容，请订阅我的 YouTube 频道 "*The Data Journey*"：

![`www.youtube.com/@TheDataJourney42`](img/ae662b12877b269f0b217c31048f7a75.png)

[`www.youtube.com/@TheDataJourney42`](https://www.youtube.com/@TheDataJourney42)
