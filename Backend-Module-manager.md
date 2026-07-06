# `manager` — 番剧管理调度模块

`manager` 是后端最核心的业务逻辑模块之一，负责番剧的**季收集、重命名、CRUD 管理**。它将 `downloader`、`database`、`rss`、`searcher`、`parser` 等底层模块编排为高层次的业务流程。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 导出 `SeasonCollector`、`Renamer`、`TorrentManager`、`eps_complete` |
| `collector.py` | `SeasonCollector(DownloadClient)` — 按季搜索并批量下载种子 |
| `renamer.py` | `Renamer(DownloadClient)` — 种子文件重命名 + 字幕重命名（489 行，模块内最复杂） |
| `torrent.py` | `TorrentManager(Database)` — 番剧 CRUD、删除/启用/禁用/更新/归档/元数据刷新 |

---

## 逐文件代码分析

### `collector.py` — 季收集器

#### `SeasonCollector(DownloadClient)`（第 11-62 行）

继承 `DownloadClient` 获得 `add_torrent()` 能力。

##### `collect_season(bangumi, link=None)`（第 12-47 行）

```python
async def collect_season(self, bangumi: Bangumi, link: str = None):
    async with SearchTorrent() as st:
        if not link:
            torrents = await st.search_season(bangumi)
        else:
            torrents = await st.get_torrents(link, bangumi.filter.replace(",", "|"))
    with RSSEngine() as engine:
        if await self.add_torrent(torrents, bangumi):
            for torrent in torrents:
                torrent.downloaded = True
            bangumi.eps_collect = True
            engine.bangumi.update(bangumi)
            engine.bangumi.add(bangumi)    # 重复写入，疑为 bug
            engine.torrent.add_all(torrents)
            ...
```

**执行路径**：
- 若未指定 `link` → 使用 `SearchTorrent.search_season()` 精准搜索
- 若指定 `link` → 使用 `SearchTorrent.get_torrents()` 直接解析 RSS 链接

`filter` 中的逗号分隔关键词转为 `|` 分隔，作为 RSS 过滤条件。

`engine.bangumi.update()` 后紧跟 `engine.bangumi.add()` — 显然是 bug（add 应针对新番组，update 后复用同一对象会导致重复主键异常？需看 `add` 实现是否 upsert）。

##### `subscribe_season(data, parser)`（第 49-62 行）

```python
@staticmethod
async def subscribe_season(data: Bangumi, parser: str = "mikan"):
    with RSSEngine() as engine:
        data.added = True
        data.eps_collect = True
        await engine.add_rss(rss_link=data.rss_link, name=data.official_title,
                             aggregate=False, parser=parser)
        result = await engine.download_bangumi(data)
        engine.bangumi.add(data)
        return result
```

订阅新番剧：标记已加入 → 添加 RSS → 触发下载 → 写入数据库。

#### `eps_complete()`（第 65-75 行）

```python
async def eps_complete():
    with RSSEngine() as engine:
        datas = engine.bangumi.not_complete()
        if datas:
            async with SeasonCollector() as collector:
                for data in datas:
                    if not data.eps_collect:
                        await collector.collect_season(data)
                    data.eps_collect = True
            engine.bangumi.update_all(datas)
```

定时任务入口：获取所有未完成的番剧 → 对未收集的调用 `collect_season` → 批量更新。

---

### `renamer.py` — 文件重命名引擎

最复杂的文件（489 行），处理 qBittorrent 下载完成后的文件重命名。

#### 模块级缓存（第 16-19 行）

```python
_pending_renames: dict[tuple[str, str, str], float] = {}
_PENDING_RENAME_COOLDOWN = 300   # 5 分钟冷却
_CLEANUP_INTERVAL = 60
```

qBittorrent 的 `renameFile` API 可能返回 200 但延迟执行重命名（seed 中的文件被占用），缓存 + 冷却时间避免重复发送请求。

#### `Renamer(DownloadClient)`（第 22 行起）

继承 `DownloadClient` 获得 `rename_torrent_file()`、`get_torrent_info()`、`get_torrent_files()`、`delete_torrent()` 等能力。

