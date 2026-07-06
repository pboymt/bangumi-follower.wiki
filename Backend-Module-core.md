# `core` — 程序启动 & 后台任务调度内核

`core` 是后端的启动入口和后台任务调度中心。它通过**多层继承**将 `ProgramStatus`（启动检测）、`RSSThread`（RSS 轮询）、`RenameThread`（重命名）、`OffsetScanThread`（偏移量扫描）、`CalendarRefreshThread`（放送表刷新）组合为 `Program` 单例，编排完整的启动管线。

---

## 模块文件总览

| 文件 | 职责 |
|---|---|
| `__init__.py` | 导出 `Program` |
| `status.py` | `ProgramStatus(Checker)` — 启动状态检测属性 |
| `sub_thread.py` | 4 个后台线程类 + `ProgramStatus` 基类 |
| `program.py` | `Program` 多继承主类 — 启动/停止/重启管线 |
| `offset_scanner.py` | `OffsetScanner` — 后台偏移量差异检测 |

---

## 逐文件代码分析

### `status.py` — 启动检测属性封装

#### `ProgramStatus(Checker)`（第 10-73 行）

继承 `Checker`，将所有静态检测方法包装为 `@property` + 缓存，供 `Program` 启动管线使用。

```python
class ProgramStatus(Checker):
    def __init__(self):
        super().__init__()
        self.stop_event = asyncio.Event()
        self.lock = asyncio.Lock()
        self._downloader_status = False
        self._downloader_last_check: float = 0
        self._torrents_status = False
        self._tasks_started = False
        self.event = asyncio.Event()
```

**属性对照表：**

| `ProgramStatus` 属性 | 类型 | 底层检测 |
|---|---|---|
| `is_running` | `bool` | `_tasks_started` and not `check_first_run()` |
| `is_stopped` | `bool` | not `_tasks_started` |
| `downloader_status` | `bool` | 缓存值 |
| `enable_rss` | `bool` | `check_analyser()` → `settings.rss_parser.enable` |
| `enable_renamer` | `bool` | `check_renamer()` → `settings.bangumi_manage.enable` |
| `first_run` | `bool` | `check_first_run()` |
| `legacy_data` | `bool` | `LEGACY_DATA_PATH.exists()` |
| `version_update` | `tuple(bool, int\|None)` | not `check_version()`（语义反转） |
| `database` | `bool` | `check_database()` → `data/data.db` |
| `img_cache` | `bool` | `check_img_cache()` → `data/posters/` |

**`version_update` 语义反转**（第 62-65 行）：

```python
@property
def version_update(self) -> tuple[bool, int | None]:
    is_same, last_minor = self.check_version()
    return not is_same, last_minor
```

`Checker.check_version()` 返回 `(is_same, last_minor)`，`ProgramStatus` 取反为 `(need_update, last_minor)`，与 `if need_update:` 自然匹配。

**`check_downloader_status()` 60 秒 TTL 缓存**（第 36-44 行）：

```python
async def check_downloader_status(self) -> bool:
    now = time.monotonic()
    if not self._downloader_status or (now - self._downloader_last_check) >= 60:
        self._downloader_status = await self.check_downloader()
        self._downloader_last_check = now
    return self._downloader_status
```

下载器连通性检查缓存 60 秒。首次失败后每次都重试（`not self._downloader_status` 条件），成功后 60 秒 TTL。

**`is_running` 逻辑**（第 21-26 行）：

```python
@property
def is_running(self):
    if not self._tasks_started or self.check_first_run():
        return False
    else:
        return True
```

`check_first_run()` 作为兜底：即使 `_tasks_started` 为 `True`，若首次运行检测未通过仍判定为未运行。

---

### `sub_thread.py` — 4 个后台线程

4 个类使用**逐层多继承**，最终组成 `Program` 的基类链：

```
ProgramStatus (status.py)
  └── RSSThread           — RSS 轮询
       └── RenameThread   — 文件重命名
            └── OffsetScanThread — 偏移量扫描
                 └── CalendarRefreshThread — 放送表刷新
                      └── Program (program.py)
```

