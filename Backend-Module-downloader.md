# `downloader` — 下载客户端模块

`downloader` 是后端的下载抽象层，统一封装 qBittorrent Web API、Aria2 JSON-RPC 和本地 Mock，向上层提供一致的种子管理接口。9 个模块使用 `DownloadClient`。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 公开接口：导出 `DownloadClient` |
| `download_client.py` | `DownloadClient(TorrentPath)` 统一外观，继承 TorrentPath 获取路径生成能力 |
| `path.py` | `TorrentPath` mixin — 种子文件分类、保存路径生成、规则命名 |
| `exceptions.py` | `ConflictError` 异常类 |
| `client/__init__.py` | 空文件 |
| `client/qb_downloader.py` | `QbDownloader` — qBittorrent Web API v2 实现（327 行，核心实现） |
| `client/aria2_downloader.py` | `Aria2Downloader` — Aria2 RPC 实现（大量 stub 抛出 `NotImplementedError`） |
| `client/mock_downloader.py` | `MockDownloader` — 内存模拟实现（含测试辅助方法） |
| `client/tr_downloader.py` | 空文件（Transmission 占位） |

---

## 逐文件代码分析

### `download_client.py` — 统一外观 (Facade)

`DownloadClient(TorrentPath)` 是多层封装：

```
DownloadClient
  ├── TorrentPath (路径生成 / 文件分类)
  └── client (QbDownloader | Aria2Downloader | MockDownloader)
```

#### 构造与工厂（第 21-49 行）

```python
def __init__(self):
    super().__init__()
    self.client = self.__getClient()
    self.authed = False

@staticmethod
def __getClient():
    downloader_type = settings.downloader.type
    ...
    if downloader_type == "qbittorrent":
        return QbDownloader(host, username, password, ssl)
    elif downloader_type == "aria2":
        return Aria2Downloader(host, username, password)
    elif downloader_type == "mock":
        return MockDownloader()
    else:
        raise Exception(f"Unsupported downloader type: {downloader_type}")
```

在 `__init__` 时即根据 `settings.downloader.type` 决定后端实现。惰性导入各客户端类（import 放在分支内），避免加载不需要的依赖。

#### 异步上下文管理器（第 51-63 行）

```python
async def __aenter__(self):
    if not self.authed:
        await self.auth()
        if not self.authed:
            raise ConnectionError("Download client authentication failed")
    return self

async def __aexit__(self, exc_type, exc_val, exc_tb):
    if self.authed:
        await self.client.logout()
        self.authed = False
```

典型用法：

```python
async with DownloadClient() as client:
    await client.add_torrent(...)
```

进入时认证，退出时登出。认证失败抛出 `ConnectionError`。重复 `__aenter__` 会被拒绝（`logger.error("[Downloader] Already authed.")`）。

#### `init_downloader()`（第 75-93 行）— qBittorrent 初始化

```python
async def init_downloader(self):
    prefs = {
        "rss_auto_downloading_enabled": True,
        "rss_max_articles_per_feed": 500,
        "rss_processing_enabled": True,
        "rss_refresh_interval": 30,
    }
    await self.client.prefs_init(prefs=prefs)
    try:
        await self.client.add_category("BangumiCollection")
    except Exception as e:
        logger.debug("Could not add category (may already exist): %s", e)
    if settings.downloader.path == "":
        prefs = await self.client.get_app_prefs()
        settings.downloader.path = self._join_path(prefs["save_path"], "Bangumi")
```

4 项初始化操作：开启 RSS 自动下载、设置每 feed 最大 500 文章、启用 RSS 处理、30 秒刷新间隔。当 `settings.downloader.path` 为空时自动从 qBittorrent 读取默认路径拼接 `/Bangumi`。

#### `set_rule(data: Bangumi)`（第 95-118 行）— 创建 RSS 自动下载规则

```python
async def set_rule(self, data: Bangumi):
    data.rule_name = self._rule_name(data)
    data.save_path = self._gen_save_path(data)
    rule = {
        "enable": True,
        "mustContain": data.title_raw,
        "mustNotContain": "|".join(data.filter),
        "useRegex": True,
        "affectedFeeds": data.rss_link,
        "savePath": data.save_path,
        ...
    }
    await self.client.rss_set_rule(rule_name=data.rule_name, rule_def=rule)
    data.added = True
```

