# Alembic 使用总结

## 1. Alembic 是什么？

**Alembic 是 SQLAlchemy 官方提供的数据库迁移工具，用于管理数据库结构的版本变更。**

主要用于：

- 创建、修改、删除数据库表
- 新增、删除、修改字段
- 管理索引、约束、外键
- 数据库版本管理
- 数据库升级与回滚
- 保持开发、测试、生产环境数据库结构一致

> SQLAlchemy 负责 ORM 映射和数据库操作，Alembic 负责数据库结构的迁移与版本管理。

## 2. 安装与初始化

### 安装

```bash
uv add alembic
```

### 初始化

同步项目：

```bash
uv run alembic init alembic
```

异步项目：

```bash
uv run alembic init -t async alembic
```

### 初始化目录结构

```text
project/
├── app/
│   ├── models/
│   ├── core/
│   │   └── database.py
│   └── main.py
├── alembic/
│   ├── env.py
│   ├── script.py.mako
│   └── versions/
├── alembic.ini
└── pyproject.toml
```

| 文件 | 作用 |
| --- | --- |
| `alembic.ini` | Alembic 配置文件 |
| `env.py` | 迁移环境配置、数据库连接、ORM Metadata |
| `script.py.mako` | 迁移文件模板 |
| `versions/` | 存放数据库迁移版本文件 |

## 3. 核心配置

在 `env.py` 中指定 ORM 元数据：

```python
from app.models.base import Base

# 导入所有模型，确保模型注册到 Base.metadata
from app.models.user import User
from app.models.order import Order

target_metadata = Base.metadata
```

关键代码：

```python
target_metadata = Base.metadata
```

Alembic 通过 `Base.metadata` 获取 ORM 表结构，并与数据库现有结构进行比较，实现自动生成迁移。

注意：必须导入所有 ORM 模型，否则 Alembic 可能检测不到部分表。

## 4. 迁移工作流程

```text
修改 SQLAlchemy ORM 模型
        ↓
生成迁移文件
        ↓
检查迁移文件
        ↓
执行数据库迁移
        ↓
更新数据库结构
```

### ① 修改 ORM

例如新增字段：

```python
email: Mapped[str] = mapped_column(String(100))
```

### ② 生成迁移文件

```bash
uv run alembic revision --autogenerate -m "add user email"
```

### ③ 检查迁移文件

检查 `alembic/versions/` 下生成的文件，确认 `upgrade()` 和 `downgrade()` 操作正确。

### ④ 执行迁移

```bash
uv run alembic upgrade head
```

## 5. 迁移文件

每个迁移文件主要包含两个函数：

```python
def upgrade():
    """执行升级操作"""
    pass


def downgrade():
    """执行回滚操作"""
    pass
```

| 方法 | 作用 |
| --- | --- |
| `upgrade()` | 执行数据库结构变更 |
| `downgrade()` | 撤销当前迁移变更 |

常见操作：

```python
# 新增字段
op.add_column("user", sa.Column("age", sa.Integer(), nullable=True))

# 删除字段
op.drop_column("user", "age")

# 修改字段
op.alter_column("user", "name", type_=sa.String(100))

# 创建索引
op.create_index("idx_user_name", "user", ["name"])

# 创建表
op.create_table(
    "article",
    sa.Column("id", sa.Integer(), primary_key=True),
    sa.Column("title", sa.String(100), nullable=False),
)

# 执行 SQL
op.execute("UPDATE user SET age = 18 WHERE age IS NULL")
```

## 6. 迁移版本概念

| 概念 | 含义 |
| --- | --- |
| `revision` | 当前迁移版本 ID |
| `down_revision` | 上一个迁移版本 ID |
| `head` | 最新迁移版本 |
| `heads` | 所有迁移链的最新版本 |
| `base` | 迁移起始版本 |
| `current` | 当前数据库已执行的迁移版本 |

迁移文件通过 `revision` 和 `down_revision` 建立版本依赖关系，而不是单纯按照文件名排序。

## 7. 常用命令

### 迁移生成

```bash
# 创建空迁移文件
uv run alembic revision -m "create user"

# 自动生成迁移文件
uv run alembic revision --autogenerate -m "add user email"
```

### 数据库升级与回滚

```bash
# 升级到最新版本
uv run alembic upgrade head

# 升级一个版本
uv run alembic upgrade +1

# 回滚一个版本
uv run alembic downgrade -1

# 回滚到初始版本
uv run alembic downgrade base
```

### 查看版本状态

```bash
# 当前数据库版本
uv run alembic current

# 迁移历史
uv run alembic history

# 最新迁移版本
uv run alembic heads

# 检查 ORM 与数据库是否存在未生成的迁移
uv run alembic check
```

### 已有数据库接入

```bash
# 仅标记数据库当前版本，不执行实际迁移
uv run alembic stamp head
```

`stamp` 不会创建表或修改字段，使用前需确保数据库结构与对应迁移版本一致。

## 8. Alembic 与 SQLAlchemy 区别

| 对比 | SQLAlchemy | Alembic |
| --- | --- | --- |
| ORM 映射 | ✅ | ❌ |
| 数据库查询 | ✅ | ❌ |
| 数据库连接 | ✅ | 依赖 SQLAlchemy |
| 创建表 | `create_all()` | `upgrade` |
| 修改表结构 | 不负责版本管理 | ✅ |
| 迁移版本管理 | ❌ | ✅ |
| 数据库升级 | ❌ | ✅ |
| 数据库回滚 | ❌ | ✅ |

```python
# SQLAlchemy：根据 Metadata 创建不存在的表
Base.metadata.create_all(engine)
```

```bash
# Alembic：按照迁移版本管理数据库结构
uv run alembic upgrade head
```

## 9. 最佳实践

- 数据库结构变更统一使用 Alembic 管理。
- 迁移文件必须提交 Git。
- `--autogenerate` 生成后必须人工审核。
- 删除字段、修改类型前评估数据丢失风险。
- 编写完整的 `upgrade()` 和 `downgrade()`。
- 开发、测试、生产环境使用统一迁移历史。
- 不建议生产环境启动时自动执行 `create_all()`。
- 多人开发注意迁移冲突及多个 `head` 问题。

## 10. 一句话总结

> **SQLAlchemy 定义数据库模型，Alembic 管理数据库结构变更；修改 ORM 后生成迁移文件，审核后执行 upgrade，实现数据库结构的版本化管理。**
