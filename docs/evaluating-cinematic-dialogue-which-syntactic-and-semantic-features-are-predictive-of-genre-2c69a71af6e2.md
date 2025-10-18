# 评估电影对白 - 哪些句法和语义特征可以预测类型？

> 原文：[`towardsdatascience.com/evaluating-cinematic-dialogue-which-syntactic-and-semantic-features-are-predictive-of-genre-2c69a71af6e2`](https://towardsdatascience.com/evaluating-cinematic-dialogue-which-syntactic-and-semantic-features-are-predictive-of-genre-2c69a71af6e2)

### 自然语言处理

从惊悚片中的碎片化语言到动作片中充满咒骂的对话，我们能否仅通过了解对话中的语义和句法特征来猜测电影类型？如果是这样，哪些呢？

我们将研究剧本中的细微对话模式——其词汇、结构和节奏——是否可以成为强大的类型预测因素。这里的重点是双重的：利用句法和语义脚本特征作为预测特征，并强调有信息特征工程的重要性。

许多数据科学课程的主要差距之一是缺乏对领域专业知识和特征生成、工程和选择的重视。许多课程还向学生提供预存的数据库，有时，这些数据库已经过清洗。此外，在工作场所，急于产生结果往往掩盖了假设和验证预测特征的过程，留给特定领域探索和理解的空间很少。

在我自己的经验中，如"[使用多任务和集成学习来预测阿尔茨海默病的认知功能](https://towardsdatascience.com/using-multi-task-and-ensemble-learning-to-predict-alzheimers-cognitive-functioning-7b46fe09f9ff)"所概述，我见证了有信息特征的积极影响。研究已知的阿尔茨海默病预测因素使我能够质疑初始任务和数据，最终导致在建模过程中包含关键特征。

![作者生成的 DALLE 图像](img/7ae5bcda389368afd369a33fa24d30b3.png)

作者生成的 DALLE 图像

在这篇文章中，我深入探讨了一个研究电影对白的项目，以展示我的研究方法和特征提取方法。重点将放在识别和分析电影对话中的文本、语义和句法元素上，研究它们如何相互关联，并评估它们准确预测电影类型的潜力。

## 初始问题

我喜欢以进行文献综述开始每一个项目。我首先记下相关的概念和问题，以指导我的综述。这个初始阶段至关重要，根据我拥有的时间，我会故意避开与当前建模问题直接相关的直接研究。目标是理解更广泛的环境，并首先寻找补充信息。这种策略有助于培养对主题内容的无偏见理解，确保我对问题的处理是有根据的，但不会过早地被他人已经探索过的解决方案和方法论所限制。

### 我记下的一些问题：

+   对话与情感之间是否存在关系？

+   现实生活中的对话与剧本中的对话有何不同？

+   我能从电影对话中理解到什么，以及它与类型的关系是什么？

### 我发现了什么

有一些文献探讨了自然对话与我们的情感之间的相互作用。编剧通过利用文本和句法关系来捕捉情感或情绪。由于不同的情绪与不同的类型相关联，因此这些关系在各个类型之间有所不同。

## 这些句法和文本特征是什么？

我们将提取和评估以下列出的 4 个特征。在每个部分，我会解释其理由：

1.  长度属性

1.  句子类型

1.  词性及粗俗语

1.  情感分析

### 数据

这里使用的数据集是来自 [Kaggle](https://www.kaggle.com/datasets/rajathmc/cornell-moviedialog-corpus/data) 的康奈尔电影对话语料库（MIT 许可证），最初是从 [ConvoKit 工具包](https://github.com/CornellNLP/ConvoKit?tab=MIT-1-ov-file)（Chang 等人，2020 年）检索的。它包含来自 617 部不同电影的超过**30 万**条对话。

### 加载数据

我们将首先使用 `movie_lines.txt` 文件加载数据。

```py
# Define the directory path where the 'movie_lines.txt' file is located
corpus_directory = 'cornell movie-dialogs corpus'

# Construct the full file path
file_path = os.path.join(corpus_directory, 'movie_lines.txt')

# Open the file in read mode with 'mac_roman' encoding
with open(file_path, 'r', encoding='mac_roman') as file:

    # Read the contents of the file and split them into individual lines
    lines = file.read().splitlines()
```

```py
lines[:2]
['L1045 +++$+++ u0 +++$+++ m0 +++$+++ BIANCA +++$+++ They do not!',
 'L1044 +++$+++ u2 +++$+++ m0 +++$+++ CAMERON +++$+++ They do to!']
```

列由 `+++$+++` 分隔，因此这将用作分隔符来分割每一行，提取列，并将数据读入数据框。

```py
# Split each line in 'lines' using ' +++$+++ ' as the separator
preprocessed_list = list(
    map(lambda x: (str(x).split(' +++$+++ ')), lines)
)

# Define column names for the DataFrame
column_names = ['line', 'speaker_id', 'movie_id', 'name', 'text']

# Create a DataFrame using 'preprocessed_list' 
df = pd.DataFrame(preprocessed_list, columns=column_names)

# Display the first 2 rows of the DataFrame
df.head(2)
```

![数据样本。图像由作者提供。](img/ae45f6d2ce63daa2cb9ca1ba3cf8b5b3.png)

数据样本。图像由作者提供。

### 预处理文本

我使用了 spaCy – 一个用 Python 和 Cython 编写的开源自然语言处理库 – 来处理文本。这包括清理缩写，删除标点符号，以及词干化单词。

```py
# Transforms all contractions to their longer form
df['text'] = df.text.map(clean_contractions)

# Removes all punctuation and punctuation errors in the data
df['text_no_punct'] = df.text.map(remove_punctuation)

# Remove words &lt;2 chars and stopwords, lemmatize, &amp; transform to lowercase
df['clean_text'] = df.text_no_punct.map(
    lambda x: preprocess(' '.join(x))
)
```

![预处理后的 DataFrame。图像由作者提供。](img/335e49fe39b71c0ad31b3d9ae0d53166.png)

预处理后的 DataFrame。图像由作者提供。

## 1. 长度属性

在悬疑电影中，对话通常较为稀疏，展示了句法与情感之间的联系。当角色处于恐惧状态时，他们的言语往往简短，而紧张通常会导致更长的陈述（即闲聊），这一特征在喜剧中更为常见。因此，我们将检查语料库中每行的长度属性。

![作者生成的 DALLE 图像](img/23b0b71b85706a9f737661fcf26b68ce.png)

作者生成的 DALLE 图像

在本节中，我们将查看：

1.  每行平均单词数

1.  整个语料库中平均句子数

1.  每行平均单词数的分布

1.  语料库中每行平均句子数的分布

```py
# Calculate the number of words in each line
df['num_words'] = df['text_no_punct'].map(len)

# Extract the number of sentences in each line
df['num_sentences'] = df['text'].map(
    lambda x: len(nltk.sent_tokenize(x))
)

# Remove entries with empty or non-textual content
df = df[df['num_words'] != 0]
```

![添加长度特征后的 DataFrame。图像由作者提供。](img/97c505473d148e023adac5201aecb241.png)

添加长度特征后的 DataFrame。图像由作者提供。

### 每部电影统计数据：箱线图和统计 DataFrame

![长度特征箱线图。图像由作者提供。](img/212aa742135abeefef8d47fa909b6dbd.png)

长度特征箱线图。图像由作者提供。

![长度特征统计 DataFrame。图片由作者提供](img/105d9c28d974cf7a479e00c1f83e4041.png)

长度特征统计 DataFrame。图片由作者提供

在上面的箱线图和统计数据表中，我们看到：

+   单词长度**范围从 0 到 30**，中位数为**7**。四分位距（保留一半数据）表明，**中间 50%的行中单词长度从 4 到 14 个字母**。

+   句子通常是 1 或 2 个句子，有时达到 3 个句子的上限。

![超过句子的行比例。图片由作者提供](img/5bc19c64f4b563c9b8a3cc7c4e08477a.png)

超过句子的行比例。图片由作者提供。

不到一半的剧本行保持多于 1 个句子。这告诉我们**每行剧本都很短**，应该相应地构建。

### 每部电影的基础分布

上述指标是在电影剧本数据中的“每行”基础上计算的。在下一节中，我们将重点转向探索每部电影的平均行长度，使我们能够检查在电影层面的单词长度变化。

![语料库中长度特征统计图。图片由作者提供](img/1c36d41a96d2f7942ea41ff77c67bd5c.png)

语料库中长度特征统计图。图片由作者提供

### 对话密度变化

“长度特征统计 DataFrame”图显示，剧本中的单行从 0 到 582 个单词不等，中位数为 7 个单词，这表明**在逐行基础上对话密度存在高度可变性**。相比之下，**汇总的电影数据显示范围更窄**，每行最大平均为 38.69 个单词，这表明虽然个别行可以非常冗长或简洁，但电影往往平衡到适中的词密度。

### 叙事节奏

超过 39%的剧本行包含多于一个句子，每行分析表明存在复合或复杂句子的趋势。然而，电影平均数的标准偏差更小（句子为 0.29），这表明**不同电影之间的叙事节奏保持一致**，旨在对话交付中保持稳定的节奏。

![作者生成的 DALLE 图像](img/4ca5c3ffcf194593398ab8caf06770d7.png)

作者生成的 DALLE 图像

### 脚本一致性

个别行中位数长度（7 个单词）与电影平均数（11.36 个单词）之间的对比表明，**编剧可能经常在较短的对话行和较长的独白或对话之间穿插**。这种技术可能是为了创造角色之间的动态互动，保持观众的参与度，并确保每部电影都有其独特的节奏和风格。

### 可视化拉平均值向右偏移的异常值

直方图显示右偏斜分布，电影平均行数为 7-13 个单词。这种偏斜表明，少数电影有异常长的行，这些行对整体平均值有重大影响。

![长度特征的直方图。图片由作者提供](img/fe6e460f73254f1beeaee5fe9617ba20.png)

长度特征的直方图。图片由作者提供。

![移除异常值的长度特征直方图。图片由作者提供](img/0ab08c960f58b4d3b5a9daa6521ddc8a.png)

移除异常值的长度特征直方图。图片由作者提供。

在排除异常值后，每行单词的二元分布变得更加明显，表明剧本中有两种常见的行长度。这一观察结果很有趣，因为它可能反映了语料库中的不同风格或类型。每行句子的分布似乎近似正态分布，右偏斜可以忽略不计，表明剧本中句子结构的一致性。

## 2. 句子类型

### **感叹号**

在剧本中表现情感高涨状态有多种方式。其中之一是使用感叹号 (!) 来强调，另一种是使用**大写字母**来强调。我们将查看这两种情况，看看是否与整体情感有相关性。

### **连字符**

将连字符放置在角色的对话末尾 (-) 可能表示他们说话的中断或角色思考的突然暂停（例如，角色有顿悟）。它也可以传达断断续续的言语。

### 问题

我对剧本中问题的存在与其他特征之间的关系没有任何先前的知识或直觉。然而，问题的比例很容易测量，探索是否存在任何可检测的模式可能会很有趣。

![添加了句子类型特征的 DataFrame。图片由作者提供](img/6058c26397baa56736734427e2b5c499.png)

添加了句子类型特征的 DataFrame。图片由作者提供。

以下，我们看到带有问题的行比例，指示为 31.4%，表明电影中**对交互式对话有强烈的偏好**。这比带有感叹的行比例 8.9% 高得多，这可能表明**虽然强烈的情感表达存在，但它们比疑问交流要少**。

![表示句子类型比例的可视化。图片由作者提供](img/c8b7f6496489fffa904eb969a0818bf0.png)

表示句子类型比例的可视化。图片由作者提供。

所有大写单词计数的箱线图显示，使用大写单词并不常见，这表明编剧可能更喜欢在对话中通过更微妙的方法来传达强调，而不是依赖于文本格式。

![所有大写单词计数的箱线图。图片由作者提供](img/706053efeadccfa2bd1e2c53d7db7a92.png)

所有大写单词计数的箱线图。图片由作者提供。

![标点符号使用分布的直方图。图片由作者提供。](img/46a819ba003784cdae2250a5015eb9dc.png)

标点符号使用分布的直方图。图片由作者提供。

虽然疑问句更常见，但不同电影中使用的范围差异很大，可能反映了不同的类型或导演风格。例如，惊悚片可能在对话中构建更多疑问句以维持悬念，而喜剧可能使用感叹句来强调笑点。

![含有结尾破折号的行比例和平均大写单词数的直方图。图片由作者提供。](img/c679dfbce37d490f521b6c79bb5f539b.png)

直方图显示含有结尾破折号的行比例和平均大写单词数。图片由作者提供。

结尾带有破折号的行的直方图显示出向低比例的显著偏斜，这表明在电影剧本中，以破折号结尾的行相对较少。这可能表明中断对话或引导动作的句子（通常用破折号表示）使用得很少，可能是为了保持对话的流畅性或避免过度使用可能会失去其影响力的工具。

## 3. 词性及粗口

词性标注帮助我们理解一个词在句子中的语法功能。例如，历史或传记电影往往充满了专有名词，这使得追踪这些和其他常见标签可能具有揭示性。

根据 Stephen Follows 和 Josh Cockcroft 撰写的 "[通过剧本封面判断剧本](https://stephenfollows.com/wp-content/uploads/2019/01/JudgingScreenplaysByTheirCoverage_StephenFollows_c.pdf)"，"脏话（是）在所有剧本中分布并不均匀 [...] 喜剧是最脏的，略胜动作和恐怖剧本一筹（并且）发誓程度最低的类别是家庭、动画和基于信仰的剧本"（42）。

### 词性标注

我们将首先通过简化文本、抽取样本并使用 SpaCy 进行词性标注来查看文本中最常见的标签。

![文本样本中最常见词性标注的条形图。图片由作者提供。](img/caed53ca581c04b4016580b4835a46ae.png)

文本样本中最常见词性标注的条形图。图片由作者提供。

总体而言，名词是词性中最常见的，形容词和动词的计数相对相似。副词是我们电影中词性最稀少的。

```py
NN: noun, singular or mass
JJ: adjective
VB: verb, base form
VBP: verb, non-3rd person singular present
RB: adverb
```

![词性标注分布图。图片由作者提供。](img/23ec52e1e1e9d4e840aa838de1caa331.png)

词性标注分布图。图片由作者提供。

我选择在这个图表上显示所有四个直方图，因为它突出了电影对话中各种词性的使用差异。**名词在语言环境中占主导地位，占对话的 40%到 60%**，而副词的范围在 0 到 10%之间。这种普遍性强调了电影叙事的具体和有形性质，通常依赖于特定的名词来锚定对话和设置场景。相反，副词出现频率较低，这表明**电影对话可能更倾向于直接和简洁的语言，而不是描述性或限定性短语**。

### 脏话

我们将使用来自[profanityfilter](https://github.com/areebbeigh/profanityfilter/tree/master/profanityfilter/data)的‘badwords.txt’来检测脏话。

![包含脏话的行比例直方图。图片由作者提供。](img/bda680656cd41b2786e3564bde4dc338.png)

包含脏话的行比例直方图。图片由作者提供。

虽然大多数电影台词没有脏话，但在某些剧本中，脏话的出现频率相当高，有些甚至高达 0.37。这可能反映了类型、场景或角色发展选择，其中脏话被用来增加现实感、强度，或描绘角色的个性。

## 4. 情感

我们将利用两个情感分析模型：NLTK Vader，它快速但使用基于规则的基本方法，以及 Flair，它更精确但计算密集。

NLTK Vader 根据单个单词分配情感分数，即使存在强烈的负面单词，也可能因中性单词而存在偏差，使其不够精确。它还难以识别讽刺或语境细微差别。

### 可视化积极、消极、非中性和所有单词的频率

Flair 是一个基于嵌入的模型，这使得它能够捕捉上下文。具有相似向量表示的单词通常在相同的情况下使用。使用这种方法的一个缺点是，它比原始的基于规则的简单方法慢得多。NLTK 模型运行大约需要 4 分钟，而此模型运行大约需要 3 小时。

![各种情感组的词云。图片由作者提供。](img/f4117c79e7f5afd1bb11a40b9e2a5c30.png)

各种情感组的词云。图片由作者提供。

![添加了所有特征的 DataFrame。图片由作者提供。](img/2d45026945bf83860a241725b602da93.png)

添加了所有特征的 DataFrame。图片由作者提供。

## 变量之间的关系

### 相关性

> “皮尔逊相关系数评估两个连续变量之间的线性关系。当其中一个变量的变化与另一个变量成比例变化相关联时，关系是线性的。斯皮尔曼相关系数评估两个连续或有序变量之间的单调关系。在单调关系中，变量倾向于一起变化，但不必以恒定的速率。” ([来源](https://support.minitab.com/en-us/minitab-express/1/help-and-how-to/modeling-statistics/regression/supporting-topics/basics/a-comparison-of-the-pearson-and-spearman-correlation-methods/))

在我们的分析中，我们将使用斯皮尔曼相关系数来识别所有值之间的单调关系。

![特征之间的相关性热图。图片由作者提供。](img/6aa7fa0a8e61df8e45d38f7ad0d99af0.png)

特征之间的相关性热图。图片由作者提供。

### 仅显示显著相关性

以下仅显示 Spearman 相关性的 p 值小于 0.05 的显著相关性。

![仅显示显著相关性的相关性热图。图片由作者提供。](img/efcc990bbecce298642276bc250baca5.png)

仅显示显著相关性的相关性热图。图片由作者提供。

我预计会发现一些显著的相关性，例如平均单词数与平均句子数或平均大写单词数之间的相关性。我还期待以下相关性：

+   情感特征与粗口比例相关。

+   不同词性比例之间的相关性。

有几个有趣的观察结果：

+   感叹号的使用与粗口之间没有相关性

+   问题的使用与粗口之间存在显著的相关性，尽管这种相关性很弱。

+   Flair 情感与问题使用之间存在微弱的负相关性。

平均单词数与专有名词的使用（`prop_noun`）之间存在显著的正相关性，这也可能表明更复杂的对话包含了更多对实体或名称的特定引用，这可能是一些具有复杂世界构建特征的特定体裁（如科幻或奇幻）的特征。

### 粗口与变量

如上所述，我非常惊讶地看到问题与粗口之间存在相关性，而感叹号与粗口之间没有关系。因此，我决定绘制一个斜率图，看看我们是否能在那里发现任何关系。

![带有感叹号和无感叹号的行之间粗口比例变化百分比的斜率图。图片由作者提供。](img/d8260755d33ca421ea835cfaf8bad062.png)

斜率图显示了带有感叹号和无感叹号的行之间粗口比例的变化百分比。图片由作者提供。

### 粗口与变量对比摘要

有趣的是，尽管感叹号比例和粗俗语比例之间没有显著的相关性，但似乎从没有感叹号的对话到有感叹号的对话，粗俗语比例的显著跳跃。

### 最终数据

![最终数据框. 图片由作者提供](img/2d75b9df40db946ba1e881c48a6ab6d4.png)

最终数据框. 图片由作者提供

## 建模

我将快速浏览最后一部分，并简要概述建模过程和性能。然而，如果您想深入了解这里所做的建模工作，请随时告诉我，我将发布第二部分 😊

在这里，我们正在构建一个分类器来预测剧情的类别。

### LazyPredict

为了加快建模阶段，我们使用了 LazyPredict，这是一个 AutoML Python 包，它将所有常见的机器学习算法应用于数据集，并根据任务展示常见的指标。

### 超参数调整：贝叶斯优化

我们随后对前 4 个模型进行了超参数调整：

1.  ExtraTreesClassifier

1.  AdaBoostClassifier

1.  Perceptron

1.  XGBClassifier

传统上，超参数搜索是通过网格搜索（穷举法）进行的，其中对所有可能超参数组合进行经验评估以进行优化。由于试验次数随着每个新超参数的增加而呈指数增长，这通常是非可行的。另一种方法是随机搜索，随机组合超参数，如果未耗尽所有组合，则比网格搜索更有效地达到局部最优。

而不是这两种选择中的任何一种，我将使用贝叶斯优化。这种方法构建高斯过程来模拟黑盒函数和搜索空间。主要优势是我们正收敛到一个局部解（就像任何机器学习模型一样），而不是简单地尝试不同的超参数。

### 手动超参数调整 Extra Trees Classifier

```py
Train F1 Score: 0.985
Train Accuracy Score: 0.984

Test F1 Score: 0.696
Test Accuracy Score: 0.675
```

F1 分数，精确率和召回率的调和平均数，是我们模型性能的关键指标。精确率反映了模型正确识别电影属于“剧情”类型的可靠性，而召回率衡量模型捕获所有相关剧情电影实例的能力。

考虑到约束条件，例如缺乏一个完整的用于过滤低方差列的管道，解决潜在的多元共线性问题，以及更广泛的特征工程过程，模型表现出了合理的效果。下一节将突出显示对模型最重要的特征。

![特征重要性分数. 图片由作者提供](img/27a7aa980ba1d60f253e35872b967c4e.png)

特征重要性分数. 图片由作者提供

## 未来工作

这篇文章主要关注特征生成过程以及在剧本背景下的数据分析。然而，如果我想在建模方面做更多工作，我会专注于特征工程，检查多重共线性效应，并在模型选择上花费更多时间。

更具体地说，我会：

+   采用**集成方法**，其中**第一个模型将使用 tfidf 向量器对语料库中最显著单词进行拟合**，第二个模型将是我这里拟合的特征模型。然后，我将结合这两个模型，看看两个模型的集成是否会提升性能。

+   使用 TFIDF 和潜在狄利克雷分配进行主题建模。也许主题的提取可能会提升性能，特别是对于多标签分类器。

+   添加其他可能对类型具有预测力的特征，例如电影评分、电影年份和每个角色的平均对白量

+   分析随时间变化的平均情感，并将其**分类到“情节弧”类别**。根据 Fellow 的说法，有 6 种常见的叙事情节弧：由富变贫（持续的情感下降）、由贫变富（持续的情感上升）、俄狄浦斯（下降-上升-下降）、灰姑娘（上升-下降-上升）、洞中人（下降-上升）和伊卡洛斯（上升-下降）。

+   我们可以创建一个函数，该函数将平均情感和将电影分类到其中一个情节弧中，看看这也会不会对类型具有预测性。

![平均情感视觉示例。图片由作者提供。](img/51e28747e597af53184f27934afd9c83.png)

平均情感视觉示例。图片由作者提供。

## 结论

希望您喜欢这次分析，并且这篇文章展示了针对特定领域定制分析潜力的可能性。虽然我专注于电影对话，但领域驱动数据分析和建模的原则是普遍适用的。我鼓励您研究您选择的领域，保持好奇心，并在下一次建模任务中发挥创意进行特征工程。我也很乐意听到您在有趣的领域驱动分析方面的经验，所以请在这里留言或给我发电子邮件至[[email protected]](/cdn-cgi/l/email-protection)。谢谢！

### 参考文献

+   Chang, J. P., Chiam, C., Fu, L., Wang, A., Zhang, J., & Danescu-Niculescu-Mizil, C. (2020). ConvoKit: A toolkit for the analysis of conversations. Proceedings of SIGDIAL.

+   康奈尔电影对白语料库。从[`www.kaggle.com/rajathmc/cornell-moviedialog-corpus/kernels`](https://www.kaggle.com/rajathmc/cornell-moviedialog-corpus/kernels)获取。（最初从 ConvoKit 获取）

+   Follows, S. (2019). 通过覆盖范围判断剧本。从[`stephenfollows.com/wp-content/uploads/2019/01/JudgingScreenplaysByTheirCoverage_StephenFollows_c.pdf`](https://stephenfollows.com/wp-content/uploads/2019/01/JudgingScreenplaysByTheirCoverage_StephenFollows_c.pdf)获取
