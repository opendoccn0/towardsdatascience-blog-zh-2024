# 循环编码：一种针对时间序列特征的 One-Hot 编码的替代方案

> 原文：[`towardsdatascience.com/cyclical-encoding-an-alternative-to-one-hot-encoding-for-time-series-features-4db46248ebba`](https://towardsdatascience.com/cyclical-encoding-an-alternative-to-one-hot-encoding-for-time-series-features-4db46248ebba)

循环编码：一种针对时间序列特征的 One-Hot 编码的替代方案

当涉及到训练时间序列的机器学习模型时，你通常会寻找以下时间特征：

+   小时

+   星期几

+   月份

+   年份或星期

+   等等。

将你的时间戳列转换为这些类型的特征相当容易。在确保你已经将时间列转换为 datetime 对象（使用 pd.to_datetime）之后，你可以使用.dt 提取一系列时间序列特征。

```py
df['Hour']=df['Datetime'].dt.hour
df['Month']=df['Datetime'].dt.month
df['Dayofweek']=df['Datetime'].dt.dayofweek
```

为了参考，我将在这个例子中使用的数据集是来自 Kaggle 的每小时能源消耗数据集（[CC0 公共领域许可](https://creativecommons.org/publicdomain/zero/1.0/)）。能源消耗数据集通常是时间序列的，目标最终是使用历史数据预测未来的消耗，因此这是一个很好的用例。尽管温度、湿度和风速等外部特征也可能影响能源消耗，但在这里我将专注于提取和转换时间序列特征。

![图片由作者提供](img/df26a3150e243ee593077fd5e28e03e2.png)

图片由作者提供

很酷——现在你已经从几乎没有可用的特征变成了 3 个。

但不要这么快！正如我们所知，在机器学习方面，我们不能直接将这些特征传递给我们的模型。大多数模型，如果给出这些输入，会将它们解释为数值特征——而现实是时间序列特征不是数值的，它们是分类的。

例如，在能源消耗方面，一天中存在某些高峰时段，此时消耗更高。也有特定的时段，消耗较低。每个小时在某种程度上都是其自己的类别。

通过放大这个数据集的特定部分，我们可以看到这一点。整个一天中都有明显的消耗模式——使用量通常在相同的小时（下午 5-6 点）达到峰值，而在早上 5-7 点最低。

![图片由作者提供](img/45b4cbe9755b7e772bca4133346ad73d.png)

图片由作者提供

显然，这些模式与其他特征（如年中的月份和时间、星期几）有复杂的相互作用，这就是为什么我们试图将尽可能多的信息包含到我们的模型中。

那我们该如何做呢？如果你像大多数人一样，你很早就了解到分类特征需要以某种其他格式进行**编码**，以便模型正确理解它们。最著名的方法是 One-Hot 编码。

独热编码简单且易于实现。它基本上会问，对于一天中的任何给定小时（或月份、日等），“它是第 n 个小时/日/月吗”？并使用二进制 0 或 1 变量来回答这个问题。它对每种类别都这样做。所以，对于 1 个原始的 day_of_week 特征，你将会有 7 个编码的特征（代表一周中的 7 天）：

+   is_day_1

+   is_day_2

+   is_day_3

+   is_day_4

+   is_day_5

+   is_day_6

+   is_day_7

在 Python 中，最简单的方法是使用 pd.get_dummies：

```py
columns_to_encode = ['Hour', 'Month', 'Dayofweek']

df = pd.get_dummies(df, columns=columns_to_encode)
```

这将生成新的功能集。

![图片由作者提供](img/3c3a2e3491b17a88f873e7ba3ad6a31c.png)

图片由作者提供

如您所见，这有很多特征。我们从拥有 3 列（小时、月份、星期几）变成了超过 40 列。当你添加越来越多的需要编码的时间序列特征时，这可能会变得越来越混乱。如果你想要做诸如在数据库中存储/保存特征或可视化特征重要性（而不想有一个极其杂乱的图表）的事情，那么跟踪所有这些特征可能会变得很困难。

### 一种替代方案：循环编码

时间序列特征本质上是循环的。当时钟敲响 24:00（午夜）时，新的一天开始，下一个小时是 1:00（凌晨 1 点）。尽管从数字上看 1 和 24 是最远的，但 1 和 24 一样接近，因为它们处于一个循环中。

因此，另一种以数值形式表示时间序列特征的方法是将时间戳转换为正弦和余弦变换。这实际上会告诉你一天中的时间、一周中的时间或一年中的时间。

与将日期时间值转换为分类特征（如我们使用独热编码所做的那样）不同，我们将它们转换为数值特征，其中某些值彼此更接近（例如 12AM 和 1AM），而其他值则更远（例如 12AM 和中午 12 点）。当我们进行独热编码时，这类信息会丢失。

正弦和余弦来自单位圆，其想法是将时间戳映射到由正弦和余弦坐标表示的圆上。想象一下圆的右侧是起点（在下面的图表中用 0 表示）或实际 24 小时时间尺度上的 00:00（午夜），我们将将其分为 4 个 6 小时的地标，以便能够将小时映射到圆上。

当你逆时针向上移动到单位圆上时，它增加到 π/2（或 90 度），这相当于早上 6 点，π（180 度）或中午 12 点，3π/2 或下午 6 点，最后在午夜 12 点回到 0。任何两个这些地标之间的每个时间点都有其独特的坐标。这样，我们可以使用正弦和余弦来表示 24 小时的日周期。

![基本单位圆。图片由作者提供](img/ecac856509c4105f57e7920b143b42d5.png)

基本单位圆。图片由作者提供

同样，可以对其他循环进行操作，例如一周的时间或一年中的时间。

在 Python 中实现这一点，你需要首先将 datetime（在我这个例子中是每小时的时间戳）转换为数值变量。通过将此列转换为 pd.Timestamp.timestamp 对象，我们将每个时间戳转换为**Unix 时间**（自 1970 年 1 月 1 日以来经过的秒数）。

现在，你可以将这个数值列转换为正弦和余弦特征。

```py
# Convert datetime into a numerical seconds timestamp object 
# (tells you the date/time in seconds)
timestamp_s = df['Datetime'].map(pd.Timestamp.timestamp)

# Get the number of seconds for each time period
day = 24*60*60
week = day*7
year = day*(365.2425)

# Transform using sin and cos
# Time of day
df['Day_sin'] = np.sin(timestamp_s * (2 * np.pi / day))
df['Day_cos'] = np.cos(timestamp_s * (2 * np.pi / day))

# Time of week
df['Week_sin'] = np.sin(timestamp_s * (2 * np.pi / week))
df['Week_cos'] = np.cos(timestamp_s * (2 * np.pi / week))

# Time of year
df['Year_sin'] = np.sin(timestamp_s * (2 * np.pi / year))
df['Year_cos'] = np.cos(timestamp_s * (2 * np.pi / year))
```

广义上，这里发生的事情是这样的：首先，我们将时间戳从秒转换为弧度。2 *np.pi 部分是因为一个完整圆/周期中有 2 * pi 弧度。转换后你除以的周期是周期的时间长度（日、周或年）。接下来，我们通过乘以弧度数将每个时间戳映射到表示其在周期中位置的唯一角度。

例如，如果周期是日，那么一天开始的时间戳会被映射到 0 弧度，一天中点的时间戳会被映射到 np.pi 弧度，而一天结束的时间戳会被映射到 2 * np.pi 弧度。

最后，我们取计算结果的正弦和余弦值，以得到单位圆上的实际 x 和 y 坐标值。这些值总是在-1 和 1 之间。

使用这种方法，每个原始时间序列特征（例如，一天中的小时、一周中的天数、一年中的月份）现在只映射到 2 个新特征（原始特征的正弦和余弦），而不是 24、7、12 等。

### 这种方法的缺点

在使用这种方法时，需要小心。尽管它非常方便和高效，但也有一些缺点和考虑因素：

+   One-hot encoding could work better for datasets which have more consistently different values based on specific hours, months, etc. – for example a dataset where the usage overwhelmingly peaks at 12PM or during a certain month. In datasets where there is more of a range (12PM-2PM), a more fluid approach like cyclical encoding could be more accurate.

+   这种编码方式对深度学习/神经网络工作得很好，但可能不适合像随机森林这样的树分割算法。原因在于，一个通常代表 1 个特征的单一时间戳被分割成 2 个特征，而基于树的算法是逐个特征进行分割决策的。因此，当实际上它们是一个对应于 1 个原始特征的坐标对时，模型将分别处理这 2 个特征。

然而，这并不意味着你永远不能在基于树的算法中使用循环编码。我实际上在随机森林模型中使用过这种编码，并且取得了良好的结果。这实际上将取决于你的数据集，因此仍然在交叉验证和最终保留测试集上运行指标以确保是很重要的。

此外，在决定使用哪种编码之前，比较 one-hot 编码结果和循环编码结果是重要的。

### 参考文献

1.  P. Bescond, [循环特征编码，是时候了！](https://towardsdatascience.com/cyclical-features-encoding-its-about-time-ce23581845ca) (2020 年), Towards Data Science

1.  R. Mulla, [每小时能耗](https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption/data) (2022 年 8 月), 从 Kaggle 检索于 2024 年 5 月

1.  TensorFlow, [时间序列预测](https://www.tensorflow.org/tutorials/structured_data/time_series#feature_engineering) (2024 年), TensorFlow Core
