# 使用 LLMs 将下一个令牌预测转换为分类

> 原文：[`towardsdatascience.com/transforming-next-token-prediction-into-classification-with-llms-fb4f33a02637`](https://towardsdatascience.com/transforming-next-token-prediction-into-classification-with-llms-fb4f33a02637)

免费链接[链接](https://medium.com/towards-data-science/transforming-next-token-prediction-into-classification-with-llms-fb4f33a02637?sk=c5693c58c60d47d6a1846cbafffd1b8a)! 感谢并请享受阅读。 🙂

大型语言模型（LLMs），在大量互联网数据上训练，功能多样，可以执行各种自然语言任务。一个常见的应用是分类，这是一种监督学习任务，将主题分类到预定义的标签中。[零样本分类](https://huggingface.co/tasks/zero-shot-classification)和[少样本分类](https://huggingface.co/blog/few-shot-learning-gpt-neo-and-inference-api)已成为流行的技术，使 LLMs 能够在没有训练数据或仅有几个示例的情况下执行分类任务。然而，为了提高准确性，研究表明，通过使用精心制作的数据集微调指令可以改善 LLMs 的性能。

## 指令微调 LLMs

指令微调的常见做法是构建一个包含问答对的数据库。然后，使用这些对以监督方式进一步微调预训练的 LLMs。

您可以查看我之前的帖子了解这种方法。

> [**大型语言模型微调指南：使用 DeepSpeed、Ray 进行分布式并行训练**](https://medium.com/sage-ai/fine-tuning-large-language-models-a-guide-into-distributed-parallel-training-with-deepspeed-ray-784914926a17)

可选地，可以通过[直接偏好优化（DPO）](https://arxiv.org/abs/2305.18290)进一步改进性能，其中数据集被组织成偏好组合和不太理想的组合对。毫不奇怪，[排名靠前的开源 LLMs](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard)都是使用这些方法之一进行训练的。

## LLMs 是深度神经网络

直观地，这些方法利用了 LLMs 在“输入令牌，输出令牌”架构上操作的事实。在指令和偏好数据集中，文本对被转换为令牌。使用交叉熵损失和仅解码器自回归性质的 Transformer，其中标签令牌从输入令牌复制，但向右移动一位，更新 LLMs 的权重。

> 基本上，LLMs 是深度神经网络，并且可以修改它们的架构以用于分类任务。由于 LLMs 的复杂性，这可能会显得有些令人畏惧，但让我们从第一原理开始分析。LLMs 根据前文令牌进行下一个令牌预测。生成的令牌是模型词汇表中的一个令牌，从交叉熵损失操作的 logits 中选择为最高概率的令牌。

基于此，我们可以用分类标签替换词汇表吗？是的，我们可以！我们不再从词汇表中预测下一个标记，而是对给定先前上下文标记的分类任务预测类别。通过更改 LLMs 的头部，通常实现为`lm_head`，这是可行的。在文本生成中，`lm_head`的形状为`(嵌入维度，词汇表大小)`。对于分类，我们将其修改为`(嵌入维度，分类数量)`。

## 为分类任务训练 LLMs

### 加载模型和分词器

让我们进行一个实验来验证这种方法是否有效。首先，我们将从 HuggingFace 使用一个预训练的 LLM 及其分词器。在本研究中，我选择了一个轻量级的 38 亿参数模型，`microsoft/Phi-3-mini-4k-instruct`。

```py
from transformers import AutoModelForCausalLM, AutoTokenizer

model_name = "microsoft/Phi-3-mini-4k-instruct"
device_map = "auto"
trust_remote_code = True

model = AutoModelForCausalLM.from_pretrained(
model_name, device_map=device_map, trust_remote_code=trust_remote_code
)
tokenizer = AutoTokenizer.from_pretrained(model_name)
tokenizer.padding_side = "right"
tokenizer.pad_token = tokenizer.eos_token
tokenizer.add_eos_token = True
```

为了简化我们的分类实验，我们将选择一个二分类任务，知道我们可以在以后扩展到多个类别。对于二分类，类别数量为两个，因此`torch.nn.Linear(hidden_size, 2)`。`to("cuda:<number>")`函数指定了该层分配给哪个 GPU 机器。请确保此层分配给使用`device_map = "auto"`最初加载模型的同一设备。

### 修改 LLMs 头部

```py
# Modify and fine-tune the model
hidden_size = 3072
model.lm_head = torch.nn.Linear(hidden_size, 2).to("cuda:<number>")
```

另一个有趣的实验是决定哪些层需要微调。在这篇文章中，我将基于模型已经从所有其他层学习了标记的上下文意义的假设，专注于最后一个块的最后一个归一化层。这个层是`lm_head`之前的倒数第二层。

首先，我通过指定`param.requires_grad = False`来冻结所有层的权重。其次，我定位到最后一个块的最后一个归一化层，并将其权重设置为可调整的，通过设置`param.requires_grad = True`。HuggingFace 中的模型类允许使用点操作导航到任何层，如下面的代码片段所示。

```py
# Fine-tune only the last block and final normalization layer
for param in model.parameters():
    param.requires_grad = False

# Fine-tune only the final normalization layer
last_block = model.model.layers[-1].to("cuda:<number>")
final_norm = model.model.norm.to("cuda:<number>")

for param in final_norm.parameters():
    param.requires_grad = True
```

### 定义交叉熵损失

在我之前的文章中，我描述了`lm_head`的最重要的 logits 与句子的最后一个标记相关联。这是由于自注意力机制，最后一个标记具有来自所有先前上下文标记的注意力分数。因此，我们使用`logits[:, -1, :]`。

> [**GPTs 是否是好的嵌入模型**](https://towardsdatascience.com/are-gpts-good-embedding-models-28d8ef6f3f63)

```py
from torch.nn.functional import cross_entropy

def compute_loss_batch(input_tokens_batch, label_batch, model):
    input_tokens_batch = input_tokens_batch.to("cuda:<number>")
    label_batch = label_batch.to("cuda:<number>")
    logits = model(input_tokens_batch).logits[:, -1, :]
    loss = cross_entropy(logits, label_batch).to("cuda:<number>")
    return loss
```

### 准备数据集

数据集由两个列表组成：texts 和 labels。首先，我使用分词器将 texts 中的字符串转换为标记化 ID。分词器要么截断超过定义的最大长度的标记，要么在标记短于最大长度时填充标记。

```py
ecoding = tokenizer(
            text,
            add_special_tokens=True,
            max_length=self.max_length,
            padding='max_length',
            truncation=True,
            return_tensors='pt'
)
```

其次，我使用 torch 中的 DataLoader 对象迭代地提供数据以进行模型调整。BinaryClassification Dataset 对象继承自 torch 的 Dataset 对象，我们将此数据集加载到 DataLoader 对象中。

```py
class BinaryClassificationDataset(Dataset):
      pass

dataset = BinaryClassificationDataset(texts, labels, tokenizer, max_length)

# DataLoader
dataloader = DataLoader(dataset, batch_size=2, shuffle=True)
```

将步骤 1 和 2 结合起来，这就是完整的实现。我在主函数中提供了一个示例，展示了如何实例化 `BinaryClassificationDataset` 对象，创建一个 `DataLoader` 对象，并迭代生成数据。

```py
import torch
from torch.utils.data import Dataset, DataLoader
from transformers import AutoTokenizer

class BinaryClassificationDataset(Dataset):
    def __init__(self, texts, labels, tokenizer, max_length):
        self.texts = texts
        self.labels = labels
        self.tokenizer = tokenizer
        self.max_length = max_length

    def __len__(self):
        return len(self.texts)

    def __getitem__(self, idx):
        text = self.texts[idx]
        label = self.labels[idx]

        encoding = self.tokenizer(
            text,
            add_special_tokens=True,
            max_length=self.max_length,
            padding='max_length',
            truncation=True,
            return_tensors='pt'
        )

        input_ids = encoding['input_ids'].squeeze(0)  # Remove batch dimension
        attention_mask = encoding['attention_mask'].squeeze(0)  # Remove batch dimension

        return {
            'input_ids': input_ids.long(),
            'attention_mask': attention_mask.long(),
            'labels': torch.tensor(label, dtype=torch.long)
        }

# Example usage
if __name__ == "__main__":
    # Sample data
    texts = ["Hello, this is a sample sentence.", "Another sample text for classification."]
    labels = [0, 1]

    # Load tokenizer
    tokenizer = AutoTokenizer.from_pretrained(model_name)

    # Define dataset
    max_length = 128
    dataset = BinaryClassificationDataset(texts, labels, tokenizer, max_length)

    # DataLoader
    dataloader = DataLoader(dataset, batch_size=2, shuffle=True)

    # Iterate through the dataloader
    for batch in dataloader:
        input_ids = batch['input_ids']
        attention_mask = batch['attention_mask']
        labels = batch['labels']

        print("Input IDs:", input_ids)
        print("Attention Mask:", attention_mask)
        print("Labels:", labels) 
```

### 训练模型

在定义损失函数和准备数据集之后，我们可以开始训练模型。`compute_loss_data_loader` 将 `losses` 初始化为 0。给定一个指定的批次数量 `num_batches`，我们使用 `compute_loss_batch` 函数计算每个批次的损失。批处理数据通过 `DataLoader` 对象迭代地提供给 `compute_loss_batch` 函数，并且损失在每个迭代中累积。为了确保可重复性，我使用了 `torch.manual_seed(1234)`。在这个实验中，我实现了 0.68 的损失。

```py
def compute_loss_data_loader(data_loader, model, num_batches=2):
    losses = 0
    if len(data_loader) == 0:
        return "Please provide dataset, data loader is empty."
    else:
        num_batches = min(num_batches, len(data_loader))
        print(f"compute loss using {num_batches} batches")
    for index, batch in enumerate(data_loader):
        if index < num_batches:
            loss = compute_loss_batch(
              batch["input_ids"], batch["labels"], model
            )
            losses += loss.item()
    return total_loss / num_batches

torch.manual_seed(1234)
with torch.no_grad():
    train_loss = compute_loss_data_loader(dataloader, model, num_batches=2)
```

## 权衡

令人兴奋的是，我们可以通过第一性原理推理，将变压器从下一个标记预测重新用于分类预测。有利的一面是，预训练的变压器模型捕捉到了丰富的语言模式表示。然而，尽管模型轻量，它仍然有 38 亿个参数。读者应该意识到准确性和训练以及推理吞吐量（即每秒生成的标记数）之间的权衡。我建议从一个较小的模型作为基准开始。例如，你可以使用 `[distilbert-base-uncased](https://huggingface.co/distilbert/distilbert-base-uncased)` 模型，它有 6700 万个参数。或者，你也可以尝试其他更传统的机器学习模型，例如 [XGBoost](https://xgboost.readthedocs.io/en/stable/get_started.html)。

## 结论

在这篇博客文章中，我展示了如何使用第一性原理将下一个标记预测的问题转化为分类标签预测。我希望这个演示能让你掌握解开 LLMs 复杂架构的知识，并将相同的概念应用到你的特定领域问题中。需要注意的是，变压器可能不是每个分类任务的优化解决方案，你应该训练和评估你的数据与其他较小的模型。感谢阅读，祝您学习愉快！
