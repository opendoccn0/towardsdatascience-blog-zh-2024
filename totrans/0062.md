# 提高 Python 代码效率和简化复杂工作流程的强大功能

> 原文：[`towardsdatascience.com/a-powerful-feature-for-boosting-python-code-efficiency-and-streamlining-complex-workflows-f6bfafd87336`](https://towardsdatascience.com/a-powerful-feature-for-boosting-python-code-efficiency-and-streamlining-complex-workflows-f6bfafd87336)

Python 通过其强大的循环处理重复任务、自动化流程和实现复杂算法的能力相当显著。为了帮助 Python 爱好者全面理解循环并在各种场景中熟练使用，本文将涵盖我认为重要的 Python 循环的关键特性、用户常犯的常见错误以及如何避免它们。我还会分享实际示例，展示 Python 循环如何通过简化流程和提高代码效率来增强典型的预测建模项目。

* * *

## Python 循环的类型

在深入了解 Python 循环的关键特性之前，了解各种类型的 Python 循环非常重要，因为它们是今天主题的基础。Python 提供两种主要的循环类型：**for 循环**和**while 循环**。

### For 循环

**for 循环**遍历一系列项目，如列表或字典，并对集合中的每个元素执行一段代码。以下是 for 循环的语法：

```py
d = {"a": 1, "b": 2, "c": 3}
for key in d: 
    print(key)
```

### While 循环

**while 循环**会在给定的条件保持为真时继续执行。以下是 while 循环的语法：

```py
i=0
while i < 4:
    print(i)
    i= i +1
```

虽然上述代码通常可以重写为更简洁的**for 循环**，但在需要反复检查条件是否满足时，**while 循环**非常有用。

* * *

## Python 循环的重要特性

Python 循环是提高代码效率和自动化任务的有力工具。它们有一些独特的特性，其他主流语言所缺乏，并且在与某些 Python 特定对象一起工作时脱颖而出。以下，我将介绍使 Python 循环如此有效的顶级特性。

### 可选的 Else 块

Python 循环可以包含一个可选的`else`子句，而大多数其他主流语言如 Java、C++、JavaScript、C#、Go 等，没有与 Python 的`loop-else`结构等效的功能。在这些语言中，通常需要使用标志变量或额外的逻辑来实现相同的功能。

Python 中的`else`块仅在`for`循环完成迭代或`while`循环因条件变为假而终止后运行。这个特性允许开发者处理循环在没有中断的情况下完成的情况，并使代码更清晰。以下是分别在 for 循环和 while 循环中使用`else`子句的方法：

```py
for i in range(5):
    print(i)
else:
    print("For Loop completed")
```

```py
i=0
while i < 5: 
    print(i)
    i += 1 
else:
    print('While Loop completed')
```

### Break、Continue 和 Pass 语句

虽然`break`、`continue`和`pass`语句不是 Python 独有的，但与`else`子句结合使用时，可以创建独特的控制流程。

`break`语句立即退出循环：

```py
for i in (0, 1, 2): 
    print(i)
    if i == 3: 
        break
else:
    print("Loop completed without breaking")
```

`continue` 语句跳过当前迭代的剩余部分，并继续下一个迭代：

```py
for i in (1, 2, 3, 4, 5): 
    if i == 3:
        continue 
    print(i)
```

`pass` 语句什么都不做，充当占位符，这在语句在语法上需要但不需要执行任何操作时非常有用：

```py
for i in range (5):
    pass
```

### Python 中的 Duck Typing 循环

**Duck typing** 允许 Python 检查对象是否按预期行为，而不是显式验证其类型。因此，此功能提供了处理不同数据类型的灵活性，并使循环更加通用。

```py
# Function to iterate items
def print_items(iterable):
    for item in iterable:
        print(item)

# List
print("Iterating over a list:")
print_items([1, 2, 3])

# Tuple
print("nIterating over a tuple:")
print_items((4, 5, 6))

# Set
print("nIterating over a set:")
print_items({7, 8, 9})

# Dictionary 
print("nIterating over a dictionary:")
print_items({'a': 1, 'b': 2, 'c': 3})

# String
print("nIterating over a string:")
print_items("Python")

# Custom iterable object
class CustomIterable:
    def __init__(self, data):
        self.data = data

    def __iter__(self):
        return iter(self.data)

print("nIterating over a custom iterable:")
custom_obj = CustomIterable([10, 11, 12])
print_items(custom_obj)

# Generator
def number_generator(n):
    for i in range(n):
        yield i

print("nIterating over a generator:")
print_items(number_generator(3))
```

上面的示例演示了循环可以遍历任何可迭代对象。这些对象包括内置类型，如列表、元组、集合、字典、字符串，以及实现了 `__iter__()` 或 `__getitem__()` 方法的用户定义对象，以及生成器函数。有关生成器函数的更多详细信息，请参阅我的另一篇文章，*数据科学家如果不能掌握这些函数就无法在 Python 中出色表现*。

> [**数据科学家如果不能掌握这些函数就无法在 Python 中出色表现**](https://towardsdatascience.com/data-scientists-cant-excel-in-python-without-mastering-these-functions-517dae1f0c37)

### Python 中的 `enumerate` 函数循环

Python 的 `enumerate` 函数允许开发者同时遍历列表的元素及其索引。这种功能使得他们能够在迭代过程中跟踪元素的位置：

```py
for index, value in enumerate(['a', 'b', 'c']):
    print(f"Index {index}: {value}")
```

### Python 中的 `zip` 函数循环

Python 中的 `zip` 函数循环可以并行遍历多个序列。这对于处理需要一起处理的数据集或列表非常有用：

```py
# Define two lists: names and ages
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]

# Use zip() to iterate over both lists simultaneously
for name, age in zip(names, ages):
    print(f"{name} is {age} years old")
```

### 嵌套循环

嵌套循环是另一个循环内部的循环。在 Python 中，内循环会在外循环的每次迭代中完全执行。嵌套循环在需要处理多维数据（如二维数组）或需要执行多级迭代重复任务时非常有用。

```py
# Create a 3x3 multiplication table
for i in range(1, 4): 
    for j in range(1, 4): 
        product = i * j
        print(f"{i} x {j} = {product}", end="t")
    print() 
```

### 循环推导式

循环推导式（如列表、集合或字典推导式）提供了一种简洁的方法，通过一行代码创建这些数据结构，该代码包含一个循环和可选的条件逻辑。

你可以使用循环推导式创建列表、集合或字典：

```py
# List comprehension with condition
even_squares = [x**2 for x in range(10) if x % 2 == 0]
print("Even squares:", even_squares)

# Set comprehension
unique_squares = {x**2 for x in range(-5, 5)}
print("Unique squares:", unique_squares)
```

你还可以创建嵌套循环推导式：

```py
# Nested list comprehension (creating a 3x3 matrix)
matrix = [[i*3 + j + 1 for j in range(3)] for i in range(3)]
print("3x3 Matrix:")
for row in matrix:
    print(row)
```

* * *

## Python 循环中的常见错误

在多年的 Python 循环使用经验中，我已识别出开发者在尝试使用循环解决问题时经常犯的几个常见错误。

### 在 `while` 循环中缺少循环条件

```py
# Problematic example:
count = 0
while count < 5:
    print(count)

# Fixed version:
count = 0
while count < 5:
    print(count)
    count += 1 
```

### 不使用复制更改列表

```py
# Problematic example:
my_list = [1, 2, 3, 4, 5]
for i in my_list:
    if i % 2 == 0:
        my_list.remove(i)  

print(my_list)  

# Fixed version:
my_list = [1, 2, 3, 4, 5]
for i in my_list[:]:  
    if i % 2 == 0:
        my_list.remove(i)

print(my_list) 
```

### 在函数循环中使用可变默认参数

```py
# Problematic example:
def add_item(item, items=[]):
    items.append(item)
    return items

print(add_item(1))  
print(add_item(2))  

# Fixed version:
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

print(add_item(1))  
print(add_item(2)) 
```

### 过度使用 `range`

```py
# Problematic example:
fruits = ['apple', 'banana', 'cherry']
for i in range(len(fruits)):
    print(fruits[i])  

# Fixed version:
fruits = ['apple', 'banana', 'cherry']
for fruit in fruits:
    print(fruit) 
```

* * *

## 在预测建模中应用 Python 循环

Python 循环在构建预测模型（或其他类型的模型）的各个步骤中被广泛使用，这减少了手动工作量，并使代码更易于阅读和维护，从而显著提高效率。我将通过一个项目示例来展示循环如何提高代码效率。

对于这个演示，我将使用来自 UCI 机器学习仓库的银行营销数据集。您可以在此处检查有关数据集的所有信息并下载数据[这里](https://archive.ics.uci.edu/dataset/222/bank+marketing)。此数据集受 Creative Commons Attribution 4.0 International (CC BY 4.0)许可协议的许可，允许用于任何目的的共享和改编，前提是给予适当的信用。

银行营销数据集包含 16 个特征和一个二元目标变量，该变量表示客户是否订阅了定期存款。由于这是一个分类问题，我将使用随机森林模型来预测结果。

要开始项目，我们需要导入所有必要的库并下载数据。

```py
# import libraries
import pandas as pd
import numpy as np
import io
import requests
from zipfile import ZipFile
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import OneHotEncoder, StandardScaler
from sklearn.ensemble import RandomForestClassifier
from imblearn.over_sampling import SMOTE  
from sklearn.feature_selection import SelectFromModel
import matplotlib.pyplot as plt
from sklearn.metrics import accuracy_score, classification_report

# Download the data
url = "https://archive.ics.uci.edu/static/public/222/bank+marketing.zip"
response = requests.get(url)

# Open the dataset
with ZipFile(io.BytesIO(response.content)) as outer_zip:
    with outer_zip.open('bank.zip') as inner_zip_file:
        with ZipFile(io.BytesIO(inner_zip_file.read())) as inner_zip:
            with inner_zip.open('bank-full.csv') as csv_file:
                df = pd.read_csv(csv_file, sep=';')

print(df.head())
print(f"Shape of the dataframe: {df.shape}")
```

在初始的 EDA 步骤中，需要对分类变量进行一些编码工作，将`job`、`marital`、`education`、`default`、`housing`、`loan`、`contact`和`poutcome`转换为数值变量，因为它们不能直接用于建模。**OneHotEncoder**是本案例选择的编码方法。为了避免重复的手动工作，使用`for`循环来处理多个变量的编码。

```py
# Initial EDA: 
# Check for missing values and basic stats
print(df.isnull().sum())  # No missing values in this dataset

# Drop columns 'day' and 'month' 
df = df.drop(columns=['day', 'month'])

# Loop One-Hot Encoding for categorical columns 
categorical_columns = ['job', 'marital', 'education', 'default', 'housing', 
                       'loan', 'contact', 'poutcome']

encoder = OneHotEncoder(drop='first', sparse=False)
for column in categorical_columns:
    encoded_cols = encoder.fit_transform(df[[column]])
    encoded_df = pd.DataFrame(encoded_cols, columns=[f"{column}_{cat}" for cat in encoder.categories_[0][1:]])
    df = pd.concat([df.drop(columns=[column]), encoded_df], axis=1)
```

接下来，将数据集分为训练集和测试集。由于原始样本中类别不平衡严重，数据需要进行平衡。

```py
# Separate features (X) and the target variable (y)
X = df.drop('y', axis=1)  # 'y' is the target variable
y = df['y'].apply(lambda x: 1 if x == 'yes' else 0)  # Convert target to binary

# Split the data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42)

# Apply SMOTE to balance the training data
smote = SMOTE(random_state=42)
X_train_smote, y_train_smote = smote.fit_resample(X_train, y_train)
```

对于数值特征，需要进行标准化。由于有超过 30 个数值特征，再次使用**`for loop`**来自动化重复工作，就像编码部分一样。

```py
# Standardizing numerical features
scaler = StandardScaler()
numerical_columns = X_train_smote.select_dtypes(include=['int64', 'float64']).columns

for column in numerical_columns:
    X_train_smote[column] = scaler.fit_transform(X_train_smote[[column]])
    X_test[column] = scaler.transform(X_test[[column]])
```

在训练模型之前，进行特征选择以保留重要特征。

```py
# Feature Selection using RandomForestClassifier
selector = RandomForestClassifier(n_estimators=100, random_state=42)
selector.fit(X_train_smote, y_train_smote)
model = SelectFromModel(selector, threshold='median', prefit=True)
selected_mask = model.get_support()
selected_columns = X_train.columns[selected_mask]

# Transform training and test data to select the important features
X_train_selected = model.transform(X_train_smote)
X_test_selected = model.transform(X_test)

# Visualize feature importance of the selected features
importances = selector.feature_importances_
selected_importances = importances[selected_mask]
indices = np.argsort(selected_importances)[::-1]  
selected_names_sorted = [selected_columns[i] for i in indices]

plt.figure(figsize=(12, 8))
plt.title("Feature Importance of Selected Features")
plt.barh(range(len(selected_importances)), selected_importances[indices])
plt.yticks(range(len(selected_importances)), selected_names_sorted, rotation=0)
plt.xlabel('Relative Importance')
plt.show()
```

在模型阶段，我们需要为参数`n_estimators`和`max_depth`选择最佳值。因此，使用**嵌套循环**进行超参数调整。

```py
# Define parameter grid for RandomForest
# Nested Loop for Hyperparameter Tuning
n_estimators_options = [50, 100]
max_depth_options = [10, 20, 30]
best_accuracy = 0
best_params = {}

# Nested for loop to try different combinations of hyperparameters
for n_estimators in n_estimators_options:
    for max_depth in max_depth_options:
        rf = RandomForestClassifier(n_estimators=n_estimators, max_depth=max_depth, random_state=42, class_weight='balanced')
        rf.fit(X_train_selected, y_train_smote)
        y_pred = rf.predict(X_test_selected)

        accuracy = accuracy_score(y_test, y_pred)

        # Update the best model if the current one is better
        if accuracy > best_accuracy:
            best_accuracy = accuracy
            best_params = {'n_estimators': n_estimators, 'max_depth': max_depth}

print(f"Best Accuracy: {best_accuracy}")
print(f"Best Parameters: {best_params}")
```

超参数调整结果表明，最佳参数是`n_estimator` =100 和`max_dept` =20，相应的准确率为 0.8964。

* * *

## 结论

Python 循环是多功能且强大的工具，可以处理各种数据任务。它们在管理复杂逻辑和建模项目中特别有价值。如果 Python 用户能够理解 Python 循环的关键特性、避免常见错误并有效应用它们，他们就能优化他们的工作流程并取得更好的成果。
