# 数据工程基础设施指南

> 原文：[`towardsdatascience.com/a-guide-to-data-engineering-infrastructure-cb074e0d3f99`](https://towardsdatascience.com/a-guide-to-data-engineering-infrastructure-cb074e0d3f99)

现代数据堆栈由各种工具和框架组成，用于处理数据。通常，它将是一个庞大的不同云资源的集合，旨在转换数据并将其带到我们可以生成数据洞察的状态。管理这些众多的数据处理资源并非易事，可能会显得令人望而生畏。好消息是，数据工程师发明了一种名为**基础设施即代码**的解决方案。所以本质上，这是一种编码，帮助我们部署、配置和管理我们可能在数据管道中需要的所有资源。在这个故事中，我想讨论旨在简化资源配置和数据管道部署的流行技术和现有框架。我记得在我数据生涯的初期，我是通过使用网络用户界面来部署数据资源的，即存储桶、安全角色等。那些日子已经过去了，但我仍然记得当我得知可以使用模板和代码以编程方式完成时，那种喜悦和快乐。

* * *

### 现代数据堆栈

那会是什么——现代数据堆栈（MDS）？专门用于组织、存储和处理数据的那些技术，将构成现代数据堆栈[1]。这正是塑造现代和成功数据平台的东西。我记得我在之前的某个故事中提出了这个讨论。

> [**数据平台架构类型**](https://towardsdatascience.com/data-platform-architecture-types-f255ac6e0b7)

简化的数据平台蓝图通常看起来是这样的：

![简化的数据平台蓝图。图片由作者提供。](img/886cbdf546f91fbfbb91041f99848c82.png)

简化的数据平台蓝图。图片由作者提供。

它通常包含数十个不同的数据源和云平台资源来处理它们。

根据业务和功能需求、用户技能集等因素，可能会有不同的数据平台架构类型，但总的来说，基础设施设计会分为几个数据处理层，定义每个阶段的资源：

1.  外部和内部数据源 - API（CRM 系统、会计软件等）、关系型数据库（MySQL、Postgres）、云存储以及我们可能希望创建的其他许多资源。

1.  提取 - 一些将执行数据提取工作的服务，例如云函数、计算实例、数据库迁移服务和变更数据捕获（CDC）系统等。

1.  转换和加载 – 能够实际转换我们的数据、处理不同文件格式并编排数据导入到数据仓库解决方案（DWH）或数据湖的 ELT / ETL 服务。它实际上可以是任何能够执行高效数据操作的东西，例如在 Databricks 中构建的 PySpark 应用程序或 AWS Glue 服务。它也可以是一个由消息队列事件（Rabbit、SQS、Pub/Sub、Kafka 等）触发的微小云函数。

1.  存储 – 这完全取决于我们的数据管道设计模式 [2]，可以是数据湖、DWH 或 OLAP 数据库。它通常会执行存储功能，即数据文件的下载数据区域，并成为许多其他管道的代理阶段。

> [**数据管道设计模式**](https://towardsdatascience.com/data-pipeline-design-patterns-100afa4b93e3)

个人来说，我永远不会考虑存储作为我的数据管道的起点，因为它本身并不生成数据，但许多工程师这样做。

> 有时，当我们无法访问输出数据到这个存储的原数据源时，这样做是有意义的。

1.  数据治理 – 有时将数据仓库解决方案（DWH）置于单独的数据处理阶段是有用的。确实，数据管理、基于角色的访问控制和强大的数据治理功能 – 所有这些使得这些工具在现代数据堆栈中非常实用 [3]。我在这里讨论了它：

> [**现代数据仓库**](https://towardsdatascience.com/modern-data-warehousing-2b1b0486ce4a)

使用 SQL 查询数据统一了团队间的分析。确实，数据领域的许多人并不擅长编码，因此他们无法在具有各种数据类型（半结构化、非结构化）的数据湖中进行有效的数据操作。

> 并不是秘密，一些数据分析师可能会在处理 JSON 格式时遇到困难。

现在想象一下，我们在数据湖中有各种数据格式 – AVRO、Parquet、ORC [4] 以及非结构化的图像和文本。

> [**大数据文件格式，解释**](https://towardsdatascience.com/big-data-file-formats-explained-275876dc1fc9)

1.  编排 – 我们需要某种东西来编排所有这些混乱。有时将数据管道编排器移动到单独的阶段或堆栈可能是个好主意。通常，它位于我的“转换和加载”中，但我知道许多公司这样做。当我们有大量数据管道时，这完全合理。我之前关于此类编排服务的一个教程可以在这里找到 [5]：

> [**数据管道编排**](https://towardsdatascience.com/data-pipeline-orchestration-9887e1b5eb7a)

1.  商业智能（BI）和报告 – 这是从数据中获取价值的方式。我们都喜欢看起来很棒的报告和仪表板，这些是 BI 开发者为我们创建的。市场上有很多工具 – Looker、Mode、Sisense 等。它们将构成一个现代 BI 堆栈。一个大致的、具有主要功能的列表可以在这里找到：

**Looker 数据工作室（Google Looker Studio**）

**关键特性：**

+   前称为 Google Data Studio 的免费版本。这是一个具有基于社区支持的优秀 BI 免费工具。

+   丰富的小部件和图表集合

+   基于社区的丰富数据连接器集合

+   免费电子邮件调度和发送。完美地将报告渲染到电子邮件中。

+   免费的数据治理特性

+   由于它是一个免费的社区工具，它的 API 有点未开发

**Looker**（付费版本）

**关键特性：**

+   强大的数据建模特性和自助服务功能。非常适合中型和大公司。

+   API 功能

**Tableau**

**关键特性：**

+   优秀的视觉效果

+   合理的定价

+   专利的 VizQL 引擎驱动其直观的分析体验

+   与许多数据源连接，例如 HADOOP、SAP 和 DB 技术，提高数据分析质量。

+   与 Slack、Salesforce 等许多其他工具的集成。

**AWS Quicksight**

**关键特性：**

+   定制的电子邮件报告

+   无服务器且易于管理

+   强大的 API

+   无服务器自动扩展

+   按使用付费定价

**Power BI**

**关键特性：**

+   Excel 集成

+   强大的数据摄取和连接能力

+   从 Excel 数据轻松创建共享仪表板

+   一系列视觉和图形资源随时可用

**Sisense**（前 Periscope）

Sisense 是一个端到端的数据分析平台，它通过可嵌入和可扩展的架构使客户和员工都能轻松进行数据发现和分析。

**关键特性：**

+   几乎为每个主要服务和数据源提供数据连接器

+   为非技术用户提供无代码体验，尽管该平台也支持 Python、R 和 SQL

+   Git 集成和自定义数据集

+   由于基于按许可证/用户付费的模式，可能有点贵

+   一些功能仍在建设中，例如报告电子邮件发送和报告渲染

**ThoughtSpot**

**关键特性：**

+   查询的自然语言

**Mode**

**关键特性：**

+   仪表板的 CSS 设计

+   协作功能，允许在承诺高级计划之前快速原型设计

+   支持笔记本

+   支持 Git

**Metabase**

**关键特性：**

+   非常适合初学者且非常灵活

+   有 Docker 镜像，因此我们可以立即运行它

+   自助式分析

**Redash**

**关键特性：**

+   API

+   使用自然语法编写查询并探索模式

+   将查询结果用作数据源以连接不同的数据库

### 部署数据管道

这将是许多公司的传统数据流或数据平台设计。挑战在于如何部署数据管道以及如何管理与之相关的所有资源。例如，我们可能被要求在生产环境和预生产环境中部署机器学习管道。那么我们如何管理它将使用的所有资源呢？这并不是一个简单的任务，但一旦通过**基础设施即代码**管理，我们的代码就更加可扩展且易于维护。我之前在这里发布了一个教程[6]：

> [**使用 AWS Step Functions 编排机器学习管道**](https://pub.towardsai.net/orchestrate-machine-learning-pipelines-with-aws-step-functions-d8216a899bd5)

我认为这是一个很好的例子，说明了维护我们的数据管道代码库可能有多困难。因此，代码的复杂性是主要因素之一。

> 我们的数据管道需要以这种方式设计，以便在不同环境中易于测试、部署和维护。

现在想象一下我们的数据量迅速增长的情景。这可能是因为我们的应用程序成功或其他任何原因，但我们的数据管道必须为此做好准备。换句话说，当需要时，我们希望轻松地为它们配置所需资源。

> 因此，我们基础设施的可扩展性是另一个挑战因素。

另一个促使我开始使用基础设施即代码进行部署的原因是，它提高了我的数据管道的监控和可见性。我还记得在大学时（非常久远的时候）刚开始我的职业生涯旅程。我主要使用 shell 脚本在 EC2 实例上部署 AWS Lambda 和调度应用程序。

> 识别数据管道故障极其困难。

不论是 CloudFormation 还是 Terraform，基础设施即代码都有助于解决这个问题。考虑以下 yaml 模板片段。它通过电子邮件创建数据管道警报和通知的资源：

```py
# stack.yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: AWS S3 data lake stack with Lambda.
Parameters:
 ...
 Email:
   Type: String
   Description: Email address to notify when Lambda has triggered an alarm
   Default: [[email protected]](/cdn-cgi/l/email-protection)

Resources:
   ...
   ...
   ...
 AlarmNotificationTopic:
   Type: AWS::SNS::Topic
   Properties:
     Subscription:
     - Endpoint:
         Ref: Email
       Protocol: email
 PipelineManagerLambdaLogGroup:
   DeletionPolicy: Retain
   Type: AWS::Logs::LogGroup
   Properties:
     RetentionInDays: 7
     LogGroupName: /aws/lambda/pipeline-manager
 PipelineManagerLambdaERRORMetricFilter:
   Type: 'AWS::Logs::MetricFilter'
   DependsOn: PipelineManagerLambdaLogGroup
   Properties:
     LogGroupName: /aws/lambda/pipeline-manager
     FilterPattern: ?ERROR ?Error ?error
     MetricTransformations:
       - MetricValue: '1'
         MetricNamespace: pipeline-manager # !Ref ServiceName
         MetricName: ERRORCount
  PipelineManagerLambdaERRORMetricAlarm:
   Type: 'AWS::CloudWatch::Alarm'
   DependsOn: PipelineManagerLambdaERRORMetricFilter
   Properties:
     AlarmDescription: Trigger the alarm when ERROR greater than 5 for 5 consecutive minutes.
     Namespace: pipeline-manager # !Ref ServiceName
     MetricName: ERRORCount
     Statistic: Sum
     Period: '60'
     EvaluationPeriods: '5'
     ComparisonOperator: GreaterThanThreshold
     Threshold: '0'
     AlarmActions:
       - !Ref AlarmNotificationTopic
```

向基础设施即代码转变的一些其他明显原因可能包括缺乏版本控制、漫长的开发周期，以及使我们的数据管道在其他环境和账户中更容易复制。

事实上，我每天部署的大多数数据服务都是数据密集型的，需要得到适当的测试。代码复杂，开发需要时间。

> 我们无法承受在部署或检测数据管道中潜在问题上的任何延迟。

**集成测试**是我们不使用基础设施即代码时极其复杂的事情。当我们有一个模块或库可以本地启动一些服务时，这很棒，但面对许多云供应商，这是不可能的。因此，我们需要创建一个额外的环境来运行测试。我们可以将其视为沙盒。一个很好的例子是当我们拉取带有 MySQL 实例的 Docker 镜像并在本地运行以执行集成测试的情景。现在考虑相同的情景，但当我们有 Snowflake 作为数据源时。在这种情况下，我们没有这样的奢侈。

我记得我几年前就停止使用 UI 工具部署我的数据管道了。基本上，因为当我需要复制数据管道时，它让我的生活变成了噩梦。简单的复制练习变得极其困难。无论云服务提供商是哪个。我主要与 AWS 和 GCP 合作。

> Git，git，还有更多的 git

版本控制是数据管道开发中的必备条件。它消除了任何潜在的人为错误，可以在持续集成（CI）管道中轻松地进行单元测试 [7]，并使得回滚和更改变得容易。

> [**数据平台持续集成和部署**](https://towardsdatascience.com/continuous-integration-and-deployment-for-data-platforms-817bf1b6bed1)

所有这些原因让我成为了现代基础设施即代码框架的忠实粉丝，如 AWS 的 CloudFormation 和 HashiCorp 的 Terraform。后者是平台无关的，并且由于它强大的调试和验证功能，是我个人的最爱。

### 主要基础设施即代码工具

到本文写作之时，市场上主要有两种基础设施代码工具。AWS CloudFormation 和 Terraform 都有助于提高数据工程体验，并使我们在不同环境中创建的数据管道资源易于维护和重现。

> 所有数据管道都应该用代码编写

这两个工具都旨在为我们创建的任何现代数据堆栈资源提供可持续的变更管理。我们可以部署任何东西——新用户、凭证、服务账户密钥、基于安全的角色和政策、云存储桶、数据交付流和 RDS 实例。基本上，云服务提供商列表中的所有基础设施资源都可以使用基础设施即代码创建。

在现实场景中设计数据密集型应用是一个复杂任务。CloudFormation 和 Terraform 都通过模块化方法使重现管道资源变得更加容易。在 CloudFormation 的情况下，这将是基于堆栈的方法，但理念是相同的——简化数据管道所需资源的部署，并使其对每个环境更加声明式。

想象我们有一个典型的数据管道，它由一个 AWS S3 存储桶和一个 Lambda 函数组成，当新的数据文件落在数据湖的简化版本中时，需要调用该 Lambda 函数。使用 Terraform，我们可以描述这些资源并在任何平台上部署它们：

```py
# terraform/module/lambda/lambda.tf
resource "aws_lambda_function" "api_connector" {
  function_name = "some-api-connector-dev"

  s3_bucket = aws_s3_bucket.lambda_bucket.id
  s3_key    = aws_s3_object.lambda_api_connector.key

  runtime = "python3.9"
  handler = "app.lambda_handler"

  source_code_hash = data.archive_file.lambda_api_connector.output_base64sha256

  role = aws_iam_role.lambda_exec.arn
}
```

我们需要的 Lambda 资源，包括 S3 存储桶和访问权限，可以这样描述：

```py
# terraform/module/lambda/resources.tf
resource "random_pet" "lambda_bucket_name" {
  prefix = "api-connector-functions"
  length = 4
}

resource "aws_s3_bucket" "lambda_bucket" {
  bucket = random_pet.lambda_bucket_name.id
}

resource "aws_s3_bucket_ownership_controls" "lambda_bucket" {
  bucket = aws_s3_bucket.lambda_bucket.id
  rule {
    object_ownership = "BucketOwnerPreferred"
  }
}

resource "aws_s3_bucket_acl" "lambda_bucket" {
  depends_on = [aws_s3_bucket_ownership_controls.lambda_bucket]

  bucket = aws_s3_bucket.lambda_bucket.id
  acl    = "private"
}

data "archive_file" "lambda_api_connector" {
  type = "zip"

  source_dir  = "./../../api-connector"
  output_path = "./../../api-connector.zip"
}

resource "aws_s3_object" "lambda_api_connector" {
  bucket = aws_s3_bucket.lambda_bucket.id

  key    = "api-connector.zip"
  source = data.archive_file.lambda_api_connector.output_path

  etag = filemd5(data.archive_file.lambda_api_connector.output_path)
}

resource "aws_cloudwatch_log_group" "api_connector" {
  name = "/aws/lambda/${aws_lambda_function.api_connector.function_name}"

  retention_in_days = 30
}

resource "aws_iam_role" "lambda_exec" {
  name = "api_connector_lambda_role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Sid    = ""
      Principal = {
        Service = "lambda.amazonaws.com"
      }
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "lambda_policy" {
  role       = aws_iam_role.lambda_exec.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}
```

我们的堆栈文件夹将看起来像这样：

```py
.
├── api-connector
│   └── app.py
├── api-connector.zip
├── terraform
│   ├── environment
│   │   └── dev
│   │       ├── backend.tf
│   │       ├── main.tf
│   │       ├── provider.tf
│   │       ├── variables.tf
│   │       └── versions.tf
│   └── module
│       └── lambda
│               ├── lambda.tf
│               ├── resources.tf
│               └── variables.tf
└── variables 
```

所以当我们简单地在命令行中运行 `terraform apply`（dev 文件夹）时，它将部署我们 `dev` 环境所需的所有资源，即名为 **api-connector-dev** 的 AWS Lambda 以及所有相关资源。

`terraform plan` 命令实际上将在命令行中显示将要部署的资源：

```py
Terraform will perform the following actions:

  # module.deployer_v1.aws_lambda_function.api_connector will be updated in-place
  ~ resource "aws_lambda_function" "api_connector" {
        id                             = "api-connector-dev"
      ~ last_modified                  = "2024-01-16T18:38:15.000+0000" -> (known after apply)
      ~ source_code_hash               = "Cys2bJUS5pa5poXdSkhIYEbrTxOAQJ3T/GOz/w4r2nM=" -> "LwQBYsLFStFSpm7JdDpoUhHV+7keulZklauMe/csOPk="
        tags                           = {}
        # (21 unchanged attributes hidden)

        # (2 unchanged blocks hidden)
    }

  # module.deployer_v1.aws_s3_object.lambda_api_connector will be updated in-place
  ~ resource "aws_s3_object" "lambda_api_connector" {
      ~ etag                   = "229e2cd7806bcbe3dbea54410b1461e2" -> "2469717ac466f9d8dc83e1e0e0846d45"
        id                     = "api-connector.zip"
        tags                   = {}
      + version_id             = (known after apply)
        # (10 unchanged attributes hidden)
    }

Plan: 0 to add, 2 to change, 0 to destroy.
```

以类似的方式，我们可以为我们的数据湖创建一个 S3 存储桶，并将 CloudWatch 事件通知到 SQS 主题，以在任意的 s3:ObjCreated 事件上调用 AWS Lambda。

> 好事是 Terraform 是平台无关的，可以在任何云平台上使用。

这与专为 AWS 设计的 CloudFormation 的主要区别在于。

> Terraform 和 CloudFormation 之间的区别是什么？

简而言之，Terraform 是一个开源工具，它简化了不同云供应商环境中的资源提供，而 AWS CloudFormation 仅设计用于 AWS 资源。

我真的很喜欢`terraform plan`命令，它有助于调试我的数据平台资源栈。

在我的经验中，Terraform 具有更先进的动态功能和函数，这使得它在数据工程中使用起来更加方便。例如，在 Terraform 中，我们可以使用**count**和**for_each**来动态创建多个资源，这对我来说非常有用。

**AWS CloudFormation**有一些固有的函数，例如[Fn::Split](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference-split.html)等，这非常好。然而，与 Terraform 的字符串、数字、集合、日期和时间、加密和哈希、文件系统、IP 网络、编码和类型转换函数列表相比，它看起来有点有限。

> 最终这取决于你的开发栈，但这两个工具在数据工程方面都非常出色。

### 结论

开发数据密集型应用不是一项简单任务。它需要精确且可重复的资源提供。现代数据堆栈包含大量这样的资源。数据工程师在不同环境中部署数据管道，以在它们上线之前测试 ETL 流程。我每天设计和部署数据管道，基础设施即代码使我的部署声明性且易于维护。我知道哪些资源属于我的应用程序或特定的数据管道。像 Terraform 和 CloudFormation 这样的工具，与无代码工具部署的资源相比，使得变更管理变得不那么困难。它大大提高了可见性和监控，并有助于早期识别潜在的数据问题。如果你正处于职业生涯的起点，并考虑数据工程，那么基础设施即代码绝对是一项值得学习的技能。这是一项非常有用的技能，对你的简历来说非常加分。如果你是一位经验丰富的数据工程师，了解你对现代数据平台设计、资源提供以及你使用的工具的看法将非常棒。您的反馈将非常受重视。

希望您觉得这篇文章有用。感谢阅读！

### 推荐阅读：

[1] [`towardsdatascience.com/data-platform-architecture-types-f255ac6e0b7`](https://towardsdatascience.com/data-platform-architecture-types-f255ac6e0b7)

[2] [`towardsdatascience.com/data-pipeline-design-patterns-100afa4b93e3`](https://towardsdatascience.com/data-pipeline-design-patterns-100afa4b93e3)

[3] [`towardsdatascience.com/modern-data-warehousing-2b1b0486ce4a`](https://towardsdatascience.com/modern-data-warehousing-2b1b0486ce4a)

[4] [`towardsdatascience.com/big-data-file-formats-explained-275876dc1fc9`](https://towardsdatascience.com/big-data-file-formats-explained-275876dc1fc9)

[5] [`towardsdatascience.com/data-pipeline-orchestration-9887e1b5eb7a`](https://towardsdatascience.com/data-pipeline-orchestration-9887e1b5eb7a)

[6] [`pub.towardsai.net/orchestrate-machine-learning-pipelines-with-aws-step-functions-d8216a899bd5`](https://pub.towardsai.net/orchestrate-machine-learning-pipelines-with-aws-step-functions-d8216a899bd5)

[7] [`developer.hashicorp.com/terraform/language/functions`](https://developer.hashicorp.com/terraform/language/functions)
