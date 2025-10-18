# 构建多功能生成式 AI 驱动的聊天机器人

> 原文：[`towardsdatascience.com/building-a-multi-purpose-genai-powered-chatbot-db20f1f81d90`](https://towardsdatascience.com/building-a-multi-purpose-genai-powered-chatbot-db20f1f81d90)

![图片来自 Unsplash](img/a771957e3f412485dae4631664ad995e.png)

图片来自 [Unsplash](https://unsplash.com/photos/a-blue-robot-with-a-keyboard-and-monitor-4NYtYSiZVlA)

大型语言模型（LLM）非常强大，可以帮助解决各种 NLP 任务，如问答、摘要、实体提取等。随着生成式 AI 用例的不断扩展，现实世界中的应用通常需要能够解决这些 NLP 任务中的多个。例如，如果您有一个供用户交互的聊天机器人，一个常见的请求是对与聊天机器人的对话进行总结。这可以在许多环境中使用，如医生-患者记录、虚拟电话/预约等。

我们如何构建能够解决这些类型的问题的东西呢？我们可以有多个 LLM，一个用于问答，另一个用于摘要。另一种方法是将相同的 LLM 进行微调，使其跨越不同的领域，但我们将专注于前一种方法来处理这个用例。然而，使用多个 LLM 也存在一些必须解决的问题。

托管单个模型本身就是计算密集型的，需要大型 GPU 实例。在拥有多个 LLM 的情况下，则需要为两者提供持久端点/硬件。这也导致了管理多个端点以及为服务两者而支付基础设施的费用。

通过[SageMaker 推理组件](https://aws.amazon.com/blogs/aws/amazon-sagemaker-adds-new-inference-capabilities-to-help-reduce-foundation-model-deployment-costs-and-latency/)，我们可以解决这个问题。推理组件允许您在单个端点上托管多个不同的模型。每个模型都有自己的专用容器，您可以分配一定数量的硬件，并按模型进行扩展。这使我们能够在单个端点后面托管多个模型，同时优化成本和性能。

对于今天的文章，我们将探讨如何构建一个多功能的由生成式 AI 驱动的聊天机器人，该机器人具备问答和摘要功能。让我们快速了解一下我们将使用的一些工具：

+   **SageMaker 推理组件**：为了托管我们的模型，我们将使用[SageMaker 实时推理](https://docs.aws.amazon.com/sagemaker/latest/dg/realtime-endpoints.html)。在实时推理中，我们将使用推理组件功能来托管多个模型，并为每个模型分配硬件。如果您对推理组件不熟悉，请参阅我的入门文章[这里](https://medium.com/towards-data-science/hosting-multiple-llms-on-a-single-endpoint-32eda0201832)。

+   **[Streamlit](https://streamlit.io/)**：Streamlit 是一个开源的 Python 库，简化了 Web 开发。使用 Streamlit，我们将构建我们的问答和摘要的 ChatBot UI。如果你是 Streamlit 的新手，可以参考[Heiko Hotz 的](https://heiko-hotz.medium.com/)入门文章[这里](https://towardsdatascience.com/build-your-own-chatgpt-like-app-with-streamlit-20d940417389)，我们将使用其中的部分内容作为模板来构建我们的 UI。

+   **模型**

+   **问答模型**：对于聊天机器人的问答部分，我们将使用一个[Llama7B Chat 模型](https://huggingface.co/TheBloke/Llama-2-7B-Chat-fp16)。Llama7B Chat 专门针对基于聊天的对话进行了优化。我们将利用的模型服务器/容器是[AWS 大型模型推理（LMI）容器](https://docs.aws.amazon.com/sagemaker/latest/dg/large-model-inference-dlc.html)，由[DJL Serving](https://github.com/deepjavalibrary/djl-serving)提供支持。LMI 容器允许进行模型分区和其他优化，例如[批处理](https://aws.amazon.com/blogs/machine-learning/improve-throughput-performance-of-llama-2-models-using-amazon-sagemaker/)和[量化](https://huggingface.co/docs/optimum/concept_guides/quantization)。我们将使用现有的 LMI Llama 7B Chat 部署[示例](https://github.com/deepjavalibrary/djl-demo/blob/2a5152f578f5954b8b68acdee18eed4e2a75c81f/aws/sagemaker/large-model-inference/sample-llm/rollingbatch_llama_7b_chat.ipynb)来构建我们的模型工件。**——摘要模型**：为了总结聊天对话，我们将使用由[Karthick Kaliannan Neelamohan](https://huggingface.co/knkarthick)（[Apache 2.0 许可证](https://choosealicense.com/licenses/apache-2.0/)）提供的开源微调[HuggingFace Hub 模型](https://huggingface.co/knkarthick/MEETING_SUMMARY)。基础模型是 BART，并且已经在流行的[SAMSUM](https://huggingface.co/datasets/samsum)和[DIALOGSUM](https://huggingface.co/datasets/knkarthick/dialogsum)数据集上进行了微调。如果你有自己的模型和数据，你也可以自行进行微调。

现在我们已经了解了我们将要工作的不同组件，让我们直接进入示例！

**注意**：本文[文章](https://aws.amazon.com/blogs/machine-learning/part-2-model-hosting-patterns-in-amazon-sagemaker-getting-started-with-deploying-real-time-models-on-sagemaker/)假设对 Python、LLM 和 Amazon SageMaker 推理有中级理解。我建议您阅读这篇文章以开始使用 Amazon SageMaker 推理。

**免责声明**：我是 AWS 的机器学习架构师，我的观点仅代表个人。

## 目录

1.  设置与端点创建

1.  推理组件部署 a. Llama7B Chat 推理组件创建 b. BART 摘要推理组件创建

1.  Streamlit UI 创建与演示

1.  其他资源与结论

## 1. 设置与端点创建

对于开发，我们将在[SageMaker Studio](https://aws.amazon.com/sagemaker/studio/)上的 ml.c5.xlarge 实例上使用 conda_python3 内核进行工作。为了创建我们的 SageMaker 端点和推理组件，我们将使用[AWS Boto3 Python SDK 和高级 SageMaker Python SDK](https://towardsdatascience.com/sagemaker-python-sdk-vs-boto3-sdk-45c424e8e250)。

```py
import boto3
import sagemaker
import time
from time import gmtime, strftime

#Setup
client = boto3.client(service_name="sagemaker")
runtime = boto3.client(service_name="sagemaker-runtime")
boto_session = boto3.session.Session()
s3 = boto_session.resource('s3')
region = boto_session.region_name
sagemaker_session = sagemaker.Session()
bucket = sagemaker_session.default_bucket()
role = sagemaker.get_execution_role()
print(f"Role ARN: {role}")
print(f"Region: {region}")

# client setup
s3_client = boto3.client("s3")
sm_client = boto3.client("sagemaker")
smr_client = boto3.client("sagemaker-runtime")
```

在创建推理组件之前，我们首先需要创建一个 SageMaker 实时端点。在这里，我们指定实例类型、数量，并在端点级别启用托管自动扩展。

注意，这与在模型/推理组件级别启用自动扩展是不同的。在那里，您可以针对每个推理组件应用自动扩展策略来扩展模型副本的数量。每个模型副本保留分配给推理组件的硬件数量。对于端点级别的托管自动扩展，您需要确保有足够的计算能力来处理在推理组件级别启用的扩展。**您也可以在端点级别定义自己的自动扩展策略，但请注意，由于组件和端点级别策略之间可能存在冲突，所以需要谨慎操作。**

```py
# Container Parameters, increase health check for LLMs: 
variant_name = "AllTraffic"
instance_type = "ml.g5.12xlarge" # 4 GPUs available per instance
model_data_download_timeout_in_seconds = 3600
container_startup_health_check_timeout_in_seconds = 3600

# Setting up managed AutoScaling at endpoint level
initial_instance_count = 1
max_instance_count = 2
print(f"Initial instance count: {initial_instance_count}")
print(f"Max instance count: {max_instance_count}")
```

我们还启用了容器级别参数来处理大型语言模型（LLMs），并启用了[最突出请求（LOR）路由](https://aws.amazon.com/blogs/machine-learning/minimize-real-time-inference-latency-by-using-amazon-sagemaker-routing-strategies/)。

```py
# Endpoint Config Creation
endpoint_config_response = client.create_endpoint_config(
    EndpointConfigName=epc_name,
    ExecutionRoleArn=role,
    ProductionVariants=[
        {
            "VariantName": variant_name,
            "InstanceType": instance_type,
            "InitialInstanceCount": 1,
            "ModelDataDownloadTimeoutInSeconds": model_data_download_timeout_in_seconds,
            "ContainerStartupHealthCheckTimeoutInSeconds": container_startup_health_check_timeout_in_seconds,
            "ManagedInstanceScaling": {
                "Status": "ENABLED",
                "MinInstanceCount": initial_instance_count,
                "MaxInstanceCount": max_instance_count,
            },
            # can set to least outstanding or random: https://aws.amazon.com/blogs/machine-learning/minimize-real-time-inference-latency-by-using-amazon-sagemaker-routing-strategies/
            "RoutingConfig": {"RoutingStrategy": "LEAST_OUTSTANDING_REQUESTS"},
        }
    ],
)

#Endpoint Creation
endpoint_name = "ic-ep-chatbot" + strftime("%Y-%m-%d-%H-%M-%S", gmtime())
create_endpoint_response = client.create_endpoint(
    EndpointName=endpoint_name,
    EndpointConfigName=epc_name,
)
print("Endpoint Arn: " + create_endpoint_response["EndpointArn"])
```

一旦创建了端点，我们就可以添加代表我们两个不同模型的两个推理组件。

## 2. 推理组件部署

推理组件代表单个模型容器。通常，要创建推理组件，您可以引用[SageMaker 模型对象](https://sagemaker.readthedocs.io/en/stable/api/inference/model.html)并继承模型数据和容器信息。除了这些信息外，您还可以添加您分配的计算能力和模型的副本数。每个副本将具有您最初分配给推理组件的相同计算能力。

### a. Llama7B Chat 推理组件创建

对于 Llama7B Chat，我们将使用由 DJL Serving 提供的 LMI 容器。使用 LMI 容器，您可以指定一个 serving.properties 文件，该文件指定了您正在使用的模型以及任何其他优化，如批处理和量化。

```py
engine=MPI
option.model_id=TheBloke/Llama-2-7B-Chat-fp16
option.task=text-generation
option.trust_remote_code=true
option.tensor_parallel_degree=1
option.max_rolling_batch_size=32
option.rolling_batch=lmi-dist
option.dtype=fp16
```

"model_id"参数指定了我们正在使用的模型。在这种情况下，模型权重是从指定的 HuggingFace 模型 ID 中提取的。如果您有一个自定义微调模型，您可以指定这些模型权重的 S3 路径。除了这个服务文件外，如果您有任何自定义的预处理/后处理或自己的模型加载逻辑，您还可以指定一个推理脚本。一旦配置完成，您就可以创建一个 model.tar.gz 文件，就像为 SageMaker 模型对象指定容器一样（托管或您自己的）。

```py
%%sh
# create tarball
mkdir mymodel
rm mymodel.tar.gz
mv serving.properties mymodel/
mv model.py mymodel/
tar czvf mymodel.tar.gz mymodel/
rm -rf mymodel
```

```py
# retreive image
image_uri = sagemaker.image_uris.retrieve(
        framework="djl-deepspeed",
        region=sagemaker_session.boto_session.region_name,
        version="0.26.0"
    )
print(f"Image being used: {image_uri}")

# create sagemaker model object
from sagemaker.utils import name_from_base
llama_model_name = name_from_base(f"Llama-7b-chat")
print(llama_model_name)

create_model_response = sm_client.create_model(
    ModelName=llama_model_name,
    ExecutionRoleArn=role,
    PrimaryContainer={"Image": image_uri, "ModelDataUrl": code_artifact},
)
model_arn = create_model_response["ModelArn"]

print(f"Created Model: {model_arn}")
```

对于推理组件，我们可以从 SageMaker 模型对象中继承这些元数据。此外，我们还需要指定计算需求和副本数量。在这种情况下，对于 Llama7B Chat，我们指定每个副本使用单个 GPU。

```py
llama7b_ic_name = "llama7b-chat-ic" + strftime("%Y-%m-%d-%H-%M-%S", gmtime())
variant_name = "AllTraffic"

# llama inference component reaction
create_llama_ic_response = sm_client.create_inference_component(
    InferenceComponentName=llama7b_ic_name,
    EndpointName=endpoint_name,
    VariantName=variant_name,
    Specification={
        "ModelName": llama_model_name,
        "ComputeResourceRequirements": {
            # need just one GPU for llama 7b chat
            "NumberOfAcceleratorDevicesRequired": 1,
            "NumberOfCpuCoresRequired": 1,
            "MinMemoryRequiredInMb": 1024,
        },
    },
    # can setup autoscaling for copies, each copy will retain the hardware you have allocated
    RuntimeConfig={"CopyCount": 1},
)

print("IC Llama Arn: " + create_llama_ic_response["InferenceComponentArn"])
```

一旦创建了推理组件，我们可以通过指定推理组件名称作为标题来运行一个示例推理。

```py
import json
content_type = "application/json"
chat = [
  {"role": "user", "content": "Hello, how are you?"},
  {"role": "assistant", "content": "I'm doing great. How can I help you today?"},
  {"role": "user", "content": "I am software engineer looking to learn more about machine learning."},
]

payload = {"chat": chat, "parameters": {"max_tokens":256, "do_sample": True}}
response = smr_client.invoke_endpoint(
    EndpointName=endpoint_name,
    InferenceComponentName=llama7b_ic_name, #specify IC name
    ContentType=content_type,
    Body=json.dumps(payload),
    )
result = json.loads(response['Body'].read().decode())
print(type(result['content']))
print(type(result))
```

### b. BART 摘要推理组件创建

BART 推理组件的创建将与 Llama7B Chat 组件非常相似。这里的主要区别是我们将使用不同的容器，因此模型数据的打包和 [image_uri](https://aws.plainenglish.io/how-to-retrieve-amazon-sagemaker-deep-learning-images-ff4a5866299e) 将会有所不同。在这种情况下，我们使用 HuggingFace PyTorch 图像，并指定我们正在解决的 HuggingFace 模型 ID 和 NLP 任务。

```py
from sagemaker.utils import name_from_base

bart_model_name = name_from_base(f"bart-summarization")
print(bart_model_name)

# replace with your region if needed
hf_transformers_image_uri = '763104351884.dkr.ecr.us-east-1.amazonaws.com/huggingface-pytorch-inference:1.13.1-transformers4.26.0-cpu-py39-ubuntu20.04'

# env variables
env = {'HF_MODEL_ID': 'knkarthick/MEETING_SUMMARY',
      'HF_TASK':'summarization',
      'SAGEMAKER_CONTAINER_LOG_LEVEL':'20',
      'SAGEMAKER_REGION':'us-east-1'}

create_model_response = sm_client.create_model(
    ModelName=bart_model_name,
    ExecutionRoleArn=role,
    # in this case no model data point directly towards HF Hub
    PrimaryContainer={"Image": hf_transformers_image_uri, 
                      "Environment": env},
)
model_arn = create_model_response["ModelArn"]
print(f"Created Model: {model_arn}")
```

我们再次将创建的 SageMaker 模型对象传递给推理组件，并指定模型所需的硬件。

```py
bart_ic_name = "bart-summarization-ic" + strftime("%Y-%m-%d-%H-%M-%S", gmtime())
variant_name = "AllTraffic"

# BART inference component reaction
create_bart_ic_response = sm_client.create_inference_component(
    InferenceComponentName=bart_ic_name,
    EndpointName=endpoint_name,
    VariantName=variant_name,
    Specification={
        "ModelName": bart_model_name,
        "ComputeResourceRequirements": {
            # will reserve one GPU
            "NumberOfAcceleratorDevicesRequired": 1,
            "NumberOfCpuCoresRequired": 8,
            "MinMemoryRequiredInMb": 1024,
        },
    },
    # can setup autoscaling for copies, each copy will retain the hardware you have allocated
    RuntimeConfig={"CopyCount": 1},
)

print("IC BART Arn: " + create_bart_ic_response["InferenceComponentArn"])
```

一旦创建了两个推理组件，我们可以在 SageMaker Studio UI 中可视化它们：

![推理组件（作者截图）](img/59f3475d8496c6b535f30a6a29b157c7.png)

推理组件（作者截图）

## 3. Streamlit UI 创建与演示

现在我们已经创建了 SageMaker 端点和推理组件，我们可以在 [Streamlit 应用程序](https://docs.streamlit.io/get-started) 中将它们全部连接起来。我们为我们的端点和推理组件设置环境变量，以便稍后用于调用。

```py
import json
import os
import streamlit as st
from streamlit_chat import message
import boto3

smr_client = boto3.client("sagemaker-runtime")
os.environ["endpoint_name"] = "enter endpoint name here"
os.environ["llama_ic_name"] = "enter llama IC name here"
os.environ["bart_ic_name"] = "enter bart IC name here"
```

我们还设置了 [Streamlit 会话状态](https://docs.streamlit.io/library/api-reference/session-state) 变量，以保留用户输入、模型输出和聊天对话。我们创建了一个清除按钮来清空我们的对话，当点击此按钮时，我们将重置我们定义的状态变量。

```py
# session state variables store user and model inputs
if 'generated' not in st.session_state:
    st.session_state['generated'] = []
if 'past' not in st.session_state:
    st.session_state['past'] = []
if 'chat_history' not in st.session_state:
    st.session_state['chat_history'] = []

# clear button
clear_button = st.sidebar.button("Clear Conversation", key="clear")
# reset everything upon clear
if clear_button:
    st.session_state['generated'] = []
    st.session_state['past'] = []
    st.session_state['chat_history'] = []
```

我们创建了一个提交按钮来获取用户输入，点击此按钮后，我们将调用我们的 Llama7B Chat 模型。

```py
 if submit_button and user_input:
            st.session_state['past'].append(user_input)
            model_input = {"role": "user", "content": user_input}
            st.session_state['chat_history'].append(model_input)
            payload = {"chat": st.session_state['chat_history'], "parameters": {"max_tokens":400, "do_sample": True,
                                                                                "maxOutputTokens": 2000}}
            # invoke llama
            response = smr_client.invoke_endpoint(
                EndpointName=os.environ.get("endpoint_name"),
                InferenceComponentName=os.environ.get("llama_ic_name"), #specify IC name
                ContentType="application/json",
                Body=json.dumps(payload),
            )
            full_output = json.loads(response['Body'].read().decode())
            print(full_output)
            display_output = full_output['content']
            print(display_output)
            st.session_state['chat_history'].append(full_output)
            st.session_state['generated'].append(display_output)
```

如果我们使用以下命令启动我们的应用程序，我们将看到 UI，并且可以看到我们的问答聊天模型正在运行。

```py
streamlit run app.py
```

![UI（作者截图）](img/f6ee97f67819ef409d8ce25cf36abc81.png)

UI（作者截图）

在旁边，我们还创建了一个总结按钮：

```py
summarize_button = st.sidebar.button("Summarize Conversation", key="summarize")
```

![总结按钮（作者截图）](img/7168249a2f4c32061a7d01cf1190767e.png)

总结按钮（作者截图）

在摘要之后，我们将调用微调的 BART 模型。请注意，对于 BART 模型，我们希望输入以模型可以理解的形式结构化，类似于以下内容：

![BART 模型示例输入（作者截图）](img/e49d503827d913c8b058611ad0e98d96.png)

BART 模型示例输入（作者截图）

我们捕获整个模型对话，包括输入和输出，存储在我们的 "chat_history" 状态变量中，并对其进行格式化以供模型调用 BART 推理组件。

```py
# for summarization
if summarize_button:
    st.header("Summary")
    st.write("Generating summary....")
    chat_history = st.session_state['chat_history']
    text = ''''''
    for resp in chat_history:
        if resp['role'] == "user":
            text += f"Ram: {resp['content']}n"
        elif resp['role'] == "assistant":
            text += f"AI: {resp['content']}n"
    summary_payload = {"inputs": text}
    summary_response = smr_client.invoke_endpoint(
        EndpointName=os.environ.get("endpoint_name"),
        InferenceComponentName=os.environ.get("bart_ic_name"), #specify IC name
        ContentType="application/json",
        Body=json.dumps(summary_payload),
    )
    summary_result = json.loads(summary_response['Body'].read().decode())
    summary = summary_result[0]['summary_text']
    st.write(summary)
```

![总结（作者截图）](img/cd25fa8c5fa68199565158095e3a1f54.png)

总结（作者截图）

## 4. 其他资源与结论

> [**GenAI-Samples/Multi-Purpose-Chatbot at master · RamVegiraju/GenAI-Samples**](https://github.com/RamVegiraju/GenAI-Samples/tree/master/Multi-Purpose-Chatbot)

整个示例的代码可以在上面的链接中找到。我希望这篇文章能作为一个很好的例子，展示您如何以成本和性能高效的方式利用多个 LLMs 来应对现实世界的应用场景。

请继续关注更多关于 GenAI/AWS 的文章以及对我们上述讨论主题的深入探讨。一如既往，感谢您的阅读，并请随时留下任何反馈。

* * *

*如果您喜欢这篇文章，请随时在 [LinkedIn](https://www.linkedin.com/in/ram-vegiraju-81272b162/) 上与我联系，并订阅我的 Medium [通讯](https://ram-vegiraju.medium.com/subscribe)。
