# 掌握 CatBoost 中的不确定性

> 原文：[`towardsdatascience.com/mastering-uncertainty-with-catboost-cdb330bc00cf`](https://towardsdatascience.com/mastering-uncertainty-with-catboost-cdb330bc00cf)

![图片由 Ian Taylor 在 Unsplash 提供。](img/c9136e76eb8165fc08e5d7e84852b1b7.png)

图片由 [Ian Taylor](https://unsplash.com/@carrier_lost) 在 [Unsplash](http://unsplash.com) 提供。

预测区间在回归分析中起着至关重要的作用，尤其是在目标不仅仅是点预测，而是评估预测的不确定性或变异性的情况下。与提供每个输入的单个估计值的点预测不同，预测区间提供了一个范围，其中真实值预计将以一定的概率落在其中。这一点尤其有价值，因为它考虑了任何预测建模中固有的不确定性。通过量化这种不确定性，预测区间提供了对可能结果更全面的理解。例如，在金融预测中，了解未来回报可能波动的范围对于风险管理投资策略至关重要。

此外，追求在回归模型中创建最窄的，或最“有效”的预测区间，可以提高模型输出的精度和可靠性。更窄的区间表明预测的确定性更高，假设区间是准确且一致地捕捉真实值。

通常，预测区间表示为：

[𝜇-𝘻𝜎, 𝜇+𝘻𝜎]

其中 𝜇 是均值（即均值预测），𝘡 是 𝘡 值的量数，𝜎 是标准差。因此，为了达到这个目的，我们可以通过设置 𝘻 = 1.64 来找到 90% 的预测区间，或者如果我们希望有一个更窄的区间，例如 95%，我们可以设置 𝘻 = 1.96。

## CatBoost 中的不确定性

假设我们有一个包含特征 𝒙 的数据集。使用 RMSE 损失函数的传统回归框架仅限于预测 𝒙 的平均值。然而，如果目标是确定 𝒚 的方差，这反映了数据的不确定性或识别哪些预测可能不够精确，那么就必须转向能够预测均值和方差的概率回归模型。这种数据不确定性或 𝒚 的方差类似于所谓的随机不确定性**。**

为了解决这个问题，CatBoost 使用一个名为 [RMSEWithUncertainty](https://catboost.ai/en/docs/references/uncertainty) 的新型损失函数。这个函数通过优化负对数似然和采用自然梯度来使 CatBoost 能够近似正态分布的均值和方差。

此外，CatBoost 提供了一种*[虚拟集成技术](https://arxiv.org/pdf/2006.10562.pdf)*来衡量**知识不确定性**或**认识不确定性**。当模型输入来自在训练数据中不足够代表或与它显著不同的区域时，就会发生知识不确定性。

总结一下，CatBoost 使用[总方差定律](https://en.wikipedia.org/wiki/Law_of_total_variance)将总不确定性（或方差）分解为知识不确定性和预期数据不确定性的总和。换句话说，

> 总不确定性 = 知识不确定性 + 预期数据不确定性

### 示例

让我们考虑一个例子。我们将使用来自 scikit-learn 的[加利福尼亚住房数据集](https://inria.github.io/scikit-learn-mooc/python_scripts/datasets_california_housing.html)来预测中值房价（`MedHouseVal`），并且进一步对我们的预测设置预测区间。为了加载数据集：

```py
california_dataset = fetch_california_housing()
california = pd.DataFrame(california_dataset.data, columns=california_dataset.feature_names)
california_target = pd.DataFrame(california_dataset.target, columns=california_dataset.target_names)
california['MedHouseVal'] = california_target['MedHouseVal']
print(california.shape)
california.head()
```

![由作者生成的图像](img/0e87994dbdc2512e1883aa8143934f80.png)

由作者生成的图像。

数据有 9 个数值属性，我们使用`MedHouseVal`作为我们的目标变量。我们现在可以准备这些数据，我们将数据分为训练、验证和测试，并为 CatBoost 准备[池对象](https://catboost.ai/en/docs/concepts/python-reference_pool)：

```py
# Splitting data into training, validation, and test sets
X = california.drop("MedHouseVal", axis=1)
y = california["MedHouseVal"]
X_train_full, X_test, y_train_full, y_test = train_test_split(X, y, test_size=0.2, random_state=42)
X_train, X_val, y_train, y_val = train_test_split(X_train_full, y_train_full, test_size=0.25, random_state=42) # 0.25 x 0.8 = 0.2

# Prepare the Pool objects for CatBoost
train_pool = Pool(X_train, y_train)
val_pool = Pool(X_val, y_val)
test_pool = Pool(X_test)
```

现在数据已经准备好了，我们可以继续定义参数并训练和验证模型：

```py
# Model parameters
params = {
    'learning_rate': 0.01,
    'random_state': 42,
    'colsample_bylevel': 0.5,
    'subsample': 0.5,
    'max_bin': 50,
    'max_depth': 8,
    'loss_function': 'RMSEWithUncertainty',
    'task_type': 'CPU',
    'iterations': 2000,
    'boosting_type': 'Plain',
    'bootstrap_type': 'Bernoulli',
    'verbose': 500,
}
model = CatBoostRegressor(**params)
model.fit(train_pool, eval_set=val_pool)
```

正如我们所见，对于损失函数，我们使用的是`RMSEWithUncertainty`，因此输出将包括每个预测的**均值**和**方差**。注意，我们还定义了提升类型为`Plain`，这使训练期间启用经典梯度提升方案。对于`bootstrap_type`，我们选择了`Bernoulli`，它与[随机梯度提升](https://catboost.ai/en/docs/concepts/algorithm-main-stages_bootstrap-options)相关。

训练模型给出：

![由作者生成的图像](img/aeaece0f897d1f31c94063e9fea81381.png)

由作者生成的图像。

在这里，学习和测试日志记录了来自`RMSEWithUncertainty`的损失。`bestTest`表示在测试数据集上达到的最佳分数，以及达到此分数的迭代次数由`bestIteration`给出。最后，`Shrink model`表示模型将被“收缩”到前 1273 次迭代。这意味着模型将丢弃在 1272 次迭代之后添加的任何额外复杂性，有效地使用模型在测试数据集上表现最佳时的状态。这一步骤是为了防止过拟合并确保模型保持良好的泛化能力。

我们现在可以在测试集上应用我们的模型并进行一些评估：

```py
# Predict on test set
preds = model.predict(test_pool)
mean_preds, var_preds = preds[:,0], preds[:,1]

# RMSE Evaluation
rmse = np.sqrt(mean_squared_error(y_test, mean_preds))
print("RMSE on Test Set:", rmse)

# Calculate Prediction Intervals and Coverage
confidence_multiplier = 1.96 # Assuming a certain confidence level, adjust as necessary
lower_bound = (mean_preds - confidence_multiplier * np.sqrt(var_preds))
upper_bound = (mean_preds + confidence_multiplier * np.sqrt(var_preds))

# Coverage calculation
covered = np.sum((y_test >= lower_bound) &amp; (y_test <= upper_bound))
coverage = covered / len(y_test)
print("Coverage:", coverage)
```

在这部分中，我们可以看到，在应用`model.predict()`方法后，我们得到了均值和方差（与只有预测均值的预测相反）。使用均值，我们可以计算 RMSE，这会与点预测类似。

然而，如前所述，这个练习的目的是为我们的预测输出定义预测区间。为此，我们定义了`lower_bound = 𝜇-𝘻𝜎 an`d upp`er_bound = 𝜇+𝘻𝜎。我们还使用了置信系数`confidence_multiplier = 1.96`，这对应于正态分布的 95%预测区间。

为了评估我们的预测区间，我们使用了覆盖率。覆盖率指的是预测区间成功包含真实结果值的比例。这是一个用来评估区间如何捕捉实际观察结果的度量。我们的输出显示：

+   测试集上的 RMSE：0.5276577335921109

+   覆盖率：0.9193313953488372

这意味着大约 92%的预测值都在我们定义的下限和上限预测区间内，这相当不错！

我们可以将我们的预测总结在一个数据框中：

```py
# Create a DataFrame
results_df = pd.DataFrame({
    'Actual': y_test,
    'Predicted': mean_preds,
    'Lower_Bound': lower_bound,
    'Upper_Bound': upper_bound
})

# Reset index for a cleaner look, especially if y_test is a Series with its own index
results_df.reset_index(drop=True, inplace=True)

# Display the first few rows to verify
results_df.head()
```

![由作者生成的图像](img/182a07fed18f018ddea28a952b5b6bcb.png)

由作者生成的图像。

对于测试集中的每一行，我们可以看到实际值、均值预测，这代表模型预测的期望值或均值。这是模型对数据集中每个实例的目标变量真实值的最佳猜测。

我们还可以看到预测的下限和上限区间。这些值取决于均值预测以及方差预测，这些预测量化了预测的不确定性或变异性。它衡量预测值围绕其均值（`mean_preds`）的分散程度。在预测区间的上下文中，方差对于确定区间的宽度至关重要。

我们也可以绘制结果：

```py
 # Density plot for actual values
sns.kdeplot(results_df['Actual'], label='Actual', fill=True, color='blue', alpha=0.7)

# Density plot for predicted values
sns.kdeplot(results_df['Predicted'], label='Predicted', fill=True, color='red', alpha=0.5)

# Density plot for lower bounds
sns.kdeplot(results_df['Lower_Bound'], label='Lower Bound', color='green', linestyle='--', alpha=0.7)

# Density plot for upper bounds
sns.kdeplot(results_df['Upper_Bound'], label='Upper Bound', color='purple', linestyle='--', alpha=0.7)

plt.title('Density Plot of Actual, Predicted, and Prediction Intervals')
plt.xlabel('Median House Value')
plt.ylabel('Density')
plt.legend()
plt.show()
```

![由作者生成的图像](img/f53db3c2b4da10ad4bfe181d85cd898e.png)

由作者生成的图像。

密度图可以帮助可视化实际值和预测值的分布，从而给出预测如何捕捉实际数据中变异性的感觉。
