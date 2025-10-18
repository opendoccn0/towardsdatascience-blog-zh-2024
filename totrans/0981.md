# 提高生产力：利用 AWS Gen AI 在几秒钟内总结会议笔记

> 原文：[`towardsdatascience.com/scale-your-productivity-leveraging-aws-gen-ai-to-summarize-meeting-notes-in-seconds-31f348879dc2`](https://towardsdatascience.com/scale-your-productivity-leveraging-aws-gen-ai-to-summarize-meeting-notes-in-seconds-31f348879dc2)

![使用 DALL-E 生成的图像](img/807c9ad6957e0668b0bd7f50a53ae5f7.png)

使用 DALL-E 生成的图像

*免责声明：本文中使用的会议记录完全是虚构的，仅用于说明和教育目的。它不反映任何实际的对话、事件或个人。任何与实际个人或事件的相似之处纯属巧合。*

*免责声明：本文中概述的项目涉及使用多个亚马逊网络服务（AWS），特别是亚马逊 S3、亚马逊 API 网关、AWS Lambda 和亚马逊 Bedrock。虽然 AWS 提供免费层，可以有限地访问其部分服务，但超出这些限制或使用免费层未涵盖的服务将产生费用。了解亚马逊 S3、亚马逊 API 网关、AWS Lambda、亚马逊 Bedrock 以及你计划使用的任何其他 AWS 服务的定价细节至关重要。你将负责在遵循此项目过程中产生的任何费用。请确保你清楚地了解 AWS 定价，并监控你的使用情况以避免意外费用。*

## 简介

你是否曾在工作中遇到过看似重复甚至近乎无意义的会议？对于大多数在商业环境中的人来说，答案无疑是肯定的。我每周至少会参加一次这样的会议。有些周我的日程表几乎被填满，几乎没有时间完成任务。最终，我开始在静音状态下工作。偶尔，我会错过与我相关的重要信息，所以我不得不再次全神贯注。这可能会非常令人沮丧，因为在整整一个小时里，可能只有几秒钟的对话与你相关。

随着生成式 AI 应用的兴起，我再也不用担心再次遇到这些情况了！在这篇文章中，我将向读者介绍如何利用 AWS Bedrock、AWS Lambda、AWS API Gateway 和 AWS S3 构建一个可扩展的管道，利用生成式 AI 服务来总结会议记录。

## 为什么选择 AWS

假设你已经熟悉了像 ChatGPT 这样的生成式 AI 应用。为什么还要使用 AWS，当你可以直接将会议记录复制粘贴到 ChatGPT 并在几秒钟内生成摘要时？此外，一些应用已经可以做到这一点，如果你桌面没有的话，你也可以添加。这样做的原因有很多，但我将重点介绍其中两个最重要的：*可扩展性*和*安全性*。

### 可扩展性

作为云平台，AWS 允许用户、企业、实体等大规模构建应用程序和存储数据。对于本文中讨论的使用案例，AWS 中的会议记录摘要应用程序可以扩展到拥有几乎无限数量的最终用户，一个内部管道从会议记录的来源直接连接到 AWS，并优化存储成本和容量。此外，您还可以自定义提示、输出令牌以及许多其他参数。

### 安全性

之前我提到过，可以使用 ChatGPT 通过复制粘贴会议记录来生成摘要；这将违反许多安全最佳实践，如果关键数据泄露，您在某些情况下甚至可能负有责任。使用 AWS，可以设置必要的权限和防护措施，以便可以充分利用生成式 AI 应用程序，而无需担心内部公司数据穿越公共网络。现在，不再多言，让我们直接进入这个项目。

## 第一部分：创建 S3 存储桶

我们将首先创建我们的 S3 存储桶。S3 是 AWS 提供的一种对象存储服务，允许用户快速且大规模地存储数据。它还可以与 AWS 的许多其他服务和第三方应用程序集成。

要导航到 S3，在搜索栏中搜索它，点击它旁边的 *服务* 菜单，或者如果您之前使用过它，可以在最近访问的部分找到它。

![作者提供的图片](img/011c150cc1b1cbc9eceaa12905222942.png)

作者提供的图片

一旦您进入 S3 页面，点击 *创建存储桶*。

![作者提供的图片](img/3cae4c71e5839b170b6fe343127adbcb.png)

作者提供的图片

给您的存储桶命名，并保持所有其他选项不变。如您在上面的截图中所见，我给我的存储桶命名为 *bedrock-text-summarization*。请注意，所有存储桶名称必须是全局唯一的，这意味着在任何 AWS 账户中，两个存储桶都不能有相同的名称。

## 第二部分：创建 boto3 层

就本文撰写时的情况而言，AWS Lambda 没有最新的 boto3 版本，这是 Python 的 AWS SDK。因此，我们必须创建一个 boto3 层并将其上传到 AWS。这确保了我们拥有调用 AWS Bedrock 所需的正确库。这个过程相对简单；然而，如果您从未使用过 Windows 命令提示符，这个过程可能需要一些时间。请注意，以下命令在 Linux 系统上无法使用。

要开始，打开您的 Windows 命令提示符并逐个运行以下命令。如果您是第一次这样做，安装 boto3 包可能需要一些时间。

```py
## Make a new directory for your boto3 layer
mkdir boto3_layer

## Set it as the primary directory
cd boto3_layer

## make a directory called "python"
mkdir python

## Create a virtual environment within the python directory
python3 -m venv venv

## Activate the virtual environment
venv/bin/activate

## install boto3 to the environment
pip install boto3 -t ./python

## deactive the virtual environment
deactivate
```

一旦完成，我选择手动按照以下步骤压缩 Python 文件：

1.  打开文件资源管理器并导航到包含您想要压缩的文件夹的目录（在本例中，是 boto3_layer 中创建的 python 文件夹）。

1.  右键点击您想要压缩的 python 文件夹。

1.  从上下文菜单中选择*"发送到"*。

1.  点击"压缩（zipped）文件夹"

一旦有了压缩文件夹，导航到 Lambda 主页，并点击左侧菜单中的*层*。

![作者提供的图片](img/1b035f73bfb8b903f080a421f81cb192.png)

作者提供的图片

从现在开始，您必须命名您的层并上传您的压缩文件夹。同时，请确保您选择了适当的兼容运行时。在这种情况下，我将选择 Python 的最新版本；然而，如果您计划在脚本中包含来自 Python 早期版本的库/函数等，您还必须确保这些也已启用。

![作者提供的图片](img/1a0063cf5d3d0b8936ba2a3e9a7a8861.png)

作者提供的图片

## 第三部分：请求 Bedrock 访问权限

Bedrock 是 AWS 中的一个独特服务。简单来说，它是一个 API，允许用户连接到许多领先 AI 公司的许多基础模型。要使用这些模型中的任何一个，您都需要请求访问权限。导航到 Bedrock 主页面，并在左下角选择*模型访问*：

![作者提供的图片](img/afaef30de7f684a9fd8d6f7a4263e021.png)

作者提供的图片

一旦进入模型访问页面，您必须点击您想要访问的具体模型。在这个项目中，我们使用 Anthropic 的*Claude*。导航到这个部分，您应该在每个 Anthropic 提供的方案旁边看到一个链接，上面写着：*可请求的.*请注意，在我下面的屏幕截图中，我已经有了访问权限，所以您的屏幕可能看起来不一样。点击这个链接并完成必要的步骤。实际的批准过程应该只需几分钟。我建议阅读您使用的任何模型的文档和定价。就我们的目的而言，以及撰写本文时，我们将使用的 Claude 版本每 1,000 个输入令牌收费 0.008 美元，每 1,000 个输出令牌收费 0.024 美元。我们的整个工作流程对于单次使用最多只需花费几美分，但请注意，如果不加注意，任何重复使用都可能迅速增加成本。

![作者提供的图片](img/156305d76e101e22bf663a6443cec761.png)

作者提供的图片

## 第四部分：创建 Lambda 函数

AWS Lambda 是 AWS 提供的一种无服务器计算服务。它与 AWS 的许多其他服务集成。我认为它是 AWS 的集中式编排工具。例如，每当有新数据上传到特定的 AWS S3 存储桶（*一种云存储服务*）时，您可以配置一个 Lambda 函数，将训练作业发送到 AWS SageMaker（*一种机器学习训练和模型托管服务*）以启动模型训练作业。这只是 AWS Lambda 无数可能性中的一个。

对于这个项目，我们将使用 Lambda 将会议摘要转录本作为提示发送给 AWS Bedrock，这将生成会议摘要和分配给特定利益相关者的后续行动。Lambda 然后将此生成的摘要发送到我们之前创建的 S3 桶。我将在本节末尾发布完整的 Lambda 函数代码。

首先，导航到 Lambda 函数页面并点击 *函数*。从那里，您只需要命名您的函数并选择必要的运行时，在我们的情况下，将是 Python 的最新版本。

![由作者提供的图片](img/a5213e160a088b731d51586b3bdf34fc.png)

由作者提供的图片

您的屏幕现在应该看起来像下面的图片：

![由作者提供的图片](img/de448230a880c4f085b559df0621bc86.png)

由作者提供的图片

接下来，我们将添加我们的 boto3 层。导航到页面底部以查看 *层* 部分。点击 *添加层*。这将带您到以下页面：

![由作者提供的图片](img/7d46b1576be0658a58dca43a07894b39.png)

由作者提供的图片

从这里，选择 *自定义层* 并选择我们上传的 boto3 层。您还将看到一个指定版本的另一个下拉菜单；选择 *1*，然后点击 *添加* 按钮。

现在我们已经添加了我们的层，您可以导航到 *代码源* 窗口开始编写我们的函数。我将在文章末尾链接一个包含完整 Lambda 函数的 GitHub gist；然而，我将在下面逐步分解它。

具有讽刺意味的是，我们的 Lambda 函数将结合一系列较小的函数来编排我们的完整工作流程。我们的第一个函数将从我们的文档中提取纯文本。换句话说，任何可读文本都将从文档中提取。这是必要的，因为文档可能充满了我们不一定需要的噪声。

```py
def extract_text_from_multipart(data):
    msg = message_from_bytes(data)

    text_content = ""

    if msg.is_multipart():
        for part in msg.walk():
            if part.get_content_type() == "text/plain":
                text_content += part.get_payload(decode=True).decode('utf-8') + "n"

    else:
        if msg.get_content_type() == "text/plain":
            text_content = msg.get_payload(decode=True).decode('utf-8')

    return text_content.strip() if text_content else None
```

接下来，我们将创建一个函数来发送文本和提示以调用 AWS Bedrock。对于实际模型，我们将使用 Anthropic 的 Claude V2。请注意，您可以轻松编辑提示文本以适应您的特定需求。注意字典 *body*。这是我们指定我们调用的 AI 模型的参数的地方。对这些参数不熟悉？不用担心！我将在下面进行分解：

1.  _max_tokens_to_sample*：这是应用程序将采样的最大令牌数，或者更实际地说，模型将读取的最大单个单词和/或数字的数量。

1.  _top*k*：对于模型生成的每个令牌，它考虑一个最有可能的“下一个”令牌的列表。较低的值将缩小令牌的选择池，而较高的值将允许模型考虑更广泛的选择池。

1.  _top*p*：与 top_k 非常相似；然而，它使用概率分布逻辑。例如，如果我们选择 0.1，模型将考虑最有可能的 10% 的令牌。

1.  _ 停止序列*：本质上是一个模型的停止点。如果模型遇到您指定的序列，它将在该序列之后停止生成。

您还可以查看正式文档[这里](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-parameters.html?icmpid=docs_bedrock_help_panel_playgrounds)！

```py
def generate_summary_from_bedrock(content:str) ->str:
    prompt_text = f"""Human: Summarize the following meeting transcript and list the specific follow up actions along with who should take those actions: {content}
    Assistant:"""

    body = {
        "prompt":prompt_text,
        "max_tokens_to_sample":5000,
        "top_k":250,
        "top_p":0.2,
        "stop_sequences": ["nnHuman:"]
    }

    try:
        bedrock = boto3.client("bedrock-runtime",region_name="us-east-1",config = botocore.config.Config(read_timeout=300, retries = {'max_attempts':3}))
        response = bedrock.invoke_model(body=json.dumps(body),modelId="anthropic.claude-v2:1")
        response_content = response.get('body').read().decode('utf-8')
        response_data = json.loads(response_content)
        summary = response_data["completion"].strip()
        return summary

    except Exception as e:
        print(f"Error generating the summary: {e}")
        return ""
```

我们调用的模型响应需要一个位置来发送会议摘要。因此，我们将构建一个函数，将其发送到 S3 存储桶。

```py
## Saves the output to a given S3 bucket
def save_summary_to_s3_bucket(summary, s3_bucket, s3_key):

    s3 = boto3.client('s3')

    try:
        s3.put_object(Bucket = s3_bucket, Key = s3_key, Body = summary)
        print("Summary saved to s3")

    except Exception as e:
        print("Error when saving the summary to s3")
```

最后，我们将创建我们的 *Lambda 处理器* 函数，这将是我们的 Lambda 函数的核心。*Lambda 处理器* 在 Lambda 函数被调用时充当入口点；因此，我们将利用我们在 *处理器* 中创建的所有函数。

```py
def lambda_handler(event,context):

    decoded_body = base64.b64decode(event['body'])

    text_content = extract_text_from_multipart(decoded_body)

    if not text_content:
        return {
            'statusCode':400,
            'body':json.dumps("Failed to extract content")
        }

    summary = generate_summary_from_bedrock(text_content)

    if summary:
        current_time = datetime.now().strftime('%H%M%S') #UTC TIME, NOT NECCESSARILY YOUR TIMEZONE
        s3_key = f'summary-output/{current_time}.txt'
        s3_bucket = 'bedrock-text-summarization'

        save_summary_to_s3_bucket(summary, s3_bucket, s3_key)

    else:
        print("No summary was generated")

    return {
        'statusCode':200,
        'body':json.dumps("Summary generation finished")
    }
```

我们的功能可能已经完成；然而，我们必须进行一些小的配置。当我们调用我们的基础模型时，它可能需要几秒钟，甚至可能需要一分钟，才能生成摘要，这取决于我们发送给它的转录本的大小。因此，我们将 Lambda 函数的超时时间设置为最多四分钟，以确保我们的函数不会超时。为此，导航到底部的 *配置* 菜单，点击左侧的 *常规配置*，然后在窗口中点击 *编辑*。之后，你应该会看到一个像下面的屏幕。确保超时设置为四分钟。

![作者提供的图片](img/c36246650e133bc915186a7152302563.png)

作者提供的图片

## 第五部分：创建 API

如 [AWS API Gateway 主页](https://aws.amazon.com/api-gateway/) 上所述，我们将在这里为我们的会议转录本摘要生成器构建 *前门*。使用 API Gateway，我们将构建一个具有 POST 方法的 API，允许我们向 Lambda 函数发送数据。

首先，导航到 AWS API Gateway 主页并点击 *创建 API*。

![作者提供的图片](img/141758f2c97492d474e64861f1853a13.png)

作者提供的图片

接下来，在 *HTTP API* 窗口中点击 **** *构建*，因为这种类型的 API 将非常适合我们的特定用例。

![作者提供的图片](img/2cdb78eb93fb1f117c6661baae67bf7b.png)

作者提供的图片

给它起一个名字，然后点击 *下一步*。

![作者提供的图片](img/e37d3c98b5705d1a471ff3244710e99b.png)

作者提供的图片

继续点击 *下一步*，直到你到达 *审查和创建* 页面。点击 *创建*。你现在应该在第 *路由* 页面，它应该看起来像下面这样。在左侧窗口中点击 *创建*。

![作者提供的图片](img/bc3063652dee005c9ec6b7f55922e49b.png)

作者提供的图片

这是我们创建 POST 路由的地方，允许我们使用 API 向我们的应用程序发送数据。从下拉菜单中选择 POST 并给它起一个名字。

![作者提供的图片](img/f200ae473a540b051d1e585286ea8138.png)

作者提供的图片

你现在应该回到了*路由*页面。点击右上角的*部署*。将出现一个类似于下面的弹出窗口。点击*创建新阶段*，它以蓝色突出显示。

![作者提供的图片](img/014fd07090966853dd470458bedc5908.png)

作者提供的图片

这是我们将创建我们的开发阶段的地方。请注意，我们不一定需要执行此步骤；这只是一个实际项目。然而，在开发周期中为应用程序部署设置不同的阶段是一种良好的实践。这些阶段在应用程序面向客户之前充当检查和平衡系统。将此阶段命名为*dev（或你喜欢的任何名称）*并确保自动部署未启用。

![作者提供的图片](img/60f2b9d4d49d35ef38999cc0a54a06f1.png)

作者提供的图片

在创建开发阶段之后，我们还没有完成。你应该在*阶段*页面。在点击部署之前，我们还需要集成我们的 Lambda 函数。点击左侧窗口中的*集成*。

![作者提供的图片](img/7e0a7e1109103a9f1d5fb22a047a7774.png)

作者提供的图片

点击*POST*，然后点击*创建并附加集成*。

![作者提供的图片](img/769f44d7017896920b7e09b74f2f0811.png)

作者提供的图片

在集成类型下选择*Lambda 函数*，并在下一个下拉菜单中选择我们的 Lambda 函数。确保 AWS 区域与您的 Lambda 函数相同，否则在调用 API 时您将遇到错误。

![作者提供的图片](img/cb8d43dc40f9482646549f71ecc76b86.png)

作者提供的图片

现在，点击右上角的*部署*，并在弹出的窗口中选择*dev*。此时，API 已经正式部署，并有一个我们可以调用的 URL。点击左侧菜单中开发部分上方的链接，它将带您到我们可以找到*调用 URL*的页面。请注意，这些 URL 是活动的，所以任何人如果有了 URL 就可以使用它们，我们没有添加任何需要附加的权限/令牌（因此，我在发布这篇文章之前删除了我的 URL）。话虽如此，我敦促谨慎，因为它调用的服务可能会产生费用。

![作者提供的图片](img/8031fb756b0e42c05a62d762cca88168.png)

作者提供的图片

## 第六部分：整合一切！

现在是简单而令人兴奋的部分！是时候将我们的项目付诸实践了。我们只需一个 API 调用就能得到会议摘要。为了调用我们的应用程序，我们将利用[Postman](https://www.postman.com/)。请注意，我们可以使用许多技术来调用我们的 API，但我发现 Postman 对我们来说是最实用的。这可能在现实世界中通过一个无缝集成到您公司会议软件的前端应用程序来完成。

在 Postman 主页上，点击*Workspaces*并创建一个新的工作区。当您看到以下下拉窗口时，选择*HTTP*。

![作者提供的图片](img/cbf54de7557ef72745858f5c21d67b34.png)

作者提供的图片

您现在应该看到一个看起来像以下图片的窗口。

![作者提供的图片](img/d864ec4cc67c302c192e12b76cb60974.png)

作者提供的图片

我们通过 API 发送数据；因此，我们必须选择旁边的*GET*下拉菜单并将其更改为*POST*。要获取我们的 API URL，返回我们创建开发阶段 API 后到达的页面。复制并粘贴我们的开发阶段的*调用 URL*，并将其粘贴到 Postman 工作区的*POST*旁边。以下截图供您参考如何获取我们的 URL：

![作者提供的图片](img/8031fb756b0e42c05a62d762cca88168.png)

作者提供的图片

除了复制粘贴我们的 API 之外，我们还需要添加我们之前创建的*会议摘要*路由。将/meeting-summary 添加到 Postman 工作区 URL 的末尾。以下截图供您参考：

![作者提供的图片](img/e6ef85b61b7bc50dc28530dd548df972.png)

作者提供的图片

接下来，点击*Body*，然后选择*form-data*。在*Key*下方，键入*document*，然后在您键入*document*的右侧下拉菜单中选择*file*。这就是您上传会议记录的地方。对于这个项目，我决定找点乐子，让 Chat GPT 生成了一份关于一家 AI 公司及其 Gen AI 应用变得自我意识的虚假会议记录。以下是发送前我们的 Postman 工作区应该看起来像什么，以及我们发送的记录的简要预览！

![作者提供的图片](img/66d8d2022116258bc313880e7f8ca0c1.png)

作者提供的图片

![作者提供的图片](img/1528b5b892a52753c6cc541502b42e77.png)

作者提供的图片

现在是时候点击*Send!*了。如果我们的应用程序成功，我们应该在 Postman 下看到以下响应：

![作者提供的图片](img/58e1a568b0aed959417944907473bc8c.png)

作者提供的图片

### 关于调试我们的 Lambda 函数的注意事项

当我最初构建这个应用程序时，我的第一次运行不成功。您的第一次尝试可能也会失败，所以如果这种情况发生，请不要担心。我还没有遇到过一位在第一次测试运行中就成功构建了模型、产品、应用程序等开发者的数据科学家。

如果有问题，它很可能会在我们的 Lambda 函数中暴露出来。要调试这个问题，导航到 AWS Cloudwatch，点击 *日志组*，然后点击我们的 Lambda 函数。导航到 *日志流* 部分，它将显示我们 Lambda 函数任何运行的响应。这就是错误处理派上用场的地方。我在第一次运行中遇到的一些问题包括代码中的小错误以及 API、Lambda 和 S3 之间的区域不匹配。如果你有任何问题，它们可能与我的不同；然而，这些可能是一些好的起点来关注。以下为参考截图：

![作者提供的图片](img/a5f882e0694084e86e820c8e834c8bea.png)

作者提供的图片

一旦你成功运行了应用程序，你应该在你的 S3 桶中有一个 txt 文件。导航到 S3，选择我们最初创建的桶，然后点击到新生成的文件。选择下载并查看输出！以下是我的参考输出：

![作者提供的图片](img/711f1e07ba12f9221493d8613d72e5d0.png)

作者提供的图片

太令人印象深刻了！你不这么认为吗？几秒钟内，应用程序就生成了摘要和具体的后续行动，并分配了关键利益相关者。我意识到这是一份伪造的会议记录，但想象一下，如果有一个这样的应用程序，在规模上可以节省多少时间。

## 结论

我必须向 Patrik Szepesi 和他的 [Udemy 课程](https://www.udemy.com/course/complete-aws-bedrock-generative-ai-course-projects/) 致以崇高的敬意，该课程讲述了 AWS 中的生成式 AI，这激发了我进行这个项目和撰写这篇文章的灵感。它也激发我开始着手一些个人用例，我希望这篇文章能鼓励读者也这样做！希望你在 AI 工程之旅中觉得这篇文章的内容很有价值。如果你有任何问题或想给我反馈，请随时留言！

### 完整的 Lambda 函数
