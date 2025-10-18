# 在 TensorFlow 中实现卷积神经网络

> 原文：[`towardsdatascience.com/implementing-convolutional-neural-networks-in-tensorflow-bc1c4f00bd34`](https://towardsdatascience.com/implementing-convolutional-neural-networks-in-tensorflow-bc1c4f00bd34)

欢迎来到我们**[深度学习图解](https://medium.com/@shreya.rao/list/deep-learning-illustrated-ae6c27de1640)**系列的实用实施指南。在这个系列中，我们弥合了理论与实践之间的差距，将之前文章中探讨的神经网络概念生动地呈现出来。

> [**深度学习，图解**](https://medium.com/@shreya.rao/list/ae6c27de1640)

在今天的文章中，我们将使用 TensorFlow 构建一个卷积神经网络（CNN）。请确保阅读之前的[CNN 文章](https://medium.com/r?url=https%3A%2F%2Ftowardsdatascience.com%2Fdeep-learning-illustrated-part-3-convolutional-neural-networks-96b900b0b9e0)，因为这篇文章假设你已经熟悉 CNN 的内部工作原理和数学基础。我们将只关注实现，所以先前的知识将帮助你更容易地跟随。

> [**深度学习图解，第三部分：卷积神经网络**](https://towardsdatascience.com/deep-learning-illustrated-part-3-convolutional-neural-networks-96b900b0b9e0)

我们将创建一个简单的图像分类器，该分类器可以预测给定的图像是否是‘X’。

![](img/c18369f8a3fd9625d04a716283c30f07.png)

我们将详细分解每一步，以确保你理解“如何”以及“为什么”。

### 第一步：导入必要的库

```py
import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Conv2D, MaxPooling2D, Flatten, Dense
from tensorflow.keras.optimizers import Adam
import numpy as np
import matplotlib.pyplot as plt
```

TensorFlow 和 Keras（它是 TensorFlow 中的一个高级 API）将处理 CNN 的创建和训练，而 NumPy 和 Matplotlib 将帮助我们进行数据处理和可视化。

*注意：为了确保每次运行代码时结果一致，我们将设置一个随机种子：*

```py
# Setting seed for reproducibility
np.random.seed(42)
tf.random.set_seed(42)
```

*设置种子确保每次运行代码时随机过程都以相同的方式进行，就像每次玩牌时都按照完全相同的顺序洗牌一样。*

### 第二步：理解和生成数据

让我们首先生成模型将学习分类的图像。之前我们看到一个‘X’可以表示为一个 5×5 像素的图像，如下所示：

![](img/20fe9154a99d2dd12bf58717de57e868.png)

让我们将这些翻译成代码：

```py
# 'X' pattern
def generate_x_image():
    return np.array([
        [1, 0, 0, 0, 1],
        [0, 1, 0, 1, 0],
        [0, 0, 1, 0, 0],
        [0, 1, 0, 1, 0],
        [1, 0, 0, 0, 1]
    ])
```

这个函数生成一个简单的 5×5 的‘X’图像。接下来，我们将创建一个函数来生成随机的 5×5 图像，这些图像不类似于‘X’：

```py
def generate_not_x_image():
    # Ensuring not to generate an 'X' pattern
    while True:
        img = np.random.randint(2, size=(5, 5))
        if not np.array_equal(img, generate_x_image()):
            return img
```

### 第三步：构建数据集

函数准备就绪后，我们现在可以创建一个包含 1,000 张图片的数据集。我们将相应地标记它们，其中 1 代表‘X’的图片，0 代表不是‘X’的图片：

```py
# Create a dataset
num_samples = 1000
images = []
labels = []

for _ in range(num_samples):
    if np.random.rand() &gt; 0.5:
        images.append(generate_x_image())
        labels.append(1)
    else:
        images.append(generate_not_x_image())
        labels.append(0)

images = np.array(images).reshape(-1, 5, 5, 1)
labels = np.array(labels)
```

这段代码生成了 1,000 张图片，其中一半包含一个‘X’，另一半则没有。然后我们将图片重塑，以确保它们具有 CNN 所需的正确维度。

为了有效地训练我们的模型，我们将此数据集分为训练集和测试集：

```py
# Split the data into training and testing sets
from sklearn.model_selection import train_test_split
x_train, x_test, y_train, y_test = train_test_split(images, labels, test_size=0.2, random_state=42)
```

这种划分保留了 80%的数据用于训练模型，20%用于测试。测试集帮助我们评估模型在新、未见过的数据上的表现。

在我们深入模型构建之前，让我们看看数据集中的一些图像，以了解我们正在处理的内容。

```py
# Function to display images
def display_sample_data(images, labels, num_samples=5):
    plt.figure(figsize=(10, 2))
    for i in range(num_samples):
        ax = plt.subplot(1, num_samples, i + 1)
        plt.imshow(images[i].reshape(5, 5), cmap='gray_r')
        plt.title(f'Label: {labels[i]}')
        plt.axis('off')
    plt.show()
```

此函数显示我们训练集中的图像，帮助我们确认数据是否正确标记和格式化。

```py
# Display first 5 samples of our training data
display_sample_data(x_train, y_train)
```

![](img/ad861997b1466a28caaba49c059ba8c9.png)

### 第 4 步：构建 CNN 模型

现在我们数据已准备就绪，让我们构建 CNN！这是我们之前使用的架构：

**[1 – 卷积层](https://towardsdatascience.com/deep-learning-illustrated-part-3-convolutional-neural-networks-96b900b0b9e0#15ee)**: 对输入图像应用四个 3×3 的过滤器以检测特征，并创建四个特征图

![](img/adfb18670ea552f6289b0eca99553b2e.png)

**[2 – 最大池化层](https://medium.com/towards-data-science/deep-learning-illustrated-part-3-convolutional-neural-networks-96b900b0b9e0#9b9e)**: 减少特征图的维度，使模型更高效

**[3 – 展平层](https://medium.com/towards-data-science/deep-learning-illustrated-part-3-convolutional-neural-networks-96b900b0b9e0#8c24)**: 将 2D 数据转换为 1D 数组，为神经网络做准备

![](img/2001e0556a5c85367b58834f179e4f64.png)

**[4 – 隐藏层](https://medium.com/towards-data-science/deep-learning-illustrated-part-3-convolutional-neural-networks-96b900b0b9e0#52f5)**: 一个完全连接的隐藏层，包含三个具有 ReLU 激活函数的神经元

**[5 – 输出层](https://medium.com/towards-data-science/deep-learning-illustrated-part-3-convolutional-neural-networks-96b900b0b9e0#52f5)**: 带有 sigmoid 激活函数的单个神经元

![](img/cea7b044d7b7ab2f24f52679fdb68ca5.png)

```py
model = Sequential([
    # 1 - Convolutional Layer
    Conv2D(4, (3, 3), activation='relu', input_shape=(5, 5, 1)),
    # 2 - Max-Pooling Layer
    MaxPooling2D(pool_size=(2, 2)),
    # 3 - Flatten Layer
    Flatten(),
    # 4 - Hidden Layer
    Dense(3, activation='relu'),
    # 5 - Output Layer
    Dense(1, activation='sigmoid')
])
```

### 第 5 步：编译模型

编译模型至关重要，因为它定义了模型将如何学习。以下是编译函数每个部分的作用：

1.  **[优化器（Adam）](https://www.tensorflow.org/api_docs/python/tf/keras/optimizers)**: 优化器调整模型的权重以最小化损失函数。我们在这里使用**Adam**，但[这是一个可以使用其他优化器的列表](https://medium.com/r?url=https%3A%2F%2Fwww.tensorflow.org%2Fapi_docs%2Fpython%2Ftf%2Fkeras%2Foptimizers)。

1.  **[损失函数（二元交叉熵）](https://www.tensorflow.org/api_docs/python/tf/keras/losses)**：衡量模型的预测值与实际结果之间的差距。由于我们处理的是二元分类（X 或非 X），**[二元交叉熵](https://arize.com/blog-course/binary-cross-entropy-log-loss/)**是合适的。损失值是模型在训练过程中试图最小化的值。较低的损失值表示更好的性能（即，模型的预测值更接近实际值）。损失值直接影响模型的训练过程，优化器使用它来更新模型权重，以最小化损失。

1.  **[指标（准确率）](https://www.tensorflow.org/api_docs/python/tf/keras/metrics)**：指标用于评估模型的性能。我们使用**准确率**来跟踪所有预测中正确预测的比例。*指标是评估模型性能的额外措施，但不会被优化器用于在训练过程中调整模型*。它们提供了一种评估模型性能好坏的方法。

> **注意**：虽然准确率是一个常见的指标，但它并不总是最可靠的，特别是在某些场景下，如不平衡的数据集。然而，为了简单起见，我们在这里使用它。如果您对探索可能提供更细致模型性能视图的其他评估指标感兴趣，这篇[文章](https://medium.com/towards-data-science/machine-learning-illustrated-classification-evaluation-metrics-dfc33b373c43)介绍了一些替代方案。

```py
model.compile(optimizer=Adam(), loss='binary_crossentropy', metrics=['accuracy'])
```

### 第 6 步：训练模型

训练模型涉及多次（epochs）向模型提供训练数据，以便它能够学会做出更好的预测。一个 epoch 是整个训练数据集的一次完整遍历。我们将对模型进行 10 个 epoch 的训练：

```py
history = model.fit(x_train, y_train, epochs=10, validation_data=(x_test, y_test))
```

![图片](img/444f1536a01433271dee955cba1e1515.png)

### 第 7 步：评估模型

训练完成后，我们在测试数据上评估模型的性能：

```py
loss, accuracy = model.evaluate(x_test, y_test)
print(f'Test Accuracy: {accuracy * 100:.2f}%')
```

![图片](img/4c7e283b4653bdf07281badf2099c15f.png)

准确率指标告诉我们，测试数据中有 94.8%的图像被正确分类。

### 第 8 步：可视化训练过程

最后，让我们可视化模型在各个 epoch 中的准确率变化。这有助于我们了解模型在训练过程中的学习效果：

```py
plt.plot(history.history['accuracy'], label='accuracy')
plt.plot(history.history['val_accuracy'], label='val_accuracy')
plt.xlabel('Epoch')
plt.ylabel('Accuracy')
plt.legend()
plt.show()
```

![图片](img/85e05fae4dfbefd8463a2b31ec97c190.png)

就这样。我们用 TensorFlow 在不到 5 分钟内构建了一个简单的卷积神经网络，用于预测图像是否为‘X’！

> [**实践中的深度学习**](https://medium.com/@shreya.rao/list/66587055cb38)
> 
> 如往常一样，欢迎您在[LinkedIn](https://www.linkedin.com/in/shreyarao24/)上与我联系，提出任何评论或问题！
> 
> 注意：除非特别说明，所有图片均为作者所有。