qBittorrent RSS 规则的核心逻辑。`mustContain` 为番剧原始标题（正则匹配），`mustNotContain` 为 filter 列表（排除不需要的品质/版本）。`affectedFeeds` 指向 Mikan RSS 链接。`savePath` 由 `_gen_save_path` 生成。

`set_rules()`（第 120-123 行）并发批量设置：

```python
async def set_rules(self, bangumi_info: list[Bangumi]):
    await asyncio.gather(*[self.set_rule(info) for info in bangumi_info])
```

#### `add_torrent(torrent, bangumi)`（第 157-221 行）— 核心添加种子

处理两种种子来源类型：

```python
if isinstance(torrent, list):       # 多个候选种子
    if "magnet" in torrent[0].url:  # 磁力链接
        torrent_url = [t.url for t in torrent]
        torrent_file = None
    else:                           # .torrent 文件
        torrent_file = await asyncio.gather(
            *[req.get_content(t.url) for t in torrent]
        )
        torrent_file = [f for f in torrent_file if f is not None]
else:                               # 单个种子
    if "magnet" in torrent.url:     # 磁力链接
        torrent_url = torrent.url
        torrent_file = None
    else:                           # .torrent 文件
        torrent_file = await req.get_content(torrent.url)
```

使用 `RequestContent.get_content()` 下载 .torrent 文件二进制内容，然后用 `self.client.add_torrents()` 提交到下载器。tag 设置为 `ab:{bangumi.id}`，后续重命名时通过该 tag 查找种子。

#### 其他方法

| 方法 | 作用 |
|---|---|
| `get_torrent_info(category, status_filter, tag)` | 获取已完成的种子列表 |
| `get_torrent_files(hash)` | 获取种子文件列表 |
| `rename_torrent_file(hash, old, new, verify)` | 重命名文件 |
| `delete_torrent(hashes, delete_files)` | 删除种子 |
| `pause_torrent / resume_torrent` | 暂停/恢复 |
| `move_torrent(hashes, location)` | 移动种子下载位置 |
| `add_rss_feed / remove_rss_feed / get_rss_feed` | RSS feed 管理 |
| `remove_rule / get_download_rules` | RSS 规则管理 |
| `add_tag(hash, tag)` | 添加 tags |

---

### `path.py` — 路径与文件分类

平台路径兼容（第 10-13 行）：

```python
if PLATFORM == "Windows":
    from pathlib import PureWindowsPath as Path
else:
    from pathlib import Path
```

Windows 使用 `PureWindowsPath`（不接触文件系统），Unix 使用 `PurePosixPath`（通过 `Path` 别名）。

#### `check_files(files: list[dict])`（第 25-35 行）

```python
_MEDIA_SUFFIXES = frozenset({".mp4", ".mkv"})
_SUBTITLE_SUFFIXES = frozenset({".ass", ".srt"})

@staticmethod
def check_files(files: list[dict]):
    media_list = []
    subtitle_list = []
    for f in files:
        suffix = Path(f["name"]).suffix.lower()
        if suffix in _MEDIA_SUFFIXES:
            media_list.append(f["name"])
        elif suffix in _SUBTITLE_SUFFIXES:
            subtitle_list.append(f["name"])
    return media_list, subtitle_list
```

将 qBittorrent 返回的文件列表分为视频文件（mp4/mkv）和字幕文件（ass/srt），其余后缀忽略。

#### `_path_to_bangumi(save_path, torrent_name)`（第 38-52 行）

```python
@staticmethod
def _path_to_bangumi(save_path, torrent_name=""):
    save_parts = Path(save_path).parts
    download_parts = Path(settings.downloader.path).parts
    bangumi_name = ""
    season = 1
    for part in save_parts:
        if re.match(r"S\d+|[Ss]eason \d+", part):
            season = int(re.findall(r"\d+", part)[0])
        elif part not in download_parts:
            bangumi_name = part
    if not bangumi_name:
        bangumi_name = torrent_name
    return bangumi_name, season
```

