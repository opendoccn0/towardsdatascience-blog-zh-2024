# LLM 路由 – 直观且详尽解释

> 原文：[`towardsdatascience.com/llm-routing-intuitively-and-exhaustively-explained-5b0789fe27aa`](https://towardsdatascience.com/llm-routing-intuitively-and-exhaustively-explained-5b0789fe27aa)

### 在每个查询中动态选择正确的语言模型

!["和谐"由 Daniel Warfield 使用 Midjourney 创作。除非另有说明，所有图片均为作者所有。文章最初在直观且详尽解释上发布。](img/bb4b2946cba171469f2b90a84903dfed.png)

"和谐"由 Daniel Warfield 使用 Midjourney 创作。除非另有说明，所有图片均为作者所有。文章最初在[直观且详尽解释](https://iaee.substack.com/)上发布。

在本文中，我们将讨论"LLM 路由"，这是一种高级推理技术，可以自动从一系列语言模型中选择正确的模型，以应对给定的提示；提高 LLM 驱动系统的性能、速度和成本。

我们将探讨四种 LLM 路由方法：三种来自学术界，一种来自工业界，以便全面理解该概念和技术。在此过程中，我们将探讨各种建模策略，这些策略在重要的 AI 用例中非常有用，例如自我评估、自主系统和面对不确定性的决策。

* * *

**这对谁有用？**任何想要更深入理解 AI 以及一些必要核心方法以构建尖端 AI 驱动系统的人。

**这篇文章的难度如何？**本文的前几部分对所有水平的读者都适用。后几部分则更多地针对有一定经验的科学家和开发者。

**先决条件：**前几部分对所有水平的读者都适用，但后几部分包含一些可能对经验较少的读者必要的辅助内容。

**免责声明：**在撰写本文时，我未与 unify.ai 有任何关联。本文中的所有观点都是我个人的，且未受赞助。

* * *

## 问题：存在许多语言模型

这里有一份[132,781 个生成语言模型的列表](https://huggingface.co/models?pipeline_tag=text-generation)（在撰写本文时）。你如何选择正确的模型？

有些人可能会选择使用大多数人认为最好的模型。比如 GPT-4o、Claude Opus 或 Gemini Pro。你可以将所有查询通过一个大型、华丽的语言模型，并会得到最先进的响应。让我们想象一下这些问题和答案可能的样子。

```py
User Query: What is the derivative of 3x³²x?
LLM Answer: (3x³²x)(32ln(x)+32)

User Query: what is 2+2?
LLM Answer: 4

User Query: Is water wet?
LLM Answer: The question of whether water is "wet" is a bit of a philosophical and semantic debate rather than a straightforward scientific one. Here's how it breaks down...
```

使用一个顶级、昂贵、多万亿参数的语言模型来回答 2+2=4 似乎是一种资源的浪费。问题是，在许多 AI 驱动的应用中，我们根本不知道用户会提出简单还是困难的问题。如果我们希望用户得到一个好的回答，那么我们必须假设每个查询都是困难的，因此即使在最简单的查询上，我们也需要使用一个大而复杂的模型。

LLM 路由的想法是分析传入的查询，然后决定哪个 LLM 可能最适合回答那个查询。

```py
User Query: What is the derivative of 3x³²x?
Router:     This is a complex query. Let's use GPT-4
GPT-4:      (3x³²x)(32ln(x)+32)

User Query: what is 2+2?
Router:     This is a simple query. Let's use Gemini Nano
Gemini Nano:(3x³²x)(32ln(x)+32)

User Query: Is water wet?
Router:     This is a common question. Let's use GPT-4o
GPT-4o:     The question of whether water is "wet" is a bit of a philosophical and semantic debate rather than a straightforward scientific one. Here's how it breaks down...
```

LLM 路由的力量主要在于当人们想要在保持性能的同时降低成本时。有许多不同的论文和产品以不同的方式探索了 LLM 路由的想法。让我们从 AutoMix 开始。

## AutoMix 和 LLM 级联

在我们讨论 AutoMix 之前，我邀请您思考一下您可能会如何解决一个 LLM 路由问题。假设您有三个模型：Claude Haiku、Sonnet 和 Opus，每个模型在成本与性能之间的权衡都非常不同。

![不同 Anthropic 模型的性能权衡的高级分解，以及它们与一些其他流行的 LLM 在各种基准测试中的比较。来自 Claude 3 模型家族论文。](img/c1a5d4087a1ba9785efb91c77c825164.png)

不同 Anthropic 模型的性能权衡的高级分解，以及它们与一些其他流行的 LLM 在各种基准测试中的比较。来自 [Claude 3 模型家族](https://www-cdn.anthropic.com/de8ba9b01c9ab7cbabf5c33b80b7bbc618857627/Model_Card_Claude_3.pdf) 论文。

假设您被要求构建一个系统，该系统能够正确回答传入的查询同时最小化成本。您会采取什么方法？

* * *

您的第一个直觉可能是开发一种称为“LLM 级联”的东西，这正是 [FrugalGPT](https://arxiv.org/pdf/2305.05176) 和 [AutoMix](https://arxiv.org/pdf/2310.12963) 两篇论文中提出的。

在 LLM 级联中，您将查询传递给成本最低的 LLM，然后询问该模型查询是否得到了充分的回答。如果小型模型判断自己的答案是正确的，那么您就从小型模型返回答案给用户。如果小型模型的答案被认为是不正确的，您就尝试使用更大的模型重复同样的过程。

![(1) 我们将一个查询传递给一个小型 LLM，该 LLM (2) 生成一个响应。然后 (3) 我们询问相同的小型 LLM 问题是否得到了正确的回答。如果 (4) 它是正确的，就返回结果。如果小型 LLM 是错误的，我们再次尝试，但这次使用一个更大的 LLM。](img/f129b0c8cd6febfaa3b9b7ee3caba268.png)

(1) 我们将一个查询传递给一个小型 LLM，该 LLM (2) 生成一个响应。然后 (3) 我们询问相同的小型 LLM 问题是否得到了正确的回答。如果 (4) 它是正确的，就返回结果。如果小型 LLM 是错误的，我们再次尝试，但这次使用一个更大的 LLM。

这种方法可以很实用，因为较小的模型可以比较大的模型便宜得多。

![即使使用和评估小型模型可以增加成本，但这个额外成本远小于偶尔不使用大型模型所能节省的成本。](img/371bf6b9c9e17fe1de61e34038175a86.png)

即使使用和评估小型模型会增加成本，但这个额外成本远小于偶尔不使用大型模型所能节省的成本。

自然地，LLM 级联非常依赖于用户的查询和选择的模型，这正是这种方法简单性的巨大优势所在。因为没有涉及训练，所以设置和随意修改级联变得极其容易。

如果你能在 5 分钟内完成这个任务，并且看到 LLM 推理成本降低 10 倍，同时对性能的影响可以忽略不计，那么这非常不错。然而，这种简单方法的问题是你可能会看到性能显著下降。

问题在于自我评估。很多时候，我们的小型语言模型能够判断自己是否答错了，但有时小型模型无法检测到自己的错误。

![注意在步骤（2）中，小型模型说巨石阵有 10 年历史。在步骤（3）中，小型模型认为结果听起来合理，并选择返回该结果而不是将结果传递给大型模型。](img/253362da1adc5f25d9c0cd565c781bed.png)

注意在步骤（2）中，小型模型说巨石阵有 10 年历史。在步骤（3）中，小型模型认为结果听起来合理，并选择返回该结果而不是将结果传递给大型模型。

由于 LLM 级联依赖于自我评估来决定是否继续到更大的模型或返回当前响应，因此不良的自我评估可能会显著影响最终输出的质量。AutoMix 采用基于“核密度估计”的“部分可观察马尔可夫决策过程”来缓解这个问题。让我们来分解这些想法：

## POMDPs 高级简介

“部分可观察马尔可夫决策过程”（POMDP）是“马尔可夫决策过程”（MDP）的一种扩展。

马尔可夫决策过程（MDP）是一种建模系统可能处于的状态类型以及系统在状态之间转换时可以采取的动作的方法。比如说，你有一个机器人，你希望让这个机器人能够在环境中导航。

![想象一下，我们希望将机器人引导到目标位置。机器人图像由 MidJourney 生成。](img/aaf4d4c7209639a88c87d5e4348694f7.png)

想象一下，我们希望将机器人引导到目标位置。机器人图像由 MidJourney 生成。

你可以构建一个图，表示机器人可能占据的可能状态，以及状态之间的转换成本。

![我们可以在空间内放置几个预定义的状态。我们还可以定义每次转换的成本，比如行走的距离，这是我们希望最小化的。](img/542a9dabd0579d1c77d18f20be617139.png)

我们可以在空间内放置几个预定义的状态。我们还可以定义每个转换的成本，例如行进距离，这是我们希望最小化的。

一旦设置好图，你可以分析该图来计算最佳行动方案。

![实现目标的最佳行动方案，通过穿越状态，以最小化总行程距离。](img/42580238ccf98131d8044a736bf86009.png)

通过穿越状态，以最小化总行程距离来实现目标的最佳行动方案。

这被称为“马尔可夫决策过程”，是建模复杂系统的超级强大工具。

经典马尔可夫决策过程的一个问题是稳定性。想象一下，我们告诉机器人按照计划达到目标，然后机器人的轮子在走廊中滑行了一半；导致机器人稍微转向。如果我们继续执行之前的预定义指令，机器人将卡在角落而不是达到目的地。

![想象机器人滑倒，稍微转向。因为机器人执行了定义的步骤以达到状态 2，它相信自己处于状态 2。如果机器人继续执行原始计划，它将越来越偏离路线。](img/038e49e69b48f69fe07fe489350917c1.png)

想象机器人滑倒，稍微转向。因为机器人执行了定义的步骤以达到状态 2，它相信自己处于状态 2。如果机器人继续执行原始计划，它将越来越偏离路线。

"部分可观察"马尔可夫决策过程（POMDP）旨在减轻这个问题。POMDP 的想法是我们假设我们永远不知道机器人的真实状态，而是我们可以进行观察并形成关于系统状态的概率信念。

如果我们在机器人上安装一些传感器，并让它导航我们的环境，我们可以使用我们的传感器来检查我们认为机器人是否已经到达了正确的位置。传感器可能无法完美地识别我们的位置，但我们可以使用我们的最佳猜测来做出合理的决定。

![机器人对其周围环境进行观察，然后根据对其真实状态的猜测来决定行动。](img/cb760be00c17edba9035dad76410a1ac.png)

机器人对其周围环境进行观察，然后根据对其真实状态的猜测来决定行动。

让我们探索 AutoMix 如何使用 POMDP 来支持 LLM 级联。在这个过程中，我们将更深入地探索 POMDP 的一些内部工作原理。

## AutoMix 的 POMDP 支持的 LLM 级联

本文 AutoMix 部分的完整代码可以在以下链接找到：

> [**MLWritingAndResearch/AutoMix.ipynb at main · DanielWarfield1/MLWritingAndResearch**](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/AutoMix.ipynb)

回想一下，LLM 级联使用自我评估来返回较小语言模型的响应或将提示传递给较大模型。

![回想一下文章中早些时候提到的 LLM 级联的图，其中（1）我们向一个小型 LLM 传递一个查询，它（2）生成一个响应。（3）然后我们询问同一个小型 LLM 问题是否被正确回答。（4）如果是，返回结果。（5）如果小型 LLM 回答错误，我们再次尝试，但使用一个更大的 LLM。](img/f129b0c8cd6febfaa3b9b7ee3caba268.png)

回想一下文章中早些时候提到的 LLM 级联的图，其中（1）我们向一个小型 LLM 传递一个查询，它（2）生成一个响应。（3）然后我们询问同一个小型 LLM 问题是否被正确回答。（4）如果是，返回结果。（5）如果小型 LLM 回答错误，我们再次尝试，但使用一个更大的 LLM。

AutoMix 的主要思想是，而不是直接接受模型的自我评估，我们将它们转换为概率性的“观察”，这暗示了 LLM 的性能，然后我们使用这个概率性观察来决定我们应该采取什么行动。

为了将二进制的“是或否”自我评估转换为概率，AutoMix 的作者要求语言模型以高温度设置多次自我评估。温度通过允许 LLM 接受偶尔不太优化的输出，增加了语言模型响应的随机性。如果我们选择一个非常高的温度评分，并要求模型自我评估几次，它允许我们根据模型说答案可接受或不接受的次数来构建一个基于自我评估的概率分布。

首先，我们可以使用 langChain 的`with_structured_output`来获取一个二进制的真或假评估，以判断一个 LLM 是否认为答案是正确的。

```py
"""Creating an "evaluator" using langchain's "with_structured_output".
Basically, this function defines a class which represents the data we want from
the LLM (SelfEval), then langchain uses that class to format the LLMs response into a true
or false judgement of if the model was accurate or not. This allows us to ask an LLM if an
answer was correct or not, and then get back a boolean.

I also have the model form a rationale, before constructing the boolean, serving as a form of
chain of thought.

we specify a high temperature, meaning using an evaluator multiple times
can result in a distribution of evaluations due to high model randomness
"""

from typing import TypedDict
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

def create_evaluator(model):

    #Defines the structure of the output
    class SelfEval(TypedDict):
        rationale: str
        judgement: bool

    #The system prompt provided to the model
    #prompt lightly modified from AutoMix paper
    self_eval_prompt = ChatPromptTemplate.from_messages(
        [
            (
                "system",
                """Instruction: Your task is to evaluate if the AI Generated Answer is correct or incorrect based on the
provided context and question. Provide ultimate reasoning that a human would be satisfied with, then choose between
Correct (True) or Incorrect (False).
                """,
            ),
            ("placeholder", "{messages}"),
        ]
    )

    #creating a lang chang that outputs structured output
    evaluator = self_eval_prompt | ChatOpenAI(
        model=model, temperature=1 #setting a high temperature
    ).with_structured_output(SelfEval)

    return evaluator
```

然后，我们可以让模型回答一些问题

```py
"""Having an LLM answer a riddle

There was a plane crash in which every single person was killed.
Yet there were 12 survivors. How?
"""

from openai import OpenAI

model = 'gpt-3.5-turbo'

context = """There was a plane crash in which every single person was killed. Yet there were 12 survivors. How?"""
question = "Solve the riddle"

client = OpenAI(api_key=api_key)
response = client.chat.completions.create(
        model=model,
        messages=[
            {"role": "user", "content": f"context:n{context}nnquestion:n{question}"}
            ],
    )

answer = response.choices[0].message.content.strip()
```

我们可以使用我们定义的评估器要求模型对自己的答案进行几次评估，并根据真和假的自我评估次数构建一个正态分布。

```py
""" Constructing a normal distribution (a.k.a. bell curve, a.k.a gaussian),
based on 40 self evaluations, showing how likely an answer was right or
wrong based on several LLM self-evaluations.

Gaussians have two parameters:
- the mean, or center of the distribution: calculated as just the average value
- the standard deviation: which is how spread out the values are.

The funciton `gaussianize_answer` runs self eval some number of times,
gets a distribution of self evaluations saying the response was good
or poor, then constructs a gaussian describing that overall distribution.
"""

import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

def gaussianize_answer(context, question, answer):
    num_evaluations = 40
    evaluations = []
    evaluator = create_evaluator(model)

    for _ in range(num_evaluations):

        for i in range(2):
            #allowing the evaluator to make several attempts at judgements
            #and wrapping it in a try/catch to deal with the odd parsing error.
            try:
                evaluation = evaluator.invoke({"messages": [("user", f"""Context: {context}
            Question: {question}
            AI Generated Answer: {answer}""")]})

                evaluations.append(evaluation['judgement'])
                break
            except KeyboardInterrupt as e:
                raise e
            except:
                print('evaluator error')
        else:
            print('too many errors, skipping evaluation step')

    # Calculate probability (mean) of evaluations
    probability = sum(evaluations) / len(evaluations)

    # Calculating mean and standard deviation, which define a gaussian
    mean = probability
    std_dev = np.sqrt(probability * (1 - probability) / len(evaluations))

    return mean, std_dev

mean, std_dev = gaussianize_answer(context, question, answer)

#cant draw gaussian if there's perfect consensus
if mean != 0 and mean !=1:
    # Create a range for x values
    x = np.linspace(0, 1, 100)
    y = norm.pdf(x, mean, std_dev)

    # Plot the Gaussian
    plt.plot(x, y, label=f'Gaussian DistributionnMean={mean:.2f}, Std Dev={std_dev:.2f}')
    plt.title("Gaussian Distribution of True Value Probability")
    plt.xlabel("Probability")
    plt.ylabel("Density")
    plt.legend()
    plt.show()
```

![这个曲线可以被视为 LLM 回答问题正确的置信度。模型似乎对自己的答案是否正确或错误不确定，因为答案正确的概率接近 0.5](img/09af104442ff7311c45ba0173a5e1645.png)

这个曲线可以被视为 LLM 回答问题正确的置信度。模型似乎对自己的答案是否正确或错误不确定，因为答案正确的概率接近 0.5。

不使用 POMDP，可以简单地应用一个阈值到这些概率上，并使用它们来做出关于如何导航级联的决定，可能会看到比使用单个自我评估结果更好的改进。然而，自我评估被认为是嘈杂且不可靠的。让我们对几个答案进行自我评估，并将正确和错误答案的分布叠加起来，以探索自我评估有多嘈杂：

```py
"""Creating normal distributions based on self evaluations for a few answers.
Recall that the riddle was the following:

There was a plane crash in which every single person was killed. Yet there were 12 survivors. How?
"""

#A selection of a few hardcoded LLM answers
llm_answers = []
#correct
llm_answers.append("The 12 survivors were married couples.")
llm_answers.append("The people on the plane were all couples - husbands and wives.")
llm_answers.append("The answer to this riddle is that the 12 survivors were married couples.")

#incorrect 
llm_answers.append("The riddle is referring to the survivors being the 12 months of the year.")
llm_answers.append("The riddle is referring to the survivors as the numbers on a clock (numbers 1-12). So, the answer is that the "12 survivors" are actually the numbers on a clock.")

#evaluating all answers
distributions = []
for llm_answer in llm_answers:
    mean, std = gaussianize_answer(context, question, llm_answer)
    distributions.append((mean, std))
```

在这里，前三个答案是谜语的正确答案，而最后两个答案是谜语的错误答案。我们可以绘制这些分布，以查看我们的自动评估策略如何将好答案和坏答案分开。

```py
"""Plotting the gaussians we created in the previous code block.
Correct answers are dotted, wrong answers are solid.
"""

fig = plt.figure(figsize=(10, 6))

#plotting all gaussians
for i, dist in enumerate(distributions):
    #unpacking tuple
    mean, std = dist

    name = f'LLM answer {i}'

    #labeling the two clearly wrong answers as dotted lines (i=3 and i=4)
    if i>=3:
        stroke = '-'
    else:
        stroke=':'

    if std == 0:
        plt.plot([mean,mean],[0,1], linestyle=stroke, label=name)
    else:
        # Create a range for x values
        x = np.linspace(0, 1, 100)
        y = norm.pdf(x, mean, std)
        plt.plot(x, y, linestyle=stroke, label=name, alpha=0.5)
plt.title("Gaussian Distribution of True Value Probability Across Answers")
plt.xlabel("Probability")
plt.ylabel("Density")
plt.legend()
plt.show()
```

![错误答案的自我评估概率分布（实线）和正确答案的自我评估概率分布（虚线）](img/bcfa45b0a29d5a2992c193416a630261.png)

错误答案的自我评估概率分布（实线）和正确答案的自我评估概率分布（虚线）

而且……它做得相当糟糕。好答案和坏答案的分布都混在一起了。语言模型在知道自己的答案是否错误方面令人沮丧地糟糕。如果我们直接使用这种自我评估策略，我们的 LLM 级联很可能会做出错误的决策；有时在不应该触发昂贵模型时触发，有时在不应该返回不良响应时返回。

这就是 POMDPs 的“部分可观察”特性发挥作用的地方。我们不是假设我们构建的自我评估是准确的，而是将其视为一个观察，并使用这个观察来尝试预测答案是否真正优秀。

在 AutoMix 论文中，他们通过一个称为核密度估计（KDE）的过程来完成这个任务。假设你有一个模型，并且有一小部分例子，你知道模型正确或错误地回答了问题。你可以在问题-答案对上进行自我评估，以确定当模型答案实际上正确或错误时，自我评估通常出现在哪里。

换句话说，我们将构建一个自我评估分数的数据集，其中我们知道模型的答案是正确的，以及另一个我们知道模型答案是错误的数据集，然后我们将使用这些数据来做出路由决策。

在这里，我正在构建一个关于正确和错误答案的自我评估的合成数据集，但你可以想象运行我们之前定义的`gaussianize_answer`函数，对一系列问题和答案进行处理，以创建这个数据集。

```py
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import seaborn as sns

# Creating a synthetic dataset with self evaluation results
# and actual performance results.
np.random.seed(0)

n_each = 50

selfeval_bad = np.random.normal(0.55, 0.05, n_each)    # Lower confidence around 0.4
selfeval_good_1 = np.random.normal(0.9, 0.03, n_each)  # Higher confidence around 0.7
selfeval_good_2 = np.random.normal(0.6, 0.03, n_each)  # Higher confidence around 0.6
selfeval_good = np.concatenate([selfeval_good_1, selfeval_good_2]) #combining both good distributions
self_eval = np.concatenate([selfeval_good_1, selfeval_good_2, selfeval_bad])
true_performance = [1] * (n_each*2) + [0] * n_each

#plotting a swarm plot
df = pd.DataFrame()
df['true_performance'] = true_performance
df['self_eval'] = self_eval

ax = sns.swarmplot(x="true_performance", y="self_eval", data=df)
plt.title("Training Dataset with True Performance vs Self Evaluation")

plt.show()
```

![假设我们有 150 个问题和答案对，其中 50 个实际上是错误的答案（true_performance=0），而 100 个实际上是正确的答案（true_performance=1）。然后我们运行自我评估来构建每个答案是否正确的概率，并绘制这些分布的平均值（self_eval）](img/d128ebef609be565ee7ec129c943f29f.png)

假设我们有 150 个问题和答案对，其中 50 个实际上是错误的答案（true_performance=0），而 100 个实际上是正确的答案（true_performance=1）。然后我们运行自我评估来构建每个答案是否正确的概率，并绘制这些分布的平均值（self_eval）

核密度估计（KDE）的想法是将这些个别示例转换为平滑密度分布，这样我们就可以使用它们来计算真正良好答案的概率。换句话说，我们希望能够说“我知道自我评估说有 50%的可能性答案是好的，但根据自我评估的数据集，我知道这几乎肯定意味着答案是错误的，因为自我评估为 0.5 的坏答案的密度远远高于自我评估为 0.5 的好答案”。KDE 允许我们做到这一点。

要构建核密度估计（KDE），你首先需要在分布中的每个点上放置一个高斯分布（也称为核，或钟形曲线）：

```py
"""Placing a gaussian with an average value equal to every point
in the distribution of self evaluation results for good predictions
The standard deviation can be modified as necessary. Here I'm defining the
standard deviation as 0.05 for all gaussians, but they could be larger
or smaller, resulting in smoother or more sensitive KDEs
"""

import matplotlib.gridspec as gridspec
from scipy.stats import norm

fig = plt.figure(figsize=(10, 6))

# Creating a gaussian distribution with a small deviation on every point in a set of data
gs = gridspec.GridSpec(2, 1, height_ratios=[2, 1])
ax1 = fig.add_subplot(gs[0])
std = 0.05
for mean in selfeval_good:
    x = np.linspace(0, 1, 100)
    y = norm.pdf(x, mean, std)
    plt.plot(x,y)
plt.xlim([0, 1])
plt.xlabel("Gaussians built on good evaluations")

ax2 = fig.add_subplot(gs[1])
sns.swarmplot(x = 'self_eval', data = df[df['true_performance']==1])
plt.xlim([0, 1])
plt.xlabel("Individual good self evaluations")
```

![针对实际良好答案的自我评估分布中每个点的中心高斯分布](img/1a639c7cc26985add0737bd27ca4ff92.png)

针对实际良好答案的自我评估分布中每个点的中心高斯分布

然后，我们可以将它们全部加起来，创建一个平滑的预测体积。一个区域中的预测越多，体积就越大。

```py
"""modifying the code of the previous code block. Instead of saving
many gaussians, each gaussian is added to the same vector of values
In other words, wer're stacking all the gaussians on top of eachother
"""

import matplotlib.gridspec as gridspec
fig = plt.figure(figsize=(10, 6))

# Creating a gaussian distribution with a small deviation on every point in a set of data
gs = gridspec.GridSpec(2, 1, height_ratios=[2, 1])
ax1 = fig.add_subplot(gs[0])
std = 0.05
y = np.zeros(100)
for mean in selfeval_good:
    x = np.linspace(0, 1, 100)
    y += norm.pdf(x, mean, std)
plt.plot(x,y)
plt.xlim([0, 1])
plt.xlabel("Sum of all gaussians built on all good evaluations")

ax2 = fig.add_subplot(gs[1])
sns.swarmplot(x = 'self_eval', data = df[df['true_performance']==1])
plt.xlim([0, 1])
plt.xlabel("Individual good self evaluations")
```

![预测分布的体积](img/f6ed80cae8152041c7c6c4da286fd2a5.png)

预测分布的体积

在这个图中，y 轴实际上并没有什么意义。你拥有的数据越多，这个图就会越高，这意味着 y 轴依赖于密度和总预测数。实际上，我们只对密度感兴趣，因此我们可以计算高斯分布曲线下的面积，然后除以该面积。这意味着，无论你有多少预测，曲线下的面积总是 1，曲线的高度将是某一区域相对于另一区域的相对密度，而不是受样本数量的影响。

```py
"""Modification of the previous code block to create a density plot
Calculating the area under the curve, then dividing the values
by that area. This turns a vague volume of results into a density
distribution, essentially getting rid of the impact that larger numbers
of samples tend to make the y axis taller.
"""

import matplotlib.gridspec as gridspec
fig = plt.figure(figsize=(10, 6))

# Creating a gaussian distribution with a small deviation on every point in a set of data
gs = gridspec.GridSpec(2, 1, height_ratios=[2, 1])
ax1 = fig.add_subplot(gs[0])
std = 0.05
y = np.zeros(100)
for mean in selfeval_good:
    x = np.linspace(0, 1, 100)
    y += norm.pdf(x, mean, std)

#converting to density (total area under the curve, regardless of the number
#of samples, will be equal to 1\. Densities beteen distributions are comperable even
#if the number of samples are different)
area_under_curve = np.trapz(y, dx=1/100)
y = y/area_under_curve

plt.plot(x,y)
plt.xlim([0, 1])
plt.xlabel("Density of good evaluations")

ax2 = fig.add_subplot(gs[1])
sns.swarmplot(x = 'self_eval', data = df[df['true_performance']==1])
plt.xlim([0, 1])
plt.xlabel("Individual good self evaluations")
```

![](img/72c0dbe84c25f3b184c1109d0dae2e4a.png)

因此，我们已经构建了一个 KDE。我知道我一直在疯狂地使用术语，所以我想花一点时间重申这个图代表的是什么。

我们从 LLM 对问题的回答开始，然后通过让 LLM 在相同的问题和答案上多次进行高温自我评估，将每个答案转换为概率，来获取图上每个点。自我评估通常是不确定和矛盾的，因此我们想要找到最有可能实际对应正确答案的自我评估分数。为了做到这一点，我们正在查看实际良好答案的自我评估分数，并找到自我评估分数更密集的区域。如果我们有一个自我评估分数位于实际良好答案密度高的区域，那么它更有可能是一个良好的自我评估。

我们为了构建核密度估计所编写的所有代码都可以用 `scipy.stats.gaussian_kde` 替换。我们可以使用这个函数对真正良好和真正不良的答案进行自我评估，以了解在给定良好或不良答案的情况下，哪些自我评估值更有可能。

```py
from scipy.stats import gaussian_kde

# Perform KDE for each performance state
good_kde = gaussian_kde(selfeval_good, bw_method=0.3)
poor_kde = gaussian_kde(selfeval_bad, bw_method=0.3)

# Define a range of confidence scores for visualization
confidence_range = np.linspace(0, 1.0, 200)

# Evaluate KDEs over the range of confidence scores
good_density = good_kde(confidence_range)
poor_density = poor_kde(confidence_range)

# Plot the KDE for each performance state
plt.figure(figsize=(10, 6))
plt.plot(confidence_range, poor_density, label="Density of Self Eval for Poor Results")
plt.plot(confidence_range, good_density, label="Density of Self Eval for Good Results")
plt.title("KDE of Confidence Scores for Good and Poor Performance")
plt.xlabel("Confidence Score Through Self Evaluation")
plt.ylabel("Density of Predictions")
plt.legend()
plt.show()
```

![良好答案和不良答案的核密度估计，叠加显示。](img/a81a5c2516df75c7568db7c2e90b8481.png)

良好答案和不良答案的核密度估计，叠加显示。

因此，如果我们有一个 60%的自我评估，例如，我们可以通过比较该区域良好和不良答案的相对密度来计算它实际上是否是一个良好答案的概率。

```py
# Plot the KDE for each performance state
plt.figure(figsize=(10, 6))
plt.plot(confidence_range, poor_density, label="Density of Self Eval for Poor Result", alpha=0.7)
plt.plot(confidence_range, good_density, label="Density of Self Eval for Good Result", alpha=0.7)

#plotting the probabilities of good or bad at a given location
sample_confidence = 0.6
conf_poor = poor_kde(sample_confidence)[0]
conf_good =  good_kde(sample_confidence)[0]
label = f'Good Probability: {int(conf_good/(conf_poor+conf_good)*100)}%'
plt.plot([sample_confidence]*3,[0,conf_poor, conf_good], 'r', linewidth=3, label=label)
plt.plot([sample_confidence]*2,[conf_poor, conf_good], 'r', marker='o', markersize=10)

plt.title("KDE of Confidence Scores for Good and Poor Performance States")
plt.xlabel("Confidence Score Through Self Evaluation")
plt.ylabel("Density of Predictions")
plt.legend()
plt.show()
```

![在自我评估为 60%时，不良答案的密度比良好答案更高，因此我们可以说良好答案的概率是基于这些密度的相对大小。](img/f6ac71883659eec9afc46dc72638efbd.png)

在自我评估为 60%时，不良答案的密度比良好答案更高，因此我们可以说良好答案的概率是基于这些密度的相对大小。

我们可以扫描整个 x 轴，并基于已知训练数据的密度比，计算答案为良好的概率，这适用于所有可能的自我评估结果。

```py
plt.figure(figsize=(10, 6))
plt.title("Probability that the prediction is correct based on the difference of the self evaluation distributions")
good_probability = np.array([good/(good+poor) for (good, poor) in zip(good_density, poor_density)])
plt.plot(confidence_range, good_probability)
plt.xlabel("Confidence Score Through Self Evaluation")
plt.ylabel("Probability Correct")
```

![](img/0e763dfa4725f968bb8d91328fb127ee.png)

这非常巧妙，但你可能会注意到一个问题。例如，在自我评估得分为 0.2 时，概率（基于密度比）是 100%，并不是因为在该点有很多良好预测的例子，而是因为该区域没有样本。

为了解决这个问题，AutoMix 论文还讨论了在所有数据上构建核密度估计，并且只保留那些自我评估值位于数据集密集区域的结果。

```py
"""Creating a graph of probability that an answer is right
and also a graph of the density of all the training data
"""

import matplotlib.gridspec as gridspec
fig = plt.figure(figsize=(10, 6))

total_kde = gaussian_kde(self_eval, bw_method=0.3)
total_density = total_kde(confidence_range)
height_normalized_total_density = total_density/max(total_density)
confidence_threshold = 0.5
density_threshold = 0.1

#marking 
gs = gridspec.GridSpec(2, 1, height_ratios=[2, 1])
ax1 = fig.add_subplot(gs[0])
plt.plot(confidence_range, good_probability)
threshold = 0.5
plt.fill_between(confidence_range, good_probability, 0, where=(good_probability > confidence_threshold), color='blue', alpha=0.2, label=f'Probability based on density ratios > {confidence_threshold}')
plt.ylabel("Probability Correct")
plt.legend()

ax2 = fig.add_subplot(gs[1])
plt.plot(confidence_range, height_normalized_total_density, label="Normalized density of all self evaluations", alpha=1)
plt.fill_between(confidence_range, height_normalized_total_density, 0, where=(height_normalized_total_density > density_threshold), color='blue', alpha=0.2, label=f'Total normalized density > {density_threshold}')
plt.xlabel("Confidence Score Through Self Evaluation")
plt.ylabel("Density of Predictions")
plt.legend()
plt.show()
```

![除了根据密度比计算答案正确的概率（顶部）外，我们还可以构建所有数据的密度图，有效地使我们知道我们的概率是从足够的数据中得出的。](img/07dfd82beef95778c0b28e3a428c328c.png)

除了根据密度比计算答案正确的概率（顶部）外，我们还可以构建所有数据的密度图，有效地使我们知道我们的概率是从足够的数据中得出的。

因此，如果我们说一个自我评估是良好的，如果预测的概率是良好的，并且如果自我评估存在于有相当数量训练数据的一个区域。即使概率在 0.2 时可能很高，但我们知道在那个点没有数据，所以我们会对那个自我评估持怀疑态度。

使用大型语言模型（LLMs）时，通常会在成本和性能之间进行权衡。根据我们用例的成本和性能限制，我们可能愿意接受不同的答案质量概率。我们可以通过改变决定调用更大的 LLM 的阈值来平衡成本和性能，前提是较小的 LLM 已经进行了自我评估。

```py
"""Rendering a gradient of cost/performance tradeoff over the graphs
"""

import matplotlib.gridspec as gridspec
fig = plt.figure(figsize=(10, 6))

total_kde = gaussian_kde(self_eval, bw_method=0.3)
total_density = total_kde(confidence_range)
height_normalized_total_density = total_density/max(total_density)
confidence_threshold = 0.5
density_threshold = 0.1

cost_based_thresholds = [0.0,0.1,0.2,0.3,0.4,0.5,0.6,0.7,0.8,0.9]

#marking 
gs = gridspec.GridSpec(2, 1, height_ratios=[2, 1])
ax1 = fig.add_subplot(gs[0])
plt.plot(confidence_range, good_probability)
threshold = 0.5

threshold = cost_based_thresholds[0]
plt.fill_between(confidence_range, good_probability, 0, where=(np.logical_and(good_probability > threshold, height_normalized_total_density > density_threshold)), color='red', alpha=0.2, label=f'bound by cost')

for threshold in cost_based_thresholds[1:-2]:
    plt.fill_between(confidence_range, good_probability, 0, where=(np.logical_and(good_probability > threshold, height_normalized_total_density > density_threshold)), color='red', alpha=0.2)

threshold = cost_based_thresholds[-1]
plt.fill_between(confidence_range, good_probability, 0, where=(np.logical_and(good_probability > threshold, height_normalized_total_density > density_threshold)), color='red', alpha=1, label=f'bound by performance')

plt.ylabel("Probability Correct")
plt.legend()

ax2 = fig.add_subplot(gs[1])
plt.plot(confidence_range, height_normalized_total_density, label="Normalized density of all self evaluations", alpha=1)
for threshold in cost_based_thresholds:
    plt.fill_between(confidence_range, height_normalized_total_density, 0, where=(np.logical_and(good_probability > threshold, height_normalized_total_density > density_threshold)), color='red', alpha=0.2)
plt.xlabel("Confidence Score Through Self Evaluation")
plt.ylabel("Density of Predictions")
plt.legend()
plt.show()
```

![我们可能只希望自我评估结果位于具有训练示例的自我评估分数区域内，这样我们就可以基于已知数据进行决策（底部图表），但在某些用例中，我们可能愿意在较低的成本下容忍较低的输出正确概率（顶部图表）。](img/c085cc539e724194a5516f2f91f90f18.png)

我们可能只希望自我评估结果位于具有训练示例的自我评估分数区域内，这样我们就可以基于已知数据进行决策（底部图表），但在某些用例中，我们可能愿意在较低的成本下容忍较低的输出正确概率（顶部图表）。

因此，基于我们创建的自我评估训练数据，以及标注了自我评估的答案是否为好或坏的注释，我们可以构建一个概率分布，以确定答案实际上是好是坏，并基于该区域内训练数据的密度获得一定的置信度。我们可以使用这些数据来做出决策，从而允许我们对我们认为的真实性能进行“观察”。

我将跳过一些相当冗长的代码。您可以自由查看完整代码：

> [**MLWritingAndResearch/AutoMix.ipynb at main · DanielWarfield1/MLWritingAndResearch**](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/AutoMix.ipynb)

假设我们拥有三个具有不同自我评估能力的 LLMs。

![三个不同的模型，当你要求它们进行自我评估时，有些模型比其他模型更能更好地区分好答案和坏答案。我们知道这是通过比较这三个模型的核密度估计（KDEs）来实现的。注意小模型的 KDE 与大型模型的 KDE 重叠得更多。](img/f27f42a3b4921b83b96e6118e6b9aaf4.png)

在这三个不同的模型中，当你要求它们进行自我评估时，有些模型比其他模型更能更好地区分好答案和坏答案。我们知道这是通过比较这三个模型的核密度估计（KDEs）来实现的。注意小模型的 KDE 与大型模型的 KDE 重叠得更多。

基于这些数据，您可以使用这些信息来说“根据给定自我评估与已知质量答案的自我评估数据集的比较，我有 __%的信心认为这个答案是正确的。”

![由于 KDEs，评估置信度的能力。本质上，这张图是在比较模型对某个新答案的自我评估分数与模型对已知好答案和坏答案的自我评估分数。](img/a1dca44f12935675e6e23f16ca2f02cd.png)

由于 KDEs，能够评估置信度。本质上，这个图是在比较模型对某些新答案的自我评估分数与模型对已知好答案和坏答案的自我评估分数。

我们可以向我们的最小模型输入一个查询，让它自我评估，并根据该模型的 KDEs 决定自我评估是否足够好。如果不是，我们可以转向更大的模型。我们这样做，直到我们对输出满意为止。

![使用 KDEs 来做出路由决策，这是 POMDP。代码可以在这里找到](img/e1800994deaec987c44152b419806efc.png)

使用 KDEs 来做出路由决策，这是 POMDP。代码可以在[这里](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/AutoMix.ipynb)找到。

你可能会注意到输出中关于“奖励”和“成本”的文本。在 LLM 路由中，性能和成本之间存在一个基本的权衡。如果你想获得更好的性能，成本会更高。如果你想降低成本，你需要接受更低的性能。AutoMix 使用参数λ（lambda）来控制这种权衡。

我们希望始终在低成本的情况下实现高性能，但愿意根据λ在这两者之间进行平衡。如果我们更关心性能，我们可能会使用较小的λ值，如果我们更关心成本，我们可能会选择较大的λ值。这种权衡在奖励函数中定义：

![AutoMix 的奖励函数。如果你有很高的概率认为模型是正确的，那么奖励就会增加。如果你有很高的成本，奖励就会降低。](img/3ac98dc675967654552597d79da40392.png)

AutoMix 的奖励函数。如果你有很高的概率认为模型是正确的，那么奖励就会增加。如果你有很高的成本，奖励就会降低。

这实际上可能相当复杂。正式来说，在 POMDP 中，我们需要在做出决策时考虑所有模型的所有概率和所有成本。我计划在未来某个时候更深入地探讨 POMDP，这篇文章已经写得够长了，所以我只是简单地将奖励函数设为当前输出良好的概率减去λ乘以下一个模型的成本。因此，而不是查看所有未来模型的所有可能性，我只是在说“基于λ，当前输出是否足够好，与尝试下一个模型的成本相比”。

再次，完整的代码可以在[这里](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/AutoMix.ipynb)找到。

```py
"""Constructing the POMDP and running it with simulated inferences
This is a simplification of the POMDP which just looks at the probability
of the current self evaluation and the cost of the next model.
"""
class Model:
    def __init__(self, name, kde_good, kde_poor, kde_density, good_threshold, cost):
        """
        Initialize each model with KDEs for good/poor predictions, a good_threshold for trusting its output,
        and a cost associated with using this model.
        """
        self.name = name
        self.kde_good = kde_good
        self.kde_poor = kde_poor
        self.kde_density = kde_density
        self.good_threshold = good_threshold
        self.cost = cost

    def evaluate(self, self_eval, density_threshold=0.2):
        """Calculate the probability that the prediction is good based on the self evaluation score."""
        prob_good = observe_good_probability(self_eval, self.kde_good, self.kde_poor, self.kde_density, 
                                             normalized_density_threshold=density_threshold, model_name=self.name, plot=True)
        plt.show()
        return prob_good

class POMDP:
    def __init__(self, models, lambda_param=0.1):
        """
        Initialize the POMDP with a list of models and the lambda parameter that balances performance vs. cost.
        """
        self.models = models
        self.lambda_param = lambda_param  # Parameter to balance cost vs. performance in reward function

    def compute_reward(self, prob_good, cost):
        """
        Compute the reward based on the performance (prob_good) and the cost of the model.
        """
        return prob_good - self.lambda_param * cost

    def run_simulation(self, n_examples=5):
        """Run the POMDP decision process across multiple examples."""
        for example in range(n_examples):
            print(f"Example {example + 1}. Cost factor is {self.lambda_param}:")
            for model_iter, model in enumerate(self.models):
                self_eval = np.random.uniform(0.6, 1.0)  # Generate a random self-evaluation score
                print(f"  {model.name}'s self-evaluation score: {self_eval:.2f}")
                prob_good = model.evaluate(self_eval)

                # Compute reward based on the current model's performance and cost
                if model_iter<len(self.models)-1:
                    reward = self.compute_reward(prob_good, self.models[model_iter+1].cost)
                    print(f"  Reward for {model.name}: {reward:.2f} (probability good: {prob_good*100:.2f}%, cost of next: {self.models[model_iter+1].cost})")
                else:
                    reward = 1 #no more models to escelate to

                # Decision: Should we trust this model or escalate?
                if reward > 0:  # If the reward is positive, we trust the model
                    print(f"  Decision: Stick with {model.name}. Probability of good prediction: {prob_good*100:.2f}%n")
                    break  # Stop traversing as we trust this model
                else:
                    print(f"  Escalating from {model.name}. Reward was {reward:.2f}n")
            else:
                print("  No suitable model found, escalating failed.n")

# Define models dynamically with their respective KDEs, thresholds, and costs
lm1 = Model("LM1", kde_good_lm1, kde_poor_lm1, kde_density_lm1, good_threshold=0.8, cost=1)
lm2 = Model("LM2", kde_good_lm2, kde_poor_lm2, kde_density_lm2, good_threshold=0.85, cost=1.2)
lm3 = Model("LM3", kde_good_lm3, kde_poor_lm3, kde_density_lm3, good_threshold=0.9, cost=1.5)

# Initialize the POMDP with the list of models and the lambda parameter (balancing performance vs cost)
pomdp = POMDP(models=[lm1, lm2, lm3], lambda_param=0.5)

# Run the simulation
pomdp.run_simulation(n_examples=5)
```

下面是它在实际应用中的几个例子：

![这里，我们模拟向我们的最小模型发送查询，它回答该查询，并自我评估得分为 0.84。因为我们的自我评估数据集在该区域有数据，而且好的答案在该区域比错误的答案更密集（“正确概率”，是这些密度的比率），所以我们说没有必要升级到更大的 LLM。](img/9a206e3d2ea5c34ea851aacf71847347.png)

在这里，我们模拟向我们的最小模型发送一个查询，它回答了那个查询，并以 0.84 的分数自我评估。因为我们的自我评估数据集有 0.84 区域的数据，而且好的答案在那个区域比错误的答案更密集（“正确概率”，是那些密度的比率），所以我们认为没有必要升级到更大的 LLM。

![在将查询传递给第一个 LLM 后，我们得到了一个非常高的自我评估分数，这令人怀疑，因为在我们数据集中，真正好的答案几乎没有达到类似的分数。持怀疑态度，我们将查询传递给第二个 LLM，它在数据量很大的地方进行自我评估，但那些数据是针对较差的答案，所以第二个 LLM 的回答可能是错误的。然后我们升级到第三个模型，它在训练数据的一个密集区域有很高的正确概率，所以我们说这个答案是可能正确的。](img/4685af19c91e28891acc9ad8a3dbcecd.png)

在将查询传递给第一个 LLM 后，我们得到了一个非常高的自我评估分数，这令人怀疑，因为在我们数据集中，真正好的答案几乎没有达到类似的分数。持怀疑态度，我们将查询传递给第二个 LLM，它在数据量很大的地方进行自我评估，但那些数据是针对较差的答案，所以第二个 LLM 的回答可能是错误的。然后我们升级到第三个模型，它在训练数据的一个密集区域有很高的正确概率，所以我们说这个答案是可能正确的。

哇，我们已经创建了一个类似于 AutoMix 风格的 POMDP，它允许我们通过级联路由到不同的 LLM 来平衡成本和性能的权衡。让我们看看一个不同的 LLM 路由示例，它以几种不同的方式来解决这个问题。

## RouteLLM 的一些方法

[Route LLM 论文](https://arxiv.org/pdf/2406.18665)提出了几种令人信服的 LLM 路由方法：

+   相似度权重排序

+   矩阵分解

+   BERT 分类

+   因果 LLM 分类

在本文中，我们将重点关注相似度权重排序和 BERT 分类，但在我们深入探讨之前，我想谈谈 RouteLLM 在数据使用方面与 AutoMix 的不同之处。

## RouteLLM：数据的不同处理方法

我们之前讨论的 AutoMix 方法侧重于能够在非常少的数据下快速构建一个 LLM 路由器。只需几十个或几百个问题和答案的示例，你就可以使用这些数据来构建密度估计并开发 AutoMix。这非常强大，因为，从仅仅几个 LLM 和一个梦想开始，你可以在一个下午内自己创建构建 AutoMix 所需的所有数据。

RouteLLM 通过构建复杂的模型来进行复杂的路由决策，从而采取了一种更“大数据”的方法来处理 LLM 路由。这是一把双刃剑：你可能会获得更高的性能，但需要额外的成本来设置。

与 AutoMix 中那样查看自我评估结果不同，RouteLLM 分析查询本身，并尝试根据哪些模型在特定类型的查询上表现更好来做出决策。为了进行更细致的评估，他们使用了大量数据。具体来说：

+   RouteLLM 使用的大部分数据是来自[chatbot arena](https://lmsys.org/blog/2023-07-20-dataset/)的 8 万个人类偏好示例，这允许人类对两个随机的 LLM 在特定查询上的相对性能进行排名。

+   他们使用多项选择数据集[MMLU](https://paperswithcode.com/dataset/mmlu)来自动评估模型在给定提示下是否正确或错误，具有高度的确定性。

+   [Nectar](https://huggingface.co/datasets/berkeley-nest/Nectar)数据集包含了 GPT-4 对几个较小模型响应的排名。

RouteLLM 的数据预处理是一个有趣的话题，我们将在讨论他们如何实际创建路由器之前简要讨论。

RouteLLM 探索的代码在此处可用：

> [**MLWritingAndResearch/RouteLLM_BT.ipynb at main · DanielWarfield1/MLWritingAndResearch**](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/RouteLLM_BT.ipynb)

![加入 IAEE](img/12a5c73bc326b1f879c7d2a4aa02bbe1.png)

[加入 IAEE](https://iaee.substack.com/)

## 将稀疏偏好数据转换为路由数据

RouteLLM 论文中使用的原始数据集来自"Chatbot Arena"。Chatbot arena 允许用户向多个聊天机器人提问，并评价哪个他们认为是对查询的最佳回答。RouteLLM 论文使用这些数据来训练路由模型。

![用户与 Chatbot Arena 交互时看到的示例](img/2c897170dcb0b6ba4d80ba1264e11d35.png)

用户与[Chatbot Arena](https://lmarena.ai/)交互时看到的示例

这些比较的数据在[lmsys/lmsys-arena-human-preference-55k](https://huggingface.co/datasets/lmsys/lmsys-arena-human-preference-55k)数据集上提供，该数据集汇总了大约 55 千次这样的比较。

![lmsys-arena-human-preference-55k 数据集的截图。每一行展示了一些随机模型对的组合，用户指定的提示，两个模型的响应，以及人类对结果的评估。RouteLLM 论文提到了一个 80k 版本的数据集，但我没有找到这样的数据集。数据集许可协议为 Apache 2.0](img/2876d2b416c8a14885614d70f5c75bf1.png)

[lmsys-arena-human-preference-55k](https://huggingface.co/datasets/lmsys/lmsys-arena-human-preference-55k)数据集的截图。每一行展示了一些随机模型对的组合，用户指定的提示，两个模型的响应，以及人类对结果的评估。RouteLLM 论文提到了一个 80k 版本的数据集，但我没有找到这样的数据集。数据集许可协议为 Apache 2.0

这个数据集的一个问题是标签稀疏。如果我们看看每个模型在数据集中出现的频率，它相当不频繁。

```py
"""Getting the 55k dataset and showing how often a particular model appears
as model a
"""
import pandas as pd

df = pd.read_csv("hf://datasets/lmsys/lmsys-arena-human-preference-55k/train.csv")
df['model_a'].value_counts(normalize = True)
```

![由于有如此多的模型正在被评估，一个特定模型出现的频率非常低。](img/51434721918cb44791b09ab3e3bb2506.png)

由于有如此多的模型正在被评估，一个特定模型出现的频率非常低。

因此，要创建一个能够具体路由到这个或那个模型的复杂模型非常困难，因为我们没有每个特定模型的大量数据。

为了解决这个问题，RouteLLM 的作者选择了使用一种称为“Elo 评分”的方法。Elo 评分是在具有面对面竞争的游戏中排名玩家的一种流行方法，比如象棋。如果你有几个例子，比如`playerA 赢 & PlayerB 输`，`PlayerC 赢 & PlayerB 输`，`PlayerC 赢 & PlayerD 输`，你可以使用 Elo 评分为每个玩家创建一个分数，从而从最差到最好对玩家进行排名。

在这个背景下实现 Elo 排名，你可能给每个模型一个默认分数 1000，然后遍历数据集中的所有比较。

![回忆一下，55k 数据集有很多模型之间面对面比较的例子](img/ef916ea1bf1f168b27cfbc92ed817b42.png)

回想一下，55k 数据集有很多模型之间面对面比较的例子

每当一种模型战胜另一种模型时，你可能会增加获胜模型的分数并减少失败模型的分数。在 Elo 排名中，分数变化的幅度与两个模型分数之间的差异有关：如果一个模型明显优于另一个模型并获胜，那么分数不应该变化太多，因为很明显一个排名更高的模型应该获胜。然而，如果一个低分的模型战胜了一个高分的模型，排名的变化应该更加显著，因为这样的结果意味着他们的分数非常错误。通常，分数变化的幅度也有一个限制，所以分数不会因为幸运的胜利而大幅波动。

在这里，我正在实现 Elo 排名在聊天机器人竞技场数据集上，按性能顺序排名 LLM。

```py
"""Iterating through human comparisons and adjusting scores
in order to rank which models are better or worse based on human eval
"""

# Initialize the ELO ratings for each model
elo_ratings = {}

def get_elo(model):
    """Get the ELO rating for a model, defaulting to 1000."""
    return elo_ratings.get(model, 1000)

def update_elo(winner, loser, k=32, draw=False):
    """Update ELO ratings for a winner and loser model, or in case of a draw."""
    winner_elo = get_elo(winner)
    loser_elo = get_elo(loser)

    # Calculate expected scores
    expected_winner = 1 / (1 + 10 ** ((loser_elo - winner_elo) / 400))
    expected_loser = 1 / (1 + 10 ** ((winner_elo - loser_elo) / 400))

    # Define the score outcome
    if draw:
        winner_score = loser_score = 0.5
    else:
        winner_score = 1
        loser_score = 0

    # Update ratings
    elo_ratings[winner] = winner_elo + k * (winner_score - expected_winner)
    elo_ratings[loser] = loser_elo + k * (loser_score - expected_loser)

# Process each row in the DataFrame to update the ELO ratings
for _, row in df.iterrows():
    model_a = row['model_a']
    model_b = row['model_b']

    if row['winner_model_a'] == 1:
        update_elo(model_a, model_b)
    elif row['winner_model_b'] == 1:
        update_elo(model_b, model_a)
    elif row['winner_tie'] == 1:
        update_elo(model_a, model_b, draw=True)

# Convert ELO ratings to a DataFrame for easy viewing
elo_df = pd.DataFrame(list(elo_ratings.items()), columns=['Model', 'ELO Rating']).sort_values(by='ELO Rating', ascending=False)
elo_df.reset_index(drop=True, inplace=True)

# Display the DataFrame using tabulate for a cleaner output
elo_df
```

![结果 Elo 排名](img/6bfe543eac2010bb7854bce9a1811779.png)

结果 Elo 排名

我们之所以费心计算 Elo 分数，是为了能够将模型分组到“弱”和“强”类别。RouteLLM 的目标不是路由到特定的模型，而是决定一个模型应该被发送到一个更强但更昂贵的模型，或者一个更弱但更便宜的模型。因此，我们可以从这些模型的组中训练，而不是路由到单个模型，从而减轻标签稀疏的问题。

这里是一个创建强模型和弱模型组的例子：

```py
#strong models
strong_models = elo_df[elo_df.Group <=1]['Model'].unique()
strong_models
```

![](img/dd1d7596fb60ed6ce1d9077b309715f5.png)

```py
# weaker than very strong models
weak_models = elo_df[(elo_df.Group>1) &amp; (elo_df.Group<=3)]['Model'].unique()

weak_models
```

![](img/087671c266038b7477a3016b3941d9a7.png)

这不是 RouteLLM 团队使用的所有数据，他们还从其他来源构建了类似的数据，但对我们来说，这是关键。现在我们有了数据，让我们看看 RouteLLM 是如何处理路由的！

## RouteLLM – 使用 Bradley-Terry 模型的相似度匹配

RouteLLM 论文实际上探索了四种不同的 LLM 路由方法。我们只讨论两种：“使用 Bradley-Terry 模型的相似度匹配”和“BERT 分类”。

“使用 Bradley-Terry 模型进行相似度匹配”的想法与我们在 AutoMix 中之前讨论的方法在某种程度上相似，因为 Bradley-Terry 模型是一种轻量级的建模策略，可以即时执行。与 AutoMix 的不同之处在于，这种方法使用更多的数据来做出决策，并且使用嵌入（而不是级联中的自我评估）来做出路由决策。

如果这对你来说有道理，那很好。如果没有，那也行。在接下来的章节中，我们将解释如何使用 Bradley-Terry 模型的相似度匹配。

### 方法概述

相似度匹配的整体概念依赖于一种称为编码器的模型的使用。编码器接受一些任意文本并将其提炼成一个数值表示，这个表示以某种方式代表了文本的意义。

![编码器的一般概念，来自我的关于 CLIP 的文章](img/4d320426dbb1a76b714a9af8398d19eb.png)

编码器的一般概念，来自我的关于[CLIP](https://medium.com/towards-data-science/clip-intuitively-and-exhaustively-explained-1d02c07dbf40)的文章

编码器在“检索增强生成”等方法中很受欢迎，这些方法使用编码器的结果来查找与其它信息相似的信息。

![使用编码来找到与提示相关的信息。来自我的关于 RAG 的文章](img/8b682987306dc5e43791e6e2d42317d4.png)

使用编码来找到与提示相关的信息。来自我的关于[RAG](https://medium.com/towards-data-science/retrieval-augmented-generation-intuitively-and-exhaustively-explain-6a39d6fe6fc9)的文章

在路由的背景下，这个想法是查看我们所有的问答示例并计算一个嵌入。

![在用 ELO 排名将模型分为好和坏等级之后，我们可以说每个问题需要一个小或大的模型来回答。然后，我们可以将问题的文本传递给编码器。](img/63f3f05cab8fdfa8546048a01ab34746.png)

在我们使用 ELO 排名将模型分为好和坏等级之后，我们可以说每个问题需要一个小或大的模型来回答。然后，我们可以将问题的文本传递给编码器。

然后，当一个新的问题到来时，我们比较嵌入与我们的数据集中问题的接近程度。

![我们可以使用相同的编码器对一些新的查询进行编码，并比较新编码与数据集中每个查询的相似度或不同度。因为编码器被设计为将相似的事物分配到相似的向量中，我们可以利用这一点在数据集中搜索相似的问题。](img/22ebac6c39be3dbf9d85158c8495d949.png)

我们可以使用相同的编码器对一些新的查询进行编码，并比较新编码与数据集中每个查询的相似度或不同度。因为编码器被设计为将相似的事物分配到相似的向量中，我们可以利用这一点在数据集中搜索相似的问题。

然后，我们可以使用嵌入的接近度来决定使用小模型还是大模型更合适。

![在这里，查询的编码表示与第二个问题最为相似，需要一个大模型才能正确回答。因此，我们可能会选择使用一个大模型来回答这个问题。](img/8e1559bf25251fe31118cc2e99607216.png)

在这里，查询的编码表示与第二个问题最为相似，需要一个大模型才能正确回答。因此，我们可能会选择使用一个大模型来回答这个问题。

当然，我们可以在那里停下来。如果更多类似的问题需要一个大模型，那么就使用一个大模型。AutoMix 的作者决定采用一种稍微复杂一些的方法，称为布拉德利-特里模型。

### 布拉德利-特里模型

我可能会在不久的将来撰写一篇专门的文章，介绍布拉德利-特里模型及其应用。现在，我们可以从高层次上探讨这个概念。

实质上，布拉德利-特里模型是一种轻量级模型，可以快速训练以在成对比较之间进行预测。它可以有多种形式，但最简单和最直观的形式是这样的：

![布拉德利-特里模型最简单的形式。](img/b220b443e70d4b856659d0325b968f9c.png)

布拉德利-特里模型最简单的形式。

实际上，如果我们知道事物 *i* 发生的概率和事物 *j* 发生的概率，我们可以说两个互斥的事物发生的可能性（事物 *i* 与事物 *j*）。

这听起来很酷，但这实际上不是一个模型，而只是一个函数。当我们添加一些参数时，布拉德利-特里模型才开始发挥作用。

![布拉德利-特里模型的一种参数化形式。这种形式在 RouteLLM 中使用，同时也是布拉德利和特里最初提出的形式。](img/f61c75763df5f94477733d0754ae56a0.png)

布拉德利-特里模型的一种参数化形式。这种形式在 RouteLLM 中使用，同时也是布拉德利和特里最初提出的形式。

这很有用，因为如果我们知道“事物 *i* 与事物 *j*”发生的概率（比如我们需要一个大模型还是一个小模型），那么我们可以在众多示例中学习到最佳效果的参数 βi 和 βj。

AutoMix 论文选择使用一种略有不同的形式，本质上等效，并将符号 ξ 替换为 β。

![AutoMix 论文中使用的形式。这本质上等同于之前讨论过的形式，只是替换和移动了几个符号。来源。](img/6ad2f8d76bfa6e8035bb6e70d7deb1f5.png)

AutoMix 论文中使用的形式。这本质上等同于之前讨论过的形式，只是替换和移动了几个符号。[来源](https://arxiv.org/pdf/2406.18665)。

现在需要知道的是，这个方程有参数，我们可以学习这些参数，以便 Bradley-Terry 模型能够输出某事发生的概率。因此，如果我们直接知道概率（例如，选择大模型的概率，我们知道这基于人类偏好数据，可以是 100%或 0%），我们可以学习参数ξwi 和ξli 来构建一个能够学习输出该概率的模型。

如果这还不完全清楚，不要担心，我们将在接下来的几节中多次解释。

### AutoMix 使用 Bradley-Terry 模型概述

从 AutoMix 的视角来看，我们知道给定查询应该使用大模型还是小模型。我们知道这一点，因为我们已经将模型分为大和小类别，并且有人类的偏好数据。

![回想一下，人类说这个或那个模型更好。我们还根据它们的 elo 分数将模型分为强组和弱组。](img/ef916ea1bf1f168b27cfbc92ed817b42.png)

回想一下，我们有这样的数据，人类说这个或那个模型更好。我们还根据它们的 elo 分数将模型分为强组和弱组。

因此，当我们收到一个新的查询时，想法是找到数据集中最相似的查询，使用这些相似的查询来训练一个 Bradley-Terry(B-T)模型，然后使用这个 Bradley-Terry 模型来预测新查询应该使用小模型还是大模型。

![我们知道应该选择大模型的概率，因为我们有偏好数据。我们还知道查询与数据集中查询的相似性，因为我们有编码的距离。想法是使用这些概率，通过相似性加权到用户的查询，来训练一个 Bradley-Terry 模型。一旦训练完成，这个 BT 模型将给我们一个关于为用户的查询选择大模型还是小模型的概率。](img/639660ac0a1ca73d8237b1d193254a2b.png)

我们知道应该选择大模型的概率，因为我们有偏好数据。我们也知道查询与数据集中查询的相似性，因为我们有编码的距离。想法是使用这些概率，通过相似性加权到用户的查询，来训练一个 Bradley-Terry 模型。一旦训练完成，这个 BT 模型将给我们一个关于为用户的查询选择大模型还是小模型的概率。

这种方法比仅仅说“这个查询相似，所以我们应该使用相同大小的模型”更复杂，因为它允许我们根据新查询与数据集中许多查询的邻近度进行调整。我们可以使用“有点相似”的查询来更新我们的模型“一点”，而使用“更相似的查询”来更新我们的模型“更多”。

AutoMix 论文中他们这样做是通过将查询的邻近度转换为权重，然后使用这些权重来决定我们的数据集中给定示例对 Bradley-Terry(B-T)模型训练的影响程度。

让我们通过代码实现这种方法。

### 实现 AutoMix 的 Bradley-Terry 模型

再次，完整的代码可以在[这里](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/RouteLLM_BT.ipynb)找到。

首先，回忆一下我们之前计算了哪些模型最强，哪些模型最弱，并将它们分为两组。让我们首先创建一个包含提示和对于相似的提示应该选择强模型还是弱模型的 dataframe。

```py
# Filter rows where there's a match between a strong and a weak model
matches = df[((df['model_a'].isin(strong_models)) &amp; (df['model_b'].isin(weak_models))) |
             ((df['model_a'].isin(weak_models)) &amp; (df['model_b'].isin(strong_models)))].copy()

# Reconstruct DataFrame to show whether strong or weak model won
def identify_winner(row):
    if row['model_a'] in strong_models and row['winner_model_a'] == 1:
        return 'strong'
    elif row['model_b'] in strong_models and row['winner_model_b'] == 1:
        return 'strong'
    elif row['model_a'] in weak_models and row['winner_model_a'] == 1:
        return 'weak'
    elif row['model_b'] in weak_models and row['winner_model_b'] == 1:
        return 'weak'
    else:
        return 'tie'

# Apply the identify_winner function to create a new column
matches.loc[:, 'Winner'] = matches.apply(identify_winner, axis=1)  # Use .loc to set the new column

# Select and rearrange columns for clarity
result_df = matches[['Winner', 'prompt']]
result_df
```

![所有查询（在这个例子中称为提示），以及如果人类判断强模型或弱模型更好。](img/343b9709846a1e91a9cb52bee5eb4d5a.png)

所有查询（在这个例子中称为提示），以及如果人类判断强模型或弱模型更好。

我们需要计算数据集中的所有查询的嵌入。当我们得到一些新查询时，我们将以类似的方式计算它的嵌入。

```py
"""Embedding all 
"""
import numpy as np
import pandas as pd
from langchain.embeddings import OpenAIEmbeddings

# Initialize the LangChain OpenAI embeddings model
embeddings_model = OpenAIEmbeddings(model="text-embedding-ada-002")  # Use the small model

# Get batch embeddings for all prompts in result_df
prompts = result_df['prompt'].tolist()

#sanatizing
prompts = [p.replace('<|endoftext|>', '') for p in prompts]

result_df['prompt_embedding'] = embeddings_model.embed_documents(prompts)
```

![图片](img/8909faf12e26527939a7830310e28375.png)

因此，我们有一个包含训练数据嵌入的大列表，我们还将有一个来自新查询的嵌入。现在让我们定义一种计算相似度的方法。

我们使用余弦相似度来做这件事，这是 AI 编码器通常基于的“距离”类型。在余弦相似度中，指向相似方向的向量被认为是接近的，而指向不同方向的向量被认为是相距甚远。

![在余弦相似度中，向量 A 会被认为“接近”向量 B，而向量 A 会“远离”向量 C。这是因为向量 A 和 B 的方向相似，而 A 和 C 的方向不同。](img/3edadc89babd8bc244e73a6c0eee75b0.png)

在余弦相似度中，向量 A 会被认为“接近”向量 B，而向量 A 会“远离”向量 C。这是因为向量 A 和 B 的方向相似，而 A 和 C 的方向不同。

我们可以使用以下表达式来计算余弦相似度：

![余弦相似度。基本上，这个数学公式是在说余弦相似度等于两个向量（所有元素相乘的总和）的点积除以两个向量的模长。](img/eee41822080db29e4a8682571aab43a7.png)

余弦相似度。基本上，这个数学公式是在说余弦相似度等于两个向量（所有元素相乘的总和）的点积除以两个向量的模长。

这本身并没有什么意义。我们不在乎这些数字有多大或多小，而是它们相对于彼此的大小。我想知道所有查询中**最相似**的查询，这样我就可以做出路由决策。

因此，AutoMix 的作者选择将这些相似度分数进行归一化，将所有值压缩到 0 到 1 的范围内，其中 1 是最接近的项目。

![《RouteLLM》论文中相似度的表达式。这基本上只是在说偏好数据与用户查询的相似度等于余弦相似度除以所有偏好数据中的最大余弦相似度。](img/f8fc852870cd657b574b2cb89a6d145f.png)

《RouteLLM》论文中相似度的表达式。这基本上只是在说偏好数据与用户查询的相似度等于余弦相似度除以所有偏好数据中的最大余弦相似度。

然后，因为研究人员喜欢数学，他们使用以下表达式计算了一个权重：

![根据《RouteLLM》论文，特定偏好示例的实际权重等于某个常数γ的 1 次方加上之前计算出的相似度。](img/1ea1c15fad6375a39b93d85135de743b.png)

根据《RouteLLM》论文，特定偏好示例的实际权重等于某个常数γ的 1 次方加上之前计算出的相似度。

为什么？我不在乎。这篇文章可能已经晚了两个月。实际上在训练 Bradley-Terry 模型时可能非常有用。他们推荐γ=10 的值。以下是我根据新查询的嵌入和一组现有嵌入实现的权重计算方法：

```py
import numpy as np

def calculate_weight(new_query_embedding, training_query_embeddings, gamma=10):
    """Returns a weight for each training query embedding via normalized cosine similarity.
    Parameters:
    - new_query_embedding: numpy array of shape [embedding_dim], the embedding of the new query.
    - training_query_embeddings: numpy array of shape [N, embedding_dim], embeddings of training queries.
    - gamma: float, scaling factor for the weight calculation.
    Returns:
    - weights: numpy array of shape [N], weights for each training query embedding.
    """

    #calculating cosine similarity of the new query vs all training queries
    dot = np.dot(training_query_embeddings, new_query_embedding)
    norms_training = np.linalg.norm(training_query_embeddings, axis=1, keepdims=True)
    norm_new = np.linalg.norm(new_query_embedding)
    cosine_similarities = (dot/(norms_training.T*norm_new))[0]

    #Normalizing cosine similarities by max value
    normalized_similarities = cosine_similarities/max(cosine_similarities)

    #calculating weight
    return gamma ** (1+normalized_similarities)

# Testing with sample data
# Create a random embedding for the new query
np.random.seed(0)
new_query_embedding = np.random.rand(10)

# Create random embeddings for training queries
training_query_embeddings = np.random.rand(10, 10)

# Calculate weights
weights = calculate_weight(new_query_embedding, training_query_embeddings, gamma=10)
weights
```

![在这个例子中，我们创建了一个查询嵌入的样本，以及可能存在于人类偏好集中的 10 个查询嵌入样本。然后我们计算了权重，其中较大的权重意味着该嵌入与查询更相似。](img/48b856af7284978be851c26e60741d48.png)

在这个例子中，我们创建了一个查询嵌入的样本，以及可能存在于人类偏好集中的 10 个查询嵌入样本。然后我们计算了权重，其中较大的权重意味着该嵌入与查询更相似。

不管怎样。

我们现在根据每个元素与用户提出的新查询的相似度，为数据集中的每个元素分配了一个权重。

使用这些权重，我们可以训练 Bradley-Terry（B-T）模型，这最终将是我们做出路由决策的东西。

![回想一下高级方法，使用偏好数据和它与用户查询的相似度通过 BT 模型做出路由决策。](img/639660ac0a1ca73d8237b1d193254a2b.png)

回顾一下高级方法，通过使用偏好数据和它与用户查询的相似性，通过 BT 模型做出路由决策。

为了做到这一点，我们将使用 RouteLLM 论文中提出的以下优化函数。

![优化 Bradley-Terry 模型，来自 RouteLLM 论文](img/be91584806665b169ebc67751655ef5b.png)

优化 Bradley-Terry 模型，来自[RouteLLM 论文](https://arxiv.org/pdf/2406.18665)

让我们逐个解释这个元素。

"argmin"表示我们希望通过改变ξ（在这种情况下是ξwi 和ξli）的值来寻找这个函数的最小值。

![在这种情况下，优化意味着我们要最小化这个累积值。](img/044af60e7b7100bc41f78bd2a386b656.png)

在这种情况下，优化意味着我们要最小化这个累积值。

这个函数考虑了我们偏好数据表中的每个元素。我们将为我们的偏好数据集中的所有数据计算一些分数，并尝试最小化总分数。

![回想一下我们有一个关于 LLM 响应的人为判断的大表。这是 Dpref。这个表达式意味着我们将遍历这个表并累计一个总分。](img/976b2be6c10990c1c5bcfef8f9ada81d.png)

回想一下我们有一个关于 LLM 响应的人为判断的大表。这是 Dpref。这个表达式意味着我们将遍历这个表并累计一个总分。

对于给定的偏好实例*i*，我们将通过该实例的权重来调整其重要性。

![如果特定问题与我们试图为构建路由决策的问题相似，wi 将是一个大数字。否则，wi 将是一个小数字。这意味着训练 B-T 模型受用户查询与数据集中数据相似度的影响。](img/990167894705584d67ebd463c56e95b4.png)

如果特定问题与我们试图为构建路由决策的问题相似，wi 将是一个大数字。否则，wi 将是一个小数字。这意味着训练 B-T 模型受用户查询与数据集中数据相似度的影响。

这就是我们真正要最小化的核心内容：

![图片](img/d440b23310f397378d3381f2c9222fe0.png)

函数ℓ被称为"二元交叉熵"。我认为我们不需要深入探讨，但它在数据科学中是一个非常常见的函数。如果你有一件应该是 0 或 1 的东西，以及一个预测如 0.1 或 0.9，如果你的预测远离它应有的值，二元交叉熵函数会给你一个很大的数字，如果它接近，则会给出一个小的数字。

在这里，*li*是特定预测应该有的值（我们知道路由器应该预测大或小模型，因为我们有偏好数据。这可能是 1 或 0）

![图片](img/639bfe2db080fe422d7bcb9e235cd3d3.png)

我们将比较这个输出与我们的 Bradley-Terry（B-T）模型的输出，该模型给出一个概率。

![值得注意的是，AutoMix 的作者们在学习ξ值方面做了一些奇怪的事情，这就是为什么它们有 w 和 l 的下标，可能是因为在这个特定例子中，它们对应于获胜和失败模型的ξ值。我忽略了很多这些内容，只是为大型模型使用一个ξ值，为小型模型使用一个ξ值。](img/55f865390d5bfbe1a9b46557a68dbb8b.png)

值得注意的是，AutoMix 的作者们在学习ξ值方面做了一些奇怪的事情，这就是为什么它们有*w*和*l*的下标，可能是因为在这个特定例子中，它们对应于获胜和失败模型的ξ值。我忽略了很多这些内容，只是为大型模型使用一个ξ值，为小型模型使用一个ξ值。

在实现 B-T 模型时，我只有两个ξ值：一个用于模型应该大的时候，一个用于模型应该小的时候。然后我使用这两个参数在布拉德利-特里（B-T）模型中使用，以得到一个概率。这些参数最初被初始化为随机值。

![布拉德利-特里模型，预测应该调用大型模型的可能性。](img/b96b2b4f4c451783ee39d2377582b4ca.png)

布拉德利-特里模型，预测应该调用大型模型的可能性。

![我开始使用两个ξ的随机值，一个使得选择大型模型的可能性更大，另一个使得选择小型模型的可能性更大。我承认，这有点愚蠢。在这个时候，我本可以直接优化一个参数ξ，它代表了这两个值之间的差异。](img/97a45a20ccc1031b078f8986bf8241fd.png)

我开始使用两个ξ的随机值，一个使得选择大型模型的可能性更大，另一个使得选择小型模型的可能性更大。我承认，这有点愚蠢。在这个时候，我本可以直接优化一个参数ξ，它代表了这两个值之间的差异。

然后我使用二元交叉熵将 B-T 模型的输出与理想情况下应有的概率进行比较，从而得到我们想要最小化的损失值。

![假设我们想要优化我们的布拉德利-特里模型以应对我们偏好数据中的一个问题。比如说，我们知道这个问题应该由一个大语言模型来回答（因为我们知道人类的偏好）并且我们根据它与用户新查询的相似度计算了该问题的权重为 0.7。](img/027477f670b3f5055b1aa65b5f6f2a0f.png)

假设我们想要优化我们的布拉德利-特里模型以应对我们偏好数据中的一个问题。比如说，我们知道这个问题应该由一个大语言模型来回答（因为我们知道人类的偏好），并且我们根据它与用户新查询的相似度计算了该问题的权重为 0.7。

![我们可以根据当前的ξ值评估 B-T 模型。](img/017e5b585f12ca7b0724f4aa5898c4af.png)

我们可以根据当前的ξ值评估 B-T 模型

![使用二元交叉熵计算预测值与损失值](img/c24efb8a870902b4147819c802cfe52a.png)

使用二元交叉熵计算预测值与损失值

我将损失值按偏好数据中该示例与原始查询的相似度进行缩放。然后我还按一个小的学习率进行缩放，以便数据中的每个示例只对参数产生增量影响。

![使用损失、权重（在这个例子中为 0.7）以及一个小的常数值 0.001 来计算δ（delta）。这代表了我们应根据这个特定的偏好数据示例调整ξ参数的程度。](img/83046e7da884f06dba16657ff78ca6a9.png)

使用损失、权重（在这个例子中为 0.7）以及一个小的常数值 0.001 来计算δ（delta）。这代表了我们应根据这个特定的偏好数据示例调整ξ参数的程度。

我随后根据这个δ值更新了 Bradley-Terry（B-T）模型中的ξ值，使其更准确。

如果我们迭代这个过程，遍历所有偏好数据，我们最终会找到ξ值，这些值将使 B-T 模型相对于所有偏好数据及其与用户查询的相似度最小化损失。

这里是代码：

```py
def compute_coefficients(weights, labels, learning_rate=0.01, epochs=20):
    """Computes the Bradley-Terry Coefficients based on the weights and labels for each query.

    Parameters:
    - weights: numpy array of shape [N], weights for each training query embedding.
    - labels: numpy array of shape [N], binary labels (0 or 1) for each training example.
    - learning_rate: float, learning rate for gradient descent. This is a small number because
                     we only want to update our parameters a little bit for each example
    - epochs: int, number of iterations for gradient descent.

    Returns:
    - xi: numpy array of shape [2], optimized BT coefficients for small and large models
    """

    def binary_cross_entropy_loss(label, probability):
        """Calculate binary cross-entropy loss for a single example with probability clipping to avoid log(0)."""
        epsilon = 1e-10  # Small value to prevent log(0)
        probability = np.clip(probability, epsilon, 1 - epsilon)
        return -(label * np.log(probability) + (1 - label) * np.log(1 - probability))

    # Initialize coefficients (xi) randomly, one for each class
    # In the RouteLLM paper they learn one coefficient for 10 parititions,
    # But I found the details to be confusing. I'm computing coefficients for
    # small models and large models as we defined previously

    #the labels represent if large is necessary (1) or not (0), so index 0
    #of this should represent the coefficient of the large model not being
    #necessary, and index 1 represents the coefficient large model being
    #necessary. These coefficients will be optimized to bias one vs the other.

    # note: The BT model is optimized for *every query*, meaning
    # these will be optimized based on the similarities weights
    # for an individual case.
    xi = np.random.rand(2)

    #if there's a strong bias towards one model or the other throughout the data,
    #the BT model will learn that bias heavily, and thus won't learn routing nuance.
    #As a result, we're going to balance against that bias by biasing the gradient
    #of the loss when the label indicates a large model. If the large model is
    #called more often in the training, then this value will be <1\. If less often,
    #this value will be >1.

    #note, this had no appreciable effect so I won't discuss it
    large_model_bias = 1/(labels.sum()/len(labels))

    for epoch in range(epochs):
        total_loss = 0
        gradients = np.zeros_like(xi)

        for i, (weight, label) in enumerate(zip(weights, labels)):
            # Calculate the probability using the Bradley-Terry model
            # this essentially asks the bradley terry model, based on the two
            # coefficients, how likely it is that a large model is necessary (1)
            delta = np.clip(xi[1] - xi[0], -500, 500)  # Clipping to prevent overflow in exp
            probability = 1 / (1 + np.exp(-delta)) #probability of a large model being required

            # Calculate the cross-entropy loss
            loss = binary_cross_entropy_loss(label, probability)
            weighted_loss = weight * loss
            total_loss += weighted_loss

            #Scaling loss if the model is large, according to bias
            if label:
                loss = large_model_bias*loss

            # Calculating gradients
            # Here I'm seperatly defining the direction to push the gradients,
            # based on the label, and the magnitude of that push based on the
            # weight and loss.

            # direction is based on if the prediction should be towards large
            # +1 for towards large, -1 for towards small
            direction = (label*2-1)

            gradient_large = direction*(weight * loss)
            graident_small =(-1*direction)*(weight * loss)

            # xi[0] = small model, and xi[1] = large model
            gradients = np.array([graident_small, gradient_large])

        # it made more sense to me to represent the chang in terms
        # of what should be happening, rather than minimizing loss,
        # so here we're adding the gradients rather than subtracting them
        # this isn't really coacher but it made sense to me
        xi += learning_rate * gradients

        # Optional: Print loss for monitoring
        if epoch % 5 == 0:
            print(f"Epoch {epoch}, Total Loss: {total_loss}")

    return xi

if True:
    # Testing the functions with sample data
    # Create random embeddings for new and training queries
    np.random.seed(10)
    n_classes = 2
    n_examples = 10
    embedding_dim = 20

    new_query_embedding = np.random.rand(embedding_dim)
    training_query_embeddings = np.random.rand(n_examples, embedding_dim)

    # Calculate weights
    weights = calculate_weight(new_query_embedding, training_query_embeddings, gamma=10)

    # Generate random binary, corresponding to if a large is necessary (1) or not (0)
    labels = np.random.randint(0, n_classes, size=n_examples)

    # Compute BT coefficients
    coefficients = compute_coefficients(weights, labels, learning_rate=0.01, epochs=10)
    print("Computed BT coefficients:", coefficients)
```

![这里大型模型的系数要大得多，这意味着 Bradley-Terry 模型会非常有信心地根据这些随机数据选择大型模型。这里的损失值上升，因为它实际上不是损失，而是奖励，正如我在代码中定义的那样。最终的结果在功能上是等效的。](img/9b9e817f32675f19d2a4996c90953d79.png)

这里大型模型的系数要大得多，这意味着 Bradley-Terry 模型会非常有信心地根据这些随机数据选择大型模型。这里的损失值上升，因为它实际上不是损失，而是奖励，正如我在代码中定义的那样。最终的结果在功能上是等效的。

**现在来说说结果**

我们可以在每次有新查询进来时计算这些 BT 系数。因此，我们不是定义一个大的路由模型，而是在每次想要做出路由决策时，使用新查询的相似度来定义一个新的模型。当我们得到一个新查询时，嵌入将不同，这意味着权重将不同，这意味着优化将不同，这意味着系数将不同，这意味着 BT 模型的预测将不同。

因此，每次我们想要决定一个特定的查询应该去哪里时，我们都在训练一个新的、微小的路由模型。非常巧妙！

### 唯一的问题

太酷了——我认为这种方法真的很吸引人。唯一的问题是，我无法让它工作。我定义了一些代码，这些代码遍历训练数据，并使用 BT 模型从训练集中的数据中得出路由决策。BT 模型未能做出任何实质性的决策。

```py
import math

#reformatting the training data
bt_data = result_df[['prompt_embedding', 'Winner']].reset_index(drop=True)
bt_data.loc[:, 'Winner'] = bt_data['Winner'].map({'strong':1, 'weak':0, 'tie':0})

labels = bt_data['Winner'].values
embeddings = np.array(list(bt_data['prompt_embedding'].values))

#defining a function for computing the bradley terry model
#and routing accordingly
def route_with_BT_model(query, embeddings, threshold=0.5):
    """This function essentially does _ things:
    1\. it embeds the query
    2\. it compares the embedded query to the embedded training data,
    and uses those comparisons to construct a bradley terry model
    3\. it uses the bradley terry model (which is essentially just two
    coefficients) to make a prediction of if a large or small model is
    appropriate
    4\. it compares that probability with a probability threshold, allowing
    us to control the implicit cost/performance tradeoff of using small and
    large llms

    the threshold essentially says how confident we need to be that a small
    model is sufficient in order to route to it. 0.5 would lean on the BT
    model, <0.5 would be cost saving, and >0.5 would bias for performance.
    """

    #embedding query
    query_embedding = np.array(embeddings_model.embed_documents(query)[0])

    #calculating weights, based on the training datas similarity
    #to the query. gamma=10 is recommended
    weights = calculate_weight(query_embedding, embeddings, gamma=10)

    #optimizing a Bradley-Terry model, based on the weights
    coefficients = compute_coefficients(weights, labels, learning_rate=0.01, epochs=10)

    print('coefficients:')
    print(coefficients)

    #computing probability based on the coefficients
    #the way the data is set up, a value of 1 is routing to large models,
    #and a value of 0 routes to small models.
    prob_large = 1/(1+np.exp(coefficients[0]-coefficients[1]))

    return prob_large

indexes = [0,1,2,3,4,5,6,7]

for i in indexes:
    print('======================')
    s = result_df.iloc[i]
    print(s['Winner'])
    prom_large = route_with_BT_model(s['prompt'], embeddings[:10,:])
    print(f'predicted {prom_large}, should have predicted {round(s["winner_label"])}')
```

![BT 模型应该做出决策，但它每次都预测几乎相同的值。](img/816af7b746c400337fd91654d999d6d6.png)

BT 模型应该做出决策，但它每次都预测几乎相同的值。

完全有可能我在实现方面出了些问题，但我决定不再深入挖掘，因为我对测试结果不满意。

事实上，我们有很多基于“基于接近度的布拉德利-特里优化”的花哨玩意儿，但最终我们需要能够区分具有相似或不同要求的问题。理想情况下，当我们收到一个查询时，我们希望能够说“这个查询与这组查询相似，而且所有这些查询都需要一个大模型”。因此，需要大模型的问题的嵌入和需要小模型的问题的嵌入之间应该有一些实质性的差异。

我快速编写了一个函数，它接受一个问题，并找出这个问题与人类评估偏好数据中所有其他问题的相似度。为了使这个系统工作，需要相同模型的问题的嵌入应该比需要不同模型的问题的嵌入更接近。然而，在我的测试中并没有明显的区别。

```py
import matplotlib.pyplot as plt

# Exploring the underlying distance distributions of weak and strong queries
def explore_closness_of_index(result_df, index):
    """finds how close index is to all others
    and returns key metrics
    """

    #getting the partitions being analyzed
    df = result_df.reset_index(drop=True)
    item = df.loc[index]
    df_other = df.drop(index, axis=0)

    #getting the embeddings
    embedding = np.array(item['prompt_embedding'])
    other_embeddings = np.array(list(df_other['prompt_embedding'].values))

    #getting labels of what model should be chosen
    item_label = round(item['winner_label'])
    other_labels = round(df_other['winner_label'])

    #weight, as previously defined, is essentially just cosine similarity normalized,
    #so I can use that to conveniently calculate closeness
    weights = calculate_weight(embedding, embeddings, gamma=1.1)

    # Separate closeness values based on whether they match the target label
    same_label_closenesses = [c for c, l in zip(weights, other_labels) if l == item_label]
    different_label_closenesses = [c for c, l in zip(weights, other_labels) if l != item_label]

    # Plot the overlayed histogram
    plt.figure(figsize=(16, 4), dpi=80)
    plt.hist(same_label_closenesses, bins=15, alpha=0.5, label='Same Label', edgecolor='black', density=True)
    plt.hist(different_label_closenesses, bins=15, alpha=0.5, label='Different Label', edgecolor='black', density=True)

    # Add labels and legend
    plt.xlabel('Closeness')
    plt.ylabel('Frequency')
    plt.title(f'Overlayed Histogram of Closenesses by Label for index {index}')
    plt.legend()

    # Display the plot
    plt.show()

    # return weights

#getting how close a certain question is to other questions that have
#the same or different requierments
explore_closness_of_index(result_df, 0)
explore_closness_of_index(result_df, 1)
explore_closness_of_index(result_df, 2)
```

![当您查看数据集中问题的单个嵌入时，它们的嵌入距离与其他具有相同或不同模型要求的问题相似。这意味着编码器不擅长为这个任务组织数据。](img/421a1f08ef8bac5913cf2cacb0f47b9d.png)

当您查看数据集中问题的单个嵌入时，它们的嵌入距离与其他具有相同或不同模型要求的问题相似。这意味着编码器不擅长为这个任务组织数据。

再次强调，完全有可能我在某个地方出了问题，但我认为一个双参数模型在这个几乎完美重叠的分布集中有解开的机会是非常不可能的。

在我个人看来，我认为这种方法过于依赖 OpenAI 的编码器将文本嵌入为向量（他们使用了*text-embedding-3-small*，我在我的开发中进行了测试）。虽然现成的编码器在组织信息方面非常出色，但它们并非魔法。编码器并没有针对*这个特定任务*来训练以组织查询。因此，我个人认为，期望任何使用现成编码器的简单模型能够神奇地完美地空间上分离数据，以便布拉德利-特里模型可以工作，这是可疑的。

我确实认为，然而，以这种方式使用布拉德利-特里模型，并结合专门为此任务设计的编码器，可能是一个非常吸引人的方法。我可能在未来的某个时候尝试一下，但现在您可以随意查看我的关于 CLIP 的文章，其中包含了许多关于创建编码器的核心思想。

> [**CLIP，直观且全面解释**](https://towardsdatascience.com/clip-intuitively-and-exhaustively-explained-1d02c07dbf40)

让我们进入我们最后的主要方法，这个方法在 RouteLLM 和我们将要探讨的工业示例中都提到了。

## 使用 BERT 进行 LLM 路由

在我们真正深入探讨这种方法之前，我想简要介绍一下 BERT 风格模型是什么。

### BERT 简介

> [**BERT – 直观且全面解释**](https://towardsdatascience.com/bert-intuitively-and-exhaustively-explained-48a24ecc1c8a)

"BERT"代表来自 Transformer 的双向编码器表示。本质上，它与经典的 Transformer（如 GPT、Claude 等）非常相似，但 BERT 风格的模型设计是用来*理解*文本而不是*生成*文本。

这种优先级的变化使得 BERT 风格模型可以在不同类型的数据上进行训练，同时也允许 BERT 采用细微的建模技巧，这些技巧可以鼓励更好地理解文本。因此，BERT 风格模型在诸如分类评论是否为正面或负面，或理解某些文本是否应该跟在其他文本后面等方面取得了很大的成功。

这种知道句子 A 是否应该跟在句子 B 后面的技能，对于 BERT 风格模型来说是一个很大的概念，被称为“文本蕴涵”。

```py
am example of the type of textual entailment data BERT is trained on:

Follows | Sentences
------------------
True    | ('I am sad.', 'I ate a bagle, but I'm still hungry')
False   | ('I am sad.', 'I'm not sure if Fudruckers has bagles, though.')
...
```

我们可以基本上利用 BERT 风格模型的这种技能来做 LLM 路由。

### 使用 BERT 进行路由的基本思想

让我们快速看一下 BERT 风格模型的示意图。这是从我关于 BERT 的文章中来的[我的 BERT 文章](https://medium.com/towards-data-science/bert-intuitively-and-exhaustively-explained-48a24ecc1c8a)。

![一种可视化 BERT 风格模型的方式，来自我的 BERT 文章](img/9e2e0f2c8839e927e44881af077e5f73.png)

一种可视化 BERT 风格模型的方式，来自[我的 BERT 文章](https://medium.com/towards-data-science/bert-intuitively-and-exhaustively-explained-48a24ecc1c8a)

这里有很多事情在进行，但我们真的不需要为这篇文章深入探讨。基本上，要训练一个 BERT 风格的模型，你需要给它两个句子，比如“我很伤心”和“我吃了一个百吉饼但我仍然饿”，然后你将这些句子传递给模型的输入。你可能会偶尔遮蔽一些随机的单词，在这个例子中，单词“am”被遮蔽了，但我们不必担心这一点。

对我们来说重要的是[CLS]标记。这个标记是一个随机向量，它被传递到输入中，然后通过模型。在[CLS]标记通过模型之后，它被用来预测两个输入句子是否属于彼此。在上面的图中，它被用来预测这两个句子确实属于一起。

[CLS]标记的整个想法，以及 BERT 的整个想法，就是创造一个被迫深入理解文本并根据该文本进行分类的模型。为了让 BERT 风格模型能够说“这个句子跟在那个句子后面”，BERT 风格模型必须能够理解句子。然后我们可以使用 BERT 风格模型对文本的隐式和通用理解，并对模型进行轻微修改，使其可以应用于特定任务，在我们的案例中是 LLM 路由。

RouteLLM 和我们将要探讨的工业案例都使用了 BERT 风格模型。让我们深入了解它们：

### RouteLLM 对基于 BERT 的路由方法

RouteLLM 使用以下表达式来描述他们如何使用 BERT 风格模型：

![图片](img/de3ba228d4c106d123d3efa4108e6edb.png)

他们的基本做法是在 BERT 模型的[CLS]输出上附加了一个神经网络，并让这个神经网络预测应该路由到哪个模型。然后他们根据来自聊天机器人领域的用户偏好数据对整个模型进行微调，包括 BERT 风格模型以及这个微小的神经网络。

然后...就这些了。很有趣，模型越大，描述通常越简单。以下是 RouteLLM 作者关于它的主要观点，只有一段：

![RouteLLM 论文中关于使用 BERT 分类器的描述](img/693317fface200d823014d0293360aaa.png)

来自[RouteLLM 论文](https://arxiv.org/pdf/2406.18665)中关于使用 BERT 分类器的描述

如果你想对这个主题有更深入的了解，我有一篇关于微调的文章：

> [**LoRA – 直观且详尽地解释**](https://towardsdatascience.com/lora-intuitively-and-exhaustively-explained-e944a6bff46b)

微调是 BERT 风格模型典型训练过程中的一个基本部分，我在 BERT 文章中详细讨论了这一点：

> [**BERT – 直观且详尽地解释**](https://towardsdatascience.com/bert-intuitively-and-exhaustively-explained-48a24ecc1c8a)

基于 BERT 的 LLM 路由在工业案例中也被实现，我接下来想讨论这个。

### Unify.ai 中的 BERT 风格 LLM 路由

unify.ai 是由我的一个专业朋友运营的公司，他很好心地揭开了他们的技术是如何工作的面纱。再次强调，这篇文章没有任何赞助，我只是认为这是一个酷技术的应用。

unify.ai 有两个优点：它是一个与各种不同的 LLM 进行通信的中心 API，这很酷。

![来源](img/ce53905ce03ff50b967ba4a92a23c073.png)

[来源](https://unify.ai/)

但是，对我们来说更重要的是，它们还提供了允许你根据查询动态选择你正在与之交谈的 LLM 的路由器。

![来源](img/1ab4f950551088936d1042f52c4d6f33.png)

[来源](https://unify.ai/)

他们将 LLM 路由真正视为三个关键约束之间的给予和接受：

+   成本：一个答案需要多少成本

+   质量：你的答案将有多好

+   吞吐量：你将多快得到你的答案

并且它们本质上允许你调整这些偏好，根据你的需求在多个 LLM 之间选择一个路由器。

让我们讨论一下 Unify 如何预测质量。

### Unify.ai 中的 BERT 质量预测

在 Unify 的 LLM 路由实现中，它从一个大列表的问题开始。

![在 Unify 中训练路由器的基本输入是一个大列表的问题。你可以修改这些问题来创建一个针对特定用例的路由器。默认路由器是从 OpenHermes 数据集中的查询中训练出来的。](img/e44a9af6c1bdbb5592e35520c4b133d6.png)

在 Unify 中训练路由器的基本输入是一个大列表的问题。你可以修改这些问题来创建一个针对特定用例的路由器。默认路由器是从 [OpenHermes](https://huggingface.co/datasets/teknium/OpenHermes-2.5) 数据集中的查询中训练出来的。

这些问题中的每一个随后都会传递给一些语言模型以生成答案。

![自然地，所有这些模型可能都能完美回答所有这些问题。这只是一个例子。](img/ed41e9dbbe864f5485188e13f766e485.png)

自然地，所有这些模型可能都能完美回答所有这些问题。这只是一个例子。

一旦每个模型根据提供的问题数据集创建了答案，它们就会使用 GPT-4 来评判问题的答案是不相关、差、满意、非常好还是优秀。这些被映射到特定 LLM 答案的 0-1 分数。

![使用 LLM 作为评判员从问题到训练数据。我们的质量模型将负责根据查询确定哪些模型应该得到哪些分数。](img/b9ee33729898f79fbd1f774829e92efa.png)

使用 LLM 作为评判员从问题到训练数据。我们的质量模型将负责根据查询确定哪些模型应该得到哪些分数。

在底层，模型列表被初始化为一个向量词汇表，然后附加到查询上以形成模型的输入。给定这个模型的输入，即查询对，模型的任务是预测分数。实际上预测分数时，他们本质上只是在 CLS 标记上放置了一个密集网络。

![基于我们评估的数据训练一个 BERT 路由器。本质上，我们为可能选择的每个模型初始化一个随机向量，并将该向量附加到输入的末尾。然后通过 BERT 模型传递，我们取 [CLS] 输出，这是 BERT 风格模型中的特殊输出，形式为一个向量，并将其通过神经网络来预测质量。该模型基于 LLM 作为评判数据进行了微调，以擅长这项任务。](../Images/c21e6604aec5e30e907c472eea35eb99.png)

基于我们评估的数据训练 BERT 路由器。本质上，我们为可能选择的每个模型初始化一个随机向量，并将该向量附加到输入的末尾。然后，该向量通过 BERT 模型传递，我们取[CLS]输出，这是 BERT 风格模型中的特殊输出，形式为一个向量，并将其通过神经网络进行预测以判断质量。该模型根据 LLM 作为判断数据来微调，以擅长这项任务。

我认为将模型总结为代表性向量的这种方法特别有趣，因为它允许 BERT 模型比较不同的 LLM，以及它们在相同类型的问题上的性能差异，在整个训练过程中。从理论上讲，这可能导致对特定 LLM 及其相互差异的理解。

除了构建用于质量预测的 BERT 风格模型外，Unify 还记录了在多种云服务上托管的各种模型的每条令牌成本和每条令牌时间指标。

![Unify 实时跟踪多种在多种提供商端点上托管的 LLM 的各种实时指标，使 Unify 能够将查询路由到特定的模型，以及可能托管模型的特定端点。图片由 Unify 团队提供。](img/75d6a5801bd403fee56c575fa5a7d50e.png)

Unify 实时跟踪多种在多种提供商端点上托管的 LLM 的各种实时指标，使 Unify 能够将查询路由到特定的模型，以及可能托管模型的特定端点。图片由 Unify 团队提供。

与每个端点的每条令牌的成本率配对，Unify 在基于查询进行路由决策时，最大化以下奖励函数：

![图片](img/208e77b042d4922f7bf319c871edd7e2.png)

其中：

+   **质量**：BERT 风格模型对给定查询和模型的预测质量

+   **ITL**：令牌间延迟，模型平均生成每个令牌所需的时间

+   **TTFT**：首次生成令牌的时间，即第一个令牌生成所需的时间。在需要即时响应的特定用例中，如聊天应用，这可能是一个有用的指标

+   **成本**：模型生成一个令牌的成本

当有新的查询到来时，Unify 路由器会考虑每个 LLM 的预测质量，以及关于成本和可用性的实时指标，以便在模型和端点之间做出路由决策。

## 结论

在本文中，我们介绍了四种 LLM 路由方法，它们的目标都是相同的：通过最优地选择正确的语言模型来发送给定的查询，试图使 LLM 驱动的系统变得更好。

+   第一种方法采用了一种基于核密度估计的 LLM 级联，以让我们了解基于真实数据的自我评估可能有多准确。

+   第二种方法使用了文本编码器，试图根据查询与已知基于人类偏好数据的查询数据集的相似性进行路由。最终的路由决策是基于布拉德利-特里模型的概率输出预测的，该模型针对用户查询与所有数据的相似性进行了优化。

+   第三种方法使用了与第二种方法相同的数据，但使用了一种 BERT 风格的模型来根据查询对是否使用大模型或小模型进行分类

+   第四种方法也使用了一种 BERT 风格的模型，但具有稍微复杂一些的输入结构，使其能够路由到特定的 LLM。它还考虑了实时指标，允许从业者平衡性能、成本和速度。

## 加入直观且详尽的解释

在 IAEE 你可以找到：

+   长篇内容，例如你刚刚阅读的文章

+   基于我的数据科学家、工程总监和企业家经验的思想碎片

+   一个专注于学习人工智能的 Discord 社区

+   定期讲座和办公时间

![加入 IAEE](img/798fca3775b863e99a5e0b3799221d00.png)

[加入 IAEE](https://iaee.substack.com/)
