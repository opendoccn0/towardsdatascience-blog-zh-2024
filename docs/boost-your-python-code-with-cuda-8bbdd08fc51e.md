# 使用 CUDA 提升 Python 代码

> 原文：[`towardsdatascience.com/boost-your-python-code-with-cuda-8bbdd08fc51e`](https://towardsdatascience.com/boost-your-python-code-with-cuda-8bbdd08fc51e)

我之前写过关于 Python 库 Numba 的文章。请使用以下链接查看我的文章，

> [**Python 的强化：Numba 的增强**](https://ai.gopubby.com/python-on-steroids-the-numba-boost-d3c35fbde47f)

上述内容的总结是，我展示了如何使用 Numba 在 Python 代码中实现显著的加速。Numba 是一个高性能的 Python 库，旨在优化代码以获得速度。在其核心，Numba 是一个即时（JIT）编译器，它将 Python 和 NumPy 代码的一个子集转换为快速的机器代码。这个过程是自动和动态的，允许 Python 开发者通过对其原始 Python 代码的最小更改获得真正的性能提升。

正规的 Numba JIT 编译器主要是为了优化 CPU 上代码的运行时性能，但如果你有幸能够访问 GPU，在这篇文章中，我将向你展示如何再次使用 Numba，这次使用其 CUDA JIT，通过针对 GPU 来运行代码，进一步加速你的 Python 代码。

### 前置条件

要在您的系统上使用 NVIDIA CUDA，您需要以下内容：-

+   具备 CUDA 功能的 GPU

+   适用于您操作系统的 CUDA 驱动程序

+   CUDA Toolkit（可在[`developer.nvidia.com/cuda-downloads`](https://developer.nvidia.com/cuda-downloads)获取）

对于详细的说明，您最好访问 Nvidia 的官方安装指南。点击[这里](https://docs.nvidia.com/cuda/)获取。

也有必要熟悉一些特定于 GPU 世界的术语。例如，

+   ***主机***：CPU 的同义词

+   ***设备***：GPU 的同义词

+   ***主机内存***：您的系统主内存（RAM）

+   ***设备内存***：您 GPU 卡上的板载内存

+   ***内核***：由主机启动并在设备上执行的一个 GPU 函数

+   ***设备函数***：在设备上执行的可从设备（即从内核或另一个设备函数）调用的 GPU 函数

+   ***流式多处理器***：这些是 NVIDIA GPU 架构中的基本计算单元。它们负责并行执行线程的指令，使 GPU 在并行处理任务中非常有效。

### 理解 GPU 中的内存层次结构

要完全理解 Numba CUDA 编程的工作原理，学习适用于 GPU 的内存层次结构和 GRid 布局系统是值得的。与具有单一、统一内存空间的 CPU 不同，GPU 具有由以下组成的分层内存架构：

1.  **寄存器**：一个小的、快速的片上内存，用于存储临时结果和变量。

1.  **共享内存**：一个小的、快速的片上内存，由一个块内的线程共享。

1.  **全局内存**：一个大的、离片上内存，用于存储数据和程序指令。

1.  **纹理内存**：一个只读内存，用于存储二维数组，并针对纹理映射进行了优化。

1.  **常量内存**：一个存储常量的小型只读内存，并针对广播进行了优化。

### **理解 GPU 中的网格系统**

另一个需要掌握的重要概念是网格系统。在 GPU 编程中，网格系统是一个基本概念，它允许开发者组织和在 GPU 上执行并行计算。网格系统包括：

1.  网格。块的一维、二维或三维数组。

1.  块。一组一起执行的线程。每个块可以包含一定数量的线程，块内的所有线程都可以通过共享内存进行合作。块内的线程通常排列成 1D、2D 或 3D 结构。

1.  线程。执行的最小单元。线程类似于在 GPU 上运行的单一指令流。每个线程在数据的一个特定部分上执行计算。

网格的工作原理

+   网格可以定义为一维、二维或三维，具体取决于你解决的问题。例如，如果你在处理二维图像，你可能会选择一个二维网格，以便更好地将计算任务映射到数据结构。

+   网格中的每个块也可以是一维、二维或三维。块维度定义了每个块中的线程数。

+   当你启动一个 CUDA 内核时，你需要指定网格和块维度。CUDA 运行时会在 GPU 上可用的流多处理器（SMs）之间分配线程。每个块被分配到一个 SM 上，块内的线程会分布在该 SM 的核心之间。

Cuda 有几个内置值可以帮助你确定网格中块和线程的位置。为了简化问题，让我们考虑一个 2D 块排列。

![作者图片](img/f95ba8832edb6283cd05d7e308b6765a.png)

作者图片

```py
Block Location
---------------
bx = cuda.blockIdx.x  ---------> 1 in our example diagram
by = cuda.blockIdx.y  ---------> 1

Block Dimensions
------------------
bw=cuda.blockDim.x    ---------> 3
bh=cuda.blockDim.y    ---------> 3

Block thread location
---------------------
tx=cuda.threadIdx.x   ---------> 0
ty=cuda.threadIdx.y   ---------> 0

Grid thread location
--------------------
X = bw * bx + tx     ----------> 3
Y = bh * by + ty     ----------> 3

       or

X,Y = cuda.grid(2) 
```

### 设置我们的开发环境

在我们开始编码之前，让我们为我们的工作设置一个单独的开发环境。我使用 conda 来做这件事，但你可以使用你了解的任何方法，只要它最适合你。

```py
#create our test environment
(base) $ conda create -n numba_cuda python=3.11 -y
```

```py
# Now activate it
(base) $ conda activate numba_cuda
(numba_cuda) $ 
```

现在我们已经设置了环境，我们可以安装所需的库和软件。

根据 Numba 对 CUDA 编程的要求，因为我已经安装了 CUDA 12，所以我需要以下库，

```py
 (numba_cuda) $ conda install -c conda-forge cuda-nvcc cuda-nvrtc "cuda-version>=12.0"
```

我还需要这些，

```py
(numba_cuda) $ conda install numba jupyter  -y
(numba_cuda) $ pip install matplotlib
```

### Numba CUDA 的使用

在我们的测试中，我将重复我在 Numba JIT 文章中使用的一些编程片段，我们将看看将它们转换为使用 Numba CUDA 可以带来多大的改进。

**示例 1 – 简单的 for 循环测试**

**Numba JIT 版本**

```py
from numba import jit
import time

# Decorate the function with @jit to enable JIT compilation
@jit(nopython=True)  # nopython mode is recommended for best performance
def loop_test_jit():
    result = 0.0
    # Outer loop
    for i in range(10000):
        # Inner loop
        for j in range(10000):
            # Perform a simple operation
            result += i * j * 0.1
    return result

# Call the function to allow Numba to compile it
loop_test_jit()

# Record start time
start_time = time.time()

# Call the JIT-compiled function
for i in range(5):
    result = loop_test_jit()

# Record end time
end_time = time.time()

# Calculate and print the execution time
print(f"CUDA JIT result = {result}")
print(f"Execution time: {(end_time - start_time)/5} seconds")

#
# Output  below
#
NUMBA JIT result = 249950002500000.0
Execution time: 0.09600849151611328 seconds
```

回想一下，Numba 第一次遇到一个函数时，在运行之前需要花费一些时间来编译它。因此，我在编译阶段运行该函数一次，然后在循环中再次调用它 5 次，并取循环中每次运行的平均时间。这应该会在运行时间上给出一个公平的比较。

**Numba CUDA 版本**

```py
from numba import cuda
import numpy as np
import time

# Define the number of threads that will run per block
threads_per_block = 256

# Define the CUDA kernel function
@cuda.jit
def loop_test_kernel(results):
    i = cuda.grid(1)
    # Make sure we don't go out of bounds
    if i < results.size:
        result = 0.0
        for j in range(10000):
            result += i * j * 0.1
        results[i] = result

# Main function to manage the computation
def loop_test_cuda():
    num_elements = 10000
    # calculates the number of blocks (blocks_per_grid) needed to 
    # process all num_elements with the given number of threads per block.
    blocks_per_grid = (num_elements + (threads_per_block - 1)) // threads_per_block

    # Allocate space for the results on the device (GPU)
    results = cuda.device_array(num_elements, dtype=np.float64)

    # Launch the kernel on the GPU with the required
    # number of blocks and threads
    loop_test_kernelblocks_per_grid, threads_per_block

    # Copy the results back to the host (CPU)
    results_host = results.copy_to_host()

    # Aggregate the results
    return results_host.sum()

# Warm up the CUDA kernel to allow JIT compilation
loop_test_cuda()

# Record start time
start_time = time.time()

# Call the CUDA function
for i in range(5):
    result = loop_test_cuda()

# Record end time
end_time = time.time()

# Calculate and print the execution time
print(f"NUMBA CUDA result = {result}")
print(f"Execution time: {(end_time - start_time)/5} seconds")

#
# Output  below
#
NUMBA CUDA result = 249950002500000.0
Execution time: 0.01670536994934082 seconds
```

立即，我们就在一段已经很快的代码上看到了 6 倍的提升。

CUDA 代码更复杂；其中大部分来自于我们在将 for 循环过程分配到 GPU 上的线程时必须进行的映射。

当代码运行时，我还收到了以下警告信息…

```py
NumbaPerformanceWarning: Grid size 40 will likely result in 
GPU under-utilization due to low occupancy.
```

因此，我们可以尝试调整一些数字，看看是否可以进一步提高运行时间。例如，当我将`threads_per_block`变量从 256 更改为 64 时，警告信息消失了。这**增加**了每个网格的块数，这与直觉相反。

**示例 2 – 递归函数**

Numba 还可以加速递归函数调用。我们不会走斐波那契数列这条路，而是尝试一个你可能之前没听过的类似算法，称为卢卡斯数。卢卡斯数与斐波那契数类似，遵循相同的递归模式，但起始值不同。卢卡斯序列以 2 和 1 开始，而不是斐波那契序列的 0 和 1。第 n 个卢卡斯数可以递归定义为 L(n)=L(n−1)+L(n−2)，其中基本情形为*L*(0)=2 和 L(1)=1。

**Numba JIT 版本**

```py
from numba import jit

# Apply Numba's JIT decorator
@jit(nopython=True)
def lucas_numba(n):
    if n == 0:
        return 2
    elif n == 1:
        return 1
    else:
        return lucas_numba(n-1) + lucas_numba(n-2)

lucas_result_numba = lucas_numba(40)  # Example input

# Timing the JIT-compiled function
start_time = time.time()
for _ in range(5):
    lucas_result_numba = lucas_numba(40)  # Example input
end_time = time.time()

print(f"Lucas number 40 with Numba: {lucas_result_numba}")
print(f"Execution time with Numba: {(end_time - start_time)/5} seconds")

# 
# Output
#

Lucas number 40 with CUDA: 228826127
Execution time with Numba: 0.7562449932098388 seconds
```

**Numba Cuda 版本**

```py
from numba import cuda
import numpy as np
import time

# CUDA kernel to calculate Lucas numbers
@cuda.jit
def lucas_cuda(n, result):
    i = cuda.grid(1)  # 1D grid, i represents the index in the array

    if i <= n:  # Ensure we don't go out of bounds
        if i == 0:
            result[i] = 2
        elif i == 1:
            result[i] = 1
        else:
            a = 2
            b = 1
            for j in range(2, i + 1):
                c = a + b
                a = b
                b = c
            result[i] = b

# Define the target number (40th Lucas number)
n = 40

# Allocate result array on the device
result = np.zeros(n + 1, dtype=np.int32)  # We need an array of size 41 (0-40)
result_device = cuda.to_device(result)

# Define threads per block and blocks per grid
# There's a bit of trial and error to this
threads_per_block = 128  
blocks_per_grid = (n + (threads_per_block - 1)) // threads_per_block

# Launch the CUDA kernel
start_time = time.time()
lucas_cudablocks_per_grid, threads_per_block
# Wait till all threads are done
cuda.synchronize()
end_time = time.time()

# Copy the result back to the host
result_host = result_device.copy_to_host()

# Print the 40th Lucas number (index 40)
print(f"Lucas number for {n} with CUDA: {result_host[n]}")
print(f"Execution time with CUDA: {end_time - start_time} seconds")

#
# Output
#

Lucas number 40 with CUDA: 228826127
EExecution time with CUDA: 0.10776114463806152 seconds
```

那次大约将原始 Numba JIT 代码的速度提高了 7 倍。

**示例 3 – 图像处理**

在这个测试中，我们取了泰姬陵的图片并将其转换为灰度。在我的系统上，原始彩色图像（PNG 格式）大小为 3.7 MB。

**Numba JIT 版本**

```py
from numba import jit
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.image import imread

# Numba-optimized function to convert RGB to grayscale
@jit(nopython=True)
def rgb_to_grayscale_numba(rgb):
    # Preallocate the output grayscale array
    grayscale = np.zeros((rgb.shape[0], rgb.shape[1]), dtype=np.float64)

    # Loop through each pixel and apply grayscale conversion
    for i in range(rgb.shape[0]):
        for j in range(rgb.shape[1]):
            grayscale[i, j] = (0.299 * rgb[i, j, 0] + 
                               0.587 * rgb[i, j, 1] + 
                               0.114 * rgb[i, j, 2])
    return grayscale

# Load the image 
img = imread("d:/images/enlarged_taj_mahal.png")

grayscale_img_numba = rgb_to_grayscale_numba(img)

# Just timing the numba part
start_time = time.time()
for _ in range(5):
    # Convert to grayscale using Numba
    grayscale_img_numba = rgb_to_grayscale_numba(img)

print(f"Numba Execution Time: {time.time() - start_time} seconds")

# Display the original and grayscale images
plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img)
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(grayscale_img_numba, cmap='gray')
plt.title('Grayscale Image with Numba JIT')
plt.axis('off')

plt.show() 
```

输出如下：-

![原始图片由 Yury Taranik 提供（授权来自 Shutterstock）](img/2170780a286af794a8656f5837a5842e.png)

原始图片由 Yury Taranik 提供（授权来自 Shutterstock）

**Numba CUDA 版本**

```py
from numba import cuda
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.image import imread
import time

# CUDA kernel to convert RGB to grayscale
@cuda.jit
def rgb_to_grayscale_cuda(rgb, grayscale):
    i, j = cuda.grid(2)  # Get the 2D grid index for each thread

    if i < rgb.shape[0] and j < rgb.shape[1]:  # Check bounds
        grayscale[i, j] = (0.299 * rgb[i, j, 0] + 
                           0.587 * rgb[i, j, 1] + 
                           0.114 * rgb[i, j, 2])

# Load the image
img = imread("d:/images/enlarged_taj_mahal.png")

# Preallocate the output grayscale array on the host
grayscale_img = np.zeros((img.shape[0], img.shape[1]), dtype=np.float32)

# Allocate device memory for the input and output images
img_device = cuda.to_device(img)
grayscale_img_device = cuda.device_array((img.shape[0], img.shape[1]), dtype=np.float32)

# Define the threads per block and blocks per grid
threads_per_block = (16, 16)  # 16x16 threads per block is a common choice
blocks_per_grid_x = (img.shape[0] + threads_per_block[0] - 1) // threads_per_block[0]
blocks_per_grid_y = (img.shape[1] + threads_per_block[1] - 1) // threads_per_block[1]
blocks_per_grid = (blocks_per_grid_x, blocks_per_grid_y)

rgb_to_grayscale_cudablocks_per_grid, threads_per_block

# Start timing
start_time = time.time()
for _ in range(5):
    # Launch the CUDA kernel
    rgb_to_grayscale_cudablocks_per_grid, threads_per_block

# Copy the result back to the host
grayscale_img = grayscale_img_device.copy_to_host()

print(f"CUDA Execution Time: {time.time() - start_time} seconds")

# Display the original and grayscale images
plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img)
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(grayscale_img, cmap='gray')
plt.title('Grayscale Image with NUMBA CUDA')
plt.axis('off')

plt.show()
```

那输出结果呢？

![原始图片由 Yury Taranik 提供（授权来自 Shutterstock）](img/b6ef5d1aa06727308d3fb4f902730c8e.png)

原始图片由 Yury Taranik 提供（授权来自 Shutterstock）

在这次的情况下，它只将运行时间速度提高了两倍，但仍然相当令人印象深刻。

### 摘要

在这篇文章中，我描述了如何通过一点努力，你可以从你的 Python 代码中获得更多的性能——如果你有访问 GPU 的话。

上述时间改进可能看起来**并不那么**令人印象深刻。但请记住，我们开始的基础水平已经比我们最初使用 Numba JIT 的非优化代码有了极大的改进。

例如，看看卢卡斯数计算运行时间的进展：常规代码 -> Numba JIT -> Numba CUDA

```py
Regular Python: 29 sec
     NUMBA JIT: 0.71 sec
    NUMBA CUDA: 0.1 sec
```

这几乎是非优化代码的 300 倍速度提升。

> _ 好吧，就到这里吧。我希望你觉得这篇文章有用。如果你觉得有用，请访问我的个人资料页面[这个链接](https://medium.com/@thomas_reid)。从那里，你可以看到我其他发表的故事，并订阅以获取我发布新内容的通知。_
> 
> ***我知道现在经济困难，钱包紧张，但如果这篇文章给你带来了真正的价值，请考虑**[买给我一杯小酒](https://ko-fi.com/taupirho)。**

如果你喜欢这个内容，我想你会觉得这些文章也很有趣。

> [**速度需求：cuDF Pandas 与 Pandas**](https://towardsdatascience.com/need-for-speed-cudf-pandas-vs-pandas-16b87009aefa)
> 
> [**Python 的并行范式转变**](https://towardsdatascience.com/pythons-parallel-paradigm-shift-2bb40d3c2dd0)
