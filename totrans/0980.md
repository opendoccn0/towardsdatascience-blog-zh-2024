# 使用 SOLID 原则扩展你的机器学习项目

> 原文：[`towardsdatascience.com/scale-your-machine-learning-projects-with-solid-principles-824230fa8ba1`](https://towardsdatascience.com/scale-your-machine-learning-projects-with-solid-principles-824230fa8ba1)

当我还是一名初级数据科学家时，我的目标是编写出简单有效的代码。

我曾经把 Python 看作是仅用于运行 Pandas、Numpy 或 Matplotlib 的框架。我像其他人一样从 Jupyter Notebook 开始，逐个单元格处理数据和训练模型。

我记得我在公司里的第一份工作。

随着项目的进展，笔记本越来越大，尽管用 Markdown 提供了解释，代码开始变得混乱。

第一个模型最终被训练，其性能被评估，并在开发者的帮助下部署到生产环境中。

然而，像任何机器学习项目一样，部署模型并不是旅程的终点，而是开始...

几周后，我不得不从头开始，重新审视笔记本。说实话，创建一个新的笔记本几乎更容易。需求已经改变。代码太混乱，无法尝试任何修改。

此外，将处理算法部署到生产环境是一项痛苦的任务。数据必须在笔记本、训练管道和推理管道中一致地处理。

需要编写三遍代码意味着笔记本中的任何修改都需要在不同管道中进行相应的更改，增加了引入错误的可能性。

在这个时候进行机器学习对我来说是痛苦的。

**直到我开始应用软件工程师的最佳实践。**

我的代码，我与同事的关系，以及我在交付机器学习管道中的效率都显著提高。

其中一项最佳实践是关于使用**SOLID 原则**。

![Clément Hélardot 在 Unsplash 上的图片](img/51a1fc29f232b9fa261a2b741992344f.png)

图片由 [Clément Hélardot](https://unsplash.com/@clemhlrdt?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

## 为什么你应该学习使用 SOLID 原则来编码？

你可能在我的故事中看到了自己的影子。

别担心——你不是一个人。

在我的职业生涯中，我与数十名数据科学家合作过。尽管他们的角色和责任各不相同，但有一个共同点：**他们都是编码者**。

他们的代码被审查、部署、修改和跟踪。

拥有编写**整洁代码**的技能不仅有助于与他人分享你的工作，而且通过最大限度地减少在项目中引入错误的可能性，可以显著提高你的效率。

这就是**SOLID 原则**的承诺：使你的代码更不容易出错，并使任何修改都易于实施。

**我的目标是通过这篇文章向你介绍一种编写更好代码的方法，并让你成为一个更好的开发者！**

为了解决这些原则，我将从一个常见的数据科学用例：*数据处理*。

从编写糟糕的代码开始，我们将逐步通过使用最佳实践来改进代码。我将一次解决一个原则，最终达到**最终精炼的代码**。

这里是 5 个 SOLID 原则：

+   **S**ingle Responsability Principle

+   **O**pen/Close Principle

+   **Liskov 替换原则**

+   **I**nterface Segregation Principle

+   **依赖反转原则**

跟随我，阅读这篇文章后，你将成为一个更好的开发者！

开始编写可扩展的代码。开始使用 **SOLID 原则**。

## 用例

为了说明如何在代码中使用 SOLID 原则，让我们研究数据科学家工作中一个典型的案例：**预处理数据集**。

我们创建了一个包含 3 个特征的简单数据框：数值型、分类型和包含缺失值的类型。

```py
Raw data:    feature_a feature_b  feature_c
0          1         a        0.0
1          2         a        0.0
2          3         b        NaN
3          4         b        1.0
4          5         c        1.0
```

假设我们需要预处理这个数据集以训练一个机器学习模型，例如线性回归。使用 Pandas，代码看起来会是这样：

```py
import logging

import pandas as pd
import numpy as np
from sklearn.preprocessing import LabelEncoder

logging.basicConfig(level=logging.INFO)

def process(path: str, output_path: str) -> pd.DataFrame:
    """"""
    df = pd.read_parquet(path)
    logging.info(f"Data: {df}")

    # Normalization
    std = np.std(df["feature_a"])
    mean = np.mean(df["feature_a"])
    standardized_feature = (df["feature_a"] - mean) / std

    # Categorical value
    encoder = LabelEncoder()
    encoded_feature = encoder.fit_transform(df["feature_b"])

    # Nan
    filled_feature = df["feature_c"].fillna(-1)

    processed_df = pd.concat(
        [standardized_feature, encoded_feature, filled_feature],
        axis=1
    )
    logging.info(f"Processed data: {processed_df}")
    processed_df.to_parquet(output_path)

def main():
    path = "data/data.parquet"
    output_path = "data/preprocessed_data.parquet"
    process(path, output_path)

if __name__ == "__main__":
    main()
```

如代码所示，原始数据被加载、处理，并以 parquet 文件的形式保存。经过处理后，它看起来像这样：

```py
INFO:root:Processed df:    feature_a  feature_b  feature_c
0  -1.414214          0        0.0
1  -0.707107          0        0.0
2   0.000000          1       -1.0
3   0.707107          1        1.0
4   1.414214          2        1.0
```

你可能会说，没有什么特别的。这是任何数据科学家可能会在 Jupyter notebook 中编写的典型代码。

**但这段代码有 3 个编写不当的原因**：

1.  没有修改 `process()` 函数，就无法更改数据处理的方式。这增加了在项目后期添加错误的风险。

1.  函数几乎不可测试。可以为 `process()` 函数编写单元测试，但如果代码发生变化，测试函数也需要相应更改。

1.  这段代码不可重用。如果需要处理另一个数据集，则需要从头开始开发一个新的函数。

**SOLID 原则解决了这三个问题。所以让我们直接进入正题！**

## 单一职责原则

[罗伯特·C·马丁](https://en.wikipedia.org/wiki/Robert_C._Martin)，也被称为 Uncle Bob，是软件开发领域的一位人物，也是著名书籍**《Clean Code》**的作者。他**明确地**表达了单一职责原则如下：

> 一个类应该只有一个改变的理由。

如果我们考虑我们的代码，我们可以通过将 `process()` 分解为具有单一职责的几个函数来应用这个原则。

```py
from typing import List
import logging

import pandas as pd
import numpy as np
from sklearn.preprocessing import LabelEncoder

logging.basicConfig(level=logging.INFO)

def process(self, path: str, output_path: str) -> None:
    df = load_data(path)
    logging.info(f"Raw data: {df}")
    normalized_df = normalize(df["feature_a"])
    encoded_df = encode(df["feature_b"])
    filled_df = fill_na(df["feature_c"], value=-1)
    processed_df = pd.concat(
        [normalized_df, encoded_df, filled_df],
        axis=1
    )
    logging.info(f"Processed df: {processed_df}")
    save_data(df=processed_df, path=output_path)

def standardize(df: pd.DataFrame) -> pd.DataFrame:
    std = np.std(df)
    mean = np.mean(df)
    return (features - mean) / std

def encode(df: pd.DataFrame) -> pd.DataFrame:
    encoder = LabelEncoder()
    encoder.fit_transform(features)
    array = np.atleast_2d(array) # Transform array into 2D from 1D or 2D arrays
    processed_df = pd.DataFrame({name: data for name, data in zip(df.columns, array)})
    return processed_df

def fill_na(df: pd.DataFrame, value: int = -1) -> pd.DataFrame:
    return df.fillna(value=self.value)

def load_data(self, path: str) -> pd.DataFrame:
    return pd.read_parquet(path)

def save_data(self, df: pd.DataFrame, path: str) -> None:
    df.to_parquet(path)
```

这已经好多了！

数据处理的每个阶段都表示为一个具有单一职责的函数。

对整体过程的任何修改都是在过程的小部分上进行的。现在，使用单元测试测试每个函数要容易得多，这使得项目更能抵御变化。

但如果你希望该过程除了处理 Parquet 文件外还能处理 CSV 文件怎么办？

您需要修改 `load_data()` 函数以处理两种文件类型。

```py
import os
def load_data(self, path: Path) -> pd.DataFrame:
    splitted_path = os.path.splitext(path)
    if splitted_path[-1] == ".csv":
        return pd.read_csv(path)
    if splitted_path[-1] == ".parquet"
        return pd.read_parquet(path)
    else:
        raise ValueError(f"File type {splitted_path[-1]} not handled.")
```

但这实际上是一种**不良实践**，因为我们需要修改现有的函数，增加了引入错误的概率。

这就是第二个原则发挥作用的地方。

## 开放/封闭原则

这个原则是由 [Bertrand Meyer](https://en.wikipedia.org/wiki/Bertrand_Meyer) 提出的。它说：

> 软件实体（类、模块、函数等）应该对扩展开放，但对修改封闭。

如果我们以之前的例子为例，我们不必修改`load_data()`，而是可以创建两个函数`load_csv()`和`load_parquet()`。这样，我们就不会触及现有的`load_data()`，它已经转换为`load_parquet()`。

```py
def load_csv(path: str) -> pd.DataFrame:
    return pd.read_csv(path)

def load_parquet(path: str) -> pd;DataFrame:
    return pd.read_parquet(path)
```

开闭原则得到了尊重！

**然而**，你会注意到，如果我们实现新功能，例如加载 CSV 文件，我们就需要为`process()`实现这些新函数。因此，我们仍然违反了**开闭原则**…

为了解决这个问题，让我们直接深入第三条原则，开始编写更好的代码！

## Liskov 替换原则

**Liskov 替换原则**最初由[芭芭拉·利斯科夫](https://en.wikipedia.org/wiki/Barbara_Liskov)提出，其内容是：

> 一个模块可以被其基类替换，而不会破坏程序。

换句话说，具有相同行为的模块应该继承自一个共同的基类。这个基类模块应该在代码中代表其任何子模块。

这正是 Python 类变得方便的地方！

> 我一直期待着介绍这个第三条原则，以便开始使用 Python 类来重写我们的代码。现在，让我们利用面向对象编程的力量应用这前三条原则！

让我们重写`load_parquet()`和`load_csv()`函数，将它们作为继承自上层类`DataLoader`的类。

```py
from abc import ABC, abstractmethod

class DataLoader(ABC):
    @abstractmethod   
    def load_data(self, path: str) -> pd.DataFrame:
        pass

class ParquetDataLoader(DataLoader):
    def load_data(self, df: pd.DataFrame, path: str) -> None:
        return pd.read_parquet(path)

class CSVDataLoader(DataLoader):
    def load_data(self, df: pd.DataFrame, path: str) -> None:
        return pd.read_csv(path)
```

这段代码片段在利用 Python 面向对象编程能力的同时，遵守了第 1 条和第 2 条 SOLID 原则。

在 Python 中，用作基类的类应该为了指示目的继承自`ABC`。它不会影响代码，但有助于开发者更好地传达算法的层次结构。

同样，`@abstractmethod`包装器作为在子类中编写方法的指南，注定要被重写。

现在，假设我们想添加一种新的加载数据的方式，比如 JSON。你有什么解决方案吗？

确实！我们可以添加另一个继承自`DataLoader`的类，并以同样的方式确保**开闭原则得到尊重**。

```py
class JSONDataLoader(DataLoader):
    def load_data(path: str) -> pd.Dataframe:
        return pd.read_json(path)
```

我们可以对其他数据转换执行相同的操作，例如`standardize()`、`encoder()`或`na_fill()`。

```py
class FeatureProcessor(ABC):
    def __init__(self, feature_names: List[str]) -> None:
        # Features to process are directly implemented into the base module
        self.feature_names = feature_names

    @abstractmethod
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        pass

class Standardizer(FeatureProcessor):   
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        std = np.std(features)
        mean = np.mean(features)
        return (features - mean) / std

class Encoder(FeatureProcessor):
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        encoder = LabelEncoder()
        array = encoder.fit_transform(features)
        array = np.atleast_2d(array) # Transform array into 2D from 1D or 2D arrays
        processed_df = pd.DataFrame({name: data for name, data in zip(features.columns, array)})
        return processed_df

class NaFiller(FeatureProcessor):
    def __init__(self, feature_names: List[str], value: int = -1) -> None:
        self.value = value
        super().__init__(feature_names)

    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        return features.fillna(value=self.value)
```

例如，如果我们想添加一个新的方法来处理数值，我们只需创建一个新的`FeatureProcessor`模块并遵守**开闭原则**。

```py
class Normalizer(FeatureProcessor):
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        minimum = features.min()
        maximum = features.max()
        return (features - minimum) / (maximum - minimum)
```

现在代码已经转换为模块，我们在`process()`函数中实现了**Liskov 替换原则**，让我们重写我们的代码以匹配我们的模块化风格。

```py
class DataProcessor:
    # __init__ respect the Liskov Substitution Principle
    def __init__(
        self,
        feature_processors: List[FeatureProcessor],
        data_loader: DataLoader,
        data_saver: DataSaver
    ) -> None:
        self.feature_processors = feature_processors
        self.data_loader = data_loader
        self.data_saver = data_saver     

    def process(self, path: str, output_path: str) -> None:
        df = self.data_loader.load_data(path)
        logging.info(f"Raw data: {df}")
        processed_df = pd.concat(
            [feature_processor.process(df) for feature_processor in self.feature_processors],
            axis=1
        )
        self.data_saver.save_data(df=processed_df, path=output_path)
        logging.info(f"Processed df: {processed_df}")
```

正如你所见，`DataProcessor`接受模块基类作为输入，例如`FeatureProcessor`、`DataLoader`或`DataSaver`，消除了对使用哪个函数的依赖。

这样，如果我们需要修改代码，我们只需在`DataProcessor`初始化期间更改任何模块即可。

```py
processor = DataProcessor(
        feature_processors=[
            Normalizer(feature_names=["feature_a"]),
            # Standardizer(...),
            Encoder(feature_names=["feature_b"]),
            NaFiller(feature_names=["feature_c"], value=-1)
        ],
        data_loader=CSVDataLoader(),
        data_saver=ParquetDataSaver()
    )
    processor.process(
        path="data/data.csv", 
        output_path="data/preprocessed_data.parquet"
    )
```

**干得好**！你已经使你的代码模块化，并开放于扩展，但封闭于更改！

但是如果你注意到了，我们可以改变一些元素来改进我们的代码...

## 接口分离原则

*罗伯特·C·马丁*（再次）提出了**SOLID 原则**的另一个原则：

> 客户端不应被迫依赖于他们不使用的方法。接口属于客户端，而不属于层次结构。

**换句话说，一个类不应该继承未使用的方法（或属性）。**这些方法应该与适当的类相关联。

在我们的例子中，我们确保任何实现到 `DataProcessor` 中的模块只携带算法必要的方法和属性。

但假设另一个数据处理模块，用于我们项目的另一部分，需要不同的归一化版本，例如[均值归一化](https://medium.com/analytics-vidhya/mean-normalization-and-feature-scaling-a-simple-explanation-3b9be7bfd3e8)。

由于它是一个归一化方法，我们可以创建一个名为 `MeanNormalizer` 的 `Normalizer` 子类，它将处理这个特定的处理情况。

```py
class MeanNormalizer(Normalizer):
    def normalize(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        minimum = features.min()
        maximum = features.max()
        mean = features.mean()
        return (features - mean) / (maximum - minimum)
```

在这种情况下，我们调用了 `normalize()` 方法。

然而，一旦实例化，`MeanNormalizer` 不仅会携带 `normalize()` 方法，**还会携带来自父类的方法，例如 `process()`，这些方法在其他程序中并未使用**。

我们刚刚打破了**接口分离原则**。

为了避免这种情况，我们可以创建一个新的模块，它直接从 `FeatureProcessor` 继承，而不是从 `Normalizer` 继承，从而降低代码库中的层次级别。

```py
class MeanNormalizer(FeatureProcessor):
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        minimum = features.min()
        maximum = features.max()
        mean = features.mean()
        return (features - mean) / (maximum - minimum)
```

> 在书籍 [《实用程序员》](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) 中，作者建议尽量保持模块层次结构尽可能小，以避免因过度具体的细节而使代码复杂化。

## 依赖厌恶原则

**依赖厌恶原则**指出：

> 抽象不应当依赖于细节。细节应当依赖于抽象。

假设你想添加另一个分类值编码器，例如使用 Sklearn 库中的 `OrdinalEncoder` 而不是 `LabelEncoder`。

为了尊重其他 SOLID 原则，我们可以创建新的模块，如 `LabelEncoderProcessor` 和 `OrdinalEncoderProcessor`。

```py
class LabelEncoderProcessor(FeatureProcessor):
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        encoder = LabelEncoder() # <<<<
        array = encoder.fit_transform(features)
        array = np.atleast_2d(array) # Transform array into 2D from 1D or 2D arrays
        processed_df = pd.DataFrame({name: data for name, data in zip(features.columns, array)})
        return processed_df

class OrdinalEncoderProcessor(FeatureProcessor):
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        encoder = OrdinalEncoder() # <<<<
        array = encoder.fit_transform(features)
        array = np.atleast_2d(array) # Transform array into 2D from 1D or 2D arrays
        processed_df = pd.DataFrame({name: data for name, data in zip(features.columns, array)})
        return processed_df
```

它是有效的。但它的外观并不美观！它甚至不尊重另一个编程原则：**DRY**，**不要重复自己**！

在这种情况下，最好的解决方案是通过将 Sklearn 编码器作为 `Encoder` 类的参数来实现，而不是将其嵌入到方法中，从而减少代码库中的层次级别。

这就是**依赖厌恶原则**。

我们使用 `TransformerMixin` 基础对象作为任何 Sklearn 编码器的抽象表示，遵循**里氏替换原则**。

```py
from sklearn.base import TransformerMixin

class Encoder(FeatureProcessor):
    def __init__(self, encoder: TransformerMixin, 
                   feature_names: List[str]) -> None:
        self.encoder = encoder
        super().__init__(feature_names)

    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        array = self.encoder.fit_transform(features)
        array = np.atleast_2d(array) # Transform array into 2D from 1D or 2D arrays
        processed_df = pd.DataFrame({name: data for name, data in zip(features.columns, array)})
        return processed_df
```

这样，`Encoder` 就不再依赖于使用了哪个编码器，只要它使用 Sklearn 中的 `TransformerMixin` 对象，并且包含 `fit_transform` 方法即可。

```py
from sklearn.preprocessing import LabelEncoder, OrdinalEncoder
processor = DataProcessor(
        feature_processors=[
            Normalizer(feature_names=["feature_a"]),
            Encoder(encoder=LabelEncoder(), feature_names=["feature_b"]),
            # Or Encoder(encoder=OrdinalEncoder(), ...)
            ...
```

## 最终代码

在将 5 个原则应用到我们的代码后，它给我们带来了这个

```py
from abc import ABC, abstractmethod
from typing import List
import logging

import pandas as pd
import numpy as np
from sklearn.base import TransformerMixin
from sklearn.preprocessing import LabelEncoder

logging.basicConfig(level=logging.INFO)

class FeatureProcessor(ABC):
    def __init__(self, feature_names: List[str]) -> None:
        self.feature_names = feature_names

    @abstractmethod
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        pass

class Standardizer(FeatureProcessor):   
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        std = np.std(features)
        mean = np.mean(features)
        return (features - mean) / std

class Normalizer(FeatureProcessor):
    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        minimum = features.min()
        maximum = features.max()
        return (features - minimum) / (maximum - minimum)

class Encoder(FeatureProcessor):
    def __init__(self, encoder: TransformerMixin, 
                    feature_names: List[str]) -> None:
        self.encoder = encoder
        super().__init__(feature_names)

    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        array = self.encoder.fit_transform(features)
        array = np.atleast_2d(array) # Transform array into 2D from 1D or 2D arrays
        processed_df = pd.DataFrame({name: data for name, data in zip(features.columns, array)})
        return processed_df

class NaFiller(FeatureProcessor):
    def __init__(self, feature_names: List[str], 
                   value: int = -1) -> None:
        self.value = value
        super().__init__(feature_names)

    def process(self, df: pd.DataFrame) -> pd.DataFrame:
        features = df[self.feature_names]
        return features.fillna(value=self.value)

class DataLoader(ABC):
    @abstractmethod   
    def load_data(self, path: str) -> pd.DataFrame:
        pass

class ParquetDataLoader(DataLoader):
    def load_data(self, path: str) -> pd.DataFrame:
        return pd.read_parquet(path)

class DataSaver(ABC):
    @abstractmethod
    def save_data(self, df: pd.DataFrame, path: str) -> None:
        pass

class ParquetDataSaver(DataSaver):
    def save_data(self, df: pd.DataFrame, path: str) -> None:
        df.to_parquet(path)

class DataProcessor:
    def __init__(
        self,
        feature_processors: List[FeatureProcessor],
        data_loader: DataLoader,
        data_saver: DataSaver
    ) -> None:
        self.feature_processors = feature_processors
        self.data_loader = data_loader
        self.data_saver = data_saver     

    def process(self, path: str, output_path: str) -> None:
        df = self.data_loader.load_data(path)
        logging.info(f"Raw data: {df}")
        processed_df = pd.concat(
            [feature_processor.process(df) for feature_processor in self.feature_processors],
            axis=1
        )
        self.data_saver.save_data(df=processed_df, path=output_path)
        logging.info(f"Processed df: {processed_df}")
```

我们的项目代码已经变得高度模块化，易于扩展，并防止了开发者在项目开发过程中可能引入的大多数潜在错误。

**恭喜！**

## 结论

在这篇文章中，你学习了**5 个 SOLID 原则**以及如何将它们应用到你的代码中以提高其质量。

IT 项目自然会演变，新的需求不断被添加。在整个项目开发过程中，你的代码会迅速过时。

**因此，除了加速基础设施设置后的工作之外，学习如何构建可扩展的代码设计是至关重要的。**

**然而**，在你开始在所有项目中实施 SOLID 原则之前，我有几个观点想与你分享。

*首先*，按照这些原则对你的代码进行工程化设计使其高度灵活和可扩展，但这需要时间来构建架构。

想要在他的/她的项目中应用这些原则的人需要考虑首先执行它的相关性。

SOLID 原则是为了规模、效率和作为同一项目中其他开发者的指导方针而设计的。

**但是，数据科学家的大部分工作都是探索性的，在一个像 Jupyter 笔记本这样的单一环境中。因此，如果代码不触及生产环境，通常不需要过度设计代码。**

**其次**，应用 SOLID 原则的人可能会在创建深层层次结构时迷失方向，这涉及到继承和像 Python 这样的面向对象编程（一个子类的子类，等等…）

*[《实用程序员》](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/)*通过建议不要扩展到基类和子类之外来反对这种方法。第 4 个 SOLID 原则，即**接口隔离原则**，隐含地反对这种做法。

* * *

总结来说，这些原则非常强大，使像你这样的工程师能够与团队协同工作，并加速你的编码。

我还记得第一次在一个项目中使用 SOLID 原则。

我花了一些时间从头开始构建代码架构。

*但是，一旦一切准备就绪，我在开发新功能时的效率就大幅提升。不是因为我的编程技能提高了，而是因为新功能易于实现。*

我希望这些原则能帮助你，并指导你在科技行业的旅程中。

开心编码！

* * *

如果你喜欢这篇文章，**[请随意加入我的通讯](https://medium.com/@jeremyarancio/subscribe)。我分享关于机器学习、MLOps 和创业的内容。**

你可以通过[LinkedIn](https://www.linkedin.com/in/jeremy-arancio/)联系我，或者查看我的[GitHub](https://github.com/JeremyArancio)。

如果你是企业并且想要将机器学习应用到你的产品中，你也可以**[预约通话](https://topmate.io/jeremyarancio/555697)**！

## **参考文献**

+   *[《程序员修炼之道：从小工到专家》](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/)*，作者：大卫·托马斯，安德鲁·亨特

+   *[《代码整洁之道》](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)*，作者：罗伯特·C·马丁
