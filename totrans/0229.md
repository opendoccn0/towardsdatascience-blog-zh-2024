# ChatGPT vs. Claude vs. Gemini 数据分析（第二部分）：谁在 EDA 方面最出色？

> 原文：[`towardsdatascience.com/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-2-whos-the-best-at-eda-6ed5a4a6f008`](https://towardsdatascience.com/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-2-whos-the-best-at-eda-6ed5a4a6f008)

## 目录

· 上下文 · 什么是 EDA · 评估标准 · 问题设置 · ChatGPT-4o · Claude 3.5 Sonnet · Gemini Advanced · 最终结果

## 上下文

欢迎回到我系列的第二部分，***ChatGPT vs. Claude vs. Gemini 数据分析！*** 在这个系列中，我旨在比较这些 AI 工具在各个数据科学和分析任务上的表现，以帮助数据爱好者和专业人士选择最适合他们需求的最佳 AI 助手。如果你错过了[第一篇文章](https://medium.com/towards-data-science/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-1-821086810318)，我比较了它们在编写和优化 SQL 查询方面的表现——务必查看！

尽管 2024 年奥运会已经结束，但我们的 AI 竞赛才刚刚升温。到目前为止，Claude 3.5 Sonnet 已经领先！但它能保持领先地位，还是 ChatGPT 和 Gemini 能迎头赶上？🏆

在这篇文章的第二部分，我们将关注它们独立进行探索性数据分析（EDA）的能力。作为一名数据科学家，想象一下拥有一个能够即时提供数据洞察和建议的人工智能工具，以便对新的数据集进行高级分析和建模是多么方便。让我们看看哪个模型能提供最佳的 EDA。

![DALL·E 的图片](img/d47e990088ff6306d3b70eb77174c70b.png)

DALL·E 的图片

* * *

## 什么是 EDA

探索性数据分析（EDA）是检查和分析数据集以了解其主要特征的过程，通常使用可视化技术。它包括数据清洗、汇总统计和识别数据中的模式、趋势和关系。目标是揭示指导进一步分析或建模的见解，确保在进入更复杂任务之前对数据进行彻底理解。EDA 的关键组成部分包括：

1.  **数据检查**：了解数据集的结构（例如，行数、列数、数据类型）和预览样本数据。

1.  **数据清洗**：纠正数据类型，处理缺失值，以及验证数据（例如，确保在必要时值是唯一的）。

1.  **单变量分析**：对单个列进行描述性统计（例如，均值、中位数、分位数）并使用可视化。

1.  **双变量和多变量分析**：探索成对和多个变量集之间的关系。

1.  **见解和建议**：生成见解和可操作的推荐，以指导进一步的分析或建模。

## 评估标准

我们将在“自动驾驶”模式下评估这三个工具，只提供一个提示来进行 EDA，并看看它们能走多远。评估将基于五个关键方面：

**1. 完整性（5 分）**：EDA 报告是否涵盖了包括数据检查、数据清洗、单变量分析、多变量分析和洞察在内的五个基本方面？

**2. 准确性（4 分）**：报告中的统计计算、可视化、洞察或结论有多准确？

**3. 可视化质量（4 分）**：可视化是否清晰、可解释且与报告相关？

**4. 洞察力（4 分）**：报告是否基于识别出的模式、趋势或关系产生了洞察？

**5. 可重复性和文档（3 分）**：报告是否得到了良好的记录，使得其他人可以重复分析？

请在下面的表格中找到详细的评分标准：

![评估标准（作者图片）](img/73e5a79ce2b13dc777d28d3823798ca7.png)

**评估标准（作者图片）**

## 问题设置

这里是我们用于这次评估的数据集：来自 Kaggle 的[客户人格分析数据集](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) ([CC0: 公共领域](https://creativecommons.org/publicdomain/zero/1.0/) 许可证)。

下面是我的提示：

```py
You are a data scientist at a grocery chain. 
You have a dataset with your customers' demographic info, 
purchase data, and marketing campaign history. 
Your objective today is to conduct a thorough exploratory data analysis (EDA) 
of this dataset with necessary data cleaning, analysis and visualizations, 
clear insights, and actionable recommendations. 
Your EDA will be used to better understand the customers, 
influence product strategies based on customer behaviors, 
and inform further customer segment analysis and modeling.

Here are the column descriptions:
1\. People
-ID: Customer's unique identifier
-Year_Birth: Customer's birth year
-Education: Customer's education level
-Marital_Status: Customer's marital status
-Income: Customer's yearly household income
-Kidhome: Number of children in customer's household
-Teenhome: Number of teenagers in customer's household
-Dt_Customer: Date of customer's enrollment with the company
-Recency: Number of days since customer's last purchase
-Complain: 1 if the customer complained in the last 2 years, 0 otherwise
2\. Products
-MntWines: Amount spent on wine in last 2 years
-MntFruits: Amount spent on fruits in last 2 years
-MntMeatProducts: Amount spent on meat in last 2 years
-MntFishProducts: Amount spent on fish in last 2 years
-MntSweetProducts: Amount spent on sweets in last 2 years
-MntGoldProds: Amount spent on gold in last 2 years
3\. Promotion
-NumDealsPurchases: Number of purchases made with a discount
-AcceptedCmp1: 1 if customer accepted the offer in the 1st campaign, 0 otherwise
-AcceptedCmp2: 1 if customer accepted the offer in the 2nd campaign, 0 otherwise
-AcceptedCmp3: 1 if customer accepted the offer in the 3rd campaign, 0 otherwise
-AcceptedCmp4: 1 if customer accepted the offer in the 4th campaign, 0 otherwise
-AcceptedCmp5: 1 if customer accepted the offer in the 5th campaign, 0 otherwise
-Response: 1 if customer accepted the offer in the last campaign, 0 otherwise
4\. Place
-NumWebPurchases: Number of purchases made through the company's website
-NumCatalogPurchases: Number of purchases made using a catalogue
-NumStorePurchases: Number of purchases made directly in stores
-NumWebVisitsMonth: Number of visits to company's website in the last month
```

* * *

## ChatGPT-4o

**总分：19/20**

**1. 完整性（5/5）**

ChatGPT 的 EDA 响应从总结它将采取的步骤开始，涵盖了 EDA 的五个关键组成部分。

+   **数据检查**：使用 ChatGPT 进行数据分析的一个优点是它允许通过直接在界面中展开数据集来轻松预览数据集。

![ChatGPT - 数据检查（作者图片）](img/fc049fb250d45e387dc96e9d22f66822.png)

ChatGPT – 数据检查（作者图片）

+   **数据清洗**：ChatGPT 执行了必要的步骤，包括填充缺失值和纠正数据类型。对于缺失值，它仔细评估了`收入`的分布，并决定用中位数收入进行插补，提供了合理的解释。

![ChatGPT - 数据清洗（作者图片）](img/23f963fa95fdd7b209414f5bba76932f.png)

ChatGPT – 数据清洗（作者图片）

+   **单变量分析**：ChatGPT 分析了包括`年龄`、`收入`、`婚姻状况`和`教育程度`在内的关键特征的分布，并提供了发现总结。

![ChatGPT - 单变量分析（作者图片）](img/f914e298928fdb6a7352fe0d47bc6365.png)

ChatGPT – 单变量分析（作者图片）

+   **双变量和多变量分析**：ChatGPT 探索了特征对之间的关系，例如收入和总支出之间的相关性，以及按产品类别平均支出的情况。它再次从这些分析中产生了关键洞察。

![ChatGPT - 多变量分析（作者图片）](img/80528e12491dc0dd4a2f17ff28bf3a70.png)

ChatGPT – 多变量分析（作者图片）

+   **见解和建议**：ChatGPT 在每个可视化部分之后提供了关键见解，并据此得出清晰且可操作的建议。

![ChatGPT - 见解（图片由作者提供）](img/fa5b737f70a845bd3bd4fade966eb243.png)

ChatGPT – 见解（图片由作者提供）

**2. 准确性（4/4**）

所有数据清洗、可视化和分析步骤都由 Python 代码支持。手动运行代码并将结果与 Claude 和 Gemini 的结果进行比较后，ChatGPT 的输出是准确的。其见解也与分析结果相符。

**3. 可视化（3/4**）

ChatGPT 创建的可视化标签清晰，图表类型适当，并伴有见解。你还可以轻松下载图表以用于文档和演示。

我唯一的抱怨是，虽然一些简单的可视化是交互式的（允许你悬停在它们上方以查看值），但大多数不是。你可以在我的[上一篇文章](https://medium.com/towards-data-science/evaluating-chatgpts-data-analysis-improvements-interactive-tables-and-charts-622d3e5a3816)中找到我对这一功能的详细评估。因此，我为此潜在改进扣了一分 :)。

![ChatGPT - 非交互式可视化示例（图片由作者提供）](img/be51101b35ad22617e7245f297806f1d.png)

ChatGPT – 非交互式可视化示例（图片由作者提供）

![ChatGPT - 交互式可视化示例（图片由作者提供）](img/f8b914fc7a9df6cb21f93cbd281ecf56.png)

ChatGPT – 交互式可视化示例（图片由作者提供）

**4. 洞察力（4/4**）

如上图所示，ChatGPT 提供了超过四个具体且可操作的见解，因此在这里获得满分。

**5. 可重复性和文档（3/3**）

ChatGPT 以直观的方式构建了报告，每个部分后面都跟着代码片段以确保可重复性。因此，这里给予完全的认可。

![ChatGPT - 代码片段（图片由作者提供）](img/3ee1fe7ca92c671d60e55cd2c3787ee4.png)

ChatGPT – 代码片段（图片由作者提供）

* * *

## Claude 3.5 Sonnet

**总分：16/20**

**1. 完整性（4/5**）

Claude 的报告比 ChatGPT 短得多，主要是因为它没有显示可视化，而只是文本报告。然而，它仍然涵盖了 EDA 的大多数关键组件。

+   **数据检查**：虽然你可以点击上传的 CSV 文件，但预览只是文本格式，这不太容易消化。Claude 也没有提供任何关于数据结构的文本描述。因此，我认为这一步骤是不完整的。

![Claude - 数据检查（图片由作者提供）](img/86e60807d0a275fce40181077ecc7943.png)

Claude – 数据检查（图片由作者提供）

+   **数据清洗**：Claude 的报告从“数据质量和清洗”部分开始，包括如删除缺失值、创建新列和清理分类值等步骤。您可以在附带的代码片段中清楚地看到这些步骤。与选择用中位数填充缺失收入值的 ChatGPT 不同，Claude 简单地删除了包含缺失值的行。鉴于只有 24 行，我认为两种方法都是合理的。

![Claude - 数据清洗（作者图片）](img/4abeff90ae69dfef426f12691590ab03.png)

Claude – 数据清洗（作者图片）

+   **单变量分析**：Claude 在其 Python 脚本中包含了单变量分析代码，并在其报告中混合了见解。

![Claude - 单变量分析（作者图片）](img/f694d4b68688f5dafdee394fd6b86d8b.png)

Claude – 单变量分析（作者图片）

+   **双变量和多变量分析**：同样，在下面的截图中，您可以看到 Claude 的双变量分析发现和相应的代码。

![Claude - 多变量分析（作者图片）](img/8d850aa65944f5194d3c13c5354f4691.png)

Claude – 多变量分析（作者图片）

+   **见解和建议**：在列出见解后，Claude 提供了一套全面的、可操作的推荐方案，包括合理的下一步行动。

![Claude - 见解（作者图片）](img/8c11e37db6e203a632577ac61517a170.png)

Claude – 见解（作者图片）

**2. 准确性（3/4**）

我审查了 Claude 生成的 Python 脚本并手动运行它。虽然大部分代码都是准确的，但包含非数值列的关联矩阵部分抛出了错误。我将这个错误的截图与 Claude 分享，它通过添加`df.select_dtypes(include=[np.number])`来仅过滤数值列，从而纠正了这个问题。

这个小错误导致扣了一分。

![Claude - 准确性（作者图片）](img/a519c5d78a418ec39f23734a421ce411.png)

Claude – 准确性（作者图片）

**3. 可视化（2/4**）

与 ChatGPT 和 Gemini 不同，Claude 没有直接显示可视化；它提供了 Python 脚本。这是因为它不能在 UI 中执行 Python 代码。但它支持运行 JavaScript 和一些其他编程语言。我要求它显示可视化，并编写了带有图表预览的 JavaScript 代码——但脚本中的硬编码数字与数据集不匹配，导致混淆…

我手动运行了 Python 脚本，虽然它们生成了准确的可视化（除了上面提到的关联矩阵错误），但与其他工具相比，整体体验不太友好。因此，我为此限制扣了两分。

![Claude - Javascript 代码和可视化预览（作者图片）](img/cd5ed0a90d2469c5a24193bcd85591f5.png)

Claude – Javascript 代码和可视化预览（作者图片）

**4. 洞察力（4/4**）

尽管缺乏可视化，克劳德的建议富有洞察力和可操作性，涵盖了产品重点策略、活动优化、高价值客户保留和交叉销售机会等方面。对洞察和建议的质量给予了满分。

**5. 可重复性和文档（3/3**）

克劳德的回答结构清晰，以数据清理、洞察、建议和下一步行动的顺序列出要点。底层的 Python 代码可通过右侧的“[艺术品](https://support.anthropic.com/en/articles/9487310-what-are-artifacts-and-how-do-i-use-them)”窗口访问。艺术品使得代码的审查和迭代变得容易，可以与左侧的文本报告相协调，甚至可以将代码发布与他人共享。

![Claude - 艺术品（图片由作者提供）](img/cdefd5bfb1d8fc0f821e0648f6a2cccb.png)

Claude – 艺术品（图片由作者提供）

* * *

## Gemini 高级

**总分：19/20**

**1. 完整性（5/5**）

Gemini 提供了详尽的 EDA，全面覆盖了所有关键组件。

+   **数据检查**：您可以在 Gemini 中打开 CSV 文件以仔细审查数据集（尽管不如 ChatGPT 交互性强）。Gemini 还包含了一段描述数据结构的段落。

![Gemini - 数据检查（图片由作者提供）](img/416f2c9ca62cbe86190d2410ad0d2ffe.png)

Gemini – 数据检查（图片由作者提供）

+   **数据清理**：与克劳德类似，Gemini 修正了数据类型，计算了新的列（如`年龄`和`入学期间`），并删除了缺失值的行。

![Gemini - 数据清理（图片由作者提供）](img/8ae22f5322dfc971ddd4b51fcba02fd0.png)

Gemini – 数据清理（图片由作者提供）

+   **单变量分析**：Gemini 进行了详尽的单变量分析，并打印了 10+ 个直方图和箱线图来探索单个变量。

![Gemini - 单变量分析（图片由作者提供）](img/9d3fed6ecdb78535fea72dec8c3b2df4.png)

Gemini – 单变量分析（图片由作者提供）

+   **双变量和多变量分析**：Gemini 采取了非常彻底的方法，在多个网格中生成超过 50 个可视化，探索了几乎所有可能的变量对。

![Gemini - 多变量分析（图片由作者提供）](img/eb19c2fb72a65444b78796507f708afe.png)

Gemini – 多变量分析（图片由作者提供）

+   **洞察和建议**：在显示所有可视化之后，Gemini 提供了清晰的洞察，并随后给出了结构良好的建议。

![Gemini - 洞察（图片由作者提供）](img/0ac66f1a9721d6ec52fafb82d13cc217.png)

Gemini – 洞察（图片由作者提供）

**2. 准确性（4/4**）

Gemini 附带了清晰且易于理解的 Python 代码。在审查和运行代码后，一切检查无误。其洞察也与可视化相符，因此获得了准确性的满分。

**3. 可视化（3/4**）

与 ChatGPT 和 Claude 不同，它们使用了经典的 Python 可视化包`matplotlib`和`seaborn`，Gemini 则采用了`altair`并将图表保存为 JSON 格式，以便嵌入到聊天机器人 UI 中。这使得图表高度交互。

然而，如上图所示，其数量（50+）相似的图表，加上重叠的标签，使得有效解释数据变得困难。因此，我在可视化方面扣了一分。

**4. 洞察力（4/4**）

Gemini 总结了关键发现，并在两个主要类别下提供了可操作的建议——“产品策略”和“客户细分和营销”。这些见解是可操作的，并且与数据高度一致，因此获得了洞察力的满分。

![Gemini - 推荐（图片由作者提供）](img/dbfc626959993e69a14d2d26ef5802a8.png)

Gemini – 推荐（图片由作者提供）

**5. 可重复性和文档（3/3**）

尽管由于大量可视化导致其响应比其他模型更长，但 Gemini 的报告结构良好，附带的 Python 代码确保了分析可以轻松重复。因此，它获得了可重复性的满分。

## 最终结果

![最终得分（图片由作者提供）](img/d679035b073a48284168760e2cedb4a3.png)

最终得分（图片由作者提供）

获胜者是…🥁 **ChatGPT-4o** 和 **Gemini Advanced** – 我们打成了平手！

三种模型之间的最终得分非常接近，即使是第三名的 Claude 3.5 Sonnet 也获得了 16 分（满分 20 分），占总分的 80%。值得注意的是，我仅用一个提示词就进行了这次比赛！在数据专业人士的指导下，这些工具的能力可以得到显著提升。

+   **ChatGPT-4o** 和 **Gemini Advanced**：这两个模型各自只失去了一分。ChatGPT-4o 因可视化交互性有限而被扣分，而 Gemini Advanced 因可视化杂乱无章而失去了一分。

+   **Claude 3.5 Sonnet**：Claude 的主要缺点是无法直接运行 Python 代码和显示可视化，以及其 Python 脚本中的一个小错误。然而，由于其能够运行其他编程语言如 JavaScript，我们可能会看到它很快就能支持 Python 的可视化！

### **其他考虑因素**

在选择你的 EDA 助手时，以下是一些额外的考虑因素：

+   **选择性 EDA 与全面性 EDA**：有趣的是，ChatGPT 和 Claude 倾向于关注他们认为重要的选定列，提供更易于消化的、更专注的报告；而 Gemini 则提供全面的分析，生成大量图表。每种方法都有其优缺点：选择性分析更容易跟随，而全面性分析则提供了全面的覆盖，可能会让人感到不知所措。所以，这取决于你更喜欢哪种风格。

+   **输出稳定性**：我在每个工具中用相同的提示和相同的数据集运行了三次，这样我就不会因为单次运行而偏向我的评估——由于 LLM 的性质，它们的响应每次都会变化。这也让我注意到了它们不同级别的输出稳定性。Gemini 显示出最高的变异性，每次运行都有不同的报告结构和内容。在三次运行中的一次，它甚至生成了一个相关矩阵热图，在另一次运行中，它甚至进行了 K-means 聚类。与此同时，ChatGPT 和 Claude 更加一致，尽管它们在选择可视化和洞察力方面也有所不同。因此，如果你依赖 LLM 来生成洞察力，多次运行相同的提示可能是一个明智的选择，以确保你得到最佳可能的输出（当然，你始终可以跟进并明确要求任何缺失的内容）...

+   **响应速度**：在这三者中，ChatGPT-4o 响应最快——它几乎立即开始响应。Claude 稍慢一些，大约需要 10 到 20 秒才能启动。Gemini 由于生成了大量的图表，所以启动和完成的时间最长，但仍然不到 3 分钟。

### **结论**

如果你正在寻找一个快速、清晰的 EDA 报告，***ChatGPT-4o*** 是不错的选择。但如果你更喜欢对数据集进行彻底的探索，并且可以忍受不那么精致的视觉呈现，***Gemini Advanced*** 可能是你更好的选择。

* * *

**喜欢这篇文章吗？** 关注我，以保持对这一系列文章下一部分的关注！ChatGPT、Claude 和 Gemini 在其他数据科学和数据分析用例（如机器学习和文本分析）中的竞争将继续。请在评论中告诉我你还想看到什么！

你可能也会喜欢我关于数据科学和 AI 的其他文章：

> [**三步构建基于 RAG 的聊天机器人以检索可视化**](https://ai.gopubby.com/build-a-rag-based-chatbot-to-retrieve-visualizations-in-3-steps-1927f9b008d1)
> 
> [**ChatGPT 与 Claude 与 Gemini 数据分析对比（第一部分）**](https://towardsdatascience.com/chatgpt-vs-claude-vs-gemini-for-data-analysis-part-1-821086810318)
> 
> [**评估 ChatGPT 数据分析改进：交互式表格和图表**](https://towardsdatascience.com/evaluating-chatgpts-data-analysis-improvements-interactive-tables-and-charts-622d3e5a3816)
