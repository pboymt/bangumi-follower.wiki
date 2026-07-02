# `rss` — RSS 引擎模块

`rss` 是后端自动追番的核心模块，负责 RSS 订阅管理、种子拉取、标题解析匹配、自动添加下载。继承 `Database` 获得数据库访问能力，组合 `TitleParser` 获得标题解析能力。11 处引用，遍布 api/mcp/core/manager/update 等模块。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 公开接口：导出 `RSSAnalyser`、`RSSEngine` |
| `analyser.py` | `RSSAnalyser(TitleParser)` — RSS 转 Bangumi 对象 |
| `engine.py` | `RSSEngine(Database)` — RSS 调度引擎 |

---

## 逐文件代码分析

### `analyser.py` — RSS → Bangumi 数据转换

`RSSAnalyser` 继承 `TitleParser`，获得 `raw_parser()`、`mikan_parser()`、`tmdb_parser()` 等解析能力。

#### `official_title_parser(bangumi, rss, torrent)`（第 15-35 行）

根据 RSS 源的 `parser` 类型选择官方标题获取策略：

```python
async def official_title_parser(self, bangumi, rss, torrent):
    if rss.parser == "mikan":
        try:
            bangumi.poster_link, bangumi.official_title = await self.mikan_parser(
                torrent.homepage
            )
        except AttributeError:
            logger.warning("[Parser] Mikan torrent has no homepage info.")
    elif rss.parser == "tmdb":
        tmdb_title, season, year, poster_link = await self.tmdb_parser(
            bangumi.official_title, bangumi.season, settings.rss_parser.language
        )
        bangumi.official_title = tmdb_title
        bangumi.year = year
        bangumi.season = season
        bangumi.poster_link = poster_link
```

| `rss.parser` | 来源 | 获取内容 |
|---|---|---|
| `"mikan"` | Mikan 页面爬虫 | `poster_link` + `official_title`（从 `torrent.homepage` 抓取） |
| `"tmdb"` | TMDB API | `official_title` + `season` + `year` + `poster_link` |
| 其他 | 略过 | 不补充元数据 |

最后统一清理标题中非法文件名字符：

```python
if bangumi.official_title:
    bangumi.official_title = re.sub(r"[/:.\\]", " ", bangumi.official_title)
```

#### `get_rss_torrents(rss_link, full_parse)`（第 38-44 行）

```python
async def get_rss_torrents(rss_link, full_parse=True):
    async with RequestContent() as req:
        if full_parse:
            rss_torrents = await req.get_torrents(rss_link)
        else:
            rss_torrents = await req.get_torrents(rss_link, "\\d+-\\d+")
    return rss_torrents
```

`full_parse=True` 时使用 RSS 源的默认 filter；`False` 时使用 `"\\d+-\\d+"` 过滤——只保留含数字-数字模式的条目（通常为合集/批量发布）。

#### `torrents_to_data(torrents, rss, full_parse)`（第 46-60 行）

```python
async def torrents_to_data(self, torrents, rss, full_parse=True):
    new_data = []
    seen_titles: set[str] = set()
    for torrent in torrents:
        bangumi = self.raw_parser(raw=torrent.name)
        if bangumi and bangumi.title_raw not in seen_titles:
            await self.official_title_parser(bangumi=bangumi, rss=rss, torrent=torrent)
            if not full_parse:
                return [bangumi]               # 非全量仅返回第一个匹配
            seen_titles.add(bangumi.title_raw)
            new_data.append(bangumi)
    return new_data
```

遍历种子列表，解析每个种子标题 → `Bangumi` 对象，再补充官方元数据。`seen_titles` 集合防重复。`full_parse=False` 时短路返回第一个结果（用于手动添加 RSS 源时的快速预览）。

#### `rss_to_data(rss, engine, full_parse)`（第 69-84 行）

完整 RSS 源 → 新番剧列表的流程：

