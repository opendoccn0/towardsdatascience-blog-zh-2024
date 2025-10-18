# Kaggle 简介及在“泰坦尼克号”竞赛中取得前 7%的成绩

> 原文：[`towardsdatascience.com/introduction-to-kaggle-and-scoring-top-7-in-the-titanic-competition-7a29ce9c24ae`](https://towardsdatascience.com/introduction-to-kaggle-and-scoring-top-7-in-the-titanic-competition-7a29ce9c24ae)

[Kaggle](https://www.kaggle.com/)是一个有趣的平台，举办各种数据科学和机器学习竞赛——涵盖如[体育](https://www.kaggle.com/competitions/nfl-big-data-bowl-2024)、[能源](https://www.kaggle.com/competitions/predict-energy-behavior-of-prosumers)或[自动驾驶](https://www.kaggle.com/competitions/lyft-motion-prediction-autonomous-vehicles)等主题。

在本文中，我们将介绍 Kaggle，并解决入门级的["泰坦尼克号"挑战](https://www.kaggle.com/competitions/titanic)。我们将解释如何处理和解决这样的挑战，并通过"泰坦尼克号"的 7%顶尖解决方案进行演示。

![Derek Oyen 在 Unsplash 上的照片](img/12a2c7894f872ba7085cf9a7c76088b7.png)

图片由[Derek Oyen](https://unsplash.com/@goosegrease?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/glacier-during-daytime-4ReskwNsh68?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)提供

您可以在[Github](https://github.com/hermanmichaels/titanic)上找到完整的代码，并在阅读本文的同时跟随操作，以及重现我的精确分数。在这篇文章中，我们遵循了我认为的[Python 最佳实践](https://towardsdatascience.com/best-practices-for-python-development-bf74c2880f87)，并使用了一些有用的工具，例如[mypy](https://towardsdatascience.com/introduction-to-mypy-3d32fc96db75)和[poetry](https://towardsdatascience.com/dependency-management-with-poetry-f1d598591161)。话虽如此，让我们直接进入正题。

## Kaggle

[Kaggle](https://www.kaggle.com/)提供了一个广泛的数据科学/机器学习竞赛平台，请参阅简介中的示例。这是一个测试和提升您数据科学/机器学习知识并学习如何动手解决问题的绝佳方式。此外，您甚至可以赢得现金奖励！然而，Kaggle 聚集了一些最优秀的数据科学家和机器学习专家——而且奖金只授予少数顶尖解决方案（在数百或数千个解决方案中）——因此在这里获胜非常困难且罕见，不应成为您开始时的主要动机。

每一场（大多数？）比赛都伴随着一个故事——一个目的——以及一个数据集。你的任务是理解这些数据，并解决所需的问题。如果你想的话，你可以将你的解决方案提交到平台，并在公共排行榜上获得排名——也就是说，你的解决方案是在一个保留的测试集上排名。然而，为了避免作弊或通过简单地提交垃圾邮件来优化，一旦比赛时间（通常几周到几个月）结束，所有参赛者/团队都将与一个私有测试集进行排名——以决定最终的胜者。

在以下内容中，我们将展示如何理解数据，创建模型，并按照入门级[泰坦尼克号比赛](https://www.kaggle.com/competitions/titanic)的步骤提交到 Kaggle。

## 泰坦尼克号——从灾难中学习机器学习

很可能你已经知道关于邮轮[泰坦尼克号](https://en.wikipedia.org/wiki/Titanic)及其臭名昭著的沉没的故事：很久以前，虽然遗憾的是一场悲剧，造成了大量人员伤亡。

Kaggle 提供了“教程”比赛，在这些比赛中，你可以无时间限制地学习和训练。其中之一就是提到的“泰坦尼克号”比赛，你必须预测哪些乘客会幸存。

我们得到了两个 csv 文件——train.csv 和 test.csv。两者都包含不同的特征，如乘客的性别和姓名，而 train.csv 包含一个额外的列“Survived”。因此，我们的任务是学习一个模型，该模型在给定测试特征的情况下，可以预测乘客是否幸存。

要提交，我们只需创建自己的 csv 文件，包含 PassengerID: survived，并将其上传到 Kaggle（可以通过拖放或从命令行——稍后我们将看到——上传）。

详细来说，我们有以下特征：

+   **pclass**：票等级（1，2 或 3）——类似于今天旅行中的经济舱或商务舱

+   **性别**：乘客的性别（男性/女性）

+   **年龄**：年龄（以年为单位）

+   **sibsp**：船上的兄弟姐妹/配偶数量

+   **parch**：船上的父母/孩子数量

+   **票号**：票号

+   **票价**：乘客票价——乘客为票支付的金额

+   **cabin**：船舱号码

+   **启航港**：启航港口（C = Cherbourg，Q = Queenstown，S = Southampton）

### 数据分析和特征选择

每个数据科学/机器学习问题，每个你面临的比赛……的第一步，都应该始终是理解和可视化数据——也称为[探索性数据分析（EDA）](https://en.wikipedia.org/wiki/Exploratory_data_analysis)。每个好的机器学习项目都取决于可用数据的数量和质量，工程师们花费大量时间收集和准备这些数据——而不一定是构建复杂模型。

因此，让我们用泰坦尼克号数据集来做这件事。我已经将 Kaggle 比赛的资料下载到我的项目文件夹中，在一个名为“titanic”的子文件夹里。

让我们从离散数据开始。为此，我们创建一个函数，绘制每个类别的生存率（提醒，你可以在[Github](https://github.com/hermanmichaels/titanic)上找到完整的代码）：

```py
def plot_survival_ratio(df: pd.DataFrame, column: str) -> None:
    # Replace NaN tokens by "Unk(nown)"
    df[column].fillna("Unk", inplace=True)

    # Calculate survival ratio per existing value in the column
    total_counts = df[column].value_counts()
    survival_counts = (
        df.groupby([column, "Survived"]).size().unstack().fillna(0)
    )
    column_values = df[column].unique()
    survival_ratios = [
        survival_counts.loc[value, 1] / total_counts[value]
        for value in column_values
    ]

    color_mapping = plt.cm.get_cmap("tab10", len(survival_counts))
    bar_colors = color_mapping(np.arange(len(column_values)))

    # Plot the survival ratios
    plt.bar(column_values, survival_ratios, color=bar_colors)
    plt.title(f"Survival Ratio by {column}")
    plt.xlabel(column)
    plt.ylabel("Survival Ratio")
    plt.ylim(0, 1)
    plt.show()
```

现在，让我们举例看看一些可用的特征，从**性别**开始：

```py
df = pd.read_csv("titanic/train.csv")
plot_survival_ratio(df, "Sex")
```

![图由作者](img/a87575d7319960a8287296e2f2c0a9ad.png)

图由作者提供

如我们所见，性别对生存有很大影响——似乎“妇女（和儿童）先上”的著名说法得到了完美的遵循。

接下来，让我们看看**乘客等级**：

![图由作者](img/42cbf159e7d9b3d96d3cd18b8c8d92ba.png)

图由作者提供

如人们所猜测的，等级较高的（数字较低）的乘客可能得到了优先待遇。

现在，让我们转向一些不那么明显的特征，并实际上生成新的特征，通过融合和修改现有列——这个过程称为**特征工程**。

让我们从名字开始：虽然现在使用大型语言模型或类似工具处理名字并提取有趣的特征可能很有吸引力，但我们满足于手动提取一条信息，即这个人的**头衔**（顺便说一句，这个头衔是从[这篇](https://medium.com/analytics-vidhya/kaggle-titanic-survival-prediction-top-3-ea6c8dcc9b6c)有用的泰坦尼克号教程中修改并取出的）：

```py
def extract_title(df: pd.DataFrame) -> None:
    """Extracts and adds title information / column to data frame,

    Args:
        df: data frame to add "Title" to
    """
    # Match any consecutive string ending with ".",
    # but only grab first part without "."
    df["Title"] = df.Name.str.extract(r"([A-Za-z]+).", expand=False)

    # Map other titles / spellings to some fixed "common titles",
    # and map others to "Others"
    common_titles = ["Mr", "Miss", "Mrs", "Master"]
    df["Title"].replace(["Ms", "Mlle", "Mme"], "Miss", inplace=True)
    df["Title"].replace(["Lady"], "Mrs", inplace=True)
    df["Title"].replace(["Sir", "Rev"], "Mr", inplace=True)
    df["Title"][~df.Title.isin(common_titles)] = "Others"
```

![图由作者](img/f8efa587dfd3bb6d8fbb4eb92b98f456.png)

图由作者提供

观察这个新特征让我们对数据集有了更深入的见解：再次，我们注意到女性乘客更有可能幸存，但同时也注意到，由“大师”这样的头衔可能表示的社会地位较高，显著增加了男性乘客的生存机会。

接下来，我们分析**父母/孩子数量和兄弟姐妹/配偶数量**。在这里，我们假设家庭规模越大，生存的机会就越大——家庭成员可以互相帮助，或者可能获得救生艇的优先权。由于可用数据的有限性和这些特征组合的高数量，我们提取了一个与我们的假设相对应的单个特征：

```py
family_size = df["Parch"] + df["SibSp"]
df["Alone"] = family_size == 0
```

即，我们添加了一个新的二元特征，表示乘客是否独自旅行。并且，从生成的图表中，我们发现我们的假设得到了证实：

![图由作者](img/5b68c021dc6c7ac3fa4fe0dbb470ee4a.png)

图由作者提供

有了这些，让我们来看看数据集中的连续特征，从**年龄**开始。让我们创建一个函数，生成所讨论特征的直方图与，再次，生存率的对比：

```py
def plot_survival_cont(df: pd.DataFrame, column: str) -> None:
    # Drop NaN values
    df[column].dropna(inplace=True)

    # Bin values into 10 categories
    num_bins = 10
    bin_edges = np.linspace(min(df[column]), max(df[column]), num_bins)
    bin_centers = [
        (bin_edges[i] + bin_edges[i + 1]) / 2
        for i in range(len(bin_edges) - 1)
    ]
    bin_width = bin_edges[1] - bin_edges[0]

    df[f"{column}_bin"] = pd.cut(
        df[column], bins=bin_edges, include_lowest=True, right=True
    )

    # Calculate the ratio of 'Survived' per 'column' bin
    ratio_survived_per_bin = df.groupby(f"{column}_bin")["Survived"].mean()

    plt.bar(
        bin_centers,
        ratio_survived_per_bin.values,
        width=bin_width * 0.8,
    )
    plt.xlabel(column)
    plt.ylabel("Ratio of Survived")
    plt.title(f"Ratio of Survived per {column} Bin")
    plt.show()
```

注意，在这个函数中我们正在删除 NaN 行，以避免扭曲我们的直方图——但需要在模型中稍后处理这些值。

对于年龄，我们得到以下结果：

![图由作者](img/915b7dba103b16e766f7c05ed4cfce54.png)

图由作者提供

虽然结果不是很清晰，但看起来年轻人有更高的生存机会——这是有道理的，因为孩子们和妇女被要求首先疏散——而且我们老年人的生存比率有一个奇怪的高峰（这里我不会深入探讨，留给讨论——请在评论中告诉我你的看法——也许这与更高的社会地位有关？）。

接下来，我们重复相同的图表来展示**票价**：

![作者提供的图表](img/a301c0f7f809d701af4afd57d453f5b8.png)

作者提供的图表

在这里我们可以看到，平均票价越低，生存的机会就越小——这是有道理的，并且与我们之前显示的按乘客等级划分的生存比率的图表一致。

为了简洁起见，我们省略了所有特征的讨论。而且，一个优秀的 Kaggler 或数据科学家会在这里深入挖掘——正如引言中提到的，理解数据在这里非常重要。我决定不这样做，因为这篇文章仅仅是一个入门教程，我们已经用所展示的特征取得了良好的结果。此外，我的主要专业领域和兴趣是机器学习——即与你们所有人讨论和分享有趣的建模想法——我们将在下一节中这样做。

### 模型构建

在对数据有一个大致的了解后，让我们来训练一个模型，以便我们向 Kaggle（可能）提交我们的第一个提交。由于我主要对神经网络和类似模型感兴趣，我将使用一个简单的[MLP](https://en.wikipedia.org/wiki/Multilayer_perceptron)来拟合数据。请注意，这（或肯定）可能不是最佳选择，部分原因是数据集规模较小——但这对我们的目的来说足够了。

首先，让我们将数据整理成正确的形状，并重新讨论使用的特征。首先，我们提取额外的特征：

```py
def prepare_data(path: str) -> pd.DataFrame:
    """Prepares data, i.e. reads data file
    and generates all required features.

    Args:
        path: path to data file

    Returns:
        resulting data frame
    """
    df = pd.read_csv(path)

    # Replace NaN / Unk tokens
    df["Age"].fillna(0, inplace=True)
    df["Embarked"].fillna("Unk", inplace=True)

    # Add "Title" column
    extract_title(df)

    # Derive whether passenger is travelling alone
    family_size = df["Parch"] + df["SibSp"]
    df["Alone"] = family_size == 0

    return df
```

对于模型，我们将考虑分类特征“性别”、“船舱等级”、“登船港口”、“头衔”和“独自一人”。此外，我们将使用数值特征“年龄”和“票价”。注意，可能有必要将这些特征离散化成区间，以便模型避免过拟合——但我还想展示如何处理连续数据。

接下来，我们处理这个数据集以生成归一化特征，并将其分为训练集和验证集：

```py
def prepare_train_data(
    df: pd.DataFrame,
) -> tuple[DataLoader, DataLoader, ColumnTransformer]:
    """Gets train data ready for the model.
    Extracts column of relevance from the dataset,
    splits into train and val, then transforms
    the features via scikit functionality.
    Lastly generates data loaders for train and val.

    Args:
        df: full dataset

    Returns:
        tuple of: data loaders for train and val, fitted feature transformation pipeline
    """
    x = df[CATEGORICAL_COLUMNS + NUMERIC_COLUMNS]
    y = df[TARGET_COLUMN].values

    # Split dataset into train and test
    x_train, x_val, y_train, y_val = train_test_split(
        x, y, test_size=TEST_RATIO, random_state=RANDOM_SEED
    )

    # Data pre-processing pipeline - fit with train
    # then apply to test
    pipeline = ColumnTransformer(
        [
            ("num", StandardScaler(), NUMERIC_COLUMNS),
            (
                "cat",
                OneHotEncoder(sparse=False, handle_unknown="ignore"),
                CATEGORICAL_COLUMNS,
            ),
        ]
    )
    x_train = pipeline.fit_transform(x_train)
    x_val = pipeline.transform(x_val)

    return (
        generate_data_loader(x_train, y_train, True),
        generate_data_loader(x_val, y_val, False),
        pipeline,
    )
```

让我们逐行过一遍，但首先对我们将使用哪些数据集做一个一般性的评论：如上所述，泰坦尼克号竞赛附带两个 csv 文件，训练集和测试集。你使用训练集，然后必须为测试集提交预测。我们将“test”作为我们的测试子集，但将“train”进一步分为两个子集，即训练集和验证集。我们将在训练集上训练，并在 val 上验证我们的模型——例如，以确定在训练期间何时进行早期停止。

在上述函数的开始部分，我们进行这种拆分。然后，我们使用 sklearn 的一个巧妙功能将我们的数据转换成 MLP 可处理的形式：对于连续数据这是[标准化](https://towardsdatascience.com/standardization-vs-normalization-dc81f23085e3)，对于离散数据我们将特征转换为 one-hot 向量。

对于训练集，这个管道是“拟合”的，例如，估计样本均值和方差。然后，对于验证集和测试集（这也是我们返回管道的原因），使用拟合的管道来确保不会向测试部分泄露任何信息。

我们的模式文件看起来如下——一个有三个层的标准 MLP：

```py
import torch
import torch.nn as nn

class MLP(nn.Module):
    def __init__(self, input_size: int, output_size: int) -> None:
        """Simple MLP model with which we will fit the Titanic dataset."""
        super(MLP, self).__init__()
        self.fc1 = nn.Linear(input_size, 64)
        self.fc2 = nn.Linear(64, 128)
        self.fc3 = nn.Linear(128, output_size)
        self.relu = nn.ReLU()
        self.sigmoid = nn.Sigmoid()

    def forward(self, x: torch.Tensor) -> tuple[torch.Tensor, torch.Tensor]:
        """Model forward.

        Args:
            x: input tensor [bs, input_size]

        Returns:
            tuple of output value before sigmoid [bs, 2] and resulting prediction [bs]
        """
        x = self.fc1(x)
        x = self.relu(x)
        x = self.fc2(x)
        x = self.relu(x)
        x = self.fc3(x)
        pred = self.sigmoid(x)
        return x, torch.argmax(pred, dim=1)
```

`forward()`一方面返回未归一化的 logits，因为我们将会使用[BCEWithLogitsLoss](https://pytorch.org/docs/stable/generated/torch.nn.BCEWithLogitsLoss.html)损失函数以获得更好的数值稳定性，以及通过应用`sigmoid`和`argmax`得到的预测结果，因为我们将会经常使用这些。

有了这个，我们可以定义我们程序的训练循环：

```py
def train() -> tuple[ColumnTransformer, torch.nn.Module]:
    """Main training loop.

    Returns:
        tuple of fit transformation pipeline and trained model
    """
    df = prepare_data(PATH_TO_TRAIN_FILE)

    (
        train_loader,
        val_loader,
        pipeline,
    ) = prepare_train_data(df)

    model = MLP(INPUT_SIZE, OUTPUT_SIZE)
    criterion = nn.BCEWithLogitsLoss()
    optimizer = optim.Adam(model.parameters(), lr=LR, weight_decay=1e-3)
    scheduler = MultiStepLR(optimizer, milestones=[80], gamma=0.1)

    best_test_acc = 0

    # Training loop
    for epoch in range(NUM_EPOCHS):
        model.train()
        running_loss = 0.0
        correct = 0

        for inputs, labels in train_loader:
            optimizer.zero_grad()
            sigmoids, predidctions = model(inputs)

            loss = criterion(
                sigmoids,
                torch.nn.functional.one_hot(
                    labels.long(), num_classes=2
                ).float(),
            )
            loss.backward()
            optimizer.step()
            running_loss += loss.item()

            correct += (predidctions == labels).float().mean().item()

        scheduler.step()

        loss = running_loss / len(train_loader)
        acc = correct / len(train_loader)
        print(
            f"Epoch [{epoch + 1}/{NUM_EPOCHS}], Loss: {loss:.4f}, Accuracy: {acc:.4f}"
        )

        if epoch % 10 == 9:
            # Evaluation on the test set
            model.eval()
            with torch.no_grad():
                correct = 0
                for inputs, labels in val_loader:
                    _, predictions = model(inputs)
                    correct += (predictions == labels).float().mean().item()

                acc = correct / len(val_loader)
                print(f"Accuracy on test set: {acc:.4f}")
                wandb.log({"test_accuracy": acc})

                if acc > best_test_acc:
                    best_test_acc = acc
                    print("New best model found")
                    torch.save(model.state_dict(), MODEL_PATH)

    model.load_state_dict(torch.load(MODEL_PATH))

    return pipeline, model
```

我们首先按照上述描述准备数据，然后构建我们的训练/验证数据加载器，然后创建模型、损失、优化器和学习率调度器以在训练后期降低学习率。

然后，我们进行`NUM_EPOCHS`的训练，持续计算和计算损失。每隔几个 epoch，我们在验证集上打印结果。

最后是主函数：

```py
def main():
    # Make experiments reproducible
    set_seeds(RANDOM_SEED)

    pipeline, model = train()

    # Load the test dataset for making predictions
    df = prepare_data(PATH_TO_TEST_FILE)
    test_loader, ids = prepare_test_data(df, pipeline)

    # Make predictions on the test set
    model.eval()
    test_predictions = []
    with torch.no_grad():
        for inputs, _ in test_loader:
            _, predidctions = model(inputs)
            test_predictions.extend(predidctions.numpy())

    output_df = pd.DataFrame(
        {
            "PassengerId": ids,
            "Survived": [
                int(x) if not math.isnan(x) else 0 for x in test_predictions
            ],
        }
    )
    output_df.to_csv("predictions.csv", index=False)

if __name__ == "__main__":
    main()
```

如您所见，我们运行训练循环，然后使用拟合的数据管道来预处理测试集。然后我们使用训练好的模型来获取这个测试集的预测，并将这些结果存放到 csv 文件中。这个格式在比赛描述中指定——对于这个比赛，我们只有两列：PassengerID，以及我们是否认为相应的乘客幸存。

### 提交到 Kaggle

如何提交到比赛取决于比赛本身——但一般来说，有[文件和笔记本提交](https://www.kaggle.com/docs/competitions)。泰坦尼克号比赛使用文件提交。因此，正如我们上面所看到的，我们需要创建一个包含预期预测的文件，并提交这个文件。

为了做到这一点，我们既可以打开比赛网站并点击大的“提交到比赛”按钮，然后将我们的预测文件拖放到那里。或者，我们可以使用[kaggle pip 包](https://pypi.org/project/kaggle/)，并在命令行中完成所有操作：

`kaggle competitions submit -c titanic -f predictions.csv -m "DESCRIPTION"`

就这样。恭喜！你已经完成了你的第一个 Kaggle 提交，并将出现在“泰坦尼克号”排行榜上。

### 结果

执行前面的步骤后，Kaggle 会生成一个新的提交，我们可以在“提交”标签页下看到它以及相应的分数。如果你执行了上面的代码，由于我们使用了固定的随机种子，你应该会得到与我完全相同的结果：**0.79186**——这意味着我们预测了大约 80%的准确性，预测了谁死亡，谁幸运地幸存。不错吧？

让我们看看我们的表现如何——为此，我们跳转到“排行榜”标签页。在这里，我们看到我们排名第 1160 位——在 15904 名参赛者中（截至 2024 年 3 月 21 日）——这是前 7.2%！

### 讨论

关于这一点，还有一些需要注意的，首先是，在我看来，最重要的信息：不要为此感到压力。这是一个很好的入门竞赛，但较低的排行榜位置并不意味着你没有取得任何成就：这个竞赛真的很激烈，0.1%的准确性差异（一个被错误分类的人）意味着排行榜上有数百或数千个位置。这篇文章展示了给你一个前 7%排名的确切代码——但我也必须尝试不同的超参数，甚至是随机种子，才能达到这个——不同的种子导致了严重降低的评分。

这基本上适用于所有 Kaggle 竞赛，但在这里由于竞赛规模较小而更加明显：机器学习本质上是在考虑所有先验信息的情况下[找到正确的后验概率](https://medium.com/towards-data-science/full-explanation-of-mle-map-and-bayesian-inference-1db9a7fb1d2b)——一个本质上包含不确定性的任务。这分为随机不确定性和认知不确定性。后者来自模型，我们可以通过例如更强大的模型或更多训练来减少它。第一种，随机不确定性，源于数据本身——我们无法减少它。在我们的案例中，我们简单地没有所有信息（或者可能是一个不可能的要求）来预测在灾难中谁幸存，谁死亡。还有许多其他相关因素，以及运气和机会甚至。

最后：这个竞赛的前几名解决方案都得到了 100%的分数——即预测一切正确。这很可能是通过“排行榜黑客”实现的——由于提交的性质，你可以简单地提交提交，迭代地改变单个预测——直到达到 100%。或者：也许你可以使用实际的历史数据来解决这个“谜题”。

## 结论

在这篇文章中，我们使用了[Kaggle 的泰坦尼克号竞赛](https://www.kaggle.com/competitions/titanic)来介绍 Kaggle，以及解决竞赛和提交的一般技巧。

我们首先通过探索和可视化“泰坦尼克号”竞赛提供的数据，生成和选择相关特征。利用这些特征，我们展示了数据预处理以及一个简单的 MLP 模型来实现预期任务，即预测泰坦尼克号沉船的幸存者。

接下来，我们展示了如何生成提交文件并将其提交到 Kaggle，在排行榜上获得了 7.2%的分数。重现此结果的所有代码可以在[GitHub](https://github.com/hermanmichaels/titanic)上找到。

感谢阅读，祝你在 Kaggle 上一切顺利！

**注意**：Kaggle 的许可政策禁止商业用途，这与本帖不符。因此，我使用了[这个版本的泰坦尼克号数据集](https://github.com/drewszurko/kaggle-titanic/blob/master/LICENSE)，并提取了相同的训练/验证/测试分割。这对您意味着什么？没什么🙂 好好享受这篇帖子以及 Kaggle，您可以确信您将获得完全相同的结果——我只是需要使用与您不同的数据集来源。
