# 文本嵌入、分类和语义搜索

> 原文：[`towardsdatascience.com/text-embeddings-classification-and-semantic-search-8291746220be`](https://towardsdatascience.com/text-embeddings-classification-and-semantic-search-8291746220be)

这篇文章是关于在实践中使用大型语言模型（LLMs）的[更大型系列](https://shawhin.medium.com/list/large-language-models-llms-8e009ae3054c)的一部分。在[上一篇文章](https://towardsdatascience.com/how-to-improve-llms-with-rag-abdc132f76ac)中，我们看到了如何通过检索增强生成（即 RAG）来改进一个 LLM。RAG 的一个关键部分是自动从知识库中检索相关信息使用文本嵌入。在这里，我将更深入地讨论文本嵌入，并分享两个简单（但强大）的应用：文本分类和语义搜索。

![照片由 Daniel Lerman 在 Unsplash 上提供](img/44c8c71e4359554d47800841441c8b66.png)

照片由 [Daniel Lerman](https://unsplash.com/@dlerman6?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 上提供

* * *

ChatGPT 激发了全世界对人工智能及其潜力的想象。这一影响的关键贡献者是 ChatGPT 的聊天界面，它使人工智能的力量比以往任何时候都更容易获得。

虽然这开启了新的 AI 炫富和意识水平，但围绕这个“聊天机器人范式”的所有兴奋都让另一个关键创新（在很大程度上）未被注意。

**LLMs 引入了** **文本嵌入** **的重大创新**。在这里，我将解释这些创新以及我们如何利用它们进行简单但高价值的应用。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FsNa_uiqSlJo%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DsNa_uiqSlJo&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FsNa_uiqSlJo%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FsNa_uiqSlJo%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3FsNa_uiqSlJo&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FsNa_uiqSlJo%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## **文本嵌入**

文本嵌入将单词转换为数字。然而，这些并非任何数字。它们是捕捉底层文本**意义**的数字。

这很重要，因为数字（得多）比单词更容易分析。

例如，如果你在一个社交活动中，想知道房间里人的平均身高，你可以测量每个人的身高，并使用 Microsoft Excel 计算平均值。然而，如果你想知道房间里人的典型职位，没有 Excel 函数能帮助你。

这就是文本嵌入可以帮助的地方。如果我们有一种将文本转换为数字的好方法，**我们就解锁了现有的统计和机器学习技术宝库**，以研究文本数据。

## **文本嵌入（视觉解释）**

让我们通过一个视觉示例来更好地理解“将文本转换为数字”[1]的含义。

考虑以下一组文本：*tree*、*lotus* *flower*、*daisy*、*sun*、*Saturn*、*Jupiter*、*satellite*、*space* *shuttle*、*basketball*和*baseball*。

虽然这看起来像是一堆随机的词汇，**其中一些概念比其他概念更**相似。我们可以以下这种方式传达这些相似性（以及差异性）。

![文本嵌入的视觉表示。图由作者提供。](img/091aba78e56544c5835228a3e72737a3.png)

文本嵌入的视觉表示。图由作者提供。

上述可视化直观地组织了概念。相似的项目（例如，树、雏菊和莲花）往往彼此靠近，而不同的项目（例如，树和棒球）往往彼此远离。

数字融入这幅画面，因为我们可以根据其在上述图中的位置为每个单词分配坐标。**这些坐标（即数字）可以用来分析文本的底层内容**。

![坐标可用于分析文本之间的关系。图由作者提供。](img/438f942e8d598d22d40f0e66eafc596b.png)

坐标可用于分析文本之间的关系。图由作者提供。

## **它们从哪里来？**

将文本转换为数字以使其更易于计算并不是一个新想法。研究人员从计算机的早期（大约 1950 年）就开始探索这个想法[2]。

虽然多年来人们有无数种方法来做这件事[2]，但如今，最先进的文本表示是从大型语言模型（LLMs）中派生出来的。

这之所以有效，是因为**LLMs 在训练期间学习了（非常好）的文本数值表示**。生成这些表示的层可以从模型中分离出来，并以独立的方式使用。这个过程的结果是一个文本嵌入模型。

![创建嵌入模型的 3 步食谱。图由作者提供。](img/c13b5fa412ebe5beb9638124f41d7401.png)

创建嵌入模型的 3 步食谱。图由作者提供。

## **我难道不能直接使用 ChatGPT 吗？**

在继续到示例用例之前，你可能想，“肖，我为什么要关心这些文本嵌入的东西？我不能直接制作一个定制的 ChatGPT 来分析文本吗？”

当然，人们可以使用[RAG](https://towardsdatascience.com/how-to-improve-llms-with-rag-abdc132f76ac)或[微调](https://medium.com/towards-data-science/fine-tuning-large-language-models-llms-23473d763b91)等技术来构建针对特定问题集的人工智能代理。然而，这些系统仍处于早期阶段，这使得**构建一个健壮的人工智能代理**（即不是原型）**成为一个昂贵且复杂的工程问题**（例如，主要的计算成本、[LLM 安全风险](https://owasp.org/www-project-top-10-for-large-language-model-applications/)、不可预测的响应和幻觉）。

另一方面，文本嵌入技术已经存在了几十年，它们轻量级且非随机（即可预测）。因此，使用它们构建人工智能系统比构建人工智能代理**要简单得多，成本也低得多**（同时仍然可以捕捉到大部分价值——如果不是更多）。

## **用例 1：文本分类**

在对文本嵌入有基本了解的基础上，让我们看看如何使用它们来解决现实世界的问题。

首先，我们将讨论**文本分类**。这包括**为给定的文本分配标签**。例如，将电子邮件标记为垃圾邮件或非垃圾邮件，将信贷申请标记为高风险或低风险，或将安全警报标记为真实事件或误报。

在这个例子中，我将使用文本嵌入将简历分类为“*数据科学家*”或“*非数据科学家*”，这可能对试图在求职者海洋中导航的招聘人员来说是有意义的。

为了避免隐私问题，我使用[gpt-3.5-turbo](https://platform.openai.com/docs/models/gpt-3-5-turbo)创建了合成简历数据集。虽然使用合成数据需要我们带着怀疑的态度看待结果，但这个例子仍然提供了一个如何使用文本嵌入进行分类的有益演示。

示例代码和数据在[GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/tree/main/LLMs/text-embeddings)中免费提供。

* * *

### 导入

我们首先导入依赖项。在这个例子中，我使用来自[OpenAI](https://platform.openai.com/docs/guides/embeddings)的文本嵌入模型，这需要一个 API 密钥。如果你对 OpenAI API 不熟悉，我在本系列的[前一篇文章](https://towardsdatascience.com/cracking-open-the-openai-python-api-230e4cae7971)中提供了一个面向初学者的入门指南。在这里，我的 API 密钥存储在一个名为*sk.py*的单独文件中。

```py
import openai
from sk import my_sk

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import roc_auc_score
```

接下来，我们将我们的合成训练数据集作为 Pandas 数据框读取。数据来自一个包含简历文本和相关角色的两列的.csv 文件。

```py
df_resume = pd.read_csv('resumes/resumes_train.csv')
```

### 生成嵌入

为了将简历转换为嵌入，我们可以通过以下函数对 OpenAI API 进行简单的 API 调用。

```py
def generate_embeddings(text, my_sk):
    # set credentials
    client = openai.OpenAI(api_key = my_sk)

    # make api call
    response = client.embeddings.create(
        input=text,
        model="text-embedding-3-small"
    )

    # return text embedding
    return response.data
```

我们现在可以将此函数应用于数据框中的每一份简历，并将结果存储在列表中。

```py
# generate embeddings
text_embeddings = generate_embeddings(df_resume['resume'], my_sk)

# extract embeddings
text_embedding_list = 
  [text_embeddings[i].embedding for i in range(len(text_embeddings))]
```

### 在数据框中存储嵌入

接下来，我们将创建一个新的数据框来存储文本嵌入和我们的模型训练目标变量。

```py
# define df column names
column_names = 
  ["embedding_" + str(i) for i in range(len(text_embedding_list[0]))]

# store text embeddings in dataframe
df_train = pd.DataFrame(text_embedding_list, columns=column_names)

# create target variable
df_train['is_data_scientist'] = df_resume['role']=="Data Scientist"
```

### 模型训练

在我们的训练数据准备就绪后，我们现在可以用一行代码训练我们的分类模型。在这里，我使用了一个随机森林分类器，这在之前的文章中已经讨论过（[`towardsdatascience.com/10-decision-trees-are-better-than-1-719406680564`](https://towardsdatascience.com/10-decision-trees-are-better-than-1-719406680564)）。

```py
# split variables by predictors and target
X = df_train.iloc[:,:-1]
y = df_train.iloc[:,-1]

# train rf model
clf = RandomForestClassifier(max_depth=2, random_state=0).fit(X, y)
```

### 模型评估

为了快速了解模型的表现，我们可以在训练数据上对其进行评估。在这里，我计算了[平均准确率](https://scikit-learn.org/stable/modules/model_evaluation.html#accuracy-score)和 ROC 曲线下的面积（即[AUC](https://scikit-learn.org/stable/modules/model_evaluation.html#roc-metrics)）。

```py
# model accuracy for training data
print(clf.score(X,y))

# AUC value for training data
print(roc_auc_score(y, clf.predict_proba(X)[:,1]))

# output
# 1
# 1
```

训练数据集上的准确率和 AUC 值为 1 表明了完美的性能，这是*可疑的*。因此，让我们在模型以前从未见过的测试数据集上对其进行评估。

```py
# import testing data
df_resume = pd.read_csv('resumes/resumes_test.csv')

# generate embeddings
text_embedding_list = generate_embeddings(df_resume['resume'], my_sk)
text_embedding_list = 
  [text_embedding_list[i].embedding for i in range(len(text_embedding_list))]

# store text embeddings in dataframe
df_test = pd.DataFrame(text_embedding_list, columns=column_names)

# create target variable
df_test['is_data_scientist'] = df_resume['role']=="Data Scientist"

# define predictors and target
X_test = df_test.iloc[:,:-1]
y_test = df_test.iloc[:,-1]
```

```py
# model accuracy for testing data
print(clf.score(X_test,y_test))

# AUC value for testing data
print(roc_auc_score(y_test, clf.predict_proba(X_test)[:,1]))

# output
# 0.98
# 0.9983333333333333
```

### **解决过拟合问题**

虽然模型在应用于测试数据时表现良好，但仍有可能是过拟合，原因有两个。

**第一**，我们有 1537 个预测因子，只有 100 份简历需要预测，因此模型“记住”训练数据中的每个示例并不困难。**第二**，训练和测试数据是以类似的方式从[gpt-3.5-turbo](https://platform.openai.com/docs/models/gpt-3-5-turbo)生成的。因此，它们具有许多共同特征，这使得分类任务比应用于真实数据时更容易。

我们可以采用许多技巧来**克服过拟合问题**，例如，使用预测因子重要性排名减少预测因子数量，增加叶节点中的最小样本数，或者使用像逻辑回归这样的简单分类技术。然而，如果我们的目标是将在实际环境中使用此模型，最佳选择是收集**更多数据**并使用**来自现实世界的简历**。

## **用例 2：语义搜索**

接下来，让我们看看语义搜索。与基于关键字的搜索不同，语义搜索**基于用户查询的*含义*生成结果**，而不是特定的单词或短语。

例如，基于关键字的搜索可能不会为查询“*我需要有人构建我的数据基础设施*”提供很好的结果，因为它没有具体提到构建数据基础设施的角色（即，数据工程师）。然而，这对于语义搜索来说不是问题，因为它可以将查询与具有类似经验的人（如“*精通数据建模、ETL 流程和数据仓库*”）相匹配。

在这里，我们将使用文本嵌入来使这种搜索在之前用例中的相同数据集上成为可能。示例代码（再次）可在[GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/tree/main/LLMs/text-embeddings)中找到。

* * *

### 导入

我们首先导入依赖项和合成数据集。

```py
import numpy as np
import pandas as pd

from sentence_transformers import SentenceTransformer

from sklearn.decomposition import PCA
from sklearn.metrics import DistanceMetric

import matplotlib.pyplot as plt
import matplotlib as mpl
```

```py
df_resume = pd.read_csv('resumes/resumes_train.csv')

# relabel random role as "other"
df_resume['role'][df_resume['role'].iloc[-1] == df_resume['role']] = "Other" 
```

### 生成嵌入

接下来，我们将生成文本嵌入。我们不会使用 [OpenAI API](https://platform.openai.com/docs/guides/embeddings)，而是使用来自 [Sentence Transformers](https://www.sbert.net/) Python 库的开源模型。这个模型专门针对语义搜索进行了微调。

```py
# import pre-trained model (full list: https://www.sbert.net/docs/pretrained_models.html)
model = SentenceTransformer("all-MiniLM-L6-v2")

# encode text
embedding_arr = model.encode(df_resume['resume'])
```

为了查看数据集中不同的简历及其在概念空间中的相对位置，我们可以使用 [PCA](https://towardsdatascience.com/principal-component-analysis-pca-79d228eb9d24) 来降低嵌入向量的维度，并在 2D 图上可视化数据（代码在 [GitHub](https://github.com/ShawhinT/YouTube-Blog/blob/main/LLMs/text-embeddings/2-semantic-search.ipynb) 上）。

从这个视角来看，我们看到特定职位的简历往往聚集在一起。

![按角色着色的简历嵌入的 2D 图。图片由作者提供。](img/ab70d117ba121afaa12c4844030124ea.png)

按角色着色的简历嵌入的 2D 图。图片由作者提供。

### 语义搜索

现在，为了在这些简历上执行语义搜索，我们可以取一个用户查询，将其转换为文本嵌入，然后在嵌入空间中返回最近的简历。以下是代码中的样子。

```py
# define query
query = "I need someone to build out my data infrastructure"

# encode query
query_embedding = model.encode(query)
```

```py
# define distance metric (other options: manhattan, chebyshev)
dist = DistanceMetric.get_metric('euclidean')

# compute pair-wise distances between query embedding and resume embeddings
dist_arr = 
  dist.pairwise(embedding_arr, query_embedding.reshape(1, -1)).flatten()
# sort results
idist_arr_sorted = np.argsort(dist_arr)
```

打印出前 10 个结果的职位，我们看到几乎都是数据工程师，这是一个好兆头。

```py
# print roles of top 10 closest resumes to query in embedding space
print(df_resume['role'].iloc[idist_arr_sorted[:10]])
```

![](img/d31fbea83c05b0ce792f91a0c4b2c08d.png)

让我们来看看顶级搜索结果中的简历。

```py
# print resume closest to query in embedding space
print(df_resume['resume'].iloc[idist_arr_sorted[0]])
```

```py
**John Doe**

---

**Summary:**
Highly skilled and experienced Data Engineer with a strong background in 
designing, implementing, and maintaining data pipelines. Proficient in data 
modeling, ETL processes, and data warehousing. Adept at working with large 
datasets and optimizing data workflows to improve efficiency.

---

**Professional Experience:**
- **Senior Data Engineer**  
  XYZ Tech, Anytown, USA  
  June 2018 - Present  
  - Designed and developed scalable data pipelines to handle terabytes of data daily.
  - Optimized ETL processes to improve data quality and processing time by 30%.
  - Collaborated with cross-functional teams to implement data architecture best practices.

- **Data Engineer**  
  ABC Solutions, Sometown, USA  
  January 2015 - May 2018  
  - Built and maintained data pipelines for real-time data processing.
  - Developed data models and implemented data governance policies.
  - Worked on data integration projects to streamline data access for business users.

---

**Education:**
- **Master of Science in Computer Science**  
  University of Technology, Cityville, USA  
  Graduated: 2014

- **Bachelor of Science in Computer Engineering**  
  State College, Hometown, USA  
  Graduated: 2012

---

**Technical Skills:**
- Programming: Python, SQL, Java
- Big Data Technologies: Hadoop, Spark, Kafka
- Databases: MySQL, PostgreSQL, MongoDB
- Data Warehousing: Amazon Redshift, Snowflake
- ETL Tools: Apache NiFi, Talend
- Data Visualization: Tableau, Power BI

---

**Certifications:**
- Certified Data Management Professional (CDMP)
- AWS Certified Big Data - Specialty

---

**Awards and Honors:**
- Employee of the Month - XYZ Tech (July 2020)
- Outstanding Achievement in Data Engineering - ABC Solutions (2017)
```

尽管这是一份虚构的简历，但候选人很可能具备满足用户需求的所有必要技能和经验。

另一种查看搜索结果的方法是使用之前的 2D 图。以下是几个查询的样子（见图标题）。

![2D PCA 图，展示 3 个不同查询的结果。图片由作者提供。](img/99e9cb46fc3e7be9f0819f0a689e0604.png)

2D PCA 图，展示 3 个不同查询的结果。图片由作者提供。

### **改进搜索**

虽然这个简单的搜索示例在将特定候选人匹配到给定查询方面做得很好，但它并不完美。一个缺点是当用户查询包含特定技能时。例如，在查询 "*具有 Apache Airflow 经验的数据工程师*" 中，只有前 5 个结果中有 1 个具有 Airflow 经验。

这表明 **语义搜索并不在所有情况下都比基于关键字的搜索更好**。每种方法都有其优势和劣势。

因此，一个健壮的搜索系统将采用所谓的 **混合搜索**，它 **结合了两种技术的最佳之处**。虽然有许多设计此类系统的方法，但一种简单的方法是将基于关键字的搜索应用于过滤结果，然后进行语义搜索。

提高搜索的两种额外策略是使用 **重排器** 和 **微调文本嵌入**。

**重排器**是一个直接比较两段文本的模型。换句话说，不是通过嵌入空间中的距离度量来计算文本片段之间的相似度，而是重排器直接计算这样的相似度分数。

重排序器通常用于优化搜索结果。例如，可以使用语义搜索返回前 25 个结果，然后使用重排序器进一步优化到前 5 个。

**微调文本嵌入**涉及**为特定领域调整嵌入模型**。这是一个强大的方法，因为大多数嵌入模型基于广泛的文本和知识集合。因此，它们可能无法最优地组织特定行业（例如数据科学和人工智能）的概念。

> [**YouTube-Blog/LLMs/text-embeddings 在 main · ShawhinT/YouTube-Blog**](https://github.com/ShawhinT/YouTube-Blog/tree/main/LLMs/text-embeddings)

## 结论

尽管每个人都似乎专注于人工智能代理和助手的潜力，但最近的文本嵌入模型创新为简单而高价值的机器学习用例打开了无数机会。

在这里，我们回顾了两个广泛适用的用例：文本分类和语义搜索。文本嵌入使得基于大型语言模型 (LLM) 的方法更简单、更便宜，同时仍然捕捉到大部分价值。

**更多关于大型语言模型 (LLMs) 的内容 👇**

> [**大型语言模型 (LLMs)**](https://shawhin.medium.com/list/8e009ae3054c)

* * *

## 资源

**联系**: [我的网站](https://shawhintalebi.com/) | [预约通话](https://calendly.com/shawhintalebi)

**社交媒体**: [YouTube 🎥](https://www.youtube.com/channel/UCa9gErQ9AE5jT2DZLjXBIdA) | [LinkedIn](https://www.linkedin.com/in/shawhintalebi/) | [Instagram](https://www.instagram.com/shawhintalebi)

**支持**: [买我一杯咖啡](https://www.buymeacoffee.com/shawhint) ☕️

> [**免费获取我写的每一篇新文章**](https://shawhin.medium.com/subscribe)

* * *

[1] [`youtu.be/A8HEPBdKVMA?si=PA4kCnfgd3nx24LR`](https://youtu.be/A8HEPBdKVMA?si=PA4kCnfgd3nx24LR)

[2] R. Patil, S. Boit, V. Gudivada 和 J. Nandigam, "[NLP 中文本表示和嵌入技术的综述](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10098736)," 发表在 IEEE Access，第 11 卷，第 36120–36146 页，2023 年，doi: 10.1109/ACCESS.2023.3266377.
