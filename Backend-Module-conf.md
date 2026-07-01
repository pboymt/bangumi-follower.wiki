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

## 逐文件代码分析

### `const.py` — 默认值与环境变量映射

**`DEFAULT_SETTINGS`** 是 150+ 行的出厂默认值字典，覆盖 9 个配置节：

```python
DEFAULT_SETTINGS = {
    "program":         {"rss_time": 900, "rename_time": 60, "webui_port": 7892},
    "downloader":      {"type": "qbittorrent", "host": "172.17.0.1:8080", ...},
    "rss_parser":      {"enable": True, "filter": ["720", "\\d+-\\d+"], "language": "zh"},
    "bangumi_manage":  {"enable": True, "eps_complete": False, "rename_method": "pn", ...},
    "log":             {"debug_enable": False},
    "proxy":           {"enable": False, "type": "http", ...},
    "notification":    {"enable": False, "providers": []},
    "experimental_openai": {"enable": False, "api_key": "", ...},
    "security":        {"login_whitelist": [], "mcp_whitelist": [...], ...},
}
```

**`ENV_TO_ATTR`** 定义 15 个 `AB_*` 环境变量到模型属性的映射。3 种映射形式:

| 形式 | 示例 | 含义 |
|---|---|---|
| 字符串 | `"AB_DOWNLOADER_HOST": "host"` | 直接赋值 |
| 元组 | `"AB_INTERVAL_TIME": ("rss_time", lambda e: int(e))` | 转换后赋值 |
| 列表 | `"AB_HTTP_PROXY": [...]` | 一个值拆分到多字段 |

`AB_HTTP_PROXY` 处理逻辑: 传入 `host:port`，拆分为 `enable=True, type="http", host, port`。
`AB_SOCKS` 处理逻辑: 传入 `host,port,username,password`（逗号分隔），拆分为 5 个字段。

**`BCOLORS`** 是终端 ANSI 颜色辅助类:

```python
BCOLORS._(BCOLORS.OKGREEN, "success", "done")
# → "\033[92msuccess, done\033[0m"
```

所有颜色常量以 `\033[9Xm` 格式定义，`ENDC = "\033[0m"` 重置。

---

### `config.py` — Settings 单例

**`CONFIG_PATH` 选择逻辑**（第 22-26 行）:

```python
CONFIG_PATH = (
    CONFIG_ROOT / "config_dev.json"
    if VERSION == "DEV_VERSION"
    else CONFIG_ROOT / "config.json"
).resolve()
```

开发环境使用 `config_dev.json`，生产用 `config.json`，避免相互覆盖。

**`Settings.__init__`**（第 39-45 行）:

```python
def __init__(self):
    super().__init__()
    if CONFIG_PATH.exists():
        self.load()
        self.save()        # 加载后立即保存（触发迁移持久化）
    else:
        self.init()
```

关键细节: `super().__init__()` 调用 `Config(BaseModel)` 的构造器，用 Pydantic 默认值初始化所有字段。然后根据文件是否存在走加载或初始化路径。

**`Settings.load()`**（第 47-54 行）:

```python
def load(self):
    with open(CONFIG_PATH, "r", encoding="utf-8") as f:
        config = json.load(f)
    config = self._migrate_old_config(config)
    config_obj = Config.model_validate(config)    # Pydantic 校验
    self.__dict__.update(config_obj.__dict__)     # 批量赋值
```

使用 `model_validate()` 进行 Pydantic 校验，而不是直接解析 JSON。

**`Settings._migrate_old_config()`**（第 57-82 行）:

6 种迁移处理:
1. `sleep_time → rss_time`: 旧名存在且新名不存在时重命名；新旧都存在时删旧名
2. `times → rename_time`: 同上
3. `data_version`: 直接删除
4. `rss_parser.type/custom_url/token/enable_tmdb`: 全部删除
5. `security` 缺失: 插入 `DEFAULT_SETTINGS["security"]`（含局域网 MCP 白名单）

**`Settings.init()`** — 首次启动引导（第 91-95 行）:

```python
def init(self):
    load_dotenv(".env")          # 加载 .env 文件（若存在）
    self.__load_from_env()       # 从 os.environ 读取 AB_* 变量
    self.save()                  # 写入 config.json
```

**`Settings.__load_from_env()`**（第 97-114 行）:

遍历 `ENV_TO_ATTR`，对每个环境变量:
- 字符串 → 直接赋值 `config_dict[section][attr_name] = os.environ[env]`
- 元组 → `attr[1](os.environ[env])` 转换后赋值
- 列表 → 遍历每个 `(attr_name, converter)` 子项

最后 `Config.model_validate(config_dict)` 校验后更新 `self.__dict__`。

**`Settings.__val_from_env()`**（第 117-121 行）:

