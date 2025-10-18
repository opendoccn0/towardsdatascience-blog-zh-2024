# 使用聚类算法进行球员招募

> 原文：[`towardsdatascience.com/using-clustering-algorithms-for-player-recruitment-98208d3a6cb4`](https://towardsdatascience.com/using-clustering-algorithms-for-player-recruitment-98208d3a6cb4)

### 体育分析

![由 Mario Klassen 在 Unsplash 上的照片](img/cb8c7461ad0b64ada489ebf5666b9578.png)

由[Mario Klassen](https://unsplash.com/@marioklassen?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

几天前，我有幸参加了一个由 xfb Analytics[1]、Transfermarkt[2]和匈牙利足球论坛[3]组织的足球分析黑客马拉松。

由于我们最近获得了分享我们工作的许可，我决定写一篇关于我所使用方法的博客文章。

目标是选择一支英超球队，分析他们的比赛风格，突出两个缺陷，并为球队准备两个各包含 5 名球员的名单，以帮助球队改进。前提是我们必须寻找填补两个不同位置（因此是“两个各包含 5 名球员的名单”）。

然后，从这两份名单中，我们必须选择每个位置的最佳目标，并进一步解释为什么他们是各自位置的最佳人选。

最终结果必须具有现实性，并且两名球员的价格总和必须低于 6000 万欧元（我们给出了他们的 Transfermarkt 估值）。

现在你已经知道了这关于什么，我想谈谈我的方法。我是一个热爱足球的数据科学爱好者，所以我不得不使用 Python 进行某种技术分析或建模。

这是我将如何构建这篇文章的结构：

+   初步分析

+   球员聚类

+   选择防守型中场球员

+   选择前锋

+   结论

> 请注意，正如所说，这是一个黑客马拉松。完成它的时间有限，资源相当匮乏。如果有足够的时间和数据，结果会更好。

### 初步分析

当谈到球员招募时，数据可能是我们最好的朋友。它不能保证未来会发生什么，但它让我们能够以纯粹客观的方式理解球员的过去和现在：他的比赛风格、他的资料、优点和缺点…

因此，我想让这个项目有 90%基于数据，让常识在剩下的 10%中占主导地位。

**我选择的球队是富勒姆**。为什么是富勒姆？首先，我不想选择任何顶级球队（即利物浦、曼城、阿森纳……）。在剩下的 15 支球队中，我并不关心，而且我对它们知之甚少。它们都必须有缺陷和优点，所以所有球队都是可能的选项。

我做了我所在位置的人会做的事情：让另一个人为我选择。是我的女朋友，她选择了富勒姆，因为他们目前排名第 12 位，也就是我们的号码。

我从未看过富勒姆的比赛，所以我开始深入研究。令我惊讶的是，我实际上认识他们的一些球员：阿达马·特拉奥雷、威廉、拉乌尔·吉梅内斯、伯恩德·伦诺和若昂·帕林哈。不错，对吧？

在阅读了一些帖子并观看了一些视频后，以下是他们对比赛风格的一些总结：

+   他们以 4-2-3-1 的阵型进行比赛，在防守时转变为 4-4-2（或 4-4-1-1）。

+   他们喜欢以控球为基础的打法，从后场开始构建。

+   他们的很多进攻都集中在边路和传中到禁区内。在反击中，他们也试图将球传向两翼。

+   你很少看到富勒姆高位逼抢。他们倾向于让对方先出来，然后再面对他们的中场封锁。

好吧，就像任何数据科学项目一样，了解数据的背景至关重要。在这个阶段，我觉得我们已经做到了。现在是时候找到我们需要解决的问题（即发现他们的两个缺陷）了。

本赛季富勒姆在两个不同的领域遭遇了重大挑战：

+   **构建**：本赛季他们在从后场构建时丢失了很多球。其他球队对他们施加的压力迫使他们主要依赖帕林哈，而另一位防守型中场（DM）并不是这种控球型足球的资产。

+   **进攻**：上个赛季米特罗维奇是他们的重要球员。一个进球多、质量高的传统前锋。他在去年夏天离开了球队，而球队至今未能找到合适的替代者。穆尼斯填补了这个位置，但他本赛季只进了 7 个球，与吉梅内斯、伊沃比、博比·里德或威廉的进球数相当。

关于球队的转会历史呢？我们可以在分析结束时提出哈兰德和罗德里作为前锋（ST）和防守型中场（DM）的候选人，但记住我们留下了 10%的常识空间？这就是我们应用常识的地方。

我们希望找到符合球队预算、哲学和地位的球员。看到哈兰德身穿富勒姆球衣几乎是不可能的。因此，我们必须熟悉球队过去的支出：

![富勒姆按赛季的球员转会费用，根据 Transfermarkt[2] - 图像由作者提供](../Images/69ce645be233615624937ab8a1112f4f.png)

富勒姆按赛季的球员转会费用，根据 Transfermarkt[2] - 图像由作者提供

我们看到 2022 年夏天发生了巨大的变化。球队现在可以负担得起花费大约 7000 万欧元，并投资了更昂贵的球员。因此，6000 万欧元的预算非常适合球队的位置，并且在一个球员身上花费 3000 万或 4000 万欧元并不会显得不成比例。

### 球员聚类

让机器学习进入讨论。

我的目的是创建具有相似特征的球员集群，并从那些具有我们所需要特征的集群中找到最佳目标。

因此，在数据已经清理完毕的情况下，我进行了缩放：

```py
num_vars = ['minutes_played', 'goals_cnt', 'shots_total_cnt',
       'shots_on_target_cnt', 'off_deff_aerial_duels_won_cnt',
       'fouls_suffered_cnt', 'offsides_cnt', 'tackles_total_cnt',
       'interceptions_total_cnt', 'clearances_total_cnt',
       'fouls_committed_cnt', 'passes_total_cnt', 'passes_accurate_cnt',
       'long_passes_total_cnt', 'long_passes_accurate_cnt']

onehot_vars = [
    'AM', 'D', 'DM', 'FW', 'GK', 'M', 'Sub'
]
num_x = data[num_vars].to_numpy()
onehot_x = data[onehot_vars].to_numpy()

# Scale numerical vars
scaler = StandardScaler()
scaled_x = scaler.fit_transform(num_x)

# Concatenate scaled_x and onehot_x
x = np.concatenate((scaled_x, onehot_x), axis=1)
```

这就是缺乏时间和资源可能造成最大伤害的地方：我使用了一套可用的数值变量。我希望使用更多和更好的特征。

然而，我所做的是相当简单的：将那些数值变量与独热编码分开，并使用 scikit-learn 的 StandardScaler[4]对第一组进行缩放。然后，我通过连接缩放后的数值特征和独热编码特征创建了一个`x`数组。

我用独热编码的是球员位置数据。我将它们简化为只有守门员（GK）、后卫（D）、防守中场（DM）、中场（M）、攻击中场（AM）、前锋（FW）和替补（Sub）。

准备就绪后，现在是时候创建聚类了。我没有任何标签，所以我不得不使用无监督学习算法。选定的一个是 K-Means。

对于不知道的人来说，**K-Means**是一种旨在将*n*个观测值划分为*k*个聚类的算法，其中每个观测值属于最近的均值所在的聚类（这被称为质心）。

我们知道*n*是我们 x 数组中（2306）的球员数量，但*k*（聚类数量）的数量是多少？确定*k*的最常用方法是称为**肘部法**，这是一种类似于肘部的图形方法，我们希望在肘部点得到我们的*k*。

“轮廓系数”也是一个可用的选项，但我保持了简单。以下是我是如何绘制的：

```py
sse = []
clusters = 50
for k in range(1, clusters):
    kmeans = KMeans(
        init="random",
        n_clusters=k,
        n_init=10,
        max_iter=300,
        random_state=42
    )
    kmeans.fit(x)
    sse.append(kmeans.inertia_)

ax = sns.lineplot(x=range(1, clusters), y=sse)
ax.set_xlabel("Number of Clusters")
ax.set_ylabel("SSE")
```

![肘部图 – 图片由作者提供](img/f9cb960805ceaca21756b55bd34d8e87.png)

肘部图 – 图片由作者提供

最优值一开始看并不真正清晰……它可能从大约 8 到 15 之间的任何地方。但是，理解这个最优点的另一种方式是“值开始几乎线性下降的点”。所以 15 是有意义的。

```py
# I'll use 15 clusters
k = 15
kmeans = KMeans(
    init="random",
    n_clusters=k,
    random_state=42
)
kmeans.fit(x)
data['cluster'] = kmeans.predict(x)
```

为了分析这些聚类，我将绘制聚类质心的平行坐标：

```py
centroids_df = pd.DataFrame(kmeans.cluster_centers_, columns=num_vars+onehot_vars)
centroids_df['cluster'] = centroids_df.index

fig, ax = plt.subplots(figsize=(12,6))
pd.plotting.parallel_coordinates(centroids_df, 'cluster', ax=ax, colormap='tab20')
fig.autofmt_xdate()
```

![所有聚类质心的平行坐标 – 图片由作者提供](img/75463955967261d5f29f3b7d0645def8.png)

所有聚类质心的平行坐标 – 图片由作者提供

这张图本身就能告诉我们每个聚类的很多信息。例如：

+   第 1 组有得分和射门很多的球员。他们也产生了很多越位…所以这些球员中大多数可能是前锋。

+   第 14 组有打了很多分钟的球员，但在所有统计数据中除了长传之外都“表现不佳”，在长传方面他们远远超过其他人。这些球员可能是守门员。

现在我们有了我们的聚类，目标是找到我们想要寻找球员的那些聚类。我使用的方法相当简单：我只是查看了一些顶级前锋和顶级防守中场球员的位置。

+   对于前锋，我考虑了勒万、哈兰德和凯恩等人。他们大多属于第 1 组（正如我们之前所猜测的）。

+   对于防守中场球员，我考虑了罗德里、基米希和祖比门迪（等人）。他们大多属于第 5 组。

因此，剩下的任务就是找到这两个聚类中市场价值总和低于 6000 万欧元，个人价值不超过 4000 万欧元的球员。幸运的是，我的数据集还有一个“平均评分”列，我使用它来对这些球员组合进行排序并挑选出最好的。

考虑到这些筛选条件并去除较老的球员，以下是基于聚类的 5 位最佳防守型中场球员：

+   若昂·内韦斯（本菲卡）

+   约尼·卡多索（贝蒂斯）

+   皮埃尔·莱斯-梅卢（布列斯特）

+   安东·斯塔奇（霍芬海姆）

+   斯蒂芬·尤斯塔基奥（波尔图）

虽然若昂·内韦斯的水平可能高于其他人，但这对于富勒姆来说不是一个现实的目标。内韦斯很可能会在今年夏天被一家顶级欧洲俱乐部签下，我们的球队无法与曼联等球队竞争。

因此，在应用了 10%的常识并简要分析了他们的球员档案后，选中的球员是**安东·斯塔奇**。他的比赛风格极其平衡，大多数统计数据都远高于同一位置的队友，并且拥有惊人的控球特点（这正是我们所寻找的）。

与帕林哈相比，他甚至还有额外的价值，那就是他的最后三分之一参与度：

![安东·斯塔奇的最后三分之一与禁区的参与度 – 图像来自 Cube[5]已获得许可](../Images/815c9320648486dd39fea097fcba1b48.png)

安东·斯塔奇的最后三分之一与禁区的参与度 – 图像来自 Cube[5]，已获得许可

至于前锋，以下是我们在所需聚类中搜索后的首选选项：

+   塞尔休·吉拉西（斯图加特）

+   伊万·托尼（布伦特福德）

+   维克托·博尼费斯（勒沃库森）

+   若昂·内韦斯（沃尔夫斯堡）

+   艾凡尼森（波尔图）

在这里，决定并不容易。博尼费斯可能是最佳目标，但同样，他可能也是这个夏天顶级球队的目标（顺便说一句，他是德甲最佳球队的最佳射手）。

因此，选中的前锋是来自斯图加特的**塞尔休·吉拉西**。他是一位非常全面的前锋，不仅具有出色的进攻特点，而且与其他前锋相比，控球统计数据令人难以置信。

更令人印象深刻的是他产生的射门次数和质量，使他成为几乎可以从任何地方得分（并且确实如此）的球员。下方的两个图表直观地解释了我刚才所说的内容：

![塞尔休·吉拉西的射门图表 – 图像来自 Cube[5]已获得许可](../Images/5342685c2e243838bae8bf9a0efffd11.png)

塞尔休·吉拉西的射门图表 – 图像来自 Cube[5]，已获得许可

### 结论

在这篇帖子中，我分享了为 xfb Analytics、Transfermarkt 和匈牙利足球论坛组织的足球分析黑客马拉松项目。

我利用我的数据科学技能创建了一个非常简单的 K-Means 模型来创建球员聚类，找到那些在世界级球员中扮演我需要填补位置的球员，并从这些聚类中为富勒姆找到其他更现实的目标。

我们没有预设簇的数量就使用了 K-means 算法，并使用*肘部方法*来确定 K 值。在确定了 15 个簇后，我们分析了每一个簇，并找到了那些拥有顶级球员的簇，在那里我们寻找我们的潜在签约对象。

我最终建议安东·斯塔奇（15M）担任防守型中场位置，与帕林哈并肩作战，以便从后场构建，优先考虑控球。作为前锋，我选择了塞尔胡·吉拉斯（40M），他本赛季表现惊人，我相信他可以在失去米特罗维奇后成为一个伟大的替代者。

虽然这种方法看起来非常小众，但实际上并非如此。K-means 算法不仅适用于足球或体育领域，在试图理解观众、客户或动物种类时也能派上用场。这种无监督算法因其简单性和潜力（还有更复杂和更好的方法）对数据专业人士来说可以是一个强大的工具。

```py
Thanks for reading the post! 

I really hope you enjoyed it and found it insightful. There's a lot more to 
come, especially more AI-based posts I'm preparing.

Follow me and subscribe to my mail list for more 
content like this one, it helps a lot!

@polmarin
```

* * *

### 资源

[1] [xfb Analytics](http://www.xfbanalytics.hu/)

[2] [Football transfers, rumours, market values and news | Transfermarkt](https://www.transfermarkt.co.uk/)

[3] [Football Forum Hungary 2024](https://footballforumhungary.hu/en)

[4] [sklearn.preprocessing.StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html)

[5] [Cube – Football, In depth](https://cube.xfbanalytics.com/en)
