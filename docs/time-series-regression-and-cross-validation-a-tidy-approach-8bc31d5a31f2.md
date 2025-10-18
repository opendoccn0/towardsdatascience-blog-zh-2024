# 时间序列回归和交叉验证：整洁方法

> 原文：[`towardsdatascience.com/time-series-regression-and-cross-validation-a-tidy-approach-8bc31d5a31f2`](https://towardsdatascience.com/time-series-regression-and-cross-validation-a-tidy-approach-8bc31d5a31f2)

![由 Aron Visuals 在 Unsplash 上拍摄的照片](img/b035a95618402831bf2f403708bc0bca.png)

由 [Aron Visuals](https://unsplash.com/@aronvisuals?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/selective-focus-photo-of-brown-and-blue-hourglass-on-stones-BXOXnQ26B7o?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 拍摄的照片

时间序列预测方法始终在发展，虽然 ARIMA 已经是基础，但机器学习模型也显示出巨大的潜力。在各个行业中，有许多场景可以从更准确地模拟其数据中受益。在本文中，我将解决这样一个场景——预测销售。让我们直接进入正题以节省时间（你懂我的意思吗？）。

* * *

## 代码

在我的 [GitHub 仓库](https://github.com/deepshamenghani/time-series-regression-tidymodels)中可以找到重建本文中所有内容的代码。

## 数据集

对于这个练习，我使用了一个 [Samuel Cortinhas 的时间序列练习数据集](https://www.kaggle.com/datasets/samuelcortinhas/time-series-practice-dataset)，该数据集可在 Kaggle 上找到，并遵循 [CC0: 公共领域](https://creativecommons.org/publicdomain/zero/1.0/)。这个数据集包含覆盖 10 年（2010-2019）的模拟时间序列数据，包括日期、商店 ID、产品 ID 和销售。对于这次分析，我选择了一个单独的商店和产品，以专注于回归组件。

![](img/cbbb79dc9ef8524c57bbbb701143b203.png)

* * *

## 时间序列分析

### 第零步：设置

我将使用以下包来构建我的数据探索和回归。在加载之前，可以使用命令 `install.packages("package_name")` 安装它们。

```py
# Load required libraries
library(tidyverse)
library(lubridate)
library(tidymodels)
library(modeltime)
library(timetk)
library(viridis)
```

### 第一步：日期及其所有可能的内容！！

日期是我最喜欢的变量，因为单个日期序列中包含了如此多的信息。在这种情况下，我将从日期列创建新的特征，以探索它们与销售的关系。但首先，我将使用 `as.Date()` 清理日期列，因为它作为字符字符串并没有太大的用处。

```py
data <- data |> 
  mutate(date = as.Date(date, format = "%m/%d/%Y"))
```

接下来，我将从这个日期列创建新的特征用于回归。`Lubridate` 包提供了一系列方便的函数来简化这个过程。

```py
# Preprocess data to include time-related factors
df <- data |> 
  mutate(
    year = year(date),  
    semester = factor(semester(date)),  
    quarter = factor(quarter(date)),  
    day_in_week = factor(wday(date, label = TRUE)),  
    week_in_year = factor(week(date)),  
    day_in_year = factor(yday(date)), 
    month = factor(month(date, label = TRUE)) 
  )
```

这就是现在数据的样子：

![](img/072dcad7e834611cd3af9482906b2acb.png)

### 第二步：数据探索

通过从单个日期列生成的所有这些新有趣的特征，我将探索它们与销售之间的关系。我将从年度季节性开始。

```py
df %>%
  ggplot(aes(date, sales)) +
  geom_line(alpha = 1, size = 1, color = "darkblue") +  
  theme_bw() +
  labs(title = "Daily Sales Distribution Over Time", x = "Date", y = "Sales") +
  scale_x_date(date_labels = "%Y", date_breaks = "2 years") +  
  scale_y_continuous(labels = scales::comma) 
```

![](img/706560f5b36f8238eb8dce137c6ed131.png)

随着时间的推移，销售数据中存在明显的季节性和一定的趋势。我现在将研究它与星期几的关系。

```py
df |>
  ggplot(aes(day_in_week, sales, color = day_in_week)) +
  geom_boxplot() +
  geom_jitter(alpha = 0.1) +
  theme_bw() +
  scale_colour_viridis_d() +
  labs(title = "Daily Sales Distribution by Day of Week", x = "Day of the Week", y = "Sales") +
  scale_x_discrete() +
  scale_y_continuous(labels = scales::comma)
```

![图片](img/ed5f0007637b0c49f918c3e5898619fd.png)

现在，我将查看按月份的分布情况。

```py
df |> 
  ggplot(aes(month, sales)) +
  geom_violin(color = "darkgreen") +  
  geom_jitter(alpha = 0.2, aes(color = sales)) +  
  theme_light() +
  geom_smooth(method = "loess", se = FALSE) +  
  scale_colour_viridis_c() +
  labs(title = "Daily Sales Distribution by Month", x = "", y = "Sales", color= "Sales")
```

![图片](img/4a40f782a8d11cf69340c585f1fed4e7.png)

现在，让我们继续建模。

### 第 3 步：拆分数据并设置交叉验证

> 训练集和测试集

我将使用 `tidymodels` 中的 `initial_time_split()` 函数将我的数据拆分为训练集和测试集。

```py
 df_split <- df |> 
  initial_time_split(prop=0.9)  # 90% of data for training, 10% for testing

df_train <- training(df_split)
df_test <- testing(df_split)
```

这就是拆分的外观：

![图片](img/dae525d0a3e2a937738dac8ff653322f.png)

> 设置交叉验证

交叉验证可以通过在输入数据的一组子集上训练模型并在剩余数据上评估它们来评估模型。常规交叉验证方法随机选择数据点并将它们分配到训练数据集。然而，这种方法不适合时间序列，因为数据需要按顺序排列。`Timetk` 包有一个名为 `time_series_cv()` 的优秀功能，可以专门用于为时间序列数据集创建交叉验证折，并可视化这些拆分。

```py
# Create the cross-validation folds
df_folds <- 
  time_series_cv(
    df_train, 
    initial = "3 years", 
    assess = "1 year", 
    skip = "6 months",
    slice_limit = 5)  

# Visualize the splits
plot_time_series_cv_plan(df_folds, date, sales)
```

![图片](img/2b04b11e51921cfff5413dfe8f180f7e.png)

### 第 4 步：为建模准备数据

`recipe` 是一个可以用来创建新预测变量并执行模型所需的一些预处理的对象。我将创建两个 `recipe` 对象，因为我想要尝试两种模型，一个用于 `auto ARIMA`，另一个用于 `random forest`。`recipe()` 的第一步是回归公式。

```py
recipe_autoarima <- 
  recipe(sales ~ date,
         data = df_train)
```

对于第二个随机森林配方，我将使用 `step_holiday()` 添加一个特征，该特征将日期数据转换为表示公共假期的二进制指示变量。我将使用 `step_rm()` 删除日期列，并使用 `step_dummy()` 将所有名义预测变量转换为虚拟变量。

```py
recipe_rf <- 
  recipe(sales ~ ., data = df_train) |>
  step_holiday(date, holidays = timeDate::listHolidays("US")) |>  
  step_rm(date) |>  
  step_dummy(all_nominal_predictors())
```

这就是配方对象的外观：

![图片](img/def97248af832254d98f289b6453b825.png)

配方对象非常棒，因为它们有助于创建一系列步骤，这些步骤可以在训练集和测试集之间复制，而无需编写冗长的特征工程代码。我认为这就像是特征工程的简写！

以下命令可以运行以了解配方对象如何更新数据集以及它创建的所有新编辑列。

```py
recipe_rf |> prep() |> bake(new_data = NULL)
```

### 第 5 步：模型规格和重采样

一旦创建了配方，我将为两个模型中的每一个创建一组规格。我将使用 `Modeltime` 进行 ARIMA，使用 `Tidymodels` 进行随机森林。这些提供了一种创建多个模型的一致步骤流的方法。

```py
# Model specification for auto arima
auto_arima_spec <- arima_boost() |> 
  set_mode("regression") |> 
  set_engine('auto_arima_xgboost')

# Model specification for random forest
rf_spec <- 
  rand_forest(trees = 500) |>  
  set_mode("regression") |> 
  set_engine("ranger")
```

### 第 6 步：工作流程集

`workflow()` 是一个可以将预处理、建模和后处理请求捆绑在一起的对象。当使用多个模型和重采样时，我发现使用 `workflow sets` 更方便。

现在，我将使用`workflow_set()`将配方对象与相应的模型规范结合起来。默认情况下，`cross`参数设置为`TRUE`，这使得每个配方对象与每个模型规范相匹配。在这种情况下，我将它设置为`FALSE`，因为我想要将每个配方对象与其相应的模型规范相匹配。

```py
workflowset_df <- 
  workflow_set(
    list(recipe_autoarima, recipe_rf),
    list(auto_arima_spec, rf_spec),
    cross=FALSE
  )
```

这就是工作流程对象的样子。请注意，它目前没有任何结果，但有一些占位符，一旦交叉验证完成，就会存储结果。

![图片](img/4f61ab3ae46b050dc95fa679ff4cd878.png)

### 第 7 步：拟合模型的时间到了

到目前为止，我已经创建了新特征，预处理了数据，创建了模型规范，并构建了工作流程集。现在，我将使用训练集和重采样折来拟合模型。我将把结果存储在`df_results`中以供以后分析。

```py
df_results <-
  workflow_map(
    workflowset_df,
    "fit_resamples",
    resamples = df_folds
  )
```

这将遍历`workflowset_df`中的所有工作流程，对每个工作流程应用`fit_resamples`函数，使用`df_folds`交叉验证对象。这些运行的每个结果都存储在`df_results`中相应的模型行下。请注意，结果列现在已填充了交叉验证的结果。如果需要，可以使用`unnest()`提取这些结果。

![图片](img/bd639a74442cc2a2c76ccb7b0e2e71a3.png)

结果也可以通过`autoplot()`命令快速可视化，这是`tidymodels`的一个非常酷的功能。

```py
autoplot(df_results) 
```

![图片](img/9520bc1a664ade6765dd484f68c19d34.png)

看起来，在所有重采样中，与 ARIMA 相比，随机森林的 RMSE（均方根误差）和 R-Squared 更好。

### 第 8 步：拟合测试数据

现在，我将根据`df_results`中的结果，通过排名最低的 RMSE（均方根误差）来识别表现最好的模型。我将检索其 ID 和参数，并将此优化模型拟合到训练数据上。然后，我将使用此模型在测试数据集上进行评估，并检查新的指标。

```py
# Get the id of the workflow that has the highest rmse
best_workflow_id <- df_results %>%
  rank_results(rank_metric = "rmse") %>%
  head(1) %>%
  pull(wflow_id)  

## Get the parameters associated with the best_workflow_id.
best_params <- df_results %>%
  extract_workflow_set_result(id = best_workflow_id) %>%
  select_best(metric = "rmse")  

## Get the workflow associated with the best_workflow_id.
best_workflow <- df_results %>%
  extract_workflow(id = best_workflow_id)  

# Finalize the workflow with the best parameters
finalized_workflow <- finalize_workflow(best_workflow, best_params) 

finalized_workflow
```

这就是最终工作流程的样子：

![图片](img/67c6b5eacc427a837ab02c9adee3d773.png)

现在，我将使用此工作流程通过`fit()`和`augment()`在测试数据集上进行预测。我将根据这些预测测量指标。

```py
predictions <- finalized_workflow %>%
  fit(df_train) %>%
  augment(df_test)  

## Calculate evaluation metrics
evaluation_metrics <- metric_set(rmse, mae, rsq)
results <- evaluation_metrics(predictions, truth = sales, estimate = .pred) 
print(results) 
```

这就是最终指标的样子：

![图片](img/445351753c625b787a821b88e1b4e44e.png)

很不错！

***

## 你做到了！

希望这篇文章清楚地说明了`tidymodels`、`modeltime`和`timetk`如何提供一个强大的框架来构建时间序列回归模型，并且你将尝试使用它！虽然我是为单个商店和产品 ID 创建的，但这可以是一个构建 Shiny Web 应用的绝佳用例，该应用可以为任何商店和产品组合复制此功能。祝编码愉快。

*** 

## 代码

重新创建本文中所有内容的代码可以在我的[GitHub 仓库](https://github.com/deepshamenghani/time-series-regression-tidymodels)中找到。

***

如果你想，可以在[领英](https://www.linkedin.com/in/deepshamenghani/)上找到我。

***

除非另有说明，文章中的所有图片均为作者所有。
