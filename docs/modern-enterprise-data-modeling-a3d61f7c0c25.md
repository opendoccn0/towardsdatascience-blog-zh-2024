# 现代企业数据建模

> 原文：[`towardsdatascience.com/modern-enterprise-data-modeling-a3d61f7c0c25`](https://towardsdatascience.com/modern-enterprise-data-modeling-a3d61f7c0c25)

我已经参与数据建模超过 30 年，创建了各种数据模型（3NF、维度、集成（锚点、数据仓库）、图等），主要用于分析系统。然而，其中许多也逐渐变得过时或不再使用。有时感觉就像不幸的西西弗斯，不断地把巨石推上山，最终意识到又白费力气了。

很长一段时间，我坚信必须有可能为一家公司集中建模一个共同和完整的业务视图。毕竟，长期参与建模过程的企业人士知道公司的情况，对吧？好吧，公司越小，我越接近目标。但说到底，每个模型最终都只是一个近似——一个试图反映不断变化现实的静态视图。

即使创建这样一个模型非常费力，但我们没有它绝对无法成功。现代数据驱动型企业基于从数据中获取价值的核心理念。然而，事实是数据本身并没有价值。我们需要在不同的商业环境中使用、结合、整合和应用数据，最终从中获取价值。

但如果没有真正理解数据中的信息和业务背景，坦白说，我们无法从中获取任何东西。我们可以尝试在写入时创建数据结构，也可以在读取时推导它。无论哪种方式，只有有了清晰的架构和关于事物及其之间已知关系的详细描述，我们才能应用智能并推导出未知的事物。没有结构，我们就会陷入[非结构化数据湖的数据沼泽](https://www.kdnuggets.com/a-data-lake-you-call-it-it-a-data-swamp)。

## 从数据到信息

给定任何主题的非结构化文本，在我们完全阅读文本之前，我们不会理解其内容。在阅读的过程中，我们正在创建一个关于文本中隐藏信息的心理模型。对于较长的文本，我们很可能还会做笔记，实际上是将部分心理模型持久化到纸上。

如果机器学习模型阅读文本，也会发生类似的情况。让我们以大型语言模型（LLM）为例，因为目前对它们的兴趣正在激增。LLM 在完全扫描文本之前几乎不理解任何内容——暂时忽略这些模型实际上并不真正理解任何内容的事实。当这些 LLM 扫描文本时，它们会推导出一个模型，将单词（或标记）与问题单词之前和之后的单词相关联，创建嵌入并将结果作为向量持久化到数据库中——实际上类似于我们在纸上阅读和做笔记。

### 传统数据建模有什么问题？

不深入探讨 LLMs 及其从非结构化文本中推导模型的算法的细节，让我们来探讨这个过程的自下而上的本质。

从理论上讲，我们可以将商业应用程序生成的所有信息存储为纯自然语言文本。然后，这些文本可以通过我们的 LLMs 进行处理，从而从这些业务数据中推导出一个模型。这将是一个相当耗时且昂贵的流程，但实际上也可能是有益的。不幸的是，通过这个过程产生的模型对我们人类来说不是一个有意义的语义模型，它不能直接帮助我们理解数据。但这个模型与一个智能客户端（如 ChatGPT）结合存储在向量数据库中，可能会让你能够运行查询，以揭示关于你数据中未知的事情。

同时，在大多数公司中，我们通常拥有企业数据模型，这些模型在最好的情况下也只代表了一个经常过时的业务高级视图。这个视图通常是自上而下构建的，需要大量的人工劳动。不幸的是，这些模型通常既不完整，也不与其他为组织中的业务应用程序构建的更详细模型完全一致。该模型甚至可能物理实现为一个企业数据仓库——或者多个这样的数据仓库来反映现实。

但是，我敢说，今天没有一家公司拥有包含其所有应用程序和数据库中所有信息的完整且最新的数据模型——我明确指的是整个操作和分析层面。我甚至更有信心，没有一家公司拥有一个实现了这种模型的企业数据仓库，并且这个仓库完全充满了来自所有应用程序的数据，并且始终保持在最新状态。

即使是为单个应用程序设计的模型，通常也只是一个针对特定时间点与该应用程序相关的业务对象和关系的自上而下的部分视图。但现实情况当然是随着每一个新产品的定义、每一个新应用程序（甚至微服务）的推出以及公司业务流程的持续修订而不断变化的。

用静态的自上而下的数据模型来映射公司不断变化的业务方式是不可能的。即使你可以在某个特定时间点理论上正确地捕获所有业务对象和关系，这个模型也会很快过时。

### 过渡建模来拯救

如果这种劳动密集型的自上而下的建模没有完全满足我们的需求，为什么不添加一个自下而上的建模方法呢？让我们通过遵循 Lars Rönnbäck 在其关于[建模冲突、不可靠和变化信息](https://www.anchormodeling.com/transitional-modeling/)的迷人论文中称为过渡建模的方法，来对数据建模有一个新的看法。[关于数据建模的新视角](https://medium.com/@bernd.wessely/a-fresh-view-on-data-modeling-b48e90341399)。

与从自然语言文本（由单词和句子轻量级结构化）推导模型的方法（即 LLM 方法）相当，我们可以从数据原子（或如 Lars Rönnbäck 所称呼的 Posits）推导我们的数据模型。数据原子就像是关于组织中商业的标准化信息片段。我们将在本文稍后更详细地探讨它们。

与自然语言文本的区别在于，数据原子是通过最小刚性模式定义和组合的，而不是单词组合成句子的无结构方式。通过这个最小模式，我们获得了简化的处理选项，同时保持了自然语言文本表达高度复杂事实和多元关系的灵活性。以这种方式，我们可以从数据本身推导出模型，类似于 LLM 从自然语言文本中的单词推导出其模型，但更高效、更简单。

将数据库内容转换为数据原子实际上是一个相当直接的过程，并且可以比将其转换为有意义的自然语言文本更高效地实现。每个 IT 商业领域都可以轻松地添加他们的业务上下文信息作为额外的数据原子，以补充从数据库自动推导出的内容。这个整体的数据原子流包含了在任何时候推导出最新数据模型所需的所有必要信息。任何领域模型的变化都可以通过向这个流中添加额外的数据原子来轻松发布。

数据原子流是我们所说的基于事件的驱动数据架构的理想输入。这是一种系统设计，其中处理是由特定事件或状态（在此处为数据原子）的变化触发的，使得企业中的应用程序之间能够进行实时交互。

每次推出新的应用程序功能时，这很可能会改变公司的数据模型，变化可以通过将数据原子发布到事件驱动架构中来进行发布。实际上这意味着企业中的每个其他应用程序都可以直接对变化后的模型做出反应，并相应地更新可视化或依赖的下游处理。总体上，这允许您的系统动态进化，并提供非常灵活的方式来表示信息。

> 任何其他数据模型都可以从时间顺序的数据原子基本模型推导出来。

我们可以利用这一事实有效地创建始终保持最新的企业数据模型。更重要的是，任何针对特定应用程序优化的其他数据库模型都可以有效地从企业模型中推导出来。我们可以开发能够自动将数据原子流转换为，例如，数据仓库中使用的数据仓库、图模型或性能优化的星型模式的应用程序。

请记住，这些数据原子不仅编码了用于推导模型的数据语义，还包含了完整的企业内容。因此，不可变的数据原子流是记录企业随时间生成任何信息的无损记录的最佳模型。这与关系数据库使用其提交日志来实现 ACID 保证以及从提交到数据库的事务中推导出各种关系非常相似。但在这里，我们是在企业层面上使用这一方法来整合所有应用程序，而不是被锁定在单个数据库管理系统之中。

## 数据原子

听起来太好了，以至于让人难以置信，所以让我们来探索这些数据原子。从更简单的原子和分子形成复杂生物体的简单而明显的过程是自然界母亲的另一个聪明发明。我们可以应用同样的原则，从数据原子自下而上地构建我们的模型。

让我们稍微搅拌一下原始汤，并定义可以组合起来表达高度复杂事实的数据原子。Lars Rönnbäck 创建了[一个关于构成我们的数据原子结构的彩色且优美的描述](https://www.anchormodeling.com/transitional/colorfulTransitional.html)。一点 Scala 代码可能有助于更简洁地描述结构，并允许你玩转这个概念：

```py
// === THE BASIC STRUCTURE ===

// An Appearance can be identified with any type I
// and can have a role of any type R
case class AppearanceI,R:
    override def toString(): String = s"($id,$role)"

// A DataAtom as a set of Apearances and a value (of type V) 
// as of one particular point in time (type T)
// override toString to mimic Lars Rönnbäcks compact way to write Posits
case class DataAtomI, R, V, T:
    private var id: java.util.UUID = scala.compiletime.uninitialized
    override def toString(): String = s"[${appearances.toString.replace("Set(","{").replace("))",")}")}, $value, $timestamp]"
    def infoId(): String =
      if (id == null) then id = java.util.UUID.randomUUID()
      id.toString()

// === Create a simple model ===

// The classes defined in the ontology
val customerType = DataAtom(
  Set(Appearance("Ontology.Customer", "class")),
  "Customer", java.time.LocalDateTime.MIN)

val carType = DataAtom(
  Set(Appearance("Ontology.Car", "class")),
  "Car", java.time.LocalDateTime.MIN)

// Define the customer John Wayne with id 4711
val customer4711 = DataAtom( 
  Set(Appearance("4711", "thing"), Appearance("Ontology.Customer", "class")),
  "official", java.time.LocalDateTime.now())
val customer4711LastName = DataAtom( 
  Set(Appearance("4711", "last name")), "Wayne", java.time.LocalDateTime.now())
val customer4711FirstName = DataAtom( 
  Set(Appearance("4711", "first name")), "John", java.time.LocalDateTime.now())

// Define the car with red color and VIN 0815 to be owned by customer 4711
val car0815 = DataAtom(
  Set(Appearance("0815", "thing"), Appearance("Ontology.Car", "class")),
  "official", java.time.LocalDateTime.now())
val car0815VIN = DataAtom( 
  Set(Appearance("0815", "vehicle identification number")),
  "0815", java.time.LocalDateTime.now())
val car0815Red = DataAtom(
  Set(Appearance("0815", "color")), 
  "red", java.time.LocalDateTime.now())
val carOwned = DataAtom( 
  Set(Appearance("4711", "owns"), Appearance("0815", "registered with")),
  "officially registered", java.time.LocalDateTime.now())

// create a stream of DataAtoms
val stream = Seq.empty[DataAtom[?,?,?,?]] :+ 
  customerType :+ carType :+ 
  customer4711 :+ 
  customer4711LastName :+ 
  customer4711FirstName :+ 
  car0815 :+ 
  car0815VIN :+ 
  car0815Red :+ 
  carOwned

////////////////////////////////////////////////////////////////////////////////////////
// Change the ontology
// Define a new vehicle type for bicycles, cars and other vehicles
val vehicleType = DataAtom(
  Set(Appearance("Ontology.Vehicle", "class")),
  "Vehicle", java.time.LocalDateTime.now().plusYears(3))

// The car will be repainted in blue one year later
val colorChange = DataAtom(
  Set(Appearance("0815", "color")), 
  "blue", java.time.LocalDateTime.now().plusYears(1))

// The customer Herold Ford appears with id 4712 two years later
val customer4712 = DataAtom(
  Set(Appearance("4712", "thing"), Appearance("Ontology.Customer", "class")),
  "official", java.time.LocalDateTime.now().plusYears(2))

// John Wayne sells his car to Herold Ford
val carOwnedNow = DataAtom(
  Set(Appearance("4712", "owns"), Appearance("0815", "registered with")),
  "officially registered", java.time.LocalDateTime.now().plusYears(2))

// The fact that customers can own bicycles gets tracked
val customer4711withBicycle = DataAtom(
  Set(Appearance("4711", "owns bicycle")),
  true, java.time.LocalDateTime.now().plusYears(2))

// John Wayne asserts one year after he sold his car, that he thinks with 80% 
// percent confidence he sold it to Herold Ford the year before
val assertion = DataAtom(
  Set(Appearance(carOwnedNow.infoId(), "ATOM"),
      Appearance("4711", "determines confidence")),
  0.8, java.time.LocalDateTime.now().plusYears(3))

// the car is redefined as a vehicle with a new attribute: type
val carNowVehicle = DataAtom(
  Set(Appearance("0815", "thing"), Appearance("Ontology.Vehicle", "class")),
  "official", java.time.LocalDateTime.now().plusYears(3))

val carVehicleType = DataAtom(
  Set(Appearance("0815", "type")),
  "Car", java.time.LocalDateTime.now().plusYears(3))

// create another stream of DataAtoms
val newStream = Seq.empty[DataAtom[?,?,?,?]] :+
  vehicleType :+ 
  colorChange :+
  customer4712 :+ carOwnedNow :+
  customer4711withBicycle :+
  assertion :+
  carNowVehicle :+ carVehicleType

val overallStream = stream ++ newStream

// As one tiny example let's query the stream to
// get all the entities in the model as a 
// set of (entity-name, valid-from) tuples
val entities = overallStream.filter(_.appearances.map {
   role => role match {
     case Appearance(_,"class") => true
     case _ => false
   }}.reduceLeft( (acc,b) => acc &amp;&amp; b )
).sortBy(_.timestamp.asInstanceOf[java.time.LocalDateTime]).map {
  a => (a.value, a.timestamp)
}.toSet
```

这个小例子希望展示了这种方法的可能性。它允许您的企业模型保持最新、完整，并与您应用程序公开的所有详细模型完全一致。在企业管理层面应用此方法，以编码在您的业务应用程序中创建的信息，这些信息需要在较大范围内共享。编码到数据原子中的信息可以形成现代数据建模的骨干。同时，这种方法也可以用于我所说的**通用数据供应**——一个旨在通过实现企业内所有应用程序之间的无损数据共享来实现数据驱动价值主张的企业数据架构。

## 指导您的数据原子的本体

如同经常发生的那样，做一件事而不忽视另一件事的原则在这里同样适用。即使我们的自上而下的建模方法不能单独成功，它也能显著简化我们的过渡建模过程。

![自上而下本体用于整合分布式和自下而上开发的领域模型 - 图片由作者提供](img/43c17d7e63435a39facefc58ee572bd3.png)

以下是自上而下本体论用于整合分布式和自下而上开发的领域模型的示例——图片由作者提供

我在我的关于数据网格的三部分系列的第三部分中更详细地介绍了本体论以及如何创建一个本体论。[链接](https://medium.com/towards-data-science/challenges-and-solutions-in-data-mesh-part-3-dacb917f3c91)。但作为一个非常简短的总结，核心思想是：本体论关乎大局和业务在高级别上的概念理解，为业务领域开发的应用特定模型提供方向。

现代数据建模从顶层向下通过本体论，从底层向上通过创建与本体论相链接的简单数据原子来解决问题。这使得构建能够保持最新和完整的全功能企业数据模型成为可能。

这并不意味着建模已经实际上变成了一种自动化过程。我们仍然可能存在需要调和和达成一致意见的冲突和不同信息。只是我们现在让企业中的每个人都能够积极参与。我们有效地分配了数据建模过程，这激发了对企业数据模型进行开放和富有成效的辩论。

过程不再由某一特定时间点的理论性自上而下的业务观点驱动。本体论和过渡建模的结合提供了框架，允许企业内部进行真正的协作。讨论和不同的观点始终是完全透明的。这至少为我们提供了最终在企业范围内达成共识的工具。在适当的治理流程指导下进行这种协作建模练习，我们有机会将数据建模提升到下一个进化阶段。

* * *

如果您觉得这个信息有用，请考虑点赞。我很乐意收到您的反馈，包括您的观点和问题。
