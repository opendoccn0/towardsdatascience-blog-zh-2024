# 探索 mergekit 用于模型合并，AutoEval 用于模型评估，DPO 用于模型微调

> 原文：[`towardsdatascience.com/exploring-mergekit-for-model-merge-and-autoeval-for-model-evaluation-c681766fd1f3`](https://towardsdatascience.com/exploring-mergekit-for-model-merge-and-autoeval-for-model-evaluation-c681766fd1f3)

![由作者生成的 DALL-E 3 图像](img/8a90ef14e8390ab554cc0404de2a1873.png)

由作者生成的图像

让我们继续学习 Maxime Labonne 的[llm-course](https://github.com/mlabonne/llm-course)，这对社区来说是一块纯金。这次，我们将重点关注模型合并、评估和微调。

Maxime 撰写了一篇题为 [使用 mergekit 合并大型语言模型](https://medium.com/towards-data-science/merge-large-language-models-with-mergekit-2118fb392b54) 的优秀文章。我强烈建议您先阅读这篇文章。我们不会重复他在文章中已经阐述的步骤，但我们将探讨一些我遇到的可能会对您有帮助的细节。

## 高级概述

我们将在以下步骤中尝试模型合并、模型评估和模型微调：

+   使用 [LazyMergekit](https://colab.research.google.com/drive/1obulZ1ROXHjYLn6PPZJwRR6GzgQogxxb?usp=sharing)，我们将从 Hugging Face hub 合并两个模型，`mistralai/Mistral-7B-Instruct-v0.2` 和 `jan-hq/trinity-v1`。

+   在基础模型 `mistralai/Mistral-7B-Instruct-v0.2` 上运行 AutoEval。

+   在合并后的模型 `MistralTrinity-7b-slerp` 上运行 AutoEval。

+   使用 QLoRA 对合并后的模型进行监督微调。在微调后的模型上运行 AutoEval。

+   使用 DPO 微调合并后的模型。在微调后的模型上运行 AutoEval。

![作者绘制的图表](img/b5aea101f34fe7f7c20519a052c1ea74.png)

作者绘制的图表

让我们深入探讨。

首先，我们如何选择要合并的模型？

## 模型选择标准

确定两个或多个模型是否可以合并涉及评估几个关键属性和考虑因素：

1.  **模型架构**：在合并模型时，模型架构是一个重要的考虑因素。确保模型具有兼容的架构（例如，都是基于 transformer 的）。合并不相似的架构通常具有挑战性。Hugging Face 模型卡片通常会详细说明模型的架构。如果您找不到模型架构信息，可以使用 Maxime 的 [LazyMergekit](https://colab.research.google.com/drive/1obulZ1ROXHjYLn6PPZJwRR6GzgQogxxb?usp=sharing) 进行试错，我们稍后会探讨。如果您遇到错误，通常是因为模型架构的不兼容性。

1.  **依赖和库**：确保模型中使用的依赖和库是兼容的。这里的冲突可能会使得即使模型具有兼容的架构，合并模型也变得具有挑战性。再次提醒，查看模型卡片以获取有关模型中使用的库等详细信息。

1.  **参数**：检查每个模型中的参数数量。合并参数数量差异很大的模型可能会造成计算挑战。

1.  **目标兼容性**：模型应该共享一个共同或互补的目标。如果模型的目的是过于分歧，合并它们可能不实用或有益。

1.  **层兼容性**：如果合并特定层，确保它们在兼容的数据形状和维度上运行。可能需要适配器或额外的处理来实现无缝集成。

1.  **输出兼容性**：模型的输出应该以可以逻辑组合的格式存在。例如，如果一个模型输出概率，另一个模型输出分类，你需要一个策略来协调这些输出。

1.  **监管和伦理考虑**：如果模型用于具有严格监管或伦理指南（如医疗保健或金融）的领域，确保合并它们不违反任何这些规定。

评估这些属性将有助于确定合并两个或多个模型的可行性和潜在有效性。在某些情况下，可能需要进行调整和预处理，以便在成功合并之前适当地对齐模型。

## mergekit

mergekit 是一个用于合并预训练语言模型的工具包。由 [Charles Goddard](https://www.linkedin.com/in/charles-goddard-7b6797b/) 开发，mergekit 支持 Llama、Mistral、GPT-NeoX、StableLM 等模型。它可以在 GPU 或 CPU 上运行。它支持许多 [合并方法](https://github.com/cg123/mergekit?tab=readme-ov-file#merge-methods)。

基于 [mergekit](https://github.com/cg123/mergekit)，Maxime 开发了 [LazyMergekit](https://colab.research.google.com/drive/1obulZ1ROXHjYLn6PPZJwRR6GzgQogxxb?usp=sharing)，这是一个 Colab 笔记本，允许你使用 mergekit 轻松合并多个模型。

使用 LazyMergekit，我们的笔记本使用 SLERP（球面线性插值）合并方法看起来非常简单，这是目前最受欢迎的合并方法，它只合并两个模型：

1.  给新合并的模型起一个有意义的名字。

1.  指定源模型及其层范围。如果你需要更多关于模型层的说明，请检查其在 Hugging Face 仓库中的 `config.json` 文件。

1.  指定基础模型。

![图片](img/1eded16cad383d6a9ceaf9fb37da88d5.png)

如果你在执行 LazyMergekit 时遇到任何错误，首先检查 mergekit GitHub 仓库中的[问题](https://github.com/cg123/mergekit/issues)（包括已关闭和未关闭的问题）；可能有人已经遇到了你看到的相同错误。在许多情况下，错误通常源于模型在合并时不兼容。尝试使用不同的模型与你的基础模型合并，直到找到兼容的模型。

如果你执行 LazyMergekit 时没有遇到任何错误，你应该能在你的 Hugging Face hub 中看到你新合并的模型。

我们新合并的模型 `MistralTrinity-7B-slerp` 现在已成为 Hugging Face 仓库中的新成员！

![](img/80bfac4a89fc7aa7ad2b6746d9d39ab5.png)

## AutoEval

当您看到第一个合并模型诞生时，您会感到兴奋！问题很快就会浮现：您如何知道这个合并模型是否优于基础模型？让我们来证明它。

模型评估是开发和改进模型的一个关键方面。已经设计了许多评估框架和基准来评估这些模型的不同能力。

再次，Maxime 让我们有了保障！他开发了 [LLM AutoEval](https://github.com/mlabonne/llm-autoeval)，这是一个利用 [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) 的工具，并通过他的便捷 [Colab 笔记本](https://colab.research.google.com/drive/1Igs3WZuXAIv9X0vwqiE90QlEPys8e8Oa?usp=sharing) 简化了 LLM 的评估。您只需指定模型名称、GPU，然后按运行！它也可在 [Hugging Face Space](https://huggingface.co/spaces/mlabonne/llm-auto-eval) 上找到，去看看吧！

![](img/ebffed705bca5cea02ff0ae5073c7ffe.png)

注意您需要提供两个令牌：[RunPod](https://www.runpod.io/) 和 GitHub。

在 AutoEval 的内部运作有三个步骤：

+   使用 [RunPod](https://runpod.io/?ref=9nvk2srl) 自动设置和执行；更多详情请参阅下面的 RunPod 部分。

+   可定制的评估参数，以进行定制基准测试。

+   生成摘要并上传到 [GitHub Gist](https://gist.github.com/) 以便于分享和参考。

AutoEval 使用 `nous` 基准测试套件，其中包含以下任务列表：

1.  **[AGIEval](https://github.com/ruixiangcui/AGIEval)**：一个以人为中心的基准测试，旨在评估基础模型在与人认知和问题解决相关的任务中的通用能力。AGIEval v1.0 包含 20 个任务，包括两个完形填空任务（Gaokao-Math-Cloze 和 MATH）以及 18 个多项选择题回答任务。

1.  **GPT4ALL**：一个用于评估 LLM 事实语言理解的基准测试套件。它包含各种任务，旨在评估 LLM 理解和回应事实查询的能力。GPT4All 中的某些任务包括开放式问题回答、封闭式问题回答、文本摘要和自然语言推理。

1.  **TruthfulQA**：一个用于评估大型语言模型（LLM）真实性的基准测试套件。它包含各种任务，旨在评估 LLM 区分真伪陈述的能力。TruthfulQA 中的某些任务包括多项选择题和文本蕴涵。

1.  **BigBench**：一个广泛的基准测试套件，旨在评估和衡量模型在广泛任务上的能力。它包括推理、语言理解、问题解决等方面的测试。BigBench 的理念是提供一套全面且具有挑战性的任务，可以揭示 AI 模型在不同领域的优势和劣势。

总之，这些模型评估框架提供了评估模型能力的互补方法：

+   AGIEval 旨在全面评估 AGI 的进展。

+   GPT4ALL 专注于语言模型性能。

+   TruthfulQA 强调问答中的真实性。

+   BigBench 针对知识、推理和学习。

AutoEval 的一个局限性是，截至本文撰写时，它尚不支持评估量化模型。

## RunPod

[RunPod](https://www.runpod.io/)是一个全球分布式的 GPU 云，专门为 AI 和机器学习应用设计。它为 AI 和机器学习领域的开发人员和研究人员提供 GPU 实例、无服务器 GPU 和 AI 端点。

AutoEval 使用 RunPod 来执行模型评估。点击 AutoEval 笔记本中的“运行”按钮后，您将收到指示，您的 pod 已在[`www.runpod.io/console/pods`](https://www.runpod.io/console/pods)的 URL 上启动，您将看到您的运行 pod 实例。

根据您的模型，评估可能需要数小时。在我们的案例中，我们的基础模型`Mistral-7B-Instruct-v0.2`的评估在 11 小时 26 分钟后完成。

### RunPod 技巧与窍门

下面是 RunPod 中运行评估的一些技巧和窍门：

+   在您开始运行之前，您需要预先支付您的账户。如果不预先支付，您的作业将在几秒钟后无警告或消息终止。

+   如果您不确定您的评估是否成功，请检查您的 GitHub gist。如果您在 gist 条目中看到“错误：文件不存在”，下面的截图表明您的评估失败。您需要对其进行故障排除。

![图片](img/b18a0f08041c92743e05fa998a41bde7.png)

+   在您进行故障排除时，观察您的 CPU 利用率；如果达到 100%，请查看下面的截图；这通常表明现有的 pod 类型不足以处理工作负载；您需要一个更强大的 pod。访问 RunPod 的[GPU 云页面](https://www.runpod.io/console/gpu-cloud)并选择一个更合适的 pod。您现有的执行很可能会无痕迹地失败。您需要在 AutoEval 笔记本中输入您的新 GPU pod 类型并重新执行您的评估。

![图片](img/031d1a3cdac189a6b8d8a74c46e91d14.png)

+   您确实可以在 AutoEval 笔记本中开启“调试”功能；请查看下面的截图。然而，请注意，当您开启“调试”时，您需要手动终止您的 pod。如果您不手动终止您的 pod，它将继续运行，直到耗尽您的账户。所以如果您必须开启“调试”，请务必小心。

![图片](img/5e59f24d7c45ef8dbc27e306268180f2.png)

### 关于成本的一番话

在 RunPod 中运行评估的成本取决于您选择的 pod 类型。仅为了给您一个我们模型评估成本的概念：

+   在 Tesla V100-SXM2–32GB 上对基础模型进行评估耗时 11 小时 26 分钟，费用略低于 5.00 美元。这个特定实例仅在最近几天被 RunPod 停止使用。

+   在 NVIDIA RTX A5000 上对合并模型进行评估耗时 2 小时 12 分钟，费用不到 1.00 美元。

![图片](img/1806f490ebfe816db55306c2e98f17b4.png)

## AutoEval 结果

我们对基础模型 `Mistral-7B-Instruct-v0.2` 和合并模型 `MistralTrinity-7B-slerp` 的评估成功。评估结果已上传到我的 GitHub gists，[[这里](https://gist.github.com/wenqiglantz/df944610e352c38189c786c4eaaaae86)](https://gist.github.com/wenqiglantz/a74dd7df2a1f2d97b2db2d861a537ade) 和这里。由于结果长度较长，我们只列出以下摘要：

![图片](img/75c92835b94e4cf1f1f4c9ca686d9b90.png)![作者从 Excel 生成的图表](img/f6dd8057d2b4026482d4dc058428b363.png)

作者从 Excel 生成的图表

如我们所见，合并的 `MistralTrinity-7B-slerp` 在 AGIEval、GPT4ALL 和 BigBench 上优于基础模型 `Mistral-7B-Instruct-v0.2`，平均得分达到 56.82。基础模型在 TruthfulQA 任务上略占优势。

## 合并模型的微调

我们对合并模型感到满意。让我们更进一步。微调合并模型看看我们是否能获得更好的性能？

### 训练数据集

微调模型的关键是找到一个好的训练数据集。正如 Maxime 所推荐，Hugging Face 的 `databricks/databricks-dolly-15k` 是一个好的选择。这是一个由成千上万的 Databricks 员工生成的 15k 条记录的开源指令数据集。

我们首先需要确定基础模型的指令格式。根据 `Mistral-7B-Instruct-v0.2` 的 [模型卡片](https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.2)，指令需要以下格式：

```py
text = "<s>[INST] What is your favourite condiment? [/INST]"
"Well, I'm quite partial to a good squeeze of fresh lemon juice. It adds just the right amount of zesty flavour to whatever I'm cooking up in the kitchen!</s> "
"[INST] Do you have mayonnaise recipes? [/INST]"
```

Databricks 数据集有不同的格式：

![图片](img/eb9cf769cbfda8012e01ffbf4aa9616e.png)

因此，我们首先需要将 Databricks 数据集转换为基础模型可以消费的期望指令格式。让我们启动一个 [notebook](https://colab.research.google.com/drive/1sRy-FT4nqOKG9_K6i4txgDKYkOAdCfBQ?usp=sharing) 来进行转换。

我们首先加载 Hugging Face 数据集 `databricks/databricks-dolly-15k`。我们对其进行洗牌和切片，只取 1000 条记录（足够进行微调），将它们转换成指令数据集以微调我们的基础模型。下面是代码片段。

```py
from datasets import load_dataset
import re, json

# Load the dataset
dataset = load_dataset('databricks/databricks-dolly-15k')

# Shuffle the dataset and slice it
dataset = dataset['train'].shuffle(seed=42).select(range(1000))
print(len(dataset))

# Define a function to transform the data
def transform_conversation(example):

    # Directly access the data from the example
    instruction = example.get('instruction', '')
    response = example.get('response', '')

    # Convert the input data to the desired format
    formatted_output = f"<s>[INST] {instruction} [/INST] {response}</s>n"
    return {'text': ''.join(formatted_output)}

# Apply the transformation
transformed_dataset = dataset.map(transform_conversation)
```

我们然后将转换后的数据集推送到 Hugging Face hub，以便我们可以在下面的微调步骤中使用它。

```py
!pip install -q huggingface_hub
from huggingface_hub import create_repo , HfApi
from google.colab import userdata

username = "wenqiglantz" # change to your username

dataset_name = "databricks-dolly-1k"

# Defined in the secrets tab in Google Colab
api = HfApi(token=userdata.get("HF_TOKEN"))

# Create empty dataset repo
api.create_repo(
    repo_id = f"{username}/{dataset_name}",
    repo_type="dataset", # be sure to use dataset here, not model 
    exist_ok=True,
)

transformed_dataset.push_to_hub(f"{username}/{dataset_name}")
```

### 使用 QLoRA 进行监督微调

现在，我们已准备好使用新转换的 Databricks 数据集微调我们的合并模型。查看微调 [notebook](https://colab.research.google.com/drive/1B2qu1P8ABPaYEAFuQT2P9VhrTZn6MS5y?usp=sharing) 以获取详细步骤。

我们使用参数高效的微调技术 QLoRA（量化低秩适配器）。它结合了高精度计算技术和低精度存储方法。这有助于保持模型大小小，同时确保模型高性能和准确。

我们直接使用 NF4 类型以 4 位精度加载合并模型 `MistralTrinity-7B-slerp`，并使用 databricks 数据集进行 1 个周期的训练。

```py
################################################################################
# bitsandbytes parameters
################################################################################
# Activate 4-bit precision base model loading
use_4bit = True
# Compute dtype for 4-bit base models
bnb_4bit_compute_dtype = "float16"
# Quantization type (fp4 or nf4)
bnb_4bit_quant_type = "nf4"
# Activate nested quantization for 4-bit base models (double quantization)
use_nested_quant = False

...

# Load base model
model = AutoModelForCausalLM.from_pretrained(
    model_name,
    quantization_config=bnb_config,
    device_map=device_map
)
print(model)

model.config.use_cache = False
model.config.pretraining_tp = 1

# Load Mistral tokenizer
tokenizer = AutoTokenizer.from_pretrained(model_name, trust_remote_code=True)
tokenizer.pad_token = tokenizer.eos_token
tokenizer.padding_side = "right" # Fix weird overflow issue with fp16 training

# Load LoRA configuration
peft_config = LoraConfig(
    lora_alpha=lora_alpha,
    lora_dropout=lora_dropout,
    r=lora_r,
    bias="none",
    task_type="CAUSAL_LM",
    target_modules=[
        "q_proj",
        "k_proj",
        "v_proj",
        "o_proj",
    ],
)
...
```

我们对其进行 1 个周期的训练，共 250 步：

![](img/d999931b40d270244b6490f5d242a052.png)

TensorBoard 显示了相当好的训练损失曲线向下，尽管那个锯齿状曲线并不理想：

![笔记本中的 TensorBoard 图表](img/2b2adf61853d7b09b1d18e9779fd0164.png)

笔记本中的 TensorBoard 图表

### AutoEval 监督微调模型

现在我们运行 AutoEval 笔记本来查看经过微调的模型 `MistralTrinity-7B-slerp-finetuned-dolly-1k` 与合并模型 `MistralTrinity-7B-slerp` 和基础模型相比的表现如何。结果见下文。

![](img/8fdf2741acb5b7d91bc5d77553d10383.png)

哎呀！不太理想。我原本希望微调模型能表现出更好的性能。但很明显，它在所有类别中的表现都劣于合并模型。尽管它在 AGIEval、GPT4ALL 和 BigBench 中优于基础模型。这似乎表明微调对合并模型没有产生积极的影响。

我对此感到好奇，于是联系了 Maxime，并被告知监督微调在合并模型上表现不佳，因为合并模型已经进行了微调。他建议使用 DPO（直接偏好优化）代替，它不会出现这个问题。查看他的文章了解更多关于 DPO 以及如何在微调模型中应用它的细节：[使用直接偏好优化微调 Mistral-7b 模型](https://medium.com/towards-data-science/fine-tune-a-mistral-7b-model-with-direct-preference-optimization-708042745aac)。

### 使用 DPO 进行微调

让我们继续前进，并尝试使用 DPO 对合并模型进行微调。

传统上，将 LLM 与人类偏好对齐涉及强化学习（RL），这是一个复杂且资源密集的过程。DPO 采用不同的路线。它直接根据一组显式的人类偏好数据集优化 LLM。这个数据集通常包括提示和首选及不首选的响应。利用这些信息，DPO 微调 LLM 以偏好首选响应并抑制不首选的响应。

DPO 是一种比传统的 RLHF 方法更快、更优雅的微调模型的方式。它省略了奖励模型，而是直接使用偏好数据来微调模型。

DeepLearning.ai 的创始人 Andrew Ng 在阅读完关于 DPO 的论文后，想要给论文的作者们一个"[热烈的掌声](https://www.linkedin.com/posts/andrewyng_ai-discovers-new-antibiotics-openai-revamps-activity-7151282706947969025-WV2v?utm_source=share&utm_medium=member_desktop)"。

收集一组好的偏好数据集是 DPO 微调中最具挑战性的部分。幸运的是，Maxime 提供了他的样本偏好数据集[mlabonne/chatml_dpo_pairs](https://huggingface.co/datasets/mlabonne/chatml_dpo_pairs)，我们可以用它来进行我们的实验。

按照 Maxime 的指示，我们在这个[Colab 笔记本](https://colab.research.google.com/drive/1bgesqzM45mWBBT28Xayu81HK-PeJzjmj?usp=sharing)中添加了我们的合并模型的 DPO 微调的所有步骤：

+   加载偏好数据集。

+   定义`LoraConfig`。

+   加载我们的合并模型和一个与合并模型相同的参考模型，这是 DPO 训练所需的步骤。

+   调用`DPOTrainer`来训练我们的合并模型。

您将需要 Colab Pro+计划才能获得访问 A100 的权限来完成此任务。DPO 微调花费了大约一个半小时。运行细节可以在我的[Weights & Biases 项目](https://wandb.ai/wenqiglantz/huggingface/runs/sxbgd33f)中找到。在步骤 50 之后，训练/损失曲线下降并基本平稳，这很引人注目。

![图片](img/0a3331f5569ae073a5fd1456471ded7a.png)

### DPO 微调模型的自动评估结果

在 RunPod 上的 NVIDIA A5000 上运行 2 小时 40 分钟后，我们的 DPO 微调合并模型的评估完成。评估结果可以在我的[GitHub gist](https://gist.github.com/wenqiglantz/15bd2253caa02cab2d5a06b32f6fb451)中找到。表现如何？让我们比较一下：

![图片](img/e9a983af6153120e2aabcae33e8b7245.png)

`MistralTrinity-7B-slerp-dpo`是明显的赢家！在所有评估任务中均取得了最高的评估分数，平均得分为 57.89，比合并模型`MistralTrinity-7B-slerp`高出 1%以上，比基础模型`Mistral-7B-Instruct-v0.2`高出 3%！真正令人印象深刻。DPO 发挥了它的魔力！

## 模型家族树

Maxime 又发布了一个酷炫的工具，[模型家族树](https://www.linkedin.com/posts/maxime-labonne_i-updated-my-tool-to-visualize-model-family-activity-7154462223006928896-Ah8l?utm_source=share&utm_medium=member_desktop)，它也可在他的[Hugging Face Space](https://huggingface.co/spaces/mlabonne/model-family-tree)上找到。让我们使用[他的笔记本](https://colab.research.google.com/drive/1s2eQlolcI1VGgDhqWIANfkfKvcKrMyNr?usp=sharing)来检查我们的微调合并模型的家族树：

![图片](img/80c0ba9becd81b3731694cae98eddbca.png)

此外，这是我们的合并模型`MistralTrinity-7B-slerp-dpo`的美丽家族树：

![图片](img/ac98c728402117ce007631c51d9e3931.png)

## 摘要

在本文中，我们探讨了模型合并、模型评估和模型微调技术。我们应用了 Maxime 的 [llm-course](https://github.com/mlabonne/llm-course) GitHub 仓库中的两个工具和多个笔记本：LazyMergekit、LLM AutoEval、SFT with QLoRA 以及 DPO 微调。我们得出以下结论：

+   我们合并的模型 `MistralTrinity-7b-slerp` 在 AGIEval、GPT4ALL 和 BigBench 任务上优于其基础模型，平均得分达到 56.82，比基础模型高出近 2%。

+   在合并模型上进行的监督微调没有带来任何积极性能提升，因为使用 SLERP 合并方法的合并模型已经进行了监督微调。

+   使用 DPO 微调合并模型揭示了所有 AutoEval 任务的最高评估分数，平均得分为 57.89，比合并模型高出 1% 以上，比基础模型高出 3%。

看到我们可以如何操纵语言模型以获得最佳性能，这确实令人着迷。这确实是一次令人兴奋的探索！开源模型超越专有模型的可能性正在呈指数级增长！

以下是我们在这篇文章中使用过的笔记本列表。它们也位于 [我的 GitHub 仓库](https://github.com/wenqiglantz/llmops) 中：

+   [模型合并 Colab 笔记本](https://colab.research.google.com/drive/1glt1fhS0eXiqIwQZfoH_Z-PfyMIvweXb?usp=sharing)

+   [数据集 Colab 笔记本](https://colab.research.google.com/drive/1sRy-FT4nqOKG9_K6i4txgDKYkOAdCfBQ?usp=sharing)

+   [监督微调 Colab 笔记本](https://colab.research.google.com/drive/1B2qu1P8ABPaYEAFuQT2P9VhrTZn6MS5y?usp=sharing)

+   [使用 DPO 微调 Colab 笔记本](https://colab.research.google.com/drive/1bgesqzM45mWBBT28Xayu81HK-PeJzjmj?usp=sharing)

+   [AutoEval Colab 笔记本](https://colab.research.google.com/drive/1T_kn_n9N5LH0_aF5wpsNfNcY7HWJJql3?usp=sharing)

Happy coding!

### 参考文献：

+   [使用 mergekit 合并大型语言模型](https://towardsdatascience.com/merge-large-language-models-with-mergekit-2118fb392b54)

+   [mergekit GitHub 仓库](https://github.com/cg123/mergekit)

+   [llm-autoeval GitHub 仓库](https://github.com/mlabonne/llm-autoeval)

+   [AGIEval GitHub 仓库](https://github.com/ruixiangcui/AGIEval)

+   [databricks-dolly-15k Hugging Face 数据集](https://huggingface.co/datasets/databricks/databricks-dolly-15k)

+   [Mistral-7B-Instruct-v0.2 Hugging Face 模型卡片](https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.2)

+   [在 Colab 笔记本中微调您自己的 Llama 2 模型](https://mlabonne.github.io/blog/posts/Fine_Tune_Your_Own_Llama_2_Model_in_a_Colab_Notebook.html)

+   [在 Google Colab 中微调 Llama 2](https://colab.research.google.com/drive/1PEQyJO1-f6j0S_XJ8DV50NkpzasXkrzd?usp=sharing)

+   [从 mercity.ai 的 QLoRA 微调](https://www.mercity.ai/blog-post/guide-to-fine-tuning-llms-with-lora-and-qlora)
