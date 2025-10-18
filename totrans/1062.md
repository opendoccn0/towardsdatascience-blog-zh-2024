# 使用 bart-large-mnli 对登山事故报告进行标记。

> 原文：[`towardsdatascience.com/tagging-mountaineering-accident-reports-using-bart-large-mnli-1b1f6d97756a`](https://towardsdatascience.com/tagging-mountaineering-accident-reports-using-bart-large-mnli-1b1f6d97756a)

使用 bart-large-mnli 对登山事故报告进行标记

几周前，我发现了一个[喜马拉雅数据库](https://www.himalayandatabase.com/index.html)，并决定基于这个数据集创建一些“异想天开”的视觉化。在前两篇文章中，我为珠穆朗玛峰探险创建了一个简单的[海拔图](https://towardsdatascience.com/visualizing-everest-expeditions-43b1ee922a34)，以及显示 5 个喜马拉雅山峰相对[死亡人数](https://towardsdatascience.com/death-in-the-himalayas-cdb931228ca7)的图表。这次我想探索探险事故报告。

我将使用的数据集是一个包含喜马拉雅探险信息的小型 CSV 文件（约 11,300 行），其中每条记录/行代表喜马拉雅山脉的一次探险。以下是安纳普尔纳 II 的 5 个样本记录：

```py
 expid peakid  year  season  host            route1            route2 route3 route4      nation               leaders                                        sponsor  success1  success2  success3  success4 ascent1 ascent2 ascent3 ascent4  claimed  disputed     countries                                   approach   bcdate   smtdate  smttime  smtdays  totdays  termdate  termreason                                         termnote  highpoint  traverse    ski  parapente  camps  rope  totmembers  smtmembers  mdeaths  tothired  smthired  hdeaths  nohired  o2used  o2none  o2climb  o2descent  o2sleep  o2medical  o2taken  o2unkwn                           othersmts                                          campsites                           accidents achievment agency  comrte  stdrte  primrte  primmem  primref primid   chksum
0  ANN260101   ANN2  1960       1     1  NW Ridge-W Ridge               NaN    NaN    NaN          UK      J. O. M. Roberts                                            NaN      True     False     False     False     1st     NaN     NaN     NaN    False     False  India, Nepal           Marshyangdi-&gt;Hongde-&gt;Sabje Khola  3/15/60   5/17/60   1530.0       63        0     -   -           1                                              NaN       7937     False  False      False      6     0          10           2        0         9         1        0    False    True   False     True      False     True      False    False    False  Climbed Annapurna IV (ANN4-601-01)  BC(15/03,3350m),ABC(4575m),C1(5365m),C2(5800m)...                                 NaN        NaN    NaN   False   False    False    False    False    NaN  2442047
1  ANN269301   ANN2  1969       3     1  NW Ridge-W Ridge               NaN    NaN    NaN  Yugoslavia          Ales Kunaver                Mountaineering Club of Slovenia      True     False     False     False     2nd     NaN     NaN     NaN    False     False           NaN           Marshyangdi-&gt;Hongde-&gt;Sabje Khola  9/25/69  10/22/69   1800.0       27       31  10/26/69           1                                              NaN       7937     False  False      False      6     0          10           2        0         0         0        0    False   False    True    False      False    False      False    False    False  Climbed Annapurna IV (ANN4-693-02)  LowBC(25/09,3950m),BC(27/09,4650m),C1(27/09,53...  Draslar frostbitten hands and feet        NaN    NaN   False   False    False    False    False    NaN  2445501
2  ANN273101   ANN2  1973       1     1    W Ridge-N Face               NaN    NaN    NaN       Japan       Yukio Shimamura  Sangaku Doshikai Annapurna II Expedition 1973      True     False     False     False     3rd     NaN     NaN     NaN    False     False           NaN        Marshyangdi-&gt;Pisang-&gt;Salatang Khola  3/16/73    5/6/73   2030.0       51        0     -   -           1                                              NaN       7937     False  False      False      5     0           6           1        0         8         0        0    False   False    True    False      False    False      False    False    False                                 NaN  BC(16/03,3300m),C1(21/03,4200m),C2(10/04,5000m...                                 NaN        NaN    NaN   False   False    False    False    False    NaN  2446797
3  ANN278301   ANN2  1978       3     1    N Face-W Ridge               NaN    NaN    NaN          UK  Richard J. Isherwood                British Annapurna II Expedition     False     False     False     False     NaN     NaN     NaN     NaN    False     False           NaN        Marshyangdi-&gt;Pisang-&gt;Salatang Khola   9/8/78   10/2/78      NaN       24       27   10/5/78           4  Abandoned at 7000m (on A-IV) due to bad weather       7000     False  False      False      0     0           2           0        0         0         0        0     True   False    True    False      False    False      False    False    False                                 NaN                   BC(08/09,5190m),xxx(02/10,7000m)                                 NaN        NaN    NaN   False   False    False    False    False    NaN  2448822
4  ANN279301   ANN2  1979       3     1    N Face-W Ridge  NW Ridge of A-IV    NaN    NaN          UK           Paul Moores                                            NaN     False     False     False     False     NaN     NaN     NaN     NaN    False     False           NaN  Pokhara-&gt;Marshyangdi-&gt;Pisang-&gt;Sabje Khola    -   -  10/18/79      NaN        0        0  10/20/79           4             Abandoned at 7160m due to high winds       7160     False  False      False      0     0           3           0        0         0         0        0     True   False    True    False      False    False      False    False    False                                 NaN  BC(3500m),ABC,Biv1,Biv2,Biv3,Biv4,Biv5,xxx(18/...                                 NaN        NaN    NaN   False   False    False    False    False    NaN  2449204
```

数据集有一个名为 "`accidents`" 的列（相信我，它确实在那里！）这个列包含探险事故报告（如果没有提供事故报告，则包含 NaN 值）。例如，上面 DataFrame 的第二行有如下报告：“`Draslar 手脚冻伤`”。另一份事故报告（在上述 5 行中不可见）读作：“`Dewaele 疲惫、震惊，需要氧气，并被救下；轻微冻伤；领队严重肺部疾病；Ang Lhakpa 意外坠落`”。

在查看了几份报告后，我觉得对报告进行主题标记可能很有趣。在这篇文章中，我将向您展示我是如何做到这一点的。重点将放在标记事故报告上，但我也会解释我是如何创建本文开头可视化图的。具体来说，我将涵盖以下主题：

1.  提出一个初始的标签集。

1.  标记数据。

1.  精炼标签。

1.  在 Python 中绘制结果。

1.  我如何在 Adobe Illustrator 中编辑 Python 绘图。

* * *

# 事故报告

在将探险数据集加载到 Python 后，我创建了一个包含 `expid`、`peakid` 和 `accidents` 列的 Pandas DataFrame (`acc_df`)，将数据过滤到探险次数最多的 5 座山峰（阿玛达布拉姆、珠穆朗玛峰、洛子峰、马纳斯鲁峰），并添加了一个事故 ID 列：

```py
&gt;&gt;&gt; acc_df.head(3)

   acc_id peakid                                          accidents
0       0   EVER  Dewaele exhausted, shocked, needed O2 and was ...
1       1   EVER                  Walker minor pulmonary edema only
2       2   EVER  Rabold stroke (?) and Slade CO2 in tent; Lithe...
```

这里还有一些事故报告的例子：

```py
- Unoccupied tents at C3 and again at C2 blown away
- Batard had painfully wind-dried eyes at 7800m
- Prodanov death at 8600m; Yankov frostbitten fingers; 1 member hit by falling empty oxygen bottle in Apr; Savov frostbitten toes
- Doctor had cerebral edema at BC; 3 killed and 2 hurt in avalanche
- None except Sterbova extreme exhaustion
```

在花了一些时间查看报告后，很明显，许多报告都提到了诸如坠落、冻伤、胃部问题和高原病等事项，但还有许多其他主题被描述。如果我想手动将每个事故描述与探险面临的问题类型进行标记，*可以*这样做：

```py
- Description: "Unoccupied tents at C3 and again at C2 blown away".
- Tags: ["high wind"]

- Description: "Prodanov death at 8600m; Yankov frostbitten fingers; 1 member hit by falling empty oxygen bottle in Apr; Savov frostbitten toes".
- Tags: ["death", "frostbite", "people falling", "human error"]
```

但有几个问题需要考虑。首先，手动标记至少是令人烦恼的。其次，我该如何决定使用哪些标签呢？在上面的例子中，我本可以用“帐篷被吹走”的标签代替“强风”。

在以下章节中，我分享了我如何自动化标记事故描述并解决这些问题的方法。

* * *

## 我应该使用哪些标签？

在某些情况下，确定潜在标签集直接取决于项目目标。例如，在进行情感分析时，潜在的标签可能是"`正面`"和"`负面`"。在[硅谷电视剧](https://en.wikipedia.org/wiki/Silicon_Valley_(TV_series))中，角色开发了一个应用程序，用来判断一张图片是否描绘了热狗（潜在的标签是"hot dog"和"not hot dog")。

![由 Ball Park Brand 在 Unsplash 上的照片](img/52fad301f638d70338d7df7571df5c98.png)

由[Ball Park Brand](https://unsplash.com/@ballparkbrand?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/hotdog-sandwich-with-tomato-and-cheese-0GDN7NSoYRI?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片。

然而，在这个项目中，我并不是从一个需要回答的具体问题开始的。我并没有问：“有多少次探险经历了冻伤？”或者“有多少次探险经历了急性高原反应（AMS）？”我所拥有的只是一个高级的想法（在花了一些时间查看数据和从个人经验中得出）——关于登山者经常面临的问题类型……所以这就是我要开始的地方。

### 计划

我决定在 OpenAI 的[GhatGPT](https://chat.openai.com/)的帮助下构建一个初始的标签集，并添加了我认为数据中可能频繁出现的任何其他标签。然后，我可以使用零样本序列分类器（如 Facebook 的`bart-large-mnli`模型）将一个或多个这些标签分配给每份事故报告。查看任何未标记的事故报告可以让我了解是否需要额外的标签。在查看频率计数后，标签也可以分组，如果它们经常被其他标签的存在或缺失所暗示，则可以删除标签。

![从一组标签开始。通过查看没有标签的报告来添加新标签。根据标签计数合并标签。根据其他标签的蕴涵关系删除标签。 - 图片由作者提供](img/fae98f1a664a86c34efff8f81620302f.png)

从一组标签开始。通过查看没有标签的报告来添加新标签。根据标签计数合并标签。根据其他标签的蕴涵关系删除标签。 – 图片由作者提供。

### 一个初始的标签集

为了提出一个初始的标签集，我向 ChatGPT 寻求帮助：

![与 ChatGPT 对话的快照](img/4480f803a1d4414b1da39efd5c2eb2ff.png)

与[ChatGPT](https://chat.openai.com/)的对话快照。

我将 ChatGPT 的回复拿过来，并添加了我自己的几个标签（总共 30 个标签）：

```py
 0\. acute mountain sickness (AMS)
 1\. avalanches
 2\. blizzards
 3\. blood clot
 4\. broken bones
 5\. cerebral edema (HACE)
 6\. equipment failure
 7\. exhaustion
 8\. extreme cold
 9\. frostbite
10\. getting lost
11\. glacial crevasses
12\. heart problems
13\. high winds
14\. hypothermia
15\. icefall
16\. inadequate preparation
17\. lack of experience
18\. lack of fitness
19\. mental stress
20\. people falling
21\. pulmonary edema (HAPE)
22\. respiratory problems
23\. rockfall
24\. running out of food
25\. running out of water
26\. snowfall
27\. steep rock
28\. stomach problems
29\. storms
```

为了用这些标签之一或多个标记事故描述，我决定使用 Facebook 的 `bart-large-mnli` [模型](https://huggingface.co/facebook/bart-large-mnli)。

* * *

## bart-large-mnli

首先，“`bart-large`”是什么？以下是从 [Hugging Face](https://huggingface.co/facebook/bart-large) 的简要摘录：

> BART 是一个双向（类似 BERT）编码器和解码器（seq2seq）模型，具有双向（BERT-like）编码器和自回归（GPT-like）解码器。BART 通过（1）使用任意噪声函数破坏文本，以及（2）学习一个模型来重建原始文本进行预训练。BART 在微调用于文本生成（例如摘要、翻译）时特别有效，但也适用于理解任务（例如文本分类、问答）。

`bart-large` 模型已在不同的数据集上进行了微调 [fine-tuned](https://huggingface.co/models?search=bart)，以生成新的模型，如 `bart-large-mnli`，该模型在 [MultiNLI (MNLI)](https://huggingface.co/datasets/multi_nli) 数据集上训练，并拥有超过 5.85M 的下载量：

![从 Hugging Face 网站捕获的快照 [2024 年 2 月 1 日]。](../Images/ab4b3d55a8cba8bf62a2f4a2e71e83b6.png)

从 [Hugging Face 网站](https://huggingface.co/models?search=bart) 捕获的快照 [2024 年 2 月 1 日]。

`bart-large-mnli` 模型可用于零样本分类。例如（从 Hugging Face 上的 [模型卡片](https://huggingface.co/facebook/bart-large-mnli) 复制），想象你有一个句子：“`我手机有问题，需要尽快解决！！`”，以及一组 5 个可能的标签：`紧急`、`不紧急`、`手机`、`平板`、`电脑`。`bart-large-mnli` 模型可以帮助你为这个句子分配一个或多个标签。对于每个标签，模型都会返回一个估计值，表示句子谈论该标签的概率。具体来说，在上述样本句子上运行模型会得到以下结果：

![从 Hugging Face 上 `bart-large-mnli` 模型卡片捕获的快照 [2024 年 2 月 1 日]。](../Images/60b3cbc8d9ac2bb75da6880a02bd798f.png)

Hugging Face 上 `bart-large-mnli` [模型卡片](https://huggingface.co/facebook/bart-large-mnli) 的快照 [2024 年 2 月 1 日]。

模型告诉我们，这个句子很可能在谈论一些紧急的事情（概率为 99.9%）和关于手机（概率为 99.5%）。这实际上是正确的。

标记事故描述是相同的问题。而不是句子“`我手机有问题，需要尽快解决！！`”，我们将有一个代表事故报告的句子，而不是 5 个标签，我们将有 30 个标签。

* * *

## 标签事故

要开始标记事故，我将使用 Hugging Face 内置的 `pipeline` Python 模块（需要安装 TensorFlow 或 PyTorch）。安装依赖项后，我们可以根据 `bart-large-mnli` 模型实例化一个零样本分类器，如下所示：

```py
from transformers import pipeline

classifier = pipeline("zero-shot-classification",
                      model="facebook/bart-large-mnli")
```

现在我们已经准备好开始分类了！让我们简要回顾一下我们的数据集是什么样的：

```py
&gt;&gt;&gt; acc_df.head(3)

   acc_id peakid                                          accidents
0       0   EVER  Dewaele exhausted, shocked, needed O2 and was ...
1       1   EVER                  Walker minor pulmonary edema only
2       2   EVER  Rabold stroke (?) and Slade CO2 in tent; Lithe...

&gt;&gt;&gt; acc_df.shape
(1681, 3)
```

好吧，所以我们有一个包含 1681 行和 3 列的 DataFrame。"`accidents`"列包含我们想要标记的事故报告。

假设`row`是一个`pandas`系列，代表`acc_df`中的一个行（让我们以第一行为例）：

```py
&gt;&gt;&gt; row = acc_df.iloc[0, :]
&gt;&gt;&gt; row

acc_id                                                       0
peakid                                                    EVER
accidents    Dewaele exhausted, shocked, needed O2 and was ...

&gt;&gt;&gt; row['accidents']
"Dewaele exhausted, shocked, needed O2 and was brought down; much slight frostbite; leader's serious lung ailment; Ang Lhakpa fatal fall"
```

我们需要做的是让模型为报告“`Dewaele 筋疲力尽，震惊，需要氧气并被救下；轻微冻伤；领队的严重肺部疾病；Ang Lhakpa 致命坠落`”分配标签。如果我们假设我们的候选标签存储在一个名为`candidate_tags`的 Python 列表中，那么标记这个句子可以这样做：

```py
candidate_tags = ['acute mountain sickness (AMS)', 'avalanches', 'blizzards',
                  'blood clot', 'broken bones', 'cerebral edema (HACE)',
                  'equipment failure', 'exhaustion', 'extreme cold', 'frostbite',
                  'getting lost', 'glacial crevasses', 'heart problems',
                  'high winds', 'hypothermia', 'icefall', 'inadequate preparation',
                  'lack of experience', 'lack of fitness', 'mental stress',
                  'people falling', 'pulmonary edema (HAPE)', 'respiratory problems',
                  'rockfall', 'running out of food', 'running out of water',
                  'snowfall', 'steep rock', 'stomach problems', 'storms']

LABEL_THRESHOLD = 0.75
result = classifier(row['accidents'], candidate_tags, multi_label=True)
filtered_tags = [(tag, score)
                 for tag, score in zip(result['labels'], result['scores'])
                 if score &gt;= LABEL_THRESHOLD]
```

运行这段代码产生了以下标签（注意，我只返回标签概率报告至少为 0.75 的标签）：

```py
&gt;&gt;&gt; filtered_tags

[('respiratory problems', 0.9938778281211853),  # "serious lung ailment"
 ('people falling', 0.9840078949928284),  # "fatal fall"
 ('extreme cold', 0.946757972240448),  # presumably because of "frostbite"
 ('frostbite', 0.9222371578216553),  # "frostbite"
 ('exhaustion', 0.9137904047966003)]  # "exhausted"
```

结果看起来相当不错！尽管标记过程有点慢（标记一份单独的事故报告需要几秒钟！）。因此，我决定将事故 DataFrame（`acc_df`）分成批次（每个批次对应一个高峰），我会依次处理这些批次。在每个批次中，单个事故报告将并行标记，如下所示：

```py
def classify_sequence(row):
    """Function for classifying a row's accident description."""

    result = classifier(row['accidents'], candidate_tags, multi_label=True)
    filtered_tags = [(tag, score) for tag, score in zip(result['labels'], result['scores'])
                     if score &gt;= LABEL_THRESHOLD]

    return row['acc_id'], filtered_tags

if __name__ == "__main__":

    # Iterate over batches
    for peakid in acc_df.peakid.unique():
        df = acc_df.query(f"peakid == '{peakid}'")
        print(f"Working on peakid = '{peakid}'")

        # Parallelize tagging accidents within batch
        num_workers = 6
        with ProcessPoolExecutor(max_workers=num_workers) as executor:
            futures = [executor.submit(classify_sequence, this_row) for _, this_row in df.iterrows()]
            results = [future.result() for future in as_completed(futures)]

        # Format results
        tagged_df = pd.DataFrame(results, columns=['acc_id', 'tags'])
        tagged_df.sort_values(by='acc_id', ascending=True, inplace=True)

        # Save tags for batch
        if os.path.isfile(TAGGED_ACC_FILEPATH):
            tagged_df.to_csv(TAGGED_ACC_FILEPATH, mode='a', header=False, index=False)

        else:
            tagged_df.to_csv(TAGGED_ACC_FILEPATH, index=False)
```

运行代码（大约花费了一个小时）后，结果是一个包含与每个事故相关的标签列表的 CSV 文件，共有 1681 行：

```py
acc_id,tags
0,"[('respiratory problems', 0.9938778281211853), ('people falling', 0.9840078949928284), ('extreme cold', 0.946757972240448), ('frostbite', 0.9222371578216553), ('exhaustion', 0.9137904047966003)]"
1,"[('respiratory problems', 0.9940309524536133)]"
2,"[('people falling', 0.9906882047653198)]"
```

* * *

## 我们需要更多的标签吗？

让我们看看我们的标记数据。首先，将标记的事故信息作为 pandas DataFrame 加载：

```py
&gt;&gt;&gt; tagged_df.head(3)

   acc_id                                               tags
0       0  [('respiratory problems', 0.9938778281211853),...
1       1     [('respiratory problems', 0.9940309524536133)]
2       2           [('people falling', 0.9906882047653198)]
```

### 有多少事故报告没有标签？

确定我们是否需要向潜在标签集中添加更多标签的一种方法是通过查看那些完全没有标签的事故报告：

```py
&gt;&gt;&gt; tagged_df.tags.eq('[]').sum()
271

&gt;&gt;&gt; tagged_df.tags.eq('[]').sum() / tagged_df.shape[0]
0.16121356335514575
```

有 271 份事故报告没有标签，这大约占所有事故报告的 16%。16%不是一个很大的数字，我差点儿要说我们选择的标签已经覆盖了大部分事故报告。尽管如此，让我们看看这些未标记报告的情况。首先，我对`tagged_df` DataFrame 进行了一些调整：

```py
# Explode tags
tagged_df['tags'] = tagged_df['tags'].apply(eval)
tagged_df = tagged_df.explode('tags', ignore_index=True)

# Splitting the 'tags' column into two separate columns
tagged_df[['tag', 'prob']] = tagged_df['tags'].apply(pd.Series)
tagged_df.drop(columns=['tags'], inplace=True)

&gt;&gt;&gt; tagged_df.head(3)

   acc_id                   tag      prob
0       0  respiratory problems  0.993878
1       0        people falling  0.984008
2       0          extreme cold  0.946758
```

然后我添加了`tag_id`和`accidents`列：

```py
# Add tag_id column
tag_df = pd.read_csv(TAGS_FILEPATH)
tagged_df = tagged_df.merge(tag_df, how='left', on='tag')

# Add accident information by acc_id
acc_df = pd.read_csv(ACCIDENT_FILEPATH)
tagged_df = tagged_df.merge(acc_df, how='left', on='acc_id')

&gt;&gt;&gt; tagged_df.head(3)

   acc_id                   tag      prob  tag_id peakid                                          accidents
0       0  respiratory problems  0.993878    22.0   EVER  Dewaele exhausted, shocked, needed O2 and was ...
1       0        people falling  0.984008    20.0   EVER  Dewaele exhausted, shocked, needed O2 and was ...
2       0          extreme cold  0.946758     8.0   EVER  Dewaele exhausted, shocked, needed O2 and was ...
```

现在我们可以提取一些未标记的事故报告：

```py
&gt;&gt;&gt; tagged_df.query('tag.isna()')['accidents'].head(3)

39                                      Nothing serious
58                      None except Abrego mild illness
64      Various illnesses which caused early departures
```

结果表明，在 271 份没有标签的事故报告中，有 81 份只是说“没有严重的事情”（或类似的话）。这些报告没有关联的标签是可以理解的（毕竟，没有发生事故）。如果我们忽略这 69 条记录，剩下的 190 条未标记记录大约占所有记录的 11%。

### 我们是否应该添加更多标签以恢复 11%的未标记记录？

在 190 条未标记记录（占所有记录的 11%）中，它们未被标记的原因可能是以下之一：

1.  由于使用了“轻微”或“少许”等最小化词汇，如“Menchenin 轻微高原反应”，所有标签的概率得分都低于 0.75。在移除“轻微”这个词后，标签“急性高原反应（AMS）”的概率从 0.38 上升到 0.83。

1.  模糊性：“`Kjellbeerg 的疾病 & Warner 的疾病`”。由于不清楚发生了什么，所以标签概率最终低于 0.75。

1.  未被初始标签集覆盖的杂项问题：“`被夏尔巴人攻击`”。我们没有为这个问题设置标签。

如果一份事故报告由于前两个原因之一而未标记，那么仅仅添加更多标签并不会改变这种情况。然而，如果一条记录由于第三个原因而未标记，那么这将*确实*突出显示添加更多标签的需求。例如，仅仅添加“夏尔巴人攻击”标签，我们就可以至少标记 190 份未标记报告中的一份。然而，似乎大多数未标记报告都是由于原因 1 和 2 而未标记的，添加额外的标签不太可能显著影响标记事故报告的数量。让我们也记住，最初只有 11%的事故缺少标签，所以我们可能一开始就在“大海捞针”。

总之，降低标签接受阈值更有可能帮助恢复未标记记录的标签，而不是添加新标签。

### 我们是否应该添加标签来捕捉雪人攻击？

![由 Marcus Ganahl 在 Unsplash 拍摄的照片。](img/786283558268ec8a41e8e90b37192439.png)

由 [Marcus Ganahl](https://unsplash.com/@marcus_ganahl?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/white-angel-figurine-on-tree-branch-Q2D9OKn3BJQ?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 拍摄的照片。

如前所述，未标记的记录并没有突出显示需要更多标签的需求。然而，从技术上讲，仍然有可能一个非常常见的高山问题没有被我们的标签捕获。例如，想象一下，每一份事故报告都以以下短语结束：

“顺便说一下，我们遭到了雪人的攻击。”

因此，给我们的标签集添加“雪人攻击”标签是有意义的。换句话说，仅仅因为一份事故报告至少有一个标签，并不意味着我们找到了报告中描述的所有问题。我们如何知道我们没有遗漏一个突出的类别（比如雪人攻击）？事实是，我们并不确定，但有几种（许多种）方法可以探索这个问题：

1.  让一个大型连接的事故报告块由 LLM（大型语言模型）查看，要求模型提取最常见的问题类型，并将这些问题与我们的现有标签集进行交叉引用。如果出现任何新主题，我们可以将它们添加到我们的标签集中。

1.  使用像[潜在狄利克雷分配](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation)（LDA）这样的主题建模技术进行主题提取。同样，如果出现任何新主题，我们可以将它们添加到我们的标签集中。

我最终使用了这两种方法，但没有发现任何雪人攻击或其他似乎足够频繁的标签。我决定不再添加更多标签。

### 我们是否应该降低标签接受阈值？

因此，我决定添加更多标签不会给我带来太多好处，但降低标签接受阈值怎么样？如果你还记得，我只在报告描述的标签主题概率至少为 0.75 时才分配标签。这感觉有点随意。

实际上，选择 0.75 的标签接受阈值并非完全随意。我尝试使用更高的接受率，并意识到有很多未标记的记录本应收到初始标签之一。然后我将阈值降低到 0.6，以减少未标记的记录数量，并发现很多事故报告收到了与事故描述只有弱相关性的标签。因此，将标签接受阈值设置为 0.75 的决定是基于试错。在没有特定目标来优化阈值选择的无监督设置中，总是基于试错和启发式方法。

既然我们已经决定不需要更多的标签，并且我们不会降低标签接受阈值，我们就可以继续下一步：决定我们是否应该删除或分组标签。

* * *

## 移除标签

何时一个标签可能是多余的？如果一个标签的存在可以很大程度上从其他标签的存在/不存在中推断出来，那么这个标签就可以被认为是多余的。例如，考虑以下标签：`极端寒冷`、`冻伤`和`低体温症`。这些标签显然是相关的。我预计，许多被标记为`冻伤`或`低体温症`的事故报告也将被标记为`极端寒冷`。

![在这个标签计数维恩图中，“极端寒冷”标签没有提供多少额外的信息。 - 图片由作者提供。](img/0be68eaee5e6df54281f4aef2af1185e.png)

在这个标签计数维恩图中，“极端寒冷”标签没有提供多少额外的信息。 – *图片由作者提供。*

在上面的维恩图中，如果“冻伤”和“低体温症”的圆圈覆盖了“极端寒冷”圆圈的大部分（例如，如果它们覆盖了超过 80%），我们可能会决定完全删除“极端寒冷”标签，因为它通常代表重复信息。

当然，我们可以深入探讨尝试识别标签之间复杂关系并移除可以通过这些复杂关系从其他标签推断出的标签，但我想在这里做的是非常简单的：有一些高频率的标签，我担心它们只是重复信息。具体来说，我只关心两种情况：

**案例一：** `extreme_cold`是`frostbite`和`hypothermia`的重复。

**案例二：** `respiratory problems`是`HAPE`和`AMS`的重复。

### 案例一

关于第一种情况，似乎在所有被标记为`extreme cold`的事故报告中，只有 16%没有同时收到`hypothermia`或`frostbite`的标签。因此，删除`extreme cold`标签可能是个好主意。以下是一些随机抽取的、被标记为`extreme cold`的事故报告，这些报告进一步支持了这个决定：

```py
- Pepevnik and Breznik frostbite
- Na Temba snowblind temporarily; cook boy pneumonia
- Yoon got frostbite in middle finger on right hand and both toes
- Prokopenko all fingers frostbitten badly
- Latallo died of exhaustion while descending from C3 in a strong blizzard
- Frostbitten fingers
- Vadasdi has frostnip on both feet (big toes)
- Darabont got slight frostbite at middle finger of left hand on summit day, but is expected to recover 100%
- G. P. Kumar and Sirdar Pasang Gombu had 2 frostbitten fingers
- Marcos frostbite
```

### 案例二

关于第二种情况，超过 70%被标记为"`呼吸疾病`"的事故报告既没有被标记为`AMS`，也没有被标记为`HAPE`。因此，保留这个标签是个好主意。

### 标签频率

在删除 `extreme_cold` 标签后，以下是按标签的值计数（每个标签）：

![标签频率统计。 – 作者图片。](img/28c2adf38ff03edc158b22b36610fbb6.png)

*标签频率统计。 – 作者图片。*

* * *

## 标签分组

有几个计数较低的标签可以与其他标签分组。具体来说，我决定实施以下映射：

+   "HAPE"，"HACE"，"AMS" => "高原病"。

+   "食物短缺"，"水源短缺" => "资源短缺"。

+   "风暴"，"大风"，"暴风雪" => "与天气相关的问题"。

+   "缺乏体能"，"缺乏经验" => "准备不足"。

在实施此映射后，我有一个类似这样的 DataFrame（注意包含映射标签的新标签列）：

```py
tagged_df.query('new_tag == "high-altitude illness"').head(3)

    acc_id                            tag                new_tag      prob  tag_id peakid                                          accidents
12       6  acute mountain sickness (AMS)  high-altitude illness  0.915278       0   EVER  Andrews altitude sickness and severely frostbi...
24      12  acute mountain sickness (AMS)  high-altitude illness  0.833330       0   EVER                         1 member altitude sickness
64      38  acute mountain sickness (AMS)  high-altitude illness  0.793059       0   EVER  3 members frostbite; Teare developed altitude ...
```

更新后的值计数（确保不重复计算由标签映射引入的标签）如下：

![标签映射后的频率统计。 – 作者图片。](img/4680768128c1f2719425c59ad9b77f84.png)

*标签映射后的频率统计。 – 作者图片。*

* * *

## 最终检查

在频率最高的 10 个标签中，经过进一步检查，有两个似乎存在问题："准备不足"和"陡峭的岩石"。以下是与这些标签相关的某些事故报告的例子：

**准备不足**："`Mukherjee 在攀登尝试中冻伤；Chaitanya 意外坠落死亡`"。

**陡峭的岩石**："`1 名夏尔巴人在洛子峰面被落石击中；1 名夏尔巴人因高原病严重不适`"。

通常，这些主题似乎与它们所标记的事故关系不佳。因此，我决定从列表中删除这些标签。以下是最终的值计数：

![移除标签后的标签频率统计。 – 作者图片。](img/0fbc6308a0808fc4831525a76c86eec1.png)

*移除标签后的标签频率统计。 – 作者图片。*

* * *

## 最终（标记）数据集

最后，这些是前 10 个标签（以及与标签相关随机抽取的事故报告）：

1.  **冻伤**："`Surchat 冻伤脚趾`"。

1.  **呼吸问题**："`Goettler 轻度冻伤；Dujmovits 肺部感染`"。

1.  **人员坠落**："`1 名夏尔巴人在冰崩中受伤，被送往 KTM`"。

1.  **体温过低**："`Simunek 左手冻伤但会痊愈`"。

1.  **高原病**："`Lhakpa Gyalzen Sherpa 急性高原病`"。

1.  **骨折**："`2 名夏尔巴人在冰崩中受伤（1 条断腿，1 条断肋和头部撞击）`"。

1.  **胃部问题**："`Kleppinger 持续胃部问题，从未超越 C1`"。

1.  **雪崩**："`2 次雪崩（1 次致命）`"。

1.  **降雪**："`2 名夏尔巴人雪盲；还有 2 名[成员]患有雪盲，领队轻微雪盲`"。

1.  **冰崩**："`没有严重后果（雪，落下的冰块，但没有受伤）`"。

它并不完美，但看起来也不太糟糕。我们的最终标记数据集看起来是这样的：

```py
&gt;&gt;&gt; tagged_df.head(3)

   acc_id                   tag      prob  tag_id peakid                                          accidents               new_tag
0       0  respiratory problems  0.993878      22   EVER  Dewaele exhausted, shocked, needed O2 and was ...  respiratory problems
1       0        people falling  0.984008      20   EVER  Dewaele exhausted, shocked, needed O2 and was ...        people falling
2       0             frostbite  0.922237       9   EVER  Dewaele exhausted, shocked, needed O2 and was ...             frostbite
```

在下一节中，我将向您展示我是如何创建本文开头部分的排序流图的。

* * *

## 作为排序流图进行绘图

我想以某种方式绘制每个标签每个山峰的标签计数。然而，由于珠穆朗玛峰比其他山峰有显著更多的探险，我决定创建一个 `count_frac` 列表，其值等于 `count / no_exped`：

```py
&gt;&gt;&gt; tag_count_df.head()

  peakid                new_tag  count  no_exped  count_frac
0   AMAD   respiratory problems     75      1525    0.049180
1   AMAD              frostbite     68      1525    0.044590
2   AMAD         people falling     33      1525    0.021639
3   AMAD            hypothermia     32      1525    0.020984
4   AMAD  high-altitude illness     26      1525    0.017049
```

列表 `count_frac` 表示与特定标签相关的任何给定山峰所有探险中发生事故的比例。然后我使用一个 [排序流图](https://datavizproject.com/data-type/sorted-stream-graph/) 来绘制 `count_frac`。为什么？只是为了好玩（排序流图通常不会是我的选择，但对于这个数据集，我很好奇它会是什么样子）。

### “裸骨”图表

我最近开始编写一个小型的 Python 包，名为 `pyllplot`（非常新，仍在进行中），我可以使用它来创建排序流图。要使用此包，我从 [GitHub 仓库](https://github.com/karlahrnndz/pyllplot) 安装了它：

```py
pip install git+https://github.com/karlahrnndz/pyllplot.git
```

然后我按照以下方式创建了裸骨排序流图：

```py
from pyllplot import SortedStream

# Make sorted stream graph
sorted_stream = SortedStream(
    tag_count_df,
    x_col="new_tag",
    height_col="count_frac",
    label_col="peakid",
    pad=0.0,
    centered=True,
    ascending=True,
)
color_palette = ["#ca0203", "#131220", "#ead8da", "#f2b202", "#48c8f6"]
sorted_stream.plot(filepath=PLOT_FILEPATH, color_palette=color_palette, title=None, figsize=(14, 6))
```

**免责声明**：我正在修改实现方式，因此 `SortedStream()` 的使用可能在不久的将来发生变化。

这是直接从 Python 中得到的图表的样子：

![使用自定义 Python 包创建的初始排序流图 - 作者图片](img/a8cb6c24014df84f0e155c35e85d08e3.png)

使用自定义 Python 包创建的初始排序流图 - 作者图片。

x 轴指定标签，颜色指定山峰。对于每个 (标签，山峰) 组合，带的宽度等于 `count_frac`，即该山峰探险中与所讨论标签发生事故的探险比例/百分比。`count_frac` 值最高的山峰位于顶部，其次是 `count_frac` 值第二高的山峰，依此类推。在标签之间，使用单调插值来插值带的宽度和位置。

### 在 Adobe Illustrator 中进行抛光

这里是我清理图表时遵循的步骤的几个检查点：

+   **[步骤 1]** 在 Illustrator 中打开图表，取消所有元素组合，释放剪辑蒙版，并删除不必要的元素：

![Illustrator 中的第一步 - 作者图片](img/707f221c51673c5d08fb0d3e7f7803bf.png)

Illustrator 中的第一步 - 作者图片。

+   **[步骤 2]** 选择 5 个带，删除轮廓，并轻微平滑路径（可能难以看出，但带的轮廓比之前更平滑）：

![作者图片](img/a3ef6e79377eb4a66c0eecae534aca30.png)

作者图片。

+   **[步骤 3]** 添加与标签对齐的深色垂直条，将它们的透明度模式设置为“颜色融合”，并将它们的不透明度降低到 50%：

![作者图片](img/ab59b0d4597d239997dbbb9a095fd690.png)

作者图片。

+   **[步骤 4]** 使用形状构建工具删除条的不必要部分（我还稍微平滑了路径）：

![作者图片](img/c0b6e11cbf68d23f96613716fd812874.png)

作者图片。

+   **[步骤 5]** 添加纸张纹理（我使用了[Kiwihug](https://unsplash.com/@kiwihug?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/white-wall-paint-with-black-line-qv05FvdE26k?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的这个纹理[链接](https://unsplash.com/photos/white-wall-paint-with-black-line-qv05FvdE26k)），并将波段透明度模式更改为“乘法”。我还将黑色波段移动到顶部：

![图片由作者提供。](img/db77e6e5fd978d9f188a31961e7a4598.png)

图片由作者提供。

+   **[步骤 6]** 改变字体，添加注释，编辑图例，并调整布局：

![最终图像。 - 图片由作者提供。](img/1709544b4d7ba2e187a73cb91241888c.png)

最终图像。 – 图片由作者提供。

**这就完了！** 这是最终的图表。

看起来珠穆朗玛峰通常位于顶部，除了在“冻伤”和“呼吸问题”的情况下，这些在珠峰的探险中更常见（相对于探险次数）。

* * *

## 最后的想法

### 关于标记过程：

运行时间较慢（大约一个小时）。

+   使用更多的工人数量自然会加快速度。

+   如果你正在处理更大的数据集，你可以考虑使用像谷歌的“Gemini”或 OpenAI 的“GPT”这样的模型，并让模型一次标记多个事故报告。

在第一种情况下，你可能需要支付增加工人数量的费用，而在第二种情况下，你可能需要花费时间设计提示词，并（可能）支付增加 API 请求限制的费用。

### 关于剧情：

正如我提到的，在这种情况下，排序流图并不真正合适（因为 x 轴不是连续变量）。如果这个可视化不是个人项目的一部分，我会选择不同的[图表类型](https://datavizproject.com/)。

我还应该提到，在 Illustrator 中平滑路径会稍微影响数据。在现实世界的场景中，你可能希望将这种平滑保持在最低限度。尽管如此，在这种图表中，每个波段相对位置（从上到下）是最重要的特征，稍微更多的平滑并不一定是大问题。

### 代码：

该项目的完整代码可以在[GitHub](https://github.com/karlahrnndz/mountain-accidents-medium)上找到。

### 评估性能：

如果你真的需要评估性能或正在寻找一种更原则性的方法来选择参数（如标签接受阈值），你可以考虑手动标记数据集的一个子集，并与模型结果进行交叉引用。

### 提高性能：

除了调整超参数（如标签接受阈值）之外，你可以考虑尝试其他模型并合并它们的结果。当然，你可能需要考虑你更关心的是精确度还是召回率。
