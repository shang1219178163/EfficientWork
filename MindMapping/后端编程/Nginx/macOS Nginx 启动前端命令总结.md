# **macOS Nginx 启动前端命令总结**

在 macOS 上，可以使用 **Homebrew + Nginx** 部署 Flutter Web、Vue、React 等前端项目。

核心流程：

1. 安装 Nginx
2. 构建前端项目
3. 配置 Nginx
4. 启动 Nginx
5. 浏览器访问
6. 停止、重启、查看日志

## **1. 安装 Nginx**

```
# 更新 Homebrew
brew update

# 安装 Nginx
brew install nginx

# 查看版本
nginx -v

# 查看安装信息
brew info nginx

# 查看安装路径
brew --prefix nginx
```

常见 Homebrew 路径：

| 类型       | Apple Silicon                        | Intel                             |
| -------- | ------------------------------------ | --------------------------------- |
| Homebrew | `/opt/homebrew`                      | `/usr/local`                      |
| Nginx    | `/opt/homebrew/opt/nginx`            | `/usr/local/opt/nginx`            |
| 配置文件     | `/opt/homebrew/etc/nginx/nginx.conf` | `/usr/local/etc/nginx/nginx.conf` |

## **2. Nginx 常用命令**

**启动、停止、重启**

```
# 启动
brew services start nginx

# 停止
brew services stop nginx

# 重启
brew services restart nginx

# 查看服务状态
brew services list
```

也可以直接使用 Nginx 命令：

```
# 启动
nginx

# 快速停止
nginx -s stop

# 优雅停止
nginx -s quit

# 重新加载配置（不中断服务）
nginx -s reload

# 检查配置文件语法
nginx -t

# 显示配置文件路径及编译参数
nginx -V
```

## **3. 前端项目构建**

不同前端框架的构建命令：

```
# Vue / React
npm run build

# Flutter Web
flutter build web --release
```

构建完成后，将生成的静态文件目录交给 Nginx 托管。

例如：

```
dist/
├── index.html
├── assets/
└── ...
```

或 Flutter：

```
build/web/
├── index.html
├── assets/
├── flutter.js
└── ...
```

## **4. 配置 Nginx**

Homebrew 默认配置文件：

```
# 查看配置文件
vim $(brew --prefix)/etc/nginx/nginx.conf

# 查看服务器配置目录
ls $(brew --prefix)/etc/nginx/servers/
```

推荐为每个前端项目单独创建配置文件：

```
# 创建配置目录（如果不存在）
mkdir -p $(brew --prefix)/etc/nginx/servers

# 创建前端配置
vim $(brew --prefix)/etc/nginx/servers/frontend.conf
```

### **Vue / React / Flutter Web 配置示例**

```
server {
    listen 8080;
    server_name localhost;

    # 前端构建目录
    root /Users/shang/GitHub/project/dist;

    # 默认首页
    index index.html;

    # Vue / React / Flutter SPA 路由支持
    location / {
        try_files $uri $uri/ /index.html;
    }

    # 静态资源缓存
    location ~* \.(js|css|png|jpg|jpeg|gif|svg|woff2)$ {
        expires 7d;
        add_header Cache-Control "public";
    }
}
```

注意：将 `root` 修改为实际构建目录。Flutter Web 可以将其设置为 `build/web`。

## **5. 启动前端项目**

配置完成后执行：

```
# 1. 检查配置
nginx -t

# 2. 启动 Nginx
brew services start nginx

# 3. 重新加载配置
nginx -s reload

# 4. 浏览器访问
open http://localhost:8080
```



推荐

&#x20;修改配置后，使用 `nginx -t && nginx -s reload`，不需要每次重启服务。



## **6. 查看日志**

```
# 查看错误日志
tail -f $(brew --prefix)/var/log/nginx/error.log

# 查看访问日志
tail -f $(brew --prefix)/var/log/nginx/access.log

# 查看最近 100 行错误日志
tail -n 100 $(brew --prefix)/var/log/nginx/error.log
```

## **7. 查看端口和进程**

```
# 查看 Nginx 进程
ps aux | grep nginx

# 查看 8080 端口
lsof -i :8080

# 查看 80 端口
lsof -i :80

# 杀死指定端口进程
kill -9 $(lsof -ti :8080)

# 查看 Nginx 进程数量
pgrep -fl nginx
```

## **8. 常见问题**

| 问题            | 解决方案                          |
| ------------- | ----------------------------- |
| 8080 端口被占用    | `lsof -i :8080`               |
| 修改配置不生效       | `nginx -t && nginx -s reload` |
| 403 Forbidden | 检查目录权限及文件访问权限                 |
| 404 Not Found | 检查 `root` 路径                  |
| Vue 刷新页面 404  | 配置 `try_files`                |
| Nginx 无法启动    | 查看 `error.log`                |
| 端口冲突          | 修改 `listen` 端口                |

## **9. 日常命令速查表**

| 命令                            | 作用          |
| ----------------------------- | ----------- |
| `brew install nginx`          | 安装          |
| `nginx -v`                    | 查看版本        |
| `nginx -t`                    | 检查配置        |
| `nginx -T`                    | 输出完整配置      |
| `nginx`                       | 启动          |
| `nginx -s stop`               | 立即停止        |
| `nginx -s quit`               | 优雅停止        |
| `nginx -s reload`             | 重载配置        |
| `nginx -s reopen`             | 重新打开日志      |
| `brew services start nginx`   | 后台启动并设置登录启动 |
| `brew services stop nginx`    | 停止服务        |
| `brew services restart nginx` | 重启服务        |
| `brew services list`          | 查看服务状态      |

## **10. 一套完整的日常部署流程**

适合日常开发、测试和本地部署：

```
# 1. 进入前端项目
cd ~/GitHub/project

# 2. 构建项目
npm run build

# 3. 检查 Nginx 配置
nginx -t

# 4. 重载配置
nginx -s reload

# 5. 浏览器访问
open http://localhost:8080
```

如果 Nginx 尚未启动，先执行：

```
brew services start nginx
```

**补充几个重要知识点：**

- `root`：指定网站静态文件根目录。
- `index`：指定默认首页。
- `location`：匹配请求路径。
- `try_files`：按顺序查找文件，常用于 SPA 路由回退。
- `server_name`：配置域名。
- `listen`：监听端口。
- `proxy_pass`：反向代理后端 API。

参考资料：

- [Homebrew Nginx 官方安装信息](https://formulae.brew.sh/formula/nginx?utm_source=chatgpt.com)
- [Nginx 命令行参数](https://nginx.org/en/docs/switches.html?utm_source=chatgpt.com)
- [Nginx 官方入门指南](https://nginx.org/en/docs/beginners_guide.html?authuser=0\&utm_source=chatgpt.com)

**建议：** 本地开发使用 8080 端口，生产环境再配置 80/443、域名、HTTPS 和反向代理。