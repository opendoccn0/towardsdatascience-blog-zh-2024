# 使用 Python 进行时间序列滚动窗口的应用

> 原文：[`towardsdatascience.com/applications-of-rolling-windows-for-time-series-with-python-1a4bbe44901d`](https://towardsdatascience.com/applications-of-rolling-windows-for-time-series-with-python-1a4bbe44901d)

昨晚我和我妻子一起洗**衣服**。我们有一个**非言语**的协议（当我打破它时，它就变得相当**言语**了）关于洗衣服：**她**是负责把衣服放进**洗衣机**和**烘干机**的人，而我则是负责**叠**衣服的人。

我们这样做通常是这样的：

![作者使用 DALLE 制作的照片](img/3500c895373f4577591e60426d04b84b.png)

作者使用 DALLE 制作的照片

现在，我并不**真的**把所有的衣服都叠好并收起来。否则，我会被衣服淹没。我采取的方法让我想起了**滚动窗口**方法：

![作者使用 DALLE 制作的照片](img/0e60afcb9c5bde4d2b95c2b1a68e6184.png)

作者使用 DALLE 制作的照片

为什么我会说这让我想起了**滚动窗口**？让我们看看这个类比。

![作者使用 DALLE 制作的照片](img/6f52383822d02f12832a3877f37e5be5.png)

作者使用 DALLE 制作的照片

滚动窗口的**思想**正是我在叠衣服时应用的方法。我有一个任务要做，但你**不是一次性完成**，因为这既不实际也不实用。相反，我一小部分一小部分地做“数据”，然后存储“结果”，然后移动到下一部分“数据”。

这个想法看起来很简单，但你可以用**滚动窗口**做很多事情，因为这个简单的方法也非常强大。

在这篇博客文章中，我想简要地描述在技术层面上什么是滚动窗口，然后展示一些在处理**信号**时经常需要的一些特定任务中滚动窗口的强大应用。

我们将按以下顺序进行：

1.  关于滚动窗口概念的**技术介绍**

1.  我们将使用滚动窗口作为**特征提取器（第一个用例**）

1.  我们将使用滚动窗口作为**平滑器/噪声减少器（第二个用例）**

1.  我们将使用滚动窗口来**提取信号的峰值和谷值**（第三个用例）

1.  我们将使用滚动窗口进行**傅里叶变换（第四个用例**）

有很多内容要介绍，最好开始吧！ 🙂

## 1. 关于滚动窗口

首先，我们这个例子中的**Avatar World**是**信号**。

让我们定义我们的信号：**信号**是一个离散对象 y[t]，其中 t 是我们的索引，可以从 0 到 len(signal)-1（t≥0 和 t≤len(y)-1）。对于每个位置 t，滚动窗口覆盖了 y[t]，y[t+1]，…，y[t+n−1] 的段。例如，第一个窗口是：

![作者制作的照片](img/c44b86ef842574c5a9da50a215a5c2a0.png)

作者制作的照片

美丽，我们定义了**窗口**。现在我们需要对它做些什么。

滚动窗口应用的结果：

![作者制作的照片](img/56a762f198666b4abaad796083ec7af7.png)

作者制作的照片

现在，谁是 O，谁是 M？这取决于你用你的滚动窗口实际做了什么。你是在做 _**滚动均值**_ 吗？如果是这样，M_0 是一个单独的点，O(w_0)只是从 0 到 n-1 所有点的平均操作。如果你在做**短时傅里叶变换**，那么对于给定的窗口，你将有一个完整的频率向量。所以 M_0 的维度远大于 1，O 是短时傅里叶变换操作（关于这一点稍后讨论）。

无论你的案例研究是什么，M_0 都将是你滚动窗口结果的第一个条目。

下一步是什么？我们通过移动**s**步（步长）**识别**下一个**窗口**，并执行相同的操作。例如，如果步长 s = 1（最大重叠），我们得到：

![作者制作的照片](img/ac45ce870a96fd0e45f4ff96a902839e.png)

作者制作的照片

如果步长 = n（最大步长），那么我们有：

![作者制作的照片](img/ad5ced6b6f68440877891f961bda06d8.png)

作者制作的照片

并且**M_1 = O(w_1)**。

我知道这听起来可能**非常令人困惑**，但没关系：我们将在下一章中涵盖所有内容。我只想让你记住这个想法，即我们选择信号的一个窗口，处理它，提取结果，然后移动到下一个窗口。就像这样：

![作者制作的照片](img/8b6a279fa22973ee60d82c97de886137.png)

作者制作的照片

我们将通过实践来学习。让我们从第一个应用开始！

## 2. 滚动窗口作为特征提取器

想象一下，你没有一个信号，而是有多个信号。每个信号可以来自源 1，2，3，…，k。

来自**同一来源**的信号具有相似的平均值，标准差或峰值到峰值距离。来自**两个不同来源**的信号具有完全不同的数据位。

例如，来自源 1 的信号和来自源 k 的信号在信号的第一位具有完全不同的平均值，而在信号的最后一位具有相似的平均值。

在这种情况下，实现一个简单的机器学习分类算法（例如**逻辑回归**，**随机森林**，**SVC**等）非常有用。然而，将这些算法**应用于整个信号**是浪费的。一旦使用**滚动窗口**提取特征，这样做就简单多了。我的意思是，你取你的信号，通过一个滚动窗口提取每个给定窗口的统计特征（例如**均值**，**标准差**，**峰值到峰值****距离**），并使用这些特征代替长信号。这可以**显著减少**你执行 ML 任务时需要考虑的点数，同时保留你需要以高水平性能维持的所有信息。

例如，让我们考虑这样一个情况：我们有一个**二次信号**（y=x²）带有中间的随机干扰和高频干扰：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D1&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D1&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D1&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D1&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

这是一个包含**500**个**点**的信号。我们可以通过应用滚动窗口来大幅减少信息量：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F1%26cellId%3D1&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F1%26cellId%3D1&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F1%26cellId%3D1&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F1%26cellId%3D1&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

在这里，我正在计算**均值**（平均值）、**标准差**（围绕均值的分散度）、**峰值到峰值**（最大值-最小值）和**能量**（窗口的复杂性），但不必总是这样！例如，你只需考虑均值，或者实际上添加**更多特征**。你还可以更改步长和窗口大小。这取决于你。考虑到，正如一位智者曾经说过，“***模型需要复杂到满足需求，但不能过于复杂***”，所以如果你实际上不需要，不要添加太多特征。小窗口大小考虑更多粒度信息，大窗口大小考虑更多粗略特征。根据你的需求，也请考虑调整这一点。

如果我们想将此应用于多个信号，代码极其简单，如下所示：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D3&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D3&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D3&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D3&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

例如，对于第一个信号，第一个窗口的平均值是 7.26，第二个窗口的平均值是 15.19，以此类推。当我们想要信号的**总体特征**，而不陷入其连续行为时，这种方法非常有帮助。

## 3. 平滑滚动窗口

我将要展示的方法被称为[Savitzky-Golay 滤波器](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.savgol_filter.html)。这是一个我非常喜欢的简单、极其优雅且非常有用的方法，适用于需要对信号进行**平滑处理**的情况。

这种方法使用**滚动窗口**，并为每个滚动窗口拟合一个多项式。例如，如果你有从 0 到 100 的数据，你对这个数据集进行多项式拟合，**然后**从你在特定窗口上所做的拟合中提取数据，**然后**根据你的多项式拟合替换值，**然后**进入下一个窗口。

这个[公式](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=5888646)可能有点棘手（我说的是晚上用笔和纸），但实现起来**非常简单**，所以让我们深入探讨。

让我们考虑我们的小二次信号，并添加了噪声：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D5&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D5&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D5&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D5&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

现在我们的滚动窗口实际上就是一行代码。这个：

```py
savgol_filter(combined_signal, 5, 2)
```

所以这就是应用：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D6&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D6&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D6&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D6&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

如我们所见，**滚动窗口**几乎完全消除了噪声。蓝色线几乎与我们所放入的**二次依赖性**相同，而**噪声**几乎与**信号-滤波后的信号**相同。

我会这么说，当你有一个需要清理的信号，并且你可以预测问题出在高频部分时，你的第一次尝试（也可能是最后一次，因为它效果非常好）最有可能的是使用**Savitzky-Golay 滤波器**。

## 4. 滚动窗口用于峰值检测

现在想象一下，你想要**检测峰值**，就像一个在信号中旅行的普通人（**我知道，这听起来很奇怪，但请稍微相信我**）。你开始“行走”，看到信号的第一个值：y[0]，然后你把它放进背包里。然后你看到第二个值：y[1]，你把它放进背包里。你继续这样做到窗口大小：比如说 100。在这个时候，在你的背包里你有了很多**历史记录**。**** 你有 100 个点，你可以用它们来计算**平均值**和**标准差**。点 101**合理**吗，考虑到平均值和标准差？如果是的话，那么它不是一个峰值。如果不是的话，那么它就是一个峰值！

然后你到达点 102，***你将点 1（不是 0！！！）到 101 的平均值和标准差作为参考***，并对该点进行分类。

现在，如果我找到一个峰值，我会考虑它在平均值和标准差中吗？我们可以将其设置为一个参数，称为**影响**。你可以完全忽略它**影响=0**或者全部考虑**影响=1**。

我从头开始实现了这个方法（因此我们对其有更多的控制）。我创建了一个带有**RealTimePeakDetector()**的对象。

[Jovian](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D8&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D8&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

我们考虑的信号是 **sin(2pi t) + noise**。让我们在随机位置添加 4 个峰值。一旦定义，我们就有：

```py
detector = RealTimePeakDetector(signal,threshold=2.5)
```

**阈值 = 2.5**，这是我们将新点分类为峰值的标准差数量。如果该点是：

```py
point > mean + threshold*std -> positive peak
point < mean -threshold*std -> negative peak
```

我们在整个信号上运行并使用以下方法检测峰值：

```py
signals = []
for i in range(len(signal)):
    signals.append(detector.detect_peak(signal[i]))
```

我们可以在一个**单独的代码块**中运行一切：

[Jovian](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D9&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F2%26cellId%3D9&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

关于峰值检测有一个**完整的文献**，所以这种方法显然**不是**一个可以每次都使用的**永恒**方法。尽管如此，使用滚动窗口进行峰值检测可以在许多实际应用中成为一个简单而有效的解决方案。我会在尝试一个超级复杂的编码器-解码器之前尝试这种方法，作为一个有价值的简单基线。

## 5. 傅里叶变换的滚动窗口

这可能是最**微妙**的应用，也是最难在几行中解释的应用，所以请对我温柔一些 ❤️‍🩹。

**傅里叶变换（FFT）** 的想法是将信号分解为正弦和余弦分量。这种方法将时域信号转换为频域。FFT 用于多个任务，如**理解信号的季节性成分**、**从信号中去除噪声**或**压缩音频或图像数据**。

尽管如此，这种方法有两个臭名昭著的问题：

1.  这种方法旨在应用于**完美周期性信号**。因此，如果信号是周期性的，FFT 可以完美地区分这些成分。在现实生活中，大多数信号都不是完美周期性的，这种方法会有一些泄漏。

1.  傅里叶变换假设所有频率成分**每次**（在整个信号中）都存在。但想想看，也许有时候你一周锻炼三次（***比如在夏天之前，我们都有罪**）有时候一周只锻炼一次。在现实生活中，**频率随时间变化**。

**[短时傅里叶变换](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.ShortTimeFFT.html#scipy.signal.ShortTimeFFT) (STFT)** 非常有用，因为它使用一个**滚动窗口**来考虑信号的片段，**使用 [汉宁窗](https://en.wikipedia.org/wiki/Hann_function) (或类似方法) 来施加周期性**，并允许你在不同的时间步长上进行傅里叶变换。

STFT 的结果是一个**图像**，它为你提供了每个时间和频率**成分的幅度**。

让我们举一个例子；让我们考虑一个信号，其频率从步长 = 0 到步长 = 1000，以及从步长 = 1000 到步长 = 2000 的更高频率。

大概就像这样：

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F4%26cellId%3D11&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F4%26cellId%3D11&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F4%26cellId%3D11&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F4%26cellId%3D11&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

如果我们运行短时傅里叶变换，我们可以清楚地看到**频率**变化的**时间**。

[`cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F4%26cellId%3D12&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F4%26cellId%3D12&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian`](https://cdn.embedly.com/widgets/media.html?src=https%3A%2F%2Fjovian.com%2Fembed%3Furl%3Dhttps%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F4%26cellId%3D12&dntp=1&display_name=Jovian&url=https%3A%2F%2Fjovian.ml%2Fpiero-paialunga%2Frollingwindow%2Fv%2F4%26cellId%3D12&key=a19fcc184b9711e1b4764040d3dc5c07&type=text%2Fhtml&scroll=auto&schema=jovian)

当你考虑一个信号具有多个成分，这些成分可能出现在你的长信号的不同时刻时，查看**频率**随**时间**变化的情况是一个好主意。

## 6. 结论

非常感谢您陪我读完这篇文章 :) 这对我来说意义重大 ❤

在这篇博客文章中，我们做了以下工作：

1.  我们通过我洗衣服的例子介绍了**滚动窗口的概念**。我们讨论了隔离信号的一部分，处理它，并存储数据的思想。

1.  我们使用了**滚动窗口来提取特征**。这可以在你的机器学习算法之前准备信号。

1.  我们展示了如何**通过滚动窗口平滑信号**。为了平滑信号，你可以将**滚动窗口**与**多项式拟合方法**结合起来。这被称为 Savitzky-Golay 滤波器。

1.  我们使用了**滚动窗口来检测信号的峰值**。我们遍历整个信号，并使用平均值和标准差来检测正负峰值。我们使用我们自己的自定义对象来完成这项工作。

1.  我们将**滚动窗口**应用于检测信号中何时出现特定频率。这是对**傅里叶变换**的改进，可以在频率随时间变化时使用。

## 7. 关于我！

再次感谢你抽出宝贵的时间。这对我们意义重大 ❤

我叫 Piero Paialunga，就是我这里的人：

![](img/5ab08df0206f9f023e9181d83a0e9809.png)

*图像由作者制作*

我是美国辛辛那提大学航空航天工程系的博士候选人，同时也是 Gen Nine 的机器学习工程师。我在博客文章和领英上谈论人工智能和机器学习。如果你喜欢这篇文章，并想了解更多关于机器学习的内容，以及跟随我的研究，你可以：

A. 在**[领英](https://www.linkedin.com/in/pieropaialunga/)**上关注我，我在那里发布所有故事 B. 订阅我的**[通讯](https://piero-paialunga.medium.com/subscribe)**。这将让你了解新故事，并有机会给我发短信，以接收你可能有的所有更正或疑问。C. 成为**[推荐会员](https://piero-paialunga.medium.com/membership)**，这样你就不会有“每月故事数量上限”的限制，你可以阅读我（以及成千上万的机器学习和数据科学顶级作家）关于最新技术的所有文章。D. 想和我合作？请查看我的收费和项目**[Upwork](https://www.upwork.com/freelancers/~017f9a75d13c030610)**！

如果你想要问我问题或者开始合作，请在这里或者**[领英](https://www.linkedin.com/in/pieropaialunga/)**上留言：

***[[email protected]](/cdn-cgi/l/email-protection)***
