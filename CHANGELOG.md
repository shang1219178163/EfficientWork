# CHANGELOG

## 2026-12-01 11:59

### 更新
- `MySQL/SQLAlchemy布尔字段类型总结.md`：第 2 节「数据库层默认值」补充内容——生成的 DDL（`BOOL NOT NULL DEFAULT 1`）、纯 SQL 插入时的生效效果、`text("1")` / `"1"` / `1` 三种写法的对比表、`text()` 的语义、`SHOW COLUMNS` 验证方式、只写 `default` 不写 `server_default` 的坑，以及已有表通过 Alembic `alter_column` 补默认值的示例。

## 2026-12-01 11:58

### 更新
- `MySQL/SQLAlchemy布尔字段类型总结.md`：文件被覆盖回未校正的原始版本（11:55），按与上次相同的规则重新校正——标题去加粗、12 个代码块补 `python`/`sql` 标注、还原 5 处被拼成一行的代码、修复结尾 `&#x20;**` HTML 实体、统一表格分隔行。

## 2026-12-01 11:57

### 更新
- `MySQL/SQLAlchemy数据类型总结.md`：格式校正——标题去掉多余加粗；10 个代码块补 `python` 语言标注；修复因换行丢失被拼成一行的 10 处代码（默认值示例、整数/浮点/字符串/布尔/日期/二进制/JSON 示例、`server_onupdate` 示例、完整字段示例）；两处 HTML 实体 `&#x20;**` 还原为正常加粗；表格统一分隔行并对齐列数。
- `MySQL/SQLAlchemy数据类型总结.md`：第 9 节「常见字段类型完整示例」原文是一段缩进的类体但缺少类头，补回 `class ExampleModel(Base)` 与所需导入，使其成为可读的完整示例。

## 2026-12-01 11:46

### 更新
- `MySQL/SQLAlchemy 布尔字段类型总结.md`：格式校正——标题去掉多余加粗；12 个代码块补语言标注（`python` / `sql`）；修复因换行丢失被拼成一行的 5 处代码（模型定义、Python/数据库/组合默认值、最佳实践示例）；结尾「一句话总结」中的 HTML 实体 `&#x20;**` 还原为正常 Markdown 加粗；表格统一分隔行。

## 2026-12-01 11:14

### 更新
- `MySQL/Alembic 使用总结.md`：格式校正——各级标题去掉多余加粗；18 个代码块补语言标注（`bash` / `python` / `text`）；修复因换行丢失被拼成一行的 4 处代码（`env.py` 导入与 `target_metadata`、`upgrade`/`downgrade` 模板、`op.*` 常用操作、`create_all` 示例）；表格补齐分隔行与对齐。

## 2026-11-28 16:00

### 更新
- `MySQL/MySQL基础知识总结.md`：第 22 节「高频面试 / 自测问题」13 道题逐题补充参考答案。

## 2026-11-28 15:59

### 更新
- `MySQL/MySQL基础知识总结.md`：常用命令速查「表」块补全 `ALTER TABLE` 常用操作（增删改列、改名、加索引/唯一键/外键、改表名/引擎/字符集）。

## 2026-11-28 15:58

### 更新
- `MySQL/MySQL基础知识总结.md`：常用命令速查「数据」与「EXPLAIN」示例用 `table_name` / `column_name` 替代省略号，明确表名位置。
- `MySQL/MySQL基础知识总结.md`：常用命令速查「用户与权限」补全为完整可执行语句（创建/改密/授权/回收/查看/删除/刷新），并注明 host 与 FLUSH PRIVILEGES 的适用场景。

## 2026-11-28 15:49

### 更新
- `MySQL/MySQL基础知识总结.md`：数值函数各示例补充中文函数名称（绝对值、四舍五入、取整、取余）。

## 2026-11-28 15:48

### 更新
- `MySQL/MySQL基础知识总结.md`：常用函数各示例补充返回值，统一用 `#` 分隔。

## 2026-11-28 15:17

### 更新
- `MySQL/MySQL基础知识总结.md`：日期与时间表补充「格式」与「范围」列，并说明 TIME 上限 838 小时与 TIMESTAMP 2038 问题。

## 2026-11-28 15:16

### 更新
- `MySQL/MySQL基础知识总结.md`：数值类型表调整列顺序，`UNSIGNED` 无符号取值列移到有符号列之前。

## 2026-11-28 15:14

### 更新
- `MySQL/MySQL基础知识总结.md`：数值类型表新增「取值范围（`UNSIGNED` 无符号）」列，并补充浮点类型 `UNSIGNED` 已废弃的说明。

## 2026-11-28 15:13

### 更新
- `MySQL/MySQL基础知识总结.md`：数据类型各表补充「大小（字节）」列，数值类型另加取值范围与 `UNSIGNED` 说明。

## 2026-11-28 14:55

### 修复
- `MySQL/MySQL基础知识总结.md`：10 张表格由 Pandoc 简单表格（空格对齐）改为 GFM 竖线表格，修复部分渲染器下表格不显示的问题。

## 2026-11-21 21:18

### 新增
- `python/Python之Callable[..., Any] 详解.md`
- `python/Python之\`*args\` 和 \`**kwargs\`.md`
- `python/其他/Pandas 常用属性与方法总结.md`
- `python/其他/Pydantic V2 model_dump与model_validate 参数详解.md`
- `python/其他/Pydantic V2 的 ConfigDict 总结.md`
- `python/其他/Pydantic V2 的 model_validate:model_dump命名.md`
- `python/其他/Python collections模块详解.md`
- `python/其他/Swift_Dart_Python元祖对比.md`
- `python/其他/后端调试指南.md`
- `python/其他/Matplotlib.pyplot参数图.png`
- `python/其他/数据容器对比.png`

### 更新
- `python/Python之\`*args\` 和 \`**kwargs\`.xmind`
- `python/Python之对象.xmind`
