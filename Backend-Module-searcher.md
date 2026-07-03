# `searcher` — 种子搜索模块

`searcher` 是后端的种子搜索模块，支持通过 Mikan / Nyaa / DMHY 等多源 RSS 搜索番剧种子。结合 `RSSAnalyser` 解析搜索结果，通过 SSE (Server-Sent Events) 实时推送到前端。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 导出 `SearchTorrent`、`SEARCH_CONFIG` |
| `provider.py` | 搜索 URL 生成器 — `search_url()` + `SEARCH_CONFIG` 常量 |
| `searcher.py` | `SearchTorrent(RequestContent, RSSAnalyser)` — 多继承搜索入口 |

---

## 逐文件代码分析

### `provider.py` — 搜索 URL 工厂

#### `SEARCH_CONFIG`（来自 `module.conf.search_provider`）

3 个默认搜索源 URL 模板：

```python
DEFAULT_PROVIDER = {
    "mikan": "https://mikanani.me/RSS/Search?searchstr=%s",
    "nyaa":  "https://nyaa.si/?page=rss&q=%s&c=0_0&f=0",
    "dmhy":  "http://dmhy.org/topics/rss/rss.xml?keyword=%s",
}
```

`%s` 占位符由 `search_url()` 替换。

#### `search_url(site, keywords) -> RSSItem`（第 7-20 行）

```python
def search_url(site: str, keywords: list[str]) -> RSSItem:
    keyword = "+".join(keywords)
    search_str = re.sub(r"[\W_ ]", "+", keyword)     # 非单词字符 → "+"
    if site in SEARCH_CONFIG.keys():
        url = re.sub(r"%s", search_str, SEARCH_CONFIG[site])
        parser = "mikan" if site == "mikan" else "tmdb"
        return RSSItem(url=url, aggregate=False, parser=parser)
    else:
        raise ValueError(f"Site {site} is not supported")
```

三步构建搜索 URL：
1. 关键词列表用 `+` 拼接
2. 非单词/下划线/空格字符全部替换为 `+`（`\W_ `）
3. 将模板中的 `%s` 替换为搜索字符串

`parser` 字段：Mikan 源用 `"mikan"`，其他源用 `"tmdb"`（通过 TMDB API 获取官方标题）。

---

### `searcher.py` — 搜索主逻辑

`SearchTorrent` 使用**多继承**，同时获得 `RequestContent`（HTTP 请求）和 `RSSAnalyser`（标题解析）的能力。

```python
class SearchTorrent(RequestContent, RSSAnalyser):
```

#### `SEARCH_KEY`（第 14-21 行）

```python
SEARCH_KEY = [
    "group_name",    # 字幕组
    "title_raw",     # 原始标题
    "season_raw",    # 季原始标识
    "subtitle",      # 字幕类型
    "source",        # 片源
    "dpi",           # 分辨率
]
```

用于构建"精准搜索"关键词列表。从 `Bangumi` 对象的这些字段取值，拼接为搜索词。

#### `search_torrents(rss_item)`（第 30-31 行）

```python
async def search_torrents(self, rss_item: RSSItem) -> list[Torrent]:
    return await self.get_torrents(rss_item.url)
```

委托给 `RequestContent.get_torrents()` — RSS XML 解析 + filter 过滤。

#### `_fetch_tmdb_poster(title)`（第 33-47 行）

```python
async def _fetch_tmdb_poster(self, title):
    if title in _poster_cache:
        return _poster_cache[title]
    tmdb_info = await tmdb_parser(title, "zh", test=True)
    if tmdb_info and tmdb_info.poster_link:
        _poster_cache[title] = tmdb_info.poster_link
        return tmdb_info.poster_link
    _poster_cache[title] = None
    return None
```

`test=True` 时 TMDB 解析器返回 URL 而非保存本地。

`_poster_cache` 模块级字典，进程内持久。

#### `analyse_keyword(keywords, site, limit)`（第 49-70 行）

SSE 流式搜索入口，通过 `yield` 逐条推送 JSON 给前端：

```python
async def analyse_keyword(self, keywords, site="mikan", limit=100):
    rss_item = search_url(site, keywords)
    torrents = await self.search_torrents(rss_item)
    exist_list = []
    for torrent in torrents:
        if len(exist_list) >= limit:
            break
        bangumi = await self.torrent_to_data(torrent=torrent, rss=rss_item)
        if bangumi:
            special_link = self.special_url(bangumi, site).url
            if special_link not in exist_list:
                bangumi.rss_link = special_link
                exist_list.append(special_link)
                if not bangumi.poster_link and bangumi.official_title:
                    tmdb_poster = await self._fetch_tmdb_poster(bangumi.official_title)
                    if tmdb_poster:
                        bangumi.poster_link = tmdb_poster
                yield json.dumps(bangumi.dict(), separators=(",", ":"))
```

**完整流程：**

```
1. search_url(keywords) → RSSItem (搜索 URL)
2. get_torrents(url)    → list[Torrent] (RSS 种子列表)
3. torrent_to_data()    → Bangumi (标题解析 + 官方元数据)
4. special_url(bangumi) → RSSItem (精准搜索 URL)
5. TMDB 海报补充        → 若官方标题有但海报空缺
6. yield JSON           → SSE EventSourceResponse
```

