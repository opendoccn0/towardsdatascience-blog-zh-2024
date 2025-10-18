# AI Mapping: Using Neural Networks to Identify House Numbers

> 原文：[`towardsdatascience.com/ai-mapping-using-neural-networks-to-identify-house-numbers-12f194a95d75`](https://towardsdatascience.com/ai-mapping-using-neural-networks-to-identify-house-numbers-12f194a95d75)

![由 christian koch 在 Unsplash 上的照片](img/e226887fb6e80255e23b708493789594.png)

由[christian koch](https://unsplash.com/@xt1an?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

## 引言

深度学习中最有趣的任务之一是在自然场景中识别对象。通过机器学习算法解释视觉数据的能力具有重大的实际价值，这在广泛的领域中都可以看到（从自动驾驶汽车到面部识别）。其中一个例子是根据房屋号码在地图上定位房屋。

[Google Street View House Numbers 数据集](https://www.kaggle.com/datasets/stanfordu/street-view-house-numbers)包含超过 600,000 个从街景照片中提取的标记数字——它是最受欢迎的图像识别数据集之一。谷歌利用这个数据集中的图像来提高地图的准确性，通过使用神经网络自动从这些图像中提取地址号码。这些模型的输出，结合已知的街道地址，有助于在谷歌地图中精确地定位地址。

![由 Alex Skobe 在 Unsplash 上的照片](img/1d8bed3e10ee3b84c314019752e957ec.png)

由[Alex Skobe](https://unsplash.com/@alex_skobe?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

本文的目的是说明人工神经网络（也称为全连接前馈网络）和卷积神经网络在预测这些数据集中的数字中的应用。以下展示了两个模型的例子，一个使用 ANN，另一个使用 CNN，然后将它们拟合到 SVHN 数据集并比较结果。

## 数据准备

在深入之前，最好先查看未处理数据的结构。下面可视化展示了数据集中前 10 张图像。

![数据集中前 10 张图像的可视化（图像由作者提供）](img/ebef041944090c2a5fbe60422c95997d.png)

展示数据集中前 10 张图像的可视化（图像由作者提供）

输出显示了从谷歌街景中获取的房屋号码图像片段，其中一个图像被识别并标记。图像有时包含被识别数字两侧的部分数字，这可能对神经网络模型构成挑战。

采取了一些必要的准备步骤——将图像从二维数组展平为一维数组，然后除以 255 进行归一化（因为这些是灰度图像）。目标变量也被转换为分类变量，以确保深度学习算法可以理解给定的值。

```py
#flattening dataset, dividing by 255 to normalise
X_train = X_train.reshape(X_train.shape[0], 1024)/255
X_test = X_test.reshape(X_test.shape[0], 1024)/255

#encoding target variable
y_train = to_categorical(y_train)
y_test = to_categorical(y_test)
```

完成这些步骤后，现在是时候定义深度学习模型了，从人工神经网络开始。

![Jamie Street 在 Unsplash 上的照片](img/735cf2b5073122bf3143c43e4cbfcd91.png)

图片由[Jamie Street](https://unsplash.com/@jamie452?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供

## 第一种方法：人工神经网络

我首先应用于这个问题的算法是人工神经网络（或 ANN）。ANN 由相互连接的神经元组成，组织成输入、隐藏和输出层。隐藏层中的神经元包含权重和偏差，并应用激活函数以引入非线性特性到分类过程中。在训练过程中，网络调整其权重以最小化预测输出和真实输出之间的差异。这个算法在图像识别领域被广泛使用，因此将其应用于这个问题是合理的。

从模型构建开始，我定义了一个 ANN 模型的函数如下——该模型由五个具有 ReLU 激活函数的密集层组成，包括 dropout 正则化和批量归一化（以降低过拟合的风险）。我使用了 Adam 优化器，它因其自适应学习率特性而常用，而分类交叉熵（常用于多类分类任务）被用作损失函数。然后打印出模型摘要，如下所示。

```py
#defining model function
def ann_model():
    model = Sequential([
      Dense(256, activation='relu', input_shape=(1024, )),
      Dense(128, activation='relu'),
      Dropout(rate = 0.2),
      Dense(64, activation='relu'),
      Dense(64, activation='relu'),
      Dense(32, activation='relu'),
      BatchNormalization(),
      Dense(10, activation = 'softmax')
    ])

    #instantiating adam optimiser
    adam = Adam(learning_rate=0.0005)

    #compiling model
    model.compile(optimizer=adam, 
                  loss='categorical_crossentropy', metrics='accuracy')

    return model

#setting model function as variable
ann_model = nn_model()

#printing model summary
print(ann_model.summary())

#fitting model
hist_ann_model = ann_model.fit(X_train,y_train, 
                                 epochs=30, validation_split=0.2, 
                                 batch_size=128, verbose = 1)
```

![ANN 模型的摘要输出（图片由作者提供）](img/deb2350bca32d14d297a43828e950b40.png)

ANN 模型的摘要输出（图片由作者提供）

在此之后，我将模型拟合到训练数据上，并设置为运行 30 个 epoch。我根据模型的 history 绘制了训练和验证准确率，如下所示。

![ANN 模型上验证和测试准确率的比较（图片由作者提供）](img/be17b5d8f5862d0b98912b23dfaf04b7.png)

ANN 模型上验证和测试准确率的比较（图片由作者提供）

从上面的训练-验证曲线中需要注意以下几点：

+   在整个模型训练过程中，训练准确率和验证准确率紧密匹配——然而，从第 6 个 epoch 开始，验证准确率确实出现了起伏，但总体趋势是积极的。因此，模型很好地拟合了数据，并且可以预期它在未见过的数据上具有良好的泛化能力。

+   训练准确率在初始 epoch 中迅速提高，然后在梯度下降后逐渐提高，从第 7 个 epoch 开始。模型在第 30 个 epoch 达到了 77.7%的最终准确率——这很有希望，但仍有一些被错误分类的值。

此外，下面的模型混淆矩阵显示，模型经常混淆相似数字，例如 0 与 9，2 与 7，以及 3 与 5。这表明在使用此模型预测数值时存在一些缺点。

![ANN 模型的混淆矩阵（作者图片）](img/efa1e789d404bda507d15f07ba5cf1ba.png)

ANN 模型的混淆矩阵（作者图片）

虽然这很有希望，但 77.7%的精度对于大规模使用来说太低，需要为这个目的构建一个更精确的解决方案。现在来比较这些结果与卷积神经网络模型性能的比较。

![Daria Nepriakhina 🇺🇦在 Unsplash 上的照片](img/335a3cb733824707cdd84e44bb4b04a9.png)

[Daria Nepriakhina 🇺🇦](https://unsplash.com/@epicantus?utm_source=medium&utm_medium=referral)在 Unsplash 上的照片

## 第二种方法：卷积神经网络

接下来，我评估的下一个模型是用于解决这个问题的卷积神经网络（或 CNN）。CNN 特别擅长处理图像数据——这归因于算法的结构，其中包含专门用于特定任务的层。卷积层检测特征，池化层减少维度，全连接层执行最终处理。与 ANN 类似，激活函数在过程中引入非线性，这对于学习复杂模式至关重要。在训练过程中，网络通过应用如 Adam 或梯度下降等优化算法调整其权重以最小化错误。CNN 在图像分类和目标检测等任务上表现出色，并且在计算机视觉和医学成像应用中被广泛使用。

在构建这个模型时，我定义了一个 CNN 算法的函数如下——该模型由四个具有 LeakyReLU 激活函数的卷积层、最大池化层、批量归一化和 dropout 组成。它以使用 softmax 激活函数的密集输出层结束（通常用于多类分类问题）。与之前的 ANN 模型类似，这里也应用了 Adam 优化器，并且模型使用分类交叉熵损失和精度作为指标。最后打印出模型的摘要，然后将其拟合到数据上，并设置为运行 30 个 epochs。

```py
#defining model function
def cnn_model():
    model = Sequential([
        Conv2D(16, (3, 3), padding='same', input_shape=(32, 32, 1)),
        LeakyReLU(alpha=0.1),
        Conv2D(32, (3, 3), padding='same'),
        LeakyReLU(alpha=0.1),
        MaxPooling2D(pool_size=(2, 2)),
        BatchNormalization(),
        Conv2D(32, (3, 3), padding='same'),
        LeakyReLU(alpha=0.1),
        Conv2D(64, (3, 3), padding='same'),
        LeakyReLU(alpha=0.1),
        MaxPooling2D(pool_size=(2, 2)),
        BatchNormalization(),
        Flatten(),
        Dense(32),
        LeakyReLU(alpha=0.1),
        Dropout(0.5),
        Dense(10, activation='softmax')
    ])

    #instantiating adam optimiser
    adam = Adam(learning_rate=0.001)

    #compiling model
    model.compile(loss='categorical_crossentropy', 
                  optimizer=adam, metrics='accuracy')

    return model

#setting model function to variable
cnn_model = cnn_model()

#printing summary
print(cnn_model.summary())

#fitting model
hist_cnn_model = cnn_model.fit(X_train, y_train, 
                                   validation_split=0.2, batch_size=128, 
                                   verbose=1, epochs=30)
```

![CNN 模型摘要输出（作者图片）](img/2af112fecb0f87dc03fc971612db0ada.png)

CNN 模型摘要输出（作者图片）

与之前的 ANN 模型一样，我已经取出了模型历史并绘制了训练和验证精度，如下所示。

![CNN 模型验证和测试精度的比较（作者图片）](img/69d56c717396d89d043cc725b8641724.png)

CNN 模型验证和测试精度的比较（作者图片）

从 CNN 模型的训练-验证曲线上需要注意的一些重要点：

+   在第二个 epoch 之后，训练精度显著提高，在后续的 epochs 中训练精度快速提升。也值得注意，在第二个 epoch 之后，验证精度同样显著增加，总体上遵循训练精度的趋势。

+   该模型达到了 95.1%的准确率，远高于 ANN 模型最终的 77.7%准确率。最终的验证准确率也相当高，为 91.3%——因此，这个模型似乎没有过度拟合数据，并且应该能够很好地泛化到未见过的数据。

观察下面的混淆矩阵，该模型不会像早期 NN 模型那样将相似数字错误地归为同一类别，大多数预测结果都落在正确的数值类别内。

![CNN 模型的混淆矩阵（作者图片）](img/e80735bd6d003290099c928138ebd621.png)

CNN 模型的混淆矩阵（作者图片）

这是对手头问题的更合适的解决方案——考虑到这一点，很明显，CNN 是分类门牌号码图像的更优方法。

![由 Landon Martin 在 Unsplash 上的照片](img/b2b2cd185cf9849cf7c3255443dedfc6.png)

由[Landon Martin](https://unsplash.com/@lbmartin12?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

## 最后的想法

最后，这个相对平凡的识别门牌号码的挑战只是众多由深度学习模型以令人印象深刻的速度和规模解决的挑战之一。从疾病诊断和药物发现到异常检测和语言翻译，许多更复杂的问题都从这些算法的集成中获得了相当大的益处。鉴于对这个技术能力的兴趣以及这个领域持续的创新，深度学习在解决未来几年我们最紧迫的挑战方面具有巨大的潜力。
