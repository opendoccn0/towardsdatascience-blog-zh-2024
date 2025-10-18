# 编写更干净、一致的代码：ChatGPT 和自动格式化工具能帮忙吗？

> 原文：[`towardsdatascience.com/write-cleaner-consistent-code-can-chatgpt-and-autoformatters-help-6e3250deb18f`](https://towardsdatascience.com/write-cleaner-consistent-code-can-chatgpt-and-autoformatters-help-6e3250deb18f)

### 数据科学自动化

![DALLE 由作者生成的照片](img/0f07d0fbe41debaa45a2efba839d6361.png)

DALLE 由作者生成的照片

当您重新审视旧代码时，只会发生两件事：要么您因为充满遗憾的尴尬表情而皱眉，要么您对自己整洁、易读且维护良好的代码默默点头表示赞赏和自我表扬。

在本文中，我们将努力实现第二种情况。

使用本文中的自动格式化工具和技巧将使您节省在手动格式化和后期解析结构不佳的代码上的不必要时间和精力。

我们将讨论：

+   一个允许您精炼 Python 代码并遵循最佳编码实践的提示

+   Python 代码格式化库如**`black`**和**`autopep`**

+   将 ChatGPT 作为提高编码实践的资源，而不仅仅是自动化工具

## *提示：最佳实践代码重构*

以下提示允许我快速优化草率编写的代码，并突出与最佳实践相关的改进机会。我将强调提示的具体部分，并阐述其重要性以及根据您的偏好进行的调整。

```py
Please refactor the following Python code to adhere to best coding practices,
including proper naming conventions, indentation, comments, and comprehensive
type hinting. Ensure that the code is clean and maintainable. 
```

插入代码

```py
 Before proceeding with the refactoring, please feel free to ask any necessary
follow-up questions to ensure that you have a clear understanding of the 
code's purpose and functionality. Don't give suggestions before I respond 
to any questions.

Once you've reviewed the code and obtained any needed clarifications, please 
provide suggestions and improvements based on the code itself. Tailor the 
coding practices and recommendations to the code's specific context, and 
share any additional recommendations for writing high-quality Python code. 
Format any docstring comment to include 'Input' and 'Output'.
Present the final refactored code based on your suggestions and explanations.
```

### “请随时提出任何后续问题。”

这鼓励了对代码目的的更深入理解。有时，ChatGPT 可能会描述‘*如何*’，但不会描述‘*为什么*’。通过提问，您确保代码重构过程考虑了潜在的原因。

如果您想节省时间，您可以选择跳过此步骤，然而，我相信在注释中包含“为什么”是您未来可能会感到尴尬或得到赞赏的区别因素。通常，我们会回顾代码注释，而细微的上下文正是我们得以拯救的关键。

### “根据代码本身提供建议。”

这强调，建议应根据代码的具体需求量身定制，确保建议针对弱点而不是为了提高时间效率而进行的全面分析。然而，如果您的目标是获取全面的分析，那么您可以修改提示以使用标准化的最佳编码实践列表，并为每个类别提供评分。

### “格式化文档字符串注释时，请包括‘输入’和‘输出’。”

这只是个人偏好，在文档字符串中使用“输入”和“输出”。然而，一些开发者更喜欢使用“参数”和“返回”。

### “包括类型提示”

类型提示对于提高代码可读性和防止类型相关错误至关重要。通过使用类型提示指定数据类型，开发人员和工具可以在开发早期就捕捉到潜在问题。

### 一个特征重要性示例

我们将在重构提示中插入下面的代码示例。

```py
def permutation_importance(model, X, y, scoring=accuracy_score):
    base_score = scoring(model, X, y) 
    importances = np.zeros(X.shape[1])

    for i in range(X.shape[1]):
        shuffled_X = X.copy()
        shuffled_X[:, i] = np.random.permutation(shuffled_X[:, i])  
        score = scoring(model, shuffled_X, y)
        importances[i] = base_score - score  # Decrease in performance

    return importances 
```

值得注意的是，GPT 3.5 可能不会在继续之前始终等待后续问题的回答。然而，GPT 4 会始终等待回复，并且经常会主动提出可能的代码功能改进建议。例如，它下面建议添加错误处理。

![作者照片。ChatGPT 截图。](img/4d44064fc62c85c2f31fc749bab500fd.png)

作者照片。ChatGPT 截图。

我很高兴同意添加额外的错误处理层。

![作者照片。ChatGPT 截图。](img/c6db2e41f22b0560823ad2ba6c0430dd.png)

作者照片。ChatGPT 截图。

提供的重构代码：

```py
def calculate_permutation_importance(
    model: Any, 
    features: np.ndarray, 
    target: np.ndarray, 
    scoring: Callable[[Any, np.ndarray, np.ndarray], float]
    ) -> np.ndarray:
    """
    This function computes the permutation importance of each feature 
    in the dataset by measuring how the scoring metric changes when the
    values of the feature are randomly shuffled.

    Input:
        model: A machine learning model for which the importance is calculated.
        features: A numpy array representing the feature data.
        target: A numpy array representing the target data.
        scoring: A function that calculates the scoring metric.

    Output:
        A numpy array of importances for each feature.

    Raises:
        ValueError: If the shapes of features and target do not align.
    """

    # Ensure that the number of samples in features and target are the same
    if features.shape[0] != target.shape[0]:
        raise ValueError("Features and target must have the same number of samples.")

    # Calculate the base score of the model using the original dataset
    base_score = scoring(model, features, target)

    # Initialize an array to store the importances of each feature
    importances = np.zeros(features.shape[1])

    # Iterate over each feature
    for i in range(features.shape[1]):
        # Copy the feature dataset to avoid modifying the original data
        shuffled_features = features.copy()

        # Shuffle the values of the current feature
        shuffled_features[:, i] = np.random.permutation(shuffled_features[:, i])

        # Calculate the score after shuffling the current feature
        shuffled_score = scoring(model, shuffled_features, target)

        # The importance is the reduction in the model's score
        importances[i] = base_score - shuffled_score

    return importances
```

![作者照片。ChatGPT 截图。](img/1424dd94879917aa072c21c20b3ccd3b.png)

作者照片。ChatGPT 截图。

如我们所见，如果受众熟悉机器学习的惯例，我们的原始代码片段可能更加简洁且足够。然而，对于长期代码维护和大型团队来说，这个清理后的版本更可取，因为它遵循最佳实践，如类型提示、错误处理和描述性变量名。因此，它更健壮、可读性和可维护性更强，使其成为大多数协作软件开发场景的首选选择。

![DALLE 生成的作者照片](img/38edf5bcc7caecbe3b8bec0b44820520.png)

DALLE 生成的作者照片

## *使用`black`和`autopep8`自动化格式化*

也有一些优秀的工具可以自动化代码格式化，并确保代码库中的一致性风格。以下是一个关于使用两个流行的 Python 库`black`和`autopep8`进行自动化代码格式化的简要教程。

### black

`black`是一个代码格式化工具，它自动将您的 Python 代码格式化为遵循 PEP 8 风格指南。要使用`black`，请按照以下步骤操作：

**使用 pip 安装`black`：**

```py
pip install blacK
```

**接下来，导航到您的 Python 项目目录。**

+   要格式化单个文件，请在终端中运行`black yourfile.py`。

+   要格式化文件夹中的文件：在终端中运行`black folder_name/`。

+   检查当前文件夹中可以格式化的文件：`black --check .`

+   检查文件可以更改的内容：`black --check --diff file_name.py`

### 示例

我首先会使用`black --check --diff permutation_importance.py`检查将要修改的内容。

![作者照片。](img/9f9677fc9dcbcb9816cc28a85f7701fc.png)

作者照片。

接下来，我将使用`black permutation_importance.py`修改文件。

![作者照片。](img/e31e278efeb0ecc31ef0a67c8934b2cc.png)

作者照片。

下面是使用`black`格式化前后的代码。

![](img/8a707e0159af459d7e9de1d7068d0727.png)![作者照片。使用 black 格式化前后的代码](img/6f2c89b06f10a7509d6b7db690b10cf0.png)

作者照片。使用 black 格式化前后的代码

### `autopep8`

`autopep8`是另一个工具，它根据 PEP 8 风格指南自动格式化 Python 代码。

**使用 pip 安装`autopep8`：**

```py
pip install autopep8
```

**接下来，导航到你的 Python 项目目录。**

+   要格式化单个文件，运行`autopep8 your_file.py --in-place`

+   检查文件可以进行的更改：`autopep8 --diff file_name.py`

我将运行`autopep8 --diff permutation_importance.py`以查看它是否会捕获其他格式化问题。

![](img/67edd23c7c8394b6d891b99c5f4857de.png)

在这里，我们可以看到，即使在用 Black 格式化之后，autopep8 仍然在代码中发现了某些细微的格式化问题，包括：

+   修复`raise ValueError`语句的缩进

+   为注释添加换行和适当的缩进

+   正确地包装和缩进长行以提高可读性

### Black 和 autopep8 之间的差异

许多人指出，Black 采用了一种严格、高度结构化的格式化方法，这导致代码结构发生了显著的修改，而 autopep8 则将代码与 PEP 8 标准对齐，同时保留了原始格式。与更灵活和可定制的 autopep8 相比，Black 在配置方面不太灵活，更注重一致性。

我的建议是利用这两个工具。如图所示，autopep8 可以在使用 Black 格式化后检测并纠正格式差异。在使用 Black 之后使用 autopep8 确保符合 Black 的严格风格和更广泛的 PEP 8 规范。

对于更多定制选项，开发者可以探索像`yapf`这样的替代方案，它在类格式化方面表现出色，或者`isort`，它能够无缝处理导入组织。

![DALLE 由作者生成的照片](img/cff16338b7a352fa6584a4cea524f9a1.png)

DALLE 由作者生成的照片

### 结论

使用 ChatGPT 简化代码格式化实践是提高编码技能和增强长期代码维护的有效方法。当你将这种策略与自动化库结合起来时，你将建立一个高效的流程，从而提高代码库的持续健康。此外，你可以调整这里的提示，使其成为一个更好的学习工具，用于理解最佳实践；持续学习是软件开发的核心，我们有了这个新的独特机会，在改进代码时获取即时反馈。

因此，下次你回顾旧代码时，希望它能带着欣赏的氛围，并且希望未来的你会感谢你对于编写整洁代码的承诺。
