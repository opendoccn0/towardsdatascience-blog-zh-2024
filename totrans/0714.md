# Keras 3.0 教程：端到端深度学习项目指南

> 原文：[`towardsdatascience.com/keras-3-0-tutorial-end-to-end-deep-learning-project-guide-3552187e3ff5`](https://towardsdatascience.com/keras-3-0-tutorial-end-to-end-deep-learning-project-guide-3552187e3ff5)

![Keras 3.0 教程：端到端深度学习项目指南。图片由作者提供](img/e3d01140b3d531593ee336a34507ed4d.png)

Keras 3.0 教程：端到端深度学习项目指南。图片由作者提供

## 简介

尽管我之前就开始使用 Pytorch，但我仍然怀念 Keras 简洁的代码风格和那些能够用几行代码实现神经网络模型的美好时光。

因此，当 Keras 在去年 11 月宣布除了 TensorFlow 之外，现在还支持 Pytorch 和 Jax 作为后端时，我感到非常兴奋！

然而，事情并不完美：由于 Keras 3.0 发布不久，相关的教程和文档还没有跟上，我在代码迁移过程中遇到了一些麻烦。

幸运的是，经过一番努力，我现在可以顺畅地使用 3.0 版本进行各种端到端模型开发。

在这篇文章中，我将分享一些关于 Keras 3.0 的实用经验，帮助您避免一些弯路。我将使用一个典型的编码器-解码器循环神经网络作为例子，解释如何使用 Keras 3.0 的子类化 API 从头开始完成端到端项目，并讨论使用 Pytorch 作为后端时需要考虑的细节。

让我们开始吧。

* * *

## 框架安装和环境设置

### 框架安装

安装 Keras 3.0（或最新版本）很简单，只需遵循官方网站上的[入门指南](https://keras.io/getting_started/?ref=dataleadsfuture.com)。

在安装 Keras 之前，建议首先安装与相应 CUDA 版本对应的 Pytorch。CUDA 11.8 或 CUDA 12.1 均可，具体取决于您的显卡驱动程序支持。

虽然 Pytorch 可以用作后端，但在 Keras 安装过程中，默认仍然安装了 Tensorflow 版本 2.16.1。

这个版本的 Tensorflow 是基于 CUDA 12.3 编译的，因此安装 Keras 后，您可能会遇到关于缺少 CUDA 的警告（见[此问题](https://github.com/tensorflow/tensorflow/issues/63362?ref=dataleadsfuture.com)）。

```py
Could not find cuda drivers on your machine, GPU will not be used.
```

由于我们使用 Pytorch 作为后端，我的建议是忽略这个警告。

或者，您也可以设置系统变量以永久关闭 Tensorflow 的日志。

```py
import os

os.environ['TF_CPP_MIN_LOG_LEVEL'] = '2'
```

### 环境配置

安装完 Pytorch 和 Keras 后，您需要设置环境变量来配置 Keras 的后端为 Pytorch。有两种方法可以做到这一点：

+   修改配置文件。

+   设置环境变量。

首先，让我们讨论使用配置文件方法。

Keras 的配置文件位于`~/.keras/keras.json`。如果您使用 Windows，此文件位于您的`<用户目录>/.keras/keras.json`。

当然，你也可以通过设置`KERAS_HOME`环境变量来改变`.keras`目录的位置。

注意，你可能在第一次安装 Keras 后立即找不到`.keras`目录。在那个时刻，你可以在 IPython 或 Jupyter Notebook 中执行`import keras`来定位目录。

然后，只需将`keras.json`文件中的`"backend"`键的值更改为`"torch"`。

```py
{
    "floatx": "float32",
    "epsilon": 1e-07,
    "backend": "torch",
    "image_data_format": "channels_last"
}
```

如果你在一个生产系统或使用 Colab 等云环境，你可能无法修改配置文件。在这种情况下，你可以通过设置环境变量来解决这个问题：

```py
os.environ["KERAS_BACKEND"] = "torch"
```

一旦配置了 Keras 后端，你可以使用以下代码来确认：

```py
In:  import keras
     keras.config.backend()

Out: 'torch'
```

准备工作完成后，我们将正式开始今天的项目实践。

* * *

## 项目实践：一个端到端示例

学习框架最快的方式是通过实际项目实践。所以现在是时候履行我的承诺了。

我将逐步引导你使用子类化 API 实现一个神经机器翻译（NMT）模型，并解释一些使用 Keras 3.0 的细节。

### 理论介绍

如果你不太熟悉 NMT 模型，这里有一个简要的介绍：

NMT 是一种基于编码器-解码器架构的循环神经网络模型。

在这个架构中，有一个嵌入层和一个 RNN 层（本文中我们使用 LSTM）形成一个编码器，还有一个嵌入层和一个 RNN 层形成一个解码器。

原文在被矢量化后输入到编码器模块。经过一系列步骤后，最终状态输入到解码器模块。

此外，目标文本也被输入到解码器模块中，但在进入解码器之前，它向前偏移了一步。因此，目标文本的开始部分以序列开始（SOS）占位符开头。

编码器的输入状态和目标文本的输入在解码器中通过一系列循环计算进行处理，最终输出到一个密集层，在那里它们被激活以计算每个文本向量的概率，与目标文本的词向量进行比较，并计算损失。

因此，我们在目标文本的末尾也添加了一个序列结束（EOS）占位符来标记文本的结束。

整个架构在以下图中展示：

当然，由于 Transformer 架构的流行，Keras 的[KerasNLP](https://keras.io/keras_nlp/?ref=dataleadsfuture.com)包也提供了各种预训练模型，如 Bert 和 GPT，用于完成 NLP 任务。

然而，这篇文章的重点是理解如何使用 Keras 3.0，所以使用一个基本的 RNN 网络就足够了。

### 模块和流程图

由于这是一个生产就绪的项目，我们基于 Keras 3.0 的子类化 API 构建模块。

为了清晰地理解每个模块及其交互，我创建了下面的流程图：

![本项目的模块和流程图。图由作者提供](img/508557e777ea9236cd153c28ea5e2d54.png)

本项目的模块和流程图。图由作者提供

我们将根据流程图上的设计编写代码。

### 导入包

在 Jupyter Notebook 环境中，我喜欢在项目开始时导入所有相关包。

这样，如果我在中间发现缺少了什么，我只需要在一个地方添加它，而不是搜索导入的单元格：

```py
from pathlib import Path
import pickle

import keras
from keras import layers, utils
import numpy as np

utils.set_random_seed(42)
```

这里有一个小技巧：`utils.set_random_seed` 方法可以在一行代码中设置 Python、Numpy 和 Pytorch 的随机种子，这非常方便。

### 数据准备

在我们开始之前，我们需要选择合适的数据。像过去的编码器-解码器模型一样，我们也选择了 spa-eng 文本数据集。

> 这个数据集由 Tatoeba 项目的贡献者提供，包含 120,000 个句子对。它根据 Creative Commons Attribution 2.0 France 许可发布，您可以从[这里](http://www.manythings.org/anki/?ref=dataleadsfuture.com)下载数据集。

下载后，我们先检查 spa.txt 文件的内容：

```py
The rain lasted three days. La lluvia duró tres días. CC-BY 2.0 (France) Attribution: tatoeba.org #27004 (CK) &amp; #431740 (Leono)
The refrigerator is closed. El frigorífico está cerrado. CC-BY 2.0 (France) Attribution: tatoeba.org #5152850 (CarpeLanam) &amp; #10211587 (manufrutos)
The reports were confusing. Los informes eran confusos. CC-BY 2.0 (France) Attribution: tatoeba.org #2268485 (_undertoad) &amp; #2268486 (cueyayotl)
The resemblance is uncanny. La similitud es extraña. CC-BY 2.0 (France) Attribution: tatoeba.org #2691302 (CM) &amp; #5941808 (albrusgher)
The resemblance is uncanny. El parecido es asombroso. CC-BY 2.0 (France) Attribution: tatoeba.org #2691302 (CM) &amp; #6026125 (albrusgher)
The results seem promising. Los resultados se antojan prometedores. CC-BY 2.0 (France) Attribution: tatoeba.org #8480484 (shekitten) &amp; #8464272 (arh)
The rich have many friends. Los ricos tienen muchos amigos. CC-BY 2.0 (France) Attribution: tatoeba.org #1579047 (sam_m) &amp; #1457378 (marcelostockle)
```

如您所见，内容至少包括三列，第一列是原始文本，第二列是目标文本，由制表符分隔。

由于文件不大，我们可以直接使用 numpy 的 `genfromtxt` 方法来读取这个数据集。

```py
text_file = Path("./temp/eng-spanish/spa-eng/spa.txt")

pairs = np.genfromtxt(text_file, delimiter="t", dtype=str,
                     usecols=(0, 1), encoding="utf-8",
                     autostrip=True,
                     converters={1: lambda x: x.replace("¡", "").replace("¿", "")})
np.random.shuffle(pairs)
sentence_en, sentence_es = pairs[:, 0], pairs[:, 1]
```

接下来，让我们检查处理结果：

```py
In:   print(f"{sentence_en[0]} =&gt; {sentence_es[0]}")

Out:  I'm really sorry. =&gt; Realmente lo siento.
```

好的，没有问题。

### 数据预处理

接下来，我们需要对文本内容进行预处理，将其转换为词向量数据。

首先，我们定义一些常量：

```py
class Configure:
    VOCAB_SIZE: int = 1000
    MAX_LENGTH: int = 50
    SOS: str = 'startofseq'
    EOS: str = 'endofseq'
```

然后，我们开始我们的数据处理流程。

注意，在 Keras 3.0 中，尽管您选择了 Pytorch 作为后端，但 `TextVectorization` 层仍然基于 TensorFlow 实现。

因此，您不能将 `TextVectorization` 作为 Keras 模型中的层使用，而必须在预处理管道中单独使用它。

这导致了一个问题：当我们将训练好的模型迁移到生产系统进行推理任务时，如果没有 TextVectorization 词汇表，我们就无法进行向量化。

因此，我们需要持久化词汇表并重用它，但 Keras 3.0 的 `TextVectorization` 在持久化方面存在一些问题，我将在后面讨论。

我将使用一个 `TextPreprocessor` 模块来执行向量化。以下是具体的代码：

```py
class TextPreprocessor:
    def __init__(self, 
                 en_config = None, es_config = None):
        if en_config is None:
            self.text_vec_layer_en = layers.TextVectorization(
                Configure.VOCAB_SIZE, output_sequence_length=Configure.MAX_LENGTH
            )
        else:
            self.text_vec_layer_en = layers.TextVectorization.from_config(en_config)

        if es_config is None:
            self.text_vec_layer_es = layers.TextVectorization(
                Configure.VOCAB_SIZE, output_sequence_length=Configure.MAX_LENGTH
            )
        else:
            self.text_vec_layer_es= layers.TextVectorization.from_config(es_config)

        self.adapted = False
        self.sos = Configure.SOS
        self.eos = Configure.EOS

    def adapt(self, en_sentences: list[str], es_sentences: list[str]) -&gt; None:
        self.text_vec_layer_en.adapt(en_sentences)
        self.text_vec_layer_es.adapt([f"{self.sos} {s} {self.eos}" for s in es_sentences])
        self.adapted = True

    def en_vocabulary(self):
        return self.text_vec_layer_en.get_vocabulary()

    def es_vocabulary(self):
        return self.text_vec_layer_es.get_vocabulary()

    def vectorize_en(self, en_sentences: list[str]):
        return self.text_vec_layer_en(en_sentences)

    def vectorize_es(self, es_sentences: list[str]):
        return self.text_vec_layer_es(es_sentences)

    @classmethod
    def from_config(cls, config):
        return cls(**config)

    def get_config(self):
        en_config = self.text_vec_layer_en.get_config()
        en_config['vocabulary'] = self.en_vocabulary()
        es_config = self.text_vec_layer_es.get_config()
        es_config['vocabulary'] = self.es_vocabulary()
        return {'en_config': en_config,
                'es_config': es_config}

    def save(self, filepath: str):
        if not self.adapted:
            raise RuntimeError("Layer hasn't been adapted yet.")
        if filepath is None:
            raise ValueError("A file path needs to be defined.")
        if not filepath.endswith('.pkl'):
            raise ValueError("The file path needs to end in .pkl.")
        pickle.dump({
            'config': self.get_config()
        }, open(filepath, 'wb'))

    @classmethod    
    def load(cls, filepath: str):
        conf = pickle.load(open(filepath, 'rb'))
        instance = cls(**conf['config'])
        return instance
```

让我来解释一下这个模块的功能：

+   由于我们需要对原始文本和目标文本进行向量化，因此该模块包含两个 `TextVectorization` 层。

+   在适配后，此模块将保留原始文本和目标文本的词汇表。这样，当部署到生产系统时，`TextVectorization` 就不需要再次适配。

+   该模块使用 pickle 模块来实现持久化。您可以使用 `get_config` 方法获取两个 `TextVectorization` 层的配置并将其保存。您也可以使用 `from_config` 直接从保存的配置初始化模块的实例。

+   然而，当我使用`get_config`方法时，没有检索到词汇表（目前我使用的是 Keras 版本 3.3，我不确定这是否是一个错误），所以我不得不使用`get_vocabulary`方法单独获取词汇表。

让我们调整文本并保存词汇表：

```py
text_preprocessor = TextPreprocessor()
text_preprocessor.adapt(sentence_en, sentence_es)
text_preprocessor.save('./data/text_preprocessor.pkl')
```

检查两种语言的词汇表：

```py
In:   text_preprocessor.en_vocabulary()[:10]
Out:  ['', '[UNK]', 'i', 'the', 'to', 'you', 'tom', 'a', 'is', 'he']

In:   text_preprocessor.es_vocabulary()[:10]
Out:  ['', '[UNK]', 'startofseq', 'endofseq', 'de', 'que', 'no', 'tom', 'a', 'la']
```

没有任何问题。

一旦 TextPreprocessor 模块准备就绪，我们就可以开始分割训练集和验证集，并开始向量化工作。由于目标文本也作为解码器模块的输入，我们有两个额外的特征集：`X_train_dec`和`X_valid_dec`：

```py
X_train = text_preprocessor.vectorize_en(sentence_en[:100_000])
X_valid = text_preprocessor.vectorize_en(sentence_en[100_000:])

X_train_dec = text_preprocessor.vectorize_es([f"{Configure.SOS} {s}" for s in sentence_es[:100_000]])
X_valid_dec = text_preprocessor.vectorize_es([f"{Configure.SOS} {s}" for s in sentence_es[100_000:]])

y_train = text_preprocessor.vectorize_es([f"{s} {Configure.EOS}" for s in sentence_es[:100_000]])
y_valid = text_preprocessor.vectorize_es([f"{s} {Configure.EOS}" for s in sentence_es[100_000:]])
```

### 实现编码器-解码器模型

如前所述的架构图所示，整个模型分为编码器和解码器两部分。因此，我们为每个部分实现两个基于`keras.layers.Layer`的自定义子类。

对于每个自定义层，实现`__init__`、`call`和`get_config`方法是重要的。

+   `__init__`方法初始化层的成员变量、权重和子层。

+   `call`方法的工作方式类似于 Keras 的 Functional API，接受输入作为参数，并在处理之后返回层的输出。

+   `get_config`方法用于在保存模型时检索层的配置。

编码器层：

```py
@keras.saving.register_keras_serializable()
class Encoder(keras.layers.Layer):
    def __init__(self, embed_size: int = 128, **kwargs):
        super().__init__(**kwargs)
        self.embed_size = embed_size

        self.encoder_embedding_layer = layers.Embedding(input_dim=Configure.VOCAB_SIZE, 
                                                        output_dim=self.embed_size,
                                                        mask_zero=True)
        self.encoder = layers.LSTM(512, return_state=True)

    def call(self, inputs):
        encoder_embeddings = self.encoder_embedding_layer(inputs)
        encoder_outputs, *encoder_state = self.encoder(encoder_embeddings)
        return encoder_outputs, encoder_state

    def get_config(self):
        config = {"embed_size": self.embed_size}
        base_config = super().get_config()
        return config | base_config
```

在编码器中，我们将`LSTM`的`return_state`参数设置为 True。这允许将`LSTM`的最终状态作为输出返回给解码器层使用。

解码器层：

```py
@keras.saving.register_keras_serializable()
class Decoder(keras.layers.Layer):
    def __init__(self, embed_size: int = 128, **kwargs):
        super().__init__(**kwargs)
        self.embed_size = embed_size

        self.decoder_embedding_layer = layers.Embedding(input_dim=Configure.VOCAB_SIZE,
                                                        output_dim=self.embed_size,
                                                        mask_zero=True)
        self.decoder = layers.LSTM(512, return_sequences=True)

    def call(self, inputs, initial_state=None):
        decoder_embeddings = self.decoder_embedding_layer(inputs)
        decoder_outputs = self.decoder(decoder_embeddings,
                                       initial_state=initial_state)
        return decoder_outputs

    def get_config(self):
        config = {"embed_size": self.embed_size}
        base_config = super().get_config()
        return config | base_config
```

在解码器中，除了接收数据输入外，调用方法还通过`initial_state`函数接受编码器的输入，并返回模块的输出。

我们还实现了一个自定义模型，该模型需要实现`__init__`、`call`和`get_config`方法，类似于`keras.layers.Layer`。

```py
@keras.saving.register_keras_serializable()
class NMTModel(keras.models.Model):
    embed_size: int = 128

    def __init__(self, **kwargs):
        super().__init__(**kwargs)

        self.encoder = Encoder(self.embed_size)
        self.decoder = Decoder(self.embed_size)

        self.out = layers.Dense(Configure.VOCAB_SIZE, activation='softmax')

    def call(self, inputs):
        encoder_inputs, decoder_inputs = inputs

        encoder_outputs, encoder_state = self.encoder(encoder_inputs)
        decoder_outputs = self.decoder(decoder_inputs, initial_state=encoder_state)
        out_proba = self.out(decoder_outputs)
        return out_proba

    def get_config(self):
        base_config = super().get_config()
        return base_config
```

+   在模型中，我们初始化一个`Dense`层，将解码器的输出转换为词向量的结果。

+   `call`方法接受两个输入，可以通过解包轻松区分。

+   两者（层和模型）都需要有`@keras.saving.register_keras_serializable()`装饰器，以确保在保存模型时正确序列化。

### 模型训练

在定义模型之后，我们进入训练阶段：

```py
nmt_model = NMTModel()
nmt_model.compile(loss='sparse_categorical_crossentropy',
                  optimizer='nadam',
                  metrics=['accuracy'])
checkpoint = keras.callbacks.ModelCheckpoint(
    './data/nmt_model.keras',
    monitor='val_accuracy',
    save_best_only=True
)
nmt_model.fit((X_train, X_train_dec), y_train, epochs=1,
              validation_data=((X_valid, X_valid_dec), y_valid),
              batch_size=128,
              callbacks=[checkpoint])
```

在这段代码中：

+   我们首先调用`compile`方法来编译模型实例，定义如`loss`、`optimizer`和`metrics`等组件。

+   我们设置了一个`ModelCheckpoint`回调，在训练后保存具有最佳`val_accuracy`的模型。

+   我们使用`fit`方法，将`X_train`和`X_train_dec`作为一个元组传递给`x`参数，并类似地处理`validation_data`。

+   这只是一个演示，所以我将`epochs`设置为 1。您可以根据需要调整`epochs`和`batch_size`的值。

+   Keras 3.0 也支持 Pytorch 的`DataLoader`，或者您可以根据`[keras.utils.PyDataset](https://keras.io/api/utils/python_utils/?ref=dataleadsfuture.com#pydataset-class)`实现一个后端无关的预处理管道。我可以在下一篇文章中解释如何使用这些方法。

训练完成后，应保存模型。

### 推理任务

训练完成后，您可以将相应的代码模块、保存的词汇表和模型部署到生产系统进行推理任务。

由于模型的 `Dense` 层输出词汇表中每个词向量的概率，你需要将每个推断出的词与之前的结果合并，并重新输入原始文本以预测下一个词：

```py
preprocessor = TextPreprocessor.load('./data/text_preprocessor.pkl')
nmt_model = keras.saving.load_model('./data/nmt_model.keras')

def translate(sentence_en):
    translation = ""
    for word_index in range(50):
        X = preprocessor.vectorize_en([sentence_en])
        X_dec = preprocessor.vectorize_es([Configure.SOS + " " + translation])
        y_proba = nmt_model.predict((X, X_dec), verbose=0)[0, word_index]
        predicted_word_id = np.argmax(y_proba)
        predicted_word = preprocessor.es_vocabulary()[predicted_word_id]
        if predicted_word == Configure.EOS:
            break
        translation = translation + " " + predicted_word
    return translation.strip()
```

让我们编写一个简单的方法来测试结果：

```py
In:   translate("It was pretty cool.")
Out:  'era bastante [UNK]'
```

虽然准确性不高，但本文的目标是学习如何使用 Keras 3.0 子类化 API，因此您仍有很大的优化空间，对吧？

* * *

## 结论

Keras 3.0 的发布使我们能够使用 Keras 的简洁 API 高效地实现模型，同时使用 Pytorch 或 Jax 作为后端。

然而，由于版本最近发布，相关的文档尚未完整，因此在尝试新版本时可能会遇到一些困难。

本文通过一个端到端实战示例，解释了 Keras 3.0 的环境设置和基本开发过程，帮助你快速入门。

很遗憾，Keras 3.0 项目仍处于早期阶段，无法完全摆脱对 TensorFlow 的依赖，以及一些 TensorFlow 的难以解释的问题。

但我对这个版本仍然持乐观态度。我相信随着时间的推移和多个后端支持的改善，Keras 将焕发新生，帮助使深度学习技术更加易于访问，并降低深度学习的学习曲线。

您还想知道关于 Keras 3.0 的什么？请随意留言讨论。

* * *

喜欢这篇阅读？**[现在订阅，直接将更多前沿数据科学技巧发送到您的邮箱！](https://www.dataleadsfuture.com/#/portal/signup)** 欢迎您的反馈和提问 - 让我们在下面的评论中讨论！

本文最初发表在 [Data Leads Future](https://www.dataleadsfuture.com/keras-3-0-tutorial-end-to-end-deep-learning-project-guide/#/portal/signup)。

* * *

好消息！Scikit-learn 现在提供了 `Display` 类，使我们能够使用 `from_estimator` 和 `from_predictions` 等方法，使为不同情况绘制图形变得容易得多：

> [**Scikit-learn 可视化指南：让模型说话**](https://towardsdatascience.com/scikit-learn-visualization-guide-making-models-speak-6ee32a3c5c04)