##### `gen_path(file_info, bangumi_name, method, episode_offset, season_offset)`（第 53-96 行）

路径生成核心，支持 5 种命名方式：

| `method` | 输出格式 | 示例 |
|---|---|---|
| `"none"` / `"subtitle_none"` | 原路径 | `[LoliHouse] Bocchi S01E01.mkv` |
| `"pn"` | `{title} S{season}E{episode}{suffix}` | `Bocchi S01E01.mkv` |
| `"advance"` | `{bangumi_name} S{season}E{episode}{suffix}` | `ぼっち・ざ・ろっく！ S01E01.mkv` |
| `"normal"` | deprecated，返回原路径 | 同 `none` |
| `"subtitle_pn"` | `{title} S{season}E{episode}.{lang}{suffix}` | `Bocchi S01E01.chi.ass` |
| `"subtitle_advance"` | `{bangumi_name} S{season}E{episode}.{lang}{suffix}` | `ぼっち・ざ・ろっく！ S01E01.chi.ass` |

**集数偏移逻辑**（第 66-80 行）：

```
original_episode → 若 ≠ 0 → + episode_offset
                  → 若 = 0 → 保留 0（特殊 / OVA，不应用偏移，#977）
若 adjusted_episode < 0 或 (adjusted_episode = 0 且 original > 0) → 回退
```

##### `rename_file(...)`（第 98-168 行）

单文件重命名流程：

```
1. parser.torrent_parser() → EpisodeFile (解析文件名中的集数)
2. gen_path()              → new_path
3. 检查 _pending_renames 缓存 → 冷却期内跳过
4. rename_torrent_file()   → 调用 qBittorrent API
5. 成功 → 移除 pending 记录，返回 Notification
6. 失败 → 写入 pending 记录 + 冷却
```

**坏种子处理**：`settings.bangumi_manage.remove_bad_torrent` 为 `True` 时删除无法解析的种子的文件。

##### `rename_collection(...)`（第 170-204 行）

合集文件批量重命名。遍历 `media_list`，对每个文件解析 → 生成路径 → 调用 API。失败时可删除整个种子。

##### `rename_subtitles(...)`（第 206-243 行）

字幕文件重命名。method 前加 `"subtitle_"` 前缀。`verify=False` 跳过重命名验证以降低延迟。

##### `_parse_bangumi_id_from_tags(tags)`（第 246-260 行）

```python
@staticmethod
def _parse_bangumi_id_from_tags(tags: str) -> int | None:
    for tag in tags.split(","):
        tag = tag.strip()
        if tag.startswith("ab:"):
            return int(tag[3:])
    return None
```

从 qBittorrent 标签（如 `"ab:42"`）提取 bangumi_id。标签由下载时写入。

##### `_batch_lookup_offsets(torrents_info)`（第 272-363 行）

批量查询所有种子的偏移量，4 级匹配策略：

```
1. qb_hash → Torrent 表 → bangumi_id → 数据库查询
2. tags "ab:ID" → bangumi_id → 数据库查询
3. torrent_name 匹配 → bangumi.match_torrent()
4. save_path 匹配 → bangumi.match_by_save_path()
默认 → (0, 0)
```

异常降级：数据库错误时返回全零偏移。

##### `_lookup_offsets()`（第 365-440 行）

单条查询逻辑与批量相同，语义兼容。

##### `rename()`（第 442-489 行）

主入口，被 `core/sub_thread.py` 定时调用：

```
1. get_torrent_info()         → 所有种子列表
2. get_torrent_files() (并发) → 每个种子的文件列表
3. _batch_lookup_offsets()    → 偏移量字典
4. 遍历种子:
   媒体文件 = 1 → rename_file() + rename_subtitles()
   媒体文件 > 1 → rename_collection() + rename_subtitles() + set_category("BangumiCollection")
   媒体文件 = 0 → 警告
5. 返回 list[Notification] → 通知子系统
```

---

### `torrent.py` — 番剧管理 CRUD

`TorrentManager(Database)` 继承 `Database` 获得 `bangumi`、`rss`、`torrent` 等 DAO 对象。

