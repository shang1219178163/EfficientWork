# AI 助手服务部署排查报告

> 服务器：`heima`（CentOS Linux 7.9.2009，192.168.150.101）
> 排查时间：2026-12-04 20:40 ~ 2026-12-05 08:15
> 处理人：Claude Code（经 SSH 远程操作，root 权限）

---

## 一、问题现象

| 现象 | 触发地址 | 报错 |
|---|---|---|
| 首页 404 | `http://192.168.150.101:8010/` | nginx `404 Not Found` |
| 接口全 500 | `http://192.168.150.101:8010/api/*` | `{"code":500,"message":"服务器异常"}` |
| 后端启动失败 | `uvicorn ... --port 8010` | `[Errno 98] Address already in use` |
| 构建失败（本地） | `uv build` | `greenlet==3.5.6` 编译失败 |

---

## 二、根因分析

### 2.1 端口规划冲突

nginx 与后端抢同一端口，且 8010 的 `/api/` 被错误地代理回自身，形成无限回环：

```nginx
listen 8010;                          # nginx 占用 8010
location /api/ {
    proxy_pass http://localhost:8010; # 代理给自己 → 死循环
}
```

### 2.2 首页 404：nginx 无权访问 `/root`

站点根目录被放在 `/root/ai-partner/frontend/html`，而 `/root` 默认权限为 `drwx------`（700），
nginx worker 以 `nobody` 用户运行，`stat()` 阶段即返回 `EACCES`。

```
[crit] stat() "/root/ai-partner/frontend/html/" failed (13: Permission denied)
```

**为什么是 404 而不是 403**：`try_files $uri $uri/ =404;` 把"打不开"和"不存在"一视同仁，
权限错误也会落到 `=404` 分支，掩盖了真实原因。

### 2.3 接口 500：数据库密码错误

`.env` 中 `DATABASE_URL` 的 MySQL 密码只有 4 位且与实际密码不符：

```
OperationalError (1045, "Access denied for user 'root'@'localhost'")
```

应用的全局异常兜底把该异常统一包装成了 `{"code":500,"message":"服务器异常"}`。

### 2.4 greenlet 构建失败（本地环境）

`greenlet` 源码使用了非平凡指定初始化器（non-trivial designated initializers），
GCC 不支持该写法（`sorry, unimplemented: non-trivial designated initializers not supported`），
clang 可正常编译。

---

## 三、修复操作

### 3.1 前端目录迁出 `/root`

`/root` 内含 `.ssh`、`.bash_history` 等敏感文件，**不可**通过放开权限解决。

```bash
mkdir -p /var/www/ai-partner
cp -a /root/ai-partner/frontend/. /var/www/ai-partner/frontend/
chown -R root:root /var/www/ai-partner
chmod -R 755 /var/www/ai-partner

# SELinux 打标（Enforcing 模式下必需）
semanage fcontext -a -t httpd_sys_content_t "/var/www/ai-partner(/.*)?"
restorecon -Rv /var/www/ai-partner
```

### 3.2 修正 nginx 配置

文件：`/usr/local/nginx/conf/servers/localhost-8010.conf`

```nginx
server {
    listen       8010;
    server_name  localhost;

    root  /var/www/ai-partner/frontend/html;
    index index.html index.htm;
    charset utf-8;

    location / {
        try_files $uri $uri/ =404;
    }

    location /api/ {
        proxy_pass http://localhost:8001;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection        "";

        # SSE 流式输出，关闭缓冲
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 300s;
        proxy_send_timeout 300s;
        gzip off;
    }
}
```

生效：

```bash
/usr/local/nginx/sbin/nginx -t && /usr/local/nginx/sbin/nginx -s reload
```

### 3.3 修正数据库密码

`.env` → `DATABASE_URL` 中的密码改为 MySQL 实际 root 密码（与机器人服务一致）：

```
DATABASE_URL=mysql+aiomysql://root:<实际密码>@127.0.0.1:3306/ai_partner_db?charset=utf8mb4
```

原文件已备份：`/root/ai-partner/backend/.env.bak_20261204_210512`

### 3.4 重启后端

```bash
kill 25311 25313
cd /root/ai-partner/backend
nohup .venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8001 \
  > /root/ai-partner/backend/uvicorn.log 2>&1 &
```

调整点：

