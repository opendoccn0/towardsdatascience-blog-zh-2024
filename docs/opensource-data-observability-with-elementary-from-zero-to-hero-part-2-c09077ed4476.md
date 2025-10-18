# 开源数据可观察性使用 Elementary – 从零到英雄（第二部分）

> 原文：[`towardsdatascience.com/opensource-data-observability-with-elementary-from-zero-to-hero-part-2-c09077ed4476`](https://towardsdatascience.com/opensource-data-observability-with-elementary-from-zero-to-hero-part-2-c09077ed4476)

在上一部分中，我们在 dbt 仓库中设置了 Elementary，并希望也在我们的生产环境中运行它。在本部分中，我们将更详细地探讨 Elementary 中可用的测试，并通过示例解释哪些测试更适合哪种数据场景。

如果你错过了第一部分，这里就是：

[使用 Elementary 的开源数据可观察性 – 从零到英雄（第一部分）](https://sezin-sezgin.medium.com/23d5e98b68db)

在运行报告时，我们看到了仅在 Elementary Cloud 中可用的“测试配置”标签。这是云中报告的一个方便的 UI 部分，但我们也可以在 Elementary 的 OSS 版本中创建测试配置，以`.yaml`文件的形式。它与设置原生 dbt 测试类似，遵循类似的 dbt 原生层次结构，其中较小且更具体的配置会覆盖较高的配置。

你可以设置哪些测试？Elementary 将它们分为 3 个主要类别：模式测试、异常测试和 Python 测试。所以让我们逐一了解它们是如何工作的：

### 模式测试：

正如其名所示，模式测试专注于模式。根据你集成的测试，你可以检查模式变更或与基线相比的模式变更，检查 JSON 列内部，或者监控你的列以检测下游暴露。

+   *模式变更*：这些测试监控并警告是否存在任何意外的模式变更，如列的添加或删除或列数据类型的更改。

+   *从基线开始的模式变更*：与模式变更测试类似，从基线开始的模式变更测试将当前模式与定义的基线模式进行比较。为了使此测试生效，需要定义并添加基线模式到列下。Elementary 还提供了一个宏来自动创建此测试，运行它将为所有源创建测试，因此应提供适当的参数来创建测试，并将其粘贴到相关的.yml 文件中。以下代码将创建一个将 fail_on_added 参数设置为 true 的配置：

```py
#Generating the configuration
dbt run-operation elementary.generate_schema_baseline_test --args '{"name": "sales_monthly","fail_on_added": true}'

#Output:
models:
  - name: sales_monthly
    columns:
      - name: country
        data_type: STRING

      - name: customer_key
        data_type: INT64

      - name: store_id
        data_type: INT64

    tests:
      - elementary.schema_changes_from_baseline:
          fail_on_added: true
```

+   这两种测试看起来很相似，但设计用于不同的场景。`schema_changes`测试在处理模式频繁变更的源时非常理想，允许早期检测到意外的变化，如新列的添加。另一方面，`schema_changes_from_baseline`测试更适合在模式应随时间保持一致的情况，例如在监管设置或需要谨慎管理的生产数据库中。

+   *JSON 架构（目前仅在 BigQuery 和 Snowflake 中支持）:* 检查给定的 JSON 架构是否与定义的字符串列匹配。像 `schema_changes_from_baseline` 一样，Elementary 也提供了 `json_schema` 的运行操作，以便自动创建给定模型或源时的测试。

```py
#Example usage
dbt run-operation elementary.generate_json_schema_test --args '{"node_name": "customer_dimension", "column_name": "raw_customer_data"}'
```

+   最后，_ 暴露架构:* Elementary 通过启用检测模型列的变化来增强暴露功能，这些变化可能会破坏下游的暴露。以下是一个示例，说明我们如何使用它来构建我们的 BI 仪表板，其中包含多个依赖项：

```py
...
#full exposure definition
  - ref('api_request_per_customer')
  - ref('api_request_per_client')
owner:
  name: Sezin Sezgin
  email: [[email protected]](/cdn-cgi/l/email-protection)
meta:
  referenced_columns:
    - column_name: "customer_id"
      data_type: "numeric"
      node: ref('api_request_per_customer')
    - column_name: "client_id"
      data_type: "numeric"
      node: ref('api_request_per_client')
```

### 异常检测测试 :

这些测试通过将它们与定义的时间框架内的历史值进行比较，来监控特定指标的重大变化或偏差。异常简单地是一个在定义的时间框架内计算出的预期范围之外的异常值。Elementary 使用 Z 分数进行数据异常检测，Z 分数在 3 或更高的值被标记为异常。此阈值也可以通过 `anomaly_score_threshnold` 设置提高。接下来，我将通过以下示例尝试解释并说明它们最适合哪些类型的数据。

+   _ 体积异常:* 一旦您从源进行集成或创建数据仓库中的任何表，您就会观察到某种类型的趋势，这通常是关于体积的。这些趋势可以是每周到每天的，如果有任何意外的异常，例如由重复引起的增加或非常低的数据插入量，这会使新鲜度测试仍然成功，Elementary 的 `volume_anomalies` 测试可以检测到。它是如何计算任何体积异常的？大多数异常测试的工作方式类似：它将数据分成 `时间桶`，并计算每个桶在 `训练期`内的行数。然后比较 `检测期`内每个桶的行数与上一个时间桶。这些测试对于具有某些预期行为的数据特别有用，例如在金融数据或销售数据分析中寻找不寻常的交易量，以及检测不寻常的网络流量活动。

```py
models:
  - name: login_events
    config:
      elementary:
        timestamp_column: "loaded_at"
    tests:
      - elementary.volume_anomalies:
          where_expression: "event_type in ('event_1', 'event_2') and country_name != 'unwanted country'"
          time_bucket:
            period: day
            count: 1
          # optional - use tags to run elementary tests on a dedicated run
          tags: ["elementary"]
          config:
            # optional - change severity
            severity: warn
```

+   _ 新鲜度异常:* 这些测试通过时间窗口检查您表的新鲜度。dbt 还有自己的新鲜度测试，但这两个测试服务于不同的目的。dbt 的新鲜度测试很简单，检查数据是否是最新的，目标是验证数据在预期的时间范围内是否新鲜。Elementary 的测试重点是检测异常，例如突出显示不太明显的问题，如不规则的更新模式或由管道中的问题引起的意外延迟。这些可能很有用，尤其是在准时性很重要且不规则性可能表明问题时。

```py
models:
  - name: ger_login_events
    config:
      elementary:
        timestamp_column: "ingested_at"
        tags: ["elementary"]
    tests:
      - elementary.freshness_anomalies:
          where_expression: "event_id in ('successfull') and country != 'ger'"
          time_bucket:
            period: day
            count: 1
          config:
            severity: warn
      - elementary.event_freshness_anomalies:
          event_timestamp_column: "created_at"
          update_timestamp_column: "ingested_at"
          config:
            severity: warn
```

+   `_event_freshness*anomalies*`：与新鲜度异常类似，事件新鲜度更细粒度，专注于数据集中的特定事件，但仍然补充了新鲜度测试。这些测试非常适合真实/近实时系统，在这些系统中，单个事件的及时性至关重要，例如传感器数据、实时用户行为或交易。例如，如果模式是在几秒钟内记录数据，突然开始以分钟延迟记录，Elementary 会检测并发出警报。

+   `_dimension*anomalies*`：这些最适合跟踪分类数据的一致性和分布，例如，如果您有一个跟踪跨国家事件的表，Elementary 可以跟踪这些国家的事件分布，并在某个国家突然出现下降时发出警报。

+   `_all_columns*anomalies*`：当您需要确保数据集的整体健康和一致性时，最好使用此测试。此测试检查每列的数据类型，并且只为它们运行相关的测试。在主要更新后，此测试有助于检查是否引入了之前遗漏的错误，或者在数据集太大而无法手动检查每列时。

除了上述所有测试之外，Elementary 还允许使用 dbt 的构建块[运行 Python 测试](https://docs.elementary-data.com/data-tests/python-tests)。这大大提高了您的测试覆盖率，但这一部分需要单独的文章来介绍。

我们是如何使用本文中提到的测试的？除了来自 Elementary 的部分测试，我们还使用 Elementary 将每个 dbt 执行的元数据写入 BigQuery，这样它就更容易获取了，因为这些数据否则只是由 dbt [以 JSON 文件的形式输出](https://docs.getdbt.com/reference/artifacts/run-results-json)。

实现本文中提到的所有测试并非必要——我甚至可以说是不鼓励的/不可能的。每个数据管道及其需求都是不同的。错误/过多的警报可能会降低业务对您的管道和数据的信任。找到正确的测试覆盖率的最佳平衡点需要时间。

我希望这篇文章对您有所帮助，并让您对如何使用开源工具实现数据可观察性有所了解。非常感谢您的阅读，并且您已经是 Medium 的成员了，您也可以[在这里关注我](https://sezin-sezgin.medium.com/)！如果您有任何问题或建议，请告诉我。

**本文参考文献**

+   dbt Labs. (n.d.). *run-results.json* (版本 1.0). 摘自 2024 年 9 月 5 日，[`docs.getdbt.com/reference/artifacts/run-results-json`](https://docs.getdbt.com/reference/artifacts/run-results-json)

+   Elementary Data. (n.d.). *Python 测试*. 摘自 2024 年 9 月 5 日，[`docs.elementary-data.com/data-tests/python-tests`](https://docs.elementary-data.com/data-tests/python-tests)

+   基础数据文档. (n.d.). *基础数据文档*. Retrieved September 5, 2024, from [`docs.elementary-data.com`](https://docs.elementary-data.com)

+   dbt Labs. (n.d.). *dbt 文档*. Retrieved September 5, 2024, from [`docs.getdbt.com`](https://docs.getdbt.com)

+   Elementary Data. (n.d.). *GitHub 仓库*. Retrieved September 5, 2024, from [`github.com/elementary-data`](https://github.com/elementary-data)
