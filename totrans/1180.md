# 主题建模您的个人数据

> 原文：[`towardsdatascience.com/topic-modelling-your-personal-data-9561e25a042e`](https://towardsdatascience.com/topic-modelling-your-personal-data-9561e25a042e)

![由作者使用 ChatGPT 4o 和 DALL-E-3 创建的图像](img/5fc0ff0ee55ede499eb712691842579d.png)

由作者使用 ChatGPT 4o 和 DALL-E-3 创建的图像

在之前的[文章](https://medium.com/towards-data-science/accessing-your-personal-data-569b8991d745)中，我描述了您如何访问我们每天与之互动的前端、面向消费者的公司存储和使用的个人数据。这些包括零售商、社交媒体、手机服务提供商、金融服务公司以及许多其他公司。我探讨了如何使用各种机器学习模型和可视化来发现这些公司如何看待您。

在撰写那篇文章的过程中，我发现前端公司经常将我们的个人数据与另一组通常被称为数据经纪人或数据聚合器的公司共享（以下简称为聚合器）。聚合器通过从公共记录、其他聚合器和类似来源获取的其他类型的数据来增强我们的数据，以创建我们的个人档案。然后，他们将档案卖回面向消费者的公司和其他组织，用于营销或其他目的。

我的兴趣被激发：这些聚合器究竟保存了我哪些类型的数据？它们存储了多少个特征？是否有主要的数据类型是单个聚合器关注的？如果是的话，这告诉我他们的最终客户是什么？这些最终客户属于哪些行业，他们最看重哪些个人数据？我决定找出答案。

我向三个从事聚合器/经纪人业务的个人数据请求公司提交了个人数据请求：[Acxiom](https://www.acxiom.com/)、[Epsilon](https://www.epsilon.com/us)和[Oracle](https://docs.oracle.com/en/cloud/saas/data-cloud/data-cloud-help-center/AudienceDataMarketplace/AudienceDataMarketplace.html)。以下是它们各自发送给我的数据特征数量的总结（注意，除非另有说明，所有图像均由作者提供）：

![Oracle 的数据与您使用的设备和浏览器相关。不同的设备/浏览器组合会产生不同的结果。Oracle 还提供了一种单独的方式请求“离线”数据，这些数据不是来自您的设备和浏览器（数量非常少）](img/889c41bf1bfef258820a46c4021e0382.png)

*Oracle 的数据与您使用的设备和浏览器相关。不同的设备/浏览器组合会产生不同的结果。Oracle 还提供了一种单独的方式请求“离线”数据，这些数据不是来自您的设备和浏览器（数量非常少）*

从聚合器中的一些数据特征是重复的，出现在两个或所有三个聚合器的数据集中。然而，大多数不是。

如您所见，我仅从这三个供应商那里就收到了关于我的大量数据特征。这比我想手动分析的数据要多，所以我决定尝试主题建模工具来提取每个供应商关注的主题领域的主要主题。

请注意，我并未讨论公司拥有如此数量和类型的个人信息（可能也包括你）可能存在的潜在安全风险、隐私风险或道德考量。我也未涵盖删除数据和停止收集数据的方法。最后，我也没有对从公司使用我的数据中获得的任何价值发表意见。这些可能将是未来文章的主题。六个月后请再来看一看！

我的目标只是探索提取和建模聚合器发送给我的数据的技术。从那以后，我希望了解一些关于聚合器业务的信息。

### **关于数据预处理和清洗的注意事项**

三个供应商都将以 pdf 文件的形式发送我的数据。从 pdf 中提取数据可能具有挑战性。每个 pdf 提取工具都有其优点和缺点。为了这次分析，我需要一个能够从 pdf 文档中的表格中提取数据的工具，其中一些表格跨越了多个页面。为此，[Camelot](https://github.com/atlanhq/camelot)对我来说效果最好。您可以在本文的[Github 仓库](https://github.com/jbraun22/aggregator-data)中的 camelot_pdf_reads Jupyter 笔记本中查看我用来从三个供应商的 pdf 中提取表格数据的代码。

这里是提取的表格数据在 Pandas 数据框格式中的样本：

![Epsilon pdf 文件的样本数据](img/d03222fe36afa6b31029df7ab1ea2077.png)

Epsilon pdf 文件的样本数据

如您从上面的样本中可能猜到的，每个供应商的数据都提出了独特的清洗和准备挑战，这些挑战必须解决，以便将其用于主题建模步骤。例如，Acxiom 保留了多个相同数据属性实例：

![Acxiom 存储关于我的一个数据属性的样本数据。实际上，Acxiom 存储了我名字的 29 个不同版本。](img/ee405ad88105586a6802cb33de69b25e.png)

Acxiom 存储关于我的一个数据属性的样本数据。实际上，Acxiom 存储了我名字的 29 个不同版本。

对于我的主题分析，我只对每个供应商存储的唯一属性感兴趣，而不是供应商可能分配给特定属性的值。因此，我删除了 Acxiom 的所有重复观察结果，只保留了数量最高的观察结果（在我的数据中，名字元素的数量为(029)）。

如上所述，Acxiom 使用类似层次结构的标签列出他们的数据特征（例如，01\. 个人标识符 → 01\. 姓名 → 姓名…）。即使删除了重复的属性条目，前缀（01\. 个人标识符 →…）仍然出现多次。我觉得在数据中保留这些重复的前缀可能会不当地影响我的主题建模，过分重视这些短语。因此，在创建模型之前，我适当地移除了这些前缀。

如下文更详细讨论的，Epsilon 遇到了不同的数据准备问题。发现了一些空记录，这是由于前几行中的随机换行符造成的。还有一些行包含需要扩展的缩写（例如，将 "CMV" 扩展为 "Current Market Value"）。如果缩写的含义或目的不明显，则删除了一些缩写（例如，"MT -"，这似乎是某种 Epsilon 内部代码）。

如下文更详细讨论的，他们的大多数推断都集中在美国家庭数据上，无论是美国邮政编码还是美国人口普查地理级别。因此，大多数元素描述都带有 "Zip"、"Zip2"、"Census" 或类似的限定词。

![](img/2242b3e76078d6b5847fcbb77052d778.png)![同一数据特征在不同地理级别的 Epsilon 观察示例](img/24e6d506a5a156fadefd4f218746fdf7.png)

同一数据特征在不同地理级别的 Epsilon 观察示例

为了在我主题模型中关注独特的特征，我从特征描述中移除了地理限定词，然后删除了产生的重复特征条目。

与 Acxiom 类似，Oracle 的数据以层次结构的形式呈现。层次结构中的最高级别代表了 Oracle 获取数据的数据源（无论是来自 Oracle 自己的内部来源还是来自 Oracle 的数据合作伙伴之一）。与 Acxiom 不同，Oracle 的层次结构有时会深入几个级别：

![](img/d33f2e840c333306657d8a273389ce07.png)![Oracle 在数据层次结构多个级别的特征示例](img/2050df677c4c76820e14dbc08b00d2f5.png)

Oracle 在数据层次结构多个级别的特征示例

我的计划是简单地删除高级别的限定词，以避免它们的重复值淹没主题模型。在光谱的另一端，我决定删除具有多个层次结构级别的数据元素中的最低级别描述（一些有 17 个级别！）这样做时，我的假设是最低、最详细的级别可能不太常见，并且可能被主题模型归为低相关性主题。

在这个计划下，挑战变成了确定在 Oracle 的 8,200 多个数据记录中使用的适当中间级别，以捕捉足够的意义来生成可用的主题模型。经过一些探索性数据分析和人工作业审查，结果发现，使用每个记录的第三级和第四级层次结构提供了足够的区分度，使模型能够产生有意义的主题。

![Oracle 记录的样本，仅包含层次结构的第 3 级和第 4 级（第一级是"level_0"）](img/5a40ddeefcc53dc0cd221383ae9df58b.png)

Oracle 记录的样本，仅包含层次结构的第 3 级和第 4 级（第一级是"level_0"）

为了使本文的重点放在主题建模上，我省略了为每个聚合器的数据执行的 EDA 和数据清洗步骤的代码。相反，我专注于我所使用的各种主题模型的代码和结果。您可以在本文的[repo](https://github.com/jbraun22/aggregator-data)中找到我用于 EDA 和数据清洗的代码，每个供应商的数据都有一个单独的 Jupyter 笔记本。

### ***建模方法***

如果你搜索主题建模的示例，你看到的例子通常集中在较长的文本形式，如段落，或者较短的文本形式，如 X 条推文。与这些类型的数据集不同，我试图分析的数据元素不包含完整的句子或短语。它们是用于标记数据的单词串。它们包含术语和一些行业特定术语。我的一个目标就是看看主题建模在这独特数据上的表现。

我在这里分享了对我的数据尝试多种不同的主题建模工具的结果，包括传统的模型如 LDA、NMF 和 TF-IDF，以及新的 transformer 模型如 BERTopic。与我的先前文章一样，我使用数据不需要任何许可，因为这数据是我的个人数据。

我在尝试从三个供应商的数据中尝试不同的模型时，严重依赖 Nicolo Cosimo Albanese 的[文章](https://towardsdatascience.com/topic-modeling-with-lsa-plsa-lda-nmf-bertopic-top2vec-a-comparison-5e6ce4b1e4a5)，以指导我在数据上尝试的模型。它出色地讨论了每种类型模型在不同用例中的优缺点，并且它的代码示例非常优秀。

我将用于主题建模的数据限制为这三个聚合器在我个人资料中存储的广泛*推断*数据元素。我排除了每个供应商认为的地面真实数据元素。非推断数据元素通常与个人标识符和特征有关，如姓名、电话号码、地址、电子邮件地址、种族、民族、教育、宗教以及收入/财富指标：

![关于我的 Acxiom 数据的推断与非推断数据元素的计数](img/df505c64857f8eeff868bc27dbbcd375.png)

关于我的 Acxiom 数据的推断与非推断数据元素的计数

虽然很有趣，但在每个聚合器的数据中，非推断数据元素的数量远远多于推断数据元素。我觉得推断元素更好地描绘了聚合器及其最终客户群最感兴趣的事物。

在本文中，我只显示了每个聚合器中的数据元素描述。为了保护我自己的个人隐私，我没有显示聚合器为每个元素分配给我的值。尽管我没有对这些分配值的准确性进行彻底分析，但我的粗略估计是，在非推断和推断数据元素中，准确性超过 80%。

## ***Acxiom***

我对清洗和预处理后的 Acxiom 数据的视觉审查显示，大部分观测数据都与汽车和其他车辆相关。然而，剩余的非汽车相关观测数据仍然很有趣。它们包括对我的财务行为的推断。我不想这些主题被我的主题模型中的车辆相关推断所淹没。因此，我创建了两个独立的主题模型，一个用于车辆推断，另一个用于非车辆推断。

### Acxiom 车辆相关推断

作为第一步，我尝试使用 Acxiom 的车辆相关推断进行[非负矩阵分解模型](https://en.wikipedia.org/wiki/Non-negative_matrix_factorization)。与其他传统模型一样，NMF 需要对文本进行一些额外的预处理以确保良好的结果。具体来说，必须移除对主题模型没有贡献的常见噪声词（“停用词”）。标点符号也必须移除。

你还需要指定一个数字范围（“n-gram 范围”），用于构建模型时使用的相邻词短语的数量。在这里，我使用了三到五个词的组，并使用 scikit-learn CountVectorizer 对象来找出在车辆相关推断数据中最频繁出现的 3-5-gram 短语。

```py
# topic analysis code and comments borrowed from https://www.anaconda.com/blog/introduction-to-text-analysis-with-python-in-excel
# some preprocessing steps modelled after https://towardsdatascience.com/elegant-text-pre-processing-with-nltk-in-sklearn-pipeline-d6fe18b91eb8

# code assumes the list of phrases to be analyzed is in a pandas series
# called veh_inf_no_dups_veh (see the Git repo mentioned earlier in this article
# for the code used to build this series)

import nltk
nltk.download('stopwords')
from nltk.corpus import stopwords
stopwords_list = stopwords.words('english')
from sklearn.feature_extraction.text import CountVectorizer 

# set range for n-grams to be created from the text
ngram_range = (3,5)

# set options and format text for graph of topic model based on n-gram range
color_spec='c'
if ngram_range[0] == 2:
    ngram_txt_1 = 'Bi-grams'
elif ngram_range[0] == 3:
    ngram_txt_1 = 'Tri-grams'
else:
    ngram_txt_1 = f'{ngram_range[0]}-grams'

if ngram_range[1] == 3:
    ngram_txt_2 = 'Tri-grams'
else:
    ngram_txt_2 = f'{ngram_range[1]}-grams'

plot_title_text = 'Inferences - Collected/Processed Datan' + 
                  'Vehicle-related Featuresn' + 
                   ngram_txt_1 + ' - ' + ngram_txt_2

# find and display the highest occurring n-grams in the n-gram range
# Create CountVectorizer object
# CountVectorizer converts a collection of text documents to a matrix of token counts
c_vec = CountVectorizer(stop_words=stopwords_list, ngram_range=ngram_range)
# Fit the CountVectorizer to the data to get a matrix of ngrams
ngrams = c_vec.fit_transform(veh_inf_no_dups_veh)
# Count the frequency of ngrams
count_values = ngrams.toarray().sum(axis=0)
# Get a list of ngrams
vocab = c_vec.vocabulary_
# Create a DataFrame to store the frequency and n-gram, sorted in descending order of frequency
df_ngram = pd.DataFrame(sorted([(count_values[i],k) for k,i in vocab.items()], reverse=True)
            ).rename(columns={0: 'frequency', 1:ngram_txt_1 + ' - ' + ngram_txt_2})
# Display the top 20 n-grams by frequency
df_ngram.head(n=20) 
```

![车辆推断主题中最常出现的 3、4 和 5-gram](img/1bd70f6cdea753232b18decf8bbda8c7.png)

车辆推断主题中最常出现的 3、4 和 5-gram

接下来，我使用 TfidfVectorizer 对象与 NMF 对象一起构建和可视化主题模型：

```py
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.decomposition import NMF
from sklearn.pipeline import make_pipeline

# TF-IDF (Term Frequency-Inverse Document Frequency) is a technique used to quantify a word in documents
# It is used to reflect how important a word is to a document in a collection, 
# or corpus, of documents

# Create a TF-IDF vectorizer object
tfidf_vectorizer = TfidfVectorizer(stop_words=stopwords_list, ngram_range=ngram_range)

# Create an NMF (Non-Negative Matrix Factorization) object, allowing 
# us to group major topics and sub-topics
# The n_components parameter is used to specify the number 
# of major topics to extract

nmf = NMF(n_components=3)

# Create a pipeline object that sequentially applies the TF-IDF vectorizer and NMF
pipe = make_pipeline(tfidf_vectorizer, nmf)

# Fit the pipeline to the data
pipe.fit(veh_inf_no_dups_veh)

# set options to allow for wrapping the sub-topic labels next to the bars 
# in the graph

# text wrap the topic labels for use in the bar chart
# text wrapping technique from: https://medium.com/dunder-data/automatically-wrap-graph-labels-in-matplotlib-and-seaborn-a48740bc9ce
import textwrap
def wrap_labels(ax, width, break_long_words=False):
    labels = []
    for label in ax.get_yticklabels():
        text = label.get_text()
        labels.append(textwrap.fill(text, width=width,
                      break_long_words=break_long_words))
    ax.set_yticklabels(labels, rotation=0)

def plot_top_words(model, feature_names, n_top_words, title):
    """
    Plot top words in topics 
    source: https://scikit-learn.org/stable/auto_examples/applications/plot_topics_extraction_with_nmf_lda.html#sphx-glr-auto-examples-applications-plot-topics-extraction-with-nmf-lda-py
    """
    import matplotlib.pyplot as plt
    fig, axes = plt.subplots(1, 3, figsize=(30, 15), sharex=True)
    axes = axes.flatten()
    for topic_idx, topic in enumerate(model.components_):
        top_features_ind = topic.argsort()[: -n_top_words - 1 : -1]
        top_features = [feature_names[i] for i in top_features_ind]
        weights = topic[top_features_ind]
        ax = axes[topic_idx]
        ax.barh(top_features, weights, height=0.6, color=color_spec)
        ax.set_title(f"Topic {topic_idx +1}", fontdict={"fontsize": 30})
        ax.invert_yaxis()
        ax.tick_params(axis="both", which="major", labelsize=20)
        wrap_labels(ax, 15)
        for i in "top right left".split():
            ax.spines[i].set_visible(False)
        fig.suptitle(title, fontsize=40)
    plt.subplots_adjust(top=0.8, bottom=0.05, wspace=0.90, hspace=0.3)
    plt.show()

# Plot the top words in the topics identified by the NMF model
plot_top_words(
    nmf, tfidf_vectorizer.get_feature_names_out(), 7, plot_title_text
)
```

![与车辆相关的推断的主题模型](img/e76fa6de6bed1b1cbd5207d54603f4aa.png)

与车辆相关的推断的主题模型

从这里我可以看出，第一个主要主题（“主题 1”）与关于我作为各种车辆型号所有者的“排名”的推断相关。我假设“排名”是 Acxiom 推导出的一个度量，表示我拥有特定型号的可能性。

第二个主要主题涵盖了与我可能感兴趣的新车辆相关的推断。第三个主要主题涉及关于我的相对于某个车辆品牌（与第 1 个主题中的车辆型号相对）的排名的推断。

我假设"make"描述了一种车型（轿车、房车、SUV 等）。然而，查看 Topic 3 中加权列表下方的子主题，显示了特定的制造商（例如，尼桑和丰田），而不是车辆类型。制造商也出现在 Topic 1 的较低子主题中。对我来说，Acxiom 如何区分车辆"型号"与"品牌"以及制造商并不清楚。

作为实验，我尝试使用不同的 n-gram 范围值运行主题模型。结果有所变化，但并不剧烈。例如，以下是双词组到三词组范围中最常出现的 n-grams 和主题模型：

![车辆推断主题中最常出现的双词组和三词组](img/e7f35baa8c69d1f1e0e928b86348bbe6.png)

车辆推断主题中最常出现的双词组和三词组

![主要主题及其子主题 - 车辆推断主题](img/bee0193fcca66e14fe6cb9c893418c88.png)

主要主题及其子主题 – 车辆推断主题

早期的 tri-gram-to-5-gram 范围模型与上述双词组-三词组结果相比，在子主题上提供了更多的具体性。汽车制造商的名称（宝马、雪佛兰）在 tri-gram-to-5-gram 模型中出现的频率更高。

有趣的是，当使用不同的 n-gram 范围时，第三个主要主题，Topic 3，发生了变化。在 tri-gram-to-5-gram 的 Topic 3 中，我相对于一个车辆品牌的排名被替换成了我在 bi-gram-to-tri-gram 模型中对车辆市场细分忠诚度的排名。

我从中学到的教训是，在大量文本上进行主题总结时，尝试不同的 n-gram 范围组合是有益的。您可能会得到不同的结果，这些结果可以导致有用的见解，并为您的研究提供探索的替代路径。

***Acxiom 推断 – 非车辆***

接下来，我查看了我对 Acxiom 的非车辆推断的结果，我查看了一个双词组到三词组范围模型的结果：

![非车辆推断最频繁的术语 - 双词组到三词组模型](img/b4ca1fab442b0768cbd7dc80d64d2371.png)

非车辆推断最频繁的术语 – 双词组到三词组模型

![前三个主题及其子主题 - 非车辆推断](img/991d3ae9a8c64750d4043005b6296c67.png)

前三个主题及其子主题 – 非车辆推断

在此模型中，第一个主要主题组关注个人和家庭购买行为和支出。第二个主要主题组涵盖了家庭收入和资产。最后，第三个主题涵盖了信贷和信用卡信息。

注意，您可以更改 NMF 模型在您的数据中尝试找到的主题数量。您不仅限于三个主题。在代码中的 nmf = NMF(n_components=3)语句中更改 n_components 参数可以调整找到的主题数量。通过尝试这个值，您可能会对数据中的主题有不同的见解。

### ***Acxiom 总结***

值得重申的是，上述分析是基于 Acxiom 在其推断数据中包含的主题特征。它不包括 Acxiom 为我分配的那些特征的值。这些值在 Acxiom 发送给我的报告中单独一列。上面条形图中的数字刻度代表每个主题特征在语料库中的相对重要性。

Acxiom 的焦点主要集中在对我拥有的、偏好的或可能正在市场上购买汽车类型的推断。这告诉我，汽车制造商是 Acxiom 客户和收入来源的重要组成部分。

## ***Epsilon***

Epsilon 的报告中共有 2,549 个推断数据点。我的探索性数据分析揭示，2,428 个或 95%的推断与我所居住的地理区域相关。这些基于地理的推断在邮政编码、人口普查区和其他地理级别上，提供了关于那些地理区域内所有居民的汇总数据，而不仅仅是关于我的特定数据。剩余的 121 个推断是关于我个人的。

作为 Epsilon 的第一个主题模型，我决定继续使用与上面显示的 Acxiom 相同的 NMF 代码。然而，这次我决定在 Acxiom 部分末尾提到的超参数调整想法上进行更多实验。具体来说，我使用了不同数量的请求主题，从 3 到 8 不等。我还尝试了不同的 n-gram 范围，从双词到三词到 4-gram 到 7-gram。

我通过视觉检查主题结果来确定哪个参数组合能生成最合理、最易懂的主题。正如 João Pedro 在他的[文章](https://towardsdatascience.com/understanding-topic-coherence-measures-4aa41339634c#:~:text=What%20a%20Topic%20Coherence%20Metric%20assesses%20is%20how,to%20give%20a%20coherence%20score%20to%20a%20topic.)中有所帮助地描述的那样，你可以使用基于统计的几个指标来衡量模型和测试的参数组合创建的主题的连贯性。

我的直觉是，更高价值的 n-gram 模型会给我带来最佳结果。但结果证明这是错误的。双词到三词模型在创建连贯、区分度高的主题组方面做得比 4-gram-to-7-gram 模型要好得多。这一点在请求的主题数量方面也得到了证实。

例如，以下是我请求 8 个主题时，4-gram-to-7-gram 模型创建的主题组：
