# 数据中谁做什么？数据工程师和数据科学家的实用介绍

> 原文：[`towardsdatascience.com/who-does-what-in-data-a-practical-introduction-to-the-role-of-a-data-engineer-data-scientist-894d06bf5da9`](https://towardsdatascience.com/who-does-what-in-data-a-practical-introduction-to-the-role-of-a-data-engineer-data-scientist-894d06bf5da9)

明年秋天，我将开始在苏黎世攻读数据科学硕士学位 - 它有三个主题支柱：数据分析、数据工程和数据服务，正好提供了我们当前经济所需的机遇。但在我专门研究这些领域之前，一个关键问题出现了：

**数据工程师与数据科学家有何不同？**

诸如数据分析师、数据科学家、数据工程师、机器学习工程师甚至商业分析师等术语常常混淆，这导致了困惑。当然，也存在重叠，并且每个公司的执行方式也不尽相同。但在实践中，这些角色有明确定义的任务，这对现代公司都至关重要：数据工程师的存在是为了使数据科学家或数据分析师的工作得以进行。数据科学家使用提供的基础设施和经过处理的数据来创建洞察力和结论。他们负责不同的任务，但两者都是必要的。

在这篇文章中，我通过房价预测模型的例子来展示数据工程师和数据科学家执行的任务。无论你想要朝哪个方向发展，最好是将整个超级简化的例子玩一遍，以便更好地理解这两个角色的区别。我还整理了每个角色所需了解的技能和工具的概述，以及一个问题清单，帮助你找出哪个角色让你心跳加速 💞。

> **目录** 1) 初学者教程：数据工程师和数据科学家做什么？ 2) 数据工程师做什么？数据科学家做什么？ 3) 职业指南：如何选择数据工程师和数据科学家 5) 最后的想法

## 1) 初学者教程：数据工程师和数据科学家做什么？

在这个简化的例子中，数据工程师通过将数据存储在 SQLite 数据库中来提供数据，并进行数据清洗。然后，数据科学家使用这些数据通过机器学习模型来可视化和预测房价。前两个步骤（加载原始数据、清洗数据并将其保存到数据库中）是数据工程师的角色。这两个步骤确保了基础设施和数据准备。最后两个步骤（分析数据和训练机器学习模型）属于数据科学家的角色，因为他们使用数据来获得洞察力和生成预测。

### 数据工程师的步骤

### 1. 准备原材料 - 像厨师一样准备数据：提供数据

我们使用来自 scikit-learn 的加利福尼亚住房数据集（BSD 许可证），这样我们就不需要安装像 Apache Airflow 或 Apache NiFi 这样的工具，而可以在 Python 环境中运行一切。这允许你在刚刚进入这个领域时也能通过这个例子进行实践。

