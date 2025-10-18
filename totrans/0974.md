# SAM：Segment Anything Model

> 原文：[`towardsdatascience.com/sam-segment-anything-model-4b25a47245f2`](https://towardsdatascience.com/sam-segment-anything-model-4b25a47245f2)

## 简介

变压器已被广泛应用于自然语言处理用例，但它们也可以应用于人工智能的多个其他领域，例如时间序列预测或计算机视觉。

将 Transformer 模型应用于计算机视觉的绝佳例子包括用于图像生成的 Stable Diffusion、用于目标检测的 Detection Transformer，或者更近期的 SAM 用于图像分割。这些模型带来的巨大好处是，我们可以使用文本提示轻松地操纵图像，只需一个好的提示即可。

这种类型模型的用例是无限的，尤其是如果你在一家电子商务公司工作。一个简单、耗时且昂贵的用例是从拍照到在网站上发布销售的过程。公司需要拍照，移除使用的道具，最后在发布到网站之前，用颜料填补道具留下的空洞。如果整个流程可以通过 AI 自动化，而我们的人力资源只需处理复杂的用例并审查 AI 完成的工作，那会怎么样呢？

在本文中，我详细解释了 SAM，一个图像分割模型，以及它在假设用例中的实现，其中我们想要进行 A/B 测试，以了解哪种类型的背景会增加转化率。

![图 1：Segment Anything 模型（由作者使用 DALL-E 生成的图像）](img/d9332bff020ee214f5e682fc28bc71f5.png)

图 1：Segment Anything 模型（由作者使用 DALL-E 生成的图像）

和往常一样，代码可在[Github](https://github.com/rjguedes8/SAM)上找到。

#

Segment Anything Model (SAM) [1] 是 Meta 开发的一种分割模型，旨在通过提示创建图像中对象的掩码，提示可以是文本、掩码、边界框或图像中的某个点。

其灵感来源于自然语言处理领域的最新发展，尤其是大型语言模型，在给定的模糊提示下，用户期望得到一个连贯的响应。沿着同样的思路，作者们希望创建一个模型，即使提示模糊且可能指向图像中的多个对象，也能返回有效的分割掩码。这种推理导致了预训练算法和下游任务零样本迁移的一般方法的开发。

SAM 作为一种可提示的分割任务求解器，可以通过提示工程解决比训练时更多的不同分割任务，使其适用于广泛的用例，而无需在您自己的数据上进行少量或无微调。

![图 2：SAM 架构（来源）](img/4beab943fa22c1be436e2ff9d0baf058.png)

图 2：SAM 架构([来源](https://arxiv.org/pdf/2304.02643.pdf))

### 它是如何工作的？

如图 2 所示，SAM 有三个主要组件：

**1. 图像编码器**，它是从掩码自编码器模型（MAE）[2]中改编而来。MAE 在分成常规非重叠补丁的图像上预训练，其中 75%的补丁被掩码。

在此图像变换之后，编码器接收未掩码的补丁并将其编码为嵌入向量。然后，该向量与掩码标记（标识需要预测的缺失补丁）和位置嵌入连接，然后通过解码器重建原始图像。

![图 3：MAE 模型的训练过程（作者制作）](img/dfc85b2c5f0368fb90a7930d50de44f6.png)

图 3：MAE 模型的训练过程（作者制作）

整个过程中最重要的部分是决定哪些补丁应该被掩码。这依赖于不放回的随机抽样，与高掩码比率（75%）一起保证了复杂的图像重建任务，该任务不能简单地通过从可见的邻近补丁外推来解决。因此，编码器必须学习如何创建高质量向量表示的图像，以便解码器可以正确地重建原始图像。

作者将图像编码器改编以生成一个嵌入，该嵌入是原始图像的 16 倍下采样，具有 64×64 的维度和 256 个通道。

**2. 灵活提示编码器**有四个不同的组件，这些组件根据提供的提示触发。

+   **掩码**由一个卷积神经网络表示，该网络通过 2×2 的核和步长-2 的卷积操作将图像下采样两次，输出通道分别为 4 和 16。之后，一个 1×1 的卷积将通道维度映射到 256，然后逐元素添加到**图像编码器**的输出。如果没有提供掩码，则用学习到的表示“无掩码”的嵌入替换掩码嵌入。

![图 4：在 SAM 架构中处理掩码提示（作者制作）](img/9b81e5465c4e261a791b030f7b89b495.png)

图 4：在 SAM 架构中处理掩码提示（作者制作）

+   **点**被表示为一个位置嵌入和一个表示点是否在背景或前景的两个学习嵌入之一。位置嵌入是通过应用作者在[3]中开发的工作来实现的。一个点的坐标在输入多层感知器（MLP）之前被映射到傅里叶特征中，这显著提高了生成的输出。如图 5 所示，对于图像回归任务，当使用傅里叶特征时，模型能够生成一个非模糊的图像。对于 SAM，作者应用相同的逻辑并创建一个 256 维向量来表示点位置。

![图 5：位置嵌入创建（作者制作）](img/ee47754d59aeb4b8e5709b8ded78ad98.png)

图 5：位置嵌入创建（由作者制作）

+   **框**遵循与**点**相同的原理，其中有一个位置嵌入用于左上角，另一个用于右下角，但它不是用两个学习嵌入来识别前景或背景，而是有两个学习嵌入来识别左上角和右下角。

+   **文本**由 CLIP [4] 中的文本编码器编码。CLIP 是由 OpenAI 开发的一个模型，它被训练来预测哪个图像与哪个图像配对，而不是传统的预测一组固定对象类的方法。这种方法使文本编码器创建的嵌入与图像编码器对齐，从而允许基于两个向量嵌入之间的余弦相似度执行零样本分类。SAM 中的文本编码器的输出是一个 256 维向量。

![图 6：文本和图像编码器一起训练以创建相似的嵌入（由作者制作）](img/aa8034ada899c78379343d5366824475.png)

图 6：文本和图像编码器一起训练以创建相似的嵌入（由作者制作）

**3.** 最后，**快速掩码解码器**有 2 个解码器层，它们将图像嵌入和一组提示嵌入映射到一个输出掩码。

+   解码器层接收提示标记作为输入，这些输入通过一个自注意力层进行转换。

+   其输出与图像嵌入在交叉注意力层中结合，以使用图像信息更新提示嵌入。

+   最后，新的提示嵌入通过一个 MLP 层，该层输入一个新的交叉注意力，负责使用提示信息更新图像嵌入。

第二个解码器层的输出，即由输入提示条件化的图像嵌入，通过两个转置卷积层进行上采样以放大图像。

同时，MLP 输出与相同的图像嵌入在一个新的交叉注意力层中结合，以输入一个 3 层 MLP，生成一个向量，通过空间点积与上采样图像嵌入结合，以生成最终的掩码。

注意，在每一层注意力中，都会将位置编码添加到图像嵌入中。

![图 7：解码器架构（由作者制作）](img/8a77db62c948b17a88adbee899efffb9.png)

图 7：解码器架构（由作者制作）

## 使用 SAM 定制您的产品着陆页

在本节中，我们将在一个假设用例中实现 SAM，我们的目标是创建产品着陆页的几个版本，以执行 A/B 测试并检查哪个背景导致更高的转化率。

为了实现这一点，我们将使用 Hugging Face 🤗 (HF) 中可用的模型 `facebook/same-vit-huge`。

我们首先导入库，定义 HF 令牌和一些辅助函数以可视化结果：

+   `show_mask` 用于显示图像中的特定掩码。

+   `show_masks_on_image`使用`show_mask`在图像上绘制 SAM 创建的所有掩码。

+   `add_background`用于将原始图像与您选择的背景结合。

```py
from PIL import Image
import matplotlib.pyplot as plt
import numpy as np
import ipyplot
import gc
from transformers import pipeline
access_token = "YOUR HUGGING FACE TOKEN"

def show_mask(mask, ax, random_color=False):
    if random_color:
        color = np.concatenate([np.random.random(3), np.array([0.6])], axis=0)
    else:
        color = np.array([30 / 255, 144 / 255, 255 / 255, 0.6])
    h, w = mask.shape[-2:]
    mask_image = mask.reshape(h, w, 1) * color.reshape(1, 1, -1)
    ax.imshow(mask_image)
    del mask
    gc.collect()

def show_masks_on_image(raw_image, masks):
    plt.imshow(np.array(raw_image))
    ax = plt.gca()
    ax.set_autoscale_on(False)
    for mask in masks:
        show_mask(mask, ax=ax, random_color=True)
    plt.axis("off")
    plt.show()
    del mask
    gc.collect()

def add_background(bg_path, original_image, sam_mask) -> None:

    # load background
    background = np.array(Image.open(bg_path).resize((512,512)))

    # reverse mask and add the third dimension for easier numpy manipulation
    reverse_mask = np.where(sam_mask==0, 1, 0)
    reverse_mask = reverse_mask.reshape((reverse_mask.shape[0], reverse_mask.shape[1], 1))

    # create a hole in the background equal to the object
    background = background*reverse_mask

    # convert original image to numpy and add third dimension to mask
    np_image = np.array(original_image)
    mask = sam_mask.reshape((sam_mask.shape[0],sam_mask.shape[1], 1))

    # add speaker to background
    img = background+(mask*np_image)

    # plot all images
    ipyplot.plot_images([original_image, Image.fromarray(background.astype('uint8')), Image.fromarray(img.astype('uint8'))], labels=["original", "background", "final"], img_width=512)
```

之后，我们可以加载我们想要分割的图像。在我们的例子中，我们想要分割马歇尔扬声器以便能够自定义背景。

```py
raw_image = Image.open("IMG_0126.jpg").resize((512,512)) # model was trained with squared images
ipyplot.plot_images([raw_image], labels=["original"], img_width=512)
```

![图 8：待分割的马歇尔扬声器（作者拍摄）](img/20663b1b20747b22ba705ff8c23e7adb.png)

图 8：待分割的马歇尔扬声器（作者拍摄）

我们将 SAM 应用于我们的图像，这将分割每个对象，而不仅仅是马歇尔扬声器，因为我们没有提供任何提示。

尽管论文声称它可以接收文本提示作为输入，但现有的实现并不允许这样做。因此，我们需要搜索与说话者相关的掩码，在这种情况下，它是第三个掩码。

```py
# load model
generator = pipeline("mask-generation", model="facebook/sam-vit-huge", device=0, token=access_token)

# generate masks
outputs = generator(raw_image, points_per_batch=64)

# plot masks on original image
masks = outputs["masks"]
show_masks_on_image(raw_image, masks)

# in our case we want the mask that covers the marshall speaker
mask = masks[2]
show_masks_on_image(raw_image, [mask])
```

![图 9：左侧是我们拥有的所有掩码，右侧是我们感兴趣的掩码（作者制作）](img/28ae817a26665706df8a0b1534b69efd.png)

图 9：左侧是我们拥有的所有掩码，右侧是我们感兴趣的掩码（作者制作）

创建并识别了掩码后，只需在产品着陆页上创建几个具有不同背景的图像进行测试，看看哪一个会导致更高的转化率。

掩码使我们能够知道说话者在图像中的位置，因此我们可以使用 numpy 操作来操纵原始图像和背景图像，将它们结合起来。我们将原始图像的非说话者像素赋值为 0，并在背景图像中说话者应放置的像素上也做同样的处理。最后，我们将两个 numpy 矩阵相加以创建最终图像。

```py
for i in range(1,5):
  add_background(f"back{i}.jpg", raw_image, mask)
```

![图 10：使用 SAM 掩码个性化着陆产品页面的背景（作者制作）](img/eb8540f659e2d846ae66164d3a2a68b9.png)

图 10：使用 SAM 掩码个性化着陆产品页面的背景（作者制作）

### 好消息！

HF 中的实现不允许文本提示，但在 GitHub 上有一个名为`luca-medeiros/lang-segment-anything`的项目启用了文本提示。你只需要运行以下命令：`pip install -U git+https://github.com/luca-medeiros/lang-segment-anything.git`并执行以下代码行：

```py
from lang_sam import LangSAM

def display_image_with_masks(image, masks):
    num_masks = len(masks)

    fig, axes = plt.subplots(1, num_masks + 1, figsize=(15, 5))
    axes[0].imshow(image)
    axes[0].set_title("Original Image")
    axes[0].axis('off')

    for i, mask_np in enumerate(masks):
        axes[i+1].imshow(mask_np, cmap='gray')
        axes[i+1].set_title(f"Mask {i+1}")
        axes[i+1].axis('off')

    plt.tight_layout()
    plt.show()

model = LangSAM()
image_pil = Image.open("IMG_0126.jpg").resize((512,512)).convert("RGB")
text_prompt = "speaker"
masks, boxes, phrases, logits = model.predict(image_pil, text_prompt)

# Convert masks to numpy arrays
masks_np = [mask.squeeze().cpu().numpy() for mask in masks]

# Display the original image and masks side by side
display_image_with_masks(image_pil, masks_np)
```

![图 11：使用 SAM 和文本提示生成的掩码（作者制作）](img/51cecbaf3323d577caccb1e30c64b324.png)

图 11：使用 SAM 和文本提示生成的掩码（作者制作）

如您所见，该模型通过仅向输入添加文本提示*‘speaker’*，就成功地为说话者创建了一个掩码。使用这种实现，我们可以自动化掩码创建过程，我们不再需要搜索我们感兴趣的物体的掩码。

## 结论

在电子商务这个快节奏的世界里，顾客的需求比以往任何时候都要高，能够提供个性化的体验是领先于竞争对手并脱颖而出的一种好方法。

如本文所示，SAM 在图像中精确识别和描绘对象的能力可以改变产品目录的整理方式，通过自动化编辑过程减少上市时间。除此之外，我们还可以轻松地创建图像的多个选项，无论是像我们处理背景个性化那样，还是采用更复杂的方法，将 SAM 与 Stable Diffusion 修复模型结合以生成更野性的背景，或者添加一些可以增强画面的其他对象。

可能性无限，解决你所面临的问题时，只需发挥创意即可！

**保持联系**：[LinkedIn](https://www.linkedin.com/in/rafaelguedes97/)，[Medium](https://medium.com/@rjguedes97)

## 参考文献

[1] Alexander Kirillov, Eric Mintun, Nikhila Ravi, Hanzi Mao, Chloe Rolland, Laura Gustafson, Tete Xiao, Spencer Whitehead, Alexander C. Berg, Wan-Yen Lo, Piotr Dollár, Ross Girshick. Segment Anything. arXiv:2304.02643, 2023.

[2] Kaiming He, Xinlei Chen, Saining Xie, Yanghao Li, Piotr Dollár, Ross Girshick. Masked Autoencoders Are Scalable Vision Learners. arXiv:2111.06377, 2021.

[3] Matthew Tancik, Pratul P. Srinivasan, Ben Mildenhall, Sara Fridovich-Keil, Nithin Raghavan, Utkarsh Singhal, Ravi Ramamoorthi, Jonathan T. Barron, Ren Ng. Fourier Features Let Networks Learn High Frequency Functions in Low Dimensional Domains. arXiv:2006.10739, 2020.

[4] Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya Ramesh, Gabriel Goh, Sandhini Agarwal, Girish Sastry, Amanda Askell, Pamela Mishkin, Jack Clark, Gretchen Krueger, Ilya Sutskever. 从自然语言监督中学习可迁移的视觉模型。arXiv:2103.00020, 2021.
