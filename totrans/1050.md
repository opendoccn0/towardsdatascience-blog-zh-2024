# 使用 Ollama 进行结构化 LLM 输出

> 原文：[`towardsdatascience.com/structured-llm-output-using-ollama-73422889c7ad`](https://towardsdatascience.com/structured-llm-output-using-ollama-73422889c7ad)

在版本 0.5 中，Ollama 对其 LLM API 进行了重大增强。通过引入结构化输出，Ollama 现在使得将模型的输出约束到由 JSON 模式定义的特定格式成为可能。在底层，大多数系统使用 Pydantic 的功能来实现这一点。

![作者（Dalle-3）的图片](img/9ac95b944b4e1578f3355945d51e0ebe.png)

作者（Dalle-3）的图片

结构化输出解决了许多开发者在系统或流程从 LLM 获取输出以进行进一步处理时面临的一个棘手问题。对于该系统“知道”其输入的内容以准确处理并每次都产生可重复的结果来说，这是非常重要的。

同样，你希望在每次向用户展示模型输出时都使用相同的格式，以避免混淆和错误

到目前为止，确保大多数模型输出格式的一致性一直是一个头疼的问题，但 Ollama 的新功能使得这样做变得相当容易，正如我在我的示例代码片段中所希望展示的那样。

在此之前，你需要安装 Ollama 的最新版本。这不是一个关于 Ollama 或如何运行它的教程。如果你想了解这些信息，请点击下面的文章，我将详细介绍所有这些内容。

> [**Ollama 入门 – 第一部分**](https://levelup.gitconnected.com/introduction-to-ollama-part-1-1156f9563b8d)

话虽如此，Ollama 可以在 Windows、Linux 和 macOS 上运行，你可以在 Windows 或 macOS 上通过导航到[`ollama.com/`](https://ollama.com/)并点击屏幕上出现的大的黑色下载按钮来安装最新版本。我将使用 Linux 系统，为此，你可以通过运行以下命令来安装，

```py
$ curl -fsSL https://ollama.com/install.sh | sh
```

下载完成后，运行安装程序。接下来，我们需要设置我们的开发环境。

### 设置我们的开发环境

在编码之前，我总是创建一个单独的 Python 开发环境，这样我就可以安装任何需要的软件。现在，我在这个环境中所做的任何操作都是隔离的，不会影响我的其他项目。

我使用 Miniconda 来做这件事，但你可以使用你了解的任何方法，只要它最适合你。

如果你想要走 Miniconda 路线并且还没有安装它，你必须首先安装 Miniconda。使用此链接获取它，

> [**Miniconda – Anaconda 文档**](https://docs.anaconda.com/miniconda)

**1/ 创建我们的新开发环境并安装所需的库**

```py
(base) $ conda create -n ollama_test python=3.12 -y
(base) $ conda activate ollama_test
(ollama_test) $ pip install ollama --upgrade
(ollama_test) $ pip install pydantic bs4
# Check the installed version is >= 0.5
(ollama_test) $ ollama --version
ollama version is 0.5.1
(ollama_test) $
```

**2/ 决定使用 Ollama 的哪个模型**

Ollama 可以访问数百个开源模型。选择你想要使用的一个或多个模型，并从 Ollama 中拉取它们。Meta 最近发布了他们最新的 llama 模型（版本 3.3），所以我将使用它。此外，由于我将尝试一个基于图像的任务，我将使用 Meta 的 Lama3.2 视觉模型。

```py
(ollama_test) $ ollama pull llama3.2-vision
(ollama_test) $ ollama pull llama3.3
```

我通常在我的 Jupyter 笔记本中编写示例代码。然而，由于与第三方库不兼容，目前尝试使用 Ollama 运行 Jupyter 的最新版本时存在问题。

Jupyter 期望存在这个库的某个版本，而 Ollama 期望存在这个库的另一个版本。

因此，这次我仅仅将我的代码保存到一个 Python 文件中，并在命令行上用 Python 运行它。

**示例代码 1 - 图像解释**

对于这个例子，我要求模型识别 PNG 图像中的不同动物类型。这里是那张图片。

![图片拼贴由作者制作（单个动物图片来自 pexels.com）](img/eeeb2298bca58150cbc8e1cd28838c9a.png)

图片拼贴由作者制作（单个动物图片来自 pexels.com）

这里是代码。它注释很多，而且很短，所以我就不详细解释它所做的事情了。

```py
from ollama import chat
from pydantic import BaseModel

# Define a Pydantic model for representing a single animal with its type.
class Animal(BaseModel):
    animal: str

# Define a Pydantic model for representing a list of animals.
# This model contains a list of Animal objects.
class AnimalList(BaseModel):
    animals: list[Animal]

# Function to analyze an image and identify all animals present in it.
# Uses the Ollama `chat` function to interact with a vision-based model (`llama3.2-vision`).
# Returns the results as an AnimalList object.
def analyze_animals_in_image(image_path: str) -> AnimalList:
    # Call the `chat` function with the specified model, format, and parameters.
    response = chat(
        model='llama3.2-vision',
        format=AnimalList.model_json_schema(),
        messages=[
            {
                'role': 'user',
                'content': '''Analyze this image and identify all animals present. For each animal, provide:
                - The type of animal
                Return information for ALL animal types visible in the image.''',
                'images': [image_path],
            },
        ],
        options={'temperature': 0}  # Ensure deterministic output by setting temperature to 0
    )
    # Validate and parse the response JSON into an AnimalList object.
    animals_data = AnimalList.model_validate_json(response.message.content)
    return animals_data

# Main block to execute the script.
if __name__ == "__main__":
    # Path to the image to be analyzed.
    image_path = "D:/photos/2024/animals.png"

    # Print an initial message before starting the analysis.
    print("nAnalyzing image for animals...")

    # Call the function to analyze the image and get the results.
    animals_result = analyze_animals_in_image(image_path)

    # Print the analysis results.
    print("Animal Analysis Results:")
    print(f"Found {len(animals_result.animals)} animals in the image:")

    # Loop through the list of animals and print details for each one.
    for i, animal in enumerate(animals_result.animals, 1):
        print(f"Animal #{i}:")
        print(animal.model_dump_json)
```

这产生了以下输出。

```py
Analyzing image for animals...
Animal Analysis Results:
Found 5 animals in the image:]
Animal #1:
<bound method BaseModel.model_dump_json of Animal(animal='Walrus')>
Animal #2:
<bound method BaseModel.model_dump_json of Animal(animal='Elephant Seal')>
Animal #3:
<bound method BaseModel.model_dump_json of Animal(animal='Zebra')>
Animal #4:
<bound method BaseModel.model_dump_json of Animal(animal='Elephants')>
Animal #5:
<bound method BaseModel.model_dump_json of Animal(animal='Kittens')>
```

这并不算太糟糕。模型可能对左上角的图片感到困惑。我不确定它是一只海象还是海豹。我认为是前者。

**示例代码 2 - 文本摘要**

如果你有一大堆不同的文本想要摘要，但又希望摘要具有相同的结构，这很有用。在这个例子中，我们将处理一些著名科学家的维基百科条目，并以高度组织化的方式检索他们的一些关键事实。

在我们的总结中，我们希望为每位科学家输出以下结构，

**科学家姓名、出生时间和地点、他们主要的成就、他们获得诺贝尔奖的年份、他们去世的时间和地点**

这里是代码。

```py
from pydantic import BaseModel
import requests
from bs4 import BeautifulSoup
from ollama import chat
from typing import List
import json  # For parsing JSON content from the response

# List of Wikipedia URLs
urls = [
    "https://en.wikipedia.org/wiki/Albert_Einstein",
    "https://en.wikipedia.org/wiki/Richard_Feynman",
    "https://en.wikipedia.org/wiki/James_Clerk_Maxwell",
    "https://en.wikipedia.org/wiki/Alan_Guth"
]

# Scientist names extracted from URLs for validation
specified_scientists = ["Albert Einstein", "Richard Feynman", "James Clerk Maxwell", "Alan Guth"]

# Function to scrape Wikipedia content
def get_article_content(url):
    try:
        print(f"Scraping URL: {url}")  # Debug print
        response = requests.get(url)
        soup = BeautifulSoup(response.content, "html.parser")
        article = soup.find("div", class_="mw-body-content")
        if article:
            content = "n".join(p.text for p in article.find_all("p"))
            print(f"Successfully scraped content from: {url}")  # Debug print
            return content
        else:
            print(f"No content found in: {url}")  # Debug print
            return ""
    except requests.exceptions.RequestException as e:
        print(f"Error scraping {url}: {e}")
        return ""

# Fetch content from each URL
print("Fetching content from all URLs...")  # Debug print
contents = [get_article_content(url) for url in urls]
print("Finished fetching content from all URLs.")  # Debug print

# Prompt for the summarization task
summarization_prompt = '''
    You will be provided with content from an article about a famous scientist.
    Your goal will be to summarize the article following the schema provided.
    Focus only on the specified scientist in the article.
    Here is a description of the parameters:
    - name: The name of the Scientist
    - born: When and where the scientist was born
    - fame: A summary of what their main claim to fame is
    - prize: The year they won the Nobel Prize
    - death: When and where they died
'''

# Pydantic model classes
class ArticleSummary(BaseModel):
    name: str
    born: str
    fame: str
    prize: int
    death: str

class ArticleSummaryList(BaseModel):
    articles: List[ArticleSummary]

# Function to summarize an article
def get_article_summary(text: str):
    try:
        print("Sending content to chat model for summarization...")  # Debug print
        completion = chat(
            model='llama3.3',
            messages=[
                {"role": "system", "content": summarization_prompt},
                {"role": "user", "content": text}
            ],
            format=ArticleSummaryList.model_json_schema(),
        )
        print("Chat model returned a response.")  # Debug print

        # Parse and validate the JSON response
        articles = ArticleSummaryList.model_validate_json(completion.message.content)
        print("Successfully validated and parsed articles.")  # Debug print
        return articles
    except Exception as e:
        print(f"Error during summarization: {e}")
        return None

# Function to format and filter summaries
def format_summary(summary: ArticleSummaryList):
    formatted = []
    for article in summary.articles:  # Accessing the 'articles' attribute directly
        # Filter out scientists not in the specified list
        if article.name in specified_scientists:
            formatted.append(
                f"The name of the Scientist: {article.name}n"
                f"When and where they were born: {article.born}n"
                f"Their main claim to fame: {article.fame}n"
                f"The year they won the Nobel Prize: {article.prize}n"
                f"When and where they died: {article.death}n"
            )
    print("Finished formatting summary.")  # Debug print
    return "n".join(formatted)

# Main function to process all articles
def main():
    summaries = []
    for i, content in enumerate(contents):
        print(f"Processing content {i+1}/{len(contents)}...")  # Debug print
        if content.strip():  # Skip empty articles
            summary = get_article_summary(content)
            if summary:
                formatted_summary = format_summary(summary)
                if formatted_summary:  # Only add if not empty after filtering
                    summaries.append(formatted_summary)

    # Print all formatted summaries
    print("Final Summaries:")
    print("nn".join(summaries))

if __name__ == '__main__':
     main()
```

这里是最终输出。它完全运行大约需要 5 分钟，我的系统配置相当高，所以请小心。此外，响应的质量高度依赖于你使用的 LLM 的质量。我尝试了 Llama3.2，输出质量明显低于使用 3.3 版本时的输出。

```py
(ollama_test) C:Usersthomaollama-test>python tomtest.py
Fetching content from all URLs...
Scraping URL: https://en.wikipedia.org/wiki/Albert_Einstein
Successfully scraped content from: https://en.wikipedia.org/wiki/Albert_Einstein
Scraping URL: https://en.wikipedia.org/wiki/Richard_Feynman
Successfully scraped content from: https://en.wikipedia.org/wiki/Richard_Feynman
Scraping URL: https://en.wikipedia.org/wiki/James_Clerk_Maxwell
Successfully scraped content from: https://en.wikipedia.org/wiki/James_Clerk_Maxwell
Scraping URL: https://en.wikipedia.org/wiki/Alan_Guth
Successfully scraped content from: https://en.wikipedia.org/wiki/Alan_Guth
Finished fetching content from all URLs.
Processing content 1/4...
Sending content to chat model for summarization...
Chat model returned a response.
Successfully validated and parsed articles.
Finished formatting summary.
Processing content 2/4...
Sending content to chat model for summarization...
Chat model returned a response.
Successfully validated and parsed articles.
Finished formatting summary.
Processing content 3/4...
Sending content to chat model for summarization...
Chat model returned a response.
Successfully validated and parsed articles.
Finished formatting summary.
Processing content 4/4...
Sending content to chat model for summarization...
Chat model returned a response.
Successfully validated and parsed articles.
Finished formatting summary.
Final Summaries:
The name of the Scientist: Albert Einstein
When and where they were born: 14 March 1879
Their main claim to fame: Einstein became one of the most famous scientific celebrities after the confirmation of his general theory of relativity in 1919.
The year they won the Nobel Prize: 1921
When and where they died: 18 April 1955

The name of the Scientist: Richard Feynman
When and where they were born: May 11, 1918
Their main claim to fame: Physicist and mathematician
The year they won the Nobel Prize: 1965
When and where they died: February 15, 1988

The name of the Scientist: James Clerk Maxwell
When and where they were born: 13 June 1831
Their main claim to fame: Scottish physicist and mathematician
The year they won the Nobel Prize: 0
When and where they died: 5 November 1879

The name of the Scientist: Alan Guth
When and where they were born:
Their main claim to fame: theoretical physics
The year they won the Nobel Prize: 2014
When and where they died:
```

注意，艾伦·古斯仍然健在；因此，关于他的去世时间和地点的部分是空的。詹姆斯·克拉克·麦克斯韦在他生前没有获得诺贝尔奖，因为他们当时并不存在。此外，请注意，模型无法提取任何科学家的去世地点，尽管这些信息包含在维基百科摘录中。

### 摘要

在这篇文章中，我提供了代码，并展示了使用 Ollama 的结构化输出的两个关键功能。第一个示例展示了结构化输出在图像处理中的应用，而第二个示例则专注于文本摘要。

从 LLMs 中指定结构化输出是 Ollama 的一大步，并且有众多应用。通过以可预测的 JSON 格式组织信息，结构化输出提高了清晰度，并使 LLMs 的响应更加一致，减少了歧义。这种结构化方法使得无缝集成到下游应用（如 API、数据库或可视化工具）成为可能，无需进行大量预处理，同时简化了数据解析和自动化。

与预定义规则的验证变得更容易，最小化错误并确保符合预期的标准。最终，结构化输出将 LLMs 转化为适用于各种实际用例的高度实用工具。

> _ 现在就到这里吧。希望你觉得这篇文章有用。如果你觉得有用，请访问我的个人资料页面[这里](https://medium.com/@thomas_reid)。从那里，你可以看到我其他发表的故事，并订阅以获取我发布新内容的通知。_
> 
> *我知道现在经济困难，钱包紧张，但如果这篇文章对你真的有帮助，请考虑[买我一杯小酒](https://ko-fi.com/taupirho)。*

如果你喜欢这个内容，我认为你也会对以下这些文章感兴趣。

> [**介绍新的 Anthropic 令牌计数 API**](https://towardsdatascience.com/introducing-the-new-anthropic-token-counting-api-5afd58bad5ff)
> 
> [**Polars……但更快！**](https://levelup.gitconnected.com/polars-but-even-faster-f11819045cc7)
