# 使用贝叶斯建模预测欧洲冠军联赛

> 原文：[`towardsdatascience.com/using-bayesian-modeling-to-predict-the-champions-league-8ebb069006ba`](https://towardsdatascience.com/using-bayesian-modeling-to-predict-the-champions-league-8ebb069006ba)

### 体育数据分析

![由 Anders Krøgh Jørgensen 在 Unsplash 提供的图片](img/0870b63adfa26987c50c53b8aac898de.png)

图片由 [Anders Krøgh Jørgensen](https://unsplash.com/@anders_kj1?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

哦，欧洲冠军联赛。可能是无论支持哪个队伍都能吸引最多粉丝的竞赛。这是最好的对抗最好的。表演几乎可以保证……而结果几乎不可能预测。

但这不应该阻止我们尝试。

我前几天在翻看旧的大学评估时，发现了一个启发我写这篇文章的评估，我们将使用贝叶斯推理来创建一个试图预测下一轮欧洲冠军联赛比赛的模型：16 强第一轮（实际上，它可以用于任何轮次的任何比赛）。

目标是通过贝叶斯统计应用于一个我认为既有趣又有趣的实际场景来构建一个模型。

无论你是否了解贝叶斯推理，这篇文章都是为你准备的。即使你已经知道我即将分享的一切，最终的预测至少在你观看第一轮比赛后可以用来祝贺或嘲笑我。

今天我们将讨论以下内容：

+   贝叶斯推理与建模

+   数据

+   构建模型

+   验证模型

+   预测

+   结论，改进和未来步骤

完整的代码在我的 GitHub 页面上，你可以在资源部分找到[1]。

### 贝叶斯推理与建模

> 如果你对此还不太熟悉，你需要一个合适的介绍，包括基本的数学基础，这正是接下来要讨论的内容。如果你想直接进入正题，可以自由跳过这一部分。

根据维基百科，"贝叶斯推理是一种统计推断方法，其中使用贝叶斯定理在更多证据或信息变得可用时更新假设的概率"[2]。

这是正式的定义，但这里有很多信息。我认为最好将这句话分解成不同的部分：

+   "贝叶斯推理是一种统计推断方法" – 统计推断是使用数据分析统计学来通过假设检验和推导估计来推断总体属性的过程。

+   "其中使用贝叶斯定理来更新假设的概率" – 贝叶斯定理[3]描述了基于与事件可能相关的前置知识的事件概率。

+   "随着更多证据或信息变得可用" – 与频率统计学不同，数据（在此处，证据或信息）不是我们唯一考虑的因素，它仅用于更新我们的先验信念。

总结：**贝叶斯推理是基于贝叶斯定理，通过使用我们拥有的先验知识（作为一个分布）和数据来推断某个总体的属性，从而得到最终分布的过程。**

许多概念，还有很多缺失，但今天我不会深入探讨。然而，我们不能忽视贝叶斯定理公式，因为它是整个过程的核心：

![贝叶斯定理 - 作者生成图片](img/211f060f39ae7990fb6fdd30a65324c2.png)

贝叶斯定理 – 作者生成图片

公式本身非常简单，你很可能之前已经见过。如果没有，只需记住 P(A|B)读作在事件“B”发生的情况下事件“A”发生的概率。

例如，我们可以将 P(rain|clouds)读作在天空中有云的情况下下雨的概率。

继续以例子为例，其中 A 是“雨”，B 是“云”，公式将是：

![使用雨/云示例的贝叶斯定理 - 作者图片](img/5192fbc57a6e08bb2144930b7fd0c4ea.png)

使用雨/云示例的贝叶斯定理 – 作者图片

使用这个公式，我们可以计算在天空多云的情况下下雨的概率。为此，我们需要知道下雨时天空多云的概率（*P(clouds|rain)*），在那个特定时刻下雨的概率（*P(rain)*），以及看到天空中有云的概率（*P(clouds)*）。

但这个方程也可以用后验、似然、先验和证据来表示：

+   后验：P(rain | clouds) – 是我们试图推断的内容。

+   概率：P(clouds | rain) – 是在假设数据来自特定场景（下雨）的情况下，观察到的数据（天空中的云）的概率。

+   先验：P(rain) – 我们对感兴趣事件的先前信息。

+   证据：P(clouds) – 这是数据本身。

![以其他方式表述的贝叶斯定理 - 作者图片](img/3fb0613b9b984d3987269eed97b317e4.png)

以其他方式表述的贝叶斯定理 – 作者图片

证据本身仅用于归一化密度并使其成为一个有效的概率，但它只是一个常数。因此，有时会省略它，因为我们通常只对后验分布感兴趣，而不是密度概率。我们最终会看到的公式是

![比例形式的贝叶斯定理 - 作者图片](img/f53caa2a05aeb0397cc0b71df48647c6.png)

比例形式的贝叶斯定理 – 作者图片

这意味着后验分布与似然乘以先验成正比。

**建模**，本身，指的是寻找控制任何真实过程行为的统计模型的过程。

### 数据

我们已经成功通过了数学难关，现在是时候深入实际案例和数据了。我们试图预测一场特定比赛的胜者，因此我们将**θ定义为我们的假设**。我们知道它是一个数字，可以是 1（团队获胜）或 0（团队未获胜）。

因此，我们可以假设θ遵循**伯努利分布**[4]。我们不知道“p”参数，我们将尝试使用贝叶斯定理来推断它。

注意，θ不是线性的。实际上，它来自指数族，当这种情况发生时，我们说我们正在处理一个广义线性模型（GLM）。在我们的案例中，我们的变量遵循伯努利分布，我们将介绍**逻辑回归**。

逻辑回归是一个模型，其中某个变量只能是 0 或 1，意味着成功或失败，其中“p”是成功概率。所以

![我们的变量分布 - 作者图片](img/1402b23614aab2ed86cc65787b63acc7.png)

我们的变量分布 - 作者图片

其中 i = 1，…，n 代表我们所有的比赛乘以 2。

由于分布不是线性的，我们需要一个**连接函数**来提供线性预测器和分布函数均值之间的关系。它取决于我们处理的分布，但我们的案例中的连接函数是对数几率：

![我们的伯努利变量的连接函数 - 作者图片](img/1de215e06262c23f79762d79b584b40e.png)

我们的伯努利变量的连接函数 - 作者图片

我们现在可以为这个对数几率函数提供一个线性形状：

![模型化的 p - 作者图片](img/ff39ba598ceec08780619afe7b78ac58.png)

模型化的 p - 作者图片

这些“x”是我们将要使用的数据。因此，伯努利变量现在变成了一种线性变量，这很神奇。

我们今天的模型将基于简洁性的前提。我们将使用的数据将仅包括三个参数：球队进球数、是否主场作战以及球员的平均评分。

保持简洁，我们只会使用团队的数据来预测其获胜的机会，而不关心对手。你将在下一节中看到原因。

难处在于我们只将使用当前欧洲冠军联赛赛季（2023–24）的组阶段数据 - 从小组赛阶段。如今获取开源足球数据可能很棘手，因此我们将只使用非常有限的一组比赛来构建我们的模型，并用马尔可夫链蒙特卡洛（MCMC）近似来弥补这一点。

> 讨论 MCMC 是什么超出了本文的范围。但我会将一个链接放在资源部分，指向一篇文章，它非常详细地解释了它，名为“概率马尔可夫链蒙特卡洛的温和介绍”[5]。

### 构建模型

介绍和理论评论已经足够了。让我们直接进入代码。

我有两个选择：Python 或 R。我选择了后者，因为我特别喜欢我们即将进行的任务中使用的 **rjags** 库。然而，您也可以轻松地使用 Python 来完成同样的工作，无论是从头开始还是使用您喜欢的任何其他库。

JAGS[6] 来自 Just Another Gibbs Sampler，它是一个用于使用 MCMC 从贝叶斯层次模型进行模拟的程序。非常适合我们的场景。

我们首先要做的是构建模型：

```py
modelString = "
model{
   # Likelihood
   for(i in 1:n){
       y[i] ~ dbern(pi[i])
       logit(pi[i]) <- beta[1] + beta[2]*goals[i] + beta[3]*is_home[i] + 
                       beta[4]*avg_rating[i]
   }

   # Prior distributions
   for (j in 1:4) {
       beta[j] ~ dnorm(0.0, 0.0001)
   }
}"
writeLines( modelString , con="cl_model.txt" )
```

在模型中，我们将其存储为字符串然后存入 TXT 文件，我们定义的是似然函数和先验分布：

+   **似然函数**：在一个遍历所有数据行的 for 循环中（192 行，来自 96 场比赛乘以每场比赛的 2 个队伍），将伯努利分布分配给该样本的预测变量。然后我们计算 logit 函数，如您所回忆的那样，是一个使用我们用来预测的三个统计量的线性方程。

+   **先验分布**：我们对线性参数一无所知，所以我们只是让它们遵循标准差为 100、均值为 0 的正态分布。

我们接下来要做的是使用正态分布初始化 beta 值：

```py
init_values <- function(){
  list(beta = rnorm(4, 0, 3))
}
init_values()
```

![初始化的 beta 值 - 作者图片](img/c286ae84ae3ae14af26028d1307efc8f.png)

初始化的 beta 值 – 作者图片

是时候导入数据了。如果您之前读过我的文章，您知道我是 [DuckDB 的粉丝](https://towardsdatascience.com/forget-about-sqlite-use-duckdb-instead-and-thank-me-later-df76ee9bb777)[7]，并且我所有的数据都存储在那里。由于 SQL 查询本身并不相关——只有我们提取的数据——我将省略此步骤，并直接展示数据：

![前 10 行数据 - 作者截图](img/a3034dd114496b9bb39cdc37e2a8e66f.png)

前 10 行数据 – 作者截图

我们看到的是每个队伍和比赛的每一行，包括每个队伍的统计数据以及他们是否获胜。为了简单起见，avg_rating 特征被四舍五入。

要创建 JAGS 模型，我们需要提供数据。不仅包括用于预测的协变量，还包括我们在模型中使用的变量，如结果列 *y* 或静态观测数 *n*。为此，我们只需创建一个如下所示的值列表：

```py
jags_data <- list(y = data$win,
                  goals = data$goals,
                  is_home = data$is_home,
                  avg_rating = data$avg_rating,
                  n = nrow(data))
```

我们已经定义了模型，准备了初始化值的函数（并执行了它），并且我们已经有适当格式的数据。现在是时候运行模型并找到合适的 beta 值了。

JAGS 使用不同的 MCMC 采样器来近似后验分布，并自动选择合适的采样器，但它需要一个先验“适应”期。我们就是这样做的：

```py
jagsModel <- jags.model(file = "cl_model.txt",
                        data = jags_data,
                        inits = init_values,
                        n.chains = 3,
                        n.adapt = 1000)
```

这个 jags.model 函数需要模型文件、我们刚刚准备的数据以及初始化值的函数。然后，我们将马尔可夫链的数量设置为 3，并将适应的迭代次数设置为 1000。

然后它显示了一些与模型及其节点相关的信息，但我们不需要对它做任何事情。

为了确保收敛，我们将应用所谓的“burn-in”，这仅仅是一种说法，即我们丢弃一定数量的迭代，我们不知道这些迭代是否落在后验区域内。这就像运行下一个函数一样简单：

```py
update(jagsModel, n.iter=10000)
```

最后，我们通过告诉 JAGS 生成 MCMC 样本（这些样本将被用来生成后验分布）来进行推断。为此，我们使用*coda.samples()*如下：

```py
samples <- coda.samples(jagsModel,
                        variable.names = c("beta"),
                        n.iter = 10000,
                        thin = 10)
```

我们基本上使用模型作为第一个参数，然后指定我们想要记录值的参数（beta），并设置每个链的步数为 10,000。

最后一个参数，*thin*，在这里至关重要。因为我们正在处理马尔可夫链，我们期望有自相关的样本。因此，通常我们会使用稀疏化，只保留每 X 次迭代中的 1 个样本作为我们的最终样本。在这种情况下，我使用 X=10。

现在运行代码，让它产生样本。

### 验证模型

我们几乎完成了！

我们已经得到了我们的样本。现在让我们检查一切是否正常。为此，我们将检查链。你还记得我们决定使用 3 而不是 1 吗？这只是为了纯粹的比较目的。

我们将使用由 Kruschke，J. K.（2015）创建的 R 模块，名为 DBDA2E-utilities.R[8]。从它开始，我们将首先利用*diagMCMC()*函数，通过将样本作为第一个参数传递，然后是参数名称作为第二个参数。例如，我们将尝试第二个（beta[2]）：

```py
diagMCMC(codaObject = samples, parName = "beta[2]")
```

![链检查 - 作者截图](img/873a40d793515b6b263aab4b9d7a577b.png)

链检查 – 作者截图

这是我们在每个图中看到的内容：

+   左上角：追踪图以查看链是否收敛且没有孤立的链。

+   左下角：我们看到 Gelman-Rubin 统计量如何随着每次迭代而演变。如果你不习惯它，只需记住我们希望它尽可能接近 1。

+   右上角：这里显示了自相关，因为我们希望尽可能少地有自相关，我们希望看到线条尽可能多地向下走。

+   右下角：密度图以查看三个链是否很好地叠加。

我们现在有信心认为我们的链看起来很好。让我们看看实际的后验分布，好吗？

从我们刚刚使用的相同文件模块中，我们现在将利用*plotPost()*函数：

```py
plotPost( samples[,"beta[2]"])
```

![](img/710d17d21a2c8a6262847362d503eb52.png)![plotPost() 输出 - 作者截图](img/102fb4feea34d7c062092025f4b24e38.png)

plotPost() 输出 – 作者截图

目前看来，一切看起来相当正常。我们准备好开始预测了。

### 预测

假设我们想要预测那不勒斯对巴塞罗那。为了计算每个队伍获胜概率的分布，我们需要提前知道比赛的预测进球数和预测的平均球员评分。在比赛开始之前，我们无法知道这些，但我们可以使用两种策略：

1.  建立不同的模型来预测这些变量（例如神经网络）。

1.  使用这些统计数据中的最后 X 场比赛的平均值。

今天，我们将选择第二个，并使用 5 场比赛的平均值来预测获胜概率分布。这增加了我们预测的价值，因为它考虑了球队的当前状态。

这是我们现在将要使用的数据框，它现在包含所有比赛的资料，而不仅仅是冠军联赛：

![平均数据的随机样本 - 作者截图](img/3e8720d366d4556bbf8e4128794ab34c.png)

平均数据的随机样本 – 作者截图

由于我们的模型是按球队预测的，因此我们需要进行两次预测，并将两个直方图重叠在一个单独的图表上。让我们从一个真实例子开始：RB 莱比锡对阵皇家马德里。

> 我在 2 月 15 日完成了这篇帖子，而这场比赛是在两天前刚刚进行的，所以用它作为例子来看看预测是否准确是很好的。为了清楚起见：这些预测没有使用昨天的比赛数据。

我们需要从这个数据框中筛选数据，并得到每支球队的：

```py
# Home team data
home_team = 'RBL'
home_pred_home <- 1
goals_pred_home <- avg_data[avg_data$team == home_team, 'goals_avg']
avg_rating_pred_home <- avg_data[avg_data$team == home_team, 'rating_avg']

# Away team data
away_team = 'Real Madrid'
home_pred_away <- 0 
goals_pred_away <- avg_data[avg_data$team == away_team, 'goals_avg']
avg_rating_pred_away <- avg_data[avg_data$team == away_team, 'rating_avg']
```

现在我们已经为每个变量得到了有效值，我们需要运行预测。回想一下，logit 函数使我们能够将这个问题转化为一个线性问题，我们通过 JAGS 找到了系数。现在是时候使用这些系数和平均值来获取线性预测值了：

```py
predictor_pred_home <- samples[[1]][,1] +
  samples[[1]][,2]*goals_pred_home +
  samples[[1]][,3]*home_pred_home  +
  samples[[1]][,4]*avg_rating_pred_home

predictor_pred_away <- samples[[1]][,1] +
  samples[[1]][,2]*goals_pred_away +
  samples[[1]][,3]*home_pred_away  +
  samples[[1]][,4]*avg_rating_pred_away
```

最后，我们计算 logit 函数的逆函数，以找到最终的π估计值：

```py
pi_pred_home <- as.numeric(exp(predictor_pred_home)/(1+exp(predictor_pred_home)))
pi_pred_away <- as.numeric(exp(predictor_pred_away)/(1+exp(predictor_pred_away)))
```

为了充分理解这些预测的价值，我们现在将它们绘制成直方图：

```py
preds <- data.frame(pi_pred_home, pi_pred_away)
names(preds) <- c(home_team, away_team)

ggplot(preds) +
  geom_histogram(aes(x = pi_pred_home, y = ..density.., 
                     color = home_team, fill=home_team),
                 bins = 30, alpha=0.5) +
  geom_histogram(aes(x = pi_pred_away, y = ..density..,     
                     color = away_team, fill=away_team),
                 bins = 30, alpha=0.5) +
  theme_light() +
  xlim(c(0,1)) +
  xlab(expression(pi)) +
  theme(axis.text = element_text(size=15),
        axis.title = element_text(size=16))
```

结果如下：

![莱比锡对阵马德里预测 - 作者截图](img/3a780d6dab9c0a6540ccc6a3ad41b84c.png)

莱比锡对阵马德里预测 – 作者截图

我们如何解释这个结果？最直接的方法是使用两队预测的中位数，并相对比较它们：

+   对于 RB 莱比锡，中位数是 37.07%。

+   对于皇家马德里，中位数是 58.84%。

从这些数字中，我们可以得出结论，两队最近都表现得相当不错，但马德里似乎更好，尽管差距不大。所以模型倾向于马德里，但确定性不高。

**考虑到昨天比赛以 0-1 结束，我们可以非常自豪地说我们的模型非常出色。**

哥本哈根对阵曼城（1-3）、拉齐奥对阵拜仁（0-1）和巴黎圣日耳曼对阵皇家社会（2-0）的比赛已经进行，我们可以用这些比赛来评估我们模型的准确性：

![已进行的比赛预测 - 作者截图](img/46a0b272ed7e9cc84f2cf7f2f42bde09.png)

已进行的比赛预测 – 作者截图

**这令人印象深刻**。该模型不仅以 100%的准确率预测了这些比赛，而且还能够预测拉齐奥对拜仁的更高获胜概率，即使拉齐奥是弱队，赔率也明显对他们不利。

几乎每个人都会把拜仁作为热门球队下注，甚至包括我自己，但模型没有，最终拉齐奥以 1-0 获胜。

到目前为止，4/4 场比赛预测正确。那么，让我们预测下周即将进行的剩余 4 场比赛！

![下周的预测 - 作者截图](img/e1ed431dfc6db122e4fa0fc8b6af8035.png)

下周的预测 – 作者截图

这些看起来又合理了：

+   **国际米兰对马德里竞技**：国际米兰是明显的热门（我个人对此并不那么确定）。

+   **PSV 对多特蒙德**：没有明显的热门，但多特蒙德似乎状态更好，其获胜机会似乎更高……但平局并不意外。

+   **波尔图对阿森纳**：毫无疑问，阿森纳是模型的最爱。我们看到阿森纳的分布很瘦长，这意味着对预测的信心更高，而波尔图的分布很宽，这意味着模型对其预测并不那么确定，真实的价值在于 25%和葡萄牙球队 70%的获胜机会。

+   **那不勒斯对巴塞罗那**：与上述情况类似，模型看不到那不勒斯赢得比赛，而面对巴塞罗那时，它无法自信地判断其获胜的可能性，介于 50%和 80%之间（作为巴塞罗那的球迷，我认为这太高了）

现在，我们只需等待，享受比赛，然后回来看看我们的贝叶斯模型预测对了多少！

### 结论、未来步骤和改进

我们在这里构建的相当简单……然而，我们可以说预测是合理的。更重要的是，鉴于它已经对所有已进行的比赛进行了准确预测，能够预测到一支弱队的胜利。

然而，这个模型过于简单，无法期望它能做出出色的预测。例如，那不勒斯对巴塞罗那的预测倾向于巴塞罗那，因为模型没有考虑到进球数，而这支球队本赛季的主要缺陷就是进球数。

正因如此，我想在最后的部分提出一些建议，以对模型进行一些潜在的改进，使其成为一流的模型：

+   **扩展特征集**：应进行适当的功能分析，以评估我们遗漏的哪些特征将是我们模型的良好参数。例如：胜率、控球率、射门次数、铲球次数、xG...

+   **包含对手数据**：当前模型仅根据球队的统计数据预测球队的获胜分布，而没有考虑到他们面对的对手。如果我们添加了另一支球队的信息，模型将更加完整。

+   **使用更多数据**：即使我们使用了 MCMC，另一种解决方案是使用更多过去欧洲冠军联赛赛季的数据来创建模型，并使其（潜在地）更加稳健。

+   **创建一个机器学习模型来预测球队的属性**，而不是使用简单的平均值。

还可以添加许多其他内容到这个列表中。请随意在自己的模型上实现这些改进！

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

[1] Pol Marín (2024). 欧洲冠军联赛的贝叶斯推理。[`github.com/polmarin/bayesian_inference_champions_league`](https://github.com/polmarin/bayesian_inference_champions_league)

[2] 维基百科贡献者. (2024 年 1 月 31 日). 贝叶斯推理. 在 *维基百科，自由的百科全书*. [`en.wikipedia.org/w/index.php?title=Bayesian_inference&oldid=1201216717`](https://en.wikipedia.org/w/index.php?title=Bayesian_inference&oldid=1201216717)

[3] 维基百科贡献者. (2024 年 1 月 12 日). 贝叶斯定理. 在 *维基百科，自由的百科全书*. [`en.wikipedia.org/w/index.php?title=Bayes%27_theorem&oldid=1195202672`](https://en.wikipedia.org/w/index.php?title=Bayes%27_theorem&oldid=1195202672)

[4] 维基百科贡献者. (2024 年 1 月 25 日). 伯努利分布. 在 *维基百科，自由的百科全书*. [`en.wikipedia.org/w/index.php?title=Bernoulli_distribution&oldid=1199096378`](https://en.wikipedia.org/w/index.php?title=Bernoulli_distribution&oldid=1199096378)

[5] Jason Brownlee (2019 年 9 月 25 日). 概率中马尔可夫链蒙特卡洛的温和介绍. 在 Machine Learning Mastery. [`machinelearningmastery.com/markov-chain-monte-carlo-for-probability/`](https://machinelearningmastery.com/markov-chain-monte-carlo-for-probability/)

[6] JAGS – 另一个吉布斯采样器. [`mcmc-jags.sourceforge.io/`](https://mcmc-jags.sourceforge.io/)

[7] Pol Marín (2023 年 3 月 16 日). 忘记 SQLite，改用 DuckDB – 以后会感谢我的. 在 Medium. [`towardsdatascience.com/forget-about-sqlite-use-duckdb-instead-and-thank-me-later-df76ee9bb777`](https://towardsdatascience.com/forget-about-sqlite-use-duckdb-instead-and-thank-me-later-df76ee9bb777)

[8] Kruschke J. K. (2015). GitHub –[`github.com/kyusque/DBDA2E-utilities/`](https://github.com/kyusque/DBDA2E-utilities/)
