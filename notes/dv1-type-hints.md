---
title: 数据校验 · 类型提示
tags: [数据校验, Python, 类型提示, 静态类型, Literal, StrEnum, Decimal, TypedDict, dataclass]
subtitle: 第一节 · 静态类型检查 + 运行时数据校验
---

# 数据校验

## Python 类型提示

Python 解释器在运行时不会因为类型提示不符合而强制报错

类型提示的目的是提高代码可读性，方便维护

### 语法

```python
name: str = "kyle"                # 变量名: 类型
def add(a: int, b: int):          # 函数参数类型提示
def add(a: int, b: int) -> int:   # 返回值类型提示
```

### 容器类型提示

**list**

```python
numbers: list[int] = [1, 2, 3]
```

**dict**

```python
scores: dict[str, int] = {
    "Tom": 90,
    "Alice": 95
}
```

**set**

```python
numbers: set[int] = {1, 2, 3}
```

**tuple**

定长异构：长度固定，每个位置类型可以不同，位置和类型是一一对应

```python
location: tuple[float, float] = (31.23, 121.47)
dish_info: tuple[int, str, bool] = (101, "宫保鸡丁", True)
```

变长同构：长度不固定，但所有元素类型必须一样

```python
numbers: tuple[int, ...] = (1, 2, 3, 4, 5)
```

### Optional

```python
def validate_user(username: str) -> tuple[bool, str | None]:
```

函数返回一个长度为 2 的定长异构元组，第1个元素必须是bool，第2个元素是str或者None都行

## 业务约束型类型

对于真实业务，为规范和统一，不能随便传字符串，只能传指定的几个固定值

### Literal 轻量级白名单

```python
from typing import Literal

def set_delivery_mode(mode: Literal["delivery", "pickup"]) -> None:
    print(f"配送方式：{mode}")

set_delivery_mode("delivery")  # ✅ 合法
set_delivery_mode("takeout")   # ❌ Pyright 会立刻标红报错
```

适用场景：选项只有 2~3 个，只在局部一两个函数里用，图省事

### StrEnum

把这组固定值集中收拢到一个类里管理，同时兼具枚举的规范性和字符串的便利性

```python
from enum import StrEnum

class OrderStatus(StrEnum):
    PENDING = "pending"       # 待支付
    PREPARING = "preparing"   # 备餐中
    DELIVERING = "delivering" # 配送中
    COMPLETED = "completed"   # 已完成

# 1. 写代码时敲 OrderStatus. 编辑器会自动提示所有状态，绝不会拼错
current_status: OrderStatus = OrderStatus.PENDING

# 2. 它本身就是字符串！可以直接拿来比较、拼接、转 JSON
print(current_status == "pending")      # True
print(f"订单状态: {current_status}")     # 输出: 订单状态: pending
```

适用场景：核心业务状态，多处复用，需要集中管理

### Decimal

金融/价格计算，真实业务绝不能用 float 存金额，会有精度误差，用Decimal，Decimal会把传入的字符串解析为小数

```python
from decimal import Decimal

dish_price: Decimal = Decimal("18.50")
discount: Decimal = Decimal("3.00")
pay_amount: Decimal = dish_price - discount  # 精确等于 Decimal("15.50")
```

## TypedDict 与 dataclass · 结构化静态类型

### TypedDict

用于给字典声明固定的键以及每个键对应的值类型，适用场景：处理固定结构的轻量字典

```python
from typing import TypedDict

class User(TypedDict):
    id: int
    name: str

u: User = {"id": 1, "name": "kyle"}
```

给字典u做类型声明

### dataclass

对自定义类做类型提示时使用

`@dataclass` 装饰器，Python 会自动根据类型提示生成 `__init__`（初始化），`__repr__`（打印显示），`__eq__`（== 比较）

```python
from dataclasses import dataclass

# dataclass 写法：只需要写字段和类型提示，极度清爽
@dataclass
class DishItem:
    name: str
    price: int      # 单位：分
    count: int = 1  # 支持默认值

    def subtotal(self) -> int:
        return self.price * self.count


item = DishItem(name="宫保鸡丁", price=2800, count=2)
print(item.name)
print(item.subtotal())
print(item)
```
