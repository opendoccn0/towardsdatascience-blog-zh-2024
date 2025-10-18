# HuggingFace 中的多选题问答

> 原文：[`towardsdatascience.com/multichoice-question-answering-in-huggingface-96f61eb88d18`](https://towardsdatascience.com/multichoice-question-answering-in-huggingface-96f61eb88d18)

![图片来自 unsplash.com](img/b9585d4972759e558c2c2be9be0478a1.png)

图片来自 unsplash.com

自然语言处理技术在**问答（QA）任务**上展现出巨大的能力。在这篇文章中，我们利用 HuggingFace 库来应对多项选择题问答挑战。

> 具体来说，**我们使用 Trainer API 在多选题数据集上微调预训练的 BERT 模型**。这允许将预训练 BERT 的强大双向表示适应我们的目标任务。通过添加**分类头**，模型学习有助于确定每个问题中正确选项的文本模式。**然后我们使用保留的测试集的准确率来评估性能**。

Transformer 框架允许快速尝试不同的模型架构、分词器选项和训练方法。在本分析中，我们展示了通过 HuggingFace Transformers 实现多项选择题问答的竞争性能的逐步配方。

## 第一步：安装和导入库

第一步是安装和导入库。使用以下`pip install`命令安装库：

```py
!pip install datasets transformers[torch] --quiet
```

然后导入必要的库：

```py
import numpy as np
import pandas as pd
import os
import json
import torch
import torch.nn as nn
from torch.utils.data import Dataset, DataLoader

from transformers.modeling_outputs import SequenceClassifierOutput
from transformers import (
    AutoTokenizer,
    Trainer,
    TrainingArguments,
    set_seed,
    DataCollatorWithPadding,
    DefaultDataCollator
)
from datasets import load_dataset, load_metric
from dataclasses import dataclass, field
from typing import Optional, Union
```

## 第二步：加载数据集

在第二步中，我们加载训练和测试数据集。我们使用[codah 数据集](https://huggingface.co/datasets/codah)，该数据集可用于商业用途，并经"odc-by"[1]许可。

```py
from datasets import load_dataset

codah = load_dataset("codah", "codah")
```

![图片由作者提供](img/348ad77fc28fab464d285b1b1cfb18dc.png)

图片由作者提供

```py
def update_columns(example):
    example['question'] = example['question_propmt']
    example['answer'] = example['candidate_answers'][example['correct_answer_idx']]
    example['choice_list'] = example['candidate_answers']
    example['label'] = example['correct_answer_idx']
    return example

codah_processed = codah['train'].map(update_columns)
codah_processed = codah_processed.remove_columns(['id','question_category','question_propmt','candidate_answers', 'correct_answer_idx'])
```

我们在上面的代码片段中处理数据集，使其只有四列：问题、答案、选择列表和标签。

让我们看看训练数据的第一行：

```py
{'question': 'I am always very hungry before I go to bed. I am',
 'answer': 'tempted to snack when I feel this way.',
 'choice_list': ['concerned that this is an illness.',
  'glad that I do not have a kitchen.',
  'fearful that there are monsters under my bed.',
  'tempted to snack when I feel this way.'],
 'label': 3}
```

如上图所示，训练数据有以下列：

1.  question：这是问题。

1.  answer：这是问题的答案选项。

1.  choice_list：这是一个包含干扰项和答案的列表。

1.  label：这是选择列表中答案的索引

让我们用 10%的数据作为测试数据集：

```py
codah_split = codah_processed.train_test_split(test_size=0.1)
```

![图片由作者提供](img/0143f1846f5f480adf8ce2e6e571f396.png)

图片由作者提供

我们将使用测试数据集来**预测**正确的选择。

### 创建训练-验证数据集：

让我们将训练数据分割以创建一些验证数据集。我们将训练数据分割为 90%的训练数据和 10%的验证数据。为此，我们使用`train-test-split`函数并传递一个分割比率。

```py
 dataset = codah_split['train'].train_test_split(test_size=0.1)
train_dataset = dataset['train']
validation_dataset = dataset['test']
test_dataset = codah_split['test']
```

## 第三步：设置参数

在 HuggingFace 中微调模型时，我们需要设置 3 种主要类型的参数：

1.  **模型参数**：这些配置模型架构本身。例如：

+   model_name_or_path – 从 Hub 获取的预训练模型名称

+   num_labels – 输出标签的数量

+   cache_dir – 预训练模型的缓存位置

**2. 数据参数**：这些配置输入数据及其处理方式。例如：

+   train_file/validation_file/test_file – 分割的文件名

+   max_seq_length – 截断输入序列

+   让我们从上面的类中实例化：

**3. 训练参数**：这些确定训练行为。例如：

+   output_dir – 保存模型检查点的位置

+   num_train_epochs – 训练的轮数

+   per_device_train_batch_size – 训练批次大小

正确配置这三个类别的参数对于有效地训练 HuggingFace 模型至关重要。

```py
@dataclass
class ModelArguments:
    """
    Arguments pertaining to which model/config/tokenizer we are going to fine-tune from.
    """

    model_name_or_path: str = field(
        metadata={"help": "Path to pretrained model or model identifier from huggingface.co/models"}
    )
    config_name: Optional[str] = field(
        default=None, metadata={"help": "Pretrained config name or path if not the same as model_name"}
    )
    tokenizer_name: Optional[str] = field(
        default=None, metadata={"help": "Pretrained tokenizer name or path if not the same as model_name"}
    )
    cache_dir: Optional[str] = field(
        default=None,
        metadata={"help": "Where do you want to store the pretrained models downloaded from huggingface.co"},
    )
    use_fast_tokenizer: bool = field(
        default=True,
        metadata={"help": "Whether to use one of the fast tokenizer (backed by the tokenizers library) or not."},
    )
    model_revision: str = field(
        default="main",
        metadata={"help": "The specific model version to use (can be a branch name, tag name or commit id)."},
    )
    token: str = field(
        default=None,
        metadata={
            "help": (
                "The token to use as HTTP bearer authorization for remote files. If not specified, will use the token "
                "generated when running `huggingface-cli login` (stored in `~/.huggingface`)."
            )
        },
    )
    use_auth_token: bool = field(
        default=None,
        metadata={
            "help": "The `use_auth_token` argument is deprecated and will be removed in v4.34\. Please use `token` instead."
        },
    )
    trust_remote_code: bool = field(
        default=False,
        metadata={
            "help": (
                "Whether or not to allow for custom models defined on the Hub in their own modeling files. This option"
                "should only be set to `True` for repositories you trust and in which you have read the code, as it will "
                "execute code present on the Hub on your local machine."
            )
        },
    )
```

让我们从上面的类中实例化：

```py
model_args = ModelArguments(model_name_or_path='bert-base-uncased', tokenizer_name='bert-base-uncased', cache_dir='./', use_fast_tokenizer=True)
```

接下来，我们加载 DataTrainingArguments；这些参数与我们将要输入模型进行训练和评估的数据相关。

```py
@dataclass
class DataTrainingArguments:
    """
    Arguments pertaining to what data we are going to input our model for training and eval.
    """

    train_file: Optional[str] = field(default=None, metadata={"help": "The input training data file (a text file)."})

    validation_file: Optional[str] = field(
        default=None,
        metadata={"help": "An optional input evaluation data file to evaluate the perplexity on (a text file)."},
    )
    overwrite_cache: bool = field(
        default=False, metadata={"help": "Overwrite the cached training and evaluation sets"}
    )
    preprocessing_num_workers: Optional[int] = field(
        default=None,
        metadata={"help": "The number of processes to use for the preprocessing."},
    )
    max_seq_length: Optional[int] = field(
        default=None,
        metadata={
            "help": (
                "The maximum total input sequence length after tokenization. If passed, sequences longer "
                "than this will be truncated, sequences shorter will be padded."
            )
        },
    )
    pad_to_max_length: bool = field(
        default=False,
        metadata={
            "help": (
                "Whether to pad all samples to the maximum sentence length. "
                "If False, will pad the samples dynamically when batching to the maximum length in the batch. More "
                "efficient on GPU but very bad for TPU."
            )
        },
    )
    max_train_samples: Optional[int] = field(
        default=None,
        metadata={
            "help": (
                "For debugging purposes or quicker training, truncate the number of training examples to this "
                "value if set."
            )
        },
    )
    max_eval_samples: Optional[int] = field(
        default=None,
        metadata={
            "help": (
                "For debugging purposes or quicker training, truncate the number of evaluation examples to this "
                "value if set."
            )
        },
    )
```

我们也从这个类中实例化：

```py
data_args = DataTrainingArguments(train_file=train_dataset, validation_file=validation_dataset,
                      max_train_samples=len(train_dataset), max_eval_samples = len(validation_dataset))
```

接下来，我们从 HuggingFace 实例化 TrainingArguments 类。我们不需要定义这个类，因为它已经在 HuggingFace 中存在。

```py
model_name = model_args.model_name_or_path.split("/")[-1]

training_args = TrainingArguments(
    f"{model_name}-finetuned-demo",
    evaluation_strategy = "epoch",
    learning_rate=5e-5,
    per_device_train_batch_size=4,
    per_device_eval_batch_size=4,
    num_train_epochs=1,
    weight_decay=0.01,
    do_train = True,
    do_eval = True,
    do_predict = True
)
```

## 第四步：加载分词器

我们从 `AutoTokenizer.from_pretrained` 函数中加载一个预训练的分词器来对数据集进行编码。

```py
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained(model_args.tokenizer_name, use_fast=model_args.use_fast_tokenizer)

print(tokenizer)
```

```py
BertTokenizerFast(name_or_path='bert-base-uncased', vocab_size=30522, model_max_length=512, is_fast=True, padding_side='right', truncation_side='right', special_tokens={'unk_token': '[UNK]', 'sep_token': '[SEP]', 'pad_token': '[PAD]', 'cls_token': '[CLS]', 'mask_token': '[MASK]'}, clean_up_tokenization_spaces=True),  added_tokens_decoder={
 0: AddedToken("[PAD]", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
 100: AddedToken("[UNK]", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
 101: AddedToken("[CLS]", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
 102: AddedToken("[SEP]", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
 103: AddedToken("[MASK]", rstrip=False, lstrip=False, single_word=False, normalized=False, special=True),
}
```

一旦我们打印出分词器，我们就可以看到分词器的规范和特性，例如词汇表的大小、最大上下文长度等。

### 现在，让我们对数据进行分词

注意，每个示例都包含一个问题，它是一个字符串，以及一个 `choice_list`，它是一个列表。分词器只能接收字符串对象，不能接收列表。让我们看看数据的一些示例：

```py
c = 0
for row in train_df[['question','choice_list']].values:
  c += 1
  print(row[0])
  for i, choice in enumerate(row[1]):
    print(str(i+1)+") "+choice)
  print("------------------------------------------")
  if c > 3:
    break
```

```py
Mr. and Mrs. Mustard have six daughters and each daughter has one brother. But there are only 9 people in the family, how is that possible?
1) Some daughters get married and have their own family.
2) Each daughter shares the same brother.
3) Some brothers were not loved by family and moved away.
4) None of above.
------------------------------------------
The six daughters of Mr. and Mrs. Mustard each have one brother. However, the family only consists of nine people; how is that possible?
1) Some brothers were not loved by family and moved away.
2) Some daughters get married and have their own family.
3) Each daughter shares the same brother.
4) None of above.
------------------------------------------
A chess team has five players, and each player has one coach. But there are only six participants in the team. How is that possible?
1) Each player shares the same coach.
2) Some players are backups and not allowed to play.
3) Some coaches get a raise.
4) None of above.
------------------------------------------
A woman shoots her husband. Then she holds him underwater for over 5 minutes. Finally, she hangs him. But 5 minutes later, they both go out and enjoy a wonderful dinner together. How can this be?
1) The woman gets arrested for murder after dinner.
2) The woman gets a new partner.
3) The woman was a photographer. She shot a picture of her husband, developed it, and hung it up to dry.
4) None of above.
------------------------------------------
```

为了对每个示例进行分词，我们必须将问题重复四次，并将其与每个选项一起发送到分词器。为了开始，让我们对一个问题和一个选项进行分词：

```py
# To just tokenize one question and one choice:

print(validation_dataset[0]['question'])
print(validation_dataset[0]['choice_list'])

tokenizer(validation_dataset[0]['question'], validation_dataset[0]['choice_list'][0])
```

我们将得到以下结果：

```py
Some months' names contain eight letters, while others only contain five. Which month has three?
['August.', 'They all do.', 'June.', 'None of above.']
{'input_ids': [101, 2070, 2706, 1005, 3415, 5383, 2809, 4144, 1010, 2096, 2500, 2069, 5383, 2274, 1012, 2029, 3204, 2038, 2093, 1029, 102, 2257, 1012, 102], 'token_type_ids': [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1], 'attention_mask': [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]}
```

现在，让我们对一个问题和它的所有四个选项进行分词。由于问题有四个选项，我们必须将问题重复四次。我们将问题放在一个包含问题四次的列表中，并将选项放在一个长度为四的列表中。

```py
# To tokenize one question and all its choices:

repeated_question = [validation_dataset[0]['question']]*4
tokenizer(repeated_question, validation_dataset[0]['choice_list'])
```

我们得到以下结果：

```py
{'input_ids': [[101, 2070, 2706, 1005, 3415, 5383, 2809, 4144, 1010, 2096, 2500, 2069, 5383, 2274, 1012, 2029, 3204, 2038, 2093, 1029, 102, 2257, 1012, 102], [101, 2070, 2706, 1005, 3415, 5383, 2809, 4144, 1010, 2096, 2500, 2069, 5383, 2274, 1012, 2029, 3204, 2038, 2093, 1029, 102, 2027, 2035, 2079, 1012, 102], [101, 2070, 2706, 1005, 3415, 5383, 2809, 4144, 1010, 2096, 2500, 2069, 5383, 2274, 1012, 2029, 3204, 2038, 2093, 1029, 102, 2238, 1012, 102], [101, 2070, 2706, 1005, 3415, 5383, 2809, 4144, 1010, 2096, 2500, 2069, 5383, 2274, 1012, 2029, 3204, 2038, 2093, 1029, 102, 3904, 1997, 2682, 1012, 102]], 'token_type_ids': [[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1], [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1]], 'attention_mask': [[1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1], [1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1]]}
```

现在，我们将为数据集中的所有示例进行复制。我们创建两个列表：

1.  first_sentences：包含每个问题重复四次。

1.  second_sentences：包含所有问题的选项

```py
# repeat each question four times, add it to first_sentences list
examples = validation_dataset
first_sentences = []
for example in examples:
  for i in range(4):
    first_sentences.append(example['question'])

# add choices to second_sentences list
second_sentences = []
for example in validation_dataset:
  for choice in example['choice_list']:
    second_sentences.append(choice)
```

作为合理性检查，我们检查以确保 first_sentences 和 second_sentences 的长度相同：

```py
print(len(first_sentences), len(second_sentences))
# prints 204, 204 -> this makes sense since validation data was 51 rows.
```

现在我们将它们传递给分词器：

```py
# Tokenize
max_seq_length = tokenizer.model_max_length

tokenized_examples = tokenizer(first_sentences, second_sentences, truncation=True, max_length=max_seq_length)
```

`tokenized_examples` 有以下键：

```py
dict_keys(['input_ids', 'token_type_ids', 'attention_mask'])
```

`tokenized_examples['input_ids']`是一个列表的列表，即[[],[],[],[],[],……,[]]。原因是我们将数据作为`first_sentences, second_sentences`传递。`first_sentences[i], second_sentences[i]`中的每个句子都被分词成一个 input_ids 的列表，例如`[101, 2070, 2706, 1005, 3415, 5383, 2809, 4144, 1010, ...]`。我们已经失去了哪个 input_ids 列表属于一个问题结构。为了恢复结构，我们需要将 input_ids 列表还原为列表的列表。这样，我们将它恢复到属于一个问题的一组多个选择。总结来说，我们将它从 input_ids = [ [],[],[],[],[],……[] ]转换为 input_ids = [ [ [],[],[],[] ], [ [],[],[],[] ], …….]。

为了还原，我们执行以下操作：

```py
dic = {'input_ids':[], 'token_type_ids':[], 'attention_mask':[]}

for k, v in tokenized_examples.items():
    for i in range(0, len(v), 4):
        dic[k].append(v[i:i+4])
```

### 将所有内容组合起来用于分词器

我们将上面讨论的所有代码放入一个名为`preprocess_function`的函数中，然后对训练、验证和测试数据调用它。

```py
max_seq_length = tokenizer.model_max_length

def preprocess_function(examples):
    # replicating first sentences 4 times
    first_sentences = []
    for q in examples['question']:
      for i in range(4):
        first_sentences.append(q)

    # putting all choices in a list
    second_sentences = []
    for choice_list in examples['choice_list']:
      for choice in choice_list:
        second_sentences.append(choice)

    # Tokenize
    tokenized_examples = tokenizer(first_sentences, second_sentences, truncation=True, max_length=max_seq_length)

    # Un-flatten
    dic = {'input_ids':[], 'token_type_ids':[], 'attention_mask':[]}

    for k, v in tokenized_examples.items():
        for i in range(0, len(v), 4):
            dic[k].append(v[i:i+4])

    return dic

encoded_train = train_dataset.map(preprocess_function, batched=True, remove_columns=['id', 'question', 'answer', 'choice_list'])
encoded_validation = validation_dataset.map(preprocess_function, batched=True, remove_columns=['id', 'question', 'answer', 'choice_list'])
encoded_test = test_dataset.map(preprocess_function, batched=True, remove_columns=['question', 'choice_list'])
```

并且训练数据集的编码如下所示：

![作者提供的图像](img/9bf13c28752c3bc76622babdc4f48714.png)

作者提供的图像

让我们看看验证数据集中几个示例的 input_ids：

```py
for item in encoded_validation[0]['input_ids']:
  print(len(item))
```

```py
24
26
24
26
```

如我们所见，input_ids 的长度并不相同，有的为 24，有的为 25，有的为 26。我们需要数据收集器来填充它们。

## 第五步：通过数据收集器填充数据

以编码训练数据集中的单个输入项为例。它如下所示：

{ label:1, input_ids:[ [],[],[],[] ], attention_mask:[ [],[],[],[] ] }.

*这是一个列表的列表。但是数据收集器与项目列表一起工作。* *类似于在分词器中，每个项目都必须是一个字符串，在数据收集器中，每个项目都必须是一个列表。* 因此，我们必须**扁平化**输入到以下格式：

{input_ids: [], attention_mask:[]},

{input_ids: [], attention_mask:[]},

{input_ids: [], attention_mask:[]},

{input_ids: [], attention_mask:[]}

因此，我们将扁平化，然后填充，然后还原，以将多选结构恢复到数据中。我们将在验证数据集上展示它：

```py
## flatten: convert  {input_ids: [[],[],[],[]], attention_mask:[[],[],[],[]]} to
## {input_ids: [], attention_mask:[]}, {input_ids: [], attention_mask:[]}, {input_ids: [], attention_mask:[]}, {input_ids: [], attention_mask:[]}

features = encoded_validation

accepted_keys = ["input_ids", "attention_mask", "label", "token_type_ids"]
features = [{k: v for k, v in encoded_validation[i].items() if k in accepted_keys} for i in range(len(features))]
labels = [feature.pop('label') for feature in features]

## to flatten:
flattened_features = []
for feature in features:
    for i in range(4):
        dic = {}
        for k,v in feature.items():
            dic[k] =v[i]
        flattened_features.append(dic)
```

现在`flatten_features`是一个字典列表，其中每个字典是{input_ids: [], attention_mask:[]}。然后我们填充序列。

```py
'''
max_length=None mean that the sequences will not be truncated at all.
The sequences will only be padded to match the longest sequence in the batch, but not truncated to a fixed length.
'''

batch = tokenizer.pad(
            encoded_inputs=flattened_features,
            padding=True,
            max_length=None,
            pad_to_multiple_of=None,
            return_tensors="pt",
        )
```

扁平化批次具有以下形状：

![扁平化批次 – 作者提供的图像](img/307f7f661e5c9b7699995ae7c983d0c2.png)

扁平化批次 – 作者提供的图像

现在我们已经形成了填充的批次，我们将它还原到原始形状：

```py
# Un-flatten
batch_size = len(encoded_validation)
num_choices = 4
batch = {k: v.view(batch_size, num_choices, -1) for k, v in batch.items()}
```

这导致新的形状：

![还原批次 – 作者提供的图像](img/d83ae4990ac0667970ad15f22fae934b.png)

还原批次 – 作者提供的图像

### 将它们组合起来用于数据收集器

```py
from dataclasses import dataclass
from transformers.tokenization_utils_base import PreTrainedTokenizerBase, PaddingStrategy
from typing import Optional, Union
import torch

@dataclass
class DataCollatorForMultipleChoice:
    """
    Data collator that will dynamically pad the inputs for multiple choice received.
    """

    tokenizer: PreTrainedTokenizerBase

    '''
    Union indicates that the padding parameter accepts multiple different types. Union combines several types into one.
    This is a list of allowable types for the padding parameter. It can be a boolean, string, or an instance of PaddingStrategy.
    The default parameter is set to True
    '''
    padding: Union[bool, str, PaddingStrategy] = True

    max_length: Optional[int] = None
    pad_to_multiple_of: Optional[int] = None

    def __call__(self, features):
        flag = False
        if 'label' in features[0].keys():
          flag = True
          labels = [feature.pop("label") for feature in features]

        batch_size = len(features)
        num_choices = len(features[0]["input_ids"])

        flattened_features = [[{k: v[i] for k, v in feature.items()} for i in range(num_choices)] for feature in features]

        flattened_features = sum(flattened_features, [])

        batch = self.tokenizer.pad(
            flattened_features,
            padding=self.padding,
            max_length=self.max_length,
            pad_to_multiple_of=self.pad_to_multiple_of,
            return_tensors="pt",
        )

        # Un-flatten
        batch = {k: v.view(batch_size, num_choices, -1) for k, v in batch.items()}
        # Add back labels
        if flag:
          batch["labels"] = torch.tensor(labels, dtype=torch.int64)
        return batch
```

## 第六步：模型和训练

让我们通过`AutoModelForMultipleChoice` [2]加载模型。

```py
from transformers import AutoModelForMultipleChoice, TrainingArguments, Trainer

model = AutoModelForMultipleChoice.from_pretrained(model_args.model_name_or_path)
```

然后，我们计算准确度指标：

```py
import numpy as np

def compute_metrics(eval_predictions):
    predictions, label_ids = eval_predictions
    preds = np.argmax(predictions, axis=1)
    return {"accuracy": (preds == label_ids).astype(np.float32).mean().item()}
```

然后，我们初始化训练器对象：

```py
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=encoded_train,
    eval_dataset=encoded_validation,
    tokenizer=tokenizer,
    data_collator=DataCollatorForMultipleChoice(tokenizer),
    compute_metrics=compute_metrics,
)
```

然后调用训练：

```py
# Training

train_result = trainer.train()
trainer.save_model() # Saves the tokenizer too for easy upload

metrics = train_result.metrics

max_train_samples = (
            data_args.max_train_samples if data_args.max_train_samples is not None else len(train_dataset)
        )
metrics["train_samples"] = min(max_train_samples, len(train_dataset))

trainer.log_metrics("train", metrics)
trainer.save_metrics("train", metrics)
trainer.save_state()
```

这是训练一个 epoch 后我们得到的表现：

![作者提供的图像](img/7fd957bfc1409bf95578b67ca7802431.png)

作者提供的图像

并且`train_result`如下所示：

```py
TrainOutput(global_step=114, training_loss=0.7121551245973822, metrics={'train_runtime': 30.786, 'train_samples_per_second': 14.812, 'train_steps_per_second': 3.703, 'total_flos': 84326336103936.0, 'train_loss': 0.7121551245973822, 'epoch': 1.0, 'train_samples': 456})
```

### 在验证数据集上的评估：

接下来，让我们在验证数据集上评估我们的模型。

```py
# Evaluation
if training_args.do_eval:

    metrics = trainer.evaluate()
    max_eval_samples = data_args.max_eval_samples if data_args.max_eval_samples is not None else len(encoded_validation)
    metrics["eval_samples"] = min(max_eval_samples, len(encoded_validation))

    trainer.log_metrics("eval", metrics)
    trainer.save_metrics("eval", metrics)
```

结果如下：

![评估结果 - 图像由作者提供](img/8fd555fcb5242cd0cc9d91c97438ff98.png)

评估结果 - 图像由作者提供

我们看到评估准确率为 96%，损失为 0.2646。接下来，让我们在测试数据集上预测标签。

### 测试数据集的预测：

记住，我们的测试数据存储在 `test_df` 数据框中，我们使用标记器对其进行编码。我们将使用 `encoded_test` 数据集来预测标签。

```py
test_results = trainer.predict(encoded_test)

argmax_idxs = np.argmax(test_results[0], axis=1)
```

`argmax_idxs` 包含所有问题的预测选择的索引：

![图像由作者提供](img/9eb5613dde2bb3d2a042356e53e25642.png)

图像由作者提供

让我们根据预测的索引选择正确的选项：

```py
test_df['predicted_index'] = argmax_idxs

def get_answer(choice_list, predicted_index):
  return choice_list[predicted_index]

test_df['predicted_answer'] = test_df.apply(lambda row: get_answer(row['choice_list'], row['predicted_index']), axis=1 )
```

因此，`test_df` 的外观如下：

![测试数据集的预测选择 - 图像由作者提供](img/fb53d27a2339ccf3974c41965b18d288.png)

测试数据集的预测选择 - 图像由作者提供

## 结论

在这篇文章中，我们探讨了 HuggingFace 的多选题回答。我们标记了一个数据集，并通过标记器和数据收集器传递它。我们回顾了每个模块的数据格式。然后我们使用训练器 API 训练了一个模型，并使用验证数据对其进行评估。最后，我们使用训练好的模型预测了测试数据的正确选择。

* * *

如果您有任何问题或建议，请随时联系我：邮箱：[[email protected]](/cdn-cgi/l/email-protection) 领英：[`www.linkedin.com/in/minaghashami/`](https://www.linkedin.com/in/minaghashami/)

## 参考文献

1.  Codah 数据集：[`huggingface.co/datasets/codah`](https://huggingface.co/datasets/codah)

1.  HuggingFace 多选题：[`huggingface.co/docs/transformers/tasks/multiple_choice`](https://huggingface.co/docs/transformers/tasks/multiple_choice)
