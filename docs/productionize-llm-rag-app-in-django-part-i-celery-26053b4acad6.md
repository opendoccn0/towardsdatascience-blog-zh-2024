# 在 Django 中生产化 LLM RAG 应用——第 I 部分：Celery

> 原文：[`towardsdatascience.com/productionize-llm-rag-app-in-django-part-i-celery-26053b4acad6`](https://towardsdatascience.com/productionize-llm-rag-app-in-django-part-i-celery-26053b4acad6)

![图片来源：Outside Inc](img/56cc258515affb00cf4929db7b592c66.png)

图片来源：Outside Inc

自从我上次关于 LLM 的文章以来已经有一段时间了，我很高兴分享我的原型已经成功作为 Outside 的第一个 LLM 驱动的聊天机器人 Scout 投入生产。如果你是 Outside+会员，你可以在[`scout.outsideonline.com/`](https://scout.outsideonline.com/)查看。

这次旅程始于 2023 年 3 月的一个周末好奇心项目。我有了用 OpenAI 的 LLM 和 Outside 的内容作为知识库来构建问答聊天机器人的想法。后来，我在我们内部产品演示日分享了原型，并很高兴看到它引发的兴趣。Scout 很快成为了一个官方项目。2023 年 11 月 28 日，我们向有限的 Outside+会员推出了 Scout。快进到今天，2024 年 4 月 12 日，已经有超过 28.3k 的唯一用户使用了这个户外伴侣 AI 工具。

对于这次如梦似幻的经历，我感到无比感激，我一直在计划写一个迷你系列，分享一些幕后洞察，了解如何将 LLM & RAG 驱动的应用带到生活中。到目前为止，我已经计划涵盖以下三个部分：

+   🦦 第一部分：使用 Celery 和 Slack 监控自动化 Pinecone 每日更新

+   🦦 第二部分：在 Django 中使用 Postman 测试构建 LLM Websocket API

+   🦦 第三部分：使用 Datadog 监控 LLM 应用：合成测试、OpenAI 和 Pinecone 使用跟踪

这篇文章将深入探讨第一部分，使用 Celery Beat 设置计划任务以自动将嵌入更新到 Pinecone 向量数据库。我们还将设置 Slack 更新以方便监控。让我们开始吧！

* * *

## RAG 的承诺：更新和相关的数据

LLM 通常有训练数据的截止日期，当前的 gpt-4-turbo 截止到 2023 年 12 月（到我写作的日期-2024 年 4 月）。使用 RAG 的承诺是我们可以为 LLM 配备更多新鲜和特定领域的数据，以减少幻觉并提高用户体验。因此，问题是：**我们如何保持知识库的新鲜和更新？** 答案是——使用**Celery**和**Celery Beat**来安排定期任务（每日或每周）来嵌入新发布的内容并将它们发送到 Pinecone。

## Celery vs Celery Beat vs Celery Worker

当我的同事第一次听到 celery 时，他完全困惑：“如果它是「celery」，为什么还要加「beet」？两种蔬菜？！！”如果你阅读了[官方定义](https://docs.celeryq.dev/en/v5.3.6/getting-started/introduction.html)，并且你发现自己仍然对哪个是哪个感到困惑，你并不孤单。我有两个类比可能最终能帮助你彻底解开这个困惑。

第一个类比：想象**Celery**是一个**乐团**，而**Celery Beat**是**指挥**，他设定了表演的节奏和节拍，因此“Beat”更多的是指音乐节拍 🎵，与蔬菜甜菜无关。

第二个是我最喜欢的：想象**Celery**是一个**蜂巢**，**Celery Worker**是**蜂工**，而**Celery Beat**是一只勤奋的蜜蜂，负责跟踪日程安排。现在让我们回到原始的定义：

+   **Celery**：一个任务队列，可以用来在线程或机器之间分配任务

+   **Celery Beat**：一个调度器，可以用来安排周期性任务

+   **Celery Worker**：执行任务的工人

![由作者使用 freepik.com (bees), flaticon, 和 Canva 创建的图片](img/8f8c53933fdbd472fcf6245accf72e7d.png)

由作者使用 freepik.com (bees), flaticon, 和 Canva 创建的图片

现在我们对 celery 能帮助我们做什么有了直观的理解，让我们编写一个实际的示例代码，使其更加具体。

* * *

## 每日 Pinecone 更新管道

作为一家媒体公司，我们通常每天都会发布新的文章。因此，我们希望捕捉到新发布的文章，创建嵌入并将这些嵌入存储到 Pinecone 中。

### 步骤 1：捕捉新文章

这相对简单，我们使用`SQL`选择过去 25 小时内添加到我们的`ContentItem`表中的文章。

```py
SELECT
    item_uuid AS id,
    item_source,
    item_title AS title,
    body_content AS content,
    item_url,
    item_image_url,
    item_created_at
FROM content_items
WHERE
    item_created_at >= CURRENT_TIMESTAMP - INTERVAL '25' HOUR
    AND item_type = 'article'
    AND sponsored = 0
    AND syndicated = FALSE
    AND item_uuid IS NOT NULL
    AND item_title IS NOT NULL
    AND LENGTH(body_content) > 100
ORDER BY item_created_at DESC
```

### 步骤 2：获取 -> 嵌入 -> 向 Pinecone 更新

这是主要的脚本，定义了每天的任务以获取新的文章，嵌入它们并更新到 Pinecone。

```py
class UpdatePinecone:
    """
    Daily Task to Fetch, Embed and Upsert Data to Pinecone
    """

    def __init__(self, content_type):
        self.batch_limit = 100
        self.texts = []
        self.metadatas = []
        self.upserted_items = set()
        self.omitted_items = set()
        self.content_type = content_type
        self.text_splitter = self.initialize_text_splitter()

    def initialize_text_splitter(self):
        if self.content_type == 'articles':
            return RecursiveCharacterTextSplitter(
                chunk_size=400,
                chunk_overlap=20,
                length_function=self.tiktoken_len,
                separators=["nn", "n", " ", ""]
            )
        elif self.content_type == 'videos':
            return RecursiveCharacterTextSplitter(
                chunk_size=600,
                chunk_overlap=40,
                length_function=self.tiktoken_len,
                separators=["nn", "n", " ", ""]
            )

    def connect_pinecone(self):
        # Get relevant settings
        openai_api_key = settings.OPENAI_API_KEY
        pinecone_api_key = settings.PINECONE_API_KEY
        index_name = "scout"

        # initialize Pinecone
        pinecone.init(api_key=pinecone_api_key,
                      environment="us-east-1-aws")
        index = pinecone.Index(index_name)

        embed = OpenAIEmbeddings(openai_api_key=openai_api_key, max_retries=2)

        return index, embed

    def tiktoken_len(self, text):
        tokenizer = tiktoken.get_encoding('p50k_base')
        tokens = tokenizer.encode(
            text,
            disallowed_special=()
        )
        return len(tokens)

    def embed_upsert_batch(self, index, embed):
        # Generate unique ids for each text chunk
        ids = [str(uuid4()) for _ in range(len(self.texts))]
        embeds = embed.embed_documents(self.texts)
        try:
            index.upsert(vectors=zip(ids, embeds, self.metadatas))
            self.upserted_items.update(
                metadata['item_url'] for metadata in self.metadatas)
        except Exception as e:
            logger.error(f"Error during upsert: {str(e)}")
            self.omitted_items.update(
                metadata['item_url'] for metadata in self.metadatas)

    def upsert_pinecone(self):
        # 0\. Connect to Pinecone
        index, embed = self.connect_pinecone()

        # 1\. Get Scout relevant item data from db based on content type
        logger.info(f"FETCH {self.content_type.upper()} CONTENT ITEM DATA FOR SCOUT")

        sql_file_path = os.path.join(
            os.path.dirname(os.path.dirname(__file__)),
            'discovery_service', 'sql', f'get_{self.content_type}_for_scout.sql')
        with open(sql_file_path) as sql_file:
            query = sql_file.read()

        df_item = pd.read_sql(query, connection)
        # convert df to dict
        data = df_item.to_dict('records')

        # 2\. Embed and Upsert to Pinecone
        for i, record in enumerate(data):
            metadata = {
                'item_uuid': str(record['id']),
                'item_source': record['item_source'],
                'item_title': record['title'],
                'item_url': record['item_url'],
                'item_image_url': record['item_image_url'],
                'item_created_at': record['item_created_at']
            }

            record_texts = self.text_splitter.split_text(record['content'])
            record_metadatas = [{
                "chunk": j, "text": text, **metadata
            } for j, text in enumerate(record_texts)]

            self.texts.extend(record_texts)
            self.metadatas.extend(record_metadatas)

            # 5a. len(texts) is now at the batch limit, so we'll upsert it, empty the list, and repeat.
            if len(self.texts) >= self.batch_limit:
                self.embed_upsert_batch(index, embed)
                # Reset self.texts and self.metadatas
                self.texts = []
                self.metadatas = []

        # 5b. If there are any remaining items in texts, we'll upsert those as well
        if len(self.texts) > 0:
            self.embed_upsert_batch(index, embed)

        # 6\. Send Slack message with summary
        slack.send_pinecone_upsert_report(self.content_type, self.upserted_items, self.omitted_items)
```

上面的脚本包括 Pinecone 更新通常的组件：

+   我创建了两个集合`upserted_items`和`omitted_items`，以帮助我们跟踪有多少文章成功嵌入和更新，以及有多少失败了。

+   `initialize_text_splitter`：这是一个值得注意的函数。它基于 Langchain 的递归文本分割器，但根据内容类型有不同的参数。原因是文章和视频之间的差异：

+   对于文章：正文本身有段落（`/n/n`分隔符）和句子（`/n`分隔符），通过使用 400 个标记 + 20 个标记重叠，可以形成有意义的块。

+   对于视频：文本数据来自字幕，其中包含许多换行符和字幕，如“(宁静的音乐)”。我们需要使用更大的块来创建有意义的嵌入。（600 个标记 + 40 个标记重叠）。**关于嵌入视频字幕的另一个技巧**：我发现仅使用字幕并没有产生很好的结果。我当前的解决方案是将 item_title、item_subtitle 和字幕合并为视频的内容。这产生了更好的问答结果。

+   `upsert_pinecone`：这是最重要的函数，负责获取和更新数据。

+   获取 Scout 相关项目数据：这是读取我们在步骤 1 中创建的 sql 文件，该文件获取过去 25 小时内发布的文章。

+   直到`5b`，它采用了 James Briggs 的`pinecone-client==2.2.4`的示例代码。

+   对你可能有所帮助的是最后一步——发送带有摘要的 Slack 消息，这将向我们的专用 Slack 频道发布如下消息。

![通过 Celery Beat 更新 Pinecone 的 Slack 摘要](img/532cb7e5a1e1f7ba4abd45fc9d60106e.png)

通过 Celery Beat 更新 Pinecone 的 Slack 摘要

### 第 3 步：Slack 监控

为了发送关于任务摘要的 Slack 消息，你需要一个像下面的单独的 Python 脚本：

```py
import requests
from django.conf import settings
from slack import WebClient

# Use your organization slack url
webhook_url = 'https://hooks.slack.com/services/xxxxxx'

def _send(channel, msg, icon=":partydeploy:"):
    if settings.SEND_SLACK:
        host = socket.gethostname()
        slack_data = {"channel": channel, "username": "discovobot",
                      "text": f"{settings.DEPLOYED_ENV} [{host}]n{msg}",
                      "icon_emoji": icon}

        requests.post(  # noqa: F841
            webhook_url, data=json.dumps(slack_data),
            headers={'Content-Type': 'application/json'}
        )
    else:
        logger.debug(msg)

def send_pinecone_upsert_report(content_type, upserted_items, omitted_items):
    msg = f"🌐  Pinecone Daily Report:n{'-' * 25}n" 
          f"📈  Upserted {len(upserted_items)} unique URLs.n" 
          f"🚫  Omitted {len(omitted_items)} URLs."
    _send("#discovery-data-report", msg)
```

注意，在`_send`函数中，它会检查`DEPLOYED_ENV`是哪个，因为你可能有各种环境，如`prod`、`stage`和`dev`。你可以使用这个来指定情况，例如——只有当管道在生产环境中运行时才发送 Slack 摘要。

### 第 4 步：将任务添加到 tasks.py

我们将第 2 步创建的长 Python 脚本存储在`scripts`文件夹下的`update_pinecone_task.py`中。所以我们只需要导入脚本，并用`@shared_task`或`@app.task`装饰任务。

```py
@app.task(ignore_result=True)
def upsert_content_to_pinecone(content_type: str):
    from scripts.update_pinecone_task import UpdatePinecone
    if 'prod' not in settings.ENV:
        return
    update = UpdatePinecone(content_type=content_type)
    update.upsert_pinecone()
```

注意，我们只想在`prod`环境中运行此操作，因为我们不希望意外地将我们的预发布数据库中的文章嵌入到 Pinecone 数据库中。如果你在 Pinecone 实例中有预发布环境，你也可以尝试在预发布环境中运行管道。

### 第 5 步：将我们的任务添加到 Celery Beat 计划

这是最后一步！在 Django 中，我们有`settings.py`，我们可以将我们的任务添加到 Celery Beat 计划中，并指定所需的运行计划。

```py
CELERY_BEAT_SCHEDULE = {
    "Upsert Articles to Pinecone": {
            "task": "discovery_service.tasks.upsert_content_to_pinecone",
            "args": [],
            "kwargs": {"content_type": "articles"},
            "schedule": crontab(hour=1, minute=0),  # daily at 1am (MTN)
        },
    "Upsert Videos to Pinecone": {
        "task": "discovery_service.tasks.upsert_content_to_pinecone",
        "args": [],
        "kwargs": {"content_type": "videos"},
        "schedule": crontab(hour=2, minute=0, day_of_week=6),  # Every Sunday at 2am (MTN)
}
```

在`settings.py`中配置 Celery Beat 计划。我们使用字典格式定义 Celery Beat 计划。在此配置中，我们指定要执行的任务（`discovery_service.tasks.upsert_content_to_pinecone`），以及任何所需的参数或关键字参数。计划本身使用`crontab(hour=1, minute=0)`设置，以确保文章更新任务在 UTC 时间的凌晨 1 点每天运行。对于视频，因为我们不是每天都会发布新视频，所以我们改为每周运行一次。

要自定义 crontab 计划，你可以在[这里](https://docs.celeryq.dev/en/stable/userguide/periodic-tasks.html#crontab-schedules)找到更多详细信息。

* * *

## 摘要

让我们回顾一下设置 Celery Beat 任务所涉及的流程。关键文件包括`update_pinecone_task.py`和`tasks.py`。前者包含从 Pinecone 获取、嵌入和更新数据的逻辑，而后者定义了一个 Celery 任务`upsert_content_to_pinecone()`，该任务协调此过程。此外，我们利用`settings.py`来配置 Celery Beat 计划，确保我们的文章任务每天运行，视频任务在特定时间每周运行。

我们 Celery 任务的精髓在于`update_pinecone_task.py`。在这里，我们定义了一个名为`UpdatePinecone`的类，它封装了连接到 Pinecone、获取数据、嵌入数据和执行 upsert 的逻辑。此外，我们还集成了错误处理和报告机制，例如发送 Slack 消息，以确保任务的健壮性和执行的可视性。

今天就到这里。我希望这篇帖子对你有所帮助，如果你正在构建 LLM RAG 应用，可以保持你的知识库更新。如果你有任何问题，欢迎[联系我](https://www.linkedin.com/in/pamewen/)或在此处留言。记住，如果你在考虑使用 Django 为 LLM 构建 WebSocket API，一定要回来查看本系列的生产化 LLM 第二部分！

PS：我最近开始了一个[通讯录](https://open.substack.com/pub/asyncwind/p/async-wind-chronicles-1-in-remembrance?r=9eehf&utm_campaign=post&utm_medium=web)，用来分享更多个人/技术性不那么强的内容，这些内容吸引了我的兴趣。如果你喜欢偶尔收到我的电子邮件，欢迎免费注册！（没有压力，只有当你愿意的时候~）我的可爱的岳母在阅读了第一期后就开始订阅了，所以你将加入一群优秀的人！😁
