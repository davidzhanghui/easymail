<p align="center"><img src="docs/assets/app-icon.png" width="128" alt="EasyMail · 轻邮"></p>

<h1 align="center">EasyMail · 轻邮</h1>

<p align="center">本地优先的多账号邮件客户端与归档工具 · Rust + <a href="https://www.gpui.rs/">GPUI</a> · macOS 原生</p>

<p align="center">
  <a href="https://github.com/davidzhanghui/easymail/releases/latest"><img src="https://img.shields.io/github/v/release/davidzhanghui/easymail?label=下载" alt="Release"></a>
  <a href="https://github.com/davidzhanghui/easymail/actions/workflows/ci.yml"><img src="https://github.com/davidzhanghui/easymail/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/macOS-12%2B-black" alt="macOS 12+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT"></a>
</p>

<p align="center"><a href="README.md">English</a> · 简体中文 · <a href="https://davidzhanghui.github.io/easymail/">官网落地页</a></p>

![主界面](docs/screenshots/02-reader.png)

## 为什么做轻邮

多数现代邮件客户端要么把邮箱塞进网页套壳，要么把邮件中转到第三方云端。**轻邮（EasyMail）** 使用 Rust + GPUI 原生打造：信封、正文、附件与全文索引默认先存在你自己的 Mac 上，断网照样快、界面安静克制，并且随时可以用标准格式导出带走。

## 宣传视频与界面截图

