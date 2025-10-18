# 利用 Python Pint 单位处理器包 – 第二部分

> 原文：[`towardsdatascience.com/leveraging-python-pint-units-handler-package-part-2-2c5cc41d63ec`](https://towardsdatascience.com/leveraging-python-pint-units-handler-package-part-2-2c5cc41d63ec)

实际系统，如供应链，通常涉及与物理量（如质量和能量）打交道。你不必是专业的科学家或工程师，就能制作一个可以扩展并允许用户以任何单位输入数量的应用程序，而不会导致应用程序崩溃。Python 拥有一个强大且不断发展的生态系统，其中充满了可以轻松集成和扩展到您应用程序的替代方案。

在一篇早期的帖子中，我谈到了 [Pint](https://pint.readthedocs.io/en/stable/) 库，它使得处理物理量变得容易。为了以更有趣的方式学习和组合我们编程难题的不同部分，请随时回到那篇帖子 🧩。

> [**利用 Python Pint 单位处理器包 – 第一部分**](https://towardsdatascience.com/leveraging-python-pint-units-handler-package-part-1-716a13e96b59)

本文的目的是提供更多关于 Pint 包的信息，以便我们可以创建一种方法来存储在程序运行时制作的单位定义，并在程序结束后保留它们⚡💾。

* * *

## 理解 Pint 中的单位和维度定义

在我们进行代码实现之前，让我们看看 Pint 对物理单位和维度定义的哲学 🔍 ⚙️。

> 如何在 Python 程序中使用 Pint 定义单位❓

下图显示了使用 Pint 定义单位（例如，kg）或维度（例如，质量）时可能出现的最常见情况。请注意，当你定义一个单位时，除非该声明对应于新的基本维度定义且单位代表该维度的通用参考（**案例 # 3**），否则你需要包含一个参考单位。在定义新的单位关系时（**案例 # 1**）或重新定义当前的单位时（**案例 # 2**），必须给出与维度中任何现有单位相对应的转换因子。

![作者在 Draw.io 中生成的图像](img/5d21f590e1281d3ab2981f900cb883f6.png)

作者在 Draw.io 中生成的图像

> 那么定义用于计算的维度呢❓

除了定义基本维度，如长度和质量（**案例 # 3**），Pint 还允许定义由现有维度派生的新维度，例如能量（**案例 # 4**）。例如，`[热值] = [能量] / [质量]` 是一种可能的代数运算，用于建立派生维度。正因为这种能力，Pint 可以测试涉及 Pint 对象的数学运算的维度一致性，并解决单位问题 📐 ✏️。

* * *

## 自定义单位注册表

### 概述

现在我们已经了解了使用 Pint 指定物理单位和维度的基本原理，我们可以进入代码以确保动态定义的单位被保存，以便用户在程序重启后仍能继续使用它们。

我们提出了一种替代方案，涉及增强现有的 `Quantity` 和 `UnitRegistry` 对象。因为它只是一个说明性建议，所以 `Quantity` 对象的扩展将是微不足道的。我们将利用 Pint 的 `GenericUnitRegistry` 类来获取一个定制的单位注册表。这个对象与 `UnitRegistry` 不同，因为它允许使用定制的 `Quantity` 和 `Unit` 类。我建议使用 JSON 格式作为存储而不是内存中的 Python 字典。此外，你也可以自由地添加额外的健壮性，以便在生产中使用此代码。

> 🟩 提示：我建议你探索以下行：
> 
> ureg.**dict**["_units"].**dict**["maps"][0][unit_name or symbol].**dict**
> 
> ⚠️ 这增强了解决方案的健壮性，并为更易于查找的类似 JSON 对象创建了一个，防止了混合名称和符号的重复和错误…⚠️

我们解决方案的完整代码如下。在存储中，我们会将默认的 Pint 单位（`DEFAULT_UNITS`）、用户定义的单位（`CUSTOMIZED_UNITS`）、基本维度（`CUSTOMIZED_DIMENSIONS`）和派生维度（`CUSTOMIZED_DERIVED_DIMENSIONS`）分开。为了避免异常，请按照 `json_keys` 对象中指定的顺序进行。在下一节中，我们将检查每个场景以及每个 `MyRegistry` 类方法的主要用途。

```py
from typing import Union, Dict, List, Optional
from typing_extensions import TypeAlias
from collections import defaultdict

from pint import UnitRegistry, Quantity, Unit, Context
from pint.registry import GenericUnitRegistry

DEFAULT_UNITS = "default_units"
CUSTOMIZED_UNITS = "customized_units"
CUSTOMIZED_DIMENSIONS = "customized_dimensions"
CUSTOMIZED_DERIVED_DIMENSIONS = "customized_derived_dimensions"
json_keys = (DEFAULT_UNITS, CUSTOMIZED_DIMENSIONS, CUSTOMIZED_DERIVED_DIMENSIONS, CUSTOMIZED_UNITS)

class MyQuantity(UnitRegistry.Quantity):
    """Custom quantity for TDS."""

    def do_something(self) -> Union[float, int]:
        """Do something.

        Returns:
            Union[float, int]: The result of the operation.

        """
        return self.m ** 2

class MyRegistry(GenericUnitRegistry[MyQuantity, Unit]):
    """Custom registry for TDS.

    Attributes:
        ctx (Context): The context for the registry.
        customized_units (Optional[Dict[Dict[str, str]]]): A dictionary of customized units.
           Actually, this should be the path to a JSON file containing the customized units.

    """
    # Here your customized Quantity and Unit classes
    Quantity: TypeAlias = MyQuantity
    Unit: TypeAlias = Unit

    def __init__(self,
                 customized_units: Optional[Dict[str, Dict[str, str]]] = None):
        # Customize the class and use singleton patter to avoid mixing registries.
        super().__init__()
        self.ctx = Context(name="TDS", aliases=("Medium",))
        self.customized_units = customized_units
        self._units_cache: Dict[str, Dict[str, str]] = defaultdict(dict)
        self._load_customized_units()
        self.add_context(self.ctx)

    def save_customized_units(self) -> None:
        """Save customized units to a JSON file."""
        # Ensure something to save
        if not self._units_cache:
            return

        # Customized units are empty
        if not self.customized_units:
            self.customized_units = defaultdict(dict)

        for definition_type, definitions in self._units_cache.items():
            for definition_name, definition_string in definitions.items():
                self.customized_units[definition_type][definition_name] = definition_string

        # Clear cache
        self._units_cache = defaultdict(dict)

    def _load_customized_units(self) -> None:
        """Load customized units from a JSON file."""

        # Empty file or file doesn't exist
        # Here for simplicity is only a dictionary
        if not self.customized_units:
            return

        predefined_categories = [CUSTOMIZED_DIMENSIONS, CUSTOMIZED_DERIVED_DIMENSIONS, CUSTOMIZED_UNITS]
        for definition_type in json_keys:
            if definition_type in self.customized_units:
                for definition_string in self.customized_units[definition_type].values():
                    if definition_type in predefined_categories:
                        self.define(definition_string)
                    else:
                        self.ctx.redefine(definition_string)

    def define_unit(self,
                     unit_name: str,
                     ref_unit_name: str,
                     conversion_factor: Optional[Union[float, int]] = 1,
                     unit_symbol: Optional[str] = "_",
                     aliases: Optional[List[str]] = None) -> None:
        """Define a unit.

        This method defines a new unit based on the given reference unit.

        Args:
            unit_name (str): The name of the unit to be defined.
            ref_unit_name (str): The name of the reference unit.
            conversion_factor (Union[float, int]): The conversion factor to be used.
            unit_symbol (Optional[str], optional): The symbol of the unit. Defaults to "_".
            aliases (Optional[List[str]], optional): A list of aliases for the unit. Defaults to None.

        """
        definition_string = f"{unit_name} = {conversion_factor} * {ref_unit_name} = {unit_symbol}"
        if aliases:
            definition_string += f" = {' = '.join(aliases)}"
        self.define(definition_string)
        self._units_cache[CUSTOMIZED_UNITS][unit_name] = definition_string

    def redefine_unit(self,
                      unit_name: str,
                      ref_unit_name: str,
                      conversion_factor: Union[float, int]) -> None:
        """Redefine a unit.

        This method redefines a unit based on the given reference unit.

        Args:
            unit_name (str): The name of the unit to be redefined.
            ref_unit_name (str): The name of the reference unit.
            conversion_factor (Union[float, int]): The conversion factor to be used.

        """
        definition_string = f"{unit_name} = {conversion_factor} * {ref_unit_name}"
        self.ctx.redefine(definition_string)
        self._units_cache[DEFAULT_UNITS][unit_name] = definition_string

    def define_base_dimension(self,
                              ref_unit_name: str,
                              ref_unit_symbol: str,
                              new_dimension: str,
                              aliases: Optional[List[str]] = None) -> None:
        """Define a base dimension.

        This method defines a new dimension based on the given reference unit.

        Args:
            ref_unit_name (str): The name of the reference unit.
            ref_unit_symbol (str): The symbol of the reference unit.
            new_dimension (str): The name of the new dimension.
            aliases (Optional[List[str]], optional): A list of aliases for the new dimension. Defaults to None.

        """
        definition_string = f"{ref_unit_name} = [{new_dimension}] = {ref_unit_symbol}"
        if aliases:
            definition_string += f" = {' = '.join(aliases)}"
        self.define(definition_string)
        self._units_cache[CUSTOMIZED_DIMENSIONS][new_dimension] = definition_string

    def define_derived_dimension(self,
                                 new_dimension: str,
                                 dimension_definition: str) -> None:
        """Define a derived dimension.

        This method defines a new derived dimension based on the given definition.

        Args:
            new_dimension (str): The name of the new dimension.
            dimension_definition (str): The definition of the new dimension. This should be a valid expression.
                For example, "[length] ** 2 / [time]".

        """
        definition_string = f"[{new_dimension}] = {dimension_definition}"
        self.define(definition_string)
        self._units_cache[CUSTOMIZED_DERIVED_DIMENSIONS][new_dimension] = definition_string
```

### 解决方案分解

让我们来分解我们的解决方案并进行解释。在开始解释之前，让我们初始化一个 `MyRegistry` 实例：

```py
my_ureg = MyRegistry()
print(type(my_ureg))
```

*输出：*

```py
<class '__main__.MyRegistry'>
```

> 在 `MyRegistry` 类中使用 MyQuantity 是什么情况❓

在更详细地指定 `MyRegistry` 类之后，我们可以观察到组成我们的注册表的定制 `Quantity` 类被指定为 `MyQuantity`。如果我们使用 `my_ureg` 初始化它，`Quantity` 实例将具有 `do_something` 方法的实现。

```py
my_quantity = my_ureg.Quantity(1.2, "m")
do_something_value = my_quantity.do_something()
print(do_something_value)
```

*输出：*

```py
1.44
```

> 如何使用 MyRegistry 实例创建自定义单位定义❓

`MyRegistry` 类中的 `define_unit` 方法扩展了 `GenericUnitRegistry` 中的 `define` 方法，以便用户可以使用其规范名称（`unit_name`）、相对于参考单位的转换因子（`conversion_factor`）、参考单位的名称（`ref_unit_name`）、声明单位的符号（`unit_symbol`）以及可选别名列表（`aliases`）来指定一个新的单位。

```py
my_ureg.define_unit(
    ref_unit_name="m",
    unit_name="silly_length",
    conversion_factor=90,
    unit_symbol="slu",
    aliases=["slu1", "little_silly_length"]
)
print(my_quantity.to("silly_length"))
```

*输出：*

```py
0.013333333333333334 silly_length
```

> 如果我们有一个单位，我们想重新定义它❓

为了重新定义单位转换，`MyRegistry` 中的 `redefine_unit` 方法利用了 `MyRegistry` 使用的 `Context` 实例。处理过程发生在 `Context` 对象，而不是 `MyRegistry` 对象中。因此，为了确保你的更改生效，请确保在转换中指定正确的上下文。

> 🟩 提示：跟踪用户定义单位的名称或符号，以确定在哪里存储这种重新定义。
> 
> ⚠️ Pint 默认使用单位前缀，例如 nano-、kilo-。这些前缀在所有维度中通用，例如 kJ、kg、kW。前缀单位的重新定义将引发错误 ⚠️

```py
# Redefining the unit definition for foot
my_ureg.redefine_unit(
    unit_name="ft",
    ref_unit_name="m",
    conversion_factor=2
)

# Using context manager to use the context used by MyRegistry class
with my_ureg.context("TDS"):
    print(my_quantity.to("ft"))
```

*输出：*

```py
0.6 foot
```

> 如何使用 MyRegistry 在我们的单位注册表中定义新的基本维度❓

让我们使用 `define_base_dimension` 方法声明一个不依赖于注册表中其他维度的新的维度。基本维度意味着它可以在注册表中存在，而无需其他依赖。如果它们尚未存在于您的注册表中，这可能适用于时间、长度、质量或货币等事物。

```py
# Define the new base dimension
my_ureg.define_base_dimension(
    ref_unit_name="super_ref",
    ref_unit_symbol="su1",
    new_dimension="silly_dimension",
)

# Create a new quantity from MyRegistry
silly_quantity = my_ureg.Quantity(1.2, "super_ref")
print("Quantity: ", silly_quantity)
print("Dimensionality: ", silly_quantity.dimensionality)
```

*输出：*

```py
Quantity:  1.2 super_ref
Dimensionality:  [silly_dimension]
```

> 如何在我们的单位注册表中包含派生单位❓

在这里，我们将使用 `define_derived_dimension` 方法声明派生单位与其他现有维度在我们注册表中的关系。然后，对于每个派生或组合维度性，我们可以通过选择一个单位作为基本单位来声明单位。

> ⚠️ 建议在派生维度中声明参考单位时，使用基本维度中的参考单位 ⚠️
> 
> ✅ 示例：
> 
> 1️⃣ 维度：[能量] = [力] * [长度]
> 
> 2️⃣ 参考单位：焦耳 = 牛顿 * 米 = J
> 
> 3️⃣ 新单位：英热单位 = 1055.06 * 焦耳 = Btu

```py
# Define derived dimension
my_ureg.define_derived_dimension(
    new_dimension="silly_dimension_2",
    dimension_definition="[silly_dimension] ** 2"
)

# Define ref unit for the dimension
my_ureg.define_unit(
    ref_unit_name="su1 ** 2",
    unit_name="super_ref_2",
    unit_symbol="su2"
)

# Create a quantity using the new dimension
silly_quantity_2 = my_ureg.Quantity(1.2, "super_ref_2")
print("Quantity: ", silly_quantity_2)
print("Dimensionality: ", silly_quantity_2.dimensionality)
```

*输出：*

```py
Quantity:  1.2 super_ref_2
Dimensionality:  [silly_dimension] ** 2
```

> 现在，如何存储用户即时创建的新定义❓

对于这部分，让我们使用 `save_customized_units` 方法。在我们的情况下，它们不会存储在实际的 JSON 文件中。自定义单位将通过 `MyRegistry` 实例内的 `customized_units` 字典传递。

```py
my_ureg.save_customized_units()
print(my_ureg.customized_units)
```

*输出：*

```py
defaultdict(dict,
            {'customized_units': {'silly_length': 'silly_length = 90 * m = slu = slu1 = little_silly_length',
              'super_ref_2': 'super_ref_2 = 1 * su1 ** 2 = su2'},
             'default_units': {'ft': 'ft = 2 * m'},
             'customized_dimensions': {'silly_dimension': 'super_ref = [silly_dimension] = su1'},
             'customized_derived_dimensions': {'silly_dimension_2': '[silly_dimension_2] = [silly_dimension] ** 2'}})
```

> 如何在我们的程序中再次使用此定义❓

```py
my_ureg_2 = MyRegistry(customized_units=my_ureg.customized_units)
print(my_ureg_2.Quantity(1.2, "super_ref_2"))
```

*输出：*

```py
1.2 super_ref_2
```

以这种方式，我们可以利用 Pint 库无缝地处理物理量和维度，同时克服与即时创建的定义相关的问题🔥 🤗…

* * *

## 结论

在这篇文章中，我们进一步探讨了我们的 Python 应用程序如何使用 Pint 库在现实世界的工程和科学系统中处理物理量和维度。Pint 对象可以扩展以满足我们程序的需求。我们对如何修改我们的注册表以添加新单位到当前维度、更改现有单位的声明以及生成新的维度性（包括基本和派生）有了清晰的理解。让我们继续我们的知识探索之旅，探索其无边的边界。期待在下一篇文章中见到您，那可能是一篇关于图表示学习的文章，这是我最近一直在深入研究的话题。

**如果您喜欢我的文章，请关注我 [Medium](https://medium.com/@jodhernandezbemj)，以获取更多引人深思的内容** 🚀 **…**

> [**每当 Jose D. Hernandez-Betancur 发布时，都会收到电子邮件**](https://medium.com/@jodhernandezbemj/subscribe)
