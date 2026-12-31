# Casdoor (Community) — TerraMaster TOS 7 Docker 应用

> **非官方声明**：本应用（App ID: `lfy-casdoor`，发布者：`LFY`）**基于开源项目 Casdoor（Apache-2.0）打包，非官方出品**（Unofficial third-party package based on the open-source Casdoor project, Apache-2.0 License）。
>
> - 上游项目仓库：<https://github.com/casdoor/casdoor>（Apache License 2.0；镜像内 `ee/` 目录受 `ee/LICENSE` 约束，详见 [LICENSE](./LICENSE)）
> - 上游官方文档：<https://casdoor.org/docs/overview>
> - 官方容器镜像：`casbin/casdoor:4.38.0`（Docker Hub，支持 `linux/amd64` 与 `linux/arm64`）
> - **原样分发声明**：本打包工程仅原样引用上游 Docker Hub 官方多架构镜像 `casbin/casdoor:4.38.0`，**未对上游源码或镜像内容进行任何修改、重新编译或二次封装**。`config.ini` 中的 `version` 与镜像标签完全一致（`4.38.0`）。

## 简介

**Casdoor** 是一款以 Web UI 为核心的开源统一身份认证与单点登录（IAM / SSO）平台，让您可在本地 TerraMaster NAS 上集中管理组织、用户、角色与自托管应用的统一登录：

- 支持 **OAuth 2.0、OIDC、SAML、CAS、LDAP、SCIM、WebAuthn、TOTP MFA** 等主流身份协议
- 内置完整 Web 管理控制台（`/web/build` 已预编译打包在官方镜像内）
- 本包默认通过环境变量启用镜像内置的纯 Go **SQLite** 驱动（`modernc.org/sqlite`），零外部数据库依赖即可离线开箱启动，同时支持按需切换至外部 MySQL / PostgreSQL
- 首次启动自动在数据库内生成独立 RSA 签名密钥对（`cert-built-in`），零硬编码密码与私钥

## 非 root 与离线启动架构设计

本包遵循 TerraMaster TOS 7 非 root 安全规范与离线就绪要求，采用 **`casbin/casdoor:4.38.0` + `user: "1000:1000"`**：

1. **原生非 root 运行核查**（核查自上游 `v4.38.0` `Dockerfile`、`main.go`、`conf/conf.go`、`object/ormer.go` 与 OCI 镜像配置）：
   - 官方 `casbin/casdoor:4.38.0`（`STANDARD` 构建目标）基于 `alpine:latest`，已在镜像内原生创建 `casdoor`（UID/GID `1000:1000`）并声明 `USER 1000`，`/server`、`/conf/app.conf`、`/web/build`、`/logs` 属主均为 `1000:1000`。
   - 上游默认 `conf/app.conf` 配置了 `driverName=mysql`、`ldapServerPort=389`（特权端口）、`ldapsServerPort=636`（特权端口）、`radiusServerPort=1812`（默认 `radiusSecret="secret"`）、`socks5Proxy="127.0.0.1:10808"` 与写文件日志 `logs/casdoor.log`（`maxdays:99999`）。
   - 本包通过 Casdoor 原生环境变量覆盖机制（`conf/conf.go:GetConfigString` 优先读取环境变量）：
     - 切换至纯 Go SQLite：`driverName=sqlite`、`dataSourceName=/data/casdoor.db`（落在相对挂载 `./data:/data`，由 TOS 7 安装时自动将属主设为 `1000:1000`）
     - 关闭未映射的特权与冗余监听端口：`ldapServerPort=0`、`ldapsServerPort=0`、`radiusServerPort=0`，避免非 root 绑定 `<1024` 端口报错及默认 `radiusSecret` 暴露
     - 清空默认 `socks5Proxy=`，并将 `logConfig={"adapter":"console"}` 输出至容器 stdout（由 TOS DockerEngine 托管日志轮转，避免容器内 `/logs/casdoor.log` 无限增长）
   - Beego 文件 Session 目录 `./tmp`（`WORKDIR /` 下解析为 `/tmp`，模式 `1777`）可被 `1000:1000` 正常读写；监听容器非特权端口 `8000`（宿主机映射 `18101:8000`）。
2. **100% 离线启动保障**：
   - 前端静态资源（`/web/build`）与 SQLite 引擎全部内置在镜像内，首次建表、初始化内置组织与生成独立 RSA 密钥对（`cert-built-in`）均在本地完成，不发起任何外部网络请求。
   - 注：Casdoor 数据库默认头像/Logo URL 字段会引用上游 `staticBaseUrl`（`https://cdn.casbin.org`），在纯离线浏览器访问时仅影响默认头像图片显示，完全不影响服务启动、`/api/health` 健康检查与所有登录管理功能。

## 安全警告：默认管理员账号与首次初始化（必读）

