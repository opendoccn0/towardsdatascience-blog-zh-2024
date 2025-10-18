# 使用逻辑回归深入探讨概率比值

> 原文：[`towardsdatascience.com/a-deeper-dive-into-odds-ratios-using-logistic-regression-1e861108f405`](https://towardsdatascience.com/a-deeper-dive-into-odds-ratios-using-logistic-regression-1e861108f405)

### 深入探讨概率比值系列第二部分

![图片由 NEOM 在 Unsplash 提供](img/51e78d3c418c4b9c6bb4a593246b9d24.png)

图片由 [NEOM](https://unsplash.com/@neom?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

当我们构建统计模型时，我们通常更关注其预测价值。然而，我们也可以利用它来揭示数据背后的故事。

> **还不是 Medium 会员？继续使用这个[免费版本](https://contributor.insightmediagroup.io/a-deeper-dive-into-odds-ratios-using-logistic-regression-1e861108f405?sk=505250143f3a73adef6efe593d243867)！**

逻辑回归是二分类中最简单但最有效的模型之一。除了预测之外，我们还可以从拟合的逻辑回归模型中获得每个变量的概率比值，这对于我们理解数据非常有价值。

在本文中，作为深入探讨概率比值系列的第一篇文章的延续，我们将探讨如何从逻辑回归中提取概率比值。我们将首先推导模型与概率比值之间的关系。然后，我们将检查逻辑回归方法在计算概率比值方面提供的几个优势，包括：计算分类和数值变量、处理多个变量以及解决变量存在交互作用的情况。

让我们开始吧！

## 快速回顾

在探讨逻辑回归之前，让我们回顾一下我们之前关于概率比值及其在转化分析中的应用的讨论。如果您还没有阅读这篇文章，我强烈建议您先阅读，因为我们将从那篇文章继续讨论，并保持相同的用例。

> [**深入探讨概率比值**](https://contributor.insightmediagroup.io/a-deep-dive-into-odds-ratio-7c327b2b1ac7)

总结一下，概率是指两个概率的比值：成功的概率和未成功的概率。数学上，我们可以将概率表示为 *p / (1-p)*，其中 *p* 代表成功的概率。概率比值本身告诉我们，当组暴露时事件发生的可能性与未暴露时相比有多高。

概率比值的解释可以通过将其值与 1 进行比较来完成。如果值大于 1，则表示暴露组中事件发生的可能性更大；相反，如果值小于 1，则表明暴露组中事件发生的可能性较小。我们还可以计算概率比值的置信区间，以确定该值是否具有统计学意义。

### 用户转化用例

为了刷新我们的记忆，以下是前一篇文章中提到的案例：

> 假设你是一家专注于 SaaS 产品的公司的数据分析师或产品经理。其中一款产品提供免费和付费订阅服务。由于成功指标之一是*在注册后 7 天内转换为付费会员的用户数量*，你应该对识别在此时间窗口内可能驱动用户转换的因素感兴趣。

我们想要检查的一个因素是用户是否使用高级功能。使用几率比计算，**我们发现几率比是 5.904，置信区间在 4.397 到 7.942 之间**。这个结果可以解释为使用高级功能的用户转换为付费订阅的可能性是 5.904 倍。

## 什么是逻辑回归？

逻辑回归是一个广为人知的模型，用于检验独立/解释变量与依赖/响应变量之间的关系[1]。与具有连续响应变量的线性回归不同，逻辑回归的结果是*二元*或*二分的*。

如我们所知，线性回归可以表示为 *y = a + bx*，其中 *x* 代表自变量，*y* 代表结果。然而，由于逻辑回归的结果是二元的（0 或 1），我们需要估计一个方程，该方程产生介于 0 和 1 之间的值，这些值代表结果发生的概率。

这就是对数几率函数发挥作用的地方；它是事件发生的几率(*p / (1 – p)*)的自然对数。下面的方程描述了对数几率函数作为解释变量 x 的线性函数。

![Eq 1\. 对数几率函数](img/855b4f1c69e59996a62ef4e259f549c1.png)

Eq 1\. 对数几率函数

通过“一点”代数运算，我们可以推导出我们通常用来描述事件(*p*)发生的概率与预测变量(*x*)的逻辑回归函数。

![Eq 2\. 逻辑回归方程](img/39b372845c396bcbeae04c08403bb9a3.png)

Eq 2\. 逻辑回归方程

### 从对数几率到几率比

现在我们已经了解到，对于 *p* 的逻辑回归函数是从对数几率函数推导出来的，而对数几率本身是几率的自然对数，我们可以继续前进。通过对数几率函数进行指数化，我们得到事件发生的几率。

![Eq 3\. 对数几率方程的指数](img/0bd6590aa1fe0f9112e9164180bd8660.png)

Eq 3\. 对数几率方程的指数

因此，如果我们用 *x = 1* 替换，我们将得到暴露组的几率：

![Eq 4\. 暴露组的几率](img/0ef7bda5bcad0c16bc77ba8534adc519.png)

Eq 4\. 暴露组的几率

同样，如果我们用 *x = 0* 替换，我们发现未暴露组事件发生的几率：

![Eq 5\. 未暴露组的几率](img/838d839b4b985e39f1547da932afc46b.png)

Eq 5\. 未暴露组的几率

(*希望你知道这会走向何方*)

因此，如果我们将两个方程式相除，我们可以推导出比率比：

![公式 6. 比率比是β1 的指数](img/49619c5c5a4c4f2e6098ea2454003c14.png)

公式 6. 比率比是β1 的指数

这种关系表明，比率比是预测系数β1 的指数。这是一个非常有用的联系，我们将在下一节中进一步用 Python 探索。

## Python 中的逻辑回归

*数学够了*！现在让我们用 Python 实现我们所知的内容，看看我们能否验证结果。

### statsmodels 与 scikit-learn

与任何统计模型一样，逻辑回归需要我们估计函数的参数。在我们的简单函数中，需要估计的参数是β0 和β1。

在 Python 中，至少有两个库被广泛用于拟合逻辑回归模型：`scikit-learn`和`statsmodels`。虽然`scikit-learn`由于其效率通常被用作构建预测模型的库，但在我们的案例中，我们需要更详细的统计信息。因此，我们将使用`statsmodels`。

与`scikit-learn`不同，`statsmodels`提供了关于模型拟合结果的更全面的信息。对于逻辑回归，我们可以使用库中的`logit()`函数。使用`fit()`函数拟合模型后，我们可以使用输出对象的`summary()`方法打印结果。

### 安装并导入包

在我们开始实施之前，让我们确保已经安装了必要的包，使用以下命令 ([文档](https://pypi.org/project/statsmodels/))：

```py
pip install statsmodels
```

在`statsmodels`中，有两种方法可以使用`logit()`函数：

+   **标准方法**：使用`statsmodels.api.Logit` ([文档](https://tedboy.github.io/statsmodels_doc/generated/generated/statsmodels.api.Logit.html))。在此方法中，函数要求我们输入因变量（*endog*）和自变量（*exog*）。

+   **R 风格公式方法**：使用`statsmodels.formula.api.logit` ([文档](https://www.statsmodels.org/v0.11.1/generated/statsmodels.formula.api.logit.html))。在此方法中，你提供一个作为字符串的公式，指定模型的同时输入数据。因变量和自变量在公式中定义。

许多文章，包括我自己的，倾向于使用第二种方法。这种偏好的一个原因是，第二种方法默认包含截距，而第一种方法中，我们需要手动添加截距。

此外，特别是为了深入探讨比率比，使用公式可以在定义自变量和因变量之间的关系时提供灵活性。我将在接下来的章节中详细说明。

因此，既然我们将使用*公式方法*，我们也可以输入包以及*神圣的三位一体*库：

```py
import statsmodels.formula.api as smf
```

```py
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
```

### 准备数据集

让我们回到我们的转换案例，我们将使用之前相同的 dataset 生成函数，你可以从[上一篇文章](https://contributor.insightmediagroup.io/a-deep-dive-into-odds-ratio-7c327b2b1ac7)的底部部分找到它。

现在让我们生成数据并看看我们有什么：

```py
data = generate_dataset(n=1000)
print(data[['user_id', 'usage_of_premium_feature', 'converted_to_paid_in_7_days']])
```

```py
user_id  usage_of_premium_feature  converted_to_paid_in_7_days
0          1                     False                        False
1          2                      True                         True
2          3                      True                         True
3          4                      True                         True
4          5                     False                        False
..       ...                       ...                          ...
995      996                     False                        False
996      997                      True                        False
997      998                     False                        False
998      999                      True                         True
999     1000                     False                         True
```

我将不会重新介绍每个领域，但我们需要注意`usage_of_premium_feature`和`converted_to_paid_in_7_days`都是布尔类型。

为什么类型很重要？因为`logit()`函数只接受数值作为结果或因变量。因此，我们需要将这里的类型指定为 1 和 0 的数值。

在我们拟合模型之前，这是数据准备的情况：

```py
# Copy two fields that will be used from original dataset as df_input 
df_input = data[['usage_of_premium_feature', 'converted_to_paid_in_7_days']].copy()
```

```py
# Map the output value to be numeric as 1 and 0
df_input['converted_to_paid_in_7_days'] = df_input['converted_to_paid_in_7_days'].map({True: 1, False:0})
```

```py
print(df_input.head())
```

```py
usage_of_premium_feature  converted_to_paid_in_7_days
0                    False                            0
1                     True                            1
2                     True                            1
3                     True                            1
4                    False                            0
```

我们在这里所做的是首先将所需字段从数据集中复制到一个名为`df_input`的新数据框中。我们将结果的布尔值（True 映射为 1，False 映射为 0）按照模型的要求进行映射。

使用`.astype(int)`进行这种映射有一个简单的方法，但在这里我想将这一步骤通用化，以防我们没有结果的布尔值。

### 适配并提取模型摘要

我们已经准备好了数据；现在让我们继续到模型拟合。如前所述，该函数有两个参数：公式和我们刚刚创建的`df_input`数据。

对于公式，我们将其构建为`<outcome> ~ <predictor>`的形式。虽然它可以定义得更加复杂，我们将在后面探讨，在本节中，我们将使用最简单的形式。要使用`usage_of_premium_feature`作为预测器来建模`converted_to_paid_in_7_days`的预测，我们可以按照以下代码所示编写公式。

使用`df_input`和公式作为`logit()`的输入，然后我们使用`fit()`函数拟合模型。我们将结果存储在一个名为`model`的变量中。

```py
formula = 'converted_to_paid_in_7_days ~ usage_of_premium_feature'
model = smf.logit(formula=formula, data=df_input).fit()
```

现在我们有了拟合的模型，让我们使用`summary()`来评估估计参数。

```py
print(model.summary())
```

```py
Logit Regression Results                               
=======================================================================================
Dep. Variable:     converted_to_paid_in_7_days   No. Observations:                 1000
Model:                                   Logit   Df Residuals:                      998
Method:                                    MLE   Df Model:                            1
Date:                         Wed, 02 Oct 2024   Pseudo R-squ.:                  0.1252
Time:                                 23:47:46   Log-Likelihood:                -584.25
converged:                                True   LL-Null:                       -667.85
Covariance Type:                     nonrobust   LLR p-value:                 3.043e-38
====================================================================================================
                                       coef    std err          z      P>|z|      [0.025      0.975]
----------------------------------------------------------------------------------------------------
Intercept                           -0.3331      0.090     -3.684      0.000      -0.510      -0.156
usage_of_premium_feature[T.True]     1.7756      0.146     12.198      0.000       1.490       2.061
====================================================================================================
```

哇，这是什么？

上述摘要包括两个部分：模型拟合细节和估计参数结果。由于我们这里的重点是获取优势比，我们将只关注第二部分。

我们可以看到有两行。参考一般逻辑回归函数，"截距"是β0，它没有附加任何预测器。

剩余的行包含每个预测器的系数；在我们的案例中，它表示用户是否使用了高级功能（β1）。在方括号内，有关于此变量的*暴露*组的信息，在这种情况下是当`usage_of_premium_feature = True`时。

### 获取优势比及其置信区间

虽然上述模型的摘要很全面，但我们仍然需要执行额外的计算来获得优势比的价值。如我们之前推导的，我们需要取变量的系数并对其进行指数化。

要提取仅系数，我们可以使用`.params`：

```py
params = model.params
print(params)
```

```py
Intercept                          -0.333065
usage_of_premium_feature[T.True]    1.775640
dtype: float64
```

要获取置信区间，我们可以使用`.conf_int`：

```py
conf_int = model.conf_int()
print(conf_int)
```

```py
 0         1
Intercept                        -0.510275 -0.155855
usage_of_premium_feature[T.True]  1.490341  2.060940
```

正如我们所见，我们只能隔离系数及其置信区间。下一步是将这两个值都进行指数化，以获得优势比及其置信区间：

```py
odds_ratios = np.exp(params)
lower_confints = np.exp(conf_int[0])
upper_confints = np.exp(conf_int[1])

results = {
    'index' : ['Intercept', 'Use Premium Feature'],
    'odds_ratios' : odds_ratios,
    'lower_confints' : lower_confints,
    'upper_confints' : upper_confints 
}

df_result = pd.DataFrame(results).reset_index(drop=True)
print(df_result)
```

```py
 index  odds_ratios  lower_confints  upper_confints
0            Intercept     0.716724        0.600330        0.855683
1  Use Premium Feature     5.904060        4.438609        7.853346
```

哇！

最后，我们能够获得优势比，这与初始方法完全相同：5.904，置信区间从 4.438 到 7.853。我们之前进行的推导已经通过我们的计算得到了验证。

再次强调，结果显示，使用高级功能的用户在注册后 7 天内转化为付费会员的可能性是未使用高级功能的用户的 5.904 倍。

## 对优势比进行更多探索

我们很高兴能够找到优势比与逻辑回归模型之间的关系。然而，你可能想知道与第一篇文章中讨论的简单方法相比，它有什么附加值。

逻辑回归，特别是使用`statsmodels`，在确定优势比的基本计算上提供了几个优势：

1.  处理单个分类变量

1.  处理单个连续变量

1.  处理多个变量

1.  处理具有交互作用的多个变量

让我们深入探讨！

### 单个分类变量的优势比

我们在上一篇文章中讨论了这个主题，以了解营销渠道与用户转化率之间的关系。然而，基本方法要求我们使用相同的参考类别，逐个对每个类别进行手动计算。

使用`statsmodels`的第一个优势是我们可以自动一次性获得每个变量的可能性。

首先，让我们准备数据：

```py
# Copy two fields that will be used from original dataset as df_input 
df_input = data[['marketing_source', 'converted_to_paid_in_7_days']].copy()

# Map the output value to be numeric as 1 and 0
df_input['converted_to_paid_in_7_days'] = df_input['converted_to_paid_in_7_days'].map({True: 1, False:0})
print(df_input)
```

```py
# Copy two fields that will be used from original dataset as df_input 
df_input = data[['marketing_source', 'converted_to_paid_in_7_days']].copy()

# Map the output value to be numeric as 1 and 0
df_input['converted_to_paid_in_7_days'] = df_input['converted_to_paid_in_7_days'].map({True: 1, False:0})
print(df_input)
```

然后，我们将定义这个模型的公式。由于我们将变量视为分类变量，我们需要建立一个参考值。记住，上次我们使用“有机搜索”作为参考值，这意味着我们比较其他渠道的转化可能性与有机搜索的转化可能性。

我们可以在公式字符串中这样定义：`C(marketing_source, Treatment(reference="Organic"))`。我们将值包裹在`C()`中，以表示这是一个分类变量，并指定我们使用“有机”作为参考：`reference="Organic"`。使用这个公式，我们可以拟合模型并检查摘要（我将只展示摘要的第二部分）。

```py
formula = 'converted_to_paid_in_7_days ~ C(marketing_source, Treatment(reference="Organic"))'

model = smf.logit(formula=formula, data=df_input).fit()
print(model.summary().tables[1])
```

```py
=========================================================================================================================================
                                                                            coef    std err          z      P>|z|      [0.025      0.975]
-----------------------------------------------------------------------------------------------------------------------------------------
Intercept                                                                 0.5836      0.121      4.814      0.000       0.346       0.821
C(marketing_source, Treatment(reference="Organic"))[T.Email Campaign]    -0.3472      0.186     -1.867      0.062      -0.712       0.017
C(marketing_source, Treatment(reference="Organic"))[T.Paid Ads]          -0.7298      0.171     -4.258      0.000      -1.066      -0.394
C(marketing_source, Treatment(reference="Organic"))[T.Referral]           0.8082      0.206      3.923      0.000       0.404       1.212
=========================================================================================================================================
```

如承诺的那样，我们可以获得所有其他营销来源选项及其系数和置信区间。要了解每一行代表什么，我们可以参考方括号：“电子邮件活动”、“付费广告”和“推荐”。

同样地，我们可以隔离并计算这些营销渠道的优势比：

```py
params = model.params
conf_int = model.conf_int()

odds_ratios = np.exp(params)
lower_confints = np.exp(conf_int[0])
upper_confints = np.exp(conf_int[1])

results = {
    'index' : ['Intercept', 'Email Campaign', 'Paid Ads', 'Referral'],
    'odds_ratios' : odds_ratios,
    'lower_confints' : lower_confints,
    'upper_confints' : upper_confints 
}

df_result = pd.DataFrame(results).reset_index(drop=True)
print(df_result)
```

```py
 index  odds_ratios  lower_confints  upper_confints
0       Intercept     1.792453        1.413368        2.273214
1  Email Campaign     0.706667        0.490826        1.017424
2        Paid Ads     0.481991        0.344471        0.674411
3        Referral     2.243977        1.498490        3.360337
```

我们能够获得每个营销渠道的优势比。如果您愿意，您可以根据前文所示继续创建可视化，因为所有值都已经提供。然而，现在，让我们继续探索使用逻辑回归的其他优点。

![可视化营销渠道的可能性。图片由作者提供，摘自前文。](img/cc728dc0c0690a02f74e6f65b4e0cfc5.png)

可视化营销渠道的可能性。图片由作者提供，摘自前文。

### 单个连续变量的优势比

基本模型只能在我们有二元预测因子时计算优势比：*使用* 或 *不使用* 付费功能，*电子邮件营销* 或 *有机搜索*，或者一般意义上的 *暴露* 与 *未暴露*。

使用逻辑回归的另一个优点是，我们还可以分析连续预测变量与我们的二元结果之间的关系。例如，在我们的案例中，我们将考虑另一个潜在因素：`每小时花费的时间`。这个变量描述了用户每天使用产品的小时数。

让我们获取数据：

```py
# Copy two fields that will be used from original dataset as df_input 
df_input = data[['time_spent_in_hours', 'converted_to_paid_in_7_days']].copy()

# Map the output value to be numeric as 1 and 0
df_input['converted_to_paid_in_7_days'] = df_input['converted_to_paid_in_7_days'].map({True: 1, False:0})
print(df_input)
```

```py
 time_spent_in_hours  converted_to_paid_in_7_days
0                   1.12                            0
1                   6.04                            1
2                   5.16                            1
3                   4.50                            1
4                   2.91                            0
..                   ...                          ...
995                 1.44                            0
996                 5.69                            0
997                 4.09                            0
998                 3.84                            1
999                 0.12                            1

[1000 rows x 2 columns]
```

在我们继续之前，由于变量是连续的，我们应该检查这个变量的统计信息。使用 `describe()` 方法，我们发现平均值为 3.51 小时，最小值为 0 小时，最大值为 9.03 小时。如果用户在工作时使用产品，这是相当合理的。

现在，让我们继续到公式和模型拟合。像往常一样，我们将回顾摘要。

```py
formula = 'converted_to_paid_in_7_days ~ time_spent_in_hours'

model = smf.logit(formula=formula, data=df_input).fit()
print(model.summary().tables[1])
```

```py
=======================================================================================
                          coef    std err          z      P>|z|      [0.025      0.975]
---------------------------------------------------------------------------------------
Intercept              -1.3380      0.155     -8.635      0.000      -1.642      -1.034
time_spent_in_hours     0.5459      0.045     12.211      0.000       0.458       0.633
=======================================================================================
```

结果相当直接，正如我们在摘要中看到的一个变量：`每小时花费的时间`。接下来，让我们计算优势比。

```py
params = model.params
conf_int = model.conf_int()

odds_ratios = np.exp(params)
lower_confints = np.exp(conf_int[0])
upper_confints = np.exp(conf_int[1])

results = {
    'index' : ['Intercept', 'Time Spent in Hours'],
    'odds_ratios' : odds_ratios,
    'lower_confints' : lower_confints,
    'upper_confints' : upper_confints 
}

df_result = pd.DataFrame(results).reset_index(drop=True)
print(df_result)
```

```py
 index  odds_ratios  lower_confints  upper_confints
0            Intercept     0.262373        0.193656        0.355475
1  Time Spent in Hours     1.726079        1.581286        1.884130
```

太好了！我们已经获得了优势比。但是等等——这个值告诉我们什么？

由于变量是连续的，解释将略有不同 [2]。在这里，我们发现花费时间的优势比为 1.72。这可以解释如下：对于花费时间的每增加一个单位，我们预计看到转换为付费订阅的可能性增加 72%。

### 多变量的优势比

到目前为止，我们已经检查了各种情况，我们想要看到单个变量（无论是二元、分类还是连续）与结果之间的关系。

这种方法可能在现实中过于简化情况。原因是当我们逐个计算每个变量时，我们没有将其他可能的变量作为额外因素考虑。

例如，在我们的案例中，我们不仅应该在方程中包括付费功能的用法，还应该考虑一般的花费时间。这可以使用逻辑回归来估计。通常，逻辑函数的方程将类似于下面的方程，其中我们为每个变量有不同的系数。

![公式 7. 多变量逻辑函数](img/ee40ed6e567d4f3ab92012a41fda1ae1.png)

公式 7. 多变量逻辑函数

让我们看看如何在 Python 中实现这一点。首先，准备数据时添加新的变量：

```py
# Copy two fields that will be used from original dataset as df_input 
df_input = data[['usage_of_premium_feature', 'time_spent_in_hours', 'converted_to_paid_in_7_days']].copy()

# Map the output value to be numeric as 1 and 0
df_input['converted_to_paid_in_7_days'] = df_input['converted_to_paid_in_7_days'].map({True: 1, False:0})
```

然后，我们构建公式，添加两个变量：`usage_of_premium_feature` 和 `time_spent_in_hours`。这意味着我们想要使用高级功能使用和花费的时间作为预测因子来预测 7 天内的转化。

```py
formula = 'converted_to_paid_in_7_days ~ usage_of_premium_feature + time_spent_in_hours'

model = smf.logit(formula=formula, data=df_input).fit()
print(model.summary().tables[1])
```

```py
====================================================================================================
                                       coef    std err          z      P>|z|      [0.025      0.975]
----------------------------------------------------------------------------------------------------
Intercept                           -1.1144      0.165     -6.744      0.000      -1.438      -0.791
usage_of_premium_feature[T.True]     0.7643      0.220      3.478      0.001       0.334       1.195
time_spent_in_hours                  0.3750      0.065      5.752      0.000       0.247       0.503
====================================================================================================
```

仅从这个步骤来看，我们可以看到与单变量计算相比，结果存在差异。然而，让我们继续计算比值比：

```py
params = model.params
conf_int = model.conf_int()

odds_ratios = np.exp(params)
lower_confints = np.exp(conf_int[0])
upper_confints = np.exp(conf_int[1])

results = {
    'index' : ['Intercept', 'Use Premium Feature', 'Time Spent in Hours'],
    'odds_ratios' : odds_ratios,
    'lower_confints' : lower_confints,
    'upper_confints' : upper_confints 
}

df_result = pd.DataFrame(results).reset_index(drop=True)
print(df_result)
```

```py
 index  odds_ratios  lower_confints  upper_confints
0            Intercept     0.328097        0.237326        0.453586
1  Use Premium Feature     2.147432        1.395895        3.303588
2  Time Spent in Hours     1.455012        1.280466        1.653350
```

这里我们开始！高级功能使用的新的比值比是 2.147（初始值：5.904），而花费的时间是 1.455（初始值：1.726）。当我们包括花费的时间因素时，高级功能使用的效果会降低，但这究竟意味着什么，为什么值不同？

使用计算比值比的基本方法，我们不考虑其他因素（通常称为*混杂因素*）。因此，比值比被高估，因为模型只考虑了高级功能的使用作为影响因素。

在这种方法中，我们将花费的小时数作为一个因素与高级功能使用一起考虑。现在计算高级功能使用的比值比时，也*控制*了花费的小时数变量。这种计算的成果被称为*调整后的比值比*。

这就是为什么高级功能使用的比值比降低的原因：我们也在考虑花费的小时数因素。在确定调整后的比值比时，同样的计算也适用。

这种方法通常是在现实场景中更准确地表示受多个因素影响的成果的一种方式。

### 变量交互效应的比值比

前一部分的模型说明了多个因素与结果之间的关系，但它没有考虑到因素之间的交互项。一个具有两个变量交互项的模型描述了一个变量的效应如何依赖于另一个变量 [2]。

在我们的案例中，我们可以假设高级功能的使用和产品使用的小时数之间存在交互作用。因此，除了主要效应外，我们还将包括交互效应。一般来说，这可以描述为：

![式 8\. 具有交互项的两个变量的 Logit 函数](img/79fe3d1901e59ebf4ee5c7732fb8b732.png)

式 8\. 具有交互项的两个变量的 Logit 函数

尽管我们有两个变量，但我们现在获得了四个系数（包括截距），最后一个系数代表第一和第二个变量之间的交互作用。

由于第一个变量（高级功能使用）是二元的（1 或 0），交互项表示当用户仅使用高级功能时花费的时间效应。

在 statsmodels 中，我们可以使用`usage_of_premium_feature * time_spent_in_hours`构建一个公式。这个公式考虑了高级功能使用的主效应和时间消耗，以及它们之间的交互作用。如果我们只想检查交互项的影响，我们可以将公式写成`usage_of_premium_feature : time_spent_in_hours`。

让我们看看当我们使用主效应和交互项（数据准备与上一个示例完全相同）来拟合模型时，它是如何工作的。

```py
formula = 'converted_to_paid_in_7_days ~ usage_of_premium_feature * time_spent_in_hours'

model = smf.logit(formula=formula, data=df_input).fit()
print(model.summary().tables[1])
```

```py
========================================================================================================================
                                                           coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------------------------------------------------
Intercept                                               -0.9199      0.220     -4.176      0.000      -1.352      -0.488
usage_of_premium_feature[T.True]                         0.2120      0.478      0.443      0.658      -0.725       1.149
time_spent_in_hours                                      0.2825      0.096      2.953      0.003       0.095       0.470
usage_of_premium_feature[T.True]:time_spent_in_hours     0.1710      0.131      1.302      0.193      -0.086       0.428
========================================================================================================================
```

从摘要来看，如上方程所示，我们有四个系数，最后一个描述了交互效应。让我们看看优势比。

```py
params = model.params
conf_int = model.conf_int()

odds_ratios = np.exp(params)
lower_confints = np.exp(conf_int[0])
upper_confints = np.exp(conf_int[1])

results = {
    'index' : ['Intercept', 'Use Premium Feature', 'Time Spent in Hours', 'Interaction Term'],
    'odds_ratios' : odds_ratios,
    'lower_confints' : lower_confints,
    'upper_confints' : upper_confints 
}

df_result = pd.DataFrame(results).reset_index(drop=True)
print(df_result)
```

```py
 index  odds_ratios  lower_confints  upper_confints
0            Intercept     0.398560        0.258803        0.613789
1  Use Premium Feature     1.236104        0.484229        3.155432
2  Time Spent in Hours     1.326381        1.099633        1.599886
3     Interaction Term     1.186466        0.917190        1.534799
```

结果显示，与上一个模型相比，高级功能使用的主效应较低，其值为 1.236。另一方面，时间消耗的影响具有统计学意义；每增加一个单位，转换的可能性增加 32%。

从交互项来看，我们知道对于每个高级功能用户的单位增加，其可能性会增加额外的 18%，这是在 32%的主效应之上。对于非高级功能用户，交互效应没有影响。

## 结论

在深入探讨优势比系列的第一个文章中，我们讨论了如何逐步进行基本计算和可视化优势比。

在这篇文章中，我们借助逻辑回归模型扩展了对优势比的理解。我们首先探讨了逻辑回归与优势比之间的关系，以及我们如何利用这种关系来扩大优势比的应用范围，包括处理分类和数值变量、适应多个变量以及包含两个变量之间的交互作用。

作为一名数据分析师，我发现这种关系对于揭示数据背后的故事至关重要，而不仅仅是根据模型进行预测。在支持组织内部的决策制定过程中，这种洞察力是无价的。

* * *

希望您觉得这个系列有帮助，我期待在**评论部分**看到您的反馈！

**在[Medium](https://miqbalrp.medium.com/)**上关注我，获取更多类似主题的内容，并在**LinkedIn**上**联系我们**[`www.linkedin.com/in/miqbalrp/`](https://www.linkedin.com/in/miqbalrp/)。我很乐意进一步讨论这个主题，以支持您的分析用例！

也要记得**给我点赞（多多益善！）**来支持我继续撰写关于数据和数据分析主题的文章！👏👏👏👏👏👏👏👏

* * *

**参见我关于数据与数据分析主题的其他最近文章：**

> [**关心与否：使用 XmR 图表在指标中区分信号与噪声**](https://contributor.insightmediagroup.io/to-care-or-not-to-care-using-xmr-charts-to-differentiate-signals-from-noise-in-metrics-91f6980dd8e6)
> 
> [**在 Python 中探索 Auto ARIMA 进行多重时间序列预测**](https://miqbalrp.medium.com/exploring-autoarima-in-python-for-multiple-time-series-forecasting-2f3004ba5a49)

* * *

## 参考文献

## 参考文献

[1] Hosmer, D. W.，& Lemeshow, S. (1989). 应用逻辑回归。Wiley，纽约。

[2] UCLA 统计咨询组。 (n.d.). 我该如何解释逻辑回归中的优势比？([链接](https://stats.oarc.ucla.edu/other/mult-pkg/faq/general/faq-how-do-i-interpret-odds-ratios-in-logistic-regression/))