- **交互式官网与 1080p 宣传片**：[https://davidzhanghui.github.io/easymail/](https://davidzhanghui.github.io/easymail/)

| 写信窗口 | 深色主题（夜读） |
| --- | --- |
| ![写信](docs/screenshots/03-compose.png) | ![深色主题](docs/screenshots/05-dark.png) |
| **十一套配色主题** | **账号管理** |
| ![配色主题](docs/screenshots/04-theme.png) | ![账号管理](docs/screenshots/06-accounts.png) |

## 核心功能

- **多账号统一收件箱**：Gmail、Outlook / Microsoft 365、iCloud、Yahoo、Fastmail、网易 163 / 126 / 企业邮、QQ / 腾讯企业邮、阿里邮箱、139、新浪、搜狐、AgentMail，以及任意 IMAP / SMTP 服务器
- **OAuth 浏览器登录**：Outlook / Microsoft 365 支持浏览器授权（XOAUTH2），无需授权码；Gmail 支持填入自有 Google Client ID 登录；自定义服务器支持按邮箱域名自动探测配置（Thunderbird ISPDB）
- **本地优先与离线队列**：邮件信封与正文缓存在本机 SQLite + `.eml` 文件里，离线可读可搜；离线时做的删除 / 移动 / 标记会写入 `pending_ops` 持久化队列，联网后自动送达
- **撤销与 5 秒撤回**：移动 / 删除操作支持 ⌘Z 撤销；发信先进发件箱，默认 5 秒内可撤回，支持定时发送与网络失败退避重试
- **实时收信**：IMAP IDLE / NOTIFY；服务器不支持时可按文件夹勾选实时监听（否则 45 秒轮询），带菜单栏托盘、Dock 角标与系统通知
- **中英文全文搜索**：FTS5 trigram + 中文二元组索引，支持 `from:` `to:` `subject:` `filename:` `in:` `is:unread` `is:starred` `has:attachment` `before:` `after:` `larger:` `smaller:` 与 `-排除词`；常用搜索可保存到侧栏
- **会话视图与时间线**：按 `References` / `In-Reply-To` 合并同一会话，阅读区支持按时间线卡片查看整段对话
- **整理工具**：本地规则（新信自动移动 / 标记 / 归档）、稍后处理、发件人视图（按发件人批量已读 / 退订 / 删除）、一键退订（RFC 8058）、PDF 发票归集、回复模板、日历邀请 RSVP 卡片、联系人与 ⌘K 命令面板
- **隐私与安全**：WKWebView 禁用脚本（`allowsContentJavaScript = false`）且使用非持久化存储，CSP 默认拦截远程图片（可按单封或发件人放行）；显示被拦截的追踪像素数量与域名报告；SPF / DKIM / DMARC 未通过或链接文字与真实地址不符时给出警告；打开链接时自动剔除 `utm_*` 等跟踪参数
- **阅读助手**：自动识别登录验证码（一键复制）与机票 / 火车票 / 酒店行程卡片
- **独立富文本写信窗口**：主窗口可继续翻查邮件；支持回复 / 全部回复 / 转发、签名、附件、内嵌图片，草稿自动保存并同步到服务器「草稿」文件夹
- **十一套配色**：八套浅色（Light、墨绿、酒红、藏蓝、赭石、紫檀、松烟、孔雀）+ 三套深色（夜读、暮蓝、深林），可跟随系统自动切换
- **导入 / 导出 / 加密备份**：导入 `.eml` / `.mbox` 到「本地归档」；导出 `mbox`、`CSV` 或标准 `maildir`；完整备份（附逐封校验报告，支持密码加密为单个 `.embak` 文件）与应用内一键恢复、定时增量导出、账号间断点续传搬家、安全瘦身
- **命令行与只读 AI 接入**：`easymail-cli` 可在终端检索 / 阅读 / 导出本地邮件库，并提供只读 stdio MCP 与本机 HTTP 接口（`127.0.0.1:47321`）。默认关闭，在「工具 → 本地接口」里按账号、文件夹精确授权
- **代理与连接诊断**：SOCKS5 / HTTP（含认证）可按账号开启，首次启动自动探测常见本机代理端口；内置「代理 → DNS → 端口 → TLS → 登录」逐步连接诊断

## 系统架构

```mermaid
flowchart TB
  UI["GPUI 原生界面 (src/ui/*)<br/>11 套配色 · 独立写信窗 · ⌘K 命令面板"] --> Engine["同步引擎 (src/core/engine.rs)<br/>按账号 Tokio Worker · IDLE 监听 · 极速读信连接"]
  UI --> WebView["无脚本沙箱 WKWebView (src/webview.rs)<br/>禁用 JS · CSP 拦截追踪像素"]
  Engine --> Pending["持久化队列 (src/core/pending.rs)<br/>离线移动 / 删除 / 标记排队"]
  Engine --> IMAP["IMAP / SMTP / OAuth2 (src/core/{imap,smtp,oauth}.rs)<br/>支持按账号 SOCKS5 / HTTP 代理"]
  Engine --> Store["本地存储 (src/core/db.rs)<br/>SQLite WAL + FTS5 二元组索引 + .eml 缓存"]
  CLI["easymail-cli 与只读 MCP (src/bin/easymail-cli.rs · src/core/mcp.rs)<br/>6 个只读工具 · mcp-audit.log · 127.0.0.1:47321"] --> Store
```

## 安装（`v1.2.1`）

从 [Releases](https://github.com/davidzhanghui/easymail/releases/latest) 下载 `EasyMail-<版本>.dmg`（如 `EasyMail-1.2.1.dmg`，Apple Silicon 与 Intel 通用二进制，支持 macOS 12+），把「**轻邮.app**」拖入「应用程序」。

应用暂未经 Apple 公证，首次打开若提示「已损坏，无法打开」，在终端执行一次：

```bash
xattr -cr /Applications/轻邮.app
```

## 构建与运行

需要 macOS 与 Rust（版本由 `rust-toolchain.toml` 固定，`rustup` 会自动安装）。

```bash
cargo run                     # 开发运行
scripts/restart.sh            # 退出旧实例 → debug 增量构建 → 以 .app 形式启动（-n 不构建，-f 前台看日志）
scripts/check.sh              # 质量检查：fmt → clippy → 单元测试 → GreenMail 端到端 → 界面端到端
scripts/check.sh --no-ui      # 跳过需要图形会话的界面测试
scripts/build.sh              # 打包 dist/轻邮.app 与 DMG（arm64 + x86_64 通用二进制）
scripts/screenshots.sh        # 用演示数据重新生成 docs/screenshots/
scripts/bench.sh [封数]        # 大库性能基准（默认 10 万封合成邮件，临时目录，跑完即删）
scripts/push-tag.sh           # 按 Cargo.toml 版本打 tag 并推送，触发 GitHub Actions 发布 Release
```

端到端测试用本机的 [GreenMail](https://greenmail-mail-test.github.io/greenmail/)（Java 11+，不用 Docker）提供真实的 IMAP / SMTP。jar 不在仓库里，`scripts/fetch-greenmail.sh` 会按固定版本与校验和下载到 `tools/`（`scripts/check.sh` 会自动调用）。

解析器的 fuzz 目标在 `fuzz/`（`cargo +nightly fuzz run parse_message`，需要 `cargo install cargo-fuzz`）；稳定版上 `cargo test` 也会跑一轮随机变异测试。

### 性能参考

`scripts/bench.sh` 在 Apple Silicon（M 系列）上、10 万封邮件的结果（中位数）：

| 场景 | 耗时 |
| --- | --- |
| 收件箱首屏 60 封（含计数） | ~1 ms |
| 翻页 | ~2 ms |
| 全文搜索（中文两字 / 英文词 / 组合条件） | 22–28 ms |
| 会话视图首屏 | ~160 ms |
| 发件人汇总前 200 | ~95 ms |

## 命令行与只读 MCP

打包后的 `轻邮.app/Contents/MacOS/easymail-cli` 直接读本地邮件库（只读，不需要打开 App）：

```bash
easymail-cli search "from:bob 发票 after:2025-01" --limit 20
easymail-cli show 1234
easymail-cli attachments 1234
easymail-cli attachment 1234 0
easymail-cli export mbox ~/out.mbox "is:starred"
easymail-cli backup ~/Backups
easymail-cli mcp          # 以 stdio 方式运行只读 MCP 服务器
```

读取邮件（含 MCP、本机 HTTP）**默认关闭**。在 App「工具 → 本地接口」打开总开关，并可按账号、文件夹收窄范围。导出和完整备份不走这个开关。

在支持 MCP 的 AI 工具里这样配置（工具：`search_mail` / `read_mail` / `list_attachments` / `get_attachment` / `list_folders` / `mail_stats`，全部只读，不能发信或删信；正文和附件会标成「不可信内容」）：

```json
{
  "mcpServers": {
    "easymail": {
      "command": "/Applications/轻邮.app/Contents/MacOS/easymail-cli",
      "args": ["mcp"]
    }
  }
}
```

每次工具调用都会追加记录到数据目录的 `mcp-audit.log`，在「工具 → 本地接口」里可以查看和清空。同一套只读工具也可以走本机 HTTP（默认关闭，只监听 `127.0.0.1:47321`，需要 Bearer 令牌，并且本地接口总开关也要开着）。

## 数据目录

默认 `~/Library/Application Support/EasyMail/data`，可用环境变量 `EASYMAIL_DATA_DIR` 覆盖。

| 文件 / 目录 | 内容 |
| --- | --- |
| `easymail.db` | SQLite 数据库（WAL） |
| `eml/<账号>/<邮件>.eml` | 邮件原文缓存 |
| `uploads/` | 写信时添加的附件（发出后清理） |
| `master.key` | 加密邮箱密码用的主密钥（0600）。**备份数据目录时它和数据库在一起，请妥善保管** |
| `easymail.log` | 运行日志（5 MB 轮转，`EASYMAIL_LOG=debug` 调高级别） |
| `panic.log` | 崩溃信息（下次启动时会提示） |
| `mcp-audit.log` | MCP / 命令行工具的调用记录 |

## 目录结构

```text
easymail/
├── Cargo.toml                  # Crate 配置（v1.2.1）与依赖清单
├── README.md                   # 英文主文档
├── README_ZH.md                # 简体中文完整文档
├── wrangler.toml               # Cloudflare Workers 静态托管配置（./docs）
├── assets/                     # 应用图标、logo.svg、AppIcon.icns 与内置 UI SVG 图标
├── docs/                       # GitHub Pages 落地页、实机截图、宣传片与三比例封面
│   ├── index.html              # 中英双语交互落地页
│   ├── screenshots/            # 实机界面截图（01-main.png ~ 09-blocked.png）
│   └── assets/                 # app-icon.{svg,png}、easymail-promo.mp4、promo-poster.png、covers/
├── examples/                   # 演示数据生成器（seed_demo.rs）
├── fuzz/                       # 解析器模糊测试目标
├── locales/                    # 界面翻译词典（en.tsv）
├── scripts/                    # build.sh、check.sh、restart.sh、bench.sh、screenshots.sh
├── src/
│   ├── main.rs                 # 桌面端 GUI 主入口
│   ├── bin/easymail-cli.rs     # CLI 与 stdio MCP 入口
│   ├── core/                   # 同步引擎、IMAP/SMTP、OAuth2、SQLite/FTS5、MCP、备份与加密
│   ├── ui/                     # GPUI 视图、11 套配色、独立写信与阅读窗口
│   └── webview.rs              # 无脚本沙箱 WKWebView 宿主与 CSP 拦截
├── tests/                      # 单元测试、GreenMail 端到端与 UI 集成测试
└── vendor/                     # 本地修改版 GPUI 0.2.2（中文字体挑选、避头尾、截图补丁）
```

## 安全与隐私

- 没有任何遥测与统计。App 只会访问以下网络地址：
  - 你配置的邮件服务器（及代理）；
  - 你点「显示图片」或把发件人加入白名单后放行的远程图片；
  - 检查更新：每天最多一次请求 GitHub Releases 的公开接口，不带任何设备标识；可在「账号与设置 → 设置」里关闭；
  - 仅在你点「立即更新」时：从 GitHub Releases 下载新版 dmg。更新包先用内置公钥校验 Ed25519 签名和 SHA-256，通过才会安装，之后自动重启；不签名的发布只提示、不自动安装；
  - 仅在你主动操作时：OAuth 登录（Microsoft / Google 授权服务器）、按邮箱自动查找服务器配置（域名自身的 autoconfig 与 Thunderbird 公共配置库）、一键退订（请求发件人提供的退订地址）。
- 邮箱密码 / OAuth 令牌用 AES-256-GCM 加密后存在本机数据库，密钥在 `master.key`（0600）。不设密码的完整备份会包含 `master.key`；设置密码后生成 `.embak` 单文件加密归档（PBKDF2-HMAC-SHA256 60 万轮 + AES-256-GCM 分块加密）。
- 邮件正文（`.eml` 与数据库）在本机不额外加密，依赖系统的 FileVault 全盘加密，建议开启。
- 发现安全问题请看 [SECURITY.md](SECURITY.md)，不要直接公开提 issue。

### Outlook / Microsoft 365 的 OAuth

内置的 Client ID 在 Azure 中注册为「移动和桌面应用程序」，重定向 URI 为 `http://localhost`，支持任意组织账号与个人 Microsoft 账号。若你的组织要求使用自己的应用注册，在「账号与设置 → 设置」里填入你的 Client ID 即可（同样需要 `IMAP.AccessAsUser.All`、`SMTP.Send`、`offline_access` 权限）。Gmail 的 OAuth 需要你在 Google Cloud 创建「桌面应用」凭据并填入 Client ID / Secret；不填则继续用应用专用密码。

### 已知限制

- 界面默认使用简体中文（支持在设置 → 语言切换至英文 `locales/en.tsv`）。
- 基于 GPUI 的自绘界面对 VoiceOver 等辅助功能的支持有限（GPUI 尚未提供完整的无障碍树）。
- 应用暂未公证；主密钥存放在数据目录而不是钥匙串。

## 「轻系列」家族产品 · [Easy Series](https://easy-series.zkf15138.workers.dev/)

| 产品 | 中文名 | 定位 | 仓库地址 |
| --- | --- | --- | --- |
| **EasyLib** | 轻阅 | 零第三方 Swift 依赖的 iOS/iPadOS 电子书阅读、RSS/AIHOT 与 AI 伴读工作台 | [davidzhanghui/easylib](https://github.com/davidzhanghui/easylib) |
| **EasyBook** | 轻书 | 42 本经典、777 篇问题导向深度拆书静态文库 | [davidzhanghui/easybook](https://github.com/davidzhanghui/easybook) |
| **EasyGame** | 轻游 | 31 款零依赖经典小游戏合集（Web & Tauri v2 桌面端） | [davidzhanghui/easygame](https://github.com/davidzhanghui/easygame) |
| **EasyMail** | **轻邮** | **本地优先的多账号 macOS 邮件客户端与归档工具** | [davidzhanghui/easymail](https://github.com/davidzhanghui/easymail) |
| **EasyBar** | 轻吧 | macOS 划词工具条与十二合一桌面工作台（Pure Swift） | [davidzhanghui/easybar](https://github.com/davidzhanghui/easybar) |
| **EasyLark** | 轻雀 | 纯本地块级文档编辑器，集成画板、草图、电子表格与多维表 | [davidzhanghui/easylark](https://github.com/davidzhanghui/easylark) |

## 参与贡献与文档

欢迎 issue 与 PR，请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 与 [行为准则](CODE_OF_CONDUCT.md)。更新记录见 [CHANGELOG.md](CHANGELOG.md)。

- [邮件服务商的怪癖](PROVIDER_QUIRKS.md)
- [vendor/gpui 补丁清单](vendor/PATCHES.md)
- [第三方许可声明](THIRD_PARTY_NOTICES.md)

## 许可

[MIT](LICENSE)。`vendor/gpui` 为 Apache-2.0，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
