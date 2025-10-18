# 多模态嵌入：简介

> 原文：[`towardsdatascience.com/multimodal-embeddings-an-introduction-5dc36975966f`](https://towardsdatascience.com/multimodal-embeddings-an-introduction-5dc36975966f)

这是关于多模态 AI 的[更长的系列](https://shawhin.medium.com/list/multimodal-ai-fe9521d0e77a)中的第二篇文章。在[前一篇帖子](https://towardsdatascience.com/multimodal-models-llms-that-can-see-and-hear-5c6737c981d3)中，我们看到了如何增强[大型语言模型（LLM）](https://shawhin.medium.com/list/large-language-models-llms-8e009ae3054c)以理解新的数据模态（例如，图像、音频、视频）。其中一种方法依赖于生成非文本数据向量表示（即嵌入）的编码器。在这篇文章中，我将讨论**多模态**嵌入，并通过两个实际用例分享它们能做什么。

![Canva 上的图片](img/5a77496485d46ef51d195153ceabaea8.png)

Canva 上的图片。

* * *

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FYOvxh_ma5qE%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DYOvxh_ma5qE&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FYOvxh_ma5qE%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FYOvxh_ma5qE%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DYOvxh_ma5qE&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FYOvxh_ma5qE%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube)

人工智能研究传统上分为不同的领域：自然语言处理（NLP）、计算机视觉（CV）、机器人技术、人机界面（HCI）等。然而，无数实际任务需要**这些不同研究领域的整合**，例如自动驾驶汽车（CV + 机器人技术）、人工智能代理（NLP + CV + HCI）、个性化学习（NLP + HCI）等。

尽管这些领域旨在解决不同的问题并处理不同的数据类型，但它们都共享一个基本过程。即**生成现实世界现象的有用数值表示**。

从历史上看，这是通过手工完成的。这意味着研究人员和从业者会使用他们的（或他人的）专业知识来明确地将数据转换成更有用的形式。然而，如今，*这些数据可以通过另一种方式获得*。

## **嵌入**

**嵌入**是**（有用的）通过模型训练隐式学习的数据的数值表示**。例如，通过学习如何预测文本，BERT 学习了文本的表示，这对许多 NLP 任务很有帮助[1]。另一个例子是用于 Image Net 图像分类的视觉 Transformer（ViT），它可以被重新用于其他应用[2]。

这里的一个关键点是，这些学习到的嵌入空间将具有一些潜在的内在结构，使得**相似的概念被放置在一起**。如下面的玩具示例所示。

![文本和图像嵌入的玩具表示。图由作者提供。](img/83ff09377df772cde30ae08d2c3d1f3f.png)

文本和图像嵌入的玩具表示。图由作者提供。

之前提到的模型的一个**关键限制**是它们仅限于单一数据模态，例如文本或图像。这阻止了跨模态应用，如图像标题、内容审核、图像搜索等。*但如果我们能够合并这两种表示会怎样呢？*

## **多模态嵌入**

尽管文本和图像对我们来说可能看起来非常不同，但在神经网络中，这些是通过相同的数学对象来表示的，即向量。因此，原则上，文本、图像或任何其他数据模态都可以由单个模型处理。

这一事实是**多模态嵌入**的基础，它**在相同的向量空间中代表多个数据模态**，使得相似的概念位于同一位置（与其原始表示无关）。

![多模态嵌入空间的玩具表示。图由作者提供。](img/43249bb3328e5d6239e6ecc262685660.png)

多模态嵌入空间的玩具表示。图由作者提供。

例如，CLIP 将文本和图像编码到共享的嵌入空间中[3]。CLIP 的一个关键见解是通过对齐文本和图像表示，**模型能够在任意一组目标类别上实现零样本图像分类**，因为任何输入文本都可以被视为一个类别标签（我们将在稍后看到一个具体的例子）。

然而，这个想法不仅限于文本和图像。几乎任何数据模态都可以以这种方式对齐，例如，文本-音频、音频-图像、文本-EEG、图像-表格和文本-视频。解锁视频标题、高级 OCR、音频转录、视频搜索和 EEG 到文本等用例[4]。

## **对比学习**

对齐不同嵌入空间的标准方法是**对比学习（CL）**。CL 的一个关键直觉是**以相似的方式表示相同信息的不同视图**[5]。

这包括学习表示，以**最大化正对之间的相似性**和**最小化负对之间的相似性**。在图像-文本模型的情况下，一个正对可能是一张带有适当标题的图像，而一个负对则可能是一张带有无关标题的图像（如下所示）。

![对比训练中使用的示例正负对。图由作者提供。](img/86dec13fd914331fd9ec7ef81748376e.png)

对比训练中使用的示例正负对。图由作者提供。

**对比学习（CL）的两个关键方面**有助于其有效性

1.  由于正负对可以从数据固有的结构中整理出来（例如，网络图像的元数据），CL 的训练数据**不需要手动标记**，这解锁了更大规模的训练和更强大的表示[3]。

1.  它通过特殊的损失函数同时最大化正对和最小化负对相似度，正如 CLIP[3]所展示的。

![CLIP 的文本-图像表示对齐的对比损失[3]。图片由作者提供。](../Images/08ab4f769f7718ccad5e0cb4a31fc597.png)

CLIP 的文本-图像表示对齐的对比损失[3]。图片由作者提供。

## **示例代码：**使用 CLIP 进行零样本分类和图像搜索

对于如何多模态嵌入工作的高级理解，让我们看看它们能做什么的两个具体例子。在这里，我将使用开源的[CLIP 模型](https://huggingface.co/openai/clip-vit-base-patch16)来完成两个任务：零样本图像分类和图像搜索。

**这些示例的代码**在[GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/tree/main/multimodal-ai/2-mm-embeddings)上免费提供。

* * *

### 用例 1：零样本图像分类

使用 CLIP 进行零样本图像分类的基本思想是将图像及其一组可能的类别标签传递到模型中。然后，通过**评估哪个文本输入与输入图像最相似**来进行分类。

我们首先导入[Hugging Face Transformers 库](https://huggingface.co/docs/transformers/en/installation)，以便 CLIP 模型可以本地下载。此外，PIL 库用于在 Python 中加载图片。

```py
from transformers import CLIPProcessor, CLIPModel
from PIL import Image
```

接下来，我们可以导入 clip 模型及其相关数据处理器。*注意：处理器处理输入文本的分词和图像准备*。

```py
# import model
model = CLIPModel.from_pretrained("openai/clip-vit-base-patch16")

# import processor (handles text tokenization and image preprocessing)
processor = CLIPProcessor.from_pretrained("openai/clip-vit-base-patch16") 
```

我们加载以下猫的图片并创建两个可能的类别标签列表：“*一张猫的图片*”或“*一张狗的图片*”。

```py
# load image
image = Image.open("images/cat_cute.png")

# define text classes
text_classes = ["a photo of a cat", "a photo of a dog"]
```

![输入猫的图片。图片来自 Canva。](img/d45b5e9d2235df27f16d56f6c8c72609.png)

输入猫的图片。图片来自 Canva。

接下来，我们将预处理图像/文本输入并将它们传递到模型中。

```py
# pass image and text classes to processor
inputs = processor(text=text_classes, images=image, return_tensors="pt", 
                                                    padding=True)

# pass inputs to CLIP
outputs = model(**inputs) # note: "**" unpacks dictionary items
```

为了进行类别预测，我们必须提取图像的 logits 并评估哪个类别对应于最大值。

```py
# image-text similarity score
logits_per_image = outputs.logits_per_image 
# convert scores to probs via softmax
probs = logits_per_image.softmax(dim=1) 

# print prediction
predicted_class = text_classes[probs.argmax()]
print(predicted_class, "| Probability = ", 
                       round(float(probs[0][probs.argmax()]),4))
```

```py
>> a photo of a cat | Probability =  0.9979
```

模型以 99.79%的概率准确判断这是一张猫的图片。然而，这是一个非常简单的例子。让我们看看当我们将类别标签更改为“*丑陋的猫*”和“*可爱的猫*”时会发生什么。

```py
>> cute cat | Probability =  0.9703
```

模型轻松地识别出这张图片确实是一只可爱的猫。让我们做一些更具挑战性的事情，比如标签：“*猫表情包*”或“*非猫表情包*”。

```py
>> not cat meme | Probability =  0.5464
```

虽然模型对这个预测的信心较低，只有 54.64%的概率，但它正确地暗示这张图片不是表情包。

### 用例 2：图像搜索

CLIP 的另一个应用实际上是使用案例 1 的逆过程。而不是识别哪个文本标签与输入图像匹配，我们可以评估**哪个图像（在集合中）与文本输入（即查询）最匹配**——换句话说，在图像上执行搜索。

我们首先将一组图片存储在一个列表中。这里，我有一张猫、狗和山羊的图片。

```py
# create list of images to search over
image_name_list = ["images/cat_cute.png", "images/dog.png", "images/goat.png"]

image_list = []
for image_name in image_name_list:
    image_list.append(Image.open(image_name))
```

接下来，我们可以定义一个查询，例如“*一只可爱的狗*”，并将其与图片传递给 CLIP。

```py
# define a query
query = "a cute dog"

# pass images and query to CLIP
inputs = processor(text=query, images=image_list, return_tensors="pt", 
                                                  padding=True)
```

然后，我们可以通过提取文本 logits 并评估对应于最大值的图像来将最佳图像与输入文本相匹配。

```py
# compute logits and probabilities
outputs = model(**inputs)
logits_per_text = outputs.logits_per_text
probs = logits_per_text.softmax(dim=1)

# print best match
best_match = image_list[probs.argmax()]
prob_match = round(float(probs[0][probs.argmax()]),4)

print("Match probability: ",prob_match)
display(best_match)
```

```py
>> Match probability:  0.9817
```

![查询“一只可爱的小狗”的最佳匹配。图片来自 Canva.](img/df68e4bbc1cb53a4e8d690b6c36e509d.png)

查询“一只可爱的小狗”的最佳匹配。图片来自 Canva。

我们看到（再次）模型在这个简单示例中做得很好。但让我们尝试一些更复杂的例子。

```py
query = "something cute but metal 🤘"
```

```py
>> Match probability:  0.7715
```

![查询“可爱但金属的🤘”。图片来自 Canva.](img/949754c2364765d6abe372443b731eb1.png)

查询“可爱但金属的🤘”。图片来自 Canva。

```py
query = "a good boy"
```

```py
>> Match probability:  0.8248
```

![查询“一个好男孩”。图片来自 Canva.](img/df68e4bbc1cb53a4e8d690b6c36e509d.png)

查询“一个好男孩”的最佳匹配。图片来自 Canva。

```py
query = "the best pet in the world"
```

```py
>> Match probability:  0.5664
```

![查询“世界上最好的宠物”。图片来自 Canva.](img/d45b5e9d2235df27f16d56f6c8c72609.png)

查询“世界上最好的宠物”。图片来自 Canva。

尽管这个最后的预测相当有争议，但其他所有匹配都非常准确！这很可能是由于像这样的图片在互联网上无处不在，因此 CLIP 的预训练中已经看到了很多次。

> [**YouTube-Blog/multimodal-ai/2-mm-embeddings at main · ShawhinT/YouTube-Blog**](https://github.com/ShawhinT/YouTube-Blog/tree/main/multimodal-ai/2-mm-embeddings)

## 接下来是什么？

多模态嵌入解锁了涉及多种数据模态的无数 AI 应用场景。在这里，我们看到了两个这样的用例，即零样本图像分类和 CLIP 的图像搜索。

另一个类似于 CLIP 的模型的实际应用是多模态 RAG，它包括对 LLM 的多模态上下文的自动检索。在本系列[下一篇文章](https://medium.com/towards-data-science/multimodal-rag-process-any-file-type-with-ai-e6921342c903)中，我们将看到这是如何工作的，并回顾一个具体示例。

**更多关于多模态模型👇**

> [**多模态 AI**](https://shawhin.medium.com/list/fe9521d0e77a)

* * *

**我的网站**：[`www.shawhintalebi.com/`](https://www.shawhintalebi.com/)

+   [1] [BERT](https://arxiv.org/abs/1810.04805)

+   [2] [ViT](https://arxiv.org/abs/2010.11929)

+   [3] [CLIP](https://arxiv.org/abs/2103.00020)

+   [4] [Thought2Text: 使用大型语言模型 (LLMs) 从 EEG 信号生成文本](https://arxiv.org/abs/2410.07507)

+   [5] [用于视觉表示对比学习的简单框架](https://arxiv.org/abs/2002.05709)
