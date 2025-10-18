# 使用 PySide6 构建您的第一个桌面应用程序 [数据科学家版]

> 原文：[`towardsdatascience.com/building-your-first-desktop-application-using-pyside6-a-data-scientist-edition-e2275cf0c977`](https://towardsdatascience.com/building-your-first-desktop-application-using-pyside6-a-data-scientist-edition-e2275cf0c977)

![由 Linus Mimietz 在 Unsplash 上的照片](img/f49028588a043a90a8632ca334fdc7d0.png)

由[Linus Mimietz](https://unsplash.com/@linusmimietz?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

我作为数据科学家工作的最困难的部分是说服非技术利益相关者意识到“另一个”数据科学解决方案如何帮助他们做出更好的决策。

虽然这对我来说并不新鲜。在我的 5 年多数据科学家和机器学习工程师的经验中一直是这样。

经过多次尝试和错误，以下是我按顺序成功的方法：

+   **通过简化技术概念来分享定期进度更新（演示文稿）**。

+   **在项目结束时构建一个机器学习 Web 应用程序**，以便让利益相关者体验与我们共同构建的解决方案的交互。

然而，一个转折是，我在同一个团队大约 5 年的同事，使用.NET 为不同的用例构建了一个桌面应用程序（而不是 Web 应用程序）。团队非常喜欢。

我问自己：为什么不构建一个桌面应用程序而不是 Web 应用程序呢？

然而，有一个问题，不仅是因为我一开始就不懂.NET，而且我之前从未构建过桌面应用程序。*哎呀*。

* * *

## PySide6 来拯救

由于我知道 Python 是一种通用编程语言，我想看看我是否可以直接从 Python 构建桌面应用程序。

经过几次 Google 搜索，两个框架脱颖而出：

+   [PySide6 (Qt for Python)](https://doc.qt.io/qtforpython-6/)

+   [Tkinter (Python 接口到 Tcl/Tk)](https://docs.python.org/3/library/tkinter.html)

两者，PySide6 和 Tkinter，都使用 Python 作为包装器来构建桌面应用程序——这正是我想要的。我浏览了每个的教程，并决定尝试 PySide6。我可能以后会尝试 Tkinter，但这不是重点：

> *少思考，快速执行*。

所以我直接跳了进去。

令我惊讶的是，这并没有我想象的那么难。

如果你懂 Python，你就知道 PySide6。如果你知道 PySide6，构建简单的桌面应用程序可以变得轻而易举。

也许你可以看到文章的结尾，你自己就会看到？

* * *

## 首先，什么是 PySide6？

[PySide6](https://pypi.org/project/PySide6/) 是一个 Python 库，它允许我们创建 GUI/桌面应用程序。在幕后，PySide6 是 Qt6 的包装器，Qt6 是名为 Qt 的 UI 框架的最新版本。

简而言之：使用 PySide6，我们可以创建在 Windows、Mac、Linux 甚至移动平台上都能运行的全功能应用程序。

### 设置您的 PySide6 虚拟环境

像往常一样，当我们开始使用一个新的库时，最好[创建一个新的虚拟环境](https://docs.python.org/3/library/venv.html)，并在其中安装所有必需的库。

首先，让我们创建并激活虚拟环境。请确保您已经在本地机器上[安装了 Python](https://www.python.org/downloads/)。打开您的终端，并输入以下内容：

```py
python -m venv env

source env/bin/activate
```

一旦激活了虚拟环境，请使用以下命令通过 pip 安装 PySide6：

```py
pip install pyside6
```

安装完成后，您可以通过导入 pyside6 并检查版本来确保一切安装正确。整个过程总结如下：

![设置过程（来源）](img/f9ef3b5e445b8e5283a2b19ea728154d.png)

设置过程（[来源](https://doc.qt.io/qtforpython-6/quickstart.html#quick-start))

* * *

## PySide6 的“Hello World”

记得那些学习编程的好日子吗？

*十年前，我的讲师在白板上写了几行代码，并要求我们将其复制到我们的文本编辑器中。我们一丝不苟地逐字逐句地复制。然后，我们按照指示点击了几下按钮。然后，终端突然打印出了 "Hello World"。*

*您应该看到我们的兴奋！我们瞪大了眼睛，向讲师展示它已经成功了。*

虽然现在很难复制那种兴奋，但经过十年的编码，使用 PySide6 快速创建一个桌面应用程序的 "Hello World" 版本作为我们的快速胜利，还是很有趣的。

所以，我们开始了。

像一个好学生一样，创建一个名为 "hello-world.py" 的文件，并将以下内容复制粘贴到您的代码编辑器中。

```py
import sys
from PySide6.QtWidgets import QApplication, QLabel

# Create the application instance
app = QApplication(sys.argv)

# Create a label widget with the text "Hello World"
label = QLabel("Hello World")

# Show the label
label.show()

# Run the application's event loop
sys.exit(app.exec())
```

现在在终端上运行以下命令。

```py
python run hello-world.py
```

您应该看到类似以下内容：

![“Hello World”应用程序（作者图片）](img/45246b4b04a07907bb33ce5f0eccdd06.png)

“Hello World”应用程序（作者图片）

我会稍等片刻，让您处理一下您的兴奋… 好吗？太棒了。

现在我们来看看我们的代码做了什么。

+   第 1 行：`import sys`：这导入了 `sys` 模块，它提供了访问 Python 解释器使用或维护的一些变量以及与解释器交互紧密的函数。

+   第 2 行：`from PySide6.QtWidgets import QApplication, QLabel`：这从 `PySide6.QtWidgets` 模块导入了 `QApplication` 和 `QLabel` 类。`QApplication` 用于管理应用程序的全局资源和设置，而 `QLabel` 用于显示文本或图像。

+   第 3 行：`app = QApplication(sys.argv)`：这创建了一个 `QApplication` 实例。`sys.argv` 是传递给 Python 脚本的一组命令行参数。在 GUI 应用程序中，通常将 `sys.argv` 传递给 `QApplication`，以便它可以处理任何特定于 Qt 或底层平台的命令行参数。

+   第 4 行：`label = QLabel("Hello World")`：这创建了一个包含文本 "Hello World" 的 `QLabel` 实例。

+   第 5 行：`label.show()`：这会显示标签。默认情况下，Qt 中的小部件在你不显式调用它们的`show()`方法之前不会显示。

+   第 6 行：`sys.exit(app.exec())`：通过调用`app.exec()`启动应用程序的事件循环。事件循环允许应用程序对用户交互保持响应。`sys.exit()`确保当事件循环结束时，应用程序能够干净地退出。

就这样。构建桌面应用程序的“Hello World”只需要 6 行代码。

* * *

接下来，大多数在线教程都会教你关于按钮、小部件和库中包含的其他 971 个功能。虽然它们很重要，但我认为对于数据科学家来说，选择一个数据集，并围绕它快速构建一个简单的桌面应用程序，同时获得一些快速见解，是快速学习 PySide6 的最佳方式。

让我们专注于以下 3 个步骤：

1.  选择一个我们想要分析的有意思的数据集

1.  创建独立的可视化作为对数据集中有趣问题的回答

1.  将这些可视化封装在桌面应用程序中

我们的目标是构建我们的第一个应用程序，这个目标可以适用于各种用例。

* * *

## 您的第一个桌面应用程序：情人节消费者分析

当我开始做这个项目的时候，情人节即将来临，所以我想到分析人们在这个时候的消费情况，并将其转换成一个桌面应用程序。本文中使用的所有代码和数据都可在 GitHub 仓库[中找到](https://github.com/arunnthevapalan/valentines-day-desktop-gui-app)，这样你更容易跟随。

再次强调——少思考，快速执行。

![由 Amy Shamblen 在 Unsplash 上的照片](img/371b4767f4e36723531f78d559a58ad7.png)

[Amy Shamblen](https://unsplash.com/@amyshamblen?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

### 第 1 步：选择数据集

美国国家零售联合会已经超过十年一直在[进行关于人们如何庆祝情人节的调查](https://nrf.com/research-insights/holiday-data-and-trends/valentines-day/valentines-day-data-center)。我们将使用他们的调查数据进行分析，你可以从 Kaggle[下载](https://www.kaggle.com/datasets/joebeachcapital/valentines-day-consumer-data/data)，并且可以在[Creative Commons Public Domain license](https://creativecommons.org/publicdomain/zero/1.0/)下免费使用。

让我们导入所需的库并将数据集读入数据框中。

```py
# Import required libraries
import pandas as pd
import matplotlib.pyplot as plt # used for visualizations later

# Load the datasets
historical_spending = pd.read_csv('data/historical_spending.csv')
gifts_gender = pd.read_csv('data/gifts_gender.csv')
gifts_age = pd.read_csv('data/gifts_age.csv')
```

如我们所见，数据集包含 3 个 CSV 文件：

+   **历史支出：**这个数据集追踪了庆祝情人节的人数百分比、每人平均支出以及 2010 年至 2019 年期间在特定礼品类别（糖果、鲜花、珠宝、贺卡、外出、服装和礼品卡）上的支出金额。

![历史支出数据（以下所有图片均为作者截图）](img/756e79cd60f0713d0ee5a82aded5ec12.png)

历史消费数据（以下所有截图及图片均由作者提供）

+   **按性别划分的礼物：** 此数据集比较了男性和女性在情人节上的消费习惯，包括庆祝的人数百分比和不同礼物类别的消费百分比。

![按性别划分的礼物数据](img/70bcb1727b808fe37acaf4f0e567ac10.png)

按性别划分的礼物数据

+   **按年龄段的礼物：** 此数据集按年龄段细分情人节消费习惯，显示了庆祝活动和各种礼物类别的消费百分比。

![按年龄段的礼物数据](img/cdb2fd24e12ee0587ea5096976980d8a.png)

按年龄段的礼物数据

我们可以在这个数据集上提出一些有趣的问题：

1.  **历史消费趋势：** 过去十年中，每个人平均在情人节上的消费是如何变化的，以及哪些礼物类别的消费增长或下降最为显著？

1.  **礼物偏好的性别差异：** 情人节不同礼物类别的消费模式在男性和女性之间有何不同？

1.  **年龄组偏好：** 不同年龄段的情人节礼物偏好是什么，这种偏好如何随着年龄的变化而变化？

现在我们有了数据集和一些问题，让我们使用流行的 Python 库，如 Matplotlib，通过独立可视化来回答这些问题。

### 第 2 步：创建独立可视化

要了解过去十年情人节期间的消费模式，我们可以在每个变量上绘制折线图。

代码看起来可能像这样：

```py
# Create a color palette
palette = plt.get_cmap('Set1')

# Plot each column
num = 0
for column in historical_spending.drop(['Year', 'PercentCelebrating'], axis=1):
    num += 1
    plt.plot(historical_spending['Year'], historical_spending[column], marker='', color=palette(num), linewidth=2.5, alpha=0.9, label=column)

# Add legend
plt.legend(loc=2, ncol=2)

# Add titles
plt.title("Historical Spending Trends on Valentine's Day (2010-2019)", loc='left', fontsize=12, fontweight=0, color='orange')
plt.xlabel("Year")
plt.ylabel("Spending ($)")
plt.xticks(historical_spending['Year'])

# Show the plot
plt.show()
```

输出结果如下：

![情人节历史消费趋势](img/199692170078adc56291a1e73c416787.png)

情人节历史消费趋势。

我们可以看到从 2017 年到 2020 年消费显著增加，然后在 2021 年再次下降。2021 年之后，消费再次上升。在各个类别中，珠宝和外出就餐是花费最多的类别。

让我们继续下一个问题：不同性别在情人节不同礼物类别的消费模式有何不同？

为了理解这一点，我们可以创建一个条形图来比较男女的消费模式。

```py
# Set the width of the bars
barWidth = 0.3

# Remove the 'SpendingCelebrating' column which is not a gift category
gifts_gender = gifts_gender.drop('SpendingCelebrating', axis=1)

# Set position of bar on X axis
r1 = range(len(gifts_gender.columns[1:]))
r2 = [x + barWidth for x in r1]

# Make the plot
plt.bar(r1, gifts_gender.iloc[0, 1:], color='#7f6d5f', width=barWidth, edgecolor='grey', label='Men')
plt.bar(r2, gifts_gender.iloc[1, 1:], color='#557f2d', width=barWidth, edgecolor='grey', label='Women')

# Add xticks on the middle of the group bars
plt.xlabel('Gift Categories', fontweight='bold')
plt.xticks([r + barWidth for r in range(len(gifts_gender.columns[1:]))], gifts_gender.columns[1:], rotation=45)
plt.ylabel('Percentage of Spending (%)')
plt.title('Gender Differences in Gift Preferences on Valentine's Day')

# Create legend &amp; Show graphic
plt.legend()
plt.show()
```

输出结果如下：

![情人节礼物性别偏好](img/89431cb30aaa382bdc93636d288527ae.png)

情人节礼物性别偏好

当女性在糖果、贺卡、衣服和礼品卡上花钱时，男性似乎更倾向于购买珠宝、鲜花或在外过夜的花销最大。

让我们继续到最后一个问题：不同年龄段对情人节礼物的偏好是什么，这种偏好如何随着年龄的变化而变化？

代码如下：

```py
# Remove the 'SpendingCelebrating' column which is not a gift category
gifts_age = gifts_age.drop('SpendingCelebrating', axis=1)

# Set the width of the bars
barWidth = 0.85

# Set the position of the bars on the x-axis
r = range(len(gifts_age))

# Plot
for i, col in enumerate(gifts_age.columns[1:]):
    plt.bar(r, gifts_age[col], bottom=gifts_age[gifts_age.columns[1:i+1]].sum(axis=1), 
            edgecolor='white', width=barWidth, label=col)

# Add xticks on the middle of the group bars
plt.xlabel('Age Group', fontweight='bold')
plt.xticks(r, gifts_age['Age'])
plt.ylabel('Percentage of Spending (%)')
plt.title('Preferences for Valentine's Day Gifts based on Age Groups')

# Create legend &amp; Show graphic
plt.legend(loc='upper left', bbox_to_anchor=(1,1), ncol=1)
plt.show()
```

输出的可视化结果如下：

![](img/9f98b0e8c04d2ff1d8ee3ae1fb75f2e2.png)

糖果在所有年龄段都主导着消费，而在 65 岁及以上的最老年龄组中，贺卡的花销有所增加。我们还看到，随着年龄组的增加，整体礼物消费有所减少。

这些见解可以以报告或仪表板的形式呈现，但我们将构建一个交互式应用程序来展示这些结果。

### 第 3 步：将可视化作为桌面应用程序包装

到目前为止，我们已经知道如何创建一个基本的 hello-world 应用程序。我们也刚刚看到了如何创建所需的可视化。我们首先做这些是为了使这两个结合成一个应用程序的自然进程。

我们希望应用程序能够接受用户输入作为按钮并显示相关的可视化。让我们先看看代码，然后理解我们是如何到达这里的，稍后。

```py
import sys
from PySide6.QtWidgets import QApplication, QMainWindow, QPushButton, QVBoxLayout, QWidget
from matplotlib.backends.backend_qt5agg import FigureCanvasQTAgg as FigureCanvas
from matplotlib.figure import Figure
import matplotlib.pyplot as plt
import pandas as pd

class MplCanvas(FigureCanvas):
    def __init__(self):
        self.fig = Figure()
        super().__init__(self.fig)
        self.historical_spending = pd.read_csv('data/historical_spending.csv')
        self.gifts_gender = pd.read_csv('data/gifts_gender.csv')
        self.gifts_age = pd.read_csv('data/gifts_age.csv')

    def plot_historical_spending(self):
        self.fig.clf()
        ax = self.fig.add_subplot(111)
        palette = plt.get_cmap('Set1')

        # Plot each column
        num = 0
        for column in self.historical_spending.drop(['Year', 'PercentCelebrating'], axis=1):
            num += 1
            ax.plot(self.historical_spending['Year'], self.historical_spending[column], marker='', color=palette(num), linewidth=2.5, alpha=0.9, label=column)

        # Add legend and titles using the axis object
        ax.legend(loc=2, ncol=2)
        ax.set_title("Historical Spending Trends on Valentine's Day (2010-2019)", loc='left', fontsize=12, fontweight=0, color='orange')
        ax.set_xlabel("Year")
        ax.set_ylabel("Spending ($)")
        ax.set_xticks(self.historical_spending['Year'])

        # Refresh canvas
        self.draw()

    def plot_gender_spending(self):
        self.fig.clf()
        ax = self.fig.add_subplot(111)
        barWidth = 0.3

        if 'SpendingCelebrating' in self.gifts_gender.columns:
            self.gifts_gender = self.gifts_gender.drop('SpendingCelebrating', axis=1)

        r1 = range(len(self.gifts_gender.columns[1:]))
        r2 = [x + barWidth for x in r1]

        ax.bar(r1, self.gifts_gender.iloc[0, 1:], color='#7f6d5f', width=barWidth, edgecolor='grey', label='Men')
        ax.bar(r2, self.gifts_gender.iloc[1, 1:], color='#557f2d', width=barWidth, edgecolor='grey', label='Women')

        ax.set_xlabel('Gift Categories', fontweight='bold')
        ax.set_xticks([r + barWidth for r in range(len(self.gifts_gender.columns[1:]))], self.gifts_gender.columns[1:], rotation=45)
        ax.set_ylabel('Percentage of Spending (%)')
        ax.set_title('Gift Preferences by Genders on Valentine's Day')
        ax.legend()

        # Refresh canvas
        self.draw()

    def plot_age_spending(self):
        self.fig.clf()
        ax = self.fig.add_subplot(111)
        barWidth = 0.85

        if 'SpendingCelebrating' in self.gifts_age.columns:
            self.gifts_age = self.gifts_age.drop('SpendingCelebrating', axis=1)

        r = range(len(self.gifts_age))

        for i, col in enumerate(self.gifts_age.columns[1:]):
            ax.bar(r, self.gifts_age[col], bottom=self.gifts_age[self.gifts_age.columns[1:i+1]].sum(axis=1), 
                   edgecolor='white', width=barWidth, label=col)

        ax.set_xlabel('Age Group', fontweight='bold')
        ax.set_xticks(r, self.gifts_age['Age'])
        ax.set_ylabel('Percentage of Spending (%)')
        ax.set_title('Preferences for Valentine's Day Gifts based on Age Groups')
        ax.legend(loc='upper left', bbox_to_anchor=(1,1), ncol=1)

        # Refresh canvas
        self.draw()

class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()

        # Canvas setup
        self.canvas = MplCanvas()

        # Buttons
        self.btn_historical = QPushButton('Historical Spending Patterns')
        self.btn_historical.clicked.connect(self.canvas.plot_historical_spending)

        self.btn_gender = QPushButton('Spending Patterns by Gender')
        self.btn_gender.clicked.connect(self.canvas.plot_gender_spending)

        self.btn_age = QPushButton('Spending Patterns by Age')
        self.btn_age.clicked.connect(self.canvas.plot_age_spending)

        # Layout setup
        layout = QVBoxLayout()
        layout.addWidget(self.btn_historical)
        layout.addWidget(self.btn_gender)
        layout.addWidget(self.btn_age)
        layout.addWidget(self.canvas)

        # Central Widget
        widget = QWidget()
        widget.setLayout(layout)
        self.setCentralWidget(widget)

        # Window title
        self.setWindowTitle('Valentine's Day Spending Analysis')

# Start Qt event loop
if __name__ == '__main__':
    app = QApplication(sys.argv)
    mainWin = MainWindow()
    mainWin.show()
    sys.exit(app.exec())
```

我知道这需要消化很多内容，尤其是对于第一个桌面应用程序来说。

如果仔细检查，大部分代码都是从我们在早期步骤中创建的可视化中复用的。

尽管如此，我们将将其分解成块，并逐块吸收。

初看之下，我们看到代码中存在两个不同的类。

### 1/ MplCanvas 类：

这个类是一个自定义小部件，用作 Matplotlib 图形的容器。这就是可视化嵌入的地方。它继承自 `FigureCanvasQTAgg`，这是 Matplotlib 的一个特定后端，与 Qt 的事件循环集成，使得在 Qt 应用程序中嵌入 Matplotlib 图形成为可能。

下面是 `MplCanvas` 类所做的工作：

### 初始化（`__init__` 方法）：

+   初始化一个新的 Matplotlib `Figure` 对象，该对象将作为绘图画布使用。

+   使用此图形调用其基类（`FigureCanvas`）的初始化器，从而设置画布小部件。

+   将三个数据集从 CSV 文件加载到 pandas DataFrame 中，然后用于数据可视化。注意语法的变化，从传统的代码中，数据框被分配给类对象的属性。

```py
self.historical_spending = pd.read_csv('data/historical_spending.csv')
self.gifts_gender = pd.read_csv('data/gifts_gender.csv')
self.gifts_age = pd.read_csv('data/gifts_age.csv')
```

### **数据可视化方法**：

我们还将可视化代码重构为类下的简单函数。我们用来创建可视化的核心代码行保持不变。

+   `plot_historical_spending`：清除当前图形，设置新的子图，并创建一个基于 `historical_spending` DataFrame 的历史支出趋势的折线图。它设置了图形的标题、标签和图例。

+   `plot_gender_spending`：清除图形并创建一个条形图，比较使用 `gifts_gender` DataFrame 的性别支出模式。它修改数据框以删除不需要的列，设置图形的坐标轴，并添加图例。

+   `plot_age_spending`：与其他绘图方法类似，它清除图形并创建一个条形图来显示来自 `gifts_age` DataFrame 的不同年龄组的支出模式。

注意，我们将所有的`plt`实例替换为`ax`，这是由`self.fig.add_subplot(111)`创建的`Axes`实例。这使绘图命令指向与`FigureCanvas`关联的`Axes`对象，而不是全局 Matplotlib 状态。这些方法中的每一个都以对`self.draw()`的调用结束，该调用使用新图形更新画布。这在清除并重新绘制图形后显示新图表至关重要。

### 2/ `MainWindow`类：

`MainWindow`是 PySide6 应用程序的主要应用程序窗口。它继承自`QMainWindow`，这是一个方便的 Qt 类，用于创建带有菜单栏、状态栏和中心小部件的窗口。这个类负责应用程序的 UI 布局和交互性。

这里是`MainWindow`类的作用：

+   初始化`MplCanvas`对象，这是自定义 Matplotlib 画布小部件，其中将显示图表。

+   创建三个按钮允许用户选择要显示的数据可视化。

+   将按钮的点击信号连接到`MplCanvas`实例的适当绘图方法。这确保了当按钮被点击时，相应的图表将在画布上绘制。

+   将按钮和画布小部件组织成一个垂直框布局（`QVBoxLayout`），这定义了主窗口的整体布局。

+   将`QMainWindow`的中心小部件设置为包含框布局的`QWidget`。这是必需的，因为不能直接在`QMainWindow`上设置布局。

我们在这篇文章中使用的所有代码都已存储在[GitHub 仓库](https://github.com/arunnthevapalan/valentines-day-desktop-gui-app)中，供您参考。

让我们看看我们的最终应用：

![情人节消费分析桌面应用的屏幕截图](img/e559f841d044d63c3475750ba9e976b6.png)

情人节消费分析桌面应用的屏幕截图

![情人节消费分析应用的截图](img/b654a9b2d5e273a5c049fd3115cb5cba.png)

来自情人节消费分析应用的截图

* * *

## 最后的想法——应用升级？

为什么不。

我已经上瘾了——我不想停下来。我们是否可以构建一个机器学习应用，其中我们提供输入并获得预测？也许还可以添加一些类似于我们今天看到的可视化功能？

所以如果这对你感兴趣，你可能想在这里[Medium](https://arunnthevapalan.medium.com/)或[LinkedIn](https://www.linkedin.com/feed/?trk=)上关注我，以免错过。我对你们关于下一个要构建什么（在评论中！）的想法持开放态度。

同时，以下是我找到的构建此应用的有用（免费）资源：

+   [PySide6 的官方文档](https://doc.qt.io/qtforpython-6/)

+   [PySide6 的完整教程](https://www.pythonguis.com/pyside6-tutorial/)，从开发者视角（博客）

+   [从 freeCodeCamp 学习 Python GUI 桌面开发](https://www.youtube.com/watch?v=Z1N9JzNax2k)

你会相信这一切都在周末发生吗？如果我们**真正**想要的话，我们可以在短时间内完成很多事情。

我已经把这个指南简化了，你开始只需要跟着做。打开你最喜欢的编辑器，安装所需的库，下载数据集，然后构建你喜欢的项目。如果你做到了——在下面的评论中与我分享。

我迫不及待地想看看你将建造什么！

* * *

*想要获取更多关于进入数据科学领域的见解、真实经验和学习经验，请考虑**加入我的私人电子邮件好友名单**。*
