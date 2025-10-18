# 如何构建机器学习的数据管道

> 原文：[`towardsdatascience.com/how-to-build-data-pipelines-for-machine-learning-b97bbef050a5`](https://towardsdatascience.com/how-to-build-data-pipelines-for-machine-learning-b97bbef050a5)

这是关于全栈数据科学（FSDS）的[更长的系列文章](https://shawhin.medium.com/list/full-stack-data-science-f0910c75d006)中的第三篇文章。在[上一篇文章](https://towardsdatascience.com/data-science-project-management-e8787d818ad0)中，我介绍了一个用于构建机器学习（ML）解决方案的 5 步项目管理框架。虽然机器学习可能会让人联想到复杂的算法和技术，但**机器学习解决方案的质量取决于可用数据的质量**。这引发了在 FSDS 中需要数据工程（DE）技能的需求。本文将讨论在此背景下最关键的数据工程技能，并通过一个真实世界的例子进行说明。

![由 Unsplash 上的 blowup 拍摄的照片](img/9179235505005a5942e57347812e2ce9.png)

Photo by [the blowup](https://unsplash.com/@theblowup?utm_source=medium&utm_medium=referral) on [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)

* * *

全栈数据科学（FSDS）涉及端到端管理和实施机器学习（ML）解决方案。**数据工程**是这一过程的关键，即**使数据便于分析和机器学习应用** [1]。

虽然这可能涉及广泛的任务（例如，数据建模、设计模式、管理分布式系统），但在 FSDS 的背景下，数据工程归结为一件关键事情——构建数据管道。

**数据管道**将数据从 A 点传输到 B 点。例如，抓取网页，重新格式化数据，并将其加载到数据库中。数据管道由 3 个步骤组成——提取（E）、转换（T）和加载（L），它们可以以两种方式组合——ETL 或 ELT。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FOnIQrDiTtRM%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DOnIQrDiTtRM&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FOnIQrDiTtRM%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FOnIQrDiTtRM%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DOnIQrDiTtRM&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FOnIQrDiTtRM%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## **ETL 与 ELT**

虽然这两种管道类型之间的区别可能听起来很微妙，但在实践中它们看起来非常不同 [2]。

**ETL（提取、转换、加载）**涉及从源提取数据，将其转换为有用的形式，并以固定格式（通常是在数据库或数据仓库中的表格）存储。这对于可以表示为**行和列**的数据以及**服务于狭窄的下游应用**的数据来说非常好，例如用于训练倾向性模型的客户级销售数据。

**ELT（提取、加载、转换）**另一方面，以原始格式（通常是在数据仓库或数据湖中）提取数据并加载。这种方式以提供**更多下游用例的灵活性**的方式集中了组织的各种数据源。此外，ELT 支持非结构化和半结构化数据（即不以行和列表示的数据）。

## **ETL（用于 FSDS）**

尽管 ELT 已成为企业中的规范[2]，但全栈数据科学家通常构建**以产品为导向的数据管道**（即针对特定用例构建的管道）。因此，ETL 范式可能是大多数机器学习项目的自然选择。

让我们逐一走过这种类型管道的每个阶段。

## **提取**

任何数据管道的第一步是**从其来源提取数据**。这可能来自 CRM 的潜在客户数据、电子商务平台的销售数据、社交媒体的营销数据等。虽然企业可能有数百（如果不是数千）个数据来源[2]，但大多数机器学习项目只涉及几个关键数据来源。

**大多数企业的数据来源** **通过第三方运行**，这些数据源（理想情况下）可以通过官方 API 访问，例如 HubSpot 的 API、Shopify 的 API 和 Meta 的 API。

然而，某些来源的数据可能无法立即获得，需要定制软件来提取必要的信息。这可能涉及抓取公共网页、从自托管系统收集数据、收集原始传感器数据或从文件系统中提取文档。

## **转换**

在提取过程中，数据通常是半结构化（例如，JSON、.csv）或非结构化（文档、图像或其他二进制文件）。转换步骤旨在**将这些数据转换为适合下游任务格式的数据**。

这可能包括广泛的操作。以下是一些示例。

+   管理数据类型和范围

+   去重

+   填充缺失值

+   处理特殊字符和值

+   特征工程

+   将数据转换为结构化格式（例如，数据库或数据仓库的表格）。

如上所述的列表表明，转换步骤需要全栈数据科学家同时扮演**数据工程师和数据科学家**的角色。此外，在机器学习项目开发过程中，随着新见解的获得，此步骤可能需要多次回顾。

## **加载**

一旦转换，数据必须**便于下游任务使用**。数据仓库和数据湖已成为企业中的标准，因为它们旨在满足 PB 级数据需求。

然而，许多机器学习系统可以使用 GB 级数据开发。例如，一个包含 1M 行和 1K 列的 FP64 数组将需要大约 10GB 的存储空间。在这些情况下，关系数据库（例如，MySQL，PostgreSQL）或更简单的数据存储（例如，S3，Google Drive，Dropbox，系统文件目录）可能就足够了。

尽管最佳存储解决方案将取决于特定用例的细节，但我相信**尽可能保持简单**，并且只有在事情开始出错时才寻求更复杂的解决方案。以下是我喜欢用作起点的大致指南。

+   **MB 级，少量来源**：保留在项目目录中

+   **GB 级，少量来源**：简单存储（例如 S3，Google Drive，Dropbox）

+   **GB 级，多个来源**：关系数据库（例如 MySQL，PostgreSQL）

+   **TB 级，多个来源**：数据仓库（例如 Amazon Redshift，Google BigQuery，Snowflake）

+   **PB 级，多个来源**：数据湖（例如 Databricks Delta Lake，Snowflake，AWS Lake Formation）

## **编排**

随着数据源和流程的增长，实施和管理数据管道变得具有挑战性。这就是编排工具（如 Airflow）有帮助的地方。

**Airflow**在数据工程师中很受欢迎，因为它提供了一种完全使用 Python 的方式来**安排和管理批处理工作流程**。这意味着数据管道可以设置为在特定时间间隔或特定事件发生时运行。

![一个简单的数据管道的 DAG。图片由作者提供。](img/63fc72bf7482f1e012a79f2b3d596e10.png)

一个简单的数据管道的 DAG。图片由作者提供。

## **数据管理**

一旦数据管道离开开发环境，实施有效的数据管理和监控流程就变得很重要。虽然管理的程度将取决于数据管道的体积和复杂性，以下是一些需要考虑的关键事项。

+   **数据字典**：在表和列级别（或文件夹和文件级别）上对数据进行人类可读的描述。

+   **数据版本控制与备份**：跟踪数据的多个版本并确保适当的备份。这许多数据平台都内置了这一功能。

+   **数据可观察性**：设置监控系统以跟踪性能并在出现问题时发送警报。

+   **数据治理**：围绕数据定义规则以确保质量、安全性、合规性、跟踪血缘关系并定义所有权。当处理多个用例和数据源时，这变得至关重要。

## **示例代码：YouTube 视频字幕的 ETL**

现在我们对数据管道有了基本的了解，让我们通过一个简单但真实世界的例子来构建一个。在这里，我基于[上一篇文章](https://towardsdatascience.com/data-science-project-management-e8787d818ad0)中的案例研究，实现了一个 ETL 管道来自动整理我所有 YouTube 视频生成的字幕。

🔗 [GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/tree/main/full-stack-data-science/data-engineering) | [全栈项目仓库](https://github.com/ShawhinT/yt-search)

* * *

我们首先导入一些库和一个秘密的 YouTube API 密钥。如果您没有 API 密钥，可以按照 [此指南](https://developers.google.com/youtube/v3/getting-started)创建一个。

```py
import requests
import json
import polars as pl
from my_sk import my_key

from youtube_transcript_api import YouTubeTranscriptApi
```

## 提取

接下来，我们将定义变量以帮助我们从 YouTube API 中提取视频数据。在这里，我指定了我的 YouTube 频道 ID 和 API URL，初始化 _page*token*，并创建一个用于存储视频数据的列表。

```py
# define channel ID
channel_id = 'UCa9gErQ9AE5jT2DZLjXBIdA'

# define url for API
url = 'https://www.googleapis.com/youtube/v3/search'

# initialize page token
page_token = None

# intialize list to store video data
video_record_list = []
```

下一段代码可能看起来有些吓人，所以我将首先解释正在发生的事情。我们将对 YouTube 的搜索 API 执行 GET 请求。这就像在 YouTube 上搜索视频一样，但我们不是使用 UI，而是以编程方式执行搜索。

由于搜索结果每页限制为 50 个，我们需要递归执行搜索以返回符合搜索标准的每个视频。以下是 Python 代码中的样子。

```py
# extract video data across multiple search result pages

while page_token != 0:
    # define parameters for API call
    params = {'key': my_key, 'channelId': channel_id, 
              'part': ["snippet","id"], 'order': "date", 
              'maxResults':50, 'pageToken': page_token}
    # make get request
    response = requests.get(url, params=params)

    # append video data from page results to list
    video_record_list += getVideoRecords(response)

    try:
        # grab next page token
        page_token = json.loads(response.text)['nextPageToken']
    except:
        # if no next page token kill while loop
        page_token = 0
```

*getVideoRecords()* 是一个用户自定义函数，用于从 API 响应中提取相关信息。

```py
# extract video data from single search result page

def getVideoRecords(response: requests.models.Response) -> list:
    """
        Function to extract YouTube video data from GET request response
    """

    # initialize list to store video data from page results
    video_record_list = []

    for raw_item in json.loads(response.text)['items']:

        # only execute for youtube videos
        if raw_item['id']['kind'] != "youtube#video":
            continue

        # extract relevant data
        video_record = {}
        video_record['video_id'] = raw_item['id']['videoId']
        video_record['datetime'] = raw_item['snippet']['publishedAt']
        video_record['title'] = raw_item['snippet']['title']

        # append record to list
        video_record_list.append(video_record)

    return video_record_list
```

现在我们有了关于我所有 YouTube 视频的信息，让我们提取自动生成的字幕。为了使视频 ID 更容易访问，我将视频数据存储在 Polars 数据框中。

```py
# store data in polars dataframe
df = pl.DataFrame(video_record_list)
print(df.head())
```

![数据框头部。图片由作者提供。](img/a45c8037406d8a0387e02cebb0bd8f41.png)

数据框头部。图片由作者提供。

为了获取视频字幕，我将使用 _youtube_transcript*api* Python 库。我将遍历数据框中的每个视频 ID 并提取相关的字幕。

```py
# intialize list to store video captions
transcript_text_list = []

# loop through each row of dataframe
for i in range(len(df)):

    # try to extract captions
    try:
        # get transcript
        transcript = YouTubeTranscriptApi.get_transcript(df['video_id'][i])
        # extract text transcript
        transcript_text = extract_text(transcript)
    # if not captions available set as n/a
    except:
        transcript_text = "n/a"

    # append transcript text to list
    transcript_text_list.append(transcript_text)
```

再次，我使用一个名为 _extract*text()* 的用户自定义函数从 API 中提取必要的信息。

```py
def extract_text(transcript: list) -> str:
    """
        Function to extract text from transcript dictionary
    """

    text_list = [transcript[i]['text'] for i in range(len(transcript))]
    return ' '.join(text_list)
```

然后，我们可以将每个视频的字幕添加到数据框中。

```py
# add transcripts to dataframe
df = df.with_columns(pl.Series(name="transcript", values=transcript_text_list)) 
print(df.head())
```

![带有字幕的数据框头部。图片由作者提供。](img/d6681514f30464648bbcd9bef021030a.png)

带有字幕的数据框头部。图片由作者提供。

## 转换

提取数据后，我们可以将其转换，使其为下游用例做好准备。这需要进行一些探索性数据分析 (EDA)。

### 处理重复项

EDA 的一个良好起点是检查每列中唯一行和元素的数量。在这里，我们期望每一行都能通过 video_id 唯一标识。此外，除了没有字幕的视频外，每列不应有重复的元素，我们将这些设置为 "*n/a*"。

下面是一些用于探测这些信息的代码。我们可以从输出中看到数据与我们的预期相符。

```py
# shape + unique values
print("shape:", df.shape)
print("n unique rows:", df.n_unique())
for j in range(df.shape[1]):
    print("n unique elements (" + df.columns[j] + "):", df[:,j].n_unique())

### output
# shape: (84, 4)
# n unique rows: 84
# n unique elements (video_id): 84
# n unique elements (datetime): 84
# n unique elements (title): 84
# n unique elements (transcript): 82
```

### 检查数据类型

接下来，我们可以检查每列的数据类型。在上面的图像中，我们看到所有列都是字符串类型。

虽然这对于 *video*id*、*title* 和 *transcript* 是合适的，但对于 *datetime* 列来说则不是好的选择。我们可以以下这种方式更改此类型。

```py
# change datetime to Datetime dtype
df = df.with_columns(pl.col('datetime').cast(pl.Datetime))
print(df.head())
```

![更新 datetime 数据类型后的数据框头部。图片由作者提供。](img/56bc863c592f767f02c0c2149eaae847.png)

更新日期时间数据类型后的数据框头部。图由作者提供。

### 处理特殊字符

由于我们正在处理文本数据，因此注意特殊字符字符串非常重要。这需要一点手动浏览文本，但几分钟之后，我发现两个特殊情况：*‘ → '* 和 *& → &*

在下面的代码中，我将这些字符串替换为适当的字符，并将 "*sha*" 改为 "*Shaw*"。

```py
# list all special strings and their replacements
special_strings = ['&amp;#39;', '&amp;amp;', 'sha ']
special_string_replacements = ["'", "&amp;", "Shaw "]

# replace each special string appearing in title and transcript columns
for i in range(len(special_strings)):
    df = df.with_columns(df['title'].str.replace(special_strings[i], 
                          special_string_replacements[i]).alias('title'))
    df = df.with_columns(df['transcript'].str.replace(special_strings[i], 
                          special_string_replacements[i]).alias('transcript'))
```

## Load

由于这里的数据集非常小（84 行和 4 列，约 900k 字符），我们可以直接在项目目录中存储数据。这可以通过 Polars 中的 _write*parquet()* 方法一行代码完成。最终文件大小为 341 KB。

```py
# write data to file
df.write_parquet('data/video-transcripts.parquet')
```

> [**YouTube-Blog/full-stack-data-science/data-engineering at main · ShawhinT/YouTube-Blog**](https://github.com/ShawhinT/YouTube-Blog/tree/main/full-stack-data-science/data-engineering)

## 接下来是什么？

在这里，我们讨论了在全栈数据科学背景下构建数据管道的基础知识，并详细介绍了具体示例。尽管示例展示了真实世界数据管道的核心，但如何自动化此过程并不明确。

在本系列的[下一篇文章](https://towardsdatascience.com/automating-data-pipelines-with-python-github-actions-c19e2ef9ca90)中，我将展示我们如何使用 GitHub actions 每天自动运行这个数据管道，以便下游机器学习任务可以使用新鲜数据。

更多内容请见下 👇

> [**全栈数据科学**](https://shawhin.medium.com/list/f0910c75d006)

* * *

## 资源

**联系方式**: [我的网站](https://shawhintalebi.com/) | [预约通话](https://calendly.com/shawhintalebi)

**社交平台**: [YouTube 🎥](https://www.youtube.com/channel/UCa9gErQ9AE5jT2DZLjXBIdA) | [LinkedIn](https://www.linkedin.com/in/shawhintalebi/) | [Twitter](https://twitter.com/ShawhinT)

**支持**: [请我喝杯咖啡](https://www.buymeacoffee.com/shawhint) ☕️

> [**免费获取我每篇新文章的访问权限**](https://shawhin.medium.com/subscribe)

* * *

[1] [数据工程是如何工作的](https://www.youtube.com/watch?v=qWru-b6m030&list=WL&index=9)

[2] [ETL 与 ELT 的区别](https://aws.amazon.com/compare/the-difference-between-etl-and-elt/)