每个线程类遵循相同模式：`asyncio.create_task` + `asyncio.Event` 停止信号 + `asyncio.wait_for` 间隔。

#### `RSSThread(ProgramStatus)`（第 19-61 行）

```python
async def rss_loop(self):
    while not self._rss_stop_event.is_set():
        # 1. RSS 解析
        rss_list = engine.rss.search_aggregate()
        for rss in rss_list:
            await self.analyser.rss_to_data(rss, engine)
        # 2. 刷新 RSS（下载 + 分发）
        await engine.refresh_rss(client)
        # 3. 季收集
        if settings.bangumi_manage.eps_complete:
            await eps_complete()
        # 4. 等待 rss_time 秒（默认配置值）
        await asyncio.wait_for(self._rss_stop_event.wait(), timeout=settings.program.rss_time)
```

**RSS 轮询流程**：
1. 从数据库获取所有聚合 RSS 源
2. 逐条解析 → `torrent_to_data()` → 对比数据库 → 新种子推送给下载器
3. 刷新 RSS（下载器 RSS 规则同步）
4. 季收集补全（未完成的番剧搜索所有种子）
5. 等待 `settings.program.rss_time` 秒后循环

`asyncio.Task` 管理模式：
```python
def rss_start(self):
    self._rss_stop_event.clear()
    self._rss_task = asyncio.create_task(self.rss_loop())

async def rss_stop(self):
    self._rss_stop_event.set()
    self._rss_task.cancel()
    try:
        await self._rss_task
    except asyncio.CancelledError:
        pass
```

#### `RenameThread(ProgramStatus)`（第 64-101 行）

```python
async def rename_loop(self):
    while not self._rename_stop_event.is_set():
        async with Renamer() as renamer:
            renamed_info = await renamer.rename()
        if settings.notification.enable and renamed_info:
            manager = NotificationManager()
            for info in renamed_info:
                await manager.send_all(info)
        await asyncio.wait_for(self._rename_stop_event.wait(),
                               timeout=settings.program.rename_time)
```

**重命名循环**：
1. 创建 `Renamer` 实例
2. 调用 `renamer.rename()` → 批量重命名 → 返回 `list[Notification]`
3. 启用通知时，逐条发送

#### `OffsetScanThread(ProgramStatus)`（第 108-152 行）

```python
OFFSET_SCAN_INTERVAL = 6 * 60 * 60  # 6 小时

async def scan_loop(self):
    await asyncio.sleep(60)  # 启动延迟 60 秒
    while not self._scan_stop_event.is_set():
        flagged = await self._scanner.scan_all()
        await asyncio.wait_for(self._scan_stop_event.wait(), timeout=OFFSET_SCAN_INTERVAL)
```

**偏移量扫描**：
- 首次启动延迟 60 秒
- 每 6 小时扫描一次
- 扫描器由 `offset_scanner.py` 的 `OffsetScanner` 实现

#### `CalendarRefreshThread(ProgramStatus)`（第 155-204 行）

```python
CALENDAR_REFRESH_INTERVAL = 24 * 60 * 60  # 24 小时

async def calendar_loop(self):
    await asyncio.sleep(120)  # 启动延迟 120 秒
    while not self._calendar_stop_event.is_set():
        with TorrentManager() as manager:
            resp = await manager.refresh_calendar()
        await asyncio.wait_for(self._calendar_stop_event.wait(), timeout=CALENDAR_REFRESH_INTERVAL)
```

**放送表刷新**：
- 首次启动延迟 120 秒
- 每 24 小时刷新一次
- 调用 `TorrentManager.refresh_calendar()` 从 Bangumi.tv 获取放送表

---

### `offset_scanner.py` — 偏移量差异检测

#### `OffsetScanner`（第 14-123 行）

