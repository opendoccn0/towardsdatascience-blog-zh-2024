# 七个您应该知道的在 Plotly 中创建专业可视化的重要特性

> 原文：[`towardsdatascience.com/seven-key-features-you-should-know-for-creating-professional-visualizations-with-plotly-f89558de5d0c`](https://towardsdatascience.com/seven-key-features-you-should-know-for-creating-professional-visualizations-with-plotly-f89558de5d0c)

![Aleks Dorohovich 在 Unsplash](img/81260dc873f3bf18a92302446db1d2db.png)

[Aleks Dorohovich](https://unsplash.com/es/@doctype) 在 Unsplash

我们习惯于在网上报纸中看到交互式可视化，我们常常可能会想知道数据记者使用什么工具来创建这些看起来专业的可视化。现实是，创建这类可视化不需要特殊的软件；Python 中的大多数交互式可视化库都高度可定制，从设计角度允许创建高质量的可视化。在这篇文章中，我们将逐步展示如何自定义在 Plotly 中创建的交互式可视化，仅通过一些调整就能显著提升其设计。

## 原始可视化

对于本文，我们将使用一个简单的可视化，例如变量的时间演变。要可视化的数据对应于从 1800 年到 2020 年的德国人口。首先，我们将使用 Plotly 创建数据的最简单可视化，没有任何定制。随后，我们将逐步解释所使用的所有定制，并在文章末尾提供改进可视化的代码。

用于可视化的数据可以从以下页面获取。

> [**德国 1800-2020 年人口统计 | Statista**](https://www.statista.com/statistics/1066918/population-germany-historical/)

您可以下载包含数据的文件，并在您的计算机上运行本文中的代码，以获得与本文中所示相同的结果。此外，您还可以继续自定义以进一步提高可视化效果。

首先，我们下载数据并将其存储在 Pandas DataFrame 中。
