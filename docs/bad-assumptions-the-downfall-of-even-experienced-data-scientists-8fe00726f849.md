# 错误的假设 – 即使经验丰富的数据科学家也会陷入的困境

> 原文：[`towardsdatascience.com/bad-assumptions-the-downfall-of-even-experienced-data-scientists-8fe00726f849`](https://towardsdatascience.com/bad-assumptions-the-downfall-of-even-experienced-data-scientists-8fe00726f849)

### 统计学

![Gordon Johnson 在 Pixabay 上的图片](img/644c324c8b912fc1b988fb43426926b6.png)

图片由 [Gordon Johnson](https://pixabay.com/users/gdj-1086657/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=4296272) 在 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=4296272) 提供

**在处理任何形式的数据时，不可避免地需要做出假设。数据通常，由于其本质，是不完整和不完美的。尽管如此，我们的工作是尽我们所能解释和提取意义。**

**然而，总有可能关于数据的错误假设会扭曲最终结果，以至于结果具有误导性，甚至更糟，完全没有意义。**

**我认为这可能会发生在经验丰富的从业者以及那些新进入该领域的人身上。**

**但这是如何发生的？我们能做些什么来减轻它？**

* * *

## 简介

在我的职业生涯早期，我是一名工程师，处理实验空气动力学。这需要处理和解释从现实世界获取的大量不完美的实验数据。

在我工作的办公室中有一个非常常见的格言（我已经降低了真实说法的语气，请根据需要插入适当的咒骂词）：

> 假设是所有**真正糟糕的错误**的根源
> 
> - 办公室格言

这是一个极好的提醒，容易记住，而且往往绝对正确。

此外，你的**初始**假设，按照定义，发生在分析的开始阶段，因此在整个分析过程中具有重大影响。如果它们放置不当，它们因此会产生重大影响。

那么，我们最初是如何陷入困境的呢？

## 错误的假设

![George Becker 在 Pexels 上的照片](img/fe242bf3231d5521f0d4f71b37d5b66f.png)

图片由 [George Becker](https://www.pexels.com/photo/1-1-3-text-on-black-chalkboard-374918/) 在 [Pexels](https://www.pexels.com) 提供

首要的原因可能是缺乏经验。

### 缺乏经验

在缺乏对主题的了解时，很容易做出错误的假设，这是可以理解的。我不会在这里过多地讨论它，因为它是专业成长的一部分。此外，更有经验的同事**应该**纠正并引导你走向更合适的方向（希望如此）。

将准确性作为深度学习模型的度量标准过度使用是这一级别错误假设的一个很好的例子。

### 专家

真正的问题是当更有经验的从业者陷入困境时，因为后果要深远得多，影响也更广泛。

从我的个人经验来看，我会认为有两个项目经常出现。第一个与数据科学相当具体，但第二个则更为通用，适用于很多，如果不是所有领域：

1.  缺乏彻底的初始**统计**数据分析

1.  过度依赖以往的经验

第二个项目是真正的危险，并且经常与第一个项目同时发生。

## 统计分析和经验

![由 Pete Linforth 在 Pixabay 上拍摄的照片](img/15cf82afb6b0f359f13299217986b874.png)

图片由 [Pete Linforth](https://pixabay.com/users/thedigitalartist-202249/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=8223694) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=8223694)

机器和深度学习模型基本上是“黑盒”。你输入数据，中间发生一些相当神奇且不透明的操作，然后它们输出结果。这些输出的有用性很大程度上取决于你输入的内容。

通常，似乎有巨大的重点放在设置和调整模型上，而对即将输入模型的（无聊的？）**理解**阶段关注较少。这是确保对数据和解决问题的适当模型或技术做出错误假设的一种方法。

> 他们输出的有用性很大程度上取决于你输入的内容……垃圾输入，垃圾输出。

统计学作为一个数学领域已经存在很长时间了。它有一套广泛的工具，可以非常快速地了解你的数据集的各种特征。

然而，从我看到的来看，经典统计学作为初始分析工具的使用却非常不足。

重要的是，统计学非常客观。而人类则是痴迷于寻找模式，即使模式不存在，或者具有误导性。一个非常明显的例子是[随机游走](https://en.wikipedia.org/wiki/Random_walk)，你可能会**看到**模式，但它们对分析没有提供任何有用的信息。

### 成为机器人

![由 Rock'n Roll Monkey 在 Unsplash 上拍摄的照片](img/cfda33e8739dc1bdeb47b694740f2bdf.png)

由 [Rock’n Roll Monkey](https://unsplash.com/@rocknrollmonkey?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/blue-plastic-robot-toy-R4WCbazrD1g?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 拍摄的照片

数据有时可能会非常具有欺骗性，这可能导致那些经验更丰富的人跳过经过验证的初始检查方法。相反，他们过分依赖经验来做出初始假设。

> “这看起来很熟悉，我已经知道这里要做什么，所以我可以跳过我的常规检查”
> 
> - 即将度过糟糕一周的人

我几乎可以说你应该在运用统计学和任何其他你可以进行的初始“检查”时像机器人一样，在你甚至考虑进入深度/机器学习技术之前。

为什么？因为你是一个人。今天的工作环境可能很紧张，你会感到疲惫、分心、厌倦、生病，以及时间紧迫，还有许多其他压力。跳过这些初始检查可能带来的潜在缓解非常诱人，尤其是考虑到**大多数**时候你都会因为你的专业经验而逃脱。

> …你最终会犯错误，无论你的经验如何…

然而，无论你的经验如何，你最终都会犯错误，而且出于某种原因，它似乎总是在最糟糕的时候发生！

统计学（以及你拥有的任何其他理智检查）提供了一个客观的安全网，并将为持续做出**良好**的假设提供坚实的基础。

当然，使用你的经验，但**结合**客观方法……在必要时成为一个机器人，这可以在后续过程中节省你许多夜晚的冷汗！

## 一个例子

![由 Akriti Singh 在 Unsplash 上的照片](img/caad8f174acefd283d09912cafd34559.png)

由[Akriti Singh](https://unsplash.com/@akriti_singh?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/brown-wooden-door-on-gray-concrete-wall-rgy4Xggq5o4?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

对于那些认为自己不会受到这种影响的人来说，我提供的是数学领域这种确切问题的一个可能最好的例子。蒙提霍尔问题。

这是一个著名的问题，所以你可能听说过。如果没有，在查找答案之前，一定要仔细思考。

### 问题

有三个门，其中一个门后面是你想要赢得的奖品。其他两个门后面什么都没有。

让我们称这些门为‘A’，‘B’和‘C’。

你必须最初选择一个门。（比如说你选择了‘A’。）

我现在将打开剩下的两个门中的一个。我会总是揭示一个后面没有奖品的门。（在这个例子中，让我们说打开门‘C’。）

现在你已经选择了你挑选的门（‘A’），以及剩下的一个未关闭的门（‘B’）。在这两个门中，有一个门后面是你想要的奖品。

你现在必须回答的问题是：

**是坚持你最初挑选的门（‘A’）更好，还是切换到剩下的一个未关闭的门（‘B’）？记住，你想要奖品，它肯定在剩下的两个门中的一个后面。**

### 这为什么相关？

在我揭示答案之前，我想解释为什么这会与经验丰富的从业者以及过度依赖经验来做出假设，而不是求助于经过验证的分析方法相联系。

对于数学家来说，蒙提霍尔问题非常简单。这是一个非常、非常基本的概率问题。然而，它看起来如此直接和简单，以至于即使是经验丰富的数学家也犯了错误。

他们面对简单问题时做出了错误的假设，而不是依靠他们无疑花费多年时间掌握的广泛数学工具集来正确分析问题。

> …他们面对简单问题时做出了错误的假设

这个问题是由[Marilyn Vos Savant](https://en.wikipedia.org/wiki/Marilyn_vos_Savant)在 1990 年发表在[Parade 杂志](https://en.wikipedia.org/wiki/Parade_(magazine))上的。大量读者对这个问题的回应相当令人惊讶。最值得注意的是，许多拥有博士学位的学者写信表示，这个问题非常明显，而 Marilyn 的答案是错误的：

> 我收到了数千封信件，几乎所有的信件都坚持说我是错的，包括国防信息中心的副主任和来自国家卫生研究院的研究数学统计学家！在普通公众的信件中，92%的人反对我的答案，而在大学的信件中，65%的人反对我的答案。总的来说，十封信中有九封信完全不同意我的回复。
> 
> [Marilyn Vos Savant – marilynvossavant.com](https://web.archive.org/web/20130121183432/http://marilynvossavant.com/game-show-problem/)

一个来自***专业数学家***的回复示例：

> 由于你似乎喜欢直接切入要点，我也会这样做。你失败了！让我解释一下。如果一个门被展示为失败者，这个信息会改变剩余选择的概率，这两个选择都没有任何理由更可能发生，变为 1/2。作为一名专业数学家，我非常关注公众缺乏数学技能。请通过承认你的错误并在未来更加小心来帮助我。***罗伯特·萨克斯，博士，乔治·梅森大学***
> 
> –[marilynvossavant.com](https://web.archive.org/web/20130121183432/http://marilynvossavant.com/game-show-problem/)

### 答案

大多数人会说（包括一些数学家！）无论你是否换门，都没有关系，因为还剩下两个门，因此是 50-50。一个门有奖品，另一个没有。简单吧？实际上这远远不是真相。

实际答案是，**你应该总是换门**，因为如果你换门，赢得的机会是 2/3，而如果你坚持最初选择的门，机会只有 1/3。因此，换门有很大的优势。

即使在学习了正确答案之后，也倾向于抵制，因为仍然如此明显地只有两个门，因此只能是 50-50。

如果你仔细地坐下来玩这个游戏，你会看到你的错误（假设你一开始就做错了！）。

### 解释

实际上，通过非常简单的基本概率分析找到正确答案非常容易。

我认为最容易思考的方式是这样的：

1.  你最初选择带有奖品的门的概率是 1/3

1.  你最初选择没有奖品的门的概率是 2/3

为了使逻辑绝对清晰，如果你选择**不**换门，就跟随游戏并选择所有选项。

门 1 → 有奖品 门 2 → 没有奖品 门 3 → 没有奖品

独立变量是初始的门选择（因此有三种可能的起点）：

1.  最初选择门 1（有奖品）→ 主持人打开门 2（或门 3）→ 不要换门 → 赢得奖品

1.  最初选择门 2（没有奖品）→ 主持人打开门 3 → 不要换门 → 输掉

1.  最初选择门 3（没有奖品）→ 主持人打开门 2 → 不要换门 → 输掉

这意味着有两个机会会输，只有一个机会会赢……所以如果你不换门，你只有可能赢 1/3 的时间。相反，换门意味着你平均将有 2/3 的时间获胜。

现在，这仍然可能让你感到困惑，幸运的是，凭借今天可用的计算机能力，我们可以通过运行模拟来强行计算概率：

```py
# MONTY HALL SIMULATION

iterations = 100000 # how many times to run the simulation
switch_door = True  # do we switch our initial choice or not (True == swap)

doors = np.array(['A','B','C'])
win = 0
lose = 0

for _ in range(iterations):
    prize_door = np.random.choice(doors)
    initial_pick = np.random.choice(doors)
    unselected_doors = np.delete(doors, np.where(doors == initial_pick))
    if (prize_door in unselected_doors and switch_door) or (prize_door == initial_pick and not switch_door):
        win += 1
    else:
        lose += 1

print(f'Win percentage: {(100.0 * (win / iterations)):.1f}%')
```

上述代码的输出，总是在最后换门，是：**"获胜百分比：66.6%"**

…这就是你得到的结果，基本上，如果你换门，你将有 2/3 的机会获胜，正如预测的那样。这并不直观，但在数学和统计学上是正确的。

我已经将这段代码及其逐步分解放在了一个 Jupyter 笔记本中，这样你也可以尝试一下，如果你感兴趣的话：

> [**notebooks/monty_hall_simulation.ipynb at main · thetestspecimen/notebooks**](https://github.com/thetestspecimen/notebooks/blob/main/monty_hall_simulation.ipynb)

…或者如果你喜欢直接进入，你也可以在 Colab 中打开笔记本：

![](img/7d8803defadcaf07c9f41ec4963bd3a8.png)

## 结论

在众多领域，很容易依赖你的智慧而不是那些你可能非常熟练使用的经过验证的工具。

在某些情况下，这可能导致非常糟糕的假设。

即使拥有丰富的经验和最好的意图，你也可能发现自己处于这样的情况，即一个错误的假设，尤其是在项目的早期，会对后续产生重大影响。这时，纠正就变得非常困难。

一致地使用适当的工具，甚至在使用它们时有点像机器人，可以绝对救命。
