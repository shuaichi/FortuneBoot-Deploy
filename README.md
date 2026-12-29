<div align="center">

# 🚀 FortuneBoot-Deploy（好记官方部署与迁移中心）v1.9.2

**零依赖单容器 · 支持 SQLite 开箱即用与 MySQL 生产集群 · 全面适配主流家用 NAS 与云服务器**

<p align="center">
  <img src="https://img.shields.io/badge/Release-v1.9.2-16a34a.svg" alt="Release v1.9.2">
  <img src="https://img.shields.io/badge/Docker-amd64_%7C_arm64-2496ED.svg" alt="Multi-Arch Docker">
  <img src="https://img.shields.io/badge/Runtime-GraalVM_Native-ea580c.svg" alt="GraalVM Native">
  <img src="https://img.shields.io/badge/TLS-Zero--Domain_HTTPS_8443-0d9488.svg" alt="Zero-Domain HTTPS">
  <img src="https://img.shields.io/badge/License-MIT-3b82f6.svg" alt="MIT License">
  <img src="https://img.shields.io/badge/Author-%E5%BC%9B%E7%A5%9E%E9%99%8D%E4%B8%B4-ff69b4.svg" alt="Author">
</p>

[在线体验](https://demo.fortuneboot.com/) · [官方网站](https://www.fortuneboot.com/) · [后端源码](https://github.com/shuaichi/FortuneBoot-Server) · [前端源码](https://github.com/shuaichi/FortuneBoot-Ui) · [App 下载（iOS / Android）](https://www.fortuneboot.com/archives/hao-ji-appxia-zai)

> 演示站体验账号：`admin` / `admin123`（公网自建部署后请第一时间修改初始密码或配置 `FORTUNEBOOT_ADMIN_PASSWORD`）

</div>

---

## 📦 镜像架构与加速源说明

FortuneBoot 官方 Docker 镜像采用 **GraalVM 25 Native Image 原生机器码 + 内置 Web 前端静态资源** 一体化打包，**单容器即可完整运行，无需额外部署 JVM、Redis 或 Nginx**，内存占用极低，原生支持 `linux/amd64`（x86 软路由 / NAS / 云主机）与 `linux/arm64`（树莓派 / ARM NAS / Apple Silicon）。

| 镜像源 | 推荐场景 | 镜像地址（支持 `:latest`、`:1.9.2` 与 `:1.9` 标签） |
| :--- | :--- | :--- |
| **阿里云镜像仓库（推荐国内用户）** | 国内家庭宽带、NAS、阿里云/腾讯云主机免代理高速拉取 | `registry.cn-hangzhou.aliyuncs.com/chishenjianglin/fortuneboot:latest` |
| **DockerHub 官方源** | 海外服务器或已配置加速器的环境 | `shuaichi/fortuneboot:latest` |

---

## 🔐 先选对你的网络接入模式（重要）

自 **v1.9.0** 起，为保障家庭局域网及无公网域名用户的密码传输安全与移动端 App 证书钉扎（Certificate Pinning），容器默认内置了**零域名自签 HTTPS（`8443` 端口）**，同时也完全兼容传统的**前置反向代理 HTTP（`8080` 端口）**。请根据您的部署拓扑二选一：

| 部署模式 | 适用人群 | 核心端口与环境变量 | 访问方式 |
| :--- | :--- | :--- | :--- |
| **模式 A：零域名 HTTPS 直连（容器默认）** | 局域网 IP / Tailscale / 异地组网直连，没有购买域名或未配外部反代，且希望手机 App 扫码一键安全配对 | 默认已开启（`TLS_ENABLED=true`，映射 `-p 8443:8443`） | **`https://你的IP:8443`**（首次访问浏览器点“高级 -> 继续前往”即可） |
| **模式 B：反向代理 HTTP 模式** | 已有 Nginx / Caddy / 1Panel / 宝塔 / Lucky / Cloudflare Tunnel / 群晖反代负责外部域名 SSL 卸载 | 显式注入 `-e TLS_ENABLED=false -e SERVER_PORT=8080`，映射 `-p 8080:8080` | 由您的外部反代转发至容器 `http://127.0.0.1:8080` |

---

## 🚀 快速部署方案一：SQLite 模式（推荐个人与家庭 NAS，零配置开箱即用）

所有账本数据、上传票据附件、实例加密密钥与自签 TLS 证书均统一持久化在宿主机挂载的 `/data` 目录中。

### 1A. 零域名 HTTPS 直连启动（默认 `8443` 端口）

**使用 `docker run`：**

```bash
docker run -d \
  --name fortuneboot \
  --restart unless-stopped \
  -p 8443:8443 \
  -v ./fortuneboot-data:/data \
  -e SERVER_TIMEZONE=Asia/Shanghai \
  -e TLS_EXTRA_SANS="IP:192.168.1.100" \
  registry.cn-hangzhou.aliyuncs.com/chishenjianglin/fortuneboot:latest
```

> 提示：请将 `TLS_EXTRA_SANS` 中的 `192.168.1.100` 替换为您 NAS 或服务器的实际局域网/组网 IP（多个地址用逗号分隔，例如 `IP:192.168.1.100,IP:100.64.0.8,DNS:nas.local`；若无需自定义也可省略该行）。

**使用 `docker-compose.yml`：**

```yaml
services:
  fortuneboot:
    image: registry.cn-hangzhou.aliyuncs.com/chishenjianglin/fortuneboot:latest
    container_name: fortuneboot
    restart: unless-stopped
    ports:
      - "8443:8443"
    volumes:
      - ./fortuneboot-data:/data
    environment:
      - SERVER_TIMEZONE=Asia/Shanghai
      - TLS_EXTRA_SANS=IP:192.168.1.100
```

### 1B. 反向代理 HTTP 模式启动（传统 `8080` 端口）

若您在容器前方使用 1Panel、宝塔、Nginx、Lucky 或群晖自带反向代理绑定自己的域名 HTTPS，请关闭容器内部自签 TLS 并监听 `8080`：

**使用 `docker run`：**

```bash
docker run -d \
  --name fortuneboot \
  --restart unless-stopped \
  -p 8080:8080 \
  -v ./fortuneboot-data:/data \
  -e TLS_ENABLED=false \
  -e SERVER_PORT=8080 \
  -e SERVER_TIMEZONE=Asia/Shanghai \
  registry.cn-hangzhou.aliyuncs.com/chishenjianglin/fortuneboot:latest
```

**使用 `docker-compose.yml`：**

```yaml
services:
  fortuneboot:
    image: registry.cn-hangzhou.aliyuncs.com/chishenjianglin/fortuneboot:latest
    container_name: fortuneboot
    restart: unless-stopped
    ports:
      - "8080:8080"
    volumes:
      - ./fortuneboot-data:/data
    environment:
      - TLS_ENABLED=false
      - SERVER_PORT=8080
      - SERVER_TIMEZONE=Asia/Shanghai
```

---

## 🐬 快速部署方案二：MySQL 8.0+ / MariaDB 生产级模式

适合已有独立数据库实例、多成员高频并发记账或习惯使用数据库工具直连查询备份的进阶用户。

> **重要提醒**：
> 1. MySQL 版本需为 **MySQL 8.0+**（或兼容窗口函数与 JSON 的 MariaDB 10.6+）。
> 2. **只需创建空数据库，切勿手动导入旧版 SQL**！容器启动后内置的 Flyway 引擎会自动完成 `V1.0.0 ~ V1.9.2` 全部表结构、索引、菜单权限与汇率初始化。

### 第一步：在 MySQL 中创建空库

```sql
CREATE DATABASE IF NOT EXISTS fortune_boot
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```

### 第二步：启动好记容器（以 `docker-compose.yml` 为例）

> 注：即便使用 MySQL 存储结构化账单，**也强烈建议保留 `-v ./fortuneboot-data:/data` 数据卷挂载**，用于持久化账单票据图片附件（`/data/fortuneboot`）、实例固定 JWT/RSA 密钥（避免重启掉登录）以及 TLS 证书！

```yaml
services:
  fortuneboot:
    image: registry.cn-hangzhou.aliyuncs.com/chishenjianglin/fortuneboot:latest
    container_name: fortuneboot
    restart: unless-stopped
    ports:
      - "8443:8443"
      # 若走外部 Nginx/1Panel 反代 HTTP 8080，请改为 "8080:8080" 并添加 TLS_ENABLED=false 与 SERVER_PORT=8080
    volumes:
      - ./fortuneboot-data:/data
    environment:
      - DB_TYPE=mysql
      - DB_HOST=your-mysql-host
      - DB_PORT=3306
      - DB_NAME=fortune_boot
      - DB_USERNAME=root
      - DB_PASSWORD=your_strong_db_password
      - SERVER_TIMEZONE=Asia/Shanghai
```

---

## 🧭 各大 NAS 与服务器面板保姆级图文教程

我们针对主流国产/海外 NAS 系统与运维面板编写了手把手截图教程，点击即可直达官网文档：

| 平台类别 | 平台名称 | 官方图文部署指南 |
| :--- | :--- | :--- |
| **家用 NAS 系统** | **群晖 Synology（DSM 7.x）** | [群晖 Container Manager 部署好记图文教程](https://www.fortuneboot.com/archives/qun-hui-bu-shu-wen-dang) |
| **家用 NAS 系统** | **飞牛私有云 fnOS** | [飞牛 fnOS Docker 部署好记图文教程](https://www.fortuneboot.com/archives/fei-niu-osbu-shu-hao-ji) |
| **家用 NAS 系统** | **绿联 UGOS Pro** | [绿联 NAS UGOS Pro 部署好记图文教程](https://www.fortuneboot.com/archives/lu-lian-ugos-probu-shu-hao-ji) |
| **家用 NAS 系统** | **极空间 ZSpace** | [极空间 Docker 部署好记图文教程](https://www.fortuneboot.com/archives/ji-kong-jian) |
| **家用轻量系统** | **CasaOS** | [CasaOS 应用中心自定义部署好记教程](https://www.fortuneboot.com/archives/casaosbu-shu-hao-ji) |
| **服务器运维面板** | **1Panel 面板** | [1Panel 容器编排与反代部署好记教程](https://www.fortuneboot.com/archives/1panelbu-shu-hao-ji) |
| **服务器运维面板** | **宝塔 Linux 面板** | [宝塔面板 Docker 部署好记教程](https://www.fortuneboot.com/archives/bao-ta-bu-shu-hao-ji) |
| **通用 Linux 主机** | **Docker CLI / Compose** | [Linux Docker 命令行标准部署教程](https://www.fortuneboot.com/archives/dockerming-ling-xing-bu-shu-hao-ji) |

---

## 📱 移动端 App 下载与零域名自签 TLS 扫码配对

- **好记官方 App 下载（支持 iOS & Android）**：[https://www.fortuneboot.com/archives/hao-ji-appxia-zai](https://www.fortuneboot.com/archives/hao-ji-appxia-zai)
- **局域网 / 自签 HTTPS 配对方法**：
  1. **公网受信任 HTTPS 域名**：若您已配置受信任的公网域名证书（如 Let's Encrypt），直接在 App 登录页填写 `https://你的域名` 即可连接。
  2. **零域名自签 HTTPS（`8443` 端口）—— 方式 A（推荐 · Web 端免命令行一键扫码/复制）**：
     - 先在电脑浏览器登录好记 Web 端（如 `https://你的IP:8443`）；
     - 点击右上角头像下拉菜单（或进入「个人中心」）打开 **「连接手机 App」** 弹窗；
     - 弹窗会自动填入当前服务端地址并展示 **64 位 `SHA-256(cert.der)` 证书安全指纹**、8 位视觉复核短码 `TLS-OOB-8` 以及专属配对二维码（`fortuneboot-pin://pair?url=...&fp=...&host=...&port=...`），支持一键复制或直接用好记 App 扫码配对（该接口严格受登录态保护，匿名未登录无法读取）。
  3. **零域名自签 HTTPS（`8443` 端口）—— 方式 B（容器启动日志查看）**：

     ```bash
     docker logs fortuneboot | head -n 45
     ```

     日志顶部会输出 **`[TLS-PIN-AUDIT]` 64 位证书指纹**、`TLS-OOB-8` 短码及终端二维码，使用好记 App 扫码或粘贴完整 64 位指纹即可建立防中间人劫持的加密连接。

---

## 📂 `/data` 数据卷目录结构、备份与平滑升级指南

### 1. `/data` 持久化目录结构

```text
/data
├── fortuneboot.db                    # SQLite 数据库主文件（以及 WAL 模式的 -wal / -shm 文件）
├── fortuneboot/                      # FILE_BASE_DIR：附件安全根目录（用户头像默认存数据库 sys_user_avatar BLOB；超管可在「参数设置」热切换至 attachment/avatar 磁盘子目录并一键无损迁移）
├── .fortuneboot-secrets.properties   # 实例首次启动自动生成的专属 JWT 密钥与 2048 位 RSA 密钥对（0600 权限）
└── tls/                              # 零域名自签 TLS 证书目录（与附件目录严格物理隔离）
    ├── server.crt                    # ECDSA P-256 X.509 v3 SAN 公钥证书（0644）
    └── server.key                    # 自签私钥（强制 0600 权限，若权限过宽容器将拒绝启动防泄漏）
```

### 2. 数据备份建议

- **SQLite 用户**：定期将宿主机挂载的整个 `./fortuneboot-data` 目录打包备份（例如通过群晖 Hyper Backup、飞牛备份或 `tar -czf`），即可 100% 完整保留账单数据、附件、登录密钥与证书指纹。
- **MySQL 用户**：使用 `mysqldump` 定期备份 `fortune_boot` 数据库，并同时备份宿主机的 `./fortuneboot-data` 卷（保留票据附件与密钥）。

### 3. 版本平滑升级指南（`v1.9.0 / v1.9.1 -> v1.9.2` 及 `v1.5.x ~ v1.8.x -> v1.9.2`）

1. **先备份**现有数据库或 `/data` 目录。
2. **从 `v1.9.0` 或 `v1.9.1` 平滑升级到 `v1.9.2`（零 Checksum 冲突、自动补齐存单菜单授权）**：
   - 已部署 `v1.9.0` / `v1.9.1` 的用户直接拉取最新 `:latest` 或 `:1.9.2` 镜像并重启容器后，内置 Flyway 引擎严格保持 `V1.9.0` 与 `V1.9.1` 历史脚本 CRC32 校验和 0 字节漂移，并**自动无损执行 `V1.9.2__upgrade_v1_9_2.sql` 增量脚本**，防主键冲突自动补挂「记账管理 -> 存单管理」菜单、全套子按钮权限及存量角色 `sys_role_menu` 授权（彻底解决存量升级点击「前往存单管理」404 问题），无需任何手工改库操作。
3. **从更早版本（`v1.5.x ~ v1.8.x`）跨版本升级到 `v1.9.2`**：
   - **注意端口变化**：`v1.8.x` 及更早镜像默认监听 `8080` 明文 HTTP；`v1.9.x` 默认开启 `8443` 自签 HTTPS。若前端已接 **Nginx / 1Panel / 宝塔 / Lucky 反代到 `8080`**，请在环境变量中加上 `TLS_ENABLED=false` 和 `SERVER_PORT=8080`；若为 **NAS 局域网 IP 直连**，将端口映射改为 `8443:8443` 后通过 `https://NAS_IP:8443` 访问即可。
   - **非 Root 权限与连续迁移**：容器启动瞬间自动由 `docker-entrypoint.sh` 将旧版 `root` 创建的 `/data` 文件属主平滑迁移至非特权用户 `10001:10001` 并降权运行，随后由 Flyway 按序自动执行至 `V1.9.2__upgrade_v1_9_2.sql`，全程无需人工干预。

---

## ⚙️ 环境变量完整配置手册

| 环境变量 | 适用范围 | 说明 | 容器默认值 |
| :--- | :--- | :--- | :--- |
| `TLS_ENABLED` | 网络/TLS | 是否启用容器内置零域名自签 HTTPS（接外部反代请设 `false`） | `true` |
| `SERVER_PORT` | 网络/TLS | 容器服务监听端口（`TLS_ENABLED=false` 时建议显式设为 `8080`） | `8443` |
| `TLS_EXTRA_SANS` | 网络/TLS | 首次生成自签证书时附加的 IP/DNS SAN 列表（如 `IP:192.168.50.2,DNS:nas.lan`） | 自动探测容器网卡 |
| `FORTUNEBOOT_TLS_CERT_SHA256` | 网络/TLS | Web 端「连接手机 App」展示的 64 位证书 SHA-256 指纹（内置 TLS 开启时由入口脚本自动注入；外部反代使用自签证书时可手动传入） | 内置 TLS 自动注入 |
| `SERVER_TIMEZONE` | 系统基础 | 服务端与周期记账调度时区 | `Asia/Shanghai` |
| `DB_TYPE` | 数据库 | 存储引擎类型：`sqlite` 或 `mysql` | `sqlite` |
| `DB_PATH` | SQLite | SQLite 数据库文件绝对路径 | `/data/fortuneboot.db` |
| `DB_HOST` | MySQL | MySQL / MariaDB 主机地址 | `localhost` |
| `DB_PORT` | MySQL | MySQL / MariaDB 端口 | `3306` |
| `DB_NAME` | MySQL | MySQL 数据库名 | `fortune_boot` |
| `DB_USERNAME` | MySQL | MySQL 用户名 | 空（MySQL 模式必填） |
| `DB_PASSWORD` | MySQL | MySQL 密码 | 空（MySQL 模式必填） |
| `FILE_BASE_DIR` | 存储路径 | 上传票据与归物附件存储目录（严禁指向 `/data/tls`） | `/data/fortuneboot` |
| `FORTUNEBOOT_ADMIN_PASSWORD` | 安全加固 | 首次启动自动将默认 `admin` 初始密码修改为指定强密码 | 空 |
| `FORTUNEBOOT_RANDOMIZE_DEFAULT_ADMIN` | 安全加固 | 设为 `true` 时首次启动自动随机化默认 `admin` 初始密码 | `false` |
| `TOKEN_SECRET` | 安全加固 | 自定义 JWT 签名密钥（不填则自动生成并持久化至 `/data/.fortuneboot-secrets.properties`） | 自动持久化生成 |
| `TOKEN_AUTO_REFRESH_TIME` | 会话续期 | 登录 Token 自动滑动续期时长（分钟） | `21600`（15 天） |
| `RSA_PRIVATE_KEY` / `RSA_PUBLIC_KEY` | 安全加固 | 自定义 2048 位 RSA 密钥对（不填则自动生成并持久化） | 自动持久化生成 |
| `SWAGGER_ENABLE` | 调试安全 | 是否暴露 `/swagger-ui/index.html` 接口文档（公网建议保持 `false`） | `false` |
| `DRUID_STAT_VIEW_ENABLED` | 监控面板 | MySQL 模式下是否开启 `/druid` SQL 监控页 | `false` |
| `DRUID_USERNAME` / `DRUID_PASSWORD` | 监控面板 | Druid 监控页登录账号与密码 | 空 |

---

## 🔄 9快记账（MoneyNote）数据无缝迁移至好记

如果您此前使用过 **9快记账（MoneyNote）**，本仓库提供了经过实测的完整 SQL 迁移脚本与图文指南：

- 📄 **图文详细迁移教程**：[点击查看 `./moneynote_data_migration.md/moneynote_data_migration.md`](./moneynote_data_migration.md/moneynote_data_migration.md)
- 📜 **迁移 SQL 脚本直达**：[点击下载 `9快数据迁移至好记.sql`](./9%E5%BF%AB%E6%95%B0%E6%8D%AE%E8%BF%81%E7%A7%BB%E8%87%B3%E5%A5%BD%E8%AE%B0.sql)

**五步快速迁移摘要：**

1. 确保数据库实例为 **MySQL 8.0+**（若原库为 MySQL 5.7，请先将原库备份导入至 MySQL 8.0 实例中的 `moneynote` 库）。
2. 在同一 MySQL 8.0 实例下新建空库 `fortune_boot`，先启动一次好记容器（配置 `DB_TYPE=mysql` 指向 `fortune_boot`），让 Flyway 自动建好最新版的标准表结构，随后先停止好记容器。
3. 打开本仓库根目录下的 [`9快数据迁移至好记.sql`](./9%E5%BF%AB%E6%95%B0%E6%8D%AE%E8%BF%81%E7%A7%BB%E8%87%B3%E5%A5%BD%E8%AE%B0.sql)，按自身实际情况核对顶部的 4 个变量：

```sql
USE fortune_boot;
SET @new_schema = 'fortune_boot';  -- 好记的新数据库名
SET @old_schema = 'moneynote';     -- 9快记账的旧数据库名
SET @new_user_id = 1;              -- 迁移至好记的目标用户 ID（默认管理员为 1）
SET @old_user_id = 1;              -- 9快记账中要迁出的原用户 ID
```

4. 在数据库客户端执行该迁移脚本。
5. 重新启动好记容器，登录即可看到完整迁入的账本、账户、分类、标签、交易对象与历史账单流水，且启动对账器会自动补齐多币种 `book_converted_amount` 折算字段！

---

## ❓ 常见部署排障 FAQ

1. **升级后通过原来的 `http://IP:8080` 打不开页面？**
   - `v1.9.x`（`v1.9.2`）容器默认开启了 `8443` 自签 HTTPS。请改用 `https://IP:8443` 访问；或者在容器环境变量中添加 `TLS_ENABLED=false` 与 `SERVER_PORT=8080` 切回 `8080` 明文 HTTP 模式。
2. **容器日志提示 `[TLS-PIN-AUDIT] FATAL: Insecure TLS private key permissions` 退出？**
   - 为防止宿主机私钥泄露，好记强制校验 `/data/tls/server.key` 权限必须为 `0600`。若您在宿主机手工执行过 `chmod -R 777` 修改了挂载目录权限，请执行 `chmod 700 ./fortuneboot-data/tls && chmod 600 ./fortuneboot-data/tls/server.key` 后重启容器即可恢复。
3. **重启容器后为什么不需要重新登录了？**
   - 只要正确挂载了 `/data` 数据卷，好记会将自动生成的 JWT 与 RSA 密钥持久化在 `/data/.fortuneboot-secrets.properties`，并将登录会话保存在数据库 `sys_login_token` 表中，容器重启或平滑升级均不会掉登录。

---

## 📅 版本更新日志

| 版本 | 主要变更摘要 |
| :--- | :--- |
| **v1.9.2** | 新增双库幂等防冲突 `V1.9.2` Flyway 增量脚本自动补挂「存单管理」菜单与存量角色授权（严守历史脚本 0 字节漂移与 Druid WallFilter 零注释规范），根治后台无用户线程 `CustomMetaObjectHandler` 刷屏日志，全面重塑 Web 端「单据管理」交互体验（全平台统一「报销单 / 债权单 / 债务单」命名、真实金额 4 张核心大白话 KPI 卡 + 进度条、页内一键确认核对闭环、「款项性质」语义标签与双向快捷记账）。 |
| **v1.9.1** | 独立拆分 `V1.9.1` Flyway 增量迁移脚本（保障 `v1.9.0` 存量库平滑无损升级），新增用户头像「数据库 BLOB / 安全磁盘」双模动态存储与超管一键迁移、Web 端已登录态「连接手机 App」证书指纹一键复制与扫码配对弹窗、存单异日固定付息「次月起付」与 `30/360` 尾差封顶找平、首页资产饼图死锁修复及四套收支配色 58 色对齐。 |
| **v1.9.0** | 新增固定存款（存单）总账-子账本全生命周期管理、纯前端双引擎家庭财富分享长图海报（直发微信）与矢量 A4 分页 PDF、账单无状态关联归物与已售防双计；默认支持 `8443` 零域名自签 HTTPS + App 扫码配对与 `10001` 非 Root 安全降权；合并 12 月全量升级与修复至单一 `V1.9.0` Flyway 脚本。 |
| **v1.8.0 ~ v1.8.1** | 全新单据账本 V2（报销单 / 债权单 / 债务单）、分录幂等审计及历史单据对账安全回填。 |
| **v1.7.0 ~ v1.7.3** | 每日账户余额快照（支撑净资产趋势图）与全实体自定义图标体系。 |
| **v1.6.0** | 新增家庭成员记账与按成员统计收支维度。 |
| **v1.5.0** | 移除 Redis 依赖、新增 SQLite 零配置引擎与多架构 GraalVM Native Image 容器镜像。 |
| **v1.2.0 ~ v1.4.0** | 周期自动记账（Quartz + Cron）、报销/借款单据初版与超级管理员角色体系。 |
| **v1.0.0 ~ v1.1.6** | 多分组/多账本/多币种记账底座、归物（GoodsKeeper）持有成本核算与首页金额隐私显隐开关。 |

---

## 🤝 社区支持与开源协议

- **官方 QQ 交流群**：[![加入QQ群](https://img.shields.io/badge/QQ%E7%BE%A4-1009576058-2563eb.svg)](https://qm.qq.com/q/M2zyt7vxyG)（部署遇到问题可随时进群交流）
- **开源许可证**：[MIT License](LICENSE)。如果觉得好记好用，欢迎给仓库点一颗 **Star ⭐️** 支持我们！