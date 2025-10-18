# 基于 AI 的工业设备腐蚀检测：AWS 的扩展方法

> 原文：[`towardsdatascience.com/ai-powered-corrosion-detection-for-industrial-equipment-a-scalable-approach-with-aws-b70da644861e`](https://towardsdatascience.com/ai-powered-corrosion-detection-for-industrial-equipment-a-scalable-approach-with-aws-b70da644861e)

![Monstera Production 摄影：https://www.pexels.com/photo/textured-background-of-metal-lattice-against-brick-wall-7794453/](img/396da983556c793f07adb1ff979be46a.png)

Monstera Production 摄影：[`www.pexels.com/photo/textured-background-of-metal-lattice-against-brick-wall-7794453/`](https://www.pexels.com/photo/textured-background-of-metal-lattice-against-brick-wall-7794453/)

### 引言

制造业、能源和电信等行业需要广泛的质量控制来确保其设备保持运行状态。大多数组件都会遇到的一个持续问题是腐蚀：由环境因素引起的金属逐渐退化。如果得不到控制，腐蚀可能导致健康危害、设备停机以及基础设施故障。

本项目展示了使用云计算完全自动化腐蚀检测过程的方法。具体来说，它利用 Amazon Sagemaker、Lambda 和 API Gateway 构建一个可扩展、高效且容错的质量控制解决方案。

***

### 数据

本项目的数据由[合成腐蚀数据集](https://universe.roboflow.com/synthetic-corrosion/synthetic-corrosion-dataset)（CC BY 4.0）提供，其中包含数百张合成图像。每张图像都被分类为腐蚀或无腐蚀。

数据源为训练、测试和验证数据集提供了分别存储在单独文件夹中的图像，因此不需要分割。训练、验证和测试集分别有 270、8 和 14 张图像。

![腐蚀图像（左侧）和无腐蚀图像（右侧）（作者创作）](img/a0a3025a674cc16ef7e12240792e5b78.png)

腐蚀图像（左侧）和无腐蚀图像（右侧）（作者创作）

所有图像都存储在一个 s3 存储桶中，具有以下目录结构：

```py
/train
    /Corrosion
    /Not Corrosion
/test
    /Corrosion
    /Not Corrosion
/valid
    /Corrosion
    /Not Corrosion
```

***

### 工作流程

![云解决方案（作者创作）](img/fdc47ea98f47223c1dca5de962f21f80.png)

云解决方案（作者创作）

在云解决方案中，用户向与 Lambda 函数集成的 API 提交图像分类请求。Lambda 函数从 S3 存储桶中检索图像，然后使用 SageMaker 端点对其进行分类。分类结果作为 API 响应返回给用户。

***

### 数据预处理

Keras 库中的`ImageDataGenerator`用于加载、预处理和转换图像。所有图像都进行了归一化处理，而只有训练数据通过旋转和翻转等操作进行了增强。

考虑到可用的图像数量很少，图像增强是一个关键步骤。
