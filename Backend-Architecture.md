# Auto_Bangumi 后端详细分析

> 版本: 3.2.4 | Python: 3.13+ | 框架: FastAPI | 数据库: SQLite (SQLModel)

---

## 目录

1. [项目结构](#1-项目结构)
2. [入口与应用](#2-入口与应用)
3. [核心模块 (module/core)](#3-核心模块-modulecore)
4. [API 路由层 (module/api)](#4-api-路由层-moduleapi)
5. [数据库模块 (module/database)](#5-数据库模块-moduledatabase)
6. [数据模型 (module/models)](#6-数据模型-modulemodels)
7. [配置模块 (module/conf)](#7-配置模块-moduleconf)
8. [下载器模块 (module/downloader)](#8-下载器模块-moduledownloader)
9. [文件管理模块 (module/manager)](#9-文件管理模块-modulemanager)
10. [解析器模块 (module/parser)](#10-解析器模块-moduleparser)
11. [RSS 引擎模块 (module/rss)](#11-rss-引擎模块-modulerss)
12. [搜索模块 (module/searcher)](#12-搜索模块modulesearcher)
13. [网络模块 (module/network)](#13-网络模块-modulenetwork)
14. [通知模块 (module/notification)](#14-通知模块-modulenotification)
15. [安全模块 (module/security)](#15-安全模块-modulesecurity)
16. [MCP 模块 (module/mcp)](#16-mcp-模块-modulemcp)
17. [更新模块 (module/update)](#17-更新模块-moduleupdate)
18. [工具模块 (module/utils)](#18-工具模块-moduleutils)

---

## 1. 项目结构

```
backend/
├── pyproject.toml              # 项目配置 (Python 3.13+, 依赖定义)
├── uv.lock                      # uv 依赖锁定
├── dev.sh                       # 开发脚本
├── scripts/
│   └── pip-lock-version.sh
└── src/
    ├── main.py                  # 生产入口: FastAPI 应用
    ├── dev_server.py            # 开发入口: 跳过下载器检查
    ├── test_passkey_server.py   # WebAuthn 测试工具
    ├── module/                  # 核心模块包
    │   ├── __init__.py
    │   ├── ab_decorator/        # 装饰器 (重试/超时/锁)
    │   ├── api/                 # REST API 路由 (13个文件)
    │   ├── checker/             # 静态检查工具
    │   ├── conf/                # 配置管理
    │   ├── core/                # 核心协调器 (Program)
    │   ├── database/            # 数据库层 (仓储模式)
    │   ├── downloader/          # 下载客户端 (策略模式)
    │   ├── manager/             # 文件管理/重命名
    │   ├── mcp/                 # MCP 服务器 (LLM 工具集成)
    │   ├── models/              # SQLModel/Pydantic 数据模型
    │   ├── network/             # HTTP 客户端
    │   ├── notification/        # 通知系统 (提供者模式)
    │   ├── parser/              # 标题解析器 (策略模式)
    │   ├── rss/                 # RSS 引擎
    │   ├── searcher/            # 种子搜索
    │   ├── security/            # JWT + WebAuthn 安全
    │   ├── update/              # 升级/迁移
    │   └── utils/               # 工具函数
    └── test/                    # 测试套件 (40+ 文件)
```

---

## 2. 入口与应用

### 2.1 `main.py` — 生产入口

- 创建 FastAPI 应用，挂载 CORS、API v1 路由、MCP SSE 端点
- 使用 `@asynccontextmanager` lifespan，启动时调用 `Program.startup()`
- 生产模式下提供前端 SPA 静态文件服务 (Jinja2 + 静态目录)
- 开发模式下重定向到 `/docs` (Swagger UI)
- 支持海报图片服务（含路径穿越防护）

```
FastAPI Lifespan:
  startup → asyncio.Task(program.startup())
  shutdown → await program.stop()
```

**关键挂载:**
- `/api` → v1 路由聚合
- `/mcp` → MCP SSE 服务器
- `/posters/{path}` → 海报图片

### 2.2 `dev_server.py` — 开发入口

- 跳过下载器检查，适合前端开发
- 排除 `program` 路由（其会阻塞无下载器的环境）
- 提供 `/status` 桩返回 `{"status": True, "version": "dev"}`
- 允许所有 CORS 来源

---

## 3. 核心模块 (module/core)

### 3.1 架构: Mixin 继承链

```
Checker (module/checker)
  └── ProgramStatus (status.py)
       ├── RSSThread (sub_thread.py)
       ├── RenameThread (sub_thread.py)
       ├── OffsetScanThread (sub_thread.py)
       └── CalendarRefreshThread (sub_thread.py)
              └── Program (program.py)
```

### 3.2 `Checker` — 静态检查工具

纯静态方法类，无实例状态。提供所有"能否做 X？"检查:

| 方法 | 功能 |
|---|---|
| `check_renamer()` | `settings.bangumi_manage.enable` |
| `check_analyser()` | `settings.rss_parser.enable` |
| `check_first_run()` | 检查 `.setup_complete` 标记 |
| `check_version()` | 委托 `update.version_check()` |
| `check_database()` | 检查 `data/data.db` 是否存在 |
| `check_img_cache()` | 检查/创建 `data/posters/` |
| `check_downloader()` | 异步 HTTP 检查 qBittorrent 连通性 |

### 3.3 `ProgramStatus` — 运行时状态

继承 `Checker`，添加运行时状态追踪:

- `_tasks_started (bool)` — 后台任务是否已启动
- `_downloader_status (bool)` — 下载器连通性（60秒缓存）
- `stop_event / lock / event` — asyncio 同步原语

**属性:** `is_running`, `is_stopped`, `downloader_status`, `enable_rss`, `enable_renamer`, `first_run`, `legacy_data`, `version_update`, `database`, `img_cache`

### 3.4 后台线程模式 (sub_thread.py)

每个线程遵循相同的模式:

```
asyncio.Event(stop_signal) + asyncio.Task(coro)
  → while not stop_event.is_set():
      await asyncio.wait_for(stop_event.wait(), timeout=N)
```

#### RSSThread — RSS 轮询

```
rss_loop():
  async with DownloadClient(), RSSEngine():
    engine.rss.search_aggregate()     # 获取活跃 RSS
    analyser.rss_to_data(rss, engine) # 解析并存储
    engine.refresh_rss(client)        # 下发下载
    if eps_complete: eps_complete()   # 季中补番
```
间隔: `settings.program.rss_time`

#### RenameThread — 文件重命名

```
rename_loop():
  async with Renamer():
    renamer.rename()                  # 处理已完成下载
    if enabled: send_notifications()
```
间隔: `settings.program.rename_time`

#### OffsetScanThread — 偏移扫描

```
scan_loop():
  await asyncio.sleep(60)            # 首次延迟
  scanner.scan_all()                 # TMDB 偏移检测
```
间隔: 6 小时

#### CalendarRefreshThread — 日历刷新

```
calendar_loop():
  await asyncio.sleep(120)           # 首次延迟
  TorrentManager.refresh_calendar()  # 从 Bangumi.tv 拉取
```
间隔: 24 小时

### 3.5 `Program` — 主协调器

```
启动序列:
  startup()
    ├── first_run? → 初始化 → return
    ├── legacy_data? → data_migration()
    ├── version_update? → from_30_to_31() → from_31_to_32()
    │   else → run_migrations()
    ├── 缓存海报图片
    └── start()
          ├── settings.load()
          ├── 下载器健康检查 (最多10次×30秒)
          ├── rename_start() (if enabled)
          ├── rss_start() (if enabled)
          ├── scan_start() (always)
          └── calendar_start() (always)
```

---

## 4. API 路由层 (module/api)

所有 API 挂载于 `/api/v1` 前缀，除 `setup` 外均需 JWT 认证。

### 4.1 `__init__.py` — 路由聚合

聚合 11 个子路由到一个 `APIRouter` 中。

### 4.2 路由概览

| 文件 | 前缀 | 端点 | 功能 |
|---|---|---|---|
| `auth.py` | `/auth` | 4 | 登录/登出/刷新/更新凭据 |
| `passkey.py` | `/passkey` | 6 | WebAuthn 注册/认证/管理 |
| `program.py` | 根级 | 6 | 启停/重启/状态/关机 |
| `bangumi.py` | `/bangumi` | 21 | 番剧 CRUD/归档/偏移/日历 |
| `rss.py` | `/rss` | 14 | RSS 源 CRUD/刷新/分析/订阅 |
| `config.py` | `/config` | 2 | 配置读/写（敏感字段掩码） |
| `downloader.py` | `/downloader` | 5 | 种子列表/暂停/恢复/删除/标记 |
| `search.py` | `/search` | 4 | 多源搜索（SSE 流式） |
| `setup.py` | `/setup` | 5 | 初始化向导 |
| `log.py` | `/log` | 2 | 日志查看/清空 |
| `notification.py` | `/notification` | 2 | 通知测试 |

### 4.3 `response.py` — 统一响应格式

`u_response(response_model)` — 将 `ResponseModel` 转为 `JSONResponse`，包含双语内容 `{msg_en, msg_zh}`。

### 4.4 关键端点详情

**auth.py:**
- `POST /login` — 用户名/密码认证，发放 JWT (1天过期)，设置 HttpOnly cookie
- `GET /refresh_token` — 刷新 JWT
- `POST /update` — 更新用户凭据

**setup.py:**
- `GET /status` — 检查是否需要首次设置
- `POST /test-downloader` — 测试 qBittorrent 连接（含安全验证，禁止内网）
- `POST /test-rss` — 测试 RSS 源
- `POST /test-notification` — 测试通知渠道
- `POST /complete` — 完成设置（保存凭据+配置+可选添加 RSS）

**bangumi.py** (最复杂，21 端点):
- `GET /get/all` — 获取所有番剧
- `PATCH /update/{id}` — 更新番剧规则
- `POST /detect-offset` — 检测季/集偏移
- `GET /suggest-offset/{id}` — 建议偏移量
- `GET /needs-review` — 需要人工审核的番剧
- `PATCH /archive/{id}` / `unarchive/{id}`
- `GET /refresh/metadata` — 批量刷新元数据并自动归档已完结系列

**search.py:**
- `GET /search/bangumi` — SSE 流式搜索结果，边搜边返回
- `GET /provider` / `PUT /provider/config` — 搜索提供者管理

**downloader.py:**
- `POST /torrents/tag/auto` — 自动标记未标记种子（按名称/路径匹配）
- `POST /torrents/tag` — 手动标记种子绑定番剧 ID

---

## 5. 数据库模块 (module/database)

### 5.1 架构: 仓储模式

```
Database(Session) — 组合所有子仓储，管理迁移
  ├── BangumiDatabase — 番剧 CRUD + 智能匹配
  ├── RSSDatabase — RSS 源 CRUD
  ├── TorrentDatabase — 种子 CRUD
  └── UserDatabase — 用户 CRUD

PasskeyDatabase — 异步引擎 (aiosqlite)，WebAuthn 专用
```

### 5.2 引擎配置 (`engine.py`)

- **同步引擎:** `sqlite:///data/data.db`（主引擎）
- **异步引擎:** `sqlite+aiosqlite:///data/data.db`（Passkey 专用）
- 通过 `@event.listens_for` 启用 `PRAGMA foreign_keys=ON`

### 5.3 迁移系统 (`combine.py`)

当前 `CURRENT_SCHEMA_VERSION = 9`。迁移历史:

| 版本 | 变更 |
|---|---|
| 1 | 添加 `air_weekday` 列 |
| 2 | 添加连接状态列 (connection_status, last_checked_at, last_error) |
| 3 | 创建 passkey 表 (WebAuthn) |
| 4 | 添加 `archived` 列 |
| 5 | 重命名 `offset` → `episode_offset`，添加 `season_offset`、`needs_review` |
| 6 | 添加 `qb_hash` 列 |
| 7 | 添加偏移建议列 (`suggested_season_offset`, `suggested_episode_offset`) |
| 8 | 添加 `title_aliases` (JSON 列表，用于多标题匹配) |
| 9 | 添加 `weekday_locked` (禁止自动覆盖周几) |

**迁移特性:** 幂等性检查（避免重复迁移）、NULL 默认值回填、兼容旧版 `migrate()`。

### 5.4 仓储操作

#### BangumiDatabase (核心，693 行)

| 方法 | 功能 |
|---|---|
| `add(data)` | 插入新番剧；检测精确/语义重复，重复时合并为别名 |
| `add_all(datas)` | 批量插入，组内去重 |
| `match_list(torrents, rss_link)` | **核心匹配引擎**：正则匹配种子名→番剧 |
| `match_torrent(torrent_name)` | 单种子匹配（返回最长匹配模式） |
| `search_all()` | 全量查询（5 分钟 TTL 缓存） |
| `not_complete()` / `not_added()` | 未收齐/未添加的番剧 |
| `archive_one()` / `unarchive_one()` | 归档切换 |
| `needs_review()` / `set_needs_review()` / `clear_needs_review()` | 偏移审核管理 |
| `add_title_alias()` | 追加标题别名（JSON 字段） |

#### TorrentDatabase

| 方法 | 功能 |
|---|---|
| `check_new(torrents)` | 去重过滤器（返回未见过的种子） |
| `search_by_qb_hash(hashes)` | 通过 qBittorrent hash 查询 |
| `update_qb_hash(torrent_id, hash)` | 更新下载前后关联 |

#### RSSDatabase

| 方法 | 功能 |
|---|---|
| `add(data)` | 按 URL 去重添加 RSS 源 |
| `search_active()` / `search_aggregate()` | 活跃/聚合型 RSS 源 |
| `enable/disable_batch(ids)` | 批量启停 |

---

## 6. 数据模型 (module/models)

### 6.1 表模型 (SQLModel, `table=True`)

| 模型 | 表 | 关键字段 |
|---|---|---|
| `Bangumi` | `bangumi` | `official_title`, `title_raw`(索引), `season`, `episode_offset`, `season_offset`, `group_name`, `dpi`, `source`, `subtitle`, `filter`, `rss_link`, `deleted`(索引), `archived`(索引), `needs_review`, `title_aliases`, `air_weekday`, `weekday_locked` |
| `RSSItem` | `rssitem` | `url`(索引), `parser`(默认"mikan"), `aggregate`, `enabled`, `connection_status` |
| `Torrent` | `torrent` | `bangumi_id`(FK), `rss_id`(FK,索引), `name`, `url`(索引), `qb_hash`(索引), `downloaded` |
| `User` | `user` | `username`(4-20字符), `password`(bcrypt) |
| `Passkey` | `passkey` | `user_id`(FK), `credential_id`(唯一,索引), `public_key`, `sign_count`, `aaguid`, `transports` |

### 6.2 非表模型

| 模型 | 用途 |
|---|---|
| `Episode` / `SeasonInfo` / `Notification` | 解析结果/通知负载 (dataclass) |
| `EpisodeFile` / `SubtitleFile` | 下载文件元数据 |
| `ResponseModel` / `APIResponse` | 标准 API 响应（双语消息） |
| `Config` (嵌套 Pydantic) | 应用配置 |
| `BangumiUpdate` / `RSSUpdate` / `TorrentUpdate` | 部分更新请求体 |

### 6.3 配置模型 (`config.py`) 层次

```
Config
  ├── Program (rss_time, rename_time, webui_port)
  ├── Downloader (type, host, username, password, path, ssl)
  ├── RSSParser (enable, filter[], language)
  ├── BangumiManage (enable, eps_complete, rename_method, group_tag)
  ├── Log (debug_enable)
  ├── Proxy (enable, type, host, port, username, password)
  ├── Notification (enable, providers[])
  ├── ExperimentalOpenAI (enable, api_key, api_base, model, ...)
  └── Security (login_whitelist[], mcp_whitelist[], mcp_tokens[])
```

**环境变量注入:** 凭据字段用 `expandvars()` 从环境变量展开，尾随下划线存储原始值。

---

## 7. 配置模块 (module/conf)

### 7.1 `config.py` — 配置单例

- `settings = Settings()` — 模块级单例
- 加载顺序: `config.json` → 环境变量 → `.env` 文件
- 自动执行配置迁移 (3.1.x → 3.2.x 字段重命名)

### 7.2 `const.py` — 常量

- `DEFAULT_SETTINGS` — 所有配置节的出厂默认值
- `ENV_TO_ATTR` — `AB_*` 环境变量到配置属性的映射（含类型转换器）
- `BCOLORS` — ANSI 终端颜色工具

---

## 8. 下载器模块 (module/downloader)

### 8.1 架构: 策略模式

```
DownloadClient (外观 + TorrentPath mixin)
  ├── QbDownloader    (完整实现, 327行)
  ├── Aria2Downloader (最小实现, 仅下载)
  ├── MockDownloader  (内存模拟, 用于测试)
  └── tr_downloader   (空桩, 待实现)
```

### 8.2 接口对比

| 功能 | QbDownloader | Aria2Downloader | MockDownloader |
|---|---|---|---|
| 认证 | POST `/api/v2/auth/login` | JSON-RPC token | 总是 True |
| RSS 规则 | 完整支持 | `NotImplementedError` | 内存模拟 |
| 种子 CRUD | 完整 | 仅 `addUri/addTorrent` | 内存模拟 |
| 文件重命名 | 完整（含验证重试） | `NotImplementedError` | 仅日志 |
| 分类管理 | 支持 | `NotImplementedError` | 内存模拟 |
| SSL 支持 | 可配置 `verify=False` | — | — |

### 8.3 QbDownloader 关键实现

- **重试指数退避:** `@qb_connect_failed_wait` 装饰器，延迟 `[5,15,45,120,300]` 秒
- **文件重名验证:** API 返回 200 后轮询 `torrents/files` 确认（0.1s→0.2s→0.4s）
- **种子添加重试:** 3 次，间隔 2 秒
- **内容布局:** 使用 `NoSubfolder` 模式

### 8.4 `DownloadClient` 外观方法

| 方法 | 功能 |
|---|---|
| `init_downloader()` | 设置 RSS 首选项、创建分类 |
| `set_rule(data)` | 创建 qB RSS 自动下载规则 |
| `add_torrent(torrent, bangumi)` | 下载种子（magnet/torrent 文件），标记 `ab:<bangumi_id>` |
| `rename_torrent_file(hash, old, new)` | 文件重命名 |
| `get_torrents_by_tag(tag)` | 按标签查询种子 |
| `add/remove_rss_feed()` | RSS 源管理 |

### 8.5 `path.py` — 路径工具

| 方法 | 功能 |
|---|---|
| `_gen_save_path(data)` | 生成目标保存路径: `<base>/<title> (<year>)/Season <adjusted>` |
| `_rule_name(data)` | 生成 RSS 规则名: `[<group>] <title> S<season>` |
| `check_files(files)` | 从种子文件列表中分离媒体文件和字幕文件 |
| `_path_to_bangumi(path)` | 从保存路径反向推导番剧名称和季 |

### 8.6 错误处理 (`ab_decorator`)

- `@qb_connect_failed_wait` — 下载器连接失败重试（最多5次）
- `@api_failed` — 捕获异常，记录警告
- `@locked` — 通过 `asyncio.Lock()` 防止并发

---

## 9. 文件管理模块 (module/manager)

### 9.1 `Renamer(DownloadClient)` — 文件重命名

**入口:** `rename()` 方法，在 `RenameThread` 中按间隔调用。

**处理流程:**
1. 获取所有种子信息 → 并发获取文件列表
2. 批量查询偏移量 (单次 DB 会话)
3. 分离媒体/字母文件
4. 按规则重命名

**偏移量解析 (4 层查找):**
1. 通过 `qb_hash` 在 Torrent 表查询
2. 通过 `ab:<bangumi_id>` 标签查询
3. 种子名匹配 `bangumi.title_raw`
4. 保存路径匹配（路径归一化）

**命名方法:**
- `pn` — `标题 SxxExx`
- `advance` — `bangumi_name SxxExx`
- `subtitle_pn` / `subtitle_advance` — 添加 `.language` 后缀

**Pending-Rename 缓存:** 基于 `(torrent_hash, old_path, new_path)` 的去重缓存（5 分钟 TTL），防止 qBittorrent 状态滞后导致的重复尝试。

### 9.2 `Collector(DownloadClient)` — 季收集

- `collect_season()` — 搜索并下载整季，设置 `eps_collect = True`
- `subscribe_season()` — 添加 RSS + 下载 + 持久化
- `eps_complete()` — 批量补全所有未收齐的番剧

### 9.3 `TorrentManager(Database)` — 种子管理器

| 方法 | 功能 |
|---|---|
| `delete_torrents()` | 按保存路径匹配并删除 |
| `delete_rule()` / `disable_rule()` / `enable_rule()` | 规则生命周期 |
| `update_rule()` | 更新路径，移动种子 |
| `refresh_poster()` / `refind_poster()` | TMDB 海报刷新 |
| `refresh_calendar()` | Bangumi.tv 日历同步 |
| `refresh_metadata()` | 批量元数据刷新 + 自动归档已完结 |
| `suggest_offset()` | 从 TMDB 数据推导偏移建议 |

---

## 10. 解析器模块 (module/parser)

### 10.1 架构: 外观 + 策略

```
TitleParser (外观，静态方法)
  ├── raw_parser()         → analyser/raw_parser.py (正则)
  │                         或 analyser/openai.py (LLM)
  ├── torrent_parser()     → analyser/torrent_parser.py (文件路径)
  ├── tmdb_parser()        → analyser/tmdb_parser.py (TMDB API)
  ├── mikan_parser()       → analyser/mikan_parser.py (Mikan 爬虫)
  └── bgm_parser()         → analyser/bgm_parser.py (Bangumi.tv API)
```

### 10.2 `raw_parser.py` — 正则标题解析

**多阶段流水线:**

```
pre_process() [规范化括号]
  → get_group() [提取字幕组]
  → TITLE_RE 正则匹配 [主捕获: 标题-集数-标签]
  → FALLBACK_EP_PATTERNS [备选: 简单数字]
  → prefix_process() [清理前缀, 去除非作品信息]
  → season_process() [提取 Sxx/Season X/第X季]
  → name_process() [按语言拆分中/日/英标题]
  → find_tags() [分辨率/来源/字幕语言]
  → 组装 Episode 数据类
```

**支持的分辨率:** 1080, 720, 2160, 4K
**支持的来源:** B-Global, Baha, Bilibili, AT-X, Web
**支持的字幕:** 简/繁/日, CH, BIG5, GB

### 10.3 `openai.py` — LLM 标题解析

- OpenAI / Azure OpenAI 兼容 API
- 使用结构化输出 (`response_format=Episode`)
- temperature=0 确保确定性结果
- 通过 `ThreadPoolExecutor` 运行（SDK 为同步）
- 默认模型 `gpt-4o-mini`

### 10.4 `tmdb_parser.py` — TMDB 元数据

**功能:**
- 搜索 TV 作品 → 过滤动画类型 (genre_id=16)
- **虚拟季检测:** 分析集间播出日期间隔，6个月空档视为分隔符
- 计算已播出集数（相对于当前日期）
- LRU 缓存 (512 条目)

**返回:** `TMDBInfo` (title, season, last_season, status, poster, season_episode_counts, virtual_season_starts)

### 10.5 `mikan_parser.py` — Mikan 爬虫

- 抓取 Mikanani.me 番剧详情页
- 提取官方标题和海报链接
- 缓存已查询结果（进程生命周期）

### 10.6 `torrent_parser.py` — 文件路径解析

- 5 条正则规则匹配不同格式 (`- 05`, `[05]`, `第05话`, `E05` 等)
- LRU 缓存 (512 条目)
- 字幕语言检测 (繁→zh-tw, 简→zh)

### 10.7 `offset_detector.py` — 偏移检测

解决实际痛点: 字幕组将长番剧拆分为多个"季"(cours)，而 TMDB 视为单一季。

**检测逻辑:**
1. 如果解析季 > TMDB 最后季 → 建议映射到 TMDB 的实际季
2. 虚拟季解析 → 计算偏移量
3. 检查建议偏移后集数是否超出 TMDB 已知集数
4. 返回 `OffsetSuggestion` (season_offset, episode_offset, reason, confidence)

### 10.8 `bgm_calendar.py` — 播出日历

- 从 `api.bgm.tv/calendar` 获取播出日历
- 多策略标题匹配（精确/子串/中日文回退）
- 返回 `air_weekday` (0=周一~6=周日)

---

## 11. RSS 引擎模块 (module/rss)

### 11.1 `RSSEngine` — RSS 引擎

**`refresh_rss(client, rss_id)` 管道:**

```
获取所有活跃 RSS 源
  → 并发获取种子 (asyncio.gather)
    → 去重 (torrent.check_new())
      → match_torrent() [匹配番剧]
        → 应用过滤器 (blocklist)
          → client.add_torrent() [下发下载]
            → 标记 downloaded=True
              → 持久化到 DB
```

**过滤器机制:** 正则 blocklist——匹配过滤器关键词的种子被拒绝。

### 11.2 `RSSAnalyser(TitleParser)` — RSS 分析器

桥接 RSS 种子和解析器:

```
rss_to_data(rss, engine):
  → get_rss_torrents(rss.url) [获取种子]
  → bangumi.match_list() [去重已知标题]
  → torrents_to_data() [解析每个新种子]
    → raw_parser() [提取元数据]
    → official_title_parser() [Mikan/TMDB 丰富]
  → bangumi.add_all() [持久化]
```

---

## 12. 搜索模块(module/searcher)

### 12.1 `SearchTorrent(RequestContent, RSSAnalyser)`

**`analyse_keyword()`:** 生成器，通过 SSE 流式返回搜索结果。功能:
- 搜索站点 → 转为 `Bangumi` 数据
- 按 `special_url` 去重
- 按需获取 TMDB 海报（含缓存）

**支持的搜索源:** mikan, nyaa, dmhy

### 12.2 `provider.py` — 搜索提供者

`search_url(site, keywords)` → 从 `SEARCH_CONFIG` 获取 URL 模板 → 返回 `RSSItem`

---

## 13. 网络模块 (module/network)

### 13.1 `request_url.py` — HTTP 客户端

- `get_shared_client()` — 模块级共享 `httpx.AsyncClient` 单例
- 支持 HTTP 和 SOCKS5 代理（通过 `httpx_socks`）
- 代理配置变化时自动重建客户端
- User-Agent 伪装（规避 Cloudflare）
- 重试: 3 次，间隔 5 秒

### 13.2 `request_contents.py` — 高级封装

`RequestContent(RequestURL)`:

| 方法 | 功能 |
|---|---|
| `get_torrents()` | 获取 RSS XML, 解析, 过滤, 返回 `list[Torrent]` |
| `get_html()` / `get_json()` / `get_xml()` | 便捷包装 |
| `check_connection()` | 连接测试 |

---

## 14. 通知模块 (module/notification)

### 14.1 架构: 提供者模式 (Registry)

```
NotificationManager
  ├── Telegram
  ├── Discord
  ├── Bark
  ├── ServerChan
  ├── Pushover
  ├── Gotify
  ├── Webhook
  └── WeCom
```

**`send_all()`:** 从 DB 获取海报 → 并发发送给所有启用的提供者 (`asyncio.gather`)

### 14.2 `base.py` — 抽象基类

`NotificationProvider(RequestContent, ABC)`:
- 抽象方法: `send(notification)`, `test()`
- `_format_message()` — 中英双语默认模板
- 异步上下文管理器

---

## 15. 安全模块 (module/security)

### 15.1 `jwt.py` — JWT 认证

- HS256 JWT
- 密钥持久化到 `config/.jwt_secret`（64字符 hex）
- `create_access_token()` — token 生成（默认 24 小时）
- `verify_token()` — token 验证
- `verify_password()` / `get_password_hash()` — `passlib` bcrypt

### 15.2 `auth_strategy.py` — 策略模式

`AuthStrategy(ABC)`:
- `PasskeyAuthStrategy` — WebAuthn 通行密钥认证

### 15.3 `api.py` — API 安全依赖

- `get_current_user` — FastAPI `Depends`，从请求 cookie 中读取 JWT
- `active_user` — 活跃用户追踪
- `check_login_ip` — IP 白名单检查

### 15.4 `webauthn.py` — WebAuthn 集成

- 从请求 Origin/Referer/Host 动态构建验证器
- 支持可发现凭据（无用户名）和基于用户名两种模式

---

## 16. MCP 模块 (module/mcp)

### 16.1 概述: Model Context Protocol 集成

通过 `/mcp/sse` 端点，允许 LLM (Claude 等) 以标准化方式控制 Auto_Bangumi。

### 16.2 `server.py` — 服务器组装

- `mcp` 库的 `Server` + `SseServerTransport`
- 注册 handlers: list_tools, call_tool, list_resources, read_resource
- 挂载为 FastAPI 子应用

### 16.3 `tools.py` — 10 个暴露工具

| 工具 | 功能 |
|---|---|
| `list_anime` | 列出番剧 |
| `get_anime` | 获取单个番剧详情 |
| `search_anime` | 搜索种子站点 |
| `subscribe_anime` | 添加 RSS + 下载 |
| `unsubscribe_anime` | 禁用或删除 |
| `list_downloads` | 下载器状态 |
| `list_rss_feeds` | RSS 源健康 |
| `get_program_status` | 程序版本/状态 |
| `refresh_feeds` | 触发 RSS 刷新 |
| `update_anime` | 更新偏移/过滤器/季 |

### 16.4 `resources.py` — 5 个暴露资源

- `autobangumi://anime/list` — 所有番剧
- `autobangumi://anime/{id}` — 单个番剧
- `autobangumi://status` — 程序状态
- `autobangumi://rss/feeds` — RSS 源

### 16.5 `security.py` — 访问控制中间件

- Bearer Token 认证 (`settings.security.mcp_tokens`)
- CIDR IP 白名单 (`settings.security.mcp_whitelist`)
- 128 条目 LRU 缓存的网络对象解析

---

## 17. 更新模块 (module/update)

| 文件 | 功能 |
|---|---|
| `startup.py` | `start_up()` — 建表+迁移+创建默认用户 |
| `version_check.py` | 使用 semver 比较版本号，写入 `version.info` |
| `data_migration.py` | 旧版 `data.json` → 新格式迁移 |
| `cross_version.py` | 跨版本 SQL 迁移 (3.0→3.1, 3.1→3.2) |
| `rss.py` | RSS 相关数据迁移 |

---

## 18. 工具模块 (module/utils)

| 文件 | 功能 |
|---|---|
| `bangumi_data.py` | 番剧数据预置 |
| `cache_image.py` | 图片下载与缓存 |
| `json_config.py` | JSON 配置文件读写 |

---

## 跨切面设计模式总结

| 模式 | 使用位置 |
|---|---|
| **Mixin 模式** | `Program` 继承 4 个线程类 + `ProgramStatus` + `Checker` |
| **策略模式** | 下载器 (`QbDownloader/Aria2/Mock`)，解析器 (`Regex/OpenAI`)，通知提供者 |
| **仓储模式** | 数据库 (`BangumiDB/RSSDB/TorrentDB/UserDB/PasskeyDB`) |
| **外观模式** | `TitleParser` (统一解析接口)，`DownloadClient` (统一下载接口) |
| **单例模式** | `settings` (配置)，`_shared_client` (HTTP)，`_poster_cache` (TMDB) |
| **模版方法** | `Renamer.rename()` (批量处理流水线) |
| **命令模式** | MCP `handle_tool()` → `_dispatch()` → handler |
| **注册表模式** | 通知 `PROVIDER_REGISTRY` |
| **中间件模式** | MCP `McpAccessMiddleware` (CIDR + Token 认证) |
| **上下管理器** | `DownloadClient`, `RequestURL`, `Database`, `Renamer`, `NotificationProvider` |

---

## 数据流总览

### 番剧添加流程

```
用户添加 RSS 源
  → RSSAnalyser.rss_to_data()
    → 获取 RSS 种子列表
    → 与 DB 去重 (match_list)
    → raw_parser() 解析种子名
      → [正则] 多阶段流水线提取 标题/季/集/组/分辨率
      → [OpenAI] LLM 结构化输出
    → official_title_parser() 丰富元数据
      → [Mikan] 爬取官网标题+海报
      → [TMDB] 查询官方数据+虚拟季检测
    → Bangumi 持久化到 DB
```

### 下载刷新流程

```
RSSEngine.refresh_rss()
  → 并发获取所有活跃 RSS 源
  → 去重 (torrent.check_new)
  → match_torrent() 匹配番剧
    → bangumi.match_torrent(torrent_name) [正则匹配]
    → 应用 filter blocklist
  → client.add_torrent() 下发下载
    → 标记 ab:<bangumi_id> 标签
    → 持久化到 DB
```

### 重命名流程

```
Renamer.rename()
  → get_torrent_info() 获取所有种子
  → 并发获取文件列表
  → _batch_lookup_offsets() [单次 DB 会话]
  → check_files() 分离媒体/字幕文件
  → rename_file() / rename_collection() / rename_subtitles()
    → gen_path() 应用偏移生成新路径
    → client.rename_torrent_file() 执行重命名
  → 返回 Notification 列表
```

### 启动流程

```
Program.startup()
  → first_run? → 创建 DB + 默认用户 + 标记
  → legacy_data? → 从旧版 data.json 迁移
  → version_update? → 跨版本 SQL 迁移
  → 缓存海报图片
  → Program.start()
    → settings.load()
    → 下载器健康检查 (10×30s 重试)
    → 启动 4 个后台循环:
      - RSS 轮询 (every rss_time)
      - 重命名 (every rename_time)
      - 偏移扫描 (every 6h, 首延时 60s)
      - 日历刷新 (every 24h, 首延时 120s)
```