```python
async def rss_to_data(self, rss, engine, full_parse=True):
    # 1. 拉取 RSS 种子列表
    rss_torrents = await self.get_rss_torrents(rss.url, full_parse)

    # 2. 与已有番剧匹配，过滤出未匹配的
    torrents_to_add = engine.bangumi.match_list(rss_torrents, rss.url)

    # 3. 解析未匹配的种子为 Bangumi 对象
    new_data = await self.torrents_to_data(torrents_to_add, rss, full_parse)

    # 4. 批量入库
    engine.bangumi.add_all(new_data)
    return new_data
```

`engine.bangumi.match_list()` 会在匹配的同时自动更新 `rss_link`（将新的 RSS URL 追加到已有番剧）。

#### `link_to_data(rss)`（第 86-104 行）

单 RSS 链接手动添加时的快速导入：

```python
async def link_to_data(self, rss):
    torrents = await self.get_rss_torrents(rss.url, False)    # full_parse=False
    for torrent in torrents:
        data = await self.torrent_to_data(torrent, rss)
        if data:
            return data
    return ResponseModel(status=False, status_code=406, ...)
```

`full_parse=False` 只返回第一个匹配结果。失败时返回错误 `ResponseModel`。

---

### `engine.py` — RSS 调度引擎

`RSSEngine(Database)` 继承 `Database`，获得 `self.rss`、`self.torrent`、`self.bangumi` 等全部数据库能力。

#### 初始化（第 15-19 行）

```python
class RSSEngine(Database):
    def __init__(self, _engine=engine):
        super().__init__(_engine)
        self._to_refresh = False
        self._filter_cache: dict[str, re.Pattern] = {}
```

`_to_refresh` 标记是否需要全量刷新。`_filter_cache` 缓存编译后的正则模式。

#### `_get_torrents(rss)`（第 22-28 行）

```python
@staticmethod
async def _get_torrents(rss: RSSItem) -> list[Torrent]:
    async with RequestContent() as req:
        torrents = await req.get_torrents(rss.url)
        for torrent in torrents:
            torrent.rss_id = rss.id
    return torrents
```

拉取 RSS feed 获取种子列表，自动标注 `rss_id` 用于后续关联。

#### `pull_rss(rss_item)`（第 98-101 行）

```python
async def pull_rss(self, rss_item) -> list[Torrent]:
    torrents = await self._get_torrents(rss_item)
    new_torrents = self.torrent.check_new(torrents)
    return new_torrents
```

拉取 RSS + 过滤已下载过的种子（通过 URL 去重）。

#### `_pull_rss_with_status(rss_item)`（第 103-111 行）

```python
async def _pull_rss_with_status(self, rss_item):
    try:
        torrents = await self.pull_rss(rss_item)
        return torrents, None
    except Exception as e:
        return [], str(e)
```

包装了一层异常处理，返回 `(torrents, error_msg)` 二元组，供 `refresh_rss` 更新 `connection_status`。

#### `_get_filter_pattern(filter_str)`（第 113-132 行）

```python
def _get_filter_pattern(self, filter_str):
    if filter_str not in self._filter_cache:
        raw_pattern = filter_str.replace(",", "|")
        try:
            self._filter_cache[filter_str] = re.compile(raw_pattern, re.IGNORECASE)
        except re.error:
            # Fallback: 对每项做 re.escape 后拼接
            terms = filter_str.split(",")
            escaped = "|".join(re.escape(t) for t in terms)
            self._filter_cache[filter_str] = re.compile(escaped, re.IGNORECASE)
    return self._filter_cache[filter_str]
```

番剧的 `filter` 字段（逗号分隔的正则片段）转编译为正则。正则无效时自动降级为字面量匹配。

#### `match_torrent(torrent)`（第 134-143 行）

```python
def match_torrent(self, torrent) -> Optional[Bangumi]:
    matched = self.bangumi.match_torrent(torrent.name)
    if matched:
        if matched.filter == "":
            return matched
        pattern = self._get_filter_pattern(matched.filter)
        if not pattern.search(torrent.name):
            torrent.bangumi_id = matched.id
            return matched
    return None
```

先按标题匹配番剧，再检查 filter。**语义：filter 匹配的种子被排除**（`not pattern.search()` 才通过）。`torrent.bangumi_id` 在匹配成功后设置，供后续关联。

#### `refresh_rss(client, rss_id)`（第 145-173 行）— 核心刷新循环

