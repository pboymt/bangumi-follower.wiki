# `mcp` — Model Context Protocol 集成模块

`mcp` 实现了 [Model Context Protocol](https://modelcontextprotocol.io) 服务端，将 Auto_Bangumi 的番剧订阅、RSS 源、下载状态等能力以标准化接口暴露给 MCP 客户端（如 Claude Desktop）。通过 SSE 传输 + CIDR IP 白名单 / Bearer Token 鉴权，限制在本地网络访问。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 文档 + 导出 `create_mcp_app` |
| `server.py` | MCP Server 组装 — `Server` + SSE 传输 + 工具/资源处理器 + 中间件 |
| `tools.py` | 10 个 MCP 工具定义与实现（359 行，核心文件） |
| `resources.py` | 4 个 MCP 资源定义 + URI 分发 |
| `security.py` | McpAccessMiddleware — CIDR IP 白名单 + Bearer Token 双重鉴权 |

---

## 逐文件代码分析

### `__init__.py` — 模块文档 + 导出

```python
from .server import create_mcp_starlette_app as create_mcp_app
```

仅有重导出。模块 docstring 提供了使用示例：
```python
from module.mcp import create_mcp_app
app = create_mcp_app()  # returns Starlette ASGI app, mount at /mcp
```

---

### `server.py` — MCP 服务器组装

#### 单例 Server（第 27-28 行）

```python
server = Server("autobangumi")
sse = SseServerTransport("/messages/")
```

`Server` 和 `SSE` 传输均为模块级单例。

#### 4 个 MCP 回调装饰器

| 装饰器 | 处理函数 | 行为 |
|---|---|---|
| `@server.list_tools()` | `list_tools()` | 返回 `TOOLS` 列表 |
| `@server.call_tool()` | `call_tool(name, args)` | 委托 `handle_tool()` |
| `@server.list_resources()` | `list_resources()` | 返回 `RESOURCES` 列表 |
| `@server.list_resource_templates()` | `list_resource_templates()` | 返回 `RESOURCE_TEMPLATES` 列表 |
| `@server.read_resource()` | `read_resource(uri)` | 委托 `handle_resource()` |

#### `handle_sse(request)`（第 58-68 行）

```python
async def handle_sse(request: Request):
    async with sse.connect_sse(...) as streams:
        await server.run(streams[0], streams[1], server.create_initialization_options())
```

SSE 端点处理器。MCP 客户端（如 Claude Desktop）通过 SSE 订阅后，在此运行完整的 MCP 会话。

#### `create_mcp_starlette_app()`（第 71-88 行）

```python
def create_mcp_starlette_app() -> Starlette:
    app = Starlette(routes=[
        Route("/sse", endpoint=handle_sse),              # MCP SSE 流
        Mount("/messages", app=sse.handle_post_message), # 客户端回信
    ])
    app.add_middleware(McpAccessMiddleware)
    return app
```

返回 Starlette 子应用，挂载到主 FastAPI 应用的 `/mcp` 路径：

`/mcp/sse` — SSE 端点
`/mcp/messages/` — 客户端到服务器的消息推送

---

### `tools.py` — MCP 工具集

#### 10 个 MCP 工具定义（第 15-172 行）

每个工具定义包含 `name`、`description`、`inputSchema`（JSON Schema 格式）：

| 工具名 | 描述 | 参数 |
|---|---|---|
| `list_anime` | 列出所有已订阅番剧 | `active_only: bool` |
| `get_anime` | 获取单个番剧详情 | `id: int` (required) |
| `search_anime` | 跨站点搜索种子 | `keywords: str`, `site: str` |
| `subscribe_anime` | 订阅新番剧 | `rss_link: str`, `parser: str` |
| `unsubscribe_anime` | 取消订阅 | `id: int`, `delete: bool` |
| `list_downloads` | 下载器传输状态 | `status: str` |
| `list_rss_feeds` | RSS 源健康状态 | (无参数) |
| `get_program_status` | 程序运行状态 | (无参数) |
| `refresh_feeds` | 立即刷新 RSS | (无参数) |
| `update_anime` | 更新番剧设置 | `id`, `episode_offset`, `season_offset`, `season`, `filter` |

#### `_bangumi_to_dict(b)`（第 175-195 行）

```python
def _bangumi_to_dict(b: Bangumi) -> dict:
    return {
        "id": b.id, "official_title": ..., "title_raw": ..., "season": ...,
        "group_name": ..., "dpi": ..., "source": ..., "subtitle": ...,
        "episode_offset": ..., "season_offset": ..., "filter": ...,
        "rss_link": ..., "poster_link": ..., "added": ..., "save_path": ...,
        "deleted": ..., "archived": ..., "eps_collect": ...,
    }
```

Bangumi → JSON 转换器，供资源和工具共用。

#### `handle_tool(name, arguments)`（第 198-210 行）

```python
async def handle_tool(name: str, arguments: dict) -> list[types.TextContent]:
    try:
        result = await _dispatch(name, arguments)
        return [types.TextContent(type="text", text=json.dumps(result, ...))]
    except Exception as e:
        logger.exception(...)
        return [types.TextContent(type="text", text=json.dumps({"error": str(e)}))]
```

统一错误处理：任何工具异常返回 JSON `{"error": "..."}`。

#### `_dispatch(name, args)`（第 213-235 行）

命令分发器，名到函数的映射表：

| 工具 | 处理函数 |
|---|---|
| `list_anime` | `_list_anime(active_only)` |
| `get_anime` | `_get_anime(id)` |
| `search_anime` | `_search_anime(keywords, site)` |
| `subscribe_anime` | `_subscribe_anime(rss_link, parser)` |
| `unsubscribe_anime` | `_unsubscribe_anime(id, delete)` |
| `list_downloads` | `_list_downloads(status)` |
| `list_rss_feeds` | `_list_rss_feeds()` |
| `get_program_status` | `_get_program_status()` |
| `refresh_feeds` | `_refresh_feeds()` |
| `update_anime` | `_update_anime(args)` |

#### `_search_anime(keywords, site)`（第 255-263 行）

```python
keyword_list = keywords.split()
results = []
async with SearchTorrent() as st:
    async for item_json in st.analyse_keyword(keywords=keyword_list, site=site):
        results.append(json.loads(item_json))
        if len(results) >= 20:
            break
return results
```

SSE 流消费；最多取 20 条结果。

#### `_subscribe_anime(rss_link, parser)`（第 266-273 行）

订阅流程：
```
1. RSSAnalyser.link_to_data() → Bangumi (RSS → 标题解析 → TMDB 元数据)
2. SeasonCollector.subscribe_season() → 写入 RSS 规则 + 下载
```

#### `_list_downloads(status)`（第 285-302 行）

调用 `DownloadClient.get_torrent_info()`，限定 `category="Bangumi"`，仅返回前端关注字段。

#### `_get_program_status()`（第 324-331 行）

```python
def _get_program_status() -> dict:
    from module.api.program import program  # 延迟导入
    return {"version": VERSION, "running": program.is_running, "first_run": program.first_run}
```

通过 `module.api.program.program` 获取 `Program` 单例的运行状态。

#### `_update_anime(args)`（第 341-358 行）

```python
existing = manager.bangumi.search_id(bangumi_id)
update_data = BangumiUpdate(**existing.model_dump())  # 复制当前值
# 仅覆盖传入的参数
if "episode_offset" in args: update_data.episode_offset = args["episode_offset"]
...
resp = await manager.update_rule(bangumi_id, update_data)
```

Partial update 实现：用 `BangumiUpdate(**existing.model_dump())` 填充默认值，仅覆盖显式传入的字段。

---

### `resources.py` — MCP 资源

#### 3 个静态资源 + 1 个模板资源

| URI | 名称 | 描述 |
|---|---|---|
| `autobangumi://anime/list` | All tracked anime | 全部已订阅番剧列表 |
| `autobangumi://status` | Program status | 版本 + 运行状态 |
| `autobangumi://rss/feeds` | RSS feeds | 所有 RSS 源 + 连接健康状态 |
| `autobangumi://anime/{id}` (模板) | Anime details | 单条番剧详情 |

#### `handle_resource(uri)`（第 53-108 行）

URI 分发：

- `autobangumi://anime/list` → `TorrentManager.bangumi.search_all()` → JSON
- `autobangumi://status` → `program.is_running` + `program.first_run`（延迟导入）
- `autobangumi://rss/feeds` → `RSSEngine.rss.search_all()` → JSON（含 `connection_status` / `last_checked_at`）
- `autobangumi://anime/{id}` → `TorrentManager.search_one(id)` → JSON

---

### `security.py` — 访问控制

#### CIDR 缓存解析器（第 16-23 行）

```python
@lru_cache(maxsize=128)
def _parse_network(cidr: str) -> ipaddress.IPv4Network | ipaddress.IPv6Network | None:
    try:
        return ipaddress.ip_network(cidr, strict=False)
    except ValueError:
        logger.warning("[MCP] Invalid CIDR in whitelist: %s", cidr)
        return None
```

128 条 LRU 缓存，`strict=False` 允许非严格 CIDR（如 `192.168.0.1/24` 自动修正为 `192.168.0.0/24`）。

#### `_is_allowed(host, whitelist)`（第 25-35 行）

```python
def _is_allowed(host: str, whitelist: list[str]) -> bool:
    try:
        addr = ipaddress.ip_address(host)
    except ValueError:
        return False
    for cidr in whitelist:
        net = _parse_network(cidr)
        if net and addr in net:
            return True
    return False
```

逐 CIDR 匹配，任一命中即放行。

#### `clear_network_cache()`（第 38-40 行）

```python
def clear_network_cache():
    _parse_network.cache_clear()
```

配置重载后调用，清除 CIDR 缓存。

#### `McpAccessMiddleware`（第 43-68 行）

Starlette `BaseHTTPMiddleware`，双重鉴权策略：

```
请求到达 /mcp/*
  │
  ├─ Authorization: Bearer xxx 存在于 settings.security.mcp_tokens → 放行
  │
  ├─ 客户端 IP 在 settings.security.mcp_whitelist 内 → 放行
  │
  └─ 两者均不满足 → 返回 403 {"error": "MCP access denied"}
```

**白名单空列表语义**：`mcp_whitelist=[]` 拒绝所有 IP（除非有 token），与 `login_whitelist` 默认放行不同。

---

## 依赖关系

### 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `server.py` | `mcp` 库 + `starlette` | 第三方 |
| `tools.py` | `VERSION` | conf |
| `tools.py` | `DownloadClient` | downloader |
| `tools.py` | `SeasonCollector`, `TorrentManager` | manager |
| `tools.py` | `Bangumi`, `BangumiUpdate`, `RSSItem` | models |
| `tools.py` | `RSSAnalyser`, `RSSEngine` | rss |
| `tools.py` | `SearchTorrent` | searcher |
| `tools.py` | `program` (延迟导入) | api |
| `resources.py` | `VERSION` | conf |
| `resources.py` | `TorrentManager` | manager |
| `resources.py` | `Bangumi` | models |
| `resources.py` | `RSSEngine` | rss |
| `resources.py` | `program` (延迟导入) | api |
| `security.py` | `settings` | conf |

全依赖：**`conf` + `downloader` + `manager` + `models` + `rss` + `searcher` + `api`（`program` 延迟导入）**

### 内部依赖

```
mcp/
├── __init__.py → server.py
│
├── server.py   → resources.py (RESOURCES, RESOURCE_TEMPLATES, handle_resource)
│               → security.py (McpAccessMiddleware)
│               → tools.py (TOOLS, handle_tool)
│
├── tools.py    → conf, downloader, manager, models, rss, searcher
│               → api (延迟导入 _get_program_status)
│
├── resources.py → conf, manager, models, rss
│               → tools.py (_bangumi_to_dict)
│               → api (延迟导入 handle_resource)
│
└── security.py → conf
```

---

## 消费方汇总

| 消费方 | 用途 |
|---|---|
| **main.py** | `app.mount("/mcp", create_mcp_app())` — 挂载到 FastAPI 主应用 |
| **security/api.py** | 复用 `_is_allowed` 函数做登录 IP 白名单检查 |

---

## 数据流

```
MCP Client (Claude Desktop)
  │ SSE connect → /mcp/sse
  │
  ▼
McpAccessMiddleware
  │ CIDR 或 Token 鉴权
  │
  ▼
handle_sse()
  │ MCP Session (JSON-RPC over SSE)
  │
  ├─ list_tools()     → TOOLS
  ├─ call_tool(name)  → _dispatch → 具体实现 → JSON
  ├─ list_resources() → RESOURCES + RESOURCE_TEMPLATES
  └─ read_resource()  → handle_resource → JSON
```

---

## 设计特点

1. **双层传输架构**：SSE（服务端→客户端） + POST /messages/（客户端→服务端），标准 MCP 实现。

2. **Starlette 子应用**：MCP 独立为 Starlette ASGI 子应用挂载于 `/mcp`，与主 FastAPI 应用隔离。`McpAccessMiddleware` 仅作用于 MCP 路径。

3. **双重鉴权**：Bearer Token（适用于编程客户端） + CIDR IP 白名单（适用于本地桌面客户端）。白名单空列表=拒绝所有，与 `login_whitelist` 默认放行语义不同。

4. **CIDR 解析缓存**：`@lru_cache` 缓存 CIDR → `ip_network` 解析结果，避免每次请求重复解析。`clear_network_cache()` 在配置重载后清除。

5. **延迟导入 `program`**：`_get_program_status()` 和 `handle_resource()` 在函数内导入 `module.api.program.program`，避免 MCP 初始化时循环依赖。

6. **统一异常处理**：任何工具抛出异常 → JSON `{"error": str(e)}`，不崩溃 MCP 会话。

7. **部分更新**：`_update_anime` 用 `BangumiUpdate(**existing.model_dump())` 复制当前值再覆盖，避免遗漏未传入的字段。

## 潜在问题

- CIDR 白名单仅检查 IPv4/IPv6，`_is_allowed` 中 `ip_address()` 失败时返回 `False`，不记录日志（但中间件会 log warning）
- `mcp_whitelist=[]` 拒绝全部 vs `login_whitelist=[]` 允许全部 — 相同配置不同行为可能造成用户混淆
- `_search_anime` 硬编码最多 20 条结果，无参数控制
- `_subscribe_anime` 中 `analyser.link_to_data()` 可能返回非 `Bangumi` 类型（如错误响应），`hasattr(data, "msg_en")` 的类型判断不够精确
- `handle_resource` 中 `autobangumi://status` 使用 `program.is_running` 和 `program.first_run` — `first_run` 属性在 `ProgramStatus` 中调用 `check_first_run()`，涉及文件存在性检查，每次资源读取都会触发
