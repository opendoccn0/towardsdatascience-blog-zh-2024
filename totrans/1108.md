# Adam 优化器的数学原理

> 原文：[`towardsdatascience.com/the-math-behind-adam-optimizer-c41407efe59b`](https://towardsdatascience.com/the-math-behind-adam-optimizer-c41407efe59b)

![由 DALLE-2 生成的图像](img/4b4a625658b9e54cde872af69a3de960.png)

图像由 DALLE-2 生成

如果你点击了这篇文章，你很可能已经听说过 Adam，这个名字在许多获胜的 Kaggle 比赛中获得了显著的认可。尝试几种优化器，如 SGD、Adagrad、Adam 或 AdamW 是很常见的，但真正理解它们的机制是另一回事。到这篇文章结束时，你将成为少数几个不仅了解 Adam 优化，而且知道如何有效利用其力量的少数人之一。

顺便说一句，在我之前的文章中，我描述了随机梯度下降的数学原理，如果你错过了，我建议阅读它。

> [**随机梯度下降：数学和 Python 代码**](https://medium.com/@cristianleo120/stochastic-gradient-descent-math-and-python-code-35b5e66d6f79)

* * *

**索引**

**· 1: 理解基础知识** ∘ 1.1: 什么是 Adam 优化器? ∘ 1.2: Adam 的机制

**· 2. Adam 算法解析** ∘ 2.1 Adam 背后的数学 ∘ 2.2 自适应学习率的作用

**· 3. Adam 的应用** ∘ 3.1 在 Python 中从头开始重写算法 ∘ 3.2 TensorFlow 中的 Adam

**· 4. 优势和挑战** ∘ 4.1 为什么选择 Adam? ∘ 4.2 解决 Adam 的局限性

**· 结论**

**· 参考文献**

* * *

## ***1: 理解基础知识***

### *1.1: 什么是 Adam 优化器?*

![由 DALLE-2 生成的图像](img/269c29778437fcfd2c701633ac857e20.png)

图像由 DALLE-2 生成

在机器学习中，Adam（自适应矩估计）是一种高效的优化算法。它旨在调整每个参数的学习率。

想象你正在导航一个复杂的地区，就像上面的图像中所示。在某些地区，你需要迈出大步，而在其他地区，则需要谨慎的步伐。Adam 优化器的工作方式类似，它会动态调整其步长，在简单区域增大步长，在复杂区域减小步长，确保更有效和更快的路径到达最低点，这代表了机器学习中最小的损失。

### *1.2: Adam 的机制*

Adam 通过考虑梯度的第一和第二阶矩的移动平均来调整梯度下降方法。这使得它能够智能地调整每个参数的学习率。

在其核心，Adam 旨在适应数据的特征。它通过为模型中的每个参数维护单独的学习率来实现这一点。这些率随着训练的进行而调整，基于它遇到的数据。

将其想象成你在不同地形上驾驶汽车。在某些地方，你会加速（当路径清晰且直时），而在其他地方，你会减速（当路径变得曲折或崎岖时）。Adam 根据前方的道路（梯度的性质）调整其速度（学习率）。

的确，该算法可以记住之前的动作（梯度），新的动作由之前的动作引导。因此，Adam 跟踪前一步的梯度，允许其对参数进行有信息的调整。这种记忆不仅仅是简单的平均；它是对最近和过去梯度信息的复杂组合，给予最近的信息更多的权重。

此外，在梯度（损失函数的斜率）变化迅速或不可预测的区域，Adam 采取更小、更谨慎的步骤。这有助于避免超过最小值。相反，在梯度变化缓慢或可预测的区域，它采取更大的步骤。这种适应性是 Adam 效率的关键，因为它比具有固定步长的算法更智能地导航损失景观。

这种适应性使得 Adam 在数据或正在优化的函数复杂或具有噪声梯度的情况下特别有用。

## ***2. Adam 算法解释***

### *2.1 Adam 背后的数学*

如你所理解，Adam 算法的核心在于其对每个参数的自适应学习率的计算。

**1. 初始化**在开始时，Adam 初始化两个向量*m*和*v*，它们的形状与模型的参数*θ*相同。向量*m*旨在存储梯度的移动平均值，而*v*跟踪平方梯度的移动平均值。这些移动平均值是 Adam 自适应调整的关键。时间步计数器*t*也被初始化为 0。它跟踪算法已完成的迭代次数（或更新）。

初始值通常设置如下：

+   _m_0=0（初始一阶矩向量）

+   _v_0=0（初始二阶矩向量）

+   *t*=0（时间步）

**2. 计算梯度**对于每个迭代*t*，Adam 计算梯度*gt*。这个梯度是目标函数（我们试图最小化的函数）关于当前模型参数*θt*的导数。因此，它代表了函数增长最快的方向。

数学上：

![图片](img/f87357aa23bb07aef30a3444b5b1d360.png)

其中：

+   *gt*表示迭代*t*时的梯度。

+   ∇*θ*表示参数*θ*的梯度。

+   *ft*(*θt*−1)是正在优化的目标函数，在上一迭代*θt*−1 的参数值处评估。

**3. 更新 m（一阶矩估计）** 然后，我们更新一阶矩向量 *m*，它存储梯度的移动平均值。这种更新是 *m* 的先前值和新梯度的组合，分别由参数 _β_1 和 1−_β_1 加权。这个过程可以类比为对过去梯度的短期记忆，强调最近的观察。它提供了梯度方向的平滑估计。

数学上：

![图片](img/f9e0f227b8d05fd5022dac4c891390f1.png)

其中：

+   *mt* 是时间步 *t* 的一阶矩向量。

+   _β_1 是一阶矩估计的指数衰减率（通常设置为约 0.9）。

+   *gt* 是时间步 *t* 的梯度。

**4. 更新 v（二阶矩估计）** 类似地，更新二阶矩向量 *v*。这个向量给出了梯度方差（或不可预测性）的估计，因此它存储累积的平方梯度。像一阶矩一样，这也是一个加权组合，但组合的是过去平方梯度和当前平方梯度。

数学上：

![图片](img/3c9a520f860193ba3d60f2a167a8be1b.png)

其中：

+   *vt* 是时间步 *t* 的二阶矩向量。

+   _β_2 是二阶矩估计的指数衰减率（通常设置为约 0.999）。

**5. 校正矩的偏差** 由于 *m* 和 *v* 被初始化为 0，它们倾向于 0 的偏差，导致在初始时间步中，尤其是初始步骤中，倾向于零。Adam 通过通过衰减率校正向量来克服这种偏差，对于 *m* 是 b1（一阶矩衰减率），对于 *v* 是 b2（二阶矩衰减率）。这种校正很重要，因为它确保了移动平均值更具代表性，尤其是在训练的早期阶段。

数学上：

![图片](img/0d5e13f52bce446f409a275c35340a15.png)

其中：

+   mt 是存储迭代 t 时梯度移动平均值的向量一阶矩向量

+   b1 是时间 t 时 *m* 的衰减率

![图片](img/b2cd970e0dee02fb6549b2660bd84dc4.png)

其中：

+   vt 是存储迭代 t 时梯度方差的向量二阶矩向量

+   b2 是时间 t 时 *v* 的衰减率

**6. 更新参数** 最后一步是更新模型参数。这一步是实际优化的地方，将参数移动到最小化损失函数的方向。更新利用了之前步骤中计算的自适应学习率。

数学上：

![图片](img/54be10ba3eb231c359fa79956618ef82.png)

其中：

+   *θt*+1 代表更新后的参数。

+   *θt* 代表更新前的当前参数。

+   *α* 是学习率，这是一个关键的超参数，决定了向损失函数最小值方向迈出的步长大小。

+   *m*^*t* 是梯度的偏差校正一阶矩（均值）估计。

+   *v*^*t* 是梯度的偏差校正二阶矩（未中心方差）估计。

+   *ϵ*（epsilon）是一个小的标量（例如，10^-8），添加到其中以防止除以零并保持数值稳定性。

### *2.2 自适应学习率的作用*

Adam 的关键特性是其自适应学习率。与传统的梯度下降不同，其中单个学习率应用于所有参数，Adam 根据参数更新的频率调整速率。

在其他优化算法中一样，学习率是调整模型参数的重要因素。较高的学习率可能导致更快地收敛，但风险是超过最小值，而较低的学习率确保更稳定的收敛，但风险是陷入局部最小值或收敛时间过长。

Adam 的独特之处在于每个参数的更新都是单独缩放的。每个参数调整的量受第一个动量（捕捉梯度的动量）和第二个动量（反映梯度的可变性）的影响。这种自适应调整导致更有效和高效的优化，尤其是在具有许多参数的复杂模型中。

小常数 *ϵ* 被添加以防止任何除以零的问题，这在第二个动量估计 *v*^*t* 非常小的时候尤为重要。这种添加是数值算法中的标准做法，以确保稳定性。

## ***3. 实践中的 Adam***

### *3.1 在 Python 中从头开始重新创建算法*

现在让我们转向 Python 代码，它真的可以让我们理解算法是如何工作的。在这个例子中，我正在重新创建 Adam 的简化版本，应用于线性回归。虽然 Adam 更常见于深度学习领域，但从头开始构建神经网络需要另一篇文章（关注我以保持更新，它即将到来…）。然而，考虑你可以用其他算法替换线性回归，只要为它调整代码。

让我们首先创建 AdamOptimizer 类：

```py
# Adam Optimizer (use the class from the previous response)
class AdamOptimizer:
    def __init__(self, learning_rate=0.001, beta1=0.9, beta2=0.999, epsilon=1e-8):
        """
        Constructor for the AdamOptimizer class.

        Parameters
        ----------
        learning_rate : float
            Learning rate for the optimizer.
        beta1 : float
            Exponential decay rate for the first moment estimates.
        beta2 : float
            Exponential decay rate for the second moment estimates.
        epsilon : float
            Small value to prevent division by zero.

        Returns
        -------
        None.
        """
        self.learning_rate = learning_rate
        self.beta1 = beta1
        self.beta2 = beta2
        self.epsilon = epsilon
        self.m = None
        self.v = None
        self.t = 0

    def initialize_moments(self, params):
        """
        Initializes the first and second moment estimates.

        Parameters
        ----------
        params : dict
            Dictionary containing the model parameters.

        Returns
        -------
        None.
        """
        self.m = {k: np.zeros_like(v) for k, v in params.items()}
        self.v = {k: np.zeros_like(v) for k, v in params.items()}

    def update_params(self, params, grads):
        """
        Updates the model parameters using the Adam optimizer.

        Parameters
        ----------
        params : dict
            Dictionary containing the model parameters.
        grads : dict
            Dictionary containing the gradients for each parameter.

        Returns
        -------
        updated_params : dict
            Dictionary containing the updated model parameters.
        """
        if self.m is None or self.v is None:
            self.initialize_moments(params)

        self.t += 1
        updated_params = {}

        for key in params.keys():
            self.m[key] = self.beta1 * self.m[key] + (1 - self.beta1) * grads[key]
            self.v[key] = self.beta2 * self.v[key] + (1 - self.beta2) * np.square(grads[key])

            m_corrected = self.m[key] / (1 - self.beta1 ** self.t)
            v_corrected = self.v[key] / (1 - self.beta2 ** self.t)

            updated_params[key] = params[key] - self.learning_rate * m_corrected / (np.sqrt(v_corrected) + self.epsilon)

        return updated_params
```

代码可以分为三个部分：

**类的初始化**

```py
def __init__(self, learning_rate=0.001, beta1=0.9, beta2=0.999, epsilon=1e-8):
        self.learning_rate = learning_rate
        self.beta1 = beta1
        self.beta2 = beta2
        self.epsilon = epsilon
        self.m = None
        self.v = None
        self.t = 0
```

在这里，类请求输入学习率、beta 1（第一个动量衰减率）、beta 2（第二个动量衰减率）和 epsilon。此外，它暂时将常数 m 和 v 设置为 None。

**初始化动量向量**

```py
def initialize_moments(self, params):
        self.m = {k: np.zeros_like(v) for k, v in params.items()}
        self.v = {k: np.zeros_like(v) for k, v in params.items()}
```

在这一步中，我们请求一个输入 "params"，一个存储模型参数的字典。在线性回归的情况下，模型参数是权重和偏差，因此我们将期望两个键。

然后，我们初始化两个字典：m，第一个动量向量，它将存储梯度的移动平均值，和 v，第二个动量向量，它将存储梯度的方差。

它们都将有几个键，等于 params 字典中的键的数量（在我们的情况下是两个），每个键将有一个值数组，其长度与 params 中原始键的值相同。在这种情况下，值数组将只存储 0 值，因为我们正在初始化它。

**更新 params 字典**

```py
def update_params(self, params, grads):
        if self.m is None or self.v is None:
            self.initialize_moments(params)

        self.t += 1
        updated_params = {}

        for key in params.keys():
            self.m[key] = self.beta1 * self.m[key] + (1 - self.beta1) * grads[key]
            self.v[key] = self.beta2 * self.v[key] + (1 - self.beta2) * np.square(grads[key])

            m_corrected = self.m[key] / (1 - self.beta1 ** self.t)
            v_corrected = self.v[key] / (1 - self.beta2 ** self.t)

            updated_params[key] = params[key] - self.learning_rate * m_corrected / (np.sqrt(v_corrected) + self.epsilon)

        return updated_params
```

最后一步是 AdamOptimizer 类的核心，它将首先初始化第一和第二动量向量，如果它们尚未初始化。

然后，我们更新 self.t，即时间计数器，它最初在初始化类时设置为 0。然后我们创建一个空的 updated_params 字典，它将存储 Adam 优化后的新模型参数。

最后，我们通过遍历每个参数的 for 循环，在现有的参数上运行 Adam 优化算法。由于这是操作的主要方面，让我们将其分解：

```py
self.m[key] = self.beta1 * self.m[key] + (1 - self.beta1) * grads[key]
self.v[key] = self.beta2 * self.v[key] + (1 - self.beta2) * np.square(grads[key])
```

这两行代码使用**2.1 小节**中定义的公式更新第一和第二动量向量。

```py
m_corrected = self.m[key] / (1 - self.beta1 ** self.t)
v_corrected = self.v[key] / (1 - self.beta2 ** self.t)
```

在这里，我们通过纠正偏差来更新两个向量的值。

```py
updated_params[key] = params[key] - self.learning_rate * m_corrected / (np.sqrt(v_corrected) + self.epsilon)
```

最后，我们计算 Adam 优化并存储新的值在 updated_params 字典中。

现在，虽然这实际上是我们需要 Adam 优化器的全部代码，但如果没有东西可以优化，这将毫无用处。因此，我们将创建一个线性回归类，以便向 Adam 提供一些内容。

```py
# Linear Regression Model
class LinearRegression:
    def __init__(self, n_features):
        """
        Constructor for the LinearRegression class.

        Parameters
        ----------
        n_features : int
            Number of features in the input data.

        Returns
        -------
        None.
        """
        self.weights = np.random.randn(n_features)
        self.bias = np.random.randn()

    def predict(self, X):
        """
        Predicts the target variable given the input data.

        Parameters
        ----------
        X : numpy array
            Input data.

        Returns
        -------
        numpy array
            Predictions.
        """
        return np.dot(X, self.weights) + self.bias
```

这段代码相当直观。然而，如果你想要了解更多关于线性回归的知识，并自称线性回归大师，我强烈推荐你阅读我的关于它的文章，我在那里重新创建了一个比上面定义的更复杂的版本。

> [**线性回归揭秘**](https://ai.plainenglish.io/demystifying-linear-regression-6d0e56ba284b)

最后，我们定义了一个包装类，它将结合 Adam 优化器类和线性回归类：

```py
class ModelTrainer:
    def __init__(self, model, optimizer, n_epochs):
        """
        Constructor for the ModelTrainer class.

        Parameters
        ----------
        model : object
            Model to be trained.
        optimizer : object
            Optimizer to be used for training.
        n_epochs : int
            Number of training epochs.

        Returns
        -------
        None.
        """
        self.model = model
        self.optimizer = optimizer
        self.n_epochs = n_epochs

    def compute_gradients(self, X, y):
        """
        Computes the gradients of the mean squared error loss function
        with respect to the model parameters.

        Parameters
        ----------
        X : numpy array
            Input data.
        y : numpy array
            Target variable.

        Returns
        -------
        dict
            Dictionary containing the gradients for each parameter.
        """
        predictions = self.model.predict(X)
        errors = predictions - y
        dW = 2 * np.dot(X.T, errors) / len(y)
        db = 2 * np.mean(errors)
        return {'weights': dW, 'bias': db}

    def train(self, X, y, verbose=False):
        """
        Runs the training loop, updating the model parameters and optionally printing the loss.

        Parameters
        ----------
        X : numpy array
            Input data.
        y : numpy array
            Target variable.

        Returns
        -------
        None.
        """
        for epoch in range(self.n_epochs):
            grads = self.compute_gradients(X, y)
            params = {'weights': self.model.weights, 'bias': self.model.bias}
            updated_params = self.optimizer.update_params(params, grads)

            self.model.weights = updated_params['weights']
            self.model.bias = updated_params['bias']

            # Optionally, print loss here to observe training
            loss = np.mean((self.model.predict(X) - y) ** 2)
            if epoch % 1000 == 0 and verbose:
                print(f"Epoch {epoch}, Loss: {loss}")
```

这个类的主要目标是迭代多次，给定变量 _n*epochs*，通过 Adam 优化器优化线性回归的参数。

**计算梯度**

```py
def compute_gradients(self, X, y):
        predictions = self.model.predict(X)
        errors = predictions - y
        dW = 2 * np.dot(X.T, errors) / len(y)
        db = 2 * np.mean(errors)
        return {'weights': dW, 'bias': db}
```

在这个课程中，我们最终计算了梯度。实际上，在**2.1 小节**中，这是第二步。在我们定义了一个模型之前，无法计算梯度。因此，这个函数将根据你将提供给 Adam 的模型而变化。由于我们使用的是线性回归，我们只需要计算权重和偏差的梯度。

**训练**

```py
def train(self, X, y, verbose=False):
        for epoch in range(self.n_epochs):
            grads = self.compute_gradients(X, y)
            params = {'weights': self.model.weights, 'bias': self.model.bias}
            updated_params = self.optimizer.update_params(params, grads)

            self.model.weights = updated_params['weights']
            self.model.bias = updated_params['bias']

            loss = np.mean((self.model.predict(X) - y) ** 2)
            if epoch % 1000 == 0 and verbose:
                print(f"Epoch {epoch}, Loss: {loss}")
```

最后，我们创建了 train 方法。正如我们之前提到的，这个类会迭代 _n*epochs*次。在每次迭代中，它计算线性回归产生的权重和偏差的梯度，然后将梯度输入到 Adam 优化器中，并将得到的权重和偏差设置回模型。

* * *

你可以在这里访问完整的代码及其在 Jupyter Notebook 中的实现：

> [**models-from-scratch-python/Adam Optimizer/demo.ipynb at main ·…**](https://github.com/cristianleoo/models-from-scratch-python/blob/main/Adam%20Optimizer/demo.ipynb)

### *3.2 TensorFlow 中的 Adam*

到目前为止，您已经对 Adam 优化器有了很好的理解。既然您知道了它是如何工作的，您实际上可以丢弃上面的代码，因为您可能会使用 Tensorflow 或 PyTorch 的更高效实现，只需几行代码即可。

在这种情况下，我们将使用 TensorFlow，并创建一个具有两层和 64 个节点的简单神经网络。然后，我们将使用 Adam 优化器“编译”模型。在编译优化器时，就是在调整网络的权重以最小化损失。

```py
import tensorflow as tf
import numpy as np

# Generate Sample Data
# For demonstration, we create synthetic data for a regression task
X = np.random.rand(100, 3)  # 100 samples, 3 features
y = X @ np.array([2.0, -1.0, 3.0]) + 1.5  # Linear relationship with some coefficients and bias

# Create the Neural Network
model = tf.keras.Sequential([
    tf.keras.layers.Dense(64, activation='relu', input_shape=(3,)),  # Input layer with 3 inputs
    tf.keras.layers.Dense(64, activation='relu'),  # Another dense layer
    tf.keras.layers.Dense(1)  # Output layer with 1 unit (for regression)
])

# Compile the Model with the Adam Optimizer
model.compile(optimizer=tf.keras.optimizers.Adam(learning_rate=0.001),
              loss='mean_squared_error')  # MSE is typical for regression

# Train the Model
model.fit(X, y, epochs=10)  # Train for 10 epochs as an example
```

## ***4. 优势和挑战***

### *4.1 为什么选择 Adam?*

到目前为止，您已经知道了算法是如何工作的，但您可能仍在思考何时 Adam 是一个好的选择。

**1. 处理稀疏数据** 当处理导致稀疏梯度的数据时，Adam 特别有效。这种情况在具有大型嵌入层的模型中或处理自然语言处理任务中的文本数据时很常见。

**2. 训练大规模模型** Adam 非常适合训练具有大量参数的模型，如深度神经网络。其自适应学习率有助于有效地导航此类模型的复杂优化景观。然而，这并不总是如此，正如我们在将 Adam 应用于线性回归时所见。

**3. 实现快速收敛** 当我们没有太多时间等待收敛发生时，Adam 会提供帮助。这得益于其自适应学习，它保证了比其竞争对手 SGD 更快的收敛速度。

**4. 对于在线和批量训练** Adam 足够灵活，可以用于在线学习场景（模型随着新数据的到来而持续更新）和批量学习。

### *4.2 解决 Adam 的局限性*

虽然 Adam 优化器在许多场景中都是多才多艺且有效的，但有一些挑战和考虑事项需要记住。

**1. 调整超参数** 与其他优化器相比，Adam 对学习率变化的敏感性较低，但选择一个合适的初始学习率仍然至关重要。过高的学习率可能导致不稳定，而过低的学习率可能会减慢训练过程。_β_1（通常为 0.9）和 _β_2（通常为 0.999）的默认值在大多数情况下都很好，但在某些情况下，调整它们可以获得更好的结果。

**2. 处理噪声数据和异常值** 虽然 Adam 通常对噪声数据具有鲁棒性，但极端的异常值或高度噪声的数据集可能会影响其性能。预处理数据以消除或减少异常值的影响可能是有益的。

**3. 选择损失函数** Adam 的效率可能会随着不同的损失函数而变化。确保损失函数与您要解决的问题相匹配，并尝试几种不同的损失函数，以查看哪一种效果最佳。

**4. 计算考虑因素**Adam 通常比简单的梯度下降算法需要更多的内存，因为它为每个参数维护移动平均值。当处理非常大的模型或有限的计算资源时，应考虑这一点。

## 结论

为了有效地利用 Adam，理解其优势和局限性是至关重要的。调整其参数，并关注你的数据和问题的本质，可以帮助你充分发挥其潜力。定期监控和验证是确保优化器表现最佳的关键。记住这些挑战，遵循本文中推荐的最佳实践，你就可以开始尝试使用 Adam 了。

## 参考文献列表

1.  Kingma, D. P., & Ba, J. (2014). Adam: 一种用于随机优化的方法。arXiv 预印本 arXiv:1412.6980。[`arxiv.org/abs/1412.6980`](https://arxiv.org/abs/1412.6980)

1.  Ruder, S. (2016). 梯度下降优化算法概述。arXiv 预印本 arXiv:1609.04747。[`arxiv.org/abs/1609.04747`](https://arxiv.org/abs/1609.04747)

1.  Goodfellow, I., Bengio, Y., & Courville, A. (2016). 深度学习。MIT 出版社。[`www.deeplearningbook.org/`](http://www.deeplearningbook.org/)

* * *

如果你喜欢这篇文章，请考虑点赞，并关注我以获取我的最新帖子更新。我的目标是从头开始重新创建所有最流行的算法，并使机器学习对每个人来说都触手可及。
