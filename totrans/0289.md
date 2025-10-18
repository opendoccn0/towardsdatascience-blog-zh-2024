# 人工智能科学中的数据增强：地球科学案例研究

> 原文：[`towardsdatascience.com/data-augmentation-in-ai-for-science-an-earth-science-case-study-9351d05e7170`](https://towardsdatascience.com/data-augmentation-in-ai-for-science-an-earth-science-case-study-9351d05e7170)

![来源：美国地质调查局 (Unsplash)。](img/95569a99327ead1a5b494b989ff76946.png)

来源：美国地质调查局 ([Unsplash](https://unsplash.com/))。

## 背景

在大数据时代，人工智能通过预测、模拟和知识挖掘的潜力，推动了科学研究。人工智能科学（AI4Science）正成为一个新的科学范式。使用人工智能的一个障碍是数据有限——尤其是观测的地面真实数据。幸运的是，这些数据可以通过科学社区中的另一个数据源进行增强，即物理模型生成的模拟数据。

### 为什么要用物理模拟来增强数据？

数据增强是一种强大的技术，可以提高人工智能模型的表现。以下是纳入模拟数据的三个关键原因：

![图 1. 使用模拟数据进行数据增强的好处。来源：作者。](img/81cbfebfa62d10b2aec4569c67772981.png)

图 1. 使用模拟数据进行数据增强的好处。来源：作者。

+   **更多数据**：由于数据收集成本高昂，观测数据通常有限。模拟数据以较低的成本提供更大的数据集。

+   **泛化**：观测数据在空间和时间上分布不均。另一方面，模拟数据具有无缝的空间时间覆盖，有助于模型更好地泛化。

+   **鲁棒性**：观测数据受到仪器故障引起的错误的影响。受物理定律约束的模拟数据往往具有更少的异常值，从而提高模型的鲁棒性。

### 如何在 AI4Science 中实现数据增强

将模拟数据纳入人工智能模型并不一定能提高基于观测数据的预测准确性。这需要从模拟数据中提取额外信息并减少噪声的技能。以地球科学中的流量预测为例，本文提供了一个教程，说明了在 AI4Science 模型开发中集成数据增强的关键技术：

+   **对抗性验证**：过滤有偏见的模拟样本

+   **样本加权**：避免过度拟合模拟数据

+   **增强交叉验证**：分离观测数据和模拟数据的作用

## 案例研究：水文中的流量预测

### 入门

在水文学中，由于各种气象变量（如降水、土壤湿度和蒸发）的相互作用，预测流域的流量是一个复杂任务。物理模型使用动态气象变量，在每个时间步对每个流域进行流量的连续模拟。对于 AI 模型，我们可以从多个流域收集数据，并使用动态气象变量和静态流域属性作为输入。如图 2 所示，我们将流量预测公式化为一个监督表格回归问题，这意味着我们使用领域知识进行特征工程，并利用它来训练深度学习模型。在这里，我们利用观测数据和模拟数据来训练模型。

![图 2. 流量预测问题公式。来源：作者。](img/0adf1a53bf1a74644fa0d29bf6f28f64.png)

图 2. 流量预测问题公式。来源：作者。

### 对抗验证：过滤偏斜模拟样本

并非所有模拟数据都适合作为增强样本。没有或有限校准的物理模型可能会持续生成具有系统偏差的目标变量。在我们的案例中，物理模型低估了极端降雨引起的流量，如图 3(a)所示。为了过滤出在降雨和流量关系上具有严重偏差的模拟样本，我们可以训练一个分类器来区分观测和模拟。那些被高度认为是模拟数据的样本应该被移除，因为它们与观测数据的分布相差最远。

![图 3. (a) 观测数据与模拟数据对比。 (b) 过滤偏斜模拟样本。来源：作者。](img/169e77ee1554849ef98b73fa8d0660f9.png)

图 3. (a) 观测数据与模拟数据对比。 (b) 过滤偏斜模拟样本。来源：作者。

这种技术被称为对抗验证，它经常被用来识别训练数据和测试数据之间的差异，以避免分布偏移。在实践中，我们训练一个简单的逻辑回归模型，并将分类阈值设置为低值，即 0.1，这样可以过滤掉高度偏斜的模拟样本。

```py
import pandas as pd
from sklearn.linear_model import LogisticRegression

def remove_adversarial(df: pd.DataFrame):
    '''Removing simulated samples with distribution shift
    :param df: all data
    '''
    X = df[["rain", "runoff"]]
    y = df["runoff_type"]

    clf = LogisticRegression(random_state=42)
    clf.fit(X, y)
    result = pd.DataFrame({"rain": X["rain"], "runoff": X["runoff"], "y": y, "y_prob": clf.predict_proba(X)[:, 0]})
    result["y_pred"] = "obs"
    threshold = 0.1
    result.loc[result["y_prob"] < threshold, "y_pred"] = "sim"

    remove_indexes = result[(result["y"] == "sim") &amp; (result["y_pred"] == "sim")].index
    df = df.drop(remove_indexes).reset_index(drop=True)
    return df
```

### 样本加权：避免过度拟合模拟数据

模拟数据可能会给训练样本带来噪声，这使我们偏离了最终目标，即获得观测数据上预测的高精度。为了减少潜在的噪声，我们应该更加重视观测数据。样本加权是调整训练样本重要性的常用技术。通过使用来自`Pytorch`库的`WeightedRandomSampler`，我们将观测样本（`"obs"`）和模拟样本分别赋予 2/3 和 1/3 的权重，使得观测样本在训练过程中被模型输入的频率是模拟样本的两倍。

```py
from torch.utils.data import WeightedRandomSampler
import numpy as np

def weighting(train: pd.DataFrame):
    '''Weighting observational &amp; simulated samples
    :param train: training data
    :return: a WeightedRandomSampler to be passed to model fitting
    '''
    weight_obs = 2 / 3
    weights = np.array([weight_obs if sample_type == "obs" else (1 - weight_obs) for sample_type in train["runoff_type"]])
    weights = weights / weights.sum()
    train_sampler = WeightedRandomSampler(weights, num_samples=len(weights), replacement=True)
    return train_sampler
```

### 增强交叉验证：分离观测数据和模拟数据的作用

对于模型开发，我们使用基于 `Pytorch` 和 `Pytorch Lightning` 构建的表格深度学习工具 `Pytorch-tabular`。我们定义了 `_get_tabular_model` 和 `_update_hyperparams` 方法来封装 `Pytorch-tabular` 的必要 API，以便准备模型。请参阅 `Pytorch-tabular` 的文档以获取详细信息。

增强交叉验证方法旨在使用观测数据和模拟数据训练模型，但仅使用观测数据进行验证。这样，模型利用模拟数据中的信息，同时将评估转向观测数据。在下面的代码中，我们使用 `KFold` 仅分割观测数据 (`original_df`)，并使用 `train_test_split` 进一步将训练折分成训练集 (`train`) 和验证集 (`valid`) 以实现早期停止。所有模拟数据 (`synthetic_df`) 仅添加到训练集 (`train`) 中，作为数据增强，使用带权重的采样器 `train_sampler`。

```py
from pytorch_tabular import TabularModel
import pandas as pd
from sklearn.model_selection import KFold
from sklearn.metrics import mean_squared_error

class TorchTabularAugModel:

    def _get_tabular_model(self, sample_df: pd.DataFrame, model_name: str, model_params: dict):
        '''Creating a TabularModel'''
        ...

    def _update_hyperparams(self, tabular_model, new_params):
        '''Updating hyper-parameters of an existing TabularModel'''
        ...

    def enhanced_cross_validate(self, sample_df: pd.DataFrame, model_name: str, hyper_params={}, new_setting={}, k=5):
        '''Enhanced cross-validation with separated observational &amp; simulated data
        :param sample_df: all data
        :param model_name: model name
        :param hyper_params: hyper-parameters
        :param new_setting: training settings, i.e., lr scheduler &amp; target transformation
        :param k: number of folds
        :return: cross-validation scores &amp; out-of-fold predictions
        '''
        original_df = sample_df[sample_df['runoff_type'] == 'obs'].reset_index(drop=True)
        synthetic_df = sample_df[sample_df['runoff_type'] == 'sim'].reset_index(drop=True)
        kf = KFold(n_splits=k, shuffle=True, random_state=42)

        cv_scores = []
        oof_predictions = []
        for fold, (train_idx, val_idx) in enumerate(kf.split(original_df)):
            # Combine indices for this fold, making sure to include the synthetic data in the training set.
            train = original_df.iloc[train_idx].reset_index(drop=True)
            test = original_df.iloc[val_idx]
            # Use a validation set for early stopping
            train, valid = train_test_split(train, test_size=0.3, random_state=42)
            train, valid = train.reset_index(drop=True), valid.reset_index(drop=True)
            # Add simulated data to the training set
            train = pd.concat([train, synthetic_df]).reset_index(drop=True)
            # Sampler that assigns different weights to obs &amp; sim data
            train_sampler=weighting(train)

            tabular_model = self._get_tabular_model(train, model_name, {})
            self._update_hyperparams(tabular_model, hyper_params)
            tabular_model.fit(
                train=train,
                validation=valid,
                train_sampler=train_sampler
            )
            y_pred = tabular_model.predict(test)
            score = mean_squared_error(test["runoff"], y_pred)
            cv_scores.append(score)
            oof_predictions.append(y_pred)
        return cv_scores, pd.concat(oof_predictions).sort_index()
```

使用增强交叉验证进行超参数调整。下面的代码展示了调整 FTTransformer 模型的案例。最佳超参数是通过结合 `search_space` 的随机搜索策略和 `enhanced_cross_validate` 方法确定的。

```py
class TorchTabularAugModel:

    ...

    def tuning(self, sample_df: pd.DataFrame) -> pd.DataFrame:
        '''Tuning hyper-parameters
        :param sample_df: all data
        :return: a table of tuning results (hyper-parameter sets and scores)
        '''

        model_name = "FTTransformerConfig"
        search_space = {
            "model_config__num_heads": [2, 4, 8],
            "model_config__num_attn_blocks": [2, 3, 4, 6],
            "model_config__attn_dropout": uniform(0, 0.4),
            "model_config__ff_dropout": uniform(0, 0.4),
            "model_config.head_config__dropout": uniform(0, 0.4),
        }
        n_trials = 50

        def param_sampler(search_space):
            sample = {}
            for key, value in search_space.items():
                if isinstance(value, list):
                    sample[key] = random.choice(value)
                else:
                    sample[key] = value.rvs()
                    if type(sample[key]) != int:
                        sample[key] = float(sample[key])
            return sample

        param_sets = [param_sampler(search_space) for i in range(n_trials)]
        results = []
        for i, hyper_params in enumerate(param_sets):
            print(hyper_params)
            cv_scores, oof_predictions = self.enhanced_cross_validate(sample_df, model_name=model_name, hyper_params=hyper_params, new_setting={}, k=5)
            result_item = deepcopy(hyper_params)
            result_item["cv_score"] = cv_scores
            results.append(result_item)
        return pd.DataFrame(results)
```

## 摘要

通过将物理模型生成的模拟数据与观测数据相结合，可以提高 AI 模型的准确性、泛化能力和鲁棒性。本文介绍了在地球科学案例中使用的有效技术，如对抗验证、样本加权增强交叉验证等。这些方法只是数据增强领域冰山一角，但它们揭示了在科学各个学科中创新应用的潜力。
