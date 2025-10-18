# 通过复杂推理提高 RAG 响应质量

> 原文：[`towardsdatascience.com/improving-rag-answer-quality-through-complex-reasoning-2608ec6c2a65`](https://towardsdatascience.com/improving-rag-answer-quality-through-complex-reasoning-2608ec6c2a65)

## TLDR;

+   在这篇文章中，我们将探讨多跳检索以及如何利用它构建需要复杂推理的 RAG 系统。

+   我们将通过构建一个使用 Indexify、OpenAI 和 DSPy 的医疗保健领域的问答聊天机器人来了解这项技术。

+   多跳思维链 RAG 如何高效地回答复杂问题。

* * *

## 引言

Retrieval-Augmented Generation (RAG) 系统已成为构建基于 LLM 应用程序的一种强大方法。RAG 系统通过首先使用检索模型从外部知识源检索信息，然后使用这些信息来提示 LLM 生成响应来运行。

然而，基本的 RAG 系统（也称为天真 RAG）在处理需要跨多个信息片段进行推理的复杂查询时可能会遇到挑战。这就是多跳检索发挥作用的地方。

在多跳检索中，系统通过多个步骤或 "跳" 来收集信息，以回答复杂问题或收集详细信息。这种技术在高级问答系统中很常见，其中多个来源或文档包含回答问题的必要信息。

在自然语言处理 (NLP) 和信息检索中，构建多跳检索是一个关键挑战，因为它要求系统理解不同信息片段之间的关系以及它们如何对整体答案做出贡献。

在这篇文章中，我的目标是展示使用 DSPy 和 Indexify 构建多跳检索系统的过程。我将使用这种技术在医疗保健领域的 RAG 系统中，并演示它如何提高响应质量。

## 什么是多跳检索？

为了更好地理解多跳检索，**让我们先来看一个例子。**

**请注意，下面的检索步骤无法访问互联网，并且依赖于您提供的上下文。**

假设你有一个查询："2024 年由西印度群岛和美国共同主办的 T20 世界杯中，印度的队长是谁？"

假设我们将这个问题输入到一个向量数据库中，我们得到了两个最近的匹配上下文段落，可以解决这个问题：

"在 20 盎司世界杯赛制失败后，维拉特·科赫利在 2021 年辞去了印度 T20 队长的职务，随后……"

And

"罗希特·沙玛已被任命为印度 T20 球队的**新队长**，取代了维拉特·科赫利，板球委员会在球队被淘汰后表示……"

在这两段文字中，并没有提到 2024 年世界杯的队长是谁，但如果我们必须选择一个，我们会回答 "罗希特·沙玛"，因为：

1.  维拉特·科赫利在 2021 年辞职，

1.  罗希特·沙玛接任新队长。

因此，罗希特·沙玛在 2024 年仍然很可能是队长。同样，根据可用的上下文，我们可以说在得到答案之前我们不得不**跳过两次**。

这种逻辑思维对我们人类来说是正常的，但对于机器学习模型来说是一项艰巨的任务。多亏了 LLMs，我们现在可以轻松地使用多跳检索来解决这样的问题。

![作者提供的图片。](img/b0fd0be27c0d98ee4b29bb7cdf1c9803.png)

作者提供的图片。

多跳检索的一些应用包括：

+   **医疗保健机器人**：查找和查询患者的入院数据。

+   **文本摘要器**：高效地总结大量文本。

+   **问答机器人**：提供对各种查询的答案。

+   **法律行业**：为法律案例创建检索模型。

+   **人力资源行业**：通过匹配某些过滤器来找到完美的工作候选人。

## 问题陈述

在这个实验中，我将使用 Indexify、OpenAI 和 DSPy（一个声明式序列化 Python 框架）构建一个多跳问答聊天机器人。DSPy 是一个框架，它允许对语言模型（LMs）进行声明式编程，用可组合的模块取代传统的提示。该框架对于构建涉及复杂推理的 LLM 驱动的应用极为有用。

### 架构概述

### Indexify

[Indexify](https://getindexify.ai/) 是一个高度可扩展的数据框架，旨在构建用于非结构化数据的摄取和提取管道。这些管道使用声明式配置定义。管道的每个阶段都可以使用任何 AI 模型进行结构化提取或转换摄取的数据。一旦数据被摄取到 Indexify 中，这些管道立即开始工作，这使得它们非常适合交互式应用和低延迟用例。

Indexify 解决了影响 RAG 系统的一个主要问题：可扩展且可预测的非结构化数据处理。

### OpenAI

我们将使用 OpenAI 的 API 来生成响应。如果您在他们那里有账户，您也可以使用他们的 API。请访问：[OpenAI 平台](https://platform.openai.com/api-keys)。

### DSPy

DSPy 是一个用于算法优化语言模型提示的框架，而不是手动提示。如果您查看他们的 [GitHub](https://github.com/stanfordnlp/dspy)，您会看到他们提到“编程 – 而不是提示”。他们是如何做到这一点的？借助签名、模块、指标和优化器。要了解更多关于 DSPy 的信息，请阅读 Omar Khattab 等人撰写的论文“DSPy：将声明式语言模型调用编译成自我改进的管道”([paper](https://arxiv.org/pdf/2310.03714))。

### 数据集

对于这个实验，我将使用 Hugging Face 的维基百科医疗术语数据集。您可以在这里查看：[gamino/wiki_medical_terms](https://huggingface.co/datasets/gamino/wiki_medical_terms)（GPL 3.0 许可证）。

![作者提供的图片：一个流程图，用于理解该过程。](img/bf245536cb889eb50c655dbc774829d9.png)

作者提供的图片：一个流程图，用于理解该过程。

## 代码设置

**操作系统推荐**：Linux。如果你有 Windows 或 macOS，尝试使用 Linux 构建工具运行此程序。

在启动之前，让我们安装所需的包：

```py
!pip install indexify-dspy
!pip install indexify
!pip install indexify-extractor-sdk
!pip install gradio==4.31.0
```

要测试包是否已正确安装：

```py
import dspy
from indexify import IndexifyClient
from indexify_dspy.retriever import IndexifyRM
```

如果你遇到像 ModuleError: "dspy not found" 这样的问题，你可以安装这个特定版本并尝试查看是否解决了问题：

```py
!pip install dspy-ai==2.0.8
```

### 使用 Indexify 进行数据摄取

在我们开始 Indexify 服务器之前，让我们看看数据集：

```py
import pandas as pd
df = pd.read_parquet("hf://datasets/gamino/wiki_medical_terms/wiki_medical_terms.parquet")
df=df.dropna()
print(df)
```

这给出了：

![图片](img/a6052429816843e120417dfa255db505.png)

我们有两个列，**page_title** 和 **page_text**。我们将使用 **page_text**。

```py
medical_descriptions = df['page_text'].tolist()
```

现在我们已经完成了数据集，让我们启动 Indexify 的服务器和提取器。

要启动服务器，打开一个终端并输入：

```py
$ curl https://getindexify.ai | sh
$ ./indexify server -d
```

（这是两行分开的。）

打开第二个终端，并使用以下命令下载和启动提取器：

```py
$ indexify-extractor download tensorlake/minilm-l6 
$ indexify-extractor download tensorlake/chunk-extractor 
$ indexify-extractor join-server
```

在这两个终端启动并运行后，让我们摄取 medical_descriptions：

```py
from indexify import IndexifyClient, ExtractionGraph

indexify_client = IndexifyClient()
extraction_graph_spec = """
name: 'medical'
extraction_policies:
  - extractor: 'tensorlake/minilm-l6'
    name: 'minilml6'
"""
extraction_graph = ExtractionGraph.from_yaml(extraction_graph_spec)
indexify_client.create_extraction_graph(extraction_graph)  

indexify_client.add_documents(
    "medical",
    medical_descriptions,
)
```

我花了大约 30 秒来摄取 7,000 条记录！相当快！

现在我们已经创建了客户端，让我们使用 DSPy 集成 Indexify 并尝试查看它如何检索前 k 个上下文：

```py
def generate_context(query, k):
    retrieve = IndexifyRM(indexify_client)
    topk_passages = retrieve(query, "medical.minilml6.embedding", k=k).passages
    return topk_passages
```

例如，考虑这个查询：

```py
query = "heart attack"
generate_context(query=query, k=2)
```

这给出了：

```py
['Carditis (pl. carditides) is the inflammation of the heart. It is usually studied and treated by specifying it as:nPericarditis is the inflammation of the pericardiumnMyocarditis is the inflammation of the heart musclenEndocarditis is the inflammation of the endocardiumnPancarditis, also called perimyoendocarditis, is the inflammation of the entire heart: the pericardium, the myocardium and the endocardiumnReflux carditis refers to a possible outcome of esophageal reflux (also known as GERD), and involves inflammation of the esophagus/stomach mucosannn== References ==',
 'Coronary artery disease (CAD), also called coronary heart disease (CHD), ischemic heart disease (IHD), myocardial ischemia, or simply heart disease, involves the reduction of blood flow to the heart muscle due to build-up of atherosclerotic plaque in the arteries of the heart. It is the most common of the cardiovascular diseases. Types include stable angina, unstable angina, myocardial infarction, and sudden cardiac death. A common symptom is chest pain or discomfort which may travel into the shoulder, arm, back, neck, or jaw. Occasionally it may feel like heartburn. Usually symptoms occur with exercise or emotional stress, last less than a few minutes, and improve with rest. Shortness of breath may also occur and sometimes no symptoms are present. In many cases, the first sign is a heart attack. Other complications include heart failure or an abnormal heartbeat.Risk factors include high blood pressure, smoking, diabetes, lack of exercise, obesity, high blood cholesterol, poor diet, depression, and excessive alcohol consumption. A number of tests may help with diagnoses including: electrocardiogram, cardiac stress testing, coronary computed tomographic angiography, and coronary angiogram, among others.Ways to reduce CAD risk include eating a healthy diet, regularly exercising, maintaining a healthy weight, and not smoking. Medications for diabetes, high cholesterol, or high blood pressure are sometimes used. There is limited evidence for screening people who are at low risk and do not have symptoms. Treatment involves the same measures as prevention. Additional medications such as antiplatelets (including aspirin), beta blockers, or nitroglycerin may be recommended. Procedures such as percutaneous coronary intervention (PCI) or coronary artery bypass surgery (CABG) may be used in severe disease. In those with stable CAD it is unclear if PCI or CABG in addition to the other treatments improves life expectancy or decreases heart attack risk.In 2015, CAD affected 110 million people and resulted in 8.9 million deaths. It makes up 15.6% of all deaths, making it the most common cause of death globally. The risk of death from CAD for a given age decreased between 1980 and 2010, especially in developed countries. The number of cases of CAD for a given age also decreased between 1990 and 2010\. In the United States in 2010, about 20% of those over 65 had CAD, while it was present in 7% of those 45 to 64, and 1.3% of those 18 to 45; rates were higher among men than women of a given age.nnSigns and symptomsnThe narrowing of coronary arteries reduces the supply of oxygen-rich blood flowing to the heart, which becomes more pronounced during strenuous activities during which the heart beats faster. For some, this causes severe symptoms, while others experience no symptoms at all. The most common symptom is chest pain or discomfort that occurs regularly with activity, after eating, or at other predictable times;]
```

如上所述，Indexify 去除了解析 PDF、生成嵌入和查询它们的烦恼。

这很强大，因为 RAG 系统最大的失败点之一是数据中的噪声。当我们取任何非结构化文档，比如说 PDF 或 HTML，并使用标准的解析器时，它会在最终文本中留下几个混淆嵌入生成过程的痕迹。

使用 Indexify，我们使用一种即插即用的解决方案来删除遗留的痕迹。他们的[文档](https://docs.getindexify.ai/architecture/#extractors)解释了引擎的功能。

### 多跳思维链 RAG 与 DSPy

让我们创建一个名为 RAGSignature 的类并定义三个输入字段：

1.  **上下文**：用于 LLM 的查询上下文。

1.  **问题**：用户将提出的问题。

1.  **答案**：查询的答案。

注意我如何在上下文中定义描述和在答案中定义描述；有趣的是，DSPy 在构建管道时使用这个描述，确保它是语义正确的，以获得最佳结果。

```py
class RAGSignature(dspy.Signature):
    """Answer questions based on given the context."""

    context = dspy.InputField(desc="may contain relevant facts")
    question = dspy.InputField()
    answer = dspy.OutputField(desc="an answer not more than 1 paragraph")
```

由于多跳系统试图将问题分解成几个可管理的部分以创建问题的部分，我们将使用另一个签名来从问题生成查询：

```py
class GenerateSearchQuery(dspy.Signature):
    """Write a simple search query that will help answer a complex question."""

    context = dspy.InputField(desc="may contain relevant facts")
    question = dspy.InputField()
    query = dspy.OutputField()
```

现在，最后，让我们构建 MultiHopChainOfThoughtRAG 类，它本质上试图：

1.  创建一个动态查询生成器，它将运行 **max_hops** 次，这意味着我们可以定义模型在到达答案之前应该跳过多少次。

1.  每次我们都将生成的查询输入到我们的 Indexify 上下文提取器中，并获取回答该生成查询的上下文。我们这样做 max_hops 次，最后我们得到包含所有生成查询上下文的最终上下文。

1.  最后，我们去重上下文以删除重复的上下文实体。

以这种方式，我们可以优雅地回答问题的每个部分。

```py
from dsp.utils import deduplicate

class MultiHopChainOfThoughtRAG(dspy.Module):
    def __init__(self, passages_per_hop=3, max_hops=2):
        super().__init__()

        self.generate_query = [dspy.ChainOfThought(GenerateSearchQuery) for _ in range(max_hops)]
        self.retrieve = dspy.Retrieve(k=passages_per_hop)
        self.generate_answer = dspy.ChainOfThought(RAGSignature)
        self.max_hops = max_hops
        self.k = passages_per_hop

    def forward(self, question):
        context = []

        for hop in range(self.max_hops):
            query = self.generate_queryhop.query
            passages = generate_context(query, k=self.k)
            context = deduplicate(context + passages)
        pred = self.generate_answer(context=context, question=question)
        return dspy.Prediction(context=context, answer=pred.answer)
```

**现在是测试我们的多跳 RAG 的时候了。**

## 结果

既然我们已经完成了困难的部分，让我们看看结果。

**查询**：过量服用扑热息痛会导致肾衰竭吗？如果我一次性摄入 3 克，算不算过量？

```py
query = "Does overdosing on paracetamol cures kidney failure? If I consume 3 grams at once, is it an overdose?"
response = multi_hop_rag(query).answer
print(response)
```

答案：

*过量服用扑热息痛不会导致肾衰竭，一次性摄入 3 克对于健康成人来说不算过量。*

让我们使用以下方法查看后台发生了什么：

```py
turbo.inspect_history(1)
```

```py
Answer questions based on the given context.

---

Follow the following format.

Context: may contain relevant facts

Question: ${question}

Reasoning: Let's think step by step in order to ${produce the answer}. We ...

Answer: an answer not more than 2 lines

---

Context:
«Paracetamol poisoning, also known as acetaminophen poisoning, is caused by excessive use of the medication paracetamol (acetaminophen). Most people have few or non-specific symptoms in the first 24 hours following overdose. These include feeling tired, abdominal pain, or nausea. This is typically followed by a couple of days without any symptoms, after which yellowish skin, blood clotting problems, and confusion occurs as a result of liver failure. Additional complications may include kidney failure, pancreatitis, low blood sugar, and lactic acidosis. If death does not occur, people tend to recover fully over a couple of weeks. Without treatment, death from toxicity occurs 4 to 18 days later.Paracetamol poisoning can occur accidentally or as an attempt to die by suicide. Risk factors for toxicity include alcoholism, malnutrition, and the taking of certain other hepatotoxic medications. Liver damage results not from paracetamol itself, but from one of its metabolites, N-acetyl-p-benzoquinone imine (NAPQI). NAPQI decreases the livers glutathione and directly damages cells in the liver. Diagnosis is based on the blood level of paracetamol at specific times after the medication was taken. These values are often plotted on the Rumack-Matthew nomogram to determine level of concern.Treatment may include activated charcoal if the person seeks medical help soon after the overdose. Attempting to force the person to vomit is not recommended. If there is a potential for toxicity, the antidote acetylcysteine is recommended. The medication is generally given for at least 24 hours. Psychiatric care may be required following recovery. A liver transplant may be required if damage to the liver becomes severe. The need for transplant is often based on low blood pH, high blood lactate, poor blood clotting, or significant hepatic encephalopathy. With early treatment liver failure is rare. Death occurs in about 0.1% of cases.Paracetamol poisoning was first described in the 1960s. Rates of poisoning vary significantly between regions of the world. In the United States more than 100,000 cases occur a year. In the United Kingdom it is the medication responsible for the greatest number of overdoses. Young children are most commonly affected. In the United States and the United Kingdom, paracetamol is the most common cause of acute liver failure.

Signs and symptoms
The signs and symptoms of paracetamol toxicity occur in three phases. The first phase begins within hours of overdose, and consists of nausea, vomiting, a pale appearance, and sweating. However, patients often have no specific symptoms or only mild symptoms in the first 24 hours of poisoning. Rarely, after massive overdoses, patients may develop symptoms of metabolic acidosis and coma early in the course of poisoning. The second phase occurs between 24 hours and 72 hours following overdose and consists of signs of increasing liver damage. In general, damage occurs in liver cells as they metabolize the paracetamol. The individual may experience right upper quadrant abdominal pain. The increasing liver damage also changes biochemical markers of liver function; International normalized ratio (INR) and the liver transaminases ALT and AST rise to abnormal levels. Acute kidney failure may also occur during this phase, typically caused by either hepatorenal syndrome or multiple organ dysfunction syndrome. In some cases, acute kidney failure may be the primary clinical manifestation of toxicity. In these cases, it has been suggested that the toxic metabolite is produced more in the kidneys than in the liver. The third phase follows at 3 to 5 days and is marked by complications of massive liver necrosis leading to fulminant liver failure with complications of coagulation defects, low blood sugar, kidney failure, hepatic encephalopathy, brain swelling, sepsis, multiple organ failure, and death. If the third phase is survived, the liver necrosis runs its course, and liver and kidney function typically return to normal in a few weeks. The severity of paracetamol toxicity varies depending on the dose and whether appropriate treatment is received.

Cause
The toxic dose of paracetamol is highly variable. In general the recommended maximum daily dose for healthy adults is 4 grams. Higher doses lead to increasing risk of toxicity. In adults, single doses above 10 grams or 200 mg/kg of bodyweight, whichever is lower, have a reasonable likelihood of causing toxicity. Toxicity can also occur when multiple smaller doses within 24 hours exceed these levels. Following a dose of 1 gram of paracetamol four times a day for two weeks, patients can expect an increase in alanine transaminase in their liver to typically about three times the normal value. It is unlikely that this dose would lead to liver failure. Studies have shown significant hepatotoxicity is uncommon in patients who have taken greater than normal doses over 3 to 4 days. In adults, a dose of 6 grams a day over the preceding 48 hours could potentially lead to toxicity, while in children acute doses above 200 mg/kg could potentially cause toxicity. Acute paracetamol overdose in children rarely causes illness or death, and it is very uncommon for children to have levels that require treatment, with chronic larger-than-normal doses being the major cause of toxicity in children.Intentional overdosing (self-poisoning, with suicidal intent) is frequently implicated in paracetamol toxicity. In a 2006 review, paracetamol was the most frequently ingested compound in intentional overdosing.In rare individuals, paracetamol toxicity can result from normal use. This may be due to individual ("idiosyncratic") differences in the expression and activity of certain enzymes in one of the metabolic pathways that handle paracetamol (see paracetamols metabolism).

Risk factors
A number of factors can potentially increase the risk of developing paracetamol toxicity. Chronic excessive alcohol consumption can induce CYP2E1, thus increasing the potential toxicity of paracetamol. In one study of patients with liver injury, 64% reported alcohol intakes of greater than 80 grams a day, while 35% took 60 grams a day or less. Whether chronic alcoholism should be considered a risk factor has been debated by some clinical toxicologists. For chronic alcohol users, acute alcohol ingestion at the time of a paracetamol overdose may have a protective effect. For non-chronic alcohol users, acute alcohol consumption had no protective effect.
Fasting is a risk factor, possibly because of depletion of liver glutathione reserves. The concomitant use of the CYP2E1 inducer isoniazid increases the risk of hepatotoxicity, though whether 2E1 induction is related to the hepatotoxicity in this case is unclear. Concomitant use of other drugs that induce CYP enzymes, such as antiepileptics including carbamazepine, phenytoin, and barbiturates, have also been reported as risk factors.

Pathophysiology
When taken in normal therapeutic doses, paracetamol has been shown to be safe. Following a therapeutic dose, it is mostly converted to nontoxic metabolites via Phase II metabolism by conjugation with sulfate and glucuronide, with a small portion being oxidized via the cytochrome P450 enzyme system. Cytochromes P450 2E1 and 3A4 convert approximately 5% of paracetamol to a highly reactive intermediary metabolite, N-acetyl-p-benzoquinone imine (NAPQI). Under normal conditions, NAPQI is detoxified by conjugation with glutathione to form cysteine and mercapturic acid conjugates.In cases of paracetamol overdose, the sulfate and glucuronide pathways become saturated, and more paracetamol is shunted to the cytochrome P450 system to produce NAPQI. As a result, hepatocellular supplies of glutathione become depleted, as the demand for glutathione is higher than its regeneration. NAPQI therefore remains in its toxic form in the liver and reacts with cellular membrane molecules, resulting in widespread hepatocyte damage and death, leading to acute liver necrosis. In animal studies, the livers stores of glutathione must be depleted to less than 70% of normal levels before liver toxicity occurs.

Diagnosis
A persons history of taking paracetamol is somewhat accurate for the diagnosis. The most effective way to diagnose poisoning is by obtaining a blood paracetamol level. A drug nomogram developed in 1975, called the Rumack-Matthew nomogram, estimates the risk of toxicity based on the serum concentration of paracetamol at a given number of hours after ingestion. To determine the risk of potential hepatotoxicity, the paracetamol level is traced along the nomogram. Use of a timed serum paracetamol level plotted on the nomogram appears to be the best marker indicating the potential for liver injury. A paracetamol level drawn in the first four hours after ingestion may underestimate the amount in the system because paracetamol may still be in the process of being absorbed from the gastrointestinal tract. Therefore, a serum level taken before 4 hours is not recommended.Clinical or biochemical evidence of liver toxicity may develop in one to four days, although, in severe cases, it may be evident in 12 hours. Right-upper-quadrant tenderness may be present and can aid in diagnosis. Laboratory studies may show evidence of liver necrosis with elevated AST, ALT, bilirubin, and prolonged coagulation times, particularly an elevated prothrombin time. After paracetamol overdose, when AST and ALT exceed 1000 IU/L, paracetamol-induced hepatotoxicity can be diagnosed. In some cases, the AST and ALT levels can exceed 10,000 IU/L.

Detection in body fluids
Paracetamol may be quantified in blood, plasma, or urine as a diagnostic tool in clinical poisoning situations or to aid in the medicolegal investigation of suspicious deaths. The concentration in serum after a typical dose of paracetamol usually peaks below 30 mg/L, which equals 200 μmol/L. Levels of 30-300 mg/L (200-2000 μmol/L) are often observed in overdose patients. Postmortem blood levels have ranged from 50 to 400 mg/L in persons dying due to acute overdosage. Automated colorimetric techniques, gas chromatography and liquid chromatography are currently in use for the laboratory analysis of the drug in physiological specimens.

Prevention
Limitation of availability
Limiting the availability of paracetamol tablets has been attempted in some countries. In the UK, sales of over-the-counter paracetamol are restricted to packs of 32 x 500 mg tablets in pharmacies, and 16 x 500 mg tablets in non-pharmacy outlets. Pharmacists may provide up to 100 tablets for those with chronic conditions at the pharmacists discretion. In Ireland, the limits are 24 and 12 tablets, respectively. Subsequent study suggests that the reduced availability in large numbers had a significant effect in reducing poisoning deaths from paracetamol overdose.One suggested method of prevention is to make paracetamol a prescription-only medicine, or to remove it entirely from the market. However, overdose is a relatively minor problem; for example, 0.08% of the UK population (over 50 thousand people) present with paracetamol overdose each year. In contrast, paracetamol is a safe and effective medication that is taken without complications by millions of people. In addition, alternative pain relief medications such as aspirin are more toxic in overdose, whereas non-steroidal anti-inflammatory drugs are associated with more adverse effects following normal use.

Combination with other agents
One strategy for reducing harm done by acetaminophen overdoses is selling paracetamol pre-combined in tablets either with an emetic or an antidote. Paradote was a tablet sold in the UK which combined 500 mg paracetamol with 100 mg methionine, an amino acid formerly used in the treatment of paracetamol overdose.
There have been no studies so far on the effectiveness of paracetamol when given in combination with its most commonly used antidote, acetylcysteine.Calcitriol, the active metabolite of vitamin D3, appears to be a catalyst for glutathione production. Calcitriol was found to increase glutathione levels in rat astrocyte primary cultures on average by 42%, increasing glutathione protein concentrations from 29 nmol/mg to 41 nmol/mg, 24 and 48 hours after administration; it continued to have an influence on glutathione levels 96 hours after administration. It has been proposed that co-administration of calcitriol, via injection, may improve treatment outcomes.

Paracetamol replacements
Paracetamol ester prodrug with L-pyroglutamic acid (PCA), a biosynthetic precursor of glutathione, has been synthesized to reduce paracetamol hepatotoxicity and improve bioavailability. The toxicological studies of different paracetamol esters show that L-5-oxo-pyrrolidine-2-paracetamol carboxylate reduces toxicity after administration of an overdose of paracetamol to mice. The liver glutathione values in mice induced by intraperitoneal injection of the ester are superimposable with the GSH levels recorded in untreated mice control group. The mice group treated with an equivalent dose of paracetamol showed a significative decrease of glutathione of 35% (p<0.01 vs untreated control group). The oral LD50 was found to be greater than 2000 mg kg-1, whereas the intraperitoneal LD50 was 1900 mg kg-1\. These results taken together with the good hydrolysis and bioavailability data show that this ester is a potential candidate as a prodrug of paracetamol.

Treatment
Gastric decontamination
In adults, the initial treatment for paracetamol overdose is gastrointestinal decontamination. Paracetamol absorption from the gastrointestinal tract is complete within two hours under normal circumstances, so decontamination is most helpful if performed within this timeframe. Gastric lavage, better known as stomach pumping, may be considered if the amount ingested is potentially life-threatening and the procedure can be performed within 60 minutes of ingestion. Activated charcoal is the most common gastrointestinal decontamination procedure as it adsorbs paracetamol, reducing its gastrointestinal absorption. Administering activated charcoal also poses less risk of aspiration than gastric lavage.It appears that the most benefit from activated charcoal is gained if it is given within 30 minutes to two hours of ingestion. Administering activated charcoal later than 2 hours can be considered in patients that may have delayed gastric emptying due to co-ingested drugs or following ingestion of sustained- or delayed-release paracetamol preparations. Activated charcoal should also be administered if co-ingested drugs warrant decontamination. There was reluctance to give activated charcoal in paracetamol overdose, because of the concern that it may also absorb the oral antidote acetylcysteine. Studies have shown that 39% less acetylcysteine is absorbed into the body when they are administered together. There are conflicting recommendations regarding whether to change the dosing of oral acetylcysteine after the administration of activated charcoal, and even whether the dosing of acetylcysteine needs to be altered at all. Intravenous acetylcysteine has no interaction with activated charcoal.
Inducing vomiting with syrup of ipecac has no role in paracetamol overdose because the vomiting it induces delays the effective administration of activated charcoal and oral acetylcysteine. Liver injury is extremely rare after acute accidental ingestion in children under 6 years of age. Children with accidental exposures do not require gastrointestinal decontamination with either gastric lavage, activated charcoal, or syrup of ipecac.

Acetylcysteine
Acetylcysteine, also called N-acetylcysteine or NAC, works to reduce paracetamol toxicity by replenishing body stores of the antioxidant glutathione. Glutathione reacts with the toxic NAPQI metabolite so that it does not damage cells and can be safely excreted. NAC was usually given following a treatment nomogram (one for patients with risk factors, and one for those without) but the use of the nomogram is no longer recommended as the evidence base to support the use of risk factors was poor and inconsistent and many of the risk factors are imprecise and difficult to determine with sufficient certainty in clinical practice. Cysteamine and methionine have also been used to prevent hepatotoxicity, although studies show that both are associated with more adverse effects than acetylcysteine. Additionally, acetylcysteine has been shown to be a more effective antidote, particularly in patients presenting greater than 8 hours post-ingestion and for those who present with liver failure symptoms.If the person presents less than eight hours after paracetamol overdose, then acetylcysteine significantly reduces the risk of serious hepatotoxicity and guarantees survival. If acetylcysteine is started more than 8 hours after ingestion, there is a sharp decline in its effectiveness because the cascade of toxic events in the liver has already begun, and the risk of acute liver necrosis and death increases dramatically. Although acetylcysteine is most effective if given early, it still has beneficial effects if given as late as 48 hours after ingestion. If the person presents more than eight hours after the paracetamol overdose, then activated charcoal is not useful, and acetylcysteine is started immediately. In earlier presentations, charcoal can be given when the patient arrives and acetylcysteine is initiated while waiting for the paracetamol level results to return from the laboratory.In United States practice, intravenous (IV) and oral administration are considered to be equally effective and safe if given within 8 hours of ingestion. However, IV is the only recommended route in Australasian and British practice. Oral acetylcysteine is given as a 140 mg/kg loading dose followed by 70 mg/kg every four hours for 17 more doses, and if the patient vomits within 1 hour of dose, the dose must be repeated. Oral acetylcysteine may be poorly tolerated due to its unpleasant taste, odor, and its tendency to cause nausea and vomiting. If repeated doses of charcoal are indicated because of another ingested drug, then subsequent doses of charcoal and acetylcysteine should be staggered.Intravenous acetylcysteine is given as a continuous infusion over 20 hours for a total dose 300 mg/kg. Recommended administration involves infusion of a 150 mg/kg loading dose over 15 to 60 minutes, followed by a 50 mg/kg infusion over four hours; the last 100 mg/kg are infused over the remaining 16 hours of the protocol. Intravenous acetylcysteine has the advantage of shortening hospital stay, increasing both doctor and patient convenience, and allowing administration of activated charcoal to reduce absorption of both the paracetamol and any co-ingested drugs without concerns about interference with oral acetylcysteine.  Intravenous dosing varies with weight, specifically in children. For patients less than 20 kg, the loading dose is 150 mg/kg in 3 mL/kg diluent, administered over 60 minutes; the second dose is 50 mg/kg in 7 mL/kg diluent over 4 hours; and the third and final dose is 100 mg/kg in 14 mL/kg diluent over 16 hours.The most common adverse effect to acetylcysteine treatment is an anaphylactoid reaction, usually manifested by rash, wheeze, or mild hypotension. May cause infertility or death. Adverse reactions are more common in people treated with IV acetylcysteine, occurring in up to 20% of patients. Anaphylactoid reactions are more likely to occur with the first infusion (the loading dose). Rarely, severe life-threatening reactions may occur in predisposed individuals, such as patients with asthma or atopic dermatitis, and may be characterized by respiratory distress, facial swelling, and even death.If an anaphylactoid reaction occurs the acetylcysteine is temporarily halted or slowed and antihistamines and other supportive care is administered. For example, a nebulised beta-agonist like salbutamol may be indicated in the event of significant bronchospasm (or prophylactically in patients with a history of bronchospasm secondary to acetylcysteine). It is also important to closely monitor fluids and electrolytes.

Liver transplant
In people who develop acute liver failure or who are otherwise expected to die from liver failure, the mainstay of management is liver transplantation. Liver transplants are performed in specialist centers. The most commonly used criteria for liver transplant were developed by physicians at Kings College Hospital in London. Patients are recommended for transplant if they have an arterial blood pH less than 7.3 after fluid resuscitation or if a patient has Grade III or IV encephalopathy, a prothrombin time greater than 100 seconds, and a serum creatinine greater than 300 mmol/L In a 24-hour period. Other forms of liver support have been used including partial liver transplants. These techniques have the advantage of supporting the patient while their own liver regenerates. Once liver function returns immunosuppressive drugs are commenced and they have to take immunosuppressive medication for the rest of their lives.

Prognosis
The mortality rate from paracetamol overdose increases two days after the ingestion, reaches a maximum on day four, and then gradually decreases. Acidosis is the most important single indicator of probable mortality and the need for transplantation. A mortality rate of 95% without transplant was reported in patients who had a documented pH less than 7.30\. Other indicators of poor prognosis include chronic kidney disease (stage 3 or worse), hepatic encephalopathy, a markedly elevated prothrombin time, or an elevated blood lactic acid level (lactic acidosis). One study has shown that a factor V level less than 10% of normal indicated a poor prognosis (91% mortality), whereas a ratio of factor VIII to factor V of less than 30 indicated a good prognosis (100% survival). Patients with a poor prognosis are usually identified for likely liver transplantation. Patients that do not die are expected to fully recover and have a normal life expectancy and quality of life.

Epidemiology
Many over-the-counter and prescription-only medications contain paracetamol. Because of its wide availability paired with comparably high toxicity, (compared to ibuprofen and aspirin) there is a much higher potential for overdose. Paracetamol toxicity is one of the most common causes of poisoning worldwide. In the United States, the United Kingdom, Australia, and New Zealand, paracetamol is the most common cause of drug overdoses. Additionally, in both the United States and the United Kingdom it is the most common cause of acute liver failure.In England and Wales an estimated 41,200 cases of paracetamol poisoning occurred in 1989 to 1990, with a mortality of 0.40%. It is estimated that 150 to 200 deaths and 15 to 20 liver transplants occur as a result of poisoning each year in England and Wales. Paracetamol overdose results in more calls to poison control centers in the US than overdose of any other pharmacological substance, accounting for more than 100,000 calls, as well as 56,000 emergency room visits, 2,600 hospitalizations, and 458 deaths due to acute liver failure per year. A study of cases of acute liver failure between November 2000 and October 2004 by the Centers for Disease Control and Prevention in the USA found that paracetamol was the cause of 41% of all cases in adults, and 25% of cases in children.

References
External links
Gerth, Jeff; T. Christian Miller (September 20, 2013). "Use Only as Directed". ProPublica. Retrieved October 12, 2013.»

Question: does overdosing on paracetamol cures kidney failure? and what if i take 3 grams at once am i overdosing?

Reasoning: Let's think step by step in order to produce the answer. We know that paracetamol overdose can lead to liver failure, not kidney failure. Taking 3 grams of paracetamol at once is not considered an overdose for a healthy adult.

Answer: Overdosing on paracetamol does not cure kidney failure, and taking 3 grams at once is not considered an overdose for a healthy adult.
```

如您所见，输出非常令人印象深刻。不仅我们的模型知道如何处理谬误，例如扑热息痛过量可以治愈肾衰竭的观念，而且它还可以推理出扑热息痛高达 4 克对于成人来说并不危险。因此，摄入 3 克不算过量。

我们甚至可以提出包含子问题之间没有共性的问题，例如：

**查询**：进行性进展性失语症是什么，它会导致心脏病发作吗？如果不，是什么引起的？

```py
query = "What is Primary progressive aphasia and does it cause heart attacks? If not, what causes them?"
response = multi_hop_rag(query).answer
print(response)
```

答案：

*进行性进展性失语症是一种影响语言能力的神经综合征。它不会引起心脏病发作。心脏病发作通常由心血管疾病引起，如动脉粥样硬化、高血压和其他风险因素。*

非常酷！尽管 PPA 和心脏病之间没有共同上下文，但我们的模型可以检索所需上下文并自信地回答。

## 使用 Gradio 创建简单用户界面

让我们在我们的多跳 RAG 之上创建一个简单的用户界面，以获得更好的视觉展示。

```py
import gradio as gr

with gr.Blocks() as demo:
    chatbot = gr.Chatbot()
    msg = gr.Textbox()
    clear = gr.ClearButton([msg, chatbot])

    def respond(query, chat_history):
        response = multi_hop_rag(query)
        chat_history.append((query, response.answer))
        return "", chat_history

    msg.submit(respond, [msg, chatbot], [msg, chatbot])
```

要启动 Gradio 服务器，请使用：

```py
demo.launch(share=True)
# demo.launch(share=True) if using colab
# demo.close() to close the server
```

**查询**：什么是脂质硬化病及其症状？

![](img/df0c11d1fef1a1980cd692b270643de1.png)

## 主要收获

+   在这篇文章中，我们看到了 Indexify 使用 DSPy 的一个应用。

+   我们从头开始构建了一个多跳思维链 RAG，并看到了它如何高效地回答问题。

## GitHub

对于完整的代码参考，请查看我的仓库：

[DSPy 多跳思维链 RAG](https://github.com/sachink1729/DSPy-Multi-Hop-Chain-of-Thought-RAG)

## 参考文献

1.  [Indexify GitHub](https://github.com/tensorlakeai/indexify/)

1.  [Indexify 文档](https://docs.getindexify.ai/)

1.  [Indexify DSPy 集成](https://docs.getindexify.ai/integrations/dspy/python_dspy/)

1.  [DSPy 教程](https://dspy-docs.vercel.app/docs/tutorials/simplified-baleen)
