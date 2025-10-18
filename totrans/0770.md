# 掌握 Airflow 变量

> 原文：[`towardsdatascience.com/mastering-airflow-variables-32548a53b3c5`](https://towardsdatascience.com/mastering-airflow-variables-32548a53b3c5)

如果多个数据管道需要与同一个 API 端点交互会发生什么？你真的需要在每个管道中声明这个端点吗？如果这个端点在不久的将来发生变化，你将不得不在每个文件中更新其值。

Airflow 变量简单而有用，用于防止在多个 DAG 之间重复声明。它们只是由键和可 JSON 序列化的值组成的简单对象，存储在 Airflow 的元数据数据库中。

如果你的代码使用令牌或其他类型的秘密，又会怎样？将它们硬编码为纯文本似乎不是一个安全的方法。除了减少重复之外，Airflow 变量还有助于管理敏感信息。在 Airflow 中有六种不同的方式来定义变量，选择适当的方法对于确保安全性和便携性至关重要。

常常被忽视的一个方面是变量检索对 Airflow 性能的影响。它可能会在调度器解析 DAG 文件时（默认为三十秒）对元数据数据库提出请求。

除非你了解调度器如何解析 DAG 以及如何从数据库中检索变量，否则很容易陷入这个陷阱。

* * *

## 定义 Airflow 变量

在讨论如何从元存储中检索变量以及应用最佳实践以优化 DAG 之前，确保基础知识正确是非常重要的。现在，让我们只关注如何在 Airflow 中实际声明变量。

如前所述，在 Airflow 中声明变量有几种不同的方式。其中一些比其他方式更安全、更便携，所以让我们来检查所有这些方式，并尝试理解它们的优缺点。

### 1. 从用户界面创建变量

在这种方法中，我们将通过用户界面创建一个变量。从顶部菜单选择 `Admin` → `Variables` → `+`

![从用户界面创建新变量 - 来源：作者](img/93fa3efa18a8d8deedba31699b4b3465.png)

从用户界面创建新变量 – 来源：作者

输入键和值后，点击保存以创建它。现在，变量应该可以在变量列表中看到。默认情况下，在 UI 上创建的变量会自动存储在元数据数据库中。

![Airflow UI 上的变量列表 - 来源：作者](img/c225329c0abe411a2495855e8ad7e4bd.png)

Airflow UI 上的变量列表 – 来源：作者

注意变量的值是如何以纯文本形式显示的。如果你想在你的 Airflow 变量中存储敏感信息，那么 UI 方法可能不是最合适的选择。

此外，这个选项缺乏可移植性。如果您想重新创建一个环境，您首先必须手动从当前环境中导出它们，最后再将它们导入到新创建的环境中。

### 2. 通过导出环境变量创建变量

我们拥有的第二个选项是使用 `AIRFLOW_VAR_<VARIABLE_NAME>` 符号导出环境变量。

以下命令可以用来创建两个变量，即 `foo` 和 `bar`。

```py
export AIRFLOW_VAR_FOO=my_value
export AIRFLOW_VAR_BAR='{"newsletter":"Data Pipeline"}'
```

这种方法的优点之一是，**通过环境变量创建的变量在 UI 上不可见**（尽管您当然可以在代码中引用它们），因此任何敏感信息也不会可见。

与通过 UI 创建的变量不同，这种方法不会在元数据数据库中持久化它们。这意味着环境变量检索更快，因为不需要建立数据库连接。

但即便如此，管理环境变量也可能具有挑战性。如果环境变量存储在用于 Airflow 部署的自动化脚本中使用的文件中，您如何确保这些值的保密性？

### 3. 通过 Airflow CLI 创建变量

您也可以使用 Airflow CLI 创建变量。您首先需要连接到 Airflow 调度器工作进程。例如，如果您通过 Docker 运行 Airflow，您首先需要找到调度器的容器 ID 并运行

```py
docker exec -it <airflow-scheduler-container-id> /bin/bash
```

您现在可以使用 `airflow variables` 命令创建一个新的 Airflow 变量：

```py
airflow variables set 
    my_cli_var 
    my_value 
    --description 'This variable was created via CLI'
```

如果您想在特定变量中分配多个值，您应该考虑使用 JSON 格式：

```py
airflow variables set 
    my_cli_json_var 
    '{"key": "value", "another_key": "another_value"}' 
    --description 'This variable was created via CLI'
```

您还可以选择将 JSON 变量序列化。这可以通过提供 `-j` 或 `--json` 标志来完成。

```py
airflow variables set 
    --json 
    my_cli_serialised_json_var 
    '{"key": "value", "another_key": "another_value"}' 
    --description 'This variable was created via CLI'
```

现在，如果我们回到 UI 上的变量列表，我们可以看到在之前步骤中创建的所有三个变量。

![通过 Airflow CLI 创建的变量在用户界面上可见 - 来源：作者](img/bf1db0082090c6467bc6e6eb5dca1809.png)

通过 Airflow CLI 创建的变量在用户界面上可见 - 来源：作者

通过 CLI 创建的变量在用户界面上可见，这意味着敏感信息也可能被暴露，并且存储在元数据数据库中。

在我看来，这种方法在开发环境中很有用，在那里您可能希望快速创建和测试特定的变量或一些引用它的功能。对于生产部署，您将不得不编写自动化脚本来创建（或更新）这些变量，这意味着这些信息必须存储在某处，比如一个文件，这使得处理具有敏感信息的变量具有挑战性。

### 4. 使用 REST API 创建变量

这第四种方法涉及调用 REST API 以获取一些创建的变量。这与 Airflow CLI 方法类似，并且也提供了相同的优缺点。

```py
curl -X POST ${AIRFLOW_URL}/api/v1/variables 
        -H "Content-Type: application/json" 
        --user "${AIRFLOW_USERNAME}:${AIRFLOW_PASSWORD}" 
        -d '{"key": "json_var", "value": "{"key1":"val1"}"}'
```

### 5. 以编程方式创建变量

变量的程序化创建也是可行且直接的。

```py
def create_vars():
    from airflow.models import Variable

    Variable.set(key='my_var', value='my_val')
    Variable.set(
        key='my_json_var', 
        value={'my_key': 23, 'another_key': 'another_val'}, 
        serialize_json=True,
    )

...

PythonOperator(
    task_id='create_variables',
    python_callable=create_vars,
)
```

不言而喻，这是一种不良做法，应该在生产部署中避免。变量（尤其是包含敏感信息的变量）不应在 DAG 文件中声明，因为代码是版本控制的，并且也在 UI 的代码选项卡上可见。

### 6. 在秘密存储/后端中创建变量 ❤

除了从环境变量或元存储数据库中检索变量之外，您还可以启用替代的秘密后端来检索 Airflow 变量。

> Airflow 有能力从秘密后端而不是其自己的数据库中读取连接、变量和配置。虽然将此类信息存储在 Airflow 的数据库中是可能的，但许多企业客户已经有一些秘密管理器存储秘密，Airflow 可以通过实现秘密后端的服务提供商来利用这些秘密。
> 
> [Airflow 文档](https://airflow.apache.org/docs/apache-airflow-providers/core-extensions/secrets-backends.html)

目前，Apache Airflow 社区提供的秘密后端实现包括：

+   Amazon (*Secrets Manager & Systems Manager Parameter Store*)

+   Google (*Cloud Secret Manager*)

+   Microsoft (*Azure Key Vault*)

+   HashiCorp (*Vault*)

**实际上，这是在 Airflow 中定义变量的最佳、最安全和最便携的方式。**

* * *

## 隐藏敏感变量值

在上一节中概述的一些方法中，我提到敏感信息实际上可以在用户界面上可见。事实上，只要变量命名得当，隐藏敏感值是可能的。

如果变量名包含可能表明变量包含敏感信息的特定关键词，那么其值将自动被隐藏。

以下是一个列表，列出了将使变量符合存储敏感信息值的条件的关键词：

```py
access_token
api_key
apikey
authorization
passphrase
passwd
password
private_key
secret
token
keyfile_dict
service_account
```

这意味着如果您的变量名包含这些关键词中的任何一个，Airflow 将相应地处理其值。现在让我们继续尝试一个示例来验证这个功能是否按预期工作。

首先，让我们创建一个不包含上述任何关键词的新变量。正如我们所观察到的，变量的值在用户界面上是可见的。

![不适合存储敏感信息的 Airflow 变量 - 来源：作者](img/058a2c16556469c46081cb905bd86b3e.png)

不适合存储敏感信息的 Airflow 变量 - 来源：作者

在以下屏幕中，我们尝试创建一个名为 `my_api_key` 的新变量。根据我们之前讨论的，由于变量名包含 `api_key` 关键词，Airflow 应该以保护敏感信息的方式处理其值。

![使用表示敏感信息的名称创建变量 - 来源：作者](img/381bbdaa429bfd24ce683778265b3189.png)

使用表示敏感信息的名称创建变量 – 来源：作者

实际上，如果我们现在回到 UI 上的变量列表，我们可以看到新创建的变量的值现在是隐藏的。

![包含某些关键词的变量名称将在用户界面上隐藏其值 - 来源：作者](img/bc09c66af2824baeaf0f23c86fab9eac.png)

包含某些关键词的变量名称将在用户界面上隐藏其值 – 来源：作者

如果你对现有的关键词列表不满意，实际上你可以通过指定额外的关键词来扩展它，这些关键词在隐藏变量值时会被考虑。这可以通过在`airflow.cfg`文件中的`[core]`部分通过`sensitive_var_conn_names`配置，或者通过导出`AIRFLOW__CORE__SENSITIVE_VAR_CONN_NAMES`环境变量来实现。

> _`sensitive_var_conn_names`_
> 
> *– 2.1.0 版本新增。*
> 
> *在变量名称或连接的额外 JSON 中查找的额外敏感关键词的逗号分隔列表。*
> 
> _ 类型：`string` 默认：`''` 环境变量：`AI`RFLOW__CORE__SENSITIVE_VAR_CONN_NAMES`_
> 
> *[Airflow 文档](https://airflow.apache.org/docs/apache-airflow/stable/configurations-ref.html#sensitive-var-conn-names)*

* * *

## 高效的变量检索

默认情况下，你的 Airflow DAGs 每 30 秒被解析一次。调度器会扫描你的 DAG 文件夹，并识别对 DAG 文件所做的任何更改。**如果你没有正确地获取变量，DAG 解析过程可能会很快成为瓶颈**。

根据你选择的声明变量的方法，Airflow 可能需要在你的 DAG 文件中为每个声明的变量启动对元存储数据库的连接。

## 避免过度加载元存储请求

为了在你的 DAGs 中检索变量，你基本上可以遵循两种方法：

1.  使用`Variable.get()`函数

1.  使用`var`模板变量

如果你选择了第一个选项，`Variable.get()`函数将创建一个新的连接到元存储数据库，以推断指定变量的值。现在，你在 DAG 文件中调用此函数的位置可能会对性能产生巨大影响。

### 不良实践

如果函数在任务之外或在 DAG 上下文管理器中被调用，**每次解析 DAG 时（即每三十秒）都会创建一个新的无用的连接到元存储**。

```py
from datetime import datetime

from airflow import DAG
from airflow.models import Variable
from airflow.operators.python import PythonOperator
my_var = Variable.get('my_var')

with DAG('my_dag', start_date=datetime(2024, 1, 1)) as dag:
    print_var = PythonOperator(
        task_id='print_var',
        python_callable=lambda: print(my_var),
    )
```

如果在许多不同的 DAG 中存在相同的模式，那么迟早元存储数据库会遇到问题。

*实际上有一些边缘情况，这种模式是无法避免的。例如，假设你想要动态创建任务，并根据变量的值。在这种情况下，你可能必须在任务之外或是在上下文管理器中调用该函数。* 尽可能避免这种做法。

同样重要的是要提到，即使你在操作符的参数中调用`Variable.get()`函数，同样的问题也会发生。

```py
from datetime import datetime

from airflow import DAG
from airflow.models import Variable
from airflow.operators.python import PythonOperator

def _print_var(my_var):
    print(my_var)
with DAG('my_dag', start_date=datetime(2024, 1, 1)) as dag:
    print_var = PythonOperator(
        task_id='print_var',
        python_callable=_print_var,
        op_args=[Variable.get('my_var')],
    )
```

实际上，使用模板引擎可以轻松避免这种情况。

### 最佳实践

基本上，我们实际上可以使用模板引用来代替调用`Variable.get()`。使用这种技术，变量的值只有在运行时才会被检索。

![Airflow 变量列表 - 来源：作者](img/67dd917bff681f49621e4dd5fdc1e3f9.png)

Airflow 变量列表 – 来源：作者

下面的代码片段展示了如何使用模板引用来处理变量，这些变量可以是 JSON 或非 JSON 值。

```py
from datetime import datetime

from airflow import DAG
from airflow.models import Variable
from airflow.operators.python import PythonOperator

def _print_var(val1, val2, val3, val4):
    print(val1)
    print(val2)
    print(val3)
    print(val4)

with DAG('my_dag', start_date=datetime(2024, 1, 1)) as dag:
    print_var = PythonOperator(
        task_id='print_var',
        python_callable=_print_var,
        op_args=[
            '{{ var.value.my_var }}',
            '{{ var.json.my_vars.key1 }}',
            '{{ var.json.my_vars.key2 }}',
            '{{ var.json.my_vars.key3 }}',
        ],
    )
```

然而，模板引擎方法仅适用于操作符支持为我们提供模板引用的参数的情况。

在模板引用无法使用的情况下，你仍然可以确保在任务中调用 Variable.get()，这样每次解析 DAG 时就不会每次都启动到元存储数据库的连接。

```py
from datetime import datetime

from airflow import DAG
from airflow.models import Variable
from airflow.operators.python import PythonOperator

def _print_var():
    my_var = Variable.get('my_var')
    print(my_var)

with DAG('my_dag', start_date=datetime(2024, 1, 1)) as dag:
    print_var = PythonOperator(
        task_id='print_var',
        python_callable=_print_var,
    )
```

## 在单个变量中存储多个值

现在假设一个特定的 DAG 需要检索三个不同的值。即使你遵循上一节中概述的最佳实践，你仍然需要启动三个不同的连接到元存储数据库。

```py
from datetime import datetime

from airflow import DAG
from airflow.models import Variable
from airflow.operators.python import PythonOperator

def _print_vars():
    my_var = Variable.get('my_var')
    another_var = Variable.get('another_var')
    one_more_var = Variable.get('one_more_var')
    print(my_var)
    print(another_var)
    print(one_more_var)

with DAG('my_dag', start_date=datetime(2024, 1, 1)) as dag:
    print_var = PythonOperator(
        task_id='print_vars',
        python_callable=_print_vars,
    )
```

相反，我们可以创建一个包含三个键值对的单一 JSON 变量。显然，你应该在逻辑上尽可能将这三个值压缩到一个变量中去做这件事。

![创建一个包含三个键值对的新的 JSON 变量 - 来源：作者](img/c34ef02e49298a0c8c55fdf0e48cb023.png)

创建一个包含三个键值对的新的 JSON 变量 – 来源：作者

我们现在可以通过一次连接到元存储数据库来检索我们变量中指定的所有键的值。

```py
from datetime import datetime

from airflow import DAG
from airflow.models import Variable
from airflow.operators.python import PythonOperator

def _print_vars():
    my_vars = Variable.get('my_vars', deserialize_json=True)
    print(my_vars['key1'])
    print(my_vars['key2'])
    print(my_vars['key3'])

with DAG('my_dag', start_date=datetime(2024, 1, 1)) as dag:
    print_var = PythonOperator(
        task_id='print_vars',
        python_callable=_print_vars,
    )
```

* * *

## 最后的想法...

Airflow 变量的声明很简单，但如果你不应用最佳实践，它们的检索可能会变成元存储数据库的噩梦。

在本教程中，我们展示了如何使用六种不同的方式创建 Airflow 变量。每种方法都有其优缺点，应根据具体情况使用。请记住，对于生产部署的最佳实践是使用后端密钥，因为它提供了安全性和可移植性。

更重要的是，我们讨论了应该避免哪些技术，以避免过载 Airflow 数据库以及如何最优地使用变量构造。我希望现在对你来说已经很清楚，变量应该通过模板引用推断，或者是在任务函数定义中。
