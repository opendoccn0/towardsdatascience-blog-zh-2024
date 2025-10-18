# 批处理和流式处理去神秘化以实现统一

> 原文：[`towardsdatascience.com/batch-and-streaming-demystified-for-unification-dee0b48f921d`](https://towardsdatascience.com/batch-and-streaming-demystified-for-unification-dee0b48f921d)

## 目录

· 原理 · 阻塞和有状态算子 · 流式处理就是批处理，批处理就是流式处理？ · 数据窗口 · 事件时间和处理时间 · 一次精确语义 · 扩展到企业级

大部分关于批处理**与**流式处理的讨论都集中在它们的高级差异上。然而，如果我们深入挖掘，真正的区别会更加微妙。通过仔细检查这两种数据处理方法的基本原理，我们可以认识到它们的相似之处。实际上，它们有如此多的共同点，以至于我们可以很大程度上抽象出技术差异。

这意味着虽然应用程序开发者仍然需要选择他们的用例更适合流式处理还是批处理风格，但他们不应再过多地考虑不同的技术实现。这将极大地简化他们对实现业务逻辑的主要关注。

让我们探讨在极低延迟需求下流式处理的基本原理，并将其与更熟悉的批处理进行比较，后者适用于对延迟容忍度更高的需求。我将使用所有类 Unix 系统上可用的工具和简单的 Python 程序来阐述这些原理。这将使您能够通过实际操作这些概念来更好地理解它们的共性，为什么统一批处理和流式处理如此有益，以及如何实现。最后，我将介绍一些流行的系统，这些系统可以将这些概念扩展到企业级。

## 原理

流式处理的核心概念是尽可能快地消费从生产者那里可用的新数据。

![批处理和流式处理 - 作者图片](img/cc2cf0037b5ae05e0a90f5d9ba78dd64.png)

批处理和流式处理 - 作者图片

为了实现这种低延迟处理，流式处理通常从流输入读取数据，该输入就像一个 FIFO（先进先出）管道。当生产者写入数据时，这个管道会持续供应数据。

流 1 和流 2 等程序的数据转换逻辑可以在数据可用时立即应用，输出立即写入另一个流输入/输出。因此，数据流直接通过程序链，所有程序都并发运行。

生产和消费者之间进行基本协调是必要的，以启用这种处理方式。如果生产者写入数据的速度超过消费者读取的速度，操作系统将阻塞生产者。相反，如果消费者读取的速度超过生产者提供数据的能力，消费者将被阻塞。在这种情况下，“阻塞”意味着进程被动等待，不消耗计算资源，直到操作系统发出继续的信号。应用程序对此协调一无所知，因为操作系统完全处理它。

另一方面，批处理涉及定期处理有界数据集或生产者已完全写入的文件。批处理过程从这些文件中读取数据，应用转换逻辑，并将结果写入另一个数据文件。程序批 2 无法在批 1 完成之前启动。

直观地说，两种处理方式的转换逻辑可以类似实现。确实，当抽象出从有界数据文件读取和从无界数据流读取之间的差异时，业务逻辑可以是**相同的**。

### 说明性示例

为了说明这个有价值的见解，考虑一个简单的例子。我们有一个在类 Unix 系统上运行的 Python 程序，名为 `simple.py`。该程序从标准输入读取数字，如果这些数字小于 10，则将它们乘以 100，并将结果作为浮点数写入标准输出。无效的数字会被过滤掉，并发送到一个单独的错误流。

```py
# simple.py
import sys

def process_numbers():
    for line in sys.stdin:
        try:
            number = float(line.strip())
            if number < 10:
                number *= 100
            print(number)
        except ValueError:
            # if the source does not contain a valid number, ignore it
            print("Invalid input:", line.strip(), file=sys.stderr)

if __name__ == "__main__":
    process_numbers()
```

由于类 Unix 系统优雅地将文件抽象为持久化的字节流，我们可以无论从文件读取还是流式输入都使用相同的逻辑。数据文件始终可以被重定向或流式传输到标准输入管道，或者从标准输出管道再次流式传输到文件：

```py
#!/bin/bash
#batch.sh
# create input.txt, read it with simple.py and
# write result to output.txt, sort the output.txt
# numerically and finally create sorted-output.txt.
# Invalid numbers will be printed to the console

# remember to make your scripts executable with 
# chmod +x before you can directly execute them 
# from the shell like so „./batch.sh" 
cat - > input.txt
python simple.py < input.txt > output.txt
sort -n output.txt > sorted-output.txt
```

我们刚刚设置了一个包含三个步骤的批处理过程。首先，`cat` 程序模拟了一个交互式源系统，您可以通过控制台输入数字，按 ENTER 键通过新行分隔它们。按 CTRL+D 结束输入并创建文件 `input.txt`。接下来，`input.txt` 中的数据被重定向为 `simple.py` 的标准输入，该程序应用业务逻辑并将结果写入 `output.txt`。最后，`sort` 程序对 `output.txt` 中的数据进行排序，并将排序后的结果写入 `sorted-output.txt`。

在这样的流处理设置中，可以重复使用完全相同的程序：

```py
#!/bin/bash
#stream.sh
cat input.txt | python simple.py | sort -n > sorted-output.txt
```

```py
#!/bin/bash
# Data can also be streamed from the console using '-' as input file
cat - | python simple.py | sort -n > sorted-output.txt
```

在这个流式设置中，不会创建任何临时文件。相反，`cat` 的数据直接流式传输到 `simple.py`，然后通过 `sort`，最后重定向到 `sorted-output.txt`。`cat` 产生的每个数字都直接通过程序链。

## 阻塞和有状态的操作符

您可以使用以下命令在第二个终端中监控 `sorted-output.txt`，以连续显示文件的尾部，无限期地等待新内容的添加。要停止程序，请按 CTRL+C：

```py
tail -f sorted-output.txt
```

在流式设置中，鉴于过程的流式特性，你可能会期望在按下 ENTER 键后立即在`sorted-output.txt`中看到数字。然而，直到你使用 CTRL+D 结束流，`tail`命令不会显示任何内容。

为什么会这样？

在流式链中，`cat`和`simple.py`可以持续处理数据。然而，`sort`是一个特殊情况，因为它充当阻塞操作符。它需要一个有界的数据集来产生正确的结果，因为它需要知道整个内容才能正确排序。因此，`sort`在产生有意义的输出之前需要一个明确的数据开始和结束。

阻塞操作符需要保持状态，并且只有在达到流的末尾时才输出数据。为了验证数据是否被正确地流式传输，你可以移除`sort`步骤，让`simple.py`直接写入`sorted-output.txt`。虽然这将导致未排序的数据，但输出将在你在控制台中按下 ENTER 键后立即出现。使用以下脚本：

```py
#!/bin/bash
#stream-nonblocking.sh
cat - | python simple.py > sorted-output.txt
```

排序不是唯一的阻塞操作符；具有分组和集合操作符（如交集和差集）的聚合操作符也表现出这种行为。这些操作符需要等待直到流的末尾才能产生完整和正确的结果。然而，聚合或集合操作符可以提供有意义的中间结果，随着新数据元素的提供，它们可以逐步更新。

`sort`操作符的独特之处在于，它需要在产生有意义的输出之前知道整个数据集。对数据集的部分了解会导致需要不断修订和重构的初步排序。因此，对于排序，没有实际有用的方法来显示增量中间结果，因为每个新的数据元素都可能完全改变之前的顺序。这使得任何中间状态不仅临时，而且可能具有误导性和不可用。

排序操作符在处理无限数据流时面临一个有趣的挑战。如果流永远不会结束，它们将无限期地阻塞，这对于具有无限数据的流式处理过程来说并不实用。

如果你想观察这种行为，可以将一个非常大的文件输入到`sort`程序中，以模拟一个无限的数据流。`sort`程序将一直处理，直到它积累了足够的数据来耗尽可用的内存（RAM）和用于交换内存的临时磁盘空间。

在实践中，`sort`程序将基于它积累到的资源耗尽点之前的数据输出一个“排序窗口”。在这种情况下，它确实会产生未排序的数据——而且它甚至不会警告你这一点。

因此，为了使阻塞操作符实用，我们使用“数据窗口”，这是无限数据流的有界部分。这本质上就是批量处理在将无限流划分为可管理的、有界的数据文件时所实现的内容。每个文件代表一个窗口，阻塞操作符（如排序和聚合）可以在其上有效地操作。

## 流处理和批处理是否可以看作是互补的方法？

从逻辑角度来看，一个持续循环一系列数据文件的批处理过程在功能上等同于一个连续流过程，其中窗口由这些数据文件的边界定义。这意味着批处理可以看作是流处理的一个特定子集。因此，业务逻辑可以独立于它是否应用于有界数据文件或无界数据流来实现。

关键例外是`sort`操作符，它允许在处理大小在开始前已知的有界数据时进行特定的优化。这些优化对于无限数据流来说根本不可行。

因此，为了进一步挑战流处理与批处理在本质上不同的错误观念，让我们探讨如何修改我们的批处理过程，使其更像流处理器。

我们定义了流处理的核心概念，即数据一旦可用就立即处理，目标是实现非常低的延迟以产生即时结果。显然，在将数据写入文件之前，需要收集长时间数据集的批处理过程不符合这一要求。

但如果我们只收集数据一段时间，然后将其写入数据文件，然后更频繁地处理这些较小的文件，我们就更接近流系统的近实时处理目标。

通过进一步缩短时间间隔，我们创建了一种被称为微批处理流处理器的系统。该系统使用非常短的时间间隔进行批处理，有效地像流处理器一样运行，具有足够低的延迟，适用于大多数用例。流行的 Apache Spark 处理引擎实现了这种流处理风格。

以下示例说明了我们如何将初始批处理过程转换为微批处理流过程。我们使用`split`实用程序模拟在数据写入之前非常短的时间间隔，每次在控制台输入两行新数据时，它都会创建一个新文件（`-l 2`选项）。

请记住，`sort`是一个阻塞操作符，需要等待流的结束才能产生有意义的输出。为了显示有意义的中间状态，我们使用`uniq`程序在批处理处理流的同时打印出观察到的唯一数字——当然，这种实现方式肯定是不高效的，但足以说明原理。

启动微批处理过程在后台运行，等待您的输入，一旦您使用`cat-parts.sh`记录两个更多数字，输入将立即写入文件。输入字符串 EOF 并按回车键，然后按 CTRL+D 停止`cat-parts.sh`和后台`micro-batch.sh`进程。

```py
#!/bin/bash
#cat-parts.sh
# instead of using cat we use split to
# continuously write your input in max 2 rows simulating smaller batches
split -l 2 - input_
```

```py
#!/bin/bash
#micro-batch.sh 
# start it with "./micro-batch.sh &amp;" to constantly run 
# in the background waiting for new files to arrive

# start tidy 
rm -f processed-* input_* output.txt

# process any data file "input_*"
keep_running=1
while [ $keep_running == 1 ]
do
  # Loop over all "input_*" files in current directory
  for file in input_*
  do
    if [ -f "$file" ]; then
      grep "^EOF" $file
      keep_running=$?
      if [ $keep_running == 0 ]; then
        mv "$file" "processed-$file"
        break
      fi

      if [ $(wc -l $file | awk '{print $1}') == 2 ]; then
        extension="${file##*_}"

        python simple.py < "$file" >> output.txt

        echo "UNIQUE NUMBERS SO FAR============="
        sort -n output.txt | uniq
        echo "=================================="
        mv "$file" "processed-$file"
      fi
    fi
  done
  sleep 1 # wait a second before next loop 
done

# finally sort over the complete input
sort -n output.txt > sorted-output.txt
```

在不需要非常低延迟的场景中，您也可以使用可用的流处理器以批量方式处理数据文件，而不是持续处理无休止的流。这种方法允许进行仅适用于有界数据集的排序优化。另一个流行的流处理引擎 Apache Flink 实现了这种方法以支持批处理方式。

我可能会引起开源流式处理项目背后那些有才华的开发者的强烈反应，但从实际的角度来看，对于大多数数据工程用例来说，这两种方法之间通常没有显著差异。它们之间的选择通常只与具有严格延迟要求的特定场景有关。

## 数据窗口

既然我们已经阐明了流式处理和批处理之间的技术差异通常可以被抽象化，那么让我们更深入地看看数据窗口是如何定义的，以便适用于这两种数据处理方式。

我们将窗口定义为无限数据流的有界部分。在批处理中，我们通常将无限数据流分割成具有特定窗口大小的数据文件，例如一天的数据。然而，这个批处理窗口主要有助于管理处理无限流子的复杂性。转换逻辑通常需要与更细粒度和不同边界的窗口一起工作，这些窗口通常超出数据文件的边界。

因此，我们需要独立于是否使用批处理或流处理来定义窗口，并且完全独立于文件边界。由于 SQL 是一种描述性转换语言，它抽象了数据处理的细节，让我们探索 SQL 如何支持定义逻辑数据窗口。

```py
SELECT {window_func} OVER (PARTITION BY {partition_key} ORDER BY {order_key})
FROM table1
```

在这个 SQL 语句中，`window_func`（例如 `AVG` 或 `SUM`）是在由 `partition_key` 和 `order_key` 定义的窗口数据上计算的。`partition_key` 和 `order_key` 可以是来自 `table1` 的任何属性。

让我们通过一个简单的示例表 `product` 来展示其功能：

```py
+------------+-------------+-----+
|PRODUCT_NAME|PRODUCT_CLASS|PRICE|
+------------+-------------+-----+
|Laptop      |Electronics  |1200 |
|Smartphone  |Electronics  |800  |
|Desk        |Furniture    |300  |
|Chair       |Furniture    |150  |
+------------+-------------+-----+
```

为了为每个 `product_class` 添加 `class_total` 价格，可以按 `product_name` 排序的 `running_total` 或跨所有产品的 `grand_total`：

```py
select p.*,
   sum(price) over (partition by product_class) as class_total,
   sum(price) over (partition by product_class order by product_name) as running_total,
   sum(price) over () as grand_total
from product p
---
+------------+-------------+-----+-----------+-------------+-----------+
|PRODUCT_NAME|PRODUCT_CLASS|PRICE|class_total|running_total|grand_total|
+------------+-------------+-----+-----------+-------------+-----------+
|Laptop      |Electronics  |1200 |2000       |1200         |2450       |
|Smartphone  |Electronics  |800  |2000       |2000         |2450       |
|Chair       |Furniture    |150  |450        |150          |2450       |
|Desk        |Furniture    |300  |450        |450          |2450       |
+------------+-------------+-----+-----------+-------------+-----------+
```

在不深入探讨窗口框架的细节之前，窗口框架提供了更多用于定义计算窗口的功能，原则应该是清晰的——有关更多信息，例如参考[PostgreSQL 关于窗口函数的文档](https://www.postgresql.org/docs/current/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS)。这些定义窗口的灵活可能性允许您的应用程序根据您的数据计算广泛的变化，完全独立于底层数据处理方式。

尤其对于流处理来说，基于时间间隔的灵活计算非常重要。SQL 支持定义围绕时间属性的范围，如下所示：

```py
sum(price) over (partition by product_class
                 order by event_time
                 range between '1 day' preceding and '2 days' following)
   as sliding_price
from product
```

然而，在流处理中，我们经常需要定义滑动或跳跃窗口，这些窗口无法使用这种 SQL 语法来定义。例如，Apache Spark 支持以下函数来定义更加灵活的窗口：

```py
def window(timeColumn: org.apache.spark.sql.Column,
           windowDuration: String,
           slideDuration: String,
           startTime: String)

# Example calls

# Nonoverlapping or tumbling windows with just the windowDuration
# it results in time intervals like: 10:00-10:05, 10:05-10:10, 10:10-10:15
window( col("event_time"), "5 minutes" )

# Overlapping or sliding windows with slideDuration
# produces windows of 5 minutes size, every minute
# it results in time intervals like: 10:00-10:05, 10:01-10:06, 10:02-10:07
window( col("event_time"), "5 minutes", "1 minute" )

# This sliding window is identical to the above tumbling window
window( col("event_time"), "5 minutes", "5 minutes" )

# This is a window with 2 minutes offset at the start
# it results in time intervals like: 10:02-10:07, 10:03-10:08, 10:04-10:09
windows( col("event_time"), "5 minutes", "1 minute", "2 minutes" )
```

实际上，几乎所有处理引擎，无论是在数据库中还是作为流处理器，都提供这些复杂的窗口定义功能，或者至少提供了其中的一部分——许多通过支持将 SQL 语句应用于流来实现。

## 事件时间与处理时间

当处理无限的数据流时，理解如何处理时间是至关重要的。在任何数据处理系统中，通常有两个关键的时间域需要考虑：

+   ***事件时间***是事件在现实中实际发生的时间。

+   ***处理时间***是事件在系统中被观察的时间。这可以进一步区分成*源处理时间*，即事件最初被观察的时间，以及随数据在企业流程链中流动的*下游处理时间*。

在一个理想的实时流处理场景中，事件时间和处理时间应该是相同的，事件会在发生时立即被处理。然而，在现实中，事件时间和处理时间之间往往存在显著的偏差，即使我们希望整个系统接近实时流。在批处理系统中，处理时间滞后至少等于批处理开始前的批处理周期持续时间。随着批处理的进行，这个滞后会减少，使处理时间更接近事件时间，直到批处理完成并再次等待下一个周期。

![处理时间与事件时间 – 图像由作者提供](img/d8feea9d6f9f5cf50ecae5e7d174e625.png)

处理时间与事件时间 – 图像由作者提供

通过在业务逻辑中一致地使用事件时间，我们可以避免许多正确性问题。不幸的是，许多早期的流处理系统没有做出这种区分，导致了一个误解，即流处理系统比看似准确的批处理系统可靠性更低。这一挑战甚至导致了 Lambda 架构的发展，该架构旨在结合独立的批处理和流处理设置。它增加了一个被认为不太可靠的流路径，以在具有更高可靠性的批处理路径基础上满足低延迟需求。

然而，即使批处理系统也可能无法正确计算事件时间窗口，如果相关事件在从源系统提取批快照之后到达。如果我们仅基于批处理窗口中的数据进行计算，那么晚到的事件将被忽略，导致结果不准确。

在我们定义时间窗口或决定发布截至当前报告日期累积的信息时，必须立即解决拖尾事件的问题。由于事件时间和处理时间之间的偏差可能很大，我们需要一个函数来设置一个水印（时间点），以决定何时窗口应被视为完成。

关键的启示是，实现准确的结果并不取决于处理风格——无论是批量还是流式——而是取决于可靠的数据处理以及在我们业务应用中正确应用事件时间和处理时间。

## 一次性语义

无论使用哪种处理风格，我们都需要确保我们数据系统的可靠性。还有一个技术问题，许多数据处理系统没有正确实现，但可以通过健壮的一次性语义来解决。

很明显，在处理管道中任何数据丢失的风险都是不可接受的。因此，许多系统实现了至少一次保证，确保没有单个数据元素丢失并且至少被处理一次。但这并不能防止另一个可能导致相同数据元素重复处理的问题。如果一个数据处理程序由于任何原因失败，重新启动并意外重新执行已处理的数据元素，我们将产生错误的结果。这些看似微小的技术问题很快就会在您的数据系统中积累成重大的质量问题，这是不可接受的。

因此，可靠的数据处理系统需要保证任何数据元素只被精确地处理一次（或者更好是有效一次），即使在系统由于硬件故障或任何其他软件相关错误而崩溃的情况下。

不幸的是，操作系统提供的方便的管道抽象并不能帮助提供这样的保证。如果一个进程将数据写入管道，并且消费者或生产者由于某种原因崩溃或失败，数据可能保持在不一致的状态。如果发生错误，消费者可能只读取了部分数据。对于写入文件也是如此——如果批处理过程未能将转换后的源数据完全写入目标文件，数据可能处于不一致的状态。

在没有提供重要一次性保证的总体系统的流式设置中，因此涉及流程的每个程序都必须实现相应的错误处理。虽然这是可能的，但它将大量技术工作转移到应用程序上。因此，数据工程应向操作系统提供的基本流式功能提供缺失的一次性语义。这正是专业流式引擎在其扩展能力之上的提供。

即使看似更简单的文件批处理风格也不自带精确一次的保证。这取决于批处理程序是使用事务（数据库中的 ACID）还是实现幂等过程，该过程始终产生相同的输出，无论它们被启动多少次以及何时启动。尽管设计幂等过程是最佳实践，但我不得不修复许多因缺少精确一次保证而出现不一致问题的批处理系统。

## 扩展到企业级

我们分析得出，数据工程可以提供可靠的数据系统，提供两种处理风格——批处理以及流处理——而无需应用程序开发者对技术细节进行推理。

我们还看到，操作系统提供的基本抽象简化了我们的流式实现，但并不提供在处理企业级大量数据时所需的重要精确一次保证。

为了简化应用程序开发者的工作，我们还可以做得更好，那就是使实现的逻辑能够扩展，而无需更改业务逻辑本身。

### 单个系统的垂直扩展

在单个系统的层面上，扩展可以主要由操作系统本身通过将文件抽象为可重定向的字节流管道来处理。即使流式应用程序也可以使用多个管道，如果标准管道（输入、输出和错误）由命名管道补充的话。这些管道在文件系统中以名称存在，就像文件一样，但它们在生产和消费者之间具有完整的协调逻辑支持，就像流式管道一样。

通常情况下，在尝试使用集群解决方案进行横向扩展之前，建议将单个系统垂直扩展到极限。只要单个系统能够处理数据量，那么基于操作系统的已知抽象进行工作就简单得多。今天单个系统中的计算能力实际上使得处理真正大量的数据成为可能。我知道许多项目因为客户简单地将其定义为标准，所以使用了复杂的集群配置。在大多数情况下，他们本应该建议使用一台更强大的单台计算机。

流行的高效流式处理引擎 Apache Spark 和 Apache Flink 都提供了复杂的窗口功能以及精确一次的保证，以增强容错能力。它们也可以在单个系统上以本地模式启动，并且可以完美地垂直扩展，无需复杂的集群设置。

它们两者都提供了用于批处理和流式的统一 API，以便我们可以以处理无关的风格实现。使用 Apache Beam 编程模型，我们甚至有一个整体统一的 API，可以抽象出配置的具体处理引擎。通过使用 Beam，Spark、Flink 和其他处理引擎可以透明地配置为所谓的“运行器”，从而实现更解耦和灵活的架构。

然而，尽管这些解决方案质量上乘，但不幸的是，它们与周围的类 Unix 系统集成得相对较差。实际上，没有简单直接的方法来消费我们已识别为主操作系统抽象的数据管道的标准输入/输出数据。我们可以通过将标准输入流式传输到本地套接字并从本地套接字读取来绕过这个限制，但 Spark 会通过以下消息警告你：

```py
WARN TextSocketSourceProvider: The socket source should not be used for production applications! It does not support recovery.
```

这就是 Spark 通知你的方式，表明此模式不会支持一次精确保证，因此应避免在生产环境中使用。尽管如此，我们仍将使用它来展示概念，并将输出到控制台以查看 Spark Streaming 的实际操作。作为标准输入/输出和套接字在企业级上的替代品，我们稍后将看到 Apache Kafka 或 Pulsar 可以用于水平扩展，并在单系统上提供更容错的处理。

我们可以使用 netcat（nc）工具将数据流重定向到本地网络套接字 9999，以便 Spark 消费——除了标准输入‘-’外，任何大型数据文件也可以使用：

```py
# Start your "source system" for interactive input of numbers
# and stream them directly to the local socket 9999
cat - | netcat -l -c -p 9999
```

以下 Python 程序`spark-stdin.py`以批处理或流式模式启动 Spark，从文件输入.txt 或从本地套接字 9999 读取，消费你在另一个终端中输入的数字。

```py
#spark-stdin.py
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, expr, when, window
import sys

def init_spark():
    # same logic for batch and streaming 
    spark = (SparkSession.builder 
        .appName("ReadFromStdinAndWriteToConsole")
        .getOrCreate())

    spark.sparkContext.setLogLevel("ERROR")
    return spark

def read_data_stream(spark):
    nums = (spark.readStream
        .format("socket")
        .option("host", "localhost")
        .option("port", 9999)
        .load())
    return nums

def read_data_batch(spark):
    nums = (spark.read
        .format("text")
        .load("input.txt"))
    return nums

def process_data(nums):
    result_df = (nums.withColumn("num", when(col("value").rlike("^[+-]?([0-9]*[.])?[0-9]+$"), col("value").cast("float"))
                                        .otherwise(None))
                    .filter(col("num").isNotNull())
                    .withColumn("res", expr("case when num < 10.0 then num * 100 else num end"))
                    .selectExpr("res", "current_timestamp() as event_time"))
    return result_df

def write_data_stream(df):
    query = (df.withWatermark("event_time", "10 seconds")
        .groupBy("res").count()
        .writeStream.outputMode("update")
        .option("truncate", "false")
        .format("console").start())
    query.awaitTermination()

def write_data_batch(df):
    # remember that Spark writes into directories. The actual file will be found in the directory
    (df.sort("res")
       .coalesce(1)
       .write
       .format("csv")
       .mode("overwrite")
       .save("sorted-output.txt"))

if __name__ == "__main__":
    if len(sys.argv) != 2 or sys.argv[1] not in ["STREAM", "BATCH"]:
        print(f"Usage: python {sys.argv[0]} [STREAM|BATCH]")
        sys.exit(1)

    mode = sys.argv[1]
    if mode == "STREAM":
        read_data = read_data_stream
        write_data = write_data_stream
    else:
        read_data = read_data_batch
        write_data = write_data_batch

    df = process_data(read_data(init_spark()))
    write_data(df)
```

使用`spark-submit`以本地模式启动你的 Spark 流式作业——`local[*]`表示使用系统中可用的所有 CPU：

```py
spark-submit --master local[*] spark-stdin.py STREAM
```

由于各自的批处理过程可以直接从数据文件中读取，我们使用不同的 spark 函数进行读取和写入（`read_data*` 和 `write_data*`），但包括最终排序在内的数据转换逻辑是相同的。只需将参数设置为“BATCH”而不是“STREAM”，即可将其用作批处理过程。

为了节省大规模处理引擎的更复杂设置，我们的动态数据工程世界实际上创建了一个新的进程内系统，称为[DuckDB](https://duckdb.org)，该系统目前在社区中获得了关注。DuckDB 被设计为一个具有数据库功能的分析处理引擎，包括直接集成到标准管道和非常简单的设置。它可以有效地使用所有可用资源，因此在单系统上的批处理中可以完美扩展。

然而，该系统还没有稳定的流式模式。但我们可以使用我们自行设计的微批处理设置来将其用作流式系统的示例。我们需要在生产设置中实现恰好一次的容错保证，这当然不是一项容易的任务。但由于 DuckDB 的开发非常活跃，并且系统的[内存管理](https://duckdb.org/2024/07/09/memory-management.html)完美地满足了流式系统的需求，让我们期待不久的将来能提供更多的流式支持。

只是为了展示使用 DuckDB 作为处理引擎来替换我们示例微批处理设置中的`simple.py, sort, uniq`的想法：

```py
#!/bin/bash
#micro-batch-duckdb.sh 
# start it with "./micro-batch-duckdb.sh &amp;" to constantly run 
# in the background waiting for new files to arrive

# start tidy 
rm -f processed-* input_* output_* output.txt

# process any data file "input_*"
keep_running=1
while [ $keep_running == 1 ]
do
  # Loop over all "input_*" files in current directory
  for file in input_*
  do
    if [ -f "$file" ]; then
      grep "^EOF" $file
      keep_running=$?
      if [ $keep_running == 0 ]; then
        mv "$file" "processed-$file"
        break
      fi

      if [ $(wc -l $file | awk '{print $1}') == 2 ]; then
        extension="${file##*_}"

        # replace python simple.py
        duckdb -noheader -csv -cmd "SET enable_progress_bar=False;" -c 
           "select case when num < 10.0 then num * 100 else num end as num2 
            from read_csv('$file', header=False, columns={'num': 'FLOAT'},
                         auto_detect=False, ignore_errors=True, store_rejects=True);
            select 'Invalid input:'; select csv_line, error_message from reject_errors;" | 
            split -p '"Invalid input:"' - output_
        cat output_aa >> output.txt
        cat output_ab

        echo "UNIQUE NUMBERS SO FAR============="
        duckdb -noheader -csv -cmd "SET enable_progress_bar=False;" -c 
           "select distinct num 
            from read_csv('output.txt', header=False, columns={'num': 'FLOAT'},
                         auto_detect=False, ignore_errors=True, store_rejects=True)
            order by 1;"
        echo "=================================="
        mv "$file" "processed-$file"
      fi
    fi
  done
  sleep 1 # wait a second before next loop 
done

# finally sort over the complete input
duckdb -noheader -csv -cmd "SET enable_progress_bar=False;" -c 
   "from read_csv('output.txt', header=False, columns={'num': 'FLOAT'},
                 auto_detect=False, ignore_errors=True, store_rejects=True)
    order by 1;" > sorted-output.txt
```

### 集群横向扩展

如果数据量已经增长到无法在单个系统上处理，我们可以通过集群进行横向扩展。如果进一步扩展到云端，我们实际上在处理数据量方面几乎没有限制。然而，正如单系统章节中提到的，这需要额外的设置和维护工作。如果你的公司完全使用云基础设施，或者允许与本地系统混合使用，你可能会通过使用供应商提供的预配置的 IaaS/PaaS/DPaaS 解决方案来简化设置/维护工作。

我们认识到流行的统一处理引擎 Apache Spark 和 Flink 可以在单个系统上以本地模式运行。但也可以配置这些系统在非常大的集群设置中运行，而且无需重新编写任何应用程序。然而，在本地系统上提供标准输入/输出的数据管道存在问题。我们在企业级上没有直接替代这些管道的解决方案，这些解决方案可以透明地集成到 Kubernetes 或 Hadoop/YARN 等集群系统中。

对于批处理，众所周知，Hadoop/HDFS 提供了与单个系统上可用的文件系统最接近的替代品。如果你使用了 Beam、Spark 和/或 Flink，你不需要更改代码，只需以系统无关的方式配置你的文件路径即可。

对于流式管道，Apache Kafka 和最近也出现了 Apache Pulsar，它们已成为基本的基于日志的消息代理系统，可以作为集群节点之间使用的类 Unix 管道的直接替代品。它们还提供了我们通过管道识别的缺失的容错功能。不幸的是，这个功能并没有紧密集成到操作系统中。无法使用 Kafka 管道（或称为主题）作为分布式文件系统如 HDFS 的透明抽象。

但由于许多流式系统都有 Kafka 的接口（Spark 和 Flink 都有），替换代码的特定部分相当容易。对于我们的示例`spark-stdin.py`，我们只需更改`read_data_stream`函数，假设一个 Kafka 系统（这里在`localhost:9092`）正在运行：

```py
def read_data_stream(spark):
    nums = (spark.readStream
        .format("kafka")
        .option("kafka.bootstrap.servers", "localhost:9092")
        .option("subscribe", "stdin")
        .load()
        )
    return nums
```

这也将是单系统流式传输的首选操作模式，因为我们已经看到内置的类 Unix 管道和套接字并不提供任何容错能力。我们可以改用 Apache Kafka 或 Pulsar 来获取能够良好扩展且也支持在 Apache Spark 等流式引擎中实现的恰好一次语义的管道。

当在集群设置中使用时，通过水平扩展来充分利用这些系统的全部潜力，从而提供扩展的容错性和改进的网络效率。

要将业务应用从单系统扩展到分布式集群配置，我们只需更改`kafka.bootstrap.servers`选项。当然，管理一个水平扩展的集群要复杂得多，需要配置安全性、进一步分区主题、监控、高可用性、网络和延迟考虑等因素，仅举几例。

但如果你以与处理风格无关的方式设计了你的应用程序，你就不必在业务逻辑中做任何更改，两种处理风格仍然可以结合使用，以允许在企业级上实现真正的统一数据处理。

* * *

我们已经覆盖了很多内容，希望这有助于看到端到端的可能性以及结合批处理和流处理的好处。

类 Unix 系统在抽象文件和管道之间的差异方面做得很好，从而允许以与处理风格无关的方式实现业务逻辑。当我们将系统扩展到企业级并添加恰好一次语义以进一步提高系统的容错性和可靠性时，我们应该保留这种简化抽象。

这种设置也是我三部曲“数据网格中的挑战与解决方案”中描述的适应数据网格的数据基础设施的完美架构匹配。这种数据基础设施需要水平扩展，同时抽象数据是作为批处理还是以流式方式处理。这极大地简化了应用程序使数据对公众可用的任务，然后可以完全透明地用于消费者对低或更高容忍延迟的需求。

> [**数据网格中的挑战与解决方案**](https://medium.com/@bernd.wessely/list/82e8aac2d1ef)

* * *

如果你觉得这个信息有用，请考虑点赞。我将非常乐意收到你的反馈，包括你的观点和问题。
