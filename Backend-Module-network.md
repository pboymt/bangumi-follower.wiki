# `network` — HTTP 客户端模块

`network` 是后端的 HTTP 通信层，基于 `httpx.AsyncClient` 封装。提供共享连接池、代理切换、自动重试、RSS XML 解析等功能。全项目 16 处导入，是除 `conf` 外最广泛使用的模块。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 公开接口：导出 `RequestContent` |
| `request_url.py` | 底层 HTTP 客户端 `RequestURL` + 共享客户端工厂 `get_shared_client()` |
| `request_contents.py` | 高级封装 `RequestContent(RequestURL)` — torrent 获取、XML/JSON/HTML 解析 |
| `site/__init__.py` | 导出 `rss_parser` |
| `site/mikan.py` | Mikan RSS XML 解析器 `rss_parser()` + `mikan_title()` |

---

## 逐文件代码分析

### `request_url.py` — 共享 HTTP 客户端

#### 模块级共享客户端（第 12-13 行）

```python
_shared_client: httpx.AsyncClient | None = None
_shared_client_proxy_key: str | None = None
```

全局变量，进程内所有 `RequestURL` 实例共用同一个 `httpx.AsyncClient`。代理变化时自动重建。

#### `_proxy_config_key()`（第 16-19 行）

```python
def _proxy_config_key() -> str:
    if settings.proxy.enable:
        return f"{settings.proxy.type}:{settings.proxy.host}:{settings.proxy.port}:{settings.proxy.username}"
    return ""
```

生成代理身份标识串，用于判断代理配置是否变更。`settings.proxy.password` **不参与** key 计算——密码变更不会触发客户端重建。这意味着密码更新后需重启进程才能生效。

#### `get_shared_client()`（第 22-49 行）— 异步工厂

```python
async def get_shared_client() -> httpx.AsyncClient:
    global _shared_client, _shared_client_proxy_key
    current_key = _proxy_config_key()
    if _shared_client is not None and _shared_client_proxy_key == current_key:
        return _shared_client                    # 缓存命中，直接返回
    if _shared_client is not None:
        await _shared_client.aclose()            # 代理配置变化，关闭旧客户端
    timeout = httpx.Timeout(connect=10.0, read=30.0, write=10.0, pool=10.0)
    if settings.proxy.enable:
        if "http" in settings.proxy.type:
            # HTTP 代理（支持 http 和 https）
            ...
            _shared_client = httpx.AsyncClient(proxy=proxy_url, timeout=timeout)
        elif settings.proxy.type == "socks5":
            # SOCKS5 代理（通过 httpx_socks 扩展）
            ...
            transport = AsyncProxyTransport.from_url(socks_url, rdns=True)
            _shared_client = httpx.AsyncClient(transport=transport, timeout=timeout)
        else:
            _shared_client = httpx.AsyncClient(timeout=timeout)
    else:
        _shared_client = httpx.AsyncClient(timeout=timeout)
    _shared_client_proxy_key = current_key
    return _shared_client
```

代理类型分三种路径：

| `settings.proxy.type` | 实现方式 | 依赖 |
|---|---|---|
| `http` / `https` | `httpx.AsyncClient(proxy=...)` | httpx 内置 |
| `socks5` | `AsyncProxyTransport.from_url(url, rdns=True)` | `httpx_socks` 外部包 |
| 其他（不含 `"http"` 且不是 `socks5`） | 无代理 | — |

凭据拼接逻辑：

```python
proxy_url = f"http://{username}:{password}@{host}:{port}"    # HTTP 代理
socks_url = f"socks5://{username}:{password}@{host}:{port}"  # SOCKS5 代理
```

无凭据时省略 `username:password@` 段。

#### `RequestURL` 类（第 52-153 行）

**初始化：**

```python
class RequestURL:
    DEFAULT_UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/120.0.0.0 Safari/537.36"

    def __init__(self):
        self.header = {"User-Agent": self.DEFAULT_UA, "Accept": "application/xml"}
        self._client: httpx.AsyncClient | None = None
```

`_client` 在 `__aenter__` 中通过 `get_shared_client()` 赋值，**不在构造函数中获取**。

**`_get_headers(url)`（第 60-73 行）— 动态请求头：**

```python
def _get_headers(self, url: str) -> dict:
    base_headers = {
        "User-Agent": self.DEFAULT_UA,
        "Accept-Language": "en-US,en;q=0.9",
        "Accept-Encoding": "gzip, deflate",
        "Connection": "keep-alive",
    }
    if url.endswith(".torrent") or "/download/" in url:
        base_headers["Accept"] = "application/x-bittorrent, application/octet-stream, */*"
    else:
        base_headers["Accept"] = "application/xml, text/xml, */*"
    return base_headers
```

根据 URL 尾部判断资源类型：`.torrent` 或包含 `/download/` 时使用 BitTorrent MIME；否则默认请求 XML。

**`get_url(url, retry=3)`（第 75-99 行）— GET 请求 + 重试：**