从保存路径反向推导番剧名称和季数。路径段中 `S1` / `Season 1` 匹配季号，不在 `settings.downloader.path` 中的第一个段为番剧名。如果无法从路径推导，fallback 到 `torrent_name`。

#### `_gen_save_path(data)`（第 62-81 行）

```python
@staticmethod
def _gen_save_path(data: Bangumi | BangumiUpdate):
    folder = (
        f"{data.official_title} ({data.year})" if data.year else data.official_title
    )
    adjusted_season = data.season + getattr(data, "season_offset", 0)
    if adjusted_season < 1:
        adjusted_season = data.season
    save_path = Path(settings.downloader.path) / folder / f"Season {adjusted_season}"
    return str(save_path)
```

保存路径格式：`{downloader.path}/{官方标题 (年份)}/Season {season + season_offset}`。`season_offset` 用于季偏移修正（如某番剧的 S1 实际为总第 2 季），安全保护：调整后 < 1 时回退到原始 season。

#### `_rule_name(data)`（第 84-90 行）

```python
@staticmethod
def _rule_name(data: Bangumi):
    rule_name = (
        f"[{data.group_name}] {data.official_title} S{data.season}"
        if settings.bangumi_manage.group_tag
        else f"{data.official_title} S{data.season}"
    )
    return rule_name
```

qBittorrent RSS 规则命名：`[{组名}] 标题 S{季}` 或 `标题 S{季}`。

#### `is_ep(file_path)`（第 58-59 行）

判断文件路径深度 ≤ 2（即直接位于季目录下，非子目录嵌套），作为"这是集文件"的启发式。

---

### `client/qb_downloader.py` — qBittorrent Web API v2 实现

#### 连接与认证（第 13-73 行）

```python
def __init__(self, host, username, password, ssl):
    if "://" not in host:
        scheme = "https" if ssl else "http"
        self.host = f"{scheme}://{host}"
    else:
        self.host = host
    self._client = None
```

`host` 无协议前缀时自动加 `http://` 或 `https://`。`_client` 在 `auth()` 时创建。

**认证过程（`auth()`，第 27-73 行）：**

```python
self._client = httpx.AsyncClient(timeout=timeout, verify=False)  # 禁用 SSL 验证
resp = await self._client.post(self._url("auth/login"), data={...})
if resp.status_code == 200 and resp.text == "Ok.":
    return True
elif resp.status_code == 403:
    # IP 被 qBittorrent 封禁
    break
```

关键行为：
- **`verify=False`**：二维码不验证 SSL 证书（家庭服务器/NAS 自签名证书常见）
- **403 不重试**：IP 被 qBittorrent 封禁时直接退出，不浪费重试
- **HTTP 错误 + 重试**：凭据错误时等待 5 秒重试，最多 `retry` 次
- **HTTPS 连接错误**：给出明确的降级提示（"If your qBittorrent uses plain HTTP, disable SSL"）

#### `qb_connect_failed_wait` 装饰的方法（4 个）

由 `module.ab_decorator` 提供自动重试机制，指数退避等待（5s / 15s / 45s / 120s / 300s）：

| 方法 | qBittorrent API 端点 | 用途 |
|---|---|---|
| `prefs_init(prefs)` | `POST app/setPreferences` | 设置 RSS 偏好 |
| `get_app_prefs()` | `GET app/preferences` | 获取下载器默认路径 |
| `torrents_info(...)` | `GET torrents/info` | 查询种子列表 |
| `torrents_files(hash)` | `GET torrents/files` | 查询种子文件列表 |

#### `add_torrents()`（第 136-188 行）

```python
data = {
    "savepath": save_path,
    "category": category,
    "paused": "false",
    "autoTMM": "false",
    "contentLayout": "NoSubfolder",   # 文件直接放在目录下，不嵌套
}
```

支持两种输入：URL 列表（磁力链）和文件上传（.torrent）。URL 通过 `\n` 拼接。文件通过 `httpx` 的 multipart form data 上传，键名为 `torrents_0, torrents_1, ...`。

