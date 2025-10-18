# 构建数据仓库

> 原文：[`towardsdatascience.com/building-a-data-warehouse-9696b238b2da`](https://towardsdatascience.com/building-a-data-warehouse-9696b238b2da)

在这个故事中，我想谈谈数据仓库设计和我们如何组织这个过程。数据建模是数据工程的一个基本部分。它定义了数据库结构、我们使用的模式以及用于分析的数據實體化策略。如果设计得当，它有助于确保我们的数据仓库高效运行，满足所有业务需求和成本优化目标。我们将通过使用 dbt 工具作为示例，探讨一些数据仓库设计中的知名最佳实践。我们将更深入地探讨如何组织构建过程、测试我们的数据集，并使用宏的高级技术以实现更好的工作流程集成和部署。

* * *

### 结构

假设我们有一个数据仓库和大量的 SQL 来处理我们其中的数据。

> 在我的情况下是 Snowflake。这是一个伟大的工具，并且是目前市场上最受欢迎的解决方案之一，肯定是在这个目的的前三甲工具。

那么，我们如何构建我们的数据仓库项目结构？考虑以下启动项目文件夹结构。这是我们在运行`dbt init`命令后拥有的内容。

```py
.
├── README.md
├── analyses
├── dbt_project.yml
├── logs
│   └── dbt.log
├── macros
├── models
│   └── example
│       ├── schema.yml
│       ├── table_a.sql
│       └── table_b.sql
├── profiles.yml
├── seeds
├── snapshots
├── target
│   ├── compiled
│   ├── graph.gpickle
│   ├── graph_summary.json
│   ├── manifest.json
│   ├── partial_parse.msgpack
│   ├── run
│   ├── run_results.json
│   └── semantic_manifest.json
└── tests
```

目前我们只能看到一个名为 example 的模型，包含 table_a 和 table_b 对象。它可以是我们以某种方式相互关联的任何数据仓库对象，例如视图、表、动态表等。

当我们开始构建我们的数据仓库时，这些对象的数量不可避免地会增加，保持组织有序是最好的做法。

做这件事的简单方法是将模型文件夹结构分为**基础**（基本行转换）和**分析**模型。在**分析**子文件夹中，我们通常会拥有***深度丰富和转换过的数据***，总是生产级并且为商业智能（BI）准备就绪。例如，如果我们将数据保存在不同的数据库中，我们将在一个文件夹中接触`raw_prod`和`base_prod`数据库的 SQL，在另一个文件夹中有`analytics_prod`的 SQL 模板：

```py
.
└── models
    └── some_data_source
        ├── _data_source_model__docs.md
        ├── _data_source__models.yml
        ├── _sources.yml
        └── base
        |   ├── base_transactions.sql
        |   └── base_orders.sql
        └── analytics
            ├── _analytics__models.yml
            ├── some_model.sql
            └── some_other_model.sql
```

![生产环境中的数据库。图片由作者提供。](img/2f2876ae7077b0adbc70760dbfb0a3cc.png)

生产环境中的数据库。图片由作者提供。

> 好处在于这些 SQL 文件是模板，我们可以轻松地将它们部署到我们的 Snowflake 数据仓库的 dev、prod 或 test 数据库中[1]。
> 
> [**数据仓库设计模式**](https://towardsdatascience.com/data-warehouse-design-patterns-d7c1c140c18b)

在这个结构下，我们现在只能看到一个数据源。它可以是我们数据仓库中摄入的任何东西，即 OLTP 数据库、外部 API 源或某些事件流。在这个阶段，模型看起来相当简单，但通常数据源的数量开始增长，模型变得更加复杂。将数据源分开并移动到 mart 文件夹中的分析就绪模型是一个好习惯，即：

```py
└── models
    ├── intermediate
    │   └── finance
    │       ├── _int_finance__models.yml
    │       └── int_payments_pivoted_to_orders.sql
    ├── marts
    │   ├── finance
    │   │   ├── _finance__models.yml
    │   │   ├── orders.sql
    │   │   └── payments.sql
    │   └── marketing
    │       ├── _marketing__models.yml
    │       └── customers.sql
    └── staging
        ├── some_data_source
        │   ├── _data_source_model__docs.md
        │   ├── _data_source__models.yml
        │   ├── _sources.yml
        │   └── base
        │       ├── base_transactions.sql
        │       └── base_orders.sql
        └── another_data_source
            ├── _data_source_model__docs.md
            ├── _data_source__models.yml
            ├── _sources.yml
            └── base
                ├── base_marketing.sql
                └── base_events.sql
```

在这种情况下，基础文件夹下的一切都很简单和原子化，中间文件夹将总结逻辑片段以及我们可能需要为数据分析准备的数据。中间模型必须非常清晰和模块化，这样我们就可以在数据流中进一步集成和重用它们。

### 增量模型

使用增量模型是提高数据处理时间和成本的好做法。当我们需要有效地准备基础模型时，它非常有帮助。考虑以下示例。这个 SQL 将不得不扫描所有表分区以仅获取最新事件：

```py
CREATE OR REPLACE TABLE "raw_dev"."datasource"."transactions" AS (

SELECT DISTINCT * FROM (
SELECT 
*,
RANK() OVER (PARTITION BY ID ORDER BY updated_at::TIMESTAMP DESC, loaded_at::TIMESTAMP DESC ) as rank
FROM "base_dev"."datasource"."transactions"
  ) 
  WHERE rank = 1
```

我们可以使用 MERGE 做得更好：

```py
merge into base_dev.datasource.transactions as DBT_INTERNAL_DEST
    using base_dev.datasource.transactions__dbt_tmp as DBT_INTERNAL_SOURCE
        on (
        DBT_INTERNAL_SOURCE.load_ts > dateadd(day, -30, current_date)
        )
        and (
            DBT_INTERNAL_SOURCE.id = DBT_INTERNAL_DEST.id
        )

    when matched then update set
        "ID" = DBT_INTERNAL_SOURCE."ID",
        ...
        "AMOUNT" = DBT_INTERNAL_SOURCE."AMOUNT", ...

    when not matched then insert
        ("ID", ..., "LOADED_AT")
    values
        ("ID", ..., "LOADED_AT")

;
```

它将仅扫描要添加的最新分区，并使用 id 作为唯一键来计算基础表的最新状态。在 dbt 中，这被称为增量更新，上面看到的编译 SQL 通常源自模板：

```py
{{
    config(
        materialized='incremental',
        unique_key='id',
        on_schema_change='append_new_columns',
        incremental_strategy='merge',
        cluster_by = ['load_ts'],
        incremental_predicates = [
            "DBT_INTERNAL_SOURCE.load_ts > dateadd(day, -30, current_date)"
        ],
        schema='datasource',
        alias='transactions',
        query_tag = 'analytics_ready',
        tags=["incremental", "transactions"]
    )
}}

select
    *
from {{ref('transactions_view')}}
qualify
RANK() OVER (PARTITION BY ID ORDER BY updated_at::TIMESTAMP DESC, load_ts::TIMESTAMP DESC ) = 1
{% if is_incremental() %}

{% endif %}
```

一个很好的简单例子来解释 MERGE 可以在这里找到 [2]：

> [**SQL 入门高级技巧**](https://towardsdatascience.com/advanced-sql-techniques-for-beginners-211851a28488)

### 宏

dbt 中的宏是代码片段，可以与我们的抽象 SQL 模板一起重用。这就像是任何编程语言中的函数。

> 用宏增强你的 SQL！

```py
-- macros/item_count.sql
{% macro item_count(item) %}

    SUM(CASE WHEN ITEM = '{{item}}' THEN 1 ELSE 0 END)

{% endmacro %}
```

这可以在我们的模型中使用，如下所示：

```py
-- models/orders_count.sql

SELECT  ORDER_ID,
ORDER_DATE,
{{ item_count('apple') }} AS apples,
{{ item_count('orange') }} AS oranges

FROM ORDERS
GROUP BY ORDER_DATE
```

因此，当我们编译模型时，它将看起来像这样：

```py
SELECT  ORDER_ID,
ORDER_DATE,
SUM(CASE WHEN ITEM = 'apple' THEN 1 ELSE 0 END) AS apples,
SUM(CASE WHEN ITEM = 'orange' THEN 1 ELSE 0 END) AS oranges

FROM ORDERS
GROUP BY ORDER_DATE
```

我想这个想法很清晰，但我们可以做更多。例如，我们可以使用宏根据是生产环境还是开发环境动态注入客户数据库名称。这种方法在开发和测试中非常有帮助。考虑以下 dbt 项目配置文件。我们有三个不同的 Snowflake 环境：

+   production – 数据是最原始的、清晰的、经过质量批准的并且已经过单元测试

+   dev – 数据转换开发发生的地方

+   test – 自动化测试的环境

> [**数据库数据转换数据工程师指南**](https://towardsdatascience.com/database-data-transformation-for-data-engineers-6404ed8e6000)

```py
# You can select which target to use at runtime by passing the -t or --target parameter to the CLI: dbt run -t blob would run the project against the azure_blob connection. The target: dev line in the file above specifies that the dev target (so the Synapse connection) should be the default, if the target is not specified at runtime.
my-snowflake-warehouse:
  target: dev
  outputs:
    dev:
      account: my-snowflake-warehouse
      database: raw_dev
      user: "{{ env_var('DBT_USER') }}"
      password: "{{ env_var('DBT_PASSWORD') }}"
      role:
      schema: default_schema_name
      threads: 1
      type: snowflake
      user: dbt_dev
      warehouse: test_wh

    prod:
      account: my-snowflake-warehouse
      database: raw_prod
      user: "{{ env_var('DBT_USER') }}"
      password: "{{ env_var('DBT_PASSWORD') }}"
      role:
      schema: default_schema_name
      threads: 1
      type: snowflake
      user: dbt_prod
      warehouse: test_wh

    test:
      account: my-snowflake-warehouse
      database: raw_test
      user: "{{ env_var('DBT_USER') }}"
      password: "{{ env_var('DBT_PASSWORD') }}"
      role:
      schema: default_schema_name
      threads: 1
      type: snowflake
      user: dbt_dev
      warehouse: test_wh
```

要动态注入自定义数据库名称，我们只需要创建这个宏：

```py
-- ./macros/generate_database_name.sql
{% macro generate_database_name(custom_database_name=none, node=none) -%}

    {%- set default_database = target.database -%}
    {%- if custom_database_name is none -%}

        {{ default_database }}

    {%- else -%}

        {{ custom_database_name | trim }}

    {%- endif -%}

{%- endmacro %}
```

因此，现在每次我们编译模型时，它将应用来自模型配置的自定义数据库名称，即：

+   `dbt run -t dev` -> select * from **raw_dev**.shema.table

+   `dbt run -t prod` -> select * from **raw_prod**.shema.table

+   `dbt run -t test` -> select * from **raw_test**.shema.table

### 自定义模式和自定义物化

自定义模式是 dbt 宏的另一个很好的应用。在开发过程中，可能需要将自定义后缀应用到模式名称上，以指明它属于谁。实际上，在我们实际合并并提升代码到预发布环境之前，在我们的自定义模式中运行一些转换可能更好，即`dev_raw.events_mikes.some_table`而不是`dev_raw.events.some_table`。这个宏将应用自定义模式名称：

```py
-- ./macros/generate_schema_name.sql
{% macro generate_schema_name(custom_schema_name, node) -%}

    {%- set default_schema = target.schema -%}
    {%- if custom_schema_name is none -%}

        {{ default_schema }}

    {%- else -%}

        {{ custom_schema_name | trim }}

    {%- endif -%}

{%- endmacro %}
```

> 无论我们需要的自定义功能是什么——都可以使用宏来实现！

让我们以物化为例。默认情况下，dbt 为我们的模型提供四种基本的物化类型 – 视图、表、增量表（我们上面提到过）和临时表。视图和表很简单，但 `ephemeral` 类型是什么？在数据转换管道的早期，临时物化可能非常有用。它本质上是一个 cte，在 dbt 中，任何在临时模板下的 SQL 都会编译成这个，也可以应用于我们的模型：

```py
WITH cte as (
...
)
```

然而，在许多场景中，这可能还不够。想象一下，我们可能想要创建一个 ***自定义 SQL 脚本***，它不仅生成一些 **输出**，还可以使用 `ref()` 函数进行引用。

> 我们可以创建一个自定义的物化方式，如下所示：

```py
--./macros/operation.sql

{%- materialization operation, default  -%}
    {%- set identifier = model['alias'] -%}
  {%- set target_relation = api.Relation.create(
        identifier=identifier, schema=schema, database=database,
        type='table') -%}

  -- ... setup database ...
  -- ... run pre-hooks...

  -- build model
  {% call statement('main') -%}
    {{ sql }}
  {%- endcall %}

  -- ... run post-hooks ...
  -- ... clean up the database...

    -- `COMMIT` happens here
    {{ adapter.commit() }}

  -- Return the relations created in this materialization
  {{ return({'relations': [target_relation]}) }}

{%- endmaterialization -%} 
```

现在如果我们将其添加到我们的模型 `config` 中作为一个操作，它将简单地运行 SQL，我们就可以使用 `ref()` 函数来引用它：

```py
{{ config(
    materialized='operation',
    alias='table_a',
    schema='schema',
    tags=["tag"]

) }}

create or replace table {{this.database}}.{{this.schema}}.{{this.name}} (
     id      number(38,0)   
    ,comments varchar(100)  

);
```

```py
# dbt run --select table_a.sql
19:10:08  Concurrency: 1 threads (target='dev')
19:10:08  
19:10:08  1 of 1 START sql operation model schema.table_a ................................ [RUN]
19:10:09  1 of 1 OK created sql operation model schema.table_a ........................... [SUCCESS 1 in 1.10s]
19:10:09  
19:10:09  Finished running 1 operation model in 0 hours 0 minutes and 4.16 seconds (4.16s).
19:10:09  
19:10:09  Completed successfully
19:10:09  
19:10:09  Done. PASS=1 WARN=0 ERROR=0 SKIP=0 TOTAL=1 
```

现在如果我们想要有另一个可以引用此操作的表或视图，我们可以使用标准的 ref() 函数，我们的 table_a 就会出现在数据血缘中的依赖项中：

![数据血缘。图片由作者提供。](img/03bc4ce345619d16e2feed805f85cc7f.png)

数据血缘。图片由作者提供。

```py
--./models/example/table_b.sql

{{ config(
    tags=["example"],
    schema='schema'

) }}
select *
from {{ ref('table_a') }}
where id = 1
```

### 测试

测试对于我们的数据管道完整性至关重要，我之前在一篇文章中写过关于它[4]。它们确保我们的数据转换逻辑在开发过程中无论我们做出什么更改都能持续存在。是的，我们正在谈论数据转换单元测试。

> [**Dataform 中具有数据依赖关系的 SQL 脚本单元测试**](https://towardsdatascience.com/unit-tests-for-sql-scripts-with-dependencies-in-dataform-847133b803b7)

在 dbt 中也可以实现类似的功能。它们目前在 dbt 云中可用，并且目前仅限于测试 SQL 模型以及当前项目中的模型。对于 dbt Core，单元测试将在 v1.8 中提供，计划于 2024 年 4 月晚些时候发布，但有一种方法可以使用 dbt 包运行它们。考虑以下示例。我们首先运行项目以部署我们的模型，然后我们将运行测试命令：

```py
dbt run --select "table_a table_b"
dbt test --select test_table_b
```

```py
 # ./models/example/schema.yml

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

这是一个更高级的 `dbt-core` 示例。在这里，我们将使用 dbt_utils.equality 包来比较预期的数据集和运行我们的模型后得到的表：

```py
 version: 2

sources:
  - name: datasource
    database: |
        {%- if  target.name == "dev" -%} raw_dev
        {%- elif target.name == "prod"  -%} raw_prod
        {%- elif target.name == "test"  -%} raw_test
        {%- else -%} invalid_database
        {%- endif -%}

    loader: loader_app_for_info_purpose
    tables:
      - name: transactions
        enabled: true
        description: filename LIKE '%payments/%'
        loaded_at_field: "timestamp::timestamp_ntz(9)"
        tests:
          - dbt_utils.equality:
              tags: ['unit_testing']
              compare_model: ref('transactions_test_expected')
              compare_columns:
                - col1
                - col2
```

现在如果我们运行命令行中的 `dbt build - select tag:unit_testing -t test`，dbt 将构建我们的源表 `transactions`，并将其与测试环境中构建的预期表进行比较。这个表被称为 `transactions_test_expected`，并使用我们喜欢的 `ref()` 函数进行引用。

```py
-- transactions_test_expected.sql
{{ config(
    materialized='table',
    schema='some_schema',
    query_tag = 'source',
    tags=["unit_testing"]

) }}

select
'{
  "data": {
    ...
  }
}'
:: VARIANT
    as raw_data
, 'payments/2023/06/27/test.gz'
:: VARCHAR(16777216)
    as filename
, 1
, timestampadd(days,-1, current_timestamp()) -- i.e. '2020-02-18 20:01:35.123'
:: timestamp_ntz
    as timestamp
```

> ref – dbt 最强大的功能

```py
dbt build --select tag:unit_testing -t test
```

```py
 [RUN]
19:40:35  2 of 2 PASS dbt_utils_source_equality__db_transactions_col1__ref_transactions_test_expected_  [PASS in 1.53s]
19:40:35  
19:40:35  Finished running 1 table model, 1 test in 0 hours 0 minutes and 10.97 seconds (10.97s).
19:40:35  
19:40:35  Completed successfully
19:40:35  
19:40:35  Done. PASS=2 WARN=0 ERROR=0 SKIP=0 TOTAL=2
```

`dbt_utils.equality` 将我们的测试编译成类似这样的东西，以检查运行后实际生成的表是否 **等于** 我们为测试定义的预期表：

```py
with a as (
    select * from raw_test.schema.transactions
),

b as (
    select * from raw_test.schema.transactions_test_expected
),

a_minus_b as (

    select filename from a

    except
    select filename from b

),

b_minus_a as (
    select filename from b

    except
    select filename from a

),

unioned as (
    select 'a_minus_b' as which_diff, a_minus_b.* from a_minus_b
    union all
    select 'b_minus_a' as which_diff, b_minus_a.* from b_minus_a

)

select * from unioned

    ) dbt_internal_test
```

这个功能非常有用，这样我们就可以使用一个 dbt-core 包来测试任何模型。

### 文档和风格

记录我们的数据集并提供有用的元数据非常重要。这使得我们的数据平台对任何数据用户都变得透明。它简化了开发过程并节省了时间。Dbt 提供了一些方便的自动生成文档的功能。我们只需要运行这两个命令，所有我们的 ref()函数和来自.yml 文件和配置节点的元数据都将出现在一个目录中[5]。

```py
dbt docs generate
dbt docs serve

# 19:52:09  Building catalog
# 19:52:16  Catalog written to ...
127.0.0.1 - - [23/Feb/2024 19:51:46] "GET / HTTP/1.1" 200 -
127.0.0.1 - - [23/Feb/2024 19:51:46] "GET /manifest.json?cb=1708717906539 HTTP/1.1" 200 -
127.0.0.1 - - [23/Feb/2024 19:51:46] "GET /catalog.json?cb=1708717906539 HTTP/1.1" 200 -
```

![数据血缘和编译后的 SQL。图片由作者提供。](img/b7c4d883dc5dbf160356388f1e7e4911.png)

数据血缘和编译后的 SQL。图片由作者提供。

我们命名和格式化 dbt 模型的方式也很重要。作为一个经验法则，我们**不应该**：

+   使用缩写或别名，例如使用`cust`代替`customers`

+   在模型名称中使用点，例如`my.model.with.dots.`。在许多 DWH 解决方案中，点用于引用数据库名和模式，因此请使用下划线"_"代替。

+   使用非字符串数据类型作为键

+   使用保留词作为列名

+   避免在模式中使用相同的字段，例如如果我们某处有`customer_id`，那么我们应该坚持使用它，**不要**使用`user_id`

+   日期和时间戳字段应以"_at"结尾

+   避免使用 UTC。时间戳不在 UTC 时区中真的很令人烦恼。

> 一致性是关键！

### 结论

构建数据仓库解决方案本身并不是一个简单任务。在这个过程中，保持事物组织是很重要的。在这个故事中，我试图总结一些方便组织我们的数据转换文件夹的技术。以这种方式存储 SQL 文件旨在使它们保持组织良好，并易于其他参与此过程的人探索。现代数据构建工具（数据表单、DBT 等）提供了一套有用的功能来改进这个过程。我们可以通过使用宏、变量和常量注入代码片段来增强我们的 SQL 模板。根据我的经验，这个功能与基础设施即代码相结合有助于确保适当的 CI/CD 流程，从而在开发过程中节省时间。它有助于组织和简化在开发、实时和自动化测试之间分割的数据环境，这样我们就可以专注于业务逻辑和不断改进我们的最先进数据平台。

希望你喜欢这篇阅读！这些只是我的想法。请告诉我你的看法。

### 推荐阅读

[1] [`medium.com/towards-data-science/data-warehouse-design-patterns-d7c1c140c18b`](https://medium.com/towards-data-science/data-warehouse-design-patterns-d7c1c140c18b)

[2] [`medium.com/towards-data-science/advanced-sql-techniques-for-beginners-211851a28488`](https://medium.com/towards-data-science/advanced-sql-techniques-for-beginners-211851a28488)

[3] [`medium.com/towards-data-science/database-data-transformation-for-data-engineers-6404ed8e6000`](https://medium.com/towards-data-science/database-data-transformation-for-data-engineers-6404ed8e6000)

[4] [`towardsdatascience.com/unit-tests-for-sql-scripts-with-dependencies-in-dataform-847133b803b7`](https://towardsdatascience.com/unit-tests-for-sql-scripts-with-dependencies-in-dataform-847133b803b7)

[5] [`docs.getdbt.com/reference/commands/cmd-docs`](https://docs.getdbt.com/reference/commands/cmd-docs)
