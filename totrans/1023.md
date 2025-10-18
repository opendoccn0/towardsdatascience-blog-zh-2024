# 空间索引：空间填充曲线

> 原文：[`towardsdatascience.com/spatial-index-space-filling-curves-e67baec2186a`](https://towardsdatascience.com/spatial-index-space-filling-curves-e67baec2186a)

![图片](img/79f09ba1a32390569ea47e2dd3f015d9.png)

## 0. 概述

由于网络服务跟踪用户何时何地做什么，空间数据迅速增长（正在增长）。大多数应用程序添加位置标签，并经常允许用户在特定地点和时间签到。这种激增很大程度上归因于智能手机，它们作为位置传感器，使得捕获和分析此类数据比以往任何时候都容易。

本文的目标是为多维索引的需求奠定基础，并深入探讨空间索引中广泛使用的空间填充曲线的应用，这些空间索引在关系型和非关系型数据库中都很常见。我们将查看每种类型的优缺点，并讨论哪些索引是目前最受欢迎的。

![图片](img/230018578828f80c709c3c7097494400.png)

空间索引分为两大类：空间驱动结构和数据驱动结构。数据驱动结构，如 R 树家族，是根据数据本身的分布定制的。空间驱动结构包括分区树（kd 树、四叉树）、空间填充曲线（Z 序、希尔伯特曲线）和网格系统（H3、S2、Geohash），每个都通过划分空间来优化空间查询。这种分类并不全面，因为许多其他方法针对空间数据管理中的特定需求。

## **1. 基础**

为了理解空间索引的需求，或者更普遍地说，索引多维数据的方法。

![图片](img/91dfa90acf65b14425dfefa7bb23744b.png)

考虑一个具有以下字段的表：`device`、`X`和`Y`，所有这些字段都是 1 到 4 的整数。数据由外部应用程序随机插入到该表中。

![图片](img/3bfaaa0233216f41bd4da8141dd2e265.png)

目前，该表既未分区也未经排序。因此，数据分布在所有文件（8 个文件）中，每个文件都包含所有范围的混合数据。这意味着所有文件在本质上都是相似的。执行类似`Device = 1 and X = 2`的查询需要扫描所有文件，这是低效的。

![图片](img/711e4a13176a9848a8bd939ce9e4eb2d.png)

为了优化这一点，我们将表按`device`字段划分为 4 个分区：`Device = 1`、`Device = 2`、`Device = 3`和`Device = 4`。现在，相同的查询（`Device = 1 and X = 2`）只需要扫描相关的分区。这减少了扫描到仅 2 个文件。

![图片](img/b555a28143c178b1a2568a82f4a01791.png)

通过在每个分区内部按`X`字段对数据进行排序，可以进一步优化。在这种配置下，分区中的每个文件都包含特定的`X`值范围。例如，`Device = 1`分区中的一个文件包含`X = 1 to 2`。这使得查询`Device = 1 and X = 2`更加高效。

![图片](img/63c9603e0e79e8f9571fc2b5ca2c1b6e.png)

然而，如果查询改为`Device = 1 and Y = 2`，由于排序是在`X`上而不是在`Y`上，优化就会丢失。这意味着查询仍然需要扫描整个分区以查找`Device = 1`，这使我们回到了效率较低的状态。

到目前为止，很明显需要有效地划分二维数据。为什么不使用具有复合索引的[B-tree](https://www.pyblog.xyz/b-tree)呢？复合索引优先考虑索引中的第一列，这会导致对第二列的查询效率低下。这使我们回到了同样的问题，尤其是在需要同时考虑两个维度以进行高效查询时。

## 2\. 空间填充曲线

在二维轴上的`X`和`Y`从 1 到 4。目标是遍历数据并相应地编号（路径），使用空间填充曲线，即波浪线。

![](img/e10d5b9222ef8b6395c63ea05da5622f.png)

从`Y = 1`和`X = 1`开始，当我们遍历到`X = 1`和`Y = 4`时，很明显没有保留局部性（字典序）。点`(1, 4)`和`(1, 3)`之间的距离是 6，对于彼此非常接近的点来说这是一个显著的区别。将这些数据分组到文件中，将无关数据放在一起，并最终按一列排序，而忽略另一列中的信息（回到了起点）。即`X = 2`会导致全扫描。

### 2.1\. Z-Order 曲线 – 直觉

递归的 Z 形模式，也称为 Z-order 曲线，在许多情况下是保留局部性的有效方法。

![](img/a3345e94d210860aac9d0b853b296fe4.png)

Z-order 曲线可以采取多种形状，具体取决于哪个坐标先出现。典型的 Z 形出现在 Y 坐标先出现（最高有效位），左上角是基准。镜像的 Z 形出现在 Y 坐标先出现且左下角是基准时。N 形出现在 X 坐标先出现且左下角是基准时。

Z-order 曲线呈指数增长，下一个大小是二阶曲线，具有 2 位大小的维度。将一阶曲线复制四次并将它们连接起来形成一个连续的曲线。

![](img/85690fe9e578a329f08a4e1fb1383131.png)

点`(1, 4)`和`(1, 3)`之间隔着一个正方形。基于此曲线的 4 个文件，数据不是沿着单一维度分散的。相反，这 4 个文件在两个维度上聚集，使得数据在`X`和`Y`维度上都是选择性的。

### 2.2\. 希尔伯特曲线 – 直觉

希尔伯特曲线是另一种空间填充曲线，其作用与 Z-order 曲线类似，但它不像 Z-order 曲线那样使用 Z 形模式，而是使用更柔和的 U 形模式。与图 9 中的 Z-order 曲线相比，很明显，希尔伯特曲线始终保持相邻数据点之间的相同距离。

![](img/9eab6042310cdd5b97ebe905e551b8ef.png)

Hilbert 曲线也呈指数增长，为此，复制第一阶曲线并将它们连接起来。此外，一些第一阶曲线被旋转以确保互连点不超过 1 个。

![](img/67a62940b7cbf4dace28862209868022.png)

与 Z 曲线（如图 8 中的高阶曲线，图 18 中的更高阶曲线）相比，对于相同面积，Z-Order 曲线在所有级别上都比 Hilbert 曲线长。

![](img/a5a8d190f3ffa03e5c04811474598163.png)

尽管存在许多 Hilbert 曲线的变体，但常见的模式是旋转 90 度并在下一个更高阶中重复该模式。

![](img/99b75ee26435476836731ba11171dd03.png)

Hilbert 曲线遍历数据，确保在 2D 空间中彼此靠近的多维数据点在 1D 线或曲线上也保持靠近，从而在两个维度上保持局部性并提高查询效率。

### 2.3\. Z-Order 曲线和 Hilbert 曲线 – 对比

以一个例子来说明，如果我们查询 `X = 3`，我们只需要搜索 2 个文件。同样，对于 `Y = 3`，搜索也限制在 Z-Order 和 Hilbert 曲线的 2 个文件中。

![](img/63523320d5f3128586945a650af84297.png)

与仅在一维上进行的分层排序不同，数据在两个维度上都是选择性的，这使得多维搜索更有效。

![](img/09f9f392eb8e7c7914b85fbecb4434ed.png)

虽然这两条曲线都提供了类似的优势，但 Z-Order 曲线的主要缺点是：它无法在整个曲线的所有数据点之间保持完美的数据局部性。在图 12 中，请注意索引 8 和 9 之间的数据点距离较远。随着 Z 曲线大小的增加，连接曲线不同部分的数据点之间的距离也增加。

在确保更好的数据局部性方面，Hilbert 曲线比 Z-Order 曲线更受欢迎，而 Z-Order 曲线由于其简单性仍然被广泛使用。

### 2.4\. 使用 Z 值进行优化

在迄今为止的示例中，我们假设 `X` 和 `Y` 值是密集的，这意味着 `X` 和 `Y` 的每一种组合都有一个值。然而，在现实世界的场景中，数据可能是稀疏的，许多 `X, Y` 组合缺失。

![](img/608e1b06aacaf485d3f1fee6014b6cab.png)

文件的数量（前例中的 4 个）并不一定是必须的。以下是使用 Z-Order 和 Hilbert 曲线展示 3 个文件的示例。由于空间填充曲线有效地聚类相关数据点，因此这种优势在一定程度上仍然存在。

![](img/9f833daf8509508b35f0684829c50b96.png)

为了提高效率，我们可以使用 Z 值。如果文件按 Z 值组织，每个文件都有一个最小-最大 Z 值范围。`X` 和 `Y` 的过滤器可以转换为 Z 值，通过限制搜索到基于其 Z 值范围的文件来启用高效的查询。

![](img/61cff2c5563e58936e205c74f13e68c4.png)

考虑一个场景，其中 3 个文件的 min-max Z 值分别为`1 to 5`，`6 to 9`，和`13 to 16`。通过`2 ≤ X ≤ 3`和`3 ≤ Y ≤ 4`进行查询最初需要扫描 2 个文件。然而，如果我们将这些范围转换为它们的 Z 值等效，即`10 ≤ Z ≤ 15`，我们只需要扫描一个文件，因为已知 min-max Z 值。

### 2.5. Z-顺序曲线 – 实现

到目前为止，wkt，Z-顺序排列 2D 对在一维线上。更重要的是，在 2D 平面上彼此靠近的值在 Z-顺序线上仍然彼此靠近。实现目标是推导出从 M 维数据点（Z-顺序不仅限于二维空间，它可以抽象化以在任何数量的维度中工作）保持空间局部性的 Z 值。

Z-顺序位交错是一种技术，它将两个或更多值的位交错，以创建一个一维值，同时保持空间局部性：

![](img/63f571e37a045dc1b527f53ac70e540b.png)

示例：在一个 2D 网格上，4 位值`X = 10`，`Y = 12`，则`X = 1010`，`Y = 1100`，然后交错值`Z = 1110 0100`（`228`）

### 2.5a. Z-顺序曲线 – 碎片

```py
public class ZOrderCurve {

    // Function to interleave bits of two integers x and y
    public static long interleaveBits(int x, int y) {
        long z = 0;
        for (int i = 0; i < 32; i++) {
            z |= (long)((x &amp; (1 << i)) << i) | ((y &amp; (1 << i)) << (i + 1));
        }
        return z;
    }

    // Function to compute the Z-order curve values for a list of points
    public static long[] zOrderCurve(int[][] points) {
        long[] zValues = new long[points.length];
        for (int i = 0; i < points.length; i++) {
            int x = points[i][0];
            int y = points[i][1];
            zValues[i] = interleaveBits(x, y);
        }
        return zValues;
    }

    public static void main(String[] args) {
        int[][] points = { {1, 2}, {3, 4}, {5, 6} };
        long[] zValues = zOrderCurve(points);

        System.out.println("Z-order values:");
        for (long z : zValues) {
            System.out.println(z);
        }
    }
}
```

![参考图片来源 [3]](../Images/9256974963dec83ec77b8600dddc38b1.png)

参考图片来源 [3]

现在我们知道了如何计算 z 顺序键，我们可以使用 z 顺序键来定义要读取的值范围（范围查询），为此，我们必须找到下限和上限。例如：查询矩形：`2 ≤ X ≤ 3`到`4 ≤ Y ≤ 5`，下限是`Z-Order(X = 2, Y = 4) = 100100`，上限是`(X = 3, Y = 5) = 100111`，转换为 Z 顺序值为`36`和`39`。

![参考图片来源 [3]](../Images/640dd662210c03ece572d7743678fdb2.png)

参考图片来源 [3]

然而，基于 Z-顺序键的范围查询并不总是存在于连续的 Z 路径中。例如：查询矩形`1 ≤ X ≤ 3`到`3 ≤ Y ≤ 4`，下限`Z-Order(X = 1, Y = 3) = 001011`，上限是`(X = 3, Y = 4) = 100101`，转换为 Z 顺序值为`11`和`37`——通过子范围优化。

![参考图片来源 [3]](../Images/5b9ce3414715fa60eb0b88a3da093ec5.png)

参考图片来源 [3]

Z-顺序曲线弱化地保留了经纬度邻近性，即两个在物理距离上接近的位置在 Z 曲线之后不一定接近。

### 2.6. Hilbert 曲线 – 实现

从[第 2.2 节](https://www.pyblog.xyz/spatial-index-space-filling-curve#2-2-hilbert-curve-intuition)中，wkt：Hilbert 曲线实现通过递归旋转和变换坐标空间，将 2D 坐标转换为单个标量值，以保持空间局部性。

在代码片段中：`xyToHilbert`函数使用位操作计算这个标量值，而`hilbertToXy`函数反转这个过程。这种方法确保了在 2D 空间中靠近的点在 1D Hilbert 曲线索引中仍然靠近，这使得它对于空间索引很有用。

### 2.6a. Hilbert 曲线 – 碎片

```py
public class HilbertCurve {
    // Rotate/flip a quadrant appropriately
    private static void rot(int n, int[] x, int[] y, int rx, int ry) {
        if (ry == 0) {
            if (rx == 1) {
                x[0] = n - 1 - x[0];
                y[0] = n - 1 - y[0];
            }
            // Swap x and y
            int temp = x[0];
            x[0] = y[0];
            y[0] = temp;
        }
    }

    // Convert (x, y) to Hilbert curve distance
    public static int xyToHilbert(int n, int x, int y) {
        int d = 0;
        int[] ix = { x };
        int[] iy = { y };

        for (int s = n / 2; s > 0; s /= 2) {
            int rx = (ix[0] &amp; s) > 0 ? 1 : 0;
            int ry = (iy[0] &amp; s) > 0 ? 1 : 0;
            d += s * s * ((3 * rx) ^ ry);
            rot(s, ix, iy, rx, ry);
        }

        return d;
    }

    // Convert Hilbert curve distance to (x, y)
    public static void hilbertToXy(int n, int d, int[] x, int[] y) {
        int rx, ry, t = d;
        x[0] = y[0] = 0;
        for (int s = 1; s < n; s *= 2) {
            rx = (t / 2) % 2;
            ry = (t ^ rx) % 2;
            rot(s, x, y, rx, ry);
            x[0] += s * rx;
            y[0] += s * ry;
            t /= 4;
        }
    }

    public static void main(String[] args) {
        int n = 16; // size of the grid (must be a power of 2)
        int x = 5;
        int y = 10;
        int d = xyToHilbert(n, x, y);
        System.out.println("The Hilbert curve distance for (" + x + ", " + y + ") is: " + d);

        int[] point = new int[2];
        hilbertToXy(n, d, point, point);
        System.out.println("The coordinates for Hilbert curve distance " + d + " are: (" + point[0] + ", " + point[1] + ")");
    }
}
```

### 2.7. Z-Order 曲线和 Hilbert 曲线 – 总结

使用方法：将数据点和它们的 Z-order 键/Hilbert 键（让我们称其为 Z 和 H 键）插入到一个一维的层次索引结构中，例如[B-Tree](https://www.pyblog.xyz/b-tree)或 Quad-Tree。对于范围查询或最近邻查询，将搜索条件转换为 Z/H 键或键的范围。检索后，根据需要进一步过滤结果，以移除任何垃圾值。

总结：空间填充曲线，如 Z-Order/Hilbert 索引，是查询高维数据的有力技术，尤其是在数据量增长时。通过将多个维度的位组合成一个单一值，空间填充曲线索引保留了空间局部性，从而实现了高效的数据索引和检索。

然而，正如[第 2.5 节](https://www.pyblog.xyz/spatial-index-space-filling-curve#2-5-z-order-curve-implementation)中所示，Z-Order 曲线上的大跳跃可能会影响某些类型的查询（与 Hilbert 曲线[第 2.2 节](https://www.pyblog.xyz/spatial-index-space-filling-curve#2-2-hilbert-curve-intuition)相比更好）。Z-Order 索引的成功依赖于数据的分布和基数。因此，评估数据的性质、查询模式、性能需求和索引策略的限制是至关重要的。

### 3. 参考文献

除非另有说明，所有图像均为作者所有

```py
1\. "Programming the Hilbert curve" (American Institue of Physics (AIP) Conf. Proc. 707, 381 (2004)).
2\. Wikipedia. "Z-order curve," [Online]. Available: https://en.wikipedia.org/wiki/Z-order_curve.
3\. Amazon Web Services, "Z-order indexing for multifaceted queries in Amazon DynamoDB – Part 1," [Online]. Available: https://aws.amazon.com/blogs/database/z-order-indexing-for-multifaceted-queries-in-amazon-dynamodb-part-1/. [Accessed: 10-Jun-2024].
4\. N. Chandra, "Z-order indexing for efficient queries in Data Lake," Medium, 20-Sep-2021\. [Online]. Available: https://medium.com/@nishant.chandra/. [Accessed: 10-Jun-2024]z-order-indexing-for-efficient-queries-in-data-lake-48eceaeb2320\. [Accessed: 10-Jun-2024].
5\. YouTube, "Z-order indexing for efficient queries in Data Lake," [Online]. Available: https://www.youtube.com/watch?v=YLVkITvF6KU. [Accessed: 10-Jun-2024].
```
