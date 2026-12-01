# **MySQL 终端命令总结（Shell）**

这里仅整理 **Mac / Linux 系统终端中执行的命令**，不包含 MySQL 内部的 SQL 语句。

## **一、连接 MySQL**

| 命令                                      | 说明            |
| --------------------------------------- | ------------- |
| `mysql --version`                       | 查看客户端版本       |
| `mysql -u root -p`                      | 使用 root 登录    |
| `mysql -h localhost -u root -p`         | 指定主机登录        |
| `mysql -h 127.0.0.1 -P 3306 -u root -p` | 指定主机和端口       |
| `mysql -u root -p -D test`              | 登录时指定数据库      |
| `mysql -u root -p -e "SHOW DATABASES;"` | 直接执行 SQL      |
| `mysqladmin -u root -p ping`            | 检查 MySQL 是否响应 |
| `mysqladmin -u root -p version`         | 查看服务端版本       |

## **二、数据库备份与恢复**

### **1. mysqldump 备份**

```
# 导出单个数据库
mysqldump -u root -p test > test.sql

# 导出指定表
mysqldump -u root -p test user > user.sql

# 导出多个数据库
mysqldump -u root -p --databases db1 db2 > databases.sql

# 导出所有数据库
mysqldump -u root -p --all-databases > all.sql

# 仅导出表结构
mysqldump -u root -p --no-data test > structure.sql

# 仅导出数据
mysqldump -u root -p --no-create-info test > data.sql

# 导出 InnoDB 一致性快照
mysqldump -u root -p --single-transaction test > test.sql
```

### **2. 恢复数据库**

```
# 导入数据库
mysql -u root -p test < test.sql

# 导入多个数据库
mysql -u root -p < databases.sql

# 指定主机导入
mysql -h 127.0.0.1 -P 3306 -u root -p test < test.sql
```

### **3. 压缩备份**

```
# 压缩导出
mysqldump -u root -p test | gzip > test.sql.gz

# 解压并恢复
gunzip -c test.sql.gz | mysql -u root -p test
```

## **三、MySQL 服务管理**

### **macOS Homebrew**

```
# 启动
brew services start mysql

# 停止
brew services stop mysql

# 重启
brew services restart mysql

# 查看服务状态
brew services list

# 查看 MySQL 安装信息
brew info mysql
```

### **常见其他管理方式**

```
# 部分安装方式支持
mysql.server start
mysql.server stop
mysql.server restart
mysql.server status
```

## **四、查看进程与端口**

```
# 查看 MySQL 进程
ps aux | grep mysql

# 查看 3306 端口
lsof -i :3306

# 查看 TCP 监听端口
lsof -nP -iTCP:3306 -sTCP:LISTEN

# 查看 MySQL 进程 PID
pgrep -fl mysqld

# 结束指定进程（谨慎使用）
kill PID
```

## **五、查找 MySQL 安装路径**

```
# 查找 mysql 客户端
which mysql

# 查找 mysqld 服务端
which mysqld

# 查找 mysqldump
which mysqldump

# 查看命令实际路径
type -a mysql

# 查看 Homebrew 安装路径
brew --prefix mysql

# 查看 Homebrew 安装的软件
brew list | grep mysql
```

## **六、配置文件与日志**

```
# 常见配置文件位置
/etc/my.cnf
/etc/mysql/my.cnf
/usr/local/etc/my.cnf
/opt/homebrew/etc/my.cnf

# 查看配置文件
cat /opt/homebrew/etc/my.cnf

# 搜索配置文件
find /opt/homebrew/etc -name "my.cnf"

# 查看 MySQL 错误日志（路径根据安装配置）
tail -f /opt/homebrew/var/mysql/*.err
```

## **七、常用客户端工具**

| 命令            | 说明           |
| ------------- | ------------ |
| `mysql`       | MySQL 命令行客户端 |
| `mysqld`      | MySQL 服务端    |
| `mysqldump`   | 数据库逻辑备份      |
| `mysqladmin`  | 管理客户端        |
| `mysqlcheck`  | 检查、分析和修复表    |
| `mysqlimport` | 导入文本数据       |
| `mysqlshow`   | 查看数据库、表和字段信息 |

示例：

```
# 查看数据库
mysqlshow -u root -p

# 查看指定数据库中的表
mysqlshow -u root -p test

# 检查数据库表
mysqlcheck -u root -p test

# 分析表
mysqlcheck -u root -p --analyze test

# 优化表
mysqlcheck -u root -p --optimize test
```

## **八、终端常用操作**

