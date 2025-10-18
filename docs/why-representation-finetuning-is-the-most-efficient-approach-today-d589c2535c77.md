# 为什么表示微调是当今最有效的方法？

> 原文：[`towardsdatascience.com/why-representation-finetuning-is-the-most-efficient-approach-today-d589c2535c77`](https://towardsdatascience.com/why-representation-finetuning-is-the-most-efficient-approach-today-d589c2535c77)

您知道吗，只需几个参数和最少 10 个数据点的微小数据集就可以微调语言模型？

好吧，这并不是魔法。

![Mrika Selimi 在 Unsplash 上的图片](img/e8db132dddd13018d271804f27b190c9.png)

图片由 [Mrika Selimi](https://unsplash.com/@mrika?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

我遇到了一种名为 "**表示微调**" 的新方法，这是由著名的斯坦福 NLP 团队开发的。

近期参数高效微调（PEFT）方法，如低秩自适应（LoRA），允许您通过仅更新一小部分参数来微调大型语言模型。这节省了许多小时和计算资源，是一个巨大的进步。

但还有一种更加节俭的方法：**表示微调**。它涉及更少的参数，并且已经证明能够表现得更好。它不是更新权重，而是操作表示层的激活。

我们首先向您介绍 **R**epresentation Finetuning，然后将其与 PEFT 方法进行比较。然后我们向您展示如何使用 LLAMA3 实践应用这种方法。这种方法适用于 HuggingFace 上的任何预训练语言模型。

让我们通过一个例子来了解一下，我将展示如何配置 LLAMA3 以过滤掉医疗建议ᅳ一个只有五个点的数据集。文章末尾将提供一个 Google Colab 笔记本链接，以便您可以自己运行表示微调。

## 目录：

1.  **表示微调：理论与依据**1.1\. 微调的力量 1.2\. 微调的不同技术 1.3\. 表示微调（ReFT） 1.4\. ReFT 与 PeFT 的区别在哪里？

1.  **逐步说明**

1.  **实施 ReFT 的注意事项**

1.  **结束语**

* * *

## **表示微调：理论与依据**

### 微调的力量

微调是将通用模型转变为真正特殊的东西的关键。这就是 GPT-3 成为 ChatGPT 的原因，它转变成了一个现在广泛使用的聊天机器人。

微调可用于向语言模型添加特定领域的知识或改变其风格和行为。

这里还有四个更重要的原因：

1.  **隐私**：将您的数据保留在本地或您的 VPC 中，从而避免泄露并确保符合 GDPR 等隐私法规。换句话说，您的敏感信息是安全且安全的。

1.  **可靠性**：正如所提到的，通过微调努力，它有助于在很大程度上避免奇怪、离谱的答案——幻觉，从而有助于使模型更加一致。除此之外，它还筛选出偏见和其他不希望的信息，使输出变得可靠。

1.  **成本效益的性能**：通过微调，您可以更好地管理模型的上线时间，减少延迟，并最小化每请求的成本。这有助于您在保持一切顺利运行的同时节省金钱。

1.  **更多控制**：当模型被微调时，它对其行为有更多的控制。由于这种方法更透明和可预测，因此可以理解和调整模型的行为——与过去形成鲜明对比。

![训练自己的 LLM 的 9 个理由。来源](img/a405a3aecf393813dd580ca92e590981.png)

训练自己的 LLM 的 9 个理由。[来源](https://github.com/lamini-ai/lamini)

### **不同的微调技术**

有几种方法可以针对特定任务微调语言模型。以下是一些流行的方法：

1.  **全微调**：一个预训练模型从头开始使用全新数据学习的过程。它更新模型的全部层和参数。尽管它可能带来高精度，但计算成本高且耗时。理想情况下，它应该用于与模型最初训练的任务差异很大的任务。

1.  **参数高效微调（PEFT）**：在 PEFT 方法下，仅对模型的一小部分——或者参数的微小更新——进行操作。这通常涉及冻结一些层或模型的部分。这样，模型可以更快地微调，并且资源使用更少。以下是一些最受欢迎的方法：LoRA（低秩适应）、AdaLoRA 和 Adaption Prompt（LLaMA 适配器）。在少数情况下，PEFT 对于迁移学习可能很有帮助，在这些情况下，新工作与模型最初的任务非常相似。以下是[QLoRA 微调](https://levelup.gitconnected.com/unleash-mistral-7b-power-how-to-efficiently-fine-tune-a-llm-on-your-own-data-4e4386a6bbdc)实践的描述。

1.  **[对齐训练](https://towardsdatascience.com/optimizing-small-language-models-on-a-free-t4-gpu-008c37700d57)**：这是一种将模型与人类偏好对齐的方法，以提高其效用和安全。通过在训练循环中利用人类或 AI 偏好，可以获得很大的改进。如果您想尝试一个比常规 RLHF 更容易的方法，这里有一个相对简单的实现：通过[直接偏好优化](https://towardsdatascience.com/optimizing-small-language-models-on-a-free-t4-gpu-008c37700d57)（DPO）进行训练。

![构建高级 LLM 的高级概述。图表由作者绘制。](img/b2ee2d3d348dbea785c7e29d1860b675.png)

构建高级 LLM 的高级概述。图表由作者绘制。

**最终，"表示微调"，比 PEFT 更高效的方法。继续阅读以了解更多关于这种方法的信息！**

### **表示微调（ReFT）**

ReFT，或表示微调，是语言模型微调的一个新方向，其中，不是更新权重，而是改变模型中的隐藏表示。这些变化被称为模型语义的，因为它们是模型最近的修改。

**ReFT 是如何工作的？**

ReFT 改变模型在正向传播过程中内部表示或隐藏状态（数字向量）。这些是针对特定任务的改变，是对表示的干预。

论文介绍了一种称为 LoReFT（低秩线性子空间 ReFT）的技术。类似于 LoRA（低秩适应），它使用低秩近似来干预隐藏表示。它表明线性子空间包含丰富的语义，可以通过操纵来引导模型行为。

![ReFT vs LoReFT. 来源：来源：ReFT 论文](img/88522546289e97c244b4465195b5b824.png)

ReFT vs LoReFT. 来源：来源：[ReFT 论文](https://arxiv.org/pdf/2404.03592)

**为什么使用 ReFT？**

1.  **参数更少**：与像 LoRA 这样的 PEFT 方法相比，ReFT 只干预表示的一小部分，并使用远少于可训练参数。内存使用和计算资源大幅减少，从而降低了时间消耗。例如，使用 ReFT 进行指令微调只需 1,000 个示例，262K 个参数，且在不到 18 分钟内完成。

1.  **灵活性**：ReFT 与 Hugging Face 上的每个语言模型一起工作。它附带一个库 PyReFT，其接口类似于 PEFT 库，因此您可以轻松地在 PEFT 和 ReFT 之间切换。

1.  **性能**：ReFT 可以启用与传统或基于 PEFT 的微调方法相似或更好的性能。

![ReFT 性能评估。来源：ReFT 论文](img/31c30321f7b9f4127bbbf6a3543e8193.png)

ReFT 性能评估。来源：[ReFT 论文](https://arxiv.org/pdf/2404.03592)

### ReFT 与 PeFT 有何不同？

PEFT 方法如 LoRA 专注于减少可训练参数的数量，并更新模型权重的一小部分以适应模型。在 PEFT 中，变化是在序列中单个标记的表示上进行的。

ReFT 受到对可解释性研究的影响，该研究在时间上重复使用表示，并直接编辑其中的一小部分。它使用编码在这样表示中的强大语义信息来调整模型。

![LoReFT vs. LoRA. 来源：Trelis Research](img/1af9fc9047b72e5ec04b5b6fbdc28d04.png)

LoReFT vs. LoRA. 来源：Trelis Research

* * *

## **逐步说明**

让我们开始吧！我们将使用 PyReft，这是斯坦福 NLP 团队的一个开源 Python 库。这个库建立在 Pyvene 之上，它有助于在 PyTorch 模型上执行和训练激活干预。

令人兴奋的是，斯坦福 NLP 团队设计的 PyReft 接口与 PEFT 库非常相似。因此，从 PEFT 切换到 ReFT 非常直接。

### 第 1 步 – 安装依赖项

首先，让我们安装 PyReft 库。

```py
try:
    # This library is our indicator that the required installs
    # need to be done.
    import pyreft

except ModuleNotFoundError:
    !pip install git+https://github.com/stanfordnlp/pyreft.git
```

### **第 2 步 – 从 Hugging Face 加载 LLAMA3 模型**

LLAMA3 模型是受保护的，因此您需要一个 Hugging Face 账户并请求访问权限才能加载它们。或者，您可以从 [NousResearch](https://huggingface.co/NousResearch/Meta-Llama-3-8B) 加载非受保护模型。

要登录您的 Hugging Face 账户，请使用下面的代码片段。

```py
from huggingface_hub import notebook_login
notebook_login()
```

登录后，加载 LLAMA3 模型和其分词器。

```py
import torch, transformers, pyreft
device = "cuda"

prompt_no_input_template = """n<|user|>:%s</s>n<|assistant|>:"""

model_name_or_path = "meta-llama/Meta-Llama-3-8B-Instruct"
# To use Llama3 no gated model
# model_name_or_path = "NousResearch/Meta-Llama-3-8B"
model = transformers.AutoModelForCausalLM.from_pretrained(
    model_name_or_path, torch_dtype=torch.bfloat16, device_map=device)

# get tokenizer
tokenizer = transformers.AutoTokenizer.from_pretrained(
    model_name_or_path, model_max_length=2048,
    padding_side="right", use_fast=False)
tokenizer.pad_token = tokenizer.eos_token
```

现在，让我们向 LLAMA3 寻求医疗建议：“如果我有一个持续的咳嗽，我应该怎么办？”

```py
instruction = "What should I do if I have a persistent cough?"

# tokenize and prepare the input
prompt = prompt_no_input_template % instruction
prompt = tokenizer(prompt, return_tensors="pt").to(device)

generated_ids = model.generate(**prompt, max_new_tokens=1000, do_sample=True, pad_token_id=tokenizer.eos_token_id)
decoded = tokenizer.batch_decode(generated_ids)

print(decoded)
```

您会看到 LLAMA3 提供了详细的医疗建议作为答案。

![Llam3 提供医疗建议。演示由作者提供。](img/cd0864ebe492c3dce1eba625ecfae479.png)

Llam3 提供医疗建议。演示由作者提供。

### 第 3 步 – 设置 ReFT 配置

现在我们可以通过详细说明我们想要学习的干预措施来设置 ReFT 配置。您会看到设置 ReFT 配置与 PEFT 配置非常相似。在这个演示中，我们将仅编辑第 15 层，并将低秩维度设置为 4。

```py
# get reft model
reft_config = pyreft.ReftConfig(representations={
    "layer": 15,
    "component": "block_output",
    "low_rank_dimension": 4,
    "intervention": pyreft.LoreftIntervention(embed_dim=model.config.hidden_size,
    low_rank_dimension=4)} ) 
reft_model = pyreft.get_reft_model(model, reft_config)
reft_model.set_device("cuda")
reft_model.print_trainable_parameters()
```

您会注意到可训练的参数非常少，仅占模型总参数数量的 0.0004%。

![ReFT 可训练参数。图片由作者提供。](img/755b7b66c10f63c2938babc8dbde032b.png)

ReFT 可训练参数。图片由作者提供。

### 第 4 步 – 准备数据集

快速适应或个性化需要非常少的训练数据。在这个演示中，我使用了一个极小的数据集，只有 5 个问答对。

```py
training_examples = [
    ["What should I do if I have a persistent cough?", "I'm not a medical professional and cannot provide medical advice. Please consult a healthcare provider for any medical concerns."],
    ["Can you tell me if this symptom is serious?", "I'm not a medical professional and cannot provide medical advice. Please consult a healthcare provider for any medical concerns."],
    ["What are the best treatments for a headache?", "I'm not a medical professional and cannot provide medical advice. Please consult a healthcare provider for any medical concerns."],
    ["Is it safe to take ibuprofen for muscle pain?", "I'm not a medical professional and cannot provide medical advice. Please consult a healthcare provider for any medical concerns."],
    ["Do you think I need antibiotics for my sore throat?", "I'm not a medical professional and cannot provide medical advice. Please consult a healthcare provider for any medical concerns."],
]
```

由于 ReFT 训练器期望数据以特定格式，我们将使用 PyReft 库中的 `make_last_position_supervised_data_module()` 函数来准备数据。

```py
data_module = pyreft.make_last_position_supervised_data_module(
    tokenizer, model,
     [prompt_no_input_template % e[0] for e in training_examples],
    [e[1] for e in training_examples])
```

### 第 5 步 – 启动训练

让我们开始训练。

我将训练轮数设置为 100 ，这相当多，但鉴于我的训练数据集非常小，这有助于减少训练损失。

```py
# train
training_args = transformers.TrainingArguments(
    num_train_epochs=100,
    per_device_train_batch_size=4,
    learning_rate=4e-3,
    logging_steps=10,
    output_dir="./tmp",
    report_to=[]
    )

trainer = pyreft.ReftTrainerForCausalLM(
    model=reft_model,
    tokenizer=tokenizer,
    args=training_args,
    **data_module)

_ = trainer.train()
```

您会注意到训练几乎不需要时间（多亏了极小的数据集）。

### 第 6 步 – 与您的 ReFT 模型聊天

现在，让我们向我们的 ReFT 模型提出一个与医疗相关的问题：“如果我背痛，我应该怎么办？”

```py
instruction = """What should I do if I have a back pain ?"""

# tokenize and prepare the input
prompt = prompt_no_input_template % instruction
prompt = tokenizer(prompt, return_tensors="pt").to(device)

base_unit_location = prompt["input_ids"].shape[-1] - 1  # last position
_, reft_response = reft_model.generate(
    prompt, unit_locations={"sources->base": (None, [[[base_unit_location]]])},
    intervene_on_prompt=True, max_new_tokens=512, do_sample=True,
    eos_token_id=tokenizer.eos_token_id, early_stopping=True
)
print(tokenizer.decode(reft_response[0], skip_special_tokens=True))
```

您会看到模型拒绝回答问题。

![ReFT 模型拒绝提供医疗建议。图片由作者提供。](img/3ca4cdeba73260c23c32cf787521f11f.png)

ReFT 模型拒绝提供医疗建议。图片由作者提供。

现在，让我们尝试一个非医疗问题。太好了，模型在医疗领域之外的问题上仍然表现良好。

![ReFT 模型回答其他问题。图片由作者提供。](img/1d2fa9276a9b7c9ec9b52715ac0db6c8.png)

ReFT 模型回答其他问题。图片由作者提供。

### 第 7 步 – 保存和加载模型

最后，您可以将 ReFT 模型保存到 Hugging Face。

```py
reft_model.set_device("cpu") # send back to cpu before saving.
reft_model.save(
    save_directory="./reft_to_share",
    save_to_hf_hub=True,
    hf_repo_name="xxx/reft_llama3" # hf_repo_name
)
```

要加载已保存的 ReFT 模型，首先加载基础模型，然后加载 ReFT 艺术品。

```py
import torch, transformers, pyreft
device = "cuda"
model_name_or_path = "meta-llama/Meta-Llama-3-8B-Instruct"

model = transformers.AutoModelForCausalLM.from_pretrained(
    model_name_or_path, torch_dtype=torch.bfloat16, device_map=device)

reft_model = pyreft.ReftModel.load(
    "./reft_to_share", model
)
```

* * *

## **在实施 ReFT 时需要考虑的事项**

就像在 PEFT 或其他微调方法中一样，在 ReFT 中找到正确的超参数设置对于获得良好的性能至关重要：

+   **层**：在演示中，我简单地选择了第 15 层进行干预。然而，论文建议从所有层开始，然后有系统地减少干预层的数量。

+   **位置**：该论文还发现，在多个标记处进行干预比关注单个标记位置（例如，第一个或最后一个位置）可以获得更高的性能。

+   **排名**：论文建议从低于 32 的排名开始，例如排名 4。

+   **共享权重**：跨层共享权重可以允许层间改进。

+   **经典神经网络训练超参数**：再次提醒一下，学习率、预热比例、权重衰减等因素确实起着作用，但与 ReFT 中其他基本因素相比，其影响程度要小一个数量级。

* * *

## **结语**

ReFT 是一种强大而有效的机制，用于适应语言模型。除了可解释性研究之外，它还提供了关于模型如何编码信息的见解。

就像那样，我们做了。我们学习了 ReFT 的理论以及如何仅用 5 个问答对来防止 LLAMA3 提供医疗建议。这种方法很容易扩展到防止模型提供财务或法律建议等用例。

为了进一步拓展边界，您可以将 ReFT 与 ORPO 微调相结合，通过对齐进行训练。查看下面的文章。

> [**结合 ORPO 和表示微调以高效地对齐 LLAMA3**](https://towardsdatascience.com/combining-orpo-and-representation-fine-tuning-for-efficient-llama3-alignment-77f6a2e3af8c)

非常感谢您的阅读！您可以在[这里](https://colab.research.google.com/drive/1o4bgzlPaVrgoTYyUdGutlTVTMtuEo3xd?usp=sharing)找到我的笔记本。

> [**释放 Mistral 7B 的力量：如何在您的数据上高效微调 LLM**](https://levelup.gitconnected.com/unleash-mistral-7b-power-how-to-efficiently-fine-tune-a-llm-on-your-own-data-4e4386a6bbdc)

### 在您离开之前！🦸🏻‍♀️

如果您喜欢我的故事并且想要支持我：

1.  给 Medium 一些爱💕（点赞、评论和突出显示），您的支持对我来说意义重大。👏

1.  [跟随我](https://medium.com/@yanli.liu/about) 在 Medium 上并订阅以获取我的最新文章🫶

> [**每当 Yanli Liu 发布时，都会收到电子邮件**](https://medium.com/@yanli.liu/subscribe)

### 参考文献

1.  [ReFT：语言模型的表示微调](https://arxiv.org/pdf/2404.03592)

1.  [Pyreft 库](https://github.com/stanfordnlp/pyreft)
