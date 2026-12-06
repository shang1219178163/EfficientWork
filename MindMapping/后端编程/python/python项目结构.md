#
python项目结构

```python
project/
├── app/
│   ├── __init__.py
│   ├── main.py
│   │
│   ├── db/                     # 数据库基础设施
│   │   ├── __init__.py
│   │   ├── database.py         # Engine、SessionLocal,数据库依赖
│   │   └── base.py             # ORM DeclarativeBase
│   │
│   ├── models/                 # SQLAlchemy ORM 模型
│   │   ├── __init__.py
│   │
│   ├── schemas/                # Pydantic 数据模型
│   │   ├── __init__.py
│   │
│   ├── routers/                # API 路由
│   │   ├── __init__.py
│   │
│   ├── services/               # 业务逻辑
│   │   ├── __init__.py
│   │
│   └── utils/                  # 通用工具
│       └── __init__.py
│
├── alembic/                    # 数据库迁移
├── tests/                      # 测试
├── alembic.ini
├── docs/                      # 文档
├── pyproject.toml
└── README.md
```