> **高危安全警告 — 首次安装请立即完成管理员设密与安全加固！**
>
> 1. **全新安装（`v4.38.0` 首次引导设密）**：本包未硬编码 `initAdminPassword` 且未开启 Demo 模式。首次启动时，内置超级管理员账号 **`built-in/admin`** 处于**未设置密码状态**，等待通过浏览器欢迎引导页设置初始密码。**请务必在完成安装后第一时间仅在可信局域网访问 `http://<NAS_IP>:18101` 为 `built-in/admin` 设置高强度密码，切勿在未完成初始设密前将 `18101` 端口暴露至公网或不可信网络**（否则首个访问者可直接接管管理员初始化）！
> 2. **旧库迁移 / Demo 数据风险警告**：如果您导入或迁移了早期版本的 Casdoor 数据库（或自行开启了 `isDemoMode=true`），默认管理员 **`built-in/admin`** 可能存在公开默认密码 **`123`**，且旧版可能使用了源码仓库曾公开的 `cert-built-in` 私钥。**请务必在登录后立即修改 `built-in/admin` 密码、开启 TOTP 多因素认证（MFA），并在「证书」管理中检查并重新生成 `cert-built-in` 密钥对！**
> 3. **公网部署建议**：公网使用 SSO 时，请务必前置 **HTTPS 反向代理**并在容器环境变量中设置 `origin=https://sso.yourdomain.com`，防止登录凭据与会话 Cookie 在明文 HTTP 中传输。

## 安装要求与首次配置

### 运行前提

- TerraMaster **TOS 7.0 及以上**（支持 `x86_64` 与 `aarch64` 双架构）
- 已从 TOS 应用中心安装并启用 **DockerEngine**

### 安装步骤

1. 在 TOS 应用中心搜索 **Casdoor（社区打包版）** 点击安装（或通过开发者工具加载对应架构包 `lfy-casdoor-x86_64.tar.gz` / `lfy-casdoor-aarch64.tar.gz`）。
2. 系统将自动拉取官方镜像 `casbin/casdoor:4.38.0`、创建 `./data` 数据目录并将属主设为 `1000:1000`，首次启动自动初始化 `/data/casdoor.db`（约需数秒至数十秒，取决于设备性能）。
3. 打开 `http://<您的NAS局域网IP>:18101`，按页面提示立即为内置管理员 **`built-in/admin`** 设置强密码并登录控制台。
4. **升级说明**：TOS 7 平台的 Docker 应用升级时请先卸载旧版本（**切勿勾选“同时删除数据”**），再安装新版本，原有 `/Volume<N>/DockerAppData/lfy-casdoor/data/casdoor.db` 将完整保留。

> **发布提示（开发者）**：打包产物 `dist/lfy-casdoor-x86_64.tar.gz` 与 `dist/lfy-casdoor-aarch64.tar.gz` 仅用于上传至仓库 Releases 资产，请勿将 `.tar.gz` 提交到源码仓库根目录。

## 端口说明

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|---|---|---|---|
| `18101` | `8000` | TCP (HTTP) | Casdoor Web 管理控制台、OIDC/OAuth2/SAML SSO 端点与 `/api/health` 健康检查入口（公网访问请前置 HTTPS 反向代理） |

## 数据目录与权限声明（TOS 7 §10.8）

| 权限项 | 说明与用途 |
|---|---|
| 网络：端口 `18101` | 提供 Casdoor Web 控制台与 SSO 认证服务（桥接网络端口映射 `18101:8000`，未使用 `network_mode: host`） |
| 文件系统：`/Volume<N>/DockerAppData/lfy-casdoor/data` | 挂载至容器内 `/data`（`./data:/data`），持久化存储 SQLite 数据库 `casdoor.db`（及可选用户本地存储目录） |
| 用户：`lfy-casdoor`（TOS 平台用户）/ `1000:1000`（容器内非 root UID:GID，对应镜像 `casdoor` 用户） | 非 root 最小权限运行，未启用 `privileged` 特权模式；TOS 7 安装阶段自动将 `./data` 属主设置为 `1000:1000` |
| 共享文件夹：无（`None`） | Docker 应用不创建也不挂载任何 TNAS 共享文件夹 |

## 运行时文件清单（TOS 7 §12.9.6）

| 路径（相对 `/Volume<N>/DockerAppData/lfy-casdoor/` 或容器临时目录） | 用途 | 格式 | 创建时机 | 增长与轮转策略 | 生命周期 |
|---|---|---|---|---|---|
| `data/casdoor.db`（及 SQLite 临时 `-wal`/`-shm`/`-journal` 文件） | Casdoor 主数据库，存储组织、用户、应用、角色、权限与自动生成的 `cert-built-in` RSA 密钥对 | SQLite 3 二进制 | 首次启动自动创建并同步表结构 | 随用户、令牌与审计记录缓慢增长，建议定期备份该文件 | 持久化：重启与重装均保留 |
| 容器内 `/tmp/`（非宿主机挂载） | Beego 默认文件 Session 缓存目录（`SessionProviderConfig = "./tmp"`） | 临时会话文件 | 用户登录 Web 控制台时创建 | 按 Beego Session GC 自动过期清理 | 临时：随容器重建自动清空 |
| 容器标准输出日志（Docker 日志驱动托管） | Casdoor 启动与运行日志（`logConfig={"adapter":"console"}` 输出至 stdout/stderr） | 文本日志 | 容器启动后持续输出 | 由 TOS DockerEngine 日志驱动管理，可通过 `docker logs lfy-casdoor` 查看 | 随容器生命周期管理 |

