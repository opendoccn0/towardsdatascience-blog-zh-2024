# 构建持久数据管道

> 原文：[`towardsdatascience.com/building-durable-data-pipelines-cf3cbf68a7e6`](https://towardsdatascience.com/building-durable-data-pipelines-cf3cbf68a7e6)

![使用 Kandinsky 生成的 AI 图像](img/743ad3d7647c8b38f02b5c34fdb59126.png)

使用[Kandinsky](https://github.com/ai-forever/Kandinsky-2)生成的 AI 图像

在数据管道设计中，数据持久性是数据工程领域的一个众所周知的问题点。众所周知，数据可用性和数据质量问题可能导致非增值任务时间的显著增加。在这个故事中，我想谈谈数据管道的数据工程设计模式，以确保数据始终可用。我们将讨论可能帮助我们构建可持续的数据转换过程的技术，其中数据始终按时交付，我们的数据管道可以描述为健壮、持久，甚至可能自我修复。

* * *

如果数据管道失败，员工很可能会不得不执行一系列手动任务，包括不必要的来源、聚合和处理，以获得期望的结果。

**数据持久性**是数据工程中一个著名的风险因素。在我看来，它是目前在线上讨论最少的话题。然而，仅仅因为你没有看到问题，并不意味着它不存在。数据工程师可能不会经常谈论它。然而，问题确实存在，给数据从业者带来恐惧，并将数据管道设计变成真正的挑战。

数据可用性和数据质量问题可能导致数据交付和其他报告失败的进一步延迟。根据麦肯锡报告，由于这些因素，员工在非增值任务上的时间可能会急剧增加：

![由于数据质量，员工花费在非增值任务上的时间。来源：麦肯锡全球数据转型调查，2019](img/f1df5f7d7fa71035016a4fb60e4fa6f4.png)

由于数据质量，员工花费在非增值任务上的时间。来源：麦肯锡全球数据转型调查，2019

这通常包括非必需的数据调查，包括额外的数据来源、数据清洗、对账和聚合，导致大量手动任务。

> 这些手动任务绝对是多余的

**那么我们如何构建健壮、持久和自我修复的管道呢？**

### 什么是数据管道？

当在 A 和 B 点之间存在数据处理时，就存在数据管道。一个可以被认为是源，另一个可以被认为是目的地：

![数据管道。图片由作者提供](img/19686e6ec45eae0b2638ff4154ce4d71.png)

数据管道。图片由作者提供

考虑以下示例。在其逻辑结构中，我们有各种数据源和阶段来转换数据，使其为分析做好准备：

![概念数据管道设计。图片由作者提供](img/fbc4b4035ca0ddce276ca726bbdc4730.png)

概念数据管道设计。图片由作者提供

> 这是我每天都会做的常见数据工程任务——确定从 A 点到 B 点的最佳数据交付方式。

最佳的并不一定意味着最好的。在数据工程中，“最好的”根本不存在，“最佳”取决于许多因素，包括业务和功能需求，即数据新鲜度、实时报告、自我修复能力、安全性、用户的技能等。

在我之前的某个故事中，我总结了带有示例的一些高级数据管道设计模式 [1]

> [**数据管道设计模式**](https://towardsdatascience.com/data-pipeline-design-patterns-100afa4b93e3)

典型的数据管道设计流程可能如下：

1.  描述数据管道用例和场景

1.  理解数据源、数据量和数据新鲜度

1.  选择数据摄取技术

1.  概述数据处理

1.  配置数据存储

1.  配置数据测试

1.  为 ETL 任务运行单元测试

1.  设置数据治理

### 数据摄取和数据加载

数据工程师创建健壮的数据加载系统，可以高效处理数据，不会失败，不会消耗太多内存，可以处理各种数据格式，并且具有良好的可扩展性。

> 想象一下，我们的源数据集很大，我们的内存资源有限。

我们如何高效地将它加载到我们的数据仓库中？

分块加载数据或逐条记录流式传输数据有助于优化内存使用。考虑以下示例，我们在将数据加载到 DWH 之前使用我们的数据进行 ETL 任务。我们使用`re.finditer`，它像一个**生成器**，将按块读取我们的数据文件，这样我们就能在不消耗太多内存的情况下运行所需的 ETL**操作**。

```py
import io
import re
def etl(item):
    print(f'Transforming item: {item}')
    return item.replace("John", '****')

# Helper function to split our text file into chunks
# using separator
def splitStr(string, sep="s+"):
    if sep=='':
        return (c for c in string)
    else:
        return (_.group(1) for _ in re.finditer(f'(?:^|{sep})((?:(?!{sep}).)*)', string))

# Text file loaded as a blob
blob = """transaction_id,user_id,total_cost,dt
1,John,10.99,2023-04-15
2,Mary, 4.99,2023-04-12
"""

# data = blob.split("n") # We wouldn't want to do this on large datasets 
# as it would require to load big data file as a whole in the first place
# consuming lots of memory

# We would want to use our generator helper function
# and process data in chunks
data = splitStr(blob, sep='n')
data_str = u"n".join(etl(item) for item in data)

print('New file contents:')
print(data_str)
data_file = io.BytesIO(data_str.encode())

print(data_file)
```

输出：

```py
python example.py                                  ✔  48  19:52:06  dataform_env
Transforming item: transaction_id,user_id,total_cost,dt
Transforming item: 1,John,10.99,2023-04-15
Transforming item: 2,Mary, 4.99,2023-04-12
Transforming item:
New file contents:
transaction_id,user_id,total_cost,dt
1,****,10.99,2023-04-15
2,Mary, 4.99,2023-04-12

<_io.BytesIO object at 0x103672980>
```

**数据摄取**步骤至关重要，因为如果管理不善，可能会变得难以检查加载错误。无论是数据仓库、数据库还是数据湖——这很重要，因为我们希望检查加载错误并尽早捕捉到它们。

更进一步地说，理想情况下，我们希望我们的数据摄取管道不依赖于它们，并处理任何潜在的数据漂移问题，如模式变更，这在数据工程世界中发生得太频繁了。一些高级 ETL 技术可以在以下位置找到 [2]

> [**初学者的高级 ETL 技术**](https://towardsdatascience.com/advanced-etl-techniques-for-beginners-03c404f0f0ac)
> 
> 什么是数据漂移？

典型的数据漂移场景指的是一些意外和未预料到的数据源变化，这需要花费大量时间来修复数据处理。这通常包括在我们的数据管道中进行数小时的调试。这种情况发生在某个字段甚至一个简单的记录发生变化到足以破坏数据管道的程度。因此，这是一个真正很好的数据管道设计不良的例子。它甚至可能导致数据处理和报告的进一步延迟，因为未计划的变化可能会引起其他错误和故障。

选择合适的数据处理技术有助于减轻这一风险因素。如果您正在将数据加载到数据仓库中，请考虑使用 ELT 而不是 ETL。在这种情况下，一些不太重要的字段不会导致管道失败。它们将是 NULL，数据仍然会被转换并交付到分析数据库以进行进一步分析。

这可以通过以原始格式加载数据来实现，以捕捉潜在的数据问题。以下是一个在 Snowflake 中创建的简单表示例，其中数据以 VARIANT 格式加载，以后可以转换或检查质量：

```py
create or replace table raw_test.schema_test.transactions_test (
     RAW_DATA   VARIANT             
    ,TIMESTAMP  TIMESTAMP    
);
insert into raw_test.schema_test.transactions_test (
     RAW_DATA   
    ,TIMESTAMP  
)

select
'{
  "data": {
    "amount": "2",
    "created_at": "2022-07-21T05:08:27.057Z",
    "currency": "GBP",
    "id": "some_id_string_1",
    "updated_at": "2022-07-21T05:09:02.214Z"
  },
  "metadata": {
    "operation": "update"
  }
}'
:: VARIANT
    as raw_data

, TO_CHAR(timestampadd(days,-1, current_timestamp()), 'YYYY-MM-DD HH24:MI:SS.FF3') --'2024-03-01 20:01:35.017'
:: timestamp_ntz
    as timestamp 
```

当数据在我们的数据仓库中时，我们可以使用内置的 JSON 函数处理该 JSON，如下所示：

```py
select
      JSON_EXTRACT_PATH_TEXT(raw_data,'data.id')    as id                           
from 
  raw_test.schema_test.transactions_test 
```

有时我们需要使用`TRY_TO_TIMESTAMP`而不是`TO_TIMESTAMP`来检查`TIMESTAMP`格式。这被称为安全转换格式。如果我们选择使用`TO_TIMESTAMP`，如果我们的时间戳格式错误，视图或 SQL 操作将失败。

```py
select TRY_TO_TIMESTAMP(upper(JSON_EXTRACT_PATH_TEXT(raw_data,'metadata.updated_at'))
  , 'YYYY-MM-DD"T"HH24:MI:SS.FF6"Z"') as updated_at
from 
  raw_test.schema_test.transactions_test
```

### 配置数据测试

数据质量对于所有生产级和数据分析级管道至关重要。在任何数据集中，我们转换和创建时，都会检查我们的记录是否符合一组特定的质量标准，即格式、缺失值等。这被称为使用行条件的数据质量检查[3]

> [**为您的数据自动发送电子邮件和数据质量检查**](https://towardsdatascience.com/automated-emails-and-data-quality-checks-for-your-data-1de86ed47cf0)

以下是一个使用 Google Cloud BigQuery 的示例。它解释了如何测试我们的数据是否符合**质量**要求。

```py
with checks as (
    select
      count( transaction_id )                                                           as t_cnt
    , count(distinct transaction_id)                                                    as t_cntd
    , count(distinct (case when payment_date is null then transaction_id end))          as pmnt_date_null
    from
        production.user_transaction
)
, row_conditions as (

    select if(t_cnt = 0,'Data for yesterday missing; ', NULL)  as alert from checks
union all
    select if(t_cnt != t_cntd,'Duplicate transactions found; ', NULL) from checks
union all
    select if(pmnt_date_null != 0, cast(pmnt_date_null as string )||' NULL payment_date found', NULL) from checks
)

, alerts as (
select
        array_to_string(
            array_agg(alert IGNORE NULLS) 
        ,'.; ')                                         as stringify_alert_list

    ,   array_length(array_agg(alert IGNORE NULLS))     as issues_found
from
    row_conditions
)

select
    alerts.issues_found,
    if(alerts.issues_found is null, 'all good'
        , ERROR(FORMAT('ATTENTION: production.user_transaction has potential data quality issues for yesterday: %t. Check dataChecks.check_user_transaction_failed_v for more info.'
        , stringify_alert_list)))
from
    alerts
;
```

> 这是我们可以用 5 分钟构建的最简单和最可靠的数据质量框架。

如果您是 DBT 用户，可以通过`dbt test`命令运行数据质量检查，如果我们的数据测试在`model.yml`文件中设置：

```py
# dbt-runner/my_project/models/example/schema.yml

version: 2

models:
  - name: table_a
    description: "A starter dbt model"
    columns:
      - name: id
        description: "The primary key for this table"
        tests:
          - unique
          - not_null

  - name: table_b
    description: "A starter dbt model"
    database: |
      {%- if  target.name == "dev" -%} raw_dev2
      {%- elif target.name == "prod"  -%} raw_prod
      {%- else -%} invalid_database
      {%- endif -%}
    schema: events
    columns:
      - name: id
        description: "The primary key for this table"
        tests:
          - unique
          - not_null

unit_tests:
  - name: test_table_b
    description: "Expect a column to be created and table_b must return only one row id = 1."
    model: table_b
    given:
      - input: ref('table_a')
        rows:
          - {id: 1}
          - {id: 2}
          - {id: 3}
          - {id: null}

    expect:
      rows:
        - {id: 1}
```

我在这里写了关于它[4]：

> [**构建数据仓库**](https://towardsdatascience.com/building-a-data-warehouse-9696b238b2da)
> 
> 数据测试和数据单元测试是不同的。

数据测试通过使用行条件在数据单元测试中检查数据质量，以确保数据转换逻辑得到持久化。

### 使用增量策略

使用 SQL，我们可以为我们的数据集使用增量更新来减轻数据管道中断，提高查询性能并减少运行时间。如果一个数据转换任务失败，我们总是可以重新运行它，并且它将仅选择尚未处理的记录。

它提高了查询性能，仅仅因为它不会扫描整个源数据集及其所有分区。以下是一个 DBT 示例。此模板演示了使用 Snowflake 适配器增量更新表。如果我们使用完整刷新运行任务，它将从包含所有历史数据的原始源表拉取数据。否则，它将使用包含最新数据的视图，其中数据按`updated_at`分区：

```py
 -- depends_on: {{ ref('transactions__view') }}
{{
    config(
        materialized='incremental',
        unique_key='id',
        on_schema_change='append_new_columns',
        incremental_strategy='merge',
        cluster_by = ['updated_at'],
        incremental_predicates = [
            "DBT_INTERNAL_SOURCE.updated_at > dateadd(day, -30, current_date)"
        ],
        schema='schema_test',
        alias='transactions',
        query_tag = 'transactions',
        tags=["incremental", "transactions", "unit_testing"]
    )
}}

select
    *
{% if is_incremental() %}

    from {{ref('transactions_view')}}

{% else %}

    from {{ref('transactions_all_time_data')}}

{% endif %}
where
    id is not null
qualify
    RANK() OVER (PARTITION BY id ORDER BY updated_at::TIMESTAMP DESC ) = 1
```

因此，在编译后，SQL 将看起来像这样：

```py
merge into base_test.schema_test.transactions as DBT_INTERNAL_DEST
    using base_test.schema_test.transactions__dbt_tmp as DBT_INTERNAL_SOURCE
        on (
        DBT_INTERNAL_SOURCE.updated_at > dateadd(day, -30, current_date)
        )
        and (
            DBT_INTERNAL_SOURCE.id = DBT_INTERNAL_DEST.id
        )

    when matched then update set
        "ID" = DBT_INTERNAL_SOURCE."ID",
        ...
        "AMOUNT" = DBT_INTERNAL_SOURCE."AMOUNT", ...

    when not matched then insert
        ("ID", ..., "UPDATED_AT")
    values
        ("ID", ..., "UPDATED_AT")

;
```

使用 MERGE 来增量更新数据集通常被认为是最好的 ETL 实践。它可以在数据仓库和数据湖数据平台上应用。更多关于 MERGE 和好的例子可以在我的故事中找到[6]。

> [**初学者的高级 SQL 技术**](https://towardsdatascience.com/advanced-sql-techniques-for-beginners-211851a28488)

### 测试副作用

在 Python 中，副作用可以被认为是函数除了其返回值之外所做的任何改变。数据转换任务可以有多个副作用。例如，我们的数据管道可以被描述为一系列本质上为 Python 函数的作业。这是使用 Apache Airflow 构建的管道的非常典型的模式。因此，每个任务可能会有各种副作用，例如发送电子邮件或将新值插入数据库等。

数据管道通常由一系列由作业运行器执行的 ETL 任务定义。作业运行器可以是任何东西——一个具有强大 API 的容器应用程序，甚至是无服务器的 Lambda。在我的一个之前的文章中，我写到了如何使用 AWS Lambda 部署 DBT 运行器服务[5]。

> [**数据库数据转换数据工程师**](https://towardsdatascience.com/database-data-transformation-for-data-engineers-6404ed8e6000)
> 
> 那是对的。AWS Lambda 和 dbt！
> 
> 为什么副作用很重要？

考虑以下简单的例子。它解释了副作用的本性。

```py
# An example with side effect
def adder(data, element):
    data.append(element)
    return data

list_of_numbers = [1, 2, 3]
print(adder(list_of_numbers, 4))  # Output: [1, 2, 3, 4]
print(list_of_numbers)  # Output: [1, 2, 3, 4]
```

在这个函数或任务中，我们有一个副作用。函数返回一些值，但它也改变了原始的`list_of_numbers`。这是一个非常简单的典型 Python 副作用和编码模式，我们应该尽量避免。在单元测试中，我们可以通过使用`unittest.mock`来控制副作用。在下面的例子中，当我们用`mock`对象替换产生副作用的添加函数时，它将没有副作用地运行我们的函数：

```py
from unittest.mock import Mock

# Original function that we will mock
def adder(data, element):
    data.append(element)
    return data

# Mock object
adder = Mock(side_effect=lambda data, element: data + [element])

# Test with the mock object
list_of_numbers = [1, 2, 3]
print(adder(list_of_numbers, 4))  # Output: [1, 2, 3, 4]
print(list_of_numbers)  # Output: [1, 2, 3]
```

`unittest.mock.patch`允许我们控制`mock`对象，在测试期间模拟某些行为，并在测试完成后自动将其移除：

```py
from unittest.mock import patch

def adder(data, element):
    data.append(element)
    return data

def test_adder():
    with patch('__main__.adder', side_effect=lambda data, element: data + [element]):
        list_of_numbers = [1, 2, 3]
        print(adder(list_of_numbers, 4))  # Output: [1, 2, 3, 4]
        print(list_of_numbers)  # Output: [1, 2, 3]

test_adder()
```

在我的故事中可以找到更多如何使用`mock.patch`对数据管道进行单元测试的例子[7]：

> [**Python 数据工程师的 Python**](https://towardsdatascience.com/python-for-data-engineers-f3d5db59b6dd)

因此，最佳实践是设计我们的数据管道，使其所有步骤都是独立的，并且可以在没有意外副作用的情况下重新运行。这种模式通常在恢复方面有很大帮助。在数学上，这被称为*幂等性*。这就是我们可以在不改变其初始状态之外的结果的情况下多次运行任务。

> 构建幂等数据管道是关键

### 全局变量和 Python 代码优化

代码的可扩展性和可读性很大程度上取决于全局变量的使用。通常，这可能导致在代码进一步更改实施时出现问题，且可能产生意外的副作用，使得测试变得更加困难。作为一项经验法则，我们应该避免大量使用全局变量，以确保我们的应用程序代码易于理解，并且其不同部分之间的交互可以轻松解释。

进一步的 Python 技术来改进我们的数据管道代码可以是以下：

+   分块处理

+   流式处理

+   高效的数据加载和延迟评估

+   使用生成器

+   内存优化

我之前也在这里写过关于它[7]。

> 数据管道必须自动修复

### 结论

在这个故事中，我总结了构建可持续且耐用的数据管道的技术和最佳实践建议，其中数据在无副作用的情况下进行处理。如果数据管道失败，员工很可能需要进行一系列手动任务，包括收集不必要的数据、聚合和处理，以完成他们的报告。这通常是一项繁琐的工作，需要数小时的工作，可能导致延误和意外的成本。在这个故事中，我简要介绍了如何通过增量策略和数据测试来改进数据处理的一些例子，并试图定义我们稳健且耐用的数据管道设计流程的框架。在一个理想的世界里，ETL 管道必须能够自我修复。自我修复的数据管道是存在的，我们只需要编排一个数据质量流程，以确保数据始终可供业务利益相关者使用。

> [**数据管道编排**](https://towardsdatascience.com/data-pipeline-orchestration-9887e1b5eb7a)

### 推荐阅读

[1] [`towardsdatascience.com/data-pipeline-design-patterns-100afa4b93e3`](https://towardsdatascience.com/data-pipeline-design-patterns-100afa4b93e3)

[2] [`towardsdatascience.com/advanced-etl-techniques-for-beginners-03c404f0f0ac`](https://towardsdatascience.com/advanced-etl-techniques-for-beginners-03c404f0f0ac)

[3] [`towardsdatascience.com/automated-emails-and-data-quality-checks-for-your-data-1de86ed47cf0`](https://towardsdatascience.com/automated-emails-and-data-quality-checks-for-your-data-1de86ed47cf0)

[4] [`towardsdatascience.com/building-a-data-warehouse-9696b238b2da`](https://towardsdatascience.com/building-a-data-warehouse-9696b238b2da)

[5] [`towardsdatascience.com/database-data-transformation-for-data-engineers-6404ed8e6000`](https://towardsdatascience.com/database-data-transformation-for-data-engineers-6404ed8e6000)

[6] [`towardsdatascience.com/advanced-sql-techniques-for-beginners-211851a28488`](https://towardsdatascience.com/advanced-sql-techniques-for-beginners-211851a28488)

[7] [`towardsdatascience.com/python-for-data-engineers-f3d5db59b6dd`](https://towardsdatascience.com/python-for-data-engineers-f3d5db59b6dd)
