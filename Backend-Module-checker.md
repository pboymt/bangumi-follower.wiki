# `checker` — 启动条件检测模块

`checker` 是后端启动前的"体检"模块，提供一系列静态/异步检测方法，判断数据库、下载器、版本、配置等组件状态。`ProgramStatus` 继承它并以 `@property` 包装所有检查结果，供 `core/program.py` 启动管线使用。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 导出 `Checker` |
| `checker.py` | `Checker` — 8 个检测方法 |

---

## 逐文件代码分析

### `checker.py`

#### 模块级缓存（第 13-20 行）

```python
_default_config_dict: dict | None = None

def _get_default_config_dict() -> dict:
    global _default_config_dict
    if _default_config_dict is None:
        _default_config_dict = Config().dict()
    return _default_config_dict
```

`Config()` 默认值字典，用于判断用户是否已修改配置。仅计算一次后缓存。

#### `Checker` 类（第 23-101 行）

全静态方法，无状态（`__init__` 为空）。

##### `check_renamer()` → `bool`

```python
@staticmethod
def check_renamer() -> bool:
    return settings.bangumi_manage.enable
```

检查重命名功能是否启用。

##### `check_analyser()` → `bool`

```python
@staticmethod
def check_analyser() -> bool:
    return settings.rss_parser.enable
```

检查 RSS 解析器（主循环）是否启用。

##### `check_first_run()` → `bool`

```python
@staticmethod
def check_first_run() -> bool:
    if Path("config/.setup_complete").exists():
        return False
    return settings.dict() == _get_default_config_dict()
```

两步判断是否为首次运行：
1. 若存在哨兵文件 `config/.setup_complete` → 非首次
2. 若设置值等于 `Config()` 默认值 → 首次（用户从未改过设置）
3. 其他情况 → 非首次

##### `check_version()` → `tuple[bool, int | None]`

```python
@staticmethod
def check_version() -> tuple[bool, int | None]:
    return version_check()
```

透传至 `module.update.version_check`。

##### `check_database()` → `bool`

```python
@staticmethod
def check_database() -> bool:
    db_path = Path("data/data.db")
    return db_path.exists()
```

数据库文件是否存在。

##### `check_downloader()` → `bool`

```python
@staticmethod
async def check_downloader() -> bool:
    from module.downloader import DownloadClient  # 延迟导入

    if settings.downloader.type == "mock":
        return True

    # 补全 URL scheme
    url = (
        f"http://{settings.downloader.host}"
        if "://" not in settings.downloader.host
        else f"{settings.downloader.host}"
    )
    async with httpx.AsyncClient(timeout=2.0) as client:
        response = await client.get(url)
    if "qbittorrent" in response.text.lower() or "vuetorrent" in response.text.lower():
        async with DownloadClient() as dl_client:
            return dl_client.authed
    else:
        return False
```

下载器连通性检测步骤：
1. Mock 下载器无条件通过
2. HTTP GET 访问主机根路径（2 秒超时）
3. 检查响应是否包含 `qbittorrent` / `vuetorrent` 标识
4. 确认后创建 `DownloadClient` 验证认证状态（`authed`）

**返回值语义：**
- `True` → 下载器可达、已认证
- `False` → 超时、连接拒绝、非 qBittorrent 服务、认证失败

##### `check_img_cache()` → `bool`

```python
@staticmethod
def check_img_cache() -> bool:
    img_path = Path("data/posters")
    if img_path.exists():
        return True
    else:
        img_path.mkdir()
        return False
```

海报缓存目录检查。不存在时自动创建目录并返回 `False`。

---

### 消费方 `core/status.py` 的 `ProgramStatus(Checker)`

```python
class ProgramStatus(Checker):
    ...
    @property
    def first_run(self):
        return self.check_first_run()

    @property
    def version_update(self) -> tuple[bool, int | None]:
        is_same, last_minor = self.check_version()
        return not is_same, last_minor     # 反转语义：need_update?

    @property
    def database(self):
        return self.check_database()
    ...
```

