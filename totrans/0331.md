# 使用 SageMaker 异步推理部署大型语言模型

> 原文：[`towardsdatascience.com/deploying-large-language-models-with-sagemaker-asynchronous-inference-c00038b70b3e`](https://towardsdatascience.com/deploying-large-language-models-with-sagemaker-asynchronous-inference-c00038b70b3e)

大型语言模型（LLMs）的受欢迎程度持续飙升，与之相伴的是托管和部署它们进行推理的方法也在不断增加。由于模型的大小以及确保它们部署的硬件得到最佳使用，LLMs 托管所面临的挑战已经得到了很好的记录。LLMs 的应用场景也各不相同。有些可能需要基于实时的响应时间，而其他则可能对接近实时的延迟要求更高。

对于后者以及更多离线推理用例，[SageMaker 异步推理](https://docs.aws.amazon.com/sagemaker/latest/dg/async-inference.html)是一个很好的选择。正如其名所示，异步推理侧重于更接近实时的负载，其中延迟不是特别严格，但仍需要一个可以按需调用和扩展的活跃端点。特别是在 LLMs 中，这类工作负载越来越受欢迎，例如内容编辑/生成、摘要等。所有这些工作负载不需要亚秒级的响应，但仍需要及时推理，它们可以根据需要调用，而不是像[SageMaker 批处理转换](https://towardsdatascience.com/sagemaker-batch-transform-d94dbaf889f6)那样完全离线。

在本例中，我们将探讨如何结合使用[HuggingFace 文本生成推理服务器](https://github.com/huggingface/text-generation-inference)和 SageMaker 异步端点来托管[Flan-T-5-XXL 模型](https://huggingface.co/google/flan-t5-xxl)。

**注意**：本文假设读者对 Python、LLMs 和 Amazon SageMaker 有基本的了解。要开始使用 Amazon SageMaker Inference，请参考以下[指南](https://aws.amazon.com/blogs/machine-learning/part-2-model-hosting-patterns-in-amazon-sagemaker-getting-started-with-deploying-real-time-models-on-sagemaker/)。我们将介绍 SageMaker 异步推理的基础知识，但若想深入了解，请参阅以下[入门示例](https://github.com/aws/amazon-sagemaker-examples/blob/main/async-inference/Async-Inference-Walkthrough-SageMaker-Python-SDK.ipynb)，我们将基于此进行构建。

**免责声明**：我是 AWS 的机器学习架构师，我的观点仅代表个人。

## 目录

1.  何时使用 SageMaker 异步推理

1.  TGI 异步推理实现 a. 设置与端点部署 b. 异步推理调用 c. 自动扩展设置

1.  其他资源与结论

## 1. 何时使用 SageMaker 异步推理

SageMaker 推理目前有 [四种不同的选项](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model.html#deploy-model-options)，你可以根据你的用例进行利用。有三个由端点驱动的选项和一个用于完全离线推理的选项：

+   **端点驱动选项**:

+   **[SageMaker 实时推理](https://docs.aws.amazon.com/sagemaker/latest/dg/realtime-endpoints.html)**: 用于亚秒/毫秒延迟和高吞吐量工作负载。此端点可以利用 CPU、GPU 或 Inferentia 芯片，并在硬件级别应用自动扩展以扩展你的基础设施。常见的用例包括基于 Ad-Tech 的预测、实时聊天机器人等。

+   **[SageMaker 无服务器推理](https://docs.aws.amazon.com/sagemaker/latest/dg/serverless-endpoints.html)**: 适用于峰值、间歇性工作负载，可以容忍冷启动（可以通过 [预置并发](https://aws.amazon.com/blogs/machine-learning/announcing-provisioned-concurrency-for-amazon-sagemaker-serverless-inference/) 来缓解）。在这里，你不需要管理端点后面的任何基础设施，扩展由你负责。

+   **[SageMaker 异步推理](https://docs.aws.amazon.com/sagemaker/latest/dg/async-inference.html)**: 这是今天我们将考虑的选项，并且使用异步推理，你理想上具有基于近实时延迟的要求，并且仍将拥有你为端点定义的专用硬件。然而，与实时推理不同，异步推理提供了将实例数降至零的选择。在异步推理中，你可以使用内置队列来管理你的请求，并根据队列的满载程度进行扩展。

+   **离线推理**:

+   **[SageMaker 批量转换](https://docs.aws.amazon.com/sagemaker/latest/dg/batch-transform.html)**: 当你有一个数据集，只需要返回作为数据集的输出时，这是最佳选择。没有持久的端点，这是完全离线推理。一个常见的用例是在你知道有需要按一定节奏进行推理的数据集时，在特定的时间运行批量转换作业。

对于这个用例，我们特别关注异步推理，这是一个几乎可以充当批量转换和实时推理之间某种婚姻的选项。由于其近实时能力和将实例数降至零的能力，它可以作为为可能不需要立即生成的用例托管 LLM 的有效方式。

这些用例的例子包括：摘要、内容生成、编辑等。这些用例都可能需要在可变时间进行调用，从而产生对持久端点的需求，但也不需要实时推理的响应时间。通过异步推理，我们可以从性能和成本的角度解决这些类型的用例。

对于今天的示例，我们将使用流行的 Flan 模型并将其应用于 SageMaker 异步推理。创建 SageMaker 异步推理端点与我们的实时端点创建非常相似。主要的不同点在于调用需要一个 S3 路径来访问您的输入数据，而不是像实时推理那样直接传递有效负载。

![通用异步架构（作者提供）](img/b342dffe5b0be7f2f7ff4e2ee8332674.png)

通用异步架构（作者提供）

注意，在异步端点内部也存在一个内部队列。对于每次推理，SageMaker 都会将请求排队，并在 S3 中返回输出位置。当为异步端点配置自动扩展时，可以根据队列中的请求数量进行扩展。您还可以选择性地集成[SNS 主题](https://docs.aws.amazon.com/sns/latest/dg/sns-create-topic.html)，以接收成功或错误的推理通知，而不是直接从输出 S3 路径轮询。

现在我们对异步推理有了更好的理解，让我们来看看实现方法！

## 2. TGI 异步推理实现

我们将在新的[SageMaker Studio](https://docs.aws.amazon.com/sagemaker/latest/dg/studio-updated.html)环境中使用 Base Python3 内核和 ml.c5.xlarge 实例进行工作。对于异步推理，我们将使用熟悉的[Boto3 AWS Python SDK 和高级 SageMaker Python SDK](https://towardsdatascience.com/sagemaker-python-sdk-vs-boto3-sdk-45c424e8e250)进行编排。

### a. 设置与端点部署

使用异步推理，我们首先需要定义一个输出 S3 路径，用于存储我们的数据。

```py
sagemaker_session = sagemaker.Session()
default_bucket = sagemaker_session.default_bucket()
bucket_prefix = "async-llm-output"
async_output_path = f"s3://{default_bucket}/{bucket_prefix}/output"
print(f"My model inference outputs will be stored at this S3 path: {async_output_path}")
```

然后，我们可以使用此 S3 路径并指定[异步推理配置](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_AsyncInferenceConfig.html)。在这种情况下，我们不指定 SNS 主题，但您可以选择性地包含它，以防您想通过此服务接收成功和错误的调用通知。

```py
from sagemaker.async_inference.async_inference_config import AsyncInferenceConfig

async_config = AsyncInferenceConfig(
    output_path=async_output_path,
    max_concurrent_invocations_per_instance=10,
    # Optionally specify Amazon SNS topics
    # notification_config = {
    # "SuccessTopic": "arn:aws:sns:<aws-region>:<account-id>:<topic-name>",
    # "ErrorTopic": "arn:aws:sns:<aws-region>:<account-id>:<topic-name>",
    # }
)
```

一旦定义了这些，我们就可以直接从 HuggingFace Hub 链接获取 Flan T-5-XXL 模型的部署 SageMaker 代码。此代码将使用底层的[文本生成推理](https://towardsdatascience.com/deploying-large-language-models-with-huggingface-tgi-981747c669e3)模型服务器，该服务器具有内置优化，如 Tensor Parallelism。

```py
# directly grab huggingface hub deploy code and add async config
hub = {
   'HF_MODEL_ID':'google/flan-t5-xxl',
   'SM_NUM_GPUS': json.dumps(4)
}

huggingface_model = HuggingFaceModel(
   image_uri=get_huggingface_llm_image_uri("huggingface",version="1.1.0"),
   env=hub,
   role=role, 
)
```

然后，我们可以将 SageMaker 模型对象和我们的异步配置一起部署，以创建一个端点。

```py
# deploy model to SageMaker Inference
predictor = huggingface_model.deploy(
 initial_instance_count=1,
 instance_type="ml.g5.12xlarge",
 container_startup_health_check_timeout=300,
 async_inference_config=async_config
)
```

在控制台/用户界面中，您可以查看端点被指定为异步类型。

![端点创建完成（作者截图）](img/8f986263ce828378668b24126d302b88.png)

端点创建完成（作者截图）

### b. 异步推理调用

要使用单个有效载荷调用端点，你可以使用与实时推理相同的“[.predict](https://sagemaker.readthedocs.io/en/stable/api/inference/predictors.html)”内置方法。

```py
# singular invocation

payload = "What is the capitol of the United States?"
input_data = {
    "inputs": payload,
    "parameters": {
        "early_stopping": True,
        "length_penalty": 2.0,
        "max_new_tokens": 50,
        "temperature": 1,
        "min_length": 10,
        "no_repeat_ngram_size": 3,
        },
}
predictor.predict(input_data)
```

然而，如果我们想将异步推理扩展到实际用例，我们将需要使用来自 S3 的数据调用端点。异步推理的想法是，你可以在你的输入 S3 存储桶中存储多个请求，调用将返回一个对应于每个数据点的 S3 输出文件。请注意，这不同于批量转换，其中整个数据集被处理，并且没有端点可以按需调用。

在这里，我们创建一个具有相同数据点的合成数据集，并将其推送到 S3 以进行此演示。以下代码将创建一个包含你的输入文件的本地目录：

```py
import json
import os

output_directory = 'inputs'
os.makedirs(output_directory, exist_ok=True)

for i in range(1, 20):
    json_data = [input_data.copy()]

    file_path = os.path.join(output_directory, f'input_{i}.jsonl')
    with open(file_path, 'w') as input_file:
        for line in json_data:
            json.dump(line, input_file)
            input_file.write('n')
```

我们使用已提供的实用函数在[intro 笔记本](https://github.com/aws/amazon-sagemaker-examples/blob/main/async-inference/Async-Inference-Walkthrough-SageMaker-Python-SDK.ipynb)中上传这些本地文件到 S3 进行推理。

```py
def upload_file(input_location):
    prefix = f"{bucket_prefix}/input"
    return sagemaker_session.upload_data(
        input_location,
        bucket=default_bucket,
        key_prefix=prefix,
        extra_args={"ContentType": "application/json"} #make sure to specify
    )

sample_data_point = upload_file("inputs/input_1.jsonl")
print(f"Sample data point uploaded: {sample_data_point}")
```

然后，我们可以使用 Boto3 SDK 的"[invoke_endpoint_async](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sagemaker-runtime/client/invoke_endpoint_async.html)" API 调用在此 S3 路径上运行一个示例推理。

```py
import boto3
runtime = boto3.client("sagemaker-runtime")

response = runtime.invoke_endpoint_async(
    EndpointName=predictor.endpoint_name,
    InputLocation=sample_data_point,
    Accept='application/json',
    ContentType="application/json"
)

output_location = response["OutputLocation"]
print(f"OutputLocation: {output_location}")
```

再次，我们使用提供的实用函数来观察一旦生成输出文件后的输出。注意，这可能会花费 LLM 一点时间来实际执行推理并创建 S3 文件。因此，在提供的函数中，我们轮询数据文件，直到有可以显示的内容。

```py
import urllib, time
from botocore.exceptions import ClientError

# function reference/credit: https://github.com/aws/amazon-sagemaker-examples/blob/main/async-inference/Async-Inference-Walkthrough-SageMaker-Python-SDK.ipynb
def get_output(output_location):
    output_url = urllib.parse.urlparse(output_location)
    bucket = output_url.netloc
    key = output_url.path[1:]
    while True:
        try:
            return sagemaker_session.read_s3_file(bucket=output_url.netloc, key_prefix=output_url.path[1:])
        except ClientError as e:
            if e.response["Error"]["Code"] == "NoSuchKey":
                print("waiting for output...")
                time.sleep(60)
                continue
            raise

output = get_output(output_location)
print(f"Output: {output}")
```

我们可以运行所有我们的样本数据点，对所有输入文件进行推理：

```py
inferences = []
for i in range(1,20):
    input_file = f"inputs/input_{i}.jsonl"
    input_file_s3_location = upload_file(input_file)
    print(f"Invoking Endpoint with {input_file}")
    async_response = predictor.predict_async(input_path=input_file_s3_location)
    output_location = async_response.output_path
    print(output_location)
    inferences += [(input_file, output_location)]
    time.sleep(0.5)

for input_file, output_location in inferences:
    output = get_output(output_location)
    print(f"Input File: {input_file}, Output: {output}")
```

![推理（作者截图）](img/16df19cc8067d4e4f13358e19219205a.png)

推理（作者截图）

### c. 自动扩展设置

在异步推理中，自动扩展也通过[应用程序自动扩展](https://docs.aws.amazon.com/autoscaling/application/userguide/what-is-application-auto-scaling.html)设置，就像实时推理一样。这里的区别是，你可以根据新的指标进行扩展。

在异步推理中，我们理解已经实现了一个内部队列。对于自动扩展，我们可以根据队列中的项目数量进行扩展和缩减，该队列以以下 CloudWatch 指标“ApproximateBackLogSize”的形式捕获。这些请求要么正在处理中，要么尚未处理。

我们设置策略的方式与实时推理非常相似，再次使用 Boto3 SDK。请注意，我们定义最小实例数量为零，这在异步推理中是支持的。

```py
client = boto3.client(
    "application-autoscaling"
)  # Common class representing Application Auto Scaling for SageMaker amongst other services

resource_id = (
    "endpoint/" + predictor.endpoint_name + "/variant/" + "AllTraffic"
)  # This is the format in which application autoscaling references the endpoint

# Configure Autoscaling on asynchronous endpoint down to zero instances
response = client.register_scalable_target(
    ServiceNamespace="sagemaker",
    ResourceId=resource_id,
    ScalableDimension="sagemaker:variant:DesiredInstanceCount",
    MinCapacity=0,
    MaxCapacity=5,
)
```

一旦我们指定了最小和最大实例数量，我们就可以定义扩展和缩减的冷却期。请注意，在这里我们指定“MetricName”为“ApproximateBackLogSize”指标。

```py
response = client.put_scaling_policy(
    PolicyName="Invocations-ScalingPolicy",
    ServiceNamespace="sagemaker",  # The namespace of the AWS service that provides the resource.
    ResourceId=resource_id,  # Endpoint name
    ScalableDimension="sagemaker:variant:DesiredInstanceCount",  # SageMaker supports only Instance Count
    PolicyType="TargetTrackingScaling",  # 'StepScaling'|'TargetTrackingScaling'
    TargetTrackingScalingPolicyConfiguration={
        "TargetValue": 5.0,  # The target value for the metric. - here the metric is - SageMakerVariantInvocationsPerInstance
        "CustomizedMetricSpecification": {
            "MetricName": "ApproximateBacklogSizePerInstance",
            "Namespace": "AWS/SageMaker",
            "Dimensions": [{"Name": "EndpointName", "Value": predictor.endpoint_name}],
            "Statistic": "Average",
        },
        "ScaleInCooldown": 600,  # The cooldown period helps you prevent your Auto Scaling group from launching or terminating
        # additional instances before the effects of previous activities are visible.
        # You can configure the length of time based on your instance startup time or other application needs.
        # ScaleInCooldown - The amount of time, in seconds, after a scale in activity completes before another scale in activity can start.
        "ScaleOutCooldown": 100  # ScaleOutCooldown - The amount of time, in seconds, after a scale out activity completes before another scale out activity can start.
        # 'DisableScaleIn': True|False - ndicates whether scale in by the target tracking policy is disabled.
        # If the value is true , scale in is disabled and the target tracking policy won't remove capacity from the scalable resource.
    },
)
```

为了测试自动扩展，我们可以在一定时间内发送请求，请注意，根据我们的扩展策略，目标值将是五个仍在处理或尚未处理的调用或请求，这些调用或请求位于我们端点后面的队列中。

```py
request_duration = 60 * 15 # 15 minutes
end_time = time.time() + request_duration
print(f"test will run for {request_duration} seconds")
while time.time() < end_time:
    predictor.predict(input_data)
```

注意，在我们停止发送请求一段时间后，实例计数将降至零，队列将完全清空：

![自动扩展（作者截图）](img/2c559faaf58228404fb1a1c7791d4696.png)

自动扩展（作者截图）

## 3. 其他资源及结论

> [**SageMaker-Deployment/LLM-Hosting/Async-Inference-LLM/async-llm-tgi.ipynb at master ·…**](https://github.com/RamVegiraju/SageMaker-Deployment/blob/master/LLM-Hosting/Async-Inference-LLM/async-llm-tgi.ipynb)

整个示例的代码可以在上面的链接中找到。SageMaker 异步推理是一个可以用于特定 LLM 应用场景的功能，这些场景不是完全的实时或批量处理。我希望这篇文章能为您介绍另一种在规模上托管和部署 LLM 进行推理的方法，敬请期待该领域的更多内容！

如往常一样，感谢您阅读，并请随时留下任何反馈。

* * *

*如果您喜欢这篇文章，请随时在[LinkedIn](https://www.linkedin.com/in/ram-vegiraju-81272b162/)上与我联系，并订阅我的 Medium [通讯](https://ram-vegiraju.medium.com/subscribe)。*
