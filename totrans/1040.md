# 在 Plotly 中构建交互式日历的逐步指南

> 原文：[`towardsdatascience.com/step-by-step-guide-for-building-interactive-calendars-in-plotly-277053f6ee7c`](https://towardsdatascience.com/step-by-step-guide-for-building-interactive-calendars-in-plotly-277053f6ee7c)

![Debby Hudson 在 Unsplash](img/de4c970e4f15c3061c7c8a74b9e5e905.png)

**[Debby Hudson](https://unsplash.com/es/@hudsoncrafted) 在 Unsplash**

Plotly 是用于创建可视化的最全面的 Python 库之一。这个库提供了许多预定义的可视化，这些可视化对大多数数据分析都很有用。这些可视化高度可定制，使我们能够更富有创意地可视化我们的见解，甚至实现新的可视化。

在本文中，我们将逐步解释如何使用 Plotly 创建一个日历，其中可以可视化 2024 年巴塞罗那的所有假期。该日历将是交互式的，通过悬停提供有关城市不同假期的信息。正如文章所示，尽管 Plotly 没有内置用于创建日历的可视化，但从一个热图和一些想象力开始，这种可视化可以轻松实现。

在 Plotly 中创建的日历比使用预定义工具创建的日历具有更多定制选项。此外，一个主要优点是它们可以集成到 Jupyter 笔记本中，例如，在这些笔记本中进行时间分析。此外，悬停操作可以根据我们分析的需求进行定制。与预定义工具相比，另一个巨大优势是 Plotly 完全免费，无需订阅。

你想知道如何制作日历吗？让我们开始吧！

* * *

## 将 ICS 文件转换为 DataFrame

第一步是获取包含该城市所有假期的数据框。与日历相关的信息通常存储在以 ICS（iCalendar）格式命名的文件中。这类文件是交换日历和事件信息最常见的形式，具有 .ics 扩展名。

在我们的案例中，本文中使用的文件已从巴塞罗那市的开放数据页面获取，并可在以下链接下载：

> [**巴塞罗那市政府公共假日日历 – calendarifestius_en.ics – 巴塞罗那开放数据**](https://opendata-ajuntament.barcelona.cat/data/en/dataset/calendari-festes-laborals/resource/d973af18-d8ef-4b5a-8966-70fde8ab7a45)

下载后，可以通过使用文本编辑器打开文件来查看文件结构。属性 `BEGIN:VEVENT` 和 `END:VEVENT` 定义了我们想要从文件中提取的事件。每个事件包含有关开始日期 (`DTSTART`)、结束日期 (`DTEND`)、摘要 (`SUMMARY`) 和描述 (`DESCRIPTION`) 的信息。这些信息将足以创建我们的日历。

![下载的 ICS 文件内容（由作者创建的图像）](img/ccb956c923d96cd37dd47c438df6f119.png)

下载的 ICS 文件内容（由作者创建的图像）

从文件中提取所有这些信息不需要正则表达式。Python 中有一个名为 `ics` 的库，它允许轻松地从这种类型的文件中提取信息。

为了提取 ICS 文件的内容并将其存储在数据框中，已定义了函数 `convert_ics_to_dataframe`。

该函数读取文件内容，并从 `ics` 库中创建一个 `Calendar` 对象。可以通过属性 `events` 访问日历的事件。然后，对于每个事件，提取开始日期（`event.begin`）、结束日期（`event.end`）、摘要（`event.name`）和描述（`event.description`），并将它们存储在数据框中。
