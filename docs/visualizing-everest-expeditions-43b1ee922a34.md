# 可视化珠穆朗玛峰探险

> 原文：[`towardsdatascience.com/visualizing-everest-expeditions-43b1ee922a34`](https://towardsdatascience.com/visualizing-everest-expeditions-43b1ee922a34)

![作者图像](img/4665e6afc07c390fdd1e3fb04139b37c.png)

[作者图像](https://www.karlahernandez.com/art-w-code/climbing-everest)

我喜欢查看他人的数据可视化作品，尤其是当他们也关注设计时，比如 Giorgia Lupi，Nadieh Bremer（我特别喜欢 Nadieh 的[Patchwork Kingdoms](https://www.visualcinnamon.com/art/patchwork-kingdoms/)），以及 Shirley Wu。Nadieh 和 Shirley 是《Data Sketches》一书的作者，我从他们的书中特别欣赏的是 Nadieh 和 Shirley 从最初的概念到最终的可视化过程，突出了问题和使用的技术。我欣赏他们如何使这个过程变得不再神秘，本着这种去神秘化的精神，我分享了上述数据可视化的过程。

* * *

## 获取数据

在寻找与登山相关的数据集时，我偶然发现了[喜马拉雅数据库](http://himalayandatabase.com)：

> 尼泊尔喜马拉雅山脉所有登山探险的记录汇编。该数据库基于长期驻扎在加德满都的记者伊丽莎白·豪利的探险档案，并补充了从书籍、高山期刊和与喜马拉雅登山者的通信中收集的信息。

有两种主要方式可以访问数据：

1.  [下载包含嵌入式数据的应用程序](https://www.himalayandatabase.com/downloads.html)（在 Mac 上执行此操作需要安装兼容层以运行 Windows 应用程序）。

1.  使用[Himalayan Database Online](https://www.himalayandatabase.com/online.html)，它允许你通过点击按钮和选项来访问数据。

值得注意的是，喜马拉雅网站关于第二种选择的说明：

> Himalayan Database Online 是 Himalayan Database 可下载版本的子集，提供了数据库最常用的功能。这将使数据库对许多用户更加易于访问，特别是对那些使用平板电脑和智能手机的用户。

关于在线版本缺少的具体内容尚不清楚，所以我选择借用朋友的 Windows 电脑来获取完整的数据集。我想要的数据是关于探险的信息，结果发现这是一个只有 11,185 行和 65 列的小 CSV 文件（这是自 1905 年以来所有喜马拉雅山峰的探险信息）。以下是前几行的示例：

```py
 expid peakid  year  season  host            route1            route2 route3 route4      nation               leaders                                        sponsor  success1  success2  success3  success4 ascent1 ascent2 ascent3 ascent4  claimed  disputed     countries                                   approach   bcdate   smtdate  smttime  smtdays  totdays  termdate  termreason                                         termnote  highpoint  traverse    ski  parapente  camps  rope  totmembers  smtmembers  mdeaths  tothired  smthired  hdeaths  nohired  o2used  o2none  o2climb  o2descent  o2sleep  o2medical  o2taken  o2unkwn                           othersmts                                          campsites                           accidents achievment agency  comrte  stdrte  primrte  primmem  primref primid   chksum
0  ANN260101   ANN2  1960       1     1  NW Ridge-W Ridge               NaN    NaN    NaN          UK      J. O. M. Roberts                                            NaN      True     False     False     False     1st     NaN     NaN     NaN    False     False  India, Nepal           Marshyangdi->Hongde->Sabje Khola  3/15/60   5/17/60   1530.0       63        0     -   -           1                                              NaN       7937     False  False      False      6     0          10           2        0         9         1        0    False    True   False     True      False     True      False    False    False  Climbed Annapurna IV (ANN4-601-01)  BC(15/03,3350m),ABC(4575m),C1(5365m),C2(5800m)...                                 NaN        NaN    NaN   False   False    False    False    False    NaN  2442047
1  ANN269301   ANN2  1969       3     1  NW Ridge-W Ridge               NaN    NaN    NaN  Yugoslavia          Ales Kunaver                Mountaineering Club of Slovenia      True     False     False     False     2nd     NaN     NaN     NaN    False     False           NaN           Marshyangdi->Hongde->Sabje Khola  9/25/69  10/22/69   1800.0       27       31  10/26/69           1                                              NaN       7937     False  False      False      6     0          10           2        0         0         0        0    False   False    True    False      False    False      False    False    False  Climbed Annapurna IV (ANN4-693-02)  LowBC(25/09,3950m),BC(27/09,4650m),C1(27/09,53...  Draslar frostbitten hands and feet        NaN    NaN   False   False    False    False    False    NaN  2445501
2  ANN273101   ANN2  1973       1     1    W Ridge-N Face               NaN    NaN    NaN       Japan       Yukio Shimamura  Sangaku Doshikai Annapurna II Expedition 1973      True     False     False     False     3rd     NaN     NaN     NaN    False     False           NaN        Marshyangdi->Pisang->Salatang Khola  3/16/73    5/6/73   2030.0       51        0     -   -           1                                              NaN       7937     False  False      False      5     0           6           1        0         8         0        0    False   False    True    False      False    False      False    False    False                                 NaN  BC(16/03,3300m),C1(21/03,4200m),C2(10/04,5000m...                                 NaN        NaN    NaN   False   False    False    False    False    NaN  2446797
3  ANN278301   ANN2  1978       3     1    N Face-W Ridge               NaN    NaN    NaN          UK  Richard J. Isherwood                British Annapurna II Expedition     False     False     False     False     NaN     NaN     NaN     NaN    False     False           NaN        Marshyangdi->Pisang->Salatang Khola   9/8/78   10/2/78      NaN       24       27   10/5/78           4  Abandoned at 7000m (on A-IV) due to bad weather       7000     False  False      False      0     0           2           0        0         0         0        0     True   False    True    False      False    False      False    False    False                                 NaN                   BC(08/09,5190m),xxx(02/10,7000m)                                 NaN        NaN    NaN   False   False    False    False    False    NaN  2448822
4  ANN279301   ANN2  1979       3     1    N Face-W Ridge  NW Ridge of A-IV    NaN    NaN          UK           Paul Moores                                            NaN     False     False     False     False     NaN     NaN     NaN     NaN    False     False           NaN  Pokhara->Marshyangdi->Pisang->Sabje Khola    -   -  10/18/79      NaN        0        0  10/20/79           4             Abandoned at 7160m due to high winds       7160     False  False      False      0     0           3           0        0         0         0        0     True   False    True    False      False    False      False    False    False                                 NaN  BC(3500m),ABC,Biv1,Biv2,Biv3,Biv4,Biv5,xxx(18/...                                 NaN        NaN    NaN   False   False    False    False    False    NaN  2449204
```

我只对珠穆朗玛峰的探险感兴趣，所以我过滤了数据，将`peakid = EVER`，这留下了 2306 条记录和 65 列：

```py
 expid peakid  year  season  host                          route1 route2 route3 route4       nation            leaders                                     sponsor  success1  success2  success3  success4 ascent1 ascent2 ascent3 ascent4  claimed  disputed            countries     approach    bcdate   smtdate  smttime  smtdays  totdays  termdate  termreason                                           termnote  highpoint  traverse    ski  parapente  camps  rope  totmembers  smtmembers  mdeaths  tothired  smthired  hdeaths  nohired  o2used  o2none  o2climb  o2descent  o2sleep  o2medical  o2taken  o2unkwn                     othersmts                                          campsites                                          accidents achievment                  agency  comrte  stdrte  primrte  primmem  primref primid   chksum
106  EVER88401   EVER  1988       4     1                  S Col-SE Ridge    NaN    NaN    NaN      Belgium    Herman Detienne  Herman Detienne Everest/Lhotse Winter 1988     False     False     False     False     NaN     NaN     NaN     NaN    False     False  Netherlands, Poland          NaN  11/10/88  12/22/88      NaN       42        0     -   -           6  Abandoned at 8700m due to bad weather and Sher...       8700     False  False      False      4     0          17           0        0        10         0        1    False    True   False     True      False     True       True    False    False  Climbed Lhotse (LHOT-884-01)  BC(10/11,5350m),C1(01/12,6050m),C2(03/12,6400m...  Dewaele exhausted, shocked, needed O2 and was ...        NaN         Mountain Travel    True    True    False    False    False    NaN  2449641
108  EVER88402   EVER  1988       4     1         SW Face (Bonington rte)    NaN    NaN    NaN      S Korea     Park Young-Bae          Park Young-Bae Everest Winter 1988     False     False     False     False     NaN     NaN     NaN     NaN    False     False                  NaN          NaN   12/8/88   1/10/89      NaN       33       35   1/12/89           4  Abandoned at 7800m due to wind (no snow in gully)       7800     False  False      False      4     0          11           0        0         7         0        0    False   False    True    False      False    False      False    False    False                           NaN  BC(08/12,5400m),C1(10/12,6000m),C2(14/12,6300m...                                                NaN        NaN                     NaN   False   False    False    False    False    NaN  2449660
382  EVER89306   EVER  1989       3     2    N Col-N Face (Great Couloir)    NaN    NaN    NaN          USA        Keith Brown                   US Chomolungma Expedition     False     False     False     False     NaN     NaN     NaN     NaN    False     False                  NaN          NaN   8/21/89  10/14/89      NaN       54       55  10/15/89           4                     Abandoned at 7800m due to wind       7800     False  False      False      2     0           2           0        0         0         0        0     True    True   False    False      False     True      False    False    False                           NaN  BC(21/08,5200m),ABC(25/08,6400m),C1(28/08,7000...                                                NaN        NaN                     NaN   False   False    False    False    False    NaN  2449938
383  EVER89310   EVER  1989       3     2       N Face (Japanese Couloir)    NaN    NaN    NaN        Italy  Lorenzo Mazzoleni                  Italian Everest Expedition     False     False     False     False     NaN     NaN     NaN     NaN    False     False                  NaN          NaN    9/1/89   9/25/89      NaN       24       36   10/7/89           4  Abandoned at 7500m due to bad weather and lack...       7500     False  False      False      2     0           4           0        0         0         0        0     True   False    True    False      False    False      False    False    False                           NaN  BC(01/09,5200m),ABC(08/09,5600m),C1(11/09,6200...                                                NaN        NaN  Trekking International   False   False    False    False    False    NaN  2449919
384  EVER89305   EVER  1989       3     2  N Col-N Face (Messner Couloir)    NaN    NaN    NaN  Switzerland       Norbert Joos                      Everest Team on N Face     False     False     False     False     NaN     NaN     NaN     NaN    False     False     Italy, W Germany  by road via   8/17/89   9/25/89      NaN       39       45   10/1/89           5  Abandoned at 8100m due to deep snow and bad we...       8100     False  False      False      1     0           6           0        0         0         0        0     True   False    True    False      False    False      False    False    False                           NaN  BC(17/08,5200m),ABC(27/08,6450m),C1(06/09,7800...                                                NaN        NaN          Sherpa Society   False   False    False    False    False    NaN  2449919
```

* * *

## 探索可能相关的列

我想看看我是否可以为所有珠穆朗玛峰探险队构建高程剖面，所以我提取了一些我认为可能相关的列（仅基于列名）：

```py
 expid peakid  year                          route1 route2 route3 route4  claimed  disputed     bcdate    smtdate  termdate  termreason                                           termnote  highpoint                                          campsites
106  EVER88401   EVER  1988                  S Col-SE Ridge    NaN    NaN    NaN    False     False 1988-11-10 1988-12-22     -   -           6  Abandoned at 8700m due to bad weather and Sher...       8700  BC(10/11,5350m),C1(01/12,6050m),C2(03/12,6400m...
108  EVER88402   EVER  1988         SW Face (Bonington rte)    NaN    NaN    NaN    False     False 1988-12-08 1989-01-10   1/12/89           4  Abandoned at 7800m due to wind (no snow in gully)       7800  BC(08/12,5400m),C1(10/12,6000m),C2(14/12,6300m...
382  EVER89306   EVER  1989    N Col-N Face (Great Couloir)    NaN    NaN    NaN    False     False 1989-08-21 1989-10-14  10/15/89           4                     Abandoned at 7800m due to wind       7800  BC(21/08,5200m),ABC(25/08,6400m),C1(28/08,7000...
383  EVER89310   EVER  1989       N Face (Japanese Couloir)    NaN    NaN    NaN    False     False 1989-09-01 1989-09-25   10/7/89           4  Abandoned at 7500m due to bad weather and lack...       7500  BC(01/09,5200m),ABC(08/09,5600m),C1(11/09,6200...
384  EVER89305   EVER  1989  N Col-N Face (Messner Couloir)    NaN    NaN    NaN    False     False 1989-08-17 1989-09-25   10/1/89           5  Abandoned at 8100m due to deep snow and bad we...       8100  BC(17/08,5200m),ABC(27/08,6450m),C1(06/09,7800...
```

许多列有明确的解释：

+   `expid` = 识别不同探险的唯一标识符。

+   `peakid` = 识别不同山峰的唯一标识符（例如，`peakid` = `EVER` 过滤数据到珠穆朗玛峰探险）。

+   `year` = 探险的年份。

+   `route1`、`route2`、`route3`、`route4` = 一般路线信息。

+   `disputed` = 顶峰是否存在争议。

+   `termdate` = 探险的终止日期。

+   `termreason` = 终止原因。

+   `termnote` = 终止原因的注释。

+   `highpoint` = 达到的最高点。

+   `campsites` = 探险队成员使用的营地，包括日期和营地海拔信息。

然而，两个列中的值有点令人困惑：

+   `claimed` = 探险队成员声称他们登顶（？）

+   `bcdate` = 大本营日期（？）

+   `smtdate` = 顶峰日期（？）

不清楚 `bcdate`（代表“大本营日期”）是否代表探险队到达大本营的那一天，或者离开大本营（向顶峰前进）的那一天。`smtdate` 列（代表“顶峰日期”）的解释同样不清楚，因为即使没有登顶珠穆朗玛峰的队伍也有 `smtdate`。通过与其他表格中的列（如 `termnote`）以及在线喜马拉雅数据库的行程报告进行交叉参考，我得出结论：

+   `bcdate` 在记录中并没有标准化。然而，它代表了一个时间点，在这个时间点探险队位于大本营。

+   `smtdate` 是团队达到其最高点（`highpoint` 中指定的值）的日期，而不是顶峰的日期。

`claimed` 的理解有点困难。我猜测它是一个标志，表示探险队的成员是否“声称”登顶，但没有证据/验证。以下有两份探险报告，其中探险的 `claimed` 标志被设置为 `True`：

+   `EVER84305: 成功未被认可。Vos 的顶峰声明已被捷克队夏尔巴人质疑。`

+   `EVER11193: Mudgal 在 5 月 14 日的 IMG 顶峰队中没有被发现，他们在他所谓的顶峰时间（早上 7:25）是路上唯一的高点。路上只有两名阿尔卑斯攀登队的成员在稍后（早上 9:30）登顶。`

看起来 `disputed` 和 `claimed` 标志表示类似的事情，其中 `claimed` 意味着顶峰未经验证，但并非明确存在争议。

* * *

## 选择相关列和过滤数据

经过一番思考，我决定我想使用 `campsites` 字段来近似不同珠穆朗玛峰探险队的高程剖面：

```py
# Campsite information for one Everest expedition
campsite = 'BC(08/12,5400m),C1(10/12,6000m),C2(14/12,6300m),C3(19/12,7500m),C4(10/01,7800m),xxx(10/01,7800m)'
```

每个这些条目都可以被视为探险的垂直航点。在这种情况下，探险于 08/12 从 5400 米开始，然后于 10/12 移动到 6000 米，以此类推。这些航点是我想绘制的精确点。

不幸的是，`campsites`列中的一些值似乎有缺失/不完整的数据。因此，我选择了几个可以帮助证实/反驳/补充营地信息的其他列。最终的数据框有以下 9 列：

+   `expid` & `year`，用于标识不同的记录（由于世纪变更，`expid`可能不是唯一的，因此需要`year`来构建唯一的探险标识符：`expid = expid + year`）。

+   `campsites`，我们将尝试从这一列中恢复随时间变化的海拔高度。

+   `termreason`，用于删除传闻中发生的探险记录，信息不可用，探险攀登的是不同的山峰（可能是次峰），探险没有到达基地营地，没有尝试登顶，或者终止原因未知。

+   `bcdate`、`smtdate`和`highpoint`，用于证实/反驳/补充`campsites`列中的信息。

+   `disputed` & `claimed`，用于删除信息不可靠的探险（如前文所述）。

在删除缺失值、创建新的探险标识符、删除`termreason = [0, 2, 11, 12, 13, 14]`的情况，以及删除用于过滤的列之后，我们最终得到一个类似以下的数据框：

```py
 expid  year     bcdate    smtdate                                          campsites  highpoint
0  EVER88401-1988  1988 1988-11-10 1988-12-22  BC(10/11,5350m),C1(01/12,6050m),C2(03/12,6400m...       8700
1  EVER88402-1988  1988 1988-12-08 1989-01-10  BC(08/12,5400m),C1(10/12,6000m),C2(14/12,6300m...       7800
2  EVER89306-1989  1989 1989-08-21 1989-10-14  BC(21/08,5200m),ABC(25/08,6400m),C1(28/08,7000...       7800
3  EVER89310-1989  1989 1989-09-01 1989-09-25  BC(01/09,5200m),ABC(08/09,5600m),C1(11/09,6200...       7500
4  EVER89305-1989  1989 1989-08-17 1989-09-25  BC(17/08,5200m),ABC(27/08,6450m),C1(06/09,7800...       8100
```

* * *

## “campsites”字段的问题

### 缺失日期和海拔

`campsites`列中的大多数条目具有以下形式：

```py
'BC(08/12,5400m),C1(10/12,6000m),C2(14/12,6300m),C3(19/12,7500m),C4(10/01,7800m),xxx(10/01,7800m)'
```

一系列营地名称、日期（DD/MM 格式）和海拔（米）。在上面的例子中，第一个营地是“BC”（基地营地），探险队在 08/12 日在此扎营，营地海拔高度为 5400 米。不幸的是，日期和海拔有时会缺失。例如，探险`EVER84101`（或在新探险 ID 下为`EVER84101–1984`）有以下营地信息：

```py
BC(08/03,5100m),C1,C2,C3.ABC,C4(12/04,7000m),C5(25/04,7680m),C6(15/05,8230m),C7(19/05,8540m),xxx(20/05,8600m)
```

如您所见，对于这次探险，一些营地日期和海拔高度是缺失的。我们应该能够通过查看其他探险来估计营地海拔高度，至少对于大多数营地来说是这样。例如，营地 C1 的海拔高度可能大约为 6000 米（基于我分享的第一个营地记录）。我们还可以根据`bcdate`列中的值估计 BC 营地的日期（如果它缺失），但我们无法估计 C1、C3 和 C3 营地的日期。这意味着我们无法使用这些营地作为探险的航点。我决定删除无法从探险的海拔剖面中恢复日期和海拔的航点。

### 完全缺失信息

在其他情况下，营地字段简单地包含一些文本，例如“参见各队的路线笔记描述”或“参见路线详情”。理论上，可以从看起来像这样的路线详情文本中恢复一些信息：

```py
South Side Camp Details:
  BC at closest possible site to Icefall
  C1 at top of Icefall
  C2 at bottom of Lhotse Face in Cwm (normal site)
  C3 on Lhotse Face right of Geneva Spur
  C4 at South Col
  C5 on SE Ridge (halfway South Col-South Summit).

  BC(28/03,5350m),C1(04/04,6000m),ABC(11/04,6500m),C3(19/04,7300m),
  C4(28/04,7986m),C5(04/05,8300m),Smt(05,10/05)

North Side Camp Details:

  BC(06/03,5154m),C1(11/03,5500m),C2(12/03,6000m),ABC C3(17/03,6500m),
  C4(01/04,7028m),C5(08/04,7790m),C6(02/05,8200m),C7(04/05,8680m),Smt(05/05)

South team had to hurry up to catch up with N side climbers because were 10 days late at BC due to transport problems to BC (after 29 March in almost daily walkie-talkie radio contact with north side). No mountaineering problems but communications problems among 3 nationalities who had "quite different" ideas especially "Chinese who had quite a bureaucratic inflexible attitude." Chinese were CMA staffers or TMA staff members, not army who had to obey orders from North BC or later when contact established by radio with Beijing, orders from Beijing of what they must do - where as most Japanese members paid some fees to join. Nepalese on salary from NMA but were quite familiar to Japanese. Tibetans could not speak frankly to others because "observers" were in BC who were Han Chinese and Han Chinese at BC could not differ with Beijing. 

South side climbing not much snow, so had packed ice. Icefall very dry and stable - on summit climb 5 May, deep snow on ridge. 5 May summit group planned to be 2 traversing parties: Top Bahadur Khatri in 2nd group but miscalculated oxygen supply with not enough on South Col: 24 bottles were there Ok but 17 or 18 empty on 4 May when these 6 and 6 support members on Col or above, hoping all to go to top. 2 Chinese were to go so went, Ang Phurba followed them to C5 to 8300m on 4 May - not enough oxygen at 8300m for Kitamura to go with them, so he stayed at C4 and tried to go to top on 5th from C4 early morning in very strong wind. Khatri and Isona and supporting members including Sungdare did not try to go up because oxygen at Col only enough for one summiter from there. Kitamura reached South Summit at 3:00 pm; was told it too late for him to continue, leadership felt, and told Yamada to bring him down.

7 May Beijing said climb finished but young Japanese and some Nepalese climbers did not agree. 6 Nepalese went to South Col: Sungdare, Padam Bahadur Tamang, Ang Karma, Ang Rita (Thami), Narayan Shrestha and Hira Bahadur Rana - why all 6 did not reach summit Isono doesn't know. Nepalese defied end of climb decision and it was their country, but Japanese were not permitted to continue, much to their unhappiness. 

South Chinese climbing leader stayed in North Col camp with Shigehiro at end of climbing period.                                                                                                                                       

North side 3 stages of climb: 

1) make camps and carry loads to N Col, 
2) do same to C6 with loads but not occupy higher camps - then all down
   to BC for rest,
3) complete climb 

In 1st stages down to BC when bad weather came after C3 established. In 2nd stage C6 reached but not slept in for 1st time on 9th April. In 3rd stage C6 occupied and rest of climb completed. Did not at any time have to wait for south side climbers to make progress because south side route easier to climb and number of camps less and fact summit date fixed for 5 May.  team led by Yamada who knew south route. 6 Yamada selected before leaving Japan so could descend without south side climbers to guide them down. Oxygen used in C5 sleeping, same members climbing above C5, all members sleeping in C6 and C8 and climbing above C7\. From summit Yamada left about 10:30 am with Ang Lhakpa and Cerin Douji. Linert Yamada party at top and left 11:00 am. Lhakpa Sona and Yamoumoto left 12:30 pm. Camera crew reached top just few minutes before south side trio arrived and left at 1:00 pm. 2nd traverse team in C5 ready to go to top (had ferried oxygen and food and fuel to C6 on 6 May) when decision taken late night 6 May by Chinese leader (final decision taken 3:00 am 7 May Chinese time) so 2nd team to N Col 7 May. In 2nd team was Mitani who would have been his 4th ascent.

[ADDITIONAL TEXT WAS REMOVED FOR THIS EXAMPLE]
```

您可以看到我们想要的营地信息在文档的开头附近是可用的（实际上有两支队伍）：

```py
noth_side = BC(28/03,5350m),C1(04/04,6000m),ABC(11/04,6500m),C3(19/04,7300m), C4(28/04,7986m),C5(04/05,8300m),Smt(05,10/05)
south_side = BC(06/03,5154m),C1(11/03,5500m),C2(12/03,6000m),ABC C3(17/03,6500m),C4(01/04,7028m),C5(08/04,7790m),C6(02/05,8200m),C7(04/05,8680m),Smt(05/05)
```

我决定不尝试从路线详情中恢复营地信息。主要原因是在我提取的探险数据中，文本不可用，我需要做的是：

+   再次借用朋友的笔记本电脑来查看路线详情数据是否可用，

+   或者使用 Selenium 编写一个网络爬虫，从 [喜马拉雅数据库在线](https://www.himalayandatabase.com/online.html) 页面提取路线详情。

然后，我需要自动化提取营地信息。因为我创建这个可视化是为了娱乐，所以我决定不走这条路，而是从可视化中移除了这种类型的记录。

### 多个团队

营地描述的另一个问题是，一些探险有多支队伍的信息：

```py
BC(05-06/08,5250m),ABC(15-16/08,5821m),C1(20/08,6248m); W-Ridge.C2(03,05/09,6700m),C3(08/09,6900m)xxx(10/09,7240m); N-Face-xxx(23/09,7315m) (see route notes)
```

在这些情况下，我只保留了第一条路线。

* * *

## 重建海拔剖面

从 `campsite` 字段重建海拔剖面，我实现了以下逻辑：

**[步骤 1] –** 如果逗号不在括号内，则通过逗号分割营地信息。以下是一个如何进行分割的示例：

```py
# Original string
orig_str = 'BC(10/11,5350m),C1(01/12,6050m),C2(03/12,6400m),C3(06/12,7300m),C4(21/12,8000m),xxx(22/12,8700m)'

# Split by commas not in parentheses
splt_str = ['BC(10/11,5350m)', 'C1(01/12,6050m)', 'C2(03/12,6400m)', 'C3(06/12,7300m)', 'C4(21/12,8000m)', 'xxx(22/12,8700m)']
```

**[步骤 2] –** 对于列表中的每个元素，尝试恢复营地名称、日期和海拔。这可以通过匹配以下正则表达式模式并将它们保存为元组来完成：

```py
date_patt = r'bd{2}/d{2}b'  # Match a string in the format of two digits, a forward slash, and another two digits, surrounded by word boundaries
elev_patt = r'bd{4}mb'  # Match a string that consists of exactly four digits followed by the letter 'm', and the whole pattern is expected to be a whole word
camp_patt = r'([^(]*)('  # Matches anything before an open parentheses
```

例如，从上面的 `split_str` 中提取营地、日期和海拔信息，得到以下元组列表：

```py
# Create (DD/MM, elevation, campsite) tuples 
camp_tuples = [('10/11', 5350.0, 'BC'), ('01/12', 6050.0, 'C1'), ('03/12', 6400.0, 'C2'), ('06/12', 7300.0, 'C3'), ('21/12', 8000.0, 'C4'), ('22/12', 8700.0, 'xxx')]
```

**[步骤 3] –** 丢弃缺少日期的元组（没有日期，海拔和营地信息不足以创建海拔剖面）。不用担心我们因缺少日期而意外删除基地营地元组（我们将在步骤 7 中将其添加回来）。

**[步骤 4] –** 如果元组中有日期但缺少海拔，检查是否包含营地名称。如果包含营地名称，则从其他记录中获取营地海拔。

**[步骤 5]** – **** 如果任何元组仍然缺少海拔信息，则丢弃它。我们无法恢复这些信息。

**[步骤 6] –** 丢弃海拔超过 `highpoint` 字段海拔的元组（这是一个矛盾）。

**[步骤 7] –** 到目前为止，列表中的所有元组都将有一个日期和一个海拔，我们可以假设大多数元组列表看起来像这样（注意，我已经移除了营地名称）：

```py
# Standard campsite list
[('10/11', 5350.0), ('01/12', 6050.0), ('03/12', 6400.0), ('06/12', 7300.0), ('21/12', 8000.0), ('22/12', 8700.0)]
```

然而，有些列表将是空的。幸运的是，我们可以为任何探险推断出两个航点：

+   基地海拔和日期（来自其他记录中列出的基地海拔和 `bcdate` 字段）。

+   回程点的海拔和日期（来自 `highpoint` 和 `smtdate` 字段）。

将基地海拔和日期添加到每个列表的开头，将回程海拔和日期添加到末尾，我们保证每条记录至少有两个航点：起点和终点。

**[步骤 8]** – 删除海拔低于前一个元组海拔的元组（这些大多是边缘情况，正则表达式模式不够通用，无法正确提取数据，但也可能由于输入数据问题，如列出高于珠穆朗玛峰高度的海拔）。如果有的话，请确保也删除重复的元组（相同的日期和海拔）。

步骤 1–8 为每个剩余的探险生成最终的海拔剖面（即海拔航点的序列）（注意：我使用 `year` 列中的信息将日期转换为 YYYY/MM/DD 格式）：

```py
 expid                                        camp_tuples
0  EVER88401-1988  (1988/11/10, 5360.0), (1988/12/01, 6050.0), (...
1  EVER88402-1988  [(1988/12/08, 5360.0), (1988/12/10, 6000.0), (...
2  EVER89306-1989  [(1989/08/21, 5360.0), (1989/08/25, 6400.0), (...
3  EVER89310-1989  [(1989/09/01, 5360.0), (1989/09/08, 5600.0), (...
4  EVER89305-1989  [(1989/08/17, 5360.0), (1989/08/27, 6450.0), (...
```

* * *

## 绘制航点

每次探险的航点信息（营地日期/海拔元组）可以按以下方式转换：

```py
 expid       date       y   x
0  EVER00101-2000 2000-04-07  5360.0   0
1  EVER00101-2000 2000-04-23  6450.0  16
2  EVER00101-2000 2000-05-01  7200.0  24
3  EVER00101-2000 2000-05-24  8849.0  47
```

其中 `y` 是以米为单位的海拔，`x` 是自探险开始以来的天数。在用单调三次样条（`PchipInterpolator` 以保持单调性同时平滑数据）插值 `y` 的值并使用 `matplotlib` 绘图后，我们得到以下图像：

![黄色线条是我想要强调的探险，红色交叉点被添加到帮助在 Illustrator 中的后续步骤中对齐文本。

黄色线条是我想要强调的探险，红色交叉点被添加到帮助在 Illustrator 中的后续步骤中对齐文本。

我自然想知道左边（2 天登顶？真的吗？）和右边（超过 90 天？）的这些极端点是什么。结果是左边的点来自 Nirmal Purja 的“可能项目”的顶峰（是的，就是那个来自“[14 座山峰：没有什么是不可能的](https://www.youtube.com/watch?v=8QH5hBOoz08)”纪录片的家伙）。右边的点是一次艰苦的探险，最终导致了冻伤。

我决定将数据截断到 80 天，以便更容易可视化大部分数据。最终的图表看起来像这样：

![黄色轮廓对应于 Nirmal Purja 的攀登，首次攀登，首位女性攀登，以及 90 天内的最长探险（到达转折点）。我查看了数据库中的“成就”字段，以找到“首次攀登”探险的探险 ID。](img/b6576924d1e531650c108290446dc517.png)

黄色轮廓对应于 Nirmal Purja 的攀登，首次攀登，首位女性攀登，以及 90 天内的最长探险（到达转折点）。我查看了数据库中的“成就”字段，以找到“首次攀登”探险的探险 ID。

对于大多数探险来说，我对倒数第二个航点的“曲折”有点烦恼。我决定想要平滑这一点，即使这意味着要妥协确切的海拔值（我更感兴趣的是查看趋势，而不是精确值）。我决定不在 Python 中直接进行这种平滑（这可能会涉及增加插值分辨率和/或插值后移除有问题的航点），而是在 Illustrator 中处理这个问题（在那里曲线平滑很简单）。

* * *

## 在 Illustrator 和 Photoshop 中编辑

在将之前的图表保存为 SVG 格式后，你可以在 Adobe Illustrator 中打开它，选择所有路径，并使用“对象”>“路径”>“平滑”滑块来平滑它们：

![左侧：原始路径。右侧：平滑路径。在 Illustrator 中平滑操作很快，但平滑后的路径不再精确地遵循航点。](img/bf4210c25dcd219d85c74029580789d9.png)

**左侧：原始路径。右侧：平滑路径。在 Illustrator 中平滑操作很快，但平滑后的路径不再精确地遵循航点。**

在 Illustrator 中，你可以选择具有相似属性（如线宽和颜色）的路径，并以相同的方式调整它们。在这种情况下，我选择了所有线条并增加了它们的透明度（提高透明度后，等高线创建了一种类似头发的纹理）。我还添加了一些注释，一旦不再需要它们（它们的位置是用 Python 计算的，用于对齐“80%的上升高度超过 8500m…”的文本），我就移除了红色的叉号：

![调整颜色和透明度，添加文本，创建布局。](img/5f5d5201a976a2e2214e113992d0620a.png)

调整颜色和透明度，添加文本，创建布局。

作为最后的润色，我将图像导出为 PNG 格式，并在 Photoshop 中添加了纸张纹理：

![通过在乘法模式下叠加一个加亮的纸张图像来添加纸张纹理（这里看不到，但文章开头分享的最终图像中有一个纸张纹理）](img/a12f79ca3b960db7c1b2cfbbab6e11c7.png)

通过在乘法模式下叠加一个加亮的纸张图像来添加纸张纹理（这里看不到，但文章开头分享的最终图像中有一个纸张纹理）。

就这样！

* * *

## 最终思考

创建这种可视化相对简单：数据处理和绘图都在 Python 中完成，布局在 Illustrator 中设计，最终在 Photoshop 中添加纹理（纹理）。
