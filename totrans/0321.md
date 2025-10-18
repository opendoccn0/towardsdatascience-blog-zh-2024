# 揭秘 CDC：用简单的话理解变更数据捕获

> 原文：[`towardsdatascience.com/demystifying-cdc-understanding-change-data-capture-in-plain-words-5436e145f71b`](https://towardsdatascience.com/demystifying-cdc-understanding-change-data-capture-in-plain-words-5436e145f71b)

揭秘 CDC：用简单的话理解变更数据捕获

### 您的变更数据捕获必备指南

在我的工作经历（大数据分析和数据工程领域），项目总是各不相同，但它们总是遵循一个统一的模式：目标是创建一个**数据平台**，从不同的来源收集数据，执行一系列的加工，并将综合数据暴露给那些将使用它的人。

![由 ian dooley 在 Unsplash 提供的图片](img/5cc5789849a4c5a7e7493a6484c26dac.png)

图片由[ian dooley](https://unsplash.com/@sadswim?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供

如上所述的模式通常总结为数据湖/数据湖屋和 ETL（提取-转换-加载）流程的概念。从源系统中提取数据的不同方式分为两类：

+   **批量处理**：整个数据集在一次操作中从源提取

+   **流式处理**：提取是持续进行的，监控源以查找任何变化。数据在修改后立即提取

每年都会出现新技术、新架构和新方法，但一种继续被频繁使用的方法是**变更数据捕获**。

**什么是变更数据捕获（CDC）？🤓**

变更数据捕获是一种设计模式，它使您能够捕获数据源中发生的变化。它提供了一系列的数据更新流，可用于各种目的，例如：

+   **数据湖/数据湖屋**：用增量变化填充数据湖

+   **实时分析**：启用对数据变化的实时分析

+   **事件驱动应用程序**：基于数据变化触发操作

+   **数据复制**：保持多个数据副本同步

**CDC 是如何工作的？🧐**

实现此模式有许多方法，但现代方法是将两个概念的结合：

+   **事务日志**：数据库创建一个包含所有对数据操作的日志

+   **发布/订阅队列**：CDC 系统定期轮询数据源以查找变化（事务日志中的新行），然后在一个队列中发布这些变化

这种 __ 方法涉及使用多个组件，非常适合需要实时和解耦架构的使用场景。一个例子是我在我页面上的一系列帖子中描述的，解释了如何在 Databricks 中实现它：

> [**如何配置 Databricks 数据摄取而不使用一行 Python 代码**](https://medium.com/towards-data-engineering/configure-databricks-data-ingestion-pipelines-without-a-single-line-of-python-code-using-dlt-d64b5923fdce)

示例的架构如下：

![CDC pub/sub 架构示例（图片由作者提供）](img/89610318caf38ca4e279c201042297e9.png)

CDC pub/sub 架构示例（图片由作者提供）

从左到右的架构组件：

+   *事务数据库*：能够实时发布每个变更的 SQL 数据库

+   *Kafka*：开源分布式流平台

+   *Kafka 存储接收器连接器*：一个 Kafka 连接器，定期从 Kafka 中检索数据并将其作为 Parquet 文件上传到云存储

+   *云存储*：所有 Parquet 文件都存储在这里

+   *数据湖 house*：具有多跳设计的数据湖 house

流程很简单：SQL 数据库将每个变更作为消息在 Kafka 中传播，推送整个更新行，并指示操作是插入、更新还是删除。如果发生以下条件之一，Kafka 连接器将检索数据：

+   某个数量的消息已排队

+   时间窗口限制已达到

因此，在数据湖 house 中，消息以追加日志格式存储，这保证了数据完整性和顺序，最终通过应用消息的顺序来重建源表。

另一种方法，而不是使用 Pub/Sub 队列，是使用*复制工具*（例如 Oracle Golden Gate），从事务日志中读取并立即将操作应用到目标数据库。这是一个更简单的架构，但可能不如使用 Pub/Sub 队列具有可伸缩性。

**CDC 有哪些好处？💪**

尽管其架构复杂，但 CDC 模式有许多好处：

+   **减少延迟**：CDC 提供近乎实时的更新，可以减少数据管道的延迟

+   **提高可伸缩性**：CDC 可以扩展以处理大量数据变更

+   **减少源系统的工作负载**：与完整数据提取不同，CDC 仅捕获变更，最小化对源系统性能的影响

**结论**

数据变更捕获（Change Data Capture）是一种强大的模式，可以用来捕获数据源中发生的变更。它可以用于多种目的，例如数据复制、数据湖、实时分析和事件驱动应用。

在大数据和人工智能时代，CDC 使你能够保持领先，充分利用不断变化的数据景观。

感谢您阅读到最后。在您离开之前，请考虑**点赞**和**关注**我！😉

**以下是一些可能对你有帮助的额外资源：**

> [**Apache Kafka**](https://kafka.apache.org/)
> 
> [**Debezium**](https://debezium.io/)
> 
> [**Confluent | Apache Kafka Reinvented for the Cloud**](https://www.confluent.io/)
> 
> [**数据库之间的数据复制和转换**](https://www.oracle.com/it/integration/goldengate/)
