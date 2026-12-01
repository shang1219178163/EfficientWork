# MySQL 设置时区

主要分为 **全局时区（Global）**、**当前连接时区（Session）** 和 **系统时区（System）**。在实际开发中，建议重点关注 `global` 和 `session`，尤其是 Python + SQLAlchemy 项目。

## **1. 查看 MySQL 当前时区**

```
-- 查看当前会话时区
SELECT @@session.time_zone;

-- 查看全局时区
SELECT @@global.time_zone;

-- 查看 MySQL 系统时区
SELECT @@system_time_zone;

-- 查看当前时间
SELECT NOW();

-- 查看 UTC 时间
SELECT UTC_TIMESTAMP();
```

可能看到的结果：

| 参数                    | 示例                    | 说明         |
| --------------------- | --------------------- | ---------- |
| `@@session.time_zone` | `SYSTEM`              | 当前连接采用系统时区 |
| `@@global.time_zone`  | `SYSTEM`              | 默认连接时区     |
| `@@system_time_zone`  | `CST`                 | 操作系统时区标识   |
| `NOW()`               | `2026-11-30 20:40:00` | 当前会话时区下的时间 |
| `UTC_TIMESTAMP()`     | `2026-11-30 12:40:00` | UTC 时间     |

## **2. 临时修改时区**

### **修改当前连接时区**

```
SET time_zone = '+08:00';
```

只影响当前 MySQL 连接。

### **修改全局时区**

```
SET GLOBAL time_zone = '+08:00';
```

影响之后建立的新连接，已有连接通常不会自动改变其 Session 时区。

注意：`SET GLOBAL` 修改的值通常在 MySQL 重启后失效。

## **3. 推荐：永久设置为北京时间（UTC+8）**

如果希望 MySQL 重启后仍保持北京时间，建议修改 MySQL 配置文件，而不是只执行 `SET GLOBAL`。

### **macOS 配置文件**

常见配置文件路径：

```
# Apple Silicon Homebrew
/opt/homebrew/etc/my.cnf

# Intel Mac Homebrew
/usr/local/etc/my.cnf
```

先检查配置文件：

```
mysql --help | grep -A 1 "Default options"
```

编辑 `my.cnf`：

```
vim /opt/homebrew/etc/my.cnf
```

添加或修改：

```
[mysqld]
default-time-zone = '+08:00'
```

如果配置文件已经存在 `[mysqld]`，直接在该配置段下追加，不要重复创建。

### **重启 MySQL**

Homebrew 安装的 MySQL：

```
# 停止
brew services stop mysql

# 启动
brew services start mysql

# 查看状态
brew services list
```

重新连接 MySQL 后检查：

```
SELECT @@global.time_zone, @@session.time_zone, NOW();
```

## **4. MySQL 8.0+：直接永久修改（推荐）**

如果你的 MySQL 版本支持 `SET PERSIST`，可以不修改配置文件，直接将时区设置持久化。

```
SET PERSIST time_zone = '+08:00';
```

这条命令的特点：

- 修改 Global 时区
- 持久化配置，重启后依然生效
- 新建立的连接默认使用 UTC+8
- 已经建立的连接，需要单独修改 Session 时区或重新连接

如果只想临时修改：

```
SET GLOBAL time_zone = '+08:00';
```

开发环境：使用 SET PERSIST 最方便。生产环境：建议配置文件管理时区，便于环境统一、配置审计。

## **5. SQLAlchemy 项目如何处理时区？**

如果你的后端使用 Python + FastAPI + SQLAlchemy，推荐统一时间处理策略。

### **方案 A：MySQL 统一使用北京时间**

```
SET GLOBAL time_zone = '+08:00';
```

Python 侧：

```
from datetime import datetimenow = datetime.now()
```

数据库：

```
CREATE TABLE user (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    create_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    update_time DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

这样 `CURRENT_TIMESTAMP`、`NOW()` 等基于当前会话时区的函数会按照 UTC+8 处理。

### **方案 B：推荐的分布式系统方案**

对于跨国家、跨地区的商业项目，建议统一使用 UTC 存储、业务端转换当地时区。

| 层级            | 推荐设置             |
| ------------- | ---------------- |
| 数据库存储         | UTC              |
| 后端时间          | UTC，使用带时区的时间对象   |
| API           | ISO 8601 格式，携带时区 |
| 前端显示          | 根据用户所在地转换        |
| MySQL Session | `+00:00`         |

例如：

```
SET GLOBAL time_zone = '+00:00';
```

Python：

```
from datetime import datetime, timezonenow = datetime.now(timezone.utc)
```

注意：MySQL `DATETIME` 不会自动进行时区转换，`TIMESTAMP` 会根据 Session 时区与 UTC 进行转换。因此不能简单认为设置 MySQL 时区就会自动转换所有历史数据。

[image](https://www.google.com/s2/favicons?domain=https://dev.mysql.com\&sz=32)

dev.mysql.com+1



## **6. 常用时区设置速查**

| 时区           | SQL                                     |
| ------------ | --------------------------------------- |
| 北京 / 上海 / 香港 | `SET time_zone = '+08:00';`             |
| 新加坡          | `SET time_zone = '+08:00';`             |
| 东京           | `SET time_zone = '+09:00';`             |
| UTC          | `SET time_zone = '+00:00';`             |
| 纽约           | `SET time_zone = '-05:00';`（标准时，夏令时需注意） |

推荐使用固定偏移量 `+08:00`，如果需要夏令时规则则使用时区名称，例如 `America/New_York`，前提是 MySQL 已加载时区表。

## **7. 一键检查 MySQL 时区**

可以直接运行下面的 SQL：

```
SELECT
    @@global.time_zone AS global_timezone,
    @@session.time_zone AS session_timezone,
    @@system_time_zone AS system_timezone,
    NOW() AS current_time,
    UTC_TIMESTAMP() AS utc_time,
    TIMEDIFF(NOW(), UTC_TIMESTAMP()) AS timezone_offset;
```

如果你的项目目前是 FastAPI + SQLAlchemy + MySQL，我建议开发环境统一 `+08:00`，并将 `create_time`、`update_time` 统一使用 `CURRENT_TIMESTAMP`，避免 Python 和 MySQL 两端时间不一致。

官方文档：[MySQL 时区支持文档](https://dev.mysql.com/doc/refman/8.4/en/time-zone-support.html?utm_source=chatgpt.com)