# 将 Twitter 的异常检测算法移植到 Swift

> 原文：[`towardsdatascience.com/porting-twitters-anomaly-detection-algorithm-to-swift-c65dc602e809`](https://towardsdatascience.com/porting-twitters-anomaly-detection-algorithm-to-swift-c65dc602e809)

Twitter（现在称为 X）在 2015 年[开发了一个用于跟踪其数百万用户趋势的异常检测算法](https://blog.x.com/engineering/en_us/a/2015/introducing-practical-and-robust-anomaly-detection-in-a-time-series)。

> [**GitHub – twitter/AnomalyDetection: 使用 R 进行异常检测**](https://github.com/twitter/AnomalyDetection)

这个完全用 R 语言编写的包仍然非常实用。[它被设计成能够检测全局和局部异常](https://anomaly.io/anomaly-detection-twitter-r/index.html)，并且能够成功检测到各种异常。关于它可以检测和不能检测的完整列表，请查看[Anomaly.io 对原始算法的测试](https://anomaly.io/anomaly-detection-twitter-r/index.html)，因为它非常全面。

## **为什么移植到 Swift？**

为什么不呢？🤷‍♂️？我只是无聊。

## **理解 Twitter 的异常检测算法**

Twitter 的异常检测算法是一个统计框架，旨在检测时间序列数据集中的异常或离群值。

该算法有两个主要的核心组件。

+   **季节性分解**：该算法使用 STL（基于 LOESS 的季节性-趋势分解）将时间序列数据分解为三个组成部分：趋势、季节性和残差。

+   **极端学生化偏差（ESD）测试**：分解后，它对残差（即噪声或误差成分）应用 ESD 测试，这识别出偏离预期行为的数据点，即异常。

Twitter 的算法将这两者结合在一起，称之为[季节性混合 ESD（S-H-ESD）](https://github.com/twitter/AnomalyDetection)。

[该算法开发的完整文章可以在此找到](https://arxiv.org/abs/1704.07706)，但为了便于理解，我们可以将其分为几个部分：

### 第 1 步：季节性分解

第一步是将时间序列分解为三个组成部分：趋势、季节性和残差。

![季节性分解](img/e4ad0da68e46f7e64db3d23049962c34.png)

季节性分解

![](img/c45e73057ec010c6890e1b565736dbba.png)

### 第 2 步：极端学生化偏差（ESD）测试

分解后，对残差成分 R*t*应用[极端学生化偏差（ESD）测试](https://en.wikipedia.org/wiki/Grubbs's_test)。ESD 测试通过比较残差值与在假设它们服从正态分布的情况下残差的预期分布来识别潜在的离群值。通过这种方式，它能够识别离群值或异常。

![ESD 的测试统计量](img/711af9aadd3b5ac81f4f002d141b3fcb.png)

ESD 的测试统计量

![](img/f39636d0fe58256d7179e343671eed2a.png)

如果 ESD 值超过预定义的阈值，则该值被视为异常值。

### 过程中的混合部分是什么？

S-H-ESD 的“混合”部分用于在季节性环境中迭代应用 ESD 测试。而不是仅仅在原始时间序列上使用 ESD。[这比其相对的 S-ESD 计算成本更高，但更准确。](https://arxiv.org/pdf/1704.07706)

## **将代码移植到 Swift**

为了将其移植到 Swift，我使用了 Andrew Kane 制作的算法的 [Rust 版本](https://github.com/ankane/AnomalyDetection.rs)。Swift 与 Rust 更相似，所以适应性调整更容易。

一个展示 Rust 和 Swift 之间相似性的例子是，

**[Rust 示例从这里开始](https://github.com/ankane/stl-rust/blob/master/src/stl_result.rs#L15)**:

```py
pub(crate) fn strength(component: &amp;[f32], remainder: &amp;[f32]) -> f32 {
    let sr = component
        .iter()
        .zip(remainder)
        .map(|(a, b)| a + b)
        .collect::<Vec<f32>>();
    (1.0 - var(remainder) / var(&amp;sr)).max(0.0)
}
```

**[Swift 示例从这里开始](https://github.com/ambeckley/Seasonal-Trends-Decomposition-STL-Swift/blob/dec98db36a04e5f9210ec80009705b336f7a29c3/Sources/SeasonalTrendsDecomp/stl_result.swift#L23)**:

```py
public func strength(component: Array<Double>, remainder: Array<Double>) -> Double {
    let combined = zip(component, remainder)
    let sr = combined.map { (a, b) in a + b }
    return (1.0 - variation(series: remainder) / max(variation(series: sr), 0.0))
}
```

为了进行移植，我创建了三个包：

+   **[季节性趋势分解](https://github.com/ambeckley/Seasonal-Trends-Decomposition-STL-Swift)**

+   **[学生 t 分布](https://github.com/ambeckley/Normal-and-Student-T-distributions-Swift)**

+   **[异常检测 Swift](https://github.com/ambeckley/AnomalyDetection-Swift)**

我找不到一个执行季节性趋势分解或学生 t 分布的 Swift 包，所以我不得不创建那些。

异常检测包使用此函数执行实际的 [S-H-ESD 算法](https://github.com/ambeckley/AnomalyDetection-Swift/blob/main/Sources/AnomalyDetection/AnomalyDetection.swift#L77)：

```py
func detect_anoms(data: [Double], num_obs_per_period: user_size_t, k: Double, alpha: Double, one_tail: Bool, upper_tail: Bool, verbose: Bool) throws  -> [user_size_t] {

    // Set default value for k if it's not provided
    var k = k
    if k <= 0.0 {
        k = 0.1
    }

    let n = data.count

    // Ensure the data is long enough for at least two periods (for seasonal decomposition)
    guard !(n < num_obs_per_period * 2) else {
        print("Series has less than two periods")
        throw codeError.errorFromFit
    }

    // Ensure the data does not contain NaNs
    guard !data.contains(Double.nan) else {
        print("Series contains NaNs")
        throw codeError.errorFromFit
    }

    // Perform seasonal decomposition using STL (Seasonal-Trend decomposition using LOESS)
    // This decomposes the time series into trend, seasonal, and residual components.
    let data_decomp: StlResult
    var decomp = StlParams(ns: user_size_t(data.count * 10) + 1, robust: true)

    do {
        // Fit STL decomposition to the data
        data_decomp = try decomp.fit(series: data, period: num_obs_per_period)
    } catch {
        print("Could not resolve seasonal decomposition")
        throw codeError.errorFromFit
    }

    // Extract seasonal component of the decomposition
    let seasonal = data_decomp.seasonal

    // Copy the original data to modify it for anomaly detection
    var data = data

    // Compute the median of the original data (used for center alignment)
    let med = median(data: data)

    // Adjust the data by removing seasonal component and adding the global median
    // This step ensures we remove the seasonal effects from the data before anomaly detection
    for i in 0..<n {
        data[i] -= seasonal[i] + med
    }

    // Initialize counters and variables for anomaly detection
    var num_anoms: user_size_t = 0
    let max_outliers = Double(n) * k  // The maximum number of outliers to detect
    var anomalies = [user_size_t]()   // List to store indices of detected anomalies

    // Prepare an array of indices (sorted by data values)
    var indexes = Array(0..<n)
    indexes = indexes.sorted(by: { data[$0] < data[$1] })

    // Sort the data to facilitate outlier detection
    data.sort(by: <)

    // Iterate to find anomalies, removing the most extreme outliers in each iteration
    for i in 1...user_size_t(max_outliers) {
        if verbose {
            print("(i) / (Int(max_outliers)) completed")
        }

        // Calculate the median of the current data (residuals)
        let ma = median(data: data)

        // Array to store the absolute deviations of data points from the median
        var ares = [Double]()

        // Calculate deviations depending on whether it's a one-tailed or two-tailed test
        if one_tail {
            if upper_tail {
                // Upper-tail test: deviations are measured as data point - median
                for i in data.indices {
                    ares.append(data[i] - ma)
                }
            } else {
                // Lower-tail test: deviations are measured as median - data point
                for i in data.indices {
                    ares.append(ma - data[i])
                }
            }
        } else {
            // Two-tailed test: deviations are the absolute value of data point - median
            for i in data.indices {
                ares.append(abs(data[i] - ma))
            }
        }

        // Calculate the median absolute deviation (MAD) of the data
        let data_sigma = mad(data: data, med: ma)

        // Skip if MAD is zero (this means all points are the same)
        if data_sigma == 0.0 {
            break
        }

        // Find the most extreme data point (outlier) by comparing deviations
        var r0 = Double()
        var idx = Int()
        if ares[0] > ares[ares.count - 1] {
            r0 = ares[0]
            idx = 0
        } else {
            r0 = ares[ares.count - 1]
            idx = ares.count - 1
        }

        // Compute the Studentized deviate (r) for the current most extreme point
        let r = r0 / data_sigma

        // Store the index of the detected anomaly
        anomalies.append(user_size_t(indexes[idx]))

        // Remove the detected outlier from the data and indexes
        data.remove(at: idx)
        indexes.remove(at: idx)

        // Calculate the significance level (p-value) for the current iteration
        let p = if one_tail {
            1.0 - Double(alpha) / (Double(n) - Double(i) + 1.0)
        } else {
            1.0 - Double(alpha) / (2.0 * (Double(n) - Double(i) + 1.0))
        }

        // Calculate the critical value from the Student's t-distribution (using the percentile function)
        let t = Double(StudentsT().ppf(p: Double(p), n: Double(Double(n) - Double(i) - 1.0)))

        // Calculate the threshold (lam) using the Studentized deviate formula
        let lam = Double(Double(t) * (Double(n) - Double(i)))/sqrt(((Double(n)-Double(i)-1.0) + t * t) * (Double(n) - Double(i) + 1.0))

        // If the deviate exceeds the threshold, we consider it an anomaly
        if r > lam {
            num_anoms = user_size_t(i)
        }
    }

    // Prepare the final list of anomaly indices
    var anomaliesReal = [user_size_t]()
    for i in 0..<num_anoms {
        anomaliesReal.append(anomalies[Int(i)])
    }

    // Sort the list of anomalies by index
    anomaliesReal.sort(by: <)

    // Return the final list of detected anomalies (by their indices)
    return anomaliesReal
}
```

### 第一步：输入验证：

```py
var k = k
if k <= 0.0 {
    k = 0.1
}

let n = data.count

guard !(n < num_obs_per_period * 2) else {
    print("Series has less than two periods")
    throw codeError.errorFromFit
}
guard !data.contains(Double.nan) else {
    print("Series contains NaNs")
    throw codeError.errorFromFit
}
```

首先是确保输入有效。

+   **`k`** 是一个参数，用于确定要检测的最大异常值数量。如果 `k` 小于或等于 0，则将其设置为默认值 `0.1`。

+   **`n`** 是数据长度。代码检查数据长度是否足够长，可以容纳至少两个完整的季节数据周期，通过 `n >= num_obs_per_period * 2` 来实现。

+   最后，代码检查数据集中是否有任何 `NaN` 值。

### 第二步：**季节性分解（STL）**

```py
let data_decomp: StlResult
var decomp = StlParams(ns: user_size_t(data.count * 10) + 1, robust: true)

do {
    data_decomp = try decomp.fit(series: data, period: num_obs_per_period)
} catch {
    print("Could not resolve seasonal decomposition")
    throw codeError.errorFromFit
}

let seasonal = data_decomp.seasonal
```

下一步是处理时间序列数据的 **季节性分解**。这是 **S**-H-ESD 中的 **S**。

+   **STL** 用于将数据分解为其趋势、季节和残差成分。

+   **`decomp.fit(series: data, period: num_obs_per_period)`** 是将 STL 分解拟合到时间序列 `data` 并具有周期 `num_obs_per_period` 的方法。

+   **`seasonal`** 是分解的季节成分，它从结果中提取出来，这代表了数据的周期性波动。

季节成分（**`seasonal`**）将在之后从原始数据中减去，以去除季节性并关注残差中的异常/异常值。

### 第三步：**数据调整（去趋势和去季节性）**

```py
var data = data
let med = median(data: data)

for i in 0..<n {
    data[i] -= seasonal[i] + med
}
```

第 3 步通过去除季节成分和趋势来调整数据，确保剩余数据围绕中位数中心。

+   **`median(data: data)`**：此函数计算数据的全局中位数。在这里，中位数被用作中心趋势的稳健度量。

+   然后通过减去每个点的相应季节成分（`seasonal[i]`），然后加上全局中位数（`med`）来调整`data`数组。这确保了数据变得**去趋势**和**去季节化**，这使得检测偏离预期模式的异常变得更容易，这对于检测至关重要。

### 第 4 步：**迭代异常检测**

S-**H**-ESD 的“**混合**”部分是其迭代过程，这对于算法至关重要。

### 初始化

```py
var num_anoms: user_size_t = 0
let max_outliers = Double(n) * k
var anomalies = [user_size_t]()

var indexes = Array(0..<n)
indexes = indexes.sorted(by: { data[$0] < data[$1] })

data.sort(by: <)
```

首先，我们必须初始化变量并排序数据。

+   **`max_outliers`**是检测的最大异常值数量，设置为`k * n`，其中`n`是数据点的数量，`k`由用户选择。这为检测到的异常数量设置了一个上限，并且当达到这个点时，它将不再检测更多的异常。

+   **`indexes`**数组持有数据点的索引，并按数据值排序。排序有助于比较哪些数据点在偏差方面最极端。

+   **`data.sort(by: <)`**我们排序数据以确保我们可以轻松找到最极端的值，即异常值。

### 逐次检测异常值

```py
for i in 1...user_size_t(max_outliers) {
    if verbose {
        print("(i) / (Int(max_outliers)) completed")
    }

    let ma = median(data: data)
    var ares = [Double]()

    if one_tail {
        if upper_tail {
            for i in data.indices {
                ares.append(data[i] - ma)
            }
        } else {
            for i in data.indices {
                ares.append(ma - data[i])
            }
        }
    } else {
        for i in data.indices {
            ares.append(abs(data[i] - ma))
        }
    }
```

这个循环通过测量每个数据点与中位数的偏差来检测异常。这使得它比仅仅 S-ESD 计算更昂贵，因为它的复杂度为 O(n² log n)，其中 n 是数组中数据的数量。

+   **残差的均值**（`ma`）在每一步重新计算。

+   **中位数偏差**（`ares`）为每个数据点计算：

+   **单尾检验**是当`one_tail`为`true`时，偏差是根据我们是在检测上尾还是下尾的异常来计算的。

+   **双尾检验**是当`one_tail`为`false`时，偏差是每个数据点与中位数之间的绝对差。

### 计算 MAD（中位数绝对偏差）

```py
 let data_sigma = mad(data: data, med: ma)

    if data_sigma == 0.0 {
        break
    }
```

**中位数绝对偏差（MAD）**被计算以缩放偏差。

+   **`mad(data: data, med: ma)`**：此函数计算 MAD，它是数据中扩散/变异性的度量。它衡量数据点偏离中位数的程度。

+   如果 MAD 为 0，这意味着所有数据点都相同，则循环中断，因为无法检测到更多的异常值。

### 学生化偏差和异常检测

```py
 var r0 = Double()
    var idx = Int()
    if ares[0] > ares[ares.count - 1] {
        r0 = ares[0]
        idx = 0
    } else {
        r0 = ares[ares.count - 1]
        idx = ares.count - 1
    }

    let r = r0 / data_sigma
    anomalies.append(user_size_t(indexes[idx]))
    data.remove(at: idx)
    indexes.remove(at: idx)
```

接下来，我们必须计算**学生化偏差**并检测最极端的异常值或异常。

+   **`r0`**是从序列中选择与中位数最大的偏差，并找到其索引（`idx`）。

+   **`r`** 是**标准化偏差**，我们通过将偏差（`r0`）除以 MAD（`data_sigma`）来计算它。这给出了一个标准化的度量，表示数据点相对于其他数据点的极端程度。

+   如果这个偏差很大，数据点被认为是异常值/异常。

+   将检测到的异常指数添加到`anomalies`列表中，并将数据点从数据中移除，确保未来的迭代基于剩余的数据集。

### 统计显著性（阈值计算）

```py
 let p = if one_tail {
        1.0 - Double(alpha) / (Double(n) - Double(i) + 1.0)
    } else {
        1.0 - Double(alpha) / (2.0 * (Double(n) - Double(i) + 1.0))
    }

    let t = Double(StudentsT().ppf(p: Double(p), n: Double(Double(n) - Double(i) - 1.0)))

    let lam = Double(Double(t) * (Double(n) - Double(i)))/sqrt(((Double(n)-Double(i)-1.0) + t * t) * (Double(n) - Double(i) + 1.0))

    if r > lam {
        num_anoms = user_size_t(i)
    }
}
```

最后，我们必须确定检测到的偏差是否具有统计学意义。

+   **`p`** 即**p 值**，用于统计显著性，它基于之前是单尾测试还是双尾测试来计算。

+   **`StudentsT().ppf(p: p)`** 是**学生 t 分布**的百分位数，它是基于给定的**p 值**和自由度计算的。基于数据点的数量和当前迭代。

+   **`lam`** 是临界阈值，它使用标准化偏差公式计算。如果偏差`r`超过这个阈值，数据点被认为是显著的异常值或异常。

### 第 5 步：**最终确定和返回结果**

```py
var anomaliesReal = [user_size_t]()
for i in 0..<num_anoms {
    anomaliesReal.append(anomalies[Int(i)])
}

anomaliesReal.sort(by: <)
return anomaliesReal
```

在我们完成循环后，检测到的异常索引将被排序并返回。

+   **`anomaliesReal`** 是一个数组，它包含检测到的异常的索引。

+   异常指数按升序排序，以便按数据中出现异常的顺序返回异常。

+   函数返回排序后的异常指数列表。（注意它不返回异常，而是返回数据中存在异常的位置）

## 测试和验证

为了测试结果并确保一切正常工作，我创建了一个测试应用程序来使用异常检测包并可视化结果。

[代码可以在这里找到。](https://github.com/ambeckley/Anomaly-Detection-App-Ios?tab=readme-ov-file)

![应用 Alpha 值前（未检测）由我的 ADS App 创建的图像](img/be9483d3e107b12a3f9984cb9a5a4e86.png)

应用 Alpha 值前（未检测）由我的 ADS App 创建的图像

![应用 Alpha 值（检测）后由我的 ADS App 创建的图像](img/8086ee9ace005f2e197358e92d382939.png)

应用 Alpha 值（检测）后由我的 ADS App 创建的图像

## **展望未来：扩展 Swift 异常检测框架**

将此项目转换为 Swift 让我了解了不同的异常检测系统。如果我有空闲时间，我希望能够更多地扩展它们，但如果您有任何关于我应该查看哪些其他异常检测算法的想法，或者关于如何在项目中使用这些算法的创意想法，请告诉我。

感谢阅读！

阿伦·贝克利
