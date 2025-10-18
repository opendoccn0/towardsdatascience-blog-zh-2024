# AI 驱动的客户支持应用：使用 PGVector 进行语义搜索，Llama2 与 RAG 系统结合使用，以及…

> 原文：[`towardsdatascience.com/ai-powered-customer-support-app-semantic-search-with-pgvector-llama2-with-an-rag-system-and-fc1eef1738d8`](https://towardsdatascience.com/ai-powered-customer-support-app-semantic-search-with-pgvector-llama2-with-an-rag-system-and-fc1eef1738d8)

### 在全球市场中提升沟通：利用 PGVector 进行多语言语义搜索，Llama2 驱动的 RAG 系统，以及最先进的翻译模型来优化多语言客户互动

*本文与 Rafael Guedes 共同撰写。*

## 引言

随着组织的不断发展，有一件事是始终不变的：对客户满意度的追求。提升客户体验是构建可持续和成功业务的最关键方面之一。AI 在公司工作流程中的集成将彻底改变这一领域。它将实现个性化客户服务，使企业能够满足、预见并超越客户的期望。早期采用 AI 进行客户服务的企业将获得显著的竞争优势。

想象一下，当你正在亚马逊浏览一款特定的产品。到达产品详细页面后，你面临着一个关键任务：决定它是否符合你的需求。为此，你开始筛选成千上万由不同语言撰写的客户评价——这是一项繁琐、具有挑战性和耗时的工作。但是，想象一下，如果你能访问一个能够用你的语言回答你问题的聊天机器人。它会使用从其他客户反馈中得出的见解。这可以显著简化每个人的决策过程。

在本文中，我们详细解释了像 mBART 这样的多语言翻译模型是如何工作的，以及其在 Python 中的实现。我们还展示了如何将预训练的多语言模型适应以在文本序列中进行语言检测。最后，我们创建了一个由多语言语义搜索、RAG 系统和翻译模型驱动的聊天机器人，根据其他客户的商品评价以客户的语言回答他们。

![图 1：多语言聊天机器人（由作者使用 DALL-E 制作）](img/b592cf0ea16f941d8a6e75f1a7669421.png)

图 1：多语言聊天机器人（由作者使用 DALL-E 制作）

如往常一样，代码可在我们的[GitHub](https://github.com/zaai-ai/large-language-models)上找到。

## mBART：一个多语言翻译模型

mBART [1] 是 BART [2] 的扩展，它由一个多语言序列到序列去噪自动编码器组成。其 Transformer 架构包含 12 个编码器和解码器层，以及一个额外的归一化层。该模型具有 1024 个单位的维度和 16 个注意力头，总共有约 6800 万个参数。

由于其训练过程分为两步，**预训练**和**微调**，机器翻译是通过 mBART 实现的：

+   **预训练**步骤的输入是一个通过噪声函数修改的单语文档，该函数删除了 35%的单词，并对句子进行了排列，以使模型学习如何恢复原始文本。

+   由于其双向编码器可以正向和反向读取文档以进行适当的解释，该模型可以重建原始文本。

+   之后，文档被编码成一个嵌入向量，该向量被传递到解码器中，通过预测序列中的下一个词来重建原始文本。

+   此步骤并非特定于机器翻译，这使得 mBART 可用于其他 NLP 任务，如摘要。

![图 2：mBART 的训练过程，其中模型学习如何去噪损坏的文本（图片由作者提供）](img/b9271730cf0dff2da9059bc8b1c2511c.png)

图 2：mBART 的训练过程，其中模型学习如何去噪损坏的文本（图片由作者提供）

+   **微调**步骤是使 mBART 在机器翻译中专业化的关键。这一步骤包括将源语言输入到编码器中，并解码目标语言。模型权重被更新以最小化预测翻译与实际翻译之间的差异。

![图 3：mBART 在机器翻译上的微调（图片由作者提供）](img/a39a9d9d7d295c62488c8a9f5d6159a8.png)

图 3：mBART 在机器翻译上的微调（图片由作者提供）

作者还注意到，在预训练过程中，该模型学习到了一些类型的语言结构，这些结构并非语言特定，这表明初始化部分是语言通用的。

如果其他语言在单语预训练集中，这种现象允许语言之间的知识迁移。例如，如果一个模型在韩英翻译上进行微调，那么该模型将能够翻译意英，而无需进一步训练（只要意语存在于预训练数据集中）。

## mBART 的实际应用

当使用 HuggingFace（HF）时，mBART 的设置只需几行代码。

我们首先从 transformers 中导入和加载模型和分词器。

之后，我们只需做以下几步：

+   使用`tokenizer.src_lang`定义源语言

+   对源文档进行编码

+   通过设置参数`forced_bos_token_id`将编码的文档翻译为目标语言

+   （语言缩写可在此处查看[here](https://huggingface.co/facebook/mbart-large-50)）。

在下面的代码中，我们执行了两个文档的翻译：

1.  葡萄牙语到英语

1.  德语到法语

```py
from transformers import MBartForConditionalGeneration, MBart50TokenizerFast

model = MBartForConditionalGeneration.from_pretrained("facebook/mbart-large-50-many-to-many-mmt")
tokenizer = MBart50TokenizerFast.from_pretrained("facebook/mbart-large-50-many-to-many-mmt", use_fast=False)

doc_pt = "Este passo não é específico para tradução de máquina"
doc_de = "Dieser Schritt ist nicht spezifisch für die maschinelle Übersetzung"

# translate Portuguese to English
tokenizer.src_lang = "pt_XX"
encoded = tokenizer(doc_pt, return_tensors="pt")
generated_tokens = model.generate(**encoded, forced_bos_token_id=tokenizer.lang_code_to_id["en_XX"])
print(f"Translation PT-EN: {tokenizer.batch_decode(generated_tokens, skip_special_tokens=True)}")

## *Translation PT-EN: ['This step is not specific to machine translation.']*

# translate German to French
tokenizer.src_lang = "de_DE"
encoded = tokenizer(article_de, return_tensors="pt")
generated_tokens = model.generate(**encoded, forced_bos_token_id=tokenizer.lang_code_to_id["fr_XX"])
print(f"Translation DE-FR: {tokenizer.batch_decode(generated_tokens, skip_special_tokens=True)}")

## *Translation DE-FR: ['Cette étape n'est pas spécifique pour la machine translation']*
```

## 用于语言检测的 XLM-RoBERTa 微调版本

mBART 要求用户识别源语言和目标语言，因此，本节涵盖了 XLM-RoBERTa 及其用于语言检测的微调版本的说明。

XLM-RoBERTa 是一个基于 transformer 的多语言掩码语言模型，在 100 种语言的单一语言文档上训练。它是 XLM-100 [4]的改进版本，由于训练数据的显著增加以及使用语言无关的标记化模型 Sentence Piece [5]，它带来了比语言特定标记化器更高效和简单的优势。

该模型有 12 层，768 个隐藏状态，前馈层中有 3072 个单元，12 个注意力头，以及 2.7 亿个参数。它可以用于机器翻译、命名实体识别和跨语言问答等任务。

其训练过程类似于 mBART，作者们也掩盖了输入文档中的标记，并让模型学习如何预测这些标记。唯一的区别是作者们没有使用句子排列。

![图 4：XLM-RoBERTa 在两种不同语言（英语和葡萄牙语）中的训练过程（图片由作者提供）](img/a5502d51cebb2b21416feff413883728.png)

图 4：XLM-RoBERTa 在两种不同语言（英语和葡萄牙语）中的训练过程（图片由作者提供）

XLM-RoBERTa 还可以通过在架构顶部添加分类头来微调其他任务，例如语言检测。该模型接收一个文本序列作为输入，并根据训练的语言对其进行分类。HF 中的`papluca/xlm-roberta-base-language-detection`模型是一个这样的例子，该模型被训练来分类 20 种不同的语言。

![图 5：XLM-RoBERTa 在顶部添加分类头以检测文本序列的语言（图片由作者制作）](img/d395a88d2f135e08d092dd9e5e8bd1b2.png)

图 5：XLM-RoBERTa 在顶部添加分类头以检测文本序列的语言（图片由作者制作）。

## XLM-RoBERTa 语言检测的实际应用

如前所述，XLM-RoBERTa 语言检测在 HF 中通过训练模型`papluca/xlm-roberta-base-language-detection`可用。

要使用它，我们只需从`transformers`导入`pipeline`并将其定义为用于*‘text-classification’*的相应模型。

然后，我们只需传递一个文档列表，模型就会返回每个文档的语言以及一个衡量预测确定性的分数。

```py
from transformers import pipeline

model = pipeline("text-classification", model="papluca/xlm-roberta-base-language-detection")
texts = [
 "Este passo não é específico para tradução de máquina",
 "Dieser Schritt ist nicht spezifisch für die maschinelle Übersetzung",
 "This step is not specific to machine translation.",
 "Cette étape n'est pas spécifique pour la machine translation"
]
model(texts)
#[{'label': 'pt', 'score': 0.9957656860351562},
# {'label': 'de', 'score': 0.9934625625610352},
# {'label': 'en', 'score': 0.9935802221298218},
# {'label': 'fr', 'score': 0.9938964247703552}]
```

## 多语言聊天机器人以支持客户购买

在本节中，我们将向您展示如何结合多语言语义搜索、RAG 系统和翻译模型，以澄清客户在基于客户评论购买产品时的疑虑。

首先，我们将设置我们的 PGvector 数据库以支持多语言语义搜索（我们已在本文中解释了其工作原理和设置方法[文章](https://medium.com/towards-data-science/the-power-of-retrieval-augmented-generation-a-comparison-between-base-and-rag-llms-with-llama2-368865762c0d)）。尽管如此，为了回顾，我们需要 docker 和以下 docker-compose.yaml 文件：

```py
version: '3.8'
services:
  postgres:
    container_name: container-pg
    image: ankane/pgvector
    hostname: localhost
    ports:
      - "5432:5432"
    env_file:
      - ./src/env/postgres.env
    volumes:
      - postgres-data:/var/lib/postgresql/data
    restart: unless-stopped
    networks:
      - zaai_network

volumes:
  postgres-data:

networks:
  zaai_network:
```

你还需要在`src/env/`下创建一个`.env`文件，内容如下：

```py
POSTGRES_DB=postgres
POSTGRES_USER=admin
POSTGRES_PASSWORD=root
```

之后，只需运行命令`docker-compose up -d`，PGVector 数据库就准备好了。

为了填充数据库，我们将使用来自亚马逊（许可证 CC0：公共领域）的包含多个产品客户评论的数据集，但我们将只使用前 10 个产品以加快实验速度。

1.  我们使用我们的 Encoder 类，该类使用来自 HF 的多语言模型`"sentence-transformers/multi-qa-mpnet-base-dot-v1"`。

1.  VectorDatabase 类将使用编码器将文档转换为嵌入并使用 LangChain 存储在 PGVector 中。

1.  我们创建了一个新的列`full_review`，它将标题和客户的评论连接起来，以丰富我们的评论。

1.  然后，我们遍历 10 个不同的产品 ID，将它们转换为***文档***（LangChain 期望的格式），并存储在 PGVector 中。

```py
from encoder.encoder import Encoder
from retriever.vector_db import VectorDatabase
from langchain.docstore.document import Document
import pandas as pd

encoder = Encoder()
vectordb = VectorDatabase(encoder.encoder)
df = pd.read_csv('data/data.csv')
# create new column that concatenates title and review
df['full_review'] = df[['reviews.title', 'reviews.text']].apply(
    lambda row: ". ".join(row.values.astype(str)), axis=1
)
for product_id in df['asins'].unique()[:10]:
    # create documents to store in Postgres
    docs = [
        Document(page_content=item)
        for item in df[df['asins'] == product_id]["full_review"].tolist()
    ]
    passages = vectordb.create_passages_from_documents(docs)
    vectordb.store_passages_db(passages, product_id
```

1.  在存储每个产品的评论时，我们将产品 ID 作为键（`collection_name`），这样当我们的聊天机器人寻找有关产品的上下文时，它就知道哪些信息与每个产品相关，并检索正确的信息。

```py
def store_passages_db(self, passages: list, id: str) -> None:
        """
        Store passages in vector database in embedding format
        Args:
            passages (list): list of passages
            id (str): id to identify the use case
        """
        PGVector.from_documents(
            embedding=self.encoder,
            documents=passages,
            collection_name=id,
            connection_string=self.conn_str,
            pre_delete_collection=True,
        )
```

在我们的向量数据库填充后，我们现在可以创建一个 Streamlit 应用程序来询问有关产品的问题。

我们首先导入库并初始化我们的类：

```py
# import libraries
import streamlit as st
from encoder.encoder import Encoder
from retriever.vector_db import VectorDatabase
from generator.generator import Generator
from translator.translator import Translator
from classifier.language_classifier import LanguageDetector

# init classes
generator = Generator()
encoder = Encoder()
vectordb = VectorDatabase(encoder.encoder)
translator = Translator()
lang_classifier = LanguageDetector()
```

然后，我们创建我们的应用程序，以渲染与 chatGPT 类似的布局，包含用户和系统的消息。

```py
# create the app
st.title("Welcome")

# create the message history state
if "messages" not in st.session_state:
    st.session_state.messages = []

# render older messages
for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])

# render the chat input
prompt = st.chat_input("Enter your message...")

if prompt:
    st.session_state.messages.append({"role": "user", "content": prompt})

    # render the user's new message
    with st.chat_message("user"):
        st.markdown(prompt)
```

当用户插入他们的消息（`prompt`）时，我们执行以下步骤：

1.  由于我们没有可以检索产品 ID 的着陆页，用户需要插入以下类型的消息：`Product_id|Query`。使用这种格式，我们可以使用字符`|`分割字符串，并获取产品 ID 和问题。

1.  然后，我们使用 XLM-RoBERTa 检测客户语言。

1.  我们检索与用户问题最相似的 4 个文档，由于我们使用的是多语言语义搜索，所以我们不需要将问题翻译成英文。

1.  从检索到的文档中，我们检测出哪些不是英文的，并将它们翻译成通过 RAG 系统（有关更多详情，请参阅我们关于 RAG 系统的[文章](https://towardsdatascience.com/the-power-of-retrieval-augmented-generation-a-comparison-between-base-and-rag-llms-with-llama2-368865762c0d)）。

1.  在发送带有上下文的查询之前，我们将其翻译成英文，以便 LLM 接收所有信息。

1.  最后，我们生成答案并将其翻译成客户的语言。

```py
# render the assistant's response
    with st.chat_message("assistant"):

# get the product id and the customer question
        ID = prompt.split('|')[0]
        QUERY = prompt.split('|')[1]

    # detect customer language to reply back in same language 
        user_detected_language = lang_classifier.detect_language(QUERY)

    # retrieve context about the product
        context = vectordb.retrieve_most_similar_document(QUERY, k=4, id=ID)

    # convert all context into english for our LLM
        english_context = []
        for doc in context:
            detected_language = lang_classifier.detect_language(doc)
            if detected_language != 'en_XX':
                doc = translator.translate(doc, detected_language, 'en_XX')
            english_context.append(doc)
        context = 'n'.join(english_context)
    # translate customer query to english
    if user_detected_language != 'en_XX':
            QUERY = translator.translate(QUERY, user_detected_language, 'en_XX')

    # generate anwser with our LLM based on customer query and context 
        answer = generator.get_answer(context, QUERY)
    # if the customer language is not english, then translate it
        if user_detected_language != 'en_XX':
            answer = translator.translate(answer, 'en_XX', user_detected_language)
        # show answer to customer
    st.markdown(answer)
    # add the full response to the message history
    st.session_state.messages.append({"role": "assistant", "content": answer})
```

在图 6 中，你可以看到我们 Streamlit 应用程序的最终结果。我们用法语询问了*“人们喜欢产品* `B00QJDU3KY` *的哪些方面？”*和*“人们不喜欢产品* `B00QJDU3KY` *的哪些方面？”*。尽管评论是用不同的语言写的，但我们的聊天机器人正确地用法语回答了这两个问题。

![图 6：关于产品 B00QJDU3KY 的聊天机器人法语对话（图片由作者提供）](img/8d2679c8713dafeaee6052c9a65da0af.png)

图 6：关于产品 B00QJDU3KY 的法语聊天机器人对话（图片由作者提供）

如果您在 Github 上访问我们的代码，您可以通过克隆我们的仓库、添加数据、环境文件和 Llama 模型（详情请查看 ReadMe）来设置一切。然后，运行命令 `docker-compose up --build`。之后，只需打开您的浏览器并输入此链接 ([`localhost:8501/`](http://localhost:8501/))。

## 结论

客户支持将在 2024 年经历重大变化；这是我们对该年的预测之一。我们预计，像文章中提出的那种解决方案将被领先的面向客户的品牌实施。这将改变客户在与他们喜爱的品牌互动时期望的标准。这种转变可能会产生连锁反应，鼓励中型和较小的品牌采用这些新的 AI 技术。

在这篇文章中，我们结合了之前文章中探索的几种 LLM 技术，例如多语言语义搜索和带有翻译模型的 RAG 系统，以创建一个多语言聊天机器人。我们展示了如何为这种用例构建一个类似于 chatGPT 的应用程序布局。我们测试了多种语言组合，尽管在法语-英语的情况下表现良好，但我们注意到 mBART 在某些语言组合中失败了。它无法像作者承诺的那样将英语翻译成葡萄牙语。

然而，只需将 mBART 替换为不同的翻译模型，就可以将本文中共享的用例应用于更多语言组合。例如，您可以测试 Meta 发布的这款 [新模型](https://huggingface.co/facebook/seamless-m4t-v2-large)，该模型可以在 96 种不同的语言中进行机器翻译。

保持联系：[LinkedIn](https://www.linkedin.com/in/luisbrasroque/)，[X/Twitter](https://x.com/luisbrasroque)，[Medium](https://medium.com/@luisroque)。

## 参考文献

[1] Yinhan Liu, Jiatao Gu, Naman Goyal, Xian Li, Sergey Edunov, Marjan Ghazvininejad, Mike Lewis, Luke Zettlemoyer. 用于神经机器翻译的多语言去噪预训练。arXiv:2001.08210, 2020

[2] Mike Lewis, Yinhan Liu, Naman Goyal, Marjan Ghazvininejad, Abdelrahman Mohamed, Omer Levy, Ves Stoyanov, Luke Zettlemoyer. BART：用于自然语言生成、翻译和理解的去噪序列到序列预训练。arXiv:1910.13461, 2019

[3] Alexis Conneau, Kartikay Khandelwal, Naman Goyal, Vishrav Chaudhary, Guillaume Wenzek, Francisco Guzmán, Edouard Grave, Myle Ott, Luke Zettlemoyer, Veselin Stoyanov. 大规模无监督跨语言表示学习。arXiv:1911.02116, 2020

[4] Guillaume Lample, Alexis Conneau. 跨语言语言模型预训练。arXiv:1901.07291, 2019

[5] Taku Kudo, John Richardson. SentencePiece：一种简单且与语言无关的子词标记器和去标记器，用于神经文本处理。arXiv:1808.06226, 2018
