# 时间序列对 LLMs 来说并没有那么不同

> 原文：[`towardsdatascience.com/time-series-are-not-that-different-for-llms-56435dc7d2b1`](https://towardsdatascience.com/time-series-are-not-that-different-for-llms-56435dc7d2b1)

基础模型推动了计算语言学[`towardsdatascience.com/what-are-the-data-centric-ai-concepts-behind-gpt-models-a590071bb727`](https://towardsdatascience.com/what-are-the-data-centric-ai-concepts-behind-gpt-models-a590071bb727)和计算机视觉[`medium.com/towards-data-science/the-data-centric-ai-concepts-in-segment-anything-8eea556ac9d`](https://medium.com/towards-data-science/the-data-centric-ai-concepts-in-segment-anything-8eea556ac9d)领域最近的发展，并在人工智能（AI）中取得了巨大成功。成功基础模型的关键思想包括：

1.  巨大的数据规模：庞大的多样化训练数据覆盖了全面的分布，使模型能够近似任何潜在的测试分布。

1.  可迁移性：记忆和回忆学习信息的机制，如提示[1]和自监督预训练[2]，使模型能够有效地适应新任务。

![时间序列基础模型在 LLMs 成功后变得更加活跃。图片来自论文 https://arxiv.org/pdf/2403.14735.](img/f41490da7dfef8f5613b05339266184a.png)

时间序列基础模型在 LLMs 成功后变得更加活跃。图片来自论文 [`arxiv.org/pdf/2403.14735`](https://arxiv.org/pdf/2403.14735)。

### **大型时间序列基础模型（LTSM**）

在计算语言学领域的基础模型成功之后，越来越多的研究努力旨在在其他类型的序列数据（时间序列）中复制这种成功。

与大型语言模型（LLMs）类似，大型时间序列基础模型（**LTSM**）旨在从大量且多样化的时间序列数据中学习以进行预测。训练好的基础模型可以针对各种任务进行微调，例如异常检测或时间序列分类。

尽管时间序列基础模型的概念已经存在一段时间，并且已经探索了各种神经网络架构（MLP、RNN、CNN），但由于数据数量和质量的问题，没有一种实现了零样本预测。在 LLMs 成功之后，开始了更广泛的研究努力，旨在利用从自然语言数据中学到的序列信息进行时间序列建模。

### 为什么 LLMs 可以用于时间序列数据？

语言模型和时间序列模型之间的主要联系在于，它们的输入数据都是序列数据，主要区别在于数据编码的方式以及它们旨在捕捉的模式的类型和结构。

对于大型语言模型，输入句子中的单词通过分词编码成整数序列，然后通过嵌入查找过程转换成数值向量。

![图片](img/2062de27d94e3e35fdf25b68133cb2b5.png)![使用 https://tiktokenizer.vercel.app 和 https://projector.tensorflow.org/的标记化和嵌入查找示例。图片由作者提供。](img/14ac3526fd76aebbfe8a3715d8414a24.png)

使用[`tiktokenizer.vercel.app`](https://tiktokenizer.vercel.app)和[`projector.tensorflow.org/`](https://projector.tensorflow.org/)的标记化和嵌入查找示例。图片由作者提供。

同样，时间序列数据也可以被标记化为一系列符号表示。下图展示了将包含 100 个时间戳的时间序列转换为长度为 5 的序列的示例，其中序列中的每一步由一个 4 维特征向量表示。时间序列可以通过滑动窗口进行分段，并对提取的统计值（例如，平均值、标准差、最小值、最大值）进行离散化，以表示每个窗口。

![图片](img/8ab72df245275daa063bfaaa2fa168da.png)![简单的符号表示示例（左）；利用 LLM 进行时间序列建模的示例（右）。图片由作者提供。](img/335ab956e1aeb3f5138fbb860187a519.png)

简单的符号表示示例（左）；利用 LLM 进行时间序列建模的示例（右）。图片由作者提供。

这样，在综合语料库上训练的大型语言模型可以被视为类似于从现实世界数据中发现的广泛数值模式学习的大时间序列模型（**LTSM**）。因此，时间序列预测问题可以表述为下一个单词预测问题。实现最佳性能和零/少量预测的关键挑战在于对齐时间序列标记和自然语言标记之间的语义信息。

### 如何为时间序列建模重新编程 LLM

为了应对这一挑战，研究人员正在从训练大型语言模型的各个方面研究弥合时间序列和自然语言之间信息差距的方法。下表显示了两种数据类型的组件比较以及每个组件的代表性作品。

![在自然语言数据和时间序列数据上微调/重新编程 LLM 的比较。图片由作者提供。](img/1773b7f2a15b723d04611af156796050.png)

比较在自然语言数据和时间序列数据上微调/重新编程 LLM。图片由作者提供。

通常，将大型语言模型（LLM）重新编程用于时间序列建模与将其微调到特定领域类似。这个过程涉及几个关键步骤：标记化、基础模型选择、提示工程和定义训练范式。

**对时间序列数据进行分词**可以通过符号表示来实现。而不是依赖于手动离散化和启发式特征提取，可以使用一个简单的线性层或一个[预训练分词器](https://arxiv.org/pdf/2403.07815) [3] 将时间序列数据的段映射到潜在嵌入空间中的标记，从而使分词时间序列更好地适应 LLM。

**基础模型**可以通过在不同架构的目标之间建立类比来选择。例如，句子分类可以对应于时间序列分类或异常检测，而下一个单词预测可以对应于时间序列预测。

**提示**时间序列数据可以依赖于关于数据的文本信息（例如，数据集或任务描述）或从每个时间序列中提取全局统计特征以突出不同数据集之间的总体差异。

**时间序列数据的训练范式**通常遵循与自然语言处理中使用的类似方法。这些方法包括从头开始使用相同的模型架构进行训练而不使用预训练权重，或者在预训练权重上进行微调，或者训练一个并行适配器（例如 LoRA）以适应时间序列数据。每种方法都有不同的计算成本，这些成本与性能结果不一定呈正相关。

因此，在每一步都有多种选择，我们如何确定最佳选项以创建一个具有最佳性能的更具泛化能力的模型？

### 理解训练大型时间序列模型中的不同设计选择

为了理解每一步选择的优势和劣势，我们最近发表的论文**LTSM-bundle**研究了不同选择在开源基准数据集上的组合，并提供了一个开源基准框架，使公众能够重新编程和基准测试他们自己的时间序列数据上的不同选择 LLM。

![基准框架的示意图。图由作者提供。](img/5fba683cac44ff29d6201b76d4b6bcf6.png)

基准框架的示意图。图由作者提供。

具体来说，我们深入研究了如何通过考虑各种因素来训练 LTSM 模型，例如不同的提示模型的方式、如何分解数据、训练方法、选择正确的基模型、我们拥有的数据量以及数据集的多样性。在检查当前方法的基础上，我们提出了一个名为“时间序列提示”的新想法。这种方法通过从训练数据中提取关键特征来创建提示，为每个数据集提供了一个坚实的统计概述。

我们根据预测误差（均方误差/绝对误差）评估不同的选择，数字越低，模型越好。研究中的关键发现包括：

1.  简单的统计提示（TS Prompt）在增强 LTSM 模型的训练方面优于文本提示，使用统计提示比不使用提示的场景性能更优。

![比较不同的提示策略。图片由作者提供。](img/a0e0f1da2e7e44148e52e37bb6a97ad0.png)

比较不同的提示策略。图片由作者提供。

1.  使用可学习的线性层对时间序列进行分词，对于训练 LTSM 模型来说效果更好，尤其是在处理来自不同领域的数据时，比其他分词方法更有效。

![比较不同的分词器。图片由作者提供。](img/cd071aeffa9382901194f2e8b598c4d8.png)

比较不同的分词器。图片由作者提供。

1.  从头开始训练在初期可能表现良好，但由于参数数量庞大，存在过拟合的风险。全微调通常能实现最佳性能，并且比从头开始训练快两倍地收敛，确保高效和有效的预测。

![比较不同的训练范式。图片由作者提供。](img/01c0536da3c56408b2cb908ae0067960.png)

比较不同的训练范式。图片由作者提供。

1.  较小的模型在长期预测（336 和 720 步）中表现出高达 2% 的更好性能，而中等大小的模型在短期预测（96 和 192 步）中优于较大的模型，这是由于较大模型中可能存在的过拟合问题。

![比较不同的基础模型选择。图片由作者提供。](img/c110be6f5016ecb854205d5f5ca4e673.png)

比较不同的基础模型选择。图片由作者提供。

1.  增加数据量并不一定与模型性能的改善正相关，因为每个数据集的数据量增加会增加训练时间序列的粒度，这可能会降低模型的一般化能力。但增加数据集的多样性通常会导致性能提升。

![数据集数量（右侧），DS 率指的是下采样率，率越高，数据越少。数据集多样性（左侧）。图片由作者提供。](img/9dfcb0754a3e1d882d9d3d2db37d4e00.png)

数据集数量（右侧），DS 率指的是下采样率，率越高，数据越少。数据集多样性（左侧）。图片由作者提供。

1.  将所有这些要点打包成一个 LTSM 模型（LTSM-Bundle），该模型在重新编程 LLM 用于时间序列和基于 Transformer 的时间序列预测模型的所有现有方法中表现更优。

![与现有框架的比较。图片由作者提供。](img/c1a7db8f708e49343b8d2771641b2a01.png)

与现有框架的比较。图片由作者提供。

### 重新编程一个 LTSM 吧！

想尝试重新编程自己的 LTSM 吗？这里提供了 LTSM-bundle 的教程：[`github.com/daochenzha/ltsm/blob/main/tutorial/README.md`](https://github.com/daochenzha/ltsm/blob/main/tutorial/README.md)

**步骤 1：创建一个虚拟环境。克隆并安装需求和相关仓库。**

```py
conda create -n ltsm python=3.8.0
conda activate ltsm
git clone [[email protected]](/cdn-cgi/l/email-protection):daochenzha/ltsm.git
cd ltsm
pip3 install -e .
pip3 install -r requirements.txt
```

**第 2 步：准备您的数据集。确保您的本地数据文件夹如下所示：**

```py
- ltsm/
    - datasets/
        DATA_1.csv/
        DATA_2.csv/
        DATA_3.csv/
    ...
```

**第 3 步：从训练、验证和测试数据集中生成时序提示**

```py
python3 prompt_generate_split.py
```

**第 4 步：在‘./prompt_data_split’文件夹中找到生成的时序提示。然后运行以下命令以完成提示的最终化：**

```py
# normalizing the prompts
python3 prompt_normalization_split.py --mode fit

#export the prompts to the "./prompt_data_normalize_split" folder
python3 prompt_normalization_split.py --mode transform 
```

**最终步骤：在 gpt2-medium 上使用时序提示和线性标记化训练您自己的 LTSM。**

```py
python3 main_ltsm.py 
    --model LTSM 
    --model_name_or_path gpt2-medium 
    --train_epochs 500 
    --batch_size 10 
    --pred_len 96 
    --data_path "DATA_1.csv DATA_2.csv" 
    --test_data_path_list "DATA_3.csv" 
    --prompt_data_path "prompt_bank/prompt_data_normalize_split" 
    --freeze 0 
    --learning_rate 1e-3 
    --downsample_rate 20 
    --output_dir [Your_Output_Path] 
```

在我们的论文和 GitHub 仓库中查看更多详细信息：

论文：[`arxiv.org/pdf/2406.14045`](https://arxiv.org/pdf/2406.14045) 代码：[`github.com/daochenzha/ltsm/`](https://github.com/daochenzha/ltsm/tree/main)

参考文献：

[1] 刘鹏飞，等人。“预训练、提示和预测：自然语言处理中提示方法的系统综述。”*ACM 计算调查* 55.9 (2023): 1–35.

[2] 刘晓，等人。“自监督学习：生成式或对比式。”*IEEE 知识数据工程杂志* 35.1 (2021): 857–876.

[3] 安萨里，阿卜杜勒·法蒂尔，等人。“Chronos：学习时序的语言。”*arXiv 预印本 arXiv:2403.07815* (2024).