```python
async def refresh_rss(self, client: DownloadClient, rss_id=None):
    # 1. 获取 RSS 订阅源列表
    rss_items = self.rss.search_active() if not rss_id else [self.rss.search_id(rss_id)]

    # 2. 并发拉取所有 RSS
    results = await asyncio.gather(
        *[self._pull_rss_with_status(rss_item) for rss_item in rss_items]
    )
    now = datetime.now(timezone.utc).isoformat()

    # 3. 串行处理每个 RSS 源的结果
    for rss_item, (new_torrents, error) in zip(rss_items, results):
        # 更新连接状态
        rss_item.connection_status = "error" if error else "healthy"
        rss_item.last_checked_at = now
        rss_item.last_error = error
        self.add(rss_item)

        for torrent in new_torrents:
            matched_data = self.match_torrent(torrent)
            if matched_data:
                if await client.add_torrent(torrent, matched_data):
                    logger.debug("[Engine] Add torrent %s to client", torrent.name)
                torrent.downloaded = True

        self.torrent.add_all(new_torrents)
    self.commit()
```

**完整流程：**

```
RSS 源列表 → 并发拉取 → 标题匹配 → 添加下载器 → 入库
```

关键设计：
- **拉取并发（`asyncio.gather`），处理串行**：网络 I/O 并行，数据库写操作串行（防止 session 冲突）
- **每个 RSS 源独立更新连接状态**：`connection_status` / `last_checked_at` / `last_error`
- **种子入库始终执行**：即便匹配失败也入库（用于后续查询历史）
- `client.add_torrent()` 返回 `True/False`，重复种子自动跳过

#### `download_bangumi(bangumi)`（第 175-196 行）

单番剧手动触发下载：

```python
async def download_bangumi(self, bangumi):
    async with RequestContent() as req:
        torrents = await req.get_torrents(
            bangumi.rss_link, bangumi.filter.replace(",", "|")
        )
        if torrents:
            async with DownloadClient() as client:
                await client.add_torrent(torrents, bangumi)
                self.torrent.add_all(torrents)
```

直接拉取 RSS + filter 过滤 → 添加下载 → 入库。

#### RSS 管理方法

| 方法 | 用途 |
|---|---|
| `add_rss(link, name, aggregate, parser)` | 添加 RSS 源（name 为空时自动从 RSS `<title>` 获取） |
| `disable_list(ids)` | 批量禁用 |
| `enable_list(ids)` | 批量启用 |
| `delete_list(ids)` | 批量删除 |

`add_rss` 中自动获取 RSS 名称：

```python
if not name:
    async with RequestContent() as req:
        name = await req.get_rss_title(rss_link)
```

---

## 依赖关系

### 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `analyser.py` | `settings` | conf |
| `analyser.py` | `Bangumi, ResponseModel, RSSItem, Torrent` | models |
| `analyser.py` | `RequestContent` | network |
| `analyser.py` | `TitleParser` | parser |
| `engine.py` | `Database, engine` | database |
| `engine.py` | `DownloadClient` | downloader |
| `engine.py` | `Bangumi, ResponseModel, RSSItem, Torrent` | models |
| `engine.py` | `RequestContent` | network |

全依赖：**`conf` + `models` + `network` + `parser` + `database` + `downloader`**

### 内部依赖

```
rss/
├── __init__.py
│   ├── analyser.py (RSSAnalyser)
│   └── engine.py (RSSEngine)
│
├── analyser.py
│   ├── engine.py (RSSEngine — 仅在 rss_to_data 中使用 engine.bangumi)
│   ├── conf (settings)
│   ├── models (Bangumi, ResponseModel, RSSItem, Torrent)
│   ├── network (RequestContent)
│   └── parser (TitleParser — 继承)
│
└── engine.py
    ├── database (Database — 继承, engine)
    ├── downloader (DownloadClient)
    ├── models (Bangumi, ResponseModel, RSSItem, Torrent)
    └── network (RequestContent)
```

