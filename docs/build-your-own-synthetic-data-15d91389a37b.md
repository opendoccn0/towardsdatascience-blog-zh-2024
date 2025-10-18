# 构建你自己的合成数据

> 原文：[`towardsdatascience.com/build-your-own-synthetic-data-15d91389a37b`](https://towardsdatascience.com/build-your-own-synthetic-data-15d91389a37b)

# 如何创建合成数据

![由 Joshua Sortino 在 Unsplash 上拍摄的照片](img/1e3ae9e404b60110bb997120401f4e74.png)

由[Joshua Sortino](https://unsplash.com/@sortino?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/worms-eye-view-photography-of-ceiling-LqKhnDzSF-8?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上拍摄的照片。

在向 Towards Data Science 的编辑团队提交最近的一篇文章后，我收到了一条简单的回复信息：数据集是否具有商业用途的许可？这是一个很好的问题——我草稿中的数据集来自[Seaborn](https://seaborn.pydata.org)，这是一个常见的 Python 库，包含 17 个样本数据集[1]。这些数据集显然是开源的，并且确实有许多可以轻松找到的许可，允许商业使用。不幸的是，我恰好选中了那几个找不到许可的少数数据集之一。但与其切换到另一个 Seaborn 数据集，我决定制作自己的合成数据。

### **什么是合成数据？**

IBM 的 Kim Martineau 将合成数据定义为“在计算机上生成以增强或替换真实数据以改进 AI 模型、保护敏感数据和减轻偏差的信息”[2]。

合成数据可能*看起来*像真实世界事件的信息，**但并非如此**。这避免了许可问题，隐藏了专有数据，并保护了个人信息。

合成数据与匿名化或屏蔽数据不同，后者从实际事件中获取真实数据，并更改某些字段以使数据非归属化。如果你在寻找如何匿名化数据中的姓名，可以在这里阅读[关于姓名匿名化的指南](https://medium.com/towards-data-science/how-to-quickly-anonymize-personal-names-in-python-6e78115a125b)。

合成数据不需要完美。在我的[上一篇文章](https://medium.com/towards-data-science/get-the-most-from-pandas-groupby-fa2b6db3eccc)的使用案例中，我正在编写一个关于如何使用 Python GroupBy()函数的指南。我需要的只是一个包含数值数据、分类数据以及读者可以理解的领域（在这种情况下，是学生的测试分数和成绩）的数据集，以帮助我传达信息。基于那篇文章的工作，以下我将提供一个构建你自己的合成数据集的指南。

### 代码：

在本指南中使用的完整 Python 代码的 Jupyter 笔记本可在[链接的 GitHub 页面](https://github.com/kurtklingensmith/SyntheticData)找到。下载或克隆存储库以继续操作！

代码需要以下库：

```py
# Data Handling
import pandas as pd
import numpy as np

# Data visualization
import plotly.express as px

# Anonymizer:
from faker import Faker
```

## 1. 构建学生测试分数数据框

在进入代码之前，让我们先应用一些领域知识来了解学生测试分数数据可能涉及的内容：

+   学生信息

+   班级数据

+   测试分数

+   总分和成绩

让我们从为我们的合成数据创建学生群体开始。使用[faker 库](https://pypi.org/project/Faker/)和以下代码生成我们的学生姓名[3]：

```py
from faker import Faker
faker = Faker()

# Create a list of Students:
fake_names = [faker.name() for x in range (100)]
df = pd.DataFrame(fake_names, columns = ['Student'])

# Add age:
df['Age'] = np.random.randint(20, 25, df.shape[0])

df.head()
```

结果是 100 行随机的学生姓名和年龄。年龄是通过[numpy random.randint()函数](https://numpy.org/doc/stable/reference/random/generated/numpy.random.randint.html) [4]随机整数在 20 到 25 之间选择的。结果是：

![作者截图。](img/01d799b8f2d3a88a6aaa0bc132e6f83b.png)

作者截图。

一个班级有一百名学生太多了；让我们将这个班级分成三个时段：上午、下午和晚上。以下代码使用[numpy 的 random.choice()函数](https://numpy.org/doc/stable/reference/random/generated/numpy.random.choice.html) [5]随机将学生分配到三个班级时段[5]：

```py
# Define Class Session:
testTime = ['Morning', 'Afternoon', 'Evening']
df['ClassSession'] = np.random.choice(testTime, size=len(df))

df.head()
```

![作者截图。](img/9110151eff64ac7e264c4bc94c41728b.png)

作者截图。

现在我们有了学生的基本数据框，包括他们的年龄和班级会议。让我们接下来添加一些测试分数！

## 2. 生成测试分数

假设测试分数通常遵循正态分布。我们可以使用[numpy random.normal()函数](https://numpy.org/doc/stable/reference/random/generated/numpy.random.normal.html) [6]和[numpy clip()函数](https://numpy.org/doc/stable/reference/generated/numpy.clip.html) [7]来生成测试分数，如下面的代码所示：

```py
# Morning Score Test 1:

low = 0
high = 100

mean = 85
scale = 8
size = len(df[df['ClassSession'] == 'Morning'])

values = np.random.normal(mean, scale, size)
df.loc[df['ClassSession'] == 'Morning', 'Test1'] = np.clip(values, low, high).astype(int)
```

Numpy 的 random.normal()函数接受均值、尺度（或标准差）和大小作为输入。在这个例子中，我选择了 85 分的均值，大小定义为上午班级会议的学生人数。尺度，或标准差，定义了数据的分布范围。

numpy 的 random.normal()函数返回的值随后通过 clip()函数进行裁剪，该函数将“超出区间…的值裁剪到区间边缘” [8]。例如，假设从 random.normal()返回的值是 103；numpy clip()将根据设置的参数 0（低）和 100（高）将该值更改为 100，这是我们每个测试允许的分数范围。

添加.astype(int)将 random.normal()的浮点输出格式化为整数。这些值返回到一个新的列，Test1，用于上午时段的学生。让我们再重复两次，给上午时段总共三个测试：

```py
# Morning Score Test 2:

mean = 74
scale = 7
size = len(df[df['ClassSession'] == 'Morning'])

values = np.random.normal(mean, scale, size)
df.loc[df['ClassSession'] == 'Morning', 'Test2'] = np.clip(values, low, high).astype(int)

# Morning Score Test 3:

mean = 89
scale = 5
size = len(df[df['ClassSession'] == 'Morning'])

values = np.random.normal(mean, scale, size)
df.loc[df['ClassSession'] == 'Morning', 'Test3'] = np.clip(values, low, high).astype(int)
```

为了说明选择不同的均值和尺度如何影响测试分数的分布，运行以下代码：

```py
# Show example of Morning Session test score distribution: 
morningScores = df[df['ClassSession'] == 'Morning'][['Test1', 'Test2', 'Test3']]

morningScores.plot.kde(figsize=(15,9));
```

输出如下：

![作者截图。](img/fe944aa3877272dc7c763a7b5bb405f2.png)

作者截图。

上面的核密度估计（KDE）图迅速显示了我们对均值和尺度各种输入对 numpy random.normal()输出的影响。注意 Test3 的较小尺度如何导致分数分布更紧密。

让我们为下午班级重复这个过程：

```py
# Afternoon Score Test 1:

low = 0
high = 100

mean = 78
scale = 5
size = len(df[df['ClassSession'] == 'Afternoon'])

values = np.random.normal(mean, scale, size)
df.loc[df['ClassSession'] == 'Afternoon', 'Test1'] = np.clip(values, low, high).astype(int)

# Afternoon Score Test 2:

mean = 71
scale = 9
size = len(df[df['ClassSession'] == 'Afternoon'])

values = np.random.normal(mean, scale, size)
df.loc[df['ClassSession'] == 'Afternoon', 'Test2'] = np.clip(values, low, high).astype(int)

# Afternoon Score Test 3:

mean = 85
scale = 8
size = len(df[df['ClassSession'] == 'Afternoon'])

values = np.random.normal(mean, scale, size)
df.loc[df['ClassSession'] == 'Afternoon', 'Test3'] = np.clip(values, low, high).astype(int)
```

现在让我们添加晚上的分数：

```py
# Evening Score Test 1:

low = 0
high = 100

mean = 74
scale = 7
size = len(df[df['ClassSession'] == 'Evening'])

values = np.random.normal(mean, scale, size)
df.loc[df['ClassSession'] == 'Evening', 'Test1'] = np.clip(values, low, high).astype(int)

# Evening Score Test 2:

mean = 70
scale = 6
size = len(df[df['ClassSession'] == 'Evening'])

values = np.random.normal(mean, scale, size)
df.loc[df['ClassSession'] == 'Evening', 'Test2'] = np.clip(values, low, high).astype(int)

# Evening Score Test 3:

mean = 81
scale = 9
size = len(df[df['ClassSession'] == 'Evening'])

values = np.random.normal(mean, scale, size)
df.loc[df['ClassSession'] == 'Evening', 'Test3'] = np.clip(values, low, high).astype(int)
```

我们现在有一个包含学生姓名、年龄、课程课时和来自三个不同测试的正态分布测试分数的数据框，每个课程课时和测试的表现略有不同。结果数据框如下所示：

![作者截图](img/02f2073a7d811a8a62003fb8e0616d68.png)

作者截图。

### 2.1. 自定义测试分数

让我们在数据中添加一些自定义测试分数，看看我们是否能生成一些异常值。覆盖一些学生分数很简单：

```py
# Add a top performer to the Evening Class:
df.iloc[df.index[df['ClassSession'] == 'Evening'][0], 3] = 88
df.iloc[df.index[df['ClassSession'] == 'Evening'][0], 4] = 90
df.iloc[df.index[df['ClassSession'] == 'Evening'][0], 5] = 95

# Add a poor performer to the Morning Class:
df.iloc[df.index[df['ClassSession'] == 'Morning'][0], 3] = 61
df.iloc[df.index[df['ClassSession'] == 'Morning'][0], 4] = 55
df.iloc[df.index[df['ClassSession'] == 'Morning'][0], 5] = 57

# Add a poor performer to the Afternoon Class:
df.iloc[df.index[df['ClassSession'] == 'Afternoon'][0], 3] = 50
df.iloc[df.index[df['ClassSession'] == 'Afternoon'][0], 4] = 61
df.iloc[df.index[df['ClassSession'] == 'Afternoon'][0], 5] = 75
```

在上述代码中，晚班数据框中的第一个学生现在成为一致的高表现者，而上午和下午班数据框中的第一个学生则成为一致的低表现者。

## 3. 其他功能

现在我们有了所有的测试分数，还有一些额外的功能要添加，比如最终成绩，这是三个测试分数的平均值：

```py
# Determine Course Grade:
df['Grade'] = df[['Test1', 'Test2', 'Test3']].mean(axis = 1).round(1)
```

此外，我们还可以分配一个最终的成绩等级：

```py
# Define Letter Grade:
df['LetterGrade'] = ['A' if x >= 90 else
                     'B' if x >= 80 else
                     'C' if x >= 70 else
                     'D' if x >= 60 else
                     'F' for x in df['Grade']]
```

我们还可以标记一个学生为通过或未通过。让我们将及格的阈值设置为 70：

```py
# Pass or Fail:
df['CoursePass'] = ['Yes' if x >= 70 else
                    'No' for x in df['Grade']]
```

现在我们有了完整的数据框，其外观如下所示：

![作者截图](img/42dc071fe2c3649d0220796d67906f56.png)

作者截图。

不要忘记将其保存为 CSV 格式：

```py
# Export to CSV:
df.to_csv('StudentData.csv', index = False)
```

## 4. 示例用例

让我们在某人撰写关于如何使用 Plotly Express 进行数据可视化的 Towards Data Science 文章的用例中测试我们的数据 [9]。使用我们的合成数据，我们可以自由地创建一些可视化：

```py
# Visualize Grade Distributions:

plot = px.box(df, x='ClassSession', y='Grade', color='ClassSession')
plot.update_layout(
    title={'text': "Distribution of Final Grades by Class Session",
           'xanchor': 'center',
           'yanchor': 'top',
           'x': 0.45},
    legend_title_text='Class Session',
    xaxis_title='',
    yaxis_title='Final Grade')
plot.show()
```

![作者截图](img/433a0c16eeaa6bed94369a92b79890c8.png)

作者截图。

另一个：

```py
# Plot of Student Test Grades by Class Session:

df = df.sort_values(by='Grade', ascending=False)

plot = px.scatter(df, x='Student',
                  y=['Test1', 'Test2', 'Test3'],
                  color = "ClassSession")
plot.update_layout(
    title={'text': "Students versus Test Scores by Class Session",
           'xanchor': 'center',
           'yanchor': 'top',
           'x': 0.5},
    xaxis_title='',
    yaxis_title='Test Scores')
plot.show()
```

![作者截图](img/61a9f5e186f3d159c70c8afdd12f7495.png)

作者截图。

尝试使用不同的均值和尺度重新运行代码，看看它如何影响可视化和分类性能。

## 5. 结论

创建合成数据的好处包括保护个人和专有信息，以及避免与数据所有权和许可相关的法律问题。然而，需要注意的是，并非所有合成数据都能完美地代表其试图表示的数据。

在上述示例中，我们做出了几个假设（测试分数呈正态分布），并且还手动注入了一些高分数和低分数的测试分数，但现实世界的学生表现可能并不总是符合这些假设。此外，请记住，上述创建的数据是通过相对简单的方法完成的；对于复杂用例，可能需要更高级的统计建模来生成合成数据。

然而，合成数据通过展示数据创建过程并支持一个假设的使用案例，即展示用于数据科学文章的 Plotly 可视化，仍然实现了本文的目标。负责创建合成数据的数据科学家必须确保数据创建背后的方法论足够稳健，以便数据对特定问题或用例有用。 

随意[下载或克隆代码](https://github.com/kurtklingensmith/SyntheticData)并创建你自己的合成数据！

### 参考文献：

[1] Seaborn, [Seaborn：统计数据分析可视化](https://seaborn.pydata.org) (2024).

[2] IBM, [什么是合成数据？](https://research.ibm.com/blog/what-is-synthetic-data) (2023).

[3] Faker PyPI, [Faker 13.0](https://pypi.org/project/Faker/) (2022).

[4] NumPy, [Numpy.random.randint](https://numpy.org/doc/stable/reference/random/generated/numpy.random.randint.html), (2024).

[5] NumPy, [Numpy.random.choice](https://numpy.org/doc/stable/reference/random/generated/numpy.random.choice.html), (2024).

[6] NumPy, [Numpy.random.normal](https://numpy.org/doc/stable/reference/random/generated/numpy.random.normal.html), (2024).

[7] NumPy, [Numpy.clip](https://numpy.org/doc/stable/reference/generated/numpy.clip.html), (2024).

[8] NumPy, [Numpy.clip](https://numpy.org/doc/stable/reference/generated/numpy.clip.html), (2024).

[9] Plotly, [Python 中的 Plotly Express](https://plotly.com/python/plotly-express/) (2024).
