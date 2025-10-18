# 使用 Tidymodels 构建和评估预测客户流失的分类模型

> 原文：[`towardsdatascience.com/building-and-evaluating-classification-models-to-predict-customer-churn-with-tidymodels-de282075fc7b`](https://towardsdatascience.com/building-and-evaluating-classification-models-to-predict-customer-churn-with-tidymodels-de282075fc7b)

# 使用 Tidymodels 构建和评估客户流失分类模型

![图片](img/828daa9e2e7b57ef54a9f0b67ea09770.png)

当我最初学习构建模型时，很久以前，有很多人在不同包中构建模型的不同方法，参数名称也不同。然后，当我开始使用`tidymodels`时，我非常惊喜地发现它如何高效地允许我在各种场景和引擎中一致地编写模型构建的代码。这意味着我不再需要记住不同模型的一百种不同格式和参数，比较输出变得容易得多。

在这篇文章中，我将通过一个非常常见的客户流失预测场景的例子来引导您了解使用 tidy 方式构建模型的标准格式以及比较结果。

***

## 代码

文章中所有代码的 GitHub 仓库可以在我的[GitHub Repo](https://github.com/deepshamenghani/tidymodels-customer-churn-classification)找到。

***

## 让我们开始建模

### 第 0 步：设置环境

您可以通过运行单个命令，例如`install.packages("package_name")`，来安装所需的包，或者运行以下命令来加载所有包，该命令仅在它们不存在时安装它们，然后加载它们。

```py
# Loading packages

packages <- c("tidyverse", "tidymodels", "skimr", "GGally")

package.check <- lapply(packages, FUN = function(x) {
  if (!require(x, character.only = TRUE)) {
    install.packages(x, dependencies = TRUE)
    library(x, character.only = TRUE)
  }
})
```

### 第 1 步：数据集

对于这个练习，我使用了 Simarpreet Singh 提供的[银行客户流失合成数据二分类](https://www.kaggle.com/datasets/cybersimar08/binary-classification-of-bank-churn-synthetic-data)，该数据在 Kaggle 上以[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)许可下可用。

数据集包含一个名为`"Exited"`的列，表示客户是否离职，这就是我将要预测的内容。我将首先加载数据集，并初步了解数据集的概貌：

```py
bankchurn_df <- read.csv("./data/bank_churn.csv")

bankchurn_df |> 
  glimpse()
```

![图片](img/b0c473ad20f2238aae6568180675c6a2.png)

### 第 2 步：数据清洗

我将删除包含`'Surname'`术语的列，因为它们不会作为模型的特征相关。我还会将输出变量`Exited`转换为因子变量，以进行二元分类。

```py
bankchurn_df_upd <- bankchurn_df |> 
  select(Exited, everything()) |> 
  mutate(Exited = as.factor(Exited)) |> 
  select(-contains("Surname")) 
```

### 第 3 步：数据探索性分析

我将使用`skim()`命令在深入某些列之前生成对数据的初步理解。此命令提供了每个列的分布情况，这有助于我了解并非所有变量都在相同的尺度上。

```py
bankchurn_df_upd |> 
  skim()
```

![图片](img/0b462357ae6371f6cf85820139f61015.png)

现在，我将检查几个预测变量，以了解它们与输出变量的关系，使用`ggpairs()`。

```py
bankchurn_df_upd |> 
  select(Exited, CreditScore, Age, Tenure, Balance) |> 
  ggpairs(mapping = aes(colour = Exited, alpha = 0.3)) +
  scale_fill_manual(values=c('darkgreen', 'red')) +
  scale_colour_manual(values=c('darkgreen', 'red'))
```

![图片](img/5943e4443353fb600e6d38c79a1f8eb3.png)

此包快速帮助理解变量之间的关系。我现在将检查`Gender`、`Location`和输出变量之间的关系。

![图片](img/bbcb603deb540bfeaaa9a7a30c4537cb.png)

相关系数参数突出显示预测变量之间是否存在任何强烈的关系。

让我们转到建模阶段。

### 第 4 步：训练/测试分割

在任何建模中，我的第一步将是保留一个随机测试集以预测训练模型的准确性。我将使用`initial_split()`命令来完成此操作。我将设置种子以实现可重复性，并使用`training()`和`testing()`函数访问分割。

```py
set.seed(123)
bc_split <- initial_split(bankchurn_df_upd, prop = 3/4, strata = "Exited")

train_data <- training(bc_split)
test_data <- testing(bc_split)
```

### 第 5 步：特征工程

基于之前进行的探索性数据分析，我将进行一些基础特征工程，使用`recipe()`可以使这一过程变得非常简单。它有助于创建一组可重复的步骤，而无需为常见的特征工程任务编写详细的代码。在这种情况下，我想：

+   将名义变量转换为虚拟变量，保留输出。

+   移除可能只包含单个值或具有零变异性的任何变量。

+   标准化数值预测变量，因为其中一些变量处于不同的尺度上。

```py
bc_recipe <- recipe(Exited ~ ., data = bankchurn_df_upd) |>
  step_dummy(all_nominal(), -all_outcomes()) |>
  step_zv(all_numeric()) |>
  step_normalize(all_numeric()) |>
  prep()

bc_recipe |> 
  bake(new_data = NULL) 
```

![图片](img/161a7bb7916fa119fc895db240d675d1.png)

### 第 5 步：创建模型规范和工作流程

我将创建两个模型规范和工作流程，这将展示`tidymodels`中的`parsnip`如何允许以标准化的方法创建这些模型。

> 逻辑回归：

```py
lr_mod <- logistic_reg() |> 
  set_mode("classification") |> 
  set_engine("glm")

lr_mod
```

![图片](img/0c10c4081bcdc243de98fefded776df5.png)

我现在将创建一个结合配方和模型进行训练的工作流程。

```py
lr_workflow <- 
  workflow() |> 
  add_model(lr_mod) |> 
  add_recipe(bc_recipe)

lr_workflow
```

![图片](img/3d2dc9a75739a3a9387b6f59842b01b5.png)

> 随机森林：

我将对随机森林模型重复上述步骤。注意创建模型规范和工作流程的相似结构。

```py
rand_forest_ranger_model <- rand_forest(
  mode = "classification", mtry = 10, trees = 500, min_n = 20) |>
  set_engine("ranger", importance = "impurity") 

rand_forest_ranger_model

rf_workflow <- workflow() |> 
  add_model(rand_forest_ranger_model) |> 
  add_recipe(bc_recipe)

rf_workflow
```

![图片](img/a65e3081c8fdbbd7dd20be89098ddf43.png)![图片](img/0dde040c7c940245a4c6546111758a5b.png)

### 第 6 步：拟合数据

我将使用`fit()`函数使用创建的工作流程将数据拟合到训练数据集。

```py
lr_fit <- 
  lr_workflow |>
  fit(data = train_data)

rf_fit <- 
  rf_workflow |>
  fit(data = train_data)
```

### 第 7 步：特征重要性

对于线性模型，有一个名为`tidy()`的命令，允许以简单的方式访问先前拟合模型的组件。一旦我访问了这些，我将根据一定的指标（在这种情况下是 p 值）排列预测变量。

```py
lr_fit |> 
  extract_fit_parsnip() |> 
  tidy() |> 
  arrange(p.value)
```

![图片](img/b67a0c68fe5486733c195a092f1b37e8.png)

对于随机森林，我将使用`extract_fit_parsnip()`来提取拟合。然后，我将使用`importance()`命令提取特征及其指标。

```py
extract_fit_parsnip(rf_fit)$fit |> 
  ranger::importance() |> 
  enframe() |> 
  arrange(desc(value))
```

![图片](img/60bf7b68547809ec435ffb63452372f1.png)

### 第 8 步：在测试数据集上进行预测

对于这两个模型，我将使用之前拟合好的模型上的`predict()`函数来对测试数据集进行预测。对于二元分类，默认情况下，这会返回预测的类型类别 0 或 1。为了得到作为概率的值，我将参数类型更新为"prob"。

```py
# Logistic regression
class_pred_lr <- predict(lr_fit, test_data)
prob_pred_lr <- predict(lr_fit, test_data, type = "prob")

# Random forest
class_pred_rf <- predict(rf_fit, test_data)
prob_pred_rf <- predict(rf_fit, test_data, type = "prob")
```

下面是一个展示类别和概率输出的示例：

![图片](img/5c4a57c8bf51b0a95fe777c116b7b73c.png)

为了在同一张表中访问这两个指标，我将这两种预测类型合并到一个单独的数据框中，因为我认为这两种类型的输出在业务场景中都是相关的。然后，我将这些输出绑定到原始测试数据集上，这样我可以在同一张表中看到类别、概率和原始的“退出”值，以便比较结果。下面是最终合并后的表格。

```py
# Logistic regression
lr_preds_combined <- 
  data.frame(class_pred_lr, prob_pred_lr) |> 
  select(class = .pred_class, prob_no = .pred_0, prob_yes = .pred_1) |> 
  bind_cols(test_data)

# Random forest
rf_preds_combined <- 
  data.frame(class_pred_rf, prob_pred_rf) |> 
  select(class = .pred_class, prob_no = .pred_0, prob_yes = .pred_1) |> 
  bind_cols(test_data)
```

![图片](img/753b5ad26a51ed7f70d6f7e6cd8e6bee.png)

现在我有了预测结果，让我们继续测量这些模型的准确率。

### 第 9 步：理解性能指标

> ROC 曲线

ROC 曲线显示了在不同阈值下二元分类方法的性能。它绘制了真正例率（TPR）与假正例率（FPR）的关系。我将使用`roc_curve()`函数获取 ROC 曲线的值。

```py
# Logistic regression
lr_roc <- lr_preds_combined |> 
  roc_curve(truth = Exited, prob_no) |> 
  mutate(model = "Logistic Regression") 

# Random forest
rf_roc <- rf_preds_combined |> 
  roc_curve(truth = Exited, prob_no) |> 
  mutate(model = "Random forest")

# Combine roc curve values
lr_roc |> 
  bind_rows(rf_roc) |> 
  glimpse()
```

![图片](img/0db1716852f6547c4fe7ad06a7238634.png)

我可以使用`autoplot()`函数来可视化 ROC 曲线，但在这个案例中，我将使用 ggplot2 从头开始绘制，以便在同一张图上看到两个模型的 ROC 曲线。

```py
lr_roc |> 
  bind_rows(rf_roc) |> 
  ggplot(aes(x = 1 - specificity, y = sensitivity, color = model)) +
  geom_line() +
  geom_abline(lty = 2) +
  labs(y = "True Positive Rate", 
       x = "False Positive Rate",
       title = "ROC curve") +
  theme_bw()
```

![图片](img/1a127c85bdf3fbb79c2044ca79ee2729.png)

> 混淆矩阵

混淆矩阵是一个总结分类模型性能的表格。`tidymodels`中的`caret`包提供了一个名为`confusionMatrix()`的函数，它提供了大量有用的信息。我将使用这个函数来比较两个模型在选定最终模型之前的指标。

```py
# Logistic regression
caret::confusionMatrix(lr_preds_combined$class,
                                lr_preds_combined$Exited,
                                positive = "1")

# Random forest
caret::confusionMatrix(rf_preds_combined$class,
                                rf_preds_combined$Exited,
                                positive = "1")
```

![图片](img/ac4f16717d15958e828a1ec8a66feff9.png)

随机森林模型在大多数指标上表现更好，包括准确率和特异性，而逻辑回归的敏感性略高。然而，随机森林的计算需求可能更高。因此，根据准确率、特异性和敏感性对特定业务场景的重要性，可以选择突出显示任一模型。

***

## 下一步

我希望这篇文章能帮助你理解`tidymodels`框架内一系列包提供的强大一致的方法。虽然我只介绍了两个模型来展示其价值，但还有很多其他模型可以使用类似的语法构建。

要使这些模型更加可靠，另一种方法是使用`tidymodels`中提供的工具进行交叉验证。我将在另一篇文章中介绍这一点。

***

本文中所有代码的 GitHub 仓库地址为[我的 GitHub 仓库](https://github.com/deepshamenghani/tidymodels-customer-churn-classification)。如果你愿意，可以在[LinkedIn](https://www.linkedin.com/in/deepshamenghani/)上找到我。

***

本文中的所有图片均为作者原创，除非另有说明。
