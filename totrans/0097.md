# AI 初学者指南 – 直观且全面解释

> 原文：[`towardsdatascience.com/ai-for-the-absolute-novice-intuitively-and-exhaustively-explained-7b353a31e6d7`](https://towardsdatascience.com/ai-for-the-absolute-novice-intuitively-and-exhaustively-explained-7b353a31e6d7)

!["《高尚的开始》由 Daniel Warfield 使用 Midjourney 创作。除非另有说明，所有图片均为作者所有。文章最初在直观且全面解释上发布。](img/b3e18c9f66a658440aabd01137430836.png)

“《高尚的开始》由 Daniel Warfield 使用 Midjourney 创作。除非另有说明，所有图片均为作者所有。文章最初在[直观且全面解释](https://iaee.substack.com/)上发布。”

在这篇文章中，我们将像专业人士一样构建一个 AI 模型，假设没有任何先前的知识。这篇文章完全不假设任何软件开发经验。

我们将首先设置一个可以运行代码的环境，然后我们将学习基本的 Python 知识，并在学习过程中解决一些练习问题。一旦我们在 Python 上打下坚实的基础，我们将学习 PyTorch 的基础知识，这是 Python 中用于开发 AI 模型的一个流行工具。最后，我们将使用 PyTorch 来训练一个神经网络以理解图像。

**这对谁有用？** 任何想要开始学习制作 AI 模型或想要深入了解数据科学主题的人。

**这篇文章有多高级？** 这篇文章是为绝对初学者量身定制的，可能对初学者和高级学习者都有用。

**先决条件：** 无。

## 人工智能的基本理论

AI、数据科学、机器学习；这些都是极其广泛的术语，包括大量概念。在这篇文章中，我们将把 AI 概念化为通过查看解决问题的示例来训练计算机系统解决问题的过程。这个过程被称为训练。

![训练的想法。使用数据来教 AI 模型关于一个问题的知识。图片来自 Pexels。](img/0f72974800554ee56c39d9ea2a033662.png)

训练的想法。使用数据来教 AI 模型关于一个问题的知识。图片来自[Pexels](http://www.pexels.com)。

一旦 AI 模型被训练，我们将使用该 AI 模型进行预测。

![一旦模型被训练来理解问题，我们就可以使用这个 AI 模型根据它从未见过的图像进行预测。图像来源。](img/36039c3c476ec29f82a13c885c178ac9.png)

一旦模型被训练来理解问题，我们就可以使用这个 AI 模型根据它从未见过的图像进行预测。图像[来源](https://www.pexels.com/photo/beige-cat-with-gold-colored-crown-1314550/)。

那就是我们将在本教程中要做的事情。不过，在我们进入 AI 内容之前，我们需要设置一个环境，以便开始运行代码。

## 设置编码环境

无论新手还是专业人士，都使用 Google Colab 来开发 AI 模型。如果您已经有了 Google 账户，您可以轻松设置 Google Colab。首先，点击[此链接](https://colab.research.google.com/)。这将打开一个名为“Colab 笔记本”的东西：

![“欢迎使用 Colab”笔记本，链接将打开。](img/11f116bbad456ff87451cad2ac807d08.png)

[“欢迎使用 Colab”笔记本](https://colab.research.google.com/)，链接将打开。

Colab 笔记本是我们在本文剩余部分进行所有编码的地方。如果您没有出现标记为“打开笔记本”的窗口，您可以通过转到“文件”并选择“打开笔记本”来打开它。

![如果“打开笔记本”窗口没有打开，您可以通过“文件”>“打开笔记本”来访问它。](img/e415961d521e3bb2c94851ad3f12f5f7.png)

如果“打开笔记本”窗口没有打开，您可以通过“文件”>“打开笔记本”来访问它。

当“打开笔记本”窗口打开时，点击左下角的“新建笔记本”。

![图片](img/11f116bbad456ff87451cad2ac807d08.png)

当您这样做时，Google Colab 将创建一个新的笔记本。

![图片](img/ce54ff3bf5b0b317de64df95c8e6f256.png)

它还会在您的 Google Drive 中添加一个新的文件夹，名为“Colab 笔记本”，其中包含您刚刚创建的笔记本。

![图片](img/6cd1f02ca50a9e2087a3afb176b891ce.png)

基本上，Google Colab 就像 Google Sheets、Google Slides 或 G-Suite 提供的其他产品一样。通过创建一个新的笔记本，您实际上是将 Google Colab 添加到 Google Drive 的工具包中。您会注意到，现在您已经创建了一个笔记本，您可以通过在 Google Drive 中右键单击，选择“更多”，然后选择“Google Colaboratory”来创建另一个笔记本。

![图片](img/834ed784355e539340a6b65a23c06d04.png)

我们已经创建了一个笔记本，目前标题为“ Untitiled0.ipynb”，位于“我的驱动器 > Colab 笔记本”。我们将使用它来了解 Colab 的工作方式。如果您找不到它，您应该能够创建一个新的笔记本并继续操作。

## Google Colab 简介

![图片](img/5373902b21fa22c172fa81a2db4041d8.png)

我们在这里，我们的第一个 Colab 笔记本。首先，让我们更改名称。您可以通过选择左上角的名称并编辑它来做到这一点。我会将其命名为“我的第一个笔记本”。这个名称更改也会在 Google Drive 中反映出来。

![图片](img/e063ec07896bfcf4653052128c5692b4.png)

当您在 Google Colab 中进行操作时，实际上并不是在您的计算机上运行代码。相反，您在您的计算机上定义代码，然后将该代码发送到云端的计算机上，以便它运行您的代码。这被称为“运行时”，即现在分配给运行您的代码的计算机。当第一次使用 Colab 时，第一步是点击右上角的“连接”。当您这样做时，“连接”按钮将消失，并会弹出一个带有图形的小部件。

![图片](img/db43629ecbb8ebe1cf9970694621b7b7.png)

如果您点击那些小图，会出现一个侧边栏。

![](img/441e853accdc1807cdaeab9e4a024767.png)

这两个图分别是您当前连接的计算机的 RAM 和磁盘空间。由于您没有付费的 Google Colab 订阅，您只能访问小型计算机，如果用户很多，您可能会失去访问权限，但应该足够您开始使用。按“资源”旁边的“X”键可以关闭侧边栏。

现在我们已经连接到运行时，我们可以开始尝试编写 Python 代码。我们可以通过点击“开始编码”的框并输入一些代码来实现。如果我们按下播放按钮，我们会得到一个结果。

![](img/81ff13c1a33137433d6ca7f20bca0ee3.png)

我们刚刚编辑了一个名为“代码单元格”的东西。代码单元格是一个我们可以用来编写和运行代码的块。如果您将鼠标悬停在代码单元格中心下方，您可以创建一个新的代码单元格。（或者您可以在菜单中选择“插入”并点击“代码单元格”）。

![](img/60b9b2392a08b5da5ceb1f9f81ced6c4.png)

一旦我们创建了一个新的代码单元格，我们就可以编写和运行不同的代码块。

![](img/da8a78cd033db3f264057722dd0e92b5.png)

数据科学是一个高度实验性的学科，因此文档非常重要。我们可以使用文本单元格来编写笔记、思考和描述正在发生的事情。

![](img/ce5ac20879b902aad0a43ef0d9e6cbed.png)

文本单元格允许您以 markdown 风格编写文本。Markdown 实质上是一种用于编写包含标题、图像和其他内容的文档的非常简单的编程语言。Markdown 非常有用，但我们不会在本篇文章中涉及它。

![使用 markdown 制作文本块的示例](img/31b228be8d7d217cb42c489e5b4dcc17.png)

使用 markdown 制作文本块的示例

再看看我们之前打开的"[欢迎使用 Colab](https://colab.research.google.com/)"笔记本。如您所见，Colab 允许代码块之间交织丰富的文档，这也是为什么该平台在构建 AI 模型和其他数据科学应用中如此受欢迎。

![注意“欢迎使用 Colab”笔记本中包含代码与丰富文档的交织](img/f57c9bf64ef1d0e8d719d855dcacfc49.png)

注意"[欢迎使用 Colab](https://colab.research.google.com/)"笔记本中包含代码与丰富文档的交织。

好的，现在我们已经了解了 Colab 的基础知识，我们可以开始学习 Python。

## Python 简介

Python 是一种非常流行且功能强大的编程语言，具有丰富的特性和庞大的社区。我们当然不会在一篇文章中涵盖 Python 的所有功能。然而，我们将涵盖我们构建第一个 AI 模型所需的所有基础知识。

首先，我们将介绍一些 Python 概念，然后通过一些练习题来更深入地探索这些概念。一旦我们掌握了基础知识，我们就会转向实现人工智能。

### 注释

在 Python 中，你可以以注释的形式编写编程语言忽略的任意文本。注释很有用，因为它允许你用普通的英语解释代码中的内容。

![注释，以`#`符号开头的一行代码。](img/60c74a325647763123a022b478c585ab.png)

注释，以`#`符号开头的一行代码。

我将经常使用注释来描述代码中的内容。

### 变量

变量是几乎所有编程语言，包括 Python 中最基本的概念。它们用于在程序中存储数据，并且写作如下：

```py
var = 3
```

如果我们将这个代码块放入代码单元格中，然后打印`var`的值，我们会看到代码单元格打印出`3`

![](img/26ecfdb009c3c5c560db81b5fcbcebf2.png)

在这种情况下，`var`是一个存储值`3`的变量。我们可以创建更多的变量，然后例如将它们相加：

```py
var1 = 1
var2 = 17
print(var1+var2)
```

![在这个代码块中，我们创建了两个变量，然后打印出将它们相加的结果。](img/c538c7d634ffd162092e7a9e0475e27e.png)

在这个代码块中，我们创建了两个变量，然后打印出将它们相加的结果。

在这种情况下，我们只使用整数，但变量可以存储不同类型的信息，我们将在以下章节中介绍。

### 数据类型：整数

我们已经接触过一种数据类型，即`整数`。例如，这是一个像`1`或`-27`这样的整数。

![](img/a04ebb01f87bdcd53e6feb2404dc337a.png)

### 数据类型：字符串

另一个常见的数据类型是`字符串`。这种数据类型表示“字符序列”（即文本）。字符串可以通过将文本用引号（`""`）或撇号（`''`）括起来来定义。

![](img/207f15651d5c09f6b5eda22b7303a137.png)

### 数据类型：浮点数

`浮点数`类似于`整数`，但它们可以是小数，而不是整数。它们在数字中有一个`.`。

![](img/44888646b7d4bbebd180ec27637b1fec.png)

* * *

**注意**：现在我们可能已经对代码块的概念感到舒适，我将在文章本身中编写代码块，而不是使用大量不必要的截图。当需要时，我仍会提供截图。

* * *

### 数据类型：列表

列表比讨论过的其他所有数据类型都要复杂一些。基本上，列表不是单一的事物，而是一系列事物的集合。你可以创建一个整数列表：

```py
list_of_ints = [1,2,3,10,20,30]
```

一个字符串列表：

```py
list_of_strings = ['string 1', 'string 2', 'another string!']
```

甚至可以是一个列表的列表

```py
list_of_lists = [[1,2,3], [4,5,6], [7,8,9]]
```

列表在 Python 中解锁了许多令人兴奋的工作流程。例如，你可以进行所谓的“迭代”。你可以遍历列表中的每个元素并对它执行某些操作：

```py
list_of_numbers = [1, 2, 3]
for num in list_of_numbers:
  print(num+10)
```

![上面的代码单元格的输出。注意这段代码是如何通过将每个值分配给 `num`，然后 `num` 在打印之前加上 10 来迭代列表中的每个值。因此，这段代码打印出列表中的每个值加 10。](img/c5a8146a868f4a6b308b5663869760de.png)

上面的代码单元格的输出。注意这段代码是如何通过将每个值分配给 `num`，然后 `num` 在打印之前加上 10 来迭代列表中的每个值。因此，这段代码打印出列表中的每个值加 10。

你也可以通过“索引”从列表中获取特定值。你使用方括号符号（`[]`）从列表中提取某个项目。许多新开发者会遇到的一个怪癖是，在计算机中，我们是从零开始计数而不是从一。

```py
list_of_numbers = [10, 20, 30]

print('value at index 0:')
print(list_of_numbers[0])

print('------')

print('value at index 2:')
print(list_of_numbers[2])
```

![索引 0 的值是列表中的第一个元素，索引 2 的值是列表中的第二个值，等等。](img/c50147fd3f78783274bcea8fb6c1cb69.png)

索引 0 的值是列表中的第一个元素，索引 2 的值是列表中的第二个值，等等。

索引和迭代允许实现非常复杂的功能，我们将在文章的后面部分探讨。

### 函数

通常，你会创建一些执行重要操作的代码块，然后想要多次重用那段代码。作为一个非常简单的例子，想象你正在用块编写代码，并且你不断地需要计算这些块的体积。

```py
# several blocks (rectangular prisms), expressed as a list with
# [length, width, height]
block1 = [2,3,5]
block2 = [3,6,7]
block3 = [2,9,1]

# calculating the volume of each block (length * width * height)
volume1 = block1[0] * block1[1] * block1[2]
volume2 = block2[0] * block2[1] * block2[2]
volume3 = block3[0] * block3[1] * block3[2] 
```

在这种情况下，创建一个计算块体积的函数可能很有用。

```py
#defining a function which takes in a block and outputs a volume
def calc_volume(block):
  return block[0]*block[1]*block[2]

# several blocks (rectangular prisms), expressed as a list with
# [length, width, height]
block1 = [2,3,5]
block2 = [3,6,7]
block3 = [2,9,1]

# calculating the volume of each block
volume1 = calc_volume(block1)
volume2 = calc_volume(block2)
volume3 = calc_volume(block3)
```

创建函数时，你使用关键字 `def` 来告诉 Python 你正在创建一个函数，然后给函数命名（在这个例子中是 `calc_volume`），然后指定输入（在这个例子中是 `block`）。`return` 语句指定函数的输出。

无论你想用代码定义多么复杂的过程，通常都可以用一个具有输入和输出的函数来表示。因此，函数可以是非常简单、非常复杂，或者介于两者之间。

### 类

类是一种创建包含特定数据和功能的数据类型的方法。在计算机科学中，这被称为面向对象编程。

与将块定义为列表不同，我们可以创建一个显式请求长度、宽度和高度的 `Block` 类。

```py
class Block:
  def __init__(self, length, width, height):
    self.length = length
    self.width  = width
    self.height = height
```

这定义了一个名为 `Block` 的类。在这个例子中，类 `Block` 包含一个名为 `__init__` 的函数。`__init__` 是一个特殊函数，它指定了如何创建一个新的 `Block`（称为“初始化”函数）。当我们想要创建一个新的 `Block` 时，我们需要告诉这个新的 `Block` 它的宽度、长度和高度。这个函数然后将这些数据保存到创建的新 `Block` 中。关键字 `self` 用于表示正在创建的特定块。现在不必完全理解这一点，稍后应该会更容易理解。

一旦我们实现了这个类，我们就可以创建这个类的“实例”，这实际上是将`Block`的抽象蓝图转化为几个具体的块实例。

```py
class Block:
  def __init__(self, length, width, height):
    self.length = length
    self.width  = width
    self.height = height

# creating instances of the Block class.
block1 = Block(2,3,5)
block2 = Block(3,6,7)
block3 = Block(2,9,1)
```

这种通用方法的酷之处在于，我们可以将计算体积的函数放入`Block`本身。每当你在类中创建一个函数（也常被称为方法）时，它自动接收`self`变量，这一切都在 Python 的底层处理。我们可以使用这个变量来获取`Block`特定实例的长度、宽度和高度，以计算其体积。

```py
class Block:
  def __init__(self, length, width, height):
    self.length = length
    self.width  = width
    self.height = height

  def calc_volume(self):
    return slef.length * self.width * self.height

# creating instances of the Block class.
block1 = Block(2,3,5)
block2 = Block(3,6,7)
block3 = Block(2,9,1)

#calculating the volumes of each block
volume1 = block1.calc_volume()
volume2 = block2.calc_volume()
volume3 = block3.calc_volume()
```

随意尝试这段代码，这样您可以更好地了解它是如何工作的。在代码的各个部分放置打印语句通常是一个很好的策略，以更好地理解正在发生的事情。例如，如果我们添加以下打印语句：

```py
class Block:
  def __init__(self, length, width, height):
    self.length = length
    self.width  = width
    self.height = height
    print('initialized block') #<----------------------- print statement

  def calc_volume(self):
    print('calculating volume...') #<------------------- print statement
    return self.length * self.width * self.height
    print('volume calculated!') #<---------------------- print statement

# creating instances of the Block class.
block1 = Block(2,3,5)
block2 = Block(3,6,7)
block3 = Block(2,9,1)

#calculating the volumes of each block
volume1 = block1.calc_volume()
volume2 = block2.calc_volume()
volume3 = block3.calc_volume()
```

当我们运行这个代码块时，我们得到以下结果：

![图片](img/e38b790b56783a92b39598fa89ef264b.png)

我邀请您反思这个输出。每次我们创建一个新的块时，`initialized block`的打印语句都会运行，这就是为什么有三个`initialized block`的原因。可能不太直观的是，`calculating volume...`被打印出来，而`volume calculated!`没有被打印。这是因为，当你在一个函数中调用`return`时，该函数返回一个值然后停止执行函数。因为`return`在`volume calculated!`的打印语句之前存在，所以`volume calculated!`实际上从未被打印。还有各种各样的小怪癖，只有通过自己尝试用 Python 编写代码才能学到，所以我邀请您尝试玩转这段代码，看看会发生什么。

注意使用`.`来计算一个块的体积：

```py
volume1 = block1.calc_volume()
```

在这个上下文中，`.`运算符本质上表示“从这个对象获取一些东西”，在这种情况下就是`calc_volume`函数。我们也可以从对象中获取数据，如下所示：

```py
block1 = Block(2,3,5)
print('block length:')
print(block1.length)
print('block width:')
print(block1.width)
print('block height:')
print(block1.height)
```

![图片](img/318cd335c853e234b52f9f591c46a84b.png)

在我们开始学习复杂的 AI 内容之前，我还有一个主题想要介绍，那就是继承。

### 继承

继承的概念本质上就是，如果一个类能够从另一个类继承一些功能会怎样。

例如，如果我们想指定一个立方体，它就像一个块，但立方体的长度、宽度和高度都是相同的数字。我们可以简单地使用我们的`Block`类来做这件事：

```py
cube = Block(10,10,10)
```

这完全是可以接受的，但对于更复杂的项目来说，这可能会有些繁琐。我们还有创建一个新的`Cube`类的选项，这个类继承了一些`Block`的核心功能。

```py
#the class for Block
class Block:
  def __init__(self, length, width, height):
    self.length = length
    self.width  = width
    self.height = height

  def calc_volume(self):
    return self.length * self.width * self.height

#the class for Cube, which inherits from class Block
class Cube(Block):
  def __init__(self,length):
    super().__init__(length, length, length)

cube = Cube(10)
print('volume of cube with an edge length of 10:')
print(cube.calc_volume())
```

![图片](img/9333c1383358cb4208c7346c90ab677c.png)

在这里，我们定义了一个`Cube(Block)`类，这意味着我们正在创建一个`Cube`类，它继承自`Block`类的功能。

如您所见，从这段代码中，我们创建了一个名为 `Cube` 的类，它能够从 `Block` 调用 `calc_volume` 函数。在底层，`Cube` 有长度、宽度和高度（因为它继承自 `Block`），但我们没有明确地定义它们，而是在 `Cube` 的 `__init__` 函数中将单个输入 `length` 传递给 `Block` 的 `__init__` 函数中的所有输入。我们通过以下行 `super().__init__(length, length, length)` 来做到这一点。在这行代码中，`super` 表示“这个类继承的类”，即 `Block`，`.__init__` 从那个类获取初始化函数，而 `(length, length, length)` 将 `Cube` 的输入长度传递给 `Block` 初始化函数中的长度、宽度和高度。

这可能看起来很多，确实如此。幸运的是，你不需要成为继承方面的专家，你只需要理解核心概念就可以开始尝试在 Python 中进行 AI 实验。只要你知道一个类可以继承另一个类的功能，你就没问题了。

好的，我们已经覆盖了我们目的中最重要的 Python 基础知识。让我们通过一些练习问题来巩固这些知识，然后开始尝试使用 AI。

## Python 练习问题

查看以下代码单元，并尝试猜测输出结果。然后，运行代码单元并查看发生了什么。如果你不理解某个问题，将代码单元粘贴到 ChatGPT 中，告诉 ChatGPT 你是一个初学者，并请它描述代码单元。

### 问题 1

以下代码的输出是什么？

```py
var1 = 3
var2 = 7 + var1
print(var)
```

### 问题 2

以下代码的输出是什么？

```py
arr = [1,2,3,4,5]
print(arr[2])
```

### 问题 3

以下代码的输出是什么？

```py
class Printer:
  def __init__(self, number):
    self.number = number + 1
    print('number set!')

  def print(self):
    print('the number is:')
    print(self.number)

p = Printer(3)
p.print()
```

### 问题 4

以下代码的输出是什么？

```py
vals = [0,1,2,3,4]
for v in vals:
  print(v+10)
```

### 问题 5

以下代码的输出是什么？提示：像计算机一样思考，从上到下，从左到右逐行逐字符地分析。

```py
matrix = [[0,1,2],[3,4,5],[6,7,8]]
print(matrix[1][2])
```

### 问题 6

以下代码块的输出是什么？提示：当你同时调用多个函数时，从最内层的函数开始思考，到最外层的函数。

```py
def func1(value):
  return value+3

def func2(value):
  return value/3

print(func1(func2(10)))
```

### 问题 7

以下代码块的输出是什么？提示：注意这个问题与上一个问题的输出是等效的。

```py
def func1(value):
  return value+3

def func2(value):
  return value/3

value = func2(10)
value = func1(value)
print(value)
```

## Python 库和 PyTorch 简介

Python 中的库是一系列类和函数的集合，它们都被设计成可以协同工作来完成某些任务。有一些库允许你绘图，通过互联网进行通信，以及各种其他复杂的功能。在这篇文章中，我们将使用名为 PyTorch 的库来构建一个 AI 模型。

Google Colab 已经安装了 PyTorch，因此我们可以通过简单地运行以下代码来使用 PyTorch：

```py
import torch
```

在 PyTorch 中，要开始玩转 AI，最基本需要理解的东西可能是“张量”。

### PyTorch 概念 1：张量

这里有一个创建张量的例子。

```py
import torch
tensor = torch.tensor([[1.0, -1.0], [2.9, -3.1]])
print(tensor)
```

![](img/f55bf3fffae176704404d7048c7168d7.png)

张量是某些维度上的数字块。你可以有一个 0 维张量（只是一个单独的数字）：

```py
# making a 0D tensor
tensor = torch.tensor(42)
print(tensor)
```

![](img/718d20e40222673aa3da1ba30991cf08.png)

一维张量（也称为向量或列表）：

```py
# making a 1D tensor
tensor = torch.tensor([1,2,3,4,5])
print(tensor)
```

![](img/02ee9470a7686af7fa71c9234c33bee7.png)

二维张量（也称为矩阵）：

```py
# making a 2D tensor
tensor = torch.tensor([[1.0, -1.0], [2.9, -3.1]])
print(tensor)
```

![](img/f55bf3fffae176704404d7048c7168d7.png)

三维张量：

```py
# making a 2D tensor
tensor = torch.tensor([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
print(tensor)
```

![](img/8d886bc6cb4c516c35ad817697f53477.png)

等等。张量可以任意大，并且可以有任意数量的维度。处理张量时，一个常见的事情是找出它们有多少维度，以及每个维度有多大。我们可以通过获取张量的 `shape` 来做到这一点。

```py
# getting the shape of a 3D tensor
tensor = torch.tensor([[[1, 2], [3, 4]], [[5, 6], [7, 8]]])
print(tensor.shape)
```

![](img/7ba124d01fc19b894d966995dff12712.png)

张量在 AI 中被广泛使用。当你处理一个问题时，你会将你处理的数据转换为张量，然后模型在张量上执行数学运算以将其转换为输出，输出也是一个张量。模型本身的参数实际上也是张量。对张量有直观的理解对于理解 AI 非常有价值；在底层都是张量。

### PyTorch 概念 2：构建 AI 模型

好的，现在让我们实际构建一个简单的模型。在 PyTorch 中，这是通过创建一个表示 AI 模型的类来完成的。这个类应该继承 PyTorch 中的另一个名为 `Module` 的类

```py
import torch
import torch.nn as nn #<- we'll be using the module `nn` within torch often
                      # which is why we're importing it seperatly

# Define our first AI model
class MyFirstAIModel(nn.Module):
  # the implementation for our model
```

这是在 PyTorch 中构建 AI 模型的一种常见方法。PyTorch 的开发者们已经创建了一系列方便的功能，我们可以通过简单地继承 `nn.Module` 来理所当然地使用这些功能。让我们使用这个功能来构建一个简单的神经网络。

神经网络，作为典型的 AI 模型，是一系列相互连接的“神经元”。这些连接具有权重，这些权重会更新以改变模型“思考”的方式。我们稍后会更深入地探讨这个理论，但现在是时候尝试在 PyTorch 中构建一些随机的神经网络，以了解 PyTorch 的工作原理了。

![一个神经网络的概念图，它通过许多相互关联的连接将一些表示为向量的输入（一维张量）连接到另一个向量。](img/19b6fd38c5bd44ef38cb0cee3eb5b55f.png)

一个神经网络的概念图，它通过许多相互关联的连接将一些表示为向量的输入（一维张量）连接到另一个向量。

我们可以使用上面的图像在 PyTorch 中实现神经网络，以下代码如下：

```py
1 import torch.nn as nn
2 
3 # Define the neural network
4 class MyFirstAIModel(nn.Module):
5   def __init__(self, input_size, hidden_size, output_size):
6     super(MyFirstAIModel, self).__init__()
7     self.fc1 = nn.Linear(input_size, hidden_size)
8     self.fc2 = nn.Linear(hidden_size, output_size)
9 
10  def forward(self, x):
11    x = self.fc1(x)
12    x = self.fc2(x)
13    return x
14
15 model = MyFirstAIModel(3,4,2)
```

让我们逐行分析。

+   **第 1 行：** 我们导入 `torch.nn`，它包含我们可以用来构建 AI 模型的类和函数。

+   **第 4 行：** 我们定义一个新的 AI 模型为一个类，该类通过 `class MyFirstAIModel(nn.Module):` 继承 `nn.Module`。这意味着我们的 AI 模型继承了一组我们不必担心的功能。

+   **行 5:** 我们使用`def __init__(self, input_size, hidden_size, output_size):`这一行定义了`MyFirstAIModel`的初始化函数。这是一个函数，它接受一个输入`self`（这是类中所有函数的情况），以及神经网络的`input_size`、`hidden_size`（中间层的尺寸）和`output_size`。最终，这些输入定义了我们的模型大小。

+   **行 6:** 在初始化函数中，我们调用继承自的类的初始化函数（`nn.Module`）。这一行具体做了什么？我并不清楚，可能 99%的数据科学家也不完全了解。如果你有兴趣，可以查看一下，但 PyTorch 的整个理念就是不需要了解所有内容。这一行通过运行`nn.Module`的初始化函数，将我们的 AI 模型设置为 AI 模型。

+   **行 7:** 在 PyTorch 中，神经网络的层被称为线性层。在这里，我们说明了层应该有多少输入，以及应该有多少输出。线性层也常被称为全连接层，因此变量名是`fc1`。

+   **行 8:** 我们定义了第二个全连接层`fc2`。

+   **行 10:** 现在我们已经创建了初始化函数，我们可以指定数据如何通过模型以产生某些输出。给模型提供一些输入，并让模型生成一些输出，这个过程通常被称为“前向传播”。在 PyTorch 中，我们通过指定一个`forward`函数来实现前向传播，该函数接受一些输入（在这种情况下是`x`）。

+   **行 11:** 我们将输入提供给我们的神经网络的第一层，并将结果保存为`x`。

+   **行 12:** 我们将前一层（`x`）的输出传递给下一层，然后将该值保存为`x`。

+   **行 13:** 我们返回`x`，从而返回整个模型的输出。

+   **行 15:** 实际创建一个由 3 个神经元、4 个神经元和 2 个神经元组成的模型实例。

我们可以继续创建一个张量，并通过我们的模型来查看会发生什么。

```py
import torch
import torch.nn as nn

# Define the neural network
class MyFirstAIModel(nn.Module):
  def __init__(self, input_size, hidden_size, output_size):
    super(MyFirstAIModel, self).__init__()
    self.fc1 = nn.Linear(input_size, hidden_size)
    self.fc2 = nn.Linear(hidden_size, output_size)

  def forward(self, x):
    x = self.fc1(x)
    x = self.fc2(x)
    return x

model = MyFirstAIModel(3,4,2)
data_input = torch.tensor([1, 2, 3], dtype=torch.float32)
output = model(data_input)
print(output)
```

![图片](img/06d92100e32ae1620486ca6e135840ba.png)

正如你所见，我们输入了一个长度为 3 的张量（对应于神经网络的三输入），得到了一个长度为 2 的张量（对应于神经网络的两个输出）。这个 AI 模型尚未经过训练，所以模型内的参数是随机的，这就是为什么我们得到了一个随机输出。

到目前为止，你可能有两个问题。`grad_fn`是什么，我们如何训练模型？你可能对神经网络的概念及其实际工作方式仍然感到不确定。让我们暂时放下 PyTorch，花点时间描述一下人工智能背后的理论。

![加入 IAEE](img/1a1947e4d9b5df0af55581c234f10d42.png)

[加入 IAEE](https://iaee.substack.com/)

## 人工智能理论

当然，整个 AI 理论是一个相当广泛的话题。我们将理论限制与本文相关的部分。

让我们回顾一下神经网络的核心概念。在底层，神经网络可以被理解为数据存储的位置，以及模型用来处理输入并将其转换为输出的权重。

![神经网络节点是值存储的地方，它们之间的线条代表一个节点的值如何影响其他节点的值。](img/19b6fd38c5bd44ef38cb0cee3eb5b55f.png)

神经网络节点是值存储的地方，它们之间的线条代表一个节点的值如何影响其他节点的值。

假设你正在尝试预测一张图片中是否包含狗或猫。你可能将图片展平成一个向量，然后通过神经网络，最后得到两个值，这两个值代表模型认为这张图片是狗还是猫。

![一个概念图，展示了神经网络可能被用来预测图像中是否包含狗或猫。图像被展平成一个向量，然后通过神经网络，最终模型做出预测。在这个图中只显示了部分连接，但在每一层之间，都有一个密集的连接集，将一层的所有节点连接到下一层的所有节点。](img/dce3d12b464be7442e3849f0b0864d8b.png)

一个概念图，展示了神经网络可能被用来预测图像中是否包含狗或猫。图像被展平成一个向量，然后通过神经网络，最终模型做出预测。在这个图中只显示了部分连接，但在每一层之间，都有一个密集的连接集，将一层的所有节点连接到下一层的所有节点。

神经网络通过使用加法和乘法的组合来进行预测。在每条连接上都有一个权重，输入会乘以这个权重。每个神经元都有多个连接，这些连接的结果都会相加。

![神经网络内计算值的通用过程。输入神经元乘以权重，然后将这些操作的成果相加，以定义未来神经元的值。](img/0606049cd851a9a469cea3936a5ca0ad.png)

神经网络内计算值的通用过程。输入神经元乘以权重，然后将这些操作的成果相加，以定义未来神经元的值。

当我们通过模型传递数据时，总会得到一些输出，尽管对于一个新的模型来说，输出可能非常错误。如果我们给模型一个我们知道包含狗或猫的输入，我们可以让模型预测它认为这个输入包含狗还是猫。然后，我们可以利用模型预测的结果和我们已知信息的差异来更新模型，使其变得更好。这个过程被称为训练。

![训练过程的示意图。你给模型提供一些已知期望输出的数据，然后更新模型，使其更少出错。](img/1d9819dbae09379614edf8c652a26903.png)

训练过程的示意图。你给模型提供一些已知期望输出的数据，然后更新模型，使其更少出错。

实际上训练的方式可能有点复杂，但核心概念相当简单。如果输出结果是 20%的狗，而应该有 100%的狗，那么我们就简单地调整模型的参数，使得输出结果稍微少一些错误。如果我们对成千上万张狗和猫的图片重复这个过程，最终我们会得到一个能够学会区分狗和猫的模型。

在人工智能背后的数学中，用来跟踪参数是否应该更大或更小的东西被称为“梯度”。在这篇文章中，我们不会深入探讨梯度，但我有一些文章探讨了这个问题，如果你感兴趣的话：

> [**What Are Gradients, and Why Do They Explode?**](https://towardsdatascience.com/what-are-gradients-and-why-do-they-explode-add23264d24b)
> 
> [**CUDA for AI – Intuitively and Exhaustively Explained**](https://towardsdatascience.com/cuda-for-ai-intuitively-and-exhaustively-explained-6ba6cb4406c5)

我们之前定义的简单神经网络有一个问题，那就是它是线性的。回想一下，在我们定义模型的时候，我们使用了来自 Torch 的“线性”层。

```py
1 import torch.nn as nn
2 
3 
4 class MyFirstAIModel(nn.Module):
5   def __init__(self, input_size, hidden_size, output_size):
6     super(MyFirstAIModel, self).__init__()
7     self.fc1 = nn.Linear(input_size, hidden_size)    #<----Recall
8     self.fc2 = nn.Linear(hidden_size, output_size)   #<----Recall
9 
10  def forward(self, x):
11    x = self.fc1(x)
12    x = self.fc2(x)
13    return x
```

在这个模型中，每个神经元的值是通过简单的加法和乘法计算得出的。用数学术语来说，我们说神经元与输入是线性相关的。这是 PyTorch 的`nn.Linear`层的默认行为。

![每个 nn.Linear 层计算输入和输出之间的简单线性关系。换句话说，输出中的值是通过简单的加法和乘法计算得出的。](img/0606049cd851a9a469cea3936a5ca0ad.png)

每个 nn.Linear 层计算输入和输出之间的简单线性关系。换句话说，输出中的值是通过简单的加法和乘法计算得出的。

这可能适用于某些问题，但现实世界中的许多问题不能用简单的线性关系来建模。为了解决这个问题，我们使用所谓的“激活函数”将非线性引入模型。有各种各样的激活函数，它们都有相同的目标；允许线性模型学习非线性关系。以 sigmoid 激活函数为例：

![Sigmoid 激活函数。理解这个函数的具体数学不是必要的。但从概念上讲，重要的是要认识到输入以非线性方式与输出相关联。我们可以利用输入和输出之间的这种复杂关系，使我们的 AI 模型理解更复杂的关系。](img/312bc3880fede990d3283040f45715e1.png)

Sigmoid 激活函数。理解这个函数的具体数学并不是必要的。但从概念上讲，了解输入以非线性方式与输出相关联是很重要的。我们可以利用输入和输出之间的这种复杂关系，使我们的 AI 模型能够理解更复杂的关系。

这个函数以非线性方式将一些输入映射到输出。我们可以在我们的神经网络中通过这些非线性函数传递值。

![许多 AI 模型在线性层之间使用非线性激活函数，例如我们之前讨论过的 sigmoid 函数。](img/bf686f0cdc499ec5d6696b61673aabf0.png)

许多 AI 模型在线性层之间使用非线性激活函数，例如我们之前讨论过的 sigmoid 函数。

随着模型在整个训练过程中的学习，它将学会以使模型在底层建模任务上表现得更好的方式利用这些非线性函数。尽管我们仍在使用具有线性关系的模型，但这些线性关系是通过非线性函数传递的，这意味着模型可以学会使用这些非线性关系来模拟复杂事物。

好的。我们已经了解了 Python 的基础知识，我们对 PyTorch 及其工作原理有一些了解，并且我们对 AI 的基本理论有相当的了解。我认为我们终于准备好构建一个简单的 AI 模型了。

## 构建一个 AI 模型

首先，让我们选择一个玩具问题进行实验。我们将构建的 AI 的完整代码可以在[这里](https://github.com/DanielWarfield1/MLWritingAndResearch/blob/main/IntroAIMNIST.ipynb)找到。

### 我们将要解决的问题

我们将在 MNIST 上构建一个简单的模型。MNIST 是任何初出茅庐的数据科学家的“第一个老板”。基本上，MNIST 由数千个手绘数字的图像及其相应的标签组成。MNIST 模型的目标是预测任何给定图像对应的数字。

![MNIST 数据集中的手绘数字。[来源](https://keras.io/api/datasets/mnist/)](../Images/22bb40d5fc1eeb5e532dbb7236bcd999.png) MNIST 模型的目标是预测特定图像对应的数字。MNIST 数据集的版权由 Yann LeCun 和 Corinna Cortes 根据 Creative Commons Attribution-Share Alike 3.0 许可协议持有。来源。(../Images/22bb40d5fc1eeb5e532dbb7236bcd999.png)

MNIST 数据集中的手绘数字。[来源](https://keras.io/api/datasets/mnist/)[(https://en.wikipedia.org/wiki/MNIST_database)](https://en.wikipedia.org/wiki/MNIST_database)。MNIST 模型的目标是预测特定图像对应的数字。MNIST 数据集的版权由 Yann LeCun 和 Corinna Cortes 根据 [Creative Commons Attribution-Share Alike 3.0 许可协议](https://creativecommons.org/licenses/by-sa/3.0/)持有。来源。(../Images/22bb40d5fc1eeb5e532dbb7236bcd999.png)

PyTorch 是一个庞大的库，包含了很多内容。为了保持整洁，PyTorch 的人们决定创建一个名为 `torchvision` 的配套库，它包含了一些用于视觉建模的实用工具。我们将使用它来下载 MNIST 数据集。

```py
#Downloading the MNIST training and testing data. There's a lot of ways to
#get this data, this is just one example.
from torchvision import datasets
from torchvision.transforms import ToTensor

train_data = datasets.MNIST(
    root = 'data',
    train = True,
    transform = ToTensor(),
    download = True,
)
test_data = datasets.MNIST(
    root = 'data',
    train = False,
    transform = ToTensor()
)
```

MNIST 数据集被分为两个部分，即 `train` 和 `test` 部分。我们将在训练数据上训练我们的模型，然后我们将模型应用于测试数据，以了解我们的模型在处理之前从未见过的数据时的表现如何。

`train_data` 和 `test_data` 是一种特殊的数据类型，称为“数据集”。就我们的目的而言，我们可以把它们看作是一个张量。实际上，数据集只是围绕它们构建了一些提高生活质量的张量。我们可以进入我们的训练数据集，获取代表图像的张量，以及代表图像标签的张量，并打印出它们的形状，以了解我们正在处理的内容。

```py
#printing the shape of the data.

#60,000 exampls of 28x28 images.
print(train_data.data.shape)

#60,000 labels, each one corresponding to an image.
print(train_data.targets.shape)
```

![图片](img/bca5aae177db92099509774680d35548.png)

在这里，第一个张量代表训练集中所有的图像，第二个张量代表所有相应的标签。

我们没有涵盖 matplotlib，所以不必担心完全理解下面的代码块，但我们可以绘制一个单独的图像并打印出相应的标签。

```py
#rendering a particular example
import matplotlib.pyplot as plt
i = 3
print(train_data.targets[i])
plt.imshow(train_data.data[i], cmap='gray')
plt.show()
```

![图片](img/9d34128a3b183d391fd7b225a67621ef.png)

我们可以通过另一个例子来做这件事，比如设置 `i=10` 等...

![图片](img/da3e631082045cbb474a7ed98a55a9a3.png)

我想你已经明白了。训练集中有 60,000 张这样的图像和相应的标签，我们刚刚打印出了第 3 个位置和第 10 个位置的示例。我们将使用所有 60,000 个它们来训练我们的 AI 模型。

值得注意的是，我们实际上没有数字的图像，我们有一些张量，我们正在使用这些张量来构建数字的图像。在这里，我告诉 PyTorch 可以以超长的行打印出来，然后打印出代表图像的张量中的实际值。

```py
#printing the actual tensor for an image
import torch
torch.set_printoptions(linewidth=200)
i = 10
print(train_data.data[i])
```

![图片](img/80c61d8b37c9927f5f247e10bd27f82f.png)

我们将把这些数字输入到模型中，然后期望模型预测这个张量代表一个 3。

### 构建模型

而不是逐个元素地处理，让我们先整体看一下模型，然后再分解其各个元素。

```py
from torch import nn
import torch

class MNISTModel(nn.Module):
    def __init__(self):
        super(MNISTModel, self).__init__()
        self.fc1 = nn.Linear(784, 128)
        self.activation1 = nn.ReLU()
        self.fc2 = nn.Linear(128, 64)
        self.activation2 = nn.ReLU()
        self.fc3 = nn.Linear(64, 10)

    def forward(self, x):
        x = torch.flatten(x)
        x = self.fc1(x)
        x = self.activation1(x)
        x = self.fc2(x)
        x = self.activation2(x)
        x = self.fc3(x)
        return x
```

这与之前定义的模型非常相似，只是有一些细微的差别。

1.  模型的名称是 `MNISTModel`

1.  现在的模型不仅具有类似于 `nn.Linear` 的线性层，还在线性层之间有激活函数。这使得模型能够学习我们之前讨论的非线性关系。我们使用一种特定的激活函数，称为“修正线性单元”，简称 ReLU。如果你愿意，也可以使用 Sigmoid。

1.  注意到正向传播的第一步是将图像从二维表示扁平化为通过 `torch.flatten(x)` 的一维表示。这意味着第一层的输入不是一个 28x28 的矩阵，而是一个长度为 28x28 的向量，即 784。回想一下，MNIST 中的图像是 28x28 像素。

1.  最终的全连接层输出为 10，这意味着我们的模型将输出 10 个数字。这些数字将代表模型对每个数字（0-9）的置信度。

现在我们已经定义了一个模型，我们可以在 MNIST 数据集上对其进行训练。

### 训练模型

好的，让我们来看看训练代码。它包含一些我们需要讨论的新概念。

```py
1  import torch.nn.functional as F
2  import torch.optim as optim
3
4  #Defining important stuff
5  model = MNISTModel()
6  loss_fn = nn.CrossEntropyLoss()
7  optimizer = torch.optim.SGD(model.parameters(), lr=1e-4)
8
9  losses = []
10
11 for (x, y) in zip(train_data.data, train_data.targets):
12
13     #changing data type
14     x = x.type(torch.float32)
15
16     #asking the model to make a prediction
17     y_pred = model.forward(x)
18
19     #re-formatting the output to instead of 0-10 it's [1,0,0,0,0,0,0,0,0,0] - [0,0,0,0,0,0,0,0,0,1]
20     y = F.one_hot(y,10).type(torch.float32)
21
22     loss = loss_fn(y_pred, y)
23
24     # Backward pass (updating model based on gradients)
25     optimizer.zero_grad()
26     loss.backward()
27     optimizer.step()
28
29     #keeping track of loss
30     losses.append(float(loss))
```

首先，在第 1 行我们有一个新的导入，`import torch.nn.functional as F`。`functional`是一组方便的函数，通常在构建 AI 模型时很有用。我们将在代码的后面使用它。

在第 2 行，我们使用`import torch.optim as optim`从 torch 导入另一个子模块。我们在前面的章节中讨论了 AI 模型如何在训练过程中更新的理论。我们将使用`optim`来实现这一点。

我们在第 5 行定义了我们的模型，然后在第 6 行和第 7 行定义了训练过程中的两个关键元素。第 6 行定义的损失函数用于计算特定预测的错误程度。如果我们的模型说一张图片是 60%的 4，20%的 8，和 20%的 2，而实际上这张图片是 7，我们将得到一个非常高的损失值，因为模型预测得非常错误。如果模型有 90%的把握认为一张图片是 4，而实际上这张图片确实是 4，损失值将会很低。损失值用于告诉模型在训练过程中犯了多大的错误，并且可以随着时间的推移进行跟踪，以查看模型是否在改进。

在第 7 行，我们定义了优化器。优化器用于根据模型的错误程度（损失）来更新模型。有多个优化器可供选择，但最常见的是“随机梯度下降”（SGD）。如果你对这个概念感兴趣，我有一篇文章深入探讨了这一点：

> [**梯度是什么，为什么它们会爆炸？**](https://towardsdatascience.com/what-are-gradients-and-why-do-they-explode-add23264d24b)

第 7 行的优化器用于在整个训练过程中更新模型，这就是为什么存在`model.parameters()`这个表达式。优化器将通过训练更新这些参数。输入`lr`用于定义每个训练示例将如何改变模型的参数；这通常是一个非常小的数字；在这个例子中是 0.0001。

当我们向模型展示数据示例并基于这些示例更新模型时，我们应该期待模型随着时间的推移变得越来越准确。为了确保这一点，我们将跟踪每个训练示例的损失。我们在第 9 行定义了一个占位符来记录这一点。

第 10 行指定了我们所说的训练循环。我们将遍历训练集中的每一个示例，并使用它们来更新我们的模型。为了训练模型，我们需要每个图像及其对应的标签，因此我们需要同时遍历图像和标签。如果你有两个相同大小的列表，你可以使用`zip`同时遍历它们。这允许我们获取索引 0 处的图像和标签，索引 1 处的图像和标签，索引 2 处的图像和标签等。在这里，我们将图像保存为`x`，标签为`y`。

第 15 行是一个微妙的细节。PyTorch 有很多不同的数字数据类型，但两个数字之间的数学运算要求这两个数字的数据类型必须相同。我们定义的模型默认具有`torch.float32`类型的模型权重，因此我们需要将我们的输入（图像`x`）也转换为`torch.float32`。

第 17 行将图像通过我们的模型传递，并生成一个预测结果，我们将其保存为`y_pred`。`y_pred`是一个包含 10 个值的张量，它代表了模型对每个数字的预测。当给定一个图像时，模型可能会 70%确信那个数字是零，5%确信它是一，5%确信它是二，等等。这就是为什么有 10 个输出（一个对应于数字 0-9）。所有这 10 个值都在一个单独的张量中，我们将其保存为`y_pred`。

第 20 行通过一个称为 one-hot 编码的过程重新格式化我们的标签。正如之前讨论的，模型输出一个包含 10 个概率的列表。为了判断我们的模型有多错误，我们需要将期望的输出表示为一个包含 10 个概率的列表，以便我们可以将其与模型的输出进行比较。所以，无论我们的图像被标记为什么（例如，一个三），我们都需要将那个标签转换为一个概率列表（0%对应零，0%对应一，0%对应二，100%对应三，0%对应四等）。最终，我们将模型的输出概率与 one-hot 编码的概率进行比较，以判断模型的错误程度。

第 22 行计算损失。我们知道模型预测了什么（`y_pred`），也知道模型应该预测什么（`y`，它是一个包含一个 100%值和其余为 0%的 one-hot 编码概率列表）。我们可以将模型预测的和应该预测的输入传递给我们的损失函数，它将给出一个单一的数字。如果模型做得好，这个数字会很小，如果模型做得不好，这个数字会很大。

第 25、26 和 27 行是模型实际训练发生的地方。幕后发生了很多事情，但为了我们的目的，我们可以保持一个高层次的理解。第 25 行本质上是对模型进行“重置”，使其准备好根据新的示例进行学习。在第一个训练示例中这并不重要，但在第二个、第三个以及随后的示例中则非常重要。然后，第 26 行告诉 PyTorch“找出哪些参数需要更大，哪些参数需要更小”。第 27 行接着告诉 PyTorch“既然我们知道哪些参数需要更大或更小以获得更好的输出，就使用优化器进行相应的调整”。优化器控制这些变化的大小。回想一下，在人工智能领域，我们通常会在许多不同的示例上进行大量的微小更新。

最后，在第 30 行，我们将最新的损失值添加到列表的末尾。在我们对 60,000 个训练示例进行训练的过程中，我们将得到 60,000 个损失值，我们预计随着模型的训练，这些损失值通常会逐渐减小。

实际上我们可以检查这一点。我们可以使用 matplotlib 来绘制`losses`的值。当然，我们没有涵盖 matplotlib，所以如果你不完全理解这段代码，请不要担心。

```py
import matplotlib.pyplot as plt
import numpy as np

#if we just plot the loss of individual samples we'll get a very sporadic line.
#This smooths out the trend of our data.
def moving_avg(x, n):
    cumsum = np.cumsum(np.insert(x, 0, 0)) 
    return (cumsum[n:] - cumsum[:-n]) / float(n)

#Plotting a smoothed version of loss over successive training examples.
plt.plot(moving_avg(losses, 1000))
plt.xlabel('training iteration')
plt.ylabel('loss')
plt.show()
```

![图片](img/9918fae4cbf4df36fb0a18eec00b6048.png)

从连续训练示例的损失图中可以看出，损失在开始时迅速降低，然后在连续的训练示例中逐渐降低。这是训练中一个非常常见的趋势，表明模型正在快速学习数据中的明显趋势，然后在连续的训练步骤中逐渐学习图像的更微妙特征。

就这样，我们已经构建并训练了一个模型。现在我们只需要通过测试来确保它能够正常工作。

## 测试

如果你还记得，在文章的早期，MNIST 分为两部分；“训练数据”和“测试数据”。说我们的模型通过查看训练数据变得更好是可以的，但我们如何知道它不是通过学习训练数据集中的某些怪癖来做到的？我们如何确保它不是通过记忆训练集中的某些示例而不是真正学习解决问题来做到的？

测试集有时被称为“保留”集，因为我们已经从模型中保留了这些数据。模型从未见过测试集。如果我们在我们测试集上运行我们的模型，比较模型预测与实际标签，并决定模型做得很好，那么这可能意味着我们的模型在它被训练的任务上做得很好。

以下代码正是这样做的。它将我们的模型应用于所有测试示例，比较预测值与实际值，并计算模型的准确率百分比。

```py
num_true = 0
test_quant = 0

for (x_test, y_test) in zip(test_data.data, test_data.targets):
    #running test example through model
    y_pred_test = model(x_test.type(torch.float32))

    #getting predicted value (highest value)
    y_pred_test = torch.argmax(y_pred_test)

    #checking to see if the right value was predicted
    if bool(y_pred_test == y_test):
        num_true += 1
    test_quant += 1

print(f'Accuracy %:')
print((num_true/test_quant)*100)
```

![图片](img/e7403210727ea788adafd75c78619c23.png)

我们的模型正确预测了 96%的测试数据。这并不算差！

## 结论

在这篇文章中，我们从对代码一无所知到构建 AI 模型。首先，我们设置了 Google Colab，以便我们可以运行 Python 代码，然后我们学习和实践了一些 Python 概念。然后，我们讨论了 AI 的一些基本思想，比如 AI 模型是如何训练的以及它们是如何做出预测的。最后，我们亲自实现了、训练和测试了一个 AI 模型。

我很期待你开始你的 AI 之旅！这是一项既直观又令人着迷的技术，在职业发展和积极的世界影响方面都拥有巨大的机遇。如果你想了解更多关于 AI 的信息，我认为下一步学习卷积网络是个不错的选择，你可以在这里找到链接：

> [**卷积网络 – 直观且详尽解释**](https://towardsdatascience.com/convolutional-networks-intuitively-and-exhaustively-explained-ab08f6353f96)

## 加入直观且详尽解释

在 IAEE，你可以找到：

+   长篇内容，就像你刚刚读到的这篇文章

+   基于我作为数据科学家、工程总监和创业者的经验，这些思考片段

+   一个专注于学习 AI 的 discord 社区

+   定期讲座和办公时间

![加入 IAEE](img/8be07885041cdc8acffdb7601a9435a8.png)

[加入 IAEE](https://iaee.substack.com/)
