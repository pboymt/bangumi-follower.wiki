# Auto_Bangumi 项目分析

> 仓库: [EstrellaXD/Auto_Bangumi](https://github.com/EstrellaXD/Auto_Bangumi)  
> 协议: MIT | 版本: 3.2.4 | 官网: https://www.autobangumi.org

---

## 1. 项目简介

**Auto_Bangumi** 是一个基于 RSS 的全自动番剧下载与整理工具。它订阅 Mikan Project 等动漫种子站的 RSS，自动下载新番剧集，并将文件重命名为 `SxxExx` 标准格式，整理为 `标题/Season XX/` 目录结构，供 Plex/Jellyfin 直接识别。

---

## 2. 项目结构

```
Auto_Bangumi/
├── backend/                    # Python 后端 (FastAPI)
│   ├── pyproject.toml          # 项目配置与依赖
│   ├── uv.lock                 # 依赖锁定 (uv)
│   └── src/                    # 主要源代码
├── webui/                      # Vue 3 前端
│   ├── package.json
│   ├── src/
│   └── vite.config.ts
├── docs/                       # VitePress 文档站
├── Dockerfile                  # 多阶段 Docker 构建
├── entrypoint.sh               # Docker 入口
└── README.md
```

---

## 3. 技术栈

### 后端 (backend/)
| 技术 | 用途 |
|---|---|
| Python 3.13+ | 核心语言 |
| FastAPI + Uvicorn | Web 框架及 ASGI 服务器 |
| SQLModel (SQLAlchemy + Pydantic) | ORM 与数据校验 |
| SQLite (aiosqlite) | 数据库 |
| httpx | 异步 HTTP 客户端 (支持 SOCKS 代理) |
| BeautifulSoup4 | HTML/XML 解析 |
| python-jose + passlib + bcrypt | JWT 认证与密码哈希 |
| webauthn | WebAuthn/FIDO2 通行密钥 |
| OpenAI | 可选的 AI 标题解析 |
| MCP (Model Context Protocol) | LLM 工具调用接口 |
| sse-starlette | 服务端推送事件 |

### 前端 (webui/)
| 技术 | 用途 |
|---|---|
| Vue 3 (Composition API) | 前端框架 |
| TypeScript | 前端语言 |
| Vite | 构建工具 |
| Pinia | 状态管理 |
| Vue Router (文件路由) | 客户端路由 |
| Naive UI | 组件库 |
| UnoCSS | 原子化 CSS |
| Vue I18n | 国际化 (中/英/日) |
| PWA | 渐进式 Web 应用 |

---

## 4. 架构设计

```
┌──────────────────────────────────────────────┐
│                  用户浏览器                     │
├──────────────────────────────────────────────┤
│               Web UI (Vue 3)                  │
├──────────────────────────────────────────────┤
│              FastAPI 后端 (Python)              │
│  ┌────────────────────────────────────────┐  │
│  │  REST API (/api/v1)                    │  │
│  │  auth, bangumi, rss, config,           │  │
│  │  downloader, search, setup, log        │  │
│  ├────────────────────────────────────────┤  │
│  │  核心模块 (module/core/)                │  │
│  │  Program (主协调器)                      │  │
│  │  RSS / Rename / OffsetScan / Calendar   │  │
│  ├────────────────────────────────────────┤  │
│  │  功能模块:                              │  │
│  │  RSS Engine, Download Client,           │  │
│  │  File Manager, Title Parser,            │  │
│  │  Notification, Searcher, Database       │  │
│  ├────────────────────────────────────────┤  │
│  │  MCP Server (/mcp/sse)                  │  │
│  └────────────────────────────────────────┘  │
├──────────────────────────────────────────────┤
│              外部服务                          │
│  qBittorrent / Aria2 · Mikan / DMHY / Nyaa   │
│  TMDB · Bangumi.tv · Telegram / Discord 等    │
└──────────────────────────────────────────────┘
```

---

## 5. 关键设计模式

| 模式 | 用途 |
|---|---|
| **Mixin 模式** | `Program` 继承 `RSSThread`、`RenameThread`、`OffsetScanThread`、`CalendarRefreshThread`，4 种后台任务作为混入组合 |
| **后台任务循环模式** | 每个线程使用 `asyncio.Event` 作为停止信号，`asyncio.Task` 运行无限循环，通过 `await wait_for(event, timeout)` 实现可中断休眠 |
| **单例模式** | `Settings` 作为模块级单例，全局共享配置 |
| **策略模式** | 下载器根据配置动态选择 `QbDownloader` / `Aria2Downloader` / `MockDownloader`，共享统一接口 |
| **上下文管理器** | `DownloadClient`、`Renamer`、`RSSEngine` 等实现异步上下文管理器 (`__aenter__` / `__aexit__`) |
| **仓储模式** | 数据库操作按实体分离: `RSS`、`Bangumi`、`Torrent`、`User`、`Passkey`、`Combine` |
| **提供者模式** | 通知系统 (`NotificationManager`) 和各渠道提供者解耦；搜索系统同样支持多提供者 |

### Mixin 继承链

```
Checker
  └→ ProgramStatus
       ├→ RSSThread          (RSS 订阅监控)
       ├→ RenameThread       (文件重命名)
       ├→ OffsetScanThread   (偏移量扫描)
       └→ CalendarRefreshThread (番剧日历刷新)
              └→ Program     (主程序，组合所有能力)
```

---

## 6. 核心功能

| 功能 | 说明 |
|---|---|
| **RSS 订阅** | 订阅 Mikan Project 等多站 RSS，自动跟踪动画发布 |
| **自动下载** | 监控 RSS 新条目，自动推送到下载客户端 |
| **自动重命名** | 下载完成后解析文件名，重命名为 `SxxExx` 格式 |
| **文件整理** | 按 `标题/Season XX/` 目录结构归档 |
| **季/集偏移量检测** | 自动计算跨季番剧的正确集数 |
| **季中补番** | 中途加入订阅时自动补下当前季已发布的集数 |
| **自定义命名规则** | 支持按组或全局配置命名模板 |
| **TMDB 元数据解析** | 集成 TMDB API 获取标准元数据 |
| **AI 标题解析** | 可选 OpenAI 模型辅助解析复杂标题 |
| **番剧日历** | 配合 Bangumi.tv 显示订阅番剧的播出时间表 |
| **多源搜索** | 内置搜索面板，支持 Mikan/DMHY/Nyaa |
| **通知系统** | 支持 Telegram / Discord / Bark / ServerChan / Pushover / Gotify / WeCom / Webhook |
| **WebAuthn 通行密钥** | 支持指纹/面容/FIDO2 无密码认证 |
| **RSS 连接状态** | 实时显示订阅源健康状态 |
| **番剧归档** | 支持自动或手动归档已完结番剧 |
| **PWA 支持** | 可安装为桌面/移动应用 |
| **MCP 集成** | 开放 `mcp/sse` 端点，LLM 可程序化控制 |
| **国际化** | 简体中文 / English / 日本語 |

---

## 7. 数据流

```
启动 ─→ 数据库初始化/迁移 ─→ 等待下载器就绪
                                │
                    ┌───────────┼───────────┐
                    ↓           ↓           ↓
               RSS 循环   重命名循环   偏移扫描  日历刷新
                    │           │
                    ↓           ↓
           RSS 订阅 → 获取新种子    检查下载完成
           ↓                      ↓
           标题解析                解析文件名
           ↓                      ↓
           匹配订阅番剧            重命名 + 移动
           ↓                      ↓
           推送给下载客户端        发送通知
```

### 后台循环说明

- **RSS 循环**: 按 `rss_time` 间隔运行，查询 RSS → 分析标题 → 匹配番剧 → 下发下载（可选补番）
- **重命名循环**: 按 `rename_time` 间隔运行，检查已完成下载 → 重命名 → 整理目录 → 通知
- **偏移扫描**: 检测非标准季的番剧组偏移
- **日历刷新**: 从 Bangumi.tv 拉取播出日历

---

## 8. API 概览

所有 API 挂载于 `/api/v1` 前缀:

| 路由 | 功能 |
|---|---|
| `/auth/*` | 登录、登出、Token 验证、WebAuthn |
| `/bangumi/*` | 番剧 CRUD、编辑、归档 |
| `/rss/*` | RSS 源 CRUD、手动刷新 |
| `/config/*` | 配置读取/更新 |
| `/downloader/*` | 下载器状态、队列管理 |
| `/search/*` | 多源种子搜索 |
| `/program/*` | 启停/重启/状态/版本 |
| `/log` | SSE 实时日志流 |
| `/setup/*` | 7 步初始化向导 |
| `/mcp/sse` | MCP 服务端端点 |

---

## 9. 数据库

- **引擎**: SQLite + aiosqlite (异步)
- **ORM**: SQLModel (Pydantic + SQLAlchemy)
- **迁移**: 自定义迁移系统 (`combine.py`)，启动时按版本号顺序执行 SQL
- **表**: `bangumi`, `rss`, `torrent`, `user`, `passkey`, `schema_version`
