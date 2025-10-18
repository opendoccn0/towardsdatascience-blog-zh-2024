# 使用 Docker 通过 API 进行 YOLO 推理

> 原文：[`towardsdatascience.com/yolo-inference-with-docker-via-api-cd6757ba614b`](https://towardsdatascience.com/yolo-inference-with-docker-via-api-cd6757ba614b)

![“使用 Docker 通过 API 进行 YOLO 推理”项目结构。图片由作者提供。](img/da4b917c2463d7def9e4ebdb6ad088d0.png)

"使用 Docker 通过 API 进行 YOLO 推理"项目结构。图片由作者提供。

* * *

> 如果您没有 Premium Medium 账户也要阅读这篇文章，可以通过这个友链进行阅读哦 🙂 [`www.learnml.wiki/yolo-inference-with-docker-via-api/`](https://www.learnml.wiki/yolo-inference-with-docker-via-api/)

## 简介

本文将解释如何使用 docker 在 YOLOv8 目标检测模型上运行推理，以及如何创建 REST API 以编排推理过程。为此，本文分为三个部分：如何运行 YOLOv8 推理、如何实现 API 以及如何在 Docker 容器中运行两者。

在本文中，将展示项目所需的所有概念和组件的代码实现。完整的代码也可以在[我的 GitHub 仓库](https://github.com/JavierMtz5/YOLOv8-docker)中找到。

为了更深入地了解代码及其结构，并能够通过几个命令轻松地使用 Docker 通过 REST API 进行推理，仓库中的[README 文件](https://github.com/JavierMtz5/YOLOv8-docker/blob/main/README.md)详细说明了要遵循的步骤，如何获取 API 文档以及项目的结构。

* * *

## YOLOv8 推理

YOLO 的诞生是为了解决训练时间和准确率平衡的难题，以及通过在单个步骤中结合目标定位和分类来实现目标检测，而不是分别进行，这些问题是当时最受欢迎的模型/架构所面临的**[1]**。由于本文不打算详细解释 YOLO 的工作原理，而是解释如何使用此模型进行目标检测，因此将省略 YOLO 架构背后的逻辑，以及其演变到 v8 模型的过程。

在本文中，我们不会从头开始实现 YOLOv8 架构的代码（这是一个非常复杂的架构，需要长时间和困难的实现），而是将使用[ultralytics Python 框架](https://docs.ultralytics.com/)。Ultralytics 支持多种 YOLO 模型，包括 YOLOv8 架构。它还提供了一个非常舒适且易于使用的 API，允许基于 YOLOv8 架构训练模型，以及最优地使用这些模型进行推理。

要加载模型，需要实例化*[ultralytics.YOLO](https://docs.ultralytics.com/models/yolov8/)*对象。该对象接收一个字符串作为参数，指示模型权重*.pt*文件的本地路径（.pt 是 PyTorch 格式，它是 YOLOv8 的默认格式）。为了让事情更加简单，ultralytics 库包含了不同架构和模型大小的预训练权重*.pt*文件（其性能比较可以在下表中看到），因此不需要在本地存储或训练权重来初始化模型。在本文中，将使用 ultralytics 库中包含的***yolov8m***权重加载 YOLOv8 模型，这些权重是在 COCO 数据集上预训练的，以在准确性和推理时间之间取得良好的平衡（见下表）。

![ultralytics 中可用的 YOLOv8 模型在 COCO 数据集上进行目标检测的性能指标。图像来自 2**

在 ultralytics 中可用的 YOLOv8 模型在 COCO 数据集上进行目标检测的性能指标。图像来自**[2**]。

```py
import ultralytics

# Load pre-trained weights on the YOLOv8 model
model = ultralytics.YOLO('yolov8m.pt')
```

模型加载后，可以通过传递图像或包含图像的目录路径到 YOLO 对象来运行推理。YOLO 的****call**()**函数，即使用 YOLO Python 对象作为可调用对象时执行的函数，也可以接收配置参数，例如置信度阈值、是否在推理后保存带有边界框的图像等（见[文档](https://docs.ultralytics.com/models/yolov8/)）。

由于稍后需要在 API 的后端对单个图像和批量图像进行推理，因此将创建两个函数：一个用于对单个图像进行推理，另一个用于批量推理。两个函数都将返回推理的解析结果，以便稍后将其用作 API 端点的响应。

```py
import json
from PIL import Image

def inference_on_path(imgs_path: str) -> List[Dict[str, Any]]:
    """
    Runs inference on the YOLOv8 architecture for the images available in the given path
    """
    results: ultralytics.engine.results.Results = model(source=imgs_path, show=False, conf=0.45)
    results_data = []
    for result in results:
        result_metadata = {
            'shape': result.orig_shape,
            'path': result.path,
            'detections': json.loads(result.tojson())
        }
        results_data.append(result_metadata)

    return results_data

def inference_on_img(img: Image) -> List[Dict[str, Any]]:
    """
    Runs inference on the YOLOv8 architecture for the given image
    """
    results: ultralytics.engine.results.Results = model(source=img, show=False, conf=0.45)
    result_data = json.loads(results[0].tojson())

    return result_data
```

如代码所示，ultralytics API 使得使用预训练的 YOLOv8 模型进行目标检测变得非常简单直观。

* * *

## API

定义推理函数后，必须开发 REST API，用户可以通过该 API 命令推理过程。API 将使用[FastAPI Python 库](https://fastapi.tiangolo.com/)开发，因为它允许快速轻松地创建 API，并包含非常好的文档，有助于学习过程。

为了保持文章和 API 的简单性，将开发 4 个端点，其输入和输出简要说明如下：

+   **检查 API 状态**：此端点不接收任何输入，将返回一个通用响应，因为它仅用于检查 API 是否正常工作。

+   **在图像批处理上运行推理**：此端点将接收一个目录的路径作为查询参数，并将返回目录中每个图像的推理结果。

+   **在单个图像上运行推理**：此端点将接收一个图像（作为字节数组）作为有效载荷，并将返回推理结果、运行推理的图像名称以及其字节数。

+   **返回可用于推理的图像列表**：此端点将接收一个目录的路径作为查询参数，并返回该目录内所有 JPG 和 PNG 图像的列表。

以下是对 API 开发的逐步解释，分为几个部分。

### **使用 FastAPI 初始化 API**

首先初始化一个 FastAPI 对象实例，稍后它将被包含在每个函数（端点）的装饰器中，以便将它们链接到 API。

```py
from fastapi import FastAPI

app = FastAPI()
```

### **定义端点**

端点被定义为 Python 函数，并添加了一个装饰器，除了将函数/端点链接到 API 外，还指示端点的路径或 URL。这些函数接受用户在 REST 调用中包含的信息作为参数，无论是作为查询参数还是作为有效载荷，并且必须以字典的形式返回端点响应。

**1. API 状态端点**

此端点是所有端点中最简单的，因为它只返回一个响应，表明 API 正在正确工作。即便如此，它仍然非常有用，因为如果所有端点在调用时都执行一些重要任务或处理，那么即使用户只想检查 API 是否工作，也需要消耗这些资源。由于此端点不执行任何复杂的过程，它提供了一种资源高效的检查 API 是否工作的方式。

```py
@app.get('/')
def home() -> Dict[str, Union[int, Dict[str, Any]]]:
    """Ping method for checking API status"""
    return {
        'status_code': 200,
        'data': {
            'api_health_status': 'OK'
        }}
```

**2. 批量推理端点**

此端点将调用在"**YOLOv8 推理**"部分实现和展示的运行图像批处理推理的函数。传递给推理函数的参数将是端点作为查询参数接收到的路径。

> 由于在查询字符串参数中不能使用字符"/"，因为它会被误认为是 URL 中端点的分隔符，因此路径值中所有的"/"字符都需要被替换为"$"（这是本文提供的解决方案，但"/"字符可以被替换为许多其他字符，或者路径也可以作为有效载荷而不是查询参数接收）。因此，由于端点期望用户在查询参数中使用"$"而不是"/"，因此有必要首先修改接收到的路径，将所有的"$"字符恢复为原始的"/"。

```py
from app.model.model import inference_on_path
from fastapi import Query

@app.get('/detect')
def detect(
    path: str = Query(..., description='Path to the images directory')
) -> Dict[str, Union[int, Dict[str, Any]]]:
    """
    Runs YOLO inference for all the images available in the path received as query parameter
    """
    path = path.replace('$', '/')

    # Run inference for the images on the given path 
    try:
        inference_results_data = inference_on_path(imgs_path=path)
    except Exception as err:
        print(f'An error occurred while trying to perform inference. {err}')
        return {
            'status_code': 500,
            'data': {}
        }

    return {
        'status_code': 200, 
        'data': {'inference_results': inference_results_data}
    }
```

**3. 单个图像推理端点**

此端点将调用在**YOLOv8 推理**部分实现和展示的单个图像推理函数。传递给推理函数的参数将是端点作为有效载荷接收的字节序列数组，将其转换为 PIL.Image 对象。

```py
from io import BytesIO
from app.model.model import inference_on_img
from fastapi import UploadFile, File

@app.post('/detect_img')
async def detect_img(
    img: UploadFile = File(...)
) -> Dict[str, Union[int, Dict[str, Any]]]:
    """Runs YOLO inference for the image received in the payload"""
    if not img:
        return {
            'status_code': 400, 
            'data': {'message': 'No upload file sent'}
        }

    # Convert the received image to PIL Image
    img_content = await img.read()
    image_stream = BytesIO(img_content)
    image = Image.open(image_stream)

    # Run inference on the received image
    try:
        inference_results_data = inference_on_img(img=image)
    except Exception as err:
        print(f'An error occurred while trying to perform inference. {err}')
        return {
            'status_code': 500,
            'data': {}
        }

    return {
        'status_code': 200, 
        'data': {
            'image_name': img.filename,
            'image_size': img.size,
            'inference_results': inference_results_data
    }}
```

**4. 可用镜像获取端点**

对于此端点，路径字符串中接收到的查询参数中的字符"$"被"/"替换，正如**/detect**端点一样，然后返回给定目录内所有扩展名为.jpg 和.png 的文件列表。

```py
@app.get('/images')
def get_available_images(
    path: str = Query(..., description='The path to search for images')
) -> Dict[str, Union[int, Dict[str, Any]]]:
    """Returns the list of available PNG and JPG image files in the path received as query parameter"""
    available_images = []
    path = path.replace('$', '/')

    # Retrieve all images available for inference (JPG and PNG)
    if os.path.exists(path):
        available_images = [filename for filename in os.listdir(path) if filename.endswith(('.png', '.jpg'))]
        return {
            'status_code': 200,
            'data': {
                'available_images': available_images, 
                'size': len(available_images)
        }}

    return {
        'status_code': 400, 
        'data': {
            'message': 'The provided path does not exist', 
            'size': 0
    }}
```

### 测试 API

一旦定义并实现了所有端点，API 必须经过测试以确保一切按预期工作。如果需要，API 的完整代码可在[GitHub 存储库](https://github.com/JavierMtz5/YOLOv8-docker)中的*[main.py](https://github.com/JavierMtz5/YOLOv8-docker/blob/main/app/main.py)*文件中找到。

```py
# Command for running the API with the repository code
fastapi run app/main.py --port 8080

# Command for running the API with custom code
fastapi run <path_to_api_code> --port 8080
```

当 API 启动后，可以通过地址[`0.0.0.0:8080/`](http://0.0.0.0:8080/)访问端点。以下是如何使用 Python 调用可用端点的示例，这些示例可以在[存储库的 README 文件](https://github.com/JavierMtz5/YOLOv8-docker/blob/main/README.md)中找到。

除了定义的端点外，FastAPI 还会在**/docs**端点自动生成 REST API 文档，这对于检查可用端点的输入和输出数据非常有用。

* * *

## Docker

现在推理函数已经集成到 REST API 中，是时候在 Docker 容器中运行一切了。这将使得应用程序在任何环境/计算机上运行都变得容易，无需担心依赖项或操作系统。

### 安装 NVIDIA Docker 运行时（仅用于带 GPU 的训练/推理）

要在 Docker 容器中启用 GPU 支持，将需要安装 NVIDIA Docker 运行时。以下安装命令是从[ultralytics 官方 Docker 指南](https://docs.ultralytics.com/guides/docker-quickstart/)中提取的。

```py
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
distribution=$(lsb_release -cs)
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

# Install NVIDIA Docker runtime
sudo apt-get update
sudo apt-get install -y nvidia-docker2

# Restart Docker service to apply changes
sudo systemctl restart docker
```

### 安装 Ultralytics Docker 镜像

为了使 docker 容器能够正确地与 ultralytics 一起工作，将使用 ultralytics 的官方 docker 镜像作为基础 docker 镜像。要下载最新镜像，请执行以下命令：

```py
sudo docker pull ultralytics/ultralytics:latest
```

### 在 Docker 容器中安装 Python 依赖项

**Ultralytics**的依赖问题通过使用 ultralytics 的 Docker 镜像作为基础镜像来解决，因此 Dockerfile 的第一行将是以下内容：

```py
FROM ultralytics/ultralytics:latest
```

需要包含在容器中的另一个依赖项是**fastapi**。为了在容器中安装库，创建一个包含要安装的库及其版本的 requirements.txt 文件（在这种情况下只是 fastapi，但创建 requirements.txt 文件增加了可伸缩性）。

requirements.txt 文件中包含的所有库（预期与 Dockerfile 在同一目录下）将通过在 Dockerfile 中添加以下行来安装到 docker 容器中：

```py
ENV APP_HOME /home/app
WORKDIR ${APP_HOME}

# Copy the requirements file and install dependencies
COPY ./requirements.txt ${APP_HOME}/requirements.txt
RUN pip install --no-cache-dir --upgrade -r ${APP_HOME}/requirements.txt
```

此外，请注意在这些行中定义了一个环境变量 _APP*HOME*，其值 */home/app* 被设置为容器的基准目录。

### 在 Docker 容器内复制代码

为了在 docker 容器内拥有本文开发的所有代码并能够执行它，将包含 API 代码和负责推理的功能的本地目录复制到容器的 workdir 中，*/home/app*。

```py
# Copy the app directory
# (the inference and api code is expected to be inside the app/ directory)
COPY ./app ${APP_HOME}/app
```

最后，Dockerfile 将包括在容器初始化时执行的命令，这将启动 API（命令与用于测试 API 的命令相同）。

```py
CMD ["fastapi", "run", "app/main.py", "--port", "8080"]
```

### 使数据对 Docker 容器可用

尽管 Dockerfile 已经完成，但一个问题仍未解决：如何将推理图像加载到容器中，以及如何使推理结果存储在计算机外部，即容器之外。为了解决这个问题，docker volumes 被挂载，以便容器中的给定目录实际上指向一个本地目录。这样，添加到或从给定容器目录中删除的任何内容也将添加到或从给定本地目录中删除，反之亦然。

由于本文我们希望使用本地目录作为数据/图像的源，因此将在本地目录和容器内部另一个目录之间挂载一个卷。这样，当应用程序在容器目录中查找图像时，实际上它是在查找挂载卷的本地目录中的图像。这使得事情变得简单得多，因为将无需与容器内部的目录交互来检查、删除或添加图像，因为所有这些都将本地可用。

关于推理结果，将挂载另一个卷以存储这些数据，因此当应用程序在容器内生成包含推理结果的文件时，这些文件也将本地可用。

在运行 Docker 容器时定义卷，在 *docker run* 命令中如下所示：

```py
docker run -v $LOCAL_INFERENCE_RESULTS_DIR:$CONTAINER_INFERENCE_RESULTS_DIR -v $LOCAL_DATA_DIR:$CONTAINER_DATA_DIR ${IMAGE_NAME}
```

### 测试 Docker 容器

对于测试 Docker 容器，[GitHub 仓库](https://github.com/JavierMtz5/YOLOv8-docker) 包含一个名为 ***start.sh*** 的 bash 脚本，该脚本可以用来从上面创建的 Dockerfile 构建 docker 镜像，然后从创建的 docker 镜像运行容器。此脚本在第一行设置了一些变量，用户必须根据其本地项目结构进行编辑。此外，在构建 docker 镜像和容器之前，此脚本将停止并删除任何以要创建的 docker 镜像相同的名称为基础镜像的容器，并删除任何与要创建的具有相同名称和标签的 docker 镜像。这样做是为了节省空间并便于 docker 资源管理。

要执行 bash 脚本，从 **start.sh** 脚本所在的目录运行：

```py
./start.sh
```

容器启动并运行后，API 应该能够正确启动，端点将像 API 测试期间一样可访问。

* * *

## 结论

Ultralytics 提供了一个非常完整且易于使用的库，它展示了迄今为止最先进的物体检测模型。与从头开始开发 YOLO 架构所涉及的复杂性相比，这使得 ultralytics 成为使用这些物体检测模型的最佳选择。此外，使用在 COCO 数据集上预训练的权重初始化 YOLOv8 模型，使得这项技术的使用变得更加容易，因为它在运行推理之前不需要大量的计算资源来训练模型。

关于 API，能够外部化推理命令，在处理物体检测模型时提供了很多灵活性。尽管在这篇文章中 API 是基于本地的，但它可以作为未来可能存在于本地网络或互联网上的 API 的基础，通过这些 API 可以创建一个具有大量计算能力的服务器，其中包含 API 的后端（推理过程），用户可以通过连接到该服务器来运行推理，而不需要本地有高计算资源。例如，这就是 ChatGPT 等产品的工作方式：它们在专用服务器上执行计算密集型的推理，并快速将结果返回给用户，用户只需要良好的互联网连接来快速接收推理结果。

最后，Docker 允许应用程序在任何计算机上轻松使用，无论操作系统、已安装的库或甚至 Python 版本如何，增加了多功能性和易用性。

* * *

## 参考文献

[1] Redmon, J., Divvala, S., Girshick, R. and Farhadi, A., 2016\. You only look once: Unified, real-time object detection. In *Proceedings of the IEEE conference on computer vision and pattern recognition* (pp. 779–788).

[2] Ultralytics YOLOv8 文档 [`docs.ultralytics.com/models/yolov8/`](https://docs.ultralytics.com/models/yolov8/)
