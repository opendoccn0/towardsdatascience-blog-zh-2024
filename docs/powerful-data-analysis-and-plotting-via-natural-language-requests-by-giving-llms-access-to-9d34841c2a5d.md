# 通过给予 LLMs 访问权限，通过自然语言请求进行强大的数据分析和绘图

> 原文：[`towardsdatascience.com/powerful-data-analysis-and-plotting-via-natural-language-requests-by-giving-llms-access-to-9d34841c2a5d`](https://towardsdatascience.com/powerful-data-analysis-and-plotting-via-natural-language-requests-by-giving-llms-access-to-9d34841c2a5d)

![作者从自己的网络应用屏幕截图中拼凑的图](img/9d411dc09121871939788c5ece827df7.png)

作者从自己的网络应用屏幕截图中拼凑的图

## 简介：使用大型语言模型自动化数据分析

最近我开始探索如何使用大型语言模型（LLMs）来自动化数据分析，这样你就可以用自然形式向它们提出关于数据集的问题，它们会通过生成和运行代码来回答。所有这些都被实现为一个网络应用，我（以及你！）可以尝试这种方法的强大之处和局限性，目前完全依赖于编写纯 JavaScript 程序：

> [**通过自然语言探索数据分析——LLMs 方法 1**](https://towardsdatascience.com/exploring-data-analysis-via-natural-language-approach-1-224965d1fb16)

正如我在那篇文章中解释的，我的主要兴趣是解决以下问题：

> *我能否用我自己的话向 LLM 提出关于数据集的问题，并让它用回答这些问题所需的数学或脚本解释这些问题的含义？*

在那里报告的几次测试之后，我确定了几个限制，这些限制坦白地说，阻止了最有意思的应用。具体来说，虽然 GPT-3.5-turbo 和 GPT-4 都表现出对用户查询的理解，并且可以为各种数据分析任务生成适当的代码，但在处理复杂数学运算和一定复杂性的请求时，挑战就出现了。我说的并不是非常高的复杂性；例如，两个 LLM 都能生成运行线性回归的正确代码，但在二次拟合上失败了，而且在尝试实现如主成分分析（PCA）的程序时完全迷失方向。更糟糕的是，它们通常甚至不会“意识到”任务对他们来说太复杂了，生成的代码在快速检查时看起来还不错（例如，PCA 程序尝试调用奇异值分解，SVD），有时甚至不会崩溃，但却是完全错误的。

特别值得注意的是，与这篇新文章相关，有时 LLMs 创建的代码尝试调用根本不存在的函数。例如，对于上述具有挑战性的任务，一些运行尝试在请求二次拟合时调用如*polyfit(x,y,2)*的函数，或者在请求主成分分析（PCA）时调用*SVD(m)*或*PCA(m)*。由于这些函数在环境中不存在，这些程序就会直接崩溃。

这个观察激发了这个核心想法，即实际上为 LLMs 提供：

+   能够利用的图书馆访问权限，解释哪些具体的图书馆可用，并在提示中提供示例用法。

+   程序环境提供的自定义函数，在提示中解释和举例说明如何使用它们。

那么，在这篇新文章中，我将我的主要问题细化如下：

> 我能否用我自己的话向一个 LLM 提问关于一个数据集，并让它用解答这些问题所需的数学或脚本语言来解释这些提问，**由库和自定义函数辅助**？

（注意我现在添加的“由库和自定义函数辅助”）。

**简短回答：是的，你将获得一个极其强大的工具！（可在网上试用）。**

**长篇回答：是的，你将获得一个极其强大的工具，它可以运行高级拟合和优化问题、绘制图形等等（包括二次拟合和主成分分析：）遵循我的风格，附有代码和在线可试用的网络应用程序。**

**继续阅读，了解这一切是如何工作的，在一个涉及大量编程、特别是 JavaScript、API 调用、LLM、LLM 提示优化等等的项目中。或者简单地在线使用这个网络应用程序。**

## 选择与 OpenAI 语言模型兼容的数学 JavaScript 库

我的第一步是探索，非编程地，我可以告诉程序使用哪些 JavaScript 库。

做这件事真是太好了！为什么？因为我真的很喜欢一个叫做 LALOLIB 的图书馆（关于它的信息[在这里](https://towardsdatascience.com/websites-for-statistics-and-data-analysis-on-every-device-ebf92bec3e53))，但结果发现 OpenAI 的模型甚至都不知道它。相反，在与 ChatGPT 使用 GPT-3.5-turbo 进行对话时，我发现这个 LLM 确实知道另一个叫做 numeric.js 的好图书馆，甚至知道如何用它来解决问题：

> **我：** 你好，你知道 lalolib，这个用于数学的 JS 库吗？
> 
> **ChatGPT (GPT-3.5-turbo)：** 截至 2022 年 1 月我的最后一次知识更新，我没有关于名为 "lalolib" 的数学 JavaScript 库的特定信息。这个库可能是在那个日期之后创建或变得流行，或者它可能并不广为人知。
> 
> **[...]**
> 
> **我：** 你知道 numeric.js 吗？
> 
> **ChatGPT (GPT-3.5-turbo)：** 截至 2022 年 1 月我的最后一次知识更新，Numeric JavaScript（numeric.js）是一个用于 JavaScript 中的数值计算的库。它提供了处理矩阵、线性代数运算和其他数学计算的功能。该库旨在将数值计算能力带到使用 JavaScript 的网络应用程序和环境。
> 
> 下面是关于 numeric.js 的几个要点：
> 
> 矩阵运算：numeric.js 允许你执行各种矩阵运算，如矩阵乘法、求逆、特征值分解等等。
> 
> 线性代数：该库提供了求解线性方程组、最小二乘问题和奇异值分解的函数。
> 
> 积分和微分：numeric.js 支持数值积分和微分，这是科学计算中的常见任务。
> 
> 文档：该库通常附带文档，概述了可用的函数及其使用方法。这些文档通常可以在库的官方网站或其 GitHub 仓库中找到。
> 
> **[…]**
> 
> **我**：让我们看看，你是如何使用 numeric.js 来拟合一个二次函数的？
> 
> **ChatGPT (GPT-3.5-turbo)**：要在 JavaScript 中使用 numeric.js 进行二次拟合，你可以使用 numeric.uncmin 函数以及适当的二次模型。以下是一个基本示例：
> 
> 假设你有一个包含 x 值（xData）和相应的 y 值（yData）的数组，你可以定义一个二次模型函数，设置优化问题，并使用 numeric.uncmin 来找到使预测值和实际 y 值之间平方差之和最小的系数。
> 
> 这里是一个代码片段示例：
> 
> // 样本数据 const xData = [1, 2, 3, 4, 5]; const yData = [3.1, 7.8, 12.4, 21.5, 30.2];
> 
> […正确的代码片段随后…]
> 
> 在这个例子中，[…代码解释随后…]

哇，这非常令人鼓舞！

如果你回忆起我之前的文章，GPT-3.5-turbo 和 GPT-4 在将 x 拟合到 y 的二次多项式上都有所挣扎。在这里，GPT-3.5-turbo 似乎知道如何使用 numeric.js 的 **uncmin** 函数，这是一个无约束最小化函数，来解决这个问题。所以，正如法语使用者所说的那样，我决定将 numeric.js 集成到我的网络应用程序中，用于自动数据分析。

如果你回忆起我之前的文章，GPT-3.5-turbo 和 GPT-4 都非常擅长抓住用户的提问或请求的精髓，然后提供代码来解决简单的问题，但对于涉及相对复杂过程的问题则有所挣扎。例如，线性拟合是可行的，但二次拟合则不行。现在，通过上述测试，我知道 GPT-3.5-turbo（因此可能还有 GPT-4）可以通过使用 numeric.js 的 **uncmin** 来解决这个问题。同样，我预计 LLMs 可以使用 numeric.js 内置函数进行其他数据分析任务。现在，让我们看看如何在网络应用程序中应用这种方法，然后对其进行全面测试。

## 使用 numeric.js 组合方法

我对之前文章中报告的第一个（更简单）方法所做的修改实际上非常少：

+   在标题中引用 **numeric.js**

+   在提示中告诉 LLM 它可以在环境中使用 numeric.js。

要源 numeric.js，我简单地添加了这一行：

```py
<script src="https://cdnjs.cloudflare.com/ajax/libs/numeric/1.2.6/numeric.min.js"></script>
```

要告诉大型语言模型（LLM）numeric.js 可用于使用，我在提示的 **系统** 部分插入了以下句子：

> "您手头有 numeric.js 作为库来简化数学运算。"

我没有提供任何说明 numeric.js 在提示中使用的问题-脚本对的示例，但正如你将看到的，这种方法是有效的，而且相当不错。可能还有改进的空间，添加如何使用库的示例可能会帮助系统表现得更好。

让我们看看一些 OpenAI 的 LLM 通过应用 numeric.js 解决的请求示例，然后看看如何从这些结果构建。我首先会向你展示 LLM 对那些在第一种方法中不起作用的问题的回答，其中 app/LLM 缺乏对“高级”数学库的访问：二次拟合和主成分分析。

### 二次拟合

从在 GPT-3.5-turbo 和 GPT-4 上均因未提供库而失败的相同请求开始：

**> 用户:** 在 X 轴上以样本 A 为基准，在 Y 轴上以样本 J 为基准进行二次拟合

**> StatBot: – – – [**有趣的事实：我给这个网络应用起了一个暂定的名字：“StatBot”!**]**

```py
var nColumns = datatable[0].length;
var nRows = datatable.length;
var columnNames = 'sample A, sample B, sample X, sample Y, sample J';
var rowNames = 'Variable 1, Variable 2, Variable 3, Variable 5, Variable 7, Variable 8, Variable 9, Variable 10';

// Find the indices of sample A and sample J
var columnNamesArr = columnNames.split(', ');
var sampleAIndex = columnNamesArr.indexOf('sample A');
var sampleJIndex = columnNamesArr.indexOf('sample J');

// Create arrays to store the x and y values
var xValues = [];
var yValues = [];

// Populate the x and y arrays with the corresponding values from the datatable
for (var r = 0; r < nRows; r++) {
  xValues.push(datatable[r][sampleAIndex]);
  yValues.push(datatable[r][sampleJIndex]);
}

// Run a quadratic fit using numeric.js
var coefficients = numeric.uncmin(function(coef) {
  var sum = 0;
  for (var i = 0; i < xValues.length; i++) {
    var x = xValues[i];
    var y = yValues[i];
    var predictedY = coef[0] + coef[1] * x + coef[2] * x * x;
    sum += Math.pow(predictedY - y, 2);
  }
  return sum;
}, [0, 0, 0]).solution;

// Format the coefficients as a string
var answer = "The quadratic fit for sample A in the X axis vs sample J in the Y axis is: y = " + coefficients[0].toFixed(2) + " + " + coefficients[1].toFixed(2) + "x + " + coefficients[2].toFixed(2) + "x²";
return answer;
```

**> StatBot:** 运行代码…

**> StatBot:** X 轴上以样本 A 为基准，Y 轴上以样本 J 为基准的二次拟合为：y = 5.54 + 1.40x + -0.09x²

现在让我们比较在数据分析程序中运行相同多项式回归的输出：

![由作者创建的图表。](img/19b3020d025e78e99daddb4fcc681aa0.png)

由作者创建的图表。

明白了！

现在，让我们看看 LLM 结合 numeric.js 是否能够处理二次函数可能截取 y 值两次或一次也不截取的事实。让我们看看第一种情况：

**> 用户:** 在 X 轴上以样本 A 为基准，在 Y 轴上以样本 J 为基准进行二次拟合，然后使用此方程告诉我 y=2 时的 x 值

**> StatBot:**

```py
var nColumns = datatable[0].length;
var nRows = datatable.length;
var columnNames = 'sample A, sample B, sample X, sample Y, sample J';
var rowNames = 'Variable 1, Variable 2, Variable 3, Variable 5, Variable 7, Variable 8, Variable 9, Variable 10';

// Find the indices of sample A and sample J
var sampleAIndex = columnNames.split(', ').indexOf('sample A');
var sampleJIndex = columnNames.split(', ').indexOf('sample J');

// Create arrays to store the x and y values
var xValues = [];
var yValues = [];

// Populate the x and y arrays with the corresponding values from the datatable
for (var r = 0; r < nRows; r++) {
  xValues.push(datatable[r][sampleAIndex]);
  yValues.push(datatable[r][sampleJIndex]);
}

// Run a quadratic fit using numeric.js
var coefficients = numeric.uncmin(function(coef) {
  var a = coef[0];
  var b = coef[1];
  var c = coef[2];
  var residuals = yValues.map(function(y, i) {
    var x = xValues[i];
    return y - (a * x * x + b * x + c);
  });
  return numeric.norm2(residuals);
}, [0, 0, 0]);

// Extract the coefficients from the result
var a = coefficients.solution[0];
var b = coefficients.solution[1];
var c = coefficients.solution[2];

// Solve the quadratic equation for y = 2
var discriminant = b * b - 4 * a * (c - 2);
var x1 = (-b + Math.sqrt(discriminant)) / (2 * a);
var x2 = (-b - Math.sqrt(discriminant)) / (2 * a);

// Return the answer as a string
var answer = "The value of x for which y = 2 is " + x1.toString() + " or " + x2.toString();
return answer;
```

**> StatBot:** 运行代码…

**> StatBot:** 当 y = 2 时，x 的值为-2.2237250258055816 或 18.39907145383322

![由作者创建的图表。](img/c5bc5a54e18c07eb83129b53c1fb7d4d.png)

由作者创建的图表。

现在，让我们看看如果我们要求 y 值为 20（如图所示，没有实数可以使函数取该值）的 x 值会发生什么：

LLM 编写了完全相同的代码，但运行时返回 NaN（来自负数的平方根）：

**> StatBot:** 当 y = 20 时，x 的值为 NaN

现在，如果我提醒 LLM 可能没有解决方案，程序会检查这一点并相应地做出反应：

**> 用户:** 在 X 轴上以样本 A 为基准，在 Y 轴上以样本 J 为基准进行二次拟合，然后使用此方程告诉我 y=20 时的 x 值（考虑没有实数满足这一条件的情况！）

**> StatBot:**

```py
var nColumns = datatable[0].length;
var nRows = datatable.length;
var columnNames = 'sample A, sample B, sample X, sample Y, sample J';
var rowNames = 'Variable 1, Variable 2, Variable 3, Variable 5, Variable 7, Variable 8, Variable 9, Variable 10';

// Extract the data for sample A and sample J
var sampleAData = [];
var sampleJData = [];
for (var r = 0; r < nRows; r++) {
  for (var c = 0; c < nColumns; c++) {
    if (columnNames.split(', ')[c] === 'sample A') {
      sampleAData.push(datatable[r][c]);
    }
    if (columnNames.split(', ')[c] === 'sample J') {
      sampleJData.push(datatable[r][c]);
    }
  }
}

// Define the quadratic function
function quadraticFunc(coefficients, x) {
  return coefficients[0] * x * x + coefficients[1] * x + coefficients[2];
}

// Define the objective function for uncmin
function objectiveFunc(coefficients) {
  var sum = 0;
  for (var i = 0; i < sampleAData.length; i++) {
    var predictedY = quadraticFunc(coefficients, sampleAData[i]);
    sum += Math.pow(predictedY - sampleJData[i], 2);
  }
  return sum;
}

// Initial guess for the coefficients
var initialCoefficients = [1, 1, 1];

// Run the quadratic fit using uncmin
var result = numeric.uncmin(objectiveFunc, initialCoefficients);

// Check if a real number satisfies y = 20
var xForY20 = null;
if (result.found) {
  var coefficients = result.solution;
  var discriminant = coefficients[1] * coefficients[1] - 4 * coefficients[0] * (coefficients[2] - 20);
  if (discriminant >= 0) {
    var x1 = (-coefficients[1] + Math.sqrt(discriminant)) / (2 * coefficients[0]);
    var x2 = (-coefficients[1] - Math.sqrt(discriminant)) / (2 * coefficients[0]);
    if (x1 >= Math.min.apply(null, sampleAData) &amp;&amp; x1 <= Math.max.apply(null, sampleAData)) {
      xForY20 = x1;
    }
    if (x2 >= Math.min.apply(null, sampleAData) &amp;&amp; x2 <= Math.max.apply(null, sampleAData)) {
      xForY20 = x2;
    }
  }
}

// Construct the answer string
var answer = "The value of x for which y = 20 is ";
if (xForY20 !== null) {
  answer += xForY20.toString();
} else {
  answer += "no real number satisfies this condition";
}

return answer;
```

**> StatBot:** 运行代码…

**> StatBot:** 当 y = 20 时，满足该条件的 x 值不是实数

好吧，这不是最好的答案，但至少它编写了处理平方根参数可能为负数的代码！

### 主成分分析和新的途径

主成分分析是第一种方法失败的另一个大问题，甚至没有接近。

在我之前的一篇文章中，我报告了 LLMs 在执行 PCA 时遇到了极大的困难，尝试了一些听起来正确但实际上是错误的方法，或者涉及调用环境中不存在的函数。在最理想的情况下，GPT-4 回复说计算 PCA 超出了它的范围。

现在，我尝试让 LLMs 理解我对 PC 分析的要求，并随意使用 numeric.js 来整理它。GPT-3.5-turbo 和 GPT-4 都理解了他们可以通过 numeric.js 来标准化数据，计算协方差矩阵，然后运行奇异值分解（SVD）。然而，他们编写的所有代码最终都失败了，原因各不相同。

因此，不，LLMs 似乎无法自己计算 PCA，甚至没有通过外部库整理出复杂的 SVD 过程。当然，这可能是全部都是提示的问题，但如果是这样，我就无法解决这个问题了。

## 添加自定义函数

尽管结果消极，但这个观察促使我着手进行另一个重要的补充，这是我从构建基于 LLM 的数据分析 web 应用的早期想法中就已经考虑过的。我指的是在 web 应用中构建自定义函数，并在提示中告诉 LLM 这些函数。

所以，为了将这个想法应用到执行 PCA 上，我拿了一篇关于 JavaScript 中 PCA 的旧文章：

> [**主成分分析 definitive 指南**](https://towardsdatascience.com/the-definitive-guide-to-principal-components-analysis-84cd73640302)

我基于它编写了一个函数，并将其集成到 web 应用中。以下是这个函数，它直接进入我的 web 应用的主体部分——非常重要，这样它就可以被环境中的其他代码访问，包括由 LLM 生成的代码：

```py
function pca(matrixin) {
  //Step 1: setup matrices and variables 
  var matrix = matrixin
  var nvariables = matrix.length
  var nobjects = matrix[0].length

  //Mean-center the matrix
  var averages=[]
  for (i=0;i<nvariables;i++) {
    var tmp=0
    for (j=0;j<nobjects;j++) {
      tmp=tmp+matrix[i][j]
    }
    averages.push(tmp/nobjects)
  }

  var X = [];
  for (i=0;i<nvariables;i++) {
    var tmp=[]
    for (j=0;j<nobjects;j++) {
      tmp.push(matrix[i][j] - averages[i])
    }
    X.push(tmp)
  }

  //Step 2: get covariance matrix
  var covar = []
  for (i=0;i<nvariables;i++) {
    var tmp = []
    for (j=0;j<nvariables;j++) {
      tmp.push(0)
    }
    covar.push(tmp)
  }

  for (i=0;i<nvariables;i++) {
    for (j=0;j<nvariables;j++) {
      for (k=0;k<nobjects;k++) {
        covar[i][j] = covar[i][j] + X[i][k]*X[j][k]
      }
      covar[i][j] = covar[i][j] / nobjects
    }
  }

  // Step 3: Perform SVD
  const svdResult = numeric.svd(covar);

  console.log(svdResult); //to know if SVD worked

  //Step 4: Project data
  var projection = []
  var pc1 = 0, pc2 = 0
  var UU = svdResult.U
  var latent = svdResult.S

  for (i=0; i<nobjects; i++) {
    pc1=0
    pc2=0
    for (j=0;j<nvariables;j++) {
      pc1 = pc1 + UU[j][0] * X[j][i]
      pc2 = pc2 + UU[j][1] * X[j][i] 
    }
    var tmp = []
    tmp.push(pc1)
    tmp.push(pc2)
    projection.push(tmp)
  }

  console.log(projection) //to check it quickly in the console

  return {
    UU, //loadings for all variables
    latent, //latent
    projection, //projections of orig data on PC1 and PC2
  };
}
```

由于 LLM 不知道这个函数的存在，我们必须在提示中传递这个信息。在这个过程中，我也有机会解释如何使用这个函数。

这是我在提示中添加的句子：

> "您可以直接访问一些函数，例如 pca()，它接受一个 nRows 变量 x nColumns 对象（如 datatable）的矩阵，并返回所有变量的加载量、每个主成分的变异贡献百分比以及原始数据在 PC1 和 PC2 上的投影，分别作为 result.UU、result.latent 和 result.projection。"

注意添加的句子不仅说明了函数（**pca()**）可供使用，而且还说明了它接受一个给定形状的矩阵，其中变量在行中，对象在列中，并且它返回一个名为**result**的对象中的输出，该对象包含所有变量的加载量、每个主成分的变异贡献百分比以及原始数据在 PC1 和 PC2 上的投影，分别位于***result.UU***、***result.latent***和***result.projection***中。这些解释至关重要，因为否则 LLM 无法知道你如何实现该函数。

这里你可以看到程序正在运行。如果我只是要求它“*运行 PCA*”，程序就会运行，但输出有点杂乱，因为它包含了所有输出，并且没有格式化。所以，对于下面显示的例子，我要求“*运行 PCA 并显示所有 5 个样本的 PC1 和 PC2 的 HTML 表格*”：

![作者创建的图（来自他自己的网页应用截图）](img/58e15121a9b384010600fb3709df0d14.png)

作者创建的图（来自他自己的网页应用截图）。

太棒了，不是吗！

注意它如何平滑地调用自定义 **pca()** 函数，以及它如何平滑地从数组 ***result.projection*[]** 中提取主成分。

这个具体的例子证明，你可以为你的 LLM 提供任何你需要的函数或过程。这比仅仅依赖 LLM 或甚至使用 LLM 和库有两大优势：

+   你可以克服 LLM 固有的限制，做得尽可能复杂（只要你在提示中解释 LLM 如何使用你的函数）。

+   你对运行的代码拥有完全的控制权，只需将 LLM 作为信息流和数据处理/分析步骤的高级组织者即可。

更广泛地说，提供个性化函数的可能性为能够执行高度特定和复杂分析的聊天机器人系统打开了一扇门。

> 更广泛地说，提供个性化函数的可能性为能够执行高度特定和复杂分析的聊天机器人系统打开了一扇门。

## 尝试数据绘图库

到目前为止我们所看到的数据分析很酷，但如果我们不能显示图形，它的范围就相当有限和狭窄。

除了这一点，嗯……我们可以做到！

如何实现？简单来说，就是通过引入一个用于图形的 JS 库，并告诉 LLM 它在环境中可用，就像我们对待 numeric.js 一样。

在这里，我测试了 Google Charts 的使用，这是一个交互式数据绘图库，可能不是最强大的，但确实灵活、免费、易于使用和编写代码，而且——最重要的是——被 OpenAI 的 LLMs 所熟知。

> [**图表 | Google 开发者**](https://developers.google.com/chart)

再次强调，对网页应用源代码的添加相当小。首先，为了引入库，我在标题中添加了以下内容：

```py
<script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
```

第二，我的 JavaScript 代码的第一行在网页加载时运行，以加载 Google Charts 库，这样当 LLM 生成的代码需要它时，它就已经准备好了：

```py
google.charts.load('current', {'packages':['corechart']});
```

然后，在提示的**系统**部分，我添加了这句话来告诉 LLM 它可以使用这个库，同时也有机会告诉它用于绘图显示的 HTML **div** 元素：

> “对于图形，你手头有 Google 图表，你可以在名为 chat-div 的 div 中放置图表。”

### 测试自动化数据绘图

这真的很令人兴奋！

看看我是多么容易地告诉程序进行散点图，比较表格中的两列与第三列，指出我想要每个轴上的哪一个，以及我想要看到什么颜色：

![由作者创建的图（来自他自己的网页应用截图）](img/1bab0443b90bfb7953261aba924307b3.png)

由作者创建的图（来自他自己的网页应用截图）。

这是详细的对话：

**> 用户**：在 x 轴上绘制样本 A 的散点图，与样本 B 和 J 在 y 轴上的散点图，其中 B 为红色，J 为绿色

**> StatBot**：

```py
var nColumns = datatable[0].length;
var nRows = datatable.length;
var columnNames = 'sample A, sample B, sample X, sample Y, sample J, ';
var rowNames = 'Variable 1, Variable 2, Variable 3, Variable 5, Variable 7, Variable 8, Variable 9, Variable 10';// Create an array to store the data points for sample B
var dataB = [];

// Create an array to store the data points for sample J
var dataJ = [];

// Loop through the rows and columns to populate the data arrays
for (var r = 0; r < nRows; r++) {
  for (var c = 0; c < nColumns; c++) {
    // Check if the column name is 'sample A', 'sample B', or 'sample J'
    if (columnNames.split(', ')[c] === 'sample A') {
      // Get the x value from sample A column
      var x = datatable[r][c];

      // Get the y value from sample B column
      var yB = datatable[r][columnNames.split(', ').indexOf('sample B')];

      // Get the y value from sample J column
      var yJ = datatable[r][columnNames.split(', ').indexOf('sample J')];

      // Create an object with x and y values for sample B
      var pointB = {
        x: x,
        y: yB
      };

      // Create an object with x and y values for sample J
      var pointJ = {
        x: x,
        y: yJ
      };

      // Add the point to the data arrays
      dataB.push(pointB);
      dataJ.push(pointJ);
    }
  }
}

// Create a scatter plot using Google Charts
google.charts.load('current', {'packages':['corechart']});
google.charts.setOnLoadCallback(drawChart);

function drawChart() {
  var chartData = new google.visualization.DataTable();
  chartData.addColumn('number', 'Sample A');
  chartData.addColumn('number', 'Sample B');
  chartData.addColumn('number', 'Sample J');
  chartData.addRows(dataB.length);

  // Populate the chart data with the data arrays for sample B and sample J
  for (var i = 0; i < dataB.length; i++) {
    chartData.setCell(i, 0, dataB[i].x);
    chartData.setCell(i, 1, dataB[i].y);
    chartData.setCell(i, 2, dataJ[i].y);
  }
  var options = {
    title: 'Scatter Plot of Sample A vs Sample B and J',
    hAxis: {title: 'Sample A'},
    vAxis: {title: 'Sample B and J'},
    legend: 'none',
    colors: ['red', 'green']
  };
  var chart = new google.visualization.ScatterChart(document.getElementById('chart-div'));
  chart.draw(chartData, options);
}

var answer = "Scatter plot of Sample A on the x-axis vs Sample B and J on the y-axis has been created.";
return answer;
```

**> StatBot**：正在运行代码…

**> StatBot**：已创建样本 A 在 x 轴上与样本 B 和 J 在 y 轴上的散点图。（在旁边可以看到上面显示的散点图）

接下来，让我们来看一个稍微复杂一点的例子，现在让我们做一个混合请求，请求进行一些计算，然后绘制结果：

![由作者创建的图（来自他自己的网页应用截图）](img/024f632ab2281c72d8dec1b860d6a831.png)

由作者创建的图（来自他自己的网页应用截图）。

这是完整的对话：

**> 用户**：对于每个样本，通过所有变量获取平均值和标准差，并绘制一个垂直条形图，显示平均值和标准差作为误差线

**> StatBot**：

```py
var nColumns = datatable[0].length;
var nRows = datatable.length;
var columnNames = 'sample A, sample B, sample X, sample Y, sample J, ';
var rowNames = 'Variable 1, Variable 2, Variable 3, Variable 5, Variable 7, Variable 8, Variable 9, Variable 10';

// Create an array to store the averages and standard deviations
var averages = [];
var standardDeviations = [];

// Loop through the columns to calculate the averages and standard deviations
for (var c = 0; c < nColumns; c++) {
  var sum = 0;
  var sumSquared = 0;
  for (var r = 0; r < nRows; r++) {
    sum += datatable[r][c];
    sumSquared += Math.pow(datatable[r][c], 2);
  }
  var average = sum / nRows;
  var variance = (sumSquared / nRows) - Math.pow(average, 2);
  var standardDeviation = Math.sqrt(variance);
  averages.push(average);
  standardDeviations.push(standardDeviation);
}

// Create a data table for the bar plot
var data = new google.visualization.DataTable();
data.addColumn('string', 'Sample');
data.addColumn('number', 'Average');
data.addColumn({type: 'number', role: 'interval'});
data.addColumn({type: 'number', role: 'interval'});
data.addRows(nColumns);

// Populate the data table with the averages and standard deviations
for (var c = 0; c < nColumns; c++) {
  data.setCell(c, 0, columnNames.split(', ')[c]);
  data.setCell(c, 1, averages[c]);
  data.setCell(c, 2, averages[c] - standardDeviations[c]);
  data.setCell(c, 3, averages[c] + standardDeviations[c]);
}

// Create options for the bar plot
var options = {
  title: 'Averages and Standard Deviations for Each Sample',
  hAxis: {title: 'Sample'},
  vAxis: {title: 'Value'},
  legend: 'none',
  bars: 'vertical',
  errorBars: 'both'
};

// Create a bar plot using Google Charts
var chart = new google.visualization.ColumnChart(document.getElementById('chart-div'));
chart.draw(data, options);

// Create the answer string
var answer = "A vertical bar plot showing the averages and standard deviations for each sample has been created.";
return answer;
```

**> StatBot**：正在运行代码…

**> StatBot**：已创建一个垂直条形图，显示每个样本的平均值和标准差。

### 更多图形

为了好玩，让我们再试几样东西。首先是一个饼图，请求“*绘制一个饼图描述所有变量对样本 Y 的%贡献*”，然后是相同的饼图，但只使用红色阴影为饼图的各个部分着色，请求“*绘制一个饼图描述所有变量对样本 Y 的%贡献。我希望饼图的每一块都着色为不同的红色阴影*”：

![由作者创建的图（来自他自己的网页应用截图）](img/a8cb349c387a9c4e2abd2845d240151e.png)

由作者创建的图（来自他自己的网页应用截图）。

然后只请求红色的阴影：

![由作者创建的图（来自他自己的网页应用截图）](img/8c1b1f6be4ab70d7068225223665c3c0.png)

由作者创建的图（来自他自己的网页应用截图）。

很酷，非常灵活和响应迅速！

## 想要尝试这个新的网页应用原型吗？

只需[点击这里](https://lucianoabriata.altervista.org/tests/gpt-3/js-only/dataanalysis/app-tds2-libraries.html)：

> [***通过代码创建数据分析的 LLM 示例 – 由 Luciano Abriata 提供***](https://lucianoabriata.altervista.org/tests/gpt-3/js-only/dataanalysis/app-tds2-libraries.html)

请记住，您将需要 OpenAI 的 GPT 模型的 API 密钥。

我建议您保持控制台可见，以便发现任何错误，并且也可以看到 LLM/网页应用对是如何工作的。

## 展望和进一步发展的想法

从我们在这里看到的情况来看，无数种组合都打开了。

### **组合库**

我们可以强制 LLM 结合使用不同的资源，例如这里调用提供的函数**pca()**（顺便说一下，它本身也使用了 numeric.js）并使用 Google 图表来绘制结果：

**> 用户**：运行 pca 并绘制 PC1 与 PC2 的散点图

**> StatBot:** PCA 已运行，并创建了 PC1 对 PC2 的散点图。

![图表由作者创建（来自他自己的网页应用截图）。](img/5d669750442521751915b08d5257c2cb.png)

图表由作者创建（来自他自己的网页应用截图）。

### 通用改进

+   提示可以更简洁、更完整，例如在测试这个网络应用时，我多次看到 LLM 尝试调用不存在的函数，而其他函数可以使用。特别是，numeric.js 的 uncmin（用于无约束最小化）对于我提出的大多数问题都非常有用（我这里只报告了其中一些），但有时 LLM 会跳过它，尽管它有时也会使用它，所以它确实知道它的存在，就像我们在二次拟合中看到的那样。

+   提示也可以包括一些用户-助手对的形式的示例。

### 添加目标领域特定的函数

我认为这里的方法最有潜力提供帮助。就像我在这里提供了一个预定义的函数来执行 PCA 一样，人们可以定义更多针对某些特殊领域或应用非常专业化的请求的函数。比如说，如果你正在编写一个基于 LLM 的天气描述工具，你可以引入提取天气数据并对其进行分析的函数，或者如果你正在创建一个用于分析转录组数据的基于 LLM 的工具，你可以提供分析 RNAseq 数据的函数等。

### 其他库

在这里，我展示了如何通过 numeric.js 的数学和统计能力以及 Google Chart 的绘图能力来赋予你的网络应用调用的 LLM 能力；然而，原则上你可以传递任何其他库，只要你教会 LLM 如何使用它。

例如，如果你正在创建一个用于处理分子图形的基于 LLM 的工具，你可以插入 JSmol，就像我在之前的帖子中做的那样：

> [**通过将语音转换为命令使用 GPT-3 控制网络应用**](https://towardsdatascience.com/control-web-apps-via-natural-language-by-casting-speech-to-commands-with-gpt-3-113177f4eab1)

另一个例子，你可以引入帮助工具更好地显示表格、数学公式等的库，以获得更美观、更自然的输出。

或者，你可以引入提供 3D 图形功能的库，例如 Three.js，OpenAI 的 LLM 可能足够了解它来创建一些简单的应用。

## 进一步阅读

> [**通过自然语言探索数据分析——使用 LLM 的方法 1**](https://towardsdatascience.com/exploring-data-analysis-via-natural-language-approach-1-224965d1fb16)
> 
> [**通过将语音转换为命令使用 GPT-3 控制网络应用**](https://towardsdatascience.com/control-web-apps-via-natural-language-by-casting-speech-to-commands-with-gpt-3-113177f4eab1)
> 
> [**在 20 行 JavaScript 以下构建类似 ChatGPT 的机器人的核心代码**](https://pub.towardsai.net/core-code-to-build-chatgpt-like-bots-in-20-lines-of-javascript-c2a506e5cc9a)
> 
> [**将四个 AI 模型耦合以提供沉浸式可视化和建模的终极体验**](https://pub.towardsai.net/coupling-four-ai-models-to-deliver-the-ultimate-experience-in-immersive-visualization-and-modeling-9f52a4bd1443)
> 
> [**使用 gpt-3.5-turbo 构建定制化 Web 聊天机器人**](https://pub.towardsai.net/building-customized-chatbots-for-the-web-using-gpt-3-5-turbo-190424827493)
> 
> [**使用大型语言模型制作有效的摘要提示**](https://towardsdatascience.com/crafting-effective-prompts-for-summarization-using-large-language-models-dbbdf019f664)
> 
> [**新 DeepMind 工作揭示语言模型的至高提示种子**](https://towardsdatascience.com/new-deepmind-work-unveils-supreme-prompt-seeds-for-language-models-e95fb7f4903c)

* * *

***[www.lucianoabriata.com](https://www.lucianoabriata.com/)** 我会写关于我广泛兴趣范围内的一切：自然、科学、技术、编程等。**[通过电子邮件订阅我的新故事](https://lucianosphere.medium.com/subscribe)**。要**咨询小型工作**，请查看我的**[服务页面](https://lucianoabriata.altervista.org/services/index.html)**。您可以**[在此处联系我](https://lucianoabriata.altervista.org/office/contact.html)**。您还可以**[在此处打赏我](https://paypal.me/LAbriata)**.*
