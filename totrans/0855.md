# 优化：以最简单的术语解析排队论

> 原文：[`towardsdatascience.com/optimisation-unpacking-queueing-theory-in-its-simplest-terms-484ad80be56c`](https://towardsdatascience.com/optimisation-unpacking-queueing-theory-in-its-simplest-terms-484ad80be56c)

![使用 DALL-E 创建的图像](img/404b78f2023ec2b79a7104de120a6bb2.png)

使用 DALL-E 创建的图像

### 简介

好吧，排队论可以解决这种常见的挫败感。正如其名所示，排队论通过应用数学模型来评估队列或等待线，目的是优化运营效率。

在超市的例子中，通过分析顾客排队情况，超市能够确定最优的收银台数量和所需员工人数，以便高效地为顾客服务而不会负面地影响顾客的等待时间。分析的目标是在顾客满意度和资源限制之间取得平衡。

然而，尽管该理论非常有用，但它通常与复杂的概率理论和数学相关联。这就是为什么，在这篇文章中，我而不是深入探讨复杂的数学，我将尝试简化概念，给你一个关于排队论如何工作的整体图景，最重要的是，所有术语是如何相互关联的。

### 目录

+   **排队论的应用**

+   **排队论的内幕**

+   **Little 定理**

+   Kendall 的 Lee 记法

+   泊松过程（随机过程）**

+   **Python 中的简单排队模型模拟**

+   **排队论与机器学习（哪一个更好？）**

* * *

## **排队论的应用**

排队论并不是什么新鲜事物。实际上，它已经存在了十年，并且在运营领域得到了广泛的应用。根据定义，排队论属于管理科学或运筹学的分支。但我们看到，由于它们共同的目标是利用数据来支持战略决策，运筹学和数据科学领域正在逐渐融合。

回到要点：简而言之，排队论的主要用途是提高资源配置和运营效率。它也被视为一个供需问题。如果需求增加 x%，我需要增加多少容量来满足这一需求，同时不超过预算限制？

现在，一些企业提供的排队管理系统（QMS 软件）是基于排队模型的理论框架构建的。虽然 QMS 能够处理排队管理的实际方面，但排队论在提供战略规划洞察方面仍然有用。

那么，让我们看看一些现实生活中的应用：

> 任何涉及排队和等待的地方——排队论都是适用和相关的。

**(1) 电信**

电信行业可以被认为是排队论的诞生地，因为该模型最初是为了减少呼叫中心的客户等待时间而开发的。

**(2) 交通、供应链与物流**

**交通控制**：排队模型通过检查交通流量、车辆到达率和其他因素，帮助设计交通控制系统。

**供应链与物流**：同样，排队系统被应用于管理接收、存储和运输过程中的货物流动，并在装卸点规划车辆路线。

**(3) 医疗保健**

急诊室（ED）：围绕排队模型（在医疗保健的背景下）的大多数研究都集中在 ED 上，因为 ED 的延误是生死攸关的问题。但它的应用案例并不仅限于 ED 的容量规划。

**(4) 客户服务**

这涵盖了广泛的场所，包括零售连锁店和银行，在这些地方，客户满意度起着至关重要的作用。

**(5) 计算机网络**

你可能不常在文章中看到这一点被突出，但它在管理计算机网络负载方面起着至关重要的作用。

## **排队论的内部运作**

不了解其基本原理，我们就无法应对其实际应用。因此，这个部分可能对一些人来说听起来有点理论化，但请跟我一起看看；一旦我们将其分解，它并不像听起来那么令人畏惧。

你可能已经注意到，一旦你开始深入研究这个话题，你可以在网上找到的信息深度差异很大。一些资料谈论随机概率，其他资料仅解释 Little 定理，然后你在学术论文中看到 Kendall 记法、M/M/1 系统、Erlang 模型等术语。那么，它们在不同的术语下是否具有相同的意义？实际上并非如此，但它们都是相互关联的。

经过一番研究，归结为两个关键方面：Little 定理和 Kendall 记法。

> 用通俗易懂的话来说，Little 定理可以为我们提供初始容量规划的高级见解，而 Kendall 记法系统可以提供更详细的见解。

根据你的需求，你可以选择简单的计算或更复杂的建模，如 Kendall 记法系统。

### Little 定理

Little 定理（Little 定律）是排队论的基础。公式简单，仅由三个关键参数组成：

+   **系统内平均物品/人员数量（L）**

+   **系统内物品/人员到达的平均速率（λ）**

+   **系统内平均物品/人员停留时间（W）**

基本上，该方程描述了这三个参数之间的关系，如下所示：

> **L = λ * W**

使用的具体术语可能因领域而异。例如，在供应链中，它被描述为：

在制品（WIP）= 通过率（TH）* 循环时间（CT）

### **示例场景**：

> *假设我们经营一家小型咖啡店，并想确定我们需要多少员工和收银台才能高效运营。*

Little 定理可以是一个有用的工具。

假设我们根据观察收集了以下数据：

+   平均每小时有**20 位顾客**加入队伍。

+   每位顾客在咖啡店的结账区域平均花费**10 分钟**（从点单到离开队伍）。

*注意：如果我们对商店的占用率而不是结账区域的占用率感兴趣，则可以将此场景视为“从顾客进入商店到离开商店”的情况。这取决于我们如何定义“系统”的边界。*

如果我们将给定的变量代入，我们得到：

+   **λ = 每小时 20 位顾客**

+   **W = 10 分钟 = 10/60 = 0.16 小时**

+   **L = 20 * 0.16 = 约 3 位顾客**

简而言之，我们可以预期在任何时候平均有 3 位顾客出现在结账区域。

**这对我们意味着什么？**

利用这个见解，我们可以进行高级容量规划。我们可以大致决定是否需要更多的收银台和员工来处理交易，是否需要调整布局以适应需求，或者平均 3 位顾客在队伍中是否符合我们的客户满意度标准。你明白我的意思。

如果我是一个小型咖啡店老板，这些基本信息可能就足够我做出明智的决策了。然而，你会注意到这个结果并没有给我任何关于顾客等待时间、收银台利用率等方面的洞察。

这是因为我们的计算没有考虑到可用的收银台/员工数量或每位顾客的服务时间。此外，它忽略了影响到达率变异性高峰时段和非高峰时段等变量。因此，从某种意义上说，Little 定理仅在存在稳定状态且变化很小的情况下适用。

这将我们引向一个高级数学建模系统，即 Kendall Lee 的标记法系统，其中考虑了更多的细微差别。

### Kendall Lee 的标记法

Kendall 的标记法本身**不是一个公式或模型**，而是一个**标准分类系统**，用于表示排队过程的各个组成部分。该系统由六个简写标记组成，按顺序书写：A/B/C/D/E/F。（一些资料使用 A/S/c/K/D/N）

我将继续使用咖啡店类比来简化问题，但请记住，在现实世界的情况下，系统设计和建模要复杂得多。

![Kendall Lee 的标记法示例框架（图片由作者提供）](img/92c6c85eb2c53a601654161249809939.png)

Kendall Lee 的标记法示例框架（图片由作者提供）

标记法的书写方式很简单。你只需将其替换为适合你系统设计的标记即可。

+   如果我们的咖啡店运营遵循泊松过程，有 1 个收银台，并使用先进先出（FIFO）纪律，我们可以表示为 M/M/1/FIFO 或简写为 M/M/1。（这里的“M”代表“马尔可夫”）

+   如果我们有多个计数器，它表示为 M/M/c（其中‘c’代表多个服务器）

除了我上面提供的例子，还有其他形式的概率分布和排队规则也是可能的，这取决于具体场景。选择合适的排队系统需要专业知识。例如，Erlang B 和 Erlang C 模型在电信行业中特别常见。

### 泊松过程

接下来，我们将简要地看看概率论。正如我上面提到的，顾客到达咖啡店的速率是不稳定的。概率分布（Kendall 理念的前两个元素）可以捕捉这一方面。

泊松分布和指数分布是大多数排队行为遵循的两种主要概率分布（在理论上是）。这两个分布密切相关，但服务于不同的目的。

![泊松过程的概念（图片由作者提供）](img/e48695b412469b7232aacfe817620c0e.png)

泊松过程的概念（图片由作者提供）

泊松分布专注于在一定时期内发生次数的计数。如图所示，泊松用于模拟每分钟到达咖啡店的客户数量的可能性（1, 1, 2, 1, 0, 3）。另一方面，指数分布处理事件之间的时间间隔，例如，咖啡师在收银台为每位顾客服务所需的时间。

![样本指数分布曲线（图片由作者提供）](img/a92edd46b51fe571a08e76993d752ad6.png)

样本指数分布曲线（图片由作者提供）

泊松过程的主要假设是事件是完全随机的，并且彼此之间不依赖。在一个咖啡店例子中，该模型假设在某一时刻一个客户的到达不会直接导致另一个客户的到达。

在建模元素方面，Little 定理的原则被纳入计算中，包括由 Kendall 符号系统描述的概率分布和其他参数。我不会讲解每个模型背后的数学，但如果您感兴趣，可以在这里了解更多[这里](https://web.mst.edu/~gosavia/queuing_formulas.pdf)。

理论部分就到这里。接下来，让我们看看更实际的应用。

## Python 中的简单排队模型模拟

对于现实生活中的问题，显然，我们不会手动计算出公式。在排队论背景下，模拟是最常见的方法之一。通过模拟，我们可以创建虚拟环境来测试不同场景，例如，如果每小时到达的客户数量从 20 增加到 120，等待时间会有多大变化。

我们可以在专门的模拟软件或 Python 中开发模拟模型。如果你想深入了解，可以探索[这里](https://web2.uwindsor.ca/math/hlynka/qsoft.html)以获取工具列表。对于更高级的示例模型，你还可以查看[这里](https://allendowney.github.io/ModSimPy/queue.html)。

```py
import numpy as np

# Setting the parameters for the M/M/1 queue
lambda_arrival_rate = 120 / 60 # arrival rate per minute (120 customers per hour)
mu_service_rate = 1 / (30 / 60) # service rate per minute (30 customers per hour or 1 customer every 2 minutes)
num_customers = 2000 # number of customers to simulate

# Arrays to hold simulation data
arrival_times = np.cumsum(np.random.exponential(1/lambda_arrival_rate, num_customers))
service_times = np.random.exponential(1/mu_service_rate, num_customers)
departure_times = np.zeros(num_customers)

# Initialise first departure time
departure_times[0] = arrival_times[0] + service_times[0]

# Simulate the queue
for i in range(1, num_customers):
    departure_times[i] = max(arrival_times[i], departure_times[i-1]) + service_times[i]

# Calculate wait times and number of customers in the system
wait_times = departure_times - arrival_times

# We need to simulate the state of the system at each arrival
system_state = np.zeros(num_customers)
for i in range(1, num_customers):
    # Count how many have arrived but not yet departed at the current arrival time
    system_state[i] = np.sum((arrival_times <= arrival_times[i]) &amp; (departure_times > arrival_times[i]))

# Calculating average wait time and average number of customers in the system
average_wait_time = np.mean(wait_times)
average_customers_in_system = np.mean(system_state)

print(f"Average wait time (in minutes): {average_wait_time:.2f}")
print(f"Average number of customers in the system: {round(average_customers_in_system)}")
```

*免责声明：所提出的模拟模型只是一个简化的版本（未考虑复杂性），以提供排队论应用的概览。就我个人而言，我还没有使用模拟软件进行排队模型。*

根据模拟结果，在高峰时段，我们有每小时 120 个客户到达，每个客户的等待时间为 2 分钟的情况下，我们得到：

> **平均等待时间（以分钟计）：12.12**
> 
> **队列/系统中的平均客户数：25**

在保持相同的资源约束（即 1 个收银台）的情况下，将需求从 20 增加到 120，会导致更高的等待时间。

从我对不同到达率（例如，100 而不是 120 个客户）的实验中，另一个观察结果是，直到达到某个阈值（在这个例子中大约是 120），等待时间才没有显著波动。简而言之，这是系统不再能够有效地清除队列，导致系统过载的点。

作为一家咖啡店老板，如果预计每小时会有超过 120 个客户，我会考虑雇佣额外的员工/咖啡师来更有效地管理增加的交易量。

现在应该清楚，通过应用 M/M/1 系统而不是简单的 Little 公式，我们可以获得额外的见解。

## 排队论与机器学习

最后，你可能会有一个合乎逻辑的问题，“为什么我们不能只用机器学习来预测等待时间？”答案是是和否。在传统方法与机器学习之间的选择涉及权衡。

因此，答案取决于几个因素：

### **(1) 指示性或预测性**

机器学习技术通常被认为是“黑盒”模型，如果你的目标是理解预测背后的“为什么”，可能不适合你的需求。从可解释性的角度来看，排队模型更可解释。另一方面，如果你的目标是获得强大的预测性能，机器学习可能是一个更好的选择。

注意：我遇到了这篇[论文](https://izackcohen.com/wp-content/uploads/2022/12/Delay_Prediction_for_Managing_Multiclass_Service_Systems_An_Investigation_of_Queueing_Theory_and_Machine_Learning_Approaches.pdf)，它实验了排队和机器学习技术，并发现排队模型产生了与机器学习相当的结果。

### **(2) 资源可用性**

实施和维护机器学习模型伴随着计算成本。如果机器学习模型的表现无法显著优于简单的排队模型，那么在机器学习上的大量投资可能是不合理的。

### **(3) 数据性质**

如你现在所看到的，排队论依赖于许多可能并不总是反映现实生活复杂性的统计假设。在这种情况下，机器学习模型要灵活得多，可以揭示数据中的复杂模式，而排队模型则不能。你所需要的只是一个足够大的训练数据集，它涵盖了大多数现实生活场景，以开发一个可靠的模型。

## 闭幕词

在这篇文章中，我们通过咖啡店类比，探讨了排队论广泛的应用。我们还研究了支撑该理论的基础概念。希望你现在对这一分析工具的工作原理以及如何利用它来优化各行业的运营服务有了清晰的理解。

* * *

## 参考文献

1.  [Ryan Berry – 排队论](https://www.whitman.edu/documents/academics/mathematics/berryrm.pdf)

1.  [排队论软件列表](https://web2.uwindsor.ca/math/hlynka/qsoft.html)

1.  [Allen Downey – 使用 Python 进行建模和仿真：一个队列还是两个](https://allendowney.github.io/ModSimPy/queue.html)

1.  [多类服务系统管理中的延迟预测：对排队论和机器学习方法的调查](https://izackcohen.com/wp-content/uploads/2022/12/Delay_Prediction_for_Managing_Multiclass_Service_Systems_An_Investigation_of_Queueing_Theory_and_Machine_Learning_Approaches.pdf)

1.  [排队场景中等待时间预测的机器学习方法](https://tam.unige.ch/files/5115/6983/7460/IEEE_AI4I2019_Kyritsis.pdf)
