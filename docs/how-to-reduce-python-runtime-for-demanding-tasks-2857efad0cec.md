# 如何减少 Python 处理繁重任务的运行时间

> 原文：[`towardsdatascience.com/how-to-reduce-python-runtime-for-demanding-tasks-2857efad0cec`](https://towardsdatascience.com/how-to-reduce-python-runtime-for-demanding-tasks-2857efad0cec)

数据科学家面临的最大挑战之一是处理极大数据集或高度复杂的机器学习/深度学习模型时 Python 代码运行时间过长。许多方法已被证明可以有效提高代码效率，例如降维、模型优化和特征选择——这些都是基于算法的解决方案。另一种应对这一挑战的方法是在某些情况下使用不同的编程语言。在今天的文章中，我不会专注于基于算法的改进代码效率的方法。相反，我将讨论既方便又容易掌握的实际技术。

为了说明，我将使用[在线零售数据集](https://archive.ics.uci.edu/dataset/352/online+retail)，这是一个在 Creative Commons Attribution 4.0 International (CC BY 4.0)许可下的公共数据集。您可以从 UCI 机器学习仓库下载原始的在线零售数据集。该数据集包含在英国注册的非实体店在线零售商在特定期间发生的所有交易数据。目标是训练一个模型来预测客户是否会进行回购，以下 Python 代码用于实现这一目标。

```py
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from itertools import product

# Load dataset from Excel file
data = pd.read_excel('Online Retail.xlsx', engine='openpyxl')

# Data preprocessing
data = data.dropna(subset=['CustomerID'])  
data['InvoiceYearMonth'] = data['InvoiceDate'].astype('datetime64[ns]').dt.to_period('M') 

# Feature Engineering
data['TotalPrice'] = data['Quantity'] * data['UnitPrice']
customer_features = data.groupby('CustomerID').agg({
    'TotalPrice': 'sum',
    'InvoiceYearMonth': 'nunique',  # Count of unique purchase months
    'Quantity': 'sum'
}).rename(columns={'TotalPrice': 'TotalSpend', 'InvoiceYearMonth': 'PurchaseMonths', 'Quantity': 'TotalQuantity'})

# Create the target variable
customer_features['Repurchase'] = (customer_features['PurchaseMonths'] > 1).astype(int)

# Train-test split
X = customer_features.drop('Repurchase', axis=1)
y = customer_features['Repurchase']
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Model training
clf = RandomForestClassifier()
clf.fit(X_train, y_train)

# Define different values for parameters
n_estimators_options = [50, 100, 200]
max_depth_options = [None, 10, 20]
class_weight_options = [None, 'balanced']

# Train the RandomForestClassifier with different combinations of parameters
results = []
for n_estimators, max_depth, class_weight in product(n_estimators_options, max_depth_options, class_weight_options):
    clf = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, class_weight=class_weight, random_state=42)
    clf.fit(X_train, y_train)
    accuracy = clf.score(X_test, y_test)
    results.append((n_estimators, max_depth, class_weight, accuracy))
```

由于处理了 541,909 行数据，运行代码需要一些时间。在电子商务或社交媒体等行业，数据科学家经常处理更大的数据集——有时是数十亿甚至数万亿行数据，具有更多特征。还有结构化和非结构化数据的组合，文本、图像或视频——这些各种类型的数据无疑增加了工作量。因此，应用一些技术来优化代码效率至关重要。我将坚持使用在线零售数据来简化解释。在介绍这些技术之前，我测量了运行整个 Python 脚本、读取在线零售数据和训练机器学习模型所需的时间。

```py
import time

# Function to calculate and print elapsed time
def time_execution(func, *args, **kwargs):
    start_time = time.time()
    result = func(*args, **kwargs)
    elapsed_time = time.time() - start_time
    return result, elapsed_time

# 1\. Full Python code execution timing
def complete_process():
    # Load dataset from Excel file
    data = pd.read_excel('Online Retail.xlsx', engine='openpyxl')

    # Data preprocessing
    data = data.dropna(subset=['CustomerID'])
    data['InvoiceYearMonth'] = data['InvoiceDate'].astype('datetime64[ns]').dt.to_period('M')

    # Feature Engineering
    data['TotalPrice'] = data['Quantity'] * data['UnitPrice']
    customer_features = data.groupby('CustomerID').agg({
        'TotalPrice': 'sum',
        'InvoiceYearMonth': 'nunique',
        'Quantity': 'sum'
    }).rename(columns={'TotalPrice': 'TotalSpend', 'InvoiceYearMonth': 'PurchaseMonths', 'Quantity': 'TotalQuantity'})
    customer_features['Repurchase'] = (customer_features['PurchaseMonths'] > 1).astype(int)

    # Train-test split
    X = customer_features.drop('Repurchase', axis=1)
    y = customer_features['Repurchase']
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

    # Model training with parameter combinations
    results = []
    for n_estimators, max_depth, class_weight in product(n_estimators_options, max_depth_options, class_weight_options):
        clf = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, class_weight=class_weight, random_state=42)
        clf.fit(X_train, y_train)
        accuracy = clf.score(X_test, y_test)
        results.append((n_estimators, max_depth, class_weight, accuracy))

    return results

# Measure total execution time
results, total_time = time_execution(complete_process)
print(f"Total execution time for the entire process: {total_time} seconds")

# 2\. Timing the Excel file reading
def read_excel():
    return pd.read_excel('Online Retail.xlsx', engine='openpyxl')

# Measure time taken to read the Excel file
_, read_time = time_execution(read_excel)
print(f"Time taken to read the Excel file: {read_time} seconds")

# 3\. Timing the model training
def train_model(X_train, y_train):
    results = []
    for n_estimators, max_depth, class_weight in product(n_estimators_options, max_depth_options, class_weight_options):
        clf = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, class_weight=class_weight, random_state=42)
        clf.fit(X_train, y_train)
        accuracy = clf.score(X_test, y_test)
        results.append((n_estimators, max_depth, class_weight, accuracy))
    return results

# Measure time taken to train the model
_, train_time = time_execution(train_model, X_train, y_train)
print(f"Time taken to train the model: {train_time} seconds")
```

![作者截图](img/6680c96a3ff5a703c1e00b62aa6c96fd.png)

作者截图

整个过程需要近 20 秒，其中大约 18 秒用于读取数据文件。

* * *

## 解决方案一：启用 GPU 并设置内存增长

与 CPU 相比，GPU 非常适合处理大型数据集和复杂模型，如深度学习，因为它们支持并行处理。有时，开发者会忘记设置内存增长，这会导致 GPU 在启动时尝试为模型分配所有内存。

那么，内存增长是什么？为什么在使用 GPU 时它如此重要？内存增长是一种机制，允许 GPU 按需增量分配内存，而不是预先保留一大块内存。如果没有设置内存增长，并且模型较大，可能没有足够的可用内存，这可能导致“内存不足”错误。在多个模型同时运行的情况下，一个模型消耗了所有 GPU 内存，阻止其他模型访问 GPU。

简而言之，正确设置内存增长可以启用高效的 GPU 使用，增强灵活性，并提高大数据集和复杂模型训练过程的鲁棒性。在启用 GPU 并设置内存增长后，代码的表现如下：

```py
import tensorflow as tf
from sklearn.model_selection import train_test_split
import pandas as pd
from itertools import product
import time

# Enable GPU and Set Memory Growth
gpus = tf.config.experimental.list_physical_devices('GPU')
if gpus:
    try:
        for gpu in gpus:
            tf.config.experimental.set_memory_growth(gpu, True)
    except RuntimeError as e:
        print(e)

# Function to calculate and print elapsed time
def time_execution(func, *args, **kwargs):
    start_time = time.time()
    result = func(*args, **kwargs)
    elapsed_time = time.time() - start_time
    return result, elapsed_time

# Read Excel File
def read_excel():
    return pd.read_excel('Online Retail.xlsx', engine='openpyxl')

# Complete Process Function
def complete_process():
    # Load dataset from Excel file
    data = read_excel()

    # Data preprocessing
    data = data.dropna(subset=['CustomerID'])
    data['InvoiceYearMonth'] = data['InvoiceDate'].astype('datetime64[ns]').dt.to_period('M')

    # Feature Engineering
    data['TotalPrice'] = data['Quantity'] * data['UnitPrice']
    customer_features = data.groupby('CustomerID').agg({
        'TotalPrice': 'sum',
        'InvoiceYearMonth': 'nunique',
        'Quantity': 'sum'
    }).rename(columns={'TotalPrice': 'TotalSpend', 'InvoiceYearMonth': 'PurchaseMonths', 'Quantity': 'TotalQuantity'})
    customer_features['Repurchase'] = (customer_features['PurchaseMonths'] > 1).astype(int)

    # Train-test split
    X = customer_features.drop('Repurchase', axis=1)
    y = customer_features['Repurchase']
    X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

    # Model training with parameter combinations
    results = []
    n_estimators_options = [50, 100]
    max_depth_options = [None, 10]
    class_weight_options = [None, 'balanced']

    for n_estimators, max_depth, class_weight in product(n_estimators_options, max_depth_options, class_weight_options):
        clf = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, class_weight=class_weight, random_state=42)
        clf.fit(X_train, y_train)
        accuracy = clf.score(X_test, y_test)
        results.append((n_estimators, max_depth, class_weight, accuracy))

    return results

# Measure total execution time
results, total_time = time_execution(complete_process)
print(f"Total execution time for the entire process: {total_time} seconds")

# Measure time taken to read the Excel file
_, read_time = time_execution(read_excel)
print(f"Time taken to read the Excel file: {read_time} seconds")

# Measure time taken to train the model
def train_model(X_train, y_train):
    results = []
    n_estimators_options = [50, 100]
    max_depth_options = [None, 10]
    class_weight_options = [None, 'balanced']

    for n_estimators, max_depth, class_weight in product(n_estimators_options, max_depth_options, class_weight_options):
        clf = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, class_weight=class_weight, random_state=42)
        clf.fit(X_train, y_train)
        accuracy = clf.score(X_test, y_test)
        results.append((n_estimators, max_depth, class_weight, accuracy))

    return results

_, train_time = time_execution(train_model, X_train, y_train)
print(f"Time taken to train the model: {train_time} seconds")
```

![作者截图](img/41779e68936315a1f6d72dd9b63bb9d8.png)

作者截图

训练模型所需的时间显著从 1.9 秒减少到 0.6 秒。但观察到读取 Excel 文件的时间并没有大幅减少。因此，需要另一种技术来提高加载和处理数据的效率——使用数据管道预取进行磁盘 I/O 优化。

***

## 解决方案二：使用数据管道预取进行磁盘 I/O 优化

当读取非常大的数据集时，磁盘输入/输出可能会成为瓶颈。TensorFlow 的`tf.data` API 通过允许异步操作和并行处理，有效地优化了输入管道，并提高了数据加载和处理的效率。这种解决方案减少数据加载和处理时间的原因在于，它通过最小化读取大型数据集相关的延迟，并通过与并行数据处理对齐，创建了一个从磁盘到处理管道的连续、优化的数据流。使用`tf.data`加载`Online Retail.xlsx`数据的更新代码如下：

```py
import time
import pandas as pd
import tensorflow as tf

# Function to calculate and print elapsed time
def time_execution(func, *args, **kwargs):
    start_time = time.time()
    result = func(*args, **kwargs)
    elapsed_time = time.time() - start_time
    return result, elapsed_time

# Function to load and preprocess dataset using tf.data
def load_data_with_tfdata(file_path, batch_size):
    # Define a generator function to yield data from the Excel file
    def data_generator():
        data = pd.read_excel(file_path, engine='openpyxl')
        for _, row in data.iterrows():
            yield dict(row)

    # Create a tf.data.Dataset from the generator
    dataset = tf.data.Dataset.from_generator(
        data_generator,
        output_signature={col: tf.TensorSpec(shape=(), dtype=tf.float32) for col in data.columns}
    )

    # Apply shuffle, batch, and prefetch transformations
    dataset = dataset.shuffle(buffer_size=1000).batch(batch_size).prefetch(tf.data.experimental.AUTOTUNE)

    return dataset

# Load and preprocess dataset using tf.data.Dataset
file_path = 'Online Retail.xlsx'
batch_size = 32
dataset, data_load_time = time_execution(load_data_with_tfdata, file_path, batch_size)
print(f"Time taken to load and preprocess data with tf.data: {data_load_time} seconds")
```

![作者截图](img/6cfd76ad7335de0046907d4faec4bb5b.png)

作者截图

加载数据所需的时间显著从 18 秒减少到 0.05 秒。

正确定义`batch_size`是必要的，因为每一步处理的数据大小会影响内存消耗和计算效率。如果没有设置批大小，它可能默认为 1，这会使数据加载和处理或模型训练非常低效。当设置批大小过大或过小时，可能会导致训练效率低下、内存错误、收敛速度变慢或模型性能不佳。

***

## 结论

GPU 非常适合处理极其庞大的数据集和高度复杂的模型，但如果没有适当的参数设置，其优势几乎无法发挥。启用 GPU 内存增长优化了 GPU 的使用，并防止了内存错误。使用数据管道预取进行磁盘 I/O 优化显著减少了数据加载和处理时间。这些技术共同为克服日常工作中遇到的挑战提供了实用且影响深远的解决方案。
