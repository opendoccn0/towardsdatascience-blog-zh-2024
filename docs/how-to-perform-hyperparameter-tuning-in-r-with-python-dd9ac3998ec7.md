# 如何使用 Python 在 R 中执行超参数调整

> 原文：[`towardsdatascience.com/how-to-perform-hyperparameter-tuning-in-r-with-python-dd9ac3998ec7`](https://towardsdatascience.com/how-to-perform-hyperparameter-tuning-in-r-with-python-dd9ac3998ec7)

![由 James Coleman 在 Unsplash 上的照片](img/4da0abbf917549edbac45a14582c22cf.png)

由[James Coleman](https://unsplash.com/@jhc?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

## 简介

数据科学和人工智能专业人士通常在构建机器学习模型以生成预测时，会花费大量时间收集数据、清理数据、准备数据以及选择完美的算法。然而，模型性能并不总是符合预期的期望。这是因为设置基线模型后，没有涵盖一个重要的步骤。是的，你想到的是正确的——调整超参数，这些参数是指导我们的模型学习和做出更好预测的设置。有时，即使使用了强大的机器学习算法，模型的表现也可能不佳，因为其超参数没有得到精细调整。然而，手动搜索最佳的超参数集并应用它们既无聊又耗时。那么，**超参数调整**是什么，为什么在开发机器学习模型时了解它很重要？

## 为什么超参数调整在机器学习中很重要

超参数调整提高了机器学习模型的表现。找到模型的最佳设置确保它以最有效的方式从数据中学习。这反过来又提高了预测的准确性，并使模型在现实世界的情况中更加可靠和有用。

广泛的领域，如医疗保健、银行、金融、农业等，确实可以从高度精确的模型中受益。另一方面，未正确调整的机器学习模型可能表现不佳，可能导致预测不准确。在这种情况下，企业和组织可能会在决策过程中犯下可能代价高昂的错误。此外，调整良好的模型可以更好地泛化到新的、未见过的数据，从而降低过拟合的风险并提高鲁棒性。

## 为什么 R 用户需要 Python 来进行超参数调整？

对于超参数调整，一些 Python 库在 R 中可用的库中表现更好，尤其是在高级深度学习模型和大规模优化方面。

让我们看看两种语言中用于超参数调整要求的包的一些关键特性。

用于超参数调整的 Python 库，如 Optuna、hyperopt 和 scikit-learn，表现良好，尤其是在深度学习和大规模优化需求方面。这些库也与 TensorFlow 和 Keras 很好地集成，高效地处理复杂的超参数空间，并使用剪枝来节省时间和资源。

类似于 caret、mlr3、tune、GA 和 ecr 的 R 包也提供了强大的超参数调优工具。它们支持自动化方法，如网格搜索、随机搜索、贝叶斯优化和进化算法，并包括剪枝来提高模型性能。

考虑到上述内容，我们可以说，尽管像 GA、ecr 和 caret 这样的 R 包在超参数优化方面可能是一个不错的选择，但 Optuna 提供了诸如动态搜索空间和剪枝策略等高级功能，这使得它在处理复杂模型和大数据集时非常高效。此外，Optuna 拥有用户友好的 API，可以轻松与 Python 的深度学习库集成，使其更加灵活且易于使用。

为了优化模型性能和提高准确性，像 Python 中的 Optuna 这样的自动化超参数优化工具可以帮助找到最佳的超参数组合，以最大化模型性能。

## 为什么你应该在 R 中使用 Optuna？

![由作者使用 AI（Gemini 1.5 Flash）生成的图像](img/573a2f90f744259c64cc2bcc1fc4a68f.png)

由作者使用 AI（Gemini 1.5 Flash）生成的图像

Optuna 是超参数调优的强大工具。它使用诸如树结构帕累托估计器（TPE）等技术来有效地探索设置。你可以同时运行多个试验，从而加快过程并提高模型性能。

Optuna 能够很好地处理高维搜索空间。它采用异步搜索和剪枝来节省时间和资源。它支持并行执行，允许同时运行多个实验。此外，Optuna 的可视化工具有助于你更好地理解和优化模型。

Optuna 使用贝叶斯优化，这种方法非常有效，因为它生成目标函数的概率模型，然后使用它来选择最有希望的超参数以评估下一步。因为它专注于搜索空间中最有希望的领域，所以这种方法比随机搜索或网格搜索更有效。贝叶斯优化通过不断用新数据更新其模型，确保搜索过程在准确性和效率上随着时间的推移而提高。

贝叶斯优化在医疗保健领域找到了应用，因为它可以智能地建议药物发现中的最佳化学物质，优化个性化治疗方案，微调医疗 AI 模型的超参数，并精确校准医疗设备。这些优势导致了更准确和可靠的疾病诊断和预测模型。

好的。但如果你是 R 用户呢？Optuna 并不是 R 包中的直接可用工具。别担心；我们仍然可以在 R 中使用 Optuna。

在这篇博客文章中，我们将使用 R 的包 reticulate 帮助我们在 R 中使用 Python 的包 Optuna。在这里，我们将从构建基线模型开始，看看它的表现如何。然后，我们将转向更优化的模型，例如在 R 中实现网格搜索以及 Python 的 Optuna，以查看调整超参数如何提高我们模型的准确性。

> 本文需要熟悉 R 语法和机器学习中超参数的基本理解。

## 为什么选择 Reticulate？

Reticulate 是 R 中流行的包，帮助我们结合 R 和 Python 的优势。我们可以通过使用 reticulate 在 R 中直接执行 Python 代码。当我们想要使用 Optuna 这样的 Python 库而不必从 R 转换到 Python 时，这非常有用。您可以在 [这里](https://rstudio.github.io/reticulate/) 获取有关 reticulate 包的更多信息。

## 设置您的超参数调整环境

首先，我们将使用以下命令在 R 中安装 reticulate 包：

```py
install.packages("reticulate")
```

在安装 reticulate 包后，我们将使用 `library()` 函数来加载它：

```py
library(reticulate)
```

R 中的 reticulate 包 **（许可证：Apache License 2.0）** 使用一个名为 `r-reticulate` 的隔离 Python 虚拟环境。然而，我们可以使用 `use_python()` 函数指定一个替代的 Python 环境，如下所示：

```py
use_python("/usr/local/bin/python")
```

我们还可以使用以下代码在 conda 环境中启用特定的 Python 版本：

```py
use_condaenv()("myenv")
```

要在虚拟环境中启用它，我们可以使用 `use_virtualenv()` 函数而不是 `use_condaenv()` 函数。接下来，为了在我们的 R 环境中获得 Optuna 包 **（许可证：MIT + 文件 [LICENSE](https://github.com/optuna/optuna/blob/master/LICENSE)）**，我们将使用以下命令：

```py
reticulate::py_install("optuna")
optuna <- import('optuna')
```

在这里，第一条命令 `reticulate::py_install()` 允许我们将 Optuna 安装到我们的 R 环境中，而第二条命令 `import('optuna')` 则允许我们像在 Python 中一样开始使用 Optuna。

## 案例研究介绍：在 R 中利用 Optuna 处理医疗数据集

在医疗保健领域，准确诊断和预测疾病至关重要。机器学习模型有助于此，并且随着良好的超参数调整，它们的性能会得到提高。Optuna 是一种贝叶斯优化工具，非常适合这项任务，尤其是在 R 中使用时。

使用 Optuna 进行贝叶斯优化对于检测像糖尿病这样的疾病非常有用。它通过微调超参数（如学习率和树的数量）来使模型更准确和可靠。它还通过有效调整参数为不同的群体（如年龄、性别和生活方式）定制模型。对于不平衡的数据集，例如糖尿病病例较少的数据集，Optuna 找到最佳技术（如类别权重和采样）来提高检测率。它还有助于识别最重要的特征（如胰岛素水平），使模型更好且更容易理解。

## 导入所需的 R 包

除了 Optuna 和 reticulate，我们还需要额外的库来高效地处理数据、构建模型和评估性能。这些包是`tidyverse` **(许可证：MIT + 文件 [[[LICENSE](https://cran.r-project.org/web/packages/yardstick/LICENSE)](https://cran.r-project.org/web/packages/tidymodels/LICENSE)](https://cran.r-project.org/web/packages/tidyverse/LICENSE))** 和 **** `tidymodels**`(许可证：MIT + 文件 LICENSE**)。我们还需要`yardstick`包 **(许可证：MIT + 文件 LICENSE**) 来衡量模型性能和打印指标。

让我们使用下面的`library()`函数导入它们：

```py
library(lightgbm)
library(tidymodels)
library(tidyverse)
library(mlbench)
library(yardstick)
```

## 数据来源

在这里，我们将使用来自`mlbench`包的内置`PimaIndiansDiabetes`数据集（**许可证：[GPL-2](https://cran.r-project.org/web/licenses/GPL-2)**），我们将预测患者是否患有糖尿病。该数据集中存在不同的分类特征，例如年龄、血糖水平、血压、皮肤厚度、胰岛素水平等。

```py
data(PimaIndiansDiabetes)
diab <- PimaIndiansDiabetes
```

在这里，我们使用`data()`函数将数据集加载到我们的 R 环境中。同时，我们将数据集存储在另一个名为`diab`的对象中，作为数据集的简称，这将减少输入错误并提高代码的可读性，使我们的工作流程更高效。为了开始，让我们对这个数据集进行概述，并使用以下命令查看数据集中是否有任何缺失值：

```py
glimpse(diab)
```

![](img/8984d9ef208d610da286e5d2357b7ef9.png)

```py
colSums(is.na(diab))
```

![](img/0cec7b84682a349d53159f698dcc2aa5.png)

## 数据预处理和拆分数据

在这个数据集中没有缺失值，数据集的概览告诉我们，数据集中有一些条目被错误地设置为零，这对于血糖、胰岛素、压力等参数来说是不正确的。首先，让我们找出数据集中有多少列有这种零值的条目。

```py
zero_cnt <- new_df %>%
  summarise(across(everything(), ~ sum(. == 0, na.rm = TRUE)))
print(zero_cnt)
```

![](img/8025061765d50f132e5dd90892006ae0.png)

在这里，我们使用了`summarise()`函数和`across()`函数，输出指示数据集中的孕妇、血糖、压力、三头肌、胰岛素和体重列存在零值。我们将使用`dplyr`包中的`mutate()`函数将这些值替换为 NA。

```py
new_df <- diab %>%
  mutate(across(c(pregnant, glucose, pressure, insulin, mass, triceps),
             ~if_else(. == 0, as.numeric(NA), .)))
```

我们已经清理了这些错误数据，因为它们可能会对我们的模型性能产生负面影响。通过将零值替换为 NA，我们将这些条目标记为缺失值，稍后我们将处理这些值。

让我们再次检查一下是否还有任何零值残留。

```py
zero_cnt <- new_df %>%
  summarise(across(everything(), ~ sum(. == 0, na.rm = TRUE)))
print(zero_cnt)
```

![](img/524ecb4da12d6a6fc30a86afca7cda08.png)

数据集中没有零值。接下来，我们将使用`initial_split()`函数将新数据拆分为训练集和测试集。

```py
set.seed(123)
df <- initial_split(new_df, prop = 4/5)
df_train <- training(df)
df_test <- testing(df)
```

这里，我们将数据按照 80:20 的比例拆分，其中 80%的数据用于训练，20%用于测试。在继续之前，让我们检查训练集和测试集的大小，以查看拆分是否正确执行。

```py
cat("Total data count:", nrow(new_df), "n")
cat("Train data count:", nrow(df_train), "n")
cat("Test data count:", nrow(df_test), "n")
```

![](img/e280a3f85b99728362648e3d2d101a42.png)

## 预处理配方创建

在我们开始训练模型之前，让我们为糖尿病数据集的预处理定义一个配方。使用`tidymodels`框架中的`recipe()`函数，我们可以在一个地方指定所有预处理步骤，这使得工作流程变得干净且易于管理。

```py
df_recipe <- recipe(diabetes ~ pregnant + glucose + pressure + triceps + insulin + mass + pedigree + age, 
                          data = new_df) %>%
  step_normalize(all_numeric_predictors()) %>%
  step_impute_knn(all_predictors())
```

我们使用了`step_impute_knn()`函数来处理缺失值，以及`step_normalize()`函数，以确保数据集中的所有数值特征都被缩放到一个共同的范围内。

> **注意：**在填充值之前，我们已经将数据分为训练集和测试集。这样做的原因是我们想确保模型在训练过程中不会从测试数据集中获得任何信息。如果我们之前就填充了整个数据集，我们可能会得到误导性的性能指标。在这里，我们只将 KNN 填充器拟合到训练数据集上，以帮助模型学习糖尿病数据集特征之间的关系，而不包括测试数据集。

## 模型构建

接下来，我们将使用 LightGBM 构建一个基线模型**（许可证：MIT + 文件[LICENSE](https://github.com/microsoft/LightGBM/blob/master/LICENSE)）**，而不进行任何超参数调整。这将帮助我们比较基线模型与之后将要构建的调整模型的表现。

```py
base_model <- boost_tree() %>%
  set_engine("lightgbm") %>%
  set_mode("classification")
```

在上述代码中，我们使用`set_engine()`函数将计算引擎设置为`lightgbm`，由于我们的问题任务是分类问题，我们在`set_mode()`函数中指定了它。接下来，我们将使用`workflow()`函数将我们的配方和定义好的模型组合成一个工作流程。

```py
base_wflow <- workflow() %>%
  add_recipe(df_recipe) %>%
  add_model(base_model)
```

在定义了基线工作流程之后，下一个任务是使用训练数据来拟合模型。这包括在给定数据上训练模型，以创建一个我们可以在之后评估的预测模型。

```py
base_fit <- base_wflow %>%
  fit(data = df_train)
```

## 预测制作和性能指标

训练模型后，我们将使用它对测试数据集进行预测。这些预测将告诉我们我们的模型在未见过的数据上的表现如何。

```py
base_pred <- base_fit %>%
  predict(new_data = df_test) %>%
  bind_cols(df_test)
```

在这里，我们使用了`predict()`函数来生成模型的预测。我们还使用了`bind_cols()`函数，它将原始测试数据集的预测结果结合起来进行进一步评估。这是一个重要的步骤，因为它将预测值与测试数据集中目标列的实际糖尿病值进行比较。

此外，我们将打印准确率，即基线模型的正确预测百分比，以及混淆矩阵。

```py
# Baseline model accuracy
cat("n=== Baseline Model ===n")
base_mt <- base_pred %>%
  metrics(truth = diabetes, estimate = .pred_class)
base_acc <- base_mt %>%
  filter(.metric == "accuracy") %>%
  pull(.estimate) * 100
cat(sprintf("The accuracy of baseline model is: %.2f%%n", base_acc))

# Baseline model confusion matrix
base_pred %>%
  conf_mat(truth = diabetes, estimate = .pred_class) %>%
  pluck(1) %>% as_tibble() %>%
  ggplot(aes(Truth, Prediction, alpha = n)) +
  geom_tile(fill = "#3a86ff", show.legend = FALSE) +
  geom_text(alpha = 0.8, size = 5,aes(label = n), colour = "black")+
 labs(title = "Baseline Model Confusion Matrix")+theme_bw()+
 theme(plot.title = element_text(size = 18, hjust = 0.5))
```

![作者提供的图片](img/700854b9cbbd0545721c07c10ad254fd.png)

作者提供的图片

这里，我们的准确率为 73.38%，这意味着我们的基线模型正确预测了 73.38%的测试预测。此外，我们还打印了混淆矩阵，显示模型正确预测了 87 例非糖尿病病例和 26 例糖尿病病例。然而，它在预测糖尿病时犯了 15 个错误，即假阳性，并且没有识别出 26 例糖尿病病例（假阴性）。为了提高我们模型在 R 中的性能，我们将通过超参数调整继续前进，首先进行网格搜索。

## 使用网格搜索进行超参数调整

R 中执行超参数调整的流行方法之一是网格搜索。这种方法包括创建一个包含超参数值的网格，其中每个组合都会根据选择的指标（如准确率）进行评估，以选择最佳选项。

让我们从定义一个网格搜索模型开始。在这里，我们将指定不同的超参数，例如树的数量、学习率和树深度，在`boost_tree()`函数中设置计算引擎为`lightgbm`，模式为`classification`。

```py
grid_model <- boost_tree(
  trees = tune(),
  learn_rate = tune(),
  tree_depth = tune()
) %>%
  set_engine("lightgbm") %>%
  set_mode("classification")
```

接下来，我们将定义工作流程并使用`grid_regular()`函数定义一个超参数网格。

```py
# Workflow
grid_wf <- workflow() %>%
  add_recipe(df_recipe) %>%
  add_model(grid_model)
# Defining grid 
grid <- grid_regular(
  parameters(grid_model),
  levels = 3
)
```

使用此功能，将根据我们模型的参数和指定的层数创建一个规则网格。我们还将实施 5 折交叉验证，以确保我们的模型在未见过的数据上表现良好。它将数据分成多个部分或折，并在不同的数据子集上训练。

```py
df_cv <- vfold_cv(df_train, v = 5)
```

现在，我们将执行网格搜索。这是模型在不同的参数组合上训练并在交叉验证的每个折上评估的地方。

```py
# Performing grid search
set.seed(42)
grid_res <- grid_wf %>%
  tune_grid(resamples = df_cv, grid = grid, metrics = metric_set(accuracy))

best_grid <- grid_res %>%
  select_best(metric = "accuracy")
```

在执行网格搜索后，我们使用了`select_best()`函数，它有助于识别导致最高准确率的最优超参数组合。接下来，我们将使用最佳超参数更新我们的工作流程，以进一步进行最终模型拟合。

```py
# Finalizing the workflow with the best parameters
final_grid_wf <- grid_wf %>%
  finalize_workflow(best_grid)
```

接下来，通过使用`fit()`函数，我们将最终网格模型拟合到训练数据上。此外，我们将使用`predict()`函数来生成数据上的预测。

```py
# Fitting model
final_grid_fit <- final_grid_wf %>%
  fit(data = df_train)
# Evaluating model
grid_pred <- final_grid_fit %>%
  predict(new_data = df_test) %>%
  bind_cols(df_test)
```

要查看我们的网格模型的性能，让我们打印准确率并使用以下代码创建混淆矩阵：

```py
# Grid search model accuracy
cat("n=== Grid Search Model ===n")
grid_mt <- grid_pred %>%
  metrics(truth = diabetes, estimate = .pred_class)
grid_acc <- grid_mt %>%
  filter(.metric == "accuracy") %>%
  pull(.estimate) * 100
cat(sprintf("The accuracy of grid search model is: %.2f%%n",grid_acc))
# Confusion matrix
grid_pred %>%
  conf_mat(truth = diabetes, estimate = .pred_class) %>%
  pluck(1) %>% as_tibble() %>%
  ggplot(aes(Truth, Prediction, alpha = n)) +
  geom_tile(fill = "#3a86ff", show.legend = FALSE) +
  geom_text(alpha = 0.8, size = 5,aes(label = n), colour = "black")+
 labs(title = "Grid Search Model Confusion Matrix")+theme_bw()+
 theme(plot.title = element_text(size = 18, hjust = 0.5))
```

![图片由作者提供](img/64cd4f8f664068045e9a35e02f61875e.png)

图片由作者提供

我们网格搜索模型的准确率为 75.97%，这表明与基线模型相比有显著改进。混淆矩阵还显示，正确预测的正例数量有所增加，而假阴性数量有所减少。

虽然我们的网格搜索模型性能优于基线模型，但它存在一些缺点，例如，它尝试每个可能的超参数组合，可能会非常慢。在这里，为了进一步提高我们模型的准确性，让我们使用名为***Optuna***的高级方法来进行更有效的超参数调整。

## 使用 Optuna 进行超参数调整

接下来，我们将定义一个目标函数，使用 Optuna 找到最佳的超参数组合。

```py
objective_lgbm <- function(trial) {
  trees <- trial$suggest_int("trees", 2000, 2500)
  learning_rate <- trial$suggest_loguniform("learning_rate", 0.001, 0.1)
  tree_depth <- trial$suggest_int("tree_depth", 3, 15) 
```

在上面的代码中，我们使用了 Optuna 的`suggest_int()`和`suggest_loguniform()`函数来定义我们模型超参数的搜索空间。接下来，我们将使用`boost_tree()`函数来定义我们的 lgbm 模型结构及其超参数。

```py
 lgbm_td <- boost_tree(trees = trees, 
                           learn_rate = learning_rate, 
                           tree_depth = tree_depth) %>%
    set_engine("lightgbm") %>%
    set_mode("classification")
```

与我们的基线模型和网格搜索模型类似，这里我们将计算引擎设置为 lightgbm，模式设置为分类。然后，我们将创建一个工作流程来组合预处理配方和调整后的模型。

```py
 lgbm_wf_td <- workflow() %>%
    add_recipe(df_recipe) %>%
    add_model(lgbm_td)
```

接下来，我们将使用以下代码评估我们模型的性能：

```py
 cv_res <- lgbm_wf_td %>%
    fit_resamples(resamples = df_cv, 
                  metrics = metric_set(accuracy),
                  control = control_resamples(save_pred = TRUE))
  mean_acc <- collect_metrics(cv_res) %>%
    filter(.metric == "accuracy") %>%
    summarize(mean_acc = mean(mean))

  return(-mean_acc$mean_acc)  
}
```

为了帮助使用 Optuna 进行优化，我们计算折叠的平均准确率，并返回其负值。这很重要，因为 Optuna 试图最小化目标函数；简单来说，它试图在优化过程中找到最小的值。然而，我们的目标是最大化我们模型的准确率，而不是最小化它。因此，为了适应 Optuna 的工作方式，我们需要返回负准确率。负准确率就是带有负号的准确率。例如，如果准确率是 0.75，我们返回-0.75。

因此，通过最小化负准确率，Optuna 实际上是在努力最大化实际的准确率。这有助于 Optuna 找到我们模型的最佳设置以实现最佳性能。负准确率只是引导 Optuna 最大化我们模型准确率的一种智能方式。

接下来，我们将运行 50 次试验的优化，以找到最佳的超参数，并将它们存储在名为`best_params`的对象中。

```py
# Running 50 trials
op_study <- optuna$create_study(direction = "minimize")
op_study$optimize(objective_lgbm, n_trials = 50)

# Getting the best hyperparameters 
best_params <- op_study$best_params
print(best_params)
```

![图片](img/8b113ba68f69b2c2c49afce81b20acb5.png)

使用上述超参数，我们再次创建 LightGBM 模型，并指定调整后的值。

```py
final <- boost_tree(
  trees = best_params$trees, 
  learn_rate = best_params$learning_rate, 
  tree_depth = best_params$tree_depth,
) %>%
  set_engine("lightgbm") %>%
  set_mode("classification")
```

现在，我们将使用`workflow()`函数构建工作流程，以集成预处理配方，即`df_recipe`，以及最终模型，即`final`。接下来，我们将在这个训练数据上拟合此模型，并在测试数据上做出预测。

```py
# Workflow 
td_wf <- workflow() %>%
  add_recipe(df_recipe) %>%
  add_model(final)

# Fitting model
td_fit <- td_wf %>%
  fit(data = df_train)

# Evaluating model
td_pred <- td_fit %>%
  predict(new_data = df_test) %>%
  bind_cols(df_test)
```

最后，让我们打印准确率和混淆矩阵，以查看调整后的模型与基线模型和网格搜索模型相比是否表现出改进的性能。

```py
# Tuned model accuracy
cat("n=== Optuna Tuned Model ===n")
td_mt <- td_pred %>%
  metrics(truth = diabetes, estimate = .pred_class)
tun_acc <- td_mt %>%
  filter(.metric == "accuracy") %>%
  pull(.estimate) * 100
cat(sprintf("The accuracy of Optuna tuned model is: %.2f%%n",tun_acc))

# Tuned model confusion matrix
td_pred %>%
  conf_mat(truth = diabetes, estimate = .pred_class) %>%
  pluck(1) %>% as_tibble() %>%
  ggplot(aes(Truth, Prediction, alpha = n)) +
  geom_tile(fill = "#3a86ff", show.legend = FALSE) +
  geom_text(alpha = 0.8, size = 5,aes(label = n), colour = "black")+
 labs(title = "Optuna Tuned Model Confusion Matrix")+theme_bw()+
 theme(plot.title = element_text(size = 18, hjust = 0.5))
```

![图片由作者提供](img/e633149fbfdf59401ca44dca89b28cad.png)

图片由作者提供

您可以在[这里](https://www.kaggle.com/devsubhash/hyperparameter-tuning-in-r-with-optuna)找到本教程的 Kaggle 笔记本。如果您更喜欢将其作为 Rscript 本地运行，您可以从我的 GitHub 仓库下载[代码](https://github.com/Devashree21/Hyperparameter-Tuning-in-R-with-Optuna)。

## 分析结果：Optuna 是否提高了 R 中的模型预测？

与网格搜索模型相比，调整后的模型在准确性方面有合理的提升，因为它从 75.97%提高到了 77.92%。混淆矩阵也告诉我们，正确识别正例和减少负例都有所改进。

总体而言，我们从一个实现了 73.38% 准确率的基线模型开始。通过使用 Grid Search，性能进一步提高了，准确率达到 75.97%，最后，使用 Optuna，我们进一步提高了模型准确率至 77.92%。

> **注意：** Optuna 的最终准确率在不同机器上可能有所不同。

对于简单的模型，Optuna 模型准确率观察到的变化通常较小，但对于像深度学习这样的复杂模型，它们可能更大。因此，即使选择了相同的超参数，并指定了随机种子，最终准确率也可能因某些因素而可能有所不同，例如：

+   在模型训练过程中，机器学习模型固有的随机性

+   Optuna 的自适应学习和随机性质

+   硬件差异（运行机器的 CPU/GPU 或内存配置）

+   并行化差异（CPU 核心数或不同的 GPU 设置）、操作（随机数生成、批量处理等）、时间以及执行顺序可能不同。

+   数据洗牌和交叉验证分割

重要的是要注意[这里](https://optuna.readthedocs.io/en/stable/reference/pruners.html)，有时通过添加剪枝选项可以进一步提高 Optuna 的性能。这些选项能够早期检测并停止没有希望的试验，从而节省计算资源并允许更快地收敛。您可以在此处参考官方文档。

## 在优化时何时更倾向于使用 Optuna 而不是 GridSearch

在以下情况下，使用 Optuna 而不是 Grid Search 进行超参数调优可能是更好的选择：

+   当处理大型和复杂的数据集时（医学成像、基因组数据、电子商务、欺诈检测等）

+   处理涉及 xgboost、神经网络、强化学习等几个超参数模型

+   当成本和资源效率至关重要时（高维遗传数据、大规模患者数据、自动驾驶、营销数据）

+   预期收敛速度更快，例如用于医疗诊断、图像识别和自然语言处理的深度学习。

+   在癌症检测、股价预测等情况下，需要更宽的搜索空间进行超参数调优以获得准确性

+   需要更少的试验进行快速调优（例如，时间敏感的诊断、实时患者监测、实时竞标、网络安全）

+   调整复杂模型（例如，CNN、随机森林、推荐引擎、信用风险评估等）

## 结论

总之，超参数调优是构建机器学习或深度学习模型的重要组成部分，我们不应跳过。

Python 包‘Optuna’提供动态搜索空间和剪枝策略，这使得它在涉及复杂模型和大数据集的项目中效率更高。它可以同时运行多个试验，并提供有用的可视化，快速找到最佳超参数并提高模型性能。

虽然我们在糖尿病预测案例研究中的模型性能结果看起来不错，但仍有很大的改进空间。例如，我们可以使用和探索不同的超参数选项或不同的算法，如随机森林、xgboost 等，或者尝试剪枝选项。根据我们的数据大小和复杂度，我们可以使用不同的方法，如网格搜索或更高级的方法如 Optuna，以获得更好的结果。

## **参考文献：**

## 皮马印第安人糖尿病数据集来源

+   原始所有者：美国糖尿病和消化系统疾病肾脏疾病国家研究所

+   数据库捐赠者：Vincent Sigillito ([[email protected]](/cdn-cgi/l/email-protection))

这些数据是从 UCI 机器学习数据库仓库中获取的

+   ftp://ftp.ics.uci.edu/pub/machine-learning-databases

+   [UCI 机器学习数据库仓库](http://www.ics.uci.edu/~mlearn/MLRepository.html)

并且由 Friedrich Leisch 转换为 R 格式。
