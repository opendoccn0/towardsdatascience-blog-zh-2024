# 空间索引：网格系统

> 原文：[`towardsdatascience.com/spatial-index-grid-systems-f02880fb147a`](https://towardsdatascience.com/spatial-index-grid-systems-f02880fb147a)

![图片](img/f10c3a421e09e236409aaec8cd8c2057.png)

这篇文章是 [Stomping Grounds: Spatial Indexes](https://medium.com/towards-data-science/spatial-index-space-filling-curves-e67baec2186a) 的续篇，但如果你错过了第一部分，也不要担心——你在这里仍然会发现许多新的见解。

## 3. GeoHash

[GeoHash](https://en.wikipedia.org/wiki/Geohash)：由 Gustavo Niemeyer 于 2008 年发明，它将地理位置编码成一个由字母和数字组成的短字符串。它是一个分层空间数据结构，使用 Z-order 曲线将空间细分为网格形状的桶（[第二部分](https://medium.com/towards-data-science/spatial-index-space-filling-curves-e67baec2186a)）。

### 3.1. GeoHash – 直觉

地球是圆的，或者更准确地说，是一个椭球体。地图投影是一组将地球表示在平面上的变换。在地图投影中，地球表面的位置坐标（纬度和经度）被转换到平面上的坐标。GeoHash 使用 [等角投影](https://en.wikipedia.org/wiki/Equirectangular_projection)。

![图片](img/5d6125fe23248a4edef131dfcaacd635.png)

GeoHash 的核心只是巧妙地使用了 Z-order 曲线。将地图投影（矩形）分成两个相等的矩形，每个矩形由唯一的位字符串标识。

![图片](img/b997eebe3dc8cac83494a8eb3fa9839f.png)

观察：X 轴和 Y 轴上的分割在位字符串之间交错。例如：一个任意的位字符串 `01110 01011 00000`，遵循：

![图片](img/b34c68c5453eeb28e5c69852ee90c3e8.png)

通过进一步将此编码为 Base32 (`0123456789bcdefghjkmnpqrstuvwxyz`)，我们将一个唯一的字符串映射到网格中的一个象限，并且具有相同前缀的象限彼此更接近；例如，`000000` 和 `000001`。到目前为止，我们知道交错排列可以生成 Z-order 曲线。

![图片](img/9259b9c5165b8bfe6e71fda07862ad60.png)

更高的级别（更高阶的 z 曲线）导致更高的精度。GeoHash 算法可以迭代重复以提高精度。这是 GeoHash 的一个酷特性，增加字符数量可以提高位置的精度。

![图片](img/29a16154c8e80b37c552068d4b725411.png)

尽管 GeoHash 的实现简单且应用广泛，但它继承了 Z-order 曲线的缺点（[第 2.5 部分](https://medium.com/towards-data-science/spatial-index-space-filling-curves-e67baec2186a)）：弱化保留经纬度邻近性；并不总是保证物理上接近的位置在 Z 曲线上也接近。

此外，还有[equirectangular projection](https://en.wikipedia.org/wiki/Tissot%27s_indicatrix)的使用，其中地图被划分为相等的子空间，导致表面面积不均/不成比例，尤其是在两极（北半球和南半球）。然而，还有像[Geohash-EAS](https://www.researchgate.net/publication/328727378_GEOHASH-EAS_-_A_MODIFIED_GEOHASH_GEOCODING_SYSTEM_WITH_EQUAL-AREA_SPACES)（等面积空间）这样的替代方案。

### 3.2\. 地理哈希 – 实现

将地理位置（纬度，经度）转换为字符的紧凑字符串，反之亦然：

+   将纬度和经度转换为二进制字符串。

+   交错纬度和经度的二进制字符串。

+   地理哈希：将交错二进制字符串转换为 base32 字符串。

### 3.2a. 地理哈希编码器 – 段落

```py
public class GeohashEncoder {

    public static String encodeGeohash(double latitude, double longitude, int precision) {
        // 1\. Convert Lat and Long into a binary string based on the range.
        String latBin = convertToBinary(latitude, -90, 90, precision * 5 / 2);
        String lonBin = convertToBinary(longitude, -180, 180, precision * 5 / 2);

        // 2\. Interweave the binary strings.
        String interwovenBin = interweave(lonBin, latBin);

        // 3\. Converts a binary string to a base32 geohash.
        String geohash = binaryToBase32(interwovenBin);

        return geohash.substring(0, precision);
    }

    private static String convertToBinary(double value, double min, double max, int precision) {
        StringBuilder binaryStr = new StringBuilder();
        for (int i = 0; i < precision; i++) {
            double mid = (min + max) / 2;
            if (value >= mid) {
                binaryStr.append('1');
                min = mid;
            } else {
                binaryStr.append('0');
                max = mid;
            }
        }
        return binaryStr.toString();
    }

    private static String interweave(String str1, String str2) {
        StringBuilder interwoven = new StringBuilder();
        for (int i = 0; i < str1.length(); i++) {
            interwoven.append(str1.charAt(i));
            interwoven.append(str2.charAt(i));
        }
        return interwoven.toString();
    }

    private static String binaryToBase32(String binaryStr) {
        String base32Alphabet = "0123456789bcdefghjkmnpqrstuvwxyz";
        StringBuilder base32Str = new StringBuilder();
        for (int i = 0; i < binaryStr.length(); i += 5) {
            String chunk = binaryStr.substring(i, Math.min(i + 5, binaryStr.length()));
            int decimalVal = Integer.parseInt(chunk, 2);
            base32Str.append(base32Alphabet.charAt(decimalVal));
        }
        return base32Str.toString();
    }

    public static void main(String[] args) {
        double latitude = 37.7749;
        double longitude = -122.4194;
        int precision = 5;
        String geohash = encodeGeohash(latitude, longitude, precision);
        System.out.println("Geohash: " + geohash);
    }
}
```

### 3.3\. 地理哈希 – 结论

类似于[第 2.7 节](https://medium.com/towards-data-science/spatial-index-space-filling-curves-e67baec2186a)（Z 值的索引），地理哈希将纬度和经度转换成一个单一、可排序的字符串，简化了空间数据管理。数据库中常用[B 树](https://www.pyblog.xyz/b-tree)或搜索树，如 GiST/SP-GiST（通用搜索树）索引来进行地理哈希索引。

前缀搜索：相邻位置共享相同的地理哈希前缀，通过在地理哈希列上执行前缀搜索来高效地过滤位置。

邻域搜索：为目标位置及其邻居生成地理哈希，以快速检索附近的点。这也扩展到区域搜索：计算覆盖特定区域的地理哈希范围，并执行范围查询以找到该区域内所有相关的点。

流行数据库，如[ClickHouse](https://clickhouse.com/docs/en/sql-reference/functions/geo/geohash)、[MySQL](https://dev.mysql.com/doc/refman/8.4/en/spatial-geohash-functions.html)、[PostGIS](https://postgis.net/docs/ST_GeoHash.html)、[BigQuery](https://cloud.google.com/bigquery/docs/reference/standard-sql/geography_functions#st_geohash)、[RedShift](https://docs.aws.amazon.com/redshift/latest/dg/ST_GeoHash-function.html)等，都提供了内置的地理哈希函数。并且已经开发了许多变体，如[64 位地理哈希](https://github.com/yinqiwen/geohash-int)和[Hilbert-地理哈希](https://ntnuopen.ntnu.no/ntnu-xmlui/handle/11250/2404058)。

交互式地理哈希可视化：[/geohash](https://www.pyblog.xyz/geohash)

## 4\. Google S2

### 4.1\. S2 – 直觉

谷歌的 S2 库在 10 多年前发布，并没有得到应有的关注，直到 2017 年，谷歌宣布发布了开源的 C++ [s2geometry 库](https://github.com/google/s2geometry)。使用希尔伯特曲线（[第 2.2 节](https://medium.com/towards-data-science/spatial-index-space-filling-curves-e67baec2186a)）和立方体面（球形）投影，而不是 geohash 的 Z-顺序曲线和平面投影；S2 解决了（在一定程度上）Z-顺序曲线的大跳跃（[第 2.5 节](https://medium.com/towards-data-science/spatial-index-space-filling-curves-e67baec2186a)）问题，以及与平面投影相关的面积不均匀问题。

S2 的核心是将球体分层分解为 "单元格"；这是通过使用 [四叉树](https://www.pyblog.xyz/quadtree) 实现的，其中每个象限递归地细分为四个相等的子单元格，而希尔伯特曲线的使用与四叉树的叶节点中心紧密相连。

### 4.2\. S2 – 实现

解决方案的概述是：

+   将球体包含在立方体中

+   将点(s) `p` 投影到立方体上

+   在每个立方体面（6 个面）上构建四叉树/希尔伯特曲线

+   为包含点(s) `p` 投影的四叉树单元格分配 ID

从输入 [坐标](https://en.wikipedia.org/wiki/Geographic_coordinate_system#Latitude_and_longitude) 开始，纬度（度数：-90° 到 +90°。弧度：-π/2 到 π/2）和经度（-180° 到 +180°。弧度：0 到 2π）。并且 [WGS84](https://en.wikipedia.org/wiki/World_Geodetic_System) 是在 [地心坐标系](https://en.wikipedia.org/wiki/Earth-centered,_Earth-fixed_coordinate_system) 中常用的一个标准。

### 4.2.1\. (经度, 纬度) 到 (X,Y,Z)

将 `p = (latitude,longitude) => (x,y,z)` 转换为 XYZ 坐标系统（`x = [-1.0, 1.0], y = [-1.0, 1.0], z = [-1.0, -1.0]`），基于单位球体上的坐标（单位半径），这与 [地心，固定地球坐标系](https://en.wikipedia.org/wiki/Earth-centered,_Earth-fixed_coordinate_system) 类似。

![](img/08fcd4c239aac5d7f1a2175915acbf57.png)

其中，`(x, y, z)`：X 轴在纬度 0°，经度 0°（赤道和本初子午线的交点），Y 轴在纬度 0°，经度 90°（赤道和 90°E 子午线的交点），Z 轴在纬度 90°（北极），高度（图 25 中的 `PM`）= 到参考椭球体/球体的高度（对于一个圆形行星的近似值为零）

### 4.2.2\. (X,Y,Z) 到 (面,U,V)

为了将 `(x,y,z)` 映射到 `(face, u,v)`，立方体的每个面都投影到球体上。这个过程类似于 [UV 映射](https://en.wikipedia.org/wiki/UV_mapping)：将 3D 模型表面投影到 2D 坐标空间中。其中 `u` 和 `v` 表示二维平面的轴。在这种情况下，`U,V` 代表立方体一个面上的点的位置。

可以简单地将投影想象成一个由立方体包围的单位球体。从球体的中心发出一条射线，以获得球面上点的投影到立方体的 6 个面上，即球体被投影到立方体上。

![参考图像来源 [10]](../Images/0a720f19ac8f460ca76eecafb1169768.png)

参考图像来源 [10]

`face` 表示球面上一个点映射到 6 个（0 到 5）立方体面的哪一个。图 27 显示了投影后的立方体的 6 个面（[立方体映射](https://en.wikipedia.org/wiki/Cube_mapping)）。对于单位球体，对于每个面，点 `u,v = (0,0)` 代表面的中心。

![](img/5c7fd9c59236e2e1005d283dc3754b93.png)

这里明显的问题是，线性投影导致立方体上具有相同面积的单元格在球体上有不同的尺寸（长度和面积失真），最高面积与最低面积的比率为 `5.2`（立方体上的面积可以是球面上相应距离的 5.2 倍长或短）。

### 4.2.2a. S2 FaceXYZ 到 UV – 程序片段

```py
public static class Vector3 {
    public double x;
    public double y;
    public double z;

    public Vector3(double x, double y, double z) {
        this.x = x;
        this.y = y;
        this.z = z;
    }
}

public static int findFace(Vector3 r) {
    double absX = Math.abs(r.x);
    double absY = Math.abs(r.y);
    double absZ = Math.abs(r.z);

    if (absX >= absY &amp;&amp; absX >= absZ) {
        return r.x > 0 ? 0 : 3;
    } else if (absY >= absX &amp;&amp; absY >= absZ) {
        return r.y > 0 ? 1 : 4;
    } else {
        return r.z > 0 ? 2 : 5;
    }
}

public static double[] validFaceXYZToUV(int face, Vector3 r) {
    switch (face) {
        case 0:
            return new double[]{r.y / r.x, r.z / r.x};
        case 1:
            return new double[]{-r.x / r.y, r.z / r.y};
        case 2:
            return new double[]{-r.x / r.z, -r.y / r.z};
        case 3:
            return new double[]{r.z / r.x, r.y / r.x};
        case 4:
            return new double[]{r.z / r.y, -r.x / r.y};
        default:
            return new double[]{-r.y / r.z, -r.x / r.z};
    }
}

public static void main(String[] args) {
    Vector3 r = new Vector3(1.0, 2.0, 3.0);
    int face = 0;
    double[] uv = validFaceXYZToUV(face, r);
    System.out.println("u: " + uv[0] + ", v: " + uv[1]);
}
```

立方体的 `Face` 是最大的绝对 X,Y,Z 分量，当分量是负值时，使用背面。

![](img/6c845d86b8a651c3d042ff652e41535a.png)

通过使用其他两个 X, Y, Z 分量（除了面的最大分量）并将其除以最大分量，将 `face` 和 XYZ 映射到 UV，得到一个介于 `[-1, 1]` 之间的值。此外，立方体的某些面被转置（负值）以产生立方体上的单个连续希尔伯特曲线。

### 4.2.3\. (Face,U,V) 到 (Face,S,T)

ST 坐标系是 UV 的扩展，增加了一个非线性变换层，以解决（面积保持）球面表面积与立方体单元格映射的不成比例问题。如果没有这个，靠近立方体面边缘的单元格会比靠近立方体面中心的单元格小。

![](img/99b713dfc68f00d23e67ad59b651945b.png)

S2 使用二次投影将 `(u,v)` 转换为 `(s,t)`。比较 `tan` 和二次投影：tan 投影具有最小的面积/距离失真。然而，二次投影，它是 tan 投影的近似，速度更快，几乎与切线投影一样好。

![](img/6e9e539e32618cbeaa0bb4e0b05244cc.png)

`Cell → Point` 和 `Point → Cell` 表示从 (U, V) 到 (S, T) 坐标以及相反方向的转换。

![](img/8798a965e4a06d05f7b58820b56eeb9f.png)

对于二次变换：应用平方根变换；sqrt(1 + 3 * u) 并保持网格单元格的均匀性

### 4.2.3a. S2 UV 到 ST – 程序片段

```py
public static double uvToST(double u) {
    if (u >= 0) {
        return 0.5 * Math.sqrt(1 + 3 * u);
    } else {
        return 1 - 0.5 * Math.sqrt(1 - 3 * u);
    }
}

public static void main(String[] args) {
    // (u, v) values in the range [-1, 1]
    double u1 = 0.5;
    double v1 = -0.5;

    // Convert (u, v) to (s, t)
    double s1 = uvToST(u1);
    double t1 = uvToST(v1);

    System.out.println("For (u, v) = (" + u1 + ", " + v1 + "):");
    System.out.println("s: " + s1);
    System.out.println("t: " + t1);
}
```

### 4.2.4\. (Face,S,T) 到 (Face,I,J)

IJ 坐标是离散的 ST 坐标，将 ST 平面划分为 `230× 230`，即 S2 中的 i 和 j 坐标从 `0` 到 `230- 1`。并且代表立方体面上叶单元格（最低级单元格）的两个维度。

为什么是 230？i 和 j 坐标各自使用 30 比特表示，这为 i 和 j 坐标提供了 `230` 个不同的值（地球上的每个平方厘米），这个大范围允许在立方体面的每个面上进行精确定位（高空间分辨率）。独特单元格的总数是 `6 x (230× 230)`。

![图片](img/df862ae1bd5dd2ec43abc5f1bc31c844.png)

### 4.2.5. (Face,I,J)到 S2 Cell ID

每个立方体面的分层细分为 4 个相等的象限，这要求使用希尔伯特空间填充曲线（[第 2.2 节](https://www.pyblog.xyz/spatial-index-space-filling-curve#2-2-hilbert-curve-intuition)）：沿着希尔伯特空间填充曲线枚举单元格。

![图片](img/ce51f65b16aaf79406580878f4a30f25.png)

希尔伯特曲线保持空间局部性，这意味着，在立方体面/表面上接近的值，在希尔伯特曲线位置上是数值上接近的（如图 31 – 级别 3 的插图）。

转换：希尔伯特曲线将立方体面上的 IJ 坐标位置从 2D 转换为 1D，并给出一个 `60` 比特整数（ `0 to 2⁶⁰`）。

### 4.2.5a. S2 IJ 到 S2 Cell ID – 碎片

```py
public class S2CellId {
    private static final long MAX_LEVEL = 30;
    private static final long POS_BITS = 2 * MAX_LEVEL + 1;
    private static final long FACE_BITS = 3;
    private static final long FACE_MASK = (1L << FACE_BITS) - 1;
    private static final long POS_MASK = (1L << POS_BITS) - 1;

    public static long faceIjToCellId(int face, int i, int j) {
        // Face Encoding
        long cellId = ((long) face) << POS_BITS;
        // Loop from MAX_LEVEL - 1 down to 0
        for (int k = MAX_LEVEL - 1; k >= 0; --k) {
            // Hierarchical Position Encoding
            int mask = 1 << k;
            long bits = (((i &amp; mask) != 0) ? 1 : 0) << 1 | (((j &amp; mask) != 0) ? 1 : 0);
            cellId |= bits << (2 * k);
        }
        return cellId;
    }

    public static void main(String[] args) {
        int face = 2; 
        int i = 536870912;
        int j = 536870912;

        long cellId = faceIjToCellId(face, i, j);
        System.out.println("S2 Cell ID: " + cellId);
    }
}
```

**S2 Cell ID** 用一个 `64` 比特整数表示，

![图片](img/5c5265ea01eeb5968f96c69c32777dee.png)

+   左侧的 `3` 比特用于表示立方体面 `[0-5],`

+   接下来的 `60` 比特表示希尔伯特曲线的位置，

+   有 `[0-30]` 个级别；每个更高阶/级别使用两个比特，后面跟着一个尾随的 `1` 比特，这是一个标记，用于识别单元格的级别（通过位置）。

+   最后几位用 0 填充

```py
fffpppp...pppppppp1  # Level 30 cell ID
fffpppp...pppppp100  # Level 29 cell ID
fffpppp...pppp10000  # Level 28 cell ID
...
...
...
fffpp10...000000000  # Level 1 cell ID
fff1000...000000000  # Level 0 cell ID
```

注意尾随 `1` 和填充 `0` 的位置，与级别相关。

**S2 Tokens** 是 S2 Cell IDs（uint64）的字符串表示，这可以更方便地用于存储。

### 4.2.5b. S2 Cell ID 到 S2 Token – 碎片

```py
public static String cellIdToToken(long cellId) {
    // The zero token is encoded as 'X' rather than as a zero-length string
    if (cellId == 0) {
        return "X";
    }

    // Convert cell ID to a hex string and strip any trailing zeros
    String hexString = Long.toHexString(cellId).replaceAll("0*$", "");
    return hexString;
}

public static void main(String[] args) {
    long cellId = 3383821801271328768L; // Given example value

    // Convert S2 Cell ID to S2 Token
    String token = cellIdToToken(cellId);

    System.out.println("S2 Cell ID: " + cellId);
    System.out.println("S2 Token: " + token);
}
```

它与 Geohash 类似，然而，来自高阶 S2 Token 的前缀不会产生一个父级低阶 Token，因为 S2 单元格 ID 中的尾随 1 比特不会正确设置。通过将 ID 编码为基 16（十六进制）字符串将 S2 Cell ID 转换为 S2 Token。

### 4.3. S2 – 结论

Google 的 S2 通过将球体通过希尔伯特曲线和立方体面（球面）投影的组合分层分解为单元格，提供空间索引。这种方法减轻了 Z-order 曲线中存在的某些空间局部性问题，并提供了更平衡的表面积表示。S2 使用（面，u，v）坐标、二次投影和希尔伯特空间填充曲线，确保高效和精确的空间索引。

![图片](img/b8ae3150475be8799be6e29505312da8.png)

以一个优点和一个缺点结束，S2 提供了低至 `0.48 cm²` 的细胞大小（级别 30）的高分辨率，但覆盖给定多边形所需的单元格数量并不是最好的。这使得它成为讨论 Uber 的[H3](https://www.uber.com/en-CA/blog/h3/)的好过渡。问题是，[为什么是六边形？](https://www.pyblog.xyz/cartograms-documentation#hexagonsvssquares)

## 5. 参考文献

除非另有说明，所有图片均为作者所有

```py
6\. Christian S. Perone, "Google's S2, geometry on the sphere, cells and Hilbert curve," in Terra Incognita, 14/08/2015, https://blog.christianperone.com/2015/08/googles-s2-geometry-on-the-sphere-cells-and-hilbert-curve/. [Accessed: 12-Jun-2024].
7\. B. Feifke, "Geospatial Indexing Explained," Ben Feifke, Dec. 2022\. [Online]. Available: https://benfeifke.com/posts/geospatial-indexing-explained/. [Accessed: 12-Jun-2024].
8\. "S2 Concepts," S2 Geometry Library Documentation, 2024\. [Online]. Available: https://docs.s2cell.aliddell.com/en/stable/s2_concepts.html. [Accessed: 13-Jun-2024].
9\. "Geospatial Indexing: A Look at Google's S2 Library," CNIter Blog, Mar. 2023\. [Online]. Available: https://cniter.github.io/posts/720275bd.html. [Accessed: 13-Jun-2024].
10\. "S2 Geometry Library," S2 Geometry, 2024\. [Online]. Available: https://s2geometry.io/. [Accessed: 13-Jun-2024].
```