```python
@staticmethod
def __val_from_env(env: str, attr: tuple | str):
    if isinstance(attr, tuple):
        return attr[1](os.environ[env])
    return os.environ[env]
```

**`group_rules` property**（第 123-125 行）:

```python
@property
def group_rules(self):
    return self.__dict__["group_rules"]
```

提供一个访问器，但在 `Config` 模型中未定义 `group_rules` 字段。实际运行时由 `Config.model_validate()` 的 `extra="ignore"`（Pydantic v2 默认）容忍——该字段来自 JSON 中的遗留/自定义数据。

**`settings = Settings()`**（第 128 行）:

模块级单例，在 `from module.conf import settings` 时立刻构造。

---

### `log.py` — 异步队列日志

**`setup_logger(level, reset)`**（第 15-52 行）:

```python
def setup_logger(level: int = logging.INFO, reset: bool = False):
    global _listener
    level = logging.DEBUG if settings.log.debug_enable else level
    LOG_ROOT.mkdir(exist_ok=True)
    if reset and LOG_PATH.exists():
        LOG_PATH.unlink(missing_ok=True)
```

`reset=True` 时删除旧日志文件，在 `main.py` 启动时传入。

日志格式:
```python
LOGGING_FORMAT = "[%(asctime)s] %(levelname)-8s  %(message)s"
TIME_FORMAT = "%Y-%m-%d %H:%M:%S"
```

Handler 链路:
```python
log_queue: SimpleQueue = SimpleQueue()
queue_handler = QueueHandler(log_queue)     # 生产者：主线程写队列
_listener = QueueListener(
    log_queue, file_handler, stream_handler,
    respect_handler_level=True               # 按各自 level 分发
)
_listener.start()
atexit.register(_listener.stop)             # 进程退出时停止
```

这样做的好处是日志写入（文件 I/O）发生在后台线程，主线程（尤其是 asyncio 事件循环）不会被阻塞。

最后抑制 httpx 的请求日志：
```python
logging.getLogger("httpx").setLevel(logging.WARNING)
```

---

### `uvicorn_logging.py` — uvicorn 日志配置

纯数据字典，供 uvicorn 的 `log_config` 参数使用:

```python
logging_config = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "default": {"format": "...", "datefmt": "..."}
    },
    "handlers": {
        "file": {"class": "logging.handlers.RotatingFileHandler", "filename": LOG_PATH, ...},
        "console": {"class": "logging.StreamHandler", ...},
    },
    "loggers": {
        "uvicorn":        {"handlers": ["console"], "level": "INFO"},
        "uvicorn.error":  {"level": "WARNING"},
        "uvicorn.access": {"handlers": ["console"], "level": "DEBUG", "propagate": False},
    },
}
```

注意：uvicorn 自身的日志走 console handler，而业务日志走 `log.py` 的双 handler（console + file）。

---

### `parse.py` — CLI 参数解析

```python
def parse():
    parser = argparse.ArgumentParser(prog="Auto Bangumi", ...)
    parser.add_argument("-d", "--debug", action="store_true", help="debug mode")
    return parser.parse_args()
```

仅一个参数 `--debug`。返回值用于 `main.py` 中判断是否传给 `setup_logger`。

---

### `search_provider.py` — 搜索源配置

```python
DEFAULT_PROVIDER = {
    "mikan": "https://mikanani.me/RSS/Search?searchstr=%s",
    "nyaa":  "https://nyaa.si/?page=rss&q=%s&c=0_0&f=0",
    "dmhy":  "http://dmhy.org/topics/rss/rss.xml?keyword=%s",
}
```

三个默认 RSS 搜索源，`%s` 为搜索关键词占位符。

`load_provider()`: 文件存在则读 `config/search_provider.json`，否则写入默认值返回。

`SEARCH_CONFIG = load_provider()`: 模块加载时即初始化。

`save_provider(providers)`: 写入 JSON 文件并更新模块级 `SEARCH_CONFIG` 全局变量。

---

### `__init__.py` — 模块公开接口

```python
from .config import VERSION, settings
from .log import LOG_PATH, setup_logger
from .search_provider import SEARCH_CONFIG

TMDB_API = "32b19d6a05b512190a056fa4e747cbbc"   # 硬编码
DATA_PATH = "sqlite:///data/data.db"             # 默认数据库 URL
LEGACY_DATA_PATH = Path("data/data.json")
VERSION_PATH = Path("config/version.info")
POSTERS_PATH = Path("data/posters")

PLATFORM = "Windows" if sys.platform == "win32" else "Unix"
```

注意：
- `TMDB_API` 硬编码在源码中，未通过配置或环境变量管理
- `DATA_PATH` 固定为 `sqlite:///data/data.db`，不支持运行时更改
- `LEGACY_DATA_PATH` 保留用于 `data/data.json` → SQLite 数据迁移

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
