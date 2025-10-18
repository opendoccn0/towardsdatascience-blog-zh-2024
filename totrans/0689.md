# 介绍 pandas 中的时间序列

> 原文：[`towardsdatascience.com/introducing-time-series-in-pandas-09c7cab569b4`](https://towardsdatascience.com/introducing-time-series-in-pandas-09c7cab569b4)

### 快速成功数据科学

![Panda 时间，由 DALL-E3 创作](img/5b38f265b3d3e44588940538c3d2b399.png)

Panda 时间，由 DALL-E3 创作

以时间索引为参考的数据称为*时间序列*。想想股票价格、温度读数和谷歌趋势。虽然我不知道有人*喜欢*处理时间序列，但 Python 尽力使其尽可能简单。

Python 及其 pandas 数据分析库将日期和时间视为特殊的对象，这些对象“了解”格里高利历、六十进制（基数为 60）的时间系统、时区、夏令时、闰年等机制。原生 Python 通过其`[datetime](https://docs.python.org/3/library/datetime.html)`模块支持时间序列，而 pandas 则侧重于使用日期数组，例如 DataFrame 中的索引或列。

在本篇*快速成功数据科学*文章中，我们将回顾 pandas 如何处理日期和时间。目标是向您介绍在 pandas 中处理时间序列的基础知识，并使您对该主题熟练。要了解更多细节，您可以访问 pandas[用户指南](https://pandas.pydata.org/docs/user_guide/timeseries.html)。如果您需要安装 pandas，请参阅[入门指南](https://pandas.pydata.org/docs/getting_started/index.html)。

* * *

## pandas 中的时间概念

如您所预期，pandas 在处理时间序列方面具有广泛的功能。此功能基于 NumPy 的`datetime64`和`timedelta64`数据类型，具有纳秒级分辨率。

此外，还从许多其他 Python 库中整合了功能，并开发了新的功能。使用 pandas，您可以加载时间序列；将数据转换为正确的日期时间格式；生成日期时间的范围；对固定频率和不规则频率的数据进行索引、合并和重采样；等等。

pandas 库使用四个通用的时间相关概念。这些是*日期时间*、*时间增量*、*时间跨度*和*日期偏移量*。除了日期偏移量外，每个时间概念都有一个*标量类*用于单个观察值和一个相关的*数组类*，它作为索引结构。

![pandas 中的时间相关概念（来自 Python Tools for Scientists）](img/31f9e58c2c29534bfa8a9f5eb0a5e3e0.png)

pandas 中的时间相关概念（来自[Python Tools for Scientists](https://a.co/d/1KKIDlY)）

*日期时间*表示一个特定的日期和时间，并支持时区。它与 Python 标准库中的`datetime.datetime`类似。

*时间增量*是一个绝对时间长度，类似于标准库中的`datetime.timedelta`。

*时间跨度*是由一个时间点及其关联的频率（每日、每月等）定义的时期。

*日期偏移量*表示一个尊重日历算术的相对时间长度。

在接下来的部分中，我们将探讨这些各种概念及其创建方法。有关更多详细信息，您可以访问官方 [文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html)。

* * *

## 解析时间序列信息

要创建表示特定事件时间的戳，使用 `Timestamp` 类（如下所示在 Jupyter QT 控制台中）：

```py
In [1]: import pandas as pd

In [2]: ts = pd.Timestamp('2021-02-23 00:00:00')

In [3]: ts
Out[3]: Timestamp('2021-02-23 00:00:00')
```

同样，要创建一个 `DatetimeIndex` 对象，使用 `DatetimeIndex` 类：

```py
In [4]: dti = pd.DatetimeIndex(['2022-03-31 14:39:00', 
                        '2022-04-01 00:00:00'])

In [5]: dti
Out[5]: DatetimeIndex(['2022-03-31 14:39:00', '2022-04-01 00:00:00'], 
                      dtype='datetime64[ns]', freq=None)
```

对于现有数据，`[to_datetime()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.to_datetime.html)` 方法将标量、数组类似、字典类似和 pandas 系列或 DataFrame 对象转换为 pandas `datetime64[ns]` 对象。这使得您可以从各种来源和格式轻松解析时间序列信息。

要了解我在说什么，在控制台或终端中输入以下内容：

```py
In [6]: import numpy as np
   ..:  from datetime import datetime
   ..:  import pandas as pd

In [7]: dti = pd.to_datetime(["2/23/2021",
                      np.datetime64("2021-02-23"),
                      datetime(2022, 2, 23)])

In [8]: dti
Out[8]: DatetimeIndex(['2021-02-23', '2021-02-23', '2022-02-23'], 
dtype='datetime64[ns]', freq=None)
```

在此示例中，我们将三个不同格式的日期列表传递给 `to_datetime()` 方法。这些包括一个字符串、一个 NumPy `datetime64` 对象和一个 Python `datetime` 对象。该方法返回一个 pandas `DatetimeIndex` 对象，该对象始终以 ISO 8601 格式（年-月-日）将日期存储为 `datetime64[ns]` 对象。

此方法可以接受时间以及日期：

```py
 In [9]: dates = ['2022-3-31 14:39:00',
                 '2022-4-1 00:00:00',
                 '2022-4-2 00:00:20',
                 '']

In [10]: dti = pd.to_datetime(dates)

In [11]: dti
Out[11]: DatetimeIndex(['2022-03-31 14:39:00', '2022-04-01 00:00:00',
                        '2022-04-02 00:00:20', 'NaT'],
                       dtype='datetime64[ns]', freq=None)
```

在此示例中，我们传递了一个包含日期和时间的列表，它们都被正确转换。请注意，我们在列表末尾包含了一个空项。`to_datetime()` 方法将此条目转换为 `NaT`（不是一个时间）值，它是 pandas `NaN`（不是一个数字）的时间戳等价物。

`to_datetime()` 方法也适用于 pandas DataFrame。让我们看看一个例子，其中你记录了（在一个类似于 Excel 的电子表格中）一个野生动物摄影机捕捉到的日期和时间。你已经将电子表格导出为 *.csv* 文件，现在你想使用 pandas 加载并解析它。要创建 *.csv* 文件，在文本编辑器（如记事本或 TextEdit）中输入以下内容，然后将其保存为 _camera*1.csv*：

```py
Date,Obs
3/30/22 11:43 PM,deer
3/31/22 1:05 AM,fox
4/1/22 2:54 AM,cougar
```

回到控制台，输入以下内容以将文件作为 DataFrame 读取（替换为您的 *.csv* 文件路径）：

```py
In [12]: csv_df = pd.read_csv('C:/Users/hanna/camera_1.csv')

In [13]: csv_df
Out[13]: 
              Date  Obs
0 3/30/22 11:43 PM deer
1  3/31/22 1:05 AM fox
2   4/1/22 2:54 AM cougar
```

要将“日期”列转换为 ISO 8601 格式，输入以下内容：

```py
In [14]: csv_df['Date'] = pd.to_datetime(csv_df['Date'])

In [15]: csv_df
Out[15]: 
                 Date  Obs
0 2022-03-30 23:43:00 deer
1 2022-03-31 01:05:00 fox
2 2022-04-01 02:54:00 cougar
```

这些日期时间记录在东部美国时区，但该信息未进行编码。为了使日期时间具有意识，首先进行以下导入：

```py
In [16]: import pytz
```

接下来，将一个变量分配给 `pytz` `tzfile` 对象，然后将该变量传递给 `[tz_localize()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_localize.html)` 方法：

```py
In [17]: my_tz = pytz.timezone('US/Eastern')

In [18]: csv_df['Date'] = csv_df['Date'].dt.tz_localize(my_tz)
```

您可以在一行中完成所有这些操作，但使用 `my_tz` 变量可以使代码更易读，并且不太可能换行。为了检查结果，请打印“日期”列：

```py
In [19]: print(csv_df['Date'])
0 2022-03-30 23:43:00-04:00
1 2022-03-31 01:05:00-04:00
2 2022-04-01 02:54:00-04:00
Name: Date, dtype: datetime64[ns, US/Eastern]
```

虽然在 UTC 工作是个好主意，但拥有*有意义的*时间数据也同样重要。例如，你可能想研究这些动物在*本地时间*的捕猎时间，因此你想要保留在东部美国记录的时间。

在这种情况下，你将想要基于"Date"列创建一个新的"UTC 感知"列，这样你就可以兼得两者之优。因为"Date"列现在知道它的时间区，你必须使用`[tz_convert()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.dt.tz_convert.html)`而不是`tz_localize()`：

```py
In [20]: csv_df['Date_UTC'] = csv_df['Date'].dt.tz_convert(pytz.utc)

In [21]: print(csv_df[['Date', 'Date_UTC']])
                       Date                  Date_UTC
0 2022-03-30 23:43:00-04:00 2022-03-31 03:43:00+00:00
1 2022-03-31 01:05:00-04:00 2022-03-31 05:05:00+00:00
2 2022-04-01 02:54:00-04:00 2022-04-01 06:54:00+00:00
```

> 注意：要从日期时间中移除时区信息使其变为原生的，可以将`tz_convert()`方法的参数传递为`None`，如下所示：
> 
> `csv_df['Date'] = csv_df['Date'].dt.tz_convert(None)`.

最后，如果你查看`csv_df` DataFrame 的先前打印输出，你会看到索引值从 0 到 2。这是默认的，但你完全可以用`datetime`值作为索引。实际上，`datetime`索引在进行如绘图等活动时非常有用。所以，让我们将"Date_UTC"列设置为 DataFrame 的索引。

在控制台中输入以下内容：

```py
In [22]: csv_df = csv_df.set_index('Date_UTC')
Out[22]: 
                                         Date Obs
Date_UTC 
2022-03-31 03:43:00+00:00 2022-03-31 03:43:00 deer
2022-03-31 05:05:00+00:00 2022-03-31 05:05:00 fox
2022-04-01 06:54:00+00:00 2022-04-01 06:54:00 cougar
```

* * *

## 创建日期范围

在科学中，具有*固定*频率的时间序列在信号处理中采样波形、心理学中观察目标行为、经济学中记录股市变动以及交通运输工程中记录交通流量等工作中经常出现。不出所料，pandas 提供了标准化的频率和工具，用于生成、重采样和推断它们。

pandas 的`date_range()`方法返回一个具有固定频率的`DatetimeIndex`对象。要生成由天组成的索引，传递给它一个开始日期和结束日期，如下所示：

```py
In [23]: day_index = pd.date_range(start='2/23/21', end='3/1/21')

In [24]: day_index
Out[24]: 
DatetimeIndex(['2021-02-23', '2021-02-24', '2021-02-25', '2021-02-26',
'2021-02-27', '2021-02-28', '2021-03-01'],
dtype='datetime64[ns]', freq='D')
```

你也可以向`date_range()`传递一个开始日期或结束日期，以及要生成的周期数。在以下示例中，我们从某个观察的戳记开始，并请求六个周期：

```py
In [25]: day_index = pd.date_range(start='2/23/21 12:59:59', periods=6)

In [26]: day_index
Out[26]: 
DatetimeIndex(['2021-02-23 12:59:59', '2021-02-24 12:59:59',
'2021-02-25 12:59:59', '2021-02-26 12:59:59',
'2021-02-27 12:59:59', '2021-02-28 12:59:59'],
dtype='datetime64[ns]', freq='D')
```

注意，这六个日期时间代表从 12:59:59 开始的日期。通常，你希望日期从午夜开始，因此，pandas 提供了一个方便的`normalize`参数来调整这一点：

```py
In [27]: day_index_normal = pd.date_range(start='2/23/21 12:59:59',
     ..:                                  periods=6, 
     ..:                                  normalize=True)

In [28]: day_index_normal
Out[28]: 
DatetimeIndex(['2021-02-23', '2021-02-24', '2021-02-25', '2021-02-26',
'2021-02-27', '2021-02-28'],
dtype='datetime64[ns]', freq='D')
```

在将它们归一化到天之后，输出的`datetime64`对象不再包含时间组件。

默认情况下，`date_range()`方法假设你想要*每日*频率。然而，还有其他频率可供选择，其中许多是为商业应用设计的（如业务月的结束、业务年的结束等）。

以下表格列出了科学中更相关的某些时间序列频率。要查看包括金融频率在内的完整列表，请参阅“DateOffset 对象”[此处](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html)。

![一些有用的时间序列频率（来自 Python Tools for Scientists）](img/5e25e68c98714d995861c4d07ce19463.png)

一些有用的时间序列频率（来自[Python Tools for Scientists](https://a.co/d/1KKIDlY)）

要指定偏移类型，传递之前表格中的频率字符串别名作为`freq`参数。你还可以使用`tz`参数指定时区。以下是如何创建以 UTC 为参考的每小时频率的示例：

```py
In [29]: hour_index = pd.date_range(start='2/23/21', 
     ..:                            periods=6, 
     ..:                            freq='H', 
     ..:                            tz='UTC')

In [30]: hour_index
Out[30]: 
DatetimeIndex(['2021-02-23 00:00:00+00:00', '2021-02-23 01:00:00+00:00',
'2021-02-23 02:00:00+00:00', '2021-02-23 03:00:00+00:00',
'2021-02-23 04:00:00+00:00', '2021-02-23 05:00:00+00:00'],
dtype='datetime64[ns, UTC]', freq='H')
```

对于现有的时间序列，你可以使用`freq`属性检索其频率，如下所示：

```py
In [31]: hour_index.freq
Out[31]: <Hour>
```

之前表格中显示的频率代表*基本*频率。将这些视为构建块，用于创建如*双小时*这样的替代频率。要创建这个新频率，只需在`freq`参数中的`H`之前放置整数 2，如下所示：

```py
In [32]: bi_hour_index = pd.date_range(start='2/23/21', periods=6, freq='2H')

In [33]: bi_hour_index
Out[33]: 
DatetimeIndex(['2021-02-23 00:00:00', '2021-02-23 02:00:00',
'2021-02-23 04:00:00', '2021-02-23 06:00:00',
'2021-02-23 08:00:00', '2021-02-23 10:00:00'],
dtype='datetime64[ns]', freq='2H')
```

你还可以通过传递像‘2H30min’这样的频率字符串来组合偏移量，如下所示：

```py
In [34]: pd.date_range(start='2/23/21', periods=6, freq='2H30min')
Out[34]:
DatetimeIndex(['2021-02-23 00:00:00', '2021-02-23 02:30:00',
'2021-02-23 05:00:00', '2021-02-23 07:30:00',
'2021-02-23 10:00:00', '2021-02-23 12:30:00'],
dtype='datetime64[ns]', freq='150T')
```

* * *

## 创建周期

时间戳将数据与时间点关联。有时，数据会在某个时间段内保持不变，例如一个月，而你希望将数据与该间隔关联。

在 pandas 中，像一天、一个月、一年等这样的常规时间间隔由`[Period](https://pandas.pydata.org/docs/reference/api/pandas.Period.html)`对象表示。使用`period_range()`方法，可以将`Period`对象收集成序列以形成`PeriodIndex`。你可以使用`freq`关键字和之前表格中的频率别名来指定一个周期的时间跨度。

假设你想跟踪 2022 年 9 月的每日观察数据。首先，使用`period_range()`方法创建一个频率为天的时间周期：

```py
In [35]: p_index = pd.period_range(start='2022-9-1', 
     ..:                           end='2022-9-30', 
     ..:                           freq='D')
```

接下来，创建一个 pandas 序列，并使用 NumPy 的`random.randn()`方法实时生成一些假数据。请注意，数据点的数量必须等于索引中的天数：

```py
In [36]: ts = pd.Series(np.random.randn(30), index=p_index)

In [37]: ts
Out[37]: 
2022-09-01 0.412853
2022-09-02 0.350678
2022-09-03 0.086216

--snip--

2022-09-28 1.944123
2022-09-29 0.311337
2022-09-30 0.906780
Freq: D, dtype: float64
```

现在，你有一个按日组织的时间序列，用于 9 月份。

要通过其自身频率移动一个周期，只需添加或减去一个整数。以下是一个使用年跨度示例：

```py
In [38]: year_index = pd.period_range(2001, 2006, freq='A-DEC')

In [39]: year_index
Out[39]: PeriodIndex(['2001', '2002', '2003', '2004', '2005', '2006'], 
dtype='period[A-DEC]')

In [40]: year_index + 10
Out[40]: PeriodIndex(['2011', '2012', '2013', '2014', '2015', '2016'], 
dtype='period[A-DEC]')
```

使用频率`A-DEC`意味着每年代表 1 月 1 日至 12 月 31 日。添加`10`将周期向上移动 10 年。你只能在具有*相同*频率的`Period`对象之间执行这种算术运算。

以下是一个创建月度周期的示例：

```py
In [41]: month_index = pd.period_range('2022-01-01', '2022-12-31', freq='M')

In [42]: month_index
Out[42]: 
PeriodIndex(['2022-01', '2022-02', '2022-03', '2022-04', '2022-05', '2022-06', 
'2022-07', '2022-08', '2022-09', '2022-10', '2022-11', '2022-12'],
dtype='period[M]')
```

使用`[asfreq()](https://pandas.pydata.org/docs/reference/api/pandas.Period.asfreq.html)`方法，你可以将现有的周期转换为另一个频率。以下是一个示例，我们将`month_index`变量的周期转换为以每月第一小时为基准的小时：

```py
In [43]: hour_index = month_index.asfreq('H', how='start')

In [44]: hour_index
Out[44]: 
PeriodIndex(['2022-01-01 00:00', '2022-02-01 00:00', '2022-03-01 00:00',
'2022-04-01 00:00', '2022-05-01 00:00', '2022-06-01 00:00',
'2022-07-01 00:00', '2022-08-01 00:00', '2022-09-01 00:00',
'2022-10-01 00:00', '2022-11-01 00:00', '2022-12-01 00:00'],
dtype='period[H]')
```

* * *

## 创建时间差

`timedelta_range()`方法创建`TimedeltaIndex`对象。它的工作方式类似于`date_range()`和`period_range()`：

```py
In [45]: pd.timedelta_range(start='1 day', periods = 5)
Out[45]: TimedeltaIndex(['1 days', '2 days', '3 days', '4 days', '5 days'], 
dtype='timedelta64[ns]', freq='D')
```

在电视剧《迷失》中，一个角色不得不每 108 分钟输入一个代码并按下一个按钮来避免一些未知的灾难。使用`timedelta_range()`方法和频率参数，他可以围绕这个要求安排他的日程。假设他最后一次在午夜按下了按钮，他将不会得到很多不间断的睡眠：

```py
In [46]: pd.timedelta_range(start="1 day", end="2 day", freq="108min")
Out[46]: 
TimedeltaIndex(['1 days 00:00:00', '1 days 01:48:00', '1 days 03:36:00',
'1 days 05:24:00', '1 days 07:12:00', '1 days 09:00:00',
'1 days 10:48:00', '1 days 12:36:00', '1 days 14:24:00',
'1 days 16:12:00', '1 days 18:00:00', '1 days 19:48:00',
'1 days 21:36:00', '1 days 23:24:00'],
dtype='timedelta64[ns]', freq='108T')
```

* * *

## 使用偏移量移动日期

除了处理频率外，你还可以导入偏移量并使用它们来移动`Timestamp`和`DatetimeIndex`对象。以下是一个示例，其中我们导入了`Day`类并使用它来移动一个著名的日期：

```py
In [47]: from pandas.tseries.offsets import Day

In [48]: apollo_11_moon_landing = pd.to_datetime('1969, 7, 20')

In [49]: apollo_11_splashdown = apollo_11_moon_landing + 4 * Day()

In [50]: print(f"{apollo_11_splashdown.month}/{apollo_11_splashdown.day}")
7/24
```

你还可以导入`DateOffset`类，然后将时间段作为参数传递：

```py
In [51]: from pandas.tseries.offsets import DateOffset

In [52]: ts = pd.Timestamp('2021-02-23 09:10:11')

In [53]: ts + DateOffset(months=4)
Out[53]: Timestamp('2021-06-23 09:10:11')
```

`DateOffset`对象的一个优点是它们尊重夏令时转换。你只需要从`pandas.tseries.offsets`导入适当的类。以下是一个示例，展示了在美国中部时区跨越春分夏令时转换时移动一个小时：

```py
In [54]: from pandas.tseries.offsets import Hour

In [55]: pre_dst_date = pd.Timestamp('2022-03-13 1:00:00', tz='US/Central')

In [56]: pre_dst_date
Out[56]: Timestamp('2022-03-13 01:00:00-0600', tz='US/Central')

In [57]: post_dst_date = pre_dst_date + Hour()

In [58]: post_dst_date
Out[58]: Timestamp('2022-03-13 03:00:00-0500', tz='US/Central')
```

注意，最终日期时间（`03:00:00`）比起始日期时间（`01:00:00`）晚*两小时*，即使你只移动了*一小时*。这是由于跨越了夏令时转换。

沿着这个思路，即使两个时间序列在不同的时区，你也可以将它们组合起来。结果将是 UTC 时间，因为 pandas 自动跟踪每个时间序列的等效 UTC 时间戳。要查看可用的偏移量列表，请访问[文档](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.tseries.offsets.DateOffset.html)。

* * *

## 时间序列的索引和切片

当你处理时间序列数据时，通常使用时间组件作为序列或 DataFrame 的*索引*，以便你可以根据时间元素进行操作。在这里，我们创建了一个序列，其索引表示时间序列，其数据是整数 0 到 9：

```py
In [59]: ts = pd.Series(range(10), index=pd.date_range('2022', 
     ..:                                               freq='D', 
     ..:                                               periods=10))

In [60]: ts
Out[60]: 
2022-01-01 0
2022-01-02 1
2022-01-03 2
2022-01-04 3
2022-01-05 4
2022-01-06 5
2022-01-07 6
2022-01-08 7
2022-01-09 8
2022-01-10 9
Freq: D, dtype: int64
```

即使索引现在是日期，你仍然可以像使用整数索引一样对序列进行切片和切块。例如，要选择每隔一行，请输入以下内容：

```py
In [61]: ts[::2]
Out[61]: 
2022-01-01 0
2022-01-03 2
2022-01-05 4
2022-01-07 6
2022-01-09 8
Freq: 2D, dtype: int64
```

要选择与 1 月 5 日相关的数据，请使用该日期索引序列：

```py
In [62]: ts['2022-01-05']
Out[62]: 4
```

便利的是，你不需要以输入日期相同的格式输入日期。任何可以解释为日期的字符串都可以：

```py
In [63]: ts['1/5/2022']
Out[63]: 4

In [64]: ts['January 5, 2022']
Out[64]: 4
```

*重复*的日期将生成一个显示与该日期相关所有值的序列切片。同样，你将看到使用相同语法索引的 DataFrame 中的所有行：*dataframe*`.loc[`_’datetime*index’*`]`。

此外，如果你有一个跨越多年的时间序列，你可以根据年份进行索引，检索包含该年份的所有索引和数据。这也适用于其他时间段，如月份。切片的工作方式相同。你可以使用时间序列中未明确包含的时间戳，例如`2021–12–31`：

```py
In [65]: ts['2021-12-31':'2022-1-2']
Out[65]: 
2022-01-01 0
2022-01-02 1
Freq: D, dtype: int64
```

在这种情况下，我们以 2021 年 12 月 31 日作为索引开始，这个日期早于时间序列中的日期。

> 注意：请记住，pandas 基于 NumPy，因此切片创建的是*视图*而不是*副本*。你对视图执行的任何操作都会更改源序列或 DataFrame。

如果你希望日期时间组件是数据而不是索引，则在创建序列时省略索引参数：

```py
In [66]: pd.Series(pd.date_range('2022', freq='D', periods=3))
Out[66]: 
0 2022-01-01
1 2022-01-02
2 2022-01-03
dtype: datetime64[ns]
```

结果是一个具有整数索引并将日期视为数据的 pandas 序列。

* * *

## 时间序列重采样

将时间序列的频率转换为不同频率的过程称为 *重采样*。这可能涉及 *降采样*，通过将数据聚合到较低的频率，可能为了减少内存需求或查看数据中的趋势；*升采样*，其中你移动到较高的频率，可能为了允许在不同分辨率的数据集之间进行数学运算；或者简单的 *重采样*，其中你保持相同的频率，但将锚点从，比如说，年初（`AS-JAN`）更改为年末（`A-JAN`）。

在 pandas 中，通过在 pandas 对象上调用 `resample()` 方法并使用点符号来完成重采样。其中一些常用参数列在下面的表中。要查看完整列表，请访问 [文档](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.resample.html)。序列和数据框对象使用相同的参数。

![pandas resample() 方法的有用参数（来自 Python Tools for Scientists）](img/ae0d6b33b872a19936d7c1c1c40783f3.png)

pandas resample() 方法的有用参数（来自 [Python Tools for Scientists](https://a.co/d/1KKIDlY)）

* * *

## 升采样

升采样指的是将重采样到 *较短* 的时间跨度，例如从每日到每小时。这会创建带有 `NaN` 值的桶，必须填充这些值；例如，与向前填充和向后填充方法 `ffill()` 和 `bfill()` 一样。这个两步过程可以通过将重采样和填充方法的调用链接在一起来完成。

为了说明，让我们创建一个具有年度值的玩具数据集并将其扩展到季度值。当，比如说，生产目标每年都在增加，但必须跟踪季度生产进度时，这可能是有必要的。在控制台中输入以下内容：

```py
In [67]: import pandas as pd

In [68]: dti = pd.period_range('2021-02-23', freq='Y', periods=3)

In [69]: df = pd.DataFrame({'value': [10, 20, 30]}, index=dti)

In [70]: df.resample('Q').ffill()
```

在导入 pandas 后，创建一个名为 `dti` 的年度 `PeriodIndex`。然后，创建数据框并将一个包含列表形式的值的字典传递给它。然后，将 `index` 参数设置为 `dti` 对象。调用 `resample()` 方法并传递 `Q`（季度），然后调用 `ffill()` 方法，将其链接到末尾。

下一个图中展示了此代码的结果，从左到右显示原始数据框、重采样结果和填充结果。原始年度值以粗体显示。

![使用 resample() 后跟 ffill() 将具有年度范围的 DataFrame 重采样为季度范围（来自 Python Tools for Scientists）](img/ad69a5f78aca0ef613b7592cbb29e722.png)

使用 resample() 后跟 ffill() 将具有年度范围的 DataFrame 重采样为季度范围（来自 [Python Tools for Scientists](https://a.co/d/1KKIDlY)）

`resample()` 方法构建新的季度指数，并用 `NaN` 值填充新行。调用 `ffill()` 会向前填充空行。你在这里所说的意思是，“每年第一季度（Q1）的值将用于该年内所有季度。”

填充前值（Backfilling）做的是相反的操作，并假设每年开始（Q1）的值应适用于上一年的季度（*不包括*上一年的第一季度）：

```py
In [71]: df.resample('Q').bfill()
```

以下图示描述了此代码的执行过程。再次强调，原始年度值以粗体显示。

![使用 resample() 后跟 bfill() 将具有年度范围的 DataFrame 重新采样为季度范围（来自 Python Tools for Scientists）](img/7fce7f21602d439af12eef2b4ba8d334.png)

使用 resample() 后跟 bfill() 将具有年度范围的 DataFrame 重新采样为季度范围（来自 [Python Tools for Scientists](https://a.co/d/1KKIDlY)）

在这种情况下，与第一季度相关联的值被 "填充" 到前三个季度。然而，你必须小心，因为可能会出现 "剩余" 的 NaN 值。你可以在前一个图中的右侧 DataFrame 的值列的末尾看到这些值。最后三个值保持不变，因为没有 2024Q1 的数据来设置值。

为了填充缺失的数据，我们假设每个季度的值增加 10，然后使用 `fillna()` 方法链式连接到代码的末尾重新运行代码。传递 40 以填充剩余的空缺：

```py
In [72]: df.resample('Q').bfill().fillna(40)
Out[72]: 
      value
2021Q1 10.0
2021Q2 20.0
2021Q3 20.0
2021Q4 20.0
2022Q1 20.0
2022Q2 30.0
2022Q3 30.0
2022Q4 30.0
2023Q1 30.0
2023Q2 40.0
2023Q3 40.0
2023Q4 40.0
```

`bfill()` 和 `ffill()` 都是 `fillna()` 方法的同义词。你可以在这里了解更多信息 [这里](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.fillna.html)。

* * *

## 下采样

下采样指的是从较高频率到较低频率的重新采样，例如从分钟到小时。由于必须将多个样本合并为一个，因此通常将 `resample()` 方法与一个用于 *聚合* 数据的方法链式连接：

![Pandas 中的有用聚合方法（来自 Python Tools for Scientists）](img/f239a7a734bd72f77c87bdd2872c181a.png)

Pandas 中的有用聚合方法（来自 [Python Tools for Scientists](https://a.co/d/1KKIDlY)）

为了练习下采样，我们将使用来自 *The Atlantic* 的 "The COVID Tracking Project" 的真实世界数据集。此数据集包括从 2020 年 3 月 3 日到 2021 年 3 月 7 日的 COVID-19 统计数据。为了减少数据集的大小，我们将仅使用德克萨斯州的数据。

> 如果你想下载这些数据并跟随操作，请导航到这个 [页面](https://covidtracking.com/data/download/)，向下滚动，然后点击 **德克萨斯州** 的链接。数据许可证在此 [这里](https://covidtracking.com/about-data/license)

以下代码将数据加载为 pandas DataFrame。输入文件有许多我们不需要的数据列，因此只选择 "date" 和 "deathIncrease" 列。后者列是当天的 COVID 相关死亡人数。

```py
In [73]: df = pd.read_csv("texas-history.csv", 
    ...: usecols=['date','deathIncrease'])

In [74]: df.head()
Out[74]: 
         date deathIncrease
0 2021-03-07             84
1 2021-03-06            233
2 2021-03-05            256
3 2021-03-04            315
4 2021-03-03            297
```

调用 DataFrame 上的`head()`方法查看数据发生的情况是个好主意，它默认返回前五行。在这里，我们看到日期是按*降序*组织的，但通常我们使用并按*升序*绘制日期时间数据。因此，调用 pandas 的`sort_values()`方法，传递列名，并将 ascending 参数设置为`True`：

```py
In [75]: df = df.sort_values('date', ascending=True)
In [76]: df.head()
Out[76]: 
          date deathIncrease
369 2020-03-03             0
368 2020-03-04             0
367 2020-03-05             0
366 2020-03-06             0
365 2020-03-07             0
```

接下来，日期看起来像是日期，但它们真的是吗？检查 DataFrame 的`dtypes`属性以确认这一点：

```py
In [77]: df.dtypes
Out[77]: 
date object
deathIncrease int64
dtype: object
```

它们不是。这很重要，因为`resample()`方法只与具有类似`datetime`索引的对象一起工作，例如`DatetimeIndex`、`PeriodIndex`或`TimedeltaIndex`。我们需要更改它们的类型并将它们设置为 DataFrame 的索引，替换当前的整数值。我们还将删除日期列，因为我们不再需要它：

```py
In [78]: df = df.set_index(pd.DatetimeIndex(df['date'])).drop('date',
    ...:                                                      axis=1)

In [79]: df.head()
Out[79]: 
           deathIncrease
date 
2020-03-03             0
2020-03-04             0
2020-03-05             0
2020-03-06             0
2020-03-07             0
```

到目前为止，我们已经整理了数据，使得我们的 DataFrame 使用一个按升序排列的`DatetimeIndex`。让我们通过使用 pandas 绘图来快速查看其外观，这是数据探索的快速简单方法：

```py
In [80]: df.plot();
```

![德克萨斯州从 2020 年 3 月 3 日到 2021 年 3 月 7 日（作者）的 COVID-19 相关每日死亡人数](img/c460dbcb53eafa771fa40342fb6dd755.png)

德克萨斯州从 2020 年 3 月 3 日到 2021 年 3 月 7 日（作者）的 COVID-19 相关每日死亡人数

这个图表的一个突出特点是 2020 年 8 月初数值的峰值。因为这个是一个最大值，你可以很容易地通过使用`max()`和`idxmax()`方法分别检索其值及其日期索引：

```py
In [81]: print(df.max(), df.idxmax())
deathIncrease 675
dtype: int64 deathIncrease 2020-07-27
dtype: datetime64[ns]
```

根据 CDC[https://covid.cdc.gov/covid-data-tracker/#trends_select_select_00]的记录，这一天只有 239 人死亡，这与相邻数据更一致。让我们从现在开始使用 CDC 的值。要更改 DataFrame，我们可以使用`.loc`索引器，传递日期（索引）和列名，如下所示：

```py
In [82]: df.loc['2020-7-27', 'deathIncrease'] = 239

In [83]: df.plot();
```

峰值已经消失，如图所示，图表看起来更合理：

![移除异常峰值后的德克萨斯州 COVID-19 相关每日死亡人数（作者）](img/e80c6fb473e221fee85200c3f61b4b36.png)

移除异常峰值后的德克萨斯州 COVID-19 相关每日死亡人数（作者）

另一个值得注意的是曲线的“锯齿”性质，这是由于死亡人数的周期性波动造成的。这些波动频率很高，而且很难相信疾病会以这种方式发展。

为了调查这个异常，我们将创建一个新的包含星期几列的 DataFrame：

```py
In [84]: df_weekdays = df.copy()

In [85]: df_weekdays['weekdays'] = df.index.day_name()
```

现在，让我们使用 pandas 的`iloc[]`索引打印出几周的数据：

```py
In [86]: print(df_weekdays.iloc[90:115])
```

![工作日输出（作者）](img/789c2ddeddfcbd5ad229bf8dc14a3125.png)

工作日输出（作者）

如我用灰色突出显示的，最低报告的死亡人数始终出现在星期一，而星期日的结果也似乎被抑制。这表明周末存在报告问题，存在一天的时间滞后。您可以在[这里](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7363007/)了解更多关于这种报告现象的信息。

因为振荡是*每周*发生的，所以从每日到每周的下采样应该合并低和高报告，并使曲线平滑。让我们测试这个假设：

```py
In [87]: df.resample('W').sum().plot();
```

![德克萨斯州 2020 年 3 月 3 日至 2021 年 3 月 7 日（作者）的 COVID-19 相关每周死亡人数](img/64d01d1895444a00b8e8b0b15102348b.png)

德克萨斯州 2020 年 3 月 3 日至 2021 年 3 月 7 日（作者）的 COVID-19 相关每周死亡人数

高频振荡已经消失。

现在，让我们将数据下采样到月度周期：

```py
In [88]: df.resample('m').sum().plot();
```

![德克萨斯州 2020 年 3 月 3 日至 2021 年 3 月 7 日（作者）的 COVID-19 相关每月死亡人数](img/5d99c38348e34b83b5b3b0e62b01136e.png)

德克萨斯州 2020 年 3 月 3 日至 2021 年 3 月 7 日（作者）的 COVID-19 相关每月死亡人数

这产生了一个更平滑的图表。请注意，您也可以将数据下采样到自定义周期，例如每四天的`'4D'`。

* * *

## 在重采样时更改开始日期

到目前为止，我们在聚合间隔时一直使用*默认*的起始日期（开始日期），但这可能导致不希望的结果。以下是一个例子：

```py
In [89]: raw_dict = {'2022-02-23 09:00:00': 100,
    ...:             '2022-02-23 10:00:00': 200,
    ...:             '2022-02-23 11:00:00': 100,
    ...:             '2022-02-23 12:00:00': 300}

In [90]: ts = pd.Series(raw_dict)

In [91]: ts.index = pd.to_datetime(ts.index)

In [92]: ts.resample('2H').sum()
Out[92]: 
2022-02-23 08:00:00 100
2022-02-23 10:00:00 300
2022-02-23 12:00:00 300
Freq: 2H, dtype: int64
```

尽管第一个数据点是在上午 9 点记录的，但重采样的总和是从上午 8 点开始的。这是因为聚合间隔的默认值是 0，导致两小时频率的(`'2H'`)时间戳从`00:00:00`开始，... `08:00:00`，`10:00:00`，以此类推，跳过了`09:00:00`。

要强制输出范围从`09:00:00`开始，将`'start'`传递给方法的 origin 参数。现在它应该使用时间序列的实际开始时间：

```py
In [93]: ts.resample('2H', origin='start').sum()
Out[93]: 
2022-02-23 09:00:00 300
2022-02-23 11:00:00 400
Freq: 2H, dtype: int64
```

现在的聚合开始时间是上午 9 点，正如预期的那样。

* * *

## 使用插值重采样不规则时间序列

科学观察往往是不规则的。毕竟，角马不会按照固定的时间表出现在水坑边。幸运的是，无论时间序列是不规则的还是固定频率的，重采样都能正常工作。

与上采样一样，*规范化*时间序列将生成带有空值的新时间戳。以前，我们使用回填和前填来填充这些空白值。在下一个示例中，我们将使用 pandas 的`[interpolate()](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.interpolate.html)`方法。

让我们先生成一个以秒为分辨率的非规则间隔日期时间的列表：

```py
In [94]: raw = ['2021-02-23 09:46:48',
     ...:       '2021-02-23 09:46:51',
     ...:       '2021-02-23 09:46:53',
     ...:       '2021-02-23 09:46:55',
     ...:       '2021-02-23 09:47:00']
```

接下来，在一行中，我们创建一个 pandas 系列对象，其中索引是将`datetime`字符串转换为`DatetimeIndex`：

```py
In [95]: ts = pd.Series(np.arange(5), index=pd.to_datetime(raw))

In [96]: ts
Out[96]: 
2021-02-23 09:46:48 0
2021-02-23 09:46:51 1
2021-02-23 09:46:53 2
2021-02-23 09:46:55 3
2021-02-23 09:47:00 4
dtype: int32
```

现在，我们以相同的分辨率(`'s'`)重采样这个时间序列，并使用`'linear'`作为方法参数调用`interpolate()`：

```py
In [97]: ts_regular = ts.resample('s').interpolate(method='linear')

In [98]: ts_regular
Out[98]: 
2021-02-23 09:46:48 0.000000
2021-02-23 09:46:49 0.333333
2021-02-23 09:46:50 0.666667
2021-02-23 09:46:51 1.000000
2021-02-23 09:46:52 1.500000
2021-02-23 09:46:53 2.000000
2021-02-23 09:46:54 2.500000
2021-02-23 09:46:55 3.000000
2021-02-23 09:46:56 3.200000
2021-02-23 09:46:57 3.400000
2021-02-23 09:46:58 3.600000
2021-02-23 09:46:59 3.800000
2021-02-23 09:47:00 4.000000
Freq: S, dtype: float64
```

现在我们每秒都有时间戳，并且新值在原始数据点之间进行了插值。`method`参数还有其他选项，包括`nearest`、`pad`、`zero`、`spline`等。

### 重采样和分析不规则时间序列：一个二进制示例

让我们看看处理不规则时间序列的一个现实例子。想象一下，你将一个传感器连接到制冷单元的压缩机上，以查看它在一天中开启（`1`）和关闭（`0`）的频率。

要在控制台中构建玩具数据集，输入以下内容：

```py
In [99]: raw_dict = {'2021-2-23, 06:00:00': 0,
    ...:             '2021-2-23, 08:05:09': 1,
    ...:             '2021-2-23, 08:49:13': 0,
    ...:             '2021-2-23, 11:23:21': 1,
    ...:             '2021-2-23, 11:28:14': 0}

In [100]: ts = pd.Series(raw_dict)

In [101]: ts.index = pd.to_datetime(ts.index)

In [102]: ts.plot();
```

这产生了以下图表。注意，它并不反映数据的二进制（0 或 1）特性。

![压缩机开启-关闭数据的不规则时间序列图表（作者提供）](img/cf1e08b69598969bf5ca479999dfabd1.png)

压缩机开启-关闭数据的不规则时间序列图表（作者提供）

在其原始的不规则形式中，数据难以可视化和处理。例如，如果你尝试检查上午 11 点压缩机的状态，你会得到一个错误：

```py
In [103]: ts['2021-02-23 11:00:00']
KeyError --snip--
```

问题在于序列索引不会即时插值。我们需要首先将数据重采样到“工作分辨率”，在这种情况下，是秒：

```py
In [104]: ts_secs = ts.resample('S').ffill()

In [105]: ts_secs
Out[105]:
2021-02-23 06:00:00 0
2021-02-23 06:00:01 0
2021-02-23 06:00:02 0
2021-02-23 06:00:03 0
2021-02-23 06:00:04 0
..
2021-02-23 11:28:10 1
2021-02-23 11:28:11 1
2021-02-23 11:28:12 1
2021-02-23 11:28:13 1
2021-02-23 11:28:14 0
Freq: S, Length: 19695, dtype: int64

In [106]: ts_secs.plot();
```

![时间序列重采样到一秒频率的图表（作者提供）](img/4ee7a031e4918c9485b9fac1833e32b1.png)

时间序列重采样到一秒频率的图表（作者提供）

现在的图表反映了数据的二进制“开启-关闭”特性，你可以提取出上午 11 点的状态：

```py
In [107]: ts_secs['2021-2-23 11:00:00']
Out[107]: 0
```

要确定压缩机在指定时间段内关闭和开启的秒数，请在序列上调用`value_counts()`方法：

```py
In [108]: ts_secs.value_counts()
Out[108]: 
0 16758
1 2937
dtype: int64
```

要确定压缩机一天中开启的分数，只需将索引`1`处的`value_counts()`输出除以一天中的秒数：

```py
In [109]: num_secs_per_day = 60 * 60 * 24

In [110]: print(f"On = {ts_secs.value_counts()[1] / num_secs_per_day}")
On = 0.033993055555555554
```

压缩机一天中只运行了 3%。这真是一些好的隔热材料！

* * *

## 滑动窗口函数

pandas 库包括使用*滑动窗口*或指数衰减权重转换时间序列的函数。这些函数平滑原始数据点，使得长期趋势更加明显。

*移动平均*是用于平滑噪声和间隙并揭示潜在数据趋势的常用时间序列技术。众所周知的例子是用于分析股票市场数据的 50 天和 200 天移动平均。

要创建移动平均，DataFrame 列中的行使用一个指定长度的“窗口”进行平均。这个窗口从最早的日期开始，每次滑动一个时间单位，然后重复这个过程。以下是一个三天移动平均的例子，平均值用粗体表示：

```py
 date  value 
2020-06-01      6 |
2020-06-02     20 | |
2020-06-03     36 | | |--> (6 + 20 + 36)/3 = 20.67
2020-06-04     33 | |--> (20 + 36 + 33)/3 = 29.67
2020-06-05     21 |--> (36 + 33 + 21)/3 = 30.0
```

要从之前“降采样”部分中的 COVID 数据创建一个“月度”30 天移动平均，我们首先将其重新导入为一个新的 DataFrame，命名为`df_roll`，并替换异常（尖锐）的值。（如果你仍然在内存中有数据，你可以使用`df_roll = df.copy()`来代替下面的五行）：

```py
In [111]: df_roll = pd.read_csv("texas-history.csv",
     ...:                       usecols = ['date','deathIncrease'])

In [112]: df_roll = df_roll.sort_values('date', ascending=True)

In [113]: df_roll = df_roll.set_index(pd.DatetimeIndex(df_roll['date']))

In [114]: df_roll = df_roll.drop('date', axis=1)

In [115]: df_roll.loc['2020-7-27', 'deathIncrease'] = 239
```

接下来，我们为这个 DataFrame 创建一个 "30_day_ma" 列，通过在 "deathIncrease" 列上调用 `rolling()` 方法，传递 `30` 并附加 `mean()` 方法来计算值。我们通过调用 `plot()` 完成操作：

```py
In [116]: df_roll['30_day_ma'] = df_roll.deathIncrease.rolling(30).mean()

In [117]: df_roll.plot();
```

![德克萨斯州 COVID 相关死亡数，窗口间隔中心发布 30 天移动平均曲线（作者提供）](img/658ab0d4f10f03df531ccd3dd4f1d027.png)

德克萨斯州 COVID 相关死亡数，发布 30 天移动平均曲线（作者提供）

默认情况下，平均值在窗口的*末尾*发布，使得平均曲线相对于每日数据看起来偏移。要在窗口的*中心*发布，请将 `True` 传递给 `rolling()` 方法的 `center` 参数：

```py
In [118]: df_roll['30_day_ma'] = df_roll.deathIncrease.rolling(30,
      ..:                                                   center=True).mean()

In [119]: df_roll.plot();
```

现在，平均曲线和原始数据中的峰值和谷值对齐得更好：

![德克萨斯州 COVID 相关死亡数，窗口间隔中心发布 30 天移动平均曲线（作者提供）](img/1106d7726cfe7cf3b426536cb76866e6.png)

德克萨斯州 COVID 相关死亡数，窗口间隔中心发布 30 天移动平均曲线（作者提供）

您可以使用 `rolling()` 方法调用其他聚合方法。在这里，我们在相同的 30 天滑动窗口上调用标准差方法，并与其他列一起显示新列：

```py
In [120]: df_roll['30_std'] = df_roll.deathIncrease.rolling(30,
      ..:                                                   center=True).std()

In [121]: df_roll.plot();
```

![作者提供的德克萨斯州 COVID 相关每日死亡数的 30 天滑动窗口标准差和移动平均值](img/02c6443af4377a2f3e5f7a9da0ec6326.png)

作者提供的德克萨斯州 COVID 相关每日死亡数的 30 天滑动窗口标准差和移动平均值

除了固定窗口大小的滚动平均值外，pandas 还提供了使用扩展窗口（`expanding()`）、二进制移动窗口（`corr()`）、指数加权函数（`ewm()`）以及用户自定义移动窗口函数（`apply()`）的方法。

* * *

## 摘要

*时间序列*代表按*时间顺序*索引的数据。Pandas 提供了特殊的“时间感知”数据类型和工具，用于处理时间序列。这些工具让您可以轻松处理六十进制算术、时区转换、夏令时、闰年、日期时间绘图等问题。

对于 Python 的 `datetime` 模块的类似介绍，请参阅我的文章：

> [**介绍 Python 的 datetime 模块**](https://towardsdatascience.com/introducing-pythons-datetime-module-13c5895b85a9)

* * *

## 感谢！

感谢阅读。本文是我的最新书籍《Python 科学家的工具》的摘录。如果您觉得它有用，请在线或就近书店查看这本书。并确保关注我，以获取未来的更多 *快速成功数据科学* 文章。

> [**Python 科学家的工具：Anaconda、JupyterLab 和 Python 科学计算简介**](https://www.amazon.com/dp/1718502664?ref_=cm_sw_r_cp_ud_dp_2KFB5N2C8ZJ5XC990GAZ_1)
