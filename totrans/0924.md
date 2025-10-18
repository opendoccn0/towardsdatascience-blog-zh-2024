# Python Poetry – 最佳数据科学依赖项管理工具？

> 原文：[`towardsdatascience.com/python-poetry-the-best-data-science-dependency-management-tool-cca260257dd5`](https://towardsdatascience.com/python-poetry-the-best-data-science-dependency-management-tool-cca260257dd5)

如果每当我遇到缺失的 Python 依赖项或版本不匹配时，我都能得到一美元，那么，我可能就不是百万富翁了，但你的意思我明白了。

依赖项管理是数据科学中一个常见问题，有许多潜在的解决方案。始终推荐使用 **虚拟环境**，但这只是开始。通常还需要跟踪已安装的包。**但它们的依赖项怎么办？**以及它们依赖项的依赖项？这是一个递归的噩梦。

[Poetry](https://python-poetry.org) 可能是你正在寻找的解决方案。它旨在成为一切依赖项管理相关事宜的一站式商店，甚至可以用于发布 Python 包。

今天，你将在本地构建一个简单的机器学习应用程序，然后将其推送到远程计算实例。如果 Poetry 能如其承诺的那样，远程设置应该只需运行一个 shell 命令即可。

* * *

## 如何开始使用 Poetry

Poetry 的小不便之处在于你不能从 `pip install` 命令开始。它需要一个额外的命令行工具。

### 安装 Poetry

而这个命令行工具被称为 [pipx](https://pipx.pypa.io/stable/installation/)。Mac 的安装说明相当直接（点击上述链接获取其他操作系统的说明）：

```py
brew install pipx
pipx ensurepath
sudo pipx ensurepath --global
```

一旦安装了 pipx，可以使用以下命令安装 Poetry：

```py
pipx install poetry
```

只是一点不便，但现在已经过去了。

### 创建一个新的 Poetry 项目

使用 `poetry new <name>` 命令初始化一个新的 Python 项目并创建一个相应命名的文件夹：

```py
poetry new ml-demo
```

![图像 1 - 新的 Poetry 项目输出（作者提供）](img/53ac052052256392df0a6333a760cf07.png)

图像 1 – 新的 Poetry 项目输出（作者提供）

这些是将会创建的文件：

![图像 2 - 目录结构（作者提供）](img/033fa0902c3fb37af0d808206dcd17e7.png)

图像 2 – 目录结构（作者提供）

现在需要你关注的文件是 `pyproject.toml`。它包含了你的应用程序的详细信息、外部依赖项以及所需的最小 Python 版本。

**如果你不想发布包**，在这个情况下你不想这么做，请将以下行添加到第一个块中：

```py
[tool.poetry]
package-mode = false
```

![图像 3 - pyproject.toml 文件（作者提供）](img/3908924fbb9c0e175765feb697f4d2de.png)

图像 3 – pyproject.toml 文件（作者提供）

如果你愿意，也可以删除 `tests` 和 `ml_demo` 文件夹。

安装几个依赖项后，我们将返回此文件。

## Python Poetry 在行动 – 一个机器学习应用程序示例

你的机器学习应用程序将是一个简单的决策树模型，基于 Iris 数据集训练，并通过多工作者的 FastAPI 服务提供。

您需要的任何依赖项都不是通过 `pip install` 安装的，而是通过 `poetry add` 命令安装的：

```py
poetry add numpy pandas scikit-learn fastapi gunicorn
```

![图像 4 - 安装 Python 包（图片由作者提供）](img/68c4b1f211b5f4f43fe11b496c318324.png)

图像 4 – 安装 Python 包（图片由作者提供）

这将在不存在的情况下创建虚拟环境，安装包并创建/更新 `poetry.lock` 文件：

![图像 5 - poetry.lock 文件（图片由作者提供）](img/9265d44c3798c7b31a9ac68fd2e37a9f.png)

图像 5 – poetry.lock 文件（图片由作者提供）

用简单的话说，锁文件处理了依赖管理的递归噩梦。

`pyproject.toml` 文件也进行了更新，但它只显示您明确安装的依赖项：

![图像 6— pyproject.toml 文件（2）（图片由作者提供）](img/cf7ab064381c5468c45542e67086fa6e.png)

图像 6— pyproject.toml 文件（2）（图片由作者提供）

目前一切顺利！

### Visual Studio Code 设置

当您开始在编辑器（如 VSCode）中编写 Python 代码时，您将面临一个令人烦恼的问题——**编辑器不知道如何找到新创建的虚拟环境**！

您也不需要这样做。

`poetry show -v` 命令列出虚拟环境的路径并显示其已安装的依赖项：

```py
poetry show -v
```

![图像 7 - 列出虚拟环境详细信息（图片由作者提供）](img/9eb87e5405c951782fbeddd30f03bf81.png)

图像 7 – 列出虚拟环境详细信息（图片由作者提供）

如果您只想获取环境的绝对路径，请选择此命令：

```py
poetry env info -p
```

![图像 8 - 打印 Python 环境的绝对路径（图片由作者提供）](img/9550529c91b75e92e6b7cf825f0da599.png)

图像 8 – 打印 Python 环境的绝对路径（图片由作者提供）

现在，在 Visual Studio Code（或任何其他编辑器）中，只需更改到您的 Python 解释器路径。复制上述命令返回的路径，并在末尾添加 `/bin/python3.<version>`。我使用的是 Python 3.12，因此需要附加的部分是 `/bin/python3.12`：

```py
/<path-to-environment>/bin/python3.<version>
```

![图像 9 - 设置 VSCode 解释器（图片由作者提供）](img/a1ed86802de025028becd9f86de4644e.png)

图像 9 – 设置 VSCode 解释器（图片由作者提供）

导入错误现在将消失。

### 机器学习应用程序

接下来是应用程序。创建一个 `utils/ml.py` 文件并复制以下代码：

```py
import os
import pickle
from sklearn.datasets import load_iris
from sklearn.tree import DecisionTreeClassifier

MODEL_PATH = "ml_models/iris.model"

def train_model() -> DecisionTreeClassifier:
    iris = load_iris()
    X = iris.data
    y = iris.target
    model = DecisionTreeClassifier()
    model.fit(X, y)
    return model

def save_model(model: DecisionTreeClassifier) -> bool:
    os.makedirs(os.path.dirname(MODEL_PATH), exist_ok=True)
    try:
        with open(MODEL_PATH, "wb") as f:
            pickle.dump(model, f)
        return True
    except Exception as e:
        print(f"An error occurred while saving the model: {e}")
        return False

def load_model() -> DecisionTreeClassifier:
    try:
        with open(MODEL_PATH, 'rb') as f:
            model = pickle.load(f)
        return model
    except Exception as e:
        print(f"An error occurred while loading the model: {e}")
        raise e

def predict(
        model: DecisionTreeClassifier, 
        sepal_length: float, 
        sepal_width: float, 
        petal_length: float, 
        petal_width: float
    ) -> dict:
    prediction = model.predict([[sepal_length, sepal_width, petal_length, petal_width]])
    prediction_str = ""
    match prediction:
        case 0:
            prediction_str = "setosa"
        case 1:
            prediction_str = "versicolor"
        case 2:
            prediction_str = "virginica"

    prediction_prob = model.predict_proba([[sepal_length, sepal_width, petal_length, petal_width]])
    return {
        "prediction": prediction_str,
        "prediction_probabilities": prediction_prob[0].tolist()
    }
```

这是一个简单的文件，包含几个函数来训练模型、进行单次预测以及将模型文件从磁盘读取/写入。

此外，创建 `main.py` 文件以测试功能：

```py
from utils.ml import train_model, save_model, load_model, predict

if __name__ == "__main__":
    model = train_model()
    did_save = save_model(model=model)
    if did_save:
        print("Model saved")
    loaded_model = load_model()
    pred = predict(
        model=loaded_model,
        sepal_length=4.2,
        sepal_width=3.1,
        petal_length=3.4,
        petal_width=4.1
    )
    print(pred)
```

要使用 Poetry 创建的虚拟环境，**您必须在运行 Python 脚本的命令前添加 `poetry run`**：

```py
poetry run python main.py
```

![图像 10 - 模型预测结果（图片由作者提供）](img/69a9189e5cb39c1c7d538b48762010f8.png)

图像 10 – 模型预测结果（图片由作者提供）

您将获得预测类和概率，因此可以安全地假设一切按预期工作。

### FastAPI 应用程序

最后，将 `main.py` 的内容替换为以下代码片段：

```py
import os
from fastapi import FastAPI
from pydantic import BaseModel
from utils.ml import train_model, save_model, load_model, predict

app = FastAPI()
model = None

# Request body for prediction
class IrisFeatures(BaseModel):
    sepal_length: float
    sepal_width: float
    petal_length: float
    petal_width: float

# Ensure the model is loaded on startup
@app.on_event("startup")
def startup_event():
    if not os.path.exists("ml_models/iris.model"):
        _model = train_model()
        did_save_model = save_model(model=_model)
        if did_save_model:
            print("Model trained and saved successfully.")
        else:
            print("Model training and saving failed.")
    global model
    model = load_model()

# The prediction endpoint
@app.post("/predict")
def make_prediction(iris: IrisFeatures):
    return predict(
        model=model,
        sepal_length=iris.sepal_length,
        sepal_width=iris.sepal_width,
        petal_length=iris.petal_length,
        petal_width=iris.petal_width
    )
```

应用启动时将创建或加载模型（取决于模型是否已存在），并在 `/predict` 端点公开预测功能。

为了进行最后的测试，通过 Gunicorn 运行 FastAPI 应用程序，并可选地增加工作进程的数量。在本地环境中这没有区别，但更改此参数将允许更多用户同时访问你的 API：

```py
poetry run gunicorn main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8500
```

![Image 11 - FastAPI 启动 (图片由作者提供)](img/ac4dbdaff553bd14d44043e69a7c5105.png)

图像 11 – FastAPI 启动 (图片由作者提供)

看起来应用正在运行，让我们来测试它：

![Image 12 - 模型预测结果 (2) (图片由作者提供)](img/3fa1bb06707114118b31b56f38323359.png)

图像 12 – 模型预测结果 (2) (图片由作者提供)

返回了正确的输出！现在，让我们将应用转移到新的环境中看看会发生什么。

## 在新环境中测试 – EC2 实例

我在 AWS 上为这篇文章的这一部分配置了一个 **免费层 EC2 实例**（Ubuntu）。

假设你已经做了同样的事情，并且假设你的环境也带有 Python 3.12（在 `pyproject.toml` 中指定）或更高版本，运行以下命令集来更新系统和安装 Poetry：

```py
sudo apt update &amp;&amp; sudo apt upgrade -y
sudo apt install gunicorn -y

sudo apt install pipx -y
pipx ensurepath
sudo pipx ensurepath --global

pipx install poetry
```

![Image 13 - Linux 机器设置 (图片由作者提供)](img/aa3ba4e7b14126e83df49b7b50301fc2.png)

图像 13 – Linux 机器设置 (图片由作者提供)

Visual Studio Code 有一个很棒的 [Remote SSH 插件](https://code.visualstudio.com/docs/remote/ssh)，它允许你连接到远程实例。但说到底，任何 SCP 工具都能解决问题。

我已经复制了包含 Python 代码和 Poetry 环境详情的 `ml-demo` 文件夹：

![Image 14 - 目录结构 (图片由作者提供)](img/2c5904e259d96ec7ff5e58b8965eeb37.png)

图像 14 – 目录结构 (图片由作者提供)

Poetry 承诺让新环境中的依赖项管理变得轻松。你只需要导航到应用程序文件夹并运行 `poetry install` 命令：

```py
cd ml-demo
poetry install
```

![Image 15 - 软件包安装 (图片由作者提供)](img/2283ece1524eb848dae19caf41b78e14.png)

图像 15 – 软件包安装 (图片由作者提供)

看起来已经创建了一个新的虚拟环境，并安装了依赖项。

最终测试将在本地环境中运行你刚才运行的相同的 FastAPI 启动命令。如果没有错误抛出，Poetry 就已经实现了它的承诺：

```py
poetry run gunicorn main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:8500
```

![Image 16 - 远程实例上的 FastAPI 启动 (图片由作者提供)](img/a841031846533e68f6e61f6ec5529cbd.png)

图像 16 – 远程实例上的 FastAPI 启动 (图片由作者提供)

应用看起来正在运行，这是个好消息！现在，假设你已经允许流量通过端口 8500，你将能够向 `/predict` 端点发送请求：

![Image 17 - 模型预测结果 (3) (图片由作者提供)](img/7c790ecadac8de0f20e24c50e41c1659.png)

图像 17 – 模型预测结果 (3) (图片由作者提供)

你应该得到与本地测试相同的响应。如果请求挂起了一段时间然后失败，你的实例可能不允许在应用程序运行的端口上传输流量。

无论如何，部署过程确实很顺利。

* * *

## 总结 Python Poetry

工具如 Poetry 承诺在模型部署过程中减少你的头痛次数。它们还允许你专注于重要的事情，例如提高模型质量并丰富其响应，而不是浪费时间在最初就不应该发生的错误上。

在我的日常工作中使用 Poetry 的短暂时间里，我还没有发现任何可以归咎于 Poetry 的错误。请别误会，我在运行 `poetry install` 命令后看到过错误，但它们都是与操作系统相关的。比如忘记安装 Gunicorn 或更愚蠢的事情。

*你有没有在专业上使用过 Poetry？你遇到过任何问题或限制？* 请在下面的评论部分告诉我。

**下一读：**

> [**Python 并发 – 数据专业人士的脑友好指南**](https://towardsdatascience.com/python-concurrency-a-brain-friendly-guide-for-data-professionals-a6215a3e9e26)
