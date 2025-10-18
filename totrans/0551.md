# 如何使用 Python 将单个 HEX 颜色代码转换为单色调色板

> 原文：[`towardsdatascience.com/how-to-convert-a-single-hex-color-code-into-a-monochrome-color-palette-with-python-0bf7741029de`](https://towardsdatascience.com/how-to-convert-a-single-hex-color-code-into-a-monochrome-color-palette-with-python-0bf7741029de)

颜色很难，尤其是如果你没有设计眼光的话。

大多数我们这些技术专业人士都不是。好处是 Python 可以为你做大部分繁重的工作。它可以生成一个完整的单色调色板，任何堆叠图表上看起来都会很惊艳。

坏处是，要达到这个目的需要相当多的编码。你必须编写自定义函数来将颜色从 HEX 转换为 HSL，反之亦然，并确定起始颜色是否太亮，以及每个下一个颜色应该亮多少。

**更糟糕的是，我还没有找到单个能够完成这个任务的完全工作的 Python 库。**

正是在这里，这篇文章介入了。

如果你是我 Substack 的 [订阅者](https://darioradecic.substack.com)，你可以跳过阅读，[下载笔记本](https://github.com/darioradecic/Data-Doodles-with-Python/tree/main/018_hex_to_monochrome_color_palette) 代替。

## HEX、HSL、RGB – 所有这些术语是什么意思？

让我们快速了解一下你需要了解的三种颜色格式：

+   **HEX** – 通常用于网页开发和图形设计的一个六位数代码。颜色代码以 `#` 开头，后面跟着六个十六进制数字。成对的两个数字代表红色、绿色和蓝色的数量。例如，`#FF5633` – `FF` 代表红色，`56` 代表绿色，`33` 代表蓝色。十六进制值可以从 `00` 到 `FF`，或十进制的 0 到 255。

+   **RGB** – 一种基于红色、绿色和蓝色成分定义颜色的颜色模型。每个值从 0 到 255。不同量的红色、绿色和蓝色组合可以产生广泛的颜色。它可以很容易地转换为 HEX – 只需将 RGB 数量转换为它们的十六进制表示。

+   **HSL** – 颜色的圆柱坐标表示。它根据色调、饱和度和亮度来描述颜色。色调是颜色本身，在色轮上表示为一个角度（0 到 360 度，0 度为红色，120 度为绿色，240 度为蓝色）。饱和度表示颜色的鲜艳程度，用百分比表示（0–100%）。亮度表示颜色的明暗程度（0% 为黑色，100% 为白色）。

**创建单色调色板的过程可以归结为在保持色调和饱和度不变的情况下调整 HSL 格式中的颜色亮度。**

为了更好地理解，尝试任何在线的颜色轮工具。输入一个 HEX 代码，你将看到其其他颜色系统版本：

![图像 1 - 不同颜色模型中的十六进制颜色代码（图片由作者提供）](img/e02bb8a5f08e58b44ce0961f95eb8121.png)

图像 1 – 不同颜色模型中的十六进制颜色代码（图片由作者提供）

但要达到这个目标，你需要将十六进制颜色转换为 RGB，将 RGB 转换为 HSL，获取不同亮度百分比的色彩数组，然后将它们转换回十六进制。

问题在于，某些颜色代码无法 100%准确地转换，将被**估算**。这没关系，因为你最终会得到一个视觉上难以区分的颜色，其十六进制代码略有不同。

理论就到这里吧——让我们开始编码！

## 如何从头创建单色色彩调色板

首先导入库：

```py
import numpy as np
import pandas as pd
import matplotlib as mpl
import matplotlib.pyplot as plt
```

你可以选择使用我的[自定义 Matplotlib 主题](https://open.substack.com/pub/darioradecic/p/heres-my-custom-light-theme-that?r=48ma0u&utm_campaign=post&utm_medium=web&showWelcomeOnShare=true)来使图表突出，无需手动调整：

```py
mpl.style.use("custom_light.mplstyle")
```

现在开始编写代码。

`MonochromePaletteGenerator`类实现了以下方法：

+   `__init__()` – 类构造函数，初始化两个属性：`MIN_ALLOWED_LIGHTNESS`（设置为 15 的整数，以确保调色板不会以过浅的颜色开始）和`max_palette_lightness`（设置为 95 的整数，它限制了调色板中最亮颜色的亮度）。

+   `__validate_starting_lightness()` – 检查起始亮度值是否与构造函数中设置的范围内匹配。

+   `hex_to_hxl()` – 给定十六进制颜色代码，它首先将其转换为 RGB，然后通过一个相对复杂的过程计算亮度、饱和度和色调。

+   `hsl_to_hex()` – 给定色调、饱和度和亮度的值，该方法通过素数估算 RGB 值，然后将它们转换回十六进制颜色代码。

+   `__create_lightness_range()` – 一个辅助方法，用于创建具有线性分布亮度的`n_colors`单色色彩调色板。你可能需要调整此方法以调整颜色之间的间距（例如，不要使用线性间距）。

+   `create_hex_code_palette()` – 给定起始十六进制颜色代码和颜色数量，它将十六进制转换为 HSL，创建亮度范围，并将 HSL 颜色列表转换为十六进制格式。

+   `create_matplotlib_palette()` – 使用 Matplotlib 的`mpl.colors.ListedColormap`创建一个可以在 Matplotlib 中使用的色彩调色板。

这就是代码中的核心内容：

```py
class MonochromePaletteGenerator:
    def __init__(self, max_palette_lightness: int = 95):
        self.MIN_ALLOWED_LIGHTNESS = 15
        self.max_palette_lightness = max_palette_lightness

    def __validate_starting_lightness(self, starting_lightness: int) -> bool:
        if starting_lightness <= self.MIN_ALLOWED_LIGHTNESS:
            return True
        return False

    @staticmethod
    def hex_to_hsl(hex_color: str) -> tuple:
        # Remove the "#" character if present
        hex_color = hex_color.lstrip('#')

        # Convert hex to RGB
        r = int(hex_color[0:2], 16) / 255.0
        g = int(hex_color[2:4], 16) / 255.0
        b = int(hex_color[4:6], 16) / 255.0

        # Find the maximum and minimum RGB values
        max_val = max(r, g, b)
        min_val = min(r, g, b)
        delta = max_val - min_val

        # Calculate Lightness
        L = (max_val + min_val) / 2

        # Calculate Saturation
        if delta == 0:
            S = 0  # It's a shade of gray, so no saturation
            H = 0  # Hue is undefined for gray, but we can set it to 0
        else:
            if L < 0.5:
                S = delta / (max_val + min_val)
            else:
                S = delta / (2.0 - max_val - min_val)

            # Calculate Hue
            if max_val == r:
                H = ((g - b) / delta) % 6
            elif max_val == g:
                H = (b - r) / delta + 2
            elif max_val == b:
                H = (r - g) / delta + 4

            H *= 60  # Convert hue to degrees

            if H < 0:
                H += 360

        return int(round(H)), int(round(S * 100)), int(round(L * 100))

    @staticmethod
    def hsl_to_hex(h: int, s: int, l: int) -> str:
        # Convert the saturation and lightness percentages to a fraction of 1
        s /= 100
        l /= 100

        # Calculate C, X, and m
        C = (1 - abs(2 * l - 1)) * s  # Chroma
        X = C * (1 - abs((h / 60) % 2 - 1))  # Intermediate value based on hue
        m = l - C / 2  # Lightness adjustment

        # Calculate r', g', b' (primed values)
        if 0 <= h < 60:
            r_prime, g_prime, b_prime = C, X, 0
        elif 60 <= h < 120:
            r_prime, g_prime, b_prime = X, C, 0
        elif 120 <= h < 180:
            r_prime, g_prime, b_prime = 0, C, X
        elif 180 <= h < 240:
            r_prime, g_prime, b_prime = 0, X, C
        elif 240 <= h < 300:
            r_prime, g_prime, b_prime = X, 0, C
        elif 300 <= h < 360:
            r_prime, g_prime, b_prime = C, 0, X
        else:
            raise ValueError("Hue value must be in range [0, 360)")

        # Convert r', g', b' to the range [0, 255]
        r = round((r_prime + m) * 255)
        g = round((g_prime + m) * 255)
        b = round((b_prime + m) * 255)

        # Convert RGB to hex
        return "#{:02X}{:02X}{:02X}".format(r, g, b)

    def __create_lightness_range(self, starting_lightness: int, n_colors: int) -> list:
        # Make `n_colors` number of linearly spaced lightness values between thr provided starting color
        # and max allowed lightness
        spaced_values = np.linspace(starting_lightness, self.max_palette_lightness, n_colors)
        lightness = np.round(spaced_values).astype(int)
        return lightness

    def create_hex_code_palette(self, starting_hex: str, n_colors: int) -> list:
        # Convert HEX to HSL
        starting_hsl = self.hex_to_hsl(hex_color=starting_hex)
        # Check if HSL is valid
        is_valid_starting_hex = self.__validate_starting_lightness(starting_lightness=starting_hsl[2])

        # Proceed only if the starting HSL is valid
        if is_valid_starting_hex:
            palette = []
            lightness_range = self.__create_lightness_range(starting_lightness=starting_hsl[2], n_colors=n_colors)
            for lightness in lightness_range:
                # Keep hue and saturation identical
                h = starting_hsl[0]
                s = starting_hsl[1]
                # Only change the lightness
                curr_hex = self.hsl_to_hex(h=h, s=s, l=lightness)
                palette.append(curr_hex)

            return palette

        raise ValueError("Given starting color is too light to construct a palette. Please choose a darker shade.")

    @staticmethod
    def create_matplotlib_palette(colors: list, palette_name: str) -> mpl.colors.ListedColormap:
        return mpl.colors.ListedColormap(
            name=palette_name,
            colors=colors
        )
```

接下来，让我们看看如何使用这个类。

## 如何使用 MonochromePaletteGenerator 类

你可以像通常一样从类中创建对象：

```py
palette_generator = MonochromePaletteGenerator()
```

无需参数，因为`max_palette_lightness`有默认值。

要创建一个单色蓝色调色板，提供一个足够暗的起始十六进制颜色代码和颜色数量。从那里，你还可以将生成的调色板转换为 Matplotlib 格式：

```py
monochrome_blue = palette_generator.create_hex_code_palette(starting_hex="#051923", n_colors=10)
monochrome_blue_mpl = palette_generator.create_matplotlib_palette(colors=monochrome_blue, palette_name="custom-monochrome-blue")

print(monochrome_blue)
monochrome_blue_mpl
```

![图像 2 - 单色蓝色调色板（作者提供）](img/6f020c0a10bbaf5de36cc4aef0d66196.png)

图像 2 – 单色蓝色调色板（作者提供）

它也适用于其他颜色。例如，你可以使用以下代码片段创建单色红色调色板：

```py
monochrome_red = palette_generator.create_hex_code_palette(starting_hex="#1c0000", n_colors=7)
monochrome_red_mpl = palette_generator.create_matplotlib_palette(colors=monochrome_red, palette_name="custom-monochrome-red")

print(monochrome_red)
monochrome_red_mpl
```

![图像 3 - 单色红色调色板（作者提供）](img/177bcfc864a679f83f41ebb43492171b.png)

图像 3 – 单色红色调色板（作者提供）

如果起始颜色太亮，`create_hex_code_palette()` 函数将失败，如下面的示例所示：

```py
wont_work_green = palette_generator.create_hex_code_palette(starting_hex="#1b663e", n_colors=12)
```

![图像 4 - 使用过亮起始颜色引发的异常（作者提供）](img/9c2a9364a12df23d2a82340a0b5f019e.png)

图像 4 – 使用过亮起始颜色引发的异常（作者提供）

最好的方式是使用图表来查看你的调色板在实际中的应用。

## 单色调色板在实际中的应用

使用以下代码片段来创建一个虚构的员工数量数据集：

```py
df = pd.DataFrame({
    "HR": [50, 63, 40, 68, 35],
    "Engineering": [77, 85, 62, 89, 58],
    "Marketing": [50, 35, 79, 43, 67],
    "Sales": [59, 62, 33, 77, 72],
    "Customer Service": [31, 34, 61, 70, 39],
    "Distribution": [35, 21, 66, 90, 31],
    "Logistics": [50, 54, 13, 71, 32],
    "Production": [22, 51, 54, 28, 40],
    "Maintenance": [50, 32, 61, 69, 50],
    "Quality Control": [20, 21, 88, 89, 39]
}, index=["New York", "San Francisco", "Los Angeles", "Chicago", "Miami"])

df = df.T
df = df.loc[df.sum(axis=1).sort_values().index]

df
```

![图像 5 - 模拟员工数据集（作者提供）](img/461dc21ccfa2170903a1ea916b1f364b.png)

图像 5 – 模拟员工数据集（作者提供）

有 5 个办公地点和 10 个部门——这对于一个堆叠的水平条形图来说是一个理想的情况！

你可以将自定义调色板传递给 `colormap` 参数：

```py
ax = df.plot(kind="barh", colormap=monochrome_blue_mpl, width=0.8, edgecolor="#000000", stacked=True)

plt.title("Employee Count Per Location And Department", loc="left", fontdict={"weight": "bold"}, y=1.06)
plt.xlabel("Office Location")
plt.ylabel("Count")

plt.show()
```

![图像 6 - 使用蓝色单色调色板的图表（作者提供）](img/2d1cfdec786afc25afe5574a2711c52e.png)

图像 6 – 使用蓝色单色调色板的图表（作者提供）

同样的代码也可以用于单色红色调色板——只需更改 `colormap` 的值：

```py
ax = df.plot(kind="barh", colormap=monochrome_red_mpl, width=0.8, edgecolor="#000000", stacked=True)

plt.title("Employee Count Per Location And Department", loc="left", fontdict={"weight": "bold"}, y=1.06)
plt.xlabel("Office Location")
plt.ylabel("Count")

plt.show()
```

![图像 7 - 使用红色单色调色板的图表（作者提供）](img/c25fdaf36170252b7b197f02dd8ee449.png)

图像 7 – 使用红色单色调色板的图表（作者提供）

简而言之——它工作得非常出色——只需要一个足够暗的颜色来开始。

## 总结

总结来说，一点 Python 代码就能走得很远。

通常，要创建单色调色板，你会在网上搜索或者从一个你喜欢的颜色开始，调整亮度直到得到足够的变体。今天，你已经学会了如何自动化这个过程。

你可以通过添加默认的起始颜色来扩展这个功能，这样你就不需要每次都选择一个。但那部分很简单，我就留给你了。

到此为止。

-达里奥

*[想要提升你的数据可视化技能？加入我的 Substack，与成千上万志同道合的人一起获取专家建议和独家内容。](https://darioradecic.substack.com/)*

> [**使用 Python 进行数据涂鸦 | 达里奥·拉德齐奇 | Substack**](https://darioradecic.substack.com/)

* * *

*最初发布于[`darioradecic.substack.com`](https://darioradecic.substack.com/p/how-to-convert-a-single-hex-color)。*
