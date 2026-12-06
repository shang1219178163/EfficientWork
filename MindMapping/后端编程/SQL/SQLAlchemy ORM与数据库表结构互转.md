# SQLAlchemy ORM 与数据库表结构互转

SQLAlchemy 中，ORM 模型和数据库表之间的关系主要包含 **正向映射、反向映射、结构迁移** 三个方向。

## 一、整体流程图

```text
ORM 模型（Python）
  Declarative Model · Base · mapped_column
        │
        │ 正向映射：create_all / Alembic
        ▼
数据库表（SQL）
  Table · Column · Index · Constraint
        │
        │ 反向映射：Reflection / sqlacodegen
        ▼
ORM 模型（Python）
  自动反射类 / 生成 models.py
```

Alembic 负责 ORM 模型与数据库表结构之间的版本差异检测和迁移，不是简单的双向转换工具。

## 二、ORM → 数据库表（正向映射）

通过 Python ORM 模型定义表结构，再创建数据库表。

### 1. 定义 ORM 模型

```python
from sqlalchemy import Integer, String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "user"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True)
    name: Mapped[str] = mapped_column(String(50), nullable=False)
    age: Mapped[int] = mapped_column(Integer, default=18)
```

### 2. 创建数据库表

```python
from sqlalchemy import create_engine

engine = create_engine(
    "mysql+pymysql://root:1234@localhost:3306/test",
    echo=True,
)

Base.metadata.create_all(engine)
```

### 3. 对应生成的 SQL

```sql
CREATE TABLE user (
    id INT NOT NULL AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    age INT,
    PRIMARY KEY (id)
);
```

核心 API：`Base.metadata.create_all(engine)`

## 三、数据库表 → ORM 模型（反向映射）

如果数据库已经存在，可以通过反射（Reflection）获取数据库结构。

### 方式一：运行时反射（Automap）

不生成 Python 文件，在运行时自动生成 ORM 类。

```python
from sqlalchemy import create_engine
from sqlalchemy.ext.automap import automap_base

engine = create_engine(
    "mysql+pymysql://root:1234@localhost:3306/test"
)
Base = automap_base()

# 反射数据库表
Base.prepare(autoload_with=engine)

# 获取 user 表对应的 ORM 类
User = Base.classes.user

# 创建 ORM 实例
user = User(name="Shang", age=18)
print(user)
```

核心 API：`automap_base()` + `Base.prepare()`

特点：

- 不需要手动定义 ORM 类。
- 运行时自动生成映射。
- 不生成独立 Python 源码文件。
- 适合快速访问已有数据库。

### 方式二：反射单张表（Table Reflection）

如果只需要反射单张表，不需要自动生成 ORM 类，可以使用 `Table`。

```python
from sqlalchemy import MetaData, Table, create_engine

engine = create_engine(
    "mysql+pymysql://root:1234@localhost:3306/test"
)
metadata = MetaData()
user_table = Table(
    "user",
    metadata,
    autoload_with=engine,
)
print(user_table.columns.keys())
```

输出：

```text
['id', 'name', 'age']
```

`Table` 反射得到的是表结构对象，不是完整 ORM 模型。

## 四、数据库表 → ORM 文件（逆向代码生成）

使用 `sqlacodegen` 将数据库表结构转换成 Python ORM 代码，生成可维护的 `models.py` 文件。

### 1. 安装

```bash
uv add sqlacodegen
```

### 2. 生成 ORM 模型

```bash
uv run sqlacodegen "mysql+pymysql://root:1234@localhost:3306/test" --outfile models.py
```

### 3. 生成后的模型示例

```python
from sqlalchemy import Integer, String
from sqlalchemy.orm import DeclarativeBase, mapped_column


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "user"

    id = mapped_column(Integer, primary_key=True)
    name = mapped_column(String(50), nullable=False)
    age = mapped_column(Integer)
```

生成的 ORM 文件可以进一步修改、整理，纳入项目正常开发。

核心工具：`sqlacodegen`

## 五、ORM 模型 → 数据库表结构变更（Alembic）

当 ORM 模型发生修改时，需要同步更新数据库表结构。

例如，原来的 ORM：

```python
class User(Base):
    __tablename__ = "user"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50))
```

新增字段：

```python
age: Mapped[int] = mapped_column(Integer, nullable=True)
```

数据库原有表并不会因为修改 Python 代码而自动新增 `age` 字段。

### Alembic 迁移流程

```text
修改 ORM 模型
  models.py
        │
        ▼
生成迁移文件
  alembic revision --autogenerate
        │
        ▼
检查迁移 SQL
  revision 文件 · upgrade / downgrade
        │
        ▼
执行数据库迁移
  alembic upgrade head
```

### 常用命令

```bash
# 初始化迁移环境
uv run alembic init alembic

# 生成迁移文件
uv run alembic revision --autogenerate -m "add user age"

# 执行迁移
uv run alembic upgrade head

# 回滚一个版本
uv run alembic downgrade -1

# 查看迁移历史
uv run alembic history

# 查看当前数据库迁移版本
uv run alembic current
```

注意：`--autogenerate` 生成的是迁移草稿，正式执行前必须检查迁移内容，尤其是删除字段、类型变更和数据迁移。

## 六、核心 API / 工具对照表

| API / 工具                      | 方向         | 功能                     |
| ------------------------------- | ------------ | ------------------------ |
| `Base.metadata`                 | ORM → DB     | 管理 ORM 元数据          |
| `create_all()`                  | ORM → DB     | 创建不存在的表           |
| `drop_all()`                    | ORM → DB     | 删除对应表（危险操作）   |
| `automap_base()`                | DB → ORM     | 创建自动映射基类         |
| `prepare()`                     | DB → ORM     | 反射数据库并生成映射类   |
| `Table(autoload_with=engine)`   | DB → Table   | 反射单张表结构           |
| `sqlacodegen`                   | DB → ORM     | 生成 Python ORM 源码文件 |
| `Alembic`                       | ORM ↔ DB     | 数据库结构迁移、版本管理 |

## 七、项目中如何选择？

- **新项目（ORM → 数据库）**：手动编写 ORM → Alembic 迁移 → 创建及维护数据库。
- **已有数据库项目（数据库 → ORM）**：`sqlacodegen` → 生成 ORM 文件 → 整理模型 → 项目使用。
- **临时查询或动态数据库（运行时反射）**：`automap_base()` → `prepare()` → 直接访问数据库表。

## 八、记忆口诀

> **建表用 `create_all`，反射用 `automap`，逆向生成用 `sqlacodegen`，结构迁移用 `Alembic`。**

注意：ORM 与数据库表之间主要是结构映射，不是数据互转。ORM 实例与数据库中的数据记录之间的增删改查，属于另外一个层面。
