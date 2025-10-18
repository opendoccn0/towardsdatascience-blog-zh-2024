# 使用 Puppy Traits 仪表板学习 Shiny for Python

> 原文：[`towardsdatascience.com/learn-shiny-for-python-with-a-puppy-traits-dashboard-cc65f05e88c4`](https://towardsdatascience.com/learn-shiny-for-python-with-a-puppy-traits-dashboard-cc65f05e88c4)

# 使用 Puppy Traits Web 应用程序探索 Shiny for Python

![作者图片](img/eddb67c787502005590ba23237475b15.png)

作者图片

[Shiny](https://shiny.posit.co/)在 R 生态系统中被推崇了十多年，最近其所有优点也被引入了 Python。Shiny 是一个可以用于创建交互式 Web 应用程序的 Web 应用程序框架，可以在后端运行代码。

我一直是 R Shiny 的忠实用户，因此当它也被引入 Python 时，我自然感到非常兴奋。在这篇文章中，我将介绍我创建“Who is the Goodest Doggy”应用程序的步骤，从基础到样式。让我们开始吧！

***

## 代码和数据可用性

在我的[GitHub 仓库](https://github.com/deepshamenghani/shinypython_meetup/tree/main?tab=readme-ov-file)中可以找到重造本文中所有内容的代码。

**数据**：本文使用了我生成的假狗特征评分的合成数据。合成数据可在链接的 GitHub 页面找到，并受到了我在 TidyTuesday 上找到的数据的启发，感谢[KKakey](https://github.com/kkakey/dog_traits_AKC/blob/main/README.md)和[美国犬业俱乐部](https://www.akc.org/)的原始数据来源。

**数据生成过程**：为了生成数据，我选取了独特的狗和特征组合，并使用`numpy`库为每个品种和特征生成一个介于 2–5 之间的随机评分。生成此数据集的完整代码可以在数据文件夹中链接的仓库中找到。

***

## 设置 Python 环境

+   安装 Shiny for Python 扩展（针对 VSCode）

+   为您的项目创建虚拟环境（良好实践）

+   通过运行单个命令如“pip install shiny”或运行“pip install -r requirements.txt”来安装所需的包。

***

## Shiny 的基础组件

这个基础命令是我最喜欢的，因为 Posit 团队使得使用基础 Shiny 模板启动变得非常容易。

```py
Shiny create --help
```

![作者图片](img/65e7d1ab8d1255d5ea1045d7f54e0e05.png)

作者图片

此命令打开了各种 Shiny 模板的选项。每次检查时，这个列表上都会有一个新的模板，因为它发展得非常快。上面的图片显示了运行命令时出现的内容。我将选择 basic-app 模板并运行命令`shiny create -t basic-app`。

此命令创建了一个包含简单`app.py`文件的模板，当运行时生成下面的 Shiny 仪表板。在这个应用程序中，用户可以选择滚动条上的一个数字，应用程序会更新下面的计算和文字。

![作者图片](img/b69cb0a810fe3aab76167e4059eb54ef.png)

图片由作者提供

让我们看看`app.py`文件的内容：

```py
from shiny import App, render, ui # Import required packages

app_ui = ui.page_fluid(
    ui.panel_title("Hello Shiny!"), # Create the panel for title
    ui.input_slider("n", "N", 0, 100, 20), # Create the slider
    ui.output_text_verbatim("txt"), # Create space for text on the UI
)

def server(input, output, session):
    @render.text # Decorator to define output format
    def txt(): # The function that will create the text to send over to the ui
        return f"n*2 is {input.n() * 2}" # The text calculation

app = App(app_ui, server)
```

与 R 语言的 Shiny 类似，在 app.py 文件中有一个`ui`和`server`组件。`ui`包含应用程序的前端，而`server`逻辑处理后端。我将更新这个模板以探索小狗特征数据集。

***

## 个性化应用程序

### 添加数据框和图表输出

在选择基本模板后，我将更新`app.py`文件以满足我的数据和数据分析需求。为了在应用程序中输出数据框和图表，我可以更新`ui`和`server`逻辑以读取并显示数据框作为 pandas 对象，并在服务器端调用绘图函数。

```py
from shiny import App, render, ui
import pandas as pd # Import pandas for working with data frames
from pathlib import Path
from trait_rating_plot import create_trait_rating_plot # Import plot function

# Read the dataframe
df = pd.read_csv(Path(__file__).parent / "dog_traits.csv", na_values = "NA")

# UI logic
app_ui = ui.page_fillable(
    ui.output_data_frame("dog_df"), # Create space for plot output
    ui.output_plot("breed_plot") # Create space for dataframe output
)

# Server logic
def server(input, output, session):
    @render.data_frame # Decorator to define output structure for data frame
    def dog_df():
        return df

    @render.plot # Decorator to define output structure for plot
    def breed_plot():
        fig = create_trait_rating_plot(df, "Bulldogs") # Call external function to generate the plot for Bulldogs
        return fig

app = App(app_ui, server)
```

上述代码创建了下面的 Shiny 输出。由于它既不美观也不动态，还有很多工作要做。目前这是一个静态输出。数据框输出显示了整个数据集。图表输出硬编码为“斗牛犬”。它们的放置只是简单地一个接一个，因为应用程序还没有用其布局进行结构化。

![图片由作者提供](img/a3dfbbd709d47330c066ebe7b1f741c9.png)

图片由作者提供

***

## 添加动态组件：侧边栏布局和过滤器

> 侧边栏

这是我见过的 Shiny 应用程序中最常见的布局之一。在上面的代码中，我将`ui`组件包含在`ui.page_sidebar()`函数中。这个函数有两个部分：

+   第一部分位于`ui.sidebar()`函数内部。所有需要在侧面板中显示的`ui`组件都编码在这个函数中。

+   第二部分是所有其他内容，它位于主面板区域。

> 侧边栏面板内的过滤器

现在我有了侧边栏，我将使用`ui.input_select()`函数添加一个用户输入下拉过滤器来选择狗的品种，这样我的图表就不会硬编码为“斗牛犬”，并且可以更新为任何狗。

我还会添加一个多选过滤器，用于用户感兴趣的狗的特征。这将只更新数据框以显示选定的特征，以便在狗之间进行比较。

更新的`ui`逻辑：

```py
# Read the dataframe
df = pd.read_csv(Path(__file__).parent / "dog_traits.csv", na_values = "NA")
breeds = df.breed.unique().tolist()
traits = df.trait.unique().tolist()

app_ui = ui.page_fillable(
    ui.page_sidebar( # Sidebar layout
        ui.sidebar( # First part - sidebar panel
            ui.input_select("inputbreed", # Single input filter for dog breed
                    label = "Select breed", 
                    choices = breeds, 
                    selected="Bulldogs"),
            ui.input_selectize(id = "inputtrait", # Multi input filter for characteristics
                    label= "Select traits", 
                    choices = traits, 
                    multiple=True, 
                    selected="Adaptability Level"),
        ),
        ui.output_data_frame("dog_df"), # Main panel
        ui.output_plot("breed_plot") # Main panel
    ),
)
```

在服务器端：

+   我将更新绘图输出函数，使其接受用户输入的品种而不是默认的“斗牛犬”。这使得图表能够根据狗品种输入动态响应。

+   我将更新数据框输出，以添加基于用户选择的特征过滤逻辑。这使得数据框能够根据用户选择的特征动态更新。

```py
def server(input, output, session):
    @render.data_frame
    def dog_df(): # Filter and sort based on user characteristics selection
        filtered_df = df[(df['trait'].isin(input.inputtrait()))]
        return filtered_df.sort_values(by=["trait", "rating"], ascending=[True, False])

    @render.plot
    def breed_plot(): # filter and sort based on user breed selection
        df_updated = df.copy()
        fig = create_trait_rating_plot(df_updated, input.inputbreed())
        return fig
```

如下图中所示，现在有一个侧边栏布局，过滤器位于侧面板中，其余内容都在主面板中。

![图片由作者提供](img/ec46e7aa34d8e93b77ebfff60be0d485.png)

图片由作者提供

### 使用“响应式计算”更新多个输出

到目前为止，我添加了两个过滤器，它们都只影响一个输出。我还想添加用户想要在数据框和绘图输出中反映的最小和最大评分的滑块输入。在这种情况下，我将在`ui`侧创建滑块输入，以便用户可以选择评分限制。

```py
ui.input_slider(id = "ratingmin", # Slider input for minimum rating
                label="Minimum rating", 
                min=1, max=5, value=1),
ui.input_slider(id = "ratingmax", # Slider input for maximum rating
                label="Maximum rating", 
                min=1, max=5, value=5),
```

然后，我将在`server`端创建一个新的表格输出，根据所选的评分限制过滤整个表格。这被称为“反应性计算”，因此它位于装饰器`reactive.Calc`下。

我将使用这个新的反应性计算输出作为其他两个服务器函数（我的数据框和绘图）的输入，这样它们都会受到滑块输入的影响。反应性计算的结果可以通过反应括号在其他服务器函数中访问。

```py
def server(input, output, session):
    @reactive.Calc # New reactive calculation for filtering data by rating
    def filtered_ratings(): 
        filtered_rating = df[(df['rating'] >= input.ratingmin()) &amp;
                     (df['rating'] <= input.ratingmax())]
        return filtered_rating.sort_values(by=["trait", "rating"], ascending=[True, False])

    @render.data_frame # updated to use "filtered_ratings()" instead of original df.
    def dog_df():
        filtered_df = filtered_ratings()[(filtered_ratings()['trait'].isin(input.inputtrait()))]
        return filtered_df.sort_values(by=["trait", "rating"], ascending=[True, False])

    @render.plot # updated to use "filtered_ratings()" instead of original df.
    def breed_plot():
        fig = create_trait_rating_plot(filtered_ratings(), input.inputbreed())
        return fig
```

更新后的应用程序输出：

![图片由作者提供](img/f8a7179f118ce9a555666efd95b0f3f7.png)

图片由作者提供

### 添加“应用”设置按钮

有多个过滤器的担忧是，每次其中一个更新时，应用程序会立即更新，而不是等待用户更新他们需要更改的每个过滤器后再刷新应用程序。我将添加一个“应用”按钮，允许在所有输入完成后并点击按钮时，根据所选过滤器更新输出。该按钮如下添加到`ui`逻辑中：

```py
 ui.input_action_button("apply", # id of the button to access on the server side
                        "Apply settings", # Externally visible label
                        class_="btn-secondary") # The color
```

在`server`端，我将更新数据框和绘图输出函数，使其成为“反应性事件”，这样它们只有在按下“应用”时才会反应。

```py
@render.data_frame
@reactive.event(input.apply, ignore_none=False)
def dog_df():
    filtered_df = filtered_ratings()[(filtered_ratings()['trait'].isin(input.inputtrait()))]
    return filtered_df.sort_values(by=["trait", "rating"], ascending=[True, False])

@render.plot
@reactive.event(input.apply, ignore_none=False)
def breed_plot():
    fig = create_trait_rating_plot(filtered_ratings(), input.inputbreed())
    return fig
```

当应用程序运行时，应该在其他过滤器旁边有一个额外的“应用”按钮。

现在，我将最终努力使应用程序看起来更专业！

* * *

## UI 布局

从这里，我将只更新将反映在前端上的`ui`组件。

### 在绘图周围添加边界并更新到列布局

我现在将通过将每个元素包含在`ui.card()`函数中来为我的数据框和绘图添加边界。此函数还允许通过在`ui.card()`函数中使用`ui.card_header()`来添加标题。

然后，我将使用`ui.layout_columns()`函数将这两个`ui`元素包含在内，以便我可以为每个`ui`组件分配它们想要占据的指定列空间。在一个列布局中，我可以为组件分配总共 12 个单位。我将为数据框分配 5 个单位，为绘图分配 7 个单位。

```py
ui.layout_columns( # Encompass all ui components within the main panel into column layout
    ui.card( # Encompass dataframe space within ui.card to create boundary
    ui.card_header("Select the traits to update this plot"), # Card title
    ui.output_data_frame("dog_df"),
    ),
    ui.card( # Encompass plot space within ui.card to create boundary
        ui.card_header("Select the breed to update this plot"), # Card title
        ui.output_plot("breed_plot")
    ),
    gap = "2rem", # Column layout function input for gap between columns
    col_widths={"sm": (5, 7)}, # Size of the columns for each component
    height = "400px" # Height of the columns
    )
```

更新后的应用程序输出：

![图片由作者提供](img/aa9bf78d560c75e534c89b45cc78dd56.png)

图片由作者提供

看起来已经干净多了。

* * *

## 图片、文本和面板

接下来，由于这是一个小狗仪表板，我想在仪表板的顶部添加一个无法抗拒的小狗图片，与标题并排。为了使这两个元素在仪表板顶部并排，我将在我的绘图和数据框部分上方添加一行。在这个行内，我将创建另一个列布局并使用以下函数。

+   `ui.tags.img()`: 我将使用此函数在此布局中添加图片。

+   `ui.tags.h1()`: 我将使用此函数添加仪表板标题。在 Shiny 文档中还有许多其他 ui.tags 的功能。

+   `ui.markdown()`: 我将使用此函数添加一个数据源提示，使用简单的文本。

+   `ui.panel_absolute()`: 我将使用此函数在面板中添加仪表板标题和 Markdown 文本，这样在滚动仪表板时面板仍然可见。

+   `ui.panel_conditional()`: 我将创建一个条件面板用于我的评分过滤器，这样它们只有在选中“为评分设置限制”的复选框时才可见。

```py
# Puppy image url
dogimg_url = "https://images.unsplash.com/photo-1444212477490-ca407925329e?q=80&amp;w=1856&amp;auto=format&amp;fit=crop&amp;ixlib=rb-4.0.3&amp;ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D"

# Row layout
ui.row(
  # Multiple columns within each row
    # First column for the image using ui.tags.img
    ui.column(6, ui.tags.img(src=dogimg_url, height="90%", width="100%")),
    # Second column for the dashboard heading and data source call out
    ui.column(5,
        ui.panel_absolute(  
          ui.panel_well(
            ui.tags.h1("Who is the goodest doggy?!?"),
            ui.markdown("Data: Synthetic dog trait ratings inspired by TidyTuesday dataset courtesy of [KKakey](https://github.com/kkakey/dog_traits_AKC/blob/main/README.md) sourced from the [American Kennel Club](https://www.akc.org/)."),
            ui.markdown("Photo by [Anoir Chafik](https://unsplash.com/@anoirchafik?utm_content=creditCopyText&amp;utm_medium=referral&amp;utm_source=unsplash) on [Unsplash](https://unsplash.com/photos/selective-focus-photography-of-three-brown-puppies-2_3c4dIFYFU?utm_content=creditCopyText&amp;utm_medium=referral&amp;utm_source=unsplash)")
    ),
          width="450px",  
          right="75px",  
          draggable=False,  
         )
    )
)
```

条件面板的代码：

```py
ui.input_checkbox("show", "Set limits for ratings", False), # Create a checkbox for conditional input
    ui.panel_conditional( # Only show the components within this function when condition is true
        "input.show",  # Condition that the checkbox is selected
        ui.input_slider(id = "ratingmin", label="Minimum rating", min=1, max=5, value=1),
        ui.input_slider(id = "ratingmax", label="Maximum rating", min=1, max=5, value=5),
     )
```

更新后的应用程序：

![图片由作者提供](img/7a0c23bbc98cd73070015a41bd7ac68a.png)

图片由作者提供

* * *

## 主题

色彩方案和主题非常重要，因为我认为它们定义了仪表板的个性和品牌。我将更新我的侧边栏面板的背景以及整个仪表板的主题。

+   侧边栏面板颜色：在`ui.sidebar()`函数中，我将使用`"bg"`输入来提供背景颜色。我还会提供`"open"`输入，以便侧边栏默认打开，用户可以选择折叠并重新打开它。

+   我将使用`shinyswatch`包来导入仪表板的主题。此包提供了多个主题，但对我来说，`theme.minty()`这个主题我很喜欢。

更新后的`ui`代码：

```py
from shinyswatch import theme # import the package for various prebuilt themes

....

app_ui = ui.page_fillable(
    theme.minty(), # Call minty() theme to update the page
       ...
       ui.sidebar( # Sidebar panel
          ...,
          bg="#f6e7e8", open="open" # Panel variable inputs
        )
) 
```

## 最终的应用程序

应用程序现在已经准备好了，所有我逐步添加的元素都已包含在内。这里是最终的输出，以及用于重现它的完整代码，可以在 GitHub 仓库中找到。

![图片由作者提供](img/eddb67c787502005590ba23237475b15.png)

图片由作者提供

* * *

## 为什么现在是开始使用 Shiny for Python 的绝佳时机

我认为有几个原因使得现在进入这个领域是完美的时机。

+   Shiny for Python 才刚刚开始。如果以 R Shiny 为指标，还有更多内容即将到来，Posit 正在迅速将 Python 纳入其生态系统。

+   正在出现新的应用程序，如[Shiny Express](https://shiny.posit.co/blog/posts/shiny-express/)，这使得 Shiny for Python 更加易于快速原型设计。

+   如果您来自 Shiny for R 的背景，核心 Shiny for Python 是进入 Python 世界的一个很好的步骤。

+   如果您来自 Streamlit for Python 的背景，Shiny express 提供了 Streamlit 的快速原型设计和 Shiny 的高效之间的完美平衡。

希望您觉得这篇文章鼓励您去学习和构建 Shiny for Python 网络应用程序。请关注我关于 Python Shiny Express 的下一篇文章，这是最新加入的成员。

* * *

在[`github.com/deepshamenghani/shinypython_meetup/`](https://github.com/deepshamenghani/shinypython_meetup/blob/main)可以找到重现本文中所有内容的代码。

* * *

如果你想，可以在[领英](https://www.linkedin.com/in/deepshamenghani/)上找到我。
