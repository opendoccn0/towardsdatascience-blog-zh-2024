# 使用 Airflow 和 Mlflow 构建机器学习管道：预订取消预测

> 原文：[`towardsdatascience.com/build-machine-learning-pipelines-with-airflow-and-mlflow-reservation-cancellation-forecasting-da675d409842`](https://towardsdatascience.com/build-machine-learning-pipelines-with-airflow-and-mlflow-reservation-cancellation-forecasting-da675d409842)

这些天，公司需要工程技能来开发和部署机器学习模型到生产环境中。

**机器学习工程师**现在应具备处理整个模型生命周期的能力，涵盖如*实验跟踪*、*编排器*、*CI/CD*、*版本控制*和*模型注册*等方面——从数据提取到生产化。

在本文中，**我们将深入探讨我为短期租赁行业领导者所进行的机器学习作业**，使用行业中的两个广泛使用的工具：**Airflow**和**Mlflow**。

本文不仅指导读者解决一个真实的机器学习项目，还提供了整个仓库的公开访问权限，以便在未来的机器学习项目中使用。

> [**GitHub – jeremyarancio/reservation_cancellation_prediction: 预测预订是否会…**](https://github.com/jeremyarancio/reservation_cancellation_prediction)

![由 EJ Strat 在 Unsplash 上的照片](img/075b844ae2ad743ebd99e67f1b10fb22.png)

由 [EJ Strat](https://unsplash.com/@xoforoct?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 拍摄的照片

## **概述**

1.  **项目**

1.  **探索性数据分析**

1.  **配置**

1.  **步骤**

1.  **使用 Airflow 构建 DAGs**

1.  **结论**

## **项目**

该公司是短期住宿管理行业的领导者。为了找到下一任高级机器学习工程师，他们提供了一份作业，以评估候选者构建稳健机器学习基础设施的能力。

提供了一个[公开可用的数据集](https://www.sciencedirect.com/science/article/pii/S2352340918315191)，其中包含**酒店预订**，分为两类：*实际到达的预订；以及取消的预订*。

作业的目标如下：

> 根据预订特征，预测其是否可能被取消。

![所有观察数据的部分可视化。来源论文 [1]](../Images/3af2ffe1af20cb8e63ebd5f90bb5f0f2.png)

所有观察数据的部分可视化。来源 [论文](https://www.sciencedirect.com/science/article/pii/S2352340918315191) [1]

现在作业已经明确，是时候进行探索性数据分析了。

## 探索性数据分析

为了执行 EDA，我们将使用**Jupyter Notebook**和**Pandas**。

**笔记本中不会进行数据转换**，原因是在训练阶段以及推理阶段，相同的预处理和特征工程步骤将会被重复执行。

*即使我们还没有开始项目，我们已经开始考虑生产架构以及模型部署后的使用方式。记住，如果模型一直停留在笔记本中，它就没有价值了。*

数据集由大约 120,000 个不同酒店的预订组成：一个度假酒店（79,330）和一个城市酒店（40,060）。我们的探索表明，数据集已经相当干净，但有一些元素值得指出。

### 缺失值

我们首先替换每个特征的缺失值。

```py
count_na = df.isna().sum(axis=0)
count_na[count_na != 0]

#children         4
#country        488
#agent        16340
#company     112593
```

*Agent* 和 *Company* 特征表示预订是否通过旅行社或公司进行，它们由唯一的 ID 表示。鉴于没有分配 ID 为 0，将这些特征中的任何 NaN 值替换为 0 是安全的。

关于 *children* 特征，*鉴于缺失值的数量很少，我们将简单地认为它们等于 0。

最后，缺失的国家将被分类值 *Unknown* 替换。

### 数据泄露

在探索特征后，我们注意到其中一些与目标 _is*canceled* 强烈相关，导致 **数据泄露** 的风险。

**数据泄露** 发生在训练数据集包含在模型部署后预测中不再存在的关于目标的信息时。以下 [文章](https://www.kaggle.com/code/alexisbcook/data-leakage) 很好地解释了数据泄露的概念。

在我们的例子中，两个特征，即 _deposit*type* 和 _reservation*status*，提供了关于目标的信息，但不太可能在生产中出现。

![数据泄露的数据集样本。图片由作者提供](img/aa7cfe28349e80a2090341ba6a274262.png)

数据泄露的数据集样本。图片由作者提供

虽然 _reservation*status* 显然与目标特征相关，但似乎 **在取消预订的情况下，押金没有被退还**。为了确认，我们计算了押金未退还的取消预订的比例，这个比例超过了 **99**%，指向一个明显的因果关系。

这些特征将在特征工程步骤中删除。

### 分类值

一半的特征是分类的，这意味着它们需要转换为数值才能被模型考虑。将那些特征编码的一个简单方法是使用 Sklearn 的 **[Ordinal Encoder](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OrdinalEncoder.html)**。

它将每个唯一类别转换为唯一的 ID。然而，如果在训练期间准备的编码器遇到它以前从未遇到过的类别，推理过程中会发生什么？

幸运的是，Sklearn 提供了一个选项来 **处理未知值**，将它们替换为默认值。

```py
from sklearn.preprocessing import rdinalEncoder
ordinal_encoder = OrdinalEncoder(
            handle_unknown="use_encoded_value", 
            unknown_value=-1
        )
```

然而，某些分类值表现出**高基数**，涉及众多独特的类别，这可能导致通常所说的 _[维度诅咒](https://en.wikipedia.org/wiki/Curse_of_dimensionality)_。

为了解决这个问题，我们使用 Sklearn 中的**[目标编码器](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.TargetEncoder.html)**，它根据类别对目标的影响进行编码。

![目标编码算法，j 代表一个类别。图由作者提供。](img/5d858d30035318c37e2221561f7cf092.png)

目标编码算法，j 代表一个类别。图由作者提供。

> **重要提示：**这些编码器将使用**训练数据集**准备，作为工件导出，并在模型评估和推理过程中使用。因此，特征工程步骤必须在数据分为训练集和测试集之后进行。

* * *

我们简要地讨论了 EDA。你将在 GitHub 仓库中位于`notebooks/0_exploratory_data_analysis`的探索性笔记本中找到更多分析。

现在，让我们深入了解构建机器学习管道，它将：

+   **预处理数据，**

+   **执行特征工程，**

+   **训练和评估模型，**

+   **注册一个新的模型版本，如果它的性能优于已部署的版本，**

+   **使用训练好的模型和编码器进行推理。**

![机器学习管道。图由作者提供。](img/9787fee0f753cb0b737c809816092120.png)

机器学习管道。图由作者提供。

我们将使用**Airflow**与**Mlflow**一起构建这些管道，这两个工具目前在机器学习领域被广泛使用。

## 配置

在本节中，我们将介绍为该项目配置 Airflow 和 Mlflow 的过程。为了简化，我们将在本地设置这些工具。

如果你对此工作不感兴趣，可以跳过这一部分。

### Mlflow

Mlflow 是一种广泛用于工业界开发和生产部署机器学习模型的实验跟踪和模型注册工具。

> [**快速入门：安装 MLflow，在几分钟内对代码进行检测并查看结果**](https://mlflow.org/docs/latest/getting-started/quickstart-1/index.html)

要在本地运行，你首先需要使用命令`pip install mlflow`在你的环境中安装 Mlflow。

然后，我们通过配置实验和注册模型存储的路径，在本地启动一个新的跟踪服务器。为此，你可以在 shell 中输入以下命令。

```py
mlflow server --backend-store-uri mlflow/ --artifacts-destination mlflow/ --port 8000
```

这将在端口`8000`下启动 Mlflow UI，为你提供 ML 实验的视觉展示。

![与项目相关的 Mlflow UI。图由作者提供。](img/272d34184f273bfe7991369d36c4b7c4.png)

与项目相关的 Mlflow UI。图由作者提供。

Mlflow 现在已设置好。

### Airflow

Airflow 是行业首选的编排器。它最初是为了构建数据工程管道而开发的，但随着机器学习在商业中的扩展，它开始被用来管理 ML 工作流程。

我们将安装独立版本，该版本将在你的仓库中运行。

> [**快速入门 – Airflow 文档**](https://airflow.apache.org/docs/apache-airflow/stable/start.html)

要安装库，你首先需要指定包含数据库和 **dags** 的 airflow 路径，将管道称为 **有向无环图**。

```py
# Add the airflow directory into your .bashrc file
export AIRFLOW_HOME=<path/to/airflow/directory/>
```

然后，我们按照官方文档中的说明安装 Airflow。Airflow 使用约束文件来启用可重复安装，使用 `pip`。

```py
AIRFLOW_VERSION=2.8.0

# Extract the version of Python you have installed. If you're currently using a Python version that is not supported by Airflow, you may want to set this manually.
# See above for supported versions.
PYTHON_VERSION="$(python --version | cut -d " " -f 2 | cut -d "." -f 1-2)"

CONSTRAINT_URL="https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PYTHON_VERSION}.txt"
# For example this would install 2.8.0 with python 3.8: https://raw.githubusercontent.com/apache/airflow/constraints-2.8.0/constraints-3.8.txt

pip install "apache-airflow==${AIRFLOW_VERSION}" --constraint "${CONSTRAINT_URL}"
```

然后，你可以打开一个新的终端，并作为独立应用程序运行 airflow UI。

```py
airflow standalone
```

在第一次安装时，这将创建包含配置文件和本地数据库的 `airflow` 目录。

![Airflow 本地目录。图片由作者提供](img/2dc1ffcbb1c46f652fda69816b7967ac.png)

Airflow 本地目录。图片由作者提供。

第一次启动 airflow UI 通常会带有一系列示例。我们不需要它们。在 `airflow.cfg` 文件中，将 `load_examples` 设置为 `False`。

此外，务必指定 dags 文件夹的路径：

```py
dags_folder = /path/to/project/airflow/dags
```

* * *

你现在已经设置了 Mlflow 和 Airflow。让我们现在构建一些管道吧！

## 步骤

我们将按模块构建管道模块，我们称之为 **步骤**。预处理、训练、推理等。其主要优势在于它提供的模块化：**独立性、可移植性和可测试性**。

每个步骤都是一个包含两个主要方法的 Python 类：`__init__` 和 `__call__`。以下是一个示例：

```py
class PreprocessStep:
    """Preprocessing based on Exploratory Data Analysis done in `notebooks/0_exploratory_data_analysis.ipynb`

    Args:
        data_path (str): data.parquet file to preprocess. If `training_mode==False`, switch the preprocessing to inference mode.
        preprocessed_data_path (Optional[Path], optional): Output path of the preprocessed data. Defaults to None.
        training_mode (Optional[bool], optional): Switch to training or inference mode. Defaults to True.
    """

    def __init__(
        self,
        inference_mode: bool,
        preprocessing_data: PreprocessingData
    ) -> None:
        self.inference_mode = inference_mode
        self.preprocessing_data = preprocessing_data

    def __call__(self, data_path: Path) -> None:
      ...
```

`__init__` 方法接受所有必要的数据路径作为输入，包括 *输出路径*，以执行该步骤。此外，还可以包含特定的选项，如 _training*mode*，表示此步骤是用于训练阶段还是推理阶段。

`__call__` 执行步骤，并接受输入数据路径以及来自前一步骤的附加数据，如 **ids**。

由于步骤之间流动的数据大小取决于数据库（例如，mySQL 为 64kB），每个步骤接受并返回 *字符串值*，如 **数据路径** 或 **ids**，但不返回数据！

![数据和工件路径。图片由作者提供](img/f2ec42fb5dc5f06cc2915a75f75173fe.png)

数据和工件路径。图片由作者提供。

### 数据预处理

在 **数据预处理** 步骤中，数据被清理，缺失值按照我们最初的探索性数据分析进行替换。然后，数据被分割成 **训练** 和 **测试** 集合。

*但为什么现在分割数据，而不是仅在训练阶段进行分割呢？*

正如我们在这篇文章中之前所描述的，一些特征是分类值。为了将这些特征转换为数值，我们将使用编码器：Sklearn 中的有序编码器和目标编码器。这些编码器将在 **特征工程** 步骤中对数据进行 `fit()`。

然而，如果这些编码器在整个数据集上拟合，那么在评估阶段会引入偏差。因此，我们在特征工程步骤之前的数据预处理阶段对数据进行分割。

```py
from pathlib import Path

import pandas as pd

from steps.utils.data_classes import PreprocessingData

class PreprocessStep:
    """
    Preprocessing based on Exploratory Data Analysis done in `notebooks/0_exploratory_data_analysis.ipynb`

    Args:
      inference_mode (bool): Training or inference mode.
      preprocessing_data (PreprocessingData): PreprocessingStep output paths.
    """
    def __init__(
        self,
        inference_mode: bool,
        preprocessing_data: PreprocessingData
    ) -> None:
        self.inference_mode = inference_mode
        self.preprocessing_data = preprocessing_data

    def __call__(self, data_path: Path) -> None:
        """
        Data is preprocessed then, regarding if inference=True or False:
            * False: Split data into train and test.
            * True: Data preprocessed then returned simply

        Args:
            data_path (Path): Input
        """

        preprocessed_df = pd.read_parquet(data_path)
        preprocessed_df = self._preprocess(preprocessed_df)

        if not self.inference_mode:
            train_df = preprocessed_df.sample(
                frac=TrainerConfig.train_size, random_state=TrainerConfig.random_state
            )
            test_df = preprocessed_df.drop(train_df.index)
            train_df.to_parquet(self.preprocessing_data.train_path, index=False)
            test_df.to_parquet(self.preprocessing_data.test_path, index=False)

        if self.inference_mode:
            preprocessed_df.to_parquet(self.preprocessing_data.batch_path, index=False)

    @staticmethod
    def _preprocess(df: pd.DataFrame) -> pd.DataFrame:
        """Preprocessing."""
        df["children"].fillna(0, inplace=True)
        df["country"].fillna("Unknown", inplace=True)
        df["agent"].fillna(0, inplace=True)
        df["company"].fillna(0, inplace=True)
        return df
```

如您所注意到的，`PreprocessStep`类接受一个`PreprocessingData`对象作为输入，这是我们设计的数据类，用于封装此步骤的所有要求。

```py
from dataclasses import dataclass
from pathlib import Path
from typing import Optional

@dataclass
class PreprocessingData:
    """Data paths generated by PreprocessingStep.
    Regarding if it's the training or inference pipeline, the correct paths need to be implemented
    (respectively train_path, test_path / batch_path)
    """
    train_path: Optional[Path] = None
    test_path: Optional[Path] = None
    batch_path: Optional[Path] = None
```

一旦数据清理和分割完成，就进入**特征工程**步骤。

### 特征工程

我们将特征工程描述为修改、融合或删除特征（在这种情况下为列）的阶段，以用于模型训练或推理。

特征工程步骤分为两部分。

我们首先移除与目标有因果关系的特征。

然后，我们使用 Sklearn 中的序数编码器和目标编码器将分类值转换为数值。

然而，这一步骤提出了几个挑战，因为它包含**三个不同的过程**：

+   **训练阶段**中，编码器在训练数据上调整，然后保存为工件。

+   **评估阶段**中，编码器被加载并应用于测试数据集。

+   **推理阶段**与评估阶段类似，唯一的区别是没有**目标**。

为了保存和加载调整后的编码器，我们创建了一个包含两个编码器、它们各自的特征以及目标编码器所需的目标特征的*数据类*对象。

```py
from dataclasses import dataclass
from pathlib import Path
from typing import Iterable
import joblib

from sklearn.preprocessing import OrdinalEncoder, TargetEncoder

@dataclass
class FeaturesEncoder:
    """Encoders artifact dumped and loaded during the feature_engineering step."""

    ordinal_encoder: OrdinalEncoder
    target_encoder: TargetEncoder
    base_features: Iterable[str]
    ordinal_features: Iterable[str]
    target_features: Iterable[str]
    target: str

    def to_joblib(self, path: Path) -> None:
        """Dump artifact as a joblib file.

        Args:
            path (Path): Encoders path
        """
        joblib.dump(self, path)
```

`FeatureEngineeringStep`类构建如下。

该类包含一些我们在这篇文章中不会详细解释的方法：`fit_transform()`或`fit()`，但您可以自由地检查 GitHub 仓库中的[脚本](https://github.com/jeremyarancio/vacasa_assignment/blob/master/steps/feature_engineering_step.py)。

```py
from pathlib import Path
from typing import Optional

import pandas as pd

from steps.utils.data_classes import FeaturesEngineeringData

class FeatureEngineeringStep:
    """Feature engineering: transform features for model training and inference."""

    def __init__(
        self, 
        inference_mode: bool, 
        feature_engineering_data: FeaturesEngineeringData
    ) -> None:
        """
        Args:
            inference_mode (bool): Whether the step is used in the training or inference pipeline. 
            feature_engineering_data (FeaturesEngineeringEData): Paths relative to the FeatureEngineeringStep
        """
        self.inference_mode = inference_mode
        self.feature_engineering_data = feature_engineering_data

    def __call__(
        self,
        train_path: Optional[Path] = None,
        test_path: Optional[Path] = None,
        batch_path: Optional[Path] = None,
    ) -> None:
        """  
        Input data paths depending on whether it's training (train, test) or inference (batch)

        Args:
            train_path (Optional[Path], optional): Input train path. Defaults to None.
            test_path (Optional[Path], optional): Input test path. Defaults to None.
            batch_path (Optional[Path], optional): input batch path. Defaults to None.
        """
        if not self.inference_mode:
            train_df = pd.read_parquet(train_path)
            test_df = pd.read_parquet(test_path)
            self.fit_transform(
                df=train_df, 
                output_path=self.feature_engineering_data.train_path
            )
            self.transform(
                df=test_df,
                output_path=self.feature_engineering_data.test_path
            )

        if self.inference_mode:
            batch_df = pd.read_parquet(batch_path)
            self.transform(
                batch_df, 
                output_path=self.feature_engineering_data.batch_path
            )

    def fit_transform(
          self, 
          df: pd.DataFrame, 
          output_path: Path
      ) -> None:
          """Fit encoders on data and store the encoder into the features store
          The processed data is then stored.

          Args:
              df (pd.DataFrame): Data to train encoders and to transform.
              output_path (Path): Data path after encoding.
          """
          LOGGER.info("Start features engineering 'fit_transform'.")
          ...

    def transform(
          self, 
          df: pd.DataFrame, 
          output_path: Path
      ) -> None:
          """Transform data based on trained encoders.

          Args:
              df (pd.DataFrame): Data to transform.
              output_path (Path): Transformed data path.
          """
          LOGGER.info("Start features engineering 'transform'.")
          ...
```

数据集准备完成后，我们就可以进入**训练**阶段（或者在推理管道的情况下，进行**推理**）。

### 训练

对于**训练**阶段，我们使用 Sklearn 库中的**[梯度提升分类器](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html)**算法来训练取消预测器。当处理表格数据时，这通常是一个不错的选择。

本项目的需求之一是管道的参数化：例如，任何模型参数化都应该在不修改训练脚本的情况下完成。因此，我们在`__init__`方法中添加了`params`作为变量，包含模型所需的参数。

```py
from steps.config import TrainerConfig

class TrainStep:
    """Training step tracking experiments with MLFlow.
    In this case, GradientBoostingClassifier has been picked, and the chosen metrics are:
    * precision
    * recall
    * roc_auc

    Args:
        params (Dict[str, Any]): Parameters of the model. Have to match the model arguments.
        model_name (str, optional): Additional information for experiments tracking. Defaults to TrainerConfig.model_name."""

    def __init__(
            self,
            params: Dict[str, Any],
            model_name: str = TrainerConfig.model_name
    ) -> None:
        self.params = params
        self.model_name = model_name
```

整个项目的所有参数都存储在一个单独的`config`文件中，以避免代码中的浮点变量。

```py
class TrainerConfig:
    model_name ="gradient-boosting"
    random_state = 42
    train_size = 0.2
    shuffle = True
    params = {
        "n_estimators": 100,
        "min_samples_split": 2,
        "min_samples_leaf": 1
    }
```

由于在管道脚本中调用了`TrainStep`，因此更新管道以运行新的模型参数化成为一个简单的过程，简化了实验过程。

关于**指标**，我们选择**精确度、召回率**和**ROC-AUC**来评估我们的模型性能，这在**分类任务**中很常见。

为了记录这些指标和训练后的模型，我们使用 **Mlflow**。

在开始记录之前，我们需要在端口 `8000` 上指出我们创建的 Mlflow 服务器。我们还需要指出项目的名称，也称为 *实验*。

> 如果尚未存在，您需要创建一个新的实验。在这种情况下，它被命名为"cancelation_estimator"

```py
import mlflow

mlflow.set_tracking_uri("http://0.0.0.0:8000")
mlflow.set_experiment("cancelation_estimator")
```

训练模型后，运行将被保存，并为其分配一个唯一的 ID。这个运行在过程中生成的指标和工件作为参考。

因此，如果我们打算使用此运行的任何组件，例如注册模型或获取最佳运行，我们需要在管道中使用 **Xcoms** 返回 `run_id`。

> 在 Airflow 中，**Xcoms**（代表“跨通信”）是一种机制，允许 **步骤** 之间相互通信，因为默认情况下，**步骤** 是完全隔离的，可能运行在不同的机器上。

现在我们来谈谈工件。

一个工件，无论是否压缩，都是一个包含模型（或任何数据或编码器等对象）及其执行所需所有内容的文件夹。这包括脚本、`requirements.txt` 文件等... Mlflow 提供不同的工件模板来运行训练好的模型。

由于我们使用了 Sklearn，让我们使用 [Mlflow](https://mlflow.org/docs/latest/python_api/mlflow.sklearn.html) 中的 `sklearn` 工件来记录模型。

```py
mlflow.sklearn.log_model(
    sk_model=model,                               # Gradient Boosting model
    artifact_path="model-artifact",               # Artifact path: runs:/<mlflow_run_id>/model-artifact
)
```

类似地，在某些场景下，可能需要自定义该工件。可以使用 `mlflow.pyfunc.PythonModel` 容易地完成。请检查位于 `steps/utils/_artifact.py` 仓库中的自定义工件示例，或检查官方 [文档](https://mlflow.org/docs/latest/python_api/mlflow.pyfunc.html?highlight=pythonmodel#creating-custom-pyfunc-models)。

这是训练和评估模型、记录指标以及将模型记录到工件的完整脚本。`run_id` 被返回，作为 **Xcom** 值传递到下一步。

```py
# TrainStep class
def __call__(
    self,
    train_path: Path,
    test_path: Path,
    target: str
) -> None:

mlflow.set_tracking_uri(MlFlowConfig.uri)
mlflow.set_experiment(MlFlowConfig.experiment_name)

with mlflow.start_run():

    train_df = pd.read_parquet(train_path)
    test_df = pd.read_parquet(test_path)

    # Train
    gbc = GradientBoostingClassifier(
        random_state=TrainerConfig.random_state,
        verbose=True,
        **self.params
    )
    model = gbc.fit(
        train_df.drop(target, axis=1),
        train_df[target]
    )

    # Evaluate
    y_test = test_df[target]
    y_pred = model.predict(test_df.drop(target, axis=1))

    # Metrics
    precision = precision_score(y_test, y_pred)
    recall = recall_score(y_test, y_pred)
    roc_auc = roc_auc_score(y_test, y_pred)
    print(classification_report(y_test, y_pred))

    metrics = {
        "precision": precision,
        "recall": recall,
        "roc_auc": roc_auc
    }

    # Mlflow
    mlflow.log_params(self.params)
    mlflow.log_metrics(metrics)
    mlflow.set_tag(key="model", value=self.model_name)
    mlflow.sklearn.log_model(
        sk_model=model,
        artifact_path=MlFlowConfig.artifact_path,      
    )

    return {"mlflow_run_id": mlflow.active_run().info.run_id} # The output of this step, considered as xcom by Airflow
```

如果我们现在查看 Mlflow UI，我们可以找到我们最后一次运行的包含记录的指标和工件。

![图片由作者提供。](img/c5e11f1c54c81f039aa2d0e64d6cedb2.png)

图片由作者提供。

如果我们点击运行，我们将访问包含更多详细信息的运行卡。这个运行卡是完全可定制的，为您的项目增加了可扩展性和可定制性。

![图片由作者提供。](img/104bc6d09ede613aab90d874690627f4.png)

图片由作者提供。

在左上角，我们注意到 `run_id`，这是唯一的运行标识符。我们将使用此 ID 来检索模型和此运行的所有指标，以在推理期间注册和加载模型工件。

### 注册模型

在机器学习过程中，运行将被比较，然后选择最佳运行保存到 **模型注册表**。模型注册表是在生产中部署模型之前的最后一步。它跟踪模型版本，使项目能够持续开发。

在这个项目中，如果新模型的性能超过模型注册表中已有的模型，我们将自动注册新模型。如果没有注册任何模型，我们将负责创建一个新模型。

要决定是否应该注册模型，我们将比较一个特定的度量，例如**roc-auc**。我们通过向`__init__`方法添加选项来自定义管道，该方法将在*dag*脚本中调用。

我们还添加了`criteria`，一个系数，用于考虑新的度量是否显著优于已注册的度量。它遵循以下方程：`if metric > registered_metric * (1 + criteria)`。

```py
from typing import Literal

class ConditionStep:
    """Condition to register the model.

    Args:
        criteria (float): Coefficient applied to the metric of the model registered in the model registry.
        metric (str): Metric as a reference. Can be `["precision", "recall", or "roc_auc"]`. Default to `"roc_auc"`.
    """

    def __init__(
        self, 
        criteria: float, 
        metric: Literal["roc_auc", "precision", "recall"]
    ) -> None:
        self.criteria = criteria
        self.metric = metric
```

对于这个步骤，我们需要两样东西：**训练**步骤之后提供的`active_run_id`，以及`last_registered_model_version_run_id`以获取模型注册表中现有模型的所有信息。

这是`ConditionStep`类的`__call__`方法：

```py
 import mlflow

from steps.config import MlFlowConfig

def __call__(self, mlflow_run_id: str) -> None:
        """
        Compare the metric from the last run to the model in the registry.
        if `metric_run > registered_metric*(1 + self.criteria)`, then the model is registered.

        Args:
          mlflow_run_id (str): active run id 
        """

        LOGGER.info(f"Run_id: {mlflow_run_id}")
        mlflow.set_tracking_uri(MlFlowConfig.uri)

        run = mlflow.get_run(run_id=mlflow_run_id)
        metric = run.data.metrics[self.metric]

        registered_models = mlflow.search_registered_models(
            filter_string=f"name = '{MlFlowConfig.registered_model_name}'"
        )

        if not registered_models:
            mlflow.register_model(
                model_uri=f"runs:/{mlflow_run_id}/{MlFlowConfig.artifact_path}",
                name=MlFlowConfig.registered_model_name,
            )
            LOGGER.info("New model registered.")

        latest_registered_model = registered_models[0]
        registered_model_run = mlflow.get_run(
            latest_registered_model.latest_versions[0].run_id
        )
        registered_metric = registered_model_run.data.metrics[self.metric]

        if metric > registered_metric * (1 + self.criteria):
            mlflow.register_model(
                model_uri=f"runs:/{mlflow_run_id}/{MlFlowConfig.artifact_path}",
                name=MlFlowConfig.registered_model_name,
            )
            LOGGER.info("Model registered as a new version.")
```

一旦这个步骤完成，如果模型得到验证，它将被注册到 Mlflow 模型注册表中。

![图片由作者提供。](img/8e1390c651e34e2df16c4b1a8edd24bf.png)

图片由作者提供。

### 推理

最后，我们流水线的最后一个模块：**推理**步骤。

这个阶段从模型注册表中加载模型工件，并在**预处理数据**上运行批量预测。

> 理论上，这个**步骤**应该从已部署的端点加载模型，但为了简单起见，我们没有在这个项目中考虑云部署。

通过使用 Mlflow 提供的 Sklearn 工件，我们可以轻松地使用`model.predict(batch)`加载和执行批量预测。

然后使用`return`将预测输出为 dag 的输出。我们也可以想象直接将数据存储到数据库中。

```py
import logging
from pathlib import Path
import json
from typing import List

import mlflow
import pandas as pd

from steps.config import MlFlowConfig

LOGGER = logging.getLogger(__name__)

class InferenceStep:
    "Get the model from the model registry and predict in batch"

    def __call__(self, batch_path: Path) -> List[int]:
        """Use the MLFlow artifact built-in predict.

        Args:
            batch_path (Path): Input batch_path

        Return (List[int]):
            Predictions
        """
        model = self._load_model(
            registered_model_name=MlFlowConfig.registered_model_name
        )
        batch = self._load_batch(batch_path)
        if model:
            # Transform np.ndarray into list for serialization
            prediction = model.predict(batch).tolist()
            LOGGER.info(f"Prediction: {prediction}")
            return json.dumps(prediction)
        else:
            LOGGER.warning(
                "No model used for prediction. Model registry probably empty."
            )

    @staticmethod
    def _load_model(registered_model_name: str):
        """Load model from model registry.

        Args:
            registered_model_name (str): Name

        Returns:
            Model artifact
        """
        mlflow.set_tracking_uri(MlFlowConfig.uri)
        models = mlflow.search_registered_models(
            filter_string=f"name = '{registered_model_name}'"
        )
        LOGGER.info(f"Models in the model registry: {models}")
        if models:
            latest_model_version = models[0].latest_versions[0].version
            LOGGER.info(
                f"Latest model version in the model registry used for prediction: {latest_model_version}"
            )
            model = mlflow.sklearn.load_model(
                model_uri=f"models:/{registered_model_name}/{latest_model_version}"
            )
            return model
        else:
            LOGGER.warning(
                f"No model in the model registry under the name: {MlFlowConfig.registered_model_name}."
            )

    @staticmethod
    def _load_batch(batch_path: Path) -> pd.DataFrame:
        """Load dataframe from path"""
        batch = pd.read_parquet(batch_path)
        LOGGER.info(f"Batch columns: {batch.columns}")
        return batch
```

* * *

我们现在已经完成了构成训练和推理管道的每个步骤。让我们使用**Airflow**将它们连接起来。

## 使用 Airflow 构建 DAGs

构建 dags 的过程现在非常直接。

Airflow dag 由**操作符**组成，这些操作符是设计用来执行任务的，例如`BashOperator`或`PythonOperator`。Airflow 处理各种类型的操作符。

该库还提供了钩子，允许管道作者定义自己的参数、宏和模板，例如*Mlflow*或*Sagemaker*。

这就是为什么在你的项目中使用协调器如此方便：从一处，你可以控制管道的每个步骤，每个步骤都需要它自己的要求或计算资源。

要使用 Airflow 构建 dag，我们需要使用`with`实例化`DAG`类对象。对于我们的目的，我们不需要安排管道，这意味着管道只有在手动触发时才会运行。

```py
from airflow import DAG

default_args = {
    "owner": "user",                     # user's name
    "depends_on_past": False,            # keeps a task from getting triggered if the previous schedule for the task hasn't succeeded.
    "retries": 0,                        # Number of retries for a dag 
    "catchup": False,                    # Run the dag from the start_date to today in respect to the trigger frequency 
}

with DAG(
    "training-pipeline",                 # Dag name
    default_args=default_args,           # Default dag's arguments that can be share accross dags 
    start_date=datetime(2023, 12, 19),   # Reference date for the scheduler (mandatory)
    tags=["training"],                   # tags
    schedule=None,                       # No repetition
) as dag:
```

不要犹豫，查看官方[文档](https://airflow.apache.org/docs/apache-airflow/stable/tutorial/fundamentals.html)以深入了解这个工具。Airflow 提供的可能性相当广泛。

```py
# training_pipeline.py
from datetime import datetime

from airflow import DAG
from airflow.operators.python import PythonOperator

from steps.preprocess_step import PreprocessStep
from steps.train_step import TrainStep
from steps.condition_step import ConditionStep
from steps.feature_engineering_step import FeatureEngineeringStep
from steps.utils.data_classes import PreprocessingData, FeaturesEngineeringData
from steps.config import (
    TRAINING_DATA_PATH,
    TrainerConfig,
    ConditionConfig,
    PreprocessConfig,
    FeatureEngineeringConfig,
)

# Preparation
inference_mode = False
preprocessing_data = PreprocessingData(
    train_path=PreprocessConfig.train_path,
    test_path=PreprocessConfig.test_path
)
feature_engineering_data = FeaturesEngineeringData(
    train_path=FeatureEngineeringConfig.train_path,
    test_path=FeatureEngineeringConfig.test_path,
    encoders_path=FeatureEngineeringConfig.encoders_path,
)
target = FeatureEngineeringConfig.target

# Steps
preprocess_step = PreprocessStep(
    inference_mode=inference_mode, 
    preprocessing_data=preprocessing_data
)
feature_engineering_step = FeatureEngineeringStep(
    inference_mode=inference_mode,
    feature_engineering_data=feature_engineering_data
)
train_step = TrainStep(
    params=TrainerConfig.params
)
condition_step = ConditionStep(
    criteria=ConditionConfig.criteria, 
    metric=ConditionConfig.metric
)

default_args = {
    "owner": "user",                     # user's name
    "depends_on_past": False,            # keeps a task from getting triggered if the previous schedule for the task hasn't succeeded.
    "retries": 0,                        # Number of retries for a dag 
    "catchup": False,                    # Run the dag from the start_date to today in respect to the trigger frequency 
}

with DAG(
    "training-pipeline",                 # Dag name
    default_args=default_args,           # Default dag's arguments that can be share accross dags 
    start_date=datetime(2023, 12, 19),   # Reference date for the scheduler (mandatory)
    tags=["training"],                   # Tags
    schedule=None,                       # No repetition
) as dag:
    preprocessing_task = PythonOperator(
        task_id="preprocessing",
        python_callable=preprocess_step,
        op_kwargs={"data_path": TRAINING_DATA_PATH},
    )
    feature_engineering_task = PythonOperator(
        task_id="feature_engineering",
        python_callable=feature_engineering_step,
        op_kwargs={
            "train_path": preprocessing_data.train_path,
            "test_path": preprocessing_data.test_path,
        },
    )
    training_task = PythonOperator(
        task_id="training",
        python_callable=train_step,
        op_kwargs={
            "train_path": feature_engineering_data.train_path,
            "test_path": feature_engineering_data.test_path,
            "target": target
        },
    )
    validation_task = PythonOperator(
        task_id="validation",
        python_callable=condition_step,
        op_kwargs=training_task.output,
    )

    preprocessing_task >> feature_engineering_task >> training_task >> validation_task
```

这是构建训练管道脚本的方式：

1.  我们导入每个**步骤**类对象并使用它们各自的`__init__`方法进行初始化。

1.  我们使用`with DAG()`初始化 dag，并用`PythonOperator`组合它。

1.  由于我们使用了`__call__`方法，实例化的**步骤**类对象变成了可调用的。我们使用`op_kwargs`输入所需的参数，它接受一个`dict`对象。

1.  您会注意到`validation_task`的输入参数实际上是最后一步的输出。如果您回到`TrainingStep`类，我们输出了`ConditionStep`类所需的`mlflow_run_id`。输出值存储为**Xcom**。*请参见下面的图片。*

1.  最后，我们使用`>>`运算符组织任务

![Xcom 值](img/e213331be81454203d7e9760b5c5e404.png)

Xcom 值

管道看起来是这样的：

![图片由作者提供。](img/c6d37f0f3cf12239c608ae67444ec5b0.png)

图片由作者提供。

> **注意**：使用日志调试 Airflow DAG 非常简单。不要犹豫，尽可能多地添加日志到您的代码中，以便在部署到生产环境中快速调试发生的任何问题。

![Airflow 中的训练步骤日志。图片由作者提供。](img/31d70844c9ab3dc0de5a1ba42a90087e.png)

Airflow 中的训练步骤日志。图片由作者提供。

我们对**推理管道**也做了同样的处理：

```py
from datetime import datetime

from airflow import DAG
from airflow.operators.python import PythonOperator

from steps.preprocess_step import PreprocessStep
from steps.inference_step import InferenceStep
from steps.feature_engineering_step import FeatureEngineeringStep
from steps.utils.data_classes import PreprocessingData, FeaturesEngineeringData
from steps.config import (
    FeatureEngineeringConfig,
    INFERENCE_DATA_PATH,
    PreprocessConfig,
)

# Preparation
inference_mode = True
preprocessing_data = PreprocessingData(
    batch_path=PreprocessConfig.batch_path
)
features_engineering_data = FeaturesEngineeringData(
    batch_path=FeatureEngineeringConfig.batch_path,
    encoders_path=FeatureEngineeringConfig.encoders_path,
)

# Steps
preprocess_step = PreprocessStep(
    inference_mode=inference_mode, 
    preprocessing_data=preprocessing_data
)
feature_engineering_step = FeatureEngineeringStep(
    inference_mode=inference_mode,
    feature_engineering_data=features_engineering_data
)
inference_step = InferenceStep()

default_args = {
    "owner": "user",
    "depends_on_past": False,
    "retries": 0,
    "catchup": False,
}

with DAG(
    "inference-pipeline",
    default_args=default_args,
    start_date=datetime(2023, 12, 20),
    tags=["inference"],
    schedule=None,
) as dag:
    preprocessing_task = PythonOperator(
        task_id="preprocessing",
        python_callable=preprocess_step,
        op_kwargs={
            "data_path": INFERENCE_DATA_PATH
        }
    )
    feature_engineering_task = PythonOperator(
        task_id="feature_engineering",
        python_callable=feature_engineering_step,
        op_kwargs={
            "batch_path": preprocessing_data.batch_path
        }
    )
    inference_task = PythonOperator(
        task_id="inference",
        python_callable=inference_step,
        op_kwargs={
            "batch_path": features_engineering_data.batch_path
        }
    )

    preprocessing_task >> feature_engineering_task >> inference_task
```

如果我们运行这个管道，我们将得到提供的批次的预测作为 Xcom 值：

![推理管道输出。图片由作者提供。](img/d3c916e844987b49fb2f40d1c7846af0.png)

推理管道输出。图片由作者提供。

## 结论

这就结束了关于使用 Airflow 和 Mlflow 构建机器学习管道的文章。

不仅我们训练了一个模型来预测预订是否会取消，达到了**82%的精确度**，我们还**构建了一个完整且稳健的管道，用于预处理、训练和推理阶段**。这使得项目可重复，使模型实验快速，由于模型注册表，部署更容易，并通过使**预处理**和**特征工程**步骤模块化并在两个管道中使用，降低了数据不足的风险。

这个项目提供了一个在真实场景中实验**Airflow**和**Mlflow**的机会。在机器学习的主要挑战并不在于模型或其性能，**而在于如何稳健地开发和部署这些模型**。

我希望这篇文章对您有所帮助。

我想补充说，本文中概述的架构设计高度依赖于项目需求，并且可以根据业务或开发需求而有所不同。例如，推理管道是通过将**预处理**和**特征工程**步骤直接集成来构建的，以确保数据正确处理以供模型预测。然而，在特征存储作为模型“看到”数据之前的中间阶段被采用的情况下，推理管道中这些预处理步骤的需求可能被消除，只需要推理步骤。此外，预测的显示方式也可能不同，无论是通过 API 还是直接存储在数据库中。

因此，将每个步骤编码为模块化和独立的类对象，使得管道易于管理和适应几乎任何场景。

## 进一步探讨

工作的一些部分可以进行改进：

+   数据分析可以进一步推进，可以使用**[Shap](https://github.com/shap/shap)**库来理解模型预测并估计其特征的重要性。

+   **异常**，以及使用**Pydantic**进行的**数据验证**，可以配置以管理来自管道外部的错误，例如处理数据时的问题。这在生产环境中是一个相当常见的问题。

+   我们可以整合**数据版本控制 ([DVC](https://dvc.org/))**和/或利用**特征存储**来监控用于训练模型的训练数据及其血缘关系。这可以通过 Airflow 编排器无缝实现。

+   由于代码高度模块化，它为单元测试和集成测试提供了一个理想的设置，这些测试是 CI/CD 流程的一部分。

## 代码仓库

您可以在以下链接中找到整个代码结构：

> [**GitHub – jeremyarancio/reservation_cancellation_prediction: 预测预订是否会…**](https://github.com/jeremyarancio/reservation_cancellation_prediction)

* * *

如果您喜欢这篇文章，**[请随意加入我的通讯](https://medium.com/@jeremyarancio/subscribe)。我分享关于机器学习、MLOps 和创业的内容。**

您可以通过[LinkedIn](https://www.linkedin.com/in/jeremy-arancio/)联系我，或查看我的[GitHub](https://github.com/JeremyArancio)。

如果您是企业并希望将机器学习集成到您的产品中，您也可以**[预约通话](https://topmate.io/jeremyarancio/555697)**。

欢迎回来，祝您编码愉快！

## 参考文献

+   [1] – Nuno Antonio, Ana de Almeida, Luis Nunes, **酒店预订需求数据集**, Data in Brief, 第 22 卷，2019 年，第 41-49 页，ISSN 2352-3409，[`doi.org/10.1016/j.dib.2018.11.126`](https://doi.org/10.1016/j.dib.2018.11.126)，(许可：CC BY 4.0 DEED)。
