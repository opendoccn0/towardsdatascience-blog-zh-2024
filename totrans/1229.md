# 在 AWS ECS 上升级到 Prefect Push Workers

> 原文：[`towardsdatascience.com/upgrading-to-prefect-push-workers-on-aws-ecs-64c5b5c11d0c`](https://towardsdatascience.com/upgrading-to-prefect-push-workers-on-aws-ecs-64c5b5c11d0c)

## 概述

[Prefect](https://www.prefect.io/)是一个开源的数据工程**编排**工具。基于 Python 的工具允许您**定义**、**调度**和**监控**您的数据管道。Prefect 是数据工程师和科学家想要自动化他们的**数据管道**的绝佳工具。

在一篇题为[使用 Prefect 入门：为您的数据提供强大的编排](https://medium.com/@broepke/getting-started-with-prefect-powerful-orchestration-for-your-data-20ef827b20d5)的文章中，我写了关于将 Prefect 部署到 AWS EC2 以运行他们所说的代理的内容，这本质上是在启动后运行一个作业。

随着升级到[版本 3.0](https://www.prefect.io/blog/introducing-prefect-3-0)，Prefect 正在弃用长期使用的代理模型，转而采用名为 Workers 的新架构。从 v2 升级到 v3 瞬间破坏了我的部署，让我需要找出一个替代方案。

Workers 与它们运行的底层基础设施集成得更紧密。这是一个了不起的改进，因为在过去，您需要弄清楚如何在您的计算机上托管代理。这就像在经典托管服务器上安装软件并维护它以适应操作系统更新一样。

他们有一个[迁移](https://docs.prefect.io/3.0/resources/upgrade-agents-to-workers)页面，但阅读它似乎比我现在想要做的更多工作。这比预期的要简单得多，我想记录我的升级过程和一些需要注意的问题。

让我们一步步走过这个过程，并指向帮助我的信息。

## Push Work Pools

Prefect 3 引入了一个新的工作池类型，称为 Push Work Pool，它将流程运行提交给无服务器计算基础设施执行。下面的 UI（以下）显示了创建这些的界面，但我们将通过 CLI 来完成。

![作者图片](img/0d3d0fe2dc02ec9a146f8963ffef282f.png)

作者图片

在您登录到 Prefect Cloud 环境和 AWS CLI 之后，您可以运行以下命令来自动配置您的基础设施！

```py
prefect work-pool create --type ecs:push --provision-infra dka-ecs-pool
```

完成后，您将收到以下结果

```py
Provisioning infrastructure for your work pool dka-ecs-pool will require:
- Creating an IAM role assigned to ECS tasks: PrefectEcsTaskExecutionRole
- Creating an IAM user for managing ECS tasks: prefect-ecs-user
- Creating and attaching an IAM policy for managing ECS tasks: prefect-ecs-policy
- Storing generated AWS credentials in a block
- Creating an ECS cluster for running Prefect flows: prefect-ecs-cluster
- Creating a VPC with CIDR 172.31.0.0/16 for running ECS tasks: prefect-ecs-vpc
- Creating an ECR repository for storing Prefect images: prefect-flows
```

我已经搭建了许多基于 ECS 的服务；Prefect 在保持这个设置干净、经济高效和简约方面做得很好。

## 代码部署

将包含主入口点的 Flow 的每个 Python 文件更新为部署代码而不是运行代码。这很简单。

```py
if __name__ == "__main__":
    dead_pool_status_check.deploy(
        name="deadpool-ecs-deployment",
        work_pool_name="dka-ecs-pool",
        image=DockerImage(
            name="<<registry_id>>.dkr.ecr.us-east-1.amazonaws.com/prefect-flows:latest",
            platform="linux/amd64",
        ),
    )py
```

**我发现的第一个技巧**是，文档只会显示一个容器名称（*prefect-flows:latest*）。然而，这并不包含指向您在 AWS 中注册表的指针。在创建您的 ECR 容器时，请将 URL 添加到名称前面。

**第二个建议**我可以在这里添加的是，您还应该**指定一个自定义工作队列名称**。如果您不指定，它将创建一个名为 *Default* 的队列，如果在您的环境中存在多个名为 *Default* 的队列，将导致冲突，并且您的流程无法正常运行。

## 容器化和 Docker

Prefect 将创建 Docker 镜像，包括 Docker 文件。您需要做的只是调整上面的主入口点代码。然而，您需要确保您已认证到 AWS ECR。

1.  在 AWS 中导航到**ECR**

1.  找到名为 `prefect-flows` 的仓库

1.  点击**查看推送命令**按钮，并在您的 CLI 中运行列表中的第一个命令

1.  获取一个**认证令牌**并使用 Docker 客户端认证到您的注册表。使用 AWS CLI

1.  一旦您有了命令，就在 VS Code 终端中运行它。

1.  从包含以下部署代码的根目录运行 python 文件：_`python deadpool/deadpool_ecs.py`_

1.  检查 ECR 以确保镜像已推送。

1.  为了保持环境整洁，打开 Docker 桌面并删除所有镜像和容器。

## Dockerfile

Dockerfile 在部署后会自动创建和删除。以下是参考示例。

```py
FROM prefecthq/prefect:3.0.1-python3.9
COPY requirements.txt /opt/prefect/prefect-dka/requirements.txt
RUN python -m pip install -r /opt/prefect/prefect-dka/requirements.txt
COPY . /opt/prefect/prefect-dka/
WORKDIR /opt/prefect/prefect-dka/
```

将您的 Prefect 流程存储在单个仓库中的一个令人惊叹的好处是代码位于一个地方。正因为如此，所有部署的代码默认都将包含在您的 Docker 镜像中。

> *一个 Docker 镜像将包含所有流程所需的所有代码*

## 部署多个流程

您可以为所有构建的流程重用相同的镜像 - 确保名称设置为相同的 `name="<<ecr_url>>.amazonaws.com/prefect-flows:latest`，包括您部署的每个人，包括 `latest` 标签。

让我们通过同时启动多个作业来查看这一点。这里有三个并发运行的单独流程。

![作者提供的图片](img/894291b504dc581d8a74ceabfa1659b0.png)

作者提供的图片

当我们迁移到 AWS ECS 并查看正在运行的任务时，我们会看到上面三个作业中的每一个。一旦这些任务运行完成，它们将从 UI 中消失，因为进程和服务器将被终止。

![作者提供的图片](img/9ae28a9548a7dea7c9ff69f2f586ee63.png)

作者提供的图片

## 跳过构建和推送步骤

如上所述，所有代码都位于一个地方，因此，所有部署的代码默认都将包含在您的 Docker 镜像中。

由于这个原因，如果您已经构建了一个新的 Docker 实例，您不需要推送一个新的实例 - 默认构建的副本将 100% 将代码从仓库复制到镜像中，因此不需要每次推送时都更新。

```py
...
work_queue_name="dka-ecs-queue",
build=False,
push=False,
image=DockerImage(
...
```

## 成本考虑

我发现这个设置最好的事情之一是，它们比全天候运行 EC2 服务器要经济得多。因为 ECS FARGATE 是无服务器的，你只需为其实际运行的计算时间付费——目前，我的工作只需 5 分钟就能完成，每次运行的成本大约是半分钱，而 EC2 每天大约需要 1 美元。虽然这是一个很小的负载，但当你在这里运行无服务器时，你可以看到数量级的差异。

## 结论

总之，升级到 Prefect 3.0 通过用 Worker 替换 Agent，简化了数据管道的编排，提供了与基础设施的更紧密集成，并通过无服务器计算简化了部署。Push Work Pools 和 Docker 集成的引入使得管理多个流程更加高效和经济。通过利用 AWS ECS FARGATE，用户可以通过仅支付计算时间来显著降低成本，展示了无服务器技术相对于传统 EC2 设置的优点。总的来说，Prefect 3.0 为数据管道编排提供了一个强大、高效且经济的解决方案。

*如果你喜欢阅读这样的故事，并希望作为作家支持我，考虑注册成为 Medium 会员。每月只需 5 美元，即可无限制访问数千篇文章。如果你使用[我的链接](https://medium.com/@broepke/membership)注册，我将获得一小笔佣金，而无需额外费用。*
