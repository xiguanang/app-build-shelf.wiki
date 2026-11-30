# Node.js 部署指南（本地打包上传与环境配置）

[English](Deploy-with-Node)

本文档介绍如何在本地编译打包 AppBuildShelf、只上传精简运行产物到 Linux 服务器，并通过「独立 env 文件」或「启动命令直接注入（无 `.env` 文件）」两种方式传入环境变量，配合 `systemd` 或 PM2 在生产环境常驻运行。

## 1. 环境前提

- **服务器 Node.js 版本**：必须为 Node.js 24（`>=24 <25`，项目 `.nvmrc` 锁定为 `24.22.1`）。
- **前置 HTTPS 反向代理**：生产模式（`NODE_ENV` 非 `development` / `test`）要求通过 HTTPS 对外提供服务（`Secure` Cookie 与 iOS 在线安装均强依赖 HTTPS）。
- **无需 C++ 编译工具链**：项目中唯一的原生依赖 `better-sqlite3`（v13）已内置 `linux-x64`、`linux-arm64`、`linuxmusl-x64`、`linuxmusl-arm64` 预编译二进制，其余依赖均为纯 JavaScript。

## 2. 本地打包并上传

在本地执行构建，脚本会编译 TypeScript 并将 `views/` 与 `public/` 一并复制到 `dist/`：

```sh
npm run build
tar -czf app-build-shelf-dist.tar.gz dist package.json package-lock.json LICENSE
```

将压缩包上传到服务器（**不要**上传 `.env`、`data/`、`src/` 或 `tests/`）：

```sh
scp app-build-shelf-dist.tar.gz user@your-server:/tmp/
```

> **服务器完全断网离线场景**：如果服务器无法访问 npm 仓库，可以在本地新建临时目录，先用 `npm ci --omit=dev --ignore-scripts` 安装纯生产 `node_modules`，再连同 `node_modules` 一并打进压缩包上传。由于 `better-sqlite3` 自带全平台预编译文件，只要服务器同样使用 Node.js 24 即可直接运行。

## 3. 服务器目录规划与安装依赖

建议将 **应用代码目录**、**持久化数据目录** 与 **环境配置文件** 分开存放，后续更新版本覆盖 `dist/` 时不会误删数据和配置：

```sh
mkdir -p /srv/app-build-shelf/app /srv/app-build-shelf/data

tar -xzf /tmp/app-build-shelf-dist.tar.gz -C /srv/app-build-shelf/app
cd /srv/app-build-shelf/app
npm ci --omit=dev --ignore-scripts
```

推荐目录结构：

```text
/srv/app-build-shelf/
├── app/        # 解压后的 dist/、package.json、package-lock.json、node_modules/
├── data/       # DATA_DIR：SQLite 数据库、WAL/SHM 文件、已上传安装包
└── app.env     # 选填：外部环境配置文件（采用下方「方式一」时使用）
```

## 4. 环境变量配置（两种方式）

AppBuildShelf 启动时直接读取标准 `process.env`，未引入第三方 `dotenv` 包。你可以按运维习惯任选一种方式：

| 方式 | 适用场景 | 优点 | 注意事项 |
| --- | --- | --- | --- |
| **方式一：独立 env 文件** | 常规服务器部署、需要配置敏感密钥时 | 便于集中维护和收紧权限（`chmod 600`），不污染终端历史 | 放在 `app/` 目录之外，严禁提交到 Git |
| **方式二：启动命令直接注入（无 `.env`）** | 临时测试、发布脚本、运维面板环境变量表单或自包含 `systemd` 配置 | 无需维护额外 `.env` 文件；配合 `npm start` 时优先级高于 `.env` | 不要在交互式命令行里直接敲入密钥，避免写入 Shell 历史记录 |

> **说明**：站点名称、页脚文案、对外站点地址、管理来源白名单、发版环境与构建标签、单包大小上限、管理员会话有效期均保存在 SQLite 中，首次启动后通过 `/setup` 或后台「系统设置」（`/settings`）配置并即时生效，无需写进环境变量。

### 方式一：使用独立 env 文件

创建 `/srv/app-build-shelf/app.env` 并收紧权限：

```dotenv
NODE_ENV=production
HOST=127.0.0.1
PORT=3000

# 必须是绝对路径，且服务运行用户对该目录有读写权限
DATA_DIR=/srv/app-build-shelf/data

# 前置反向代理的实际来源 IP 或 CIDR（逗号分隔）
TRUSTED_PROXY_CIDRS=127.0.0.1/32

# 系统显示语言（zh-CN 或 en）与 IANA 时区
APP_LOCALE=zh-CN
TIME_ZONE=Asia/Shanghai

# 选填：留空时在首次访问 /setup 初始化期间自动生成并持久化到 SQLite
SESSION_SECRET=

# 进程级上传与优雅停机超时（秒）
UPLOAD_TIMEOUT_SECONDS=1800
SHUTDOWN_TIMEOUT_SECONDS=30

# 管理员忘记密码应急重置开关（平时务必保持 false）
PASSWORD_RESET_ENABLED=false
PASSWORD_RESET_SECRET=
```

```sh
chmod 600 /srv/app-build-shelf/app.env
```

使用 Node.js 24 原生 `--env-file` 参数直接启动（模板与静态资源按 `dist/src/server.js` 相对路径定位，不依赖当前工作目录）：

```sh
node --env-file=/srv/app-build-shelf/app.env /srv/app-build-shelf/app/dist/src/main.js
```

*（如果你习惯把 `.env` 放在 `/srv/app-build-shelf/app/.env`，也可以在该目录执行 `npm start`，其等价于 `node --env-file-if-exists=.env dist/src/main.js`。同名的进程环境变量始终优先于 `.env` 文件中的值。）*

