# Python One Billion Row Challenge – From 10 Minutes to 4 Seconds

> 原文：[`towardsdatascience.com/python-one-billion-row-challenge-from-10-minutes-to-4-seconds-0718662b303e`](https://towardsdatascience.com/python-one-billion-row-challenge-from-10-minutes-to-4-seconds-0718662b303e)

![Photo by Alina Grubnyak on Unsplash](img/95dd0c8a3cf4b5a48cbb2f3e56a10312.png)

Photo by [Alina Grubnyak](https://unsplash.com/@alinnnaaaa?utm_source=medium&utm_medium=referral) on [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)

最近，关于编程语言处理和聚合[1 亿行](https://1brc.dev)数据速度的问题越来越受到关注。**Python**作为一种性能不是最好的语言，自然**没有机会**——特别是目前[表现最好的 Java 实现](https://www.morling.dev/blog/1brc-results-are-in/)只需要 1.535 秒！

挑战的[基本规则](https://1brc.dev/#rules-and-limits)是不允许使用外部库。我今天的目的是首先遵守规则，然后看看如果你使用外部库和更适合的文件格式会发生什么。

**我已经运行了所有脚本 5 次，并计算了平均值。**

至于硬件，我使用的是*16" M3 Pro Macbook Pro*，拥有 12 个 CPU 核心和 36 GB 的 RAM。如果你决定运行代码，你的结果可能会有所不同，但希望你能看到实现之间的相似百分比差异。

### Code

+   [GitHub Repo – 1 Billion Row Challenge in Python](https://github.com/darioradecic/python-1-billion-row-challenge/blob/main/data/convertToParquet.py)

* * *

## 什么是 1 亿行挑战？

1 亿行挑战（1BRC）背后的想法很简单——遍历一个包含任意温度测量的`.txt`文件，并为每个站点计算汇总统计信息（最小值、平均值和最大值）。唯一的问题是你正在处理 1 亿行数据，而且数据以未压缩的`.txt`格式存储（13.8 GB）。

数据集由我 GitHub 仓库中的`data/createMeasurements.py`脚本生成。[GitHub repo](https://github.com/darioradecic/python-1-billion-row-challenge/blob/main/data/createMeasurements.py)。我只是从[源代码](https://github.com/ifnesi/1brc#submitting)中复制了脚本，以便所有内容都在同一个地方。

生成数据集后，你将得到一个 13.8 GB 的分号分隔的文本文件，包含两列——**站点名称**和**测量值**。

在聚合过程的最后，你应该得到类似这样的结果：

![Image 1 - Sample results (image by author)](img/73139f2e07a07c0f9762dd5af0ec0745.png)

Image 1 – Sample results (image by author)

实际输出格式与不同的实现略有不同，但这是我找到的由[官方 Python 仓库](https://github.com/ifnesi/1brc#submitting)提出的格式。

你现在知道挑战是什么了，那么让我们接下来深入了解实现吧！

## 10 亿行挑战——纯 Python 实现

这是唯一一个我打算遵守挑战规则的章节。原因很简单——Python 使用其标准库根本无法与其他库竞争，整个行业都严重依赖第三方包。

### 单核实现

实现起来最简单。您通过文本文件进行遍历，并在字典中跟踪测量值。对于最小值和最大值的计算很简单，但平均值需要跟踪计数，然后除以结果。

```py
# https://github.com/ifnesi/1brc#submitting
# Modified the multiprocessing version

def process_file(file_name: str):
    result = dict()

    with open(file_name, "rb") as f:
        for line in f:
            location, measurement = line.split(b";")
            measurement = float(measurement)
            if location not in result:
                result[location] = [
                    measurement,
                    measurement,
                    measurement,
                    1,
                ]
            else:
                _result = result[location]
                if measurement < _result[0]:
                    _result[0] = measurement
                if measurement > _result[1]:
                    _result[1] = measurement
                _result[2] += measurement
                _result[3] += 1

    print("{", end="")
    for location, measurements in sorted(result.items()):
        print(
            f"{location.decode('utf8')}={measurements[0]:.1f}/{(measurements[2] / measurements[3]) if measurements[3] !=0 else 0:.1f}/{measurements[1]:.1f}",
            end=", ",
        )
    print("bb} ")

if __name__ == "__main__":
    process_file("data/measurements.txt")
```

### 多核实现

与之前相同，但现在您需要将文本文件分割成大小相等的块，并并行处理它们。在这里，您为每个块计算统计数据，然后合并结果。

```py
# Code credits: https://github.com/ifnesi/1brc#submitting

import os
import multiprocessing as mp

def get_file_chunks(
    file_name: str,
    max_cpu: int = 8,
) -> list:
    """Split flie into chunks"""
    cpu_count = min(max_cpu, mp.cpu_count())

    file_size = os.path.getsize(file_name)
    chunk_size = file_size // cpu_count

    start_end = list()
    with open(file_name, "r+b") as f:

        def is_new_line(position):
            if position == 0:
                return True
            else:
                f.seek(position - 1)
                return f.read(1) == b"n"

        def next_line(position):
            f.seek(position)
            f.readline()
            return f.tell()

        chunk_start = 0
        while chunk_start < file_size:
            chunk_end = min(file_size, chunk_start + chunk_size)

            while not is_new_line(chunk_end):
                chunk_end -= 1

            if chunk_start == chunk_end:
                chunk_end = next_line(chunk_end)

            start_end.append(
                (
                    file_name,
                    chunk_start,
                    chunk_end,
                )
            )

            chunk_start = chunk_end

    return (
        cpu_count,
        start_end,
    )

def _process_file_chunk(
    file_name: str,
    chunk_start: int,
    chunk_end: int,
) -> dict:
    """Process each file chunk in a different process"""
    result = dict()
    with open(file_name, "rb") as f:
        f.seek(chunk_start)
        for line in f:
            chunk_start += len(line)
            if chunk_start > chunk_end:
                break
            location, measurement = line.split(b";")
            measurement = float(measurement)
            if location not in result:
                result[location] = [
                    measurement,
                    measurement,
                    measurement,
                    1,
                ]  # min, max, sum, count
            else:
                _result = result[location]
                if measurement < _result[0]:
                    _result[0] = measurement
                if measurement > _result[1]:
                    _result[1] = measurement
                _result[2] += measurement
                _result[3] += 1
    return result

def process_file(
    cpu_count: int,
    start_end: list,
) -> dict:
    """Process data file"""
    with mp.Pool(cpu_count) as p:
        # Run chunks in parallel
        chunk_results = p.starmap(
            _process_file_chunk,
            start_end,
        )

    # Combine all results from all chunks
    result = dict()
    for chunk_result in chunk_results:
        for location, measurements in chunk_result.items():
            if location not in result:
                result[location] = measurements
            else:
                _result = result[location]
                if measurements[0] < _result[0]:
                    _result[0] = measurements[0]
                if measurements[1] > _result[1]:
                    _result[1] = measurements[1]
                _result[2] += measurements[2]
                _result[3] += measurements[3]

    # Print final results
    print("{", end="")
    for location, measurements in sorted(result.items()):
        print(
            f"{location.decode('utf8')}={measurements[0]:.1f}/{(measurements[2] / measurements[3]) if measurements[3] !=0 else 0:.1f}/{measurements[1]:.1f}",
            end=", ",
        )
    print("bb} ")

if __name__ == "__main__":
    cpu_count, *start_end = get_file_chunks("data/measurements.txt", max_cpu=12)
    process_file(cpu_count=cpu_count, start_end=start_end[0])
```

### PyPy 实现

在很大程度上利用了多进程实现，但使用 PyPy 而不是 CPython。这允许您为您的 Python 代码使用即时编译器。在不依赖于 CPython 扩展的所有情况下都非常出色。

```py
# Code credits: https://github.com/ifnesi/1brc#submitting

import os
import multiprocessing as mp

def get_file_chunks(
    file_name: str,
    max_cpu: int = 8,
) -> list:
    """Split flie into chunks"""
    cpu_count = min(max_cpu, mp.cpu_count())

    file_size = os.path.getsize(file_name)
    chunk_size = file_size // cpu_count

    start_end = list()
    with open(file_name, "r+b") as f:

        def is_new_line(position):
            if position == 0:
                return True
            else:
                f.seek(position - 1)
                return f.read(1) == b"n"

        def next_line(position):
            f.seek(position)
            f.readline()
            return f.tell()

        chunk_start = 0
        while chunk_start < file_size:
            chunk_end = min(file_size, chunk_start + chunk_size)

            while not is_new_line(chunk_end):
                chunk_end -= 1

            if chunk_start == chunk_end:
                chunk_end = next_line(chunk_end)

            start_end.append(
                (
                    file_name,
                    chunk_start,
                    chunk_end,
                )
            )

            chunk_start = chunk_end

    return (
        cpu_count,
        start_end,
    )

def _process_file_chunk(
    file_name: str,
    chunk_start: int,
    chunk_end: int,
    blocksize: int = 1024 * 1024,
) -> dict:
    """Process each file chunk in a different process"""
    result = dict()

    with open(file_name, "r+b") as fh:
        fh.seek(chunk_start)

        tail = b""
        location = None
        byte_count = chunk_end - chunk_start

        while byte_count > 0:
            if blocksize > byte_count:
                blocksize = byte_count
            byte_count -= blocksize

            index = 0
            data = tail + fh.read(blocksize)
            while data:
                if location is None:
                    try:
                        semicolon = data.index(b";", index)
                    except ValueError:
                        tail = data[index:]
                        break

                    location = data[index:semicolon]
                    index = semicolon + 1

                try:
                    newline = data.index(b"n", index)
                except ValueError:
                    tail = data[index:]
                    break

                value = float(data[index:newline])
                index = newline + 1

                if location not in result:
                    result[location] = [
                        value,
                        value,
                        value,
                        1,
                    ]  # min, max, sum, count
                else:
                    _result = result[location]
                    if value < _result[0]:
                        _result[0] = value
                    if value > _result[1]:
                        _result[1] = value
                    _result[2] += value
                    _result[3] += 1

                location = None

    return result

def process_file(
    cpu_count: int,
    start_end: list,
) -> dict:
    """Process data file"""
    with mp.Pool(cpu_count) as p:
        # Run chunks in parallel
        chunk_results = p.starmap(
            _process_file_chunk,
            start_end,
        )

    # Combine all results from all chunks
    result = dict()
    for chunk_result in chunk_results:
        for location, measurements in chunk_result.items():
            if location not in result:
                result[location] = measurements
            else:
                _result = result[location]
                if measurements[0] < _result[0]:
                    _result[0] = measurements[0]
                if measurements[1] > _result[1]:
                    _result[1] = measurements[1]
                _result[2] += measurements[2]
                _result[3] += measurements[3]

    # Print final results
    print("{", end="")
    for location, measurements in sorted(result.items()):
        print(
            f"{location.decode('utf-8')}={measurements[0]:.1f}/{(measurements[2] / measurements[3]) if measurements[3] !=0 else 0:.1f}/{measurements[1]:.1f}",
            end=", ",
        )
    print("bb} ")

if __name__ == "__main__":
    cpu_count, *start_end = get_file_chunks("data/measurements.txt", max_cpu=12)
    process_file(cpu_count, start_end[0])
```

### 1BRC 纯 Python 结果

至于结果，好吧，你自己看看：

![图像 2 - 纯 Python 实现结果（作者提供）](img/ea107336a87c2518a3f685ff8429df31.png)

图像 2 - 纯 Python 实现结果（作者提供）

这基本上就是你可以从 Python 的标准库中榨取的一切。即使是 PyPy 实现，也比最快的 Java 实现慢 11 倍以上。所以，Python 在不久的将来不会在任何速度竞赛中获胜。

## 加速——使用第三方 Python 库

但如果你依赖第三方库呢？我之前说过，现在再说一次——这是违反比赛规则的——但此时我已经超越了这一点。我只想让它运行得更快。无论如何，我的日常工作不会有人限制我使用 Python 的标准库。

### Pandas

任何 Python 数据专业人士都必须了解的数据分析库。虽然不是最快的，但拥有远超其他库的生态系统。我在读取文本文件时使用了 Pandas 2.2.2 和 PyArrow 引擎。

```py
import pandas as pd

df = (
    pd.read_csv("data/measurements.txt", sep=";", header=None, names=["station_name", "measurement"], engine="pyarrow")
        .groupby("station_name")
        .agg(["min", "mean", "max"])
)
df.columns = df.columns.get_level_values(level=1)
df = df.reset_index()
df.columns = ["station_name", "min_measurement", "mean_measurement", "max_measurement"]
df = df.sort_values("station_name")

print("{", end="")
for row in df.itertuples(index=False):
    print(
        f"{row.station_name}={row.min_measurement:.1f}/{row.mean_measurement:.1f}/{row.max_measurement:.1f}",
        end=", "
    )
print("bb} ")
```

### Dask

几乎与 Pandas 的 API 完全相同，但它是惰性评估的。您可以使用 Dask 在本地跨 CPU 核心或跨集群上的机器扩展 Pandas 代码。

```py
import dask.dataframe as dd

df = (
    dd.read_csv("data/measurements.txt", sep=";", header=None, names=["station_name", "measurement"], engine="pyarrow")
        .groupby("station_name")
        .agg(["min", "mean", "max"])
        .compute()
)

df.columns = df.columns.get_level_values(level=1)
df = df.reset_index()
df.columns = ["station_name", "min_measurement", "mean_measurement", "max_measurement"]
df = df.sort_values("station_name")

print("{", end="")
for row in df.itertuples(index=False):
    print(
        f"{row.station_name}={row.min_measurement:.1f}/{row.mean_measurement:.1f}/{row.max_measurement:.1f}",
        end=", "
    )
print("bb} ")
```

### Polars

与 Pandas 类似，但有一个用 Rust 编写的多线程查询引擎，并提供了操作顺序优化。[我之前已经写过关于它](https://medium.com/towards-data-science/pandas-vs-polars-time-to-switch-932d62e7e829)。

```py
# Code credits: https://github.com/ifnesi/1brc#submitting

import polars as pl

df = (
    pl.scan_csv("data/measurements.txt", separator=";", has_header=False, with_column_names=lambda cols: ["station_name", "measurement"])
        .group_by("station_name")
        .agg(
            pl.min("measurement").alias("min_measurement"),
            pl.mean("measurement").alias("mean_measurement"),
            pl.max("measurement").alias("max_measurement")
        )
        .sort("station_name")
        .collect(streaming=True)
)

print("{", end="")
for row in df.iter_rows():
    print(
        f"{row[0]}={row[1]:.1f}/{row[2]:.1f}/{row[3]:.1f}", 
        end=", "
    )
print("bb} ")
```

### **DuckDB**

开源、嵌入式、进程内、关系型 OLAP 数据库管理系统，通常比 Pandas 快几个数量级。您可以从 shell 或超过 10 种不同的编程语言中使用它。在大多数情况下，您可以选择传统的分析接口或 SQL 接口。[我之前已经写过关于它](https://medium.com/codex/this-pandas-alternative-is-350x-faster-when-processing-100-million-rows-3f6ff992182d)。

```py
 import duckdb

with duckdb.connect() as conn:
    data = conn.sql("""
        select
            station_name,
            min(measurement) as min_measurement,
            cast(avg(measurement) as decimal(8, 1)) as mean_measurement,
            max(measurement) as max_measurement
        from read_csv(
            'data/measurements.txt',
            header=false,
            columns={'station_name': 'varchar', 'measurement': 'decimal(8, 1)'},
            delim=';',
            parallel=true
        )
        group by station_name
        order by station_name
    """)

    print("{", end="")
    for row in sorted(data.fetchall()):
        print(
            f"{row[0]}={row[1]}/{row[2]}/{row[3]}",
            end=", ",
        )
    print("bb} ")
```

### 1BRC 第三方库结果

结果很有趣，至少可以说：

![Image 3 - Python 数据分析库运行结果（作者提供）](img/8374d9f3a3f2a8667e3033e6a3754b67.png)

Image 3 – Python 数据分析库运行结果（作者提供）

Pandas 很慢——这并不令人惊讶。Dask 提供的性能几乎与多核 Python 实现相同，但代码量少了大约 100 行。Polars 和 DuckDB 将运行时间缩短到 10 秒以下，这很令人印象深刻！

## 进一步探索——放弃.txt 使用.parquet

我们还可以通过改变数据文件格式来获得一点性能提升，这可以通过`data/convertToParquet.py`文件实现，该文件位于[repo](https://github.com/darioradecic/python-1-billion-row-challenge/blob/main/data/convertToParquet.py)中。

策略是将未压缩和未优化的 13.8 GB 文本数据转换为压缩和列式存储的 2.51 GB [Parquet](https://towardsdatascience.com/csv-files-for-storage-no-thanks-theres-a-better-option-72c78a414d1d)文件。

库保持不变，所以没有必要再次解释它们。我只会提供源代码：

### Pandas

```py
import pandas as pd

df = (
    pd.read_parquet("data/measurements.parquet", engine="pyarrow")
        .groupby("station_name")
        .agg(["min", "mean", "max"])
)
df.columns = df.columns.get_level_values(level=1)
df = df.reset_index()
df.columns = ["station_name", "min_measurement", "mean_measurement", "max_measurement"]
df = df.sort_values("station_name")

print("{", end="")
for row in df.itertuples(index=False):
    print(
        f"{row.station_name}={row.min_measurement:.1f}/{row.mean_measurement:.1f}/{row.max_measurement:.1f}",
        end=", "
    )
print("bb} ")
```

### Dask

```py
import dask.dataframe as dd

df = (
    dd.read_parquet("data/measurements.parquet")
        .groupby("station_name")
        .agg(["min", "mean", "max"])
        .compute()
)

df.columns = df.columns.get_level_values(level=1)
df = df.reset_index()
df.columns = ["station_name", "min_measurement", "mean_measurement", "max_measurement"]
df = df.sort_values("station_name")

print("{", end="")
for row in df.itertuples(index=False):
    print(
        f"{row.station_name}={row.min_measurement:.1f}/{row.mean_measurement:.1f}/{row.max_measurement:.1f}",
        end=", "
    )
print("bb} ")
```

### Polars

```py
import polars as pl

df = (
    pl.scan_parquet("data/measurements.parquet")
        .group_by("station_name")
        .agg(
            pl.min("measurement").alias("min_measurement"),
            pl.mean("measurement").alias("mean_measurement"),
            pl.max("measurement").alias("max_measurement")
        )
        .sort("station_name")
        .collect(streaming=True)
)

print("{", end="")
for row in df.iter_rows():
    print(
        f"{row[0]}={row[1]:.1f}/{row[2]:.1f}/{row[3]:.1f}", 
        end=", "
    )
print("bb} ")
```

### DuckDB

```py
import duckdb

with duckdb.connect() as conn:
    data = conn.sql("""
        select
            station_name,
            min(measurement) as min_measurement,
            cast(avg(measurement) as decimal(8, 1)) as mean_measurement,
            max(measurement) as max_measurement
        from parquet_scan('data/measurements.parquet')
        group by station_name
        order by station_name
    """)

    print("{", end="")
    for row in sorted(data.fetchall()):
        print(
            f"{row[0]}={row[1]}/{row[2]}/{row[3]}",
            end=", ",
        )
    print("bb} ")
```

### 1BRC with Parquet Results

看起来我们有一个明显的赢家：

![Image 4- Parquet 格式数据分析库运行结果（作者提供）](img/e9d4c464bf173ad639c8638f25f4a1b3.png)

Image 4- Parquet 格式数据分析库运行结果（作者提供）

DuckDB 在 Parquet 文件格式上的实现将运行时间缩短到 4 秒以下！它仍然比最快的 Java 实现（在`.txt`上）慢约 2.5 倍，但这已经值得高兴了。

* * *

## 结论

如果要从这篇文章中记住一个可视化，那一定是以下这个：

![Image 5 - 所有方法的平均运行结果（作者提供）](img/96ee877a128ec08ab036cf3cb89cd492.png)

Image 5 – 所有方法的平均运行结果（作者提供）

当然，只有前三列遵循官方比赛规则，但我不在乎。速度就是速度。在爱情和 Python 性能优化中，一切皆有可能。

Python 永远不会像 Java 或其他编译语言那样快——这是事实。你必须回答的问题是*多快才算足够快*。对我来说，处理 10 亿行数据少于 4 秒已经远远低于这个标准。

*你对 1 亿行挑战有什么看法？你成功实现了一个更快的解决方案吗？* 在下面的评论部分告诉我。

**阅读下一篇文章：**

> [**DuckDB 和 AWS – 如何在 1 分钟内聚合 1000 万行数据**](https://towardsdatascience.com/duckdb-and-aws-how-to-aggregate-100-million-rows-in-1-minute-3634eef06b79)
