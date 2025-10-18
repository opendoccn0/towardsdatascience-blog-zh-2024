# 从图论到解析分子结构的应用：Floyd-Warshall 算法

> 原文：[`towardsdatascience.com/the-floyd-warshall-algorithm-from-graph-theory-applied-to-parsing-molecular-structures-39f8c99c9fe1`](https://towardsdatascience.com/the-floyd-warshall-algorithm-from-graph-theory-applied-to-parsing-molecular-structures-39f8c99c9fe1)

Floyd-Warshall 算法在图论中至关重要，因为它提供了一种有效的方法来计算图中所有节点对之间的最短路径。这个经典的动态规划算法在传统网络分析中的应用之外得到了广泛的应用。它通过读取描述哪些节点对通过单条边连接的矩阵，并输出连接每个可能节点对的最小边数：

![一组节点（红色）通过边（浅绿色线条）连接，然后是两个由 Floyd-Warshall 算法计算的距离（节点对之间的链接数，深绿色带有虚线）的例子。直接链接编码在一个称为“邻接矩阵”的矩阵中，其元素为 1（节点连接）或 0（未连接）。算法的输出是一个大小相等的矩阵，但包含所有节点之间的距离，作为分离任何两个节点的最小边数。这个和其他所有图表都是由作者制作的。](img/43ce0e9b1b444bce6873eb4c5c1b43f2.png)

一组节点（红色）通过边（浅绿色线条）连接，然后是两个由 Floyd-Warshall 算法计算的距离（节点对之间的链接数，深绿色带有虚线）的例子。直接链接编码在一个称为“邻接矩阵”的矩阵中，其元素为 1（节点连接）或 0（未连接）。算法的输出是一个大小相等的矩阵，但包含所有节点之间的距离，作为分离任何两个节点的最小边数。这个和其他所有图表都是由作者制作的。

这是一些关于图中连接性的宝贵信息，它找到了大量的应用；例如在优化通信网络、分析社交网络中的联系，或者，正如我将在下面介绍的那样，在解析分子结构——这是许多化学信息学和结构生物信息学任务的核心。

在这篇帖子中，我将向您展示如何使用 Floyd-Warshall 算法来计算分子中原子之间的键距离，或者用另一种方式说，是分离每个可能原子对的键的最小数量。希望我的例子不仅能展示算法在化学中的应用，还能激发您在其他领域的不同应用中使用它。

正如我在大多数项目和教程中所做的那样，因为我提供了所有 JavaScript 代码，所以你可以直接在 Web 应用和网络软件中使用它。实际上，我从我们实验室正在开发的基于 Web 的分子图形程序中提取并改编了这里显示的代码，你可以在这里了解更多信息：

> [**HandMol 让化学教育的未来触手可及**](https://medium.com/age-of-awareness/the-future-of-chemistry-education-is-just-around-the-corner-with-handmol-729e8a04e4ed)

在过去，我也描述了该软件的其他一些组件，这些组件涉及相当有趣的数学和几何学，其应用范围远超化学，例如 Kabsch 算法：

> [**使用 Kabsch 算法对两组 3D 点进行对齐的确定程序**](https://towardsdatascience.com/the-definitive-procedure-for-aligning-two-sets-of-3d-points-with-the-kabsch-algorithm-a7ec2126c87e)

## Floyd-Warshall 算法在化学中的应用

Floyd-Warshall 算法旨在在图中的每对节点之间找到最短路径，使其成为网络分析的有力工具。该算法通过系统地考虑所有可能的通过中间节点的路径，并相应地更新最短路径估计来实现。它的效率和完整性使其非常适合需要直接路径计算的密集图。

### 将 Floyd-Warshall 算法应用于解析键和分子结构

在化学中，图论的概念特别有助于可视化和分析分子结构。原子可以表示为图中的节点，键表示为边。通过使用 Floyd-Warshall 算法，我们可以计算分子中任意两个原子之间的最短路径，或键数，这是许多化学信息学任务以及计算机程序处理分子结构的核心信息：

![以丁醇分子为例，它由 4 个灰色的碳原子、一个红色的氧原子和 10 个白色的氢原子（球体）通过键（棒状）连接而成。这些原子被解析为图中的节点，键被解析为边，任意两个原子之间的键数对应于通过 Floyd-Warshall 算法计算的距离（用绿色虚线表示）。](img/4fc539bab35030da01e4c2701d511941.png)

以丁醇分子为例，它由 4 个灰色的碳原子、一个红色的氧原子和 10 个白色的氢原子（球体）通过键（棒状）连接而成。这些原子被解析为图中的节点，键被解析为边，任意两个原子之间的键数对应于通过 Floyd-Warshall 算法计算的距离（用绿色虚线表示）。

该过程从一个由原子组成列表开始，这些原子通过单键直接连接，信息由一个大小为 n x n 的矩阵提供，其中 n 是系统中的原子（节点）数量，其元素为 1 如果两个原子直接键合（通过边连接）否则为 0。这样的矩阵，我称之为“键矩阵”，但在图论术语中对应于“邻接矩阵”（因为它描述了哪些节点是相邻的，即它们通过一个边连接），可以通过简单的化学规则从分子结构中计算出来：如果两个原子足够接近，它们就会键合，就像我在这个视频中通过使用名为 [HandMol](https://medium.com/age-of-awareness/the-future-of-chemistry-education-is-just-around-the-corner-with-handmol-729e8a04e4ed) 的免费工具形成键一样：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FFvNgtUuMde8%3Fstart%3D37%26feature%3Doembed%26start%3D37&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DFvNgtUuMde8&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FFvNgtUuMde8%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FFvNgtUuMde8%3Fstart%3D37%26feature%3Doembed%26start%3D37&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DFvNgtUuMde8&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FFvNgtUuMde8%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

现在我们来分析一下应用 Floyd-Warshall 算法确定分子中原子之间键数的 JavaScript 代码。

### 代码演示

**1. 生成键矩阵**函数 `getBondsMatrix()` 创建一个矩阵，表示原子之间（直接、化学）键的存在或不存在，基于它们在三维空间中的位置。在图论术语中，这是“邻接矩阵”，因为它描述了相邻节点对，即通过直接边连接的节点。

`getBondsMatrix` 的输入只是一个包含所有分子原子 x、y、z 位置的数组，没有其他内容。

```py
function getBondsMatrix(atomPositions) {
  let bondsMatrix = []; //Initialize empty matrix

  //Now get the distances for all possible pairs of atoms, check
  //if they are within bonding distance

  for (let i = 0; i < atomPositions.length; i++) {
    let distsqr;
    let bondsMatrixRow = []; //Initialize empty row for atom i
    for (let j = i+1; j < atomPositions.length; j++) {
      let newBondsMatrixElement = 0;
      //Get distance squared
      distsqr =
      Math.pow((atomPositions[i].x - atomPositions[j].x), 2) +
      Math.pow((atomPositions[i].y - atomPositions[j].y), 2) +
      Math.pow((atomPositions[i].z - atomPositions[j].z), 2);
      //If distance squared is less than 1.2 x the sum of the
      //atomic radii squared, then atoms i and j are bonded
      const radSum = radiiSum(elementradii[i], elementradii[j]);
      if (distsqr < radSum &amp;&amp; chains[i] === chains[j]) {
        newBondsMatrixElement = 1;
      }
      bondsMatrixRow.push(newBondsMatrixElement);
    }
    bondsMatrix.push(bondsMatrixRow);
  }
  return bondsMatrix;
}
```

注意一个非常小的改进技巧，即我们比较的是平方距离而不是实际距离，这样可以跳过一次平方根计算。

顺便说一下，基于原子半径的键确定阈值由一个读取元素名称并从表中获取其半径的函数处理：

```py
function radiiSum(elementA, elementB) {
  return 1.2 * Math.pow(elementA.radius + elementB.radius, 2);
}
```

**2. 通过 Floyd-Warshall 算法创建距离矩阵**下面我将向您展示的 `createDistanceMatrix()` 函数初始化并填充基于上述生成的键矩阵的距离矩阵，该矩阵作为输入传递，并使用 Floyd-Warshall 算法。

```py
function createDistanceMatrix(bondsMatrix) {
  adjMatrix = bondsMatrix;
  const n = adjMatrix.length;
  const distMatrix = Array.from({ length: n }, () => Array(n).fill(Infinity));

  // Initialize the distance matrix distMatrix which will at the end
  //of the procedure contain the matrix of bond distances
  for (let i = 0; i < n; i++) {
    for (let j = 0; j < n; j++) {
      if (i === j) {
        distMatrix[i][j] = 0;
      } else if (adjMatrix[i][j] === 1) {
        distMatrix[i][j] = 1;
      }
    }
  }

  // Apply the Floyd-Warshall algorithm on the distance matrix setup above
  for (let k = 0; k < n; k++) {
    for (let i = 0; i < n; i++) {
      for (let j = 0; j < n; j++) {
        if (distMatrix[i][k] < Infinity &amp;&amp; distMatrix[k][j] < Infinity) {
          distMatrix[i][j] = Math.min(distMatrix[i][j], distMatrix[i][k] + distMatrix[k][j]);
        }
      }
    }
  }

  return distMatrix;
}
```

第一个嵌套的 for 循环对自环的节点距离设置为 0，对直接键设置为 1，后者来自输入的邻接矩阵。

然后，包含 3 个嵌套 for 循环的块是算法本身的核心。它通过考虑中间节点来更新距离矩阵，以找到最短路径。

三个嵌套的 for 循环已经表明该算法可能扩展性不佳，实际上您是对的；事实上，在我们的 AR/VR 分子图形系统中，它运行良好，因为它仅限于相对较小的分子，分子中包含几百到低千个原子。但让我们接下来探讨算法的确切限制以及有哪些替代方案。

## Floyd-Warshall 算法的可扩展性

正如您在我的代码中看到的，该算法很容易遵循和理解；但正如我们在结束上一节时提到的，它并不非常高效。对于需要计算所有最短路径对的密集图或较小图，它既直接又有效。然而，其立方时间复杂度仅适用于节点数量相对较小的图（例如，我们用于分子图形软件的几百到几千个节点）。

随着节点数量的增加，该算法的性能迅速下降，因为其 O(n³)的可扩展性。对于大型图，如在大规模社交网络、道路网络或包含数千个原子的分子系统中遇到的图，时间复杂度变得过于昂贵。运行时间随着节点数量的立方增长，使得它对于非常大的图来说不切实际。

在化学中，这不一定总是一个问题，因为许多看似庞大或甚至巨大的分子系统，包含数万甚至数百万个原子，实际上是由重复的元素组成，其子结构在事先就已经定义好了。例如，蛋白质由 20 种氨基酸组成，其结构清晰，不需要计算，并且通过明确的规则和位置（“肽”键）相互连接。核酸也是如此，由已知结构的碱基组成，通过简单的已知连接（磷酸基团）连接。在材料科学中，大多数材料都是较小单元的规则排列，这又可以很容易地处理。

尽管如此，对于化学中某些应用，需要更有效的方法来计算键距离矩阵，研究人员正在开发这类更高级的方法，例如在这里：

> [**连接步骤推导法（CSD）方法：一种通用的化学结构信息提取…**](https://pubs.rsc.org/en/content/articlelanding/2024/dd/d4dd00125g)

### 是否有更有效的方法？

但在图论中，根据图的性质和具体问题，Floyd-Warshall 算法有更有效的替代方案。我将在下面简要概述它们：

+   **迪杰斯特拉算法**（单源最短路径）使用基于[斐波那契堆](https://en.wikipedia.org/wiki/Fibonacci_heap)的优先队列，提供了一种更有效的方法来找到从单个“源”节点到所有其他节点的最短路径，特别是在稀疏图中。对于单源查询，它比弗洛伊德-沃舍尔算法更快，但它不计算所有对的最短路径。

+   **约翰逊算法**（所有对最短路径）在需要所有对的最短路径时对稀疏图是高效的。它是迪杰斯特拉算法的一个变体，但针对所有对，对于大型稀疏图，它比弗洛伊德-沃舍尔算法更高效。

+   **A* 算法**（单对最短路径）通过使用启发式方法来尝试加快搜索速度，解决单对最短路径问题。它的缩放是可变的，在最佳情况下，它可能比迪杰斯特拉算法（Dijkstra’s algorithm）更好。原则上，它对于在具有启发式（如地理距离，在定义良好的构建块的情况下可能是分子结构）的图中找到特定节点对之间的最短路径来说是最好的。

## 在一个算法中体现的数学的力量

弗洛伊德-沃舍尔算法（Floyd-Warshall algorithm）相当简单，正如你在代码和这篇文章中看到的，但它有大量的应用，因此它成为了一个很好的例子，说明了数学如何影响技术——以及它如何直接影响我们的生活。

通过利用这个算法，研究人员和分析人员可以深入了解复杂系统，从我在这里关注的化学相互作用，因为我每天都与分子结构打交道，到各个领域的网络优化。在网络分析中，弗洛伊德-沃舍尔算法和其他上述算法用于优化通信网络和数据流的路径。在城市规划中，这些算法有助于提高交通系统的路线规划和交通管理。应用于社交网络，它们有助于找到社交联系和影响网络中的最短路径，这对于在 LinkedIn 或 Facebook 等社区中推荐连接的算法至关重要。

如果你，像我一样，对数学的重要性感到惊讶，请查看这个：

> [**通过这个 YouTube 频道确保您的数学（以及科学和技术）的剂量**](https://www.cantorsparadise.com/ensure-your-dose-of-math-and-science-and-tech-fix-with-this-youtube-channel-ed0f7fde5e89)

* * *

***[www.lucianoabriata.com](https://www.lucianoabriata.com/)** 我会写关于我广泛兴趣范围内的一切：自然、科学、技术、编程等。**通过电子邮件订阅以获取我的新故事**[Subscribe to get my new stories](https://lucianosphere.medium.com/subscribe)。要**咨询小型工作**，请查看我的**[服务页面](https://lucianoabriata.altervista.org/services/index.html)**。您可以通过**[这里联系我](https://lucianoabriata.altervista.org/office/contact.html)**。您还可以**[在这里给我小费](https://paypal.me/LAbriata)**.*
