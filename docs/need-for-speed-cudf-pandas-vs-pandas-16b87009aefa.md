# 需要速度：cuDF Pandas 与 Pandas 的比较

> 原文：[`towardsdatascience.com/need-for-speed-cudf-pandas-vs-pandas-16b87009aefa`](https://towardsdatascience.com/need-for-speed-cudf-pandas-vs-pandas-16b87009aefa)

![图片由作者（Dalle-3）提供](img/aa97db0ce799c4d78aefc19f90b773c4.png)

图片由作者（Dalle-3）提供

### 什么是 cuDF Pandas？

如果你使用 Python 中的 Pandas 库，并且你想要或需要最大化你的程序运行时间，那么你有几个可用的选项。其中大多数选项都围绕着使用外部库，这些库取代了现有的 Pandas 操作，并针对大规模和高速数据处理进行了优化。这些库的例子包括 VAEX、POLARS、DuckDB 以及其他。问题是，通常它们要求你以某种程度重写你的代码，这可能不是你想要的，或者你无法做到。

如果你足够幸运，在你的系统上有一个 GPU，那么另一个更新的选项已经可用，被称为`cuDF.pandas`。

cuDF.pandas 建立在 cuDF 之上，cuDF 是一个 Python GPU DataFrame 库（基于[Apache Arrow](http://arrow.apache.org/)列式内存格式），用于加载数据、连接、聚合、过滤以及其他数据操作。

要使用 cuDF Pandas，如果你从命令行运行 Python，只需提供一个标志；如果你通过 Jupyter Notebook 运行 Python，则加载一个扩展。当支持 GPU 计算（例如，有 NVIDIA GPU 可用，且 cuDF 知道如何运行 Pandas 代码）时，你的代码将在 GPU 上运行。在无法这样做的情况下，cuDF 会自动切换到在 CPU 上运行。你不需要编写两个版本的代码，也不需要手动处理 GPU 和 CPU 之间的切换。

cuDF 是 RAPIDS 的一部分，RAPIDS 是由 NVIDIA 创建和维护的开源软件库和 API 集合，NVIDIA 是 GPU（图形处理单元）技术的先驱，也是 CUDA（统一设备架构）的创造者。RAPIDS 旨在使数据科学家和工程师能够利用 GPU 加速进行数据探索和分析管道。它是通过使用 GPU 的并行处理能力来实现的，与传统的基于 CPU 的数据处理相比，它可以实现显著的性能提升。

在这篇文章中，我们将把常规 Pandas 与 cuDF Pandas 进行比较，看看所有这些喧嚣的原因。我们将从一个大型输入文件中获取数据，将其读入 pandas 数据框，并在数据框上执行一些操作。在每一步中，我们将测量常规 Pandas 执行操作所需的时间与 cuDF pandas 所需的时间。

### 预先条件

+   **安装 WSL Ubuntu Linux**

由于我使用的是基于 Windows 的系统，并且在该平台上安装 CUDA 比较复杂，所以我选择在 Linux 下进行安装。幸运的是，Windows 系统下的 Linux（WSL）对此很有帮助。

要安装它，打开 PowerShell 命令窗口，然后你可以简单地输入：-

```py
(base) PS C:Usersthoma> wsl --install

Installing: Windows Subsystem for Linux
Windows Subsystem for Linux has been installed.
Installing: Ubuntu
Ubuntu has been installed.
The requested operation is successful. Changes will not be effective until the system is rebooted.
```

或者，您可以从微软商店下载合适的 WSL（它是免费的！）并遵循那里的安装说明。这里有一个链接。

> [**Ubuntu – 微软商店中的官方应用**](https://apps.microsoft.com/detail/9PDXGNCFSCZV?hl=en-gb&gl=US)

接下来，重新启动您的 PC，WSL 应该会自动启动，您将被要求设置用户名和密码。如果一切顺利，您的命令窗口应该看起来像这样：

![作者提供的图片](img/3cf0887dcfa0cb11a0c6172e77c6a639.png)

作者提供的图片

要退出 WSL Linux，请在提示符下输入`exit`。安装后，要再次调用 Ubuntu，在常规 PowerShell 命令窗口中，输入`ubuntu`以返回 Linux shell。

+   **为您的 GPU 和系统安装最新的 NVIDIA 驱动程序**

前往 Nvidia 网站并安装与您的系统和 GPU 规格相关的最新驱动程序。

> [**下载最新的官方 NVIDIA 驱动程序**](https://www.nvidia.com/download/index.aspx#)

+   **在 WSL 上安装 Miniconda**

在您安装了 WSL 并启动后，输入以下命令以获取 Miniconda，并安装它。

```py
$ wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh

$ ./Miniconda3-latest-Linux-x86_64.sh
```

+   **安装 RAPIDS**

您可以通过 conda、pip 或 docker 文件安装 RAPIDS 环境，但我们将使用 conda。点击下面的 RAPIDS 指南以获取完整的安装说明：-

> [**安装指南 – RAPIDS 文档**](https://docs.rapids.ai/install#conda)

在安装指南的顶部附近，您将看到一个看起来像这样的屏幕，

![Nvidia RAPIDS 安装指南中的图片](img/6f5d2a820d64cc587ba75138061503c2.png)

Nvidia RAPIDS 安装指南中的图片

当您点击屏幕上半部分的每个框时，底部的 COMMAND 输出框将更改以反映您所选择的内容。因此，根据您的需求点击每个相关的框。完成操作后，复制 COMMAND 输出框中的命令并将其输入到 WSL 终端。这可能需要几分钟才能完成。我的 COMMAND 看起来像这样，但您的可能不同。

```py
conda create --solver=libmamba -n rapids-23.12 -c rapidsai -c conda-forge 
-c nvidia rapids=23.12 python=3.10 cuda-version=12.0
```

完成后，我们可以使用以下命令激活我们的新环境，

```py
$ conda activate rapids-23.12
```

+   **安装 Jupyter**

为了运行我们的速度测试，我们将安装 Jupyter，以便运行笔记本。

```py
(rapids-23.12)$ pip install jupyter
```

好的，我们现在基本上完成了设置。让我们继续进行下一步。

> 注意，我在运行这些测试时使用的是运行 Windows 11 的 HP Envy Desktop TE02，在 Ubuntu WSL 下，配备 NVIDIA GeForce RTX 4070 Ti GPU 处理器和第 13 代 Intel i9–13900K，3.000 MHz，24 核心，32 逻辑处理器。
> 
> 使用的 Pandas 版本是 1.5.3

### 我们的输入数据

对于输入数据，我们将使用一个托管在 Kaggle 上的开源数据集。我选择的数据是纽约市 FHV（Uber/Lyft）行程数据扩展（2019-2022），可以在以下链接找到：

> [**纽约市 FHV（Uber/Lyft）行程数据扩展（2019-2022）**](https://www.kaggle.com/datasets/jeffsinsel/nyc-fhvhv-data/)
> 
> 这个数据集最初来源于[nyc.gov](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)网站，并受 nyc.gov [使用条款](https://www.nyc.gov/home/terms-of-use.page)的约束。该数据集由纽约市开放数据提供，该公司在其[Kaggle](https://www.kaggle.com/datasets/nycopendata/new-york)账户数据集元数据部分下提供的数据，根据 Creative Commons CC0：公共领域许可。这意味着任何人都可以**“……复制、修改、分发和表演作品，甚至用于商业目的，无需请求许可。”**

我将数据下载到我的本地桌面。有几个辅助和查找文件，但主要数据集由 46 个 Parquet 文件组成，总大小为 18 GB，包括以下列。在初步测试中，整个数据集太大，无法读入数据框，所以我只复制了 2021 年上半年的文件，并将它们用作我的输入。以下是列的描述及其含义。

```py
Field Name                Description
----------                -------------
Hvfhs_license_num         The TLC license number of the HVFHS base or business
                          As of September 2019, the HVFHS licensees are the following:
                              • HV0002: Juno
                              • HV0003: Uber
                              • HV0004: Via
                              • HV0005: Lyft
Dispatching_base_num      The TLC Base License Number of the base that dispatched the trip
Pickup_datetime           The date and time of the trip pick-up
DropOff_datetime          The date and time of the trip drop-off
PULocationID              TLC Taxi Zone in which the trip began
DOLocationID              TLC Taxi Zone in which the trip ended
originating_base_num      base number of the base that received the original trip request
request_datetime          date/time when passenger requested to be picked up
on_scene_datetime         date/time when driver arrived at the pick-up location 
                          (Accessible Vehicles-only)
trip_miles                total miles for passenger trip
trip_time                 total time in seconds for passenger trip
base_passenger_fare       base passenger fare before tolls, tips, taxes, and fees
tolls                     total amount of all tolls paid in trip
bcf                       total amount collected in trip for Black Car Fund
sales_tax                 total amount collected in trip for NYS sales tax
congestion_surcharge      total amount collected in trip for NYS congestion surcharge
                          airport_fee $2.50 for both drop off and pick up at LaGuardia, 
                          Newark, and John F. Kennedy airports
tips                      total amount of tips received from passenger
driver_pay                total driver pay (not including tolls or tips and net of commission, 
                          surcharges, or taxes)
shared_request_flag       Did the passenger agree to a shared/pooled ride, regardless 
                          of whether they were matched? (Y/N)
shared_match_flag         Did the passenger share the vehicle with another passenger who 
                          booked separately at any point during the trip? (Y/N)
access_a_ride_flag        Was the trip administered on behalf of the Metropolitan 
                          Transportation Authority   (MTA)? (Y/N)
wav_request_flag          Did the passenger request a wheelchair-accessible 
                          vehicle (WAV)? (Y/N)
wav_match_flag            Did the trip occur in a wheelchair-accessible 
                          vehicle (WAV)? (Y/N
```

启动您的 Jupyter Notebook。

```py
(rapids-23.12)$ jupyter notebook
```

您的笔记本可能会在浏览器中自动启动，但如果它没有启动，在上述命令输出结束时，您将看到几个可以复制到浏览器中以手动启动笔记本的链接，如下所示：-

```py
 To access the server, open this file in a browser:
        file:///home/tom/.local/share/jupyter/runtime/jpserver-897-open.html
    Or copy and paste one of these URLs:
        http://localhost:8888/tree?token=703515a870b45b58eed9b73b69621b3f0f1cb790fefaa1b0
        http://127.0.0.1:8888/tree?token=703515a870b45b58eed9b73b69621b3f0f1cb790fefaa1b0
```

复制一个 URL 并将其粘贴到浏览器中，笔记本应该会启动。

好的，现在是时候进行一些编码了，但在我们做任何事情之前，我们应该验证我们的系统是否有 Nvidia GPU。在一个笔记本单元中输入并运行命令`!nvidia-smi`

```py
!nvidia-smi

Thu Dec 21 10:57:54 2023       
+---------------------------------------------------------------------------------------+
| NVIDIA-SMI 545.29.01              Driver Version: 546.01       CUDA Version: 12.3     |
|-----------------------------------------+----------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |         Memory-Usage | GPU-Util  Compute M. |
|                                         |                      |               MIG M. |
|=========================================+======================+======================|
|   0  NVIDIA GeForce RTX 4070 Ti     On  | 00000000:01:00.0  On |                  N/A |
| 32%   24C    P8               9W / 285W |    579MiB / 12282MiB |      6%      Default |
|                                         |                      |                  N/A |
+-----------------------------------------+----------------------+----------------------+

+---------------------------------------------------------------------------------------+
| Processes:                                                                            |
|  GPU   GI   CI        PID   Type   Process name                            GPU Memory |
|        ID   ID                                                             Usage      |
|=======================================================================================|
|  No running processes found                                                           |
+---------------------------------------------------------------------------------------+
```

太好了，我们可以开始测试了。CuDF Pandas 和常规 Pandas 使用相同的代码。唯一的区别是，在运行 cuDF Pandas 之前，我们需要使用 Jupyter Notebook 的 `%load_ext cudf.pandas` 魔法命令加载一个扩展。

### 测试 1：将输入数据读入 Pandas 数据框

首先，使用常规的 Pandas 读取数据。

```py
!dir /mnt/d/test2

fhvhv_tripdata_2021-01.parquet     fhvhv_tripdata_2021-04.parquet
fhvhv_tripdata_2021-02.parquet     fhvhv_tripdata_2021-05.parquet
fhvhv_tripdata_2021-03.parquet     fhvhv_tripdata_2021-06.parquet
```

```py
%%time

# regular Pandas first

import pandas as pd

print(pd)

df=pd.read_parquet("/mnt/d/test2/")
print('df shape = ' , df.shape)
```

**Pandas 输出。**

```py
<module 'pandas' from '/home/tom/miniconda3/envs/rapids-23.12/lib/python3.10/site-packages/pandas/__init__.py'>

df shape =  (81542237, 24)

CPU times: user 32.6 s, sys: 9.9 s, total: 42.5 s
Wall time: 1min 6s
```

现在我们可以加载我们的扩展。之后，任何 Pandas 操作都将自动使用 cuDF.Pandas 处理。

```py
%load_ext cudf.pandas
```

```py
%%time

import pandas as pd

# Now we're using cuDF Pandas
print(pd)

df=pd.read_parquet("/mnt/d/test2/")
print('df shape = ' , df.shape)
```

**cuDF Pandas 输出**

```py
<module 'pandas' (ModuleAccelerator(fast=cudf, slow=pandas))>

df2 shape =  (81542237, 24)

CPU times: user 6.41 s, sys: 344 ms, total: 6.75 s
Wall time: 19.3 s
```

这是一个很好的开始，我们节省了大约三分之二的时间，与常规 Pandas 相比，用于加载数据集的时间。好的，现在让我们在我们的数据框上做一些数据处理。

### 测试 2：找出大多数接单发生的时间

```py
%%time
df['pickup_hour'] = df['pickup_datetime'].dt.hour
df['pickup_minute'] = df['pickup_datetime'].dt.minute
pickup_time_hour = df['pickup_hour'].value_counts()
pickup_time_minute = df['pickup_minute'].value_counts()
busiest_pickup_time = str(pickup_time_hour.idxmax()).zfill(2) + ':' + str(pickup_time_minute.idxmax()).zfill(2)
print("The busiest pick-up time was ",busiest_pickup_time)
```

**Pandas 输出。**

```py
The busiest pick-up time was 18:05

CPU times: user 2.32 s, sys: 341 ms, total: 2.67 s
Wall time: 2.89 s
```

**cuDF Pandas 输出。**

```py
The busiest pick-up time was 18:05

CPU times: user 477 ms, sys: 11.9 ms, total: 488 ms
Wall time: 611 ms
```

那个时间提升了 4 倍。

### 测试 3：找出每个基站的收入总额

```py
%%time
total_revenue = df.groupby('dispatching_base_num')[['base_passenger_fare']].sum()
print(total_revenue)
```

**Pandas 输出**

```py
 base_passenger_fare        tolls         tips  congestion_surcharge
dispatching_base_num                                                                     
B02395                       1.474796e+07    574488.16    402665.20             618686.75
B02510                       4.716340e+08  19379214.63  19215713.10           21879060.50
B02512                       6.186856e+06    236174.51    262159.19             396786.50
B02617                       3.836497e+07   1515676.50   1153720.09            1708146.00
B02682                       4.526493e+07   1847330.64   1334644.86            2144103.50
B02764                       1.469802e+08   5713613.94   4361999.91            7030078.00
B02765                       8.166917e+07   3334981.85   2384550.98            3844106.75
B02800                       1.622731e+07     90408.83    308746.87             987402.25
B02835                       2.867439e+07   1137756.51    821118.32            1370536.75
B02836                       1.931810e+07    775884.67    571422.48             941426.75
B02844                       5.292548e+05     17624.72     19706.52              20352.75
B02864                       4.199323e+07   1655849.89   1122411.34            1843405.50
B02865                       1.177934e+07    469413.75    335015.62             521320.25
B02866                       4.880302e+07   1897281.99   1452356.19            2301458.50
B02867                       2.884545e+07   1157424.65    865592.92            1350514.00
B02869                       6.353139e+07   2598507.32   1825205.33            2926896.50
B02870                       1.389362e+07    562184.92    380304.22             606680.25
B02871                       4.311818e+07   1598683.00   1265205.02            1935304.25
B02872                       1.285820e+08   4825429.91   3727557.88            6387887.00
B02875                       9.814507e+07   3542208.00   2754228.97            4623036.00
B02876                       3.214636e+07   1289244.87    932017.00            1512857.50
B02877                       2.794710e+07   1125953.11    750703.83            1206526.75
B02878                       4.112076e+07   1654463.46   1086647.72            1758366.50
B02879                       2.887706e+07   1152262.66    773781.26            1220865.25
B02880                       1.757034e+07    722508.22    511862.75             806575.00
B02882                       3.406335e+07   1379719.91    979974.21            1546639.25
B02883                       3.696824e+07   1516183.09   1043751.52            1675511.75
B02884                       3.559980e+07   1457659.51   1015496.71            1621966.50
B02887                       4.677254e+07   1911234.21   1298297.31            2048898.50
B02888                       2.586880e+07   1051767.65    764963.45            1195620.25
B02889                       2.111926e+07    836332.75    592278.19             922916.50
B03136                       2.370921e+05       270.42      5050.47              22882.75

CPU times: user 2.19 s, sys: 587 ms, total: 2.78 s
Wall time: 2.94 s
```

**cuDF Pandas 输出**

```py
# The data outputs were the same as above, here is the the timing
#

CPU times: user 425 ms, sys: 0 ns, total: 425 ms
Wall time: 453 ms
```

再次，速度提升了 4 倍以上。

### 测试 4：平均日票价

```py
%%time

df['pickup_day_of_week'] = df['pickup_datetime'].dt.day_name()
average_fare_per_day = df.groupby('pickup_day_of_week')['base_passenger_fare'].mean()
print(average_fare_per_day)
```

**Pandas 输出**

```py
pickup_day_of_week
Friday       21.277356
Monday       20.333885
Saturday     21.122636
Sunday       21.445824
Thursday     20.702871
Tuesday      20.141152
Wednesday    20.375923
Name: base_passenger_fare, dtype: float64

CPU times: user 8.55 s, sys: 1.41 s, total: 9.96 s
Wall time: 10.2 s
```

**cuDF Pandas 输出**

```py
pickup_day_of_week
Friday       21.277356
Monday       20.333885
Saturday     21.122636
Sunday       21.445824
Thursday     20.702871
Tuesday      20.141152
Wednesday    20.375923
Name: base_passenger_fare, dtype: float64

CPU times: user 8.77 s, sys: 1.28 s, total: 10 s
Wall time: 10 s
```

我很感兴趣地想找出为什么在这个最后的测试中，常规 pandas 和 cuDF pandas 运行时间之间没有真正的差异。幸运的是，有一些分析工具可以使用。让我们看看其中一个的实际操作。

```py
%%cudf.pandas.line_profile

df['pickup_day_of_week'] = df['pickup_datetime'].dt.day_name()
average_fare_per_day = df.groupby('pickup_day_of_week')['base_passenger_fare'].mean()
print(average_fare_per_day)
```

这产生了以下输出。

```py
 pickup_day_of_week
Friday       21.277356
Monday       20.333885
Saturday     21.122636
Sunday       21.445824
Thursday     20.702871
Tuesday      20.141152
Wednesday    20.375923
Name: base_passenger_fare, dtype: float64

                                             Total time elapsed: 9.975 seconds                                     

                                                           Stats                                                   

┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ Line no. ┃ Line                                                                ┃ GPU TIME(s) ┃ CPU TIME(s) ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┩
│ 1        │df2['pickup_day_of_week'] = df2['pickup_datetime'].dt.day_name()     │ 2.059699706 │ 7.484354633 │
│          │                                                                     │             │             │
│ 2        │average_fare_per_day = df2.groupby('pickup_day_of_week')['base_pass... │ 0.219562568 │             │
│          │                                                                     │             │             │
│ 3        │print(average_fare_per_day)                                          │ 0.005559790 │             │
│          │                                                                     │             │             │
└──────────┴───────────────────────────────────────────────────────────────────────────────────┴─────────────┘
```

从这个输出中可以看出，第一行代码主要在常规 CPU 上运行，而不是 GPU 上，我猜测这是因为日期操作在 GPU 上扩展性不好，或者根本无法运行。

### 摘要

总结来说，所有 Pandas 测试的总时间是 **`82.3`** 秒，使用 cuDF Pandas 的总时间是 **`30.36`** 秒，因此这是一个 **`60%`** 的改进。虽然节省的大部分时间都在输入数据的加载上，但这已经很不错了。

使用 cuDF Pandas 最重要的一个点是你根本不需要修改你的 Pandas 代码。只需简单加载一个 Notebook 扩展或在运行程序之前在 Python 调用中添加一个额外的标志，这就是你所需要的。系统初始设置可能有点复杂，但这是一次性的操作，我认为运行时潜在的好处会弥补这一点。

> _ 到此为止。希望你觉得这篇文章有用。如果你觉得有用，请通过[这个链接](https://medium.com/@thomas_reid)查看我的个人资料页面。在那里你可以看到我的其他发表的故事，并订阅以获取我发布新内容的通知._
> 
> 我知道现在经济困难，钱包紧张，但如果这篇文章给你带来了真正的价值，请考虑*[买给我一小杯威士忌](https://ko-fi.com/taupirho)*。

点击这些链接，了解更多与我在这篇故事中涉及的主题相关的文章，我认为你会喜欢。

> [**DuckDB**](https://betterprogramming.pub/duckdb-ed960853ce65)
> 
> [**Pandas 2.0 – Numpy vs Arrow 后端**](https://levelup.gitconnected.com/pandas-2-0-numpy-vs-arrow-back-end-b16f874d0883)
