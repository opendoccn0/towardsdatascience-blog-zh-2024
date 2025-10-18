# 使用向量引导来提高模型引导

> 原文：[`towardsdatascience.com/using-vector-steering-to-improve-model-guidance-9cca64635510`](https://towardsdatascience.com/using-vector-steering-to-improve-model-guidance-9cca64635510)

![图片由作者提供 – Flux.1](img/7368be0c1ae4eff08aabdfa41ee84448.png)

图片由作者提供 – Flux.1

大型语言模型复杂且并不总是给出完美的答案。为了解决这个问题，人们尝试了许多不同的技术来引导模型的输出。我们看到了在大数据集上进行预训练，使用更多参数的预训练模型，以及使用向量数据库（或某些其他形式的查找）来向 LLM 的输入添加相关上下文。所有这些确实看到了一些改进，但今天还没有一种万无一失的方法。

引导模型的一个有趣方式是向量引导。一个有趣的例子是 Claude Golden Gate Bridge 实验。在这里我们看到，无论用户提出什么问题，Claude 都会找到一些巧妙的方法来提出它最喜欢的主题：金门大桥。

![图片来自 "Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet" 展示 Claude Sonnet 在引导向量作用下的行为变化](img/21a652a09f465da13f717abe32e7a1c2.png)

图片来自 ["Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet](https://transformer-circuits.pub/2024/scaling-monosemanticity/)，展示了 Claude Sonnet 在引导向量作用下的行为变化

今天我将介绍关于这个主题的研究，并解释 [Anastasia Borovykh 的优秀代码](https://github.com/abrvkh/explainability_toolkit/blob/main/notebooks/phi3_steering_vectors.ipynb) 实现。如果你对这个主题更感兴趣，我强烈推荐[查看她的视频](https://www.youtube.com/watch?v=cp-YSyc5aW8)。

让我们深入探讨！

* * *

## 理论

为了获得直观感受，理解向量引导与数据层面上的提示工程的不同非常重要。当我们提示工程以改变模型的行为时，我们正在调整放入模型中的标记，希望这会导致模型产生不同的输出。

![图 1 来自 "STEERING LANGUAGE MODELS WITH ACTIVATION ENGINEERING"](img/5c08cb72a85936f59a54fd5e428ef3d5.png)

图 1 来自 ["STEERING LANGUAGE MODELS WITH ACTIVATION ENGINEERING"](https://arxiv.org/pdf/2308.10248)

向量引导则专注于在正向传播过程中将信息作为向量注入模型的特定层。因此，如果使用向量引导，相同的输入到模型中将会产生不同的输出。

### 隐藏状态减法

首先，我们必须找出如何获取我们信息的向量表示。下面的算法展示了完成这一操作所需的精确操作。我们首先创建 2 个提示，并分别对它们运行我们的模型。

![算法 1 来自 "STEERING LANGUAGE MODELS WITH ACTIVATION ENGINEERING"](img/43a7b7d6f929abdc26482d09300ae6e3.png)

算法 1 来自["通过激活工程引导语言模型"](https://arxiv.org/pdf/2308.10248)

与使用模型的状态来预测下一个标记（如我们通常在推理中做的那样）不同，我们专注于特定的层，并捕获其隐藏状态向量（在上文中称为激活）。使用两个不同提示的隐藏状态向量，我们然后在这两个向量之间执行减法以找到我们的引导向量。

我们现在可以将这个引导向量注入我们想要的任何前向传递中，并调整模型的行为。注意，我们在引导向量旁边有一个系数。这样做是为了让我们能够更好地控制引导向量应该产生多少影响。

### 选择

你可能已经注意到我没有告诉你确切地是从哪个层中提取向量。我也没有告诉你将引导向量添加到何处。这些是有意为之的省略，因为决定这些问题仍然是一个开放讨论的话题。

作者进行了一些实验以确定哪些层最适合注入。为此，他们创建了一个引导向量，让 LLM 讨论婚礼。使用这个向量，他们将引导向量注入到不同的层中，然后计算出婚礼相关词汇的平均数量，作为所有输出标记的比例。

![图 3 来自"通过激活工程引导语言模型"](img/50acf18cc6a89584f27f8c88de0ba58e.png)

图 3 来自["通过激活工程引导语言模型"](https://arxiv.org/pdf/2308.10248)

上述图表显示，早期层对引导层有不成比例的影响，第 6 层是最大影响。然而，请注意，对于不同的提示，使用不同的系数可以获得最佳影响。在论文中，这些系数从 1 到 100 不等。

### 论文中的示例结果

为了验证这是否有效，我们希望确定它是否成功引导了模型，并且它不会降低与无关任务相关的性能。

为了检验这一点，作者从 OpenWebText 中创建了一个数据集。如果数据包含与婚礼相关的词汇，则被视为与婚礼相关。他们采样了 30 万个文档，其中大约一半与婚礼相关。

作者将这些文档分解成句子，然后测量了模型的困惑度。他们通过计算模型在句子中生成的每个标记后的对数损失来实现这一点，然后对每个文档和模型平均这个值。下面的图表显示了未修改的模型与我们的向量注入模型的比较。

![图 2 来自"通过激活工程引导语言模型"](img/8bcfc6b84263c039c11a56282ee44052.png)

图 2 来自["通过激活工程引导语言模型"](https://arxiv.org/pdf/2308.10248)

我们可以看到，随着婚礼词频的增加，困惑度比率降低。这种变化是因为基础模型比引导模型具有更高的困惑度，这表明引导模型具有更好的比较性能。有趣的是，当没有涉及婚礼词时，两个模型具有相同的困惑度。这表明向量化模型在无关情况下并未受损，并且在有相关问题时使用向量仍然可以看到改进。

### 为什么这起作用的理论

要理解这里的研究，我需要快速回顾一些术语。在机器学习中，特征可以被视为数据中人类可理解的部分。如果我们创建一个模型来决定一个棒球运动员是否可能击中球，那么一个特征可能就是他的击球率。与回归或树模型不同，很难确切地说特征在神经网络中的表示方式。因此，虽然我们看到这些模型在运行，但这些系统的可解释性相当有限。

Anthropic 的可解释性团队对 Claude Sonnet 的引导能力进行了[研究](https://transformer-circuits.pub/2024/scaling-monosemanticity/)。他们的研究基于线性表示假设和叠加假设。简而言之，这些理论假设神经网络将特征表示为其神经网络（激活空间）内的方向。下面的图像给出了一个简化的特征表示可视化。

![作者比较表示特征方式的图像](img/53c7a35453b01e9ca72928f7e4aea995.png)

作者比较表示特征方式的图像

图像只显示了两个维度和没有隐藏层，因此限制了它可能拥有的特征数量。由于 LLMs 具有巨大的参数数量、神经元和隐藏层，根据这一假设，它们可以具有难以置信的特征数量。

人类学调查发现，Claude 内部的特征可以极其多样——代表多语言、多模态、具体和抽象的主题。

![来自 "Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet" 的图像，显示 Claude Sonnet 的行为变化与引导向量](img/21a652a09f465da13f717abe32e7a1c2.png)

来自 ["Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet"] 的图像，显示 Claude Sonnet 的行为变化与引导向量

## 代码

对于本节，我将解释 Anastasia Borovykh 在她的视频系列第二部分中编写的代码。[您可以在这里找到她的完整代码](https://github.com/abrvkh/explainability_toolkit/blob/main/notebooks/phi3_steering_vectors.ipynb)。

从高层次来看，我们将使用 PyTorch 生成引导向量，然后将它们注入到 Phi-3 模型中。

### 寻找引导向量

```py
def find_steering_vecs(model, base_toks, target_toks, batch_size = 16): 
    '''
    We want to find the steering vector from base_toks to target_toks (we do target_toks - base_toks)
    Inputs: 
        :param model: the model to use
        :param base_toks: the base tokens [len, seq_len]
        :param target_toks: the target tokens [len, seq_len]
    Output: 
        :return steering_vecs: the steering vectors [hidden_size]
    '''
    device = model.device
    num_its = len(range(0, base_toks.shape[0], batch_size))
    steering_vecs = {}
    for i in tqdm(range(0, base_toks.shape[0], batch_size)): 
        # pass through the model 
        base_out = model(base_toks[i:i+batch_size].to(device), output_hidden_states=True).hidden_states # tuple of length num_layers with each element size [batch_size, seq_len, hidden_size]
        target_out = model(target_toks[i:i+batch_size].to(device), output_hidden_states=True).hidden_states
        for layer in range(len(base_out)): 
            # average over the batch_size, take last token 
            if i == 0: 
                steering_vecs[layer] = torch.mean(target_out[layer][:,-1,:].detach().cpu() - base_out[layer][:,-1,:].detach().cpu(), dim=0)/num_its # [hidden_size]
            else: 
                steering_vecs[layer] += torch.mean(target_out[layer][:,-1,:].detach().cpu() - base_out[layer][:,-1,:].detach().cpu(), dim=0)/num_its
    return steering_vecs
```

我们首先在两个不同的提示上运行我们的模型。`base_toks`是常规的，而`target_toks`是我们希望它去的方向。对于我们的元组中的每个批次，我们执行以下操作。

我们使用批次的`base_toks`在模型上执行前向传递。然后我们对`target_toks`做同样的处理，并获取两次运行的全部隐藏状态。我们现在遍历每一层，只从最后生成的标记中获取隐藏状态。有了这些新的元组，我们现在从`base_tok`的元组中减去`target_tok`的元组，然后提取`batch_size`维度（第一个维度）。然后我们除以我们正在迭代的批次数量，以给出形状为`[hidden_state]`的批次平均值。

所有这些为我们提供了模型中每一层隐藏状态的平均差异。

### 使用转向矢量

```py
def do_steering(model, test_toks, steering_vec, scale = 1, normalise = True, layer = None, proj=True, batch_size=16): 
    '''
    Input: 
        :param model: the model to use
        :param test_toks: the test tokens [len, seq_len]
        :param steering_vec: the steering vector [hidden_size]
        :param scale: the scale to use
        :param layer: the layer to modify; if None: we modify all layers. 
        :param proj: whether to project the steering vector
    Output:
        :return output: the steered model output [len, generated_seq_len]
    '''
    # define a hook to modify the input into the layer
    if steering_vec is not None: 
        def modify_activation():
            def hook(model, input): 
                if normalise:
                    sv = steering_vec / steering_vec.norm()
                else: 
                    sv = steering_vec
                if proj:
                    sv = einsum(input[0], sv.view(-1,1), 'b l h, h s -> b l s') * sv
                input[0][:,:,:] = input[0][:,:,:] - scale * sv
            return hook
        handles = [] 
        for i in range(len(model.model.layers)):
            if layer is None: # append to each layer
                handles.append(model.model.layers[i].register_forward_pre_hook(modify_activation()))
            elif layer is not None and i == layer:
                handles.append(model.model.layers[i].register_forward_pre_hook(modify_activation()))
    # pass through the model
    outs_all = []
    for i in tqdm(range(0, test_toks.shape[0], batch_size)):
        outs = model.generate(test_toks[i:i+batch_size], num_beams=4, do_sample=True, max_new_tokens=60) # [num_samples, seq_len]
        outs_all.append(outs)
    outs_all = torch.cat(outs_all, dim=0)
    # remove all hooks
    if steering_vec is not None: 
        for handle in handles: 
            handle.remove()
    return outs_all
```

这是一个将修改我们模型前向传递的函数。我们有一个逻辑来检查是否存在转向矢量。如果不存在，我们就像平常一样生成，然后返回生成的标记。

如果存在转向矢量，我们将使用我们定义的钩子来修改模型的前向传递。我们的钩子有两个参数：`normalize`和`proj`。如果`normalize`为真，我们将规范化矢量的值，以避免对输入产生不成比例的影响。如果`proj`为真，我们将直接将输入矢量投影到转向矢量上，并使用这个新值作为我们的转向矢量。我们有时可能希望转向矢量直接应用于输入，因此投影为我们提供了一些灵活性。不过，无论`proj`的值是什么，我们最终都会从输入中减去转向矢量。注意，我们还有一个变量`scale`，其任务是确定转向矢量对输入的影响程度。

我们最终为模型的每一层或仅特定一层注册钩子。现在我们已经设置好了，我们可以以`batch_size`的大小对`test_toks`进行批量前向传递。最后为了清理，我们从模型中移除钩子，并返回生成的标记。

* * *

## 结束语

在结束之前，我们看到了转向矢量的理论和如何将其实现到模型中的方法。鉴于与标记生成相关的成本较低以及用于提高模型性能的计算量不断增加，将很有趣地看到矢量转向是否会被用于模型精度。

从一个高层次的角度来看，矢量转向的工作原理类似于[直接偏好优化（DPO）](https://medium.com/p/a4bbd2d85841)，因此矢量转向成为引导行为的一种有效方式是有道理的。

如果你想看到更多矢量转向如何改变输出的例子，我整理了一个 hugging face spaces。你可以用它来建立你对如何创建矢量转向以及使用哪一层的直觉。请注意，这个 spaces 仅在 CPU 上运行，因此推理需要一段时间。

> [**引导向量 – gpt-99 的 Hugging Face 空间**](https://huggingface.co/spaces/gpt-99/steering-vectors)

现在是构建的激动人心的时刻！

* * *

[1] Borovykh, A.，["引导向量：不进行训练即可定制大型语言模型。第一部分：理论（可解释性系列）"](https://www.youtube.com/watch?v=cp-YSyc5aW8) (2024), YouTube

[2] Borovykh, A.，["引导向量：不进行训练即可定制大型语言模型。第二部分：代码（可解释性系列）"](https://www.youtube.com/watch?v=cuUUWYtEJKY) (2024), YouTube

[3] Turner, A.，等人，["通过激活工程引导语言模型"](https://arxiv.org/pdf/2308.10248) (2024), arXiv

[4] Arditi, A., 等人，["语言模型中的拒绝由单一方向介导"](https://arxiv.org/pdf/2406.11717) (2024), arXiv

[5] Templeton, A.，等人，["扩展单义性：从 Claude 3 诗歌中提取可解释特征"](https://transformer-circuits.pub/2024/scaling-monosemanticity/) (2024), Transformer Circuits Thread

[6] Priyanka，["语言模型的困惑度"](https://medium.com/@priyankads/perplexity-of-language-models-41160427ed72) (2022), Medium
