# 使用数学规划和列生成解决资源规划问题

> 原文：[`towardsdatascience.com/solving-a-resource-planning-problem-with-mathematical-programming-and-column-generation-07fc7dd21ca6`](https://towardsdatascience.com/solving-a-resource-planning-problem-with-mathematical-programming-and-column-generation-07fc7dd21ca6)

### 使用 Python 和 Gurobipy 解决图着色问题的列生成

![毫无疑问是最佳的资源规划器（由 DALLE-3 创建）](img/768d1ab266ab451bcb629f1bc354be57.png)

毫无疑问是最佳的资源规划器（由 DALLE-3 创建）

我曾经从事石油和天然气行业，我们面临的最棘手的问题之一是资源规划和预测。我和我的团队一直在为此而奋斗，经常是临时应对，不断地灭火 🚒。仅仅是反应情况，希望找到解决方案。但正如马克·沃尔伯格在他的电影中所说，“希望不是策略”。

> “但即兴发挥只能带你走到下一个危机，永远不能替代提前几步思考和全面规划。”
> 
> **罗伯特·格林，[《权力的 48 条法则](https://www.goodreads.com/work/quotes/1297604)****

我一直觉得一定有更好的方法来解决这个难题，但当时我不知道。事实上，掌握解决这类问题的技能是我继续学习的主要动机之一。本文探讨了数学优化的一个具体应用，以及它如何使我的工作在当时变得容易得多。我想，我写这篇文章就像是对过去的自己的一份礼物 🎁。

我曾在一家服务公司钻井和测量部门工作。该公司为各种客户提供钻井油井的工具和人员。一旦井孔钻成，钻井工具就会被拉出来，送到车间进行维护和修理，然后用于另一项工作。工作的开始日期主要是由客户决定的，因此人员和工具必须在该日期前到场。根据过去的数据，我们可以预测不同工作的粗略估计时间。在我工作的国家，石油和天然气服务行业竞争非常激烈。当客户给我们一个工作时，我们会毫不犹豫地接受，接受所有工作，然后稍后再考虑工具物流。幸运的是，大多数工作至少提前几周就分配了。例如，下面是一个简化的月度计划工作表，如图 1 所示（实际上我们每月处理的工作不仅仅是 10 项，而是更多像 ~ 50 项）。

![图 1. 工作时间表示例（由作者创建）](img/dca52a24ce5fde8a3e27f83a59246972.png)

图 1. 工作时间表示例（由作者创建）

每个月我们都会遇到同样的问题，并且总是努力寻找答案。今天，我并不惊讶为什么这个问题如此难以解决；结果证明，这是一个困难的组合优化问题。问题如下：给定一组具有计划开始时间和持续时间（因此结束日期）的工作，需要多少个工具集才能覆盖它们？工具集不能在没有最小服务时间的情况下直接从一个工作移动到下一个工作，在我的情况下，这个时间是三天。目标是找到一个给定月份所需工具数量的下限，以便维护团队可以提前规划。请注意，工具集一次只能在一个工作中。

现在看来，这个问题在文献中被称为“*最小顶点着色问题*”，更通俗地称为“*图着色问题*”，其起源可以追溯到更早的一个问题，即地图着色问题 [1]。

图着色问题起源于著名的四色定理，该定理最早由弗朗西斯·古迪在 1852 年提出 [2]，它提出任何地图都可以使用四种颜色进行着色，使得相邻区域不共享相同的颜色。

![图 2. 四色定理的示例（图片来自维基百科）](img/332b6336551dd88106feadb0704af56f.png)

图 2. 四色定理的示例（图片来自[维基百科](https://www.google.com/url?sa=i&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FFour_color_theorem&psig=AOvVaw1tUHEPZ8L9iWf4GywudYzk&ust=1717516643595000&source=images&cd=vfe&opi=89978449&ved=0CBIQjRxqFwoTCMjV9aDmv4YDFQAAAAAdAAAAABAE))

更正式地说，图着色问题定义为如下：给定一个无向图 `G(V,E)`，其中包含节点 `V` 和边 `E`，目标是给每个节点（顶点）分配颜色，使得相邻的节点不共享相同的颜色，并且使用的颜色总数最小化。例如，图 3 中的图，有六个节点，可以使用两种颜色进行着色。

![图 3. 图着色示例（图片由作者创建）](img/344d3aa493535c89fd0ca11be9b77e93.png)

图 3. 图着色示例（图片由作者创建）

在这一点上，你可能想知道这个人在说什么❓地图着色或图着色与上述资源规划问题之间有什么关系🤔。乍一看可能不明显，但这两个问题本质上是一样的。我的具体规划问题可以表示为一个图：每个工作是一个节点，所有在时间上重叠或在另一个工作完成后三天内开始的工作通过边连接。因此，找到所需的最小工具集数量类似于找到着色此图所需的最小颜色数量 [3]。

此外，在各个领域和行业中存在许多问题与我的规划问题等价或几乎等价。例如：

+   **考试规划（Exam planning）**：给定一组课程，如数学、拉丁语、生物学等，以及选修这些课程的学生，目标是找到安排期末考试所需的最少时间槽次数。这确保了没有学生有冲突的考试（即在相同的时间槽中有不止一个考试）。

+   **护士和手术室规划（Nurse and operating room planning）**：给定在给定的一天内需要安排的手术数量，需要多少个手术室或护士。

+   **飞机数量规划（Number of airplanes planning）**：给定一天内的航班数量 ✈️，每个航班都有一个计划开始时间和持续时间，需要多少架飞机？考虑到每架飞机在每次飞行后都需要有最低的服务停机时间。

+   **火车站站台数量规划（Number of train platform planning）**：给定在特定时间槽到达车站的火车数量 🚆，需要多少个站台来处理这些火车？

+   **无线电电台频率分配（Frequency assignment in radio stations）**：给定一组彼此之间有一定距离的无线电电台 📻，需要多少个无线电频率才能避免它们之间的信号冲突？

+   **计算机寄存器分配问题（Computer register allocation problem）**：这个问题涉及到在程序执行期间将有限数量的 CPU 寄存器分配给程序变量 [4]。这个问题与图着色有关，因为它可以建模为一个图，其中每个节点代表一个变量，如果相应的变量需要同时使用，则边连接两个节点。解决这个问题的方法是使用最少数量的颜色（寄存器）来着色图，使得相邻的两个节点（同时需要的变量）不共享相同的颜色（寄存器）。

+   **数独（Sudoku）**：是的，你读得没错。解决数独本质上是在解决一个图着色问题，因为每个数独谜题都可以表示为一个图，其中每个单元格是一个顶点，边连接共享行、列或 3×3 子格的顶点。目标是给每个顶点（单元格）分配一个颜色（数字 1–9），使得相邻的两个顶点（共享行、列或子格的单元格）没有相同的颜色，类似于确保这些区域没有重复的数字。对于这个特定的设置，我们并不是试图最小化使用的颜色数量，我们想要找到一个使用 9 种颜色的可行解。

实际上，知道如何解决图着色问题可以使你解决许多等效问题。一旦你认识到一个优化问题，你开始到处都能看到它们。这就像用一副全新的眼镜看待世界。

![优化问题无处不在（如果你不断重复这个短语，人们在聚会上会尴尬地避开你...）（由 DALLE-3 创建）](img/6c7ddd3311fcfe3579b77e50c03b4147.png)

“优化问题无处不在”如果你不断重复这个短语，人们在聚会上会尴尬地避开你…（由 DALLE-3 创建）

在过早庆祝之前，我想提醒你，这是一个非常困难的组合优化问题。事实上，它如此具有挑战性，以至于它属于 NP-Hard 的计算复杂性类别。在这篇文章中，我将首先解释图着色问题的标准整数线性规划公式。然而，由于其组合复杂性，这个公式可能对于解决大型实例来说过于限制，即使使用最好的求解器。因此，我将介绍一种称为列生成（column generation）的强大技术以及它如何应用于这个问题。我们将使用 Python 🐍、Google Colab 作为我们的 IDE 和 Gurobi 作为我们的首选求解器来解决这个问题。如果你之前从未使用过 Gurobi，尤其是从 Google Colab 开始，我邀请你阅读我之前的一篇文章，其中解释了如何在 Colab 环境中设置你的 Gurobi 网络许可证。以下是你可以找到该文章链接的地方：

> [**使用 Gurobipy 和 Cheche_pm warm-starts 优化项目进度：高效 RCPSP…**](https://medium.com/@luisfernandopa1212/optimizing-project-schedules-using-gurobipy-and-cheche-pm-warm-starts-for-efficient-rcpsp-7fd448febff2)

如果你也需要教程以及关于线性规划（LP）或整数规划（IP）技术的更多信息，我强烈推荐你查看由 Bruno Scalia C. F. Leite 撰写的这些优秀的文章。

> [**线性规划：理论与应用**](https://towardsdatascience.com/linear-programming-theory-and-applications-c67600591612)
> 
> [**混合整数线性规划建模技术的全面指南**](https://towardsdatascience.com/a-comprehensive-guide-to-modeling-techniques-in-mixed-integer-linear-programming-3e96cc1bc03d)

**文章索引：**

+   **安装库和设置环境**

+   **资源规划输入数据**

+   **图着色问题的标准 ILP 公式**

+   **列生成**

+   **图着色问题的列算法**

+   **结论**

+   **参考文献**

* * *

## 安装库和设置 Colab 环境

要在 Google Colab 中使用 Gurobi，我们首先需要使用以下代码进行安装：

```py
!pip install gurobipy
```

安装完成后，我们可以继续导入本项目所需的库。

```py
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from itertools import chain, combinations, permutations, product
import time
from tqdm import tqdm
import gurobipy as gp
from gurobipy import GRB
import networkx as nx
from pprint import pprint
```

我们还需要初始化一个 Gurobi 会话，因此我们需要创建一个包含我们 Gurobi 许可证所有相关信息的`params`字典。

```py
WLSACCESSID = '< Copy your WLSACCESSID here >'
WLSSECRET = '< Copy your WLSSECRET here >'
LICENSEID = '< Copy your LICENSEID here >'

params = {
"WLSACCESSID": WLSACCESSID,
"WLSSECRET": WLSSECRET,
"LICENSEID": LICENSEID,
}
env = gp.Env(params=params) #this line initializes the gurobi environment
```

* * *

## 资源规划输入数据

在本文的剩余部分，我们将继续使用图 1 描述的示例。生成此图的 数据在表 1 中展示。
