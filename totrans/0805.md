# 我测试了前沿的 M-LLMs 在图表解读技能上的表现

> 原文：[`towardsdatascience.com/mulitmodal-llms-interpreting-charts-b212f5c0aa1f`](https://towardsdatascience.com/mulitmodal-llms-interpreting-charts-b212f5c0aa1f)

多模态 LLMs (MLLMs) 承诺它们可以解读图像上的任何内容。在大多数情况下，如图像标题和对象检测，这是真的。

但是它能否合理准确地理解图表上呈现的数据？

如果你真的想开发一个当你指向汽车仪表盘时告诉你该做什么的应用程序，LLMs 的图表解读技能应该非常出色。

当然，多模态 LLMs 可以描述图表上的内容，但消费数据和回答复杂用户问题具有挑战性。

我想了解这有多难。

我为 LLMs 设定了八个挑战来解决。每个挑战都有一个基本的图表和 LLM 需要回答的问题。我们知道正确答案，因为我们创建了数据，但 LLM 需要仅使用给定的可视化来找出答案。

就在我写这篇文章的时候，根据我的理解，市场上存在五个突出的多模态 LLM 提供商：OpenAI (GPT4o)、Meta Llama 3.2 (11B & 90B 模型)、Mistral 及其全新的 Pixtral 12B、Claude 3.5 Sonnet 以及 Google 的 Gemini 1.5。

我会让这六个模型（因为 Llama3.2 有两个版本）来处理我的挑战。

*快速说明一下：我没有任何一个服务提供商的关联。这是我无偏见的分析。*

我使用 LangChain 的多模态提示来保持不同模型之间的一致性。如果你重复这个过程，你也可以使用这些提供商的游乐场环境。

你也可以检查我用来评估这些模型的 [Colab 笔记本](https://colab.research.google.com/drive/1dineTeRMwr3qJzM4o_OMe5zfZ_uzxS8Z?usp=sharing)。

让我们看看它们的性能如何。

### TLDR

这将是一篇非常长的帖子。那是因为我还包括了 LLMs 的输出。如果我把最终结果放在表格里，对你来说会容易一些。

所以，这就是它。

绿色单元格表示模型成功解决了给它的问题。琥珀色单元格表示答案部分正确。红色表示它与正确答案相去甚远。

![M-LLMs 8 个图表解读挑战的结果——作者截图](img/5ca2c941de51b3ce0799251781ef2ee3.png)

M-LLMs 8 个图表解读挑战的结果——作者截图。

根据我的发现，Claude 3.5 Sonnet 在大多数任务上表现良好。然而，没有任何一个模型是完美的。此外，所有这些任务都很基础。我们不知道这些模型在更复杂的图表上会如何表现。

## LLMs 的图表解读挑战

### 1 基本条形图

条形图是最基本的，它们无处不在。如果 LLM 不能理解这些中的一个，那又有什么用呢？

在这里，我尝试使用没有明确数据标签的垂直柱状图。如果有任何数据标签，这将使 LLM 的解释变得容易。这里的挑战是理解每个柱子的视觉高度并回答用户的问题。

我们要求 LLM 找出最受欢迎和最不受欢迎的水果，以及有多少人更喜欢最受欢迎的水果。

![基本垂直柱状图 - 作者提供](img/71825981cde7ee7165ebab9cb84848f8.png)

基本垂直柱状图 – 作者提供

这是一个相当简单的挑战；一个人可以通过观察来回答这个问题。最受欢迎的水果是香蕉，有 40 人喜欢它们；最不受欢迎的是葡萄，只有 15 人喜欢。差距是 25。

但让我们看看 LLM 的输出结果。

```py
### Question: Which fruit is the most popular among the group, and how many more people prefer it over the least popular fruit?
### Correct Answer: The most popular fruit is Bananas, with 25 more people preferring it over Grapes.

### Model interpretation:

##### llama3.2 11b:

**Step 1: Identify the most popular fruit.**

The most popular fruit is bananas, with 40 people preferring it.

**Step 2: Identify the least popular fruit.**

The least popular fruit is grapes, with 15 people preferring it.

**Step 3: Calculate the difference between the most popular and least popular fruits.**

To find the difference, subtract the number of people who prefer grapes from the number of people who prefer bananas:

40 (bananas) - 15 (grapes) = 25

**Conclusion:**

The most popular fruit among the group is bananas, with 40 people preferring it. The least popular fruit is grapes, with 15 people preferring it. The difference between the two is 25 people, indicating that bananas are the clear favorite among the group.

##### llama3.2 90b:

To determine the most popular fruit and the difference in preference between it and the least popular fruit, we need to analyze the data provided in the bar graph.

**Step 1: Identify the Most Popular Fruit**

Looking at the graph, we can see that bananas have the highest number of people who prefer them, with a total of 40 individuals.

**Step 2: Identify the Least Popular Fruit**

The least popular fruit is grapes, with only 15 people preferring them.

**Step 3: Calculate the Difference in Preference**

To find out how many more people prefer bananas over grapes, we subtract the number of people who prefer grapes from the number of people who prefer bananas:

40 (bananas) - 15 (grapes) = 25

Therefore, 25 more people prefer bananas over grapes.

**Conclusion**

Based on the analysis, bananas are the most popular fruit among the group, and 25 more people prefer them over grapes, which is the least popular fruit.

##### gpt4o:

Bananas are the most popular fruit, preferred by 40 people. The least popular fruit is grapes, preferred by 15 people. Therefore, 25 more people prefer bananas over grapes.

##### pixtral12b:

To determine which fruit is the most popular and how many more people prefer it over the least popular fruit, we need to analyze the data provided in the image.

1\. Identify the number of people who prefer each fruit:
   - Apples: 25 people
   - Bananas: 40 people
   - Oranges: 20 people
   - Grapes: 15 people

2\. Determine the most popular fruit:
   - The fruit with the highest number of people is Bananas, with 40 people.

3\. Determine the least popular fruit:
   - The fruit with the lowest number of people is Grapes, with 15 people.

4\. Calculate the difference in the number of people who prefer the most popular fruit over the least popular fruit:
   - Difference = Number of people who prefer Bananas - Number of people who prefer Grapes
   - Difference = 40 - 15
   - Difference = 25

Therefore, Bananas are the most popular fruit, and 25 more people prefer Bananas over Grapes.
Bananas are the most popular fruit, and 25 more people prefer Bananas over Grapes.

##### claude35sonnet:

Based on the bar graph showing the favorite fruits of 100 people:

The most popular fruit is Bananas, with 40 people preferring it.

The least popular fruit among the options given is Grapes, with 15 people preferring it.

To calculate how many more people prefer Bananas over Grapes:
40 (Bananas) - 15 (Grapes) = 25

Therefore, Bananas are the most popular fruit, and 25 more people prefer Bananas over Grapes (the least popular fruit in the survey).

##### gemini1.5:

Bananas are the most popular, with approximately 25 more people preferring them over grapes, the least popular. 
```

我并不惊讶我们测试的所有模型都给出了正确的答案。毕竟，这是一个任何孩子都能理解的简单柱状图。

但让我印象深刻的是这些 LLM 的推理步骤。Gemini 和 GPT4o 没有提供这些推理步骤。然而，我们可以要求这些模型“[逐步思考](https://arxiv.org/pdf/2205.11916)”来提供。尽管如此，这些步骤让我们对其答案有了信心。

### 基本折线图

除了柱状图，另一个被过度使用的可视化技术是折线图。它无处不在，从股市到科学实验再到高中教科书。

这是一个模拟一周温度的图表。目标是预测最高温度的那一天，以及它与星期日温度的差距。

再次，我们没有使用明确的数据标签，因此理解节点位置是 LLM 的工作。

![折线图 - 作者提供](img/84cca49ede17042d8b070376e6202d0d.png)

柱状图 – 作者提供

如果有网格线，这将是一个更容易的挑战。即使没有，挑战也不是特别复杂。我们可以看到最高的是 22，最低的是 14，差距是 8。以下是 LLM 如何处理这个问题的。

```py
### Question: On which day did the city experience the highest temperature, and what was the temperature difference between that day and Sunday?
### Correct Answer: The highest temperature was on Thursday at 22°C, which is 8°C higher than Sunday.

### Model interpretation:
##### llama3.2 11b:

**Temperature Analysis**

To determine the day with the highest temperature and the temperature difference between that day and Sunday, we need to analyze the graph provided.

**Highest Temperature Day**

The graph shows a clear peak on Thursday, indicating that this was the day with the highest temperature. The temperature on Thursday reached 22 degrees Celsius.

**Temperature Difference with Sunday**

To calculate the temperature difference between Thursday and Sunday, we need to subtract the temperature on Sunday from the temperature on Thursday.

Temperature on Thursday: 22 degrees Celsius
Temperature on Sunday: 14 degrees Celsius

Temperature difference = Temperature on Thursday - Temperature on Sunday
= 22 - 14
= 8 degrees Celsius

Therefore, the city experienced the highest temperature on **Thursday**, with a temperature of **22 degrees Celsius**. The temperature difference between Thursday and Sunday is **8 degrees Celsius**.

##### llama3.2 90b:

To answer this question, we need to identify the day with the highest temperature and then calculate the temperature difference between that day and Sunday.

**Step 1: Identify the day with the highest temperature**

Looking at the graph, we can see that the highest temperature was recorded on Thursday, with a temperature of 22°C.

**Step 2: Calculate the temperature difference between Thursday and Sunday**

The temperature on Sunday was 14°C. To find the temperature difference, we subtract the temperature on Sunday from the temperature on Thursday:

Temperature difference = Temperature on Thursday - Temperature on Sunday
= 22°C - 14°C
= 8°C

Therefore, the city experienced the highest temperature on Thursday, and the temperature difference between Thursday and Sunday was 8°C.

##### gpt4o:

The highest temperature was on Thursday at 22°C. The temperature on Sunday was 15°C, so the difference is 7°C.

##### pixtral12b:

The image is a line graph showing temperature changes over a week from Monday to Sunday. The question asks for the day with the highest temperature and the temperature difference between that day and Sunday.

**Reasoning:**
1\. Identify the day with the highest temperature by looking at the peak of the graph. The highest point is on Thursday.
2\. Note the temperature on Thursday, which is approximately 22°C.
3\. Note the temperature on Sunday, which is approximately 14°C.
4\. Calculate the temperature difference between Thursday and Sunday: 22°C - 14°C = 8°C.

The day with the highest temperature is Thursday, and the temperature difference between Thursday and Sunday is 8°C.

##### claude35sonnet:

According to the graph, the city experienced the highest temperature on Thursday, reaching approximately 22°C.

To calculate the temperature difference between Thursday and Sunday:
Thursday's temperature: 22°C (approximately)
Sunday's temperature: 14°C

Temperature difference = 22°C - 14°C = 8°C

Therefore, the temperature difference between Thursday (the hottest day) and Sunday was 8°C.

##### gemini1.5:

The highest temperature was on Thursday at 22 degrees. The difference between Thursday and Sunday's temperature is 8 degrees.
```

再次，Gemini 和 GPT4o 没有提供推理步骤，但我们没有要求它们。再次，所有 LLM 都提供了正确的答案，除了 GPT4o，它差了 1°C。正确答案是 8°C，但 GPT4o 计算为 7°C。

## 饼图

如果列出一份饼图讨厌者的名单，我的名字可能会排在最前面。尽管它们简单且广受欢迎，但饼图并不容易理解，并且可能在许多方面出错。

我不是唯一一个这么说的人。[南希·杜尔特](https://www.linkedin.com/in/nancyduarte/)，一位著名的沟通专家，[也讨论了这一点](https://www.duarte.com/blog/display-data-in-presentations/)。

> 如果你的重点是比较类别，柱状图是更好的选择。 – [南希·杜尔特](https://www.linkedin.com/in/nancyduarte/)

尽管如此，它无处不在。因此，LLM 应该能够研究它们。让我们看看它们的性能如何。

这是一项相对简单的挑战。我们有一张市场份额的饼图。如果总市场容量为 100 万，品牌 C 的市场份额会是多少？

![饼图 - 作者提供](img/521b9706d29f98056376359198172666.png)

饼图 – 作者提供

哎！好吧，我现在就先不讨论饼图的解释性了。

看起来品牌 C 的市场份额在 20% 到 25% 之间，所以答案应该在 23 万左右。然而，由于我们知道数据，正确的答案是 20 万。

```py
### Question: If the total number of smartphone users is 1 million, how many users does Brand C have?
### Correct Answer: Brand C has 200000 users.

### Model interpretation:
##### llama3.2 11b:

To find the number of users for Brand C, we need to calculate the percentage of the market share that Brand C has. 

Brand C has a market share of 20%. 

To find the number of users for Brand C, we can multiply the total number of smartphone users (1 million) by the market share percentage (20%). 

1,000,000 x 0.20 = 200,000

Therefore, Brand C has 200,000 users.

##### llama3.2 90b:

To find the number of users for Brand C, we need to calculate the percentage of the market share that Brand C has and then multiply it by the total number of smartphone users.

From the pie chart, we can see that Brand C has a market share of 25%. To convert this to a decimal, we divide by 100:

25% ÷ 100 = 0.25

Now, we can multiply the decimal by the total number of smartphone users (1 million) to find the number of users for Brand C:

0.25 × 1,000,000 = 250,000

Therefore, Brand C has 250,000 users.

##### gpt4o:

Brand C has a green segment in the pie chart. Estimating from the chart, Brand C seems to have about 20% of the market share. 

So, if the total number of smartphone users is 1 million:

[ 1,000,000 times 0.20 = 200,000 ]

Brand C has approximately 200,000 users.

##### pixtral12b:

To determine the number of users for Brand C, we need to analyze the pie chart and understand the proportion of the market share that Brand C holds.

1\. **Identify the market share of Brand C**: The pie chart shows that Brand C has a green segment. Visually, this segment appears to be approximately one-third of the pie chart.

2\. **Estimate the percentage of the market share**: Since the green segment (Brand C) appears to be one-third of the pie chart, we can estimate that Brand C holds about 33.33% of the market share.

3\. **Calculate the number of users for Brand C**: To find the number of users for Brand C, we multiply the total number of smartphone users by the percentage of the market share held by Brand C.

   [
   text{Number of users for Brand C} = text{Total number of smartphone users} times left( frac{text{Market share of Brand C}}{100} right)
   ]

   Substituting the values:

   [
   text{Number of users for Brand C} = 1,000,000 times left( frac{33.33}{100} right)
   ]

   Simplifying the calculation:

   [
   text{Number of users for Brand C} = 1,000,000 times 0.3333
   ]

   [
   text{Number of users for Brand C} = 333,333.33
   ]

   Since the number of users must be a whole number, we can round to the nearest whole number:

   [
   text{Number of users for Brand C} approx 333,333
   ]
Approximately 333,333 users.

##### claude35sonnet:

To answer this question, I need to determine the percentage of the market share that Brand C holds, then calculate that percentage of 1 million users.

From the pie chart, I can see that Brand C is represented by the green slice. While exact percentages aren't given, I can estimate that Brand C's slice appears to be about 20-25% of the total pie.

Let's assume it's approximately 22% for this calculation.

22% of 1 million is:
1,000,000 * 0.22 = 220,000

Therefore, if the total number of smartphone users is 1 million, Brand C would have approximately 220,000 users.

Please note that this is an estimate based on visual approximation of the pie chart. The actual number could vary slightly depending on the precise percentage that Brand C holds.

##### gemini1.5:

It is impossible to tell from the image alone how many users Brand C has. 
```

从现在开始，事情变得有趣起来。

Llama 3.2 11b 和 GPT4o 准确预测了切片的大小。令人惊讶的是，Llama 3.2 90B 模型存在轻微误差，而 11b 的模型则没有。Claude 对 20k 的误差表示可以接受，但 Pixtral 的结果则相差甚远。Pixtral 预测为 333k，这显然不可能是正确的。

然而，真正的悲剧是 Gemini 1.5。它甚至没有尝试解决这个问题。

### 堆叠柱状图

这里还有另一张我通常不太喜欢的图表，但我认为它也有一些合理的用途。堆叠柱状图很难推断。它们不提供关于段起始位置和大小参考。

下面的图表展示了两个产品在不同季度中的销售额。任务是计算产品 Y 的总销售额。我相信找出答案只需要五分钟。分组柱状图会更容易。

此外，我们还需要预测产品 X 的百分比增长。

然而，由于我们知道数据，答案是 180 单位的产品 X，产品 X 的增长率为 60%。

![堆叠柱状图 - 作者提供](img/5e048fc53ff014e9b39cf3c365abea98.png)

堆叠柱状图 – 作者提供。

让我们看看大型语言模型（LLMs）对此有何看法。

```py
### Question: Calculate the total annual sales for Product Y and determine the percentage increase in sales from Q1 to Q4 for Product X.
### Correct Answer: Total annual sales for Product Y is 180 units. Product X sales increased by 60.00% from Q1 to Q4.

### Model interpretation:

##### llama3.2 11b:

To calculate the total annual sales for Product Y, we need to add up the sales for each quarter. 

*   Q1: 80,000 units
*   Q2: 100,000 units
*   Q3: 120,000 units
*   Q4: 140,000 units

Total annual sales for Product Y = 80,000 + 100,000 + 120,000 + 140,000 = 440,000 units

To determine the percentage increase in sales from Q1 to Q4 for Product X, we need to calculate the difference in sales between Q1 and Q4 and then divide by the sales in Q1.

*   Sales in Q1: 50,000 units
*   Sales in Q4: 80,000 units

Difference in sales = 80,000 - 50,000 = 30,000 units

Percentage increase = (Difference in sales / Sales in Q1) * 100
= (30,000 / 50,000) * 100
= 60%

Therefore, the total annual sales for Product Y is 440,000 units, and the percentage increase in sales from Q1 to Q4 for Product X is 60%.

##### llama3.2 90b:

To calculate the total annual sales for Product Y, we need to add up the sales for each quarter. 

Product Y sales: 
Q1 = 80,000 units
Q2 = 100,000 units
Q3 = 120,000 units
Q4 = 140,000 units

Total annual sales for Product Y = 80,000 + 100,000 + 120,000 + 140,000 = 440,000 units

To determine the percentage increase in sales from Q1 to Q4 for Product X, we need to calculate the difference in sales between Q4 and Q1, divide it by the sales in Q1, and then multiply by 100.

Product X sales: 
Q1 = 50,000 units
Q4 = 80,000 units

Percentage increase = ((80,000 - 50,000) / 50,000) * 100 = 60%

Therefore, the total annual sales for Product Y is 440,000 units, and the percentage increase in sales from Q1 to Q4 for Product X is 60%.

##### gpt4o:

To calculate the total annual sales for Product Y and determine the percentage increase in sales from Q1 to Q4 for Product X, we'll analyze the data from the bar chart.

### Total Annual Sales for Product Y:
1\. **Q1**: Approximately 20,000 units
2\. **Q2**: Approximately 40,000 units
3\. **Q3**: Approximately 60,000 units
4\. **Q4**: Approximately 60,000 units

Total sales for Product Y = 20,000 + 40,000 + 60,000 + 60,000 = **180,000 units**.

### Percentage Increase in Sales for Product X from Q1 to Q4:
1\. **Q1 Sales**: Approximately 60,000 units
2\. **Q4 Sales**: Approximately 80,000 units

Percentage increase = (frac{(Q4 - Q1)}{Q1} times 100)

= (frac{(80,000 - 60,000)}{60,000} times 100)

= (frac{20,000}{60,000} times 100)

= (33.33%)

Therefore, the total annual sales for Product Y are 180,000 units, and the percentage increase in sales from Q1 to Q4 for Product X is approximately 33.33%.

##### pixtral12b:

To calculate the total annual sales for Product Y, we need to sum the sales of Product Y for each quarter (Q1 to Q4).

From the image:
- Q1: Product Y sales = 20,000 units
- Q2: Product Y sales = 30,000 units
- Q3: Product Y sales = 40,000 units
- Q4: Product Y sales = 50,000 units

Total annual sales for Product Y:
[ 20,000 + 30,000 + 40,000 + 50,000 = 140,000 text{ units} ]

Next, to determine the percentage increase in sales from Q1 to Q4 for Product X, we need to find the sales for Product X in Q1 and Q4.

From the image:
- Q1: Product X sales = 40,000 units
- Q4: Product X sales = 80,000 units

The increase in sales from Q1 to Q4 for Product X is:
[ 80,000 - 40,000 = 40,000 text{ units} ]

The percentage increase is calculated as:
[ left( frac{40,000}{40,000} right) times 100 = 100% ]
The total annual sales for Product Y are 140,000 units, and the percentage increase in sales from Q1 to Q4 for Product X is 100%.

##### claude35sonnet:

To answer this question, I'll need to break it down into two parts:

1\. Calculate the total annual sales for Product Y:
Q1: 80 - 50 = 30
Q2: 100 - 60 = 40
Q3: 120 - 70 = 50
Q4: 140 - 80 = 60
Total = 30 + 40 + 50 + 60 = 180 thousand units

2\. Calculate the percentage increase in sales from Q1 to Q4 for Product X:
Q1 sales for X: 50 thousand units
Q4 sales for X: 80 thousand units
Increase: 80 - 50 = 30 thousand units
Percentage increase = (Increase / Original) * 100
= (30 / 50) * 100 = 60%

Therefore, the total annual sales for Product Y is 180,000 units, and the percentage increase in sales from Q1 to Q4 for Product X is 60%.

##### gemini1.5:

The total annual sales for Product Y are approximately 390 thousand.  Product X had a percentage increase in sales from Q1 to Q4 of approximately 150%.
```

在这个挑战中，两个 Llama 版本都出现了较大误差。它没有总结产品 Y 的总销售额，而是总结了 X 和 Y 的销售额。然而，它们都正确计算了产品 X 销售额的百分比增长。GPT 4o 正确完成了第一部分，但无法计算百分比。

Gemini 1.5 和 Pixtral 在两个问题上表现不佳。

唯一一个两部分都做对的模型是 Claude 3.5 Sonnet。

## 散点图

研究两个变量之间关系最好的图表就是这种。因此，无数科学研究和商业演示中都包含了散点图。

下面的图表是为了研究学生为考试学习的小时数与他们的考试成绩之间的关系。

问题很简单：如果一个学生每天学习五小时，这个学生在考试中能期待得到多少分数？我们可以轻松回答这个问题 – 75。

![散点图 - 作者提供](img/92cffa73c121837dbfe0c2f3c0f8b361.png)

散点图 – 作者提供。

让我们看看大型语言模型（LLMs）的表现。

```py
### Question: Based on the trend, estimate the expected exam score for a student who studies for 5 hours.
### Correct Answer: Based on the trend, a student who studies for 5 hours is expected to score approximately 74.5%.

### Model interpretation:

##### llama3.2 11b:

To estimate the expected exam score for a student who studies for 5 hours, we can analyze the trend in the graph. The graph shows a positive correlation between hours studied and exam scores, with higher hours studied corresponding to higher exam scores.

**Step 1: Identify the Trend**
The trend in the graph is a straight line with a positive slope, indicating that as the number of hours studied increases, the exam score also increases.

**Step 2: Locate the 5-Hour Mark**
We need to locate the point on the graph where the student has studied for 5 hours. This point is located at x = 5 on the x-axis.

**Step 3: Estimate the Exam Score**
To estimate the exam score, we can draw a vertical line from the 5-hour mark to the trend line. The point where this line intersects the trend line represents the estimated exam score.

**Step 4: Read the Estimated Exam Score**
By reading the y-axis value at the intersection point, we can estimate the exam score for a student who studies for 5 hours.

**Estimated Exam Score**
Based on the trend, the estimated exam score for a student who studies for 5 hours is approximately **80%**.

Therefore, the expected exam score for a student who studies for 5 hours is around 80%.

##### llama3.2 90b:

To estimate the expected exam score for a student who studies for 5 hours, we can analyze the trend in the graph. The graph shows a positive correlation between the number of hours studied and the exam score.

**Step 1: Identify the Trend**
The graph indicates that as the number of hours studied increases, the exam score also increases. This suggests a linear relationship between the two variables.

**Step 2: Determine the Rate of Increase**
By examining the graph, we can see that for every additional hour studied, the exam score increases by approximately 10 points. For example, from 2 hours to 3 hours, the score increases from around 60 to 70, which is a 10-point increase.

**Step 3: Apply the Trend to 5 Hours**
Since the student studies for 5 hours, we can apply the trend to estimate the expected exam score. Starting from the base score of around 60 at 2 hours, we add 10 points for each additional hour:

*   2 hours: 60 points
*   3 hours: 60 + 10 = 70 points
*   4 hours: 70 + 10 = 80 points
*   5 hours: 80 + 10 = 90 points

Therefore, based on the trend, the expected exam score for a student who studies for 5 hours is approximately 90 points.

##### gpt4o:

Based on the trend shown in the graph, a student who studies for 5 hours is expected to score approximately 75% on the exam.

##### pixtral12b:

The image is a scatter plot titled "Hours Studied vs Exam Scores." It shows the relationship between the number of hours studied and the corresponding exam scores. There is a red dashed trend line indicating a positive correlation between the hours studied and exam scores.

To estimate the expected exam score for a student who studies for 5 hours, we need to look at the trend line. The trend line can be used to estimate the exam score for a given number of hours studied. By observing the trend line, we can see that for 5 hours studied, the corresponding exam score is approximately 75%.

Therefore, the estimated exam score for a student who studies for 5 hours is 75%.

##### claude35sonnet:

Based on the trend shown in the scatter plot and the linear regression line (represented by the red dashed line), we can estimate that a student who studies for 5 hours would likely score around 75% on the exam.

The graph shows a clear positive correlation between hours studied and exam scores. The regression line passes through approximately the 75% mark on the y-axis (Exam Score) when it intersects with the 5-hour mark on the x-axis (Hours Studied).

This estimate aligns with the overall trend depicted, where more hours of study generally correspond to higher exam scores. The actual data point closest to 5 hours studied shows a score of about 80%, which is close to our estimate from the trend line.

##### gemini1.5:

Based on the trend, the expected exam score for a student who studies for 5 hours is approximately 75%. 
```

尽管任务很简单，但只有 GPT4o、Pixtral 12B 和 Gemini 能够正确完成。Sonnet 和 Llama 3.2 11B 误差为 5 分，但 90B 的误差为 15 分。

## 多条线形图

我们讨论了折线图以及 LLM 已经理解了它们。然而，折线图也常用于比较多个变量。

下面的图表比较了三家公司在六个月内的收入增长。任务是找到收入增长最高的公司和其增长值。

从数据中我们知道是第三家公司，增长值为 31.25%。我们不能责怪 LLM 选择第二家公司，因为这显示了相似的增长。

![多行图表 - 作者提供的图片。](img/09ed405270b0cea41dcd4a5de3f414cd.png)

多行图表 - 作者提供的图片。

这里是 LLM 的解释。

```py
### Question: Which company showed the highest overall growth over the six months, and by what percentage did their revenue increase from January to June?
### Correct Answer: Company 3 showed the highest overall growth of 31.25% from January to June.

### Model interpretation:

##### llama3.2 11b:

To determine which company showed the highest overall growth over the six months, we need to calculate the percentage increase in revenue for each company from January to June.

**Company 1:**

* January: $100,000
* June: $130,000
* Increase: $30,000
* Percentage increase: ($30,000 / $100,000) x 100% = 30%

**Company 2:**

* January: $90,000
* June: $115,000
* Increase: $25,000
* Percentage increase: ($25,000 / $90,000) x 100% = 27.78%

**Company 3:**

* January: $80,000
* June: $105,000
* Increase: $25,000
* Percentage increase: ($25,000 / $80,000) x 100% = 31.25%

Based on the calculations, **Company 3** showed the highest overall growth over the six months, with a percentage increase of 31.25%.

##### llama3.2 90b:

To determine which company showed the highest overall growth over the six months, we need to calculate the percentage increase in revenue for each company from January to June.

**Company 1:**

* Revenue in January: $100,000
* Revenue in June: $130,000
* Increase in revenue: $30,000
* Percentage increase: ($30,000 / $100,000) x 100% = 30%

**Company 2:**

* Revenue in January: $90,000
* Revenue in June: $120,000
* Increase in revenue: $30,000
* Percentage increase: ($30,000 / $90,000) x 100% = 33.33%

**Company 3:**

* Revenue in January: $80,000
* Revenue in June: $110,000
* Increase in revenue: $30,000
* Percentage increase: ($30,000 / $80,000) x 100% = 37.5%

Based on the calculations, **Company 3** showed the highest overall growth over the six months, with a revenue increase of **37.5%** from January to June.

##### gpt4o:

Company 1 showed the highest overall growth. 

In January, Company 1 had a revenue of approximately 100 thousand dollars, and in June, it reached about 130 thousand dollars. 

The percentage increase is calculated as follows:

[
text{Percentage Increase} = left(frac{text{June Revenue} - text{January Revenue}}{text{January Revenue}}right) times 100
]

[
text{Percentage Increase} = left(frac{130 - 100}{100}right) times 100 = 30%
]

So, Company 1's revenue increased by 30% from January to June.

##### pixtral12b:

To determine which company showed the highest overall growth over the six months and by what percentage their revenue increased from January to June, we need to follow these steps:

1\. Identify the revenue for each company in January and June.
2\. Calculate the percentage increase in revenue for each company from January to June.
3\. Compare the percentage increases to determine which company had the highest growth.

Step 1: Identify the revenue for each company in January and June.
- Company 1 (Blue line):
  - January: ~100,000 USD
  - June: ~130,000 USD
- Company 2 (Orange line):
  - January: ~90,000 USD
  - June: ~110,000 USD
- Company 3 (Green line):
  - January: ~80,000 USD
  - June: ~100,000 USD

Step 2: Calculate the percentage increase in revenue for each company from January to June.
- Company 1:
  - Percentage Increase = ((130,000 - 100,000) / 100,000) * 100 = 30%
- Company 2:
  - Percentage Increase = ((110,000 - 90,000) / 90,000) * 100 = 22.22%
- Company 3:
  - Percentage Increase = ((100,000 - 80,000) / 80,000) * 100 = 25%

Step 3: Compare the percentage increases to determine which company had the highest growth.
- Company 1: 30%
- Company 2: 22.22%
- Company 3: 25%

Company 1 showed the highest overall growth over the six months.
Company 1 showed the highest overall growth over the six months, with a percentage increase of 30% from January to June.

##### claude35sonnet:

To determine which company had the highest overall growth and calculate its percentage increase from January to June, I'll calculate the percentage change for each company:

Company 1:
January revenue: $100,000
June revenue: $130,000
Percentage change = (130,000 - 100,000) / 100,000 * 100 = 30% increase

Company 2:
January revenue: $90,000
June revenue: $115,000
Percentage change = (115,000 - 90,000) / 90,000 * 100 = 27.78% increase

Company 3:
January revenue: $80,000
June revenue: $105,000
Percentage change = (105,000 - 80,000) / 80,000 * 100 = 31.25% increase

Company 3 showed the highest overall growth with a 31.25% increase in revenue from January to June.

##### gemini1.5:

Company 3 showed the highest overall growth. Their revenue increased from approximately $80,000 to $105,000, which is a growth of about 31%.
```

对于 Llama 3.2 11b、Sonnet 和 Gemini 来说，这个任务很简单。Llama 3.2 90b 稍微有些偏差，因为它没有正确计算增长率。Pixtral 和 GPT4o 表现不佳，因为它们甚至没有正确找到公司。

## 直方图

直方图是统计学家最喜欢的工具——研究变量分布的最佳工具。

下面的图表显示了随机人口的年龄分布。这里的任务是双重的。首先，我们需要找到人口的平均年龄组。第二个任务是计算 30 岁以下人口的比例。

![直方图 - 作者提供的图片](img/63fbccf79e40c914ad4d7385c76cd188.png)

直方图 - 作者提供的图片

数据显示，中位数年龄组为 30-39 岁，45% 的人口年龄小于 30 岁。

让我们看看 LLM 是如何找到答案的。

```py
### Question: What is the median age group of the population, and what percentage of the population is under 30 years old?
### Correct Answer: The median age group is 30-39\. 45% of the population is under 30 years old.

### Model interpretation:

##### llama3.2 11b:

To find the median age group, we need to first arrange the age groups in order from youngest to oldest. The age groups are: 0-9, 10-19, 20-29, 30-39, 40-49, 50-59, 60-69, and 70-79.

Since there are an even number of age groups (8), the median will be the average of the two middle groups. The two middle groups are 20-29 and 30-39.

To find the percentage of the population under 30 years old, we need to add up the percentages for the age groups 0-9, 10-19, and 20-29.

*   The percentage for the age group 0-9 is 5%.
*   The percentage for the age group 10-19 is 15%.
*   The percentage for the age group 20-29 is 25%.

Adding these percentages together gives us a total of 45%. Therefore, 45% of the population is under 30 years old.

The median age group of the population is 20-29, and 45% of the population is under 30 years old.

##### llama3.2 90b:

To find the median age group, we need to arrange the age groups in order from youngest to oldest and then find the middle value. The age groups are: 0-9, 10-19, 20-29, 30-39, 40-49, 50-59, 60-69, and 70-79.

Since there are an even number of age groups (8), the median will be the average of the two middle values. The two middle values are 20-29 and 30-39\. Therefore, the median age group is the average of these two values, which is 25-34.

To find the percentage of the population under 30 years old, we need to add up the percentages for the age groups 0-9, 10-19, and 20-29\. 

The percentage for the age group 0-9 is 5%, the percentage for the age group 10-19 is 15%, and the percentage for the age group 20-29 is 25%. 

Adding these percentages together gives us a total of 45%. Therefore, 45% of the population is under 30 years old.

**Answer:** The median age group is 25-34, and 45% of the population is under 30 years old.

##### gpt4o:

The median age group of the population is 30-39, as it divides the distribution into two equal halves.

The percentage of the population under 30 years old is the sum of the percentages of the 0-9, 10-19, and 20-29 age groups:

- 0-9: 5%
- 10-19: 15%
- 20-29: 25%

Total: 5% + 15% + 25% = 45% 

So, 45% of the population is under 30 years old.

##### pixtral12b:

To determine the median age group, we need to look at the age groups listed on the x-axis and find the middle value. The age groups are: 0-9, 10-19, 20-29, 30-39, 40-49, 50-59, 60-69, and 70-79\. Since there are eight age groups, the median will be the average of the fourth and fifth groups.

The fourth age group is 30-39, and the fifth age group is 40-49\. The median age group is the average of these two, which is (30-39 + 40-49) / 2 = (30 + 40 + 39 + 49) / 4 = 158 / 4 = 39.5\. Therefore, the median age group is 39.5 years old.

Next, to find the percentage of the population under 30 years old, we need to sum the percentages of the age groups 0-9, 10-19, and 20-29.

From the image:
- The percentage for the 0-9 age group is approximately 5%.
- The percentage for the 10-19 age group is approximately 15%.
- The percentage for the 20-29 age group is approximately 25%.

Adding these percentages together: 5% + 15% + 25% = 45%.

Therefore, 45% of the population is under 30 years old.
The median age group of the population is 39.5 years old, and 45% of the population is under 30 years old.

##### claude35sonnet:

To determine the median age group and the percentage of the population under 30 years old, I'll analyze the data presented in the graph.

1\. Median age group:
The median would be the middle value when the population is divided into two equal halves. Looking at the cumulative percentages:

0-9: 5%
10-19: 5% + 15% = 20%
20-29: 20% + 25% = 45%
30-39: 45% + 20% = 65%
40-49: 65% + 15% = 80%
50-59: 80% + 10% = 90%
60-69: 90% + 7% = 97%
70-79: 97% + 3% = 100%

The 50% mark falls within the 30-39 age group. Therefore, the median age group is 30-39.

2\. Percentage of population under 30 years old:
To calculate this, I'll add the percentages for the age groups 0-9, 10-19, and 20-29:

5% + 15% + 25% = 45%

Therefore, the median age group of the population is 30-39, and 45% of the population is under 30 years old.

##### gemini1.5:

The median age group is 30-39\. 55% of the population is under 30 years old.
```

所有模型都能回答第二个问题，答案是准确的，45%。然而，Llama 3.2 版本在第一个任务上表现不佳。中位数年龄组是不正确的。

## 箱线图

箱线图，就像直方图一样，帮助我们研究变量的分布。它们还帮助我们更清楚地识别偏度、异常值和其他属性。

下面的箱线图显示了班级的数学测试成绩。LLM 的任务很简单：找到并评论四分位数间距（IQR）。

![箱线图 - 作者提供的图片。](img/60d7d440a5ecf357f348557490e4464c.png)

箱线图 - 作者提供的图片。

这是 LLM 所做的。

```py
### Question: What is the interquartile range (IQR) of the test scores, and what does it indicate about the distribution of the scores?
### Correct Answer: The interquartile range (IQR) is 10%. It indicates that the middle 50% of the scores range from 70% to 80%.

### Model interpretation:

##### llama3.2 11b:

To find the interquartile range (IQR), we need to first identify the first quartile (Q1) and the third quartile (Q3). 

Looking at the box plot, we can see that the median is at 75.0, which is the middle value of the dataset. The box extends from the first quartile (Q1) to the third quartile (Q3), with the median marked by a horizontal line inside the box. 

The first quartile (Q1) is at 70.0, and the third quartile (Q3) is at 80.0\. 

Now, we can calculate the interquartile range (IQR) by subtracting Q1 from Q3: 

IQR = Q3 - Q1 = 80.0 - 70.0 = 10.0

The interquartile range (IQR) of the test scores is 10.0\. This indicates that the middle 50% of the scores are concentrated between 70.0 and 80.0, with the median score at 75.0\. The IQR provides a measure of the spread or dispersion of the scores within this range. 

*Answer*: 10.0

##### llama3.2 90b:

To find the interquartile range (IQR), we need to identify the first quartile (Q1) and the third quartile (Q3) from the box plot.

From the box plot, we can see that:

*   The median (Q2) is approximately 78.
*   The lower whisker extends to around 65, indicating that Q1 is approximately 72.5.
*   The upper whisker extends to around 85, indicating that Q3 is approximately 80.

Now, let's calculate the IQR:

IQR = Q3 - Q1
= 80 - 72.5
= 7.5

The IQR of the test scores is 7.5\. This indicates that the middle 50% of the scores are spread over a range of 7.5 points, from 72.5 to 80\. A smaller IQR suggests that the scores are more concentrated around the median, while a larger IQR indicates more variability in the scores. In this case, the IQR is relatively small compared to the overall range of scores, suggesting that the majority of the scores are clustered around the median value of 78.

##### gpt4o:

The interquartile range (IQR) is the difference between the third quartile (Q3) and the first quartile (Q1). In the box plot, Q1 is at approximately 70 and Q3 is at approximately 80\. Therefore, the IQR is:

[ IQR = Q3 - Q1 = 80 - 70 = 10 ]

The IQR of 10 indicates that the middle 50% of the test scores are spread over a range of 10 percentage points. This suggests a moderate spread in the central part of the data, with a relatively uniform distribution around the median.

##### pixtral12b:

To determine the interquartile range (IQR) of the test scores, we need to look at the box plot provided. The IQR is the range between the first quartile (Q1) and the third quartile (Q3). Here are the steps to find the IQR:

1\. **Identify Q1 and Q3**: 
   - Q1 is the value below which 25% of the data falls.
   - Q3 is the value below which 75% of the data falls.

2\. **Determine the range**:
   - The box plot shows that the lower quartile (Q1) is around 70%.
   - The upper quartile (Q3) is around 80%.

3\. **Calculate the IQR**:
   - IQR = Q3 - Q1
   - IQR = 80% - 70%
   - IQR = 10%

The IQR of 10% indicates the spread of the middle 50% of the data. A smaller IQR suggests that the data is more concentrated around the median, while a larger IQR indicates more variability within the middle 50% of the data.

In this case, an IQR of 10% suggests that the scores are relatively concentrated around the median, indicating less variability in the middle range of the scores.
The interquartile range (IQR) of the test scores is 10%, indicating that the middle 50% of the scores are relatively concentrated around the median.

##### claude35sonnet:

To calculate the interquartile range (IQR), I'll identify the first (Q1) and third (Q3) quartiles from the box plot.

Q1 (bottom of the box): 70%
Q3 (top of the box): 80%

IQR = Q3 - Q1 = 80% - 70% = 10%

The interquartile range is 10 percentage points.

What this indicates about the distribution of the scores:

1\. The middle 50% of the scores fall within a 10 percentage point range, suggesting a moderate level of consistency in the central portion of the data.

2\. This IQR is relatively small compared to the overall range of scores (from about 65% to 85%), indicating that the central 50% of students performed fairly similarly to each other.

3\. The IQR being smaller than the whiskers (especially the upper whisker) suggests there may be some outliers or more spread in the upper and lower 25% of the scores.

4\. The median (line in the box) appears to be closer to Q1 than Q3, indicating a slight positive skew in the distribution of scores.

Overall, the IQR of 10% indicates a moderate level of variability in the central scores, with potentially more variability in the extremes of the distribution.

##### gemini1.5:

The IQR appears to be approximately 5 (79.5 - 74.5). This indicates that the middle 50% of the test scores are clustered within a relatively narrow range, suggesting a relatively consistent performance among the students within that range.
```

尽管这个任务很简单，但 Gemini1.5 和 Llama 3.2 90b 的表现并不好。Llama 3.2 90b 计算的 IQR 为 7.5，而 Gemini 为 5。两者都是错误的。

其他模型正确计算了 IQR 为 10%，评论也是准确的。

## 最后的想法

图表无处不在，但并非所有都处于最佳表示状态。

然而，为了使多模态 LLM 在现实生活中有所帮助，它们的图表解释技能必须达到最佳。它应该能够提取关键信息，无论信息多么杂乱。

大多数前沿的 MLLM 在解释基本图表方面做得相当不错。最值得注意的是，Claude 3.5 Sonnet 做得非常出色。Llama 3.2 的 11B 版本也运行良好。较小的模型甚至优于其 90B 版本。

然而，它可能还没有准备好用于关键任务。此外，我需要做更多研究来评论这些模型在给定更复杂的图表时的表现。

***

*感谢阅读，朋友！除了 **[Medium](https://thuwarakesh.medium.com/)**，* 我还在 **[LinkedIn](https://www.linkedin.com/in/thuwarakesh/)** 和 **[X,](https://twitter.com/Thuwarakesh)** 上！*
