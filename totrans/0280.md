# 使用 XGBoost 进行交叉验证——通过 Tidymodels 提升客户流失分类

> 原文：[`towardsdatascience.com/cross-validation-with-xgboost-enhancing-customer-churn-classification-with-tidymodels-fd9e1bc8696d`](https://towardsdatascience.com/cross-validation-with-xgboost-enhancing-customer-churn-classification-with-tidymodels-fd9e1bc8696d)

![Kevin Ku 在 Unsplash 上的照片](img/807ab2a909ab959f7a6c771f719ef448.png)

图片由 [Kevin Ku](https://unsplash.com/@ikukevk?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/closeup-photo-of-eyeglasses-w7ZyuGYNpRQ?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 提供

在我的 [之前文章](https://towardsdatascience.com/building-and-evaluating-classification-models-to-predict-customer-churn-with-tidymodels-de282075fc7b) 中，我展示了如何使用逻辑回归和随机森林构建客户流失预测模型。在这篇文章中，我想展示交叉验证如何通过确保其性能不依赖于单个训练/测试拆分来使建模过程更加稳健。

## 什么是交叉验证？

通过将数据分为训练集和测试集子集，实现交叉验证，模型在各个子集上进行拟合。目标是评估性能并将其推广到未见过的数据。这也可以帮助防止在模型在训练集上显著优于测试集的情况下过拟合，从而提高模型的鲁棒性。

* * *

由于我在上一篇文章中介绍了逻辑回归和随机森林，我将在这个例子中使用 XGBoost 展示交叉验证，使用相同的数据集——Simarpreet Singh 的 [银行客户流失二分类合成数据](https://www.kaggle.com/datasets/cybersimar08/binary-classification-of-bank-churn-synthetic-data)，该数据集可在 Kaggle 上找到，并受 [Creative Commons Attribution 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/) 保护。该数据集包括表示客户是否离开或留下的列 `"Exited"`，这就是我将要预测的内容。

```py
bankchurn_df <- read.csv("./data/bank_churn.csv")
bankchurn_df |> 
  glimpse()
```

![图片](img/ad7c8bc3852b19c5389afec29ea17c7d.png)

* * *

## 代码

本文中所有代码的 GitHub 仓库可以在我的 [GitHub 仓库](https://github.com/deepshamenghani/tidymodels-customer-churn-classification) 中找到。

* * *

下面我将介绍构建 XGBoost 交叉验证所需的所有步骤。如果你已经阅读了我之前关于 Tidymodels 分类建模的文章，那么你可以跳到步骤 4，因为你可能已经熟悉了环境设置、数据清洗、数据拆分和特征工程。

让我们开始吧！

## 步骤 0：设置环境

在加载之前，通过运行 `install.packages("package_name")` 安装所需的包。

```py
# Loading packages
library(tidyverse)
library(tidymodels)
```

## 步骤 1：清洗数据

我将移除包含术语 `'Surname'` 的列，因为它们作为模型特征将不再相关。我还会将输出变量 `Exited` 转换为因子变量以进行二元分类。

```py
bankchurn_df_upd <- bankchurn_df |> 
  select(Exited, everything()) |> 
  mutate(Exited = as.factor(Exited)) |> 
  select(-contains("Surname"))
```

## 第 2 步：分割数据

我将使用 `initial_split()` 命令将数据集分割成训练集和测试集，并使用 `training()` 和 `testing()` 函数访问分割。

```py
# Splitting the data into training and test sets
set.seed(123)
bc_split <- initial_split(bankchurn_df_upd, prop = 3/4, strata = Exited)
train_data <- training(bc_split)
test_data <- testing(bc_split)
```

这是分割看起来像什么：

![图片](img/4341e8c35dfb3c56bb18acddca1dabed.png)

## 第 3 步：特征工程

我将使用 `recipe()` 函数设置一系列步骤，用于常见的特征工程任务。在这个场景中，我将将名义变量转换为虚拟变量，移除任何具有零方差的列，并对数值预测变量进行归一化。

```py
bc_recipe <- recipe(Exited ~ ., data = bankchurn_df_upd) |>
  step_dummy(all_nominal(), -all_outcomes()) |>
  step_zv(all_numeric()) |>
  step_normalize(all_numeric()) |>
  prep()
```

![图片](img/26beeb3971d6996bf7f45c562dd938c1.png)

## 第 4 步：创建 XGBoost 模型规范

我将通过选择一些初始参数值来设置 XGBoost 的模型规范。本文不会涵盖调整，但这是一个很好的概念，可以通过调整这些参数的最佳值来提高性能。

```py
# XGBoost model specification
xgb_mod <- boost_tree(
  mode = "classification", trees = 1000, tree_depth = 6, learn_rate = 0.01, loss_reduction = 0, sample_size = 1, mtry = 3, min_n = 10) |> 
  set_engine("xgboost")
```

![图片](img/98ed4721a0db360d8cce52c3c6bc4867.png)

## 第 5 步：创建工作流程

我现在将创建一个结合了食谱和模型的流程，用于训练。工作流程有助于将预处理步骤和模型规范组合在一起，以便在训练和验证步骤中一致地应用相同的步骤。

```py
xgb_workflow <- workflow() |> 
  add_model(xgb_mod) |> 
  add_recipe(bc_recipe)
```

![图片](img/84e5ec102f68c1b903eedcae2c182e34.png)

## 第 6 步：交叉验证设置

要创建交叉验证折，我将使用 `vfold_cv()` 命令，我将提供数据集和 "v" 的值，它表示我想要创建的折数。对于这个场景，我将将其设置为 5 以加快运行速度，但默认值是 10。交叉验证将帮助在不同的数据子集上训练和评估模型，以更可靠地评估其性能。

```py
# Cross-validation setup
set.seed(123)
bc_folds <- vfold_cv(bankchurn_df_upd, v = 5, strata = Exited)
```

![图片](img/334d37055f02da3714b75f597de390f9.png)

## 第 7 步：拟合和评估交叉验证折

现在我已经创建了模型工作流程，我将在训练数据集上拟合模型，但将使用交叉验证折而不是单一数据分割。

```py
xgb_res <- xgb_workflow |> 
  fit_resamples(resamples = bc_folds, 
                metrics = metric_set(roc_auc, 
                                     accuracy, 
                                     sensitivity, 
                                     specificity), 
                control = control_resamples(save_pred = TRUE))
```

在这一步：

+   `fit_resamples()` 函数将工作流程拟合到 `bc_folds` 中的每个重采样折。

+   `metric_set()` 函数指定了我在下一个命令中想要访问的指标。

+   `control_resamples(save_pred = TRUE)` 选项保存了每个折的预测，我可以使用这些预测来构建和比较 ROC 曲线。

![图片](img/bfcf5d6d32d078281788c6a115ac9277.png)

我将使用 `collect_metrics()` 来评估所有折的平均指标。请注意，这里的指标与我在之前的 `fit_resamples()` 函数中输入的相同。

![图片](img/fc9a21423d0c3d2960a218c211b8d32e.png)

我还将查看通过在结果上运行 `conf_mat_resampled()` 函数得到的重采样训练集的混淆矩阵。

![图片](img/d8cd30943e8ab5c685c923468c7ba4c9.png)

我可以使用 `autoplot()`轻松地同时绘制所有折叠的 ROC 曲线，通过按折叠 ID 对其进行分组。

```py
xgb_res %>%
  collect_predictions() |> 
  group_by(id) |> 
  roc_curve(Exited, .pred_1) |> 
  autoplot()
```

![图片](img/3e17f3ec2fa89dfc5fd604b1b01d549b.png)

现在我已经理解了 XGBoost 如何通过交叉验证在不同数据集上表现，并通过不同的训练/测试数据集组合测试了其可靠性，我将在我分割的训练数据集上拟合 XGBoost 模型。

## 第 8 步：拟合训练数据集并在测试数据集上评估

我将根据 ROC AUC 指标提取表现最佳的流程，并使用 `last_fit()` 在整个训练集分割上训练模型。此函数将模型拟合到训练数据集，并在单步中评估它在测试数据集上的表现。

然后，我将使用 `collect_predictions()` 在最终拟合上获取测试数据集上的预测。

```py
best_params <- xgb_res |> 
  select_best(metric = "roc_auc")

final_xgb_workflow <- xgb_workflow |> 
  finalize_workflow(best_params)

final_fit <- final_xgb_workflow |> 
  last_fit(bc_split)

test_predictions <- final_fit |> 
  collect_predictions()
```

![图片](img/c722120bee331f3045fda5791e90ecd7.png)

与交叉验证类似，我将使用 `collect_metrics()` 从这个最终拟合的模型中提取指标，并使用 `autoplot()` 构建 ROC 曲线。

```py
# Collecting the final fitted results
final_fit |> 
  collect_metrics()

# Visualizing the ROC curve
test_predictions |> 
  roc_curve(truth = Exited, .pred_1) |>
  autoplot()
```

![图片](img/b79abaf079f2e42572e0ed94c6dfabff.png)![图片](img/e513c1e657398fd6c8e6cdda81d83069.png)

希望这篇文章能帮助你理解如何使用 Tidymodels 实现交叉验证。下一步伟大的步骤是调整模型以找到最佳拟合参数，这将在另一篇文章中介绍。

本文中所有代码的链接可以在我的 [GitHub 仓库](https://github.com/deepshamenghani/tidymodels-customer-churn-classification)中找到。

* * *

如果你愿意，可以在 [LinkedIn](https://www.linkedin.com/in/deepshamenghani/) 上找到我。

* * *

本文中的所有图片均为作者创作，除非另有说明。
