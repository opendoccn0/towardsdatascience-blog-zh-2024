# 利用 Python Pint 单位处理包——第一部分

> 原文：[`towardsdatascience.com/leveraging-python-pint-units-handler-package-part-1-716a13e96b59`](https://towardsdatascience.com/leveraging-python-pint-units-handler-package-part-1-716a13e96b59)

如果你从事工程或科学领域的工作，或者你是一个参与供应链运营、环境可持续性或任何使用物理量（如时间、质量和长度）的领域的人，你可能会遇到需要程序化和实时操作物理量的情况。作为一名数据从业者或使用 Python 的软件开发人员，你可能已经想出了解决方案，比如创建类似字典的查找表来在不同单位之间转换（例如，千克到磅）或执行包含不同物理维度的操作（例如，体积和时间）。Python 生态系统不断增长的一个特点是可以提供各种类型的包，以实现你心中的任何想法。在这篇文章中，我将介绍[Pint](https://pint.readthedocs.io/en/stable/)，这是一个 Python 包，可以程序化地处理你的数据科学或软件项目中的单位 🍻。我将组织这篇文章，以便你不仅了解构成 Pint 的关键元素，还能了解如何无缝集成和扩展它们以适应你的项目 🧩。

* * *

## Pint Quantity

Pint 包是基于面向对象范式开发的。它使用对象来设置一个操作物理量的“Pythonic”工具库。`Quantity`对象是一个重要元素，它允许我们存储物理量的幅度和单位。下面的代码片段展示了如何声明一个`Quantity`实例以及如何访问其幅度、单位和维度。

```py
from pint import Quantity

medium_q = Quantity("2 kg") # You can also use Quantity((2, "kg"))
print("Magnitude: ", medium_q.m)
print("Magnitude type: ", type(medium_q.m))
print("Dimensionality: ", medium_q.dimensionality)
print("Dimensionality type: ", type(medium_q.dimensionality))
print("Unit: ", medium_q.u)
print("Unit type: ", type(medium_q.u))
```

*输出：*

```py
Magnitude:  2
Magnitude type:  &lt;class 'int'&gt;
Dimensionality:  [mass]
Dimensionality type:  &lt;class 'pint.util.UnitsContainer'&gt;
Unit:  kilogram
Unit type:  &lt;class 'pint.Unit'&gt;
```

你可以看到，数据类型的大小是一个整数（它可能是一个浮点数），即一个原始数据类型，但维度和单位分别是`UnitsContainer`和`Unit`。

> 如果你的 Python 后端必须通过 RESTful API 端点将信息发送到其他软件服务或应用程序前端，会发生什么？

好吧，在传输之前，你需要将这些对象进行序列化。让我们看看这可以有多简单。

```py
dimensionality_dict = dict(medium_q.dimensionality)
unit_string = str(medium_q.u)

print("Dimensionality: ", dimensionality_dict)
print("Dimensionality type: ", type(dimensionality_dict))
print("Unit: ", unit_string)
print("Unit type: ", type(unit_string))
```

*输出：*

```py
Dimensionality:  {'[mass]': 1}
Dimensionality type:  &lt;class 'dict'&gt;
Unit:  kilogram
Unit type:  &lt;class 'str'&gt;
```

现在，你有了可序列化的对象，你可以轻松地将其传输，无论是用于在仪表板上显示还是任何 GUI 组件，一个类似 JSON 的结构值，或者用于进一步的编程逻辑，如物理属性转换。

> 单位转换时会发生什么？

让我们看看在相同维度内的单位之间的转换有多简单。`Quantity`有一个名为`to`的方法，允许你指定物理量的期望单位。

```py
print(medium_q.to("ton"))
```

*输出：*

```py
0.002204622621848776 ton
```

Pint 可以与[uncertainties](https://pypi.org/project/uncertainties/)包集成，以处理测量，这不仅需要输入点值，还需要[公差](https://www.keyence.com/ss/products/measure-sys/measurement-selection/basic/tolerance.jsp#:~:text=In%20terms%20of%20measurement%2C%20the,be%20referred%20to%20as%20tolerance.)，这可能与人为错误、实验工具误差或随机性有关。公差可以表示为绝对值（例如，±0.02 毫米）或相对值（±0.5%）。

```py
print("Absolute: ", medium_q.plus_minus(0.1, relative=False))
print("Relative: ", medium_q.plus_minus(0.1, relative=True))
```

*输出：*

```py
(2.00 ± 0.10) kilogram
(2.00 ± 0.20) kilogram 
```

> 那么误差传播或不确定性的传播呢？

Pint 在您的代码中无需额外代码即可执行[误差传播](https://en.wikipedia.org/wiki/Propagation_of_uncertainty)，无需担心偏导数，让您可以专注于应用程序的核心和实际值 🔥。

```py
q_mass = Quantity("2 kg").plus_minus(0.1, relative=True) 
q_volume = Quantity("3 m**3").plus_minus(0.1, relative=True)
print(q_mass / q_volume)
```

*输出：*

```py
(0.67 ± 0.09) kilogram/meter3
```

* * *

## 毫升单位注册表

Pint 允许您使用`UnitRegistry`对象来隔离应用程序将使用的单位系统。从面向对象范式的角度来看，它采用组合模式，其主要组成部分是`Quantity`和`Unit`。

```py
from pint import UnitRegistry

medium_ureg = UnitRegistry()
medium_q = medium_ureg.Quantity("2 kg").plus_minus(0.1, relative=True)
print(medium_q)
```

*输出：*

```py
2.00+/-0.20 kilogram
```

### `Quantity`实例序列化

现在，让我们看看如何使用`to_tuple()`方法将`Quantity`实例序列化并转换为元组，以及如何使用`UnitRegistry`类的`from_tuple()`方法将其转换回`Quantity`实例。

```py
medium_q_2 = medium_ureg.Quantity.from_tuple(medium_q.to_tuple())
print(medium_q_2)
```

*输出：*

```py
2.00+/-0.20 kilogram
```

Python 元组是可拾取的对象，这意味着`to_tuple()`可以支持在磁盘上刷新`Quantity`对象属性，并使用`UnitRegistry`类的`from_tuple()`方法加载和初始化一个新的实例。

```py
import pickle

medium_q_tuple = pickle.loads(pickle.dumps(medium_q.to_tuple()))
new_medium_q = medium_ureg.Quantity.from_tuple(medium_q_tuple)
print(new_medium_q)
```

*输出：*

```py
2.00+/-0.20 kilogram
```

### 单位注册表的混合

> 如果不小心使用了来自另一个注册表的`Quantity`实例，会发生什么？

```py
Quantity("2 kg") / medium_ureg.Quantity("5 m**3")
```

*输出：*

```py
---------------------------------------------------------------------------
ValueError                                Traceback (most recent call last)
&lt;ipython-input-22-0efd3a5093aa&gt; in &lt;cell line: 1&gt;()
----&gt; 1 Quantity("2 kg") / medium_ureg.Quantity("5 m**3")

4 frames
/usr/local/lib/python3.10/dist-packages/pint/util.py in _check(self, other)
    988         elif isinstance(other, SharedRegistryObject):
    989             mess = "Cannot operate with {} and {} of different registries."
--&gt; 990             raise ValueError(
    991                 mess.format(self.__class__.__name__, other.__class__.__name__)
    992             )

ValueError: Cannot operate with Quantity and Quantity of different registries.
```

如前所述，`Quantity`构成了`UnitRegistry`类。因此，如果您不小心将来自不同注册表的单位组合在一起，您的程序将会崩溃 🙈。在上面的例子中，分子来自默认的 Pint 单位注册表，而分母来自`medium_ureg`注册表。

### **Python 列表和 Numpy 数组集成**

Pint 允许您使用单位，不仅限于整数或浮点数，还可以使用 Python 列表和 Numpy 数组。

**Python 列表**

```py
medium_q_list = [0.5, 0.4] * medium_ureg.kg
print(medium_q_list.to("g"))
```

*输出：*

```py
[500.0 400.0] gram
```

上面的代码片段展示了如何轻松地表示具有列表数据结构的物理量的单位。这可以扩展到嵌套列表，其中内部列表代表不同的物理属性，例如质量能量。

```py
medium_q_list = [[0.3, 0.2] * medium_ureg.kg,
                 [0.3, 0.2] * medium_ureg.J]
print(medium_q_list)
```

*输出：*

```py
[&lt;Quantity([0.3 0.2], 'kilogram')&gt;, &lt;Quantity([0.3 0.2], 'joule')&gt;]
```

### Numpy 数组

使用 Numpy 数组，Pint 允许您表达具有独立维度和单位的独立数组。利用这一点，您可以利用 Numpy 生态系统的标准操作，如元素级乘法和平均值计算 🦾。

```py
import numpy as np
import warnings

warnings.simplefilter("ignore")

medium_mass = np.array([0.4, 0.2]) * medium_ureg.kilogram
medium_density = np.array([0.4, 0.2]) * medium_ureg.Unit("kg/m**3")
medium_volume = medium_mass / medium_density

print(medium_volume)
print(medium_mass.mean())
```

*输出：*

```py
[1.0 1.0] meter ** 3
0.30000000000000004 kilogram
```

与 Python 列表不同，在 Numpy 数组中，不能为列或行表达不同的单位和维度。这个缺点是因为 Pint 将 Numpy 数组视为独特实体，而将列表视为独立实体。如果你有一个行或列代表不同物理属性的数据结构，这可能会成为问题。尽管如此，Pint 生态系统一直在增长，将 Pint 的优势与像[Pandas](https://github.com/hgrecco/pint-pandas)和[Xarray](https://github.com/xarray-contrib/pint-xarray)这样的框架集成 🚀🌝。

> [**xarray 的基本数据结构**](https://towardsdatascience.com/basic-data-structures-of-xarray-80bab8094efa)

### 单位定义和重定义

在我看来，Pint 的更伟大功能是它允许你定义新维度，在现有维度中声明单位，以及重定义现有单位转换的方式。

**新单位定义**

让我们设想一个场景，你想要定义一个属于质量维度的新的单位。你将给这个新单位赋予的规范名称是`medium_silly`，这个新维度有两个别名，`msum`和`msu`，可以在`medium_ureg`注册表中查找该单位。`0.2 kg`对应于`1 medium_silly`；这个关系将是我们将用来建立`medium_silly`与其他质量维度单位之间关系的那个。

```py
medium_ureg.define("medium_silly = 0.2 * kg = msu = msum")
```

上面的代码片段展示了`define`方法如何创建新的单位。这个即时创建的新单位可以在你的程序中进行计算，如下所示。如果没有干预，Pint 会解析单位之间的关系以提供最终结果。

```py
new_quantity = (1 * medium_ureg.medium_silly +
                1 * medium_ureg.msu +
                1 * medium_ureg.msum +
                1 * medium_ureg.kg)
print(new_quantity)
```

*输出：*

```py
8.0 medium_silly
```

**新维度定义**

使用`define`方法，还可以在`medium_ureg`注册表中定义一个新的单位。假设某个用户将在软件中引入一个新维度，而这个维度目前不在`medium_ureg`注册表中，但对于用户的计算至关重要。新维度的名称将是`silly_dim`，参考单位将是`medium_silly_dim_ref`，其别名为`msd_ref`。在这种情况下，我们不需要定义单位之间的数值转换，因为我们指出`medium_silly_dim_ref`将是参考。区别在于，在声明新维度时，我们必须在平方括号中关闭`silly_dim`，即`[silly_dim]`。

```py
medium_ureg.define("medium_silly_dim_ref = [silly_dim] = msd_ref")
print(medium_ureg.msd_ref.dimensionality)
```

*输出：*

```py
[silly_dim]
```

**现有单位重定义**

在重定义单位的情况下，你必须使用`Context`对象来指明重定义属于哪个上下文，否则在转换过程中将使用单位的默认定义。

```py
from pint import Context

# Define context
ctx = Context(name="Medium test")
medium_ureg.add_context(ctx)

# Redefine unit
ctx.redefine("BTU = 1055 J")

# Create unit a convert it
q = medium_ureg.Quantity("1 BTU")
print(q.to("J"))
```

*输出：*

```py
1055.056 joule
```

上面的代码片段展示了如何创建上下文，将其集成到注册表中，并执行重定义。尽管如此，由于预期的结果是 1055 焦耳 🤷‍♂️，所以出了些问题。

> 在这种情况下，我们如何通过编程方式解决这个问题？

上述情况发生是因为定义的上下文未指定。为此，您必须在转换方法中指明上下文。

```py
print(q.to("J", ctx))
```

*输出：*

```py
1055.0 joule
```

**程序定义的定义**

默认情况下，Pint 将单位定义存储在位于同一安装路径的 txt 文件中。此文件称为 `default_en.txt`*.* 在该文件中，您将找到我们上面使用的类似关系。您可以使用我们迄今为止使用的相同语法修改该文件或创建一个新文件。使用此方法 `load_definitions`，您可以加载您自定义的定义。

```py
medium_ureg.load_definitions("/your/path/to/customized_def.txt")
```

如您所想，要程序化修改此文件，您需要遍历它，匹配字符串，这可能会消耗大量资源，尤其是如果文件很大。另一个缺点是，像我们上面做的那样，程序定义的单位将在程序结束时消失 🙈🙈。

> 目前这个百万美元的问题是如何解决这个问题并继续利用 Pint 生态系统？

作为程序员，您知道一切皆有可能，尤其是考虑到 Pint 是使用面向对象范式构建的。然而，我们将在这篇文章中讨论如何扩展 Pint 类以创建自定义对象的情况。作为一名教授，如果您是我的学生，我会给您以下提示：

```py
medium_ureg.__dict__["_units"].__dict__["maps"][0]["BTU"].__dict__
medium_ureg.__dict__["_units"].__dict__["maps"][0]["medium_silly"].__dict__
```

尝试自己探索您可以用上面的方法做什么。也许您的实现可能与我不同，甚至更 Pythonic 🤔。

* * *

## 结论

在本文中，我们探讨了 Pint 包在数据科学和 Python 软件项目中操作和操作物理量的方法。我们介绍了 Pint 实现的面向对象范式中的关键元素，如 `Quantity`、`Unit`、`UnitRegistry` 和 `Context`。我们探讨了如何在应用程序注册表中定义新的单位转换、重新定义现有的转换以及定义新的维度。在下一篇文章中，我将与您分享我用来克服存储程序定义的定义问题的想法。让我们继续探索和学习吧 📖。感谢阅读我的文章 🤗。

**如果您喜欢我的文章，请关注我[Medium](https://medium.com/@jodhernandezbemj)以获取更多引人深思的内容** 🚀 **…**

> [**每当 Jose D. Hernandez-Betancur 发布时，都会收到电子邮件**](https://medium.com/@jodhernandezbemj/subscribe)
