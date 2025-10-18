# 在 DAX 中计算线性外推（或趋势）

> 原文：[`towardsdatascience.com/calculating-a-linear-extrapolation-or-trend-in-dax-72a5705d949c`](https://towardsdatascience.com/calculating-a-linear-extrapolation-or-trend-in-dax-72a5705d949c)

### *计算趋势有助于我们了解我们的业务是否朝着正确的方向发展。虽然其他编程语言可以提供内置功能来计算这一点，但 DAX 没有提供，我们必须自己完成。*

![由 Adam Nowakowski 在 Unsplash 上拍摄的照片](img/aff9d418280cdc3d81ad84df41f2c46d.png)

由 [Adam Nowakowski](https://unsplash.com/@adamaszczos?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 拍摄的照片

## 简介

以前，一位客户要求我计算他数据的线性外推，以根据过去的数据展示趋势。

这介于[描述性分析和预测分析](https://en.wikipedia.org/wiki/Prescriptive_analytics)之间，因为它不使用机器学习或人工智能技术。

它不会考虑 [季节性](https://medium.com/@dbhatt245/understanding-seasonality-in-time-series-data-1bd878fe86bf) 或数据中的其他影响因素。

这里描述的方法使用现有数据，并线性计算所有后续月份、季度或其他期间的预测。

让我们来看看。

## 数据和场景

使用众所周知的 Contoso 零售数据（详见下文参考资料部分），我想分析购买我公司产品的客户数量。

假设当前日期是 2022 年 4 月，我看到该年第一季度销售的数据如下：

![图 1 - 查看作者绘制的 2022 年第一季度的场景](img/36008fcecb1b2185055d62cfd2bbea16.png)

图 1 – 查看 2022 年第一季度的场景（图由作者绘制）

使用的度量是一个简单的 YTD 度量，带有 [DISTINCTCOUNT()](https://dax.guide/distinctcount/) 的 CustomerKey 列：

```py
Online Customer Count YTD = 
VAR YTDDates = DATESYTD('Date'[Date])

RETURN
CALCULATE(
    DISTINCTCOUNT('Online Sales'[CustomerKey])
    ,YTDDates
    )
```

从这个点开始，我想计算客户数量的线性进展，即每个月购买我公司的商品的人数，直到年底。

## 计算当前年份的线性外推

从数学上讲，计算线性外推的方法如下：

1.  三月份，客户数量 YTD 为 1396。

1.  三月份的月份数字是 3。

1.  平均值是 1396 / 3 = 465.33 à 这就是每个月的 YTD 平均值。

1.  要计算四月份的结果，我将平均值乘以 4 = 1861.33。

1.  对于五月，我将平均值乘以 5 = 2326.65。

1.  等等，直到十二月。

我使用以下 DAX 代码来实现上述逻辑的度量：

```py
Linear extrapolation Customer Count YTD = 
// Get the number of months from the start of the year to the last month with Sales data
VAR LastMonthWithData = CALCULATE(MAXX('Online Sales'
                                    ,RELATED('Date'[Month])
                                    )
                            ,ALLEXCEPT('Date', 'Date'[Year])
                            )

// Get the last, or current, month
VAR MaxMonth = MAX('Date'[Month])

// Get the Customer Count YTD
VAR CustomerCountYTD = [Online Customer Count YTD]

RETURN
// Calculating the extrapolation
IF(LastMonthWithData >= MaxMonth
    ,CustomerCountYTD
    ,(CustomerCountYTD / LastMonthWithData) * MaxMonth
    )
```

YTD 指标确保我每个月都能得到一个直到年底的结果（您将在下面的屏幕截图中看到）。

首先，我使用事实表“在线销售”中的数据（变量：LastMonthWithData）获取上一个月的数据。

接下来，我获取当前月份的数值，也就是在当前筛选上下文中的月份（变量：MaxMonth）。

然后，我获取 YTD 度量的结果，这是计算每个月结果的基础（变量：CustomerCountYTD）。

最后，在 RETURN 语句之后，我计算最终结果。

IF 确保如果存在这样的值（LastMonthWithData >= MaxMonth），度量返回当前的 YTD 值。

否则，它将 YTD 值除以有数据的最后一个月（三月到 3），然后将结果乘以当前月份的数值。

结果看起来像这样：

![图 2 - 从 2022 年 3 月的结果开始计算线性外推的第一个度量的结果（作者提供的图）](img/f02fb0d0c0277e1f9d0b2f3eaedf6d5d.png)

图 2 – 从 2022 年 3 月的结果开始计算线性外推的第一个度量的结果（作者提供的图）

当年份进展时，度量返回现有的数值，但会继续外推结果，直到年底。

因此，当我们前进到七月（最后交易发生在六月末）时，我们看到这个结果：

![图 3 - 到 2022 年 6 月底的外推结果](img/95735daac4112ebfd9988196fd659b12.png)

图 3 – 到 2022 年 6 月底的外推结果（作者提供的图）

你可以看到，随着年份的进展，外推结果会变化，因为更多的数据被添加到逻辑中。

作为度量的结果，我们可以移除原始的[在线客户计数 YTD]度量，并通过添加一个像这样的动态标题来描述显示的数据：

```py
YTD and extrapolation Title = 
    VAR LastMonthWithData = CALCULATE(MAXX('Online Sales'
                                    ,RELATED('Date'[Month])
                                    )
                            ,ALLEXCEPT('Date', 'Date'[Year])
                            )
    VAR CurrentYear = SELECTEDVALUE('Date'[Year])

RETURN
    "Online Customer Count YTD by Month " &amp; CONVERT(CurrentYear, STRING) &amp; "/" &amp; LastMonthWithData &amp; " (with extrapolation until the end of the year)"
```

为了得到以下结果：

![图 4 - 包括动态标题的 2022 年 7 月的结果](img/efd73c5c28b1b7aee1d82abd4a06b69f.png)

图 4 – 包括动态标题的 2022 年 7 月的结果

如果源度量不是一个 YTD 度量，逻辑会改变，因为基础度量将只返回到最后一次交易的数据（在我们的例子中是 2022 年 6 月）。

因此，你需要开发一个度量，它总是通过整年的最后数据日期返回一个值（以下是一个在线销售的示例）：

```py
Linear extrapolation Online Sales = 
// Get the number of months since the start of the year
VAR LastMonthWithData = CALCULATE(MAXX('Online Sales'
                                    ,RELATED('Date'[Month])
                                    )
                            ,ALLEXCEPT('Date', 'Date'[Year])
                            )

VAR CurrentYear = SELECTEDVALUE('Date'[Year])

// Get the last month
VAR MaxMonth = MAX('Date'[Month])

// Get the Customer Count YTD
VAR LastOnlineSales = CALCULATE([Sum Online Sales]
                                ,REMOVEFILTERS('Date')
                                ,'Date'[Month] = LastMonthWithData
                                ,'Date'[Year] = CurrentYear
                                )

RETURN

// Calculating the extrapolation
IF(LastMonthWithData >= MaxMonth
    ,[Sum Online Sales]
    ,(LastOnlineSales / LastMonthWithData) * MaxMonth
    )
```

关键在于使用月份和年份列来确保当前结果被计算。

没有年份，度量将不会仅计算 2022 年 6 月的销售额，而是计算所有年份的销售额，导致结果错误。

度量剩余的部分与之前相同。

## 外推计算和显示当前结果并排

但当我们想同时看到外推和原始结果时，以查看过去数据和外推的趋势时怎么办？

在这种情况下，我们需要将度量更改为此：

```py
Linear extrapolation Customer Count YTD trend = 
// Get the number of months since the start of the year
VAR LastMonthWithData = CALCULATE(MAXX('Online Sales'
                                    ,RELATED('Date'[Month])
                                    )
                            ,ALLEXCEPT('Date', 'Date'[Year])
                            )

VAR CurrentYear = SELECTEDVALUE('Date'[Year])

// Get the last month
// Is needed if we are looking at the data at the year, semester, or quarter level
VAR MaxMonth = MAX('Date'[Month])

// Get the Customer Count YTD
VAR LastCustomerCountYTD = CALCULATE([Online Customer Count YTD]
                                ,REMOVEFILTERS('Date')
                                ,'Date'[Year] = CurrentYear
                                ,'Date'[Month] = LastMonthWithData
                                )

RETURN
// Calculating the extrapolation
(LastCustomerCountYTD / LastMonthWithData) * MaxMonth
```

现在，我获取当前的年份（变量：CurrentYear）并始终计算所有月份的已知 YTD 值（变量：LastCustomerCountYTD）。

[IF()](https://dax.guide/if/)现在是不必要的，因为我总是想显示外推：

![图 5 - 外推趋势的结果（作者制图）](img/d12522a0654856449d05b0330a005598.png)

图 5 – 外推趋势的结果（作者制图）

如果这感觉像 Power BI 中已经存在的东西，你是正确的。

更旧的 Power BI 版本曾经为某些视觉元素提供分析面板：

![图 6 - 更旧 Power BI 版本的分析面板（作者制图）](img/a5009f0ea75bf02e7ce5ce707887a449.png)

图 6 – 更旧 Power BI 版本的分析面板（作者制图）

但这个功能已经很久以前就消失了，并且在构建面板中被新的功能所取代。

我在下面的结论部分添加了一些关于这个功能的备注。

## 基于过去 10 个月的趋势计算

这种计算只有在基础度量可以在年度边界上计算时才有意义。

例如，过去 10 个月的订单数。

我们希望利用这个结果，并使用这些信息来外推到年底。

这样的计算有助于看到累积订单数是否随时间变化。

我有一个用于计算订单的度量：

```py
Online Order Count = DISTINCTCOUNT('Online Sales'[SalesOrderNumber])
```

现在，我必须添加一个日期过滤器来计算过去 10 个月的订单数：

```py
Order Count (over 10 months) = 
    CALCULATE([Online Order Count]
                ,DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -10, MONTH)
                )
```

结果如下：

![图 7 - 过去 10 个月的订单数（作者制图）](img/ac6c2b5c554ae28ac9e8ea4c86f33165.png)

图 7 – 过去 10 个月的订单数（作者制图）

如您所见，度量仅在第十个月（2021 年 10 月）到有最后销售的月份（2022 年 6 月）之间返回有意义的日期。在此之前和之后，累积结果不包含 10 个月。

我应该添加一个条件，以防没有交易（销售）不返回任何结果。因此，我添加了以下条件：

```py
Order Count (over 10 months) = 
IF(NOT ISBLANK([Online Order Count])
    ,CALCULATE([Online Order Count]
                ,DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -10, MONTH)
                )
    )
```

现在，结果看起来更好：

![图 8 - 过去 10 个月的修改后的订单数（作者制图）](img/145aa6a9ecf0be1e458fa4f03fe6f3ac.png)

图 8 – 过去 10 个月的修改后的订单数（作者制图）

接下来，我可以添加与之前使用的逻辑相似的逻辑来计算趋势。

但有一个很大的不同：由于年初的基础值不是零，我必须考虑年内第一个和最后一个值。

然后，我必须将年内第一个和最后一个值之间的差异除以最后一个值的月份数（例如，当最后一个数据点在六月时，除以 6）。

接下来，我必须将这个差异（乘以当前月份减 1）加到起始值上：

```py
Linear extrapolation order count over 10 months = 
    // Get the number of months since the start of the year
    VAR LastMonthWithData = CALCULATE(MAXX('Online Sales'
                                        ,RELATED('Date'[Month])
                                        )
                                ,ALLEXCEPT('Date', 'Date'[Year])
                                )

    VAR CurrentYear = MAX('Date'[Year])
    VAR CurrentMonth = SELECTEDVALUE('Date'[Month])

    // Get the last month
    // Is needed if we are looking at the data at the year, semester, or quarter level
    VAR MaxMonth = MAX('Date'[Month])

    // Get the Customer Count for the last month
    VAR FirstOrderCount10m = CALCULATE([Order Count (over 10 months)]
                                    ,REMOVEFILTERS('Date')
                                    ,'Date'[Year] = CurrentYear
                                    ,'Date'[Month] = 1
                                    )

    // Get the Customer Count for the last month
    VAR LastOrderCount10m = CALCULATE([Order Count (over 10 months)]
                                    ,REMOVEFILTERS('Date')
                                    ,'Date'[Year] = CurrentYear
                                    ,'Date'[Month] = LastMonthWithData
                                    )

    VAR DiffPerMonth = (LastOrderCount10m - FirstOrderCount10m) / LastMonthWithData

RETURN
    FirstOrderCount10m + (DiffPerMonth * (CurrentMonth - 1))
```

我必须从乘法中减去一个，以得到正确的起点。

这是两年内的结果：

![图 9 - 10 个月订单数的线性外推，或趋势线（作者制图）](img/beb92c0e7bda463a3bf649a5ddf675ac.png)

图 9 – 线性外推，或 10 个月订单数的趋势线（作者制图）

有趣的是，2021 年和 2022 年之间的斜率发生了变化。

这可能表明销售放缓，我必须采取行动来改善这种情况。

## 结论

这里展示的解决方案对于计算线性外推或趋势分析都很有帮助。

最后，两者都是一样的。

如上所述，在 Power BI 的早期版本中，曾经存在一个添加趋势线的解决方案：

[解决：在 Power BI 2024 中向折线图添加趋势线 – Microsoft Fabric 社区](https://community.fabric.microsoft.com/t5/Desktop/Add-a-trend-line-to-a-line-chart-Power-BI-2024/td-p/3776213)

以及这里：

[如何在 Power BI 的分析面板中使用趋势线？](https://www.projectpro.io/recipes/use-trend-line-analytics-pane-power-bi)

然而，所有这些解决方案都依赖于切换到分类 X 轴，这仅在 X 轴上使用数值或日期字段时才有效。

它不适用于像我所使用的月份名称这样的文本字段。

因此，它并不适用于所有场景。

这里提出的解决方案总是有效的，无论你在 X 轴上使用什么类型的字段。

此外，你可以在计算中添加任何自定义代码以实现任何期望的结果。

希望你在这里学到了一些新东西。

是的，添加 R 或 Python 代码可能更容易实现相同的功能，但并不是每个人都懂这些语言之一。因此，我们坚持我们所知道的，并尽我们所能去做好。

![由 Kelly Sikkema 在 Unsplash 提供的图片](img/f93ca9b3fd8e6b5cf896a3e475f7c54d.png)

图片由 [Kelly Sikkema](https://unsplash.com/@kellysikkema?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

## 参考文献

就像我之前的文章一样，我使用了 Contoso 示例数据集。您可以从 Microsoft [这里](https://www.microsoft.com/en-us/download/details.aspx?id=18279)免费下载 ContosoRetailDW 数据集。

根据描述，Contoso 数据可以在 MIT 许可证下免费使用[这里](https://github.com/microsoft/Power-BI-Embedded-Contoso-Sales-Demo)。

我更改了数据集，以便将数据移至当代日期。

> [**每当 Salvatore Cagliari 发布时，都会收到电子邮件**](https://medium.com/@salvatorecagliari/subscribe)
