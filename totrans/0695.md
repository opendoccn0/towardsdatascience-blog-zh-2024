# Python 多阶段图像构建简介

> 原文：[`towardsdatascience.com/introduction-to-multi-stage-image-build-for-python-41b94ebe8bb3`](https://towardsdatascience.com/introduction-to-multi-stage-image-build-for-python-41b94ebe8bb3)

我从未过分关注我的镜像大小，直到我开始将我的代码部署到使用容器的 GitHub Actions 中。这里的数学很简单：您的容器大小越大，加载时间就越长，因此，您的成本就越高。当我的 Python 镜像大小达到 5Gb（感谢 PyTorch！）时，我开始探索更有效的图像构建方法。

**TLDR – 我能够通过多阶段构建方法将我的基线镜像大小减少了 65%。**

在本文中，我们将回顾三种构建方法，并看看我们如何通过几个简单的步骤来减少我们的 Python 镜像大小。我们将从使用官方 Python 镜像 – `python:3.1o` 的基线构建开始，然后探索图像精简版本，最后介绍一个更高级的方法 – 多阶段构建。

![一艘装满集装箱的货轮（由作者使用 Midjourney 创建）](img/8a961a685b064caa29f9aaa92e7c3f7d.png)

一艘装满集装箱的货轮（由作者使用 Midjourney 创建）

## 前提条件

要跟随本教程，您需要以下设置：

+   如果您使用的是 macOS 或 Windows 操作系统机器，则使用 Docker Desktop（或等效版本），或者如果您使用的是 Linux 操作系统，则已安装 Docker。

+   用于从其中拉取镜像的 Docker Hub 账户

在整个教程中，我们将使用官方 Python 镜像的不同版本 – `python:3.1o`。

## 范围

在开始之前，让我们定义 docker 化 Python 环境的设置。这将使我们能够进行苹果对苹果的比较，并基准测试不同的构建大小。我们将使用 Python 3.10，并使用以下辅助文件来设置环境：

`requirements.txt`

```py
wheel
pandas
numpy
matplotlib
requests
plotly
```

`install_requirements.sh`

```py
#!/usr/bin/env bash

VENV_NAME=$1

python3 -m venv /opt/$VENV_NAME  
    &amp;&amp; export PATH=/opt/$VENV_NAME/bin:$PATH 
    &amp;&amp; echo "source /opt/$VENV_NAME/bin/activate" >> ~/.bashrc

apt-get update &amp;&amp; apt-get install -y --no-install-recommends 
    gcc 
    python3-dev 
    build-essential 
    &amp;&amp; rm -rf /var/lib/apt/lists/*
source /opt/$VENV_NAME/bin/activate 

pip install --upgrade pip

pip3 install  --no-cache-dir -r ./requirements/requirements.txt
```

在`requirements.txt`文件中定义了所需的 Python 环境库。`install_requirements.sh`bash 脚本设置虚拟环境并从`requirements.txt`文件中安装库。

最后但同样重要的是，我们将使用以下 bash 脚本来构建镜像：

`build_docker.sh`

```py
#!/bin/bash

echo "Build the docker"
dockerfile_name=$1
image_name=$2

docker build . -f $1 
               --progress=plain 
               --build-arg VENV_NAME="python-poc" 
               -t $2
```

此脚本使用两个参数（即脚本中的`$1`和`$2`）代表以下内容：

+   构建 Dockerfile 的名称

+   镜像名称

例如，如果我们想使用名为`Dockerfile.base`的 Dockerfile 构建镜像，并将镜像设置为`rkrispin/python-base:3.10`，我们将在 CLI 上使用以下命令：

```py
>bash build_docker.sh Dockerfile.base rkrispin/python-base:3.10
```

本帖中所有代码均可在以下存储库中找到：

> [**GitHub – RamiKrispin/python-image-optimization: Python 图像大小优化的方法…**](https://github.com/RamiKrispin/python-image-optimization)

## 基线 Python 镜像构建

我们将使用默认的 Python 3.10 镜像——`python:3.10`来设置我们的基准构建。在我们开始构建基础镜像之前，让我们拉取`python:3.10`镜像并查看其大小：

```py
>docker pull python:3.10                     ok
3.10: Pulling from library/python
1e92f3a395ff: Pull complete
374850c6db17: Pull complete
421c44fab18b: Pull complete
b9717a38adec: Pull complete
51795e508cf7: Pull complete
4915706e8f81: Pull complete
0b4c880267da: Pull complete
21a087e2a4d2: Pull complete
Digest: sha256:f68383667ffe53e85cc0fe4f5a604d303dfa364f238ac37a4675980a2b93b1c5
Status: Downloaded newer image for python:3.10
docker.io/library/python:3.10
```

使用`docker images`命令，您可以看到默认 Python 镜像大小为 1 GB：

```py
>docker images
REPOSITORY               TAG           IMAGE ID       CREATED         SIZE
python                   3.10          ae8368ce557d   3 weeks ago     1.01GB
```

由于我们将在`python:3.10`镜像之上构建基础镜像，最终的镜像大小将大于 1 GB。为了构建基础镜像，我们将使用以下 Dockerfile：

`Dockerfile.base`

```py
FROM python:3.10

ARG VENV_NAME="my_project"
ENV VENV_NAME=$VENV_NAME

RUN mkdir requirements

COPY install_requirements.sh requirements.txt requirements/

RUN bash ./requirements/install_requirements.sh $VENV_NAME
```

这个简单的构建包括以下步骤：

+   将`python:3.10`镜像作为基础镜像导入

+   使用参数变量来设置虚拟环境名称

+   创建一个本地文件夹并复制辅助文件——`install_requirements.sh`和`requirements.txt`

+   设置虚拟环境并安装所需的库

我们将使用`build_docker.sh`辅助 bash 脚本来构建镜像，调用`Dockerfile.base`并命名镜像为`rkrispin/python-base:3.10`：

```py
>bash build_docker.sh Dockerfile.base rkrispin/python-base:3.10
```

让我们再次使用`docker images`命令来查看新镜像的大小，并将其与基础镜像的大小进行比较：

```py
>docker images
REPOSITORY             TAG       IMAGE ID       CREATED          SIZE
rkrispin/python-base   3.10      abdde42f41ed   17 seconds ago   1.38GB
python                 3.10      ae8368ce557d   3 weeks ago      1.01GB
```

如您从`docker images`输出中可以看到，基础镜像的大小为 1.38 GB。这意味着设置虚拟环境和安装所需的库额外增加了大约 380 Mb 到镜像大小。理论上，可以通过减少以下任何一个的大小来实现镜像大小的减少：

+   基础镜像（例如，`python:3.10`）

+   虚拟环境

通常情况下，在减少基础镜像大小方面比在虚拟环境中改进的空间更大。我们将在接下来的章节中讨论这两个方面。

## 使用精简镜像

在本节中，我们将讨论基础镜像的大小。一个快速的方法是使用基础镜像的精简版——`python:3.10-slim`。精简镜像是`python:3.10`镜像的最简版本。镜像大小为 154 Mb，大约是原始 Python 镜像大小的 15%。

让我们重新构建基础镜像，这次使用`python:3.10-slim`镜像作为基础镜像：

`Dockerfile.slim`

```py
FROM python:3.10-slim

ARG VENV_NAME="my_project"
ENV VENV_NAME=$VENV_NAME

RUN mkdir requirements

COPY install_requirements.sh requirements.txt requirements/

RUN bash ./requirements/install_requirements.sh $VENV_NAME
```

我们将再次使用`build_docker.sh`基础脚本来构建镜像，调用`Dockerfile.slim`文件，并将镜像命名为`rkrispin/python-slim:3.10`：

```py
>bash build_docker.sh Dockerfile.slim rkrispin/python-slim:3.10
```

现在我们可以继续使用`docker images`命令来检查新的镜像大小：

```py
>docker images                                                                                                                     ok 
REPOSITORY             TAG         IMAGE ID       CREATED              SIZE
rkrispin/python-slim   3.10        67443164153f   About a minute ago   829MB
rkrispin/python-base   3.10        abdde42f41ed   2 hours ago          1.38GB
python                 3.10        ae8368ce557d   3 weeks ago          1.01GB
python                 3.10-slim   d9d4dd71d4ee   3 weeks ago          154MB
```

如您所见，仅通过使用精简镜像，我们就将镜像大小从**1.38 GB**减少了**40%**，降至**829 Mb**。

> **注意：** 你可以注意到，在精简镜像上设置虚拟环境并安装所需的库增加了 675 Mb 的镜像大小（例如，从 154 Mb 增加到 829 Mb）。这种差异的主要原因与在设置虚拟环境期间缺失的依赖项有关。需要注意的是，在某些情况下，将精简镜像作为基线可能会变成**双刃剑问题**。如果某些环境依赖项在精简镜像上**不可用**，你可能会花费更多时间来识别缺失的依赖项并安装它们。

在下一节中，我们将回顾使用多阶段方法的高级构建方法。

## 多阶段构建方法

在开始之前，让我们暂停一下并解释什么是多阶段构建。多阶段构建背后的哲学相当简单——构建二进制应用程序需要一些工具和依赖项，一旦构建完成，这些工具和依赖项就不再需要。在单阶段构建（例如，常规构建方法）中，这些依赖项被保留下来，占据了不必要的空间。多阶段构建通过以下步骤解决这个问题：

+   创建一个构建器镜像来编译二进制应用程序。此镜像包括构建二进制应用程序所需的所有工具和依赖项

+   创建第二个镜像，该镜像仅从构建器镜像中复制构建的二进制应用程序

下面的图示说明了多阶段过程：使用构建器镜像创建二进制文件，然后设置第二个镜像（例如，最终镜像），该镜像从构建器镜像中复制二进制文件而不包含依赖项。

![多阶段构建示意图 ((图片来源：Rami Krispin)](img/dbf6a1f18f0ac92446b25cc5817bbba1.png)

多阶段构建示意图 ((图片来源：Rami Krispin)

在下一节中，我们将回顾设置多阶段构建的过程。我们将利用之前的 Dockerfile – `Dockerfile.slim` 来创建第一阶段（例如，构建器镜像）并设置 Python 虚拟环境。然后我们引入第二阶段，其中我们将从构建器镜像中复制虚拟环境。

## 使用精简镜像的多阶段构建

现在我们将使用之前示例中的 Dockerfile (`Dockerfile.slim`)，并采用以下方法将其转换为多阶段构建：

+   将 `Dockerfile.slim` 设置为构建器镜像

+   设置第二个构建，再次使用 `python:3.10-slim` 镜像，并从构建器镜像中复制 Python 虚拟环境

![使用 Python 精简镜像的多阶段构建 (图片来源：Rami Krispin)](img/ace05f5ea4634f108b96d00884845d4e.png)

使用 Python 精简镜像的多阶段构建 (图片来源：Rami Krispin)

以下 Dockerfile 实现了此方法：

`Dockerfile.multi-stage`

```py
# Stage I
FROM python:3.10-slim AS builder

ARG VENV_NAME="my_project"
ENV VENV_NAME=$VENV_NAME

RUN mkdir requirements
COPY install_requirements.sh requirements/

COPY requirements.txt requirements/
RUN bash ./requirements/install_requirements.sh $VENV_NAME

# Stage II
FROM python:3.10-slim

ARG VENV_NAME="my_project"
ENV VENV_NAME=$VENV_NAME

COPY --from=builder /opt/$VENV_NAME /opt/$VENV_NAME
RUN echo "source /opt/$VENV_NAME/bin/activate" >> ~/.bashrc
```

在这个构建的第一阶段（注释为 **阶段 I**）是我们在前一个构建中使用的 `Dockerfile.slim` Dockerfile 的复制。为了将第一阶段定义为构建器，我们在 `FROM` 命令中添加了 `AS builder` 参数。构建的第二阶段（注释为 **阶段 II**）创建了一个新的镜像。我们使用 `python:3.10-slim` 作为基础镜像，然后使用带有 `— from=builder` 参数的 `COPY` 命令从构建器镜像复制 Python 虚拟环境。

> 注意，第二次构建不会从第一次构建继承任何属性或设置，除非使用特定的命令或参数，例如 `— from=builder` 参数。因此，在我们从构建器镜像复制虚拟环境之后，我们需要更新 `.bashrc` 文件并重新设置它作为我们的默认虚拟环境。或者，我们可以从构建器复制 `.bashrc` 文件作为 `install_requirements.sh` 文件在构建器镜像上设置的文件。

现在我们继续使用 `build_docker.sh` 来构建 `Dockerfile.multi-stage` Dockerfile，并将其命名为 `rkrispin/python-multi-stage:3.10`：

```py
>bash build_docker.sh Dockerfile.multi-stage rkrispin/python-multi-stage:3.10 
```

使用 `docker images` 命令，你可以看到新镜像的大小 – `rkrispin/python-multi-stage` 是 **483Mb**。这与基准镜像 – `rkrispin/python-base` 的镜像大小相比减少了 **65**% (!!!)。

```py
>docker images
REPOSITORY                    TAG         IMAGE ID       CREATED         SIZE
rkrispin/python-multi-stage   3.10        44c0a6f79a62   8 seconds ago   483MB
rkrispin/python-slim          3.10        67443164153f   3 hours ago     829MB
rkrispin/python-base          3.10        abdde42f41ed   6 hours ago     1.38GB
python                        3.10-slim   d9d4dd71d4ee   3 weeks ago     154MB
python                        3.10        ae8368ce557d   3 weeks ago     1.01GB
```

`rkrispin/python-slim` 镜像和 `rkrispin/python-multi-stage` 镜像的大小之间大约有 **350Mb** 的差异。这反映了安装并用于设置虚拟环境的项目的大小，但在设置环境后不再需要。

## 摘要

在这篇文章中，我们看到了不同的方法来减小镜像大小。简单地用精简镜像替换基础镜像可以将镜像大小减少到 **40**%，从 **1.38 GB** 减少到 **829 Mb**。然后我们回顾了多阶段构建方法，这使得我们能够进一步将镜像大小减少到 483 Mb。这反映了与基准构建相比，镜像大小总共减少了 **1 GB**，或者说 **65**%。

下一步将是评估与精简镜像不同的替代镜像，例如 Python Alpine 镜像。虽然我们可能能够实现额外的尺寸减少，但这可能需要额外的努力来识别和设置缺失的依赖项。

## 资源

+   代码：[`github.com/RamiKrispin/python-image-optimization`](https://github.com/RamiKrispin/python-image-optimization)

+   多阶段构建：[`docs.docker.com/build/building/multi-stage/`](https://docs.docker.com/build/building/multi-stage/)

+   +   设置 Dockerized Python 环境 – 精美的方法 – [`medium.com/p/f716ef85571d`](https://medium.com/p/f716ef85571d)

+   +   设置 Dockerized Python 环境 – 困难的方式 – [`towardsdatascience.com/setting-a-dockerized-python-environment-the-hard-way-e62531bca7a0`](https://towardsdatascience.com/setting-a-dockerized-python-environment-the-hard-way-e62531bca7a0)

更多内容可在我的[数据科学频道](https://linktr.ee/ramikrispinds)找到。
