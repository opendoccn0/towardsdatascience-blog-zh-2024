# 使用少量示例以无需训练的方式提高 CLIP 性能

> 原文：[`towardsdatascience.com/improving-clip-performance-in-training-free-manner-with-few-shot-examples-a59f6b29cdc8`](https://towardsdatascience.com/improving-clip-performance-in-training-free-manner-with-few-shot-examples-a59f6b29cdc8)

这是关于如何提高 CLIP 在分类任务上性能的第三篇文章。你可以在[[这里](https://medium.com/towards-data-science/improving-performance-and-explainability-of-zero-shot-clip-33e579d3f4bb)](https://medium.com/towards-data-science/simple-way-of-improving-zero-shot-clip-performance-4eae474cb447)找到第一篇，第二篇在这里。在前两篇文章中，我们的重点是零样本分类，我们发现利用大型语言模型（LLM）定制提示可以提高 CLIP 的零样本分类性能。在这篇文章中，我们将探讨当每个类别提供少量视觉示例时，如何进一步提高 CLIP 的分类性能。在继续之前，我建议你回顾一下我系列文章中的第一篇，以刷新你对 CLIP 的理解。

## 简介

CLIP 的零样本分类能力受其在预训练期间获得的知识限制。因此，如果我们旨在对 CLIP 的预训练数据中罕见或缺失的数据进行分类，分类性能可能不会令人满意。虽然构建一个庞大的数据集可能具有挑战性，但通常可以获得每个类别的几个示例。提高 CLIP 性能的一种方法是在其上方添加小型适配器，并用少量图像训练它们，同时保持 CLIP 原始权重冻结。然而，有时即使训练小型适配器也可能不可行。作为替代方案，我们可以在无需训练的情况下利用 CLIP，同时仍然从少量示例中的新知识中受益。在这篇文章中，我们将探讨如何使用称为 Tip-Adapter [1]的方法来实现这一点。

## 缓存模型

无需训练的分类背后的主要思想是利用缓存模型。这种方法包括使用 CLIP 的视觉编码器对可用的少量训练图像进行编码，并存储这些编码。在测试期间，这个包含相关标签的缓存模型可以用来计算测试图像与图像空间中缓存图像之间的相似性。由于每个类别都有多个图像可用，我们可以跨不同标签聚合相似性，并将它们用作指示器，以确定测试图像在嵌入空间中最接近哪个标签。这在下图中得到了说明。注意这个过程如何类似于 k-最近邻模型。

![缓存模型在测试时的状态（图由作者提供）](img/f6eae87d101818a1ade468614ce8a2d8.png)

测试时的缓存模型（图由作者提供）

在公式中，我们有：

![](img/1d9ea0854bce9beb2491fbf3481a4462.png)

在这里，*A*（亲和矩阵）基本上就是我们图中展示的内容，然而它稍微进行了重新表述，增加了一个调节超参数 *beta*，它控制着相似度的锐度，以及一个指数函数来确保亲和度不是负数。然而，最终它就像计算图像之间的余弦相似度一样。例如，如果图像的相似度为 0.1 和 0.8，根据上述公式，它们变为：对于 beta=2：np.exp(-beta *(1–0.1)) = 0.16，np.exp(-beta* (1–0.8)) = 0.67。对于 beta=5：np.exp(-2 *(1–0.1)) = 0.01，np.exp(-2* (1–0.8)) = 0.36。对于 beta=1：np.exp(-2 *(1–0.1)) = 0.40，np.exp(-2* (1–0.8)) = 0.81。

因此，如果我们增加 beta，相似度会进一步分离，而对于较小的 beta，它们会靠得更近。

矩阵 *A* 的形状为 (1 x NK)，其中 N 是类别的数量，K 是每个类别的示例（shots）数量。如果我们按类别对相似度（亲和矩阵）进行求和，这可以通过将亲和矩阵乘以一个 one-hot 编码的矩阵 L_train (NK x N) 来简单地完成，其中类别索引处的值为 1，其他为 0，我们得到一个 (1 x N) 的矩阵，其中每个条目是测试图像与属于某个类别的图像的总相似度。

![图片](img/90f1cceeb1902756c8a712362bc89fea.png)

然而，仅凭缓存模型本身并不那么有用，因为我们仍然旨在利用 CLIP 的零样本多模态能力。为了实现这一点，我们将缓存模型在图像空间中的 logits 与 CLIP 在图像-文本空间中的零样本预测的 logits 进行合并。正如我们在之前的文章中讨论的那样，零样本预测涉及将所有文本提示嵌入到一个形状为 (N x C) 的矩阵 *W* 中，其中 C 代表 CLIP 隐藏维度的数量。将这个矩阵乘以形状为 (1 x C) 的测试图像，可以得到图像与每个文本提示之间的相似度，从而得到一个与之前提到的按类别相似度相同形状的相似度矩阵 (1 x N)。因此，我们以残差方式组合这两个矩阵，如下所示：

![图片](img/71e901b5281bc55dfd9902bacfdfd50d.png)

*alpha* 是一个参数，它控制着对缓存模型的重视程度。

## 实现

### 数据集下载步骤

首先，我们需要下载数据并有一个创建少样本示例的程序。我们不会从头开始做这件事，而是将重用其他工作中可用的代码。

+   让我们首先从[这里](https://github.com/gaopengcuhk/Tip-Adapter/blob/main/DATASET.md#oxfordpets)下载牛津宠物数据集以及训练测试分割。（许可证：数据集可用于商业/研究目的下载）

+   安装 `Dassl` 包以方便地从牛津宠物数据集中选择少样本示例。安装说明[在这里](https://github.com/KaiyangZhou/Dassl.pytorch)。

+   在你的工作目录中创建一个名为 "datasets" 的文件夹，并将 `oxford_pets.py` 文件放入其中，从[这里](https://medium.com/r?url=https%3A%2F%2Fgithub.com%2Fgeekyutao%2FTaskRes%2Fblob%2Fmain%2Fdatasets%2Foxford_pets.py)复制代码。

到现在为止，你应该已经有了以下目录结构：

|— 数据/ |— -oxford_pets/ |— Dassl.pytorch/ |— Working_dir/ |— – datasets/ | – – – oxford_pets.py |— – main.py (以下代码)

### 方法

首先，我们导入一些包，包括 CLIP 模型，并定义一个名为 `config` 的配置文件，其中包含数据集的名称、路径、每类的射击数和批处理大小。

```py
from dassl.data.datasets.build import build_dataset
from dassl.config import get_cfg_default
from dassl.data.data_manager import build_data_loader
from dassl.data.transforms.transforms import build_transform

from tqdm import tqdm
import torch.nn.functional as F
from transformers import CLIPProcessor, CLIPModel
import numpy as np

import datasets.oxford_pets

# import CLIP model
model = CLIPModel.from_pretrained("openai/clip-vit-base-patch32")
processor = CLIPProcessor.from_pretrained("openai/clip-vit-base-patch32")
model.eval().cuda()

# define the config 
cfg = get_cfg_default()

# root to the images
cfg.DATASET.ROOT = "/data/"
cfg.DATALOADER.NUM_WORKERS = 0
cfg.DATASET.NUM_SHOTS = 8

cfg.DATALOADER.TRAIN_X.BATCH_SIZE = 16
cfg.DATALOADER.TEST.BATCH_SIZE = 128

cfg.DATASET.NAME = 'OxfordPets' 
cfg.DATASET.SUBSAMPLE_CLASSES = "all" 
cfg.SEED = 1

dataset = build_dataset(cfg)

# Transformation for the data to resize and center
tfm_train = build_transform(cfg, is_train=True)
tfm_test = build_transform(cfg, is_train=False)

train_loader_x = build_data_loader(
            cfg,
            data_source=dataset.train_x,
            batch_size=cfg.DATALOADER.TRAIN_X.BATCH_SIZE,
            tfm=tfm_train,
        )

test_loader = build_data_loader(
                cfg,
                sampler_type=cfg.DATALOADER.TEST.SAMPLER,
                data_source=dataset.test,
                batch_size=cfg.DATALOADER.TEST.BATCH_SIZE,
                tfm=tfm_test,
                is_train=False,
            )
```

现在，让我们创建一个缓存模型，并使用提示语 *"一张 {class} 的照片，一种宠物的类型。"* 从数据集中提取每种宠物的 CLIP 文本特征。

```py
def build_cache_model(cfg, clip_model, train_loader_cache):
    """ create the cached model with encoded images and one-hot labels """
    cache_keys = []
    cache_values = []

    with torch.no_grad():
        train_features = []

        for i, batch in enumerate(tqdm(train_loader_cache)):
            images = batch['img'].cuda()
            target = batch['label'].cuda()

            image_features = clip_model.visual_projection(clip_model.vision_model(images).pooler_output)
            train_features.append(image_features)
            cache_values.append(target)
        cache_keys.append(torch.cat(train_features, dim=0).unsqueeze(0))

    cache_keys = torch.cat(cache_keys, dim=0).mean(dim=0)
    cache_keys /= cache_keys.norm(dim=-1, keepdim=True)
    cache_keys = cache_keys.permute(1, 0)
    cache_values = F.one_hot(torch.cat(cache_values, dim=0)).half()

    return cache_keys, cache_values

def clip_classifier(classnames, template, clip_model):
    """ encode textual prompts """
    with torch.no_grad():
        clip_weights = []

        for classname in tqdm(classnames):
            # Tokenize the prompts
            classname = classname.replace('_', ' ')
            texts = [t.format(classname) for t in template]
            texts = processor(text=texts, return_tensors="pt", padding=True)
            class_embeddings = clip_model.text_model(texts['input_ids'].cuda()).pooler_output
            class_embeddings = clip_model.text_projection(class_embeddings)
            class_embeddings /= class_embeddings.norm(dim=-1, keepdim=True)
            clip_weights.append(class_embeddings)

        clip_weights = torch.stack(clip_weights, dim=1).cuda()[0].t()
    return clip_weights

# Textual features
print("nGetting textual features as CLIP's classifier.")
template = ["a photo of a {}, a type of pet."]
clip_weights = clip_classifier(dataset.classnames, template, model)

# cached model of the training data
print("nConstructing cache model by few-shot visual features and labels.")
cache_keys, cache_values = build_cache_model(cfg, model, train_loader_x)

# extract features for the test data
cache_keys_test, cache_values_test = build_cache_model(cfg, model, test_loader)
```

最后，让我们计算我们的结果：

```py
def cls_acc(output, target, topk=1):
    # Get the topk predictions
    pred = np.argmax(output, axis=1)    
    # Check if predictions match the target
    correct = pred == target.reshape(1, -1)
    # Calculate accuracy
    acc = correct[:topk].reshape(-1).sum(0)
    acc = 100 * acc / target.shape[0]

    return acc

def pred_cached(cliplogits, feats, c_keys, c_values, labels, alpha, beta):

    affinity = feats @ c_keys
    logits_cache = ((-1) * (beta - beta * affinity)).exp() @ c_values

    tipa_logits = cliplogits + logits_cache * alpha
    acc = cls_acc(tipa_logits.detach().cpu().numpy(), labels.detach().cpu().numpy())
    return acc

clip_logits_test = 100\. * cache_keys_test.t() @ clip_weights
acc_zeroshot = cls_acc(clip_logits_test.detach().cpu().numpy(), cache_values_test.argmax(1).detach().cpu().numpy())
print(acc_zeroshot) 

acc_cached = pred_cached(clip_logits_test, cache_keys_test.t(), cache_keys, 
                          cache_values.float(), cache_values_test.argmax(1), 1, 4)

print(acc_cached)
```

从上面的结果中，我们得到了零样本 CLIP 的 83.619 准确率和每类 8 个示例的缓存模型的 84.955 准确率。这看起来可能不是很大的改进，然而它可能因数据集的不同而有所变化。在这种情况下，CLIP 零样本预测的高准确率表明，模型的预训练知识已经熟练地区分了各种类型的宠物。然而，在 CLIP 零样本准确率较低的不同数据集中，利用缓存模型可能会带来更显著的性能提升。

## 结论

在本系列关于 CLIP 零样本预测的第三篇文章中，我们看到了在没有进行任何训练的情况下，如何通过在每类中提供一些示例来提高 CLIP 的零样本能力，而不需要训练任何额外的参数。我们已经展示了在牛津宠物数据集上，我们可以通过每类 8 个示例获得近 1.5% 的提升。

## 参考文献

[1] [2111.03930.pdf (arxiv.org)](https://arxiv.org/pdf/2111.03930.pdf) [2] [`github.com/gaopengcuhk/Tip-Adapter`](https://github.com/gaopengcuhk/Tip-Adapter)
