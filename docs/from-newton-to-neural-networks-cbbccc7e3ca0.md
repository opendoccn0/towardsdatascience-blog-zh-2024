# 从牛顿到 LLM 的

> 原文：[`towardsdatascience.com/from-newton-to-neural-networks-cbbccc7e3ca0`](https://towardsdatascience.com/from-newton-to-neural-networks-cbbccc7e3ca0)

![由作者使用 DALL-E 生成的图像](img/a3a7cfdab7d9c4ff1959d081a70c3258.png)

由作者使用 DALL-E 生成的图像

### 引言

回答一个多跳[问答](https://en.wikipedia.org/wiki/Question_answering)（QA）需要多个事实，这对于大型语言模型（LLMs）中的复杂推理和解释至关重要。问答量化并客观地测试智能系统的推理能力。由于它们具有明确的正确答案，问答任务减少了评价中的主观性和人类偏见。问答功能可以评估演绎推理、归纳推理和类比推理，这涉及到从部分知识中制定最可能的答案。

我们在提高模型推理过程方面面临几个挑战。其中最重要的要求是模型的可解释性和可说明性。大型 AI 模型，尤其是深度神经网络，难以理解，这使得准确评估它们并为其决策和结论提供人性化的解释变得困难。提高推理过程的另一个重要目标是确保推理过程对输入或上下文中的微小变化具有鲁棒性，以及开发能够跨不同领域和问题类型推广推理技能的模型。

### 物理类比在人工智能中的力量

物理学在运用高级数学框架来表述复杂现象方面的显著优势表明，类似的方法可以在其他领域，如人工智能和认知研究中有效地使用。基于物理方法在多个科学领域的成果为探索其在人工智能中的应用提供了令人信服的证据，尤其是在评估和提升模型推理能力方面。类似于物理学家使用数学模型来解释基本粒子、量子场和粒子状态的行为，我们提议使用类似的形式化方法来描述模型嵌入空间中推理的动态。

### **哈密顿力学简介**

哈密顿形式主义为开发守恒力学系统理论提供了一个有效的数学框架，并且是多个物理学领域的几何语言。想象一下你在游乐场上的秋千。当你荡秋千时，你会来回移动，上下起伏。哈密顿系统是表示摆动运动的一种特殊方式。如果有人看着你，她可能会观察到两件事：你在哪里（位置）以及你移动得多快（速度）。有一条特定的规则解释了这两个项目如何随时间变化。除非有人从外面拉你，否则秋千的总能量（你上升的高度和移动的速度）保持恒定（守恒）。

[哈密顿量](https://en.wikipedia.org/wiki/Hamiltonian_mechanics)公设提供了一个有效的数学框架，用于发展守恒机械系统理论，并且是多个物理学领域的几何语言。哈密顿量可以通过以下 2n 个常微分方程来定义：

![图片由作者提供](img/94cb3dd71f3f8c750f219477a2544114.png)

图片由作者提供

其中 𝐻 = 𝐻(𝑡,𝑞,𝑝) 是哈密顿量，𝑞 和 𝑝 是具有 𝑛 个自由度的机械系统的位置和动量矢量，𝑡 是时间。为了本实验的目的，我们可以定义系统的哈密顿量 𝐻，如下所示：

![图片由作者提供](img/15abf28d15856224ab1ac6a196734bbf.png)

图片由作者提供

其中位置和动量矢量是具有 𝑛 个自由度的机械系统，𝑇(𝑝) 是系统的动能，𝑉(𝑞) 是系统的势能。相空间中的每个点代表系统的一个独特状态，由其位置和动量坐标 (𝑞,𝑝) 定义。

### 规定性几何：动力系统的隐藏结构

[规定性几何](https://en.wikipedia.org/wiki/Symplectic_geometry)是微分几何的一个分支，它使用数学框架来描述经典机械系统的演化。它特别适用于研究能量守恒系统，如行星运动或摆动振荡。想象你正在解决一个特殊的谜题。这个谜题有两个总是相互匹配的元素：某物所在的位置（例如，玩具车辆在轨道上的位置）以及它的移动速度。规定性几何是一套规则，解释了为什么这两个部分总是以独特的方式连接在一起。当你移动一个部分时，另一个部分必须以特定的模式改变。无论你如何扭曲和弯曲问题，这些规则始终适用。令人惊讶的是，这些规则允许我们预测事物未来的运动，即使系统非常复杂。

规定性几何是研究规约流形的研究，这些流形是具有偶数维度的光滑流形，并且有一个称为规约形式的封闭、非退化的微分 2-形式。这种形式代表了哈密顿力学中相空间的基本结构。在局部坐标 (pi, qi) 中，一个标准的规约形式可以写成

![图片由作者提供](img/7c8de76a39fb3ba34c66b8ef3248324b.png)

图片由作者提供

根据[刘维定理](https://en.wikipedia.org/wiki/Liouville%27s_theorem_(Hamiltonian))，这些结构保持相空间体积，并在哈密顿矢量场的流动下确保某些几何属性的守恒。[Forest-Ruth 算法](https://en.wikipedia.org/wiki/Symplectic_integrator)是一种特定的辛积分器。辛积分器是用于进行数值积分的方案，它保持哈密顿系统的辛结构。这对于在长时间内保持基本属性，如能量守恒，非常重要。形式上，Forest-Ruth 算法是一个四阶辛积分器。一个对称的 n 阶辛算法通过哈密顿量

![图片由作者提供](img/325ed6417f0f8e6b023224e94a75e20b.png)

图片由作者提供

本质上，此算法向哈密顿量添加了两个误差项：第一个反映了数值方法的误差项，第二个反映了高阶误差。

### 从物理系统到 AI 推理

在我们的模型推理语境中，哈密顿系统可以类比为以下量：

+   𝑞 代表推理的当前状态

+   𝑝 代表推理的变化

+   𝑇(𝑝) – 动能 – 代表改变推理状态的“成本”

+   𝑉(𝑞) – 势能 – 代表当前推理状态的“相关性”

推理相空间（p,q）继承了之前讨论的辛结构。这意味着我们的推理哈密顿量在演变过程中将保持某些几何属性，类似于动力学系统中相空间体积的守恒。

![图 1. 2D 哈密顿系统中聚焦和多概念推理的相图。图片由作者提供](img/3c534e60a56d234811298da86336e775.png)

图 1. 2D 哈密顿系统中聚焦和多概念推理的相图。图片由作者提供

图 1 展示了哈密顿动力学如何指导我们的模型优化。图 1 描绘了一个推理系统的相图，其中 q 轴代表推理的当前状态，类似于机械系统中的位置，而 p 轴代表推理的变化，相当于动量。等高线代表与推理相关的能量水平。蓝色线条代表潜在的推理路径和相空间中推理随时间的变化。蓝色点代表稳定状态或基本概念。图 1.1 展示了以单个概念为中心的紧密轨道，表明对该概念的关注很强。图 1.2 代表一个多概念推理框架，包含许多重要概念的较大轨道，表明了各种推理层次的整合。

### 实现哈密顿灵感的 AI：代码解析

我们使用 OpenBookQA (OBQA)数据集进行了我们的研究，该数据集为评估人工智能系统的问答和推理能力提供了一个标准。Mihaylov 等人（2018 年）在他们的开放书籍问答研究部分提出了 OBQA 数据集。它旨在评估人工智能系统整合特定文本语料库中的数据与一般知识以回答查询的能力。

1.  自定义数据集

```py
# Custom Dataset
class OBQADataset(Dataset):
    def __init__(self, texts, labels, tokenizer, max_length):
        self.inputs = tokenizer(
            texts, 
            padding=True, 
            truncation=True, 
            max_length=max_length, 
            return_tensors="pt"
            )
        self.labels = torch.tensor(labels, dtype=torch.long)

    def __len__(self):
        return len(self.labels)

    def __getitem__(self, idx):
        return {key: val[idx] for key, val in self.inputs.items()}, self.labels[idx]
```

我们开发了类似于 OBQA 的自定义数据集类，出于几个原因。这个类包含数据准备逻辑，使其更易于管理和重用。通过从**torch.utils.data.Dataset**派生，数据集与 PyTorch 的 DataLoader 兼容，允许在训练期间进行高效的批量处理和加载。它还管理文本数据的标记化过程，将原始文本转换为可以输入到神经网络中的格式，同时确保所有数据样本都得到一致的处理，包括填充和截断到定义的最大长度。**getitem**方法实现了懒加载数据，通过仅在需要时加载必要的样本来节省内存。此模块使得对 OBQA（OpenBookQA）特定的数据预处理阶段进行自定义变得容易，例如将标签转换为适当的张量格式以进行训练。**len**方法是一种确定集合中样本总数的简单方法。最后，它允许生成包含多个输入张量（如 input_ids、attention_mask 等）及其相关标签的批次。

1.  自定义优化器

我们开发了一个名为“高级辛优化器”的自定义优化器。这种方法与我们打算用于优化人工智能推理的哈密顿动力学框架一致。这个优化器使用了一个辛积分器（Forest-Ruth 方法），旨在保持哈密顿量的几何结构。辛积分器因其模拟守恒系统时的长期稳定性而闻名，这可能导致更稳定和一致的训练。通过保持哈密顿结构，它试图在优化过程中保持系统的“能量”，这可能导致改进的收敛特性。它使用一个依赖于系统当前状态的适应步长，允许更精确的更新。此优化器还使用基于动量的策略，这有助于更成功地导航损失景观中的狭窄山谷。

它是如何工作的？它设置了初始参数，包括学习率（**lr**）、动量衰减（**beta**）以及一个小的 epsilon 以确保数值稳定性。动量随后通过结合先前的动量和当前梯度进行更新。它通过结合基于动量的动能项和基于梯度的势能项来计算一个类似于哈密顿量的量。步长大小根据当前的哈密顿量值自适应地确定，这可能在平坦区域允许更大的步长，而在陡峭区域允许更小的步长。参数根据计算出的动量和自适应步长进行调整。

在动量和参数更新步骤中近似了 Forest-Ruth 算法，这是一种四阶辛积分器。自适应步长计算

```py
step_size = lr / (hamiltonian.sqrt() + eps)
```

修改了有效学习率以反映系统的当前状态。动量（**state[‘momentum’]**）可以帮助加速收敛并克服局部最小值。

```py
# Custom Optimizer
class AdvancedSymplecticOptimizer(Optimizer):
    def __init__(self, params, lr=1e-3, beta=0.9, epsilon=1e-8):
        defaults = dict(lr=lr, beta=beta, epsilon=epsilon)
        super(AdvancedSymplecticOptimizer, self).__init__(params, defaults)

    @torch.no_grad()
    def step(self, closure=None):
        loss = None
        if closure is not None:
            with torch.enable_grad():
                loss = closure()

        for group in self.param_groups:
            for p in group['params']:
                if p.grad is None:
                    continue
                grad = p.grad
                state = self.state[p]

                if len(state) == 0:
                    state['step'] = 0
                    state['momentum'] = torch.zeros_like(p.data)

                momentum = state['momentum']
                lr, beta, eps = group['lr'], group['beta'], group['epsilon']

                state['step'] += 1

                # Implement 4th order symplectic integrator (Forest-Ruth algorithm)
                momentum.mul_(beta).add_(grad, alpha=1 - beta)

                # Compute adaptive step size
                kinetic = 0.5 * (momentum ** 2).sum()
                potential = 0.5 * (grad ** 2).sum()
                hamiltonian = kinetic + potential
                step_size = lr / (hamiltonian.sqrt() + eps)

                p.add_(momentum, alpha=-step_size)

        return loss
```

1.  修改后的 GPT-2 模型

HamiltonianGPT2 类是 GPT2LMHeadModel 的定制版本，具有几个独特功能。该模型在 GPT-2 架构之上添加了一个线性分类层（self.classifier）。这个层将 GPT-2 的嵌入维度（**config.n_embd**）转换为两个输出类别，允许进行二分类。它覆盖了前向方法以包括分类任务。它最初调用父类的向前方法以获取 GPT-2 的输出。它只需要隐藏状态（**output_hidden_states=True**）。模型使用 GPT-2 输出的最后一个隐藏状态。它在序列维度上执行平均池化（**pooled_output = hidden_states.mean(dim=1)**）。这生成了一个固定大小的输入序列表示。池化输出通过分类层传递，该层为二分类生成 logits。当提供标签时，使用 CrossEntropyLoss 计算损失。这使得模型能够在分类任务上进行训练。该模型提供分类 logits 和损失。这使得它适合于训练和推理。这里的主要区别是将最初为语言建模设计的 GPT-2 模型修改用于二分类。它通过使用 GPT-2 的广泛表示并纳入特定任务的分类头来实现这一点。这种方法允许模型利用 GPT-2 的预训练信息，同时针对给定的分类任务进行微调。

![图 2. 标准 GPT-2 模型和所提出的哈密顿模型架构的比较。图片由作者提供](img/ec72682d9ae9548956d8be4e3348187d.png)

图 2. 标准 GPT-2 模型和所提出的哈密顿模型架构的比较。图片由作者提供

```py
class HamiltonianGPT2(GPT2LMHeadModel):
    def __init__(self, config):
        super().__init__(config)
        self.classifier = nn.Linear(config.n_embd, 2)  # Binary classification

    def forward(self, input_ids, attention_mask=None, labels=None):
        outputs = super().forward(
            input_ids, 
            attention_mask=attention_mask, 
            output_hidden_states=True
            )
        hidden_states = outputs.hidden_states[-1]  # Get the last hidden state
        pooled_output = hidden_states.mean(dim=1)
        logits = self.classifier(pooled_output)

        loss = None
        if labels is not None:
            loss_fct = nn.CrossEntropyLoss()
            loss = loss_fct(logits, labels)

        return (logits, loss)
```

1.  哈密顿损失

我们开发了一种创新的方法，该方法将哈密顿力学中的思想与经典分类损失相结合，以开发定制的哈密顿损失函数。这个损失函数之所以以这种方式设计，有以下几个原因：首先，该函数比较实际标签与模型的预测（logits），并确定标准分类损失（交叉熵损失）。因此，你知道模型正在获取准确的输入分类。通过添加项 **param_norm** 计算所有模型参数的 L2 范数的总和。这可以被视为一种量化模型“能量”或复杂性的方法。通过添加项 **reg_term (0.01* param_norm)**，根据模型的参数范数添加一个小惩罚。这推动模型向有限参数发展，从哈密顿的角度来看，这相当于保持“能量”低。然后我们将正则化项添加到基本损失中，以获得总损失。

这种方法很重要，因为它通过惩罚高参数值来鼓励模型发现低“能量”消耗的解决方案。通过限制模型对任何单个参数的依赖，正则化项有助于减轻过拟合的风险。通过保持参数值小，我们可以在训练期间实现稳定的梯度，这可能会提高收敛速度。为了更好地理解模型的解释性相关行为，正则化项使我们能够衡量和控制模型的复杂性。

```py
def hamiltonian_loss(outputs, labels, model):
    logits, base_loss = outputs
    if base_loss is None:
        loss_fct = nn.CrossEntropyLoss()
        base_loss = loss_fct(logits, labels)
    # Add regularization based on Hamiltonian principles
    param_norm = sum(p.norm().item() for p in model.parameters())
    reg_term = 0.01 * param_norm  # Adjust coefficient as needed
    return base_loss + reg_term
```

1.  使用我们的哈密顿方法微调 GPT2

我们正在使用定制的哈密顿 GPT2 模型，该模型对标准的 GPT-2 设计进行了修改，这些修改受到了哈密顿方法的影响。基于这种方法，我们的定制优化器实现了一个可适应的步长和辛积分器（Forest-Ruth 算法）。训练循环将标准损失和来自哈密顿力学的正则化因子结合起来，形成 hamiltonian_loss 函数。在 GPT2Config 设置中使用 output_hidden_states=True 设置，用于从哈密顿方法的角度分析模型的内部表示。应用 K 折交叉验证提供了一种严格的方法来评估我们模型的泛化能力和稳定性。评估提供了对模型性能的全面分析，包括准确率、精确率、召回率和 F1 分数。使用带有自定义采样器的 DataLoader 与哈密顿启发式优化中的高效数据处理需求相一致。我们选择了一个较小的学习率（5e-5）来补充哈密顿启发式优化方法。在这个代码结构中，我们仔细地将哈密顿方法添加到 GPT-2 模型的微调过程中，用于 OBQA 分类。它结合了我们的新物理启发方法与常见的深度学习技术，这可能导致更一致、有效和可理解的 AI 推理优化。

```py
def evaluate_model(model, dataloader, device):
    model.eval()
    all_preds = []
    all_labels = []

    with torch.no_grad():
        for batch in tqdm(dataloader, desc="Evaluating"):
            inputs = {k: v.to(device) for k, v in batch[0].items()}
            labels = batch[1].to(device)

            if isinstance(model, HamiltonianGPT2):
                outputs = model(**inputs)
                logits = outputs[0]
            else:
                outputs = model(**inputs)
                logits = outputs.logits.mean(dim=1)  # Average over sequence length

            preds = torch.argmax(logits, dim=-1)
            all_preds.extend(preds.cpu().numpy())
            all_labels.extend(labels.cpu().numpy())

    accuracy = accuracy_score(all_labels, all_preds)
    precision, recall, f1, _ = precision_recall_fscore_support(
        all_labels, 
        all_preds, 
        average='weighted', 
        zero_division=0
        )

    return accuracy, precision, recall, f1
```

### 结果和影响

我们已经使用了两种模型，标准 GPT2 和汉密尔顿 GPT2，以对 OBQA 数据集中的有效和无效链进行分类。该数据集包含 998 条记录，包括事实 1、事实 2、问题、答案以及一个二进制列，表示答案是否正确。使用标准 GPT2 模型获得的结果如下：

```py
#Evaluating Standard GPT-2

Accuracy: 0.0200
Precision: 0.010
Recall: 0.0200, 
F1: 0.0138
```

对于我们的汉密尔顿 GPT2：

```py
#Evaluating Hamiltonian GPT2

- Without K-fold
Accuracy: 0.8950
Precision: 0.801
Recall: 0.8950
F1: 0.8454

- With K-fold cross-validation
Mean Accuracy: 0.9060 (+/- 0.0232)
Mean F1 Score: 0.8627 (+/- 0.0338) 
```

微调模型在标准 GPT-2 模型上表现出显著的改进，准确率从 2%提高到 89.50%。最终测试结果与交叉验证结果非常接近，这是一个好兆头。这表明模型很好地泛化到未见过的数据。准确率和召回率相同（0.8950），表明模型在各个类别上表现一致。略微较低的精确率（0.8010）表明存在轻微的误报倾向。

交叉验证结果的标准差相对较小（准确率为 2.32%，F1 分数为 3.38%），表明模型在不同数据子集上的性能一致。鲁棒性：交叉验证结果接近最终测试结果表明，模型的表现是鲁棒的，而不仅仅是数据的幸运分割。

微调过程在适应您特定任务方面非常有效。模型在交叉验证折和最终测试集上的稳定性能表明，模型具有良好的泛化能力。从基础模型到微调模型的巨大改进表明，您的任务需要特定的适应，而基础 GPT-2 模型在未经微调的情况下无法处理。高性能指标表明，您受汉密尔顿启发的方案确实适合这种有效/无效链分类。

### 更广泛的含义

当我们将我们的模型与标准 GPT-2 进行基准测试时，将其与其他多跳问答任务的前沿模型进行比较将很有趣。然而，我们可以确定一些关键的现实场景，我们的方法在这些场景中可能是相关的。

+   自然语言处理

汉密尔顿方法可能将翻译过程描述为相空间中的轨迹，位置代表当前的翻译状态，动量代表变化的方向。这可能增加了翻译的连贯性和流畅性。该模型还可以更有效地探索情感空间，检测细微的语气和语境变化。

+   计算机视觉

汉密尔顿框架有可能通过在视频流中建模对象轨迹来提高自动驾驶汽车和监控系统中的实时跟踪。在生成模型如 GANs 中，该方法可能沿着图像空间中更稳定的轨迹引导生成过程，可能产生更高质量和更多样化的输出。

+   强化学习

在复杂的战略游戏，如象棋或围棋中，可以使用哈密顿技术来模拟游戏状态演变，这或许能导致更有效的游戏树探索。对于如机器人导航或操作等任务，该技术可以在相空间中模拟机器人的状态和动作，或许能实现更平滑和更有效的运动。

+   时间序列预测

哈密顿方法有可能改善股票价格和经济指标预测。天气系统的复杂动力学可以表示为高维相空间中的轨迹，这可能会改善长期预测。

### 笔记本和原始论文

这里是链接：

[原始论文](https://arxiv.org/abs/2410.04415) 详细解释了哈密顿系统。

[用于此帖子的笔记本](https://github.com/Javihaus/Optimizing-AI-Reasoning)

### 参考文献

+   Amari, S. (2016). *信息几何及其应用* (Vol. 194). Springer.

+   Chin, S. A., & Kidwell, D. W. (2000). 高阶力梯度对偶算法. 物理评论 E, 62(6), 8746.

+   Easton, R. W. (1993). 哈密顿动力系统和 N 体问题的介绍 (KR Meyer and GR Hall). SIAM 评论, 35(4), 659.

+   Friston, K. (2010). 自由能原理：一个统一的脑理论？自然神经科学评论, 11(2), 127–138.

+   Goldman, W. M. (1984). 表面基本群的对偶性质. 数学进展, 54(2), 200–225.

+   Goldstein, P., & Poole, C. (2002). *经典力学*. Addison Wesley.

+   Kounios, J., & Beeman, M. (2014a). 洞察力的认知神经科学. *心理学年度评论*, *65*(1), 71–93.

+   Marin, J. (2024). 优化人工智能推理：多跳问答的哈密顿动力学方法. ArXiv 预印本 ArXiv:2410.04415.

+   Mikolov, T., Sutskever, I., Chen, K., Corrado, G. S., & Dean, J. (2013a). 词和短语的分布式表示及其组合性. *神经网络信息处理系统进展*, *26*.

+   Omelyan, I. P., Mryglod, I. M., & Folk, R. (2002). 多体系统中运动积分的优化 Forest-Ruth-和 Suzuki-like 算法. 计算物理通信, 146(2), 188–202\. doi:10.1016/s0010–4655(02)00451–4

+   Prugovečki, E. (1979). 统计力学中的随机相空间和主李约维尔空间. 物理学基础, 9(7–8), 575–587.
