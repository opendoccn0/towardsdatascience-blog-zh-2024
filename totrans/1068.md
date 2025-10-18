# 实践中的测试：代码、数据和机器学习模型

> 原文：[`towardsdatascience.com/testing-in-practice-code-data-and-ml-model-cfb1ada81f6c`](https://towardsdatascience.com/testing-in-practice-code-data-and-ml-model-cfb1ada81f6c)

![由 Mohammad Rahmani 在 Unsplash 提供的图片](img/939b04f6aa045df99b24c0e42428c355.png)

图片由[Mohammad Rahmani](https://unsplash.com/@afgprogrammer?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供。

如果你希望获得一个正确且可靠的性能良好的机器学习模型，那么测试是必须执行的基本实践之一，如果你决心学习关于测试的知识，那么你就在正确的位置。在这篇文章中，我们通过一个实际例子来解释测试的重要性，在这个例子中，我们将测试应用于机器学习工作流程的不同步骤。这篇文章的整个代码库可以在[相关仓库](https://github.com/Chim-SO/hand-written-digits-classification)中找到。

不是 Medium 会员？不用担心！通过这个*[朋友链接](https://towardsdatascience.com/testing-in-practice-code-data-and-ml-model-cfb1ada81f6c)*继续阅读。

**目录：**

· 1. 简介 · 2. 项目设置 · 3. 代码测试 ∘ 3.1. 单元测试 ∘ 3.2. 集成测试 · 4. 数据测试 ∘ 4.1. 数据验证 ∘ 4.2. 政策合规 ∘ 4.3. 特征重要性 · 5. 模型测试 · 6. 结论

* * *

## 1. 简介

![](img/ce60a827d46763e35b269d24265c275b.png)

测试被定义为评估应用程序系统、代码或机器学习模型的过程，以确保其正确性、可靠性和性能。在 MLOps 中，测试是主要原则之一，我认为它是启动机器学习项目时考虑的第二项原则，仅次于版本控制。与版本控制和所有 MLOps 原则一样，为了确保我们充分利用所有好处，测试应该应用于机器学习工作流程的不同步骤，包括***数据***、***机器学习模型***（ML 模型）和***代码***。

**为什么需要测试？** 测试你的代码、数据和模型通过确保代码更改正确运行来提高**版本控制**，通过将其添加到自动化管道中实现**自动化**，通过检测潜在问题实现**监控**，通过确保模型可以在时间上持续一致地重现来提高**可重现性**。

**何时进行测试？** 测试是一个在项目生命周期各个阶段持续进行的过程：在编码阶段进行**单元测试**以确保代码的正确性，在单元测试之后进行**集成测试**以确保代码不同部分（函数、类、脚本等）之间的交互不会引入错误，每次数据集更新时进行**数据测试**，在模型开发和训练后进行模型测试。一旦应用程序准备就绪，将进行**全面系统测试**和**验收测试**，通过测试整个应用程序来验证其是否符合项目描述（AI 或 ML 画布）中指定的要求。模型部署后，还会持续进行其他测试，例如**用户验收测试**和**性能测试**。

尽管这是一篇专门介绍如何在项目中使用测试的文章，但它也是我的 MLOps 文章系列的一部分。此外，通过跟随我的前一篇和下一篇教程，你将能够从工作流到模型部署和跟踪创建自己的端到端 MLOps 项目。

如果你对 MLOps 感兴趣，请查看我的文章：

+   [教程 1：MLOps 的关键起点：探索其基本组件](https://towardsdatascience.com/a-key-start-to-mlops-exploring-its-essential-components-27646238372d)

+   [教程 2：MLOps 工作流程的入门介绍](https://towardsdatascience.com/a-beginner-friendly-introduction-to-mlops-95282f25325c)

+   [教程 3：MLOps 原则介绍](https://medium.com/towards-data-science/introduction-to-mlops-principles-c5d73a00aa76)

+   [教程 4：考虑 MLOps 构建你的机器学习项目结构](https://medium.com/towards-data-science/structuring-your-machine-learning-project-with-mlops-in-mind-41a8d65987c9)

+   [教程 5：实践中的版本控制：数据、机器学习模型和代码](https://medium.com/towards-data-science/version-controlling-in-practice-data-ml-model-and-code-e13c518067dc)

+   [教程 6：实践中的测试：代码、数据和机器学习模型](https://towardsdatascience.com/testing-in-practice-code-data-and-ml-model-cfb1ada81f6c)

+   [教程 7：实践中的跟踪：代码、数据和机器学习模型](https://towardsdatascience.com/tracking-in-practice-code-data-and-ml-model-6787a881609c)

## 2. 项目设置

在一个结构良好的机器学习项目中，测试函数通常存储在一个专门的目录中，该目录通常命名为“tests”、“**tests**”或类似术语。然而，确切的位置可能取决于项目的整体结构和开发团队遵循的约定。在本文中，我们使用[这个 Github 模板](https://github.com/Chim-SO/mlops-template)或这个[Cookiecutter MLOps 仓库](https://github.com/Chim-SO/cookiecutter-mlops)创建的机器学习项目结构。此外，我们在项目结构中包含一个“tests”文件夹，其中组织了测试脚本：

```py
tests
├── data_test.py
├── grad_cam.py
├── model_test.py
├── preprocessing_test.py
```

在本文中，我们将使用卷积神经网络（CNN）进行手写数字分类作为示例。具体来说，给定一个 0 到 9 的手写数字输入图像，模型需要识别该数字并输出其相应的标签。AI 画布的结构和填充如下：

![用于手写数字分类的 AI 画布。](img/87931afe9136c83a4515a132a81a73fe.png)

用于手写数字分类的 AI 画布。

本文的整个代码库可在[相关仓库](https://github.com/Chim-SO/hand-written-digits-classification)中访问。

## 3\. 代码测试

代码测试包括验证整个 MLOps 项目代码的正确性和质量，以确保代码无缺陷并满足项目要求。它包括单元测试和集成测试。

### 3.1\. 单元测试

单元测试是一种软件测试技术，其中各个单元在隔离状态下进行测试，以验证每个单元是否按预期执行。在此上下文中，“单元”指的是代码中最小的可测试部分：一个函数、方法或类。

***在我们的项目中，*** 我们测试我们的不同函数，特别是预处理函数，如 one-hot 编码、缩放和重塑函数。在以下示例中，我们测试`onehot_encoding(feature, num_cat=10)`对一个整数、一个整数数组和不同数量的类别。

```py
import unittest

import numpy as np

from src.models.cnn.preprocessing import onehot_encoding, scale, reshape

class TestFunction(unittest.TestCase):

    def test_onehot_encoding(self):
        # Test 1: Check one-hot encoding for a single integer
        feature1 = 3
        result1 = onehot_encoding(feature1)
        expected_result1 = np.array([0., 0., 0., 1., 0., 0., 0., 0., 0., 0.])
        np.testing.assert_array_equal(result1, expected_result1)

        # Test 2: Check one-hot encoding for an array of integers
        feature2 = np.array([1, 5, 9])
        result2 = onehot_encoding(feature2)
        expected_result2 = np.array([
            [0., 1., 0., 0., 0., 0., 0., 0., 0., 0.],
            [0., 0., 0., 0., 0., 1., 0., 0., 0., 0.],
            [0., 0., 0., 0., 0., 0., 0., 0., 0., 1.]
        ])
        np.testing.assert_array_equal(result2, expected_result2)

        # Test 3: Check one-hot encoding with a different number of categories
        feature3 = np.array([2, 7])
        result3 = onehot_encoding(feature3, num_cat=8)
        expected_result3 = np.array([
            [0., 0., 1., 0., 0., 0., 0., 0.],
            [0., 0., 0., 0., 0., 0., 0., 1.]
        ])
        np.testing.assert_array_equal(result3, expected_result3)

if __name__ == '__main__':
    unittest.main()
```

我们可以通过评估具有高于类别数量的特征值的函数来进一步扩展我们的测试。对这些情况的处理取决于项目描述中概述的特定细节。

### 3.2\. 集成测试

集成测试是一种软件测试技术，它涉及测试不同项目组件之间的交互，以确保它们按预期协同工作。其主要目标是识别在集成组件组合时可能出现的任何问题。

***在我们的项目中，*** 由于不同的项目组件是分离的脚本，集成测试是通过创建一个更高层次的脚本，按顺序调用这些脚本，然后测试整体功能来进行的：

```py
import os
import subprocess
import unittest

import mlflow
import numpy as np
import yaml
from sklearn.metrics import f1_score

from src.models.cnn.dataloader import load_data
from src.models.cnn.preprocessing import reshape, scale

class TestHandwrittenDigitsPipelineIntegration(unittest.TestCase):

    def setUp(self):
        # Load the configuration file:
        with open('configs/cnn.yaml', 'r') as file:
            config = yaml.safe_load(file)

        # Get parameters:
        data_path = config['data']['dataset_path']
        self.x_test, self.y_test = load_data(os.path.join(data_path, 'test.csv'))
        # Reshape:
        self.x_test = reshape(self.x_test)
        # Scaling:
        self.x_test = scale(self.x_test)

    def test_train_integration(self):
        # Train the model:
        subprocess.run(["python", "-m", "src.models.cnn.train", "c", "configs/cnn.yaml"])

        # Make predictions using the latest model:
        subprocess.run(["python", "-m", "src.models.cnn.predict", "c", "configs/cnn.yaml"])

        # Load model:
        mlflow.set_tracking_uri('http://127.0.0.1:8080')
        runs = mlflow.search_runs(experiment_ids=[mlflow.get_experiment_by_name('cnn').experiment_id],
                                  order_by=["start_time desc"])
        latest_run_id = runs.iloc[0]["run_id"]
        loaded_model = mlflow.pyfunc.load_model(f"runs:/{latest_run_id}/models")

        # Accuracy:
        f1 = float(f1_score(self.y_test, np.argmax(loaded_model.predict(self.x_test), axis=1), average='macro'))
        self.assertGreater(f1, 0.95, "F1 score should be greater than 95%")

if __name__ == '__main__':
    unittest.main()
```

注意，在这个例子中，我们没有调用与数据创建相关的脚本，因为数据已经上传并进行了版本控制。然而，我们可以对数据进行测试，以确保其正确性。要运行上述单元测试，我们可以使用以下命令：

```py
python -m unittest tests/integration_test.py
```

## 4. 数据测试

数据测试确保了用于机器学习的数据的质量和正确性，这保证了机器学习模型的准确性和可靠性。它包括数据验证、政策合规性和特征重要性。

### 4.1. 数据验证

数据验证是指确保数据符合某些标准和要求的过程，这些标准和要求通常在问题描述（机器学习或人工智能画布）中声明。它包括检查数据架构和特征域：

+   **数据架构**定义了数据的结构，它通常指定可以存储的数据类型、其不同元素之间的关系以及数据上的任何约束。例如，在关系型数据库中，架构定义了表、它们的列以及表之间的关系。**在我们的项目中**，我们确保数据集中的每个图像都具有相同的形状，标签的维度与配置文件中提到的相同。如果你的图像是`28 x 28`像素，数据验证过程应自动检查每张图像是否符合此结构：

```py
def check_image_dimensions(dataset, dimension):
    assert dataset.shape[1] == (dimension[0] * dimension[1]), f"Image dimensions do not match the expected shape : {dimension[0] * dimension[1]}"
    print(f"Checking images dimensions : {dimension[0] * dimension[1]} ... OK!")

def check_y_dimensions(y, dimension):
    assert y.ndim == dimension, f"Labels dimensions do not match the expected dimension: {dimension}"
    print(f"Checking labels dimensions : {dimension} ... OK!")

# Execute tests:
check_image_dimensions(x_train, image_dimension)
check_image_dimensions(x_test, image_dimension)
check_y_dimensions(y_train, y_dim)
check_y_dimensions(y_test, y_dim)
```

+   **特征域**定义了特定的域：一个范围或一组可能的值，它们可以取。**在我们的项目中**，我们验证像素值是否在预期的范围内：像素值在 0 到 255 之间。这后者确保所有像素值都在这个范围内，防止潜在的异常或异常问题。同样，标签值在 0 到 9 之间，因此我们确保所有标签都在这个范围内。

```py
def check_pixel_values(dataset):
    assert ((0 <= dataset) &amp; (dataset <= 255)).all(), "pixels values are not within thee expected range"
    print("Checking pixels values ... OK!")

def check_y_values(y):
    assert ((0 <= y) &amp; (y <= 9)).all(), "labels values are not within thee expected range"
    print("Checking labels values ... OK!")

# Execute tests:
check_pixel_values(x_train)
check_pixel_values(x_test)
check_y_values(y_train)
check_y_values(y_test)
```

### 4.2. 政策合规

特征的开发和运营以及从源到目的地的数据管道中涉及的过程应遵守相关的政策、法规和标准，例如 GDPR、HIPAA 和 COPPA。

+   **GDPR**（通用数据保护条例）是一项欧盟法规，旨在保护个人隐私和个人数据。它规定了组织如何收集、处理和存储个人数据。

+   **HIPAA**（健康保险可携带性和问责法案）是美国的一项联邦法律，旨在设定保护敏感患者健康信息的标准。

+   **COPPA**（儿童在线隐私保护法案）是一项美国联邦法律，旨在保护 13 岁以下的儿童在线隐私。

**在我们的项目中**，我们可以将 GDPR 原则应用于手写数字分类应用程序：

+   在收集和处理任何个人信息之前，必须获得用户的明确同意。

+   收集和处理应用目的所需的最小数据量，例如用户年龄和性别，这些可以用于机器学习模型测试。

+   定义我们收集和处理数据的目的：用于训练的用户交互或提高模型准确性。

+   向用户提供关于如何使用其数据的清晰透明信息，包括告知用户数据收集的目的、谁将有权访问数据以及数据将保留多长时间。

然而，需要注意的是，这项任务通常需要咨询在数据保护方面经验丰富的法律专业人士，他们可以提供针对特定应用及其数据处理活动的进一步指导。

### 4.3. 特征重要性

特征重要性涉及理解哪些特征对模型的预测有显著影响。某些特征可能对预测的贡献比其他特征更大。这是一个有助于评估单个特征对模型性能的相关性或影响的测试。常见的方法包括统计测试、特征重要性算法（如基于树的算法，如随机森林）或特定于模型的技巧。

**在项目背景下**，在训练 CNN 之后，我们希望执行特征重要性分析，以了解输入图像的哪些部分对使用梯度加权类激活映射（Grad-CAM）进行准确的数字分类贡献最大。Grad-CAM 是一种流行的可视化图像中对于 CNN 预测重要的区域的技术。它生成一个热图，突出显示对最终分类决策影响最大的输入图像区域。你可以在[这个项目仓库](https://github.com/Chim-SO/hand-written-digits-classification)中找到相关代码，在文件`tests/grad_cam.py`中。

![Grad-CAM 结果](img/a9298c1d2d4731d4c71b0d6904ad3d1a.png)

Grad-CAM 结果

这种可视化使我们能够看到哪些输入图像区域对 CNN 的决定至关重要。在正确分类图像的热图中一致出现的图像区域表明了 CNN 学会识别的重要特征。相反，错误分类图像的热图中的区域可能表明模型在哪些方面表现不佳或出错：

![Grad-CAM 结果：模型表现不佳的区域。类别/预测：2/7](img/6296aa3583f21b5b6f2212ba7bb499a9.png)

Grad-CAM 结果：模型表现不佳的区域。类别/预测：2/7

## 5. 模型测试

机器学习模型测试确保在新数据上准确预测，并评估模型的一般化能力。模型测试是 MLOps 生命周期的一个关键组成部分，它涉及多个方面，以确保机器学习模型按预期运行并满足所需标准。它包括：

+   **模型规格测试**：这是指定机器学习模型的过程，包括定义其结构、参数和特征，并进行单元测试。在本项目中，我们进行单元测试以验证输入形状是否与数据具有相同的形状，以及输出形状是否包含 10 个单元。

```py
def test_model_specification(model, input_dim, output_dim):
    inputs = model.metadata.signature.inputs.to_dict()
    outputs = model.metadata.signature.outputs.to_dict()
    assert inputs[0]['tensor-spec']['shape'][
           -3:] == input_dim, f"Model input dimension does not match the expected shape : {input_dim}"
    print(f"Checking model input dimension : {input_dim} ... OK!")
    assert outputs[0]['tensor-spec']['shape'][
               -1] == output_dim, f"Model output dimension does not match the expected shape : {output_dim}"
    print(f"Checking model output dimension : {output_dim} ... OK!")

# test model:
test_model_specification(loaded_model, tuple(input_dim), y_dim)
```

+   **模型验证测试**：这涉及到使用一组预定义的指标和标准来评估 ML 模型，以确保其在新数据上的有效性和泛化能力。在本项目中，我们确保 F1 分数高于 95%，如 AI 画布中所述。

```py
def test_model_validation(model, x, y):
    f1 = float(f1_score(y, np.argmax(model.predict(x), axis=1), average='macro'))
    assert f1 >= 0.95, f"F1 score is less than 0.95: {f1}"
    print(f"Checking F1 score : {f1} ... OK!")

# test model:
test_model_validation(loaded_model, x_test, y_test)
```

注意，建议将测试集的收集与训练数据和验证数据分开，以确保它们是独立的。

+   **机器学习模型公平性、偏差和包容性测试**：这涉及到通过收集更多数据来评估和确保模型的预测和结果在不同人口子群体中是公平的、无偏见的和包容的，这些数据包括可能被代表性不足的类别。例如，在部署应用程序后，我们也收集用户的年龄和性别，然后在性别敏感性和/或年龄敏感性的背景下进行公平性测试。记住，上述合规政策中可能已指定此类数据的收集。

+   **机器学习模型训练流程集成测试**：这指的是测试机器学习模型训练流程中各种组件的集成和功能的过程。

## 6. 结论

总之，测试是至关重要的实践，对任何项目开发的成功和可靠性做出了重大贡献。它是 MLOps 的一个基本原则，确保机器学习工作流程的质量、可靠性和可维护性。本文的整个代码库可在[相关仓库](https://github.com/Chim-SO/hand-written-digits-classification)中找到。部署后，我们采用了额外的测试和监控技术，将在专门的文章中介绍。测试通常是自动化的，这是我下一篇教程的主题。

感谢阅读这篇文章。您可以在我的[GitHub 个人资料](https://github.com/Chim-SO?tab=repositories)中找到我提供的不同教程的所有示例。如果您喜欢我的教程，请通过关注我并订阅我的邮件列表来支持我。这样，您将收到关于我新文章的通知。如果您有任何问题或建议，请随时留下评论。

## 图片来源

本文中所有图像和图表，其来源未在图注中提及，均为作者所有。
