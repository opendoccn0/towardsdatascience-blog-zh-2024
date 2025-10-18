# 使用 Python 优化医疗设施位置的开放式数据驱动方法

> 原文：[`towardsdatascience.com/an-open-data-driven-approach-to-optimising-healthcare-facility-locations-using-python-397b3ce38185`](https://towardsdatascience.com/an-open-data-driven-approach-to-optimising-healthcare-facility-locations-using-python-397b3ce38185)

![由作者在 Midjourney 生成的图像](img/7e18aa6ba8cb2d91965823754365bc5e.png)

由作者在[Midjourney](https://www.midjourney.com/app/)生成的图像

*这项工作与 Joaquim Gromicho 教授和 Kai Kaiser 合作完成。作者对所有的错误和遗漏负责。*

* * *

> 根据发表在 2020 年的关于[全球医疗设施旅行时间地图](https://www.nature.com/articles/s41591-020-1059-1)的研究，43.3%（31.6 亿人）的人无法在 1 小时内步行到达医疗机构。

准确计算前往医疗机构的旅行时间是评估医疗可及性的基础，尤其是在那些[进入障碍](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5178808/)可能显著影响公共卫生结果的地域。这些计算对于资源分配、医疗利用、公平的医疗可及性和未来设施的战略规划至关重要。然而，为了进行这些计算，需要大量的数据处理，包括医院的位置、人口分布以及基于道路网络数据（如 OpenStreetMaps 或 Google 或 Mapbox 等 API）的旅行时间计算。

地理差异，如不同的地形、道路状况和天气，也影响了旅行时间的计算。交通的可用性和类型也限制了医疗设施的可及性，许多农村地区缺乏可靠的公共或个人交通选择。此外，所有医院的地理编码数据的准确性和可用性通常不可用，尤其是在发展中国家，导致对可及性的估计不够精确。

> 这篇博客利用开源数据和工具的力量来解决计算国家和行政区域内物理可及性的挑战，尤其是在人口普查不频繁且道路网络和医疗设施数据未定期更新的地区。
> 
> 这在东帝汶得到了体现，那里的[医疗可及性](https://researchonline.lshtm.ac.uk/id/eprint/2997142/)受到系统低效和财务负担的阻碍，使得及时信息的需求更加迫切。

## 使用的方法和数据

我们首先从人道数据交换下载我们感兴趣的区域（东帝汶的一个市镇名为 Baucau）的 shapefile。HDX 提供了对 [全球政治行政边界数据库](http://www.geoboundaries.org) 数据库的访问，这是一个具有全球覆盖范围的标准化资源。数据在 [开放数据库许可 (ODC-ODbL)](https://opendatacommons.org/licenses/odbl/1.0/) 许可下可用。

我们将此与来自 Meta 的高分辨率人口数据叠加。[Creative Commons Attribution International](https://data.humdata.org/dataset/timor-leste-high-resolution-population-density-maps-demographic-estimates) 许可下使用此数据。

为了确定如何提高可及性，我们需要从现有的医疗设施位置（医院和诊所）开始。此数据的开源存储库是 [OpenStreetMap](https://wiki.openstreetmap.org/wiki/Key:healthcare)。这是一个良好的起点，但它可能[并不像政府或世界卫生组织等国际发展组织维护的官方医疗设施登记那样全面](https://heigit.org/analysing-osm-completeness-of-health-facilities-in-sub-sahara-africa-in-ohsomehex/)。

接下来，我们使用 [Openrouteservice API](https://openrouteservice.org/) 和 [MapBox Isochrones API](https://docs.mapbox.com/api/navigation/isochrone/) 来计算旅行时间并评估医疗可及性。在任何情况下从 openrouteservice 获得的 API 结果均受 [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。有关 Isochrone API 使用条款的更多详细信息，请参阅 [Mapbox 产品条款](https://cdn.prod.website-files.com/609ed46055e27a02ffc0749b/664567edcab983e4d911969d_6609f33f5ac2ae69b3a2de50_Mapbox%20Product%20Terms%20(2024-03-31).pdf)。

使用上述信息和分析现有设施的集水区，我们可以创建一个详细的医疗覆盖可视化，作为交互式地图，识别有和无访问权的人口。

最后，我们运行一个优化模型以确定新的医疗设施的可能位置。

## 从人道数据交换中提取东帝汶的行政边界，并使用 Python 中的 Folium 进行可视化

以下代码片段初始化了一个用于 GADM（全球行政区域）数据的下载器，指定版本为 4.0。然后它检索东帝汶的行政边界数据，重点关注第一级行政区域，例如区或省。在获取地理空间数据后，脚本使用 OpenStreetMap 作为底图，在 Folium 地图上可视化这些边界。
