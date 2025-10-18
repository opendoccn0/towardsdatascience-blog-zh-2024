# 以开源自助服务方式部署 LLM 应用到 AWS

> 原文：[`towardsdatascience.com/deploying-llm-apps-to-aws-the-open-source-self-service-way-c54b8667d829`](https://towardsdatascience.com/deploying-llm-apps-to-aws-the-open-source-self-service-way-c54b8667d829)

![由作者生成的 DALL-E 3 图像](img/a930a81901d16ad1c0a06dacf8276c45.png)

由 DALL-E 3 生成的图像

当 LLM 应用开发为使用第三方托管的 LLM，如 OpenAI 时，不需要 MLOps 的开销。这样的容器化 LLM 驱动的应用或微服务可以使用 DevOps 实践进行部署。在这篇文章中，让我们探讨如何使用基础设施和应用管道将我们的 LLM 应用部署到云服务提供商，如 AWS，实现完全自动化。LlamaIndex 为社区提供了一个现成的 [RAGs 聊天机器人](https://github.com/run-llama/rags)。让我们以 RAGs 作为示例应用进行部署。

## IaC 自助服务

IaC，即基础设施即代码，自动化基础设施提供，确保配置的一致性和可重复性。有许多工具可以完成 IaC。在这篇文章中，我们将重点关注 [HashiCorp 的 Terraform](https://www.hashicorp.com/products/terraform)，主要是因为 Terraform 是云无关的。

IaC 自助服务的首要目的是赋予开发者更多对管道的访问、控制和所有权，以提高生产力。

对于感兴趣的人来说，我大约一年前写了一个 [5 部系列](https://medium.com/@wenqiglantz/the-path-to-devops-self-service-a-five-part-series-5ea5d4552f9e?sk=e5666549c3cabbc619774f4b7b2a2747)，关于 DevOps 自助服务模型，详细介绍了与 DevOps 自助服务模型相关的所有方面。

## 高级部署图

将容器化应用程序部署到 AWS 有许多不同的选项。ECS Fargate 因几个良好的原因而脱颖而出：

+   无服务器容器计算，无需服务器管理

+   增加弹性和可伸缩性

+   简化部署

我们首先为我们的 RAGs 应用绘制高级部署图。

![作者绘制的图](img/088528aca90b3ef83f0e60efc6caf4e4.png)

作者绘制的图

要将 RAGs 部署到 AWS，我们需要管道。

## 管道概述

让我们首先基于 3-2-1 规则（我创造的术语）探索基于自助服务的管道架构：

+   三种类型的源代码：Terraform 代码、应用源代码和 GitHub Actions 工作流程代码。

+   两种类型的管道：基础设施管道和应用管道。

+   1 个管道集成胶水：GitHub 密钥创建自动化。

![作者绘制的图](img/ed318076d3630094ceada8937e727c86.png)

作者绘制的图

让我们将其分解。

## 基础设施管道

在我们的基础设施管道中，我们使用 Terraform 的核心功能，如 `terraform init`、`terraform plan`、`terraform apply` 等；请参见下面的图。尽管 Terraform 在 2023 年 8 月的许可证变更，但 Terraform 的核心功能仍然是开源的。

在 `terraform init` 之前，我们添加了几个步骤：

+   [Harden Runner](https://github.com/step-security/harden-runner) 用于工作流程安全

+   [Infracost](https://github.com/infracost/infracost) 用于云成本管理

+   [TFLint](https://github.com/terraform-linters/tflint) 用于代码检查

+   [Checkov](https://github.com/bridgecrewio/checkov) 用于静态 IaC 代码分析。

关于这些工具的更多详细信息，请查看我关于 [管道安全和护栏](https://betterprogramming.pub/devops-self-service-centric-pipeline-security-and-guardrails-b3f1252c3c42?sk=9e0b7aac66f8041e1ec72cce754f08cb) 的文章。

![由作者绘制的图](img/3a27738f91b2437ca6322f836ff51c7c.png)

由作者绘制的图

我们是否需要从头开始用 Terraform 编写我们的 IaC 代码？不。我们转向广为人知的开源 Terraform 可重用模块，`terraform-aws-modules`。

### terraform-aws-modules

`[terraform-aws-modules](https://github.com/terraform-aws-modules)` 是一个多样化的预构建、可重用和开源 Terraform 模块集合，专门用于管理 AWS 上的资源。由 Anton Babenko 领导，`terraform-aws-modules` 目前已有 57 个模块！这些模块旨在简化并自动化 AWS 上的基础设施提供，标准化最佳实践，并允许你专注于编写更少的基础设施代码，实现更快的部署。

对于 GCP，有 [terraform-google-modules](https://github.com/terraform-google-modules)，而对于 Azure，有 [Azure-Verified-Modules](https://github.com/Azure/Azure-Verified-Modules)。

如果你愿意，你可以编写自己的可重用模块，但这些开源可重用模块是社区支持的并经过测试。它们非常适合快速启动你的基础设施管道开发。

对于我们的 RAGs 应用，假设我们将它部署在一个新的 AWS 账户中，我们将从 `terraform-aws-modules` 中选择以下模块作为最低要求。我说“最低要求”，是因为你可以根据项目需求添加许多其他资源到这个堆栈中，例如用于身份验证/授权等。但在这个 POC 演示应用中，我们将坚持最低要求，因为文章旨在展示自助服务模型并展示开源的 IaC 可重用模块。掌握这两个要素让你可以根据项目需求选择和选择可重用模块来提供额外的资源。

![由作者绘制的图](img/73b9c1089286afc2fc197e60b7fab87b.png)

由作者绘制的图

+   `terraform-aws-vpc`：提供新的 VPC、公共/私有子网、互联网网关、NAT 网关、路由表等的网络模块。

+   `terraform-aws-s3-bucket`：用于我们的 ALB 日志的 S3 存储桶。

+   `terraform-aws-alb`：我们 ECS 集群的应用负载均衡器（ALB）。

+   `terraform-aws-ecs`：我们将部署 RAGs 的弹性容器服务（ECS）Fargate 实例。

+   `terraform-aws-ecr`：存放我们应用 Docker 镜像的弹性容器注册库（ECR）。

### 实施先决条件

+   **在 AWS 中配置 OpenID Connect (OIDC)**：我们将使用 GitHub Actions 工作流程来启动基础设施供应的 Terraform 模块。OIDC 允许我们的 GitHub Actions 工作流程访问 AWS，而无需在 GitHub 端存储 AWS 凭证。GitHub 有[详细说明](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)如何在 AWS 中配置 OIDC。请记住，这一步只需在每个 AWS 账户中执行一次。

+   **Terraform 远程状态管理**：基础设施的状态是 Terraform 操作的关键部分，因为它将现实世界的资源映射到我们的配置中，跟踪元数据，并提高大型基础设施的性能。Terraform 远程状态允许用户将他们基础设施的状态存储在远程数据存储中，以实现集中化、安全性、一致性以及其他好处。同样，这一步只需在每个 AWS 账户中执行一次。我已经开发了一个 Terraform 可重用模块，通过 S3 存储桶和 DynamoDB 进行状态锁定来处理远程状态管理。源代码位于[我的 GitHub 仓库](https://github.com/wenqiglantz/reusable-workflows-modules/tree/main/terraform/stacks/account-level-resources/remote-state)。要启动它，您可以使用像[我的示例工作流程](https://github.com/wenqiglantz/reusable-workflows-modules/blob/main/.github/workflows/_terraform-remote-state.yml)这样的 GitHub Actions 工作流程。对于那些不熟悉 GitHub Actions 的人，请参阅下面的“应用程序管道”部分。

### 第 1 步：创建 GitHub 环境

GitHub 环境在我们的管道中扮演着至关重要的角色，因为它们可以在三个级别存储机密/变量：环境、仓库和组织。这些机密/变量可以在基础设施供应或应用程序 CI/CD 期间通过管道传递，以帮助管道操作。

对于我们的 RAGs 应用，让我们创建一个名为`dev`的 GitHub 环境，并创建两个环境变量：`ROLE_TO_ASSUME`用于应用程序管道，`TERRAFORM_ROLE_TO_ASSUME`用于基础设施管道，其值指向它们各自 IAM 角色的 ARN，假设您已经按照上面先决条件部分中的说明创建了 IAM 角色。在这里我们使用两个不同的角色，以便它们可以分配不同的权限。请注意，您需要拥有管理员权限才能在您的仓库中看到“设置”标签页。

![](img/8725f924637d41d04cf01957a0083f5a.png)

在相同的“设置”标签页下，我们在仓库级别创建了一些机密信息，这意味着它们可以应用于同一应用程序的不同环境。

![](img/8cdd08d32db9c116be66df097d3180f7.png)

+   `NPM_TOKEN`：您需要这个令牌来调用 Terraform 可重用模块（s），因为应用程序在调用 Terraform 可重用模块（s）时不会传递此类凭据。调用应用程序需要具有`repo`作用域的令牌才能连接到存储 Terraform 可重用模块的仓库。如果您的仓库是私有的，这尤其重要。

+   `PIPELINE_TOKEN`：您需要这个令牌，以便 Terraform 调用 GitHub 提供者自动创建 GitHub 密钥/变量，例如`ECS_CLUSTER`、`ECS_SERVICE`等，这些变量基于 Terraform 提供的资源。这种密钥/变量的自动化集成将基础设施管道与应用程序管道结合起来，使得基础设施提供与您的应用程序的 CI/CD 之间的过渡无缝。此令牌需要具有`repo`和`read:public_key`作用域。

+   `OPENAI_KEY`：这是您存储 OpenAI API 密钥的地方。作为秘密存储在这里，它不会泄露到您的源代码中。我们将在“应用程序管道”部分进一步探讨如何检索此秘密并将其传递到 CI 管道中。

+   `INFRACOST_API_KEY`：这是 Infracost 的 API 密钥，Infracost 是一个基础设施成本管理工具，可以帮助我们[自动化云成本管理](https://betterprogramming.pub/infracost-terraform-github-actions-automate-cloud-cost-management-a62b329f2834?sk=495131c5831bc9276369150da5f3bc2c)。

### 第 2 步：添加基础设施管道代码

最后，让我们将我们的基础设施管道代码添加到我们的仓库中。请参阅下面的文件/文件夹，它们与基础设施管道相关。示例代码可以在[我的仓库](https://github.com/wenqiglantz/rags/tree/main/terraform)中找到。要详细了解为什么以及如何以这种方式构建我们的 Terraform 代码，请参阅我关于[Terraform 项目结构](https://betterprogramming.pub/devops-self-service-centric-terraform-project-structure-d3421862ce86?sk=72875d218fece6895b29081ab7e3d8fe)的文章。

![图片](img/740cacf9d2db155aee587dd28ffe0b7c.png)

`main.tf`文件是 Terraform 可重用模块的主要包装器。根据您的堆栈，您可以在该文件中调用一个或多个可重用模块。对于我们的 RAGs 应用程序，我们调用五个可重用模块来提供我们的基础设施，如上述`terraform-aws-modules`部分中所述。

对于`terraform-aws-modules`中的每个可重用模块，请参考该模块的示例代码以了解使用模式。根据您的用例，您可以选择简单或完整的示例，并将其用作您`main.tf`中该可重用模块的基础。

然后，您将示例示例代码参数化，将某些变量外部化到`.env`文件夹下的`terraform.tfvars`文件中，以针对特定环境。例如，您生产环境中的 CPU/内存值可能不同于您开发环境中的值。因此，CPU/内存是参数化的良好候选。

让我们看看以下用于 ECS 提供的示例 Terraform 代码中的几个关键点。

+   第 174 行是我们调用可重用模块`terraform-aws-ecs`的地方。

+   从第 177 行开始，我们向可重用模块传递变量，例如`cluster_name`。

![图片](img/26c9fefdc4045b854f2bca3e6b31ef83.png)

根据您的用例，如果您有许多共享类似 AWS 堆栈的应用程序，您可以将`main.tf`中的大部分逻辑移动到集中的可重用模块仓库中，以便在原始`terraform-aws-modules`之上添加另一个抽象层。这种方法将允许进一步重用您的 IaC 代码，使调用仓库具有最小的 IaC 代码进行参数化。我关于[Terraform 项目结构](https://betterprogramming.pub/devops-self-service-centric-terraform-project-structure-d3421862ce86?sk=72875d218fece6895b29081ab7e3d8fe)的文章详细介绍了在组织内持有可重用模块的中央仓库的实现。请随意查看。

### 第 3 步：为基础设施管道添加 GitHub Actions 工作流程

我为 Terraform 配置创建了一个[可重用 GitHub Actions 工作流程](https://github.com/wenqiglantz/reusable-workflows-modules/blob/main/.github/workflows/terraform.yml)，它捕获了工作流程安全、云成本管理、IaC 代码审查、扫描等步骤。它作为一个示例工作流程，您可以根据需要对其进行修改。

从我们的 RAGs 仓库中，我们在`.github/workflows`目录下添加了`terraform-aws.yml`。此工作流程中的关键逻辑如下以红色突出显示：

![图片](img/0da6647c16a953d09bf275004d99961d.png)

+   `permissions`: 指定`id-token: write`非常重要，因为这对于 GitHub Actions 工作流程使用 OIDC 验证 AWS 是必需的。

+   `uses`: 这一行调用可重用的工作流程，使我们免于在从工作流程到工作流程以及从一个仓库到另一个仓库中重复相同的逻辑。

+   `secrets: inherit`: 这一行允许我们将配置在仓库的环境/仓库/组织级别的机密/变量携带到不同仓库中的可重用工作流程中。

### 第 4 步：启动基础设施管道

现在，所有的事情都准备就绪。让我们通过在 RAGs 仓库中触发“Terraform AWS 配置”工作流程来启动我们的基础设施管道。

![图片](img/91a63ce4c3d985ef4e68273ab0472d01.png)

此工作流程将在我们的开发环境中配置 AWS 资源。一旦完成，请注意`Terraform Apply`步骤的输出；请参阅下面的截图。我们将使用`alb_dns`值稍后启动我们的 RAGs 应用。记下这个值。

![图片](img/a95a8ffd68fca272fdef66fc881f6899.png)

让我们登录 AWS 并查看 VPC 资源映射；请参阅下面的截图。网络（VPC、子网、路由表等）已成功配置。同时，验证我们的新 ECS 集群、ECR、ALB 是否已准备好。

![图片](img/3ca237c49ccaff2d5b6085dc67366217.png)

## 应用程序管道（CI/CD）

现在我们已经在 AWS 中为我们的应用程序准备好了基础设施。让我们继续构建并将我们的应用程序部署到 AWS 中全新的 ECS 集群。

下面的图表列出了 CI（持续集成）流水线中的主要步骤。

![作者提供的图表](img/2eb056bd46dff8a18ad8c41621f68f69.png)

作者提供的图表

我们的示例 CD（持续部署）流水线如下所示：

![作者提供的图表](img/e67f723436c82ddde5c787631efdf5af.png)

作者提供的图表

### 第 1 步：如果应用尚未容器化，则对其进行容器化

我们首先需要在 RAGs 仓库中添加一个`Dockerfile`，将代码构建成一个 Docker 镜像并将其推送到 AWS 中新配置的 ECR。下面是 RAGs 应用程序的示例`Dockerfile`片段。

```py
FROM python:3.9-slim

WORKDIR /app
COPY requirements.txt requirements.txt
COPY . .

RUN pip install -r requirements.txt

EXPOSE 8501
CMD ["streamlit", "run", "1_🏠 _Home.py"]
```

### 第 2 步：添加 GitHub Actions 工作流程以实现 CI/CD

对于开发目的，我们可以将 CI/CD 合并为一个单独的工作流程。实际上，特别是对于更高环境，建议将 CI/CD 分离为两个不同的工作流程，以确保镜像不可变。更多内容请参考我关于[GitHub Actions 工作流程编排](https://betterprogramming.pub/devops-self-service-centric-github-actions-workflow-orchestration-81f0c0229bc1?sk=3fe229b3c508d56cc731f2498f37fc13)的文章。

我已经创建了两个可重用的 GitHub Actions 工作流程来处理 CI 和 CD：

+   `[python-build-image.yml](https://github.com/wenqiglantz/reusable-workflows-modules/blob/main/.github/workflows/python-build-image.yml)`：为任何 Python 应用程序构建 Docker 镜像。

+   `[deploy-to-ecs.yml](https://github.com/wenqiglantz/reusable-workflows-modules/blob/main/.github/workflows/deploy-to-ecs.yml)`：将 Docker 镜像部署到 AWS ECS fargate。

**API 密钥管理**

下面突出显示的是图像构建工作流程中的步骤，其中工作流程从我们在基础设施流水线第 1 步中定义的 GitHub 仓库秘密中检索 OpenAI API 密钥，并将其写入`.streamlit`目录下的`secrets.toml`文件。这种将秘密处理委托给 CI 流水线的做法使我们能够无忧地管理 API 密钥等秘密。您永远不应该将 API 密钥推送到您的仓库源代码中。

![图片](img/aff316bc4128c3ae82194f79af8e73c8.png)

### 第 3 步：启动 CI/CD 流水线

建议通过代码推送或 PR 创建/合并来自动触发您的 CI/CD 流水线，这是使用 GitHub Actions 的主要好处之一，因为它与您的 GitHub 仓库无缝集成。您的工作流程中的示例触发器可以定义如下：

```py
on:
  push:
    branches:
      - main
  pull_request:
```

现在是时候通过手动触发或代码推送/PR 来启动应用程序流水线，以构建我们的 Docker 镜像并将其部署到 ECS。下面是一个成功的 CI/CD 流水线执行示例。

![图片](img/7372c4668bf827155d5175a2e8734a19.png)

### 第 4 步：启动我们的 RAGs 应用程序

是时候启动我们的 RAGs 应用程序了，它现在已成功部署在 AWS ECS fargate 中。还记得上面`Terraform Apply`步骤的基础设施流水线输出吗？输入该 URL 以启动 RAGs 应用程序。它工作！

![](img/91d916fc534c2e28fefdfee4c91dbe74.png)

## 销毁和清理

总结来说，我们现在需要销毁我们的 AWS 资源并进行清理。在我们的 [terraform GitHub Actions 工作流文件](https://github.com/wenqiglantz/reusable-workflows-modules/blob/main/.github/workflows/terraform.yml#L128) 中内置了一个用于 `terraform destroy` 的替代流程。销毁工作流只能通过创建应用程序的 `destroy` 分支来触发，然后通过选择 `destroy` 分支来触发您的 terraform 工作流。创建单独的 `destroy` 分支进行此类活动的原因是增加一个额外的保护层，以免用户在手动触发时意外地触发了下拉菜单中的 `destroy` 操作（如果我们有这个下拉菜单）。请参阅下面的截图，通过触发 Terraform AWS 配置工作流来销毁您的 AWS 资源。

![](img/540aaf5b57f477c44f689b43c93c22d8.png)

## 关键端到端实施点

让我们捕捉一下我们管道的关键端到端实施点，从 GitHub 仓库、GitHub Actions 工作流和 Terraform 代码开始。下面的图表突出了端到端流程，从代码到配置，再到集成点。

![作者提供的图表](img/edfb695361931f575e093dbff9f65c88.png)

作者提供的图表

## 摘要

在这篇文章中，我们探讨了使用 DevOps 自助服务模型将 LlamaIndex 的 RAGs 聊天机器人部署到 AWS ECS Fargate 的方法。对于不需要 MLOps 的 LLM 驱动的应用程序，DevOps 自助服务模型非常适合将它们部署到云服务提供商如 AWS。

通过这个自助模型提供的管道框架，结合大量开源的 IaC 可重用模块，如 `terraform-aws-modules`，你可以根据项目需求混合匹配可重用模块，从而获得更多对管道的访问、控制和所有权，进而提高生产力。

希望您觉得这篇文章有帮助。这个框架的完整源代码位于我的 GitHub 仓库中：

+   [`github.com/wenqiglantz/reusable-workflows-modules`](https://github.com/wenqiglantz/reusable-workflows-modules)

+   [`github.com/wenqiglantz/rags`](https://github.com/wenqiglantz/rags)

开心编码！

### 参考文献：

+   [terraform-aws-modules GitHub 仓库](https://github.com/terraform-aws-modules)

+   [在亚马逊网络服务中配置 OpenID Connect](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)

+   [DevOps 自助服务之路：五篇系列](https://medium.com/@wenqiglantz/the-path-to-devops-self-service-a-five-part-series-5ea5d4552f9e?sk=e5666549c3cabbc619774f4b7b2a2747)

+   [以 DevOps 自助服务为中心的管道集成](https://betterprogramming.pub/devops-self-service-centric-pipeline-integration-2e3702891e6d?sk=5768a98802409afa00a3348e252a931d)

+   [以 DevOps 自助服务为中心的管道安全和护栏](https://betterprogramming.pub/devops-self-service-centric-pipeline-security-and-guardrails-b3f1252c3c42?sk=9e0b7aac66f8041e1ec72cce754f08cb)

+   [以 DevOps 自助服务为中心的 GitHub Actions 工作流程编排](https://betterprogramming.pub/devops-self-service-centric-github-actions-workflow-orchestration-81f0c0229bc1?sk=3fe229b3c508d56cc731f2498f37fc13)

+   [以 DevOps 自助服务为中心的 Terraform 项目结构](https://betterprogramming.pub/devops-self-service-centric-terraform-project-structure-d3421862ce86?sk=72875d218fece6895b29081ab7e3d8fe)

+   [DevOps 自助服务管道架构及其 3-2-1 规则](https://betterprogramming.pub/devops-self-service-pipeline-architecture-and-its-3-2-1-rule-517dc0bbcb4a?sk=af3bed0e7bb7e111893fadc5f1bfc74f)

+   [Infracost + Terraform + GitHub Actions = 自动化云成本管理](https://betterprogramming.pub/infracost-terraform-github-actions-automate-cloud-cost-management-a62b329f2834?sk=495131c5831bc9276369150da5f3bc2c)
