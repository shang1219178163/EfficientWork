# 问答记录：为什么 `.all()` 返回 list，类型注解却是 `Sequence`

> 日期：2026-12-07
> 模块：`agent-service/app/modules/product`

## 问题

SQLAlchemy 的 `.all()` 运行时返回的本来就是 list（`type(result)` 输出 `<class 'list'>`），为什么类型注解写成 `Sequence`？

## 源码证据

```python
# sqlalchemy/engine/result.py
class ScalarResult(FilterResult[_R]):
    def all(self) -> Sequence[_R]:
        """Return all scalar values in a sequence.

        Equivalent to :meth:`_engine.Result.all` except that
        scalar values, rather than :class:`_engine.Row` objects, are returned.
        """
        return self._allrows()
```

内部 `_allrows()` 构造的确实是 list，所以运行时类型是 list；`Sequence` 只是对外声明的接口类型。

## 为什么标注 `Sequence`

| 原因 | 说明 |
|---|---|
| **只承诺能力，不承诺实现** | 调用方只需要遍历、索引、`len`，`Sequence` 正好描述这组能力；具体是 list 还是 tuple 属于实现细节，不写进公共契约。 |
| **表达只读语义** | `Sequence` 没有 `append`、`sort`、`clear` 等方法，暗示这是查询结果的快照，不应修改（即使运行时是 list，改了也不影响数据库）。 |
| **保留实现自由度** | 今天 `.all()` 物化成 list，将来可以换成 tuple 或其它实现，不破坏按 `Sequence` 使用的调用方。 |
| **泛型协变** | Python typing 中 `Sequence[T]` 是协变的，`list[T]` 是不变的；`Sequence[Product]` 可以赋给 `Sequence[object]`，`list[Product]` 不行。 |
| **PEP 484 惯例** | "参数类型尽量具体，返回类型尽量抽象"，与 `dict.keys()` 返回视图而非 list 是同一思想。 |

## 对代码的实际影响

- 静态检查器（PyCharm / mypy）把结果当作只读序列，写 `result.append(...)` 会告警，尽管运行时能跑。
- 需要 list 语义时显式转换：

```python
result = (await self.session.scalars(select(Product).where(*conditions))).all()
return list(result)          # Sequence → list，浅拷贝，O(n)
```

- 只读遍历的场景，参数类型可以直接写 `Sequence[Product]`，兼容 list、tuple 等任意实现。

## 一句话总结

> 运行时是 list 是**实现**，`Sequence` 是 API 的**契约**。需要 list 语义时显式转换，不要依赖未承诺的行为。
