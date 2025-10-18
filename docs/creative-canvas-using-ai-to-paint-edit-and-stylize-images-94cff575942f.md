# 创意画布：使用 AI 绘画、编辑和风格化图像

> 原文：[`towardsdatascience.com/creative-canvas-using-ai-to-paint-edit-and-stylize-images-94cff575942f`](https://towardsdatascience.com/creative-canvas-using-ai-to-paint-edit-and-stylize-images-94cff575942f)

![由 MachineRay 生成的抽象绘画（左），经 InstructPix2Pix 修改（中），以及 Runway ML 图像到图像（右），图片由作者提供](img/65a70a69987722f0b4c981b815c3bfd4.png)

**由 MachineRay 生成的抽象绘画（左），经 InstructPix2Pix 修改（中），以及 Runway ML 图像到图像（右），图片由作者提供**

在过去四年里，我一直在尝试并撰写关于 AI 和 ML 的创意使用。我研究了最新的 2D 和 3D 图像编辑、音乐创作和创意写作工具，并保持最新。我的工作集中在这些工具如何帮助和增强各种艺术表达形式。

对于这篇文章，我探讨了 AI/ML 在图像编辑中的应用，评估了商业和开源工具。我检查了 Adobe Photoshop 和 Runway ML，以及像稳定扩散 2 和 InstructPix2Pix 这样的开源系统。每个工具都提供了各种图像编辑功能，如修复和风格迁移。我的目标是评估它们的实际应用、可用性和局限性，以了解它们如何帮助创意表达。我通过编辑我为先前文章创建的图像进行了实验，展示了这些工具增强和修改现有艺术作品的可能性。

在下面的章节中，我将展示如何使用 AI 模型通过文本提示修复和编辑图像。我还会讨论这些系统的许可协议以及使用 AI 编辑图片的社会影响。文章结尾我将提供一些最后的思考。

![Midjourney v3 的多种修复结果抽象绘画，作者动画](img/3bb0b2b95482cf959a8b385d32c6f092.png)

**Midjourney v3 的多种修复结果抽象绘画，作者动画**

## 修复图像

我首先关注的是使用文本提示修复图像的功能。这一功能允许创作者通过选择图像的一个区域并以文本形式描述所需的变化来修改视觉元素。我检查了三个系统：稳定扩散 2 修复（一个开源模型）、Runway ML 的擦除和替换以及 Adobe Photoshop 的生成填充（商业产品）。我将使用我文章中的一个示例图像来描述每个系统，该文章是 2022 年 11 月 22 日的"[数字艺术对决](https://medium.com/towards-data-science/digital-art-showdown-stable-diffusion-dall-e-and-midjourney-db96d83d17cd)"。我使用 Midjourney 版本 3 创建了一幅“带有细黄黑线的泼溅绘画”的图片。在描述了这三个系统之后，我将提供一些并排示例进行比较。

### 稳定扩散 2 修复

我首先查看的系统是 Stable Diffusion 2，这是一个开源的 AI 模型，用于生成和修复用户指定的图像区域和文本提示的图像。慕尼黑路德维希-马克西米利安大学的计算机视觉和学习研究小组创建了该模型。他们的论文标题为“使用潜在扩散模型进行高分辨率图像合成” [1]。以下是论文中作者所说的话。

> 为了在有限的计算资源上实现[扩散模型](https://example.org)（DM）的训练，同时保持其质量和灵活性，我们将其应用于强大的预训练自动编码器的潜在空间。与以往的工作相比，在这样一个表示上训练扩散模型首次实现了在复杂度降低和细节保留之间的近似最优平衡，极大地提升了视觉保真度。通过在模型架构中引入交叉注意力层，我们将扩散模型转变为强大的灵活生成器，可以处理如文本或边界框等通用条件输入，并且以卷积方式实现高分辨率合成。我们的潜在扩散模型（LDMs）在图像修复和类条件图像合成方面取得了新的最先进分数……与基于像素的 DMs 相比，显著降低了计算需求。 —— Robin Rombach 等人

自动编码器是机器学习模型，它们将图像降低到一个抽象的“潜在”空间，然后重新创建出精确的图像作为输出。扩散模型中的交叉注意力层旨在在生成过程中从输入空间传播信息到输出空间。

为了展示模型的能力，我构建了一个[Google Colab](https://colab.research.google.com/github/robgon-art/creative_canvas/blob/main/Inpainting_with_Stable_Diffusion_2.ipynb)系统，它接受一个输入图像、用户指定的区域和一个文本提示。我在抽象画作中添加了另一个黑色泼溅。Stable Diffusion 2 模型生成了三个修改区域的版本。以下是 Colab 的一些截图。

![Google Colabs 显示区域绘画（左）和 Stable Diffusion 2 修复结果（右），截图由作者提供](img/1540281dbae3f54a41288876f1c3625a.png)![Google Colabs 显示区域绘画（左）和 Stable Diffusion 2 修复结果（右），截图由作者提供](img/9db11ed612963bdc21fe413b8f7d4feb.png)

**Google Colabs 显示区域绘画**（左）和**Stable Diffusion 2 修复结果**（右），截图由作者提供

左侧的截图显示了我是如何用白色指定新黑色泼溅区域的。右侧的截图显示了我是如何使用提示“黑色墨水泼溅带有小白色斑点”来使用 Stable Diffusion 2 生成三个输出图像的。我最喜欢第一个输出图像。以下是修改前后的图像对比。

![原图](img/29a356915ccc45dcd6b949c8b3cc15c7.png)![Midjourney v3（左）的原始抽象画作和通过 Stable Diffusion 2 进行修复的修改版本（右），图片由作者提供](img/e4eaa33d5613955291bfdcf9b41357aa.png)

**Midjourney v3 的原始抽象画**（左），以及**使用 Stable Diffusion 2 和修复功能进行的修改**（右），图片由作者提供

新的泼溅画位于右上角。它主要遵循画中其他泼溅的样式，带有白色斑点的细节。它做出了一个创意选择，在泼溅下展示了一些浅灰色背景颜色，这是出乎意料的。但总体来说，修改看起来很美观。

### Runway ML 擦除和替换

我测试的第二种修复系统是[Runway ML 在线服务](https://runwayml.com/)中的“擦除和替换”功能。Runway ML 拥有许多基于 AI 的工具，用于创建和编辑图像和视频。用户可以免费注册并获得 105 次图像生成。如果他们需要更多的生成次数，各种订阅计划从每月 12 美元起。

我上传了原始的黄色和黑色泼溅画，选择了“编辑图片”，然后打开了“擦除和替换”功能。我选择了新元素的区域，输入了提示“黑色墨迹带有小白色斑点”，然后点击了“生成”按钮。系统随后为我生成了四个选项供我选择。

![](img/432cc89293cd62faf6b00281af006f68.png)![Runway ML 的擦除和替换功能 UI，定义修改（左），和结果（右），截图由作者提供](img/4a73206fefcccb15b572d008d87102fb.png)

**Runway ML 的擦除和替换功能 UI，定义修改**（左），以及**结果**（右），截图由作者提供

我选择了最佳选项并下载了修改后的图像。以下是修改前后的图像。

![](img/29a356915ccc45dcd6b949c8b3cc15c7.png)![Midjourney v3 的原始抽象画（左），和 Runway ML 的擦除和替换功能进行的修改（右），图片由作者提供](img/165e7a6118c205cf9b759794a84d4199.png)

**Midjourney v3 的原始抽象画**（左），以及**使用 Runway ML 的擦除和替换功能进行的修改**（右），图片由作者提供

这个新的泼溅画看起来真的很不错！它与原始图像中的泼溅风格相匹配。唯一的小问题是修改区域的黄色颜色与周围的颜色不匹配。这很微妙但很明显。我可以用像 Adobe Photoshop 这样的图像绘画程序快速修复这个问题。

### **Adobe Photoshop**

我测试的第三种系统是[Adobe Photoshop](https://www.adobe.com/products/photoshop.html)。用户广泛认可 Adobe Photoshop 在数字图像编辑方面的广泛功能，包括选择工具、分层选项以及众多滤镜和调整。它自 1988 年 2 月开始商业发货。Adobe 提供 7 天的免费试用，月度订阅从 23 美元起。

我使用 Photoshop 25.11 测试版尝试了他们新的 Firefly Image 3 模型用于[生成式填充](https://www.adobe.com/products/photoshop/generative-fill.html)。然而，在使用该功能之前，我需要同意 Adobe 的[生成式 AI 用户指南](https://www.adobe.com/legal/licenses-terms/adobe-gen-ai-user-guidelines.html)。我将在下面的部分进一步讨论道德考量。

![Adobe 的生成式 AI 点击通过协议，截图由作者提供](img/9f2e78d34a857478948397d0bd13921b.png)

**Adobe 的生成式 AI 点击通过协议**，截图由作者提供

同意指南后，我将泼溅画导入 Photoshop 并选择要修改的区域。接下来，我在上下文任务栏中输入"带有小白色斑点的黑色墨水泼溅"，然后点击生成按钮。系统创建了一个带有三个选项的新图层。

![](img/d856f0d3a65b659b6bb5ee0b331202cb.png)![Photoshop 的生成式填充 UI，定义修改（左），以及结果（右），截图由作者提供](img/e49650db951f2ca219c99f2d3eaf197a.png)

**Photoshop 的生成式填充 UI，定义修改**（左），以及**结果**（右），截图由作者提供

我选择了看起来最好的第三种图层工具变体。以下是修改前后的图片。

![](img/29a356915ccc45dcd6b949c8b3cc15c7.png)![Midjourney v3 的原始抽象画（左），以及 Photoshop 的生成式填充功能修改（右），图片由作者提供](img/060b967c6c754033954cb42315560387.png)

**Midjourney v3 的原始抽象画**（左），以及**Photoshop 的生成式填充功能修改**（右），图片由作者提供

这个泼溅画看起来也不错。风格与其他泼溅画略有不同。它似乎是以特写形式渲染的，没有使用图像其余部分的缩放比例。然而，黄色背景颜色匹配得很好。

### 三种系统的比较

我使用先前文章中的例子测试了这三个系统。对于每个例子，我展示了原始图像和来自 Stable Diffusion 2、Runway ML 和 Photoshop 的三个修改版本。下面一行显示了相应的变化区域。

### 泼溅画

如上所述，第一个例子展示了 2022 年我文章"[数字艺术对决](https://medium.com/towards-data-science/digital-art-showdown-stable-diffusion-dall-e-and-midjourney-db96d83d17cd)"中数字抽象画的修改。我使用 Midjourney v3 的提示词"带有细黄黑线的泼溅画"创建了这张图片。

![](img/ae6549538b33c7c1f52cd05dd4ebd231.png)![从左到右，顶部为原始图像，Stable Diffusion 2、Runway ML 和 Photoshop 的修复，底部为相应的细节，图片由作者提供](img/a5597b3699f6ab55abce2eeb7e23bc79.png)

从上到下，从左到右，**原始图像**，**Stable Diffusion 2**、**Runway ML**和**Photoshop**的修复，底部，**对应细节**，作者提供的图像

原始图像在左侧，修改区域用灰色框标出。

Stable Diffusion 2 在第二列产生了美观的结果。它将新的油漆飞溅整合到原始作品中，尽管引入了一个意外的浅灰色背景颜色。

第三列中 Runway ML 的擦除和替换功能产生了最佳结果。尽管黄色背景颜色略有不匹配，但生成的飞溅与原始图像的风格和细节相匹配。

在第四列中，Adobe Photoshop 的生成填充提供了与背景非常匹配的黄色背景。然而，油漆飞溅的规模与其他元素略有不同，使其看起来更像特写。

### 弗雷迪狐狸

第二个例子来自我的文章"[使用 ChatGPT 作为创意写作伙伴](https://medium.com/towards-data-science/using-chatgpt-as-a-creative-writing-partner-part-3-picture-books-4f45e5dfe8dd)—第三部分：图画书"，其中展示了 Midjourney v4 的插图。我使用 GPT 3.5 Turbo 为图像创建提示词。我使用这两个系统创作了一本名为《弗雷迪狐狸和魔法森林》的儿童书。以下是封面插图的提示词。

> 为图画书的封面创作一幅插图。展示一个勇敢且充满冒险精神的会说话的狐狸，站在一个魔法森林的中央。一个年轻女孩站在狐狸旁边，带着惊奇的表情仰视着他。女孩有一头红发，大约 8 岁，穿着绿色的连衣裙。背景是一个美丽的、多彩的日落，树木和其他森林元素在地面上投射出长长的影子。这幅插图应该引人注目，充满童趣和奇妙，吸引年轻读者深入书页中的魔法世界。

下面你可以看到 Midjourney v4 生成的结果图像。请注意，狐狸的眼睛没有瞳孔。我使用了 Stable Diffusion 2、Runway ML 和 Photoshop 来生成狐狸的瞳孔。

![原始图像](img/f1e29543a4c6c92e4369e8b1ef55c919.png)![从上到下，从左到右，原始图像，Stable Diffusion 2、Runway ML 和 Photoshop 的修复，底部，对应细节，作者提供的图像](img/0f91f2c0296ce2bbbb69f0e50e690356.png)

从上到下，从左到右，**原始图像**，**Stable Diffusion 2**、**Runway ML**和**Photoshop**的修复，底部，**对应细节**，作者提供的图像

结果显示在图像的第一行，对应的细节区域在下方。第一列显示了原始图像。

第二列显示了 Stable Diffusion 2 的结果。新的眼睛看起来非常好。看起来狐狸好像在看着图片中的女孩。眼睛的风格很好地融入了整个插图。

第三列显示了 Runway ML 的结果。蓝色的瞳孔看起来还可以，但不是很强烈。看起来系统只是将一个通用的瞳孔粘贴到了图片中。

第四列显示了 Photoshop 如何处理提示。颜色选择更符合插图，但看起来也像是一次复制/粘贴的工作。

### 立体主义头像雕塑

我的第三个也是最后一个例子来自我的文章 "[塑造想象力：使用 AI 创建新的 3D 打印对象](https://medium.com/towards-data-science/molding-the-imagination-using-ai-to-create-new-3d-printable-objects-cf3682f8563b)"，该文章于 2024 年 2 月发表。文章中的一个例子是使用名为 MVDream 的文本到 3D AI 模型。我使用了提示词 "一个 3D 打印的立体主义风格的男性头像雕塑，材质为浅灰色塑料，放置在简单的浅灰色底座上，背景为深灰色" 来生成物体的视图。

图片效果不错，但雕塑的鼻子缺少纹理。原始图像在左侧，随后是 Stable Diffusion 2、Runway ML 和 Photoshop 的修改。

![](img/8553026ade2ca1ca550bdc588595a228.png)![顶部，从左到右，原始图像，Stable Diffusion 2 的修复，Runway ML 和 Photoshop，底部，对应细节，图像由作者提供](img/f2173c732d93561ea6f062122d814128.png)

顶部，从左到右，**原始图像**，**Stable Diffusion 2**的修复，**Runway ML**和**Photoshop**，底部，**对应细节**，图像由作者提供

在第二列中，Stable Diffusion 2 的结果在鼻子上添加了一种纹理图案，与现有雕塑的设计相匹配，尽管添加的纹理并没有覆盖整个鼻子。

在第三列中，Runway ML 的擦除并替换功能通过增强鼻子，使其具有更明显且统一的纹理，与原始雕塑的几何风格相匹配，产生了最佳结果。

在第四列中，Adobe Photoshop 的生成填充功能也为鼻子添加了纹理，但看起来不太突出。

总体而言，Runway ML 提供了本例中最美观且最一致的修改。

![MachineRay 机器绘画的抽象画以及各种图像编辑结果，动画由作者制作](img/ff452ae255df28bfb14674979b57c607.png)

**MachineRay 机器绘画的抽象画以及各种图像编辑结果，动画由作者制作**

## 使用文本提示编辑图像

我进行的第二组实验涉及使用文本提示编辑图像。与修复不同，这些 AI 模型会改变输入图像中的每个像素，以遵循提示的指令，同时保持输入图像的一般形式。我研究了两个系统，开源的 InstructPix2Pix 和商业的 Runway ML 图像到图像功能。

我的第一个例子使用的是我 2020 年 8 月发表在 Medium 上的第一篇文章中的图像，“[MachineRay：使用 AI 创作抽象艺术](https://medium.com/towards-data-science/machineray-using-ai-to-create-abstract-art-39829438076a)”，在那里我使用[wikiart.org](https://www.wikiart.org/)上的公共领域画作训练了一个生成对抗网络（GAN）。

### InstructPix2Pix

加州大学伯克利分校的研究团队开发了 InstructPix2Pix 模型，并在他们的论文“InstructPix2Pix：学习遵循图像编辑指令”中对其进行了描述。以下是他们对该模型的评论。

> 我们提出了一种从人类指令编辑图像的方法：给定一个输入图像和一个告诉模型要做什么的书面指令，我们的模型遵循这些指令来编辑图像。由于它在正向传递中执行编辑，并且不需要针对每个示例进行微调或反转，因此我们的模型可以快速编辑图像，只需几秒钟。我们展示了针对各种输入图像和书面指令的引人注目的编辑结果。 – Tim Brooks 等人

作者们基于上述提到的稳定扩散模型构建了他们的模型。他们不是创建一个新图像或修复图像的一部分，而是设计它根据提示来修改图像。

我创建了一个[谷歌 Colab](https://colab.research.google.com/github/robgon-art/creative_canvas/blob/main/Image_Editing_with_InstructPix2Pix.ipynb)来实验 InstructPix2Pix。请注意，有两个参数可以调整：图像和文本权重，在文献中这两个都被称为“无分类器引导”。增加图像权重可以保持图像完整，而增加文本权重则强调遵循文本提示。

对于这个例子，我使用了提示“具有旋转纹理的抽象油画”，并将图像权重设置为 1.0，文本权重设置为 7.5，相当高。以下是结果。

![谷歌 Colab 展示 InstructPix2Pix，作者截图](img/02f3dbae306d1c5b5eb6dd0bf9d3d8ae.png)

**谷歌 Colab 展示 InstructPix2Pix**，作者截图

我将样本数量设置为三个，展示了左侧的原始图像和右侧三个编辑照片的变体。我喜欢第一张图像，所以下载了它。以下是原始图像和修改后的图像。

![图片](img/5ad7cdac8ff73ef3b59e6e94fbf7df75.png)![机器 Ray 原创抽象画（左），InstructPix2Pix 修改后的效果（右），图片由作者提供](img/3cd2a39beab88aceb7e8097cb3717092.png)

**机器 Ray 原创抽象画**（左），以及**InstructPix2Pix 修改后的效果**（右），图片由作者提供

结果看起来非常棒！我喜欢 InstructPix2Pix 保持了图像的整体形状，但增加了类似油漆的纹理漩涡。它看起来很像油画。

### Runway ML 图像到图像

我测试的另一幅图像编辑系统是 Runway ML 在线服务的图像到图像功能。我上传了原始的抽象画作，选择了“生成图像”，并打开了图像到图像功能。我加载了源图像，并输入了提示“一幅以红色和蓝色为旋转纹理的饱和色彩抽象油画。”请注意，我添加了关于颜色的部分，因为否则它似乎忽略了原始图像中的颜色。然后我点击了生成按钮。系统随后为我生成了三个选项供我选择。

![Runway ML 的图像到图像用户界面，截图由作者提供](img/edabfc1952d1475dafbb8e5ff8257b14.png)

**Runway ML 的图像到图像用户界面**，截图由作者提供

我选择了第二幅图像，因为它对比度最高。以下是原始图像和修改后的图像。

![](img/5ad7cdac8ff73ef3b59e6e94fbf7df75.png)![Original Abstract Painting by MachineRay (left), and Modification by Runway ML's Image to Image feature (right), Images by Author](img/d3b2f4949795ecffae97720cab195aae.png)

**由 MachineRay 创作的原始抽象画作**（左），以及**Runway ML 的图像到图像功能修改**（右），图片由作者提供

好吧，这与原始的抽象画作相当不同。看起来原始图像中的颜色完全没有传递过来，但形式上留下了一丝痕迹。它看起来像一幅具有旋转纹理和精致细节的抽象油画。

### 两种系统的比较

这里是我使用 InstructPix2Pix 和 Runway ML 的图像到图像功能，使用我之前文章中的三幅图像进行的实验结果。

### **红色和蓝色的抽象画作**

这里是 MachineRay 的原始画作与两个图像编辑系统的修改版本进行比较。

![](img/5ad7cdac8ff73ef3b59e6e94fbf7df75.png)![](img/3cd2a39beab88aceb7e8097cb3717092.png)![Original Abstract Painting by MachineRay (left), Modifications by InstructPix2Pix (center), and Runway ML (right), Images by Author](img/d3b2f4949795ecffae97720cab195aae.png)

**由 MachineRay 创作的原始抽象画作**（左），**InstructPix2Pix 的修改**（中心），以及**Runway ML**（右），图片由作者提供

InstructPix2Pix 将图像转换成了一幅具有旋转纹理的鲜艳抽象油画，同时主要保持了原始的色彩形式。这些变化看起来不错，增加了深度和流畅性，增强了视觉效果。

Runway ML 的图像到图像功能也创建了一幅具有旋转纹理的抽象油画，但引入了一种以柔和红色为主的新色彩方案。这种修改与原始图像的差异更大，强调了旋转纹理以产生更多细节。

总体来说，InstructPix2Pix 保留了更多原始图像的精髓，而 Runway ML 的图像到图像则在色彩和纹理方面带来了更戏剧性的变化。

### 蓝色调沉思

第二个图像编辑例子来自我的最新文章“[蓝色沉思：如何使用 AI 设计大型 3D 雕塑](https://medium.com/user-experience-design-1/contemplation-in-blue-how-to-design-large-3d-sculptures-with-ai-92e50a923c3a)”，该文章描述了我使用 DALL-E 3 设计了一个我用 3D 打印机构建的立体派雕塑。下面是成品照片以及使用 InstructPix2Pix 和 Runway ML 的图像到图像功能，使用提示词“立体派头像”创建的图片。

![](img/a874e415e5ea114719b0206994b98e50.png)![](img/a8aabfbe4f1128fa440612c0543c05f7.png)![《蓝色沉思之影》（左），InstructPix2Pix 修改（中），和 Runway ML（右），图片由作者提供](img/42a1daa651d74499d98ae4c644199198.png)

**《蓝色沉思之影》照片**（左），**InstructPix2Pix 修改**（中），和**Runway ML**（右），图片由作者提供

InstructPix2Pix 将雕塑转变为一种哑光铜版本，同时保持了立体派设计和结构。这种微妙的变化使雕塑呈现出金属外观，而没有显著改变其原始形态。

Runway ML 的图像到图像功能产生了一个闪亮的铜雕塑，具有更明显的转变，包括将木制底座转变为铜制。该模型柔化了立体派特征，使边缘平滑，呈现出抛光的外观。

总体而言，InstructPix2Pix 在轻微的材料变化中保留了原始雕塑的精髓，而 Runway ML 则提供了更戏剧性的变化，将其转变为铜雕塑。

### 立体派蒙娜丽莎

作为我的第三个也是最后一个例子，我进行了一个实验，这是我首次在我的文章“[探索 Midjourney V4 用于创建数字艺术](https://medium.com/towards-data-science/exploring-midjourney-v4-for-creating-digital-art-4d20980a96f7)”中尝试的，该文章于 2022 年 12 月发表。

下面是原始画作，随后是 InstructPix2Pix 和 Runway ML 使用提示词“立体派画作”进行的修改。

![](img/334ea22ebc86ef78efbcf9bdac5c003b.png)![](img/e5ca79952a5af5dfdb37b3dee6c98505.png)![莱昂纳多·达·芬奇的蒙娜丽莎（左），InstructPix2Pix 修改（中），和 Runway ML（右），AI 图片由作者提供](img/5144762867952d7c7d18504d917363e3.png)

**莱昂纳多·达·芬奇的蒙娜丽莎**（左），**InstructPix2Pix 修改**（中），和**Runway ML**（右），AI 图片由作者提供

这些结果非常不同。InstructPix2Pix 主要保持了原始画作的总体形状，但将宏观特征转变为锐角几何形状。它还提高了色彩方案的饱和度水平。

Runway ML 系统似乎重新构想了达·芬奇的画作，使其看起来更加现代。它用曲线形状和叠加的色彩块重建了基本形态，可能是对“立体派”提示词的回应。

## 伦理考量

在使用人工智能进行图像编辑时，伦理考虑非常重要。以下是作者声明的摘录，以及我的评论。

### Stable Diffusion v2 Inpainting

Stable Diffusion v2 的制作者承认他们的模型中存在潜在的偏见。以下是作者在 Huggingface 上的[模型卡片](https://huggingface.co/stabilityai/stable-diffusion-2-inpainting)的摘录。

> 虽然图像生成模型的能力令人印象深刻，但它们也可能加强或加剧社会偏见。Stable Diffusion v2 主要在 LAION-2B(en)的子集上训练，该子集仅包含英文描述的图片。使用其他语言的文化和社区的文本和图片可能没有得到充分考虑。这影响了模型的总体输出，因为白色和西方文化通常被设定为默认。此外，模型生成非英语提示内容的能 力显著低于英语提示内容。Stable Diffusion v2 在镜像和加剧偏见方面如此之甚，以至于无论输入或意图如何，都必须建议观众谨慎行事。 —— Robin Rombach 等人。

这些观点突出了在人工智能生成内容中考虑社会偏见的重要性，以及谨慎使用和评估这些模型的需求。

### Runway ML

Runway ML 在 AI 创建内容及其潜在的社会影响方面的伦理使用上大多保持沉默。唯一相关的信息是他们[使用条款](https://runwayml.com/terms-of-use/)中的一个标准条款。

> 您承认所有图像、视频、音频、视听、文本、材料和其他内容，均由提供此类内容的当事人单独负责。这意味着您，而不是公司，对您上传、发布、电子邮件、传输或以其他方式通过公司财产提供的所有内容负全部责任，并且您和其他公司财产的注册用户，而不是公司，对您和他们通过公司财产提供的内容负同等责任。您的内容还包括您通过使用公司财产创建或生成的任何内容，但公司财产本身除外。

我不是律师，但这似乎表明最终用户对使用 Runway ML 服务创建的内容负全部责任。

### Adobe Photoshop

与 Runway ML 不同，Adobe 在这个问题上有很多话要说。例如，他们有一个[专门的着陆页](https://www.adobe.com/ai/overview/ethics.html)来解释他们对人工智能伦理的看法。

> 人工智能正在改变我们创造、工作和沟通的方式。通过采取深思熟虑和全面的 AI 伦理方法，Adobe 致力于确保这项技术负责任地发展，并尊重我们的客户和社区。 —— Dana Rao，Adobe

他们还在[Adobe 的 AI 伦理](https://www.adobe.com/content/dam/cc/en/ai-ethics/pdfs/Adobe-AI-Ethics-Principles.pdf)上发布了一份内容丰富的白皮书，重点关注责任、问责制和透明度。以下是论文的摘录。

> …我们认识到这项强大技术内在的潜在挑战。AI 系统基于数据，而这些数据可能存在偏见。在存在偏见的数据上训练的 AI 系统可能会无意中产生歧视或贬低，或者以其他方式使我们的客户感到价值降低。因此，我们致力于保持一种原则性和道德上可靠的方法，以确保我们的工作与我们的预期结果保持一致，并与我们的价值观相符。我们还在世界各地积极参与政府讨论，以塑造有利于消费者和行业有效性的 AI 伦理法规。——Adobe

如上所述，Adobe 发布了[AI 用户指南](https://www.adobe.com/legal/licenses-terms/adobe-gen-ai-user-guidelines.html)，用于他们的生成式系统。这些指南禁止使用他们的生成式 AI 功能来训练其他 AI 模型。他们禁止使用他们的模型创建包含侮辱性、非法或仇恨内容的图像。这包括色情、暴力和欺诈等。他们还建议用户要真实、尊重，并在使用系统时做出明智的判断。

### InstructPix2Px

作者在[他们的论文](https://arxiv.org/pdf/2211.09800)中添加了这段简短的注释。

> …我们方法所依据的数据和预训练模型中存在已记录的偏见，因此，我们方法编辑的图像可能会继承这些偏见或引入其他偏见。——Tim Brooks 等人

这突出了在 AI 开发和应用中持续关注和缓解偏见的需求。

## 最后的想法

我发现这些 AI 模型在编辑图像方面非常有用。总的来说，Runway ML 的擦除和替换以及图像到图像功能的结果非常出色。我认为每月 12 美元的费用是合理的，尤其是考虑到其他功能，如超分辨率图像缩放和视频生成。当然，Photoshop 内置的生成式 AI 功能提供了更多便利，但对我来说每月 23 美元似乎有点高。开源模型表现良好，而且它们实际上是免费的。（注意，我测试的两个模型都在 Google Colab 免费层提供的 T4 GPU 上运行。）使用 Colab 作为用户界面有点不寻常，但价格是无法比拟的。😉

我真的很喜欢 Adobe 在处理使用生成式 AI 系统相关的伦理问题上的方法。他们所做的不仅仅是描述他们模型中的偏见。他们正在推广透明度和共同承诺，负责任地使用 AI 模型。我认为 Adobe 的指南非常出色，更多的公司和研究人员应该采用类似的政策。

## 源代码和 Colab

本项目的代码可在[GitHub](https://github.com/robgon-art/creative_canvas)上获取。我已将软件发布在[MIT 开源许可证](https://opensource.org/license/mit)下。

![MIT 许可证](img/8ec2df1f05f54d692a17625d8689312f.png)

MIT 许可证

## 致谢

我想要感谢 Jennifer Lim 在这项项目中的帮助。

## 参考文献

[1] R. Rombach, A. Blattmann, D. Lorenz, P. Esser, 和 B. Ommer, [高分辨率图像合成与潜在扩散模型](https://arxiv.org/pdf/2112.10752) (2022), IEEE/CVF 计算机视觉与模式识别会议论文集 (CVPR), 2022 年 6 月，第 10684–10695 页

[2] T. Brooks, A. Holynski, 和 A. A. Efros, [InstructPix2Pix：学习遵循图像编辑指令](https://arxiv.org/pdf/2211.09800) (2023), IEEE/CVF 计算机视觉与模式识别会议 (CVPR) (2022): 18392–18402.
