# 产品修改示例

下面给出基于 **SQLAlchemy 2.0 async + FastAPI** 的完整分层实现，采用方案 A（`merge`），事务边界统一由 service 层的 `async with session.begin()` 管理。

目录结构约定：

```
app/
├── main.py
├── database.py
├── models.py
├── schemas.py
├── repository/
│   └── product_repository.py
├── service/
│   └── product_service.py
└── router/
    └── product_router.py
```

---

## 1. `database.py` — 引擎与会话工厂

```python
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)

DATABASE_URL = "postgresql+asyncpg://user:pass@localhost:5432/mydb"

engine = create_async_engine(DATABASE_URL, echo=False, pool_pre_ping=True)

AsyncSessionLocal = async_sessionmaker(
    bind=engine,
    class_=AsyncSession,
    expire_on_commit=False,   # 关键：commit 后对象仍可用，避免额外 refresh
    autoflush=False,
)


async def get_session() -> AsyncSession:
    """FastAPI 依赖：每个请求一个 session，不在此处 commit。"""
    async with AsyncSessionLocal() as session:
        yield session
```

> `expire_on_commit=False` 很重要：否则 `commit()` 后访问 `merged` 对象属性会触发懒加载，在 async 下会报错。

---

## 2. `models.py` — ORM 模型

```python
from datetime import datetime
from sqlalchemy import DateTime, Numeric, String, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass


class Product(Base):
    __tablename__ = "products"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(128), nullable=False)
    price: Mapped[float] = mapped_column(Numeric(10, 2), nullable=False)
    stock: Mapped[int] = mapped_column(default=0, nullable=False)
    description: Mapped[str | None] = mapped_column(String(512), nullable=True)
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        onupdate=func.now(),   # 服务端自动更新时间
        nullable=False,
    )
```

---

## 3. `schemas.py` — Pydantic 模型（请求/响应）

```python
from datetime import datetime
from pydantic import BaseModel, ConfigDict, Field


class ProductUpdate(BaseModel):
    name: str = Field(..., max_length=128)
    price: float = Field(..., ge=0)
    stock: int = Field(..., ge=0)
    description: str | None = Field(None, max_length=512)


class ProductOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    name: str
    price: float
    stock: int
    description: str | None
    updated_at: datetime
```

---

## 4. `repository/product_repository.py` — 数据访问层

只负责数据操作，**不 commit、不 rollback**，事务交给 service。

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models import Product


class ProductRepository:
    def __init__(self, session: AsyncSession) -> None:
        self.session = session

    async def get(self, product_id: int) -> Product | None:
        return await self.session.get(Product, product_id)

    async def update(self, item: Product) -> Product:
        """按主键 merge，存在则更新，只生成有变化的字段的 UPDATE。"""
        merged = await self.session.merge(item)
        await self.session.flush()   # 让 SQL 立即执行，但不提交
        await self.session.refresh(merged)
        return merged
```

> `merge` 会按主键查找 session 中的对象：若不存在则发 SELECT 再合并；若存在则比较属性，只把有差异的字段写回。对于"传入一个 detached 对象做更新"的场景，这是最省心的写法。

---

## 5. `service/product_service.py` — 业务层（事务边界）

```python
from sqlalchemy.ext.asyncio import AsyncSession

from app.models import Product
from app.repository.product_repository import ProductRepository
from app.schemas import ProductUpdate


class ProductNotFoundError(Exception):
    pass


class ProductService:
    def __init__(self, session: AsyncSession) -> None:
        self.session = session
        self.repo = ProductRepository(session)

    async def update_product(self, product_id: int, payload: ProductUpdate) -> Product:
        # 事务边界：成功自动 commit，异常自动 rollback
        async with self.session.begin():
            existing = await self.repo.get(product_id)
            if existing is None:
                raise ProductNotFoundError(f"Product id={product_id} not found")

            # 1构造待更新的 detached 对象（仅含需要写入的字段）
            detached = Product(id=product_id, **payload.model_dump())

            # 2只写 payload 里出现的字段
            # for field, value in payload.model_dump(exclude_unset=True).items():
            #     setattr(existing, field, value)
            
            # 3模块级常量，明确声明可写字段
            # _UPDATABLE_FIELDS = {"name", "price", "stock", "description"}
            # detached = Product(
            #     id=product_id,
            #     **payload.model_dump(include=_UPDATABLE_FIELDS),
            # )

            merged = await self.repo.update(detached)
            # 在 session 仍打开、对象未过期时转换
            return ProductOut.model_validate(merged)
```

要点：

- `async with self.session.begin()`：**唯一的提交/回滚点**，异常自动 `rollback`。
- 先 `get` 判断存在性，再 `merge`，避免 merge 对不存在的记录悄悄插入（`merge` 在记录不存在时是 **INSERT**，业务上"更新"接口通常不希望这样）。如果你的语义确实允许 upsert，可以去掉 `get`。
- `expire_on_commit=False` 保证 `with` 块退出 commit 后，`merged` 的属性仍可访问。

---

## 6. `router/product_router.py` — 路由层

路由只做参数校验、调用 service、转换响应、映射异常，**不碰事务**。

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_session
from app.schemas import ProductOut, ProductUpdate
from app.service.product_service import ProductNotFoundError, ProductService

router = APIRouter(prefix="/products", tags=["products"])


@router.put("/{product_id}", response_model=ProductOut)
async def update_product(
    product_id: int,
    payload: ProductUpdate,
    session: AsyncSession = Depends(get_session),
):
    service = ProductService(session)
    product = await service.update_product(product_id, payload)
    return product
```

---

## 7. `main.py` — 应用入口

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI

from app.database import engine
from app.models import Base
from app.router.product_router import router as product_router


@asynccontextmanager
async def lifespan(app: FastAPI):
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    await engine.dispose()


app = FastAPI(lifespan=lifespan)
app.include_router(product_router)
```

---

## 调用链一览

```
PUT /products/{id}
  → router.update_product          校验 payload，捕获业务异常转 HTTP 404
    → service.update_product       async with session.begin()：事务边界
      → repo.get                   存在性检查
      → repo.update                session.merge + flush
    （退出 with 块 → commit；异常 → rollback）
  → 返回 ProductOut（from_attributes 自动序列化）
```

## 几个容易踩的坑

1. **不要在 repository 里 `commit`**：否则 service 里多个 repo 操作无法组成一个原子事务，且嵌套事务会报错。
2. **`merge` 对不存在的记录会 INSERT**：所以"更新"接口先用 `get` 拦截，或改用 `update(...).where(...)` + 校验 `rowcount`（即方案 B）。这里按你的要求保留 `get` + `merge`，语义上就是"确认存在后更新"。
3. **`expire_on_commit=False`**：异步下不加这个，commit 后序列化 `merged.updated_at` 会触发隐式 IO 报错。
4. **`updated_at` 由 `onupdate=func.now()` 在数据库端生成**：`merge` 只更新有变化的字段，该字段会自动刷新；如果响应里需要它，`flush` 后它已从数据库回填（同 session 内），无需额外 `refresh`。
5. **`get_session` 不 commit**：依赖只负责提供 session，提交由 service 的 `begin()` 负责，职责清晰。