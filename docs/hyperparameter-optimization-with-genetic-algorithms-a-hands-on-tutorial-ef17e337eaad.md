# 使用遗传算法进行超参数优化——一个动手教程

> 原文：[`towardsdatascience.com/hyperparameter-optimization-with-genetic-algorithms-a-hands-on-tutorial-ef17e337eaad`](https://towardsdatascience.com/hyperparameter-optimization-with-genetic-algorithms-a-hands-on-tutorial-ef17e337eaad)

![Clem Onojeghuo 在 Unsplash 上的图片](img/5cbcdecd817f988935d2804006686d1b.png)

图片由[Clem Onojeghuo](https://unsplash.com/@clemono?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/person-playing-brown-violin-Sgthj0HW6ec?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上提供

这篇文章介绍了一种受遗传领域和自然选择过程启发的优化策略，正如遗传算法的名字所暗示的那样——让我们从现在开始称它们为 GAs。

我们将正式定义遗传算法（GAs）的工作原理，但首先让我们尝试从定性上描述这个过程，它听起来就像自然选择。正如我们从生物学中回忆的那样，自然选择是自然界选择哪些特征将传递给下一代的方式，这导致了逐渐的进化。考虑到这个背景，整体遗传算法过程可以分为 6 个更小的步骤：

1.  **开始某处（"初始化"）：** 假设我们有一个想要解决的问题，而我们实际上并不知道解决方案是什么。我们可以随机地开始一些解决方案，我们将这些解决方案统称为“种群”——然后我们可以后来评估种群中每个个体的解决方案。我们将每个解决方案表示为“染色体”。

1.  **评估现有解决方案（"评估"）：** 现在我们已经从一些随机选择的解决方案开始，我们将测量这些解决方案（或染色体）是好是坏。我们将用于评估每个解决方案的函数将被称为“适应度函数”，每个解决方案的评估结果将被称为“适应度分数”。

1.  **选择：** 由于我们已经为每个解决方案计算了适应度分数，我们将继续选择最好的解决方案。我们将被选中的解决方案称为“父母”，因为我们将使用这些父母来创建下一代解决方案，我们将它们称为“孩子”或“后代”。未被选中的较弱的解决方案将被移除，这与进化中自然选择的工作方式相似。

1.  **繁殖（"交叉"）**：现在你可能已经猜到了，幸存的"父母"将使用他们的"基因"（定义为解决方案的一部分或染色体）来创建下一组解决方案（"孩子"）。正如"交叉"这个名字所暗示的，我们确实结合了两个父母的基因来产生一个"后代"，这将成为下一代的解决方案。这个想法是基于在"选择"步骤中选出的获胜解决方案进行再生，将使我们逐渐接近更好的结果——我们将通过示例中的数据来回顾这种改进趋势！

1.  **变异**：类似于自然界，为了探索更多可能性，一些后代将会有随机的新的变化，这样我们的种群才能继续进化。实际上，这在我们生物基因中也会发生，所以自然系统中有一些随机性，比如我们人类！

1.  **重复（"进化"）**：然后我们使用适应度函数评估新的种群，并重复步骤 2 到 6 多次，以进化并接近更好的解决方案。

现在我们已经了解了整个过程，让我们看看我们如何在 Python 中实现它。我们将使用遗传算法作为超参数优化方法。超参数优化，正如其名所示，是识别最佳超参数组合的过程，以使机器学习模型满足优化函数（即最大化模型的性能，给定研究的数据集）。

让我们在实现过程中更好地理解这一点！

***

## 1. 实现方法

为了实现遗传算法，我们将通过两个示例进行操作——一个简单的示例，以便更好地理解过程，然后是一个更复杂的问题，它是这种优化方法在实际应用中可以用来做什么的更好代表。

### 1.1. 实现方法 - 简单问题

让我们首先定义一个优化问题。然后我们将使用遗传算法寻找优化：

**目标**：当 x 在 0 到 1 之间（包括 0 和 1）时，最大化以下函数：

![图片](img/c6d50a34631ede1aa0a3fdcd28e556e2.png)

这是一个适合优化的函数，因为它在上面的范围内有多个局部最大值或最大值（以及最小值或最小值），所以我们想确保我们的优化策略不会陷入局部最大值。让我们可视化空间以更好地说明这一点：

```py
# import libraries
import numpy as np
import matplotlib.pyplot as plt
import random

def f(x):
    return x * np.sin(10 * np.pi * x) + 1

x_values = np.linspace(0, 1, 500)
y_values = f(x_values)

# visualize
plt.plot(x_values, y_values)
# plt.title("Plot of f(x) = x * sin(10πx) + 1")
plt.xlabel('x')
plt.ylabel('f(x) = x * sin(10πx) + 1')
plt.grid(True)
plt.show()
```

结果：

![图片](img/0dd5b8a9af93c6288c57af07ae9b58ff.png)

如上所示，这个函数在上面的范围内有多个局部最大值，所以让我们看看遗传算法是否能找到一个好的优化路径。请注意，我们实际上并不需要上面导入的"random"库，但由于我们稍后将会使用它，所以我只是添加了它。

让我们从按时间顺序定义 GA 开始：**适应度函数：** 适应度函数是我们评估种群中每个解决方案的方式，因此它将类似于我们为问题定义的目标函数。所以，让我们继续定义相同的函数作为适应度函数：

```py
def fitness_function(x):
    return x * np.sin(10 * np.pi * x) + 1
```

**生成种群：** 如前所述，我们将生成一组随机的解决方案作为第一个“种群”，让我们按照以下方式创建它：

```py
def generate_population(size):
    population = np.random.uniform(low=0.0, high=1.0, size=size)
    return population
```

**适应度分数：** 现在我们有了种群和适应度函数，我们可以继续评估种群中的每个解决方案，这是通过“适应度分数”来衡量的。这个函数基本上只是在我们种群上运行“fitness_function”：

```py
def compute_fitness(population):
    fitness = fitness_function(population)
    return fitness
```

**选择：** 现在是我们模拟自然选择，通过我们的“选择”函数保留好的解决方案并丢弃坏解决方案的时候了。这个函数接收三个变量：种群、适应度分数和父母数量。然后它随机选择种群中的两个成员，比较它们的适应度分数，并保留分数更高的一个进入“父母”列表，这大致就是自然选择的工作方式。

```py
def selection(population, fitness, num_parents):
    parents = []
    for _ in range(num_parents):
        idx1, idx2 = random.sample(range(len(population)), 2)
        if fitness[idx1] > fitness[idx2]:
            parents.append(population[idx1])
        else:
            parents.append(population[idx2])
    return np.array(parents)
```

**交叉：** 如您从 GA 概述中回忆的那样，一旦我们选择了更好的解决方案作为父母，我们就想通过结合两个随机选择的父母来创建后代。下面的函数正是这样做的：

```py
def crossover(parents, offspring_size):
    offspring = []
    for _ in range(offspring_size):
        parent1, parent2 = random.sample(list(parents), 2)
        child = 0.5 * (parent1 + parent2)
        offspring.append(child)
    return np.array(offspring)
```

**变异：** 这个函数给我们的系统增加了一些随机性！回想一下，在自然界中，某些程度的随机性会在基因层面引入。这是我们基因尝试新想法、探索和进化的自然方式。我们也将通过在“变异”过程中向种群中添加一些随机性来复制这个过程：

```py
def mutation(offspring):
    for idx in range(len(offspring)):
        if random.random() < 0.1:
            mutation_value = np.random.uniform(-0.1, 0.1)
            offspring[idx] += mutation_value
            offspring[idx] = np.clip(offspring[idx], 0.0, 1.0)
    return offspring
```

**GA 优化算法：** 现在我们已经定义了 GA 所需的函数，我们可以开始实现我们的 GA 优化了。我们将做一些假设来定义优化的参数。

```py
def genetic_algorithm():
    num_generations = 20
    population_size = 20
    num_parents = 10

    # initialize population
    population = generate_population(population_size)

    # empty list to keep the best outputs in
    best_outputs = []

    # run through natural selection
    for generation in range(num_generations):
        # fitness scores
        fitness = compute_fitness(population)
        best_outputs.append(np.max(fitness))
        print(f"Generation {generation}, Best Fitness: {np.max(fitness):.4f}")

        # selection
        parents = selection(population, fitness, num_parents)

        # crossover
        offspring_size = population_size - parents.shape[0]
        offspring = crossover(parents, offspring_size)

        # mutation
        offspring = mutation(offspring)

        # create new population
        population = np.concatenate((parents, offspring))

    # final population's fitness
    fitness = compute_fitness(population)
    best_match_idx = np.argmax(fitness)
    print("nOptimal Solution:")
    print(f"X = {population[best_match_idx]:.4f}")
    print(f"Fitness = {fitness[best_match_idx]:.4f}")

    # visualize
    plt.plot(best_outputs)
    plt.xlabel("Generation")
    plt.ylabel("Best Fitness")
    plt.title("Fitness over Generations")
    plt.show()

# run the function
genetic_algorithm()
```

![遗传算法在代数上的优化](img/7b1b8d523d804490e49aa944653ead12.png)

遗传算法在代数上的优化

看起来相当不错！查看我们之前看到的图，我们可以看到实际的最大值发生在哪里以及目标函数在那个位置的价值。看起来这种方法是有效的，我们在每一代中都在找到最佳拟合。

现在我们知道了 GA 是如何工作的，让我们继续另一个例子，并将 GA 优化结果与随机搜索进行比较，随机搜索是另一种优化方法。

* * *

## 1.2. 实现 – 神经网络

对于这个例子，我们将使用[Fashion MNIST 数据集](https://github.com/zalandoresearch/fashion-mnist)，它包括 70000 个 28*28 的标签灰度图像，可在[MIT 许可证](https://github.com/zalandoresearch/fashion-mnist)下使用。这个数据集用于基准测试机器学习算法，这使得它非常适合评估我们的优化方法。我们将首先使用遗传算法运行优化，然后使用随机搜索函数运行相同的优化，以便与遗传算法方法进行比较。

### 1.2.1\. 神经网络 – 遗传算法方法

整体方法与我们之前的方法类似，所以为了不提供逐步描述，我将在代码中添加描述性注释。

```py
# import libraries
import tensorflow as tf
from tensorflow import keras

# load fashion mnist dataset
(X_train, y_train), (X_test, y_test) = keras.datasets.fashion_mnist.load_data()

# normalize data
X_train = X_train / 255.0
X_test = X_test / 255.0

# reshape data
X_train = X_train.reshape(-1, 28 * 28)
X_test = X_test.reshape(-1, 28 * 28)

# convert labels to categorical
# there are 10 classes or labels in the data set
y_train = keras.utils.to_categorical(y_train, 10)
y_test = keras.utils.to_categorical(y_test, 10)
```

```py
# step 1 - fitness function
def fitness_function(individual):
    # decode individuals
    neurons = int(individual[0])
    learning_rate = individual[1]
    batch_size = int(individual[2])
    activation = ['relu', 'tanh', 'sigmoid'][int(individual[3])]

    # print hyperparameters for reference
    print(f"Training with neurons: {neurons}, learning_rate: {learning_rate}, batch_size: {batch_size}, activation: {activation}")

    # validate hyperparameters
    if neurons <= 0:
        print("Invalid number of neurons. Setting to 32.")
        neurons = 32
    if learning_rate <= 0:
        print("Invalid learning rate. Setting to 0.001.")
        learning_rate = 0.001
    if batch_size <= 0 or batch_size > len(X_train):
        print(f"Invalid batch size. Setting to 32.")
        batch_size = 32

    # build the model
    model = keras.models.Sequential()
    model.add(keras.layers.Dense(neurons, activation=activation, input_shape=(784,)))
    model.add(keras.layers.Dense(10, activation='softmax'))

    # compile the model
    # using adam as optimizer
    optimizer = keras.optimizers.Adam(learning_rate=learning_rate)
    model.compile(optimizer=optimizer, loss='categorical_crossentropy', metrics=['accuracy'])

    try:
        # train the model for 5 epochs - hopefully won't take long
        history = model.fit(
            X_train, y_train,
            epochs=5,
            batch_size=batch_size,
            validation_data=(X_test, y_test),
            verbose=0
        )
    except Exception as e:
        print(f"An error occurred during model training: {e}")
        return 0  # default fitness value when error

    # validation accuracy of the last epoch
    val_accuracy = history.history['val_accuracy'][-1]
    return val_accuracy
```

```py
# step 2 - generate population
def generate_population(size):
    population = []
    for _ in range(size):
        neurons = random.randint(32, 256)
        learning_rate = 10 ** random.uniform(-4, -1)
        batch_size = random.choice([32, 64, 128])
        activation = random.randint(0, 2)
        individual = [neurons, learning_rate, batch_size, activation]
        population.append(individual)
    return population
```

```py
# step 3 - selection (returns parents)
def selection(population, fitness_scores, num_parents):
    parents = []
    for _ in range(num_parents):
        idx1, idx2 = random.sample(range(len(population)), 2)
        if fitness_scores[idx1] > fitness_scores[idx2]:
            parents.append(population[idx1])
        else:
            parents.append(population[idx2])
    return parents
```

```py
# step 4 - crossover (returns offsprings)
def crossover(parents, offspring_size):
    offspring = []
    for _ in range(offspring_size):
        parent1, parent2 = random.sample(parents, 2)
        crossover_point = random.randint(1, len(parent1)-1)
        child = parent1[:crossover_point] + parent2[crossover_point:]
        offspring.append(child)
    return offspring
```

```py
# step 5 - mutation (adds randomness)
def mutation(offspring):
    for individual in offspring:
        if random.random() < 0.1:
            mutation_index = random.randint(0, len(individual)-1)
            if mutation_index == 0:
                individual[mutation_index] = random.randint(32, 256)
            elif mutation_index == 1:
                individual[mutation_index] = 10 ** random.uniform(-4, -1)
            elif mutation_index == 2:
                individual[mutation_index] = random.choice([32, 64, 128])
            elif mutation_index == 3:
                individual[mutation_index] = random.randint(0, 2)
    return offspring
```

```py
# step 6 - ga optimization
def genetic_algorithm():
    num_generations = 5
    population_size = 10
    num_parents = 5

    global best_accuracies  
    best_accuracies = []    
    average_accuracies = []

    population = generate_population(population_size)
    best_individual = None
    best_accuracy = 0

    for generation in range(num_generations):
        print(f"nGeneration {generation}")

        # evaluate fitness
        fitness_scores = []
        for idx, individual in enumerate(population):
            print(f"Evaluating Individual {idx+1}/{len(population)}")
            accuracy = fitness_function(individual)
            fitness_scores.append(accuracy)
            print(f"Validation Accuracy: {accuracy:.4f}")

            if accuracy > best_accuracy:
                best_accuracy = accuracy
                best_individual = individual

        # record metrics
        best_accuracies.append(max(fitness_scores))
        average_accuracies.append(sum(fitness_scores) / len(fitness_scores))

        # selection
        parents = selection(population, fitness_scores, num_parents)

        # crossover
        offspring_size = population_size - len(parents)
        offspring = crossover(parents, offspring_size)

        # mutation
        offspring = mutation(offspring)

        # next generation of population
        population = parents + offspring

    # final Output
    print("nBest Individual:")
    neurons = int(best_individual[0])
    learning_rate = best_individual[1]
    batch_size = int(best_individual[2])
    activation = ['relu', 'tanh', 'sigmoid'][int(best_individual[3])]
    print(f"Neurons: {neurons}")
    print(f"Learning Rate: {learning_rate}")
    print(f"Batch Size: {batch_size}")
    print(f"Activation Function: {activation}")
    print(f"Best Validation Accuracy: {best_accuracy:.4f}")

    # visualize
    generations = range(1, num_generations + 1)
    plt.figure(figsize=(10, 6))
    plt.plot(generations, best_accuracies, label='Best Accuracy')
    plt.plot(generations, average_accuracies, label='Average Accuracy')
    plt.xlabel('Generation')
    plt.ylabel('Validation Accuracy')
    plt.title('Genetic Algorithm Performance')
    plt.legend()
    plt.show()
```

```py
# run the function
import time

t1 = time.time()

genetic_algorithm()

t2 = time.time()
elapsed_time = t2-t1
print(f"GA optimization took {round(elapsed_time/60, 1)} minutes.")
```

结果：

![遗传算法优化结果](img/4416be90b40b1eec0b253dc43d48a46c.png)

遗传算法优化结果

上述遗传算法优化在我的笔记本电脑上大约花费了 4.5 分钟。比最终结果更有趣的是上面的可视化。正如您所看到的，遗传算法通过自然选择过程，保留获胜成员并丢弃其余成员，在每一步都在学习，因此随着迭代次数的增加，它通过提高平均准确率而越来越接近最佳解。

现在我们已经得到了上述结果，让我们使用随机搜索方法实现相同的优化问题，并比较结果。

### 1.2.2\. 神经网络 – 随机搜索方法

随机搜索是一种流行且简单有效的优化方法。我在下面的单独帖子中详细讨论了这种方法：

> [**超参数优化 – 网格搜索、随机搜索和贝叶斯优化的介绍与实现**](https://towardsdatascience.com/hyperparameter-optimization-intro-and-implementation-of-grid-search-random-search-and-bayesian-b2f16c00578a)

在当前帖子中，我不会深入细节，但一般来说，随机搜索会查看“搜索空间”，即所有超参数的值构成的优化任务中的宇宙，然后随机选择一组超参数并计算随机选择集的目标函数。然后它简单地根据目标函数选择最佳组合。重要的是，与遗传算法不同，随机搜索不从每次迭代中学习，而是每次都从头开始并随机选择参数。因此，如果在随机选择中运气好，它可以找到一个非常好的组合，但在更复杂的搜索空间中，例如这个例子，找到好组合的可能性会降低。另一方面，由于随机搜索只需要计算固定次数的目标函数，而不像遗传算法那样通过迭代学习，因此它可能非常节省计算资源。所以总的来说，每种方法都有其优缺点。

让我们实现随机搜索方法并查看结果

```py
def random_search(num_trials):
    best_accuracy = 0
    best_params = None
    accuracies = []

    for i in range(num_trials):
        neurons = random.randint(32, 256)
        learning_rate = 10 ** random.uniform(-4, -1)
        batch_size = random.choice([32, 64, 128])
        activation = random.randint(0, 2)
        individual = [neurons, learning_rate, batch_size, activation]
        print(f"Trial {i+1}/{num_trials}")
        accuracy = fitness_function(individual)
        accuracies.append(accuracy)
        print(f"Validation Accuracy: {accuracy:.4f}")
        if accuracy > best_accuracy:
            best_accuracy = accuracy
            best_params = individual

    print("nBest Parameters from Random Search:")
    print(f"Neurons: {best_params[0]}")
    print(f"Learning Rate: {best_params[1]}")
    print(f"Batch Size: {best_params[2]}")
    print(f"Activation Function: {['relu', 'tanh', 'sigmoid'][int(best_params[3])]}")
    print(f"Best Validation Accuracy: {best_accuracy:.4f}")

    # Plotting
    trials = range(1, num_trials + 1)
    plt.figure(figsize=(10, 6))
    plt.plot(trials, accuracies, marker='o')
    plt.xlabel('Trial')
    plt.ylabel('Validation Accuracy')
    plt.title('Random Search Performance')
    plt.show()
```

```py
# run the function, tracking time
t1 = time.time()

random_search(num_trials=10)

t2 = time.time()
elapsed_time = t2-t1
print(f"Random Search optimization took {round(elapsed_time/60, 1)} minutes.")
```

结果：

![随机搜索优化结果](img/1ed67daa081831908253c2d7b801ed1c.png)

随机搜索优化结果

如您所见，随机搜索可能会得到好的结果，也可能得到差的结果，因为它只是随机选择超参数。使用遗传算法，我们成功在 4.5 分钟内达到了 0.880 的准确率，而随机搜索在不到一分钟内达到了 0.866。这两种方法的选择取决于要解决的问题和商业考虑。例如，如果优化将影响大量用户，我们可能愿意支付遗传算法优化更高的计算成本以获得更好的结果。另一方面，如果我们对找到最佳结果不是非常敏感，随机搜索可能是一个不错的选择，而且它运行得也更快。

* * *

在这篇文章中，我们介绍了遗传算法作为一种超参数优化方法。我们描述了这些算法是如何受到自然选择——一种保留胜者并丢弃其余者的迭代方法——的启发。然后我们为两个示例实现了这种方法，一个是简单的，另一个更复杂，然后比较了复杂示例与随机搜索的性能。我们最后回顾了使用遗传算法在计算成本远高于随机搜索的情况下找到更好优化的权衡。

* * *

## 感谢阅读！

如果您觉得这篇文章有帮助，请[在 Medium 上关注我](https://towardsdatascience.com/@fmnobar)并[订阅](https://towardsdatascience.com/@fmnobar/subscribe)以接收我的最新文章！

（除非另有说明，所有图片均为作者提供。）
