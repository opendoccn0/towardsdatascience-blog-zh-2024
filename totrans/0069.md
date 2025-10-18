# 一秒钟完成数据分析的简单技巧

> 原文：[`towardsdatascience.com/a-simple-trick-to-do-your-data-analysis-in-seconds-a3db7a8f09f4`](https://towardsdatascience.com/a-simple-trick-to-do-your-data-analysis-in-seconds-a3db7a8f09f4)

![由 51581 在 Pixabay 上的图片](img/04f3c88f0636bf88890f8b760cd4136a.png)

图片由[51581](https://pixabay.com/users/51581-51581/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3524185)在[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3524185)提供

探索性数据分析（EDA）在数据科学中起着至关重要的作用，它使我们能够深入了解数据集中的模式和洞察力。在我之前的一篇文章中，我介绍了 Python 库“Pandas GUI”的便利性，这是一个即插即用的 Python EDA 工具。

> [**PandasGUI – 无需努力的数据分析的终极秘诀**](https://towardsdatascience.com/is-pandas-easy-to-use-try-this-tool-to-make-it-easier-2071eeffe482)

现在，让我们将注意力转向“ydata-profiling”，这是流行“pandas-profiling”库的继任者。“ydata-profiling”提供了高级的 EDA 功能，并解决了其前辈的局限性，使其成为数据科学家和分析师的宝贵资源。

## 快速入门

![由 Stevenom 在 Pixabay 上的图片](img/04f67c63497ffc10070871e2c5519400.png)

图片由[Stevenom](https://pixabay.com/users/stevenom-4502626/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3075396)在[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3075396)提供

和往常一样，在我们开始使用库之前，我们需要使用`pip`安装它。

```py
pip install ydata-profiling
```

为了进行 EDA（探索性数据分析），我们需要有一个数据集。让我们使用最著名的公共数据集之一——Iris 数据集来进行这个演示。您可以从 Sci-kit Learn 库中获取它。然而，为了简化，因为我们在这个演示中不会使用 Sci-kit Learn 库，我在`datahub.io`网站上找到了这个数据集，您可以直接使用。

```py
https://datahub.io/machine-learning/iris/r/iris.csv
```

我们可以轻松地将数据从 URL 加载到 Pandas 数据框中，如下所示。

```py
import pandas as pd

df = pd.read_csv("https://datahub.io/machine-learning/iris/r/iris.csv")
df.head()
```

![](img/105316288f03c7b0226676b28c6294da.png)

然后，我们可以从 ydata-profiling 库中导入`ProfileReport`模块，从 pandas 数据框生成 EDA 报告。

```py
from ydata_profiling import ProfileReport

profile = ProfileReport(df, title="Pandas Profiling Report")
```

![](img/6a44e329950dcf5deb8a6c93ba0d1732.png)

接下来，我们可以以不同的方式呈现这个“配置文件”。我们给出的标题将在某些类型的输出中显示。现在，让我们看看 ydata-profiling 的表现如何。

### 1. 以笔记本小部件形式输出

这可能是最简单、最整洁的输出。如果您只想在笔记本中查看 EDA 报告，这强烈推荐，因为它不会留下任何痕迹，当 Jupyter 会话结束时，所有内容都将被释放。

要将输出呈现为笔记本小部件，我们可以简单地调用它的`to_widgets()`方法。

```py
profile.to_widgets()
```

![图片](img/24fd4a9a6cd5d0215ddd30164f8c5996.png)

如截图所示，它没有任何花哨的样式，所有的图表和统计数据都被折叠到一个带有标签导航的小框架中。整个 UI 非常紧凑且整洁。在我们想要从数据集中快速获取洞察力以决定下一步行动的日常数据分析工作中，这将足够了。

### 2. 在 notebook 内部输出为 iFrame

个人来说，我不太推荐这种输出方式。它只是将报告以 HTML（一个交互式网页）的形式渲染，并将其嵌入到 notebook 单元格输出中。因此，元素被迫适应大小，所有东西都被挤压到一个小区域。

然而，如果你想看看它是什么样子，只需调用函数`to_notebook_iframe()`。

```py
profile.to_notebook_iframe()
```

![图片](img/381cb6e938a5fafd7ba6561f8bb325dc.png)

要导航不同的部分，我们必须向下滚动，所有部分都堆叠在这个 iframe 中一长串。或者，我们也可以点击屏幕右上角的菜单按钮，如下面的截图所示。

![图片](img/53665e857a0cac03c37db1979c9e932e.png)

可能，这种 iframe 样式的唯一好处是它比 notebook 小部件有更大的图表，如下所示。

![图片](img/9a50ea9fac6d58e239fed1bec4f608ef.png)

### 3. 输出为 HTML 文件

如果你更喜欢更好的可读性，HTML 确实优于 notebook 小部件。因此，我们可以选择将报告输出为 HTML 文件，这样任何人都可以使用网络浏览器打开它。这意味着报告可以轻松分享，而不会影响其交互特性。

要将报告输出为 HTML 文件，我们可以简单地运行以下代码。

```py
profile.to_file("your_report.html")
```

![图片](img/bae5abb57b1e5e770fbe401996dd8294.png)

如果你像我一样使用 Jupyter Notebook，你将能够使用你的 Jupyter UI 找到文件。只需点击它，你将在新页面中打开报告。

![图片](img/c4bd641cbff1044c0efd669f33b1862a.png)

现在，我们可以看到报告如下。

![图片](img/9757dff93439cc0dce5e87882139c29b.png)

生成的 HTML 文件是自包含的，这意味着你可以与任何人分享。

## 定制元数据

![图片](img/4dd3a77551e7fd793625613c3bb07f6f.png)

图片由[Tom](https://pixabay.com/users/analogicus-8164369/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=4014708)来自[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=4014708)

现在，如果我们想特别定制报告，我们应该首先查看报告的元数据。

在元数据方面，我们可以更改标题，为数据集添加描述，以及为列添加描述。这些配置将改进报告，并为读者提供更多必要的信息。因此，当我们需要分享报告时，我们可能想要添加这些信息。

以下代码将添加这些元数据到报告中。

```py
profile = ProfileReport(
    df, 
    title="Iris Dataset Profiling",
    dataset={
        "description": "This is a famous public dataset.",
        "url": "https://datahub.io/machine-learning/iris/r/iris.csv",
    },
    variables={
        "descriptions": {
            "sepallength": "Length of sepal",
            "sepalwidth": "Width of sepal",
            "petallength": "Length of petal",
            "petalwidth": "Width of sepal",
            "class": "Classification of Iris"
        }
    }
)
```

`title`定义了报告的标题，`dataset`将添加元数据以介绍数据集，而`variables`为列添加描述。

然后，让我们再次生成报告。

```py
profile.to_file("Iris_report.html")
```

![图片](img/01efe3d624affafda10d24fbd09ed15d.png)

现在，在新报告中，我们可以看到相应的变化。

![图片](img/5c6418f6ea70d87e4920f1c9933161b5.png)![图片](img/f2f219fe4874b6c8af9527dd70256c16.png)

## 保护敏感数据

![图片由 Tayeb MEZAHDIA 来自 Pixabay](img/d6af884496ed2563a527255181b1b8b5.png)

图片由[Tayeb MEZAHDIA](https://pixabay.com/users/tayebmezahdia-4194100/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3037639)来自[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3037639)

如果我们的数据集是敏感的，需要保密，但我们又想分享 ydata-profiling 生成的见解怎么办？这很简单。它支持我们选择性地采样有限数量的行或完全删除它。

例如，如果我们只想从数据集中显示 5 行，我们可以这样做。

```py
sensitive_description = "Disclaimer: the dataset is sensitive so only 5 sample rows will be shared"

profile = ProfileReport(
    df,
    title="Iris Dataset Profiling (sensitive data)",
    sample={
        "name": "Mock data sample",
        "data": df.sample(5),
        "caption": sensitive_description,
    }
)
profile.to_file("Iris_report.html")
```

现在，新报告将只显示 5 行作为样本集。

![图片](img/010bf44142c567f148c0598cae434ee4.png)

这里有一个技巧。如果我们向`sample`传递一个空的 dataframe，那么就不会有任何行被揭示，因此整个数据集可以被删除。

```py
sample={
    "name": "Mock data sample",
    "data": df.sample(5),
    "caption": sensitive_description,
}
```

## 传递 Matplotlib 参数

![图片由 Christoph Schütz 来自 Pixabay](img/7e7b66dbddcaac96440a8e6a5a5ae22d.png)

图片由[Christoph Schütz](https://pixabay.com/users/schuetz-mediendesign-608937/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=4062636)来自[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=4062636)

报告中的所有图表实际上都是使用 Matplotlib 生成的。ydata-profile 允许我们向 Matplotlib 对象传递参数，因此我们可以自定义报告中将要拥有的图表。

例如，您可能会发现所有图表都是 SVG 格式，这使得它们难以单独分享。我们可以向对象传递以下参数。

```py
{"dpi": 200, "image_format": "png"}
```

因此，代码可以是这样的。

```py
profile = ProfileReport(
    df,
    title="Iris Dataset Profiling (matplotlib arguments pass on)",
    plot={"dpi": 200, "image_format": "png"},
)

profile.to_file("Iris_report.html")
```

然后，我们会发现报告中的所有图表都是 200 dpi，可以通过右键单击并另存为来下载。当然，您也可以传递其他参数，例如那些相关图的色彩代码。

## 摘要

![图片由 Larisa Koshkina 来自 Pixabay](img/29161c4c117700499cfc1dd52fb8e58a.png)

图片由[Larisa Koshkina](https://pixabay.com/users/larisa-k-1107275/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=19513)来自[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=19513)

在本文中，我介绍了 ydata-profiling 库。它确实是 Pandas-Profiling 的先进继承者，Pandas-Profiling 曾经是一个著名的 EDA 生产力 Python 库。我演示了如何以不同形式生成报告以及增强报告展示的能力。我相信这是最容易使用的库之一，它将提高我们在数据分析相关工作中的生产力。

> 除非另有说明，所有图片均由作者提供