#### 番剧删除 / 禁用 / 启用 / 更新

| 方法 | 行为 |
|---|---|
| `delete_rule(_id, file)` | 删除 RSS 规则 + 数据库记录 + 可选删除下载器中的种子 |
| `disable_rule(_id, file)` | 标记 `deleted=True` + 可选删除种子（不删数据库记录） |
| `enable_rule(_id)` | 标记 `deleted=False` |
| `update_rule(bangumi_id, data)` | 更新番剧信息 + 移动种子目录 + 更新 qBittorrent RSS 规则 |

**`delete_rule` 流程**：
```python
self.rss.delete(data.official_title)          # 删除 RSS 规则
self.torrent.delete_by_bangumi_id(int(_id))   # 清理种子记录
self.bangumi.delete_one(int(_id))             # 删除番剧
if file: await self.delete_torrents(data, client)  # 可选删除下载器种子
```

**`update_rule` 亮点**：
- 路径变更时调用 `client.move_torrent()` 移动已下载文件
- 同步更新 qBittorrent 的 RSS 规则 `savePath`
- 构建完整的 `rule` 字典直接调用 `client.client.rss_set_rule()`

#### `__match_torrents_list(data)`（第 16-23 行）

```python
async def __match_torrents_list(data):
    torrents = await client.get_torrent_info(status_filter=None)
    return [t.get("hash", t.get("infohash_v1", ""))
            for torrent in torrents
            if torrent.get("save_path") == data.save_path]
```

通过 `save_path` 匹配下载器中的种子。`infohash_v1` 作为 v1 哈希的后备。

#### 元数据与海报

| 方法 | 行为 |
|---|---|
| `refresh_poster()` | 所有无海报的番剧调用 `tmdb_poster_parser` |
| `refind_poster(bangumi_id)` | 单条重新获取 TMDB 海报 |
| `refresh_calendar()` | 从 Bangumi.tv 获取放送表，更新 `air_weekday` |
| `refresh_metadata()` | 更新 TMDB 元数据 + 自动归档已完结番剧（`series_status == "Ended"`） |
| `suggest_offset(bangumi_id)` | 根据 TMDB 各季集数建议 `episode_offset` |

**`refresh_metadata()` 自动归档逻辑**（第 300-335 行）：

```python
for bangumi in bangumis:
    if bangumi.deleted:
        continue
    tmdb_info = await tmdb_parser(bangumi.official_title, language)
    if tmdb_info:
        if not bangumi.poster_link and tmdb_info.poster_link:
            bangumi.poster_link = tmdb_info.poster_link
        if tmdb_info.series_status == "Ended" and not bangumi.archived:
            bangumi.archived = True
```

**`suggest_offset()` 偏移量建议**（第 337-371 行）：

```
season ≤ 1          → offset = 0  (S1 不需要偏移)
之前季有集数记录     → offset = sum(previous_season_episodes)
无 TMDB 数据        → offset = 0
```

例如 S3 的偏移量 = S1 总集数 + S2 总集数。

#### 归档系统

| 方法 | 行为 |
|---|---|
| `archive_rule(_id)` | 调用 `bangumi.archive_one()` |
| `unarchive_rule(_id)` | 调用 `bangumi.unarchive_one()` |
| `search_all_bangumi()` | 返回所有 `deleted=False` 的番剧 |
| `search_one(_id)` | 单条查询 |

---

## 依赖关系

### 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `collector.py` | `DownloadClient` | downloader |
| `collector.py` | `Bangumi`, `ResponseModel` | models |
| `collector.py` | `RSSEngine` | rss |
| `collector.py` | `SearchTorrent` | searcher |
| `renamer.py` | `settings` | conf |
| `renamer.py` | `Database` | database |
| `renamer.py` | `DownloadClient` | downloader |
| `renamer.py` | `EpisodeFile`, `Notification`, `SubtitleFile` | models |
| `renamer.py` | `TitleParser` | parser |
| `torrent.py` | `settings` | conf |
| `torrent.py` | `Database` | database |
| `torrent.py` | `DownloadClient` | downloader |
| `torrent.py` | `Bangumi`, `BangumiUpdate`, `ResponseModel` | models |
| `torrent.py` | `TitleParser` | parser |
| `torrent.py` | `fetch_bgm_calendar`, `match_weekday` | parser/analyser/bgm_calendar |
| `torrent.py` | `tmdb_parser` | parser/analyser/tmdb_parser |

