# 最有价值的 LLM 开发技能易于学习，但实践起来却很昂贵。

> 原文：[`towardsdatascience.com/llm-evaluation-techniques-and-costs-3147840afc53`](https://towardsdatascience.com/llm-evaluation-techniques-and-costs-3147840afc53)

# LLM 评估技能易于掌握（但实践起来却很昂贵）。

![由作者使用 Flux1.1 Pro 创建的图像](img/bbee747af1c2cb71499b583e5f50c198.png)

由作者使用 Flux1.1 Pro 创建的图像。

你可以通过两种方式建造堡垒：一种是一块砖一块砖地堆叠，另一种是画出你即将建造的堡垒的草图并制定执行计划；然后，不断评估它是否符合你的计划。

我们都知道第二个方法是唯一可能建造堡垒的方式。

有时候，我可能是自己建议的最差执行者。我指的是直接跳进笔记本去构建 LLM 应用程序。这是我们可能做的最糟糕的事情，会毁掉我们的项目。

在我们开始任何事情之前，我们需要一个机制来告诉我们我们是否在正确的方向上前进——也就是说，我们尝试的最后一件事比之前更好（或者相反。）

在软件工程中，这被称为测试驱动开发。对于机器学习，这被称为评估。

> 开发 LLM 应用程序的第一步和最有价值的技能是定义你将如何评估你的项目。

评估 LLM 应用程序与软件测试大不相同。我并不贬低软件测试的挑战，但评估 LLM 并不像测试那样直接。

LLM 的说话方式非常像我们的自然语言。而且有无数种方式可以说同样的话。只需打开你作为成员的任意一个 WhatsApp 群组，看看人们是如何说“早上好”的。同样，LLM 可以用许多不同的措辞给出正确的答案。

然而，评估编程结果通常寻找一对一的匹配。一个加法函数应该总是返回三个，如果输入是 2 和 1。

幸运的是，LLM 社区已经找到了评估这种模糊回答的方法。通常，这涉及到另一个充当评估者的 LLM。但这并不是验证你的模型唯一的方式。

LLM 辅助评估在开发过程中更快、更有帮助，因为我们可以反复运行它。但每次 LLM 调用都伴随着代价。尽管在提供商的定价页面上价格看起来微不足道，但它们很快就会累积起来。

这篇文章讨论的是 LLM 辅助评估技术——特别是针对 RAG。然而，我们也会讨论降低评估成本的方法。最后，我们还将讨论不涉及 LLM 的评估技术。

## 为了评估，你需要一个数据集。

让我们不要过度复杂化评估。你如何判断一个人是否正确回答了你的问题？

你可能已经有一份包含正确答案的问题列表——无论是写在纸上还是记在心中。然后你会从这个集合中提问，并决定这个人的答案是否正确。

软件测试与这种方法并不遥远——LLM 的评估技术也是如此。

因此，我们需要一个数据集，一个输入列表，提示，问题，或者你想要称之为什么的东西，以及预期输出。然后我们可以计算生成的与预期输出匹配的输出，以获得 LLM 性能的可测量值。

做这件事是评估的基础。但 LLM 可以出于许多不同的原因对我们撒谎。我们稍后再谈。但首先，我们需要准备数据集。

这些是您的最终用户更有可能输入的前 n 个提示。根据您的用例，这个数字可以是 10s，100s，1000s，甚至更多。此外，这也是 ML 工程师和领域专家会一起工作的任务。

以下函数用于评估 LLM 输出是否正确，与输入和预期输出进行对比。

```py
# pip install openai
# Set OPENAI_API_KEY environment variable

import os
from openai import OpenAI

# Assuming 'openai.api_key' is set elsewhere in the code
client = OpenAI(
    # This is the default and can be omitted
    api_key=os.environ.get("OPENAI_API_KEY"),
)

def evaluate_correctness(input, expected_output, actual_output):
    prompt = f"""
    Input: {input}
    Expected Output: {expected_output}
    Actual Output: {actual_output}

    Based on the above information, evaluate the correctness of the Actual Output compared to the Expected Output. 
    Provide a score from 0 to 1, where 0 is completely incorrect and 1 is perfectly correct.
    Only return the numerical score.
    """

    response = client.chat.completions.create(
        model="gpt-4",
        messages=[
            {
                "role": "system",
                "content": "You are an AI assistant tasked with evaluating the correctness of outputs.",
            },
            {"role": "user", "content": prompt},
        ],
        temperature=0,
    )

    return float(response.choices[0].message.content.strip())

if __name__ == "__main__":
    dummy_input = "What is the capital of France?"
    dummy_expected_output = "Paris"
    dummy_actual_output = "Paris corner"

    dummy_score = evaluate_correctness(
        dummy_input, dummy_expected_output, dummy_actual_output
    )
    print(f"Correctness Score: {dummy_score:.2f}")

>> Correctness Score: 0.50
```

## 使用框架进行评估

在上一节中，我们使用另一个 LLM 对 LLM 的输出与预期输出进行了评估。然而，自己编写所有这些代码绝对不是你想要做的事情。为什么我们要重新发明轮子，当有更多进化、复杂的解决方案可用时？

在本节中，我将使用一个名为[Deepeval](https://docs.confident-ai.com/)的库来评估 LLM 的响应。但 Deepeval 并不是唯一能做这件事的库。[MLFlow LLM Evaluate](https://mlflow.org/docs/latest/llms/llm-evaluate/index.html)、[RAGAs](https://docs.ragas.io/en/stable/)和其他框架被广泛用于 LLM 评估。我选择 Deepeval 是因为这是我最熟悉的。

使用框架评估 LLM 的一个好处是它们提供了许多不同的评估指标。Deepeval 提供了 14+个评估指标。此外，如果需要，你可以创建自定义的评估函数。

我们将在下一节中更多地讨论评估指标。

这些框架的另一个好处是它们可以为你生成评估数据集。例如，以下脚本将使用 Deepeval 并从 PDF 中生成多达 100 个问答对。

```py
from deepeval.dataset import EvaluationDataset

dataset = EvaluationDataset()
dataset.generate_goldens_from_docs(
    document_paths=['path/to/doc.pdf'],
    max_goldens_per_document=10
)
```

这些框架生成的数据集并不完美。但它们是一个良好的开始。你可以将其带给主题专家，丰富你的实际评估数据集。

这里是一个使用 deepeval 评估数据集中测试案例的基本示例。

```py
from deepeval import assert_test
from deepeval.test_case import LLMTestCase
from deepeval.metrics import AnswerRelevancyMetric

# Initialize the relevancy metric with a threshold value
relevancy_metric = AnswerRelevancyMetric(threshold=0.5)

# Define the test case with input, the LLM's response, and relevant context
test_case = LLMTestCase(
    input="What options do I have if I'm unhappy with my order?",
    actual_output="You can return it within 30 days for a full refund.",
    retrieval_context=["Our policy allows returns within 30 days for a full refund."]
)

# Directly evaluate the test case using the specified metric
assert_test(test_case, [relevancy_metric])
```

这里的代码创建了一个名为 LLMTestCase 的对象。这个对象具有测试所需的所有属性。不同的评估指标可能需要不同的属性，但大多数至少需要输入。

下一节将更多地讨论评估指标。

现在我们有了可以工作的框架和用于测试的评估数据集，让我们看看我们如何运行不同

> [**我微调了 Tiny Llama 3.2 1B 以替代 GPT-4o**](https://towardsdatascience.com/i-fine-tuned-the-tiny-llama-3-2-1b-to-replace-gpt-4o-7ce1e5619f3d)

## 评估指标和 RAGs

到目前为止，本文只讨论了 LLM 生成内容的正确性。换句话说，答案是直接与输入和预期输出进行比较，并评估是否适当。

这通常是一个必备的指标。然而，还有其他一些更关键的指标，你需要在整个项目中跟踪。

让我们思考一个 RAG 应用。为了响应用户的提示，我们查询数据存储以获取相关信息，并使用它来生成一个更合适的答案。

如你所猜，一个 RAG 系统可能会以多种方式产生错误的答案。本文不会讨论如何构建一个 RAG 系统。如果你对此感兴趣，可以查看我之前的一些帖子。这里的重点将仅限于评估 RAG 的输出。

在评估 RAG 系统时，有四个非常流行的指标：答案相关性、上下文预置、上下文回忆和忠实度指标。

### 答案相关性

如果有人问你第一个登上月球的人是谁，而你回答说哥伦布是第一个发现美洲的人，你的回答是完全不相关的。

这是我们通过答案相关性来测试的。

我们使用一个 LLM 来测试 AI 生成的文本是否至少与提示相关。

以下代码使用 Deepeval 检查答案的相关性。

```py
from deepeval import evaluate
from deepeval.metrics import AnswerRelevancyMetric
from deepeval.test_case import LLMTestCase

# Define your LLM output and test case
output = "Our working hours are Monday to Friday, 9 AM to 6 PM."
test_case = LLMTestCase(
    input="What are your business hours?", 
    actual_output=output
)

# Initialize the relevancy metric
metric = AnswerRelevancyMetric(threshold=0.7)

# Measure and print the score
metric.measure(test_case)
print(f"Score: {metric.score}, Reason: {metric.reason}")
```

如果得分达到设定的 0.7 阈值，上述代码就通过了测试。我们询问工作时间，答案也是关于工作时间的。因此，它得分很高，通过了测试。

注意，我们不知道这个答案是否正确。这可能是一家只在下午 6 点之后开门的夜店。然而，这是一个完全不同的衡量标准。

### 上下文预置

上下文预置是评估你的检索系统是否将相关文档排名高于其他文档的关键指标。

假设你问某人阿波罗 11 号任务期间美国总统是谁。那个人会说，“奥巴马在本·拉登被消灭时是总统，约翰·肯尼迪在阿姆斯特朗登上月球时是总统。”

这个人有答案，但首先提出一个不相关的答案。这降低了上下文预置的分数。

这是如何使用 Deepeval 来做的。

```py
from deepeval import evaluate
from deepeval.metrics import ContextualPrecisionMetric
from deepeval.test_case import LLMTestCase

# New LLM output and expected response
generated_output = "Our phone support is available 24/7 for premium users."
expected_response = "Premium users have 24/7 access to phone support."

# Contextual information retrieved from RAG pipeline
retrieved_context = [
    "General users don't have phone support", 
    "Premium members can reach our phone support team at any time, day or night.",
    "General users can get email support"
]

# Set up the metric and test case
metric = ContextualPrecisionMetric(threshold=0.8)
test_case = LLMTestCase(
    input="What support options do premium users have?",
    actual_output=generated_output,
    expected_output=expected_response,
    retrieval_context=retrieved_context
)

# Measure and display results
metric.measure(test_case)
print(f"Score: {metric.score}, Reason: {metric.reason}")

>> Score: 0.5, Reason: The score is 0.50 because the first and third nodes in the retrieval context, providing information about 'general users' support options', are ranked higher than they should be, as they do not provide specific information about premium user support. However, the score is not zero because the second node, stating 'Premium members can reach our phone support team at any time, day or night', which is highly relevant, is correctly identified and ranked.
```

如预期的那样，由于排名错误，测试没有达到 0.8 的阈值。然而，它确实在检索到的上下文中包含了正确答案。

### 上下文回忆

上下文回忆衡量检索到的上下文是否足够回答问题。

让我们以我们之前用来讨论上下文预置的例子为例。检索到的上下文中的第二份文档提供了足够的信息来回答用户的问题。因此，它应该在这个指标上得分很高。

这是 Deepeval 中它是如何工作的。

```py
from deepeval import evaluate
from deepeval.metrics import ContextualRecallMetric
from deepeval.test_case import LLMTestCase

# New LLM output and expected response
generated_output = "Premium users get access to 24/7 phone support."
expected_response = "Premium users have 24/7 access to phone support."

# Contextual information retrieved from RAG pipeline
retrieved_context = [
    "General users do not have access to phone support.",
    "Premium members can reach our phone support team at any time, day or night.",
    "General users can only get email support."
]

# Set up the recall metric and test case
metric = ContextualRecallMetric(threshold=0.8)
test_case = LLMTestCase(
    input="What support options do premium users have?",
    actual_output=generated_output,
    expected_output=expected_response,
    retrieval_context=retrieved_context
)

# Measure and display results
metric.measure(test_case)
print(f"Recall Score: {metric.score}, Reason: {metric.reason}")

>> Recall Score: 1.0, Reason: The score is 1.00 because the expected output perfectly matches the information contained in the 2nd node in the retrieval context.
```

### 忠实度指标

帮助我们评估 RAG 系统的另一个关键指标是忠实度指标。这个指标纯粹评估了最终的 LLM 在提供上下文的情况下产生输出的能力。

换句话说，答案的相关性是对检索系统的一个整体检查，包括上下文精确度和召回率测试，而忠实度指标测试的是为用户生成输出的 LLM。

如果检索到的上下文与输出（反之亦然）之间没有矛盾，你会得到一个高分。

这是使用 Deepeval 实现它的方法：

```py
from deepeval import evaluate
from deepeval.metrics import FaithfulnessMetric
from deepeval.test_case import LLMTestCase

# New LLM output and corresponding context
actual_output = "Basic plan users can upgrade anytime to the premium plan for additional features."

# Contextual information retrieved from RAG pipeline
retrieved_context = [
    "Users on the Basic plan have the option to upgrade to Premium at any time to gain access to advanced features.",
    "The Premium plan includes additional benefits like 24/7 support and extended storage capacity."
]

# Set up the faithfulness metric and test case
metric = FaithfulnessMetric(threshold=0.75)
test_case = LLMTestCase(
    input="Can Basic plan users upgrade to Premium anytime?",
    actual_output=actual_output,
    retrieval_context=retrieved_context
)

# Measure and display results
metric.measure(test_case)
print(f"Faithfulness Score: {metric.score}, Reason: {metric.reason}")
```

正如我所说，这些并不是你在 LLM 开发中唯一会使用的指标。例如，Deepeval 提供了用于幻觉检查、偏见和毒性的开箱即用的指标。然而，这些是用于评估 LLM 和 RAG 系统的流行指标。

### RAGAS

这四个测试的组合版本被称为 RAGAS。RAGAS 是我们迄今为止讨论的四个测试的平均值。这是一个可以与不同 RAG 系统进行比较的单一数字。

在 Deepeval 中，你可以使用单个指标来实现它，而不是手动调用所有四个并手动平均它们。

```py
from deepeval import evaluate
from deepeval.metrics.ragas import RagasMetric
from deepeval.test_case import LLMTestCase

# LLM-generated response, expected response, and retrieved context used to compare model accuracy for a query about product warranty.
llm_response = "The device includes a one-year warranty with free repairs."
target_response = "This product comes with a 12-month warranty and no-cost repairs."
retrieval_context = [
  "All electronic products are backed by a 12-month warranty, including free repair services."
]

# Initialize the Ragas metric with a specific threshold and model configuration
metric = RagasMetric(threshold=0.6)

# Create a test case for the given input and output comparison
test_case = LLMTestCase(
    input="Does this product come with a warranty?",
    actual_output=llm_response,
    expected_output=target_response,
    retrieval_context=retrieval_context
)

# Calculate the metric score for this specific test case
score = metric.measure(test_case)
print(f"Metric Score: {score}")

>> Metric Score: 0.9768281253135719
```

虽然 RAGAS 指标分数在比较模型和系统方面很有益，但你不应仅依赖于它。个别指标会告诉你可以在哪里进行改进。你不会从 RAGAS 中得到这些信息。

## 评估成本

我最近对一个小的 50 个问答评估数据集进行了 RAGAS 评估。我使用了 Deepeval 的默认设置，该设置调用 OpenAI 的 GPT-4o 模型进行评估。让我们看看仪表板来研究成本。

![](img/5bdd134d48590ae6f3aaa7cad91eca22.png)

你可能会认为 1.13 美元对于一个评估来说并不重要。但评估是你非常频繁运行的事情。如果你切换十个模型，你将运行十次评估。但你在整个项目中会进行数百次的改进——一切都应该被评估。

这是因为 RAGAS 触发的不只是一个，而是许多 LLM 调用。以供参考，我的 50 个测试案例数据集触发了 290 个 LLM 调用，并生成了总共 425,086 个令牌。

![](img/a3455d74205b430801d443d3a6434a30.png)

如果你拥有更多上下文并且生成的输出更长，你将体验到更高的成本。

此外，成本仅针对 50 对问答。在实际项目中，这通常是一个相当大的数字。而且，随着越来越多的用户反馈，你的评估数据集也会开始增长。

现在，这是一个大多数小型公司都无法承担的成本，即使是大型公司也不应该毫无理由地浪费它。

幸运的是，有方法可以将其降低到更小的数额。以下是我降低评估成本的两个技巧。

### 1 切换模型。

Deepeval 默认使用 GPT-4o 进行评估。这是他们最昂贵的模型，直到 o1-preview 发布。

最简单的节省成本的方法是将模型更改为 GPT-3.5-turbo 或 GPT-4o-mini。例如，GPT-4o-mini 的成本仅为每 1M 输入令牌 0.15 美元，而 GPT-4o 的相同成本为 2.5 美元。

在 Deepeval 中，你可以在指标级别指定要使用哪个模型。以下是我们如何为刚刚使用的 RAGAS 指标指定它的方法。

```py
ragas = RagasMetric(threshold=0.7, model='gpt-4o-mini')

# ragas = RagasMetric(threshold=0.7, model='gpt-3.5-turbo')
```

然而，这里有一个注意事项。

评估模型需要具备出色的推理能力。虽然 GPT-4o 模型在推理方面表现优越，但 mini 版本在大多数情况下也不会让你失望。

### 2 切换模型提供商

我同意 Open AI 是最受欢迎的 LLM API 提供商。

但它们并不是唯一的选择。你可以切换到不同的低成本模型提供商，如 Together.ai 或 Openrouter。

选择不同的模型提供商的好处是探索许多开源的 LLMs。你可以尝试 Llama 3.1 8B，其成本大约是 GPT-4o-mini 的三分之一。然而，这个模型在推理方面表现良好，可能是你评估过程的良好候选者。

在选择提供商时，考虑你的评估框架是否支持它。Deepeval 不直接支持 Together AI 等提供商，但它支持本地运行的模型。如果它们提供与 Open AI 兼容的 API，我们可以使用这个特性来配置不同的提供商——Together AI 和 Openrouter 都这样做。

```py
deepeval set-local-model --model-name=<model_name> 
    --base-url="http://localhost:11434/v1/" 
    --api-key="TOGETHER_AI_API KEY"
```

上述示例展示了如何为 TogetherAI 配置 deepeval。你所需要的只是一个与 OpenAI 兼容的 API 和一个密钥。如果你使用 Openrouter，情况也是一样的。

### 3 自托管模型

我最后建议你的是自己托管你的模型。

这之所以是最后一个建议，是有原因的。

人们声称本地托管模型更便宜。但事实并非如此。这是一个未来文章的主题。

> [**如果你自托管 LLMs，你的服务器能承受多少压力？**](https://towardsdatascience.com/load-testing-self-hosted-llms-29ca8a4cf43a)

此外，设置本地 LLM 需要强大的 GPU，或者你可能不得不在线租用一台。这会带来你不想处理的技术开销。

然而，如果你已经运行了一个本地模型，你不妨用它来进行评估。使用 Deepeval 的设置与上一节中我们所做的是相似的。

## 在不涉及另一个 LLM 的情况下评估 LLMs。

评估由 LLM 驱动的应用具有挑战性，因为输出有时会有所不同。但即使没有 LLM 评估器，你也可以评估它们。

最受欢迎的评估技术将是**人机交互**。虽然这种方法不适合开发中的应用，但它通常是已经运行或处于用户验收测试阶段的应用的最佳选择。

如果你使用过像 ChatGPT 这样的聊天机器人，你会在每个响应的末尾看到一个微小的反馈部分。你可以点赞或踩，这将作为输入用于改进后续版本的模型。

这种技术之所以最好，有两个原因：它免费且最准确。

另一种无 LLM 评估技术是使用**相似度分数**。当然，你需要一个嵌入模型来做这件事。然而，与文本生成模型相比，嵌入模型的成本要低得多。此外，你可以在一台相当不错的电脑上运行一个像[E5](https://huggingface.co/intfloat/e5-base-v2)这样的 decent 模型。

这里有一个小片段，用于检查预期输出和实际输出之间的相似性。我们使用[OpenAI 嵌入](https://platform.openai.com/docs/guides/embeddings)。

```py
import openai
import numpy as np

def get_embedding(text, model="text-embedding-ada-002"):
    response = openai.Embedding.create(
        input=text,
        model=model
    )
    return response['data'][0]['embedding']

def cosine_similarity(vec1, vec2):
    return np.dot(vec1, vec2) / (np.linalg.norm(vec1) * np.linalg.norm(vec2))

expected_output = "The data processing pipeline completed successfully without any errors."
actual_output = "The data processing pipeline finished successfully with no errors."

embedding_expected = get_embedding(expected_output)
embedding_actual = get_embedding(actual_output)

similarity_score = cosine_similarity(embedding_expected, embedding_actual)

print(f"Similarity between expected and actual outputs: {similarity_score:.4f}")
```

这样的分数容易计算且成本较低，这有助于自动化 LLM 应用优化的优化。

## 最后的想法

不仅适用于 LLM 应用，不仅适用于软件开发项目，任何项目都需要以系统化、可重复的方式进行评估。对我来说，这是最有价值的技能。

稍微有点棘手的是，评估 LLM 应用会比预期的复杂得多，并且会有可预测的结果。我们必须依赖另一个 LLM 来完成大规模自动评估——一个具有出色推理能力的 LLM。

幸运的是，有了 RAGAS 和 Deepeval 这样的工具，我们不必反复编码我们的系统。我们可以使用数十个指标快速评估它们。

在这篇文章中，我们讨论了我们需要评估的关键指标，特别是 RAG 系统，如何控制成本，以及评估我们项目的非 LLM 技术。

* * *

*感谢阅读，朋友！除了**[Medium](https://thuwarakesh.medium.com/)**，*我还在**[LinkedIn](https://www.linkedin.com/in/thuwarakesh/)**和**[X,](https://twitter.com/Thuwarakesh)**上！*
