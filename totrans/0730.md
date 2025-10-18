# 在机器学习项目中利用 Python 继承

> 原文：[`towardsdatascience.com/leverage-python-inheritance-in-ml-projects-52e7e16401ab`](https://towardsdatascience.com/leverage-python-inheritance-in-ml-projects-52e7e16401ab)

## 简介

许多初涉机器学习的人没有强大的计算机工程背景，当他们需要在一个真实产品上工作时，他们的代码可能会很混乱，难以管理。这就是为什么我总是强烈建议学习使用编码最佳实践，这将使你能够在团队中顺利工作，并提升你正在工作的项目。今天我想谈谈 Python 继承，并展示一些如何在机器学习领域使用它的简单示例。

> 在[软件开发](https://en.wikipedia.org/wiki/Software_development)和其他[信息技术](https://en.wikipedia.org/wiki/Information_technology)领域，**技术债务**（也称为**设计债务**或**代码债务**）是指由于解决方案优先考虑便利性而牺牲长期设计所隐含的成本。

如果你想要了解更多关于设计模式的知识，你可能对我的[一些之前的文章](https://medium.com/towards-data-science/design-patterns-with-python-for-machine-learning-engineers-prototype-fcc1358a862d)感兴趣。

## Python 继承

继承不仅仅是 Python 的概念，它是面向对象编程中的通用概念。因此，在本教程中，我们必须处理类和对象，这是在 Python 中相对于其他语言（如 Java）不太常用的编程范式。

在面向对象编程（OOP）中，我们可以定义一个代表世界中的某个事物的通用类，例如，一个 Person，我们简单地通过以下方式定义其姓名、姓氏和年龄。

```py
class Person:
    def __init__(self, name, surname, age):
        self.name = name
        self.surname = surname
        self.age = age

    def __str__(self):
        return f"Name: {self.name}, surname: {self.surname}, age: {self.age}"

    def grow(self):
        self.age +=1
```

在这个课程中，我们定义了一个简单的[构造函数](https://en.wikipedia.org/wiki/Constructor_(object-oriented_programming)#:~:text=In%20class%2Dbased%2C%20object%2D,to%20set%20required%20member%20variables.)（***init***）。然后我们定义了***str***方法，它将负责以我们期望的方式打印对象。最后，我们有*grow()*方法来使人物年龄增长一岁。

现在我们可以实例化一个对象并使用这个类。

```py
person = Person("Marcello", "Politi", 28)
person.grow()
print(person)

# output wiil be
# Name: Marcello, surname: Politi, age: 29
```

现在如果我们想要定义一个特定类型的人，比如一个工人呢？嗯，我们可以像之前一样做，但是我们需要添加另一个输入变量来添加其薪水。

```py
class Worker:
    def __init__(self, name, surname, age, salary):
        self.name = name
        self.surname = surname
        self.age = age
        self.salary = salary

    def __str__(self):
        return f"Name: {self.name}, surname: {self.surname}, age: {self.age}, salary: {self.salary}"

    def grow(self):
        self.age +=1
```

就这样。但这真的是最佳实现方式吗？你看，**大多数工人代码与 Person 代码相同**，这是因为工人是特定的人，并且与人的共同点很多。

我们可以告诉 Python，工人应该从 Person 继承一切，然后手动添加所有一般人员没有的东西。

```py
class Worker(Person):
    def __init__(self, name, surname, age, salary):
        super().__init__(name, surname, age)
        self.salary = salary

    def __str__(self):
        text = super().__str__()
        return text + f",salary: {self.salary}"
```

在工人类中，构造函数通过使用*super()*关键字调用 Person 类的构造函数，并添加了薪水变量。

定义 ***str*** 方法时也是这样。我们使用与 Person 相同的文本返回，并使用 super 关键字添加工资，当打印对象时。

## 机器学习中的继承

在机器学习中，没有关于何时使用继承的规则。我不知道你正在做什么项目，或者你的代码看起来像什么。我只是想强调，你应该在你的代码库中采用面向对象范式。但是，让我们看看一些如何使用继承的例子。

### 定义一个 BaseModel

让我们编写一个由一些标准变量定义的基本机器学习模型类。这个类将有一个加载数据的方法，一个训练方法，一个评估方法，还有一个预处理数据的方法。然而，每个特定的模型将会有不同的数据预处理方式，因此继承自基本模型的子类应该重写预处理方法。请注意，BaseMLModel 本身继承自 ABC 类。这是告诉 Python 这个类是一个抽象类，不应该被使用，但它只是一个构建子类的模板。

对于标记为 @abstractmethod 的 _preprocess_train*data* 也是同样的道理。这意味着子类必须重新实现这个方法。

查看这个视频了解更多关于抽象类和方法的信息：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FUDmJGvM-OUw%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DUDmJGvM-OUw&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FUDmJGvM-OUw%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FUDmJGvM-OUw%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DUDmJGvM-OUw&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FUDmJGvM-OUw%2Fhqdefault.jpg&type=text%2Fhtml&schema=youtube)

```py
from abc import ABC, abstractmethod
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
from sklearn.ensemble import RandomForestClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.datasets import load_iris
import numpy as np

class BaseMLModel(ABC):
    def __init__(self, test_size=0.2, random_state=42):
        self.model = None  # This will be set in subclasses
        self.test_size = test_size
        self.random_state = random_state
        self.X_train = None
        self.X_test = None
        self.y_train = None
        self.y_test = None

    def load_data(self, X, y):
        self.X_train, self.X_test, self.y_train, self.y_test = train_test_split(
            X, y, test_size=self.test_size, random_state=self.random_state
        )

    @abstractmethod
    def preprocess_train_data(self):
        """Each model can define custom preprocessing for training data."""
        pass

    def train(self):
        self.X_train, self.y_train = self.preprocess_train_data()
        self.model.fit(self.X_train, self.y_train)

    def evaluate(self):
        predictions = self.model.predict(self.X_test)
        return accuracy_score(self.y_test, predictions)
```

现在，让我们看看我们如何从这个类继承。首先，我们可以实现一个 LogisticRegressionModel。它将有自己的预处理算法。

```py
 class LogisticRegressionModel(BaseMLModel):
    def __init__(self, **kwargs):
        super().__init__()
        self.model = LogisticRegression(**kwargs)

    def preprocess_train_data(self):
        #Standardize features for Logistic Regression
        mean = self.X_train.mean(axis=0)
        std = self.X_train.std(axis=0)
        X_train_scaled = (self.X_train - mean) / std
        return X_train_scaled, self.y_train
```

然后，我们可以定义我们想要的任意多的子类。我在这里定义了一个用于随机森林的子类。

```py
class RandomForestModel(BaseMLModel):
    def __init__(self, n_important_features=2, **kwargs):
        super().__init__()
        self.model = RandomForestClassifier(**kwargs)
        self.n_important_features = n_important_features

    def preprocess_train_data(self):
        #Select top `n_important_features` features based on variance
        feature_variances = np.var(self.X_train, axis=0)
        top_features_indices = np.argsort(feature_variances)[-self.n_important_features:]
        X_train_selected = self.X_train[:, top_features_indices]
        return X_train_selected, self.y_train
```

然后，我们可以在主函数中使用所有这些：

```py
if __name__ == "__main__":
    # Load dataset
    data = load_iris()
    X, y = data.data, data.target

    # Logistic Regression
    log_reg_model = LogisticRegressionModel(max_iter=200)
    log_reg_model.load_data(X, y)
    log_reg_model.train()
    print(f"Logistic Regression Accuracy: {log_reg_model.evaluate()}")

    # Random Forest
    rf_model = RandomForestModel(n_estimators=100, n_important_features=3)
    rf_model.load_data(X, y)
    rf_model.train()
    print(f"Random Forest Accuracy: {rf_model.evaluate()}")
```

## 最后的想法

Python 在 ML 项目中的继承的主要好处之一是设计模块化、可维护和可扩展的代码库。继承通过在基类中编写通用逻辑来避免冗余代码，例如 BaseMLModel。因此，减少了代码重复。继承还使得在基类中封装通用行为变得容易，允许子类定义特定细节。

在我看来，主要的好处是，一个组织良好、面向对象的代码库允许团队中的多个开发者独立地工作在不同的部分。在我们的例子中，一个首席工程师可以定义基本模型，然后每个开发者可以专注于一个算法并编写子类。

在深入研究复杂的设计模式之前，专注于利用面向对象编程的最佳实践。这样做将使你比机器学习领域的许多其他程序员表现得更好。

如果你喜欢这篇文章，请关注我的[Medium](https://medium.com/@marcellopoliti)！ 😁

💼 [领英](https://www.linkedin.com/in/marcello-politi/) ️| 🐦 [X (Twitter)](https://x.com/Marcello_AI) | [💻](https://emojiterra.com/laptop-computer/) [网站](https://marcello-politi.super.site/)