**去重机制：** `exist_list` 追踪已输出的 `special_url`，避免同一番剧因多个同质标题重复出现。

#### `special_url(data, site)`（第 72-76 行）

```python
@staticmethod
def special_url(data: Bangumi, site: str) -> RSSItem:
    keywords = [getattr(data, key) for key in SEARCH_KEY if getattr(data, key)]
    url = search_url(site, keywords)
    return url
```

从解析后的 `Bangumi` 对象提取 `SEARCH_KEY` 中的字段值作为关键词，构建更精准的搜索 URL 供后续批量下载使用。

例如：解析结果 `{group_name: "LoliHouse", title_raw: "葬送のフリーレン", season_raw: "S2", ...}`
→ 搜索词 `"LoliHouse+葬送のフリーレン+S2+..."`

#### `search_season(data, site)`（第 78-81 行）

```python
async def search_season(self, data: Bangumi, site="mikan") -> list[Torrent]:
    rss_item = self.special_url(data, site)
    torrents = await self.search_torrents(rss_item)
    return [torrent for torrent in torrents if data.title_raw in torrent.name]
```

精准搜索后额外用 `title_raw` 做二次过滤，确保返回的种子名包含原始标题。

---

## 依赖关系

### 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `provider.py` | `SEARCH_CONFIG` | conf |
| `provider.py` | `RSSItem` | models |
| `searcher.py` | `Bangumi, RSSItem, Torrent` | models |
| `searcher.py` | `RequestContent` | network |
| `searcher.py` | `tmdb_parser` | parser |
| `searcher.py` | `RSSAnalyser` | rss |

全依赖：**`conf` + `models` + `network` + `parser` + `rss`**

### 内部依赖

```
searcher/
├── __init__.py → provider.py (SEARCH_CONFIG)
│              → searcher.py (SearchTorrent)
│
├── provider.py → conf (SEARCH_CONFIG), models (RSSItem)
│
└── searcher.py
    ├── provider.py (search_url)
    ├── models (Bangumi, RSSItem, Torrent)
    ├── network (RequestContent — 继承)
    ├── parser/analyser/tmdb_parser (tmdb_parser)
    └── rss (RSSAnalyser — 继承)
```

---

## 消费方汇总

| 消费方 | 导入内容 | 用途 |
|---|---|---|
| **api/search.py** | `SearchTorrent`, `SEARCH_CONFIG` | SSE 搜索 API 端点 |
| **manager/collector.py** | `SearchTorrent` | 季收集中搜索缺失种子 |
| **mcp/tools.py** | `SearchTorrent` | MCP 搜索工具 |

---

## 完整工作流

### SSE 搜索流程

```
前端 SSE 请求 → api/search.py
  └─→ SearchTorrent.analyse_keyword(keywords, site, limit)
       ├─ provider.search_url() → RSSItem
       ├─ RequestContent.get_torrents() → list[Torrent]
       ├─ RSSAnalyser.torrent_to_data() → Bangumi
       ├─ special_url() → 精准搜索 URL
       ├─ _fetch_tmdb_poster() → 海报补充
       └─ yield JSON → EventSourceResponse
```

### 季收集流程

```
manager/collector.py
  └─→ SearchTorrent.search_season(data, site)
       ├─ special_url() → 精准搜索 URL
       ├─ get_torrents() → list[Torrent]
       └─ title_raw 二次过滤 → list[Torrent]
```

---

## 设计特点

1. **多继承组合网络+解析**：`SearchTorrent(RequestContent, RSSAnalyser)` 同时获得 HTTP 请求和标题解析能力，无需额外组合。

2. **SSE 流式输出**：`analyse_keyword` 使用 `yield` 逐条推送 JSON，前端可实时显示搜索结果。`separators=(",", ":")` 最小化 JSON 体积。

3. **两级搜索**：先用宽关键词搜索，再用 `special_url` 生成精准 URL（用于后续批量下载），去重机制避免重复。

4. **TMDB 海报缓存**：`_poster_cache` 模块级字典缓存 TMDB 海报查询结果，避免重复 API 调用。

5. **搜索源模板化**：`SEARCH_CONFIG` 提供统一占位符 `%s`，新增搜索源只需添加 URL 模板。parser 类型根据 site 名自动推断。

## 潜在问题

- `search_url()` 中的 `re.sub(r"%s", ...)` 会替换**第一个** `%s`，若 URL 模板中含多个 `%s` 则只有第一个被替换
- `analyse_keyword` 中 `special_url` 生成的 URL 用于去重，但同一个番剧在不同搜索词下可能生成不同的 `special_url`，导致去重失效
- `search_season` 的 `title_raw in torrent.name` 子串匹配在复杂标题中可能误匹配
- `_poster_cache` 无大小上限和 TTL，可能存在内存泄漏
- `SearchTorrent` 多继承 `RequestContent` 和 `RSSAnalyser`，两者都继承 `RequestURL` → C3 线性化可能带来意料之外的方法解析顺序