内置 3 次重试，仅对 `ReadError / ConnectError / RequestError` 重试，其他异常抛出。

#### `torrents_rename_file()`（第 212-253 行）

```python
async def torrents_rename_file(self, torrent_hash, old_path, new_path, verify=True):
    resp = await self._client.post(self._url("torrents/renameFile"), data={...})
    if resp.status_code == 409:
        return False       # 冲突（目标文件名已存在）
    if not verify:
        return True
    # 验证：qBittorrent 可能返回 200 但尚未完成重命名（做种中）
    for attempt in range(3):
        delay = 0.1 * (2 ** attempt)    # 指数退避：0.1s, 0.2s, 0.4s
        await asyncio.sleep(delay)
        files = await self.torrents_files(torrent_hash)
        for f in files:
            if f.get("name") == new_path:
                return True
            if f.get("name") == old_path:
                if attempt < 2:
                    break              # 重试
                return False           # 最后一次仍然失败
```

重命名后执行验证轮询（最多 3 次，指数退避），应对 qBittorrent 在种子做种时延迟重命名的行为。

#### RSS 管理方法

| 方法 | 端点 | 409 处理 |
|---|---|---|
| `rss_add_feed(url, item_path)` | `POST rss/addFeed` | 仅 warning（可能重复添加） |
| `rss_remove_item(item_path)` | `POST rss/removeItem` | 仅 warning（可能已删除） |
| `rss_set_rule(rule_name, rule_def)` | `POST rss/setRule` | 无处理 |
| `rss_get_feeds()` | `GET rss/items` | — |
| `get_download_rule()` | `GET rss/rules` | — |
| `remove_rule(rule_name)` | `POST rss/removeRule` | — |

#### `set_category()`（第 300-311 行）— 自动重试

```python
async def set_category(self, _hash, category):
    resp = await self._client.post(self._url("torrents/setCategory"), data=...)
    if resp.status_code == 409:
        await self.add_category(category)     # 自动创建缺失的分类
        await self._client.post(...)          # 重试分类设置
```

409 时自动创建目标分类并重试，对上层透明。

---

### `client/aria2_downloader.py` — Aria2 JSON-RPC 实现

#### RPC 调用（第 19-35 行）

```python
async def _call(self, method, params=None):
    self._id += 1
    full_params = [f"token:{self.secret}"] + params
    payload = {
        "jsonrpc": "2.0",
        "id": self._id,
        "method": f"aria2.{method}",
        "params": full_params,
    }
    resp = await self._client.post(self._rpc_url, json=payload)
    result = resp.json()
    if "error" in result:
        raise Exception(f"Aria2 RPC error: {result['error']}")
    return result.get("result")
```

Aria2 认证通过 HTTP Basic Auth 的 `token:{secret}` 前置参数实现。

#### 支持的 vs 不支持的操作

| 操作 | 状态 |
|---|---|
| `auth()` | 实现（调用 `aria2.getVersion` 验证） |
| `add_torrents()` | 实现（`aria2.addUri` / `aria2.addTorrent`） |
| torrents_info / torrents_files / rename / etc. | **全部 `NotImplementedError`** |

`add_torrents()` 使用 `base64.b64encode` 编码 .torrent 文件内容通过 JSON-RPC 传输。

Aria2 实现大量缺失——qBittorrent 是项目的原生目标平台，Aria2 仅支持最基本的添加种子功能。

---

### `client/mock_downloader.py` — 内存模拟

`MockDownloader` 用 Python dict 模拟 qBittorrent 状态：

```python
self._torrents: dict[str, dict] = {}
self._rules: dict[str, dict] = {}
self._feeds: dict[str, dict] = {}
self._categories: set[str] = {"Bangumi", "BangumiCollection"}
```

**测试辅助方法：**

```python
def add_mock_torrent(self, name, hash=None, category="Bangumi", state="completed",
                      save_path="/tmp/mock-downloads", files=None) -> str:
    ...

def get_state(self) -> dict[str, Any]:
    return {
        "torrents": self._torrents,
        "rules": self._rules,
        "feeds": self._feeds,
        "categories": list(self._categories),
    }
```

