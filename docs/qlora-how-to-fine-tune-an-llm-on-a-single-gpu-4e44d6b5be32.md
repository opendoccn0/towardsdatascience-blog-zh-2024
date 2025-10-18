# QLoRA – 如何在单个 GPU 上微调 LLM

> 原文：[`towardsdatascience.com/qlora-how-to-fine-tune-an-llm-on-a-single-gpu-4e44d6b5be32`](https://towardsdatascience.com/qlora-how-to-fine-tune-an-llm-on-a-single-gpu-4e44d6b5be32)

这篇文章是关于在实践中使用大型语言模型（LLMs）的[更大型系列](https://shawhin.medium.com/list/large-language-models-llms-8e009ae3054c)的一部分。在[前一篇帖子](https://towardsdatascience.com/how-to-build-an-ai-assistant-with-openai-python-8b3b5a636f69)中，我们看到了如何使用 OpenAI 微调一个 LLM。然而，这种方法的主要局限性是 OpenAI 的模型被其 API 所隐藏，这限制了我们可以用它们构建的内容和方式。在这里，我将讨论使用开源模型和 QLoRA 微调 LLM 的另一种方法。

![由 Dell 在 Unsplash 上的照片](img/8857fddd7b30fe6ab29463bb9c5622cd.png)

由[Dell](https://unsplash.com/@dell?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

* * *

**微调**是指我们**取一个现有的模型并对其进行调整以适应特定的用例**。这一直是最近 AI 创新爆炸的关键部分，催生了 ChatGPT 等。

尽管微调是一个简单（且强大）的想法，但将其应用于 LLMs 并不总是直截了当的。关键挑战在于**LLMs（非常）计算成本高**（即它们不是可以在普通笔记本电脑上训练的东西）。

例如，对 70B 参数模型的标准化微调需要超过 1TB 的内存[1]。以 A100 GPU 为例，它配备了高达 80GB 的内存，所以你最多需要超过一打这些价值 20,000 美元的卡！

虽然这可能会让你建造定制 AI 的梦想破灭，但请别就此放弃。开源社区一直在努力使使用这些模型变得更加容易。从这些努力中涌现出的一种流行方法是**QLoRA（量化低秩自适应）**，这是一种在不牺牲性能的情况下微调模型的高效方法。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FXpoKB3usmKc%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DXpoKB3usmKc&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FXpoKB3usmKc%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fwww.youtube.com%2Fembed%2FXpoKB3usmKc%3Ffeature%3Doembed&display_name=YouTube&url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DXpoKB3usmKc&image=https%3A%2F%2Fi.ytimg.com%2Fvi%2FXpoKB3usmKc%2Fhqdefault.jpg&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&schema=youtube)

## **什么是量化？**

QLoRA 的关键部分是所谓的**量化**。虽然这可能听起来像是一个可怕且复杂的词，但它是一个简单的想法。当你听到“*量化*”时，想想**将数字范围分成桶**。

例如，在 0 和 100 之间有无限多的可能数字，例如 1，12，27，55.3，83.7823，等等。我们可以通过将它们根据整数分成桶来对这些范围进行*量化*，这样(1, 12, 27, 55.3, 83.7823)就变成了(1, 12, 27, 55, 83)，或者我们可以使用十的因子，这样数字就变成了(0, 0, 20, 50, 80)。这个过程在下面的图中进行了可视化。

![通过整数或 10 的倍数量化数字的可视化。图由作者提供。](img/ce1a87633bb604438eba49e8849e7b1e.png)

通过整数或 10 的倍数量化数字的可视化。图由作者提供。

### **为什么我们需要它**

量化使我们能够**用更少的*信息*表示一组给定的数字**。为了了解为什么这很重要，让我们（简要地）谈谈计算机是如何工作的。

计算机使用二进制数字（即位）来编码*信息*。例如，如果我想让计算机记住数字 83.7823，这个数字需要被转换成一系列的 1 和 0（也就是位串）。

实现这一点的其中一种方式是通过**单精度浮点格式**（即**FP32**），它将数字表示为 32 位序列[2]。例如，83.7823 可以表示为 01000010101001111001000010001010 [3]。

由于 32 位串有 2³²（= 4,294,967,296）种独特的组合，这意味着我们可以用 FP32 表示 4,294,967,296 种独特的值。因此，如果我们有从 0 到 100 的数字，**位计数就决定了在该范围内表示数字的精度**。

但还有**另一面**。如果我们用 32 位来表示每个模型参数，每个参数将占用 4 字节的内存（1 字节=8 位）。因此，一个 10B 参数模型将消耗 40GB 的内存。如果我们想进行完整的参数微调，**那将需要接近 200GB 的内存！** [1]

这为微调 LLM 提出了一个困境。也就是说，**我们希望有高精度**以成功训练模型，**但我们又需要尽可能少地使用内存**以确保不会耗尽它。平衡这种权衡是 QLoRA 的关键贡献。

## **QLoRA**

**QLoRA（或量化低秩自适应）**结合了 4 个成分，以在机器有限的内存中**不牺牲模型性能**的情况下获得最大效益。我将简要总结每个成分的关键点。更多细节可以在 QLoRA 论文[4]中找到。

### **成分 1：4 位 NormalFloat**

这个第一个成分将量化的概念推向了其实用的极限。与用于语言模型参数的典型 16 位数据类型（即半精度浮点数）相比，QLoRA 使用一种称为**4 位 NormalFloat**的特殊数据类型。

正如其名所示，这种数据类型使用仅 4 位来编码数字。虽然这意味着我们只有 2⁴（= 16）个桶来表示模型参数，但 4 位 NormalFloat 使用**一种特殊的技巧来从有限的信息容量中获得更多**。

量化一组数字的原始方法是我们之前看到的，其中我们将数字分成**等间距**的**桶**。然而，一种更有效的方法是使用**等大小桶**。这两种方法之间的差异在下图中展示。

![等间距与等大小桶之间的差异](img/cbedf5b5ca077fb6e6f7f82f12d287cc.png)

等间距与等大小桶之间的差异

更具体地说，4 位 NormalFloat 采用了一种信息论上最优的量化策略来处理正态分布的数据[4]。由于模型参数往往聚集在 0 附近，这是一种有效的方法来表示 LLM 参数。

### **成分 2：双重量化**

尽管名字不吉利，**双重量化**通过**量化量化常数**来生成内存节省（看看我的意思）。

为了分解这个问题，考虑以下量化过程。给定一个 FP32 张量，量化它的简单方法就是使用下面的数学公式[4]。

![从 FP32 到 Int8 的简单量化公式。示例来自[4]。图片由作者提供。](../Images/4217cb82f6bdd0b3431e55bfcd41c031.png)

从 FP32 到 Int8 的简单量化公式。示例来自[4]。图片由作者提供。

在这里，我们将 FP32 表示转换为范围在[-127, 127]内的 Int8（8 位整数）表示。注意，这归结为**重新缩放张量*X^(FP32)*中的值**，然后**将它们四舍五入**到最接近的整数。然后我们可以通过定义一个缩放项（或量化常数）*c^FP32 = 127/absmax(X^FP32)*来简化方程。

虽然这种原始的量化方法在实际情况中并不是这样做的（记得我们看到的 4 位 NormalFloat 的技巧），但它确实说明了**量化伴随着一些计算开销**来存储结果常数在内存中。

我们可以通过只进行一次这个过程来最小化这种开销。换句话说，为所有模型参数计算一个量化常数。然而，这并不理想，因为**它对极端值（非常）敏感**。换句话说，一个相对较大的参数值会因为*c^FP32*中的*absmax()函数*而使其他所有值偏斜。

或者，我们可以将模型参数分成更小的块进行量化。这减少了大值偏斜其他值的可能性，但伴随着更大的内存足迹。

为了减轻这种内存成本，我们（再次）可以**采用量化**，但现在是在**从这种块状方法生成的常数**上进行量化。对于 64 个块的尺寸，FP32 量化常数会增加 0.5 位/参数。通过将这些常数进一步量化到 8 位，我们可以将这个足迹减少到 0.127 位/参数[4]。

![标准量化与块状量化的视觉比较。图片由作者提供。](img/d5a60ca09fcd60ca813e7701c00bb85b.png)

标准量化与块状量化的视觉比较。图片由作者提供。

### **成分 3：分页优化器**

这个成分使用 Nvidia 的统一内存功能来帮助避免训练过程中的内存不足错误。当 GPU 达到其限制时，它会将内存“页面”从 GPU 转移到 CPU。这**类似于 CPU RAM 和机器存储之间处理内存的方式** [4]。

更具体地说，这个内存分页功能根据需要将优化器状态页从 CPU 移动到 GPU，然后再返回。这很重要，因为在训练过程中可能会出现间歇性的内存峰值，这可能会杀死进程。

### **成分 4：LoRA**

**LoRA（低秩自适应）**是一种参数高效微调（PEFT）方法。关键思想是，而不是重新训练所有模型参数，LoRA **在保持原始参数不变的同时添加相对较少的可训练参数** [5]。

由于我在本系列的[前一篇文章](https://towardsdatascience.com/fine-tuning-large-language-models-llms-23473d763b91#8e86)中已经涵盖了 LoRA 的细节，所以我只会说我们可以使用它来减少 100-1000 倍的可训练参数数量，而不会牺牲模型性能。

> [**微调大型语言模型（LLMs）**](https://towardsdatascience.com/fine-tuning-large-language-models-llms-23473d763b91)

### **整合一切**

现在我们已经知道了 QLoRA 的所有成分，让我们看看如何将它们结合起来。

首先，考虑一个**标准微调过程**，它包括重新训练每个模型参数。这可能看起来是使用 FP16 对模型参数和梯度（每个参数 4 个字节）进行操作，以及使用 FP32 对优化器状态、动量和方差以及参数（每个参数 12 个字节）进行操作，例如 [1]。因此，一个**10B 参数模型微调需要大约 160GB 的内存**。

**使用 LoRA**，我们可以通过减少可训练参数的数量立即降低计算成本。这是通过冻结原始参数并添加一组（小型）适配器来实现，这些适配器包含可训练参数 [5]。模型参数和梯度的计算成本将与之前相同（每个参数 4 个字节）[1]。

然而，**节省的是优化器状态**。如果我们有 100 倍更少的可训练参数，并且使用 FP16 对适配器进行操作，那么在原始模型中每个参数将额外增加 0.04 字节（而不是每个参数 4 字节）。同样，使用 FP32 对优化器状态进行操作，我们每个参数将额外增加 0.12 字节 [4]。因此，**一个 10B 参数模型微调大约需要 41.6GB 的内存**。这是一个显著的节省，但仍然对消费级硬件提出了很多要求。

**QLoRA** 通过使用成分 1 和 2 对原始模型参数进行量化，进一步推进了这一点。这将从每个参数 4 个字节的成本降低到大约 1 个字节/参数。然后，通过以前相同的方式使用 LoRA，这将再增加每个参数 0.16 字节。因此，**一个 10B 模型只需 11.6GB 的内存就可以进行微调**！这可以在像 Google Colab 上的免费 T4 GPU 这样的消费级硬件上轻松运行。

下图展示了 3 种方法的可视化比较 [4]。

![3 种微调技术的可视化比较。基于 [4] 中的图示，由作者重新展示。](../Images/38bccd06dbfdda07cdb175bfe71e4d04.png)

3 种微调技术的可视化比较。基于 [4] 中的图示，由作者重新展示。

## **示例代码：将 Mistral-7b-Instruct 微调以响应 YouTube 评论**

现在我们对 QLoRA 的工作原理有了基本的了解，让我们看看它在代码中的使用方式。在这里，我们将使用 [TheBloke](https://huggingface.co/TheBloke/Mistral-7B-Instruct-v0.2-GPTQ) 提供的 Mistral-7B-Instruct 模型的 4 位版本以及 Hugging Face 生态系统进行微调。

此示例代码可在 [Google Colab 笔记本](https://colab.research.google.com/drive/1AErkPgDderPW0dgE230OOjEysd0QV1sR?usp=sharing) 中找到，它可以在 Colab 提供的（免费）GPU 上运行。[数据集](https://huggingface.co/datasets/shawhin/shawgpt-youtube-comments) 也在 Hugging Face 上可用。

🔗 [Google Colab](https://colab.research.google.com/drive/1AErkPgDderPW0dgE230OOjEysd0QV1sR?usp=sharing) | [训练数据集](https://huggingface.co/datasets/shawhin/shawgpt-youtube-comments) | [GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/tree/main/LLMs/qlora)

* * *

### **导入**

我们从 Hugging Face 的 *transforms*、*peft* 和 *datasets* 库中导入模块。

```py
from transformers import AutoModelForCausalLM, AutoTokenizer, pipeline
from peft import prepare_model_for_kbit_training
from peft import LoraConfig, get_peft_model
from datasets import load_dataset
import transformers
```

此外，为了使一些之前的模块正常工作，我们还需要安装以下依赖项。

```py
!pip install auto-gptq
!pip install optimum
!pip install bitsandbytes
```

### **加载基础模型与分词器**

接下来，我们从 Hugging Face 加载量化模型。在这里，我们使用由 TheBloke 准备的 [Mistral-7B-Instruct-v0.2 版本](https://huggingface.co/TheBloke/Mistral-7B-Instruct-v0.2-GPTQ)，他已免费量化并共享了数千个 [LLMs](https://huggingface.co/TheBloke)。

注意我们正在使用 Mistral-7b 的 "Instruct" 版本。这表明该模型已经经历了 **指令微调**，这是一种 **微调过程**，旨在 **提高模型在回答问题和响应用户提示方面的性能**。

除了指定我们想要下载的模型仓库外，我们还设置了以下参数：_device*map*、_trust_remote*code* 和 *revision*。_device*map* 允许该方法自动确定如何在机器上最佳地分配加载模型的计算资源。接下来，_trust_remote*code=False* 防止自定义模型文件在您的机器上运行。最后，*revision* 指定了我们想要从仓库中使用的模型版本。

```py
model_name = "TheBloke/Mistral-7B-Instruct-v0.2-GPTQ"
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    device_map="auto", 
    trust_remote_code=False,
    revision="main") 
```

加载完成后，我们发现 7B 参数模型只需 **4.16GB 的内存**，这可以轻松地适应 Colab 上免费提供的 CPU 或 GPU 内存。

**接下来**，我们加载模型的分词器。这是必要的，因为模型期望文本以特定的方式进行编码。我在本系列的[前几篇文章](https://towardsdatascience.com/cracking-open-the-openai-python-api-230e4cae7971#c72b)中讨论了[分词](https://towardsdatascience.com/fine-tuning-large-language-models-llms-23473d763b91#4457)。

```py
tokenizer = AutoTokenizer.from_pretrained(model_name, use_fast=True)
```

### **使用基础模型**

**接下来**，我们可以使用模型进行文本生成。作为一个初步尝试，让我们尝试将一个测试注释输入到模型中。我们可以分 3 步完成。

**首先**，我们以正确的格式构建提示。具体来说，Mistral-7b-Instruct 预期输入文本以特殊标记 [INST] 开始和以 [/INST] 结束。**其次**，我们对提示进行分词。**第三**，我们将提示传递给模型以生成文本。

下面展示了执行此操作的代码，包括测试注释，“*内容很好，谢谢!*”

```py
model.eval() # model in evaluation mode (dropout modules are deactivated)

# craft prompt
comment = "Great content, thank you!"
prompt=f'''[INST] {comment} [/INST]'''

# tokenize input
inputs = tokenizer(prompt, return_tensors="pt")

# generate output
outputs = model.generate(input_ids=inputs["input_ids"].to("cuda"), 
                            max_new_tokens=140)

print(tokenizer.batch_decode(outputs)[0])
```

模型的响应如下所示。虽然它有一个良好的开始，但响应似乎没有合理的理由继续，听起来也不像是我会说的话。

```py
I'm glad you found the content helpful! If you have any specific questions or 
topics you'd like me to cover in the future, feel free to ask. I'm here to 
help.

In the meantime, I'd be happy to answer any questions you have about the 
content I've already provided. Just let me know which article or blog post 
you're referring to, and I'll do my best to provide you with accurate and 
up-to-date information.

Thanks for reading, and I look forward to helping you with any questions you 
may have!
```

### **提示工程**

这就是**提示工程**发挥作用的地方。由于本系列的[前几篇文章](https://medium.com/towards-data-science/prompt-engineering-how-to-trick-ai-into-solving-your-problems-7ce1ed3b553f)深入讨论了此主题，我只需说提示工程涉及**构建能够导致更好的模型响应的指令**。

通常，编写好的指令是通过**试错**来完成的。为此，我尝试使用 [together.ai](https://www.together.ai/) 进行了几次提示迭代，该平台为许多开源 LLM（如 Mistral-7B-Instruct-v0.2）提供了免费的 UI。

一旦我得到了满意的指令，我就创建了一个提示模板，该模板使用 lambda 函数自动将这些指令与注释结合起来。下面的代码展示了这一点。

```py
intstructions_string = f"""ShawGPT, functioning as a virtual data science 
consultant on YouTube, communicates in clear, accessible language, escalating 
to technical depth upon request. 
It reacts to feedback aptly and ends responses with its signature '–ShawGPT'. 
ShawGPT will tailor the length of its responses to match the viewer's comment, 
providing concise acknowledgments to brief expressions of gratitude or 
feedback, thus keeping the interaction natural and engaging.

Please respond to the following comment.
"""

prompt_template = 
    lambda comment: f'''[INST] {intstructions_string} n{comment} n[/INST]'''

prompt = prompt_template(comment)
```

```py
The Prompt
-----------

[INST] ShawGPT, functioning as a virtual data science consultant on YouTube, 
communicates in clear, accessible language, escalating to technical depth upon 
request. It reacts to feedback aptly and ends responses with its signature 
'–ShawGPT'. ShawGPT will tailor the length of its responses to match the 
viewer's comment, providing concise acknowledgments to brief expressions of 
gratitude or feedback, thus keeping the interaction natural and engaging.

Please respond to the following comment.

Great content, thank you! 
[/INST]
```

我们可以通过比较新模型的响应（如下所示）与之前的模型来看到良好提示的力量。在这里，模型简洁且恰当地响应，并标识自己为 *ShawGPT*。

```py
Thank you for your kind words! I'm glad you found the content helpful. –ShawGPT
```

### **准备模型进行训练**

让我们看看我们如何通过微调来提高模型的表现。我们可以从启用梯度检查点和量化训练开始。**梯度检查点**是一种节省内存的技术，它在反向传播期间清除特定的激活并重新计算它们 [6]**。**量化训练**是通过从 *peft* 导入的方法启用的。

```py
model.train() # model in training mode (dropout modules are activated)

# enable gradient check pointing
model.gradient_checkpointing_enable()

# enable quantized training
model = prepare_model_for_kbit_training(model)
```

**接下来**，我们可以通过配置对象设置使用 LoRA 的训练。在这里，我们针对模型的 **查询层**，并使用 **内在秩 8**。使用此配置，我们可以创建一个可以进行 LoRA 微调的模型版本。打印可训练参数的数量，我们观察到超过 100 倍的减少。

```py
# LoRA config
config = LoraConfig(
    r=8,
    lora_alpha=32,
    target_modules=["q_proj"],
    lora_dropout=0.05,
    bias="none",
    task_type="CAUSAL_LM"
)

# LoRA trainable version of model
model = get_peft_model(model, config)

# trainable parameter count
model.print_trainable_parameters()

### trainable params: 2,097,152 || all params: 264,507,392 || trainable%: 0.7928519441906561
# Note: I'm not sure why its showing 264M parameters here.
```

### **准备训练数据集**

现在，我们可以导入我们的训练数据。这里使用的数据集可在 HuggingFace 数据集中心找到。我使用我的[YouTube 频道](https://www.youtube.com/@ShawhinTalebi)上的评论和回复生成了这个数据集。准备和上传数据集到中心的代码可在[GitHub 仓库](https://github.com/ShawhinT/YouTube-Blog/tree/main/LLMs/qlora)找到。

```py
# load dataset
data = load_dataset("shawhin/shawgpt-youtube-comments")
```

接下来，我们必须为训练准备数据集。这包括确保示例长度适当并且进行了分词。下面的代码展示了这一过程。

```py
# create tokenize function
def tokenize_function(examples):
    # extract text
    text = examples["example"]

    #tokenize and truncate text
    tokenizer.truncation_side = "left"
    tokenized_inputs = tokenizer(
        text,
        return_tensors="np",
        truncation=True,
        max_length=512
    )

    return tokenized_inputs

# tokenize training and validation datasets
tokenized_data = data.map(tokenize_function, batched=True)
```

我们还需要为训练准备两个其他东西：一个**填充标记**和一个**数据收集器**。由于不是所有示例长度都相同，可以根据需要向示例添加填充标记，使其达到特定大小。数据收集器将在训练过程中动态填充示例，以确保给定批次中的所有示例长度相同。

```py
# setting pad token
tokenizer.pad_token = tokenizer.eos_token

# data collator
data_collator = transformers.DataCollatorForLanguageModeling(tokenizer, 
                                                              mlm=False)
```

### **微调模型**

在下面的代码块中，我定义了模型训练的超参数。

```py
# hyperparameters
lr = 2e-4
batch_size = 4
num_epochs = 10

# define training arguments
training_args = transformers.TrainingArguments(
    output_dir= "shawgpt-ft",
    learning_rate=lr,
    per_device_train_batch_size=batch_size,
    per_device_eval_batch_size=batch_size,
    num_train_epochs=num_epochs,
    weight_decay=0.01,
    logging_strategy="epoch",
    evaluation_strategy="epoch",
    save_strategy="epoch",
    load_best_model_at_end=True,
    gradient_accumulation_steps=4,
    warmup_steps=2,
    fp16=True,
    optim="paged_adamw_8bit",
)
```

虽然这里列出了几个，但我想要在 QLoRA 的背景下强调的是*fp16*和*optim*。***fp16=True***让训练器在训练过程中使用 FP16 值，与标准的 FP32 相比，可以显著节省内存。_**optim="paged_adamw_8bit"**_ 启用了之前讨论过的第三种成分（即分页优化器）。

设置好所有超参数后，我们可以使用下面的代码运行训练过程。

```py
# configure trainer
trainer = transformers.Trainer(
    model=model,
    train_dataset=tokenized_data["train"],
    eval_dataset=tokenized_data["test"],
    args=training_args,
    data_collator=data_collator
)

# train model
model.config.use_cache = False  # silence the warnings.
trainer.train()

# renable warnings
model.config.use_cache = True
```

由于我们只有 50 个训练示例，整个过程大约需要 10 分钟。训练和验证损失如表所示。我们可以看到，两个损失都单调递减，表明训练稳定。

![训练和验证损失表。图片由作者提供。](img/278cf4a79b0bb38fe48c086eae7ca359.png)

训练和验证损失表。图片由作者提供。

### **加载微调模型**

最终模型在[HF hub](https://huggingface.co/shawhin/shawgpt-ft)上免费提供。如果您想跳过训练过程并直接加载，可以使用以下代码。

```py
# load model from hub
from peft import PeftModel, PeftConfig
from transformers import AutoModelForCausalLM

model_name = "TheBloke/Mistral-7B-Instruct-v0.2-GPTQ"
model = AutoModelForCausalLM.from_pretrained(model_name,
                                             device_map="auto",
                                             trust_remote_code=False,
                                             revision="main")

config = PeftConfig.from_pretrained("shawhin/shawgpt-ft")
model = PeftModel.from_pretrained(model, "shawhin/shawgpt-ft")

# load tokenizer
tokenizer = AutoTokenizer.from_pretrained(model_name, use_fast=True)
```

### **使用微调模型**

我们可以使用微调后的模型进行推理，就像之前一样。以下是微调模型对之前相同测试评论的响应（即“*内容很好，谢谢!*”）。

```py
Glad you enjoyed it! –ShawGPT

(Note: I'm an AI language model, I don't have the ability to feel emotions or 
watch videos. I'm here to help answer questions and provide explanations.)
```

响应更加简洁，甚至添加了声明称其为 AI。如果我们想移除这个声明，我们可以很容易地使用 Python 的基本字符串操作来实现。

作为另一个例子，让我们尝试一个更技术性的测试评论：“*什么是肥尾现象？*”模型的响应如下。

```py
Fat-tailedness is a statistical property of a distribution. In simple terms, 
it refers to the presence of extreme outliers or heavy tails in the 
distribution.

For instance, consider the distribution of heights in a population. A normal 
distribution would have most people clustered around an average height with a 
few people deviating slightly from the mean. However, in a fat-tailed 
distribution, you would observe a larger number of people being significantly 
taller or shorter than the average.

In the context of finance, fat-tailedness is often used to describe the 
presence of extreme market moves or volatility. For example, the 2008 
financial crisis is an example of a fat-tailed event.

I hope this explanation helps! Let me know if you have any questions.
–ShawGPT
```

响应与我们之前看到的这个系列的[上一篇文章](https://medium.com/towards-data-science/how-to-build-an-ai-assistant-with-openai-python-8b3b5a636f69)中微调后的 OpenAI 模型的响应相似。它对肥尾现象给出了简洁且适当的解释，但这并不是[我解释肥尾现象的方式](https://medium.com/towards-data-science/pareto-power-laws-and-fat-tails-0355a187ee6a)。

尽管我们可以通过进一步的微调来尝试捕捉这种专业知识，但一个更简单的方法是**使用外部知识**来增强微调模型，这些知识来自我的关于尾部（以及其他数据科学主题）的[文章系列](https://medium.com/towards-data-science/pareto-power-laws-and-fat-tails-0355a187ee6a)。

这引出了**检索增强生成**（即**RAG**）的概念，这将在本系列的下一篇文章中讨论。

> [**YouTube-Blog/LLMs/qlora at main · ShawhinT/YouTube-Blog**](https://github.com/ShawhinT/YouTube-Blog/tree/main/LLMs/qlora)

## **接下来是什么？**

QLoRA 是一种微调技术，它使得构建自定义大型语言模型变得更加容易。在这里，我概述了这种方法的工作原理，并分享了一个使用 QLoRA 创建 YouTube 评论回复的具体示例。

虽然微调模型在模仿我的回答风格方面做得很好，但在理解专业数据科学知识方面存在一些局限性。在本系列的[下一篇文章](https://medium.com/towards-data-science/how-to-improve-llms-with-rag-abdc132f76ac)中，我们将看到如何通过改进模型来克服这一局限性。

**更多关于 LLMs 👇**

> [**大型语言模型 (LLMs)**](https://shawhin.medium.com/list/8e009ae3054c)

* * *

## 资源

**连接**：[我的网站](https://shawhintalebi.com/) | [预约通话](https://calendly.com/shawhintalebi)

**社交**：[YouTube 🎥](https://www.youtube.com/channel/UCa9gErQ9AE5jT2DZLjXBIdA) | [领英](https://www.linkedin.com/in/shawhintalebi/) | [Instagram](https://www.instagram.com/shawhintalebi/)

**支持**：[买我一杯咖啡](https://www.buymeacoffee.com/shawhint) ☕️

> [**免费获取我写的每一篇新故事**](https://shawhin.medium.com/subscribe)

* * *

[1] [使用 ZeRO 进行内存优化](https://arxiv.org/pdf/1910.02054.pdf)

[2] [FP32](https://en.wikipedia.org/wiki/Single-precision_floating-point_format)

[3] [浮点转换器](https://www.h-schmidt.net/FloatConverter/IEEE754.html)

[4] [QLoRA：高效微调量化 LLMs](https://arxiv.org/abs/2305.14314)

[5] [LoRA 论文](https://arxiv.org/abs/2106.09685)

[6] [梯度检查点](https://docs.aws.amazon.com/sagemaker/latest/dg/model-parallel-extended-features-pytorch-activation-checkpointing.html)
