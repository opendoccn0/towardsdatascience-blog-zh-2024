# 使用 GitHub Actions 部署 LightGBM 机器学习模型

> 原文：[`towardsdatascience.com/deploy-a-lightgbm-ml-model-with-github-actions-781c094acfa3`](https://towardsdatascience.com/deploy-a-lightgbm-ml-model-with-github-actions-781c094acfa3)

互联网上充满了关于如何在 Jupyter 笔记本中训练和调整机器学习模型的教程。但是，正如[Pau Labarta Bajo](https://www.linkedin.com/posts/pau-labarta-bajo-4432074b_machinelearning-mlops-realworldml-activity-7195694289178214400-gZyw)完美地指出：

> Jupyter 笔记本中的机器学习模型的价值为$0

高管们对困在 Jupyter 笔记本中的概念模型没有兴趣。他们需要**实时**的模型，这些模型通过持续响应新数据来提供有形的价值。

在这个教程中，我将向您展示如何构建一个。

我们将训练一个 LightGBM 机器学习模型，编写一个脚本，使用该模型为给定的输入 csv 文件生成分数，并使用 GitHub Actions 将整个流程部署为一个批量预测管道。

全部免费。

如果您之前从未将模型投入生产（或者您甚至不知道这句话是什么意思），那么这份指南就是为您准备的。

## 背景：什么是“投入生产”一个模型？

通常，这意味着您将模型上传到服务器，它可以自动/反复生成预测。

例如，假设您已经训练了一个客户流失预测模型，对于特定的客户，该模型会生成一个介于 0 到 1 之间的分数，代表该客户在未来一周内流失的可能性。

您可能已经在本地 Jupyter Notebook 或`.py`脚本中训练了您的模型。然而，为了让您的模型对公司的其他人有用，您需要将其从 Jupyter Notebook 中提取出来，并在服务器上部署，以便它可以反复生成预测。这样，当有人想知道“客户 A 这周流失的可能性有多大？”时，他们不需要启动您混乱的 Jupyter Notebook 并生成一个临时的预测。他们只需 ping 一下托管已部署模型的服务器，并获取最新的分数。

## 两种将机器学习模型投入生产的方法

### 方法 1：实时预测

如果您需要能够按需持续 ping 您的模型，您将需要构建一个**实时**推理管道。

以谷歌地图为例。例如，谷歌地图应用的[幕后](https://blog.google/products/maps/google-maps-101-how-ai-helps-predict-traffic-and-determine-routes/)，有一个机器学习模型可以预测给定路线的总行程时间。

该模型是“实时”的，因为它会根据新数据持续生成新的/更新的时间估计。

这是有意义的——如果您的旅途中途发生交通事故，您会期望实时增加时间估计。谷歌提前生成所有行程时间估计是不合理的，因为这些估计会随着新坑洞的出现而迅速过时并变得不准确。

### 方法 2：批量预测

另一个选项是构建一个**批量**预测流程，其中你会在固定的时间间隔自动生成“批量”预测。

这就是我们在这篇指南中采取的方法。为什么？因为批量预测非常适合许多“现实世界”的高价值商业用例，例如：

+   每周为你的基础数据库中的所有客户生成客户流失可能性分数

+   每天在呼叫中心开门前一天进行一次每日呼叫量预测

> 如果你希望我在未来的教程中涵盖实时系统，请告诉我！

让我们通过使用 Kaggle 上的[Mobile Price Prediction Data](https://www.kaggle.com/datasets/jsonali2003/mobile-price-prediction-dataset)构建一个简单的 LightGBM 回归模型来付诸实践。

* * *

## 步骤 1：准备模型

![Image by Rezaul Karim on Unsplash](img/9c484316546faa173febb7338ad4e756.png)

图片由[Rezaul Karim](https://unsplash.com/@reza565)在[Unsplash](https://unsplash.com/photos/car-lot-surrounded-by-high-rise-building-102abqkKhbY)提供

### 预览数据

数据集包含 836 款手机的售价，以及它们规格（RAM、摄像头分辨率、品牌等）的信息。让我们将其保存在名为`data/`的文件夹中，然后在`notebooks/eda.ipynb`笔记本中检查它：

```py
# notebooks/eda.ipynb

import pandas as pd

# Load data
df = pd.read_csv("../data/Mobile_Price_Prediction_Datatset.csv")

# Inspect
print(df.shape)
display(df.head())
```

![Image by author. Data from the Mobile Price Prediction Data on Kaggle (Apache 2.0 license)](img/7af057bb31d889c0cffe39928abea03f.png)

图片由作者提供。数据来自 Kaggle 上的[Mobile Price Prediction Data](https://www.kaggle.com/datasets/jsonali2003/mobile-price-prediction-dataset)，Apache 2.0 许可

### 预处理

我们将做四件事来准备数据：

1.  将特征和目标分开

1.  减少`Brand me`列中的类别数量——这是必要的，因为该列包含 100 多个具有非常冗长名称的唯一值，例如，“Apple iPhone 11 Pro (Space Grey, 512)”和“Vivo Y17 (Mystic Purple, 128)”，我们不希望我们的模型过度拟合这些稀疏值

1.  将数据分为训练集、测试集和验证集（验证集是我们拟合/测试模型后要评分的集）

1.  创建一个预处理流程来处理 null/缺失值，并将分类特征`Brand`编码成数值格式

```py
# notebooks/preprocessing.ipynb

from sklearn.model_selection import train_test_split
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import OneHotEncoder
from sklearn.pipeline import Pipeline, make_pipeline
from sklearn.compose import ColumnTransformer
import joblib

# 1\. Separate X (features) and y (target)
TARGET = 'Price'
y = df[TARGET]
X = df.drop([TARGET, 'Unnamed: 0'], axis=1)

# 2\. Simplify `Brand me` column
def identify_brand(brand_me):
    return brand_me.split()[0]
X['Brand'] = X['Brand me'].apply(lambda x: identify_brand(x))

# 3\. Split into training and testing subsets
X_train, X_test_val, y_train, y_test_val = train_test_split(X, y, test_size=0.3)
X_test, X_val, y_test, y_val = train_test_split(X_test_val, y_test_val, test_size=0.5)

# 4\. Save VALIDATION data for scoring (after we've trained and evaluated the model)
X_val.to_csv('../data/scoring_data.csv')

# 5\. Create preprocessing pipeline

# 5.1 Preprocessing pipeline for numerical features
numerical_transformer = Pipeline([
  SimpleImputer(strategy='most_frequent'),
])

# 5.2 Preprocessing pipeline for categorical feature (Brand)
categorical_transformer = Pipeline([
  ('impute', SimpleImputer(strategy='most_frequent')),
  ('encode', OneHotEncoder(drop='first', handle_unknown='ignore'))
])

# 5.3 Combine
preprocessing_pipeline = make_pipeline(ColumnTransformer(

    transformers=[
        ('impute_numerical', numerical_transformer, ['Ratings', 'RAM', 'ROM', 'Mobile_Size', 'Primary_Cam', 'Selfi_Cam', 'Battery_Power']),
        ('impute_categorical', categorical_transformer, ['Brand'])
    ],

    verbose_feature_names_out=False,
))

# 5.4 Fit and transform X DataFrames
preprocessing_pipeline.fit(X_train)
X_train = preprocessing_pipeline.transform(X_train)
X_test = preprocessing_pipeline.transform(X_test)

# 5.5 Save preprocessing pipeline
joblib.dump(preprocessing_pipeline, '../models/preprocessing_pipeline.joblib')
```

我正在使用 scikit-learn 的`Pipeline`和`ColumnTransformer`构建一个可重用的预处理流程。我非常喜欢这些类，但如果你不熟悉它们，你可以在这里了解它们：

> [**使用这 4 个不太为人知的 Scikit-Learn 类简化您的数据准备**](https://towardsdatascience.com/simplify-your-data-preparation-with-these-4-lesser-known-scikit-learn-classes-70270c94569f)

### 构建简单模型

我们已经准备好了数据；现在，让我们使用 LightGBM 的 scikit-learn API 构建一个简单的模型：

```py
# notebooks/train.ipynb

import lightgbm as lgbm
from sklearn.metrics import mean_absolute_percentage_error, PredictionErrorDisplay
import joblib

model = lgbm.LGBMRegressor()
model.fit(X_train)
y_pred = model.predict(X_test)
print(f"MAPE: {mean_absolute_percentage_error(y_test, y_pred)}")
display = PredictionErrorDisplay(y_true=y_test, y_pred=y_pred)
display.plot()
```

MAPE 为 103%。这似乎非常糟糕，但我不太担心，因为这似乎被几个异常值严重夸大，而大多数预测的 MAPE 都低于 50%：

![图片](img/0c431850aecfbfca9cddb25049fcca82.png)![图片由作者提供](img/d34bed174973ec53bcf3ee8ef174c40d.png)

图片由作者提供

此外，为了演示如何将模型投入生产，这已经足够好了。我们不再进一步优化，而是看看如何使用 GitHub Actions 将此模型投入生产。

## 第 2 步：保存模型

我们将使用`joblib`保存模型，以便可以在评分脚本中加载：

```py
# notebooks/train.ipynb (continued)

joblib.dump(model, '../models/model.joblib')
```

## 第 3 步：编写评分脚本 (.py)

为了使我们的模型（重新）可重用，我们需要编写一个 Python 脚本，该脚本（1）使用我们的拟合管道获取和预处理我们想要评分的数据，（2）加载模型，以及（3）生成预测：

```py
# score.py

import pandas as pd
import joblib
import logging

def main():
    """
    Loads and preprocesses data, loads model, generates 
    predictions, and logs to scores.log
    """

    # Load data to be scored
    X_val = pd.read_csv('data/scoring_data.csv')

    # Preprocess data
    preprocessing_pipeline = joblib.load('models/preprocessing_pipeline.joblib')
    X_val = preprocessing_pipeline.transform(X_val)    

    # Load model
    model = joblib.load('models/model.joblib')

    # Generate scores
    scores = model.predict(scoring_data)

    # Log scores
    logging.basicConfig(level=logging.INFO)
    logger = logging.getLogger(__name__)
    f_handler = logging.FileHandler('scores.log')
    f_format = logging.Formatter('%(asctime)s - %(levelname)s - %(message)s')
    f_handler.setFormatter(f_format)
    logger.addHandler(f_handler)
    logger.info(f'Scores: {scores}')

if __name__ == '__main__':
    main()
```

我们使用 Python 脚本（而不是 Jupyter 笔记本），因为 Python 脚本可以从命令行轻松运行（例如，`python score.py`）。

## 第 4 步：保存包版本

接下来，我们需要将我们使用的包版本记录保存到`requirements.txt`文件中：

```py
$ pip freeze > requirements.txt
```

这是有必要的，这样当 GitHub Actions 尝试执行我们的脚本时，它就知道要安装每个包的哪个版本（例如，`pandas`，`sklearn`等）。

## 第 5 步：创建一个 GitHub Action，定期运行 score.py 脚本

现在我们进入有趣的部分：安排批量推理管道。

> 突然插话：希望您喜欢这篇文章！我非常乐意在[X](https://twitter.com/matt_chapma)或[LinkedIn](https://www.linkedin.com/in/matt-chapman-ba8488118/)上与您联系——发个消息打个招呼吧！ 🙂

我们将通过定义一个 GitHub Action 来安排我们的`score.py`脚本定期运行。

创建一个名为`.github/workflows/actions.yml`的新文件，并复制下面的代码，这将指示 GitHub 在每个周一 13:00 触发操作：

```py
name: run score.py

on:
  schedule:
    - cron: "0 13 * * 1" # Run every Monday at 1pm
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: checkout repo content
        uses: actions/checkout@v4 # Checkout the repo content to GitHub runner
      - name: setup python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - name: install python packages
        run:
          python -m pip install --upgrade pip
          pip install -r requirements.txt
      - name: execute py script
        run: python score.py
      - name: commit files
        run: |
          git config --local user.email "[[email protected]](/cdn-cgi/l/email-protection)"
          git config --local user.name "GitHub Actions"
          git add -A
          git diff-index --quiet HEAD || (git commit -a -m "updated logs" --allow-empty)
      - name: push changes
        uses: ad-m/github-push-action@master
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          branch: ${{ github.ref }}
```

## 第 6 步：上传到 GitHub

到目前为止，我们应该有一个看起来像这样的目录：

```py
your-directory
├── requirements.txt
├── data
│   ├── Mobile_Price_Prediction_Datatset.csv
│   └── scoring_data.csv
├── notebooks
│   ├── eda.ipynb
│   └── train.ipynb
├── models
│   ├── preprocessing_pipeline.joblib
│   └── model.joblib
├── score.py
└── .github
    └── workflows
        └── actions.yml
```

为了让代码运行，我们需要将其上传到 GitHub。为此，转到 GitHub 并创建一个新的私有仓库，然后回到你的命令行并将代码推送到 GitHub：

```py
echo "# your-directory" >> README.md
git init
git add README.md
git commit -m "Uploaded data, training files and scoring script"
git branch -M main
git remote add origin https://github.com/mattschapman/your-directory.git
git push -u origin main
```

现在，我们需要给 GitHub Actions 授权，以便在`.github/workflows/actions.yml`中执行我们的指令。在你的 GitHub 仓库中，转到*设置* > *操作* > *通用*，将*工作流程权限*设置为*读取和写入*，勾选*允许 GitHub Actions 创建和批准拉取请求*的复选框。点击*保存*。

## 你做到了！

我们现在已经设置了一个基于云的评分管道，它将在每周一 13:00 运行你的`score.py`脚本并将预测保存到日志文件中。

要在公司部署此内容，你需要确保每周更新数据：你可以通过（1）在管道即将运行之前每周更新`scoring_data.csv`文件，或者（2）从实时 API（而不是从静态`csv`读取）拉取数据。

## 下一步

如果你想看看另一个使用 GitHub Actions 构建 ML 模型的例子，请查看我之前的文章：

> [数据科学家在云端工作。作为学生如何实践这一点（第二部分：Python）](https://towardsdatascience.com/data-scientists-work-in-the-cloud-heres-how-to-practice-this-as-a-student-part-2-python-5b5550a5944c)

## 还有一件事——

我在 [MakePage.org](https://makepage.org/) 上制作网站模板。如果你在寻找新的作品集模板，不妨去看看！

![作者通过 MakePage.org 提供的图片](img/3e30a37e5f606de0dc4d930767891a00.png)

图片由作者通过 [MakePage.org](https://makepage.org/) 提供

到下次见面为止 :)
