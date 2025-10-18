# 利用 Apple Silicon 的 GPU 进行深度学习的 3 种方法

> 原文：[`towardsdatascience.com/3-ways-to-leverage-apple-silicons-gpu-for-deep-learning-2cbb5b268b76`](https://towardsdatascience.com/3-ways-to-leverage-apple-silicons-gpu-for-deep-learning-2cbb5b268b76)

Apple Silicon 带来了令人印象深刻的性能提升和出色的能效。但这些芯片也能用于深度学习吗？当然可以！

在本文中，我们将探讨 3 种方法，这些方法可以利用 Apple Silicon 的 GPU 来完成各种深度学习任务。

## 1. 在 PyTorch 中使用 MPS 后端

使用 GPU 进行深度学习最简单的方法是通过[金属性能着色器 (MPS)](https://pytorch.org/docs/stable/notes/mps.html)。MPS 扩展了[PyTorch](https://pytorch.org/)框架，以便在 Mac 上利用 GPU。

要使用 MPS 后端，您将需要：

+   macOS 12.3 或更高版本

+   Python 3.7 或更高版本

让我们创建一个脚本来检查 MPS 是否设置正确。首先，我们需要创建一个带有虚拟环境的目录并安装 PyTorch：

```py
mkdir mps_test
cd mps_test
python3 -m venv .venv
source .venv/bin/activate
pip install torch
```

接下来，我们将创建一个 Python 文件，`check.py`，包含以下代码：

```py
import torch

if __name__ == '__main__':
  # Check if MPS backend is available in PyTorch
  if torch.backends.mps.is_available():
      # Create a vector on the MPS device
      x = torch.ones(1, device='mps')
      print(x)
  else:
      print('MPS device not found.')
```

让我们运行它：

```py
python check.py
```

输出应该显示：

```py
tensor([1.], device='mps:0')
```

您现在可以在任何 PyTorch 代码中利用 MPS。通常，您会在许多 PyTorch 脚本中看到以下内容：

```py
model.to('cuda')
```

您可以用以下内容替换它：

```py
model.to('mps')
```

并享受在您的 Apple Silicon 上的 GPU 加速！

## 2. 使用 MLX 框架

[MLX](https://ml-explore.github.io/mlx)是用于 Apple Silicon 上机器学习的数组框架。它由苹果机器学习研究团队开发。MLX 受到了像[PyTorch](https://pytorch.org/)和[Jax](https://jax.readthedocs.io/en/latest/notebooks/quickstart.html)这样的框架的启发。Python API 紧密遵循[NumPy](https://numpy.org/)。

我们将使用[`github.com/ml-explore/mlx-examples`](https://github.com/ml-explore/mlx-examples)并训练一个用于[CIFAR](https://en.wikipedia.org/wiki/CIFAR-10)数据集的[CNN](https://en.wikipedia.org/wiki/Convolutional_neural_network)。

首先，本地克隆仓库并进入它，例如：

```py
git clone https://github.com/ml-explore/mlx-examples.git
cd mlx-examples
```

现在，让我们进入 CIFAR 文件夹，创建一个虚拟环境，并安装依赖项：

```py
cd cifar
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

现在，您可以简单地运行：

```py
python main.py --epochs 1
```

您应该看到与我类似的输出：

```py
Number of params: 0.2711 M
...
Epoch: 0 | avg. Train loss 1.527 | avg. Train acc 0.435 | Throughput: 1736.07 images/sec
Epoch: 0 | Test acc 0.534
```

上述命令使用了 GPU，如果您想看到 CPU 的表现，您可以运行：

```py
python main.py --cpu --epochs 1
```

结果显示 CPU 慢了**~100 倍**，1736.07 张图像/秒比 17.38 张图像/秒：

```py
Number of params: 0.2711 M
...
Epoch: 0 | avg. Train loss 1.518 | avg. Train acc 0.437 | Throughput: 17.38 images/sec
Epoch: 0 | Test acc 0.538
```

如您所见，使用 GPU 进行 CNN 的训练可以给您带来极大的性能提升。

## 3. 使用 CoreML

[CoreML](https://developer.apple.com/documentation/coreml)是苹果公司的一个机器学习框架，可以利用 CPU、GPU 或神经网络引擎来最大化性能。

我们将使用 ONNX 结合[insightface](https://github.com/deepinsight/insightface)包来进行人脸检测。我们将通过[onnxruntime-silicon](https://github.com/cansik/onnxruntime-silicon)包使用 CoreML 作为 ONNX 后端。请注意，目前仅支持 Python 3.8 到 3.11。

我们将在以下图像中检测人脸（[来源](https://unsplash.com/photos/man-sitting-beside-two-woman-on-gray-surface-rwF_pJRWhAI)）：

![我们将用于人脸检测的照片 | 来源](img/c8d7fb8e91388938216b84a188bd4872.png)

我们将用于人脸检测的照片 | [来源](https://unsplash.com/photos/man-sitting-beside-two-woman-on-gray-surface-rwF_pJRWhAI)

首先，让我们通过创建一个包含虚拟环境和安装所需软件包的文件夹来启动项目：

```py
mkdir face_detection
cd face_detection
python3 -m venv .venv
source .venv/bin/activate
pip install onnxruntime-silicon insightface
```

让我们创建一个名为 main.py 的文件，并包含以下代码：

```py
import cv2
import numpy as np
import requests
from insightface.app import FaceAnalysis

# Initialize the face detection tool
detector_app = FaceAnalysis(allowed_modules=['detection'], providers=['CoreMLExecutionProvider'])
detector_app.prepare(ctx_id=0)

if __name__ == '__main__':
    # Fetch the image and convert it to OpenCV format
    img_raw = requests.get(
        'https://unsplash.com/photos/rwF_pJRWhAI/download?ixid=M3wxMjA3fDB8MXxhbGx8fHx8fHx8fHwxNzA4ODU3MjI0fA&amp;force=true&amp;w=1920'
    ).content
    arr = np.asarray(bytearray(img_raw), dtype=np.uint8)
    img = cv2.imdecode(arr, -1)
    # Detect faces in the image
    faces = detector_app.get(img)
    # Draw a bounding box for each face
    for face in faces:
        left, top, width, height = (
            int(face.bbox[0]),
            int(face.bbox[1]),
            int(face.bbox[2] - face.bbox[0]),
            int(face.bbox[3] - face.bbox[1]),
        )
        cv2.rectangle(img, (left, top, width, height), color=(0, 0, 255), thickness=3)
    # Display the image with bounding boxes
    cv2.imshow('Output', img)
    key = cv2.waitKey(0)
    cv2.destroyAllWindows()
```

然后运行它：

```py
python main.py
```

您应该看到与我类似的输出：

![作者截图 | 基础图像来源](img/b079baf671bca77fee42e9139f7e9251.png)

由作者截图 | [来源](https://unsplash.com/photos/man-sitting-beside-two-woman-on-gray-surface-rwF_pJRWhAI) 的基础图像

就这样！我们已经成功使用 CoreML 实现了人脸检测。

## 结论

在这篇文章中，我们展示了使用各种框架和工具利用 Apple Silicon 进行深度学习任务的 3 种方法。如您所见，这真的非常简单！

如果您有任何问题，请随时在评论部分提问。感谢阅读！

## 参考文献

[`developer.apple.com/metal/pytorch/`](https://developer.apple.com/metal/pytorch/) [`pytorch.org/docs/stable/notes/mps.html`](https://pytorch.org/docs/stable/notes/mps.html)

[`github.com/ml-explore/mlx`](https://github.com/ml-explore/mlx)

[`developer.apple.com/documentation/coreml`](https://developer.apple.com/documentation/coreml) [`github.com/deepinsight/insightface`](https://github.com/deepinsight/insightface)
