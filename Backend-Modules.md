# 后端模块概览

> 路径: `backend/src/module/`，19 个子目录，约 80 个源文件

---

## 顶层 `__init__.py`

`module/__init__.py` 为空文件，不重新导出任何内容。所有子模块需显式导入，例如:

```python
from module.conf import settings
from module.models import Bangumi
from module.database import Database
```

---

## 模块总览

| 模块 | 导出内容 | 定位 |
|---|---|---|
| **conf** | `VERSION`, `settings`, `LOG_PATH`, `setup_logger`, `SEARCH_CONFIG` 及常量 | 全局配置与环境常量，几乎所有模块依赖 |
| **models** | `Bangumi`, `RSSItem`, `Torrent`, `User`, `Passkey`, `Config` 等 | 数据模型层，纯 Pydantic/SQLModel，**不依赖任何其他模块** |
| **database** | `Database`, `engine` | SQLite 数据库引擎与仓储层 |
| **downloader** | `DownloadClient` | 下载客户端抽象（qBittorrent/Aria2/Mock） |
| **network** | `RequestContent` | HTTP 客户端封装（支持代理） |
| **security** | *(空)* | JWT 和 WebAuthn 认证逻辑 |
| **ab_decorator** | `timeout`, `qb_connect_failed_wait`, `api_failed`, `locked` | 装饰器工具（重试、超时、互斥锁） |
| **core** | `Program` | 主协调器，整合所有后台循环 |
| **api** | `v1` (FastAPI APIRouter) | REST API 路由层 |
| **manager** | `SeasonCollector`, `Renamer`, `TorrentManager` | 业务逻辑层：重命名、收集、种子管理 |
| **parser** | `TitleParser` | 标题解析（正则/LLM/TMDB/Mikan） |
| **rss** | `RSSAnalyser`, `RSSEngine` | RSS 订阅引擎 |
| **searcher** | `SearchTorrent`, `SEARCH_CONFIG` | 种子搜索（多源） |
| **notification** | `NotificationManager`, `NotificationProvider`, `PROVIDER_REGISTRY` | 通知推送系统 |
| **mcp** | `create_mcp_app` | MCP 协议服务器（LLM 工具调用） |
| **checker** | `Checker` | 静态检查工具（下载器/版本/数据库状态） |
| **update** | `run_migrations`, `first_run`, `start_up`, `version_check` | 启动初始化与版本迁移 |
| **utils** | `save_image`, `load_image` | 工具函数（图片缓存） |

---

## 模块依赖关系

> 箭头方向: `A → B` 表示 "A 依赖于 B"（A 使用 B 的功能）。以下为**直接依赖**关系（不含间接传递）。

```mermaid
graph TD
    subgraph "无依赖"
        models[models - 数据模型]
        utils[utils - 工具函数]
        ab_decorator[ab_decorator - 装饰器]
    end

    subgraph "基础服务"
        conf[conf - 配置与常量]
    end

    subgraph "基础设施"
        network[network - HTTP 客户端]
        checker[checker - 静态检查]
    end

    subgraph "业务层"
        parser[parser - 标题解析器]
        downloader[downloader - 下载客户端]
        notification[notification - 通知系统]
        rss[rss - RSS 引擎]
        searcher[searcher - 种子搜索]
        manager[manager - 文件管理/重命名]
    end

    subgraph "安全与 API"
        security[security - JWT/WebAuthn]
        database[database - 数据库引擎]
        mcp[mcp - MCP 服务器]
        api[api - REST API 路由]
    end

    subgraph "编排层"
        update[update - 启动/迁移]
        core[core - Program 主协调器]
    end

    %% 基础服务依赖
    conf --> models
    conf --> utils

    %% 基础设施依赖
    network --> conf
    network --> models
    checker --> conf
    checker --> models
    checker --> update

    %% 业务层依赖
    parser --> conf
    parser --> models

    downloader --> conf
    downloader --> models
    downloader --> network

    notification --> conf
    notification --> models
    notification --> network
    notification --> database

    rss --> conf
    rss --> models
    rss --> network
    rss --> parser
    rss --> database
    rss --> downloader

    searcher --> conf
    searcher --> models
    searcher --> network
    searcher --> parser
    searcher --> rss

    manager --> conf
    manager --> models
    manager --> parser
    manager --> database
    manager --> downloader
    manager --> rss
    manager --> searcher

    %% 安全与 API 层依赖
    security --> conf
    security --> models
    security --> database
    security --> mcp

    database --> conf
    database --> models
    database --> security

    api --> conf
    api --> models
    api --> core
    api --> database
    api --> security
    api --> network
    api --> parser
    api --> downloader
    api --> rss
    api --> searcher
    api --> manager
    api --> notification

    mcp --> conf
    mcp --> models
    mcp --> downloader
    mcp --> rss
    mcp --> searcher
    mcp --> manager

    %% 编排层依赖
    update --> conf
    update --> models
    update --> utils
    update --> network
    update --> rss

    core --> conf
    core --> models
    core --> checker
    core --> database
    core --> downloader
    core --> notification
    core --> parser
    core --> rss
    core --> manager
    core --> update
```

