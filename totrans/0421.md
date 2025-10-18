# 微调 Llama 3.2 以在目标任务上实现强大性能

> 原文：[`towardsdatascience.com/fine-tune-llama-3-2-for-powerful-performance-in-targeted-domains-8c4fccef93dd`](https://towardsdatascience.com/fine-tune-llama-3-2-for-powerful-performance-in-targeted-domains-8c4fccef93dd)

在这篇文章中，我将讨论如何在本地运行[Llama 3.2](https://ai.meta.com/blog/llama-3-2-connect-2024-vision-edge-mobile-devices/)并微调模型以增加其在特定任务上的性能。与大型语言模型一起工作已经成为任何数据科学家或机器学习工程师工作中的一个关键部分，微调大型语言模型可以显著提高语言模型的能力。因此，这篇文章将向您展示如何微调 Llama3.2 以在目标领域内提高其性能。

![这篇文章将向您展示如何与 Llama3.2 一起工作并进行微调，以更好地解决特定领域的问题。图片由 ChatGPT 提供。](img/972fc46374822887990508da8ca263dc.png)

这篇文章将向您展示如何与 Llama3.2 一起工作并进行微调，以更好地解决特定领域的问题。图片由 ChatGPT 提供。

## 动机

我写这篇文章的动机是我想花更多的时间在工作大型语言模型上，并找出如何有效地利用它们。有效地利用大型语言模型有很多选择，例如[提示调整](https://www.datacamp.com/tutorial/understanding-prompt-tuning)、[RAG 系统](https://blogs.nvidia.com/blog/what-is-retrieval-augmented-generation/)或[函数调用](https://platform.openai.com/docs/guides/function-calling)。然而，微调模型也是一个有效的选择，尽管它比我的三个选项需要更多的努力。微调大型语言模型需要强大的 GPU、训练数据，可能需要大量的手动工作，以及设置训练脚本。幸运的是，然而，[Unsloth 库](https://unsloth.ai/)让微调变得简单得多，这正是我在这篇文章中将要使用的包。

文章的目标是向您展示如何设置训练运行以微调 Llama 3.2，这可以帮助您用大型语言模型解决更复杂的问题。总的来说，我坚信微调大型语言模型，因为我认为一个更专业的模型（如微调模型）应该在其专业领域内持续优于一个更通用的模型（如 GPT-4o）。这为在特定领域内创建高性能、专业的模型打开了可能性，这有助于进一步从利用大型语言模型中提取价值。

为了在这篇文章中处理一个特定示例，我将生成一个用于微调 Llama3.2 的数据集，并对其提示提供简洁的答案。这将是一个简单的任务，您可以在较小的 GPU 上进行微调（例如，我使用的是配备 6GB VRAM 的 GTX1660 super，一次训练会话需要 1.5 小时）。这将帮助您在增加实验规模以创建更强大的微调模型之前，在小规模上测试大型语言模型的微调。

## 目录

· 动机 · 目录 · 关于从 Windows 运行的一些说明 ∘ 确保 NVIDIA 驱动程序可用 ∘ 安装 C 编译器 ∘ 安装 Python-dev 环境 · 创建数据集 · 设置训练脚本来微调 Llama 3.2 · 测试模型 ∘ 执行推理 ∘ 比较结果 · 结论

## 关于从 Windows 运行的一些说明

如果您不是在 Windows 操作系统上运行代码，您可以跳到下一节。本节将帮助您解决在处理本文内容时遇到的一些 Windows 特定问题。

我在 Windows 上微调 Llama3.2，但运行 Unsloth 库需要 Triton 包，该包在 Windows 上不可用。因此，我必须使用 Windows Subsystem for Linux (WSL)。幸运的是，您可以从 Windows 商店轻松下载 WSL，通过搜索 WSL 并下载其中一个 Ubuntu 发行版。然后您可以运行应用程序，这将打开一个终端，让您能够在 Linux 环境中工作。

微调大型语言模型需要 GPU，因为使用 CPU 进行训练太耗时。然而，从 WSL 访问 GPU 并不简单，这也是我在撰写本文时遇到的一个大问题。我将在此总结使我能够在 Windows 机器上运行 Unsloth 库并访问我的 GPU 的主要要点。

下载 WSL 后，您可以使用以下命令进入您的 C 驱动器：

```py
cd /mnt/c/
```

在这里您可以访问您位于 C 驱动器中的所有正常文件。

### 确保 NVIDIA 驱动程序可用

您可以使用以下命令验证您有权访问您的 GPU：

```py
nvidia-smi
```

应该打印出类似于以下内容：

![这是运行“nvidia-smi”命令后的输出结果。输出验证了您的 NVIDIA 驱动程序已安装，并且您有权访问您的 GPU。图片由作者提供。](img/51f9f884dca00c96d661080bc9a0ac33.png)

这是运行“nvidia-smi”命令后的输出结果。输出验证了您的 NVIDIA 驱动程序已安装，并且您有权访问您的 GPU。图片由作者提供。

如果您能在下面的图像中看到您的 GPU，那么您就一切正常了。但是，如果您收到错误消息，则需要从[NVIDIA 网站](https://www.nvidia.com/en-us/drivers/)下载适用于您的 GPU 的 NVIDIA 驱动程序。

此外，您应该使用以下方式验证您的 NVIDIA 驱动程序：

```py
nvcc --version
```

应该打印出类似于下面图像中的内容：

![这是运行命令 "nvcc - version" 的输出，验证您的 Nvidia Cuda 驱动程序是否已正确安装。](img/8575399e0e392ea774043e50f50facfa.png)

这是运行命令 "nvcc – version" 的输出，验证您的 Nvidia Cuda 驱动程序是否已正确安装。

### 安装 C 编译器

我还必须使用以下命令安装 C 编译器：

```py
sudo apt-get update
sudo apt-get install build-essential
```

### 安装 Python-dev 环境

最后，我还必须使用以下命令安装 Python-dev：

```py
sudo apt-get update &amp;&amp; sudo apt-get install python3-dev
```

这是我需要在 Windows 机器上运行 Unsloth 所必须采取的所有步骤。这可能在您的计算机上有所不同，因为我可能在我尝试使 Unsloth 库在 WSL 中工作之前已经安装了一些预装包。如果您在 Windows 机器上运行 Unsloth 有任何问题，请告诉我。如果您直接在 Mac OS 或 Linux 上运行，这应该会简单得多。

## 创建数据集

创建用于微调大型语言模型的数据集通常很耗时，尽管这很大程度上取决于具体问题。在这篇文章中，我将尝试使其尽可能简单，让 Llama 3.2 学会只用数字回答数学问题，而不包括任何其他内容（例如，不解释为什么）。例如，可以通过提示 GPT 为您提供一个数据集，然后检查数据集以确保其正确性。然而，为了快速生成大量数据集，我将生成随机数字，使用 Python 将它们相加，从而创建一个包含数学问题和答案的大型数据集。

您可以使用以下代码创建数据集：

```py
import pandas as pd

def create_random_math_question():
 # select 2 random numbers
 import random
 num1 = random.randint(1, 1000)
 num2 = random.randint(1, 1000)
 res = num1 + num2
 return num1, num2, res

dataset = []
for _ in range(10000):
 num1, num2, res = create_random_math_question()
 prompt = f"What is the answer to the following math question: {num1} + {num2}?"
 dataset.append((prompt, str(res)))

df = pd.DataFrame(dataset, columns=["prompt", "target"])
```

这导致了一个数据框，如下所示：

![这是我将用于微调 Llama3.2 的数据集的打印输出。该数据集是一个包含数学问题的提示，以及一个简单的响应，其中包含数学问题的答案。目标是教会模型只响应数字（而不包括任何其他文本）。图片由作者提供。](img/58635456d583e5c812eb052957c8e328.png)

这是我将用于微调 Llama3.2 的数据集的打印输出。该数据集是一个包含数学问题的提示，以及一个简单的响应，其中包含数学问题的答案。目标是教会模型只响应数字（而不包括任何其他文本）。图片由作者提供。

现在，我需要确保数据格式正确。查看 Labonne 用于训练模型的数据库，每一行的文本格式如下：

```py
[{"from": "human", "value": "<input prompt>"}, {"from": "gpt", "value": "<desired response prompt>"}]
```

您可以使用以下 Python 代码进行此转换：

```py
new_dataset = []
for prompt, response in dataset:
 new_row = [{"from": "human", "value": prompt}, {"from": "gpt", "value": response}]
 new_dataset.append(new_row)

df = pd.DataFrame({'conversations': new_dataset})
df.to_pickle("math_dataset.pkl")
```

保存为 pickle 而不是 CSV 非常重要，因为如果保存为 CSV，数据框中的列表将被转换为字符串。

现在的数据框看起来是这样的：

![格式修正后的数据框，这确保您可以使用数据集来微调 Llama 3.2。图片由作者提供。](img/079089f3aa2f6284168b4ccc4630fef3.png)

格式修正后的数据框，这确保您可以使用数据集来微调 Llama 3.2。图片由作者提供。

最后，使用以下代码将其转换为数据集对象。首先，安装 datasets 包。

```py
pip install datasets
```

然后运行代码：

```py
from datasets import Dataset
dataset = Dataset.from_pandas(df)
```

现在，你已经有了一个可以用于微调模型的训练数据集。

## 设置训练脚本来微调 Llama 3.2

这篇来自 Maxime Labonne 关于微调 Llama 3.1 的文章（[Maxime Labonne on fine-tuning Llama 3.1](https://towardsdatascience.com/fine-tune-llama-3-1-ultra-efficiently-with-unsloth-7196c7165bab)）为本文提供了巨大的灵感。他向我展示了如何轻松设置微调过程。我也非常推荐他的文章，因为他始终能产出高质量的内容。

因此，我将在我的文章中使用 Labonne 文章中的大量代码。最大的变化是使用的模型以及我将用于微调模型的训练数据。

首先，你必须安装所需的软件包：

```py
pip install "unsloth[colab-new] @ git+https://github.com/unslothai/unsloth.git"
pip install --no-deps "xformers<0.0.27" "trl<0.9.0" peft accelerate bitsandbytes
```

并导入所需的包

```py
import torch
from trl import SFTTrainer
from datasets import load_dataset
from transformers import TrainingArguments, TextStreamer
from unsloth.chat_templates import get_chat_template
from unsloth import FastLanguageModel, is_bfloat16_supported
```

现在，你可以加载模型。我不得不对 Labonne 的文章做一些修改。首先，我将最大序列长度降低以节省训练时的内存（较短的序列长度需要更少的内存）。此外，我加载了来自 Unsloth 的 Llama3.2 模型。我加载了 Llama3.2 中最小的可用模型，因为它需要更少的内存来训练和运行推理。

```py
max_seq_length = 1024
model, tokenizer = FastLanguageModel.from_pretrained(
    model_name="unsloth/Llama-3.2-1B-Instruct",
    max_seq_length=max_seq_length,
    load_in_4bit=True,
    dtype=None,
)
```

要训练模型，你可以加载一个参数高效的模型版本（由于我们使用 LoRA 进行微调，你只需选择在大型语言模型中更新最重要的参数）。你可以在这里阅读一篇关于 LoRA 的[优秀文章](https://towardsdatascience.com/understanding-lora-low-rank-adaptation-for-finetuning-large-models-936bce1a07c6)。

```py
model = FastLanguageModel.get_peft_model(
    model,
    r=16,
    lora_alpha=16,
    lora_dropout=0,
    target_modules=["q_proj", "k_proj", "v_proj", "up_proj", "down_proj", "o_proj", "gate_proj"], 
    use_rslora=True,
    use_gradient_checkpointing="unsloth"
)
```

现在加载你创建的数据集：

```py
tokenizer = get_chat_template(
    tokenizer,
    mapping={"role": "from", "content": "value", "user": "human", "assistant": "gpt"},
    chat_template="chatml",
)

def apply_template(examples):
    messages = examples["conversations"]
    text = [tokenizer.apply_chat_template(message, tokenize=False, add_generation_prompt=False) for message in messages]
    return {"text": text}

df = pd.read_pickle("math_dataset.pkl")
dataset = Dataset.from_pandas(df)
dataset = dataset.map(apply_template, batched=True)
```

最后，你可以运行训练：

```py
trainer=SFTTrainer(
    model=model,
    tokenizer=tokenizer,
    train_dataset=dataset,
    dataset_text_field="text",
    max_seq_length=max_seq_length,
    dataset_num_proc=2,
    packing=True,
    args=TrainingArguments(
        learning_rate=3e-4,
        lr_scheduler_type="linear",
        per_device_train_batch_size=4,
        gradient_accumulation_steps=4,
        num_train_epochs=1,
        fp16=not is_bfloat16_supported(),
        bf16=is_bfloat16_supported(),
        logging_steps=1,
        optim="adamw_8bit",
        weight_decay=0.01,
        warmup_steps=10,
        output_dir="output",
        seed=0,
    ),
)

print("Training")
trainer.train()

now = pd.Timestamp.now().strftime("%Y-%m-%d_%H-%M-%S")
model.save_pretrained_merged(f"model_{now}", tokenizer, save_method="merged_16bit")
```

## 测试模型

### 进行推理

现在，我将进行微调模型的定性测试。我将给出数学问题，并将基线模型和微调模型的响应进行比较，以查看微调是如何改变模型的。

我使用以下代码生成测试集，其方法与制作训练数据集类似：

```py
import pandas as pd

def create_random_math_question():
 # select 2 random numbers
 import random
 num1 = random.randint(1, 1000)
 num2 = random.randint(1, 1000)
 res = num1 + num2
 return num1, num2, res

dataset = []
for _ in range(1000):
 num1, num2, res = create_random_math_question()
 prompt = f"What is the answer to the following math question: {num1} + {num2}?"
 dataset.append((prompt, str(res)))

new_dataset = []
for prompt, response in dataset:
 new_row = [{"from": "human", "value": prompt}, {"gt": response}]
 new_dataset.append(new_row)

df = pd.DataFrame(new_dataset, columns=["prompt", "gt"])
df.to_pickle("math_dataset_test.pkl")
```

我随后使用以下方法测试了微调后的模型：

```py
"""
File to run inference on a test sample of documents for new fine-tuned model
"""

from unsloth import FastLanguageModel, is_bfloat16_supported
from transformers import TrainingArguments, TextStreamer
from peft import PeftModel
import pandas as pd

SAVED_MODEL_FOLDER = "model" # TODO update this to the folder your main model is saved to
SAVED_ADAPTER_FOLDER = "output/checkpoint-24-own-dataset" # TODO update this to the folder your adapter model is saved to

max_seq_length = 1024
model, tokenizer = FastLanguageModel.from_pretrained(
 model_name=SAVED_MODEL_FOLDER,
    max_seq_length=max_seq_length,
    load_in_4bit=True,
    dtype=None,
)

model = FastLanguageModel.for_inference(model)

model = PeftModel.from_pretrained(model, SAVED_ADAPTER_FOLDER)

df_test = pd.read_pickle("math_dataset_test.pkl")
messages = df_test["prompt"].tolist()

responses = []
for message in messages:
    message = [message] # must wrap in a list
    inputs = tokenizer.apply_chat_template(
        message,
        tokenize=True,
        add_generation_prompt=True,
        return_tensors="pt",
    ).to("cuda")

    text_streamer = TextStreamer(tokenizer)
    response = model.generate(input_ids=inputs, streamer=text_streamer, max_new_tokens=64, use_cache=True)

    # the response is a list of tokens, decode those into text
    response_text = tokenizer.decode(response[0], skip_special_tokens=True)
    responses.append(response_text)

# save responses to pickle
df_test["response_finetuned_model"] = responses

now = pd.Timestamp.now()
df_test.to_pickle(f"math_dataset_test_finetuned_{now}.pkl")
```

为了测试我的未微调模型，我移除了以下行，这是加载适配器权重的代码：

```py
model = PeftModel.from_pretrained(model, SAVED_ADAPTER_FOLDER)
```

如果你了解 LoRA，你会知道它是如何工作的，但如果你需要，我会在下面解释。当你运行微调时，你不需要再次存储完整的模型；你只需要存储权重变化（delta W）。由于在这个案例中，LoRA 只修改了大约 0.5%的模型权重，因此适配后的权重将占用整个模型大约 0.5%的空间，节省了大量存储空间。上面的行将修改后的权重添加到原始模型权重中，从而得到你的微调模型。

### 比较结果

在对原始模型和微调模型在测试集上进行推理后，我现在可以比较结果。我将在这里提供每个模型从 200 个测试提示中随机输出的部分结果。你可以在下面的图像中看到结果：

![微调模型与未微调模型比较的结果。在第一列中，你可以看到每个模型收到的提示。中间列显示了微调模型的响应，最右侧列显示了原始模型的响应。从结果中你可以注意到两个主要点。一点是微调模型能够只回答问题，而不是提供完整的解释（在这种情况下是期望的行为）。在示例中，微调模型也有两个例子是正确的，而未微调模型是错误的（索引为 196 和 197 的行），而相反的情况在索引为 4 的行发生了一次。请注意，响应长度已被裁剪为最大 64 个标记，这就是为什么未微调模型有一些被截断的响应。图片由作者提供。](img/5c9d8aec7756005b7ad77fbb3af3ad40.png)

微调模型与未微调模型比较的结果。在第一列中，你可以看到每个模型收到的提示。中间列显示了微调模型的响应，最右侧列显示了原始模型的响应。从结果中你可以注意到两个主要点。一点是微调模型能够只回答问题，而不是提供完整的解释（在这种情况下是期望的行为）。在示例中，微调模型也有两个例子是正确的，而未微调模型是错误的（索引为 196 和 197 的行），而相反的情况在索引为 4 的行发生了一次。请注意，响应长度已被裁剪为最大 64 个标记，这就是为什么未微调模型有一些被截断的响应。图片由作者提供。

如上图所示，微调已经达到了预期的效果。与原始模型相比，微调模型能够只回答问题而不提供完整的解释。因此，你可以看到微调已经按预期工作。

你应该注意，然而，在这种情况下，微调模型将表现得非常好，因为测试集与训练集非常相似（唯一的区别是哪些数字被添加）。此外，你很可能会通过提示调整实现类似的行为，例如，提示模型只回答问题而不提供解释。然而，这只是一个示例，展示了你如何微调大型语言模型以修改其行为。在实践中，你会在更大规模上这样做，以优化模型以适应你的期望用途。

## 结论

在这个模型中，我讨论了如何微调 Llama3.2 以修改其行为。我首先讨论了我研究微调大型语言模型的动机。我这样做的原因是大型语言模型是一个快速发展的领域，可以用于大量不同的任务。能够调整模型以在特定任务上表现更好可以非常强大，并导致有希望的结果。此外，我还讨论了在使用 WSL 在 GPU 上工作时遇到的困难以及如何解决这些问题。然后，我继续进行训练代码以运行微调，最后，我进行了一次测试，展示了微调如何产生预期的效果，使模型给出更简洁的答案。
