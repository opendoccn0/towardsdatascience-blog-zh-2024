# 介绍 Python 类和数据类

> 原文：[`towardsdatascience.com/introducing-python-classes-and-dataclasses-54fbc82ef2cb`](https://towardsdatascience.com/introducing-python-classes-and-dataclasses-54fbc82ef2cb)

### 快速成功数据科学

![(mche-lee-PC91Jm1DlWA-unsplash)](img/9235bed3f6a823ed29bdcb9655b87bd0.png)

(mche-lee-PC91Jm1DlWA-unsplash)

如果你打算用 Python 进行任何严肃的编程，你需要了解 *面向对象编程* 以及 *类* 和 *数据类* 的概念。在这篇 *快速成功数据科学* 文章中，你将快速而轻松地了解这三者，包括它们的作用、如何使用它们以及为什么需要它们。

* * *

## 类和面向对象编程简介

*面向对象编程（OOP）* 是一种语言模型，它可以减少代码重复，并使代码更容易更新、维护和重用。因此，现在大多数商业软件都是使用 OOP 构建的。

与以 *动作* 和 *逻辑* 为基础的 *过程式编程* 相比，OOP 是以数据结构为基础的，称为 *对象*，这些对象由数据以及作用于数据的函数（称为 *方法*）组成。对象是由 *类* 构建的，类就像是对象的蓝图。

类是一种 *数据类型*，当你创建该数据类型的对象时，它也被称为该类的 *实例*。设置实例的初始值和行为的过程称为 *实例化*。

作为类的实例，对象允许你创建具有 *相同结构* 但可能具有不同数据的 *多个副本*。例如，如果你正在构建太空战斗游戏，你可以方便地将特定飞船的属性（如大小、速度和武装）与控制其飞行和武器操作的方法捆绑在一起。然后，当你创建该类型的新飞船时，你只需要担心给它一个独特的名字。

由于 Python 是一种面向对象编程语言，你已经在使用其他人定义的对象和方法。但与 Java 等语言不同，Python 不强迫你为程序使用 OOP。它提供了使用其他方法（如过程式或函数式编程）来封装和分离抽象层的方式。

有这样的选择很重要。如果你在小型程序中实现 OOP，其中大部分都会感觉过度设计。用计算机科学家 Joe Armstrong 的话来说，"面向对象语言的问题在于它们携带了所有这些隐含的环境。你想要一个香蕉，但得到的是拿着香蕉的大猩猩和整个该死的丛林！"

如果你是一名科学家或工程师，你可以在不使用面向对象编程的情况下完成很多事情，但这并不意味着你应该忽视它。面向对象编程使得同时模拟许多对象变得容易，例如一群鸟、一个发电厂网络或一个星系群。当需要长时间在计算机内存中持久化的对象，如 GUI 按钮或窗口，时，它也非常重要。

由于演示面向对象编程比谈论它更容易，让我们看看一个例子，使用类似龙与地下城类型的棋盘游戏，玩家可以是不同的角色，如矮人、精灵和法师。这些游戏使用*角色卡片*来列出每个角色类型的重要信息。如果你让你的棋子代表矮人，它就会继承卡片上的特征。

![来自角色扮演棋盘游戏的一个矮人角色卡片（来自 Impractical Python Projects）](img/b89bce59619dac03282d2102c4577ca7.png)

来自角色扮演棋盘游戏的一个矮人角色卡片（来自[Impractical Python Projects](https://a.co/d/h8xKEbg))

### 矮人和精灵类

以下代码复现了棋盘游戏风格的玩法，让你可以为矮人和精灵创建虚拟卡片，给你的角色命名，并让他们战斗。战斗的结果将影响其中一个角色的身体点数，这代表着角色的健康。请注意，面向对象编程（OOP）如何让你轻松地创建许多相同对象——在这个例子中，矮人或精灵——通过从预定义的模板“类”中“打印”它们出来。

```py
import random

class Dwarf(object):
    def __init__(self, name):
        self.name = name
        self.attack = 3
        self.defend = 4
        self.move = 2
        self.body = 5
   
    def talk(self):
        print("I'm a blade-man, I'll cut ya!!!")
```

这里是下面将要讨论的关键组件的相同代码注释：

![`Dwarf` 类的注释代码（作者提供）](img/43d0a029f0793c7b653c5bb0a0c4c43c.png)

`Dwarf` 类的注释代码（作者提供）

我们首先导入 `random` 来模拟掷骰子；这就是你的角色如何战斗的方式。然后我们定义了一个 `Dwarf` 角色类，类名首字母大写，并传递了一个 `object` 参数。这个 `object` 参数代表了 Python 中所有类型的*基类*。

> **提示**：因为 `object` 是*默认*参数，所以定义类时不需要明确声明。我这里使用它是为了清晰起见。

如前所述，类是创建*特定类型*对象的模板。例如，当你用 Python 创建列表或字典时，你就是在从类创建它们。

`Dwarf` 类的定义就像前面图中的卡片；它是矮人的“遗传”蓝图。它将分配属性，如力量和活力，以及方法，如角色的移动或说话方式。属性是与对象关联的变量，方法是也是函数的属性，当它们运行时，会传递一个对其实例的引用。

在`class`定义之后，我们定义了一个*构造函数*方法，也称为*初始化*方法。它设置了对象的初始属性值。`__init__()`方法是一个特殊的内置方法，Python 在创建新对象时自动调用它。在这种情况下，我们传递了两个参数：`self`和对象的`name`。

> `__init__()`方法是一个*双下划线*方法，这意味着它的名字前面和后面都有双下划线。也称为*魔法*或*特殊*方法，它们允许你创建表现得像原生 Python 数据结构（如列表、元组和集合）的类。

`self`参数是对正在创建的类的实例的引用，或者是对方法被调用的实例的引用，技术上称为*上下文实例*。你可以把它看作是实际给对象命名的占位符。

如果你创建一个新的矮人并命名为“Steve”，`self`在幕后就会变成 Steve。例如，`self.attack`就会变成“Steve 的攻击”。如果你创建另一个名为“Flint”的矮人，那个对象的`self`将变成“Flint”。这样，Steve 的健康属性的范围就与 Flint 的保持分离。

接下来，我们在构造函数定义下方列出了一些矮人的属性。我们添加了一个名称，这样你就可以区分不同的矮人，以及关键的战斗特征值。注意这个列表与角色卡相似。

> **提示**：虽然可以使用方法在以后分配新的属性，但最好在`__init__`方法中初始化它们。这样，所有可用的属性都方便地列在一个易于找到的位置。

接下来，我们定义了一个`talk()`方法，并将其传递给`self`。通过传递`self`，你将方法链接到对象。在更复杂的游戏中，方法可能包括移动和解除陷阱等行为。

在完成类定义后，我们将使用下面的代码创建`Dwarf`类的实例，并将其分配给局部变量`lenn`，即矮人的名字。我们将打印名称和攻击属性以证明我们可以访问它们，并通过调用`talk()`方法结束。注意属性和方法是如何使用点符号语法调用的（如`lenn.attack`和`lenn.talk()`）：

```py
lenn = Dwarf("Lenn")
print(f"Dwarf name = {lenn.name}")
print(f"Lenn's attack strength = {lenn.attack}")
lenn.talk()
```

```py
Dwarf name = Lenn
Lenn's attack strength = 3
I'm a blade-man, I'll cut ya!!!
```

现在，我们将使用相同的过程创建一个*精灵*角色，并让它与矮人战斗。精灵的身体属性将更新以反映战斗的结果。

```py
class Elf(object):
    pointed_ears = True

    def __init__(self, name):
        self.name = name
        self.attack = 4
        self.defend = 4
        self.move = 4
        self.body = 4

esseden = Elf("Esseden")
print(f"Elf name = {esseden.name}")
print(f"Esseden body value = {esseden.body}")
```

```py
Elf name = Esseden
Esseden body value = 4
```

首先，我们定义了一个`Elf`类，并将其传递给`object`，就像我们之前对`Dwarf`类所做的那样。接下来，为了教学目的，我们做了些不同的事情。我们在定义类之后和定义初始化方法之前立即添加了一个属性，`pointed_ears`。

类也是对象，因此它们可以有自己的属性。*类属性*对所有由该类创建的对象都是通用的，并且表现得有点像全局变量。

在这种情况下，你构建的所有精灵都将有尖耳朵。通过将其放置在类级别，你不需要在对象级别包含它。同样，你可以定义*类方法*，这些方法作用于所有对象。例如，所有海盗角色在说话前可能会说“Arrgh!”。

接下来，我们定义了初始化方法并分配了一些属性。我们使它们与矮人的属性略有不同，并且平衡得很好，就像精灵一样。然后我们实例化了一个名为 Esseden 的精灵，并使用`print()`访问他的名字和身体属性。

接下来，我们将让两个角色通过掷一个虚拟骰子来互动，这个骰子的最大值等于角色的攻击或防御值。我们将使用随机模块在 1 到 Lenn 的攻击属性加 1 的范围内选择一个掷骰子值，然后重复此过程以获取 Esseden 的防御值。

我们将通过从 Lenn 的掷骰子值中减去 Esseden 的掷骰子值来计算对 Esseden 的伤害，如果伤害是一个*正数*，则从 Esseden 的身体属性中*减去*它。我们将使用`print()`来确认精灵当前的健康状况。

```py
lenn_attack_roll = random.randrange(1, lenn.attack + 1)
print(f"Lenn attack roll = {lenn_attack_roll}")

esseden_defend_roll = random.randrange(1, esseden.defend + 1)
print(f"Esseden defend roll = {esseden_defend_roll}")

damage = lenn_attack_roll - esseden_defend_roll
if damage > 0:
    esseden.body -= damage

print(f"Esseden current body value = {esseden.body}")
```

```py
Lenn attack roll = 3
Esseden defend roll = 1
Esseden body value = 2
```

这里的掷骰子结果是随机的，所以你可能会得到不同的结果。

如你所想，使用过程式编程构建许多类似的角色并跟踪它们不断变化的属性可能会很快变得复杂。面向对象编程（OOP）为你的程序提供了一个模块化结构，使得通过封装隐藏复杂性和作用域的所有权变得容易，允许以小块的方式解决问题，并产生可修改和在其他地方使用的共享模板。

### 添加具有继承的类

*继承*是面向对象编程中的一个关键概念，它允许你基于现有的*父类*或*祖先类*定义一个新的*子类*。（技术上，原始类被称为*基类*或*超类*。新类被称为*派生类*或*子类*）。

新的子类继承了现有超类（父类）的所有属性和方法。这使得通过添加针对子类特定的新属性和方法来复制和扩展现有基类变得容易。

让我们创建一个新的名为`Elden`的精灵类，它继承并修改了当前的`Elf`类。我们假设 Elden 是“高精灵”，他们是弓箭手，并带有箭袋。否则，它们与普通精灵具有相同的属性。

```py
class Elden(Elf):
    def __init__(self, name):
        Elf.__init__(Elf, name)
        self.arrows = 24

    def fire_arrow(self):
        if self.arrows > 0:
            self.arrows -= 1
            print(f"nPphssssstttttt!")
            print(f"{self.name} arrows remaining = {self.arrows}")
        else:
            print("nArrows depleted")
```

要创建一个子类，我们将父类或超类的名称传递给类声明，在这个例子中是`Elf`。记住，当你第一次定义`Elf`时，你传递了`object`。这意味着`Elf`类是从`object`类继承的，`object`类是所有 Python 对象的根。`object`类提供了所有派生类可能需要的默认方法实现。通过传递`Elf`而不是`object`，你得到了`object`下的属性和方法，以及你添加到`Elf`类中的新方法。

接下来，我们为 `Elden` 类定义了 `__init__()` 初始化方法，它和 `Elf` 类一样，有一个 `self` 和 `name` 参数。紧接着它，我们调用了 `Elf` 类的初始化方法，并传递了 `Elf` 而不是 `self`，以及一个 `name` 参数。传递 `Elf` 类让你可以访问 `Elf.__init__()` 方法中的所有属性，例如 `attack`、`defend` 和 `body` 属性，因此你不需要重复任何代码。

如果你没有为子类定义 `__init__()` 方法，它将使用父类的 `__init__()` 方法。如果你想 *重写* 父类中的一些属性值或添加新属性，你需要为子类包含一个 `__init__()` 方法，就像我们在本例中所做的那样。

我们原来的 `Elf` 类不允许使用箭头，因此我们添加了一个新的 `self.arrows` 属性。我们将箭头的补数设置为 24。Elden 精灵需要一种发射箭头的方法，因此我们定义了一个名为 `fire_arrow()` 的新方法。如果我们正在编写一个完整的游戏，这将包括诸如掷额外的攻击骰子或能够远程攻击等优势。

现在，让我们实例化一个名为 Legolas 的 Elden，访问他们的名字，并射出一支箭。

```py
legolas = Elden("Legolas")
print(f"Elden name = {legolas.name} ")

legolas.fire_arrow()
```

```py
Elden name = Legolas 

Pphssssstttttt!
Legolas arrows remaining = 23
```

通过使用继承，我们通过“借用”现有的 `Elf` 类来减少了为新的 `Elden` 类编写所需代码的数量。而且还有更好的。在下一节中，我们将探讨另一种减少定义类所需代码量的方法。

### 使用 `super()` 函数进行继承

`super()` 内置函数在调用基类方法时消除了对基类名称的显式调用需求。它适用于单继承和多继承。

例如，在 `Elden` 类定义中，你在 `Elden` 类的 `__init__()` 方法中调用了 `Elf` 类的 `__init__()` 方法，如下所示：

```py
class Elden(Elf):
    def __init__(self, name):
        Elf.__init__(Elf, name)
```

这使得 `Elden` 类可以继承自 `Elf` 类。或者，你也可以使用 `super()` 函数，它返回一个 *代理对象*，允许访问基类的方法：

```py
class Elden(Elf):
    def __init__(self, name):
        super().__init__(name)
```

在这种情况下，`super()` 消除了对 `Elf` 类的显式调用需求。在单继承中使用时，`super()` 只是一种更花哨的方式来引用基类型。它使代码更易于维护。

例如，如果你在所有地方都使用 `super()`，并且想要更改基类的名称（例如从 `Elf` 更改为 `CommonElf`），你只需要在定义基类时更改一次名称。

`super()`的另一个用途是访问在新的类中已被*重写*的继承方法。假设我们创建了一个新的`HighElf`类，其中精灵角色使用继承的`Elden`类的`fire_arrow()`方法一次发射*两个*箭矢，而不是一个。我们已经重写了该方法，但如果遇到需要发射*单个*箭矢的情况，我们可以通过使用`super().fire_arrow()`来调用基类的该方法。这引用了原始方法，该方法一次发射一个箭矢。

`super()`的使用有些有争议。一方面，它使代码更易于维护。另一方面，它使代码不那么明确，这违反了 Python 的 Zen 原则“明确优于隐晦”。

* * *

## 数据类

Python 3.7 中引入的内置`__dataclass__`模块提供了一种方便的方法，通过使类更简洁来减少代码冗余。尽管主要设计用于存储数据的类，但数据类就像常规类一样工作，并且可以包含与数据交互的方法。一些用例包括银行账户类、科学文章的内容和员工信息。

数据类已经实现了基本的“样板”功能。你可以直接实例化、打印和比较数据类实例。你在类中做的许多常见事情都可以简化为几个基本指令。

数据类是通过一个名为*装饰器*的有用且强大的 Python 工具实现的。装饰器是一个设计用来围绕（封装）另一个函数或类以改变或增强被封装对象行为的函数。它允许你修改行为而不永久更改对象。

装饰器还允许你在对多个函数运行相同的过程时避免代码重复，例如检查内存使用、添加日志或测试性能。

### 装饰器基础

要了解装饰器是如何工作的，让我们定义一个函数，该函数用于平方一个数字。然后，我们将定义一个装饰器函数，该函数用于平方结果。在文本编辑器中输入以下内容：

```py
def square_it(x):
    return x**2

def square_it_again(func):
    def wrapper(*args, **kwargs):
        result = (func(*args, **kwargs))**2 
        return result
    return wrapper 
```

第一个函数`square_it()`接受一个数字，用 x 表示，并返回其平方。第二个函数`square_it_again()`将作为第一个函数的装饰器，并且稍微复杂一些。

装饰器函数有一个`func`参数，代表一个函数。因为函数是对象，你可以将一个函数作为参数传递给另一个函数，甚至可以在函数内部定义一个函数。当我们*调用*这个装饰器函数时，我们将`square_it()`函数作为参数传递给它。

接下来，我们定义了一个内部函数，我们称之为`wrapper()`。因为`square_it()`接受一个参数，我们需要设置内部函数以使用特殊的位置参数和关键字参数`*args`和`**kwargs`来处理参数。

> `*args`和`**kwargs`语法提供了在 Python 函数中处理*可变*数量的参数的灵活性，包括*位置*和*关键字*参数。函数定义中的`*args`语法允许函数接受任意数量的位置参数。`**kwargs`语法允许函数接受任意数量的关键字参数。结合`*args`和`**kwargs`允许函数接受位置和关键字参数的任意组合。

在`wrapper()`函数内部，我们调用了传递给装饰器的函数（`func`），对其输出进行平方，将结果数字赋值给`result`变量，并返回`result`。最后，我们返回了`wrapper()`函数。

要使用`square_it_again()`装饰器，调用它，传递你想要装饰的函数（`square_it()`），并将结果赋值给一个变量（`square`），它也代表一个函数：

```py
square = square_it_again(square_it)
print(type(square))
```

```py
<class 'function'>
```

你现在可以调用这个新函数并传递适当的参数：

```py
print(square(3))
```

```py
81
```

在这个例子中，我们*手动*调用了装饰器函数。这展示了装饰器是如何工作的，但它有点冗长和复杂。在下一节中，我们将探讨使用装饰器的更方便的方法。

### 装饰器语法糖

在计算机科学中，*语法糖*是清晰、简洁的语法，它简化了语言，使其对人类使用更加“甜蜜”。装饰器的语法糖是@符号，它必须紧跟在装饰器函数名之后。下一行必须是包装函数或类的定义语句，如下所示：

```py
@decorator_func_name 
def new_func(): 
    do something
```

在这种情况下，`decorator_func_name`代表装饰器函数，`new_func()`是被包装的函数。可以将类定义替换为`def`语句。

要了解它是如何工作的，让我们从开始重新创建我们的数字平方示例。我们将省略分配`square`变量的步骤，因为我们不再需要它了：

```py
def square_it_again(func):
    def wrapper(*args, **kwargs):
        result = (func(*args, **kwargs))**2 
        return result
    return wrapper       

@square_it_again
def square_it(x):
    return x**2

print(square_it(3))
```

```py
81
```

在再次定义我们的`square_it_again()`函数后，我们添加了装饰器并定义了`square_it()`函数。之后，我们以与装饰器不存在时相同的方式调用了`square_it()`函数。

> 注意：当使用@符号时，使用装饰器函数名***不带括号***。

如果装饰器让你有点头疼，别担心。如果你能输入`@ dataclass`，你就可以使用数据类。这个装饰器修改了普通的 Python 类，这样你就可以使用更短、更甜的语法来定义它们。

* * *

## 展示数据类

要看到数据类的优势，让我们定义一个*普通*类，然后使用数据类重复这个练习。我们的目标将是创建通用的船对象，我们可以在模拟网格上跟踪它们。对于每艘船，我们需要提供一个名称、一个分类（如“护卫舰”）、注册国和位置。

![巴西坦达雷级护卫舰（来自 Python Tools for Scientists）](img/789ab6a7a47e59abd6dc9cafb8fc83ea.png)

巴西坦达雷级护卫舰（来自 [Python Tools for Scientists](https://nostarch.com/python-tools-scientists)）

### 将 `Ship` 定义为常规类

要定义一个名为 `Ship` 的常规类，在文本编辑器中输入以下内容，然后将其保存为 `_ship*tracker.py*`：

```py
class Ship:
    def __init__(self, name, classification, registry, location):
        self.name = name
        self.classification = classification
        self.registry = registry
        self.location = location
        self.obj_type = 'ship'
        self.obj_color = 'black'
```

初始化方法包含多个参数，例如 `name` 和 `registry`。在根据此类实例化对象时，这些参数需要作为参数传递。

注意我们被迫通过重复每个参数名称（如 `classification`）三次来重复代码：一次作为参数，两次在分配实例属性时。你需要传递给方法的数据越多，这种冗余就越大。

![类定义期间代码重复的示例（作者提供）](img/01d16a2c9950a590db02b1570c6e5483.png)

类定义期间代码重复的示例（作者提供）

除了传递给初始化方法的参数外，`Ship` 类还包括两个代表对象 *类型* 和 *颜色* 的“固定”属性。这些属性使用等号分配，就像常规类一样。因为这些属性对于给定对象始终相同，所以没有必要将它们作为参数传递。现在，让我们实例化一个新的船只对象。输入以下内容，保存文件，然后运行它：

```py
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
print(garcia)
```

这创建了一艘名为 `garcia` 的美国护卫舰，位于网格位置 `(20, 15)`。但是当你打印对象时，输出并不太有帮助：

```py
<__main__.Ship object at 0x0000021F5FF501F0>
```

这里的问题是，在对象上打印信息需要你定义额外的 *dunder 方法*，如 `__str__` 和 `__repr__`，这些方法返回对象的字符串表示形式，用于信息和调试目的。

另一种有用的方法是 `__eq__`，它允许你比较一个类的实例。Python 中的特殊方法列表很长，但以下表格中列出了几个基本示例：

![基本特殊方法（来自 Python Tools for Scientists）](img/8602045c8c6bfe1e961bfed731b3e4f1.png)

基本特殊方法（来自 Python Tools for Scientists）

为你编写的每个类定义这些方法可能会成为一种负担，这就是数据类发挥作用的地方。数据类自动处理属性和 dunder 方法周围的冗余问题。

### 将 `Ship` 定义为数据类

现在，让我们再次定义 `Ship` 类作为数据类。在一个名为 `_ship_tracker*dc.py*` 的新文件中执行此操作（表示“ship tracker dataclass”）：

```py
from math import dist
from dataclasses import dataclass

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'
```

我们首先导入了 `math` 和 `dataclass` 模块。我们将使用 `math` 中的 `dist` 方法来计算船只之间的距离，并使用 `dataclass` 装饰我们的 `Ship` 类。（要使用 `dist`，你需要 Python 3.8 或更高版本）。

接下来，我们在 `dataclass` 前面加上 @ 符号，使其成为一个装饰器，并在下一行开始定义 `Ship` 类。

通常，下一步是定义带有`self`和其他参数的`__init__()`方法，但数据类不需要这个。初始化是在幕后处理的，消除了需要此代码的需求。但是，您仍然需要列出属性，但与之前相比，冗余要少得多。

对于必须作为参数传递的每个属性，我们输入属性名称，后跟一个冒号，后跟一个*类型提示*。类型提示，或类型*注解*，告诉阅读您代码的人期望的数据类型。静态分析工具也可以使用类型提示来检查您的代码中的错误。

带有类型提示的类变量称为*字段*。`@dataclass`装饰器检查类以查找字段。如果没有类型提示，该属性不会成为数据类中的字段。在这个例子中，`Ship`类中的所有字段都使用字符串数据类型（`str`），除了位置，它使用元组（用于一对 x 和 y 坐标）。

> **提示**：您可以使用默认值与类型注解一起使用。例如，位置：`tuple = (0, 0)`，如果创建对象时没有指定，则将新`Ship`对象放置在坐标`x = 0, y = 0`处。然而，当您使用默认参数时，**所有后续参数都必须有默认值**。

因为在创建新对象时我们不需要将`obj_type`和`obj_color`属性作为参数传递，所以我们使用等号而不是冒号来定义它们，并且没有使用*任何*类型提示。按照我们在常规类中赋值的方式，每个`Ship`对象默认都会被指定为“船”，并且具有用于绘图的统一颜色属性。

数据类可以有方法，就像常规类一样。接下来，我们将定义一个计算两个船之间欧几里得距离的方法。注意，下面的`def`语句相对于类定义缩进了*四个空格*：

```py
def distance_to(self, other):
    distance = round(dist(self.location, other.location), 2)
    return str(distance) + ' ' + 'km'
```

`distance_to()`方法接受当前船对象和另一个船对象作为参数。然后它使用内置的`dist`方法来获取它们之间的距离。此方法返回两点（x 和 y）之间的欧几里得距离，其中 x 和 y 是该点的坐标。距离以*字符串*形式返回，因此我们可以包含对公里的引用。

现在，在全局范围内，没有缩进，创建三个船对象，传递以下信息：

```py
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))
```

如果您在一个 IDE 中工作，例如*[Spyder](https://www.spyder-ide.org/)*，当您开始输入`Ship()`类参数时，应该会出现一个窗口，提示您正确的输入。

![示例：Spyder 文本编辑器输入弹出窗口（作者提供）](img/902d8e359d896e7fc906094e0d8bc6d6.png)

示例：Spyder 文本编辑器输入弹出窗口（作者提供）

因为您创建的类在 Python 中是合法的数据类型，它们的行为就像*内置*数据类型。因此，像 Spyder 这样的 IDE 将使用类型提示来指导您创建船对象。

值得注意的是，你不需要为参数使用正确的数据类型。因为 Python 是一种*动态类型语言*（这意味着变量的类型是在运行时*推断*的，而不是在编译时，基于分配的值），你可以将整数作为分类参数分配，程序仍然可以运行。

> **提示：** 尽管 Python 解释器忽略了类型提示，但你仍然可以使用第三方静态类型检查工具，如*[Mypy](https://mypy.readthedocs.io/)*，来分析你的代码并在程序运行前检查错误。

`@dataclass`装饰器是一个代码生成器，它会在幕后自动添加方法。这包括`__repr__`方法。这意味着现在当你调用`print(garcia)`时，你会得到有用的信息：

```py
print(garcia)
```

```py
Ship(name='Garcia', classification='frigate', registry='USA', location=(20, 15))
```

现在，让我们检查数据是否已经存在并且方法是否正常工作。添加以下行并重新运行脚本：

```py
ships = [garcia, ticonderoga, kobayashi]

for ship in ships:
    print(f"The {ship.classification} {ship.name} is visible.")
    print(f"{ship.name} is a {ship.registry} {ship.obj_type}.")
    print(f"The {ship.name} is currently at grid position {ship.location}n")
    print(f"Garcia is {garcia.distance_to(kobayashi)} from the Kobayashi")
```

```py
The frigate Garcia is visible.
Garcia is a USA ship.
The Garcia is currently at grid position (20, 15)

The destroyer Ticonderoga is visible.
Ticonderoga is a USA ship.
The Ticonderoga is currently at grid position (5, 10)

The maru Kobayashi is visible.
Kobayashi is a Federation ship.
The Kobayashi is currently at grid position (10, 22)

Garcia is 12.21 km from the Kobayash'
```

通过将船对象放入一个*列表*中，我们能够遍历列表，使用点符号访问属性，并打印结果。

`Ship`数据类允许你实例化一个船对象，并在类型注解字段中存储诸如船名和位置之类的数据。通过减少冗余并自动生成所需的类方法，如`__init__()`和`__repr__()`，`@dataclass`装饰器让你能够生成更易于阅读和编写的代码。

> **注意：** `@classmethod`和`@staticmethod`装饰器允许你在类命名空间内定义不与该类的特定实例相关联的方法。这两个装饰器都不常用，通常可以用常规函数替换。然而，你应该意识到它们的存在，因为它们经常在面向对象编程教程中提到，并且在某些情况下可能很有用。

### 使用船数据类进行绘图

为了更好地了解你如何使用面向对象编程（OOP），让我们进一步推进这个项目，并在网格上绘制我们的船对象。为了绘制船只，我们将使用 Matplotlib 绘图库（你可以在[这里](https://matplotlib.org/stable/users/installing/index.html)找到安装说明）。

在文本编辑器中，将你的`_ship_tracker*dc.py*`文件保存或复制到一个名为`_ship*display.py*`的新文件中，并按照以下方式编辑它：

```py
from math import dist
from dataclasses import dataclass
import matplotlib.pyplot as plt

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'

    def distance_to(self, other):
        distance = round(dist(self.location, other.location), 2)
        return str(distance) + ' ' + 'km'

garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))

VISIBLE_SHIPS = [garcia, ticonderoga, kobayashi]

def plot_ship_dist(ship1, ship2):
    sep = ship1.distance_to(ship2) 
    for ship in VISIBLE_SHIPS:
        plt.scatter(x=ship.location[0], 
                    y=ship.location[1],
                    marker='d',
                    color=ship.obj_color)
        plt.text(ship.location[0], ship.location[1], ship.name)
    plt.plot([ship1.location[0], ship2.location[0]],
             [ship1.location[1], ship2.location[1]],
             color='gray', 
             linestyle="--")
    plt.text((ship2.location[0]), 
             (ship2.location[1] - 2), 
              sep, 
              c='gray')
    plt.xlim(0, 30)
    plt.ylim([0, 30])
    plt.show()

plot_ship_dist(kobayashi, garcia)
```

我们首先添加了一行来导入 Matplotlib。在实例化三个船对象后，我们替换了从`VISIBLE_SHIPS`开始的剩余代码。这一行分配了一个包含三个船对象的列表，这些对象代表了你在模拟网格上可以看到的船只。我们将其视为一个常量，因此使用了全部大写格式。

接下来，我们定义了一个用于计算两艘船（`ship1` 和 `ship2`）之间的距离以及绘制所有可见船的函数。我们在两艘船上调用 `Ship` 类的 `distance_to()` 方法，将结果赋值给一个名为 `sep`（表示分离）的变量，然后遍历 `VISIBLE_LIST`，在散点图中绘制每艘船。为此，Matplotlib 需要船的 x 和 y 位置、一个标记样式（'d' 代表菱形形状）和一个颜色（`ship.obj_color` 属性）。

接下来，我们使用 Matplotlib 的 `plt.plot()` 方法在用于距离测量的船之间绘制一条虚线。此方法接受每艘船的 x-y 位置、颜色和线型。然后我们使用 `plt.text()` 方法向图表添加文本。作为参数，我们传递了一个位置、`sep` 变量和颜色。

我们通过设置图表的 x 和 y 范围，然后调用 `plt.show()` 方法来显示图表，完成了函数。

在全局范围内，我们调用了 `plot_ship_dist()` 函数，并传递了 `kobayashi` 和 `garcia` 船对象。

保存并运行文件后，你应该会看到下面的图表：

![ship_display.py 程序的输出](img/4001edb1b35a5b84d3fd957d75e1f15e.png)

ship_display.py 程序的输出

将数据和方法打包到数据类中会产生紧凑、直观的对象，你可以批量操作。多亏了面向对象编程（OOP），我们可以在我们的网格上轻松生成和跟踪大量船对象。

### 使用字段和后初始化处理

有时你可能需要初始化一个依赖于另一个属性值的属性。因为这个其他属性必须已经存在，所以你需要在外部 `__init__` 函数中初始化第二个属性。幸运的是，Python 内置了 `__post_init__` 函数，专门为此目的设计。

让我们通过一个基于海军战争游戏模拟的例子来看一下。由于联盟可能会随时间改变，注册到某个国家的船可能会从盟友变为敌人。尽管注册属性是 *固定的*，但其忠诚度是 *不确定的*，你可能在初始化后想要评估其敌友状态。

要创建一个满足这一需求版本的 `Ship` 数据类，在文本编辑器中输入以下内容，然后将其保存为 _ship_allegiance_post *init.py*：

```py
from dataclasses import dataclass, field

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'
    friendly: bool = field(init=False)

    def __post_init__(self):
        unfriendlies = ('IKS')
        self.friendly = self.registry not in unfriendlies
```

在这种情况下，我们首先从 `dataclasses` 模块中导入了 `dataclass` 和 `field`。`field` 方法帮助你更改数据类中属性的各种属性，例如通过为它们提供默认值。

接下来，我们像在 _ship_tracker*dc.py* 程序中一样初始化了 `Ship` 类，除了我们添加了一个新的属性 `friendly`，它被设置为布尔数据类型，默认值为 `False`。请注意，我们通过调用 `field` 方法并使用关键字参数 *init* 来设置此默认值。

我们使用 `self` 作为参数定义了 `__post_init__()` 方法。然后我们将一个包含不友好注册标识的元组赋值给一个名为 `unfriendlies` 的变量。

最后，我们通过检查当前对象的 `self.registry` 属性是否存在于 `unfriendlies` 元组中来将 `True` 或 `False` 赋值给 `self.friendly` 属性。

让我们通过创建两艘船来测试它，一艘是友好的，另一艘是不友好的。请注意，你不需要为 `Ship` 类的 `friendly` 属性传递参数；这是因为它使用了一个 *默认值*，最终由 `__post_init__()` 方法决定：

```py
homer = Ship('Homer', 'tug', 'USA', (20, 9))
bortas = Ship('Bortas', 'D5', 'IKS', (15, 25))
print(homer)
print(bortas)
```

这会产生以下结果：

```py
Ship(name='Homer', classification='tug', registry='USA', location=(20, 9), friendly=True)
Ship(name='Bortas', classification='D5', registry='IKS', location=(15, 25), friendly=False)
```

你可能已经注意到你不需要显式地调用 `__post_init__()` 方法。这是因为由 dataclass 生成的 `__init__()` 代码会在类中定义该方法时自动调用它。

> **提示**：继承（主要）在 dataclasses 和常规类中工作方式相同。需要注意的一点是，dataclasses 以一种防止在子类包含没有默认值的属性时在父类中使用具有默认值的属性的方式来组合属性。因此，你将想要避免在用作基类的类上设置字段默认值。

### 使用 **slots** 优化 Dataclasses

如果你使用 dataclass 存储大量数据，或者如果你预计将从一个类实例化成千上万的对象，你应该考虑使用类变量 `__slots__`。这个特殊属性通过减少内存消耗和访问属性所需的时间来优化类的性能。

一个常规类将实例属性存储在一个名为 `__dict__` 的内部管理字典中。`__slots__` 变量使用在 *C* 编程语言中实现的非常高效的、与数组相关的数据结构来存储它们。

这里有一个使用标准 dataclass `Ship` 的例子，后面跟着一个使用 `__slots__` 的 `ShipSlots` dataclass。将此代码输入文本编辑器并保存为 `_ship*slots.py*`：

```py
from dataclasses import dataclass

@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple

@dataclass
class ShipSlots:
    __slots__ = 'name', 'classification', 'registry', 'location'
    name: str
    classification: str
    registry: str
    location: tuple
```

两个类定义之间的唯一区别是将一个属性名称的元组赋值给 `__slots__` 变量。这个变量让你可以明确地声明你期望你的对象具有哪些实例属性。

现在，你不再有一个允许你在对象创建后向对象添加属性的 *动态字典* (`__dict__`)，而是一个 *静态结构*，它为每个使用 `__slots__` 的对象节省了一个字典的开销。由于一次性初始化一个对象的所有属性被认为是良好的实践，因此 `__slots__` 无法动态添加属性并不一定是缺点。

然而，使用 `__slots__` 与多重继承可能会变得有问题。同样，你还会想避免在通过类属性为实例变量提供默认值时使用它。你可以在官方 [文档](https://docs.python.org/3/reference/datamodel.html?highlight=slots#object.__slots__) 和这个 Stack Overflow [答案](https://stackoverflow.com/questions/472000/) 中找到更多注意事项。

* * *

## 概要

*面向对象编程* 帮助你组织代码，同时减少其冗余。*类* 允许你将相关数据（以及作用于该数据的功能）组合成新的自定义数据类型。

在面向对象编程中，函数被称为 *方法*。当你使用类声明定义一个类时，你会将相关元素组合在一起，以便数据和方法之间的关系清晰，并且使用适当的方法与适当的数据一起使用。因此，当你有多种数据、每种数据都有多个函数以及代码库日益复杂时，你可能会考虑使用类。

类作为制作对象（也称为类的 *实例*）的模板或工厂。你通过使用函数符号调用类的名称来创建对象。与常规函数一样，这种做法引入了一个新的局部名称作用域，并且类声明中分配的所有名称都生成对象属性，这些属性由类的所有实例共享。属性存储数据，并且每个对象的属性可能会随着时间的推移而改变，以反映对象状态的变化。

类可以从其他类继承属性和方法，让你重用代码。在这种情况下，新的类是 *子* 或 *子类*，而现有的类是 *父* 或 *基类*。继承的属性和方法可以在子类中重写，以修改或增强继承的行为。

内置的 `super()` 函数是一种创建易于维护的子类的方法。使用 `super()`，你还可以在子类中修改了基类的方法后调用原始方法。由于 Python 允许类从多个父类继承，这可能导致难以理解的复杂代码，因此请谨慎使用 `super()`。

*装饰器* 是修改另一个函数行为而不永久更改修改函数的功能的函数。它们还有助于你避免代码重复。

`@dataclass` 装饰器用于装饰类声明，使它们更加简洁。尽管数据类最初是为主要存储数据的类设计的，但它们仍然可以用作常规类。一个不错的特性是，IDE 如 Spyder 会使用数据类字段来提示用户正确的类名、参数、方法和文档，从而无需查看所有类定义代码。然而，缺点是，与常规类相比，使用多重继承可能会更困难。

`__slots__` 类变量优化了内存使用和属性访问速度。然而，它也有一些限制，例如，但不仅限于，初始化后无法动态创建属性，以及在多继承使用时复杂性增加。

我们在这里没有涉及的一点是，你可以将相关的类声明组合起来并保存为 Python 文件。然后，这些类库可以被导入到其他程序中作为 *模块*，就像你导入 *dataclass* 模块一样。

[这里](https://peps.python.org/pep-0557/)（[Python 3 库参考](https://docs.python.org/3/library/dataclasses.html)）（[Python 3 教程 - 类](https://docs.python.org/3/tutorial/classes.html)）“面向对象编程（OOP）的内容远不止我们在这里所涵盖的；毕竟，它是一个完整的丛林[[，](https://docs.python.org/3/library/dataclasses.html,)](https://docs.python.org/3/tutorial/classes.html,)。”如果你认为你的项目会从 OOP 中受益并想进一步探索这个主题，你可以在这里找到官方的 Python 教程关于类的部分，在这里找到官方的数据类文档，以及在这里找到 PEP 557 数据类增强提案。

* * *

## 谢谢！

感谢阅读，并请关注我，未来将有更多 *快速成功数据科学* 项目分享。
