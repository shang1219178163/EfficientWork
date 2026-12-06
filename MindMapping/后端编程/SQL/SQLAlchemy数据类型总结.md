# SQLAlchemy 数据类型总结

SQLAlchemy 通过 `mapped_column()` 定义 ORM 字段，使用 `default` 设置 Python 层默认值，使用 `server_default` 设置数据库层默认值。

## 1. 默认值概念

| 参数 | 作用 | 生效位置 |
| --- | --- | --- |
| `default` | Python 层默认值 | SQLAlchemy ORM |
| `server_default` | 数据库默认值 | 数据库 |
| `nullable` | 是否允许 NULL | 数据库 |
| `primary_key` | 是否为主键 | 数据库 |
| `unique` | 是否唯一 | 数据库 |
| `index` | 是否创建索引 | 数据库 |

示例：

```python
name: Mapped[str] = mapped_column(
    String(50),
    default="张三",
    server_default=text("'张三'"),
    nullable=False,
)
```

- `default`：ORM 插入数据时使用。
- `server_default`：数据库执行 INSERT 时使用。
- 两者同时设置，可以兼顾 ORM 和数据库直接写入。

## 2. 整数类型

| 类型 | Python 类型 | MySQL 类型 | 默认值 | 数据库默认值 |
| --- | --- | --- | --- | --- |
| `SmallInteger` | `int` | SMALLINT | `0` | `text("0")` |
| `Integer` | `int` | INT | `0` | `text("0")` |
| `BigInteger` | `int` | BIGINT | `0` | `text("0")` |

示例：

```python
from sqlalchemy import Integer, BigInteger, SmallInteger, text
from sqlalchemy.orm import Mapped, mapped_column

age: Mapped[int] = mapped_column(
    Integer,
    default=0,
    server_default=text("0"),
    nullable=False,
)

view_count: Mapped[int] = mapped_column(
    BigInteger,
    default=0,
    server_default=text("0"),
    nullable=False,
)

status: Mapped[int] = mapped_column(
    SmallInteger,
    default=1,
    server_default=text("1"),
    nullable=False,
)
```

## 3. 浮点与精确数值类型

| 类型 | Python 类型 | MySQL 类型 | 默认值 | 数据库默认值 |
| --- | --- | --- | --- | --- |
| `Float` | `float` | FLOAT | `0.0` | `text("0")` |
| `Double` | `float` | DOUBLE | `0.0` | `text("0")` |
| `Numeric(10, 2)` | `Decimal` | DECIMAL(10,2) | `Decimal("0.00")` | `text("0.00")` |

示例：

```python
from decimal import Decimal
from sqlalchemy import Float, Double, Numeric

score: Mapped[float] = mapped_column(
    Float,
    default=0.0,
    server_default=text("0"),
    nullable=False,
)

price: Mapped[Decimal] = mapped_column(
    Numeric(10, 2),
    default=Decimal("0.00"),
    server_default=text("0.00"),
    nullable=False,
)
```

**建议：金额、价格、交易金额优先使用 `Numeric`，避免浮点精度问题。**

## 4. 字符串类型

| 类型 | Python 类型 | MySQL 类型 | 默认值 | 数据库默认值 |
| --- | --- | --- | --- | --- |
| `String(50)` | `str` | VARCHAR(50) | `""` | `text("''")` |
| `Text` | `str` | TEXT | `""` | `text("''")` |
| `Unicode(50)` | `str` | VARCHAR(50) | `""` | `text("''")` |
| `Enum` | `str` / Enum | ENUM | `"pending"` | `text("'pending'")` |

示例：

```python
from sqlalchemy import String, Text, Enum

name: Mapped[str] = mapped_column(
    String(50),
    default="",
    server_default=text("''"),
    nullable=False,
)

description: Mapped[str] = mapped_column(
    Text,
    default="",
    server_default=text("''"),
    nullable=False,
)
```

## 5. 布尔类型

| 类型 | Python 类型 | MySQL 类型 | 默认值 | 数据库默认值 |
| --- | --- | --- | --- | --- |
| `Boolean` | `bool` | TINYINT(1) | `False` | `text("0")` |
| `Boolean` | `bool` | TINYINT(1) | `True` | `text("1")` |

示例：

```python
from sqlalchemy import Boolean

is_active: Mapped[bool] = mapped_column(
    Boolean,
    default=True,
    server_default=text("1"),
    nullable=False,
)

is_deleted: Mapped[bool] = mapped_column(
    Boolean,
    default=False,
    server_default=text("0"),
    nullable=False,
)
```

注意：MySQL 的 `BOOLEAN` 实际上是 `TINYINT(1)` 的别名，并非严格限制只能存储 0 和 1。

## 6. 日期与时间类型

| 类型 | Python 类型 | MySQL 类型 | 默认值 | 数据库默认值 |
| --- | --- | --- | --- | --- |
| `Date` | `date` | DATE | `date.today` | 不建议固定值 |
| `Time` | `time` | TIME | `datetime.now` 等 | 不建议固定值 |
| `DateTime` | `datetime` | DATETIME | `datetime.now` | `func.now()` |
| `TIMESTAMP` | `datetime` | TIMESTAMP | `datetime.now` | `func.now()` |

示例：

