# 实践中的跟踪：代码、数据和机器学习模型

> 原文：[`towardsdatascience.com/tracking-in-practice-code-data-and-ml-model-6787a881609c`](https://towardsdatascience.com/tracking-in-practice-code-data-and-ml-model-6787a881609c)

![Farzad 在 Unsplash 上的照片](img/939a79ef37f05b1b19057c8b797a9480.png)

照片由 [Farzad](https://unsplash.com/@euwars?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

跟踪！我们之前都做过，无论你是研究人员还是工程师；无论你是否参与机器学习、数据科学、软件开发，甚至是分析员（请别介意，我最近迷上了惊悚小说！）！我想说的是，跟踪很重要，而且是不可避免的。在 MLOps 中，我们跟踪其所有组件：代码、数据和机器学习模型！在这篇文章中，我们通过一个实际例子来解释跟踪的重要性，我们在机器学习工作流程的不同步骤中应用了测试。这篇文章的整个代码库可以在 [相关仓库](https://github.com/Chim-SO/hand-written-digits-classification) 中访问。

不是 Medium 会员？没关系！通过这个 *[朋友链接](https://towardsdatascience.com/tracking-in-practice-code-data-and-ml-model-6787a881609c?sk=43a2584014b92776033673728e13b836)* 继续阅读。

***

**目录：**

· 1. 简介 · 2. 项目设置 · 3. 代码跟踪 · 4. 数据跟踪 · 5. 机器学习模型跟踪 · 6. 结论

***

## 1. 简介

![MLOps 原则](img/d701d73ce0e9e3fa071e5f61dcc05f35.png)

MLOps 原则

跟踪被定义为记录和追踪各种系统组件的变化和状态，以提高生产力、协作和系统维护的过程。在 MLOps 中，跟踪是其基本原则之一，涉及追踪机器学习工作流程不同步骤的历史演变，包括 ***数据***、***机器学习模型***（ML 模型）和 ***代码***。在之前介绍 MLOps 原则的教程中，我将跟踪与模型部署后的监控联系起来。实际上，这两个概念是相关的，但略有区别。可以说，监控侧重于部署后系统行为的实时观察和分析，而跟踪则贯穿整个项目生命周期。

**为什么需要跟踪？** 跟踪代码、数据和模型可以提高 **可重现性**，通过跟踪输入、输出、代码执行、工作流程和模型的执行。它还通过检测模型/系统行为和性能中的异常来提高 **测试**。此外，机器学习开发的迭代性质需要跟踪。

**何时进行跟踪？** 如我之前所述，跟踪应用于整个项目生命周期，并且对于代码、数据和机器学习同时进行，因为它们高度相关：数据处理和机器学习模型开发使用代码，因此跟踪数据和机器学习模型需要跟踪代码，而机器学习模型的表现依赖于数据和代码，因此跟踪机器学习模型需要跟踪代码和数据。

**跟踪用例？** 让我们考虑我们的手写数字分类项目中的一个特定场景。想象一下，开发的机器学习模型已经部署。该模型在开发和测试阶段使用公共数据集进行训练，并达到了一定的准确度。然而，一旦部署到生产环境中，模型的性能随着时间的推移而下降。模型性能的下降最初是通过跟踪模型的行为检测到的。此外，通过单独跟踪 MLOps 组件（代码、数据和机器学习模型），可以检测到这种行为的根本原因：

+   通过跟踪**代码**，我们可以检查是否存在错误，然后我们迅速识别与错误相关的提交。因此，我们可以暂时回滚部署，修复它并将其重新集成到生产项目中。

+   通过跟踪随时间变化的数据分布和特征，可以检测到数据相关的问题，如数据漂移。

+   除了能够检测系统性能的退化外，跟踪**机器学习模型**也使得回滚和更新不会造成中断。

尽管这是一篇专门介绍跟踪概念的文章，但它也是我的 MLOps 文章系列的一部分。此外，通过跟随我的前一篇和下一篇教程，你将能够从工作流到模型部署和跟踪创建自己的端到端 MLOps 项目。

如果你对 MLOps 感兴趣，请查看我的文章：

+   *[教程 1：MLOps 的关键起点：探索其基本组件](https://towardsdatascience.com/a-key-start-to-mlops-exploring-its-essential-components-27646238372d)*

+   *[教程 2：MLOps 工作流入门指南](https://towardsdatascience.com/a-beginner-friendly-introduction-to-mlops-95282f25325c)*

+   *[教程 3：MLOps 原理简介](https://medium.com/towards-data-science/introduction-to-mlops-principles-c5d73a00aa76)*

+   *[教程 4：考虑 MLOps 的机器学习项目结构](https://medium.com/towards-data-science/structuring-your-machine-learning-project-with-mlops-in-mind-41a8d65987c9)*

+   *[教程 5：实践中的版本控制：数据、机器学习模型和代码](https://medium.com/towards-data-science/version-controlling-in-practice-data-ml-model-and-code-e13c518067dc)*

+   *[教程 6：实践中的测试：代码、数据和机器学习模型](https://towardsdatascience.com/testing-in-practice-code-data-and-ml-model-cfb1ada81f6c)*

+   [教程 7：实践中的跟踪：代码、数据和机器学习模型](https://towardsdatascience.com/tracking-in-practice-code-data-and-ml-model-6787a881609c)

## 2. 项目设置

在这篇文章中，我们将以使用卷积神经网络（CNN）的手写数字分类项目为例。具体来说，给定一个 0 到 9 的手写数字输入图像，模型需要识别数字并输出其相应的标签。AI 画布的结构和填充如下：

![AI canvas for handwritten digits classification.](img/190a492586e0f9f9baff813fa09fe073.png)

AI canvas for handwritten digits classification.

这个项目是为了创建一系列 MLOps 文章教程而创建的。其结构遵循 MLOps 的模板，您可以在[cookiecutter 项目](https://github.com/Chim-SO/cookiecutter-mlops)或[GitHub 模板](https://github.com/Chim-SO/mlops-template)中找到。您也可以在我的[上一篇文章](https://towardsdatascience.com/structuring-your-machine-learning-project-with-mlops-in-mind-41a8d65987c9#5c87)中找到更多关于此项目结构的信息。显然，我们正在使用 Git 进行代码版本控制，使用 DVC 进行数据版本控制。整个项目的代码库可以在[仓库](https://github.com/Chim-SO/hand-written-digits-classification)中访问。

在本文的剩余部分，我们将通过添加代码、数据和机器学习模型的跟踪来改进这个项目，同时给出一个如何实现它的例子。

## 3. 代码跟踪

代码跟踪对于维护机器学习项目至关重要。它包括记录代码版本、依赖关系的变化以及所有与代码相关的更新。为了有效地跟踪我们的代码，需要遵循一系列实践：

+   使用版本控制系统，如 Git，并利用其所有功能，如标签、描述性提交消息和其他操作来显示历史记录并在不同的提交之间切换。如果您想了解更多关于版本控制的信息，我邀请您查看我的文章：*[实践中的版本控制：数据、机器学习模型和代码](https://towardsdatascience.com/version-controlling-in-practice-data-ml-model-and-code-e13c518067dc)*。

+   采用适合项目需求的 Git 工作流程，以跟踪代码更改和功能开发。它还确保在合并到主分支之前，更改是隔离的，这使得跟踪更容易。如果您想了解更多关于 git 工作流程的信息，我邀请您查看我的文章：*[精通 Git：高效版本控制的 3 个基本工作流程](https://towardsdatascience.com/mastering-git-the-3-essential-workflows-for-efficient-version-controlling-9bffe1883bd1)* 或/和 *[机器学习项目的 Git 工作流程：我在项目中使用的 Git 工作流程](https://medium.com/towards-data-science/git-workflow-for-machine-learning-projects-the-git-workflow-i-use-in-my-projects-c9f108a00e11)*。

+   使用如 pip 等工具管理依赖及其版本。我通常在推送、共享或发布项目之前创建 `requirements.txt` 文件，并将其添加到版本控制系统以跟踪依赖项。

+   将仓库与协调端到端机器学习生命周期的 MLOps 平台集成，以促进跟踪。

+   其他实践在部署后执行，将在下一教程中详细说明，例如 CD/CI。

现在，让我们详细说明一些在代码跟踪中通常使用的 Git 命令：

+   要检查仓库的状态，我们使用 `git status`，它显示当前分支是否与远程分支同步，列出文件中的更改以及查看未跟踪的文件。

```py
$ git status
On branch feature/grad_cam
Your branch is up to date with 'origin/feature/grad_cam'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   src/models/cnn/train.py
        modified:   tests/grad_cam.py

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        mlartifacts/
        mlruns/
        tests/mlruns/

no changes added to commit (use "git add" and/or "git commit -a")
```

+   要列出分支，我们使用以下命令之一：

```py
$ git branch # to list all local branches
  feature/data-test
* feature/grad_cam
  feature/integration_test
  feature/model-test
  feature/preprocessing_test
  master

$ git branch -r # to list all remote branches
  origin/HEAD -> origin/master
  origin/feature/data
  origin/feature/data-dvc
  origin/feature/data-test
  origin/feature/grad_cam
  origin/feature/integration_test
  # ...

$ git branch -a # to list all branches (remote and local branches)
  feature/data-test
* feature/grad_cam
  feature/integration_test
  feature/model-test
  feature/preprocessing_test
  master
  remotes/origin/HEAD -> origin/master
  remotes/origin/feature/data
  remotes/origin/feature/data-dvc
  remotes/origin/feature/data-test
  # ...

$ git branch -vv # to list all branches with detailed information
  feature/data-test  a976d83 [origin/feature/data-test] test : add features domain validation.
* feature/grad_cam   f959be7 [origin/feature/grad_cam] Merge branch 'feature/integration_test'
  # ...
```

+   要查看提交历史，我们使用

```py
$ git log # that displays the detailed commit history
# ...

# Or we can use:
$ git log --pretty=format:"%h %s" # to display only the commit ID and the commit message
f959be7 Merge branch 'feature/integration_test'
eca40ba fix: predict using the latest run.
aa53e29 feat: system integration testing.
```

+   我通常通过我的编辑器使用其他一些命令，以简化并提高可读性：

```py
$ git diff # to view the changes between the working directory and the staging area.

$ git diff --staged # to view the changes between the staging area and the last commit.

$ git reset <file> # to unstage changes

$ git checkout -- <file_name> # to discard local changes

$ git revert <commit_hash> # to revert a commit

$ git reset --soft <commit_hash> # to move HEAD to the specific commit, but keeps changes in the staging area
```

## 4. 数据跟踪

数据跟踪是维护机器学习项目的重要实践之一。它包括记录数据在不同形式下的版本、元数据、应用的处理及其随时间的变化质量。为了有效地跟踪我们的数据，需要遵循一系列操作：

+   确保更改可以跟踪和重现的数据版本控制。

+   数据血缘跟踪数据在数据加工和机器学习管道中的来源和转换。

+   元数据记录，如记录数据源，确保预处理步骤和任何应用的转换。

在一个[之前的教程](https://towardsdatascience.com/version-controlling-in-practice-data-ml-model-and-code-e13c518067dc)中，我们使用了 DVC 来跟踪数据。让我们详细说明一些在数据跟踪中通常使用的其命令：

+   要显示数据文件的状态，即它们是否是最新的或需要同步，请使用：

```py
$ dvc status
```

+   要根据当前的 Git 提交检查数据文件的正确版本，请使用：

```py
$dvc checkout
```

+   当数据存储在远程存储时，请使用：

```py
$dvc pull # to retrieve the latest version of data files to the local workspace

$dvc push # to upload the latest version of data files from the local workspace to remote storage

$dvc fetch  # to fetch data files from remote storage without checking them out to the workspace.
```

## 5. 机器学习模型跟踪

如果我必须按重要性排序这个列表，我会把机器学习模型跟踪放在第一位。跟踪模型的表现可以早期发现系统异常行为，并促进决策和快速纠正情况。

跟踪 ML 模型包括跟踪其名称、架构、参数、权重和实验。它还包括跟踪用于训练的代码和数据版本。嗯，有这么多东西需要跟踪，我同意！在进入 MLOps 的世界之前，我总是努力有效地保存所有实验。那时，为了保存设置，我使用了基本的传统方法，例如基本的基于文件存储（pickle 和 csv 文件）。这种方法缺乏可扩展性，因为它需要手动管理，并限制了可重复性和协作。幸运的是，这种挣扎使我研究更高级的方法，并学习了与 MLOps 相关的新的技术和工具。今天存在几个平台和工具来满足 MLOps 不同阶段的不同需求，但这不是本文的主题。

在本文中，我们将使用 MLFlow，我们已经在之前的教程中介绍过（*[实践中的版本控制：数据、ML 模型和代码](https://towardsdatascience.com/version-controlling-in-practice-data-ml-model-and-code-e13c518067dc)*）并使用它来对 ML 模型进行版本控制。

我们首先启动本地 MLflow 跟踪服务器：

```py
mlflow server --host 127.0.0.1 --port 8080
```

并设置一个 MLflow 实验来组织和管理工作流：

```py
# Set tracking server uri for logging
mlflow.set_tracking_uri(tracking_uri)
# Create an MLflow Experiment
mlflow.set_experiment(experiment_name)
```

+   为了跟踪实验和元数据，MLflow 提供了一个强大的功能，称为`mlflow.autolog()`，用于自动记录指标和参数。`mlflow.autolog()`应该在训练代码之前调用：

```py
with mlflow.start_run():
    mlflow.autolog()

    # Train:
    model.compile(loss=loss, optimizer='adam', metrics=[metric])
    history = model.fit(x_train, y_train, epochs=epochs, batch_size=batch_size, verbose=1,
                        validation_data=(x_val, y_val))
```

MLflow 自动记录保存了大约 29 个参数，包括：批大小、epoch 数量和优化器名称；以及训练指标，包括损失值。MLflow 的另一个优点是它提供了一个图形界面，我们可以查看日志，甚至显示图表：

![在 MLflow UI 中显示训练准确率](img/4e872cdf653e156ab21d354a9523aa01.png)

在 MLflow UI 中显示训练准确率

![在 MLflow UI 中显示损失函数](img/e6ed3fd8bce5f7967430ce07b7bc42f5.png)

在 MLflow UI 中显示损失函数

+   通常，我们还需要记录其他指标和参数。这可以通过使用：`mlflow.log_metrics()` 和 `mlfow.log_params()` 来实现。在这里，我使用它们来记录损失函数名称、精度和 f1：

```py
with mlflow.start_run():
    mlflow.autolog()

    # Train:
    model.compile(loss=loss, optimizer='adam', metrics=[metric])
    history = model.fit(x_train, y_train, epochs=epochs, batch_size=batch_size, verbose=1,
                        validation_data=(x_val, y_val))

    # Evaluation
    # ...

    # Log other params:
    mlflow.log_params({
        'loss': loss,
        'metric': metric,
    })

    # Log other metrics
    mlflow.log_metrics({
        'acc': acc,
        'precision': precision,
        'recall': recall,
        'f1': f1,
        'training_loss': history.history['loss'][-1],
        'training_acc': history.history['accuracy'][-1],
        'val_loss': history.history['val_loss'][-1],
        'val_acc': history.history['val_accuracy'][-1],
        'test_loss': test_loss,
        'test_metric': test_metric
    })
```

如我们所见，额外的指标和参数已正确记录，并可美观地显示。不同的运行也可以相互比较，并选择最佳模型：

![](img/50830f29f038d00de9594ad549e86f7b.png)

此外，MLflow 还会自动存储其他元数据，例如：git 提交，用户，训练文件源，模型摘要和需求文件：

![](img/df4c301407143146dbebac1a9e61cea0.png)

+   我们还可以通过点击“注册模型”按钮轻松快速地使用 MLFlow UI 注册和版本化我们的模型，现在模型已准备好部署：

![](img/1368b2977caf77a84d73e9ce99a336e3.png)

我不能不再次提及使用像 MLflow 这样的工具的重要性而结束这一节。这些工具对于管理机器学习生命周期的复杂性至关重要。它们提高了开发、实验和部署的结构和效率。使用 MLflow，机器学习模型跟踪变得更加有效和有益。此外，MLflow 用户界面提供了一个交互式和可视化的方式来管理、跟踪和比较机器学习模型。

## 6. 结论

这篇文章到此结束！在这篇文章中，我们介绍了一个最重要的 MLOps 原则：跟踪。跟踪确保了机器学习工作流程的质量、可靠性和可重复性。它还在选择要部署的模型中扮演着重要的角色，我们将在未来的文章中进一步探讨。

通过我的文章，我的目标是提供清晰、组织良好且易于遵循的教程，为读者提供我对涵盖的多样主题的坚实基础介绍，并促进良好的编码和推理技能。我正在进行一场永无止境的自我提升之旅，通过这些文章与你们分享我的发现。我自己也经常在需要时参考自己的文章作为宝贵的资源。

感谢您阅读这篇文章。您可以在我的[GitHub 个人资料](https://github.com/Chim-SO?tab=repositories)中找到我提供的不同教程的所有示例。如果您喜欢我的教程，请通过关注我并订阅我的邮件列表来支持我。这样，您将收到关于我新文章的通知。如果您有任何问题或建议，请随时留言。

## 图片来源

本文中所有来源未在标题中提及的图片和图表均由作者提供。
