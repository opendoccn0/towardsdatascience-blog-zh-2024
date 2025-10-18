# 水冷却器闲聊：为什么蒙提霍尔问题仍然困扰着我们？🐐🚗

> 原文：[`towardsdatascience.com/water-cooler-small-talk-why-does-the-monty-hall-problem-still-bother-us-cc50d906522c`](https://towardsdatascience.com/water-cooler-small-talk-why-does-the-monty-hall-problem-still-bother-us-cc50d906522c)

### 统计学

![由作者使用 GPT-4 创建的图像 / 所有其他图像由作者创建，除非另有说明](img/4a5d19694a360e787db9b13f8b961e61.png)

由作者使用 GPT-4 创建的图像 / 所有其他图像由作者创建，除非另有说明

水冷却器闲聊是一种特殊类型的闲聊，通常在办公室的水冷却器周围观察到。在那里，员工们经常分享各种公司八卦、神话和传说，不准确的科学观点，不谨慎的个人轶事，或者直接撒谎。什么都可以聊。因此，在我的水冷却器闲聊帖子中，我讨论了我在办公室听到的奇怪且通常缺乏科学依据的观点，这些观点让我无言以对。

这是今天帖子的水冷却器观点：

*‘-在一个游戏节目中，你可以在三个门中选择一个：一个门后面有一辆车，其他两个门后面有山羊。你选择了一个门，然后主持人揭示另一个门后面有一只山羊，并给你一个机会交换你最初选择的门和剩下的另一个门。你应该交换吗？*

*-不，我会坚持我最初选择的那扇门。无论如何，机会都是五五开。*

🚗🚪🐐 🤪

如果你之前没有认出它，这就是著名的蒙提霍尔问题。剧透一下，机会不是五五开；最初选择的门揭示出车的概率是 1/3，其他门是 2/3，因此，最佳策略是***始终交换最初选择的门。*** 疯狂，对吧？就像大多数统计学一样，蒙提霍尔问题完全不符合直觉，甚至有些荒谬，总是能让一些人大吃一惊。为了捍卫我的办公室同事，20 世纪最富有成效的数学家之一 [保罗·埃尔德什](https://en.wikipedia.org/wiki/Paul_Erd%C5%91s)，直到他看到相关的模拟，才对这些概率深信不疑。事实上，[大多数人都会做错这个](https://econpapers.repec.org/paper/wpawuwpex/9906001.htm)，除非他们已经熟悉这个谜题。

> *🍨* **[DataCream](https://datacream.substack.com/)** 是一份提供关于数据、技术、人工智能和机器学习的基于数据的文章和观点的通讯。如果你对这些主题感兴趣，请**[订阅这里](https://datacream.substack.com/)**。

## 蒙提霍尔问题

[[蒙提霍尔](https://en.wikipedia.org/wiki/Monty_Hall)](https://en.wikipedia.org/wiki/Monty_Hall_problem) 问题是一个概率谜题。它最初是在美国电视游戏节目 *Let’s Make a Deal* 中向观众介绍的，并以该节目原始主持人蒙提·霍尔的名字命名（duh!）。

![蒙提·霍尔先生 / 来源：维基百科公共领域 https://commons.wikimedia.org/wiki/File:Monty_hall_abc_tv.JPG](img/8ef6f63eb9ecc888843709c6f2884b7b.png)

蒙提·霍尔先生 / 来源：维基百科公共领域 [`commons.wikimedia.org/wiki/File:Monty_hall_abc_tv.JPG`](https://commons.wikimedia.org/wiki/File:Monty_hall_abc_tv.JPG)

这是蒙提·霍尔问题中发生的情况：

+   有三个关闭的门；其中一扇门后面有一辆闪亮的新车 🚗；另外两扇门后面各有一只山羊 **** 🐐🐐

+   你——参赛者——从三个门中选择一个，比如说门#1，希望门后有一辆车。

+   然后，主持人揭示了你没有选择的剩余两个门中的一个门后面有一只山羊。例如，他们打开门#3，揭示了一只山羊。

+   最后，你面临一个选择：保留你最初选择的门，或者将其与另一个剩余的关闭门交换。

那么，你会怎么做？这有关系吗？是 50-50 吗？

直觉上，我们倾向于相信机会是 50-50。毕竟，还剩下两个门，一个有车，一个有山羊。应该是 50-50，对吧？

不！😠

当你最初选择门#1 时，你选中车的概率是 1/3。这意味着车在另外两个门背后的概率是 2/3。当主持人揭示门#3 后面有一只山羊时，他并没有改变这样一个事实：门#2 和门#3 隐藏车的联合概率仍然是 2/3。通过消除门#3，这 2/3 的概率完全“重新分配”到门#2 上。通过这种方式，换门实际上给你提供了三个机会中的两个，而坚持你最初的选择只给你留下三个机会中的一个。

还没有说服你？让我们从不同的角度来看看。在三个门中的最初选择中，概率如下：

+   1/3 的概率选择一辆车

+   2/3 的概率选择一只山羊

换句话说，通过始终交换最初选择的门，我们有 1/3 的概率是在摆脱一辆车，有 2/3 的概率是在摆脱一只山羊。

## 看看门后

我们可以很容易地在 Python 中构建相应的模拟。三个门被表示为一个列表，其中 1 代表车，0 代表山羊。最初，参赛者随机选择一个门，然后主持人打开另一个门，揭示一只山羊。`switch`参数表示参赛者是否坚持他们的最初选择或切换到另一个剩余的门。最后，根据`switch`，我们检查参赛者是否获胜。这个过程重复`num_trials`次，这样就可以计算出每种策略（即坚持或切换）的获胜百分比。

```py
import random

def monty_hall_simulation(num_trials, switch):
    wins = 0
    for _ in range(num_trials):

        # Place the car behind one of the three doors
        doors = [0, 0, 0]
        car_position = random.randint(0, 2)
        doors[car_position] = 1  # 1 represents the car, 0 represents a goat

        # Contestant makes an initial choice
        contestant_choice = random.randint(0, 2)

        # Host opens a door with a goat (not the contestant's choice or the car)
        possible_doors_to_open = [
            i for i in range(3) if i != contestant_choice and doors[i] == 0
        ]
        door_opened_by_host = random.choice(possible_doors_to_open)

        if switch:
            # Contestant switches to the remaining unopened door
            contestant_choice = [i for i in range(3) if i != contestant_choice and i != door_opened_by_host][0]

        # Check if the contestant's choice has the car
        if doors[contestant_choice] == 1:
            wins += 1

    return (wins / num_trials) * 100

# Parameters
num_trials = 10000
switch_strategy = monty_hall_simulation(num_trials, switch=True)
stick_strategy = monty_hall_simulation(num_trials, switch=False)

print(f"Win rate when switching: {switch_strategy:.2f}%")
print(f"Win rate when sticking: {stick_strategy:.2f}%")
```

![](img/675603ff4f88309c2b6cfb43ea24b8c7.png)

看见了吗？不是 50-50。🤷‍♀️

我们还可以可视化各种试验次数的模拟结果，与名义概率进行比较：

```py
import matplotlib.pyplot as plt

# Run simulations for both strategies over increasing number of trials
trial_counts = [100, 500, 1000, 5000, 10000, 50000]
switch_win_rates = []
stick_win_rates = []

for trials in trial_counts:
    switch_win_rates.append(monty_hall_simulation(trials, switch=True))
    stick_win_rates.append(monty_hall_simulation(trials, switch=False))

# Plot the results
plt.figure(figsize=(10, 6))
plt.plot(trial_counts, switch_win_rates, label='Switch Strategy', marker='o')
plt.plot(trial_counts, stick_win_rates, label='Stick Strategy', marker='o')
plt.axhline(66.67, color='blue', linestyle='--', label='Theoretical Switch Win Rate (66.67%)')
plt.axhline(33.33, color='orange', linestyle='--', label='Theoretical Stick Win Rate (33.33%)')
plt.title('Monty Hall Problem Simulation')
plt.xlabel('Number of Trials')
plt.ylabel('Win Rate (%)')
plt.legend()
plt.grid(True)
plt.show()
```

![](img/297ab63cf43b1016206a8573667c417a.png)

因此，坚持最初选择的门的玩家有 1/3 的机会获胜，而交换最初选择的门的玩家有 2/3 的机会获胜。

## 如果有更多的门会怎样？

摩纳哥大厅问题的数学原理与游戏中选择的数量无关。事实上，游戏中涉及的选项越多，在选项缩小后切换的优势就越大。

更具体地说，如果有更多的门，比如说 *N*，那么我们最初选择正确的概率将是：

![](img/d0a3a03e00590ad9cc296adda0e7ccfd.png)

此外，汽车在另一扇门后面的概率将是：

![](img/505e46b288bb5ea5d6f333446f71a186.png)

如果主持人打开，比如说 *p*，个错误的大门，然后给参赛者机会用随机挑选的剩余门之一来交换，那么我们可以计算出新切换门的获胜概率。这将是在剩余的 *(N – p – 1)* 个门中包含汽车的概率，***假设***汽车在最初的 *N* 个门中的某个门后面。换句话说，这是一个相关概率：

![](img/1bf356624425e4684920eea52eb34b46.png)

…这总是大于 *1/N*。因此，即使主持人只打开了一个额外的门，交换最初选择的门也是有意义的！

当主持人消除所有错误的大门，除了一个之外，汽车在剩下的那个门后面的概率也变成：

![](img/91c0c44708bc7a034196de2d86d63648.png)

…随着门数量的增加而增大。我相信用大量 N 选项（而不是原始游戏中的 3 个门）来可视化游戏，可以更容易地直观地理解其统计数据。我们可能会对蒙提霍尔问题中剩余的 2/3 个门感到困惑，认为机会可能是 50–50。然而，如果我们考虑消除 998 个门中的 1 个，那么我们第一次尝试就选择了正确的 1 个门的可能性就非常小。因此，交换是有意义的。

* * *

一个很好的例子是 _[交易或无交易](https://en.wikipedia.org/wiki/Deal_or_No_Deal_(American_game_show))_ 游戏节目，尽管它并不完全等同于蒙提霍尔游戏，但在很大程度上反映了这种逻辑。特别是，在 *交易或无交易* 中：

+   有 26 个手提箱，里面装有各种金额的奖金，从小额到 100 万美元不等。

+   参赛者在游戏开始时选择一个手提箱，希望它包含最大的奖金。

+   随着游戏的进行，参赛者随机打开并消除其他手提箱和相应的奖金，缩小选择范围。

+   在游戏的某些阶段，主持人（或者更准确地说，银行家）会向参赛者提供一个交易，让他们用钱或另一个手提箱来交换他们的手提箱。

蒙提霍尔问题的切换逻辑也适用于这里。最初选择的公文包有 1/26 的机会包含最高奖项——这相当低。随着游戏的进行，消除其他公文包的事实并没有改变我们第一次尝试不太可能选择了最好的公文包这一事实。随着公文包数量的减少，切换（或接受交易）提供了在统计上赢得大奖更好的机会。

## 在我心头

与[生日悖论](https://contributor.insightmediagroup.io/water-cooler-small-talk-the-birthday-paradox-94ea294502c7)类似，蒙提霍尔问题是一个真实的悖论——即使数学上证明是正确的，但非常不符合直觉，乍一看似乎是不正确的。我们可以看到摆在我们面前的证据——逻辑证明和数值模拟都得出相同的结论。切换门是最佳策略。然而，我们真的无法理解这一点——对我们中的许多人来说，它可能感觉不符合直觉，甚至是不正确的。

我们很难摆脱这样的本能，即一旦主持人打开一扇门，留下两个选择，机会应该是 50–50。这种等概率假设深深植根于我们的直觉之中。它就像印在我们的脑海中一样，一旦面对任何事物的两种选择——硬币的两面、红/黑轮盘、真/假问题，实际上——它自动等同于 50–50 的机会。即使数字告诉我们不同，我们也很难绕过我们混乱的统计直觉，真正地逻辑思考。最终，我们可能在理智上接受结果，但在情感上，可能仍然会有所困扰。

有趣的是，这种接受反直觉概率的抵抗似乎是人类特有的局限性。[一项令人印象深刻的 2011 年研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC3086893/)发现，与人类不同，鸽子在玩了几轮蒙提霍尔游戏后，非常擅长学习在几轮后切换选择。通过试错，鸽子观察到切换会导致更好的结果，并迅速调整了它们的行为。这是一个相当令人谦卑的提醒，即过度思考、错误的直觉和[认知偏差](https://medium.com/ai-advances/exploring-3-common-cognitive-biases-with-chatgpt-de313806cb30)可能会妨碍我们做出最佳决策。

![Hannah Markley 在 Unsplash 上的图片](img/8f876be9d2f585382da29e2b882ad309.png)

图片由[Hannah Markley](https://unsplash.com/@hrmarkley?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)提供

* * *

✨感谢阅读！✨

* * *

## 喜欢这篇帖子？让我们成为朋友！

**📰***[Substack](https://datacream.substack.com/)*** 💌* **[Medium](https://medium.com/@m.mouschoutzi)*** 💼***[LinkedIn](https://www.linkedin.com/in/mariamouschoutzi/)*** ☕***[买我一杯咖啡](http://buymeacoffee.com/mmouschoutzi)!*****

或者，看看我的其他水壶闲聊：

> [**水壶旁闲聊：生日悖论 🎂🎉**探究共享生日的反直觉数学，链接至 datascience.com](https://contributor.insightmediagroup.io/water-cooler-small-talk-the-birthday-paradox-94ea294502c7)
> 
> [**水壶旁闲聊：赌徒谬误和毁灭**](https://contributor.insightmediagroup.io/water-cooler-small-talk-gamblers-fallacy-and-ruin-3f882707fd19)
