# 如何在 SQL 中训练决策树分类器

> 原文：[`towardsdatascience.com/how-to-train-a-decision-tree-classifier-in-sql-e29f37835f18`](https://towardsdatascience.com/how-to-train-a-decision-tree-classifier-in-sql-e29f37835f18)

![由 Unsplash 上的 Resource Database 拍摄的图片](img/2c7f87cf022be929902d4eb32767f583.png)

由 [Resource Database](https://unsplash.com/@resourcedatabase?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 在 [Unsplash](https://unsplash.com/photos/a-black-and-white-photo-of-a-circular-object-FNuryNf-8-g?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash) 拍摄的图片

当谈到机器学习时，我热衷于攻击数据所在的地方。90% 以上的时间，那将是一个 **关系数据库**，如果我们谈论的是监督机器学习的话。

Python 很棒，但每次您想要训练一个模型时，都要提取数十 GB 的数据，这是一个巨大的 **瓶颈**，尤其是如果您需要频繁地重新训练它们。消除数据移动非常有意义。SQL 是您的朋友。

对于这篇文章，我将使用始终免费的 Oracle Database 21c，它在 [Oracle Cloud](https://www.oracle.com/cloud/) 上配置。我不确定您是否可以将逻辑翻译到其他数据库供应商。Oracle 运行得很好，您配置的数据库不会让您花一分钱——永远都不会。

* * *

## 数据集加载和预处理

我会把 Python 与 Oracle 在大型数据集上机器学习比较留到其他时候。今天，一切回归基础。

我今天将使用以下数据集：

+   **费舍尔，R.A.（1936）**. 在分类问题中使用多种测量方法。加州大学欧文分校，信息与计算机科学学院。从 [`archive.ics.uci.edu/ml/datasets/iris`](https://archive.ics.uci.edu/ml/datasets/iris) 获取。许可协议下 [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/legalcode)。

因此，下载它以跟随，并确保您已经建立了与数据库实例的连接。像 [SQL Developer](https://www.oracle.com/database/sqldeveloper/) 或 [Visual Studio Code](https://code.visualstudio.com/) 这样的工具可以帮您做到这一点。

### 如何创建数据库表

以下代码片段将创建 `iris` 表。`id` 列是强制性的，因为 Oracle 在幕后需要它：

```py
create sequence seq_iris;

create table iris(
    id number default seq_iris.nextval,
    sepal_length number(2, 1),
    sepal_width number(2, 1),
    petal_length number(2, 1),
    petal_width number(2, 1),
    species varchar2(15)
);
```

表创建完成后，就是时候加载数据了。

### 如何将 CSV 数据加载到表中

源数据是 CSV 格式，因此您需要使用像 SQL Developer 这样的工具将其加载到表中。右键单击您的表名，选择 *导入数据* 并提供您的 CSV 文件路径。

您需要将 CSV 列名映射到您的表列名：

![图像 1 - 将 CSV 文件加载到表中（图片由作者提供）](img/626cd0c744f68bc5a1f02cd14f8016ff.png)

图像 1 – 将 CSV 文件加载到表中（图片由作者提供）

完成后，发出一个简单的 `select` 语句以验证数据是否成功加载：

```py
select * from iris;
```

这是你应该得到的结果：

![图像 2 - 存储在数据库中的 Iris 数据集（图片由作者提供）](img/f5bcca1cb3c03e8417c8eb5f4ac07f4d.png)

图像 2 – 存储在数据库中的 Iris 数据集（图片由作者提供）

所有可用数据现在都在一个表中。这是一个很好的起点，但不是你想要的机器学习模型。

### 训练/测试分割

在构建机器学习模型时，将数据分成两个子集非常有意义。你在一个子集（较大的）上训练模型，并在之前未见过的数据上评估它。

Oracle SQL 允许你使用随机种子**采样**数据的一部分，比如 75%。你可以使用这种技术创建一个训练集，然后使用 `minus` 集合运算符创建一个测试集：

```py
-- Train set
create or replace view v_iris_train as
select * from iris
sample(75)
seed(42);

-- Test set
create or replace view v_iris_test as
select * from iris 
minus 
select * from v_iris_train;
```

要查看数据是如何分割的，你可以打印每个的行数：

```py
select
    (select count(*) from v_iris_train) as n_train_instances,
    (select count(*) from v_iris_test) as n_test_instances
from dual;
```

并非完美的 75:25 分割，但足够接近：

![图像 3 - 训练/测试实例数量（图片由作者提供）](img/5f04f6231103165c8f920e2e8c69c176.png)

图像 3 – 训练/测试实例数量（图片由作者提供）

你现在拥有创建 SQL 中机器学习模型所需的一切。让我们直接开始吧！

## 如何在 SQL 中训练决策树分类器

_**注意：**_ 我正在演示如何训练决策树分类器，但这不是唯一可用的模型。你可以选择简单的线性模型、神经网络以及两者之间的任何模型。请参阅[官方文档](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_DATA_MINING.html#GUID-409BAB5C-3D02-4495-A68C-F117033C555B)以获取所有可用的算法。

在 SQL 中训练第一个机器学习模型之前，你需要了解一些事情：

+   **你必须命名你的模型** – 这是一个任意的字符串，但如果已经存在具有给定名称的模型，则无法创建模型。我将首先向你展示如何删除它。

+   **每个模型都有自己的设置** – 所有这些都被传递到 `dbms_data_mining.setting_list` 中。你即将看到的设置是特定于决策树分类器模型的。请参阅[官方文档](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_DATA_MINING.html#GUID-03435110-D723-42FD-B4EA-39C86A039566)以获取更多设置，或不同模型的设置。

+   **训练函数** – 建议使用 `dbms_data_mining.create_model2()` 函数来训练模型。名称中的 `2` 是不幸的命名，它是原始函数的修订版，现在它允许你直接传递模型设置，而不是首先将它们保存到表中。

至于模型，我将修改设置以使用熵作为度量标准，并设置最大深度为 5。该模型将命名为 `ml_model_iris`，如果存在，将首先被删除。

代码的其余部分主要与错误处理有关：

```py
declare
    v_setlist dbms_data_mining.setting_list;
begin
    -- 1\. Decision tree specific settings
    v_setlist(dbms_data_mining.algo_name) := dbms_data_mining.algo_decision_tree;
    v_setlist(dbms_data_mining.tree_impurity_metric) := dbms_data_mining.tree_impurity_entropy;
    v_setlist(dbms_data_mining.tree_term_max_depth) := '5';

    -- 2\. Drop the model if it exists
    begin 
        dbms_data_mining.drop_model('ml_model_iris');
    exception
        when others then
            -- Model does not exist error code
            if sqlcode = -40284 then null;
            else 
                dbms_output.put_line('ERROR training the ML model');
                dbms_output.put_line('Reason: Unable to delete previous ML model.');
                dbms_output.put_line('Message: ' || sqlerrm);
                dbms_output.put_line('--------------------------------------------------');
            end if;
    end;

    -- 3\. Create the model
    begin
        dbms_data_mining.create_model2(
            model_name => 'ml_model_iris',
            mining_function => 'CLASSIFICATION',
            data_query => 'select * from v_iris_train',
            set_list => v_setlist,
            case_id_column_name => 'id',
            target_column_name => 'species'
        );
    exception
        when others then
            dbms_output.put_line('ERROR training the ML model');
            dbms_output.put_line('Reason: Unable to train the model.');
            dbms_output.put_line('Message: ' || sqlerrm);
            dbms_output.put_line('--------------------------------------------------');
    end;

    -- 4\. Other potential exceptions
    exception
        when others then
            dbms_output.put_line('ERROR training the ML model');
            dbms_output.put_line('Reason: Other.');
            dbms_output.put_line('Message: ' || sqlerrm);
            dbms_output.put_line('--------------------------------------------------');
end;
/
```

运行上述 PL/SQL 片段将创建大量表。在我看来，这些应该从表视图中隐藏，因为它们引入了很多杂乱，尤其是如果你有多个模型版本的话：

![图像 4 - Oracle 创建的表（作者图片）](img/9ce7d22b3174005c1c4588775fe5b381.png)

图像 4 – Oracle 创建的表（作者图片）

但是，这些表格包含了很多有用的信息。让我们接下来看看：

### 如何提取模型细节

例如，`DM$PX<model-name>` 表显示了决策树模型的“做出的决策”。换句话说，它显示了哪些特征需要在何处分割以做出最佳预测：

![图像 5 - 决策树分类器的模型细节（作者图片）](img/e87e1af09af73be0ce91d3be0fa38463.png)

图像 5 – 决策树分类器的模型细节（作者图片）

其他表格的相关性较低，所以我将它们的调查留给你们。

## 如何在测试集上做出预测

现在转到预测。下面的代码片段创建了一个名为 `iris_predictions` 的表，该表包含测试集中每行的类预测和预测概率。

语法在 Oracle 数据库的机器学习任务中是相当特定的，因为您需要调用 `prediction_set()` 函数并传入模型：

```py
create table iris_predictions as (
    select 
        s.id, 
        t.prediction, 
        t.probability
    from v_iris_test s, 
    table(prediction_set(ml_model_iris using *)) t
);
```

这将为您创建表格，让我们来看看里面有什么：

```py
select * from iris_predictions;
```

预测是基于类别的，这意味着对于单个实例，您将拥有与类别数量相同的记录。Iris 数据集有 3 个类别，所以 `iris_predictions` 表将包含 3 * 33 条记录：

![图像 6 - 每个类别的预测概率（作者图片）](img/e993ca8aac26b12823f883e07f0da688.png)

图像 6 – 每个类别的预测概率（作者图片）

通过一点 SQL 魔法，您可以提取出 `probability` 最高的那一行。分析 `row_number()` 函数与降序排序一起完成了大部分繁重的工作：

```py
with ranked_predictions as (
    select 
        id, 
        prediction, 
        probability,
        row_number() over(partition by id order by probability desc) as rn
    from iris_predictions
)
select
    p.id,
    a.species as actual,
    p.prediction,
    p.probability,
    case
        when a.species = p.prediction then 1
        else 0
    end as is_correct
from ranked_predictions p
join v_iris_test a on a.id = p.id
where p.rn = 1;
```

我还添加了一个 `is_correct` 标志，这样您可以立即知道预测值是否与实际值匹配：

![图像 7 - 带有 is_correct 标志的预测类别（作者图片）](img/b01e876709e661e10ed9dc1e6d9c6ef0.png)

图像 7 – 带有 is_correct 标志的预测类别（作者图片）

正如你所见，情况并不总是如此：

![图像 8— 带有 is_correct 标志的预测类别（2）（作者图片）](img/a04fcda68b7ed3a81371a9c6126eca58.png)

图像 8— 带有 is_correct 标志的预测类别（2）（作者图片）

您现在有了预测结果集，但模型在测试集上的 **准确性** 呢？还有其他指标，比如 **混淆矩阵** 呢？这就是您接下来要实现的。

## 如何评估您的决策树分类器模型

不幸的是，在测试集和混淆矩阵上计算模型精度需要比在 Python 中做同样的事情更多的代码。

当计算混淆矩阵时，你可以免费获得准确度值，所以这是一个加分项。`dbms_data_mining.confusion_matrix()`函数要求你传入一打参数，所有这些参数都指定了不同的表名和表列名。混淆矩阵本身将被保存在由`confusion_matrix_table_name`参数指定的表中。

总体来说，这是一项大量工作：

```py
declare 
    cm_accuracy number;
begin
    execute immediate 'drop table iris_confusion_matrix';
    exception
        when others then
            if sqlcode = -942 then null;
            else
                dbms_output.put_line('ERROR making evaluations');
                dbms_output.put_line('Reason: Unable to delete previous table containing confusion matrix.');
                dbms_output.put_line('Message: ' || sqlerrm);
                dbms_output.put_line('--------------------------------------------------');
            end if;

    begin
        dbms_data_mining.compute_confusion_matrix(
            accuracy => cm_accuracy,
            apply_result_table_name => 'iris_predictions',
            target_table_name => 'v_iris_test',
            case_id_column_name => 'id',
            target_column_name => 'species',
            confusion_matrix_table_name => 'iris_confusion_matrix',
            score_column_name => 'prediction',
            score_criterion_column_name => 'probability',
            cost_matrix_table_name => null,
            apply_result_schema_name => null,
            target_schema_name => null,
            score_criterion_type => 'PROBABILITY'
        );
        dbms_output.put_line('Accuracy: ' || round(cm_accuracy * 100, 2) || '%');
    exception
        when others then
            dbms_output.put_line('ERROR making evaluations');
            dbms_output.put_line('Reason: Unable to create a confusion matrix table.');
            dbms_output.put_line('Message: ' || sqlerrm);
            dbms_output.put_line('--------------------------------------------------');
    end;
end;
/
```

一旦你运行了上面的 PL/SQL 块，你将得到以下输出：

![图像 9 - 决策树分类器准确率（作者：本人）](img/6e4c3787d72baac57c66facb453b320c.png)

图像 9 – 决策树分类器准确率（作者：本人）

这意味着模型在测试集上的准确率超过 90%。太棒了！

现在关于混淆矩阵：

```py
select * from iris_confusion_matrix;
```

你可以看到有两个*Virginica*实例被预测为*Versicolor*，还有一个案例是反过来的：

![图像 10 - 混淆矩阵（作者：本人）](img/e8573fb919add68867a242c73c4c9a33.png)

图像 10 – 混淆矩阵（作者：本人）

总体来说，这就是你的混淆矩阵。它可能不是你熟悉的格式，但所有数据都在那里。

* * *

## 用 SQL 总结机器学习

总结来说，当涉及到监督机器学习时，SQL 现在可以做到 Python 能做的几乎所有事情。重要的是要记住，你是在用开发便利性换取数据访问的便利性，至少如果你是从 Python 背景过来的话。

Oracle SQL 实现当前版本需要更多的代码来完成相同的事情，社区支持显著较差，并且可以从使文档更易于开发者使用中受益。

但是，如果从数据库到内存的数据传输是一个决定性的因素，那么它对于构建高度精确的模型来说是一个完全可行的解决方案。

*你对将 ML 系统转移到数据库有何看法？你是否有使用不同数据库供应商的实战经验？* 请确保在下面的评论部分分享你的想法。

**继续阅读：**

> [**如何在 SQL 中使用 OpenAI ChatGPT API…**](https://towardsdatascience.com/how-to-use-openai-chatgpt-api-in-sql-9b60d2526a9e)
