# 从数据科学到应用的七个必备技能

> 原文：[`towardsdatascience.com/seven-requisite-skills-for-navigating-from-data-science-to-applications-d23e04f7ee1f`](https://towardsdatascience.com/seven-requisite-skills-for-navigating-from-data-science-to-applications-d23e04f7ee1f)

![图片由作者提供（Ideogram）](img/b4c4129024c8362b928eaac94c1b9ae4.png)

图片由作者提供（Ideogram）

回到我的大学时代，我在数据科学项目中的角色就像是一位炼金术士——通过实验各种复杂的 AI 模型，从我的专业数据中挖掘变量之间的关系。强大的 AI 算法通过超越传统的统计方法和基于物理的模型，一直让我感到惊讶。然而，真正的挑战始于我于 2022 年成为行业中的 AI 工程师之后。从那时起，数据科学的技术栈迅速扩展到了我并不熟悉的领域。我在行业中的第一个挑战是将一个模型部署到生产环境中，要求其具有可靠性、可维护性和可扩展性。回顾我的挣扎，我意识到将 AI 模型从原型转换为生产就绪的应用程序，不过是以下几种因素的组合

+   **良好的设计模式**

+   **健壮的代码**

+   **高效的部署策略**

本文是一篇综合指南，总结了从我的早期子文章中的七个关键主题。每个主题都探讨了在行业层面开发和部署数据科学项目的一个方面：

1.  **代码模块化**

1.  **数据验证**

1.  **抽象**

1.  **配置管理**

1.  **Web 服务**

1.  **API 文档**

1.  **Docker 和云**

以一个流量预测应用作为案例研究，本文将深入探讨每个主题的核心概念和演示，为初级行业数据科学家提供强大的工具，以增强他们的职业技能。让我们开始 AI 工程的旅程吧！

* * *

## 1. 模块化组织代码

模块化将程序划分为更小、更独立的模块。模块化代码使得维护和调试更加容易，因为错误可以在特定的模块内解决。模块化代码还增加了可扩展性，因为当你添加新功能时，你只需要修改特定模块的代码。此外，创建代码模块使得多个开发者可以同时在不同部分的项目上工作。

### 示例

这是我们的流量预测应用程序代码的目录结构：

```py
.gitignore
config.yaml
Dockerfile
LICENSE
main_service.py
main_train.py
README.md
requirements.txt
├── adapter
├── config
├── domain
├── model
├── resources
├── service
├── test
└── utils
```

我们的组织流量预测应用程序可以组织成以下代码模块：

+   `adapter`: 从各种来源读取数据，并将它们转换为 AI 模型训练和推理所需的格式。

+   `config`: 指定 AI 应用程序管道不同组件的可配置参数，例如数据读取、模型训练和服务部署。

+   `domain`: 定义数据模式以保持数据流的连续性。

+   `model`：组织与模型训练和推理相关的函数，包括 PyTorch 的数据加载器设置和训练循环。

+   `resources`：存储模型训练过程中的中间资产，例如数据缩放器和模型检查点。

+   `service`：存档 Web 框架代码以运行模型服务。

+   `test`：编写单元和集成测试函数。

+   `utils`：定义可以在其他模块中使用的函数，例如日期格式化。

通过将项目划分为模块，开发工作变得更加可管理和可追踪。尽管上述代码结构遵循软件设计原则，但它并非唯一适用的结构。你可以找到适合你项目的模板。

* * *

## 2. 自动化数据验证

数据验证确保数据格式正确，降低错误风险并提高应用程序对变化的鲁棒性。验证数据的解决方案是在管道的关键组件中定义输入和输出数据的标准和可读性模式。在 Python 中，通过三个广泛使用的库加速了各种数据类型的验证过程：

+   `pydantic`：验证任何类型的数据。

+   `pandera`：验证表格数据。

+   `jsonschema`：验证 JSON 数据。

![图 1. Python 数据验证工具。来源：作者。](img/05c8da9a527af3edc525847d2075d036.png)

图 1. Python 数据验证工具。来源：作者。

### 示例

流量预报应用需要训练数据的具体格式和 Web 请求中的参数。

+   **验证训练数据格式**

使用 pandera 定义的数据模式会自动检查输入数据的格式。例如，来自不同来源的气象数据记录必须在输入模型之前格式化为遵循 MeteoModel 模式。

```py
# @File: data_schema.py

from pandera import DataFrameModel
import pandera as pa

class MeteoModel(DataFrameModel):
    '''Meteorological data schema'''
    id: str
    time: str
    temperature_max: float = pa.Field(nullable=True)
    temperature_min: float = pa.Field(nullable=True)
    precipitation: float = pa.Field(nullable=True)
    evapotranspiration: float = pa.Field(nullable=True)

......
```

可以通过调用`MeteoModel.validate`直接使用模式验证数据格式：

```py
import pandas as pd

meteo_df = pd.DataFrame({
    'id': ['10251335', '10251335', '10251335', '10251335'],
    'time': ['2021-01-01', '2021-01-02', '2021-01-03', '2021-01-04'],
    'temperature_max': [10.0, 11.0, 12.0, 13.0],
    'temperature_min': [5.0, 6.0, 7.0, 8.0],
    'precipitation': [0.0, 0.1, 0.2, 0.3],
    'evapotranspiration': [0.0, 0.1, 0.2, 0.3]
})

try:
    MeteoModel.validate(meteo_df)
except Exception as e:
    print(e)
```

+   **验证请求参数**

Web 请求参数应以 JSON 格式提供，这是 Web API 的标准。流量预报服务以`site_id`和`forecast_days`作为输入参数：

```py
# @File: query_schema.py

ForecastRequestSchema = {
    "type": "object",
    "properties": {
        "site_id": {"type": "string"},
        "forecast_days": {"type": "integer", "maximum": 5, "minimum": 1},
    },
    "required": ["site_id", "forecast_days"]
}

......
```

使用预定义的模式，我们可以捕获有关无效请求参数的错误：

```py
from jsonschema import validate

request_data = {
    "site_id": "USGS-12345678",
    "forecast_days": 3
}

try:
    validate(instance=request_data, schema=ForecastRequestSchema)
except Exception as e:
    print(e)
```

### 探索更多

> [**从数据科学到生产：自动数据验证**](https://python.plainenglish.io/from-data-science-to-production-data-validation-20dae4ad0c62)

* * *

## 3. 抽象

在数据科学项目中，我们经常编写重复的代码以处理来自各种来源的数据等逻辑。为了避免重复，最好的方法是维护管道的主要逻辑并使其可重用。在 Python 中，你可以使用`abc`库中的抽象类编写在不同情况下都能工作的通用代码，这简化了未来的扩展。

### 示例

为了处理流量预报应用中不同的气象数据来源，定义了`AbstractMeteoReader`作为具体数据读取器的模板。

```py
# @File: abstract_reader.py

from domain.data_schema import MeteoModel
from abc import ABC, abstractmethod
from pandera.typing import DataFrame

class AbstractMeteoReader(ABC):
    '''Abstract class for the reader of meteorological data'''

    @abstractmethod
    def __init__(self, **kwargs):
        pass

    @abstractmethod
    def get_site_history_daily_meteo(self, site_id: str, lat: float, lon: float, history_days: int) -> DataFrame[MeteoModel]:
        pass

    @abstractmethod
    def get_site_forecast_daily_meteo(self, site_id: str, lat: float, lon: float, forecast_days: int) -> DataFrame[MeteoModel]:
        pass

......
```

所有具体的读取器都应该继承抽象类并实现公共函数 `get_site_history_daily_meteo` 和 `get_site_forecast_daily_meteo`。以下是 Open-Meteo 天气数据读取器的代码：

```py
# @File: meteo_reader.py

from domain.data_schema import MeteoModel
from config.config_data import OpenMeteoDataConfig
from adapter.abstract_reader import AbstractMeteoReader
from pandera.typing import DataFrame

class OpenMeteoReader(AbstractMeteoReader):
    '''Data reader for Open-meteo meteorological data'''

    def __init__(self):
        self.config = OpenMeteoDataConfig

    def get_site_history_daily_meteo(self, site_id: str, latitude: float, longitude: float, history_days: int) -> DataFrame[MeteoModel]:
        ......

    def get_site_forecast_daily_meteo(self, site_id: str, latitude: float, longitude: float, forecast_days: int) -> DataFrame[MeteoModel]:
        ......

class XXXXMeteoReader():
    '''Data reader for another meteorological data'''
    ......
```

### 探索更多

> [**从数据科学到生产：模型部署的抽象类**](https://medium.com/@yangwconion/from-data-science-to-production-abstract-your-code-c48768fecb59)

* * *

## 4\. 配置管理

配置管理使数据科学应用适应不同的环境和用例。可配置的参数包括数据读取选项、模型超参数、网络服务端口等。一种推荐的做法是将配置与代码分离，而不是在函数内部硬编码。在 Python 中，配置可以在 INI 文件、YAML 文件或 Python 类中定义。

![图 2\. Python 中配置管理的选项。来源：作者。](img/98a9f024580c9b9df62ce9ec794a3419.png)

图 2\. Python 中配置管理的选项。来源：作者。

### 示例

流量预测应用程序预计将与不同的数据源一起工作，这意味着它将与流量和气象数据集的不同组合一起工作。我们通过 `config.yaml` 文件向最终用户公开数据源选项，使预测适用于多个预定义区域。

```py
# @File: config.yaml

data:
  flow_data: usgs
  meteo_data: open-meteo
service:
  port: 8888
```

`YAML` 文件指定了清晰且易于阅读的参数，这些参数可以被最终用户修改并在每次部署中加载。同时，通过内部 Python 类，如 `OpenMeteoDataConfig`，定义了用户的不可变配置。

```py
# @File: config_data.py

import yaml

with open('config.yaml', 'r') as file:
    BaseConfig = yaml.safe_load(file)

class DataConfig:
    flow_data = BaseConfig['data']['flow_data']
    weather_data = BaseConfig['data']['meteo_data']
    history_days = 365 * 30

class OpenMeteoDataConfig:
    lag_days = 4
    varnames = ["temperature_2m_max", "temperature_2m_min", "precipitation_sum", "et0_fao_evapotranspiration"]

......
```

### 探索更多

> [**从数据科学到生产：ML 代码的配置管理**](https://medium.com/@yangwconion/from-data-science-to-production-configuration-management-d4926021e369)

* * *

## 5\. 构建服务 API

要将模型集成到软件或应用程序中，常用的方法是创建一个标准的网络服务接口，称为应用程序编程接口 (API)。API 包含一组可供最终用户或其他工程师访问的 URL。Python 中最受欢迎的 Web 框架库包括 `Flask`、`Tornado` 和 `Django`。它们为开发网络服务提供了高性能的后端。

![图 3\. 将 AI 模型作为网络服务部署。来源：作者。](img/2a23b66fee1c08afbcf0f8c13378e87f.png)

图 3\. 将 AI 模型作为网络服务部署。来源：作者。

### 示例

流量预测应用程序使用 `Tornado` 创建网络服务。一个 `Tornado` 网络应用程序由三部分组成：执行您的推理管道代码的 `tornado.web.RequestHandler` 对象、将请求路由到相应处理器的 `tornado.web.Application` 对象以及运行服务器的 `main` 函数。我们定义了三个处理器：

+   `InfoHandler`：从本地数据库查询站点信息。

+   `ForecastHandler`：将数据输入到预测模型中并生成预测。

+   `HealthHandler`：验证服务连接。

```py
# @File: main_service.py

from service.info_service import InfoService
from service.forecast_service import ForecastService
from config.config_service import ServiceConfig
import asyncio
import tornado
from tornado.concurrent import run_on_executor
import concurrent

class BaseHandler(tornado.web.RequestHandler):

    executor = concurrent.futures.ThreadPoolExecutor(max_workers=10)

    @run_on_executor
    def _process_get(self, service):
        query = self.request.arguments
        for key, value in query.items():
            query[key] = str(value[0].decode('utf-8'))
        print(query)
        response = service.execute(query)
        return response

class HealthHandler(BaseHandler):

    async def get(self):
        self.write("OK")

class InfoHandler(BaseHandler):

    async def get(self):
        service = InfoService()
        response = await self._process_get(service)
        self.write(response)

class ForecastHandler(BaseHandler):

    async def get(self):
        service = ForecastService()
        response = await self._process_get(service)
        self.write(response)

class Application(tornado.web.Application):

    _routes = [
        tornado.web.url(r"/healthCheck", HealthHandler),
        tornado.web.url(r"/info", InfoHandler),
        tornado.web.url(r"/forecast", ForecastHandler)
    ]

    def __init__(self):
        super(Application, self).__init__(self._routes)

async def main():
    app = Application()
    app.listen(ServiceConfig.port)
    await asyncio.Event().wait()

if __name__ == "__main__":
    asyncio.run(main())
```

在服务器上运行代码会暴露三个外部请求的 URL：`http://<ip>:<port>/healthCheck`、`http://<ip>:<port>/info`和`http://<ip>:<port>/forecast`。

### 探索更多

> [**从数据科学到生产：使用 Tornado 构建模型服务**](https://python.plainenglish.io/from-data-science-to-production-building-a-model-service-using-tornado-4861e5bc0c3f)

* * *

## 6. 使用 Swagger 简化 API 文档

API 文档简化了其他开发者对模型的集成。`OpenAPI`规范为 Web API 提供了一个标准描述格式，而手动编写详细的文档可能很繁琐。幸运的是，`Swagger UI`工具可以直接从应用程序代码生成 API 文档。`Swagger UI`的强大功能包括：

+   **自动文档**

+   **交互式界面**

+   **定义明确的结构 & 模式**

![图 4. API 文档的概念。来源：作者](img/04535af17baf4576873b190aedd87071.png)

图 4. API 文档的概念。来源：作者

### 示例

`tornado_swagger` Python 库与`Tornado` Web 框架协同工作，以自动化 API 文档生成。它创建了一个用户友好的 UI 页面（`http://<ip>:<port>/doc`），与 Web 服务一同部署。借助`tornado_swagger`，流量预测应用的`Swagger UI`显示了三个 API 方法：

1.  **健康检查 API**：验证服务连接性。

1.  **信息 API**：列出用于预测的河流站点。

1.  **预测 API**：预测给定测站未来的流量。

以及两个响应数据结构：

1.  **InfoResponse**：信息 API 返回的数据模式。

1.  **ForecastResponse**：预测 API 返回的数据模式。

![图 5. 流量预测项目中 Swagger 文档的元素。来源：作者](img/cf3523df08a5cd9653225ab0c8c2052f.png)

图 5. 流量预测项目中 Swagger 文档的元素。来源：作者

API 方法和数据结构的详细信息通过添加到应用程序代码中的注释进行指定，这些注释可以被`tornado_swagger`解析以生成文档 UI。此外，API 文档支持直接交互，便于理解和测试。

![图 6. Swagger 文档中 API 方法和数据模式的定义。来源：作者](img/ee078b9d1d00b91b1b524121d58f31c7.png)

图 6. Swagger 文档中 API 方法和数据模式的定义。来源：作者

### 探索更多

> [**从数据科学到生产：使用 Swagger 生成 API 文档**](https://pub.towardsai.net/from-data-science-to-production-generating-api-documentation-with-swagger-3944e2e57749)

* * *

## 7. 云部署：Docker 和 AWS Fargate

最后一步是在云环境中部署模型。专注于模型构建和优化的数据科学家期望在处理部署基础设施和可扩展性方面投入很少的努力。在无服务器云平台上启动容器化应用程序是一种流行的方法，涉及两个工具：

1.  **Docker**：创建轻量级和可移植的容器化应用程序。

1.  **AWS Fargate**：在无服务器云环境中运行容器化工作负载。

### 示例

![图 7. AWS Fargate 的概念。来源：作者。](img/f237411bb1499db0c89c50ec8c46ba7d.png)

图 7. AWS Fargate 的概念。来源：作者。

部署过程中的关键步骤包括：

1.  构建 Docker 镜像

1.  将镜像上传到远程仓库

1.  在 Amazon Elastic Container Service (ECS)中创建集群

1.  在 ECS 中创建任务定义

1.  创建一个服务，指定为 Fargate 实例，以运行预定义的任务

forecast-service 已在我们的 TestCluster 上部署到 ECS。AWS Fargate 自动编排服务的启动并根据实时资源需求调整任务数量。

![图 8. AWS Fargate 服务控制台。来源：作者。](img/7700b59555a8227c7a75029693546b77.png)

图 8. AWS Fargate 服务控制台。来源：作者。

### 探索更多

> [**从数据科学到生产：在云环境中简化模型部署**](https://pub.towardsai.net/from-data-science-to-production-streamlining-model-deployment-in-cloud-environment-0a4eff3148dd)

* * *

## 摘要

将数据科学项目转变为生产就绪应用程序需要干净的代码和高效的部署。本文将引导你通过从代码管理到云部署的几个关键部分。每个部分介绍核心思想和相应的工具。遵循这些部分后，入门级数据科学家可以开发健壮、可扩展和可扩展的应用程序，使他们的模型能够快速对公众开放。

每个主题的更多详细信息可以在每个部分的扩展阅读中找到。我也很期待了解更多关于你在旅途中可能遇到的任何额外技能。
