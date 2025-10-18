# Python 的并行范式转变

> 原文：[`towardsdatascience.com/pythons-parallel-paradigm-shift-2bb40d3c2dd0`](https://towardsdatascience.com/pythons-parallel-paradigm-shift-2bb40d3c2dd0)

### 发生了什么？

Python 最受期待的变更之一（移除 GIL – 见 PEP 703）现在可以测试了。当前 Python 的预发布版本（3.13.0b4）在构建时使用 `--disable-gil` 标志时，具有禁用全局解释器锁的实验性支持。带有此标志构建的 Python 也被称为 **`free-threaded`** 版本的 Python。

> **注意：这项工作仍在进行中，因此可能会出现错误。不要在生产系统上使用此版本。**

在这篇文章中，我将带你了解如何构建这个版本的 Python，并展示一些启用和未启用 GIL 的代码示例，以查看它对运行时间的影响。

### 这为什么很重要？

一句话，**“性能”。**

由于免费线程执行可以同时使用系统上的所有可用核心，代码通常会运行得更快。作为数据科学家和机器学习或数据工程师，这不仅适用于你的代码，也适用于构建你依赖的系统、框架和库的代码。

许多机器学习和数据科学任务都是 CPU 密集型的，尤其是在模型训练和数据预处理期间。移除 GIL 可能会显著提高这些 CPU 密集型任务的性能。

Python 中许多流行的机器学习和数据科学库（如 NumPy、Dask、Pandas、Scikit-learn）面临限制，因为它们不得不绕过 GIL。其移除可能导致：-

+   这些库的简化和可能更有效的实现

+   现有库中的新优化机会

+   开发能够充分利用并行处理的新库

### 预备条件

除非你能找到已经构建了无全局解释器锁（GIL）版本的 Python 并使其可用的人，否则你将不得不自己构建它。

别担心，它没有听起来那么复杂。

由于在基于 Linux 的系统上构建软件要容易得多，而我使用的是 Windows，所以我选择首先安装 WSL2 Ubuntu。

如果你以前从未这样做过，我编写了一份指南，你可以通过以下链接阅读：如何构建免费线程 Python

> [**为 Windows 安装 WSL2 Ubuntu**](https://blog.stackademic.com/installing-wsl2-ubuntu-for-windows-81122c551bc2)

### 构建并安装免费线程 Python

按照以下步骤操作。

**1/ 选择你的 Python 版本**

据我所知，所有预发布 3.13 版本都允许你使用禁用 GIL 的标志进行构建。这包括 3.13.0b1、3.13.0b2、3.13.0b3 和 3.13.0b4。可能还有其他版本。

我选择使用最新的 3.13.0b4 版本。

要下载它，请点击

> [**Python 源代码发布**](https://www.python.org/downloads/source/)

你应该会看到一个类似的屏幕。

![来自 python.org 网站的图片](img/fa50e8841661a26d80fb694eb162a3cb.png)

来自 python.org 网站的图片

点击你想要下载到系统中的版本。我使用了 3.13.0b4 版本的 gzip 源 tarball。

**2/ 创建一个目录来存放你的构建文件。**

我通常在我的 Ubuntu 系统上的**projects**目录中存放我正在进行的工程。

```py
$ cd
$ mkdir projects
```

**3/ 将下载的 Python tarball 文件复制到你的项目目录并解压。**

```py
$ cd ~/projects
$ # copy tarball either via bash, DOS CMD Line or 
$ # manually to projects folder 
$ #
$ tar xzf Python-3.13.0b4.tgz
```

**4/ 安装预构建依赖项**

```py
$ # The above tar command will have created this folder
$ cd ~/projects/Python-3.13.0b4
$ # Install dependencies
$  sudo apt install build-essential zlib1g-dev libncurses5-dev libgdbm-dev libnss3-dev libssl-dev libsqlite3-dev libreadline-dev libffi-dev wget libbz2-dev
```

**5/ 配置禁用 GIL 选项**

```py
$  ./configure --disable-gil
```

**6/ 构建 Python 并安装**

```py
$ make
$ sudo make install
```

**7/ 确认构建是否正常工作**

![作者提供的图片](img/e9e699118ff37295eff5270e56181992.png)

作者提供的图片

### 设置开发环境

让我们设置一个使用我们新 Python 版本的开发环境。我使用 conda 来做这件事，但使用你最舒服的工具。

```py
$ # The python version below is just a place-holder
$ # We'll change that soon
$ #
$ conda create -n gil_free_python python=3.11
$ conda activate gil_free_python
$ # get rid of the 3.11 version
$ conda remove python

Channels:
 - defaults
 - conda-forge
Platform: linux-64
Collecting package metadata (repodata.json): done
Solving environment: done
## Package Plan ##
  environment location: /home/tom/miniconda3/envs/gil_free_python
  removed specs:
    - python

The following packages will be REMOVED:
  bzip2-1.0.8-h5eee18b_6
  ld_impl_linux-64-2.38-h1181459_1
  libffi-3.4.4-h6a678d5_1
  libstdcxx-ng-11.2.0-h1234567_1
  libuuid-1.41.5-h5eee18b_0
  ncurses-6.4-h6a678d5_0
  pip-24.0-py311h06a4308_0
  python-3.11.9-h955ad1f_0
  readline-8.2-h5eee18b_0
  setuptools-69.5.1-py311h06a4308_0
  sqlite-3.45.3-h5eee18b_0
  tk-8.6.14-h39e8969_0
  tzdata-2024a-h04d1e81_0
  wheel-0.43.0-py311h06a4308_0
  xz-5.4.6-h5eee18b_1
  zlib-1.2.13-h5eee18b_1

Proceed ([y]/n)? y
Preparing transaction: done
$
$ # now link to the new 3.13  version
$ ln -s /usr/local/bin/python3.13 $CONDA_PREFIX/bin/python
$ python --version

Python 3.13.0b4 
```

我们刚刚构建的 Python 版本允许你传递一些实现特定的标志，这些标志控制 Python 的运行方式。要查看这些标志，请运行以下命令。

```py
$ python --help-xoptions

The following implementation-specific options are available:
-X cpu_count=N: override the return value of os.cpu_count();
         -X cpu_count=default cancels overriding; also PYTHON_CPU_COUNT
-X dev : enable Python Development Mode; also PYTHONDEVMODE
-X faulthandler: dump the Python traceback on fatal errors;
         also PYTHONFAULTHANDLER
-X frozen_modules=[on|off]: whether to use frozen modules; the default is "on"
         for installed Python and "off" for a local build;
         also PYTHON_FROZEN_MODULES
-X gil=[0|1]: enable (1) or disable (0) the GIL; also PYTHON_GIL
-X importtime: show how long each import takes; also PYTHONPROFILEIMPORTTIME
-X int_max_str_digits=N: limit the size of int<->str conversions;
         0 disables the limit; also PYTHONINTMAXSTRDIGITS
-X no_debug_ranges: don't include extra location information in code objects;
         also PYTHONNODEBUGRANGES
-X perf: support the Linux "perf" profiler; also PYTHONPERFSUPPORT=1
-X pycache_prefix=PATH: write .pyc files to a parallel tree instead of to the
         code tree; also PYTHONPYCACHEPREFIX
-X showrefcount: output the total reference count and number of used
         memory blocks when the program finishes or after each statement in
         the interactive interpreter; only works on debug builds
-X tracemalloc[=N]: trace Python memory allocations; N sets a traceback limit
         of N frames (default: 1); also PYTHONTRACEMALLOC=N
-X utf8[=0|1]: enable (1) or disable (0) UTF-8 mode; also PYTHONUTF8
-X warn_default_encoding: enable opt-in EncodingWarning for 'encoding=None';
         also PYTHONWARNDEFAULTENCODING
```

我们感兴趣的是这个。

+   -X gil=[0|1]: 启用（1）或禁用（0）全局解释器锁（GIL）；也称为 PYTHON_GIL

### 测试无 GIL 的 Python

为了测试，我们将创建一些多线程和多进程的 Python 脚本，使用上述标志运行它们，并指定 Python 是否使用 GIL。

**示例 Python 脚本 1**

我们的第一个脚本只是做一些计算来找到素数。

```py
import threading
import time
import multiprocessing

def is_prime(n):
    """Check if a number is prime."""
    if n < 2:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True

def find_primes(start, end):
    """Find all prime numbers in the given range."""
    primes = []
    for num in range(start, end + 1):
        if is_prime(num):
            primes.append(num)
    return primes

def worker(worker_id, start, end):
    """Worker function to find primes in a specific range."""
    print(f"Worker {worker_id} starting")
    primes = find_primes(start, end)
    print(f"Worker {worker_id} found {len(primes)} primes")

def main():
    """Main function to coordinate the multi-threaded prime search."""
    start_time = time.time()

    # Get the number of CPU cores
    num_cores = multiprocessing.cpu_count()
    print(f"Number of CPU cores: {num_cores}")

    # Define the range for prime search
    total_range = 2_000_000
    chunk_size = total_range // num_cores

    threads = []
    # Create and start threads equal to the number of cores
    for i in range(num_cores):
        start = i * chunk_size + 1
        end = (i + 1) * chunk_size if i < num_cores - 1 else total_range
        thread = threading.Thread(target=worker, args=(i, start, end))
        threads.append(thread)
        thread.start()

    # Wait for all threads to complete
    for thread in threads:
        thread.join()

    # Calculate and print the total execution time
    end_time = time.time()
    total_time = end_time - start_time
    print(f"All workers completed in {total_time:.2f} seconds")

if __name__ == "__main__":
    main()
```

`is_prime`函数检查给定的数字是否为素数。

`find_primes`函数在给定的范围内找到所有的素数。

`worker`函数是每个线程的目标，寻找特定范围内的素数。

`main`函数协调多线程素数搜索：

+   它将总范围划分为与系统核心数相对应的块数（在我的情况下是 32）。

+   创建并启动 32 个线程，每个线程搜索范围的一小部分。

+   等待所有线程完成。

+   计算并打印总执行时间。

**计时结果**

```py
$ # GIL_ENABLED
$ #
$ python -X gil=1 pytest.py

Number of CPU cores: 32
Worker 0 starting
Worker 1 starting
Worker 2 starting
Worker 3 starting
Worker 4 starting
Worker 5 starting
Worker 0 found 6275 primes
Worker 6 starting
Worker 7 starting
Worker 8 starting
Worker 1 found 5459 primes
Worker 3 found 5080 primes
...
...
Worker 31 starting
Worker 10 found 4640 primes
Worker 16 found 4501 primes
Worker 23 found 4403 primes
...
...
Worker 22 found 4439 primes
Worker 30 found 4338 primes
Worker 29 found 4345 primes
Worker 27 found 4346 primes
Worker 28 found 4338 primes
Worker 31 found 4304 primes

All workers completed in 5.63 seconds
```

```py
$ # GIL_DISABLED
$ #
$ python -X gil=0 pytest.py

Number of CPU cores: 32
Worker 0 starting
Worker 1 starting
Worker 2 starting
...
...
Worker 29 starting
Worker 30 starting
Worker 31 starting
Worker 0 found 6275 primes
Worker 1 found 5459 primes
Worker 2 found 5230 primes
...
...
Worker 26 found 4377 primes
Worker 29 found 4345 primes
Worker 30 found 4338 primes
Worker 25 found 4346 primes
Worker 28 found 4338 primes
Worker 31 found 4304 primes

All workers completed in 0.48 seconds
```

好的，这很令人印象深刻。如果我的数学计算正确，无 GIL 版本比 GIL 版本表现……好得多！

**示例 Python 脚本 2**

在这个例子中，我们将使用 concurrent.futures 模型同时读取多个文本文件，并计算并显示每个文件中的行数和单词数。

在我们这样做之前，我们需要一些数据文件来处理。我使用了**`faker`**库来做这件事。它只是将 100 万个随机、无意义的句子分别写入 20 个单独的文本文件中。

**注意**：你需要使用 pip 安装 faker，但在这个过程中也会安装 Python 3.12，所以请确保在不同于 Python 3.13 版本的环境中安装它。

这是创建文件的代码。

```py
$ # create a data folder to hold the data files
$ cd ~/projects
$ mkdir data
```

```py
# create 20 files each containing 1,000,000 randomly made up
# sentences using the faker library
#
from faker import Faker
import random
import concurrent.futures
import time

def generate_sample_file(filename, num_sentences=1000000):
    start_time = time.time()
    fake = Faker()

    sentences = [fake.sentence(nb_words=random.randint(5, 15)) for _ in range(num_sentences)]

    with open(filename, 'w') as file:
        file.write('n'.join(sentences))

    return filename, end_time - start_time

def main():
    num_files = 20
    max_workers = 10  # Number of concurrent workers

    with concurrent.futures.ThreadPoolExecutor(max_workers=max_workers) as executor:
        # Create a list of future objects
        futures = [executor.submit(generate_sample_file, f"./data/file_{i}.txt") for i in range(1, num_files + 1)]

        # Process results as they complete
        for future in concurrent.futures.as_completed(futures):
            try:
                filename, duration = future.result()
                print(f"Generated {filename} in {duration:.2f} seconds")
            except Exception as exc:
                print(f'An exception occurred: {exc}')

if __name__ == "__main__":
    main()
```

这里是一个创建的第一个文件部分的示例。

```py
$ sed 10q file_1.txt

Remember build raise get section leader accept.
His call read act opportunity for imagine full if build.
Any contain book south note describe.
Pull law seven wind add.
Test most material gas likely military arm wife mouth his.
Ability affect fire personal choose thing law heavy rock have.
How hospital check.
According choose pressure sell support.
Relate rule article address writer sense character these.
Fly traditional same us teacher manage develop either seven.
```

好的，现在来看读取和处理文件的代码。

```py
import concurrent.futures
import os
import time

def process_file(filename):
    """
    Process a single file, returning its line count and word count.
    """
    try:
        with open(filename, 'r') as file:
            content = file.read()
            lines = content.split('n')
            words = content.split()
            return filename, len(lines), len(words)
    except Exception as e:
        return filename, -1, -1  # Return -1 for both counts if there's an error

def main():
    start_time = time.time()  # Start the timer

    # List to hold our files
    files = [f"./data/file_{i}.txt" for i in range(1, 21)]  # Assumes 20 files named file_1.txt to file_20.txt

    # Use a ThreadPoolExecutor to process files in parallel
    with concurrent.futures.ThreadPoolExecutor(max_workers=10) as executor:
        # Submit all file processing tasks
        future_to_file = {executor.submit(process_file, file): file for file in files}

        # Process results as they complete
        for future in concurrent.futures.as_completed(future_to_file):
            file = future_to_file[future]
            try:
                filename, line_count, word_count = future.result()
                if line_count == -1:
                    print(f"Error processing {filename}")
                else:
                    print(f"{filename}: {line_count} lines, {word_count} words")
            except Exception as exc:
                print(f'{file} generated an exception: {exc}')

    end_time = time.time()  # End the timer
    print(f"Total execution time: {end_time - start_time:.2f} seconds")

if __name__ == "__main__":
    main()
```

**计时**

```py
$ # GIL_ENABLED
$ #
$ python -X gil=1 pytest_read_files.py

./data/file_3.txt: 1000000 lines, 9520545 words
./data/file_4.txt: 1000000 lines, 9520829 words
./data/file_7.txt: 1000000 lines, 9513063 words
./data/file_6.txt: 1000000 lines, 9525163 words
./data/file_9.txt: 1000000 lines, 9513434 words
./data/file_1.txt: 1000000 lines, 9514814 words
./data/file_11.txt: 1000000 lines, 9514737 words
./data/file_10.txt: 1000000 lines, 9520212 words
./data/file_12.txt: 1000000 lines, 9518785 words
./data/file_15.txt: 1000000 lines, 9520427 words
./data/file_5.txt: 1000000 lines, 9513879 words
./data/file_2.txt: 1000000 lines, 9525032 words
./data/file_8.txt: 1000000 lines, 9524547 words
./data/file_13.txt: 1000000 lines, 9520297 words
./data/file_14.txt: 1000000 lines, 9516835 words
./data/file_17.txt: 1000000 lines, 9520110 words
./data/file_16.txt: 1000000 lines, 9507996 words
./data/file_18.txt: 1000000 lines, 9514181 words
./data/file_20.txt: 1000000 lines, 9516411 words
./data/file_19.txt: 1000000 lines, 9522945 words

Total execution time: 10.04 seconds
```

```py
$ # GIL_DISABLED
$ #
$ python -X gil=0 pytest_read_files.py

./data/file_2.txt: 1000000 lines, 9525032 words
./data/file_4.txt: 1000000 lines, 9520829 words
./data/file_7.txt: 1000000 lines, 9513063 words
./data/file_1.txt: 1000000 lines, 9514814 words
./data/file_5.txt: 1000000 lines, 9513879 words
./data/file_3.txt: 1000000 lines, 9520545 words
./data/file_8.txt: 1000000 lines, 9524547 words
./data/file_10.txt: 1000000 lines, 9520212 words
./data/file_6.txt: 1000000 lines, 9525163 words
./data/file_9.txt: 1000000 lines, 9513434 words
./data/file_16.txt: 1000000 lines, 9507996 words
./data/file_13.txt: 1000000 lines, 9520297 words
./data/file_18.txt: 1000000 lines, 9514181 words
./data/file_11.txt: 1000000 lines, 9514737 words
./data/file_12.txt: 1000000 lines, 9518785 words
./data/file_17.txt: 1000000 lines, 9520110 words
./data/file_15.txt: 1000000 lines, 9520427 words
./data/file_14.txt: 1000000 lines, 9516835 words
./data/file_19.txt: 1000000 lines, 9522945 words
./data/file_20.txt: 1000000 lines, 9516411 words

Total execution time: 2.13 seconds
```

就像在我们的第一个示例中一样，使用无 GIL 的 Python 运行时，运行时间有了显著的提升。

**示例 Python 脚本 3**

在我们的最终示例中，我们将尝试使用 multiprocessing 模块进行一些矩阵乘法。

这是代码。

```py
import multiprocessing
import time

def multiply_matrices(A, B, result, start_row, end_row):
    """Multiply a submatrix of A and B and store the result in the corresponding submatrix of result."""
    for i in range(start_row, end_row):
        for j in range(len(B[0])):
            sum = 0
            for k in range(len(B)):
                sum += A[i][k] * B[k][j]
            result[i][j] = sum

def main():
    """Main function to coordinate the multi-process matrix multiplication."""
    start_time = time.time()

    # Define the size of the matrices
    size = 1000
    A = [[1 for _ in range(size)] for _ in range(size)]
    B = [[1 for _ in range(size)] for _ in range(size)]
    result = multiprocessing.Manager().list([[0 for _ in range(size)] for _ in range(size)])

    # Get the number of CPU cores
    num_cores = multiprocessing.cpu_count()
    print(f"Number of CPU cores: {num_cores}")

    chunk_size = size // num_cores

    processes = []
    # Create and start processes equal to the number of cores
    for i in range(num_cores):
        start_row = i * chunk_size
        end_row = size if i == num_cores - 1 else (i + 1) * chunk_size
        process = multiprocessing.Process(target=multiply_matrices, args=(A, B, result, start_row, end_row))
        processes.append(process)
        process.start()

    # Wait for all processes to complete
    for process in processes:
        process.join()

    end_time = time.time()  # End the timer
    print(f"Total execution time (matrix multiplication): {end_time - start_time:.2f} seconds")

if __name__ == "__main__":
    main()
```

**时间**

```py
$ # GIL_ENABLED
$ #
~$ python -X gil=1 pytest_matmult.py
Number of CPU cores: 32
Total execution time (matrix multiplication): 68.46 seconds
```

```py
 $ # GIL_DISABLED
$ #
python -X gil=0 pytest_matmult.py
Number of CPU cores: 32
Total execution time (matrix multiplication): 9.21 seconds
```

GIL 免版带来的另一个令人印象深刻的性能提升。请注意，这只是一个例子。使用外部库如 NumPy 进行矩阵乘法至少比我的 GIL 免版快一个数量级。

在这个最后的测试中，有趣的是我还有一个多线程版本的代码，并对其进行了测试。当我发现这个版本比多进程版本慢得多时，我感到惊讶。这似乎与 GIL 免版应该提供的理念相悖。当然，在我提供的其他两个例子中，我所尝试的多进程版本比我所展示的多线程版本慢得多。可能是 bug 或其他内存/同步问题。如果任何阅读这篇文章的人有任何可以解释这种看似异常的想法，我非常愿意在评论中听到。

### 摘要

你激动了吗？如果我所看到的性能提升是真实的话，那么在即将到来的 Python 版本中能够无 GIL 运行 Python 程序无疑是一件值得期待的事情。

然而，我们应该记住，GIL 被引入 Python 是有原因的。作为 Python 程序员，我们都有责任确保我们写的代码不会无意中覆盖它不应该覆盖的内存部分，造成竞态条件，或者以其他方式无意中破坏我们的程序。我想这无论 GIL 是否存在都是正确的！

> _ 好的，现在就到这里吧。希望你觉得这篇文章有用。如果你觉得有用，请访问我的个人资料页面[这里](https://medium.com/@thomas_reid)。从那里你可以看到我其他发表的故事，并订阅以获取我发布新内容的通知。_
> 
> ***时局艰难，钱包紧张，但如果这篇文章对你真的有价值，请考虑[买一杯小酒给我](https://ko-fi.com/taupirho)。***

如果你喜欢这篇文章，这里还有一些我写的其他文章，可能你会感兴趣。

> [**PySpark 解释：用户定义函数**](https://towardsdatascience.com/pyspark-explained-user-defined-functions-40a71f924b1a)
> 
> [**Fabric 简介：你从未听说过的最佳 AI 工具？**](https://ai.gopubby.com/an-introduction-to-fabric-the-best-ai-tool-youve-never-heard-of-94a0b4f59ac6)
