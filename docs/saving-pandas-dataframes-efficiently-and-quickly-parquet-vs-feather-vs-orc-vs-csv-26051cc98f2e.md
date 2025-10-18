# 高效快速保存 Pandas DataFrame – Parquet vs Feather vs ORC vs CSV

> 原文：[`towardsdatascience.com/saving-pandas-dataframes-efficiently-and-quickly-parquet-vs-feather-vs-orc-vs-csv-26051cc98f2e`](https://towardsdatascience.com/saving-pandas-dataframes-efficiently-and-quickly-parquet-vs-feather-vs-orc-vs-csv-26051cc98f2e)

### 优化

![混合数据的输出文件大小 - 作者图像](img/5b7873414756f7492ea83c93b3e8c248.png)

混合数据的输出文件大小 – 作者图像

**随着产生的数据量的不断增长，不可避免地需要高效且快速地存储和重新加载这些数据。**

**CSV 长期以来一直是首选的支柱。然而，有许多更好的替代方案，专门设计用来直接处理表格数据的存储和高效重新加载。**

**那么，如果你仍然使用 CSV 格式存储数据表，你将失去多少？你应该考虑哪种替代方案？**

* * *

## 简介

当涉及到存储表格数据时，理想的情况是：

+   快速写入

+   快速阅读

+   低内存使用

+   低存储需求

+   压缩选项良好

有一个选项可以只读取部分数据，而不必加载整个数据集，这将是对上述内容的绝佳补充。

因此，上述列表将构成测试一些更广泛使用的方法对这些因素的基线。具体来说：

+   CSV

+   Feather

+   Parquet

+   ORC

## 存储方法的简要概述

本节将简要概述本文中将使用的每种存储方法。这是一个简单的入门，没有更多。

### CSV

![由 Mika Baumeister 在 Unsplash 上的照片](img/0fd6f94ee77f218b92d7a72ab48b9164.png)

由[Mika Baumeister](https://unsplash.com/@kommumikation?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/white-printing-paper-with-numbers-Wpnoqo2plFA?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

CSV（逗号分隔值）可能是（仍然！）存储表格数据最广泛使用的方法之一。

正如其名所示，每一行是一系列由逗号分隔的值。每个逗号分隔符表示一个新列，每行的新行表示一个新行。非常简单。

没有一种简单的方法可以读取部分数据，特别是关于列的数据。因此，通常必须读取所有数据才能访问存储数据的小部分。

此外，尽管“逗号分隔值”这个名字暗示了一个一致的标准，但实际上并非如此。半角分号、制表符，甚至空格经常被用作分隔符。

不提及其他潜在的不一致性，如字符编码和标题行的处理。所有这些都使得实现高效且可重复的编码和解码方法变得更加困难。

### Feather

![由 Jenelle 在 Unsplash 上的照片](img/bba59d38bfc680c7e2787ebb394a7785.png)

由 [Jenelle](https://unsplash.com/@jenellehayes?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/person-holding-a-feather-under-blue-sky-K2SXdKPEhcg?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 拍摄的照片

[Feather 文件格式](https://arrow.apache.org/docs/python/feather.html) 是：

> …这是一个用于存储 Arrow 表或数据框（来自 Python 或 R 等语言）的可移植文件格式，它内部使用 [Arrow IPC 格式](https://arrow.apache.org/docs/python/ipc.html#ipc)。Feather 是在 Arrow 项目早期创建的，作为为 Python (pandas) 和 R 提供快速、语言无关的数据框存储的证明概念。Feather 有两种文件格式版本
> 
> –[arrow.apache.org](https://arrow.apache.org/docs/python/feather.html)

事实上，它是一个二进制格式，用于保存原始的 Arrow 数据：

> Apache Arrow 定义了一种与语言无关的列式内存格式，用于平面和分层数据，旨在在现代硬件（如 CPU 和 GPU）上进行高效的分析操作。Arrow 内存格式还支持零拷贝读取，以实现闪电般的数据访问，而无需序列化开销。
> 
> –[arrow.apache.org](https://arrow.apache.org/)

从本质上讲，它满足了众多条件：

+   只能读取特定列（即列式存储格式）

+   多线程

+   GPU 使用

+   压缩：zstd 或 lz4

### Parquet

![Gerd Altmann 从 Pixabay 提供的图片](img/8c03056c5777333b1dc49f96a7b36a4a.png)

图片由 [Gerd Altmann](https://pixabay.com/users/geralt-9301/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=91771) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=91771)

[Apache Parquet](https://parquet.apache.org/) 是：

> …这是一个开源的、面向列的数据文件格式，旨在高效地存储和检索数据。它提供了高性能的压缩和编码方案，以处理大量复杂数据，并且被许多编程语言和数据分析工具所支持。
> 
> –[parquet.apache.org](https://parquet.apache.org/)

可以公平地说，Parquet 比 Feather 更“功能丰富”（这里就不详细说明了），并且在大数据领域通常被更广泛地使用。然而，在基本使用层面上，它们相当相似。

+   只能读取特定列（即列式存储格式）

+   多线程

+   GPU 使用

+   压缩：snappy、gzip、brotli、lz4 和 zstd

### ORC (优化行列式)

![Jim Cooper 从 Pixabay 提供的图片](img/87e6e6990ffc191f077e02e6963d6700.png)

图片由 [Jim Cooper](https://pixabay.com/users/jcoope12-17392968/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=9093826) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=9093826)

这是一个有趣的特点。

大约在 2013 年与 Parquet 同时发布，[ORC](https://orc.apache.org/docs/)是另一种基于列的文件格式。它已被 Facebook 等大型机构采用，甚至有如下说法：

> Facebook 使用 ORC 在他们的数据仓库中[保存数十 PB](https://s.apache.org/fb-scaling-300-pb)并证明 ORC 比 RC File 或 Parquet[显著更快](https://s.apache.org/presto-orc)。
> 
> –[orc.apache.org](https://orc.apache.org/docs/)

现在，应该注意的是，ORC 通常与[Hadoop](https://hadoop.apache.org/)和[Hive](https://hive.apache.org/)一起使用，因此在我们这里更基本的用法中，将很有趣地看到与 Parquet 和 Feather 相比会发生什么。

+   只能读取特定列（即列式存储格式）

+   多线程

+   GPU 使用情况

+   压缩：snappy，zlib，lz4 和 zstd

## 计划

计划基本上是使用 Pandas 库对这些不同的存储方法进行实际比较。

### 主要比较

比较将基于五个因素：

+   最终保存的文件大小

+   写入速度

+   读取速度

+   读取时使用的 RAM

+   写入时使用的 RAM

这将适用于所有格式，以及该特定文件格式可用的所有压缩方法：

**CSV** – 无压缩，bz2，gzip，tar，xz，zip，zstd **Feather** – 无压缩，lz4，zstd **Parquet** – 无压缩，brotli，gzip，lz4，snappy，zstd **ORC** – 无压缩，lz4，snappy，zlib，zstd

**注意：**所有压缩算法都将使用 Pandas 默认设置的设置。在某些情况下，可以进行微调，但本文不会涉及这一点。

### 进一步调查

自 Pandas 2 发布以来，可以使用 PyArrow 数据类型在 DataFrame 中，而不是 Pandas 1 版本中标准的 NumPy 数据类型。

> 我们还将了解 Pandas 2.0 中可用的新的 PyArrow 数据类型是否会产生影响...

这在保存和读取数据时会产生影响吗？我们将找出答案。

## 数据

为各种测试生成了虚拟数据。它故意选择较大的数据量，导致保存为纯 CSV 时 DataFrame 的大小约为 2GB。

此外，还将调查数据类型的混合：

### DataFrame 1 – 混合（浮点数，字符串和布尔值）

100000 行和 1200 列未压缩 CSV – 2.27GB

分别有 400 列的浮点数，字符串和布尔值

### DataFrame 2— 仅浮点数

100000 行和 1200 列未压缩 CSV – 2.18GB

从 0 到 100 的随机均匀分布中提取：

```py
floats_array = np.random.default_rng().uniform(low=0,high=100,size=[rows,cols])
```

### DataFrame 3— 仅字符串

100000 行和 600 列未压缩 CSV – 1.98GB

字符串被生成为一个 MD5 哈希，用于浮点数数组中的浮点数，任何存在的"7"都将被空格替换。

**注意：**此 DataFrame 的列数是先前 DataFrames 的一半，因为字符串占用更多空间。然而，最终文件大小大致相同。

```py
string_array[:,i] = df_floats.iloc[:,i].apply(lambda x: hashlib.md5(str(x).encode('utf-8')).hexdigest().replace("7"," ")).to_numpy()
```

### DataFrame 4— 仅布尔值

100000 行和 6000 列未压缩 CSV – 3.30GB

```py
bool_array = np.random.choice(a=[False, True], size=(rows, cols))
```

***注意：**这个 DataFrame 的列数比之前的 DataFrame 多得多，因为布尔值不占用太多空间。最终文件大小实际上比之前的 DataFrame 大 50%。*

## 测试平台

为了透明起见，这是运行本文中所有测试的计算机的配置：

**CPU** – Intel i7–4790K **RAM** – 20GB（所有测试都保持在 RAM 内，没有使用交换空间） **GPU** – EVGA GeForce GTX 1070 FTW **SSD** – WD SN850 1TB（NVMe） **OS** – Arch Linux

这应该会在查看结果时提供一个大致的基准。

## 测试 – 混合数据

初始时，测试将很广泛，并展示所有方法与混合数据集（浮点数 + 字符串 + 布尔值）之间的比较。

然后，我们将深入到后续部分中表现最好的格式的更具体测试。

***注意：**一般来说，所有 RAM 统计信息和读写时间都会因在实时系统上测试而略有变化。*

*特别是关于 RAM，结果通常是可靠的，因为我能够通过系统应用程序监控实际使用情况作为比较。任何小的或负的 RAM 使用值基本上可以视为零。*

### 所有方法 – 文件大小 – 混合数据

![保存的文件大小 - 所有方法 - 编写测试 – 图像由作者提供](img/5b7873414756f7492ea83c93b3e8c248.png)

**保存的文件大小** – 所有方法 – 编写测试 – 图像由作者提供

在生成文件大小方面，如果使用压缩方法，似乎所有格式都是相对可比的。然而，如果你打算完全不使用压缩方法，使用除 CSV 以外的任何格式显然是一个显著的优势。

让我们看看读写速度和 RAM 使用情况是否会改变这一情况。

### 所有方法 -执行时间 – 混合数据

![执行时间 - 所有方法 - 编写测试 – 图像由作者提供](img/440c20d824dedad3defb3e91c07b6385.png)

**执行时间** – 所有方法 – 编写测试 – 图像由作者提供

![执行时间 - 所有方法 - 读取测试 – 图像由作者提供](img/a91a4436cbb7cfa4635f3780e4541eab.png)

**执行时间** – 所有方法 – 读取测试 – 图像由作者提供

执行时间正是 CSV 开始显示出其低效的地方。如此之低效，以至于（在排除 brotli 和 gzip 的 parquet 测试之外）通常（至少）比其他所有方法慢四倍来写入，并且（至少）慢两倍来读取。

如上简要提到的，brotli 和 gzip 算法在写入速度方面也极其缓慢。

### 所有方法 – RAM 使用 – 混合数据

![RAM 使用 - 所有方法 - 编写测试 – 图像由作者提供](img/19622c7bf446de61e16601665aff66fb.png)

**RAM 使用** – 所有方法 – 编写测试 – 图像由作者提供

![RAM 使用 - 所有方法 - 读取测试 – 图像由作者提供](img/6ace03578f878dda8c2c2cfd821fc03b.png)

**RAM 使用** – 所有方法 -读取测试 – 图像由作者提供

RAM 使用情况很有趣。CSV 表现非常好。如果你有非常严格的 RAM 要求，而执行时间不是问题，这一点值得注意。

然而，这里有一些值得注意的结果。未压缩的 feather 在读写方面都是顶级表现者。

在压缩方面，feather 和 orc 在读写方面表现相似。parquet 通常在写入方面表现优异，但在某些情况下，在读取操作中过度使用 RAM。

### 混合数据 – 总结

考虑到混合数据的所有因素，实际上有一些非常有趣的结果。

**CSV 应该被忽略**

与其他方法相比，CSV 几乎没有使用价值，主要因为与其他方法相比执行速度极慢。

唯一的例外是如果你有非常严格的 RAM 要求。

**ZSTD 是优越的压缩方法**

从结果中可以非常明显地看出，无论使用哪种文件类型，ZSTD 都是出色的压缩方法。

无论你查看哪个指标，它都表现良好。它具有一些最高的压缩比率，同时执行速度快，并且使用相对较小的 RAM 量。

## **继续…**

在接下来的几节中，我们将更深入地探讨具体细节。CSV 也不会出现，因为我认为它已经出局了。这也使图表更清晰！

具体来说，以下将予以考虑：

1.  数据类型是否重要？将分别测试充满浮点数、字符串和布尔值的 DataFrame，以查看这与混合数据相比如何。

1.  Pandas 2.x 包含使用 "PyArrow" 数据类型的可能性。这与迄今为止使用的 "Numpy" 数据类型相比如何？

## 数据类型是否重要？

从上一节的第一点开始，让我们找出在 DataFrame 中使用特定数据时，任何文件格式是否有任何优势或劣势。

### 文件大小

![保存的文件大小 - 混合数据 - 作者提供的图像](img/06136d4a5f0dff1b8647618a409a1b85.png)

**保存的文件大小** – 混合数据 – 作者提供的图像

![保存的文件大小 - 浮点数据 - 作者提供的图像](img/dff4087e293126db67939d6f698d63d0.png)

**保存的文件大小** – 浮点数据 – 作者提供的图像

![保存的文件大小 - 字符串数据 - 作者提供的图像](img/1c85f5a377546cd4c9431bd12869c05f.png)

**保存的文件大小** – 字符串数据 – 作者提供的图像

![保存的文件大小 - 布尔数据 - 作者提供的图像](img/6f9c72acaab89ef8632aed2e63aed2e8.png)

**保存的文件大小** – 布尔数据 – 作者提供的图像

在文件大小方面，ZSTD 在所有方面都具有优越的压缩比率。

ORC 处于领先地位，但实际上 feather 和 parquet 大致相当，唯一的例外是处理浮点数据时的 parquet。

### 执行速度 – 写入

![执行时间 - 写入 - 混合数据 - 作者提供的图像](img/c6ea37988d178a5d3cee50891577f6af.png)

**执行时间** – 写入 – 混合数据 – 作者提供的图像

![执行时间 - 写入 - Float data - Image by author](img/b190d0bcec771fbc46380f6e06f11ddb.png)

**执行时间** – 写入 – 浮点数据 – 图像由作者提供

![执行时间 - 写入 - String data - Image by author](img/8189f003c236c19925d2a35063593a63.png)

**执行时间** – 写入 - 字符串数据 – 图像由作者提供

![执行时间 - 写入 - Boolean data - Image by author](img/71f6d56cb090dc413759733e872cba22.png)

**执行时间** – 写入 – Boolean data – 图像由作者提供

写入速度非常有趣。

最引人注目的是，feather 的速度至少是其他方法的两倍，有时甚至更快。与 feather 相比，布尔数据似乎对 ORC 和 parquet 来说是一个特别的问题。

浮点数据再次似乎是对 parquet 的弱点，对于 ORC 而言，关于布尔数据也是如此。

这是一个真正的混合体，但 feather 的胜利是令人信服的。

### 读取速度

![执行时间 - 读取 - Mixed data - Image by author](img/afc9e6ba305f9b44302d3686a5d4e4df.png)

**执行时间** – 读取 – Mixed data – 图像由作者提供

![执行时间 - 读取— Float data - Image by author](img/6eccb8845ad9a440c0ad849b277c3dda.png)

**执行时间** – 读取— 浮点数据 – 图像由作者提供

![执行时间 - 读取 - String data - Image by author](img/9be2fd0bf768cedc633fda2469d5412f.png)

**执行时间** – 读取 – 字符串数据 – 图像由作者提供

![执行时间 - 读取 - Boolean data - Image by author](img/dde883514c59566d910c8cfe6bc75514.png)

**执行时间** – 读取 – Boolean data – 图像由作者提供

总体而言，读取时间在不同文件类型和所有数据类型之间相当快且一致。feather 在各方面都有轻微的优势，但并不极端。

### RAM 使用 – 写入

![RAM usage - Write - Mixed data - Image by author](img/76c23b24e1375ff171c95d6c69ecef32.png)

**RAM 使用** – 写入 – Mixed data – 图像由作者提供

![RAM usage - Write - Float data - Image by author](img/94b63d09b67c957a8a65b64c167cf264.png)

**RAM 使用** – 写入 -Float data – 图像由作者提供

![RAM usage - Write - String data - Image by author](img/fa9587f83b1d5ac0b723427f2ff3cf7d.png)

**RAM 使用** – 写入 – 字符串数据 – 图像由作者提供

![RAM usage - Write - Boolean data - Image by author](img/ebd4ede2ebdfd18b5e335570e75de01d.png)

**RAM 使用** – 写入 – Boolean data – 图像由作者提供

在写入时的 RAM 使用方面，对于所有文件类型，字符串数据是一致的。然而，当涉及到浮点或布尔数据时，使用 parquet 或未压缩的 feather 会有显著的优势。

ORC 在 RAM 写入使用方面确实略逊一筹。

### RAM 使用 – 读取

![RAM usage - Read - Mixed data - Image by author](img/20deab82da95bf6fa305a75348220f6d.png)

**RAM 使用** – 读取 – Mixed data – 图像由作者提供

![RAM usage - Read - Float data - Image by author](img/653115a5309ee919e90105257a30b5ca.png)

**RAM 使用** – 读取 -Float data – 图像由作者提供

![RAM usage - Read -String data - Image by author](img/2998611eb828769993935aa8be7c992e.png)

**RAM usage** – Read -String data – Image by author

![RAM usage - Read -Boolean data - Image by author](img/28b1a938198fe39ac6bc7fc12777b51e.png)

**RAM usage** – Read -Boolean data – Image by author

读取时的 RAM 使用情况相当复杂，所有文件类型的表现大致相当。

对于某些情况，例如未压缩的羽毛数据，它根本不占用任何 RAM，以及在使用 ORC 时浮点数据，都有例外。

## Pandas 2.x with PyArrow Datatypes

Pandas 2 的发布带来了一个显著的升级，即直接在 DataFrames 中利用 PyArrow 数据类型的能力。

例如，如果我要使用 numpy 数据类型加载一个 feather 文件：

```py
df_numpy = pd.read_feather('dataframe.feather.zstd', dtype_backend='numpy_nullable')
```

…或者我可以使用新的 PyArrow 后端，并加载 PyArrow 数据类型：

```py
df_pyarrow = pd.read_feather('dataframe.feather.zstd', dtype_backend='pyarrow')
```

由于一些格式，如 parquet 和 feather，在某种程度上基于 PyArrow，这为大幅提高性能提供了潜力。

让我们看看这实际上会产生什么样的差异。

### PyArrow Comparison

由于 ZSTD 压缩在整个文章中一直优于所有其他压缩方法，下一组比较将仅使用 ZSTD 作为压缩。

![Saved file sizes - Mixed data— Image by author](img/9e647096c3957720881f2879260f2027.png)

**保存的文件大小** – 混合数据 – Image by author

如预期的那样，保存的文件大小之间没有差异，因此让我们转向执行时间。

**Execution time**

![Execution time - Write **** - Mixed data - Image by author](img/e83254e4375e8529fa5486e70a5f254b.png)

**Execution time** – Write **** – Mixed data – Image by author

![Execution time - Read **** - Mixed data - Image by author](img/59fc6a988949e87a0b67d84f88752a2b.png)

**Execution time** – Read **** – Mixed data – Image by author

很明显，在读取和写入时间上使用 PyArrow 数据类型都有显著优势。这尤其是在 ORC 和 feather 文件格式中，它们的速度至少是使用 numpy 数据类型时的两倍。

**RAM usage**

![RAM usage - Write **** - Mixed data - Image by author](img/64492d78c0f1e5ab0aa2ebdeb84db886.png)

**RAM usage** – Write **** – Mixed data – Image by author

![RAM usage - Read **** - Mixed data - Image by author](img/0dfab19695b4efa27674650dc45d6812.png)

**RAM usage** – Read **** – Mixed data – Image by author

RAM 使用情况相当复杂，在写入时具有显著优势，但在读取性能上略差。

## 快速分析

![Image by Gerd Altmann from Pixabay](img/9f453f5b6c9f871168f6f0223aa2f9ac.png)

Image by [Gerd Altmann](https://pixabay.com/users/geralt-9301/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=858312) from [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=8583124)

通常来说，CSV 可以被丢弃。唯一的真正例外是如果你的特定用例中内存非常有限，在这种情况下，执行速度的严重劣势可能值得考虑。

> 通常来说，CSV 可以被丢弃

然而，通常这取决于 feather、ORC 和 Parquet 之间的选择。

### Feather

Feather 通常是一个非常好的选择。它在读写速度上相当一致地优于其他格式，尤其是在不使用压缩的情况下对内存的使用方面。

> [Feather] 在读写速度上相当一致地优于其他格式

Feather 通常被认为比其他格式功能较少，但显然如果执行速度和内存是首要考虑因素的话，它显然值得考虑。

### ORC

ORC 也是顶级性能者。它在某些类别上并不完全优于 feather，但足够接近，具有相关性。更重要的是，它在所有条件下都一致地产生最高的压缩比，使用 ZSTD。

> [ORC] 始终产生最高的压缩比

如果你的目标是最终的压缩比，同时在其他方面牺牲不多，那么 ORC 是一个不错的选择。

### Parquet

Parquet 通常被认为是一个比 feather 功能更丰富的版本，并且在工业界得到广泛应用。它的性能与 ORC 非常相似，有时略好，有时略差。尽管我会说 ORC 在整体上略有优势。

> [Parquet] 的性能与 ORC 非常相似

再次强调，如果你的特定用例确实需要 Parquet 的特定功能，那么它绝对值得考虑。

## 结论

![由 Anna Tarazevich 在 Pexels 上拍摄的照片](img/bd0e9733cb451fd4a8a3ab5fc98f1a09.png)

由 [Anna Tarazevich](https://www.pexels.com/photo/advice-lettering-text-on-black-background-5697261/) 在 [Pexels](https://www.pexels.com/) 上拍摄的照片

为了保持简单，这是基于本文结果我推荐的做法：

+   只有在你拥有的数据在读写时会导致内存问题的情况下才使用 CSV

+   如果可能，始终使用 PyArrow 数据类型而不是 numpy 数据类型

+   总是使用 ZSTD 压缩，因为它在压缩的同时也很快

+   Feather 通常表现最好，所以如果可能的话，使用它

+   如果你需要 Parquet 或 ORC 的附加功能，那么使用其中之一，与 feather 相比，你不会失去任何显著的东西。

+   如果你不能使用 feather，但可以自由选择 ORC 和 Parquet，那么选择 ORC，因为它通常性能略好。

记住，本文中的结果仅针对文章中早些时候指定的数据。你可能发现对于更大的或更小的 DataFrame，结果可能与这里展示的不同。

然而，我希望你现在已经拥有足够的数据量，以便做出明智的决定，选择最适合你特定情况的格式。