**`version_update` 属性反转了语义：**
- `Checker.check_version()` 返回 `(is_same, last_minor)` — "同版本？"
- `ProgramStatus.version_update` 返回 `(not is_same, last_minor)` — "需要更新？"

这就是 `core/program.py` 中使用 `need_update, last_minor = self.version_update` 的原因。

---

## 依赖关系

| 文件 | 导入 | 来源 |
|---|---|---|
| `checker.py` | `VERSION`, `settings` | conf |
| `checker.py` | `Config` | models |
| `checker.py` | `version_check` | update |
| `checker.py` | `httpx` | 第三方（非本模块） |
| `checker.py` | `DownloadClient` | downloader（延迟导入） |

全依赖：**`conf` + `models` + `update` + `downloader`（延迟导入）**

### 内部依赖

```
checker/
├── __init__.py → checker.py (Checker)
└── checker.py  → conf, models, update
```

---

## 消费方汇总

| 消费方 | 用途 |
|---|---|
| **core/status.py** `ProgramStatus(Checker)` | 继承所有检测方法，以 `@property` 暴露给启动管线 |
| **core/program.py** `Program.__init__` 通过继承链获得 `ProgramStatus` 的属性 | 使用 `self.database`, `self.legacy_data`, `self.version_update`, `self.img_cache`, `self.check_downloader_status()`, `self.enable_rss`, `self.enable_renamer`, `self.is_running`, `self.first_run` |

---

## 检测方法汇总

| 方法 | 返回值 | 检测对象 | 依据 |
|---|---|---|---|
| `check_renamer()` | `bool` | 重命名功能 | `settings.bangumi_manage.enable` |
| `check_analyser()` | `bool` | RSS 解析器 | `settings.rss_parser.enable` |
| `check_first_run()` | `bool` | 首次运行 | 哨兵文件 + 配置等于默认值 |
| `check_version()` | `(bool, int\|None)` | 版本变更 | `version_check()` |
| `check_database()` | `bool` | 数据库 | `data/data.db` 存在 |
| `check_downloader()` | `bool` | 下载器连接 | HTTP 探测 + qBittorrent Auth |
| `check_img_cache()` | `bool` | 海报缓存 | `data/posters` 目录存在 |

---

## 设计特点

1. **延迟导入避免循环引用**：`check_downloader()` 在方法内部 `import DownloadClient`，而非文件顶部。`Checker` 本身在 `core/status.py` 中被继承，`core/program.py` 又需要 `DownloadClient`，延迟导入避免初始化顺序问题。

2. **哨兵文件 + 默认值双重判断**：`check_first_run()` 不使用数据库状态（数据库可能还不存在），而是通过文件 + 配置对比判断。

3. **Mock 下载器短路**：`check_downloader()` 对 `mock` 类型直接返回 `True`，避免在开发/测试环境出现不必要的连接检查。

4. **60 秒 TTL 缓存**：`ProgramStatus.check_downloader_status()` 缓存检查结果 60 秒，避免高频调用时频繁 HTTP 探测。

5. **`version_update` 语义反转**：`check_version()` 返回 `is_same`，`ProgramStatus` 转换为 `need_update`，与调用方 `if need_update:` 自然匹配。

## 潜在问题

- `check_first_run()` 未使用锁，并发启动时可能出现竞态：两个线程同时判断为首次运行
- `check_downloader()` 依赖响应文本包含 `"qbittorrent"` 或 `"vuetorrent"` 来判断下载器类型，若用户使用 qBittorrent 但自定义了 Web UI 页面名称可能误判
- `_get_default_config_dict()` 缓存在进程内，若 `Config` 模型定义在运行中动态修改，首次计算结果将过时
- `check_img_cache()` 的 `img_path.mkdir()` 在判断为不存在的路径上创建目录，存在副作用（纯检测方法不应有副作用）