---

## 模块层级与调用链

```
┌─────────────────────────────────────────────────┐
│                   main.py                        │
│           FastAPI 应用入口/生命周期               │
├─────────────────────────────────────────────────┤
│                   api (路由层)                     │
│     auth │ bangumi │ config │ downloader │ rss   │
│    log │ search │ setup │ passkey │ notification  │
├─────────────────────────────────────────────────┤
│  core (Program)   ───    update                  │
│  ┌─ RSSThread                                    │
│  ├─ RenameThread          checker                │
│  ├─ OffsetScanThread                             │
│  └─ CalendarRefreshThread                        │
├─────────────────────────────────────────────────┤
│  manager     │   rss     │   searcher            │
│  ┌─ Renamer  │ ┌─ Engine │ ┌─ SearchTorrent      │
│  ├─ Collector│ ├─ Analyser│ │                     │
│  └─ Torrent  │ │         │ │                     │
├──────────────┼───────────┼───────────────────────┤
│  parser      │  downloader   │  notification      │
│  ┌─ raw      │  ┌─ QbDownloader  │  Telegram      │
│  ├─ tmdb     │  ├─ Aria2Downloader│  Discord       │
│  ├─ mikan    │  ├─ MockDownloader │  Bark...       │
│  ├─ openai   │  └─ tr_downloader  │               │
│  └─ bgm      │                   │               │
├──────┼───────┼───────────────────┼───────────────┤
│  network (HTTP)     │    security (JWT/WebAuthn)  │
│  ┌─ RequestURL      │    ┌─ jwt                   │
│  ├─ RequestContent  │    ├─ webauthn              │
│  │                  │    └─ auth_strategy         │
├─────────────────────┴───────────────────────────┤
│  database (SQLite/SQLModel/Repository)           │
│  BangumiDB │ RSSDB │ TorrentDB │ UserDB │ PasskeyDB│
├─────────────────────────────────────────────────┤
│  models (Pydantic/SQLModel 定义)                  │
│  conf (配置加载/环境变量/常量)                     │
└─────────────────────────────────────────────────┘
```

---

## 各模块文件清单

### conf — 配置与常量 (6 文件)
| 文件 | 内容 |
|---|---|
| `config.py` | `Settings` 单例，JSON 配置加载/迁移/环境变量注入 |
| `const.py` | `DEFAULT_SETTINGS`、`ENV_TO_ATTR`、`BCOLORS` |
| `log.py` | 日志配置 `setup_logger`、`LOG_PATH` |
| `parse.py` | 配置解析工具 |
| `search_provider.py` | 搜索提供者 URL 模板 |
| `uvicorn_logging.py` | uvicorn 日志处理器 |

### models — 数据模型 (8 文件)
| 文件 | 内容 |
|---|---|
| `bangumi.py` | `Bangumi` 表模型 + `Episode`/`Notification` dataclass |
| `rss.py` | `RSSItem` 表模型 + `RSSUpdate` |
| `torrent.py` | `Torrent` 表模型 + `EpisodeFile`/`SubtitleFile` |
| `user.py` | `User` 表模型 + `UserLogin`/`UserUpdate` |
| `passkey.py` | `Passkey` 表模型 + CRUD 请求模型 |
| `config.py` | `Config` 嵌套配置模型 |
| `api.py` | API 请求体 (`RssLink`, `AddRule`, `ChangeConfig`) |
| `response.py` | `ResponseModel` / `APIResponse` 统一响应格式 |

### database — 数据库 (7 文件)
| 文件 | 内容 |
|---|---|
| `engine.py` | 同步/异步 SQLite 引擎 |
| `combine.py` | `Database` 类（组合所有仓储 + 迁移系统） |
| `bangumi.py` | `BangumiDatabase`（含智能标题匹配） |
| `rss.py` | `RSSDatabase` |
| `torrent.py` | `TorrentDatabase` |
| `user.py` | `UserDatabase` |
| `passkey.py` | `PasskeyDatabase`（异步） |

### downloader — 下载客户端 (6 文件)
| 文件 | 内容 |
|---|---|
| `download_client.py` | `DownloadClient` 外观 |
| `path.py` | `TorrentPath` mixin（路径生成） |
| `exceptions.py` | `ConflictError` |
| `client/qb_downloader.py` | qBittorrent Web API 实现 |
| `client/aria2_downloader.py` | Aria2 JSON-RPC 实现 |
| `client/mock_downloader.py` | 内存模拟实现 |
| `client/tr_downloader.py` | Transmission 空桩 |

