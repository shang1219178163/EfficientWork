# CHANGELOG

## 2026-12-11 21:13

### 新增
- `AI相关/AI知识/LangChain/agent中间件.xmind`：160 个主题，按官方文档补充预置中间件（LLM 工具选择器、工具重试、工具模拟器、上下文编辑）。
- `AI相关/AI知识/LangChain/agent之harness.xmind`：运行框架（harness）概念导图。
- `AI相关/AI知识/LangChain/CHANGELOG.md`：LangChain 子目录变更记录。
- `AI相关/AI知识/RAG.xmind`：174 个主题，覆盖检索增强生成（RAG）的概念与检索/增强/生成流程。
- `AI相关/AI知识/模版文件.xmind`：思维导图模版文件。
- `MindMapping/sqlalchemy为什么 `.all()` 返回 list，类型注解却是 `Sequence`.md`：问答记录，内容与 `后端编程/` 下同名文档一致（根目录为副本）。

### 更新
- `AI相关/AI知识/LangChain总结.xmind`：主题由 155 增至 190，补充运行框架（harness）、框架概览（LangChain / LangGraph / Deep Agents）、上下文超限处理、直接调用模型与 Agent 的对比等。

## 2026-12-10 21:11

### 新增
- `AI相关/AI知识/LangChain总结.xmind`：LangChain 智能体开发总结导图，155 个主题，覆盖 Agent 与 ToolCalling 原理、LangChain 平台构成、模型、Agent 调用、工具、MCP、记忆、拓展知识等模块。
- `MindMapping/后端编程/python/其他/商业级 Agent 项目技术架构.xmind`：商业级 Agent 项目技术架构导图，74 个主题。
- `MindMapping/后端编程/SQL/SQL属性修改示例.md`：新增 SQL 属性修改示例文档。
- `MindMapping/后端编程/sqlalchemy为什么 `.all()` 返回 list，类型注解却是 `Sequence`.md`：记录 sqlalchemy 查询结果类型注解说明。

### 更新
- `MindMapping/后端编程/python/Python最佳实践.md`：补充 ORM 局部更新的 `async` 示例。
- `MindMapping/后端编程/SQL/SQL语句.xmind`、`服务器相关/Docker 简介.xmind`、`服务器相关/Linux 基础入门.xmind`：同步 XMind 自动保存的内容。

### 其他
- `.gitignore` 新增忽略 `.env`，避免数据库密码与大模型 API Key 入库。
- 新增及更新的 4 个导图内嵌缩略图由 PNG 转 JPEG，总大小约 1.6 MB → 0.9 MB。

## 2026-12-06 16:20

### 重构
- 根目录 `flutter/` 与 `android studio/` 下的文档、脚本、VSCode snippet 和 Android Studio LiveTemplate 配置整体归档到 `flutter开发相关/`，共 74 个文件。

## 2026-12-06 16:08

### 新增
- `MindMapping/后端编程/服务器相关/Linux基础软件.xmind`：新增 Linux 基础软件思维导图，107 个主题，沿用 `xmind-mindmap` 固定风格，缩略图使用 JPEG。

### 重构
- 根目录的 iOS 脚本、代码片段、图标工具、Crash 符号化、Fastlane、Reveal、Xcode 主题等归档到 `iOS开发相关/`；Dart VSCode snippet 移动到 `flutter/VSCode/`。
- `.gitignore` 增加 `iOS开发相关/build/` 例外，保留归档的 build 脚本，同时继续忽略其中的 `.DS_Store`。

### 其他
- `docker命令.xmind`：同步 XMind 自动保存的 `-a` 节点字体，并将缩略图转为 JPEG。

## 2026-12-06 15:56

### 修复
- `MindMapping/后端编程/服务器相关/Linux 基础入门.xmind`：应用统一文字颜色，根节点和一级节点 `#000229`，二级及更深 330 个主题改为 `#2A6445`；主题 `centralTopic` / `mainTopic` / `subTopic` 同步，`project validate` 通过，缩略图保持 JPEG。

## 2026-12-06 15:54

### 修复
- `Docker 命令速查.xmind`：只替换二级及更深节点的文字颜色，由 `#000229` 改为截图取样色 `#2A6445`；根节点和一级节点保持 `#000229`。共 250 个二级及更深主题，`project validate` 通过。
- `Docker 简介.xmind`：同样只改二级及更深节点（95 个），根节点和一级节点保持 `#000229`；主题 `subTopic` 同步为 `#2A6445`，`project validate` 通过。
- `Docker 简介.xmind` 的 PNG 缩略图被 XMind 重新写入，已再次转回 JPEG。

## 2026-12-06 15:45