```python
async def get_url(self, url, retry=3):
    try_time = 0
    headers = self._get_headers(url)
    while True:
        try:
            req = await self._client.get(url=url, headers=headers)
            req.raise_for_status()
            return req
        except httpx.HTTPStatusError as e:
            # 4xx/5xx 直接中断，不重试
            break
        except httpx.RequestError as e:
            # 网络错误（DNS/连接超时等）重试，每次间隔 5s
            try_time += 1
            if try_time >= retry:
                break
            await asyncio.sleep(5)
        except Exception as e:
            break
    return None
```

重试逻辑：仅 `httpx.RequestError`（网络层错误）会重试，最多 `retry` 次，间隔 5 秒。`HTTPStatusError`（服务端返回 4xx/5xx）**不重试**，直接返回 `None`。调用方需处理 `None` 返回值。

**`post_url(url, data, retry=3)`（第 101-123 行）— POST 请求：**

与 `get_url` 类似，使用 `self.header`（不含 `_get_headers` 的智能 Accept 切换）。

**`check_url(url)`（第 125-134 行）— HEAD 连通性检查：**

```python
async def check_url(self, url: str):
    if "://" not in url:
        url = f"http://{url}"       # 无协议前缀时自动补 http://
    req = await self._client.head(url=url, headers=self.header)
    return True   # 或捕获异常返回 False
```

**`post_form(url, data, files)`（第 136-145 行）— multipart/form-data 上传：**

给 qBittorrent 的 `torrents/add` 接口上传种子文件使用。

**`__aenter__` / `__aexit__`（第 147-153 行）— 异步上下文管理器：**

```python
async def __aenter__(self):
    self._client = await get_shared_client()
    return self

async def __aexit__(self, exc_type, exc_val, exc_tb):
    self._client = None   # 不关闭 — 客户端是共享的
```

`RequestURL` 设计为 async context manager 使用：

```python
async with RequestURL() as client:
    resp = await client.get_url("https://...")
```

退出时不关闭 `_client`，因为底层是模块级共享的 `_shared_client`。

---

### `request_contents.py` — 高级业务封装

`RequestContent(RequestURL)` 继承 `RequestURL`，在其基础上添加了业务语义的方法。

#### 继承自 RequestURL 的方法

| 方法 | 代理方法 | 用途 |
|---|---|---|
| `post_data(url, data)` | → `post_url(url, data)` | 通用 POST |
| `post_files(url, data, files)` | → `post_form(url, data, files)` | 文件上传 |
| `get_html(url)` | → `get_url` + `.text` | 获取 HTML 文本 |
| `get_content(url)` | → `get_url` + `.content` | 获取二进制内容 |
| `check_connection(url)` | → `check_url(url)` | 连接检查 |

#### `get_torrents(url, _filter, limit, retry)`（第 15-39 行）

```python
async def get_torrents(self, _url, _filter=None, limit=None, retry=3) -> list[Torrent]:
    soup = await self.get_xml(_url, retry)
    if soup:
        parsed_items = rss_parser(soup)          # site/mikan.py 的 XML 解析器
        torrents: list[Torrent] = []
        if _filter is None:
            _filter = "|".join(settings.rss_parser.filter)   # 默认过滤规则
        for _title, torrent_url, homepage in parsed_items:
            if re.search(_filter, _title) is None:           # 过滤匹配
                torrents.append(Torrent(name=_title, url=torrent_url, homepage=homepage))
            if isinstance(limit, int) and len(torrents) >= limit:
                break
        return torrents
    return []
```

完整流程：
1. 调用 `get_xml()` 获取 RSS XML 的 `ElementTree` 对象
2. 调用 `rss_parser(soup)` 提取 `(title, url, homepage)` 三元组列表
3. 对每条记录用 `re.search(filter, title)` 做正则过滤——**匹配到 filter 的被排除**（`searched is None` 才保留）
4. 封装成 `Torrent` 模型返回

默认 filter 为 `settings.rss_parser.filter` 的 `|` 连接，如 `["720", "\\d+-\\d+"]` → `"720|\\d+-\\d+"`。含义：排除标题中含 "720" 或 "数字-数字" 的条目（通常是不完整的生肉或预告片）。

#### `get_xml(url, retry)`（第 41-48 行）

```python
async def get_xml(self, _url, retry=3) -> xml.etree.ElementTree.Element:
    req = await self.get_url(_url, retry)
    if req:
        return xml.etree.ElementTree.fromstring(req.text)
```

`get_url` 返回 `None` 时（网络错误）直接返回 `None`。

#### `get_json(url)` / `post_json(url, data)`（第 51-58 行）

```python
async def get_json(self, _url) -> dict:
    req = await self.get_url(_url)
    if req:
        return req.json()

async def post_json(self, _url, data: dict) -> dict:
    resp = await self.post_url(_url, data)
    return resp.json()
```

`post_json` 没有 `None` 检查——若 `post_url` 返回 `None`，`resp.json()` 会抛出 `AttributeError`。这看起来是一个潜在的 bug。

#### `get_rss_title(url)`（第 80-83 行）