- 绑定 `127.0.0.1`（仅本机可访问，外部统一走 nginx）
- 去掉 `--reload`（生产环境不应开启）
- 日志落盘到 `uvicorn.log`

### 3.5 免密 SSH（排查基础设施）

Mac 公钥 `~/.ssh/id_ed25519.pub` 已写入服务器 `/root/.ssh/authorized_keys`，
当前可从 Mac 直接 `ssh root@192.168.150.101` 免密登录。

> 如需撤销：删除 `/root/.ssh/authorized_keys` 中对应的那一行即可。

---

## 四、验证结果

```text
GET  8010/              -> 200   AI智能伴侣首页
GET  8010/api/presets   -> 200
GET  8010/api/sessions  -> 200
```

应用实际路由：

```
POST   /api/chat
POST   /api/error
GET    /api/presets
GET    /api/sessions
POST   /api/sessions
GET    /api/sessions/{session_name}
DELETE /api/sessions/{session_name}
```

---

## 五、服务存储位置

### 5.1 目录总览

| 服务 | 类型 | 存储路径 | 大小 | 说明 |
|---|---|---|---|---|
| AI伴侣 | 前端静态文件 | `/var/www/ai-partner/frontend/html` | 48K | nginx `:8010` 的 `root` |
| AI伴侣 | 后端代码 | `/root/ai-partner/backend` | 85M | 含 `.venv`、`alembic`、`app` |
| AI伴侣 | Python 虚拟环境 | `/root/ai-partner/backend/.venv` | — | uv 创建，`uvicorn` 在此 |
| AI伴侣 | 环境变量 | `/root/ai-partner/backend/.env` | 976B | `DATABASE_URL`、模型密钥；备份 `.env.bak_20261204_210512` |
| AI伴侣 | 运行日志 | `/root/ai-partner/backend/uvicorn.log` | 2.1K | nohup 标准输出/错误 |
| 机器人 | 前端静态文件 | `/var/www/robot/frontend/public` | 32K | nginx `:80` 的 `root` |
| 机器人 | 后端代码 | `/root/robot/backend` | 60M | 含 `.venv`、`src` |
| 机器人 | 环境变量 | `/root/robot/backend/.env` | 268B | MySQL 凭据（root 密码来源） |
| 机器人 | 项目文件 | `/var/www/robot/` | — | `DEPLOY.md`、`docker-compose.yml`、`.env`、`.env.prod`（**不在 Web 根下**） |
| nginx | 主配置 | `/usr/local/nginx/conf/nginx.conf` | — | 端口 80 站点 + `include servers/*` |
| nginx | 站点配置 | `/usr/local/nginx/conf/servers/localhost-8010.conf` | — | AI伴侣 `:8010` |
| nginx | 默认页面 | `/usr/local/nginx/html/` | — | 仅保留 `50x.html`（错误页），`public/` 已移除 |
| MySQL | 数据目录 | `/var/lib/mysql` | — | 库：`ai_partner_db`、`robot` |
| 备份 | 配置/目录备份 | `/root/backups/`、`*.bak_YYYYMMDD_HHMMSS` | 8K | 见 §9 变更清单 |

### 5.2 访问链路与存储对应

```text
服务 A（机器人）
  浏览器 :80 → nginx → /var/www/robot/frontend/public        （静态：index/login/register + css/js）
                     └ /api/ → localhost:8000 → /root/robot/backend

服务 B（AI智能伴侣）
  浏览器 :8010 → nginx → /var/www/ai-partner/frontend/html    （静态：index.html + style.css）
                        └ /api/ → 127.0.0.1:8001 → /root/ai-partner/backend
                                                    └ → MySQL 127.0.0.1:3306 / ai_partner_db
```

### 5.3 注意事项

1. **前后端存放位置是分离的**：nginx 只读 `/var/www/*`，所有代码、`.venv`、`.env` 都在 `/root/*`，Web 进程接触不到源码与密钥。
2. `/root/ai-partner/frontend` 与 `/usr/local/nginx/html/public` 均已不存在，旧副本只保留在备份中。
3. 后端 `app/main.py` 里写死的静态目录为 `/root/ai-partner/frontend/html`，该目录已迁移，启动日志会提示「前端目录不存在，跳过静态挂载」——**属预期行为**，静态文件由 nginx 提供。
4. 重装或迁移时需要一起带走：两个 `/var/www/*` 前端目录、两个 `/root/*/backend` 代码目录、`/usr/local/nginx/conf/`（含 `servers/`）、MySQL `datadir`。

