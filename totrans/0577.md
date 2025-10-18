# 如何从任何文档生成用于 LLM 微调的指令数据集

> 原文：[`towardsdatascience.com/how-to-generate-instruction-datasets-from-any-documents-for-llm-fine-tuning-abb319a05d91`](https://towardsdatascience.com/how-to-generate-instruction-datasets-from-any-documents-for-llm-fine-tuning-abb319a05d91)

大型语言模型（LLMs）是强大且通用的工具，但它们通常缺乏特定领域的知识，这些知识通常存储在企业仓库中。

使用您自己的数据微调自定义 LLM 可以弥合这一差距，数据准备是这一过程中的第一步。这也是一个关键步骤，可以显著影响您微调模型的性能。

然而，手动创建数据集可能既昂贵又耗时。另一种方法是利用 LLM 生成合成数据集，通常使用高性能模型如 GPT-4，这可能会非常昂贵。

在这篇文章中，我旨在向您介绍一种自动化从各种文档创建指令数据集的成本效益替代方案。此解决方案涉及使用一个轻量级的开源库，称为 Bonito。

![由作者使用由 DALL.E 3 驱动的 Bing 聊天生成的图像](img/c884a6f7aedbaff8b8f5ebd78280cff5.png)

由作者使用由 DALL.E 3 驱动的 Bing 聊天生成的图像

* * *

## 开始使用 Bonito，开源解决方案

### 理解指令

在我们深入探讨 bonito 库及其工作原理之前，我们首先需要了解什么是指令。

指令是提供给 LLM（如 Llama、GPT-4 等）的文本或提示，它指导模型生成特定类型的答案。通过指令，人们可以引导讨论，确保模型的回复相关、有帮助，并符合用户的需求。创建清晰精确的指令对于实现预期结果至关重要。

### 介绍 Bonito，一个用于条件任务生成的开源模型

Bonito 是一个为条件任务生成设计的开源模型。它可以用来创建合成指令微调数据集，以适应大型语言模型到用户的专用、私有数据。

![Bonito 工作流程。来源：学习生成用于零样本任务适应的指令微调数据集](img/6bddf5cb9ded10ca1e7da4dca7085627.png)

优秀的流程工作。来源：[学习生成用于零样本任务适应的指令微调数据集](https://arxiv.org/pdf/2402.18334.pdf)

[Bonito 背后的研究论文](https://arxiv.org/pdf/2402.18334.pdf)说明了如何有效地使用它来适应预训练和指令微调模型，以执行各种任务，而无需任何文本注释。

模型本身是通过`mistralai/Mistral-7B-v0.1`进行微调的，包含 1.65M 个示例的新的大型数据集。

Bonito 还支持多种任务类型，包括多项选择题回答、是/否问题回答、自然语言推理、主题分类等。

### 如何使用 Bonito

使用 Bonito 模型最简单的方法是通过建立在`transformers`和`vllm`库之上的[包](https://github.com/BatsResearch/bonito)。

在下一节中，我将向您展示如何轻松使用 Bonito 包从 PDF 文档中创建合成数据集。

* * *

## **生成数据集的逐步指南**

在本指南中，我将向您展示如何使用 Bonito 包从 PDF 文档中生成问答数据集。

在这个例子中，我选择了由卢森堡金融监管机构 CSSF 发布的 Circular 12/552，它涉及银行治理和中央管理。选择这个的原因源于观察，像 ChatGPT 这样的工具往往难以掌握特定领域的知识，尤其是来自卢森堡等小国特定行业的监管要求。

我的目的是将这个循环转换为适合微调大型语言模型（LLM）的指导性数据集。这个定制的大型语言模型将使我能够理解背后的监管要求，回答有关它们的问题，并最终将其用途扩展到更广泛的应用，如风险管理、影响评估和持续监控。

> **先决条件**：由于 Bonito 是从 Mistral 7B 微调的模型，我亲自使用 Google Colab A100 GPU 实例运行这个演示。它也应该在具有足够 GPU 和 RAM 的计算机上本地运行。

您可以在这里找到我的[Colab 笔记本](https://colab.research.google.com/drive/1QEpYZQ0fK22EdB05zFcCUSHO3eRVgQCs?usp=sharing)。

### 第 1 步 – 安装 Bonito 包和其他依赖项

除了 Bonito 包之外，我们还需要：

+   数据集和 Hugging Face Hub 库用于处理数据集并与 Hugging Face 仓库交互

+   PyMuPDF 和 SpaCy：PyMuPDF 用于从 PDF 文件中读取和提取文本，而 SpaCy 用于自然语言处理任务。

```py
!pip install -e git+https://github.com/BatsResearch/bonito#egg=bonito
!pip install datasets huggingface_hub
!pip install pymupdf spacy
```

### 第 2 步：处理 PDF 文档

首先，我们利用 PyMuPDF 库从文档中提取文本。

```py
import fitz  # PyMuPDF

def extract_text_from_pdf(pdf_path):
    doc = fitz.open(pdf_path)  # Open the PDF file
    text = ""
    for page in doc:  # Iterate through each page
        text += page.get_text()  # Extract text and append it to the text variable
    return text

pdf_path = 'cssf_12_552_governance.pdf'  # Specify the path to your PDF document
text = extract_text_from_pdf(pdf_path)  # Call the function with the path to your PDF
```

接下来，我们通过分割文本为句子来处理提取的文本。这一步使用了 SpaCy，这是一个用于高级自然语言处理（NLP）的库。

```py
import spacy

nlp = spacy.load("en_core_web_sm")  # Load the English language model

def split_into_sentences(text):
    doc = nlp(text)  # Process the text with SpaCy
    sentences = [sent.text.strip() for sent in doc.sents]  # Extract sentences and strip whitespace
    return sentences

sentences = split_into_sentences(text)  # Split the extracted text into sentences
```

最后，我们将句子列表转换为模型 Bonito 可以利用的格式，具体使用`datasets`库：

```py
from datasets import Dataset

# Assuming sentences is a list of strings, where each string is a sentence
data = {"sentence": sentences}
dataset = Dataset.from_dict(data)

print(dataset)
```

### 第 3 步：生成合成数据集

现在是时候利用 Bonito 库生成一个针对问答的定制合成数据集了！

```py
from bonito import Bonito, SamplingParams
from datasets import load_dataset

# Initialize the Bonito model
bonito = Bonito("BatsResearch/bonito-v1")

sampling_params = SamplingParams(max_tokens=256, top_p=0.95, temperature=0.5, n=1)
synthetic_dataset = bonito.generate_tasks(
    dataset,
    context_col="sentence",
    task_type="qg",
    sampling_params=sampling_params
)
```

在这个例子中，我们使用 Bonito 进行“问题生成”（qg）来为数据集创建问题。但 Bonito 可以处理广泛的任务。以下是对 Bonito 可以管理的任务类型简要概述：

+   提取式问答（exqa）：基于给定的文本片段生成答案，直接从文本中提取答案。

+   多选题问答（mcqa）：从一组多个选项中提供问题的答案。

+   问答生成（qg）：根据提供的文本内容创建问题。

+   无选项问答（qa）：在提供多个选项的情况下回答问题。

+   是非问答（ynqa）：对问题生成是或否的答案。

+   共指消解（coref）：识别文本中指代同一实体的提及。

+   转述生成（paraphrase）：用不同的措辞重写句子或短语，同时保留原始意义。

+   转述识别（paraphrase_id）：确定两个句子或短语是否传达相同的意义。

+   句子补全（sent_comp）：填补句子中缺失的部分。

+   情感分析（sentiment）：识别文本中表达的情感，如积极、消极或中性。

+   摘要：将较长的文本压缩成较短的摘要，捕捉主要观点。

+   文本生成（text_gen）：根据提示创建连贯且与上下文相关的文本。

+   主题分类（topic_class）：将文本分类到预定义的主题中。

+   词义消歧（wsd）：根据上下文确定一个词的意义。

+   文本蕴涵（te）：预测给定文本是否逻辑上由另一个文本推导出来。

+   自然语言推理（nli）：确定两段文本之间的关系，如矛盾、蕴涵或中立。

### 第 4 步：保存生成的数据集

现在我们可以将生成的数据集保存在本地或上传到 Hugging Face Hub。

要上传并保存数据集到 Hugging Face Hub，请登录到 Hub。

```py
from huggingface_hub import notebook_login

notebook_login() 
```

然后为数据集创建一个仓库并将其推送到中心。

```py
from huggingface_hub import create_repo
from huggingface_hub import Repository

repo_name = "dataset_12_552"  # Choose a name for your dataset repository
repo_url = create_repo(repo_name, repo_type="dataset")
print("Repository URL:", repo_url)
synthetic_dataset.push_to_hub(f"Ronal999/dataset_12_552")
```

这里是我使用我的文档创建的数据集，当然，在微调过程之前，需要进一步清理和细化以确保其质量和性能。

![使用 Bonito 生成的合成数据集](img/1fe6ba6571685c09592f2ce6e184c76d.png)

我使用 Bonito 生成的合成数据集

* * *

## 结束语

创建高质量的指令数据集是实现高性能模型的关键，但这可能是一个耗时的过程。

在本指南中，我们探讨了如何使用特别微调的开源模型 Bonito 从任何文本中创建数据集。与手动操作或使用像 GPT-4 这样的付费模型相比，这种方法提供了一个很好的选择，后者可能非常昂贵。

Bonito 是一个相对较新的方法，上个月刚刚发布。由于大量知识散布在各种文档中的非结构化数据中，我已使用 Bonito 自动从多个文档中生成数据集。然后，这些数据集被用来训练一个本地 LLM，使我能够定制我的模型以理解和利用特定的知识。

现在你已经准备好了你的合成数据集，你可以开始启动微调过程了！务必查看以下文章，以启动你 LLM 的高效微调。

> [**释放 Mistral 7B 的力量：如何在你的数据上高效微调 LLM**](https://levelup.gitconnected.com/unleash-mistral-7b-power-how-to-efficiently-fine-tune-a-llm-on-your-own-data-4e4386a6bbdc)

### 在你离开之前！🦸🏻‍♀️

如果你喜欢我的故事，并想支持我：

1.  给 Medium 一些爱💕（点赞、评论和突出显示），你的支持对我来说意义重大。👏

1.  [在 Medium 上关注我](https://medium.com/@yanli.liu/about) 并订阅以获取我的最新文章🫶

> [**每当 Yanli Liu 发布时，获取电子邮件通知**](https://medium.com/@yanli.liu/subscribe)

### **参考**

1.  [学习生成用于零样本任务适应的指令微调数据集](https://arxiv.org/abs/2402.18334)
