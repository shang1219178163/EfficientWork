# SQLAlchemy 布尔字段类型总结

## 1. Boolean 类型

SQLAlchemy 使用 `Boolean` 表示布尔类型，对应 Python 的 `bool`。

```python
from sqlalchemy import Boolean
from sqlalchemy.orm import Mapped, mapped_column

class User(Base):
    __tablename__ = "user"

    id: Mapped[int] = mapped_column(primary_key=True)
    is_active: Mapped[bool] = mapped_column(
        Boolean,
        nullable=False,
        default=True,
        server_default=text("1"),
        comment="是否启用",
    )
```

| 参数 | 作用 |
| --- | --- |
| `Boolean` | 布尔字段类型 |
| `default=True` | Python 层默认值 |
| `server_default=text("1")` | 数据库层默认值 |
| `nullable=False` | 不允许 NULL |
| `nullable=True` | 允许 NULL |

## 2. 默认值设置

### Python 层默认值

```python
is_active: Mapped[bool] = mapped_column(
    Boolean,
    default=True,
)
```

通过 SQLAlchemy ORM 插入数据时生效。

### 数据库层默认值

```python
from sqlalchemy import text

is_active: Mapped[bool] = mapped_column(
    Boolean,
    nullable=False,
    server_default=text("1"),
)
```

通过数据库自身执行 INSERT 时也能生效。

`server_default` 会写进建表的 DDL，上面的字段编译到 MySQL 就是：

```sql
is_active BOOL NOT NULL DEFAULT 1
```

所以即使是绕过 ORM、直接用 SQL 插入：

```sql
INSERT INTO user (name) VALUES ('张三');   -- is_active 自动为 1（True）
```

也会拿到数据库给的默认值。

**为什么写 `text("1")`，而不是 `1` 或 `"1"`？**

`server_default` 要的是"写进 DDL 的默认值子句"，不是 Python 值：

| 写法 | 生成的 DDL | 说明 |
| --- | --- | --- |
| `server_default=text("1")` | `DEFAULT 1` | ✅ 推荐，原始 SQL 片段 |
| `server_default=text("0")` | `DEFAULT 0` | ✅ 表示 False |
| `server_default="1"` | `DEFAULT '1'` | 字符串字面量，MySQL 会隐式转换 |
| `server_default=1` | — | ❌ 报错，只接受 `str` / `ClauseElement` |

`text()` 是 SQLAlchemy 的"原始 SQL 片段"构造器，用来区分 **SQL 代码**和 **SQL 字面量**。布尔值在 MySQL 里最终就是 `0` / `1`，所以默认值写 `text("0")` 或 `text("1")`；如果更想表达布尔语义，也可以写 `server_default=false()`（需要 `from sqlalchemy import false`），渲染出来是 `DEFAULT false`，效果同样是 0。

**验证数据库默认值：**

```sql
SHOW COLUMNS FROM user LIKE 'is_active';
-- is_active | tinyint(1) | NO | | 1 |
```

最后那一列 `Default` 就是数据库层面的默认值，`1` 对应 True，`0` 对应 False。

**常见坑：只写 `default` 不写 `server_default`**

`default=True` 只在 SQLAlchemy ORM 插入时生效，数据库列本身没有任何默认值。此时如果纯 SQL 插入、或其它服务写这张表，`NOT NULL` 且无默认值会直接报错。所以布尔字段建议两者都写。

**已有表补充默认值（Alembic）**

表已经存在时，改模型不会自动生效，需要生成迁移：

```python
op.alter_column(
    "user",
    "is_active",
    existing_type=sa.Boolean(),
    server_default=sa.text("1"),
    existing_nullable=False,
)
```

### 同时设置（推荐）

```python
is_active: Mapped[bool] = mapped_column(
    Boolean,
    default=True,
    server_default=text("1"),
    nullable=False,
)
```

## 3. MySQL 中的布尔类型

MySQL 没有独立的 BOOLEAN 存储类型。

```sql
BOOLEAN
```

实际上等价于：

```sql
TINYINT(1)
```

常见存储值：

| 值 | 含义 |
| --- | --- |
| `0` | False |
| `1` | True |
| `NULL` | 未设置 |

注意：MySQL 的 `BOOLEAN` 并不强制只能存储 `0` 和 `1`，需要严格限制时可以增加 `CHECK` 约束。

## 4. 布尔字段查询

### 查询为 True

```python
stmt = select(User).where(User.is_active.is_(True))
```

### 查询为 False

```python
stmt = select(User).where(User.is_active.is_(False))
```

### 查询为 NULL

```python
stmt = select(User).where(User.is_active.is_(None))
```

### 查询非 NULL

```python
stmt = select(User).where(User.is_active.is_not(None))
```

也可以使用：

```python
stmt = select(User).where(User.is_active == True)
```

但推荐使用 `.is_(True)` 和 `.is_(False)`，语义更加明确。

## 5. 常见业务字段命名

| 字段 | 含义 | 默认值 |
| --- | --- | --- |
| `is_active` | 是否启用 | True |
| `is_deleted` | 是否删除 | False |
| `is_verified` | 是否验证 | False |
| `is_admin` | 是否管理员 | False |
| `is_visible` | 是否可见 | True |
| `is_published` | 是否发布 | False |
| `is_locked` | 是否锁定 | False |

推荐使用 `is_` 前缀，增强字段可读性。

## 6. 最佳实践

商业项目推荐：

```python
is_enabled: Mapped[bool] = mapped_column(
    Boolean,
    nullable=False,
    default=True,
    server_default=text("1"),
    comment="是否启用",
)
```

注意事项：

1. 优先使用 Python `bool`，不要直接使用 `int` 表示布尔字段。
2. 非空布尔字段建议设置 `nullable=False`。
3. 同时设置 `default` 和 `server_default`，兼顾 ORM 与数据库写入。
4. MySQL 中布尔类型实际使用 `TINYINT(1)`。
5. 如果业务存在第三种状态（未知、未审核等），考虑使用可空字段或 `Enum`。

**一句话总结：SQLAlchemy 使用 `Boolean` 定义布尔字段，Python 层使用 `default`，数据库层使用 `server_default`，通过 `nullable` 控制是否允许 NULL。**
