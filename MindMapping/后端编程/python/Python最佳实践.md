# Python最佳实践

#### 1. ContactCreate 转ORM模型 Contact：

```python
model = Contact(**ContactCreate.model_dump(data))#key对不齐会报错
model = Contact.model_validate(data.model_dump())
```

#### 2. 修改ORM模型 Contact，只更新请求体 ContactUpdate 中传了的字段
```python
 async def update_contact(session: AsyncSession, data: ContactUpdate) -> None:
    """修改联系人"""
    values = data.model_dump(exclude={"id"})
    await session.execute(update(Contact).where(Contact.id == data.id).values(**values))
    # await session.execute(update(Contact).where(Contact.id == request.id).values(request.__dict__))
    await session.commit()
```

```python
    await session.execute(update(Contact).where(Contact.id == request.id).values(request.__dict__))
```
或

```python
async def update_model(request: ContactUpdate, target: Contact, emptyCb: Callable[[], None]):
    """只更新请求体中传了的字段"""
    # exclude_unset: 只取客户端真的传了的字段, 没传的保持原值
    changes = {
        k: v
        for k, v in request.model_dump(exclude_unset=True, exclude={"id"}).items()
        if v is not None  # 显式传 null 视为不修改, 避免把非空字段改成 NULL
    }
    if not changes:
      return emptyCb()

    # 把要改的值逐个写回查出来的对象, 比如 contact.name = "张三"
    # setattr(对象, "属性名", 值) 等价于 对象.属性名 = 值, 只是属性名可以放在变量里
    for k, v in changes.items():
        setattr(target, k, v)
    return target
```
