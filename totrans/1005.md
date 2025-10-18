# 模拟数据，真实学习：第一部分

> 原文：[`towardsdatascience.com/simulated-data-real-learnings-part-1-dccb52667e32`](https://towardsdatascience.com/simulated-data-real-learnings-part-1-dccb52667e32)

![模拟数据上模型估计系数的分布 - 图片由作者提供](img/d9698c9db6e5030728c0240349c2a86b.png)

模拟数据上模型估计系数的分布——图片由作者提供

模拟是数据科学工具箱中的一个强大工具。这是关于模拟在数据科学和机器学习中如何有用的多部分系列的第一部分。在这篇文章中，我们将介绍如何使用模拟来测试机器学习方法。

具体来说，我们将探讨以下三种使用模拟的方法：

1.  测试机器学习方法

1.  比较不同机器学习模型的性能

1.  评估模型在各种情况下的行为

在深入探讨数据模拟的特定应用之前，让我们定义模拟。

* * *

**什么是数据模拟？**

数据模拟的定义相当简单——它是指创建模仿现实世界数据特性的虚构数据。

我们何时想要模拟数据？

+   当我们想要得到那些在现实世界中不可观察的问题的“答案”时——即使用现实世界的数据，我们只能推断 X 和 y 之间的关系；但使用模拟数据，我们则是*创建*X 和 y 之间的关系——有了这个“答案”，我们可以测试我们的机器学习和分析方法，看看它们是否发现了我们模拟的关系

+   当我们没有真实数据或数据非常有限时

+   当我们想要模拟从未发生过的东西时

模拟数据通常是通过一定程度的随机性来创建的。我们通常会从基于观察数据或领域知识的概率分布中抽取随机性。例如，如果我们想模拟橙树的产量，我们可以从橙树产量的分布中随机抽取。我们可以通过观察（如果我们有大量橙树产量的数据集）或从代表橙树产量的统计分布中抽取来创建概率分布——例如，橙树产量呈正态分布，平均值为 150 磅，标准差为 24 磅（我完全是胡说的，别查证我！）。

需要注意的是，为了使我们的数据模拟有用，我们总是必须对一些假设感到舒适。具体的假设会因案例而异 – 但假设的主题将是我们的模拟代表了我们在“现实世界”中可能会看到的情况。在橙树示例中，如果我们使用历史数据集来创建我们的模拟，我们需要假设我们使用的数据集符合我们对 *我们* 的橙树的期望。我们需要检查它们是否是相同的树种，在相似条件下生长等。

在理解了数据模拟的概念之后，我们将深入探讨三个模拟用例。

* * *

### **测试机器学习方法**

通常情况下，当我们使用机器学习时，我们是在询问一个我们不知道答案的问题。例如，我们的输入数据 *X* 与目标变量 *y* 之间有什么关系？我们的机器学习技术试图回答这个问题。但是，如果我们想检查我们的机器学习技术是否找到了正确的答案呢？我们不能用 *真实* 数据来做，因为我们没有答案。一种检查机器学习过程有效性的方法是通过使用模拟数据来“测试”技术。

我们可以通过创建我们希望技术找到的关系来检查机器学习技术。现在，我们不再依赖机器学习技术来告诉我们 *X* 和 *y* 之间的关系 – 我们知道这个关系，因为我们创建了它！我们专注于机器学习模型找到的内容，以验证它是否找到了我们已知是正确的那个关系。

作为学习练习，让我们为线性回归做这个。下面是我们将要模拟的“答案”。我们将通过创建三个随机变量和一些噪声来实现这一点。然后，我们将随机变量和噪声的线性组合创建一个模拟的目标变量 (*sim y*)。一旦我们有了模拟数据，我们将通过线性回归来查看线性模型是否能够捕捉到我们创建的关系。

![模拟线性方程 – 图像由作者提供](img/cff4e7712a25633392c35f7655cf8984.png)

模拟线性方程 – 图像由作者提供

下面是运行简单练习的代码：

```py
import numpy as np
import pandas as pd
from sklearn.linear_model import LinearRegression

# set up number of simulated samples to make
n = 500
# create noise and random variables
x1 = np.random.binomial(1, 0.4, n)
x2 = np.random.uniform(-5, 5, n)
x3 = np.random.normal(0, 2.5, n)
noise = np.random.normal(0, 0.25, n)
df = pd.DataFrame({'x1' : x1,
                   'x2' : x2,
                   'x3' : x3,
                   'noise' : noise})
# simulate target variable 
sim_y = 0.5*x1 + -0.1*x2 + 3*x3 + noise
# train linear regression on simulated data
lr = LinearRegression()
lr.fit(df[['x1', 'x2', 'x3']], sim_y)
print(lr.coef_)
```

上述代码块输出的结果如下：

![估计系数 – 图像由作者提供](img/04dddf97df459c59f364aca1c85f1c74.png)

估计系数 – 图像由作者提供

如您所见，线性回归给出了与我们模型化的系数非常接近的估计。我们不是只做一次模拟，而是做多次，并查看我们生成的系数的分布。

```py
import numpy as np
import pandas as pd
from sklearn.linear_model import LinearRegression
from matplotlib import pyplot as plt

# Create three columns and random noise
n = 500
num_simulations = 5000
# create a list of lists to hold coefs
coef_list = [[] for _ in range(num_simulations)]
# run the simulation multiple times
for i in range(num_simulations):
    # create random variablea
    x1 = np.random.binomial(1, 0.4, n)
    x2 = np.random.uniform(-5, 5, n)
    x3 = np.random.normal(0, 2.5, n)
    noise = np.random.normal(0, 0.25, n)
    large_noise = np.random.normal(0, 5, n)
    df = pd.DataFrame({'x1' : x1,
                       'x2' : x2,
                       'x3' : x3,
                       'noise' : noise,
                       'large_noise' : large_noise})
    # simulate target variable
    sim_y = 0.5*x1 + -0.1*x2 + 3*x3 + noise
    # train model for this iteration
    lr = LinearRegression()
    lr.fit(df[['x1', 'x2', 'x3']], sim_y)
    coef_list[0].append(lr.coef_[0])
    coef_list[1].append(lr.coef_[1])
    coef_list[2].append(lr.coef_[2])

# plot histograms of the three variables
fig, axs = plt.subplots(1, 3, figsize=(15, 5))
axs[0].hist(coef_list[0], bins=30, color='blue', alpha=0.7)
axs[0].set_title('X1')
axs[1].hist(coef_list[1], bins=30, color='green', alpha=0.7)
axs[1].set_title('X2')
axs[2].hist(coef_list[2], bins=30, color='red', alpha=0.7)
axs[2].set_title('X3')
plt.tight_layout()
plt.show()
```

![模型估计系数的分布 – 图像由作者提供](img/d9698c9db6e5030728c0240349c2a86b.png)

模型估计系数的分布 – 图像由作者提供

我们系数的分布均值对应于我们模拟数据的方式。因此，从我们的模拟中，我们可以得出结论，线性回归能够准确地捕捉到我们模拟数据中的潜在关系！

我选择线性回归作为这个例子，因为它简单且通用。当然，没有必要测试线性回归能否捕捉到线性趋势——这已经经过几十年的充分验证。当测试相对较新或未经验证的机器学习方法时，这种技术可以非常有效。它也可以在为问题开发更定制化的解决方案时有效。例如，如果你正在将多个机器学习模型组合在一起，你可以验证集成方法是否捕捉到你想要的关系。

总结来说，我们可以使用模拟来基本上为我们的人工智能模型提供一个测试，我们对其答案有把握。这可以给我们关于模型捕捉我们模拟的关系类型的能力的宝贵见解。

顺便提一下，我在一篇关于如何解释逻辑回归系数的文章中做了一个非常类似的练习：

> [**如何解释逻辑回归系数**](https://towardsdatascience.com/how-to-interpret-logistic-regression-coefficients-db9381379ab3)

* * *

### 比较不同的机器学习模型性能

模拟为我们提供了一个受控的环境来比较机器学习模型。在大多数情况下，我们想知道不同的建模方法在特定数据集上如何相互比较。在这种情况下，模拟是不必要的。但是，当我们想要对模型之间如何相互比较有一个通用的理解，或者我们没有训练数据集时，模拟就派上用场了！

让我们来看看模拟如何帮助我们比较机器学习方法。

例如，我们将模拟一些数据来比较线性回归和 XGBoost。根据我的经验，在现实世界的数据中，XGBoost 总是优于线性回归。然而，如果训练数据是线性的，线性回归应该优于 XGBoost。我们将通过模拟来测试这一点！

```py
import numpy as np
import pandas as pd
from sklearn.linear_model import LinearRegression
from xgboost import XGBRegressor
from sklearn.metrics import mean_squared_error
from matplotlib import pyplot as plt

# Create three columns and random noise
n = 500

def simulate_linear_data(n):

    '''
        Create a linear based simulation with 3 variables

        input
            n (int) : number of rows to simulate

        output
            sim_df (dataframe) : dataframe with simulated
                                 data
    '''

    x1 = np.random.binomial(1, 0.4, n)
    x2 = np.random.uniform(-5, 5, n)
    x3 = np.random.normal(0, 2.5, n)
    noise = np.random.normal(0, 0.25, n)

    sim_y = 0.5*x1 + -0.1*x2 + 3*x3 + noise

    sim_df = pd.DataFrame({'x1' : x1,
                           'x2' : x2,
                           'x3' : x3,
                           'noise' : noise,
                           'sim_y' : sim_y})

    return sim_df

# create simulated test and train data
train_df = simulate_linear_data(n)
test_df = simulate_linear_data(n)

# run xgb model
xgb_reg = XGBRegressor()
xgb_reg.fit(train_df[['x1', 'x2', 'x3']], train_df['sim_y'])
xgb_y_pred = xgb_reg.predict(test_df[['x1', 'x2', 'x3']])
xgb_rmse = np.sqrt(mean_squared_error(xgb_y_pred, test_df['sim_y']))
print(f'XGB RMSE = {xgb_rmse}')

# run linear regression model
lr = LinearRegression()
lr.fit(train_df[['x1', 'x2', 'x3']], train_df['sim_y'])
lr_y_pred = lr.predict(test_df[['x1', 'x2', 'x3']])
lr_rmse = np.sqrt(mean_squared_error(lr_y_pred, test_df['sim_y']))
print(f'LR RMSE = {lr_rmse}')
```

![基于线性模拟数据的线性回归和 XGB 的 RMSE](img/fa9b20eb4226a522a445272ccb08c8a0.png)

线性回归和基于线性模拟数据的 XGB 的 RMSE

正如我们所想，线性回归在线性数据上优于 XGBoost。这些结果展示了这些方法与 XGBoost 默认参数的比较。让我们看看我们是否可以调整它们以更好地捕捉线性关系。

这里有一些代码，用于在线性数据上对 XGBoost 模型进行简单的网格搜索调整。让我们看看这对模型性能有何影响。

```py
# try tuning the XGB to improve performance
# grid search
max_depth_list = range(1, 9)
eta_list = [0.001, 0.01, 0.1, 0.3, 0.5, 0.8]
n_estimators_list = [1, 5, 10, 25, 50, 100, 500, 1000, 1500, 2000]

xgb_rmse_df = pd.DataFrame(columns = ['max_depth',
                                      'eta',
                                      'n_estimators',
                                      'rmse'])

for max_depth in max_depth_list:
    for eta in eta_list:
        for n_estimators in n_estimators_list:
            temp_xgb = XGBRegressor(max_depth = max_depth,
                                    eta = eta,
                                    n_estimators = n_estimators)
            temp_xgb.fit(train_df[['x1', 'x2', 'x3']], train_df['sim_y'])
            xgb_y_pred = temp_xgb.predict(test_df[['x1', 'x2', 'x3']])
            xgb_rmse = np.sqrt(mean_squared_error(xgb_y_pred, 
                                                  test_df['sim_y']))
            temp_xgb_df = pd.DataFrame({'max_depth' : [max_depth],
                                        'eta' : [eta],
                                        'n_estimators' : [n_estimators],
                                        'rmse' : [xgb_rmse]})
            xgb_rmse_df = pd.concat([xgb_rmse_df, temp_xgb_df])

xgb_rmse_df = xgb_rmse_df.sort_values(by = 'rmse')
print(xgb_rmse_df.head(10))
```

![简单的网格搜索调整有助于 XGBoost，但它仍然无法击败线性回归](img/aa9dc5b5b847a40b34ae1c6e04b2c9b3.png)

简单的网格搜索调整有助于 XGBoost，但它仍然无法击败线性回归

虽然参数调整提高了 XGBoost 的性能，但它仍然无法击败线性回归。感谢我们进行的模拟，我们现在看到了线性回归击败 XGBoost 的情况！

***

### 评估模型在各种情况下的行为

我们将继续在本文的这一部分继续线性回归的例子。虽然我们不需要模拟来测试在理想情况下经过良好验证的方法（如线性回归），但我们可以使用它来测试该方法在不太理想的情况下的表现。这样做可以给我们一个关于我们的机器学习方法对可能未来的数据挑战的鲁棒性的概念。

我们将探讨四个不太理想的情境的例子，我们可以对其进行测试；继续我们的线性回归模拟工作（注意，这不是你可以检查的所有事情的完整列表！）：

+   样本量有限

+   异常/极端值

+   数据关系漂移

+   噪声增加

样本量有限

假设我们计划开发一个模型，其中我们样本量有限。我们可以通过模拟较小的数据集来测试我们的模型在较少数据点下捕捉趋势的能力。我们将通过只查看*X1*的系数来简化本例的这一部分。

以下代码迭代地创建了小样本量的模拟，从 5 开始到 45。每个样本级别模拟 5k 个数据集。

```py
import numpy as np
import pandas as pd
from sklearn.linear_model import LinearRegression
from matplotlib import pyplot as plt

# list of different number of observations
ns = [5, 15, 25, 35, 45]
# number of simulations
num_simulations = 5000
coef_list_x1 = []
coef_list_std = []
# iterate through number of observations
for n in ns:
    temp_coef_list = []
    # create multiple simulations
    for i in range(num_simulations):

        # create random variables
        x1 = np.random.binomial(1, 0.4, n)
        x2 = np.random.uniform(-5, 5, n)
        x3 = np.random.normal(0, 2.5, n)
        noise = np.random.normal(0, 0.25, n)
        large_noise = np.random.normal(0, 5, n)
        df = pd.DataFrame({'x1' : x1,
                           'x2' : x2,
                           'x3' : x3,
                           'noise' : noise,
                           'large_noise' : large_noise})

        # simulate target variable
        sim_y = 0.5*x1 + -0.1*x2 + 3*x3 + noise
        # train model
        lr = LinearRegression()
        lr.fit(df[['x1', 'x2', 'x3']], sim_y)
        temp_coef_list.append(lr.coef_[0])
    # save info from each observation's run
    temp_coef_mean = np.mean(temp_coef_list)
    temp_std = np.std(temp_coef_list)
    coef_list_x1.append(temp_coef_mean)
    coef_list_std.append(temp_std)
# plot data
plt.plot(ns, coef_list_x1, marker = 'o', label = 'Avg X1 Coef')
plt.plot(ns, coef_list_std, marker = 'o', label = 'STD of X1 Coef')
plt.title('X1 Ceof Distribution Metrics for 5k Simulation Runs')
plt.legend()
plt.show()
```

![作者图片](img/a6db42e9017787f27814a332651eaa69.png)

作者图片

我们可以看到，在大约 15 个观测值之后，线性回归很好地捕捉了平均系数，在大约 35 个观测值之后，X1 的系数标准偏差相当低。如果我们想创建一个具有类似数据和有限观测值的线性模型，这将是非常有价值的知识。

我们可以进一步运行更多模拟，以推断噪声和所需样本量之间的关系。我们可以回答像“如果我们期望我们的噪声看起来像 y，我们需要多少观测值来估计 X1 而不带偏差？”这样的问题。

极端值

通常，我们对我们模型在极端值上的预测感兴趣。模拟可以帮助我们理解这一点。

在下面的例子中，我们将模拟 X3 的极端值。我们将通过创建一个**测试数据集**来完成这项工作，该数据集将以与训练数据集相同的方式创建，然后创建一个**极端数据集**，其中 X3 分布的均值将是测试和训练 X3 的 3 倍。这将给我们一个关于我们的模型对极端值的鲁棒性的概念（注意，X3 与目标变量之间的关系是相同的）。这次，我们不会查看估计系数的分布，而是会查看测试和极端数据集的 RMSE 分布。

```py
import numpy as np
import pandas as pd
from sklearn.linear_model import LinearRegression
from matplotlib import pyplot as plt
from sklearn.metrics import mean_squared_error

# Create three columns and random noise
n = 500
num_simulations = 5000

coef_list_x1 = []
coef_list_std = []
coef_dict = {}

test_rmse_list = []
extreme_rmse_list = []

# simulate extreme values
for i in range(num_simulations):

    # train data
    x1 = np.random.binomial(1, 0.4, n)
    x2 = np.random.uniform(-5, 5, n)
    x3 = np.random.normal(0, 2.5, n)
    noise = np.random.normal(0, 0.25, n)

    # test data
    test_size = int(n/5)
    x1_test = np.random.binomial(1, 0.4, test_size)
    x2_test = np.random.uniform(-5, 5, test_size)
    x3_test = np.random.normal(0, 2.5, test_size)
    noise_test = np.random.normal(0, 0.25, test_size)

    sim_y_test = 0.5*x1_test + -0.1*x2_test + 3*x3_test + noise_test

    df_test = pd.DataFrame({'x1' : x1_test,
                            'x2' : x2_test,
                            'x3' : x3_test,
                            'noise' : noise_test})

    # extreme data
    x1_extreme = np.random.binomial(1, 0.4, test_size)
    x2_extreme = np.random.uniform(-5, 5, test_size)
    x3_extreme = np.random.normal(3, 2.5, test_size)
    noise_extreme = np.random.normal(0, 0.25, test_size)

    sim_y_extreme = (0.5*x1_extreme + -0.1*x2_extreme +
                     3*x3_extreme + noise_extreme)

    df_extreme = pd.DataFrame({'x1' : x1_extreme,
                               'x2' : x2_extreme,
                               'x3' : x3_extreme,
                               'noise' : noise_extreme})

    df = pd.DataFrame({'x1' : x1,
                    'x2' : x2,
                    'x3' : x3,
                    'noise' : noise})

    sim_y = 0.5*x1 + -0.1*x2 + 3*x3 + noise

    # full model
    lr = LinearRegression()
    lr.fit(df[['x1', 'x2', 'x3']], sim_y)

    extreme_pred = lr.predict(df_extreme[['x1', 'x2', 'x3']])
    extreme_rmse = np.sqrt(mean_squared_error(extreme_pred, sim_y_extreme))

    test_pred = lr.predict(df_test[['x1', 'x2', 'x3']])
    test_rmse = np.sqrt(mean_squared_error(test_pred, sim_y_test))

    test_rmse_list.append(test_rmse)
    extreme_rmse_list.append(extreme_rmse)   

plt.hist(test_rmse_list, alpha = 0.5, label = 'test rmse', density=True)
plt.hist(extreme_rmse_list, alpha = 0.5, 
         label = 'extreme value rmse', density=True)
plt.legend()
plt.show()
```

![测试和极端值数据集的 RMSE 分布 - 作者图片](img/b9b0421ef9bc8f1a90e5e6ab6bf48d56.png)

测试和极端值数据集的 RMSE 分布 – 作者图片

如我们所见，我们的模型对极端输入值表现出色。两个 RMSE 分布非常相似。这对于线性回归来说是预期的，因为它在预测线性关系方面做得很好。其他机器学习方法可能会遇到更多困难，我们可以通过运行这样的模拟来了解它们的性能会差多少。

数据关系漂移

在这里，我将数据关系漂移定义为定义系统的潜在关系的改变。例如，考虑一个客户为 MP3 播放器支付意愿的情况。在 90 年代末和 21 世纪初，客户愿意为 MP3 播放器支付大量金钱，但随着手机开始播放音乐，消费者和 MP3 播放器之间的关系开始漂移。对这种变化的敏感性正是本节模拟旨在捕捉的内容。

在模拟中，我们再次关注变量 X3。我们将在样本外数据集中通过四个乘法因子修改关系。然后，我们将比较带有关系漂移的样本外数据集的 RMSE 分布和没有漂移的样本外数据集的 RMSE 分布。

执行此操作的代码如下：

```py
import numpy as np
import pandas as pd
from sklearn.linear_model import LinearRegression
from matplotlib import pyplot as plt
from sklearn.metrics import mean_squared_error

# Create three columns and random n
n = 500
num_simulations = 10

coef_list_x1 = []
coef_list_std = []
coef_dict = {}

x1_shift_list = [0.90, 0.95, 1.05, 1.10]

test_rmse_dict = {}
drift_rmse_dict = {}

# simulate extreme values
for j in x1_shift_list:

    test_rmse_list = []
    drift_rmse_list = []

    for i in range(num_simulations):

        # train data
        x1 = np.random.binomial(1, 0.4, n)
        x2 = np.random.uniform(-5, 5, n)
        x3 = np.random.normal(0, 2.5, n)
        noise = np.random.normal(0, 0.25, n)

        # test data
        test_size = int(n/5)
        x1_test = np.random.binomial(1, 0.4, test_size)
        x2_test = np.random.uniform(-5, 5, test_size)
        x3_test = np.random.normal(0, 2.5, test_size)
        noise_test = np.random.normal(0, 0.25, test_size)

        sim_y_test = 0.5*x1_test + -0.1*x2_test + 3*x3_test + noise_test

        df_test = pd.DataFrame({'x1' : x1_test,
                                'x2' : x2_test,
                                'x3' : x3_test,
                                'noise' : noise_test})

        # extreme data
        x1_shifted = np.random.binomial(1, 0.4, test_size)
        x2_shifted = np.random.uniform(-5, 5, test_size)
        x3_shifted = np.random.normal(3, 2.5, test_size)
        noise_shifted = np.random.normal(0, 0.25, test_size)

        sim_y_shifted = 0.5*x1_shifted + -0.1*x2_shifted + 3*j*x3_shifted + noise_shifted

        df_shifted = pd.DataFrame({'x1' : x1_shifted,
                                   'x2' : x2_shifted,
                                   'x3' : x3_shifted,
                                   'noise' : noise_shifted})

        df = pd.DataFrame({'x1' : x1,
                        'x2' : x2,
                        'x3' : x3,
                        'noise' : noise})

        sim_y = 0.5*x1 + -0.1*x2 + 3*x3 + noise

        # full model
        lr = LinearRegression()
        lr.fit(df[['x1', 'x2', 'x3']], sim_y)

        shifted_pred = lr.predict(df_shifted[['x1', 'x2', 'x3']])
        shifted_rmse = np.sqrt(mean_squared_error(shifted_pred, sim_y_shifted))

        test_pred = lr.predict(df_test[['x1', 'x2', 'x3']])
        test_rmse = np.sqrt(mean_squared_error(test_pred, sim_y_test))

        test_rmse_list.append(test_rmse)
        drift_rmse_list.append(shifted_rmse)

    test_rmse_dict[j] = test_rmse_list
    drift_rmse_dict[j] = drift_rmse_list

fig, axes = plt.subplots(nrows=2, ncols=2, figsize=(10, 8))

data_min = min(
               min(test_rmse_dict[0.90]), min(test_rmse_dict[0.95]),
               min(test_rmse_dict[1.05]), min(test_rmse_dict[1.10]),
               min(drift_rmse_dict[0.90]), min(drift_rmse_dict[0.95]),
               min(drift_rmse_dict[1.05]), min(drift_rmse_dict[1.10]),
               )
data_max = max(
               max(test_rmse_dict[0.90]), max(test_rmse_dict[0.95]),
               max(test_rmse_dict[1.05]), max(test_rmse_dict[1.10]),
               max(drift_rmse_dict[0.90]), max(drift_rmse_dict[0.95]),
               max(drift_rmse_dict[1.05]), max(drift_rmse_dict[1.10]),
               )
data_range = (data_min, data_max)

print(test_rmse_dict[0.9]==test_rmse_dict[0.95])

axes[0, 0].hist(test_rmse_dict[0.9], bins=30, color='blue', 
                alpha=0.5, range = data_range, label = 'Test RMSE')
axes[0, 0].hist(drift_rmse_dict[0.9], bins=30, color='green', 
                alpha=0.5, range = data_range, 
                label = 'Shifted Relationship RMSE')
axes[0, 0].legend()
axes[0, 0].set_title('Shifted relationship 0.90 multiplier for X3')

axes[0, 1].hist(test_rmse_dict[0.95], bins=30, color='blue', 
                alpha=0.5, range = data_range, label = 'Test RMSE')
axes[0, 1].hist(drift_rmse_dict[0.95], bins=30, color='green', 
                alpha=0.5, range = data_range, 
                label = 'Shifted Relationship RMSE')
axes[0, 1].legend()
axes[0, 1].set_title('Shifted relationship 0.95 multiplier for X3')

axes[1, 0].hist(test_rmse_dict[1.05], bins=30, color='blue', 
                alpha=0.5, range = data_range, label = 'Test RMSE')
axes[1, 0].hist(drift_rmse_dict[1.05], bins=30, color='green', 
                alpha=0.5, range = data_range, 
                label = 'Shifted Relationship RMSE')
axes[1, 0].legend()
axes[1, 0].set_title('Shifted relationship 1.05 multiplier for X3')

axes[1, 1].hist(test_rmse_dict[1.10], bins=30, color='blue', 
                alpha=0.5, range = data_range, label = 'Test RMSE')
axes[1, 1].hist(drift_rmse_dict[1.10], bins=30, color='green', 
                alpha=0.5, range = data_range,
                label = 'Shifted Relationship RMSE')
axes[1, 1].legend()
axes[1, 1].set_title('Shifted relationship 1.10 multiplier for X3')

# Set common labels
fig.text(0.5, 0.04, '', ha='center', fontsize=14)
fig.text(0.04, 0.5, '', va='center', rotation='vertical', fontsize=14)

# Adjust layout
plt.tight_layout()

# Show plot
plt.show()
```

![带有和没有关系偏移的样本外模拟数据集的 RMSE 分布](img/f89ca7f2d30b2d051aef28b4d9cb4582.png)

带有和没有关系偏移的样本外模拟数据集的 RMSE 分布

从模拟中我们可以看到，我们的模型对关系漂移很敏感。我们的误差具有更高的平均值和方差！通过这样的模拟，我们可以了解多大的偏移会损害我们的预测，以及大约会损害多少。我们可以根据从运行此类模拟分析中获得的见解来做出决策，例如多久进行一次模型监控和多久刷新一次我们的模型。

更多噪声

我们将要探索的最后一个是使用更多噪声对我们的模型进行压力测试。这是为了回答“在更嘈杂的环境中，我们的模型会表现如何？”注意，我们在这里谈论的是随机噪声，而不是由新变量引入的噪声——当然，我们也可以模拟那种情况，但我们将留到以后再说！

在下面的代码中，我正在模拟多个不同的噪声水平，并查看 X1 的分布。我们这次只看 X1，为了简单起见。我们的目标是了解增加的噪声如何影响我们的模型捕捉 X1 与目标变量之间真实关系的能力。

```py
import numpy as np
import pandas as pd
from sklearn.linear_model import LinearRegression
from matplotlib import pyplot as plt

# Create three columns and random noise
noise_levels = [0.25, 1, 5, 10]
n = 500
num_simulations = 5000

coef_list_x1 = []
coef_list_std = []
coef_dict = {}

for noise_level in noise_levels:
    temp_coef_list = []
    for i in range(num_simulations):

        x1 = np.random.binomial(1, 0.4, n)
        x2 = np.random.uniform(-5, 5, n)
        x3 = np.random.normal(0, 2.5, n)
        noise = np.random.normal(0, noise_level, n)

        df = pd.DataFrame({'x1' : x1,
                        'x2' : x2,
                        'x3' : x3,
                        'noise' : noise})

        sim_y = 0.5*x1 + -0.1*x2 + 3*x3 + noise

        # full model
        lr = LinearRegression()
        lr.fit(df[['x1', 'x2', 'x3']], sim_y)
        temp_coef_list.append(lr.coef_[0])

    coef_dict[noise_level] = temp_coef_list

fig, axes = plt.subplots(nrows=2, ncols=2, figsize=(10, 8))

data_min = min(min(coef_dict[0.25]), min(coef_dict[1]), min(coef_dict[5]), min(coef_dict[10]))
data_max = max(max(coef_dict[0.25]), max(coef_dict[1]), max(coef_dict[5]), max(coef_dict[10]))
data_range = (data_min, data_max)

axes[0, 0].hist(coef_dict[0.25], bins=30, color='blue', 
                alpha=0.5, range = data_range)
axes[0, 0].set_title('Error with STD = 0.25')
axes[0, 1].hist(coef_dict[1], bins=30, color='green', 
                alpha=0.5, range = data_range)
axes[0, 1].set_title('Error with STD = 1')
axes[1, 0].hist(coef_dict[5], bins=30, color='red', 
                alpha=0.5, range = data_range)
axes[1, 0].set_title('Error with STD = 5')
axes[1, 1].hist(coef_dict[10], bins=30, color='orange', 
                alpha=0.5, range = data_range)
axes[1, 1].set_title('Error with STD = 10')

# Set common labels
fig.text(0.5, 0.04, '', ha='center', fontsize=14)
fig.text(0.04, 0.5, '', va='center', rotation='vertical', fontsize=14)

# Adjust layout
plt.tight_layout()

# Show plot
plt.show()
```

![引入不同噪声水平下的 X1 系数分布](img/813aa9ccb52048638341e0b9b2f82bad.png)

引入不同噪声水平下的 X1 系数分布

我们从这个模拟中获得了许多宝贵的经验。首先的收获是我们的模型仍然是无偏的，这意味着分布的平均值接近我们模拟的 0.5。这是个好消息！然而，我们也有一些坏消息。正如你所见，分布的方差与噪声成正比增加——这完全说得通！随着噪声的增加，0.5 是我们模型最可能找到的数字，但距离 0.5 越远的概率也会随着噪声的增加而增加。我们可以从这类模拟中汲取经验，以了解我们应该对我们的模型点估计有多少信心。

* * *

### **总结**

模拟可以是一个强大而有效的工具，帮助我们了解我们采取的机器学习方法来解决特定问题。我们可以了解我们的模型是否能够捕捉到我们想要捕捉的趋势类型，我们的模型与其他模型相比如何，以及我们的模型如何处理各种不太理想的建模情况。虽然我们查看了一些具体的例子来涵盖上述提到的领域，但模拟非常灵活，可以修改以提供你想要的特定经验！
