# `conf` — 配置管理模块

`conf` 是后端配置管理中心，负责配置加载、持久化、迁移、日志初始化、命令行参数解析。全项目 30+ 模块均通过 `from module.conf import settings` 读取运行时配置。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `config.py` | `Settings` 单例类，继承 `Config(BaseModel)` — 加载/保存/迁移/环境变量初始化 |
| `const.py` | 出厂默认值 `DEFAULT_SETTINGS` + 环境变量映射表 `ENV_TO_ATTR` + `BCOLORS` 终端颜色工具 |
| `__init__.py` | 模块公开接口：`settings`、`setup_logger`、`SEARCH_CONFIG`、路径常量 |
| `log.py` | `setup_logger()` — 异步队列日志系统（RotatingFileHandler + StreamHandler） |
| `uvicorn_logging.py` | uvicorn 日志配置字典，复用 `log.py` 的 `LOG_PATH` |
| `parse.py` | `argparse` 命令行参数解析（`--debug`） |
| `search_provider.py` | RSS 搜索源提供商配置（Mikan/Nyaa/DMHY）的加载与存储 |

---

## 核心流程

### 1. 配置加载路径

```
Settings.__init__()
    ├── CONFIG_PATH.exists()? ──yes──→ load() → _migrate_old_config() → Config.model_validate() → save()
    └── no ──→ init()
                   └── load_dotenv(".env")
                   └── __load_from_env()
                   └── save()
```

- `CONFIG_PATH` = `config/config.json`（生产）/ `config/config_dev.json`（`VERSION=="DEV_VERSION"`）
- 第一次启动时从 `.env` 文件 + 环境变量引导初始配置。
- 之后每次启动加载 JSON 并重新保存（确保迁移后的配置持久化）。

### 2. 配置迁移（`_migrate_old_config`）

兼容从 3.1.x 到 3.2.x 的字段变化：

| 旧字段 | 新字段 | 位置 |
|---|---|---|
| `program.sleep_time` | `program.rss_time` | 程序 |
| `program.times` | `program.rename_time` | 程序 |
| `program.data_version` | **移除** | 程序 |
| `rss_parser.type / custom_url / token / enable_tmdb` | **移除** | RSS 解析器 |
| 缺失 `security` | 添加 `DEFAULT_SETTINGS["security"]` | 安全 |

### 3. 环境变量初始化（`__load_from_env`）

`ENV_TO_ATTR` 定义了 `AB_*` 环境变量到 `Config` 模型属性的映射。支持 3 种映射形式：

```python
# 直接字符串属性名
"AB_DOWNLOADER_HOST": "host"

# (属性名, 类型转换函数) 元组
"AB_INTERVAL_TIME": ("rss_time", lambda e: int(e))

# 列表 — 一个环境变量设置多个属性
"AB_HTTP_PROXY": [
    ("enable", lambda e: True),
    ("type", lambda e: "http"),
    ("host", lambda e: e.split(":")[0]),
    ("port", lambda e: int(e.split(":")[1])),
]
```

### 4. 日志系统

`setup_logger()` 创建**异步队列日志**架构：

```
logging.basicConfig(handlers=[QueueHandler])
    ↓ SimpleQueue
QueueListener
    ├── RotatingFileHandler (5MB × 3, utf-8)
    └── StreamHandler (stdout)
```

- 自动抑制 `httpx` 的 HTTP 请求日志（`logging.WARNING` 级别）
- `--debug` 参数由 `parse.py` 解析，结合 `settings.log.debug_enable` 决定日志级别

---

## 公开接口（`__init__.py`）

```
module.conf
├── settings          # Settings 实例 （运行时配置单例）
├── setup_logger      # 日志初始化函数
├── VERSION           # "DEV_VERSION" 或语义版本号
├── SEARCH_CONFIG     # RSS 搜索源配置 dict
├── DATA_PATH         # "sqlite:///data/data.db"
├── LEGACY_DATA_PATH  # Path("data/data.json")
├── VERSION_PATH      # Path("config/version.info")
├── POSTERS_PATH      # Path("data/posters")
├── LOG_PATH          # Path("data/log.txt")
├── TMDB_API          # TMDB API Key（硬编码）
└── PLATFORM          # "Windows" / "Unix"
```

---

## 对外依赖

| 被依赖者 | 导入内容 | 导入位置 |
|---|---|---|
| config.py | `from module.models.config import Config` | 继承的根模型 |
| config.py | `from .const import DEFAULT_SETTINGS, ENV_TO_ATTR` | 默认值与 env 映射 |
| search_provider.py | `from module.utils import json_config` | JSON 文件读写工具 |
| __init__.py | `from .log import LOG_PATH, setup_logger` | 日志路径与初始化 |
| __init__.py | `from .search_provider import SEARCH_CONFIG` | 搜索源配置 |

依赖模块：**`models`**（`Config` 模型）、**`utils`**（`json_config` 工具）

---

## 内部模块依赖关系

```
conf/
├── __init__.py
│   ├── config.py ──→ models/config.py (Config)
│   │   └── const.py (DEFAULT_SETTINGS, ENV_TO_ATTR)
│   ├── log.py ──→ config.py (settings)
│   ├── search_provider.py ──→ utils/json_config.py
│   └── uvicorn_logging.py ──→ log.py (LOG_PATH)
└── parse.py （无依赖）
```

---

## 消费方汇总

`conf` 模块的导出被全项目广泛引用：

| 导入内容 | 使用方（模块） |
|---|---|
| `settings` | api/bangumi, api/config, api/setup, checker/checker, core/program, core/offset_scanner, core/sub_thread, database/engine(仅 DATA_PATH), downloader/download_client, downloader/client/aria2, downloader/path, manager/torrent, manager/renamer, mcp/security, network/request_url, network/request_contents, notification/notification, notification/manager, parser/title_parser, rss/analyser, security/api |
| `VERSION` | api/program, api/setup, checker/checker, core/program, mcp/tools, mcp/resources, update/version_check |
| `SEARCH_CONFIG` | searcher/provider |
| `LOG_PATH` | api/log |
| `TMDB_API` | parser/analyser/tmdb_parser |
| `LEGACY_DATA_PATH` | update/data_migration, core/status |
| `POSTERS_PATH` | update/startup |
| `get_provider / save_provider` | api/search |

---

## 设计特点

1. **配置单例模式**：`Settings` 在模块加载时即初始化，整个进程共享一份配置状态。
2. **CRUD 透明持久化**：`save()` 和 `model_dump()` 使用 `by_alias=True`，确保含有 `_` 尾标的凭据字段在 JSON 中以无下标别名存储/读取。
3. **凭据的 $VAR 展开**：`Downloader` / `Proxy` / `NotificationProvider` 中 `_` 尾标字段通过 `@property` + `os.path.expandvars()` 延迟展开 `${VAR}`，避免明文存储敏感信息。
4. **异步日志**：队列日志将 I/O 操作（文件写入）交给后台线程，避免阻塞主线程。
5. **搜索源与主配置分离**：`search_provider.json` 独立于 `config.json`，可通过 REST API 动态增删。
