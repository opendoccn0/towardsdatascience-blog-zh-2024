# 6 分钟掌握散点图

> 原文：[`towardsdatascience.com/master-dispersion-plots-in-6-minutes-241d15f22702`](https://towardsdatascience.com/master-dispersion-plots-in-6-minutes-241d15f22702)

### 快速成功数据科学

![夏洛克·福尔摩斯（由 DALL-E3 创建）](img/7a07050cea97a140ccb6b79a4b34df52.png)

夏洛克·福尔摩斯（由 DALL-E3 创建）

*自然语言工具包 (NLTK)* 包含一个有趣的功能，称为 *散点图*，它允许你显示文本中单词的位置。更具体地说，它绘制了单词出现次数与语料库开始处单词数量的关系。

这里是一个《夏洛克·福尔摩斯》小说《巴斯克维尔的猎犬》中主要角色的散点图示例：

![《巴斯克维尔的猎犬》中主要角色的散点图（作者绘制）](img/bb3b2cf0161fbd05640bcb7461918ed1.png)

《巴斯克维尔的猎犬》中主要角色的散点图（作者绘制）

垂直的蓝色刻度线代表文本中目标单词的位置。每一行覆盖整个语料库。

如果你熟悉 *《巴斯克维尔的猎犬》* – 如果你不太熟悉，我不会剧透 – 你会欣赏到中间霍姆斯的稀疏出现，莫蒂默的晚归，以及巴里莫尔、塞登和猎犬的重叠。

散点图可以有更多实际的应用。例如，想象你是一位数据科学家，与律师一起处理涉及内幕交易的刑事案件。为了找出被告是否在非法交易之前联系了董事会成员，你可以将被告的传票所要求的电子邮件作为连续字符串加载，并生成散点图以检查名称的并列。

社会科学家分析散点图来研究与特定主题相关的语言趋势。通过跟踪新闻文章中“气候变化”或“枪支控制”等术语的出现，他们可以在特定时间段内了解社会的重要优先事项。

在这个 *快速成功数据科学* 项目中，我们将编写生成之前展示的《巴斯克维尔的猎犬》散点图的 Python 代码。

* * *

## 下载《巴斯克维尔的猎犬》

我们将使用存储在此 [Gist](https://gist.github.com/rlvaugh/43f9d3f0928bcc8b54c599f7a9501cfd) 中的小说副本。它最初来自 *[古腾堡计划](http://www.gutenberg.org/)*，这是一个公共领域文学的优秀来源。根据自然语言处理建议，我已经去除了目录、章节标题、版权信息、索引等无关材料。

* * *

## 安装 NLTK

要生成此图，我们将使用 *[自然语言工具包 (NLTK)](https://www.nltk.org/)*，这是一个用于在 Python 中处理人类语言数据的免费软件包。

使用 pip 安装 NLTK 的命令如下：

`pip install nltk`

对于 Anaconda，使用：

`conda install anaconda::nltk`

对于额外的安装说明，请参阅此[网站](https://www.nltk.org/install.html)。

> **注意：**NLTK 的完整安装需要下载额外的数据集和模型。然而，制作散点图并不需要这些。

* * *

## 检查 Y 标签 bug

现在几乎有一年的时间了，NLTK 的`dispersion_plot()`方法一直受到一个[bug](https://github.com/nltk/nltk/issues/3133)的困扰，这个 bug 会反转 y 轴标签的顺序。有一个简单的解决方案，但首先我们需要确认这个 bug 是否已经被修复。以下代码生成一个简单的散点图，应该会使这个问题变得明显。

```py
# Test if y-labels are reversed:
import nltk

corpus = 'cat cat cat cat dog dog'
tokens = nltk.word_tokenize(corpus)
tokens = nltk.Text(tokens)  # NLTK wrapper for automatic text analysis.
target_words = ['cat', 'dog']

nltk.draw.dispersion.dispersion_plot(tokens, target_words);
```

在这里，我们导入`nltk`并将一个简单的字符串赋值给变量`corpus`。这个字符串重复了四次单词`cat`和两次`dog`。

然后，我们使用 NLTK 的`word_tokenize()`方法将字符串中的每个单词作为一个独立的项分离出来。然后我们将这个`tokens`列表传递给 NLTK 的`Text()`类，该类包括执行自动分析的方法，如计数特定单词或短语的出现次数，查找给定单词出现的行，识别经常一起出现的单词，等等。

接下来，我们准备一个名为`target_words`的单词列表，我们希望在散点图中包含这些单词。然后我们调用`dispersion_plot()`方法，并将`tokens`和`target_words`传递给它。这生成了以下图表。

![猫和狗的散点图（作者绘制）](img/2c94b4bdc6b782e40ea9a5d73936f9b8.png)

猫和狗的散点图（作者绘制）

立刻，我们可以看到“dog”和“cat”标签在 y 轴上的顺序是错误的。在下一节中，我们将添加代码来纠正这个问题。

* * *

## 创建具有正确 Y 标签的散点图

以下代码生成《巴斯克维尔的猎犬》的散点图。它还使用了 NLTK GitHub 仓库[问题](https://github.com/nltk/nltk/issues/3133)标签中的建议来纠正 y 标签的问题。

```py
import urllib.request
import nltk

def text_to_string(url):
    """Read a text file from a url and return a string."""
    with urllib.request.urlopen(url) as infile:
        return infile.read().decode('utf-8')

def custom_dispersion_plot(text, target_words):
    """Return a dispersion plot with corrected y-axis label order."""
    ax = nltk.draw.dispersion.dispersion_plot(text, target_words)
    ax.set_yticks(list(range(len(target_words))))
    ax.set_yticklabels(reversed(target_words))
    return ax

target_url = 'https://bit.ly/4bRSMY3'  # Gist location.
corpus = text_to_string(target_url)
tokens = nltk.Text(nltk.word_tokenize(corpus))
words = ['Holmes',
         'Watson',
         'Mortimer',
         'Henry',
         'Barrymore',                                                                        
         'Stapleton',
         'Selden',
         'hound']

custom_dispersion_plot(tokens, words);
# plt.show()
```

NLTK 在底层使用 Matplotlib，因此处理这个 bug 的关键是创建一个`ax`绘图对象，然后手动运行`set_yticks`和`set_yticklabels`。这被封装在`custom_dispersion_plot()`函数中。其余的过程与之前相同。

默认情况下，NLTK 会在图中添加标题“Lexical Dispersion Plot”。要使用自定义标题，请在`custom_dispersion_plot()`函数中调用`ax`对象的`set_title()`方法：

```py
def custom_dispersion_plot(text, target_words):
    """Generate a dispersion plot with corrected y-axis label order."""
    ax = nltk.draw.dispersion.dispersion_plot(text, target_words)
    ax.set_yticks(list(range(len(target_words))))
    ax.set_yticklabels(reversed(target_words))
    ax.set_title('Lexical Dispersion Plot for The Hound of the Baskervilles')
    return ax
```

这会产生以下图形：

![带有自定义标题的散点图（作者绘制）](img/34e69f65d6ad3e365779830c705b9f64.png)

带有自定义标题的散点图（作者绘制）

> **注意：**如果 y 轴标签的 bug 已经被修复，在使用之前的代码之前，您需要移除对`ax.set_yticks()`和`ax.set_yticklabels()`方法的调用。

* * *

## **一致性方法和频率方法**

NLTK 还提供了一个 `concordance()` 方法，它显示了目标单词的每一次出现。为了提供上下文，还包括了一些周围的文本。

与散点图类似，在调用方法之前必须实例化一个 `Text` 对象。以下是一个使用单词 "hound" 的示例（此示例基于之前的代码）：

```py
tokens.concordance('hound')
```

这里是（截断的）回应：

![concordance()方法的截断输出（作者提供）](img/d53a250cf5da9e932a86d2bdc3dcbca5.png)

`concordance()` 方法的截断输出（作者提供）

要计算一个单词的总出现次数，请使用 `frequency()` 方法：

```py
frequency = tokens.count('hound')
print("Frequency of 'hound':", frequency)
```

![频率()方法的输出（作者提供）](img/a8a399d444e9c38ad5fd614ac67b4eb2.png)

频率()方法的输出（作者提供）

* * *

## 处理时间序列数据

还可以创建使用 *日期和时间* 而不是 *单词偏移量* 来发布单词出现的散点图。以下是一个手动创建散点图的示例，使用 seaborn 条形图：

> [**教程：绘制词汇散点图（来自左翼中心的阴谋论）**](https://medium.com/the-political-ear/tutorial-plotting-lexical-dispersion-conspiracy-lies-from-the-left-of-center-c0b39de442d5)

* * *

## 摘要

NLTK 散点图将目标单词在文本中的位置发布出来，从文本的开头开始测量。这个图使得查看单词的分布以及是否有任何单词倾向于聚集在一起变得容易。

`dispersion_plot()` 方法目前存在一个错误，导致 y 轴标签以相反的顺序绘制。这可以通过手动发布 y 标签来轻松纠正。在应用修复之前，您首先想要运行一个简单的程序来测试错误是否仍然存在。

* * *

## 谢谢！

感谢阅读，请关注我以获取未来的更多 *快速成功数据科学* 项目。如果您喜欢自然语言处理，请查看我关于使用 NLTK 进行作者归属分析的文章：

> [**使用文体学识别作者**](https://pub.towardsai.net/use-stylometry-to-identify-authors-c5d9b4b57f49)
