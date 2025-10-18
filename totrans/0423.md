# 微调 BERT 进行文本分类

> 原文：[`towardsdatascience.com/fine-tuning-bert-for-text-classification-a01f89b179fc`](https://towardsdatascience.com/fine-tuning-bert-for-text-classification-a01f89b179fc)

尽管今天的 100B+参数的 Transformer 模型在人工智能领域处于最前沿，但使用更小的（< 1B 参数）模型我们仍然可以取得许多成就。在这篇文章中，我将通过一个这样的例子来讲解，即微调 BERT（110M 参数）以对钓鱼 URL 进行分类。我将首先介绍关键概念，然后分享示例 Python 代码。

![Canva 上的图片](img/888da93ec1f1b17521578a2a3cae2907.png)

Canva 上的图片

* * *

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2F4QHg8Ix8WWQ%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D4QHg8Ix8WWQ&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2F4QHg8Ix8WWQ%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2F4QHg8Ix8WWQ%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D4QHg8Ix8WWQ&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2F4QHg8Ix8WWQ%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## **微调**

**[微调](https://towardsdatascience.com/fine-tuning-large-language-models-llms-23473d763b91)** **涉及** **通过额外训练将预训练模型适应特定用例**。

预训练模型是通过无监督学习开发的，这排除了需要大规模标记数据集的需求。微调模型可以利用预训练模型表示来显著**降低训练成本**和**提高模型性能**，与从头开始训练相比 [1]。

> [**微调大型语言模型（LLMs）**](https://towardsdatascience.com/fine-tuning-large-language-models-llms-23473d763b91)

将训练过程分为多个阶段导致了今天最先进的 Transformer 模型，如 GPT-4o、Claude 和 Llama 3.2。这也**使得人工智能的民主化成为可能**，因为昂贵的模型预训练工作可以由专业的研究实验室完成，然后他们可以将这些模型公开供微调使用。

## **BERT**

虽然模型微调在 ChatGPT 发布后获得了巨大的关注，但它至少自 2015 年以来（至少）就存在了 [2]。专门为微调开发的早期语言模型之一是谷歌的 BERT 模型，该模型在两个无监督任务上进行了预训练：**1) 遮蔽语言建模（MLM）** 和 **2) 下一个句子预测** [1]。

**MLM**预训练任务包括**预测序列中任意掩码的单词**。这与限制在序列末尾预测单词的因果语言模型形成对比。因此，MLM 使得模型能够利用更多上下文（即掩码单词之前和之后的文本）来做出预测 [1]。

**下一句预测**对于需要理解两个句子之间关系的下游任务（例如，问答和语义相似度）非常重要。这是通过使用特殊输入标记来区分句子预测任务和 MLM [1] 实现的。

这些预训练任务使得 BERT 能够在广泛的任务上进行微调，例如情感分析、句子相似度、问答、命名实体识别、常识推理等 [1]。

## **文本分类**

许多上述提到的任务（例如情感分析、句子相似度、命名实体识别）属于**文本分类**的范畴，即**为输入文本序列分配标签**。

文本分类有无数的实际应用，例如检测电子邮件中的垃圾邮件、对 IT 技术支持工单进行分类、检测有害或攻击性言论，以及分析客户评论的情感。尽管这些任务在实践上非常不同，但从技术角度来看，它们的实现几乎相同。

## **示例代码：微调 BERT 以识别钓鱼 URL**

在这里，我们将通过一个 BERT 微调示例来演示如何分类钓鱼 URL。我们将使用 Hugging Face (HF) hub 上免费提供的 [bert-base-uncased](https://huggingface.co/google-bert/bert-base-uncased) 模型。

模型包含 1.1 亿个参数，我们将只训练其中的一小部分。因此，这个**示例应该可以在大多数消费级硬件上轻松运行（无需 GPU）**。

微调后的模型也可在 [HF hub](https://huggingface.co/shawhin/bert-phishing-classifier_teacher) 上找到，并且一个示例笔记本可在 [GitHub](https://github.com/ShawhinT/YouTube-Blog/blob/main/LLMs/model-compression/0_train-teacher.ipynb) 上找到。

* * *

我们将首先导入一些有用的库。

```py
from datasets import DatasetDict, Dataset
from transformers import AutoTokenizer, AutoModelForSequenceClassification, 
                         TrainingArguments, Trainer
import evaluate
import numpy as np
from transformers import DataCollatorWithPadding
```

接下来，我们将加载训练数据集。它由 3,000 个文本-标签对组成，分为 70-15-15 的训练-测试-验证分割。数据最初来自 [这里](https://www.kaggle.com/datasets/taruntiwarihp/phishing-site-urls/data)（开放数据库许可）。

```py
dataset_dict = load_dataset("shawhin/phishing-site-classification")
```

Transformer 库使得**加载和适应预训练模型**变得非常简单。以下是 BERT 模型的示例。

```py
# define pre-trained model path
model_path = "google-bert/bert-base-uncased"

# load model tokenizer
tokenizer = AutoTokenizer.from_pretrained(model_path)

# load model with binary classification head
id2label = {0: "Safe", 1: "Not Safe"}
label2id = {"Safe": 0, "Not Safe": 1}
model = AutoModelForSequenceClassification.from_pretrained(model_path, 
                                                           num_labels=2, 
                                                           id2label=id2label, 
                                                           label2id=label2id,)
```

当我们加载这样的模型时，所有参数默认都会被设置为可训练。然而，训练所有 1.1 亿个参数将非常耗费计算资源，并且可能是不必要的。

相反，我们可以冻结大多数模型参数，**只训练模型的最后一层和分类头**。

```py
# freeze all base model parameters
for name, param in model.base_model.named_parameters():
    param.requires_grad = False

# unfreeze base model pooling layers
for name, param in model.base_model.named_parameters():
    if "pooler" in name:
        param.requires_grad = True
```

接下来，我们需要**预处理我们的数据**。这包括两个关键操作：将 URL 进行分词（即，将它们转换为整数）以及截断它们。

```py
# define text preprocessing
def preprocess_function(examples):
    # return tokenized text with truncation
    return tokenizer(examples["text"], truncation=True)

# preprocess all datasets
tokenized_data = dataset_dict.map(preprocess_function, batched=True)
```

另一个重要步骤是创建一个**数据合并器**，在训练过程中动态填充批处理中的标记序列，使它们具有相同的长度。我们可以用一行代码完成这个操作。

```py
# create data collator
data_collator = DataCollatorWithPadding(tokenizer=tokenizer)
```

在训练之前的一个最终步骤中，我们可以定义一个函数来计算一系列指标，帮助我们监控训练进度。在这里，我们将考虑模型准确率和 AUC。

```py
# load metrics
accuracy = evaluate.load("accuracy")
auc_score = evaluate.load("roc_auc")

def compute_metrics(eval_pred):
    # get predictions
    predictions, labels = eval_pred

    # apply softmax to get probabilities
    probabilities = np.exp(predictions) / np.exp(predictions).sum(-1, 
                                                                 keepdims=True)
    # use probabilities of the positive class for ROC AUC
    positive_class_probs = probabilities[:, 1]
    # compute auc
    auc = np.round(auc_score.compute(prediction_scores=positive_class_probs, 
                                     references=labels)['roc_auc'],3)

    # predict most probable class
    predicted_classes = np.argmax(predictions, axis=1)
    # compute accuracy
    acc = np.round(accuracy.compute(predictions=predicted_classes, 
                                     references=labels)['accuracy'],3)

    return {"Accuracy": acc, "AUC": auc}
```

现在，我们准备微调我们的模型。我们首先定义超参数和其他训练参数。

```py
# hyperparameters
lr = 2e-4
batch_size = 8
num_epochs = 10

training_args = TrainingArguments(
    output_dir="bert-phishing-classifier_teacher",
    learning_rate=lr,
    per_device_train_batch_size=batch_size,
    per_device_eval_batch_size=batch_size,
    num_train_epochs=num_epochs,
    logging_strategy="epoch",
    eval_strategy="epoch",
    save_strategy="epoch",
    load_best_model_at_end=True,
)
```

然后，我们将训练参数传递给一个训练类并训练模型。

```py
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=tokenized_data["train"],
    eval_dataset=tokenized_data["test"],
    tokenizer=tokenizer,
    data_collator=data_collator,
    compute_metrics=compute_metrics,
)

trainer.train()
```

下面的图表显示了训练结果。我们可以看到，随着每个 epoch 的增加，训练和验证损失单调递减，而准确率和 AUC 增加。

![训练结果。图片由作者提供](img/df168c42deec950c7290846b1aaed6b8.png)

训练结果。图片由作者提供。

作为最终测试，我们可以评估模型在独立验证数据上的性能，即未用于训练或设置超参数的数据。

```py
# apply model to validation dataset
predictions = trainer.predict(tokenized_data["validation"])

# Extract the logits and labels from the predictions object
logits = predictions.predictions
labels = predictions.label_ids

# Use your compute_metrics function
metrics = compute_metrics((logits, labels))
print(metrics)

# >> {'Accuracy': 0.889, 'AUC': 0.946}
```

***附加内容***：虽然与现代语言模型相比，一个 110M 参数的模型非常小，但我们可以使用[模型压缩技术](https://towardsdatascience.com/compressing-large-language-models-llms-9f406eea5b5e)来减少其计算需求。我在下面的文章中介绍了如何将模型的内存占用减少 7 倍。

> [**压缩大型语言模型（LLMs）**](https://towardsdatascience.com/compressing-large-language-models-llms-9f406eea5b5e)

## 结论

在训练从头开始训练的成本较低的情况下，微调预训练模型是一种强大的范式，可以开发出更好的模型。在这里，我们看到了如何使用 Hugging Face Transformers 库来使用 BERT 进行这一操作。

虽然示例代码是针对 URL 分类的，但它可以很容易地适应其他文本分类任务。

更多关于 LLMs 的信息 👇

> [**大型语言模型（LLMs）**](https://shawhin.medium.com/list/8e009ae3054c)

* * *

**我的网站**：[`www.shawhintalebi.com/`](https://www.shawhintalebi.com/)

[1] [BERT：用于语言理解的深度双向变换器预训练](https://arxiv.org/abs/1810.04805)

[2] [半监督序列学习](https://arxiv.org/abs/1511.01432)
