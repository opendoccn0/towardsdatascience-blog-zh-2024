# Python Could Know Your Holidays No Matter Which Country You Live

> 原文：[`towardsdatascience.com/python-could-know-your-holidays-no-matter-which-country-you-live-ea0f9ce61719`](https://towardsdatascience.com/python-could-know-your-holidays-no-matter-which-country-you-live-ea0f9ce61719)

![Image by 12019 from Pixabay](img/77bd158304ed55e2723ef4160acd917a.png)

图片由 [12019](https://pixabay.com/users/12019-12019/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1993704) 来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1993704)

在我们的软件开发和数据分析工作中，我们喜欢那些可以精确建模的业务逻辑。然而，大多数时候我们都在处理一个由许多不遵循任何模式规则构成的现实世界。最好的例子之一就是公共假日。即使在各个国家的子单位中，假日也可能非常不同。如果我们的程序需要处理日期，那么我们几乎不可能绕过假日。

当然，最好的解决方案是在您的后端数据库中创建一个维度表，并每年更新它。然而，有时我们的程序需要处理大量不同的国家，或者如果您的应用程序范围较小，存储所有假日到后端数据库可能会有太多的开销。有时，我们的应用程序或数据分析环境甚至可能没有后端数据库。

在这种情况下，“假日”库可以成为我们的救命稻草。它包含了 141 个不同国家的所有假日。此外，许多内置的有用技巧使得它非常易于使用。让我在这篇文章中向您介绍这个令人惊叹的库。

## 1. 快速入门

![Image by นิธิ วีระสันติ from Pixabay](img/26e76d7ffefd37e1454d7075146f6dd3.png)

图片由 [นิธิ วีระสันติ](https://pixabay.com/users/veerasantinithi-6722948/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=2880261) 来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=2880261)

如同往常，我们将从安装库开始。正如“假日”库的名字很好地反映了其功能，我甚至可以记住它。

```py
$ pip install holidays
```

在我们能够使用它之前，让我们导入库。此外，由于我们将要处理日期，我们还需要导入 Python 内置的 DateTime 库。

```py
from datetime import date
import holidays
```

![图片](img/abe88cfd3896a70f55d3b5f56e0b5e51.png)

### 1.1 创建假日对象

作为任何用例的第一步，我们必须创建一个包含所有假日的对象。因为假日是依赖于国家的，它们需要用某些位置（如国家名称）进行初始化。

例如，如果我们想创建一个包含所有澳大利亚假日的对象，以下代码将完成这个任务。

```py
au_holidays = holidays.AU()

# is equivelant to

au_holidays = holidays.country_holidays('AU')
```

你可能对这个对象里有什么内容感到好奇。实际上，并没有多少魔法，这个对象的内容是一个字典。我们可以通过访问它的`items()`属性来检查这一点。

```py
au_holidays.items()
```

![图片](img/8e36497fec953665c4698ed21c52c183.png)

### 1.2 检查日期是否为假日

如上图所示，假日对象继承了 Python 字典。因此，如果我们想检查一个日期是否是假日，它将像将日期作为键一样简单，并检查键是否在字典中。

```py
date(2024, 1, 1) in au_holidays
```

![图片](img/f5d55eb34cbfe7b553cecb98663c673b.png)

如果我们检查的日期不是假日，当然，它会返回 false。

```py
date(2024, 1, 2) in au_holidays
```

![图片](img/f15b6bf60bc7c953f7c58c8bd403538b.png)

### 1.3 不同国家的假日

由于我们使用国家名称初始化了假日对象，该对象将自动包含该国家的假日。这里有一个简单的例子，使用 2024 年农历新年，也就是我现在写这篇文章的今天——2 月 10 日。

如果我们检查日期是否是澳大利亚的假日，当然，它不是。

```py
date(2024, 2, 10) in au_holidays
```

![图片](img/8bfdb02c75b42537206c104851c4b4d0.png)

然而，如果我们检查是否是中国假日，当然，答案是肯定的。

```py
date(2024, 2, 10) in holidays.CN()
```

![图片](img/2ee2884172931dcb6641bdc000c57262.png)

### 1.4 使用的一些灵活性

你可能会想，每次我们都要创建一个像这样 `date(2024, 1, 1)` 的 Python 日期对象，如果我们处理的是其他类型，如字符串，这会带来太多的开销。

别担心，我们也可以使用字符串。

```py
'2024-02-10' in holidays.CN()
```

![图片](img/fb78f4dbb7da4f345c0d0ca19176e4bb.png)

如果我们想检查日期的假日名称，我们也可以使用字符串。

```py
au_holidays.get('2024-12-26')
```

![图片](img/9f4a9396e0d75452a43c8c00fab3e167.png)

不满足于只使用字符串？如果你的项目处理 Unix 时间戳，你也可以直接使用它。

```py
# The timestamp below is '2024-02-10'
1707523200 in holidays.CN()
```

![图片](img/48ae0514881e6c7a726350a319040c33.png)

## 2. 性能考虑

![ErikaWittlieb from Pixabay 提供的图片](img/be4f4494fa862f87f604e913cab6659c.png)

图片由[ErikaWittlieb](https://pixabay.com/users/erikawittlieb-427626/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=2417295)在[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=2417295)提供

我必须强调，上述一些示例只是为了方便，可能不是性能方面的最佳实践。

例如，`holidays.CN()`语句将创建一个假日对象。这肯定需要更多的资源。因此，除非我们打算只使用一次，否则每次使用都创建一个对象绝对不是一个好主意。

让我们写一些代码来证明这一点。我必须强调，这个神奇命令只能在 Jupyter Notebook 或 Google Colab 中使用。

```py
%%timeit

date(2024, 2, 10) in holidays.CN()
```

![图片](img/582279f1c6fa18ee0ed6d2fbcaaac07d.png)

如果我们首先创建对象，然后反复使用这个对象来检查日期是否是中国假日，性能会更好。

```py
cn_holidays = holidays.CN()
```

```py
%%timeit

date(2024, 2, 10) in cn_holidays
```

![图片](img/bafb32712d408b3d09a494fa5c0ffdbc.png)

因此，性能可能相差 1000 倍。请记住，如果可能的话，要重用节假日对象。

## 3. 许多其他有用的技巧

![Steve Bidmead 的图片](img/44670621b3ce6960c1df8146f6ba5529.png)

图片由[Steve Bidmead](https://pixabay.com/users/stevebidmead-249424/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=814679)在[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=814679)提供

到目前为止，我们只介绍了 Holidays 库的基本用法。作为一个综合性的库，还有很多详细的功能和技巧可用。我相信它们会给我们带来更多的好处。在本节中，让我介绍其中的一些。

### 3.1 一个国家的子区域

对于由多个部分组成的许多国家来说，拥有不同的节假日是很常见的。美国是一个例子，澳大利亚也是如此。

例如，我们可以添加`subdiv='VIC'`来创建澳大利亚维多利亚州的节假日对象。同样，我们也可以添加`subdiv='NSW'`来创建新南威尔士州的节假日对象。

```py
holidays.AU(subdiv='VIC', years=2024)
holidays.AU(subdiv='NSW', years=2024)
```

你也可能意识到，在上面的代码中，我们可以提供年份，让节假日对象获取特定年份的节假日。

我们可以通过列出所有日期以及节假日名称来轻松检查差异。我想用特定的方式创建节假日对象的原因是为了便于比较。

```py
for date, name in sorted(holidays.AU(subdiv='VIC', years=2024).items()):
    print(date, name)

for date, name in sorted(holidays.AU(subdiv='NSW', years=2024).items()):
    print(date, name)
```

在上面的代码中，我们使用`items()`获取字典中的所有节假日。然后，我们可以使用`sorted()`函数按键（即日期）对节假日进行排序。之后，我们从字典中获取`date`和`name`并打印出来。结果如下。

![图片](img/e7a697c42714031c0cbdb38805fcb130.png)

如上图所示，这两个州的劳动节不同。此外，维多利亚州有 Grand Final Day 和 Melbourne Cup，这些是仅限当地的公共假日，而新南威尔士州有银行假日。

### 3.2 按需扩展年份

你可能也注意到，在上面的例子中，我指定了`year=2024`。然后，当我们尝试列出对象中的所有节假日时，它确实只列出了 2024 年的节假日。

那么，其他年份呢？这是怎么工作的？让我给你展示一下。

首先，让我们创建一个新的节假日对象，并尝试列出其中的所有节假日。我们还可以访问其`years`属性，看看里面有哪些年份。

```py
au_holidays = holidays.AU()

for date, name in sorted(au_holidays.items()):
    print(date, name)

au_holidays.years
```

![图片](img/c524dcd321b179ff863b99c6dc56d49a.png)

嗯……根本没打印出任何节假日，而且`years`属性也是一个空集合。怎么会这样？这难道意味着对象不起作用吗？让我们试一试。测试`2024-01-01`是否为节假日。

```py
'2024-01-01' in au_holidays
```

![图片](img/835bf8585fedaa3d6d9461c94c2ea92b.png)

它确实工作了！但这有点令人困惑。让我们检查它的`years`属性，并再次列出节假日。上面的代码已经提供了，所以我只给出结果。

![图片](img/4b4704d6662dca77a20d4389a8182d8d.png)

现在它有了 `years` 属性，值为 2024，假日对象中也提供了假日信息。那么，我们不妨再试一次，用 2023 年的新年进行测试，然后再尝试那些操作？

![图片](img/6652e1c7fbad4fb558a59e7fd74b3a63.png)

现在，对象中既有 2023 年和 2024 年，以及它们在字典中的所有假日。

因此，可以理解假日对象可以被当作一个“懒”对象，它只有在必要时才会获取假日。在我看来，这是一个非常好的设计，因为我们不太可能需要多年的假日。这种“懒”对象设计可以节省大量内存并提高性能。

如果我们想故意排除其他年份的日期呢？是的，有一个布尔属性默认为 `expand=True`。如果我们将其设置为 `false`，假日对象将“冻结”到当前的 `years`，而不会自动扩展。例如，如果我们设置 `expand=False` 并测试 2022 年的圣诞节，它将返回 `False`。

```py
au_holidays.expand = False
'2022-12-25' in au_holidays
```

![图片](img/0d6baf86338920da231ace92b464a115.png)

当然，我们可以将其改回 `expand=True`，它将能够再次自动扩展。

```py
au_holidays.expand = True
'2022-12-25' in au_holidays
```

![图片](img/b51687da8be048f1373048a8867e8c02.png)

### 3.3 多语言支持

该库也支持多语言。例如，如果我们想用中文显示中文假日，我们只需在创建假日对象时指定 `language='zh_CN'`。

```py
for dt, name in sorted(holidays.CN(years=2024, language="zh_CN").items()):
    print(dt, name)
```

![图片](img/cba1023d072acd510a043a6cbc19aba3.png)

### 3.4 假日组合

这又是一个非常有用的功能。例如，如果你有一家公司在两个州，并且想要同时获取这两个州的假日，这就像使用加号 `+` 来添加两个假日对象一样简单。

假设我们想将澳大利亚维多利亚州和新南威尔士州的假日列表合并在一起，我们可以这样做。

```py
au_holidays_vic_nsw = holidays.country_holidays('AU', subdiv='NSW', years=2024) + 
                      holidays.country_holidays('AU', subdiv='VIC', years=2024)

au_holidays_vic_nsw.subdiv
```

![图片](img/2e27645d9a9e66fb8cb90135dc4769df.png)

属性 `subdiv` 表明这个对象中有两个子分区。然后，让我们检查一下假日列表。

```py
for dt, name in sorted(au_holidays_vic_nsw.items()):
    print(dt, name)
```

![图片](img/92c5c6db67a3355193e7fcbe7d680423.png)

看，现在我们有了两个州的假日列表。

## 摘要

![图片由 Julius Silver 来自 Pixabay](img/8b405b55f54b52558787783bc15a2ed8.png)

图片由 [Julius Silver](https://pixabay.com/users/julius_silver-4371822/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3033448) 来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3033448)

在这篇文章中，我介绍了一个名为 `holidays` 的第三方 Python 库。它可以帮助我们从世界上大多数主要国家获取所有公共假日。如果我们不想手动创建包含所有假日的维度表，这可能是最好的轻量级解决方案。

它不仅能告诉我们某个日期是否是某个国家的假日，还能提供许多有用的技巧，例如特定子分区的假日、扩展到更多年份和多语言支持。希望这对您有所帮助。

> 除非另有说明，所有图片均为作者所有