```python
class OffsetScanner:
    async def scan_all(self) -> int:
        with Database() as db:
            bangumi_list = db.bangumi.get_active_for_scan()

        for bangumi in bangumi_list:
            if await self._check_bangumi(bangumi):
                flagged_count += 1

        return flagged_count
```

**`_check_bangumi(bangumi)` 逻辑**（第 47-105 行）：

```
跳过条件（任一命中）：
  ├─ bangumi.needs_review == True  (已标记，避免重复标记)
  ├─ bangumi.season_offset != 0 or episode_offset != 0  (用户已手动配置)
  └─ TMDB 无数据

检测：
  1. parsed_season = bangumi.season
  2. parsed_episode = 1 (硬编码，以季为检测粒度)
  3. detect_offset_mismatch(season, episode, tmdb_info)
  4. confidence in ("high", "medium") → set_needs_review()
```

`confidence` 要求 "high" 或 "medium" 才标记，避免误报。

`set_needs_review()` 在数据库中设置 `needs_review = True` 并记录 `review_reason`、`suggested_season_offset`、`suggested_episode_offset`。

---

### `program.py` — 程序主入口

#### `Program(RenameThread, RSSThread, OffsetScanThread, CalendarRefreshThread)`（第 32 行）

MRO（方法解析顺序）：
```
Program → CalendarRefreshThread → OffsetScanThread → RenameThread → RSSThread → ProgramStatus → Checker
```

#### `startup()`（第 47-77 行）

完整启动管线：

```
Program.startup()
 │
 ├─ 防重入 _startup_done 检查
 │
 ├─ 打印 Logo (figlet) + 版本信息
 │
 ├─ 数据库不存在 → first_run() → return
 │
 ├─ 旧版 data.json 存在 → data_migration() → return
 │
 ├─ 版本变更且 last_minor == 0 → from_30_to_31() (海报修复)
 ├─ 版本变更               → from_31_to_32() (表迁移) → return
 ├─ 同版本                 → run_migrations() (仅执行待处理迁移)
 │
 ├─ 图片未缓存 → cache_image() (下载海报到本地)
 │
 └─ start()
```

#### `start()`（第 79-112 行）

```
start()
  ├─ settings.load()        (重载配置)
  ├─ await check_downloader_status() 最多 10 次 × 30 秒 = 5 分钟等待
  ├─ enable_renamer → rename_start()
  ├─ enable_rss     → rss_start()
  ├─ scan_start()            (始终启动偏移量扫描)
  ├─ calendar_start()        (始终启动放送表刷新)
  └─ _tasks_started = True
```

下载器最多等待 5 分钟，超时后仍继续启动（降级运行）。

#### `stop()` / `restart()`（第 114-168 行）

```python
async def stop(self):
    await self.rename_stop()
    await self.rss_stop()
    await self.scan_stop()
    await self.calendar_stop()
    self._tasks_started = False

async def restart(self):
    await self.stop()
    await self.start()
```

`restart()` 逐个捕获异常：stop 失败不影响 start。

---

## 依赖关系

### 对外依赖

| 文件 | 导入 | 来源 |
|---|---|---|
| `status.py` | `Checker` | checker |
| `status.py` | `LEGACY_DATA_PATH` | conf |
| `sub_thread.py` | `settings` | conf |
| `sub_thread.py` | `DownloadClient` | downloader |
| `sub_thread.py` | `Renamer`, `TorrentManager`, `eps_complete` | manager |
| `sub_thread.py` | `NotificationManager` | notification |
| `sub_thread.py` | `RSSAnalyser`, `RSSEngine` | rss |
| `program.py` | `VERSION`, `settings` | conf |
| `program.py` | `ResponseModel` | models |
| `program.py` | `cache_image`, `data_migration`, `first_run`, `from_30_to_31`, `from_31_to_32`, `run_migrations`, `start_up` | update |
| `offset_scanner.py` | `settings` | conf |
| `offset_scanner.py` | `Database` | database |
| `offset_scanner.py` | `Bangumi` | models |
| `offset_scanner.py` | `detect_offset_mismatch`, `tmdb_parser` | parser/analyser |

