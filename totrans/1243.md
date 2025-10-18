# 在 Go 中使用 RabbitMQ Streams

> 原文：[`towardsdatascience.com/using-rabbitmq-streams-in-go-1ce132d75a47`](https://towardsdatascience.com/using-rabbitmq-streams-in-go-1ce132d75a47)

![由 Dall-E 创建的表示 RabbitMQ Streams 的图像](img/8fe43867e565a57361e88ad72ae5d735.png)

由 Dall-E 创建的表示 RabbitMQ Streams 的图像

最近我发表了一篇关于 RabbitMQ 的文章，介绍了如何在 Go 中使用它来构建事件驱动架构。

> 本文中的所有图像均由 Percy Bolmér 制作。Gopher 由 Takuya Ueda 设计，原始 Go Gopher 由 Renée French 设计（CC BY 3.0）

那篇文章涵盖了 RabbitMQ 的基础知识，然而这次，我们将扩展我们的知识，学习关于**流（Streams**）的内容。本文假设您对 RabbitMQ 队列有基本的了解；如果您没有，我强烈推荐您阅读我之前发表的文章。

> [**学习 RabbitMQ 用于事件驱动架构 (EDA)**](https://programmingpercy.tech/blog/event-driven-architecture-using-rabbitmq/)

我一直依赖 RabbitMQ 和 Kafka 的组合。RabbitMQ 用于大多数事情，当我需要**回放性**、**时间旅行**或**持久事件**时，则使用 Kafka。

> 时间旅行是指您可以从系统中的某个时间点回放事件。

使用两个代理变得更为复杂，因为我现在需要部署 Kafka 并处理这两个代理。

RabbitMQ 在 2021 年发布了他们称之为流的特性。我花了一些时间来测试它，但最终我做到了，并且我很高兴我做到了。

流（Streams）被设计来特别帮助我们解决上述问题，这些问题在业界通常使用 Kafka 来解决。

在 RabbitMQ Streams 上发送的每个事件都会写入文件系统，并永久存储，除非配置了特定的 TTL。每个事件都会被索引，这使得我们能够轻松回放事件并触发时间旅行。

RabbitMQ Streams 可以被公司用来构建健壮的事件驱动数据管道，确保可靠且及时的数据交付，并具有高完整性。之后能够回放和查看事件的能力也可以用于审计和可重复性。

> 所有将要使用的代码都可以在我的 [Github](https://github.com/percybolmer/rabbitmqstreams-go) 上找到。

流（Streams）的另一个原因是每个消费者都必须在扇出交换中创建他们的队列。这可能导致创建许多队列，并造成不必要的开销。流（Streams）被设计为在同一流上有多个消费者。

更令人惊讶的是，如果您之前熟悉 RabbitMQ，使用流几乎**无缝**！

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FICSMdZO9Gns%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DICSMdZO9Gns&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FICSMdZO9Gns%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FICSMdZO9Gns%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DICSMdZO9Gns&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FICSMdZO9Gns%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

他们找到了一种不增加任何复杂性的出色实现方式——让我们直接深入探讨。

在本文中，我们将涵盖以下主题：

+   流是什么，以及它们是如何工作的

+   如何在 Go 中使用流

+   流核心和流插件及其区别

+   子条目和压缩

+   去重

### 流是什么以及它们是如何工作的

![展示 RabbitMQ 流如何工作的图片，由 Percy Bolmer 绘制](img/70e6ab6f2bf053d4636777b7f0ba4685.png)

一张展示 RabbitMQ 流如何工作的图片，由 Percy Bolmer 绘制

从**版本 3.9**开始，所有 RabbitMQ 实例都支持流。

流的创建是为了解决 RabbitMQ 常规队列的一些“问题”。其中之一是，一旦消息被消费，就无法重新读取该消息。当你需要保存每条消息以实现重放性、合规性或审计时，这并不理想。

> 消息的设计是按需消费的，这不是问题。我只是缺少正确的词来解释它。

那么，什么是流？

将流视为一个**只追加**日志。发布到流的每个事件都会追加到日志中，无法修改/删除。每个事件通过将其写入文件系统上的日志来持久化。

事件包含有关

+   **索引** – 事件写入日志的顺序，用作事件的标识符

+   **时间戳** – 事件添加到流中的时间

我喜欢将流视为一个扩展队列，它持久化消息。虽然这是一种非常简化的解释方式，但它有助于理解其目的。

流使用 AMQP 0.9.1 协议。这也是为什么它们可以无缝地与现有的 RabbitMQ 集成一起使用。更详细的功能矩阵可以在 RabbitMQ [文档](https://www.rabbitmq.com/stream-core-plugin-comparison.html)中找到。

关于 RabbitMQ 中的流，需要理解的一个重要事项是，在谈论流时，RabbitMQ 的两大组成部分都可以使用。

+   **流核心** – 为 RabbitMQ 添加处理流的基本功能。支持 AMQP 0.9.1。

+   **流插件** – 你可以在 RabbitMQ 中启用的插件，它为流添加了扩展功能，并启用了 AMQP 1.0。该协议是**二进制**的。它还添加了更多功能，如超级流等。

我们将在尝试它们并澄清它们时查看 Stream Core 和插件之间的差异。重要的是要理解 Core 开箱即用，可以与任何 AMQP 0.9.1 客户端一起使用。

如果使用 Stream Plugin，消息是二进制格式，应在低延迟环境或需要高吞吐量时使用。

RabbitMQ 本身[声明](https://www.rabbitmq.com/stream-core-plugin-comparison.html)Stream Core 可以处理“每秒数万条消息”，而 Stream Plugin 可以管理“每秒数百万条消息”。

我们将首先通过使用 Streams Core 来了解流，然后在我们理解了概念之后，再转向插件。

### 使用 Go 中的 RabbitMQ Streams Core

![创建流很简单 - 图片由 Percy Bolmer 提供](img/bcb825d7abc4cfd76fabda6f11686f25.png)

创建流很简单 - 图片由 Percy Bolmer 提供

我们将首先使用 Stream Core，为此我们可以使用一个简单的常规队列。我们现在将创建一个常规队列，然后我们将研究如何将其升级为流。

我们首先设置项目，包括一个**生产者**，他将负责创建队列，以及一个**消费者**，他将读取消息。

```py
mkdir streamingmq
go mod init programmingpercy/streamingmq
cd streamingmq
mkdir producer
mkdir consumer
touch producer/main.go
touch consumer/main.go
```

在编写任何代码之前，我们需要确保我们有一个可以与之通信的 RabbitMQ 实例。我强烈建议使用 Docker 来快速启动一个。

```py
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.9-management
```

一旦运行起来，我们就可以在`producer/main.go`内部编写一个简单的服务，该服务将创建一个生产者。它将创建名为`events`的队列并发布 1000 条消息。

```py
package main

import (
 "context"
 "encoding/json"
 "fmt"

 "github.com/google/uuid"
 amqp "github.com/rabbitmq/amqp091-go"
)
// Our struct that we will send
type Event struct {
 Name string
}

func main() {
 conn, err := amqp.Dial(fmt.Sprintf("amqp://%s:%s@%s/%s", "guest", "guest", "localhost:5672", ""))
 if err != nil {
  panic(err)
 }

 ch, err := conn.Channel()
 if err != nil {
  panic(err)
 }

 // Start the queue
 q, err := ch.QueueDeclare("events", true, false, false, true, amqp.Table{})
 if err != nil {
  panic(err)
 }
 // Publish 1000 Messages
 ctx := context.Background()
 for i := 0; i <= 1000; i++ {

  event := Event{
   Name: "test",
  }
  data, err := json.Marshal(event)
  if err != nil {
   panic(err)
  }

  err = ch.PublishWithContext(ctx, "", "events", false, false, amqp.Publishing{
   CorrelationId: uuid.NewString(),
   Body:          data,
  })
  if err != nil {
   panic(err)
  }
 }
 ch.Close()
 fmt.Println(q.Name)
}
```

> 在实际应用中，你的 correlationID 应该是可追踪的——正如一位聪明的智者所说。

运行这个令人惊叹的软件将打印队列的名称，它是`events`。我不会详细介绍我们传递给`QueueDeclare`的所有参数，因为那在我的[RabbitMQ 教程](https://programmingpercy.tech/blog/event-driven-architecture-using-rabbitmq/)中有涉及。

记得我之前说过开始使用流几乎无缝吗？这是因为我们可以使用相同的代码来创建流，我们只需要向`amqp.Table{}`添加一些参数来管理流。我们将添加`x-queue-type`参数。

+   **x-queue-type** – 用于指定我们创建的队列类型，应设置为“stream”

```py
 // Start the Stream queue
 q, err := ch.QueueDeclare("events", true, false, false, true, amqp.Table{
  "x-queue-type": "stream",
 })
```

尝试重新运行代码`go run main.go`，你应该会看到一个错误。

```py
panic: Exception (504) Reason: "channel/connection is not open"
```

这是因为我们第一次运行程序时，创建了一个常规队列。让我们删除队列并重试。你可以使用管理仪表板或[rabbitmqctl](https://www.rabbitmq.com/rabbitmqctl.8.html)来删除队列。

![在 RabbitMQ 中删除队列](img/8e429247a81b3252748557a77e1761e5.png)

在 RabbitMQ 中删除队列

如果你更喜欢 CLI，从 docker 容器中执行删除命令。

```py
docker exec -it rabbitmq rabbitmqctl delete_queue events
----------
Deleting queue 'events' on vhost '/' ...                                                                                │
Queue was successfully deleted with 1876 ready messages 
```

重新运行 Go 程序，这次将队列重新创建为流。

![队列现在被列为流](img/70d2ef73ea5a137158cc2edfaba3315f.png)

队列现在被列为流

您应该看到队列被标记为流。

### 流中的保留

![保留是一个非常重要的考虑因素 - 图片由 Percy Bolmer 提供](img/687d1504842a849069b523d1d34a1ad1.png)

保留是一个非常重要的考虑因素 – 图片由 Percy Bolmer 提供

在创建流时，有一些参数/设置是值得了解的。其中大部分设置都与 **保留** 有关，这将非常重要。**记住，流将保留数据，直到您的磁盘空间耗尽**，除非我们指定某种保留。在 RabbitMQ 中，我们可以创建基于时间的或基于大小的保留。

> 如果使用 HA 模式，流日志将在节点之间复制 – [RabbitMQDocs](https://www.rabbitmq.com/streams.html#data-safety)。

+   **x-stream-max-segment-size-bytes** – 设置每个 "**段**" 文件的最大大小。流上的事件将被保存到磁盘上的日志文件中。当它达到一定大小时，它将分成一个名为段的新文件。

+   **x-max-length-bytes** – 流的最大长度。当达到这个长度时，它将开始删除较早的段文件（基于大小）。

+   **x-max-age** – 流应该开始从日志中删除事件的年龄。有效的单位是 Y、M、D、h、m、s 等。例如，"10s" 表示删除超过 10 秒的事件。（基于时间）

有一个非常重要的事情要提一下，即保留仅在段文件满且段发生变化时才会触发。您不能将 `x-max-age` 设置为 `10s` 并期望立即删除超过 10 秒的事件。当段发生变化时，任何包含所有旧事件的段文件都将被删除。

因此，设置 `x-stream-max-segment-size-bytes` 对于 `x-max-length-bytes` 和 `x-max-age` 正常工作非常重要。

让我们尝试设置段大小和流的最大大小。

首先删除旧的流。

```py
docker exec -it rabbitmq rabbitmqctl delete_queue events
```

更新 `producer/main.go` 以在 `amqp.Table` 中设置设置。

```py
 q, err := ch.QueueDeclare("events", true, false, false, true, amqp.Table{
  "x-queue-type":                    "stream",
  "x-stream-max-segment-size-bytes": 30000,  // 0.03 MB
  "x-max-length-bytes":              150000, // 0.15 MB
  // If you want to use Timebased, set the x-max-age
  // "x-max-age":                       "10s",
 })
```

我们现在将限制设置得较低，以便更容易测试和查看正在发生的事情。

运行生产者应该创建流并添加 1001 个事件。

跳入 docker 容器

```py
docker exec -it rabbitmq /bin/bash
```

我们将查看 RabbitMQ 实例上的段文件，以便清楚地了解段和大小的情况。

存储在 `var/lib/rabbitmq/mnesia/rabbit/$ID/stream/` 这个文件夹中的任何文件都将包含所有您的流作为目录。在这些目录内部，您可以查看 Segment 文件。

```py
# Open Terminal inside docker container
docker exec -it rabbitmq /bin/bash
# Print out folders in the streams folder
ls -alh /var/lib/rabbitmq/mnesia/rabbit@5ede5b7d4c95/stream/
ls -alh /var/lib/rabbitmq/mnesia/rabbit@5ede5b7d4c95/stream/__events_1704714517938147005/
total 100K
drwxr-xr-x 2 rabbitmq rabbitmq   12 Jan  9 08:16 .
drwxr-xr-x 3 rabbitmq rabbitmq    3 Jan  9 08:16 ..
-rw-r--r-- 1 rabbitmq rabbitmq  240 Jan  9 08:16 00000000000000000000.index
-rw-r--r-- 1 rabbitmq rabbitmq  32K Jan  9 08:16 00000000000000000000.segment
-rw-r--r-- 1 rabbitmq rabbitmq  211 Jan  9 08:16 00000000000000000250.index
-rw-r--r-- 1 rabbitmq rabbitmq  32K Jan  9 08:16 00000000000000000250.segment
-rw-r--r-- 1 rabbitmq rabbitmq  240 Jan  9 08:16 00000000000000000503.index
-rw-r--r-- 1 rabbitmq rabbitmq  31K Jan  9 08:16 00000000000000000503.segment
-rw-r--r-- 1 rabbitmq rabbitmq  356 Jan  9 08:16 00000000000000000753.index
-rw-r--r-- 1 rabbitmq rabbitmq  31K Jan  9 08:16 00000000000000000753.segment
-rw-r--r-- 1 rabbitmq rabbitmq   66 Jan  9 08:16 00000000000000000996.index
-rw-r--r-- 1 rabbitmq rabbitmq 1.2K Jan  9 08:16 00000000000000000996.segment
```

注意名为 `*.segment` 的文件。您可以查看这些文件，并看到您的活动以长日志的形式存储。这些文件的大小与我们设置的大小相匹配，为 0.03。

第一个总是命名为 `0000000000000000.segment`。

通过计算段文件的大小（32+32+31+31+1.2），我们得到 127.2 千字节。所以我们接近我们的 0.15 MB 限制。

您可以通过列出它来打印流的イベント大小。

```py
rabbitmqctl list_queues name messages | grep "events"

events        1004
```

让我们再次运行生产者，发送出 1001 条更多消息。这次它将超过我们 0.15 MB 的保留规则，并触发保留。

```py
root@5ede5b7d4c95:/# ls -alh /var/lib/rabbitmq/mnesia/rabbit@5ede5b7d4c95/stream/__events_1704714517938147005/
total 100K
drwxr-xr-x 2 rabbitmq rabbitmq   12 Jan  9 08:33 .
drwxr-xr-x 3 rabbitmq rabbitmq    3 Jan  9 08:16 ..
-rw-r--r-- 1 rabbitmq rabbitmq  588 Jan  9 08:33 00000000000000000996.index
-rw-r--r-- 1 rabbitmq rabbitmq  31K Jan  9 08:33 00000000000000000996.segment
-rw-r--r-- 1 rabbitmq rabbitmq  153 Jan  9 08:33 00000000000000001233.index
-rw-r--r-- 1 rabbitmq rabbitmq  31K Jan  9 08:33 00000000000000001233.segment
-rw-r--r-- 1 rabbitmq rabbitmq  327 Jan  9 08:33 00000000000000001482.index
-rw-r--r-- 1 rabbitmq rabbitmq  31K Jan  9 08:33 00000000000000001482.segment
-rw-r--r-- 1 rabbitmq rabbitmq  414 Jan  9 08:33 00000000000000001728.index
-rw-r--r-- 1 rabbitmq rabbitmq  30K Jan  9 08:33 00000000000000001728.segment
-rw-r--r-- 1 rabbitmq rabbitmq  124 Jan  9 08:33 00000000000000001965.index
-rw-r--r-- 1 rabbitmq rabbitmq 5.8K Jan  9 08:33 00000000000000001965.segment
```

注意，第一个段是我们在之前运行的 LS 中最后一个段。这是因为大小限制已溢出，RabbitMQ 开始删除旧项目。为了保持磁盘空间，旧段被删除。

打印流的大小将返回大约相同数量的发票。

```py
root@5ede5b7d4c95:/# rabbitmqctl list_queues name messages | grep "events"
events        1014
```

### 在 Go 中使用 Streams 消费流

由于我们有一个生产者和一个流，让我们创建一个可以读取流的消费者。

消费流非常简单。我们以与常规队列相同的方式消费它。

关于配置，有一些事情我们需要了解

1.  需要一个预取计数，否则你的代码会崩溃。这控制了在等待消费者确认消息之前服务器发送多少条消息。

1.  自动确认必须为 False，否则你无法启动消费者。Streams 不允许自动确认。

话虽如此，打开`consumer/main.go`并连接到流。

```py
package main

import (
 "fmt"

 amqp "github.com/rabbitmq/amqp091-go"
)

func main() {
 conn, err := amqp.Dial(fmt.Sprintf("amqp://%s:%s@%s/%s", "guest", "guest", "localhost:5672", ""))
 if err != nil {
  panic(err)
 }

 ch, err := conn.Channel()
 if err != nil {
  panic(err)
 }

 // Set prefetchCount to 50 to allow 50 messages before Acks are returned
 if err := ch.Qos(50, 0, false); err != nil {
  panic(err)
 }

 // Auto ACK has to be False, AutoAck = True will Crash dueue to it is no implemented in Streams
 stream, err := ch.Consume("events", "events_consumer", false, false, false, false, amqp.Table{})
 if err != nil {
  panic(err)
 }
 // Loop forever and read messages
 fmt.Println("Starting to consume")
 for event := range stream {
  fmt.Printf("Event: %s n", event.CorrelationId)
  fmt.Printf("headers: %v n", event.Headers)
  // This is your message payload in the event.Body as a []byte
  fmt.Printf("data: %v n", string(event.Body))
  invoice.Ack(true)
 }
 ch.Close()
}
```

代码连接到流并开始消费它。

好吧，运行一下消费者。你应该会看到“开始消费”的打印信息，然后什么都没有。

难道这不奇怪吗？自从我们运行发布者以来，流中已经包含了 1001 条消息。

如果你再次尝试运行发布者会怎样？现在你的消费者应该会输出消息。

```py
Event: 4137f26d-7f5d-4c03-a3f7-15893172259c
headers: map[x-stream-offset:1998]
data: {"Name":"test"}
Event: 2a170e12-42e6-4888-b8aa-2c6268250b84
headers: map[x-stream-offset:1999]
data: {"Name":"test"}
Event: 482724db-86b8-42f7-affc-469fe839ecc0
headers: map[x-stream-offset:2000]
data: {"Name":"test"}
Event: a8b16936-944f-4921-a1f2-c4c096a8cfe3
headers: map[x-stream-offset:2001]
data: {"Name":"test"}
```

现在，你可能想知道从报头中打印出来的`x-stream-offset`是什么。

这是在使用 Streams 时理解的一个基本配置，因为它允许我们定义**我们想要消费的消息**。

默认情况下，`x-stream-offset`设置为`next`，它监听流上的任何新消息。所有关于消费设置的详细信息都可以在[RabbitMQ](https://www.rabbitmq.com/streams.html#consuming)中找到。

这里有几个选项。

+   **next** – 默认监听新消息的选项

+   **first** – 流段中可用的第一条消息

+   **last** – 从最后写入的块到段文件的起始所有消息

+   **offset** – 指定一个起始索引，从该索引开始读取

+   **timestamp** – 从该 Posix 时间戳开始读取，

+   **interval** – 一个字符串，定义从当前时间往回读取多长时间，与`x-max-age`的字符串格式相同

让我们尝试一些设置。我们首先将偏移量设置为 2000，以打印出 2000 个事件之后的所有消息。当你知道从哪个索引开始时，这非常有用。

```py
 // Auto ACK has to be False, AutoAck = True will Crash dueue to it is no implemented in Streams
 stream, err := ch.Consume("events", "events_consumer", false, false, false, false, amqp.Table{
  "x-stream-offset": 2000,
 })
```

当你运行这个程序时，它会打印出从第 2000 条消息开始的所有消息。

如果你只想看到最新的几个事件，可以使用`last`，这将只返回最新写入的事件。

```py
stream, err := ch.Consume("events", "events_consumer", false, false, false, false, amqp.Table{
  "x-stream-offset": "last",
 })
```

当你运行这个程序时，你应该会看到一些消息被打印出来。

如果你想要时间旅行或查看自上次保留以来的所有事件，可以使用“first”。

```py
stream, err := ch.Consume("events", "events_consumer", false, false, false, false, amqp.Table{
  "x-stream-offset": "first",
 })
```

这应该会打印出所有事件。

有时候我们可能只想稍微回放一下时间。我们可以使用一个间隔来做到这一点。要回放一小时，我们可以使用“1h”。这将只显示从当前时间往回的事件。

```py
stream, err := ch.Consume("events", "events_consumer", false, false, false, false, amqp.Table{
  "x-stream-offset": "1h",
 })
```

注意，在我们的代码中，我们使用了一个 for 循环，这导致我们的代码无限期地运行。

所有这些选项定义了一个 **起点**。如果我们继续读取流，新的消息也将出现。重要的是要记住，这仅作为起点。

### 在 Go 中使用 RabbitMQ Streams 插件

![Stream 插件与 Core 的工作方式相同，但使用新的二进制协议](img/f0662a0bb60a132a37eb7ca1f3f91a0c.png)

Stream 插件与 Core 的工作方式相同，但使用新的二进制协议

到目前为止，我们一直在使用 Streams Core，这是 Streams 能够在 RabbitMQ 上通过 AMQP 0.9.1 工作的原因。

为了充分利用 Stream，我们希望使用 Stream 插件使用的二进制协议。这将 **极大地提高性能**。

要做到这一点，我们需要为 RabbitMQ 激活 Stream 插件。它默认随 RabbitMQ 一起提供，但需要启用。

通过启用流插件，我们将能够使用优化的协议，并使用一些其他功能，例如超级流。完整列表可以在[文档](https://www.rabbitmq.com/stream-core-plugin-comparison.html)中找到。

我们需要打开另一个端口。流插件默认使用 **5552**。让我们删除旧的 RabbitMQ 实例，使用新端口重新启动它并启用流插件。我们还需要添加一个环境变量，这是 Stream 插件所要求的，它是暴露的主机设置。我们将以 localhost 暴露主机，此设置对于流与插件一起工作是必需的。

```py
docker container rm -f rabbitmq # Delete the container
# Run docker again, but add setting for rabbit mq stream
docker run -d --name rabbitmq -p 5552:5552 -p 5672:5672 -p 15672:15672 -e RABBITMQ_SERVER_ADDITIONAL_ERL_ARGS='-rabbitmq_stream advertised_host localhost -rabbit loopback_users "none"' rabbitmq:3.9-management

docker exec rabbitmq rabbitmq-plugins enable rabbitmq_stream # Enable Stream plugin
docker exec rabbitmq rabbitmq-plugins enable rabbitmq_stream_management # Enable UI to manage streams
```

如果你正在使用 RabbitMQ [管理界面](http://localhost:15672/)，你可以在新标签页中查看 Streams，它应该会自动出现

![流标签现在存在](img/4b5542e857f190f3a85b5aaf4c31a3ed.png)

现在流标签已经存在

现在，遗憾的是我们不能再继续使用默认的 AMQP 库。RabbitMQ 有一个单独的客户端来使用 Stream 插件。

让我们创建一个 `producer_plugin` 文件夹，使用 Stream 插件启动一个生产者。

```py
 go get -u github.com/rabbitmq/rabbitmq-stream-go-client
 mkdir producer_plugin
 cd &amp;&amp; producer_plugin
 touch main.go
```

我们将做与之前生产者相同的事情，连接到服务器，声明流和保留规则，并带有 correlationID 发送消息。

下一个库仅支持 INT64 大小，因此我将段设置为 1 MB，流长度设置为 2 MB，结果，我将消息数量增加到 6000，以便达到限制。

```py
package main

import (
 "github.com/google/uuid"
 "github.com/rabbitmq/rabbitmq-stream-go-client/pkg/amqp"
 "github.com/rabbitmq/rabbitmq-stream-go-client/pkg/stream"
)

const (
 EVENTSTREAM = "events"
)

type Event struct {
  Name string
}

func main() {
 // Connect to the server on localhost
 env, err := stream.NewEnvironment(
  stream.NewEnvironmentOptions().
   SetHost("localhost").
   SetPort(5552).
   SetUser("guest").
   SetPassword("guest"))
 if err != nil {
  panic(err)
 }

 // Declare the Stream, the segment size and max bytes
 err = env.DeclareStream(EVENTSTREAM,
  stream.NewStreamOptions().
   SetMaxSegmentSizeBytes(stream.ByteCapacity{}.MB(1)).
   SetMaxLengthBytes(stream.ByteCapacity{}.MB(2)))
 if err != nil {
  panic(err)
 }

 // Start a new Producer
 producerOptions := stream.NewProducerOptions()
 producerOptions.SetProducerName("producer")
 producer, err := env.NewProducer(EVENTSTREAM, producerOptions)
 if err != nil {
  panic(err)
 }
 // Publish 6001 messages
 for i := 0; i <= 6001; i++ {

  event := Event{
   Name: "test",
  }
  data, err := json.Marshal(event)
  if err != nil {
   panic(err)
  }
  message := amqp.NewMessage(data)

  // Set the CorrelationID
  props := &amp;amqp.MessageProperties{
   CorrelationID: uuid.NewString(),
  }
  message.Properties = props
  err = producer.Send(message)

  if err != nil {
   panic(err)
  }
 }

 producer.Close()
}
```

也可以 `BatchSend` 消息。它接受一个数组并发送它们。`amqp.NewMessage` 返回一个 `amqp.AMQP10` 结构体，该结构体实现了 `message.StreamMessage` 接口。如果你有多个消息要作为一批发送，你可以通过更改到这个片段来实现。

```py
 // message.StreamMessage is a Interface that amqp.AMQP10 implements
 var messages []message.StreamMessage
 for i := 0; i <= 6001; i++ {
  event := Event{
   Name: "test",
  }
  data, err := json.Marshal(event)
  if err != nil {
   panic(err)
  }
  message := amqp.NewMessage(data)

  // Set the CorrelationID
  props := &amp;amqp.MessageProperties{
   CorrelationID: uuid.NewString(),
  }
  message.Properties = props
  messages = append(messages, message)
 }
 // BatchSend allows us to send an array of messages
 if err = producer.BatchSend(messages); err != nil {
  panic(err)
 }
```

记住 Stream Core 是底层流实现。你可以以前同样的方式查看段文件。

```py
ls -alh /var/lib/rabbitmq/mnesia/rabbit@561eb6fe6c61/stream/__events_1704794983219464772/
total 542K
drwxr-xr-x 2 rabbitmq rabbitmq     6 Jan  9 10:17 .
drwxr-xr-x 3 rabbitmq rabbitmq     3 Jan  9 10:09 ..
-rw-r--r-- 1 rabbitmq rabbitmq  1.1K Jan  9 10:17 00000000000000000000.index
-rw-r--r-- 1 rabbitmq rabbitmq 1005K Jan  9 10:17 00000000000000000000.segment
-rw-r--r-- 1 rabbitmq rabbitmq   124 Jan  9 10:17 00000000000000012215.index
-rw-r--r-- 1 rabbitmq rabbitmq   66K Jan  9 10:17 00000000000000012215.segment
```

注意，如果你打印一个段文件，它们现在是二进制文件而不是纯文本。

### 在 Go 中消费 Streams 插件

在这一点上，我们可以开始使用插件消费 Stream。

这是个好时机来提到，由于我们在底层实现中使用 Stream Core。你可以再次运行`consumer/main.go`并看到你收到了新消息。

> 是的，流插件和流核心可以无缝一起使用

然而，我们希望使用插件 SDK 来利用所有花哨的额外功能。

再次强调，我们的消费者将执行与之前相同的事情，因此你可以查看差异。

让我们创建一个消费者，使用`first`接受来自流的全部消息。

```py
mkdir consumer_plugin
cd consumer_plugin
touch main.go
```

```py
package main

import (
 "fmt"
 "time"

 "github.com/rabbitmq/rabbitmq-stream-go-client/pkg/amqp"
 "github.com/rabbitmq/rabbitmq-stream-go-client/pkg/stream"
)

const (
 EVENTSTREAM = "events"
)

func main() {
 // Connect to the server on localhost
 env, err := stream.NewEnvironment(
  stream.NewEnvironmentOptions().
   SetHost("localhost").
   SetPort(5552).
   SetUser("guest").
   SetPassword("guest"))
 if err != nil {
  panic(err)
 }
 // Create a Consumer, here we can confiugre our Offset using SetOffset
 consumerOptions := stream.NewConsumerOptions().
  SetConsumerName("consumer_1").
  SetOffset(stream.OffsetSpecification{}.First())

  // Starting the Consumer this way, It will apply messageHandler on each new message
 consumer, err := env.NewConsumer(EVENTSTREAM, messageHandler, consumerOptions)
 if err != nil {
  panic(err)
 }
 // Sleep while we consume, in a regular app handle this as a regular goroutine with a context
 time.Sleep(5 * time.Second)
 consumer.Close()
}

// messageHandler is used to accept messages from the stream and apply business logic
func messageHandler(consumerContext stream.ConsumerContext, event *amqp.Message) {
 fmt.Printf("Event: %s n", event.Properties.CorrelationID)
 fmt.Printf("data: %v n", string(event.GetData()))
 // Unmarshal data into your struct here
}
```

如果你运行这个，你应该会看到所有消息都被打印出来。

要通过`偏移量`或`时间戳`等更改以接受，我们可以轻松修改传递给`SetOffset`函数的设置参数。

```py
 // Create a Consumer
 consumerOptions := stream.NewConsumerOptions().
  SetConsumerName("consumer_1").
  SetOffset(stream.OffsetSpecification{}.Offset(6000))
```

我认为这种方法比常规的 AMQP 0.9.1 客户端更好，因为它允许我们传递任何值。我更喜欢这种方法，因为它非常明确地说明了我们做了什么。

或者如果我们想抓取过去两小时的事件。

```py
 twoHoursAgo := time.Now().Add(2 * time.Hour)
 consumerOptions := stream.NewConsumerOptions().
  SetConsumerName("consumer_1").
  SetOffset(stream.OffsetSpecification{}.Timestamp(twoHoursAgo.Unix()))
```

尝试使用不同的偏移量进行实验，以熟悉它们。

### 子条目和压缩

![子条目是指我们在输出消息中添加多个消息](img/ca8c2ea1411eb56699cae339f806d6ce.png)

子条目是指我们在输出消息中添加多个消息的情况

到目前为止，我们知道如何发布和消费流。我想提到的一件事是子条目和压缩。

子条目是一种技术，它允许我们在发送消息之前等待一小批消息。每个子条目都得到输出网络帧中的一个“槽位”。这使我们能够大大提高吞吐量，因为我们大大减少了网络流量。它还使我们能够使用压缩进一步减少网络大小。

幸运的是，这一切都由生产者和 SDK 处理。我们所需做的只是设置消息挤压的数量和压缩方法。

```py
 // Publish 6001 messages
 //
 producerOptions := stream.NewProducerOptions()
 producerOptions.SetProducerName("producer")

 // Batch 100 events in the same Network Frame send, the SDK will handle everything else for us
 producerOptions.SetSubEntrySize(100)
 producerOptions.SetCompression(stream.Compression{}.Gzip())
```

如果你添加这些选项，你将启用 gzip 压缩并告诉 SDK 使用子条目。

子条目可以增加吞吐量，但也会引入一些延迟，因为我们引入了等待子条目填满的小延迟。在消费者执行 gzip 压缩和解压缩时也存在一些延迟。

要比较差异，让我们快速检查网络流量。

在将子条目添加到我的生产者之前，我将在记录 TCP 流量到端口 5552 的 Docker 接口时启动它。在启用子条目和压缩后，我将做同样的事情。

```py
 sudo tcpdump -i docker0 port 5552 -w rabbitmq.pcap 
 go run main.go
 // Add Subentry and Compression and rerun
 sudo tcpdump -i docker0 port 5552 -w rabbitmq_subentry.pcap
 go run main.go
```

当我们有两个包含网络流量的文件时，我们可以检查并查看差异。

你可以使用 tcpdump 的`-A -r`选项打印文件。

```py
tcpdump -A -r rabbitmq_subentry.pcap | more 

07:37:14.035200 IP blackbox.47416 > 172.17.0.2.5552: Flags [P.], seq 4914:7178, ack 473, win 501, options [nop,nop,TS val 632942913 ecr 455897866], length 2264
E.      ...@[[email protected]](/cdn-cgi/l/email-protection)$.....
%..A.,s
...................^...d..!4...............y?..O........S.Z-.$G....'.....:2..}#...n...|&amp;....n.T.....?..........#............UY..j..J..R .7.8A...................c.....c........z...E..
,....J..O.A...F.d..).[o...!.&amp;3KT>.."...{..#....Zw.........w..!.^.`..B...=.?....]..T..i...       ..vZ..A..T...S..
...q6.....J:.......} ..j.W.@>.{M..+~AK.5.!.6.*.}.(.o.=.l...R......Y..v..>.Za.x...p..G, .......tZ..4....Vp...m.....>.....zq<d.d&amp;..v.=.~.(=...A.#..Kq..,..(......0.......t..b     .h..<=.2............NR.....e..2.
_..,.8..DQ..{.........W&amp;.{@.^.!1?4.71.d..G..`./..s....cJ.=[..w.......Fg/b..'-.e...... .....kJ...u...   ..k........'.P...T*[[email protected]](/cdn-cgi/l/email-protection).>.........U;...S)......h+.M}_..8B.`....!6]....b...................:..}...l
..J...V.`......{.....hq.[.V..l87..l..}LE.X.......9..Tb.....S....o'.#W4.H&amp;.j...z.......<A!p...2......&amp;o......G..... ..,;.__.....b......f!..T?L.R#e..6...!.
.3...].y...t.RN...1e....+t...j............tL....;.&amp;,j[A^C`[[email protected]](/cdn-cgi/l/email-protection)~N...aEo<.......'$V.S.......?|.f.$^`[...!nG.RR.....-.....6.._.$fG-s..O./us..<AQ.H58..Sw...N6.QzC.~9...p
.?..u...........:.......D.....JC...........I...T.....i...
```

你可以看到那些有效载荷确实被压缩了。

尝试打印非压缩的 pcap 文件，你应该会看到我们的事件以纯文本形式。

```py
tcpdump -A -r rabbitmq.pcap | more

07:54:10.137870 IP blackbox.33676 > 172.17.0.2.5552: Flags [P.], seq 37640:60808, ack 700, win 501, options [nop,nop,TS val 633957144 ecr 456912097], length 23168
E.Z.q.@[[email protected]](/cdn-cgi/l/email-protection)...........
%.k..;....$]........d......v....Q.Ss....5....@@@@@.$15ffe726-808c-4e8c-a022-e62107ee48aa@@@@@C.Su..{"Name":"test"}......v....Q.Ss....5....@@@@@.$dd006d08-01bd-4c1e-821f-c102f870e67c@@@@@C.Su..{"Name":"test"}.
.....v....Q.Ss....5....@@@@@.$e9b37aa9-0feb-413d-b85c-9e9fb73872bd@@@@@C.Su..{"Name":"test"}......v....Q.Ss....5....@@@@@.$d98ca05c-45be-47ec-b981-9896d68788a4@@@@@C.Su..{"Name":"test"}......v....Q.Ss....5...
.@@@@@.$639e4b67-454e-4d27-b36b-26ba7e1a72a8@@@@@C.Su..{"Name":"test"}......v....Q.Ss....5....@@@@@.$b8b63a3b-02e5-4ff7-8512-edd7dc18183f@@@@@C.Su..{"Name":"test"}......v....Q.Ss....5....@@@@@.$c6431699-83a8-
4
```

要比较文件的总大小，我们可以计算所有长度包并查看差异。

```py
tcpdump -r rabbitmq_subbatch.pcap | grep 'length' | awk '{sum += $NF} END {print sum}'
140528
tcpdump -r rabbitmq.pcap | grep 'length' | awk '{sum += $NF} END {print sum}'
610655
```

哇！这真是个很大的差异，我们难道不应该总是这样做吗？

不，这很遗憾，它是有成本的。

执行子条目似乎破坏了去重功能按预期工作。

在 SDK 代码中，你可以查看这一点

```py
func (producer *Producer) assignPublishingID(message message.StreamMessage) int64 {
 sequence := message.GetPublishingId()
 // in case of sub entry the deduplication is disabled
 if !message.HasPublishingId() || producer.options.isSubEntriesBatching() {
  sequence = atomic.AddInt64(&amp;producer.sequence, 1)
 }
 return sequence
}
```

让我们来看看去重。

### 去重

这将是一个简短的章节，但很重要。

去重是 RabbitMQ 中内置的功能，用于避免重复发送相同的消息。注意我们如何可以无限期地重新运行我们的程序并重新发送相同的事件？ 

向消息添加序列号是一个好的实践，以避免事件在系统中重复发送。

做这件事很简单，因为只有两个要求。

+   生产者必须设置一个 ProducerName。

+   在发送之前，必须为消息分配一个发布 ID。

当我们调用时，我们已经设置了生产者名称。

```py
 producerOptions.SetProducerName("producer")
```

我们需要添加的是在消息上设置发布消息使用 `SetPublishingId`。这个 ID 应该是一个递增的 ID，代表我们消息的唯一标识符。

```py
 for i := 0; i <= 6001; i++ {

  event := Event{
   Name: "test",
  }
  data, err := json.Marshal(event)
  if err != nil {
   panic(err)
  }
  message := amqp.NewMessage(data)
  // Set a publishing ID to avoid dupelicate events being sent
  message.SetPublishingId(int64(i))
.....
```

需要记住的是，我们目前不能使用 **子条目** 和去重。

禁用子条目并重新运行程序，你应该会看到流中的事件在第一次运行后不会增加。这是因为 RabbitMQ 服务器正在识别发布 ID，并且不允许它再次发送。

### **结论与技巧**

很好，到目前为止，我们已经知道如何使用 Stream Core 和 Stream 插件。

记住 Stream 插件比 Stream Core 性能更好，但需要额外的步骤。

我强烈建议在构建真实世界的示例时，将 Payload 实体放在一个共享库中，这样发布者和消费者都可以导入和使用。这有助于保持负载的序列化和反序列化过程简洁。我 **强烈推荐使用** **Protobuf** 来定义你的事件，并通过 RabbitMQ 使用它们。这和我们的简单 Event 结构相同，但使用的是 Proto 生成的结构体。

在这个教程中，我们没有涵盖 **超级流**，这是因为它们还没有在 Go SDK 中实现。您可以在 [GitHub](https://github.com/rabbitmq/rabbitmq-stream-go-client/issues/149) 上跟踪进度。

> 超级流听起来是不是很酷？

在这个教程中，我们涵盖了

+   RabbitMQ 中有哪些流

+   Stream Core 与 Stream 插件对比

+   如何在 Go 中使用它们

+   子条目和压缩

+   去重

本教程中使用的所有代码都可以在我的 [GitHub](https://github.com/percybolmer/rabbitmqstreams-go) 上找到。

### 附录

使用的代码：[`github.com/percybolmer/rabbitmqstreams-go`](https://github.com/percybolmer/rabbitmqstreams-go)

流功能矩阵：[`www.rabbitmq.com/stream-core-plugin-comparison.html`](https://www.rabbitmq.com/stream-core-plugin-comparison.html)

RabbitMQCTL：[`www.rabbitmq.com/rabbitmqctl.8.html`](https://www.rabbitmq.com/rabbitmqctl.8.html)

RabbitMQ 消费：[`www.rabbitmq.com/streams.html#consuming`](https://www.rabbitmq.com/streams.html#consuming)

RabbitMQ 数据安全：[`www.rabbitmq.com/streams.html#data-safety`](https://www.rabbitmq.com/streams.html#data-safety)

SuperStreams: [`github.com/rabbitmq/rabbitmq-stream-go-client/issues/149`](https://github.com/rabbitmq/rabbitmq-stream-go-client/issues/149)