### 修复
- 参考 `MindMapping/后端编程/服务器相关/docker命令.xmind` 的节点文字颜色，把 `Docker 命令速查.xmind`（257 个主题）和 `Docker 简介.xmind`（103 个主题）的所有层级文字统一为深色 `#000229`，根节点、一级节点不再使用白字；主题 `centralTopic` / `mainTopic` / `subTopic` 同步。两个文件 `project validate` 通过。
- 15:38 按「深绿底白字、浅绿底深色字」的配色方案作废。

## 2026-12-06 15:38

### 修复
- `MindMapping/后端编程/服务器相关/Docker 命令速查.xmind`：修正子节点文字颜色——根节点和一级节点保持白字 `#FFFFFF`，二级及更深统一为深色字 `#141414`；同步更新 `centralTopic` / `mainTopic` / `subTopic` 主题默认值。共处理 257 个主题，`project validate` 通过。
- `MindMapping/后端编程/服务器相关/Docker 简介.xmind`：同样修正 103 个主题的层级文字颜色，白字不再压在浅绿底上；同步主题默认值，`project validate` 通过。
- `Docker 命令速查.xmind` 在 XMind 运行期间曾重新写入 PNG 缩略图，已再次转回 JPEG 并同步 `manifest.json`。

## 2026-12-06 15:33

### 更新
- 仓库内 255 个 `.xmind` 的内嵌缩略图由 `Thumbnails/thumbnail.png` 批量转为 `Thumbnails/thumbnail.jpg`（JPEG 质量 85），并同步更新各文件 `manifest.json` 的 `file-entries`；缩略图总大小 93.0 MB → 44.1 MB（-52.6%），文件总大小 101.4 MB → 52.5 MB（-48.2%）。255 个文件的 zip CRC 与 manifest 校验全部通过，`Linux 基础入门`、`Docker 简介`、`Docker 命令速查` 等抽样 `project validate` 通过。

## 2026-12-06 15:13

### 更新
- `MindMapping/后端编程/服务器相关/Linux 基础入门.xmind`：全部节点连接线统一为 `line-width: 2pt`，不再按层级变粗变细；每个节点的 `style.properties` 和主题 `centralTopic` / `mainTopic` / `subTopic` 均已同步。主题数 367，结构校验通过。

## 2026-12-06 15:03

### 更新
- `MindMapping/后端编程/服务器相关/Linux 基础入门.xmind`：把 `ls`、`cd`、`mkdir`、`rm`、`cat`、`more`、`head`、`tail`、`cp`、`mv`、`tar`、`vi/vim`、`find`、`grep`、`管道` 共 15 个命令的作用并入语法节点，作用在语法上方、中间不空行；语法与参数之间保持空行。主题数由 382 调整为 367，结构校验通过。

## 2026-12-06 14:57

### 更新
- `MindMapping/后端编程/服务器相关/Linux 基础入门.xmind`：同一命令的多个示例合并到一个 `示例：` 节点，第一个示例保留前缀，后续示例之间空一行；涉及 `mkdir`、`rm`、`tail`、`cp`、`mv`、`cd`、`find`、`tar` 等命令。主题数由 400 调整为 382，多行示例按最长一行重算宽度，结构校验通过。

## 2026-12-06 14:53

### 更新
- `MindMapping/后端编程/服务器相关/Linux 基础入门.xmind`：按命令节点新格式重整——`ls`、`mkdir`、`rm`、`cat`、`head`、`tail`、`cp`、`tar`、`grep` 等命令的语法与参数合并到同一个节点，语法行后空一行，每个参数独立一行；原来的独立参数节点删除，示例/别名/说明保持不变。主题数由 418 调整为 400，多行节点按最长行重算宽度，结构校验通过。

## 2026-12-06 14:28

### 新增
- `MindMapping/后端编程/服务器相关/Linux 基础入门.xmind`：根据飞书《Day01. 项目环境-Linux》整理 418 个主题，覆盖 Linux 概述、常用命令、软件安装、项目部署四大板块；包含系统安装/SSH/目录结构、ls/cd/mkdir/rm、cat/more/head/tail、cp/mv、tar、vi/vim、find/grep/管道、yum/uv/MySQL/Nginx 安装、前后端部署与 systemd 服务配置。47 条内容备注转为子节点，根节点来源备注保留；原文图片未嵌入，结构校验通过。

## 2026-12-06 13:58

### 新增
- `MindMapping/后端编程/服务器相关/Docker 命令速查.xmind`：根据飞书《Day02. 项目环境-Docker》整理，按「环境准备 → 镜像 → 容器 → 数据卷 → 网络 → Docker Compose」分类；覆盖文中全部命令、`docker run` 参数、Dockerfile 指令、数据卷挂载、网络互联和 Compose 常用操作；套用 `xmind-mindmap` 固定风格。

## 2026-12-06 14:00

