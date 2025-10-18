# 建模加泰罗尼亚语的灭绝

> ![由 Unsplash 提供的照片](https://unsplash.com?utm_source=medium&utm_medium=referral)

![由 Brett Jordan 在 Unsplash 上的照片](img/60a7d98b5c7d78bbc463b21edde4d0a2.png)

![由 Brett Jordan 在 Unsplash 上的照片](https://unsplash.com/@brett_jordan?utm_source=medium&utm_medium=referral)

我们能预测一种语言的灭绝吗？这听起来并不容易，确实如此，但它不应该阻止我们尝试对其进行建模。

要让加泰罗尼亚语消失，所有讲加泰罗尼亚语的人都必须停止使用它（当然）。换句话说，我们需要讲加泰罗尼亚语的人转向另一种语言（让我们假设是西班牙语）。

因此，在这篇帖子中，我将分享那篇论文的见解，将其翻译成（希望）简单易读的形式，并将其应用于实际案例，以便我们可以看到数据科学和数学建模的实际应用。

### 引言

我自己是加泰罗尼亚人，对于那些不知道的人来说，加泰罗尼亚语在加泰罗尼亚、瓦伦西亚社区和巴利阿里群岛（西班牙）是官方语言之一，与西班牙语并列。它也是安道尔（位于法国南部）和阿尔盖罗（意大利）的官方语言。

我们经常在当地电视或媒体上看到加泰罗尼亚语面临灭绝的风险。仅关注加泰罗尼亚，我们就可以很容易地深入了解这个案例，因为政府通过所谓的“人口语言使用调查”（Enquesta d’usos lingüistics de la població）来关注语言的使用情况[2]。

这是我们现在要检查的内容。

![2018 年按母语划分的调查人口 - 来自 GenCat（开源）](img/938a778dd320f09c4547014ada663b26.png)

我最近对这个话题很感兴趣，并开始回顾一些现有的文献。我遇到了一篇[1]我很喜欢，并想分享。

前三列与加泰罗尼亚语（蓝色）、西班牙语（红色）以及加泰罗尼亚语和西班牙语（绿色）相关。虽然两种语言都是官方语言，但我们看到西班牙语在加泰罗尼亚语之上突出。

这让我想：如果这是一个只有一种语言能存活的竞赛，那么显然西班牙语将是赢家。但是，加泰罗尼亚语消失需要多少时间呢？

原文：[`towardsdatascience.com/modeling-the-extinction-of-the-catalan-language-01eda1527f5d`](https://towardsdatascience.com/modeling-the-extinction-of-the-catalan-language-01eda1527f5d)

> 声明：我并不主张加泰罗尼亚语的灭绝，恰恰相反。我关心的是其使用的减少，并且我喜欢使用它。这篇帖子也是为了分享这种美丽语言的存在，并促进其使用和学习。

### 让我们谈谈数学

让我们选择 2018 年，分析调查人口的母语比例（14 岁以上的人）：

我们将定义 \( P_{yx}(x, s) \) 为个人从语言 Y（加泰罗尼亚语）转换为 X（西班牙语）的概率，其中 \( x \) 是 X – 西班牙语 – 使用者的比例，而 \( s \) 是 X 的相对地位（介于 0 和 1 之间）。如果我们想模拟语言变化，这里有一个提出的方程：

![语言变化模型 - 图像由作者提供](img/fe07745834c07d520845f56d51567049.png)

语言变化模型 – 图像由作者提供

我们所做的是将加泰罗尼亚语使用者的比例乘以加泰罗尼亚语使用者过渡到西班牙语的概率，然后减去将西班牙语使用者的比例乘以西班牙语使用者过渡到加泰罗尼亚语的概率的结果。

为了使数学简单，我们将假设竞争只在这两种语言之间进行。那么，加泰罗尼亚语使用者的比例是 ***\( y = 1 - x \)***。由于这种对称性，我们可以定义以下：***\( P_{xy}(x, s) = P_{yx}(1 - x, 1 - s) \)***。

此外，我们可以假设没有说话者的语言（\( x = 0 \)）或零语言地位（\( s = 0 \)）使得过渡的概率等于 0。我们可以将方程重新定义为：

![基于 \( P_{yx} \) 的语言变化模型 - 图像由作者提供](img/97c190b81d30bb397a1b7de337cba255.png)

基于 \( P_{yx} \) 的语言变化模型 – 图像由作者提供

好的，不错。但过渡概率函数看起来像什么？它可能具有多种形状和形式，但作者选择的是

![过渡函数 - 图像由作者提供](img/4552c52ca4b55f027ffdb6f09e9ad7d2.png)

过渡函数 – 图像由作者提供

让我们剖析这个函数，重点关注 \( P_{yx}(x, s) \) 的表示。首先，\( c \) 是一个常数缩放因子，而 \( a \) 是一个指数，它修改了 \( x \)（西班牙语）使用者比例的影响。

\( a \) 的值将决定函数的行为：

+   如果 \( a = 1 \)，它将是线性函数。

+   如果 \( a > 1 \)，那么它将是凸函数（意味着随着 \( x \) 的增加，过渡概率增加得更快）。

+   如果 \( 0 < a < 1 \)，那么函数将遵循凹性行为（意味着随着 \( x \) 的增加，过渡概率增加得更慢）。

+   如果 \( a = 0 \)，函数不依赖于 \( x \)（非常不可能）。

这个函数被选择是因为它真正有潜力模拟语言转变，其中个人采用新语言（并放弃另一种语言）的可能性取决于该语言已经多么普遍以及该语言的地位。因此，地位越高，人们改变到语言 X 的概率就越高。

此外，如果我们想的话，我们可以将此类函数应用于经济学中模型市场过渡，例如，其中 \( x \) 可以代表市场份额，而 \( s \) 可以是一个经济激励，例如，产品的广告量。

回到我们的案例，现在的问题在于计算参数*c, s, a*和*x(0)*。嗯，这不是我们的问题，这是研究人员的问题……直到他们获得了数据，通过最小绝对值回归[3]有效地估计这些参数。

收集并使用了秘鲁 42 个地区、苏格兰、威尔士、玻利维亚、爱尔兰和阿尔萨斯-洛林地区濒危语言讲者的数据，以拟合该模型。

他们意外地发现，指数 a 在文化间大致保持恒定，a = 1.31 ± 0.25。

显然，从所有这些估计中，最重要的参数是地位(*s*)，因为它可以作为衡量给定语言威胁的有用指标。

例如，他们发现，在秘鲁的胡安卡韦哈，仍然有许多人讲克丘亚语，但其低地位正在推动快速转向西班牙语。

不幸的是，我们目前没有足够的数据可用来进行数学计算，并为我们加泰罗尼亚语案例得到一个清晰的函数。然而，我们可以尝试使用 Daniel M. Abrams 和 Steven H. Strogatz 已经分享的工作来模拟它。

因此，如果我们假设：

+   a = 1.31 – 他们发现的平均值

+   x(0)=0.466— 西班牙语讲者的实际比例（仅关注母语，因为从讲者的角度来看，大约 99%的人都说它）

+   s= 0.40— 类似于加泰罗尼亚语（假设加泰罗尼亚的加泰罗尼亚语地位与威尔士的威尔士语或苏格兰盖尔语在苏格兰的地位相似）的估计地位。

+   c = 1 – 单位常数（为了简单起见）。

我们将使用概率函数解出方程 1，得到：

![最终方程式 - 作者图片](img/3f2721846e7461cf4115dcdaeb120984.png)

最终方程式 – 作者图片

这几乎是我们语言过渡模型的最终形式……但我们应该解这个微分方程，并给它添加一个时间维度。为此，我们将求助于 Python。

### 是时候编写代码了

我们将只使用三个模块：numpy、scipy 和 matplotlib。所以如果你想使用这段代码，请确保你已经安装了它们。现在，让我们先导入它们：

```py
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
```

下一步是定义将负责计算从加泰罗尼亚语到西班牙语人口随时间变化的微分方程：

```py
def language_change_model(t, x, c, a, s):
    return c * (x**a * s - x**(a+1) * s + x * (1-x)**a * (1-s))
```

我们也将定义我们的参数，就像我们之前做的那样，并添加时间跨度：

```py
c = 1.0  # unit constant
a = 1.31  # mean value
s = 0.4  # estimated Catalan's status
x0 = 0.466  # ratio of X (Spanish) mother-tonguers in Catalonia as of now

t_span = (1, 10) # 10-period window
t_eval = np.linspace(t_span[0], t_span[1], 100)
```

到目前为止非常简单。但现在是时候进行数学计算了，我们将使用 scipy 包中的`solve_ivp`函数[4]，它对给定初始值的常微分方程组进行数值积分。

我们必须选择我们的积分方法，我们将使用默认方法：五阶显式 Runge-Kutta 方法[5]。

```py
sol = solve_ivp(language_change_model, t_span, [x0], args=(c, a, s), t_eval=t_eval, method='RK45')
```

最后一步是绘制我们的解决方案：

```py
# Plot the solution
plt.plot(sol.t, sol.y[0], label=f'c={c}, a={a}, s={s}, x0={x0}')
plt.xlabel('Time')
plt.ylabel('Proportion of people speaking Spanish')
plt.legend()
plt.title('Language Change Model Over Time')
plt.show()
```

如果你想自己尝试，使用不同的参数、时间框架或方法，以下是完整的代码：

```py
import numpy as np
from scipy.integrate import solve_ivp
import matplotlib.pyplot as plt
import time

# Define the differential equation
def language_change_model(t, x, c, a, s):
    return c * (x**a * s - x**(a+1) * s + x * (1-x)**a * (1-s))

# Parameters
c = 1.0  # example value
a = 1.31  # example value
s = 0.4  # example value
x0 = 0.466  # initial condition

# Time span for the solution
t_span = (1, 10) # 10-period window
t_eval = np.linspace(t_span[0], t_span[1], 100)

# Solve the differential equation
sol = solve_ivp(language_change_model, t_span, [x0], args=(c, a, s), t_eval=t_eval, method='RK45')

# Plot the solution
plt.plot(sol.t, sol.y[0], label=f'c={c}, a={a}, s={s}, x0={x0}')
plt.xlabel('Time')
plt.ylabel('Proportion of people speaking Spanish')
plt.legend()
plt.title('Language Change Model Over Time')
plt.show()
```

想要看结果吗？

![使用西班牙语作为母语随时间变化的加泰罗尼亚人口 - 作者图片](img/6538ffa66f76c77110a66188062ab50b.png)

随时间推移使用西班牙语作为母语的加泰罗尼亚人口 – 图像由作者提供

时间轴以整数表示，而不是年份，因为母语是在出生或婴儿期确立的，并且它们会从一代传到下一代，而不是在一个人的一生中改变。

### 结论

如果我们假设数据是正确的，那么我们可以假设西班牙语将在大约 10 代后接管所有加泰罗尼亚语使用者——甚至可能更少。

但让我们不要绝望，我的加泰罗尼亚同胞们。这个模型并不稳定。

### 我们模型的缺陷

这个模型存在几个缺陷，这就是为什么我没有在结论阶段花费太多时间。

首先，一个基本前提是，一种语言与另一种语言竞争。虽然这个竞争前提可能在某个地方是有意义的，但加泰罗尼亚人是双语者：两种语言共存。

是的，几乎总是只有一种母语——正如我们所见，只有极少数的加泰罗尼亚人将西班牙语和加泰罗尼亚语作为他们的初始语言——但这并不意味着另一种语言会消失。

实际上，这种情况在世界各地都在发生。英语几乎遍布地球上的每一个国家，但它并没有取代当地语言……只是成为他们人口的一个额外资产。

这个模型的另一个问题是它基于 20 年前进行的研究。是的，数学是正确的，但可能还有更先进和现代的文献可以参考，并希望构建一个更稳定的版本。

此外，我们使用了估计数据：我们不知道真实的 *a*，*s* 和 *c* 参数。

但不要让这些事实降低这个话题或结果的相关性。像许多其他少数民族语言一样，加泰罗尼亚语随着时间的推移变得越来越少被使用。也许不会像我们预测的那样在 8 代后消失，但它们可能在某个时刻消失。

除非我们做些什么……我还涉及到政治家和政府，他们应该设计策略来提高其使用率，增加其讲者的数量，并克服灭绝的危险。

我们都应该努力使用尽可能多的语言，而不是相反。

```py
Thanks for reading the post! 

I really hope you enjoyed it and found it insightful. There's a lot more to 
come, especially more machine learning-based posts I'm preparing.

Follow me and subscribe to my mail list for more 
content like this one, it helps a lot!

@polmarin
```

* * *

### 资源

[1] Abrams, D., Strogatz, S. 模拟语言消亡的动态。*自然* **424**, 900 (2003)。[`doi.org/10.1038/424900a`](https://doi.org/10.1038/424900a)

[2] 加泰罗尼亚人口语言使用调查。GenCat. [`llengua.gencat.cat/ca/serveis/dades_i_estudis/poblacio/Enquesta-EULP/`](https://llengua.gencat.cat/ca/serveis/dades_i_estudis/poblacio/Enquesta-EULP/)

[3] 维基百科编辑者。 (2023, 11 月 29 日)。最小绝对偏差。在 *维基百科，自由百科全书*。于 2024 年 6 月 28 日 07:05 获取，来自 [`en.wikipedia.org/w/index.php?title=Least_absolute_deviations&oldid=1187408818`](https://en.wikipedia.org/w/index.php?title=Least_absolute_deviations&oldid=1187408818)

[4] solve_ivp – SciPy. [solve_ivp – SciPy v1.14.0 手册](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html)

[5] J. R. Dormand, P. J. Prince, "一种嵌入式的 Runge-Kutta 公式族", 计算与应用数学杂志, 第 6 卷, 第 1 期, 第 19–26 页, 1980 年.