在开发和测试中替代真实 qBittorrent，支持全量 API 模拟（含文件列表、重命名、分类、tag 等）。

---

### `client/tr_downloader.py` — 空占位

空文件，无任何代码。Transmission 支持尚未实现。

---

### `exceptions.py`

```python
class ConflictError(Exception):
    pass
```

定义了一个 `ConflictError` 异常，但当前模块内**无人使用**此异常。

---

## 对外依赖

| 文件 | 导入 | 来源模块 |
|---|---|---|
| `download_client.py` | `settings` | conf |
| `download_client.py` | `Bangumi, Torrent` | models |
| `download_client.py` | `RequestContent` | network |
| `path.py` | `PLATFORM, settings` | conf |
| `path.py` | `Bangumi, BangumiUpdate` | models |
| `qb_downloader.py` | `qb_connect_failed_wait` | ab_decorator |
| `aria2_downloader.py` | `settings` | conf |

总依赖：`conf` + `models` + `network` + `ab_decorator`

---

## 内部依赖关系

```
downloader/
├── __init__.py
│   └── download_client.py ──→ path.py (TorrentPath)
│                              └─→ conf, models (settings, Bangumi)
│                              └─→ network (RequestContent)
│                              └─→ client/qb_downloader.py  (核心实现)
│                              └─→ client/aria2_downloader.py
│                              └─→ client/mock_downloader.py
│
├── path.py ──→ conf (PLATFORM, settings)
│             └─→ models (Bangumi)
│
├── exceptions.py （无依赖）
├── client/__init__.py （空）
├── client/qb_downloader.py ──→ ab_decorator (qb_connect_failed_wait)
├── client/aria2_downloader.py ──→ conf (settings)
├── client/mock_downloader.py （无模块依赖）
└── client/tr_downloader.py （空）
```

---

## 消费方汇总

| 消费方 | 用途 |
|---|---|
| `rss/engine.py` | RSS 引擎：添加种子到下载器 |
| `manager/collector.py` | 季收集器：添加/移动种子 |
| `manager/torrent.py` | 种子管理器：CRUD 操作 |
| `manager/renamer.py` | 文件重命名：重命名种子文件 |
| `core/sub_thread.py` | 后台线程：轮询下载器状态 |
| `api/rss.py` | REST API：RSS 规则管理 |
| `api/downloader.py` | REST API：下载器种子管理 |
| `checker/checker.py` | 健康检查：验证下载器连通性 |
| `mcp/tools.py` | MCP 工具：搜索/下载控制 |

---

## 设计特点

1. **策略模式**：`__getClient()` 根据 `settings.downloader.type` 选择后端，新增下载器只需实现相同接口并注册到工厂。

2. **惰性导入**：各客户端实现在工厂分支内 `import`，避免加载未使用的下载器依赖。

3. **SSL verify=False**：家庭 NAS / Docker 环境自签名证书常见，全局禁用证书验证。

4. **重命名验证轮询**：qBittorrent 在种子做种时可能延迟重命名，`torrents_rename_file` 用指数退避轮询直至确认。

5. **自动补全缺失分类**：`set_category` 遇到 409 时自动创建分类后重试。

6. **RSS 规则驱动**：`set_rule` 利用 qBittorrent 内置 RSS 下载器，无需自行轮询 RSS → 下载种子 → 添加下载。

7. **文件分类**：`check_files` 分离媒体文件和字幕文件，为后续重命名提供输入。

## 潜在问题

- `DownloadClient.__aenter__` 不支持重复进入（`self.authed` 为 `True` 后不会重新认证）
- `aria2_downloader.py` 大量方法未实现（17/23 个 `NotImplementedError`），仅支持添加种子
- `tr_downloader.py` 为空文件，Transmission 支持尚未开始
- `ConflictError` 定义在 `exceptions.py` 但无人使用
- 种子哈希的 tag `ab:{bangumi.id}` 不带验证——若 `bangumi.id` 为 `None`，tag 值为 `"ab:None"`
- `logout()` 在 `QbDownloader` 中即使 `logout` 请求失败也会 `aclose()` 客户端
