# 使用 GitHub Action 通过 CICD 基准测试 Pytest

> 原文：[`towardsdatascience.com/benchmarking-pytest-with-cicd-using-github-action-17af32b4a30b`](https://towardsdatascience.com/benchmarking-pytest-with-cicd-using-github-action-17af32b4a30b)

![由 Unsplash 上的 Lucas Santos 拍摄的照片](img/4c0fe396ab3b2284955afa38e8027b3b.png)

由[Lucas Santos](https://unsplash.com/@_staticvoid?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

“你的代码运行慢”这句话说起来容易，但要找出代码中哪一部分运行慢，以及“慢”到什么程度，则需要大量的试验和错误以及测试。一旦找到了代码的瓶颈，它是否能够很好地与 100 倍或 1000 倍更大的输入相匹配，并且结果在 10 次迭代中平均？

> 这就是 pytest-benchmark 派上用场的地方

补充单元测试的理念，即测试单个单元或代码库的小部分，我们可以在此基础上扩展，并使用`pytest-benchmark`轻松测量代码性能。

本文将涉及如何设置、运行和解释`pytest-benchmark`的基准时间结果。为了在项目中正确实施基准测试，高级部分还涉及如何**比较运行间的基准时间结果**，并在失败某些阈值时拒绝提交，以及如何**在箱线图和折线图中存储和查看历史基准时间结果**！

> [**10 分钟内使用标记、模拟和固定装置的 pytest**](https://towardsdatascience.com/pytest-with-marking-mocking-and-fixtures-in-10-minutes-678d7ccd2f70)

## 目录

+   [设置 pytest-benchmark](https://medium.com/p/17af32b4a30b/#631f)

+   [测试的结构](https://medium.com/p/17af32b4a30b/#a2e3)

+   [运行 pytest-benchmark](https://medium.com/p/17af32b4a30b/#c752)

+   [高级：使用 GitHub Action 比较之前的运行](https://medium.com/p/17af32b4a30b/#317b)

+   [高级：使用 GitHub Action 可视化历史运行](https://medium.com/p/17af32b4a30b/#fed9)

* * *

## 设置 pytest-benchmark

这可以在终端上简单地通过 `pip install pytest-benchmark` 来完成。

为了启用额外的功能，例如可视化基准结果，我们可以执行`pip install 'pytest-benchmark[histogram]'`来安装所需的额外包。

* * *

## 测试的结构

> 类似于 pytest，增加了`benchmark`固定装置

在正式定义中，**固定装置**是可重复使用的组件，用于设置或拆除代码、控制资源生命周期或参数化测试。用通俗易懂的话来说，固定装置被用作*测试函数的参数*，pytest 在运行时插入该参数。

安装后，关键字`benchmark`作为 pytest 固定装置可用。可以通过提供目标函数和传入函数的参数来进行基准测试。单元测试结构的惯例仍然适用，测试文件和测试函数必须以前缀`test_`开头。

* * *

在我们的示例中，让我们测试斐波那契数列的计时，并比较启用或禁用缓存的情况。以下代码将位于源文件中：

```py
from functools import lru_cache

def fibonacci(n):
    return n if n <= 1 else fibonacci(n - 1) + fibonacci(n - 2)

@lru_cache
def fibonacci_cache(n):
    return n if n <= 1 else fibonacci_cache(n - 1) + fibonacci_cache(n - 2)
```

为了进行基准测试，我们将提供目标函数（`fibonacci` 和 `fibonacci_cache`）和参数（在这种情况下 `n=10`）。

对于更多调整，您还可以指定迭代次数（每轮）和运行的轮数！默认情况下，迭代次数和轮数为 1，这可能是结论性的或不一致的。在下面的示例中，我们将迭代次数和轮数设置为 5。

```py
def test_fibonacci_10(benchmark):
    benchmark.pedantic(fibonacci, args=[10], iterations=5, rounds=5)

def test_fibonacci_cache_10(benchmark):
    benchmark.pedantic(fibonacci_cache, args=[10], iterations=5, rounds=5)
```

* * *

## 运行 pytest-benchmark

> 类似于 pytest，并增加了 pytest-benchmark 选项

运行命令类似于运行常规 pytest，可以使用 `pytest tests` 调用，假设您的测试文件存储在 `tests` 目录中。

![图 1：基准测试结果 - 图像由作者提供](img/be99264037345ee62b4f6073331c9df2.png)

图 1：基准测试结果 – 图像由作者提供

结果按运行的最小耗时升序排序。对于每一列，最佳时间将用绿色字体显示，最差时间将用红色字体显示。默认情况下，时间以纳秒（e-09）为单位，括号中的数字表示与最快运行时间的倍数。

例如在图 1 中，查看最小耗时列，使用缓存运行 Fibonacci 大约需要 50 纳秒，而没有缓存则需要大约 10k 纳秒，这是 50 纳秒的 211 倍。这个结果也是预期的，因为缓存会导致时间上的改进。

* * *

可以将更多自定义选项附加到命令中，例如

+   `--benchmark-enable` 或 `--benchmark-disable`：运行所有测试，但分别启用或禁用计时基准测试（**注意**：如果同时指定，启用选项将覆盖禁用选项）

+   `--benchmark-only` 或 `--benchmark-skip`：分别只运行基准测试或只运行非基准测试

+   `--benchmark-save=NAME` 或 `--benchmark-autosave`：将基准数据保存到 `.benchmarks` 文件夹中，带有或不带有名称指定，包含测试的统计数据

+   `--benchmark-save-data`：如果保存基准数据，则保存有关单个运行时间的附加信息

+   `--benchmark-sort=COL`：排序的列，默认为 `min`

![图 2：比较基准测试结果与之前的运行 - 图像由作者提供](img/01196d20ccf75197853c503050513884.png)

图 2：比较基准测试结果与之前的运行 – 图像由作者提供

+   `--benchmark-compare`：如果保存了基准数据，则比较之前的运行与当前的运行（参见图 2）

![图 3：基准测试结果的直方图 - 图像由作者提供](img/198046fc46c5def0888fd6a98ddd2176.png)

图 3：基准测试结果的直方图 – 图像由作者提供

+   `--benchmark-histogram`：绘制当前运行的箱线图，以可视化运行时间的分布（参见图 3）

* * *

恭喜，现在你已经成功运行了基准测试，可以运行带有计时和**发现瓶颈**的单元测试！你还可以改变输入大小来测试代码是否**可扩展**。

现在，如果每个人都勤奋地在提交代码之前运行单元测试和基准测试，那将是最好的情况。但在现实中，这种情况并不常见。因此，测试和基准测试工作流程应该是：

+   **自动化**：如果代码测试失败，自动拒绝代码

+   **可操作**：知道如果任何测试失败，应该修复哪些代码

+   **直观**：测试结果应该是可理解的

> 基准测试只有在自动化、可操作和直观的情况下才有用！

将测试工作流程集成到 GitHub Action 中允许以自动化和可操作的方式运行测试。已经有一些动作实现了这一点：

+   [github-action-benchmark](https://github.com/benchmark-action/github-action-benchmark/tree/master)（将在后续章节中使用）

+   [github-action-pull-request-benchmark](https://github.com/openpgpjs/github-action-pull-request-benchmark)

+   [pytest-benchmark-commenter](https://github.com/nils-braun/pytest-benchmark-commenter)

不同的 GitHub Action 以不同的方式实现基准测试。我发现第一个最适合我的用例——即比较之前的运行，并在必要时拒绝拉取请求（*自动化*），将运行结果附加到提交（*可操作*），以及可视化历史运行（*直观*）。

我拥有的最后一个 GitHub Action 文件[在这里](https://github.com/kayjan/bigtree/blob/master/.github/workflows/codecov.yml)，在接下来的几节中，我将突出显示文件的相关部分，因为工作流程还具有其他功能，例如代码覆盖率报告，但这不是本文的范围。

* * *

## 将先前运行与 GitHub Action 进行比较

> 流程 1：与缓存中的先前工作代码进行比较

```py
jobs:
  codecov:
    ...
    steps:
      ...
      - name: Clear previous benchmark report
        if: ${{ github.event_name == 'push' }}
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh cache delete ${{ runner.os }}-benchmark --repo kayjan/bigtree
        continue-on-error: true
      - name: Download previous benchmark report
        uses: actions/cache@v4
        with:
          path: ./cache
          key: ${{ runner.os }}-benchmark
      - name: Store benchmark report
        uses: benchmark-action/github-action-benchmark@v1
        with:
          tool: "pytest"
          output-file-path: output.json
          external-data-json-path: ./cache/benchmark-data.json
          github-token: ${{ secrets.GITHUB_TOKEN }}
          comment-always: true
          fail-on-alert: true
          summary-always: true
```

在第一个流程中，对于每个**拉取请求**，我将下载最新的工作基准测试结果并比较计时。默认情况下，阈值是 200%，这意味着如果计时超过之前基准测试结果的 2 倍以上，将触发警报和失败。基准测试计时结果也将作为注释包含在设置`comment-always`为`true`的提交中。

随后，对于每次将拉取请求合并到主分支的操作，我将删除现有的缓存并保存基准测试结果的新缓存以供将来比较。这样做，缓存的基准测试结果会不断刷新和更新，而不是仅仅与固定的基准测试结果进行比较。需要注意的是，如果 7 天内没有访问，GitHub 会清除缓存，我还没有找到解决方案。

* * *

## 使用 GitHub Action 可视化历史运行

> 流程 2：与持久存储中的所有先前工作代码进行比较

```py
jobs:
  codecov:
    ...
    steps:
      ...
      - name: Store benchmark report (gh-pages)
        uses: benchmark-action/github-action-benchmark@v1
        with:
          tool: "pytest"
          output-file-path: output.json
          gh-repository: "github.com/kayjan/bigtree-benchmark"
          github-token: ${{ secrets.BENCHMARK_TOKEN }}
          auto-push: true
```

在第二种流程中，**每次运行测试时**，我都会将基准测试时间结果保存到持久存储中。默认情况下，它将保存到 `gh-pages` 分支以用于文档目的。对于我的用例，我需要结果保存到 `master` 分支，但这不可能，因为这是一个受保护的分支。因此，我将结果保存到了另一个仓库的 `gh-pages` 分支。

![图 4：历史运行中基准测试时间线的折线图 - 图片由作者提供](img/22d37f67611e9a617551ca5bccdf74f3.png)

图 4：历史运行中基准测试时间线的折线图 – 图片由作者提供

基准测试结果已包含在我的文档[这里](https://bigtree.readthedocs.io/en/stable/home/benchmarks/)，或者如图 4 所示，其中我修改了原始的 `index.html` 文件。原始显示将类似于[这个](https://kayjan.github.io/bigtree-benchmark/dev/bench/)。

理想情况下，基准测试的时间应该保持一致，因为随着时间的推移，运行时间不应有太大的偏差。除非进行了重大更改，那么时间应该相应地反映出来。

* * *

基准测试用于跟踪代码性能，在这种情况下，通过运行时间。对代码库的版本快照进行基准测试可以帮助发现瓶颈和改进区域，而对代码库随时间进行的基准测试可以帮助发现性能下降或提升。

希望你已经通过使用 `pytest-benchmark` 实现基准测试时间来学习更多关于单元测试的实施方法，以及如何使用 GitHub actions 使其自动化、可操作和直观！

* * *

## 相关链接

+   `pytest-benchmark` 文档：[`pytest-benchmark.readthedocs.io/`](https://pytest-benchmark.readthedocs.io/)

+   `github-action-benchmark` GitHub 项目：[`github.com/benchmark-action/github-action-benchmark`](https://github.com/benchmark-action/github-action-benchmark)
