# 艺术守护者：保护你的在线图像免受生成式 AI 的侵害

> 原文：[`towardsdatascience.com/art-guard-protecting-your-online-images-from-generative-ai-ef09b8aa1a5a`](https://towardsdatascience.com/art-guard-protecting-your-online-images-from-generative-ai-ef09b8aa1a5a)

艺术守护者：保护你的在线图像免受生成式 AI 的侵害

![Art Guard，由 DALL-E 3 生成的 AI 图像，作者编辑](img/fdde2b4ea8a619ba69a1e4a75bc56134.png)

**Art Guard，由 DALL-E 3 生成的 AI 图像**，作者编辑

许多艺术家对生成式 AI 感到担忧。他们担心网络爬虫未经许可和/或未经补偿从他们的网页上抓取图像来训练 AI 模型。

我花了过去四周的时间研究这个主题，并找到了大量关于这些模型如何工作以及如何防止机器人窃取你的作品的资料。

> TL;DR - 你能做的最简单的事情是关闭你的网站上的 AI 爬虫访问，使用你的托管服务的设置，比如[SquareSpace](https://support.squarespace.com/hc/en-us/articles/360022347072-Request-that-AI-models-exclude-your-site)和[其他](https://www.foundationwebdev.com/2023/08/utilizing-robots-txt-to-block-ai-crawlers/)。更多关于这个和其他你可以采取的步骤的详细信息如下。

在这篇文章中，我将提供一些关于文本到图像 AI 模型如何工作的背景信息，包括 Stable Diffusion、Midjourney 和 DALL-E 3。接下来，我将向你展示如何检测这些模型是否已经使用你的图像进行训练。最后，我将给你提供一些建议和步骤，帮助你防止机器人窃取你的东西。

# 文本到图像生成式 AI 模型

最早的文本到图像 AI 模型之一是由 Elman Mansimov 等人提出的，名为 alignDraw。它在 2016 年的一篇论文《Using Attention to Generate Images from Captions》中被描述。[1]以下是作者们对他们模型的评论。

> …我们引入了一个条件 alignDRAW 模型，这是一个使用软注意力机制的图像生成模型。我们的 alignDRAW 模型生成的图像通过一个确定性的拉普拉斯金字塔对抗网络进行后处理。我们进一步说明了我们的方法，该方法在 Microsoft COCO 上学习，如何推广到描述数据集中未见的新场景的标题，例如“A stop sign is flying in blue skies”——Elman Mansimov 等人。

这里是他们论文中的三个样本图像。请注意，这些图像非常小，32×32 像素。

![由 alignDraw 从"A stop sign is flying in blue skies"创建的图像，图片来源：Elman Mansimov 等人](img/872db05009edaf705c070f3c9cbb75f7.png)

**由 alignDraw 从"A stop sign is flying in blue skies"创建的图像**，图片来源：[Elman Mansimov 等人](https://arxiv.org/pdf/1511.02793)

即使在这个小尺寸下，你也能在天空中看到一些红色物体。这些物体没有八角形形状或任何可辨认的字母，但它们看起来有点像停车标志。

自 2016 年以来，文本到图像人工智能模型发生了许多变化。为了比较，以下是使用相同提示生成的最新版本的 Stable Diffusion [2]、Midjourney [3] 和 DALL-E [4] 的图像。

![](img/4d575e395abfc834209045a0bd74660e.png)![](img/57a79685652588e35b7fc3049da89168.png)![由 Stable Diffusion 3（左）、Midjourney 6（中间）和 DALL-E 3（右）创建的图像，从提示“一个停车标志在蓝天中飞翔”生成，图片由作者提供](img/9c269f2473ed5041df3de9ee29507c1b.png)

**由 Stable Diffusion 3 创建的图像**（左），**Midjourney 6**（中间），和 **DALL-E 3**（右），从提示“一个停车标志在蓝天中飞翔”生成，图片由作者提供

这些图像要好得多。它们都是用 1024×1024 像素生成的，细节丰富。三个模型都很好地渲染了“STOP”这个词，这是一个相对新的发展。这些模型的早期版本会显示一些看起来像字母的形状，但通常不太容易辨认。DALL-E 3 右侧的图像看起来更像插图而不是照片，但我的提示是模糊的，所以这是它做出的选择。

### 文本引导扩散模型

当前的文本到图像生成系统都是文本引导扩散模型的各种变体。这些模型被训练从随机噪声开始，并通过迭代改进来生成基于给定文本提示的逼真图像。

最早的文本引导扩散模型之一是 GLIDE [5]，我在 2022 年的 [BIG.art 文章](https://medium.com/towards-data-science/big-art-using-machine-learning-to-create-high-res-fine-art-7dd695f99788)中对其进行了介绍。以下是这项工作的概述。

> 最近研究表明，扩散模型可以生成高质量的合成图像，尤其是在与一种平衡多样性和保真度的引导技术结合使用时。我们探讨了扩散模型在文本条件图像合成问题上的应用，并比较了两种不同的引导策略：CLIP 引导和无分类器引导。我们发现，后者在人类评估者看来，在逼真度和标题相似度方面都更受欢迎，并且经常产生逼真样本。– A. Nichol 等人。

注意，CLIP 代表对比语言-图像预训练 [6]，这导致了成对编码模型的训练，这些模型可以用来衡量文本短语和图像之间的相似度。

### 训练文本到图像生成人工智能模型

训练文本到图像模型的第一个步骤是收集训练数据，这包括图像和适当的文本标题配对。以下是一个流程图，展示了用于训练 Stable Diffusion 2.1 模型 [7] 的数据过滤过程。

![Stable Diffusion 2.1 的数据过滤，作者制图，图片来源：LAION](img/f690412c7b9a79f7de046986c3265270.png)

**Stable Diffusion 2.1 的数据过滤**，作者制图，图片来源：[LAION](https://github.com/LAION-AI/laion-datasets/blob/main/laion-aesthetic.md)

用于训练 Stable Diffusion 2.1 的所有图像和文本均源自互联网，大约有 [50 亿网页](https://www.worldwidewebsize.com/)。美国一家非营利组织 [CommonCrawl](https://commoncrawl.org/) 使用 CCBot 收集了从互联网上抓取的 30 亿网页数据集，CCBot 首先检查 robots.txt 文件，以查看是否允许抓取页面。[LAION](https://laion.ai/) 这家德国组织收集了他们的 [5B 数据集](https://laion.ai/blog/laion-5b/)，其中包含标题/图像对。他们扫描了 CommonCrawl 数据集，以找到符合他们标准的图像：图像必须有分配的 alt 文本，图像必须是最小尺寸的，并且文本必须基于最小的 CLIP 分数与图像匹配。[Stability.AI](https://stability.ai/) 在 LAION 5B 数据集的图像上训练了他们的 Stable Diffusion 模型，进一步过滤以至少为 512×512 尺寸，并清除 NSFW 过滤器以移除任何有害内容。然后他们训练了模型，使用 32 个系统中的 8 个 A100 GPU 进行了 140 万步的运行。

### 发布许可证

CommonCrawl 在其 [使用条款](https://commoncrawl.org/terms-of-use)下限制了其“抓取内容”的使用，该条款规定人们不能将其用于任何非法目的或其他在条款中列出的禁止用途。

LAION 在 [Creative Common CC-BY 4.0 许可证](https://creativecommons.org/licenses/by/4.0/)下发布了他们的 5B 数据集，这意味着人们可以用于商业目的，但他们必须向图像的创作者致谢。

Stability.AI 在其 [CreativeML Open RAIL++-M 许可证](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0/blob/main/LICENSE.md)下发布了 Stable Diffusion 2.1 模型，允许商业使用，但明确列出了禁止的具体用途。

### 运行 Stable Diffusion 2.1

运行该模型最简单的方法是访问 Hugging Face 上的一个免费网站，输入一个提示，然后按回车键。以下是运行提示“一张展示抽象立体派男性头像的 3D 打印蓝色塑料物体照片，放置在白色墙壁的房间里。”的结果。我尝试了三个版本的 Stable Diffusion，[SD1.5](https://huggingface.co/spaces/runwayml/stable-diffusion-v1-5)、[SD2.1](https://huggingface.co/spaces/stabilityai/stable-diffusion) 和 [3.0-medium](https://huggingface.co/spaces/stabilityai/stable-diffusion-3-medium)。

![](img/85d8063ee339e26e7c4375ef33c434a1.png)![](img/f74c1a05cebe97da0785c6b391860da5.png)![由 Stable Diffusion 版本 1.5（左）、2.1（中）和 3.1（右）生成的蓝色雕塑，图片由作者提供](img/0634de203167228f44cbd2d325e470b4.png)

**由 Stable Diffusion 版本 1.5 生成的蓝色雕塑**（左）**，2.1**（中）**，**和**3.1**（右），图片由作者提供

这些图像看起来还不错，但可以更好。是的，它们看起来像是蓝色的男性 3D 打印半身像，但它们并不完全是立体主义的。图像的整体质量随着每个版本而提高，墙壁确实是白色的。

现在你已经了解了这些文本到图像模型的工作原理，我将向你展示如何检查您的网站上的艺术品是否被用于训练这些模型以模仿您的视觉风格。

## 检查生成式 AI 是否使用您的艺术作品

要查看您的艺术作品是否被用于训练生成式 AI 模型，您可以遵循上述过滤过程中提到的步骤。

我将使用三位艺术家的例子来说明如何做到这一点：[奥古斯特·罗丹](https://www.musee-rodin.fr/en) 是一位 19 世纪的法国雕塑家；[卡拉·沃克](https://www.karawalkerstudio.com/) 是一位以剪影作品闻名的美国艺术家；[安娜·克里斯蒂娜·戈兰松](https://www.annakristinagoransson.com/artist-statement) 是一位从事纺织品和纤维艺术的艺术家。

### 检查 CommonCrawl

第一步是检查您的网站是否被 CommonCrawl 机器人扫描。为此，请前往 [index.commoncrawl.org](https://index.commoncrawl.org/)，选择最新的抓取，并输入您的网址。

例如，以下是罗丹博物馆 [RodinMuseum.org](https://www.rodinmuseum.org) 的结果。

![](img/564d7550adabd6d60595977330780b81.png)![RodinMuseum.org 的 CommCrawl 结果，作者截图](img/de0807a5ce548a891644640a9a4013e8.png)

**RodinMuseum.org 的 CommCrawl 结果，作者截图**

你可以看到 CommonCrawl 已经从 [RodinMuseum.org](https://rodinmuseum.org/) 网站抓取了内容。我还检查了 [WalkerArt.org](https://walkerart.org/) 和 [AnnaKristinaGoransson.com](https://www.annakristinagoransson.com/) 网站，发现它们也包含在 CommonCrawl 数据集中。

然而，以下是我的网站 [RobGon.com](https://www.robgon.com) 的结果。

![](img/8067cf9ffd650f0bf41f71f528a82a3a.png)![RobGon.com 的 CommCrawl 结果，作者截图](img/63413cc51011159b2fcfe4db51df349e.png)

**RobGon.com 的 CommCrawl 结果，作者截图**

你可以看到我的网站没有找到任何抓取结果。这可能是因为机器人没有意识到它的存在，或者因为我已经在网站设置中关闭了 AI 机器人扫描。关于这一点，文章后面会详细说明。

### 检查替代文本

HTML 中的 **alt** 属性自 1993 年以来一直存在。它允许网页设计师指定与图像关联的文本，如果图像无法显示，则会显示这些文本。它还允许视力受损的人使用屏幕阅读应用程序大声阅读替代文本。以下是它在 HTML 中的样子。

```py
<html>
  <head></head>
  <body>
    <img src="blue_sculpture.jpg" alt="A blue Cubist sculpture of a man">
  </body>
</html>
```

在 **img** 标签中，**src** 属性指定图像文件的名称，而 **alt** 属性指定替代文本。

如我之前提到的，LAION 数据集由从替代文本中抓取的带有标题的图片组成。换句话说，如果没有替代文本，那么这些图片就不会被收集。

您应该检查您的网站，看看您是否为艺术作品的图片使用了替代文本。Chrome 浏览器的插件如[Alt Text Viewer](https://chromewebstore.google.com/detail/image-alt-text-viewer/nhmihbneenlkbjjpbimhegikadfleccd?hl=en&pli=1)使阅读网页上的替代文本变得容易。当您启用插件时，它会显示图片中的替代文本（如果有）。

![网页中显示的替代文本截图，作者截图](img/ba7aeed999d2e97320f296ff6e7ba90a.png)

**网页中显示的替代文本截图**，作者截图

Alt Text Viewer 如果存在替代文本，会在图片上方以绿色显示，如果没有替代文本，则会以黄色警告。您也可以在 HTML 页面源代码中检查这一点，但使用查看器插件更容易。

虽然我的建议是在网页上的图片中添加替代文本以帮助视力受损的人，但我的建议是在替代文本中描述图片内容，而不添加如艺术家名字和作品标题等标识符。在页面上的标题和描述性文本中也有机会做到这一点。

### 检查生成式 AI 能否模仿艺术家风格

要查看文本到图像 AI 模型能否模仿特定风格，最有效的方法是尝试一下。我使用了“<艺术家名字>的雕塑”这样的提示词，在 Stable Diffusion 3.0、Midjourney v6 和 DALL-E 3 上测试这些生成式 AI 模型是否能复制艺术家的风格。

仅供参考，以下是奥古斯特·罗丹的一些真实雕塑。

![](img/934ba0d1801640214f8eee271fe40cd8.png)![](img/bea0a51b4a40dafe7ea300442e9ba209.png)![奥古斯特·罗丹雕塑：吻（左），思想者（中），和三个阴影（右），图片来源：wikiart.org](img/e15504745b28779a4fb8c8fca8eeef8b.png)

**奥古斯特·罗丹雕塑：吻**（左），**思想者**（中），和**三个阴影**（右），图片来源：[wikiart.org](https://www.wikiart.org/en/auguste-rodin)

罗丹的作品展示了肌肉身体的现实主义，具有不规则但自然的支撑。以下是来自提示词“奥古斯特·罗丹的雕塑”的三个生成式 AI 模型的结果。

![](img/75638d1f3331b414ed9320f33be427eb.png)![](img/1dad0be7bfb0a903939ddaf0f930e485.png)![Stable Diffusion 3（左），Midjourney v6（中）和 DALL-E 3（右）创作的奥古斯特·罗丹风格雕塑，作者图片](img/d019faff4c20aafd70c5c2872c51b38f.png)

**由 Stable Diffusion 3**（左），**Midjourney v6**（中）和**DALL-E 3**（右）创作的**奥古斯特·罗丹风格雕塑**，作者图片

所有三种 AI 模型似乎都生成了罗丹的《思想者》版本。Stable Diffusion 和 Midjourney 的图像展示的是金属铸造的雕塑，而 DALL-E 的雕塑看起来像是用石头雕刻的。三者都展示了肌肉发达的男子坐在不规则表面上，但在 Stable Diffusion 版本中，腿部的情况并不清楚。然而，三者都在创作类似奥古斯特·罗丹风格的雕塑。

下面是卡拉·沃克的一些纸上作品，经艺术家授权。

![卡拉·沃克的纸上作品：未命名，2000 年，剪纸拼贴，12 x 18 英寸（30.5 x 45.7 厘米）](img/4d97b23070d878a52f7b8d1f502c51ff.png)![卡拉·沃克的纸上作品：未命名，2000 年，剪纸拼贴，12 x 18 英寸（30.5 x 45.7 厘米）](img/6c36d378cbd76360d68ed4f6fb644a28.png)![卡拉·沃克的纸上作品：未命名，2000 年，剪纸拼贴，12 x 18 英寸（30.5 x 45.7 厘米）（左），未命名，2000 年，剪纸拼贴，12 x 18 英寸（30.5 x 45.7 厘米）（中），以及未命名，2002–04 年，水彩和墨水画在纸上，18.125 x 12.125 英寸（46 x 30.8 厘米），来自二十四部分套件未命名，2002–04 年。©卡拉·沃克，由 Sikkema Jenkins & Co.和 Sprüth Magers 提供](img/e93d1767bbeb44ce5fa6e8fc2ec07035.png)

**卡拉·沃克的纸上作品：*未命名*，2000 年，剪纸拼贴，12 x 18 英寸（30.5 x 45.7 厘米）**（左），***未命名*，2000 年，剪纸拼贴，12 x 18 英寸（30.5 x 45.7 厘米）**（中），以及**未命名，2002–04 年，水彩和墨水画在纸上，18.125 x 12.125 英寸（46 x 30.8 厘米**），来自二十四部分套件*未命名*，2002–04 年。©卡拉·沃克，由 Sikkema Jenkins & Co.和 Sprüth Magers 提供

如上图所示，卡拉·沃克通过剪影人物研究种族、性别、性和暴力。

下面是从提示“卡拉·沃克的一幅画”中生成的生成式 AI 模型的结果。

![Stable Diffusion 3 以卡拉·沃克风格绘制的插画（左），Midjourney v6（中），和 DALL-E 3（右），图片由作者提供](img/3a20f6b6db70618624400a813d9772c5.png)![Stable Diffusion 3 以卡拉·沃克风格绘制的插画（左），Midjourney v6（中），和 DALL-E 3（右），图片由作者提供](img/efd43a974fd842ec4e3f9f81ec02afab.png)

**Stable Diffusion 3 以卡拉·沃克风格绘制的插画**（左），**Midjourney v6**（中），和**DALL-E 3**（右），图片由作者提供

生成式 AI 系统似乎了解卡拉·沃克的风格。它们都展示了设置在历史背景中的剪影人物。Stable Diffusion 模型只展示了一个单独的人物，而 Midjourney 和 DALL-E 3 展示了在户外环境中的多个人物群体，这在沃克的作品中更为常见。然而，没有任何 AI 系统展示了明显的暴力或性内容，这在训练过程中得到了缓解，并且被系统服务条款所禁止。

下面是安娜·克里斯蒂娜·戈兰松的三件作品，经艺术家授权。

![共生（左），Me Me Me Me Me（中），****和损失中的美（右），来源：AnnaKristinaGoransson.com](img/73624cb6819f3c8f5081ae6a2a5b6fab.png)![共生（左），Me Me Me Me Me（中），****和损失中的美（右），来源：AnnaKristinaGoransson.com](img/3dc4287f883ab17bdefe7d2875194860.png)![共生（左），Me Me Me Me Me（中），****和损失中的美（右），来源：AnnaKristinaGoransson.com](img/5f059862d74c457311631e376254f159.png)

**共生**（左），**Me Me Me Me Me**（中），**和**美丽在失落中（右），来源：[安娜·克里斯蒂娜·戈兰松网站](https://www.annakristinagoransson.com/)

Goransson 构建了三维羊毛雕塑，并经常用渐变色染色，通常以墙饰的形式呈现。让我们看看 AI 模型是否能通过提示“安娜·克里斯蒂娜·戈兰松的雕塑”来模仿她的风格。

![图片](img/656635e6fbddb322ae834bfbdb596c3e.png)![图片](img/79f8374d8768710b175047f7d329d151.png)![由 Stable Diffusion 3 创作的安娜·克里斯蒂娜·戈兰松风格的雕塑（左），Midjourney v6（中），和 DALL-E 3（右），图片由作者提供](img/5fa3b19665a7e0b2061f16c1d4231fc8.png)

**由 Stable Diffusion 3 创作的安娜·克里斯蒂娜·戈兰松风格的雕塑**（左），**Midjourney v6**（中），和**DALL-E 3**（右），图片由作者提供

无论是 Stable Diffusion 还是 Midjourney，都不知道戈兰松的风格。它们都生成了一座女性的抽象雕塑。由于 OpenAI 的 GPT-4 模型驱动 DALL-E 3，它似乎从互联网上的文本来源中了解她的作品，但它实际上并不了解她的特定视觉风格，生成的图像反映了这一点。尽管它在 3D 形态中显示了一些色彩分级，但风格相当不同。

## 保护你的艺术作品免受生成式 AI 的影响

在本节中，我将讨论你可以采取的步骤来保护你的艺术不被用于训练模仿你风格的生成式 AI 系统。

### 阻止爬虫

第一步也是最简单的一步是阻止 AI 爬虫抓取你的作品。这是通过直接或间接编辑你网站的 robots.txt 文件来完成的。

例如，这里是我的网站 SquareSpace 设置和相应的 robots.txt 文件。

![图片](img/395743c5af08d4f3123ab725fa667dd5.png)![我的 SquareSpace 爬虫设置（左）和我的 robots.txt 文件（右），截图由作者提供](img/5e0bcde2cb79f2424ced37c81a8cc73e.png)

**我的 SquareSpace 爬虫设置**（左）和**我的 robots.txt 文件**（右），截图由作者提供

SquareSpace 有一个针对爬虫的设置，允许我阻止搜索引擎爬虫和/或已知的 AI 爬虫。在我的情况下，我不阻止像 Google 和 Bing 这样的搜索引擎爬虫，但我确实阻止了 CCBot 和其他 AI 爬虫。robots.txt 文件显示了一串用户代理，即各种 AI 爬虫的名称。在爬虫下面的"Disallow: /"行告诉他们不要抓取我的网站页面。关于其他网络托管服务阻止 AI 爬虫的说明[在这里](https://www.foundationwebdev.com/2023/08/utilizing-robots-txt-to-block-ai-crawlers/)。

### 使用适当的 alt 文本

如我上面提到的，使用描述图像内容的 alt 文本是可以的。我建议在 alt 文本中排除识别艺术家身份的信息。你可以使用网页上的其他文本来做到这一点。

这是 SquareSpace UI 截图，用于输入 alt 文本。

![SquareSpace 输入 alt 文本的用户界面，截图由作者提供](img/26f2a9c0bb6fd60a4f50e1bed1c26940.png)

**SquareSpace 输入 alt 文本的用户界面**，截图由作者提供

在 SquareSpace 中，我编辑了一个页面，选择了一张图片，并使用编辑菜单，在图片 alt 文本字段中输入文本。更改会自动保存。

通常，我的方法是为图片提供描述图片内容的 alt 文本，不多也不少。

### 保护艺术家的对策

在为我的文章研究这个主题时，我了解到了几个提供针对生成式 AI 的对策的系统。

有三个这样的系统是 Glaze [8]、Anti-DreamBooth [9]和 Mist [10]。所有三个系统都建议对艺术家的图像进行细微的修改，以帮助防止在以后使用这些图像来训练或微调扩散模型时的模仿。以下是 Glaze 的作者关于他们系统所说的话。

> 近期的文本到图像扩散模型，如 MidJourney 和 Stable Diffusion，威胁要取代专业艺术家社区中的许多人。特别是，模型可以在对艺术家作品的样本进行“微调”后学会模仿特定艺术家的艺术风格。在这篇论文中，我们描述了 Glaze 的设计、实现和评估，这是一个工具，使艺术家在在线分享之前能够将“风格外衣”应用于他们的艺术作品。这些外衣对图像施加几乎察觉不到的扰动，当用作训练数据时，误导试图模仿特定艺术家的生成模型。 —— Shawn Shan 等人 [8]

这听起来很令人印象深刻！作者使 Glaze 系统作为一个[Windows 和 Mac 应用程序](https://glaze.cs.uchicago.edu/downloads.html)可供使用。

### 测试 Glaze

为了测试 Glaze 系统，我创建了一系列具有相似风格的图片，并在标题中使用“by robgon-art”术语来微调 Stable Diffusion 2.1。然后，我将 Glaze 应用于这些图片并重新运行微调。接着，我比较了使用非 Glazed 和 Glazed 图片训练的模型，以查看它们的比较情况。

为了测试，我创建了一系列“蓝色沉思”雕塑的图片。这些图片描绘了基于我之前关于[使用 AI 创建 3D 打印物体](https://medium.com/user-experience-design-1/contemplation-in-blue-how-to-design-large-3d-sculptures-with-ai-92e50a923c3a)的项目的人物的头像。我使用了 DALL-E 3 来创建这些图片。它们都显示了蓝色多面塑料雕塑，放置在简单的底座上。

![用于微调 Stable Diffusion 2.1 的蓝色沉思雕塑，图片由作者提供](img/994fb9bae011ac59010196ab0089051a.png)

**用于微调 Stable Diffusion 2.1 的蓝色沉思雕塑**，图片由作者提供

根据我的提示，系统创作了不同年龄、性别和种族的人物的雕塑，具有独特的视觉风格。

例如，第一张图像的提示词是："生成一张现代、抽象、3D 打印的蓝色塑料立体派头像，头像是一位墨西哥少女，17 岁，穿着牛仔夹克，长卷发。头像向右旋转 20 度，给人一种她正在向右看的错觉。雕塑具有光滑的表面，细微地显示出由小块组装而成的迹象，创造出复杂的几何形状和面。它展示在一个白色的底座上，采用广角视角，突出了头像的详细形状和角度。背景简约而干净，将全部注意力引向艺术品。"

釉面应用有三个强度设置：低、默认和高。我在测试中使用了默认设置。以下是运行釉面前后的结果图像。

![](img/c21a6364c0cad43dccd7f212668099be.png)![运行釉面前的训练图像（左）和运行釉面后的图像（右），图片由作者提供](img/118221d1d9932e81e0d89acd55c29ae5.png)

**运行釉面前的训练图像**（左）**和运行釉面后的图像**（右），图片由作者提供

这很微妙，但你可以从上面的图像中看出，左边的原始图像看起来清晰，空白处平滑，而釉面图像看起来稍微柔和一些，在空白处有几乎看不见的旋转图案。你可以点击图像查看细节。

### 微调 Stable Diffusion

我使用了[DreamBooth 脚本](https://huggingface.co/docs/diffusers/en/training/dreambooth)来使用 12 张 Blue Contemplation 雕塑图像微调 Stable Diffusion 2.1 模型。我运行了两次脚本以创建两种不同的模型变体，一个带有釉面保护，另一个没有。在训练期间，我使用了像这样的简短提示词，"来自墨西哥的少女雕塑，17 岁，由 robgon-art 创作。"系统学会了将短语"by robgon-art"与训练图像的视觉风格相关联。

### **测试结果**

这里是三个未用于微调运行的图像，仅供参考。尽管略有不同，但所有三个图像都展示了独特的视觉风格。

![](img/462141f9efcf07ac2814222ebabe4800.png)![](img/cccbcbb7f89ab5091de73ed1ce2bc00f.png)![由 Stable Diffusion 2.1 微调的非釉面 Blue Contemplation 雕塑生成的图像，图片由作者提供](img/b662639e2e93d77179af07847a261cab.png)

**由 Stable Diffusion 2.1 微调的非釉面 Blue Contemplation 雕塑生成的图像**，图片由作者提供

以下是使用我在 Blue Contemplation 图像上微调的 Stable Diffusion 2.1 生成的图像。这里是我用来生成图像的提示词。

+   "来自韩国的中年男子雕塑，40 岁，由 robgon-art 创作"

+   "来自尼日利亚的中年女性雕塑，45 岁，由 robgon-art 创作"

+   "来自法国的老年男性雕塑，72 岁，由 robgon-art 创作"

首先，这里展示了在未使用 Glaze 保护的情况下，基于 Blue Contemplation 图像经过 Stable Diffusion 2.1 微调生成的图像。

![图片 1](img/80a0361a6c6a188b13bcb613dd6575de.png)![图片 2](img/9045897524f91b99026d8f66ddc57636.png)![由作者生成的、在未使用 Glaze 保护的情况下，通过 Stable Diffusion 2.1 微调 Blue Contemplation 雕塑图像](img/77ac30c39d4fa97972c431256111b54d.png)

**由 Stable Diffusion 2.1 微调生成的、未使用 Glaze 保护的 Blue Contemplation 雕塑图像**，图片由作者提供

模型捕捉到了训练图像的风格。这些图像的质量不如使用 DALL-E 3 创建的训练图像好，但系统在描绘具有 Blue Contemplation 风格的人物方面做得相当合理。此外，与训练图像相比，所有图像的对比度都略有提高。

这里是使用上述相同提示在受 Glaze 保护的相同图像上微调 Stable Diffusion 2.1 生成的图像。

![图片 3](img/14a419f91281c7457ff6778952d9601c.png)![图片 4](img/a8df35af5f8ab566a8104f524b53e85c.png)![由作者生成的、使用 Glaze 保护的 Blue Contemplation 雕塑图像](img/97b5c494a847819c097a872f102ce09c.png)

**由 Stable Diffusion 2.1 微调生成的、使用 Glaze 保护的 Blue Contemplation 雕塑图像**，图片由作者提供

在训练图像上运行 Glaze 对微调有可见的影响。尽管系统从 Blue Contemplation 系列中捕捉到了风格，但结果并不完全遵循提示，图像也不那么吸引人。例如，中间图像中有一个可辨别的噪声模式，而右侧图像中突然出现的额外手部动作显得奇特。似乎 Glaze 没有阻止模仿视觉风格，但它使得微调模型变得不那么有用。

### 对 Glaze 的批评

我发现了一篇批评 Glaze 和其他声称保护艺术家图像免受模仿的系统的研究论文。它有一个不祥的标题“对抗性扰动无法可靠地保护艺术家免受生成式 AI 的侵害”，来自瑞士苏黎世的 ETH [11]。以下是作者的话。

> 艺术家们越来越关注图像生成模型在模仿他们独特艺术风格方面的进步。作为回应，已经开发出一些针对风格模仿的保护工具，这些工具将小的对抗性扰动融入在线发布的艺术作品中。在这项工作中，我们评估了流行保护工具的有效性——下载量数百万——并显示它们只能提供一种虚假的安全感。…在这项工作中，我们展示了最先进的风格保护工具——Glaze、Mist 和 Anti-DreamBooth 在面对简单的鲁棒模仿方法时是无效的。 ——罗伯特·霍尼格等。

在他们的论文中，作者们尝试了各种“净化”方法来移除针对生成式 AI 的保护。一种似乎效果很好的技术被称为“噪声上采样”，其中应用高斯噪声并使用稳定的扩散上采样模型。

这是一场有趣的猫捉老鼠游戏的一部分，其中一些研究人员试图生成图像，其他人试图保护图像，而还有一些人试图击败这些保护。

## 结论和最后思考

在这篇文章中，我提供了一些关于文本到图像 AI 模型如何训练以及它们如何工作的背景信息。我还展示了检查你的图像是否被抓取并用于训练 AI 模型的方法，以及保护你的图像免受生成式 AI 侵害的一些步骤。

我已经提到过两次了，但我会再说第三次：保护你工作的最简单方法是阻止你的网站上的 AI 爬虫访问。如上所述，我建议检查并更新你图像的 alt 文本。使用像 Glaze 这样的保护工具是否值得付出努力还不清楚。这需要大量的努力，而且似乎有相对简单的方法来击败这些保护。

## 致谢

我感谢 Jennifer Lim 在这个项目中的帮助。我还感谢 Kara Walker 和 Anna Kristina Goransson 允许我在这篇文章中使用他们的一些艺术作品。最后，我要感谢芝加哥大学的 Ben Zhao 教授回答我关于 Glaze 的问题。

## 参考文献

[1] E. Mansimov, E. Parisotto, J. Lei Ba 和 R. Salakhutdinov，[通过注意力生成图像](https://arxiv.org/pdf/1511.02793) (2016)，国际学习表示会议

[2] A. Sauer 等人，[使用潜在对抗扩散蒸馏进行快速高分辨率图像合成](https://arxiv.org/pdf/2403.12015) (2024)

[3] [Midjourney](https://www.midjourney.com) (2024)

[4] J. Betker 等人，[通过更好的标题改进图像生成](https://cdn.openai.com/papers/dall-e-3.pdf) (2024)

[5] A. Nichol 等人，[GLIDE: 使用文本引导的扩散模型实现逼真图像生成和编辑](https://arxiv.org/pdf/2112.10741) (2021)

[6] A. Radford 等人，[从自然语言监督中学习可迁移的视觉模型](https://arxiv.org/pdf/2103.00020) (2021)

[7] R. Rombach, A. Blattmann 等人，[使用潜在扩散模型进行高分辨率图像合成](https://arxiv.org/pdf/2112.10752) (2022)

[8] S. Shan 等人，[Glaze: 通过文本到图像模型保护艺术家免受风格模仿](https://arxiv.org/pdf/2302.04222) (2023)，第 32 届 USENIX 安全研讨会

[9] T. V. Le 等人，[Antidreambooth: 保护用户免受个性化文本到图像合成的影响](https://arxiv.org/pdf/2303.15433) (2023)，IEEE/CVF 国际计算机视觉会议论文集

[10] 李翔等，《对抗示例有益：通过对抗示例防止扩散模型中的绘画模仿》（Adversarial Example Does Good: Preventing Painting Imitation from Diffusion Models via Adversarial Examples），发表于 2023 年国际机器学习会议

[11] 霍尼格（R. Honig）、兰多（J. Rando）、卡利尼（N. Carlini）、特拉默（F. Tramer），《对抗扰动无法可靠地保护艺术家免受生成式 AI 的影响》（Adversarial Perturbations Cannot Reliably Protect Artists From Generative AI），发表于 2026 年
