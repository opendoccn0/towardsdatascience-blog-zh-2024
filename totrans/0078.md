# 将渐变背景添加到 Plotly 图表中

> 原文：[`towardsdatascience.com/adding-gradient-backgrounds-to-plotly-charts-1dec85dd3227`](https://towardsdatascience.com/adding-gradient-backgrounds-to-plotly-charts-1dec85dd3227)

将渐变或段添加到图表的背景中可以帮助提高你试图呈现的信息的清晰度。它可以帮助吸引对高或低区域的注意，或者它可以用来确定一个测量值是否超出了公差。例如，如果 LWD 测井工具经历了超过该工具规格的高振动，或者它可以用来突出显示温度数据中的热和冷区域。

在这篇文章中，我将分享如何通过一点代码，为 Plotly Express 折线图添加渐变背景。

## 创建数据

在我们开始制作图表之前，我们首先需要创建一个数据集。对于这个例子，我正在使用随机生成的温度数据。

首先，我们需要导入将要使用的库。

+   将使用**plotly express**生成我们的图表

+   将使用**matplotlib**生成我们的颜色图，并将选定的值转换为十六进制

+   **numpy**将用于帮助我们创建颜色尺度

```py
import plotly.express as px
import matplotlib.pyplot as plt
import matplotlib.colors as mcolors

import numpy as np
```

接下来，我们将创建两个列表。一个包含我们的记录时间，另一个包含我们的记录温度。

```py
times = ['2024-08-27 00:00:00', '2024-08-27 01:00:00', '2024-08-27 02:00:00', '2024-08-27 03:00:00', '2024-08-27 04:00:00', 
 '2024-08-27 05:00:00', '2024-08-27 06:00:00', '2024-08-27 07:00:00', '2024-08-27 08:00:00', '2024-08-27 09:00:00', 
 '2024-08-27 10:00:00', '2024-08-27 11:00:00', '2024-08-27 12:00:00', '2024-08-27 13:00:00', '2024-08-27 14:00:00', 
 '2024-08-27 15:00:00', '2024-08-27 16:00:00', '2024-08-27 17:00:00', '2024-08-27 18:00:00', '2024-08-27 19:00:00', 
 '2024-08-27 20:00:00', '2024-08-27 21:00:00', '2024-08-27 22:00:00', '2024-08-27 23:00:00', '2024-08-28 00:00:00', 
 '2024-08-28 01:00:00', '2024-08-28 02:00:00', '2024-08-28 03:00:00', '2024-08-28 04:00:00', '2024-08-28 05:00:00']

temperatures = [1.2, 18.5, 12.0, 8.0, -5.3, 25.0, -8.3, 16.0, 8.0, 11.2, -9.4, 19.1, 15.0, -3.6, -4.5, -15.0, -0.9, 5.7, 3.0, -1.3, 
 8.4, -5.8, -1.2, 1.0, 3.7, 13.6, -4.0, 5.4, 7.8, -8.6]
```

现在我们已经创建了数据和导入了所需的库，我们可以使用 plotly express 线图通过这个简单的调用来可视化数据。

```py
px.line(x=times, y=temperatures, markers=True)
```

![基本 Plotly Express 线图上温度变化。图片由作者提供。](img/4d12b18775ad9e8be69dbd3cb9aa33b7.png)

基本 Plotly Express 线图上温度变化。图片由作者提供。

## 将彩色段添加到 Plotly 图表中

在我们只想在图表上突出显示几个段的情况下。例如，在图表上显示公差阴影可以帮助我们可视化我们是在预定义的极限之内还是之外。

在这个第一个例子中，我们将在图表上创建 5 个段，颜色是从 coolwarm matplotlib 颜色图中采样的。

我们通过指定我们想要的段数（`num_segments`）并调用`plt.get_cmap()`中的我们想要的颜色图来完成此操作。

一旦我们定义了这些，我们需要遍历颜色图并提取我们的 5 个段的颜色。然后将其转换为十六进制值。

```py
num_segments = 5

cmap = plt.get_cmap('coolwarm')
colours = [cmap(i / (num_segments - 1)) for i in range(num_segments)]
hex_colours = [mcolors.rgb2hex(colour) for colour in colours]
```

为了为我们的段提供一个起始和结束位置，我们需要使用`np.linspace`创建一个线性间隔数组。在这个例子中，我们将创建一个介于-20 和+30 之间的数组。

```py
min_y = -20
max_y = 30

segment_positions = np.linspace(min_y, max_y, num_segments+1)
```

这给我们以下数组，它将形成每个段的界限。

```py
array([-20., -10.,   0.,  10.,  20.,  30.])
```

然后，我们可以像以前一样重新创建我们的线图，然后初始化一个 for 循环。

在这个循环中，我们正在遍历我们上面定义的段的范围，然后在定义的界限之间添加一个透明的矩形。

```py
fig = px.line(x=times, y=temperatures, markers=True)
fig.update_traces(line=dict(color='black'))

for i in range(num_segments):
    fig.add_hrect(y0=segment_positions[i], y1=segment_positions[i+1], 
                  line_width = 0, 
                  fillcolor=hex_colours[i], 
                  opacity=0.4)

fig
```

当我们运行上面的代码时，我们将得到以下图表。由于我们使用了 coolwarm 色彩映射，高温区域呈现橙色和红色，而低温区域则趋向于蓝色。

![添加了突出显示高温和低温段落的 Plotly Express 线形图。图片由作者提供。](img/417c095c0fa8aef9634d6fd491371980.png)

添加了突出显示高温和低温段落的 Plotly Express 线形图。图片由作者提供。

上面的图表中有一个小问题，就是透明的形状覆盖了线条。

为了解决这个问题，我们需要在`add_rect`函数中添加一个参数`layer`并将其设置为`below`。

```py
fig = px.line(x=times, y=temperatures, markers=True)
fig.update_traces(line=dict(color='black'))

for i in range(num_segments):
    fig.add_hrect(y0=segment_positions[i], y1=segment_positions[i+1], 
                  line_width = 0, 
                  fillcolor=hex_colours[i], 
                  opacity=0.4,
                  layer='below')

fig
```

现在我们运行代码，将得到以下带有线条背后阴影的图表。

![透明的矩形可以设置在图表下方，以改善数据的清晰度。图片由作者提供。](img/b1fd8e83401dc1f3322c8eb391951186.png)

透明的矩形可以设置在图表下方，以改善数据的清晰度。图片由作者提供。

## 综合起来

为了更容易地为图表生成彩色阴影，我们可以将我们的代码移动到一个像下面的函数中。

这将返回与段落位置相关的十六进制颜色列表。

```py
def generate_hex_colours(num_segments=5, min_y=0, max_y=10, cmap_name='coolwarm'):
    """
    Generate a list of hex colors based on a colormap and number of segments.

    Parameters:
    num_segments (int): Number of color segments to generate. Default is 5.
    cmap_name (str): The name of the matplotlib colormap to use. Default is 'coolwarm'.

    Returns:
    list: A list of hex color strings.
    """
    cmap = plt.get_cmap(cmap_name)

    colours = [cmap(i / (num_segments - 1)) for i in range(num_segments)]
    hex_colours = [mcolors.rgb2hex(colour) for colour in colours]

    # Create a linear sequence of values between specified values
    segment_positions = np.linspace(min_y, max_y, num_segments+1)

    return hex_colours, segment_positions
```

然后，我们可以调用这个函数，创建我们的线形图，并遍历每个段落。在这种情况下，我们将在图表上创建一个包含更多颜色的颜色渐变。

```py
num_segments = 30
hex_colours, segment_positions = generate_hex_colours(num_segments, min_y=-20, max_y=30)

fig = px.line(x=times, y=temperatures, markers=True)
fig.update_traces(line=dict(color='black'))

for i in range(num_segments):
    fig.add_hrect(y0=segment_positions[i], y1=segment_positions[i+1], 
                  line_width = 0, 
                  fillcolor=hex_colours[i], 
                  opacity=0.8,
                  layer='below')

fig
```

当我们运行上面的代码时，我们得到以下图表。

![通过多个矩形创建的具有渐变背景的 Plotly Express 线形图。图片由作者提供。](img/49ef15d199a85544c487bb9b3d8fcac2.png)

通过多个矩形创建的具有渐变背景的 Plotly Express 线形图。图片由作者提供。

## 摘要

在这篇简短的文章中，我们看到了如何通过添加渐变背景来轻松增强数据可视化，例如温度变化的线形图。这可以帮助读者更好地解释和理解你的图表，同时也提供了额外的视觉吸引力。

* * *

*感谢阅读。在你离开之前，你绝对应该订阅我的内容，并将我的文章放入你的收件箱。**[你可以在这里做到！](https://andymcdonaldgeo.medium.com/subscribe)** 如果你喜欢这个内容并想表示你的感激之情，请考虑给它一些点赞。**[你可以在这里点赞！](https://andymcdonaldgeo.medium.com/subscribe)**
