# 7 个让机器学习项目更具未来保障的提示

> 原文：[`towardsdatascience.com/7-tips-to-future-proof-machine-learning-projects-582397875edc`](https://towardsdatascience.com/7-tips-to-future-proof-machine-learning-projects-582397875edc)

![7 个让机器学习项目更具未来保障的提示（图片由作者提供）](img/e5be533553004ed2986fcb581157a3eb.png)

7 个让机器学习项目更具未来保障的提示（图片由作者提供）

从探索性机器学习项目（常见于研究和学习）过渡到行业级项目时，可能会存在知识差距。这是因为行业项目通常有三个额外的目标：协作性、可重复性和可重用性，这些目标旨在增强业务连续性、提高效率和降低成本。尽管我远未找到完美的解决方案，但我愿意记录一些提示，将探索性的、基于笔记本的机器学习代码转换为具有更多可扩展性和可持续性的行业级项目。

我将这些提示分为三个关键策略：

+   改进 1：模块化 - 将代码分解成更小的部分

+   改进 2：版本控制 - 数据、代码和模型版本控制

+   改进 3：一致性 - 一致的结构和命名约定

* * *

## 改进 1：模块化 - 将代码分解成更小的部分

### **问题陈述**

> 我面临的一个挑战是整个数据科学项目只有一个笔记本——这在学习数据科学时很常见。正如你可能经历的，数据科学生命周期中存在可重复的代码组件，例如，相同的数据预处理步骤应用于转换训练数据和推理数据。如果不妥善处理，会导致同一函数的不同版本在多个位置被复制和重用。这不仅降低了代码的一致性，还使得整个笔记本的故障排除变得更加困难。

**不良示例**

```py
train_data = train_data.drop(['Evaporation', 'Sunshine', 'Cloud3pm', 'Cloud9am'], axis=1)
numeric_cols = ['MinTemp', 'MaxTemp', 'Rainfall', 'WindGustSpeed', 'WindSpeed9am']
train_data[numeric_cols] = train_data[numeric_cols].fillna(train_data[numeric_cols].mean())
train_data['Month'] = pd.to_datetime(train_data['Date']).dt.month.apply(str)

inference_data = inference_data.drop(['Evaporation', 'Sunshine', 'Cloud3pm', 'Cloud9am'], axis=1)
numeric_cols = ['MinTemp', 'MaxTemp', 'Rainfall', 'WindGustSpeed', 'WindSpeed9am']
inference_data[numeric_cols] = inference_data[numeric_cols].fillna(inference_data[numeric_cols].mean())
inference_data['Month'] = pd.to_datetime(inference_data['Date']).dt.month.apply(str)
```

### **提示 1：尽可能通过创建和导入函数和模块来重用代码**

**良好示例 1**

```py
def data_preparation(data):
    data = data.drop(['Evaporation', 'Sunshine', 'Cloud3pm', 'Cloud9am'], axis=1)
    numeric_cols = ['MinTemp', 'MaxTemp', 'Rainfall', 'WindGustSpeed', 'WindSpeed9am']
    data[numeric_cols] = data[numeric_cols].fillna(data[numeric_cols].mean())
    data['Month'] = pd.to_datetime(data['Date']).dt.month.apply(str)
    return data
train_preprocessed = data_preparation(train_data)
inference_preprocessed = data_preparation(inference_data)
```

在这个例子中，我们将常见的处理步骤提取为`data_preparation`函数，并将其应用于`train_data`和`inference_data`。将长脚本分解成这样的自包含组件，使其更容易进行单元测试和故障排除。此外，它还减少了当我们有多个相同函数步骤的副本时，意外修改或拼写错误的风险。

**良好示例 2**

此外，我们可以将此函数存储在独立的 Python 模块中（即下面的`preprocessing.py`），并从该文件中导入函数。

```py
## file preprocessing.py ##
def data_preparation(data):
    data = data.drop(['Evaporation', 'Sunshine', 'Cloud3pm', 'Cloud9am'], axis=1)
    numeric_cols = ['MinTemp', 'MaxTemp', 'Rainfall', 'WindGustSpeed', 'WindSpeed9am']
    data[numeric_cols] = data[numeric_cols].fillna(data[numeric_cols].mean())
    data['Month'] = pd.to_datetime(data['Date']).dt.month.apply(str)
    return data
```

```py
from preprocessing import data_preparation 
train_preprocessed = data_preparation(train_data)
inference_preprocessed = data_preparation(inference_data)
```

这样可以使代码易于访问和重用，适用于其他项目或其他团队成员的应用。

### **提示 2：将参数保存在单独的配置文件中**

为了进一步提高脚本，我们可以将参数（例如，删除的列）存储在另一个配置文件中（即下面的`parameter.py`），并从模块中导入它。

**良好示例 3**

```py
## parameters.py ##
DROP_COLS = ['Evaporation', 'Sunshine', 'Cloud3pm', 'Cloud9am']
NUM_COLS = ['MinTemp', 'MaxTemp', 'Rainfall', 'WindGustSpeed', 'WindSpeed9am']
```

```py
from parameters import DROP_COLS, NUM_COLS
def data_preparation(data):
    data = data.drop(DROP_COLS, axis=1)
    data[NUM_COLS] = data[NUM_COLS].fillna(data[NUM_COLS].mean())
    data['Month'] = pd.to_datetime(data['Date']).dt.month.apply(str)
    return data
```

当 ML 管道的一次迭代中参数保持不变时，这很有益，但随着管道随时间变化而可变。虽然将上述简单的脚本模块化可能看似不必要，但随着脚本变得更加复杂，它变得有效。

这种方法也广泛用于存储和解析模型超参数，或者在安全位置存储 API 令牌和密码凭证，而不会在脚本中暴露。

## 改进 2：版本控制 – 数据、代码和模型版本控制

### **问题陈述**

> 在模型输出中识别出了一种意外的趋势，这需要重新审视项目。然而，由于代码的最终结果是生成单个输出文件，因此随着生产数据的不断变化，重新生成模型输出或追踪到源头几乎变得不可能。此外，该模型无法用于未来的预测。

### **提示 3：数据版本控制**

行业数据和生产数据几乎不静止，可能每天都会更新。因此，在数据用于模型训练或预测的特定时间点保存数据快照至关重要。常见的做法是使用时间戳来对数据进行版本控制。

```py
from datetime import datetime
timestamp = datetime.today().strftime('%Y%m%d')
train_data.to_csv(f'train_data_{timestamp}.csv')
```

```py
## output 
&gt;&gt;&gt; train_data_20240101.csv
```

行业中有更多优雅的服务和解决方案。如果你正在寻找使过程更加流畅的工具，DVC 是一个很好的例子。

在项目生命周期中保存数据快照也很重要，例如：原始数据、处理数据、训练数据、验证数据、测试数据和推理数据。这减少了每次从头开始重新运行代码的必要性。此外，如果在最终模型输出中检测到数据漂移，记录中间步骤有助于确定变化发生的位置。

### **提示 4：模型版本控制**

根据训练数据、预处理流程和超参数，从同一算法开发出的模型彼此之间可能存在显著差异，因此在模型实验阶段跟踪不同的模型配置至关重要。由于模型本身也具有一定的随机性，即使是在相同的训练数据和流程下进行训练，输出也可能不同。这超出了机器学习或深度学习模型的范畴。PCA 和数据转换需要拟合训练数据，这也意味着存在随机性维度，因此使用`random_seed`来减少输出中的变异性是很重要的。

虽然学习模型实验跟踪是一个漫长的旅程，但你可以做的第一件事是将模型保存到工作目录。在 Python 中保存训练好的模型有多种方法。例如，我们可以使用 pickle 库。

```py
import pickle
model_filename = 'model.pkl'
pickle.dump(model, model_filename)
```

你可能希望为你的文件名选择一个更具描述性的名称，并且提供简短描述来解释模型变体总是很有帮助。

要加载模型：

```py
model = pickle.load('model.pkl')
```

### **提示 5：代码版本控制**

第三项建议是保存用于生成任何输出数据的查询，例如提取原始数据的 SQL 脚本。在执行批量推理时，保存带有精确日期的脚本而不是相对日期。这有助于记录时间快照以供将来参考。

```py
# use relative date
SELECT ID, Date, MinTemp, MaxTemp
FROM dim_temperature
WHERE Date &lt;= DATEADD(year,-1,GETDATE())
```

```py
# use precise date
SELECT ID, Date, MinTemp, MaxTemp
FROM dim_temperature
WHERE Date &lt;= '2024-01-01' AND Date &gt;= '2023-01-01'
```

此外，Git 无疑是在与其他队友协作进行数据科学项目时必不可少的代码版本控制工具。简而言之，它有助于跟踪更改并在必要时回滚到以前的检查点。

## 改进 3：一致性 - 一致的结构和命名规范

### **问题陈述**

*所有数据、文件和脚本都存储在一个扁平的目录结构中。代码在一个笔记本中杂乱无章地混合在一起。这变得难以确定任何依赖关系，并且存在意外执行一行代码覆盖先前输出数据的风险。由于缺乏可重用性和一致性，每个机器学习项目都是从头开始构建的，没有标准的工作流程或结构。*

### **提示 6：一致的目录结构**

随着数据科学和机器学习领域的逐渐成熟，一致的框架和项目生命周期已经逐步发展起来，例如 CRISP-DM 和 TDSP。因此，我们可以构建项目目录结构以符合标准框架。例如，"[cookiecutter 数据科学](https://drivendata.github.io/cookiecutter-data-science/#notebooks-are-for-exploration-and-communication)" 提供了一个逻辑的、合理标准化的、但灵活的项目结构，用于进行和分享数据科学工作。基于其推荐的目录结构，我已经调整成以下简化版本，并且我也允许它随着时间的推移而演变。

随意开发一个最适合你工作流程的结构，并将其用作模板来设计所有未来的项目。除了一致性的好处外，它还是一种在开发阶段组织思想和创建高级架构的强大方式。

```py
├── data
│   ├── output      &lt;- The output data from the model. 
│   ├── processed      &lt;- The final, canonical data sets for modeling.
│   └── raw            &lt;- The original, immutable data dump.
│
├── models             &lt;- Trained and serialized models, model predictions, or model summaries
│
├── notebooks          &lt;- Jupyter notebooks. 
│
├── reports            &lt;- Generated analysis as HTML, PDF, LaTeX, etc.
│   └── figures        &lt;- Generated graphics and figures to be used in reporting
│
├── requirements.txt   &lt;- The requirements file for reproducing the analysis environment, e.g.
│                         generated with `pip freeze &gt; requirements.txt`
│
├── code              &lt;- Source code for use in this project.
│   ├── __init__.py    &lt;- Makes src a Python module
│   │
│   ├── data           &lt;- Scripts to generate and process data
│   │   ├── data_preparation.py
│   │   └── data_preprocessing.py
│   │
│   ├── models         &lt;- Scripts to train models and then use trained models to make
│   │   │                 predictions
│   │   ├── inference_model.py
│   │   └── train_model.py
│   │
│   └── analysis  &lt;- Scripts to create exploratory and results oriented visualizations
│       └── analysis.py
│
```

### **提示 7：一致的命名规范**

另一种引入更多一致性和减少团队协作中摩擦的方法是为你的模型、数据和代码制定命名规范。没有唯一最佳实践，而是要找到适合你特定用例的方法。例如，你可以从 HuggingFace 或 Kaggle 模型中心获得一些启示，例如 `<model-name>-<parameters>-<model-version>` 或 `<model-name>-<data-version>-<use-case>`。

当然，文档总是首选以添加名称背后的额外细节。然而，说起来容易做起来难，我们可能在前几次坚持下来，直到我们完全忘记维护相同的规范。我学到的其中一个技巧是创建一个带有命名规范的模板文件，并将其保存在工作目录中。这样，它既可以作为提醒，也可以轻松复制以创建新文件。

* * *

感谢您阅读至此。如果您想阅读我在 Medium 上的更多文章，我将非常感激您通过注册[Medium 会员](https://destingong.medium.com/membership)来支持我。

* * *

## 吸收要点

文章讨论了如何通过三个关键改进来使机器学习项目具有未来性：模块化、版本控制和保持一致性。

改进 1：模块化

+   小贴士 1：尽可能通过导入函数、模块来重用代码

+   小贴士 2：将参数保存在单独的配置文件中

改进 2：版本控制

+   小贴士 3：数据版本控制

+   小贴士 4：模型版本控制

+   小贴士 5：代码版本控制

改进 3：一致性

+   小贴士 6：一致的目录结构

+   小贴士 7：一致的命名约定

### 更多相关文章

> [**开始学习数据科学**](https://destingong.medium.com/list/8006bb4ba3ad)
> 
> [**机器学习实用指南**](https://destingong.medium.com/list/a877c2a39884)
> 
> [**如何自学数据科学**](https://towardsdatascience.com/how-to-self-learn-data-science-in-2022-a537a76d138e)

* * *

*最初发布于[`www.visual-design.net`](https://www.visual-design.net/post/semi-automated-exploratory-data-analysis-process-in-python) 2024 年 2 月 24 日*