全依赖：**`conf` + `database` + `downloader` + `models` + `parser` + `rss` + `searcher`**

### 内部依赖

```
manager/
├── __init__.py → collector.py, renamer.py, torrent.py
│
├── collector.py → downloader, models, rss, searcher
├── renamer.py   → conf, database, downloader, models, parser
└── torrent.py   → conf, database, downloader, models, parser (tmdb_parser, bgm_calendar)
```

**无循环依赖** — 三个文件彼此独立。

### 继承链

```
SeasonCollector ──→ DownloadClient ──→ RequestURL (httpx)
                                        ↓
Renamer ──→ DownloadClient ──→ RequestURL
                                        ↓
TorrentManager ──→ Database ──→ RSSEngine ──→ SQLModel Session
```

---

## 消费方汇总

| 消费方 | 导入内容 | 用途 |
|---|---|---|
| **api/rss.py** | `SeasonCollector` | API 端点：添加 RSS 后触发季收集 |
| **api/bangumi.py** | `TorrentManager` | API 端点：番剧 CRUD、排序、更新 |
| **mcp/tools.py** | `SeasonCollector`, `TorrentManager` | MCP 工具：搜番、添加番剧 |
| **mcp/resources.py** | `TorrentManager` | MCP 资源：已订阅番剧列表 |
| **core/sub_thread.py** | `Renamer`, `TorrentManager`, `eps_complete` | 定时任务：重命名、日历刷新、元数据刷新、季收集 |

---

## 设计特点

1. **三层调度架构**：
   ```
   core/sub_thread.py (定时器)
     └─→ manager/ (业务编排)
          ├─→ collector.py → searcher + downloader
          ├─→ renamer.py   → parser + downloader + database
          └─→ torrent.py   → database + downloader + parser
   ```

2. **偏移量四级匹配策略**：`qb_hash → tag "ab:ID" → torrent_name → save_path`。新增 `tags` 方式解决一个种子下载多部番剧场景下的识别问题。

3. **5 种重命名方案**：`pn` / `advance` / `normal`(deprecated) / `subtitle_pn` / `subtitle_advance`，字幕重命名在 method 前加 `"subtitle_"` 前缀实现。

4. **pending 重命名缓存**：`_pending_renames` 映射 `(hash, old_path, new_path) → timestamp`，避免 qBittorrent 重命名后因异步延迟导致重复 5 分钟冷却。

5. **Episode 0 保护**：第 0 集（OVA/SP 等）不应用 `episode_offset`，防止覆盖正片。

6. **TMDB 自动归档**：`refresh_metadata()` 检测 TMDB `series_status == "Ended"` 自动归档完结番剧。

7. **批量偏移量查询**：`_batch_lookup_offsets()` 一次性查询所有种子的偏移量（单次数据库会话），替代逐条查询。

## 潜在问题

- `collector.py` 第 29-30 行 `engine.bangumi.update(bangumi)` 后立即 `engine.bangumi.add(bangumi)` — 疑似 bug，`add` 为 INSERT 操作，对已存在的 record 将导致主键冲突或 unexpected behavior（具体取决于 `add` 是 `save` 还是 `add`）
- `__match_torrents_list()` 通过 `save_path` 匹配种子，若多个番剧使用相同 save_path 将返回多个种子哈希
- `collect_season()` 中 `add_torrent` 检查是否已有同名种子，失败时返回 `False`，但 `torrents` 列表可能部分已被添加
- `gen_path()` 的 `season_offset` 参数保留为兼容但注释标明不再使用，容易造成混淆
- `_batch_lookup_offsets()` 异常处理静默降级为 `(0, 0)`，数据库暂时性故障时所有重命名将使用零偏移
