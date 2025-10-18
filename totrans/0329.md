# 使用 AWS SageMaker 端点部署模型 – 步步为营的实施

> 原文：[`towardsdatascience.com/deploy-models-with-aws-sagemaker-endpoints-step-by-step-implementation-1700316afd1d`](https://towardsdatascience.com/deploy-models-with-aws-sagemaker-endpoints-step-by-step-implementation-1700316afd1d)

![由 Ayla Verschueren 在 Unsplash 上拍摄的照片](img/a9e89c544d6d3c376711f200bad62338.png)

照片由 [Ayla Verschueren](https://unsplash.com/@moob?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/white-and-brown-long-coated-dog-lying-on-black-laptop-computer-V4YuRB6o7R4?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 上拍摄

在离线实验中，我们习惯于测试各种机器学习模型，训练和/或微调它们，然后使用它们进行预测（即推理）。现在想象一下，我们想要超越仅仅进行离线实验，并让我们的客户能够访问我们惊人的模型，以便他们也可以使用它们进行预测。在这种情况下，我们可以将我们的模型“部署”到 SageMaker 的“端点”。然后我们的客户可以向部署的端点发送请求并接收实时预测。这些端点提供某些好处，包括：

1.  **访问性：** 端点只是一个托管模型（或部署）的网址。因此，我们可以像使用任何其他网址一样使用它，我们可以发送请求（即有效负载）并接收响应（即模型预测）。

1.  **可扩展性：** 一旦创建端点，亚马逊/AWS 将负责分配必要的计算资源来服务我们的客户。例如，假设我的笔记本电脑只能每秒处理 10 个请求，但我预计每秒将有 10,000 个客户请求。AWS 将扩展端点并配置足够的硬件来支持每秒 10,000 个客户请求。

1.  **持久性：** 一旦 SageMaker 端点被部署，它将继续可用于实时推理，直到我们决定停止端点。回到前面提到的我们的笔记本电脑例子，我们无法一直保持笔记本电脑开启运行，但 AWS 会负责保持端点活跃，只要我们愿意，并且当然愿意为此付费！

1.  **未来证明性：** 想象一下，我们继续在离线状态下对我们的模型进行工作，并在几个月内提出一个更好的模型。然后我们可以部署我们模型的一个更新版本到端点，而无需对我们的客户推理管道进行重大更改。

现在我们对端点更加熟悉了，让我们开始创建一个端点！

* * *

## 将部署什么模型？

这些天我一直在玩一些评估机器翻译质量的模型，因此，我已经选择其中一个模型进行部署。总体部署过程不会因使用的模型而显著变化，因此这个逐步指南对您选择的模型仍然有用。

具体来说，我将部署一个名为[COMET](https://unbabel.github.io/COMET/html/models.html)的神经机器翻译评估模型。这个模型的工作方式是接收一对句子，我将称之为“源”和其“翻译”。然后模型审查源和翻译，并将一个介于 0 到 1 之间的数字分配给翻译，代表翻译的“质量”，其中 1 表示完美的翻译，0 表示非常差的翻译。模型的工作原理对于本教程的目的并不重要，我们将在教程中查看实际结果，但非常粗略地，我们可以将 COMET 视为一个在大规模高质量翻译语料库上训练过的神经网络，因此可以判断/评分翻译的质量。

在此之后，让我们开始实际的实现，包括以下四个步骤：

1.  **准备：** 包括创建模型工件和部署所需的数据结构

1.  **本地测试：** 确保我们的代码在部署前在本地按预期运行

1.  **部署端点：** 包括设置 SageMaker 环境以部署并将模型工件上传到 S3

1.  **调用部署的端点：** 包括调用端点并将结果与本地测试进行比较

* * *

## 1. 准备

注意，我正在使用 Amazon SageMaker 笔记本，但您可以使用您正常的代码编辑器。让我们首先安装一些在实现过程中将很有用的包：

```py
%%sh

pip install --upgrade pip

pip install unbabel-comet==2.2.2 -q

pip install protobuf==3.20.* -q
```

我还包含了我环境中一些包的版本供参考，以防您需要其中任何一种。

```py
torch: 2.0.0
python: 3.10.8
transformers: 4.43.1
sagemaker: 2.154.0
boto3: 1.26.132
sentencepiece: 0.1.99
```

### 1.1. 下载模型工件

作为第一步，我们从[Unbabel 的网站](https://unbabel.github.io/COMET/html/models.html)下载模型，该网站是该模型的创建者，如下所示：

```py
!wget https://unbabel-experimental-models.s3.amazonaws.com/comet/wmt20/wmt20-comet-qe-da.tar.gz
```

### 1.2. 提取模型工件

现在我们已经下载了模型，我们可以按照以下方式提取它们（从概念上讲，这就像解压一个压缩文件）。

```py
%%sh

tar -xvzf wmt20-comet-qe-da.tar.gz

ls -l
```

### 1.3. 创建`inference.py`

为了部署您自己的模型，您可以包含`inference.py`文件以及与您要部署的模型相关的需求。为了本文的演示目的，我已经包含了以下内容作为我的`inference.py`。这是运行以从现有模型创建预测的主要 Python 代码。

```py
# import libraries
import os
import logging
import time
import json

import comet
from comet import load_from_checkpoint
from typing import Dict, Any

# Configure logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Load the model
def model_fn(model_dir):
    logger.info("Loading model from directory: %s", model_dir)
    model_path = os.path.join(model_dir, 'wmt20-comet-qe-da', 'checkpoints', 'model.ckpt')
    model = load_from_checkpoint(model_path)
    logger.info("Model loaded successfully")
    return model

# Deserialize the request body
def input_fn(request_body, request_content_type):
    logger.info("Deserializing the input data")
    if request_content_type == "application/json":
        data_dict = json.loads(request_body)
        logger.info("Input data deserialized successfully")
        return data_dict
    else:
        message = f"Unsupported content type: {request_content_type}"
        logger.error(message)
        raise ValueError(message)

# Generate prediction
def predict_fn(input_data: Dict[str, str], model: Any):
    logger.info("Generating prediction")
    data = [{"src": input_data['src'], "mt": input_data['mt']}]
    start_time = time.time()
    model_output = model.predict(data)
    elapsed_time = time.time() - start_time

    # Print the model output for debugging
    logger.info(f"Model output[0]: {model_output[0]}")
    logger.info(f"Type of model output[0]: {type(model_output[0])}")

    return {"predictions": model_output[0][0]}

# Serialize the prediction result
def output_fn(prediction, content_type):
    logger.info("Serializing the prediction result")
    if content_type == "application/json":
        logger.info("Returning JSON string")
        return prediction
    else:
        message = f"Unsupported content type: {content_type}"
        logger.error(message)
        raise ValueError(message)
```

理解上述代码中发生的事情对于本次演示不是必要的，但非常粗略地讲，它加载 COMET 模型，然后读取将要评估的源和翻译。然后脚本使用 COMET 模型评估翻译，并返回一个介于 0 和 1 之间的分数，正如我们之前讨论的那样。

如果你正在遵循完全相同的示例，只需创建一个名为 `inference.py` 的文件，并将上面的内容复制粘贴到该文件中并保存。

### 1.4. 目录结构

我将主要依赖官方 [SageMaker PyTorch SDK](https://sagemaker.readthedocs.io/en/stable/frameworks/pytorch/using_pytorch.html#model-directory-structure) 指令来撰写这篇文章，并且正如他们所指示的，我们需要创建以下目录结构：

```py
model.tar.gz/
|- model.pth
|- code/
  |- inference.py
  |- requirements.txt
```

这意味着将有一个名为 `model.tar.gz` 的主目录，其中包含一个包含模型（例如 `model.pth`）的文件和一个名为 `code` 的子目录，该子目录随后包含两个文件。其中一个文件是名为 `inference.py` 的 Python 文件，它将执行模型，另一个文件名为 `requirements.txt`，正如其名称所暗示的，它包含在此练习中使用的需求或其他库。

从上面的内容中汲取灵感，让我们继续创建一个名为 `inference` 的主目录，并将文件/目录移动到以下我展示的结构：

```py
├── inference/
│   ├── code/
│   │   ├── inference.py 
│   │   ├── requirements.txt
│   ├── wmt20-comet-qe-da/
│   │   ├── checkpoints/
│   │   │   ├── model.ckpt
│   │   ├── hparams.yaml
├── model.tar.gz # we will create this in the next step
├── wmt20-comet-qe-da.tar.gz # we downloaded this earlier
```

让我们解释一下 `inference` 目录中的内容，以确保每个人都能按照说明进行操作：

`code` 子目录包括我们在上一步创建的 `inference.py` 文件和 `requirements.txt` 文件。请在 `requirements.txt` 文件中包含以下内容：

```py
unbabel-comet==2.2.2
```

这一行指定了我们将在推理中使用的 COMET 模型的版本。

让我们继续描述目录结构。下一个子目录名为 `wmt20-comet-qe-da`，其中包含上述 1.2 步骤中提取的文件。换句话说，它应该已经在那里，但请确保目录结构与我所展示的一致。

接下来重要的文件是 `model.tar.gz`，这是一个包含所有我们的模型文件的 tar 文件。我们将在下一步创建这个文件，但我想展示它应该位于何处，所以我将其包含在结构中。

最后，最后一个文件是 `wmt20-comet-qe-da.tar.gz`，这是我们之前下载并提取的模型文件。那个文件并不重要，因为我们已经使用过它了，但你可能仍然在你的目录中保留它。

到目前为止，最困难的部分已经完成，我们有了正确文件和目录的正确结构，可以继续将所有内容放入一个文件中进行部署了！

### 1.5. 创建 `model.tar.gz`

正如我们在数据结构中看到的，我们将所有内容封装到一个文件中，并将其命名为 `model.tar.gz`，这样我们就可以将这个文件部署到 SageMaker。所以让我们按照以下步骤创建 `model.tar.gz`：

```py
%%sh

cd inference

tar -czvf ../model.tar.gz .
```

注意，上述命令将创建一个包含 `inference` 目录中所有内容的 `model.tar.gz` 文件，并将其放在与 `inference` 目录相同的目录级别，这与我们之前描述的数据结构一致。

* * *

## 2\. 本地测试

这一步是可选的，但强烈推荐。这里的目的是在将 `inference.py` 文件部署到 SageMaker 端点之前，在本地测试该文件。如果这一步失败，已部署的端点将无法工作，所以我们首先确保我们的代码在本地是正确的，然后部署模型。

我使用以下代码在本地测试模型：

```py
# test_inference.py locally

from inference.code.inference import input_fn, output_fn, model_fn, predict_fn
import json

# Convert the dictionary to a JSON string
sample_json_string = json.dumps({
    "src": "This is a sample text to be translated.",
    "mt": "Dies ist ein zu übersetzender Beispieltext."
})

model_dir = './inference/'

# Test input_fn
deserialized_data = input_fn(sample_json_string, 'application/json')
print(f"Deserialized Data: {deserialized_data}")

# Test model_fn
model = model_fn(model_dir)
print("Model loaded successfully")

# Test predict_fn
prediction = predict_fn(deserialized_data, model)
print(f"Prediction: {prediction}")

# Test output_fn
serialized_data = output_fn(prediction, 'application/json')
print(f"Serialized Data: {serialized_data}")

print(f"type: {type(serialized_data)}")
```

以下是在本地运行此代码后我得到的结果：

```py
Serialized Data: {'predictions': 0.5172236561775208}
```

因此，COMET 模型给这个翻译分配了大约 51% 的分数。对于这个练习来说，对结果的理解并不重要。对于这一步，我们只想确保我们的代码在本地可以工作，这似乎是正确的。

现在我们已经验证了我们的代码在离线状态下可以工作，接下来让我们部署端点！

* * *

## 3\. 部署端点

### 3.1\. 设置 SageMaker

在这一步中，我们导入设置 SageMaker 所需的库，并将 `model.tar.gz` 模型工件上传到上述定义的 S3 位置，该位置将用于部署。

```py
# import libraries
import sagemaker
from sagemaker import get_execution_role
from sagemaker.pytorch import PyTorchModel
import boto3

# set up session, role and S3
sagemaker_session = sagemaker.Session()
role = get_execution_role()

bucket = sagemaker_session.default_bucket()
prefix = "sagemaker/comet/inference"

print(f"role: {role}")
print(f"s3://{bucket}/{prefix}")

# get region
session = boto3.session.Session()
print("Configured Region:", session.region_name)
```

以下脚本将 `model.tar.gz` 上传到上述定义的 S3 位置：

```py
# upload model.tar.gz to S3
model_artifact = sagemaker_session.upload_data(path='model.tar.gz', bucket=bucket, key_prefix=prefix)
print("model artifacts were uploaded to: {}".format(model_artifact))
```

现在环境已经设置好了，让我们部署模型。

### 3.2\. 部署

以下脚本将使用以下定义的实例大小部署模型。您可能可以访问其他实例大小。我已经验证了模型在这个实例上可以工作，但您可以自由地测试其他大小。您只需确保实例足够大，可以支持此模型。请注意，部署通常需要几分钟，所以您可以自由地散步并在稍后回来检查。

```py
# create a PyTorch model
pytorch_model = PyTorchModel(model_data=model_artifact,
                             role=role,
                             framework_version="2.0.0",
                             py_version='py310',
                             entry_point='inference.py',
                             source_dir='inference/code')

# deploy (will take several minutes)
predictor = pytorch_model.deploy(initial_instance_count=1, instance_type='ml.p3.2xlarge', wait=False)
```

* * *

## 4\. 调用已部署端点

几分钟后，我们的端点应该准备好了，但让我们验证一下。我们首先检索可用的端点名称，以防过去实验中在我们的账户中部署了多个端点。然后我们将验证我们的端点是否已成功创建，最后我们将调用端点以测试结果。

### 4.1\. 获取端点名称

以下代码返回 AWS 账户中正在使用的已部署端点的列表。换句话说，我们期望看到我们在本练习中部署的端点，以及过去使用同一 AWS 账户部署的任何其他端点名称，这些端点仍然在服务中（即仍在运行）。

```py
# import libraries
import boto3

# initiate sagemaker client and its response
sagemaker_client = boto3.client('sagemaker')

response = sagemaker_client.list_endpoints(
    MaxResults=20
)

# get the endpoint information
endpoints = response['Endpoints']

# print relevant portions
for endpoint in endpoints:
    print("Endpoint name:", endpoint['EndpointName'])
    print("Endpoint status:", endpoint['EndpointStatus'])
    print("Creation time:", endpoint['CreationTime'])
    print("Last modified time:", endpoint['LastModifiedTime'])
    print("-----")
```

结果应该类似于以下内容。请注意，第一个端点显示状态为“创建中”，第二个端点显示状态为“InService”。我包括了这两个状态供参考。正如名称所暗示的，当端点正在创建时，状态将是“创建中”，一旦创建并准备好，状态将显示为“InService”。

```py
Endpoint name: random-endpoint-name-1
Endpoint status: Creating
Creation time: 2024-08-28 17:21:13.381000+00:00
Last modified time: 2024-08-28 17:21:13.381000+00:00
-----
Endpoint name: random-endpoint-name-2
Endpoint status: InService
Creation time: 2024-08-27 21:47:47.011000+00:00
Last modified time: 2024-08-27 21:55:51.773000+00:00
-----
```

假设我们的端点实际上是上面仍在创建的那个，因此我们需要等待它准备好并处于 InService 状态。而不是手动使用上面的脚本检查，我们可以运行下面的脚本，每 30 秒自动运行一次，直到创建完成。

```py
# import libraries
import boto3
import time

# add endpoint name
endpoint_name = 'random-endpoint-name-1'

sagemaker_client = boto3.client('sagemaker')

def check_endpoint_status(endpoint_name):
    while True:
        response = sagemaker_client.list_endpoints(
            MaxResults=20
        )

        endpoints = response['Endpoints']

        for endpoint in endpoints:
            if endpoint['EndpointName'] == endpoint_name:
                print("Time:", time.strftime("%Y-%m-%d %H:%M:%S", time.gmtime()))
                print("Endpoint name:", endpoint['EndpointName'])
                print("Endpoint status:", endpoint['EndpointStatus'])
                print("Creation time:", endpoint['CreationTime'])
                print("Last modified time:", endpoint['LastModifiedTime'])
                print("-----")

                if endpoint['EndpointStatus'] == 'InService':
                    return

        time.sleep(30)

check_endpoint_status(endpoint_name)
```

一旦端点的状态显示为 "InService"，我们就可以继续调用它。

### 4.2. 调用端点

回想一下，我们本地测试了我们的代码以确保代码能够正常工作。在这里，我们将调用我们的端点，使用相同的有效载荷（即相同的源和翻译）并将端点的响应与我们本地测试中收到的响应进行比较。假设一切正常，我们期望看到相同的结果。

让我们使用下面的脚本调用端点。

```py
# import libraries
from sagemaker.predictor import Predictor
import json
import time

# start tracking time
t1 = time.time()

# Convert the dictionary to a JSON string
sample_input = json.dumps({
    "src": "This is a sample text to be translated.",
    "mt": "Dies ist ein zu übersetzender Beispieltext."
})

# Initialize the Predictor
predictor = Predictor(endpoint_name=endpoint_name)

# Invoke the endpoint
response = predictor.predict(sample_input, initial_args={"ContentType": "application/json"})

# Deserialize the response (assuming it's JSON)
result = json.loads(response.decode('utf-8'))

# stop tracking time
t2=time.time()

# calculate elapsed time 
elapsed_time = t2-t1

# Display the results
print(f'{result}n')

print(f'generated results in {round(elapsed_time, 1)} seconds.n')
```

下面是端点调用的结果：

```py
{'predictions': 0.5172236561775208}

generated results in 2.5 seconds.
```

如我们所预期，COMET 分数与我们的离线测试完全相同。此外，端点生成预测用了 2.5 秒。

***

## 结论

在这篇文章中，我们创建并组织了创建 SageMaker 端点所需的所有模型工件，并将其上传到 S3。然后我们使用 SageMaker 创建了一个端点。最后，我们调用了部署的端点，并将结果与我们的本地测试进行比较，以确保端点能够生成预期的结果。同样的整体方法可以用来创建其他 SageMaker 端点。

***

## 感谢阅读！

如果你觉得这篇文章有帮助，请在 Medium 上关注我并订阅，以接收我的最新文章！

（除非另有说明，所有图片均为作者所有。）
