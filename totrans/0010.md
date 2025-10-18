# 3 个你之前未曾见过的 Airflow 分支的惊人用例

> 原文：[`towardsdatascience.com/3-surprising-use-cases-for-branching-in-airflow-youve-not-seen-before-058e3cb91ae0`](https://towardsdatascience.com/3-surprising-use-cases-for-branching-in-airflow-youve-not-seen-before-058e3cb91ae0)

## 简介

你有多经常在编写数据管道时，希望可以做一些*条件性的*事情？只有当一组条件满足时才会发生的事情？

希望不是那么频繁！[Airflow](https://www.getorchestra.io/blog/airflow-added-as-connecto)通过 AirflowBranchPython 操作符支持这种类型的功能。许多其他工作流[Orchestra](https://getorchestra.io)工具也效仿了这一做法。Prefect 有[条件流程](https://discourse.prefect.io/t/how-can-i-build-conditional-logic-within-a-flow/61)，Dagster 有[动态输出](https://discuss.dagster.io/t/16757774/i-have-a-graph-with-conditional-branching-the-conditional-br)，而在 Orchestra 中，我们根据状态促进分支。

这引出了最重要的一个问题：为什么？

为什么还要去烦恼分支，从而使你的管道比必要的更复杂呢？我们会看到实际上有一些相当令人难以置信的应用场景，尤其是对于那些寻求在生活中实现更多自动化的朋友们。

## Airflow 中分支的一个快速示例

在深入使用案例之前，我们将使用以下代码作为参考，以便我们能够理解分支在实际中的工作方式。

```py
from airflow import DAG
from airflow.operators.dummy import DummyOperator
from airflow.operators.python import BranchPythonOperator
from datetime import datetime

def choose_branch(**kwargs):
    value = kwargs['ti'].xcom_pull(task_ids='check_value')
    if value &gt; 10:
        return 'path_a'
    else:
        return 'path_b'

default_args = {
    'owner': 'airflow',
    'start_date': datetime(2023, 1, 1),
    'retries': 1,
}

dag = DAG('example_branching', default_args=default_args, schedule_interval='@daily')

start = DummyOperator(task_id='start', dag=dag)

check_value = PythonOperator(
    task_id='check_value',
    python_callable=lambda: 15,  # Example condition value
    dag=dag
)

branch_task = BranchPythonOperator(
    task_id='branch_task',
    provide_context=True,
    python_callable=choose_branch,
    dag=dag,
)

path_a = DummyOperator(task_id='path_a', dag=dag)
path_b = DummyOperator(task_id='path_b', dag=dag)

end = DummyOperator(task_id='end', dag=dag)

start &gt;&gt; check_value &gt;&gt; branch_task &gt;&gt; [path_a, path_b] &gt;&gt; end
```

`choose_branch`按钮函数返回的值取决于存储在[xcom](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/xcoms.html)（任务的一个临时数据存储）中的任务值。

`branch_task`实际上是一个独立任务，它调用一个 Python 可调用函数（在这个例子中是`choose_branch`函数）。通过指定变量`path_a`和`path_b`，并将这些作为可能的输出以数组格式添加到 branch_task 中，Airflow 知道如何根据分支逻辑进行分支。

## 自动化模型训练和部署

分支在机器学习和数据科学领域是非常强大的。

假设你有一个需要每周训练的机器学习模型，因为每周你都会收到新的数据。

你可能不会希望每周都将该模型部署到生产环境中。你只会希望在训练后进行严格的测试；至少，满足一些准确度基准。

## 数据死信队列

在更广泛的软件工程领域，特别是在流和事件驱动架构中，我们有[死信队列](https://en.wikipedia.org/wiki/Dead_letter_queue)的概念。

这些是无法处理的事件数据存储。

在数据中，我们没有这种等效的东西。格式错误或不符合正确模式的数据库数据简单地停留在原地，无法被处理，可能会引发问题。

分支可以用来识别未能处理的数据文件。如果数据质量检查失败或文件未能处理，可以引入分支将文件路径记录到临时表中。

在下一次数据摄取作业之前，数据管道应该检查临时表中的未处理文件。通过使用分支来临时存储未处理文件的文件路径，数据管道可以在发生故障的情况下高效和增量地处理数据（这类似于 Spark Structured Streaming 中的[检查点概念](https://docs.databricks.com/en/structured-streaming/query-recovery.html)）。

## 动态更改资源分配

当进程因内存不足错误而失败时，这有多令人烦恼？

根据特定的错误消息添加分支可以显著提高现有系统的弹性。

例如，你的选择分支函数可能看起来像这样：

```py
def choose_branch(**kwargs):
    error_message = kwargs['ti'].xcom_pull(task_ids='check_value')
    if error_message = "Out of Memory Error":
        return 'path_a'
    else:
        return 'path_b'
```

在类似 EC2 的上下文中，你可以在重新启动之前停止进程并修改实例：

```py
import boto3

ec2 = boto3.client('ec2')

instance_id = 'i-1234567890abcdef0'
new_instance_type = 't2.large'

# Stop the instance
ec2.stop_instances(InstanceIds=[instance_id])
waiter = ec2.get_waiter('instance_stopped')
waiter.wait(InstanceIds=[instance_id])

# Modify the instance type
ec2.modify_instance_attribute(InstanceId=instance_id, InstanceType={'Value': new_instance_type})

# Start the instance
ec2.start_instances(InstanceIds=[instance_id])
```

整个 DAG 看起来像：

```py
path_a = DummyOperator
path_b = RestartAndResizeEC2InstanceAndRunTask
run_task &gt;&gt; branch_task &gt;&gt; [path_a, path_b] &gt;&gt; end
```

为了加分，你甚至可以将这个模式包装在 Python 装饰器中，从而在任务本身中实现带有条件/分支实例管理的自动重试！

## 结论

分支和条件性是许多工作流编排工具的强大功能。随着机器学习和生成式 AI 成为中心舞台，数据团队将增加对这些流程自动化的关注。

许多这些进程都需要分支。理解模型部署和监控生命周期不是确定性的，而分支是确保此过程可以自动化的关键。

同样，机器学习模型和微调作业需要不同数量的计算和资源。根据接收到的数据，数据管道应该能够实时适应，提供相关服务，即使自动扩展不是选项。

至少，数据团队应该了解这些功能以及它们对机器学习和 AI 的重要性！🚀