```python
from datetime import datetime, date
from sqlalchemy import Date, Time, DateTime, func

birthday: Mapped[date | None] = mapped_column(
    Date,
    nullable=True,
)

create_time: Mapped[datetime] = mapped_column(
    DateTime,
    default=datetime.now,
    server_default=func.now(),
    nullable=False,
)

update_time: Mapped[datetime] = mapped_column(
    DateTime,
    default=datetime.now,
    server_default=func.now(),
    onupdate=datetime.now,
    nullable=False,
)
```

如果需要数据库自动更新 `update_time`，MySQL 可以使用：

```python
from sqlalchemy import FetchedValue

update_time: Mapped[datetime] = mapped_column(
    DateTime,
    default=datetime.now,
    server_default=func.now(),
    onupdate=func.now(),
    server_onupdate=FetchedValue(),
    nullable=False,
)
```

其中，`onupdate` 是 SQLAlchemy 层更新行为，`server_onupdate` 本身不一定生成 MySQL 的 `ON UPDATE CURRENT_TIMESTAMP` DDL。需要数据库自动更新时，应通过 MySQL 原生 DDL 或 Alembic 显式配置。

## 7. 二进制类型

| 类型 | Python 类型 | MySQL 类型 | 默认值 | 数据库默认值 |
| --- | --- | --- | --- | --- |
| `LargeBinary` | `bytes` | BLOB | `b""` | 不建议设置 |
| `BINARY(16)` | `bytes` | BINARY(16) | 不建议设置 | 不建议设置 |
| `VARBINARY(255)` | `bytes` | VARBINARY(255) | 不建议设置 | 不建议设置 |

示例：

```python
from sqlalchemy import LargeBinary

file_data: Mapped[bytes | None] = mapped_column(
    LargeBinary,
    nullable=True,
)
```

二进制字段通常用于存储文件内容、加密数据等，不建议设置空二进制默认值。

## 8. JSON 类型

| 类型 | Python 类型 | MySQL 类型 | 默认值 | 数据库默认值 |
| --- | --- | --- | --- | --- |
| `JSON` | `dict` / `list` | JSON | `dict` | 不建议设置 |
| `JSON` | `dict` / `list` | JSON | `list` | 不建议设置 |

示例：

```python
from typing import Any
from sqlalchemy import JSON

extra: Mapped[dict[str, Any]] = mapped_column(
    JSON,
    default=dict,
    nullable=False,
)

tags: Mapped[list[str]] = mapped_column(
    JSON,
    default=list,
    nullable=False,
)
```

**注意：使用 `default=dict`，不要使用 `default={}`，避免多个 ORM 实例共享同一个可变对象。**

## 9. 常见字段类型完整示例

适用于 FastAPI + SQLAlchemy 2.x + MySQL：

```python
from datetime import datetime
from decimal import Decimal
from typing import Any

from sqlalchemy import BigInteger, Boolean, DateTime, JSON, Numeric, String, Text, func, text
from sqlalchemy.orm import Mapped, mapped_column


class ExampleModel(Base):
    name: Mapped[str] = mapped_column(
        String(100),
        default="",
        server_default=text("''"),
        nullable=False,
    )

    # 文本
    description: Mapped[str] = mapped_column(
        Text,
        default="",
        server_default=text("''"),
        nullable=False,
    )

    # 整数
    stock: Mapped[int] = mapped_column(
        BigInteger,
        default=0,
        server_default=text("0"),
        nullable=False,
    )

    # 金额
    price: Mapped[Decimal] = mapped_column(
        Numeric(10, 2),
        default=Decimal("0.00"),
        server_default=text("0.00"),
        nullable=False,
    )

    # 布尔
    is_active: Mapped[bool] = mapped_column(
        Boolean,
        default=True,
        server_default=text("1"),
        nullable=False,
    )

    # JSON
    extra: Mapped[dict[str, Any]] = mapped_column(
        JSON,
        default=dict,
        nullable=False,
    )

    # 创建时间
    create_time: Mapped[datetime] = mapped_column(
        DateTime,
        default=datetime.now,
        server_default=func.now(),
        nullable=False,
    )

    # 更新时间
    update_time: Mapped[datetime] = mapped_column(
        DateTime,
        default=datetime.now,
        server_default=func.now(),
        onupdate=func.now(),
        nullable=False,
    )
```

## 10. 最佳实践总结

| 场景 | 推荐类型 |
| --- | --- |
| 主键 ID | `BigInteger` |
| 数量、年龄 | `Integer` |
| 状态码 | `SmallInteger` |
| 金额、价格 | `Numeric(10, 2)` |
| 普通字符串 | `String(n)` |
| 长文本 | `Text` |
| 开关状态 | `Boolean` |
| 出生日期 | `Date` |
| 创建时间 | `DateTime` |
| 更新时间 | `DateTime` |
| JSON 扩展数据 | `JSON` |
| 文件二进制 | `LargeBinary` |

**三个重要原则：**

1. `default`：SQLAlchemy ORM 层默认值。
2. `server_default`：数据库层默认值，支持非 ORM 写入。
3. `nullable=False`：不允许数据库字段存储 NULL。

**一句话总结：SQLAlchemy 数据类型负责 Python 与数据库类型映射，default 负责 ORM 默认值，server_default 负责数据库默认值，nullable 负责控制字段是否允许为空。**