### 方式二：启动命令直接注入环境变量（无需 `.env` 文件）

#### Shell 行内前置注入（仅对当前进程生效）

环境变量必须写在 `node` **前面**（写在 `node dist/src/main.js` 后面会被当成命令行参数，不会进入 `process.env`）：

```sh
NODE_ENV=production \
HOST=127.0.0.1 \
PORT=3000 \
DATA_DIR=/srv/app-build-shelf/data \
TRUSTED_PROXY_CIDRS=127.0.0.1/32 \
APP_LOCALE=zh-CN \
TIME_ZONE=Asia/Shanghai \
node /srv/app-build-shelf/app/dist/src/main.js
```

#### 先 `export` 再启动（适合写进启动脚本）

```sh
export NODE_ENV=production
export HOST=127.0.0.1
export PORT=3000
export DATA_DIR=/srv/app-build-shelf/data
export TRUSTED_PROXY_CIDRS=127.0.0.1/32
export APP_LOCALE=zh-CN
export TIME_ZONE=Asia/Shanghai

node /srv/app-build-shelf/app/dist/src/main.js
```

> **安全提醒**：日常启动无需任何必填密钥（`SESSION_SECRET` 留空即可自动生成入库），因此命令行直传非常方便。但若临时需要开启管理员密码重置（传入 `PASSWORD_RESET_SECRET`）或手动指定 `SESSION_SECRET`，建议改用权限为 `600` 的独立 env 文件加载，避免密钥留在 `~/.bash_history` / `~/.zsh_history` 中。

## 5. 生产环境常驻运行

### 推荐方案：`systemd`

先用 `which node` 确认服务器上 Node.js 24 的绝对路径（例如 `/usr/bin/node`），再创建 `/etc/systemd/system/app-build-shelf.service`：

**配合独立 env 文件（方式一）：**

```ini
[Unit]
Description=AppBuildShelf
After=network.target

[Service]
Type=simple
WorkingDirectory=/srv/app-build-shelf/app
EnvironmentFile=/srv/app-build-shelf/app.env
ExecStart=/usr/bin/node /srv/app-build-shelf/app/dist/src/main.js
Restart=on-failure
RestartSec=3
TimeoutStopSec=40

[Install]
WantedBy=multi-user.target
```

**或者不建 env 文件（方式二）：** 将上面的 `EnvironmentFile=...` 替换为多行 `Environment=`：

```ini
Environment="NODE_ENV=production"
Environment="HOST=127.0.0.1"
Environment="PORT=3000"
Environment="DATA_DIR=/srv/app-build-shelf/data"
Environment="TRUSTED_PROXY_CIDRS=127.0.0.1/32"
Environment="APP_LOCALE=zh-CN"
Environment="TIME_ZONE=Asia/Shanghai"
```

*（如需以低权限用户运行，可增加 `User=www-data` 等配置，并确保该用户对 `DATA_DIR` 有读写权限、对 `app.env` 有读权限。）*

加载并设为开机自启：

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now app-build-shelf
sudo systemctl status app-build-shelf
sudo journalctl -u app-build-shelf -f
```

### 备选方案：PM2

- **使用独立 env 文件：**
  ```sh
  pm2 start /srv/app-build-shelf/app/dist/src/main.js \
    --name app-build-shelf \
    --node-args="--env-file=/srv/app-build-shelf/app.env"
  pm2 save
  ```
- **不使用 env 文件（行内注入）：**
  ```sh
  NODE_ENV=production HOST=127.0.0.1 PORT=3000 DATA_DIR=/srv/app-build-shelf/data TRUSTED_PROXY_CIDRS=127.0.0.1/32 \
  pm2 start /srv/app-build-shelf/app/dist/src/main.js --name app-build-shelf --update-env
  pm2 save
  ```

*（修改环境变量后，请执行 `pm2 restart app-build-shelf --update-env` 重新加载。）*

## 6. 反向代理与上线核对

1. **检查本机健康状态**：
   ```sh
   curl -i http://127.0.0.1:3000/healthz
   ```
2. **核对 HTTPS 反向代理配置**：
   - 保留原始 `Host` 请求头，并在代理边缘覆写来自公网的 `X-Forwarded-*` 头。
   - `TRUSTED_PROXY_CIDRS` 须与反代实际来源 IP / CIDR 一致（本机反代填 `127.0.0.1/32`），否则 Express 不会信任 `X-Forwarded-Proto: https`，生产 HTTPS 校验会报错。
   - 调大反代请求体上限至略高于单包上限（默认 250 MiB 建议 Nginx 设置 `client_max_body_size 260m;`），关闭上传请求缓冲（`proxy_request_buffering off;`），并确保代理读写超时覆盖大文件上传耗时。
   - 禁止公网访问 `/healthz`，也不要把 `DATA_DIR` 配置为静态资源目录。
3. **完成首次初始化**：浏览器打开 `https://你的域名/setup`，设置管理员账号与初始站点配置。

## 7. 后续版本升级

1. 先优雅停服待 SQLite 落盘，再完整备份 `/srv/app-build-shelf/data`：
   ```sh
   sudo systemctl stop app-build-shelf
   tar -czf /srv/app-build-shelf/backup-$(date +%Y%m%d-%H%M).tar.gz -C /srv/app-build-shelf data
   ```
2. 替换 `/srv/app-build-shelf/app` 中的 `dist/` 与 `package*.json`，重装生产依赖并重启（不动 `data/` 与 `app.env`）：
   ```sh
   rm -rf /srv/app-build-shelf/app/dist
   tar -xzf /tmp/app-build-shelf-dist.tar.gz -C /srv/app-build-shelf/app
   cd /srv/app-build-shelf/app
   npm ci --omit=dev --ignore-scripts
   sudo systemctl start app-build-shelf
   ```