*我使用 Anaconda 来管理我的各种 Python 环境。如果你不知道为什么以及如何安装特定的环境，你可以查看这篇文章“[Python 数据分析生态系统 - 初学者的路线图](https://medium.com/python-in-plain-english/python-data-analysis-ecosystem-a-beginners-roadmap-adf22ba20ed2)*”。对于这个实际示例，你需要安装以下包：pandas、numpy、matplotlib、seaborn、scikit-learn、sqlite3、jupyterlab，当然还有 python（例如版本 3.9）。*

```py
from sklearn.datasets import fetch_california_housing
import pandas as pd

# Loading California Housing Dataset
data = fetch_california_housing(as_frame=True)
df = data.frame

print(df.head())
```

### 2. 整理冰箱 - 清洗数据

接下来，我们使用‘drop_duplicates()’删除重复值，并用平均值填充缺失值：

```py
# Removing duplicate lines
df = df.drop_duplicates()
print(f"Number of rows after removing duplicates: {len(df)}")

# Displaying missing values
print("Missing values per column:")
print(df.isnull().sum())

# Filling missing values with the average value of the respective column
df = df.fillna(df.mean())
print("Missing values were replaced with the average value.")
```

此数据集由 scikit-learn 提供，因此数据质量良好。然而，在实践中，这种情况往往并不常见——数据通常是残缺不全、不一致或错误的。例如，数据可能格式不正确，你可能需要将其转换为浮点数或日期时间，或者你可能需要将诸如“是/否”之类的分类变量转换为机器学习模型所需的数值。此外，收入和平方米等变量可能具有非常不同的数量级。在这里，你需要标准化值，例如，使它们处于可比较的范围内。

### 3. 储存食品储藏室 - 保存数据以便下一任厨师（数据科学家）使用

我们现在将清洗后的数据保存到 SQLite 数据库中：

```py
import sqlite3

# Creating a connection to the SQLite-Datavase
conn = sqlite3.connect('california_housing.db')

# Saving data in the SQLite-Database
df.to_sql('housing', conn, if_exists='replace', index=False)
print("Data successfully saved in the SQLite database.")
```

如果你正在处理大量存储在数据库中的复杂数据，作为数据工程师，你可能需要实施额外的措施：

+   将数据组织成合适的结构，例如通过在重要列上创建索引来加快查询速度。

+   添加主键或外键以定义表之间的关系。

+   对于更大的项目，你可以设置自动数据导入。例如，定期从 API 中提取数据。

+   你还可以配置数据库的访问权限，例如，确保只有授权的数据科学家可以访问数据。

由于数据工程师的工作现已完成，我们关闭了与数据库的连接：

```py
conn.close()
```

对于更大的项目，我们可以使用 MySQL 或 PostgreSQL。然而，对于我们的应用程序，SQLite 完全足够。

### 数据科学家的步骤

现在，我们扮演数据科学家的角色。他们接受数据工程师提供的数据，并试图从中提取见解。

### 3. 深入分析成分 - 分析和可视化数据

在这一步，我们希望对数据有一个基本的了解，并识别出模式。因此，我们首先从 SQLite 数据库中加载数据：

```py
# Connecting to the database
conn = sqlite3.connect('california_housing.db')

# Executing a sql query
df = pd.read_sql_query("SELECT * FROM housing", conn)
print(df.head())
```

为了分析数据，我们使用`describe()`来输出平均值、最小值和最大值的标准差以及四分位数等的统计摘要。

```py
print(df.describe())
```

我们使用 matplotlib 和 seaborn 来创建散点图和直方图：

```py
import matplotlib.pyplot as plt
import seaborn as sns

# Histogram of the target variable(Median House Value)
plt.hist(df['MedHouseVal'], bins=30, color='blue', edgecolor='black')
plt.title('Distribution of the Median House Values')
plt.xlabel('Median House Value')
plt.ylabel('Frequence')
plt.show()

# Scatterplot: House Value vs. Median Income
sns.scatterplot(x='MedInc', y='MedHouseVal', data=df)
plt.title('Median House Value vs. Median Income')
plt.xlabel('Median Income')
plt.ylabel('Median House Value')
plt.show()
```

我们可以无限期地扩展这一步。当然，我们首先必须进行探索性数据分析（EDA）以更好地理解数据。我们还可以输出进一步的可视化，如热图或相关性。我们也可以使用 Tableau 或 Power BI 来制作交互式仪表板，而不是用 Python 可视化数据。

在我的一篇旧文章中，你可以找到[9 个用于 EDA 的必备步骤](https://python.plainenglish.io/mastering-time-series-data-9-essential-steps-for-beginners-before-applying-machine-learning-in-2d9a7c6749c3)，你可以在使用 ML 模型之前应用。

### 4. 制作魔法并上菜——训练和创建机器学习模型

在最后一步，我们想要训练一个基于一个或多个变量预测房价的模型。

要做到这一点，我们首先通过定义自变量 x 和因变量 y 来为模型准备数据。然后我们使用 sklearn 的`train_test_split`将数据以 80-20 的比例分为训练数据和测试数据。我们指定`random_state`以确保可重复性。为了获得一致的结果，对于每次运行，选择相同的训练和测试数据非常重要。通过`fit()`我们训练一个线性回归模型，通过`predict()`我们生成预测。我们还计算均方误差（MSE）以查看我们的预测模型有多好。最后，我们可视化预测结果。

```py
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error

# Defining the independent and dependent variable
X = df[['MedInc']]  # Median Income as Feature
y = df['MedHouseVal']  # Target variable

# Splitting the data in trainings- and test data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Creating and training a Linear Regression Modell
model = LinearRegression()
model.fit(X_train, y_train)

# Predictions based on test data
y_pred = model.predict(X_test)

# Evaluating the model
mse = mean_squared_error(y_test, y_pred)
print(f"Mean Squared Error: {mse}")

plt.scatter(y_test, y_pred, alpha=0.5)
plt.title('Actual vs. predicted values')
plt.xlabel('Actual values')
plt.ylabel('Predicted values')
plt.show()
```

或者，我们可以使用更复杂的模型，如随机森林或梯度提升，以生成更准确的预测。如果你想知道如何使用随机森林生成此数据集的预测，你可以在文章“[使用随机森林预测房价的入门指南：内置 scikit-learn 数据集的逐步介绍](https://medium.com/@schuerch_sarah/beginners-guide-to-predicting-house-prices-with-random-forest-step-by-step-introduction-with-a-aee81daae3ee)”中找到一步一步的指南。我们还可以进行特征工程以提高预测的准确性（也可能落入数据工程师的角色）。

![自己的可视化 - 来自 unDraw.co 的插图](img/9073442ea874ef54661172b0abf9b116.png)

自己的可视化 - 来自[unDraw.co](https://undraw.co/illustrations)的插图

## 2) 数据工程师做什么？数据科学家做什么？

如果我们查看数据流程，数据工程师负责第一步（也许第二步）：确保收集到的数据被正确地摄取并存储在一个系统中，以便它易于访问并准备好进行分析。数据工程师为数据分析师、数据科学家和机器学习工程师打下基础，换句话说。他构建和优化基础设施，使数据科学家能够访问和分析数据。

![自定义可视化 - 图标来自 svgrepo.com](img/9ccd714ed742fbb43d9034ac34cf7986.png)

自定义可视化 – 图标来自 [svgrepo.com](https://www.svgrepo.com/)

### 数据工程师的主要职责是什么？

作为数据工程师的主要任务确保数据被收集、存储和准备，以便数据科学家和分析人员可以使用。

**从各种数据源摄取数据并将其存储在系统中** 您需要从 API、数据库、平面文件如 CSV、JSON、XML 或流如 Kafka 导入数据。[Kafka Streams](https://kafka.apache.org/documentation/streams/) 是一个 API 库，可以用来实时消费和处理 Kafka 中的数据，并将数据写入其他系统。

*例如，您开发一个工作流程，从 Salesforce API 收集客户数据，从 PostgreSQL 数据库收集事务数据，从 Kafka 流中收集网站跟踪数据，并将所有数据存储在集中的数据仓库如 Snowflake 中。*

**建立数据库并优化它们以供后续分析** 这包括以有意义的方式定义表和关系（=创建数据库模式），设置所谓的索引以加快查询速度，并将大量数据分割成更小的部分（分区）。您可以使用索引的方式类似于目录，它可以直接带您到达查询的正确位置。您可能还需要能够使用如 [MongoDB](https://www.mongodb.com/de-de) 或 [Cassandra](https://cassandra.apache.org/_/index.html) 这样的 NoSQL 数据库来存储半结构化数据。如果数据对于单个机器来说太大，您需要能够使用如 [Apache Spark](https://spark.apache.org/) 或 [Hadoop](https://hadoop.apache.org/) 这样的框架来在多台计算机上分配处理（=分布式计算）。

*例如，对于一个销售数字设备并存储数百万客户和订单数据的公司，您会建立一个数据库，通过索引优化查询，并按年份分割数据，以便数据分析师可以快速进行销售分析。*

**创建和管理数据管道** 您需要能够创建自动化的工作流程并设置 ETL、ELT 或 Zero ETL 流程。在本文“[为什么 ETL-Zero？理解数据集成转变](https://medium.com/towards-data-science/why-etl-zero-understanding-the-shift-in-data-integration-as-a-beginner-d0cefa244154)”中，您将找到对 ETL-Zero 或 ETL-Copy 的介绍。

**移除损坏数据** 你也有责任在进一步处理之前找到不正确或缺失的数据并将其清理干净。你可以使用像[Great Expectations](https://legacy.017.docs.greatexpectations.io/docs/0.15.50/)这样的工具，它会自动检查数据是否符合期望的规则，或者你可以编写简单的脚本来纠正这些错误。

*例如，你发现一个包含无效电子邮件地址条目的客户数据表。使用 Python 脚本，你可以识别并标记这些条目，以便它们可以被删除或手动检查。*

**开发、设计、测试和维护数据架构** 具体来说，这意味着你决定数据如何以及在哪里存储、处理和转发。你还需要确保，例如，随着数据量的增加，系统保持稳定，并且可以轻松集成新的要求。

*例如，你为一家电子商务公司工作，客户数据和订单数据来自不同的来源：客户数据来自 Salesforce API，产品数据来自数据库，支付数据来自支付服务提供商，如 Stripe 或 PayPal。你的任务现在是通过管道将数据带入中央数据仓库，如 Snowflake，并确保即使订单数量翻倍，管道也能保持稳定和快速。*

作为数据工程师，你的主要客户是其他数据科学家和分析师。你必须确保数据以正确的形式和质量提供，以便随后可以使用机器学习模型对其进行评估、可视化和进一步处理。

### 你在哪里可以继续学习？

+   [Datacamp 数据工程师认证路径](https://www.datacamp.com/certification/data-engineer)（非免费，但我可以推荐；非联盟链接）

+   [LinkedIn Learning Apache Spark](https://www.linkedin.com/learning/paths/advance-your-data-skills-in-apache-spark)（非联盟链接）

+   [IBM 训练 Apache Spark](https://www.ibm.com/training/badge/apache-spark-for-data-engineering-and-machine-learning)

+   [Datacamp 博客 Apache Airflow 与 Apache Nifi](https://www.datacamp.com/blog/apache-nifi-vs-airflow)

+   [Datacamp 博客 数据工程师工具](https://www.datacamp.com/blog/top-data-engineer-tools)

### 数据科学家的主要职责是什么？

作为数据科学家，你将原始数据转化为可操作的见解，从而推动决策制定。这也意味着用数据讲述一个利益相关者能够理解和采取行动的故事。

**分析、评估、可视化和沟通结果** 作为数据科学家，你需要分析数据以发现趋势、异常或模式。你可能还需要能够使用诸如 [Tableau](https://www.tableau.com/)、[Power BI](https://www.microsoft.com/en-us/power-platform/products/power-bi) 或 Python 库（如 Plotly）等工具创建交互式仪表板。你必须能够以易于理解的形式向其他分析师、管理层或其他利益相关者展示分析结果和开发的模型。你的关键词是数据讲故事。

*例如，你的直线经理想知道过去 6 个月的销售发展情况以及是否存在任何季节性模式。为此，你从数据库中检索销售数据，分析每月的销售情况，并在 Tableau 或 Python 中创建一个可视化销售的交互式仪表板。*

**访问数据库** 你需要掌握 SQL，以便可以对数据库进行查询，从而检索用于分析所需的数据。编写高效的查询以最小化性能问题也很重要。

*例如，你使用以下 SQL 查询来检索过去 6 个月的销售额：*

```py
SELECT order, SUM(order_amount) AS total_sales
FROM sales_data
WHERE order_date >= DATEADD(month, -6, GETDATE())
GROUP BY order_date
ORDER BY order_date;
```

**创建机器学习模型和特征工程** 作为数据科学家，你必须开发能够回答相关业务问题的模型。你还必须能够从原始数据中创建新的特征，以改善机器学习模型的表现（特征工程）。

*例如，你将开发一个基于网站访问次数预测在线商店营业额的机器学习模型。为此，你将创建一个新特征（=特征工程），该特征计算每次访问的平均订单数量，然后使用选定的特征和原始数据训练一个线性回归模型。*

**执行 A/B 测试和统计分析** 你还必须能够制定和测试假设以及衡量成功。

*例如，你测试新版本着陆页（变体 B）是否比当前版本（变体 A）产生更多的销售额。为此，你收集了 1000 名访客的数据。结果显示，变体 A 的转化率为 20%，而变体 B 实现了 26% 的转化率。最后，你使用如卡方检验之类的统计测试来检查差异是否实际上具有显著性。*

作为数据科学家，你的主要客户通常是管理层和其他分析师。你经常使用你工作的结果来支持战略决策。

### 你在哪里可以继续学习？

+   [Datacamp 机器学习课程](https://www.datacamp.com/courses/understanding-machine-learning)（无联盟链接）

+   [关于机器学习的大学课程介绍](https://github.com/guiwitz/EHML/blob/main/01-ML_introduction.ipynb)（Numpy、Pandas、最小化绘图、EDA、回归模型、分类、聚类）

+   [GeeksForGeeks 数据科学 SQL](https://www.geeksforgeeks.org/sql-for-data-science/)

+   [IBM 博客 什么是特征工程？](https://www.ibm.com/topics/feature-engineering)

## 3) 职业指南：如何选择数据工程师和数据科学家

这两个角色也有重叠之处——特别是在现代数据项目也需要紧密合作的情况下。例如，SQL 和 Python 在两个角色中都需要，尽管在不同的环境中。两者还需要知道如何清洗和验证数据。

### 清单 – 哪个角色适合你？

1.  你热爱深入研究技术系统，并组织数据以便高效处理吗？*例如，你设置了一个存储数百万客户数据的数据库，并对其进行优化，以便查询快速。*

1.  你喜欢处理需要实时处理的大量数据吗？*例如，你构建一个管道，将来自物联网应用的实时数据传输到数据仓库。*

1.  你喜欢解决技术挑战，如整合来自不同来源的数据吗？*例如，你确保来自应用、CRM 和电子商务网站的客户数据流入中央平台。*

1.  你喜欢系统地工作，在记录数据流和解决瓶颈时注重细节吗？*例如，你分析为什么数据库查询耗时过长，然后实施索引来加快速度。*

**→ 如果你勾选了这些问题，你可能更倾向于数据工程师。**

在图中，你可以看到在每个角色中你需要具备的一些最重要的工具和技能。

![自己的可视化 - 不全面](img/d1931332d887b8393f8037fe19a852da.png)

自己的可视化 – 不全面

1.  当你能够分析数据并从大量数据中提取趋势、模式或洞察时，你的眼睛会发光吗？*例如，你分析客户数据以找出哪些产品在特定地区销售得更好。*

1.  你喜欢使用数学模型、统计学或机器学习来解决问题和做出预测吗？*例如，你是否开发了一个基于历史数据的模型来预测公司的销售？*

1.  你喜欢为交互式仪表板或报告可视化数据，并从数字中讲述故事吗？*例如，你是否通过可视化展示特定部门最近几个月的销售数据的发展？*

1.  你喜欢与管理层密切合作，并希望能够影响战略决策吗？*例如，你使用数据来解释为什么某个营销活动特别成功。*

1.  你富有创造力，喜欢对假设或新的方法进行实验以回答复杂问题吗？*例如，你使用数据来找出哪些因素对产品的成功影响最大。*

**→ 如果你对这些问题的回答是肯定的，那么数据科学可能正是你正确的选择。**

如果你仍然不确定，在两个领域获得更多经验可能是有帮助的。

## 4) 最后的想法

在公司中，这两个角色是相互补充的。一个角色不能没有另一个角色而真正发挥作用。如果我们想象一个小的类比，就会变得清楚，不同的角色对于一个公司来说是必要的：数据工程师就像是厨师，负责组织厨房并确保所有原料都准备妥当，新鲜且随时可用。另一方面，数据科学家就像是那位创造性地将原料组合起来，创造出新颖和令人兴奋菜肴的厨师。没有数据工程师，数据科学家就没有高质量的原材料来工作，反之，精心准备的原料也不会转化为有价值的见解和结果。

你目前扮演着什么角色，或者你希望进一步发展哪种角色？
