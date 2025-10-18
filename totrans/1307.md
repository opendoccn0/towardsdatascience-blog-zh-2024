# 使用 Python Dataclasses 和 Dataclass Wizard

> 原文：[`towardsdatascience.com/working-with-python-dataclasses-and-dataclass-wizard-4e000b03fe5c`](https://towardsdatascience.com/working-with-python-dataclasses-and-dataclass-wizard-4e000b03fe5c)

如果你是一名 Python 程序员，你可能熟悉 Zen。其 19 个指导原则中的三个声明“明确优于隐晦”、“可读性很重要”和“简单优于复杂”。当你创建或集成现有的 Python 包时，你旨在找到功能上和效率上最 Pythonic 的完成任务的方式。Python 的 [dataclasses](https://docs.python.org/3/library/dataclasses.html) 库提供了一种快速且轻松创建对象的有吸引力的方法。这个包包括一系列工具，可以帮助加快你的代码开发速度并使其易于阅读，无论你是在进行数据科学或软件开发项目。然而，鉴于没有巫师就没有魔杖，[dataclass wizard](https://dataclass-wizard.readthedocs.io/en/latest/overview.html) 包为 *dataclasses* 提供了额外的功能，可以在 Pythonic 风格中增强你的代码。在这篇文章中，我们将深入研究这两个包，以将我们的工作提升到新的水平。

* * *

## Dataclasses 包

要使用 *dataclasses*，我们需要导入并应用 `@dataclass` 装饰器。这个装饰器允许我们指定实例是否应该被冻结（`frozen=True`）、初始化（`init=True`）或使用插槽（`slots=True`）。此外，尽管创建 *dataclasses* 对象不需要 `field` 对象，但我们可以使用它来为属性提供功能，例如指示默认值、为非原始数据类型（如字典）提供默认初始化器，以及属性是否是构造函数（`__init__`）的一部分，以及/或类表示（`__repr__`）的一部分。

对于我们的探索，我们将使用 *dataclasses* 包来生成带有插槽的类。如果你不熟悉 Python 的插槽机制，不要担心；你仍然可以跟随这篇文章。请随时探索以下文章中的插槽概念⬇️：

> [**利用插槽优化 Python 中内存使用的力量**](https://pub.towardsai.net/we-hharnessing-the-power-of-slots-for-optimizing-memory-usage-in-python-f7b53eae39d8)

例如，让我们创建一个带有插槽的类 `ClassA`。这个类的公共属性 `attr1`、`attr2`、`attr3` 和 `attr4` 将由构造函数使用。`attr1` 和 `attr2` 将是整数，而 `attr3` 和 `attr4` 分别将是列表和字典。让我们允许用户初始化 `ClassA` 实例而不传递任何属性值。除了上述属性外，`ClassA` 还将包括一个私有属性 `_attr5`，它不会是类构造函数或表示的一部分，因此用户将看不到或与之交互。

```py
from dataclasses import dataclass, field
from typing import Dict, Optional, List

@dataclass(slots=True)
class ClassA:
  attr1: Optional[int] = field(default=None)
  attr2: Optional[int] = field(default=None)
  attr3: Optional[List[int]] = field(default_factory=list)
  attr4: Optional[Dict[str, int]] = field(default_factory=dict)
  _attr5: Optional[str] = field(default=None, repr=False, init=False)

  def __post_init__(self):
    if self.attr3:
      self._attr5 = self.attr3[0]

class_a_instance = ClassA()
print(class_a_instance)
```

*输出：*

```py
ClassA(attr1=None, attr2=None, attr3=[], attr4={})
```

通过为整数提供默认值，为字典和列表提供工厂，字段对象有助于我们的类设计，如上面的代码片段所示。很明显，实例表示不包括私有属性。此外，为了防止创建复杂的构造方法，`*dataclasses*` 包提供了一个 `__post_init__` 方法，它在实例初始化后执行额外的逻辑。

```py
class_a_instance.attr6 = 5
```

*输出：*

```py
---------------------------------------------------------------------------
AttributeError                            Traceback (most recent call last)
<ipython-input-38-134fa53cfedd> in <cell line: 1>()
----> 1 class_a_instance.attr6 = 5

AttributeError: 'ClassA' object has no attribute 'attr6'
```

插槽机制防止创建未在类中定义的属性。如果用户尝试将新属性分配给实例，上面的代码片段展示了 `*dataclasses*` 如何实现这一功能，引发 `AttributeError`。如果用户尝试访问 `__dict__` 属性，它将触发另一个 `AttributeError`。背后的原因是，与常规 Python 类不同，槽类不会构建一个查找字典来访问属性。

```py
class_a_instance.__dict__
```

*输出：*

```py
---------------------------------------------------------------------------
AttributeError                            Traceback (most recent call last)
<ipython-input-39-313bf55002f2> in <cell line: 1>()
----> 1 class_a_instance.__dict__

AttributeError: 'ClassA' object has no attribute '__dict__'
```

> 例如，如果我们想将实例转换为字典以便稍后存储呢？

好吧，通过使用 `__slots__` 属性，我们可以定位声明的属性并使用 `getattr` 方法检索它们的值。为了在继承模式的情况下进一步增强代码，我们可以遍历类实例方法解析顺序（MRO）以确定先祖及其插槽，如下面的代码所示。

```py
{s: getattr(class_a_instance, s)
            for s in {s for cls in type(class_a_instance).__mro__
                      for s in getattr(cls, "__slots__", ())}}
```

*输出：*

```py
{'attr3': [], 'attr2': None, 'attr4': {}, 'attr1': None, '_attr5': None}
```

> 到目前为止，您应该会问自己：有没有更 Pythonic 的方法？

或者，`*dataclasses*` 包提供了 `asdict` 函数，该函数可以从 `*dataclasses*` 实例生成字典对象。

```py
from dataclasses import asdict

class_a_dict = asdict(class_a_instance)
print(class_a_dict)
```

*输出：*

```py
{'attr1': None, 'attr2': None, 'attr3': [], 'attr4': {}, '_attr5': None}
```

`asdict` 递归地将对象转换为字典。尽管如此，您可以看到 `_attr5`，这个私有属性也是字典表示的一部分。幸运的是，`asdict` 接受 `dict_factory` 参数，通过传递一个函数来允许自定义结果字典表示。

```py
def dict_factory(data):
  return {attr_key: attr_val for attr_key, attr_val in data if not attr_key.startswith("_")}

class_a_dict = asdict(class_a_instance, dict_factory=dict_factory)
print(class_a_dict)
```

*输出：*

```py
{'attr1': None, 'attr2': None, 'attr3': [], 'attr4': {}}
```

让我们通过一个“虚拟”示例来探讨在不需要创建一个遍历 MRO 的自定义 `dict_factory` 函数的情况下，`asdict` 如何递归地包含父类属性，以展示继承模式。

```py
from dataclasses import dataclass, field, asdict
from typing import Dict, Optional, List

@dataclass(slots=True)
class Parent:
  attr1: Optional[int] = field(default=None)
  attr2: Optional[int] = field(default=None)

@dataclass(slots=True)
class Child(Parent):
  attr3: Optional[int] = field(default=None)
  attr4: Optional[int] = field(default=None)

child_instance = Child(attr1=1, attr2=2, attr3=3, attr4=4)
child_dict = asdict(child_instance)
print(child_dict)
```

*输出：*

```py
{'attr1': 1, 'attr2': 2, 'attr3': 3, 'attr4': 4}
```

即使在组合模式的情况下，`asdict` 不仅在组合类的属性中递归地查找属性，也在其组成类中查找属性，生成字典表示，而不需要自定义 `dict_factory` 函数，如下面的代码片段所示。

```py
from dataclasses import dataclass, field, asdict
from typing import Dict, Optional, List

@dataclass(slots=True)
class ClassA:
  attr1: Optional[int] = field(default=None)
  attr2: Optional[int] = field(default=None)

@dataclass(slots=True)
class ClassB:
  attr3: Optional[int] = field(default=None)
  attr4: Optional[int] = field(default=None)
  attr5: Optional[List[ClassA]] = field(default_factory=list)

instance_b = ClassB(attr3=3, attr4=4,
                    attr5=[ClassA(attr1=1, attr2=2)])
dict_b = asdict(instance_b)
print(dict_b)
```

*输出：*

```py
{'attr3': 3, 'attr4': 4, 'attr5': [{'attr1': 1, 'attr2': 2}]}
```

在某些场景中，我们需要使用不可变数据类型，我们使用 `Enum` 对象来定义不可变、相关的常量和有限值的集合。下面的代码片段展示了如何将 `*dataclasses*` 对象和 `Enum` 子类一起使用。递归地，`asdict` 生成字典对象而不会引发任何错误。然而，`AttrType` 对象没有被正确序列化。

```py
from dataclasses import dataclass, field, asdict
from typing import Dict, Optional, List
from enum import Enum

class AttrType(Enum):
  TYPE1 = "type1"
  TYPE2 = "type2"

@dataclass(slots=True)
class Parent:
  attr1: Optional[int] = field(default=None)
  attr2: Optional[int] = field(default=None)

@dataclass(slots=True)
class Child(Parent):
  attr3: Optional[int] = field(default=None)
  attr4: Optional[int] = field(default=None)
  attr5: Optional[AttrType] = field(default=None)

child_instance = Child(attr1=1, attr2=2,
                       attr3=3, attr4=4,
                       attr5=AttrType(value="type1"))
child_dict = asdict(child_instance)
print(child_dict)
```

*输出：*

```py
{'attr1': 1,
 'attr2': 2,
 'attr3': 3,
 'attr4': 4,
 'attr5': <AttrType.TYPE1: 'type1'>}
```

再次，我们必须使用 `dict_factory` 函数来解决这个问题，通过识别属性值是否对应于 `Enum` 实例。

```py
def dict_factory(data):
  return {attr_key: (attr_val.value if isinstance(attr_val, Enum) else attr_val) for attr_key, attr_val in data}

child_instance = Child(attr1=1, attr2=2,
                       attr3=3, attr4=4,
                       attr5=AttrType(value="type1"))
child_dict = asdict(child_instance, dict_factory=dict_factory)
print(child_dict)
```

*输出：*

```py
{'attr1': 1, 'attr2': 2, 'attr3': 3, 'attr4': 4, 'attr5': 'type1'}
```

> 现在你可能想知道数据类向导如何赋予我们的数据类对象超级能力和额外维生素 🤔。

* * *

## 数据类向导包

让我们跳入 *dataclass wizard* 包，并查看一些它的工具。首先，让我们使用前一个部分中提到的类似示例，其中我们创建了一个定制的字典工厂来序列化 `AttrType` 属性，但这次我们将使用来自 *dataclass wizard* 包的 `asdict` 函数。

```py
from dataclasses import dataclass, field
from typing import Dict, Optional, List
from dataclass_wizard import asdict
from enum import Enum

class AttrType(Enum):
  TYPE1 = "type1"
  TYPE2 = "type2"

@dataclass(slots=True)
class ClassA:
  attr1: Optional[int] = field(default=None)
  attr2: Optional[int] = field(default=None)

@dataclass(slots=True)
class ClassB:
  attr3: Optional[int] = field(default=None)
  attr4: Optional[int] = field(default=None)
  attr5: Optional[List[ClassA]] = field(default_factory=list)
  attr6: Optional[AttrType] = field(default=None)

instance_b = ClassB(attr3=3, attr4=4,
                    attr5=[ClassA(attr1=1, attr2=2)],
                    attr6=AttrType(value="type1"))
dict_b = asdict(instance_b)
print(dict_b)
```

*输出：*

```py
{'attr3': 3, 'attr4': 4, 'attr5': [{'attr1': 1, 'attr2': 2}], 'attr6': 'type1'}
```

如上代码片段所示，*dataclass wizard* 包中的 `asdict` 函数将 `AttrType` 对象转换为字典，无需自定义字典工厂函数，这可以为我们的项目提供更干净、更 Pythonic 的代码！ 🔥

```py
from dataclasses import dataclass
from typing import Dict, Optional, List
from dataclass_wizard import asdict, json_field

@dataclass(slots=True)
class ClassA:
  attr_class_1: Optional[int] = json_field("attr_class_1", default=None)
  attr_class_2: Optional[int] = json_field("attr_class_2", default=None)
  _attr3: Optional[int] = json_field("_attr3", default=None,
                                     init=False, repr=False, dump=False)

instance_a = ClassA(attr_class_1=1, attr_class_2=2)
dict_a = asdict(instance_a)
print(dict_a)
```

*输出：*

```py
{'attrClass1': 1, 'attrClass2': 2}
```

现在，让我们创建一个简单的例子，其中 `ClassA` 实现了一个私有属性。我们不会创建一个定制的字典工厂来从字典表示中移除私有属性，而是将使用来自 *dataclass wizard* 包的 `json_field` 函数来指示该属性是否应包含在可序列化为 JSON 的对象中（在 `_attr3` 的情况下为 `dump=False`）。此外，我们将确保 `ClassA` 继承自 `JSONWizard` 以向 `ClassA` 提供额外的元数据。在这种情况下，我们指示字典键将遵循蛇形命名约定。`json_field` 函数还允许您将类字段映射到 JSON 对象中的键。例如，在 JSON 对象中，`attr_class1` 应设置为 `attrClass1`，而 `json_field` 函数将是 `json_field("attrClass1", ...)`.

```py
from dataclasses import dataclass
from typing import Dict, Optional, List
from dataclass_wizard import asdict, json_field, JSONWizard

@dataclass(slots=True)
class ClassA(JSONWizard):

  class _(JSONWizard.Meta):
    key_transform_with_dump = "SNAKE"
  attr_class_1: Optional[int] = json_field("attr_class_1", default=None)
  attr_class_2: Optional[int] = json_field("attr_class_2", default=None)
  _attr3: Optional[int] = json_field("_attr3", default=None,
                                     init=False, repr=False, dump=False)

instance_a = ClassA(attr_class_1=1, attr_class_2=2)
dict_a = asdict(instance_a)
print(dict_a)
```

*输出：*

```py
{'attr_class_1': 1, 'attr_class_2': 2}
```

上面的代码片段显示，令人惊叹且“Pythonic”，*dataclass wizard* 包帮助创建字典对象，无需自定义字典工厂函数。

> 那么从字典转换为数据类对象呢？

*dataclass wizard* 包提供了 `fromdict` 函数，其第一个参数是字典表示中的对象所属的类，第二个参数是字典表示。`fromdict` 和 `asdict` 函数使用类声明的提示和数据类型进行双向解析（即从类到字典和反之亦然）。

```py
from dataclass_wizard import fromdict

class_a_from_dict = fromdict(ClassA, asdict(instance_a))
print(class_a_from_dict)
```

*输出：*

```py
ClassA(attr_class_1=1, attr_class_2=2)
```

> 在我们的代码中实现继承、组合模式或其他面向对象编程模式怎么办？

*dataclass wizard* 包足够健壮，可以处理这些场景，而无需大量行或复杂的认知代码。下面的代码片段展示了 `ClassD` 的实现，它是一个组合类。`attr7` 是 `ClassC` 实例的列表，而 `attr8` 可以是 `ClassA` 或 `ClassB` 的实例。为了给我们的例子增添额外风味，`ClassD` 中的 `_attr9` 是一个私有属性，我们不希望将其丢弃到我们的字典表示中，而 `ClassA` 中的 `attr2` 是一个 `Enum` 对象。

```py
from dataclasses import dataclass
from typing import Dict, Optional, List, Union
from dataclass_wizard import fromdict, json_field

class AttrType(Enum):
  TYPE1 = "type1"
  TYPE2 = "type2"

@dataclass(slots=True)
class ClassA:
  attr1: Optional[int] = json_field("attr1", default=None)
  attr2: Optional[AttrType] = json_field("attr2", default=None)

@dataclass(slots=True)
class ClassB:
  attr3: Optional[int] = json_field("attr3", default=None)
  attr4: Optional[str] = json_field("attr4", default=None)

@dataclass(slots=True)
class ClassC:
  attr5: Optional[int] = json_field("attr5", default=None)
  attr6: Optional[int] = json_field("attr6", default=None)

@dataclass(slots=True)
class ClassD:
  attr7: Optional[List[ClassC]] = json_field("attr7", default=None)
  attr8: Optional[Union[ClassA, ClassB]] = json_field("attr8", default=None)
  _attr9: Optional[int] = json_field("_attr9", default=None, init=False, dump=False, repr=False)

class_d_dict = {"attr7": [{"attr5": 5, "attr6": 6}],
                "attr8": {"attr1": 1, "attr2": "type2"}}
fromdict(ClassD, class_d_dict)
```

*输出：*

```py
---------------------------------------------------------------------------
ParseError                                Traceback (most recent call last)
<ipython-input-107-dce517656825> in <cell line: 3>()
      1 class_d_dict = {"attr7": [{"attr5": 5, "attr6": 6}],
      2                 "attr8": {"attr1": 1, "attr2": "type2"}}
----> 3 fromdict(ClassD, class_d_dict)

2 frames
/usr/local/lib/python3.10/dist-packages/dataclass_wizard/parsers.py in __call__(self, o)
    248                     valid_tags=list(self.tag_to_parser.keys()))
    249 
--> 250         raise ParseError(
    251             TypeError('Object was not in any of Union types'),
    252             o, [p.base_type for p in self.parsers],

ParseError: Failure parsing field `attr8` in class `ClassD`. Expected a type [<class '__main__.ClassA'>, <class '__main__.ClassB'>], got dict.
  value: {'attr1': 1, 'attr2': 'type2'}
  error: Object was not in any of Union types
  tag_key: '__tag__'
  json_object: '{"attr7": [{"attr5": 5, "attr6": 6}], "attr8": {"attr1": 1, "attr2": "type2"}}'
```

如上述代码片段所示，当我们尝试将字典对象转换为 `ClassD` 实例时，触发了 `ParseError`。如果您仔细分析错误信息，*dataclass wizard* 解析器无法识别传递给 `ClassD` 中 `attr8` 的嵌套字典。其理由是 `attr8` 可以是 `ClassA` 或 `ClassB`，而解析器不知道字典引用的是哪个类。尽管如此，错误信息足够详细，足以表明 `tag_key` 可以帮助克服这个问题。让我们探索 *dataclass wizard* 中的魔法！

```py
from dataclasses import dataclass
from typing import Dict, Optional, List, Union
from dataclass_wizard import fromdict, json_field, asdict, JSONWizard

class AttrType(Enum):
  TYPE1 = "type1"
  TYPE2 = "type2"

@dataclass(slots=True)
class ClassA(JSONWizard):

  class _(JSONWizard.Meta):
        tag_key = "class_type"
        tag = "ClassA"
        key_transform_with_dump = "SNAKE"

  attr1: Optional[int] = json_field("attr1", default=None)
  attr2: Optional[AttrType] = json_field("attr2", default=None)

@dataclass(slots=True)
class ClassB(JSONWizard):

  class _(JSONWizard.Meta):
        tag_key = "class_type"
        tag = "ClassB"
        key_transform_with_dump = "SNAKE"

  attr3: Optional[int] = json_field("attr3", default=None)
  attr4: Optional[str] = json_field("attr4", default=None)

@dataclass(slots=True)
class ClassC(JSONWizard):

  class _(JSONWizard.Meta):
        tag_key = "class_type"
        tag = "ClassC"
        key_transform_with_dump = "SNAKE"

  attr5: Optional[int] = json_field("attr5", default=None)
  attr6: Optional[int] = json_field("attr6", default=None)

@dataclass(slots=True)
class ClassD(JSONWizard):

  class _(JSONWizard.Meta):
        tag_key = "class_type"
        tag = "ClassC"
        key_transform_with_dump = "SNAKE"

  attr7: Optional[List[ClassC]] = json_field("attr7", default=None)
  attr8: Optional[Union[ClassA, ClassB]] = json_field("attr8", default=None)
  _attr9: Optional[int] = json_field("_attr9", default=None, init=False, dump=False, repr=False)

instance_d = ClassD(attr7=[ClassC(attr5=5, attr6=6)],
                    attr8=ClassA(attr1=1, attr2=AttrType(value="type2")))
dict_d = asdict(instance_d)
print(dict_d)
```

*输出：*

```py
{'attr7': [{'attr5': 5, 'attr6': 6, 'class_type': 'ClassC'}],
 'attr8': {'attr1': 1, 'attr2': 'type2', 'class_type': 'ClassA'},
 'class_type': 'ClassC'}
```

如您所见，通过从 `JSONWizard` 继承，我们不仅可以添加 *dataclass wizard* 解析器应遵循的命名约定，还可以标记我们的类。`tag_key` 允许您设置标签的键（例如，`class_type`）并在类中 `tag` 相应的值（例如，`ClassA`）。当使用 `fromdict` 时，解析器使用此元数据来确定如何处理字典对象！ 🔥🔥

```py
class_d_from_dict = fromdict(ClassD, asdict(instance_d))
print(class_d_from_dict)
```

*输出：*

```py
ClassD(attr7=[ClassC(attr5=5, attr6=6)],
        attr8=ClassA(attr1=1, attr2=<AttrType.TYPE2: 'type2'>))
```

* * *

## 结论

在这篇文章中，我们讨论了使用 *dataclasses* 包来创建 Python 类，这允许我们通过几行代码自动将功能集成到我们的类中，使我们的 Python 代码更简洁、认知复杂度更低。我们还研究了使用 *dataclass wizard* 包为我们的数据类对象添加额外功能和超级能力，而无需为序列化复杂数据对象以进行进一步存储而添加额外的代码行。我们看到了如何在不牺牲代码的灵活性和可读性的情况下实现不同的面向对象编程模式，同时保持 Python 编程的支柱。

**如果您喜欢我的文章，请关注我在[Medium](https://medium.com/@jodhernandezbemj)上的账号，以获取更多引人深思的内容** 🚀 **…**

> [**每当 Jose D. Hernandez-Betancur 发布文章时，都会收到电子邮件**](https://medium.com/@jodhernandezbemj/subscribe)
