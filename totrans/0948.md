# 使用分块分割减少时间序列交叉验证中的偏差

> 原文：[`towardsdatascience.com/reduce-bias-in-time-series-cross-validation-with-blocked-split-4ecbfc88f5a4`](https://towardsdatascience.com/reduce-bias-in-time-series-cross-validation-with-blocked-split-4ecbfc88f5a4)

使用分块分割减少时间序列交叉验证中的偏差

在我之前的[文章](https://medium.com/towards-data-science/how-to-cross-validation-with-time-series-data-9802a06272c6)中，我通过描述一种**扩展窗口**方法介绍了时间序列数据的交叉验证，其中训练集逐渐增大，而验证集保持不变。

这是一种开始交叉验证时间序列数据的好方法。它引入了这样一个观点：你不应该随机分割你的数据集，并且始终确保你的验证集在训练集之后。

### 但我们还需要考虑更多因素。

扩展窗口方法逐渐增加训练数据的大小。因此，除了第一次迭代外，每次迭代都将包含来自前一次迭代的训练数据。

由于训练集不断增大，模型可能会过度拟合到训练数据集的模式，并报告出优异的性能。但一旦你尝试在最终的保留测试集上进行预测，性能并不完全符合你之前看到的。

**分块时间序列分割**引入了一种解决方案——它仍然保持了数据的时序顺序，但训练/测试组合永远不会重叠。

![分块时间序列分割。图片由作者提供](img/3a1f450c9541e42a9bcf9e055bac39b5.png)

分块时间序列分割。图片由作者提供

这特别有用，因为如果你正在进行交叉验证，你应该已经知道你将使用的训练集大小。例如，如果你知道你将使用一个月的历史每小时数据来预测接下来的 24 小时，你希望在 CV 中的训练/测试分割模仿这个过程——在 3 月份进行训练以预测 4 月份的前 24 小时。然后训练 4 月份（减去前 24 小时）以预测 5 月份的前 24 小时，依此类推，直到达到你想要的折叠数。

### 这样你可以更准确地了解模型在实际生产中的表现如何。

不幸的是，没有预置的 Python 类如 sklearn 的*TimeSeriesSplit*用于 BlockedTimeSeriesSplit。你必须自己创建它。幸运的是，你只需要做这些。只要你的 BlockedTimeSeriesSplit 类遵循其他 scikit learn 分割类的实现（例如 KFold，TimeSeriesSplit），包含一个 split()方法和 n_splits，你就可以使用它来使用 scikit learn 的 cross_validate 进行交叉验证。

这里是如何创建类并实现其方法的：

```py
import numpy as np

# Source code from: https://hub.packtpub.com/cross-validation-strategies-for-time-series-forecasting-tutorial/
class BlockedTimeSeriesSplit():
    def __init__(self, n_splits):
        # Define 
        self.n_splits = n_splits

    def get_n_splits(self, X, y, groups):
        return self.n_splits

    def split(self, X, y=None, groups=None):
        # Split data using a blocked strategy
        # and return indices of where to split
        n_samples = len(X)
        k_fold_size = n_samples // self.n_splits
        indices = np.arange(n_samples)

        margin = 0
        for i in range(self.n_splits):
            start = i * k_fold_size
            stop = start + k_fold_size
            mid = int(0.8 * (stop - start)) + start
            yield indices[start: mid], indices[mid + margin: stop]
```

现在你已经完全定义了分割类，从你的新类中实例化一个对象。

```py
btscv = BlockedTimeSeriesSplit(n_splits=3)
```

使用一个非常简单的数据集，让我们看看这种分割策略在交叉验证期间如何将数据划分为训练集和验证集。

```py
# Create a sample dataset X and y
X = np.array([[1], [2], [3], [4], [5], [6], [7], [8], [9], [10], [11], [12]])
y = np.array([2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24])

# Print out the train and test (validation) sets for each fold
for i, (train_index, test_index) in enumerate(btscv.split(X)):
    print(f"Fold {i+1}:")
    print(f"  train:{X[train_index]}")
    print(f"  test:{X[test_index]}")
```

三个生成的折叠看起来是这样的：

折叠 1：训练集：[[1] [2] [3]] 测试集：[[4]]

折叠 2：训练集：[[5] [6] [7]] 测试集：[[8]]

折叠 3：训练集：[[9] [10] [11]] 测试集：[[12]]

如果你有足够的数据来承担，阻塞时间序列分割是一个很好的解决方案。如果没有，标准时间序列分割仍然是一个不错的选择，并且比随机分割有大幅改进。最终，你应该尝试两者，看看哪一个能更好地预测你在最终测试集上的模型性能。

**来源**

Packt 编辑团队. "时间序列预测的交叉验证策略 [教程]." Packt Hub, 2019 年 5 月 6 日, [`hub.packtpub.com/cross-validation-strategies-for-time-series-forecasting-tutorial/`](https://hub.packtpub.com/cross-validation-strategies-for-time-series-forecasting-tutorial/).