### network — HTTP 客户端 (4 文件)
| 文件 | 内容 |
|---|---|
| `request_url.py` | `RequestURL` 共享 HTTP 客户端（支持 SOCKS 代理） |
| `request_contents.py` | `RequestContent` 高级封装 |
| `site/mikan.py` | `rss_parser` XML 解析器 |

### parser — 标题解析器 (10 文件)
| 文件 | 内容 |
|---|---|
| `title_parser.py` | `TitleParser` 外观（整合所有解析策略） |
| `analyser/raw_parser.py` | 正则流水线解析 |
| `analyser/openai.py` | LLM 解析（OpenAI/Azure） |
| `analyser/tmdb_parser.py` | TMDB API 元数据查询 |
| `analyser/mikan_parser.py` | Mikan 页面爬虫 |
| `analyser/bgm_parser.py` | Bangumi.tv 搜索 |
| `analyser/bgm_calendar.py` | Bangumi.tv 日历 |
| `analyser/torrent_parser.py` | 文件路径解析 |
| `analyser/offset_detector.py` | 季/集偏移检测 |

### rss — RSS 引擎 (2 文件)
| 文件 | 内容 |
|---|---|
| `engine.py` | `RSSEngine` 种子拉取/匹配/下发 |
| `analyser.py` | `RSSAnalyser(TitleParser)` RSS→Bangumi 转换 |

### manager — 文件管理 (3 文件)
| 文件 | 内容 |
|---|---|
| `renamer.py` | `Renamer(DownloadClient)` 自动重命名 |
| `collector.py` | `SeasonCollector` 季收集/补番 |
| `torrent.py` | `TorrentManager(Database)` 种子 CRUD |

### api — REST 路由 (13 文件)
| 文件 | 内容 |
|---|---|
| `auth.py` | 登录/登出/刷新 |
| `passkey.py` | WebAuthn 通行密钥 |
| `program.py` | 程序启停/状态 |
| `bangumi.py` | 番剧 CRUD / 偏移 / 归档 |
| `rss.py` | RSS 源管理 / 订阅 |
| `config.py` | 配置读写 |
| `downloader.py` | 下载器种子管理 |
| `search.py` | SSE 流式搜索 |
| `setup.py` | 初始化向导 |
| `log.py` | 日志查看 |
| `notification.py` | 通知测试 |
| `response.py` | `u_response` 统一响应格式化 |

### core — 核心协调器 (5 文件)
| 文件 | 内容 |
|---|---|
| `program.py` | `Program` 主协调器 |
| `status.py` | `ProgramStatus` 运行时状态 |
| `sub_thread.py` | 4 个后台线程（RSS/Rename/OffsetScan/Calendar） |
| `offset_scanner.py` | `OffsetScanner` |

### security — 安全 (4 文件)
| 文件 | 内容 |
|---|---|
| `jwt.py` | JWT 令牌管理 |
| `webauthn.py` | WebAuthn 服务 |
| `auth_strategy.py` | 认证策略（PasskeyAuthStrategy） |
| `api.py` | FastAPI 依赖注入（get_current_user） |

### mcp — MCP 服务器 (4 文件)
| 文件 | 内容 |
|---|---|
| `server.py` | MCP SSE 服务器 |
| `tools.py` | 10 个暴露工具 |
| `resources.py` | 5 个暴露资源 |
| `security.py` | CIDR + Token 访问控制 |

### notification — 通知 (14 文件)
| 文件 | 内容 |
|---|---|
| `base.py` | `NotificationProvider` 抽象基类 |
| `manager.py` | `NotificationManager` |
| `notification.py` | 旧版 `PostNotification` |
| `providers/*.py` | 8 个提供者（Telegram/Discord/Bark/...） |
| `plugin/*.py` | 旧版插件包装 |

### update — 启动/迁移 (5 文件)
| 文件 | 内容 |
|---|---|
| `startup.py` | `start_up()` / `first_run()` |
| `version_check.py` | semver 版本检查 |
| `data_migration.py` | 旧版 data.json 迁移 |
| `cross_version.py` | 跨版本 SQL 迁移 |
| `rss.py` | RSS 数据迁移 |

### checker — 检查工具 (1 文件)
| 文件 | 内容 |
|---|---|
| `checker.py` | `Checker` 静态方法（下载器/数据库/版本检查） |

### ab_decorator — 装饰器 (1 文件)
| 文件 | 内容 |
|---|---|
| `timeout.py` | `timeout` + `qb_connect_failed_wait` + `api_failed` + `locked` |

### utils — 工具 (3 文件)
| 文件 | 内容 |
|---|---|
| `cache_image.py` | `save_image` / `load_image` |
| `bangumi_data.py` | 番剧预置数据 |
| `json_config.py` | JSON 文件读写 |
