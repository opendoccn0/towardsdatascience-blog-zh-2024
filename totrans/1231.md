# 使用 Tablib 在 Python 中处理简单的表格数据

> 原文：[`towardsdatascience.com/use-tablib-to-handle-simple-tabular-data-in-python-fa9e6f0af37f`](https://towardsdatascience.com/use-tablib-to-handle-simple-tabular-data-in-python-fa9e6f0af37f)

## 概述

1.  简介 – 什么是 Tablib?

1.  处理数据集

1.  导入数据

1.  导出数据

1.  动态列

1.  格式化器

1.  总结

* * *

## 简介 – 什么是 Tablib？

多年来，我一直在 Python 中使用 Pandas 和 PySpark 等工具进行数据摄取、数据处理和数据导出。这些工具在复杂的数据转换和大数据量（当数据适合内存时使用 Pandas）方面非常出色。然而，我经常在这些条件适用时使用这些工具：

+   数据量相对较小。想想低于 10 万行的数据。

+   性能根本不是问题。想想一次性任务或每晚午夜重复的任务，但我不在乎它需要 20 秒还是 5 分钟。

+   不需要复杂的转换。想想简单地导入 20 个格式相同的 JSON 文件，将它们堆叠在一起，然后导出为 CSV 文件。

在这些情况下，像 Pandas 和（尤其是）PySpark 这样的工具就像用大炮打苍蝇。在这些情况下，Tablib 库是完美的 🔥

Python 库**Tablib**是一个专门处理小表格数据集的小型库。它的性能不如 Pandas 和 PySpark，但它根本不追求性能。该库大约有 1000 行代码，是 Python 的**浅层抽象**。这有什么优势？

由于没有进行优化，理解 Tablib 的细节非常简单。Tablib 只提供基本功能，对于大多数事情都依赖于 Python 逻辑。

如果你不确定 Tablib 中某个功能是如何实现的，那么快速查看源代码就能找到答案。相比之下，理解 PySpark 中各种方法的实现需要了解 Scala 和 JVM。而且需要大量的空闲时间 😬

Tablib 也专注于导入和导出不同格式的表格数据。虽然大数据确实比小数据更有吸引力，但现实是，即使在拥有大数据的公司，小数据集也很常见。每晚启动一个 Spark 集群来读取 200 行的 CSV 文件，简直是浪费金钱和理智。

Tablib 应该只是你工具箱中另一个工具，可以在小数据集、性能要求不高且没有复杂数据转换的情况下使用。令人惊讶的是，这些条件往往都能满足。

在这篇文章中，我将告诉您关于 Tablib 所需知道的一切。与 Pandas 和 PySpark 不同，由于 Tablib 是如此简单且抽象层次较低，我设法在一个博客文章中解释了 80% 的 Tablib。阅读这篇文章后，您应该能够轻松地在这个工具有用的地方使用它。

您可以在以下 [Github 仓库](https://github.com/eirikstine/tablib-files) 中找到本博客文章中使用的所有代码和资源。除了这篇文章，我还在 YouTube 上制作了一个关于同一主题的免费视频系列，该系列正在逐步发布。如果您更喜欢视频，那么您可以查看该视频：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FHTCdhdbv9a8%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DHTCdhdbv9a8&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FHTCdhdbv9a8%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FHTCdhdbv9a8%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DHTCdhdbv9a8&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FHTCdhdbv9a8%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube)

好的！让我们开始吧 😃

* * *

## 处理数据集

要开始，请访问 [Tablib 主页](https://tablib.readthedocs.io/en/stable/)。您可以在前往 [安装页面](https://tablib.readthedocs.io/en/stable/install.html) 之前在那里快速浏览。我建议使用以下命令安装 Tablib：

```py
pip install "tablib[all]"
```

现在 Tablib 已经安装，我们可以首先了解主类 `Dataset`。我们可以打开一个文件并写入以下内容：

```py
from tablib import Dataset

# Creating a dataset
data = Dataset()

# Adding headers
data.headers = ["Name", "Phone Number"]

# Adding rows
data.append(["Eirik", "74937475"])
data.append(["Stine", "75839478"])

# Have nice printing
print(data)

# Get a standard Python representation
print(data.dict)
```

在这里，我们从 `tablib` 导入 `Dataset` 并创建一个数据集。然后我们使用 `.append()` 方法添加列标题，并添加两行。当我们把 `data` 打印到控制台时，我们会得到一个格式良好的表格数据结构。我们也可以通过使用 `.dict` 属性来获取其原生 Python 表示。

变量 `data` 将成为我们之后导入数据的格式无关容器。首先，让我们看看我们如何添加新列、选择列和行，以及删除列和行。这种数据操作在我们想要对导入的数据进行简单的数据转换时将非常有用。

要添加列，我们将使用 `.append_col()` 方法。它需要一个值列表和一个表示列标题名称的关键字参数：

```py
data.append_col([29, 30], header="Age")
print(data)
```

如果您再次打印出 `data`，您将看到我们添加了一个表示个人年龄的列。所以使用 `.append()` 添加行，而使用 `append_col()` 添加列。

要选择列，我们可以简单地使用您可能从 Python 字典或 Pandas 工作中熟悉的表示法。对于选择行，我们可以使用索引表示法或切片：

```py
# Selecting columns and rows
print(data["Age"])
print(f"Average age: {sum(data["Age"]) / len(data["Age"])}")
print(data[0])
print(data[0:2])
```

如您所见，值 `data["Age"]` 简单地是一个 Python 列表。因此，我们可以使用内置函数如 `sum()` 和 `len()` 来处理它并计算平均年龄。

注意，这将数据转换简化为纯 Python 逻辑，这并不特别快。但快速并不是 Tablib 的目标，可预测性和简单性才是 💪

最后，要删除行和列，我们可以使用 Python 内置的 `del` 关键字如下：

```py
# Delete columns and rows
del data["Age"]
print(data)
del data[1]
print(data)
```

总结到目前为止，我们初始化 `Dataset` 类的一个实例，然后使用简单的追加类型方法添加行和列。我们可以轻松地选择和删除所需的行和列。

注意，由于一切都是通过 Python 列表处理的，而这些列表不是数据类型同质的，所以不需要在列内保持数据类型的一致性。我们可以有一个包含许多不同数据类型的列。您可以使用我们稍后将看到的格式化程序添加自己的数据验证逻辑。

* * *

## 导入数据

是时候导入一些数据了。在上一节中，我们从头开始创建数据的方式并不典型。通常的工作流程是我们导入数据，并使用上一节中的工具修改或检索信息片段。

假设我们有一个名为 `/artifacts` 的文件夹，用于本博客文章的其余部分。在该文件夹中，有我们想要导入的各种文件。首先，让我们假设有一个名为 `simple_example.csv` 的 CSV 文件，它既有标题又有行。我们可以用以下简单的代码导入它：

```py
from tablib import Dataset

# Import a single CSV file
with open('artifacts/simple_example.csv', 'r') as file:
    imported_data = Dataset().load(file)
print(imported_data)
```

如您所见，我们使用 `.load()` 方法将文件加载到一个新创建的数据集中。

这里需要注意的重要一点是，我们没有为每种文件类型提供独立的方法！没有 `.load_csv()` 方法，也没有独立的 `.load_json()` 方法。只有一个 `.load()` 方法可以检测文件类型。这使得可重用性非常方便。

要导入位于 artifacts 文件夹中的名为 `standard.json` 的 JSON 文件，我们可以简单地编写以下代码：

```py
# Import a single JSON file
with open('artifacts/standard.json', 'r') as file:
    json_file = Dataset().load(file)
print(json_file)
```

因此，您不需要为不同的数据类型学习不同的方法。

需要注意的一点是，如果您有一个没有标题的 CSV 文件，您需要在 `.load()` 方法中指定 `headers=False` 关键字参数。之后，如果您想的话，可以设置标题。这里有一个名为 `no_header.csv` 的文件的示例：

```py
# Import a CSV file with no headers
with open('artifacts/no_header.csv', 'r') as file:
    no_header_data = Dataset().load(file, headers=False)
no_header_data.headers = ['Name', 'Age']
print(no_header_data)
```

最后，一个常见的问题是您需要导入和合并多个文件。假设我们有一个子文件夹 `/artifacts/multiple/`，其中包含三个 CSV 文件。在 Tablib 中，没有针对这种情况的独立方法。您必须使用基本的 Python 逻辑来加载文件，然后可以使用 `.extend()` 方法将它们合并如下。在这里，我们可以使用内置的 pathlib 库来管理这一点：

```py
from pathlib import Path

# Work with multiple files
combined_data = Dataset(headers=('first_name', 'last_name'))
for path in Path('artifacts/multiple/').iterdir():
    with open(path, 'r') as file:
        temp_data = Dataset().load(file)
        combined_data.extend(temp_data)
print(combined_data)
```

* * *

## 导出数据

现在是导出数据的时候了。酷的地方在于 Tablib 有一个名为 `.export()` 的单一方法，用于导出，这使得整个过程变得非常简单：

```py
from tablib import Dataset

# Import a single CSV file
with open('artifacts/simple_example.csv', 'r') as file:
    imported_data = Dataset().load(file)

# Write as a JSON file
print(imported_data.export('json'))
```

注意，`.export()` 方法根本不涉及文件系统！它不允许你指定一个文件来导出数据。那到底发生了什么？😮

`.export()` 方法只是将数据转换为所需的指定格式的字符串。到目前为止，我们只是将这个字符串打印到控制台。我们需要使用标准的 Python 逻辑将此信息写入文件。

再次表明 Tablib 希望保持简单：这里不与文件系统交互，你必须使用 Python 逻辑来完成这项工作。如果你习惯于使用 Python，这将给你控制这个方面的能力。这种权衡的代价是性能，但 Tablib 并不关心性能。

要将文件导出为 JSON 文件，你可以简单地这样做：

```py
from tablib import Dataset

# Import a single CSV file
with open('artifacts/simple_example.csv', 'r') as file:
    imported_data = Dataset().load(file)

# Export to a JSON file
with open('artifacts/new_file.json', 'w') as file:
    file.write(imported_data.export('json'))
```

简单，对吧？以下是 Tablib 默认支持的某些其他文件格式：

```py
from tablib import Dataset

# Import a single CSV file
with open('artifacts/simple_example.csv', 'r') as file:
    imported_data = Dataset().load(file)

# Write as a CSV file
print(imported_data.export('csv'))

# Or as JSON
print(imported_data.export('json'))

# Or as YAML
print(imported_data.export('yaml'))

# Or as HTML
print(imported_data.export('html'))

# Or as Excel
print(imported_data.export('xls'))
```

当你将数据写入 Excel 文件时，确保使用 `wb` 而不是 `w` 来选择“写入二进制”选项，因为 Excel 文件是二进制文件。

最后，你应该知道你可以轻松地在 Tablib 和 Pandas 之间转换，如下所示：

```py
from tablib import Dataset
from pandas import DataFrame

# Import a single CSV file
with open('artifacts/simple_example.csv', 'r') as file:
    imported_data = Dataset().load(file)

df = DataFrame(imported_data.dict)
print(df.head())
```

你应该仍然要节制地使用它。如果你觉得需要不断地转向 Pandas 进行复杂的转换，那么可能你从一开始就应该使用 Pandas。偶尔使用 Pandas 进行一次性的函数转换是可以的，但过多地转换为 Pandas 是你选择了错误库的迹象。

* * *

## 动态列

现在你已经知道了如何导入数据，进行简单的转换，并将数据导出到各种格式。这是 Tablib 的基本功能。除了这个之外，**动态列**和**格式化器**也很方便。让我们首先看看动态列。

假设我们有一个名为 `students.csv` 的 CSV 文件，其外观如下：

```py
student_id,score
84947,75
85345,64
84637,32
89274,98
84636,82
85146,55
```

我们想根据分数为每个学生计算一个成绩。我们可以在加载数据后这样做。然而，当引入新行时自动计算成绩会更好。为此，我们编写了一个动态列如下：

```py
from tablib import Dataset

# Write a dynamic column
def calculate_grade(row):
    """Calculates the grade of a student based on the score."""
    score = int(row[1])
    if score > 93:
        return 'A'
    elif score >= 80:
        return 'B'
    elif score >= 66:
        return 'C'
    elif score >= 55:
        return 'D'
    elif score >= 40:
        return 'E'
    else:
        return 'F'

# Import a single CSV file
with open('artifacts/students.csv', 'r') as file:
    student_data = Dataset().load(file)

# Add the dynamically calculated column
student_data.append_col(calculate_grade, header="grade")

# Print out the data
print(student_data)
```

我们已经编写了 `calculate_grade()` 函数来接受单个行并使用这些信息返回一个单一值，即学生的成绩。我们可以使用上面描述的 `.append_col()` 方法将其作为动态列附加到数据集 `student_data` 上。

现在 `calculate_grade()` 作为一个回调函数工作，因此每次添加新行时都会应用它：

```py
# Add more rows
student_data.append(['81237', '86'])
print(student_data)
```

如你所见，如果你运行代码，新学生的成绩会自动计算。如果我想手动指定成绩，我也可以这样做：

```py
# Can add the dynamic column myself
student_data.append(['81237', '56', 'D'])
print(student_data)
```

如果我手动添加列值，回调函数不会做任何事情。如果我不添加，那么回调函数承担这个责任。这对于自动数据增强来说非常方便。你可以用它来处理复杂的用例，比如基于行其他特征的机器学习预测。

* * *

## 格式化器

最后，我想快速看一下**格式化器**。这是 Tablib 文档中没有描述的内容，你需要阅读源代码来找到这个功能。因此，我想在这里强调这一点，因为这也很方便。

要理解格式化器，你需要意识到 Tablib 默认不进行任何数据验证或数据清洗：

```py
from tablib import Dataset

# Creating a dataset
data = Dataset()

# Adding headers
data.headers = ["Name", "Phone Number"]

# Add data with an whitespace error
data.append(["Eirik", "74937475 "])
data.append(["Stine", "75839478"])

# No data formatting - Whitespace is kept
print(data.dict)
```

再次强调，我们可以在事后进行清理。按照与动态列相同的原理，将回调函数附加到 `data` 上，以自动正确格式化数据，这正是格式化器所做的事情：

```py
# Create a formatter
def remove_whitespace(phone_num: str) -> str:
    """Removes whitespace from phone numbers."""
    return phone_num.strip()

# Add the formatter
data.add_formatter("Phone Number", remove_whitespace)

# Check that the formatter has been added
print(data._formatters)

# Append more data with whitespace errors
data.append(["Eirik", " 74937475 "])
data.append(["Stine", "75839478"])

# Data is automatically formatted on insertion.
print(data.dict)
```

格式化器是通过 `.add_formatter()` 方法添加的回调函数。你可以通过使用“私有”属性 `data._formatters` 来检查 `data` 上注册的格式化器。当你现在添加更多带有空白错误的数据时，这些错误会在附加到 `data` 时自动清理。

动态列和格式化器的区别在于，动态列创建新的列，而格式化器则修改现有的列。使用动态列进行数据增强，而使用格式化器进行数据清洗和数据验证 😍

* * *

## 总结

![Spencer Bergen 在 Unsplash 上的照片](img/36c7e2f4431612edddf7a167c0dfe932.png)

[Spencer Bergen](https://unsplash.com/@spencerbergen?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com/?utm_source=medium&utm_medium=referral) 上的照片

我希望这篇博客文章能帮助你理解 Tablib 库以及它在 Python 中的功能。如果你对 AI、数据科学或数据工程感兴趣，请关注我或在 [LinkedIn](https://www.linkedin.com/in/eirik-berge/) 上与我联系。

**喜欢我的写作吗？** 查看我的一些其他帖子以获取更多内容：

+   [作为数据科学家成功所需的软技能](https://medium.com/towards-data-science/the-soft-skills-you-need-to-succeed-as-a-data-scientist-ceac760230d3?source=your_stories_page-------------------------------------)

+   [如何作为数据科学家编写高质量的 Python 代码](https://towardsdatascience.com/how-to-write-high-quality-python-as-a-data-scientist-cde99f582675)

+   [用美丽的类型提示美化你的 Python 罪恶代码](https://towardsdatascience.com/modernize-your-sinful-python-code-with-beautiful-type-hints-4e72e98f6bf1)

+   [在 Python 中可视化缺失值竟然如此简单](https://towardsdatascience.com/visualizing-missing-values-in-python-is-shockingly-easy-56ed5bc2e7ea)

+   [使用 PyOD 在 Python 中介绍异常/离群值检测 🔥](https://towardsdatascience.com/introducing-anomaly-outlier-detection-in-python-with-pyod-40afcccee9ff)