全依赖：**`checker` + `conf` + `database` + `downloader` + `manager` + `models` + `notification` + `parser` + `rss` + `update`**

### 内部依赖

```
core/
├── __init__.py → program.py
│
├── status.py   → checker, conf
│
├── sub_thread.py
│   ├── offset_scanner.py (OffsetScanner)
│   ├── status.py (ProgramStatus)
│   ├── conf, downloader, manager, notification, rss
│
├── offset_scanner.py → conf, database, models, parser
│
└── program.py
    ├── sub_thread.py (4 个 Thread 类)
    ├── conf, models, update
```

---

## 消费方汇总

| 消费方 | 用途 |
|---|---|
| **api/program.py** | `Program` 单例 — 通过 API 控制启动/停止/重启 |

---

## 继承链全貌

```
Checker (checker)
  └── ProgramStatus (status)
       └── RSSThread (sub_thread)
            └── RenameThread (sub_thread)
                 └── OffsetScanThread (sub_thread)
                      └── CalendarRefreshThread (sub_thread)
                           └── Program (program)
```

`Program` 实例拥有所有父类的方法和属性：
- `self.check_downloader_status()` — 来自 `ProgramStatus`（继承 `Checker`）
- `self.rss_start()` / `self.rss_stop()` — 来自 `RSSThread`
- `self.rename_start()` / `self.rename_stop()` — 来自 `RenameThread`
- `self.scan_start()` / `self.scan_stop()` — 来自 `OffsetScanThread`
- `self.calendar_start()` / `self.calendar_stop()` — 来自 `CalendarRefreshThread`
- `self.start()` / `self.stop()` / `self.restart()` — 来自 `Program`

---

## 设计特点

1. **多层继承的任务架构**：4 个后台线程类逐层继承，`Program` 一次获得所有 `_start()` / `_stop()` 方法。清晰但不灵活（增加新线程需修改继承链）。

2. **`asyncio.Event` 优雅停止**：每个线程类使用 `asyncio.Event` + `cancel()` 双重停止机制：Event 让 `wait_for` 立即超时，`cancel` 确保任务被中断。`CancelledError` 被捕获并忽略。

3. **分级启动延迟**：
   - RSS：无延迟（立即开始轮询）
   - 偏移量扫描：60 秒
   - 放送表刷新：120 秒

4. **五级启动管线**：数据库创建 → 旧版数据导入 → 版本迁移 → 海报缓存 → 后台任务。每一步有条件跳过（`re-entrant` 防重入）。

5. **下载器 5 分钟等待**：`start()` 中最多等待 5 分钟让下载器就绪，超时后降级运行。

6. **60 秒 TTL 下载器状态缓存**：`check_downloader_status()` 首次失败后每次重试，成功后 60 秒缓存。

7. **`version_update` 语义反转**：`Checker` 返回 `(is_same, ...)` → `ProgramStatus` 转换为 `(not is_same, ...)` → `Program` 自然使用 `if need_update:`。

## 潜在问题

- `startup()` 中的 `from_30_to_31()` 和 `from_31_to_32()` 硬编码跨版本迁移路径，无法处理跳版本（如 3.0→3.2 跳过中间版本）
- `RSSThread.rss_loop()` 的异常处理捕获所有异常但继续循环，可能导致死循环（每次失败立即重试直至 `rss_time` 间隔）
- `OffsetScanner._check_bangumi()` 硬编码 `parsed_episode = 1`，多季番剧中季偏移检测粒度粗糙
- `startup()` 中 `from_30_to_31()` 仅在 `last_minor == 0` 时调用，若用户从 3.1 升级到 3.2+，`last_minor` 为 1，但在 `from_31_to_32()` 之前没有调用 `from_30_to_31()`
- `restart()` 中 `_startup_done` 未被重置为 `False`，导致 `startup()` 在重启后直接返回
- `calendar_stop()` 和 `scan_stop()` 缺少 `self._tasks_started = False`，需依赖 `Program.stop()` 中设置