**注意：** `analyser.py` 从 `engine.py` 导入 `RSSEngine`（第 9 行），在 `rss_to_data` 中接收 `engine` 参数并调用 `engine.bangumi.match_list()`。这是类内部方法间的循环引用——`RSSAnalyser` 依赖 `RSSEngine` 作为参数类型，而 `RSSEngine` 使用 `RSSAnalyser`。

---

## 消费方汇总

| 消费方 | 导入内容 | 用途 |
|---|---|---|
| **core/sub_thread.py** | `RSSAnalyser`, `RSSEngine` | 后台 RSS 刷新线程 |
| **api/rss.py** | `RSSAnalyser`, `RSSEngine` | REST API 路由 |
| **mcp/tools.py** | `RSSAnalyser`, `RSSEngine` | MCP 工具调用 |
| **mcp/resources.py** | `RSSEngine` | MCP 资源提供 |
| **manager/collector.py** | `RSSEngine` | 季收集器 |
| **searcher/searcher.py** | `RSSAnalyser` | 搜索模块 |
| **update/rss.py, cross_version.py, startup.py, data_migration.py** | `RSSEngine` | 启动初始化与数据迁移 |

---

## 完整工作流

### 自动刷新流程

```
sub_thread.py (定时触发)
  └─→ RSSEngine.refresh_rss(client)
       ├─ 1. rss.search_active()           # 查询所有启用的 RSS 源
       ├─ 2. asyncio.gather(...)            # 并发拉取所有 RSS feed
       │    └─ _pull_rss_with_status()
       │         └─ pull_rss()
       │              ├─ _get_torrents()    # HTTP GET RSS XML
       │              └─ torrent.check_new() # URL 去重
       ├─ 3. 更新 connection_status
       ├─ 4. match_torrent()               # 标题匹配番剧
       │    └─ bangumi.match_torrent() + filter 正则
       ├─ 5. client.add_torrent()           # 发送到下载器
       └─ 6. torrent.add_all()              # 入库
```

### 手动添加 RSS 源流程

```
api/rss.py (用户提交 RSS URL)
  └─→ RSSEngine.add_rss(link)
       └─→ RSSAnalyser.link_to_data(rss)
            ├─ get_rss_torrents(full_parse=False)
            ├─ torrent_to_data() → raw_parser() → official_title_parser()
            └─ 返回 Bangumi 或 ResponseModel
```

---

## 设计特点

1. **类继承复合职责**：`RSSEngine(Database)` 直接获得全部数据库能力；`RSSAnalyser(TitleParser)` 直接获得全部解析能力。组合优于继承的跨模块实现。

2. **并发拉取 + 串行写入**：网络 I/O 层 `asyncio.gather` 全并发；数据库写入层串行，规避 SQLite 并发写入冲突。

3. **三级过滤**：
   - RSS XML 解析时：`settings.rss_parser.filter` 正则排除（在 `RequestContent.get_torrents` 中）
   - URL 去重：`torrent.check_new()` 排除已下载种子
   - 番剧 filter：`match_torrent()` 中 `pattern.search()` 排除匹配的种子

4. **连接状态跟踪**：`connection_status` / `last_checked_at` / `last_error` 三字段实时反映每个 RSS 源的健康状况。

5. **Filter 正则容错**：过滤字符串编译正则失败时自动降级为 `re.escape()` 字面量匹配，不会因非法正则导致崩溃。

## 潜在问题

- `analyser.py` 导入 `engine.py` 中的 `RSSEngine`，`__init__.py` 同时导入两者，形成间接循环依赖——在 `analyser.py:9` 和 `engine.py` 间存在
- `torrents_to_data()` 中 `seen_titles` 仅去重 `title_raw`。若同一 RSS feed 出现两个标题相同但种子 URL 不同的条目，第二个会被跳过
- `refresh_rss()` 内 `self.add(rss_item)` 会修改 session 中的 rss_item（更新状态），但该对象最初通过 `rss.search_active()` 获取，已在 session 中——可能存在 detached 问题
- `_to_refresh` 标记当前未被使用（定义在 `__init__` 但无写入逻辑）
- `get_rss_torrents()` 的 `full_parse=False` 硬编码 filter `"\\d+-\\d+"`，与 `settings.rss_parser.filter` 可能不一致