```python
async def get_rss_title(self, _url):
    soup = await self.get_xml(_url)
    if soup:
        return soup.find("./channel/title").text
```

直接从 RSS feed 的 `<channel><title>` 中提取订阅源名称（如 "Mikan Project - 葬送的芙莉莲"）。

---

### `site/mikan.py` — Mikan RSS 解析器

#### `rss_parser(soup)`（第 6-22 行）

```python
def rss_parser(soup):
    results = []
    for item in soup.findall("./channel/item"):
        try:
            title = item.find("title").text
            enclosure = item.find("enclosure")
            if enclosure is not None:
                homepage = item.find("link").text
                url = enclosure.attrib.get("url")
            else:
                url = item.find("link").text
                homepage = ""
            results.append((title, url, homepage))
        except Exception as e:
            logger.warning("[RSS] Failed to parse RSS item: %s", e)
            continue
    return results
```

解析标准 RSS 2.0 结构，兼容两种格式：
- **有 `<enclosure>`**：种子 URL 从 `enclosure.attrib["url"]` 取，`homepage` 从 `<link>` 取
- **无 `<enclosure>`**：种子 URL 从 `<link>` 取，`homepage` 留空

每条 item 返回 `(title, url, homepage)` 三元组。

#### `mikan_title(soup)`（第 25-26 行）

```python
def mikan_title(soup):
    return soup.find("title").text
```

提取 RSS feed 的顶层 `<title>` 元素文本。

---

### `__init__.py` — 公开接口

```python
from .request_contents import RequestContent
```

只导出 `RequestContent`，不导出 `RequestURL`、`get_shared_client`、`rss_parser` 等。

---

## 对外依赖

| 被依赖者 | 导入内容 | 导入位置 |
|---|---|---|
| `request_url.py` | `from module.conf import settings` | 代理配置读取 |
| `request_contents.py` | `from module.conf import settings` | filter 默认值读取 |
| `request_contents.py` | `from module.models import Torrent` | 种子模型 |
| `request_contents.py` | `from .site import rss_parser` | RSS 解析 |

依赖模块：**`conf`**（settings）、**`models`**（Torrent）

---

## 内部模块依赖关系

```
network/
├── __init__.py
│   └── request_contents.py ──→ request_url.py (RequestURL)
│   │   └── site/__init__.py ──→ site/mikan.py (rss_parser)
│   │
├── request_url.py ──→ conf (settings)
│
└── site/mikan.py （无模块依赖）
```

---

## 消费方汇总

`RequestContent` 被 10 个模块的 16 个文件使用：

| 消费方模块 | 文件 | 用途 |
|---|---|---|
| **downloader** | `download_client.py` | 在 `__aenter__` 中创建 `RequestContent`，用于 qBittorrent Web API 调用 |
| **rss** | `analyser.py`, `engine.py` | 拉取 RSS feed、获取种子 |
| **parser** | `mikan_parser.py`, `bgm_parser.py`, `bgm_calendar.py`, `tmdb_parser.py` | 调用 TMDB/Bangumi.tv/Mikan API 做元数据查询 |
| **searcher** | `searcher.py` | 多源种子搜索 |
| **notification** | `base.py`, `telegram.py`, `slack.py`, `server_chan.py`, `wecom.py`, `bark.py` | 发送通知到各平台 |
| **api** | `setup.py` | 初始化向导中测试网络连通性 |
| **update** | `cross_version.py` | 跨版本升级中的网络请求 |

---

## 设计特点

1. **共享连接池**：`_shared_client` 单例复用 TCP 连接，减少握手开销。代理配置变化时自动 `aclose()` 旧客户端重建新实例。

2. **异步上下文管理器**：`RequestURL` 设计为 `async with` 使用，`__aenter__` 获取共享客户端，`__aexit__` 不关闭客户端（引用语义）。

3. **智能 User-Agent**：完整 Chrome 120 UA 串对抗 Cloudflare 验证；根据 URL 后缀自动切换 BitTorrent 或 XML Accept 头。

4. **重试策略**：网络层错误（`RequestError`）重试最多 3 次，间隔 5 秒；业务层错误（`HTTPStatusError` 4xx/5xx）**不重试**，立即返回 `None`。

5. **RSS 过滤**：`get_torrents` 使用 `settings.rss_parser.filter` 的正则排除不需要的种子（反匹配语义——filter 匹配的**被排除**）。

6. **Mikan 专用解析器**：`site/mikan.py` 硬编码处理 Mikan Project 的 RSS 2.0 XML 结构，兼容有无 `<enclosure>` 两种格式。

## 潜在问题

- `post_json()` 缺少 `None` 保护：`post_url` 返回 `None` 时 `resp.json()` 会抛出 `AttributeError`
- 代理密码变更不会触发客户端重建（密码未参与 `_proxy_config_key` 计算）
- `rss_parser` 硬编码为 Mikan 格式，不适合其他 RSS 源（如 nyaa、dmhy）
- `_get_headers` 仅基于 URL 后缀判断类型，URL 不含扩展名时可能误判
