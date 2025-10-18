# Pydantic V2 的验证

> 原文：[`towardsdatascience.com/validations-in-pydantic-v2-15bcbb39a98b`](https://towardsdatascience.com/validations-in-pydantic-v2-15bcbb39a98b)

Pydantic 是 Python 中**最佳**的数据验证库，与 FastAPI、类、数据类和函数无缝集成。数据验证指的是验证输入字段是否为适当的数据类型（在非严格模式下自动执行数据转换），为输入字段施加简单的数字或字符限制，甚至施加自定义和复杂的约束。

对于较大的类和更多需要验证的字段，以及验证能够处理和修改原始输入的情况，了解**不同类型的验证器**及其在执行中的**优先级顺序**非常重要。

本文将讨论 Pydantic 提供的不同类型的验证以及不同类型验证的优先级顺序，并通过代码示例进行说明，这些内容在 Pydantic 的文档中并未详细阐述。重点将放在类的验证上，也称为 `BaseModel`。

### 目录

+   [验证类型](https://medium.com/p/15bcbb39a98b/#d692)

+   [使用字段函数进行验证](https://medium.com/p/15bcbb39a98b/#6a8b)

+   [使用注解类型进行验证](https://medium.com/p/15bcbb39a98b/#6c2b)

+   [使用字段验证器进行验证](https://medium.com/p/15bcbb39a98b/#d28b)

+   [使用模型验证器进行验证](https://medium.com/p/15bcbb39a98b/#1321)

+   [奖励：与 computed_field 一起使用](https://medium.com/p/15bcbb39a98b/#ddfe)

* * *

## 验证类型

> 验证的前、后、平面和包装模式

Pydantic 对参数执行内部解析和验证，例如执行数据转换。用户定义的验证可以在 Pydantic 的验证之前或之后运行。

### 在验证器之前

+   使用 `BeforeValidator` 或 `mode="before"`

+   在 Pydantic 的内部解析和验证之前运行

+   灵活：可以修改原始输入

+   类型安全度较低：必须处理原始输入

### 验证器之后

+   使用 `AfterValidator` 或 `mode="after"`

+   在 Pydantic 的内部解析和验证之后运行

+   更类型安全：更容易实现

### 平面验证器

+   使用 `PlainValidator` 或 `mode="plain"`

+   与 before 验证器类似，但**立即终止验证**；之后没有验证器（甚至不是 Pydantic 的验证）可以运行

### 包装验证器

+   使用 `WrapValidator` 或 `mode="wrap"`

+   能够在 Pydantic 和其他验证器之前或之后运行代码，甚至可以立即终止验证

+   灵活：最灵活的验证器

验证器可以堆叠并按顺序运行，这使得**优先级顺序**很重要。在接下来的章节中，将演示 before、after、wrap 和 plain 验证器的优先级顺序。

* * *

## 使用字段函数进行验证

> 执行数据类型验证并添加元数据

字段是 Pydantic 内部解析和验证参数的一部分。它执行简单和基本的验证，并且还可以向模型的字段添加元数据。

一些（非详尽）验证包括：

+   **数值**: `gt`, `lt`, `ge`, `le` 用于大于、小于、大于等于或小于等于约束

+   **字符串**: `min_length`, `max_length`, `pattern` 用于字符串长度和正则表达式模式约束

+   **十进制**: `max_digits`, `decimal_places` 用于十进制约束

### 代码演示

```py
import pytest
from pydantic import BaseModel, ValidationError
from pydantic.fields import Field
from typing_extensions import Annotated

class SampleFieldClass(BaseModel):
    number: Annotated[int, Field(description="positive number", ge=0)]

# Initialising class
SampleFieldClass(number=0)

with pytest.raises(ValidationError):
    SampleFieldClass(number=-1)
```

## 使用 Annotated 类型进行验证

> 对数据类型进行验证并添加更多验证器

在上述代码演示中，我们看到了如何将 `Field` 类与 `Annotated` 一起使用。Annotated 可以接受更多参数 - 特别是第一部分中讨论的 Before、After、Wrap 和 Plain 验证器。

**何时使用**: 将验证绑定到数据类型（而不是 Field 或 Model）

### 优先级顺序

在排序验证器时，代码以自上而下的方式读取验证，但在顶部插入 before 和 plain 验证器，在底部插入验证器，并将验证器作为三明治包裹。

例如，定义 `before validator 1 -> before validator 2` 将第二个 before 验证器插入上方并按 `2 -> 1` 的顺序运行。而定义 `after validator 1 -> after validator 2` 将第二个 after 验证器插入下方并按 `1 -> 2` 的顺序运行。

### 代码演示

在下面的代码演示中，我们定义了 before、after、wrap 和 plain 验证器。然后我们以不同的顺序使用它们，即 `before -> after -> wrap`、`before -> wrap -> after` 等，以查看优先级顺序。

```py
from typing import Any

from pydantic import BaseModel, ValidationInfo, ValidatorFunctionWrapHandler
from pydantic.functional_validators import (
    AfterValidator,
    BeforeValidator,
    PlainValidator,
    WrapValidator,
)
from typing_extensions import Annotated

# Validators
def wrap_validator(
    v: Any, handler: ValidatorFunctionWrapHandler, info: ValidationInfo
) -> Any:
    print(f"Before wrap validation with info {info}")
    handler(v)
    print(f"After wrap validation with info {info}")
    return v

def before_validator1(v: Any, info: ValidationInfo):
    print(f"Run before-validator1 with info {info}")
    return v

def before_validator2(v: Any, info: ValidationInfo):
    print(f"Run before-validator2 with info {info}")
    return v

def after_validator1(v: Any, info: ValidationInfo):
    print(f"Run after-validator1 with info {info}")
    return v

def after_validator2(v: Any, info: ValidationInfo):
    print(f"Run after-validator2 with info {info}")
    return v

def plain_validator(v: Any, info: ValidationInfo):
    print(f"Run plain-validator with info {info}")
    return v

# Using validators in class (note the order of precedence!)
class SampleModelBeforeAfter(BaseModel):
    number: Annotated[
        int,
        BeforeValidator(before_validator1),
        BeforeValidator(before_validator2),
        AfterValidator(after_validator1),
        AfterValidator(after_validator2),
    ]

class SampleModelAfterBefore(BaseModel):
    number: Annotated[
        int,
        AfterValidator(after_validator1),
        AfterValidator(after_validator2),
        BeforeValidator(before_validator1),
        BeforeValidator(before_validator2),
    ]

class SampleModelWrapBeforeAfter(BaseModel):
    number: Annotated[
        int,
        WrapValidator(wrap_validator),
        BeforeValidator(before_validator1),
        AfterValidator(after_validator1),
    ]

class SampleModelBeforeWrapAfter(BaseModel):
    number: Annotated[
        int,
        BeforeValidator(before_validator1),
        WrapValidator(wrap_validator),
        AfterValidator(after_validator1),
    ]

class SampleModelBeforeAfterWrap(BaseModel):
    number: Annotated[
        int,
        BeforeValidator(before_validator1),
        AfterValidator(after_validator1),
        WrapValidator(wrap_validator),
    ]

class SampleModelBeforeAfterPlainWrap(BaseModel):
    number: Annotated[
        int,
        BeforeValidator(before_validator1),
        AfterValidator(after_validator1),
        PlainValidator(plain_validator),
        WrapValidator(wrap_validator),
    ]

# Initialising class
SampleModelBeforeAfter(number=5)  # Before2 -> Before1 -> After1 -> After2
SampleModelAfterBefore(number=5)  # Before2 -> Before1 -> After1 -> After2
SampleModelWrapBeforeAfter(number=5)  # Before1 -> Wrap (before) -> Wrap (after) -> After
SampleModelBeforeWrapAfter(number=5)  # Wrap (before) -> Before -> Wrap (after) -> After
SampleModelBeforeAfterWrap(number=5)  # Wrap (before) -> Before -> After -> Wrap (after)
SampleModelBeforeAfterPlainWrap(number=5)  # Wrap (before) -> Plain -> Wrap (after)
```

* * *

## 使用字段验证器进行验证

> 对字段进行验证并能够重用验证器

字段验证器类似于 Annotated，在意义上是它仅对模型的一个字段进行验证。这需要定义一个函数并指定要验证的字段名称。定义函数允许在需要时进行代码重用。

**何时使用**: 将验证绑定到 Field

**如何使用**: 作为类方法实现

### 优先级顺序

在一个字段内部，Pydantic 的内部验证在字段验证器装饰器方法之前执行，除非指定 `mode="before"`。类似于 Annotated 的优先级顺序，类方法以自上而下的方式读取，`mode="before"` 类方法插入调用堆栈的顶部，而 `mode="after"` 方法插入调用堆栈的底部。默认情况下，如果没有指定，则为 `mode="after"`。

在不同字段之间，模型字段按照定义的顺序进行验证。

### 代码演示

在下面的代码演示中，我们定义了 before 和 after 验证器。我们还有多个字段要验证，以查看不同字段之间以及同一字段内的优先级顺序。

```py
import pytest
from pydantic import BaseModel, ValidationError
from pydantic.fields import Field
from pydantic.functional_validators import field_validator
from typing_extensions import Annotated

class SampleModelFieldValidator(BaseModel):
    number: Annotated[int, Field(ge=-1)]
    id: str

    @field_validator("id")  # mode="after" by default
    @classmethod
    def validate_id_after(cls, v: str):
        print("validate_id_after")
        return v

    @field_validator("number", mode="before")
    @classmethod
    def validate_number_before1(cls, v: int):
        print("validate_number_before1")
        return v

    @field_validator("number", mode="before")
    @classmethod
    def validate_number_before2(cls, v: int):
        print("validate_number_before2")
        return v

    @field_validator("number")  # mode="after" by default
    @classmethod
    def validate_number_after1(cls, v: int):
        print("validate_number_after1")
        if v < 0:
            raise ValueError("Number should be positive")
        return v

    @field_validator("number", mode="after")
    @classmethod
    def validate_number_after2(cls, v: int):
        print("validate_number_after2")
        return v

SampleModelFieldValidator(number=5, id="abc")
"""
validate_number_before2
validate_number_before1
(internal validation for number happens here)
validate_number_after1
validate_number_after2
(internal validation for id happens here)
validate_id_after
"""

with pytest.raises(ValidationError):
    SampleModelFieldValidator(number=-2, id="abc")
    # Stops at internal validation
    # Input should be greater than or equal to -1
```

* * *

## 使用模型验证器进行验证

> 对多个字段进行验证

与仅验证模型中单个字段的字段验证器不同，模型验证器可以验证**整个模型数据**（所有字段！）。

**何时使用**：将验证绑定到多个字段

**如何使用**：在`mode="before"`中，它被实现为一个**类方法**，数据作为字典传入，将所有字段映射到它们的原始值。在`mode="after"`中，它被实现为一个**实例方法**，其中所有字段已经映射到`self`变量。

### 优先级顺序

模型验证器充当所有字段验证器之间的三明治，其中`mode="before"`在所有字段验证器之前执行，而`mode="after"`在所有字段验证器之后执行。

### 代码演示

在下面的代码演示中，我们定义字段验证器和模型验证器以查看优先级顺序。

```py
from typing import Any

from pydantic import BaseModel
from pydantic.functional_validators import field_validator, model_validator
from typing_extensions import Self

class SampleModelModelValidator(BaseModel):
    number: int

    @field_validator("number", mode="before")
    @classmethod
    def validate_number_before(cls, v: int):
        print("validate_number_before")
        return v

    @field_validator("number", mode="after")
    @classmethod
    def validate_number_after(cls, v: int):
        print("validate_number_after")
        return v

    @model_validator(mode="before")
    @classmethod
    def validate_model_before(cls, data: Any) -> Any:
        print("validate_model_before", data)
        return data

    @model_validator(mode="after")
    def validate_model_after(self) -> Self:
        print("validate_model_after", {"number": self.number})
        return self

SampleModelModelValidator(number=5)
"""
validate_model_before {'number': 5}
validate_number_before
validate_number_after
validate_model_after {'number': 5}
"""
```

* * *

## 奖励：与 computed_field 一起使用

> 计算字段的验证优先级顺序

计算字段用于创建新的派生字段，而无需显式定义它们。计算字段与验证无关，并且无法在计算字段上使用字段验证器和模型验证器执行验证。

### 优先级顺序

所有字段验证和模型验证完成后，才会计算字段。

### 代码演示

在下面的代码演示中，我们定义计算字段、字段验证器和模型验证器以查看优先级顺序。

```py
from typing import Any

from pydantic import BaseModel
from pydantic.fields import computed_field
from pydantic.functional_validators import field_validator, model_validator
from typing_extensions import Self

class SampleModelComputedField(BaseModel):
    number: int
    id: str

    @field_validator("id", mode="after")
    @classmethod
    def validate_id_after(cls, v: int):
        print("validate_id_after")
        return v

    @field_validator("number", mode="before")
    @classmethod
    def validate_number_before(cls, v: int):
        print("validate_number_before")
        return v

    @field_validator("number", mode="after")
    @classmethod
    def validate_number_after(cls, v: int):
        print("validate_number_after")
        return v

    @model_validator(mode="before")
    @classmethod
    def validate_model_before(cls, data: Any) -> Any:
        print("validate_model_before", data)
        return data

    @model_validator(mode="after")
    def validate_model_after(self) -> Self:
        print("validate_model_after", {"number": self.number, "id": self.id})
        return self

    @computed_field
    def uuid(self) -> str:
        print("Create uuid")
        return f"{self.id}{self.number}"

_ = SampleModelComputedField(number=5, id="abc")
"""
validate_model_before {'number': 5, 'id': 'abc'}
validate_number_before
validate_number_after
validate_id_after
validate_model_after {'number': 5, 'id': 'abc'}
Create uuid
"""
```

* * *

使用 Pydantic 进行数据验证可以使代码库更干净，无需在函数内显式执行验证，并且可以在函数实例化时进行验证——甚至在代码“进入”函数之前！

希望您已经对 Pydantic 中可用的不同验证及其执行方式有了更好的理解。这仅仅是触及表面，数据验证的细微差别还有很多，例如验证子类中的字段、验证类字段的默认值，以及验证数据类、函数等。

* * *

### 相关链接

+   Pydantic 验证器文档：[`docs.pydantic.dev/latest/concepts/validators/`](https://docs.pydantic.dev/latest/concepts/validators/)

+   Pydantic 计算字段文档：[`docs.pydantic.dev/latest/api/pydantic_core_schema`](https://docs.pydantic.dev/latest/api/pydantic_core_schema)
