# 多臂老虎机问题——一个面向初学者的指南

> 原文：[`towardsdatascience.com/the-multi-armed-bandit-problem-a-beginner-friendly-guide-2293ce7d8da8`](https://towardsdatascience.com/the-multi-armed-bandit-problem-a-beginner-friendly-guide-2293ce7d8da8)

**多臂老虎机 (MAB**) 是决策中的一个经典问题，其中代理必须在多个选项（称为“臂”）之间进行选择，并在一系列试验中最大化总奖励。这个问题得名于一个涉及老虎机赌徒的隐喻（单臂老虎机），每个老虎机都有不同的但未知的支付概率。目标是找到最佳策略来拉动臂（选择动作），并在一段时间内最大化赌徒的整体奖励。MAB 问题是对 **利用-探索** 权衡的一种花哨称呼。

多臂老虎机问题是一个在众多工业应用中出现的根本性问题。让我们来探讨它并检查解决它的有趣策略。

![由 Grok 生成的图像](img/5c2a4fdb3263a4976e94bcc3205afb43.png)

由 Grok 生成的图像

## 示例

你刚刚来到一个新城市。你是一名间谍，计划在这里停留 120 天来完成你的下一个任务。镇上有三家餐厅：意大利菜、中国菜和墨西哥菜。你希望在逗留期间最大限度地提高你的用餐满意度。然而，你不知道哪家餐厅最适合你。以下是三家餐厅的情况：

+   **意大利餐厅**：平均满意度评分为 8/10

+   **中国餐厅**：平均满意度评分为 6/10

+   **墨西哥餐厅**：平均满意度评分为 9/10

困境在于，当你开始时并不知道这些满意度评分。你将如何策略性地在 120 顿晚餐中选择最好的餐厅？

### 探索

假设你平均探索三家餐厅。换句话说，你每天访问每家餐厅 40 天。预期的满意度评分将为 (40 *8 + 40* 6+ 40 * 9) = 920。因此，平均每天满意度为 7.67。这是一个最优策略吗？如果你选择了墨西哥餐厅，你的平均满意度将是 9！

### 探索与利用

你不想探索太多。同时，你也不想随机选择一家餐厅并一直光顾它。你需要一种策略，该策略侧重于探索然后是利用——重新访问始终提供最高满意度的餐厅。这导致了 **探索-利用困境**，多臂老虎机算法帮助你平衡两者。

### ε-Greedy

**ε-Greedy** 算法是一种管理探索和利用的简单方法。

+   以概率 ε，你通过随机选择一家餐厅来尝试来探索。

+   以概率 1-ε，你通过选择迄今为止提供最佳满意度的餐厅来进行利用。

+   随着时间的推移，这种策略帮助你发现最好的餐厅，同时偶尔尝试新的选项。

以下 Python 代码模拟了 ε-Greedy 算法。真实的平均满意度分数遵循均值为 8、6 和 9，标准差为 1、2 和 1.5 的正态分布。

```py
import numpy as np

class EpsilonGreedy:
    def __init__(self, n_restaurants, epsilon):
        self.n_restaurants = n_restaurants
        self.epsilon = epsilon
        self.visits = np.zeros(n_restaurants)
        self.satisfaction = np.zeros(n_restaurants)

    def choose_restaurant(self):
        if np.random.random() < self.epsilon:
            return np.random.choice(self.n_restaurants)  # Explore
        else:
            return np.argmax(self.satisfaction / (self.visits + 1e-5))  # Exploit

    def update(self, restaurant, score):
        self.visits[restaurant] += 1
        self.satisfaction[restaurant] += score

n_restaurants = 3
epsilon = 0.1
n_days = 120

true_avg_satisfaction = np.array([8, 6, 9])
true_stddev_satisfaction = np.array([1, 2, 1.5])

total_satisfaction_arr = []
for i in range(50):  # Run the simulation 50 times
    epsilon_greedy_restaurant = EpsilonGreedy(n_restaurants, epsilon)
    total_satisfaction = 0

    for _ in range(n_days):
        restaurant = epsilon_greedy_restaurant.choose_restaurant()
        score = np.random.normal(loc=true_avg_satisfaction[restaurant], scale=true_stddev_satisfaction[restaurant])
        epsilon_greedy_restaurant.update(restaurant, score)
        total_satisfaction += score

    print("Total Satisfaction (Epsilon-Greedy):", total_satisfaction)
    total_satisfaction_arr.append(total_satisfaction)

# Calculate average satisfaction
np.mean(total_satisfaction_arr) / n_days, np.std(total_satisfaction_arr) / n_days
```

我用 ε=0.1 模拟了该算法 50 次。我观察到平均满意度分数为 8.49±0.35。可以调整 ε 参数。

### 上置信界

**上置信界**算法也试图平衡探索和利用。它考虑了迄今为止记录的平均满意度分数以及餐厅满意度的不确定性。未被访问足够的餐厅会被更多地探索以减少不确定性，但表现一致的餐厅仍然受到青睐。一旦它足够自信，UCB 算法最终会确定最令人满意的餐厅。

![上置信界。图由作者提供](img/6b3e00787eace03a189a3e15fa62871f.png)

上置信界。图由作者提供

+   UCB 涉及最大化上述方程中的括号内的项。上述置信界方程是从 **Hoeffding 不等式**推导出来的。

+   Hoeffding 不等式提供了一个理论保证，即餐厅的真实满意度位于估计满意度的置信区间内。

+   第一个项是观察到的平均满意度分数，第二个项是置信区间。请注意，分母 `n_i` 是餐厅被访问的次数。如果 `n_i` 较小，第二个项较大。

+   因此，在利用满意度最高的餐厅之前，它给了数据较少的餐厅一个机会。

+   你访问餐厅的频率越低，不确定性越高，算法会给这个餐厅更高的置信分数以鼓励探索。

以下 Python 代码模拟了与 ε-Greedy 算法中相同的满意度分数分布的 UCB 算法。

```py
import numpy as np

class UCB:
    def __init__(self, n_restaurants):
        self.n_restaurants = n_restaurants
        self.visits = np.zeros(n_restaurants)
        self.satisfaction = np.zeros(n_restaurants)
        self.total_trials = 0

    def choose_restaurant(self):
        if self.total_trials < self.n_restaurants:
            return self.total_trials  # First, visit each restaurant at least once

        ucb_values = np.zeros(self.n_restaurants)
        for restaurant in range(self.n_restaurants):
            avg_score = self.satisfaction[restaurant] / (self.visits[restaurant] + 1e-5)
            confidence_bound = np.sqrt(2 * np.log(self.total_trials + 1) / (self.visits[restaurant] + 1e-5))
            ucb_values[restaurant] = avg_score + confidence_bound

        return np.argmax(ucb_values)

    def update(self, restaurant, score):
        self.visits[restaurant] += 1
        self.satisfaction[restaurant] += score
        self.total_trials += 1

n_restaurants = 3
n_days = 120

true_avg_satisfaction = np.array([8, 6, 9])
true_stddev_satisfaction = np.array([1, 2, 1.5])

total_satisfaction_arr = []
for i in range(50):  # Run the simulation 50 times
    ucb_restaurant = UCB(n_restaurants)
    total_satisfaction = 0

    for _ in range(n_days):
        restaurant = ucb_restaurant.choose_restaurant()
        score = np.random.normal(loc=true_avg_satisfaction[restaurant], scale=true_stddev_satisfaction[restaurant])
        ucb_restaurant.update(restaurant, score)
        total_satisfaction += score

    print("Total Satisfaction (UCB):", total_satisfaction)
    total_satisfaction_arr.append(total_satisfaction)

# Calculate average satisfaction
np.mean(total_satisfaction_arr) / n_days, np.std(total_satisfaction_arr) / n_days
```

我模拟了该算法 50 次。我观察到平均满意度分数为 8.84±0.19。

### Thompson Sampling

Thompson Sampling 是另一种广泛用于解决多臂老虎机（MAB）问题的算法。与其他使用固定规则进行探索和利用的方法（如 ε-Greedy 或 UCB）不同，Thompson Sampling 使用概率方法来平衡探索和利用。

+   Thompson Sampling 的核心思想是在可能的满意度分数上维持一个概率分布（通常是 Beta 分布）。

+   每家餐厅都被分配一个先验概率分布，表示你期望有多满意。最初，分布较宽，反映了不确定性。

+   在每次晚餐之前，你从每家餐厅的分布中采样一个潜在的满意度分数，并选择采样分数最高的餐厅。

+   晚餐后，你根据实际体验到的满意度更新餐厅的概率分布。

+   更新后的分布成为下一次晚餐的先验分布。

以下 Python 代码模拟了与ε-Greedy 算法中展示的相同满意度的 Thompson Sampling 算法。

```py
import numpy as np

class ThompsonSampling:
    def __init__(self, n_restaurants):
        self.n_restaurants = n_restaurants
        self.visits = np.zeros(n_restaurants)
        self.satisfaction = np.zeros(n_restaurants)
        self.alpha = np.ones(n_restaurants)  # Beta distribution parameters
        self.beta = np.ones(n_restaurants)

    def choose_restaurant(self):
        sampled_values = np.random.beta(self.alpha, self.beta)
        return np.argmax(sampled_values)

    def update(self, restaurant, score):
        self.visits[restaurant] += 1
        self.satisfaction[restaurant] += score
        # Update the beta distribution based on the satisfaction score
        if score > np.mean(self.satisfaction / (self.visits + 1e-5)):
            self.alpha[restaurant] += 1  # success
        else:
            self.beta[restaurant] += 1  # failure

n_restaurants = 3
n_days = 120

true_avg_satisfaction = np.array([8, 6, 9])
true_stddev_satisfaction = np.array([1, 2, 1.5])

total_satisfaction_arr = []
for i in range(50):  # Run the simulation 50 times
    thompson_sampling_restaurant = ThompsonSampling(n_restaurants)
    total_satisfaction = 0

    for _ in range(n_days):
        restaurant = thompson_sampling_restaurant.choose_restaurant()
        score = np.random.normal(loc=true_avg_satisfaction[restaurant], scale=true_stddev_satisfaction[restaurant])
        thompson_sampling_restaurant.update(restaurant, score)
        total_satisfaction += score

    print("Total Satisfaction (Thompson Sampling):", total_satisfaction)
    total_satisfaction_arr.append(total_satisfaction)

# Calculate average satisfaction
np.mean(total_satisfaction_arr) / n_days, np.std(total_satisfaction_arr) / n_days
```

我模拟了该算法 50 次。我观察到平均满意度评分为 8.5±0.3。

所有三种算法的性能都优于基本策略的等概率探索。请注意，这只是一个简单示例，仅涉及三家餐厅。在实际情况下，您可能在一个城市中有数百家餐厅。

## 应用

+   *在线广告平台和电子商务应用* – 多臂老虎机（MAB）算法可以通过选择显示哪些广告来优化网站广告位置，以最大化点击率（CTR）或转化率。

+   *打车和外卖应用* – MAB 可以帮助实时优化司机分配和路线规划，以最大化效率和最小化等待时间。

我希望您觉得我的文章有启发性。感谢阅读！
