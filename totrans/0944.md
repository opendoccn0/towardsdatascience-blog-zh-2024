# 重建让我获得数据科学家工作的投资组合

> 原文：[`towardsdatascience.com/rebuilding-the-portfolio-that-got-me-a-data-scientist-job-0bcdaf391915`](https://towardsdatascience.com/rebuilding-the-portfolio-that-got-me-a-data-scientist-job-0bcdaf391915)

重建让我获得数据科学家工作的投资组合

![David Pisnoy 在 Unsplash 上的图片](img/c1c2b800b80fa57c8eb94a4855dee26c.png)

图片由 [David Pisnoy](https://unsplash.com/@davidpisnoy) 在 [Unsplash](https://unsplash.com/photos/four-orange-green-blue-and-red-paint-rollers-46juD4zY1XA) 提供

如果您是数据科学家或数据科学家候选人，保持在线投资组合是向潜在雇主展示您技能的绝佳方式。

我在 2022 年 8 月使用一个免费的 GitHub Pages 网站和由 Ivanna Kacevica 编写的优秀[指南](https://medium.com/@evanca/set-up-your-portfolio-website-in-less-than-10-minutes-with-github-pages-d0efa8ff56fd)制作了我的第一个投资组合。这个投资组合帮助我阐明我的技能，并让我获得了第一份数据科学家工作，出乎意料地在我撰写关于它的病毒性 TDS 故事《The Portfolio That Got Me a Data Scientist Job》时，给了我“15 分钟的名气”。

现在，1.5 年后，我正在拆毁让我获得第一份数据科学家工作的投资组合，并从头开始重建。

在这篇文章中，我将解释原因。

我将向您展示我是如何构建新的投资组合的，并分享我制作的模板，您可以用它来在 30-40 分钟内创建自己的数据/分析/人工智能投资组合。

# 为什么“修复”已经有效的东西呢？（我的旧投资组合）

让我先说，我仍然喜欢我的旧投资组合。

它简单直接，我认为它很好地展示了我的项目，而没有让读者感到厌烦。

这种简洁性很重要，因为招聘人员可能只会在您的投资组合上花 30 秒钟（如果那样的话！），您不希望他们感到无聊或在他们到达结尾之前就停止阅读。正如我之前所说的：

> 您的投资组合的目的是让您有机会进入，而不是直接获得工作。您永远不可能仅仅凭借您的投资组合获得工作机会。现实是，即使招聘人员喜欢您的投资组合，您仍然需要通过他们的面试和评估。投资组合的目的只是提供一个关于您技能的快速概览，并展示您能做什么。

回到 2022 年 8 月，我对我的投资组合感到满意。以下是旧投资组合的截图，供您自己判断：

![我的旧投资组合：https://mattschapman.github.io/。图片来源：作者本人。](img/e603ac20cabdb9c6ede45e40f9ebe8c6.png)

我旧的投资组合：[`mattschapman.github.io/`](https://mattschapman.github.io/)。图片来源：作者本人。

看起来不错，不是吗？至少我是这么想的！

话虽如此，我对它还有一些不喜欢的地方：

+   这个设计看起来有点基础/过时

+   它太侧重于项目，并且不足以展示我的专业经验和资质

+   网址有点烦人（mattschapman.github.io）

+   有我的一张奇怪的照片

+   没有任何链接到我的其他网站（例如，GitHub、Medium、Substack）

在当时，这些事情并没有困扰我。但现在，我在职业生涯中已经前进了 1.5 年，感觉是时候进行一次更新了。

## 2024 年作品集需要什么？

这里是我为新作品集设定的标准：

+   **一个光滑且专业的外观设计** – 你的作品集是招聘人员对你第一印象的来源。我想留下一个好印象，并让它感觉更像是“2024 年”而不是“2016 年”（我旧作品集中使用的主题发布年份）。

+   **一个更好的网址** – mattschapman.github.io 还可以，但我想要一个更短且不那么“技术性”的网址（在我旧的作品集中，我天真地认为所有招聘人员都知道“GitHub”是什么。我错了）

+   **更多关于资质和工作经验的细节** – 我的第一份作品集有很多关于我的项目的细节，但关于我的资质和工作经验的细节几乎没有。当时（我经验较少时）这还可以，但现在我进步了一些，我渴望突出这些其他卖点

+   **免费** – 我喜欢我的旧作品集可以免费托管在 GitHub Pages 上，我想再次找到这样的解决方案（也就是说，我不想每个月支付£££来保持我的网站在线）

## 为什么我选择自己编写

在网上摸索了一段时间后，我决定自己从头开始编写我的新作品集。这样做有两个原因：

1.  我找不到一个我喜欢的现有设计。我找到的大多数模板看起来有点不专业（例如，制作人度假时摆拍的巨大照片）或者过于适合艺术/设计作品集（例如，破碎咖啡杯和印象派绘画的巨大艺术照片）。其中很多也过于复杂（例如，多页和类似博客的部分，使得导航复杂）

1.  我认为编写自己的作品集是提高/练习我的网页开发技能的好方法

那些阅读过我之前关于[JavaScript](https://medium.com/towards-data-science/why-im-learning-javascript-as-a-data-scientist-e2b87bcdac03)和[网页开发](https://medium.com/towards-data-science/why-and-how-i-learned-web-development-as-a-data-scientist-ece60064675c)文章的人会知道，我正在尝试构建与数据科学家所需的核心技能互补的辅助技能。这是我的更广泛使命的一部分，即进行技能堆叠，并在我的数据科学职业生涯中开辟一个独特的领域，我认为构建一个新的作品集是练习这一点的不错方式。我的朋友 Egor Howell 在他的最新[Substack](https://newsletter.egorhowell.com/p/skill-stacking)帖子中很好地阐述了“技能堆叠”的概念。

> **请注意**：我想强调，你不需要知道 JavaScript 或网页开发才能成为一名数据科学家。我之所以投资这些技能，更多是出于好奇心和个人发展。如果你是初学者，请将时间投入到学习 Python 和 SQL 上——这些是数据科学所需的主要技能！

## 我的新的作品集

这是结果：[mattchapman.co](https://mattchapman.co/)。你可以判断我是否勾选了那些方框！

这里是桌面视图...

![图片由作者提供](img/cd3eb22e22f887f8ad8185d0cf14ddde.png)

图片由作者提供

…这里是平板电脑视图：

![图片由作者提供](img/63f1125e9a53afb461038b1e124e0949.png)

图片由作者提供

我还添加了模态窗口，当点击时可以显示每个项目的更多信息。我认为这是一种很好的方式，确保读者如果想要了解更多关于每个项目的信息，可以轻松获取，而无需强迫他们阅读任何冗长的段落：

![图片由作者提供](img/a155a7ba6697f8fb36a6f52f11dde9fb.png)

图片由作者提供

现在，我将简单谈谈我是如何构建它的，并展示你如何使用相同的方法来制作你的作品集。

## 设计：Figma

在编写网站代码之前，你需要设计它。

我使用 Figma 来完成这项工作，因为它（a）是免费的，并且（b）它是一个简单的拖放工具，非常易于使用。

使用 Figma，我制作了三个线框图，展示了网站在笔记本电脑（大屏幕）、平板电脑（中等屏幕）和手机（小屏幕）上的外观：

![图片由作者提供](img/d25596fdc90b0c6f1edc685e981771aa.png)

图片由作者提供

对于设计灵感，我在 Dribbble.com 上寻找，并搜索了诸如“技术作品集”和“如何让白色不那么无聊”等内容。我选择了黑白配色方案，因为我喜欢像 apple.com 和 notion.so 这样的网站所呈现的极简风格，并在“项目”卡片上使用了鲜艳的颜色来吸引用户的注意，使页面更加生动。

除了指向我的 LinkedIn 和 GitHub 的“正式”链接外，我还添加了一个指向我的 Duolingo 个人资料的链接，因为我——我毫不掩饰地说——我连续 536 天的学习记录是 2024 年我最引以为豪的成就，我认为这给我的作品集增添了一丝独特的个人风格。

## 代码：React 和 TailwindCSS

这是最棘手的部分。

我以前用 Bootstrap 设计了网站的界面，但互联网让我感到 FOMO（恐惧错过），所以我决定咬紧牙关学习 TailwindCSS 来完成这个项目。现在我已经学会了 Tailwind，我可以告诉你，Tailwind 和 Bootstrap 并没有 *那么* 不同，但我使用过两者，我更喜欢 TailwindCSS 的默认样式（它们看起来更现代）。

为了最小化代码中的重复，我构建了许多 React 组件（例如，“经验”部分中的每个“卡片”都是一个 React 组件）。这可能听起来很复杂，但组件本质上只是一个可重用的代码块 – 类似于 Python 类或函数。

我还将所有“数据”（例如，每个项目、资格和经验的信息）抽象成一个 JSON 文件，以便在不接触代码本身的情况下轻松编辑内容。这意味着，如果有人想使用我的模板，他们不需要接触实际的代码；他们只需编辑这个单一的 JSON 文件，并根据他们的个人资料调整投资组合。

由于我在写数据科学出版物，我不会详细介绍前端代码，但如果您觉得这很有用，请在评论中告诉我，我将在未来写一个更深入的教程！我还推荐 Isaac Tham 的关于数据科学家网络开发的优秀文章：

> [**从数据科学家到 AI 开发者：2023 年构建生成式 AI 网络应用的教训**](https://towardsdatascience.com/from-data-scientist-to-ai-developer-lessons-building-an-generative-ai-web-app-in-2023-95959a00a474)

## 域名和托管：CloudFlare

如果您在网上搜索“域名和托管”，您会很快被选择压倒。有 GoDaddy、FastHost、NameCheap、GitHub Pages 以及无数其他选择。

对于我的第一个投资组合，我使用了 GitHub Pages，因为（a）它是免费的，并且（b）它很容易使用（它允许您从 GitHub 仓库自动部署）。

然而，如今，我目前的首选是 [CloudFlare Pages](https://pages.cloudflare.com/)。这是我在 mattchapman.co 上使用的。

与 GitHub Pages 类似，CloudFlare Pages 也是免费的，并允许您从 GitHub 仓库自动部署，但（在我看来）它比 GitHub Pages 有一些优势：

1.  **便捷性** – CloudFlare 是一个“一站式”平台 – 它在同一个地方为您提供域名、托管和数据分析。GitHub Pages 只提供托管；您需要使用其他服务（例如，Google Analytics、GoDaddy）来获取域名和分析。

1.  **速度** **和安全性** – CloudFlare 默认包含全球 CDN（这使得您的网站加载速度非常快）并包含一些针对 DDoS 攻击和机器人的防护措施，我认为这是一个很好的细节。

1.  **可扩展性** – CloudFlare 也让我感觉更有“可扩展性”，因为它允许您在一个地方管理许多网站。如果您未来构建更多网站，这可能对您有用；您将能够从 CloudFlare 控制台中管理它们。使用 GitHub Pages，您实际上不会得到太多的网站管理控制台。

这是我在 CloudFlare Pages 上设置我的网站的方式：

1.  创建免费账户（30 秒）

1.  购买域名（2 分钟，可选） – CloudFlare Pages 允许您以成本价购买域名（例如，我以大约 15 英镑的价格购买了 [mattchapman.co](https://mattchapman.co/)）

1.  [创建免费的 CloudFlare Pages 网站](https://pages.cloudflare.com/)（2 分钟）

1.  [将 Pages 网站链接到您的自定义域名](https://developers.cloudflare.com/pages/configuration/custom-domains/)（3 分钟，可选） – 如果您购买了域名，请将其设置为 Pages 网站的地址。注意：您不必链接到自定义域名；如果您选择不这样做，您的网站仍然可以在 .pages.dev 上在互联网上访问。

1.  将 Pages 网站链接到 GitHub 仓库（2 分钟） – 这是包含您的网站代码和资源的仓库（例如，图片、标志、图标）

然后，每次您将更新推送到 GitHub 仓库的主分支时，这些更改将自动应用到您的网站上，并在 yourwebsite.com 上可见！

**为了避免疑问，我不是本文中提到的任何网站（例如，CloudFlare、Figma 等）的联盟成员。我只是个粉丝！**

## 使用我的模板创建您自己的作品集

希望您觉得这个指南有用。

随意告诉我您对我的作品集的看法 – 我很乐意听听您如何让它变得更好的想法！

最后：如果您喜欢我的作品集并想使用这个模板创建自己的作品集，您可以在[这里](https://makepage.org/websites/personal-portfolio/)下载它。您将找到所有需要的代码/文件以及一个视频，我在视频中解释了如何自定义模板并在自定义域名（如 mattchapman.co）上启动它（我估计从开始到结束大约需要 30-40 分钟）。

感谢阅读。下次再见！
