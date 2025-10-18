# 使用 MLflow 跟踪计算机视觉实验

> 原文：[`towardsdatascience.com/track-computer-vision-experiments-with-mlflow-3852f557b27a`](https://towardsdatascience.com/track-computer-vision-experiments-with-mlflow-3852f557b27a)

训练和微调各种模型是每位计算机视觉研究者的基本任务。即使是简单的任务，我们也会进行超参数搜索，以找到在自定义数据集上训练模型的最佳方式。数据增强技术（包括许多不同的选项），优化器的选择，学习率，以及模型本身。这是否是我案例的最佳架构？我应该添加更多层，改变架构，还有更多问题等待被提出和搜索？

在寻找所有这些问题的答案时，我通常会在本地不同文件夹中保存模型训练过程日志文件和输出检查点，每次运行训练时都更改输出目录名称，并手动逐个比较最终指标。以这种方式手动处理实验跟踪过程有许多缺点：这是老式的方法，耗时耗力，且容易出错。

在这篇博客文章中，我将向您展示如何使用 MLflow，这是跟踪实验的最佳工具之一，它允许您记录所需的所有信息，可视化并比较您已完成的不同训练实验，并在用户（和眼睛）友好的环境中决定哪个训练是最优选择！

### 设置 MLflow

与许多其他东西一样，我使用 conda 创建了一个隔离的环境，在本地使用以下命令设置 MLflow：

```py
conda create --name mlflow python=3.8 #create the environment
conda activate mlflow #activate the conda environment
pip install mlflow  #install mlflow
```

### 运行 MLflow

在刚刚设置的 conda 环境中，我们运行以下命令以在本地主机上启动 MLflow 服务器，端口号为 9090。如果此端口已被占用，只需将其修改为任何其他端口号。

此外，在您的本地创建一个名为 MLflow 的文件夹，并且每次您启动服务器时，都应从该文件夹启动。如果您不确定一个固定的文件夹，并从随机位置运行 MLflow 服务器，则服务器每次都会创建一个空的"mlruns"文件夹，而不是带您回到之前完成的实验。因此，请记住从您的固定位置运行以下命令，对我而言是 _/home/yca/_MLflow

```py
cd MLFLOW
mlflow server --host 127.0.0.1 --port 9090
```

访问[`127.0.0.1:9090`](http://127.0.0.1:9090)并与 MLflow 界面会面：

![图片由作者提供](img/25679dbeeaba194138afc29a04e87d24.png)

图片由作者提供

### 训练并记录

现在 MLflow 服务器正在运行，我们需要以这种方式安排我们的训练代码，以便每次运行训练时，它都会自动将所有信息记录到我们的 MLflow 用户界面中。

[点击](https://github.com/YCAyca/MLFLOW-Tutorial)访问我为这个博客准备的关于分类项目的完整代码。该存储库包含主程序 *train.py*、数据集管理脚本 *utils/data.py*、辅助脚本 *utils/augmentation.py*（根据 *config.yaml* 自动化数据增强并便于在 MLflow 界面中记录），以及 *utils/trainer.py*，这是一个用于训练的对象类，具有可读性和可移植的结构。

让我们开始讨论我在 *train.py* 和 *trainer.py* 脚本中使用的某些 MLflow 特定函数，以便我的训练过程可以通过 MLflow 进行跟踪。

+   正确设置 MLflow 服务器 IP

```py
mlflow.set_tracking_uri(uri="http://127.0.0.1:9090")
```

+   设置实验名称，只要它是同一个项目，名称就应该相同。因此，不同的实验将累积在同一个项目下，我们将能够跟踪和比较它们。

```py
mlflow.set_experiment(config["logging"]["experiment_name"])
```

+   如果之前的实验已经完成并处于活动状态，请关闭它，以便可以在相同的实验名称下启动新的实验

```py
if mlflow.active_run():
  mlflow.end_run()
```

+   告诉 MLflow 自动跟踪系统指标，这包括 GPU、CPU、内存使用等。默认值是 "false"，所以如果你不希望包含这些指标，只需不要在代码中包含以下行即可。

```py
os.environ["MLFLOW_ENABLE_SYSTEM_METRICS_LOGGING"] = "true"
```

+   启动 MLflow 引擎——从现在起，我们将记录任何指标或参数。我还喜欢通过打印来检查运行 ID、实验 ID 和实验名称。

```py
with mlflow.start_run() as run:  
    run_id = run.info.run_id
    experiment_id = run.info.experiment_id
    experiment_name = mlflow.get_experiment(experiment_id).name

    print(f"Experiment Name: {experiment_name}")
    print(f"Experiment ID: {experiment_id}")
    print(f"Run ID: {run_id}")
```

+   设置数据集名称和版本；在我的情况下，它自动从配置文件中设置：

```py
mlflow.set_tag("Dataset Name", dataset_name)
mlflow.set_tag("Dataset Version", dataset_version)
```

+   将配置文件 *(config.yaml)* 中的所有内容记录为工件。

```py
 mlflow.log_dict(config, "config.yaml")
```

当训练完成时，我们会看到如下所示的结果。它也可以再次下载为 .yaml 文件。所以想象一下，如果你每次通过更改配置文件来修改超参数，进行数十次训练，你不需要手动找到正确的参数并修改本地环境中的 *config.yaml* 文件。只需下载所选模型的配置文件即可！

![](img/50965bbcbd0de7b30fd8567f527a8182.png)

+   此外，我还想将此配置文件中的所有参数记录为单独的参数，而不仅仅是整个 .yaml 文件的一个工件。因此，当比较时间到来时，我可以直接使用这些参数。

```py
log_dict_as_params(config) #It's a user defined function built in helpers.py
```

+   我们准备好初始化我们的训练器类对象，并在两行代码中开始训练：

```py
trainer = Trainer(config, class_names, dataloaders, dataset_sizes)
model_finetuned = trainer.train_model()
```

如您所见，在 *trainer.py* 文件中，我们也有一些针对 MLflow 特定的函数。在 *train*model()* 函数中，我们可以看到一个常见的训练过程，为每个来自训练数据集的批次提供网络前向计算，计算损失和准确率，并更新模型参数。如果是验证模式，则从验证数据集中提供批次并计算损失和准确率。这里我们有四个重要的指标：训练准确率、验证准确率、训练损失和验证损失，我们按照以下方式记录它们：

```py
if phase == "train":
    self.scheduler.step()
    self.train_loss.append(epoch_loss)
    self.train_accuracy.append(epoch_acc.cpu())
    mlflow.log_metric("train_loss", epoch_loss, step=epoch)
    mlflow.log_metric("train_accuracy", epoch_acc, step=epoch)
else:
    self.val_loss.append(epoch_loss)
    self.val_accuracy.append(epoch_acc.cpu())
    mlflow.log_metric("val_loss", epoch_loss, step=epoch)
    mlflow.log_metric("val_accuracy", epoch_acc, step=epoch)
```

记录指标会在 MLflow 界面中**始终**生成图表：

![图片由作者提供](img/d24e554c107dffa6ba700ebeb7f08cdb.png)

图片由作者提供

+   仍然，你可以创建自己的图表，并使用 mlflow.log_figure 函数在 MLflow 实验下保存它们。

```py
# Plot and save
  plt.figure(figsize=(5, 5), num=1)
  plt.clf()
  plt.plot(self.epochs, self.train_loss, label='Train')
  plt.plot(self.epochs, self.val_loss, label='Test')
  plt.legend()
  plt.grid()
  plt.title('Cross entropy loss')
  plt.xlabel('Epoch')
  plt.ylabel('Loss')
  mlflow.log_figure(plt.gcf(), "loss.png")

  plt.figure(figsize=(5, 5), num=2)
  plt.clf()
  plt.plot(self.epochs, self.train_accuracy, label='Train')
  plt.plot(self.epochs, self.val_accuracy, label='Test')
  plt.legend()
  plt.grid()
  plt.title('Accuracy')
  plt.xlabel('Epoch')
  plt.ylabel('Accuracy')
  mlflow.log_figure(plt.gcf(), "accuracy.png")
```

这在训练结束时给我以下图表：

![图片由作者提供](img/ad0fc5b5ac50bfdd5b87ea70125a2ac7.png)

图片由作者提供

+   我喜欢记录一个提前停止的参数，以检查我的训练是否通过提前停止完成，或者它继续到最后一轮（如果是这样，我可能需要用更多的轮数重新训练）。我在*trainer.py*脚本中的 _train*model()*函数中用以下代码片段来完成它。

```py
# Early stopping check
if early_stopping_counter >= early_stopping_patience:
    print(f'Early stopping at epoch {epoch} due to no improvement in validation loss for {early_stopping_patience} consecutive epochs.')
    self.early_stopped = True  # Hypothetical attribute; framework-dependent
    break

....
....

if self.early_stopped:
    mlflow.log_param("early_stopping", True)
    mlflow.log_param("stopped_epoch", epoch)
else:
    mlflow.log_param("early_stopping", False)
```

+   我喜欢在训练后立即应用测试数据集，并记录测试准确率和混淆矩阵。

```py
trainer.test_model()

#inside of test_model() function
...
...

mlflow.log_metric("test_accuracy", test_accuracy)
" Create confisuion matrix and save it as artifacts "
# Handle confusion matrix with all classes
cf_matrix = confusion_matrix(y_true, y_pred, labels=list(range(len(self.class_names))))
panda_matrix = pd.DataFrame(
cf_matrix,
index=self.class_names,  # Rows: True Labels
columns=self.class_names  # Columns: Predicted Labels
)

plt.figure(figsize = (12,7))
sn.heatmap(panda_matrix, annot=True)
plt.xlabel('Predicted Label')
plt.ylabel('True Label')
mlflow.log_figure(plt.gcf(), "confusion_matrix.png")
```

这将保存混淆矩阵图表，如下所示：

![图片由作者提供](img/f696806dc644588403a77fc09c60c06b.png)

图片由作者提供

+   我喜欢创建模型签名并记录它。快速查看以记住模型输入期望和示例输出形状是有用的。

```py
# Create input signature for Mlflow
sample_input = torch.randn(1, 3, config["input"]["input_size"][0], config["input"]["input_size"][1])
model_finetuned = model_finetuned.to("cpu")
model_signature = infer_signature(sample_input.numpy(), model_finetuned(sample_input).detach().numpy())
```

+   作为最后一步，我们将最佳模型（在训练期间具有最高验证准确率的模型）保存为工件。

```py
 mlflow.pytorch.log_model(model_finetuned, "models/best_model", signature=model_signature)
```

当我运行 3 次“*python train.py*”命令，配置文件只有少量变化时，我在 MLflow 界面中看到以下 3 个实验记录：

![图片由作者提供](img/0b4aa3321e5a5dd9166821901ada0491.png)

图片由作者提供

我们可以自定义指标、参数和标签列，以决定我们想在这个主表中看到什么。例如，“创建时间”、“持续时间”、“来源”和“模型”等特征是由 MLflow 自动记录的。

通过点击最后一个实验，美丽鳄鱼-936（这些名称由 MLflow 随机生成，在你的情况下，它们将是不同的），我们可以开始更多地探索界面。概述部分包括所有参数、系统和模型指标：

![图片由作者提供](img/f3e511c17836cde524f6e9ff0336ea8a.png)

图片由作者提供

模型指标为我们提供了我们记录的指标的自动生成图表：

![图片由作者提供](img/48dbd682ce100dfb7970e9de313ab80c.png)

图片由作者提供

系统指标部分显示了系统指标的自动生成图表，以及包含手动记录图表的工件、我们保存的最佳模型等。

### 通过 MLflow 和推理比较实验

在最后一部分，我们将发现比较和加载用于推理的最佳模型有哪些选项。

通过查看一般表格的第一眼，我们就能快速比较，但通过选择所有实验并点击顶部的“比较”按钮，我们可以比较和可视化任何指标和参数。

![图片由作者提供](img/da3fb8a2a8fc733b70a48cc263d9075c.png)

图片由作者提供

当我们完成选择用于推理的模型后，它不过是将其从 MLflow 服务器加载并开始使用：

```py
model_uri = f"runs:/{args.run_id}/models/best_model"
print(f"Loading model from: {model_uri}")
model = mlflow.pytorch.load_model(model_uri)
```

我还喜欢记录推理输出（带有预测标签的输入图像作为图表），这样我就可以在未来的选定的模型中比较推理结果，并确保我部署的新模型与之前的类别/之前的推理集仍然相同。

由于我想在相同实验的相关模型训练下查看推理结果，我提供了实验 _id 作为终端参数，并将推理结果记录到相同的 MLflow 实验中，如下所示：

```py
with mlflow.start_run(run_id=args.run_id):
```

剩下的内容没有什么特别之处：加载推理数据集，获取模型的预测结果，绘制结果，并将它们作为 artifacts 保存到 inference_torch/文件夹下。

![Image yb Author](img/1797951765f51636f3188170b74dff3f.png)

Image yb Author

查看此部分的*inference.py*！

* * *

您现在可以检查和使用为 MLflow 实验跟踪创建的示例[GitHub 仓库](https://github.com/YCAyca/MLFLOW-Tutorial)，用于分类任务，并修改它以适应您需要的任何数据集。如果您想检查其他模型（而非 InceptionV3）的性能，可以添加不同的模型结构。

要正确运行 GitHub 仓库，创建另一个 conda 环境，安装 requirements.txt，并从这个环境中运行 train.py 程序，根据您的数据集修改配置文件。

注意，MLflow 不仅适用于分类，只需更改几行代码，就可以用于您定制的案例，如检测、分割等以及更多！

* * *

收获：

+   记录参数：注册您用于构建模型的任何超参数。

+   记录图表：将指标保存为图表。

+   记录指标：注册训练过程中随时间变化的数据。

+   总是从同一个文件夹初始化 MLflow 服务器，这样就可以加载之前的实验，而不是在本地启动一个新的空存储。

保持联系，以了解剩余的[MLOPS 教程](https://medium.com/towards-data-science/complete-mlops-cycle-for-a-computer-vision-project-b2821d9c6fc3)，因为我们将会发现完成计算机视觉项目所需的下一个步骤，使用完整的 MLOPS 周期！
