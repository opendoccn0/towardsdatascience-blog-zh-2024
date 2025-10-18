# 解决蝴蝶效应：使用集合卡尔曼滤波进行数据同化

> 原文：[`towardsdatascience.com/addressing-the-butterfly-effect-data-assimilation-using-ensemble-kalman-filter-9883d0e1197b`](https://towardsdatascience.com/addressing-the-butterfly-effect-data-assimilation-using-ensemble-kalman-filter-9883d0e1197b)

![来源：https://unsplash.com/](img/936288f8337890e4df2620c78d1371cc.png)

来源：[`unsplash.com/`](https://unsplash.com/)

## 1. 快速入门：为什么需要数据同化

许多现实世界的动力系统都是混沌的，其中初始条件的小变化会导致后续状态的重大差异。这种现象也称为蝴蝶效应，使得程序化的物理模型难以准确预测系统行为。数据同化通过将观测值整合到模型状态估计中解决了这个问题。它通常应用于时间序列预测问题，尤其是在天气预报等物理系统模型中。集合卡尔曼滤波（EnKF）是一种在数据同化中广泛使用的算法，它具有优雅的理论和简单的实现，从科学到工业都获得了普及。

![数据同化的示意图。来源：作者。](img/5c12b1e927d01b9c1e28397918194f79.png)

数据同化的示意图。来源：作者。

这篇文章作为 EnKF 的教程，将介绍 EnKF 的基本数学，提供逐步的代码，并展示使用玩具案例的实际应用。教程的结构如下：

+   **1. 快速入门：为什么需要数据同化**

+   **2. 前提条件**

+   **3. 问题概述**

+   **4. EnKF 是如何工作的**

+   **5. EnKF 实现**

+   **6. 案例研究**

+   **7. 总结**

+   **8. 进一步阅读**

## 2. 前提条件

对大学水平的统计学和线性代数有基本理解就足够了。如果你只对测试算法感兴趣，可以自由跳过数学部分。需要具备 Python 和 NumPy 的使用经验。代码仓库可以在[`github.com/YANGOnion/python-data-assimilation-tutorial`](https://github.com/YANGOnion/python-data-assimilation-tutorial)找到。

## 3. 问题概述

本教程以降雨径流模型作为案例研究，这是一个典型的时间序列预测问题。模型被简化为一个桶，其中存储首先接收降雨输入并经历蒸发损失，然后根据存储水平释放径流。降雨和蒸发速率是系统的“外部输入”，水存储是系统状态，径流是可观测的输出。

![桶型降雨径流模型的示意图。来源：作者。](img/fe7ef364f5313dc9768b216d73ad6192.png)

桶型降雨径流模型的示意图。来源：作者。

由于模型在捕捉复杂现实世界过程中的能力有限，模拟状态和真实状态之间存在差异，这些差异随后转移到输出残差中。数据同化通过根据实时输出观测值调整状态值来帮助提高输出变量的模拟。在本教程中，我们手动生成系统的“地面真实”数据，并将其与模拟数据和同化数据进行比较，旨在展示 EnKF 所取得的改进。

![数据同化的优势。来源：作者。](img/71ba8cdd0cd20c26778047fc9fc50c88.png)

数据同化的优势。来源：作者。

## 4. 如何 EnKF 工作

### 4.1. 卡尔曼滤波的贝叶斯解释

数据同化确定模型状态应根据观测到的模型输出更新多少。听起来熟悉吗？它实际上与贝叶斯推理的思想一致。根据贝叶斯定理：

![图片](img/601bfc3346420dd6b47b1591cddea83e.png)

其中 **x** 是模型状态，**y** 是模型输出。模拟模型由两个函数组成，状态转换模型 *m* 和观测算子 *h*：

![图片](img/b59a973e564e3f9fb4bf24ea16cdee3a.png)

使用高斯先验分布 *p*(**x**) 和似然 *p*(**y|x**)，我们有：

![图片](img/6cd48069ee00649eb8a4121144f122d0.png)

后验分布可以推导为：

![图片](img/abcb1ba4fb1e0380b59f706a194620f5.png)

在这里，卡尔曼增益 **K** 平衡了我们信任模型的程度与观测的程度。上述更新模型状态 **x** 的过程称为卡尔曼滤波（KF）。

### 4.2. 集合卡尔曼滤波

卡尔曼滤波（KF）有两个主要限制：（1）如果模型状态具有极高的维度，我们必须存储一个大的 **x** 协方差矩阵并进行密集的矩阵乘法。（2）如果观测算子 *h* 是非线性的，**y** 的方差和 **x** 与 **y** 之间的协方差无法显式计算。EnKF 通过使用模型状态的蒙特卡洛采样来解决这两个问题。EnKF 过程如下：

+   **初始化：** 创建模型状态集合并收集观测值：

![图片](img/b8f0f384c2c9509b56e998cc5bcb25bf.png)

+   **预测步骤：** 将每个集合成员通过状态转换传播以获得先验模型状态，然后计算相应的输出：

![图片](img/eecb6649a64be9019f7cf65bdefbbc6b.png)

+   **观测更新：** 计算卡尔曼增益 **K**：

![图片](img/c02f583e1da00458359e3aa9ac9d4bdb.png)

+   **分析步骤：** 更新集合成员，得到后验模型状态：

![图片](img/5f8a0b955c3697232becec4384fb6582.png)

+   **迭代：** 初始化下一个 EnKF 时间步的集合：

![图片](img/c34c5e51362dd8f5489c13b5af453e47.png)

由于协方差矩阵是从少量数据中经验计算得出的，因此 EnKF 避免了大量数据存储和代数计算。此外，EnKF 放宽了 KF 方法中对线性观测算子的要求。

## 5. EnKF 实现

首先导入必要的库：

```py
import numpy as np
from numpy.typing import NDArray
from typing import Tuple
import matplotlib.pyplot as pltpy
```

### 5.1. EnKF 更新步骤

在 EnKF 更新步骤中，使用上一步骤的状态后验集合和当前步骤的观测来更新当前状态集合。我们定义一个函数来处理此更新过程：

```py
def enkf_update(ensemble: NDArray[Tuple[float, float]],
                observation: NDArray[float],
                model: callable,
                obs_operator: callable,
                R: NDArray[Tuple[float, float]],
                **kwargs
                ) -> NDArray[Tuple[float, float]]:
    '''
    :param ensemble: (ensemble_size, state_dim)
    :param observation: (y_dim, )
    :param model: state transition
    :param obs_operator: observation operator
    :param R: (y_dim, y_dim)
    :param kwargs: external input for the state transition model
    :return: updated ensemble
    '''
    # Forecast step
    forecast_ensemble = np.array([model(state, **kwargs) for state in ensemble])
    H_ensemble = np.array([obs_operator(state) for state in forecast_ensemble])

    # Compute the empirical covariance
    P_f_xy = (forecast_ensemble - forecast_ensemble.mean(axis=0)).T @ (H_ensemble - H_ensemble.mean(axis=0)) / (forecast_ensemble.shape[0] - 1)
    P_f_yy = np.cov(H_ensemble.T)

    # Kalman gain
    K = P_f_xy @ np.linalg.inv(P_f_yy + R)

    # Analysis step
    update_ensemble = np.empty_like(ensemble)
    for i in range(ensemble.shape[0]):
        innovation = observation - H_ensemble[i]
        update_ensemble[i] = forecast_ensemble[i] + K @ innovation

    return update_ensemble
```

### 5.2. EnKF 循环

在时间序列预测问题中，例如降雨径流建模，EnKF 在每个时间步长上连续运行，使用上一时间步更新的状态集合。以下函数在一个时间段内执行 EnKF，并返回所有时间步长的更新状态集合。

```py
def enkf_loop(initial_ensemble: NDArray[Tuple[float, float]],
              observations_y: NDArray[Tuple[float, float]],
              R: NDArray[Tuple[float, float]],
              model: callable,
              obs_operator: callable,
              model_input: dict[str, NDArray[Tuple[float, float]]],
              inflation_noise_std: float
              ) -> NDArray[Tuple[float, float, float]]:
    '''
    :param initial_ensemble: (ensemble_size, state_dim)
    :param observations_y: (time_steps, y_dim)
    :param R: (y_dim, y_dim)
    :param model: state transition
    :param obs_operator: observation operator
    :param model_input: dict of (time_steps, input_dim), external input for the state transition model
    :param inflation_noise_std: standard deviation of inflation noise
    :return: updated ensemble results (time_steps, ensemble_size, state_dim)
    '''
    ensemble = initial_ensemble.copy()
    ensemble_history = []
    for t in range(time_steps):
        observation = observations_y[t]
        step_model_input = {k: v[t] for k, v in model_input.items()}
        ensemble = enkf_update(
            ensemble=ensemble,
            observation=observation,
            model=model,
            obs_operator=obs_operator,
            R=R,
            **step_model_input
        )
        # Add inflation noise to avoid ensemble collapse
        ensemble += np.random.normal(0, inflation_noise_std, size=ensemble.shape)
        ensemble_history.append(ensemble.copy())
    ensemble_history = np.array(ensemble_history)
    return ensemble_history
```

注意，我们在更新的集合中添加了某些随机性，即“膨胀噪声”，这防止了集合因协方差低估的传播而随着时间的推移坍缩到狭窄的范围。

## 6. 案例研究

### 6.1. 数据生成

首先，我们定义函数来生成降雨径流建模案例中状态和输出观测的合成“真实值”。函数`true_state_transition`是模型*m*的真实系统过程，`true_observation_operator`是生成具有测量噪声的观测的真实系统过程*h*。这些函数在同化过程中是不可见的。

```py
def true_state_transition(states: NDArray[float], rainfall: NDArray[float], evap_coeff: NDArray[float]) -> NDArray[
    float]:
    '''
    :param states: (state_dim, )
    :param rainfall: (state_dim, )
    :param evap_coeff: (state_dim, )
    :return: (state_dim, )
    '''
    updated_states = states + rainfall - evap_coeff * states
    updated_states = np.maximum(updated_states, 0)  # Ensure non-negative states
    updated_states = np.minimum(updated_states, 50)  # Maximum state
    return updated_states

def true_observation_operator(states: NDArray[float], measure_noise_std: float) -> NDArray[float]:
    '''
    :param states: (state_dim, )
    :return: (y_dim, )
    '''
    # Non-linear relationship
    y = np.array([(states.clip(0) ** 0.5).sum()])
    y += np.random.normal(0, measure_noise_std, size=len(y))
    return *
```

在降雨径流建模案例中，我们还有模拟模型*m*（`state_transition`）和*h*（`observation_operator`）。这些模型近似系统过程，并受到代表性误差的影响。这意味着，它们模拟的状态和输出变量与由`true_state_transition`和`true_observation_operator`生成的真实值存在一定的差异。

```py
def state_transition(states: NDArray[float], rainfall: NDArray[float], evap_coeff: NDArray[float]) -> NDArray[float]:
    updated_states = states ** 0.99 * 1.01 + rainfall * 1.02 - evap_coeff * states
    updated_states = np.maximum(updated_states, 0)  # Ensure non-negative states
    updated_states = np.minimum(updated_states, 50)  # Maximum state
    return updated_states

def observation_operator(states: NDArray[float]) -> NDArray[float]:
    y = np.array([(states.clip(0) ** 0.5).sum()])
    return y
```

使用这些函数和合成外部输入——降雨数据（`rainfall_data`）和蒸发率（`evap_coef_data`）——以下代码生成了真实模型状态（`true_states`）和输出观测（`observations_y`），以及模拟模型状态（`sim_states`）和输出（`simulations_y`）。

```py
def generate_data(time_steps: int, state_dim: int, measure_noise_std: float):
    rainfall_data = np.random.uniform(0, 20, size=(time_steps, state_dim))
    rainfall_data = (rainfall_data - 10).clip(min=0)
    evap_coef_data = np.random.uniform(0.05, 0.1, size=state_dim)
    evap_coef_data = np.repeat(evap_coef_data[:, None], time_steps, axis=1).T

    # Initialize variables
    true_state_list = [np.random.uniform(20, 40, size=state_dim)]  # Initial true state
    sim_state_list = [np.random.uniform(20, 40, size=state_dim)]  # Initial simulated state

    # Simulate true states and observations
    obs_y_list = []
    sim_y_list = []
    for t in range(time_steps):
        # Synthetic true states and simulated states
        true_state = true_state_transition(true_state_list[-1], rainfall_data[t], evap_coef_data[t])
        true_state_list.append(true_state)
        sim_state = state_transition(sim_state_list[-1], rainfall_data[t], evap_coef_data[t])
        sim_state_list.append(sim_state)
        # Synthetic observations and output simulations
        obs_y = true_observation_operator(true_state, measure_noise_std)
        obs_y_list.append(obs_y)
        sim_y = observation_operator(sim_state)
        sim_y_list.append(sim_y)

    true_states = np.array(true_state_list)
    sim_states = np.array(sim_state_list)
    observations_y = np.array(obs_y_list)
    simulations_y = np.array(sim_y_list)

    return rainfall_data, evap_coef_data, true_states[1:], sim_states[1:], observations_y, simulations_y

# Generate data
state_dim = 3
y_dim = 1
time_steps = 50
measure_noise_std = .5  # synthetic measurement error
rainfall_data, evap_coef_data, true_states, sim_states, observations_y, simulations_y = generate_data(time_steps, state_dim, measure_noise_std)
```

### 6.2. EnKF 应用

我们选择集合大小为 30，并使用随机初始化的集合运行 EnKF，以获取所有时间步长的模型状态更新集合：

```py
ensemble_size = 30
inflation_noise_std = 1.0  # synthetic inflation noise

# Initialization and data preparation
R = np.diag(np.repeat(measure_noise_std ** 2, y_dim))
initial_ensemble = np.random.uniform(10, 50, size=(ensemble_size, state_dim))
model = state_transition
obs_operator = observation_operator
model_input = {
    "rainfall": rainfall_data,
    "evap_coeff": evap_coef_data
}

# Run EnKF
ensemble_history = enkf_loop(initial_ensemble, observations_y, R, model, obs_operator, model_input, inflation_noise_std)
```

### 6.3. 评估

最后，我们分别比较了真实值与模拟值和同化值，对于模型状态和输出变量。以下两个图表明，真实值比纯模拟值更接近同化值，证明了 EnKF 在改进径流建模中的有效性。没有 EnKF，模拟状态和真实状态之间的微小差异会随着时间的推移而放大，这说明了明显的“蝴蝶效应”。

```py
# Plot state results
posterior_mean_ensembles = ensemble_history.mean(axis=1)
ci_lower = np.percentile(ensemble_history, 2.5, axis=1)
ci_upper = np.percentile(ensemble_history, 97.5, axis=1)
colors = plt.cm.viridis(np.linspace(0, 1, state_dim))
plt.figure(figsize=(12, 6))
for i in range(state_dim):
    plt.plot(true_states[:, i], label=f"True State {i + 1}", color=colors[i])
    plt.plot(sim_states[:, i], label=f"Simulated State {i + 1}", linestyle="dotted", color=colors[i])
    plt.plot(posterior_mean_ensembles[:, i], label=f"Posterior Mean State {i + 1}", linestyle="dashed", color=colors[i])
    plt.fill_between(range(time_steps), ci_lower[:, i], ci_upper[:, i], alpha=0.2, label=f"95% CI {i + 1}", color=colors[i])
plt.xlabel("Time Steps")
plt.ylabel("State Values")
plt.title("Model States during EnKF")
plt.legend()
plt.show()
```

![案例研究中模型状态轨迹（真实与模拟与同化）的图。来源：作者。](img/ca09c718a0199b6ad13c76e0d5a7c1d6.png)

案例研究中模型状态轨迹（真实与模拟与同化）。来源：作者。

```py
# Plot output y results
posterior_y = np.zeros((time_steps, ensemble_size, y_dim))
for t in range(time_steps):
    for i in range(ensemble_size):
        posterior_y[t, i] = observation_operator(ensemble_history[t][i])
posterior_mean_y = posterior_y.mean(axis=1)
ci_lower_y = np.percentile(posterior_y, 2.5, axis=1)
ci_upper_y = np.percentile(posterior_y, 97.5, axis=1)
colors = plt.cm.viridis(np.linspace(0, 1, y_dim))
plt.figure(figsize=(12, 6))
for i in range(y_dim):
    plt.plot(observations_y[:, i], label=f"Observation y {i + 1}", color=colors[i])
    plt.plot(simulations_y[:, i], label=f"Simulation y {i + 1}", linestyle="dotted", color=colors[i])
    plt.plot(posterior_mean_y[:, i], label=f"Posterior Mean y {i + 1}", linestyle="dashed", color=colors[i])
    plt.fill_between(range(time_steps), ci_lower_y[:, i], ci_upper_y[:, i], alpha=0.2, label=f"95% CI {i + 1}", color=colors[i])
plt.xlabel("Time Steps")
plt.ylabel("Observation Values")
plt.title("Output Variable during EnKF")
plt.legend()
plt.show()
```

![案例研究中模型输出轨迹（真实与模拟与同化）的图。来源：作者。](img/daa10a7b1a8f99bad91d2bcaaec49b00.png)

案例研究中模型输出轨迹（真实与模拟与同化）。来源：作者。

## 7. 摘要

数据同化有助于解决动态系统物理模拟中的“蝴蝶效应”。通过这篇帖子，你已经学到了集合卡尔曼滤波背后的数学原理，并将其应用于解决少于 200 行代码的简单数据同化问题。鼓励你将模拟模型替换为你自己研究领域中的模型，即使它们是高度复杂的物理模型。你还可以在更实际的场景中玩转代码，例如多个输出变量和缺失观测。

EnKF 并非数据同化中的唯一赢家。未来的教程将探索其他优雅的算法，例如变分数据同化。请关注我的[Medium](https://medium.com/@yangwconion)以获取未来文章的更新。

## 8. 进一步阅读

+   [集合卡尔曼滤波](https://en.wikipedia.org/wiki/Ensemble_Kalman_filter)

+   [`earth.esa.int/eogateway/documents/20142/3016005/EO-Summer-School-6-4D-Var-and-incremental-4D-Var.pdf`](https://earth.esa.int/eogateway/documents/20142/3016005/EO-Summer-School-6-4D-Var-and-incremental-4D-Var.pdf)

+   [`www.met.reading.ac.uk/~darc/training/ecmwf_collaborative_training/EnKF_Lecture1_Sanita.pdf`](https://www.met.reading.ac.uk/~darc/training/ecmwf_collaborative_training/EnKF_Lecture1_Sanita.pdf)
