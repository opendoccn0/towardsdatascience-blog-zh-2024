# 数据科学领域 Docker 的直观指南

> 原文：[`towardsdatascience.com/an-intuitive-guide-to-docker-for-data-science-ba3f94e9052c`](https://towardsdatascience.com/an-intuitive-guide-to-docker-for-data-science-ba3f94e9052c)

![由 [Unsplash](https://unsplash.com/photos/top-view-of-mature-man-with-boxes-moving-in-new-house-sitting-and-unpacking-xIjjHU8UuPY)+ 在 Unsplash 上提供的照片](../Images/d7ef0a71a38793c4101cf43e643bc9e9.png)

由 [[Unsplash](https://unsplash.com/photos/top-view-of-mature-man-with-boxes-moving-in-new-house-sitting-and-unpacking-xIjjHU8UuPY)+](https://unsplash.com/plus?referrer=%2Fphotos%2Ftop-view-of-mature-man-with-boxes-moving-in-new-house-sitting-and-unpacking-xIjjHU8UuPY) 在 Unsplash 上提供的照片

在担任数据科学家的工作时，编写能在任何操作系统上运行且包含所有必要依赖项的代码非常重要，并且要准备好将其部署到云上。尽管你付出了努力，它可能仍然无法工作，你可能会浪费时间去理解问题所在。

我们可以使用什么工具来避免这种挣扎？Docker 是你问题的解决方案。使用 Docker，你可以轻松地为你的数据科学项目获得一个强大的环境，而不会变得疯狂。

在这篇文章中，我将解释 Docker 的主要概念、最常用的命令以及一个 docker 化机器学习应用程序的快速示例。让我们开始吧！

* * *

**目录：**

+   **什么是 Docker？**

+   **Docker 的基本概念**

+   **虚拟机与容器对比**

+   **设置 Docker**

+   **将机器学习应用程序 Docker 化**

+   **Docker 命令摘要**

+   **Docker 的局限性**

* * *

### 什么是 Docker？

Docker 是一种非常流行的虚拟化技术，它允许开发者几分钟内快速开发、运行和部署机器学习应用程序。

这要归功于容器，它们是隔离的环境，你可以在这里包含所有依赖项，并以快速和一致的方式运行应用程序。

使用这个平台，你可以同时管理基础设施和你的应用程序。此外，你可以缩短编写代码和部署之间的时间。

### Docker 的基本概念

![作者提供的插图](img/b15a11a4faee76379533f51227fd4a95.png)

作者提供的插图

在进一步讨论之前，掌握与 Docker 相关的三个概念非常重要：

+   **Docker 文件**包含了构建 Docker 镜像的指令，例如定义操作系统、指定我们应用程序的依赖项等。

+   **Docker 镜像**是在从 Docker 文件构建时创建的。

+   **Docker 容器**是在运行 Docker 镜像后获得的。它是一个隔离且独立的环境，可以在任何地方运行。

如果你看看上面的图示，你可以更好地理解这些概念。从概念上讲，Docker 文件类似于蛋糕食谱，因为它包含了我们感兴趣的对象的成分，Docker 镜像是面团，而 Docker 容器是我们想要的蛋糕。

### 虚拟机与容器对比

![作者插画。虚拟机与容器对比](img/75ed8dfc155f4b3497aebadbb7a6f265.png)

作者插画。虚拟机与容器对比

虚拟机和容器都是虚拟化技术，允许我们在物理基础设施内运行多个隔离的环境。它们都旨在优化资源和成本，但它们有一些关键的区别。

在虚拟机中，运行着不同的客户操作系统。不同之处在于，容器共享宿主操作系统，因此比虚拟机消耗更少的资源。

由于容器仅封装应用程序及其依赖项，它们具有高度的便携性，使得部署过程更加容易和快速。

### 设置 Docker

![作者截图。显示了 Docker 指令。](img/c361effd93340fb1466eed35b13171e8.png)

作者截图。它显示了[Docker 指令](https://docs.docker.com/engine/install/)。

Docker Desktop 是用于构建、共享和运行容器化应用程序的应用程序。它可以在[Linux](https://docs.docker.com/desktop/install/linux-install/)、[Windows](https://docs.docker.com/desktop/install/windows-install/)或[Mac](https://docs.docker.com/desktop/install/mac-install/)上安装。

重要的是要知道，Docker 仅在 Linux 上本地运行，因为它依赖于 Linux 内核的某些特性和功能来创建和管理容器。

这意味着它不需要任何额外的虚拟化层，与非 Linux 系统（如 Windows 和 Mac）不同。因此，Linux 上的 Docker 可以实现更高的资源利用率和更低的开销。

要在[Docker Hub](https://hub.docker.com/)上创建和推送镜像，需要在 Docker Hub 上创建一个账户，这是一个中央仓库，允许查找和共享 Docker 镜像。

### 将机器学习应用 Docker 化

一旦熟悉了 Docker 的概念，就是时候展示一个将机器学习应用 Docker 化的例子了。为了更容易地跟随教程，我建议您使用 Visual Studio Code 作为代码编辑器。

在这个迷你项目中，我将使用来自[Kaggle](https://www.kaggle.com/datasets/tejashvi14/tour-travels-customer-churn-prediction/data)的旅游和旅行客户流失预测数据集。因此，这个任务包括根据年龄、年度服务等多个变量预测旅游公司的客户是否会流失。

欢迎查看**[GitHub 仓库](https://github.com/eugeniaring/docker_intro/tree/main)**以更好地跟随教程。

所有用于训练和用 catboost 模型进行预测的代码都保存在一个名为 train_churn_model.py 的脚本中。

```py
import pandas as pd

from sklearn.model_selection import train_test_split

from catboost import CatBoostClassifier, Pool

from sklearn.metrics import recall_score, precision_score

# Load churn prediction dataset
churn_df = pd.read_csv('Customertravel.csv')
X = churn_df.drop(columns=['Target'],axis=1)
y = churn_df['Target']

# Split the data
X_train, X_test, y_train, y_test = train_test_split(X,y,test_size=0.2,random_state=123)
X_train, X_val, y_train, y_val = train_test_split(X_train,y_train,test_size=0.2,random_state=123)
train_data = Pool(data=X_train,label=y_train,cat_features=[1,2,4,5])
val_data = Pool(data=X_val,label=y_val,cat_features=[1,2,4,5])
test_data = Pool(data=X_test,label=y_test,cat_features=[1,2,4,5])

# Train a catboost model
model = CatBoostClassifier(n_estimators=500,
                           learning_rate=0.1,
                           depth=4,
                           loss_function='Logloss',
                           random_seed=123,
                           verbose=True)
model.fit(train_data,eval_set=val_data)

# Make predictions
y_train_pred = model.predict(train_data)
y_val_pred = model.predict(val_data)
y_test_pred = model.predict(test_data)

# Calculate precision and recall
train_precision_score = precision_score(y_train, y_train_pred)
train_recall_score = recall_score(y_train, y_train_pred)
val_precision_score = precision_score(y_val, y_val_pred)
val_recall_score = recall_score(y_val, y_val_pred)
test_precision_score = precision_score(y_test, y_test_pred)
test_recall_score = recall_score(y_test, y_test_pred)

# Print precision and recall
print(f'Train Precision: {train_precision_score}')
print(f'Val Precision: {val_precision_score}')
print(f'Test Precision: {test_precision_score}')
print(f'Train Recall: {train_recall_score}')
print(f'Val Recall: {val_recall_score}')
print(f'Test Recall: {test_recall_score}')
```

要将我们的应用程序 Docker 化，将遵循以下步骤：

+   **创建 requirements.txt**

+   **编写 Dockerfile**

+   **构建 Docker 镜像**

+   **构建 Docker 容器**

* * *

1.  **创建 requirements.txt**

为了简化我们的应用程序的容器化，我们需要包含所有 Python 依赖项的 `requirements.txt` 文件。

它可以通过安装库 [pigar](https://pypi.org/project/pigar/) 并在终端中运行命令行 `pigar generate` 自动创建。

你应该获得一个类似这样的文件：

```py
catboost==1.2.5
pandas==2.2.2
scikit-learn==1.4.2
```

**2. 编写 Dockerfile**

除了 `requirements.txt` 之外，我们还创建了一个名为 Dockerfile 的文件。它包含构建 Docker 镜像的指令。

```py
FROM python:3.10

WORKDIR /src

# Copy the requirements file and install dependencies
COPY train_churn_model.py requirements.txt Customertravel.csv /src/
RUN pip install --no-cache-dir -r requirements.txt 

# Run the script
CMD ["python","train_churn_model.py"]
```

`FROM` 命令指定了用于项目的基环境。在这种情况下，它是 Python 3.10。

在设置工作目录并复制文件 `requirements.txt`、`train_churn_model.py` 和 `Customertravel.csv` 后。一旦复制了 `requirements.txt` 文件，我们就可以安装依赖项。

最后，`CMD` 命令允许包含运行脚本的命令。

**3. 构建 Docker 镜像**

一旦创建了 `requirements.txt` 和 `Dockerfile` 文件，大部分工作就完成了。要创建 Docker 镜像，我们只需要使用构建命令：

```py
docker build -t churn-pred-image .
```

在构建名为 "churn-pred-image" 的 Docker 镜像后，我们检查所有镜像。确保我们成功创建了镜像非常重要。

```py
docker images
```

这是以下从命令中获得的镜像列表：

```py
REPOSITORY         TAG       IMAGE ID       CREATED             SIZE
churn-pred-image   latest    f2d735527110   About an hour ago   1.81GB
```

如果你创建了其他镜像，你的表格将包含更多行，每一行对应一个不同的镜像。

**4. 构建 Docker 容器**

最后，我们准备好构建 Docker 容器了。现在我们已经构建了镜像，我们只需要运行容器：

```py
docker run -d --name churn-pred-container churn-pred-image
```

在标签 `--name` 中，我们只需要指定 Docker 容器的预定名称，然后在末尾跟上之前构建的 Docker 镜像的名称。

就像之前一样，我们想要使用标志 `-a` 显示到目前为止创建的所有容器：

```py
docker ps -a
```

这是输出：

```py
CONTAINER ID   IMAGE              COMMAND                  CREATED             STATUS                      PORTS     NAMES
7865084c8e70   churn-pred-image   "python train_churn_..."   About an hour ago   Exited (0) 17 minutes ago             churn-pred-container
```

那就是全部了！我们已经将我们的机器学习应用容器化了！

### Docker 命令总结

+   使用 `docker build -t <my-image-name>` 来构建 Docker 镜像

+   使用 `docker run -d --name <my-container-name> <my-image-name>` 来构建 Docker 容器

+   使用 `docker images` 来显示创建的镜像列表

+   使用 `docker ps -a` 来显示容器列表

+   使用 `docker rmi <my-image-id>` 来删除镜像

+   使用 `docker stop <my-container-id>` 来停止一个正在运行的容器

+   使用 `docker rm <my-container-id>` 来移除一个已停止的容器

### Docker 的限制

就像其他虚拟化技术一样，Docker 也有一些限制。以下是主要缺点：

+   如果你对这些概念是新手，理解如何编写 Docker 文件、构建镜像和管理容器需要花费时间。

+   即使容器比虚拟机轻量级且资源需求更少，但由于它们使用的是相同的操作系统，因此可能存在安全问题。

+   Docker 在需要图形用户界面的用例上存在挑战，因为它最初是为不需要 GPU 的应用程序设计的。

### 最后的想法

这是一篇入门指南，可以帮助你开始使用 Docker。

Docker 可以是一个强大的数据科学项目工具。要考虑 Docker 是否适合您的特定用例，考虑其优点和缺点至关重要。

如果您想更深入地了解这个主题，可以查看文章末尾列出的资源。

希望您觉得这篇文章有用。祝您有个愉快的一天！

* * *

*免责声明：此数据集根据[CC0](https://creativecommons.org/publicdomain/zero/1.0/) 1.0 通用（CC0）许可协议授权*

* * *

**有用资源：**

+   [Docker 指南](https://docs.docker.com/guides/)

+   [Dockerfile 参考](https://docs.docker.com/reference/dockerfile/)

+   [Docker CLI 的基本命令](https://docs.docker.com/reference/cli/docker)
