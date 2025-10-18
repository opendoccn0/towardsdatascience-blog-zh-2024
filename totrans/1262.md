# 水壶旁闲聊：生日悖论 🎂🎉

> 原文：[`towardsdatascience.com/water-cooler-small-talk-the-birthday-paradox-94ea294502c7`](https://towardsdatascience.com/water-cooler-small-talk-the-birthday-paradox-94ea294502c7)

### 数据科学 | 统计学

水壶旁闲聊：生日悖论 🎂🎉

![由作者使用 GPT-4 创建的图片](img/047c03c2e1114ecd5fbb540a4f06eb62.png)

由作者使用 GPT-4 创建的图片

水壶旁闲聊是一种特殊的小谈话，通常在办公室的水壶旁观察到。在那里，员工们经常分享各种公司八卦、神话、传说、不准确的科学观点、不谨慎的个人轶事，或者直接撒谎。什么都可以。所以，在我的水壶旁闲聊帖子中，我讨论了我在办公室听到的奇怪且通常科学上无效的观点，这些观点实际上让我无言以对。

这里是今天文章的水壶旁观点：

> 我在一个有 60 多人的办公室工作，上周其中两个人在同一天过生日。意识到他们共享生日后，他们进行了一次如下对话：
> 
> +   我简直不敢相信我们竟然在同一天过生日！
> +   
> +   是的，这种可能性有多大？
> +   
> ..每个人都评论说这很奇怪。一个疯狂、宿命的巧合…

🌌 🥳

但说真的，这种可能性有多大？快速估算一下，人们可能会认为这种事件发生的可能性非常低。然而，事实上，在一个相当大的群体中，任何两个人拥有相同生日的可能性相当高。

实际上，只需要 23 个人，就有 50%的可能性，其中任何两个人会共享他们的生日。另一方面，对于 366 个人来说，[根据抽屉原理，数学上可以保证](https://en.wikipedia.org/wiki/Pigeonhole_principle)至少有两个人会拥有相同的生日，前提是我们忽略闰年。但即使是我在办公室地板上的 60 多个人，概率也是 0.9941——非常高。然而，我们似乎都非常惊讶地意识到我们的生日与会计部的 Sara 相同，因为这看起来像是一种极不可能的事件。

> *🍨* **[DataCream](https://datacream.substack.com/)** 是一份提供数据驱动文章和数据、技术、人工智能和机器学习观点的通讯。如果你对这些主题感兴趣，请**[在此订阅](https://datacream.substack.com/)**。

# 生日悖论

因此，[生日悖论](https://en.wikipedia.org/wiki/Birthday_problem)指的是以下陈述，即使数学上已经证明并正确，但仍然非常反直觉，乍一看似乎是不正确的。

> 对于随机选择的 n = 23 个人，至少有两个人将会有相同生日的可能性超过 50%。

🎂🙄

但为什么会这样？让我们稍微看看这个数学原理：

我们想要计算在一个由 *n=23* 人组成的群体中，至少有两个人在同一天过生日的概率。但这似乎很难理解。也许先计算相反的事件会更简单——即，*没有任何两个人共享生日的概率*。然后，我们从 1 中减去这个值，以得到至少有一个共享生日的概率。

我们还做出以下假设：

+   一年中有 365 天——闰年不考虑在内。

+   每个人在 365 天中的任何一天出生的可能性都是相同的。

因此，对于群体中的前两个人，他们在不同日期过生日的可能性应该是 364/365 ~= 0.9972。也就是说，在 365 天中，有 364 天是第二个人可以选择的生日，以便它与第一个人的生日不同。

现在，考虑这个群体中的第三个人，他们与第一和第二个人都有不同生日的可能性应该是 363/365 ~= 0.9945。换句话说，鉴于第一和第二个人在分开的日期过生日，只有 363 天是第三个人可以选择的生日，以便它不与之前的任何生日重合。

同样，我们可以将这个计算扩展到群体中的其余 *n* 个人。很明显，对于每个后续的人，可用的日期越来越少，最终第 *n* 个人拥有独特生日的概率是：

![Probability of the nth person having a different birthday from all the previous / Image by the author](img/154340af8a739654748f071baf92f405.png)

Pr*obability of the nth person having a different birthday from all the previous / Image by the author*

然后，我们可以计算“*n 个人中没有任何两个人共享生日*”的总概率作为一个**依赖概率**——所有单个概率的乘积，每个概率都依赖于前面的结果。

![n 个人群体中任意两个人不在同一天过生日的概率 / 图片由作者提供](img/6403e3d65cecb35a8bc9b1ac39848e20.png)

n 个人群体中任意两个人不在同一天过生日的概率 / 图片由作者提供

因此，既然我们已经定义了逆概率，我们也可以轻松地计算出我们感兴趣的另一个概率：

![n 个人群体中任意两个人在同一天过生日的概率 / 图片由作者提供](img/e2f6ba3e33db584991a15b7c5413f08b.png)

n 个人群体中任意两个人在同一天过生日的概率 / 图片由作者提供

我们可以使用 matplotlib 库快速绘制这个概率如何随着群体大小 *n* 的变化而变化：

```py
import matplotlib.pyplot as plt

# probability of at least two people sharing a birthday
def birthday_problem(num_people):
    days_in_year = 365
    prob_no_shared_birthday = 1.0

    for i in range(num_people):
        prob_no_shared_birthday *= (days_in_year - i) / days_in_year

    return 1 - prob_no_shared_birthday

# check for group sizes from 1 to 100
group_sizes = range(1, 101)
probabilities = [birthday_problem(n) for n in group_sizes]

# plot
plt.figure(figsize=(10, 6))
plt.plot(group_sizes, probabilities, label="Probability of shared birthday", color="blue")
plt.axhline(y=0.5, color='red', linestyle='--', label="50% Probability")
plt.title("Probability of at least two people sharing a birthday vs Group Size")
plt.xlabel("Group Size (n)")
plt.ylabel("Probability")
plt.grid(True)
plt.legend()
plt.show()
```

![图片由作者提供](img/b53a440f915ce3af0bf66e617b17a497.png)

图片由作者提供

## 这只是因为我们自私吗？

真正的问题是为什么这如此反直觉——为什么我们对问题的直观估计和预测如此不准确。一个合理的解释是，人们主要关心的是自己。也就是说，当我们说“*在大小为 n 的群体中，任意两个人有相同生日的概率是多少*”时，我们大多数人真正听到的是“*在大小为 n 的群体中，有与我相同生日的人的概率是多少**WITH ME***”。显然，这是一个不同的问题，导致概率要小得多。让我们再次尝试计算它有多小，再次通过计算逆概率。那个新的概率将是“*没有人与我共享生日*”。

对于我和另一个人，没有相同生日的概率将是 364/365，与之前相同。然而，这次对于任何新加入群体的人，他们没有与我共享生日的概率仍然是 364/365。因此，对于有 *n* 人的群体，任何一个人没有与我共享生日的概率将是：

![作者图片](img/068cefc597d23305fa4b070f43bbb686.png)

作者图片

…然后我们可以像以前一样计算出我们感兴趣的概率：

![作者图片](img/38b0c4736caf8ac3eba7c5fc9d10bb6c.png)

作者图片

最后，我们可以检查这个概率如何随着群体大小 *n* 的变化而变化：

```py
# probability of at least one person sharing your birthday in a group
def birthday_match_for_me(group_size):
    days_in_year = 365
    prob_no_match_for_all = ((days_in_year - 1) / days_in_year) ** (group_size - 1)
    return 1 - prob_no_match_for_all

# check for group sizes from 2 to 100
group_sizes = range(2, 500)
probabilities = [birthday_match_for_me(n) for n in group_sizes]

# plot
plt.figure(figsize=(10, 6))
plt.plot(group_sizes, probabilities, label="Probability of sharing your birthday", color="green")
plt.axhline(y=0.5, color='red', linestyle='--', label="50% Probability")
plt.title("Probability of at least one person sharing your birthday vs Group Size")
plt.xlabel("Group Size (n)")
plt.ylabel("Probability")
plt.grid(True)
plt.legend()
plt.show()
```

![作者图片](img/eb51918342f9708f57173dcefe224b37.png)

作者图片

的确，通过这个问题的新改革，对于初始问题中的 23 人群体，计算出的概率非常小——仅为****5.8**6**%，这在直观上可能看起来是解决初始问题的逻辑、正确解决方案。这次概率随着群体大小 *n* 的增长而缓慢增长，需要 254 人组成的群体才能达到 50%的概率，即我们与某人有相同的生日。

## 难道只是我们数学不好吗？

除了我们专注于自身并且经常难以看到鼻子之外，对生日悖论的另一个逻辑解释是，人们通常在统计学上遇到困难。再次，我们愚蠢的小小人类大脑无法有效地解释像概率、组合或许多元素之间的相互作用这样的概念。

例如，我们可能难以掌握随着群体规模增长的可能人配对数量的**二次增长**概念。特别是，对于有 *n* 人的群体，他们之间的可能配对组合是：

![大小为 n 的群体中的组合数量/作者图片](img/6542e7faa2949f4700250c327a71fb57.png)

大小为 n 的群体中的组合数量/作者图片

这个公式表明，随着小组规模 *n* 的增加，配对的数量会迅速增加。这解释了为什么即使是在相对较小的群体中，如 *n = 23*，共享生日的概率也会迅速上升。然而，*23*(23–1)/2* 并不是当我们第一次听说我们两位同事有相同生日时，自然出现在我们脑海中的数字。

再次，我们可以快速检查这个在 Python 中的表现：

```py
# number of pair combinations in a group of size n
def number_of_pairs(n):
    return n * (n - 1) // 2  #integer division

# check for group sizes from 2 to 100
group_sizes = range(2, 101)
pair_combinations = [number_of_pairs(n) for n in group_sizes]

# plot
plt.figure(figsize=(10, 6))
plt.plot(group_sizes, pair_combinations, label="Number of Pair Combinations", color="blue")
plt.title("Number of Pair Combinations vs Group Size")
plt.xlabel("Group Size (n)")
plt.ylabel("Number of Pair Combinations")
plt.grid(True)
plt.legend()
plt.show()
```

![作者图片](img/c86ea4521b81e269166ef4f77bb244a0.png)

作者图片

* * *

这个问题的一个额外的数学陷阱是我们无法理解一个事件是否是独立的。也就是说，许多人可能会假设每个新加入小组的人都是概率意义上的独立事件，这意味着每个新加入的人都有很小的、固定的机会——即（1/365）——与别人有相同的生日。

然而，事实并非如此。实际上，对于每个新加入小组的人，概率都会重新计算，因为匹配的概率取决于小组中已经存在的所有人。换句话说，增加更多的人会影响整体概率，因为可能的配对集会增长——概率是相互依赖的，而不是对每个人都是固定的。这样，每次增加都会使匹配发生的可能性越来越大。

## 在我心里的想法

让我们承认吧——我们的大脑根本不适合统计学！大多数时候，我们倾向于高估巧合事件的不可能性，主要是因为我们无法提出一个好的估计，无论是直觉上，还是通过遵循正确的计算步骤算法化地。似乎我们就是无法弄清楚。🤷‍♀️在我们的日常生活中，我们经常会对巧合感到惊讶——几率有多大，我们想知道？在去意大利旅行的途中随机遇到我们的老板，反复在我们的手机上注意到‘*11:11′’，在我们妈妈发信息给我们之前想到她，甚至遇到一个与我们同一天生日的人——每次我们都会惊讶得下巴都要掉下来。然而，正如生日悖论所显示的，这些看似不可能的巧合在数学上往往比我们想象的更可能发生。

## 喜欢这篇帖子？让我们成为朋友！

**📰***[Substack](https://datacream.substack.com/)*** 💌* **[Medium](https://medium.com/@m.mouschoutzi)*** 💼***[LinkedIn](https://www.linkedin.com/in/mariamouschoutzi/)*** ☕***[Buy me a coffee](http://buymeacoffee.com/mmouschoutzi)!*****

或者，看看我的其他水冷却器小讨论：

> [**水冷却器小讨论：赌徒谬误和毁灭**](https://contributor.insightmediagroup.io/water-cooler-small-talk-gamblers-fallacy-and-ruin-3f882707fd19)
