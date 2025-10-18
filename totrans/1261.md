# 水壶旁闲聊：辛普森悖论

> 原文：[`towardsdatascience.com/water-cooler-small-talk-simpsons-paradox-caf98151db0e`](https://towardsdatascience.com/water-cooler-small-talk-simpsons-paradox-caf98151db0e)

### 统计学

![由作者使用 GPT-4 创建的图像 / 所有其他图像除非另有说明，均由作者创建](img/516f856fc5d2adff2878a913350312ce.png)

由作者使用 GPT-4 创建的图像 / 所有其他图像除非另有说明，均由作者创建

水壶旁闲聊是一种特殊的小谈话，通常在办公室的水壶旁观察到。在那里，员工们经常分享各种公司八卦、神话、传说，不准确的科学观点，不经意的个人轶事，或者直接撒谎。什么都可以。所以，在我的水壶旁闲聊帖子中，我讨论了我在办公室听到的奇怪且通常科学上无效的观点，这些观点让我无言以对。

* * *

这是今天文章的水壶旁时刻：

*让我们保持简单——我只需要一个数字来展示大局，即聚合数据。没有必要使事情过于复杂…*

当然，但如果大局隐藏了真实的故事呢？🤷🏻‍♀️ 如果事情实际上只是复杂的呢？商业用户喜欢“只有一个数字”的概念——它简单、干净、易于理解。然而，现实很少与“只有一个数字”相吻合。更多的时候，现实世界要复杂得多，有着层层叠叠的信息和细节，一个数字无法告诉我们真正发生的事情。

聚合数据无法完全揭示故事的全貌，其中最迷人的例子之一就是我在本文中将详细探讨的辛普森悖论。

所以，系好安全带，因为这将是一次刺激的旅程！🏇🏻

* * *

> *🍨* **[DataCream](https://datacream.substack.com/)** 是一份提供数据驱动文章和数据、技术、人工智能和机器学习观点的通讯。如果您对这些主题感兴趣，请**[订阅](https://datacream.substack.com/)**。
> 
> [**Maria Mouschoutzi, PhD – Medium**](https://medium.com/@m.mouschoutzi)

* * *

## 但这真的是一个悖论吗？🤨

[辛普森悖论](https://en.wikipedia.org/wiki/Simpson%27s_paradox)，以统计学家[爱德华·H·辛普森](https://en.wikipedia.org/wiki/Edward_H._Simpson)的名字命名，是一种统计现象，其中在多个数据组中出现的趋势，在所有数据合并时反转或消失。虽然这是一个相当宽泛的定义，涵盖了各种不同的情况，但辛普森悖论本质上关于***如何汇总数据可以隐藏或错误地表示子群体层面的模式***，并且可以在任何分析数据的领域中发生：医学、体育、商业、社会科学——任何有数据的地方。例如，辛普森悖论最著名的例子之一是[加州大学伯克利分校性别偏见研究](https://homepage.stat.uiowa.edu/~mbognar/1030/Bickel-Berkeley.pdf)，其中汇总的录取率似乎显示出对女性的偏见，但按部门分析则揭示了不同的故事。另一个指示性的例子是[这项医学研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC1339981/)，比较两种治疗肾结石的方法，最有效的治疗方法取决于我们选择的分析水平。

与[生日悖论](https://medium.com/towards-data-science/water-cooler-small-talk-the-birthday-paradox-94ea294502c7?source=user_profile_page---------4-------------dce3cb684eae---------------)或[蒙提霍尔问题](https://contributor.insightmediagroup.io/water-cooler-small-talk-why-does-the-monty-hall-problem-still-bother-us-cc50d906522c)类似，辛普森悖论实际上并不是一个悖论，而是一个真实的悖论。也就是说，在基础数学和逻辑中并没有真正的矛盾，然而，结果感觉非常不符合直觉和自相矛盾。我们天生倾向于信任汇总数据，隐含地假设它们提供了对底层数据发生情况的可靠表示。但当实际情况并非如此时，事情就会感觉不对劲。这就是为什么辛普森悖论很重要——因为它让我们很容易依赖于表面数字，仅仅因为它们*看起来正确*，而没有对*实际上发生了什么*进行任何额外的思考。理解辛普森悖论不仅仅是一项智力练习。相反，它对数据驱动的决策有实际意义，使我们能够避免误导性的结论并构建更好的模型——如果我们这样做的话。

从根本上说，辛普森悖论是由于数据底层子群体在大小或其他某些基础特征上的显著差异而发生的。广义上，这个悖论可以归因于两个常见的成因：

1.  数据子群体中不平衡的权重，导致汇总结果偏差

1.  混淆变量，影响自变量和因变量

* * *

### 1. 汇总不平衡的权重

当某些子组对整体数据集的贡献不成比例时，不平衡的数据会导致辛普森悖论。换句话说，一些子组被过度代表，而其他子组则被代表性不足，导致一个可能具有误导性的汇总视图。

想象一家公司根据员工在两个项目——项目 1 和项目 2——中完成的任务数量来评估两位员工，约翰和简的生产力。

![图片](img/6f49e1c27ecc42705ab33051bf14cd90.png)

没有 wonder 为什么简在她的绩效评估中如此愤怒！🔥尽管在两个项目中都实现了更高的完成率——项目 1 中为 25.3% 对 25.0%，项目 2 中为 32.1% 对 31.4%——但汇总数据表明约翰的整体表现优于她（31.0% 对 27.0%）。这是怎么回事？

这种矛盾产生的原因是约翰在项目 2 中处理了不成比例的大量任务，那里的完成率更高。与此同时，简在每个单独项目中的更强表现被跨项目的总任务数的加权所掩盖。如果我们只看汇总数据，我们可能会被误导，认为约翰是整体表现更强的那个人。

这就是为什么在得出任何结论之前，分解数据和分析子组级别的模式如此重要的原因。在确定此类问题后，我们可以通过使用标准化指标有效地解决它。通过标准化数据，我们可以平衡不同子组的贡献，确保每个子组在整体结果中得到平等的代表。

![图片](img/d124264dc5fe198cdb7cba355500a94d.png)

回到约翰和简的表现评估，我们可以选择对两个项目分配相等的权重，无论任务分配如何，只需平均项目 1 和项目 2 的完成率。从这个角度看，简的表现更好（28.7% 对 28.0%），因为她在两个项目中的优越完成率得到了平等的重视。然而，这并不一定是一个更正确的方法——这最终取决于我们最终想要测量什么。然而，关键是要理解不同的汇总方法——如加权与标准化——会产生不同的结果、结论和解释。

*** 

### 2. 相关性不等于因果关系

另一个导致辛普森悖论的原因是我们倾向于混淆[相关性](https://en.wikipedia.org/wiki/Correlation)和[因果关系](https://en.wikipedia.org/wiki/Causality)。根据定义，相关性衡量两个变量一起移动的程度。另一方面，因果关系表明一个变量的变化*直接导致*另一个变量的变化。

显然，相关性可能也是因果关系，也可能不是。然而，仅从观察 X 和 Y 之间的相关性，我们无法判断 X 是否导致 Y，Y 是否导致 X，或者是否存在另一个，第三个，*[混杂变量](https://en.wikipedia.org/wiki/Confounding)* Z，它同时导致 X 和 Y。我们需要一些额外的东西才能声称 X 和 Y 之间存在因果关系，比如对 X 如何导致 Y 的机制的一个合理的解释，X 在时间上持续先于 Y，确保没有其他混杂变量，甚至实验证据。

然而，当需要分析一个固定的、预先存在的数据集时，这些大多数都是一种奢侈。在我们试图了解发生了什么并构建一个有意义的叙述的过程中，*我们喜欢*在任何地方看到因果关系，并随意得出结论。最终，似乎我们更关心一个有意义的叙述，而不是一个真实的叙述。

我们可以用 Python 轻松创建一些虚拟数据来进一步说明这一点。假设我们想探索每个员工每周允许远程工作的小时数与某种协作分数之间的关系。让我们还假设员工属于三个不同的角色——数据科学家、项目经理和销售代表。

```py
import numpy as np
import pandas as pd

np.random.seed(42)

# generate dummy data where collaboration depends on hours of remote work
group_a = pd.DataFrame({
    "Group": "Data Scientists",
    "Remote Work Hours": np.random.uniform(8, 10, 100),  
})
group_a["Collaboration Score"] = 2 + (2 * group_a["Remote Work Hours"]) + np.random.normal(0, 1.5, 100) 

group_b = pd.DataFrame({
    "Group": "Project Managers",
    "Remote Work Hours": np.random.uniform(7, 9, 100),  
group_b["Collaboration Score"] = 6 + (2 * group_b["Remote Work Hours"]) + np.random.normal(0, 1.5, 100) 

group_c = pd.DataFrame({
    "Group": "Sales Representatives",
    "Remote Work Hours": np.random.uniform(6, 8, 100), 
})
group_c["Collaboration Score"] = 10 + (2 * group_c["Remote Work Hours"]) + np.random.normal(0, 1.5, 100) 
```

然后，我们可以使用 Plotly 创建远程工作小时数与协作分数的散点图。

```py
import plotly.express as px

# scatter plot w single trendline
fig = px.scatter(
    data,
    x="Remote Work Hours",
    y="Collaboration Score",
    trendline="ols",  
    title="Collaboration Score vs. Remote Work Hours (Single Regression Line)"
)

fig.update_traces(marker=dict(color="blue"))

fig.update_layout(
    xaxis_title="Remote Work Hours (per week)",
    yaxis_title="Collaboration Score",
    height=600,
    width=1000
)

fig.show()
```

![图片](img/8e0883a7dab73a70c97430bfc89ed361.png)

哎，很明显！员工远程工作的时间越长，他们之间的协作就越少。我们应该完全禁止远程工作，把每个人都带回办公室！👍

但是，我们也可以在图表中包含员工的职位名称。

```py
# scatter plot w multiple trendlines
fig = px.scatter(
    data,
    x="Remote Work Hours",
    y="Collaboration Score",
    color="Group",
    trendline="ols", 
    title="Collaboration Score vs. Remote Work Hours with Controlled Slopes"
)

fig.update_layout(
    xaxis_title="Remote Work Hours (per week)",
    yaxis_title="Collaboration Score",
    height=600,
    width=1000
)

fig.show()
```

![图片](img/bcfcbe81fc7662df99a6b98b1779d0e0.png)

哎呀！

看起来，相关性与我们最初想的相反。现在，我们在图表中也加入了不同员工角色的维度，似乎员工远程工作的时间越长，他们之间的协作就越多。

那么，发生了什么事？

看到第一张图，我们立即注意到远程工作小时数与协作之间的相关性。根据我们对远程工作的感受，我们可以非常容易地将这种相关性解释为因果关系——更多的远程工作小时数*导致*员工之间的协作减少。

在第二张图表中，随着员工群体通过颜色编码引入，很明显这是一个混杂变量。也就是说，员工群体是导致远程工作小时数和协作评分的**共同原因**。例如，数据科学家角色通常需要长时间集中、独立和个人的工作，其中协作不那么关键。因此，这样的角色自然需要较少的协作，可以利用更多的远程工作时间。相反，销售代表角色则严重依赖团队互动和面对面协作，通常需要办公室或现场存在。因此，这样的角色本质上需要更高的协作，不能在家工作那么长时间。

通常，可以通过识别可能影响独立变量和因变量的变量，并将它们纳入分析或模型中来解决这个问题。通过这样做，我们可以承认它们的影响，并揭示感兴趣变量之间的真正关系。

然后，为什么复杂化事情呢？也许我们只应该展示第一张图，让大家回到办公室。 🙃

## 在我心中

很容易随意扔一些 SQL，处理一些数字，然后确定‘*只有一个数字*’，来证明我们已决定相信的事情。然而，现实生活很少如此简单直接——现实要复杂得多，通常需要我们深入挖掘，以发现有意义的见解并讲述可能不方便且挑战我们假设的故事。

通常情况下，数据聚合会消除子群体差异，可能会隐藏在子群体层面可见的有意义的不同和关系。这就是为什么在分析中，数据拆分应该始终是第一步且不可协商的步骤。这允许我们在得出任何结论之前，分析那些可能被隐藏的子群体层面的模式。

正如[乔丹·艾伦伯格教授](https://en.wikipedia.org/wiki/Jordan_Ellenberg)所说，‘*这里没有矛盾，只是对同一数据的两种不同思考方式*’。我们不需要在聚合数据或拆分数据之间做出选择——相反，我们应该结合两种视角，以实现更细腻和准确的现实表征。最终，辛普森悖论强调了在数据分析中理解背景的重要性**。**在不理解子群体动态的情况下进行数据聚合可能会隐藏重要的子群体层面关系，并导致我们得出与实际情况不符的结论和决策。

* * *

✨感谢阅读！✨

* * *

## 喜欢这篇帖子？让我们成为朋友：

**📰***[Substack](https://datacream.substack.com/)*** 💌* **[Medium](https://medium.com/@m.mouschoutzi)*** 💼***[LinkedIn](https://www.linkedin.com/in/mariamouschoutzi/)*** ☕***[Buy me a coffee](http://buymeacoffee.com/mmouschoutzi)!*****

或者，看看我的其他水冷却器小讨论：

> [**水壶闲聊：为什么蒙提霍尔问题仍然困扰着我们？🐐🚗**对游戏节目谜题中反直觉数学的探讨](https://contributor.insightmediagroup.io/water-cooler-small-talk-why-does-the-monty-hall-problem-still-bother-us-cc50d906522c)
> 
> [**水壶闲聊：生日悖论 🎂🎉**对共享生日中反直觉数学的探讨](https://contributor.insightmediagroup.io/water-cooler-small-talk-the-birthday-paradox-94ea294502c7)
