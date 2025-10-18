# 通过将大脚怪目击应用模块化来揭秘 Shiny 模块

> 原文：[`towardsdatascience.com/demystifying-shiny-modules-by-transforming-a-bigfoot-sightings-app-modular-d949dda5ba9f`](https://towardsdatascience.com/demystifying-shiny-modules-by-transforming-a-bigfoot-sightings-app-modular-d949dda5ba9f)

# **通过将大脚怪目击应用进行转换来揭秘 R Shiny 模块**

![由 Luke Chesser 在 Unsplash 上的照片](img/12d1a454aa78d540f57c8cd56fcbf0ff.png)

由[Luke Chesser](https://unsplash.com/@lukechesser?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/graphs-of-performance-analytics-on-a-laptop-screen-JKUTrJ4vK00?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

当我几年前发现[Shiny](https://shiny.posit.co/)时，我立刻被吸引住了。Shiny 是一个 R 包，用于构建交互式 Web 应用程序，可以在后端运行 R 代码。我着迷于它为我提供的创建快速数据分析建模原型并与之分享的能力，以便让我的利益相关者参与其中。以下是一个这样的例子，我创建了一个[异常检测仪表板](https://hzon6a-deepsha-menghani.shinyapps.io/Sales_forecast_anomalies/)，以帮助我的利益相关者了解我的分析方法，并在我们将这种方法投入生产之前，让他们参与其中。

在这篇文章中，我将向您展示如何通过模块化方法学习构建 Shiny，特别是如果您以前是采用单体方式学习的。我将使用一个简单的基于合成数据集的大脚怪目击应用程序，用户可以选择一个州，查看大脚怪目击最多的前 10 个县以及随时间的变化。业务场景是什么？嗯，我是一个大脚怪爱好者，我想知道我应该搬到哪个县，因此这是一个非常关键的仪表板。

![由作者提供的图片](img/d36d70cf9a529fc2f583e8b0150cced2.png)

图片由作者提供

* * *

### 我们为什么要讨论 Shiny 模块？

当我学习 Shiny 时，我像大多数人一样采用了单体方式。这种方法中有一个`ui`，它包含应用程序的前端布局组件，还有一个`server`，它包含创建应用程序的后端函数。当时，我正在使用一个小的 app.R 文件制作简单的应用程序，其中很容易跟踪文件内的所有`ui`和`server`组件。然而，当我开始编写实际应用程序时，我的 app.R 文件很快就变得很大，我发现这种方法有以下困难：

+   组件过于复杂，难以跟踪

+   如果出现问题，调试起来很困难

+   对于新手来说，更难进入、学习和贡献

+   在自身和其他应用程序中重复使用其元素时很繁琐，无需复制粘贴

然后，我了解到 Shiny 模块的存在，并经过一些努力完全改变了我的方法。将 Shiny 模块想象成 R 函数和 R Shiny 的结合，结果非常高效和高效。在这种方法中，你将`ui`和`server`组件分解，为这些组件创建较小的 Shiny 应用程序函数，然后从主 app.R 文件中调用这些函数。所以，让我们看看这对我的大脚怪应用程序示例意味着什么。

* * *

## 代码和数据可用性

可以在[`github.com/deepshamenghani/Demystifying_Shiny_modules`](https://github.com/deepshamenghani/Demystifying_Shiny_modules)找到重现在本文中所有内容的代码。

**数据**：本文使用了我生成的合成数据，这些数据是关于假大脚怪观测位置的。合成数据可在链接的 GitHub 页面找到，并受到了我在[data.world](https://data.world/timothyrenner/bfro-sightings-data)上找到的数据的启发，这些数据最初来源于[`www.bfro.net/`](https://www.bfro.net/)的真实观测。

**数据生成过程**：为了生成数据，我在 TDS 上找到了这篇优秀的[文章](https://medium.com/towards-data-science/build-your-own-synthetic-data-15d91389a37b)，它介绍了我`faker`库。除此之外，我还使用了该库的地理组件来生成观测的纬度和经度。然后我使用了`geopy`库来获取与生成的位置相关的县和州。生成此数据集的完整代码可在数据文件夹中链接的仓库中找到。

* * *

## 模块化方法

### 第 1 步：将你的应用程序分解成单个组件。

![作者图片](img/a4266a6714cf475aa64ce72f911442f1.png)

作者图片

在我的应用程序中，有三个组件：

+   下拉输入过滤器以选择州：下拉菜单在`ui`端创建，数据根据在`server`端选择的州进行过滤。

+   县图：图表的空间是在`ui`中创建的，而 ggplot2 代码是在`server`端编写的。

+   年度观测图：与县图类似，图表的空间是在`ui`中创建的，而 ggplot2 代码是在`server`端编写的。

这就是我在`ui`和`server`代码中为这些组件分解的样子。

![作者图片](img/702081b910350bf5b9027efdf5e18279.png)

作者图片

### 第 2 步：为分解的元素创建模块

现在我已经识别出三个组件，我将为每个组件创建一个模块。

> 模块 1：Module_input.R

让我们看看编写第一个模块——Module_input.R 的代码，这是一个 Shiny 模块，用于创建下拉菜单并根据下拉输入过滤数据。

```py
# UI module function
module_input_ui <- function(id, df, defaultstate = "California") {
  # Namespace
  ns <- NS(id)
  # Input UI command
  selectizeInput(inputId = ns("stateinput"), label = "Select state",
                 choices = unique(df$state),
                 selected = defaultstate, multiple = FALSE)
}

# Server module function
module_input_server <- function(id, df) {
  # Server function to filter the data based on state input 
  moduleServer(id,
               function(input, output, session) {
                 # Filter data set based on input
                 table <- reactive({df |> filter(state == input$stateinput)})
                 return(table)
               })
}
```

单体应用和这个 Shiny 模块之间有一些主要相似之处：

1.  就像原始的 Shiny 应用一样，这个 Shiny 模块也有`ui`和`server`组件。

1.  创建下拉的代码位于`ui`中，根据用户下拉输入过滤数据的代码位于`server`端。

现在，让我们看看差异：

1.  函数：在 Shiny 模块中，`ui`和`server`都编写为函数。这是因为这些函数将从主 app.R 文件中实例化，然后创建下拉和过滤，而不是直接编写下拉和过滤代码。

1.  ID: 这两个函数的第一个输入是 id。将`id`比作相亲，就像`ui`和`server`函数调用都拿着一朵红玫瑰，在拥挤的空间中寻找彼此。当函数从主 app.R 文件中调用时，这个唯一的 id 告诉`server`函数调用从哪个`ui`函数调用获取下拉状态输入。它还告诉`ui`函数调用应该将状态输入提供给哪个`server`函数调用以进行数据过滤。这一点非常重要，尤其是在你向多个 Shiny 模块进行多次函数调用时，你总是希望 ui 调用和相应的 server 调用能够正确地相互通信。

1.  命名空间：正如其名，它是一个与唯一 id 关联的变量名的空间。当你将变量名放入命名空间中时，它们不会与其他可能在其他 Shiny 模块函数调用中使用的类似变量名冲突。这是区分 Shiny 模块和基础函数的关键。这也允许多个人在不同的模块上工作，而不用担心冲突。与一个唯一 id 关联的变量名不会与与不同唯一 id 关联的相同变量名冲突。

现在，我将继续编写其他两个模块的代码。我将跳过解释，因为它们与第一个模块具有相似的结构。

> 模块 2: 模块 _countyplot.R

```py
# UI module function
module_county_ui <- function(id) {
  # Namespace
  ns <- NS(id)
  plotOutput(outputId = ns("plotcounty"))
}

# Server module function
module_county_server <- function(id, df_filtered) {
  moduleServer(id,
               function(input, output, session) {
                 # County plot code
                 output$plotcounty <- renderPlot({
                   df_filtered() |>
                   count(county) |>
                   ggplot() +
                   geom_col(aes(county, n, fill = n),
                            colour = NA, width = 0.8)
                   # ... rest of the plot code
                 })
               })
}
```

> 模块 3: 模块 _yearlyplot.R

```py
# UI module function
module_yearly_ui <- function(id) {
  # Namespace
  ns <- NS(id)
  plotOutput(outputId = ns("plotyearly"))
}

# Server module function
module_yearly_server <- function(id, df_filtered) {
  moduleServer(id,
               function(input, output, session) {
                 # Yearly plot code
                 output$plotyearly <- renderPlot({
                   df_filtered() |>
                   count(year) |>
                   ggplot(aes(year, n)) +
                   geom_point(aes(year, highest_count), alpha=1, size = 2)
                   # ... rest of the plot code
                 })
               })
}
```

### 第 3 步：测试模块

当从主 app.R 文件中调用时，每个 Shiny 模块都应该成功。让我们通过创建主 app.R 文件来测试第一个模块，该文件将调用第一个模块文件中的`ui`和`server`函数。这将创建一个非常基本的 Shiny 应用程序，仅展示状态下拉过滤器，然后根据该过滤器过滤数据，因为这就是第一个模块所做的一切。

```py
# Source the module.R file created for the ui and server functions of dropdown
source("./modules/module_input.R")

dataset <- read.csv("./data/bfro_reports_geocoded.csv")

ui_test <- fluidPage(
  # Call the ui module as a function
  module_input_ui("input_test", df=dataset)
)

server_test <- function(input, output, session) {
  # Call the server module as a function
  data_filtered <- module_input_server("input_test", df=dataset)
}

# Call the shiny app
shinyApp(ui=ui_test, server=server_test)
```

这应该创建以下基本应用程序。

![作者图片](img/3fccd0c6581340bfe210d507f56d40f2.png)

作者图片

这里有两点需要注意。首先，下拉和数据处理的原代码已被模块函数调用替换，用于`ui`和`server`。其次，`ui`和`server`函数调用具有相同的"`input_test`" id，这使得它们能够相互交互。

其他两个模块的测试方式类似，以确保它们作为独立的 Shiny 应用程序运行，并且函数调用是成功的。

### 第 4 步：将原始 app.R 转换为模块化 app.R 文件

现在，我将扩展上一步，从我的 app.R 文件中调用所有模块，以更新我的原始大脚应用程序的代码。

```py
# Source the three module.R files to access their ui and server functions
source("./modules/module_input.R")
source("./modules/module_countyplot.R")
source("./modules/module_yearlyplot.R")

dataset <- read.csv("./data/bfro_reports_geocoded.csv")

ui <- fluidPage(
  h1("Bigfoot Sightings in the United States", align="center"),
  fluidRow(
    # ui function call for state dropdown
    column(2, module_input_ui("inputs", dataset)),
    # ui function call for county plot
    column(5, module_county_ui("countyplot")),
    # ui function call for yearly plot
    column(5, module_yearly_ui("timeplot"))
  )
)

# Define server logic ----
server <- function(input, output, session) {
  # Server function call for data filtering
  data_filtered <- module_input_server("inputs", dataset)
  # Server function call for county plot code
  module_county_server("countyplot", df_filtered = data_filtered)
  # Server function call for yearly plot
  module_yearly_server("timeplot", df_filtered = data_filtered)
}

# Run the application
shinyApp(ui = ui, server = server)
```

就这样，原始应用程序现在已经被更新为模块化 Shiny 应用程序。

* * *

## 模块化方法的优点

![作者图片](img/c9631d1e6fcff89283a21b0e2a0e71b7.png)

作者图片

现在应用程序已经按照这里展示的方法进行了模块化，我之前分享的单一 Shiny 应用程序的所有缺点都得到了解决，因为：

1.  代码易于阅读，因为每个空格都指定了函数调用。

1.  如果 Shiny 应用程序的一部分失败了，我只需进入那个模块，修正代码，并测试该模块，而不是在长代码文件中寻找失败点并重新运行整个应用程序进行调试。

1.  任何人都可以更容易地阅读这个应用程序，并独立贡献，而不用担心冲突。

1.  应用程序的部分可以重复使用。例如，如果我想有多个下拉菜单和州际图来比较各州，我可以多次调用那些模块函数，使用不同的唯一`ids`，而不是复制粘贴代码。

* * *

## 下一步

如果你刚开始接触 Shiny，我强烈建议直接学习使用模块化方法来构建它。虽然一开始可能会花费更多时间，但它确实为未来的大型应用程序奠定了坚实的基础。

如果你像我一样，是按照单一方式学习的，那么在构建更多应用程序时切换到模块化方法是个好主意。查看[GitHub 仓库](https://github.com/deepshamenghani/cascadia_bigfoot_shiny)中的模块化和非模块化大脚应用程序代码，了解你可以如何进行这种转换。

最后，享受一下 Hadley Wickham 的[Mastering Shiny](https://mastering-shiny.org/)书籍的精彩阅读，这本书彻底讲解了构建 Shiny 的基础概念。

如果你想了解更多关于我采用模块化方法的信息，请查看我在 Cascadia R 会议上发表的[这个演讲](https://www.youtube.com/watch?v=ZEz_8tEuq4o)。我希望你会发现它有用，并将你的未来 Shiny 应用程序转换为模块化方法。

* * *

重建本文中所有内容的代码可以在[`github.com/deepshamenghani/Demystifying_Shiny_modules`](https://github.com/deepshamenghani/Demystifying_Shiny_modules)找到。

* * *

如果你想，可以在[LinkedIn](https://www.linkedin.com/in/deepshamenghani/)上找到我。
