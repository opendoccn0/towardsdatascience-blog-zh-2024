# 使用代码的出色 Plotly 系列（第五部分）：条形图中的顺序很重要

> 原文：[`towardsdatascience.com/awesome-plotly-with-code-series-part-5-the-order-in-bar-charts-matters-8a247e346bce`](https://towardsdatascience.com/awesome-plotly-with-code-series-part-5-the-order-in-bar-charts-matters-8a247e346bce)

![使用 Dall-e 创建的图像](img/2828fa995c8a35066ed0910eb0d730f3.png)

使用 Dall-e 创建的图像

*欢迎来到我的“使用代码的 Plotly”系列的第五篇！如果你错过了第一篇，你可以在下面的链接中查看，或者浏览我的“一篇文章统治所有”来跟随整个系列或其他我之前写过的主题。*

> [**使用代码的出色 Plotly 系列（第一部分）：条形图的替代方案**](https://towardsdatascience.com/awesome-plotly-with-code-series-part-1-alternatives-to-bar-charts-125502587690)
> 
> [**所有我的文章都在这里**](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

### 简短总结我为什么要写这个系列

我创建可视化图表的首选工具是 Plotly。它非常直观，从叠加轨迹到添加交互性。然而，尽管 Plotly 在功能上表现出色，但它并没有提供“数据新闻”模板，可以直接生成经过抛光的图表。

> 这就是本系列的作用所在 – 我将分享如何将 Plotly 图表转换为时尚、专业级别的图表，这些图表符合数据新闻标准。

## 简介 – 重新思考条形图排序：当大小不是故事的重点

可视化条形图的一般规则是：按照 y 轴的升序（或降序）绘制条形。这对你可能不会感到意外。为了说明这个基本点，请查看下面的两个条形图。左边的一个是按照 x 轴的字母顺序排序的，而右边的一个是按照 y 轴的降序排序的。你更喜欢哪一个？

![作者图像](img/e29fc4262c5a3bd156044b66791765ff.png)

作者图像

我的回答是：这取决于：

+   如果你的故事想要突出显示最高或最低的条形，那么右侧的排序方式会是一个很好的选择。

+   但是，如果 x 轴有特定的含义呢？如果你想要保持这种排序呢？我们如何处理区分（或不区分）这些未排序的 y 轴类别？

### 在这篇博客中我们将涵盖哪些内容？

+   **场景 1**：重新排序特定类别（或条形）以突出显示

+   **场景 2**：使用逻辑排序处理有序数据

+   **场景 3**：展示分布

+   **场景 4**：按多个类别排序以获得更深入的见解

![](img/30706e3348d3b82c7d0462846ddfa5a8.png)

*一如既往，代码和 GitHub 仓库的链接将在过程中提供。让我们开始吧！*

## 场景 1：“其他”类别 – 它应该属于哪里？

想象你是一名教师，正在评分整个学年最受欢迎的动物。你可能会收集如下数据框的信息。数据框按从高到低的顺序排列。你发现“其他”类别占第三高的百分比，因此你想知道，如何最好地展示这些数据？

![来源：动物星球，发表于曼彻斯特新闻](img/f72d5e9adb698ac3e3730aa5e251e87f.png)

来源：动物星球，[发表于曼彻斯特新闻](https://www.manchestereveningnews.co.uk/news/greater-manchester-news/tiger-is-worlds-favourite-animal-1131562)

### **第一次尝试：单色条形图，按降序分类。**

要开始，让我们绘制`plotly.express`会显示的基本输出。

![](img/87bf15599a4717f60b21dbb722d0f0e3.png)

这是一个稳固的起点，但你担心没有突出“其他”类别不是一个真正的动物类别的事实。这个类别可能代表多达 19 种动物，因此你更希望确保读者立即理解这些内容。

![](img/ed3a171c75435a89a3da792da0a7a0da.png)

### **第二次尝试：使用颜色对比，同时保持相同的排序**

在我之前的*[出色的 Plotly 代码系列（第二部分）：着色条形图](https://towardsdatascience.com/awesome-plotly-with-code-series-part-2-colouring-bar-charts-c511b8a2a156)*文章中，我们看到了如何使用颜色对比来确保大脑可以轻松解释类别。在这种情况下，即使我们保持排序，我们也很容易识别这个“其他”类别。你可以看到我们做了一些其他的美学改变，但重要的是，代表“其他”的灰色框与代表真实动物的蓝色框形成对比。

![](img/c7b93e680ddc3f898674fca56e084e24.png)

然而，还有一些事情让你感到困扰。“其他”是现实中你想要作为一个类别分离的东西。

![](img/b78e6617ccbe0b72788910e6c6374868.png)

### **第三次也是最后一次尝试：分离“其他”类别**

我处理这些情况的首选方式是将“其他”类别移至图表的末尾。换句话说，将动物作为一个排序类别与“其他”分开。查看下面的结果图表。

![](img/dfb74f1358fbea9610c0efc0a48f8c3d.png)

**为什么我认为这个图表更好？**

1.  清晰地区分动物和其他类别。

1.  通过排序和显示实际标签，很容易理解哪种动物比另一种动物更受欢迎。事实上，标签有助于轻松比较“其他”类别在动物中的位置。

1.  通过移除 y 轴和网格线来减少杂乱。

1.  Y 轴标题水平旋转使我们能够提供比简单的“百分比”文本标题更多的上下文。

1.  标题和副标题传达清晰的信息。

![](img/f3d530aee6d282229bf76b62837718d7.png)

### 如何创建此图表的技巧

***如何强制区分动物和其他类别？***

+   策略是创建一个辅助排序列。例如，我们可以创建一个二进制标志：如果是动物则分配 1，如果不是则分配 0。然后，首先按这个二进制标志排序，然后按百分比排序。

```py
df['SortOrder'] = df['Animal'].apply(lambda x: 1 if x == 'Other' else 0)
df = df.sort_values(by=['SortOrder', 'Percentage'], ascending=[True, False]).reset_index(drop=True)

fig = go.Figure(
        data=[
            go.Bar(
                x=df['Animal'],
                y=df['Percentage'],
                marker_color=[
                    'lightgrey' if animal == 'Other' else 'darkblue' for animal in df['Animal']
                ],
                text=df['Percentage'].round(1),
                textposition='outside'
            )
        ]
    )
```

## 场景 2：不要覆盖逻辑顺序

作为人类，我们的大脑中根深蒂固着一些序列和模式。对我们来说，这些模式的序列在我们的大脑处理能力的层次结构中比其他类型的序列排序更高。例如：

+   周工作日：周一至周日。

+   其他时间序列，如每日小时段、一年中的月份等

+   一种梯形序列，如“低-中-高”或“小-中-大”

+   项目周期：规划、设计、开发、测试、部署

+   技能水平 - 初级、中级、高级、专家

使用这些序列，无论我们想要展示哪个维度，作为人类，我们希望在阅读图表时保持这些排序，无论一个类别是否与更高的或更低的价值相关联。

假设我给你提供一个如下所示的数据框。你会如何展示这些数据？

![来源：YouGov，发表于 YouGov US 博客](img/19d4ce9212f642dabaf780d00f664907.png)

来源：YouGov，[发表于 YouGov US 博客](https://today.yougov.com/society/articles/34696-most-and-least-favorite-day-week-poll)

### **第一次尝试：单色条形图，具有降序分类。**

首先，让我们绘制`plotly.express`会显示的基本输出。

![来源：YouGov，发表于 YouGov US 博客](img/899348f896cd9327f469e82b09690990.png)

**这种可视化不会伤害你的大脑吗？** 当然，你可以非常容易地回答周六是百分比值最高的日子。然而，你的大脑正在试图不断地按照你在知识中根深蒂固的顺序对 x 轴进行排序。你无意识地试图将周一的条形图作为第一个，然后是周二，等等……不仅如此，但**这种可视化并没有通过在周工作日之间放置“无偏好”条形图来帮助区分另一个类别。**

![图片](img/fd7f6264ed6d5c1fa33c4bbc29daa5c5.png)

**最终尝试：使用“其他”类别的周工作日周期排序**

这个条形图的修正方法很清晰：

1.  不要打乱 x 轴的顺序，并保持它们在周系列中如您所期望的那样。

1.  将场景 1 中的学习成果嵌入，其中我们将“其他”类别推到最后，并使用不同的颜色。

这里是最终结果。

![图片](img/159d487bcf7fdfcfe4768d46970a73f5.png)

**为什么我认为这个图表更好？**

1.  清晰的周趋势

1.  周工作日与其他类别的清晰分离。

1.  通过移除 y 轴和网格线来减少杂乱。

1.  Y 轴标题水平旋转使我们能够提供比简单的“百分比”文本标题更多的上下文。

1.  标题和副标题传达了清晰的信息。

![图片](img/fe31b81651d934d2e86a1da1750f8066.png)

### 如何创建此图表的技巧

***如何强制显示周趋势和另一个类别的分离？***

+   在这种情况下，我采取了一种非常简单的方法：创建一个名为 Day_Number 的新列，其中星期一=1，星期日=7，“无偏好”=8。实际上，当介绍场景 2 时，你可以在数据框截图中看到这个列。

+   考虑到这一点，图表非常简单。

```py
df = df.sort_values(by=['Day_Number'], ascending=True).reset_index(drop=True)

fig = go.Figure(
        data=[
            go.Bar(
                x=df['Day'],
                y=df['Favorite %'],
                marker_color=[
                    'lightgrey' if day_ == 'No preference' else 'darkblue' for day_ in df['Day']
                ],
                text=df['Favorite %'].round(1),
                textposition='outside'
            )
        ]
    )
```

## 场景 3：显示分布

分布是任何从事数据工作的人的日常面包和黄油。在场景 2 中，我们已经介绍了一种分布类型，其中 x 轴的维度是分类的。场景 3 中的不同之处在于，这种排序往往不是分类的，也不属于我们的潜意识心理模型。

假设你正在对波士顿的豪华住宅价格进行研究。你希望在演示中开始展示每个价格区间的豪华住宅价格分布。以下是你可能正在处理的数据。

![作者生成的模拟数据](img/c801ad027a13d8ae06672a9d363e9586.png)

作者生成的模拟数据

### **错误的做法：按“计数”而不是按“_price*grouped”排序**

但为了说明我的观点，我将向你展示如果按数量排序，条形图会是什么样子。

![一团糟！](img/9f9114c6e41b2466a778b63ef35af13b.png)

一团糟！

很明显，这可能是我在一段时间内看到的最糟糕的图表。虽然你可能很快就会回答波士顿豪华住宅最常见的价格是 420 万美元，但其他所有内容都只是简单错误。我甚至不想深入探讨为什么它是错误的，我只想修复它！

### **正确的做法：只需将数据作为直方图绘制，保持 x 轴的顺序**

简单到不能再简单：**不要覆盖 x 轴的顺序**。就这样。请看下面的图表。

![](img/e26be2dc4ffd5bd09398cd248d1b6611.png)

## 场景 4：按多个类别排序以获得更深入的见解

在*[神奇的 Plotly 代码系列（第四部分）：分组条形图与多色条形图](https://towardsdatascience.com/awesome-plotly-with-code-series-part-4-grouping-bars-vs-multi-coloured-bars-645410403ef8)*中，我们实际上已经覆盖了这种情况。在那篇文章中，我讨论了你想在同一条形图中展示 3 个维度的情况。例如，你想展示按国家划分的吸烟者百分比，同时也想展示每个国家所属的大洲。请看下面的示例数据框。

![来源：世界银行。我们的世界数据。](img/e7e526f954e3ff9672b378eb69c1ace5.png)

来源：世界银行。[我们的世界数据。](https://ourworldindata.org)

我不会深入探讨从设计糟糕的图表到最终结果的过程，因为这已经在“第四部分”博客文章中详细介绍了。我将直接跳到我的解决方案。请看下面的图表。

![](img/6c0d0a4d9ef734d2c1b047f1083184ce.png)

**我们在这里做了什么？**

当你有多维数据时，决定先按哪个维度排序是一个好的实践。在这种情况下，我们优先选择按大陆排序（即，将大陆内的国家分组），然后，在每个大陆内对数值百分比字段进行排序。

## 摘要

> 在图表中排序条形图可能看起来很简单，但正如我们所看到的，这不仅仅是按值降序或升序排序。

在这篇文章中，我们探讨了不同的场景来重新思考图表排序，从优先考虑特定的类别如“其他”到尊重自然顺序。我们探讨了逻辑顺序的重要性，比如工作日，以及分布数据如何从其自身的直观结构中受益。我们还探讨了通过分层多个类别来深化洞察力的力量。**通过有意安排数据，您创建出清晰、引人入胜的故事，这些故事与您的受众产生更深的共鸣。**

### 代码在哪里可以找到？

在我的仓库和实时 Streamlit 应用中：

+   Git 仓库：[`github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main`](https://github.com/JoseParrenoGarcia/Plotly-great-examples/tree/main)

+   [Streamlit 应用](https://plotly-great-examples-fs7ctvf5zhvw44nniybkcb.streamlit.app/)

### 致谢

+   世界银行，[我们的世界数据](https://ourworldindata.org/)（CC BY 4.0）

+   [曼彻斯特新闻](https://www.manchestereveningnews.co.uk/news/greater-manchester-news/tiger-is-worlds-favourite-animal-1131562)

+   [YouGov US 博客](https://today.yougov.com/society/articles/34696-most-and-least-favorite-day-week-poll)

## 进一步阅读

感谢阅读这篇文章！如果您对我的其他书面内容感兴趣，这里有一篇文章收集了我所有其他博客文章，按主题组织：数据科学团队和项目管理、数据故事讲述、营销与投标科学以及机器学习与建模。

> [**所有我的书面文章都在这里**](https://medium.com/@joparga3/all-my-written-articles-in-one-place-24ccd6689f72)

## 请继续关注！

如果您想在我发布新的书面内容时收到通知，请随意在 Medium 上关注我或订阅我的 Substack 通讯。此外，我很乐意在 LinkedIn 上与您聊天!

> [**通过我的最新书面内容了解数据科学！**](https://medium.com/@joparga3/subscribe)
> 
> [**Jose 的 Substack | Jose Parreño Garcia | Substack**](https://joseparreogarcia.substack.com/?r=48950f&utm_campaign=pub-share-checklist)

* * *

*最初发布于[`joseparreogarcia.substack.com`](https://substack.com/@joseparreogarcia)。*
