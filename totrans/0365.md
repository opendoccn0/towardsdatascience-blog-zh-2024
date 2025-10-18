# Python 中的动态、延迟依赖注入

> 原文：[`towardsdatascience.com/dynamic-lazy-dependency-injection-in-python-a96e6980becd`](https://towardsdatascience.com/dynamic-lazy-dependency-injection-in-python-a96e6980becd)

依赖注入（DI）通过提高可测试性、解耦、可维护性和可读性来解决许多问题。然而，管理依赖项有时可能会引入新的问题。我们何时初始化它们？我们如何初始化？它们是否可以有效地重用？

为了将 DI 提升到下一个层次，我创建了[FastInject](https://pypi.org/project/fastinject)：一个 Python 包，它通过几个装饰器简化了依赖项管理。FastInject 自动处理依赖项实例化和注入，这样你可以专注于你的项目。特性：

+   **改进性能**：仅在真正需要时创建依赖项

+   **简化初始化**：依赖项动态解析

+   **避免循环导入**：依赖项解析被延迟到运行时

+   **改进灵活性**：依赖项可以受到运行时信息或配置的影响

让我们编码！

* * *

## 内容

1.  DI 复习：使用 DI 与不使用 DI 的代码比较

1.  使用 FastInject 进行依赖项管理：学习如何自动声明和注入函数中的依赖项

1.  结论：为什么 FastInject 简化了你的开发过程

> [**用一行代码将 Python 函数转换为装饰器**](https://towardsdatascience.com/turn-your-python-function-into-a-decorator-with-one-line-of-code-1ebd738f31c0)

* * *

## 复习：DI 与无 DI

依赖注入是一种设计模式，它通过**注入依赖项**而不是硬编码它们来允许你解耦应用程序中的组件。而不是你的类实例化其依赖项，它们由外部提供。

让我们比较两段代码：没有 DI 和有 DI。

* * *

### 没有 DI：一个紧密耦合的例子

这里有一个简单的类，`DatabaseHelper`，它与`PostgresConnection`紧密耦合以与数据库交互。它是紧密耦合的，因为`DatabaseHelper`在其构造函数中实例化了`PostgresConnection`：

```py
class PostgresConnection:
  def __init__(self, constring:str):
    self.constring = constring

  def execute(self, stmt:str) -> List[Dict]:
    print(f"simulating query executing '{stmt}' on {self.constring}..")
    return [{'id': 1, 'data': 'xxx'}]

class DatabaseHelper:
  dbcon:PostgresConnection

  def __init__(self, constring:str):
    self.dbcon = PostgresConnection(constring=constring)

  def get_users(self):
    return self.dbcon.execute("select * from users")
```

使用方法：

```py
dbhelper = DatabaseHelper(constring="user:passs@mydatabase")
users:List[Dict] = dbhelper.get_users()
print(users)
```

这种方法的问题：

+   **紧密耦合的类**：`DatabaseHelper`必须知道连接字符串以及如何创建一个`PostgresConnection`。

+   **不灵活**：由于在`DatabaseHelper`类中硬编码，无法将`PostgresConnection`替换为例如`SqlServerConnection`。

+   **测试困难**：由于紧密耦合，测试`DatabaseHelper`相当困难。你需要在测试中使用补丁和模拟，这使得测试相当繁琐。

+   **降低可读性**：所有这些相互关联的依赖项使代码更难维护。

> [**Python: **init**不是构造函数：Python 对象创建的深入探讨**](https://towardsdatascience.com/python-init-is-not-a-constructor-a-deep-dive-in-python-object-creation-9134d971e334)

* * *

### 使用 DI：一个松耦合示例

我们将使用依赖注入进行重构。首先，我们将使用抽象基类 (ABC) 创建一个通用的 `Connection` 接口。

```py
import abc
from typing import Dict, List

class Connection(abc.ABC):
    @abc.abstractmethod
    def execute(self, stmt: str) -> List[Dict]:
        pass

class PostgresConnection(Connection):
    def __init__(self, constring:str):
        self.constring = constring

    def execute(self, stmt:str) -> List[Dict]:
        print(f"simulating query executing '{stmt}' on {self.constring}..")
        return [{'id': 1, 'data': 'xxx'}]
```

现在，我们将重新编写 `DatabaseHelper` 以接受任何 `Connection` 实例：

```py
class DatabaseHelper:
    dbcon:Connection
    def __init__(self, dbcon:Connection):
        self.dbcon = dbcon
    def get_users(self):
        return self.dbcon.execute("select * from users")
```

用法（注意我们向 `DatabaseHelper` 注入 `PostgresConnection`）：

```py
dbcon_postgres = PostgresConnection(constring="user:passs@mydatabase")
  dbhelper = DatabaseHelper(dbcon=dbcon_postgres)
  users:List[Dict] = dbhelper.get_users()
  print(users)
```

优点：

+   **松耦合类**：`DatabaseHelper` 接受 `PostgresConnection` 和实现 `Connection` ABC 的任何其他类

+   **可测试性**：您可以使用模拟连接对 `DatabaseHelper` 进行单元测试

+   **运行时灵活性**：我们可以在运行时交换连接类型：

```py
if os.getenv("DB_TYPE") == "sqlserver":
    dbcon = SqlServerConnection(constring="user:pass@sqlserverhost")
else:
    dbcon = PostgresConnection(constring="user:pass@postgreshost")
dbhelper = DatabaseHelper(dbcon=dbcon)
```

> [**Cython 入门：两步实现 30 倍更快的代码**](https://towardsdatascience.com/cython-for-absolute-beginners-30x-faster-code-in-two-simple-steps-bbb6c10d06ad)

* * *

## FastInject：管理可注入依赖

虽然依赖注入解决了许多问题，但也引入了挑战：

+   **何时以及如何初始化依赖项**？

+   我们如何管理**循环导入**或**依赖图**？

我们将使用 FastInject 来处理这些关注点。只需**声明依赖项**为**可注入的**，它们将被**实例化**和**自动注入**。

您不需要手动实例化依赖项并将它们导入到您的应用程序中。依赖项在运行时而不是在导入时解析，从而减少了循环依赖的可能性。

* * *

## 最小示例：延迟注入

这是一个简单的服务*.* 使用 `injectable` 装饰器，我们将将其标记为可注入：

```py
import time, datetime
from fastinject import injectable

@injectable()           # <-- Declares TimeStamp to be injectable
class TimeStamp:
    ts: float

    def __init__(self) -> None:
        self.ts = time.time()
   @property
    def datetime_str(self) -> str:
        return datetime.datetime.fromtimestamp(self.ts).strftime("%Y-%m-%d %H:%M:%S")
```

我们想将 `TimeStamp` 注入到函数中；只需添加 `inject` 装饰器：

```py
from fastinject import inject
from services import TimeStamp

@inject()               # <-- Injects required services into function
def function_with_injection(ts: TimeStamp):
    print(f"In the injected function, the current time is {ts.datetime_str}.")

if __name__ == "__main__":
    function_with_injection()
```

这两个装饰器足以将 `TimeStamp` 的实例注入到函数中！关键点：

+   函数调用时不带任何参数：它们将在运行时**自动注入**。这正是`inject`装饰器所做的事情。

+   由于我们不需要导入 `TimeStamp` 的实例，因此不再有导入错误或循环依赖。一旦 `inject` 装饰器识别到函数中的 `TimeStamp` 类型提示，它将创建并提供一个实例。

> [**参数 vs 关键字参数：在 Python 中调用函数最快的方式是哪个？**](https://towardsdatascience.com/args-vs-kwargs-which-is-the-fastest-way-to-call-a-function-in-python-afb2e817120)

* * *

## 单例依赖

一些服务在整个应用程序的生命周期内只需要一个实例。这些所谓的单例对于确保共享资源，如数据库连接或 API 客户端，不会被不必要地重新创建非常有用。

通过声明可注入的`作用域`为`单例`，在应用程序的生命周期内不会创建超过一个实例，从而节省了重新创建实例的时间和资源：

```py
from typing import Dict, List
from src.fastinject import inject, injectable, singleton

@injectable(scope=singleton)           # <-- set scope to singleton
class ApiClient:
    def __init__(self) -> None:
        pass

    def get_users(self) -> List[Dict]:
        """retrieves users from the database"""
        return [{"id": 1, "name": "mike"}]
```

用法：

```py
@inject()
def function_1(api_client: ApiClient):
    print(f"fn1: Get users with api-client {id(api_client)}")
    return api_client.get_users()

@inject()
def function_2(api_client: ApiClient):
    print(f"fn2: Get users with api-client {id(api_client)}")
    return api_client.get_users()
```

两个函数都将接收到`ApiClient`的相同实例。

* * *

## 嵌套依赖

有时需要指定**如何创建依赖项**，特别是当某些依赖项相互依赖时，例如在我们之前的示例中，`DatabaseHelper` 需要一个 `DatabaseConnection` 实例。

为了指定某些服务需要如何实例化，FastInject 提供了一个`ServiceConfig`类。这允许你创建一个具有方法的类，这些方法详细说明了某些服务需要如何实例化。

在下面的示例中，我们提供了两个服务：`AppConfiguration`和`DatabaseConnection`（它依赖于`AppConfiguration`）：

```py
@injectable()
class MyServiceConfig(ServiceConfig):
    @provider
    def provide_app_config(self) -> AppConfiguration:
        return AppConfiguration("my_db_config_string")

    @singleton
    @provider
    def provide_database_connection(self) -> DatabaseConnection:
        return DatabaseConnection(
          connection_string=self.provide_app_config().connection_string
        )
```

关键点：

+   `MyServiceConfig`必须继承自`ServiceConfig`

+   使用`@injectable`装饰器使服务配置中指定的所有服务可注入。

+   所有使用`provider`装饰的方法都提供可注入类型

+   我们可以在配置中装饰服务；例如，通过声明数据库连接是一个单例

+   FastInject 自动解析依赖关系图

* * *

## 重复的类型、其他选项和演示

下面的列表包含 FastInject 提供的其他一些功能。你可以在这里查看[完整列表和演示](https://github.com/mike-huls/fastinject/?tab=readme-ov-file#How-to)。

+   使用**单例**

+   注册**相同类型的多个服务**

+   使用注册表在运行时**[添加服务](https://github.com/mike-huls/fastinject/blob/master/demo/demo5_add_and_get_services_from_registry.py)**

+   使用注册表在运行时**[添加服务配置](https://github.com/mike-huls/fastinject/blob/master/demo/demo6_add_and_get_service_config_imperatively.py)**

+   使用**[多个注册表](https://github.com/mike-huls/fastinject/blob/master/demo/demo7_multiple_registries.py)**

+   **[验证所有已注册的服务](https://github.com/mike-huls/fastinject/blob/master/demo/demo9_eagerly_validate.py)**。这对于启动应用程序特别方便

> [**用两行 Python 代码应用 Python 多进程**](https://towardsdatascience.com/applying-python-multiprocessing-in-2-lines-of-code-3ced521bac8f)

* * *

## 结论

为了充分利用依赖注入的好处，管理你的依赖关系非常重要。控制服务实例的创建和注入时机和方式对于项目简单、易于扩展、易于维护和测试至关重要。

通过 FastInject，我希望展示了一种适合初学者的、简单直接的方法来自动实例化和注入服务实例。通过动态解析依赖关系，我们避免了循环导入，简化了开发过程。此外，延迟初始化确保服务仅在需要时创建，从而提高了性能和资源效率。

我希望这篇文章像我预期的那样清晰，但如果不是这样，请告诉我我可以如何进一步澄清。同时，查看我关于各种编程相关主题的**[其他文章](https://mikehuls.com)**。

开心编码！

— Mike

P.s：像我这样做吗？[关注我](http://mikehuls.medium.com)!
