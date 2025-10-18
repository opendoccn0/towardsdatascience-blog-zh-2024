# PAGA 解释：单细胞数据的图形抽象

> 原文：[`towardsdatascience.com/paga-explained-graphical-abstractions-of-single-cell-data-23d3fc76fc3e`](https://towardsdatascience.com/paga-explained-graphical-abstractions-of-single-cell-data-23d3fc76fc3e)

![图片由 Clint Adair 在 Unsplash 上拍摄](img/577b71933af9aea96561d48ec099a14b.png)

图片由[Clint Adair](https://unsplash.com/@clintadair?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/green-and-black-rope-BW0vK-FA3eg?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上拍摄

在单细胞基因组数据中，我们在单个细胞中分析成千上万的特征，无论是在基因表达、蛋白质表达还是其他全基因组模式水平上，我们通常努力从数据中提取高级总结。这可以通过各种方式实现，例如差异基因表达，我们在细胞群体之间进行统计测试以确定哪些基因在集群中具有统计学意义，或者数据可视化，我们将由于多个特征测量而产生的多个维度压缩到 2 或 3 个维度，以便理解它。

一种有效理解单细胞数据的方法是将它转换成图——即节点和边的元组。在这种情况下，节点是细胞，边定义了细胞之间的连接。这种基于元组的数据结构提供了一种灵活的方法来分组细胞，探索不同类型细胞之间的关系（例如，疾病细胞与正常细胞，不同发育阶段），并可视化数据集的整体结构。

这就是像 PAGA 这样的方法可以非常有用的地方。PAGA（基于分区的图抽象）是一种用于可视化和分析高维单细胞基因组数据的工具，由 Wolf、Angerer 和 Theis 在 2019 年的一篇论文中介绍，并自那时起成为单细胞基因组学领域的一个宝贵工具。

![PAGA 工作流程。图来自原始论文，“PAGA：通过单细胞拓扑保持映射实现聚类与轨迹推断的图抽象”并授权于 Creative Commons License 4.0](img/952015434fb9ec0af606609f783a4211.png)

PAGA 工作流程。图来自原始论文，“PAGA：通过单细胞拓扑保持映射实现聚类与轨迹推断的图抽象”并授权于 Creative Commons License 4.0

在其核心，PAGA 是一种基于图的途径，可用于可视化数据集中单个细胞之间的关系。该方法通过构建一个图来实现，其中每个细胞都表示为一个节点，节点之间的边代表细胞之间的相似性。图是通过使用 k-最近邻（kNN）图组装的，其中最近邻是通过在定义的嵌入中使用欧几里得距离来确定的（尽管作者指出用户可以选择其他距离度量）。然后使用核函数对图的边进行加权，可以选择使用嵌入坐标的自适应高斯核或指数核。

在构建完图之后，它将通过聚类进行粗粒化。在论文中，他们使用了流行的社区检测算法 Louvain，但请注意，你可以轻松地使用任何所需的聚类算法，例如 Leiden，正如我们将在本文后面展示的那样。在假设图是无向的情况下，对于每个簇或图形分区，他们使用他们定义的 PAGA 连通度度量来生成一个 PAGA 图。这是一个测试统计量，它量化了一对簇之间的连通性，定义为簇之间（或互连边）的边数与在随机分配边的情况下预期的互连边数的比率。

PAGA 的一个独特特性是，它根据节点之间的连通性将图划分为离散的簇。这使得研究人员能够识别出彼此之间比其他簇中的细胞更紧密相关的细胞群。然后可以对这些簇进行进一步分析，以识别与每个簇中的细胞特别相关的基因或通路。

除了聚类，PAGA 还可以用于从单细胞基因组数据中推断发育轨迹。该方法通过计算细胞在图中的位置来计算细胞之间转换的概率。这使得研究人员能够确定从一种细胞类型到另一种细胞类型的最可能发育路径，并识别出参与此过程的关键基因或通路。

让我们亲自尝试一下 PAGA。我们将使用 Python 中的`scanpy`包来分析单细胞 RNA 测序数据。这可以通过以下方式通过`conda`和`pip`下载：

`conda install -c conda-forge scanpy python-igraph leidenalg`

`pip install scanpy`

Scanpy 为教学目的提供了几个内置的已发布数据集。我们将使用一个小的、合成的血干细胞分化数据集（在领域内通常称为造血）。此数据集模拟干细胞分化为 4 种细胞类型之一：单核细胞、巨核细胞、中性粒细胞和红细胞。这些细胞在我们免疫系统的支持（单核细胞和巨核细胞）、产生血小板以协助自然凝固（中性粒细胞）、以及促进氧气运输和产生使我们的血液呈现标志性红色的色素中起着关键作用。

```py
import scanpy as sc
adata = sc.datasets.krumsiek11()
```

从这里，我们可以计算每个细胞 30 个邻居的最近邻图，并使用[Fruchterman Reingold 算法](https://github.com/gephi/gephi/wiki/Fruchterman-Reingold)绘制它，该算法简而言之，将一对节点（或我们这里的细胞）视为由弹簧连接的钢环，目标是稳定节点集合，使得节点不因作用在它们上的力而移动，使得这些力的合力为零。

```py
sc.pp.neighbors(adata, n_neighbors=30)
sc.tl.draw_graph(adata)
```

![模拟血细胞发育的合成单细胞图可视化。图片由作者提供。](img/4d15912676352a3a37c610a141ce5233.png)

模拟血细胞发育的合成单细胞图可视化。图片由作者提供。

我们可以通过使用 Leiden 算法对数据进行聚类，为细胞添加一些注释。这需要一个分辨率参数，参数值越大，我们获得的聚类数量就越多。我们不想有太多的聚类，因为我们在这里处理的是 5 种细胞类型，所以我们将此参数保持相对较低：

```py
sc.tl.leiden(adata, resolution=0.3)
sc.pl.draw_graph(adata, color='leiden', legend_loc='on data')
```

![使用 Leiden 算法合成的血细胞发育的单细胞图集群。图片由作者提供](img/667f2cbd76dc7d16b4bf6a8f1928ec07.png)

使用 Leiden 算法合成的血细胞发育的单细胞图集群。图片由作者提供

我们可以根据已知的生物学进一步注释这些细胞。由于我对造血已经非常熟悉，我可以轻松地注释簇，但对于描述不够详细的数据集，我们可以执行额外的分析，如差异基因表达，以识别定义每个簇的显著基因。之后，我们可以运行 PAGA 并执行之前描述的数据的分区和粗粒化：

```py
adata.obs['clusters'] = adata.obs['leiden']
new_categories = ['0', '1/Erythrocytes', '2', '3/Monocytes', '4', '5/Stem Cells',
                  '6', '7/Megakaryocytes', '8/Neutrophils']
adata.rename_categories('clusters', new_categories)

sc.tl.paga(adata, groups='clusters')
sc.pl.paga(adata, frameon = False)
```

![模拟血细胞发育的单细胞图集群，使用 Leiden 算法。图片由作者提供](img/d32989c9a18ea7a5334a8960e6169419.png)

模拟血细胞发育的单细胞图嵌入。图片由作者提供

在这里，干细胞位于中心，可以分化为 4 种细胞类型中的一种，由连接它们的各种边缘表示，代表它们彼此之间的差异。这可以通过指定一个“根”进一步组织成树状图。由于成年细胞来自干细胞，我们将干细胞簇指定为我们的根节点。对于更复杂的系统，我们可以指定额外的根节点。

```py
sc.pl.paga(adata, layout='rt', root=[5])
```

![PAGA 细胞分区树表示。图由作者提供](img/f4b1b16b4e3d353c7440c1bd78103a8c.png)

PAGA 细胞分区树表示。图由作者提供

在这里，我们得到了一个更清晰的原始图表示，显示了从干细胞到每种 4 种血细胞的分化层次。我们注意到单核细胞和巨核细胞紧密聚集在一起，这是有道理的，因为它们作为调节免疫系统的白细胞具有相同的功能，而红细胞和中性粒细胞由于在血液系统中的角色更为明显，因此距离较远。对于描述不够充分的系统，我们可以使用这种粗粒度表示来为我们提供一个全局的网络窗口，以及激发假设生成，进而深入分析各种簇的潜在遗传特征，并相应地进行注释。

## 结论

PAGA 是一种强大的方法，用于分析和可视化高维单细胞基因组数据。它能够识别离散簇，揭示发育轨迹，提供更广泛的分辨率，同时暗示其更深层次的可能原因，使其成为单细胞基因组学领域的一种流行工具。这对于我们例子中不太了解的生物系统特别有用，允许采用自上而下的方法来探究其潜在特性。

参考文献：

[1] F. A. Wolf, D. K. Hamey, M. Plass, J. Solana, J. S. Dahlin, B. Göttgens, N. Rajewsky, L. Simon, F.J. Theis, [PAGA：通过单细胞拓扑保持映射将聚类与轨迹推断协调一致](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-019-1663-x) (2019), BMC 基因组生物学

[2] [`github.com/gephi/gephi/wiki/Fruchterman-Reingold`](https://github.com/gephi/gephi/wiki/Fruchterman-Reingold)

[3] [`my.clevelandclinic.org/health/articles/24287-hematopoiesis`](https://my.clevelandclinic.org/health/articles/24287-hematopoiesis)

[4] [`scanpy.readthedocs.io/en/stable/index.html`](https://scanpy.readthedocs.io/en/stable/index.html)

[5] J. Krumsiek, C. Marr, T. Schroeder, F. J. Theis, [髓系祖细胞的分层分化编码在转录因子网络中](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0022649), (2011), PLOS One
