# 你可能知道 Python 中的这个设计模式，但何时使用它？

> 原文：[`towardsdatascience.com/you-may-know-this-design-pattern-in-python-but-when-to-use-it-e62c8ff7940c`](https://towardsdatascience.com/you-may-know-this-design-pattern-in-python-but-when-to-use-it-e62c8ff7940c)

![Image by Pexels from Pixabay](img/cbaeab126b9d3f6b5f4d6ad2b984a3d5.png)

图片由 [Pexels](https://pixabay.com/users/pexels-2286921/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1846774) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1846774)

如果你不再是 Python 的新手，最重要的编程技术之一就是“设计模式”，这是必须了解的。设计模式通常是最佳实践，是解决软件开发中一些典型问题和需求的最有效方法之一。

在这篇文章中，我将介绍最受欢迎的设计模式之一——**单例**。这是一种特殊的方式来定义一个类，确保它一次只能有一个实例。

我将从如何以标准方式编写单例类开始。然后，本文的主要重点是向您展示一些典型和实用的代码示例。因此，我们将了解何时使用它以及这个设计模式的最佳实践。

## 1. 如何编写一个基本的单例

![Image by eko pramono from Pixabay](img/4e61ef07955b91f2d66ac11b0ae40ca3.png)

图片由 [eko pramono](https://pixabay.com/users/nature_design-16152932/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=5241253) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=5241253)

在编写单例类之前，让我们先看看一个普通类。这样，我们就可以将其与单例进行比较。

### 1.1 一个普通类

对于一个普通类，它可以被实例化成我们需要的任何次数，并且实例之间是相互独立的。

```py
class Normal:
    pass
```

```py
normal1 = Normal()
normal2 = Normal()
```

```py
print(normal1 is normal2)
```

![](img/cea9e9795e11d9132bfe1a67298a27e8.png)

因此，`normal1` 和 `normal2` 实例是**不同的**。我们还可以验证内存地址，它们必须不相同。

```py
print(normal1)
print(normal2)
```

![](img/1e88609bf1581367f32fef395c2026eb.png)

单例设计模式的目的确保无论我们在运行程序中的任何地方多少次实例化一个类，我们都保证只有一个且只有一个实际的实例。

这意味着如果这个类的实例还不存在，我们需要创建一个。如果运行时已经有一个实例，我们就获取这个实例并重用它。因此，对于单例类，它一次永远不会超过 1 个实例。

### 1.2 单例类

![典型单例类的流程图](img/cc91ec4fe2013243842a79c196307608.png)

典型单例类的流程图

在 Python 中编写单例类的最典型和原生的方式将是使用`__new__()`函数。下面是单例类的最简单示例。

```py
class Singleton:
    _instance = None

    def __new__(cls):
        if not cls._instance:
            cls._instance = super(Singleton, cls).__new__(cls)
        return cls._instance

    def some_functions(self):
        pass
```

### 为什么“*实例*”变量以一个下划线“*”开头？

`_instance`是一个变量，用于保存单例类的现有实例。基本思想是，如果`_instance`是`None`，我们需要创建一个新的实例，否则不应创建，`_instance`将被返回。这样，它保证了这个类最多只有一个实例。下划线`_`只是 Python 中的命名约定。通常，我们使用它来表示这个变量不应该从类外部直接访问。这没有什么神奇的，但保持标准的好习惯。

### “**new**()”方法是什么？

`__new__()`方法是在 Python 类中当从当前类创建实例之前将被调用的一个静态方法。顺便说一下，它甚至在`__init__()`方法之前执行。因此，我们需要检查在`_instance`中是否已经存在实例。

### “`__new__()`”方法中的“`cls`”参数是什么？

最后，`cls`代表“类”。它提供了对类本身的引用。当调用`__new__()`方法时，它需要知道应该创建哪个类的实例。逻辑与我们使用`self`参数在`__init__(self)`函数中使用的逻辑非常相似。

现在，让我们验证这个单例类。

```py
singleton1 = Singleton()
singleton2 = Singleton()

print(singleton1 is singleton2)
```

![图片](img/3657de5923847002e1620f5d67246033.png)

这表明尽管我们实例化了`Singleton`类两次，但这两个实例实际上是同一个。我们还可以检查内存地址，它们完全相同。

![图片](img/099949cc988325539ff127e871ebd9f0.png)

## 2. 当我们需要单例

![图片由 Harry Strauss 来自 Pixabay](img/9e365235b6bf5a3e7db8bed025be68b6.png)

图片由[Harry Strauss](https://pixabay.com/users/image4you-2459255/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1353389)来自[Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=1353389)

使用单例设计模式的原因很明显。那就是，我们不希望这个类有多个实例。这可能是以下场景之一。

+   资源管理

+   全局可访问对象

+   服务提供者

### 2.1 资源管理示例 – 数据库连接

单例设计模式最典型的用例之一是数据库连接。在一个运行的程序中，我们不太可能需要连接到多个数据库。

因此，编写一个单例类来包装数据库连接，并确保它可以在程序的任何地方使用，这是一个好主意。这确保了我们不会打开太多的连接，节省系统资源，减轻并发问题等。

这里是一个典型的 SQLite3 连接单例类。顺便说一句，你可以尝试不准备任何东西就运行代码，因为[Python 内置了 SQLite3 数据库](https://medium.com/towards-data-science/do-you-know-python-has-a-built-in-database-d553989c87bd)（如果你不知道这一点，请点击链接）。

```py
import sqlite3

class DatabaseConnection:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super(DatabaseConnection, cls).__new__(cls)
            # Connect to the database
            cls._instance.connection = sqlite3.connect('example.db')
        return cls._instance

    def query(self, query):
        cursor = self.connection.cursor()
        cursor.execute(query)
        return cursor.fetchall()

    def close(self):
        self.connection.close()
```

上述代码中没有什么特别之处。它基于之前的示例，增加了两个方法。`query()`方法接受一个查询并返回结果，而`close()`方法只是用于关闭连接。

让我们创建第一个数据库连接实例，并创建一个简单的名为`TEST_TABLE`的表，并在其中插入一条记录。

```py
db_connection1 = DatabaseConnection()
# Create a table
db_connection1.query("CREATE TABLE TEST_TABLE (id int, name string)")
db_connection1.query("INSERT INTO TEST_TABLE VALUES (1, 'Chris')")
```

![图片](img/35cd97de01a5e94d8e7b301be56d0bd5.png)

该方法返回了一个空数组，因为查询没有返回任何内容。只要没有错误，就意味着一切应该都很正常。

现在，让我们创建另一个数据库连接，它们应该是同一个，因为`DatabaseConnection`是一个单例类。

```py
db_connection2 = DatabaseConnection()
print(db_connection1 is db_connection2)
```

![图片](img/0632048a8201e03643c7446a9729d855.png)

让我们尝试使用第二个数据库连接查询我们刚刚创建的表，它应该可以工作。

```py
results = db_connection2.query("SELECT * FROM TEST_TABLE;")
print(results)
```

![图片](img/d916a29282b398e6cf6bca0d6cd6a970.png)

看看，它返回了我们插入的行。现在让我们尝试关闭`db_connection1`的连接。

```py
db_connection1.close()
```

它没有返回任何内容，但连接应该已经关闭，资源已经释放。根据单例设计模式的行为，尽管我们关闭了`db_connection1`，但`db_connection2`也应该关闭，因为它们实际上是同一个实例。我们可以验证这一点。

```py
db_connection2.query("SELECT 1")
```

![图片](img/789515ff80e0fe79272040d60e349ee0.png)

错误信息告诉我们它已经被关闭了。它按预期工作得很好！

### 2.2 全局可访问对象示例 - 功能切换管理器

我们需要单例类的另一个常见场景是全局可访问对象。有时，它也可以用于持久化可以在程序中的任何地方设置和访问的配置。

例如，我们可以定义一个`FeatureToggleManager`类，并从任何视图控制器中获取单例实例，以检查是否启用了“暗黑模式”。该类定义如下。

```py
class FeatureToggleManager:
    _instance = None

    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            cls._instance = super(FeatureToggleManager, cls).__new__(cls)
            # Initialize with default feature enabling states
            cls._instance.features = {
                'new_ui': False,
                'beta_feature': False,
                'dark_mode': True
            }
        return cls._instance

    def enable_feature(self, feature_name):
        self.features[feature_name] = True

    def disable_feature(self, feature_name):
        self.features[feature_name] = False

    def is_feature_enabled(self, feature_name):
        return self.features.get(feature_name, False)
```

然后，我们可以在程序中的任何地方启用暗黑模式。

```py
feature_manager1 = FeatureToggleManager()
feature_manager1.enable_feature('dark_mode')
# Check if dark mode is enabled
feature_manager1.is_feature_enabled('dark_mode')
```

![图片](img/797583a01f20cc91475bd45c1565485a.png)

假设我们正在应用中的另一个视图控制器中，我们可以轻松地获取单例实例并检查功能状态。

```py
feature_manager2 = FeatureToggleManager()
feature_manager2.is_feature_enabled('dark_mode')
# Check if the two instances are the same one
print(feature_manager2 is feature_manager1)
```

![图片](img/edc08e07aa1c5be5131aff0d2508325f.png)

### 2.3 服务提供者 - 网络管理器

我想要展示的最后一个实际示例是网络管理器。如果我们的应用需要向 API 端点发送大量请求，而不是每次都调用`request.get()`或其他方法，我们可能希望将我们的 REST API 端点封装到不同的方法中，如下所示。

```py
import requests

class NetworkManager:
    _instance = None

    def __new__(cls, *args, **kwargs):
        if not cls._instance:
            cls._instance = super(NetworkManager, cls).__new__(cls)
            cls._instance.base_url = "https://api.example.com"
        return cls._instance

    def list_items(self, category_id):
        endpoint = f"categories/{category_id}/items"
        response = requests.get(f"{self.base_url}/{endpoint}")
        return response.json()

    def add_item(self, endpoint, item_data):
        response = requests.post(f"{self.base_url}/{endpoint}", json=item_data)
        return response.json()

    def update_item(self, endpoint, item_id, item_data):
        full_endpoint = f"{endpoint}/{item_id}"
        response = requests.put(f"{self.base_url}/{full_endpoint}", json=item_data)
        return response.json()

    def delete_item(self, endpoint, item_id):
        full_endpoint = f"{endpoint}/{item_id}"
        response = requests.delete(f"{self.base_url}/{full_endpoint}")
        return response.json()
```

在上面的例子中，我们使用了四种使用不同 RESTful 动词的方法，这些动词通常用于不同的目的。例如，当我们想要列出某个类别中的所有项目时，我们可以这样做。

```py
network_manager = NetworkManager()

items_in_category = network_manager.list_items(category_id="123")
print("Items in Category:", items_in_category)
```

当然，不要忘记我们为什么要将我们的`NetworkManager`类写成单例模式。那是因为，我们可以在应用程序的任何地方安全地访问相同的实例，而无需重复定义、配置、状态和内存资源。

## 摘要

![图片由 Joe 从 Pixabay 提供](img/aada20a0eaac76256e9df42ea81a1c44.png)

图片由 [Joe](https://pixabay.com/users/jplenio-7645255/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3125912) 提供，来源于 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3125912)

在这篇文章中，我介绍了一个软件工程中最重要设计模式之一，以及如何在 Python 中实现它。关于代码的一些常见问题也得到了解答，特别是关于`__new__()`方法的问题。

我认为这篇文章的主要贡献是提供了单例设计模式的实际使用示例。提供了三个不同但常见的现实世界示例。希望这能帮助你不仅了解如何在 Python 中编写单例类，而且了解何时使用它！

> 除非另有说明，所有图片均由作者提供
