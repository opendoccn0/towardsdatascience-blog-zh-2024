# 为什么（以及如何）作为数据科学家学习网页开发

> 原文：[`towardsdatascience.com/why-and-how-i-learned-web-development-as-a-data-scientist-ece60064675c`](https://towardsdatascience.com/why-and-how-i-learned-web-development-as-a-data-scientist-ece60064675c)

几个月前，我遇到了一个在苹果公司从事市场营销工作的人。当我告诉他我是数据科学家时，他的回应让我感到惊讶。

“哦，所以你做的是后端？”

这个回应让我感到意外，因为我从未真正想过我的工作只是“后端”。在数据科学/人工智能炒作泡沫中，我们习惯于将人工智能视为*我们时代*的标志性技术；有点像其他科技“太阳系”围绕其旋转的东西。

我的友人——让我们称他为哥白尼——提醒我，对于那些身处炒作泡沫之外的人来说，人工智能只是拼图中的一块，而不是宇宙的中心。这激发了我对尝试了解更多关于科技“太阳系”中其他“行星”的好奇心，我最终决定学习网页开发，原因有以下四点：

+   **创业潜力**——我希望能够从头到尾构建完整的产品和应用，这样当我有一个产品/软件即服务(SaaS)的想法时，我就可以自己免费构建

+   **机器学习工程**——一个停留在 Jupyter Notebook 中的机器学习模型对任何人都没有价值。正因为如此，机器学习工程现在是数据科学中最热门的领域之一，我希望学习能够帮助我进入这个领域的技能。网页开发在这方面有很大帮助，因为它教你如何创建 API 和将模型投入生产，以便人们能够真正与之互动

+   **给利益相关者留下深刻印象**——即使是对于数据狂热者（更不用说对商业不感兴趣的利益相关者了！）来说，对 BigQuery 表和.py 文件感到兴奋也是很难的。我想通过构建可视化用户界面来*展示*我的模型是如何工作的，让人们能够真正与之互动，而网页开发可以帮助你做到这一点

+   **技能堆叠**——世界上有很多出色的数据科学家，同样也有很多出色的网页开发者。能够两者兼备的人并不多，这使得这个领域变得罕见且有价值。对于像我这样希望成为“万事通”而精通“一”的人来说，这极具吸引力

如果这些愿望与你产生共鸣，我强烈推荐你学习网页开发。

如果你需要一点鼓励：我大约四个月前开始在每周的几个晚上学习网页开发，两个月后我发布了我的第一个生产网站[theSQLgym.com](https://the-sql-gym.com/)。我的观点是：你真的可以在短时间内取得很大的进步！

## 如何作为数据科学家学习网页开发

![图片由 Nick Seagrave 在 Unsplash 提供](img/ef5225c5019788aaf06d8c5399b66a5f.png)

图片由[Nick Seagrave](https://unsplash.com/@seagrave)在[Unsplash](https://unsplash.com/photos/woman-in-black-sunglasses-and-white-shirt-1tpLdmxki-c)提供

## 小贴士#1：去哈佛大学

我最推荐的第一件事是观看[哈佛 CS50 的 Python 和 JavaScriptWeb 编程](https://www.youtube.com/watch?v=vzGllw18DkA)，这门课程可以在 freeCodeCamp 的 YouTube 频道上免费观看。这是一门完整的、14 小时长的大学水平课程，它将介绍你进行 Web 开发所需的所有关键内容。（注意：该课程假设你有一定的 Python 知识基础。如果你之前没有编码过，你可能首先想看看 CS50x——哈佛的面向初学者的“编程入门”课程）。

我为什么推荐这门特定的课程呢？首先，因为它免费。其次，因为它来自哈佛！第三，因为它教你如何使用 Python 进行 Web 开发，这是一种许多数据科学家已经掌握的技能。许多其他 Web 开发课程都是从 JavaScript 或 PHP 开始的；这些语言在数据科学家中并不常见。如果你想快速上手，学习你已知的语言进行 Web 开发会更好。而且不要认为这是“较差”的 Web 开发方式——世界上许多最大的网站（Instagram、Spotify、YouTube）都是基于 Python 构建的。

我推荐这门课程的第三个原因是它为你提供了对 Web 开发**整体**的良好概述。在我找到这门特定的课程之前，我尝试过一些其他的课程，但它们都过于狭窄。它们会教我关于一个特定的框架或技术，但不会给我提供 Web 开发整体的大局观，这对于初学者来说至关重要。

最后一个小贴士——课程进展得相当快，尤其是在开始时的 HTML 和 CSS 部分。当你到达这个课程部分的结尾时，我建议暂停一下，并在 freeCodeCamp 的“响应式 Web 设计”课程中做一些 HTML 练习，以巩固你的理解。

## 小贴士#2：学习 HTML、CSS 和 Django。仅此而已

你只需要三种语言就可以编写一个网站：HTML、CSS 和 Django。HTML 是最简单的（你可以在大约 1 天内学会全部内容），而且有很多优秀的资源，包括我提到的 freeCodeCamp 课程和经典的[W3Schools 教程](https://www.w3schools.com/html/)。

> *纯粹主义者会因为我把 HTML 和 CSS 称为“语言”而把我逐出教门。我为了你们这些家伙做的事情！

CSS 稍微有点复杂，但如果你花时间通过 freeCodeCamp 的资源学习，并在遇到困难时询问 ChatGPT（我保证你会遇到困难——尝试“居中 div”你就会明白我的意思了）。

至于 Django——嗯，Django 很棒。它是一个用于 Web 开发的 Python 框架，当我读到它的[署名](https://www.djangoproject.com/)时，我就被它说服了：

> Django——为有截止日期的完美主义者提供的 Web 框架。

"那是我！"我感到[@ed](https://www.merriam-webster.com/dictionary/%40#:~:text=variants%20or%20less%20commonly%20at,claim%20or%20opinion%20of%)。

如果你试图在全职工作的同时学习网页开发（就像我一样），你没有无限的时间来学习复杂的新框架。Django 使事情变得简单，并有一个“电池包含”的哲学，这意味着它几乎拥有构建完整网站所需的一切。我非常喜欢 Real Python 的[如何使用 Django 从头开始构建博客](https://realpython.com/build-a-blog-from-scratch-django/)教程。

## 小贴士#3：构建你真正想要构建的东西

如果你试图“为了乐趣”学习网页开发，你很快就会放弃。作为一个初学者，从零开始到完全功能的网站可能需要 20-50 小时，所以你需要比“乐趣”更好的东西来激励你。

相反，试着想象一下你想要构建的网站。这可能是一个个人博客、一个无麸质食谱网站，或者一个像 PDF.ai 那样的 LLM 聊天机器人风格的网站。对我来说，是“一个让人们练习 SQL 问题的简单网站”。如果你想不出任何想法，可以浏览 Product Hunt 或 1000Tools 上的产品，找到一个看起来不太复杂的网站，并尝试构建一个更好的版本。没有什么比构建一个真实且有用的东西更令人满意了！

## 小贴士#4：尽快进行生产化。我喜欢 Heroku、GoDaddy 和 CloudFlare

一个网站直到它对人们可用之前都没有价值。为了将其上线，你需要 4 样东西：

+   一个服务器（一台可以“服务”你网站通过互联网的远程计算机）

+   一个数据库（用于存储你的网站页面和数据，包括用户登录、博客文章等）

+   一个域名（[www.yourwebsite.com](http://www.yourwebsite.com)这样的东西）

+   一个网站管理工具（用于配置你网站的 DNS 并确保[www.yourwebsite.com](http://www.yourwebsite.com)指向你的服务器/数据库）

我不会撒谎——设置这些事情并不有趣。你希望这尽可能少花时间。

个人来说，我喜欢使用 Heroku 作为服务器和数据库，因为它非常用户友好，非常适合初学者。我推荐 RealPython 的[在 Heroku 上托管 Django 项目](https://realpython.com/django-hosting-on-heroku/)指南。

对于域名，我会选择像 GoDaddy 或 CloudFlare 这样的知名域名销售商。我犯了一个错误，通过 FastHosts.com 购买了第一个域名；他们的客户服务无法联系，网站也非常有 bug。CloudFlare 很棒，因为它有一个慷慨的免费层和一个用户友好的界面。

## 就这些！

感谢阅读。我希望你觉得这很有帮助，并且可以自由地在我的[Twitter](https://twitter.com/matt_chapma)或[LinkedIn](https://www.linkedin.com/in/matt-chapman-ba8488118/)上与我联系！ 🙂

## 还有一件事

我写了一个免费的通讯简报，名为[AI in Five](https://aiinfive.substack.com/)，每周分享 5 个要点，包括最新的 AI 新闻、编码技巧和数据分析师/分析师的职业故事。[在此订阅](https://aiinfive.substack.com/)，如果这符合你的口味！
