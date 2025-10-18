# AWS Step Functions 完全指南

> 原文：[`towardsdatascience.com/a-complete-guide-to-master-step-functions-on-aws-e78c528efc64`](https://towardsdatascience.com/a-complete-guide-to-master-step-functions-on-aws-e78c528efc64)

## 动机

在行业中，构建和维护复杂系统仍然是一个常见的挑战，尤其是在使用云基础设施的情况下。

幸运的是，已经开发出各种工具，如**`AWS Step Functions`**，以简化这些工作流的编排，无论其复杂程度如何。

本文提供了从设置云账户到实现真实场景的逐步指南来使用 Step Functions。

## 什么是 AWS Step Functions？

AWS Step Functions 是一种无服务器编排服务，主要目的是创建可视工作流程。它使 AWS Lambda 函数和其他 AWS 资源的无缝协调成为可能。

Step functions 可以与 Amazon EC2、Amazon ECS、本地服务器、Amazon API Gateway 和 Amazon SQS 队列等集成。AWS Step Functions 的这种多功能性使其适用于广泛的用途。

## AWS Step Functions 入门

本节的目标是提供 AWS Step Functions 入门的步骤，从了解构建块到导航 AWS Step Functions 界面。

### Step Functions 的构建块

Step Functions 基于以下块构建：(1) 状态机，以及 (2) 任务，让我们通过一个例子来理解这些概念。

+   **`状态机`**：一个定义事件序列、条件逻辑和任务执行整体流程的工作流程。

+   **`任务`**：它接受输入并生成输出（例如：查询数据库，进行 API 调用）。

让我们考虑一个使用 AWS Step Functions 实现日托注册流程的用例。

在深入了解利用 Step Functions 的过程之前，让我们了解整体步骤：

+   **`收集注册数据`**：这一第一步旨在从家长那里收集注册信息。一旦提交，就会触发 Lambda 函数将信息发送到工作流程中的下一步。

+   **`验证注册数据`**：这一步骤检查家长是否提供了所有必需的信息。如果验证成功，工作流程将进入下一步。否则，将返回给家长一个有意义的错误消息。

+   **`检查可用性`**：检查日托中心的空位。如果有可用性，工作流程将进入下一步。否则，将返回给家长一个有意义的错误消息。

+   **`确认注册`**：这一最终步骤确认注册并发送确认消息给家长，包括有关开始日期和费用的相关信息。

下图展示了这个基础工作流程。它包含一个具有四个主要任务的状态机，这些任务都是不言自明的。

+   `checkInformation`

+   `checkAgeRange`

+   `checkSpotsAvailability`

+   `confirmRegistration`

![使用 AWS Step functions 的日托注册工作流程（图片由作者提供）](img/23f92a34c0ea82c0998f77cbab6fc601.png)

*使用 AWS Step functions 的日托注册工作流程（图片由作者提供）*

## 构建您的第一个 AWS Step Function

现在，让我们深入到技术实现中，从设置先决条件到实现端到端工作流程并部署它。

### 实施步骤函数的先决条件

在深入了解用例的细节之前，让我们首先回顾一下成功实施所需的先决条件：

+   **`AWS 账户`**：需要访问 AWS 服务，可以从 AWS **网站**创建一个。

+   **`了解 JSON`**：需要基本了解 JSON，以便理解 Step Functions 的输入和输出数据格式。

### 导航 AWS Step Functions 界面

在深入了解我们的用例的核心功能之前，让我们通过以下四个步骤熟悉 AWS 账户登录后的 Step Function 界面：

+   在顶部的搜索栏中输入 **“Step Functions”** 关键字。

+   从结果中选择相应的图标。

+   点击“开始”图标以创建第一个步骤函数。

+   最后，由于我们想要创建自己的状态机，请选择“创建自己的”标签页。

![访问 Step Function 界面的四个主要步骤](img/58dc298c72bd873f5089c623d641111d.png)

*访问 Step Function 界面的四个主要步骤*

在第四步之后，我们可以借助“设计”标签开始设计状态机，它包含三个主要功能：“操作”、“流程”和“模式”。

![“设计”标签页的三个主要组件](img/4eda6fb098764fab995e78860ad2057d.png)

*“设计”标签页的三个主要组件*

+   **`操作`**：对应于工作流程中可以执行的单个操作，并且它们对应于特定的 AWS 服务。

+   **`流程`**：表示状态机的执行路径的控制流。我们有“选择”用于分支逻辑，“并行”用于并发执行路径，“映射”用于遍历集合，“传递”作为无操作或状态数据丰富器，“等待”用于时间延迟，“成功”用于成功结束工作流程，以及“失败”由于错误而结束它，这些都是工作流程流程控制的一部分。

+   **`模式`**：预定义的模板，使构建复杂状态机更加容易。

### 创建工作流程

需要四个 Lambda 函数才能成功实现上述日托工作流程。

以下七个步骤突出了创建 Lambda 函数的所有必要步骤，并且对于所有四个函数，过程都是相同的；唯一的不同在于这些函数的内容。

文章的整体代码可在**[GitHub 页面](https://github.com/keitazoumana/aws-step-functions-tutorial)**上找到。尽管代码易于理解，但强烈建议您阅读本文的全部内容以获得更好的学习体验。

![创建 Lambda 函数的 7 个主要步骤](img/363493e665493e2fca3e9b866f3503c2.png)

*创建 Lambda 函数的 7 个主要步骤*

在完成七个步骤后，应该出现以下窗口，显示重要信息，例如：

+   函数的名称

+   它的**[Amazon 资源名称（ARN）](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference-arns.html)**链接，并且

+   实现函数逻辑的集成区域。

![`checkInformation` lambda 函数的详细信息](img/38cb6d21ff5306f475ca369dade57a50.png)

*`checkInformation` lambda 函数的详细信息*

现在，为剩余的三个任务（函数）`checkAgeRange`、`checkSpotsAvailability`和`confirmRegistration`重复相同的流程。

下面给出了一个输入 JSON 的示例。理解它很重要，因为它会影响函数的实现方式。

+   JSON 包含有关要注册的儿童的信息，包括其名、姓和出生日期。

+   它还包括有关父母的信息，儿童将参加日托的星期几，以及任何其他附加信息。

```py
{ 
  "registration_info": { 
 "child": { 
   "firstName": "Mohamed", 
   "lastName": "Diallo", 
   "dateOfBirth": "2016-07-01" 
 }, 
 "parents": { 
   "mother": { 
     "firstName": "Aicha", 
     "lastName": "Cisse", 
     "email": "[[email protected]](/cdn-cgi/l/email-protection)", 
     "phone": "123-456-7890" 
   }, 
   "father": { 
     "firstName": "Ibrahim", 
     "lastName": "Diallo", 
     "email": "[[email protected]](/cdn-cgi/l/email-protection)", 
     "phone": "098-765-4321" 
   } 
 }, 
 "daysOfWeek": [ 
   "Monday", 
   "Tuesday", 
   "Wednesday", 
   "Thursday", 
   "Friday" 
 ], 
 "specialInstructions": "Mohamed has a peanut allergy." 
  } 
} 
```

每个 lambda 函数的描述如下：

![lambda 函数的描述（图片由作者提供）](img/2c3a062e8a6dd1d1ecc81f12ecfffd8c.png)

lambda 函数的描述（图片由作者提供）

每个函数的底层实现如下提供：

+   `checkInformation`函数

```py
 import json 

 def checkInformation(event, context): 
  registration_info = event['registration_info'] 

  required_fields = ['child', 'parents', 'daysOfWeek'] 
  for field in required_fields: 
     if field not in registration_info: 
         return { 
             'statusCode': 400, 
             'body': f'Missing required field: {field}' 
         } 

  return { 
     'statusCode': 200, 
     'body': json.dumps(registration_info) 
  } 
```

+   `checkAgeRange`函数

```py
 import json 
 import datetime 

 def checkAgeRange(event, context): 

 registration_info = json.loads(event['body']) 

 dob = registration_info['child']['dateOfBirth'] 

 today = datetime.date.today() 
 dob_date = datetime.datetime.strptime(dob, '%Y-%m-%d').date() 
 age = today.year - dob_date.year - ((today.month, today.day) &lt; (dob_date.month, dob_date.day)) 

 if age &lt; 2 or age &gt; 5: 
     return { 
         'statusCode': 400, 
         'body': json.dumps('Child is not within the acceptable age range for this daycare.') 
     }

 registration_info['child']['age'] = age 

 return { 
     'statusCode': 200, 
     'body': json.dumps(registration_info) 
 } 
```

+   `checkSpotsAvailability`函数

```py
import json 

def checkSpotsAvailability(event, context): 

 registration_info = json.loads(event['body']) 

 spots_available = 20  # This should be dynamically determined, not hardcoded 

 if spots_available &lt;= 0: 
     return { 
         'statusCode': 400, 
         'body': json.dumps('No spots available in the daycare.') 
     } 

 return { 
     'statusCode': 200, 
     'body': json.dumps(registration_info) 
 } 
```

+   `confirmRegistration`函数

```py
import json 
import datetime 

def confirmRegistration(event, context): 

 registration_info = json.loads(event['body']) 
 age = registration_info['child']['age']  # This was added in the checkAgeRange function 

 if age &gt;= 2 and age &lt; 3: 
     fees = 800 
 elif age &gt;= 3 and age &lt; 4: 
     fees = 750 
 elif age &gt;= 4 and age &lt; 5: 
     fees = 700 
 else:  # age &gt;= 5 
     fees = 650 

 start_date = datetime.date.today() + datetime.timedelta(weeks=2) 

 confirmation_details = { 
     'fees': fees, 
     'start_date': start_date.isoformat() 
 } 

 response = {**registration_info, **confirmation_details} 

 return { 
     'statusCode': 200, 
     'body': json.dumps(response) 
 } 
```

在所有这些准备就绪后，我们可以开始使用 Step Functions 图形界面创建我们的日托状态机。

以下给出了最终的状态机，让我们了解导致此工作流程的主要步骤：

![日托用例的状态机工作流程（图片由作者提供）](img/69299511b9ae12f596b064e1fe71a08e.png)

*日托用例的状态机工作流程（图片由作者提供）*

在我们深入之前，重要的是要注意，lambda 函数输出的`statusCode`字段用于确定状态机中的下一个状态。

+   如果值是 200，这意味着检查成功，我们继续到下一步。

+   如果`statusCode`是 400，那么检查失败，在这种情况下，我们根据执行底层任务的功能返回相关的消息。

**检查信息**

+   状态机从这一步开始。

+   调用一个 lambda 函数来检查注册表中是否包含所有必要的信息。

+   如果信息完整，流程将移动到下一步。如果不完整，则结束于一个失败状态，通知信息不完整。

**检查年龄范围**

+   只有当信息检查成功时，才会达到这一步。

+   另一个 Lambda 函数被调用以检查孩子的年龄是否在日托中心可接受的范围内。

+   如果年龄在范围内，流程将进入下一步。如果不在这个范围内，它将以失败状态结束，通知年龄无效。

**检查空位可用性**

+   只有当年龄检查成功时，才会达到这一步。

+   将调用一个 Lambda 函数以检查日托中心是否有空位。

+   如果有空位，流程将进入下一步。如果没有空位，它将以失败状态结束，通知没有空位。

**确认注册**

+   这是最后一步，只有当日托中心有空位时才会达到这一步。

+   将调用一个 Lambda 函数以确认注册并基于孩子的年龄计算费用。

+   此步骤之后，流程将以成功状态结束，确认注册。

要了解更多关于 Lambda 函数的信息，**[使用 AWS Kinesis 和 Lambda 流式传输数据](https://www.datacamp.com/courses/streaming-data-with-aws-kinesis-and-lambda)** 教程介绍了如何在 AWS 上使用无服务器技术处理流数据。

### 创建 IAM 角色

下一步是定义 **[IAM 角色](https://campus.datacamp.com/courses/streaming-data-with-aws-kinesis-and-lambda/streaming-in-the-cloud?ex=7)**，以便步骤函数可以调用我们的 Lambda 函数。这可以通过以下步骤完成：

![创建 IAM 角色的第 10 和 11 步（图片由作者提供）](img/6dd26520145de01524220f7012db564a.png)

*创建 IAM 角色的第 10 和 11 步（图片由作者提供）*

可以按照以下步骤将此 IAM 角色分配给状态机，从“配置”选项卡开始。

![授予 IAM 角色的主要 3 个步骤（图片由作者提供）](img/1f23c1851a39efd041af57ff2acba368.png)

*授予 IAM 角色的主要 3 个步骤（图片由作者提供）*

保存后，我们应该得到以下消息，以查看一切是否顺利。

![状态机创建成功消息（图片由作者提供）](img/6f12f0a2b494eb0921056d0a64835768.png)

*状态机创建成功消息（图片由作者提供）*

一旦我们对状态机满意，下一步就是使用位于右上角的“**创建**”按钮来创建它。

![状态机执行示意图（图片由作者提供）](img/fe13551571cbf9d8b6308c92803109b7.png)

*状态机执行示意图（图片由作者提供）*

## 部署和测试您的流程

我们的工作流程已经部署，现在是时候测试状态机了。我们将测试两种场景：

+   一个有效年龄范围的失败案例，在这种情况下，我们试图注册的孩子年龄超过 5 岁。这对应于初始 JSON。

+   一个孩子 3 岁的成功案例。

![成功案例的结果（图片由作者提供）](img/f3cf53443241e01fc859a8a344f59d2e.png)

*成功案例的结果（图片由作者提供）*

![失败案例的结果（图片由作者提供）](img/d3d20ea40ba9fd277fff3c966a6246bb.png)

*失败案例的结果（图片由作者提供）*

## 结论

这个简短的教程简要概述了 AWS Step Functions 以及它如何帮助编排现实世界的流程。

我希望这个简短的教程帮助您获得了新的技能集。

此外，如果您喜欢阅读我的故事并希望支持我的写作，请考虑[成为 Medium 会员](https://zoumanakeita.medium.com/membership)。每月只需承诺 5 美元，您即可解锁 Medium 上故事的无限访问。

您想请我喝杯咖啡 ☕️ 吗？→ [请点击这里](http://www.buymeacoffee.com/zoumanakeig)!

欢迎您在[Medium](https://zoumanakeita.medium.com/)、[Twitter](https://twitter.com/zoumana_keita_)和[YouTube](https://www.youtube.com/channel/UC9xKdy8cz6ZuJU5FTNtM_pQ)上关注我，或者在[LinkedIn](https://www.linkedin.com/in/zoumana-keita/)上打个招呼。讨论 AI、ML、数据科学、NLP 和 MLOps 相关内容总是令人愉快！