## 六、当前服务器拓扑

```text
:80    ─ nginx ─ 机器人前端 /var/www/robot/frontend/public → /api → localhost:8000
:8000  ─ 机器人后端 uvicorn（/root/robot/backend，127.0.0.1，无 --reload，日志 /root/robot/backend/uvicorn.log）
:8001  ─ AI伴侣后端 uvicorn（/root/ai-partner/backend，127.0.0.1，无 --reload，日志 backend/uvicorn.log）
:8010  ─ nginx ─ AI伴侣前端 /var/www/ai-partner/frontend/html → /api → 127.0.0.1:8001
```

| 组件 | 说明 |
|---|---|
| nginx | 源码安装，配置目录 `/usr/local/nginx/conf/`，主配置 `include servers/*;` |
| worker 用户 | `nobody` |
| SELinux | Enforcing |
| MySQL | 8.0.30，本机 3306，库：`ai_partner_db`、`robot` |
| ai_partner_db 表 | `ai_session`、`ai_message`、`ai_preset` |
| firewalld | 未运行 |

---

## 七、遗留风险（按用户要求暂不处理）

| 风险 | 说明 | 建议 |
|---|---|---|
| 防火墙未启用 | 8000/8010 对局域网全开放，机器人后端可绕过 nginx 直连 | `firewall-cmd --permanent --add-port=8000/tcp --add-port=8010/tcp` 后启用 |
| 后端无托管 | 均为 root 手动启动，服务器重启后不自启 | 配置 systemd unit（`Restart=always`） |
| 机器人后端 `0.0.0.0` + `--reload` | 已于 2026-12-05 08:10 改为 `127.0.0.1` 并去掉 `--reload` | ✅ 已处理 |
| CentOS 7 EOL | 2024-06 已停止维护，无安全更新 | 中长期迁移至 Rocky Linux / AlmaLinux 9 |
| `proxy_pass http://localhost` | 存在解析为 `::1` 的歧义 | 统一写 `127.0.0.1` |

---

## 八、附录：greenlet 构建失败的处理

**报错**：

```
sorry, unimplemented: non-trivial designated initializers not supported
error: Failed to build `greenlet==3.5.6`
```

**处理方案（三选一）**：

```bash
# 1. 使用 clang 编译（推荐）
CC=clang CXX=clang++ uv sync

# 2. 安装带预编译 wheel 的版本
uv add "greenlet<3.5"
uv sync --no-build-package greenlet

# 3. 不需要异步 SQLAlchemy 时去掉 extra
# pyproject.toml: sqlalchemy = ">=2.1.9"（去掉 [asyncio]）
```

---

## 九、变更清单

| 时间 | 操作 | 位置 |
|---|---|---|
| 20:53 | 前端迁移至标准目录 | `/var/www/ai-partner/frontend/html` |
| 20:53 | SELinux 标签设置 | `/var/www/ai-partner` |
| 20:57 | nginx 配置修改 + reload | `servers/localhost-8010.conf` |
| 21:05 | 数据库密码修正（已备份） | `backend/.env` |
| 21:05 | 后端重启（127.0.0.1:8001） | `backend/uvicorn.log` |
| 21:10 | 免密 SSH 配置 | `/root/.ssh/authorized_keys` |
| 21:13 | 机器人前端改指向 `/var/www/robot/frontend/public` + SELinux 打标 | `conf/nginx.conf:44`，备份 `nginx.conf.bak_20261204_211346` |
| 21:13 | 移除旧目录 `/usr/local/nginx/html/public` | 备份 `backups/nginx-html-public_20261204_211354.tar.gz` |
| 12-05 08:08 | 发现机器人后端进程已退出，端口 80 的 `/api/*` 全部 502 | — |
| 12-05 08:10 | 机器人后端按规范命令重启（`127.0.0.1:8000`，无 `--reload`） | 日志 `/root/robot/backend/uvicorn.log`，PID 55714 |
| 12-05 08:10 | 恢复验证：`:80/`、`:80/api/health`、`8000/api/health` 均 200 | — |

---

## 十、后端启动命令

