# 为什么是 ETL-Zero？理解数据集成中的转变

> 原文：[`towardsdatascience.com/why-etl-zero-understanding-the-shift-in-data-integration-as-a-beginner-d0cefa244154`](https://towardsdatascience.com/why-etl-zero-understanding-the-shift-in-data-integration-as-a-beginner-d0cefa244154)

当我准备 Salesforce 数据云认证时，我遇到了 Zero-ETL 这个术语。数据云提供了直接从其他系统（如数据仓库或数据湖）访问数据或与这些系统共享数据而不复制数据的功能。Salesforce 也将此描述为“Bring Your Own Lake”（BYOL），指的是“Bring Your Own Device”（BYOD）。我想更好地理解 Zero-ETL 的概念，并以一种易于理解的方式展示它。

在这篇文章中，我将向您展示如何使用 Python 创建一个简化的 ETL 过程，以更好地理解这一概念，Zero-ETL 或 Zero-Copy 的含义，以及这种新的数据集成方法如何在 Salesforce 数据云中实现。

> **目录** 1) 传统 ETL 过程：Python 初学者的分步指南 2) 零 ETL 是什么？ 3) 为什么是零 ETL？优势和劣势 4) Salesforce 数据云中的零 ETL 是什么样的？ [5) 最后的想法](http://1db1)

## 1) 传统 ETL 过程：Python 初学者的分步指南

如果您已经熟悉 ETL 和 ELT 过程，您可以跳过这一部分。如果您对这个主题是新手，请查看超级简化的示例，以更好地理解提取-转换-加载过程。或者更好的是，自己构建它——通过应用它，您通常会更好地理解这些概念。

### 1 – 提取

在传统的 ETL 数据处理管道中，数据是从数据库、API、JSON 文件、XML 文件或其他数据仓库等来源收集的。

对于我们的示例，我们首先将创建一个包含客户数据的 CSV 文件。我已经整理了一个包含样本数据的文件，其中包含列“First Name”（名字）、“Last Name”（姓氏）、“Email”（电子邮件）、“Purchased _Product”（购买产品）和“Price_Paid”（支付价格）。您可以在 GitHub 上找到[CSV 文件和代码](https://github.com/Sari95/ETL_example)**。**

然后，我们使用 pandas 读取 CSV 文件并显示前 5 行：

```py
import pandas as pd
import sqlite3
import matplotlib.pyplot as plt

# Step 1: Extract
# Reading data from the csv file
file_path = 'YOURPATH' # For Windows you have to separate your path with /
data = pd.read_csv(file_path)
print("Extracted data:")
print(data.head())
```

![](img/6347910de9cd7ab0e9c1df7537702226.png)

如果您需要帮助设置 Python 环境，最好阅读文章[‘Python Data Analysis Ecosystem – A Beginner’s Roadmap’](https://medium.com/python-in-plain-english/python-data-analysis-ecosystem-a-beginners-roadmap-adf22ba20ed2)中的步骤。我使用 Anaconda 和 Jupyter Lab 进行此类项目。为了让代码运行，您需要安装 pandas、sqlite3 和 matplotlib。如果您使用 Anaconda，您可以在 Anaconda 提示终端中输入命令‘conda install pandas, sqlite, matplotlib’。

### 2 – 转换

一旦数据被提取，在传统的 ETL 过程中，数据转换就会跟上来。这可能意味着列值被合并，进行计算，合并表或删除不必要的信息。

对于我们的示例，我们将在这一步进行两个简单的转换。首先，我们创建一个新列，用于存储基于名字和姓氏的全名。然后，在新的列中，我们想要区分那些花费较高的客户和花费较低的客户。为此，我们还创建了一个新的布尔列（Boolean），对于所有金额超过 20 的行，该列输入‘Yes’。

```py
# Step 2: Transform
# Creating a new column Full_Name by combining First_Name and Last_Name
data['Full Name'] = data['First Name'] + ' ' + data['Last Name']

# Create a new column High_Payment with "Yes" if Paid_Price > 20, otherwise "No"
data['High_Payment'] = data['Price_Paid'].apply(lambda x: 'Yes' if x > 20 else 'No')
```

我们再次显示前 5 行以检查这些转换是否成功执行（新增了两列：全名和 High_Payment）：

```py
# Displaying the 5 first rows
print("Transformed data:")
print(data.head())
```

![图片](img/0ad000bc3b862885986a28bb2a103d75.png)

### 3 – 加载

在转换后，传统的 ETL 过程包括将数据加载到平台中进行进一步分析。例如，可以将机器学习方法应用于数据，或者将数据可视化用于仪表板和报告。

对于我们的示例，我们在这个步骤中将转换后的数据加载到 SQLite 数据库中。SQLite 可以说是 MySQL 的小妹妹，非常适合小型到中型数据量的简单项目。在这里，我们也对这个数据进行了小分析并进行了可视化。

```py
# Step 3: Load 
# Connecting to the SQLite database (or create it if it doesn't exist)
conn = sqlite3.connect('output_database.db')

# Loading the DataFrame into a new table in the SQLite database
data.to_sql('transformed_data', conn, if_exists='replace', index=False)

# Analysis: Identifying how many customers made high payments
high_payment_count = data[data['High_Payment'] == 'Yes'].count()
print("Number of High Payments:", high_payment_count['High_Payment'])

# Close the database connection
conn.close()

print("ETL process completed. Transformed data saved to 'output_database.db'.")

# Visualizing the data 
data['Price_Paid'].hist(bins=10)
plt.title('Distribution of Prices Paid')
plt.xlabel('Price')
plt.ylabel('Frequency')
plt.show()
```

![图片](img/69d4625583927509baf4b4fe3b54e4a8.png)

如您所见，这个例子非常简化。当然，在实际项目中，提取的数据量要大得多，转换通常要复杂得多，数据通常被加载到其他数据库、数据仓库、数据湖或数据可视化工具等系统中。

那么，这个传统 ETL 过程有哪些挑战？

在这个过程中，数据不是实时可用的，但通常以批量方式处理和复制。此外，这个过程需要更多的资源，因此消耗更多的成本。这就是 Zero-ETL 这个术语出现的地方。

## 2) 零 ETL 是什么？

我们生活在一个即时化的时代。每条消息、每部电影、每首歌曲都必须在任何时候立即可用——当然，这要归功于 WhatsApp、Netflix 和 Spotify 等服务的成功，仅举几个例子。

这正是云服务提供商如亚马逊网络服务（Amazon Web Services）、谷歌云（Google Cloud）和微软 Azure 所告诉自己的：数据应该能够几乎实时地处理和分析，而不会出现重大延迟。

Zero-ETL 是数据集成中的一个概念。与传统情况不同，它不需要在单独的步骤中明确提取、转换和加载数据，数据应在不同的系统之间无缝流动。这个术语是由 AWS 在 2022 年提出的，用于将 Amazon Aurora 集成到 Amazon Redshift 中。

这个概念的新颖之处在于，这项技术使得直接使用或分析数据在其原始格式和几乎实时成为可能。无需移动数据。数据延迟最小化。数据可以在单一平台上进行转换和分析。

想象一下，传统的 ETL 就像在你家外面用桶收集水，然后把它提到淋浴间。这个过程不仅耗时费力，你可能在路上还会洒水。好吧，那是我 10 年前在坦桑尼亚住了 4 个月时的淋浴方式 😉 但通常情况下，你可能会更倾向于像零 ETL 在我们这个比喻中运输水的方式淋浴：另一方面，零 ETL 意味着你站在淋浴间里，打开水龙头，新鲜的水立刻流出来。不需要把水——或者数据——运送到某个地方，它就在那里，即使它存储在不同的位置。

如果你想了解更多关于使零 ETL 成为可能的技术，我推荐阅读 DataCamp 的[博客文章](https://www.datacamp.com/blog/what-is-zero-etl)。那里对数据库复制、联邦查询、数据流和原地数据分析等术语进行了很好的解释。

![自己的可视化](img/a62b700d6930a5b893bb60f70375d8f8.png)

自己的可视化

## 3) 为什么是零 ETL？优势和劣势

公司希望最小化数据分析及进一步处理（例如在营销或销售中）所需的时间。零 ETL 或零复制使得系统可以同时访问来自几个不同数据库的数据。访问当前数据尤其重要——或者至少非常有帮助——对于机器学习特征能够精确训练模型并实现相关预测。

### 优势

+   无数据复制：数据不需要在系统之间进行物理复制。

+   使用实时数据的可能性：这具体意味着什么？例如，在数据湖屋中，过去 24 小时内购物车放弃的数据可以直接用于营销自动化工具，向这些客户发送个性化的优惠。这当然是一个优势，尤其是在电子商务等快速发展的行业中。

+   错误更少：由于数据不再被复制或转换，这一步骤的错误风险更低。系统在目标系统中访问数据，而数据仍然保留在目标系统中。

### 劣势

+   网络连接可能导致问题：如果连接失败、不稳定或速度慢，可能会出现延迟。那时，在系统中保留数据副本会更为方便。

+   数据管理的复杂性：在多个系统以及可能多个部门之间管理数据可能更困难。

+   依赖云解决方案：许多公司，尤其是中等规模的公司，在其架构中不一定实施了云技术。对于这样的公司来说，集成零 ETL 可能是一个相对较大的努力。

## 4) Salesforce 数据云中的零 ETL 是什么样的？

数据云是 Salesforce 的客户数据平台（CDP），并集成了零 ETL 的概念。这意味着数据云可以访问存储在不同数据库中的数据，而无需移动、复制或重新格式化这些数据。相反，Snowflake 或 GoogleBigQuery 这样的数据仓库可以查看和使用数据云中的数据。

### 在数据仓库中使用数据云中的数据

让我们想象一家电子公司将其所有潜在客户和联系数据存储在 Salesforce CRM 中。这个 CRM 与数据云相连，以便数据可以在营销工具中使用。公司在数据云中存储有关在线行为、客户服务互动和物流的数据。它还使用计算洞察来计算客户终身价值（CLV），例如。公司还使用 Snowflake 这样的数据仓库。在其中，公司存储了网站上所有销售产品的交易数据、关于销售产品的信息和关于交付和库存水平的数据。

而不是必须从数据云物理复制数据，公司现在可以在 Snowflake 中创建一个虚拟表，该表直接指向 Salesforce 数据云中的数据。这意味着公司可以直接在 Snowflake 上对数据进行查询，即使数据仍然在数据云中。

![自绘可视化](img/817e1ce074737003f5a9aee3c9a15c48.png)

自绘可视化

**如何做到这一点？**在数据云中，您必须首先定义数据湖对象、数据模型对象或计算洞察。然后设置数据共享。这意味着，您必须将这些对象链接到数据共享目标——在我们的例子中是 Snowflake。在 Snowflake 中，您需要创建包含结构和数据云中实际数据的引用的虚拟表。然后您可以在 Snowflake 上对这些虚拟表运行查询，就像数据是本地存储的一样。

### 在数据云中使用数据仓库中的数据

为了说明相反的情况，让我们想象一家销售家用电器产品的公司。数据仓库存储了所有在线或实体店发生的购买记录、关于所有产品的信息以及物流链的数据。公司使用数据云来使用 Snowflake 和附加 CRM 中的数据，在营销产品中使用这些数据，并利用这些数据在更大程度上个性化营销活动。

**你如何做到这一点？**在数据云中，你必须首先连接到 Snowflake。这就是“挂载”这个术语发挥作用的地方。数据云可以将表挂载为外部数据对象。简单来说，这意味着数据云创建了一个虚拟链接到这些数据。一旦数据作为数据云中的外部对象可用，你就可以像通过数据流（将数据加载到数据云的正常方式）摄取数据一样继续使用它。

这当然可以让公司提高效率，降低成本，并实时访问最新数据。然而，在各个系统中对数据源的管理保持全面了解可能更加困难。例如，我会问自己哪些用户应该拥有哪些权限，以及应该能够访问哪些数据。如果网络连接失败或必须通过多个数据源进行复杂请求，也可能出现延迟。

![自己的可视化 - 来自 unDraw.co 的插图](img/8c93947a0ecbb6a1d9f5e505e2a4a738.png)

自己的可视化 – 来自 [unDraw.co](https://undraw.co/illustrations) 的插图

## 5) 最后的想法

ETL、ELT、ETLT 或零-ETL：我们可以讨论公司是否需要更快地访问一个人的所有数据，以便发送更多个性化且更新的营销邮件，例如。但无论这个社会学的结论如何，公司都希望尽可能少地延迟从不同的系统中访问他们的数据。零-ETL 技术使得在云解决方案中实现这一点成为可能，至少在目前，这为公司提供了竞争优势。

**你可以在哪里继续学习？**

+   [什么是零-ETL？ – DataCamp 博客](https://www.datacamp.com/blog/what-is-zero-etl)

+   [什么是零拷贝？ – Salesforce 市场营销博客](https://www.salesforce.com/blog/zero-copy/)
