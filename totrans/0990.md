# 语义层为人民所用，由人民所建

> 原文：[`towardsdatascience.com/semantic-layer-for-the-people-and-by-the-people-ce9ecbd0a6f6`](https://towardsdatascience.com/semantic-layer-for-the-people-and-by-the-people-ce9ecbd0a6f6)

**TL;DR:**

我的三个直接和一个隐藏的 Joker 是：

+   ***Joker #1:*** 基于模式的存储库结构 🗂️

+   ***Joker #2:*** 有序代码 👩‍💻

+   ***Joker #3:*** (非)内嵌文档 📜

+   [🃏 隐藏的 Joker: R**efinement Loop* 🃏]

!["简单和一致。 - 这是我向某人描述构建语义层时需要考虑的两个最重要的维度的方式。" [照片由 Zuzana Ruttkay 在 Unsplash 上提供]](../Images/86cf76a5bb32cbbf682673c729214aab.png)

"***简单**和**一致**。 – 这是我向某人描述构建语义层时需要考虑的两个最重要的维度的方式。" [照片由 [Zuzana Ruttkay](https://unsplash.com/@zuzi_ruttkay?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上提供]

## 语义 – 对语言意义的研究

根据维基百科，术语*语义*，即对语言意义的进行研究，**考察****意义是什么**。

或者*本质上* – **词语如何获得意义**以及**复杂表达的意义如何取决于其组成部分** [1]。

虽然术语*语义*的解释很简单，但我确实不得不花些时间思考“*一个复杂表达的意义取决于其组成部分*”这一部分，因为我想要重新使用它来解释分析中的[语义层](https://en.wikipedia.org/wiki/Semantic_layer)。

重新阅读后，我的解释如下：

> *与语言环境中的语义学类似，分析中的语义层是关于使数据具有意义。*

正如*词语*组合成一个**特定**的*意义*，从而理解所说的话一样，来自不同来源的*原始数据*得到丰富并形成**特定**的*洞察**。

正如*意义*依赖于表达中*词语*的**组合**一样，从*原始数据*中得出的*结果*依赖于*语义层*中的**建模**方法。

正如 _ 正确结构化 _ 和*良好形成*的表达式导致**易于理解**一样，*正确建模*的数据导致**高质量的数据洞察**。

* * *

> *总的来说，这全部关乎如何从*原始数据*中创造**更好**、**更快**和**新颖**的 __ **价值**，这导致**洞察**和**理解**业务应采取的行动*。

* * *

这就是**语义层**的核心**目的**，构建它充满了无数的**挑战**。

在构建语义层时，我总是面临的两个关键问题是（1）***简单性***和（2）***一致性***。

或者，更好的说法是**如何同时实现它们**。

+   当我尝试通过关注我的分析发展的一个领域来*简化我的语义层*时，这通常*削弱了我的一致性*。

+   当我尝试*使我的语义层保持一致*时，它通常*导致过于复杂*。

因此，找到*平衡*，或者更准确地说，一个既简单又一致的语义层结构，是相关的，因为它会影响**交付**业务价值的**速度**，有时甚至影响其**质量**。

因此，在这篇文章中，我将分享我在创建一个旨在**随着业务需求发展**的语义层时，平衡这些挑战的**3 个“策略”**。

我的解释，以及提供的视觉模板，将主要基于我如何使用[Looker](https://cloud.google.com/looker?hl=en)构建语义层。

然而，它们是通用的，可以应用于构建任何其他 BI 或建模工具（如[dbt Core](https://www.getdbt.com/product/what-is-dbt)或[Dataform](https://cloud.google.com/dataform?hl=en)）的语义层。

让我们深入探讨。

## 策略#1：模式驱动的存储库结构 🗂️

语义层的存储库结构是***你需要关注的***蓝图。作为一个基础任务，它确实需要既简单又一致。

**为什么你会问？**

+   因为语义层的适当存储库结构需要服务于**技术**（用于数据建模和测试开发）和**业务**同事（用于[自助分析](https://www.gartner.com/en/information-technology/glossary/self-service-analytics#:~:text=Self%2Dservice%20analytics%20is%20often,understanding%20and%20straightforward%20data%20access.)部分）。简而言之，它***需要被双方理解***。

+   因为*业务需求会随着时间的推移而“爆炸”，你的分析发展也是如此*。如果你不跟踪语义层存储库结构模式，你的开发很可能会出现冗余，并且***它将缺乏适当的发展标准***。

那么，一个好的语义层存储库应该包含哪些关键组件：

+   (1) ***文件夹或子文件夹的层级***—在你的存储库层次结构中创建清晰的层级，将业务逻辑与技术逻辑*分离*。这样，当技术用户和业务用户讨论相同的数据模型或相同的数据洞察比较方法（例如，特定的[期间对比](https://help.heap.io/charts/chart-features/period-over-period-analysis/)方法或特定的预测模型）时，他们可以“*达成共识*”。

+   (2) **命名约定**—与第一个组件相关，命名约定在**标准化开发**和保持仓库结构整洁方面发挥着重要作用。正确定义的命名约定通过遵循**一致的模式**加快数据建模，并在**故障排除过程**中**简化导航**。

为了为上述理论提供更多背景，我将直观地解释我的语义层仓库结构的**蓝图**。

```py
.
└── Semantic Layer/
    ├── area_association_rules/
        ├── models/
          ├── association_rules.model.lkml
          ├── frequent_items.model.lkml
        ├── views_shop/
          ├── association_rules.view.lkml
          ├── frequent_items.view.lkml
    ├── area_benchmarking/
    ├── area_demand_forecast/
    ├── area_financial_forecasting/
    ├── area_customer_intelligence/
    ├── ....
    ├── area_business_controlling/
        ├── models/
        ├── views/
        ├── views_derived/
        ├── views_aggregated/  
    ├── area_finances/
    ├── area_logistics/
    ├── area_performance_marketing/
    ├── ....
    ├── base_views/
    ├── base_date_granularity/
    ├── base_date_granularity_customised/
    ├── base_pop_logic/
    ├── base_pop_logic_customised/
    ├── ....
    ├── data_tests/
    ├── documentation/
    ├── locales/
    ├── manifest.lkml
    ├── README.md
```

我通常将我的语义层仓库结构分为 `area_*` 和 `base_*_` 文件夹：

(1) **`area_***` 文件夹。

+   使用这些文件夹的目的是将分析开发集中在组织代码到特定的业务区域（例如，`area_finances` 或 `area_marketing`）**或者**跨共享的业务分析案例（例如，`area_demand forecast`，`area_benchmarking` 等）。

+   每个 `area_*` 文件夹封装了与特定业务部门或用例相关的逻辑和代码，并且进一步分为 `models` 和 `views_*` 文件夹。

+   语义层的 `models` 文件夹包含 `model` 文件，而 `views_*` 文件夹包含 `view` 文件或聚合/派生视图。| 👉🏼 注意：关于这些文件的更多信息可以在下一节找到.*

(2) **`base_***` 文件夹。

+   使用这些文件夹的目的是专注于分离核心逻辑或功能，例如**定制的时间范围分析方法**，以及**跨共享**的 `views`，这些 `views` 在多个业务区域中使用，并封装在语义层的多个 `model` 文件中。

+   这种组织方式确保了常见的业务建模逻辑不会分散在多个区域，并且**集中管理**，从而在整个语义层中实现**一致性**。

应用这个模板，我体验到了数据开发（整个团队）的加速以及故障排除的速度和便捷性，因为我专注于创建一个**模式驱动的仓库结构**。

考虑到仓库文件夹本身包含不同的`文件，保持代码整洁同样重要。</p><!-- /wp:paragraph --> <!-- wp:paragraph --><p>这让我想到了我的第二个“小丑”——创建干净的代码文件。</p><!-- /wp:paragraph --> <!-- wp:heading {"level":2} --><h2 class="wp-block-heading">小丑 #2：组织代码 👩🏻‍💻</h2><!-- /wp:heading --> <!-- wp:paragraph --><p>在大多数语义层中，数据项目仓库都包含一些常见的<code>文件类型。</p><!-- /wp:paragraph --> <!-- wp:paragraph --><p>例如，在 Looker 语义层中，3 种主要的<code>文件类型是<strong><a href="https://cloud.google.com/looker/docs/lookml-terms-and-concepts#model">模型</a></strong>、<strong><a href="https://cloud.google.com/looker/docs/lookml-terms-and-concepts#view">视图</a>和<a href="https://cloud.google.com/looker/docs/reference/param-project-manifest">清单</a></strong> [2]。</p><!-- /wp:paragraph --> <!-- wp:paragraph --><p>| 👉🏼 注意：Looker 中还有更多文件类型，但我会专注于上面列出的三种主要类型。</p><!-- /wp:paragraph --> <!-- wp:paragraph --><p>列出的每一个文件都有自己的代码逻辑，而这些代码逻辑是可以进行组织的。</p><!-- /wp:paragraph --> <!-- wp:paragraph --><p>让我再次为您提供我如何在 Looker 中组织特定文件内代码的视觉模板：</p><!-- /wp:paragraph --> <!-- wp:paragraph --><p><strong>(1) 模型</strong> <code>文件</code> – 包含关于视图（表）及其在 Explore 中如何连接在一起的信息 [2]。

```py
###########
# MODEL_NAME &amp; METADATA
# Description: This model reflects the [business context].
# Author: [Your Name] | Created on: [Date]
# Contributors: [Your Name] | Last change on: [Date]
###########

#########
# 1\. DISPLAY &amp; CONNECTION PARAMETERS
#########

## 1.1 Label and Connection Setup
connection: "your_connection_name"
label: "Your Model Label"

#########
# 2\. STRUCTURAL PARAMETERS
#########

## 2.1 Include Statements for Views
include: "../views/*.view"
include: "../views_aggregated/*.view"
include: "../views_derived/*.view"

## 2.2 Additional Include Statements (E.g. Logistics and Base Logic Views | Optional)
include: "/area_logistics/views/*.view"
include: "/base/*.view"
include: "/base_granularity/*.view"

## 2.3 Include Statements for Data Tests
include: "../../data_tests/*.lkml"
include: "../../data_tests/views/*.view"

#########
# 3\. ACCESS CONTROL (Optional)
#########

## 3.1 Define Access Grants 
access_grant: access_grant_name {
  user_attribute: user_attribute_name
  allowed_values: ["value_1", "value_2"]
}

#########
# 4\. EXPLORES
#########

## 4.1 Main Explore for Your Data Model
explore: explore_name {
  label: "Explore Label"
  view_name: view_name
  persist_for: "N hours"

  ## 4.1.1 SQL Filters and Conditions (Optional)
  sql_always_where:
    @{sql_always_where_condition_1}
    AND
    {% if some_field._in_query %} ${some_field} IS NOT NULL {% else %} 1=1 {% endif %}
    AND
    @{sql_always_where_condition_2};;

  ## 4.1.2 Joins for Additional Views
  join: another_view_name {
    type: left_outer
    relationship: one_to_many
    sql_on: ${view_name.field_name} = ${another_view_name.field_name};;
  }

  join: another_join_view {
    type: inner
    relationship: one_to_one
    sql_on: ${view_name.field_name} = ${another_join_view.field_name};;
  }

  # Add more joins to create data model
}

#########
# 5\. DATA TESTING EXPLORE
#########

## 5.1 Define Explore for Data Testing (Optional)
explore: data_testing {
  label: "Data Testing Explore"
  view_name: view_name
  hidden: yes

  join: another_test_view {
    type: left_outer
    relationship: one_to_one
    sql_on: ${view_name.field_name} = ${another_test_view.field_name};;
  }

  # Add more testing joins as required
}

#########
# 6\. MAP LAYER (Optional)
#########

## 6.1 Define Map Layer for Geographic Data (Optional)
map_layer: map_name {
  file: "../files/your_map_file.json"
  property_key: "your_property_key"
  label: "Map Label"
  format: topojson
  max_zoom_level: 15
  min_zoom_level: 2
} 
```

**(2) 视图** <code>文件</code> – 包含从特定数据库表（或多个连接的表）访问的维度和度量 [2]。

```py
###########
# VIEW_NAME &amp; METADATA
# Description: This view reflects the [business context] or [data source] it represents.
# Author: [Your Name] | Created on: [Date]
# Contributors: [Your Name] | Last change on: [Date]
###########

view: view_name {
  sql_table_name: `project.dataset.table_name` ;;

  #########
  # 1\. DISPLAY PARAMETERS
  #########

  ## 1.1 Label for View
  # Specifies how the view name will appear in the field picker
  label: "Your View Display Name"

  ## 1.2 Fields Hidden by Default
  # When set to yes, hides all fields in the view by default
  fields_hidden_by_default: yes

  #########
  # 2\. STRUCTURAL &amp; FILTER PARAMETERS (Optional)
  #########

  ## 2.1 Include Files 
  # Includes additional files or views to be part of this view
  include: "filename_or_pattern"

  ## 2.2 Extends View 
  # Specifies views that this view will extend
  extends: [another_view_name]  

  ## 2.3 Drill Fields 
  # Specifies the default list of fields shown when drilling into measures
  drill_fields: [dimension_name, another_dimension]

  ## 2.4 Default Filters for Common Queries
  filter: default_date_filter {
    label: "Date Filter"
    type: date
    sql: ${order_date} ;;
    description: "Filter data based on order date."
  }

  ## 2.5 Suggestions for Dimensions
  # Enables or disables suggestions for all dimensions in this view
  suggestions: yes  

  ## 2.6 Set of Fields
  # Defines a reusable set of dimensions and measures
  set: set_name {
    fields: [dimension_name, measure_name]
  }

  #########
  # 3\. DIMENSIONS
  #########

  ## 3.1 Simple Dimensions (Directly from DB)
  dimension: dimension_name {
    label: "Dimension Display Name"
    type: string
    sql: ${TABLE}.column_name ;;
    description: "This dimension represents [business context] and contains values like [example]."
  }

  dimension: another_dimension {
    label: "Another Dimension Display Name"
    type: number
    sql: ${TABLE}.other_column ;;
    description: "Explanation of the dimension, including business context and possible values."
  }

  ## 3.2 Compound Dimensions (Concatenated from Existing Dimensions)
  dimension: compound_dimension {
    label: "Compound Dimension Name"
    type: string
    sql: CONCAT(${dimension_name}, "-", ${another_dimension}) ;;
    description: "A compound dimension created by concatenating [dimension_name] and [another_dimension]."
  }

  ## 3.3 Derived Dimensions (Filtered/Grouped Values from Existing Dimensions)
  dimension: filtered_dimension {
    label: "Filtered Dimension Name"
    type: string
    sql: CASE
            WHEN ${dimension_name} = 'specific_value' THEN 'Subset Value'
            ELSE 'Other'
         END ;;
    description: "This dimension subsets values from [dimension_name] based on specific business rules."
  }

  ## 3.4 Tiered Dimension (Grouped by Tiers)
  dimension: order_amount_tier {
    label: "Order Amount Tier [€]"
    type: integer
    tiers: [50, 100, 150]
    sql: ${revenue_column} ;;
    description: "This dimension creates tiers of order amounts based on thresholds (50, 100, 150)."
  }

  #########
  # 4\. MEASURES
  #########

  ## 4.1 Simple Aggregated Measures (Sum, Count, Average)
  measure: total_revenue {
    group_label: "KPIs"
    label: "Total Revenue [€]"
    type: sum
    sql: ${revenue_column} ;;
    value_format_name: currency_format
    description: "Total revenue, summing up all revenue from each record."
  }

  ## 4.2 Calculated Measures (Derived from Existing Measures)
  measure: profit_margin {
    group_label: "KPIs"
    label: "Profit Margin [%]"
    type: number
    sql: (${total_revenue} - ${cost_column}) / NULLIF(${total_revenue}, 0) ;;
    value_format_name: percent_2
    description: "Calculated profit margin as (Revenue - Cost) / Revenue."
  }

} 
```

**(3) 清单** <code>文件</code> – 是一个配置文件，包含项目常量、从另一个项目（或多个项目）[导入](https://cloud.google.com/looker/docs/importing-projects)的文件代码、[本地化设置](https://cloud.google.com/looker/docs/model-localization)的代码，并用于添加扩展或自定义可视化 [2]。

```py
###########
# MANIFEST_INFO &amp; METADATA
# Description: This file reflects the [business context].
# Author: [Your Name] | Created on: [Date]
# Contributors: [Your Name] | Last change on: [Date]
###########

#########
# 1\. STRUCTURAL PARAMETERS
#########

## 1.1 Project Name &amp; LookML Runtime
project_name: "Current Project Name"
new_lookml_runtime: yes 

## 1.2 Local Dependency
local_dependency: {
  project: "project_name"
  override_constant: constant_name {
    value: "string value"
  }
}
# Add additional local dependencies as needed.

## 1.3 Remote Dependency (Optional)
remote_dependency: remote_project_name {
  url: "remote_project_url"
  ref: "remote_project_ref"
  override_constant: constant_name {
    value: "string value"
  }
}
# Add additional remote dependencies as needed.

## 1.4 Constants (Optional, but useful)
constant: constant_name {
  value: "string value"
  export: none | override_optional | override_required
}

#########
# 2\. LOCALIZATION PARAMETERS
#########

## 2.1 Localization Settings
localization_settings: {
  localization_level: strict | permissive
  default_locale: locale_name
}

#########
# 3\. EXTENSION FRAMEWORK PARAMETERS (Optional)
#########

## 3.1 Application Definitions
application: application_name {
  label: "Application Label"
  url: "application_url"
  file: "application_file_path"

  ## 3.1.1 Mount Points
  mount_points: {
    # Define mount points here (refer to the application page for more details)
  }

  ## 3.1.2 Entitlements
  entitlements: {
    # Define entitlements here (refer to the application page for more details)
  }
}
# Add additional application declarations as required.

#########
# 4\. CUSTOM VISUALIZATION PARAMETERS (Optional)
#########

## 4.1 Visualization Definition
visualization: {
  id: "unique-id"
  label: "Visualization Label"
  url: "visualization_url"
  sri_hash: "SRI hash"
  dependencies: ["dependency_url_1", "dependency_url_2"]
  file: "visualization_file_path"
}
# Add additional visualizations as needed.
```

最后，在展示视觉示例之后，我将以类似的方式列出**组织`模型`、`视图`和`清单`文件的**两个特性**：**

+   **(1) 设计清晰度**：通过在代码部分使用列举，代码逻辑可以更容易地跟踪、适应、扩展和调试。

+   **(2) 一致性框架**：通过创建代码文件的模式，它创造了开发中的统一性。这导致更容易的合作和更快的开发交付。

这两个特性让我想到了与代码结构和组织相关联的“小丑”，即文档的嵌入。

## 小丑 #3：（非）嵌入文档 📜

当我开始在语义层中进行分析开发时，我总是关注输入输出流程或[流程图](https://asana.com/resources/process-flow)。

我无法强调这一点的重要性，所以我会**再次**重复：***我想要我的语义层对技术和业务同事都易于理解***。

为了实现这一点，我需要**记录**我的输入，**解释**我是如何建模它们的，然后**详细说明****派生**的输出。

在我开发初期，我总是使用[Confluence](https://www.atlassian.com/software/confluence?gclsrc=aw.ds&&campaign=18443387038&adgroup=144569217529&targetid=kwd-22737151&matchtype=e&network=g&device=c&device_model=&creative=666242883240&keyword=confluence&placement=&target=&ds_eid=700000001542923&ds_e1=GOOGLE&gad_source=1&gclid=Cj0KCQjwurS3BhCGARIsADdUH51rhfIu7Hst5MjX2p53seSf4wXMvXKzyV2NtdVek3g8sIUU7_aV280aAjGmEALw_wcB)来记录我的流程和解释我的语义层中的数据模型。

幸运的是，现在大多数分析工具都提供了嵌入式文档功能，而我倾向于始终采用的两个工具是：

### _**(1) [数据字典](https://en.wikipedia.org/wiki/Data_dictionary)**_

它作为我的参考指南，向我的利益相关者解释数据模型的核心——即**维度**和**度量**。

我倾向于在代码文件中嵌入公式、业务规则和术语，然后通过使用数据字典，教育我的最终用户如何探索数据模型。

采用这种方法，我每周可以节省数分钟，甚至数小时，用于回答有关特定度量值和维度含义的聊天和邮件询问。

在此基础上，它还服务于技术目的，帮助我识别项目中是否存在冗余字段，或者是否有未标注描述的字段。

### _**(2) [数据血缘](https://en.wikipedia.org/wiki/Data_lineage)**_

现在，**对我来说是必不可少的**在我的数据项目中有一个关于数据来源、如何通过转换流动以及最终去向的图形解释。

为了这个目的，我倾向于采用像 dbt Core 这样的工具，它具有本地的**数据血缘功能**。如果我的数据架构/项目中没有具有本地数据血缘功能的工具，我会确保获得一个仅为此目的服务的工具。

这使我的数据团队和利益相关者能够清楚地了解数据的整个旅程——从**原始表**到**展示表**。

它使得代码故障排除更加容易，并通过提供清晰的数据路径来提高语义层的可用性。

用户体验的话题让我想到了我的最后一招，那就是不断改进你的语义层。

## [🃏隐藏的惊喜：优化循环🃏]

> 我的优化循环：迭代、纠正、教育 🔄

如果你想要构建一个既**简单**又**一致**的语义层，所有这些都会汇聚在一起。

为了实现这一点，你可能需要经历一个**持续迭代、纠正和教育**的过程。

— 为什么？

> *因为每个语义层都是* **由人们为了造福人们而构建的 –** *或者用一个更吸引人的标题* **“为人民，由人民。”**

用这句话，我想提醒你，语义层是数据项目的**活**的、**发展**的组成部分，通常**与数据团队和不断增长的商业需求一起成长**。

因此，即使你目前没有足够的知识或经验来构建一个既**简单**又**一致**的语义层，也请**持续投入时间和精力**，直到它成为现实。

在每次改进迭代中，目标是**思考**最终用户，如何**提高**在语义层内创建的洞察力的**可用性**，以及如何通过提供**高质量洞察**来**更快地创造商业价值**。

如果你能在更短的时间内为利益相关者带来更多价值，那么这就是可以让你和你的数据团队在商业环境中定位的**真正的王牌**。

* * *

> ***感谢您阅读我的文章。请继续关注更多关于***[Medium](https://medium.com/@martosi/subscribe)***，[Substack](https://martosi.substack.com/) ***✍️*** 和 ***[LinkedIn](https://www.linkedin.com/in/martosi/) 🖇️*** 的故事。

* * *

### **寻找更多分析[模板 | 指南 | 阅读材料]？**

*我的 3 篇与该主题相关的文章*：

1.  **[一页数据和分析模板](https://towardsdatascience.com/the-one-page-data-and-analytics-templates-f53b949be84)** | *使用 5 个模板掌握数据和分析报告及流程*

1.  **[为数据和分析团队提供 3 个知识库模板集群](https://towardsdatascience.com/3-clusters-of-knowledge-base-templates-for-data-and-analytics-teams-1d87cc26c93a)** | *以系统化的方式创建外部、共享和内部文档*

1.  **[解码数据开发流程](https://medium.com/db-ai-from-database-to-ai/clarifying-the-analytical-development-process-to-business-users-b40b684f7e5b)** | *Kowalski 是如何提供“临时”数据洞察的？*

* * *

## 参考文献

[1] 维基百科：*语义学*，[`en.wikipedia.org/wiki/Semantics`](https://en.wikipedia.org/wiki/Semantics)，访问日期：2024 年 9 月 18 日

[2] Google Cloud 文档：*LookML 术语和概念*，[`cloud.google.com/looker/docs/lookml-terms-and-concepts`](https://cloud.google.com/looker/docs/lookml-terms-and-concepts)，访问日期：2024 年 9 月 19 日