### 更新
- `MindMapping/后端编程/服务器相关/Docker 命令速查.xmind`：把 110 条备注全部转为子节点（根节点的来源备注保留），主题数由 145 增至 254；重新实测单行宽度，结构校验通过。

## 2026-12-06 11:51

### 更新
- `MindMapping/后端编程/服务器相关/Docker 简介.xmind`：全部 136 个子节点去掉边框（`border-line-width: 0pt`、`border-line-pattern: none`），字体改为黑体简（`Heiti SC`）；主题 `mainTopic` / `subTopic` 同步默认值；按黑体简重新实测并重算 59 个单行节点的 `customWidth`（最宽 563.6pt），避免换行。


## 2026-12-06 11:49

### 更新
- `MindMapping/后端编程/服务器相关/Docker 简介.xmind`：根节点（开始节点）背景由 `#3949AB` 改为与一级节点相同的 `#00BC7B`；同步修改根节点 `style` 和主题 `centralTopic` 的 `svg:fill`，`fill-pattern` 设为 `solid`。


## 2026-12-06 11:48

### 修复
- `MindMapping/后端编程/服务器相关/Docker 简介.xmind`：第 3 层及更深节点缺少 `style`，而主题 `subTopic` 未定义填充色，导致背景空白；为所有缺失节点补充分支色填充（一级 `#00BC7B`、二级 `#00bc7b32`、三级及更深 `#00bc7b1f`），并在主题里补上 `mainTopic` / `subTopic` 默认填充。当前 0 个无填充节点。


## 2026-12-06 11:46

### 更新
- `MindMapping/后端编程/服务器相关/Docker 简介.xmind`：按 XMind 内置字体（NeverMind Hand）实测文本宽度 + 默认主题边距（中心 48pt / 主主题 24pt / 子主题 8pt）重算 59 个单行节点的 `customWidth`，去掉多余空白；最大宽度 547.4pt，结构校验通过。


## 2026-12-06 11:40

### 更新
- `MindMapping/后端编程/服务器相关/Docker 简介.xmind`：把 59 个原本 1–2 行显示的节点设置 `customWidth` 拉宽到单行完整显示（最宽 811.7px）；7 个需要 3 行以上的长句保持自动换行，避免超宽节点。


## 2026-12-06 11:34

### 更新
- `MindMapping/后端编程/服务器相关/Docker 简介.xmind`：把全部 53 处节点备注转换为子节点（多行备注按行拆分，含上下箭头的图示块整体保留），转换后清空备注；主题数 68 → 137，保留内嵌命令流图与缩略图，结构校验通过。


## 2026-12-06 11:31

### 新增
- `MindMapping/后端编程/服务器相关/Docker 简介.xmind`：由同名 Markdown 转成思维导图（68 个主题），覆盖核心概念、与虚拟机区别、典型工作流程、各部分执行关系（链条/六组关系/时间顺序/关键原则）、常用命令、主要优势、适用场景、命令与状态流转，并在「Docker 常用命令与状态流转」节点内嵌 `images/docker-commands.png`。


## 2026-12-06 11:25

### 更新
- `MindMapping/后端编程/服务器相关/images/docker-commands.png`：替换为更新版 Docker 命令流图（1153×523），文档内图片引用路径不变。


## 2026-12-06 11:20

### 更新
- `MindMapping/后端编程/服务器相关/Docker 简介.md`：文末新增「Docker 常用命令与状态流转」章节，插入命令流图（新增 `MindMapping/后端编程/服务器相关/images/docker-commands.png`），并用列表说明 build / push / pull / save / load / images / rmi / run / stop / start / logs / exec / ps / rm 的作用对象与状态变化。

## 2026-12-06 11:16

### 更新
- `MindMapping/后端编程/服务器相关/Docker 简介.md`：新增「Docker 各部分执行关系总结」章节——核心执行链条图、Dockerfile/镜像/仓库/容器/卷/网络的六组执行关系、时间维度执行顺序表、一句话概括与四条关键执行原则；插入在「典型工作流程」与「常用命令速览」之间。

## 2026-12-01 14:51

### 更新
- `SQL/SQLAlchemy ORM与数据库表结构互转.md`：格式校正——各级标题去掉多余加粗；代码块补语言标注（`python` / `sql` / `bash` / `text`）；还原因换行丢失被拼成一行的 6 处代码（ORM 模型定义、`create_engine` + `create_all`、automap 反射、`Table` 反射、`sqlacodegen` 生成模型、Alembic 迁移前模型示例）；删除 automap 代码块首部混入的 IDE 搜索残留文字（「在文件中查找 1 个结果…on line 2」）；两处被压平的流程图（整体映射、Alembic 迁移流程）还原为 `text` 块箭头图；「项目中如何选择」改为列表；口诀中的 HTML 实体 `&#x20;` 还原为正常加粗；表格统一分隔行与对齐。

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