## 配置与健康检查

- **环境变量**（最小配置、零硬编码密码与密钥）：
  - `TZ=${TZ:-Asia/Shanghai}`：容器时区（支持覆盖；镜像内置 `tzdata`）
  - `driverName=sqlite`、`dataSourceName=/data/casdoor.db`：启用内置纯 Go SQLite 并将数据库持久化至 `/data/casdoor.db`
  - `ldapServerPort=0`、`ldapsServerPort=0`、`radiusServerPort=0`：关闭未映射特权端口与未使用的 RADIUS 监听
  - `socks5Proxy=`：禁用上游默认 `127.0.0.1:10808` 代理探测
  - `logConfig={"adapter":"console"}`：将日志输出至标准输出，避免容器内日志文件无限膨胀
  - 可按需在 TOS 容器管理中额外配置 `origin=https://sso.yourdomain.com`（反代域名），或切换 `driverName=mysql`/`postgres` 连接外部数据库。
- **健康检查**：每 `30s` 通过镜像内置 `curl` 执行 `curl -fsS http://127.0.0.1:8000/api/health`（`timeout: 5s`、`retries: 3`、`start_period: 60s`），与官方 `Dockerfile` 探针路径一致，返回 HTTP `200 OK`。
- **应用元数据**：`x-app-meta.web` 声明 Web 控制台端口 `18101` 与协议 `http`，与 `config.ini` 的 `path` 一致。

## 本地构建

在 `lfy-casdoor/` 目录下执行构建脚本（支持 Linux、macOS 与 Windows Git Bash）：

```bash
cd lfy-casdoor
./build.sh
```

脚本从 `src/` 读取 4 个源文件，自动去除 UTF-8 BOM 并规范化为纯 LF，分别生成 `platform` 为 `x86_64` 与 `aarch64` 的 `config.ini`，打包输出双架构归档并执行完整性与双包一致性自检：

- `dist/lfy-casdoor-x86_64.tar.gz`
- `dist/lfy-casdoor-aarch64.tar.gz`

## 售后与技术支持

- 打包维护者：`LFY`
- 售后联系邮箱：`2160763843a@gmail.com`
- 打包仓库 Issue：<https://github.com/2160763843a-cpu/lfy-casdoor-tos7/issues>
- 上游官方文档：<https://casdoor.org/docs/overview>
- 上游项目仓库：<https://github.com/casdoor/casdoor>

> 问题反馈提示：与 TerraMaster TOS 7 打包适配相关的问题请提交至上方打包仓库 Issue 或发送邮件至维护者邮箱；与 Casdoor 产品功能本身相关的问题请反馈至上游仓库。

## 更新日志

### 4.38.0
- 首次发布，适配 TerraMaster TOS 7.0+（`x86_64` / `aarch64` 双架构）
- 原样引用 Docker Hub 官方多架构镜像 `casbin/casdoor:4.38.0`
- 配置非 root 运行用户（`1000:1000`）、内置纯 Go SQLite 持久化（`./data:/data` -> `/data/casdoor.db`）、100% 离线启动、关闭特权 LDAP/LDAPS 与未使用 RADIUS 监听、console 日志输出、端口映射 `18101:8000`、`/api/health` 健康检查、`x-app-meta` 元数据与完整 26 语言 `lfy-casdoor.lang`

## 许可证与合规声明

- **打包文件许可证**：本仓库中的 TOS 7 打包配置、构建脚本、原创图标与说明文档（`src/`、`build.sh`、`README.md`）采用 **MIT License** 发布，详见 [LICENSE](./LICENSE)。
- **上游软件许可证**：上游项目 **Casdoor**（<https://github.com/casdoor/casdoor>，`Copyright 2021-2026 The Casdoor Authors`）主体代码采用 **Apache License 2.0** 开源；上游官方镜像同时包含 `ee/` 企业版模块，受 `ee/LICENSE`（Casdoor Enterprise License，`Copyright (c) 2026-present Casdoor Inc.`）约束——该许可第 2(b) 条允许无需 License Key 在生产环境使用免费社区功能，第 3(b) 条允许附带该许可原文整包原样再分发。完整未删节的上游 **Apache-2.0** 与 **`ee/LICENSE`** 许可证全文均附于 [LICENSE](./LICENSE)。
- **未修改原样分发声明**：本应用仅通过 `docker-compose.yml` 引用 Docker Hub 官方发布的 `casbin/casdoor:4.38.0` 镜像，未修改或重新编译任何上游 Casdoor 源码或二进制文件。

## Privacy Policy

Privacy policy (data stored on your NAS, retention, user rights, security
measures, third-party sharing, deletion channel):
https://github.com/2160763843a-cpu/lfy-casdoor-tos7/blob/main/PRIVACY.md

Third-party API disclosure: No third-party APIs are called by default. Optional third-party identity providers, if you configure them, exchange authentication data with the provider you choose.
