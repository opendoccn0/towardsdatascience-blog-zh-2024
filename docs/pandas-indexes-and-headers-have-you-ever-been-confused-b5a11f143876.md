# Pandas 索引和标题，你曾经感到困惑过吗？

> 原文：[`towardsdatascience.com/pandas-indexes-and-headers-have-you-ever-been-confused-b5a11f143876`](https://towardsdatascience.com/pandas-indexes-and-headers-have-you-ever-been-confused-b5a11f143876)

关于 Pandas 的教程有很多，但大多数都在尝试告诉我们一些技巧。我仍然记得当我刚开始接触 Python Pandas 库时，我经常对索引和标题感到困惑，尤其是在存在多个级别的情况下。

在这篇文章中，我将专注于与索引和标题相关的概念以及 Pandas 数据框的重塑操作。我知道多级索引和多级标题是最令人困惑的概念，所以我将尽力在单个部分中使用许多例子来解释它们。希望这篇文章能帮助你理解这些概念！

## 1. 基础知识

![由作者在 Canva 中创建](img/83dad18afd7896ac5abfbf028e02cb92.png)

由作者在 Canva 中创建

让我们从创建一个简单的数据框开始，我们需要它来演示后面的例子。这也是一个机会，如果你是 Pandas 的新手，你可以预热一下自己。

### 1.1 创建具有标题的数据框

```py
import pandas as pd

data = {
    'Name': ['Alice', 'Bob', 'Chris'],
    'Age': [25, 30, 35]
}

df = pd.DataFrame(data)
```

![图片](img/5169fbf3a34f76fef69252c6174968c8.png)

代码创建了一个具有“姓名”和“年龄”作为其标题的数据框。默认情况下，索引只是整数 - 0、1 和 2。

### 1.2 将列设置为索引

一旦我们有了数据框，如果我们对整数索引不满意，我们可以使用任何现有的列作为索引。

```py
df.set_index('Name', inplace=True)
df
```

![图片](img/d28e264ee0f549ed1273a9ee08c330dc.png)

你可能会问为什么我们要设置一个列作为索引？嗯，通常我们不需要这样做，但这样做可能有一些好处。

例如，当我们根据索引合并两个数据框时，这样做更高效，并确保没有列名冲突。

此外，它还允许我们根据索引+列快速获取某个值。例如，如果我们想获取 Alice 的年龄，我们只需使用数据框的`loc`属性。

```py
df.loc['Alice', 'Age']
```

![图片](img/8f4a8fa6a24124fa8e126fc32c4386f9.png)

对于具有默认整数索引的原数据框，获取值的操作会更复杂。

```py
df.loc[df['Name'] == 'Alice', 'Age'].values[0]
```

## 2. 为什么我们要使用索引，以及在什么情况下使用它？

![由作者在 Canva 中创建](img/ec19644d8a8a2a98f1ccd4eceff76924.png)

由作者在 Canva 中创建

让我给你一个实际例子来展示使用自定义索引的好处。

### 2.1 创建示例并继续无索引操作

我想使用前一个例子中的名称。假设我们已经有了一季度和第二季度的所有销售人员的销售数据集，如下所示。我们想要实现的是了解每个员工销售金额的差异。

```py
# Q1 data
data_q1 = {
    'Employee': ['Alice', 'Bob', 'Chris'],
    'Sales': [200, 150, 300]
}
df_q1 = pd.DataFrame(data_q1)

# Q2 data
data_q2 = {
    'Employee': ['Bob', 'Chris', 'David'],
    'Sales': [180, 320, 210]
}
df_q2 = pd.DataFrame(data_q2)

# Display both
display(df_q1)
display(df_q2)
```

![图片](img/3a7c98578e660641ac1c3698b28bfa6f.png)

现在，假设我们不会创建索引。我们注意到 Q1 和 Q2 数据集中的名称不同。这可能是因为人员的变动。这没关系，但我们的代码必须处理它。基本上，Employee 列的值不是一一对应的。

因此，我们需要做的是将两个 dataframes 合并在一起，使用 Employee 列来连接它们。我们还需要在连接后填充 NaN 值。

```py
df_merged = pd.merge(df_q1, df_q2, on='Employee', how='outer', suffixes=('_Q1', '_Q2'))
df_merged.fillna(0, inplace=True)  # Replace NaNs with 0 for missing sales data
```

![](img/d40fb60e8cdd8727d94c446f6cc30cc7.png)

现在，我们已经将两个季度的所有名称和销售额对齐。我们现在可以进行减法操作。

```py
df_merged['Change in Sales'] = df_merged['Sales_Q2'] - df_merged['Sales_Q1']
```

![](img/0a5c71b90a95c17ec5c022579024168e.png)

### 2.2 定制索引可以简化我们的代码

现在，让我们看看在 Employee 列上创建索引的场景。

首先，让我们将 Employee 列设置为索引。

```py
df_q1.set_index('Employee', inplace=True)
df_q2.set_index('Employee', inplace=True)
```

![](img/ceccb6159cd5a8bf066e88588e851eef.png)

然后，我们只需要从`df_q2`中减去`df_q1`。因为索引将帮助两个 dataframes 对齐。

```py
change_in_sales = df_q1.sub(df_q2, fill_value=0)
```

![](img/b3923a386f50bdbeff6a278ce09b2b19.png)

### 2.3 性能提升

实际上，性能也有所提升。想想如果没有索引，我们必须在执行减法操作之前合并 dataframes，创建一个新的合并后的 dataframe。

然而，在带有索引的场景中，所有操作都可以就地完成。因此，我们可以编写以下代码来测试性能。为了您的方便，以下代码可以直接复制粘贴到 Jupyter 笔记本中运行。

```py
import pandas as pd
import timeit

# Create Dataframes
data_q1 = {
    'Employee': ['Alice', 'Bob', 'Chris'],
    'Sales': [200, 150, 300]
}
data_q2 = {
    'Employee': ['Bob', 'Chris', 'David'],
    'Sales': [180, 320, 210]
}
df_q1 = pd.DataFrame(data_q1)
df_q2 = pd.DataFrame(data_q2)

# With index scenario
def with_index(df_q1, df_q2):
    df_q1 = df_q1.set_index('Employee')
    df_q2 = df_q2.set_index('Employee')
    change_in_sales = df_q2.sub(df_q1, fill_value=0)

# Without index scenario
def without_index(df_q1, df_q2):
    df_merged = pd.merge(df_q1, df_q2, on='Employee', how='outer', suffixes=('_Q1', '_Q2'))
    df_merged.fillna(0, inplace=True)
    df_merged['Change in Sales'] = df_merged['Sales_Q2'] - df_merged['Sales_Q1']

# Compare the performance
time_with_index = timeit.timeit(lambda: with_index(df_q1, df_q2), number=1000)
time_without_index = timeit.timeit(lambda: without_index(df_q1, df_q2), number=1000)

print(f"Time with index: {time_with_index} seconds")
print(f"Time without index: {time_without_index} seconds")
```

![](img/fa3c6bdc334e3cb4c09c8a22c19e3169.png)

我们可以看到，使用索引，性能几乎提高了 2 倍。可以预见，如果我们的数据集更大且计算更复杂，性能提升将更加显著。

## 3. 多级索引

![由作者在 Canva 中创建](img/c3168c7dbadb89d207a85f6f31c6c185.png)

由作者在 Canva 中创建

现在，让我们看看“多级索引”。我想这可能是 Pandas 索引主题中最令人困惑的部分。至少当我是一个新手时，我确实遇到过理解上的问题。

首先，为什么我们需要多级索引？

> Pandas dataframe 中的多级索引是处理低维表示中高维数据的一个强大功能。

### 3.1 创建一个多级索引的 dataframe

如往常一样，让我们用例子来展示一切。我们可以继续使用之前的例子，即销售数据。假设我们想要创建一个具有两个维度（员工姓名和季度）和两个事实（销售额和退货）的 dataframe。

创建多级索引最简单的方法是使用`from_dict()`函数。

```py
import pandas as pd

data = {
    ('Alice', 'Q1'): {'Sales': 300, 'Returns': 30},
    ('Alice', 'Q2'): {'Sales': 350, 'Returns': 35},
    ('Bob', 'Q1'): {'Sales': 200, 'Returns': 20},
    ('Bob', 'Q2'): {'Sales': 250, 'Returns': 25},
    ('Chris', 'Q1'): {'Sales': 400, 'Returns': 40},
    ('Chris', 'Q2'): {'Sales': 450, 'Returns': 45}
}

# Create the dataframe
df = pd.DataFrame.from_dict(data, orient='index', columns=['Sales', 'Returns'])

df
```

请注意，参数`orient='index'`非常重要。它告诉 Pandas 使用字典键作为索引。由于键是元组，Pandas 将自动创建多级索引。

![](img/6e6c76d628763e8bd55b0707bef79ade.png)

在这个数据框中，我们使用二维表格结构来表示三维立方体（员工、季度和事实）。

等等，索引似乎丢失了它们的名称。就像我们可以定义列名一样，确定多级索引的名称并不困难。

```py
df.index.names = ['Employee', 'Quarter']
```

![图片](img/94dbd530343cdca0758503f7076c9981.png)

### 3.2 将多级索引聚合为单一索引

现在，让我们看看如何将多级索引聚合到单一级别。不要被多级索引吓到，它非常简单！

```py
# Aggregate by Employee
df_by_employee = df.groupby('Employee').sum()

# Aggregate by Quater
df_by_quarter = df.groupby('Quarter').sum()
```

![图片](img/01cf3eb5e4850fff9294b7f98b1331a7.png)![](img/bdf6285766871492da27e8844db84b8d.png)

所以，当你看到多级索引时，不要担心。它可以很容易地折叠成单一索引。

### 3.3 理解最令人困惑的概念——unstacking

你是否见过多级标题？使用先前的多级索引数据框，我们可以使用索引，如“季度”进行 unstack。让我们看看下面代码的结果。

```py
df_unstacked = df.unstack('Quarter')
```

![图片](img/f96b80b24a54a017d605d32a8467dbd3.png)

我们如何理解这种重塑操作？

基本上，当我们通过索引“季度”对数据框进行“unstack”时，季度维度将从“行标签”（索引）解包到“列标签”（字段）。

那么，我们如何使用这样的 unstacked 数据框？

首先，我们可以通过选择其高级标题轻松降低标题级别。

```py
df_unstacked['Sales']
df_unstacked['Returns']
```

![图片](img/34333049a2b02f1ca97e9b629e9a900f.png)

如果我们想要获取较低级别标题的切片呢？是的，我们也可以通过使用`xs()`函数来实现。这个函数可以被称为“横截面”函数。

```py
df_unstacked.xs('Q2', level='Quarter', axis=1)
```

![图片](img/5f6e4fceae9a4518d2ae4333cd176bc5.png)

横截面函数用于从多级索引或带有多级标题的数据框中切片数据。在这种情况下，我们告诉它从名为“季度”的级别中选择`Q2`列（`axis=1`）。

看见了吗，处理多级索引实际上并不难。

最后，如果我们想将其重新堆叠，我们可以通过使用`stack()`函数来反转我们已 unstack 的操作。

```py
df_unstacked.stack('Quarter')
```

![图片](img/52097c9ad9df4827664f0d453024a434.png)

### 3.4 在多级索引中交换索引

最后一点，我认为交换索引并不是非常常见的需求，但让我们看看如果我们想在多级索引数据框中交换索引会怎样。

在我们的案例中，我们想要交换员工和季度索引的级别。有一个名为`swaplevel()`的函数可以帮我们解决问题。

```py
df = df.swaplevel('Employee', 'Quarter')
```

![图片](img/d18535d54d89b5b3a79ec98bd4277702.png)

等等，为什么索引出现在所有列中？如果你想让它回到原始风格以提高可读性，`sort_index()`函数会帮到你。

```py
df = df.sort_index()
```

![图片](img/fba683144364ee0277dab94266ae3049.png)

现在，通过和员工索引交换，季度索引变成了高级索引。

## 摘要

![由作者在 Canva 中创建](img/89b9e98f3d4de0e6e27492d490935c33.png)

由作者在 Canva 中创建

在这篇文章中，我首先创建了一个带有索引的简单 Pandas 数据框。然后，我解释了我对为什么我们要使用索引以及它能为我们的带来什么好处理解。之后，这篇文章的主要贡献将是多级索引部分。我尽力用实际例子解释了这些概念和常见的重塑操作。

我希望这篇文章能有所帮助！