| 命令                     | 说明       |
| ---------------------- | -------- |
| `clear`                | 清屏       |
| `pwd`                  | 查看当前目录   |
| `ls -la`               | 查看文件列表   |
| `cd /path`             | 切换目录     |
| `mkdir backup`         | 创建目录     |
| `cp a.sql b.sql`       | 复制文件     |
| `mv a.sql b.sql`       | 移动或重命名   |
| `rm a.sql`             | 删除文件     |
| `cat a.sql`            | 查看文件     |
| `head -n 20 a.sql`     | 查看前 20 行 |
| `tail -n 20 a.sql`     | 查看后 20 行 |
| `tail -f app.log`      | 实时查看日志   |
| `grep "ERROR" app.log` | 搜索日志     |

## **九、实战：Mac 本地 MySQL 完整操作**

```
# 1. 启动 MySQL
brew services start mysql

# 2. 查看服务状态
brew services list

# 3. 登录数据库
mysql -u root -p

# 4. 查看版本
mysql --version

# 5. 查看端口
lsof -i :3306

# 6. 备份数据库
mysqldump -u root -p day11 > day11.sql

# 7. 恢复数据库
mysql -u root -p day11 < day11.sql

# 8. 停止 MySQL
brew services stop mysql
```

## **十、重点记忆清单**

**学习进度**

0/12

**连接**

mysql -u root -p

mysql -h 127.0.0.1 -P 3306 -u root -p

mysql --version

**备份恢复**

mysqldump -u root -p db > db.sql

mysql -u root -p db < db.sql

**服务管理**

brew services start mysql

brew services stop mysql

brew services restart mysql

**进程排查**

ps aux | grep mysql

lsof -i :3306

which mysql

重置学习进度

**记忆重点：** `mysql` 负责连接，`mysqldump` 负责备份，`mysqladmin` 负责管理，`brew services` 负责 Mac 上的服务管理。


## **5. MySQL 官方启动命令（macOS）**

MySQL 官方提供 `mysql.server` 和 `mysqld_safe` 等启动方式。

### **方式一：mysql.server（推荐）**

这是 MySQL 自带的服务管理脚本。

```
# 启动
mysql.server start

# 停止
mysql.server stop

# 重启
mysql.server restart

# 查看状态
mysql.server status
```

### **方式二：mysqld_safe**

通过 MySQL 官方安全启动脚本启动服务：

```
# 启动
mysqld_safe &

# 指定配置文件启动
mysqld_safe --defaults-file=/etc/my.cnf &

# 指定数据目录
mysqld_safe --datadir=/usr/local/mysql/data &
```

### **方式三：mysqld**

直接启动 MySQL 服务端进程：

```
# 启动
mysqld

# 指定配置文件
mysqld --defaults-file=/etc/my.cnf

# 指定数据目录
mysqld --datadir=/usr/local/mysql/data
```

注意：`mysqld` 是前台运行方式，关闭终端或进程可能导致服务停止；生产环境通常使用服务管理器。

### **方式四：launchctl（macOS 官方服务管理方式）**

如果通过 MySQL 官方 DMG 安装包安装，可以使用 macOS 的 `launchd` 管理服务。

```
# 加载并启动 MySQL
sudo launchctl load -F /Library/LaunchDaemons/com.oracle.oss.mysql.mysqld.plist

# 卸载服务
sudo launchctl unload -F /Library/LaunchDaemons/com.oracle.oss.mysql.mysqld.plist
```

官方文档还提供了通过 MySQL Preference Pane 启停服务的方式。

[image](https://www.google.com/s2/favicons?domain=https://dev.mysql.com\&sz=32)

dev.mysql.com+1



## **6. 各种启动方式对比**

| 命令                          | 来源       | 适用场景        |
| --------------------------- | -------- | ----------- |
| `brew services start mysql` | Homebrew | Homebrew 安装 |
| `mysql.server start`        | MySQL    | 脚本启动        |
| `mysqld_safe &`             | MySQL    | 安全启动        |
| `mysqld`                    | MySQL    | 直接启动进程      |
| `launchctl load`            | macOS    | 官方 DMG 安装   |

**我的建议：**

- Homebrew 安装：优先使用 `brew services`。
- MySQL 官方 DMG 安装：优先使用 `launchctl`。
- 手动管理：使用 `mysql.server`。

官方参考：[MySQL 8.4 — Starting and Stopping MySQL Automatically](https://dev.mysql.com/doc/refman/8.4/en/automatic-start.html?utm_source=chatgpt.com)。