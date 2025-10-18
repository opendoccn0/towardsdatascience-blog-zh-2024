# 通过 GitHub Actions 实现简单模型重新训练自动化

> 原文：[`towardsdatascience.com/simple-model-retraining-automation-via-github-actions-b0f61d5c869c`](https://towardsdatascience.com/simple-model-retraining-automation-via-github-actions-b0f61d5c869c)

机器学习模型可以为业务创造巨大的价值。然而，开发它们不是一次性的活动。相反，这是一个持续的过程，以便模型能够持续提供价值。这就是 MLOps 的来源。

将 CI/CD 原则与机器学习开发相结合，我们称之为 MLOps，其目的是通过模型提供持续的价值。

机器学习模型带来持续收益的一种方式是在必要时重新训练它们，例如，如果检测到数据漂移。我们可以通过设置重新训练触发器来执行模型重新训练自动化。

我们可以使用 GitHub 的 GitHub Actions 工具来简化重新训练过程。这个工具是 GitHub 为 CI/CD 平台提供的一个功能，用于自动化从 GitHub 仓库开始的软件开发过程。

本文将教会我们如何通过 GitHub Actions 执行受控的模型重新训练自动化。如何做到这一点？让我们深入了解。

* * *

## 准备工作

我们将为这个项目进行简单的模型开发和自动化演示。整体项目结构将如下图表所示。

![图片由作者提供](img/c9b004fc42958fa6c14fda3c71d2cec0.png)

图片由作者提供

让我们从准备 GitHub 仓库开始，以便在这个仓库中使用 GitHub Actions。你可以创建一个名为你喜欢的空仓库。对我来说，我创建了[这个仓库](https://github.com/CornelliusYW/diabetes_mlops/tree/main)。

此外，我们还会使用 Docker 模拟模型部署。为此，让我们安装[Docker Desktop](https://www.docker.com/products/docker-desktop/)。如果你还没有这样做，请注册[Dockerhub](https://hub.docker.com/)。

然后，让我们创建 GitHub [个人访问令牌（PAT）](https://github.com/settings/tokens)，具有仓库和工作流程权限。将令牌放在安全的地方，然后回到你刚刚创建的空仓库。转到设置并选择“密钥和变量”。接下来，创建包含你的 PAT、Docker 用户名和 Docker 密码的仓库密钥。

![图片由作者提供](img/1614433a009a08861234ea4fd90a4240.png)

图片由作者提供

将 GitHub 仓库拉取到你的本地或任何你正在工作的平台上。一旦准备就绪，让我们准备教程的整体结构。在你的 IDE 中创建以下所示的文件夹。

```py
diabetes-project/
├── data/
├── notebooks/
├── scripts/
├── models/
├── .github/
│   └── workflows/
|─────────────
```

当你的文件夹就绪时，我们会设置虚拟环境。这是一个最佳实践，因为我们希望有一个隔离的环境。转到你的根目录，在 CLI 中使用以下代码。

```py
python -m venv your_environment_name
```

然后，你可以通过运行以下代码来激活虚拟环境。

```py
your_environment_nameScriptsactivate
```

在激活虚拟环境后，我们将安装教程所需的全部必要包。在您的根目录中创建名为`requirements.txt`的文件，并填写以下包。

```py
fastapi
uvicorn
pandas
scikit-learn
matplotlib
seaborn
evidently
```

当`requirement.txt`文件准备好时，我们将安装虚拟环境中的所有必需包。

```py
pip install -r requirements.txt
```

所有的准备工作都已经就绪，现在我们可以继续开发模型并启动模型重训练自动化。

* * *

## 模型开发

本教程将使用[开源糖尿病数据集](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) ([CC0: 公共领域](https://creativecommons.org/publicdomain/zero/1.0/))作为我们的示例数据集。请下载数据集并将其放入`Data`文件夹中。对我来说，我将数据集重命名为`data.csv`，但你可以将其更改为你喜欢的名称。

我们将在 Jupyter Notebook 中执行初始模型开发。创建你的笔记本并将其放入`notebooks`文件夹中。然后，让我们开始读取数据集。

```py
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

data_path = '..//data//data.csv'

df = pd.read_csv(data_path)
```

我们将关注除了数据探索之外的其他内容，因为本文的重点是展示 GitHub Actions 的重训练自动化能力。如果您想查看数据探索部分，我已经将其包含在笔记本中。

现在，让我们进入数据预处理和管道初始化。我们将使用数据管道来模拟标准开发流程。

```py
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler

X = df.drop('Outcome', axis=1)
y = df['Outcome']

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

numeric_features = X.columns
numeric_transformer = Pipeline(steps=[
    ('imputer', SimpleImputer(strategy='mean')),
    ('scaler', StandardScaler())
])

preprocessor = ColumnTransformer(
    transformers=[
        ('num', numeric_transformer, numeric_features)
    ])
```

一旦管道准备就绪，我们将使用随机森林算法作为我们的机器学习模型。您可以选择任何其他满足您需求的模型。

```py
from sklearn.ensemble import RandomForestClassifier

pipeline = Pipeline(steps=[
    ('preprocessor', preprocessor),
    ('classifier', RandomForestClassifier(random_state=42))
])

pipeline.fit(X_train, y_train)
```

让我们评估模型并看看它的表现如何。

```py
from sklearn.metrics import classification_report

y_pred = pipeline.predict(X_test)

# Evaluate the model
report = classification_report(y_test, y_pred)
print(report)
```

![图片由作者提供](img/078f698b5893467b6376a57cd9f327b5.png)

图片由作者提供

总体而言，性能是可以接受的。它可以变得更好，但让我们继续使用当前模型并将其保存在我们的`models`文件夹中。

```py
import pickle

with open('..//models//pipeline.pkl', 'wb') as f:
    pickle.dump(pipeline, f)
```

当我们的模型准备好后，我们将将其部署到生产环境中。我们将将其作为 API 部署，并使用 Docker 进行模型容器化。

要将模型作为 API 部署，让我们在`scripts`文件夹中创建一个名为`app.py`的文件。在文件中使用以下代码使模型成为 API。

```py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import pickle
import pandas as pd

app = FastAPI()

columns = ['Pregnancies', 'Glucose', 'BloodPressure', 
'SkinThickness', 'Insulin', 'BMI', 'DiabetesPedigreeFunction', 'Age']

dict_res = {0: 'Not-Diabetes', 1: 'Diabetes'}

pipeline_path = 'models/pipeline.pkl'
with open(pipeline_path, 'rb') as pipeline_file:
    pipeline = pickle.load(pipeline_file)

class DataInput(BaseModel):
    data: list

@app.post("/predict")
async def predict(input_data: DataInput):
    try:
        df = pd.DataFrame(input_data.data, columns=columns)
        predictions = pipeline.predict(df)
        results = [dict_res[pred] for pred in predictions]

        return {"predictions": results}

    except Exception as e:
        print("Error:", str(e))
        raise HTTPException(status_code=400, detail=str(e))

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

让我们测试我们是否可以访问模型 API。首先，我们将在 CLI 中运行以下代码以启动应用程序。

```py
uvicorn scripts.app:app --host 0.0.0.0 --port 8000
```

然后，在您的 Jupyter Notebook 中运行以下代码以测试 API。

```py
import requests

url = "http://localhost:8000/predict"

data = {
    "data": [
        [1, 85, 66, 29, 0, 26.6, 0.351, 31]
    ]
}

response = requests.post(url, json=data)
print(response.json())
```

确保您传递给 API 的数据位置与您的训练数据位置相同。如果 API 运行良好，我们将构建 Docker 镜像并将其推送到仓库。

首先，让我们在根目录中创建`dockerfile`。在该文件中填写以下代码。

```py
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt

COPY scripts/app.py app.py
COPY models models

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

在上面的代码中，我们将设置一个 Python 环境并将必要的文件复制到容器中，以便在监听端口 8000 时运行 API。

使用`dockerfile`，当准备好时，我们可以使用以下代码构建镜像。

```py
docker build -t username/image_name -f Dockerfile .
docker login -u username
docker push username/image_name:latest
```

将`username`更改为您的 Dockerhub 用户名，将`image_name`更改为您首选的应用程序名称。如果您成功，您应该在 Dockerhub 上看到您的镜像，如[我的镜像](https://hub.docker.com/repository/docker/cornelliusyudhawijaya/diabetes_prediction/general)。

因此，为什么我们将我们的模型 API 包含在 Docker 中并将其推送到 Dockerhub？这确保了在运行应用程序的所有环境中的一致性。

在下一节中，它还展示了 GitHub Actions 在重新训练模型并将其推回此容器中的强大功能。因此，我们只需要拉取镜像来部署模型。

运行以下代码从 Dockerhub 拉取镜像并在您的本地环境中运行它。

```py
docker login -u username
docker pull username/image_name:latest
docker run -d -p 8000:8000 username/image_name:latest
```

通过这种方式，我们的模型已在生产环境中。在下一部分，我们将了解如何使用 GitHub Actions 和某些触发器重新训练模型。

* * *

## 使用 GitHub Actions 进行模型重新训练

正如我提到的，如果我们要从机器学习模型中获得任何价值，那么这是一个持续的项目。这是因为我们不能期望模型每次都能产生相同的质量，尤其是在发生漂移的情况下。

在本教程中，我们将学习如何在生产数据集中检测到数据漂移时执行自动模型重新训练。首先，让我们看看我们如何检测数据集中的漂移。

让我们用以下代码模拟数据集中的漂移。

```py
import numpy as np

def introduce_drift(data, drift_features, drift_amount=0.1, random_seed=42):
    np.random.seed(random_seed)
    drifted_data = data.copy()

    for feature in drift_features:
        if feature in data.columns:
            drifted_data[feature] += np.random.normal(loc=0, scale=drift_amount, size=data.shape[0])

    return drifted_data

features_to_drift = ['Glucose', 'BloodPressure', 'SkinThickness', 'Pregnancies']

drifted_data = introduce_drift(X_test, features_to_drift, drift_amount=50)
drifted_data = drifted_data.reset_index(drop = True)
```

在上述代码中，我们对测试数据中的某些列进行了漂移。您可以通过调整`drift_amount`来控制数据的漂移程度。

我们需要用于教程的训练数据（参考）和漂移数据（新数据）。我还会保存目标列，我们将在重新训练示例中使用它。

```py
reference_data['Outcome'] = y_train.reset_index(drop = True)
drifted_data['Outcome'] = y_test.reset_index(drop = True)

drifted_data.to_csv('..//data//new_data.csv', index=False)
reference_data.to_csv('..//data//reference_data.csv', index=False)
```

使用 Evidently（我没有任何形式的 Evidently 关联），我们将检查生产数据与参考数据相比是否发生了漂移。我们可以用以下代码做到这一点。

```py
from evidently.metric_preset import DataDriftPreset
from evidently.report import Report

data_drift_report = Report(metrics=[
    DataDriftPreset(),
])

data_drift_report.run(current_data=drifted_data.drop('Outcome', axis =1), 
reference_data=reference_data.drop('Outcome', axis =1), column_mapping=None)
report_json = data_drift_report.as_dict()
drift_detected = report_json['metrics'][0]['result']['dataset_drift']
```

![作者图片](img/125cb616217cf39ea3bfe483a098b7ba.png)

作者图片

结果显示存在一个我们将用于重新训练自动化的漂移数据集。

为了模拟漂移检测，让我们在`scripts`文件夹中创建一个名为`drift_detection.py`的文件，并将以下代码保存到该文件中。

```py
import pandas as pd
from evidently.metric_preset import DataDriftPreset
from evidently.report import Report

reference_data = pd.read_csv('data/reference_data.csv')
new_data = pd.read_csv('data/new_data.csv')

data_drift_report = Report(metrics=[
    DataDriftPreset()
])

data_drift_report.run(reference_data=reference_data.drop('Outcome', axis =1), 
                      current_data=new_data.drop('Outcome', axis =1), column_mapping=None)

report_json = data_drift_report.as_dict()
drift_detected = report_json['metrics'][0]['result']['dataset_drift']

if drift_detected:
    print("Data drift detected. Retraining the model.")
    with open('drift_detected.txt', 'w') as f:
        f.write('drift_detected')
else:
    print("No data drift detected.")
    with open('drift_detected.txt', 'w') as f:
        f.write('no_drift')
```

在上述代码中，我们将布尔结果保存到`drift_detected.txt`文件中，并在检测到漂移时打印信息。如果检测到漂移，我们希望重新训练模型。为此，我们需要准备训练脚本。

在`scripts`文件夹中创建一个名为`train_model.py`的文件，并填充以下代码。

```py
import pandas as pd
from sklearn.pipeline import Pipeline
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier
import pickle

reference_data = pd.read_csv('data/reference_data.csv')
new_data = pd.read_csv('data/new_data.csv')

df= pd.concat([reference_data, new_data], ignore_index=True)

X = df.drop('Outcome', axis=1)
y = df['Outcome']

numeric_features = X.columns
numeric_transformer = Pipeline(steps=[
    ('imputer', SimpleImputer(strategy='mean')),
    ('scaler', StandardScaler())
])

preprocessor = ColumnTransformer(
    transformers=[
        ('num', numeric_transformer, numeric_features)
    ])

pipeline = Pipeline(steps=[
    ('preprocessor', preprocessor),
    ('classifier', RandomForestClassifier(random_state=42))
])

pipeline.fit(X, y)

with open('models/pipeline.pkl', 'wb') as f:
    pickle.dump(pipeline, f)
```

上述代码会将训练数据和漂移数据合并到一个新的训练模型中，然后使用该模型来训练新模型。这只是一个简化的方法，因为现实世界的训练数据需要更多的准备，而新模型需要适当的评估。

尽管如此，有了所有脚本准备就绪，我们将准备 GitHub Actions，以便在检测到漂移时重新训练模型。我们必须准备包含所有重新训练所需配置的 YAML 文件。

因此，让我们在`.githubworkflows`文件夹中创建一个名为`mlops_pipeline.yml`的文件。确保文件夹名称正确；GitHub Actions 需要正确的名称。将以下代码填入`mlops_pipeline.yml`。

```py
name: Diabetes Retraining Pipeline with Data Drift Detection

on:
  push:
    paths:
      - 'data/new_data.csv'
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v2

    - name: Set up Python
      uses: actions/setup-python@v2 
      with:
        python-version: 3.9

    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt

    - name: Run data drift detection
      run: |
        python scripts/drift_detection.py
      continue-on-error: true 

    - name: Check for data drift
      id: check_drift
      run: |
        if grep -q 'drift_detected' drift_detected.txt; then
          echo "Data drift detected."
          echo "drift=true" >> $GITHUB_ENV
        else
          echo "No data drift detected."
          echo "drift=false" >> $GITHUB_ENV
        fi
      shell: bash

    - name: Model Retraining if Data Drift detected
      if: env.drift == 'true'
      run: |
        python scripts/train_model.py

    - name: Commit and push updated model
      if: env.drift == 'true'
      env:
        GIT_COMMITTER_NAME: github-actions
        GIT_COMMITTER_EMAIL: [[email protected]](/cdn-cgi/l/email-protection)
      run: |
        git config --global user.name "github-actions"
        git config --global user.email "[[email protected]](/cdn-cgi/l/email-protection)"
        git remote set-url origin https://x-access-token:${{ secrets.ACTIONS_PAT }}@github.com/username/image_name.git
        git add models/pipeline.pkl
        git commit -m "Update model after retraining on $(date -u +'%Y-%m-%d %H:%M:%S UTC')"
        git push

    - name: Build Docker image
      if: env.drift == 'true'
      run: |
        docker build -t username/image_name -f dockerfile .

    - name: Log in to Docker Hub
      if: env.drift == 'true'
      run: echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u "${{ secrets.DOCKER_USERNAME }}" --password-stdin

    - name: Push Docker image to Docker Hub
      if: env.drift == 'true'
      run: |
        docker push username/image_name:latest

    - name: Notify about the process
      run: |
        if [[ "$GITHUB_ENV" == *"drift=false"* ]]; then
          echo "No data drift detected. No retraining necessary."
        else
          echo "Data drift detected. Model retrained and deployed."
        fi
      shell: bash
```

我们在上述 YAML 文件中所做的整体配置结构如下所示。

![图片由作者提供](img/118fa3179a95e8899b333522f8f21f8e.png)

图片由作者提供

我们使用的 GitHub Actions 的触发器是在`data`文件夹内推送`new_data.csv`文件时。然而，只有在检测到漂移时，模型重新训练才会运行。如果模型被重新训练，我们将它们推回 GitHub 仓库和 Docker Hub。

不要忘记将每个`username/image_name` Docker 标识符更改为你的标识符。如果你总是使用相同的标识符，你也可以创建仓库密钥。

一旦所有文件都准备好了，你应该将它们推送到你的 GitHub 仓库。然后，你可以尝试创建新的漂移数据并将其保存为`new_data.csv`，然后再次尝试将它们推送到仓库。

前往你的 GitHub 仓库中的操作标签页。如果它成功运行，你应该会看到一个名为`build`的作业，并且状态为成功。

![图片由作者提供](img/701c81867e70e31a95310fabea12d3b7.png)

图片由作者提供

点击作业以获取流程的所有详细信息。你可以查看每个步骤的信息，以了解流程或查看它是否运行失败。

![图片由作者提供](img/5ece7e6da2b9d4987ac22a050ed34508.png)

图片由作者提供

如果你进入仓库中的`models`，你可以检查模型是否已更新。我们使用提交信息来通知模型何时被重新训练。

![图片由作者提供](img/46ef719c399f818f467b1ebb9deb4669.png)

图片由作者提供

你也可以检查你的 Docker Hub 仓库，看看镜像是否已更新。

这就是你需要使用 GitHub Actions 来简化模型重新训练过程的所有内容。你可以根据需要调整所有脚本，例如触发器、重新训练条件、数据集等等。

如果你需要这篇文章中使用的所有代码，我已经将它们推送到这个[仓库](https://github.com/CornelliusYW/diabetes_mlops/tree/main)。

***

## 结论

在这篇文章中，我们学习了如何使用 GitHub Actions 来自动化模型重新训练过程。通过使用 YAML 文件设置配置并决定触发器，我们可以轻松地使用 GitHub Actions 来简化任何必要的流程。