> 两个后端均以 **root 手动启动**，未接 systemd。服务器重启后需要按 §10.4 的顺序手动拉起。

### 10.1 AI 伴侣后端（127.0.0.1:8001）

```bash
cd /root/ai-partner/backend

# 方式一：直接用虚拟环境里的 uvicorn（当前线上用法）
nohup .venv/bin/uvicorn app.main:app \
  --host 127.0.0.1 --port 8001 \
  > uvicorn.log 2>&1 &

# 方式二：用 uv 运行（项目有 uv.lock，效果等价）
nohup uv run uvicorn app.main:app \
  --host 127.0.0.1 --port 8001 \
  > uvicorn.log 2>&1 &

# 前台调试用（必须加 --reload；调试完记得换回 nohup 方式）
.venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8001 --reload
```

要点：

- `--host 127.0.0.1`：只监听本机，外部统一经 nginx `:8010` 访问，不要把 8001 暴露出去
- **不加** `--reload`：生产环境会监听整个目录并把正在运行的 SSE 流打断
- `.env` 由应用自动加载，`DATABASE_URL` 改动后必须重启进程才生效

### 10.2 机器人后端（8000）

当前线上命令（已按建议改为仅本机监听、无 `--reload`，2026-12-05 08:10 起生效）：

```bash
cd /root/robot/backend
nohup .venv/bin/uvicorn src.main:app \
  --host 127.0.0.1 --port 8000 \
  > uvicorn.log 2>&1 &
```

> 历史命令为 `--host 0.0.0.0 --port 8000 --reload`：`0.0.0.0` 会把后端暴露给局域网（可绕过 nginx 直连），`--reload` 在生产环境会持续监听文件变动并可能打断进行中的流式请求，故已弃用。

### 10.3 常用运维命令

```bash
# 查看两个后端进程
ps -ef | grep '[u]vicorn'

# 端口归属（80/8000/8001/8010 应各归其主）
ss -lntp | grep -E ':(8000|8001|8010)\b'

# 实时日志
tail -f /root/ai-partner/backend/uvicorn.log
tail -f /root/robot/backend/uvicorn.log

# 停止（按应用入口精确定位，避免误杀另一个服务）
pkill -f 'uvicorn app.main:app'
pkill -f 'uvicorn src.main:app'

# 健康检查
curl -s -o /dev/null -w "8010 前端 %{http_code}\n" http://127.0.0.1:8010/
curl -s -o /dev/null -w "8010 API  %{http_code}\n" http://127.0.0.1:8010/api/presets
curl -s -o /dev/null -w "80   前端 %{http_code}\n" http://127.0.0.1/
curl -s -o /dev/null -w "80   API  %{http_code}\n" http://127.0.0.1/api/health
```

### 10.4 服务器重启后的恢复顺序

```bash
# 1. MySQL（一般随开机自启，先确认）
systemctl status mysqld || systemctl start mysqld

# 2. nginx（源码安装，默认未注册 systemd，需要手动起）
/usr/local/nginx/sbin/nginx -t && /usr/local/nginx/sbin/nginx

# 3. AI 伴侣后端
cd /root/ai-partner/backend && \
  nohup .venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8001 > uvicorn.log 2>&1 &

# 4. 机器人后端
cd /root/robot/backend && \
  nohup .venv/bin/uvicorn src.main:app --host 127.0.0.1 --port 8000 > uvicorn.log 2>&1 &

# 5. 验证四个入口
sleep 5
for u in http://127.0.0.1:8010/ http://127.0.0.1:8010/api/presets \
         http://127.0.0.1/ http://127.0.0.1/api/health; do
  printf '%-40s -> %s\n' "$u" "$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 "$u")"
done
```

### 10.5 端口冲突速查

| 报错 | 含义 | 处理 |
|---|---|---|
| `[Errno 98] Address already in use` | 端口被占（常见是 nginx 或另一个后端） | `ss -lntp \| grep <端口>` 定位进程，改端口或先停旧进程 |
| nginx `bind() to 0.0.0.0:8010 failed (98)` | 已有 nginx 实例在跑 | `ps -ef \| grep nginx`，用 `nginx -s reload` 而不是重复启动 |
| 后端起来但 nginx 502 | 上游没监听或地址不匹配 | 确认后端监听 `127.0.0.1:<port>`，`curl` 直连能通再查 nginx |
