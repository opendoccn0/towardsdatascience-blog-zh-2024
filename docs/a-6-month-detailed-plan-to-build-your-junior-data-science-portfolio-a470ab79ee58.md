# 建立您的初级数据科学投资组合的 6 个月详细计划

> 原文：[`towardsdatascience.com/a-6-month-detailed-plan-to-build-your-junior-data-science-portfolio-a470ab79ee58`](https://towardsdatascience.com/a-6-month-detailed-plan-to-build-your-junior-data-science-portfolio-a470ab79ee58)

如果您刚刚完成学位或正在寻找第一份工作，[这篇文章](https://towardsdatascience.com/what-you-need-to-know-before-switching-to-a-data-science-career-in-2024-9d6d623f1438)就是为您准备的。如果您仍在攻读学位或尚未开始数据科学之旅，您可能首先想查看这篇文章。

如您所知，数据科学工作市场比以往任何时候都更具竞争力。仅仅拥有学位或学术项目是不够的，无法让您在人群中脱颖而出。您需要实际、动手的项目来展示您的技能。

对于那些不了解我的人来说，我的旅程始于十年前，当时我在一所工程学院获得了应用数学学位。从那时起，我在各个行业工作过，从水到能源，还担任过讲师。我也招聘过初级数据科学家，现在我打算向您展示如何构建完美的投资组合，以帮助您获得第一份工作。

* * *

### **今日菜单** 🍔

+   🍛 如何规划您的 6 个月旅程以创建您的数据科学投资组合。

+   🍔 开始前的准备工作。

+   🥤将使您的投资组合腾飞的 8 个项目。

+   🍰 有效部署您的投资组合。

* * *

## 让我们谈谈规划 📅

![pixabay.com](img/135e81e9052dc0912aac8b442cc9c712.png)

[pixabay.com](https://pixabay.com/)

如果您在数据科学领域工作，我相信您是一个喜欢安排和规划以跟上趋势的人。基于您处于研究阶段的假设，我制定了这个时间表，假设您每周将投入**10 小时**来构建您的投资组合。当然，如果您有更多时间或比较忙，请随意调整此计划。

+   该计划从 2025 年 1 月开始。

+   为每个项目分配的时间假设您已经上过数据科学课程，并对每个主题有基本了解。如果您还没有处理过图像/文本数据，或者还没有使用过云或设置数据库，那没关系。您至少应该熟悉 Python、Pandas、NumPy、一些可视化库、基本的机器学习算法以及一点 SQL。

![由作者创建](img/7a865957312efd0e8c9928d4b0f5d748.png)

由作者创建

根据这个时间表，您在六月底前还有两周的时间可用。我还假设在接下来的六个月里，您可能会休息两周 ☀️。

为了充分利用您的组合构建之旅，我建议事先设置所有必要的工具和账户。这样，您可以专注于您的项目和数据，而不会受到干扰。我建议稍后创建的唯一账户是云账户，因为大多数提供商都提供大约一个月的免费层，您将希望将其用于部署。

## 您的 5 小时准备工作以一切准备就绪 ⏱️✨

**1. 安装 Anaconda 或 Miniconda** Anaconda 或 Miniconda 对于管理包和环境至关重要。安装其中一个以开始。

**2. 准备您的 Conda 环境** 熟悉基本的`conda`命令（这不是本教程的重点）。然后，创建以下环境以避免未来几个月在库安装时出现问题：

+   **机器学习项目环境**：安装 Pandas、NumPy、Scikit-Learn、StatsModels、Seaborn、Matplotlib 和 Plotly。

+   **SQL 项目环境**：安装连接 Python 到数据库所需的包。

+   **深度学习项目环境**：对于图像和文本数据，安装 TensorFlow 以及数据准备和特征提取所需的库。

+   **部署和监控项目环境**：安装 ML 包以及 MLflow 和 FastAPI。稍后，根据需要添加您选择的云提供商的包（例如，Azure、AWS）。

```py
conda create -n ml_env 
conda create -n sql_env 
conda create -n dl_env 
conda create -n deploy_env
```

一旦创建了环境，就分别激活每个环境，并使用 requirements.txt 文件安装必要的包。如果您更喜欢其他库，可以自由更改包，但包含的包应该能满足您的大部分需求。

### **3. 安装 VS Code**

+   VSCode 是一个优秀的代码编辑器，与 Python 和 Jupyter Notebooks 集成良好。从[`code.visualstudio.com/`](https://code.visualstudio.com/)下载并安装它。

+   安装 VS Code 的 Jupyter 插件以用于 Notebooks。

+   打开一个笔记本，确保您知道如何在 VS Code 中切换环境：在 VS Code 中打开命令面板（Cmd/Ctrl + Shift + P），然后选择**Python: Select Interpreter**。您应该会看到这里列出的您创建的环境。

### **4. 设置 GitHub**

+   如果您没有 GitHub 账户，现在就创建一个。如果您已经有了，请转到 GitHub 并为每个项目创建一个仓库（您将为您的组合工作而有 8 个项目要处理：您可以在下面查看项目名称）。

+   在您的 VS Code 终端或您偏好的任何终端中，导航到您将存储所有项目的根目录。您可能将其命名为"Portfolio"。将每个仓库逐个克隆到这个目录中：

```py
git clone <your-repo-url>
```

### **5. 使用 Sakila 数据库安装 SQL**

+   SQL 技能对于数据科学至关重要，Sakila 数据库是练习 SQL 查询的绝佳资源。要安装 MySQL，请从[MySQL 的网站](https://dev.mysql.com/downloads/installer/)下载安装程序。

+   然后，使用此指南下载 Sakila 数据库：[如何在 MySQL 中使用 Sakila 数据库](https://codingnomads.com/how-to-use-the-sakila-database-in-mysql)。（你将在你的一个项目中使用它）。

+   现在，打开任何测试笔记本并确认你可以将 Python 连接到 MySQL。

```py
#Créer une connexion à la base de données MySQL
engine = create_engine("mysql://root:root@localhost:3306/sakila", echo=True)
conn = engine.connect()
print(engine)
```

### **6. 安装 Tableau 并创建你的云账户**

+   Tableau 是数据可视化和创建交互式仪表板的理想选择，这对于项目 2 是必需的。从 Tableau 的网站上下载 **Tableau Public**（免费）。

+   **云账户**：在这个阶段，开始考虑你想要使用哪个云服务。我个人推荐 **Azure**，因为它用户友好且易于调试。**Heroku** 也是 API 部署的一个很好的选择，如果你有 GitHub 学生账户，你可以免费使用它！

太棒了！你已经成功设置了你的工作环境，现在你准备好开始你的 6 个月旅程来构建你的作品集。让我们开始吧。

* * *

## 项目 1：分析全球教育和经济数据

**目标**：分析全球教育和经济数据以了解趋势并识别关键指标。这些数据具有挑战性，需要高级数据准备技能。

**数据源**：[世界银行教育统计数据（EdStats）](https://datacatalog.worldbank.org/search/dataset/0038480)

**步骤：**

+   使用 pandas 导入数据集。

+   显示汇总统计和分布图。

+   快速选择要处理的相应列、国家和年份（数据集可能非常复杂，尝试在开始时将其简化）。

+   使用不同的合并技术合并必要的文件。

+   分析缺失数据并检测异常值。使用简单方法（如中位数）替换 NaN。

+   创建各种图表以可视化按年份的数据可用性。

+   使用高级 pandas 函数（如 `pivot` 和 `melt`）将数据重塑为综合格式，按国家、指标和年份组织数据。

+   标准化数据并计算分数以捕捉区域间的趋势。

+   探索高级数据插补方法（例如 K-最近邻）和特征减少方法（例如主成分分析）。

+   使用高级统计测试（例如 ANOVA）来了解数据之间的关系。

**库**：pandas、numpy、matplotlib、seaborn、scipy、missingno、sklearn、statsmodels、plotly。

## **项目 2：使用 Sakila 数据库的 Python、MySQL 和 Tableau**

![pixabay.com](img/e8aa6bf673e4f48292e66a701b5333fd.png)

[pixabay.com](https://pixabay.com/)

**目标**：使用 SQL 和 Tableau 分析和可视化 Sakila 数据库中的数据。

**数据源**：[Sakila 数据库（MySQL）](https://dev.mysql.com/doc/sakila/en/)

**方法**：设计 ER 模型，执行高级 SQL 查询，连接到 Tableau，并构建交互式仪表板。

**步骤：**

**1. 将 Python 连接到 MySQL：**

+   使用 SQLAlchemy 将 Python 连接到 MySQL Sakila 数据库。

+   运行高级 SQL 查询以提取关键见解，例如顶级演员、按类别划分的收入和租赁模式。

**2. 将 Tableau 连接到 MySQL**：

+   在 Tableau 中连接到本地 Sakila MySQL 数据库。

+   导入相关表并根据需要设置分析所需的关系。

**3. 在 Tableau 中构建可视化**：

+   **按类别划分的收入**：创建一个条形图，显示按类别的收入分布。

+   **按租赁次数最多的电影**：显示最常租赁电影的图表。

+   **店铺性能**：可视化每个店铺的租赁次数和收入。

+   **时间序列趋势**：使用折线图分析租赁活动随时间的变化。

**4. 仪表板创建**：

+   将可视化组合到 Tableau 仪表板中，添加过滤器以实现交互式洞察。

+   将您的仪表板保存为 Tableau 文件。考虑将其发布在 Tableau Public 上以获取免费 URL，或者截图以包含在演示文稿中。

**库和工具**：pandas、SQLAlchemy（用于 MySQL 连接）、Tableau。

## 项目 3：预测能耗

![pixabay.com](img/470dfafd5ac7bd09696888676b4b1453.png)

[pixabay.com](https://pixabay.com/)

**目标**：预测建筑能耗以帮助实现气候行动目标。

**数据来源**：[西雅图 2016 年建筑能耗基准](https://data.seattle.gov/Permitting/2016-Building-Energy-Benchmarking/2bpz-gwpy/data_preview)

**方法：** 使用机器学习分析和预测建筑能耗。

**步骤：**

+   清洗和预处理数据。

+   执行特征工程以创建有意义的变量。

+   标准化数值特征并对分类变量进行编码。

+   将数据分为训练集和测试集。

+   基准不同模型（例如，岭回归/lasso 回归、SVM、随机森林、XGBoost）。

+   调整超参数以优化模型性能指标。

+   使用其他评估指标 R2、RMSE、MAE。

+   选择最佳模型。

+   在测试数据上评估模型并分析其与训练数据的连贯性。

+   解释模型结果和特征重要性。

**库**：pandas、numpy、matplotlib、seaborn、sklearn、shap、plotly。

## 项目 4：客户细分

![pixabay.com](img/367b49f8694909471d3e5761e3627e17.png)

[pixabay.com](https://pixabay.com/)

**目标：** 使用聚类技术细分客户，以识别巴西电子商务数据中的不同群体。

**数据来源**：[Olist 的巴西电子商务公共数据集](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

**方法：** 基于购买行为应用无监督学习以发现客户细分。

**步骤：**

+   合并和清洗数据。

+   执行特征工程以提取有用的特征。

+   尝试聚类算法（`KMeans`, `DBSCAN`, `AgglomerativeClustering`）。

+   根据轮廓分数、davies bouldin 和扭曲度指标优化超参数（例如，聚类数量）。

+   分析和可视化聚类。

**库**：pandas、numpy、matplotlib、seaborn、sklearn、yellowbrick。

## 项目 5：图像分类器

![pixabay.com](img/37fcf953ff4fc6ea92249b8bdbcba2eb.png)

[pixabay.com](https://pixabay.com/)

**目标：** 实现一个深度学习模型，用于从 STL-10 数据集分类图像。

**数据源：** [STL-10 图像识别数据集](https://www.kaggle.com/datasets/jessicali9530/stl10)

**方法：** 探索并应用卷积神经网络（CNN）和迁移学习进行图像分类。

**步骤：**

+   探索数据集。

+   预处理图像（调整大小、归一化）。

+   从头构建 CNN。

+   使用迁移学习模式。

+   训练模型并调整超参数。

+   评估模型准确性和进行预测。

**库：** pandas、numpy、matplotlib、tensorflow、keras、cv2、skimage。

## 项目 6：Stack Overflow 问题标签

![pixabay.com](img/c721016d35175edad4faac2fcbb6c819.png)

[pixabay.com](https://pixabay.com/)

**目标：** 使用 NLP 技术预测 Stack Overflow 问题的标签。

**数据源：** [Stack Overflow API 或数据集](https://data.stackexchange.com/stackoverflow/query/new)。

**方法：** 利用自然语言处理将文本数据分类到多个标签。

**步骤：**

+   使用清理数据。

+   使用 TF-IDF 提取特征。

+   应用 ML 算法（例如，逻辑回归）进行多标签分类。

+   使用高级 NLP 模型（BERT、Doc2Vec）进行特征提取实验。

+   评估模型性能并调整超参数。

+   您可以使用相同的指标来比较经典和更高级的方法，如准确率。

**库：** pandas、numpy、matplotlib、tensorflow、gensim、spacy、transformers。

## 项目 7：API 和仪表板

![pixabay.com](img/ce861f840373d169bc43496b501d5695.png)

[pixabay.com](https://pixabay.com/)

**目标：** 将模型作为 API 部署并构建用于实时交互的仪表板。

**数据源：** 使用项目 6 的模型。

**方法：** 序列化机器学习模型并通过 API 部署，然后使用 streamlit 构建仪表板以供用户交互。

**步骤：**

+   使用 **joblib** 序列化模型。

+   使用 FastAPI 创建 API 以进行模型推理。

+   使用 Streamlit 开发仪表板以与 API 交互。

+   将 API 和仪表板部署到 Heroku 或云服务之类的平台。（在此步骤中，请确保您已设置云账户。如果您想更进一步，您也可以安装 Docker 并在部署前使用它。）

**库和工具：** fastapi、streamlit、pickle、joblib、docker、azure/heroku。

## 项目 8：监控和 MLOps

![pixabay.com](img/9a440ce0521397ff6c6a134cb72456c5.png)

[pixabay.com](https://pixabay.com/)

**目标：** 实施 MLOps 实践，包括模型监控、实验跟踪和自动化部署。

**数据源：** 使用项目 7。

**方法：** 集成 MLflow 以跟踪实验，添加 GitHub Actions 的自动化部署。

**步骤：**

+   设置 MLflow 以跟踪实验和模型版本。

+   将模型工件部署到云存储解决方案。

+   配置 GitHub Actions 以实现 CI/CD 并自动化 API 部署（如果您想更进一步，您也可以在此步骤中使用 Docker）。

**库**：MLflow、GitHub Actions、Azure、pickle、joblib、docker。

* * *

哇哦，恭喜！🎉 你已经到达了你的作品集的最终阶段。现在是你完善一切的时候了。别忘了你为此计划了 10 个小时。遵循以下步骤：

**1. 清理和文档化**

+   在进行过程中给你的笔记本添加 Markdown 解释。

+   在你的 Python 文件中添加注释，并在需要时清理或优化代码。

**2. 推送到 GitHub**

+   将所有项目上传到 GitHub。

+   为每个项目包含一个 requirements.txt 文件。

**3. 为每个项目创建一个 README，其中包含**

+   项目标题、描述和数据来源

+   安装说明

+   项目结构

+   结果和分析

+   局限性和未来工作

**4. 仪表板项目**

+   如果仪表板 URL 不可访问，请截图并创建一个干净的演示文稿。将这些添加到 GitHub。

你可以在这里停止，因为你现在应该已经在 GitHub 上有一个完整且清晰的作品集。然而，如果你想更加突出，考虑将你的作品集部署到一个网站上 🌐 。我个人建议以下选项：

+   **GitHub Pages**：从这里开始创建一个快速、免费的个人网站。它非常适合链接到你的 GitHub 仓库、分享项目描述以及在一个地方组织你的工作。

+   **Streamlit**：用于交互式项目，以展示你的数据科学和机器学习技能。它可以直接从 GitHub 部署应用程序，为你的作品集添加一个动态层。

+   **Wix 或 WordPress**：如果你想有一个经过抛光、可定制的网站，包含如个人简介或博客文章等额外内容，请考虑这些选项。它们非常适合创建无需编码的视觉吸引人的作品集。

## 一些建议**📌** :

+   **在 2025 年 1 月之前**：完成你的准备工作并设置你的环境（安装必要的工具、创建 GitHub 仓库并设置虚拟环境）。

+   **规划你的时间**：为你的项目安排每周 10 个小时，并尽量保持一致的每周时间表。

+   **将每个项目**分解成更小的任务。在开始每个项目之前，详细规划每一步。

+   **在每个项目结束时请求代码审查**，从你的数据网络中的某人那里。

+   **创建学习日志文档**：不要等到项目结束时才整理代码或推送到 GitHub。定期推送以避免丢失工作。

+   **保持灵活**：根据其他承诺（例如，工作、实习、工作研究）调整你的计划。

+   **创建学习日志文档**：在每个项目之后，写下你学到的内容以及简要的解释。注意任何你使用了但并未完全理解的概念，以便你可以在以后重新访问它们。这个日志将对面试准备很有价值。

+   **使用 Notion、Word 或 Google Drive**：为了跟踪你的进度，将你的日志保存在可靠的地方，以免丢失。

我已经指导了数百名初级数据科学家，并代表我的客户为不同的团队招聘。如果你遵循这个作品集计划，它将使你的旅程更加顺利

继续学习，保持积极，你将做得很好！祝你好运！

感谢您的阅读！

> ***注意：**本文的部分内容最初是用法语撰写的，并在 ChatGPT 的帮助下翻译成英语。*

如果您觉得这篇文章信息丰富且有帮助，请毫不犹豫地👏并关注我在[Medium](https://medium.com/@sabrine.bendimerad1) | [LinkedIn](https://www.linkedin.com/in/sabrine-bendimerad-43570b107/)上的账号。
