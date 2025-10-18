# 自动化你的容器化模型部署

> 原文：[`towardsdatascience.com/automating-your-containerised-model-deployments-75a080922c5b`](https://towardsdatascience.com/automating-your-containerised-model-deployments-75a080922c5b)

![我们将在这篇文章中涉及“服务基础设施”和“流程管理”的部分。图片改编自 Sculley 等人（2015）[1]中的图 1](../Images/c4b10997df06c502d617dfbb85bcb874.png)

我们将在这篇文章中涉及“服务基础设施”和“流程管理”的部分。图片改编自 Sculley 等人（2015）[1]*。

MLOps，或机器学习操作，是一个包含设置、自动化和监控任务、流程和基础设施的复杂术语。在 2015 年早期，谷歌发表的一篇论文，在这个词被提出之前，很好地描述了这一点，其中 ML 代码仅占整体实际机器学习系统的一小部分[1]。

在这篇文章中，我将分享 MLOps 的一个组成部分，它展示了将容器化工作负载或模型部署到服务基础设施中的过程，考虑到自动化、安全和反馈循环。

你可以选择许多不同的平台和软件进行部署，我将展示其中之一。虽然这里使用的 AWS、Terraform、GitLab 和 Ansible 在现实世界中得到了广泛应用，但它们都有流行的替代品。然而，方法和流程是通用的，也可能为在其他平台上的实施提供见解。

## 内容

架构概述 创建 Ansible Playbook 配置云资源 构建 GitLab-CI 流水线

*虽然我会尝试提供背景和细节，但如果你已经对 AWS、Ansible、Terraform 和 Gitlab-CI 有基本的了解，那将大有裨益。此外，还假设你已经知道 Docker、docker-compose 以及如何构建模型 API*。

## 架构概述

![我们想要实现的高级图示。（图片由作者提供）](img/e4f94aeeff674c06f7daa3c210d86adf.png)

我们想要实现的高级图示。（图片由作者提供）

从高层次来看，这是一个简单的任务，它由三个组件组成。首先，持续集成和持续部署（CICD）平台将构建模型 API 的镜像并将其推送到容器注册库。其次，它将指示服务器从注册库中拉取镜像并部署容器 API。最后，在任务完成后，将检索作业的状态。

这个教程的精确步骤更为复杂。下面是一个序列图，显示了各种资源之间的通信流程。

![显示 GitLab-CI 与各种 AWS 资源通信的序列图。（图片由作者提供）](img/c6c60ca7cdba19d2808d0f1f842e5e82.png)

显示 GitLab-CI 与各种 AWS 资源通信的序列图。（图片由作者提供）

1.  **GitLab-CI** 是我将要使用的持续集成/持续部署（CICD）平台。它是一个流行的、成熟的 Git 仓库和 DevSecOps 平台。

1.  第一个 CICD 作业是构建 Docker 镜像并将其推送到 AWS **弹性容器注册库**（ECR）。

1.  部署的第二个 CICD 作业涉及更复杂的步骤序列。虽然我们可以通过 SSH 直接与服务器通信，但这存在严重的安全复杂性。想象一下恶意方获得访问权限的情况。相反，我们可以使用 AWS 中的一个中介服务，称为 AWS **系统管理器**（SSM）中的 **运行命令**。这允许我们在指定的主机服务器上安全地运行命令。在某种程度上，SSM 运行命令就像一个传统的堡垒主机或跳转主机，但使用起来更简单，无需维护。

1.  在这个示例中，SSM 将从 **S3 存储桶**（存储服务器）下载一个 **Ansible 脚本**。这个脚本包含了所有从 ECR 拉取镜像并将其作为容器部署的指令。

1.  作业完成后，日志存储在 AWS 的日志服务 **Cloudwatch 日志组**中。

1.  会持续发送 AWS 命令来轮询 SSM 运行命令作业的状态。如果检测到作业以失败完成，它将从 Cloudwatch 抓取日志并在 Gitlab-CI 作业控制台中打印出来，以便可以轻松调试。

* * *

## 创建 Ansible 脚本

Ansible 是最受欢迎的三种配置管理工具之一，其他两种是 Chef 和 Puppet。它是一个用 Python 开发的开源工具。可以通过 Ansible 发送指令到实例执行，通过将脚本放置在 **Ansible 脚本** 中来实现，Ansible 脚本是一组用 YAML 文件编写的指令。

```py
---
- hosts: all
  become: true

vars:
    home_dir: /home/ubuntu

  tasks:
  - name: login ECR
    shell: |
      AWS_ACCOUNT=$(curl -s http://169.254.169.254/latest/dynamic/instance-identity/document | jq -r .accountId)
      AWS_REGION=$(curl -s http://169.254.169.254/latest/meta-data/placement/region)
      aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin ${AWS_ACCOUNT}.dkr.ecr.${AWS_REGION}.amazonaws.com
    when: ansible_os_family == "Debian"

  - name: download docker-compose
    command: aws s3 cp s3://{{COMPOSE_PATH}}/docker-compose.yml {{home_dir}}/docker-compose.yml
  - name: prune docker
    command: docker system prune -f
  - name: pull docker images
    command: docker compose -f {{home_dir}}/docker-compose.yml pull
  - name: deploy docker images
    command: docker compose -f {{home_dir}}/docker-compose.yml up -d --remove-orphans
```

上述脚本包含以下指令。

+   定义 `home_dir` 变量到 Ubuntu 的默认路径。

+   通知 Docker 登录到 ECR。这包括额外的两行代码来获取 AWS 区域和账户编号，这些默认包含在实例的元数据中，并用作登录 ECR 的信息的一部分。

+   然后，它将下载名为 `COMPOSE_PATH` 的 `docker-compose.yml` 文件，该变量名将在稍后的运行命令中输入。

+   最后三个命令是删除（修剪）任何过时的镜像、容器和存储以节省空间，从 ECR 拉取镜像，然后从镜像启动模型容器。

* * *

## 配置云资源

设置整个基础设施以支持机器学习工作负载并非易事，需要超过一篇文章来解释所有的工作组件。

然而，我已经提供了一个 [Terraform](https://www.terraform.io) 仓库来配置所有必要的资源 [2]。Terraform 是目前最主导的基础设施即代码（IaC）工具，因为它免费、云无关且易于使用。几个简单的命令，你就可以让一切运行起来！

```py
# add your AWS credentials for terraform to use
aws configure

# initialise the terraform scripts
terraform init
# verify and deploy the infrastructure
terraform apply
```

![支持所述部署过程的 AWS 基础设施。（作者图片）](img/ad36c868c9b62bfaca7f726072b8ec3d.png)

支持所述部署过程的 AWS 基础设施。（作者图片）

在配置完成后，你应该拥有如上所示的架构。这包括以下内容：

+   **资源** – EC2 实例、ECR 仓库、S3 存储桶和 CloudWatch 日志组

+   **权限** – 即实例配置文件，允许实例访问各种资源

+   **安装** – 一个包含所需 docker、ansible 和 AWS CLI 安装脚本的用户数据 [3]，将在实例创建时安装

+   **S3 对象** – 即一个示例 `docker-compose.yml` 文件，它拉取了一个使用 Flask 构建的虚拟模型服务器 API，以及一个包含部署指令的 Ansible Playbook。

你还需要创建一个 AWS IAM 用户，并为 GitLab-CI 创建一个访问密钥。你可能想使用存储在 `user/policy.json` 仓库中的策略。

![获取 AWS 访问密钥以供 CI 流水线后续使用。（作者截图）](img/463158e272136005ce3540714d5b7754.png)

获取 AWS 访问密钥以供 CI 流水线后续使用。（作者截图）

* * *

## 构建 GitLab-CI 流水线

### 保存全局变量和密钥

在创建你的 AWS 用户并获取其访问密钥后，将它们保存到你的 GitLab 仓库中。

![将你的 AWS 凭据添加到 GitLab 的 CI 变量中（作者截图）](img/cde43d4778ff02fa0281c1a412dc3942.png)

将你的 AWS 凭据添加到 GitLab 的 CI 变量中（作者截图）

它们位于 *设置*，*CI/CD*，*变量* 下，并点击 *添加变量* 按钮。记住，对于密钥，点击勾选 *掩码* 选项非常重要，这样它们将在你的 CI 控制台日志中掩码，以防止泄露。这里还存储了两个其他变量，包括你的 AWS 账号和你的 AWS 服务所在区域。

### 构建流水线

使用存储在仓库根目录下的名为 `.gitlab-ci.yml` 的 YAML 文件构建 GitLab 流水线。

```py
stages:
  - build
  - deploy

build-image:
  stage: build
  image: registry.gitlab.com/gitlab-org/cloud-deploy/aws-base:latest
  variables:
    TAG: "latest"
    IMAGE: "ecr-ml-inference"
  before_script:
    - REGISTRY=${AWS_ACCOUNT}.dkr.ecr.${AWS_DEFAULT_REGION}.amazonaws.com
    - aws ecr get-login-password --region $AWS_DEFAULT_REGION | docker login --username AWS --password-stdin $REGISTRY
  script:
    - docker build -t ${REGISTRY}/${IMAGE}:${TAG} .
    - docker push ${REGISTRY}/${IMAGE}:${TAG}
```

如前所述，此流水线中有两个作业。第一个是将我们的镜像构建并推送到 ECR。它可以简单地使用上面的脚本构建，如所示。请注意，这里使用的是 GitLab 托管的默认 AWS docker 镜像，该镜像已安装了 AWS CLI 工具。

第二个是将 SSM 运行命令发送以部署模型。这由几个 AWS 命令组成。

![展示如何使用 AWS 命令进行部署的流程图。（作者创建）](img/7f6022408d7e98591601c6222e4501dc.png)

流程图展示了如何使用 AWS 命令进行部署。（作者创建）

如上图流程图所示，我们首先通过使用 `aws ec2 describe-instances` 查询实例名称来获取实例唯一 ID。这很重要，因为实例名称可能会保持不变，而由于需要在项目范围内应用更改，ID 可能会因需要删除特定实例而更改。

接下来，我们将使用 `aws ssm send-command` 将 SSM 运行命令发送到系统管理器，指示实例下载 Ansible Playbook 并触发部署。运行命令的唯一 ID 将在此处捕获。

使用 ID，我们可以使用 `aws ssm get-command-invocation` 持续每 X 秒轮询状态，直到我们获得一个，除非超时。如果作业状态以失败完成，则使用 `aws logs get-logs-events` 来抓取保存在 CloudWatch 中的失败日志。

```py
 deploy-ec2:
  stage: deploy
  image: registry.gitlab.com/gitlab-org/cloud-deploy/aws-base:latest
  variables:
    INSTALL_DEP: "False"
    PLAYBOOK: "deployment"
    INSTANCE_NAME: "model-server"
    AWS_S3_BUCKET: "s3://s3-autodeploy-storage"
    AWS_CLOUDWATCH: "/aws/ssm/runcommand/logs"
  script:
    # get instance ID
    - echo "[INFO] Getting INSTANCE_ID from tags"
    - INSTANCE_ID=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=${INSTANCE_NAME}" "Name=instance-state-name,Values=pending,running,stopping,stopped" --query "Reservations[*].Instances[*].InstanceId" --output text)
    # send SSM run command to deploy
    # ------------------------------
    - COMPOSE_PATH=$AWS_S3_BUCKET
    - |
      result=`aws ssm send-command 
              --document-name "AWS-ApplyAnsiblePlaybooks" 
              --document-version "1" 
              --targets '[{"Key":"InstanceIds","Values":["'${INSTANCE_ID}'"]}]' 
              --parameters '{"SourceType":["S3"],"SourceInfo":["{"path": "https://'${AWS_S3_BUCKET}'.s3.'${AWS_DEFAULT_REGION}'.amazonaws.com/'${PLAYBOOK}'.yml"}"],"InstallDependencies":["'${INSTALL_DEP}'"],"PlaybookFile":["'${PLAYBOOK}'.yml"],"ExtraVariables":["COMPOSE_PATH='${COMPOSE_PATH}'"],"Check":["False"],"Verbose":["-v"],"TimeoutSeconds":["3600"]}' 
              --timeout-seconds 600 
              --max-concurrency "50" 
              --max-errors "0" 
              --cloud-watch-output-config '{"CloudWatchOutputEnabled":true,"CloudWatchLogGroupName":"'${AWS_CLOUDWATCH}'"}'`
    - id=$(echo $result | jq -r .Command.CommandId)
    # poll status, 15mins (90 * 10sec) timeout
    # refer to status types here: https://docs.aws.amazon.com/systems-manager/latest/userguide/monitor-commands.html
    # ------------------------------
    - |
      count=90
      for i in $(seq $count); do
        checkstatus=`aws ssm get-command-invocation --command-id $id --instance-id $INSTANCE_ID`;
        getstatus=$(echo $checkstatus | jq -r .StatusDetails);
        if [[ $getstatus == "Pending" ]]; then
          echo "[INFO] pending... please wait"
          sleep 10
        elif [[ $getstatus == "InProgress" ]]; then
          echo "[INFO] in progress... please wait"
          sleep 10
        elif [[ $getstatus == "Success" ]]; then
          echo "[INFO] Success! Images deployed to EC2"
          break
        elif [[ $getstatus == "Failed" ]]; then
     # retrieve logs from cloudwatch if deployment fails
     # ------------------------------
          getloggroup=$(echo $checkstatus | jq -r .CloudWatchOutputConfig.CloudWatchLogGroupName)
          aws logs get-log-events 
              --log-group-name $getloggroup 
              --log-stream-name "$id/$INSTANCE_ID/runShellScript/stdout" 
              --query events[*].message 
              --output text
          echo "[ERROR] deployment failed, please check SSM logs above"
          exit 1
        fi;
      done;
    - echo "[INFO] Final Status:" $getstatus
    - |
      if [[ $getstatus == "InProgress" ]]; then
          echo "[ERROR] Timeout, consider increase checktime"
          exit 1;
      fi;
```

以脚本形式，它在上文中被翻译为另一个 GitLab-CI 作业。如果您参考早期图表将其分解，它应该会一目了然。

![GitLab-CI 控制台日志。（作者截图）](img/250e4d492b36581cf81bd0deebaa7f0e.png)

GitLab-CI 控制台日志。（作者截图）

如果一切顺利，您应该在 GitLab-CI 作业的控制台日志中看到上述内容。

## 摘要

我已经展示了如何使用 GitLab、AWS、Terraform 和 Ansible 等各种流行技术为您的容器化机器学习工作负载设置部署管道。

虽然这项工作通常由 MLOps 或 DevOps 工程师执行，但对于数据科学家来说，了解整体机器学习框架和流程也有助于团队顺畅合作。

对于那些在这些平台和工具方面经验不多的人来说，理解和实施需要一些耐心和时间。然而，这无疑将为您提供一个洞察，了解如何自己完成这些工作。一旦您弄清楚，这些过程和脚本可以模板化并重复使用。

## 参考文献

+   [1] Sculley D. 等人. (2015) 机器学习系统中的隐藏技术债务. *神经信息处理系统进展*.

+   [2] 本文中所述基础设施的 Terraform 存储库。[链接](https://github.com/mapattacker/Terraform-Auto-Deploy/tree/master)

+   [3] 我之前关于设置用户数据的文章。[链接](https://medium.com/towards-data-science/structuring-your-cloud-instances-startup-scripts-2ce981825b8d)
